---
title: PARROT Lv.2 ML · Data Analysis Study
title_ko: PARROT Lv.2 ML·데이터분석 스터디 — Store Sales 시계열 예측
subtitle: From a Kaggle time-series forecast to a real public-data agent
slug: parrot-lv2-study
year: 2026
period: 2026-2
role: Study member (1조) · 바당패스 data analysis & frontend
team: 5
tools: Python, pandas, LightGBM, XGBoost, CatBoost, Holt-Winters
summary: PARROT Lv.2 ML·데이터분석 스터디 1조에서 Kaggle Store Sales 시계열 예측(LightGBM, RMSLE 0.396)을 풀고, 같은 팀으로 제주 AI Agent 공모전에 나가 바당패스를 만든 과정.
order: 7
cover: cover.jpg
hero: false
info:
  - Study | PARROT Lv.2 ML·데이터분석 스터디 1조 (5명)
  - Topic 1 | Kaggle "Store Sales — Time Series Forecasting"
  - Topic 2 | 제주 AI·빅데이터 활용 AI Agent 개발 챌린지 — 바당패스
links:
  - 최종 발표자료 PDF | 최종 발표자료.pdf
  - 바당패스 작업 페이지 | https://juehee.github.io/works/parrot-jeju-agent/
  - Kaggle competition | https://www.kaggle.com/competitions/store-sales-time-series-forecasting
---

## Overview

PARROT의 **Lv.2 ML·데이터분석 스터디**에서 1조 다섯 명이 한 학기 동안 시계열 데이터를 공부한 기록입니다. 먼저 Kaggle의 **Store Sales** 대회로 시계열 예측의 기본 흐름(데이터 정제 → 검증 구간 분리 → 고전·현대 모델 비교 → 제출)을 익혔고, 같은 팀 그대로 **제주 AI·빅데이터 활용 AI Agent 개발 챌린지**에 나가 실제 공공데이터로 **바당패스**를 만들었습니다. 최종 발표는 이 두 프로젝트를 이어서 정리했습니다.

![스터디 1조 — 함께 모여 작업하던 모습](study-team.jpg "medium")

## 1. Store Sales — 문제

- Kaggle "Store Sales — Time Series Forecasting" 대회
- 에콰도르 마트 체인의 판매 기록 — **매장 54곳 × 상품군 33개**
- 2013.1.1~2017.8.15 데이터로 **다음 16일(8.16~8.31)의 판매량**을 예측
- 예측할 값은 총 **28,512개**(54 × 33 × 16), 평가 지표는 **RMSLE**(낮을수록 정확)

![Store Sales 주제](slide-topic.jpg "medium")

## 2. 데이터 분석

- **요일 효과** — 토요일 거래 수(1,953)가 목요일(1,550)보다 26% 많아, 요일을 예측 변수로 넣었습니다.
- **판매량 0의 의미** — 판매량이 0인 행 약 94만 개 중 실제로 안 팔린 것은 31.6%뿐이었습니다. 나머지 68%는 **미기록(36.0%) · 개점 전(23.6%) · 미취급(8.7%)** 이라, 이 행들은 "안 팔렸다"로 학습하지 않도록 제외했습니다.

0이라는 같은 숫자도 이유에 따라 전혀 다른 의미라는 점을 여기서 처음 체감했고, 이 원칙은 뒤의 바당패스에서 거래가 없는 날을 0원으로 채우지 않고 "근거가 부족하다"로 처리하는 데로 이어졌습니다.

![요일별 거래 수와 판매량이 0인 이유](slide-eda.jpg)

## 3. 모델 비교

마지막 16일(7.31~8.15)을 검증용으로 떼어 두고 같은 기준(RMSLE)으로 비교했습니다. 고전 모델은 매장·상품 조합마다 따로 예측하고, 현대 모델은 **1,782개 조합을 한 번에** 학습했습니다.

| 구분 | 모델 | 검증 RMSLE |
| --- | --- | --- |
| 고전 | Seasonal Naive | 0.617 |
| 고전 | Croston | 0.540 |
| 고전 | 28일 이동평균 | 0.538 |
| 고전 | 단순 지수평활 | 0.504 |
| 고전 | Holt-Winters | 0.482 |
| 현대 | CatBoost | 0.415 |
| 현대 | XGBoost | 0.398 |
| 현대 | **LightGBM** | **0.396** |

**LightGBM이 0.396으로 가장 정확**했고, 고전 모델 중 가장 좋았던 Holt-Winters(0.482)보다 오차가 18% 줄었습니다.

![고전 모델과 현대 모델의 검증 RMSLE 비교](slide-models.jpg)

## 4. 결과 및 제출

LightGBM의 변수 중요도를 보니 **7일 평균 판매량(60.8%) · 21일 전 판매량(17.5%) · 28일 평균 판매량(12.8%)**, 지난 판매량에서 만든 변수 세 개가 전체의 91%를 차지했습니다. 검증 오차가 가장 낮은 LightGBM으로 8.16~8.31의 판매량 28,512개를 예측해 Kaggle에 제출했습니다.

![LightGBM 변수 중요도](slide-result.jpg)

## 5. 같은 팀으로 — 바당패스

스터디에서 익힌 시계열 예측을 실제 공공데이터와 실제 지원사업에 써 보자는 생각으로, 같은 다섯 명이 제주 AI Agent 공모전에 나갔습니다. 처음에는 소상공인 창업 진단, 빈집, 지하수 데이터를 검토했지만 데이터가 오래됐거나 다른 팀과 겹칠 수 있어, 2026년 10월까지 최신 데이터가 있는 **가락시장 일별 거래 데이터(27,797행)** 로 **농산물 물류비 지원 예측**을 주제로 정했습니다.

월평균 가격이 손익분기점 이하인 달에 해상운송비 50%를 지원하는 제도인데, 달이 끝나야 결과를 알 수 있어서 **월중에 미리 알려 주는 Agent**를 만들었습니다. 거래된 날은 실제 가격을 그대로 쓰고 남은 거래일만 최근 28거래일의 지수가중평균으로 채워 월평균을 추정하고, 숫자는 전부 분석 엔진이 계산하며 Agent는 결과를 쉬운 문장과 카드로 설명만 합니다. 2025/26 시즌 실제 공고와 비교하면 판정한 10건 중 9건이 일치했습니다.

![바당패스 — 주제 선정](slide-badang-topic.jpg)
![바당패스 — Agent 구조와 분석 엔진 계산 방식](slide-badang-agent.jpg)

![바당패스 결과물 — 홈 화면, 채팅 화면, 실제 공고와 비교](slide-badang-result.jpg)

자세한 데이터 정제, 모델 검증, 제가 맡은 대시보드 UI는 **바당패스 작업 페이지**에 정리했습니다.

## Learnings

Store Sales에서 가장 중요한 변수는 결국 "최근 며칠의 판매량"이었습니다. 복잡한 모델보다 **시간 순서를 지키는 검증**과 **과거 값을 어떻게 요약하느냐**가 성능을 좌우한다는 것을 배웠고, 이 감각이 바당패스에서 최근 28거래일의 지수가중평균으로 남은 날을 채우는 단순하지만 설명 가능한 방식을 고르는 근거가 됐습니다.

또 하나는 **데이터의 빈칸을 읽는 법**입니다. 판매량 0의 68%가 "안 팔림"이 아니었던 것처럼, 숫자 하나에도 그 숫자가 생긴 이유가 있습니다. 스터디에서 연습한 분석을 같은 팀과 실제 공모전까지 이어 가 보면서, 정해진 문제를 푸는 것과 쓸 사람이 있는 문제를 직접 정의하고 푸는 것이 얼마나 다른지 경험한 한 학기였습니다.
