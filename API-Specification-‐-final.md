
Base URL: `http://api.wafer.local:32088`

---


### 공통 응답 형식

성공 응답은 각 엔드포인트 정의를 따른다.  
에러 응답은 HTTP 상태 코드와 함께 에러 메시지 문자열을 반환한다.

### 결함 클래스 목록

| 클래스 | 설명 |
|---|---|
| `Center` | 중앙 결함 |
| `Donut` | 도넛형 결함 |
| `Edge-Loc` | 엣지 로컬 결함 |
| `Edge-Ring` | 엣지 링 결함 |
| `Loc` | 로컬 결함 |
| `Near-full` | 거의 전체 결함 |
| `Random` | 무작위 결함 |
| `Scratch` | 스크래치 결함 |
| `none` | 정상 (결함 없음) |

---

<details>
<summary><h3>1. AI 추론</h3></summary>

웨이퍼 이미지를 업로드하면 결함 유형과 신뢰도를 반환한다.  
내부적으로 파일 유효성 검사 → MinIO 업로드 → AI 서빙 호출 → DB 저장 순서로 처리된다.

### POST /ai/predict

| 항목 | 내용 |
|---|---|
| Method | `POST` |
| Path | `/ai/predict` |
| Content-Type | `multipart/form-data` |
| 인증 | 없음 |

#### Request

| 파라미터 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `file` | `MultipartFile` | ✅ | 웨이퍼 이미지 파일 (PNG 권장) |

#### Response `200 OK`

```json
{
  "id": 42,
  "prediction": "Edge-Loc",
  "confidence": 0.9873
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| `id` | `Long` | DB에 저장된 추론 결과 ID |
| `prediction` | `String` | 예측된 결함 클래스 |
| `confidence` | `Double` | 예측 신뢰도 (0.0 ~ 1.0) |

#### 처리 흐름

```
1. 파일 유효성 검사 (ImageFileValidator)
2. MinIO wafer-images 버킷에 업로드 → objectKey 반환
3. AI 서빙(FastAPI)에 { bucket_name, object_key } 전송 → prediction, confidence 반환
4. wafer_image 테이블에 결과 저장 → id 반환
5. { id, prediction, confidence } 응답
```

#### 에러 응답

| 상태 코드 | 원인 |
|---|---|
| `400 Bad Request` | 파일 유효성 검사 실패 (`FileProcessingException`) |
| `503 Service Unavailable` | Circuit Breaker OPEN 상태 (AI 서버 일시 중단) |
| `500 Internal Server Error` | AI 서버 응답 오류, MinIO 업로드 실패 등 |

#### Circuit Breaker 동작

AI 서빙 호출은 Resilience4j Circuit Breaker(`aiServing`)로 보호된다.

| 상태 | 동작 |
|---|---|
| `CLOSED` | 정상 요청 처리 |
| `OPEN` | 즉시 차단, `503` 반환 (30초 후 자동 전환) |
| `HALF_OPEN` | 테스트 요청 3건 허용 후 상태 결정 |

- 슬라이딩 윈도우: 최근 10건 기준
- 실패율 50% 초과 시 OPEN 전환
- AI 서버 응답 타임아웃: 10초

</details>

---

<details>
<summary><h3>2. 추론 결과 조회</h3></summary>

저장된 웨이퍼 추론 결과를 조회한다.  
전체 목록, 페이지네이션 목록, 단건 상세 조회를 제공한다.

### GET /wafer/records

전체 추론 결과 목록을 반환한다. 정렬이나 페이지네이션 없이 전체를 반환하므로 주로 내부 처리용이다.

| 항목 | 내용 |
|---|---|
| Method | `GET` |
| Path | `/wafer/records` |

#### Response `200 OK`

```json
[
  {
    "id": 1,
    "filename": "wafer_sample.png",
    "filepath": "wafer-images/2026/03/07/uuid_example.png",
    "prediction": "Center",
    "confidence": 0.9612,
    "createdAt": "2026-03-07T10:23:45"
  }
]
```

| 필드 | 타입 | 설명 |
|---|---|---|
| `id` | `Long` | 추론 결과 ID |
| `filename` | `String` | 원본 파일명 |
| `filepath` | `String` | MinIO object key |
| `prediction` | `String` | 예측 결함 클래스 |
| `confidence` | `Double` | 예측 신뢰도 (0.0 ~ 1.0) |
| `createdAt` | `LocalDateTime` | 추론 시각 |

---

### GET /wafer/records/pages

검색·정렬·페이지네이션을 지원하는 추론 결과 목록 조회다. 프론트엔드 목록 화면에서 사용한다.

| 항목 | 내용 |
|---|---|
| Method | `GET` |
| Path | `/wafer/records/pages` |

#### Query Parameters

| 파라미터 | 타입 | 필수 | 기본값 | 설명 |
|---|---|---|---|---|
| `search` | `String` | ❌ | `""` | prediction 필드 검색어 (빈 값이면 전체 조회) |
| `page` | `int` | ❌ | `0` | 페이지 번호 (0-indexed) |
| `size` | `int` | ❌ | `10` | 페이지당 항목 수 |

#### 검색 동작

- `search`가 비어 있으면: `prediction` 전체 대상으로 최신순 정렬
- `search`에 값이 있으면: `prediction`을 대소문자 무시하여 완전 일치 검색

#### Response `200 OK`

```json
{
  "content": [
    {
      "id": 5,
      "filename": "wafer_005.png",
      "filepath": "wafer-images/2026/03/10/...",
      "prediction": "Loc",
      "confidence": 0.9401,
      "createdAt": "2026-03-10T14:55:00"
    }
  ],
  "pageable": {
    "pageNumber": 0,
    "pageSize": 10
  },
  "totalElements": 150,
  "totalPages": 15,
  "last": false,
  "first": true
}
```

Spring Data `Page<AiRecordResponseDto>` 구조를 그대로 반환한다.

---

### GET /wafer/records/{id}

단건 추론 결과 상세 조회다. 프론트엔드 상세 화면에서 사용한다.

| 항목 | 내용 |
|---|---|
| Method | `GET` |
| Path | `/wafer/records/{id}` |

#### Path Variables

| 파라미터 | 타입 | 설명 |
|---|---|---|
| `id` | `Long` | 조회할 추론 결과 ID |

#### Response `200 OK`

```json
{
  "id": 5,
  "filename": "wafer_005.png",
  "filepath": "wafer-images/2026/03/10/uuid_example.png",
  "prediction": "Loc",
  "confidence": 0.9401,
  "createdAt": "2026-03-10T14:55:00"
}
```

#### 에러 응답

| 상태 코드 | 원인 |
|---|---|
| `500 Internal Server Error` | 해당 ID 존재하지 않음 (`RuntimeException`) |

</details>

---

<details>
<summary><h3>3. 추론 결과 내보내기</h3></summary>

날짜 범위와 결함 유형으로 필터링한 추론 결과 목록을 반환한다.  
프론트엔드 CSV 내보내기 기능에서 사용한다.

### GET /wafer/records/export

| 항목 | 내용 |
|---|---|
| Method | `GET` |
| Path | `/wafer/records/export` |

#### Query Parameters

| 파라미터 | 타입 | 필수 | 기본값 | 설명 |
|---|---|---|---|---|
| `prediction` | `String` | ❌ | 없음 | 결함 유형 필터 (대소문자 무시) |
| `startDate` | `String` | ❌ | `2000-01-01` | 조회 시작일 (`yyyy-MM-dd`) |
| `endDate` | `String` | ❌ | 오늘 | 조회 종료일 (`yyyy-MM-dd`) |

- `startDate` 미입력 시 `2000-01-01T00:00:00`부터 조회
- `endDate` 미입력 시 현재 시각까지 조회
- `prediction` 미입력 시 모든 결함 유형 반환

#### Response `200 OK`

```json
[
  {
    "id": 3,
    "filename": "wafer_003.png",
    "filepath": "wafer-images/2026/03/08/...",
    "prediction": "Edge-Ring",
    "confidence": 0.9751,
    "createdAt": "2026-03-08T09:10:00"
  }
]
```

`AiRecordResponseDto` 목록을 반환한다. 날짜 내림차순 정렬.

</details>

---

<details>
<summary><h3>4. 통계</h3></summary>

전체 추론 결과를 집계한 통계 데이터를 제공한다.  
대시보드 KPI 카드, 일별 라인차트, 결함 분포 파이차트에서 사용한다.

### GET /wafer/stats

전체 추론 결과 집계 통계를 반환한다.

| 항목 | 내용 |
|---|---|
| Method | `GET` |
| Path | `/wafer/stats` |

#### Response `200 OK`

```json
{
  "totalCount": 500,
  "defectCount": 87,
  "defectRate": 17.4,
  "avgConfidence": 0.9512
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| `totalCount` | `long` | 전체 추론 건수 |
| `defectCount` | `long` | 결함 건수 (`prediction != "none"`) |
| `defectRate` | `double` | 결함률 (%) |
| `avgConfidence` | `double` | 전체 평균 신뢰도 (0.0 ~ 1.0) |

---

### GET /wafer/stats/daily

최근 N일간의 일별 추론 통계를 반환한다.

| 항목 | 내용 |
|---|---|
| Method | `GET` |
| Path | `/wafer/stats/daily` |

#### Query Parameters

| 파라미터 | 타입 | 필수 | 기본값 | 설명 |
|---|---|---|---|---|
| `days` | `int` | ❌ | `7` | 조회할 일수 (오늘로부터 N일 전 자정부터) |

#### Response `200 OK`

```json
[
  {
    "date": "2026-03-07",
    "totalCount": 45,
    "defectCount": 8,
    "defectRate": 17.78
  },
  {
    "date": "2026-03-08",
    "totalCount": 60,
    "defectCount": 11,
    "defectRate": 18.33
  }
]
```

| 필드 | 타입 | 설명 |
|---|---|---|
| `date` | `String` | 날짜 (`yyyy-MM-dd`) |
| `totalCount` | `long` | 해당일 총 추론 건수 |
| `defectCount` | `long` | 해당일 결함 건수 |
| `defectRate` | `double` | 해당일 결함률 (%) |

날짜 오름차순 정렬로 반환한다. 추론 건수가 0인 날짜는 목록에 포함되지 않는다.

---

### GET /wafer/stats/defect-distribution

결함 유형별 분포를 반환한다.

| 항목 | 내용 |
|---|---|
| Method | `GET` |
| Path | `/wafer/stats/defect-distribution` |

#### Response `200 OK`

```json
[
  {
    "prediction": "none",
    "count": 413,
    "ratio": 82.6
  },
  {
    "prediction": "Edge-Loc",
    "count": 42,
    "ratio": 8.4
  }
]
```

| 필드 | 타입 | 설명 |
|---|---|---|
| `prediction` | `String` | 결함 클래스명 |
| `count` | `long` | 해당 클래스 건수 |
| `ratio` | `double` | 전체 대비 비율 (%) |

건수 내림차순 정렬로 반환한다.

</details>

---

<details>
<summary><h3>5. 헬스체크 및 메트릭</h3></summary>

Spring Boot Actuator 엔드포인트와 Prometheus 메트릭 수집 엔드포인트다.  
Prometheus ServiceMonitor가 30초 간격으로 `/actuator/prometheus`를 scrape한다.

### GET /actuator/health

| 항목 | 내용 |
|---|---|
| Method | `GET` |
| Path | `/actuator/health` |

#### Response `200 OK`

```json
{
  "status": "UP"
}
```

---

### GET /actuator/prometheus

Prometheus 메트릭 수집 엔드포인트다. Micrometer + Prometheus Registry로 노출한다.

| 항목 | 내용 |
|---|---|
| Method | `GET` |
| Path | `/actuator/prometheus` |

주요 수집 메트릭:

| 메트릭 | 설명 |
|---|---|
| `http_server_requests_seconds_count` | 요청 처리 건수 |
| `http_server_requests_seconds_sum` | 요청 처리 시간 합계 |
| `resilience4j_circuitbreaker_state` | Circuit Breaker 상태 |

</details>

---

<details>
<summary><h3>6. DTO 정의</h3></summary>

### AiPredictionResponse

AI 추론 결과 응답 DTO. `/ai/predict` 응답에 사용한다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `id` | `Long` | DB 저장 ID (nullable: AI 내부 호출 시에는 null) |
| `prediction` | `String` | 예측 결함 클래스 |
| `confidence` | `Double` | 예측 신뢰도 (0.0 ~ 1.0) |

---

### AiRecordResponseDto

추론 결과 레코드 응답 DTO. `WaferImageEntity`에서 변환해 반환한다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `id` | `Long` | 추론 결과 ID |
| `filename` | `String` | 원본 파일명 |
| `filepath` | `String` | MinIO object key |
| `prediction` | `String` | 예측 결함 클래스 |
| `confidence` | `Double` | 예측 신뢰도 (0.0 ~ 1.0) |
| `createdAt` | `LocalDateTime` | 추론 시각 |

---

### StatsResponseDto

전체 통계 응답 DTO. `/wafer/stats` 응답에 사용한다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `totalCount` | `long` | 전체 추론 건수 |
| `defectCount` | `long` | 결함 건수 |
| `defectRate` | `double` | 결함률 (%) |
| `avgConfidence` | `double` | 평균 신뢰도 |

---

### DailyStatsDto

일별 통계 응답 DTO. `/wafer/stats/daily` 응답에 사용한다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `date` | `String` | 날짜 (`yyyy-MM-dd`) |
| `totalCount` | `long` | 해당일 총 추론 건수 |
| `defectCount` | `long` | 해당일 결함 건수 |
| `defectRate` | `double` | 해당일 결함률 (%) |

---

### DefectDistributionDto

결함 분포 응답 DTO. `/wafer/stats/defect-distribution` 응답에 사용한다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `prediction` | `String` | 결함 클래스명 |
| `count` | `long` | 해당 클래스 건수 |
| `ratio` | `double` | 전체 대비 비율 (%) |

</details>

---

<details>
<summary><h3>7. DB 스키마</h3></summary>

추론 결과를 저장하는 `wafer_image` 테이블이다.  
이미지 파일 자체는 MinIO에 저장하고, 메타데이터와 추론 결과만 MySQL에 저장하는 구조다.

```sql
CREATE TABLE wafer_image (
    id         BIGINT       NOT NULL AUTO_INCREMENT,
    filename   VARCHAR(255),
    filepath   VARCHAR(255),
    prediction VARCHAR(255),
    confidence DOUBLE,
    created_at DATETIME,
    PRIMARY KEY (id)
);
```

| 컬럼 | 타입 | 설명 |
|---|---|---|
| `id` | `BIGINT` | PK, AUTO_INCREMENT |
| `filename` | `VARCHAR` | 원본 업로드 파일명 |
| `filepath` | `VARCHAR` | MinIO object key (예: `wafer-images/2026/03/07/uuid.png`) |
| `prediction` | `VARCHAR` | 예측 결함 클래스 |
| `confidence` | `DOUBLE` | 예측 신뢰도 (0.0 ~ 1.0) |
| `created_at` | `DATETIME` | 추론 시각 |

`filepath`에 MinIO object key를 저장해서 이미지 파일과 메타데이터를 연결하는 구조다.

</details>

---

<details>
<summary><h3>8. AI 서빙 API (FastAPI)</h3></summary>

백엔드가 내부적으로 호출하는 AI 추론 서버다.  
Base URL: `http://ai-serving-ai-serving.ai-serving.svc.cluster.local:8000` (클러스터 내부 전용)  
외부에서는 `http://ai.wafer.local:32088`로 Ingress를 통해 접근 가능하다.

### GET /health

모델 로딩 완료 여부를 반환한다. Readiness Probe가 이 엔드포인트를 체크한다.  
모델 로딩이 완료되기 전까지 `503`을 반환해 pod가 NotReady 상태를 유지한다.

| 항목 | 내용 |
|---|---|
| Method | `GET` |
| Path | `/health` |

#### Response `200 OK` (모델 로딩 완료)

```json
{
  "status": "UP"
}
```

#### 에러 응답

| 상태 코드 | 원인 |
|---|---|
| `503 Service Unavailable` | 모델 로딩 중 (`model_ready = False`) |

#### 모델 로딩 흐름

```
FastAPI lifespan startup
└─ get_model() 호출
   └─ /tmp/wafer_defect_model.h5 없으면
      └─ MinIO wafer-model 버킷에서 다운로드 (533MB)
         └─ /tmp/wafer_defect_model.h5 저장
            └─ Keras load_model() → 전역 model 변수에 싱글턴 캐싱
               └─ model_ready = True
                  └─ /health 200 반환 → Readiness Probe 통과 → Ready
```

pod 기동부터 Ready 전환까지 약 79초 소요 (MinIO 다운로드 + 모델 로딩 포함).

---

### POST /predict

MinIO에서 이미지를 가져와 결함을 추론한다. 백엔드의 `AiAnalysisService`가 호출한다.

| 항목 | 내용 |
|---|---|
| Method | `POST` |
| Path | `/predict` |
| Content-Type | `application/json` |

#### Request Body

```json
{
  "bucket_name": "wafer-images",
  "object_key": "wafer-images/2026/03/07/uuid_example.png"
}
```

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `bucket_name` | `str` | ✅ | MinIO 버킷명 |
| `object_key` | `str` | ✅ | MinIO object key (파일 경로) |

#### Response `200 OK`

```json
{
  "prediction": "Edge-Loc",
  "confidence": 0.9873
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| `prediction` | `str` | 예측 결함 클래스 |
| `confidence` | `float` | 예측 신뢰도 (0.0 ~ 1.0) |

#### 처리 흐름

```
1. MinIO에서 object_key 이미지 다운로드 (boto3 s3 client)
2. preprocess_image() 전처리
3. 전역 model로 추론 (싱글턴, 메모리 캐싱)
4. argmax → 클래스명, max → confidence 반환
```

#### 전처리 파이프라인 (preprocess_image)

```
PIL Image.open() → RGB 변환
→ resize(26, 26)
→ np.array / 255.0  (0~1 정규화)
→ reshape(1, 26, 26, 3)
→ 모델 입력
```

> 학습 시 픽셀값(0,1,2) 3채널 one-hot encoding 방식과 추론 시 `/255.0` 정규화 방식이 달라 보이지만,  
> AutoEncoder decoder 출력이 이미 RGB 이미지 형태(0~1)이므로 일관성이 있다.  
> **단순 grayscale→RGB 복사 방식으로 변경 시 accuracy 약 2% 저하 발생.**

#### 에러 응답

| 상태 코드 | 원인 |
|---|---|
| `503 Service Unavailable` | MinIO에서 이미지 파일을 찾을 수 없음 (`FileNotFoundError`) |
| `500 Internal Server Error` | 추론 중 예외 발생 |

---

### GET /metrics

Prometheus 메트릭 수집 엔드포인트다. `prometheus_fastapi_instrumentator`로 노출한다.  
ServiceMonitor가 30초 간격으로 scrape한다.

| 항목 | 내용 |
|---|---|
| Method | `GET` |
| Path | `/metrics` |

주요 수집 메트릭:

| 메트릭 | 설명 |
|---|---|
| `http_requests_total` | 요청 처리 건수 |
| `http_request_duration_seconds_sum` | 요청 처리 시간 합계 |
| `http_request_duration_seconds_count` | 요청 건수 (응답시간 평균 계산용) |

---

### 환경변수

| 변수명 | 기본값 | 설명 |
|---|---|---|
| `MODEL_PATH` | `/tmp/wafer_defect_model.h5` | 모델 파일 로컬 캐시 경로 |
| `MODEL_BUCKET` | `wafer-model` | 모델 파일이 저장된 MinIO 버킷 |
| `MODEL_KEY` | `wafer_defect_model.h5` | MinIO object key |
| `MINIO_ENDPOINT` | `http://minio-minio.storage.svc.cluster.local:9000` | MinIO 엔드포인트 |
| `MINIO_ACCESS_KEY` | `minioadmin` | MinIO 액세스 키 |
| `MINIO_SECRET_KEY` | `minioadmin123` | MinIO 시크릿 키 |

MinIO 접근은 boto3 s3 클라이언트(signature_version: s3v4, region: us-east-1 더미값)를 사용한다.

</details>

---

<details>
<summary><h3>9. 엔드포인트 요약</h3></summary>

#### 백엔드 (Spring Boot) — `http://api.wafer.local:32088`

| Method | Path | 설명 |
|---|---|---|
| `POST` | `/ai/predict` | 웨이퍼 이미지 업로드 및 AI 추론 |
| `GET` | `/wafer/records` | 전체 추론 결과 목록 |
| `GET` | `/wafer/records/pages` | 페이지네이션 + 검색 목록 |
| `GET` | `/wafer/records/{id}` | 단건 상세 조회 |
| `GET` | `/wafer/records/export` | 필터링 후 CSV 내보내기용 목록 |
| `GET` | `/wafer/stats` | 전체 통계 (KPI) |
| `GET` | `/wafer/stats/daily` | 일별 통계 |
| `GET` | `/wafer/stats/defect-distribution` | 결함 유형별 분포 |
| `GET` | `/actuator/health` | 헬스체크 |
| `GET` | `/actuator/prometheus` | Prometheus 메트릭 |

#### AI 서빙 (FastAPI) — `http://ai.wafer.local:32088` / 내부: `http://ai-serving-ai-serving.ai-serving.svc.cluster.local:8000`

| Method | Path | 설명 |
|---|---|---|
| `GET` | `/health` | 모델 로딩 상태 확인 (Readiness Probe) |
| `POST` | `/predict` | 웨이퍼 결함 추론 (백엔드 내부 호출) |
| `GET` | `/metrics` | Prometheus 메트릭 |

</details>



<br>

<br>

<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [ArgoCD GitOps 구성](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/GitOps-Implementation-via-ArgoCD) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [데이터 모델 및 ERD(after)](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Data-Model-and-ERD-%E2%80%90-after) |
