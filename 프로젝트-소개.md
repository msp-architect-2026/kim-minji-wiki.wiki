
<p align="center">
  <img src="https://img.shields.io/badge/AI-9--Class%20Defect%20Classification-success?style=flat-square"/>
  <img src="https://img.shields.io/badge/Infra-Multi--Node%20k3s-blue?style=flat-square"/>
  <img src="https://img.shields.io/badge/Deployment-GitOps-orange?style=flat-square"/>
  <img src="https://img.shields.io/badge/Environment-On--Premise-lightgrey?style=flat-square"/>
</p>

> **9-Class Wafer Defect AI Inference Infrastructure**  
> 멀티노드 k3s 기반 온프레미스 환경에서 GitOps로 운영되는 AI 추론 인프라 프로젝트

---

## 1. 프로젝트 개요

본 프로젝트는  
실제 반도체 제조 공정 환경에서 사용되는 **품질 검사 AI 인프라**를  
멀티노드 Kubernetes 기반으로 구축하는 것을 목표로 한다.

웨이퍼 이미지를 9가지 결함 유형으로 분류하는  
**딥러닝 추론 서비스**를 실제 운영 가능한 형태로 구현한다.

또한 외부 클라우드 API에 의존하지 않고 <br>
클러스터 내부에 딥러닝 모델을 직접 내장(Embedded)하여, <br>
보안이 핵심인 공정 데이터를 폐쇄적으로 처리하는 실전 운영 구조를 구현한다.

<br>

### ▍제약 조건 및 접근 방식

- 실물 웨이퍼 및 공정 장비 부재
- 공개 데이터셋 **WM-811K (LSWMD)** 활용
- 디지털 트윈 기반 가상 생산 파이프라인 구성



### ▍설계 지향점

연구 목적의 모델 구현에 한정되지 않고,  
다음 요소를 포함한 **운영 중심 AI 인프라 구조**를 지향한다.

- 멀티노드 Kubernetes 환경
- 내장형 모델 기반 독립적 추론 환경
- 안정적인 배포 구조
- 운영 관측 체계
- 보안 설계



### ▍프로젝트 핵심 특징

- 멀티노드 Kubernetes 기반 인프라 설계 (k3s 3노드 클러스터)
- FastAPI 경량 AI 서빙 + Spring Boot 오케스트레이션
- GitOps 중심 운영 자동화 (Helm + Argo CD)
- 보안 강화 (Secret, NetworkPolicy, TLS, RBAC)
- 장애 내성 설계 (Circuit Breaker, Retry, Fallback)
- 고가용성 구현 (Multi-replica + HPA)
- Calico CNI 기반 멀티노드 네트워크





---

## 2. 프로젝트 목표

- 멀티노드 환경에서 프로덕션 수준의 온프레미스 AI 인프라 논리 구조 구현
- Apple Silicon(ARM64) 기반 환경에서 AI 서빙 전용 노드(taint/toleration 적용)를 운영하고, FastAPI 추론 워크로드를 전용 노드에만 스케줄링하여 추론 성능과 안정성 확보
- 외부 API 호출 없이 클러스터 내부에서 모든 추론을 완결하여 데이터 보안성 확보
- 기존 FastAPI 기반 AI 추론 서비스를 고가용성 구조로 컨테이너화하여 Kubernetes에 배포
- Helm + GitOps + Argo CD 기반 완전 자동화된 운영 체계 확립
- Kubernetes 네이티브 보안 및 안정성 전략 적용
- 서비스 계층(FastAPI/웹) 기준 자가치유·무중단을 검증하고, DB는 단일 인스턴스(PoC 범위)로 운영하되 장애 시나리오 및 백업·복구 전략으로 대응
- 향후 x86·GPU 서버로의 무중단 마이그레이션 가능성 검증

---

## 3. 프로젝트 범위

### ✔ 포함 범위

- 웨이퍼 이미지 업로드 및 저장
- AI 추론 요청 및 결과 반환
- 내장형 모델 로드 및 서빙
- 추론 결과 저장 및 조회
- GitOps 기반 배포 구조
- 멀티노드 워크로드 분리 운영

### ✖ 제외 범위

- 대규모 상용 트래픽 튜닝
- 고급 MLOps 학습 파이프라인 자동화
- 멀티 리전/DR 구성

---

## 4. 시스템 개념 흐름

```text
사용자 이미지 업로드
        ↓
API 서버
        ↓
AI 서빙 (9-class 분류)
        ↓
결과 저장
        ↓
대시보드 조회
        ↓
운영 모니터링
```

---

## 5. 프로젝트 특징



### 🚀 Self-Hosted Inference
외부 API 의존성 0%, 클러스터 내부에 모델을 내장하여 보안과 속도를 동시에 확보한다.

<br>

### 🏗️ Multi-Node Architecture <br>
역할별 노드 분리(Control, Ops, AI)를 통해 리소스 간섭을 최소화하고 안정성을 높인다.

<br>

### 🔄 GitOps Deployment <br>
Helm + ArgoCD를 통해 인프라의 모든 상태를 코드로 관리하고 자동 동기화한다.

<br>

### 🔐 Zero-Trust Oriented <br>
최소 권한 원칙에 따른 네트워크 정책과 암호화된 비밀값 관리로 제로 트러스트 보안을 실현한다.



---

## 6. 기대 효과

- 재현 가능한 AI 인프라 아키텍처 문서화
- 보안이 극도로 중요한 제조 도메인에 적합한 폐쇄형 AI 서빙 모델 제시
- 온프레미스 환경에서의 실전 Kubernetes 운영 경험 축적
- 단순 모델 구현을 넘어 운영 중심 설계 역량 확보
- 확장 가능한 AI 서빙 기반 구조 확보

---

## 7. 프로젝트 성격

본 프로젝트는 "AI 모델 구현"을 넘어
>보안과 안정성이 담보된 내장된 AI 모델을
>실제 공정 인프라에서 어떻게 효율적으로 운영할 것인가? <br>

에 초점을 맞춘 기술 중심 프로젝트이다.

즉, 모델의 성능 수치 자체보다  
**배포 자동화(GitOps), 멀티노드 운영, 워크로드 격리, 보안, 관측, 고가용성**을 포함한  
프로덕션 수준 운영 구조를 설계하고 검증하는 데 목적이 있다.

