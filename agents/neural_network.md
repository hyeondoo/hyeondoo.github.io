# AGENTS.md — 신경망 학습(NumPy)과 실시간 추론(컴퓨트 셰이더) 구현 명세서

이 문서는 AI 코딩 에이전트가 **작은 완전 연결 신경망**을 NumPy로 학습하고, 그 결과를 게임 엔진의 컴퓨트 셰이더에서 실행할 때 참고하는 명세서입니다. 원본 노트북의 구조를 유지하면서 확인된 문제를 고쳤습니다.

> **시뮬레이터와의 관계**: [`neural_network.html`](../neural_network.html)은 같은 계산을 작은 신경망으로 보여 주는 학습용 그림입니다. 구현은 이 문서를 기준으로 하세요.

---

## 0. 근거와 불확실한 부분

| 내용 | 출처 | 상태 |
| :--- | :--- | :--- |
| 층 구성, 시그모이드, 배치 평균 경사 하강, MNIST 정확도 | [Neural Network 글](https://typingdiary.tistory.com/69), [Colab 노트북](https://colab.research.google.com/drive/1cuJ0phquY8qd23_dBKDIDjE2UmwqAsx4?usp=sharing) | 코드를 읽고 재현. **정확도는 노트북 기록이며 다시 재지 않음** |
| 첫 층 기울기 오류 | 노트북 `train()` | 수치 미분으로 확인 (1장) |
| 행렬로 묶은 학습 코드, 소프트맥스 손실, HLSL 추론 | 이 문서 | 아래 범위까지 시험 |

검증 범위: 2·3장의 Python 코드는 수치 미분과 비교하고 작은 분류 문제로 학습을 확인했습니다. HLSL은 `d3dcompiler_47`(SM 5.0)로 컴파일만 했고 GPU에서 실행하지 않았습니다.

노트북에 적힌 정확도(학습률 0.1, 배치 50):

| 층 구성 | 학습 횟수 | 정확도 |
| :--- | ---: | ---: |
| 784, 50, 20, 10 | 50,000 | 91.14% |
| 784, 50, 10 | 5,000 | 80.93% |
| 784, 25, 10 | 5,000 | 73.46% |

---

## 1. 원본 코드를 옮길 때 고칠 점

| 위치 | 문제 | 고치는 방법 |
| :--- | :--- | :--- |
| `train()`의 `w_grad[i]` | `last_output[0]`은 시그모이드를 거치지 않은 **원래 입력**인데, 모든 층에 `activity_func(last_output[i])`를 곱함. 첫 층 기울기가 틀림 | 첫 층에는 입력을 그대로 곱하기 |
| `np.zeros_like(self.w)` | 크기가 다른 배열의 목록을 배열로 바꿈. 최신 NumPy에서는 오류 | 층마다 따로 `zeros_like` |
| `error()` | 차이를 먼저 더한 뒤 제곱해 부호가 상쇄됨. 기록에만 쓰여 학습에는 영향 없음 | 제곱한 뒤 평균 |
| `softmax(predict(x))` | 이미 0~1로 눌린 값에 적용. 클래스 10개면 최댓값이 `e/(e+9) ≈ 0.23` | 마지막 층의 시그모이드를 빼고 적용 |
| `np.exp(-x)` | 큰 음수 입력에서 넘침 | 입력을 ±60으로 제한 |
| 표본마다 `for` 반복 | 느림 | 배치를 행렬 하나로 계산 |
| `tensorflow==1.15` 예제 모듈 | 지금 환경에서는 설치되지 않음 | 데이터 로더를 분리하고 배열만 받기 |

첫 층 오류가 있어도 신경망은 학습됩니다. 시그모이드(입력)는 언제나 0.5 이상이라 **꺼진 픽셀의 가중치까지 함께 바뀌는** 것이 문제입니다. 시뮬레이터의 숫자 데이터(196, 32, 10)에서 난수 5개로 비교한 결과입니다.

| 학습률 | 학습한 묶음 (50장씩) | 고친 코드 | 원본 방식 |
| ---: | ---: | ---: | ---: |
| 0.1 | 300 | 34.8% | 25.9% |
| 0.1 | 1,000 | 76.7% | 54.1% |
| 1.0 | 300 | 98.5% | 91.0% |
| 1.0 | 1,000 | 99.8% | 98.8% |

MNIST에서 같은 차이가 난다는 뜻은 아닙니다.

---

## 2. 학습 코드

원본의 `NeuralNet` 사용법을 유지한 행렬 버전입니다. 입력은 `(표본, 특징)` 모양입니다.

```python
import numpy as np

def sigmoid(a):
    return 1.0 / (1.0 + np.exp(-np.clip(a, -60, 60)))

def softmax(a):
    e = np.exp(a - a.max(axis=1, keepdims=True))      # 최댓값을 빼서 넘침 방지
    return e / e.sum(axis=1, keepdims=True)

class NeuralNet:
    """loss='mse': 원본과 같은 시그모이드 출력, loss='ce': 소프트맥스 + 교차 엔트로피(권장)"""

    def __init__(self, layers, lr=0.1, loss="ce", seed=0):
        rng = np.random.default_rng(seed)
        self.lr, self.loss = lr, loss
        # Xavier 초기화. 원본의 -0.5~0.5는 입력이 많으면 시그모이드 양 끝에 몰린다
        self.w = [rng.uniform(-1, 1, (n, m)) * np.sqrt(6 / (n + m)) for n, m in zip(layers, layers[1:])]
        self.b = [np.zeros(m) for m in layers[1:]]

    def forward(self, x):
        ys = [x]                                       # ys[i] = i번째 층의 입력
        for i, (w, b) in enumerate(zip(self.w, self.b)):
            a = ys[-1] @ w + b
            last = i == len(self.w) - 1
            ys.append(softmax(a) if last and self.loss == "ce" else sigmoid(a))
        return ys

    def predict(self, x):
        return self.forward(x)[-1]

    def cost(self, x, t):
        y = self.predict(x)
        if self.loss == "ce":
            return -np.mean(np.sum(t * np.log(y + 1e-12), axis=1))
        return np.mean(np.sum((y - t) ** 2, axis=1)) / 2

    def gradients(self, x, t):
        ys = self.forward(x)
        d = ys[-1] - t
        if self.loss == "mse":
            d = d * ys[-1] * (1 - ys[-1])              # ce에서는 소프트맥스 미분과 상쇄되어 필요 없다
        gw, gb = [None] * len(self.w), [None] * len(self.b)
        for i in reversed(range(len(self.w))):
            gw[i] = ys[i].T @ d / len(x)               # 첫 층은 ys[0] = 원래 입력
            gb[i] = d.mean(axis=0)
            if i:
                d = (d @ self.w[i].T) * ys[i] * (1 - ys[i])
        return gw, gb

    def train(self, x, t):
        gw, gb = self.gradients(x, t)
        for i in range(len(self.w)):
            self.w[i] -= self.lr * gw[i]
            self.b[i] -= self.lr * gb[i]
```

- 원본의 가중치는 `(출력, 입력)` 모양이고 여기서는 `(입력, 출력)`입니다. 원본 가중치를 가져오려면 전치하세요.
- `d`를 계산할 때는 **갱신하기 전의 `w`**를 써야 합니다. 층을 거슬러 가면서 바로 갱신하지 마세요.
- 정답 행렬은 원-핫입니다. 원본처럼 0.01~1.0으로 좁히는 것은 `mse`에서만 사용하고, `ce`에는 합이 1인 원-핫을 그대로 넣습니다.

### 2.1 기울기 검사

역전파를 고칠 때마다 먼저 실행하세요. 원본의 첫 층 오류도 이 검사로 바로 드러납니다.

```python
def check_gradients(net, x, t, eps=1e-5):
    gw, gb = net.gradients(x, t)
    worst = 0.0
    for params, grads in ((net.w, gw), (net.b, gb)):
        for p, g in zip(params, grads):
            for idx in np.ndindex(p.shape):
                old = p[idx]
                p[idx] = old + eps; up = net.cost(x, t)
                p[idx] = old - eps; down = net.cost(x, t)
                p[idx] = old
                num = (up - down) / (2 * eps)
                worst = max(worst, abs(num - g[idx]) / max(1e-7, abs(num) + abs(g[idx])))
    return worst                                       # 1e-4 이하여야 한다
```

### 2.2 학습 절차

```text
1. 입력을 0~1로 맞추고 학습 / 검증 / 시험 세 묶음으로 나눈다
2. 에폭마다 순서를 섞고 배치(32~128)로 train()
3. 에폭마다 검증 정확도를 재고, 좋아지지 않으면 학습률을 낮추거나 멈춘다
4. 시험 묶음은 마지막에 한 번만 사용한다
```

원본은 학습 중 정확도를 **시험 데이터 앞 100장**으로 쟀습니다. 경향을 보는 데는 충분하지만 1장이 1%p라 값이 크게 흔들립니다.

---

## 3. 내보내기

```python
def export(net):
    """층마다 가중치(행 우선) 뒤에 편향을 이어 붙인 float32 배열과 층 정보"""
    data, layers, offset = [], [], 0
    for w, b in zip(net.w, net.b):
        layers.append((w.shape[0], w.shape[1], offset, offset + w.size))   # 입력, 출력, w 시작, b 시작
        data += [w.astype(np.float32).ravel(), b.astype(np.float32)]
        offset += w.size + b.size
    return np.concatenate(data), layers
```

`w[k, j]`는 `offset + k * 출력수 + j`에 있습니다. 파일에는 층 크기와 전처리 방법(밝기 범위, 그림 크기, 가운데 맞춤)을 함께 저장하세요. **학습과 실행의 전처리가 다르면** 정확도가 조용히 떨어집니다.

---

## 4. 컴퓨트 셰이더 추론

층 하나를 디스패치 한 번으로 계산합니다. 출력 뉴런마다 스레드 하나를 씁니다.

```hlsl
StructuredBuffer<float>   Params : register(t0);
StructuredBuffer<float>   Input  : register(t1);
RWStructuredBuffer<float> Output : register(u0);

cbuffer LayerInfo : register(b0)
{
    uint InCount;
    uint OutCount;
    uint WeightOffset;
    uint BiasOffset;
    uint Activation;      // 0: 그대로(마지막 층), 1: 시그모이드
    uint3 _pad;
};

[numthreads(32, 1, 1)]
void CS_Dense(uint3 id : SV_DispatchThreadID)
{
    uint j = id.x;
    if (j >= OutCount) return;

    float a = Params[BiasOffset + j];
    for (uint k = 0; k < InCount; k++)
        a += Input[k] * Params[WeightOffset + k * OutCount + j];

    Output[j] = Activation == 1 ? 1.0 / (1.0 + exp(-clamp(a, -60.0, 60.0))) : a;
}
```

- 디스패치 크기는 `ceil(OutCount / 32)`입니다. 층 사이에는 UAV 배리어를 넣습니다.
- 마지막 층은 `a`를 그대로 내보냅니다. 가장 큰 번호만 필요하면 소프트맥스가 필요 없습니다.
- 결과를 CPU로 읽을 때는 몇 프레임 늦게 받는 비동기 읽기를 사용하세요. 바로 기다리면 GPU와 CPU가 함께 멈춥니다.
- 196-32-10 크기는 곱셈이 약 6,600번이라 **CPU에서 실행하는 편이 간단합니다**. 셰이더는 같은 신경망을 픽셀이나 물체마다 많이 실행할 때 쓰세요.

---

## 5. 시뮬레이터 ↔ 구현 대응표

| 단계 | 시뮬레이터 | 구현 |
| :--- | :--- | :--- |
| 1. 뉴런 하나 | 입력 2개, 평면으로 표시 | `a = x @ w + b` |
| 2. 순전파 | 3-3-2, 가중합과 출력을 나눠 표시 | `forward()`가 층마다 출력을 보관 |
| 3. 오차 | 원본 기록용 오차와 평균 제곱 비교 | `cost()` |
| 4. 역전파 | 기울기와 수치 미분 비교 | `gradients()`, `check_gradients()` |
| 5. 학습 | 점 90개, 전체 배치 | `train()`을 배치마다 호출 |
| 6. 숫자 인식 | 14×14, 196-32-10, 제곱 오차 | 실제 데이터에서는 `loss="ce"`부터 시작 |
| 7. 확률로 읽기 | 소프트맥스를 거는 위치 비교 | 마지막 층의 `a`에 `softmax` |

---

## 6. 실패 증상과 처리

| 증상 | 원인 | 처리 |
| :--- | :--- | :--- |
| 오차가 처음부터 거의 줄지 않음 | 시그모이드가 양 끝에 몰림, 학습률이 작음 | 입력 범위 확인, Xavier 초기화, 학습률 3배씩 시험 |
| 오차가 출렁이거나 NaN | 학습률이 큼 | 1/3로 낮추기, 소프트맥스에서 최댓값 빼기 |
| 모든 입력에 같은 답 | 데이터 순서가 정답별로 모여 있음 | 에폭마다 섞기 |
| 학습 정확도만 높음 | 데이터를 외움 | 은닉 뉴런 줄이기, 이동·회전한 그림 추가 |
| 직접 그린 숫자만 틀림 | 위치, 굵기, 밝기가 학습 그림과 다름 | 실행할 때도 같은 가운데 맞춤과 크기 조정 적용 |
| 층을 늘렸더니 더 느리게 배움 | 시그모이드 기울기가 층마다 최대 1/4로 줄어듦 | 은닉층을 ReLU로 바꾸고 He 초기화 사용 |
| GPU 결과만 다름 | 가중치 행·열이 뒤바뀜 | 3장의 색인 식으로 입력 하나를 CPU와 비교 |

---

## 7. 검증 체크리스트

- [ ] `check_gradients` 결과가 `mse`와 `ce` 모두 `1e-4` 이하인가.
- [ ] 표본 10개만 반복 학습했을 때 정확도 100%가 되는가. 안 되면 데이터를 늘리기 전에 코드를 확인한다.
- [ ] 학습 전 정확도가 클래스 수에 맞는 우연 수준(10개면 약 10%)인가.
- [ ] 정답을 무작위로 섞으면 검증 정확도가 우연 수준으로 떨어지는가.
- [ ] 내보낸 배열로 계산한 결과가 `predict()`와 `1e-5` 안에서 같은가.
- [ ] 셰이더와 CPU가 시험 입력 100개에서 같은 답을 내는가.
- [ ] 시험 데이터를 학습이나 설정 선택에 쓰지 않았는가.
