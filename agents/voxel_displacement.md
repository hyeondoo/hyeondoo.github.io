# AGENTS.md — 3D 복셀 변위(Voxel Displacement) 렌더링 구현 명세서

이 문서는 AI 코딩 에이전트가 **삼각형 메시 렌더러(DirectX 12 / Vulkan)**에 복셀 모양의 변위 표면을 추가할 때 참고하는 명세서입니다. 핵심은 **로우폴리 메시와 변위 맵을 그대로 두고, 메시를 감싼 얇은 셸 안에서만 복셀을 찾아 그리는 것**입니다.

> **2D 시뮬레이터와의 관계**: [`voxel_displacement.html`](../voxel_displacement.html)은 같은 원리를 메시 단면 하나로 줄인 학습용 그림입니다. 구현은 이 문서를 기준으로 하세요.
>
> **이웃 문서와의 경계**: 매끈한 높이맵을 레이마칭하는 방식은 [`silhouette_pom.md`](./silhouette_pom.md), G-Buffer 이후 화면 공간에서 깊이를 고치는 방식은 [`screen_space_displacement.md`](./screen_space_displacement.md)에 있습니다. 이 문서는 높이를 **정수 복셀로 반올림**하고 **날카로운 모서리를 잇는** 방법을 다룹니다.

---

## 0. 근거와 불확실한 부분

원문은 고수준 소개 글이며 알고리즘을 공개하지 않습니다. 아래 구분을 유지하세요.

| 내용 | 출처 | 상태 |
| :--- | :--- | :--- |
| 로우폴리 메시 + 색 맵 + 변위 맵으로 복셀 모양 표면을 그림 | [Daniel Schroeder, 2024](https://blog.danielschroeder.me/blog/voxel-displacement-modernizing-retro-3d/) | 원문에 명시 |
| 변위는 가장 가까운 정수 복셀로 반올림, 법선 맵은 반올림 전 높이로 계산 | 같은 글 | 원문에 명시 |
| CPU가 메시와 변위 맵의 일부 정보로 GPU용 형상을 미리 만들고, 그리기는 거의 GPU만 사용 | 같은 글 | 원문에 명시. **형상의 구조는 비공개** |
| 셸 매핑과 관련이 있음 | 같은 글 각주 | 관련이 있다고만 밝힘 |
| 입력 메시는 매니폴드여야 하며, 열려 있어도 됨 | 같은 글 각주 | 원문에 명시. 나머지 제약은 비공개 |
| 충돌과 이동은 원래 메시로 처리 | 같은 글 | 원문에 명시 |
| 2~6장의 이등분 평면, 모서리 높이 공유, 프리즘 안 DDA, HLSL | 이 문서 | 같은 결과를 목표로 한 설계. **원작자의 방법이라고 인용하지 말 것** |

검증 범위: 셸 + DDA 탐색은 2D 시뮬레이터에서 모든 복셀 조각과 직접 교차시킨 결과와 비교했습니다. 각도·세기·복셀 크기·카메라를 바꾼 시선 5,760개 중 5,759개가 일치했고, 다른 하나는 장면의 오른쪽 끝 경계를 스친 시선입니다. 3D 구현과 HLSL은 컴파일하거나 실행하지 않았습니다.

원문의 성능 값은 해당 데모의 측정값입니다. Radeon RX 5700 XT 1440p에서 프레임당 4~9ms, Steam Deck OLED 800p에서 60FPS 이상, 데모 장면의 형상 변환은 CPU 한 스레드로 0.5초입니다. 이 문서의 설계가 같은 성능을 낸다는 뜻이 아닙니다.

---

## 1. 좌표계: 복셀 격자는 월드가 아니라 면에 붙는다

장면 전체를 월드 격자 하나로 복셀화하면 비스듬한 면이 계단이 됩니다. 여기서는 면마다 격자를 따로 둡니다.

| 축 | 정수 좌표 | 뜻 |
| :--- | :--- | :--- |
| `u`, `v` | `i`, `j` | 변위 맵의 텍셀. 텍셀 하나가 복셀 기둥 하나 |
| `h` | `k` | 면 법선 방향의 복셀 층 |

```text
개수(i, j) = round(height01(i, j) * heightScale)   // 단위: 복셀
복셀 (i, j, k)가 차 있음 = (k < 개수(i, j))
```

- 평평한 삼각형에서는 `월드 ↔ (u, v, h)`가 **아핀 변환**입니다. 시선도 셸 공간에서 직선이므로 일반 DDA를 그대로 쓸 수 있습니다.
- 복셀이 정육면체로 보이려면 텍셀의 월드 크기가 `voxelSize`와 같아야 합니다. UV를 만들 때 **텍셀 밀도를 일정하게** 맞추고 늘어남과 기울어짐을 피하세요.
- 안쪽으로 파는 변위가 필요하면 높이 기준을 옮겨 `개수 - inwardLayers`로 해석하고, 셸의 바닥을 그만큼 메시 안쪽으로 내립니다. 시뮬레이터는 바깥쪽 변위만 다룹니다.

---

## 2. 2D 시뮬레이터 ↔ 3D 대응표

| 단계 | 2D 시뮬레이터 | 3D 구현 |
| :--- | :--- | :--- |
| 1. 공용 격자 | 단면을 월드 격자로 채움 | 비교용 기준선. 구현하지 않음 |
| 2. 변위 매핑 | 선분을 나눠 법선 방향으로 밀기 | 비교용 기준선. 모서리 빈틈을 확인하는 디버그 모드로만 사용 |
| 3. 복셀로 반올림 | 선분을 따라 나눈 1D 칸 `i` | 변위 맵 텍셀 `(i, j)`, 정수 높이 텍스처 |
| 4. 모서리 잇기 | 꼭짓점을 지나는 이등분**선** | 간선을 지나는 이등분 **평면** (삼각형마다 3개) |
| 5. 법선과 조명 | 높이의 1D 기울기 | 반올림 전 높이의 2D 기울기로 만든 법선 맵 |
| 6. 시선으로 그리기 | 사다리꼴 셸 + 2D DDA | 삼각 프리즘 셸 + 3D DDA + `SV_Depth` |
| 7. 충돌과 총알 | 원 + 꺾은선, 같은 2D DDA | 원래 메시로 물리, CPU판 3D DDA로 정밀 레이캐스트 |

---

## 3. 데이터

### 3.1 텍스처

| 이름 | 포맷 | 내용 |
| :--- | :--- | :--- |
| `Albedo` | `BC7_UNORM_SRGB` 또는 팔레트 | 색. 가까이서는 포인트 샘플링 |
| `HeightExact` | `R16_UNORM` (선형) | 반올림 전 높이. 법선 생성용이며 런타임에는 없어도 됨 |
| `HeightCount` | `R8_UINT` | `round(height01 * heightScale)`. **밉 0만 사용** |
| `HeightMax` | `R8_UINT` 밉 체인 | 2×2 **최댓값** 밉. 빈 공간 건너뛰기용 (선택) |
| `NormalTS` | `BC5_SNORM` | 반올림 전 높이의 기울기로 계산한 탄젠트 공간 법선 |

`heightScale`을 런타임에 바꾸면 `HeightCount`, `HeightMax`, `NormalTS`, 셸 두께가 모두 바뀝니다. 머티리얼 상수로 굽는 것을 기본으로 하세요.

```text
// 반올림 전 높이로 만드는 법선 (텍셀 간격 = voxelSize일 때)
dhdu = (H(i+1, j) - H(i-1, j)) * heightScale * 0.5     // H는 0..1, 결과는 단위 없는 기울기
dhdv = (H(i, j+1) - H(i, j-1)) * heightScale * 0.5
N_ts = normalize(-dhdu, -dhdv, 1)
```

### 3.2 삼각형별 셸 데이터

```hlsl
struct ShellTri
{
    float4 worldToShell[3];   // 행마다 (xyz, w). p_shell = (u 텍셀, v 텍셀, h 복셀)
    float4 sidePlane[3];      // 간선 이등분 평면. dot(n, p) + d >= 0 이 이 삼각형 쪽
    uint   edgeIndex[3];      // ShellEdge 번호. 최상위 비트 = 높이를 공유해야 하는 간선
    uint   materialId;
};

struct ShellEdge              // 날카로운 모서리와 UV가 끊긴 간선만 저장
{
    float3 p0;        float invVoxelSize;
    float3 dir;       float length;       // 두 삼각형이 같은 시작점과 방향을 공유
    float2 uvA0, uvA1;                    // A쪽 텍셀 좌표 (간선 시작, 끝)
    float2 uvB0, uvB1;                    // B쪽 텍셀 좌표
    uint   materialA, materialB;
};
```

---

## 4. CPU 전처리

```text
1. 위치가 같은 정점을 합쳐 간선 인접 정보를 만든다 (법선·UV가 달라도 위치로 합침)
2. 간선마다 면이 1개 또는 2개인지, 감기 방향이 서로 반대인지 확인한다
3. 간선을 분류한다
     열린 간선  : 면이 1개
     날카로움   : 양쪽 면의 정점 셰이딩 법선이 다름
     UV 끊김    : 양쪽의 UV가 다름
     이어짐     : 나머지
4. 간선마다 이등분 평면을 만든다
5. 셸의 바깥 정점을 계산한다
6. HeightCount, HeightMax, NormalTS를 굽는다
```

### 4.1 이등분 평면

간선 방향 `e`, 양쪽 면 법선 `nA`, `nB`에 대해:

```text
m  = normalize(nA + nB)              // 이등분 방향
s  = cross(e, m)                     // 이등분 평면의 법선
부호: 삼각형 A의 세 번째 정점이 양수 쪽에 오도록 맞춘다. B는 부호를 뒤집어 쓴다
열린 간선: m = nA
```

- 두 삼각형이 **같은 평면을 부호만 바꿔** 쓰므로, 그 간선을 따라서는 빈틈도 겹침도 생기지 않습니다. 양쪽에서 따로 계산하지 말고 한 번 계산한 값을 공유하세요.
- 볼록한 모서리는 셸이 원래 삼각형보다 **넓어지고**, 오목한 모서리는 **좁아집니다**.
- 접힌 각이 180°에 가까우면 `nA + nB`가 0에 가까워집니다. 길이가 `1e-3`보다 작으면 메시 오류로 보고하세요.

### 4.2 셸 바깥 정점

면이 셋인 정점은 세 오프셋 평면의 교점을 씁니다. 면이 더 많으면 교점이 하나로 정해지지 않으므로 최소제곱 해를 구하고, 모든 이등분 평면 조각을 덮도록 바깥으로 여유를 둡니다.

```text
minimize Σ (dot(n_f, d) - maxLayers * voxelSize)^2      // d = 정점에서 밀어낼 벡터
miter 제한: length(d) <= 4 * maxLayers * voxelSize
```

이 정점은 **래스터화 범위를 정하는 용도**입니다. 실제 경계는 픽셀 셰이더의 평면이 결정하므로 조금 커도 그림은 바뀌지 않습니다. 작으면 윤곽이 잘립니다.

---

## 5. GPU 렌더링

```text
0. 셸 프리즘 래스터화  → 픽셀마다 DDA → G-Buffer + SV_Depth
1. 일반 메시·캐릭터     → 같은 깊이 버퍼로 깊이 테스트
2. 그림자 맵            → 광원 시점에서 0번과 같은 셰이더 (거친 설정 가능)
3. 조명                 → NormalTS 기반 법선 사용
```

### 5.1 어떤 면을 그릴 것인가

| 카메라 위치 | 그릴 면 | 깊이 출력 |
| :--- | :--- | :--- |
| 셸 바깥 | 프리즘 앞면 | 만난 점은 앞면보다 항상 멂 → 일반 Z는 `SV_DepthGreaterEqual`, Reverse-Z는 `SV_DepthLessEqual` |
| 셸 안 (벽에 바짝 붙음) | 프리즘 뒷면, 래스터 깊이 테스트 끔 | `SV_Depth` |

앞면 방식은 보수적 깊이 출력 덕분에 이미 가려진 픽셀을 셰이더 실행 전에 버릴 수 있습니다. 카메라에서 셸까지의 거리가 `near + 셸 두께`보다 가까운 삼각형만 두 번째 방식으로 분리하세요.

### 5.2 프리즘 안 탐색

```hlsl
StructuredBuffer<ShellTri>  Tris   : register(t0);
StructuredBuffer<ShellEdge> Edges  : register(t1);
Texture2D<uint>             HeightCount : register(t2);   // 머티리얼별로 바인딩

static const uint SHARED_EDGE = 0x80000000u;

float3 ToShell(ShellTri t, float3 p, float w)
{
    return float3(dot(t.worldToShell[0].xyz, p) + t.worldToShell[0].w * w,
                  dot(t.worldToShell[1].xyz, p) + t.worldToShell[1].w * w,
                  dot(t.worldToShell[2].xyz, p) + t.worldToShell[2].w * w);
}

// 반공간 a + t*b >= 0 으로 구간을 줄인다
void ClipHalfSpace(float a, float b, inout float t0, inout float t1)
{
    if (abs(b) < 1e-8) { if (a < 0) t1 = -1; }
    else if (b > 0)    t0 = max(t0, -a / b);
    else               t1 = min(t1, -a / b);
}

bool TraceShell(ShellTri tri, float3 ro, float3 rd, int maxLayers,
                out float tHit, out int3 cell, out int axis)
{
    tHit = 0; cell = 0; axis = 2;
    float3 o = ToShell(tri, ro, 1), d = ToShell(tri, rd, 0);

    float t0 = 0, t1 = 1e6;
    ClipHalfSpace(o.z, d.z, t0, t1);                       // 바닥 h >= 0
    ClipHalfSpace(maxLayers - o.z, -d.z, t0, t1);          // 천장 h <= maxLayers
    for (int e = 0; e < 3; e++)
        ClipHalfSpace(dot(tri.sidePlane[e].xyz, ro) + tri.sidePlane[e].w,
                      dot(tri.sidePlane[e].xyz, rd), t0, t1);
    if (t0 > t1) return false;

    const float eps = 1e-5;
    float3 p     = o + d * (t0 + eps);
    int3   c     = int3(floor(p));
    int3   stepI = int3(sign(d));
    float3 inv   = 1.0 / max(abs(d), 1e-8);
    float3 next  = t0 + eps + (float3(d.x > 0 ? c.x + 1 - p.x : p.x - c.x,
                                      d.y > 0 ? c.y + 1 - p.y : p.y - c.y,
                                      d.z > 0 ? c.z + 1 - p.z : p.z - c.z)) * inv;
    float t = t0;

    [loop] for (int i = 0; i < 128 && t <= t1 + eps; i++)
    {
        if (c.z < 0) break;                                // 바닥을 지나면 메시 표면
        if (c.z < (int)ColumnCount(tri, c.xy)) { tHit = t; cell = c; return true; }

        if (next.x < next.y && next.x < next.z) { t = next.x; next.x += inv.x; c.x += stepI.x; axis = 0; }
        else if (next.y < next.z)               { t = next.y; next.y += inv.y; c.y += stepI.y; axis = 1; }
        else                                    { t = next.z; next.z += inv.z; c.z += stepI.z; axis = 2; }
    }

    // 개수가 0인 칸을 지나 바닥으로 나가면 원래 삼각형 표면을 그린다
    float3 exitP = o + d * t1;
    if (d.z < 0 && abs(exitP.z) < 1e-3)
    {
        tHit = t1; cell = int3(floor(exitP.xy), -1); axis = 2;
        return true;
    }
    return false;                                          // discard: 뒤쪽 셸이 그려진다
}
```

- 만난 점이 없으면 `discard`합니다. 시선이 볼록한 모서리를 스쳐 다음 삼각형으로 넘어가면, 그 삼각형의 프리즘이 따로 그려지면서 깊이 테스트가 가장 가까운 결과를 고릅니다.
- 걸음 수 상한에 걸린 픽셀은 디버그 색으로 표시하세요. 조용히 `discard`하면 벽에 구멍이 보입니다.
- 비스듬한 시선에서 걸음이 많으면 `HeightMax`로 `2^n × 2^n` 텍셀을 한 번에 건너뜁니다. **현재 층 `c.z`가 그 블록의 최댓값 이상**이고 다음 블록 경계까지 그 아래로 내려가지 않을 때만 건너뛸 수 있습니다.

### 5.3 모서리 높이 공유

늘어난 셸 영역의 UV는 삼각형 바깥입니다. 두 면이 각자 텍스처를 읽으면 이등분 평면에서 높이가 달라져 비스듬한 단면이 드러납니다. 높이를 공유하는 간선 바깥의 칸은 양쪽 값을 함께 읽어 큰 쪽을 사용합니다.

```hlsl
uint ColumnCount(ShellTri tri, int2 ij)
{
    float3 world = ShellCellCenterToWorldOnBase(tri, ij);           // h = 0 평면의 칸 중심
    for (int e = 0; e < 3; e++)
    {
        if ((tri.edgeIndex[e] & SHARED_EDGE) == 0) continue;
        if (!OutsideBaseEdge(tri, e, ij)) continue;                 // 칸이 원래 간선에 걸치거나 바깥인가

        ShellEdge ed = Edges[tri.edgeIndex[e] & ~SHARED_EDGE];
        float s = clamp(dot(world - ed.p0, ed.dir), 0, ed.length);
        s = (floor(s * ed.invVoxelSize) + 0.5) / ed.invVoxelSize;   // 두 면이 같은 칸으로 반올림
        float k = saturate(s / ed.length);
        uint a = LoadCount(ed.materialA, lerp(ed.uvA0, ed.uvA1, k));
        uint b = LoadCount(ed.materialB, lerp(ed.uvB0, ed.uvB1, k));
        return max(a, b);
    }
    return LoadCount(tri.materialId, ij);
}
```

- `ShellCellCenterToWorldOnBase`, `OutsideBaseEdge`, `LoadCount`는 프로젝트의 데이터 배치에 맞춰 구현합니다.
- `uvA`, `uvB`는 간선에서 **면 안쪽으로 반 텍셀** 옮긴 값으로 저장하세요. 경계에 정확히 두면 부동소수점 오차로 이웃 텍셀이 번갈아 선택됩니다.
- **오목한 간선은 공유하지 않습니다.** 셸이 줄어드는 쪽이라 삼각형 바깥 칸이 나오지 않습니다.
- UV가 이어진 완만한 간선은 연장된 UV가 이웃 면의 텍셀과 거의 같으므로 공유 처리가 필요 없습니다.
- 모든 칸에서 간선을 검사하면 비쌉니다. 전처리에서 간선과 닿지 않는 텍셀 범위를 저장하거나, 셸 진입 구간이 원래 삼각형 안이면 검사를 생략하세요.

### 5.4 법선과 깊이 출력

```text
윗면에 맞음 (axis == 2)  : NormalTS를 면의 TBN으로 변환
옆면에 맞음 (axis 0, 1)  : -sign(d[axis]) * (T 또는 B)
깊이                     : 만난 월드 위치를 현재 프레임의 ViewProj로 투영한 z / w
모션 벡터                : 같은 월드 위치를 이전 프레임 변환으로 투영
```

윗면 법선은 **칸 중심**에서 한 번 읽어 복셀마다 한 값으로 쓰면 블록 느낌이 유지됩니다. 픽셀마다 보간하면 매끈한 돌처럼 보입니다.

---

## 6. 게임 로직 연결

| 기능 | 사용할 형상 |
| :--- | :--- |
| 캐릭터 이동, 물리, 길 찾기 | 원래 삼각형 메시 |
| 총알, 데칼 위치, 정밀 선택 | 물리 엔진으로 후보 삼각형을 찾은 뒤 CPU판 `TraceShell` |
| 작은 파편, 발 IK | 필요할 때만 `HeightCount`를 읽어 보정 |

- 셸이 원래 메시보다 바깥에 있으므로, 물리 레이캐스트의 **첫 충돌만** 쓰면 볼록한 윤곽을 스치는 총알을 놓칩니다. 셸 두께만큼 부풀린 메시나 AABB로 후보를 찾으세요.
- 바깥쪽 변위는 충돌체를 복셀에 묻히게 합니다. 걷는 바닥의 변위를 1~2복셀로 제한하거나, 변위의 평균 높이를 원래 메시 면에 맞추세요.

---

## 7. 메시 조건과 실패 처리

| 증상 | 원인 | 처리 |
| :--- | :--- | :--- |
| 모서리에 배경이 보임 | 정점을 합치지 않아 열린 간선으로 분류됨 | 위치 기준으로 합친 뒤 인접 정보 생성 |
| 모서리를 따라 비스듬한 단면이 보임 | 두 면의 공유 높이가 다름 | `s` 반올림과 UV 안쪽 이동을 양쪽이 공유하는지 확인 |
| 면이 넷 이상 모인 정점에 작은 구멍 | 이등분 평면들이 한 직선에서 만나지 않음 | 정점 주변 높이를 낮추거나 모따기 삼각형 추가. 일반적인 해법은 이 문서에서 검증하지 않음 |
| 좁은 오목 모서리에서 돌이 사라짐 | 셸 두께가 면 폭보다 큼 | 그 메시의 `heightScale`을 낮추거나 폴리곤 구조 변경 |
| 복셀이 납작하거나 기울어짐 | UV가 늘어나거나 비스듬함 | 텍셀 밀도 검사 도구 추가. 허용 오차를 정해 임포트에서 경고 |
| 굽은 면의 삼각형마다 복셀 방향이 꺾임 | 삼각형마다 평평한 셸 사용 | 삼각형을 더 나누거나 낮은 변위 사용. 완전한 해결은 셸 매핑의 사면체 분할 |
| 먼 바닥이 반짝임 | 복셀이 픽셀보다 작음 | 거리에 따라 `heightScale`을 줄이고 원래 메시 + 밉된 색·법선으로 전환 |
| 윤곽이 직선으로 잘림 | 셸 바깥 정점이 작음 | 4.2의 여유 확대 |

원문도 당시 구현에 안티앨리어싱, 그림자, 주변광 차폐가 없다고 밝힙니다. 이 항목은 기존 렌더러의 기능으로 따로 계획하세요.

---

## 8. 방식 선택 기준

| | 복셀 변위 | 전체 장면 복셀화 | Silhouette POM |
| :--- | :--- | :--- | :--- |
| 표면 모양 | 면을 따라 놓인 블록 | 월드 축에 맞춘 블록 | 매끈한 요철 |
| 비스듬한 면 | 면을 따라 기욺 | 계단 | 면을 따라 기욺 |
| 지형 파괴·추가 | 어려움. 메시를 다시 만들어야 함 | 쉬움 | 어려움 |
| 기존 물리·길 찾기 | 그대로 사용 | 복셀용으로 새로 작성 | 그대로 사용 |
| 맞는 대상 | 정적인 레벨 지형과 건물 | 파괴가 핵심인 게임 | 사실적인 돌벽 |

---

## 9. 검증 체크리스트

- [ ] `heightScale = 0`일 때 원래 메시만 그린 화면과 깊이가 같은가.
- [ ] 정육면체, 45° 경사로, 오목한 방 모서리를 모든 방향에서 봤을 때 구멍이 없는가.
- [ ] 메시를 30° 돌려도 복셀 배치가 면에 붙어 함께 도는가.
- [ ] 걸음 수 상한에 걸린 픽셀이 0인가. 바닥과 5° 이하로 붙어서도 확인했는가.
- [ ] 카메라가 셸 안으로 들어가도 벽이 사라지지 않는가.
- [ ] 이웃한 두 삼각형의 경계에서 깊이 차이가 0.01복셀 이하인가.
- [ ] 1복셀보다 얕은 결이 광원을 움직일 때 명암으로 보이는가.
- [ ] 복셀을 실제 삼각형으로 만든 정답 메시와 깊이를 비교했는가.
- [ ] 총알이 맞은 위치와 화면에 그려진 복셀 표면이 일치하는가.
