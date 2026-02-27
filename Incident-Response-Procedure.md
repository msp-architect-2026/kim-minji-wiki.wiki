## ▍요약

본 문서는 웨이퍼 결함 분류 AI 시스템에서 장애 발생 시  
**탐지 → 분류 → 대응 → 복구 → 회고**까지의 표준 절차를 정의한다.

PoC 범위이지만 실제 운영을 가정한 체계적 대응 흐름을 유지한다.

- 계층별 대응 체계
- 심각도(P1~P4) 기반 대응 우선순위
- GitOps 기반 롤백 전략
- AI / Storage / Application 분리 대응
- 재발 방지 및 회고 포함

---

<details>
<summary><h3>1. 장애 대응 기본 원칙</h3></summary>

<br>

| 원칙 | 설명 |
|---|---|
| 신속 탐지 | Prometheus/Grafana/Health Check 기반 |
| 영향 최소화 | Namespace/Node 격리 기반 |
| 롤백 우선 | 배포 이슈 시 즉시 복구 |
| 원인 분석 | 증상 해결 후 Root Cause 분석 |
| 문서화 | 트러블슈팅 문서에 기록 |

<br>

</details>

<br>

<details>
<summary><h3>2. 장애 등급 정의</h3></summary>

<br>

| 등급 | 기준 | 예시 | 대응 시간 |
|---|---|---|---|
| P1 | 전체 서비스 중단 | Ingress 불능, DB 완전 다운 | 즉시 |
| P2 | 주요 기능 불가 | AI 추론 실패 | 1시간 이내 |
| P3 | 부분 기능 오류 | 통계 API 오류 | 당일 처리 |
| P4 | 경미한 오류 | 로그 경고 증가 | 스프린트 반영 |

<br>

</details>

<br>

<details>
<summary><h3>3. 표준 장애 대응 절차 (Flow)</h3></summary>

<br>

이상 탐지 <br>
↓ <br>
장애 등급 분류 (P1~P4) <br>
↓ <br>
영향 범위 확인 <br>
↓ <br>
즉시 조치 (Rollback / Restart / Scale) <br>
↓ <br>
정상화 확인 <br>
↓ <br>
원인 분석 <br>
↓ <br>
재발 방지 조치 <br>

<br>

</details>

<br>

<details>
<summary><h3>4. 계층별 대응 절차</h3></summary>

### ▍Application 장애 (Spring Boot / React)

### 주요 증상
- API 500 오류 증가
- `/api/health` DOWN
- WebSocket 미동작

### 1차 확인

```bash
kubectl get pods -n application
kubectl logs <pod> -n application
kubectl describe pod <pod> -n application
```

### 즉시 조치

상황 | 조치
-- | --
CrashLoopBackOff | Pod 재기동 확인
배포 직후 오류 | ArgoCD Rollback
DB 연결 실패 | DB 상태 점검

### 복구 확인
* /api/health 정상
* 이미지 업로드 테스트 성공
* WebSocket 실시간 반영 확인

<br>

### ▍AI Serving 장애 (FastAPI)

### 주요 증상
- /predict 500 증가
- 추론 시간 급증
- HPA 과도한 확장

### 1차 확인

```bash
kubectl get pods -n ai-serving
kubectl logs <pod> -n ai-serving
kubectl get hpa -n ai-serving
```

### 즉시 조치

상황 | 조치
-- | --
모델 로딩 실패 | Pod 재기동
CPU 과부하 | Replica 수 증가 확인
배포 후 문제 | 이전 모델로 Rollback

### 복구 확인
* /health/ready 정상
* 평균 inference_time 정상 범위

<br>

### ▍Storage 장애 (MySQL / MinIO)

### 주요 증상
- 결과 저장 실패
- DB connection timeout
- 이미지 업로드 실패

### 1차 확인

```bash
kubectl get pods -n storage
kubectl logs <pod> -n storage
```

### 즉시 조치

상황 | 조치
-- | --
MySQL 다운 | Pod 상태 확인 후 재기동
PVC 문제 | Volume 상태 확인
MinIO 접근 실패 | Access Key 확인

### 복구 확인
* DB 쿼리 정상
* 이미지 업로드 성공

<br>

### ▍Ingress / 네트워크 장애

### 주요 증상
- 외부 접속 불가
- TLS 오류
- 특정 API만 404

### 1차 확인

```bash
kubectl get ingress -n infra
kubectl describe ingress <name> -n infra
```

### 즉시 조치

상황 | 조치
-- | --
TLS 오류 | Secret 재확인
Path 오류 | Helm values 점검
서비스 연결 실패 | Service/Endpoint 확인

<br>

</details>

<br>

<details>
<summary><h3>5. GitOps 기반 롤백 절차</h3></summary>

### ▍ArgoCD 롤백
1. ArgoCD UI 접속 <br>
2. Application 선택 <br>
3. History 확인 <br>
4. 이전 Revision 선택 <br>
5. Rollback 실행 <br>

### ▍CLI 기반 확인

```bash
kubectl get pods -A
```

### ▍롤백 기준

상황 | 롤백 여부
-- | --
배포 직후 오류 발생 | 즉시 롤백
모델 교체 후 오류 | 이전 모델 복귀
설정 변경 후 장애 | 이전 values 복구

<br>

</details>

<br>

<details>
<summary><h3>6. 장애 보고 템플릿</h3></summary>

### Incident Report

발생 일시: <br>
등급: <br>
영향 범위: <br>
사용자 영향: <br>
원인: <br>
조치: <br>
복구 시각: <br>
재발 방지 방안: <br>

<br>

</details>

<br>

<details>
<summary><h3>7. 복구 검증 체크리스트</h3></summary>

항목 | 확인 기준
-- | --
Pod 상태 | Running
Health Endpoint | 정상
AI 추론 | 정상
DB 저장 | 정상
WebSocket | 정상
HPA | 정상
Metrics 수집 | 정상

<br>

</details>

<br>

<details>
<summary><h3>8. 재발 방지 전략</h3></summary>

영역 | 개선 전략
-- | --
배포 | Canary 전략 도입 가능
AI | 모델 성능 사전 검증
Storage | 백업 자동화
Monitoring | Alert Rule 강화
리소스 | Requests/Limits 조정

<br>

</details>


<br>