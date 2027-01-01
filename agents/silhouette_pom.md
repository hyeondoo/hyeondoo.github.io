# AGENTS.md — 3D Silhouette POM & Pixel Depth Offset (`SV_Depth`) 구현 명세서

이 문서는 AI 코딩 에이전트가 **실제 3D GPU 렌더링 엔진(DirectX 12 / Vulkan, 디퍼드 G-Buffer 또는 포워드+ 파이프라인)**에 **로우폴리 메시 기반 Silhouette Parallax Occlusion Mapping (실루엣 POM)**, **하이트필드 자체 그림자(Self-Shadowing)**, 그리고 **Pixel Depth Offset (`SV_Depth` 깊이 버퍼 재작성)** 파이프라인을 정확하게 구현할 수 있도록 작성된 기술 명세서입니다.

> **2D 시뮬레이터와의 관계**: 같은 아카이브의 [`silhouette_pom.html`](../silhouette_pom.html)은 이 **3D Silhouette POM + PDO 파이프라인**의 기하학적 원리와 대표 글리치(계단 현상, 프리즘 쉘 클리핑, Early-Z 트레이드오프)를 사람이 직관적으로 실험할 수 있도록 2D 단면으로 시각화한 학습용 시뮬레이터입니다. 실제 3D 엔진 구현 시에는 아래의 **3D GPU 명세와 2D↔3D 대응표**를 기준으로 구현하세요.

---

## 1. 핵심 개념 및 2D 시뮬레이터 ↔ 3D 실전 엔진 대응표

Silhouette POM + PDO는 수만~수십만 폴리곤의 테셀레이션/변위(Displacement) 없이 **단 몇 개의 로우폴리 삼각형과 1채널 하이트맵(`BC4`)**만으로 ① 돌출부가 오목한 틈새를 가리는 시차 차폐, ② 폴리곤 외곽선이 실제 돌 모양으로 쪼개지는 실루엣 변화, ③ 하이트필드 내부 자체 그림자, ④ 타 오브젝트와 돌 단위까지 정확히 맞물리는 하드웨어 Z-버퍼 교차를 동시에 달성합니다.

| 구성 요소 | 2D 학습 시뮬레이터 (`silhouette_pom.html`) | 3D 실전 GPU 엔진 구현 (HLSL / GLSL) |
| :--- | :--- | :--- |
| **기본 메시** | 3-세그먼트 2D 폴리라인 (`B_0..B_3`, 4 정점) | 3D 로우폴리 삼각형 메시 (`Position`, `ShadingNormal`, `Tangent`, `UV`, `ExtrudeNormal`) |
| **돌출 볼륨 (Prism Shell)** | 정점 마이터 법선으로 확장한 2D 사다리꼴 쿼드 (`Quad_0..2`) | 삼각형 외곽 쉘(`P + N_ext * h`) + 외곽 경계 측면 핀(Side Fin Quads)으로 구성된 **3D 프리즘 볼륨** (오프라인 임포터 또는 Mesh Shader 생성) |
| **공간 매개변수화** | 사다리꼴 내부 선형 높이 `h` 및 세그먼트 비율 `u` | 비직교 탄젠트 프레임(`T, B, N`) 메트릭 보정 또는 **3D 일반화 프리즘 무게중심 좌표 `(u, v, w)`** (곡면 코너 UV 왜곡/수영 현상 방지) |
| **하이트맵 & 필터링** | 256-샘플 1D 배열 선형 보간 (`sampleHeight(u)`) | 2D 밉맵 하이트맵 텍스처 (`BC4_UNORM` 단일 채널 또는 `RGBA` 패킹) + **루프 외부 `ddx`/`ddy` 기반 `SampleGrad`** (이방성 필터링 보존) |
| **레이마칭 & 교차 정밀화** | 고정/슬라이더 분할 `N` 스텝 + 직전/현재 구간 선형 보간 | 입사각 적응형 스텝(`lerp(maxSteps, minSteps, abs(dot(V, N)))`) + **선형/할선(Secant) 교차 보간** + TAA 블루노이즈 위상 지터 |
| **외곽 실루엣 절단** | 사다리꼴 상단/양끝 경계 이탈 시 픽셀 폐기 (`discard`) | 프리즘 슬랩 상단(`h > 1`) 또는 UV 아일랜드 유효 범위 `[uvMin, uvMax]` 이탈 시 **`clip(-1)` / `discard`** |
| **자체 그림자** | 히트 지점 `P_hit`에서 광원 방향 2차 하이트필드 마칭 | 탄젠트 공간 광원 벡터 `L_TS`를 따라 마칭하는 **접촉 경화(Contact-Hardening) 하이트필드 소프트 섀도우** |
| **깊이 버퍼 교차 (PDO)** | 카메라 레이 거리 `wallZ = hitDist` 재기록 및 박스 Z-테스트 | 재구성된 월드 히트 좌표 `worldHitPos`의 클립 투영 깊이 재계산 + **보수적 깊이 출력(`SV_DepthLessEqual` in Reverse-Z)**으로 GPU Early-Z 보존 |

---

## 2. 3D 데이터 구조 및 GPU 리소스 레이아웃

### 2.1 머티리얼 상수 버퍼 (`cbuffer MaterialPOMParams`)
16바이트 정렬(Constant Buffer Packing Rule)을 준수하여 구성합니다.

```hlsl
cbuffer MaterialPOMParams : register(b2)
{
    float4 uvIslandBounds;      // xy: uvMin, zw: uvMax (아틀라스 타일 또는 실루엣 클리핑 경계, 타일링 벽면은 [-1e6, 1e6])
    float  heightScaleMeters;   // 월드 단위(m) 최대 돌출 높이 (예: 0.08 ~ 0.20m)
    int    minRaySteps;         // 정면 응시(dot(V,N)≈1) 최소 스텝 수 (권장: 8 ~ 12)
    int    maxRaySteps;         // 비스듬한 각도(dot(V,N)≈0) 최대 스텝 수 (권장: 24 ~ 48)
    int    shadowSteps;         // 자체 그림자 레이 스텝 수 (권장: 8 ~ 16, 0이면 비활성)

    float  shadowSoftness;      // 반그림자(Penumbra) 퍼짐 계수 (권장: 2.0 ~ 6.0)
    float  maxParallaxTan;      // 극단적 스침 각도에서 레이 발산 방지용 최대 기울기 제한 (권장: 3.5 ~ 5.0)
    float  taaJitterScale;      // TAA/업스케일러 활성 시 레이 시작 위상 지터 강도 (0.0 또는 1.0)
    uint   pomFlags;            // bit 0: EnableSilhouetteClip, bit 1: EnablePDO, bit 2: IsTiledShell

    uint   frameIndex;          // 시간적 지터용 프레임 카운터
    float3 _pad0;
};
```

### 2.2 수밀(Watertight) 프리즘 쉘 정점 구조체 및 오프라인 생성 규칙
곡면이나 각진 모서리에서 인접 삼각형의 프리즘 쉘이 갈라지는 균열(Corner Cracking)을 막으려면, **조명 계산용 법선(`shadingNormal`)과 쉘 돌출용 법선(`extrudeNormal`)을 반드시 분리**해야 합니다.

```hlsl
struct PrismShellVertex
{
    float3 basePos       : POSITION0;   // 원본 로우폴리 정점 위치 (h = 0 바닥 기준면)
    float3 shadingNormal : NORMAL0;     // 하드 에지/스무딩 그룹이 반영된 셰이딩 법선
    float4 tangent       : TANGENT0;    // xyz: 탄젠트 벡터, w: 바이탄젠트 부호 (+1 / -1)
    float3 extrudeNormal : NORMAL1;     // 동일 위치(Position-Welded) 정점들의 면 법선 평균 (수밀 돌출 벡터!)
    float2 uv            : TEXCOORD0;   // 기본 텍스처 UV
    float2 uvScaleMeters : TEXCOORD1;   // (|dP/du|, |dP/dv|) 월드 미터 대비 UV 변화율 (비균일 스케일 보정)
    float  shellHeight01 : TEXCOORD2;   // 외곽 상단 쉘 정점 = 1.0, 측면 핀(Fin) 하단 정점 = 0.0
};
```

#### 프리즘 쉘 & 측면 핀(Side Fin) 메시 생성 규칙 (임포터 또는 Mesh Shader)
1. **동일 위치 정점 병합 돌출 벡터 (`extrudeNormal`)**:
   - UV 심(Seam)이나 하드 노멀 때문에 정점 버퍼에서 인덱스가 분리되어 있더라도, **월드/로컬 위치 좌표가 동일한(`|P_a - P_b| < 1e-5`) 모든 정점은 동일한 평균 외곽 방향 `extrudeNormal`**을 공유해야 합니다.
   - 볼록 코너에서 슬랩 두께 손실을 막기 위해 마이터 스케일 `miter = clamp(1.0 / max(dot(avgN, faceN), 0.35), 1.0, 2.5)`를 곱해 `extrudeNormal`에 저장합니다.
2. **상단 쉘(Top Shell)과 측면 핀(Side Fins)**:
   - 원본 삼각형 `(V_0, V_1, V_2)`를 `shellHeight01 = 1.0`으로 복제해 외곽 상단 삼각형 `(V'_0, V'_1, V'_2)`를 생성합니다 (`P'_i = P_i + extrudeNormal_i * heightScaleMeters`).
   - 메시의 열린 외곽 경계 에지(Open Boundary Edge) 또는 UV 아일랜드 단절 에지 `(V_a, V_b)`마다 사각형 측면 핀 `(V_a, V_b, V'_b, V'_a)`(삼각형 2개, 하단 `shellHeight01 = 0.0`, 상단 `1.0`)을 추가해야 측면에서 바라볼 때 쉘 내부가 뚫려 보이지 않습니다.

### 2.3 텍스처 패킹 및 밉맵 생성 규격
| 텍스처 슬롯 | 권장 포맷 | 저장 채널 | 밉맵(Mipmap) 주의사항 |
| :--- | :--- | :--- | :--- |
| `t0: AlbedoRoughnessTex` | `BC7_UNORM_SRGB` (또는 알파 분리) | `RGB`: BaseColor, `A`: Roughness | 표준 카이저/박스 다운샘플 |
| `t1: NormalMapTex` | `BC5_UNORM` | `RG`: Tangent Normal XY (`Z` 재구성) | 법선 정규화 후 Toksvig 거칠기 보정 권장 |
| `t2: HeightAOTex` | `BC4_UNORM` (단독) 또는 `BC5_UNORM` | `R`: Height (`0`=최하단 틈새, `1`=최상단 돌출), `G`: Cavity AO | 일반 평균 밉맵 사용 시 원거리에서 뾰족한 돌 봉우리가 낮아져 실루엣이 수축함. **`max(avg, peak * 0.85)` 보수적 다운샘플링** 권장 |

---

## 3. 패스별 3D GPU 셰이더 파이프라인 & 실전 HLSL 구현

디퍼드 렌더러의 **G-Buffer Base Pass** (또는 포워드 불투명 패스) 단일 드로우콜 안에서 아래 4단계를 연속 수행합니다.

### Pass 1. 프리즘 쉘 정점 돌출 및 메트릭 보정 탄젠트 공간 구성
UV 아일랜드마다 텍셀 밀도(`meters per UV`)가 다를 때 단순 정규화된 `normalize(T)`, `normalize(B)`를 쓰면 돌출 높이와 가로 시차 비율이 깨집니다. 월드 미터 단위의 시선 벡터를 정확한 `(Δu, Δv, Δh)` 비율로 변환해야 합니다.

```hlsl
struct VSOutput
{
    float4 clipPos        : SV_POSITION;
    float3 worldShellPos  : TEXCOORD0;  // 현재 래스터라이즈된 프리즘 쉘 표면의 월드 좌표
    float3 worldNormal    : TEXCOORD1;
    float3 worldTangent   : TEXCOORD2;
    float3 worldBitangent : TEXCOORD3;
    float2 uv             : TEXCOORD4;
    float2 uvScaleMeters  : TEXCOORD5;  // UV 1.0 변화당 월드 길이(m)
    float  entryHeight01  : TEXCOORD6;  // 상단 쉘 = 1.0, 측면 핀 = 보간된 [0, 1] 높이
};

VSOutput VS_SilhouettePOM(PrismShellVertex vin)
{
    VSOutput vout;

    // 1. 수밀 extrudeNormal을 따라 바깥쪽으로 프리즘 쉘 정점 돌출
    float3 localShellPos = vin.basePos + vin.extrudeNormal * (heightScaleMeters * vin.shellHeight01);
    float4 worldPos4     = mul(ObjectToWorld, float4(localShellPos, 1.0));

    vout.worldShellPos  = worldPos4.xyz;
    vout.clipPos        = mul(ViewProj, worldPos4);

    // 2. 월드 공간 TBN 변환
    float3 N = normalize(mul((float3x3)ObjectToWorldInverseTranspose, vin.shadingNormal));
    float3 T = normalize(mul((float3x3)ObjectToWorld, vin.tangent.xyz));
    // 그람-슈미트 직교화로 비직교 왜곡 완화 후 바이탄젠트 생성
    T = normalize(T - N * dot(T, N));
    float3 B = cross(N, T) * vin.tangent.w;

    // 오브젝트 균일/비균일 스케일을 uvScaleMeters에 반영
    float3 objScale = float3(
        length(ObjectToWorld[0].xyz),
        length(ObjectToWorld[1].xyz),
        length(ObjectToWorld[2].xyz)
    );
    float uniformScale = (objScale.x + objScale.y + objScale.z) / 3.0;

    vout.worldNormal    = N;
    vout.worldTangent   = T;
    vout.worldBitangent = B;
    vout.uv             = vin.uv;
    vout.uvScaleMeters  = max(vin.uvScaleMeters * uniformScale, float2(1e-4, 1e-4));
    vout.entryHeight01  = vin.shellHeight01;
    return vout;
}
```

---

### Pass 2. 적응형 Steep POM 레이마칭 + `SampleGrad` + 선형/할선 정밀화
**핵심 규칙**: 동적 루프(`[loop]`) 내부에서 `Sample()`을 호출하면 스레드 분기 시 하드웨어 쿼드 미분(`ddx`, `ddy`)이 깨져 밉맵 레벨이 최고/최저로 튀거나 컴파일러 경고가 발생합니다. **반드시 루프 진입 전에 `ddx(uv)`, `ddy(uv)`를 계산해 `SampleGrad`로 조회하세요.**

```hlsl
Texture2D<float2> HeightAOTex       : register(t2);
SamplerState      AnisoWrapSampler  : register(s0);

// 블루노이즈 대체용 Interleaved Gradient Noise (TAA 시간적 위상 지터)
float InterleavedGradientNoise(float2 pixelPos, uint frameIdx)
{
    pixelPos += float(frameIdx % 64u) * 5.588238f;
    return frac(52.9829189f * frac(0.06711056f * pixelPos.x + 0.00583715f * pixelPos.y));
}

struct POMHitResult
{
    float2 uvHit;
    float  hitHeight01;       // 최종 교차 높이 [0, 1]
    float  rayDistMeters;     // 프리즘 진입점(worldShellPos)으로부터 실제 전진한 월드 거리(m)
    bool   discarded;         // 프리즘 쉘을 관통해 허공으로 빠져나갔는지 여부
};

POMHitResult TraceHeightfieldPOM(
    float2 entryUV,
    float  entryHeight01,     // 상단 쉘에서 진입 시 1.0, 측면 핀에서 진입 시 [0, 1]
    float3 viewRayDirWorld,   // normalize(worldShellPos - cameraWorldPos) : 카메라 → 표면 진행 방향
    float3 T, float3 B, float3 N,
    float2 uvScaleMeters,
    float2 svPositionXY)
{
    POMHitResult res;
    res.uvHit         = entryUV;
    res.hitHeight01   = entryHeight01;
    res.rayDistMeters = 0.0;
    res.discarded     = false;

    // 1. 동적 루프 진입 전 화면 공간 UV 그래디언트 선계산 (필수!)
    float2 uvDDX = ddx(entryUV);
    float2 uvDDY = ddy(entryUV);

    // 2. 월드 진행 방향 벡터를 미터(m) 단위 로컬 탄젠트 성분으로 분해
    // viewRayDirWorld는 카메라에서 표면 안쪽으로 향하므로 정상 진입 시 rayLocalMeters.z < 0
    float3 rayLocalMeters = float3(
        dot(viewRayDirWorld, T),
        dot(viewRayDirWorld, B),
        dot(viewRayDirWorld, N)
    );

    // 높이 h가 1.0 -> 0.0 (heightScaleMeters 만큼 안쪽)으로 내려갈 때의 UV 이동량 계산
    // 만약 시선이 표면과 거의 평행하거나 아래에서 위로 향하는 경우(비스듬한 외곽 핀 진입 포함) 처리
    float absNz = abs(rayLocalMeters.z);
    int numSteps = (int)lerp((float)maxRaySteps, (float)minRaySteps, saturate(absNz));

    // 프리즘 슬랩 [0, 1] 구간에서 레이가 빠져나가는 최대 전진 거리(m) 계산
    // rayLocalMeters.z < 0 이면 바닥(h=0)까지 거리, > 0 이면 상단 쉘(h=1)까지 거리
    float maxTravelMeters;
    if (rayLocalMeters.z < -1e-4)
    {
        maxTravelMeters = (entryHeight01 * heightScaleMeters) / (-rayLocalMeters.z);
    }
    else if (rayLocalMeters.z > 1e-4)
    {
        maxTravelMeters = ((1.0 - entryHeight01) * heightScaleMeters) / rayLocalMeters.z;
    }
    else
    {
        maxTravelMeters = heightScaleMeters * maxParallaxTan;
    }
    // 극단적 스침 각도에서의 무한 레이 폭주 제한
    maxTravelMeters = min(maxTravelMeters, heightScaleMeters * maxParallaxTan / max(entryHeight01, 0.25));

    float  stepMeters = maxTravelMeters / (float)numSteps;
    float2 stepUV     = (rayLocalMeters.xy / uvScaleMeters) * stepMeters;
    float  stepH      = (rayLocalMeters.z / max(heightScaleMeters, 1e-5)) * stepMeters;

    // 3. 선택적 TAA 위상 지터 (계단 현상을 시간적 슈퍼샘플링으로 분산)
    float jitter = (taaJitterScale > 0.0) ? (InterleavedGradientNoise(svPositionXY, frameIndex) - 0.5) : 0.0;
    float initPhase = saturate(jitter / (float)numSteps);

    float2 currUV     = entryUV + stepUV * (initPhase * (float)numSteps);
    float  currRayH   = entryHeight01 + stepH * (initPhase * (float)numSteps);
    float  currMeters = stepMeters * (initPhase * (float)numSteps);

    float2 prevUV     = entryUV;
    float  prevRayH   = entryHeight01;
    float  prevMeters = 0.0;

    float currMapH = HeightAOTex.SampleGrad(AnisoWrapSampler, currUV, uvDDX, uvDDY).r;
    float prevMapH = currMapH;

    // 진입 즉시 이미 하이트필드 아래인 경우 (예: 측면 핀 하단 진입 또는 heightScale 초과)
    bool hit = (currRayH <= currMapH);

    [loop]
    for (int i = 0; i < numSteps && !hit; ++i)
    {
        prevUV     = currUV;
        prevRayH   = currRayH;
        prevMapH   = currMapH;
        prevMeters = currMeters;

        currUV     += stepUV;
        currRayH   += stepH;
        currMeters += stepMeters;

        // 실루엣 클리핑 활성 시: 프리즘 상단(h > 1.0) 또는 UV 아일랜드 밖으로 나가면 즉시 탈출 -> discard
        if ((pomFlags & 1u) != 0u)
        {
            bool outOfUV = any(currUV < uvIslandBounds.xy) || any(currUV > uvIslandBounds.zw);
            if (currRayH > 1.001 || outOfUV)
            {
                res.discarded = true;
                return res;
            }
        }

        currMapH = HeightAOTex.SampleGrad(AnisoWrapSampler, currUV, uvDDX, uvDDY).r;
        if (currRayH <= currMapH)
        {
            hit = true;
        }
    }

    // 루프 끝까지 히트하지 못한 경우: 바닥(h <= 0) 도달이면 바닥 클램프, 허공 이탈이면 discard
    if (!hit)
    {
        if ((pomFlags & 1u) != 0u && currRayH > 0.005)
        {
            res.discarded = true;
            return res;
        }
        res.uvHit         = currUV;
        res.hitHeight01   = max(currRayH, 0.0);
        res.rayDistMeters = currMeters;
        return res;
    }

    // 4. 직전 스텝(prev: rayH > mapH)과 현재 스텝(curr: rayH <= mapH) 사이 선형/할선 교차 보간
    float prevDiff = prevRayH - prevMapH;   // >= 0
    float currDiff = currMapH - currRayH;   // >= 0
    float denom    = prevDiff + currDiff;
    float t        = (denom > 1e-6) ? saturate(prevDiff / denom) : 0.0;

    res.uvHit         = lerp(prevUV, currUV, t);
    res.hitHeight01   = lerp(prevRayH, currRayH, t);
    res.rayDistMeters = lerp(prevMeters, currMeters, t);

    // 보간된 최종 UV가 실루엣 경계 밖인지 마지막으로 검증
    if ((pomFlags & 1u) != 0u)
    {
        if (any(res.uvHit < uvIslandBounds.xy) || any(res.uvHit > uvIslandBounds.zw))
        {
            res.discarded = true;
        }
    }
    return res;
}
```

---

### Pass 3. 실루엣 경계 `discard` 및 접촉 경화(Contact-Hardening) 자체 그림자
히트 지점 `(uvHit, hitHeight01)`에서 광원 방향으로 하이트필드를 역마칭해 이웃한 돌출부에 가려지는 틈새 그늘을 계산합니다. 가까운 차폐물일수록 그림자 경계가 날카롭고 멀수록 부드러워지도록 `stepRatio`로 나눈 최대 고도각 차이를 누적합니다.

```hlsl
float ComputePOMSelfShadow(
    float2 uvHit,
    float  hitHeight01,
    float3 lightDirWorld,     // 표면 -> 광원 단위 벡터
    float3 T, float3 B, float3 N,
    float2 uvScaleMeters,
    float2 uvDDX, float2 uvDDY)
{
    if (shadowSteps <= 0) return 1.0;

    float3 lightLocal = float3(
        dot(lightDirWorld, T),
        dot(lightDirWorld, B),
        dot(lightDirWorld, N)
    );

    // 광원이 기본 평면 뒤쪽이면 그림자 처리
    if (lightLocal.z <= 0.02) return 0.0;

    // 현재 높이 hitHeight01에서 프리즘 상단(h = 1.0)을 빠져나갈 때까지의 거리
    float remainHeightMeters = max(1.0 - hitHeight01, 0.0) * heightScaleMeters;
    if (remainHeightMeters <= 1e-4) return 1.0; // 이미 최상단 돌 봉우리

    float maxShadowMeters = min(remainHeightMeters / lightLocal.z, heightScaleMeters * maxParallaxTan);
    float stepMeters      = maxShadowMeters / (float)shadowSteps;

    float2 stepUV = (lightLocal.xy / uvScaleMeters) * stepMeters;
    float  stepH  = (lightLocal.z / max(heightScaleMeters, 1e-5)) * stepMeters;

    // 자기 자신 충돌 방지를 위한 반 스텝 바이어스
    float2 sampleUV = uvHit + stepUV * 0.5;
    float  rayH     = hitHeight01 + stepH * 0.5;
    float  maxBlockerSlope = 0.0;

    [loop]
    for (int s = 0; s < shadowSteps; ++s)
    {
        if (rayH >= 1.0) break;

        float mapH = HeightAOTex.SampleGrad(AnisoWrapSampler, sampleUV, uvDDX, uvDDY).r;
        float heightDiff = mapH - rayH;
        if (heightDiff > 0.0)
        {
            // 가까운 돌에 막힐수록 분모가 작아져 강한(날카로운) 차폐 형성
            float progress = ((float)s + 0.5) / (float)shadowSteps;
            maxBlockerSlope = max(maxBlockerSlope, (heightDiff / max(progress, 0.15)) * shadowSoftness);
        }

        sampleUV += stepUV;
        rayH     += stepH;
    }

    return saturate(1.0 - maxBlockerSlope);
}
```

---

### Pass 4. Pixel Depth Offset (`SV_Depth`) 보수적 깊이 출력 & 모션 벡터 재투영
외곽 프리즘 쉘(`worldShellPos`)에서 시작해 카메라 시선을 따라 **항상 카메라로부터 멀어지는 안쪽 방향(`rayDistMeters >= 0`)**으로만 히트 지점이 이동합니다.

> **Early-Z 보존 핵심 원리**:
> - 무제한 `out float depth : SV_Depth`를 선언하면 픽셀이 앞쪽으로 튀어나올 가능성 때문에 GPU가 래스터라이즈 직후의 **Early-Z / Hi-Z 컬링을 완전히 비활성화**합니다.
> - 반면 외곽 프리즘 쉘을 먼저 돌출시키고 픽셀 깊이를 **항상 카메라에서 더 먼 쪽으로만 밀어 넣으면**, 전경 벽이나 캐릭터에 이미 가려진 프리즘 쉘 픽셀은 안쪽으로 밀려나도 여전히 가려져 있습니다.
> - 따라서 **Reverse-Z(`1.0`=Near, `0.0`=Far, `GREATER_EQUAL`)에서는 `SV_DepthLessEqual`**, **Standard-Z(`0.0`=Near, `1.0`=Far, `LESS_EQUAL`)에서는 `SV_DepthGreaterEqual`** 시맨틱을 선언하면 **GPU 하드웨어 Early-Z 오클루전 컬링이 그대로 유지**됩니다!

```hlsl
struct PSGBufferOutput
{
    float4 albedoRoughness : SV_Target0;
    float4 worldNormalAO   : SV_Target1;
    float2 motionVectors   : SV_Target2; // TAA / DLSS / FSR2+ 용 화면 공간 속도 벡터
#if defined(USE_STANDARD_Z)
    float  outDepth        : SV_DepthGreaterEqual; // Standard-Z (0=Near, 1=Far): 깊이값 증가만 허용
#else
    float  outDepth        : SV_DepthLessEqual;    // Reverse-Z (1=Near, 0=Far): 깊이값 감소만 허용
#endif
};

PSGBufferOutput PS_SilhouettePOM_GBuffer(VSOutput pin)
{
    PSGBufferOutput pout;

    float3 toSurface   = pin.worldShellPos - CameraWorldPos;
    float  shellDist   = length(toSurface);
    float3 viewRayDir  = toSurface / max(shellDist, 1e-5);

    // 1. 프리즘 내부 POM 레이마칭
    POMHitResult pom = TraceHeightfieldPOM(
        pin.uv,
        pin.entryHeight01,
        viewRayDir,
        pin.worldTangent,
        pin.worldBitangent,
        pin.worldNormal,
        pin.uvScaleMeters,
        pin.clipPos.xy
    );

    // 프리즘 외곽 허공으로 이탈한 픽셀 폐기 -> 실제 돌 모양 외곽 실루엣 형성
    if (pom.discarded)
    {
        discard;
    }

    // 2. 실제 돌 표면의 3D 월드 좌표 재구성 (반드시 rayDistMeters >= 0 보장!)
    float  safeOffsetMeters = max(pom.rayDistMeters, 0.0);
    float3 worldHitPos      = pin.worldShellPos + viewRayDir * safeOffsetMeters;

    // 3. Pixel Depth Offset (SV_Depth) 클립 공간 투영
    float3 depthTargetPos = ((pomFlags & 2u) != 0u) ? worldHitPos : pin.worldShellPos;
    float4 clipHit        = mul(ViewProj, float4(depthTargetPos, 1.0));
    float  ndcDepth       = saturate(clipHit.z / clipHit.w);

    // 부동소수점 반올림 오차로 보수적 깊이 계약을 위반하지 않도록 쉘 깊이와 min/max 클램프
#if defined(USE_STANDARD_Z)
    pout.outDepth = max(ndcDepth, pin.clipPos.z);
#else
    pout.outDepth = min(ndcDepth, pin.clipPos.z);
#endif

    // 4. 루프 밖 미분값을 재사용해 보정된 UV에서 머티리얼 & 법선 샘플링
    float2 uvDDX = ddx(pin.uv);
    float2 uvDDY = ddy(pin.uv);

    float4 albedoRough = AlbedoRoughnessTex.SampleGrad(AnisoWrapSampler, pom.uvHit, uvDDX, uvDDY);
    float2 normalXY    = NormalMapTex.SampleGrad(AnisoWrapSampler, pom.uvHit, uvDDX, uvDDY).rg * 2.0 - 1.0;
    float  normalZ     = sqrt(saturate(1.0 - dot(normalXY, normalXY)));
    float  cavityAO    = HeightAOTex.SampleGrad(AnisoWrapSampler, pom.uvHit, uvDDX, uvDDY).g;

    float3 worldN = normalize(
        pin.worldTangent   * normalXY.x +
        pin.worldBitangent * normalXY.y +
        pin.worldNormal    * normalZ
    );

    // 자체 그림자를 G-Buffer 직사광 마스크 또는 AO에 결합 (포워드에서는 직사광에 직접 곱함)
    float selfShadow = ComputePOMSelfShadow(
        pom.uvHit, pom.hitHeight01, MainLightDirWorld,
        pin.worldTangent, pin.worldBitangent, pin.worldNormal,
        pin.uvScaleMeters, uvDDX, uvDDY
    );

    // 5. TAA / 업스케일러 고스팅 방지를 위한 변위 좌표 기준 모션 벡터 계산
    // 정적 오브젝트 기준: worldHitPos를 현재/이전 ViewProj로 투영 (동적 메시는 로컬 오프셋으로 PrevObjectToWorld 적용)
    float4 currClipNoJitter = mul(ViewProjNoJitter, float4(worldHitPos, 1.0));
    float4 prevClipNoJitter = mul(PrevViewProjNoJitter, float4(worldHitPos, 1.0));
    float2 currUVScreen     = (currClipNoJitter.xy / currClipNoJitter.w) * float2(0.5, -0.5) + 0.5;
    float2 prevUVScreen     = (prevClipNoJitter.xy / prevClipNoJitter.w) * float2(0.5, -0.5) + 0.5;

    pout.albedoRoughness = albedoRough;
    pout.worldNormalAO   = float4(worldN * 0.5 + 0.5, cavityAO * selfShadow);
    pout.motionVectors   = currUVScreen - prevUVScreen;
    return pout;
}
```

---

## 4. 구현 시 흔한 실수 및 글리치 해결책 (Common Pitfalls & Glitch Mitigations)

1. **동적 `[loop]` 내부 `Sample()` 사용으로 인한 밉맵 아티팩트**:
   - 픽셀마다 레이마칭 종료 스텝이 다르므로 루프 내부에서 일반 `Sample()`을 호출하면 `2×2` 픽셀 쿼드의 암시적 미분이 깨져 돌 표면에 격자 모양의 검은 점선(Mip Seam Noise)이 생깁니다. 반드시 루프 밖에서 구한 `ddx(pin.uv), ddy(pin.uv)`로 `SampleGrad`를 호출하세요.
2. **하드 노멀 코너에서의 프리즘 쉘 균열 (Prism Seam Tearing)**:
   - 벽 모서리(`90°` 코너)에서 `shadingNormal`을 그대로 사용해 정점을 돌출시키면 두 면의 상단 쉘이 서로 다른 방향으로 벌어져 모서리에 V자 빈틈이 뚫립니다. 위치가 같은 정점들은 반드시 병합된 평균 마이터 방향 `extrudeNormal`로 함께 이동시켜 프리즘 모서리를 수밀(Watertight)하게 닫아야 합니다.
3. **돌출 스케일(`heightScale`)이 프리즘 쉘 두께를 초과할 때의 평면 절단 (Shell Clipping)**:
   - 머티리얼 파라미터에서 하이트맵 진폭을 정점 돌출량보다 크게 올리면 봉우리 상단이 프리즘 쉘 천장에 부딪혀 칼로 자른 듯 평평하게 잘립니다. 정점 셰이더의 돌출량과 픽셀 셰이더의 `heightScaleMeters`는 항상 동일한 상수 버퍼 변수를 공유해야 합니다.
4. **무제한 `SV_Depth`로 인한 Early-Z 절벽 및 오버드로우 폭발**:
   - 기본 메시(`h = 0`)에서 깊이를 카메라 쪽으로 당기는(`depth closer`) 방식을 쓰면 전경 차폐물에 가려진 벽까지 비싼 32스텝 레이마칭이 전부 실행됩니다. 반드시 **외곽 프리즘 쉘(`h = 1`)을 래스터라이즈하고 안쪽(`depth farther`)으로만 밀어 넣으며 `SV_DepthLessEqual`(Reverse-Z)**을 지정하세요. (단, 근거리 카메라가 프리즘 쉘 내부로 파고들면 근평면 클리핑으로 구멍이 나므로 카메라 거리 `< 0.5m` 이내에서는 내벽 캡 또는 높이 감쇠 페이드를 적용하세요.)
5. **TAA / DLSS / FSR 적용 시 비스듬한 각도의 수영 현상 (Parallax Swimming & Ghosting)**:
   - 일반 G-Buffer 모션 벡터는 프리즘 쉘 표면(`worldShellPos`)의 이동 속도를 기록하므로, 실제 화면에 그려진 안쪽 돌(`worldHitPos`)의 시차 이동량과 불일치해 카메라 이동 시 돌 무늬가 심하게 뭉개집니다. 반드시 Pass 4의 5번 단계처럼 **재구성된 `worldHitPos`를 기준으로 모션 벡터를 출력**하세요.

---

## 5. 3D 엔진 통합 검증 체크리스트

엔진에 Silhouette POM + PDO 파이프라인을 통합한 뒤 아래 5개 항목으로 정상 동작을 검증하세요.

- [ ] **코너 실루엣 돌출 및 수밀성 검증**: `90°`로 꺾인 2폴리곤 석재 기둥 모서리를 하늘 배경으로 비스듬히 바라봤을 때, 모서리 바깥으로 실제 돌 요철 실루엣이 튀어나오고 두 면 사이 코너 이음새에 V자 균열이나 빛샘이 없는지 확인.
- [ ] **교차 오브젝트 하드웨어 Z-버퍼 맞물림 (PDO ON/OFF)**: 평평한 캐릭터 캡슐이나 박스를 석재 벽면에 절반쯤 파고들게 배치했을 때, PDO OFF에서는 일직선으로 잘리던 교차선이 PDO ON에서 돌출된 돌 뒤로 가려지고 오목한 줄눈(Mortar) 틈새 안으로 자연스럽게 파고드는지 확인.
- [ ] **GPU 프로파일러 Early-Z 동작 확인**: RenderDoc / PIX / Nsight에서 석재 벽 앞에 불투명 가림막(Occluder Wall)을 세웠을 때, 가려진 석재 벽 영역의 픽셀 셰이더 실행 횟수가 0(Early-Z Culling 정상 작동)으로 유지되는지 확인.
- [ ] **스침 각도(Grazing Angle) 필터링 및 계단 완화**: 카메라를 벽면과 `10°` 이하의 비스듬한 각도로 붙여서 천천히 이동했을 때, 밉맵 노이즈(검은 점선)가 없고 적응형 스텝(`maxRaySteps`) + TAA 지터로 레이어 계단 현상이 억제되는지 확인.
- [ ] **TAA / 업스케일러 모션 벡터 정합성**: TAA 또는 DLSS/FSR을 켠 상태로 카메라를 좌우로 패닝(Strafe)했을 때, 오목한 줄눈과 돌 모서리에 이중 잔상(Ghosting)이 남지 않고 선명하게 추적되는지 확인.
