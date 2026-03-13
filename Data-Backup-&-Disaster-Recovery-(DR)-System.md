
<details>
<summary><h3>1. 개요</h3></summary>
<br>

### 구축 목적

웨이퍼 결함 탐지 시스템은 frontend, backend, ai-serving, mysql, minio 등 여러 서비스가 각기 다른 네임스페이스에 분산 배포되어 있다. 장애 발생 시 개별 pod에 `kubectl logs`로 직접 접근하는 방식은 다음과 같은 한계가 있다.

- pod가 재시작되면 이전 로그가 소실됨
- HPA 스케일아웃 시 여러 pod의 로그를 개별 조회해야 함
- Circuit Breaker OPEN 전환처럼 시계열 상관관계 분석이 불가능함
- 부하테스트 결과 분석 시 backend ↔ ai-serving 간 연쇄 에러 추적이 어려움

이를 해결하기 위해 Loki + Promtail 스택을 도입해 클러스터 전체 로그를 중앙 집중 수집하고, 기존 Grafana에 통합하여 메트릭과 로그를 단일 인터페이스에서 연계 분석할 수 있도록 구성했다.

---

### 기술 선택 근거

Elasticsearch(ELK) 스택 대비 Loki를 선택한 이유는 다음과 같다.

| 항목 | ELK | Loki |
|---|---|---|
| 메모리 사용량 | Elasticsearch 최소 2~4Gi | Loki 256Mi로 운영 가능 |
| 인덱싱 방식 | 로그 전문 인덱싱 | 라벨 인덱싱만 (로그 미인덱싱) |
| Grafana 통합 | 별도 플러그인 필요 | 네이티브 DataSource 지원 |
| 기존 스택 재활용 | Kibana 별도 운영 필요 | 기존 Grafana 그대로 사용 |

k3s-ai2가 ai-serving 전용으로 이미 RAM 8G를 사용 중이고, 전체 클러스터 리소스 여유가 제한적인 환경에서 Loki의 경량성이 결정적인 이유였다. 또한 이미 kube-prometheus-stack 기반 Grafana가 운영 중이라 Kibana를 추가로 띄울 이유가 없었다.

</details>



<details>
<summary><h3>2. 아키텍처</h3></summary>
<br>

```
k3s-cp1 / k3s-w1 / k3s-ai2
각 노드의 /var/log/pods/
        ↓
Promtail DaemonSet (각 노드 1개씩, 총 3개)
        ↓  HTTP push  /loki/api/v1/push
Loki StatefulSet (monitoring 네임스페이스)
http://loki.monitoring.svc.cluster.local:3100
        ↓  LogQL 쿼리
Grafana (monitoring 네임스페이스)
additionalDataSources: Loki
        ↓  iframe embed
Frontend Monitoring 페이지 (/monitoring)
```

**설계 포인트**

- Promtail은 DaemonSet으로 배포되어 노드 추가 시 자동으로 에이전트가 배포됨
- Loki는 StatefulSet으로 `/data/loki` 경로에 데이터 영속화 (boltdb-shipper)
- Grafana는 기존 monitoring 스택을 그대로 재활용 — 별도 Grafana 인스턴스 없음
- Loki DataSource는 `additionalDataSources`로 values.yaml에 선언하여 GitOps로 관리

</details>



<details>
<summary><h3>3. 레포지토리 구조 및 Helm Chart</h3></summary>
<br>

### 디렉토리 구조

```
kim-minji-infra/
└── loki/
    ├── Chart.yaml
    └── values.yaml
```

loki 스택은 monitoring과 별도 ArgoCD 애플리케이션으로 분리했다. monitoring chart(kube-prometheus-stack)와 라이프사이클이 다르고, loki-stack Helm chart 의존성이 별개이기 때문이다.

---

### Chart.yaml

```yaml
apiVersion: v2
name: loki
version: 0.1.0
dependencies:
  - name: loki-stack
    version: "2.10.2"
    repository: https://grafana.github.io/helm-charts
```

---

### values.yaml

```yaml
loki-stack:
  loki:
    enabled: true
    resources:
      requests:
        cpu: 100m
        memory: 256Mi
      limits:
        cpu: 300m
        memory: 512Mi

  promtail:
    enabled: true
    resources:
      requests:
        cpu: 50m
        memory: 128Mi
      limits:
        cpu: 200m
        memory: 256Mi

  grafana:
    enabled: false          # 기존 monitoring 스택 Grafana 재활용
    sidecar:
      datasources:
        enabled: false
```

`grafana.enabled: false`가 핵심이다. loki-stack chart가 자체적으로 Grafana를 올리지 않도록 비활성화하고, DataSource 연동은 monitoring chart의 `additionalDataSources`로 별도 처리했다.

</details>



<details>
<summary><h3>4. ArgoCD 배포</h3></summary>
<br>

### Application 등록

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: loki
  namespace: gitops
spec:
  project: default
  source:
    repoURL: http://gitlab.local:8929/kim-minji/kim-minji-infra.git
    targetRevision: main
    path: loki
    helm:
      valueFiles:
        - values.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: monitoring
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

monitoring 네임스페이스에 배포하여 Loki가 `loki.monitoring.svc.cluster.local`로 ClusterIP 접근 가능하게 했다. Grafana와 동일 네임스페이스이므로 별도 NetworkPolicy 예외 없이 통신 가능하다.

---

### 배포 확인

**k3s-cp1에서 실행**

```bash
# ArgoCD 동기화 상태 확인
kubectl get application loki -n gitops

# 리소스 배포 상태 확인
kubectl get all -n monitoring | grep loki
```

기대 출력:

```
pod/loki-0                    1/1     Running
pod/loki-promtail-xxxxx       1/1     Running   # k3s-cp1
pod/loki-promtail-xxxxx       1/1     Running   # k3s-w1
pod/loki-promtail-xxxxx       1/1     Running   # k3s-ai2
daemonset.apps/loki-promtail  3 desired / 3 ready
statefulset.apps/loki         1/1
```

Promtail pod가 정확히 3개(노드 수와 동일)인 것을 확인한다. DaemonSet이므로 노드당 1개가 보장된다.

</details>



<details>
<summary><h3>5. Promtail 로그 수집 구조</h3></summary>
<br>

### 수집 경로

Promtail은 각 노드의 `/var/log/pods/` 경로를 마운트해서 CRI(containerd) 형식의 컨테이너 로그를 수집한다.

```
/var/log/pods/*<pod_uid>/<container_name>/*.log
```

---

### 라벨 추출 파이프라인

Promtail이 `kubernetes_sd_configs`로 Pod를 자동 발견하고, `relabel_configs`로 다음 라벨을 추출해 Loki에 전송한다.

| 라벨 | 소스 | 예시 값 |
|---|---|---|
| `namespace` | `__meta_kubernetes_namespace` | `ai-serving`, `application` |
| `pod` | `__meta_kubernetes_pod_name` | `ai-serving-ai-serving-68ffccb5c8-rwb7c` |
| `container` | `__meta_kubernetes_pod_container_name` | `backend`, `ai-serving` |
| `app` | pod label (`app`, `app.kubernetes.io/name`) | `backend-backend` |
| `node_name` | `__meta_kubernetes_pod_node_name` | `k3s-w1` |

`cri: {}` pipeline stage로 containerd 로그 형식을 파싱한다. k3s는 기본 런타임이 containerd이므로 별도 설정 없이 동작한다.

---

### Loki push 엔드포인트

```yaml
clients:
  - url: http://loki:3100/loki/api/v1/push
```

같은 monitoring 네임스페이스 내 ClusterIP 서비스로 통신하므로 FQDN 대신 단축 서비스명 `loki`를 사용한다.

---

### Promtail 설정 확인

**k3s-cp1에서 실행**

```bash
# Promtail pod 이름 확인
kubectl get pod -n monitoring | grep promtail

# Promtail 실제 설정 확인
kubectl exec -n monitoring <promtail-pod-name> -- cat /etc/promtail/promtail.yaml

# Promtail 수집 상태 확인
kubectl logs -n monitoring <promtail-pod-name> --tail=20
```

</details>



<details>
<summary><h3>6. Grafana DataSource 연동</h3></summary>
<br>

### 연동 방식

Loki DataSource는 monitoring chart의 `additionalDataSources`에 선언했다. Grafana 재시작 시 DataSource가 자동 복원되고, Git에서 관리되므로 수동 클릭으로 설정하는 방식 대비 재현성이 보장된다.

**kim-minji-infra/monitoring/values.yaml**

```yaml
kube-prometheus-stack:
  grafana:
    additionalDataSources:
      - name: Loki
        type: loki
        url: http://loki.monitoring.svc.cluster.local:3100
        access: proxy
        isDefault: false
```

---

### DataSource 주입 확인

**k3s-cp1에서 실행**

```bash
kubectl get configmap monitoring-kube-prometheus-grafana-datasource \
  -n monitoring -o yaml | grep -A 10 loki
```

기대 출력:

```yaml
- access: proxy
  isDefault: false
  name: Loki
  type: loki
  url: http://loki.monitoring.svc.cluster.local:3100
```

ConfigMap에 Loki DataSource가 포함되어 있으면 Grafana가 기동 시 자동으로 DataSource를 등록한다.

</details>



<details>
<summary><h3>7. Grafana 로그 대시보드</h3></summary>
<br>

### 구성 방식

로그 대시보드는 `monitoring/values.yaml`의 `dashboards.default.loki-logs` 섹션에 JSON으로 선언했다. Grafana UI에서 직접 생성 후 JSON을 추출해 values.yaml에 박는 방식으로 구성했다. Grafana pod가 재시작되거나 재배포되어도 대시보드가 소실되지 않는다.

---

### 대시보드 패널 구성

| 패널 | LogQL 쿼리 | 설명 |
|---|---|---|
| AI-serving 로그 | `{namespace="ai-serving"}` | ai-serving 네임스페이스 전체 로그 |
| Backend 로그 | `{namespace="application", container="backend"}` | application 네임스페이스 중 backend 컨테이너만 필터링 |

backend 쿼리에서 `container="backend"` 필터를 추가한 이유는 application 네임스페이스에 frontend pod도 함께 존재하기 때문이다. namespace 라벨만으로 필터링하면 frontend 로그가 섞인다.

---

### 패널 공통 설정

- `sortOrder: Descending` — 최신 로그가 위로
- `showTime: true` — 타임스탬프 표시
- `enableLogDetails: true` — 로그 라인 클릭 시 상세 라벨 확인 가능
- `wrapLogMessage: true` — 긴 로그 줄바꿈 처리
- 기본 시간 범위: `now-6h ~ now`, timezone: `Asia/Seoul`

> ⚠️ **주의**: 대시보드 JSON의 Loki DataSource uid(`P8E80F9AEF21F6940`)는 Grafana가 DataSource를 자동 생성할 때 부여한 값이다. 클러스터를 재구성하거나 Grafana를 재설치하면 uid가 달라져 대시보드 패널이 DataSource를 찾지 못할 수 있다. 재구성 시 새 uid를 확인 후 values.yaml을 갱신해야 한다.

</details>



<details>
<summary><h3>8. Frontend 통합</h3></summary>
<br>

프론트엔드 `/monitoring` 페이지에 로그 대시보드를 iframe으로 임베드했다. 메트릭 대시보드와 로그 대시보드를 단일 페이지에서 확인할 수 있다.

iframe embed 동작을 위한 Grafana 필수 설정 (monitoring/values.yaml에 선언):

```yaml
grafana.ini:
  security:
    allow_embedding: true
  auth.anonymous:
    enabled: true
    org_role: Viewer
```

두 설정이 없으면 Grafana가 iframe 내부에서 로그인 페이지로 리다이렉트된다.

</details>



<details>
<summary><h3>9. 운영 쿼리 레퍼런스</h3></summary>
<br>

### 자주 사용하는 LogQL 쿼리

**Circuit Breaker 상태 전환 추적**

```logql
{namespace="application", container="backend"} |= "Circuit Breaker"
```

**AI 서빙 모델 로딩 추적**

```logql
{namespace="ai-serving"} |= "Model"
```

**에러 로그만 필터링**

```logql
{namespace="application", container="backend"} |= "ERROR"
```

**HPA 스케일아웃 구간 ai-serving 로그**

```logql
{namespace="ai-serving"} | json | line_format "{{.ts}} {{.msg}}"
```

---

### 수집 상태 점검

**k3s-cp1에서 실행**

```bash
# Loki가 로그를 정상 수신하는지 확인
kubectl logs -n monitoring loki-0 --tail=20

# Promtail이 정상적으로 push하는지 확인
kubectl logs -n monitoring <promtail-pod-name> --tail=20

# Loki API 직접 쿼리 테스트
kubectl exec -n monitoring loki-0 -- \
  wget -qO- "http://localhost:3100/loki/api/v1/labels" | python3 -m json.tool
```

</details>



<details>
<summary><h3>10. 리소스 현황 및 한계</h3></summary>
<br>

### 리소스 현황

| 컴포넌트 | requests | limits | 비고 |
|---|---|---|---|
| Loki | cpu 100m / memory 256Mi | cpu 300m / memory 512Mi | StatefulSet, 1 replica |
| Promtail | cpu 50m / memory 128Mi | cpu 200m / memory 256Mi | DaemonSet, 노드당 1개 |

---

### 현재 한계

**로그 휘발성**: Loki가 PVC 없이 pod 로컬 스토리지(boltdb-shipper filesystem 방식)를 사용하므로 Loki pod 재시작 시 과거 로그가 소실된다. 학습 환경 기준으로 허용된 한계다.

**retention 미설정**: 로그 보존 기간이 별도로 설정되어 있지 않아 스토리지가 지속 증가할 수 있다.

**DataSource uid 하드코딩**: 대시보드 JSON의 Loki uid가 특정 클러스터에서 생성된 값으로 고정되어 있어 클러스터 재구성 시 대시보드 재작업이 필요하다.

---

### 프로덕션 전환 시 개선 항목

- Loki 스토리지를 MinIO 백엔드로 전환 (`s3` 스토리지 타입, 기존 MinIO 재활용 가능)
- retention 설정 추가 (`retention_period: 168h` — 7일)
- Loki DataSource uid를 고정값으로 명시하여 대시보드 이식성 확보
- 로그 레벨 기반 알럿 추가 (ERROR 로그 급증 시 Grafana Alert 발송)

</details>



<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [Monitoring 구축](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Observability:-Monitoring-System-Setup) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [Backup 시스템 구축](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Data-Backup-&-Disaster-Recovery-(DR)-System) |
