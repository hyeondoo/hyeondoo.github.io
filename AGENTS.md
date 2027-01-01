# AGENTS.md — hyeondoo.github.io

이 저장소는 3D 그래픽스 및 엔진 알고리즘을 사람이 직관적으로 이해할 수 있도록 시각화한 독립 실행형 HTML 문서와, 실제 구현을 위한 AI 에이전트용 기술 명세서를 함께 관리하는 개인 아카이브(`https://hyeondoo.github.io/`)입니다.

## 저장소 구조

- `index.html`: 메인 문서 목차 페이지
- `<name>.html`: 사람용 인터랙티브 시각화 / 학습용 단일 HTML 문서
- `agents/<name>.md`: 해당 주제를 실제 프로젝트(3D 엔진 등)에 구현할 때 AI 에이전트가 참고하는 기술 명세서
- `.nojekyll`: GitHub Pages에서 `.md` 파일을 변환하지 않고 원본 마크다운 그대로 서빙하기 위한 설정 파일

## 문서별 에이전트 명세서 목록

| 인터랙티브 문서 (사람용) | 에이전트 명세서 (AI 구현용) | 설명 |
| :--- | :--- | :--- |
| [`2d_ddgi.html`](./2d_ddgi.html) | [`agents/2d_ddgi.md`](./agents/2d_ddgi.md) | 3D DDGI 실시간 전역 조명 파이프라인 (2D 인터랙티브 시뮬레이터 + 3D 엔진 구현 명세서) |

## 작업 규칙

1. `agents/<name>.md`는 해당 알고리즘의 **실제 구현(예: 3D 엔진 기준) 명세서**로 작성하며, 시각화 HTML이 2D 등으로 단순화된 경우 2D↔3D 대응표를 명시합니다.
2. 새 문서를 추가할 때는:
   - 루트에 `<name>.html`을 추가합니다.
   - 대응하는 AI 에이전트 명세서 `agents/<name>.md`를 추가하고 위 표에 등록합니다.
   - `index.html`의 `.post-list`에 새 카드 항목을 추가합니다.
3. 빌드 도구(Webpack, Vite 등)나 불필요한 전역 의존성을 도입하지 마세요.
