

> 본 시스템은 웨이퍼 결함 이미지를 분석하는  
> **AI 기반 웨이퍼 결함 분석 플랫폼**으로,  
> 컨테이너 기반 마이크로서비스 구조와  
> **Kubernetes 기반 멀티노드 클러스터 환경**에서 운영된다.

<br>

전체 시스템은 Frontend, Backend, AI Serving, Data Layer,  
Monitoring/Logging, 그리고 GitOps 기반 배포 파이프라인으로 구성되는  
**AI-Infra 통합 아키텍처**를 따른다.

각 서비스는 컨테이너 형태로 패키징되어 Kubernetes 클러스터에서 독립적으로 실행되며,  
서비스 간 통신은 Kubernetes Service와 HTTP 기반 API를 통해 이루어진다.

---

<details>
<summary><h3>1. System Architecture</h3></summary>

<br>




<p align="center">
  <img src="https://github.com/user-attachments/assets/6b511c56-7154-4a21-be4c-bfb2aadc49b3" width="85%">
</p>

<br>


본 시스템은 웨이퍼 결함 이미지를 입력으로 받아  
AI 모델을 통해 결함 패턴을 분류하고, 그 결과를 사용자에게 제공하는  
AI 기반 분석 플랫폼으로 설계되었다.

전체 시스템은 다음과 같은 주요 구성 요소로 이루어진다.

- 사용자 인터페이스 계층 (Frontend)
- API 및 오케스트레이션 계층 (Backend)
- AI 추론 계층 (AI Serving)
- 데이터 저장 계층 (Object Storage / Database)
- Kubernetes 기반 인프라 계층
- 모니터링 및 로깅 계층
- CI/CD 및 GitOps 배포 파이프라인

각 서비스는 컨테이너로 패키징되어 Kubernetes 클러스터에서 독립적으로 실행되며,  
서비스 간 통신은 HTTP 기반 API와 Kubernetes Service를 통해 수행된다.

이러한 구조를 통해 다음과 같은 설계 목표를 달성한다.

- 서비스별 독립 배포
- AI 워크로드와 일반 서비스 워크로드 분리
- 운영 자동화 및 선언형 배포
- 모니터링과 로깅 기반 운영 가시성 확보

</details>

<br>

<details>
<summary><h3>2. Cluster Architecture</h3></summary>

<br>



본 시스템은 Kubernetes 기반 멀티노드 클러스터 환경에서 운영된다.  
클러스터는 k3s 배포판을 사용하여 구축되었으며,  
Apple Silicon 기반 ARM64 온프레미스 환경에서도 안정적으로 동작할 수 있도록 설계하였다.

클러스터는 역할에 따라 다음과 같이 구성된다.

| Node | Role |
|-----|-----|
| Control Plane Node | Kubernetes API Server 및 클러스터 제어 |
| Worker Node | Frontend / Backend / Storage / GitLab 실행 |
| AI Node | AI Inference 서비스 실행 |

AI 추론 서비스는 상대적으로 높은 CPU 및 메모리 사용량을 가지므로  
일반 서비스와 분리된 노드에서 실행되도록 설계하였다.

이러한 구조는 다음과 같은 장점을 가진다.

- AI 워크로드와 일반 애플리케이션 워크로드 분리
- 노드 간 리소스 경쟁 최소화
- AI 추론 계층의 독립적 확장 기반 확보
- 서비스 장애 영향 범위 최소화

### 클러스터 설계 특징

- k3s 기반 경량 멀티노드 클러스터 구성
- AI 서비스 전용 노드 분리
- 서비스 성격에 따른 워크로드 배치
- GitOps 및 모니터링 스택을 포함한 통합 운영 구조

</details>

<br>

<details>
<summary><h3>3. Namespace Architecture</h3></summary>

<br>



본 시스템은 워크로드 성격에 따라 Kubernetes Namespace를 분리하여 운영한다.  
Namespace 분리는 리소스 격리, 운영 가독성 확보, 접근 제어 정책 적용을 위한 기본 단위로 사용된다.

구성된 Namespace는 다음과 같다.

| Namespace | 역할 |
|---|---|
| application | Frontend, Backend |
| ai-serving | AI Inference 서비스 |
| storage | MySQL, MinIO, Backup Job |
| infra | Ingress 및 클러스터 공통 인프라 |
| gitops | Argo CD |
| monitoring | Prometheus, Grafana, Loki |

### 설계 의도

- 애플리케이션 계층과 AI 계층 분리
- 스토리지 계층 분리
- 운영 인프라와 서비스 워크로드 분리
- NetworkPolicy 적용 범위 명확화
- 장애 발생 시 영향 범위 최소화

이와 같은 Namespace 구조를 통해  
서비스 계층별 책임을 명확히 하고, 운영 및 보안 정책 적용을 단순화하였다.

</details>

<br>

<details>
<summary><h3>4. Service Architecture</h3></summary>

<br>

<p align="center">
  <a href="https://github.com/user-attachments/assets/3fa4ec55-b050-4478-b43d-045c1625759d">
    <img src="https://github.com/user-attachments/assets/3fa4ec55-b050-4478-b43d-045c1625759d" width="85%">
  </a>
</p>

본 시스템은 서비스별 책임을 분리한 마이크로서비스 구조로 설계되었다.

외부 요청은 Ingress를 통해 각 서비스로 전달되며,  
클러스터 내부에서는 Backend를 중심으로 AI Serving 및 Data Layer와 연동된다.

### 외부 접근 구조

```text
User
↓
Ingress
├─ Frontend
├─ Backend
├─ AI Serving
└─ Grafana
```

### 내부 서비스 통신 구조

```text
Frontend → Backend
Backend → AI Serving
Backend → MySQL
Backend → MinIO
AI Serving → MinIO
```

각 서비스의 역할은 다음과 같다.

| Component | 역할 |
|---|---|
| Frontend | 사용자 인터페이스 제공, 업로드/조회 화면 제공 |
| Backend | API 요청 처리, AI 추론 요청 오케스트레이션, 결과 저장 및 조회 |
| AI Serving | CNN 기반 웨이퍼 결함 패턴 분류 수행 |
| Object Storage (MinIO) | 업로드 이미지 및 모델 파일 저장 |
| Database (MySQL) | 분석 결과 및 메타데이터 저장 |
| Grafana | 운영 상태 및 메트릭/로그 시각화 |

Backend 서비스는 시스템의 중심 오케스트레이션 계층으로 동작한다.  
즉, 사용자 요청을 처리하고, 업로드된 이미지 데이터를 저장하며,  
AI Serving에 추론 요청을 전달하고, 반환된 결과를 저장 및 조회하는 역할을 수행한다.

AI Serving은 독립적인 서비스로 분리되어  
AI 모델 업데이트, 리소스 분리, 스케일링을 유연하게 수행할 수 있도록 설계하였다.

</details>

<br>

<details>
<summary><h3>5. AI Inference Pipeline</h3></summary>

<br>


웨이퍼 결함 분석 과정은 다음과 같은 단계로 이루어진다.

1. 사용자가 웹 인터페이스를 통해 웨이퍼 이미지를 업로드한다.
2. Frontend는 Backend API에 분석 요청을 전달한다.
3. Backend는 업로드된 이미지를 Object Storage에 저장한다.
4. Backend는 저장된 이미지의 위치 정보를 포함하여 AI Serving 서비스에 추론 요청을 전달한다.
5. AI Serving 서비스는 Object Storage에서 이미지를 로드하고 CNN 모델을 통해 결함 유형을 분석한다.
6. AI Serving은 예측 클래스와 confidence score를 Backend로 반환한다.
7. Backend는 분석 결과를 Database에 저장한다.
8. 사용자는 결과 조회 API를 통해 과거 분석 결과를 확인할 수 있다.

### 파이프라인 설계 특징

- 이미지 데이터와 분석 결과를 분리 저장
- AI 모델 추론 계층 분리
- Backend를 중심으로 한 서비스 오케스트레이션 구조
- AI 서비스 독립 배포 및 확장 가능

이 구조를 통해 AI 추론 서비스는 독립적으로 확장 가능하며,  
모델 변경 시 애플리케이션 전체에 미치는 영향을 최소화할 수 있다.

</details>

<br>

<details>
<summary><h3>6. Deployment Architecture</h3></summary>

<br>


시스템 배포는 Git 기반 CI/CD와 GitOps 파이프라인을 통해 관리된다.

배포 흐름은 다음과 같다.

```text
Developer
↓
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

이후 GitOps 저장소의 배포 정의(Helm values / manifests)가 업데이트되면  
Argo CD가 이를 감지하여 클러스터 상태를 원하는 상태로 동기화한다.

### 배포 설계 특징

- 선언형 배포(Declarative Deployment)
- Git 기반 형상관리
- 빌드와 배포 단계 분리
- 자동 동기화 기반 운영

또한 인프라 계층과 애플리케이션 계층은 동기화 정책을 구분하여 운영한다.

- 애플리케이션 계층: auto-sync 중심
- 인프라 계층: prune / self-heal 포함한 엄격한 동기화

이를 통해 배포 자동화와 운영 안정성을 함께 확보하였다.

</details>

<br>

<details>
<summary><h3>7. Observability Architecture</h3></summary>

<br>



시스템 운영 상태를 관측하기 위해  
메트릭 기반 모니터링과 로그 수집 시스템을 함께 구성하였다.

구성 요소는 다음과 같다.

| Component | 역할 |
|---|---|
| Prometheus | 애플리케이션 및 인프라 메트릭 수집 |
| Grafana | 대시보드 시각화 |
| Loki | 로그 저장 |
| Promtail | Kubernetes 로그 수집 |
| Node Exporter | 노드 수준 자원 메트릭 수집 |
| Kube-State-Metrics | Kubernetes 리소스 상태 수집 |

### 메트릭 수집 구조

- Backend: `/actuator/prometheus`
- AI Serving: `/metrics`
- Node: CPU, Memory, Disk
- Kubernetes: Pod / Deployment / Replica 상태

### 운영 가시성 확보 항목

- 서비스 상태 확인
- 요청 처리율 및 응답시간 확인
- AI 추론 서비스 상태 확인
- 노드 리소스 사용량 확인
- 애플리케이션 로그 기반 장애 분석

Grafana는 메트릭 대시보드와 로그 대시보드를 통합 제공하여  
운영자가 시스템 상태를 하나의 관측 계층에서 확인할 수 있도록 한다.

</details>

<br>

<details>
<summary><h3>8. Network Architecture</h3></summary>

<br>



본 시스템은 Kubernetes 클러스터 내부에서 서비스 간 통신이 이루어지는  
내부 네트워크 구조(Cluster Networking)와  
사용자 요청을 처리하는 외부 접근 경로(Ingress Network)로 구성된다.

Kubernetes 네트워크는 Pod 간 통신이 가능하도록 CNI(Container Network Interface)를 통해 구성되며,  
각 서비스는 Kubernetes Service 리소스를 통해 클러스터 내부에서 접근 가능하도록 설정된다.

또한 외부 사용자 요청은 Ingress를 통해 클러스터 내부 서비스로 전달된다.

### 네트워크 구성 계층

시스템의 네트워크 흐름은 다음과 같은 구조를 가진다.

```text
User
↓
Ingress Controller
├─ Frontend Service
├─ Backend Service
├─ AI Serving Service
└─ Grafana Service
```

```text
Backend Service → AI Serving Service
Backend Service → MinIO Service
Backend Service → MySQL Service
AI Serving Service → MinIO Service
```

### 주요 네트워크 구성 요소

| Component | 역할 |
|---|---|
| Ingress Controller | 외부 HTTP 요청을 클러스터 내부 서비스로 전달 |
| Service | Pod 그룹에 대한 안정적인 네트워크 엔드포인트 제공 |
| Pod Network | Pod 간 통신을 위한 클러스터 내부 네트워크 |
| CNI (Calico) | Kubernetes Pod 네트워크 구현 및 NetworkPolicy 기반 통신 제어 |
| CoreDNS | 클러스터 내부 DNS 해석 |

### 네트워크 동작 흐름

1. 사용자는 브라우저를 통해 시스템 도메인으로 접속한다.
2. 외부 요청은 Ingress Controller를 통해 각 서비스로 라우팅된다.
3. Frontend는 Backend API와 통신하여 업로드 및 조회 요청을 전달한다.
4. Backend는 내부 Service를 통해 AI Serving 및 Storage 계층과 통신한다.
5. AI Serving은 Storage 계층에서 입력 데이터를 참조하여 추론을 수행한다.
6. 결과는 Backend를 통해 사용자에게 반환된다.

### 네트워크 설계 특징

- Kubernetes Service를 통한 내부 통신 추상화
- Ingress 기반 외부 접근 경로 제공
- Calico 기반 Pod 네트워크 및 정책 제어 (VXLAN, Pod 10.42.0.0/16, tigera-operator를 ArgoCD로 관리 — Infra 설계 "CNI 설계" 참고)
- 서비스 간 역할 기반 통신 분리

또한 클러스터 내부에서는 CoreDNS custom 설정을 통해  
내부 GitLab Registry 도메인을 해석할 수 있도록 구성하여  
클러스터 내부 이미지 pull 및 CI/CD 연계를 지원한다.

</details>

<br>

<details>
<summary><h3>9. Resilience & Scalability Architecture</h3></summary>

<br>



본 시스템은 AI 추론 서비스의 부하 증가 및 장애 상황에 대응하기 위해  
확장성과 장애 격리 구조를 함께 고려하여 설계하였다.

### 확장성 구조

- AI Serving 계층은 HPA를 통해 수평 확장이 가능하도록 구성하였다.
- AI 워크로드는 별도 노드에 배치하여 일반 서비스와 리소스를 분리하였다.
- 서비스 계층 분리를 통해 특정 서비스만 독립적으로 확장 가능하도록 설계하였다.

### 장애 대응 구조

- Kubernetes Probe를 통해 서비스 상태를 점검한다.
- 장애 발생 시 Pod 재시작 및 자가 치유(Self-Healing)가 가능하다.
- Backend 계층에는 Circuit Breaker를 적용하여 AI Serving 장애가 전체 시스템으로 전파되지 않도록 설계하였다.
- AI Serving은 Readiness Probe를 통해 모델 로딩 완료 이후에만 트래픽을 수신하도록 구성하였다.

### 설계 효과

- 부하 증가 시 AI 계층의 유연한 확장
- 장애 전파 최소화
- Cold Start 구간 안정성 확보
- 운영 안정성 향상

이와 같은 구조를 통해 단순한 추론 API가 아니라  
운영 가능한 AI 서비스 플랫폼으로서의 안정성과 확장성을 확보하였다.

</details>

<br>

<br>
<br>
<br>
<br>


---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [요구사항 및 제약](https://github.com/msp-architect-2026/kim-minji/wiki/Requirements-and-Constraints) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [로드맵](https://github.com/msp-architect-2026/kim-minji/wiki/Roadmap) |