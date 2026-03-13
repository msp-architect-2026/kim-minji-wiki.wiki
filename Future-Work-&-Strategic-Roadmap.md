
> 이 문서는 웨이퍼 결함 탐지 시스템의 현재 한계를 분석하고, 프로덕션 전환 및 기술적 고도화를 위한 개선 방향을 기술한다.
> 반도체 도메인 특성과 현재 인프라 구조를 함께 고려한 우선순위 기반 로드맵이다.



<details>
<summary><h3>1. 비동기 처리 도입 (최우선)</h3></summary>
<br>

### 현재 구조의 문제

현재 `/ai/predict` 엔드포인트는 아래 4단계를 **완전 직렬 동기**로 처리한다.

```
클라이언트 요청
  └─ 1. 파일 유효성 검사
  └─ 2. MinIO 업로드 (네트워크 I/O)     ← 병목 지점 A
  └─ 3. AI 서빙 호출 (모델 추론)        ← 병목 지점 B (533MB 모델, CPU 연산)
  └─ 4. MySQL 저장
  └─ 응답 반환 (평균 84ms ~ 최대 33s)
```

부하테스트 결과 30VU 기준으로 MinIO 동시 업로드 병목(`SdkClientException`)과 AI 추론 지연이 겹쳐 p95가 **9,060ms**까지 상승했다.  
반도체 검사 환경에서는 고속 라인의 연속 이미지 스트림 처리가 필요한데, 동기 구조는 구조적으로 이 요구를 수용하기 어렵다.

---

### 개선 방향: 업로드-추론 비동기 분리

```
클라이언트
  └─ POST /ai/predict (이미지 업로드)
       └─ MinIO 업로드 → job_id 즉시 반환 (202 Accepted)
            └─ [비동기] AI 서빙 호출 → MySQL 저장
                 └─ job 완료 상태 기록

클라이언트
  └─ GET /ai/status/{job_id}  → { status: "processing" | "done", result: ... }
     또는 WebSocket 구독으로 완료 이벤트 수신
```

**필요 컴포넌트**

| 컴포넌트 | 역할 | 후보 기술 |
|---|---|---|
| Job Queue | 업로드 완료 이벤트 전달 | Redis Streams / RabbitMQ |
| Async Worker | AI 서빙 호출 + DB 저장 | Spring `@Async` / 별도 consumer Pod |
| Status Store | job 완료 상태 관리 | Redis TTL key / MySQL job 테이블 |
| Push 알림 | 결과 전달 | WebSocket (STOMP) / Polling |

---

### 구현 시 고려 사항

**① Spring `@Async` 방식 (단기 적용)**

별도 인프라 추가 없이 Spring ThreadPoolTaskExecutor로 AI 호출 비동기화 가능.  
단, pod 재시작 시 처리 중인 job 유실 위험이 있어 MinIO 업로드 완료 후 DB에 `PENDING` 상태를 먼저 기록해야 한다.

**② Message Queue 방식 (권장)**

Redis Streams 또는 RabbitMQ를 도입하면 job 유실 방지와 재처리(retry)가 보장된다.  
현재 storage 네임스페이스에 MinIO가 이미 있으므로 Redis는 같은 네임스페이스에 StatefulSet으로 추가 배포하는 것이 자연스럽다.

**③ 프론트엔드 연동**

비동기 전환 시 `/analyze` 페이지의 UX를 함께 변경해야 한다.  
업로드 직후 `job_id`를 받아 폴링하거나, WebSocket으로 완료 이벤트를 수신해 결과 카드를 렌더링하는 방식으로 전환이 필요하다.

---

### 기대 효과

| 항목 | 현재 (동기) | 개선 후 (비동기) |
|---|---|---|
| 업로드 응답시간 | 84ms ~ 33s | 즉시 (202 Accepted) |
| 30VU p95 | 9,060ms | 이론상 500ms 이하 |
| MinIO 병목 | SdkClientException 발생 | Queue로 업로드 순서 조절 |
| AI 장애 시 | 즉시 실패 (Circuit Breaker) | Queue에 보관 후 복구 시 재처리 |

</details>

<br>



<details>
<summary><h3>2. AI 서빙 고도화</h3></summary>
<br>

### 현재 모델의 구조적 한계

현재 CNN 분류기는 WM-811K 공개 데이터셋 기반으로 학습되었으며, 아래와 같은 반도체 도메인 특성에서 오는 한계가 있다.

| 한계 항목 | 내용 |
|---|---|
| 입력 해상도 | 26×26 픽셀 — 실제 공정 이미지(수백 픽셀 이상)와 괴리 |
| 파라미터 과다 | Dense 레이어 집중으로 44M 파라미터 (169MB) — 소형 입력 대비 과다 |
| 도메인 갭 | 공개 데이터셋 분포와 실제 팹(fab) 공정 데이터 분포 차이 |
| none 클래스 편향 | 13,489개 샘플 압도로 경계 샘플이 none으로 흡수 |
| 웨이퍼 맵 전용 | 실제 SEM/광학 이미지 입력 불가 |

---

### 모델 개선 방향

**① 아키텍처 경량화**

Dense 중심 구조에서 Global Average Pooling 기반으로 전환하면 파라미터 수를 대폭 줄이면서도 공간 패턴 보존이 가능하다.  
현재 44M 파라미터를 5M 이하로 줄여도 26×26 입력에서는 충분한 표현력을 갖출 수 있다.

**② 클래스 불균형 추가 처리**

현재 AutoEncoder 증강 외에 Focal Loss 또는 클래스 가중치(class_weight) 적용으로 소수 클래스(Donut 1개, Near-full 16개) 학습을 보강해야 한다.  
Donut 1개로 100% 정확도는 통계적으로 의미 없다.

**③ 전처리 파이프라인 일관성**

학습 시 3채널 one-hot encoding과 추론 시 `/255.0` 정규화 방식의 불일치는 accuracy 2% 저하를 유발한다.  
전처리를 단일 파이프라인으로 통일하고 모델 저장 시 `tf.keras.Sequential`에 전처리 레이어를 포함시켜 추론 코드 단순화를 권장한다.

---

### 서빙 프레임워크 전환 검토

현재 FastAPI + TensorFlow Keras 직접 추론 방식은 단일 모델 서빙에는 적합하지만, 모델 수가 늘어나거나 배치 추론이 필요해지면 한계가 생긴다.

**Triton Inference Server 도입 시 이점**

| 항목 | 현재 (FastAPI) | Triton |
|---|---|---|
| 배치 추론 | 미지원 | Dynamic Batching 지원 |
| 모델 버전 관리 | 파일명 수동 관리 | 버전 디렉토리 자동 관리 |
| GPU 지원 | CPU 전용 | GPU/CPU 혼용 가능 |
| 다중 모델 | 코드 수정 필요 | 설정 파일만으로 전환 |

단, 현재 k3s-ai2는 GPU 없는 vCPU4 노드이므로 Triton 도입 효과를 제대로 보려면 GPU 노드 추가가 전제된다.

---

### 모델 버전 관리 체계

현재 MinIO `wafer-model` 버킷에 단일 파일(`wafer_defect_model.h5`)만 존재한다.  
모델 교체 시 롤백 수단이 없어 운영 리스크가 있다.

```
개선 후 MinIO 버킷 구조:
wafer-model/
├── v1/wafer_defect_model.h5   (현재 운영)
├── v2/wafer_defect_model.h5   (신규 후보)
└── current → v1              (심볼릭 또는 메타데이터로 현재 버전 지정)
```

ai-serving의 `MODEL_KEY` 환경변수를 Helm values.yaml에서 관리하면 ArgoCD GitOps로 모델 버전 전환 및 롤백이 가능하다.

</details>

<br>



<details>
<summary><h3>3. 스토리지 가용성 강화</h3></summary>
<br>

### 현재 구조의 위험

현재 MySQL과 MinIO는 k3s-w1 노드의 로컬 경로에 PVC가 바인딩되어 있다.  
`local-path-provisioner` 기반이므로 k3s-w1 노드 장애 시 스토리지 접근이 불가능하다.

```
k3s-w1 장애 시
  └─ MySQL PVC 접근 불가 → 추론 결과 메타데이터 조회 전면 중단
  └─ MinIO PVC 접근 불가 → 웨이퍼 이미지 및 AI 모델 파일 접근 불가
  └─ ai-serving pod 재시작 시 MinIO에서 모델 다운로드 불가 → 추론 전면 불가
```

반도체 검사 시스템 특성상 이미지 데이터와 추론 결과의 유실은 공정 추적성(traceability)에 치명적이다.

---

### MySQL 이중화

**Primary-Replica 구조 도입**

| 항목 | 현재 | 개선 후 |
|---|---|---|
| 구성 | 단일 StatefulSet | Primary 1 + Replica 1 |
| 장애 대응 | 수동 복구 | Replica 자동 승격 |
| 백업 부하 | Primary에서 직접 mysqldump | Replica에서 백업 (Primary 부하 분산) |
| 구현 방법 | - | MySQL Operator 또는 Bitnami MySQL chart (replication 옵션) |

---

### MinIO 분산 모드 전환

현재 단일 Pod MinIO는 데이터 복제가 없어 Pod 장애 시 데이터 접근이 중단된다.

**MinIO 분산 모드 (Distributed Mode)**

- 최소 4개 드라이브 필요 → 현재 단일 노드 환경에서는 4개 PVC로 구성 가능
- Erasure Coding으로 드라이브 일부 장애 시에도 데이터 복구 보장
- 단, 현재 k3s-w1 단일 노드 배치이므로 노드 장애에는 여전히 취약 → 멀티 노드 분산이 근본 해결책

---

### 백업 체계 개선

현재 CronJob 기반 백업은 운영 중이나 아래 항목의 보완이 필요하다.

| 항목 | 현재 | 개선 방향 |
|---|---|---|
| 백업 검증 | 없음 | 복원 테스트 CronJob 추가 |
| 백업 보존 정책 | 무제한 누적 | mc retention 정책으로 30일 자동 삭제 |
| 알림 | 없음 | Job 실패 시 Alertmanager → Slack 연동 |
| Loki 로그 백업 | PVC 없음, 휘발성 | MinIO S3 백엔드 전환으로 영속화 |

</details>

<br>



<details>
<summary><h3>4. 네트워크 및 보안 강화</h3></summary>
<br>

### TLS 인증서 적용

현재 모든 트래픽이 HTTP로 운영 중이다. GitLab Registry, Ingress, 내부 서비스 간 통신 모두 평문이다.

**단계별 TLS 적용 계획**

| 단계 | 대상 | 방법 |
|---|---|---|
| 1단계 | Ingress (외부 트래픽) | cert-manager + Let's Encrypt (도메인 필요) 또는 자체 서명 CA |
| 2단계 | GitLab Registry | gitlab.rb `registry_external_url https://` 전환 |
| 3단계 | 내부 서비스 | mTLS (Istio 또는 Linkerd 도입 시) |

로컬 VM 환경에서는 [mkcert](https://github.com/FiloSottile/mkcert)로 로컬 CA를 생성하고 각 VM의 신뢰 저장소에 등록하는 방식이 현실적이다.

---

### Grafana 인증 강화

현재 Grafana는 `auth.anonymous: Viewer`로 설정되어 있어 URL을 아는 누구나 접근 가능하다.

```yaml
# 현재 (위험)
auth.anonymous:
  enabled: true
  org_role: Viewer

# 개선 후
auth.anonymous:
  enabled: false
auth.generic_oauth:
  enabled: true
  # GitLab OAuth Provider 연동
```

GitLab CE에 OAuth Application을 등록하고 Grafana의 `generic_oauth` 프로바이더로 연동하면 GitLab 계정으로 SSO 로그인이 가능하다. 기존 GitLab 인프라를 재활용하는 구조여서 추가 IdP 불필요.

---

### Secret 관리 완전화

현재 MySQL, MinIO의 Secret은 평문으로 Git에 노출되어 있다 (`CHANGE_ME` 포함).  
backend에 적용된 Sealed Secrets 방식을 전체 서비스로 확장해야 한다.

```bash
# mysql-secret 암호화 적용 예시
kubectl create secret generic mysql-secret \
  --from-literal=MYSQL_ROOT_PASSWORD="<실제값>" \
  --from-literal=MYSQL_PASSWORD="<실제값>" \
  --dry-run=client -o yaml | \
kubeseal --controller-namespace kube-system --format yaml \
  > mysql/templates/secret.yaml
```

| 서비스 | 현재 상태 | 목표 |
|---|---|---|
| backend | ✅ SealedSecret 적용 | 완료 |
| mysql | ❌ 평문 `CHANGE_ME` | SealedSecret 전환 필요 |
| minio | ❌ 평문 | SealedSecret 전환 필요 |
| ai-serving | ⚠️ env 직접 주입 | SealedSecret 전환 권장 |

---

### LoadBalancer + ExternalDNS 전환

현재 NodePort + `/etc/hosts` 수동 관리 방식은 IP 변경 시마다 모든 클라이언트의 hosts 파일을 수정해야 한다.

**개선 방향**

- MetalLB로 온프레미스 LoadBalancer IP 풀 할당
- ExternalDNS + 내부 DNS 서버(CoreDNS 또는 Bind9)로 `*.wafer.local` 자동 레코드 관리
- 클라이언트는 DNS 서버 주소만 설정하면 IP 변경에 자동 대응

</details>

<br>



<details>
<summary><h3>5. 관측 가능성(Observability) 고도화</h3></summary>
<br>

### Alertmanager 연동

현재 Prometheus는 메트릭을 수집하지만 이상 감지 시 알림 수단이 없다.  
대시보드를 직접 확인하지 않으면 장애를 인지할 수 없는 구조다.

**핵심 Alert 규칙 (우선 적용 권장)**

| Alert 이름 | 조건 | 심각도 |
|---|---|---|
| AiServingDown | `up{job="ai-serving-ai-serving"} == 0` 5분 지속 | critical |
| CircuitBreakerOpen | `resilience4j_circuitbreaker_state{state="open"} == 1` | warning |
| HighErrorRate | `rate(http_server_requests_seconds_count{status=~"5.."}[5m]) > 0.05` | warning |
| HPAMaxReplicas | ai-serving replicas == 4 (최대치 도달) | warning |
| MySQLDown | MySQL pod NotReady | critical |
| BackupJobFailed | CronJob 실패 | warning |

**Slack 웹훅 연동**

```yaml
# alertmanager values.yaml
alertmanager:
  enabled: true
  config:
    receivers:
      - name: slack
        slack_configs:
          - channel: '#wafer-alerts'
            api_url: '<SLACK_WEBHOOK_URL>'
```

---

### 분산 추적 (Tracing) 도입

현재 메트릭(Prometheus)과 로그(Loki)는 확보했으나 요청 단위의 분산 추적이 없다.  
`POST /ai/predict` 요청이 backend → ai-serving → MinIO → MySQL을 거치는 전체 레이턴시 분포를 추적하려면 Tracing이 필요하다.

**OpenTelemetry 기반 도입 계획**

| 컴포넌트 | 구현 방법 |
|---|---|
| backend | Spring Boot `opentelemetry-spring-boot-starter` |
| ai-serving | `opentelemetry-instrumentation-fastapi` |
| Collector | OpenTelemetry Collector DaemonSet |
| Backend | Jaeger (Tempo 또는 Grafana Tempo 권장 — 기존 Grafana 재활용) |

---

### Prometheus 장기 보존

현재 Prometheus retention은 7일이다. 반도체 공정 분석에서는 월별/분기별 트렌드가 중요한데, 7일로는 장기 패턴 분석이 불가능하다.

**Thanos Sidecar 또는 VictoriaMetrics 도입**

- Thanos: Prometheus 옆에 Sidecar를 붙여 MinIO(S3 호환)로 장기 메트릭 저장 → 기존 MinIO 인프라 재활용 가능
- VictoriaMetrics: 단일 바이너리, Prometheus 대비 낮은 메모리 사용, Prometheus remote_write 호환

---

### Loki 스토리지 영속화

현재 Loki는 PVC 없이 Pod 로컬 스토리지를 사용하므로 재시작 시 로그가 소실된다.

```yaml
# 개선 후 loki values.yaml
loki-stack:
  loki:
    config:
      storage_config:
        aws:
          s3: "http://accessKey:secretKey@minio.storage.svc.cluster.local:9000/loki-logs"
          s3forcepathstyle: true
        boltdb_shipper:
          active_index_directory: /data/loki/index
          shared_store: s3
    schema_config:
      configs:
        - store: boltdb-shipper
          object_store: aws
```

기존 MinIO의 새 버킷(`loki-logs`)을 백엔드로 사용하면 별도 스토리지 인프라 없이 로그 영속화가 가능하다.

</details>

<br>



<details>
<summary><h3>6. CI/CD 파이프라인 개선</h3></summary>
<br>

### ArgoCD Webhook 등록

현재 ArgoCD는 3분 polling 방식으로 Git 변경을 감지한다. `git push` 후 최대 3분의 배포 지연이 발생한다.

GitLab → ArgoCD Webhook을 등록하면 push 즉시 sync가 트리거되어 지연이 수초 이내로 줄어든다.

```
GitLab → Settings → Webhooks
URL: http://192.168.0.57:<argocd-server-nodeport>/api/webhook
Secret Token: ArgoCD 설정의 webhook.github.secret 값
```

---

### 멀티 환경 values 분리

현재 단일 `values.yaml`만 존재한다. 개발/운영 환경 분리 시 아래 구조로 전환을 권장한다.

```
kim-minji-helm/backend/
├── values.yaml          # 공통 기본값
├── values-dev.yaml      # develop 브랜치용 (replicas 1, resources 최소)
└── values-prod.yaml     # main 브랜치용 (replicas 2, resources 권장)
```

---

### 이미지 보안 스캔

현재 CI 파이프라인에 이미지 취약점 스캔이 없다. kaniko 빌드 후 Trivy 스캔 단계를 추가하면 알려진 CVE가 포함된 이미지가 Registry에 push되는 것을 사전 차단할 수 있다.

```yaml
# .gitlab-ci.yml 추가 단계
trivy-scan:
  stage: scan
  image: aquasec/trivy:latest
  script:
    - trivy image --exit-code 1 --severity HIGH,CRITICAL
        $IMAGE_NAME:$IMAGE_TAG
  allow_failure: false
  only:
    - main
```

---

### GitLab Runner 개선

현재 `concurrent = 1`로 동시 Job이 1개로 제한되어 있다. frontend/backend/ai-serving이 동시에 push되면 순차 처리로 배포 지연이 발생한다.

```toml
# /etc/gitlab-runner/config.toml
concurrent = 3  # 동시 Job 3개 허용
```

k3s-w1의 리소스(vCPU4, RAM 12G)를 감안하면 3개 동시 빌드는 충분히 수용 가능하다.

</details>

<br>



<details>
<summary><h3>7. 반도체 도메인 특화 개선</h3></summary>
<br>

### 웨이퍼 맵 시각화

현재 프론트엔드는 추론 결과를 텍스트 레이블(`Edge-Ring`, `Center` 등)과 confidence 바로만 표시한다.  
실제 공정 엔지니어가 결과를 검토하려면 웨이퍼 맵 패턴을 시각적으로 확인할 수 있어야 한다.

**Canvas 기반 웨이퍼 맵 렌더러 구현**

```
26×26 픽셀 배열 수신
  └─ Canvas 2D API로 격자 렌더링
       ├─ 픽셀값 0 (배경): 회색
       ├─ 픽셀값 1 (정상 다이): 초록
       └─ 픽셀값 2 (결함 다이): 빨강
            └─ 결함 클러스터 패턴 시각적 확인 가능
```

이 기능은 도메인 완성도 측면에서 가장 임팩트가 크다. 텍스트 레이블만으로는 `Edge-Ring`(링 모양)과 `Scratch`(선형)의 차이를 직관적으로 확인하기 어렵다.

---

### 추론 결과 피드백 루프

현재 AI 추론 결과에 대한 사용자 피드백(정오 표시) 기능이 없다. 공정 엔지니어가 잘못된 분류를 발견해도 시스템에 반영할 수단이 없는 구조다.

**Active Learning 파이프라인 설계**

```
공정 엔지니어 피드백
  └─ /wafer/records/{id}/feedback (POST: { correct_label })
       └─ MySQL feedback 컬럼 업데이트
            └─ 정기 배치로 피드백 데이터 집계
                 └─ 재학습 데이터셋 구성
                      └─ 모델 재학습 → MinIO 새 버전 업로드 → 자동 반영
```

---

### 결함 패턴 연계 분석 기능

현재 `GET /wafer/stats/defect-distribution`은 단순 건수/비율만 제공한다.  
반도체 공정에서는 **시간대별 결함 패턴 변화**가 장비 이상의 신호다.

**예시: Edge-Ring 패턴이 특정 시간대에 집중 발생 → 식각 챔버 정비 신호**

추가 API 제안:

```
GET /wafer/stats/defect-trend?prediction=Edge-Ring&interval=1h&days=7
  → 시간대별 특정 결함 발생 빈도 시계열 반환
  → Grafana 대시보드 또는 Analytics 페이지에 시각화
```

</details>

<br>



<details>
<summary><h3>8. 인프라 확장 및 프로덕션 전환</h3></summary>
<br>

### 현재 인프라 구조

| 노드 | 역할 | 주요 워크로드 |
|---|---|---|
| k3s-cp1 (8G) | Control Plane + GitOps | API Server, ArgoCD, Nginx Ingress |
| k3s-w1 (12G) | 앱 + 스토리지 + CI/CD | frontend, backend, MySQL, MinIO, GitLab |
| k3s-ai2 (8G) | AI 전용 | ai-serving, HPA (max 4) |

k3s-w1은 너무 많은 역할을 담당하고 있어 GitLab의 메모리 소비(약 3~4G)가 다른 서비스와 경쟁하는 구조다.

---

### 프로덕션 전환 시 권장 노드 구성

| 노드 | 역할 | 변경 이유 |
|---|---|---|
| cp1 | Control Plane 전용 | Worker 워크로드 분리 |
| w1 | 앱 서비스 (frontend, backend) | 스토리지 분리 |
| w2 (신규) | 스토리지 (MySQL, MinIO) | I/O 격리, PVC 노드 고정 |
| w3 (신규) | Monitoring + GitLab | 리소스 경쟁 제거 |
| ai1 | AI 서빙 | 현재와 동일 |

---

### 주요 프로덕션 전환 체크리스트

**스토리지**
- [ ] MySQL Primary-Replica 이중화
- [ ] MinIO 분산 모드 4드라이브 이상
- [ ] 백업 복원 테스트 자동화
- [ ] Loki MinIO 백엔드 전환

**보안**
- [ ] Ingress TLS 인증서 적용
- [ ] Grafana OAuth 인증 (GitLab SSO)
- [ ] mysql-secret / minio-secret SealedSecret 전환
- [ ] NetworkPolicy 전 네임스페이스 적용 완료 검증

**가용성**
- [ ] ArgoCD HA 구성 (현재 단일 Pod)
- [ ] CoreDNS 2 replica 이상
- [ ] PDB(PodDisruptionBudget) 적용

**관측성**
- [ ] Alertmanager + Slack 알림
- [ ] Prometheus 장기 보존 (Thanos or VictoriaMetrics)
- [ ] 분산 추적 (OpenTelemetry + Jaeger/Tempo)

**CI/CD**
- [ ] ArgoCD Webhook 등록
- [ ] 이미지 취약점 스캔 (Trivy)
- [ ] GitLab Runner concurrent 상향

</details>

<br>



<details>
<summary><h3>9. 개선 우선순위 로드맵</h3></summary>
<br>

### 우선순위 매트릭스

| 항목 | 영향도 | 구현 난이도 | 우선순위 |
|---|---|---|---|
| 비동기 처리 도입 | 높음 (p95 개선, 처리량 증가) | 중간 | **1순위** |
| mysql/minio SealedSecret 전환 | 높음 (보안) | 낮음 | **1순위** |
| Alertmanager + Slack | 높음 (운영 가시성) | 낮음 | **1순위** |
| ArgoCD Webhook | 중간 (배포 지연 개선) | 낮음 | **2순위** |
| Loki MinIO 백엔드 | 중간 (로그 영속화) | 낮음 | **2순위** |
| 웨이퍼 맵 시각화 | 높음 (도메인 완성도) | 중간 | **2순위** |
| TLS 적용 | 높음 (보안) | 중간 | **2순위** |
| MySQL 이중화 | 높음 (가용성) | 높음 | **3순위** |
| Trivy 이미지 스캔 | 중간 (보안) | 낮음 | **2순위** |
| 분산 추적 (OpenTelemetry) | 중간 (관측성) | 높음 | **3순위** |
| Triton Inference Server | 중간 (AI 서빙 성능) | 높음 | **3순위** |
| 피드백 루프 / Active Learning | 높음 (도메인 특화) | 높음 | **장기** |

---

### 단기 (1~2주)

- `mysql-secret`, `minio-secret` SealedSecret 전환 — 보안 리스크 즉시 해소
- Alertmanager 활성화 + Slack 웹훅 연동 — 장애 무인 감지
- ArgoCD Webhook 등록 — 배포 지연 해소
- Loki PVC 또는 MinIO 백엔드 전환 — 로그 소실 방지

### 중기 (1개월)

- 비동기 처리 도입 (Spring `@Async` 방식으로 1차 적용)
- 웨이퍼 맵 Canvas 시각화
- Trivy CI 스캔 추가
- Ingress TLS 적용

### 장기 (3개월 이상)

- Message Queue 기반 완전 비동기 아키텍처
- MySQL Primary-Replica 이중화
- 피드백 루프 및 Active Learning 파이프라인
- OpenTelemetry 분산 추적
- Triton Inference Server + GPU 노드 검토

</details>




<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [성능 개선 기록](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Performance-Optimization-Records) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [향후 개선 계획](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Future-Work-&-Strategic-Roadmap) |
