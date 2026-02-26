<details>
<summary><h3>1. 기능 요구사항 (Functional Requirements)</h3></summary>

### ▍이미지 업로드

- 사용자는 웨이퍼 이미지를 업로드할 수 있어야 한다.
- 업로드된 이미지는 객체 스토리지(MinIO)에 저장되어야 한다.
- 업로드 요청은 API 서버(Spring Boot)를 통해 처리되어야 한다.
- 이미지 포맷은 사전에 정의된 형식(예: RGB 26x26x3)에 맞아야 한다.

<br>

### ▍AI 추론 처리

- 업로드된 이미지는 FastAPI 기반 AI 서빙으로 전달되어야 한다.
- AI 모델은 9-Class 결함 유형으로 분류해야 한다.
- 추론 결과는 예측 클래스와 confidence 값을 포함해야 한다.
- 추론 요청은 비동기 처리가 가능해야 한다.

<br>

### ▍결과 저장 및 조회

- 추론 결과는 DB(MySQL)에 저장되어야 한다.
- 사용자는 과거 추론 결과를 조회할 수 있어야 한다.
- 결과 조회는 REST API 기반으로 제공되어야 한다.
- 프론트엔드는 실시간 업데이트(WebSocket)를 지원해야 한다.

<br>

### ▍배포 및 운영 자동화

- 모든 애플리케이션은 컨테이너 이미지로 빌드되어야 한다.
- GitOps 방식으로 선언형 배포가 가능해야 한다.
- Argo CD를 통해 자동 동기화(Auto Sync)가 이루어져야 한다.
- Helm Chart 기반으로 환경별 설정 분리가 가능해야 한다.

</details>

<br>


<details>
<summary><h3>2. 비기능 요구사항 (Non-Functional Requirements)</h3></summary>


### ▍성능

- 단일 추론 요청은 실시간 응답이 가능해야 한다.
- HPA를 통해 CPU 기반 자동 스케일링이 가능해야 한다.
- 멀티 레플리카 구성 시 무중단 운영이 가능해야 한다.

<br>

### ▍가용성

- 서비스 계층(FastAPI / Spring Boot)은 다중 레플리카를 지원해야 한다.
- 장애 발생 시 Pod 재시작 및 자가 치유(Self-Healing)가 동작해야 한다.
- Circuit Breaker 기반 장애 전파 차단이 가능해야 한다.

<br>

### ▍보안

- 민감정보는 Kubernetes Secret으로 관리되어야 한다.
- Git 저장소에는 암호화된 상태(Sealed Secrets)로 커밋되어야 한다.
- Pod 간 통신은 NetworkPolicy 기반 최소 권한 통신 원칙을 따라야 한다.
- Ingress TLS Termination을 적용해야 한다.
- RBAC 기반 최소 권한 접근 제어가 적용되어야 한다.

<br>

### ▍관측 가능성 (Observability)

- Prometheus 기반 메트릭 수집이 가능해야 한다.
- Grafana 대시보드를 통해 실시간 상태 확인이 가능해야 한다.
- 주요 서비스 상태(UP/DOWN)를 확인할 수 있어야 한다.

</details>

<br>

<details>
<summary><h3>3. 환경 제약 조건 (Constraints)</h3></summary>


### ▍인프라 제약

- Apple Silicon(ARM64) 기반 환경에서 동작해야 한다.
- 온프레미스 환경을 전제로 설계되어야 한다.
- GPU 없이 CPU 기반 추론이 가능해야 한다.
- k3s 멀티노드 클러스터 환경을 사용해야 한다.

<br>

### ▍데이터 제약

- 실물 공정 장비 및 실제 생산 데이터는 사용하지 않는다.
- 공개 데이터셋 WM-811K(LSWMD)를 사용한다.
- 데이터는 디지털 트윈 기반 가상 생산 흐름으로 처리한다.

<br>

### ▍운영 범위 제약

- DB는 단일 인스턴스(PoC 범위)로 운영한다.
- 대규모 상용 트래픽 튜닝은 범위에 포함하지 않는다.
- 멀티 리전 및 DR 구성은 본 프로젝트 범위에 포함하지 않는다.

</details>

<br>

<details>
<summary><h3>4. 설계 전제 조건</h3></summary>


- 본 프로젝트는 “모델 성능 연구”가 아닌  
  “운영 중심 AI 인프라 설계 및 구현”을 목적으로 한다.
- 멀티노드 환경에서의 배포·보안·관측·자가치유 검증을 주요 목표로 한다.
- 향후 x86 및 GPU 서버로 확장 가능한 구조를 전제로 설계한다.

<br>

</details>

<br>