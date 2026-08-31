---
layout: post
title: "35. Paper Review: PosterCraft: Rethinking High-Quality Aesthetic Poster Generation in a Unified Framework@arXiv'2025"
# date: 2026-08-31 10:00:00 +0900
categories: review
tags: [Deep Learning, Text-to-Image, Dataset Construction, DPO, Poster Generation]
---
[Paper Link](https://arxiv.org/abs/2506.10741)

# Abstract
포스터 생성은 정확한 텍스트 렌더링, 추상적 예술 콘텐츠, 매력적인 레이아웃, 전체 스타일 조화라는 네 가지 난제를 동시에 요구하는 과제다. 기존 방법은 크게 두 갈래로 나뉘는데, 레이아웃 계획→텍스트 렌더링→배경 생성→후처리로 이어지는 Modular Pipeline은 모듈 간 정보 손실과 스타일 불일치를 낳고, LLM이 HTML/JSON 토큰으로 레이아웃을 직접 생성하는 VLM/LLM 기반 방식은 시각 품질의 상한선이 낮다는 한계를 가진다.

PosterCraft는 이 두 갈래의 한계를 모두 극복하기 위해, Foundation Model(Flux-dev)을 4단계 계단식 학습(Cascaded Training)으로 특화 학습시켜 텍스트·아트·레이아웃·스타일을 하나의 모델이 동시에 생성하는 End-to-End Unified Framework를 제안한다. 4단계는 각각 텍스트 렌더링 최적화, HQ 포스터 SFT, Aesthetic RL(DPO), VL 피드백 정제로 구성되며, 각 단계를 위해 완전 자동 파이프라인으로 구축한 대규모 특화 데이터셋 4종(Text-Render-2M, HQ-Poster-100K, Poster-Preference-100K, Poster-Reflect-120K)을 함께 제시한다.

# Introduction
포스터 생성이 왜 어려운 문제인지, 그리고 기존 Modular Pipeline과 VLM/LLM 기반 접근이 각각 어떤 한계에 부딪히는지를 정리했다.

![image](/images/PosterCraft review/PosterCraft review_3.png)
![image](/images/PosterCraft review/PosterCraft review_4.png)

# Proposed Methods
PosterCraft의 4단계 계단식 학습 파이프라인과, 각 단계를 지탱하는 데이터셋 구축 방법이다.

- **Stage 1**: 완전 자동 생성한 200만 규모의 Text-Render-2M으로 Flow Matching 기반 텍스트 렌더링을 최적화한다.
- **Stage 2**: 7단계 자동 필터링(MD5 중복 제거 → MLLM 품질 스코어 → Perceptual Hash → Gemini 캡션 → HPS 필터링 → OCR 마스크)으로 HQ-Poster-100K를 구축하고, 텍스트/배경 영역별 가중치를 달리하는 Region-aware Calibration으로 SFT를 진행한다. 텍스트 픽셀에는 낮은 가중치(Major 0.6, Minor 0.2)를, 배경에는 높은 가중치(1.0)를 줘서 일반 SFT에서 흔히 발생하는 텍스트 렌더링 능력의 catastrophic forgetting을 막는다.
- **Stage 3**: Stage 2 모델로 프롬프트당 5장씩 생성한 뒤 HPSv2 점수로 최고/최저 선호 페어를 구성하고, DPO로 Aesthetic-Text RL을 수행한다. Human Preference 신호를 학습에 직접 주입해 SFT만으로는 어려운 고차 미학(레이아웃 균형, 색감 조화, 타이포그래피 응집력)을 학습한다.
- **Stage 4**: Gemini로 레퍼런스 포스터를 고르고, 나머지 생성 결과와 비교해 얻은 텍스트 피드백으로 Poster-Reflect-120K를 구축한다. 학습 시에는 (worse_poster + text_feedback) 조건으로 학습하지만, 추론 시에는 참조 이미지 없이 텍스트 피드백만으로 생성을 가이드할 수 있게 설계했다.

![image](/images/PosterCraft review/PosterCraft review_5.png)
![image](/images/PosterCraft review/PosterCraft review_6.png)
![image](/images/PosterCraft review/PosterCraft review_7.png)
![image](/images/PosterCraft review/PosterCraft review_8.png)
![image](/images/PosterCraft review/PosterCraft review_9.png)
![image](/images/PosterCraft review/PosterCraft review_10.png)
![image](/images/PosterCraft review/PosterCraft review_11.png)
![image](/images/PosterCraft review/PosterCraft review_12.png)
![image](/images/PosterCraft review/PosterCraft review_13.png)
![image](/images/PosterCraft review/PosterCraft review_14.png)
![image](/images/PosterCraft review/PosterCraft review_15.png)
![image](/images/PosterCraft review/PosterCraft review_16.png)
![image](/images/PosterCraft review/PosterCraft review_17.png)

# Experiments
텍스트 렌더링 품질(OCR 기반)에서 PosterCraft는 오픈소스 SOTA인 Flux1.dev 대비 Recall/F-score/Accuracy를 모두 6%p 이상 끌어올렸고, 상용 SOTA인 Gemini 2.0-Flash와의 Recall 격차도 1.1%p까지 좁혔다. 20명의 포스터 디자이너를 대상으로 한 사용자 연구에서도 전체 오픈소스 모델을 능가하고 일부 상용 모델까지 앞섰다. Ablation에서는 4단계 모두가 필수적이며, 특히 Aesthetic RL(DPO) 단계를 제거하면 OCR 정확도는 소폭만 하락하는 반면 인간 선호도는 큰 폭으로 떨어져, 텍스트 정확도와 별개로 미학이 최적화되고 있음을 보여줬다.

![image](/images/PosterCraft review/PosterCraft review_18.png)
![image](/images/PosterCraft review/PosterCraft review_19.png)
![image](/images/PosterCraft review/PosterCraft review_20.png)
![image](/images/PosterCraft review/PosterCraft review_21.png)

# Conclusion and Review
* 모듈 분리 없이 텍스트·아트·레이아웃·스타일을 한 번에 생성하는 End-to-End Unified Framework 제안
* 4단계 계단식 학습으로 Foundation Model(Flux-dev)의 잠재력을 단계별로 특화 해방
* Text-Render-2M/HQ-Poster-100K/Poster-Preference-100K/Poster-Reflect-120K, 4종의 대규모 데이터셋을 전부 완전 자동 파이프라인으로 구축해 스케일링 가능성을 확보
* SFT로 스타일을, DPO로 인간 선호도를, VL 피드백으로 시맨틱 정합성을 순차적으로 넣는 구조가 인상적이었다. 특히 Region-aware Calibration처럼 텍스트/배경 영역별로 loss 가중치를 다르게 줘서 catastrophic forgetting을 막는 설계는, 서로 다른 목표(텍스트 정확도 vs 미학)가 하나의 loss 안에서 충돌할 때 이를 영역별로 분리해 완화한다는 점에서 참고할 만하다
* 다만 4단계 학습 비용이 높고, 비라틴 문자(한국어 등) 포스터에 대한 평가가 없다는 점, HPSv2 자체가 영어 중심 선호도 모델이라는 점은 실제 다국어 환경에 적용할 때 짚어봐야 할 한계로 보인다

