## AI 모델 설계 및 학습 전략

> 본 섹션은 **웨이퍼 결함 9-Class 분류 모델**의 설계 의도, 데이터/전처리, 학습 전략, 평가 기준, 배포/버전관리까지  
> “운영 중심 AI 인프라 프로젝트” 관점에서 재현 가능하게 정리한다.  
> (※ 본 프로젝트는 모델 성능 연구보다 **클러스터 내부 Self-Hosted Inference 운영 검증**에 초점을 둔다.)

---

<details>
<summary><h3>1. Problem Definition</h3></summary>

<br>

### ▍목표
웨이퍼 맵 이미지(wafer map)를 입력으로 받아 **9가지 결함 유형을 자동 분류**하고,  
예측 결과(클래스)와 신뢰도(confidence)를 반환한다.

<br>

### ▍산출물(운영 관점)
- 분류 결과: `prediction` (string)
- 신뢰도: `confidence` (0~1 float)
- (선택) 추론 메타데이터: `model_version`, `inference_time_ms`, `request_id`

<br>

</details>

<br>

<details>
<summary><h3>2. Dataset & Label Definition</h3></summary>

<br>

### ▍Dataset
- 공개 웨이퍼 맵 데이터셋 **WM-811K(LSWMD)** 기반
- 실제 공정 데이터/실물 장비가 없으므로, 디지털 트윈 기반 시나리오에 적합한 공개 데이터셋으로 검증한다.

### ▍9-Class (Output Space)
- Center
- Donut
- Edge-Loc
- Edge-Ring
- Loc
- Near-full
- Random
- Scratch
- None (정상)

### ▍주의사항(데이터 특성)
- 클래스 불균형(imbalance) 가능성이 높음  
  → 학습 시 class weight / resampling / 지표 선택을 통해 왜곡을 줄이는 전략을 포함한다.

<br>

</details>

<br>

<details>
<summary><h3>3. Input Spec & Preprocessing (Serving-Consistent)</h3></summary>

<br>

본 프로젝트는 “학습-서빙 불일치(Training/Serving Skew)”를 방지하기 위해  
**서빙 코드와 동일한 입력 스펙/전처리를 학습에도 그대로 적용**하는 것을 원칙으로 한다.

### ▍Input Spec
- Size: **26 × 26**
- Channel: **RGB (3-channel)**
- Range: **0 ~ 1** (pixel / 255)



### ▍Preprocessing Pipeline
1) 이미지 로드  
2) RGB 변환  
3) 26×26 리사이즈  
4) `/255.0` 정규화  
5) 배치 차원 추가 `(1, 26, 26, 3)`

> 설계 의도:  
> - 입력이 작아 **CPU 추론 지연을 최소화**  
> - ARM64 온프레미스 환경에서 **경량/안정적 서빙**에 최적

<br>

</details>

<br>

<details>
<summary><h3>4. Model Architecture (CNN for Small Image)</h3></summary>

<br>

### ▍Architecture Rationale
- 26×26 소형 이미지에서 결함 패턴은 **국소적 특징(local feature)** 중심  

- CNN은 합성곱 기반 지역 특징 추출에 강하고, 연산량이 비교적 낮아 **CPU 기반 실시간 추론**에 적합



### ▍High-Level Structure
아래는 “의도/구성” 관점의 상위 구조이며, 실제 레이어 구성은 추론 파일(.h5)에 저장된다.

```text
Input(26x26x3)
  → Conv Block (feature extraction)
  → Pooling / Down-sampling
  → Conv Block (pattern refinement)
  → Flatten / Global Pooling
  → Dense (classification head)
  → Softmax(9 classes)
```

### ▍Output Definition
- Softmax 확률 벡터 p ∈ R^9

- 최종 예측: argmax(p)

- confidence: max(p)

<br> </details>

<br>

<details> <summary><h3>5. Training Strategy</h3></summary> <br>

본 프로젝트는 “모델 성능 최대화”보다
운영 가능한 안정적 모델(재현성/일관성/배포 용이성) 확보를 목표로 한다.

<br>

### ▍Loss / Optimizer (Classification Standard)
- Loss: Cross Entropy (multi-class classification)

- Optimizer: Adam 계열

<br>




### ▍Data Split (Reproducibility)
- Train / Validation / Test 분리 권장

- 랜덤 시드(seed) 고정 권장
→ 동일 실험 재현 및 성능 비교 가능



### ▍Class Imbalance Handling

아래 중 하나 이상 적용을 권장한다.

- Class Weight 적용

- Over/Under Sampling

- Macro-F1 / Balanced Accuracy 중심 평가



### ▍Regularization / Generalization

- Dropout / L2 Regularization(필요 시)

- Early Stopping(Validation loss 기준)

- 간단한 증강(회전/노이즈 등)은 “웨이퍼 맵 특성”을 해치지 않는 범위에서 제한적으로 적용

<br> </details>

<br>


<details> <summary><h3>6. Model Artifact & Versioning (GitOps-Friendly)</h3></summary> <br>

### ▍Model Format

- TensorFlow/Keras H5 단일 파일 포맷 사용

- 단일 파일 기반으로 컨테이너 이미지에 내장하기 쉬움


### ▍Versioning Rules

- model_name: wafer-cnn

- model_version: semver (예: 1.0.0)

- 저장 규칙 예시: models/wafer_defect_model_v1.0.0.h5 



### ▍Why this matters

- ArgoCD/Helm 롤링 업데이트 시 모델 버전이 함께 추적

- 특정 버전에서 오분류/장애 발생 시 즉시 롤백 가능

<br> </details>

<br>

<details> <summary><h3>7. Serving Integration (FastAPI Embedded Inference)</h3></summary> <br>

<br> 

### ▍Serving Policy

- 외부 AI API에 의존하지 않는다.

- 클러스터 내부에서 모델 직접 로드(Self-Hosted Inference) 

- Spring Boot → FastAPI 내부 호출로 추론 수행



### ▍Inference Flow

1. 이미지 업로드

2. AI Serving(FastAPI)에서 이미지 다운로드/로딩

3. 전처리(26×26, /255)

4. 모델 추론

5. {prediction, confidence} 반환



### ▍Confidence-Based Rule

confidence ≥ 0.90 일 때 Slack 알림 트리거
(운영 시나리오에 따라 임계값 조정 가능)

<br> </details>


<br>

<br>