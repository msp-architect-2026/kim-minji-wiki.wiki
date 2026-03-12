## ▍UI / Screen Specification

> 본 섹션은 **웨이퍼 이미지 업로드 → AI 추론 → 결과 조회/통계 → 운영 가시화**까지의  
> 사용자 흐름을 화면 단위로 정의한 문서이다.
>
> 화면 설계는 **필수 화면 최소화**, **데이터/상태/에러 처리 명시**,  
> 그리고 **API 엔드포인트와의 1:1 대응**을 원칙으로 한다.

---

<details>
<summary><h3>1. 화면 설계 요약</h3></summary>

<br>

### 목표

- 웨이퍼 이미지 업로드부터 AI 추론 수행
- 추론 결과 조회 및 통계 분석 제공
- 운영 상태 모니터링 화면 제공
- 사용자 흐름을 화면 단위로 명확히 정의

### 설계 원칙

- 필수 화면만 우선 정의
- 데이터 / 상태 / 예외 처리까지 명시
- API 엔드포인트와 화면 기능을 직접 연결
- 운영 화면과 사용자 화면을 구분하여 설계

</details>

<br>

<details>
<summary><h3>2. 화면 목록 (IA)</h3></summary>

<br>

| 화면 ID | 화면명 | 목적 | 주요 사용자 |
|---|---|---|---|
| UI-01 | 대시보드 (Dashboard) | KPI 요약 / 최근 추론 현황 확인 | 공정 / 운영 |
| UI-02 | 이미지 업로드 (Upload) | 파일 업로드 및 추론 실행 | 공정 |
| UI-03 | 추론 결과 목록 (Records) | 조회 / 필터 / 페이징 / CSV 내보내기 | 공정 / 운영 |
| UI-04 | 추론 결과 상세 (Inspection Detail) | 단건 상세 결과 확인 | 공정 |
| UI-05 | 통계 / 분석 (Analytics) | 일별 추이 / 결함 분포 / 불량률 분석 | 공정 / 운영 |
| UI-06 | 모니터링 (Monitoring) | Grafana 대시보드 기반 운영 상태 확인 | 운영 |

</details>

<br>

<details>
<summary><h3>3. 공통 UI 규칙</h3></summary>

<br>

### 공통 컴포넌트

- 상단 네비게이션: Dashboard / Upload / Records / Analytics / Monitoring
- 공통 알림(Toast): 성공 / 실패 / 진행중 상태 표시
- 로딩 상태: Skeleton 또는 Spinner 사용
- 빈 상태(Empty): "데이터 없음" 메시지와 CTA 버튼 제공
- 에러 상태: 표준 에러 메시지와 재시도 버튼 제공

### 공통 데이터 규칙

- 모든 날짜 / 시간 형식: `YYYY-MM-DD HH:mm`
- Confidence: 소수 1~2자리 % 표시  
  예) `96.5%`
- 결함 여부 판정 기준: `prediction != "none"`
- Prediction 뱃지: 결함 유형별 고정 색상 적용

### 공통 상태 처리 원칙

- API 호출 전: Loading 상태 표시
- API 성공: 데이터 렌더링
- API 실패: 에러 메시지 및 재시도 제공
- 결과 없음: Empty 상태 메시지 제공

</details>

<br>

<details>
<summary><h3>4. 화면별 상세 설계</h3></summary>

<br>

<details>
<summary><h3>UI-01. 대시보드 (Dashboard)</h3></summary>

<br>

**목적**

- KPI와 최근 추론 이력을 한 화면에서 확인

**화면 설계**

![대시보드](이미지 추가 예정)

**레이아웃(섹션)**

- KPI 카드 4개
  - Total Inspected
  - Defects Found
    - 서브텍스트: Defect Rate
  - Normal
  - Avg Confidence
- Recent Inspections 테이블
  - Filename / Prediction / Confidence / Date
  - Filename 클릭 시 UI-04 상세 화면 이동
  - Prediction은 결함 유형별 고정 색상 뱃지 적용
- View All 버튼
  - UI-03으로 이동

**데이터 / API**

- KPI: `GET /wafer/stats`
  - Response: `{ totalCount, defectCount, defectRate, avgConfidence }`
- 최근 목록: `GET /wafer/records/pages?page=0&size=10`

**상태 / 예외**

- stats 실패: KPI 영역에 `"통계 불러오기 실패"` + 재시도 버튼
- 목록 빈 상태: `"검사 이력이 없습니다"`

</details>

<br>

<details>
<summary><h3>UI-02. 이미지 업로드 (Upload)</h3></summary>

<br>

**목적**

- 웨이퍼 이미지를 업로드하고 즉시 추론 결과를 확인

**화면 설계**

![업로드](이미지 추가 예정)

**입력 요소**

- 파일 업로드 영역
  - 드래그앤드롭 또는 클릭 업로드
- 지원 형식: PNG, JPG
- 파일 선택 후
  - 이미지 미리보기
  - 파일명 표시

**주요 액션**

- `[Analyze]` 버튼
  - 파일 미선택 시 disabled
- 업로드 / 추론 완료 후
  - Analysis Result 카드 표시
  - Prediction 뱃지
  - Confidence %
  - Confidence Bar
  - `[View Detail →]` 버튼
    - UI-04 이동

**데이터 / API**

- 업로드 + 추론: `POST /ai/predict`
  - Form: `multipart/form-data`
  - Response: `{ id, prediction, confidence }`

**상태 / 예외**

- 파일 미선택 상태: Analyze 버튼 비활성화
- 파일 형식 오류: `"PNG/JPG만 허용"`
- AI 서버 오류 / Circuit Breaker Open:
  - `"추론 서버 응답 불가"`
  - 재시도 안내 표시

</details>

<br>

<details>
<summary><h3>UI-03. 추론 결과 목록 (Records)</h3></summary>

<br>

**목적**

- 전체 추론 이력 조회
- 결함 유형 필터링
- 페이징
- CSV 내보내기 제공

**화면 설계**

![레코드목록](이미지 추가 예정)

**테이블 컬럼**

- Filename
- Prediction
- Confidence
- Date

**표시 규칙**

- Prediction: 결함 유형별 고정 색상 뱃지 표시
- Confidence: % 단위 표시

**필터**

- 결함 유형 뱃지 필터
  - All
  - Center
  - Donut
  - Edge-Loc
  - Edge-Ring
  - Loc
  - Near-full
  - Random
  - Scratch
  - none
- 선택된 필터는 filled 스타일 강조

**페이징**

- Previous / 현재페이지 / 전체페이지 / Next
- 페이지당 10건 표시

**CSV 내보내기 드롭다운**

- 전체 내보내기
- 현재 필터 기준 내보내기
- 날짜 범위 내보내기
  - 시작일 ~ 종료일 선택
  - `[내보내기]` 버튼 제공

**데이터 / API**

- 목록 조회: `GET /wafer/records/pages?search=&page=0&size=10`
- CSV 내보내기: `GET /wafer/records/export?prediction=&startDate=&endDate=`

**상태 / 예외**

- 빈 결과: `"조건에 맞는 결과가 없습니다"`
- API 실패: `"목록 조회 실패"` + 재시도 버튼

</details>

<br>

<details>
<summary><h3>UI-04. 추론 결과 상세 (Inspection Detail)</h3></summary>

<br>

**목적**

- 단건 추론 결과의 전체 메타 정보 및 confidence 확인

**화면 설계**

![상세](이미지 추가 예정)

**섹션**

- `[← Back]` 버튼
  - UI-03 복귀
- Filename
- Prediction 뱃지
- Confidence %
- Confidence Bar
  - 0~100% 시각화
- File Path
  - MinIO object key
- Created At

**데이터 / API**

- 상세 조회: `GET /wafer/records/{id}`
- Response: `{ id, filename, filepath, prediction, confidence, createdAt }`

**상태 / 예외**

- 404: `"해당 결과가 없습니다"`

</details>

<br>

<details>
<summary><h3>UI-05. 통계 / 분석 (Analytics)</h3></summary>

<br>

**목적**

- 웨이퍼 검사 품질 및 결함 경향 분석

**화면 설계**

![분석](이미지 추가 예정)

**섹션**

- KPI 카드 3개
  - Total Inspected
  - Defect Rate
  - Avg Confidence
- Daily Inspections (7d)
  - 라인 차트
  - 검사수 / 불량수 추이
  - x축: 날짜
- Defect Distribution
  - 파이 차트
  - 결함 유형별 비율
- Defect Type Breakdown 테이블
  - Type / Count / Ratio / 비율 바
  - 결함 유형별 고정 색상 뱃지 표시

**데이터 / API**

- KPI: `GET /wafer/stats`
  - Response: `{ totalCount, defectCount, defectRate, avgConfidence }`
- 일별 추이: `GET /wafer/stats/daily?days=7`
  - Response: `{ date, totalCount, defectCount, defectRate }`
- 결함 분포: `GET /wafer/stats/defect-distribution`
  - Response: `{ prediction, count, ratio }`

**상태 / 예외**

- 데이터 없음: `"통계 산출 데이터 부족"`
- API 실패: `"통계 조회 실패"` + 재시도 버튼

</details>

<br>

<details>
<summary><h3>UI-06. 모니터링 (Monitoring)</h3></summary>

<br>

**목적**

- 운영자가 시스템 상태를 Grafana 대시보드로 확인

**화면 설계**

![모니터링](이미지 추가 예정)

**섹션**

- 클러스터 모니터링
  - 클러스터 리소스 대시보드 iframe 임베드
  - CPU / Memory Utilisation
  - CPU Quota
  - Pod 현황
- 앱 메트릭
  - 앱 메트릭 대시보드 iframe 임베드
  - AI 추론 요청 처리율
  - AI 평균 응답시간
  - Backend 요청 처리율
  - Backend 평균 응답시간
  - Backend 에러율
- 로그
  - Loki 로그 대시보드 iframe 임베드

**연동**

- Grafana: `http://grafana.wafer.local:32088`
- iframe 임베드 사용
- `allow_embedding: true` 설정 필요

</details>

</details>

<br>

<details>
<summary><h3>5. 화면-API 매핑 요약</h3></summary>

<br>

| 기능 | 화면 | API |
|---|---|---|
| 업로드 + 추론 | UI-02 | `POST /ai/predict` |
| 결과 목록 | UI-03 | `GET /wafer/records/pages` |
| 결과 상세 | UI-04 | `GET /wafer/records/{id}` |
| CSV 내보내기 | UI-03 | `GET /wafer/records/export` |
| KPI | UI-01 / UI-05 | `GET /wafer/stats` |
| 일별 통계 | UI-05 | `GET /wafer/stats/daily` |
| 결함 분포 | UI-05 | `GET /wafer/stats/defect-distribution` |

화면 기능은 가능한 한 API 엔드포인트와 1:1로 대응되도록 설계하여  
프론트엔드 구현과 백엔드 연계를 단순화하였다.

</details>

<br>

<details>
<summary><h3>6. 화면 흐름 (User Journey)</h3></summary>

<br>

```text
UI-01 (Dashboard)
  ├─> UI-02 (Upload) ── 추론 완료 ──> UI-04 (Inspection Detail)
  ├─> UI-03 (Records) ── 행 클릭 ──> UI-04 (Inspection Detail)
  ├─> UI-05 (Analytics)
  └─> UI-06 (Monitoring)
```

이 사용자 흐름을 통해  
운영자는 KPI 및 시스템 상태를 확인할 수 있고,  
공정 엔지니어는 업로드 → 추론 → 결과 조회 → 통계 분석까지의 전체 과정을  
하나의 웹 애플리케이션 안에서 수행할 수 있다.

</details>

<br>