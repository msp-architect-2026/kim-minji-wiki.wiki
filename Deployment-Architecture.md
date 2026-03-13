## ▍요약
본 배포 구조는 GitLab CI/CD + GitLab Container Registry + ArgoCD(GitOps) + Helm을 기반으로,  <br>
이미지 빌드/푸시 → 선언형 배포 반영 → k3s 멀티노드 클러스터 반영까지의 전체 흐름을 정의한다. <br>

<br>

- CI: GitLab CI에서 ARM64 기준으로 이미지 빌드 및 Registry Push
> GitLab은 gitlab.com 클라우드 SaaS를 사용하며, Runner는 Node 2(MacBook Pro M5)에 self-hosted로 등록되어 있다.
- CD: ArgoCD가 Git 저장소의 Helm 변경사항을 감지하여 자동 Sync
- 배포 정의: Helm Chart로 템플릿화하고 환경별 values로 분리
- 운영 안정성: Liveness/Readiness + RollingUpdate + (AI) HPA 적용
- 격리 전략: `namespace` + `nodeAffinity/taint/toleration`로 영향 범위 최소화

<br>

<details>
<summary><h3>1. GitOps 기반 배포 흐름 (CI → Registry → CD)</h3></summary>

<br>

### ▍전체 흐름 (End-to-End)

<p align="center">
  <img src="https://github.com/user-attachments/assets/01af9c56-e7c3-487a-ba0b-4622443d0e72" width="90%" style="height: auto;" alt="System Architecture Diagram">
</p>


| 단계 | 이벤트 | 결과 |
|---:|---|---|
| 1 | Developer Git Push | GitLab Repo에 코드 반영 |
| 2 | GitLab CI Pipeline 실행 | Build/Test/Package 수행 |
| 3 | Docker Image Build | ARM64 또는 Multi-Arch 이미지 생성 |
| 4 | GitLab Container Registry Push | `:tag` 기준으로 이미지 저장 |
| 5 | Helm values/manifest 업데이트 | 배포 버전(태그) 변경사항 Git 반영 |
| 6 | ArgoCD Auto Sync | Git 상태와 Cluster 상태 일치화 |
| 7 | Kubernetes Rolling Update | 신규 Pod 교체 및 트래픽 전환 |
| 8 | 배포 검증 | health/hpa/websocket/metrics 확인 |

<br>

### ▍구성 요소 역할

| 구성 요소 | 역할 |
|---|---|
| <img src="https://img.shields.io/badge/GitLab-FC6D26?style=flat-square&logo=gitlab&logoColor=white"/> | 코드 저장소, 이슈/파이프라인 관리 |
| <img src="https://img.shields.io/badge/GitLab%20CI%2FCD-FC6D26?style=flat-square&logo=gitlab&logoColor=white"/> | CI 파이프라인 실행 및 자동화 |
| <img src="https://img.shields.io/badge/Container%20Registry-FC6D26?style=flat-square&logo=gitlab&logoColor=white"/> | 빌드된 컨테이너 이미지 저장소 |
| <img src="https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white"/> | GitOps CD, Auto Sync/롤백 |
| <img src="https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white"/> | 배포 템플릿(Chart) 및 values 관리 |
| <img src="https://img.shields.io/badge/k3s-FFC61C?style=flat-square&logo=kubernetes&logoColor=black"/> | 멀티노드 클러스터 실행 환경 |

<br>

</details>

<br>

<details>
<summary><h3>2. CI 구조 (GitLab CI) — 이미지 빌드/푸시 전략</h3></summary>

<br>

### ▍빌드 대상 이미지

| 이미지 | 태그 예시 | 배포 Namespace |
|---|---|---|
| Spring Boot Backend | `backend:v1.0.0` | `application` |
| React Dashboard | `frontend:v1.0.0` | `application` |
| FastAPI AI Serving | `ai-serving:v1.0.0` | `ai-serving` |

<br>

### ▍ARM64 / Multi-Arch 전략

| 구분 | 방식 | 적용 목적 |
|---|---|---|
| ARM64 Native Build | ARM64 Runner에서 빌드 | Apple Silicon/ARM64 환경 최적 |
| Multi-Arch Build | `docker buildx`로 `linux/arm64, linux/amd64` | x86 혼합 환경 대비(확장 대비) |

<br>

### ▍CI 산출물(Artifacts)

| 산출물 | 설명 |
|---|---|
| 컨테이너 이미지 | Registry에 Push되어 CD에서 Pull |
| Helm values 변경 PR/커밋 | 이미지 태그 변경을 GitOps로 반영 |
| 테스트 리포트 | CI 단계 품질 확인 목적 |

<br>

</details>

<br>

<details>
<summary><h3>3. CD 구조 (ArgoCD) — 선언형 배포 및 Sync 정책</h3></summary>

<br>

### ▍ArgoCD 운영 방식

| 항목 | 내용 |
|---|---|
| Sync Source | Git 저장소(Helm Chart + values) |
| Sync Mode | Auto Sync (권장) |
| Drift 관리 | Desired(Git) vs Live(Cluster) 비교/수정 |
| Rollback | Revision 기반 즉시 복구 가능 |

<br>

### ▍배포 반영 단위

| 단위 | 설명 |
|---|---|
| Application | ArgoCD Application 단위로 배포 범위 분리 |
| Namespace | `application / ai-serving / storage / monitoring / infra` 별로 분리 가능 |
| Helm Release | Chart 템플릿 기반 리소스 생성/관리 |

<br>

### ▍배포 검증 기준 (Sync 후)

| 체크 항목 | 확인 명령/대상 |
|---|---|
| Pod 상태 | `kubectl get pods -A` |
| Probe 정상 | Liveness/Readiness |
| 서비스 라우팅 | Ingress/SVC 확인 |
| HPA 동작 | `kubectl get hpa -n ai-serving` |
| 실시간 이벤트 | WebSocket 연결/수신 |
| 메트릭 | Prometheus/Grafana 수집 여부 |

<br>

</details>

<br>

<details>
<summary><h3>4. Helm 배포 정의 구조 (Chart/values 설계)</h3></summary>

<br>

### ▍Helm Chart 구조

| 경로 | 내용 |
|---|---|
| `charts/frontend/` | React (application) |
| `charts/backend/` | Spring Boot (application) |
| `charts/ai-serving/` | FastAPI + HPA (ai-serving) |
| `charts/mysql/` | MySQL (storage) |
| `charts/minIO/` | minIO (storage) |

> 모니터링쪽 나중에 수정

<br>

### ▍values 분리 전략

| 파일 | 목적 |
|---|---|
| `values.yaml` | 공통 기본값 |
| `values-dev.yaml` | 개발 환경 |
| `values-prod.yaml` | 운영/최종 발표 환경(가정) |

<br>

### ▍템플릿화 핵심 항목

| 항목 | 이유 |
|---|---|
| image.repository / image.tag | 버전 롤아웃/롤백 핵심 |
| resources requests/limits | 리소스 제어 |
| probes | 무중단 배포 안정성 |
| HPA values | 트래픽 대응 |
| nodeAffinity/taints | AI 전용 노드 격리 |

<br>

</details>

<br>

<details>
<summary><h3>5. Kubernetes 배포 정책 (Rollout/Probe/HPA/격리)</h3></summary>

<br>

### ▍배포 전략 (Rolling Update)

| 항목 | 적용 의도 |
|---|---|
| RollingUpdate | 무중단 교체 |
| Readiness Probe | 준비된 Pod만 트래픽 수신 |
| Liveness Probe | 비정상 Pod 자동 재기동 |

<br>

### ▍AI Serving 확장 정책 (HPA)

| 항목 | 내용 |
|---|---|
| 대상 | FastAPI Deployment |
| 기준 | CPU 사용률 기반 |
| 효과 | 트래픽 증가 시 자동 Replica 증가 |

<br>

### ▍AI 전용 노드 격리

| 정책 | 목적 |
|---|---|
| nodeAffinity | AI Pod가 지정 노드에만 배치 |
| taint/toleration | AI 외 워크로드 유입 방지 |
| namespace 분리 | 운영/보안 범위 분리 |

<br>

</details>

<br>

<details>
<summary><h3>6. 배포 경로 및 접근 구조 (Ingress/TLS)</h3></summary>

<br>

### ▍외부 접근 라우팅

| 구성 | 역할 |
|---|---|
| <img src="https://img.shields.io/badge/Nginx%20Ingress-009639?style=flat-square&logo=nginx&logoColor=white"/> | 외부 요청 라우팅 (단일 진입점) |
| TLS Termination | Ingress 레벨에서 TLS 처리 (HTTPS 종료 지점) |

<br>

### ▍Network Topology

본 프로젝트는 **단일 도메인(예: `wafer.local`)** 기준으로  
Ingress에서 **`/`(UI) + `/api`(REST) + `/ws`(WebSocket)** 를 라우팅하는 구조이다.

<br>

#### ▍External Topology (Browser → Ingress → Services)

- **Browser → Nginx Ingress Controller (HTTPS :443, TLS Termination)**
- **`/` → React Dashboard Service (HTTP :80)**
- **`/api` → Spring Boot Service (HTTP :8080)**
- **`/ws` → Spring Boot Service (HTTP :8080, WebSocket Upgrade)**

> 핵심: 브라우저의 API/WebSocket 호출은  
> **Browser → Ingress → Spring(`/api`, `/ws`)** 경유로 들어오며,  
> React는 UI 정적 리소스를 제공하는 역할로 분리된다.

<br>

#### ▍Internal Topology (Service → Service)

- **Spring Boot → FastAPI** : `POST /predict` (Inference Request)
- **Spring Boot → MinIO** : raw image store/read (HTTP :9000)
- **Spring Boot → MySQL** : result & metadata write/read (TCP :3306)
- **FastAPI → MinIO** : input image retrieve (HTTP :9000)

<br>

#### ▍Exposure & Port Map

| Component | Namespace | Service Type | Port | Exposed To |
|---|---|---:|---:|---|
| Nginx Ingress Controller | `infra` | (Controller) | 443 | External (Browser) |
| React Dashboard | `application` | ClusterIP | 80 | Ingress only |
| Spring Boot Backend | `application` | ClusterIP | 8080 | Ingress(`/api`,`/ws`) + internal |
| FastAPI (AI Serving) | `ai-serving` | ClusterIP | 8000 | Spring only |
| MinIO | `storage` | ClusterIP | 9000 | Spring / FastAPI only |
| MySQL | `storage` | ClusterIP | 3306 | Spring only |

<br>

#### ▍NetworkPolicy 허용 경로 체크

- Allow: **Ingress → React (80)**
- Allow: **Ingress → Spring (8080)**  ← `/api`, `/ws` 경유
- Allow: **Spring → FastAPI (8000)**
- Allow: **Spring → MinIO (9000)**
- Allow: **Spring → MySQL (3306)**
- Allow: **FastAPI → MinIO (9000)**
- Allow: **Prometheus → metrics endpoints** (필요 대상만)

> 위 경로 외 통신은 기본 Deny를 전제로 하며,  
> “외부 노출은 Ingress만” 유지한다.

<br>

#### ▍WebSocket 운영 주의사항 (Ingress)

- Ingress는 **WebSocket Upgrade 헤더를 통과**시켜야 한다.
- 장시간 연결을 위해 `proxy-read-timeout`, `proxy-send-timeout` 튜닝이 필요할 수 있다.

<br>

### ▍내부 호출 구조

| 통신 | 방식 |
|---|---|
| Spring Boot → FastAPI | Cluster 내부 서비스 호출 (REST) |
| Spring Boot → MySQL | 내부 네트워크 연결 |
| Spring Boot → MinIO | 내부 네트워크 연결 |

<br>

</details>

<br>

<details>
<summary><h3>7. 배포 운영 체크리스트 (Release Validation)</h3></summary>

<br>

### ▍배포 직후 확인

| 확인 항목 | 기준 |
|---|---|
| Pod CrashLoopBackOff 없음 | 전체 namespace 기준 |
| `/api/health` 정상 | MySQL/MinIO/FastAPI 상태 포함 |
| `/predict` 내부 호출 정상 | Spring Boot → FastAPI |
| 업로드 후 결과 저장 정상 | MySQL/MinIO 반영 확인 |
| WebSocket 실시간 반영 | React 화면 업데이트 |
| HPA 정상 | ai-serving 확장 가능 |
| 메트릭 수집 | Prometheus/Grafana 확인 |

<br>

### ▍장애 시 즉시 대응

| 상황 | 1차 대응 |
|---|---|
| 배포 후 오류 발생 | ArgoCD Rollback/Sync |
| AI 추론 장애 | FastAPI 로그/메트릭 확인, HPA/리소스 점검 |
| 스토리지 오류 | MySQL/MinIO Pod 상태 및 PVC 확인 |

<br>

</details>

<br>


<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [데이터 모델 및 ERD](https://github.com/msp-architect-2026/kim-minji/wiki/Data-Model-and-ERD) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [환경 설정 정책](https://github.com/msp-architect-2026/kim-minji/wiki/Config%E2%80%90policy) |

