# AGENTS.md — hyeondoo.github.io 아카이브 공용 규칙

이 저장소는 복잡한 3D 그래픽스·엔진 알고리즘을 **사람이 직관적으로 이해할 수 있도록 시각화한 독립 실행형 HTML 문서**와, **AI 에이전트가 실제 프로젝트에 구현할 때 참고하는 기술 명세서**를 함께 관리하는 아카이브(`https://hyeondoo.github.io/`)입니다.

이 저장소에 새 문서를 작성하거나 기존 문서를 개선하는 모든 에이전트는 아래 지침을 반드시 준수하세요.

---

## 1. 저장소 구조 및 문서의 이중 역할

- `index.html`: 메인 문서 목차 페이지
- `<name>.html`: **사람용 인터랙티브 학습/시각화 문서** (단일 HTML 파일)
- `agents/<name>.md`: **AI 에이전트용 실전 구현 기술 명세서** (Raw Markdown)
- `.nojekyll`: GitHub Pages가 `.md` 파일을 임의 변환하지 않고 원본 그대로 서빙하도록 유지하는 필수 파일 (삭제 금지)

> **역할 분리 원칙**:
> - `<name>.html`이 이해를 돕기 위해 2D 단면이나 소규모 격자로 단순화되어 있더라도, `agents/<name>.md`는 단순화된 HTML 코드의 유지보수 문서가 아니라 **실제 목표 환경(예: 3D GPU/복셀 렌더러)에 구현하기 위한 실전 명세서(데이터 구조, 패스 순서, 핵심 수식, 2D↔3D 대응표, 주의사항)**로 작성합니다.

---

## 2. 사람용 인터랙티브 HTML (`<name>.html`) 작성 지침

사람이 복잡한 개념을 가장 빠르게 이해할 수 있도록 아래 5가지 원칙에 맞춰 설계하세요.

### 2.1 단계별 점진적 구성 (Step-by-Step Progression)
- 완성된 알고리즘 전체를 한 화면에 한꺼번에 쏟아붓지 마세요.
- **문제점이 드러나는 기준 단계(Baseline/Naive) → 핵심 해결 단계들(Stage 1, 2, 3...) → 비교** 순서로 탭이나 `+1 단계` 스텝 실행을 제공해, 이전 단계의 어떤 문제가 다음 단계에서 어떻게 해결되는지 눈으로 비교할 수 있게 만듭니다.

### 2.2 현재 단계의 그림을 이해하는 데 필요한 설명만 작성 (Visual-First Minimal Text)
- **그 단계에 나오는 개념과 화면의 그림을 이해하기 위한 설명만** 남기고, 배경 역사·발표 출처·추상적인 수식어·다음 단계의 개념을 미리 섞지 마세요.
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

1. 루트에 `<name>.html`을 작성하고, 필요 시 `agents/<name>.md`를 함께 작성합니다.
2. 아래 **섹션 4의 문서 목록 표**에 새 항목을 추가합니다.
3. `index.html`의 `<ul class="post-list">` 안에 아래 템플릿 형식 그대로 카드를 추가합니다 (기존 CSS 스타일을 임의로 변경하지 마세요. 에이전트 명세서가 없는 문서라면 `.doc-links` 블록만 생략합니다).

```html
<li>
    <article class="post-card">
        <a class="post-main-link" href="./<name>.html">
            <div class="post-top">
                <span class="post-title">문서 제목</span>
                <span class="post-file"><name>.html</span>
            </div>
            <p class="post-desc">
                문서가 시각화하는 핵심 개념에 대한 한 줄 요약
            </p>
        </a>
        <div class="card-footer">
            <div class="tags">
                <span class="tag">태그1</span>
                <span class="tag">태그2</span>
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

---

## 4. 현재 등록된 문서 및 에이전트 명세서 목록

| 인터랙티브 문서 (사람용) | 에이전트 명세서 (AI 구현용) | 설명 |
| :--- | :--- | :--- |
| [`2d_ddgi.html`](./2d_ddgi.html) | [`agents/2d_ddgi.md`](./agents/2d_ddgi.md) | 3D DDGI 실시간 전역 조명 파이프라인 (2D 인터랙티브 시뮬레이터 + 3D 엔진 구현 명세서) |
| [`screen_space_displacement.html`](./screen_space_displacement.html) | [`agents/screen_space_displacement.md`](./agents/screen_space_displacement.md) | 화면 공간 변위(SSDM)와 깊이 버퍼 재작성: 높이 오프셋·시선 레이·화면 이동 비교, 겹침과 그림자 (2D 단면 시뮬레이터 + 3D GPU 구현 명세서) |
| [`silhouette_pom.html`](./silhouette_pom.html) | [`agents/silhouette_pom.md`](./agents/silhouette_pom.md) | 로우폴리 Silhouette POM, 자체 그림자 & Pixel Depth Offset (`SV_Depth`) 파이프라인 및 글리치 분석 (2D 단면 시뮬레이터 + 3D GPU 구현 명세서) |
| [`river_valley_water.html`](./river_valley_water.html) | [`agents/river_valley_water.md`](./agents/river_valley_water.md) | 오픈월드 강·계곡 수면 셰이더, 2-Phase 플로우 맵, 하이브리드 LOD 및 수직 물보라 확장 천수 입자(SWE) 파이프라인 (2D 평면/단면 시뮬레이터 + 3D GPU 구현 명세서) |
| [`voxel_displacement.html`](./voxel_displacement.html) | [`agents/voxel_displacement.md`](./agents/voxel_displacement.md) | 복셀 변위: 로우폴리 메시를 감싼 셸 안에서 정수 높이 복셀을 탐색, 모서리 이등분 평면과 법선 처리 (2D 단면 시뮬레이터 + 3D GPU 구현 명세서) |
| [`cellular_automata_gi.html`](./cellular_automata_gi.html) | [`agents/cellular_automata_gi.md`](./agents/cellular_automata_gi.md) | 정수 셀룰러 오토마타 전역 조명: 방향별 전파·섞기·튕기기, 나머지 보존, 변화 없는 구역 건너뛰기 (2D 격자 시뮬레이터 + 3D GPU 구현 명세서) |
| [`voxel_meshing_optimizations.html`](./voxel_meshing_optimizations.html) | [`agents/voxel_meshing_optimizations.md`](./agents/voxel_meshing_optimizations.md) | 복셀 청크 메싱: 비트 단위 면 컬링, Binary Greedy 병합(재질·AO 조건), 8바이트 사각형 패킹, Global Lattice (2D 격자 시뮬레이터 + 3D 엔진 구현 명세서) |
