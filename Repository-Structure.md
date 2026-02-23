# Repository Structure

![Frontend](https://img.shields.io/badge/Frontend-React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Backend](https://img.shields.io/badge/Backend-Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![AI](https://img.shields.io/badge/AI-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![GitOps](https://img.shields.io/badge/GitOps-Helm%20%2B%20ArgoCD-0F1689?style=flat-square&logo=helm&logoColor=white)

---

## Overview

| Area | Badge | Directory | What it contains | Notes |
|---|---|---|---|---|
| Frontend | ![React](https://img.shields.io/badge/React-UI-61DAFB?style=flat-square&logo=react&logoColor=black) | `frontend/` | React(Vite) UI + API 연동 | Ingress로 외부 노출 |
| Backend | ![Spring](https://img.shields.io/badge/Spring_Boot-API-6DB33F?style=flat-square&logo=springboot&logoColor=white) | `wafer-backend/` | Orchestration + Stats + WebSocket | Public API `/api/**` |
| AI Serving | ![FastAPI](https://img.shields.io/badge/FastAPI-AI_Serving-009688?style=flat-square&logo=fastapi&logoColor=white) | `fastapi-ai-serving/` | Predict/Health/Metrics + Model Loader | Cluster internal only |
| GitOps | ![ArgoCD](https://img.shields.io/badge/ArgoCD-Applications-EF7B4D?style=flat-square&logo=argo&logoColor=white) ![Helm](https://img.shields.io/badge/Helm-Charts-0F1689?style=flat-square&logo=helm&logoColor=white) | `helm-charts/` | Helm Charts + ArgoCD Applications | Desired State 관리 |

---

## 1) FastAPI (AI Serving)

![Internal](https://img.shields.io/badge/SCOPE-Internal_Only-333333?style=flat-square)
![Predict](https://img.shields.io/badge/Endpoint-POST%20%2Fpredict-27AE60?style=flat-square)
![Health](https://img.shields.io/badge/Endpoint-GET%20%2Fhealth*-2F80ED?style=flat-square)
![Metrics](https://img.shields.io/badge/Endpoint-GET%20%2Fmetrics-F2994A?style=flat-square)

### Key folders

| Path | Badge | Purpose |
|---|---|---|
| `app/api/` | ![API](https://img.shields.io/badge/API-Endpoints-555?style=flat-square) | REST endpoints (`/predict`, `/health*`) |
| `app/core/` | ![Core](https://img.shields.io/badge/Core-Config%20%26%20Metrics-777?style=flat-square) | config + Prometheus metrics |
| `app/model/` | ![Model](https://img.shields.io/badge/Model-Loader%20%26%20Inference-009688?style=flat-square) | model loader + inference logic |
| `app/schema/` | ![Schema](https://img.shields.io/badge/Schema-DTO-888?style=flat-square) | request/response schemas |
| `app/util/` | ![Util](https://img.shields.io/badge/Util-MinIO%20I%2FO-444?style=flat-square) | MinIO image download/utilities |
| `data/` | ![Artifact](https://img.shields.io/badge/Artifact-Model_File-6C757D?style=flat-square) | model artifact (e.g., `.h5`) |

<details>
<summary><b>Full Tree</b> (click to expand)</summary>

```bash
fastapi-ai-serving/
├── app/
│   ├── main.py                  # FastAPI 엔트리포인트
│   ├── api/
│   │   ├── predict.py           # POST /predict
│   │   └── health.py            # GET /health, /health/ready
│   ├── core/
│   │   ├── config.py            # 환경변수 (MinIO URL 등)
│   │   └── metrics.py           # Prometheus 메트릭
│   ├── model/
│   │   ├── loader.py            # CNN 모델 로딩 (startup 시)
│   │   └── predict.py           # 추론 로직
│   ├── schema/
│   │   ├── request.py           # ImageUrlRequest
│   │   └── response.py          # PredictionResponse
│   └── util/
│       └── image_downloader.py  # MinIO 이미지 다운로드
├── data/
│   └── wafer_defect_model.h5    # 모델 파일
├── Dockerfile
├── requirements.txt
└── tests/
```

</details>

---

## 2) Spring Boot (Application Layer)

![Public](https://img.shields.io/badge/SCOPE-Public_API-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Health](https://img.shields.io/badge/Endpoint-GET%20%2Fapi%2Fhealth-2F80ED?style=flat-square)
![Upload](https://img.shields.io/badge/Endpoint-POST%20%2Fapi%2Fimages-27AE60?style=flat-square)
![Stats](https://img.shields.io/badge/Endpoint-GET%20%2Fapi%2Fimages%2Fstats*-F46800?style=flat-square&logo=grafana&logoColor=white)
![WS](https://img.shields.io/badge/WebSocket-STOMP-9B51E0?style=flat-square)

### Key packages

| Package | Badge | Purpose |
|---|---|---|
| `controller/` | ![Controller](https://img.shields.io/badge/Controller-REST-6DB33F?style=flat-square) | Public APIs (`/api/images`, `/api/health`, `/api/images/stats/**`) |
| `service/` | ![Service](https://img.shields.io/badge/Service-Orchestration-2F80ED?style=flat-square) | FastAPI 호출, storage(MinIO), stats 집계 |
| `repository/` | ![Repo](https://img.shields.io/badge/Repository-JPA-555?style=flat-square) | JPA + 통계 쿼리 |
| `entity/` | ![Entity](https://img.shields.io/badge/Entity-DB_Model-777?style=flat-square) | DB entities |
| `config/` | ![Config](https://img.shields.io/badge/Config-CORS%2FWS%2FMinIO%2FCB-444?style=flat-square) | CORS, WebSocket(STOMP), MinIO client, Resilience(CB/Retry) |
| `exception/` | ![Exception](https://img.shields.io/badge/Exception-Global_Handler-EB5757?style=flat-square) | 통합 예외 처리 (`@RestControllerAdvice`) |
| `enums/` | ![Enums](https://img.shields.io/badge/Enums-Domain_Types-888?style=flat-square) | DefectType / UploadSource / ProcessingStatus |

<details>
<summary><b>Full Tree</b> (click to expand)</summary>

```bash
wafer-backend/
├── src/main/java/com/wafer/backend/
│   ├── WaferApplication.java
│   ├── config/
│   │   ├── CorsConfig.java
│   │   ├── RestTemplateConfig.java
│   │   ├── WebSocketConfig.java          # STOMP WebSocket 설정
│   │   ├── MinioConfig.java              # MinIO 클라이언트 빈
│   │   └── ResilienceConfig.java         # CircuitBreaker/Retry 설정
│   ├── controller/
│   │   ├── AiPredictionController.java   # POST /api/images
│   │   ├── AiRecordController.java       # GET/DELETE /api/images/**
│   │   ├── StatsController.java          # GET /api/images/stats/**
│   │   └── HealthController.java         # GET /api/health
│   ├── dto/
│   │   ├── request/
│   │   │   ├── PredictRequest.java       # FastAPI 호출용
│   │   │   └── ImageUploadRequest.java
│   │   └── response/
│   │       ├── AiPredictionResponse.java # FastAPI 응답 매핑
│   │       ├── AiRecordResponseDto.java  # 클라이언트 응답
│   │       ├── StatsResponse.java
│   │       ├── DailyStatsResponse.java
│   │       ├── DefectDistributionResponse.java
│   │       └── ErrorResponse.java        # 통합 에러 형식
│   ├── entity/
│   │   └── WaferImageEntity.java
│   ├── enums/
│   │   ├── DefectType.java               # 9-class enum
│   │   ├── UploadSource.java             # MANUAL/CRONJOB/SIMULATOR
│   │   └── ProcessingStatus.java         # COMPLETED/PENDING/FAILED
│   ├── exception/
│   │   ├── AiRequestSendException.java
│   │   ├── AiServerException.java
│   │   ├── FileProcessingException.java
│   │   ├── InvalidAiResponseException.java
│   │   └── GlobalExceptionHandler.java   # @RestControllerAdvice
│   ├── repository/
│   │   └── WaferImageRepository.java     # JPA + 통계 쿼리
│   ├── service/
│   │   ├── AiAnalysisService.java        # FastAPI 호출 + CB
│   │   ├── WaferImageService.java        # 오케스트레이션 로직
│   │   ├── StatsService.java             # 통계 집계
│   │   ├── NotificationService.java      # WebSocket + Slack
│   │   └── StorageService.java           # MinIO 업/다운로드
│   └── util/
│       ├── ImageFileValidator.java
│       └── MinIOUploader.java               
├── src/main/resources/
│   ├── application.yml
│   └── application-k8s.yml               # k8s 프로파일
├── Dockerfile
└── build.gradle
```

</details>

---

## 3) Helm Charts / GitOps Repo

![Helm](https://img.shields.io/badge/Helm-Charts-0F1689?style=flat-square&logo=helm&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-Applications-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Security](https://img.shields.io/badge/Security-NetworkPolicy-EE0000?style=flat-square&logo=calico&logoColor=white)
![Scale](https://img.shields.io/badge/Scale-HPA-326CE5?style=flat-square&logo=kubernetes&logoColor=white)

### Key directories

| Path | Badge | Purpose |
|---|---|---|
| `argocd/applications/` | ![AppCRD](https://img.shields.io/badge/ArgoCD-App_CRDs-EF7B4D?style=flat-square&logo=argo&logoColor=white) | Argo CD Application CRDs (sync 대상 정의) |
| `fastapi-ai/` | ![AIChart](https://img.shields.io/badge/Chart-AI_Serving-009688?style=flat-square&logo=fastapi&logoColor=white) ![HPA](https://img.shields.io/badge/HPA-Enabled-326CE5?style=flat-square&logo=kubernetes&logoColor=white) | AI Serving chart (HPA, NP, toleration 등) |
| `backend/` | ![BackendChart](https://img.shields.io/badge/Chart-Backend-6DB33F?style=flat-square&logo=springboot&logoColor=white) | Backend chart (service/ingress/config) |
| `frontend/` | ![FrontendChart](https://img.shields.io/badge/Chart-Frontend-61DAFB?style=flat-square&logo=react&logoColor=black) | Frontend chart (service/ingress) |
| `mysql/` | ![MySQL](https://img.shields.io/badge/Stateful-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) | MySQL chart (StatefulSet/PVC/secret) |
| `minio/` | ![MinIO](https://img.shields.io/badge/ObjectStorage-MinIO-C72E49?style=flat-square&logo=minio&logoColor=white) | MinIO chart |
| `monitoring/` | ![Prometheus](https://img.shields.io/badge/Monitoring-Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Monitoring-Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) | Prometheus/Grafana configs |

<details>
<summary><b>Full Tree</b> (click to expand)</summary>

```bash
helm-charts/
├── wafer-system/
│   └── Chart.yaml
├── fastapi-ai/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── deployment.yaml      # taint/toleration, 3 replicas
│       ├── service.yaml
│       ├── hpa.yaml
│       ├── networkpolicy.yaml   # application namespace만 허용
│       └── secret.yaml
├── backend/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── deployment.yaml
│       ├── service.yaml
│       ├── ingress.yaml
│       └── configmap.yaml
├── frontend/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── deployment.yaml
│       ├── service.yaml
│       └── ingress.yaml
├── mysql/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── statefulset.yaml
│       ├── pvc.yaml
│       ├── service.yaml
│       ├── secret.yaml
│       └── networkpolicy.yaml
├── minio/
│   └── templates/
├── monitoring/
│   ├── prometheus/
│   └── grafana/
└── argocd/
    └── applications/            # Argo CD Application CRDs
        ├── fastapi-ai.yaml
        ├── backend.yaml
        ├── frontend.yaml
        ├── mysql.yaml
        ├── minio.yaml
        └── monitoring.yaml
```

</details>