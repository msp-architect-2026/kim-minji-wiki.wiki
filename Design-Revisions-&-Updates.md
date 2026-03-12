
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


<br>