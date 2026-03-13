
## ▍요약

본 시스템은 **딥러닝 기반 9-Class 웨이퍼 결함 분류 AI**를 중심으로 구성되며,  
다음 네 가지 핵심 기능군으로 구조화된다.

| 기능군 | 설명 |
|--------|------|
| 📤 이미지 업로드 & AI 추론 | 이미지 수집 → 저장 → 추론 → 결과 저장 → 실시간 전송 |
| 📊 결과 조회 & 통계 분석 | 페이징/필터 기반 조회 + KPI/유형 통계 제공 |
| ⚡ 실시간 이벤트 | WebSocket 기반 즉시 대시보드 반영 |
| 🛠 운영 및 관리 | 삭제, 헬스체크, 모니터링 및 자동 확장 |

---

<details>
<summary><h3>0. 기능 범위</h3></summary>

### 🧠 AI 추론 영역
- 딥러닝 기반 9-Class 웨이퍼 결함 분류
- Confidence Score 기반 신뢰도 판단
- 고신뢰 불량 자동 알림 (Slack 연동)

### 💾 데이터 관리 영역
- 객체 스토리지(MinIO) 기반 이미지 관리
- 추론 결과 및 메타데이터 영속화(MySQL)
- 삭제 시 스토리지/DB 동기 정리

### 📈 실시간·가시화 영역
- WebSocket 기반 대시보드 실시간 반영
- KPI 및 유형 분포 통계 제공

### 🚀 운영·확장 영역
- GitOps 기반 선언형 배포 구조
- Circuit Breaker 기반 장애 내성 확보
- HPA 기반 자동 스케일링 지원

<br>

</details>


<br>

<details>
<summary><h3>1. 이미지 업로드 및 AI 추론 기능</h3></summary>

### 웨이퍼 이미지 업로드 및 추론 요청

| 항목 | 내용 |
|------|------|
| 기능명 | 이미지 업로드 및 추론 요청 |
| Endpoint | `POST /api/images` |
| 요청 형식 | multipart/form-data |
| 입력 데이터 | file (PNG/JPG, max 10MB), source, lotId |
| 처리 흐름 | 파일 검증 → MinIO 업로드 → FastAPI 호출 → MySQL 저장 → WebSocket 전송 |
| 성공 응답 | 201 Created |
| 예외 처리 | 파일 오류, AI 서버 오류, Circuit Breaker Open |

<br>

### 세부 처리 로직

1. 이미지 유효성 검증 (형식/용량)
2. MinIO 객체 스토리지 업로드
3. FastAPI `/predict` 호출
4. 추론 결과 저장 (WaferImageEntity)
5. WebSocket 실시간 Push
6. confidence ≥ 0.90 → Slack 알림 전송

</details>

<br>
<br>


<details>
<summary><h3>2. 추론 결과 조회 기능</h3></summary>

### 결과 목록 조회

| 항목 | 내용 |
|------|------|
| 기능명 | 추론 결과 목록 조회 |
| Endpoint | `GET /api/images` |
| 지원 기능 | 페이징, 정렬, 필터링 |
| 필터 조건 | prediction, defectDetected, source, 날짜 범위 |
| 성공 응답 | 200 OK |

<br>

### 단건 상세 조회

| 항목 | 내용 |
|------|------|
| 기능명 | 단건 추론 결과 조회 |
| Endpoint | `GET /api/images/{id}` |
| 반환 데이터 | 확률 분포 포함 전체 데이터 |
| 성공 응답 | 200 OK |
| 예외 | 404 Not Found |

</details>

<br>
<br>


<details>
<summary><h3>3. 통계 및 분석 기능</h3></summary>

### 전체 통계 조회

| 항목 | 내용 |
|------|------|
| 기능명 | 전체 KPI 통계 |
| Endpoint | `GET /api/images/stats` |
| 반환 항목 | 총 검사 수, 불량 수, 불량률, 평균 신뢰도, 평균 추론 시간 |

<br>

### 일별 통계 조회

| 항목 | 내용 |
|------|------|
| 기능명 | 일별 통계 |
| Endpoint | `GET /api/images/stats/daily` |
| 파라미터 | days (기본 7일) |

<br>

### 불량 유형 분포 조회

| 항목 | 내용 |
|------|------|
| 기능명 | 불량 유형 분포 |
| Endpoint | `GET /api/images/stats/defect-distribution` |
| 반환 데이터 | defectType, count, percentage |

</details>

<br>
<br>



<details>
<summary><h3>4. 삭제 및 관리 기능</h3></summary>

### 추론 기록 삭제

| 항목 | 내용 |
|------|------|
| 기능명 | 추론 기록 삭제 |
| Endpoint | `DELETE /api/images/{id}` |
| 처리 대상 | MySQL 레코드 + MinIO 이미지 |
| 성공 응답 | 204 No Content |

<br>

### 서비스 헬스체크

| 항목 | 내용 |
|------|------|
| 기능명 | 애플리케이션 헬스체크 |
| Endpoint | `GET /api/health` |
| 포함 항목 | MySQL, MinIO, FastAPI 상태 |

</details>

<br>
<br>



<details>
<summary><h3>5. AI 추론 전용 기능 (Internal)</h3></summary>

> 외부 공개 API가 아니라, Application 계층에서 내부 호출하는 전용 Endpoint이다.

### AI 추론 요청

| 항목 | 내용 |
|------|------|
| 기능명 | AI 추론 수행 |
| Endpoint | `POST /predict` |
| 호출 주체 | Spring Boot (Internal Only) |
| 입력 데이터 | imageUrl, imageId |
| 반환 데이터 | prediction, confidence, probabilities, inferenceTimeMs |

<br>

### 헬스 및 준비 상태 체크

| Endpoint | 목적 |
|----------|------|
| `GET /health` | Liveness Probe |
| `GET /health/ready` | Readiness Probe |
| `GET /metrics` | Prometheus 메트릭 |

</details>

<br>
<br>



<details>
<summary><h3>6. 실시간 이벤트 기능</h3></summary>

### WebSocket 연결

| 항목 | 내용 |
|------|------|
| Protocol | STOMP over WebSocket |
| Endpoint | `/ws` |
| 사용 목적 | 실시간 결과 전송 |

<br>

### 이벤트 Topic

| Topic | 설명 |
|-------|------|
| `/topic/predictions` | 신규 추론 결과 |
| `/topic/alerts` | 고신뢰도 불량 알림 |
| `/topic/stats` | 통계 갱신 |
| `/topic/system` | 시스템 이벤트 (CB Open 등) |

</details>

<br>
<br>



<details>
<summary><h3> 7. 예외 처리 및 오류 응답</h3></summary>

### 표준 오류 응답 구조

모든 에러는 통일된 JSON 포맷으로 반환한다.

- timestamp  
- status  
- error  
- code  
- message  
- path  
- requestId  

</details>

<br>

<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [비즈니스 시나리오](https://github.com/msp-architect-2026/kim-minji/wiki/Business-Scenario) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [화면 설계서](https://github.com/msp-architect-2026/kim-minji/wiki/UI-Design-Specification) |