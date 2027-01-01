# AGENTS.md — hyeondoo.github.io

이 저장소는 독립 실행형 HTML 문서와 인터랙티브 시뮬레이터를 GitHub Pages(`https://hyeondoo.github.io/`)에 배포하는 개인 아카이브입니다.

## 저장소 구조

- `index.html`: 메인 문서 목차 페이지
- `<name>.html`: 개별 독립 HTML 문서 (단일 파일 유지 원칙)
- `agents/<name>.md`: 각 HTML 문서에 대응하는 AI 에이전트용 상세 기술 명세서
- `.nojekyll`: GitHub Pages에서 `.md` 파일을 변환하지 않고 원본 마크다운 그대로 서빙하기 위한 설정 파일

## 문서별 에이전트 명세서 목록

| HTML 문서 | 에이전트 명세서 | 설명 |
| :--- | :--- | :--- |
| [`2d_ddgi.html`](./2d_ddgi.html) | [`agents/2d_ddgi.md`](./agents/2d_ddgi.md) | 2D DDGI 렌더링 파이프라인 시뮬레이터 |

## 작업 규칙

1. 특정 HTML 문서를 수정하기 전에 `agents/` 아래 대응하는 `.md` 명세서를 먼저 읽고 제약 사항을 준수하세요.
2. 새 HTML 문서를 추가할 때는:
   - 루트에 `<name>.html`을 추가합니다.
   - 필요 시 `agents/<name>.md`를 추가하고 이 파일의 표에 등록합니다.
   - `index.html`의 `.post-list`에 새 카드 항목을 추가합니다.
3. 빌드 도구(Webpack, Vite 등)나 불필요한 전역 의존성을 도입하지 마세요.
