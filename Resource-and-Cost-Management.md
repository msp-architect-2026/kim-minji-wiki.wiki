
<details>
<summary><h3>1. 개요</h3></summary>
<br>

### 문서 목적

이 문서는 웨이퍼 결함 탐지 시스템의 컴퓨팅 리소스 설계 근거, 실측 사용량, 병목 분석, 그리고 비동기 처리 도입 방향을 정리한 운영 레퍼런스다.

시스템은 MacBook Pro M5 위에서 UTM 하이퍼바이저로 구동하는 로컬 VM 3노드 환경이므로 클라우드 과금 모델은 존재하지 않는다. 대신 vCPU·메모리·스토리지라는 고정 리소스를 얼마나 효율적으로 배분했는지, 그리고 부하 증가 시 어떤 지점이 한계에 도달하는지를 명확히 파악하는 것이 이 문서의 핵심이다.

---

### 시스템 컨텍스트

본 시스템은 반도체 제조 공정에서 생성되는 웨이퍼 맵(WM-811K 데이터셋 기반)의 결함 패턴을 9-class CNN으로 분류한다. 실제 fab 환경의 wafer inspection 장비가 생성하는 패턴 이미지가 아닌 26×26 웨이퍼 맵이므로, AI 추론 자체의 연산 부하는 상대적으로 가볍지만 **모델 파일 크기(533MB)**와 **MinIO 오브젝트 스토리지 접근**이 주요 리소스 병목으로 작용한다.

</details>



<details>
<summary><h3>2. 인프라 리소스 설계</h3></summary>
<br>

### 노드별 워크로드 배치 전략

| Node | 역할 | vCPU | RAM | 주요 워크로드 |
|---|---|---|---|---|
| k3s-cp1 | Control Plane + GitOps | 4 | 8G | API Server, ArgoCD, Nginx Ingress |
| k3s-w1 | App + Storage + CI/CD | 4 | 12G | frontend, backend, MySQL, MinIO, GitLab CE |
| k3s-ai2 | AI Serving 전용 | 4 | 8G | ai-serving (FastAPI), HPA |

---

### 배치 설계 근거

**k3s-w1에 RAM 12G 할당**

GitLab CE는 단독으로 2~4GB 메모리를 상시 점유한다. Docker 컨테이너로 운영하면서 동시에 MySQL StatefulSet, MinIO StatefulSet, frontend/backend Pod까지 함께 올려야 하므로 전체 노드 중 가장 큰 메모리를 배정했다. MinIO 모델 파일 버킷(wafer-model, 533MB)과 이미지 버킷(wafer-images)도 이 노드의 로컬 경로에 PVC로 바인딩된다.

**k3s-ai2 AI 전용 노드 분리**

AI 추론은 요청당 메모리 사용 패턴이 불규칙하다. 부하 테스트 결과 9-class 혼합 요청 기준으로 단일 Pod가 피크 시 1.25GiB까지 메모리를 사용했으며, HPA 스케일아웃 시 4개 Pod가 동시에 MinIO에서 533MB 모델을 다운로드하면 네트워크 + 스토리지 I/O가 집중된다. 이 부하가 다른 서비스(backend, MySQL)에 영향을 주지 않도록 전용 노드로 격리했다.

**nodeSelector로 스케줄링 고정**

```yaml
# ai-serving values.yaml
nodeSelector:
  kubernetes.io/hostname: k3s-ai2
```

HPA 스케일아웃 시에도 ai-serving Pod는 반드시 k3s-ai2에만 배치된다. ai2 노드 장애 시 ai-serving 전체가 다운되는 트레이드오프가 있지만, 학습 환경에서는 노드 간 리소스 경합 방지를 우선시했다.

---

### 네임스페이스별 리소스 격리

| 네임스페이스 | 구성 요소 | 설계 의도 |
|---|---|---|
| application | frontend, backend | 앱 레이어 격리 |
| ai-serving | ai-serving, HPA | AI 워크로드 전용, CPU 집약적 |
| storage | MySQL, MinIO | 퍼시스턴트 데이터 격리 |
| monitoring | Prometheus, Grafana, Loki, Promtail | 관측 스택 격리 |
| infra | Nginx Ingress | 트래픽 진입점 격리 |
| gitops | ArgoCD | GitOps 오퍼레이터 격리 |

</details>



<details>
<summary><h3>3. 컴포넌트별 리소스 스펙</h3></summary>
<br>

### 애플리케이션 레이어

| 컴포넌트 | CPU requests | CPU limits | Memory requests | Memory limits | replica |
|---|---|---|---|---|---|
| frontend | 100m | 300m | 128Mi | 256Mi | 1 (고정) |
| backend | 250m | 1000m | 512Mi | 1Gi | 1 (고정) |
| ai-serving | 500m | 1500m | 1Gi | 3Gi | 1~4 (HPA) |

---

### 스토리지 레이어

| 컴포넌트 | CPU requests | CPU limits | Memory requests | Memory limits | PVC |
|---|---|---|---|---|---|
| MySQL | 200m | 1000m | 512Mi | 1Gi | 10Gi (local-path) |
| MinIO | 200m | 600m | 256Mi | 512Mi | 10Gi (local-path) |

---

### 관측 스택

| 컴포넌트 | CPU requests | CPU limits | Memory requests | Memory limits | 비고 |
|---|---|---|---|---|---|
| Prometheus | kube-prometheus-stack 기본값 | kube-prometheus-stack 기본값 | - | - | retention 7d |
| Grafana | kube-prometheus-stack 기본값 | kube-prometheus-stack 기본값 | - | - | anonymous Viewer |
| Loki | 100m | 300m | 256Mi | 512Mi | PVC 없음, 로컬 스토리지 |
| Promtail | 50m | 200m | 128Mi | 256Mi | DaemonSet, 노드당 1개 |

---

### ai-serving 리소스 설계 상세

**limits cpu 1500m (1.5 core) 설정 근거**

ai-serving은 TensorFlow/Keras CNN 추론을 수행한다. 단일 추론 요청의 CPU 사용량은 부하 테스트 기준 피크 약 0.65 core(단일 Pod)였다. HPA 스케일아웃으로 4개 Pod가 동시 실행될 때 노드 총 사용량이 1.8 core(합산)까지 상승했다. k3s-ai2의 vCPU 4 기준 안정적인 헤드룸을 확보하면서 단일 Pod가 노드를 독점하지 않도록 1.5 core로 cap을 설정했다.

**memory limits 3Gi 설정 근거**

모델 메모리 로드 약 533MB + 추론 중 입력 배치 버퍼 + TensorFlow 런타임 오버헤드를 합산하면 피크 1.25GiB가 측정됐다. 스케일아웃 후 4개 Pod 동시 기동 시 각 Pod가 모델을 독립적으로 메모리에 적재하므로 안전 여유를 두어 3Gi로 설정했다.

**requests/limits 비율**

```
cpu:    requests 500m / limits 1500m  → 3배 버스트 허용
memory: requests 1Gi  / limits 3Gi   → 3배 버스트 허용
```

HPA는 `requests` 기준으로 CPU 사용률을 계산한다. requests를 낮게 잡으면 HPA 트리거가 늦어지고, 높게 잡으면 노드 스케줄링 여유가 줄어든다. 500m은 실측 평시 사용량(약 0.1~0.2 core)보다 높지만 HPA 70% 임계값 기준으로 실제 부하 도달 시 적절한 타이밍에 스케일아웃이 발동하도록 조정한 값이다.

</details>



<details>
<summary><h3>4. HPA 설계 및 스케일아웃 동작</h3></summary>
<br>

### HPA 설정값

| 항목 | 값 | 설정 근거 |
|---|---|---|
| minReplicas | 1 | 평시 비용 최소화 |
| maxReplicas | 4 | k3s-ai2 vCPU 4 기준 상한 |
| targetCPUUtilizationPercentage | 70% | requests 500m 기준 350m 초과 시 트리거 |
| scaleDown cooldown | 기본값 (5분) | 불필요한 스케일다운 방지 |

---

### 스케일아웃 타임라인 (30VU 부하테스트 실측)

| 시각 | 이벤트 | Pod 수 |
|---|---|---|
| T+0 | 부하 시작 | 1개 |
| T+2분 | CPU 70% 초과, HPA 트리거 | 1 → 4개 |
| T+2~7분 | 신규 Pod Cold Start (MinIO 모델 다운로드 533MB × 3개) | 4개 (NotReady) |
| T+7분 | 4개 Pod 모두 Ready, 응답시간 안정화 | 4개 (Ready) |
| T+12분 | 부하 해소, 스케일다운 | 4 → 1개 |

**스케일아웃 트리거 → 실제 트래픽 처리 가능까지 약 5분 소요**

이 지연의 직접 원인은 Cold Start다. 신규 Pod 3개가 동시에 MinIO에서 533MB 모델을 다운로드하면서 MinIO I/O와 네트워크 대역이 집중 소모된다. Readiness Probe 강화로 모델 로딩 완료 전 트래픽 유입은 차단했지만, 다운로드 자체의 지연은 구조적으로 잔존한다.

---

### Readiness Probe 강화 (Cold Start 개선)

**문제**: 기존 `/health`가 서버 기동 즉시 200 반환 → 모델 미로딩 상태에서 트래픽 수신 → 첫 요청 시 MinIO 다운로드 발생

**개선 내용**

```python
# FastAPI lifespan에서 startup 시 모델 미리 로딩
model_ready = False

@asynccontextmanager
async def lifespan(app: FastAPI):
    global model_ready
    get_model()       # MinIO에서 533MB 다운로드 + 메모리 로드
    model_ready = True
    yield

@app.get("/health")
def health():
    if not model_ready:
        raise HTTPException(status_code=503)
    return {"status": "UP"}
```

**Probe 설정값 변경**

| 항목 | 변경 전 | 변경 후 | 근거 |
|---|---|---|---|
| readiness initialDelaySeconds | 30s | 60s | 동시 다운로드 여유 확보 |
| readiness periodSeconds | 15s | 10s | 더 자주 체크 |
| readiness failureThreshold | 6 | 12 | 최대 2분(10s × 12) 대기 허용 |
| liveness initialDelaySeconds | 60s | 120s | readiness보다 여유 있게 |

**검증 결과**: Pod 기동 → Ready 전환까지 약 79초, 모델 로딩 완료 후에만 `/health` 200 반환 확인

</details>



<details>
<summary><h3>5. 스토리지 리소스 관리</h3></summary>
<br>

### PersistentVolume 구조

```
k3s-w1 로컬 디스크
├── MySQL PVC  10Gi  → /var/lib/rancher/k3s/storage/<pvc-uuid>/
└── MinIO PVC  10Gi  → /var/lib/rancher/k3s/storage/<pvc-uuid>/
```

local-path-provisioner를 사용하므로 PV는 k3s-w1 로컬 경로에 직접 바인딩된다. MySQL과 MinIO 모두 `nodeSelector: k3s-w1`로 고정해 PV가 항상 같은 노드에서 접근 가능하다.

---

### MinIO 버킷 구성 및 용량

| 버킷 | 용도 | 예상 용량 | 비고 |
|---|---|---|---|
| wafer-images | 업로드 웨이퍼 이미지 | 가변 | 요청당 PNG 1장 |
| wafer-model | AI 모델 파일 | 533MB 고정 | wafer_defect_model.h5 |
| wafer-backup | MySQL 덤프 + 이미지/모델 백업 | wafer-images + 533MB + MySQL 덤프 | 증분 백업 |

**wafer-model 버킷 설계 의도**: 모델 파일을 컨테이너 이미지에 포함하지 않고 런타임에 MinIO에서 다운로드하는 구조다. 이미지 크기를 수백 MB 줄이고, 모델 교체 시 재빌드·재배포 없이 버킷 파일만 교체하면 되는 운영 유연성을 확보한다. 단, HPA 스케일아웃 시 Cold Start 지연이라는 트레이드오프가 있다.

---

### 백업 CronJob 리소스

| CronJob | 스케줄 | 방식 | 저장 위치 |
|---|---|---|---|
| MySQL 백업 | 매일 02:00 | mysqldump → SQL 파일 | wafer-backup/backup_YYYYMMDD_HHMMSS.sql |
| MinIO 백업 | 매일 03:00 | mc mirror (증분) | wafer-backup/wafer-images, wafer-backup/wafer-model |

```yaml
successfulJobsHistoryLimit: 3
failedJobsHistoryLimit: 1
restartPolicy: OnFailure
```

백업 CronJob은 커스텀 이미지(mysql-client + mc, ARM64)를 사용한다. GitLab CI kaniko로 빌드해 GitLab Registry에 저장하고 ArgoCD GitOps로 배포한다.

</details>



<details>
<summary><h3>6. 모니터링 기반 리소스 사용 실측</h3></summary>
<br>

### 부하 단계별 리소스 사용량 비교

| 단계 | VU | 클러스터 CPU | 클러스터 Memory | ai-serving CPU (피크) | ai-serving Memory (피크) |
|---|---|---|---|---|---|
| 베이스라인 (단일 이미지) | 10 | 2.79% | 36.9% | 0.65 core | 442 MiB |
| 혼합 10VU (9-class) | 10 | 2.80% | 36.5% | 0.65 core | **1.25 GiB** |
| HPA 30VU | 30 | 2.33% | 37.0% | **1.8 core (4Pod 합산)** | **1.75 GiB** |

**클러스터 전체 CPU가 낮게 유지되는 이유**: ai-serving이 k3s-ai2 전용 노드에 격리되어 있어 클러스터 평균 CPU에 잘 반영되지 않는다. ai-serving Pod 단위로 봐야 실제 부하를 파악할 수 있다.

**메모리 사용 패턴**: 혼합 이미지 요청 시 ai-serving 메모리가 442MiB → 1.25GiB로 183% 증가했다. 9개 클래스 이미지마다 전처리 버퍼 크기가 다르고 TensorFlow 그래프 실행 캐시가 축적되는 것이 원인으로 추정된다. HPA 스케일아웃 후 테스트 종료 시 499MiB로 자동 해제됐다.

---

### Prometheus 메트릭 수집 구성

| 대상 | 엔드포인트 | interval | 방식 |
|---|---|---|---|
| backend | /actuator/prometheus | 30s | Spring Boot Actuator + Micrometer |
| ai-serving | /metrics | 30s | prometheus_fastapi_instrumentator |
| 노드 전체 | node-exporter | 기본값 | kube-prometheus-stack DaemonSet |
| Pod/Deployment 상태 | kube-state-metrics | 기본값 | kube-prometheus-stack |

---

### 주요 PromQL (Grafana 대시보드)

**Backend**

```promql
# 요청 처리율
rate(http_server_requests_seconds_count{job="backend-backend"}[1m])

# 평균 응답시간
rate(http_server_requests_seconds_sum[1m]) / rate(http_server_requests_seconds_count[1m])

# 에러율 (5xx)
sum(rate(http_server_requests_seconds_count{status=~"5.."}[1m])) or vector(0)
```

**AI Serving**

```promql
# 추론 요청 처리율
rate(http_requests_total{job="ai-serving-ai-serving"}[1m])

# 평균 추론 응답시간
rate(http_request_duration_seconds_sum[1m]) / rate(http_request_duration_seconds_count[1m])
```

</details>




<details>
<summary><h3>7. Circuit Breaker와 리소스 보호</h3></summary>
<br>

### 설계 배경

AI 서빙 장애 시 백엔드가 타임아웃(기존 60s)까지 스레드를 점유하는 구조는 스레드 풀 고갈로 이어진다. 30VU 부하테스트에서 이 문제가 실제로 관측됐으며, Circuit Breaker 없이는 AI 서버 장애가 백엔드 전체 서비스 장애로 확산됐다.

---

### Resilience4j Circuit Breaker 설정

| 설정 | 값 | 의미 |
|---|---|---|
| sliding-window-type | COUNT_BASED | 요청 건수 기반 판단 |
| sliding-window-size | 10 | 최근 10건 기준 |
| failure-rate-threshold | 50% | 실패율 50% 초과 시 OPEN |
| wait-duration-in-open-state | 30s | OPEN 유지 시간 |
| permitted-calls-in-half-open | 3 | HALF-OPEN 테스트 건수 |
| timeout-duration | 10s | AI 서버 응답 타임아웃 (기존 60s → 10s) |

---

### 상태 전환 로그 (장애 주입 실측)

```
09:35:40 - CLOSED → OPEN   (실패율 50% 초과)
09:35:44 - OPEN 상태 - 요청 즉시 차단
09:36:10 - OPEN → HALF_OPEN (30초 후 자동 전환)
           복구 후 추론 성공 → CLOSED 전환
```

**HALF_OPEN → OPEN 재진입 패턴 (Cold Start 연동)**

```
09:56:11 - OPEN → HALF_OPEN
09:56:14 - HALF_OPEN에서 ai-serving으로 요청 전송
09:57:06 - HALF_OPEN → OPEN (신규 Pod Cold Start로 10s 타임아웃 초과)
09:57:36 - OPEN → HALF_OPEN (30초 후 재전환)
```

HPA 스케일아웃 + Cold Start 구간에서 HALF_OPEN 재진입 사이클이 반복되는 패턴이다. 이는 Circuit Breaker 단독으로는 해결할 수 없는 Cold Start 구조 문제다.

---

### CB 도입 전후 리소스 관점 개선

| 항목 | 도입 전 | 도입 후 |
|---|---|---|
| AI 장애 시 스레드 점유 | 최대 60s × (VU 수) | 즉시 해제 |
| 에러율 (30VU) | 3.4% | 0.82% (CB+Readiness 후) |
| 최대 응답시간 | 60s | 12.22s |
| 타임아웃 | 60s | 10s |

</details>




<details>
<summary><h3>8. 부하테스트 SLA 달성 현황</h3></summary>
<br>

### SLA 목표 설정 근거

| 항목 | 목표값 | 근거 |
|---|---|---|
| p95 응답시간 | 500ms 이하 | 이미지 업로드 + AI 추론 + DB 저장 복합 작업 특성 반영 |
| 평균 응답시간 | 200ms 이하 | 웜업 후 기본 응답시간(84ms) 대비 2배 여유 |
| 에러율 | 1% 미만 | 산업용 시스템 기준 |
| 가용성 | 99% 이상 | 로컬 VM 3노드 환경 기준 |

---

### 단계별 SLA 달성 결과

| 단계 | VU | p95 500ms | 평균 200ms | 에러율 1% | 가용성 99% | 종합 |
|---|---|---|---|---|---|---|
| 베이스라인 (단일) | 10 | ✅ 168ms | ✅ 84ms | ✅ 0% | ✅ 100% | **전체 달성** |
| 혼합 10VU | 10 | ✅ 284ms | ❌ 338ms | ✅ 0.5% | ✅ 99.5% | **부분 달성** |
| HPA 30VU (개선 전) | 30 | ❌ 1,240ms | ❌ 2,290ms | ❌ 3.4% | ❌ 96.6% | **미달성** |
| CB 구현 후 30VU | 30 | ❌ 3,460ms | ❌ 1,880ms | ❌ 20.88% | ❌ 79.1% | **미달성** |
| CB+Readiness 30VU | 30 | ❌ 9,060ms | ❌ 2,410ms | ✅ **0.82%** | ✅ **99.17%** | **부분 달성** |

**p95 상승 해석**: CB 단독 구현 후 p95가 1,240ms → 3,460ms → 9,060ms로 상승했다. 이는 성능 저하가 아니라 타임아웃이 60s → 10s로 단축되어 빠른 실패가 더 빨리 측정되고, HPA 스케일아웃 시 동시 Cold Start 구간의 대기 요청이 p95에 누적된 결과다.

**10VU 이하 정상 부하에서는 에러율·가용성 SLA 모두 달성 가능하다.**

</details>




<details>
<summary><h3>9. 병목 분석 및 원인</h3></summary>
<br>

### 확인된 병목 3가지

**1. AI 서빙 Cold Start (우선순위: 높음)**

새 Pod 기동 시마다 MinIO에서 533MB 모델을 다운로드해 약 10초의 Cold Start가 발생한다. HPA 스케일아웃 시 신규 Pod 3개가 동시에 다운로드를 시도하면 MinIO I/O 집중 + 기존 1개 Pod가 전체 부하를 혼자 감당하는 구간이 발생한다.

```
스케일아웃 트리거 → 신규 Pod 기동 → MinIO 동시 다운로드 (533MB × 3)
→ 기존 1개 Pod 과부하 → 에러 누적 → p95 급등
```

**개선 현황**: Readiness Probe 강화(initialDelaySeconds 60s, failureThreshold 12)로 모델 로딩 완료 전 트래픽 차단. 다운로드 지연 자체는 잔존.

---

**2. MinIO 동시 접근 병목 (우선순위: 중간)**

30VU 동시 요청에서 `SdkClientException` 발생. 이미지 업로드(wafer-images 버킷)와 AI 추론(wafer-model 버킷 모델 로딩)이 동기적으로 같은 MinIO 인스턴스에 접근한다. 단일 MinIO Pod(requests cpu 200m / memory 256Mi)가 동시 I/O 집중을 감당하지 못하는 구조다.

**개선 현황**: 미구현. 비동기 처리 분리가 근본 해결책.

---

**3. 동기 파이프라인 구조 (우선순위: 중간)**

현재 `/ai/predict` 요청 처리 흐름이 완전 동기다.

```
클라이언트 요청 대기
    ↓
1. 파일 유효성 검사   (즉시)
2. MinIO 업로드       (I/O 대기)  ← 병목
3. AI 서빙 호출       (네트워크 + 추론 대기)  ← 병목
4. MySQL 저장         (I/O 대기)
    ↓
클라이언트 응답
```

MinIO 업로드와 AI 추론이 모두 완료되어야 클라이언트에 응답할 수 있다. 부하 증가 시 각 단계의 지연이 누적되어 응답시간이 선형적으로 증가한다.

</details>




<details>
<summary><h3>10. 비동기 처리 도입 방향 (미구현)</h3></summary>
<br>

### 도입 배경

30VU 고부하 환경에서 p95 SLA(500ms) 미달성의 근본 원인은 동기 파이프라인이다. MinIO 업로드 완료를 기다린 후 AI 추론을 순차 호출하는 구조에서 각 I/O 지연이 클라이언트 응답시간에 직접 반영된다.

비동기 처리를 도입하면 클라이언트는 파일 수신 즉시 작업 ID를 받고, 추론 결과는 폴링 또는 웹소켓으로 수신하는 구조로 전환된다. 이렇게 하면 MinIO I/O와 AI 추론 지연이 클라이언트 응답시간에서 분리된다.

---

### 제안 아키텍처

```
클라이언트
    │
    │ POST /ai/predict (파일)
    ▼
Backend (Spring Boot)
    │ 1. 파일 유효성 검사  (즉시)
    │ 2. 작업 ID 생성 (UUID)
    │ 3. 작업 상태 PENDING으로 MySQL 저장
    │ 4. 202 Accepted + { jobId } 즉시 반환  ← 클라이언트 대기 해제
    │
    │ [비동기]
    │ 5. MinIO 업로드 (CompletableFuture / @Async)
    │ 6. AI 서빙 호출
    │ 7. 결과 MySQL 업데이트 → 상태 COMPLETED
    ▼

클라이언트 (폴링 방식)
    │ GET /ai/jobs/{jobId}/status
    │   → { status: "PENDING" | "COMPLETED" | "FAILED", result?: {...} }
    ▼
```

---

### 구현 고려사항

**Spring Boot 비동기 처리**

```java
// @Async + ThreadPoolTaskExecutor 설정
@Configuration
@EnableAsync
public class AsyncConfig {
    @Bean(name = "aiTaskExecutor")
    public Executor aiTaskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(4);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(50);
        executor.setThreadNamePrefix("ai-task-");
        return executor;
    }
}

@Async("aiTaskExecutor")
public CompletableFuture<AiResult> processAsync(String jobId, MultipartFile file) {
    // 1. MinIO 업로드
    // 2. AI 서빙 호출
    // 3. MySQL 결과 업데이트
}
```

**작업 상태 관리**

현재 `wafer_image` 테이블에 `status` 컬럼(PENDING / PROCESSING / COMPLETED / FAILED) 추가가 필요하다. MySQL 폴링 방식은 단순하지만 요청이 많아지면 DB 부하가 증가한다. 학습 환경에서는 MySQL 폴링으로 시작하고, 이후 Redis Pub/Sub 또는 웹소켓으로 고도화하는 방향이 현실적이다.

**프론트엔드 대응**

```javascript
// 폴링 방식 (단순)
const pollJobStatus = async (jobId) => {
  const interval = setInterval(async () => {
    const { data } = await axios.get(`/ai/jobs/${jobId}/status`);
    if (data.status === 'COMPLETED') {
      clearInterval(interval);
      setResult(data.result);
    } else if (data.status === 'FAILED') {
      clearInterval(interval);
      setError(data.error);
    }
  }, 1000); // 1초 간격 폴링
};
```

---

### 도입 시 예상 효과

| 항목 | 현재 (동기) | 비동기 도입 후 |
|---|---|---|
| 클라이언트 응답시간 | MinIO + AI 추론 합산 (평균 338ms~2,290ms) | 즉시 202 반환 (~10ms) |
| MinIO 병목 노출 여부 | 클라이언트 응답시간에 직접 반영 | 백그라운드에서 처리, 클라이언트 무관 |
| HPA Cold Start 영향 | p95 급등으로 직접 반영 | 대기열로 흡수, p95 안정화 |
| 구현 복잡도 | 낮음 | 중간 (상태 관리 + 폴링 UI 필요) |

---

### 비동기 처리 미구현 사유

시간 제약으로 이번 구축 범위에서는 제외했다. 현재 동기 파이프라인은 10VU 이하 정상 부하에서 SLA를 달성하므로 학습 환경 기준으로 운영 가능한 수준이다. 비동기 처리는 프로덕션 전환 전 우선순위 높은 개선 항목으로 남겨둔다.

</details>




<details>
<summary><h3>11. 프로덕션 전환 시 개선 항목</h3></summary>
<br>

### 리소스 가용성

| 항목 | 현재 | 개선 방향 |
|---|---|---|
| MySQL | 단일 StatefulSet, CronJob 백업 | Primary-Replica 이중화 |
| MinIO | 단일 Pod, 단일 PVC | 분산 모드 (4+ Pod), 다중 PVC |
| ai-serving 모델 | Cold Start (매 기동 533MB 다운로드) | init container로 사전 다운로드 또는 PVC 캐싱 |
| Loki 로그 | PVC 없음, Pod 재시작 시 소실 | MinIO 백엔드 연동, retention 7d 설정 |

---

### 보안

| 항목 | 현재 | 개선 방향 |
|---|---|---|
| Ingress TLS | HTTP | cert-manager + Let's Encrypt |
| Grafana 인증 | anonymous Viewer 허용 | OAuth 또는 LDAP 연동 |
| 서비스 노출 | NodePort + /etc/hosts | LoadBalancer + ExternalDNS |
| Secret 관리 | Sealed Secrets (backend만 적용) | 전체 컴포넌트 확대 적용 |

---

### AI 서빙

| 항목 | 현재 | 개선 방향 |
|---|---|---|
| 서빙 프레임워크 | FastAPI + TensorFlow Keras | Triton Inference Server 도입 검토 |
| 모델 관리 | MinIO 단일 파일 | 모델 버전 관리 체계 (MLflow 등) |
| 배치 추론 | 미지원 | 요청 배치 처리로 처리량 향상 |
| 비동기 처리 | 미구현 | Spring Boot @Async + 폴링 API |

---

### 반도체 도메인 관점 한계

본 시스템은 공개 데이터셋(WM-811K) 기반의 학습·포트폴리오 목적 프로젝트다. 실제 반도체 fab 환경 적용 전 아래 항목의 검토가 필요하다.

- **입력 데이터 분포**: WM-811K의 26×26 웨이퍼 맵과 실제 fab의 고해상도 inspection 이미지는 도메인이 다르다. 실환경 데이터로 재학습이 필요하다.
- **none 클래스 처리**: 현재 none 클래스(정상)가 학습 데이터의 94%를 차지한다. 실제 공정에서의 불량률과 분포가 다를 경우 분류 임계값 튜닝이 필요하다.
- **추론 지연**: 26×26 소형 입력 기준으로 평균 84ms(베이스라인)지만, 고해상도 실제 이미지로 확장 시 전처리 + 추론 시간이 비선형적으로 증가할 수 있다.
- **모델 파라미터 수**: 44M 파라미터 중 Dense 레이어가 대부분을 차지하는 구조는 소형 입력 대비 과도하게 크다. 경량화(MobileNet, EfficientNet 계열)로 추론 속도와 메모리 사용량 모두 개선 여지가 있다.

</details>


<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [백업 및 복구](https://github.com/msp-architect-2026/kim-minji/wiki/Backup-and-Recovery) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [회의록 및 피드백](https://github.com/msp-architect-2026/kim-minji/wiki/Meeting-Notes-and-Feedback) |