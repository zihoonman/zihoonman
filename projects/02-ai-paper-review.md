# PNU AID | 인공지능 논문 리딩·리뷰 스터디

**활동 기간:** 2024년 9월–11월 중심  
**관련 개인 정리:** 2025년 3월까지 업데이트  
**주요 분야:** Deep Learning, Computer Vision, NLP, Object Detection, Generative Models

## 활동 개요

PNU AID 스터디에서 인공지능 분야의 주요 논문을 함께 읽고, 모델이 해결하려는 문제와 핵심 구조를 정리했습니다. 논문에서 제안한 아이디어를 구현 관점의 개념과 연결하며 딥러닝 아키텍처 전반에 대한 이해를 넓혔습니다.

[스터디 GitHub 저장소](https://github.com/zihoonman/PNUAID_AI_PaperReview_Study)

## 스터디에서 다룬 논문

| 논문 | 분야 | 핵심 개념 |
|---|---|---|
| Deep Residual Learning for Image Recognition (ResNet) | Computer Vision | Residual Connection, 깊은 신경망 학습 |
| Attention Is All You Need (Transformer) | NLP | Self-Attention, Attention 기반 시퀀스 모델 |
| Densely Connected Convolutional Networks (DenseNet) | Computer Vision | Dense Connection, Feature Reuse, Gradient Flow |
| Generative Adversarial Nets (GAN) | Generative Model | Generator와 Discriminator의 적대적 학습 |
| Faster R-CNN | Object Detection | Region Proposal Network, 2-stage Detection |
| SupCon-MPL-DP | Deepfake Detection | Supervised Contrastive Learning, Meta Pseudo Labels |

## 개인 학습 심화: DenseNet

DenseNet 논문을 별도로 정리하며 네트워크 연결 구조와 특징 재사용 방식에 집중했습니다.

- **Dense Block:** 각 층이 앞선 층들의 출력을 함께 입력으로 받는 연결 구조
- **Feature Reuse:** 이전 층에서 추출한 특징을 후속 층에서 재사용
- **Growth Rate:** 각 층이 새로 생성하는 특징 맵의 수
- **Transition Layer:** 1×1 convolution과 pooling을 이용한 차원 조정
- **ResNet과 비교:** ResNet은 residual addition을, DenseNet은 feature concatenation을 활용
- **설계상 고려:** 정보·gradient 전달의 이점과 메모리 사용량 사이의 trade-off

## 학습 결과

- 다양한 딥러닝 아키텍처가 해결하는 문제와 구조적 차이를 비교
- 논문에 등장하는 핵심 개념을 개인 학습 노트로 재구성
- DenseNet 구조를 ResNet과 비교해 설명하는 정리 자료 작성
- 공동 스터디 자료 및 논문별 발표 자료를 저장소에서 관리

## 참고 논문
- [ResNet (2015)](https://arxiv.org/abs/1512.03385)
- [Transformer (2017)](https://arxiv.org/abs/1706.03762)
- [DenseNet (2016)](https://arxiv.org/abs/1608.06993)
- [GAN (2014)](https://arxiv.org/abs/1406.2661)
- [Faster R-CNN (2015)](https://arxiv.org/abs/1506.01497)

## 각주 및 확인 사항

[1] 논문 목록은 스터디 저장소와 개인 학습 기록을 바탕으로 정리했습니다. 스터디에서 다룬 논문 전체를 개인이 단독 연구하거나 모두 직접 발표했다는 의미는 아닙니다.

[2] DenseNet 개인 정리 자료는 확인했습니다. 개별 논문의 발표 담당 여부, 발표 횟수 및 저장소 내 개인 코드 기여량은 Git 기록과 발표 자료를 추가 대조해야 합니다.
