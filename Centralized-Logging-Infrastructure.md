## ▍Centralized Logging Infrastructure

클러스터 전체 로그를 중앙 수집하기 위해  
Loki + Promtail 기반 중앙 로그 수집 스택을 구축했다.

목표

```
모든 서비스 로그 중앙 수집
메트릭 + 로그 통합 분석
Grafana 단일 인터페이스 조회
```

<br>

<details>
<summary><h3>1. 구축 목적</h3></summary>

기존 방식

```
kubectl logs
```

문제점

```
Pod 재시작 시 로그 소실
HPA 환경에서 여러 Pod 로그 분산
서비스 간 연쇄 장애 분석 어려움
부하 테스트 로그 분석 어려움
```

해결

```
Loki
Promtail
Grafana
```

중앙 로그 수집 구조를 구축했다.

</details>

<br>

<details>
<summary><h3>2. 기술 선택</h3></summary>

ELK 대신 Loki를 선택한 이유

| 항목 | ELK | Loki |
|---|---|---|
| 메모리 | 2~4Gi | 256Mi |
| 인덱싱 | 전체 로그 인덱싱 | 라벨 인덱싱 |
| Grafana 연동 | 플러그인 필요 | Native 지원 |
| 운영 복잡도 | 높음 | 낮음 |

k3s 클러스터 리소스가 제한된 환경에서  
Loki의 경량성이 결정적이었다.

</details>

<br>

<details>
<summary><h3>3. 아키텍처</h3></summary>

```
Node Logs
↓
Promtail DaemonSet
↓
Loki
↓
Grafana
↓
Frontend Monitoring
```

설계 포인트

```
Promtail → DaemonSet
Loki → StatefulSet
Grafana → 기존 monitoring 스택 재사용
```

</details>

<br>

<details>
<summary><h3>4. 레포지토리 구조</h3></summary>

```
kim-minji-infra
└ loki
   ├ Chart.yaml
   └ values.yaml
```

Helm dependency

```yaml
dependencies:
  - name: loki-stack
```

핵심 설정

```yaml
grafana:
  enabled: false
```

기존 Grafana를 재사용한다.

</details>

<br>

<details>
<summary><h3>5. ArgoCD 배포</h3></summary>

Application

```yaml
kind: Application
metadata:
  name: loki
```

배포 네임스페이스

```
monitoring
```

동기화 정책

```
prune: true
selfHeal: true
```

배포 확인

```bash
kubectl get application loki
kubectl get pods -n monitoring
```

</details>

<br>

<details>
<summary><h3>6. Promtail 로그 수집</h3></summary>

Promtail은

```
DaemonSet
```

으로 배포된다.

로그 경로

```
/var/log/pods
```

containerd 로그 파싱

```
cri pipeline
```

수집 라벨

| label | 예시 |
|---|---|
| namespace | ai-serving |
| pod | ai-serving-xxx |
| container | backend |
| node | k3s-w1 |

</details>

<br>

<details>
<summary><h3>7. Loki Push 구조</h3></summary>

Promtail → Loki

```
HTTP Push
```

endpoint

```
/loki/api/v1/push
```

예시

```yaml
clients:
  - url: http://loki:3100
```

</details>

<br>

<details>
<summary><h3>8. Grafana DataSource 연동</h3></summary>

Loki DataSource는

```
additionalDataSources
```

로 선언한다.

```yaml
additionalDataSources:
 - name: Loki
   type: loki
   url: http://loki.monitoring.svc.cluster.local:3100
```

GitOps 관리

```
Grafana 재시작 시 자동 복원
```

</details>

<br>

<details>
<summary><h3>9. Grafana 로그 대시보드</h3></summary>

패널 구성

| 패널 | LogQL |
|---|---|
| AI logs | `{namespace="ai-serving"}` |
| Backend logs | `{namespace="application"}` |

설정

```
sortOrder Descending
showTime true
wrapLogMessage true
```

기본 조회 범위

```
now-6h
```

</details>

<br>

<details>
<summary><h3>10. Frontend 통합</h3></summary>

Monitoring 페이지에서

```
Grafana iframe
```

으로 로그 대시보드를 임베드한다.

조건

```
allow_embedding true
auth.anonymous Viewer
```

</details>

<br>

<details>
<summary><h3>11. 운영 LogQL</h3></summary>

Circuit Breaker 로그

```logql
{namespace="application"} |= "Circuit Breaker"
```

AI 모델 로딩

```logql
{namespace="ai-serving"} |= "Model"
```

에러 로그

```logql
{namespace="application"} |= "ERROR"
```

</details>

<br>

<details>
<summary><h3>12. 상태 확인 명령어</h3></summary>

Loki 상태

```bash
kubectl get pods -n monitoring
```

Promtail 상태

```bash
kubectl get daemonset loki-promtail
```

로그 수신 확인

```bash
kubectl logs loki-0
```

</details>

<br>

<details>
<summary><h3>13. 리소스 사용량</h3></summary>

| 컴포넌트 | CPU | Memory |
|---|---|---|
| Loki | 100m | 256Mi |
| Promtail | 50m | 128Mi |

스토리지

```
filesystem
boltdb-shipper
```

현재

```
PVC 없음
```

</details>

<br>

<details>
<summary><h3>14. 한계 및 개선</h3></summary>

현재 한계

```
PVC 없음
로그 재시작 시 소실
retention 미설정
datasource uid 하드코딩
```

개선 방향

```
MinIO backend storage
retention 7d
datasource uid 고정
로그 기반 alert
```

</details>