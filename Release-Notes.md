
> MacBook Pro M5 위 UTM 하이퍼바이저 기반 k3s 3노드 클러스터에서  
> 반도체 웨이퍼 결함 분류 MLOps 파이프라인을 처음부터 설계·구축·검증한 전 과정을 기록한다.



<details>
<summary><h3>1. 프로젝트 개요</h3></summary>
<br>

### 시스템 목적

WM-811K 웨이퍼 맵 데이터셋 기반 CNN 분류 모델을 서빙하는 온프레미스 MLOps 플랫폼.  
웨이퍼 이미지를 업로드하면 9개 결함 클래스(Center, Donut, Edge-Loc, Edge-Ring, Loc, Near-full, Random, Scratch, none)로 자동 분류하고 결과를 저장·시각화한다.

> **반도체 도메인 맥락:** WM-811K는 실제 fab 공정 이미지가 아니라 웨이퍼 맵(wafer map) 패턴 데이터셋이다. 웨이퍼 맵은 다이(die) 단위 불량 위치를 2D 격자로 표현한 것으로, 결함 패턴의 공간적 분포를 보고 공정 이상 유형을 역추적하는 데 사용된다. 26×26 해상도라는 제약이 있지만, 패턴 기반 분류 정확도(weighted F1 0.99)는 목적에 충분하다.

---

### 핵심 설계 원칙

- **GitOps 단일 진실 공급원**: 모든 인프라·앱 설정은 Git → ArgoCD → k3s 경로만으로 반영
- **워크로드 격리**: AI 추론 노드(k3s-ai2) 분리로 모델 연산이 앱 서비스에 영향 차단
- **모델 분리 배포**: 모델 파일(533MB)은 이미지 외부 MinIO에 보관, 런타임 Lazy Loading
- **장애 격리**: Resilience4j Circuit Breaker로 AI 서빙 장애가 백엔드 전체로 전파되지 않도록 차단

---

### 전체 아키텍처 요약

```
맥북 브라우저
└─ app.wafer.local:32088
   └─ Nginx Ingress (k3s-cp1, NodePort)
      ├─ app.wafer.local  → React (k3s-w1)
      ├─ api.wafer.local  → Spring Boot (k3s-w1)
      ├─ ai.wafer.local   → FastAPI (k3s-ai2)
      └─ grafana.wafer.local → Grafana (k3s-w1)

Spring Boot
├─ MinIO (오브젝트 스토리지) — 이미지 저장
├─ MySQL (RDB) — 추론 메타데이터
└─ FastAPI (AI 서빙) — Circuit Breaker 경유

GitLab (k3s-w1 Docker)
└─ kaniko 빌드 → GitLab Registry → ArgoCD → k3s 배포
```

</details>



<details>
<summary><h3>2. 인프라 구성</h3></summary>
<br>

### 노드 구성

| Node | IP | 역할 | vCPU | RAM | 주요 워크로드 |
|---|---|---|---|---|---|
| k3s-cp1 | 192.168.0.57 | Control Plane | 4 | 8G | ArgoCD, Nginx Ingress, CoreDNS |
| k3s-w1 | 192.168.0.157 | Worker (앱 + 인프라) | 4 | 12G | frontend, backend, MySQL, MinIO, GitLab(Docker), Prometheus, Grafana |
| k3s-ai2 | 192.168.0.240 | Worker (AI 전용) | 4 | 8G | ai-serving, HPA |

k3s-w1에 RAM을 가장 많이 할당한 이유는 GitLab CE Docker가 단독으로 4~6GB를 점유하기 때문이다.  
k3s-ai2를 AI 전용으로 분리한 이유는 모델 추론 시 CPU burst가 다른 서비스 응답시간에 영향을 주지 않도록 하기 위함이다.

---

### 소프트웨어 버전

| 항목 | 버전 |
|---|---|
| OS | Ubuntu 22.04.5 LTS |
| Kernel | 5.15.0-171-generic |
| k3s | v1.34.5+k3s1 |
| Calico CNI | v3.27.3 (매니페스트) → v3.31.7 tigera-operator 전환 예정 (#242, RUNBOOK 4.16) |
| CoreDNS | 1.14.1 |
| Container Runtime | containerd 2.1.5-k3s1 |
| 아키텍처 | ARM64 (linux/arm64) |

---

### 네트워크 대역 설계

| 대역 | CIDR | 비고 |
|---|---|---|
| Node Network | 192.168.0.0/24 | VM IP 대역 |
| Pod Network | 10.42.0.0/16 | Node 대역과 완전 분리 (VXLAN) |
| Service Network | 10.43.0.0/16 | ClusterIP 대역 |

> **핵심 주의사항:** Pod CIDR과 Node CIDR이 같은 사설 대역(192.168.x.x)으로 겹치면 Calico가 Node IP를 Pod 내부 주소로 오인해 VXLAN overlay로 라우팅을 시도하고 전체 클러스터 통신이 마비된다. 초기 구축 시 실제로 이 문제로 클러스터 전면 재구축이 발생했다.

---

### 네임스페이스 설계

| 네임스페이스 | 워크로드 |
|---|---|
| application | frontend (React), backend (Spring Boot) |
| ai-serving | ai-serving (FastAPI), HPA |
| storage | MySQL, MinIO |
| infra | Nginx Ingress |
| gitops | ArgoCD |
| monitoring | Prometheus, Grafana, Loki, Promtail |

---

### CNI: Calico VXLAN

UTM 가상 네트워크 환경에서 BGP 라우팅이 불안정하여 `encapsulation: VXLAN`을 선택했다.  
VXLAN은 노드 간 Pod 통신을 L2 터널로 encapsulation하여 하이퍼바이저 네트워크 제약을 우회한다.

```
k3s-w1 Pod (10.42.x.x) → VXLAN 터널 (192.168.0.x) → k3s-ai2 Pod (10.42.x.x)
```

---

### CoreDNS Custom 설정

클러스터 내부에서 `gitlab.local` 도메인을 해석하기 위해 k3s 전용 `coredns-custom` ConfigMap을 등록했다.

```yaml
# kube-system/coredns-custom
gitlab.local:53 {
    hosts {
        192.168.0.157 gitlab.local
        fallthrough
    }
}
```

적용 범위:
- gitlab-runner의 GitLab 접근 (`gitlab.local:8929`)
- 각 Pod의 GitLab Registry 이미지 pull (`gitlab.local:5050`)

CoreDNS가 k3s-ai2에 스케줄링될 경우 클러스터 DNS 전체가 장애 상태가 되므로 k3s-cp1에 고정 배치했다.

---

### NetworkPolicy (Calico)

네임스페이스 간 접근 제어를 Calico NetworkPolicy로 구현했다.

| 워크로드 | 허용 인바운드 |
|---|---|
| frontend | ingress-nginx |
| backend | ingress-nginx, frontend, Prometheus |
| ai-serving | ingress-nginx, backend, Prometheus |
| mysql | backend, storage(백업 CronJob) |
| minio | backend, ai-serving, storage(백업 CronJob) |

---

### GitLab 네트워크 구조 (k3s-w1)

GitLab CE는 k3s 클러스터 외부에서 Docker로 운영한다.  
클러스터 내부 Pod에서 접근하기 위해 iptables DNAT 규칙을 추가했다.

```
k3s-w1 (192.168.0.157)
└─ Docker network: gitlab_default
   └─ gitlab 컨테이너 (172.18.0.2)
      ├─ 8929 → HTTP git
      └─ 5050 → Registry

iptables DNAT:
192.168.0.157:80   → 172.18.0.2:80   (web)
192.168.0.157:5050 → 172.18.0.2:5050 (registry)
```

gitlab-runner는 `extra_hosts`로 `gitlab.local → 192.168.0.157`을 주입하고,  
`clone_url`은 Docker network 내부 IP `172.18.0.2:8929`를 사용한다.

</details>



<details>
<summary><h3>3. GitOps CI/CD 파이프라인</h3></summary>
<br>

### 전체 배포 흐름

```
개발자 git push (GitLab)
└─ GitLab CI 트리거
   └─ kaniko ARM64 이미지 빌드
      └─ GitLab Registry (gitlab.local:5050) push
         └─ update-helm.sh → kim-minji-helm values.yaml 태그 자동 업데이트
            └─ ArgoCD 3분 polling → 변경 감지 → Helm chart 렌더링 → k3s apply
```

---

### Git 레포지토리 구조

| 레포 | 경로 | 용도 |
|---|---|---|
| kim-minji-helm | backend/, frontend/, ai-serving/, mysql/, minio/ | 앱 Helm chart |
| kim-minji-infra | ingress/, monitoring/, backup/, loki/, network-policy/ | 인프라 Helm chart |

---

### 브랜치 전략 및 이미지 태그

- `develop` 브랜치: 이미지 빌드 + GitLab Registry push만 실행
- `main` 브랜치: 빌드 + `update-helm.sh` 실행 → 실제 배포까지

이미지 태그는 `$CI_COMMIT_SHORT_SHA`(롤백 추적용)와 `latest`를 동시에 push한다.

---

### kaniko 사용 이유

k3s-w1에서 Docker-in-Docker 없이 컨테이너 내부에서 ARM64 이미지를 빌드하기 위해 kaniko를 사용했다.  
ARM64 아키텍처(맥북 M5 기반 VM)에서 빌드해야 하므로 `--platform=linux/arm64`를 명시했다.

---

### ArgoCD syncPolicy 설계

앱과 인프라 설정의 Git 상태 강제 수준을 다르게 설정했다.

| 대상 | automated | prune | selfHeal | 비고 |
|---|---|---|---|---|
| backend, frontend, ai-serving, mysql, minio | ✅ | ❌ | ❌ | Git push 시 자동 배포, 수동 변경은 복구 안 함 |
| ingress, monitoring, loki, network-policy | ✅ | ✅ | ✅ | Git 상태 엄격하게 강제, 수동 변경 즉시 복구 |

인프라 설정은 수동 변경이 예기치 않은 장애를 유발할 수 있으므로 `selfHeal`로 항상 Git 상태를 유지한다.

---

### Secret 관리 (Sealed Secrets)

backend의 DB/MinIO credentials은 Bitnami Sealed Secrets controller로 암호화해 Git에 보관한다.

```
Git: SealedSecret (암호문)
→ 클러스터 내 controller 복호화
→ Secret 생성 (SPRING_DATASOURCE_URL/USERNAME/PASSWORD, MINIO_ENDPOINT/ACCESS_KEY/SECRET_KEY/BUCKET)
```

Git에는 암호문만 저장되므로 레포 공개 여부와 무관하게 credentials가 노출되지 않는다.

</details>



<details>
<summary><h3>4. 소프트웨어 아키텍처</h3></summary>
<br>

### 추론 요청 흐름

```
브라우저 (React)
└─ POST /ai/predict (multipart/form-data)
   └─ Spring Boot Backend
      ├─ 1. 파일 유효성 검사 (ImageFileValidator)
      ├─ 2. MinIO 업로드 → objectKey 반환
      ├─ 3. FastAPI 호출 (Circuit Breaker 경유) → prediction, confidence
      ├─ 4. MySQL 저장 → id 반환
      └─ 5. { id, prediction, confidence } 응답
```

---

### Backend API

| 엔드포인트 | 설명 |
|---|---|
| POST /ai/predict | 이미지 업로드 + AI 추론 + DB 저장 |
| GET /wafer/records/pages | 추론 결과 페이징 조회 (search, page, size) |
| GET /wafer/records/{id} | 추론 결과 상세 |
| GET /wafer/stats | 전체 통계 (totalCount, defectCount, defectRate, avgConfidence) |
| GET /wafer/stats/daily | 일별 통계 (days 파라미터) |
| GET /wafer/stats/defect-distribution | 결함 유형별 분포 |
| GET /wafer/records/export | CSV 내보내기 (prediction/날짜 범위 필터) |
| GET /actuator/prometheus | Prometheus 메트릭 수집 엔드포인트 |

---

### AI Serving API

| 엔드포인트 | 설명 |
|---|---|
| POST /predict | `{ bucket_name, object_key }` → `{ prediction, confidence }` |
| GET /health | 모델 로딩 완료 시 200, 로딩 중 503 |
| GET /metrics | Prometheus 메트릭 |

추론 흐름: MinIO에서 이미지 다운로드 → 26×26 RGB 전처리 → `/255.0` 정규화 → CNN 추론 → argmax 클래스 결정

---

### 스토리지 역할 분리

| 스토리지 | 역할 |
|---|---|
| MinIO `wafer-images` | 업로드된 웨이퍼 이미지 파일 (바이너리) |
| MinIO `wafer-model` | AI 모델 파일 `wafer_defect_model.h5` (533MB) |
| MinIO `wafer-backup` | MySQL 덤프 + wafer-images/model 증분 백업 |
| MySQL `waferdb` | 추론 결과 메타데이터 (id, filename, filepath, prediction, confidence, createdAt) |

`filepath` 컬럼에 MinIO object key를 저장해 두 스토리지를 연결하는 구조다.

---

### AI 모델 Lazy Loading

모델을 컨테이너 이미지에 포함하지 않고 Pod 최초 기동 시 MinIO에서 다운로드한다.

```
ai-serving Pod 기동
└─ /tmp/wafer_defect_model.h5 없으면 MinIO wafer-model 버킷에서 다운로드 (533MB)
   └─ 메모리에 모델 로드 (model_ready = True)
      └─ /health → 200 반환 → Readiness Probe 통과 → Ready → 트래픽 수신
```

장점: 이미지 크기 최소화, 모델 교체 시 재배포 불필요 (MinIO 파일만 교체)  
단점: Pod 기동 시 약 79초의 Cold Start 발생 → Readiness Probe 강화로 대응

---

### AI 모델 성능 지표

| 항목 | 수치 |
|---|---|
| Accuracy | 99% |
| Macro avg F1 | 0.97 |
| Weighted avg F1 | 0.99 |
| 평가 샘플 수 | 14,366개 |

**클래스별 성능**

| 클래스 | F1 | Support |
|---|---|---|
| Center | 0.96 | 90 |
| Edge-Loc | 0.95 | 296 |
| Edge-Ring | 0.97 | 31 |
| Loc | 0.94 | 297 |
| Scratch | 0.94 | 72 |
| Donut / Near-full / Random / none | 1.00 | 극소수~다수 |

> **모델 한계:** Donut(1개), Near-full(16개) 등 극소수 클래스의 F1 1.00은 샘플 수가 너무 적어 통계적 신뢰도가 낮다. none 클래스가 13,489개(94%)로 압도적 다수를 차지해 경계 샘플이 none으로 흡수되는 경향이 있다. 공개 데이터셋 기반이므로 실제 fab 공정 데이터 분포와 차이가 있을 수 있다.

---

### 전처리 주의사항

학습 시 픽셀값(0=배경, 1=정상, 2=결함)을 3채널 one-hot encoding으로 변환했다.  
추론 시 단순 grayscale→RGB 복사나 `/255.0` 정규화만 적용하면 accuracy가 약 2% 저하되므로 반드시 동일한 one-hot encoding 방식을 사용해야 한다.

</details>



<details>
<summary><h3>5. Circuit Breaker 구현</h3></summary>
<br>

### 도입 배경

부하테스트에서 AI 서빙 타임아웃 시 Spring Boot가 최대 60초 대기 후 강제 실패하는 문제가 확인됐다.  
AI 서버 장애가 백엔드 전체 스레드를 점유하는 연쇄 장애 구조였다.

---

### 구현 스택

| 항목 | 내용 |
|---|---|
| 라이브러리 | Resilience4j 2.2.0 |
| 통합 | spring-cloud-starter-circuitbreaker-resilience4j 3.1.2 |
| 메트릭 | resilience4j-micrometer → Prometheus 수집 |

---

### 설정값

| 설정 | 값 | 의미 |
|---|---|---|
| sliding-window-type | COUNT_BASED | 최근 요청 건수 기반 판단 |
| sliding-window-size | 10 | 최근 10건 기준 |
| failure-rate-threshold | 50% | 실패율 50% 초과 시 OPEN |
| wait-duration-in-open-state | 30s | OPEN 유지 시간 |
| permitted-calls-in-half-open | 3 | HALF_OPEN 테스트 건수 |
| timeout-duration | 10s | AI 서버 응답 타임아웃 (60s → 10s) |

---

### 상태 전환 로그 (장애 주입 테스트)

```
09:35:40 - CLOSED → OPEN   (실패율 50% 초과)
09:35:44 - OPEN 상태 - 요청 즉시 차단
09:36:10 - OPEN → HALF_OPEN (30초 자동 전환)
복구 후 추론 성공 → CLOSED 전환
```

---

### 개선 효과

| 항목 | 이전 | 이후 |
|---|---|---|
| AI 장애 시 대기시간 | 최대 60s | 즉시 실패 |
| 타임아웃 | 60s | 10s |
| 자동 복구 | 없음 | HALF_OPEN → CLOSED 자동화 |
| 장애 전파 | 백엔드 스레드 점유 | 차단으로 격리 |

</details>


<details>
<summary><h3>6. Readiness Probe 강화 (Cold Start 개선)</h3></summary>
<br>

### 문제

기존 `/health` 엔드포인트가 모델 로딩 상태와 무관하게 서버 기동 즉시 200을 반환했다.  
Pod가 Ready 상태로 전환된 이후에도 모델이 메모리에 없어 첫 요청 시 MinIO에서 533MB 다운로드가 발생했다.

---

### 개선 내용

FastAPI `lifespan`으로 startup 시 모델을 미리 로딩하고 `model_ready` 플래그로 상태를 추적한다.  
`/health`는 `model_ready=False`일 때 503을 반환해 Readiness Probe가 실패하도록 해, 모델 로딩 완료 전까지 트래픽이 유입되지 않도록 보장한다.

---

### Readiness Probe 변경값

| 설정 | 변경 전 | 변경 후 | 이유 |
|---|---|---|---|
| initialDelaySeconds | 30s | 60s | 동시 다운로드 여유 확보 |
| periodSeconds | 15s | 10s | 더 자주 체크 |
| failureThreshold | 6 | 12 | 최대 2분(10s×12) 대기 허용 |
| liveness initialDelaySeconds | 60s | 120s | readiness보다 여유 있게 |

---

### 검증 결과

```
Pod 기동 → Ready 전환까지: 약 79초
startup: 모델 로딩 시작
Downloading model from MinIO: wafer-model/wafer_defect_model.h5
Model loaded successfully
startup: 모델 로딩 완료
GET /health → 200 OK  ← 로딩 완료 후에만 200 반환
```

</details>



<details>
<summary><h3>7. 모니터링 스택</h3></summary>
<br>

### 구성

| 컴포넌트 | 역할 | 비고 |
|---|---|---|
| Prometheus | 메트릭 수집 (30s interval) | kube-prometheus-stack |
| Grafana | 대시보드 시각화 | grafana.wafer.local:32088 |
| node-exporter | VM 레벨 CPU/메모리/디스크 | DaemonSet |
| kube-state-metrics | Pod/Deployment 상태 | - |
| Loki | 로그 저장 | loki-stack 2.10.2 |
| Promtail | 로그 수집 에이전트 | DaemonSet (노드당 1개) |

---

### Grafana 대시보드

| 대시보드 | 주요 패널 |
|---|---|
| Kubernetes 클러스터 | CPU/메모리 사용률, Pod 상태 (기본 제공) |
| Backend 앱 메트릭 | 요청 처리율, 평균 응답시간, 에러율 |
| AI 서빙 메트릭 | 추론 요청 처리율, 평균 응답시간 |
| 로그 대시보드 | AI-serving 로그, Backend 로그 |

대시보드 JSON은 `monitoring/values.yaml`의 `dashboards.default` 섹션에 선언해 GitOps로 관리한다.  
Grafana pod 재시작 시에도 대시보드가 소실되지 않는다.

---

### 주요 PromQL

```promql
# Backend 요청 처리율
rate(http_server_requests_seconds_count{job="backend-backend"}[1m])

# AI 추론 평균 응답시간
rate(http_request_duration_seconds_sum[1m]) / rate(http_request_duration_seconds_count[1m])

# Backend 에러율
sum(rate(http_server_requests_seconds_count{status=~"5.."}[1m])) or vector(0)
```

---

### Loki 로그 수집

Promtail은 각 노드의 `/var/log/pods/` 경로를 마운트해 containerd 형식의 로그를 수집한다.

```logql
# Circuit Breaker 상태 추적
{namespace="application", container="backend"} |= "Circuit Breaker"

# AI 모델 로딩 추적
{namespace="ai-serving"} |= "Model"

# 에러 로그 필터
{namespace="application", container="backend"} |= "ERROR"
```

> **현재 한계:** Loki PVC 미적용으로 pod 재시작 시 과거 로그 소실. 학습 환경 기준으로 허용된 한계. 프로덕션 전환 시 MinIO 백엔드로 전환 권장.

---

### Grafana 설정

프론트엔드 `/monitoring` 페이지에 Grafana 대시보드를 iframe으로 임베드하기 위해 아래 설정이 필수다.

```yaml
grafana.ini:
  security:
    allow_embedding: true
  auth.anonymous:
    enabled: true
    org_role: Viewer
```

</details>



<details>
<summary><h3>8. 백업 CronJob</h3></summary>
<br>

### MySQL 백업 (매일 새벽 2시)

```
schedule: "0 2 * * *"
mysqldump waferdb → backup_YYYYMMDD_HHMMSS.sql
→ MinIO wafer-backup 버킷 저장
```

### MinIO 백업 (매일 새벽 3시)

```
schedule: "0 3 * * *"
mc mirror (증분 백업)
wafer-images → wafer-backup/wafer-images
wafer-model  → wafer-backup/wafer-model
```

### 공통 설정

- `successfulJobsHistoryLimit: 3`, `failedJobsHistoryLimit: 1`
- `restartPolicy: OnFailure`
- 커스텀 이미지: `debian:bookworm-slim` + mysql-client + mc(linux-arm64 바이너리)

### 검증 결과

| 항목 | 백업 크기 |
|---|---|
| MySQL waferdb 덤프 | 16.40 KiB |
| MinIO wafer-model | 509 MiB |

</details>



<details>
<summary><h3>9. 부하테스트 결과</h3></summary>
<br>

### SLA 목표

| 항목 | 목표값 |
|---|---|
| p95 응답시간 | 500ms 이하 |
| 평균 응답시간 | 200ms 이하 |
| 에러율 | 1% 미만 |
| 가용성 | 99% 이상 |

---

### 단계별 k6 결과 비교

| 항목 | 베이스라인 (10VU) | 혼합 10VU | HPA 30VU |
|---|---|---|---|
| 성공률 | **100%** ✅ | 99.5% ✅ | 96.6% ❌ |
| 평균 응답시간 | **84ms** ✅ | 338ms ❌ | 2,290ms ❌ |
| p95 | **168ms** ✅ | 284ms ✅ | 1,240ms ❌ |
| 최대 응답시간 | 416ms | 33.86s | 60s |
| 처리율 | 13.6 req/s | 7.56 req/s | 10.66 req/s |
| 에러율 | **0%** ✅ | 0.5% ✅ | 3.4% ❌ |

**10VU 이하 정상 부하에서는 SLA 달성. 30VU 고부하 시 SLA 미달.**

---

### HPA 스케일아웃 타임라인 (30VU 테스트)

| 시각 | 이벤트 | Pod 수 |
|---|---|---|
| T+0 | 부하 시작 | 1 |
| T+2m | CPU 70% 초과, HPA 트리거 | 1→4 |
| T+2~7m | 신규 Pod Cold Start (동시 모델 다운로드) | 4 |
| T+7m | 4개 Pod 모두 Ready, 응답시간 안정화 | 4 |
| T+12m | 부하 해소, 스케일다운 | 4→1 |

**트리거부터 안정화까지 약 5분 소요. 핵심 원인은 신규 Pod의 533MB 모델 Cold Start.**

---

### CB + Readiness 구현 후 최종 비교

| 항목 | 구현 전 | CB 구현 후 | CB+Readiness 후 |
|---|---|---|---|
| 성공률 | 96.6% | 79.1% | **99.17%** ✅ |
| 에러율 | 3.4% | 20.88% | **0.82%** ✅ |
| 최대 응답시간 | 60s | 60s | **12.22s** |
| p95 | 1,240ms | 3,460ms | 9,060ms ❌ |

> **CB 구현 후 에러율이 일시 상승한 이유:** 타임아웃 60s→10s 단축으로 빠른 실패 처리가 늘어 k6 측정상 에러 수가 증가했다. 실제 장애 전파는 차단됐다.

> **p95 미개선 원인:** 30VU 고부하 + 4개 Pod 동시 Cold Start 구간에 기존 1개 Pod가 전체 부하를 감당하는 구조적 병목. 비동기 처리 도입으로 개선 가능하나 이번 범위에서 미구현.

---

### 병목 지점 및 개선 방향

| 병목 | 현황 | 개선 방안 |
|---|---|---|
| Cold Start | 신규 Pod 기동 시 533MB 다운로드 (약 10s) | Readiness Probe 강화 (구현 완료) |
| Circuit Breaker | AI 장애 시 60s 대기 | Resilience4j 도입 (구현 완료) |
| MinIO 동시 접근 | 30VU에서 SdkClientException 발생 | 비동기 처리 (미구현, 아래 섹션 참고) |

</details>



<details>
<summary><h3>10. 비동기 처리 설계 (미구현)</h3></summary>
<br>

### 미구현 배경

30VU 고부하 부하테스트에서 p95가 9,060ms로 SLA 500ms 목표를 달성하지 못한 근본 원인은 MinIO 업로드와 AI 추론이 동기적으로 처리되는 구조다. 시간 제약으로 이번 릴리즈에서는 미구현이지만 구조 설계는 완료했다.

---

### 현재 동기 처리 구조의 문제

```
클라이언트 요청 → MinIO 업로드(동기) → AI 추론(동기) → DB 저장(동기) → 응답
                   ↑                    ↑
              병렬 업로드 시 병목      Cold Start 구간 대기
```

30VU 동시 요청 시 MinIO 업로드 + AI 추론이 모두 동기 블로킹으로 처리되어 응답시간이 누적된다.

---

### 비동기 처리 설계안

**방향: 업로드와 추론 분리 + 메시지 큐 도입**

```
클라이언트
└─ POST /ai/predict
   └─ MinIO 업로드 (즉시)
      └─ 작업 ID 즉시 반환 (202 Accepted)
         └─ 메시지 큐(Redis Streams 또는 RabbitMQ)에 추론 요청 enqueue
            └─ 비동기 worker (Spring @Async 또는 별도 서비스)
               └─ AI 추론 + DB 저장
                  └─ 완료 시 작업 상태 업데이트 (Redis 또는 DB)

클라이언트
└─ GET /ai/predict/{jobId}/status
   └─ 작업 상태 폴링 (또는 WebSocket/SSE로 push)
```

---

### 예상 개선 효과

| 항목 | 현재 (동기) | 비동기 도입 후 |
|---|---|---|
| 클라이언트 응답 지연 | MinIO + AI + DB 합산 | MinIO 업로드 완료 시간만 |
| MinIO 동시 접근 병목 | 30VU에서 SdkClientException | 큐 기반 순차 처리로 제거 |
| Cold Start 영향 | 모든 요청 직격 | 큐에 쌓여 있다가 Ready 후 처리 |
| p95 예상 | 9,060ms | 500ms 이하 달성 가능 |

---

### 구현 시 필요한 추가 작업

- **프론트엔드**: 즉시 결과 카드 → 폴링 또는 WebSocket 기반 결과 수신으로 UX 변경 필요
- **백엔드**: Spring `@Async` + ThreadPoolTaskExecutor 또는 메시지 큐 consumer 구현
- **인프라**: Redis(또는 RabbitMQ) Pod 추가, storage 네임스페이스 NetworkPolicy 업데이트
- **모니터링**: 큐 길이, 작업 대기시간 Prometheus 메트릭 추가

---

### 구현 우선순위 판단

현재 10VU 이하 정상 부하에서는 모든 SLA를 달성하고 있어 즉각적인 프로덕션 위협은 없다.  
고부하(30VU+) 대응이 필요한 시점 또는 실제 동시 사용자가 증가하는 시점에 구현을 권장한다.

</details>



<details>
<summary><h3>11. 트러블슈팅 기록</h3></summary>
<br>

### [TROUBLE #180, #182] Pod CIDR ↔ Node CIDR 충돌 → 클러스터 전면 재구축

**증상:** `dial tcp 10.43.0.1:443: i/o timeout`, ArgoCD/Calico 전체 장애

**원인:** Pod CIDR을 `192.168.0.0/16`으로 설정했는데 Node IP 대역도 `192.168.45.0/24`로 같은 사설 대역이었다. Calico가 Node IP를 Pod 내부 주소로 인식해 VXLAN overlay로 라우팅 시도 → 패킷 미전달.

**해결:** Pod CIDR을 `10.42.0.0/16`으로 완전 분리. 기존 규칙이 꼬여 클러스터 전면 재구축.

> **교훈:** Node / Pod / Service 세 대역은 반드시 서로 다른 CIDR 블록으로 분리. 구축 후 변경은 전체 재구축을 수반한다.

---

### [TROUBLE #191, #190] k3s-ai2 iptables 모드 불일치 → ai-serving Pod 네트워크 단절

**증상:** ai-serving Pod CrashLoopBackOff, Liveness probe `context deadline exceeded`. Pod 내부 `curl localhost:8000/health`는 정상인데 Probe 실패.

**원인:** k3s-cp1/w1은 `iptables-legacy`, k3s-ai2만 `iptables-nft`. Calico가 생성한 체인이 커널에서 정상 적용되지 않아 Pod IP 통신 단절.

**해결:** 노드를 클러스터에서 완전 제거(`kubectl drain/delete`) → k3s-ai2 초기화(`k3s-agent-uninstall.sh`, iptables 플러시, vxlan 인터페이스 삭제) → `update-alternatives`로 `iptables-legacy` 고정 → 재조인.

> **교훈:** 새 노드 조인 전 `iptables --version`으로 기존 노드들과 모드 일치 여부를 반드시 확인.

---

### [TROUBLE #185] CoreDNS가 k3s-ai2에 스케줄링 → 클러스터 DNS 전체 장애

**증상:** 클러스터 내부 서비스 간 통신 전면 실패, `nslookup kubernetes.default` timeout

**원인:** CoreDNS Pod가 k3s-ai2로 스케줄링되었는데, k3s-ai2의 iptables 문제(위 트러블과 연관)로 CoreDNS 자체가 클러스터 DNS를 해석하지 못하는 상황 발생.

**해결:** CoreDNS Deployment에 `nodeSelector: kubernetes.io/hostname: k3s-cp1` 패치로 Control Plane 고정.

---

### [TROUBLE] HALF_OPEN → OPEN 반복 사이클 (Circuit Breaker + Cold Start 상호작용)

**증상:** Circuit Breaker가 HALF_OPEN으로 전환 후 테스트 요청을 보냈으나 10s 타임아웃 초과로 다시 OPEN 전환. 30초 후 재시도 → 반복.

**원인:** HALF_OPEN 재진입 시점에 신규 ai-serving Pod가 아직 Cold Start(모델 다운로드) 중이라 요청을 처리하지 못함.

**해결:** Readiness Probe 강화로 모델 로딩 완료 전까지 트래픽이 유입되지 않도록 보장. HALF_OPEN 재진입 시 이미 모델이 로딩된 Pod만 요청을 받도록 구조 개선.

</details>



<details>
<summary><h3>12. 프로덕션 전환 시 개선 항목</h3></summary>
<br>

### 가용성

| 항목 | 현재 | 개선 방향 |
|---|---|---|
| MySQL | 단일 StatefulSet | Primary-Replica 이중화 |
| MinIO | 단일 Pod | 분산 모드 전환 |
| 로그 스토리지 | Pod 로컬 (휘발성) | MinIO `s3` 백엔드 전환 |

### 네트워크/보안

| 항목 | 현재 | 개선 방향 |
|---|---|---|
| Ingress TLS | HTTP | cert-manager + Let's Encrypt |
| Grafana 인증 | anonymous Viewer | OAuth/LDAP 연동 |
| DNS | NodePort + /etc/hosts | LoadBalancer + ExternalDNS |

### AI 서빙

| 항목 | 현재 | 개선 방향 |
|---|---|---|
| 서빙 프레임워크 | FastAPI (직접 구현) | Triton Inference Server 검토 |
| 모델 버전 관리 | 단일 파일 교체 | 버전 태깅 체계 구축 |
| 동시 처리 | 동기 순차 처리 | 비동기 처리 도입 (섹션 10 참고) |

### 모니터링

| 항목 | 현재 | 개선 방향 |
|---|---|---|
| Prometheus retention | 7d | 장기 보존 스토리지 연동 |
| 로그 retention | 미설정 | 7일 이상 설정 |
| 알럿 | 없음 | ERROR 로그 급증 시 Grafana Alert |

</details>



*최종 업데이트: 2026-03-12*



<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [장애 대응 절차서](https://github.com/msp-architect-2026/kim-minji/wiki/Incident-Response-Procedure) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [백업 및 복구](https://github.com/msp-architect-2026/kim-minji/wiki/Backup-and-Recovery) |
