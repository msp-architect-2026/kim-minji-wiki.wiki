
> 본 문서는 ARM64 기반 온프레미스 k3s 멀티노드 환경에서  
> 웨이퍼 결함 분류 AI 서비스가 **이미지 업로드 → AI 추론 → 데이터 저장 → 분석 → 운영 관측**까지  
> 일관된 흐름으로 동작하도록 정의한 운영 절차 문서이다.

본 운영 시나리오는 다음 운영 기준을 포함한다.

- ARM64 환경 기반 컨테이너 빌드 및 배포 전략
- Namespace 및 Node 기반 워크로드 격리 전략
- GitOps 기반 배포 및 롤백 전략
- AI 모델 버전 관리 및 교체 방식
- 데이터 보존 및 정리 정책
- 장애 대응 및 운영 관측 시나리오

---

<details>
<summary><h3>1. 정상 운영 시나리오 (End-to-End)</h3></summary>

<br>

### 이미지 업로드 및 AI 추론 흐름

사용자가 웨이퍼 이미지를 업로드하면 시스템은 다음 단계로 처리된다.

| Step | 처리 단계 | 구성 요소 |
|---:|---|---|
| 1 | 사용자가 웹 UI에서 웨이퍼 이미지를 업로드 | React Frontend |
| 2 | Backend가 파일 형식 및 크기를 검증 | Spring Boot |
| 3 | 원본 이미지를 Object Storage에 저장 | MinIO |
| 4 | Backend가 AI Serving API에 추론 요청 전달 | Spring Boot → FastAPI |
| 5 | AI 모델이 결함 유형을 분류 | FastAPI AI Serving |
| 6 | 추론 결과와 메타데이터를 저장 | MySQL |
| 7 | 결과를 Frontend로 반환하여 UI에 표시 | React |

---

### 서비스 내부 통신 구조

```text
React Frontend
        ↓
Spring Boot Backend
        ↓
FastAPI AI Serving
        ↓
MinIO (이미지 저장)
        ↓
MySQL (메타데이터 저장)
```

</details>

<br>

<details>
<summary><h3>2. Namespace 기반 운영 격리 전략</h3></summary>

<br>

### Namespace 역할 분리

| Namespace | 역할 |
|---|---|
| application | 사용자 요청 처리 (Frontend / Backend) |
| ai-serving | AI 추론 서비스 |
| storage | 데이터 저장 계층 (MySQL / MinIO) |
| monitoring | 관측 스택 (Prometheus / Grafana / Loki) |
| infra | Ingress 및 네트워크 구성 |
| gitops | ArgoCD GitOps 관리 |

---

### 격리 효과

Namespace 분리를 통해 다음과 같은 운영 이점을 확보한다.

- 장애 전파 범위 최소화
- 운영 영역별 접근 제어 가능
- 모니터링 및 로그 분석 영역 분리

---

### 장애 격리 예시

| 장애 유형 | 영향 범위 | 대응 |
|---|---|---|
| AI Serving 장애 | 추론 실패 | Circuit Breaker 동작 |
| Monitoring 장애 | 메트릭 수집 중단 | 서비스 영향 없음 |
| Storage 장애 | 데이터 저장 실패 | 백업 복구 수행 |

</details>

<br>

<details>
<summary><h3>3. Node 기반 워크로드 격리</h3></summary>

<br>

### AI 전용 노드 배치 전략

AI Serving 워크로드는 전용 노드에 스케줄링한다.

```yaml
nodeSelector:
  kubernetes.io/hostname: k3s-ai2
```

---

### 격리 목적

- AI 추론 CPU 부하가 Application 서비스에 영향을 주지 않도록 방지
- 향후 GPU 노드 확장 가능성 확보
- 워크로드 스케줄링 안정성 확보

</details>

<br>

<details>
<summary><h3>4. ARM64 온프레미스 운영 고려사항</h3></summary>

<br>

본 시스템은 Apple Silicon 기반 ARM64 환경에서 운영된다.

### ARM64 이미지 빌드 전략

```bash
kaniko build
--platform linux/arm64
```

---

### ARM 환경 고려 사항

- x86 기반 이미지는 실행 불가
- ARM64 기반 이미지 빌드 필요
- 일부 라이브러리 ARM 호환성 확인 필요

---

### k3s 선택 이유

k3s를 선택한 이유는 다음과 같다.

- 경량 Kubernetes 배포판
- 낮은 메모리 오버헤드
- 단일 바이너리 설치 가능
- ARM 환경 공식 지원

</details>

<br>

<details>
<summary><h3>5. AI 모델 운영 시나리오</h3></summary>

<br>

### 모델 저장 구조

AI 모델 파일은 Object Storage에 저장된다.

```text
MinIO Bucket
wafer-model
 └ wafer_defect_model.h5
```

---

### 모델 로딩 방식

AI Serving Pod는 시작 시 다음 과정을 수행한다.

1. Pod 시작
2. MinIO에서 모델 파일 다운로드
3. 메모리에 모델 로드
4. 추론 요청 처리

이 방식은 **Lazy Loading 방식**으로 운영된다.

---

### 모델 교체 흐름

모델 버전 교체는 다음 절차로 수행한다.

| Step | 작업 |
|---:|---|
| 1 | 새로운 모델 파일을 MinIO 버킷에 업로드 |
| 2 | AI Serving Pod 재시작 |
| 3 | Pod 시작 시 새 모델 로딩 |

---

### 모델 롤백

이전 모델 파일로 교체 후 Pod 재시작으로 롤백 가능하다.

</details>

<br>

<details>
<summary><h3>6. 데이터 보존 및 관리 정책</h3></summary>

<br>

### 데이터 저장 구조

| 데이터 유형 | 저장 위치 |
|---|---|
| 원본 이미지 | MinIO |
| 추론 결과 | MySQL |

---

### 데이터 테이블 구조

```text
wafer_image
```

| 컬럼 | 설명 |
|---|---|
| id | 레코드 ID |
| filename | 원본 파일명 |
| filepath | MinIO object key |
| prediction | 예측 결과 |
| confidence | 신뢰도 |
| createdAt | 생성 시간 |

---

### PoC 운영 정책

PoC 환경에서는 자동 데이터 정리 정책을 적용하지 않는다.

운영 환경에서는 다음 정책을 적용할 수 있다.

- 이미지 보관 기간 정책
- 데이터 보관 기간 정책
- 오래된 데이터 자동 삭제

</details>

<br>

<details>
<summary><h3>7. GitOps 기반 배포 시나리오</h3></summary>

<br>

### 배포 흐름

```text
Developer
   ↓
Git Push
   ↓
GitLab CI
   ↓
Container Build (Kaniko ARM64)
   ↓
GitLab Registry
   ↓
Helm values 업데이트
   ↓
ArgoCD Sync
   ↓
k3s Deployment
```

---

### 배포 단계

| Step | 작업 |
|---:|---|
| 1 | Developer Git Push |
| 2 | GitLab CI에서 이미지 빌드 |
| 3 | GitLab Registry 이미지 Push |
| 4 | Helm values.yaml 업데이트 |
| 5 | ArgoCD Sync |
| 6 | Rolling Update 배포 |

---

### 배포 검증

배포 후 다음 항목을 확인한다.

```bash
kubectl get pods -A
```

확인 항목

- Pod 상태 정상
- CrashLoopBackOff 없음
- HPA 동작 정상
- 메트릭 수집 정상

</details>

<br>

<details>
<summary><h3>8. 장애 대응 시나리오</h3></summary>

<br>

### AI Serving 장애

대응 절차

1. Circuit Breaker 동작
2. Pod 상태 확인
3. 로그 분석

```bash
kubectl logs ai-serving-pod
```

---

### 스토리지 장애

| 서비스 | 대응 |
|---|---|
| MySQL | 백업 복구 |
| MinIO | 스토리지 상태 확인 |

---

### 모니터링 장애

Prometheus 또는 Grafana 장애 발생 시

- 서비스 운영은 유지
- 모니터링 기능만 제한

</details>

<br>

<details>
<summary><h3>9. 운영 관측 (Observability)</h3></summary>

<br>

운영 상태는 다음 도구를 통해 관측한다.

| 도구 | 역할 |
|---|---|
| Prometheus | 메트릭 수집 |
| Grafana | 대시보드 시각화 |
| Loki | 로그 수집 |

---

### 관측 대상

- Node CPU / Memory
- Pod 상태
- Backend 요청 처리율
- AI 추론 응답시간
- 서비스 에러율

</details>

<br>

<details>
<summary><h3>10. 운영 체크리스트</h3></summary>

<br>

운영자는 다음 항목을 주기적으로 확인한다.

| 항목 | 확인 방법 |
|---|---|
| Pod 상태 | kubectl get pods |
| Node 리소스 | Grafana Dashboard |
| 에러 로그 | Loki |
| AI 응답시간 | Prometheus |

</details>

<br>