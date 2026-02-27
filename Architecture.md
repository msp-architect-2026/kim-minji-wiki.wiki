## ▍시스템 아키텍처

<p align="center">
  <img src="https://github.com/user-attachments/assets/e4cbe027-004a-49e0-9fa0-7ea83897bc88" width="80%" />
</p>

<br>

<details>
<summary><h3>설계 개요</h3></summary>

| 항목 | 내용 |
|------|------|
| 클러스터 구조 | k3s 멀티노드 클러스터 |
| 설계 목적 | 운영 안정성 확보 |
| 격리 전략 | Namespace 단위 역할 분리 |
| 핵심 목표 | 워크로드 격리 + 확장성 확보 |

<br>

</details>


<details>
<summary><h3>Namespace 분리 전략</h3></summary>

| Namespace | 구성 요소 | 역할 |
|------------|------------|--------|
| `infra` | <img src="https://img.shields.io/badge/Nginx_Ingress-009639?style=flat-square&logo=nginx&logoColor=white"/> | TLS Termination |
| `gitops` | <img src="https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white"/> | 선언형 배포 관리 |
| `application` | <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black"/> + <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white"/> | 사용자 요청 처리 |
| `ai-serving` | <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/> + <img src="https://img.shields.io/badge/HPA-326CE5?style=flat-square&logo=kubernetes&logoColor=white"/> | AI 추론 전용 계층 |
| `storage` | <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/> + <img src="https://img.shields.io/badge/MinIO-C72E49?style=flat-square"/> | 데이터 계층 |
| `monitoring` | <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white"/> + <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white"/> | 관측/모니터링 |

### Namespace 분리 효과

| 목적 | 설명 |
|------|------|
| 책임 분리 | 운영 영역 간 역할 명확화 |
| 보안 강화 | NetworkPolicy 적용 범위 분리 |
| 리소스 제어 | Namespace 단위 리소스 제한 |
| 장애 격리 | 영향 범위 최소화 |

<br>

</details>


<details>
<summary><h3>Node Topology</h3></summary>

| Node | 역할 | 주요 워크로드 |
|------|------|--------------|
| Node 1 | Control Plane + Application | Ingress, React, Spring Boot |
| Node 2 | Storage + Monitoring + CI/CD | MySQL, MinIO, Prometheus, Grafana, Runner |
| Node 3 | AI Serving 전용 노드 | FastAPI, HPA |

### 설계 목적

| 설계 의도 | 설명 |
|------------|------|
| 자원 격리 | AI 추론 워크로드 분리 |
| 성능 안정성 | 추론 계층 전용 노드 운영 |
| 확장 대비 | 향후 GPU 노드 확장 가능 |

<br>

</details>



<details>
<summary><h3>GitOps 배포 흐름</h3></summary>

| 단계 | 설명 |
|------|------|
| 1 | Developer Git Push |
| 2 | GitLab CI → Docker Build & Push |
| 3 | GitLab Registry 저장 |
| 4 | ArgoCD Sync |
| 5 | Helm 기반 선언형 배포 |

### 기대 효과

| 항목 | 효과 |
|------|------|
| 배포 자동화 | 수동 배포 제거 |
| 일관성 확보 | 선언형 인프라 유지 |
| 롤백 용이 | Git 기준 복구 가능 |

<br>

</details>


<details>
<summary><h3>Cluster-Level 트래픽 흐름</h3></summary>

| 단계 | 흐름 |
|------|------|
| 1 | 외부 요청 → `infra` (Nginx Ingress) |
| 2 | Ingress → `application` (Spring Boot) |
| 3 | Spring Boot → `ai-serving` (FastAPI) |
| 4 | FastAPI → `storage` (MySQL + MinIO) |
| 5 | Prometheus → 메트릭 수집 |
| 6 | ArgoCD → Git 상태 동기화 |

각 계층은 독립적으로 동작하면서  
Kubernetes 내부 네트워크를 통해 유기적으로 연결된다.

<br>

</details>

<br>



---

## ▍어플리케이션 흐름 아키텍처

> 실제 요청 처리 및 AI 추론 흐름

<p align="center">
  <img src="https://github.com/user-attachments/assets/fd21a064-24c8-4066-a4b9-58c2aee8c501" width="80%" />
</p>

<br>

<details>
<summary><h3>설계 개요</h3></summary>

| 설계 원칙 | 설명 |
|------------|------|
| 계층 분리 | Application ↔ AI Serving 분리 |
| 비동기 처리 | 추론 요청 분리 |
| 저장 계층 분리 | MinIO / MySQL 역할 분리 |
| 실시간 반영 | WebSocket 기반 업데이트 |
| 확장 가능 | 이벤트 기반 구조 |

<br>

</details>



<details>
<summary><h3>요청 처리 흐름</h3></summary>

| Step | 처리 |
|------|------|
| 1 | React Dashboard 이미지 업로드 |
| 2 | Spring Boot Backend 수신 |
| 3 | MinIO 원본 저장 |
| 4 | FastAPI 추론 요청 |
| 5 | CNN 9-Class 분류 |
| 6 | MySQL 결과 저장 |
| 7 | WebSocket 실시간 전송 |

<br>

</details>



<details>
<summary><h3>AI 추론 구조</h3></summary>

| 항목 | 내용 |
|------|------|
| 입력 | 26x26x3 RGB 이미지 |
| 모델 | CNN 기반 9-Class 분류 |
| 출력 | 예측 클래스 + Confidence Score |

### 추가 동작 조건

| 조건 | 동작 |
|------|------|
| Confidence ≥ 0.90 | Slack Notification 발송 |

<br>

</details>



<details>
<summary><h3>비동기 및 실시간 처리</h3></summary>

| 구성 | 설명 |
|------|------|
| REST 호출 | Spring Boot ↔ FastAPI |
| WebSocket | Dashboard 실시간 업데이트 |
| CronJob | 자동 업로드 시나리오 지원 |

<br>

</details>

<br>

