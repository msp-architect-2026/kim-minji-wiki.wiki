
## ▍요약

본 시스템은 **ARM64 기반 온프레미스 멀티노드 k3s 환경**에서  
AI 추론 서비스의 안정적 운영을 목표로 한다.

성능 전략은

- 병목 구간 식별
- AI 추론 부하 분산
- 무중단 확장
- 통계 조회 최적화
- 노드 단위 확장 가능성 확보

를 중심으로 설계한다.

---

<details>
<summary><h3>1. 성능 설계 목표</h3></summary>

<br>

| 구분 | 목표 |
|---|---|
| 응답 시간 | 업로드 → 결과 반환까지 안정적 처리 |
| AI 추론 시간 | 모델 평균 추론 시간 추적 |
| 동시 처리 | 다중 요청 시 안정성 유지 |
| 확장성 | HPA 기반 자동 확장 |
| 데이터 조회 | 통계 쿼리 최적화 |
| 노드 확장 | Worker 추가 시 수평 확장 가능 |

<br>

</details>

<br>

<details>
<summary><h3>2. 병목 구간 분석 (Potential Bottlenecks)</h3></summary>

<br>

### ▍주요 병목 후보

| 구간 | 위험 요소 |
|---|---|
| 이미지 업로드 | 파일 I/O 지연 |
| AI 추론 | CPU 연산 부하 |
| DB 저장 | Connection Pool 고갈 |
| 통계 조회 | 대량 데이터 스캔 |
| WebSocket 이벤트 | 동시 연결 증가 |

<br>

### ▍병목 대응 전략

| 구간 | 대응 전략 |
|---|---|
| AI 추론 | HPA 확장 |
| DB 조회 | 인덱스 + 집계 테이블 |
| 업로드 | 파일 용량 제한 |
| 통계 | daily_stats 캐싱 |
| 노드 부하 | AI 전용 노드 격리 |

<br>

</details>

<br>

<details>
<summary><h3>3. AI Serving 확장 전략 (HPA 중심)</h3></summary>

<br>

### ▍HPA 정책

| 항목 | 설정 기준 |
|---|---|
| 대상 | FastAPI Deployment |
| 지표 | CPU 사용률 |
| 최소 Replica | 1 |
| 최대 Replica | 환경에 맞게 설정 |
| 스케일 방식 | 수평 확장 (Replica 증가) |

<br>

### ▍확장 흐름

트래픽 증가 <br>
↓ <br>
CPU 사용률 상승 <br>
↓ <br>
HPA 감지 <br>
↓ <br>
Replica 증가 <br>
↓<br> 
로드 분산 <br>
<br>

### ▍확장 설계 의도

- AI 연산 부하를 자동 분산
- application 계층과 리소스 충돌 방지
- 추후 GPU 노드 확장 대비 가능



<br>

</details>

<br>

<details>
<summary><h3>4. 데이터 조회 성능 전략</h3></summary>

<br>

### ▍인덱스 전략

| 테이블 | 인덱스 목적 |
|---|---|
| wafer_image | prediction, created_at, defect_detected |
| daily_stats | date unique |
| overall_stats | 단일 레코드 캐싱 |

<br>

### ▍집계 최적화 전략

| 전략 | 설명 |
|---|---|
| daily_stats | 매일 집계 저장 |
| overall_stats | 싱글톤 캐시 테이블 |
| API 분리 | 조회 API와 업로드 API 분리 |

<br>

### ▍성능 효과

- 대량 데이터 GROUP BY 최소화
- 통계 조회 시 Full Scan 방지
- Dashboard 로딩 속도 향상

<br>

</details>

<br>

<details>
<summary><h3>5. 리소스 관리 전략 (Requests/Limits)</h3></summary>

<br>

### ▍Deployment 리소스 설정

| 구성 | 전략 |
|---|---|
| Spring Boot | 안정적 request/limit 설정 |
| FastAPI | CPU 중심 설정 |
| MySQL | 메모리 확보 |
| MinIO | I/O 안정성 확보 |

<br>

### ▍리소스 분리 효과

- AI 부하가 Backend에 영향 차단
- 노드 단위 리소스 고갈 방지
- HPA 동작 안정화

<br>

</details>

<br>

<details>
<summary><h3>6. 노드 확장 전략 (Multi-Node 확장)</h3></summary>

<br>

### ▍현재 구조

| 노드 | 역할 |
|---|---|
| MacBook Pro M5 | Control Plane + Worker |
| MacBook Air M2 | AI Worker 전용 |

<br>

### ▍확장 시나리오

| 확장 방식 | 설명 |
|---|---|
| Worker 추가 | 새로운 ARM64 노드 Join |
| AI 노드 증설 | 추론 전용 노드 수평 확장 |
| GPU 노드 전환 | nodeAffinity 조정 |
| Storage 분리 | 외부 DB/Storage 연계 |

<br>

### ▍확장 설계 핵심

- 클러스터 확장은 선언형 구조 유지
- Helm values 수정 → GitOps 반영
- 기존 아키텍처 변경 없이 노드 추가 가능

<br>

</details>

<br>

<details>
<summary><h3>7. 모델 성능 관리 전략</h3></summary>

<br>

### ▍추적 항목

| 항목 | 목적 |
|---|---|
| inference_time_ms | 평균 추론 시간 추적 |
| confidence 평균 | 모델 안정성 확인 |
| model_version | 버전별 비교 가능 |

<br>

### ▍버전별 성능 비교

| 항목 | 활용 |
|---|---|
| latency 비교 | 모델 경량화 판단 |
| 오류율 비교 | 모델 품질 검증 |
| HPA 영향도 | 리소스 효율성 분석 |

<br>

</details>

<br>

<details>
<summary><h3>8. 무중단 배포 전략</h3></summary>

<br>

| 요소 | 전략 |
|---|---|
| RollingUpdate | Pod 점진 교체 |
| Readiness Probe | 준비 완료 전 트래픽 차단 |
| Liveness Probe | 장애 시 자동 재기동 |
| ArgoCD Rollback | 즉시 복구 가능 |

<br>

</details>

<br>

<details>
<summary><h3>9. 성능 검증 체크리스트</h3></summary>

<br>

| 항목 | 확인 방법 |
|---|---|
| 평균 추론 시간 | Prometheus/Grafana |
| HPA 확장 여부 | `kubectl get hpa` |
| API 응답 시간 | Actuator metrics |
| DB 응답 속도 | Slow Query 여부 |
| Pod Restart | 안정성 확인 |
| 노드 리소스 | CPU/Memory 사용량 |

<br>

</details>


<br>


<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [보안 정책](https://github.com/msp-architect-2026/kim-minji/wiki/Security-Policy) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [설계 대비 변경 사항](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Design-Revisions-&-Updates) |