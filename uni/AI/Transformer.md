RNN/LSTM처럼 정보를 순서대로 하나씩 흘려보내지 않고, 시퀀스 안의 모든 요소가 서로를 얼마나 참고해야 하는지 한 번에 계산하는 모델이 Transformer다.

RNN/LSTM은 시퀀스를 순서대로 처리\
x₁ → x₂ → x₃ → x₄ → ...

Transformer:\
x₁, x₂, x₃, x₄를 모두 펼쳐 놓고
서로 어떤 관계가 있는지 한 번에 계산

# Attention
어디에 더 집중할 것인가를 계산하는 장치

문장: 나는 학교에 간다\
에서 "간다"라는 단어를 이해하려면 모든 단어가 똑같이 중요한것은 아님

나는      → 주어 정보\
학교에    → 장소 정보\
간다      → 동작 정보

“간다”와 가장 직접적으로 관련된 단어는 “학교에”일 가능성이 큽니다.

Attention은 각 단어가 다른 단어를 얼마나 참고해야 하는지 숫자로 계산

“간다”가 “학교에”를 참고하는 정도: 0.70\
“간다”가 “나는”을 참고하는 정도: 0.20\
“간다”가 “오늘”을 참고하는 정도: 0.10

이 숫자를 attention weight라고 함

![alt text](image-3.png)
## Self-Attention
Attension에는 여러 종류가 있지만 Transformer에서 가장 중요한 것은 Self-Attention이다.

Self-Attention은 하나의 시퀀스 안에 있는 요소들이 서로를 참고하는 것

문장 안의 단어들이 서로 참고하므로 self-attention임

e.g.\
나는 학교에 간다

-> 각 단어는 다른 모든 단어와 관계를 계산

나는   → 나는, 학교에, 간다\
학교에 → 나는, 학교에, 간다\
간다   → 나는, 학교에, 간다

결과적으로 각 단어는 원래 자기 정보에 더해 주변 단어의 정보까지 반영한 새로운 벡터가 됨
## Query, Key, Value
Self-Attention을 계산할 때 Query, Key, Value라는 세 가지 개념이 나옵니다.

검색 시스템에 비유:

도서관에서 책을 찾는 상황을 생각해보자
- Query: 내가 찾는 조건
- Key: 각 책이 가진 검색용 특징
- Value: 실제로 가져올 책의 내용
### Query
현재 단어가 다른 단어에게 묻는 질문

나는 지금 어떤 정보가 필요하지?
### Key
각 단어가 가지고 있는 특징

나는 어떤 종류의 정보를 가지고 있지?

### Value
실제로 전달할 정보

내가 참고 대상으로 선택되면 어떤 내용을 전달하지?
### 흐름
각 입력 벡터에서 서로 다른 세 벡터를 만듦
```
입력 벡터 X
 ├─ Linear → Query Q
 ├─ Linear → Key K
 └─ Linear → Value V
 ```
 그 다음 Query와 Key의 유사도를 계산
 ```
 Q · Kᵀ
 ```
 유사도가 높다는 것은 현재 단어의 질문과 다른 단어의 정보가 잘 맞는다는 뜻

 그 뒤 softmax를 적용해 합이 1이 되는 attention weight로 만듦

 마지막으로 이 weight로 Value들을 가중합함

 Attention 결과
= attention weight × Value들의 가중합

Attention(Q, K, V)
= softmax(QKᵀ / √dₖ)V
- QKᵀ: Query와 Key의 유사도 계산
- √dₖ로 나눔: 점수가 너무 커지는 것을 방지
- softmax: 유사도 점수를 확률처럼 변환
- V: 실제로 가져와 섞을 정보
#### 왜 √dₖ로 나누는가?
Query와 Key의 차원이 커지면 내적 결과도 커질 수 있습니다.

예를 들어 벡터 차원이 매우 크면:
Q · Kᵀ = 매우 큰 값\
이 상태에서 softmax를 적용하면 특정 값 하나만 거의 1이 되고 나머지는 0에 가까워질 수 있습니다.

그러면 attention이 지나치게 한 곳에만 집중합니다.

그래서 Key의 차원 크기인 dₖ의 제곱근으로 나눠 점수를 안정화합니다.

QKᵀ / √dₖ

이것을 scaled dot-product attention이라고 합니다.
## 예시
어떤 단어의 Query와 세 단어의 Key를 비교한 결과가 다음과 같다고 하자

단어 A와의 점수:1\
단어 B와의 점수: 3\
단어 C와의 점수: 0

softmax를 적용하면 대략 다음과 같은 비율이 될 수 있습니다.\
A: 0.10\
B: 0.85\
C: 0.05

그러면 새로운 표현은 다음과 같이 계산:\
새로운 벡터
= 0.10 × Value_A + 0.85 × Value_B + 0.05 × Value_C

즉 B의 정보를 가장 많이 가져옴

Attention은 단순히 가장 중요한 하나만 선택하는 것이 아님
 
여러 정보를 중요도에 따라 섞음
## Multi-Head Attention
Attention을 한 번만 계산하지 않고 여러 번 계산할 수 있음

=> 이것이 Multi-Head Attention

왜 여러개의 head를 사용?\
각 head가 서로 다른 관계를 볼 수 있기 때문

e.g.
- Head 1: 문법적 주어와 동사 관계
- Head 2: 장소와 이동 관계
- Head 3: 시간 표현과 동작 관계
- Head 4: 가까운 단어 관계
- Head 5: 멀리 떨어진 단어 관계
```
입력
 ├─ Head 1 attention
 ├─ Head 2 attention
 ├─ Head 3 attention
 └─ Head 4 attention
        ↓
      Concatenate
        ↓
    Linear layer
```
# Transformer Encoder
Transformer의 Encoder 한 블록은 대략 다음 구조
```
입력
 ↓
Multi-Head Self-Attention
 ↓
Add & Norm
 ↓
Feed Forward Network
 ↓
Add & Norm
 ↓
출력
```
## Add & Norm
### Add: Residual Connection

Attention결과만 그대로 사용하지 않고 원래 입력을 다시 더함

출력 = 입력 + Attention 결과

이것을 residual connection 또는 skip connection이라고 합니다.

왜 더할까?\
깊은 네트워크에서는 정보가 여러 층을 지나면서 손실될 수 있음

원래 입력을 직접 더해주면 정보가 안정적으로 전달됨
```
x → Attention → 결과
 \______________/
        더하기
```
### Norm : Layer Normalization
더한 결과를 정규화함

Attention 결과 + 원래 입력
→ Layer Normalization

정규화하면 학습이 더 안정적이고 빨라질 수 있음
## Feed Forward Network
Attention은 단어 간 관계를 계산함

하지만 각 위치의 벡터 자체를 더 복잡하게 변환하는 과정도 필요

이를 위해 각 위치에 같은 MLP를 적용

x
→ Linear
→ 활성화 함수
→ Linear
→ 출력

보통 중간 차원을 크게 확장했다가 다시 줄입니다.

예를 들어:
512차원
→ 2048차원
→ 512차원

중요한 점은 이 네트워크가 각 위치에 독립적으로 적용된다는 것입니다.

단어 간 관계를 섞는 역할은 Attention이 담당하고, 각 위치의 표현을 변환하는 역할은 Feed Forward가 담당합니다.
## Positional Encoding
Self-Attention은 모든 단어를 동시에 처리

그런데 이렇게 하면 단어 순서 정보가 사라질 수 있습니다.\
예를 들어\
개가 사람을 물었다\
사람이 개를 물었다

단어는 비슷하지만 순서가 달라 의미가 완전히 다름

따라서 Transformer는 각 토큰에 위치 정보를 추가함
=> 토큰 임베딩 + 위치 임베딩

나는 + 위치 1\
학교에 + 위치 2\
간다 + 위치 3

이 위치 정보가 있어야 모델이 다음을 구분할 수 있습니다.
- 앞에 있는 단어인지
- 뒤에 있는 단어인지
- 두 단어 사이의 상대적 위치가 어떤지
### 위치 정보는 어떻게 넣는가?
초기 Transformer에서는 사인과 코사인 함수를 이용한 positional encoding을 사용함

직관적으로는 각 위치마다 다른 패턴의 벡터를 부여하는 것\
위치 1 → [0.0, 1.0, 0.0, 1.0, ...]\
위치 2 → [0.8, 0.6, 0.2, 0.9, ...]\
위치 3 → [0.9, 0.1, 0.5, 0.7, ...]

최근에는 학습 가능한 위치 임베딩이나 상대적 위치 인코딩도 많이 사용

핵심은 방법 자체보다 이것: Attiontion만으로는 순서가 자동으로 들어가지 않으므로 위치 정보를 별도로 제공해야 한다
# Encoder와 Decoder
원래 Transformer는 Encoder와 Decoder로 구성

입력 문장 → Encoder → Decoder → 출력 문장

번역 예: 영어 문장 → Encoder → Decoder → 한국어 문장

## Encoder
입력 문장을 전체적으로 이해하고 표현함

나는 학교에 간다 -> 각 단어의 의미와 단어 간 관계를 반영한 표현

Encoder의 Self-Attention에서는 입력 문장의 모든 단어를 볼 수 있습니다.
## Decoder
Encoder가 이해한 입력을 바탕으로 출력 문장을 한 단어씩 생성

나는
→ 학교에
→ 간다

### Decoder의 Masked Self-Attention
Decoder가 정답 문장의 미래 단어를 미리 보면 안 됩니다.

예를 들어 다음 문장을 생성한다고 합시다.

나는 학교에 간다

"나는"을 생성할 때 아직 뒤의 "학교에 간다"를 보면 안됨

그래서 Decoder는 미래 위치를 가림
->
현재 위치보다 뒤쪽 단어는 보지 못하게 함

이를 causal mask 또는 look-ahead mask라고 합니다.

예를 들어 4개 토큰이 있다면 attention 가능 영역은 다음과 같습니다.\
1번째 토큰: 1번째만 볼 수 있음\
2번째 토큰: 1~2번째를 볼 수 있음\
3번째 토큰: 1~3번째를 볼 수 있음\
4번째 토큰: 1~4번째를 볼 수 있음\
O X X X\
O O X X\
O O O X\
O O O O

실제로는 가릴 위치에 매우 작은 값을 넣은 뒤 softmax를 적용함\
매우 작은 값 → softmax 후 거의 0

그래서 미래 단어를 참고하지 못하게 함

### Decoder의 Cross-Attention
Decoder에는 Self-Attention 외에 Cross-Attention도 있습니다.

두 Attention의 차이는 다음과 같습니다.
#### Decoder Self-Attention
현재까지 생성한 출력 단어끼리의 관계를 계산

지금까지 내가 만든 문장 안에서 무엇을 참고할까?
#### Cross-Attention
Decoder가 Encoder의 입력 표현을 참고함

입력 문장 중 어떤 부분을 참고해서 다음 단어를 만들까?

Q, K, V 관점에서 보면:\
Query: Decoder\
Key: Encoder 출력\
Value: Encoder 출력\
즉, 출력 문장을 생성하는 Decoder가 입력 문장의 어떤 부분을 참고할지 결정합니다.
## Encoder-Decoder 전체 흐름
번역 예시
```
영어 문장
   ↓
토큰화
   ↓
Embedding + Positional Encoding
   ↓
Encoder
   ↓
입력 문장 전체의 의미 표현
   ↓
Decoder
   ↓
한국어 단어를 한 개씩 생성
```
```
영어: I go to school
          ↓
Encoder가 입력 문장 이해
          ↓
Decoder가 <시작>을 입력
          ↓
나는 예측
          ↓
나는을 다시 입력
          ↓
학교에 예측
          ↓
나는 학교에를 다시 입력
          ↓
간다 예측
          ↓
종료 토큰
```
# 학슴 / 실제 생성
Transformer는 학습과 실제 생성방식이 다름
## 학습 단계
학습할 때는 정답문장을 알고 있으므로 여러 위치를 병렬로 계산할 수 있음

정답: 나는 학교에 간다

입력과 정답을 한 칸씩 밀어서 사용함

입력: <시작> 나는 학교에\
정답: 나는 학교에 간다

모델은 각 위치에서 다음 토큰을 예측함\
<시작> → 나는\
나는 → 학교에\
학교에 → 간다

Decoder에는 mask를 적용해 미래 정답을 미리 보지 못하게 함

이러한 학습 방식을 teacher forcing이라고 부름

## 추론 단계
실제 생성할때는 정답이 없음

<시작>
→ 나는
→ 나는 학교에
→ 나는 학교에 간다
→ 종료

따라서 이전에 모델이 생성한 단어를 다음 입력으로 사용
# Transformer와 언어 모델
언어 모델은 다음 확률을 예측하는 모델\
P(다음 단어 | 지금까지의 단어들)

e.g. I went to the\
다음 단어에 대한 확률을 계산
```
cafe: 0.60
store: 0.20
park: 0.10
school: 0.05
...
```
가장 확률이 높은 단어를 선택할 수도 있고, 확률적으로 샘플링할 수도 있습니다.

Transformer는 긴 문장 안의 단어 관계를 잘 계산할 수 있기 때문에 언어 모델에서 큰 발전을 만들었습니다.

## BLEU 평가 지표
번역과 같은 언어 생성 결과를 평가하기 위한 BLEU

언어 생성은 정답이 하나만 있는 것이 아닙니다.

예를 들어 다음 두 문장은 의미가 비슷합니다.

나는 학교에 갔다.\
학교에 나는 갔다.

따라서 단순히 문장이 글자 단위로 완전히 같은지만 비교하기 어렵습니다.

BLEU는 예측 문장과 정답 문장에서 단어 묶음이 얼마나 일치하는지 평가합니다.
### N-gram
연속된 단어 묶음의 개수
#### 1-gram
단어 하나씩 비교
```
나는
학교에
갔다
```
#### 2-gram
두 단어씩 비교
```
나는 학교에
학교에 갔다
```
#### 3-gram
세 단어씩 비교
```
나는 학교에 갔다
```
BLEU는 단순히 단어가 포함되어 있는지만 보는 것이 아니라 단어의 순서와 연속성도 함께 봅니다.

그래서 번역 결과가 단어는 많이 포함하고 있어도 순서가 엉망이면 점수가 낮아집니다
# Transformer가 중요한 이유
Transformer는 다음 문제를 해결했습니다.
## RNN의 순차 처리 문제
RNN:\
x₁ 처리 후 x₂ 처리\
x₂ 처리 후 x₃ 처리

Transformer:\
x₁, x₂, x₃, x₄를 병렬적으로 처리 가능
## 장기 의존성 문제
RNN은 멀리 떨어진 두 단어의 관계를 상태를 통해 전달해야함

Transformer는 attention으로 직접 연결할 수 있음

문장 앞의 단어 ↔ 문장 뒤의 단어

중간에 수십 개의 단어가 있어도 직접 관계를 계산할 수 있음

-여러 관계를 동시에 학습

Multi-Head Attention을 통해:
- 문법 관계
- 의미 관계
- 위치 관계
- 장거리 관계

를 여러 관점에서 동시에 학습할 수 있습니다.
# Transformer의 단점
Self-Attention은 모든 토큰 쌍의 관계를 계산

시퀀스 길이가 T라면 attention 행렬은 대략 다음 크기\
T × T

시퀀스 길이가 10이면:
10 × 10 = 100개 관계

시퀀스 길이가 1,000이면:
1,000 × 1,000 = 1,000,000개 관계

따라서 시퀀스가 매우 길어지면 메모리와 계산량이 크게 증가

- RNN: 순차 계산이라 느리지만 메모리 사용량이 상대적으로 작음
- Transformer: 병렬 계산이 가능하지만 긴 시퀀스에서 attention 비용이 큼
# Transformer와 CNN의 연결
Transformer는 원래 언어와 시퀀스 데이터에 사용되었지만 이미지에도 적용할 수 있습니다.

이미지를 작은 패치로 나누면 이미지도 시퀀스로 바꿀 수 있습니다.

예를 들어 224×224 이미지를 16×16 패치로 나누면:\
14 × 14 = 196개 패치

각 패치를 하나의 토큰처럼 처리

이미지
→ 패치 분할
→ 패치 임베딩
→ Positional Encoding
→ Transformer
→ 이미지 분류

=> Vision Transformer, 즉 ViT의 기본 아이디어

따라서 Transformer는 언어에만 사용하는 모델이 아닙니다.
- 텍스트
- 이미지 패치
- 음성 프레임
- 비디오 프레임
- 센서 시퀀스

처럼 순서 또는 집합 구조를 가진 여러 데이터에 적용할 수 있습니다.

---
RNN:
이전 상태를 전달하며 순차적으로 처리

LSTM:
장기 기억을 별도의 cell state에 보존

Transformer:
각 시점이 다른 모든 시점을 직접 참고하며 관계를 계산