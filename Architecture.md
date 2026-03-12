## ▍System Architecture

> 본 시스템은 웨이퍼 결함 이미지를 분석하는  
> **AI 기반 분석 플랫폼**으로, 컨테이너 기반 마이크로서비스 구조와  
> **Kubernetes 기반 클러스터 환경**에서 운영된다.

전체 시스템은 AI 추론 서비스, 백엔드 서비스, 데이터 저장 계층,  
모니터링 시스템, 그리고 GitOps 기반 배포 파이프라인을 포함하는  
**AI-Infra 통합 아키텍처**로 구성되어 있다.

각 서비스는 컨테이너 형태로 패키징되어 Kubernetes 클러스터에서 독립적으로 실행되며  
서비스 간 통신은 HTTP 기반 API를 통해 이루어진다.

---

<details>
<summary><h3>1. System Architecture</h3></summary>

<br>


(아키텍처 사진)


본 시스템은 웨이퍼 결함 이미지를 분석하는 AI 기반 분석 플랫폼으로,  
컨테이너 기반 마이크로서비스 구조와 Kubernetes 기반 클러스터 환경에서 운영된다.

전체 시스템은 다음과 같은 주요 구성 요소로 이루어진다.

- 사용자 인터페이스 (Frontend)
- API 서비스 계층 (Backend)
- AI 추론 서비스 (AI Serving)
- 데이터 저장 계층 (Object Storage / Database)
- Kubernetes 기반 인프라 환경
- 모니터링 및 로깅 시스템
- CI/CD 및 GitOps 배포 파이프라인

각 서비스는 컨테이너로 패키징되어 Kubernetes 클러스터에서 독립적으로 실행되며  
서비스 간 통신은 HTTP 기반 API를 통해 이루어진다.

</details>

<br>

<details>
<summary><h3>2. Cluster Architecture</h3></summary>

<br>

(사진)

본 시스템은 Kubernetes 기반 멀티노드 클러스터 환경에서 운영된다.  
클러스터는 k3s 배포판을 사용하여 구축되었으며, 경량 환경에서도 안정적으로 동작하도록 설계되었다.

클러스터는 다음과 같은 노드 역할로 구성된다.

| Node | Role |
|-----|-----|
| Control Plane | Kubernetes API Server 및 클러스터 제어 |
| Worker Node | Backend / Frontend 서비스 실행 |
| AI Node | AI Inference 서비스 실행 |

AI 추론 서비스는 상대적으로 높은 CPU 연산이 필요하기 때문에  
일반 서비스와 분리된 노드에서 실행될 수 있도록 설계하였다.

이러한 구조는 다음과 같은 장점을 가진다.

- AI 워크로드와 일반 서비스 워크로드 분리
- 리소스 경쟁 최소화
- 서비스 확장성 확보

</details>

<br>

<details>
<summary><h3>3. Service Architecture</h3></summary>

<br>


(사진)


시스템은 계층형 서비스 구조로 설계되었다.

```
User
↓
Frontend (React)
↓
Backend API (Spring Boot)
↓
AI Inference Service (FastAPI)
↓
Data Layer (MinIO / MySQL)
```

각 서비스의 역할은 다음과 같다.

| Component | 역할 |
|---|---|
| Frontend | 사용자 인터페이스 제공 |
| Backend | API 요청 처리 및 서비스 로직 수행 |
| AI Serving | AI 모델 기반 결함 분석 수행 |
| Object Storage | 웨이퍼 이미지 저장 |
| Database | 분석 결과 및 메타데이터 저장 |

Backend 서비스는 시스템의 중심 역할을 수행하며  
AI 추론 요청을 관리하고 결과 데이터를 저장 및 조회하는 기능을 제공한다.

AI Serving 서비스는 독립적인 마이크로서비스 형태로 운영되어  
AI 모델 업데이트 및 확장이 용이하도록 설계되었다.

</details>

<br>

<details>
<summary><h3>4. AI Inference Pipeline</h3></summary>

<br>

(사진)

웨이퍼 결함 분석 과정은 다음과 같은 단계로 이루어진다.

1. 사용자가 웨이퍼 이미지를 업로드한다.
2. Frontend는 Backend API로 업로드 요청을 전달한다.
3. Backend는 업로드된 이미지를 Object Storage에 저장한다.
4. Backend는 AI Serving 서비스에 추론 요청을 전달한다.
5. AI Serving 서비스는 CNN 모델을 통해 결함 유형을 분석한다.
6. 분석 결과는 Backend로 반환된다.
7. Backend는 분석 결과를 Database에 저장한다.
8. 사용자는 분석 결과를 조회할 수 있다.

이 구조를 통해 AI 추론 서비스는 독립적으로 확장 가능하며  
AI 모델 업데이트 시 시스템 전체에 영향을 최소화할 수 있다.

</details>

<br>

<details>
<summary><h3>5. Deployment Architecture</h3></summary>

<br>

(사진)

시스템 배포는 GitOps 기반 파이프라인을 통해 관리된다.

배포 흐름은 다음과 같다.

```
Git Repository
↓
GitLab CI Pipeline
↓
Container Registry
↓
Argo CD
↓
Kubernetes Cluster
```

CI 파이프라인은 애플리케이션 이미지를 빌드하고  
Container Registry에 저장한다.

Argo CD는 Git Repository의 Kubernetes 매니페스트를 기준으로  
클러스터 상태를 자동으로 동기화한다.

이를 통해 다음과 같은 장점을 얻을 수 있다.

- 선언형 인프라 관리
- 자동화된 배포
- 롤백 및 버전 관리 용이

</details>

<br>

<details>
<summary><h3>6. Observability Architecture</h3></summary>

<br>

시스템 운영 상태를 관측하기 위해  
메트릭 기반 모니터링과 로그 수집 시스템을 구축하였다.

구성 요소는 다음과 같다.

| Component | 역할 |
|---|---|
| Prometheus | 메트릭 수집 |
| Grafana | 대시보드 시각화 |
| Loki | 로그 저장 |
| Promtail | 로그 수집 |

이러한 관측 시스템을 통해 다음과 같은 운영 가시성을 확보할 수 있다.

- 서비스 상태 확인
- 성능 모니터링
- 장애 원인 분석

</details>

<br>



<details>
<summary><h3>7. Network Architecture</h3></summary>

<br>

본 시스템은 Kubernetes 클러스터 내부에서 서비스 간 통신이 이루어지는  
내부 네트워크 구조(Cluster Networking)와  
사용자 요청을 처리하는 외부 접근 경로(Ingress Network)로 구성된다.

Kubernetes 네트워크는 Pod 간 통신이 가능하도록 CNI(Container Network Interface)를 통해 구성되며,  
각 서비스는 Kubernetes Service 리소스를 통해 클러스터 내부에서 접근 가능하도록 설정된다.

또한 외부 사용자 요청은 Ingress를 통해 클러스터 내부 서비스로 전달된다.

### 네트워크 구성 계층

시스템의 네트워크 흐름은 다음과 같은 구조를 가진다.

```
User
↓
Ingress Controller
↓
Frontend Service
↓
Backend Service
↓
AI Serving Service
↓
Data Layer (MinIO / MySQL)
```

### 주요 네트워크 구성 요소

| Component | 역할 |
|---|---|
| Ingress Controller | 외부 HTTP 요청을 클러스터 내부 서비스로 전달 |
| Service | Pod 그룹에 대한 안정적인 네트워크 엔드포인트 제공 |
| Pod Network | Pod 간 통신을 위한 클러스터 내부 네트워크 |
| CNI (Calico) | Kubernetes Pod 네트워크 구현 |

### 네트워크 동작 흐름

1. 사용자는 웹 브라우저를 통해 시스템에 접속한다.  
2. 외부 요청은 Ingress Controller를 통해 클러스터 내부 서비스로 전달된다.  
3. Ingress는 요청을 Frontend 서비스로 라우팅한다.  
4. Frontend는 Backend API로 요청을 전달한다.  
5. Backend는 AI Serving 서비스에 추론 요청을 전달한다.  
6. AI Serving 서비스는 분석 결과를 Backend로 반환한다.  
7. Backend는 데이터 저장 계층(MinIO / MySQL)과 통신하여 데이터를 저장한다.

### 네트워크 설계 특징

본 시스템의 네트워크 구조는 다음과 같은 특징을 가진다.

- 서비스 간 통신을 Kubernetes Service를 통해 추상화
- Pod 네트워크 기반 서비스 간 직접 통신 지원
- Ingress 기반 외부 접근 경로 제공
- AI 워크로드 노드 분리를 통한 네트워크 트래픽 분산

이러한 네트워크 구조를 통해 클러스터 내부 서비스 간 안정적인 통신을 유지하고  
외부 사용자 요청을 효율적으로 처리할 수 있도록 설계하였다.

</details>

<br>