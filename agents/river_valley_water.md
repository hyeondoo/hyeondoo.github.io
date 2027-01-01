# AGENTS.md — 오픈월드 강·계곡 수면 렌더링 및 천수 입자(SWE + Vertical Motion) 3D 구현 명세서

이 문서는 AI 코딩 에이전트가 **실제 3D 오픈월드 렌더링 엔진(DirectX 12 / Vulkan / WebGPU 기반 지형·수면 렌더러)**에 **원거리 플로우 맵(Flow Map)부터 근거리 천수 방정식(Shallow Water Equations) 및 수직 물보라 입자(Vertical Motion SWE Particles)까지의 하이브리드 강·계곡 파이프라인**을 정확하게 구현할 수 있도록 작성된 실전 기술 명세서입니다.

> **2D 시뮬레이터와의 관계**: 같은 아카이브의 [`river_valley_water.html`](../river_valley_water.html)은 이 **5단계 강·계곡 수면 렌더링 및 유체 시뮬레이션 파이프라인**의 물리적 인과관계를 사람이 상단 평면도와 하단 수직 단면도로 직관적으로 실험할 수 있도록 구성한 인터랙티브 시뮬레이터입니다. 실제 3D 엔진 구현 시에는 아래의 **3D GPU 데이터 레이아웃, 패스별 Compute/Pixel HLSL 명세, 2D↔3D 대응표**를 기준으로 구현하세요.

---

## 1. 핵심 개념 및 2D 시뮬레이터 ↔ 3D 실전 엔진 대응표

오픈월드의 수 킬로미터에 달하는 굽이치는 계곡과 강 전체를 단일 격자 3D 유체(Navier-Stokes)로 시뮬레이션하는 것은 실시간 프레임 예산(1~2ms 이내)에서 불가능합니다. 실전 엔진은 **1) Beer-Lambert 수심 흡수와 2-Phase 플로우 맵**으로 원거리 전체 강줄기를 비용 거의 0으로 렌더링하고, **2) 카메라 주변 슬라이딩 윈도우(Sliding Clipmap)** 내부에서만 **천수 방정식(SWE) 격자와 수직 운동이 확장된 천수 입자(~250K GPU 입자)**를 구동하여 동적 캐릭터·바위 충돌과 입체적인 폭포수·여울 물보라를 동시에 달성합니다.

| 파이프라인 단계 | 2D 학습 시뮬레이터 (`river_valley_water.html`) | 3D 실전 엔진 구현 (GPU Compute + Water Mesh/Tessellation) |
| :--- | :--- | :--- |
| **1. 기본 수면 광학** | 2D 격자 수심 $h$ 기반 $\exp(-\sigma_{RGB}\cdot h)$ + 시선 프레넬 + 1D UV 스크롤 | 씬 깊이 버퍼(`SceneDepth`)와 수면 픽셀 깊이 차이 기반 **광학 경로 길이(Optical Depth) Beer-Lambert 소멸**, Schlick Fresnel, SSR/Planar 반사 + 전경 깊이 기각 굴절 |
| **2. 플로우 맵 (Flow Map)** | 정적 계곡 지형 기반 2D 속도장 $(U,V)$ + **2-Phase Ping-Pong** 교차 블렌딩 | 스플라인/지형 오프라인 베이킹 `RG16F` 월드 정렬 플로우 맵 + $\phi_0 = \text{frac}(t/T)$, $\phi_1 = \text{frac}(t/T + 0.5)$ 노멀맵/거품 이중 샘플링 |
| **3. 원·근거리 하이브리드 LOD** | 드래그 가능한 원형 활성 영역 `[R_in, R_out]` + 경계 스펀지 플로우 시딩 | 카메라 추적 **Toroidal(환형) 슬라이딩 2D 시뮬레이션 클립맵** (예: `512×512`, 셀 크기 `0.15m~0.25m`) + 외곽 전환 밴드 Dirichlet/Sponge 플로우 맵 매칭 |
| **4. 천수 방정식 (2D SWE)** | 엇갈림 격자(Staggered Grid) $h, (u,v)$ + 동적 바위 충돌 및 유선 입자 | GPU Compute 기반 **Virtual Pipes 또는 Kurganov-Petrova 유한체적 SWE 솔버** (`R32F` 수심 $h$, `RG32F` 유량/유속) + 캐릭터/동적 오브젝트 SDF 배제 볼륨 주입 |
| **5. 수직 운동 입자 & 포말** | 충돌·수렴 구간에서 $+v_z$ 충격량 획득 → 포물선 도약($z > H$) 및 착수 포말 | 최대 **~250K GPU `ShallowWaterParticle`** (`pos.xyz`, `vel.xyz`, `foam`) + 공간 해시/타일 충돌 + 장애물 SDF 경사면 수직 압력 변환 + 탄도 낙하 재결합 및 수면 스플래팅 |

---

## 2. 3D 데이터 구조 및 GPU 리소스 레이아웃

### 2.1 시뮬레이션 및 셰이딩 상수 버퍼 (`cbuffer RiverSimParams`)
```hlsl
cbuffer RiverSimParams : register(b0) {
    float3 cameraWorldPos;        // 카메라 월드 좌표
    float  dt;                    // 프레임 시간 간격 (CFL 안정성을 위해 서브스텝 분할 권장, 예: min(dt, 0.008))

    float2 simOriginWorld;        // 활성 SWE 윈도우의 월드 XZ 최소 코너 (셀 단위 스냅)
    float2 simPrevOriginWorld;    // 이전 프레임 윈도우 월드 XZ 최소 코너 (Toroidal 스크롤 오프셋 계산용)
    uint2  simGridSize;           // SWE 격자 해상도 (예: uint2(512, 512))
    float  cellSize;              // 격자 셀 월드 크기 (예: 0.2m -> 102.4m x 102.4m 커버)
    float  invCellSize;           // 1.0 / cellSize

    float2 worldFlowBoundsMin;    // 베이크된 정적 지형/플로우맵 월드 XZ 최소 범위
    float2 worldFlowBoundsInvSize;// 1.0 / (worldFlowBoundsMax - worldFlowBoundsMin)

    float  simInnerRadius;        // 완전 시뮬레이션 반경 R_in (예: 38.0m)
    float  simOuterRadius;        // 원거리 플로우맵 전환 완료 반경 R_out (예: 50.0m)
    float  gravity;               // 중력 가속도 (9.81 m/s^2)
    float  bedFriction;           // 바닥 마찰 감쇠 계수 (Manning/Chezy 근사, 예: 0.02 ~ 0.08)

    float  flowCyclePeriod;       // 2-Phase 플로우 맵 리셋 주기 T (예: 2.5초)
    float  flowTime;              // 누적 시간 t
    float  verticalImpulseGain;   // 수평 충돌/수렴 -> 수직 속도(+v_y) 변환 계수 (예: 0.85 ~ 1.6)
    float  divergenceThreshold;   // 수직 분출을 유발하는 최소 수평 수렴 임계치 (예: 1.5 s^-1)

    float3 extinctionRGB;         // Beer-Lambert 채널별 소멸 계수 (예: float3(1.85, 0.42, 0.16) m^-1)
    float  foamDecayRate;         // 포말 감쇠율 (예: 0.65 s^-1)
};
```

### 2.2 격자 텍스처 리소스 (Baked Static + Dynamic Ping-Pong)
> **좌표계 규약**: 3D 엔진 월드 공간에서 수평면은 `XZ`, 수직 고도 축은 **`Y` (`+Y` Up)**로 정의합니다.

| 리소스 이름 | 타입 / 포맷 | 해상도 예시 | 역할 및 저장 데이터 |
| :--- | :--- | :--- | :--- |
| `TerrainBedTex` | `Texture2D<float>` (`R32F`) | 지역 타일 `2048×2048` | 정적 강바닥 및 암반 지형 고도 $b_{\text{static}}(x,z)$ |
| `BakedFlowTex` | `Texture2D<float4>` (`RGBA16F`) | 지역 타일 `1024×1024` | `RG`: 베이크된 유속 $(U_0, V_0)$, `B`: 평형 수심 $h_{\text{eq}}$, `A`: 강안(Bank) 마스크 |
| `DynamicObstacleSDF` | `Texture3D<float>` 또는 `Texture2D<float2>` | 로컬 볼륨 / `512×512` | 동적 바위·캐릭터의 부호 거리장(SDF) 또는 로컬 장애물 상단 고도 $\Delta b_{\text{dyn}}$ + 이동 속도 |
| `SWEStateRead / Write` | `RWTexture2D<float4>` (`RGBA32F`) | `512×512` (Ping-Pong) | `R`: 수심 $h \ge 0$, `G`: $x$축 속도 $u$, `B`: $z$축 속도 $w$, `A`: 누적 포말 농도 `foam` |
| `FluxTex` (Virtual Pipes 선택) | `RWTexture2D<float4>` (`RGBA32F`) | `512×512` | 셀 우측/상단/좌측/하단 가상 파이프 유량 $(f_R, f_L, f_T, f_B)$ |
| `ParticleSplatTex` | `RWTexture2D<uint>` / `RGBA16F` | `512×512` | 입자가 수면에 기여하는 미세 높이 변위 $\Delta h_p$ 및 물보라 포말 스플래팅 버퍼 |

### 2.3 천수 입자 구조체 (`RWStructuredBuffer<ShallowWaterParticle>`)
근거리 유체 디테일과 수직 물보라를 동시에 표현하기 위해 최대 `262,144` (~250K) 입자를 고정 크기 링 버퍼 또는 `Append/Consume` 활성 인덱스 리스트로 관리합니다.

```hlsl
// 32 Bytes 정렬 구조체 (GPU 캐시 라인 최적화)
struct ShallowWaterParticle {
    float3 pos;         // 월드 좌표 (x, y, z) — y > surfaceY 이면 공중 탄도(Ballistic) 상태
    float  radius;      // 입자 유효 반경 (예: 0.08m ~ 0.18m)
    float3 vel;         // 3D 월드 속도 (vx, vy, vz)
    uint   packedData;  // 하위 16bit: f32tof16(foamIntensity), 상위 16bit: stateFlags (BIT0: ACTIVE, BIT1: AIRBORNE)
};
```

인접 입자 간 반발 압력이나 밀도 수렴을 빠르게 조회하려면 활성 시뮬레이션 그리드(`512×512`)와 동일한 해상도의 2D 셀 헤드 버퍼(`RWByteAddressBuffer CellHeadBuffer`, 초기값 `0xFFFFFFFF`)와 입자당 다음 인덱스 버퍼(`RWStructuredBuffer<uint> ParticleNextBuffer`)를 이용한 **O(1) 원자적 연결 리스트(Atomic Linked-List Spatial Grid)**를 구축합니다.

---

## 3. 패스별 3D GPU Compute & 렌더링 파이프라인

매 프레임 시뮬레이션 서브스텝(권장: 프레임당 1~2회)과 수면 렌더링은 아래 5개 패스로 실행됩니다.

### Pass 1. 슬라이딩 시뮬레이션 윈도우 스크롤 & 플로우 맵 경계 시딩
카메라가 이동할 때 `simOriginWorld`를 `cellSize`의 정수배로 스냅하여 이동시킵니다. 새로 시뮬레이션 영역에 진입한 가장자리 셀들과 전환 밴드(`[R_in, R_out]`)를 베이크된 플로우 맵 평형 상태 $(h_{\text{eq}}, U_0, V_0)$로 시딩(Dirichlet/Sponge Damping)해야 **경계면에서 강물이 마르거나 파동이 거울처럼 반사되는 현상**을 막을 수 있습니다.

```hlsl
float2 WorldToFlowUV(float2 worldXZ) {
    return saturate((worldXZ - worldFlowBoundsMin) * worldFlowBoundsInvSize);
}

[numthreads(8, 8, 1)]
void CS_ScrollAndSeedWindow(uint3 id : SV_DispatchThreadID) {
    if (any(id.xy >= simGridSize)) return;

    float2 cellWorldXZ = simOriginWorld + (float2(id.xy) + 0.5) * cellSize;
    float2 flowUV = WorldToFlowUV(cellWorldXZ);
    float4 baked = BakedFlowTex.SampleLevel(LinearClampSampler, flowUV, 0); // RG: vel, B: h_eq, A: mask

    // 이전 프레임 버퍼에서 같은 월드 위치의 격자 인덱스 역추적
    int2 prevCoord = int2(floor((cellWorldXZ - simPrevOriginWorld) * invCellSize));
    bool insidePrev = all(prevCoord >= 0) && all(prevCoord < int2(simGridSize));

    float4 state;
    if (!insidePrev) {
        // 새로 진입한 영역: 베이크된 평형 수심과 플로우 맵 유속으로 즉시 초기화
        state = float4(max(0.0, baked.z), baked.x, baked.y, 0.0);
    } else {
        state = SWEStateRead.Load(int3(prevCoord, 0));
    }

    // 카메라 중심 거리 기반 원·근거리 경계 스펀지 감쇠 (R_in ~ R_out 구간에서 반사파 흡수)
    float distToCam = length(cellWorldXZ - cameraWorldPos.xz);
    float sponge = smoothstep(simInnerRadius, simOuterRadius, distToCam);
    if (sponge > 0.0) {
        float4 targetState = float4(max(0.0, baked.z), baked.x, baked.y, 0.0);
        // 외곽으로 갈수록 베이크된 유량에 부드럽게 수렴시켜 경계 불연속 제거
        state = lerp(state, targetState, saturate(sponge * 0.25 + (sponge > 0.98 ? 1.0 : 0.0)));
    }

    SWEStateWrite[id.xy] = state;
}
```

---

### Pass 2. GPU 천수 방정식(Shallow Water Equations) 격자 솔버
천수 방정식은 수심 $h(x,z,t)$와 수평 평균 유속 $\mathbf{u} = (u, w)$에 대해 질량 보존과 수평 운동량 보존을 풉니다:

$$\frac{\partial h}{\partial t} + \nabla \cdot (h \mathbf{u}) = 0, \qquad \frac{\partial (h \mathbf{u})}{\partial t} + \nabla \cdot (h \mathbf{u} \otimes \mathbf{u}) = -g h \nabla (b + h) - c_f |\mathbf{u}| \mathbf{u} + \mathbf{f}_{\text{dyn}}$$

가파른 계곡 사면과 마른 강변(Wet-Dry 경계)에서 음수 수심($h < 0$)이나 `NaN` 폭주를 방지하려면 **Virtual Pipes 기법** 또는 **양수 보존 업윈드 플럭스 클램핑(Positivity-Preserving Upwind Flux)**을 사용합니다.

```hlsl
static const float DRY_EPS = 1e-4;

float SampleTotalBedHeight(float2 worldXZ) {
    float2 uv = WorldToFlowUV(worldXZ);
    float staticBed = TerrainBedTex.SampleLevel(LinearClampSampler, uv, 0);
    // 동적 바위/캐릭터가 차지하는 배제 높이를 합산 (또는 별도 SDF 마스크로 속도 반사)
    float dynObstacle = SampleDynamicObstacleHeight(worldXZ);
    return staticBed + dynObstacle;
}

[numthreads(8, 8, 1)]
void CS_SolveShallowWater(uint3 id : SV_DispatchThreadID) {
    if (any(id.xy >= simGridSize)) return;
    int2 p = int2(id.xy);
    int2 maxC = int2(simGridSize) - 1;

    float4 sC = SWEStateRead[p];
    float4 sL = SWEStateRead[int2(max(p.x - 1, 0), p.y)];
    float4 sR = SWEStateRead[int2(min(p.x + 1, maxC.x), p.y)];
    float4 sD = SWEStateRead[int2(p.x, max(p.y - 1, 0))];
    float4 sU = SWEStateRead[int2(p.x, min(p.y + 1, maxC.y))];

    float2 worldC = simOriginWorld + (float2(p) + 0.5) * cellSize;
    float bC = SampleTotalBedHeight(worldC);
    float bL = SampleTotalBedHeight(worldC + float2(-cellSize, 0));
    float bR = SampleTotalBedHeight(worldC + float2( cellSize, 0));
    float bD = SampleTotalBedHeight(worldC + float2(0, -cellSize));
    float bU = SampleTotalBedHeight(worldC + float2(0,  cellSize));

    float HC = bC + sC.x;
    // Wet-Dry 경계 보호: 인접 셀이 마른 땅이고 바닥이 내 수면보다 높으면 압력 기울기를 0으로 차단
    float HL = (sL.x <= DRY_EPS && bL > HC) ? HC : (bL + sL.x);
    float HR = (sR.x <= DRY_EPS && bR > HC) ? HC : (bR + sR.x);
    float HD = (sD.x <= DRY_EPS && bD > HC) ? HC : (bD + sD.x);
    float HU = (sU.x <= DRY_EPS && bU > HC) ? HC : (bU + sU.x);

    float2 vel = sC.yz;
    if (sC.x > DRY_EPS) {
        // 1. 자유 수면 기울기(-g * grad(b + h)) 가속
        float2 gradH = float2(HR - HL, HU - HD) * (0.5 * invCellSize);
        vel -= dt * gravity * gradH;

        // 2. 반-라그랑주(Semi-Lagrangian) 속도 이류 + 바닥 마찰 감쇠
        float2 backPos = float2(p) + 0.5 - vel * (dt * invCellSize);
        float2 advVel = SampleBilinearVelocity(backPos);
        vel = lerp(vel, advVel, 0.85);
        float friction = 1.0 / (1.0 + dt * bedFriction * length(vel) / max(sC.x, 0.05));
        vel *= friction;

        // CFL 최대 유속 안전 클램핑 (격자 폭주 방지)
        float maxSpeed = 0.45 * cellSize / max(dt, 1e-4);
        float spd = length(vel);
        if (spd > maxSpeed) vel *= (maxSpeed / spd);
    } else {
        vel = float2(0.0, 0.0);
    }

    // 3. 업윈드 질량 플럭스 계산 및 양수 수심 보장 (h >= 0)
    float uFaceR = 0.5 * (vel.x + sR.y);
    float uFaceL = 0.5 * (sL.y + vel.x);
    float wFaceU = 0.5 * (vel.y + sU.z);
    float wFaceD = 0.5 * (sD.z + vel.y);

    float fluxR = uFaceR * ((uFaceR >= 0.0) ? sC.x : sR.x);
    float fluxL = uFaceL * ((uFaceL >= 0.0) ? sL.x : sC.x);
    float fluxU = wFaceU * ((wFaceU >= 0.0) ? sC.x : sU.x);
    float fluxD = wFaceD * ((wFaceD >= 0.0) ? sD.x : sC.x);

    float hNew = max(0.0, sC.x - (dt * invCellSize) * ((fluxR - fluxL) + (fluxU - fluxD)));
    float foamNew = max(0.0, sC.w * exp(-foamDecayRate * dt));

    SWEStateWrite[p] = float4(hNew, (hNew > DRY_EPS) ? vel : float2(0, 0), foamNew);
}
```

---

### Pass 3. 수직 운동이 확장된 천수 입자(SWE Particles + Vertical Motion) 업데이트
표준 천수 방정식은 정역학적 가정($\partial p / \partial y = -\rho g$)으로 인해 단일 높이장(Single-Valued Heightfield)에 갇혀 바위에 부딪혀도 위로 솟구치지 못합니다. 이를 해결하기 위해 **수면 입자에 수직 위치 `pos.y`와 수직 속도 `vel.y` 자유도를 부여**하고, 다음 두 물리 조건에서 수평 운동 에너지를 수직 압력 충격량($+\Delta v_y$)으로 변환합니다:

1. **장애물/암반 경사면 충돌**: 입자의 수평 속도 벡터 $\mathbf{v}_{xz}$가 동적·정적 바위 SDF의 외향 법선 반대 방향($-\nabla \phi_{\text{obs}}$) 또는 급격한 강바닥 상승 기울기($\nabla b$)와 강하게 내적할 때.
2. **수평 유속 급수렴(Pressure Spike)**: 격자 유속 발산이 큰 음수($-\nabla \cdot \mathbf{u} > \tau_{\text{div}}$)이거나 밀집된 입자들이 정면충돌할 때.

```hlsl
static const uint PARTICLE_ACTIVE   = 1u;
static const uint PARTICLE_AIRBORNE = 2u;

[numthreads(64, 1, 1)]
void CS_UpdateSWEParticles(uint3 id : SV_DispatchThreadID) {
    ShallowWaterParticle pt = ParticleBuffer[id.x];
    uint flags = pt.packedData >> 16;
    if ((flags & PARTICLE_ACTIVE) == 0) return;

    float foam = f16tof32(pt.packedData & 0xFFFFu);
    float2 gridUV = (pt.pos.xz - simOriginWorld) * invCellSize;

    // 활성 윈도우 밖으로 벗어난 입자는 상류 유입 경계에 재활용(Respawn)
    if (any(gridUV < 1.0) || any(gridUV >= float2(simGridSize) - 1.0)) {
        RespawnParticleAtUpstreamInflow(id.x);
        return;
    }

    int2 cell = int2(gridUV);
    float4 swe = SampleBilinearSWE(gridUV); // x: h, yz: (u, w), w: foam
    float bedY = SampleTotalBedHeight(pt.pos.xz);
    float surfaceY = bedY + swe.x;

    // 로컬 수평 발산(Divergence) 및 장애물 SDF 기울기 조회
    float divU = ComputeLocalDivergence(cell); // du/dx + dw/dz
    float3 obsGradDist = SampleObstacleSDFAndGrad(pt.pos); // xy: XZ normal, z: signedDist

    bool isAirborne = (flags & PARTICLE_AIRBORNE) != 0;

    if (!isAirborne) {
        // [수면 결합 상태] SWE 유속을 따라 이류하되 장애물 충돌 및 압력 스파이크 검사
        pt.vel.xz = lerp(pt.vel.xz, swe.yz, saturate(dt * 8.0));

        // 조건 A: 바위 SDF 경계면 충격 (수평 속도가 바위 면을 파고드는 성분)
        float impactSpeed = 0.0;
        if (obsGradDist.z < pt.radius * 2.5) {
            float intoRock = max(0.0, -dot(pt.vel.xz, obsGradDist.xy));
            impactSpeed += intoRock;
            // 수평 속도를 바위 접선 방향으로 미끄러지듯 반사·감쇠
            pt.vel.xz += obsGradDist.xy * (intoRock * 1.15);
        }

        // 조건 B: 강한 수평 수렴 (파동 충돌 / 협곡 병목 압력 스파이크)
        float convergence = max(0.0, -divU - divergenceThreshold);
        float upwardImpulse = verticalImpulseGain * (impactSpeed + convergence * cellSize * 1.5);

        if (upwardImpulse > 0.65) {
            // 수평 운동량의 일부를 수직 도약 속도(+vy)로 전환하여 공중 탄도 상태 진입!
            pt.vel.y = max(pt.vel.y, upwardImpulse);
            pt.vel.xz *= 0.82; // 에너지 보존을 위한 수평 감속
            pt.pos.y = surfaceY + 0.02;
            isAirborne = true;
            foam = saturate(foam + 0.55);
        } else {
            pt.pos.y = surfaceY;
            pt.vel.y = 0.0;
        }
    }

    if (isAirborne) {
        // [공중 탄도(Ballistic) 상태] 중력 낙하 및 공기 저항 적용
        pt.vel.y -= gravity * dt;
        pt.vel *= exp(-0.15 * dt); // 미세 공기 저항
        pt.pos += pt.vel * dt;

        // 바위 내부 침투 방지 (SDF Push-out)
        if (obsGradDist.z < pt.radius) {
            pt.pos.xz += obsGradDist.xy * (pt.radius - obsGradDist.z);
        }

        // 착수(Splashdown) 판정: 공중 입자가 다시 SWE 수면 아래로 내려온 순간
        float newSurfaceY = SampleTotalBedHeight(pt.pos.xz) + SampleBilinearSWE((pt.pos.xz - simOriginWorld) * invCellSize).x;
        if (pt.pos.y <= newSurfaceY && pt.vel.y < 0.0) {
            float landingImpact = saturate(abs(pt.vel.y) * 0.18);
            foam = saturate(foam + landingImpact);

            // 착수 충격파와 포말을 SWE 격자/스플래팅 버퍼에 재주입 (양방향 결합)
            InjectLandingRippleAndFoam(cell, landingImpact, pt.vel.xz);

            pt.pos.y = newSurfaceY;
            pt.vel.y = 0.0;
            isAirborne = false;
        }
    } else {
        pt.pos.xz += pt.vel.xz * dt;
        foam = max(0.0, foam - foamDecayRate * 0.5 * dt);
    }

    uint newFlags = PARTICLE_ACTIVE | (isAirborne ? PARTICLE_AIRBORNE : 0u);
    pt.packedData = (newFlags << 16) | (f32tof16(foam) & 0xFFFFu);
    ParticleBuffer[id.x] = pt;
}
```

---

### Pass 4. 입자→수면 스플래팅 & 원·근거리 하이브리드 블렌딩
1. **수면 결합 입자(`!AIRBORNE`)**는 가우시안 커널로 `ParticleSplatTex`에 미세 수면 파동 높이($\Delta h_p$)와 포말 농도를 누적하여 격자 해상도 이상의 유체 디테일을 보강합니다.
2. **공중 탄도 입자(`AIRBORNE`)**는 수면 높이장에 억지로 투영하지 않고 **GPU Instanced Billboard / Stretched Motion Sprite**로 별도 렌더링하여 바위 위로 부서지는 입체 물보라와 폭포수 포말을 표현합니다.
3. 수면 버텍스/도메인(Tessellation) 셰이더에서 카메라 거리 $d = \|\mathbf{p}_{xz} - \mathbf{c}_{xz}\|$에 따라 전환 가중치 $w_{\text{sim}} = 1.0 - \text{smoothstep}(R_{\text{in}}, R_{\text{out}}, d)$를 계산합니다:
   - $w_{\text{sim}} > 0$: 근거리 SWE 수면 고도 $H_{\text{sim}} = b + h + \Delta h_p$ 및 유속 $(u, w)$와 원거리 평형 수면 $H_{\text{baked}} = b + h_{\text{eq}}$를 `lerp`하여 이음새 없는 단일 수면 메시를 형성합니다.

---

### Pass 5. 물리 기반 수면 픽셀 셰이딩 (Beer-Lambert + 2-Phase Flow + Fresnel)
불투명 지형/바위 패스 이후 실행되는 수면 패스에서 2-Phase 노멀 어드벡션, Beer-Lambert 파장별 광흡수, 전경 침범 방지 굴절, 백색 포말을 결합합니다.

```hlsl
// 2-Phase Ping-Pong 플로우 맵 노멀 샘플링 (무한 UV 늘어남 방지 핵심)
float3 SampleFlowNormal2Phase(float2 worldXZ, float2 flowVel) {
    float2 baseUV = worldXZ * 0.35;
    float t = flowTime / flowCyclePeriod;
    float phase0 = frac(t);
    float phase1 = frac(t + 0.5);

    // phase0가 0 또는 1 근처에서 리셋될 때 가중치가 정확히 0이 되어 끊김 없는 교차 페이드 달성
    float blendW = abs(1.0 - 2.0 * phase0);

    float2 uv0 = baseUV - flowVel * (phase0 * flowCyclePeriod * 0.35);
    float2 uv1 = baseUV - flowVel * (phase1 * flowCyclePeriod * 0.35);

    float3 n0 = UnpackNormal(WaterNormalTex.Sample(LinearWrapSampler, uv0));
    float3 n1 = UnpackNormal(WaterNormalTex.Sample(LinearWrapSampler, uv1));
    return normalize(lerp(n0, n1, blendW));
}

float4 PS_RiverWaterSurface(WaterVSOut pin) : SV_Target {
    float distToCam = length(pin.worldPos.xz - cameraWorldPos.xz);
    float simWeight = 1.0 - smoothstep(simInnerRadius, simOuterRadius, distToCam);

    // 1. 원거리 베이크드 유속과 근거리 실시간 SWE 유속/포말 블렌딩
    float4 baked = BakedFlowTex.Sample(LinearClampSampler, WorldToFlowUV(pin.worldPos.xz));
    float2 flowVel = baked.xy;
    float  foam = 0.0;
    float3 macroNormal = float3(0, 1, 0);

    if (simWeight > 0.001) {
        float2 simUV = (pin.worldPos.xz - simOriginWorld) * invCellSize / float2(simGridSize);
        float4 swe = SWEStateRead.Sample(LinearClampSampler, simUV);
        flowVel = lerp(flowVel, swe.yz, simWeight);
        foam = swe.w * simWeight;
        macroNormal = lerp(float3(0, 1, 0), ComputeSWESurfaceNormal(simUV), simWeight);
    }

    // 2. 2-Phase 디테일 리플 노멀 결합
    float3 rippleNormal = SampleFlowNormal2Phase(pin.worldPos.xz, flowVel);
    float3 N = normalize(float3(macroNormal.x + rippleNormal.x * 0.45,
                                macroNormal.y,
                                macroNormal.z + rippleNormal.z * 0.45));
    float3 V = normalize(cameraWorldPos - pin.worldPos);

    // 3. 굴절 UV 왜곡 및 전경 오브젝트(수면 위 바위/캐릭터) 번짐 방지 깊이 기각
    float2 screenUV = pin.svPos.xy * invViewportSize;
    float2 refractOffset = N.xz * saturate(0.06 / max(pin.linearDepth, 1.0));
    float2 refractUV = saturate(screenUV + refractOffset);

    float sceneLinearDepth = LinearizeDepth(SceneDepthTex.SampleLevel(PointClampSampler, refractUV, 0));
    if (sceneLinearDepth < pin.linearDepth) {
        // 왜곡된 샘플이 수면보다 카메라에 더 가까운 전경 물체라면 왜곡 취소!
        refractUV = screenUV;
        sceneLinearDepth = LinearizeDepth(SceneDepthTex.SampleLevel(PointClampSampler, screenUV, 0));
    }

    float3 underwaterColor = SceneColorTex.SampleLevel(LinearClampSampler, refractUV, 0).rgb;

    // 4. Beer-Lambert 파장별 광흡수 (적색광 빠른 소멸 -> 얕은 강변은 모래빛, 깊은 소는 에메랄드/청색)
    float opticalDepth = max(0.0, sceneLinearDepth - pin.linearDepth);
    float3 transmittance = exp(-extinctionRGB * opticalDepth);
    float3 inScatteringColor = float3(0.02, 0.16, 0.22); // 깊은 수심 산란 기저색
    float3 refractedBody = underwaterColor * transmittance + inScatteringColor * (1.0 - transmittance);

    // 5. Schlick Fresnel 하늘/지형 반사 결합
    float NdotV = saturate(dot(N, V));
    float F0 = 0.02; // 물의 수직 입사 반사율 (IOR = 1.333)
    float fresnel = F0 + (1.0 - F0) * pow(1.0 - NdotV, 5.0);
    float3 reflectionColor = SampleWaterReflection(pin.worldPos, N, V, screenUV);

    float3 waterRGB = lerp(refractedBody, reflectionColor, fresnel);

    // 6. 여울/충돌 백색 포말(Foam) 합성
    float foamPattern = FoamDetailTex.Sample(LinearWrapSampler, pin.worldPos.xz * 0.8 - flowVel * 0.2).r;
    float finalFoam = saturate(foam * (0.65 + 0.7 * foamPattern));
    waterRGB = lerp(waterRGB, float3(0.92, 0.96, 0.99) * EvaluateSunAmbient(), finalFoam);

    // 극소 수심(강변 젖은 모래 경계) 소프트 알파 페이드
    float edgeAlpha = saturate(opticalDepth * 12.0);
    return float4(waterRGB, edgeAlpha);
}
```

---

## 4. 구현 시 흔한 실수 및 안정성 제약 사항 (Pitfalls)

1. **가파른 협곡 경사면의 CFL 조건 폭발 (`NaN` 발산)**:
   - 중력파 전파 속도는 $c = \sqrt{g h} + |\mathbf{u}|$입니다. `cellSize = 0.2m`, 수심 `2.0m`, 급류 유속 `4.0m/s`일 때 $c \approx 8.43\text{m/s}$이므로 안정 한계 시간 간격은 $\Delta t_{\max} \le \frac{0.5 \cdot 0.2}{8.43} \approx 0.0118\text{s}$입니다.
   - 프레임 레이트가 30fps(`dt = 0.033s`)로 떨어질 때 단일 스텝으로 SWE를 적분하면 즉시 체커보드 발산이 일어납니다. 반드시 고정 최대 서브스텝(`subDt <= 0.008s`, 프레임당 최대 2~4 서브스텝 캡 + 최대 유속 클램핑)을 적용하세요.
2. **마른 강변(Wet-Dry) 오르막 역류 아티팩트**:
   - 물이 없는 강둑 셀($h_R = 0$)의 바닥 고도 $b_R$가 인접한 강물 수면 고도 $H_L = b_L + h_L$보다 높을 때, 단순 중앙 차분으로 $\nabla(b+h)$를 계산하면 물이 없는 언덕이 물을 강쪽으로 밀어내는 거짓 압력이 생깁니다. Pass 2 코드처럼 **`sR.x <= DRY_EPS && bR > HC`일 때 `HR = HC`로 클램핑**해야 잔잔한 강변이 유지됩니다.
3. **슬라이딩 윈도우 경계 반사파(Box Reflection)**:
   - 근거리 SWE 격자 가장자리를 단순 벽(`vel = 0`)이나 자유 유출(`Neumann`)로만 두면, 캐릭터나 바위가 만든 파동이 윈도우 경계에서 반사되어 돌아오거나 상류 수위가 고갈됩니다. 반드시 `[R_in, R_out]` 전환 링에서 베이크된 플로우 맵 $(h_{\text{eq}}, U_0, V_0)$을 향해 점진적으로 감쇠시키는 **스펀지 경계(Sponge Layer)**를 두세요.
4. **굴절 오프셋의 전경 오브젝트 색 번짐(Foreground Bleeding)**:
   - 수면 위로 솟아오른 바위나 캐릭터 다리 실루엣 주변에서 `screenUV + refractOffset`이 전경 픽셀을 가리키면 바위 텍스처가 수면 아래로 녹아내리듯 번집니다. 반드시 왜곡된 좌표의 `sceneLinearDepth < waterLinearDepth` 여부를 검사하여 기각하세요.
5. **입자 예산 초과 및 비활성 스레드 낭비**:
   - 250K 입자 전체를 매 프레임 조건 분기로 순회하되, 카메라 거리 밖으로 나간 입자는 즉시 상류 유입선이나 급류 스폰 마스크(고경사·장애물 주변)에 우선 재배치하고, 물보라 빌보드 드로우 콜은 `ExecuteIndirect` / `DrawProceduralIndirect`로 실제 `AIRBORNE` 입자만 렌더링하세요.

---

## 5. 3D 엔진 통합 검증 체크리스트

파이프라인 구현 완료 후 아래 5가지 시나리오로 시각적·수치적 정합성을 검증하세요.

- [ ] **Beer-Lambert 수심 색상 전이 및 굴절 기각 테스트**: 완만한 모래톱부터 수심 4m 깊은 협곡 소(Pool)까지 이어지는 지형에서 얕은 물의 모래색 투과 → 중간 수심의 에메랄드색 → 깊은 수심의 진청색 전이가 자연스럽고, 수면 위로 솟은 바위 경계에 굴절 고스트(색 번짐)가 없는지 확인.
- [ ] **2-Phase 플로우 맵 장시간 실행 테스트**: `flowTime`이 10분 이상 누적되어도 UV 좌표 정밀도 저하나 텍스처 늘어남(Stretching) 없이 굽이치는 강줄기를 따라 물결이 일정한 주기로 흐르는지 확인(`frac` 연산을 `flowTime / period` 단계에서 수행하여 큰 `float` 손실 방지).
- [ ] **카메라 고속 이동 시 슬라이딩 윈도우 이음새 검증**: 카메라를 강줄기를 따라 고속 이동시킬 때 `R_in ~ R_out` 전환 링에서 수면 높이 단차, 노멀 경계선, 또는 상류 수심 마름 현상이 전혀 보이지 않는지 확인.
- [ ] **동적 바위·캐릭터 투입 시 SWE 우회류 및 선수파(Bow Wave) 검증**: 강 한가운데 동적 바위나 캐릭터 콜라이더를 배치했을 때 상류 전면 수위가 살짝 차오르고(Pile-up), 양옆 유속이 가속되며, 하류에 후류(Wake) 파동이 안정적으로 형성되는지 확인.
- [ ] **수직 압력 변환 물보라 및 포말 재결합 검증**: 빠른 급류가 암반 경사면에 부딪힐 때 천수 입자들이 `+Y` 공중 탄도 궤적으로 솟구쳐 바위 위를 넘어 착수하고, 착수 지점에 2차 잔물결과 하류 방향 백색 포말 줄기가 생성되는지 확인.
