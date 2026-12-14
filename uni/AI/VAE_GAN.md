# 판별 모델과 생성 모델의 차이
판별모델
- 입력: 이미지
- 출력: 클래스, 박스, 마스크
- 목표: 입력이 어떤 것인지 맞히기

생성 모델
- 입력: 랜덤 노이즈 z
- 출력: 학습 데이터와 비슷한 새로운 이미지
- 목표: 데이터의 분포를 학습해 새로운 샘플 만들기
# 바닐라 오토인코더
오토인코더는 두 부분으로 구성된다
$$
x \rightarrow \text{Encoder} \rightarrow z \rightarrow \text{Decoder} \rightarrow \hat{x}
$$
- Encoder: 이미지를 잠재벡터 z로 압축
- Decoder: z에서 원래 이미지 $\hat{x}$를 복원

학습 목표는 원본 x와 복원 이미지 $\hat{x}$가 비슷해지는 것
$$
L_{\text{reconstruction}} = ||x-\hat{x}||^2
$$
생성할때는 Encoder없이 Decoder만 사용

z->Decoder->새 이미지

하지만 바닐라 오토인코더의 문제는 잠재공간이 정돈되어 있지 않다는 점. 학습된 이미지에서 나온 z는 잘 작동하지만, 아무 랜덤 벡터나 넣으면 이상한 이미지가 나올 수 있음
# VAE: 생성에 적합한 오토인코더
VAE는 Encoder가 하나의 벡터가 아니라 평균과 분산을 출력하도록 한다
$$
q(z|x)=\mathcal{N}(\mu,\sigma^2)
$$
그 다음 랜덤 노이즈 $\epsilon$을 이용해 잠재벡터를 샘플링함
$$
z=\mu+\sigma\epsilon,\qquad \epsilon\sim\mathcal{N}(0,I)
$$
VAE의 손실:
$$
L_{\text{VAE}}
=
L_{\text{reconstruction}}
+
\beta L_{\text{KL}}
$$
- Reconstruction loss: 원본을 잘 복원하도록 함
- KL divergence: 잠재공간이 표준정규분포 N(0,I)에 가까원지도록 함

KL항 덕분에 잠재공간이 비교적 매끄럽게 정리된다. 그래서 랜덤한 z를 Decoder에 넣어도 이미지가 나올 가능성이 높아짐

다만 $\beta$를 너무 크게 하면 잠재공간은 정돈되지만 복원 이미지가 흐려질 수 있음
# GAN
## 기본구조
GAN에는 두개의 독립적인 네트워크가 있음
### Generator G
랜덤 노이즈를 이미지로 바꿈
$$
z \rightarrow G(z)=x_{\text{fake}}
$$
### Discriminator D
입력 이미지가 진짜인지 가짜인지 판단

D(x)->real probability
- 실제 이미지: D(x)가 1에 가깝게
- 생성 이미지: D(G(z))가 0에 가깝게

- Generator = 위조범
- Discriminator = 경찰

Generator는 경찰을 속이려하고 Discriminator는 진짜와 가짜를 구별하려고함
## 학습과정
### Discriminator학습
실제 이미지는1, 생성 이미지는 0으로 학습
$$
L_D
=
-\left[
\log D(x)
+
\log(1-D(G(z)))
\right]
$$
즉 Discriminator는 다음을 잘하도록 학습
- 진짜 이미지를 진짜라고 판단
- 가짜 이미지를 가짜라고 판단
### Generator학습
Generator는 생성 이미지를 Discriminator가 진짜라고 판단하도록 학습한다
$$
L_G=-\log D(G(z))
$$
따라서 Generator의 목표는 단순히 예쁜 이미지를 만드는 것이 아니라 Discriminator를 속일 수 있는 이미지를 만드는것

학습이 끝나면 Discriminator는 버리고 Generator만사용

z->G(z)
## GAN의 이상적인 상태
처음에는 Generator가 엉성한 이미지를 만듦
1. Generator가 이상한 이미지를 생성
2. Discriminator가 쉽게 가짜라고 판별
3. generator가 discriminator의 판단기준을 학습
4. 더 진짜같은 이미지 생성
5. 반복하면서 실제 데이터 분포에 가까워짐

이상적인 경우에는 생성 데이터분포 $p_g$가 실제 데이터 분포 $p_{\text{data}}$와 같아짐

이때는 discriminator가 진짜와 가짜를 구분할 수 없으므로 모든 이미지에 대히 약 0.5를 출력하게 됨

이것을 게임이론 관점에서는 두 모델이 균형에 도달했다고 설명할 수 있음
## GAN이 어려운 이유
GAN의 핵심 문제는 두 네트워크의 균형을 맞추기 어렵다는 것
### Discriminator가 너무 강한 경우
Discriminator가 가짜를 항상 정확하게 맞히면 Generator가 학습할 신호를 받기 어려움

쉽게 말해 '무엇이 틀렸는지'에 대한 유용한 정보가 사라짐
### Discriminator가 너무 약한 경우
Generator가 충분히 좋은 이미지를 만들지 않았는데도 Discriminator가 제대로 판단하지 못함. 그러면 generator가 엉뚱한 방향으로 학습할 수 있음
### Mode collapse
Generator가 여러종류의 이미지를 만들어야하는데 특정종류만 반복해서 만드는 현상

예를 들어 Fashion-MNIST에 10개 클래스가 있어도 Generator가 신발 이미지만 계속 만들 수 있음

겉보기에는 그럴듯하지만 다양성이 낮은 상태

## JS divergence와 WGAN
기본 GAN은 실제 분포와 생성분포 사이의 차이를 JS divergence와 관련된 방식으로 측정함

문제는 두 분포가 서로 겹치지 않을때. 초기 Generator는 실제 데이터와 전혀 다른 이미지를 만들기 때문에 두 분포가 거의 겹치지 않을 수 있음

그럼 Discriminator는 너무 쉽게 진짜와 가짜를 구분하고 Generator는 좋은 gradient를 받지 못함

WGAN은 이 문제를 완화하기 위해 Wasserstein distance를 사용

핵심 차이
| 기본 GAN | WGAN |
|---|---|
| Discriminator | Critic |
| 진짜/가짜 확률 출력 | 점수 출력 |
| JS divergence 관련 | Wasserstein distance |
| 학습이 불안정할 수 있음 | 더 부드러운 학습 신호 |
| mode collapse 가능 | 완화 가능하지만 완전히 해결하지는 않음 |

WGAN의 목적은 단순히 진짜냐 가짜냐를 맞히는 것이아니라 두 분포가 얼마나 떨어져있는지 더 연속적인 점수로 평가하는것
# 평가 지표
생성 모델에는 분류처럼 명확한 정답라벨이 없기때문에 평가가 어렵다
## 확신도
생성이미지를 Fashion-MNIST 분류기에 넣었을때 분류기가 특정 클래스를 얼마나 확신하는지 봄
- 높을수록 이미지 형태가 명확할 가능성이 있음
- 단 이미지 품질을 직접 측정하는것은 아님
## 다양성
생성된 이미지들의 예측 클래스 분포가 얼마나 다양한지 봄
- 여러 클래스가 골고루 나오면 다양성 높음
- 한 클래스만 반복되면 mode collapse가능성
# 비교
| 모델 | 생성 방식 | 장점 | 한계 |
|---|---|---|---|
| 바닐라 AE | 잠재벡터를 Decoder로 복원 | 구조가 단순함 | 랜덤 생성에 약함 |
| VAE | 정규화된 잠재공간에서 샘플링 | 안정적인 잠재공간 | 이미지가 흐릴 수 있음 |
| GAN | Generator와 Discriminator의 경쟁 | 선명한 이미지, 빠른 생성 | 학습 불안정, mode collapse |
| Diffusion | 노이즈를 여러 단계에 걸쳐 제거 | 높은 품질과 안정성 | 생성 시간이 오래 걸림 |

Diffusion은 GAN처럼 한 번에 이미지를 만들기보다, 완전한 노이즈에서 시작해 여러 단계에 걸쳐 조금씩 노이즈를 제거하는 방식