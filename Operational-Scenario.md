## ▍요약

본 운영 시나리오는 온프레미스 ARM64 기반 멀티노드 k3s 환경에서  
웨이퍼 결함 분류 AI 서비스가 **업로드 → 추론 → 저장 → 가시화 → 운영/대응**까지  
일관되게 동작하도록 설계된 운영 절차를 정의한다.

### 포함 범위
- 운영 환경 특성(ARM64)과 제약을 고려한 배포/이미지 전략 포함
- Namespace/Node 단위 격리 기반 장애 범위 최소화
- 모델 버전 교체 및 롤백 가능한 운영 흐름 포함
- 데이터 보존·정리 정책까지 포함한 운영 기준 제공

---


<details>
<summary><h3>1. 정상 운영 시나리오 (End-to-End)</h3></summary>

<br>

### ▍이미지 업로드 및 추론

<p align="center">
  <img src="https://github.com/user-attachments/assets/fd21a064-24c8-4066-a4b9-58c2aee8c501" width="80%" />
</p>

<br>

#### ▍처리 단계 (E2E)


| Step | 처리 | 주체 |
|---:|---|---|
| 1 | 사용자가 Dashboard에서 웨이퍼 이미지를 업로드한다. | ![React](https://img.shields.io/badge/React-Dashboard-61DAFB?style=flat-square&logo=react&logoColor=white) |
| 2 | Spring Boot Backend가 업로드 파일을 검증한다. (형식/용량/메타데이터) | ![Spring Boot](https://img.shields.io/badge/Spring_Boot-Backend-6DB33F?style=flat-square&logo=springboot&logoColor=white) |
| 3 | 원본 이미지를 MinIO 객체 스토리지에 저장한다. | ![Spring Boot](https://img.shields.io/badge/Spring_Boot-API-6DB33F?style=flat-square&logo=springboot&logoColor=white) ➜ ![MinIO](https://img.shields.io/badge/MinIO-Object_Storage-C72E49?style=flat-square) |
| 4 | Backend가 FastAPI AI Serving에 `/predict`로 추론을 요청한다. | ![Spring Boot](https://img.shields.io/badge/Spring_Boot-API-6DB33F?style=flat-square&logo=springboot&logoColor=white) ➜ ![FastAPI](https://img.shields.io/badge/FastAPI-AI_Serving-009688?style=flat-square&logo=fastapi&logoColor=white) |
| 5 | AI 모델(CNN)이 9-Class 분류를 수행하고 prediction/confidence/probabilities를 반환한다. | ![FastAPI](https://img.shields.io/badge/FastAPI-CNN_Model-009688?style=flat-square&logo=fastapi&logoColor=white) |
| 6 | Backend가 결과 및 메타데이터를 MySQL에 저장한다. | ![Spring Boot](https://img.shields.io/badge/Spring_Boot-API-6DB33F?style=flat-square&logo=springboot&logoColor=white) ➜ ![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=flat-square&logo=mysql&logoColor=white) |
| 7 | WebSocket(STOMP)을 통해 Dashboard에 실시간으로 결과를 전송한다. | ![Spring Boot](https://img.shields.io/badge/Spring_Boot-WebSocket-6DB33F?style=flat-square&logo=springboot&logoColor=white) ➜ ![React](https://img.shields.io/badge/React-Realtime_UI-61DAFB?style=flat-square&logo=react&logoColor=white) |
| 8 | confidence ≥ 0.90이면 Slack 알림을 발송한다. | ![Spring Boot](https://img.shields.io/badge/Spring_Boot-Notifier-6DB33F?style=flat-square&logo=springboot&logoColor=white) ➜ ![Slack](https://img.shields.io/badge/Slack-Notification-4A154B?style=flat-square&logo=slack&logoColor=white) |

<br>

</details>

<br>

<details>
<summary><h3>2. Namespace 기반 운영/격리 시나리오</h3></summary>

<br>

### ▍Namespace 책임 분리 기준

| Namespace | 책임/역할 |
|---|---|
| `application` | 사용자 요청 처리 → ![React](https://img.shields.io/badge/React-Dashboard-61DAFB?style=flat-square&logo=react&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-Backend-6DB33F?style=flat-square&logo=springboot&logoColor=white) |
| `ai-serving` | 추론 전용 → ![FastAPI](https://img.shields.io/badge/FastAPI-AI_Serving-009688?style=flat-square&logo=fastapi&logoColor=white) ![HPA](https://img.shields.io/badge/K8s-HPA-326CE5?style=flat-square&logo=kubernetes&logoColor=white) |
| `storage` | 데이터 계층 → ![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MinIO](https://img.shields.io/badge/MinIO-Object_Storage-C72E49?style=flat-square) |
| `monitoring` | 관측 → ![Prometheus](https://img.shields.io/badge/Prometheus-Metrics-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-Dashboard-F46800?style=flat-square&logo=grafana&logoColor=white) |
| `infra` | Ingress/TLS Termination → ![NGINX Ingress](https://img.shields.io/badge/NGINX-Ingress-009639?style=flat-square&logo=nginx&logoColor=white) ![TLS](https://img.shields.io/badge/TLS-Termination-0052CC?style=flat-square) |
| `gitops` | 배포 자동화 → ![ArgoCD](https://img.shields.io/badge/ArgoCD-GitOps-EF7B4D?style=flat-square&logo=argo&logoColor=white) |

<br>

### ▍장애 범위 최소화 시나리오

#### 장애 유형별 영향/대응 요약

| 장애 유형 | 영향 범위 | 대응 | 격리 포인트 |
|---|---|---|---|
| AI Serving 장애 (FastAPI CrashLoop) | 업로드는 가능, 추론 실패 가능 | Circuit Breaker Open → Fallback/재시도 | `ai-serving` 격리로 직접 전파 최소화 |
| Monitoring 장애 (Prometheus 다운) | 관측/알림만 제한 | 서비스 흐름 유지 | `monitoring` 분리 |
| Storage 장애 (MySQL 단일 장애) | 저장/조회 영향 | 백업/복구로 복원 | PoC 범위(단일 운영) 명시 |

</details>

<br>

<details>
<summary><h3>3. Node/워크로드 격리 운영 시나리오</h3></summary>

<br>

### ▍AI 전용 노드 격리 정책

- `ai-serving` 워크로드는 taint/toleration + nodeAffinity를 통해  
  **AI Worker Node에만 스케줄링**되도록 운영한다.

<br>

### ▍격리 효과

- 추론 부하가 증가해도 `application` 계층 리소스에 영향 최소화  
- 향후 GPU 노드로의 무중단 확장/대체 가능성 확보  

</details>

<br>

<details>
<summary><h3>4. ARM64 온프레미스 운영 고려사항</h3></summary>

<br>

### ▍이미지 빌드/배포 정책

- ARM64 환경에서 안정적으로 운영하기 위해 아래 중 1가지를 표준으로 둔다.
  - **ARM64 네이티브 빌드**
  - **멀티 아키텍처 이미지(buildx) 전략**

<br>

### ▍CI Runner 아키텍처 제약 대응

- GitLab Runner는 **ARM64 Runner 지원**을 전제로 한다.  
- x86 환경에서 빌드 시에는 `--platform` 지정 및 멀티아키텍처 빌드가 필요하다.

<br>

### ▍성능/리소스 운영 기준

- k3s 경량 배포판 선택 이유(운영 기준):
  - 낮은 메모리 오버헤드
  - 단일 바이너리 설치/관리 용이
  - 멀티노드 확장 가능

</details>

<br>

<details>
<summary><h3>5. 모델 버전 운영 시나리오 (교체/롤백)</h3></summary>

<br>

### ▍버전 관리 기준

- AI Serving 응답에는 `modelVersion`을 포함하여  
  운영자가 어떤 모델로 추론되었는지 추적 가능하게 한다.

<br>

### ▍모델 교체 흐름 (GitOps 기반)

| Step | 작업 |
|---:|---|
| 1 | 모델 파일(H5) 또는 이미지 태그(버전)를 업데이트한다. |
| 2 | Helm values에서 `image.tag` 또는 `modelVersion`을 변경한다. |
| 3 | Git Push → ArgoCD Sync로 선언형 배포가 반영된다. |
| 4 | Rolling Update로 신규 Pod가 기동된다. |
| 5 | Readiness Probe 통과 후 트래픽이 신규 버전으로 전환된다. |

<br>

### ▍롤백 흐름

- ArgoCD Rollback 또는 Helm Revision Rollback으로  
  이전 버전으로 즉시 복귀 가능하도록 운영한다.

</details>

<br>

<details>
<summary><h3>6. 데이터 보존/정리 운영 시나리오</h3></summary>

<br>

### ▍저장 정책

- **MinIO**: 원본 이미지(객체) 저장  
- **MySQL**: 추론 결과/메타데이터 영속화  

<br>

### ▍보존 기간 및 정리 기준(운영 정책)

- 테스트/PoC 범위에서 기본 정책 예시:
  - 이미지 객체: N일 보관(예: 30/60/90일 중 선택)
  - 결과 데이터: N일 보관(예: 90일)
  - 삭제는 **MySQL 레코드 + MinIO 객체 동시 삭제**를 원칙으로 한다.

<br>

### ▍정리 실행 방식

- CronJob 또는 운영자 수동 실행으로  
  - 오래된 결과 레코드 정리  
  - 대응되는 MinIO 객체 동기 삭제  
  를 수행한다.

<br>

### ▍용량 임계치 운영

- 스토리지 사용량 임계치 도달 시  
  - 우선순위: 오래된 데이터부터 정리  
  - 장애 대응: 저장 실패 전 사전 정리 실행  

</details>

<br>

<details>
<summary><h3>7. 배포/릴리즈 운영 시나리오 (GitOps)</h3></summary>

<br>

### ▍배포 흐름

| Step | 흐름 |
|---:|---|
| 1 | Developer Git Push |
| 2 | GitLab CI: Build/Test → Container Image Push |
| 3 | GitLab Container Registry 저장 |
| 4 | ArgoCD Auto Sync |
| 5 | Helm Chart 기반 배포 적용 |
| 6 | Liveness/Readiness 통과 확인 후 정상 서비스 |

<br>

### ▍배포 검증 체크리스트

- `kubectl get pods -A`에서 CrashLoopBackOff 없음  
- `ai-serving` HPA 정상 동작  
- `/api/health` 정상  
- WebSocket 이벤트 정상 수신  
- Prometheus/Grafana 대시보드 메트릭 수집 확인  

</details>

<br>

<details>
<summary><h3>8. 장애 대응 운영 시나리오</h3></summary>

<br>

### ▍AI Serving 장애

- Circuit Breaker Open → 재시도/폴백  
- Pod 재기동/스케일 아웃(HPA)  
- 원인 분석: 로그/메트릭 확인  

<br>

### ▍스토리지 장애

- MySQL: 백업/복구 기반 대응 (PoC 범위)  
- MinIO: 객체 접근 불가 시 업로드/조회 제한 발생 → 복구 후 재처리  

<br>

### ▍관측 장애

- 관측은 독립 namespace로 격리  
- 서비스 자체는 계속 운영 가능  
- 복구 후 알림/대시보드 정상화  

</details>


<br>
<br>

<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [화면 설계서](https://github.com/msp-architect-2026/kim-minji/wiki/UI-Design-Specification) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [개발 환경](https://github.com/msp-architect-2026/kim-minji/wiki/Development-Environment) |