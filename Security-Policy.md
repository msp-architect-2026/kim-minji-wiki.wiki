
## ▍요약

본 시스템은 **온프레미스 ARM64 멀티노드 k3s 환경**에서 운영되는 AI 추론 플랫폼으로,  
네트워크 격리 · 접근 통제 · 비밀정보 보호 · GitOps 보안 · 노드 격리 전략을 중심으로 보안 정책을 정의한다.

PoC 범위이지만, 실제 운영 환경을 가정한 보안 기준을 적용한다.

- Namespace 기반 논리적 격리
- Secret 기반 민감 정보 관리
- Ingress TLS 적용
- 내부 통신 ClusterIP 제한
- GitOps 접근 통제
- AI 전용 노드 격리

---

<details>
<summary><h3>1. 보안 설계 원칙</h3></summary>

<br>

| 원칙 | 설명 |
|---|---|
| 최소 권한 원칙 | 필요한 범위 내에서만 접근 허용 |
| 네트워크 격리 | 외부/내부 트래픽 분리 |
| 비밀정보 분리 | Git에 비밀번호 저장 금지 |
| 계층 분리 | Application / AI / Storage 분리 |
| 추적 가능성 | model_version / request 추적 가능 |
| 선언형 통제 | GitOps 기반 변경 관리 |

<br>

</details>

<br>

<details>
<summary><h3>2. 네트워크 보안 정책</h3></summary>

<br>

### ▍외부 접근 제어

| 항목 | 정책 |
|---|---|
| 외부 접근 지점 | Ingress 단일 진입점 |
| TLS | Ingress 레벨 TLS Termination |
| 내부 서비스 | ClusterIP로 외부 노출 금지 |
| AI 서비스 | 외부 직접 접근 차단 |

<br>

### ▍내부 통신 구조

| 통신 경로 | 허용 방식 |
|---|---|
| React → Spring | Ingress 경유 |
| Spring → FastAPI | Cluster 내부 Service |
| Spring → MySQL | 내부 네트워크 |
| Spring → MinIO | 내부 네트워크 |
| Prometheus → Target | 내부 scrape |

<br>

> FastAPI는 외부에서 직접 접근하지 않도록 설계한다.

<br>

</details>

<br>

<details>
<summary><h3>3. Namespace 격리 정책</h3></summary>

<br>

| Namespace | 보안 목적 |
|---|---|
| `application` | 사용자 요청 처리 영역 |
| `ai-serving` | 추론 전용 격리 |
| `storage` | 데이터 계층 분리 |
| `monitoring` | 관측 전용 분리 |
| `infra` | Ingress/TLS 분리 |
| `gitops` | ArgoCD 접근 통제 |

<br>

### ▍설계 의도

- 장애 전파 범위 최소화
- RBAC 단위 분리 가능
- 리소스/네트워크 정책 적용 범위 분리

<br>

</details>

<br>

<details>
<summary><h3>4. Secret 및 민감정보 관리 정책</h3></summary>

<br>

### ▍저장 원칙

| 항목 | 정책 |
|---|---|
| DB 비밀번호 | Kubernetes Secret |
| MinIO Access Key | Kubernetes Secret |
| Slack Webhook | Kubernetes Secret |
| Git Token | ArgoCD Secret |

<br>

### ▍금지 사항

- Git에 평문 비밀번호 커밋 금지
- values.yaml에 민감정보 직접 저장 금지
- Docker Image 내부에 비밀정보 포함 금지

<br>

### ▍Secret 주입 방식

| 방식 | 설명 |
|---|---|
| envFrom | Secret → 환경변수 |
| Volume Mount | 파일 기반 키 주입 |
| Helm 템플릿 분리 | secret.yaml 분리 |

<br>

</details>

<br>

<details>
<summary><h3>5. AI 전용 노드 격리 정책</h3></summary>

<br>

### ▍격리 방식

| 기술 | 목적 |
|---|---|
| nodeAffinity | AI Pod 지정 노드 배치 |
| taint | 비AI 워크로드 차단 |
| toleration | AI만 허용 |

<br>

### ▍보안 효과

- AI 리소스 독점 방지
- 추론 부하가 application에 영향 차단
- 향후 GPU 노드 분리 확장 가능

<br>

</details>

<br>

<details>
<summary><h3>6. GitOps 및 배포 보안</h3></summary>

<br>

### ▍GitLab 보안

| 항목 | 정책 |
|---|---|
| Branch 보호 | main/master 보호 |
| MR 기반 배포 | 직접 push 제한 |
| CI Token | 최소 권한 |
| Registry 접근 | 프로젝트 범위 제한 |

<br>

### ▍ArgoCD 보안

| 항목 | 정책 |
|---|---|
| RBAC 적용 | 관리자/뷰어 분리 |
| Repo Credential | Secret 관리 |
| Auto Sync 통제 | 승인 기반 가능 |
| Rollback 기록 | Revision 추적 |

<br>

</details>

<br>

<details>
<summary><h3>7. 데이터 보안 정책</h3></summary>

<br>

### ▍저장 데이터 분리

| 데이터 | 저장 위치 |
|---|---|
| 원본 이미지 | MinIO |
| 추론 결과 | MySQL |
| 모델 버전 | model_info |
| 통계 | daily_stats / overall_stats |

<br>

### ▍접근 통제

- MySQL 외부 노출 금지
- MinIO 콘솔 접근 제한
- DB 계정 최소 권한 설정
- 추론 결과 변경 불가(읽기 중심 설계)

<br>

</details>

<br>

<details>
<summary><h3>8. 애플리케이션 보안 설계</h3></summary>

<br>

### ▍API 보안

| 항목 | 정책 |
|---|---|
| 입력값 검증 | 파일 타입/용량 검증 |
| 예외 처리 | 내부 오류 메시지 노출 최소화 |
| Request ID | 요청 추적 가능 |
| Circuit Breaker | 외부 장애 확산 방지 |

<br>


<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [모니터링 및 로깅 설계](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Observability-and-Monitoring) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [성능 및 확장 전략](https://github.com/msp-architect-2026/kim-minji/wiki/Performance-and-Scalability-Strategy) |

### ▍파일 업로드 보안

- 파일 확장자 및 MIME 타입 검증
- 업로드 용량 제한
- 랜덤 UUID 기반 파일명 관리
- 직접 파일 경로 노출 금지 (Presigned URL 권장)

<br>

</details>

<br>

<details>
<summary><h3>9. 관측 기반 보안 감지</h3></summary>

<br>

| 탐지 항목 | 기준 |
|---|---|
| 5xx 오류 급증 | 공격/장애 의심 |
| HPA 급격 확장 | 트래픽 이상 |
| Pod Restart 증가 | 서비스 불안정 |
| DB 연결 실패 반복 | 침해/설정 오류 |

<br>

Prometheus + Grafana를 통해  
이상 징후를 조기에 감지할 수 있도록 설계한다.

<br>

</details>

<br>





<br>

<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [모니터링 및 로깅 설계](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Observability-and-Monitoring) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [성능 및 확장 전략](https://github.com/msp-architect-2026/kim-minji/wiki/Performance-and-Scalability-Strategy) |