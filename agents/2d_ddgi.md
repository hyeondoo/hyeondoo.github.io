# AGENTS.md — 3D DDGI (Dynamic Diffuse Global Illumination) 구현 명세서

이 문서는 AI 코딩 에이전트가 **실제 3D 렌더링 엔진(복셀 엔진 또는 메시 기반 GPU 렌더러)**에 **DDGI (Dynamic Diffuse Global Illumination)** 파이프라인을 정확하게 구현·확장할 수 있도록 작성된 기술 명세서입니다.

> **2D 시뮬레이터와의 관계**: 같은 아카이브의 [`2d_ddgi.html`](../2d_ddgi.html)은 이 **3D DDGI 알고리즘**의 원리를 사람이 직관적으로 실험하며 이해할 수 있도록 2D로 단순화한 학습용 인터랙티브 시뮬레이터입니다. 실제 엔진 구현 시에는 아래의 **3D 명세와 2D↔3D 대응표**를 기준으로 구현하세요.

---

## 1. 핵심 개념 및 2D 시뮬레이터 ↔ 3D 실전 엔진 대응표

DDGI는 3D 공간에 균일한 격자(Volume) 형태로 **빛 프로브(Irradiance & Distance Probe)**를 배치하고, 매 프레임 소수의 레이를 쏴 이전 프레임의 간접광을 재귀적으로 누적함으로써 **실시간 무한 바운스 확산 간접광(Diffuse GI)**과 **빛샘 방지(Light-Leak Prevention)**를 달성합니다.

| 구성 요소 | 2D 학습 시뮬레이터 (`2d_ddgi.html`) | 3D 실전 엔진 구현 (표준 DDGI) |
| :--- | :--- | :--- |
| **월드 공간** | 2D 복셀 그리드 (`VOXEL_W × VOXEL_H`) | 3D 복셀 그리드 (`W × H × D`) 또는 3D 메시 씬(BVH/TLAS) |
| **프로브 셀** | `4×4` 복셀당 1프로브 (`PROBE_W × PROBE_H`) | `N×N×N` 복셀 셀 또는 월드 단위 `probeSpacing (vec3)` 격자 (`PROBE_X × PROBE_Y × PROBE_Z`) |
| **1단계: 프로브 오프셋** | 2D 쿼드트리 BFS (`2×2` → `1×1` 빈 공간 탐색) | 3D **옥트리(Octree) BFS** (복셀) 또는 **레이 히트 기반 백페이스/최단거리 리로케이션** (메시) |
| **2단계: 활성 컬링** | 자신 + 인접 **8개** 셀 (`3×3`)에 벽 존재 여부 | 자신 + 인접 **26개** 셀 (`3×3×3`)에 표면 존재 여부 (또는 카메라 프러스텀/클립맵 기반) |
| **레이 방향 샘플링** | 2D 균일 원주 + 골든 앵글(`2.399963`) 회전 | 3D **피보나치 구(Fibonacci Sphere)** + 프레임별 랜덤 `mat3` 회전 |
| **레이 교차 판정** | 2D DDA (`castRay`) | **3D DDA (Amanatides & Woo)**, 3D SVO/Brickmap 마칭, 또는 **하드웨어 RT (DXR / Vulkan RT)** |
| **방향 아틀라스 저장** | 1D 원형 링 (`NUM_BINS = 24`) | **2D Octahedral 텍스처 아틀라스** (프로브당 `8×8` Irradiance, `16×16` Distance + 1px 보더) |
| **4단계: 보간 캐이지** | 주변 **4개** 프로브 (Bilinear, `2×2`) | 주변 **8개** 프로브 (**Trilinear**, `2×2×2`) |
| **빛샘 방지** | 2D 방향 깊이 조회 + Chebyshev `pow(c, 3)` | 3D Octahedral 깊이 조회 + **Chebyshev 부등식** + 표면/시선 바이어스 |

---

## 2. 3D 데이터 구조 및 GPU 리소스 레이아웃

### 2.1 DDGI Volume 설정 구조체
```hlsl
struct DDGIVolumeDesc {
    float3 origin;              // 볼륨 월드 기준 원점 (최소 코너)
    float3 probeSpacing;        // 프로브 간 월드 간격 (예: vec3(4.0))
    int3   probeCounts;         // 프로브 격자 해상도 (예: ivec3(16, 8, 16))
    int    raysPerProbe;        // 프레임당 프로브별 레이 수 (권장: 64 ~ 256)
    float  hysteresis;          // 시간적 블렌딩 계수 (기본: 0.95 ~ 0.98, 급변 시 낮춤)
    float  normalBias;          // 샘플링 법선 바이어스 (예: 0.1 ~ 0.3 * min(probeSpacing))
    float  viewBias;            // 샘플링 시선 방향 바이어스 (예: 0.1 ~ 0.3)
    float  depthSharpness;      // 깊이 누적 코사인 지수 (권장: 32.0 ~ 64.0)
    float  maxRayDistance;      // 최대 레이 거리 (클램핑 깊이: 1.5 * length(probeSpacing))
    float  irradianceGamma;     // 지각 인코딩 감마 (선택, 기본 5.0 사용 시 선형 보간 아티팩트 감소)
    float3x3 randomRotation;    // 매 프레임 갱신되는 균일 랜덤 3D 회전 행렬
};
```

### 2.2 프로브 상태 버퍼 (`StructuredBuffer<ProbeState>`)
프로브 1D 인덱스: `probeIdx = gx + gy * probeCounts.x + gz * probeCounts.x * probeCounts.y`
```hlsl
struct ProbeState {
    float3 offset;              // 기본 격자 중심 대비 오프셋 벡터 (셀 범위 내 클램핑)
    uint   flags;               // bit 0: exists, bit 1: active, bit 2: insideGeometry
};
// 실제 프로브 월드 위치:
// probePos = origin + (float3(gx, gy, gz) + 0.5) * probeSpacing + state.offset
```

### 2.3 Octahedral 텍스처 아틀라스 규격
각 프로브의 3D 구면 방향 데이터를 2D 텍스처 아틀라스에 패킹합니다. **하드웨어 이중선형 필터링(Bilinear Filtering)**이 경계에서 깨지지 않도록 모든 프로브 타일 외곽에 **1픽셀 보더(Gutter)**를 반드시 포함해야 합니다.

| 텍스처 | 내부 해상도 | 보더 포함 타일 크기 | 권장 포맷 | 저장 데이터 |
| :--- | :--- | :--- | :--- | :--- |
| **Irradiance Atlas** | `6×6` 또는 `8×8` | `8×8` 또는 `10×10` | `R11G11B10F` 또는 `RGBA16F` | 방향별 반구 적분 입사광 RGB (선택적 `pow(rgb, 1/gamma)` 인코딩) |
| **Distance (Depth) Atlas** | `14×14` 또는 `16×16` | `16×16` 또는 `18×18` | `RG16F` (정밀도 필요 시 `RG32F`) | `R`: 평균 거리 $E[r]$, `G`: 제곱 평균 거리 $E[r^2]$ |
| **Ray Hit Buffer** | `raysPerProbe × numActiveProbes` | 임시 버퍼 (`RGBA16F`) | `RGBA16F` | `RGB`: 히트 지점 Radiance, `A`: 히트 거리 (백페이스 히트 시 음수 부호 저장) |

---

## 3. 3D DDGI 4단계 파이프라인 & GPU 패스 설계

실제 GPU 프레임에서는 아래 5개 패스를 순서대로 실행합니다.

### Pass 1. 프로브 배치, 오프셋 및 활성 컬링 (1단계 & 2단계)
*트리거: 씬 초기화, 복셀 변경, 또는 동적 클립맵 스크롤 시 (매 프레임 전체 재계산 불필요)*

1. **복셀 기반 3D 옥트리 오프셋 (Voxel Engine)**:
   - 각 프로브 셀(`N×N×N` 복셀)의 상태를 검사: `0`(완전 빈 공간), `1`(완전 벽), `2`(혼합).
   - 상태 `1`이면 `exists = false`, `active = false`.
   - 상태 `2`이면 옥트리 BFS로 `N/2 → N/4 → ... → 1` 순으로 **가장 크고 셀 중앙에 가장 가까운 빈 서브큐브**를 찾아 중심 좌표를 `offset`으로 설정.
2. **메시 기반 동적 리로케이션 (Mesh Engine 대안)**:
   - 이전 프레임 레이 중 백페이스 히트 비율이 임계치(예: 25%)를 넘으면 벽 내부로 판단하고 가장 가까운 전면/후면 히트 방향으로 프로브를 점진적으로 밀어냄.
3. **3D 활성 프로브 컬링 (26-Neighbor Culling)**:
   - 자신 셀 `(gx, gy, gz)` 및 3D 인접 26개 셀(`dx, dy, dz ∈ {-1, 0, 1}`) 중 하나라도 표면/고체 복셀을 포함할 때만 `active = true`.
   - 비활성 프로브는 Pass 2~4에서 스킵(간접 디스패치 리스트 또는 플래그 분기)하여 레이 수를 대폭 절감.

---

### Pass 2. 3D 레이 트레이싱 & 히트 셰이딩 (3단계 전반)
*활성 프로브당 `raysPerProbe` 스레드 실행*

1. **구면 균일 레이 방향 생성 (Fibonacci Sphere + 프레임 회전)**:
   ```hlsl
   float3 sphericalFibonacci(int i, int n) {
       const float PHI = 1.61803398875; // Golden ratio
       float cosTheta = 1.0 - (2.0 * i + 1.0) / float(n);
       float sinTheta = sqrt(saturate(1.0 - cosTheta * cosTheta));
       float phi = 2.0 * PI * frac(float(i) / PHI);
       return float3(cos(phi) * sinTheta, sin(phi) * sinTheta, cosTheta);
   }
   float3 rayDir = normalize(mul(volume.randomRotation, sphericalFibonacci(rayIdx, volume.raysPerProbe)));
   ```
2. **3D 교차 판정**:
   - **복셀 월드**: 3D DDA (Amanatides & Woo)로 `(mapX, mapY, mapZ)`와 `sideDistX/Y/Z`를 비교하며 전진. 충돌 축에 따라 법선 `(nx, ny, nz)` 계산.
   - **메시 월드**: DXR `TraceRay` 또는 Vulkan `rayQuery`.
3. **무한 바운스 히트 셰이딩**:
   - 미충돌(하늘): `radiance = sampleSky(rayDir)`, `dist = maxRayDistance`.
   - 백페이스 히트(메시 내부): `radiance = 0`, `dist = -hitDist * 0.2` (음수로 표시해 리로케이션 및 깊이 오염 방지).
   - 전면 히트:
     ```hlsl
     float3 hitPosBiased = hit.pos + hit.normal * 0.05;
     float3 direct = evaluateDirectLights(hitPosBiased, hit.normal); // 태양광 + 그림자 레이 등
     float3 prevIndirect = sampleDDGI(hitPosBiased, hit.normal, -rayDir); // 이전 프레임 아틀라스!
     // 에너지 보존: albedo * bounceScale(<= 0.95)로 발산(Firefly/폭주) 방지
     float3 radiance = hit.emissive + (direct + prevIndirect * 0.92) * (hit.albedo / PI);
     ```

---

### Pass 3. Octahedral Irradiance & Distance 아틀라스 업데이트 (3단계 후반)
*각 활성 프로브의 Octahedral 내부 텍셀당 1스레드 실행*

1. **Octahedral 매핑 수학 (필수 유틸리티)**:
   ```hlsl
   float2 signNotZero(float2 v) {
       return float2((v.x >= 0.0) ? 1.0 : -1.0, (v.y >= 0.0) ? 1.0 : -1.0);
   }

   // 3D 단위 벡터 -> Octahedral [-1, 1]^2
   float2 octEncode(float3 v) {
       float l1norm = abs(v.x) + abs(v.y) + abs(v.z);
       float2 res = v.xy / l1norm;
       if (v.z < 0.0) {
           res = (1.0 - abs(res.yx)) * signNotZero(res);
       }
       return res;
   }

   // Octahedral [-1, 1]^2 -> 3D 단위 벡터
   float3 octDecode(float2 o) {
       float3 v = float3(o.x, o.y, 1.0 - abs(o.x) - abs(o.y));
       if (v.z < 0.0) {
           v.xy = (1.0 - abs(v.yx)) * signNotZero(v.xy);
       }
       return normalize(v);
   }
   ```
2. **텍셀 누적 (Irradiance & Depth Moments)**:
   - 현재 텍셀 중심의 정규화 좌표 `octUV ∈ [-1, 1]^2`로부터 방향 `texelDir = octDecode(octUV)` 계산.
   - 해당 프로브의 모든 레이 `r ∈ [0, raysPerProbe)` 순회:
     - **Irradiance**: `w = max(0.0, dot(rayDir, texelDir))`. `sumIrr += rayRadiance * w`, `sumW += w`.
     - **Distance**: 최대 거리를 `maxDist = 1.5 * length(probeSpacing)`로 클램핑(`clampedDist = min(rayDist, maxDist)`).
       뾰족한 코사인 가중치 `dW = pow(max(0.0, dot(rayDir, texelDir)), volume.depthSharpness)`로 `mean`과 `meanSq = clampedDist * clampedDist` 누적.
3. **시간적 히스테리시스 블렌딩 (Temporal Hysteresis)**:
   - `alpha = 1.0 - volume.hysteresis` (초기화 직후/급격한 밝기 변화 시 `alpha`를 일시적으로 높여 빠르게 수렴).
   - `newValue = lerp(oldValue, frameAverage, alpha)`.
   - *(권장)* Irradiance 지각 인코딩 사용 시 저장 전 `pow(val, 1.0 / gamma)`로 블렌딩하고 샘플링 후 `pow(val, gamma)`로 복원하면 어두운 영역과 밝은 영역 경계의 색 번짐이 크게 줄어듭니다.

---

### Pass 4. Octahedral 1px 보더(Gutter) 복사
*Pass 3 직후, 샘플링 전 반드시 실행*

- Octahedral 투영은 모서리에서 축이 반전되어 연결됩니다:
  - **상/하 변 보더**: 반대쪽 인덱스로 뒤집힌(`width - 1 - x`) 내부 행 텍셀 복사.
  - **좌/우 변 보더**: 반대쪽 인덱스로 뒤집힌(`height - 1 - y`) 내부 열 텍셀 복사.
  - **4개 코너 보더**: 대각선 반대편 내부 코너 텍셀 복사.
- 이 패스를 생략하면 프로브 경계 방향에서 검은 선이나 빛샘(Seam)이 발생합니다.

---

### Pass 5. 3D 표면 셰이딩 & Chebyshev 빛샘 방지 (4단계)
*디퍼드 G-Buffer 또는 포워드 픽셀 셰이더에서 호출*

```hlsl
float3 sampleDDGI(float3 worldPos, float3 N, float3 V) {
    // 1. 표면/시선 바이어스로 자기 차폐 및 얇은 벽 빛샘 완화
    float3 biasedPos = worldPos + N * volume.normalBias + V * volume.viewBias;

    // 2. 주변 2x2x2 (8개) 프로브 격자 기준 좌표 계산
    float3 gridCoord = (biasedPos - volume.origin) / volume.probeSpacing - 0.5;
    int3 baseGrid = clamp(int3(floor(gridCoord)), int3(0, 0, 0), volume.probeCounts - 2);
    float3 alpha = saturate(gridCoord - float3(baseGrid));

    float3 sumIrradiance = 0.0;
    float  sumWeight = 0.0;

    // 3. 주변 8개 프로브 순회 (Trilinear)
    for (int i = 0; i < 8; i++) {
        int3 offset = int3(i & 1, (i >> 1) & 1, (i >> 2) & 1);
        int3 probeGrid = baseGrid + offset;
        ProbeState ps = loadProbeState(probeGrid);
        if ((ps.flags & PROBE_ACTIVE_BIT) == 0) continue;

        float3 trilinear = lerp(1.0 - alpha, alpha, float3(offset));
        float  weight = trilinear.x * trilinear.y * trilinear.z;

        float3 probePos = getProbeWorldPos(probeGrid, ps);
        float3 toProbe = probePos - biasedPos;
        float  dist = length(toProbe);
        float3 dirToProbe = toProbe / max(dist, 1e-5);

        // 3-A. 부드러운 법선(Backface) 가중치 (표면 뒤쪽 프로브 약화)
        float3 trueDirToProbe = normalize(probePos - worldPos);
        float backfaceW = (dot(trueDirToProbe, N) + 1.0) * 0.5;
        weight *= (backfaceW * backfaceW) + 0.2;

        // 3-B. Chebyshev 부등식 기반 깊이 가시성 테스트 (빛샘 방지 핵심)
        float2 depthMoments = sampleProbeDistanceAtlas(probeGrid, -dirToProbe);
        float mean = depthMoments.x;
        float variance = max(0.02, abs(depthMoments.y - mean * mean));

        float chebyshevW = 1.0;
        if (dist > mean) {
            float diff = dist - mean;
            chebyshevW = variance / (variance + diff * diff);
            chebyshevW = max(0.0, chebyshevW * chebyshevW * chebyshevW); // 3제곱으로 강하게 차단
        }
        weight *= max(0.0001, chebyshevW);

        // 3-C. 극소 가중치 크러시(Crush Threshold)로 잔여 빛샘 제거
        const float crushThreshold = 0.2;
        if (weight < crushThreshold) {
            weight *= (weight * weight) / (crushThreshold * crushThreshold);
        }

        // 3-D. 프로브 Irradiance 아틀라스에서 표면 법선 N 방향 샘플링
        float3 probeIrr = sampleProbeIrradianceAtlas(probeGrid, N);
        sumIrradiance += probeIrr * weight;
        sumWeight += weight;
    }

    if (sumWeight < 1e-5) return float3(0.0, 0.0, 0.0);
    return (sumIrradiance / sumWeight);
}
```

---

## 4. 구현 시 흔한 실수 및 제약 사항 (Pitfalls)

1. **Octahedral 보더 미복사**: `8×8` 타일 안에 `6×6` 유효 텍셀을 쓸 때 UV 매핑에서 1px 보더를 고려하지 않으면 하드웨어 Bilinear 샘플링 시 인접 프로브의 색이 섞입니다.
2. **Chebyshev 방향 부호 반전**: 깊이 아틀라스는 **프로브 중심에서 바깥쪽 방향**으로 기록되므로, 샘플링 시 반드시 **`-dirToProbe` (프로브 → 셰이딩 포인트 방향)**로 조회해야 합니다.
3. **무한 바운스 에너지 폭주**: Hit 셰이딩에서 이전 프레임 DDGI를 더할 때 `albedo / PI` 정규화나 `< 1.0` 감쇠 계수를 빼먹으면 흰 방에서 밝기가 무한대로 발산합니다.
4. **동기화 및 배리어 누락**: Pass 2에서 **이전 프레임** 아틀라스를 읽고 Pass 3에서 갱신하므로, 같은 텍스처에 동시 읽기/쓰기를 하지 말고 패스 간 UAV 배리어(또는 더블 버퍼링)를 명확히 두세요.
5. **얇은 벽(단일 복셀/평면) 빛샘**: `normalBias`가 벽 두께보다 크면 `biasedPos`가 벽 반대편으로 뚫고 나가 빛샘이 발생합니다. `normalBias`는 최소 벽 두께의 절반 이하로 유지하세요.

---

## 5. 3D 구현 검증 체크리스트

엔진에 3D DDGI를 통합한 뒤 아래 5개 테스트 씬으로 동작을 검증하세요.

- [ ] **빛샘 방지 테스트 (Thin Wall Room)**: 밝은 야외와 어두운 밀폐 방을 얇은 벽(1~2 복셀 또는 얇은 메시)으로 분리했을 때, Chebyshev 테스트 OFF 시 빛이 새고 ON 시 완전히 차단되는지 확인.
- [ ] **코넬 박스 색 번짐 (Color Bleeding)**: 빨간 벽과 파란 벽 사이의 흰색 바닥/박스 측면에 붉은·푸른 간접광이 자연스럽게 물드는지 확인.
- [ ] **다중 바운스 수렴 (Multi-Bounce / Cave)**: 직사광이 닿지 않는 L자 복도나 동굴 안쪽이 2차·3차 바운스로 은은하게 밝혀지고, 발산(하얗게 타버림) 없이 수렴하는지 확인.
- [ ] **프로브 오프셋 검증**: 벽 경계에 걸친 프로브를 구체로 디버그 렌더링했을 때 벽 내부에 갇힌 프로브가 빈 공간으로 밀려나 있는지 확인.
- [ ] **Octahedral 보더 이음새 검증**: 구체(Sphere) 메시를 프로브 근처에 두고 회전시켰을 때 8면체 축 경계(±X, ±Y, ±Z 평면)에서 검은 줄이나 색 튐이 없는지 확인.
