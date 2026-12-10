# 인공지능 논문 리딩·리뷰 스터디

> PNU AID · 2024년 하반기부터 이어진 논문 학습 기록

## 개요

인공지능 논문을 함께 읽고 핵심 아이디어와 모델 구조를 정리하는 스터디 활동이다. 컴퓨터 비전, 자연어 처리, 생성 모델 및 객체 탐지 분야의 대표 논문을 학습했다.

- 개인 Notion 포트폴리오 기록 기간: 2024년 9월–11월
- 관련 논문 정리 페이지: DenseNet 관련 기록이 2025년 3월까지 업데이트됨
- GitHub: [PNUAID_AI_PaperReview_Study](https://github.com/zihoonman/PNUAID_AI_PaperReview_Study)

## 스터디에서 다룬 논문

| 논문 | 분야 | 주요 학습 주제 |
|---|---|---|
| Deep Residual Learning for Image Recognition (ResNet) | 컴퓨터 비전 | Residual connection, 깊은 신경망 학습 |
| Attention Is All You Need (Transformer) | 자연어 처리 | Self-attention, attention 기반 시퀀스 모델 |
| Densely Connected Convolutional Networks (DenseNet) | 컴퓨터 비전 | Dense connection, feature reuse, gradient flow |
| Generative Adversarial Nets (GAN) | 생성 모델 | Generator와 Discriminator의 적대적 학습 |
| Faster R-CNN | 객체 탐지 | Region Proposal Network와 2-stage detection |
| SupCon-MPL-DP | 딥페이크 탐지 | Supervised contrastive learning 및 meta pseudo labels |

위 목록은 스터디 저장소의 발표 논문 목록과 개인 학습 기록을 바탕으로 작성했다. 발표자 표기가 있는 논문도 있으므로 모든 논문을 본인이 발표하거나 단독 연구한 것으로 의미하지 않는다.

## 개인 학습 기록: DenseNet

Notion에 남긴 DenseNet 논문 정리에서 다음 내용을 다뤘다.

- Dense Block: 각 층이 앞선 모든 층의 출력을 입력으로 받는 구조
- Feature reuse: 앞선 층에서 추출한 특징을 후속 층에서 재사용
- Growth rate: 각 층에서 새로 생성하는 특징 맵 수
- Transition layer: 1×1 convolution과 pooling을 이용한 차원 조정
- ResNet과 DenseNet의 연결 방식 비교
  - ResNet: residual addition
  - DenseNet: feature concatenation
- 깊은 네트워크에서의 정보·gradient 전달과 메모리 사용량 간 trade-off

## 학습 성과 및 산출물

- 논문 발표 및 리뷰를 위한 공동 저장소 유지
- 논문별 PDF 및 학습 자료 정리
- DenseNet의 핵심 구조와 ResNet과의 차이를 설명하는 개인 정리 문서 작성
- 모델 구조를 논문 관점에서 이해하고 구현 관점의 개념과 연결

## 기술적 관심 분야

Deep Learning architectures, Computer Vision, Natural Language Processing, Object Detection, Generative Models, Contrastive Learning.

## 참고 링크
- [스터디 GitHub 저장소](https://github.com/zihoonman/PNUAID_AI_PaperReview_Study)
- [ResNet 논문](https://arxiv.org/abs/1512.03385)
- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
- [DenseNet 논문](https://arxiv.org/abs/1608.06993)
- [GAN 논문](https://arxiv.org/abs/1406.2661)
- [Faster R-CNN 논문](https://arxiv.org/abs/1506.01497)

## 기록 범위

스터디 저장소의 멤버 목록과 논문 목록, 개인 Notion 정리 내용을 구분해 기술했다. 개인별 발표 논문이나 코드 기여는 Git 기록 및 발표 자료를 추가 확인한 뒤 보완한다.
