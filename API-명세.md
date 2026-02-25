
<details>
<summary><h3>0. 문서 범위 및 계층 구조</h3></summary>

### 계층 구조

```text
React Dashboard (External)

        ↓  HTTPS (Ingress)

Spring Boot API (External)

        ↓  HTTP (Cluster internal)

FastAPI AI Serving (Internal Only)

        ↑
MinIO (Storage) / MySQL (DB)

```

<br>

### 운영 원칙


* FastAPI는 클러스터 내부 전용(Internal Only) 으로 외부 직접 접근 차단

* Spring Boot는 외부 요청을 수신하고, 업로드/저장/추론/저장/이벤트 발행을 오케스트레이션

* WebSocket(STOMP)으로 대시보드에 실시간 이벤트 Push

</details>

<br>


<details> <summary><h3>1. Base URL / 헤더 / 버전 정책</h3></summary>


### Base URLs
Service | Internal URL | External URL (via Ingress)
-- | -- | --
FastAPI | http://fastapi-service.ai-serving:8000 | N/A (internal only)
Spring Boot | http://backend-service.application:8080 | https://&lt;domain&gt;/api
React Dashboard | http://frontend-service.application:3000 | https://&lt;domain&gt;/


<br>

### Common Headers

Header | Value | Note
-- | -- | --
Content-Type | application/json | Default
Content-Type | multipart/form-data | Image upload
X-Request-ID | UUID v4 | Request tracing (auto-generated)

</body></html>


### API Versioning
* 현재 v1 운영

* URL prefix 없이 직접 경로 사용

* Breaking Change 발생 시 /api/v2 도입

<br>

</details>

<br>


<details> <summary><h3>2. 공통 모델 및 규칙</h3></summary>

### 날짜/시간 포맷
* API 응답의 시간 필드는 ISO 8601(UTC) 사용

`"createdAt": "2025-02-22T14:30:00.000Z"`


