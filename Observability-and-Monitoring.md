
## ▍요약

본 시스템의 관측 전략은 **Metrics + Logs + Health Check + HPA 지표 기반 모니터링**을 중심으로 구성된다.  
PoC 범위이지만, 실제 운영을 가정한 **AI 추론 지연, 오류율, 리소스 사용량, 스케일링 상태**까지 관측 가능하도록 설계한다.

- Metrics: Prometheus
- Visualization: Grafana
- Health Check: Liveness / Readiness Probe
- 확장 지표: HPA (CPU 기반)
- 격리: `monitoring` namespace 분리

---

<details>
<summary><h3>1. 모니터링 아키텍처 구성</h3></summary>

<br>

### ▍전체 구성 흐름

<br>

<img width="500" height="460" alt="image" src="https://github.com/user-attachments/assets/fc7a1dc4-4136-443c-b9f5-35ac08c30540" />

<br>

<br>

### ▍구성 요소 역할

| 구성 요소 | 역할 |
|---|---|
| <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white"/> | 메트릭 수집 |
| <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white"/> | 시각화 |
| <img src="https://img.shields.io/badge/k3s-FFC61C?style=flat-square&logo=kubernetes&logoColor=black"/> | 리소스 메트릭 |
| <img src="https://img.shields.io/badge/Spring%20Actuator-6DB33F?style=flat-square&logo=springboot&logoColor=white"/> | 애플리케이션 메트릭 노출 |
| <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/> | AI 메트릭 노출 |

<br>

</details>

<br>

<details>
<summary><h3>2. 수집 대상 메트릭 (Metrics Scope)</h3></summary>

<br>

### ▍Spring Boot (application)

| 항목 | 목적 |
|---|---|
| HTTP 요청 수 | 트래픽 추이 분석 |
| HTTP 응답 코드 분포 | 오류율 분석 |
| API 평균 응답 시간 | 성능 모니터링 |
| Circuit Breaker 상태 | AI 장애 감지 |
| DB Connection Pool 상태 | DB 병목 확인 |

<br>

### ▍FastAPI (ai-serving)

| 항목 | 목적 |
|---|---|
| `/predict` 요청 수 | AI 호출량 확인 |
| 추론 평균 시간 | 모델 성능 추적 |
| 추론 오류율 | 모델 장애 감지 |
| CPU 사용률 | HPA 기준 지표 |
| 모델 로딩 상태 | readiness 판단 |

<br>

### ▍Kubernetes 레벨

| 항목 | 목적 |
|---|---|
| Pod CPU/Memory | 리소스 모니터링 |
| Replica 수 | HPA 동작 확인 |
| Node 리소스 | 노드 과부하 감지 |
| Pod Restart Count | 장애 탐지 |

<br>

</details>

<br>

<details>
<summary><h3>3. Health Check 설계</h3></summary>

<br>

### ▍Spring Boot

| 유형 | Endpoint | 목적 |
|---|---|---|
| Liveness | `/actuator/health/liveness` | 프로세스 생존 확인 |
| Readiness | `/actuator/health/readiness` | DB/MinIO/AI 연결 확인 |

<br>

### ▍FastAPI

| 유형 | Endpoint | 목적 |
|---|---|---|
| Liveness | `/health` | 서버 생존 여부 |
| Readiness | `/health/ready` | 모델 로딩 완료 여부 |

<br>

### ▍운영 기준

| 상태 | 조치 |
|---|---|
| Readiness Fail | 트래픽 차단 |
| Liveness Fail | Pod 자동 재기동 |

<br>

</details>

<br>

<details>
<summary><h3>4. HPA 모니터링 전략 (AI Serving)</h3></summary>

<br>

### ▍확장 기준

| 항목 | 기준 |
|---|---|
| 대상 | FastAPI Deployment |
| 기준 지표 | CPU 사용률 |
| 최소 Replica | 1 |
| 최대 Replica | 환경에 맞게 설정 |

<br>

### ▍관측 포인트

| 항목 | 의미 |
|---|---|
| Replica 증가 | 트래픽 증가 |
| CPU 급증 | 추론 부하 증가 |
| 스케일 실패 | 리소스 부족 가능성 |

<br>

</details>

<br>

<details>
<summary><h3>5. Grafana 대시보드 구성</h3></summary>

<br>

### ▍Backend Dashboard

| 패널 | 내용 |
|---|---|
| API 요청 수 | 시간대별 트래픽 |
| Error Rate | 4xx/5xx 비율 |
| 평균 응답 시간 | Latency |
| DB Pool 상태 | 커넥션 사용량 |

<br>

### ▍AI Serving Dashboard

| 패널 | 내용 |
|---|---|
| `/predict` 요청 수 | 호출량 |
| 평균 추론 시간 | ms 기준 |
| CPU 사용률 | HPA 기준 |
| Replica 수 | 자동 확장 확인 |

<br>

### ▍Cluster Dashboard

| 패널 | 내용 |
|---|---|
| Node CPU/Memory | 노드 부하 |
| Pod 상태 | CrashLoop 여부 |
| Restart Count | 안정성 지표 |

<br>

</details>

<br>

<details>
<summary><h3>6. 장애 탐지 시나리오</h3></summary>

<br>

### ▍AI 장애 감지

| 증상 | 관측 방법 |
|---|---|
| `/predict` 오류 증가 | 5xx 비율 증가 |
| 추론 시간 급증 | Latency 상승 |
| HPA 확장 반복 | Replica 급증 |

<br>

### ▍Storage 장애 감지

| 증상 | 관측 방법 |
|---|---|
| DB 연결 실패 | readiness fail |
| 저장 실패 | HTTP 500 증가 |
| MinIO 접근 실패 | 업로드 오류 |

<br>

### ▍Application 장애 감지

| 증상 | 관측 방법 |
|---|---|
| Circuit Breaker Open | 상태 메트릭 |
| WebSocket 실패 | 연결 수 감소 |
| Pod 재시작 | Restart count 증가 |

<br>

</details>

<br>

<details>
<summary><h3>7. 관측 설계 원칙</h3></summary>

<br>

| 원칙 | 설명 |
|---|---|
| 계층별 관측 | Application / AI / Cluster 분리 |
| 장애 전파 차단 | Namespace 기반 격리 |
| 자동 확장 추적 | HPA 상태 모니터링 |
| 모델 성능 추적 | inference time 기록 |
| 운영 가시성 확보 | Grafana 대시보드 시각화 |
| GitOps 연계 | 배포 후 즉시 검증 |

<br>

</details>



<br>

<details>
<summary><h3>8. 확장 전략 (APM 도입 계획)</h3></summary>

<br>

본 PoC 단계에서는 Metrics + Health 기반 모니터링을 중심으로 구성하였다.

향후 운영 환경 확장 시에는 다음과 같은 APM(Application Performance Monitoring) 체계를 추가하여
서비스 간 호출 흐름 및 지연 구간을 추적할 수 있도록 확장할 계획이다.

### ▍추가 예정 항목

| 항목 | 목적 |
|---|---|
| Distributed Tracing | Spring ↔ AI 호출 구간 추적 |
| OpenTelemetry 연계 | 표준 기반 트레이싱 확장 |
| Trace 시각화 (Jaeger/Tempo) | 병목 지점 분석 |
| Request Correlation ID 통합 | 요청 단위 추적 |

현재 구조는 해당 APM 확장을 고려하여
Correlation ID 기반 로그 설계를 전제로 한다.

<br>

</details>


<br>