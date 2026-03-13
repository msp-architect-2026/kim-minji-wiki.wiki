
> MacBook Pro M5 위에 UTM 하이퍼바이저 기반 k3s 3-노드 클러스터를 직접 구축하고,  
> 반도체 웨이퍼 결함 자동 분류 AI 서비스를 GitOps 방식으로 배포·운영한 프로젝트의 회고 문서.


<details>
<summary><h3>1. 프로젝트 개요</h3></summary>
<br>

### 목적

WM-811K 웨이퍼 맵 데이터셋을 활용해 반도체 웨이퍼 결함 유형(9-class)을 CNN으로 자동 분류하는 AI 서비스를 구축하고, 이를 온프레미스 Kubernetes 환경 위에서 GitOps 방식으로 운영하는 End-to-End 파이프라인을 구현한다.

---

### 시스템 구성 요약

| 계층 | 기술 스택 |
|---|---|
| AI 모델 | CNN (Keras/TensorFlow), WM-811K 데이터셋, AutoEncoder 기반 증강 |
| AI 서빙 | FastAPI, prometheus_fastapi_instrumentator |
| 백엔드 | Spring Boot 3, Resilience4j Circuit Breaker, Micrometer |
| 프론트엔드 | React (Vite), Recharts |
| 스토리지 | MySQL 8.0 (StatefulSet), MinIO (Object Storage) |
| 인프라 | k3s v1.34.5, Calico CNI, Nginx Ingress |
| GitOps | GitLab CE (Docker), ArgoCD, Helm, kaniko |
| 모니터링 | Prometheus, Grafana, Loki, Promtail |
| 보안 | Sealed Secrets, Calico NetworkPolicy |

---

### 도메인 배경 — 반도체 웨이퍼 결함 분류

웨이퍼 맵(Wafer Map)은 반도체 제조 공정에서 웨이퍼 상의 Die 불량 위치를 2D 격자로 표현한 데이터다. 결함 패턴의 공간적 분포(Center, Edge-Ring, Scratch 등)는 공정 이상의 원인을 역추적하는 핵심 단서가 된다.

| 결함 유형 | 주요 원인 (공정 관점) |
|---|---|
| Center | CMP 압력 불균일, 스핀 코팅 두께 편차 |
| Edge-Ring | 웨이퍼 에지 가스 플로우 불균일, 온도 구배 |
| Edge-Loc | 로컬 에지 파티클, 척(Chuck) 접촉 불량 |
| Scratch | 핸들링 장비 접촉, 세정 브러시 이상 |
| Random | 파티클 오염, 포토마스크 결함 |
| Loc | 국소 공정 챔버 이상, 마스크 얼라인먼트 오류 |
| Donut | 스핀 코팅 불균일, 베이크 온도 편차 |
| Near-full | 대면적 파티클, 웨이퍼 표면 오염 |
| none | 정상 다이 분포 |

> **이 프로젝트의 모델은 실제 웨이퍼 이미지가 아닌 공개 WM-811K 웨이퍼 맵 패턴 데이터를 학습한 분류기다.**  
> 실제 FAB 환경의 결함 이미지(SEM, Optical) 분류와는 입력 도메인이 다르다.  
> 실환경 적용을 위해서는 실제 공정 데이터 기반의 전이학습(Transfer Learning) 또는 재학습이 필요하다.

</details>



<details>
<summary><h3>2. 인프라 아키텍처 회고</h3></summary>
<br>

### 최종 노드 구성

| Node | IP | 역할 | vCPU | RAM | 주요 워크로드 |
|---|---|---|---|---|---|
| k3s-cp1 | 192.168.0.57 | Control Plane | 4 | 8G | ArgoCD, Nginx Ingress |
| k3s-w1 | 192.168.0.157 | Worker (앱 + 스토리지) | 4 | 12G | frontend, backend, MySQL, MinIO, GitLab CE (Docker) |
| k3s-ai2 | 192.168.0.240 | Worker (AI 전용) | 4 | 8G | ai-serving, HPA |

---

### 노드 분리 설계 근거

**k3s-w1에 RAM 12G를 배정한 이유**

GitLab CE가 최소 4~6G RAM을 단독으로 소모하는 헤비 워크로드다. 동시에 MySQL, MinIO, backend, frontend가 함께 기동하므로 RAM이 가장 큰 노드에 집중 배치했다.

**k3s-ai2를 AI 전용으로 격리한 이유**

AI 추론 시 CPU burst(최대 1.5 core)와 메모리 증가(최대 1.25 GiB)가 다른 서비스에 영향을 주지 않도록 `nodeSelector: kubernetes.io/hostname: k3s-ai2`로 전용 노드에 고정했다. HPA 스케일아웃 시에도 추가 Pod가 k3s-ai2에만 배치되어 다른 서비스 안정성이 보장된다.

---

### 네트워크 설계

| 대역 | CIDR | 비고 |
|---|---|---|
| Node Network | 192.168.0.0/24 | VM 고정 IP |
| Pod Network | 10.42.0.0/16 | Node 대역과 완전 분리 |
| Service Network | 10.43.0.0/16 | ClusterIP 대역 |

> **핵심 교훈**: 초기 설계에서 Pod CIDR(`192.168.0.0/16`)과 Node CIDR(`192.168.45.0/24`)이 같은 사설 대역에 겹쳐 클러스터 전체 통신이 마비됐다. Calico가 Node IP를 Pod 내부 주소로 오인해 VXLAN overlay로 라우팅을 시도했기 때문이다. **클러스터 구축 전 Node / Pod / Service 세 대역을 반드시 다른 CIDR로 분리해야 한다.** 사후 변경은 전체 재구축을 수반한다.

---

### CNI 선택 — Calico (VXLAN 모드)

기본 Flannel 대신 Calico를 선택한 이유는 **NetworkPolicy 기반 네임스페이스 간 접근 제어** 구현 때문이다. Flannel은 NetworkPolicy를 직접 구현하지 않는다.

VXLAN 모드를 선택한 이유는 UTM 가상 네트워크에서 BGP 라우팅이 불안정하기 때문이다. VXLAN은 노드 간 Pod 통신을 L2 터널로 encapsulation해 하이퍼바이저 네트워크 제약을 우회한다.

---

### NetworkPolicy 설계

| 대상 | 허용 인바운드 |
|---|---|
| frontend | ingress-nginx |
| backend | ingress-nginx, frontend, monitoring (Prometheus) |
| ai-serving | ingress-nginx, backend, monitoring (Prometheus) |
| mysql | backend, storage 네임스페이스 (백업 CronJob) |
| minio | backend, ai-serving, storage 네임스페이스 (백업 CronJob) |

---

### 주요 트러블슈팅 요약

| 번호 | 증상 | 원인 | 해결 |
|---|---|---|---|
| #180/#182 | 클러스터 전체 통신 마비 | Pod CIDR ↔ Node CIDR 대역 충돌 | Pod CIDR을 10.42.0.0/16으로 변경, 전면 재구축 |
| #191/#190 | ai-serving CrashLoopBackOff, probe timeout | k3s-ai2만 iptables-nft, 타 노드는 iptables-legacy | ai2 노드 제거 후 iptables-legacy 고정, 재조인 |
| #185 | 클러스터 DNS 전체 장애 | CoreDNS가 k3s-ai2에 스케줄링됨 | CoreDNS nodeSelector를 k3s-cp1으로 고정 |

</details>



<details>
<summary><h3>3. AI 모델 회고</h3></summary>
<br>

### 모델 파이프라인 요약

```
WM-811K Dataset
→ 26×26 Wafer Map 선별
→ 픽셀값(0,1,2) 3채널 one-hot encoding
→ AutoEncoder 학습 → latent noise → synthetic 증강
→ CNN 9-class 분류기 학습 (3-Fold CV)
→ Accuracy 99%, Macro F1 0.97
```

---

### 전처리 설계 — one-hot encoding의 의미

단순 grayscale→RGB 복사가 아닌 **도메인 의미가 있는 채널 변환**이다.

| 픽셀값 | 의미 | 채널 할당 |
|---|---|---|
| 0 | 배경 (wafer 외부) | ch0 |
| 1 | 정상 Die | ch1 |
| 2 | 결함 Die | ch2 |

이 구조 덕분에 CNN이 정상/결함 Die의 공간 분포 패턴을 채널별로 독립적으로 학습할 수 있다. 추론 시 `/255.0` 정규화 방식으로 변환하면 Accuracy가 약 2% 하락한다. **반드시 학습 시와 동일한 one-hot encoding 전처리를 사용해야 한다.**

---

### 증강 전략 — AutoEncoder 기반 생성형 증강

일반 flip/rotate 증강 대신 AutoEncoder를 사용한 이유는 웨이퍼 맵의 결함 패턴이 방향에 종속적이기 때문이다. Edge-Ring은 회전에 불변이지만, Scratch는 방향이 공정 이상 방향과 대응되므로 무작위 회전 증강이 오히려 노이즈가 될 수 있다. Latent space에 가우시안 노이즈를 주입해 원본 패턴 구조를 유지하면서 소수 클래스를 증강했다.

---

### 성능 평가

| 항목 | 값 |
|---|---|
| Accuracy | 99% |
| Macro avg F1 | 0.97 |
| Weighted avg F1 | 0.99 |
| 평가 샘플 수 | 14,366 |

---

### 모델 한계 (시니어 관점)

**1. 파라미터 과다 문제**

총 파라미터 44,453,259개 중 Dense 레이어가 대부분을 차지한다. 26×26 입력 대비 44M 파라미터는 심각한 과잉설계다. `Flatten → Dense(512)` 대신 GlobalAveragePooling 또는 적극적인 Pooling 도입으로 파라미터를 1/10 수준으로 줄이고 과적합 위험도 낮출 수 있다.

**2. Pooling 미사용 전략의 한계**

26×26 소형 입력에서 Pooling 생략은 위치 정보 보존 측면에서 타당하지만, 연산량과 메모리 효율이 떨어진다. MobileNetV2 등 경량 구조로 대체하면 모델 크기를 169MB → 10MB 수준으로 줄일 수 있어 Cold Start 문제도 동시에 완화된다.

**3. none 클래스 불균형**

none 클래스 13,489개 vs 결함 클래스 877개 — 15:1 비율의 극심한 불균형이다. 현재 증강으로 완화했으나 실제 공정 데이터에서는 none 비율이 더 높고 결함 분포도 다르다. Focal Loss 또는 클래스 가중치 적용이 필요하다.

**4. 실환경 적용 불가 문제**

이 모델은 **공개 웨이퍼 맵 패턴 데이터셋 기반**이다. 실제 FAB의 SEM·Optical 이미지와는 입력 도메인이 완전히 다르다. 실환경 적용을 위해서는 실제 공정 데이터 수집 → Fine-tuning 또는 전이학습 파이프라인 구축이 선행되어야 한다.

</details>



<details>
<summary><h3>4. 소프트웨어 아키텍처 회고</h3></summary>
<br>

### 요청 처리 흐름

```
브라우저
→ POST /ai/predict (multipart/form-data)
→ Backend (Spring Boot)
   1. 파일 유효성 검사 (ImageFileValidator)
   2. MinIO 업로드 → objectKey
   3. AI 서빙 호출 (Circuit Breaker 래핑) → prediction, confidence
   4. MySQL 저장 → id
   5. {id, prediction, confidence} 응답
→ 프론트 결과 카드 표시
```

---

### Circuit Breaker (Resilience4j) 설계

AI 서빙 타임아웃 시 백엔드가 60초까지 대기하다 강제 실패하는 문제를 해결하기 위해 Resilience4j를 도입했다.

| 설정 | 값 | 근거 |
|---|---|---|
| sliding-window-size | 10 | 최근 10건 기준 실패율 판단 |
| failure-rate-threshold | 50% | 절반 이상 실패 시 OPEN |
| wait-duration-in-open-state | 30s | 복구 대기 시간 |
| timeout-duration | 10s | 기존 60s에서 단축 |
| permitted-calls-in-half-open | 3 | 복구 확인용 테스트 요청 수 |

**장애 시 상태 전환 로그 (검증 결과)**

```
09:35:40 - CLOSED → OPEN   (실패율 50% 초과)
09:35:44 - OPEN 상태 요청 즉시 차단
09:36:10 - OPEN → HALF_OPEN (30초 후 자동 전환)
복구 후 추론 성공 → CLOSED 전환
```

---

### Cold Start 문제 및 Readiness Probe 강화

**문제**: ai-serving이 모델(533MB)을 이미지에 포함하지 않고 런타임에 MinIO에서 다운로드(Lazy Loading)하는 구조상, pod 기동 직후 `/health`가 200을 반환해 트래픽이 유입되면 첫 요청에서 10초 지연이 발생했다.

**해결**:
- FastAPI `lifespan`으로 startup 시 모델 미리 로딩
- `model_ready` 플래그 — 로딩 완료 전 `/health` 503 반환
- Readiness Probe `failureThreshold: 12` (최대 2분 대기 허용)

**결과**: pod 기동 → Ready 전환까지 약 79초. 모델 로딩 완료 후에만 트래픽 수신 보장.

---

### 아키텍처 핵심 한계 — 동기 처리 구조

현재 `/ai/predict` 요청은 아래 단계가 **전부 동기(Synchronous)**로 직렬 처리된다.

```
HTTP 요청 수신
→ 파일 검증 (동기)
→ MinIO 업로드 (동기, 네트워크 I/O)
→ AI 서빙 호출 (동기, 네트워크 I/O + 추론 연산)
→ MySQL 저장 (동기, DB I/O)
→ HTTP 응답 반환
```

30VU 부하테스트에서 평균 응답시간 2,290ms, p95 9,060ms로 SLA 미달의 근본 원인이 이 구조다. 개선 방안은 섹션 6 참고.

</details>



<details>
<summary><h3>5. GitOps 파이프라인 회고</h3></summary>
<br>

### 전체 CI/CD 흐름

```
개발자 git push (GitLab)
→ GitLab CI 트리거
→ kaniko ARM64 이미지 빌드 (Docker-in-Docker 없이)
→ GitLab Registry (gitlab.local:5050) push (SHA 태그 + latest)
→ update-helm.sh: kim-minji-helm values.yaml 태그 자동 업데이트
→ ArgoCD 3분 polling → 변경 감지
→ Helm chart 렌더링 → k3s 배포
```

---

### 브랜치 전략

| 브랜치 | 동작 |
|---|---|
| develop | build 단계만 (이미지 빌드 + push, 배포 없음) |
| main | build + update-helm (실제 클러스터 배포까지) |

---

### GitLab CE 온프레미스 운영 구조

GitLab CE를 k3s-w1에서 Docker로 운영한 이유는 **k3s 클러스터 외부에 독립된 CI/CD 서버를 두어 클러스터 장애 시에도 소스 관리가 가능**하게 하기 위함이다.

```
k3s-w1 (192.168.0.157)
└─ Docker: gitlab 컨테이너 (172.18.0.2)
   ├─ 8929 → HTTP git
   └─ 5050 → Registry

iptables DNAT:
192.168.0.157:80   → 172.18.0.2:80
192.168.0.157:5050 → 172.18.0.2:5050
```

CoreDNS custom ConfigMap으로 클러스터 내부에서 `gitlab.local → 192.168.0.157`을 해석해 gitlab-runner와 ArgoCD가 GitLab에 접근한다.

---

### ArgoCD syncPolicy 차이

| 대상 | prune | selfHeal | 이유 |
|---|---|---|---|
| backend, frontend, ai-serving, mysql, minio | ❌ | ❌ | auto-sync만 — Git push 시 자동 배포하되 수동 변경은 허용 |
| ingress, monitoring, backup, loki, network-policy | ✅ | ✅ | 인프라 설정은 Git 상태를 엄격하게 강제 |

---

### Sealed Secrets — GitOps 환경 시크릿 관리

Git에 평문 credentials를 저장하는 문제를 해결하기 위해 Sealed Secrets controller를 도입했다. `kubeseal`로 암호화된 SealedSecret만 Git에 저장되며, 클러스터 내 controller가 복호화해 실제 Secret을 생성한다.

암호화 대상: `SPRING_DATASOURCE_URL/USERNAME/PASSWORD`, `MINIO_ENDPOINT/ACCESS_KEY/SECRET_KEY/BUCKET`

</details>



<details>
<summary><h3>6. 부하테스트 회고 및 개선 플랜</h3></summary>
<br>

### 부하테스트 결과 요약

| 항목 | 베이스라인 (10VU) | 혼합 10VU | HPA 30VU |
|---|---|---|---|
| 성공률 | **100%** ✅ | 99.5% ✅ | 96.6% ❌ |
| 평균 응답시간 | **84ms** ✅ | 338ms ❌ | 2,290ms ❌ |
| p95 | **168ms** ✅ | 284ms ✅ | 9,060ms ❌ |
| 에러율 | **0%** ✅ | 0.5% ✅ | 3.4% → 0.82% (CB+Readiness 후) ✅ |
| ai-serving pod 수 | 1 | 1 | 최대 4 |
| ai-serving 메모리 피크 | 442 MiB | 1.25 GiB | 1.75 GiB |

---

### SLA 달성 여부

| 단계 | p95 500ms | 평균 200ms | 에러율 1% | 가용성 99% | 종합 |
|---|---|---|---|---|---|
| 베이스라인 | ✅ | ✅ | ✅ | ✅ | **전체 달성** |
| 혼합 10VU | ✅ | ❌ | ✅ | ✅ | **부분 달성** |
| HPA 30VU | ❌ | ❌ | ✅ (CB+Readiness 후) | ✅ | **부분 달성** |

---

### Circuit Breaker + Readiness Probe 개선 효과

| 항목 | 구현 전 | CB 구현 후 | CB+Readiness 후 |
|---|---|---|---|
| 에러율 | 3.4% | 20.88%* | **0.82%** |
| 최대 응답시간 | 60s | 60s | **12.22s** |
| 에러 지속 패턴 | 길게 지속 | 길게 지속 | 단일 피크 후 즉시 수렴 |

> *CB 단독 시 에러율 증가는 타임아웃 60s→10s 단축으로 빠른 실패 처리가 늘어난 측정 방식 차이. 실질적 안정성은 향상.

---

### p95 미개선 원인 분석

30VU 고부하 시 HPA가 1→4 pod로 스케일아웃 되는 과정에서 새 pod 4개가 **동시에** MinIO에서 533MB 모델을 다운로드한다. 이 Cold Start 구간(약 4분)에 기존 1개 pod가 전체 부하를 혼자 처리하면서 p95가 9,060ms까지 급등한다. 이는 구조적 문제로 비동기 처리 도입 없이는 해결이 어렵다.

---

### 잔존 병목 — MinIO 동시 접근

30VU 동시 요청에서 `SdkClientException` 발생. 이미지 업로드(MinIO)와 AI 추론이 동기적으로 직렬 처리되는 구조상, 업로드가 지연되면 추론 시작 자체가 늦어지는 연쇄 지연이 발생한다.

</details>



<details>
<summary><h3>7. 비동기 처리 개선 플랜 (미구현)</h3></summary>
<br>

### 현재 구조의 문제

```
HTTP 요청
→ [동기] MinIO 업로드 (네트워크 I/O, 수백 ms)
→ [동기] AI 서빙 호출 (네트워크 I/O + 추론, 84~338ms)
→ [동기] MySQL 저장 (DB I/O)
→ HTTP 응답 (전체 합산 시간)
```

모든 I/O가 직렬로 처리되어 한 단계가 지연되면 전체 응답시간이 선형으로 증가한다. 30VU에서 p95 9,060ms로 폭발하는 근본 원인이다.

---

### 목표 구조 — 비동기 분리

```
HTTP 요청
→ [동기] 파일 유효성 검사
→ [동기] MinIO 업로드
→ [비동기] 작업 큐에 {bucket, objectKey} enqueue
→ HTTP 즉시 응답: { jobId: "xxx", status: "PENDING" }

[백그라운드 워커]
→ 큐에서 작업 dequeue
→ AI 서빙 호출 → prediction, confidence
→ MySQL 저장
→ 결과 상태 업데이트 (DONE / FAILED)

[프론트엔드]
→ GET /ai/result/{jobId} 폴링
   또는 WebSocket으로 완료 알림 수신
```

---

### 기술 구현 방안

**방안 A — Spring @Async + 인메모리 큐 (최소 변경)**

| 항목 | 내용 |
|---|---|
| 구현 난이도 | 낮음 |
| 추가 인프라 | 없음 |
| 한계 | pod 재시작 시 처리 중 작업 소실, 스케일아웃 시 상태 공유 불가 |

```java
// AiAnalysisService
@Async("aiTaskExecutor")
public CompletableFuture<AiResultDto> analyzeAsync(String bucket, String objectKey) {
    // AI 서빙 호출 (Circuit Breaker 래핑 유지)
    // MySQL 저장
    // 결과 반환
}
```

**방안 B — Redis Pub/Sub + Spring @Async (권장)**

| 항목 | 내용 |
|---|---|
| 구현 난이도 | 중간 |
| 추가 인프라 | Redis (storage 네임스페이스, StatefulSet) |
| 장점 | 작업 상태 영속, HPA 스케일아웃 시 상태 공유, 재시도 가능 |

```
POST /ai/predict
→ MinIO 업로드
→ Redis에 job:{jobId} = { status: PENDING, bucket, objectKey } 저장
→ Redis 채널에 {jobId} publish
→ 즉시 { jobId } 반환

[Spring @EventListener / Redis Subscriber]
→ jobId 수신
→ AI 서빙 호출 (CB 래핑)
→ Redis job:{jobId} = { status: DONE, prediction, confidence } 업데이트
→ MySQL 저장

GET /ai/result/{jobId}
→ Redis에서 상태 조회 → 응답
```

**방안 C — Kafka (프로덕션 스케일)**

| 항목 | 내용 |
|---|---|
| 구현 난이도 | 높음 |
| 추가 인프라 | Kafka + Zookeeper (또는 KRaft) |
| 장점 | 메시지 내구성, 소비자 그룹 스케일아웃, 재처리 가능 |
| 한계 | 로컬 VM 3노드 환경에서는 리소스 과잉 |

---

### 기대 효과

| 항목 | 현재 (동기) | 비동기 도입 후 |
|---|---|---|
| HTTP 응답시간 | 전체 처리 완료까지 대기 (평균 338ms, 최대 33s) | MinIO 업로드 완료까지만 대기 (예상 ~100ms) |
| 30VU p95 | 9,060ms | 예상 500ms 이하 |
| MinIO 동시 접근 병목 | AI 추론과 결합되어 누적 지연 | 업로드와 추론 분리로 독립 처리 |
| pod 재시작 내구성 | 처리 중 작업 즉시 실패 | 방안 B/C는 재시작 후 재처리 가능 |

---

### 미구현 이유

시간 제약으로 인해 이번 프로젝트 범위에서는 구현하지 못했다. 프론트엔드 폴링 또는 WebSocket 연동, 작업 상태 관리 API 추가, Redis 인프라 구성 등 변경 범위가 크다. 우선순위상 Circuit Breaker + Readiness Probe 강화로 에러율 SLA는 달성했으므로 비동기 도입은 다음 단계 과제로 남긴다.

</details>



<details>
<summary><h3>8. 모니터링 · 로깅 회고</h3></summary>
<br>

### 모니터링 스택 구성

| 컴포넌트 | 역할 | 수집 주기 |
|---|---|---|
| Prometheus | 메트릭 수집 | 30s interval |
| Grafana | 대시보드 시각화 | - |
| node-exporter | VM 레벨 메트릭 (CPU, 메모리, 디스크) | - |
| kube-state-metrics | Pod/Deployment 상태 | - |
| Loki | 로그 저장 | - |
| Promtail | 각 노드 로그 수집 (DaemonSet) | - |

---

### 메트릭 수집 엔드포인트

| 서비스 | 엔드포인트 | 라이브러리 |
|---|---|---|
| backend | `/actuator/prometheus` | Spring Boot Actuator + Micrometer |
| ai-serving | `/metrics` | prometheus_fastapi_instrumentator |

---

### Grafana 대시보드 구성

| 대시보드 | 주요 패널 |
|---|---|
| 클러스터 리소스 | CPU/메모리 Utilisation, Pod 상태 |
| Backend 앱 메트릭 | 요청 처리율, 평균 응답시간, 에러율 (5xx) |
| AI 추론 메트릭 | 요청 처리율, 평균 응답시간 |
| 로그 대시보드 | ai-serving 로그, backend 로그 (LogQL) |

---

### 대시보드 GitOps 관리

Grafana 대시보드를 `values.yaml`의 `dashboards.default` 섹션에 JSON으로 선언해 Git으로 관리한다. Grafana pod 재시작 시에도 대시보드가 자동 복원된다.

---

### 로깅 한계

| 항목 | 현재 상태 | 개선 방향 |
|---|---|---|
| Loki 스토리지 | PVC 없음 — pod 재시작 시 로그 소실 | MinIO 백엔드 연동 (`s3` 타입) |
| retention | 미설정 — 스토리지 무제한 증가 가능 | `retention_period: 168h` (7일) 설정 |
| DataSource uid | 클러스터별 하드코딩 | 고정값 명시로 이식성 확보 |

</details>



<details>
<summary><h3>9. 프로덕션 전환 플랜 및 예상 비용</h3></summary>
<br>

### 현재 환경의 구조적 한계

현재 시스템은 **MacBook Pro M5 위에서 UTM 하이퍼바이저로 구동되는 로컬 VM 3노드** 환경이다. 단일 호스트 장애 시 전체 서비스가 중단되며, 외부 접근은 `/etc/hosts` 수동 관리에 의존한다. 프로덕션 전환을 위한 주요 개선 항목을 정리한다.

---

### 개선 우선순위 로드맵

| 우선순위 | 항목 | 현재 상태 | 목표 상태 |
|---|---|---|---|
| P0 | 고가용성 — MySQL | 단일 StatefulSet | Primary-Replica 이중화 |
| P0 | 고가용성 — MinIO | 단일 Pod | 분산 모드 (4 pod, Erasure Coding) |
| P1 | 비동기 처리 | 동기 직렬 | Redis 기반 작업 큐 분리 |
| P1 | TLS 인증서 | HTTP (미적용) | cert-manager + Let's Encrypt |
| P1 | Ingress 타입 | NodePort + /etc/hosts | LoadBalancer + ExternalDNS |
| P2 | Grafana 인증 | Anonymous Viewer 허용 | OAuth2 / LDAP 연동 |
| P2 | AI 서빙 프레임워크 | FastAPI + Keras | Triton Inference Server 검토 |
| P2 | 모델 버전 관리 | MinIO 단일 파일 교체 | MLflow Model Registry |
| P3 | Loki 스토리지 | Pod 로컬 (휘발) | MinIO S3 백엔드 연동 |
| P3 | 로그 알럿 | 미구성 | ERROR 급증 시 Grafana Alert |

---

### AWS 클라우드 전환 시 예상 비용 (월 기준, ap-northeast-2 서울 리전)

> 현재 온프레미스 3노드 구성을 AWS EKS 기준으로 환산한 참고 비용이다.  
> 실제 요금은 Reserved Instance, Savings Plans, 데이터 전송량에 따라 달라진다.

**EKS 클러스터 구성안 (소규모 프로덕션)**

| 구성 요소 | 스펙 | 월 비용 (USD) |
|---|---|---|
| EKS Control Plane | 관리형 | $72.0 |
| k3s-cp1 대응 (ArgoCD + Ingress) | t3.large (2vCPU, 8G) On-Demand | ~$60.7 |
| k3s-w1 대응 (앱 + 스토리지) | m5.xlarge (4vCPU, 16G) On-Demand | ~$139.5 |
| k3s-ai2 대응 (AI 전용) | m5.xlarge (4vCPU, 16G) On-Demand | ~$139.5 |
| RDS MySQL 8.0 (MySQL 대체) | db.t3.medium Multi-AZ | ~$49.6 |
| S3 (MinIO 대체) | 100GB 스토리지 + 요청 | ~$3.0 |
| ALB (Nginx Ingress 대체) | LCU 기준 | ~$20.0 |
| **합계 (On-Demand)** | | **~$484 / 월** |

**비용 절감 옵션**

| 옵션 | 절감율 | 월 비용 (USD) |
|---|---|---|
| EC2 1년 Reserved (Compute Savings Plan) | ~40% 절감 | ~$290 / 월 |
| EC2 Spot Instance (ai-serving 워커만) | ~70% 절감 (ai 노드) | ~$370 / 월 (혼합) |

> **온프레미스 유지 관점**: 현재 구성은 학습 목적의 로컬 환경이라 하드웨어 비용 외 추가 지출이 없다. 소규모 운영 시 GPU 없는 온프레미스 k8s 클러스터가 클라우드 대비 비용 효율이 높을 수 있다. 단, 운영 인력 비용과 하드웨어 장애 대응 비용을 별도 산정해야 한다.

---

### AI 서빙 인프라 개선 — Triton Inference Server 도입 검토

현재 FastAPI + Keras 조합은 단순하지만 프로덕션 스케일에서 한계가 있다.

| 항목 | 현재 (FastAPI + Keras) | Triton 도입 후 |
|---|---|---|
| 모델 포맷 | .h5 (Keras) | SavedModel / ONNX / TensorRT |
| 동시 추론 | 단일 스레드 | Dynamic batching, 병렬 처리 |
| GPU 지원 | ❌ | ✅ (CUDA) |
| 모델 버전 관리 | MinIO 파일 교체 | Model Repository 자동 로딩 |
| Cold Start | 533MB 로딩 (약 79초) | 모델 캐싱, 워밍업 API |

> 현재 26×26 소형 모델에서는 Triton 도입 효과가 제한적이다. 더 복잡한 모델(ResNet, ViT 등)로 고도화할 때 도입하는 것이 적절하다.

</details>



<details>
<summary><h3>10. 전체 회고 — 잘한 점 / 개선점</h3></summary>
<br>

### 잘 구현된 부분

**1. GitOps 파이프라인 완성도**

코드 push → 이미지 빌드 → Helm values 자동 업데이트 → ArgoCD 자동 배포까지 전 과정이 자동화되어 있다. Sealed Secrets으로 Git에 평문 credentials가 노출되지 않는 구조도 갖췄다.

**2. 장애 격리 구조**

Calico NetworkPolicy로 네임스페이스 간 접근을 최소 권한으로 제한하고, Resilience4j Circuit Breaker로 AI 서빙 장애가 백엔드 전체로 전파되지 않도록 격리했다. 부하테스트에서 에러율 SLA(1%)를 달성했다.

**3. 모니터링 가시성**

Prometheus + Grafana + Loki 스택으로 메트릭과 로그를 통합 관리하고, 프론트엔드 `/monitoring` 페이지에 iframe 임베드로 대시보드를 노출했다. 대시보드를 Git으로 관리해 재배포 시에도 자동 복원된다.

**4. Cold Start 개선**

Readiness Probe 강화로 모델 로딩 완료 전 트래픽 유입을 차단해 첫 요청 지연 문제를 해결했다. HPA 스케일아웃 시 새 pod가 Ready 상태가 되기 전에 트래픽을 받지 않음이 검증됐다.

---

### 개선이 필요한 부분

**1. 동기 처리 구조 (가장 큰 한계)**

MinIO 업로드 → AI 추론 → DB 저장이 전부 동기 직렬로 처리되어 고부하 시 응답시간이 선형으로 증가한다. 비동기 작업 큐 도입이 필수다.

**2. 단일 호스트 SPOF**

모든 VM이 MacBook Pro 한 대 위에서 동작한다. 호스트 장애 시 전체 서비스가 중단된다. 멀티 호스트 또는 클라우드 전환이 필요하다.

**3. 스토리지 고가용성 미흡**

MySQL과 MinIO 모두 단일 Pod다. CronJob 기반 정기 백업으로 데이터 손실을 최소화하고 있으나, RPO/RTO 요건이 있는 프로덕션에서는 이중화가 필수다.

**4. AI 모델 실환경 적용 불가**

공개 웨이퍼 맵 패턴 데이터셋 기반 모델이라 실제 FAB 데이터와 도메인이 다르다. 실환경 적용을 위해서는 실제 공정 데이터 수집과 전이학습 파이프라인이 필요하다.

**5. Loki 로그 휘발성**

PVC 없이 pod 로컬 스토리지에 로그를 저장하므로 Loki pod 재시작 시 과거 로그가 소실된다.

---

### 핵심 교훈

> **클러스터 초기 설계는 변경 비용이 가장 높다.**  
> Pod CIDR ↔ Node CIDR 충돌로 클러스터를 전면 재구축한 경험이 이를 증명한다.  
> 네트워크 대역 설계, CNI 선택, 노드 역할 분리는 구축 전에 충분히 검토해야 한다.

> **동기 I/O 직렬 구조는 부하가 커질수록 선형이 아닌 지수적으로 나빠진다.**  
> 10VU에서 84ms이던 응답시간이 30VU에서 2,290ms가 된 것은 예측 가능한 결과다.  
> 아키텍처 설계 단계에서 I/O 병목 구간을 비동기로 분리하는 것이 후속 튜닝보다 효과적이다.

> **모니터링은 문제를 발견하는 도구가 아니라 시스템을 이해하는 도구다.**  
> 부하테스트 중 Grafana에서 HPA 스케일아웃 타임라인, Cold Start 구간의 응답시간 급등, Circuit Breaker 상태 전환을 실시간으로 추적할 수 있었던 것이 개선 방향 도출의 핵심이었다.

</details>



<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [작업 규칙](https://github.com/msp-architect-2026/kim-minji/wiki/Working-Guidelines) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | - |
