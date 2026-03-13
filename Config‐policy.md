

## ▍요약

본 프로젝트의 환경 설정은 Kubernetes Secret/ConfigMap + Helm values + GitOps(ArgoCD)를 기준으로 관리한다. 
<br>
민감 정보는 Git에 직접 저장하지 않고 **Secret으로 분리**하며, 서비스별 설정은 **namespace 단위로 격리**한다.

- 설정 소스: Helm values (환경별), ConfigMap, Secret
- 민감정보: Secret (DB/MinIO/Slack/Webhook/Token 등)
- 배포 연동: ArgoCD가 values/manifest 변경을 감지하여 자동 반영
- 운영 기준: **"Git에는 선언과 템플릿, Secret에는 값"** 원칙 유지

---

<details>
<summary><h3>1. 환경 설정 관리 원칙</h3></summary>

<br>

### ▍설정 분류 기준

| 구분 | 저장 위치 | 예시 |
|---|---|---|
| 비민감 설정 | ConfigMap / Helm values | 로그레벨, API base path, feature flag |
| 민감 설정 | Secret | DB 비밀번호, MinIO Key, Slack Webhook |
| 런타임 파라미터 | Deployment env / args | profile, worker 수, timeout |
| 배포 설정 | Helm values | image tag, resources, HPA, affinity |

<br>

### ▍GitOps 적용 규칙

| 항목 | 규칙 |
|---|---|
| Git에 올리는 것 | Chart 템플릿, values(민감값 제외), App 정의 |
| Git에 올리면 안 되는 것 | Secret 값(비밀번호/키/토큰) |
| 배포 반영 방식 | Git 변경 → ArgoCD Sync |
| Rollback | Git/ArgoCD Revision 기반 |

<br>

</details>

<br>

<details>
<summary><h3>2. Namespace별 환경 설정 범위</h3></summary>

<br>

| Namespace | 주요 설정 범위 |
|---|---|
| `application` | Spring Boot/React 환경변수, WebSocket/REST endpoint |
| `ai-serving` | FastAPI 모델 경로/버전, HPA, inference timeout |
| `storage` | MySQL/MinIO 계정/버킷/DB명 |
| `monitoring` | Prometheus scrape, Grafana datasource |
| `infra` | Ingress host/TLS secret |
| `gitops` | ArgoCD repo credential, sync policy |

<br>

</details>

<br>

<details>
<summary><h3>3. 공통 환경 변수/키 규칙 (Naming Convention)</h3></summary>

<br>

### ▍공통 키 규칙

| 규칙 | 예시 |
|---|---|
| 대문자 + 언더스코어 | `MYSQL_HOST`, `MINIO_BUCKET_RAW` |
| 서비스 접두어 사용 | `SPRING_`, `AI_`, `MINIO_` |
| URL은 명시적 구분 | `*_BASE_URL`, `*_ENDPOINT` |
| Timeout 단위 포함 | `*_TIMEOUT_MS` |

<br>

### ▍공통 메타 키

| 키 | 목적 |
|---|---|
| `APP_ENV` | 환경 구분(dev/prod) |
| `APP_VERSION` | 배포 버전 표기 |
| `REQUEST_ID_HEADER` | 트레이싱(선택) |

<br>

</details>

<br>

<details>
<summary><h3>4. Spring Boot (application) 환경 설정</h3></summary>

<br>

### ▍ConfigMap (비민감)

| Key | 예시 값 | 설명 |
|---|---|---|
| `SPRING_PROFILES_ACTIVE` | `dev` | 실행 프로파일 |
| `SERVER_PORT` | `8080` | 서버 포트 |
| `LOG_LEVEL` | `INFO` | 로그 레벨 |
| `AI_SERVING_BASE_URL` | `http://ai-serving.ai-serving.svc.cluster.local:8000` | FastAPI 내부 주소 |
| `MINIO_ENDPOINT` | `http://minio.storage.svc.cluster.local:9000` | MinIO 내부 주소 |
| `MYSQL_HOST` | `mysql.storage.svc.cluster.local` | MySQL Host |
| `MYSQL_PORT` | `3306` | MySQL Port |
| `WEBSOCKET_ENDPOINT` | `/ws` | WS 엔드포인트 |

<br>

### ▍Secret (민감)

| Key | 설명 |
|---|---|
| `MYSQL_USERNAME` | MySQL 계정 |
| `MYSQL_PASSWORD` | MySQL 비밀번호 |
| `MINIO_ACCESS_KEY` | MinIO Access Key |
| `MINIO_SECRET_KEY` | MinIO Secret Key |
| `SLACK_WEBHOOK_URL` | Slack 알림 Webhook (옵션) |

<br>

### ▍필수 체크 항목

| 항목 | 기준 |
|---|---|
| DB 연결 | `/api/health`에서 MySQL OK |
| Object Storage 연결 | `/api/health`에서 MinIO OK |
| AI 연결 | `/api/health`에서 FastAPI OK |
| Circuit Breaker | AI 장애 시 Open 동작 확인 |

<br>

</details>

<br>

<details>
<summary><h3>5. FastAPI (ai-serving) 환경 설정</h3></summary>

<br>

### ▍ConfigMap (비민감)

| Key | 예시 값 | 설명 |
|---|---|---|
| `AI_MODEL_PATH` | `/models/wafer_model.h5` | 모델 파일 경로 |
| `AI_MODEL_VERSION` | `wafer-cnn-v1.0.0` | 모델 버전 |
| `AI_INFERENCE_TIMEOUT_MS` | `3000` | 추론 timeout |
| `AI_LOG_LEVEL` | `INFO` | 로그 레벨 |
| `METRICS_ENABLED` | `true` | Prometheus 메트릭 노출 여부 |

<br>

### ▍Secret (민감, 선택)

| Key | 설명 |
|---|---|
| `INTERNAL_AUTH_TOKEN` | 내부 호출 검증 토큰(선택) |

<br>

### ▍Probe 기준

| Probe | Endpoint | 기준 |
|---|---|---|
| Liveness | `GET /health` | 프로세스 생존 |
| Readiness | `GET /health/ready` | 모델 로딩 완료 |

<br>

</details>

<br>

<details>
<summary><h3>6. Storage (MySQL/MinIO) 환경 설정</h3></summary>

<br>

### ▍MySQL 설정 (storage)

| 항목 | 설정 위치 | 설명 |
|---|---|---|
| DB명 | values / init script | 예: `waferdb` |
| 계정/비번 | Secret | Root/User 분리 가능 |
| 인코딩 | values | utf8mb4 권장 |
| 백업 | 운영 문서 연계 | 백업/복구 섹션에서 정의 |

<br>

### ▍MinIO 설정 (storage)

| 항목 | 설정 위치 | 설명 |
|---|---|---|
| Access/Secret Key | Secret | 민감정보 |
| Bucket 이름 | values / init job | `wafer-raw`, `wafer-inference`, `wafer-archive` |
| 정책 | Bucket Policy | 읽기/쓰기 범위 제한 |

<br>

### ▍권장 Bucket Naming

| Bucket | 용도 |
|---|---|
| `wafer-raw` | 원본 이미지 저장 |
| `wafer-inference` | AI 추론 결과 저장 |
| `wafer-archive` | 장기 보관/아카이브 |

<br>

</details>

<br>

<details>
<summary><h3>7. Ingress/TLS (infra) 환경 설정</h3></summary>

<br>

### ▍Ingress 설정 항목

| 항목 | 설명 |
|---|---|
| Host | 도메인 기반 라우팅 |
| Path | `/`(React), `/api`(Spring), `/ws`(WebSocket) |
| TLS Secret | self-signed 또는 ACME(추후) |

<br>

### ▍TLS 운영 옵션

| 옵션 | 특징 |
|---|---|
| Self-signed | PoC/내부망 용도 |
| Let's Encrypt | 운영환경 확장 시 적용 |

<br>

</details>

<br>

<details>
<summary><h3>8. Monitoring (monitoring) 환경 설정</h3></summary>

<br>

### ▍Prometheus 설정

| 항목 | 설명 |
|---|---|
| scrape target | FastAPI `/metrics` |
| alert rule | (옵션) 오류율/지연/다운 탐지 |
| retention | PoC 기준 짧게 설정 가능 |

<br>

### ▍Grafana 설정

| 항목 | 설명 |
|---|---|
| datasource | Prometheus |
| dashboard | API latency, error rate, HPA, node resource |

<br>

</details>

<br>

<details>
<summary><h3>9. Helm values — 환경별 설정 예시(구조)</h3></summary>

<br>

> 실제 값은 프로젝트 레포 구조에 맞춰 적용한다. (민감값은 Secret로 분리)

| values key | 설명 |
|---|---|
| `image.repository` | 이미지 저장소 |
| `image.tag` | 배포 버전 |
| `resources.requests/limits` | 리소스 제한 |
| `env.*` | ConfigMap 매핑 |
| `secretEnv.*` | Secret 매핑 |
| `hpa.*` | HPA 기준 |
| `nodeAffinity/taints` | AI 전용 노드 격리 |

<br>

</details>

<br>

<details>
<summary><h3>10. 환경 설정 검증 체크리스트</h3></summary>

<br>

### ▍배포 직후

| 검증 항목 | 확인 방법 |
|---|---|
| ConfigMap/Secret 존재 | `kubectl get cm,secret -n <ns>` |
| Pod env 주입 확인 | `kubectl describe pod <pod> -n <ns>` |
| 서비스 연결 | `/api/health` |
| AI readiness | `GET /health/ready` |
| MinIO 업로드/조회 | 이미지 업로드 테스트 |
| MySQL 저장/조회 | 결과 목록 조회 테스트 |
| WebSocket 이벤트 | 실시간 결과 반영 확인 |
| Metrics | Prometheus에서 target up |

<br>

</details>

<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [배포 구조 설계](https://github.com/msp-architect-2026/kim-minji/wiki/Deployment-Architecture) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [환경 설정 구현](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Config%E2%80%90imp) |