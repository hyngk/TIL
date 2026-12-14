논문 Dhariwal, P., & Nichol, A. (2021). Diffusion Models Beat GANs on Image Synthesis. NeurIPS 
2021. 요약

무엇을 개선해서 GAN을 이겼는가

"Diffusion 모델은 원래 품질은 좋았지만 GAN보다 느리고 성능이 낮았는데 U-Net 구조를 개선하고 classifier guidance를 추가해 GAN보다 좋은 품질과 더 넓은 다양성을 달성했다"

# 논문이 해결하려는 문제
당시 GAN은 이미지가 선명하고 생성품질이 좋았음. 반면 diffusion은 학습은 안정적이지만 생성 과정에서 여러 단계를 거쳐야 해서 느리고 GAN보다 결과가 낮다고 여겨짐

저자들은 그 차이가 두가지 때문이라고 봄
1. GAN의 네트워크 구조는 오랫동안 많이 개선되어 있엇다
2. GAN은 다양성을 줄이는 대신 더 선명한 이미지를 만드는 방식으로 성능을 높일 수 있었다

그래서 저자들은 diffusion에 다음 두 가지를 적용함
- 더 좋은 U-Net구조
- classifier guidance
# 1. Introduction
"Diffusion모델도 GAN처럼 선명한 이미지를 만들면서 GAN보다 다양한 이미지를 만들 수 있는가?"
- ImageNet 128×128에서 FID 2.97
- ImageNet 256×256에서 FID 4.59
- ImageNet 512×512에서 FID 7.72
- 25번의 denoising step만 사용해도 BigGAN과 비슷한 성능

-> Diffusion이 무조건 GAN보다 모든 면에서 좋다는 뜻은 아니고 '이미지 품질을 유지하면서 GAN보다 데이터 분포를 더 넓게 표현했다'는게 핵심
# 2. Background
## Diffusion은 무엇을 하는가?
diffusion은 두 과정을 사용함
### forward process
원본이미지에 노이즈를 조금씩 추가함
$$
x_0 \rightarrow x_1 \rightarrow x_2 \rightarrow \cdots \rightarrow x_T
$$
결국 $x_T$는 거의 완전한 Gaussian noise가 됨
### reverse process
학습된 모델이 반대로 노이즈를 제거함
$$
x_T \rightarrow x_{T-1} \rightarrow \cdots \rightarrow x_0
$$
모델은 이미지 자체를 직접 예측하는 것이 아니라 현재 이미지에 섞여 있는 노이즈 $\epsilon$을 예측한다
$$
\epsilon_\theta(x_t,t)
$$
학습 손실은 단순한 평균제곱오차이다
$$
||\epsilon_\theta(x_t,t)-\epsilon||^2
$$
- 정답: 실제로 넣었던 노이즈
- 출력: 모델이 예측한 노이즈
### DDPM
DDPM은 매 단계마다 노이즈를 제거하면서 이미지를 생성한다
### DDIM
DDIM은 일부 단계를 건너뛰어 더 빠르게 생성한다. 이 논문은 적은 step에서도 품질이 유지되도록 reverse process의 variance와 sampling방법을 개선한다
### 평가지표
- FID: 생성 이미지 분포와 실제 이미지 분포의 거리. 낮을 수록 좋음
- sFID: 공간 구조까지 고려한 FID. 낮을 수록 좋음
- Precision: 생성 이미지가 실제 이미지 분포안에 얼마나 잘 들어가는가. 품질과 관련
- Recall: 실제 데이터 분포를 얼마나 넓게 커버하는가. 다양성과 관련

GAN은 일부 종류의 매우 선명한 이미지만 만들면 Precision은 높을 수 있지만 데이터의 다양한 형태를 놓칠 수 있다. Diffusion은 Precision이 조금 낮더라도 Recall이 높아 더 다양한 샘플을 만들 수 있다
# 3. Architecture Improvements
Diffusion모델의 U-Net 구조를 어떻게 바꾸면 이미지 품질이 좋아지는가?

저자들은 여러 구조를 하나씩 바꿔 보는 ablation study를 함
## 변경 1: 모델을 더 깊게 만들기
모델의 폭을 줄이는 대신 층을 더 깊게 만들었다

하지만 깊이를 늘리면 성능은 좋아져도 학습 시간이 길어졌다. 그래서 최종 구조에서는 깊이를 무작정 늘리지 않았다
## 변경 2: Attention head 수 증가
Attention head를 늘리면 여러 종류의 관계를 동시에 볼 수 있다

논문은 head 수를 늘렸을때 FID가 개선되는 것을 확인했음
## 변경 3: 여러 해상도에서 Attention 사용
기존에는 특정 해상도에서만 attention을 적용했지만 32x32, 16x16, 8x8 등 여러 해상도에서 attention을 적용했음

이렇게하면 큰 구조, 중간 구조, 세부 구조를 함께 고려할 수 있음
## 변경 4: BigGAN 방식의 upsampling/downsampling
U-Net의 크기를 줄이고 키우는 과정에 BigGAN의 residual block방식을 사용했다

## 변경 5: Adaptive Group Normalization
클래스나 timestep 정보를 normalization layer에 반영하는 방식

단순히 이미지를 처리하는게 아니라 현재 몇 번째 diffusion step인지, 어떤 클래스 이미지를 만들고 있는지를 각 residual block이 활용하게 함
## 결론
저자들은 diffusion이 기본적으로 나쁜 모델이라서 GAN에 진것이 아니라 U-Net 구조가 충분히 개선되지 않았기 때문에 성능이 낮았던 것이라고 주장함
# 4. Classifier Guidance
diffusion 모델이 이미지를 생성할때 별도의 classifier를 사용해 생성 방향을 조절한다
## 기본 아이디어
예를 들어 '강아지'이미지를 생성한다고 하자

현재 이미지가 $x_t$일때 classifier가 이 이미지가 강아지일 확률이 얼마나 되는가 를 계산한다

그러면 classifier의 gradient를 이용해 강아지일 확률이 높아지는 방향으로 이미지를 조금 이동시킬 수 있다
$$
\nabla_{x_t}\log p(y|x_t)
$$
여기서 y는 원하는 클래스
- diffusion 모델: 이미지를 자연스럽게 만드는 역할
- classifier: 원하는 클래스에 가까워지도록 방향을 알려주는 역할
## Guidance scale
classifier gradient에 s라는 크기를 곱함
- s 작음: 다양한 이미지 생성, 조건 반영 약함
- s 큼: 원하는 클래스에 더 정확히 맞음, 다양성 감소

-> fidelity-diversity trade-off
### Table 4 해석
ImageNet 256×256에서 conditional diffusion에 guidance를 적용한 결과
- guidance 없음: FID 10.94, Precision 0.69, Recall 0.63
- guidance scale 1.0: FID 4.59, Precision 0.82, Recall 0.52
- guidance scale 10.0: FID 9.11, Precision 0.88, Recall 0.32

해석
- guidance scale 1.0: 품질과 다양성의 균형이 좋음
- guidance scale 10.0: 원하는 클래스에는 더 정확하지만 다양성이 크게 감소
- 따라서 guidance를 무조건 크게 하는 것이 좋은 것은 아님

guidance가 precision을 높이는 대신 recall을 낮춘다고 설명. 즉 더 선명하고 조건에 맞는 이미지를 만들지만 데이터 분포의 일부만 만들게 됨
# 5. Results
GAN과 비교
## ImageNet 256×256 비교
Table 5의 대표적인 결과
| 모델 | FID | Precision | Recall |
|---|---:|---:|---:|
| BigGAN-deep | 6.95 | 0.87 | 0.28 |
| ADM | 10.94 | 0.69 | 0.63 |
| ADM-G | 4.59 | 0.82 | 0.52 |
| ADM-G, 25 steps | 5.44 | 0.81 | 0.49 |

- ADM: 저자들이 개선한 diffusion 모델
- ADM-G: ADM에 classifier guidance를 추가한 모델
### 이 표를 어떻게 읽어야하는가
BigGAN은 precision이 0.87로 높음

즉 생성한 개별 이미지가 선명하고 실제처럼 보이는 능력은 좋음

하지만 recall은 0.28로 낮음

즉 imageNet의 다양한 이미지 분포를 충분히 커버하지 못함

ADM-G는:
- FID: 6.95 → 4.59로 개선
- Recall: 0.28 → 0.52로 증가
- Precision: 0.87 → 0.82로 약간 감소

따라서 ADM-G는 BigGAN보다 개별 이미지의 최고 선명도는 약간 낮을 수 있지만, 더 다양한 이미지를 생성
## ImageNet 512×512
512×512에서는:
- BigGAN-deep FID: 8.43
- ADM-G FID: 7.72

Diffusion 모델이 더 낮은 FID를 얻었음

또한 Recall도:
- BigGAN-deep: 0.29
- ADM-G: 0.42

로 Diffusion이 더 높음

논문의 figure 6에서는 diffusion모델이 bigGAN보다 더 다양한 이미지 형태를 생성한다고 설명. 예를 들어 서로 다른 방향의 물체나 기존 GAN이 잘 만들지 못한 형태가 나타남

이 논문의 결론 => GAN은 특정한 고품질 이미지를 빠르게 생성하는데 강하지만 데이터 분포의 다양한 형태를 놓칠 수 있다. Diffusion은 더 느리지만 구조 개선과 guidance를 통해 품질과 다양성을 동시에 높일 수 있다

이 논문은 Diffusion 모델이 GAN보다 이미지 생성 성능이 낮다는 당시의 인식을 개선하기 위해, U-Net 구조를 체계적으로 수정하고 classifier guidance를 제안하였다. 구조 개선에서는 attention을 여러 해상도에 적용하고, BigGAN의 residual up/downsampling과 adaptive group normalization을 도입하여 FID를 낮췄다. Classifier guidance는 생성 중 classifier의 gradient를 이용해 원하는 클래스 방향으로 이미지를 유도하는 방법이다. Guidance scale을 높이면 Precision과 Inception Score는 좋아지지만 Recall, 즉 다양성은 감소한다. 최종적으로 개선된 Diffusion 모델은 ImageNet에서 BigGAN보다 낮은 FID와 높은 Recall을 달성하여, 비슷한 품질을 유지하면서 더 넓은 데이터 분포를 표현할 수 있음을 보였다.