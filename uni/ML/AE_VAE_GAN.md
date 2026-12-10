# Manifold 가설
고차원데이터라도 실제로는 고차원 공간 전체에 골고루 처져 있지 않다는 가설

예를 들어 MNIST 숫자 이미지는 28x28픽셀이므로 총 784차원

하지만 모든 784차원 조합이 실제 숫자 이미지가 되는것은 아님

실제 숫자 이미지는 고차원공간 안의 특정한 저차원 영역에만 존재

=> Mainfold
## 스위스 롤 비유
스위스 롤은 3차원 공간에 말려있지만 실제로는 롤을 따라가는 방향과 높이만 알면 위치를 표현할 수 있음

즉 겉보기에는 3차원이지만 실제 데이터의 본질적인 차원은 2차원일 수 있다는 뜻

=> 내재차원(Intrinsic Dimension)

고차원 데이터를 그대로 다루기보다 데이터가 실제로 존재하는 저차원 구조를 찾으면 학습이 쉬워진다

# Autoencoder
입력을 압축했다가 다시 원래 입력으로 복원하도록 학습하는 신경망

x-> Encoder -> z -> Decoder -> $
\hat{x}
$
- x: 원본입력
- z: 잠재 벡터
- $
\hat{x}
$ : 복원된 결과
## 구조
입력 x
→ Encoder
→ Bottleneck / Latent Vector z
→ Decoder
→ 복원 결과 x_hat

가운데의 차원이 가장 작은 부분을 Bottleneck이라고 함

Encoder는 정보를 압축하고 Decoder는 압축된 정보에서 원본을 복원한다
## 학습 목적
복원 오차를 최소화한다
$$
\mathcal{L}
=
\|x-\hat{x}\|^2
$$
이미지나 연속적인 값에는 MSE를 사용할 수 있다
$$
\text{MSE}
=
\frac{1}{d}
\sum_{j=1}^{d}(x_j-\hat{x}_j)^2
$$
입력과 복원결과가 최대한 같아지도록 Encoder와 Decoder를 함께 학습한다

## 특징과 한계
### 장점
- 라벨 없이 학습 가능
- 데이터 압축
- 차원 축소
- 특징 추출
- 이상 탐지
- 노이즈 제거
### 이상 탐지
정상 데이터만 Autoencoder로 학습했다고 하자

정상데이터는 잘 복원하지만 학습하지 않은 불량 데이터는 복원 오차가 커질 수 있음
$$
\|x-\hat{x}\|^2
$$
가 입계값보다 크면 이상데이터로 판단
## 한계
기본 Autoencoder는 잠재공간의 특정 지점만 학습한다

그래서 학습 데이터 사이의 빈 공간에서의 임의의 z를 뽑아 Decoder에 넣으면 이상한 결과가 나올 수 있음

=> Autoencoder는 복원은 잘하지만 잠재공간에서 아무 점이나 뽑아도 자연스러운 데이터를 생성한다고 보장하기 어렵다

=> 이 문제 해결 위해 VAE 등장
# VAE
Variational Autoencoder

일반 Autoencoder는 입력하나를 잠재공간의 한 점으로 보냄

x->z

VAE는 입력을 잠재공한의 확률분포로 표현
$$
x\rightarrow \mathcal{N}(\mu,\sigma^2)
$$
즉 encoder가 하나의 z를 바로 출력하는 것이 아니라 
평균 $\mu$,
표준편차 $\sigma$ 를 출력
## 핵심 아이디어
### 1. 점이 아니라 분포로 표현
일반 AE: 이미지->잠재공간의 한 점

VAE: 이미지-> 잠재공간의 확률분포

그래서 특정한 점 하나만 복원하는게 아니라 주변 영역에서 샘플을 뽑아도 복원할 수 있도록 학습한다
### 2. 잠재분포를 표준정규분포에 가깝게 만들기
잠재공간의 분포들이 제각각 흩어지면 빈 공간이 생긴다

VAE는 각 분포를 표준정규분포에 가깝게 모든다

N(0.I)

그러면 잠재공간에서 임의의 점을 뽑다도 decoder가 자연스러운 데이터를 만들 가능성 커짐
## Reparameterization Trick
확률분포에서 직접 z를 샘플링하면 역전파가 어려움

그래서 다음처럼 바꿔서 계산한다
$$
z=\mu+\sigma\odot\epsilon
$$
$$
\epsilon\sim\mathcal{N}(0,I)
$$
1. Encoder가 $\mu,\sigma$를 출력
2. 표준정규분포에서 $\epsilon$을 샘플링
3. $z=\mu+\sigma\epsilon$ 계산
4. z를 Decoder에 입력

이렇게 하면 랜덤성은 $\epsilon$에 따로 분리되고, $\mu,\sigma$에 대해서는 역전파가 가능해진다.
## 손실함수
VAE는 두가지 목적을 동시에 가짐
1. Reconstruction Loss\
복원 결과가 입력과 같아야함
$$
\mathcal{L}_{rec}
$$
2. KL Divergence Loss\
잠재분포가 표준정규분포에서 너무 멀어지지 않도록 한다
$$
D_{KL}\big(q(z|x)\|p(z)\big)
$$
전체 손실은 보통:
$$
\mathcal{L}_{VAE}
=
\mathcal{L}_{rec}
+
D_{KL}
$$
### KL Eivergence의 의미
KL은 두 확률분포가 얼마나 다른지를 측정한다

VAE에서는 q(z|x)가 Encoder가 만든 분포이고 p(z)=N(0,I)
가 우리가 원하는 표준정규분포
-> KL손실은 Encoder의 분포를 표준정규분포 근처로 끌어당김
## AE와 VAE 비교
| 구분 | Autoencoder | VAE |
|---|---|---|
| 잠재 표현 | 한 점 | 확률분포 |
| 생성 | 불안정할 수 있음 | 새로운 샘플 생성 가능 |
| 잠재공간 | 빈 공간이 생길 수 있음 | 연속적이고 정돈됨 |
| 학습 손실 | 복원 오차 | 복원 오차 + KL |
| 주요 목적 | 압축·복원 | 확률적 생성 |

VAE를 한 문장으로 정리하면:
VAE는 잠재공간에 확률분포를 부여하고, 그 분포를 정규분포에 가깝게 만들어 잠재공간에서 새로운 데이터를 안정적으로 생성하는 모델이다.
# GAN
Generative Adversarial Network

두개의 네트워크가 경쟁함
- Generator G: 가짜 데이터를 만듦
- Discriminatior D: 진짜와 가짜를 구분함

구조:
Noise z
→ Generator
→ 가짜 데이터
→ Discriminator
→ 진짜인가? 가짜인가?
## Generator
랜덤 노이즈 z를 입력받아 가짜 이미지를 만든다

G(z)

목표는 Discriminator가 가짜를 진짜라고 판단하게 만드는 것
## Discriminator
이미지를 입력받아 진짜일 확률을 출력한다

$$
D(x)\in[0,1]
$$
- $D(x)\approx1$: 진짜라고 판단
- $D(x)\approx0$: 가짜라고 판단
## 학습방식
GAN은 두 단계로 학습한다
### 1. Discriminator학습
- 진짜 이미지:1
- Generator가 만든 가짜 이미지: 0

이렇게 구분하도록 학습한다
### 2. Generator학습
Generator가 만든 이미지를 Discriminator에게 보여준다

Discriminator가 진짜라고 판단하도록 Generator를 학습

=>\
D: 진짜와 가짜를 잘 구분하기\
G: D를 속일만큼 진짜 같은 데이터 만들기
## GAN의 Min-Max목적함수
$$
\min_G\max_D V(D,G)
$$
$$
V(D,G)
=
\mathbb{E}_{x\sim p_{data}}
[\log D(x)]
+
\mathbb{E}_{z\sim p(z)}
[\log(1-D(G(z)))]
$$
- Discriminator는 진짜는 1, 가짜는 0으로 맞히고 싶어함
- Generator는 가짜를 진짜로 속이고 싶어함
## GAN의 문제점
### 학습불안정
Generator와 discriminator가 동시에 학습되기 때문에 학습이 불안정해질 수 있다

한쪽이 너무 강해지면 다른 쪽의 학습 신호가 약해질 수 있음
### Mode Collapse
Generator가 다양한 데이터를 만들지 않고 특정한 종류의 데이터만 반복해서 만드는 문제. 예를 들어 숫자 0부터 9를 모두 생성해야하는데 Generator가 8만 계속 만드는 경우

이때 이미지 하나는 매우 그럴듯하지만 다양성이 부족하다

### 평가가 어려움
분류정확도처럼 단순한 기준이 없다

그래서 IS,FID 등을 사용한다
#### IS: Inception Score
생성된 이미지가
1. 개별적으로는 분명한 클래스에 속하고
2. 전체적으로는 다양한 클래스에 분포하는지

평가한다

값이 높을수록 일반적으로 좋음
#### FID: Fréchet Inception Distance
실제 이미지 분포와 생성 이미지 분포가 얼마나 가까운지 측정
$$
FID
=
\|\mu_r-\mu_g\|^2
+
\text{Tr}
\left(
\Sigma_r+\Sigma_g
-
2(\Sigma_r\Sigma_g)^{1/2}
\right)
$$
- 실제 데이터 분포: r
- 생성 데이터 분포: g

=> IS는 높을수록 좋고, FID는 낮을 수록 좋음
## GAN과 VAE비교
| 구분 | VAE | GAN |
|---|---|---|
| 구조 | Encoder + Decoder | Generator + Discriminator |
| 학습 방식 | 복원 + KL 정규화 | 적대적 경쟁 |
| 이미지 품질 | 다소 흐릴 수 있음 | 선명함 |
| 학습 안정성 | 비교적 안정적 | 불안정할 수 있음 |
| 다양성 | 비교적 좋음 | Mode Collapse 가능 |
| 핵심 문제 | Blur | 학습 불안정 |

간단히
- VAE: 안정적인 생성, 다소 흐린 결과
- GAN: 선명한 생성, 학습이 불안정
# Diffusion
1. 이미지에 조금씩 노이즈를 추가해 완전한 노이즈로 만듦
2. 신경망이 노이즈를 조금씩 제거하도록 학습
3. 순수한 노이즈에서 시작해 이미지를 복원
```
깨끗한 이미지
→ 노이즈 추가
→ 완전한 노이즈

완전한 노이즈
→ 노이즈 제거
→ 생성 이미지
```
- AE: 압축했다가 복원
- VAE: 확률적 잠재공간에서 생성
- GAN: Generator와 Discriminator의 경쟁
- Diffusion: 노이즈를 단계적으로 제거