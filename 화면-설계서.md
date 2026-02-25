
## ▍요약

- 목표: **웨이퍼 이미지 업로드 → AI 추론 → 결과 조회/통계 → 운영 가시화**까지 사용자 흐름을 화면 단위로 정의
- 원칙: “필수 화면 최소화”, “데이터/상태/에러 처리 명시”, “API 엔드포인트와 1:1 연결”

---

## ▍화면 목록 (IA)

| 화면 ID | 화면명 | 목적 | 주요 사용자 |
|---|---|---|---|
| UI-01 | 대시보드(Home) | KPI 요약/최근 추론/시스템 상태 한눈에 | 공정/운영 |
| UI-02 | 이미지 업로드 | 파일 업로드 및 추론 실행 | 공정 |
| UI-03 | 추론 결과 목록 | 조회/필터/정렬/페이징 | 공정/운영 |
| UI-04 | 추론 결과 상세 | 단건 상세(확률분포/메타) | 공정 |
| UI-05 | 통계/분석 | 일별/분포/불량률 등 분석 | 공정/운영 |
| UI-06 | 모니터링 링크 | Grafana/Prometheus 접근(링크/임베드) | 운영 |

---

## ▍공통 UI 규칙

### 공통 컴포넌트
- 상단 네비게이션: Home / Upload / Results / Analytics / Monitoring
- 공통 알림(Toast): 성공/실패/진행중 상태
- 로딩 상태: Skeleton 또는 Spinner
- 빈 상태(Empty): “데이터 없음” + CTA 버튼 제공
- 에러 상태: 표준 에러 메시지 + 재시도 버튼

### 공통 데이터 규칙
- 모든 날짜/시간: `YYYY-MM-DD HH:mm:ss`
- Confidence: 소수 2자리 표시 (예: 0.93)
- 불량 여부: `defectDetected` 기준 또는 prediction != None 기준(정책 명시)

---

## ▍화면별 상세 설계


<details>
<summary><h3>UI-01. 대시보드(Home)</h3></summary>

**목적**
- 시스템의 현재 상태와 KPI를 한 화면에서 확인

**Figma 화면 설계**
- ( 이미지 추가 예정 )

**레이아웃(섹션)**
- KPI 카드: 총 검사 수 / 불량 수 / 불량률 / 평균 신뢰도 / 평균 추론 시간
- 최근 추론 10건 테이블
- 시스템 상태: MySQL/MinIO/FastAPI Health
- 실시간 알림 영역(WebSocket)

**데이터/API**
- KPI: `GET /api/images/stats`
- 최근 목록: `GET /api/images?page=0&size=10&sort=createdAt,desc`
- 헬스: `GET /api/health`
- 실시간: `/ws` + `/topic/predictions`

**상태/예외**
- stats 실패: KPI 영역에 “통계 불러오기 실패” + 재시도
- health 실패: “상태 확인 불가” + 타임스탬프 표시
- WebSocket 끊김: “실시간 연결 끊김” 표시(재연결 자동)

</details>

<br>


<details>
<summary><h3>UI-02. 이미지 업로드</h3></summary>

**목적**
- 웨이퍼 이미지를 업로드하고 즉시 추론 결과를 확인

**Figma 화면 설계**
- ( 이미지 추가 예정 )

**입력 요소**
- 파일 업로드: PNG/JPG, max 10MB
- source (선택/필수 정책 명시)
- lotId (선택/필수 정책 명시)

**주요 액션**
- [업로드/추론 실행] 버튼
- 업로드 진행률 표시(옵션)
- 완료 후: 결과 상세로 이동 또는 결과 카드 표시

**데이터/API**
- 업로드/추론: `POST /api/images` (multipart/form-data)

**상태/예외**
- 파일 형식 오류: “PNG/JPG만 허용”
- 용량 초과: “10MB 이하만 허용”
- AI 서버 오류/CB Open: “추론 서버 응답 지연/불가” + 재시도/나중에 시도 안내
- 성공: 결과 id 반환 시 UI-04로 딥링크

</details>


<br>



<details>
<summary><h3>UI-03. 추론 결과 목록</h3></summary>

**목적**
- 전체 이력 조회, 필터/정렬/페이징 제공

**Figma 화면 설계**
- ( 이미지 추가 예정 )

**테이블 컬럼**
- id
- createdAt
- source
- lotId
- prediction
- confidence
- inferenceTimeMs
- defectDetected

**필터/정렬**
- 날짜 범위
- prediction(결함 유형)
- source
- defectDetected
- 정렬: createdAt desc 기본

**데이터/API**
- 목록: `GET /api/images`
  - 예: `GET /api/images?page=0&size=20&sort=createdAt,desc&prediction=Edge-Ring`

**상태/예외**
- 빈 결과: “조건에 맞는 결과가 없습니다”
- API 실패: “목록 조회 실패” + 재시도

</details>


<br>



<details>
<summary><h3>UI-04. 추론 결과 상세</h3></summary>

**목적**
- 단건 결과의 전체 메타/확률 분포 확인

**Figma 화면 설계**
- ( 이미지 추가 예정 )

**섹션**
- 원본 이미지 프리뷰(서명 URL 또는 프록시)
- 예측 결과(클래스/Confidence)
- 확률 분포(Top-N 리스트 또는 Bar 차트)
- 메타데이터(source, lotId, createdAt, inferenceTime)
- 관리 액션: 삭제(옵션)

**데이터/API**
- 상세: `GET /api/images/{id}`
- 삭제: `DELETE /api/images/{id}`

**상태/예외**
- 404: “해당 결과가 없습니다”
- 삭제 성공: 목록으로 이동 + 토스트

</details>


<br>


<details>
<summary><h3>UI-05. 통계/분석</h3></summary>

**목적**
- 품질 경향을 빠르게 파악

**Figma 화면 설계**
- ( 이미지 추가 예정 )

**섹션**
- KPI(전체): `GET /api/images/stats`
- 일별: `GET /api/images/stats/daily?days=7`
- 분포: `GET /api/images/stats/defect-distribution`

**표현**
- 일별: 라인 차트(검사수/불량률)
- 분포: 파이/바 차트(유형별 비율)

**상태/예외**
- 데이터 없음: “통계 산출 데이터 부족”
- API 실패: “통계 조회 실패” + 재시도

</details>


<br>



<details>
<summary><h3>UI-06. 모니터링</h3></summary>

**목적**
- 운영자가 관측 도구로 즉시 이동

**Figma 화면 설계**
- ( 이미지 추가 예정 )

**구성**
- Grafana 대시보드 링크(또는 iframe 임베드)
- Prometheus 링크
- 주요 체크리스트(노드/파드/HPA/리소스)

**데이터/API**
- 백엔드에서 링크 제공: `/api/monitoring/links`

</details>


<br>






---

## ▍화면-API 매핑 요약

| 기능 | 화면 | API |
|---|---|---|
| 업로드+추론 | UI-02 | `POST /api/images` |
| 결과 목록 | UI-03 | `GET /api/images` |
| 결과 상세 | UI-04 | `GET /api/images/{id}` |
| 삭제 | UI-04 | `DELETE /api/images/{id}` |
| KPI | UI-01/UI-05 | `GET /api/images/stats` |
| 일별 통계 | UI-05 | `GET /api/images/stats/daily` |
| 분포 | UI-05 | `GET /api/images/stats/defect-distribution` |
| 헬스 | UI-01 | `GET /api/health` |
| 실시간 | UI-01/UI-03 | `/ws`, topics |

---

## ▍화면 흐름(User Journey)

```text
UI-01(Home)
  ├─> UI-02(Upload) ── 업로드/추론 ──> UI-04(Detail)
  ├─> UI-03(Results List) ── 클릭 ──> UI-04(Detail)
  ├─> UI-05(Analytics)
  └─> UI-06(Monitoring)