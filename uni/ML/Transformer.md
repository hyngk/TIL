RNN의 한계 → Seq2Seq의 한계 → Attention → Transformer
# Transformer가 나온 이유
RNN은 시퀀스를 순서대로 처리
-> 다음 문제가 있음
- 앞 시점의 계산이 끝나야 다음 시점을 계산할 수 있음
- 병렬처리가 어려움
- 문장이 길어지면 오래전 정보가 약해짐
- 학습과 추론이 느림

Attention은 입력문장의 여러 위치를 참고할 수 있게 만들었지만 기본 Seq2Seq에서는 여전히 RNN이 순차적으로 동작했음

Transformer는 RNN없이 Attention만으로 토큰 간 관계를 계산 => 순차적으로 기다리지 않고 문장 내 여러 위치를 한꺼번에 비교한다
# Selt-Attention
같은 문장 안의 토큰들이 서로를 참고하는 것

입력 임베딩-> 문맥 반영 벡터
## 계산 과정
각 토큰의 임베딩 x에서 세 가지 벡터를 만든다
$$
Q=xW^Q
$$
$$
K=xW^K
$$
$$
V=xW^V
$$
### Query
현재 토큰이 무엇을 찾고 있는지 나타낸다
### Key
각 토큰이 어떤 정보를 가지고 있는지 나타낸다
### Value
실제로 가져올 내용
### 공식
$$
\text{Attention}(Q,K,V)
=
\text{softmax}
\left(
\frac{QK^T}{\sqrt{d_k}}
\right)V
$$
1. $QK^T$: Query와 Key의 유사도 계산
2. $\sqrt{d_k}$로 나누기(Sacled Dot-Product Attention)
3. Softmax로 Attention 가중치 계산
4. Value를 가중합
### 직관
cat이 문장안에서 무엇을 참고하는지 계산

The/cat/sat

cat의 Query와 각 단어의 Key를 내적하면 점수가 나옴

The:0\
cat:1\
sat:1

Softmax를 통과하면 각 단어에 대한 가중치가 됨

The:0.2\
cat:0.4\
sat:0.4

그 가중치로 Value를 가중합하면 cat은 자기 자신과 sat의 정보를 많이 반영한 문맥 벡터가 된다
## Self-Attention과 Cross-Attention
### Self Attention
Q,K,V가 모두 같은 문장에서 나옴

문장 내부 단어들이 서로를 참고

### Cross Attention
Q는 Decoder에서 나오고 K,V는 Encoder에서 나온다

번역할 때 Decoder가 원문에서 필요한 단어를 찾는 과정이다

Transformer Decoder는 두 종류를 모두 사용
- Masked Self Attention
- Cross Attention
## Multi-Head Attention
Self Attention을 한번만 계산하면 하나의 관점에서만 문장을 보게 된다

그래서 여러 개의 Head를 사용한다

각 Head는 서로 다른 $W^Q,W^K,W^V$를 학습한다.

예를들어
- Head1: 주어와 동사 관계
- Head2: 형용사와 명사 관계
- Head3: 멀리 있는 단어 관계
- Head4: 위치 관계

각 헤드의 결과를 이어붙인뒤 다시 선형변환한다
$$
\text{head}_i
=
\text{Attention}
(QW_i^Q,KW_i^K,VW_i^V)
$$
$$
\text{MultiHead}
=
\text{Concat}(\text{head}_1,\dots,\text{head}_h)W^O
$$
입력
→ 여러 Head로 각각 Attention
→ Concatenate
→ Linear Projection
→ 출력
# Transformer의 기본 Encoder Block
입력
→ Multi-Head Self-Attention
→ Add & Norm
→ Feed-Forward Network
→ Add & Norm
→ 출력
## Add
Residual Connection

x + SubLayer(x)

입력을 출력에 더해서 깊은 네트워크의 학습을 안정화함
## Norm
Layer Normalization

각 토큰의 특징값을 정규화해서 학습을 안정적으로 안든다
## Feed-Forward Network
각 토큰 위치에 독립적으로 적용되는 작은 신경망
$$
\text{FFN}(x)
=
W_2\cdot \text{ReLU}(W_1x+b_1)+b_2
$$
FFN은 토큰 간 정보를 섞는 역할이 아니라 **각 토큰의 표현을 더 정교하게 변환하는 역할**
# Transformer Decoder Block
세 가지 sub-layer를 가짐

입력
→ Masked Self-Attention
→ Add & Norm
→ Cross-Attention
→ Add & Norm
→ Feed-Forward
→ Add & Norm

## Masked Self Attention
Decoder는 미래의 정답을 보면 안됨
=> 미래 위치를 마스킹함

Attention Score 행렬에서 미래 위치를 -무한대로 만든다

softmax 후에는 해당 위치의 가중치가 0이 된다

이것을 causal mask 또는 Look ahead Mask라고 한다
# Positional Encoding
Self Attention은 문장 전체를 한번에 처리하기 때문에 단어 순서를 자체적으로 알지 못함

=> 입력 임베딩에 위치 정보를 더한다\
입력=Token Embedding + Positional Encoding
## Sinusoidal Positional Encoding
대표적인 방식은 sin,cos함수다
$$
PE(pos,2i)
=
\sin\left(
\frac{pos}{10000^{2i/d_{\text{model}}}}
\right)
$$
$$
PE(pos,2i+1)
=
\cos\left(
\frac{pos}{10000^{2i/d_{\text{model}}}}
\right)
$$
- $pos$: 토큰 위치
- i: 벡터 차원 인덱스
- $d_{\text{model}}$: 모델 차원

위치마다 서로 다른 패턴을 만들고 이를 토큰 임베딩에 더한다

**Self Attention은 순서를 모르기 때문에 positional encoding을 추가한다**
# Transformer 전체구조
## Encoding
입력 임베딩 + Positional Encoding\
-> Encoder Block 반복\
-> Encoder 출력
## Decoder
출력 임베딩 + Positional Encoding\
-> Masked Self Attention\
-> Cross Attention\
-> Feed Forward\
-> Linear\
-> Softmax

---
Encoder 출력-> Decoder의 Cross Attention
## 학습과 생성
### 학습
Transformer Decoder는 정답 문장을 한 칸 오른쪽으로 밀어서 입력한다

정답: \<SOS> 나는 너를 사랑해 \<EOS>

Decoder입력: \<SOS> 나는 너를 사랑해

예측대상: 나는 너를 사랑해 \<EOS>

이 방식은 한번에 여러 위치를 학습할 수 있어서 RNN보다 병렬화 쉬움

단 미래 정답을 보면 안되므로 Mask가 필요하다
### 생성
생성할때는 \<SOS> 부터 시작한다
```
<SOS>
→ 나는
→ 나는 너를
→ 나는 너를 사랑해
→ <EOS>
```
생성은 여전히 한 토큰씩 진행되지만, 학습 과정은 병렬화할 수 있다.
# BERT/GPT
## BERT
Encoder만 사용

양방향 문맥을 모두 본다

대표학습방식
- Masked Language Model
- 문장 일부를 [Mask]로 가리고 예측

예: 나는 [MASK] 먹었다

앞 뒤 문맥을 모두 보고 가려진 단어를 맞힌다

주요 용도
- 문장 분류
- 감성 분석
- 문장 유사도
- 질의응답
- 문서이해
## GPT
Decoder만 사용한다

왼쪽에서 오른쪽으로 다음 토큰을 예측한다

나는 -> 나는 밥을 -> 나는 밥을 먹고

미래 정보를 보면 안되므로 causal Mask를 사용

주요 용도
- 텍스트 생성
- 대화
- 번역
- 코드 생성

| 구분 | BERT | GPT |
|---|---|---|
| 구조 | Encoder | Decoder |
| 문맥 | 양방향 | 왼쪽에서 오른쪽 |
| 학습 | Masked LM | Next Token Prediction |
| 목적 | 이해 | 생성 |
# Vision Transformer, ViT
Transformer는 텍스트뿐만 아니라 이미지에도 적용할 수 있음

이미지를 작은 patch로 나눈다

각 patch를 하나의 토큰처럼 취급하고 Transformer Encoder에 넣는다

Image->Patch->Patch Embedding-> Transformer

-> 단어 대신 이미지 patch가 토큰 역할을 함