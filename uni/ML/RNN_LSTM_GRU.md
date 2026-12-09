시퀀스 데이터-> RNN -> RNN의 장기기억 한계-> LSTM -> GRU
# 시퀀스 데이터란?
데이터의 순서가 의미를 가지는 데이터

e.g.
- 문장: 단어의 순서
- 음성: 시간에 따른 소리 변화
- 주가,기온: 시간에 따른 값의 변화
- 센서 데이터: 층정 순서
- 영상: 프레임 순서

기존 MLP는 입력 크기가 고정되어 있고 과거 정보를 기억하지 못하기 때문에 시퀀스 데이터에 적합하지 않음
# RNN의 핵심: 은닉 상태
RNN은 매 시점마다 현재 입력과 이전 기억을 함께 사용함

$
x_t
$
는 현재 시점의 입력이고, $
h_{t-1}
$
은 이전 시점까지의 기억

RNN은 다음과 같이 계산함
$$
h_t
=
\tanh(W_{xh}x_t+W_{hh}h_{t-1}+b_h)
$$
출력은 보통:
$$
y_t=W_{hy}h_t+b_y
$$
로 계산

즉 RNN의 입력은 단순히 x_t 하나가 아니라 x_t + h_t-1 두가지

#### 직관
나는 오늘 학교에

까지 읽었다면 다음 단어를 예측할때 현재 단어뿐 아니라 지금까지 읽은 문장의 정보도 필요함

그 과거 정보를 요약해서 가지고 있는 것이 은닉상태 h_t
# RNN의 순환구조
같은 RNN cell을 시간에 따라 반복해서 사용
```
x1 → RNN → h1 → y1
           ↓
x2 → RNN → h2 → y2
           ↓
x3 → RNN → h3 → y3
```
매 시점마다 새로운 신경망을 만드는 것이 아니라 같은 가중치를 반복해서 공유함

따라서 시퀀스 길이가 길어져도 같은 RNN cell을 계속 적용할 수 있음

# RNN의 활성화 함수: tanh
RNN에선 주로 tanh사용
$$
\tanh(x)\in[-1,1]
$$
tanh를 사용하는 이유는 은닉 상태의 값을 -1에서 1사이로 제한하기 위해서

시그모이드는 0에서 1 사이의 값만 출력하지만 tanh는 음수와 양수를 모두 표현할 수 있음. 그래서 정보의 방향이나 부호를 표현하는데 유리

하지만 tanh는 큰값이나 작은값에서 기울기가 거의 0이되는 문제가 있음
# RNN의 입력-출력 구조
## One-to-One
일반적인 MLP와 비슷한 구조

입력 하나 -> 출력 하나
## One-to-Many
입력 하나로 여러 시점의 출력을 생성

e.g.
- 이미지 하나로 문장 생성
- 음악 생성
## Many-to-One
여러 시점의 입력을 받아 최종적으로 출력 하나 생성

e.g.
- 문장 전체 감성 분석
- 영화 리뷰 긍정/부정 분류
$$
x_1,x_2,x_3,\dots,x_T
\rightarrow y
$$
## Many-to-Many
입력 시퀀스 각각에 대해 출력 시퀀스를 생성

e.g.
- 품사 태깅
- 개체명 인식
# BPTT
Backpropagation Through Time

RNN을 시간축으로 펼친 뒤 일반 신경망처럼 역전파하는 방법

순방향:
$
h_1\rightarrow h_2\rightarrow h_3\rightarrow h_4
$

역전파: $
h_4\rightarrow h_3\rightarrow h_2\rightarrow h_1
$

각 시점의 손실이 이전 시점에 영향을 주기 때문에 현재 시점의 손실도 과거 입력에 영향을 줄 수 있음
# RNN의 문제
## Gradient Vanishing
기울기가 시간축을 거슬러 올라가면서 계속 작아지는 문제

tanh의 미분값은 최대 1이고 대부분의 구간에서 1보다 작음, 이 값이 여러 번 곱해지면 0.5x0.5x... 처럼 점점 0에 가까워짐. 그럼 오래전 입력의 영향이 사라짐.

예를 들어 문장 앞부분의 주어를 기억해야하는데 문장이 너무 길면 RNN이 그 정보를 잊어버림
## Gradient Exploding
반대로 기울기가 계속 커져서 값이 폭발하는 문제

이를 완화하기 위해 Gradient Clipping을 사용할 수 있음
$$
g \leftarrow \frac{\tau}{\|g\|}g
\quad
\text{if } \|g\|>\tau
$$
하지만 Gradient Clipping은 폭주를 줄이는 방법이고 장기기억 문제 자체를 근본적으로 해결하는 방법은 아님
# LSTM
LSTM은 RNN의 장기 의존성 문제를 해결하기 위해 만들어짐
## 핵심 구조
LSTM엔 두 종류의 상태가 있음
- $c_t$: Cell State, 장기 기억
- $h_t$: Hidden State, 단기 기억 및 출력

비유하면:
- Cell State: 긴 컨베이어 벨트
- Gate: 정보를 통과시킬지 말지 조절하는 밸브

LSTM의 핵심은 정보를 단순히 반복해서 변환하는 것이 아니라 무엇을 버리고 무엇을 저장하고 무엇을 출력할지 선택한다는것
## 3가지 게이트
1. Forget Gate
2. Input Gate
3. Output Gate

게이트는 모두 시그모이드를 사용
$$
\sigma(x)\in[0,1]
$$
- 0: 거의 통과시키지 않음
- 1: 거의 그대로 통과시킴
### Forget Gate
과거의 장기기억 c_t-1중 얼마나 남길지 결정함
$$
f_t
=
\sigma(W_f[h_{t-1},x_t]+b_f)
$$
장기 기억에서:
$
f_t\odot c_{t-1}
$
를 계산
- $f_t\approx0$: 과거 기억을 잊음
- $f_t\approx1$: 과거 기억을 유지
### Input Gate
현재 입력에서 새로운 정보를 얼마나 저장할지 결정함
$$
i_t
=
\sigma(W_i[h_{t-1},x_t]+b_i)
$$
그리고 새로 저장할 후보 기억을 만든다
$$
\tilde{c}_t
=
\tanh(W_c[h_{t-1},x_t]+b_c)
$$
장기 기억은 다음처럼 업데이트 된다
$$
c_t
=
f_t\odot c_{t-1}
+
i_t\odot\tilde{c}_t
$$
- 앞부분: 기존 기억 중 남길 것
- 뒷부분: 새로운 기억중 저장할것
### Output Gate
현재 장기 기억 중 얼마를 단기 기억 및 출력으로 내보낼 지 결정
$$
o_t
=
\sigma(W_o[h_{t-1},x_t]+b_o)
$$
최종 은닉 상태는:
$$
h_t
=
o_t\odot\tanh(c_t)
$$
## LSTM이 장기기억에 강한 이유
RNN은 과거 정보가 계속 tanh를 통과하면서 곱해짐

반면 LSTM의 Cell State는 덧셈 경로를 가지고 있음
$$
c_t
=
f_t\odot c_{t-1}
+
i_t\odot\tilde{c}_t
$$
이 덧셈 경로 덕분에 기울기가 완전히 사라지지 않고 흐를 수 있음

특히 Forget Gate가 1에 가까워지면 $
c_t\approx c_{t-1}
$ 이 되어 장기기억이 그대로 유지될 수 있음

**RNN은 기억을 매번 변환하면서 전달하지만 LSTM은 Cell State라는 별도의 통로를 통해 필요한 기억을 오래 유지한다**
## LSTM의 파라미터 수
RNN에는 기본적으로 하나의 가중치 세트가 있지만 LSTM은 세개의 게이트 후보 기억에 각각 가중치가 필요

즉 LSTM에는 총 4개의 계산 세트가 있음
- Forget Gate
- Input gate
- Candidate Memory
- Output Gate

그래서 LSTM은 RNN보다 파라미터가 많음

일반적인 형태에서
- RNN: 약1배
- GRU: 약 3배
- LSTM: 약4배
# GRU 
LSTM을 더 단순하게 만든 구조

LSTM의 
- Cell state와 hidden state를 하나로 합침
- Forget gate와 Input gate를 Update gate로 통합
- Output gate를 제거

=> 두개의 게이트를 사용
1. Update Gate
2. Reset Gate
## Update Gate
과거 기억과 새로운 기억을 얼마나 섞을지 결정함
$$
z_t
=
\sigma(W_z[h_{t-1},x_t]+b_z)
$$
- $z_t\approx1$: 과거 기억을 많이 유지
- $z_t\approx0$: 새로운 정보를 많이 반영
## Reset Gate
새로운 후보 기억을 만들 때 과거 정보를 얼마나 참고할지 결점함
$$
r_t
=
\sigma(W_r[h_{t-1},x_t]+b_r)
$$
- $r_t\approx0$: 과거 기억을 거의 무시
- $r_t\approx1$: 과거 기억을 많이 사용

후보 은닉 상태:
$$
\tilde{h}_t
=
\tanh(W_h[r_t\odot h_{t-1},x_t]+b_h)
$$
최종 은닉 상태:
$$
h_t
=
z_t\odot h_{t-1}
+
(1-z_t)\odot\tilde{h}_t
$$
# 비교
| 구분 | RNN | LSTM | GRU |
|---|---|---|---|
| 기억 상태 | h_t 하나 | c_t,h_t 두 개 | h_t 하나 |
| 게이트 | 없음 | 3개 | 2개 |
| 장기기억 | 약함 | 강함 | 강함 |
| 파라미터 수 | 가장 적음 | 가장 많음 | 중간 |
| 계산량 | 가장 작음 | 가장 큼 | LSTM보다 작음 |
| 장점 | 단순하고 빠름 | 장기 의존성에 강함 | 효율과 성능의 균형 |
| 단점 | 기울기 소실 | 복잡하고 무거움 | 상황에 따라 LSTM보다 표현력 부족 |

#### 직관
- RNN: 단순한 메모장
- LSTM: 장기기억과 단기기억을 분리한 메모장
- GRU: LSTM을 간소화한 메모장

RNN은 과거 정보를 은닉 상태로 전달하지만 장기기억에 약하고, LSTM은 Cell State와 3개 게이트로 기억을 조절하며, GRU는 이를 2개 게이트로 단순화한 모델이다.