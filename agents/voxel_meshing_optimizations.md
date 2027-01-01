# AGENTS.md — 3D 복셀 청크 메싱 (Bitwise Cull · Binary Greedy) & Global Lattice 구현 명세서

이 문서는 AI 코딩 에이전트가 **청크 기반 복셀 엔진(DirectX 12 / Vulkan)**에 메싱과 렌더링을 구현할 때 참고하는 명세서입니다. 핵심은 **64칸을 `uint64_t` 하나로 묶어 가려진 면을 지우고, 남은 면을 큰 사각형으로 합쳐 사각형 하나를 8바이트로 그리는 것**입니다. 메시를 만들지 않는 대안인 Global Lattice는 7장에 있습니다.

> **2D 시뮬레이터와의 관계**: [`voxel_meshing_optimizations.html`](../voxel_meshing_optimizations.html)은 같은 과정을 32×32칸 단면과 32비트 정수로 줄인 학습용 그림입니다. 구현은 이 문서를 기준으로 하세요.
>
> **범위**: 한 변이 같은 정육면체 복셀만 다룹니다. LOD, 지형 생성, 계단·울타리 같은 비정형 블록은 다루지 않습니다.

---

## 0. 근거와 불확실한 부분

HTML에 없는 내용은 본문에서 **[이 문서의 설계]**로 표시합니다.

| 내용 | 출처 | 상태 |
| :--- | :--- | :--- |
| 단순 메싱 → 비트 컬링 → 바이너리 그리디 → Global Lattice의 순서와 2D 알고리즘 | HTML | 코드를 읽고 실행해 확인 |
| 패딩 포함 64³, 안쪽 62³ | HTML 주석, [binary-greedy-meshing `mesher.h`](https://github.com/cgerikj/binary-greedy-meshing/blob/master/src/mesher.h) | 두 자료가 일치 |
| 사각형 8바이트, 정점 풀링, 방향별 그리기, T자 접점 틈 대책 | [같은 저장소 README](https://github.com/cgerikj/binary-greedy-meshing) | 공개 구현의 설명. 이 문서의 `q1` 배치와 병합 코드는 그 구현과 다름 |
| 꼭짓점 AO 식, AO가 같은 면만 병합, 대각선 뒤집기 | [0fps, AO 글](https://0fps.net/2013/07/03/ambient-occlusion-for-minecraft-like-worlds/) | HTML에는 AO가 없음. 3.3의 식을 시험으로 확인 |
| 그리디 결과는 최소 사각형 수가 아닐 수 있음 | [0fps, 메싱 글](https://0fps.net/2012/06/30/meshing-in-a-minecraft-game/) | 해당 글의 설명 |
| "Global Lattice"라는 이름과 발표자 | [godot-voxel-lattice README](https://github.com/bruce965/godot-voxel-lattice) | README가 Davis Morley의 Handmade Seattle 2022 발표를 출처로 밝힘. **발표 자체는 확인하지 않음** |
| 사각형 하나가 `uint32` 하나에 들어감 | HTML | **2D에서만 성립.** 3D는 위치 축과 재질 ID 때문에 부족함 (5장) |
| Global Lattice의 CPU 비용 0, 수정 칸당 업로드 1B | HTML | **메시 재생성 비용과 저장 데이터 크기만 뜻함.** 평면 범위 선택, 업로드 정렬, 프래그먼트 비용은 빠져 있음 |
| HTML 5단계의 CPU 연산 횟수 | HTML | **시간으로 해석하지 말 것.** 비트열을 만드는 칸 순회와 면 비트를 열로 옮기는 비용을 세지 않음 |
| 실제 프레임 시간, 메싱 시간, GPU 비용 | 없음 | 측정하지 않음. 대상 기기에서 직접 잴 것 |

### 코드 검증 상태

- **CPU 알고리즘**: C++ 코드와 같은 이름·순서로 쓴 Python 참조 구현을 시험했습니다. 청크 131개(무작위·상자·지형·꽉 찬 블록·체커보드, 한 변 16칸과 64칸)에서 합친 사각형이 칸 단위로 구한 면을 **빠짐과 겹침 없이 한 번씩** 덮었습니다. 재질과 AO가 다른 칸이 섞인 사각형도 없었습니다.
- **C++ 코드**: 2~5장의 코드를 `constexpr`로 바꿔 clang의 컴파일 시간 평가기로 실행했습니다. 16³ 청크 8개와 64³ 청크 1개에서 사각형의 순서와 값이 Python 결과와 같았습니다. 실행 파일로 빌드하지는 않았고, 속도도 재지 않았습니다.
- **HLSL 코드**: `d3dcompiler_47`의 `vs_5_1`·`ps_5_1`로 컴파일만 했습니다. 정점 풀기와 Lattice 판정은 같은 식을 Python으로 시험했습니다. GPU에서 실행하지 않았고, DXC와 SPIR-V 변환도 확인하지 않았습니다.

---

## 1. 2D 시뮬레이터 ↔ 3D 대응표

| 단계 | 2D 시뮬레이터 | 3D 구현 |
| :--- | :--- | :--- |
| 격자 | 32×32, 안쪽 30×30, `uint32` | 64³, 안쪽 62³, `uint64_t` |
| 1. Naive | 블록마다 변 4개 | 블록마다 면 6개. **디버그용 정답**으로만 사용 |
| 2. Bitwise Face Culling | 행·열을 1비트 밀어 `±X`, `±Y` 변을 찾음 | 세 축의 비트열로 여섯 방향의 면 마스크를 만듦 (3.2) |
| 3. Binary Greedy, "2D 면적 Quad" | 채워진 칸을 W×H 사각형으로 병합 | **한 방향·한 층의 면 마스크**를 W×H 사각형으로 병합 (4장). 병합 방식이 같음 |
| 3. Binary Greedy, "외곽 노출 Edge" | 노출된 변을 긴 선분으로 병합 | 면 컬링 후 병합하는 순서가 같음. 3D에서는 선분 대신 사각형이므로 위 행과 합쳐 한 과정이 됨 |
| "같은 색끼리만 병합" 켬 | 재질별 마스크 4장 | 재질을 병합 키에 포함 (4.1) |
| "같은 색끼리만 병합" 끔 | 점유 여부만 보고 병합, 첫 칸의 재질을 대표로 사용 | 점유만 보고 병합한 뒤 **픽셀 셰이더가 칸마다 재질을 조회** (6.4). 대표 재질 하나로 칠하면 틀림 |
| 4. Global Lattice | 고정 격자선의 칸마다 그리기/버리기 판정 | 고정 평면 + 3D 재질 텍스처 + `discard` (7장) |
| 4. 시야각 제외 | 칸 중심점으로 판정 | GPU 클리핑에 맡기고, 평면 범위만 CPU에서 제한. 중심점 판정은 가장자리 면을 없애므로 사용 금지 |
| 5. 비교표 | 변·사각형·격자선 개수를 한 축에 표시 | 단위가 서로 다름. 사각형 수, 셰이딩 픽셀 수, GPU 시간을 따로 측정 (8장) |

---

## 2. 데이터 구조와 패딩

```cpp
#include <bit>
#include <cstdint>
#include <vector>

constexpr int P  = 64;                              // 패딩 포함 한 변
constexpr int LO = 1, HI = 62;                      // 안쪽 좌표 범위 (양 끝 포함)
constexpr uint64_t INNER = 0x7FFFFFFFFFFFFFFEull;   // 비트 1..62

struct ChunkInput
{
    uint16_t id[P * P * P];      // x + P*(y + P*z), 0 = 공기
    uint64_t col[3][P][P];       // col[d][i][j]의 비트 k = 축 d 좌표 k가 불투명한가
};

struct PackedQuad { uint32_t q0, q1; };

inline int Index(int x, int y, int z) { return x + P * (y + P * z); }

// 축 d, 층 a, 층 안 좌표 (u, v) → xyz.  U = (d+1)%3, V = (d+2)%3
inline void Cell(int d, int a, int u, int v, int (&p)[3])
{
    p[d] = a; p[(d + 1) % 3] = u; p[(d + 2) % 3] = v;
}
```

`ChunkInput`은 `id` 512KiB와 `col` 96KiB입니다. 스택에 두지 말고 힙이나 풀에서 할당하세요.

축 규칙은 모든 단계에서 같습니다. `U × V = +d`이므로 세 축의 코드를 따로 쓰지 않아도 됩니다.

| 축 `d` | `col[d][i][j]`의 `i`, `j` | 면 안의 `u`, `v` |
| :--- | :--- | :--- |
| 0 (X) | y, z | y, z |
| 1 (Y) | z, x | z, x |
| 2 (Z) | x, y | x, y |

면 번호는 `face = 2*d + (음의 방향이면 1)`입니다. 순서는 `+X, −X, +Y, −Y, +Z, −Z`입니다.

### 2.1 청크 경계 패딩

- 좌표 `0`과 `63`에는 **이웃 청크의 가장 바깥 칸**을 복사합니다. 이 칸은 비교에만 쓰고 면을 만들지 않습니다.
- 면 컬링만 하면 면으로 맞닿은 이웃 6개가 필요합니다. **AO까지 쓰면 모서리와 꼭짓점으로 맞닿은 이웃을 포함한 26개**가 필요합니다. [이 문서의 설계]
- 이웃이 아직 로드되지 않았다면 메싱을 미루거나, 임시로 공기로 채운 뒤 이웃이 도착하면 다시 메싱하세요. 공기로 채우면 청크 사이에 안 보이는 벽이 생깁니다. 꽉 찬 3×3×3 청크(안쪽 6칸) 시험에서는 면이 1,944개에서 5,832개로 늘었습니다.
- HTML의 패딩 옵션을 끄면 메싱 범위가 32×32로 넓어지고 바깥을 공기로 봅니다. 3D의 "패딩 없음"과 같은 뜻으로 옮기지 마세요.

### 2.2 수정과 재메싱 [이 문서의 설계]

한 칸이 바뀌면 `id` 한 칸과 `col`의 비트 세 개만 고치면 됩니다.

```cpp
void SetVoxel(ChunkInput& c, int x, int y, int z, uint16_t id)   // 0..63, 패딩 좌표도 가능
{
    c.id[Index(x, y, z)] = id;
    auto put = [&](uint64_t& w, int k) {
        w = (w & ~(1ull << k)) | (uint64_t(id != 0) << k);
    };
    put(c.col[0][y][z], x);
    put(c.col[1][z][x], y);
    put(c.col[2][x][y], z);
}
```

경계 칸을 고치면 이웃 청크의 패딩도 고치고 **이웃도 다시 메싱**해야 합니다. 축마다 안쪽 좌표가 `1`이면 `−1` 쪽, `62`이면 `+1` 쪽 이웃이 후보입니다.

- AO를 쓰면 축별 후보의 **모든 조합**을 다시 메싱합니다. 꼭짓점 칸은 이웃 7개에 영향을 줍니다.
- AO가 없으면 한 축만 다른 이웃, 즉 최대 3개면 충분합니다.
- 함께 바뀐 청크의 새 메시는 같은 프레임에 교체합니다. 따로 교체하면 한두 프레임 동안 구멍이 보입니다.

---

## 3. 면 마스크와 AO

### 3.1 비트열 만들기

HTML의 `buildOccupancyMasks`를 세 축으로 늘린 것입니다. 이 과정은 모든 칸을 읽으므로, 처음 한 번만 만들고 이후에는 `SetVoxel`로 부분 갱신하세요.

```cpp
void BuildColumns(ChunkInput& c)
{
    for (auto& axis : c.col) for (auto& row : axis) for (uint64_t& w : row) w = 0;
    for (int z = 0; z < P; ++z)
    for (int y = 0; y < P; ++y)
    for (int x = 0; x < P; ++x)
        if (c.id[Index(x, y, z)] != 0) {
            c.col[0][y][z] |= 1ull << x;
            c.col[1][z][x] |= 1ull << y;
            c.col[2][x][y] |= 1ull << z;
        }
}
```

### 3.2 가려진 면 지우기

HTML 2단계의 식을 한 열에 그대로 적용하면 다음과 같습니다.

```text
+d 면 = w & ~(w >> 1) & INNER
−d 면 = w & ~(w << 1) & INNER
```

`INNER`를 빼면 패딩 칸에도 면이 생깁니다. HTML 2단계의 공식 상자에는 이 항이 빠져 있지만, HTML 코드에는 들어 있습니다.

이 방식은 결과 비트가 깊이 방향으로 놓이므로, 병합 전에 비트를 층별로 옮겨야 합니다. 3D에서는 비트가 처음부터 `v` 방향으로 놓인 열을 골라 **옆 층의 워드와 비교**하면 옮기는 과정이 없어집니다. 두 방식의 결과가 같음을 시험으로 확인했습니다. [이 문서의 설계]

```cpp
// face 방향, 층 a의 노출 면. rows[u]의 비트 v
bool BuildFaceRows(const ChunkInput& c, int face, int a, uint64_t (&rows)[P])
{
    const int  d  = face >> 1;
    const auto& V = c.col[(d + 2) % 3];             // 비트가 v 방향인 열: V[a][u]
    const int  nb = (face & 1) ? a - 1 : a + 1;
    uint64_t any = 0;
    for (int u = 0; u < P; ++u) rows[u] = 0;
    for (int u = LO; u <= HI; ++u) {
        rows[u] = V[a][u] & ~V[nb][u] & INNER;
        any |= rows[u];
    }
    return any != 0;
}
```

**반투명 블록** [이 문서의 설계]: 위 코드는 `id != 0`을 모두 불투명으로 봅니다. 물·유리가 있으면 불투명 열 `O`와 반투명 무리별 열 `T`를 따로 만듭니다. 불투명 면은 `O & ~O'`, 반투명 면은 `T & ~(O' | T')`이며 `'`는 이웃 층입니다. 반투명 면은 별도 버퍼와 패스로 그립니다. 이 식은 반투명 무리가 하나일 때만 시험했습니다.

### 3.3 꼭짓점 AO [이 문서의 설계, HTML에 없음]

면 바로 바깥층에서 꼭짓점을 둘러싼 세 칸을 봅니다. 값은 `0`(어두움)~`3`(밝음)이며, 식은 0fps 글과 같습니다.

```cpp
constexpr int CU[4] = { 0, 1, 1, 0 };      // 꼭짓점 순서: (0,0) (1,0) (1,1) (0,1)
constexpr int CV[4] = { 0, 0, 1, 1 };

inline int Opaque(const ChunkInput& c, int d, int a, int u, int v)
{
    int p[3]; Cell(d, a, u, v, p);
    return int((c.col[0][p[1]][p[2]] >> p[0]) & 1);
}

uint32_t FaceAO(const ChunkInput& c, int face, int a, int u, int v)   // 2비트 × 4
{
    const int d = face >> 1, la = (face & 1) ? a - 1 : a + 1;
    uint32_t out = 0;
    for (int k = 0; k < 4; ++k) {
        const int du = CU[k] ? 1 : -1, dv = CV[k] ? 1 : -1;
        const int s1 = Opaque(c, d, la, u + du, v);
        const int s2 = Opaque(c, d, la, u, v + dv);
        const int co = Opaque(c, d, la, u + du, v + dv);
        const int ao = (s1 && s2) ? 0 : 3 - (s1 + s2 + co);
        out |= uint32_t(ao) << (2 * k);
    }
    return out;
}
```

---

## 4. Binary Greedy Meshing

### 4.1 병합 조건

두 면은 **방향과 층이 같고, 병합 키가 같을 때만** 합칩니다.

```text
key = 재질 ID (16비트) | AO 꼭짓점 4개 (8비트) << 16
```

- 점유 비트만 비교하면 다른 재질이 한 사각형으로 합쳐집니다.
- AO는 평균이 아니라 **네 꼭짓점 값이 모두** 같아야 합니다.
- 이 조건이면 합친 뒤에도 AO 모양이 그대로입니다. 붙어 있는 두 면은 맞닿은 꼭짓점의 AO가 항상 같으므로, 네 값까지 같으면 합치는 방향으로 AO가 일정합니다. 합친 사각형의 보간값이 칸별 값과 같음을 시험으로 확인했습니다.
- 칸마다 다른 조명 값, 바이옴 색, 회전 상태가 있으면 그것도 키에 넣거나 픽셀 셰이더에서 조회하세요.

AO를 넣으면 병합이 줄어듭니다. 아래는 참조 구현이 62³ 청크에서 센 **사각형 개수**이며 시간 측정이 아닙니다.

| 장면 | 노출 면 | 재질 무시 | 재질만 | 재질 + AO |
| :--- | ---: | ---: | ---: | ---: |
| 꽉 찬 상자 | 23,064 | 6 | 6 | 6 |
| 완만한 지형, 재질 2종 | 10,192 | 6,501 | 7,108 | 9,371 |
| 무작위 상자 30개, 재질 4종 | 20,742 | 233 | 232 | 804 |
| 칸마다 무작위 50%, 재질 2종 | 358,526 | 236,291 | 287,109 | 357,019 |
| 3D 체커보드 | 714,984 | 714,984 | 714,984 | 714,984 |

"상자 30개"에서는 재질을 구분한 쪽이 1개 적습니다. 그리디가 최소 개수를 보장하지 않기 때문입니다.

### 4.2 한 층 병합하기

HTML은 재질마다 마스크를 따로 만들어 병합합니다. 3D에서 AO까지 키에 넣으면 키 종류가 많아지므로, **이웃과 키가 같은지를 비트로 만든 마스크 두 장**을 사용합니다. 두 방식이 같은 사각형을 만든다는 것을 시험으로 확인했습니다. [이 문서의 설계]

```cpp
struct PlaneScratch                     // 작업 스레드마다 하나
{
    uint64_t rows[P], eqU[P], eqV[P];
    uint32_t key[P][P];                 // key[u][v], 노출된 칸만 유효
};

PackedQuad PackQuad(int face, int a, int u, int v, int w, int h, uint32_t key);   // 5장

void MergePlane(PlaneScratch& s, int face, int a, std::vector<PackedQuad>& out)
{
    // 1) 이웃과 합칠 수 있는 곳을 비트로 기록
    for (int u = LO; u <= HI; ++u) {
        s.eqU[u] = s.eqV[u] = 0;
        for (uint64_t m = s.rows[u] & (s.rows[u] >> 1); m; m &= m - 1) {
            const int v = std::countr_zero(m);
            if (s.key[u][v] == s.key[u][v + 1]) s.eqV[u] |= 1ull << v;
        }
        for (uint64_t m = s.rows[u] & s.rows[u + 1]; m; m &= m - 1) {
            const int v = std::countr_zero(m);
            if (s.key[u][v] == s.key[u + 1][v]) s.eqU[u] |= 1ull << v;
        }
    }

    // 2) 시작점 → v 방향 길이 → u 방향 확장
    for (int u = LO; u <= HI; ++u) {
        while (s.rows[u] != 0) {
            const int v      = std::countr_zero(s.rows[u]);                 // 빈 칸 건너뛰기
            const int filled = std::countr_zero(~(s.rows[u] >> v));         // 아직 안 쓴 칸의 길이
            const int same   = std::countr_zero(~(s.eqV[u] >> v)) + 1;      // 키가 같은 길이
            const int h      = filled < same ? filled : same;
            const uint64_t run = ((1ull << h) - 1) << v;                    // h <= 62
            s.rows[u] &= ~run;

            int w = 1;
            while (u + w <= HI && (s.rows[u + w] & s.eqU[u + w - 1] & run) == run) {
                s.rows[u + w] &= ~run;                                      // 합친 칸은 즉시 지운다
                ++w;
            }
            out.push_back(PackQuad(face, a, u, v, w, h, s.key[u][v]));
        }
    }
}
```

- **`filled`를 생략하지 마세요.** `eqV`에는 앞선 사각형이 이미 가져간 칸도 남아 있습니다. 생략하면 사각형이 겹칩니다.
- `h`가 64이면 `1ull << h`는 C++에서 정의되지 않은 동작입니다. `INNER` 덕분에 여기서는 최대 62입니다. 마스크를 바꿔 64칸을 모두 쓰려면 `h == 64`를 따로 처리하세요.
- `std::countr_zero(0)`은 64를 돌려줍니다. `_BitScanForward64`로 바꾸면 입력이 0일 때 결과가 정의되지 않으므로 먼저 검사하세요.
- 사각형은 항상 `v` 방향을 먼저 잡습니다. HTML의 "세로를 먼저 잡고 오른쪽으로 넓히기"와 같은 순서입니다.

### 4.3 청크 전체

```cpp
struct ChunkMesh { std::vector<PackedQuad> quads; uint32_t first[7]; };   // first[f]..first[f+1]

void MeshChunk(const ChunkInput& c, PlaneScratch& s, ChunkMesh& out)
{
    out.quads.clear();
    for (int face = 0; face < 6; ++face) {
        out.first[face] = uint32_t(out.quads.size());
        for (int a = LO; a <= HI; ++a) {
            if (!BuildFaceRows(c, face, a, s.rows)) continue;
            for (int u = LO; u <= HI; ++u)
                for (uint64_t m = s.rows[u]; m; m &= m - 1) {
                    const int v = std::countr_zero(m);
                    int p[3]; Cell(face >> 1, a, u, v, p);
                    s.key[u][v] = uint32_t(c.id[Index(p[0], p[1], p[2])])
                                | FaceAO(c, face, a, u, v) << 16;
                }
            MergePlane(s, face, a, out.quads);
        }
    }
    out.first[6] = uint32_t(out.quads.size());
}
```

- 사각형이 방향별로 이어져 저장되므로 6장에서 방향 단위로 그릴 수 있습니다.
- 청크마다 독립적이므로 작업 스레드에 나눠 줄 수 있습니다. 작업을 시작할 때 청크 버전 번호를 기록하고, 끝났을 때 번호가 바뀌었으면 결과를 버리세요. [이 문서의 설계]

---

## 5. 사각형 패킹 (8바이트) [이 문서의 설계]

HTML의 32비트 배치는 `x6 y6 (w−1)6 (h−1)6 방향3 재질5`입니다. 3D에서는 `z`가 추가되어 위치와 크기만으로 30비트이고, 방향까지 넣으면 33비트입니다. **`uint32` 두 개를 사용하세요.**

| 워드 | 비트 | 내용 |
| :--- | :--- | :--- |
| `q0` | 0–5, 6–11, 12–17 | 시작 칸의 `x`, `y`, `z` (패딩 포함 좌표 1..62) |
| | 18–23 | `w − 1` (`u` 방향) |
| | 24–29 | `h − 1` (`v` 방향) |
| | 30–31 | 비움 |
| `q1` | 0–15 | 재질 ID |
| | 16–23 | AO 2비트 × 4 |
| | 24–26 | `face` 0..5 |
| | 27 | 대각선 뒤집기 |
| | 28–31 | 비움 |

```cpp
PackedQuad PackQuad(int face, int a, int u, int v, int w, int h, uint32_t key)
{
    int p[3]; Cell(face >> 1, a, u, v, p);
    const uint32_t ao = key >> 16;
    const uint32_t a0 = ao & 3, a1 = (ao >> 2) & 3, a2 = (ao >> 4) & 3, a3 = (ao >> 6) & 3;
    const uint32_t flip = (a0 + a2 < a1 + a3) ? 1u : 0u;
    PackedQuad q;
    q.q0 = uint32_t(p[0]) | uint32_t(p[1]) << 6 | uint32_t(p[2]) << 12
         | uint32_t(w - 1) << 18 | uint32_t(h - 1) << 24;
    q.q1 = (key & 0xFFFFu) | ao << 16 | uint32_t(face) << 24 | flip << 27;
    return q;
}
```

- 시작 칸은 **면을 가진 블록의 좌표**입니다. HTML은 `+X`, `+Y` 면에 `x+1`을 저장하지만, 여기서는 정점 셰이더가 양의 방향일 때 `+1`을 더합니다. 두 방식을 섞으면 면이 한 칸 밀립니다.
- `flip`은 네 꼭짓점의 AO 합이 큰 쪽 대각선을 고릅니다. 규칙이 없으면 같은 모양의 구석이 방향에 따라 다르게 보입니다.

---

## 6. 렌더링 [이 문서의 설계]

### 6.1 정점 풀링

정점 버퍼와 인덱스 버퍼 없이 사각형마다 정점 6개를 그립니다.

```hlsl
struct PackedQuad { uint q0; uint q1; };
StructuredBuffer<PackedQuad> Quads : register(t0);

cbuffer DrawConstants : register(b0)
{
    float3 ChunkOriginRel;   // 청크 안쪽 시작점 − 카메라 위치 (월드 단위)
    float  VoxelSize;
    uint   FirstQuad;        // 이 드로우의 첫 사각형
    uint3  _pad0;
};
cbuffer ViewConstants : register(b1)
{
    float4x4 ViewProjRel;    // 카메라를 원점으로 둔 뷰·투영
};

struct VSOut
{
    float4 pos   : SV_Position;
    float3 local : TEXCOORD0;                 // 청크 안쪽 좌표, 칸 단위 (0..62)
    float  ao    : TEXCOORD1;
    nointerpolation uint info : TEXCOORD2;    // 재질 16비트 | face << 16
};

static const uint  TRI[12] = { 0,1,2, 0,2,3,   1,2,3, 1,3,0 };
static const uint2 CORNER[4] = { uint2(0,0), uint2(1,0), uint2(1,1), uint2(0,1) };
static const float AO_CURVE[4] = { 0.45, 0.65, 0.82, 1.0 };   // 시작값. 아트 방향에 맞게 조정

VSOut VS_Chunk(uint vid : SV_VertexID)
{
    PackedQuad q = Quads[FirstQuad + vid / 6];
    uint face = (q.q1 >> 24) & 7, d = face >> 1, neg = face & 1;
    uint t = vid % 6;
    if (neg) t = 5 - t;                                 // 음의 방향은 감는 순서를 뒤집는다
    uint k = TRI[((q.q1 >> 27) & 1) * 6 + t];

    float3 axisD = float3(d == 0, d == 1, d == 2);
    float3 axisU = axisD.zxy;                           // (d+1) % 3
    float3 axisV = axisD.yzx;                           // (d+2) % 3
    float3 cell  = float3(q.q0 & 63, (q.q0 >> 6) & 63, (q.q0 >> 12) & 63) - 1.0;
    float2 size  = float2((q.q0 >> 18) & 63, (q.q0 >> 24) & 63) + 1.0;

    VSOut o;
    o.local = cell + (neg ? 0.0 : 1.0) * axisD
            + (CORNER[k].x * size.x) * axisU + (CORNER[k].y * size.y) * axisV;
    o.pos   = mul(ViewProjRel, float4(ChunkOriginRel + o.local * VoxelSize, 1.0));
    o.ao    = AO_CURVE[(q.q1 >> (16 + 2 * k)) & 3];
    o.info  = (q.q1 & 0xFFFF) | (face << 16);
    return o;
}
```

- 이 정점 순서는 오른손 좌표계에서 **바깥에서 볼 때 반시계 방향**입니다. D3D12에서는 `FrontCounterClockwise = TRUE`, Vulkan에서는 뷰포트 Y 뒤집기 여부까지 포함해 앞면 설정을 맞추세요. 왼손 월드 좌표계라면 반대입니다.
- **`StartVertexLocation`으로 사각형 위치를 넘기지 마세요.** D3D12의 `SV_VertexID`에는 시작 위치가 [포함되지 않지만](https://github.com/microsoft/hlsl-specs/blob/main/proposals/0015-extended-command-info.md), DXC는 Vulkan에서 이를 [`VertexIndex`로 바꿉니다](https://github.com/microsoft/DirectXShaderCompiler/blob/main/docs/SPIR-V.rst). 시작 위치를 항상 `0`으로 두고 `FirstQuad`로 넘기면 두 API가 같은 결과를 냅니다.
- 카메라에서 뺀 좌표를 CPU에서 배정밀도로 계산하세요. 월드 좌표를 `float`로 넘기면 먼 곳에서 정점이 떨립니다.

### 6.2 그리기 단위

```text
청크 프러스텀 컬링 → 방향별 컬링 → 간접 드로우 (정점 수 = 사각형 수 × 6, FirstQuad)
```

HTML 4단계처럼 카메라가 볼 수 없는 방향은 통째로 뺄 수 있습니다. 청크 안쪽 범위를 `[mn, mx]`라고 할 때:

- `+d` 면: `camera[d] > mn[d]`일 때만 그립니다.
- `−d` 면: `camera[d] < mx[d]`일 때만 그립니다.
- 직교 투영 그림자 맵에서는 카메라 위치 대신 **광원 방향의 부호**를 사용합니다. 메인 카메라의 컬링 결과를 그림자 패스에 재사용하지 마세요.

D3D12는 `ExecuteIndirect`에 루트 상수와 드로우 인자를 함께 넣습니다. Vulkan은 드로우 번호로 드로우별 버퍼를 읽습니다. 간접 드로우를 도입하기 전에 청크·방향별 일반 드로우로 먼저 결과를 확인하세요.

### 6.3 텍스처 반복과 재질

```hlsl
Texture2DArray<float4> AlbedoArray : register(t1);
SamplerState           LinearWrap  : register(s0);

float2 FaceUV(float3 local, uint face)          // Y가 위쪽인 월드 기준
{
    uint d = face >> 1;
    return (d == 0) ? float2(local.z, -local.y)
         : (d == 1) ? local.xz : float2(local.x, -local.y);
}

float4 PS_Chunk(VSOut i) : SV_Target
{
    uint  mat  = i.info & 0xFFFF, face = i.info >> 16;
    float4 c   = AlbedoArray.Sample(LinearWrap, float3(FaceUV(i.local, face), mat));
    return float4(c.rgb * i.ao, 1.0);
}
```

- 합친 사각형은 UV가 1을 넘습니다. **텍스처 배열 + Wrap 샘플러**를 사용하세요. 아틀라스에서는 옆 타일이 나타나고, `frac`을 쓰면 칸 경계에서 밉 단계가 튑니다.
- 재질 ID와 텍스처 층은 같다고 가정했습니다. 윗면과 옆면이 다르면 `재질 × face → 층` 표를 둡니다.

### 6.4 재질을 픽셀에서 조회하는 방식

HTML의 "같은 색끼리만 병합"을 끈 경우입니다. 키에서 재질을 빼면 사각형이 줄지만, 청크 재질 텍스처가 GPU에 있어야 합니다. 픽셀 셰이더에서 면 안쪽으로 반 칸 들어간 칸을 읽습니다.

```hlsl
Texture3D<uint> ChunkTypes : register(t2);      // 안쪽 62^3

uint MaterialAt(float3 local, uint face)
{
    uint   d = face >> 1;
    float3 n = float3(d == 0, d == 1, d == 2) * ((face & 1) ? -1.0 : 1.0);
    int3   c = clamp(int3(floor(local - n * 0.5)), 0, 61);
    return ChunkTypes.Load(int4(c, 0));
}
```

AO는 여전히 정점 데이터이므로 키에 남겨야 합니다. 재질 경계에서는 `mat`이 픽셀마다 달라지므로 UV 미분은 `local`에서 구하세요. 위 `FaceUV`는 이 조건을 만족합니다.

---

## 7. The Global Lattice (메시 없는 방식)

월드에 고정한 축 정렬 평면을 그리고, 픽셀마다 평면 양옆의 칸을 읽습니다.

```text
카메라 쪽 칸 = 공기  그리고  반대쪽 칸 = 블록  →  그리기
그 밖                                         →  discard
```

카메라를 향한 노출 면과 이 판정의 결과가 같음을 60개 장면에서 시험했습니다. 남는 칸에는 **앞쪽 벽에 가려질 면도 포함**되므로 깊이 테스트가 필요합니다. HTML에는 깊이 비교가 없어 가려진 면도 실선으로 보입니다.

아래 코드와 창(window) 구조는 [이 문서의 설계]입니다. 크기가 `Sx, Sy, Sz`인 창은 평면이 `(Sx+1) + (Sy+1) + (Sz+1)`장입니다.

```hlsl
Texture3D<uint>        TypeTex    : register(t0);   // R8_UINT 또는 R16_UINT, 0 = 공기
Texture2DArray<float4> AlbedoArr  : register(t1);
SamplerState           WrapSamp   : register(s0);

cbuffer LatticeConstants : register(b0)
{
    int3   WindowMin;       uint Axis;              // 창 시작 칸(월드 칸 좌표), 평면 축 0..2
    int3   WindowSize;      int  FirstPlane;        // 각 변은 2의 거듭제곱, 카메라에 가장 가까운 평면
    float3 WindowOriginRel; int  PlaneStep;         // 창 시작점 − 카메라, +1 또는 −1
    float  VoxelSize;       uint OutsideType;       // 창 밖 칸의 재질
    uint2  _pad1;
};
cbuffer LatticeView : register(b1) { float4x4 LatticeViewProjRel; };

struct LatOut
{
    float4 pos  : SV_Position;
    float3 grid : TEXCOORD0;                        // 창 안 좌표, 칸 단위
    nointerpolation int plane : TEXCOORD1;
};

static const float2 QUAD[6] = { float2(0,0), float2(1,0), float2(1,1),
                                float2(0,0), float2(1,1), float2(0,1) };

LatOut VS_Lattice(uint vid : SV_VertexID, uint inst : SV_InstanceID)
{
    LatOut o;
    o.plane = FirstPlane + int(inst) * PlaneStep;
    float3 axisD = float3(Axis == 0, Axis == 1, Axis == 2);
    float3 inPlane = QUAD[vid].x * axisD.zxy + QUAD[vid].y * axisD.yzx;
    o.grid = axisD * o.plane + inPlane * float3(WindowSize);
    o.pos  = mul(LatticeViewProjRel, float4(WindowOriginRel + o.grid * VoxelSize, 1.0));
    return o;
}

bool InWindow(int3 c) { return all(c >= 0) && all(c < WindowSize); }

uint LoadType(int3 c)
{
    uint t = TypeTex.Load(int4((c + WindowMin) & (WindowSize - 1), 0));   // 순환 주소
    return InWindow(c) ? t : OutsideType;
}

float4 PS_Lattice(LatOut i) : SV_Target
{
    bool positive = PlaneStep < 0;                  // 카메라가 평면의 + 쪽 → +d 면
    int3 axisD = int3(Axis == 0, Axis == 1, Axis == 2);
    int3 cell  = clamp(int3(floor(i.grid)), 0, WindowSize - 1);
    int3 above = cell * (1 - axisD) + axisD * i.plane;
    int3 below = above - axisD;

    int3 backCell  = positive ? below : above;
    int3 frontCell = positive ? above : below;
    if (!InWindow(backCell)) discard;               // 창 밖 블록의 면은 그리지 않는다
    uint backType  = LoadType(backCell);
    uint frontType = LoadType(frontCell);
    if (frontType != 0 || backType == 0) discard;

    float2 uv = (Axis == 0) ? float2(i.grid.z, -i.grid.y)
              : (Axis == 1) ? i.grid.xz : float2(i.grid.x, -i.grid.y);
    return AlbedoArr.Sample(WrapSamp, float3(uv, backType));
}
```

축마다 두 번, 모두 여섯 번 그립니다. `cam`은 창 기준 칸 좌표입니다.

| 묶음 | `FirstPlane` | `PlaneStep` | 마지막 평면 |
| :--- | :--- | ---: | ---: |
| 카메라보다 아래쪽 (`+d` 면) | `min(Size, ceil(cam[d]) − 1)` | −1 | 0 |
| 카메라보다 위쪽 (`−d` 면) | `max(0, floor(cam[d]) + 1)` | +1 | `Size` |

- 인스턴스 수는 `|마지막 − FirstPlane| + 1`입니다. `FirstPlane`이 범위를 벗어나면 그 묶음을 건너뜁니다.
- 컬 모드는 `NONE`으로 둡니다. 보이는 쪽은 이미 `PlaneStep`이 정합니다.
- **층 축의 칸 번호를 `floor(worldPos)`로 구하지 마세요.** 평면 위에서는 값이 정수라 작은 오차에도 앞뒤 칸이 바뀝니다. 평면 번호를 `nointerpolation`으로 넘깁니다.
- 각 묶음은 가까운 평면부터 그립니다. 다만 세 축의 평면이 서로 교차하므로 완전한 앞뒤 정렬은 아닙니다. 가린 픽셀의 셰이더를 얼마나 생략하는지는 `discard`와 깊이 쓰기 처리에 달려 있으므로 대상 GPU에서 재세요.
- 카메라가 창 밖에 있고 `OutsideType = 0`이면 창 가장자리에서 잘린 지형 단면이 벽처럼 보입니다. 단면을 숨기려면 `0`이 아닌 값으로 두세요. 카메라가 창 안에 있으면 잘린 단면은 카메라를 향하지 않으므로 어느 값이든 결과가 같습니다.
- 칸을 고치면 텍셀 하나만 바꾸면 됩니다. 실제 업로드에는 API의 행 간격·오프셋 정렬이 적용되므로 수정분을 모아 한 번에 복사하거나 컴퓨트 셰이더로 쓰세요.
- 창이 움직이면 새로 들어온 층만 순환 주소에 덮어씁니다. 이전 프레임의 GPU 작업이 읽는 텍스처를 배리어 없이 덮어쓰지 마세요.
- 꼭짓점 AO 데이터가 없습니다. AO가 필요하면 픽셀 셰이더에서 바깥층 칸을 추가로 읽어 계산해야 합니다.

---

## 8. 방식 선택 기준

| | 컬링만 | Binary Greedy | Global Lattice |
| :--- | :--- | :--- | :--- |
| 수정할 때 CPU가 할 일 | 면 마스크 다시 계산 | 면 마스크 + 병합, 경계면 이웃도 | 재질 텍셀 갱신 |
| GPU 도형 수를 정하는 것 | 노출 면 수 | 재질·AO 경계의 복잡도 | 창 크기 (장면과 무관) |
| 픽셀 비용 | 보이는 면 | 보이는 면 | 화면을 덮는 평면 수 × 텍스처 조회 2회 |
| 불리한 장면 | 넓고 평평한 벽 | 체커보드, 칸마다 다른 재질 | 빈 공간이 많고 해상도가 높은 장면 |
| T자 접점 틈 | 없음 | 생김 | 없음. 단, 직각 모서리의 픽셀 누락은 따로 확인 |
| 꼭짓점 AO | 쉬움 | 키에 포함, 병합 감소 | 픽셀에서 추가 조회 |
| 맞는 대상 | 첫 구현, 아주 자주 바뀌는 작은 영역 | **일반적인 블록 월드의 기본값** | 좁은 범위에서 매 프레임 많이 바뀌는 복셀 |

"맞는 대상" 행은 비용 구조에서 끌어낸 권장이며 측정값이 아닙니다. 컬링만 → Binary Greedy 순서로 구현하고, 메싱 시간이 실제로 문제일 때만 Global Lattice를 비교하세요. 비교할 때는 메싱 CPU 시간, 업로드 바이트, GPU 시간을 **같은 카메라 경로**에서 각각 기록합니다.

HTML 5단계 그래프만 보고 고르지 마세요. Lattice의 "도형 50"은 화면을 가로지르는 선의 수이고, Naive의 "도형 1,452"는 한 칸짜리 변의 수입니다. 공식 상자의 "3단계 = 도형 수 최소"도 항상 맞지는 않습니다. 체커보드 프리셋에서 사각형은 288개, 격자선은 50개입니다.

---

## 9. 실패 증상과 처리

| 증상 | 원인 | 처리 |
| :--- | :--- | :--- |
| 청크 경계마다 땅속에 벽이 있음 | 패딩이 비어 있음 | 이웃의 바깥 칸을 복사하고, 이웃이 로드되면 다시 메싱 |
| 블록을 부순 자리에 구멍이 보이고 하늘이 비침 | 이웃 청크를 다시 메싱하지 않음 | 2.2의 후보 청크를 함께 갱신·교체 |
| 경계 바깥쪽 면이 두 번 그려짐 | 패딩 칸에서도 면을 만듦 | `& INNER` 확인 |
| 풀밭에 돌 무늬가 번짐 | 점유 비트만 보고 병합 | 재질을 키에 포함하거나 6.4처럼 픽셀에서 조회 |
| 큰 벽에서 AO가 길게 늘어남 | AO가 다른 칸까지 병합 | 꼭짓점 네 값 전체를 키에 포함 |
| 청크 경계에서만 AO가 끊김 | 대각선 이웃의 패딩이 비어 있음 | 이웃 26개의 패딩 채우기 |
| 면 일부가 겹쳐 깜박임 | 확장한 칸의 비트를 지우지 않았거나 `filled`를 빠뜨림 | 4.2의 두 줄을 확인하고 10장의 덮개 시험 실행 |
| 한 방향의 면만 모두 사라짐 | 음의 방향 감는 순서, 앞면 설정 오류 | 컬링을 끄고 확인한 뒤 `5 - t`와 앞면 설정 수정 |
| 양의 방향 면이 한 칸 안쪽에 있음 | `+1`을 저장과 정점 셰이더 중 어디서도 더하지 않음 | 5장 규칙대로 정점 셰이더에서만 더함 |
| 벽에 하늘색 점이 반짝임 | 병합으로 생긴 T자 접점에서 래스터화 틈 발생 | 공개 구현처럼 사각형을 화면에서 약 1픽셀 넓히고 카메라 기준 좌표 사용. 반투명 면에는 적용하지 않음 |
| 타일 무늬가 한 번만 늘어나거나 옆 타일이 보임 | 아틀라스 UV를 그대로 사용 | 텍스처 배열 + Wrap |
| Vulkan에서만 엉뚱한 청크가 그려짐 | `SV_VertexID`의 시작값 차이 | 시작 정점 `0` 고정, `FirstQuad` 사용 |
| Lattice 표면이 지글거림 | 층 축의 칸을 보간값으로 계산 | 평면 번호를 정수로 전달 |
| Lattice가 해상도에 비례해 느려짐 | 버려지는 픽셀도 셰이더 실행 | 창 축소, 가까운 평면부터 그리기, 또는 Binary Greedy로 전환 |

---

## 10. 검증 체크리스트

- [ ] **덮개 시험**: 사각형을 칸 단위로 풀었을 때 여섯 이웃을 직접 검사한 면 집합과 같고, 모든 칸이 정확히 한 번 덮이는가. 무작위 밀도 2~98%, 꽉 참, 빈 청크, 체커보드를 포함한다.
- [ ] 사각형이 덮은 모든 칸의 재질과 AO 네 값이 사각형에 저장된 값과 같은가.
- [ ] 청크 3×3×3개의 면을 합친 결과가 전체를 한 덩어리로 계산한 결과와 같은가. AO까지 비교한다.
- [ ] 경계 면·모서리·꼭짓점 칸을 고쳤을 때 다시 메싱하지 않은 청크의 결과가 달라지지 않았는가.
- [ ] `SetVoxel`을 수백 번 실행한 `col`이 `BuildColumns`로 새로 만든 값과 같은가.
- [ ] 꽉 찬 62³ 청크(주변은 공기)가 정확히 사각형 6개인가.
- [ ] `PackQuad` 결과를 풀었을 때 좌표 1과 62, 크기 1과 62가 모두 복원되는가.
- [ ] 뒷면 컬링을 켠 화면과 끈 화면이 불투명 블록에서 같은가.
- [ ] 단색·조명 없음으로 그렸을 때 컬링만 한 메시와 그리디 메시의 화면이 같은가. T자 접점의 점은 별도로 기록한다.
- [ ] Global Lattice와 그리디 메시를 같은 카메라에서 그렸을 때 깊이와 재질이 같은가.
- [ ] 여러 작업 스레드에서 같은 청크를 연속으로 고쳐도 오래된 메시가 화면에 남지 않는가.
