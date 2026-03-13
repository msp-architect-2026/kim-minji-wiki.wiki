
웨이퍼 결함 탐지 시스템의 데이터 저장 구조를 정의한다.  
MySQL에 추론 결과 메타데이터를, MinIO에 이미지/모델 파일을 저장하는 이중 스토리지 구조다.


<details>
<summary><h3>1. 개요</h3></summary>

이 시스템의 데이터 저장소는 역할에 따라 두 곳으로 분리된다.

| 저장소 | 역할 | 네임스페이스 |
|---|---|---|
| MySQL | 추론 결과 메타데이터 (구조화 데이터) | `storage` |
| MinIO | 이미지 파일 + AI 모델 파일 (바이너리 오브젝트) | `storage` |

MySQL의 `filepath` 컬럼에 MinIO object key를 저장해서 두 저장소를 연결한다.  
이미지 파일 자체를 DB에 넣지 않고 MinIO object key만 참조하는 구조라 DB 부하를 낮추고 스토리지를 유연하게 확장할 수 있다.

```
wafer_image 테이블
└─ filepath: "wafer-images/2026/03/07/uuid.png"
              └─ MinIO wafer-images 버킷의 object key
```

</details>

---

<details>
<summary><h3>2. MySQL 스키마</h3></summary>

현재 테이블은 `wafer_image` 단일 테이블이다.  
Spring JPA `ddl-auto: update`로 애플리케이션 기동 시 자동 생성된다.

### wafer_image

웨이퍼 이미지 AI 추론 결과를 저장하는 테이블이다.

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

#### 컬럼 정의

| 컬럼명 | 타입 | Nullable | 설명 |
|---|---|---|---|
| `id` | `BIGINT` | NOT NULL | PK, AUTO_INCREMENT |
| `filename` | `VARCHAR(255)` | NULL 허용 | 사용자가 업로드한 원본 파일명 |
| `filepath` | `VARCHAR(255)` | NULL 허용 | MinIO object key (이미지 파일 참조 경로) |
| `prediction` | `VARCHAR(255)` | NULL 허용 | AI 모델이 예측한 결함 클래스 |
| `confidence` | `DOUBLE` | NULL 허용 | 예측 신뢰도 (0.0 ~ 1.0) |
| `created_at` | `DATETIME` | NULL 허용 | 추론 시각 (애플리케이션에서 `LocalDateTime.now()` 주입) |

#### 데이터 예시

| id | filename | filepath | prediction | confidence | created_at |
|---|---|---|---|---|---|
| 1 | wafer_001.png | wafer-images/2026/03/07/a1b2c3.png | Edge-Loc | 0.9873 | 2026-03-07 10:23:45 |
| 2 | wafer_002.png | wafer-images/2026/03/07/d4e5f6.png | none | 0.9991 | 2026-03-07 10:25:12 |
| 3 | wafer_003.png | wafer-images/2026/03/08/g7h8i9.png | Center | 0.9612 | 2026-03-08 09:10:00 |

#### prediction 가능 값

| 값 | 의미 |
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

</details>

---

<details>
<summary><h3>3. ERD</h3></summary>

현재 MySQL 테이블은 `wafer_image` 단일 테이블로 외래키 관계가 없다.  
MinIO 버킷과의 연결은 `filepath` 컬럼을 통한 논리적 참조다.


<img width="738" height="877" alt="image" src="https://github.com/user-attachments/assets/df5a9287-f2ee-4446-98f5-d5730c1f07d7" />



```
┌─────────────────────────────────┐
│          wafer_image            │
├─────────────────────────────────┤
│ PK  id          BIGINT          │
│     filename    VARCHAR(255)    │
│     filepath    VARCHAR(255) ───┼──────────────────────────────────────┐
│     prediction  VARCHAR(255)    │                                      │
│     confidence  DOUBLE          │                                      │
│     created_at  DATETIME        │                                      │
└─────────────────────────────────┘                                      │
                                                                         │ object key 참조 (논리적)
         MinIO                                                            │
┌────────────────────────────────────────────────────────────────────────┘
│
├─ wafer-images 버킷
│   └─ wafer-images/{yyyy}/{MM}/{dd}/{uuid}.png   ← filepath 값
│
├─ wafer-model 버킷
│   └─ wafer_defect_model.h5                      ← ai-serving이 기동 시 다운로드
│
└─ wafer-backup 버킷
    ├─ backup_{YYYYMMDD}_{HHMMSS}.sql             ← MySQL 백업 (mysqldump)
    ├─ wafer-images/  (mirror)                    ← MinIO wafer-images 증분 백업
    └─ wafer-model/   (mirror)                    ← MinIO wafer-model 증분 백업
```




### 데이터 흐름

```
사용자 이미지 업로드 (POST /ai/predict)
│
├─ MinIO wafer-images 버킷에 저장
│   └─ object key: wafer-images/2026/03/07/{uuid}.png
│
└─ MySQL wafer_image 테이블에 저장
    └─ filepath: "wafer-images/2026/03/07/{uuid}.png"  ← 동일한 key 참조
```

</details>

---

<details>
<summary><h3>4. MinIO 버킷 구조</h3></summary>

MinIO는 오브젝트 스토리지로 바이너리 파일을 저장한다.  
버킷별 역할이 명확히 분리되어 있다.

### 버킷 목록

| 버킷명 | 용도 | 접근 주체 |
|---|---|---|
| `wafer-images` | 사용자 업로드 웨이퍼 이미지 | backend (업로드), ai-serving (다운로드) |
| `wafer-model` | AI 추론 모델 파일 | ai-serving (기동 시 다운로드) |
| `wafer-backup` | MySQL 덤프 + 이미지/모델 증분 백업 | backup CronJob |

### wafer-images 버킷

사용자가 업로드한 웨이퍼 이미지를 날짜별 경로로 저장한다.

```
wafer-images/
└─ {yyyy}/
   └─ {MM}/
      └─ {dd}/
         └─ {uuid}_{원본파일명}.png
```

예시: `wafer-images/2026/03/07/a1b2c3d4-wafer_001.png`

### wafer-model 버킷

ai-serving pod가 기동 시 다운로드하는 Keras 모델 파일을 저장한다.

```
wafer-model/
└─ wafer_defect_model.h5    (533MB, CNN 9-class 분류기)
```

모델을 컨테이너 이미지에 포함하지 않고 런타임에 MinIO에서 다운로드하는 방식이라  
이미지 크기를 줄이고 모델 교체 시 재배포 없이 업데이트할 수 있다.

### wafer-backup 버킷

백업 CronJob이 자동으로 생성하는 백업 파일을 저장한다.

```
wafer-backup/
├─ backup_20260307_020001.sql     ← MySQL 전체 덤프 (매일 새벽 2시)
├─ backup_20260308_020001.sql
├─ wafer-images/                  ← wafer-images 버킷 증분 mirror (매일 새벽 3시)
│   └─ 2026/03/07/...
└─ wafer-model/                   ← wafer-model 버킷 증분 mirror (매일 새벽 3시)
    └─ wafer_defect_model.h5
```

</details>

---

<details>
<summary><h3>5. JPA Entity</h3></summary>

Spring JPA Entity 클래스와 DB 컬럼 매핑 정보다.  
`ddl-auto: update`로 애플리케이션 기동 시 테이블이 자동 생성/갱신된다.

### WaferImageEntity

```
클래스명        WaferImageEntity
테이블명        wafer_image
패키지          com.minjikim.codecobainbackend.entity
```

#### 필드-컬럼 매핑

| 필드명 | 타입 | 컬럼명 | 설명 |
|---|---|---|---|
| `id` | `Long` | `id` | PK, AUTO_INCREMENT |
| `filename` | `String` | `filename` | 원본 파일명 |
| `filepath` | `String` | `filepath` | MinIO object key |
| `prediction` | `String` | `prediction` | 예측 결함 클래스 |
| `confidence` | `Double` | `confidence` | 예측 신뢰도 |
| `createdAt` | `LocalDateTime` | `created_at` | 추론 시각 |

#### Repository 주요 쿼리

| 메서드 | 설명 |
|---|---|
| `findByPredictionContainingIgnoreCaseOrderByCreatedAtDesc(keyword, pageable)` | prediction 부분 검색 + 최신순 페이징 (전체 목록용) |
| `findByPredictionIgnoreCaseOrderByCreatedAtDesc(prediction, pageable)` | prediction 완전 일치 검색 + 최신순 페이징 (검색용) |
| `findByCreatedAtAfter(from)` | 특정 시각 이후 데이터 조회 (일별 통계용) |
| `findByCreatedAtBetween(start, end)` | 날짜 범위 조회 (CSV 내보내기용) |
| `findAvgConfidence()` | 전체 평균 신뢰도 집계 |

</details>

---

<details>
<summary><h3>6. 백업 정책</h3></summary>

데이터 손실 최소화를 위해 두 가지 백업 CronJob을 운영한다.  
백업 파일은 모두 MinIO `wafer-backup` 버킷에 저장된다.

### MySQL 백업

| 항목 | 내용 |
|---|---|
| 스케줄 | 매일 새벽 2시 (`0 2 * * *`) |
| 방식 | `mysqldump`로 `waferdb` 전체 덤프 |
| 파일명 | `backup_{YYYYMMDD}_{HHMMSS}.sql` |
| 저장 위치 | MinIO `wafer-backup` 버킷 루트 |
| 보관 | `successfulJobsHistoryLimit: 3` |

### MinIO 버킷 백업

| 항목 | 내용 |
|---|---|
| 스케줄 | 매일 새벽 3시 (`0 3 * * *`) |
| 방식 | `mc mirror`로 증분 백업 |
| 대상 | `wafer-images` → `wafer-backup/wafer-images` |
| 대상 | `wafer-model` → `wafer-backup/wafer-model` |
| 보관 | `successfulJobsHistoryLimit: 3` |

### 검증된 백업 용량

| 대상 | 백업 크기 |
|---|---|
| MySQL waferdb | 약 16.40 KiB |
| MinIO wafer-model | 약 509 MiB |

</details>

---

<details>
<summary><h3>7. 스토리지 리소스 설정</h3></summary>

MySQL과 MinIO는 모두 `k3s-w1` 노드에 고정 배치되며, `local-path-provisioner` 기반 PVC를 사용한다.

### MySQL PVC

| 항목 | 값 |
|---|---|
| 용량 | 10Gi |
| AccessMode | ReadWriteOnce |
| StorageClass | local-path |
| 바인딩 노드 | k3s-w1 |

### MinIO PVC

| 항목 | 값 |
|---|---|
| 용량 | 10Gi |
| AccessMode | ReadWriteOnce |
| StorageClass | local-path |
| 바인딩 노드 | k3s-w1 |

두 PVC 모두 k3s-w1 로컬 경로에 바인딩된다.  
`local-path-provisioner`는 노드 로컬 디스크를 PV로 사용하므로 해당 노드가 다운되면 데이터 접근이 불가하다.  
→ CronJob 기반 정기 백업으로 데이터 손실 리스크를 최소화하는 구조다.

</details>


<br>
<br>
<br>
<br>

---


| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [API 명세서](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/API-Specification-%E2%80%90-final) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [AI Serving 구현](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/AI-Model-Serving-&-Inference-Pipeline) |
