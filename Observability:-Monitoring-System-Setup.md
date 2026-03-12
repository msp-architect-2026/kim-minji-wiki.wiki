
> 웨이퍼 결함 탐지 시스템의 운영 가시성을 확보하기 위해  
> 메트릭 수집 스택과 로그 수집 스택을 분리 구성했다.

Grafana 하나에서

```
인프라 메트릭
애플리케이션 메트릭
로그
```

을 모두 조회할 수 있다.

<br>

<details>
<summary><h3>1. Monitoring 스택 구성</h3></summary>

메트릭 스택

```
kube-prometheus-stack
```

구성

```
Prometheus
Grafana
node-exporter
kube-state-metrics
```

로그 스택

```
Loki Stack
```

구성

```
Loki
Promtail
```

애플리케이션 메트릭

```
backend → /actuator/prometheus
ai-serving → /metrics
```

</details>

<br>

<details>
<summary><h3>2. Prometheus Stack</h3></summary>

Helm Chart

```
kim-minji-infra/monitoring
```

ArgoCD

```
prune: true
selfHeal: true
```

### 배포 확인

```bash
kubectl get pods -n monitoring
```

### 주요 설정

```yaml
grafana:
  grafana.ini:
    auth.anonymous:
      enabled: true
      org_role: Viewer
    security:
      allow_embedding: true
```

### 핵심 설정

```yaml
serviceMonitorSelectorNilUsesHelmValues: false
```

이 설정이 없으면

```
같은 Helm release의 ServiceMonitor만 수집
```

하게 된다.

false로 설정하면

```
다른 namespace ServiceMonitor도 수집
```

가능하다.

</details>

<br>

<details>
<summary><h3>3. Loki Stack</h3></summary>

Helm Chart

```
kim-minji-infra/loki
```

구성

```
Loki
Promtail
```

Promtail

```
DaemonSet
```

각 노드에서 로그를 수집한다.

### 배포 확인

```bash
kubectl get daemonset -n monitoring
```

정상 상태

```
DESIRED 3
READY 3
```

</details>

<br>

<details>
<summary><h3>4. Backend 메트릭</h3></summary>

의존성

```groovy
spring-boot-starter-actuator
micrometer-registry-prometheus
```

설정

```properties
management.endpoints.web.exposure.include=health,info,prometheus
```

엔드포인트

```
/actuator/prometheus
```

</details>

<br>

<details>
<summary><h3>5. AI Serving 메트릭</h3></summary>

FastAPI

```python
from prometheus_fastapi_instrumentator import Instrumentator
```

설정

```python
Instrumentator().instrument(app).expose(app)
```

엔드포인트

```
/metrics
```

</details>

<br>

<details>
<summary><h3>6. ServiceMonitor</h3></summary>

Prometheus Operator가

```
ServiceMonitor CRD
```

를 감지하여 스크레이프 대상을 자동 등록한다.

### 핵심 조건

ServiceMonitor에는 반드시

```
release: monitoring
```

라벨이 있어야 한다.

### Backend ServiceMonitor

```yaml
kind: ServiceMonitor
metadata:
  name: backend-servicemonitor
  namespace: monitoring
  labels:
    release: monitoring
```

### AI ServiceMonitor

```yaml
kind: ServiceMonitor
metadata:
  name: ai-serving-servicemonitor
  namespace: monitoring
  labels:
    release: monitoring
```

### 확인

```bash
kubectl port-forward svc/prometheus 9090
```

브라우저

```
/targets
```

</details>

<br>

<details>
<summary><h3>7. Grafana 대시보드</h3></summary>

| 대시보드 | 용도 |
|---|---|
| Kubernetes Cluster | 클러스터 리소스 |
| backend-ai | 애플리케이션 메트릭 |
| loki-logs | 로그 조회 |

대시보드는

```
ConfigMap
```

으로 GitOps 관리된다.

Grafana sidecar가 ConfigMap을 감지해 자동 로드한다.

설정

```yaml
grafana:
 sidecar:
  dashboards:
   enabled: true
```

</details>

<br>

<details>
<summary><h3>8. 주요 PromQL</h3></summary>

### Backend

요청 처리율

```promql
rate(http_server_requests_seconds_count[1m])
```

평균 응답시간

```promql
rate(sum[1m]) / rate(count[1m])
```

에러율

```promql
status=~"5.."
```

### AI Serving

요청 처리율

```promql
rate(http_requests_total[1m])
```

평균 응답시간

```promql
rate(duration_sum) / rate(duration_count)
```

</details>

<br>

<details>
<summary><h3>9. Loki 로그 조회</h3></summary>

DataSource

```
loki.monitoring.svc.cluster.local
```

AI 로그

```logql
{namespace="ai-serving"}
```

Backend 로그

```logql
{namespace="application"}
```

</details>

<br>

<details>
<summary><h3>10. 프론트엔드 Monitoring 페이지</h3></summary>

Grafana 대시보드를

```
iframe
```

으로 임베드한다.

```jsx
<iframe src="grafana dashboard"/>
```

접속 흐름

```
Browser
→ Ingress
→ Grafana
```

</details>

<br>

<details>
<summary><h3>11. 트러블슈팅</h3></summary>

### ServiceMonitor 감지 안됨

원인

```
release: monitoring 라벨 없음
```

해결

```yaml
metadata:
 labels:
  release: monitoring
```

확인

```bash
kubectl get prometheus -n monitoring
```

</details>

<br>

<details>
<summary><h3>12. 상태 확인 명령어</h3></summary>

Monitoring Pod

```bash
kubectl get pods -n monitoring
```

ServiceMonitor

```bash
kubectl get servicemonitor
```

Promtail

```bash
kubectl get daemonset loki-promtail
```

Prometheus Targets

```
/targets
```

</details>

<br>

<details>
<summary><h3>13. 한계 및 개선</h3></summary>

현재 한계

| 항목 | 문제 |
|---|---|
| Alertmanager | 알림 없음 |
| Prometheus | 7일 보존 |
| Grafana | anonymous 접근 |
| Loki | 단일 Pod |

개선

```
Alertmanager + Slack
Prometheus long-term storage
Grafana OAuth 인증
Loki HA
```

</details>