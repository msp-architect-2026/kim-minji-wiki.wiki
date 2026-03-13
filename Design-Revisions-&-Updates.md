## 개요

초기 설계 단계에서 정의된 아키텍처, 보안, 운영 구조가 실제 구현 과정에서 어떻게 변경되었는지를 기록한다.  
변경은 크게 **범위 축소(미구현)**, **설계 보강(신규 추가)**, **구현 방식 변경** 세 유형으로 분류된다.

---

## 전체 변경사항 요약표

| # | 항목 | 설계 → 변경 | 변경 유형 |
|---|------|-------------|-----------|
| 1 | 노드 역할 배치 | Node 1: CP+App, Node 2: Storage+Ops<br>→ k3s-cp1: CP+Infra, k3s-w1: App+Storage | 구현 방식 변경 |
| 2 | GitLab CE | 미포함<br>→ k3s-w1 Docker 배포 | **신규 추가** |
| 3 | AI 노드 격리 | Taints/Tolerations 필수<br>→ nodeSelector만 적용 | 범위 축소 |
| 4 | TLS (Ingress) | 필수 요건<br>→ 미구현 | 범위 축소 |
| 5 | RBAC | 필수 요건<br>→ 미구현 | 범위 축소 |
| 6 | CB Fallback 응답 | `analyzeFallback()` 구현<br>→ 예외 그대로 throw | 범위 축소 |
| 7 | CB 타임아웃 | 5s<br>→ 10s (Cold Start 고려) | 설계 보강 |
| 8 | CB Retry | maxAttempts 3<br>→ 미구현 | 범위 축소 |
| 9 | AI 전처리 파이프라인 | 일반 RGB /255.0 전제<br>→ 동일 방식 확정 (AutoEncoder 일관성 검증) | 설계 보강 |
| 10 | Readiness Probe + model_ready | `/health/ready` 별도 엔드포인트<br>→ lifespan + model_ready 플래그 + 파라미터 강화 | **설계 보강** |
| 11 | 모델 배포 방식 | 이미지 내장<br>→ MinIO Lazy Loading | 구현 방식 변경 |
| 12 | CI/CD 테스트 스테이지 | test → build → deploy<br>→ build → update-helm | 범위 축소 |
| 13 | 빌드 방식 | docker:dind<br>→ kaniko (ARM64 대응) | 구현 방식 변경 |
| 14 | WebSocket | 필수 요건<br>→ 미구현 | 범위 축소 |
| 15 | Slack Notification | confidence ≥ 0.90 알림<br>→ 미구현 | 범위 축소 |
| 16 | HPA maxReplicas | 5<br>→ 4 | 구현 방식 변경 |
| 17 | Loki 로깅 스택 | 미포함<br>→ 신규 추가 (Loki + Promtail DaemonSet) | **신규 추가** |
| 18 | 백업 CronJob | 개념 포함<br>→ MySQL 새벽 2시 + MinIO 새벽 3시 자동화 | **설계 보강** |
| 19 | API Base Path | `/api/*`<br>→ 도메인 기반 라우팅 (prefix 없음) | 구현 방식 변경 |
| 20 | 업로드+추론 엔드포인트 | `POST /api/images`<br>→ `POST /ai/predict` | 구현 방식 변경 |
| 21 | 업로드 응답 스펙 | imageId+status 비동기 구조<br>→ id+prediction+confidence 동기 반환 | 구현 방식 변경 |
| 22 | DELETE API | 필수 기능<br>→ 미구현 | 범위 축소 |
| 23 | 통합 헬스체크 API | `GET /api/health` (3개 서비스 통합)<br>→ `GET /actuator/health` (Spring 기본) | 범위 축소 |
| 24 | CSV 내보내기 | 미포함<br>→ `GET /wafer/records/export` 신규 | **신규 추가** |
| 25 | AI 서빙 입력 스펙 | `imageId(UUID)`<br>→ `bucket_name + object_key` | 구현 방식 변경 |
| 26 | AI 서빙 출력 스펙 | prediction+confidence+probabilities+modelVersion+inferenceTimeMs<br>→ prediction+confidence만 | 범위 축소 |
| 27 | Readiness 엔드포인트 | `/health/ready` 별도<br>→ `/health` 통합 | 구현 방식 변경 |
| 28 | DB 테이블 수 | 5개<br>→ 1개 (wafer_image만) | 범위 축소 |
| 29 | wafer_image 컬럼 수 | 15개 컬럼<br>→ 6개 컬럼 | 범위 축소 |
| 30 | 프론트 언어 | TypeScript<br>→ JavaScript (JSX) | 구현 방식 변경 |
| 31 | 업로드 화면 입력 필드 | file + source + lotId<br>→ file만 | 범위 축소 |
| 32 | 결과 상세 확률 분포 차트 | 필수 요소<br>→ 미구현 | 범위 축소 |
| 33 | 원본 이미지 프리뷰 | 필수 요소<br>→ 미구현 | 범위 축소 |
| 34 | 결함 유형 컬러 시스템 | 미정의<br>→ 전 화면 일관 적용 | **신규 추가** |
| 35 | 드래그 앤 드롭 업로드 | 미정의<br>→ 구현 | **신규 추가** |





<details>
<summary><h3>1. 노드 역할 배치 재설계</h3></summary>

<br>

### 설계 원안

| Node | 역할 | 주요 워크로드 |
|------|------|--------------|
| Node 1 | Control Plane + Application | Ingress, React, Spring Boot |
| Node 2 | Storage + Monitoring + CI/CD | MySQL, MinIO, Prometheus, Grafana, Runner |
| Node 3 | AI Serving 전용 | FastAPI, HPA |

---

### 실제 구현

| 노드 | 역할 | 주요 워크로드 |
|------|------|--------------|
| k3s-cp1 (192.168.0.57) | Control Plane + 인프라 | ArgoCD, Nginx Ingress |
| k3s-w1 (192.168.0.157) | 애플리케이션 + 스토리지 | frontend, backend, MySQL, MinIO, **GitLab CE (Docker)** |
| k3s-ai2 (192.168.0.240) | AI 전용 | ai-serving, HPA |

---

### 변경 근거

**① Application 워크로드를 k3s-cp1에서 k3s-w1으로 이동**

Control Plane에 React/Spring Boot까지 배치하면 API Server, etcd, ArgoCD 등 클러스터 관리 컴포넌트와 리소스를 경합할 우려가 있어 k3s-w1으로 분리했다.

**② Prometheus / Grafana를 k3s-w1에 통합**

별도 Ops 노드 없이 k3s-w1의 monitoring 네임스페이스로 통합 배포했다. 3노드 환경에서 Ops 전용 노드를 분리하면 AI 전용 노드(k3s-ai2)와 Control Plane 부하를 동시에 감당하기 어렵기 때문이다.

**③ GitLab CE 추가 (설계에 없던 컴포넌트)**

초기 설계에 없던 GitLab CE를 k3s-w1에 Docker Compose 방식으로 추가 배포했다. 온프레미스에서 완전 자립적인 CI/CD 파이프라인을 구성하기 위해서다. RAM이 가장 많은(12GB) k3s-w1에 배치하고, 다음 구성을 추가했다.

- iptables DNAT 규칙으로 클러스터 내부 접근 처리
- CoreDNS custom ConfigMap으로 `gitlab.local → 192.168.0.157` DNS 해석 추가

</details>

<br>

<details>
<summary><h3>2. Taints/Tolerations 미적용 → nodeSelector로 대체</h3></summary>

<br>

### 설계 원안

> "Node Affinity + Taints/Tolerations로 AI 추론 전용 노드 배치"

AI Worker 노드를 Taints 기반으로 격리하여 다른 워크로드가 스케줄링되지 않도록 설계했다.

---

### 실제 구현

```yaml
# ai-serving values.yaml
nodeSelector:
  kubernetes.io/hostname: k3s-ai2
```

Taints/Tolerations는 적용하지 않았고 nodeSelector만 구현했다.

---

### 변경 근거 및 영향

| 방식 | 의미 |
|------|------|
| nodeSelector | "ai-serving Pod를 k3s-ai2에 스케줄링하라" — 방향성 제약 |
| Taints/Tolerations | "k3s-ai2에는 ai-serving 외 다른 Pod이 들어오지 못한다" — 격리 보장 |

현재 구조에서는 k3s-ai2에 다른 워크로드가 스케줄링될 가능성이 열려 있다. 3노드 환경에서 실질적 침범 케이스는 없었으므로 운영 영향은 없었으나, 프로덕션 전환 시에는 Taint 적용이 필요하다.

</details>

<br>

<details>
<summary><h3>3. 보안 설계 4-Layer 중 2개 미구현</h3></summary>

<br>

### 설계 원안

Zero-Trust 원칙 기반 4개 레이어를 명시했다.

| Security Layer | 내용 |
|---|---|
| Layer 1 | TLS Termination (Ingress) |
| Layer 2 | RBAC (ServiceAccount 최소 권한) |
| Layer 3 | NetworkPolicy (Pod 간 통신 제어) |
| Layer 4 | Sealed Secrets (암호화된 민감정보) |

---

### 실제 구현 현황

| Security Layer | 구현 여부 | 비고 |
|---|---|---|
| Layer 1: TLS | ❌ 미구현 | 현재 HTTP 평문 통신 |
| Layer 2: RBAC | ❌ 미구현 | 기본 ServiceAccount 사용 |
| Layer 3: NetworkPolicy | ✅ 구현 | Calico NetworkPolicy, Helm chart GitOps 관리 |
| Layer 4: Sealed Secrets | ✅ 구현 | backend-secret SealedSecret 적용 |

---

### 미구현 상세

**TLS 미구현**

로컬 VM 환경 특성상 공인 인증서 발급이 불가능하고, Self-signed 인증서를 적용해도 브라우저 경고가 발생하는 UX 문제가 있어 학습 환경에서 생략됐다. 클러스터 내부 통신은 NetworkPolicy로 접근 제어가 적용되어 있어 내부 트래픽 보안은 Layer 3으로 일부 보완 중이다.

**RBAC 미구현**

설계 원안에서 정의한 `spring-boot-sa`, `fastapi-sa` 등 전용 ServiceAccount와 Role/RoleBinding 구성은 적용되지 않았다. 모든 Pod이 default ServiceAccount로 동작 중이며, 접근 제어는 NetworkPolicy 레벨에서만 이루어지고 있다.

> 반도체 공정 환경에서는 TLS와 RBAC가 필수 요건이다. 프로덕션 전환 시 Layer 1, 2 보완이 반드시 필요하다.

</details>

<br>

<details>
<summary><h3>4. Circuit Breaker — Fallback 응답 및 Retry 미구현</h3></summary>

<br>

### 설계 원안

```java
@CircuitBreaker(name = "aiService", fallbackMethod = "analyzeFallback")
@Retry(name = "aiService")
@TimeLimiter(name = "aiService")
public AiPredictionResponse analyze(String imageUrl) { ... }

public AiPredictionResponse analyzeFallback(String imageUrl, Exception e) {
    return AiPredictionResponse.fallback(); // "AI 서버 점검 중" 기본 응답 반환
}
```

Retry 설정 (설계 원안):
```yaml
retry:
  instances:
    aiService:
      maxAttempts: 3
      waitDuration: 1s
timelimiter:
  timeoutDuration: 5s
```

---

### 실제 구현

```java
// CircuitBreakerRegistry 직접 주입 방식
cb.decorateCallable(() -> {
    // AI 서빙 호출
}).call();
// Fallback 없이 예외를 그대로 throw
```

Circuit Breaker 상태 전환(CLOSED/OPEN/HALF_OPEN) 자체는 구현됐고 부하 테스트에서 동작 검증도 완료했으나, Fallback 응답과 Retry는 미구현됐다.

---

### 변경 근거

| 항목 | 설계 원안 | 실제 구현 | 변경 이유 |
|------|----------|-----------|-----------|
| Fallback 응답 | "AI 서버 점검 중" 반환 | 예외 throw | 구현 우선순위 |
| Retry | maxAttempts 3 | 미구현 | 구현 우선순위 |
| Timeout | 5s | 10s | Cold Start(~10s) 고려해 상향 |

타임아웃을 5s로 유지하면 HALF_OPEN에서 정상 복구 중인 pod에도 CB가 재차 OPEN으로 전환되는 오탐이 발생할 수 있어 10s로 상향 조정했다.

</details>

<br>

<details>
<summary><h3>5. AI 서빙 전처리 파이프라인 변경 (학습-추론 일관성 이슈)</h3></summary>

<br>

### 설계 원안

> "26x26x3 RGB 이미지, 데이터셋 원형 유지, 실시간 추론 적합"

PIL로 이미지를 열고 RGB 변환 후 `/255.0` 정규화하는 일반적인 이미지 전처리 파이프라인을 전제로 했다.

---

### 발견된 문제

| 구분 | 전처리 방식 |
|------|------------|
| 학습 시 | 픽셀값(0, 1, 2) → 3채널 one-hot encoding |
| 추론 초기 구현 | PIL RGB 변환 + /255.0 정규화 |
| 영향 | accuracy 약 2% 저하 발생 |

WM-811K 웨이퍼 맵의 픽셀값은 일반 RGB가 아니라 도메인 코드값이다 (0=배경, 1=정상 다이, 2=결함 다이). 초기 추론 파이프라인이 이 도메인 특성을 반영하지 않아 학습-추론 간 입력 분포 불일치가 발생했다.

---

### 최종 구현

```python
def preprocess_image(img_bytes):
    img = Image.open(io.BytesIO(img_bytes)).convert("RGB")
    img = img.resize((26, 26))
    img_array = np.array(img) / 255.0
    return img_array.reshape(1, 26, 26, 3)
```

AutoEncoder decoder 출력이 이미 0~1 범위의 RGB 이미지 형태로 생성됐다는 점에서 /255.0 정규화의 일관성이 확보됨을 검증하고 현재 구현을 확정했다.

> 웨이퍼 맵은 각 픽셀이 공정 물리적 의미를 가지므로 전처리 파이프라인 설계 시 도메인 지식 반영이 필수다. 학습 환경과 서빙 환경의 전처리 코드를 동일 라이브러리로 관리하는 것이 근본 해결책이다.

</details>

<br>

<details>
<summary><h3>6. Readiness Probe 강화 (설계에 없던 패턴 신규 추가)</h3></summary>

<br>

### 설계 원안

```yaml
readinessProbe:
  httpGet:
    path: /health/ready
    port: 8000
  initialDelaySeconds: 10
  periodSeconds: 5
  failureThreshold: 3
```

모델 로딩 상태를 Probe에 반영하는 패턴은 설계 문서에 구체적으로 명시되지 않았다.

---

### 발견된 문제

기존 `/health` 엔드포인트가 모델 로딩 상태와 무관하게 서버 기동 즉시 200을 반환했다.  
→ pod Ready 전환 후에도 모델 미로딩 상태로 트래픽 수신  
→ 첫 요청 시 MinIO에서 533MB 다운로드 발생 (Cold Start ~10s)

---

### 실제 구현

**app.py 변경**

```python
model_ready = False

@asynccontextmanager
async def lifespan(app: FastAPI):
    global model_ready
    get_model()  # startup 시 모델 미리 로딩
    model_ready = True
    yield

@app.get("/health")
def health():
    if not model_ready:
        raise HTTPException(status_code=503, detail="Model not ready")
    return {"status": "UP"}
```

**Probe 설정 변경**

| 설정 항목 | 설계 원안 | 실제 구현 | 변경 이유 |
|------------|-----------|-----------|-----------|
| readiness initialDelaySeconds | 10s | 60s | MinIO 다운로드 시간 확보 |
| readiness periodSeconds | 5s | 10s | Probe 빈도 최적화 |
| readiness failureThreshold | 3 | 12 | 최대 2분 대기 허용 |
| liveness initialDelaySeconds | 20s | 120s | Readiness 완료 후 시작 보장 |

---

### 검증 결과

pod 기동부터 Ready 전환까지 약 79초 소요. 모델 로딩 완료 후에만 `/health` 200 반환 확인.

</details>

<br>

<details>
<summary><h3>7. 모델 배포 방식 변경 — 이미지 내장 → MinIO Lazy Loading</h3></summary>

<br>

### 설계 원안

> "배포 방식: FastAPI 컨테이너 이미지에 모델 포함"  
> "모델 교체 시 이미지 태그 변경만으로 롤링 업데이트 가능"

---

### 실제 구현

```python
def download_model_if_needed():
    if not os.path.exists("/tmp/wafer_defect_model.h5"):
        s3_client.download_file(
            MODEL_BUCKET, MODEL_KEY, "/tmp/wafer_defect_model.h5"
        )
```

pod 기동 시 MinIO `wafer-model` 버킷에서 533MB 모델을 다운로드하는 Lazy Loading 방식으로 변경했다.

---

### 트레이드오프

| 항목 | 이미지 내장 (설계 원안) | MinIO Lazy Loading (실제) |
|------|------------------------|--------------------------|
| 컨테이너 이미지 크기 | 533MB+ 증가 | 경량 유지 |
| 모델 교체 | 이미지 재빌드 필요 | MinIO 파일 교체만으로 반영 |
| Cold Start | 없음 | 최초 기동 시 ~10초 발생 |
| Registry 저장 용량 | 빌드마다 533MB 누적 | 최소화 |

이 결정이 Cold Start 문제의 근본 원인이 됐다. HPA 스케일아웃 시 신규 pod 4개가 동시에 MinIO에서 533MB를 다운로드하는 구간에서 p95 응답시간이 급등하는 문제는 완전히 해결되지 않았다.

</details>

<br>

<details>
<summary><h3>8. CI/CD 파이프라인 — 테스트 스테이지 미구현 및 빌드 방식 변경</h3></summary>

<br>

### 설계 원안

```yaml
stages:
  - test    # ./gradlew test, pytest tests/
  - build   # Docker 이미지 빌드 → Registry push
  - deploy  # Helm values 이미지 태그 업데이트
```

빌드 방식: `docker:dind` 기반

---

### 실제 구현

```yaml
stages:
  - build        # kaniko ARM64 이미지 빌드 → GitLab Registry push
  - update-helm  # values.yaml 이미지 태그 자동 업데이트
```

빌드 방식: **kaniko** (Docker-in-Docker 없이 컨테이너 내부에서 ARM64 이미지 빌드)

---

### 변경 근거

- 단위 테스트 코드 미작성으로 test 스테이지 구성 불가
- ARM64 환경에서 `docker:dind` 방식에 제약이 있어 kaniko로 전환
- 현재 파이프라인은 코드 품질 검증 없이 이미지 빌드로 바로 진입하는 구조

</details>

<br>

<details>
<summary><h3>9. WebSocket 실시간 업데이트 미구현</h3></summary>

<br>

### 설계 원안

기능 요구사항:
> "프론트엔드는 실시간 업데이트(WebSocket)를 지원해야 한다."

WebSocket Topic 설계:

| Topic | 설명 |
|-------|------|
| `/topic/predictions` | 신규 추론 결과 |
| `/topic/alerts` | 고신뢰도 불량 알림 |
| `/topic/stats` | 통계 갱신 |
| `/topic/system` | 시스템 이벤트 (CB Open 등) |

---

### 실제 구현

WebSocket은 미구현. 추론 결과 업데이트는 `POST /ai/predict` 동기 응답으로 처리된다.

---

### 변경 근거

추론 흐름이 요청 → 동기 응답으로 완결되는 단순 구조이기 때문에 WebSocket 필요성이 낮았다. 설계 원안의 전제였던 CronJob 자동 업로드 기능이 구현 범위에서 제외되면서 WebSocket도 함께 미구현됐다.

</details>

<br>

<details>
<summary><h3>10. Slack Notification 미구현</h3></summary>

<br>

### 설계 원안

> "confidence ≥ 0.90인 고신뢰도 결함 발생 시 Slack Notification 발송"

Sealed Secrets 관리 대상 목록에도 `slack-webhook-url` 포함되어 있었다.

---

### 실제 구현

미구현. 현재 Backend는 추론 결과를 DB에 저장하고 클라이언트에 반환하는 것으로 흐름이 종료된다.

---

### 향후 개선

알림 임계값(confidence ≥ 0.90) 설계는 유효하므로 `AlertManager → Slack Webhook` 연계 또는 Backend 이벤트 기반 알림으로 구현 가능하다.

</details>

<br>

<details>
<summary><h3>11. API 설계 전면 변경 — Base Path, 엔드포인트 구조, 응답 스펙</h3></summary>

<br>

### 설계 원안 vs 실제 구현 엔드포인트 비교

| 기능 | 설계 원안 | 실제 구현 |
|------|----------|-----------|
| Base Path | `https://<domain>/api/*` | `http://api.wafer.local:32088` (prefix 없음) |
| 업로드+추론 | `POST /api/images` | `POST /ai/predict` |
| 결과 목록(전체) | `GET /api/images` | `GET /wafer/records` |
| 결과 목록(페이징) | — | `GET /wafer/records/pages` (신규) |
| 결과 상세 | `GET /api/images/{imageId}` | `GET /wafer/records/{id}` |
| 삭제 | `DELETE /api/images/{id}` | ❌ 미구현 |
| CSV 내보내기 | — | `GET /wafer/records/export` (신규) |
| KPI 통계 | `GET /api/images/stats` | `GET /wafer/stats` |
| 일별 통계 | `GET /api/images/stats/daily` | `GET /wafer/stats/daily?days=7` |
| 불량 분포 | `GET /api/images/stats/defect-distribution` | `GET /wafer/stats/defect-distribution` |
| 헬스체크 | `GET /api/health` (MySQL+MinIO+FastAPI 통합) | `GET /actuator/health` (Spring 기본) |
| Prometheus | — | `GET /actuator/prometheus` (신규) |

---

### 응답 스펙 변경

**업로드 응답 (설계 원안 — 비동기 구조 전제)**
```json
{
  "imageId": "uuid",
  "requestId": "optional-tracking-id",
  "status": "UPLOADED",
  "message": "Inference scheduled"
}
```

**업로드 응답 (실제 구현 — 동기 처리)**
```json
{
  "id": 1234,
  "prediction": "Edge-Ring",
  "confidence": 0.95
}
```

---

### 변경 근거

**① Base Path `/api/*` 제거**

`api.wafer.local` 도메인이 backend 서비스로 직접 매핑되므로 별도 `/api` prefix가 불필요해졌다.

**② 엔드포인트 분류 체계 변경**

AI 추론 요청(`/ai`)과 결과 조회/통계(`/wafer`)를 별도 컨트롤러로 분리해 관심사 분리를 명확히 했다.

**③ 응답 스펙 간소화**

WebSocket + 비동기 추론 구조가 미구현되면서 응답 스펙도 함께 단순화됐다. `modelVersion`, `inferenceTimeMs`, `requestId` 필드는 모두 제외됐다.

**④ CSV 내보내기 신규 추가**

날짜 범위 + 결함 타입 필터 기반 CSV 다운로드 기능을 추가했다. 공정 엔지니어가 데이터를 외부로 내보내는 실용적 니즈를 반영했다.

</details>

<br>

<details>
<summary><h3>12. AI Serving API 스펙 변경 — 입력/출력 구조 변경</h3></summary>

<br>

### 설계 원안

```json
// Request
{ "imageId": "uuid", "requestId": "optional-string" }

// Response
{
  "prediction": "Edge-Ring",
  "confidence": 0.95,
  "probabilities": { "Center": 0.01, "Edge-Ring": 0.95, ... },
  "modelVersion": "wafer-cnn-v1.0.0",
  "inferenceTimeMs": 127
}
```

Health 엔드포인트: `/health`(Liveness)와 `/health/ready`(Readiness) 두 개로 분리

---

### 실제 구현

```json
// Request
{ "bucket_name": "wafer-images", "object_key": "wafer-images/2026/03/07/uuid_filename.png" }

// Response
{ "prediction": "Edge-Ring", "confidence": 0.95 }
```

Health 엔드포인트: `/health` 하나로 통합 (model_ready 플래그로 503/200 분기)

---

### 변경 근거

| 항목 | 변경 내용 | 이유 |
|------|----------|------|
| 입력: `imageId` → `bucket_name + object_key` | AI 서버가 별도 imageId 관리 없이 MinIO 직접 접근 가능 | 구현 단순화 |
| 출력: `probabilities` 제거 | 프론트 확률 분포 차트 미구현으로 불필요 | 범위 축소 |
| 출력: `modelVersion`, `inferenceTimeMs` 제거 | 단일 모델 운영, DB 컬럼 미구현 | 범위 축소 |
| `/health/ready` 통합 | model_ready 플래그로 Liveness/Readiness 동시 처리 | 설계 보강 |

</details>

<br>

<details>
<summary><h3>13. DB 스키마 간소화 — 5테이블 설계에서 1테이블로</h3></summary>

<br>

### 설계 원안 (5개 테이블)

| 테이블 | 역할 |
|--------|------|
| `wafer_image` | Core 이벤트 테이블 (15개 컬럼) |
| `defect_class` | 9-class 라벨 참조 |
| `model_info` | 모델 버전 관리 |
| `daily_stats` | 일별 통계 집계 캐시 |
| `overall_stats` | 전체 통계 캐시 (싱글톤) |

---

### 실제 구현 (1개 테이블)

```sql
wafer_image
├─ id          BIGINT (PK, AUTO_INCREMENT)
├─ filename    VARCHAR
├─ filepath    VARCHAR (MinIO object key)
├─ prediction  VARCHAR
├─ confidence  DOUBLE
└─ createdAt   DATETIME
```

참조 테이블 3개와 집계 캐시 2개 모두 미구현. 통계는 JPA Repository 실시간 집계 쿼리로 처리.

---

### 빠진 컬럼 및 이유

| 빠진 컬럼 | 빠진 이유 |
|----------|----------|
| `image_id (UUID)` | AUTO_INCREMENT PK로 충분 |
| `probabilities (JSON)` | AI 서빙 응답 스펙에서 제외 |
| `defect_detected (boolean)` | 프론트에서 none 클래스 기준으로 처리 |
| `source` | CronJob/Simulator 미구현으로 불필요 |
| `lot_id` | 생산 Lot 추적 기능 미구현 |
| `inference_time_ms` | AI 서빙 응답에서 미반환 |
| `model_version` | 단일 모델 운영 |
| `status` | 동기 처리 구조라 상태 관리 불필요 |

참조 테이블 미구현 이유:
- `defect_class` → 프론트에서 `defectColors.js` 하드코딩 방식으로 대체
- `model_info` → 단일 모델 운영으로 버전 추적 불필요
- 집계 캐시 테이블 → 현재 규모(~9,500건)에서 실시간 집계 쿼리로도 성능 문제 없음

</details>

<br>

<details>
<summary><h3>14. 프론트엔드 화면 설계 변경</h3></summary>

<br>

### 기술 스택 변경

| 항목 | 설계 원안 | 실제 구현 |
|------|----------|-----------|
| 언어 | **TypeScript** | **JavaScript (JSX)** |
| 통신 | REST API + **WebSocket (STOMP)** | REST API only (axios) |
| 빌드 도구 | 미명시 | **Vite** |

---

### 화면별 변경사항

---

#### UI-01 대시보드

| 항목 | 설계 원안 | 실제 구현 |
|------|----------|-----------|
| KPI 카드 | 총 검사 수 / 불량 수 / 불량률 / 평균 신뢰도 / **평균 추론 시간** (5개) | 총 검사 수 / Defects Found / Normal / 평균 신뢰도 (4개) |
| 최근 추론 | 10건 | 8건 |
| 시스템 상태 | MySQL/MinIO/FastAPI Health 영역 | ❌ 미구현 (통합 헬스 API 미구현) |
| 실시간 알림 영역 | WebSocket 기반 | ❌ 미구현 |
| 결함 유형 컬러 배지 | 미정의 | ✅ 추가 |

---

#### UI-02 이미지 업로드

| 항목 | 설계 원안 | 실제 구현 |
|------|----------|-----------|
| 입력 필드 | 파일 + **source** + **lotId** | 파일만 |
| 드래그 앤 드롭 | 미정의 | ✅ 추가 |
| 업로드 진행률 | 옵션 | ❌ 미구현 |
| 성공 시 이동 | UI-04(Detail)로 페이지 이동 | 하단 인라인 결과 카드 표시 (페이지 이동 없음) |
| 이미지 미리보기 | 미정의 | ✅ 추가 |

---

#### UI-03 추론 결과 목록

| 항목 | 설계 원안 | 실제 구현 |
|------|----------|-----------|
| 테이블 컬럼 | id / createdAt / **source** / **lotId** / prediction / confidence / **inferenceTimeMs** / **defectDetected** | filename / prediction / confidence / date |
| 필터 | 날짜 범위, prediction, source, defectDetected | **결함 유형 토글 버튼** (All + 9개 클래스) |
| CSV 내보내기 | 미정의 | ✅ 드롭다운 추가 (전체/필터/날짜 범위 선택) |

---

#### UI-04 추론 결과 상세

| 항목 | 설계 원안 | 실제 구현 |
|------|----------|-----------|
| 원본 이미지 프리뷰 | 필수 요소 | ❌ 미구현 |
| 확률 분포 차트 | Top-N Bar 차트 필수 | ❌ 미구현 (`probabilities` 데이터 없음) |
| 메타데이터 | source / **lotId** / createdAt / **inferenceTime** | filename / filepath / createdAt |
| Confidence Bar | 미정의 | ✅ 추가 |
| 삭제 기능 | 필수 | ❌ 미구현 |

---

#### UI-05 통계/분석

| 항목 | 설계 원안 | 실제 구현 |
|------|----------|-----------|
| 일별 차트 지표 | 검사 수 + **불량률** | totalCount + defectCount (불량 건수로 변경) |
| 분포 표현 | 파이/바 차트 | 파이 차트 + **테이블(Defect Type Breakdown)** 조합 |
| 결함 유형 컬러 시스템 | 미정의 | ✅ 모든 차트/배지에 일관 적용 |

---

#### UI-06 모니터링

| 항목 | 설계 원안 | 실제 구현 |
|------|----------|-----------|
| 링크 제공 방식 | `GET /api/monitoring/links` (백엔드 API) | 프론트 환경변수 하드코딩 |
| Grafana | 링크 또는 iframe 임베드 | **iframe 임베드** 3개 (클러스터/앱 메트릭/로그) |
| Prometheus 링크 | 제공 | ❌ 미제공 |
| 체크리스트 | 필수 | ❌ 미구현 |

</details>

<br>

<br>

<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [성능 및 확장 전략](https://github.com/msp-architect-2026/kim-minji/wiki/Performance-and-Scalability-Strategy) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [Kubernetes 클러스터 구축](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Kubernetes-Cluster-Provisioning) |