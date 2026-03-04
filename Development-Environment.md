## ▍요약


본 프로젝트는 **Apple Silicon 기반 ARM64 온프레미스 환경**에서
<br>
멀티노드 k3s 클러스터를 직접 구성하여 
<br>
AI 추론 서비스의 실제 운영 가능성을 검증하기 위해 설계되었다.

- 물리 장비 2대 기반 멀티노드 구성
- ARM64 네이티브 개발 및 배포 환경
- 역할 기반 IDE 분리 전략
- Docker + k3s + GitOps 기반 일관된 실행 환경

---

<details>
<summary><h3/strong>1. 하드웨어 개발 환경 (Hardware Environment)</h3/strong></summary>

### Primary Host

| 항목 | 사양 |
|------|------|
| 모델 | MacBook Pro M5 |
| CPU | 10-core |
| GPU | 10-core |
| RAM | 32GB |
| SSD | 1TB |
| 아키텍처 | ARM64 Apple Silicon |
| macOS | Tahoe 26.2 |
| 용도 | Control Plane + 주요 Worker + CI/CD + 일부 서비스 |

<br>

### Secondary Host

| 항목 | 사양 |
|------|------|
| 모델 | MacBook Air M2 |
| CPU | 8-core |
| GPU | 10-core |
| RAM | 16GB |
| SSD | 512GB |
| 아키텍처 | ARM64 Apple Silicon |
| macOS | Sequoia 15.7.4 |
| 용도 | AI Worker Node 전용 또는 보조 Worker |

<br>

### 가상화 및 OS 환경

| 항목 | 내용 |
|------|------|
| 가상화 | UTM 기반 Ubuntu VM |
| VM OS | Ubuntu 22.04 LTS |
| 아키텍처 | ARM64 |
| 클러스터 구성 | Multi-Node k3s |

> 모든 Kubernetes Node는 ARM64 기반 Ubuntu VM 상에서 실행된다.

<br>

</details>

<br>


<details>
<summary><h3/strong>2. Kubernetes 및 인프라 환경</h3/strong></summary>

<br>

### 클러스터 구성

| 항목 | 내용 |
|------|------|
| Distribution | k3s |
| Cluster 형태 | Multi-Node |
| 배포 방식 | Helm + GitOps |
| 오토스케일링 | HPA |
| Ingress | NGINX Ingress |

<br>

### 노드 역할 분배

| 물리 장비 | Kubernetes 역할 | 주요 워크로드 |
|------------|----------------|----------------|
| MacBook Pro M5 | Control Plane + Worker | ArgoCD, Ingress, React, Spring Boot |
| MacBook Air M2 | AI Worker Node | FastAPI, HPA |

<br>

### Namespace 구성

| Namespace | 용도 |
|-----------|------|
| `application` | <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black"/> / <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white"/> |
| `ai-serving` | <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/> / <img src="https://img.shields.io/badge/HPA-326CE5?style=flat-square&logo=kubernetes&logoColor=white"/> |
| `storage` | <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/> / <img src="https://img.shields.io/badge/MinIO-C72E49?style=flat-square"/> |
| `monitoring` | <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white"/> / <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white"/> |
| `infra` | <img src="https://img.shields.io/badge/NGINX%20Ingress-009639?style=flat-square&logo=nginx&logoColor=white"/> / TLS |
| `gitops` | <img src="https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white"/> |

<br>

</details>

<br>

<details>
<summary><h3/strong>3. 소프트웨어 개발 환경 (Software Development Environment)</h3/strong></summary>

<br>

### Backend 개발 환경

| 항목 | 내용 |
|------|------|
| IDE | IntelliJ IDEA 2024.3.2.2 (Ultimate Edition) |
| 언어 | Java 17 |
| Framework | Spring Boot 3.3.4 |
| 빌드 도구 | Gradle |
| ORM | JPA / Hibernate |
| Circuit Breaker | Resilience4j |
| API 테스트 | Postman |
| 실행 방식 | ARM64 Docker Container |

<br>

### AI Serving 개발 환경

| 항목 | 내용 |
|------|------|
| IDE | PyCharm 2025.1.1.1 |
| 언어 | Python 3.11 |
| Framework | FastAPI |
| ML Framework | TensorFlow / Keras |
| 모델 형식 | .h5 (CNN 9-Class Model) |
| 가상환경 | venv 기반 독립 환경 |
| 실행 방식 | ARM64 Docker Container |

<br>

### Frontend 개발 환경

| 항목 | 내용 |
|------|------|
| IDE | VS Code |
| Framework | React 18+ |
| 언어 | TypeScript |
| 상태 관리 | React Hooks |
| 통신 | REST API + WebSocket (STOMP) |
| 패키지 매니저 | npm |

<br>

</details>

<br>

<details>
<summary><h3/strong>4. 공통 개발 도구</h3/strong></summary>

<br>

| 영역 | 도구 |
|------|------|
| Container | <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/> |
| Kubernetes CLI | <img src="https://img.shields.io/badge/kubectl-326CE5?style=flat-square&logo=kubernetes&logoColor=white"/> |
| Package Manager | <img src="https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white"/> |
| Git | <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/> |
| CI | <img src="https://img.shields.io/badge/GitLab%20CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white"/> |
| CD | <img src="https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white"/> |
| 모니터링 | <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white"/> + <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white"/> |

<br>

</details>

<br>

<details>
<summary><h3/strong>5. 개발 환경 설계 원칙</h3/strong></summary>

<br>

1. ARM64 네이티브 환경 유지  
2. IDE 역할 분리 전략  
3. 컨테이너 기반 실행 환경 일관성 확보  
4. 로컬 개발 환경과 Kubernetes 운영 환경 구조 동일화  
5. GitOps 기반 선언형 배포 구조 유지  
6. AI 워크로드 전용 노드 격리 전략 적용  

<br>

</details>

<br>


<details>
<summary><h3>6. 외부 서비스 환경 (External Services)</h3></summary>

| 서비스 | 방식 | 비고 |
|--------|------|------|
| GitLab | Cloud SaaS (gitlab.com) | 코드 저장소 / CI 파이프라인 / Container Registry |
| GitLab Runner | Self-hosted (Node 2에 등록) | ARM64 빌드 대응 |

> GitLab은 자체 서버에 설치하지 않고 **gitlab.com 클라우드를 사용**한다.  
> Runner만 Node 2(MacBook Air M2)에 직접 설치하여 ARM64 빌드를 수행한다.

</details>


<br>

