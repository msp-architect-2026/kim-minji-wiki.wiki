## Tech Stack (역할/종류/선정 근거)

### 인프라
| Layer | Tech | 책임 | 선정 근거 |
|---|---|---|---|
| Orchestration | ![k3s](https://img.shields.io/badge/k3s-326CE5?style=flat-square&logo=kubernetes&logoColor=white) | 멀티노드 Kubernetes 클러스터 구성/운영 | 경량 배포로 온프레미스 VM에서 멀티노드 구성에 적합 |
| CNI / Network | ![Calico](https://img.shields.io/badge/Calico-EE0000?style=flat-square&logo=calico&logoColor=white) | Pod 네트워크 + NetworkPolicy 기반 트래픽 제어 | 멀티노드 환경에서 정책 기반 제어 지원에 유리 |
| Ingress | ![NGINX Ingress](https://img.shields.io/badge/NGINX_Ingress-009639?style=flat-square&logo=nginx&logoColor=white) | 외부 트래픽 진입점(라우팅), TLS Termination | K8s Ingress 운영 표준에 가깝고 리버스 프록시 성능이 우수 |
| Autoscaling | ![HPA](https://img.shields.io/badge/HPA-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![metrics-server](https://img.shields.io/badge/metrics--server-326CE5?style=flat-square&logo=kubernetes&logoColor=white) | 부하 기반 replica 자동 확장/축소 | 운영형 스케일링 검증을 위한 기본 구성요소 |

<br/>

### 배포
| Layer | Tech | 책임 | 선정 근거 |
|---|---|---|---|
| Packaging | ![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white) | 배포 템플릿(Chart) + 환경별 values 관리 | 재현성과 유지보수성을 높이는 배포 표준화 |
| GitOps CD | ![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white) | Git 기준 선언형 배포, Auto Sync/롤백 흐름 | GitOps 표준 도구로 운영 자동화에 적합 |
| CI | ![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white) ![Runner](https://img.shields.io/badge/Runner-FC6D26?style=flat-square&logo=gitlab&logoColor=white) | 빌드/테스트/이미지 푸시 자동화 | Pipeline as Code로 배포 흐름 표준화 가능 |
| Registry | ![GitLab Registry](https://img.shields.io/badge/GitLab_Registry-FC6D26?style=flat-square&logo=gitlab&logoColor=white) | 컨테이너 이미지 저장/배포 연계 | CI/CD와 통합된 사설 레지스트리 운영에 적합 |

<br/>

### 관측
| Layer | Tech | 책임 | 선정 근거 |
|---|---|---|---|
| Metrics | ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) | 노드/Pod/서비스 메트릭 수집 | K8s 환경 표준에 가까운 Pull 기반 수집/PromQL |
| Visualization | ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) | 대시보드 시각화 및 알림 통합 | 실시간 대시보드 구성과 운영 공유에 유리 |

<br/>

### 데이터
| Layer | Tech | 책임 | 선정 근거 |
|---|---|---|---|
| Object Storage | ![MinIO](https://img.shields.io/badge/MinIO-C72E49?style=flat-square&logo=minio&logoColor=white) | 이미지/아티팩트 객체 저장(S3 호환) | 온프레미스에서 S3 호환 객체 스토리지를 경량으로 운영 |
| DB | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) | 추론 결과/메타데이터 영속 저장 | 트랜잭션 안정성과 Spring Boot(JPA) 연동이 용이 |

<br/>

### 애플리케이션
| Layer | Tech | 책임 | 선정 근거 |
|---|---|---|---|
| AI Serving | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) | CNN 추론 API 서빙(멀티 레플리카) | 경량 서빙에 적합, 배포 단위 분리에 유리 |
| Backend | ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) | 품질검사 흐름 오케스트레이션/API | 서비스 구조화 및 운영 관점 확장에 유리 |
| Frontend | ![React](https://img.shields.io/badge/React_(Vite)-61DAFB?style=flat-square&logo=react&logoColor=black) | 결과 조회/시각화 대시보드 UI | SPA/컴포넌트 기반으로 실시간 UI 확장에 유리 |

<br/>

### 보안
| Layer | Tech | 책임 | 선정 근거 |
|---|---|---|---|
| Secret 관리 | ![K8s Secret](https://img.shields.io/badge/K8s_Secret-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Sealed Secrets](https://img.shields.io/badge/Sealed_Secrets-326CE5?style=flat-square&logo=kubernetes&logoColor=white) | 민감정보 GitOps 운영(암호화/복호화 흐름) | GitOps 환경에서 시크릿을 안전하게 버전관리하기 위함 |
| Access Control | ![RBAC](https://img.shields.io/badge/RBAC-Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) | 최소권한 기반 리소스 접근 제어 | Kubernetes 표준 접근제어로 운영 통제에 적합 |
| TLS | ![TLS](https://img.shields.io/badge/TLS-NGINX_Ingress-009639?style=flat-square&logo=nginx&logoColor=white) | 외부 트래픽 암호화(셀프사인 → 확장 가능) | 실습/운영 난이도가 낮고 온프레미스에 현실적 |


<br>
<br>


---


## API Spec

### Architecture Overview

| Layer | Service | Responsibility |
|-------|----------|----------------|
| AI Serving | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) | CNN 9-class inference |
| Application | ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) | Upload, Orchestration, Statistics |
| Storage | ![MinIO](https://img.shields.io/badge/MinIO-C72E49?style=flat-square&logo=minio&logoColor=white) | Image Object Storage |
| Database | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) | Inference Result Persistence |
| Frontend | ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) | Dashboard UI |



### FastAPI (AI Serving - Internal Only)

![FastAPI](https://img.shields.io/badge/FastAPI-AI_Serving-009688?style=flat-square&logo=fastapi&logoColor=white)
![Internal Only](https://img.shields.io/badge/Access-Internal_Only-red?style=flat-square)

<br>

- Namespace: `ai-serving`  
- External Access: ❌ (Spring Boot only)

<br>

#### Endpoints

| Method | Path | Purpose |
|--------|------|----------|
| ![POST](https://img.shields.io/badge/POST-0052CC?style=flat-square&logoColor=white) | `/predict` | Run inference |
| ![GET](https://img.shields.io/badge/GET-28A745?style=flat-square&logoColor=white) | `/health` | Liveness probe |
| ![GET](https://img.shields.io/badge/GET-28A745?style=flat-square&logoColor=white) | `/health/ready` | Model readiness |
| ![GET](https://img.shields.io/badge/GET-28A745?style=flat-square&logoColor=white) | `/metrics` | Prometheus metrics |

<br>

#### POST `/predict`

<br>

#### Request
```json
{
  "imageUrl": "string",
  "imageId": "uuid",
  "requestId": "optional"
}
```

<br>

#### Response (200)
```json
{
  "prediction": "Edge-Ring",
  "confidence": 0.95,
  "modelVersion": "wafer-cnn-v1.0.0",
  "inferenceTimeMs": 127
}
```

<br>

#### Error Codes

| Code | Meaning |
|------|----------|
| ![400](https://img.shields.io/badge/400-Bad_Request-red?style=flat-square) | Invalid request |
| ![422](https://img.shields.io/badge/422-Unprocessable-yellow?style=flat-square) | Image processing failed |
| ![500](https://img.shields.io/badge/500-Internal_Error-darkred?style=flat-square) | Internal error |
| ![503](https://img.shields.io/badge/503-Service_Unavailable-orange?style=flat-square) | Model not ready |

---

### Spring Boot (Application Layer)

![Spring Boot](https://img.shields.io/badge/Spring_Boot-Application_Layer-6DB33F?style=flat-square&logo=springboot&logoColor=white)

<br>

- Base Path: `/api/*`

<br>

Core Endpoints

| Method | Path | Description |
|--------|------|-------------|
| ![POST](https://img.shields.io/badge/POST-0052CC?style=flat-square) | `/api/images` | Upload + Inference |
| ![GET](https://img.shields.io/badge/GET-28A745?style=flat-square) | `/api/images` | List results |
| ![GET](https://img.shields.io/badge/GET-28A745?style=flat-square) | `/api/images/{id}` | Detail |
| ![DELETE](https://img.shields.io/badge/DELETE-DC3545?style=flat-square) | `/api/images/{id}` | Delete record |
| ![GET](https://img.shields.io/badge/GET-28A745?style=flat-square) | `/api/images/stats` | Summary statistics |
| ![GET](https://img.shields.io/badge/GET-28A745?style=flat-square) | `/api/health` | Service health |

<br>

### POST `/api/images`

<br>

- Content-Type: `multipart/form-data`

<br>

#### Request Fields

| Field | Type | Required |
|-------|------|----------|
| file | MultipartFile | Yes |
| source | string | No |
| lotId | string | No |

<br>

#### Processing Flow

```
Validate → Upload(MinIO) → FastAPI → Save(MySQL)
→ WebSocket Push → Slack Alert (confidence ≥ 0.90)
```

<br>

#### Status Codes

| Code | Meaning |
|------|----------|
| ![201](https://img.shields.io/badge/201-Created-brightgreen?style=flat-square) | Success |
| ![400](https://img.shields.io/badge/400-Bad_Request-red?style=flat-square) | Invalid file |
| ![413](https://img.shields.io/badge/413-Payload_Too_Large-yellow?style=flat-square) | File too large |
| ![422](https://img.shields.io/badge/422-Unprocessable-yellow?style=flat-square) | Processing failed |
| ![502](https://img.shields.io/badge/502-Bad_Gateway-orange?style=flat-square) | AI response error |
| ![503](https://img.shields.io/badge/503-Service_Unavailable-orange?style=flat-square) | AI unavailable |



### GET `/api/images`

Supports pagination and filtering:

```
?page=0
&size=20
&prediction=Edge-Ring
&defectDetected=true
&startDate=ISO8601
```



### GET `/api/images/stats`

Returns:

- totalInspected  
- totalDefectDetected  
- defectRate  
- avgConfidence  
- avgInferenceTimeMs  

---

### WebSocket Events

![WebSocket](https://img.shields.io/badge/WebSocket-STOMP-blue?style=flat-square)

<br>

- Endpoint: `ws://<domain>/ws`  
- Protocol: STOMP over WebSocket  

<br>

| Topic | Description |
|--------|-------------|
| `/topic/predictions` | New inference result |
| `/topic/alerts` | High-confidence defect |
| `/topic/stats` | Statistics update |
| `/topic/system` | System events |

---

### Defect Classes (9-Class)

![9-Class](https://img.shields.io/badge/Defect-9_Class-6C757D?style=flat-square)

<br>

none · Center · Donut · Edge-Loc · Edge-Ring · Loc · Near-full · Random · Scratch

---

### Standard Error Format

```json
{
  "timestamp": "...",
  "status": 400,
  "code": "INVALID_FILE_FORMAT",
  "message": "...",
  "path": "/api/images",
  "requestId": "..."
}
```

---

### ERD

<img width="1182" height="996" alt="image" src="https://github.com/user-attachments/assets/c32860b7-3c38-47a3-91d9-432a6df50db4" />

---

## References
<br>
추가 예정