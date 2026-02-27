
## ▍전체 Phase 요약

| Phase | 핵심 목표 | 주요 산출물 |
|-------|------------|--------------|
| Phase 1 | 멀티노드 인프라 구축 | k3s 클러스터 및 기본 네임스페이스 구조 |
| Phase 2 | AI 서빙 및 애플리케이션 통합 | End-to-End 추론 흐름 완성 |
| Phase 3 | GitOps 배포 자동화 | CI/CD + ArgoCD 자동 배포 체계 |
| Phase 4 | 고가용성 및 보안 강화 | HPA, RBAC, NetworkPolicy 적용 |
| Phase 5 | 모니터링 및 운영 검증 | Prometheus/Grafana 기반 운영 가시성 확보 |



---

<details>
<summary><h3>Phase 1 — 기반 설계 및 환경 구축</h3></summary>

### ▍목표
멀티노드 k3s 클러스터 기반 온프레미스 환경을 구성한다.

### ▍주요 작업

- k3s 멀티노드 클러스터 구성
- Calico CNI 적용
- AI 서빙 전용 노드 설정
- local-path-provisioner 스토리지 구성
- Nginx Ingress Controller 설치
- Namespace 분리 구조 설계

</details>



<details>
<summary><h3>Phase 2 — AI 서빙 및 애플리케이션 계층 구현</h3></summary>

### ▍목표
AI 추론 서비스와 API 계층을 통합하여 End-to-End 흐름을 완성한다.

### ▍주요 작업

- CNN 9-Class 모델 패키징
- FastAPI 추론 서버 구현
- Spring Boot API 구현
- Simulator CronJob 구현
- React Dashboard 구현 + Slack 알림 연동
- MinIO / MySQL 연동

</details>



<details>
<summary><h3>Phase 3 — GitOps 기반 배포 자동화</h3></summary>

### ▍목표
선언형 배포 구조 및 CI/CD 자동화를 확립한다.

### ▍주요 작업

- GitLab CI/CD 구성
- Docker 이미지 자동 빌드
- Helm Chart 템플릿화
- ArgoCD Auto Sync 구성

</details>


<details>
<summary><h3>Phase 4 — 고가용성 및 보안 강화</h3></summary>

### ▍목표
운영 환경을 가정한 확장성과 안정성을 검증한다.

### ▍주요 작업

- Multi-Replica 구성
- HPA 적용
- RBAC 및 Sealed Secrets 적용
- NetworkPolicy 구성
- Circuit Breaker 적용

</details>



<details>
<summary><h3>Phase 5 — 관측 및 운영 검증</h3></summary>

### ▍목표
모니터링 기반 운영 가시성을 확보한다.

### ▍주요 작업

- Prometheus 메트릭 수집
- Grafana 대시보드 구성
- 장애 시나리오 테스트
- 백업/복구 검증

</details>