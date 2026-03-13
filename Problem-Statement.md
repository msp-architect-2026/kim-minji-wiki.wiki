
> 반도체 제조 공정에서는 웨이퍼 표면에 발생하는 결함이  
> 최종 제품 수율(Yield)에 직접적인 영향을 미친다.  
>  
> 따라서 웨이퍼 결함을 **조기에 탐지하고 그 패턴을 분석하는 시스템**을 구축하는 것은  
> 반도체 제조 공정의 안정성과 생산 효율을 확보하기 위한 중요한 과제이다.

본 섹션에서는 웨이퍼 결함 분석의 중요성과 기존 분석 방식의 한계를 설명하고,  
본 프로젝트가 해결하고자 하는 핵심 문제를 정의한다.

---

<details>
<summary><h3>1. 문제 정의 (Problem Statement)</h3></summary>

<br>

반도체 제조 공정(FAB)은 수백 개의 공정 단계를 거쳐 웨이퍼(Wafer)를 생산하는  
초고정밀 제조 시스템이다.

대표적인 공정 단계는 다음과 같다.

- Photolithography
- Etching
- Ion Implantation
- Deposition
- Chemical Mechanical Planarization (CMP)

각 공정 단계에서 장비 상태, 공정 파라미터, 공정 환경 조건에 따라  
웨이퍼 표면에 미세 결함(Defect)이 발생할 수 있다.

웨이퍼 결함은 최종 제품 수율(Yield)에 직접적인 영향을 미치기 때문에  
공정 중 발생하는 결함을 **조기에 탐지하고 원인을 분석하는 것**이  
반도체 제조에서 매우 중요한 과제이다.

</details>

<br>

<details>
<summary><h3>2. 웨이퍼 결함 분석의 중요성</h3></summary>

<br>

반도체 제조 공정에서는 Wafer Map을 통해 결함 분포를 시각화한다.

Wafer Map은 웨이퍼 표면의 각 Die 위치에서 발생한 결함을  
2D 패턴 형태로 표현한 데이터이다.

대표적인 결함 패턴은 다음과 같다.

- Center
- Donut
- Edge-Loc
- Edge-Ring
- Loc
- Near-Full
- Random
- Scratch
- None

이러한 패턴은 단순한 이미지 패턴이 아니라  
**공정 이상(Process Abnormality) 또는 장비 문제(Equipment Fault)를 반영하는 중요한 진단 신호**이다.

예를 들어 다음과 같은 관계가 존재할 수 있다.

| 패턴 | 가능 원인 |
|-----|-----|
| Edge-Ring | Edge Bead Removal 문제 |
| Scratch | 장비 내부 particle contamination |
| Center | 공정 균일도 문제 |
| Random | particle contamination |

따라서 결함 패턴을 정확하게 분류하는 것은  
공정 이상 원인을 추적하는 데 중요한 단서가 된다.

</details>

<br>

<details>
<summary><h3>3. 기존 결함 분석 방식의 한계</h3></summary>

<br>

현재 많은 제조 환경에서는 웨이퍼 결함 분석이 다음과 같은 방식으로 수행된다.

1. 공정 데이터 수집  
2. Wafer Map 생성  
3. 엔지니어의 수동 분석  

하지만 이러한 방식에는 다음과 같은 문제가 존재한다.

### 3.1 분석 자동화 부족

Wafer Map 분석은 여전히 공정 엔지니어의 경험에 의존하는 경우가 많다.

대규모 FAB에서는 하루 수천 장 이상의 웨이퍼가 생산되기 때문에  
모든 웨이퍼 맵을 사람이 분석하는 것은 현실적으로 어렵다.

### 3.2 분석 속도 문제

수율 문제가 발생한 경우  
빠르게 원인을 파악해야 생산 손실을 최소화할 수 있다.

하지만 수동 분석 방식은 다음과 같은 한계를 가진다.

- 분석 속도
- 분석 일관성
- 분석 정확도

### 3.3 데이터 활용 부족

FAB에서는 대량의 공정 데이터와 결함 데이터가 축적되지만  
이를 활용한 **자동 패턴 분석 시스템**이 구축되지 않은 경우가 많다.

즉,

> 데이터는 많지만 자동 분석 시스템은 부족한  
> 구조적인 문제가 존재한다.

</details>

<br>

<details>
<summary><h3>4. 해결해야 할 핵심 문제</h3></summary>

<br>

본 프로젝트는 다음과 같은 핵심 문제를 해결하는 것을 목표로 한다.

### 문제 1 — 결함 패턴 자동 분류

웨이퍼 맵 이미지를 기반으로  
결함 패턴을 자동으로 분류할 수 있는 시스템이 필요하다.

### 문제 2 — 실시간 분석 시스템

대량 생산 환경에서는 빠른 분석이 가능해야 한다.

따라서 AI 기반 **실시간 추론 시스템**이 필요하다.

### 문제 3 — 운영 가능한 AI 시스템

AI 모델 자체보다 중요한 것은  
**실제 운영 가능한 AI 인프라**이다.

즉 다음 요소를 포함하는 시스템이 필요하다.

- AI 모델 서빙
- 데이터 저장
- API 서비스
- 모니터링
- 배포 자동화

이러한 요소가 결합된 **AI 서비스 플랫폼**이 요구된다.

</details>

<br>

<details>
<summary><h3>5. 본 프로젝트의 접근 방식</h3></summary>

<br>

본 프로젝트는 웨이퍼 결함 분석 문제를 해결하기 위해  
**AI 기반 분석 서비스와 Kubernetes 기반 인프라**를 결합한  
AI 분석 플랫폼을 구축한다.

주요 접근 방식은 다음과 같다.

1. CNN 기반 웨이퍼 결함 분류 모델 구축  
2. FastAPI 기반 AI Inference Server 구현  
3. Spring Boot 기반 Backend API 구축  
4. React 기반 사용자 인터페이스 제공  
5. Kubernetes 기반 마이크로서비스 운영 환경 구축  
6. GitOps 기반 자동 배포 환경 구축  

이를 통해 웨이퍼 결함 분석을 자동화하고  
AI 기반 공정 분석 시스템의 인프라 구조를 구현한다.

</details>

<br>

<details>
<summary><h3>6. 프로젝트 범위</h3></summary>

<br>

본 프로젝트는 실제 FAB 환경을 직접 구현하는 것이 아니라  
다음 범위에 초점을 둔다.

- 웨이퍼 결함 이미지 기반 AI 분석
- AI 서빙 시스템 구축
- Kubernetes 기반 운영 환경 구축
- DevOps / GitOps 기반 배포 자동화

즉,

> **AI 모델 자체보다 AI 서비스 인프라 구축에 중점을 둔 프로젝트이다.**

</details>

<br>

<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [설치 가이드](https://github.com/msp-architect-2026/kim-minji/wiki/Installation-Guide) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [타겟 및 유저 스토리](https://github.com/msp-architect-2026/kim-minji/wiki/Target-and-User-Stories) |