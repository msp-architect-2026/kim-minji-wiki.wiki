
> 본 섹션은 웨이퍼 결함 9-Class 분류 모델의 성능 근거와 설계 의도를 함께 제시하여  
> 모델의 신뢰성과 운영 적합성을 동시에 설명한다.  
> (※ 본 프로젝트는 모델 성능 경쟁이 아니라 **운영 가능한 AI 인프라 검증**에 초점을 둔다.)

---

<details>
<summary><h3>1. Problem Definition</h3></summary>

<br>

### ▍목표
웨이퍼 맵 이미지(wafer map)를 입력으로 받아  
총 **9가지 결함 유형을 자동 분류**하고 예측 확률을 제공한다.

### ▍산출물
- `prediction`: 결함 유형 (string)
- `confidence`: 예측 확률 (0~1 float)
- `model_version`, `request_id`

<br>

</details>

<br>


<details>
<summary><h3>2. Dataset & Label Definition</h3></summary>

<br>

### ▍Dataset
<img width="600" height="277" alt="image" src="https://github.com/user-attachments/assets/069797e5-f438-4ae0-bb09-4dfc93dd6f9c" />

- 공개 웨이퍼 맵 데이터셋 **WM-811K (LSWMD)** 기반    
-> [dataset link](https://www.kaggle.com/datasets/qingyi/wm811k-wafer-map)
- 실제 제조 공정 환경을 가정한 시뮬레이션 검증용 데이터

### ▍Output Classes (9-Class)

- Center
- Donut
- Edge-Loc
- Edge-Ring
- Loc
- Near-full
- Random
- Scratch
- None (정상)

### ▍데이터 특성
- 클래스 불균형 존재 가능  
→ 학습 시 class weight 및 평가 지표 보정 전략 고려

<br>

</details>

<br>

<details>
<summary><h3>3. Training Results & Model Validation</h3></summary>

<br>

### ▍Training / Validation Accuracy


<p align="center">
  <img src="https://github.com/user-attachments/assets/dabfd0da-d9f1-4537-ac45-e737e343d868" width="40%" />
</p>

모델이 데이터 패턴을 충분히 학습했음을 확인

- 약 15 epoch 이내 빠른 수렴
- 최종 Accuracy 약 **99% 수준**
- Validation Accuracy 안정적 유지
- 과적합 징후 없음



<br>

### ▍Training / Validation Loss


<p align="center">
  <img src="https://github.com/user-attachments/assets/a25e2f22-10e9-45ce-bb95-e67dffa35f20" width="40%" />
</p>

모델 최적화가 정상적으로 진행되었음을 의미

- 초기 Loss 급격히 감소 후 안정화
- Validation Loss 낮은 수준 유지
- 학습 과정 전반적으로 안정적



<br>

### ▍Performance Summary

서비스 환경 적용 가능한 수준의 성능 검증 완료

- 최종 정확도: 약 **99%**
- 안정적인 수렴 곡선
- 높은 일반화 성능 확보


<br>

</details>

<br>

<details>
<summary><h3>4. Input Spec & Preprocessing</h3></summary>

<br>

### ▍Input Specification
- Size: **26 × 26**
- Channel: **RGB (3-channel)**
- Normalization: **0 ~ 1 (pixel / 255)**

### ▍Preprocessing Pipeline

학습과 서빙 환경 동일 전처리 적용  
→ Training / Serving Skew 방지

1. 이미지 로드
2. RGB 변환
3. 26×26 리사이즈
4. 정규화 (/255)
5. 배치 차원 추가



<br>

</details>

<br>

<details>
<summary><h3>5. Model Architecture</h3></summary>

<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/e37f679b-106c-47f8-a7c7-8876c58e53a6" width="60%" />
</p>

### ▍설계 방향
- 소형 이미지 패턴 인식에 최적화된 CNN 구조
- CPU 기반 실시간 추론 가능하도록 경량화
- 과도한 파라미터 사용 최소화

### ▍High-Level Structure

```text
Input (26×26×3)
 → Convolution Block
 → Pooling
 → Convolution Block
 → Flatten
 → Dense
 → Softmax (9 classes)
```


### ▍Output

- Softmax 확률 벡터

- argmax 기반 클래스 결정

- confidence = max probability

<br> </details>
<br>

<details> <summary><h3>6. Training Strategy</h3></summary> <br>

### ▍Loss & Optimizer
- Loss: Cross Entropy

- Optimizer: Adam


### ▍Reproducibility
- Train / Validation / Test 분리
- 랜덤 시드 고정 권장

### ▍Generalization Strategy

- Dropout / Regularization
- Early Stopping 적용 가능
- 데이터 증강은 제한적으로 적용

<br> </details>

<br>

<details> <summary><h3>7. Model Artifact & Versioning</h3></summary> <br>

### ▍Model Format

TensorFlow / Keras .h5 단일 파일

### ▍Version Rule

모델명: wafer_defect_model

버전: Semantic Versioning (ex. 1.0.0)

### ▍운영 관점 의의

GitOps 배포 시 모델 버전 추적 가능

문제 발생 시 즉시 롤백 가능

<br> </details>

<br>

<details> <summary><h3>8. Serving Integration</h3></summary> <br>

### ▍Serving Policy

- 외부 AI API 사용 없음
- 클러스터 내부 Self-Hosted Inference
- Spring Boot → FastAPI 내부 호출


### ▍Inference Flow

1. 이미지 업로드

2. 전처리 수행

3. 모델 추론

4. 결과 반환

### ▍Alert Rule 
confidence ≥ 0.90 시 알림 트리거 가능

<br> </details>

<br>


<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [개발 환경](https://github.com/msp-architect-2026/kim-minji/wiki/Development-Environment) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [AI 모델 설계](https://github.com/msp-architect-2026/kim-minji/wiki/AI-Model-Architecture-&-Training-Strategy) |
