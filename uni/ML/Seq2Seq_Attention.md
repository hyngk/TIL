# 텍스트를 신경망에 넣는 법
## Token
컴퓨터는 문장 자체를 이해하지 못하므로 문장을 작은 단위로 쪼갠다

나는 학생이다 -> 나는 / 학생 / 이다

이 각각의 단위를 토큰이라고 함

최근 언어 모델에서는 단어 전체보다는 Subword Tokenization을 많이 사용함. 단어를 너무 크게 잡으면 새로운 단어에 약하고 너무 잘게 쪼개면 문맥이 복잡해지기 때문

각 토큰에는 고유한 번호가 붙는다

나는 -> 7\
학생 -> 42\
이다 -> 9

하지만 번호 자체엔 의미가 없음
## Embedding
토큰 번호를 그대로 사용하지 않고 의미를 가진 실수 벡터로 바꾼다

예

$
\text{고양이}\rightarrow [0.8,0.6,-0.2,\dots]
$

$
\text{강아지}\rightarrow [0.7,0.5,-0.1,\dots]
$

의미가 비슷한 단어는 임베딩 공간에서 가까운 위치에 놓이도록 학습된다
- 고양이와 강아지 - 가까움
- 고양이와 자동차 - 상대적으로 멂

임베딩 벡터들이 위치하는 공간을 잠재공간(Latent Space)라고 한다

## 정리
문장->토큰->토큰ID->임베딩 벡터

모든 언어 모델은 결국 숫자 벡터를 입력으로 처리함
# Encoder,Decoder
Seq2Seq는 이름 그대로 시퀀스를 입력받아 다른 시퀀스를 출력하는 모델이다

e.g.

영어문장->한국어문장

질문->답변

음성->텍스트

구조: 입력 문장 → Encoder → Context Vector → Decoder → 출력 문장
## Encoder
입력 문장을 읽고 정보를 압축함

각 단어를 순서대로 읽으면서 최종적으로 입력 문장의 의미를 요약한 벡터를 만듦
## Decoder
Context Vector를 바탕으로 출력 문장을 한 토큰씩 생성한다

### Context Vector의 문제
초기 Seq2Seq에서는 입력 문장 전체를 하나의 고정된 Context Vector로 압축했다
$$
v=h_T^E
$$
입력 문장이 짧으면 괜찮지만 문장이 길어지면 문제가 생김

긴 문장의 모든 정보를 벡터 하나에 담으려 하다보니
- 앞부분 정보가 사라짐
- 중요한 단어가 뭉개짐
- 문장이 길수록 번역 성능 저하
- 정보 병목(Information Bottleneck)발생

이 문제를 해결하기 위해 Attention등장
# \<SOS>,\<EOS>
Decoder는 문장을 생성할때 시작과 끝을 알려주는 특수 토큰을 사용한다

\<SOS>\
Start of Sequence\
문장 생성을 시작하라는 뜻

\<EOS>\
End of Sequence\
문장 생성을 끝내라는 뜻

e.g. \<SOS> 나는 학생이다 \<EOS>

ecoder는 \<SOS>를 입력받은 뒤 다음 토큰을 예측하고, \<EOS>가 나올 때까지 생성한다.
## Decoder는 Next Token Predictor
Decoder는 한 번에 전체 문장을 출력하지 않는다

현재까지 생성된 단어를 바탕으로 다음 단어 하나를 예측한다
```
<SOS> → 나는
<SOS> 나는 → 학생이다
<SOS> 나는 학생이다 → <EOS>
```
수학적으로는 다음의 확률을 계산한다
$$
P(y_t|y_1,\dots,y_{t-1},x)
$$
즉, 이전 출력과 입력 문장을 바탕으로 현재 토큰을 예측하는 구조
## Teacher Forcing
학습할 때 Decoder에 무엇을 다음 입력으로 넣을지가 중요함

Teacher Forcing 방식: 
학습 중에는 Decoder가 방금 자신이 예측한 값을 사용하는 대신, 정답 토큰을 다음 입력으로 넣는다.

정답 문장: 나는 학생이다

학습 과정: 
```
입력: <SOS> → 정답 나는
입력: 나는 → 정답 학생이다
입력: 학생이다 → 정답 <EOS>
```
장점
- 학습 속도가 빠름
- 초기에 잘못 예측한 값이 계속 누적되는것을 방지
- 긴 문장도 안정적으로 학습

단점
- 실제 추론에서는 정답을 사용할 수 없음
- 학습할때와 실제 사용할때 조건이 다름
- 이차이를 Exposure Bias라고 한다
### 학습과 추론의 차이
| 구분 | 학습 | 추론 |
|---|---|---|
| Decoder 입력 | 정답 토큰 | 직전 예측 토큰 |
| Teacher Forcing | 사용 | 사용하지 않음 |
| 오류 누적 | 적음 | 발생 가능 |
| 속도 | 빠름 | 순차 생성 |
# Greedy Decoding
추론할 때 가장 확률이 높은 단어를 매번 선택하는 방법

예를 들어 다음 확률이 있다면 
```
고양이: 0.55
강아지: 0.30
자동차: 0.15
```
가장 높은 확률의 고양이를 선택한다

장점
- 간단함
- 빠름

단점
- 현재 시점에서 가장 높은 단어가 전체 문장관점에서는 최선이 아닐 수 있음
- 초반의 잘못된 선택이 뒤에 영향을 줄 수 있음
# Beam Searching
한번에 후보 여러개를 유지하는 방법

Beam Size가 2라면 매 시점마다 확률이 높은 문장 후보 2개를 유지
```
후보 1: 나는 학생이다
후보 2: 나는 공부한다
```
끝까지 생성한 뒤 전체 확률이 가장 높은 문장을 선택한다
- Greedy: 매번 1개 후보만 유지
- Beam search: 여러 후보를 유지

Beam Search는 더 좋은 문장을 찾을 가능성이 있지만 계산량이 증가한다
# Attention의 직관
Attention은 Decoder가 출력 단어를 만들 때 Encoder의 모든 정보를 똑같이 보는 것이 아니라 현재 필요한 입력 부분에 더 집중하는 방법

예를들어 I love deep learning을 한국어로 번역한다고 하자

사랑한다 를 만들 때는
- I: 조금 참고
- Love: 가장 많이 참고
- deep learning: 상대적으로 적게 참고

할 수 있음

Attention은 각 Encoder 출력에 중요도 가중치를 부여한다
$$
c_t
=
\sum_i \alpha_{t,i}h_i
$$
- $h_i$: Encoder의 각 시점 출력
- $\alpha_{t,i}$: 현재 Decoder 시점에서의 Attention 가중치
- $c_t$: 현재 시점의 Context Vector

즉, 매 출력 시점마다 새로운 Context Vector를 계산한다.
## Attention 계산 3단계
### 1. Score 계산
현재 Decoder상태와 각 Encoder출력이 얼마나 관련 있는지 계산한다
$$
e_{t,i}
=
\text{score}(s_{t-1},h_i)
$$
### 2. Softmax로 가중치 계산
Score들을 Softmax에 넣어 합이 1이되는 Attention가중치로 바꾼다
$$
\alpha_{t,i}
=
\text{softmax}(e_{t,i})
$$
ex. $
[2,1,0]
\rightarrow
[0.665,0.245,0.090]
$
### 3. 가중합
각 Encoder출력에 Attention가중치를 곱해서 더한다
$$
c_t
=
\sum_i\alpha_{t,i}h_i
$$
가중치가 큰 단어의 정보가 Context Vector에 더 많이 반영된다
## Attention Map
각 출력 단어가 입력 문장의 어떤 단어를 많이 참고했는지 시각화한것이 Attention Map이다

가로축: 입력 단어

세로축: 출력 단어

색이 진할수록 Attention 가중치가 크다

Attention은 단순히 성능만 높이는 것이 아니라, 모델이 어느 단어를 참고했는지 해석하는 데도 도움을 준다.
# Q,K,V
Attention을 일반화해서 설명할때 사용하는 개념이 Query,Key,Value이다

## Query
현재 내가 찾고 싶은 정보가 무엇인지 나타낸다

예를 들어 Decoder가 사랑한다를 만들고 싶다면 

지금 어떤 입력 단어를 참고해야하지?

라는 질문이 Query다

## Key
각 입력이 어떤 정보를 가지고 있는지 나타내는 검색용 표지다
 
Encoder의 각 출력이 key역할을 한다
## Value
실제로 가져올 내용이다

Key와 비교해서 중요도가 결저오디면 그 가중치로 Value를 가져온다

도서관 비유:
| Attention | 도서관 |
|---|---|
| Query | 찾고 싶은 질문 |
| Key | 책 제목·분류표 |
| Value | 책의 실제 내용 |
## 계산
입력 벡터x에 학습 가능한 행렬을 곱해서 Q,K,V를 만든다
$$
Q=xW^Q
$$
$$
K=xW^K
$$
$$
V=xW^V
$$
Q와 K를 비교해 유사도를 계산하고 그 결과로 V를 가중합한다
# Scaled Dot-Product Attention
Transformer에서 사용하는 대표적인 Attention 공식
$$
\text{Attention}(Q,K,V)
=
\text{softmax}
\left(
\frac{QK^T}{\sqrt{d_k}}
\right)V
$$
계산 순서는 다음과 같다.
1. $QK^T$: Query와 Key의 내적
2. $\sqrt{d_k}$로 나누기 (벡터 차원이 커지면 내적값도 커질 수 있음, 그럼 softmax입력값의 차이가 너무 커져서 softmax가 거의 한곳에만 몰림. 그럼 Gradient가 작아지고 학습이 어려워질수있음->내적값 정규화)
3. Softmax로 가중치 변환
4. Value에 가중합
## Cross-Attention
Encoder와 Decoder사이의 Attention이다
- Query: Decoder에서 생성
- Key,Value: Encoder에서 생성

번역에서 Decoder가 원문을 참고하는 구조가 Cross-Attention

## Selt-Attention
같은 문장 안의 토큰들이 서로를 참고한다

예를들어 '나는 학교에 갔다. 그것은 재미있었다' 에서 '그것'이 무엇을 가르키는지 앞의 단어들과 비교할 수 있다

Selt-Attention에서는 Q,K,V가 모두 같은 문장에서 나온다
# Attention이 Seq2Seq보다 좋은 점
기존 Seq2Seq: 입력 전체 -> 고정된 context vector하나

Attention Seq2Seq: 출력 시점마다 입력 전체를 다시 참고

따라서 긴 문장에서도 필요한 부분을 선택적으로 볼 수 있다

Attention의 장점
- 긴 문장에서 정보 손실 감소
- 입력과 출력의 대응관계학습
- 번역 품질 향상
- Attention Map으로 해석 가능
- 병렬화의 기반 제공