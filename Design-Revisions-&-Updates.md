
> 본 문서는 초기 설계 단계에서 정의된 아키텍처, 보안, 운영 구조가  
> 실제 구현 과정에서 어떻게 변경되었는지를 정리한 문서이다.

<br> 

변경 사항은 다음 세 가지 유형으로 분류된다.

| 변경 유형 | 설명 |
|---|---|
| 범위 축소 | 설계에 존재했지만 구현되지 않은 기능 |
| 설계 보강 | 구현 과정에서 추가된 설계 요소 |
| 구현 방식 변경 | 동일 기능이지만 구현 방식이 변경된 경우 |

---

<details>
<summary><h3>0. 변경사항 요약</h3></summary>

<br>

| # | 항목 | 설계 | 실제 | 유형 |
|---|---|---|---|---|
| 1 | Node 배치 | CP+App | CP/Infra 분리 | 구현 변경 |
| 2 | GitLab | 없음 | Docker 배포 | 신규 |
| 3 | Taints | 필수 | 미적용 | 범위 축소 |
| 4 | TLS | 필수 | 미구현 | 범위 축소 |
| 5 | RBAC | 필수 | 미구현 | 범위 축소 |
| 6 | CB Fallback | 있음 | 없음 | 범위 축소 |
| 7 | Timeout | 5s | 10s | 설계 보강 |
| 8 | Retry | 있음 | 없음 | 범위 축소 |
| 9 | AI 전처리 | RGB | 검증 후 동일 | 설계 보강 |
|10 | Readiness | 기본 | model_ready | 설계 보강 |
|11 | 모델 배포 | 이미지 포함 | Lazy Loading | 구현 변경 |
|12 | CI 테스트 | 있음 | 없음 | 범위 축소 |
|13 | 빌드 | docker:dind | kaniko | 구현 변경 |
|14 | WebSocket | 있음 | 없음 | 범위 축소 |
|15 | Slack | 있음 | 없음 | 범위 축소 |
|16 | HPA | 5 | 4 | 구현 변경 |
|17 | Loki | 없음 | 추가 | 신규 |
|18 | Backup Cron | 개념 | 자동화 구현 | 설계 보강 |
| 19 | API Base Path | `/api/*` | 도메인 라우팅 | 구현 변경 |
| 20 | 업로드 API | `/api/images` | `/ai/predict` | 구현 변경 |
| 21 | 응답 구조 | 비동기 | 동기 | 구현 변경 |
| 22 | DELETE API | 있음 | 없음 | 범위 축소 |
| 23 | Health API | custom | actuator | 구현 변경 |
| 24 | CSV Export | 없음 | 추가 | 신규 |
| 25 | AI 입력 | imageId | bucket/object | 구현 변경 |
| 26 | AI 출력 | 확률 분포 포함 | prediction만 | 범위 축소 |
| 27 | Readiness | `/health/ready` | `/health` | 구현 변경 |
| 28 | DB 테이블 | 5개 | 1개 | 범위 축소 |
| 29 | DB 컬럼 | 15개 | 6개 | 범위 축소 |
| 30 | Frontend 언어 | TypeScript | JavaScript | 구현 변경 |
| 31 | Upload 입력 | source/lotId | 없음 | 범위 축소 |
| 32 | 확률 차트 | 필수 | 없음 | 범위 축소 |
| 33 | 이미지 프리뷰 | 있음 | 없음 | 범위 축소 |
| 34 | 컬러 시스템 | 없음 | 추가 | 신규 |
| 35 | Drag & Drop | 없음 | 추가 | 신규 |

</details>


<br>

<details>
<summary><h3>1. 노드 역할 배치 재설계</h3></summary>

<br>

### 설계 원안

초기 설계의 Node Topology는 다음과 같았다.

| Node | 역할 | 주요 워크로드 |
|---|---|---|
| Node 1 | Control Plane + Application | Ingress, React, Spring Boot |
| Node 2 | Storage + Monitoring + CI/CD | MySQL, MinIO, Prometheus, Grafana |
| Node 3 | AI Serving | FastAPI, HPA |

---

### 실제 구현

| Node | 역할 | 주요 워크로드 |
|---|---|---|
| k3s-cp1 | Control Plane + Infra | ArgoCD, Nginx Ingress |
| k3s-w1 | Application + Storage | frontend, backend, MySQL, MinIO, GitLab |
| k3s-ai2 | AI Serving 전용 | ai-serving, HPA |

---

### 변경 근거

**① Application 워크로드 분리**

Control Plane 노드에 애플리케이션을 함께 배치할 경우  
API Server 및 etcd와 리소스 경합이 발생할 수 있어  
Application 워크로드를 k3s-w1으로 분리하였다.

**② Monitoring 스택 통합**

Prometheus / Grafana는 별도 Ops 노드 대신  
k3s-w1의 monitoring namespace로 통합 배치하였다.

**③ GitLab CE 추가**

초기 설계에 없던 GitLab CE를 k3s-w1 Docker Compose로 배포하였다.

목적

- 온프레미스 CI/CD 환경 구축
- GitOps 파이프라인 자립 운영

추가 구성

- iptables DNAT 기반 접근
- CoreDNS custom ConfigMap
  ```
  gitlab.local → 192.168.0.157
  ```

</details>

<br>

<details>
<summary><h3>2. Taints/Tolerations 미적용 → nodeSelector 대체</h3></summary>

<br>

### 설계 원안

AI 노드는 다음 방식으로 격리하도록 설계하였다.

- Node Affinity
- Taints / Tolerations

목적

- AI 노드에 다른 워크로드 스케줄링 방지

---

### 실제 구현

```yaml
nodeSelector:
  kubernetes.io/hostname: k3s-ai2
```

Taints/Tolerations는 적용되지 않았다.

---

### 영향

| 항목 | 설명 |
|---|---|
| nodeSelector | 특정 노드로 스케줄링 |
| Taints | 다른 Pod 스케줄링 차단 |

현재 구조에서는 **AI 노드에 다른 워크로드가 스케줄링될 가능성**이 존재한다.

PoC 환경에서는 문제가 발생하지 않았으나  
프로덕션 환경에서는 반드시 Taint 적용이 필요하다.

</details>

<br>

<details>
<summary><h3>3. 보안 설계 4-Layer 중 일부 미구현</h3></summary>

<br>

### 설계 원안 (Zero Trust 4-Layer)

| Layer | 내용 |
|---|---|
| Layer 1 | TLS Termination |
| Layer 2 | RBAC |
| Layer 3 | NetworkPolicy |
| Layer 4 | Sealed Secrets |

---

### 실제 구현

| Security Layer | 구현 여부 |
|---|---|
| TLS | ❌ 미구현 |
| RBAC | ❌ 미구현 |
| NetworkPolicy | ✅ 구현 |
| Sealed Secrets | ✅ 구현 |

---

### 미구현 이유

**TLS**

- 로컬 VM 환경
- Self-signed 인증서 UX 문제
- 학습 환경 특성

**RBAC**

- ServiceAccount 분리 미적용
- 모든 Pod default ServiceAccount 사용

---

### 도메인 관점 코멘트

반도체 공정 데이터는 기술 보안 자산이므로  
TLS와 RBAC는 **실제 운영 환경에서는 필수 요건**이다.

본 프로젝트는 PoC 범위를 기준으로

- NetworkPolicy
- Sealed Secrets

구현을 통해 핵심 보안 구조만 검증하였다.

</details>

<br>

<details>
<summary><h3>4. Circuit Breaker Fallback 미구현</h3></summary>

<br>

### 설계 원안

```java
@CircuitBreaker(name="aiService", fallbackMethod="analyzeFallback")
```

Fallback 응답

```json
{
  "prediction": "unavailable",
  "confidence": 0,
  "message": "AI 서버 점검 중"
}
```

Retry 설정

```
maxAttempts: 3
```

---

### 실제 구현

Circuit Breaker 상태 전환만 구현

- CLOSED
- OPEN
- HALF_OPEN

Fallback 미구현  
Retry 미구현

---

### 영향

CB OPEN 시

```
HTTP 500
```

응답이 클라이언트에 전달된다.

---

### 타임아웃 변경

| 항목 | 설계 | 실제 |
|---|---|---|
| Timeout | 5s | 10s |

이유

- 모델 Cold Start
- MinIO 모델 다운로드

</details>

<br>

<details>
<summary><h3>5. AI 전처리 파이프라인 변경</h3></summary>

<br>

### 설계 원안

```
26x26x3 RGB 이미지
/255.0 정규화
```

---

### 실제 구현

```python
img = Image.open(...).convert("RGB")
img = img.resize((26,26))
img_array = np.array(img) / 255.0
```

---

### 핵심 발견

WM-811K 데이터셋은 일반 이미지가 아니라

| 값 | 의미 |
|---|---|
| 0 | background |
| 1 | 정상 die |
| 2 | defect die |

학습 시

```
one-hot encoding
```

초기 추론

```
RGB 처리
```

→ accuracy 약 **2% 감소**

---

### 최종 결론

AutoEncoder decoder 출력이  
이미 RGB 이미지 형태이므로

```
/255.0 normalization 유지
```

</details>

<br>

<details>
<summary><h3>6. Readiness Probe 설계 강화</h3></summary>

<br>

### 신규 패턴 추가

```python
model_ready = False
```

```python
@app.get("/health")
```

모델 로딩 전

```
503
```

모델 로딩 후

```
200
```

---

### Probe 파라미터 변경

| 항목 | 설계 | 실제 |
|---|---|---|
| readiness initialDelay | 10s | 60s |
| readiness period | 5s | 10s |
| failureThreshold | 3 | 12 |
| liveness initialDelay | 20s | 120s |

---

### 효과

Pod Ready = 실제 추론 가능 상태 보장

</details>

<br>

<details>
<summary><h3>7. 모델 배포 방식 변경</h3></summary>

<br>

### 설계 원안

```
Docker Image 내부 모델 포함
```

---

### 실제 구현

MinIO Lazy Loading

```python
download_model_if_needed()
```

---

### 비교

| 항목 | 이미지 포함 | Lazy Loading |
|---|---|---|
| 이미지 크기 | 매우 큼 | 작음 |
| 모델 교체 | 이미지 재빌드 | MinIO 교체 |
| Cold Start | 없음 | 있음 |

Cold Start 문제는 Readiness Probe 강화로 완화하였다.

</details>

<br>

<details>
<summary><h3>8. CI/CD 테스트 스테이지 미구현</h3></summary>

<br>

### 설계 원안

```
test → build → deploy
```

---

### 실제 구현

```
build → update-helm
```

테스트 스테이지 미구현

---

### 원인

- 단위 테스트 코드 없음
- ARM64 Docker-in-Docker 제약
- Kaniko 사용

</details>

<br>

<details>
<summary><h3>9. WebSocket 실시간 업데이트 미구현</h3></summary>

<br>

### 설계 원안

Dashboard 실시간 업데이트

```
WebSocket
```

---

### 실제 구현

동기 처리

```
POST /ai/predict
```

응답 즉시 반환

---

### 이유

CronJob 기반 배치 추론 기능 미구현

</details>

<br>

<details>
<summary><h3>10. Slack Notification 미구현</h3></summary>

<br>

### 설계 원안

```
confidence ≥ 0.90
Slack Notification
```

---

### 실제 구현

미구현

Backend 처리 흐름

```
AI 분석 → DB 저장 → 응답 반환
```

---

### 향후 확장 가능

- AlertManager → Slack
- Backend 이벤트 기반 알림

</details>

<br>

<details>
<summary><h3>11. API 설계 전면 변경 — Base Path, 엔드포인트 구조, 응답 스펙</h3></summary>

<br>

### 설계 원안

초기 API 설계는 다음 구조를 전제로 했다.

| 구분 | 설계 원안 Base Path |
|------|-------------------|
| Public API | `https://<domain>/api/*` |
| 업로드+추론 | `POST /api/images` |
| 결과 목록 | `GET /api/images` |
| 결과 상세 | `GET /api/images/{imageId}` |
| 삭제 | `DELETE /api/images/{id}` |
| KPI 통계 | `GET /api/images/stats` |
| 일별 통계 | `GET /api/images/stats/daily` |
| 불량 분포 | `GET /api/images/stats/defect-distribution` |
| 헬스체크 | `GET /api/health` |

---

### 설계 원안 응답 스펙

**업로드 응답**

```json
{
  "imageId": "uuid",
  "requestId": "optional-tracking-id",
  "status": "UPLOADED",
  "message": "Inference scheduled"
}
```

**단건 조회 응답**

```json
{
  "imageId": "uuid",
  "prediction": "Edge-Ring",
  "confidence": 0.95,
  "modelVersion": "wafer-cnn-v1.0.0",
  "createdAt": "2026-02-25T10:22:10Z"
}
```

---

### 실제 구현

| 구분 | 실제 구현 Base Path |
|------|-------------------|
| Public API | `http://api.wafer.local:32088` |
| 업로드+추론 | `POST /ai/predict` |
| 결과 목록 | `GET /wafer/records` |
| 결과 목록(페이징) | `GET /wafer/records/pages` |
| 결과 상세 | `GET /wafer/records/{id}` |
| CSV 내보내기 | `GET /wafer/records/export` |
| KPI 통계 | `GET /wafer/stats` |
| 일별 통계 | `GET /wafer/stats/daily?days=7` |
| 불량 분포 | `GET /wafer/stats/defect-distribution` |
| 헬스체크 | `GET /actuator/health` |
| Prometheus | `GET /actuator/prometheus` |

---

### 실제 업로드 응답

```json
{
  "id": 1234,
  "prediction": "Edge-Ring",
  "confidence": 0.95
}
```

---

### 주요 변경 사항

**① Base Path `/api/*` 제거**

도메인 기반 라우팅 구조를 사용하였다.

```
api.wafer.local → backend service
```

따라서 `/api` prefix가 필요 없어졌다.

---

**② 엔드포인트 구조 분리**

설계 원안

```
/api/images/*
```

실제 구현

```
/ai/*
/wafer/*
```

- `/ai` → AI 추론
- `/wafer` → 결과 조회 및 통계

이는 **관심사 분리(Separation of Concerns)** 측면에서 더 명확한 구조다.

---

**③ 응답 스펙 간소화**

설계 원안은 **비동기 추론 구조**를 전제로 했다.

실제 구현은 **동기 처리**로 변경되어 다음 필드가 제거됐다.

| 제거 필드 |
|---|
| requestId |
| modelVersion |
| inferenceTimeMs |
| status |
| message |

---

**④ DELETE API 미구현**

설계 원안

```
DELETE /api/images/{id}
```

실제 구현

- 미구현

---

**⑤ 헬스체크 API 변경**

설계 원안

```
GET /api/health
```

실제 구현

```
GET /actuator/health
```

Spring Boot Actuator 기본 엔드포인트 사용

---

**⑥ CSV 내보내기 기능 신규 추가**

설계에 없던 기능

```
GET /wafer/records/export
```

지원 기능

- 날짜 범위
- 결함 유형 필터
- CSV 다운로드

공정 엔지니어의 데이터 분석 요구에서 추가되었다.

</details>

<br>

<details>
<summary><h3>12. AI Serving API 스펙 변경 — 입력/출력 구조 변경</h3></summary>

<br>

### 설계 원안

```json
POST /predict
```

Request

```json
{
  "imageId": "uuid",
  "requestId": "optional"
}
```

Response

```json
{
  "prediction": "Edge-Ring",
  "confidence": 0.95,
  "probabilities": {...},
  "modelVersion": "wafer-cnn-v1.0.0",
  "inferenceTimeMs": 127
}
```

---

### 실제 구현

Request

```json
{
  "bucket_name": "wafer-images",
  "object_key": "wafer-images/.../image.png"
}
```

Response

```json
{
  "prediction": "Edge-Ring",
  "confidence": 0.95
}
```

---

### 변경 사항

**① 입력 파라미터 변경**

설계

```
imageId(UUID)
```

실제

```
bucket_name + object_key
```

Backend가 MinIO에 업로드 후  
AI 서버에 **object key를 직접 전달하는 방식**으로 변경됐다.

---

**② 응답 스펙 간소화**

다음 필드 제거

| 제거 필드 |
|---|
| probabilities |
| modelVersion |
| inferenceTimeMs |

---

**③ Readiness 엔드포인트 통합**

설계

```
/health
/health/ready
```

실제

```
/health
```

model_ready 플래그 기반으로

- 모델 로딩 전 → 503
- 로딩 완료 → 200

</details>

<br>

<details>
<summary><h3>13. DB 스키마 간소화 — 5테이블 → 1테이블</h3></summary>

<br>

### 설계 원안

| 테이블 | 역할 |
|------|------|
| wafer_image | 핵심 이벤트 테이블 |
| defect_class | 결함 라벨 |
| model_info | 모델 버전 관리 |
| daily_stats | 일별 통계 캐시 |
| overall_stats | 전체 통계 캐시 |

---

### 실제 구현

단일 테이블

```sql
wafer_image
```

```
id BIGINT
filename VARCHAR
filepath VARCHAR
prediction VARCHAR
confidence DOUBLE
createdAt DATETIME
```

---

### 변경 이유

**① 참조 테이블 미구현**

- defect_class
- model_info

프론트엔드에서 처리하도록 변경

---

**② 집계 캐시 테이블 미구현**

설계

```
daily_stats
overall_stats
```

실제

```
실시간 집계 쿼리
```

현재 데이터 규모

```
~9,500 rows
```

성능 문제 없음

---

**③ 컬럼 대폭 축소**

설계 대비 제거 컬럼

| 제거 컬럼 | 이유 |
|---|---|
| image_id UUID | PK로 대체 |
| probabilities | AI 응답 미반환 |
| defect_detected | UI 계산 |
| source | CronJob 미구현 |
| lot_id | 생산 Lot 미구현 |
| inference_time_ms | 응답 미반환 |
| model_version | 단일 모델 |
| status | 동기 처리 |
| updated_at | 수정 없음 |

</details>

<br>

<details>
<summary><h3>14. 프론트엔드 화면 설계 변경</h3></summary>

<br>

### 화면 구현 상태

| 화면 ID | 설계 | 실제 |
|---|---|---|
| UI-01 | Dashboard | 구현 |
| UI-02 | Upload | 구현 |
| UI-03 | Results | 구현 |
| UI-04 | Detail | 구현 |
| UI-05 | Analytics | 구현 |
| UI-06 | Monitoring | 구현 |

6개 화면 모두 구현되었지만 세부 구성은 변경되었다.

---

### 주요 변경 사항

**대시보드**

설계

- KPI 5개
- WebSocket 실시간
- 시스템 상태

실제

- KPI 4개
- WebSocket 미구현
- 상태 표시 미구현

---

**Upload 화면**

추가 기능

- Drag & Drop
- 이미지 미리보기

제거 기능

- source
- lotId

---

**Results 화면**

설계

- 다중 필터
- inferenceTimeMs 표시

실제

- 결함 유형 토글 필터
- CSV Export 추가

---

**Detail 화면**

설계

- 확률 분포 차트
- 원본 이미지

실제

- Confidence Bar
- 확률 분포 미구현

---

**Analytics 화면**

추가 기능

- 결함 유형 컬러 시스템
- 분포 테이블

---

**Monitoring 화면**

Grafana iframe 방식 구현

```
Cluster
Application
Logs
```

</details>

<br>




<br>