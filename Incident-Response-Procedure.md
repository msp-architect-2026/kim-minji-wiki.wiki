

<details>
<summary><h3>1. 개요 및 시스템 구성</h3></summary>
<br>

### 인프라 전체 구성

MacBook Pro M5 위에 UTM 하이퍼바이저로 3개 Ubuntu 22.04 VM을 운영하는 온프레미스 k3s 클러스터다.

| 노드 | IP | 역할 | 주요 워크로드 |
|---|---|---|---|
| k3s-cp1 | 192.168.0.57 | Control Plane | API Server, ArgoCD, Nginx Ingress |
| k3s-w1 | 192.168.0.157 | Worker (App + Storage) | frontend, backend, MySQL, MinIO, GitLab CE(Docker) |
| k3s-ai2 | 192.168.0.240 | Worker (AI 전용) | ai-serving, HPA |

---

### 네임스페이스 구성

| 네임스페이스 | 워크로드 |
|---|---|
| `application` | frontend, backend |
| `ai-serving` | ai-serving (HPA 포함) |
| `storage` | MySQL, MinIO |
| `infra` | Nginx Ingress |
| `gitops` | ArgoCD |
| `monitoring` | Prometheus, Grafana, Loki, Promtail |
| `kube-system` | CoreDNS, Sealed Secrets controller, Calico |

---

### 트래픽 흐름 요약

```
브라우저 → app.wafer.local:32088
  → 맥북 /etc/hosts → 192.168.0.57
    → Nginx Ingress (NodePort 32088)
      → frontend:80 / backend:8080 / ai-serving:8000 / grafana:80

backend → ai-serving  (ClusterIP: ai-serving-ai-serving.ai-serving.svc.cluster.local:8000)
backend → MySQL       (ClusterIP: mysql-mysql.storage.svc.cluster.local:3306)
backend → MinIO       (ClusterIP: minio-minio.storage.svc.cluster.local:9000)
ai-serving → MinIO    (ClusterIP: minio-minio.storage.svc.cluster.local:9000)
```

---

### AI 추론 요청 처리 흐름

```
POST /ai/predict (multipart/form-data)
  1. 파일 유효성 검사 (ImageFileValidator)
  2. MinIO 업로드 → objectKey 반환 (MinioUploader)
  3. Circuit Breaker 래핑 → ai-serving POST /predict 호출
     { bucket_name, object_key } → { prediction, confidence }
  4. MySQL 저장 → id 반환 (WaferImageService)
  5. { id, prediction, confidence } 응답
```

</details>



<details>
<summary><h3>2. 장애 등급 분류</h3></summary>
<br>

### 등급 정의

| 등급 | 기준 | 대응 시간 | 예시 |
|---|---|---|---|
| P1 (Critical) | 전체 서비스 불가 | 즉시 | Ingress 다운, k3s-cp1 장애, DB 접근 불가 |
| P2 (High) | 핵심 기능 부분 장애 | 10분 내 | ai-serving 전체 다운, MinIO 접근 실패 |
| P3 (Medium) | 성능 저하 / 부분 기능 이상 | 30분 내 | HPA 스케일아웃 지연, Cold Start 과다 |
| P4 (Low) | 모니터링·로깅 이상 | 1시간 내 | Grafana 접근 불가, Promtail 수집 중단 |

---

### SLA 임계값 (부하테스트 기준)

| 항목 | 정상 | 경고 | 장애 |
|---|---|---|---|
| p95 응답시간 | < 500ms | 500ms~1s | > 1s |
| 평균 응답시간 | < 200ms | 200ms~500ms | > 500ms |
| 에러율 | < 1% | 1~3% | > 3% |
| ai-serving 메모리 | < 1.5GiB | 1.5~2.5GiB | > 2.5GiB (OOM 위험) |
| ai-serving CPU | < 70% (HPA 기준) | 70~100% | 스케일아웃 불가 시 |

> **부하테스트 검증 결과**: 10VU 이하 정상 부하에서 평균 84ms, p95 168ms, 에러율 0%로 SLA 전체 달성. 30VU 고부하 시 SLA 미달 (비동기 처리 미구현 한계).

</details>



<details>
<summary><h3>3. 장애 감지 방법</h3></summary>
<br>

### Grafana 대시보드 확인

접근: `http://grafana.wafer.local:32088`

| 대시보드 | 확인 항목 |
|---|---|
| Kubernetes / Compute Resources / Cluster | 노드별 CPU·메모리 사용률, Pod 상태 |
| Backend 앱 메트릭 | 요청 처리율, 평균 응답시간, 에러율 (5xx) |
| AI 추론 메트릭 | 요청 처리율, 평균 응답시간 |
| Loki 로그 대시보드 | ai-serving, backend 실시간 로그 |

---

### 핵심 PromQL 알람 쿼리

```promql
# Backend 에러율 (5xx)
sum(rate(http_server_requests_seconds_count{status=~"5.."}[1m])) or vector(0)

# AI 평균 응답시간
rate(http_request_duration_seconds_sum[1m]) / rate(http_request_duration_seconds_count[1m])

# ai-serving Pod 재시작 횟수
kube_pod_container_status_restarts_total{namespace="ai-serving"}
```

---

### LogQL 장애 추적 쿼리

```logql
# Circuit Breaker 상태 전환 추적
{namespace="application", container="backend"} |= "Circuit Breaker"

# ai-serving 모델 로딩 상태
{namespace="ai-serving"} |= "Model"

# Backend 에러 로그
{namespace="application", container="backend"} |= "ERROR"

# HPA 스케일아웃 구간 로그
{namespace="ai-serving"} | json | line_format "{{.ts}} {{.msg}}"
```

---

### 클러스터 상태 1차 점검 명령어

**k3s-cp1에서 실행**

```bash
# 전체 노드 상태
kubectl get nodes -o wide

# 전체 Pod 이상 여부 (Running 아닌 것 필터)
kubectl get pods -A | grep -v Running | grep -v Completed

# 네임스페이스별 상세 확인
kubectl get pods -n application
kubectl get pods -n ai-serving
kubectl get pods -n storage
kubectl get pods -n monitoring

# HPA 현황
kubectl get hpa -n ai-serving

# 이벤트 확인 (최근 장애 원인 추적)
kubectl get events -A --sort-by='.lastTimestamp' | tail -20
```

</details>



<details>
<summary><h3>4. 장애 유형별 대응 절차</h3></summary>
<br>

### 4-1. ai-serving Pod 장애 (P1/P2)

**증상**: POST /ai/predict 전체 실패, Grafana AI 요청 처리율 0, `AiServerException` 로그

**원인 및 확인**

```bash
# k3s-cp1에서 실행
kubectl get pods -n ai-serving
kubectl describe pod <pod-name> -n ai-serving
kubectl logs <pod-name> -n ai-serving --tail=50
```

**체크포인트**

| 확인 항목 | 명령어 | 정상 상태 |
|---|---|---|
| Pod 상태 | `kubectl get pods -n ai-serving` | Running |
| Readiness | `kubectl describe pod ... \| grep -A5 Readiness` | model_ready=True 후 200 |
| 모델 로딩 | `kubectl logs ... \| grep Model` | "Model loaded successfully" |
| MinIO 연결 | `kubectl exec <pod> -n ai-serving -- curl minio-minio.storage.svc.cluster.local:9000/minio/health/live` | 200 OK |
| Circuit Breaker | Backend 로그에서 CB 상태 확인 | CLOSED |

**대응 절차**

```bash
# 1. Pod 재시작 (모델 로딩 재시도 포함)
kubectl rollout restart deployment/ai-serving-ai-serving -n ai-serving

# 2. Pod Ready 전환 대기 (모델 533MB 다운로드 포함, 약 80초)
kubectl rollout status deployment/ai-serving-ai-serving -n ai-serving

# 3. 복구 확인
kubectl exec -n ai-serving <pod-name> -- curl -s localhost:8000/health
# 기대 결과: {"status":"UP"}
```

> **주의**: ai-serving은 startup 시 MinIO에서 533MB 모델을 다운로드한다. Readiness Probe가 `initialDelaySeconds: 60s, failureThreshold: 12`로 설정되어 있어 최대 2분 대기가 정상이다. 이 시간 이내에는 재시작을 반복하지 않는다.

**Circuit Breaker 상태 확인**

```bash
# Backend 로그에서 CB 상태 확인
kubectl logs -n application <backend-pod> | grep "Circuit Breaker" | tail -10
```

CB가 OPEN 상태이면 ai-serving이 복구되어도 30초 대기 후 HALF_OPEN → CLOSED 자동 전환된다. 강제 복구가 필요하면 backend Pod를 재시작한다.

```bash
kubectl rollout restart deployment/backend-backend -n application
```

---

### 4-2. MinIO 접근 장애 (P2)

**증상**: 이미지 업로드 실패 (`SdkClientException`), ai-serving 모델 다운로드 실패

**확인**

```bash
# k3s-cp1에서 실행
kubectl get pods -n storage
kubectl logs -n storage <minio-pod> --tail=30

# MinIO 헬스체크
kubectl exec -n storage <minio-pod> -- curl -s localhost:9000/minio/health/live
kubectl exec -n storage <minio-pod> -- curl -s localhost:9001/minio/health/ready
```

**대응 절차**

```bash
# Pod 재시작
kubectl rollout restart statefulset/minio-minio -n storage

# 복구 확인 (PVC 마운트 확인 포함)
kubectl describe pod -n storage <minio-pod> | grep -A5 Volumes
kubectl get pvc -n storage
```

> **스토리지 현황**: MinIO는 `local-path-provisioner` 기반 PVC 10Gi를 사용한다. PVC 상태가 `Bound`가 아니면 k3s-w1 노드의 로컬 스토리지 문제다. `kubectl describe pvc -n storage`로 이벤트를 확인한다.

**버킷 상태 확인**

```bash
# MinIO 콘솔 접근 (k3s-w1 NodePort 또는 포트포워딩)
kubectl port-forward svc/minio-minio -n storage 9001:9001

# 또는 mc CLI로 버킷 확인
kubectl exec -n storage <minio-pod> -- mc ls local/
```

---

### 4-3. MySQL 접근 장애 (P1)

**증상**: backend 기동 실패, 추론 결과 저장 불가, `DataAccessException` 로그

**확인**

```bash
# k3s-cp1에서 실행
kubectl get pods -n storage
kubectl logs -n storage <mysql-pod> --tail=30
kubectl describe pod -n storage <mysql-pod>

# MySQL 접속 테스트
kubectl exec -n storage <mysql-pod> -- mysql -u root -p<root-password> -e "SHOW DATABASES;"
```

**대응 절차**

```bash
# Pod 재시작
kubectl rollout restart statefulset/mysql-mysql -n storage

# 복구 확인 (Readiness: initialDelay 10s)
kubectl rollout status statefulset/mysql-mysql -n storage

# waferdb 상태 확인
kubectl exec -n storage <mysql-pod> -- \
  mysql -u appuser -p<password> waferdb -e "SELECT COUNT(*) FROM wafer_image;"
```

> **데이터 손실 시**: MySQL 백업은 매일 새벽 2시에 MinIO `wafer-backup` 버킷에 저장된다. MinIO가 정상이라면 `backup_YYYYMMDD_HHMMSS.sql`로 복구 가능하다.

**백업에서 복구**

```bash
# 백업 파일 목록 확인
kubectl exec -n storage <minio-pod> -- mc ls local/wafer-backup/

# 최신 백업 복구
kubectl exec -n storage <mysql-pod> -- \
  mysql -u root -p<root-password> waferdb < /path/to/backup.sql
```

---

### 4-4. Nginx Ingress 장애 (P1)

**증상**: 모든 외부 접근 불가 (`app.wafer.local`, `api.wafer.local` 등)

**확인**

```bash
# k3s-cp1에서 실행
kubectl get pods -n infra
kubectl logs -n infra <ingress-pod> --tail=30
kubectl get ingress -A
```

**대응 절차**

```bash
# Ingress Controller 재시작
kubectl rollout restart deployment -n infra

# NodePort 확인 (32088이 열려 있는지)
kubectl get svc -n infra

# k3s-cp1에서 직접 테스트
curl -H "Host: api.wafer.local" http://192.168.0.57:32088/actuator/health
```

---

### 4-5. ArgoCD 동기화 실패 (P2/P3)

**증상**: 코드 배포 후 Pod가 갱신되지 않음, ArgoCD 애플리케이션 `OutOfSync` 또는 `Degraded`

**확인**

```bash
# ArgoCD 앱 상태 전체 확인
kubectl get application -n gitops

# 특정 앱 상세
kubectl describe application backend -n gitops
```

**대응 절차**

```bash
# 수동 동기화 강제 실행
kubectl patch application backend -n gitops \
  --type merge -p '{"operation":{"sync":{"syncStrategy":{"hook":{}}}}}'

# 또는 ArgoCD CLI
argocd app sync backend --force

# ArgoCD 자체 재시작 (최후 수단)
kubectl rollout restart deployment -n gitops
```

> **참고**: ArgoCD는 기본 3분마다 Git polling한다. 긴급 배포가 필요하면 수동 sync를 사용한다.

---

### 4-6. CoreDNS 장애 (P1)

**증상**: 클러스터 내부 서비스 간 통신 전체 실패, `nslookup` timeout

**이 장애의 핵심 원인**: CoreDNS가 k3s-ai2에 스케줄링된 경우 (과거 트러블슈팅 #185에서 발생)

**확인**

```bash
# CoreDNS Pod 위치 확인 (반드시 k3s-cp1에 있어야 함)
kubectl get pod -n kube-system -l k8s-app=kube-dns -o wide

# DNS 테스트
kubectl run dns-test --image=busybox --restart=Never --rm -it -- \
  nslookup mysql-mysql.storage.svc.cluster.local

# gitlab.local 해석 확인
kubectl run dns-test --image=busybox --restart=Never --rm -it -- \
  nslookup gitlab.local
```

**대응 절차**

```bash
# CoreDNS 재시작 (k3s-cp1 nodeSelector 유지 확인)
kubectl rollout restart deployment/coredns -n kube-system

# k3s-cp1 고정 확인
kubectl get deployment coredns -n kube-system \
  -o jsonpath='{.spec.template.spec.nodeSelector}'
# 기대: {"kubernetes.io/hostname":"k3s-cp1"}

# 고정이 풀렸으면 재적용
kubectl patch deployment coredns -n kube-system --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/nodeSelector","value":{"kubernetes.io/hostname":"k3s-cp1"}}]'
```

---

### 4-7. GitLab / GitLab Registry 장애 (P2/P3)

**증상**: `git push` 실패, CI/CD 파이프라인 미동작, 이미지 pull 실패 (`ImagePullBackOff`)

**GitLab은 k3s-w1의 Docker 컨테이너로 운영됨** (k3s 클러스터 외부)

```bash
# k3s-w1에서 실행
docker ps | grep gitlab
docker logs gitlab --tail=30

# 재시작
docker restart gitlab

# iptables DNAT 규칙 확인 (Registry 포트 5050)
sudo iptables -t nat -L PREROUTING -n | grep 5050
```

**ImagePullBackOff 발생 시**

```bash
# k3s-cp1에서 실행
kubectl describe pod <pod-name> -n application | grep -A10 Events

# imagePullSecrets 확인
kubectl get secret gitlab-registry-secret -n application

# CoreDNS가 gitlab.local을 192.168.0.157로 해석하는지 확인
kubectl run dns-test --image=busybox --restart=Never --rm -it -- \
  nslookup gitlab.local
# 기대: Address: 192.168.0.157
```

---

### 4-8. Calico CNI 장애 (P1/P2)

**증상**: 특정 노드의 Pod끼리 또는 다른 노드로 통신 불가, DNS timeout, 새 Pod가 `ContainerCreating`에서 멈춤 (CNI 오류). 알림 `CalicoNodeNotReady`·`CalicoIptablesRestoreErrors`·`CalicoFelixNotInSync`, Grafana **Calico CNI** 대시보드

```bash
# operator 상태 (Degraded면 메시지에 원인)
kubectl get tigerastatus
kubectl describe tigerastatus calico

# calico-node·typha·kube-controllers (operator 전환 후 calico-system)
kubectl -n calico-system get pods -o wide
kubectl -n calico-system logs ds/calico-node -c calico-node --tail=100 | grep -iE 'error|fail'

# 해당 노드에서 iptables 모드 (legacy여야 함, #191)
iptables --version
kubectl get felixconfiguration default -o jsonpath='{.spec.iptablesBackend}'   # Legacy

# 노드 간 Pod 통신 (VXLAN)
kubectl run net-test --rm -it --image=busybox --restart=Never --overrides='{"spec":{"nodeName":"k3s-w1"}}' -- ping -c3 <다른 노드 Pod IP>
```

| 알림 | 우선 확인 |
|---|---|
| `CalicoNodeNotReady` | 그 노드 calico-node 로그, `kubectl describe pod`(리소스·이미지), Typha 연결 |
| `CalicoIptablesRestoreErrors` | 노드 iptables 모드 (nf_tables면 아래 절차로 legacy 고정 후 calico-node 재시작) |
| `CalicoFelixNotInSync` | Typha Pod Running 여부, API 서버(cp1) 상태 |
| `CalicoIPPoolUsageHigh` | `kubectl get ipamblocks.crd.projectcalico.org`, 종료된 Pod의 IP 누수 |

```bash
# calico-node 재시작 (노드별 잠깐 네트워크 끊김)
kubectl -n calico-system rollout restart ds/calico-node
```

- Calico 리소스는 operator가 관리한다. calico-system의 DaemonSet·Deployment를 직접 고치면 되돌려지므로 `kim-minji-infra/calico/values.yaml`을 고쳐 커밋한다
- `helm uninstall calico`, ArgoCD `calico` Application 삭제 금지 (차트의 pre-delete hook이 Calico 전체를 지운다)
- 업그레이드·전환 중 장애는 RUNBOOK 4.16 롤백

</details>



<details>
<summary><h3>5. HPA 스케일아웃 장애 대응</h3></summary>
<br>

### HPA 설정

| 항목 | 값 |
|---|---|
| 트리거 | CPU 사용률 70% 초과 |
| 최소 Pod | 1개 |
| 최대 Pod | 4개 |
| CPU requests | 500m |
| Memory requests | 1Gi |

---

### Cold Start 메커니즘 (장애 대응의 핵심)

ai-serving은 Pod 기동 시 MinIO에서 533MB 모델을 다운로드한다. **스케일아웃 후 즉시 성능이 회복되지 않는 건 버그가 아니라 설계상 Cold Start다.**

```
HPA 스케일아웃 트리거
  → 새 Pod 기동
  → MinIO에서 wafer_defect_model.h5 (533MB) 다운로드 (~10초)
  → 모델 메모리 로드
  → /health 200 반환 (model_ready=True)
  → Readiness Probe 통과 (60s initialDelay + 최대 12회 체크)
  → Pod Ready → 트래픽 수신
```

**부하테스트 실측**: 스케일아웃 트리거부터 완전 안정화까지 약 5분 소요

---

### HPA 상태 확인

```bash
# k3s-cp1에서 실행
kubectl get hpa -n ai-serving
kubectl describe hpa -n ai-serving

# Pod 수 변화 모니터링
watch kubectl get pods -n ai-serving

# 스케일아웃 이벤트 확인
kubectl describe hpa ai-serving-ai-serving -n ai-serving | grep -A20 Events
```

---

### HPA가 동작하지 않는 경우

```bash
# metrics-server 확인
kubectl get pods -n kube-system | grep metrics-server
kubectl top nodes
kubectl top pods -n ai-serving

# HPA 이벤트에서 "unable to fetch metrics" 등 오류 확인
kubectl describe hpa -n ai-serving
```

---

### 스케일아웃 타임라인 (CB+Readiness 구현 후 실측)

| 시각 | 이벤트 | Pod 수 |
|---|---|---|
| T+0:00 | 고부하 시작 | 1개 |
| T+1:30 | CPU 70% 초과, HPA 트리거 | 1→4개 |
| T+2:30 | ai-serving CPU 피크, 에러 피크 (일시적) | 4개 |
| T+4:00 | 새 Pod 동시 모델 다운로드 (533MB × 3개) 진행 | 4개 |
| T+4:00 | 4개 Pod Ready, 응답시간 안정화 | 4개 |
| T+5:00 | 부하 해소, 스케일다운 | 4→1개 |

> **에러 피크는 일시적이다.** CB+Readiness 구현 후 에러율은 스케일아웃 직후 단일 피크 후 즉시 수렴하는 패턴으로 개선됐다.

</details>



<details>
<summary><h3>6. Circuit Breaker 장애 대응</h3></summary>
<br>

### Circuit Breaker 설정 (Resilience4j)

| 설정 | 값 | 의미 |
|---|---|---|
| sliding-window-size | 10 | 최근 10건 기준 판단 |
| failure-rate-threshold | 50% | 실패율 50% 초과 시 OPEN |
| wait-duration-in-open-state | 30s | OPEN 유지 시간 |
| permitted-number-of-calls-in-half-open-state | 3 | HALF_OPEN 테스트 건수 |
| timeout-duration | 10s | AI 서버 응답 타임아웃 |

---

### 상태별 동작

```
CLOSED  → 정상. AI 서빙 요청 통과.
OPEN    → 장애. 즉시 실패 반환 (fallback). ai-serving 요청 차단.
HALF_OPEN → 복구 테스트 중. 3건 테스트 후 성공 시 CLOSED, 실패 시 OPEN.
```

---

### CB 상태 확인 (로그 기반)

```bash
# k3s-cp1에서 실행
kubectl logs -n application <backend-pod> | grep "Circuit Breaker" | tail -20
```

**OPEN 상태 지속 시 패턴**

```
Circuit Breaker 상태 변화: CLOSED → OPEN  (실패율 50% 초과)
Circuit Breaker OPEN 상태 - AI 서버 요청 차단됨
...
Circuit Breaker 상태 변화: OPEN → HALF_OPEN  (30초 경과 자동 전환)
```

**Cold Start 중 HALF_OPEN 재진입 반복 패턴** (ai-serving 복구 지연 시 발생)

```
OPEN → HALF_OPEN
HALF_OPEN에서 ai-serving으로 요청 전송
HALF_OPEN → OPEN  (Cold Start로 10s 타임아웃 초과)
OPEN → HALF_OPEN  (30초 후 재전환)
```

> 이 패턴은 ai-serving이 모델 로딩 중일 때 발생하는 정상적인 과도 상태다. Readiness Probe 강화(initialDelay 60s, failureThreshold 12) 이후 모델 로딩 완료 전에는 트래픽이 유입되지 않으므로, 스케일아웃 완료 후 자동으로 CLOSED 전환된다.

---

### CB 장애 시 즉시 대응

```bash
# ai-serving 복구 확인 후 backend 재시작으로 CB 상태 초기화
kubectl rollout restart deployment/backend-backend -n application
kubectl rollout status deployment/backend-backend -n application
```

</details>



<details>
<summary><h3>7. 데이터 복구 절차</h3></summary>
<br>

### 백업 구성

| 백업 대상 | 스케줄 | 저장 위치 | 방식 |
|---|---|---|---|
| MySQL waferdb | 매일 02:00 | MinIO `wafer-backup/` | mysqldump 전체 덤프 |
| MinIO wafer-images | 매일 03:00 | MinIO `wafer-backup/wafer-images/` | mc mirror 증분 |
| MinIO wafer-model | 매일 03:00 | MinIO `wafer-backup/wafer-model/` | mc mirror 증분 |

---

### 백업 CronJob 상태 확인

```bash
# k3s-cp1에서 실행
kubectl get cronjob -n storage
kubectl get job -n storage | tail -10

# 최근 백업 Job 로그 확인
kubectl logs -n storage job/<backup-job-name>
```

---

### 수동 백업 즉시 실행

```bash
# MySQL 백업 즉시 실행
kubectl create job --from=cronjob/mysql-backup mysql-backup-manual -n storage

# MinIO 백업 즉시 실행
kubectl create job --from=cronjob/minio-backup minio-backup-manual -n storage

# 결과 확인
kubectl logs -n storage job/mysql-backup-manual
```

---

### MySQL 복구 절차

```bash
# 1. 백업 파일 목록 확인 (k3s-cp1에서)
kubectl exec -n storage <minio-pod> -- \
  mc ls local/wafer-backup/ --recursive | grep ".sql"

# 2. 백업 파일을 MySQL Pod로 복사
kubectl exec -n storage <minio-pod> -- \
  mc cp local/wafer-backup/backup_YYYYMMDD_HHMMSS.sql /tmp/restore.sql

# 3. 복구 실행 (waferdb 전체 복원)
kubectl exec -n storage <mysql-pod> -- \
  mysql -u root -p<root-password> waferdb < /tmp/restore.sql

# 4. 복구 확인
kubectl exec -n storage <mysql-pod> -- \
  mysql -u appuser -p<password> waferdb -e "SELECT COUNT(*) FROM wafer_image;"
```

---

### AI 모델 복구 (wafer-model 버킷 손상 시)

```bash
# MinIO 버킷에서 모델 복구
kubectl exec -n storage <minio-pod> -- \
  mc cp local/wafer-backup/wafer-model/wafer_defect_model.h5 \
     local/wafer-model/wafer_defect_model.h5

# ai-serving 재시작으로 모델 재로딩
kubectl rollout restart deployment/ai-serving-ai-serving -n ai-serving
```

</details>



<details>
<summary><h3>8. 노드 장애 대응</h3></summary>
<br>

### 노드별 장애 영향 범위

| 노드 | 장애 시 영향 | 심각도 |
|---|---|---|
| k3s-cp1 | API Server 불가, ArgoCD 불가, Ingress 불가 → 전체 서비스 중단 | P1 |
| k3s-w1 | frontend, backend, MySQL, MinIO 불가 → 전체 서비스 중단 | P1 |
| k3s-ai2 | AI 추론 불가 → POST /ai/predict 실패, 나머지는 정상 | P2 |

> **반도체 관점 참고**: 반도체 공정에서 단일 장비 장애가 라인 전체를 멈추는 것처럼, k3s-w1 단일 장애가 전체 스택을 멈춘다. 현재 구조는 학습 환경 기준이며, 프로덕션 전환 시 MySQL Primary-Replica 이중화와 MinIO 분산 모드 전환이 필수다.

---

### 노드 장애 확인

```bash
# k3s-cp1에서 실행 (k3s-cp1 자체 장애 시 다른 노드에서)
kubectl get nodes

# NotReady 노드 상세 확인
kubectl describe node k3s-w1

# 노드 VM 직접 접근 (맥북 호스트에서)
ssh ubuntu@192.168.0.157
```

---

### 노드 재기동 절차

**k3s-w1 재기동 시**

```bash
# VM 재기동 후 k3s agent 자동 시작 확인
ssh ubuntu@192.168.0.157
sudo systemctl status k3s-agent

# k3s agent 기동 안 되면
sudo systemctl start k3s-agent

# k3s-cp1에서 노드 복구 확인
kubectl get nodes
kubectl get pods -n application
kubectl get pods -n storage
```

**k3s-ai2 재기동 시**

```bash
ssh ubuntu@192.168.0.240
sudo systemctl status k3s-agent
sudo systemctl start k3s-agent

# iptables 모드 확인 (반드시 legacy여야 함)
iptables --version
# 기대: iptables v1.x.x (legacy)
# nf_tables로 표시되면 즉시 수정
sudo update-alternatives --set iptables /usr/sbin/iptables-legacy
sudo update-alternatives --set ip6tables /usr/sbin/ip6tables-legacy
sudo systemctl restart k3s-agent
```

> **경고**: k3s-ai2의 iptables가 nf_tables 모드이면 Calico Pod 네트워크가 단절된다 (트러블슈팅 #191 재발). 노드 재기동 후 반드시 iptables 모드를 확인한다.

---

### 노드 드레인 / 재조인 절차

```bash
# 노드 드레인 (유지보수)
kubectl drain k3s-ai2 --ignore-daemonsets --delete-emptydir-data

# 유지보수 완료 후 스케줄링 재개
kubectl uncordon k3s-ai2

# 노드 완전 제거 후 재조인이 필요한 경우
kubectl delete node k3s-ai2

# k3s-ai2에서 재조인
curl -sfL https://get.k3s.io | \
  K3S_URL=https://192.168.0.57:6443 \
  K3S_TOKEN=<node-token> \
  INSTALL_K3S_EXEC="agent --node-name k3s-ai2 --node-label role=ai-serving" \
  sh -
```

</details>


<details>
<summary><h3>9. 비동기 처리 미구현 한계 및 개선 방향</h3></summary>
<br>

### 현재 동기 처리 구조의 문제

현재 AI 추론 요청은 아래와 같이 **완전 동기 블로킹** 구조로 처리된다.

```
클라이언트 요청
  → [BLOCK] MinIO 업로드 (네트워크 I/O)
  → [BLOCK] ai-serving 추론 대기 (CPU 집약)
  → [BLOCK] MySQL 저장 (DB I/O)
  → 응답 반환
```

부하테스트에서 확인된 직접적 영향:

| 부하 | 평균 응답시간 | p95 | 에러율 |
|---|---|---|---|
| 10VU (정상) | 338ms | 284ms | 0.5% |
| 30VU (고부하) | 2,290ms | 1,240ms | 3.4% |
| 30VU CB+Readiness 후 | 2,410ms | 9,060ms | 0.82% |

> p95가 CB+Readiness 구현 후 오히려 상승한 이유: HPA 스케일아웃 시 새 Pod 4개가 동시에 MinIO에서 533MB 모델을 다운로드하는 구간에 기존 1개 Pod가 전체 부하를 감당하기 때문이다. **비동기 처리로 해결 가능한 구조적 병목이다.**

---

### 비동기 처리 도입 설계안 (미구현)

**목표**: MinIO 업로드와 AI 추론을 분리해 클라이언트 블로킹 시간 최소화

**설계**

```
[즉시 응답 흐름]
클라이언트 → POST /ai/predict
  → 파일 유효성 검사
  → MinIO 업로드 (동기)          ← 유지 (objectKey 필요)
  → 추론 작업 큐 등록 → jobId 즉시 반환 (202 Accepted)

[비동기 처리 흐름]
Worker Thread / @Async
  → ai-serving 추론 호출
  → MySQL 저장
  → 완료 상태 업데이트

[결과 조회]
GET /ai/predict/status/{jobId}
  → PENDING / PROCESSING / COMPLETED / FAILED
GET /ai/result/{jobId}
  → { id, prediction, confidence }
```

**프론트엔드 연동 방식**

```
방안 A: 폴링 (구현 쉬움)
  → 200ms 간격으로 GET /ai/predict/status/{jobId}
  → COMPLETED 시 결과 조회

방안 B: WebSocket / SSE (UX 좋음)
  → 서버가 완료 시점에 push
  → React에서 EventSource 또는 WebSocket 사용
```

---

### MinIO 동시 접근 병목

30VU 고부하에서 `SdkClientException` 발생 원인:

```
30개 동시 요청
  → 30개 MinIO 업로드 동시 발생
  → MinIO 단일 Pod (cpu 200m / memory 256Mi) 포화
  → 연결 타임아웃 → SdkClientException
```

**개선 방안 (미구현)**
- MinIO 리소스 증설 (현재 cpu limits 600m → 1000m 이상)
- 비동기 처리로 동시 접근 분산
- 프로덕션 전환 시 MinIO 분산 모드 (4 node) 전환

---

### 프로덕션 전환 시 우선 개선 항목

| 우선순위 | 항목 | 현재 | 개선 방향 |
|---|---|---|---|
| 1 | 비동기 AI 추론 | 동기 블로킹 | @Async + 상태 폴링 또는 WebSocket |
| 2 | MySQL 이중화 | 단일 StatefulSet | Primary-Replica 구성 |
| 3 | MinIO 분산 | 단일 Pod | 분산 모드 (4 node) |
| 4 | Ingress TLS | HTTP | cert-manager + Let's Encrypt |
| 5 | Grafana 인증 | anonymous 허용 | OAuth2 또는 LDAP |
| 6 | AI 서빙 프레임워크 | FastAPI + Keras | Triton Inference Server 검토 |
| 7 | 모델 버전 관리 | MinIO 단일 파일 | 버전 태깅 + 롤백 체계 |
| 8 | Loki 스토리지 | 로컬 (Pod 휘발) | MinIO 백엔드 (`s3` 타입) |

</details>



<details>
<summary><h3>10. 모니터링 스택 장애 대응</h3></summary>
<br>

### Prometheus 장애

**증상**: Grafana 메트릭 패널 "No Data", ServiceMonitor 수집 중단

```bash
# k3s-cp1에서 실행
kubectl get pods -n monitoring | grep prometheus
kubectl logs -n monitoring <prometheus-pod> --tail=30

# ServiceMonitor 상태 확인
kubectl get servicemonitor -n monitoring

# 메트릭 엔드포인트 직접 테스트
kubectl exec -n monitoring <prometheus-pod> -- \
  wget -qO- http://backend-backend.application.svc.cluster.local:8080/actuator/prometheus | head -20
```

---

### Grafana 장애

**증상**: `grafana.wafer.local` 접근 불가, iframe 임베드 블랭크

```bash
kubectl get pods -n monitoring | grep grafana
kubectl rollout restart deployment/monitoring-kube-prometheus-grafana -n monitoring
```

**DataSource uid 불일치 (클러스터 재구성 후 발생 가능)**

```bash
# Loki DataSource uid 확인
kubectl exec -n monitoring <grafana-pod> -- \
  curl -s http://admin:prom-operator@localhost:3000/api/datasources | python3 -m json.tool | grep -A2 loki

# 확인된 uid로 monitoring/values.yaml 대시보드 JSON 업데이트 필요
```

---

### Loki / Promtail 장애

**증상**: Grafana 로그 대시보드 "No logs", 로그 수집 중단

```bash
# Loki 상태 확인
kubectl logs -n monitoring loki-0 --tail=20

# Promtail 수집 상태 확인 (전체 노드 확인)
kubectl logs -n monitoring <promtail-pod-name> --tail=20

# Loki API 직접 쿼리 테스트
kubectl exec -n monitoring loki-0 -- \
  wget -qO- "http://localhost:3100/loki/api/v1/labels" | python3 -m json.tool
```

> **주의**: Loki는 PVC 없이 Pod 로컬 스토리지를 사용한다. Pod 재시작 시 과거 로그가 소실된다. 이는 학습 환경에서 허용된 한계다.

```bash
# Loki 재시작
kubectl rollout restart statefulset/loki -n monitoring
kubectl rollout restart daemonset/loki-promtail -n monitoring
```

</details>



<details>
<summary><h3>11. Sealed Secrets 관련 장애</h3></summary>
<br>

### 증상

backend Pod가 Secret 마운트 실패로 기동 불가:
```
secret "backend-secret" not found
```

---

### 확인

```bash
# k3s-cp1에서 실행
# Sealed Secrets controller 상태 확인
kubectl get pods -n kube-system | grep sealed-secrets

# SealedSecret 리소스 확인
kubectl get sealedsecret -n application

# 복호화된 Secret 생성 여부 확인
kubectl get secret backend-secret -n application

# SealedSecret 복호화 이벤트 확인
kubectl describe sealedsecret backend-secret -n application
```

---

### 대응 절차

```bash
# Sealed Secrets controller 재시작
kubectl rollout restart deployment/sealed-secrets-controller -n kube-system

# controller 재시작 후 SealedSecret 재동기화 확인
kubectl get secret backend-secret -n application

# Secret 생성 확인 후 backend 재시작
kubectl rollout restart deployment/backend-backend -n application
```

> **주의**: Sealed Secrets는 클러스터 고유 키로 암호화되어 있다. 클러스터를 전면 재구축하면 기존 SealedSecret을 복호화할 수 없다. 클러스터 재구축 시 반드시 Sealed Secrets 마스터 키를 백업해야 한다.

**마스터 키 백업**

```bash
# k3s-cp1에서 실행 (정기적으로 안전한 곳에 백업)
kubectl get secret -n kube-system \
  -l sealedsecrets.bitnami.com/sealed-secrets-key \
  -o yaml > sealed-secrets-master-key-backup.yaml
```

</details>



<details>
<summary><h3>12. 장애 대응 체크리스트</h3></summary>
<br>

### P1 장애 초기 대응 체크리스트 (5분 내)

```
[ ] kubectl get nodes -o wide → 전체 노드 Ready 확인
[ ] kubectl get pods -A | grep -v Running → 비정상 Pod 목록 확인
[ ] kubectl get events -A --sort-by='.lastTimestamp' | tail -20 → 원인 이벤트 확인
[ ] Grafana 대시보드 접근 가능 여부 확인
[ ] api.wafer.local/actuator/health 응답 확인
```

---

### ai-serving 재기동 체크리스트

```
[ ] MinIO 정상 여부 확인 (ai-serving이 MinIO에서 모델 다운로드)
[ ] kubectl rollout restart deployment/ai-serving-ai-serving -n ai-serving
[ ] Pod 상태가 Running 전환 확인 (약 80초 소요 정상)
[ ] kubectl logs <pod> -n ai-serving | grep "Model loaded successfully"
[ ] kubectl exec <pod> -n ai-serving -- curl -s localhost:8000/health
[ ] CB 상태 확인 → backend 로그에서 CLOSED 전환 확인
```

---

### 배포 장애 체크리스트

```
[ ] GitLab 정상 여부 확인 (k3s-w1에서 docker ps | grep gitlab)
[ ] ArgoCD 애플리케이션 Sync 상태 확인
[ ] 이미지 태그 확인 (values.yaml의 tag가 CI_COMMIT_SHORT_SHA로 갱신됐는지)
[ ] imagePullBackOff 시 CoreDNS gitlab.local 해석 확인
[ ] 롤백 필요 시: 이전 SHA 태그로 values.yaml 수동 수정 후 ArgoCD sync
```

---

### 정기 점검 항목 (주 1회)

```
[ ] kubectl get pvc -A → PVC Bound 상태 확인
[ ] kubectl get cronjob -n storage → 백업 CronJob Last Schedule 확인
[ ] kubectl get job -n storage | tail -5 → 최근 백업 Job 성공 여부
[ ] Grafana에서 지난 7일 에러율 트렌드 확인
[ ] MinIO 버킷 용량 확인 (wafer-backup 누적 크기)
[ ] kubectl top nodes → 노드 리소스 여유 확인
```

</details>



> **최종 업데이트**: 부하테스트 최종 보고서 (구현 전 → CB → CB+Readiness 3단계 비교) 반영  
> **관련 문서**: 인프라 구조, 소프트웨어 구조, 부하테스트 최종 보고서


<br>
<br>
<br>
<br>


---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [향후 개선 계획](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Future-Work-&-Strategic-Roadmap) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [릴리즈 기록](https://github.com/msp-architect-2026/kim-minji/wiki/Release-Notes) |
