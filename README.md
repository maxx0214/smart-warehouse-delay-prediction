# 스마트 창고 출고 지연 예측 AI 경진대회

데이콘 **스마트 창고 출고 지연 예측 AI 경진대회** 참가를 위해 진행한 실험 기록과 최종 모델링 결과를 정리한 저장소입니다.

본 프로젝트의 목표는 스마트 물류창고 운영 스냅샷 데이터를 바탕으로, **현재 시점 이후 30분간 평균 출고 지연 시간(`avg_delay_minutes_next_30m`)**을 예측하는 것입니다.

---

## 1. 프로젝트 개요

스마트 창고에서는 다음과 같은 여러 운영 요인이 동시에 출고 지연에 영향을 줍니다.

- 최근 주문 유입량 증가
- 로봇 가동률 상승
- 배터리 평균 저하
- 충전 대기열 증가
- 통로 혼잡 및 교차 구간 병목
- 패킹 및 출차 구간의 후단 병목

이 프로젝트에서는 단순 베이스라인에서 출발해, 다음과 같은 방향으로 모델을 개선했습니다.

- `layout_info.csv` 결합
- ratio / interaction / pressure 피처 추가
- 시나리오 내부 lag / diff 피처 추가
- rolling mean / std 피처 추가
- LightGBM 튜닝
- 최종 앙상블 적용

---

## 2. 문제 정의

주어진 스마트 창고 운영 데이터(`train.csv`, `test.csv`, `layout_info.csv`)를 활용하여,  
각 시점에서 **향후 30분 평균 출고 지연 시간**을 예측합니다.

- **Target**: `avg_delay_minutes_next_30m`
- **Metric**: MAE (Mean Absolute Error)

---

## 3. 데이터 및 검증 전략

### 데이터 파일
- `train.csv`
- `test.csv`
- `layout_info.csv`

### 검증 전략
이 데이터는 `scenario_id` 단위의 시계열 구조를 가지므로, 일반 KFold 대신 아래 검증 방식을 사용했습니다.

- `KFold` → `GroupKFold(scenario_id)`

이를 통해 같은 시나리오의 서로 다른 시점이 train/valid에 동시에 섞이는 문제를 방지했습니다.

또한 명시적인 시간 컬럼이 없었기 때문에, 시나리오 내부 row 순서를 기준으로 `_seq_in_scenario`를 생성하여 lag / diff / rolling 피처를 구성했습니다.

---

## 4. 주요 데이터 해석

EDA 및 실험 과정에서 다음과 같은 특징을 확인했습니다.

- `order_inflow_15m`는 지연과 강한 양의 관계를 보임
- `congestion_score`가 높을수록 지연 증가
- `charge_queue_length`가 길수록 지연 증가
- `robot_utilization`이 높을수록 운영 여유도 감소
- `battery_mean`은 지연과 음의 관계를 보여, 배터리 상태가 핵심 선행지표임을 시사
- `layout_type`별 평균 지연 차이가 존재하며, 특히 `hub_spoke` 구조에서 평균 지연이 높게 나타남

### 타깃 분포 특징
`avg_delay_minutes_next_30m`는 우측 꼬리가 긴 분포를 보였습니다.

- 평균: 18.96
- 중앙값: 9.03
- 최대값: 715.86

즉, 대부분 샘플은 비교적 낮은 지연을 보이지만, 일부 샘플에서는 매우 큰 지연이 발생하는 구조였습니다.

---

## 5. 피처 엔지니어링 전략

### 5.1 레이아웃 정보 결합
`layout_info.csv`를 `layout_id` 기준으로 merge하여 창고 구조 정보를 반영했습니다.

### 5.2 ratio / interaction / pressure 피처
단일 원본 피처만으로는 병목 현상을 설명하기 어렵다고 판단하여, 다음과 같은 조합형 피처를 추가했습니다.

- 주문량 대비 로봇 수
- 혼잡도 × 주문량
- 배터리 관련 압박 지표
- 충전 / 패킹 압박 지표
- slot position 관련 피처

### 5.3 lag / diff 피처
시나리오 내부 순서를 기준으로 아래 시계열 피처를 추가했습니다.

- `lag1`
- `lag2`
- `diff1`

이를 통해 출고 지연이 현재 상태보다 **직전 상태의 변화와 누적 흐름**에 더 민감하다는 점을 확인했습니다.

### 5.4 rolling 피처
최근 3개 슬롯 기준으로 다음 피처를 추가했습니다.

- `roll3_mean`
- `roll3_std`

대상 컬럼:
- `order_inflow_15m`
- `battery_mean`
- `congestion_score`
- `charge_queue_length`
- `robot_utilization`
- `pack_utilization`
- `aisle_traffic_score`
- `outbound_truck_wait_min`
- `backorder_ratio`

이를 통해 지연은 순간값보다 **최근 몇 슬롯 동안의 평균 상태와 변동성**에 의해 더 잘 설명된다는 점을 확인했습니다.

---

## 6. 실험 결과

### 실험1
- `GroupKFold(scenario_id)`
- `layout_info.csv` merge
- LightGBM을 `objective='regression_l1'`, `eval_metric='l1'`로 변경

**OOF MAE = 9.4083**

---

### 실험2
- 실험1 +
- ratio / interaction / pressure / slot position 피처 추가

**OOF MAE = 9.22772**

---

### 실험3
- 실험2 +
- lag/diff 피처 추가 (`lag1`, `lag2`, `diff1`)

**OOF MAE = 9.0401**

---

### 실험4
- 실험3 +
- rolling mean/std 추가

**OOF MAE = 8.9964**

---

### 실험5
- 실험4 피처 그대로 사용
- `CatBoostRegressor` 적용

**CatBoost CV MAE = 9.00601**

→ CatBoost는 LightGBM 대비 소폭 열세

---

### 실험6
- 실험4 피처 그대로 유지
- LightGBM 하이퍼파라미터 튜닝

튜닝 내용:
- `n_estimators=5000`
- `learning_rate=0.02`
- `num_leaves=127`
- `min_child_samples=50`
- `subsample=0.8`
- `subsample_freq=1`
- `colsample_bytree=0.7`
- `reg_alpha=0.1`
- `reg_lambda=1.0`
- `early_stopping(150)`

**OOF MAE = 8.96096**

---

### 실험7
- 실험6 +
- 로그 타깃 변환 (`log1p`)

**OOF MAE = 8.9826**

→ 로그 변환은 오히려 성능 하락

---

### 실험8-1
- `roll3_mean`만 유지
- `roll3_std` 제거

**OOF MAE = 8.9867**

→ 변동성 정보도 유효함을 확인

---

### 실험8-2
- rolling 대상 컬럼을 핵심 5개로 축소

핵심 5개:
- `order_inflow_15m`
- `battery_mean`
- `congestion_score`
- `charge_queue_length`
- `robot_utilization`

**OOF MAE = 8.9753**

→ rolling 대상 축소는 성능 하락

---

### 실험11
- 실험6 베이스 유지
- `lag2` 제거, `lag1 + diff1`만 사용

**OOF MAE = 8.9760**

→ `lag2` 역시 실제로 도움이 되는 피처였음

---

### 실험12
- LightGBM 미니 그리드 튜닝
- A: baseline
- B: conservative
- C: stronger

결과:
- **Best config: C_stronger**
- **Best OOF MAE = 8.96685**
- **Baseline(exp6) = 8.96100**

→ baseline exp6를 넘지 못함

---

### 실험13
- 실험6 베이스 유지
- 시계열 피처를 핵심 6개 컬럼에만 제한

핵심 6개:
- `order_inflow_15m`
- `battery_mean`
- `congestion_score`
- `charge_queue_length`
- `robot_utilization`
- `pack_utilization`

**OOF MAE = 8.9837**

→ 시계열 피처를 핵심 변수만으로 축소하는 것은 오히려 손해

---

### 실험14
- 실험6 + 실험4 앙상블
- 최적 가중치
  - Exp6 = `0.80`
  - Exp4 = `0.20`

**OOF MAE = 8.95882**

→ 최종 최고 성능



---

## 7. 최종 모델

### Final Ensemble
- **Exp6**: 튜닝된 LightGBM
- **Exp4**: rolling 포함 LightGBM
- **Ensemble Weight**
  - Exp6 = `0.80`
  - Exp4 = `0.20`

### Final OOF MAE
**8.95882**

---

## 8. 핵심 인사이트

### 인사이트 1
출고 지연은 단일 변수 하나보다,  
**주문 유입량, 혼잡도, 충전 대기, 로봇 가동률이 결합될 때 더 잘 설명**되었습니다.

### 인사이트 2
`battery_mean`은 지연과 강한 음의 관계를 보여,  
배터리 상태가 단순 상태값이 아니라 **창고 처리 여력의 핵심 선행지표**임을 시사했습니다.

### 인사이트 3
lag / diff 피처가 큰 폭의 성능 개선을 만든 점은,  
출고 지연이 현재 상태보다 **직전 구간의 변화와 누적 압박**에 더 민감하다는 뜻입니다.

### 인사이트 4
rolling mean / std가 추가로 유효했던 점은,  
지연이 순간 상태값보다 **최근 몇 슬롯의 평균 상태와 변동성**에 의해 더 잘 설명된다는 뜻입니다.

### 인사이트 5
`hub_spoke` 레이아웃이 다른 구조 대비 평균 지연이 높게 나타났으며,  
창고 구조 자체가 병목 발생 가능성을 높일 수 있음을 확인했습니다.

### 인사이트 6
rolling 축소, lag 축소, 핵심 컬럼만 시계열화하는 실험이 모두 성능 하락으로 이어졌습니다.  
이는 출고 지연이 **소수 핵심 변수만으로 설명되지 않는 다변수 복합 병목 현상**임을 보여줍니다.

### 인사이트 7
최종적으로 가장 좋은 결과는 단일 모델보다 **서로 다른 시계열 표현을 가진 모델의 앙상블**에서 나왔습니다.  
이는 출고 지연이 하나의 병목이 아니라, 여러 병목이 동시에 누적된 결과라는 해석과 연결됩니다.

---

## 9. 결론

본 프로젝트를 통해 스마트 창고의 출고 지연은 단순한 주문량 증가만으로 설명되지 않고,

- 수요 압박
- 로봇 자원 여유도
- 배터리 / 충전 병목
- 통로 혼잡
- 패킹 및 출고 후단 병목

이 복합적으로 누적된 결과로 나타난다는 점을 확인했습니다.

모델링 관점에서는 정적 피처보다 **시나리오 내부의 시계열 흐름(lag / diff / rolling)** 을 반영하는 것이 매우 중요했으며,  
최종적으로는 단일 모델보다 **앙상블이 가장 좋은 일반화 성능**을 보였습니다.

---

## 10. 데이터 사용 방법

대회 데이터 파일은 GitHub에 포함하지 않았습니다.  
실행을 위해서는 데이콘 대회 페이지에서 데이터를 다운로드한 뒤, 프로젝트 루트 또는 별도 데이터 폴더에 아래 파일들을 배치해야 합니다.

- `train.csv`
- `test.csv`
- `layout_info.csv`
- `sample_submission.csv`

---

## 11. 실행 환경

주요 사용 라이브러리:
- Python
- pandas
- numpy
- scikit-learn
- lightgbm
- catboost
