## ▍요약

본 문서는 웨이퍼 결함 분류 AI 시스템의  
버전별 변경 사항, 배포 내역, 모델 교체 이력, 설정 변경 내역을 기록한다.

GitOps 기반 선언형 배포 환경에서  
"코드 변경 = 배포 기록"이지만,  
운영 추적과 발표/검증을 위해 별도의 릴리즈 로그를 유지한다.

- 버전 단위 변경 이력 관리
- 모델 버전 교체 기록
- 배포 전략 및 영향 범위 기록
- 롤백 이력 추적


---


<details>
<summary><h3>1. 릴리즈 관리 원칙</h3></summary>

| 원칙 | 설명 |
|---|---|
| Semantic Versioning | MAJOR.MINOR.PATCH |
| Git Tag 기준 | v1.0.0 형태 유지 |
| 모델 버전 분리 | model_version 별도 관리 |
| 배포 검증 포함 | 배포 후 체크리스트 수행 |
| 롤백 기록 유지 | Rollback도 릴리즈로 기록 |

</details>

<br>
<br>

<details>
<summary><h3>2. 릴리즈 템플릿</h3></summary>

아래 템플릿을 기준으로 버전별 기록을 남긴다.



## Release vX.X.X

### 📅 배포 일시
- YYYY-MM-DD HH:MM

### 📦 배포 대상
- Backend 이미지:
- Frontend 이미지:
- AI Serving 이미지:
- Model Version:

### ✨ 주요 변경 사항
- 기능 추가:
- 개선:
- 버그 수정:
- 설정 변경:

### ⚙️ 인프라 변경 사항
- Helm values 변경:
- HPA 설정 변경:
- 리소스 설정 변경:
- Namespace 변경:

### 🔐 보안 관련 변경
- Secret 변경 여부:
- TLS 변경 여부:

### 📊 성능 영향
- 평균 응답 시간:
- 평균 추론 시간:
- HPA 동작 여부:

### ✅ 배포 검증 결과
- Health 정상:
- AI 추론 정상:
- DB 저장 정상:
- WebSocket 정상:
- Metrics 수집 정상:

### 🔁 롤백 여부
- 롤백 여부:
- 롤백 사유:
- 복구 완료 시각:

</details>

<br>
<br>

<details>
<summary><h3>3. 릴리즈 이력</h3></summary>

<br>

## Release v1.0.0 (Initial Release)

### 📅 배포 일시
- (작성 예정)

### 📦 배포 대상
- Backend: v1.0.0
- Frontend: v1.0.0
- AI Serving: v1.0.0
- Model Version: wafer-cnn-v1.0.0

### ✨ 주요 변경 사항
- 
- 
-
- 
- 
- 
- 

### ⚙️ 인프라 구성
- 
- 
- 
- 

### 📊 성능 기준 (Baseline)
- 평균 추론 시간: (측정값 기입)
- 평균 API 응답 시간: (측정값 기입)
- HPA 동작: 

</details>

<br>
<br>

<details>
<summary><h3>4. 모델 버전 변경 기록</h3></summary>

## 🧠 Model Version History

| 모델 버전 | 배포 일시 | 변경 내용 | 상태 |
|---|---|---|---|
| wafer-cnn-v1.0.0 | 초기 배포 | 기본 CNN 9-Class | ACTIVE |
| (향후 추가) | | | |

</details>

<br>
<br>

<details>
<summary><h3>5. 롤백 기록</h3></summary>

## 🔁 Rollback History

| 롤백 일시 | 대상 버전 | 사유 | 결과 |
|---|---|---|---|
| (향후 작성) | | | |

</details>

<br>
<br>

<details>
<summary><h3>6. 릴리즈 검증 체크리스트</h3></summary>

배포 직후 아래 항목을 확인한다.

```bash
kubectl get pods -A
kubectl get hpa -n ai-serving
```

항목 | 기준
-- | --
Pod 상태 | Running
Health Check | OK
AI 추론 | 정상
DB 저장 | 정상
WebSocket | 정상
Prometheus | Target Up
Grafana | Dashboard 정상

<br>

</details>

<br>
<br>

<details>
<summary><h3>7. 버전 관리 전략</h3></summary>

항목 | 전략
-- | --
Backend/Frontend | 동일 버전 관리
AI Serving | 독립 버전 가능
Model | 별도 model_version
Helm Chart | Chart Version 별도 관리
Git Tag | 릴리즈 기준점

</details>


<br>
<br>

