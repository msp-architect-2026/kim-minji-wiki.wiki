<details>
<summary><h3>개요</h3></summary>
<br>

웨이퍼 결함 탐지 시스템의 운영 가시성 확보를 위해 메트릭 수집/시각화 스택과 로그 수집 스택을 분리 구성했다. 인프라 레벨 메트릭(노드 CPU/메모리/디스크)부터 애플리케이션 레벨 메트릭(요청 처리율, 응답시간, 에러율), 로그까지 단일 Grafana에서 통합 조회 가능한 구조다.

```
[ Prometheus Stack ]          [ Loki Stack ]
kube-prometheus-stack         loki-loki-stack
├─ Prometheus                 ├─ Loki (로그 저장)
├─ Grafana                    └─ Promtail DaemonSet (수집)
├─ node-exporter DaemonSet
└─ kube-state-metrics

[ 앱 메트릭 엔드포인트 ]
├─ backend     → /actuator/prometheus  (Spring Boot Actuator + Micrometer)
└─ ai-serving  → /metrics              (prometheus_fastapi_instrumentator)
```

</details>



<details>
<summary><h3>스택 구성 및 배포</h3></summary>
<br>

**kube-prometheus-stack**

`kim-minji-infra/monitoring` 경로에 Helm Chart로 관리. ArgoCD가 `prune: true`, `selfHeal: true`로 Git 상태를 엄격하게 강제한다.

```bash
# k3s-cp1에서 실행
kubectl get pods -n monitoring
```

핵심 설정 (`values.yaml`):

```yaml
grafana:
  grafana.ini:
    auth.anonymous:
      enabled: true
      org_role: Viewer
    security:
      allow_embedding: true     # 프론트 iframe 임베드용
    server:
      domain: grafana.wafer.local
    date_formats:
      default_timezone: Asia/Seoul

prometheus:
  prometheusSpec:
    retention: 7d
    serviceMonitorSelectorNilUsesHelmValues: false  # 핵심: 모든 네임스페이스의 ServiceMonitor 수집

alertmanager:
  enabled: false
```

> `serviceMonitorSelectorNilUsesHelmValues: false` 설정이 없으면 Prometheus가 같은 Helm release의 ServiceMonitor만 수집한다. 이 값을 false로 설정해야 monitoring 네임스페이스 외부(application, ai-serving)에 있는 ServiceMonitor도 감지한다.

---

**Loki 스택**

`kim-minji-infra/loki` 경로에 별도 ArgoCD Application으로 관리. `loki-loki-stack` umbrella chart로 Loki + Promtail을 함께 배포했다.

```bash
# k3s-cp1에서 실행
kubectl get daemonset -n monitoring
# loki-promtail: DESIRED 3 / READY 3 → 전체 노드 수집 확인

kubectl get pods -n monitoring | grep loki
```

Promtail이 DaemonSet으로 전체 3노드(k3s-cp1, k3s-w1, k3s-ai2)에 배포되어 각 노드의 컨테이너 로그를 Loki로 전송한다.

</details>


<details>
<summary><h3>애플리케이션 메트릭 엔드포인트 구현</h3></summary>
<br>

**Backend (Spring Boot)**

`build.gradle` 의존성:

```groovy
implementation 'org.springframework.boot:spring-boot-starter-actuator'
implementation 'io.micrometer:micrometer-registry-prometheus'
```

`application.properties` 설정:

```properties
management.endpoints.web.exposure.include=health,info,prometheus
management.endpoint.prometheus.enabled=true
```

수집 엔드포인트: `GET /actuator/prometheus`

---

**AI Serving (FastAPI)**

```python
from prometheus_fastapi_instrumentator import Instrumentator

app = FastAPI()
Instrumentator().instrument(app).expose(app)
```

수집 엔드포인트: `GET /metrics`

</details>



<details>
<summary><h3>ServiceMonitor 구성</h3></summary>
<br>

Prometheus Operator가 ServiceMonitor CRD를 감지해서 자동으로 스크레이프 대상을 추가하는 구조다. 각 앱 Helm chart에 포함시켜 ArgoCD GitOps로 배포했다.

**핵심 조건:** ServiceMonitor에 `release: monitoring` label이 있어야 kube-prometheus-stack의 Prometheus가 감지한다.

`backend-servicemonitor`:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: backend-servicemonitor
  namespace: monitoring
  labels:
    release: monitoring          # 필수: Prometheus selector 조건
spec:
  endpoints:
  - interval: 30s
    path: /actuator/prometheus
    port: http
  namespaceSelector:
    matchNames:
    - application                # 실제 backend Pod이 있는 네임스페이스
  selector:
    matchLabels:
      app.kubernetes.io/name: backend
```

`ai-serving-servicemonitor`:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: ai-serving-servicemonitor
  namespace: monitoring
  labels:
    release: monitoring
spec:
  endpoints:
  - interval: 30s
    path: /metrics
    port: http
  namespaceSelector:
    matchNames:
    - ai-serving
  selector:
    matchLabels:
      app.kubernetes.io/name: ai-serving
```

수집 확인:

```bash
# k3s-cp1에서 실행
kubectl get servicemonitor -n monitoring

kubectl port-forward svc/monitoring-kube-prometheus-prometheus -n monitoring 9090:9090
# 브라우저 → http://localhost:9090/targets
# backend-servicemonitor, ai-serving-servicemonitor 상태 UP 확인
```

</details>



<details>
<summary><h3>Grafana 대시보드</h3></summary>
<br>

**대시보드 구성**

| 대시보드 | 용도 | 출처 |
|---|---|---|
| Kubernetes / Compute Resources / Cluster | 클러스터 전체 리소스 현황 | kube-prometheus-stack 기본 제공 |
| backend-ai.json | Backend + AI 앱 메트릭 | 직접 작성 |
| loki-logs.json | 앱 로그 조회 | 직접 작성 |

---

**GitOps 관리 방식**

직접 작성한 대시보드 2개는 `monitoring-grafana-dashboards-default` ConfigMap으로 관리된다. Grafana sidecar가 이 ConfigMap을 감지해서 자동으로 provisioning한다. Grafana Pod를 재시작해도 ArgoCD가 Git 기준으로 복원하기 때문에 대시보드가 영구 보존된다.

```bash
# 대시보드 ConfigMap 확인
kubectl get configmap monitoring-grafana-dashboards-default -n monitoring -o yaml | grep -E "^  [a-z].*json"
# backend-ai.json, loki-logs.json 확인
```

values.yaml sidecar 설정:

```yaml
grafana:
  sidecar:
    dashboards:
      enabled: true
      label: grafana_dashboard    # 이 label 달린 ConfigMap 자동 감지
```

---

**주요 PromQL**

Backend:

```promql
# 요청 처리율
rate(http_server_requests_seconds_count{job="backend-backend"}[1m])

# 평균 응답시간
rate(http_server_requests_seconds_sum[1m]) / rate(http_server_requests_seconds_count[1m])

# 에러율 (5xx)
sum(rate(http_server_requests_seconds_count{status=~"5.."}[1m])) or vector(0)
```

AI Serving:

```promql
# 요청 처리율
rate(http_requests_total{job="ai-serving-ai-serving"}[1m])

# 평균 응답시간
rate(http_request_duration_seconds_sum[1m]) / rate(http_request_duration_seconds_count[1m])
```

---

**Loki 로그 쿼리**

DataSource: `http://loki.monitoring.svc.cluster.local:3100`

```logql
# AI serving 로그
{namespace="ai-serving"}

# Backend 로그
{namespace="application", container="backend"}
```

</details>



<details>
<summary><h3>프론트엔드 연동 (/monitoring 페이지)</h3></summary>
<br>

Grafana `allow_embedding: true` + `auth.anonymous: Viewer` 설정으로 별도 로그인 없이 iframe 임베드를 구현했다.

트래픽 흐름:

```
브라우저 → grafana.wafer.local:32088
         → 맥북 /etc/hosts → 192.168.0.57
         → Nginx Ingress → monitoring/monitoring-grafana:80
         → Grafana Pod → iframe 렌더링
```

Grafana 설정 확인:

```bash
# k3s-cp1에서 실행
kubectl get configmap monitoring-grafana -n monitoring -o yaml | grep -A20 "grafana.ini"
```

</details>



<details>
<summary><h3>트러블슈팅</h3></summary>
<br>

**ServiceMonitor가 Prometheus에 감지되지 않는 문제**

- **증상:** ServiceMonitor 배포 후 Prometheus `/targets`에 backend, ai-serving이 나타나지 않음
- **원인:** ServiceMonitor에 `release: monitoring` label 누락. kube-prometheus-stack Prometheus는 기본적으로 이 label이 있는 ServiceMonitor만 수집 대상으로 인식한다.
- **해결:** `metadata.labels`에 `release: monitoring` 추가

```yaml
metadata:
  labels:
    release: monitoring
```

확인 방법:

```bash
# k3s-cp1에서 실행
kubectl get prometheus -n monitoring -o yaml | grep -A10 "serviceMonitorSelector"
```

</details>



<details>
<summary><h3>한계 및 개선 방향</h3></summary>
<br>

**현재 한계**

- Alertmanager 비활성화 → 장애 발생 시 알림 없음, 대시보드 직접 확인 필요
- Prometheus 보존 기간 7일 → 장기 트렌드 분석 불가
- Grafana anonymous Viewer 허용 → 외부 노출 시 인증 강화 필요
- Loki 단일 Pod → 로그 저장소 이중화 미적용

**개선 방향**

- Alertmanager + Slack 웹훅 연동으로 이상 감지 시 즉시 알림
- Prometheus remote_write로 장기 메트릭 외부 저장소 연동 (Thanos, VictoriaMetrics)
- Grafana OAuth 인증 적용

</details>


<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [Frontend 구현](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Frontend-Interface-Implementation) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [Logging 시스템 구축](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Centralized-Logging-Infrastructure) |
