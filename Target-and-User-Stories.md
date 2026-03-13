

> 본 시스템은 반도체 제조 공정에서 발생하는 웨이퍼 결함 데이터를 분석하여  
> **공정 이상 및 장비 문제를 빠르게 진단할 수 있도록 지원하는 AI 기반 분석 플랫폼**이다.  
>
> 주요 사용자는 웨이퍼 결함 데이터를 분석하는 **공정 엔지니어, 수율 엔지니어, 장비 엔지니어**이며  
> 본 시스템은 결함 분석 자동화를 통해 엔지니어의 분석 효율을 향상시키는 것을 목표로 한다.

---

<details>
<summary><h3>1. Target User</h3></summary>

<br>

본 시스템의 주요 사용자는 반도체 제조 공정에서  
웨이퍼 결함 데이터를 분석하는 엔지니어이다.

FAB 환경에서 웨이퍼 결함 분석은 단순한 이미지 분석이 아니라  
공정 이상(Process Abnormality) 및 장비 이상(Equipment Fault)을  
진단하기 위한 핵심 활동이다.

본 시스템은 다음과 같은 엔지니어를 주요 사용자로 가정한다.

| User | 역할 |
|-----|-----|
| Process Engineer | 공정 파라미터 최적화 및 공정 이상 분석 |
| Yield Engineer | 수율(Yield) 저하 원인 분석 |
| Equipment Engineer | 장비 이상 및 유지보수 분석 |

이들은 웨이퍼 맵(Wafer Map)을 통해 결함 패턴을 분석하고  
공정 또는 장비 문제를 추적하는 업무를 수행한다.

</details>

<br>

<details>
<summary><h3>2. User Persona</h3></summary>

<br>

### Persona 1 — Process Engineer

공정 엔지니어는 반도체 제조 공정의 안정성과 균일도를 관리하는 역할을 한다.

주요 업무

- 공정 파라미터 관리
- 공정 이상 탐지
- 공정 수율 분석
- 공정 조건 최적화

공정 엔지니어는 웨이퍼 맵의 결함 패턴을 통해  
공정 균일도 문제나 공정 조건 이상을 판단한다.

예시

- Center defect → 공정 균일도 문제
- Edge defect → Edge 공정 문제

---

### Persona 2 — Yield Engineer

수율 엔지니어는 생산 수율(Yield)을 분석하고 개선하는 역할을 한다.

주요 업무

- 결함 패턴 분석
- 공정 이상 원인 추적
- 수율 개선 전략 수립

수율 엔지니어는 대량의 웨이퍼 데이터를 분석하여  
결함 패턴의 통계적 분포를 파악한다.

예시

- 특정 장비에서 반복되는 defect pattern
- 특정 공정 단계 이후 defect 증가

이를 통해 수율 저하 원인을 추적한다.

---

### Persona 3 — Equipment Engineer

장비 엔지니어는 반도체 공정 장비의 상태를 관리한다.

주요 업무

- 장비 유지보수
- 장비 이상 분석
- 장비 캘리브레이션

웨이퍼 결함 패턴은 장비 상태 이상을 나타내는 경우가 많다.

예시

- Scratch pattern → 장비 내부 particle contamination
- Random defect → chamber contamination

장비 엔지니어는 이러한 패턴을 통해 장비 상태를 진단한다.

</details>

<br>

<details>
<summary><h3>3. User Story</h3></summary>

<br>

본 시스템은 웨이퍼 결함 분석을 자동화하여  
엔지니어의 분석 효율을 향상시키는 것을 목표로 한다.

### User Story 1 — 웨이퍼 결함 분석

**As a Process Engineer**  
I want to upload a wafer map image  
so that the AI system can classify the defect pattern.

목표

- 결함 패턴 자동 분류
- 공정 이상 여부 빠른 판단

---

### User Story 2 — 결함 분석 결과 확인

**As a Yield Engineer**  
I want to review the AI analysis results  
so that I can investigate yield loss causes.

목표

- 결함 유형 확인
- 결함 발생 위치 분석

---

### User Story 3 — 장비 이상 탐지

**As an Equipment Engineer**  
I want to monitor defect patterns  
so that I can detect equipment issues early.

목표

- 장비 이상 패턴 탐지
- 유지보수 의사결정 지원

</details>

<br>

<details>
<summary><h3>4. User Workflow</h3></summary>

<br>

본 시스템에서 사용자는 다음과 같은 흐름으로 서비스를 이용한다.

### 사용자 행동 흐름

1. 웨이퍼 이미지 업로드  
2. AI 모델을 통한 결함 분석 수행  
3. 분석 결과 확인  
4. 결함 유형 및 통계 분석  

### 시스템 처리 흐름

```text
User
↓
Frontend (React)
↓
Backend API (Spring Boot)
↓
AI Inference (FastAPI)
↓
Database / Object Storage
```

이를 통해 사용자는 대량의 웨이퍼 데이터를 빠르게 분석하고  
결함 패턴을 기반으로 공정 이상을 판단할 수 있다.

</details>

<br>

<details>
<summary><h3>5. 기대 효과</h3></summary>

<br>

본 시스템을 통해 다음과 같은 효과를 기대할 수 있다.

- 웨이퍼 결함 분석 자동화
- 공정 이상 탐지 시간 단축
- 수율 분석 효율 향상
- 엔지니어 분석 업무 지원

AI 기반 분석 시스템을 도입함으로써  
기존의 수동 분석 중심 환경에서 데이터 기반 분석 환경으로  
전환할 수 있는 기반을 제공한다.

</details>

<br>

<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [문제 정의](https://github.com/msp-architect-2026/kim-minji/wiki/Problem-Statement) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [비즈니스 시나리오](https://github.com/msp-architect-2026/kim-minji/wiki/Business-Scenario) |