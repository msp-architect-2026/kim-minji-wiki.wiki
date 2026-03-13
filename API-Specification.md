## ▍Flow Overview (E2E Sequence)

<img width="700" height="804" alt="image" src="https://github.com/user-attachments/assets/34eda611-5d5f-440a-b57f-97803aae652d" />


<br>
<br>


<details>
<summary><h3>0. 공통 규칙</h3></summary>

<br>

### ▍기본 통신 정책

| 항목 | 내용 |
|------|------|
| 기본 포맷 | JSON |
| 외부 노출 | Spring Boot (/api/*) |
| 내부 통신 | ClusterIP |
| AI Serving | 외부 접근 불가 |
| WebSocket | STOMP over WebSocket |

---

### ▍Base URL 정책

| 구분 | URL |
|------|------|
| Public API | https://&lt;domain&gt;/api/* |
| Internal AI API | http://ai-serving:8000 |
| WebSocket | wss://&lt;domain&gt;/ws |

---

### ▍식별자 / 버전 정책

| 항목 | 규칙 |
|------|------|
| imageId | UUID (RFC 4122) |
| requestId | Optional 추적 ID |
| modelVersion | Semantic Versioning |

---

### ▍상태 전이 (Image Lifecycle)

| 단계 | 설명 |
|------|------|
| UPLOADED | 업로드 완료 |
| STORED | MinIO 저장 완료 |
| INFERRED | AI 추론 완료 |
| PERSISTED | DB 저장 완료 |
| PUBLISHED | WebSocket 발행 완료 |
| FAILED_VALIDATION | 파일 검증 실패 |
| FAILED_INFERENCE | 추론 실패 |
| FAILED_STORAGE | 저장 실패 |

---

### ▍파일 업로드 정책

| 항목 | 값 |
|------|------|
| 허용 확장자 | png, jpg, jpeg |
| 최대 크기 | 10MB |
| 검증 | MIME 타입 검증 |
| Object Key 규칙 | wafer/{yyyy}/{mm}/{dd}/{imageId}.png |

---

### ▍Resilience 정책

| 항목 | 설정 |
|------|------|
| Timeout | 2초 |
| Retry | 2회 |
| Circuit Breaker | 실패율 50% |
| Open Duration | 30초 |
| Bulkhead | 동시 20건 |

</details>

<br>






<details>
<summary><h3>1. AI Serving API (FastAPI)</h3></summary>

AI 서버는 imageId를 기반으로 내부 MinIO에서 이미지를 조회한다.
<br>

| 항목 | 값 |
|------|------|
| Namespace | ai-serving |
| External Access | ❌ |
| Base URL | http://ai-serving:8000 |

---


### ▍POST /predict

| 구분 | 내용 |
|------|------|
| 목적 | AI 추론 수행 |
| Method | POST |
| Content-Type | application/json |

#### ▍Request Body

```json
{
  "imageId": "uuid",
  "requestId": "optional-string"
}
```

#### ▍Response (200 OK)

```json
{
  "prediction": "Edge-Ring",
  "confidence": 0.95,
  "probabilities": {},
  "modelVersion": "wafer-cnn-v1.0.0",
  "inferenceTimeMs": 127
}
```

---

### ▍Error Codes

| HTTP | 의미 |
|------|------|
| 400 | Invalid request |
| 422 | Image processing failed |
| 500 | Internal error |
| 503 | Model not ready |

---

### ▍Health / Metrics

| Endpoint | 목적 |
|----------|------|
| GET /health | Liveness |
| GET /health/ready | Readiness |
| GET /metrics | Prometheus 수집 |

</details>

<br>

<details>
<summary><h3>2. Application API (Spring Boot)</h3></summary>

<br>

| 항목 | 값 |
|------|------|
| Namespace | application |
| Base Path | /api |
| External Access | ✅ |

---

### ▍POST /api/images

| 항목 | 내용 |
|------|------|
| 목적 | 이미지 업로드 및 추론 시작 |
| Method | POST |
| Content-Type | multipart/form-data |

#### ▍Request Fields

| Field | Type | Required |
|------|------|----------|
| file | File | O |
| source | string | X |
| lotId | string | X |

#### ▍Response (202 Accepted)

```json
{
  "imageId": "uuid",
  "requestId": "optional-tracking-id",
  "status": "UPLOADED",
  "message": "Inference scheduled"
}
```

---

### ▍GET /api/images

| 항목 | 내용 |
|------|------|
| 목적 | 결과 목록 조회 |
| Query | page, size |

#### ▍Response

```json
{
  "content": [],
  "page": 0,
  "size": 10,
  "totalElements": 120
}
```

---

### ▍GET /api/images/{imageId}

| 항목 | 내용 |
|------|------|
| 목적 | 단건 조회 |
| Path Variable | imageId |

#### ▍Response

```json
{
  "imageId": "uuid",
  "prediction": "Edge-Ring",
  "confidence": 0.95,
  "modelVersion": "wafer-cnn-v1.0.0",
  "createdAt": "2026-02-25T10:22:10Z"
}
```

---

### ▍GET /api/health

```json
{ "status": "UP" }
```

</details>

<br>

<details>
<summary><h3>3. WebSocket (STOMP)</h3></summary>

<br>

| 항목 | 값 |
|------|------|
| Endpoint | /ws |
| Topic | /topic/predictions |
| Protocol | STOMP |

#### ▍Payload

```json
{
  "imageId": "uuid",
  "prediction": "Edge-Ring",
  "confidence": 0.95,
  "modelVersion": "wafer-cnn-v1.0.0"
}
```

<br>

</details>

<br>

<details>
<summary><h3>4. Slack Notification</h3></summary>

<br>

| 조건 | confidence ≥ 0.90 |
|------|------------------|

#### ▍Payload

```json
{
  "text": "[AI Alert] Edge-Ring detected (confidence: 0.95)"
}
```

<br>

</details>

<br>

<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [AI 모델 설계](https://github.com/msp-architect-2026/kim-minji/wiki/AI-Model-Architecture-&-Training-Strategy) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [데이터 모델 및 ERD](https://github.com/msp-architect-2026/kim-minji/wiki/Data-Model-and-ERD) |