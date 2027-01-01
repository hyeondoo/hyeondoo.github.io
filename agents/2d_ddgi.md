# AGENTS.md — 2D DDGI 렌더링 파이프라인 시뮬레이터

이 문서는 AI 코딩 에이전트가 `2d_ddgi.html` 프로젝트를 빠르게 이해하고, 핵심 그래픽스 알고리즘이나 단일 파일 제약을 깨뜨리지 않으면서 코드를 수정·확장할 수 있도록 작성된 명세서입니다.

---

## 1. 프로젝트 개요 및 핵심 제약 사항

- **목적**: 복셀 기반 실시간 전역 조명 기법인 **DDGI (Dynamic Diffuse Global Illumination)**의 4단계 파이프라인(프로브 배치 → 활성 선별 → 레이 캐스팅 & 무한 바운스 → 깊이 맵 기반 셰이딩)을 2D 인터랙티브 시뮬레이터로 시각화.
- **기술 스택**: 순수 HTML5, Vanilla JavaScript (ES6+), HTML5 Canvas 2D API, Tailwind CSS (CDN).
- **필수 제약 사항 (Strict Constraints)**:
  1. **단일 파일 유지 (Single-File Mandate)**: 모든 HTML, CSS, JS는 `2d_ddgi.html` 하나에 포함되어야 합니다. 별도 번들러나 빌드 과정을 도입하지 마세요.
  2. **외부 라이브러리 추가 금지**: Tailwind CDN과 Google Fonts 외의 외부 JS 라이브러리를 추가하지 마세요.
  3. **그리드 배수 불변식**: `VOXEL_W`와 `VOXEL_H`는 반드시 `CELL_SIZE`로 나누어떨어져야 합니다 (`PROBE_W = VOXEL_W / CELL_SIZE`).

---

## 2. 핵심 상수 및 데이터 구조

| 상수/변수 | 기본값 | 설명 |
| :--- | :--- | :--- |
| `VOXEL_W`, `VOXEL_H` | `48`, `32` | 2D 복셀 월드 해상도 |
| `CELL_SIZE` | `4` | 프로브 1개가 담당하는 복셀 셀 크기 (`4x4`) |
| `PROBE_W`, `PROBE_H` | `12`, `8` | 프로브 격자 해상도 (총 96개 셀) |
| `NUM_BINS` | `24` | 3D Octahedral 텍스처를 대체하는 2D 원형 아틀라스 각도 분할 수 |
| `state.voxels` | `Uint8Array(1536)` | 각 복셀의 재질 ID (`MAT_EMPTY=0`, `MAT_WHITE=1`, `MAT_RED=2`, `MAT_BLUE=3`, `MAT_EMISSIVE=4`) |
| `state.probes` | `Array<Probe>` | 길이 `PROBE_W * PROBE_H`의 프로브 객체 배열 |
| `lightCanvas` | `96x64` 오프스크린 캔버스 | 빈 공간의 직사광+간접광 라이트맵을 부드럽게 보간하기 위한 저해상도 버퍼 |

### `Probe` 객체 스키마
```js
{
  gx, gy,                 // 프로브 그리드 인덱스
  baseX, baseY,           // 셀 정중앙 좌표 (복셀 단위)
  x, y,                   // 오프셋 적용 후 실제 좌표
  exists: boolean,        // 셀이 벽으로 완전히 꽉 차면 false
  insideWall: boolean,    // 현재 좌표가 벽 내부인지 여부
  active: boolean,        // 인접 8셀 포함 표면 존재 여부 (Culling)
  irradiance: Float32Array(NUM_BINS * 3), // 방향별 RGB 입사광
  depthMean: Float32Array(NUM_BINS),      // 방향별 벽까지 평균 거리
  depthSqMean: Float32Array(NUM_BINS),    // Chebyshev 분산 계산용 거리 제곱 평균
  debugRays: Array        // 선택된 프로브의 시각화용 레이 기록
}
```

---

## 3. 파이프라인 모듈 및 함수 맵

코드 수정 시 아래 함수 경계를 기준으로 작업하세요.

### 1단계 & 2단계: 프로브 배치 및 컬링
- `checkRegion(x0, y0, size)`: 영역 내 복셀 상태 반환 (`0`: 완전 빈 공간, `1`: 완전 벽, `2`: 혼합).
- `updateProbePlacementAndCulling()`:
  - **Offset (`state.enableOffset`)**: 혼합 셀일 때 `2x2` → `1x1` 순으로 셀 중앙과 가장 가까운 빈 공간을 찾아 `p.x, p.y` 이동 (2D 쿼드트리 탐색).
  - **Culling (`state.enableCulling`)**: 자신 및 인접 8개 셀에 벽이 하나라도 있는 프로브만 `p.active = true` 설정.

### 레이 캐스팅 & 직사광
- `castRay(ox, oy, dx, dy, maxDist)`: 2D DDA 알고리즘으로 복셀 그리드 충돌 판정. `{ hit, dist, x, y, nx, ny, mat }` 반환.
- `sampleSunVisibility(x, y)`: `getSunDir()` 방향으로 레이를 쏴 그림자 여부(`0.0` 또는 `1.0`) 반환.

### 3단계: 프로브 업데이트 & 무한 바운스
- `stepDDGI(isManualStep)`:
  - 골든 앵글(`2.399963`) 회전 오프셋으로 매 프레임 `state.raysPerProbe`개 레이 발사.
  - 충돌 시 `발광(emissive) + (직사광 + sampleDDGI(이전 프레임 간접광) * 0.92) * albedo` 계산으로 **무한 바운스** 구현.
  - `irradiance`는 코사인 가중치(`cosW`), `depth`는 뾰족한 가중치(`Math.pow(cosW, 12)`)로 각도 빈에 누적 후 Temporal Hysteresis(`irrAlpha`, `depthAlpha`)로 블렌딩.

### 4단계: 셰이딩 & 빛샘 방지
- `sampleDDGI(px, py, nx, ny, hasNormal, recordBreakdown)`:
  - 주변 4개 프로브에 대해 `weight = bilinearW * normalW * depthW` 계산.
  - **빛샘 방지 (`state.enableDepthTest`)**: 실제 거리 `dist > depthData.mean + 0.15`일 때 Chebyshev 부등식 기반 분산 감쇠(`Math.pow(chebyshev, 3)`) 적용.
  - `recordBreakdown === true`일 때 우측 인스펙터 테이블용 데이터를 `state.lastSampleBreakdown`에 기록.

### 렌더링 및 UI
- `renderMainCanvas()`: 오프스크린 `lightCanvas` 갱신 → 복셀 표면 셰이딩 → 격자/레이/프로브/테스트 포인트 오버레이 순으로 렌더링.
- `renderProbeInspector(probe)`: 선택된 프로브의 Irradiance 링 및 Depth 레이더 차트 렌더링.
- `renderShadingTable(giResult)`: 4개 프로브 가중치 및 최종 RGB 스와치 갱신.

---

## 4. 자주 하는 수정 작업 가이드 (Recipes)

1. **새 복셀 재질 추가**:
   - `MAT_*` 상수 추가 → `MATERIALS` 객체에 `name`, `albedo`, `emissive`, `css` 정의 → 좌측 툴바 HTML에 `data-tool` 버튼 추가 → `applyDrawTool()`의 `matMap`에 매핑.
2. **새 프리셋 씬 추가**:
   - `loadPreset(name)`에 `else if (name === '...')` 분기 추가 (`fillRectVoxel` 활용) → 좌측 프리셋 섹션에 버튼 추가.
   - 프리셋 변경 후 반드시 `updateProbePlacementAndCulling()`, `resetLighting()`, 워밍업 루프(`stepDDGI`)를 호출해야 합니다.
3. **빛샘 방지 민감도 조정**:
   - `sampleDDGI()` 내부의 `dist > depthData.mean + 0.15` 바이어스 값과 `Math.pow(chebyshev, 3)` 지수를 조정하세요.
4. **성능 최적화 시 주의점**:
   - 현재 메인 루프(`loop()`)는 매 프레임 `lightCanvas` (`96x64` = 6,144 픽셀) 전체에 대해 `sampleSunVisibility`와 `sampleDDGI`를 수행합니다. 해상도를 높일 경우 프레임 드랍이 발생할 수 있으므로 `VOXEL_W * 2` 배율을 유지하는 것을 권장합니다.

---

## 5. 테스트 및 검증 체크리스트

코드 수정 후 브라우저에서 아래 항목을 반드시 확인하세요.
- [ ] **빛샘 방지 검증**: 기본 프리셋(`빛샘 테스트 방`)에서 `깊이 맵 빛샘 방지` 토글 OFF 시 오른쪽 어두운 방에 빛이 새고, ON 시 차단되는지 확인.
- [ ] **오프셋 검증**: `프로브 오프셋` 토글 OFF 시 벽 내부 프로브가 빨간색 경고로 표시되는지 확인.
- [ ] **무한 바운스 검증**: `일시정지` → `빛 초기화` → `+1 바운스` 클릭 시 빛이 단계적으로 퍼지는지 확인.
- [ ] **반응형/터치 검증**: 캔버스 클릭(프로브 선택) 및 드래그(벽 그리기 / 테스트 포인트 이동)가 정상 작동하는지 확인.
