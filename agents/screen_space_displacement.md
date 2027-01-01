# AGENTS.md — 3D 화면 공간 변위(SSDM) & 깊이 버퍼 재작성 구현 명세서

이 문서는 AI 코딩 에이전트가 **디퍼드 렌더러(DirectX 12 / Vulkan)**에 화면 공간 변위 패스를 추가할 때 참고하는 명세서입니다. 핵심은 **평평한 메시가 남긴 깊이 버퍼를 읽고, 높이맵만큼 옮긴 표면의 깊이를 새 깊이 버퍼에 쓰는 것**입니다.

> **2D 시뮬레이터와의 관계**: [`screen_space_displacement.html`](../screen_space_displacement.html)은 같은 원리를 벽 단면과 96픽셀짜리 1D 화면으로 줄인 학습용 그림입니다. 구현은 이 문서를 기준으로 하세요.
>
> **이웃 문서와의 경계**: 오브젝트별 픽셀 셰이더에서 높이맵을 레이마칭하고 `SV_Depth`를 쓰는 방식은 [`silhouette_pom.md`](./silhouette_pom.md)에 있습니다. 이 문서는 G-Buffer 이후의 **전체 화면 패스**를 다룹니다.

---

## 0. 근거와 불확실한 부분

구현 전에 아래 구분을 유지하세요. 출처마다 "SSDM"이 가리키는 알고리즘이 다릅니다.

| 내용 | 출처 | 상태 |
| :--- | :--- | :--- |
| 평평한 벽 메시, 높이맵으로 깊이를 오프셋, 시선 레이로 높이맵과 만난 점의 깊이를 재기록 | [Next Level Game Art 영상](https://www.youtube.com/watch?v=44PT8XRZRGA&t=288s) 4:48~6:30 | 영상 제작자의 설명. 레이 방식 자체는 POM + Pixel Depth Offset에 해당 |
| 높이맵이 윤곽·틈새 가림·자체 그림자를 결정하고, 색 텍스처에는 명암을 적게 넣음 | 같은 영상 7:47~9:36 | 영상 제작자의 설명 |
| 변위 벡터를 화면 버퍼에 쓰고, 밉 피라미드로 각 픽셀의 원본 픽셀을 찾음 | [Lobel, SSDM (2008)](https://www.divideconcept.net/papers/SSDM-RL08.pdf) §2 | 원논문. 깊이 버퍼를 다시 쓰는 절차는 나오지 않음 |
| 『붉은사막』이 SSDM을 사용함 | 위 영상, 포럼 글 | **개발사 확인 자료를 찾지 못함.** 사실로 인용하지 말 것 |
| 아래 3~6장의 깊이 재작성, 산포 방식, HLSL | 이 문서 | 위 원리를 현대 디퍼드 렌더러에 맞춘 설계. 탐색 방식은 1D로만 시험했고, HLSL은 dxc(SM 6.0) 컴파일만 확인했고 엔진에서 실행하지 않음 |

검이 돌을 파고드는 장면(영상 0:46)만으로는 SSDM이라고 판별할 수 없습니다. 충돌 메시가 단순하면 POM이나 하드웨어 테셀레이션에서도 똑같이 생깁니다. 기법을 가리려면 **화면 가장자리에서 돌이 사라지는지**, **벽 메시 바깥까지 윤곽이 나오는지**를 함께 봐야 합니다.

---

## 1. 높이맵과 깊이 버퍼는 기준이 다르다

| | 높이맵 `h` | 깊이 버퍼 `z` |
| :--- | :--- | :--- |
| 재는 기준 | 벽 표면에서 법선 방향 | 카메라에서 앞 방향 |
| 좌표 | 텍스처 UV | 화면 픽셀 |
| 카메라가 움직이면 | 그대로 | 매 프레임 바뀜 |
| 값의 뜻 | 보통 `1` = 가장 튀어나옴 | 투영 방식에 따라 다름 |

따라서 `depth -= height`처럼 두 값을 직접 빼면 안 됩니다. 반드시 **깊이 → 위치 복원 → 법선 방향 이동 → 다시 투영** 순서를 거칩니다.

```text
P   = Reconstruct(uv, depth)          // 평평한 벽 위의 월드 위치
P'  = P + N_geom * (h * heightScale)  // 높이맵만큼 민 위치
uv' = Project(P').uv                  // 화면에서 옮겨 갈 자리
z'  = Project(P').viewZ               // 그 자리에 쓸 깊이
```

`uv`는 그대로 두고 `z`만 `z'`로 바꾸면 시뮬레이터 2단계의 오류가 생깁니다. 앞 돌이 뒤 돌을 가리지 못하고, 윤곽도 벽 메시 모양 그대로입니다. **깊이와 픽셀 위치를 함께 옮겨야 합니다.**

영상은 깊이 버퍼를 "검정 = 가까움, 흰색 = 멂"으로 설명합니다. Reverse-Z에서는 반대(`1` = Near, `0` = Far)입니다. 비교는 항상 선형 `viewZ`로 하고, 마지막에만 장치 깊이로 바꾸세요.

---

## 2. 2D 시뮬레이터 ↔ 3D 대응표

| 단계 | 2D 시뮬레이터 | 3D 구현 |
| :--- | :--- | :--- |
| 1. 원래 깊이 | 96픽셀 1D 깊이 배열 | 평평한 메시의 G-Buffer 깊이 (`D32_FLOAT`) |
| 2. 높이 더하기 | 픽셀 위치 고정, 깊이만 당김 | 잘못된 기준선. 구현 금지 |
| 3. 시선 레이 | 진입 평면부터 선형 탐색 후 보간 | 오브젝트별 POM + `SV_Depth` → `silhouette_pom.md` |
| 4. 화면에서 옮기기 | 이웃한 두 벽 픽셀을 선분으로 이어 도착 픽셀에 최소 깊이 기록 (**산포, scatter**) | 작은 돌출은 Pass 2 역탐색(**수집, gather**), 큰 돌출은 Pass 2-B 산포 |
| 5. 검과 겹침 | 검 `z`와 선택한 버퍼 비교 | 동적 오브젝트를 `ResolvedDepth`에 깊이 테스트 |
| 6. 그림자 | 고친 깊이로 위치 복원 후 높이맵 탐색 | 접촉 그림자를 `ResolvedDepth`에 레이마칭 |

---

## 3. GPU 리소스

| 이름 | 포맷 | 크기 | 내용 |
| :--- | :--- | :--- | :--- |
| `BaseDepth` | `D32_FLOAT` (SRV: `R32_FLOAT`) | 전체 해상도 | 평평한 메시의 깊이. **읽기 전용으로 보존** |
| `DispVec` (A) | `RG16_FLOAT` | 밉 4~5단계 | `uv' − uv` (UV 단위). 변위가 없는 픽셀은 `(0, 0)` |
| `DispViewZ` | `R32_FLOAT` | 전체 해상도 | `P'`의 선형 깊이. 변위가 없는 픽셀은 원래 `viewZ` |
| `SrcUV` (B) | `RG16_FLOAT` → 4K에서는 `RG32_FLOAT` 권장 | `DispVec`과 같은 밉 | 각 목적지 픽셀이 가져올 원본 UV |
| `ResolvedDepth` | `D32_FLOAT` | 전체 해상도 | 고친 깊이. 이후 모든 패스가 사용 |
| `ResolvedGBuffer*` | 원본과 동일 | 전체 해상도 | `SrcUV`로 다시 읽은 색·법선·거칠기 |

- `BaseDepth`를 읽으면서 같은 리소스에 쓸 수 없습니다. 깊이 텍스처를 **두 장** 두세요.
- 논문의 메모리 예시는 1080p에서 피라미드 두 장에 약 22MB입니다. 위 표는 깊이와 G-Buffer 사본이 추가되므로 더 큽니다.
- 높이맵은 `BC4_UNORM`, 선형 공간으로 저장합니다. sRGB로 읽으면 중간 높이가 모두 틀어집니다.

```hlsl
cbuffer SSDMParams : register(b3)
{
    float4x4 ViewProj;
    float4x4 InvViewProj;
    float4x4 View;
    float2   ScreenSize;
    float2   InvScreenSize;
    float    ProjA;            // 장치 깊이 = (ProjA * viewZ + ProjB) / viewZ  (clip.w = viewZ 기준)
    float    ProjB;
    float    MaxErrorPixels;   // 역탐색 허용 오차. 시작값 1.0
    uint     TopMip;           // 시작값 3 (논문 권장: 3~4단계)
};
```

---

## 4. 패스 순서

```text
0. 정적 메시 G-Buffer         → BaseDepth, GBuffer, DispVec(mip 0), DispViewZ
1. DispVec 밉 생성            → DispVec(mip 1..TopMip)
2. 역탐색 또는 산포(2-B)      → SrcUV
3. 깊이·G-Buffer 재작성       → ResolvedDepth, ResolvedGBuffer
4. Hi-Z 재생성                ← ResolvedDepth
5. 변위를 받지 않는 오브젝트  → ResolvedDepth로 깊이 테스트
6. SSAO / 접촉 그림자 / 조명  ← ResolvedDepth만 사용
7. 모션 벡터, TAA / 업스케일러
```

**5번의 순서가 중요합니다.** 캐릭터와 검을 0번에서 함께 그리면, 변위된 벽 픽셀이 캐릭터 위로 번지고 캐릭터 뒤 벽 정보도 사라집니다.

### Pass 0. 변위 벡터 기록

```hlsl
struct DispOut { float2 dispUV : SV_Target4; float dispViewZ : SV_Target5; };

DispOut EncodeDisplacement(float3 worldPos, float3 geomNormal, float height01,
                           float heightScaleMeters, float2 pixelUV)
{
    // 노멀 맵 법선이 아니라 정점에서 보간한 기하 법선을 쓴다.
    float3 p    = worldPos + normalize(geomNormal) * (height01 * heightScaleMeters);
    float4 clip = mul(ViewProj, float4(p, 1.0));
    float2 uv   = clip.xy / clip.w * float2(0.5, -0.5) + 0.5;

    DispOut o;
    o.dispUV    = uv - pixelUV;
    o.dispViewZ = mul(View, float4(p, 1.0)).z;   // 왼손 좌표계(+Z 앞) 기준
    return o;
}
```

- `clip.w <= near`이면 변위를 `0`으로 기록하세요. 카메라 바로 앞 돌이 화면 반대편으로 튑니다.
- 투영 지터를 쓴다면 `ViewProj`와 `pixelUV`가 **같은 지터 상태**여야 합니다.

### Pass 1. 밉 생성

`DispVec`을 2×2 평균으로 줄입니다. 배경의 `(0, 0)`도 평균에 들어가므로 벽 밖 배경 픽셀이 벽 쪽을 탐색할 수 있습니다. 밉을 너무 높이면 작은 돌의 변위가 평균에 묻힙니다.

### Pass 2. 원본 픽셀 역탐색

목적지 `p`에 도착하는 원본 `q`는 `q + D(q) = p`를 만족합니다. 이를 `q = p − D(q)`로 바꿔 거친 밉부터 반복합니다. 논문은 네 표본의 무게중심으로 설명할 뿐 전체 코드는 싣지 않았으므로, 아래 식은 그 구조를 고정점 반복으로 해석한 것입니다.

```hlsl
Texture2D<float2>   DispVec       : register(t0);
Texture2D<float2>   CoarserSrcUV  : register(t1);   // 한 단계 거친 결과
RWTexture2D<float2> OutSrcUV      : register(u0);
SamplerState        LinearClamp   : register(s0);

cbuffer LevelParams : register(b4) { uint Level; float2 LevelSize; };

[numthreads(8, 8, 1)]
void CS_FindSource(uint3 id : SV_DispatchThreadID)
{
    if (any(id.xy >= (uint2)LevelSize)) return;

    float2 p    = (id.xy + 0.5) / LevelSize;
    float2 q    = (Level == TopMip) ? p : CoarserSrcUV.SampleLevel(LinearClamp, p, 0);
    float2 halfTexel = 0.5 / LevelSize;

    float2 d = DispVec.SampleLevel(LinearClamp, q + halfTexel * float2(-1, -1), Level)
             + DispVec.SampleLevel(LinearClamp, q + halfTexel * float2( 1, -1), Level)
             + DispVec.SampleLevel(LinearClamp, q + halfTexel * float2(-1,  1), Level)
             + DispVec.SampleLevel(LinearClamp, q + halfTexel * float2( 1,  1), Level);

    OutSrcUV[id.xy] = p - d * 0.25;
}
```

- `CoarserSrcUV`는 읽을 밉 하나만 담은 SRV로 바인딩하고, 밉마다 UAV 배리어를 넣습니다.
- 이 반복은 이웃 픽셀 사이 변위가 급하게 바뀌면 수렴하지 않습니다. 논문이 밝힌 한계인 **고주파 높이맵**과 **겹침**이 여기서 나옵니다.

#### 역탐색을 쓸 수 있는 범위

시뮬레이터의 벽 단면(96픽셀, 밉 3단계, 허용 오차 1픽셀)에 위 방식을 1D로 옮겨 정답 깊이와 비교한 결과입니다. 2D GPU 실측이 아니라 경향을 보는 값입니다.

| 카메라 | 돌 높이 | 보정 전 틀린 픽셀 | 역탐색 후 | 산포 후 |
| :--- | ---: | ---: | ---: | ---: |
| 정면에 가까움 | 0.15 | 54 | 3 | 0 |
| 기본 | 0.15 | 53 | 8 | 7 |
| 비스듬함 | 0.15 | 52 | 15 | 7 |
| 정면에 가까움 | 0.60 | 80 | 42 | 6 |
| 기본 | 0.60 | 64 | 43 | 19 |
| 비스듬함 | 0.60 | 59 | 56 | 27 |

**돌출이 작으면 역탐색, 크면 산포**를 사용하세요. 산포 후에도 남는 오류는 대부분 화면 밖 벽에서 와야 할 픽셀입니다.

### Pass 2-B. 산포 방식 (돌출이 클 때)

원본 픽셀이 직접 목적지에 깊이를 쓰고, 원자 연산으로 가장 가까운 값만 남깁니다. `asuint`는 양수 `float`의 크기 순서를 보존하므로 선형 `viewZ`에 그대로 쓸 수 있습니다.

```hlsl
Texture2D<float2>   DispVecMip0 : register(t0);
Texture2D<float>    DispViewZ   : register(t1);
RWTexture2D<uint>   MinViewZ    : register(u0);   // R32_UINT, 매 프레임 0xFFFFFFFF로 초기화
RWTexture2D<float2> OutSrcUV    : register(u1);   // (-1, -1)로 초기화

int2 Destination(uint2 src) { return int2(floor(src + 0.5 + DispVecMip0[src] * ScreenSize)); }
bool OnScreen(int2 p)       { return all(p >= 0) && all(p < int2(ScreenSize)); }

[numthreads(8, 8, 1)]
void CS_ScatterDepth(uint3 id : SV_DispatchThreadID)
{
    if (any(id.xy >= uint2(ScreenSize))) return;
    int2 dst = Destination(id.xy);
    if (OnScreen(dst)) InterlockedMin(MinViewZ[dst], asuint(DispViewZ[id.xy]));
}

// UAV 배리어 후 두 번째 디스패치: 이긴 픽셀만 원본 위치를 남긴다
[numthreads(8, 8, 1)]
void CS_ScatterSource(uint3 id : SV_DispatchThreadID)
{
    if (any(id.xy >= uint2(ScreenSize))) return;
    int2 dst = Destination(id.xy);
    if (OnScreen(dst) && MinViewZ[dst] == asuint(DispViewZ[id.xy]))
        OutSrcUV[dst] = (id.xy + 0.5) * InvScreenSize;
}
```

- 점 단위로 흩뿌리므로 늘어난 면에 **1~수 픽셀짜리 구멍**이 생깁니다. 시뮬레이터는 이웃한 두 벽 픽셀을 선분으로 이어 막았습니다. 2D에서는 같은 표면에 속한 2×2 이웃을 작은 삼각형 두 개로 채우거나, 구멍 주변의 유효한 `SrcUV`를 시작점으로 역탐색을 한 번 더 실행하세요.
- 이웃을 이을 때는 원래 `viewZ`와 기하 법선이 비슷한지 확인합니다. 확인하지 않으면 벽과 배경 사이에 막이 생깁니다.
- 결과 형식이 Pass 2와 같은 `SrcUV`이므로 Pass 3을 그대로 사용합니다. 초기값 `(-1, -1)`은 `onScreen` 검사에서 탈락합니다.

### Pass 3. 검증하고 깊이 다시 쓰기

찾은 원본이 실제로 이 픽셀에 도착하는지 확인한 뒤에만 깊이를 씁니다.

```hlsl
Texture2D<float>  BaseDepth   : register(t0);
Texture2D<float2> DispVecMip0 : register(t1);
Texture2D<float>  DispViewZ   : register(t2);
Texture2D<float2> SrcUV       : register(t3);
Texture2D<float4> GBufferA    : register(t4);

float DeviceToViewZ(float d) { return ProjB / (d - ProjA); }
float ViewZToDevice(float z) { return (ProjA * z + ProjB) / z; }

struct ResolveOut { float4 gbufferA : SV_Target0; float depth : SV_Depth; };

ResolveOut PS_Resolve(float4 pos : SV_Position)
{
    int2   dst   = int2(pos.xy);
    float2 dstUV = pos.xy * InvScreenSize;
    float2 srcUV = SrcUV.Load(int3(dst, 0));
    int2   src   = clamp(int2(srcUV * ScreenSize), 0, int2(ScreenSize) - 1);

    // 1) 원본이 실제로 이 픽셀에 도착하는가
    float2 landed   = (src + 0.5) * InvScreenSize + DispVecMip0.Load(int3(src, 0));
    float  errPx    = length((landed - dstUV) * ScreenSize);
    bool   onScreen = all(srcUV >= 0.0) && all(srcUV <= 1.0);
    bool   valid    = onScreen && errPx <= MaxErrorPixels;

    // 2) 원래 있던 픽셀보다 가까운가 (변위가 없는 배경·문틀 보호)
    float deviceBase = BaseDepth.Load(int3(dst, 0));
    float baseViewZ  = DeviceToViewZ(deviceBase);
    float candViewZ  = DispViewZ.Load(int3(src, 0));
    bool  dstMoves   = any(abs(DispVecMip0.Load(int3(dst, 0))) * ScreenSize > 0.01);
    bool  useCand    = valid && (dstMoves || candViewZ < baseViewZ);

    ResolveOut o;
    int2 from  = useCand ? src : dst;
    o.gbufferA = GBufferA.Load(int3(from, 0));           // 나머지 G-Buffer도 같은 from으로 읽는다
    o.depth    = useCand ? ViewZToDevice(candViewZ) : deviceBase;
    return o;
}
```

- 전체 화면 삼각형으로 그리고 `DepthFunc = ALWAYS`, `DepthWrite = ON`으로 설정합니다.
- 무한 원평면과 하늘은 `deviceBase`를 그대로 복사하므로 `baseViewZ`의 무한대 값이 출력되지 않습니다. 하늘을 `d == ProjA`로 지우는 설정이면 나누기 전에 분기하세요.
- 색만 옮기고 깊이를 그대로 두면 검·그림자·SSAO가 평평한 벽을 기준으로 계산됩니다. **색과 깊이는 반드시 같은 `from`을 사용합니다.**
- 이 패스의 `SV_Depth`는 전체 화면을 한 번 덮는 용도입니다. 이후 오브젝트는 `ResolvedDepth`에 일반 깊이 테스트를 하므로 Early-Z를 쓸 수 있습니다.

### Pass 5~6. 고친 깊이 사용

- **겹침**: 검의 `viewZ`가 `ResolvedDepth`보다 크면 돌 뒤에 있습니다. `BaseDepth`를 바인딩하면 돌 속의 검까지 모두 보입니다.
- **그림자**: 위치를 `ResolvedDepth`에서 복원합니다. `BaseDepth`에서 복원하면 시작점이 돌 안쪽이라 밝은 윗면도 그늘이 됩니다. 화면 공간 접촉 그림자로 짧은 틈새를, 일반 그림자 맵으로 긴 그림자를 처리하세요.
- **그림자 맵**: 광원 시점 깊이는 여전히 평평한 벽입니다. 깊이를 고친 뒤 그림자 바이어스를 다시 조정해야 합니다.
- **충돌**: 깊이 버퍼는 물리에 영향을 주지 않습니다. 돌출이 크면 충돌 메시를 평균 높이만큼 두껍게 하거나 저해상도 높이 필드를 따로 두세요.

---

## 5. 구멍과 실패 처리

| 증상 | 원인 | 처리 |
| :--- | :--- | :--- |
| 화면 가장자리에서 돌이 사라지거나 늘어남 | 원본 픽셀이 화면 밖 | 화면을 최대 변위 픽셀만큼 넓게 렌더링한 뒤 잘라내기, 또는 가장자리에서 높이를 서서히 0으로 |
| 앞 돌 뒤에 줄무늬나 늘어난 색 | 가려져 있던 면이 G-Buffer에 없음 | `valid = false`면 원래 픽셀 유지. 이웃 색을 늘려 채우면 카메라 이동 시 더 눈에 띔 |
| 두 돌이 겹친 곳이 프레임마다 바뀜 | 한 목적지에 원본 후보가 여러 개 | 시작점을 2~3개로 나눠 탐색하고 유효한 후보 중 가장 작은 `viewZ` 선택 |
| 비스듬한 각도에서 무늬가 떨림 | 벽 한 픽셀이 넓은 면적을 덮고 변위는 화면에서 커짐 | `abs(dot(N, V))`가 작을 때 높이 감쇠, 높이맵 밉 편향 |
| 작은 돌이 뭉개짐 | 거친 밉에서 변위가 평균됨 | `TopMip`을 낮추고 큰 변위의 높이 자체를 제한 |
| TAA 잔상 | 모션 벡터가 평평한 벽 기준 | 모션 벡터도 `from`에서 읽고, 변위된 `P'`의 이전 위치로 계산 |
| 벽 모서리에 틈이 생김 | 하드 에지에서 두 면의 법선이 갈라짐 | 변위용 법선은 위치가 같은 정점끼리 평균낸 별도 속성 사용 |

---

## 6. 방식 선택 기준

| | POM + `SV_Depth` | 화면 공간 변위 | 테셀레이션 / 마이크로폴리곤 |
| :--- | :--- | :--- | :--- |
| 비용이 늘어나는 기준 | 머티리얼 픽셀 수 × 레이 걸음 수 | 화면 해상도 | 삼각형 수 |
| 메시 밖 윤곽 | 프리즘 쉘이 있어야 가능 | 화면 안에서는 가능 | 가능 |
| 화면 밖 정보 | 텍스처에서 읽으므로 문제없음 | 가져올 수 없음 | 문제없음 |
| 일반 그림자 맵·충돌 | 평면 그대로 | 평면 그대로 | 그림자 가능, 충돌은 별도 |
| 맞는 대상 | 가까운 벽, 개별 소품 | 화면 전체에 깔린 돌길·돌벽 | 가까이서 만지는 지형 |

논문의 2008년 측정값(1080p, GeForce 8800GTS)은 전체 화면 사각형에서 POM 80fps, SSDM 160fps입니다. 현대 GPU의 예산으로 쓰지 말고 대상 기기에서 직접 재세요.

---

## 7. 검증 체크리스트

- [ ] `heightScale = 0`일 때 `ResolvedDepth`가 `BaseDepth`와 모든 픽셀에서 같은가.
- [ ] `BaseDepth`, `ResolvedDepth`, `viewZ` 차이를 각각 화면에 띄워 봤을 때 돌 부분만 카메라 쪽으로 당겨져 있는가.
- [ ] 고밀도 변위 메시로 만든 정답 장면과 `viewZ` 차이를 비교했는가.
- [ ] 검을 돌에 반쯤 넣었을 때 돌 안쪽 부분만 가려지고, 벽 앞의 캐릭터로 돌이 번지지 않는가.
- [ ] 하늘을 배경으로 벽 모서리를 봤을 때 메시 밖까지 돌 윤곽이 나오는가.
- [ ] 벽을 화면 네 가장자리로 천천히 밀어내도 돌이 갑자기 사라지지 않는가.
- [ ] 벽과 10° 이하로 붙어 걸을 때 떨림과 TAA 잔상이 허용 범위인가.
- [ ] SSAO·접촉 그림자·안개·피사계 심도가 모두 `ResolvedDepth`를 읽는가.
