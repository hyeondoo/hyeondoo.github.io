# AGENTS.md — hyeondoo.github.io 아카이브 공용 규칙

이 저장소는 복잡한 3D 그래픽스·엔진 알고리즘을 **사람이 직관적으로 이해할 수 있도록 시각화한 독립 실행형 HTML 문서**와, **AI 에이전트가 실제 프로젝트에 구현할 때 참고하는 기술 명세서**를 함께 관리하는 아카이브(`https://hyeondoo.github.io/`)입니다.

이 저장소에 새 문서를 작성하거나 기존 문서를 개선하는 모든 에이전트는 아래 지침을 반드시 준수하세요.

---

## 1. 저장소 구조 및 문서의 이중 역할

- `index.html`: 메인 문서 목차 페이지 (주제별 목록, 참고 링크, 검색, 문서 관계 그래프)
- `<name>.html`: **사람용 인터랙티브 학습/시각화 문서** (단일 HTML 파일)
- `agents/<name>.md`: **AI 에이전트용 실전 구현 기술 명세서** (Raw Markdown)
- `.nojekyll`: GitHub Pages가 `.md` 파일을 임의 변환하지 않고 원본 그대로 서빙하도록 유지하는 필수 파일 (삭제 금지)

> **역할 분리 원칙**:
> - `<name>.html`이 이해를 돕기 위해 2D 단면이나 소규모 격자로 단순화되어 있더라도, `agents/<name>.md`는 단순화된 HTML 코드의 유지보수 문서가 아니라 **실제 목표 환경(예: 3D GPU/복셀 렌더러)에 구현하기 위한 실전 명세서(데이터 구조, 패스 순서, 핵심 수식, 2D↔3D 대응표, 주의사항)**로 작성합니다.

### 1.1 공통 필수 규칙: 용어와 개념은 "왜 쓰는지"와 함께 설명

`<name>.html`과 `agents/<name>.md` **모두**에 적용합니다. 용어나 개념이 처음 나오는 자리에서 아래 두 가지를 반드시 함께 적으세요. 정의만 적고 끝내지 마세요.

1. **무엇인지**: 그 분야를 모르는 사람도 알 수 있는 쉬운 말 한 문장
2. **왜 쓰는지**: 없으면 어떤 문제가 생기고, 쓰면 무엇이 나아지는지 한두 문장

- 좋은 예: *"**프로브**: 공간에 일정한 간격으로 놓고 주변 빛을 저장하는 점입니다. 픽셀마다 사방의 빛을 직접 모으면 너무 느려서, 미리 모아 둔 가까운 프로브의 값을 섞어 씁니다."*
- 나쁜 예: *"**프로브**: 조도를 저장하는 샘플링 포인트."* (왜 필요한지 없고, 설명에 또 모르는 용어가 나옴)

지킬 점:
- **대상**: 기법 이름, 약어, 자료 구조, 수식과 그 기호, 화면의 옵션과 수치 이름. 약어는 처음에 풀어서 적습니다. 예: `DDA(격자를 한 칸씩 건너가며 레이를 추적하는 방법)`
- **이유는 구체적으로**: "성능을 위해", "품질 향상"처럼 어디에나 붙는 말 대신 무엇이 느리거나 틀리는지 적습니다. 대가나 쓰지 않아도 되는 경우가 있으면 함께 적습니다.
- **HTML**: 용어가 나오는 그 단계의 설명이나 범례 옆에 보이게 적습니다. 마우스를 올려야만 보이는 툴팁에만 두지 마세요. 가능하면 그 개념을 켜고 끄는 조작으로 이유를 눈으로 확인하게 합니다.
- **명세서**: 처음 나오는 곳에서 설명하거나, 앞부분에 `용어 | 무엇인지 | 왜 쓰는지` 표를 둡니다.
- 한 문서 안에서 같은 설명을 반복하지 않습니다. 다른 문서에서 설명했더라도 **문서마다 한 번은** 적습니다.
- 이유를 원문에서 확인할 수 없으면 지어내지 말고, 작성자의 해석임을 밝힙니다.

---

## 2. 사람용 인터랙티브 HTML (`<name>.html`) 작성 지침

사람이 복잡한 개념을 가장 빠르게 이해할 수 있도록 아래 5가지 원칙에 맞춰 설계하세요.

### 2.1 단계별 점진적 구성 (Step-by-Step Progression)
- 완성된 알고리즘 전체를 한 화면에 한꺼번에 쏟아붓지 마세요.
- **문제점이 드러나는 기준 단계(Baseline/Naive) → 핵심 해결 단계들(Stage 1, 2, 3...) → 비교** 순서로 탭이나 `+1 단계` 스텝 실행을 제공해, 이전 단계의 어떤 문제가 다음 단계에서 어떻게 해결되는지 눈으로 비교할 수 있게 만듭니다.

### 2.2 현재 단계의 그림을 이해하는 데 필요한 설명만 작성 (Visual-First Minimal Text)
- **그 단계에 나오는 개념과 화면의 그림을 이해하기 위한 설명만** 남기고, 배경 역사·발표 출처·추상적인 수식어·다음 단계의 개념을 미리 섞지 마세요.
- 단, 그 단계에 나오는 용어의 **뜻과 쓰는 이유(1.1절)는 줄이는 대상이 아닙니다.** 짧게 쓰되 빼지 마세요.
- 모든 설명 문장은 **지금 캔버스에 그려진 시각 요소(선 색상, 실선/점선, 화살표, 숫자, 하이라이트)**와 1:1로 대응되어야 합니다.
  - 좋은 예: *"초록 실선: 오른쪽이 빈 칸이라 바깥으로 드러난 면입니다. 벽 안쪽에 맞닿아 있던 빨간 선들은 모두 제거되었습니다."*
  - 나쁜 예: *"현대 CPU 아키텍처의 파이프라인 병목을 극복하기 위해 고안된 혁신적인 패러다임으로..."*

### 2.3 단계별 UI 문맥 격리 (Hide Irrelevant Controls & Panels)
- 현재 선택된 단계의 그림과 직접 관련 없는 보조 패널, 옵션 토글, 슬라이더는 화면에서 숨기세요(`display: none`).
- 하단 범례(Legend)와 상단 안내 문구도 **현재 탭의 캔버스에 실제로 그려지고 있는 기호만** 표시해 시선이 분산되지 않게 합니다.

### 2.4 직접 조작을 통한 인과관계 확인 (Interactive Cause & Effect)
- 정적인 그림 대신 사용자가 직접 블록을 그리거나, 테스트 포인트/카메라를 드래그하거나, 핵심 알고리즘 토글(예: 빛샘 방지 ON/OFF, 패딩 ON/OFF)을 껐다 켰을 때 **결과의 차이와 수치 변화가 즉시 화면에 나타나도록** 만드세요.

### 2.5 단일 파일 완결성 및 캔버스 레이아웃 안정성
- 별도 번들러(Vite, Webpack)나 로컬 외부 파일 참조 없이 **단일 `.html` 파일 하나**로 즉시 실행되어야 합니다.
- `requestAnimationFrame` 루프에서 캔버스를 리사이즈할 때 부모 요소의 테두리 포함 크기를 다시 대입해 화면이 매 프레임 아래로 길어지거나 찌그러지는 피드백 루프가 발생하지 않도록, **고정 비율 래퍼(`height: 0; padding-bottom: ...; position: relative;`) + `position: absolute; inset: 0;` 캔버스** 구조를 사용하세요.

---

## 3. 새 문서 추가 절차 및 `index.html` 카드 템플릿

1. 루트에 `<name>.html`을 작성하고, 필요 시 `agents/<name>.md`를 함께 작성합니다. 올리기 전에 두 파일의 용어마다 **무엇인지와 왜 쓰는지**(1.1절)가 있는지 확인합니다.
2. 아래 **섹션 4의 문서 목록 표**에 새 항목을 추가합니다.
3. `index.html`에서 문서에 맞는 주제 `<section class="topic" data-topic="...">`를 찾아, 그 안의 `<ul class="post-list">`에 아래 템플릿 형식 그대로 카드를 추가합니다 (기존 CSS 스타일을 임의로 변경하지 마세요. 에이전트 명세서가 없는 문서라면 `.doc-links` 블록만 생략합니다).

```html
<li data-id="<name>" data-short="그래프에 쓸 짧은 이름" data-related="<관련 문서 name> <관련 문서 name>"
    data-keywords="검색용 영어 이름 약어 다른 표기">
    <article class="post-card">
        <a class="post-main-link" href="./<name>.html">
            <div class="post-top">
                <span class="post-title">문서 제목</span>
                <span class="post-file"><name>.html</span>
            </div>
            <p class="post-desc">문서가 보여 주는 과정 한 줄 요약</p>
            <p class="post-when"><b>이럴 때</b> 이 문서가 필요한 상황</p>
        </a>
        <div class="card-footer">
            <div class="tags">
                <span class="tag">주제어1</span>
                <span class="tag">주제어2</span>
            </div>
            <div class="doc-links">
                <a class="agent-link" href="./agents/<name>.md" title="실제 구현용 AI 에이전트 기술 명세서 (Raw Markdown)">
                    3D Spec · AGENTS.md
                </a>
            </div>
        </div>
    </article>
</li>
```

### 3.1 그래프와 검색은 카드에서 자동으로 만들어집니다

`index.html`의 스크립트는 위 카드만 읽습니다. 그래프 데이터를 따로 고치지 마세요.

| 카드의 값 | 쓰이는 곳 |
| :--- | :--- |
| 주제 `section.topic` | 목록 묶음, 주제 버튼, 그래프의 문서 색 |
| `.tag` | 주제어 필터, 그래프의 작은 점. **문서 두 개 이상이 같은 글자로 쓸 때만** 점이 됨 |
| `data-related` | 그래프의 굵은 선. 명세서가 본문에서 서로 안내하는 문서만 적음. 없으면 속성 생략 |
| `data-keywords` | 화면에 보이지 않는 검색어 |

- 주제어는 **기존 단어를 먼저 재사용**하세요: `높이맵`, `깊이 버퍼`, `프리즘 셸`, `자체 그림자`, `복셀`, `간접광`, `격자 시뮬레이션`, `바뀐 곳만 갱신`, `카메라를 따르는 격자`, `셰이더 배우기`, `행렬 계산`, `Godot`. 문서가 실제로 다루는 내용만 답니다.
- 맞는 주제가 없을 때만 새 `<section class="topic" data-topic="영문 id" style="--c: 색상">`을 기존 묶음과 같은 구조로 추가합니다.
- **실제로 만든 프로젝트**의 문서는 개념 주제에 섞지 않고 프로젝트마다 주제 하나로 묶습니다. 제목은 `프로젝트: <이름>`, 제목 위에는 `<span class="project-badge">실제 진행한 프로젝트</span>`를 넣고, 목록의 맨 앞에 둡니다. 예: `data-topic="godot"`. 만들지 않은 기능이나 재지 않은 값을 결과처럼 적지 마세요.

### 3.2 참고 링크 추가

문서가 아닌 외부 사이트는 `index.html`의 `<section class="topic" data-topic="links">` 안 `<ul>`에 추가합니다. 검색, 필터, 그래프에 자동으로 반영됩니다. **추가하기 전에 사이트를 직접 열어** 제목과 내용을 확인하세요.

```html
<li data-id="link-<영문 이름>" data-short="그래프에 쓸 짧은 이름" data-related="<이어지는 문서 name>"
    data-keywords="검색용 다른 표기">
    <article class="post-card">
        <a class="post-main-link" href="https://..." target="_blank" rel="noopener noreferrer">
            <div class="post-top">
                <span class="post-title">사이트 제목</span>
                <span class="post-file">도메인 ↗</span>
            </div>
            <p class="post-desc">무엇이 있는 사이트인지 한 줄 (한국어가 아니면 언어 표기)</p>
            <p class="post-when"><b>이럴 때</b> 이 링크가 필요한 상황</p>
        </a>
        <p class="jumps">
            <b>바로가기</b>
            <a href="https://..." target="_blank" rel="noopener noreferrer">자주 볼 하위 페이지</a>
        </p>
        <div class="card-footer">
            <div class="tags">
                <span class="tag">주제어</span>
            </div>
        </div>
    </article>
</li>
```

- `data-related`에는 사이트가 **실제로 같은 기법을 다루는** 문서만 적습니다. 그래프에 점선으로 이어집니다. 없으면 속성을 생략하세요. 이어진 곳이 없는 링크는 목록에만 나옵니다.
- 링크끼리 쓰는 주제어는 `셰이더 배우기`, `노이즈`와 엔진 이름(`Unity`, `Godot`)을 먼저 재사용합니다.
- `.jumps`는 큰 사이트에서 자주 볼 페이지가 있을 때만 넣습니다.
- 링크는 아래 4절의 문서 목록 표에 넣지 않습니다.

---

## 4. 현재 등록된 문서 및 에이전트 명세서 목록

`index.html`과 같은 주제로 묶었습니다. 구현할 기법을 고를 때는 **이럴 때** 열을 먼저 보세요.

### 프로젝트: Godot 복셀 렌더러

개념 설명이 아니라 **실제로 진행한 프로젝트**의 기록입니다. Godot 4.8로 만든 렌더러 하나를 부분별로 나눴고, 성능은 RTX 4070 Laptop에서 쟀습니다. 재지 않았거나 추정한 값은 각 명세서의 0절에 적혀 있습니다. 처음이라면 `godot_voxel_renderer`부터 보세요.

| 이럴 때 | 인터랙티브 문서 (사람용) | 에이전트 명세서 (AI 구현용) | 설명 |
| :--- | :--- | :--- | :--- |
| 작은 복셀 렌더러를 처음부터 설계하거나 어디가 느린지 찾을 때 | [`godot_voxel_renderer.html`](./godot_voxel_renderer.html) | [`agents/godot_voxel_renderer.md`](./agents/godot_voxel_renderer.md) | 전체 구조: 처리 순서, 단계별 4K·이동 중 측정값, 측정 방법, Godot 4.8에서 겪은 문제 (측정 막대 + 전체 명세서) |
| 작은 복셀로 수백 m를 보여 주면서 메모리를 아낄 때 | [`voxel_lod_clipmap.html`](./voxel_lod_clipmap.html) | [`agents/voxel_lod_clipmap.md`](./agents/voxel_lod_clipmap.md) | 겹친 상자 LOD: 나머지 자리 저장, 바뀐 층만 채우기, 몰아서 옮기기, 경계 섞기 (2D 단면 시뮬레이터 + 3D GPU 구현 명세서) |
| 복셀 데이터가 메모리를 너무 많이 쓰거나 레이가 느릴 때 | [`voxel_sparse_bricks.html`](./voxel_sparse_bricks.html) | [`agents/voxel_sparse_bricks.md`](./agents/voxel_sparse_bricks.md) | 표면 묶음 저장: 방향별 빈 거리, 자리 관리, 저장 방식별 메모리와 속도 비교 (2D 격자 시뮬레이터 + 3D GPU 구현 명세서) |
| 해상도를 올리면 복셀 레이 비용이 너무 커질 때 | [`voxel_face_raster.html`](./voxel_face_raster.html) | [`agents/voxel_face_raster.md`](./agents/voxel_face_raster.md) | 보이는 면 그리기: 비트로 면 찾기, 두 번에 나눈 가려짐 검사, 복셀 번호 화면, 방식별 측정 (2D 단면 시뮬레이터 + 3D GPU 구현 명세서) |
| 복셀 한 칸을 한 색으로 칠하면서 그림자와 간접광 비용을 줄일 때 | [`voxel_light_cache.html`](./voxel_light_cache.html) | [`agents/voxel_light_cache.md`](./agents/voxel_light_cache.md) | 복셀 빛 저장: 보이는 복셀만 넣는 해시 표, 캐시 줄에 맞춘 배치, 저장한 방향으로 GGX 번들거림 (2D 시뮬레이터 + 3D GPU 구현 명세서) |
| DDGI를 넓은 야외 지형에 넣었더니 프로브가 너무 많을 때 | [`voxel_probe_clipmap.html`](./voxel_probe_clipmap.html) | [`agents/voxel_probe_clipmap.md`](./agents/voxel_probe_clipmap.md) | 넓은 지형의 DDGI: 프로브 켜기·옮기기, 새 칸만 찾기, 갱신 차례, 같은 방향 레이 묶기 (2D 단면 시뮬레이터 + 3D GPU 구현 명세서) |
| 끝없는 지형을 저장하지 않고 만들거나 멀리서 지형이 깨질 때 | [`voxel_infinite_terrain.html`](./voxel_infinite_terrain.html) | [`agents/voxel_infinite_terrain.md`](./agents/voxel_infinite_terrain.md) | 끝없는 지형: 기후 섞기, 칸마다 나무 하나, 0.5mm 정수 좌표, GPU마다 같은 답, 원점 옮기기 (2D 단면 시뮬레이터 + 3D GPU 구현 명세서) |
| 물리 엔진의 메시 없이 복셀 지형을 걷게 할 때 | [`voxel_character_collision.html`](./voxel_character_collision.html) | [`agents/voxel_character_collision.md`](./agents/voxel_character_collision.md) | 복셀 충돌: 축마다 이동, 올라서기와 비탈 제한, 눈 높이 보정, GPU에서 비동기로 받은 상자 (2D 단면 시뮬레이터 + 3D 구현 명세서) |

### 프로젝트: 1cm 복셀 월드

위의 렌더러와 **따로 만든 다른 프로젝트**의 기록입니다. 수치를 서로 옮겨 쓰지 마세요. 재지 않았거나 추정한 값은 명세서의 0절에 적혀 있습니다.

| 이럴 때 | 인터랙티브 문서 (사람용) | 에이전트 명세서 (AI 구현용) | 설명 |
| :--- | :--- | :--- | :--- |
| 복셀 레이가 이동 중에 끊기거나, 줄였는데도 빨라지지 않는 이유를 찾을 때 | [`cm_voxel_world_performance.html`](./cm_voxel_world_performance.html) | [`agents/cm_voxel_world_performance.md`](./agents/cm_voxel_world_performance.md) | 1cm 복셀 게임의 성능 결정: 빈 곳 건너뛰기, 절반 그림자와 레인, 겹치지 않는 생성, 나무 부분 고르기, 동적 해상도, 되돌린 시도 (2D 모형 + 측정 비교 + 3D GPU 구현 명세서) |

### 표면 요철

| 이럴 때 | 인터랙티브 문서 (사람용) | 에이전트 명세서 (AI 구현용) | 설명 |
| :--- | :--- | :--- | :--- |
| 가까운 벽이나 소품에 매끈한 돌 요철이 필요할 때 | [`silhouette_pom.html`](./silhouette_pom.html) | [`agents/silhouette_pom.md`](./agents/silhouette_pom.md) | 로우폴리 Silhouette POM, 자체 그림자 & Pixel Depth Offset (`SV_Depth`) 파이프라인 및 글리치 분석 (2D 단면 시뮬레이터 + 3D GPU 구현 명세서) |
| 돌길이나 돌벽이 화면 전체에 깔려 있을 때 | [`screen_space_displacement.html`](./screen_space_displacement.html) | [`agents/screen_space_displacement.md`](./agents/screen_space_displacement.md) | 화면 공간 변위(SSDM)와 깊이 버퍼 재작성: 높이 오프셋·시선 레이·화면 이동 비교, 겹침과 그림자 (2D 단면 시뮬레이터 + 3D GPU 구현 명세서) |
| 레벨 지형과 건물에 복셀 느낌의 표면을 붙일 때 | [`voxel_displacement.html`](./voxel_displacement.html) | [`agents/voxel_displacement.md`](./agents/voxel_displacement.md) | 복셀 변위: 로우폴리 메시를 감싼 셸 안에서 정수 높이 복셀을 탐색, 모서리 이등분 평면과 법선 처리 (2D 단면 시뮬레이터 + 3D GPU 구현 명세서) |

### 간접광

| 이럴 때 | 인터랙티브 문서 (사람용) | 에이전트 명세서 (AI 구현용) | 설명 |
| :--- | :--- | :--- | :--- |
| 일반 메시 장면에서 광선 추적을 쓸 수 있을 때 | [`2d_ddgi.html`](./2d_ddgi.html) | [`agents/2d_ddgi.md`](./agents/2d_ddgi.md) | 3D DDGI 실시간 전역 조명 파이프라인 (2D 인터랙티브 시뮬레이터 + 3D 엔진 구현 명세서) |
| 큰 블록으로 된 월드에서 광선 추적 없이 간접광을 넣을 때 | [`cellular_automata_gi.html`](./cellular_automata_gi.html) | [`agents/cellular_automata_gi.md`](./agents/cellular_automata_gi.md) | 정수 셀룰러 오토마타 전역 조명: 방향별 전파·섞기·튕기기, 나머지 보존, 변화 없는 구역 건너뛰기 (2D 격자 시뮬레이터 + 3D GPU 구현 명세서) |

### 복셀 월드

| 이럴 때 | 인터랙티브 문서 (사람용) | 에이전트 명세서 (AI 구현용) | 설명 |
| :--- | :--- | :--- | :--- |
| 블록 월드의 면 수를 줄이고 청크를 빨리 다시 만들 때 | [`voxel_meshing_optimizations.html`](./voxel_meshing_optimizations.html) | [`agents/voxel_meshing_optimizations.md`](./agents/voxel_meshing_optimizations.md) | 복셀 청크 메싱: 비트 단위 면 컬링, Binary Greedy 병합(재질·AO 조건), 8바이트 사각형 패킹, Global Lattice (2D 격자 시뮬레이터 + 3D 엔진 구현 명세서) |

### 물

| 이럴 때 | 인터랙티브 문서 (사람용) | 에이전트 명세서 (AI 구현용) | 설명 |
| :--- | :--- | :--- | :--- |
| 넓은 야외에 강과 계곡을 넣을 때 | [`river_valley_water.html`](./river_valley_water.html) | [`agents/river_valley_water.md`](./agents/river_valley_water.md) | 오픈월드 강·계곡 수면 셰이더, 2-Phase 플로우 맵, 하이브리드 LOD 및 수직 물보라 확장 천수 입자(SWE) 파이프라인 (2D 평면/단면 시뮬레이터 + 3D GPU 구현 명세서) |

### 기초 원리

| 이럴 때 | 인터랙티브 문서 (사람용) | 에이전트 명세서 (AI 구현용) | 설명 |
| :--- | :--- | :--- | :--- |
| 셰이더나 메시가 왜 느린지 이해하고 줄일 때 | [`gpu_pipeline.html`](./gpu_pipeline.html) | [`agents/gpu_pipeline.md`](./agents/gpu_pipeline.md) | GPU 파이프라인: 워프와 분기, 메모리 대기, 2×2 픽셀 묶음, ROP 순서와 병목 찾기 (단계별 시뮬레이터 + 렌더러 구현·최적화 명세서) |
| 물체나 카메라의 회전을 저장하고, 합치고, 부드럽게 이을 때 | [`quaternion_rotation.html`](./quaternion_rotation.html) | [`agents/quaternion_rotation.md`](./agents/quaternion_rotation.md) | 쿼터니언 회전: 규약, 합성·적용·보간, 오일러·행렬 변환, 압축과 오차 보정 (3D 시뮬레이터 + C++/HLSL용 구현 명세서) |
| 라이브러리 없이 신경망이 배우는 원리를 확인할 때 | [`neural_network.html`](./neural_network.html) | [`agents/neural_network.md`](./agents/neural_network.md) | 신경망과 역전파: NumPy 학습 코드와 기울기 검사, 가중치 내보내기, 컴퓨트 셰이더 추론 (학습 시뮬레이터 + 구현 명세서) |
