
> 반도체 제조 공정에서는 공정 중 발생하는 미세 결함이  
> 최종 칩 수율(Yield)에 직접적인 영향을 미치므로,  
> 웨이퍼 결함을 **빠르게 분석하고 원인을 파악하는 것**이 매우 중요하다.
>
> 본 시스템은 웨이퍼 결함 이미지를 기반으로 결함 패턴을 자동 분석하고,  
> 엔지니어가 공정 이상을 신속하게 판단할 수 있도록 지원하는  
> **AI 기반 웨이퍼 결함 분석 플랫폼**이다.

---

<details>
<summary><h3>1. Business Scenario</h3></summary>

<br>

반도체 제조 공정(FAB)은 대량 생산 환경에서  
수백 개의 공정 단계를 통해 웨이퍼를 생산한다.

공정 중 발생하는 미세 결함은 최종 칩 수율(Yield)에 직접적인 영향을 미치기 때문에  
웨이퍼 결함을 빠르게 분석하고 원인을 파악하는 것이 매우 중요하다.

본 시스템은 웨이퍼 결함 이미지를 기반으로 결함 패턴을 자동 분석하고  
엔지니어가 공정 이상을 빠르게 판단할 수 있도록 지원하는 AI 분석 플랫폼이다.

</details>

<br>

<details>
<summary><h3>2. 생산 환경 시나리오</h3></summary>

<br>

FAB에서는 공정 장비에서 생산된 웨이퍼에 대해  
Wafer Map 기반 결함 데이터를 생성한다.

이 데이터는 일반적으로 다음과 같은 형태로 관리된다.

- 웨이퍼 ID
- 공정 단계 정보
- 장비 ID
- 결함 위치 데이터
- 웨이퍼 맵 이미지

공정 엔지니어는 이러한 데이터를 기반으로  
웨이퍼 결함 패턴을 분석하여 공정 이상 여부를 판단한다.

그러나 대규모 생산 환경에서는 하루 수천 장 이상의 웨이퍼가 생산되기 때문에  
모든 웨이퍼 맵을 사람이 직접 분석하는 것은 현실적으로 어렵다.

</details>

<br>

<details>
<summary><h3>3. 문제 발생 상황</h3></summary>

<br>

예를 들어 특정 공정 장비에서 생산된 웨이퍼에서  
다음과 같은 결함 패턴이 발견될 수 있다.

- Edge-Ring pattern
- Random defect
- Scratch pattern

이러한 패턴은 다음과 같은 문제를 의미할 수 있다.

| Defect Pattern | Possible Cause |
|---|---|
| Edge-Ring | Edge 공정 균일도 문제 |
| Random | Particle contamination |
| Scratch | 장비 내부 오염 |

엔지니어는 이러한 패턴을 기반으로  
공정 또는 장비 이상 여부를 판단해야 한다.

하지만 실제 현장에서는 다음과 같은 문제가 발생한다.

- 웨이퍼 데이터 증가
- 분석 시간 부족
- 분석 일관성 부족

따라서 자동화된 결함 분석 시스템이 필요하다.

</details>

<br>

<details>
<summary><h3>4. 시스템 사용 시나리오</h3></summary>

<br>

본 시스템에서 엔지니어는 다음과 같은 방식으로 서비스를 사용한다.

### Step 1 — 웨이퍼 이미지 업로드

공정 엔지니어는 웨이퍼 맵 이미지를 시스템에 업로드한다.

업로드된 이미지는 Object Storage(MinIO)에 저장된다.

---

### Step 2 — AI 결함 분석 수행

시스템은 업로드된 웨이퍼 이미지를  
AI 추론 서버(FastAPI)로 전달한다.

AI 모델은 CNN 기반 결함 분류 모델을 사용하여  
웨이퍼 결함 패턴을 분석한다.

분석 결과는 다음 정보를 포함한다.

- 결함 유형
- 예측 확률
- 분석 시간

---

### Step 3 — 분석 결과 저장

AI 분석 결과는 Backend 서버(Spring Boot)를 통해  
Database(MySQL)에 저장된다.

또한 원본 이미지는 Object Storage에 보관된다.

---

### Step 4 — 결과 조회 및 분석

엔지니어는 Frontend UI를 통해 다음 정보를 확인할 수 있다.

- 결함 유형
- 웨이퍼 이미지
- 분석 결과
- 결함 통계

이를 통해 공정 이상 여부를 판단할 수 있다.

</details>

<br>

<details>
<summary><h3>5. 시스템 내부 처리 흐름</h3></summary>

<br>

시스템 내부 처리 흐름은 다음과 같다.

```text
User
↓
Frontend (React)
↓
Backend API (Spring Boot)
↓
AI Inference Service (FastAPI)
↓
Data Storage (MinIO / MySQL)
```

각 서비스는 Kubernetes 기반 마이크로서비스 구조로 운영된다.

</details>

<br>

<details>
<summary><h3>6. 시스템 운영 환경</h3></summary>

<br>

본 시스템은 Kubernetes 기반 AI 서비스 플랫폼으로 구성된다.

### 주요 구성 요소

- Kubernetes (k3s)
- GitOps (ArgoCD)
- Helm Chart
- Prometheus / Grafana
- Loki Logging

이를 통해 다음 기능을 제공한다.

- 자동 배포
- 서비스 확장
- 모니터링
- 장애 대응

</details>

<br>

<details>
<summary><h3>7. 기대 효과</h3></summary>

<br>

본 시스템을 통해 다음과 같은 효과를 기대할 수 있다.

1. 웨이퍼 결함 분석 자동화  
2. 공정 이상 탐지 시간 단축  
3. 대량 데이터 분석 지원  
4. 엔지니어 분석 업무 지원  
5. AI 기반 공정 분석 환경 구축  

</details>

<br>