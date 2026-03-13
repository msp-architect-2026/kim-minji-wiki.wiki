<br>
<p align="center">
  <img src="https://github.com/user-attachments/assets/99f1a6b8-608d-469c-9345-8d0394713748" width=70%" style="height: auto;" alt="System Architecture">
</p>


- **메인 이벤트 데이터**는 `wafer_image`에 적재한다. (업로드/추론/저장 결과 단위)
- **참조 데이터**는 `defect_class`, `model_info`로 분리한다. (정규화 + 운영 추적)
- **통계 조회 성능**을 위해 `daily_stats`, `overall_stats`를 집계 캐시 테이블로 둔다.

---

## ▍구성 요약

<br>

| 구분 | 테이블 | 목적 |
|---|---|---|
| Core | `wafer_image` | 업로드된 웨이퍼 이미지의 추론 결과/메타데이터 저장 |
| Reference | `defect_class` | 9-class 라벨 정의 및 불량 여부 기준 제공 |
| Reference | `model_info` | 모델 버전 관리(배포 시각/상태) 및 운영 추적 |
| Aggregate | `daily_stats` | 일별 KPI 집계(대시보드/통계 API 가속) |
| Aggregate | `overall_stats` | 전체 KPI 캐시(단일 레코드, 빠른 통계 제공) |

<br>

---

## ▍설계 의도

<br>

| 관계 | 설명 | 활용 목적 |
|---|---|---|
| `wafer_image.prediction` → `defect_class.label` | 예측 라벨을 표준 라벨 테이블로 참조 | 불량 분포 집계, 라벨 설명/한글명 매핑 |
| `wafer_image.model_version` → `model_info.model_version` | 추론에 사용된 모델 버전 참조 | 운영 추적(어떤 모델로 추론됐는지) |
| `overall_stats.model_version` → `model_info.model_version` | 현재 활성(또는 기준) 모델 버전 참조 | 대시보드 표시/운영 관리 |

<br>

---

## ▍테이블 상세 정의

<br>

<details>
<summary><h3>1) wafer_image (Core)</h3></summary>

<br>

### 목적
업로드된 웨이퍼 이미지에 대한 **추론 결과 + 저장 위치 + 운영 메타데이터**를 단일 테이블로 관리한다.  
대부분의 조회/필터/통계는 이 테이블을 기준으로 수행한다.

### 주요 컬럼

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| `id` | bigint | PK, AI | 내부 PK |
| `image_id` | varchar(36) | UNIQUE, NN | 외부 식별자(UUID v4) |
| `file_name` | varchar(255) | NN | 원본 파일명 |
| `image_url` | varchar(512) | NN | MinIO 저장 URL |
| `prediction` | varchar(50) |  | 예측 라벨(9-class) |
| `confidence` | double |  | 최대 확률값(0.0~1.0) |
| `probabilities` | json |  | 전체 확률 분포(JSON) |
| `defect_detected` | boolean | NN | 불량 여부(서비스 판단값) |
| `source` | varchar(20) | NN | MANUAL \| CRONJOB \| SIMULATOR |
| `lot_id` | varchar(50) |  | 생산 Lot 식별자 |
| `inference_time_ms` | int |  | 추론 소요 시간(ms) |
| `model_version` | varchar(50) |  | 사용 모델 버전 |
| `status` | varchar(20) | NN | COMPLETED \| PENDING \| FAILED |
| `created_at` | datetime | NN | 생성 시각 |
| `updated_at` | datetime | NN | 수정 시각 |

### 인덱스 설계(조회 최적화)

| 인덱스 | 목적 |
|---|---|
| `uk_image_id(image_id)` | 단건 조회/중복 방지 |
| `idx_prediction(prediction)` | 라벨 기반 필터 |
| `idx_created_at(created_at)` | 기간 조회/정렬 |
| `idx_source(source)` | 입력 경로 필터 |
| `idx_defect_detected(defect_detected)` | 불량 여부 필터 |
| `idx_lot_id(lot_id)` | Lot 기반 조회 |
| `idx_status(status)` | 처리 상태 모니터링 |
| `idx_prediction_date(prediction, created_at)` | 라벨 + 기간 통계/검색 |
| `idx_defect_date(defect_detected, created_at)` | 불량 + 기간 통계/검색 |

### API 매핑
- `POST /api/images`
- `GET /api/images`
- `GET /api/images/{id}`
- `DELETE /api/images/{id}`

<br>

</details>

<br>

<details>
<summary><h3>2) defect_class (Reference)</h3></summary>

<br>

### 목적
9-class 분류 체계의 표준 라벨 정의 및 불량 여부 판단 기준을 제공한다.

### 주요 컬럼

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| `label` | varchar(50) | PK | 클래스 라벨 |
| `label_ko` | varchar(50) | NN | 한글명 |
| `description` | varchar(255) |  | 설명 |
| `is_defect` | boolean | NN | 불량 여부(true=불량, false=정상) |

### 활용 포인트
- 불량 유형 분포 집계 시 `GROUP BY wafer_image.prediction`
- UI에서 라벨 한글명/설명을 제공할 때 참조

</details>

<br>

<details>
<summary><h3>3) model_info (Reference)</h3></summary>

<br>

### 목적
모델 버전 운영(배포 이력/상태)을 관리하고 추론 결과의 **모델 추적성**을 확보한다.

### 주요 컬럼

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| `model_version` | varchar(50) | PK | 모델 버전(예: wafer-cnn-v1.0.0) |
| `model_name` | varchar(100) |  | 모델 명 |
| `deployed_at` | datetime | NN | 배포 시각 |
| `status` | varchar(20) | NN | ACTIVE \| DEPRECATED |

### 활용 포인트
- `/predict` 응답의 `modelVersion`과 연결하여 추론 결과에 버전 기록
- 배포/롤백 시 운영 로그로 사용

</details>

<br>

<details>
<summary><h3>4) daily_stats (Aggregate)</h3></summary>

<br>

### 목적
일별 통계(KPI)를 사전 집계하여 대시보드/통계 API의 응답을 안정적으로 유지한다.

### 주요 컬럼

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| `id` | bigint | PK, AI | 내부 PK |
| `date` | date | UNIQUE, NN | 통계 날짜 |
| `total_count` | int | NN | 총 검사 수 |
| `defect_count` | int | NN | 불량 검출 수 |
| `defect_rate` | double |  | 불량률(%) |
| `avg_confidence` | double |  | 평균 신뢰도 |
| `avg_inference_time_ms` | int |  | 평균 추론 시간(ms) |
| `created_at` | datetime | NN | 생성 시각 |
| `updated_at` | datetime | NN | 갱신 시각 |

### 갱신 방식
- CronJob 또는 배치로 일 1회 이상 갱신
- `GET /api/images/stats/daily`의 조회 성능 보장 목적

</details>

<br>

<details>
<summary><h3>5) overall_stats (Aggregate)</h3></summary>

<br>

### 목적
전체 통계(KPI)를 **단일 레코드(싱글톤)**로 유지하여 빠른 대시보드 지표 제공을 목표로 한다.

### 주요 컬럼

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| `id` | int | PK | 단일 레코드(기본 1) |
| `total_inspected` | int | NN | 총 검사 수 |
| `total_defect_detected` | int | NN | 총 불량 검출 수 |
| `defect_rate` | double |  | 전체 불량률(%) |
| `avg_confidence` | double |  | 평균 신뢰도 |
| `avg_inference_time_ms` | int |  | 평균 추론 시간(ms) |
| `last_inspected_at` | datetime |  | 마지막 검사 시각 |
| `model_version` | varchar(50) |  | 기준/활성 모델 버전 |
| `updated_at` | datetime | NN | 갱신 시각 |

### 갱신 방식(운영 정책)
- 매 추론 완료 시 갱신 또는 주기적 집계(운영 선택)
- `GET /api/images/stats`의 즉시 응답 목적

<br>

</details>

<br>

---

## ▍데이터 흐름과 저장 위치

<br>

| 단계 | 저장/조회 대상 | 저장소 |
|---:|---|---|
| 1 | 원본 이미지 파일 | MinIO |
| 2 | 추론 결과/메타데이터(이벤트 단위) | MySQL (`wafer_image`) |
| 3 | 라벨/모델 참조 정보 | MySQL (`defect_class`, `model_info`) |
| 4 | 대시보드 통계 캐시 | MySQL (`daily_stats`, `overall_stats`) |

<br>

---

## ▍설계 원칙

<br>

| 원칙 | 적용 내용 |
|---|---|
| 단일 이벤트 테이블 중심 | 핵심 데이터는 `wafer_image`에 집중 |
| 참조 테이블 분리 | 라벨/모델 정보를 정규화하여 운영 추적 강화 |
| 통계 집계 캐시 제공 | 대시보드/통계 API를 안정적으로 제공 |
| 운영 메타데이터 포함 | 추론 시간/상태/버전 기록으로 장애 분석 가능 |

<br>



<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [API 명세서](https://github.com/msp-architect-2026/kim-minji/wiki/API-Specification) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [배포 구조 설계](https://github.com/msp-architect-2026/kim-minji/wiki/Deployment-Architecture) |