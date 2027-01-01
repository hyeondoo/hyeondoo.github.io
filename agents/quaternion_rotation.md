# AGENTS.md — 쿼터니언 회전 구현 명세서

이 문서는 AI 코딩 에이전트가 **게임 엔진이나 렌더러(C++, HLSL/GLSL)**에 회전 저장, 합성, 적용, 보간을 구현할 때 참고하는 명세서입니다. 핵심은 **규약을 먼저 고정하고, 사람이 다루는 오일러 각과 내부 계산용 쿼터니언을 분리하는 것**입니다.

> **시뮬레이터와의 관계**: [`quaternion_rotation.html`](../quaternion_rotation.html)은 같은 계산을 비행기 하나로 보여 주는 학습용 그림입니다. 구현은 이 문서를 기준으로 하세요.

---

## 0. 근거와 불확실한 부분

| 내용 | 출처 | 상태 |
| :--- | :--- | :--- |
| 오일러 행렬, 짐벌락, 곱셈 공식, 반각, 샌드위치 곱, 켤레와 역원 | [쿼터니언(Quaternion) 회전](https://typingdiary.tistory.com/72) | 아래 시험으로 확인 |
| "ij = ±k의 선택이 오른손·왼손 좌표계의 차이" | 같은 글 | **그대로 옮기지 말 것.** 곱셈 규약과 좌표계는 따로 정함 (1장) |
| "쿼터니언은 짐벌락이 없음" | 같은 글 | 저장·합성에만 해당. 오일러 각으로 **다시 바꾸는 순간** 같은 문제가 생김 (6장) |
| 부호 맞추기, 빠른 회전식, 행렬 변환, 압축, 적분 | 이 문서 | 시험으로 확인한 추가 설계 |

검증 범위: 2~7장의 Python 참조 구현을 무작위 입력으로 시험했고, HLSL은 `d3dcompiler_47`(SM 5.0)로 컴파일만 했습니다. GPU 실행과 엔진 통합은 확인하지 않았습니다.

---

## 1. 먼저 고정할 규약

아래 다섯 가지를 코드 주석과 시험에 적어 두세요. 회전 버그의 대부분은 규약이 섞여 생깁니다.

| 항목 | 이 문서의 선택 | 다른 선택의 예 |
| :--- | :--- | :--- |
| 곱셈 | Hamilton (`ij = k`) | JPL (`ij = −k`) |
| 합성 순서 | `qB * qA` = **A 먼저**, B 나중 | 반대로 정의한 라이브러리 |
| 적용 | `v' = q v q⁻¹` (물체를 회전) | `q⁻¹ v q` (좌표축을 회전) |
| 메모리 순서 | `x, y, z, w` | `w, x, y, z` (이 시뮬레이터와 원문의 표기) |
| 벡터·행렬 | 열벡터, `M * v` | 행벡터, `v * M` |

- **좌표계의 손 방향은 곱셈 공식을 바꾸지 않습니다.** 같은 식을 왼손 좌표계에서 쓰면 양의 각이 도는 방향이 반대로 보일 뿐입니다. Unity는 왼손 좌표계지만 Hamilton 곱을 씁니다.
- 좌표계가 다른 데이터를 가져올 때는 축 하나를 뒤집습니다. Z축을 뒤집으면 `(x, y, z, w) → (−x, −y, z, w)`입니다.
- 오일러 각은 **각도 셋과 적용 순서**가 함께 있어야 뜻이 정해집니다. 숫자 세 개만 저장하지 마세요. Unity의 `Quaternion.Euler`는 Z, X, Y 순서로 적용합니다.

---

## 2. 시뮬레이터 ↔ 구현 대응표

| 단계 | 시뮬레이터 | 구현 |
| :--- | :--- | :--- |
| 1. 오일러 각 | 두 적용 순서를 겹쳐 그림 | 편집 화면과 파일 입출력에서만 사용 |
| 2. 짐벌락 | 세 회전축을 고리로 표시 | 오일러로 되돌릴 때 `|sin β| ≈ 1` 처리 (6장) |
| 3. 복소수 | 평면 회전 | 2D 게임의 회전은 복소수 `(cos, sin)`만으로 충분 |
| 4. 축과 반각 | 막대로 `w, x, y, z` 표시 | `from_axis_angle` |
| 5. 샌드위치 곱 | 중간 `w`까지 표시 | 최적화한 `rotate` (3장). 중간 `w`는 계산하지 않음 |
| 6. 합성 | 두 순서 비교 | `mul(parent, local)` |
| 7. 보간 | 오일러 보간과 Slerp 비교 | `nlerp` 기본, 등속이 필요하면 `slerp` (4장) |
| 8. 오차 보정 | 반올림하며 누적 | 적분·합성 후 `normalize` (5장) |

---

## 3. 기본 연산

```python
import numpy as np

# 쿼터니언은 np.array([x, y, z, w])
def normalize(q):
    n = np.linalg.norm(q)
    return q / n if n > 1e-12 else np.array([0.0, 0.0, 0.0, 1.0])

def mul(a, b):                      # b 먼저, a 나중
    av, aw, bv, bw = a[:3], a[3], b[:3], b[3]
    return np.append(aw * bv + bw * av + np.cross(av, bv), aw * bw - av @ bv)

def conjugate(q):                   # 단위 쿼터니언이면 역회전
    return np.array([-q[0], -q[1], -q[2], q[3]])

def from_axis_angle(axis, rad):
    axis = np.asarray(axis, float) / np.linalg.norm(axis)
    return np.append(axis * np.sin(rad / 2), np.cos(rad / 2))

def rotate(q, v):                   # q v q^-1 을 전개해 정리한 식
    t = 2.0 * np.cross(q[:3], v)
    return v + q[3] * t + np.cross(q[:3], t)

def to_matrix(q):                   # 열벡터용 3x3
    x, y, z, w = q
    return np.array([
        [1 - 2*(y*y + z*z), 2*(x*y - w*z),     2*(x*z + w*y)],
        [2*(x*y + w*z),     1 - 2*(x*x + z*z), 2*(y*z - w*x)],
        [2*(x*z - w*y),     2*(y*z + w*x),     1 - 2*(x*x + y*y)]])
```

- `rotate`는 외적 두 번으로 끝납니다. 쿼터니언 곱 두 번을 그대로 구현하지 마세요.
- **점이 많으면 행렬로 바꾸세요.** 메시의 정점에는 `to_matrix` 결과를 한 번 만들어 쓰는 편이 계산이 적고, 이동·크기와도 합쳐집니다.
- `rotate`와 `to_matrix`는 `|q| = 1`을 전제로 합니다. 길이가 어긋나면 크기 변화나 찌그러짐이 섞입니다.
- 크기가 축마다 다른 부모 아래의 자식 회전은 쿼터니언만으로 표현할 수 없습니다(전단 발생). 행렬로 계산하세요.

### 3.1 셰이더

```hlsl
float4 QuatMul(float4 a, float4 b)          // b 먼저, a 나중. xyzw 순서
{
    return float4(a.w * b.xyz + b.w * a.xyz + cross(a.xyz, b.xyz),
                  a.w * b.w - dot(a.xyz, b.xyz));
}

float3 QuatRotate(float4 q, float3 v)
{
    float3 t = 2.0 * cross(q.xyz, v);
    return v + q.w * t + cross(q.xyz, t);
}

float3 QuatRotateInverse(float4 q, float3 v) { return QuatRotate(float4(-q.xyz, q.w), v); }

struct Instance { float3 pos; float scale; float4 rot; };
StructuredBuffer<Instance> Instances : register(t0);
cbuffer View : register(b0) { float4x4 ViewProj; };

struct VSIn  { float3 pos : POSITION; float3 nrm : NORMAL; uint id : SV_InstanceID; };
struct VSOut { float4 pos : SV_Position; float3 nrm : NORMAL; };

VSOut VS_Main(VSIn i)
{
    Instance o = Instances[i.id];
    VSOut r;
    r.pos = mul(ViewProj, float4(QuatRotate(o.rot, i.pos * o.scale) + o.pos, 1.0));
    r.nrm = QuatRotate(o.rot, i.nrm);       // 균일 크기일 때만 그대로 사용 가능
    return r;
}
```

---

## 4. 보간

```python
def nlerp(a, b, t):
    if a @ b < 0: b = -b                    # 짧은 쪽
    return normalize(a * (1 - t) + b * t)

def slerp(a, b, t):
    d = a @ b
    if d < 0: b, d = -b, -d
    if d > 0.9995: return normalize(a * (1 - t) + b * t)   # sin이 0에 가까움
    o = np.arccos(d)
    return (a * np.sin((1 - t) * o) + b * np.sin(t * o)) / np.sin(o)
```

| | `nlerp` | `slerp` |
| :--- | :--- | :--- |
| 지나는 길 | 같음 | 같음 |
| 속도 | 가운데가 조금 빠름 | 일정 |
| 여러 개 섞기 | 가중합으로 자연스럽게 확장 | 섞는 순서에 따라 결과가 달라짐 |
| 쓸 곳 | 애니메이션 블렌딩, 촘촘한 키프레임 | 카메라 연출, 간격이 큰 키프레임 |

- **부호 맞추기를 빼먹지 마세요.** `q`와 `−q`는 같은 회전이지만 보간 경로는 다릅니다. 시뮬레이터의 270° 예제에서 맞추지 않으면 270°, 맞추면 90°를 돕니다.
- 애니메이션 클립은 압축하기 전에 이웃 키의 내적이 음수면 부호를 뒤집어 저장하세요. 재생할 때 검사를 줄일 수 있습니다.
- 180° 반대 방향(`|a·b| ≈ 0`)은 짧은 길이 하나로 정해지지 않습니다. 중간 키를 넣으세요.
- 프레임률과 무관한 추적에는 `t = 1 − exp(−k · dt)`를 사용합니다. `slerp(현재, 목표, 0.1)`은 프레임률에 따라 속도가 달라집니다.

---

## 5. 각속도 적분과 정규화

```python
def integrate(q, omega, dt):                # omega: 월드 공간 각속도 (rad/s)
    w = np.linalg.norm(omega)
    if w * dt < 1e-8: return normalize(q)
    return normalize(mul(from_axis_angle(omega, w * dt), q))
```

- 월드 공간 각속도는 **왼쪽**에, 로컬 공간 각속도는 **오른쪽**에 곱합니다: `mul(q, dq)`.
- 정규화는 합성할 때마다 할 필요가 없습니다. 적분처럼 **결과를 다시 입력으로 쓰는 곳**에서 프레임마다 한 번 하세요.
- 길이가 0에 가까운 값은 정규화하지 말고 항등 회전으로 바꾸고, 개발 빌드에서는 경고를 남깁니다.

---

## 6. 다른 표현과 변환

### 6.1 행렬 → 쿼터니언

대각합만 쓰는 식은 180° 부근에서 0으로 나눕니다. 가장 큰 성분을 골라 계산하세요.

```python
def from_matrix(m):
    t = m[0, 0] + m[1, 1] + m[2, 2]
    if t > 0:
        s = 2 * np.sqrt(1 + t)
        q = [(m[2,1] - m[1,2]) / s, (m[0,2] - m[2,0]) / s, (m[1,0] - m[0,1]) / s, s / 4]
    elif m[0, 0] > m[1, 1] and m[0, 0] > m[2, 2]:
        s = 2 * np.sqrt(1 + m[0,0] - m[1,1] - m[2,2])
        q = [s / 4, (m[0,1] + m[1,0]) / s, (m[0,2] + m[2,0]) / s, (m[2,1] - m[1,2]) / s]
    elif m[1, 1] > m[2, 2]:
        s = 2 * np.sqrt(1 + m[1,1] - m[0,0] - m[2,2])
        q = [(m[0,1] + m[1,0]) / s, s / 4, (m[1,2] + m[2,1]) / s, (m[0,2] - m[2,0]) / s]
    else:
        s = 2 * np.sqrt(1 + m[2,2] - m[0,0] - m[1,1])
        q = [(m[0,2] + m[2,0]) / s, (m[1,2] + m[2,1]) / s, s / 4, (m[1,0] - m[0,1]) / s]
    return normalize(np.array(q))
```

크기가 섞인 행렬은 먼저 각 열을 길이로 나눕니다. 행렬식이 음수(거울 반전)면 회전이 아니므로 변환하지 마세요.

### 6.2 오일러 각 (X → Y → Z 순서 적용)

```python
def from_euler_xyz(x, y, z):                # R = Rz Ry Rx
    return mul(from_axis_angle([0,0,1], z), mul(from_axis_angle([0,1,0], y), from_axis_angle([1,0,0], x)))

def to_euler_xyz(q):
    m = to_matrix(q)
    sy = -m[2, 0]
    if abs(sy) > 0.999999:                  # 짐벌락: x와 z를 나눌 수 없어 z = 0으로 정함
        return np.arctan2(-m[1, 2], m[1, 1]), np.copysign(np.pi / 2, sy), 0.0
    return np.arctan2(m[2, 1], m[2, 2]), np.arcsin(sy), np.arctan2(m[1, 0], m[0, 0])
```

- 편집 화면에서는 **사용자가 입력한 오일러 각을 따로 보관**하세요. 쿼터니언에서 매번 되돌리면 90° 부근에서 숫자가 갑자기 바뀝니다.
- 1인칭 카메라는 좌우 각과 위아래 각을 따로 저장하고, 위아래를 ±89° 안으로 제한한 뒤 `mul(좌우, 위아래)`로 만듭니다. 쿼터니언을 계속 누적하면 화면이 옆으로 기웁니다.

### 6.3 압축 (가장 큰 성분 생략)

네 성분 중 절댓값이 가장 큰 것을 버리고 나머지 셋을 저장합니다. 나머지는 `±1/√2`를 넘지 않습니다.

```python
def pack32(q):                              # 2비트 번호 + 10비트 x 3
    i = int(np.argmax(np.abs(q)))
    r = np.delete(q * np.sign(q[i]), i)     # 버릴 성분을 양수로 맞춤
    v = np.round((r * np.sqrt(2) * 0.5 + 0.5) * 1023).astype(int).clip(0, 1023)
    return i << 30 | int(v[0]) << 20 | int(v[1]) << 10 | int(v[2])

def unpack32(p):
    r = (np.array([p >> 20 & 1023, p >> 10 & 1023, p & 1023]) / 1023 * 2 - 1) / np.sqrt(2)
    return np.insert(r, p >> 30, np.sqrt(max(0.0, 1 - r @ r)))
```

무작위 회전 2만 개에서 32비트 압축의 최대 오차는 약 0.21°입니다. 손가락 끝이나 긴 무기처럼 오차가 크게 보이는 뼈에는 48비트를 사용하세요.

---

## 7. 흔한 실수와 처리

| 증상 | 원인 | 처리 |
| :--- | :--- | :--- |
| 물체가 가끔 반대쪽으로 크게 돎 | 보간 전 부호를 맞추지 않음 | 내적이 음수면 한쪽을 뒤집기 |
| 부모를 돌리면 자식이 엉뚱한 축으로 돎 | 곱한 순서가 반대 | `world = mul(parentWorld, local)` |
| 오래 실행하면 물체가 커지거나 작아짐 | 누적 후 정규화하지 않음 | 적분 후 `normalize` |
| 가져온 모델이 거울처럼 돎 | 좌표계 변환에서 위치만 바꾸고 회전은 그대로 둠 | 1장의 부호 규칙을 회전에도 적용 |
| 셰이더에서만 회전이 틀림 | `xyzw`와 `wxyz` 혼용 | 버퍼 구조 주석과 단위 시험 추가 |
| 편집 화면의 각도가 갑자기 180° 바뀜 | 쿼터니언을 오일러로 매번 되돌림 | 입력한 각도를 따로 보관 |
| `acos` 결과가 NaN | 내적이 반올림으로 1을 넘음 | `acos` 전에 −1~1로 제한 |
| 스키닝에서 팔꿈치가 뒤집힘 | 섞을 쿼터니언들의 부호가 다름 | 첫 뼈를 기준으로 부호를 맞춘 뒤 가중합 |

---

## 8. 검증 체크리스트

- [ ] `rotate(q, v)`, `to_matrix(q) @ v`, 쿼터니언 곱 두 번의 결과가 같은가.
- [ ] `rotate(mul(b, a), v) == rotate(b, rotate(a, v))`인가.
- [ ] `rotate(conjugate(q), rotate(q, v)) == v`인가.
- [ ] X축 90° 회전이 `+Y`를 `+Z`로 보내는가. 셰이더와 CPU에서 각각 확인한다.
- [ ] `from_matrix(to_matrix(q))`가 180° 부근을 포함해 `±q`를 돌려주는가.
- [ ] `q`와 `−q`를 넣었을 때 회전 결과가 같은가.
- [ ] `slerp(a, b, t)`에서 각속도가 일정하고, `slerp(a, −b, t)`와 같은 자세를 지나는가.
- [ ] 60FPS와 144FPS에서 1초 동안 적분한 자세가 같은가.
- [ ] 오일러 변환이 Y = ±90°에서도 원래 자세를 돌려주는가(각도 숫자는 달라도 됨).
