# Tech Stack Selection Rationale

## Why these choices

<br>

- On-Prem + ARM64(Apple Silicon) + 멀티노드 환경에서 운영 가능한 PoC를 빠르게 재현하기 위해 경량/표준/통합성을 우선했습니다.
- 실물 웨이퍼/장비 부재 제약을 보완하기 위해 WM-811K(LSWMD) 공개 데이터셋 기반 디지털 트윈 파이프라인을 전제로 설계했습니다.
- 운영형 요구(자동배포/GitOps/보안/장애내성/관측/확장)를 끝까지 증빙하는 것을 목표로 했습니다.

<br>

---

## Decision Drivers

<br>

| Driver | What we must prove | Implication |
|---|---|---|
| On-Prem + ARM64 VM | 작은 리소스에서 멀티노드 운영 가능 | 경량 K8s(k3s), 단순 설치/운영 도구 우선 |
| GitOps Reproducibility | Git 기준 배포/롤백의 일관성 | Helm + Argo CD + GitLab CI/Registry |
| Security Baseline | 최소권한/암호화/네트워크 통제 | Secret/SealedSecret, RBAC, NetworkPolicy, TLS Termination |
| Reliability | 장애 전파 최소화 + 운영 안정성 검증 | Multi-replica + HPA + Probe + Circuit Breaker/Retry |
| Observability | 보이는 운영 (지표 기반) | Prometheus/Grafana + Alertmanager/Slack |
| Data Persistence | 이미지/추론결과 영속화 | MinIO(S3), MySQL(JPA) |

<br>

---

## Tech Stack 선정 근거


### 인프라
| Layer | Tech | 책임 | 선정 근거 |
|---|---|---|---|
| Orchestration | ![k3s](https://img.shields.io/badge/k3s-326CE5?style=flat-square&logo=kubernetes&logoColor=white) | 멀티노드 Kubernetes 클러스터 구성/운영 | 경량 배포로 온프레미스 VM에서 멀티노드 구성에 적합 |
| CNI / Network | ![Calico](https://img.shields.io/badge/Calico-EE0000?style=flat-square&logo=calico&logoColor=white) | Pod 네트워크 + NetworkPolicy 기반 트래픽 제어 | 멀티노드 환경에서 정책 기반 제어 지원에 유리 |
| Ingress | ![NGINX Ingress](https://img.shields.io/badge/NGINX_Ingress-009639?style=flat-square&logo=nginx&logoColor=white) | 외부 트래픽 진입점(라우팅), TLS Termination | K8s Ingress 운영 표준에 가깝고 리버스 프록시 성능이 우수 |
| Autoscaling | ![HPA](https://img.shields.io/badge/HPA-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![metrics-server](https://img.shields.io/badge/metrics--server-326CE5?style=flat-square&logo=kubernetes&logoColor=white) | 부하 기반 replica 자동 확장/축소 | 운영형 스케일링 검증을 위한 기본 구성요소 |

<br/>

### 배포
| Layer | Tech | 책임 | 선정 근거 |
|---|---|---|---|
| Packaging | ![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white) | 배포 템플릿(Chart) + 환경별 values 관리 | 재현성과 유지보수성을 높이는 배포 표준화 |
| GitOps CD | ![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white) | Git 기준 선언형 배포, Auto Sync/롤백 흐름 | GitOps 표준 도구로 운영 자동화에 적합 |
| CI | ![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white) ![Runner](https://img.shields.io/badge/Runner-FC6D26?style=flat-square&logo=gitlab&logoColor=white) | 빌드/테스트/이미지 푸시 자동화 | Pipeline as Code로 배포 흐름 표준화 가능 |
| Registry | ![GitLab Registry](https://img.shields.io/badge/GitLab_Registry-FC6D26?style=flat-square&logo=gitlab&logoColor=white) | 컨테이너 이미지 저장/배포 연계 | CI/CD와 통합된 사설 레지스트리 운영에 적합 |

<br/>

### 관측
| Layer | Tech | 책임 | 선정 근거 |
|---|---|---|---|
| Metrics | ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) | 노드/Pod/서비스 메트릭 수집 | K8s 환경 표준에 가까운 Pull 기반 수집/PromQL |
| Visualization | ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) | 대시보드 시각화 및 알림 통합 | 실시간 대시보드 구성과 운영 공유에 유리 |

<br/>

### 데이터
| Layer | Tech | 책임 | 선정 근거 |
|---|---|---|---|
| Object Storage | ![MinIO](https://img.shields.io/badge/MinIO-C72E49?style=flat-square&logo=minio&logoColor=white) | 이미지/아티팩트 객체 저장(S3 호환) | 온프레미스에서 S3 호환 객체 스토리지를 경량으로 운영 |
| DB | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) | 추론 결과/메타데이터 영속 저장 | 트랜잭션 안정성과 Spring Boot(JPA) 연동이 용이 |

<br/>

### 애플리케이션
| Layer | Tech | 책임 | 선정 근거 |
|---|---|---|---|
| AI Serving | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) | CNN 추론 API 서빙(멀티 레플리카) | 경량 서빙에 적합, 배포 단위 분리에 유리 |
| Backend | ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) | 품질검사 흐름 오케스트레이션/API | 서비스 구조화 및 운영 관점 확장에 유리 |
| Frontend | ![React](https://img.shields.io/badge/React_(Vite)-61DAFB?style=flat-square&logo=react&logoColor=black) | 결과 조회/시각화 대시보드 UI | SPA/컴포넌트 기반으로 실시간 UI 확장에 유리 |

<br/>

### 보안
| Layer | Tech | 책임 | 선정 근거 |
|---|---|---|---|
| Secret 관리 | ![K8s Secret](https://img.shields.io/badge/K8s_Secret-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Sealed Secrets](https://img.shields.io/badge/Sealed_Secrets-326CE5?style=flat-square&logo=kubernetes&logoColor=white) | 민감정보 GitOps 운영(암호화/복호화 흐름) | GitOps 환경에서 시크릿을 안전하게 버전관리하기 위함 |
| Access Control | ![RBAC](https://img.shields.io/badge/RBAC-Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) | 최소권한 기반 리소스 접근 제어 | Kubernetes 표준 접근제어로 운영 통제에 적합 |
| TLS | ![TLS](https://img.shields.io/badge/TLS-NGINX_Ingress-009639?style=flat-square&logo=nginx&logoColor=white) | 외부 트래픽 암호화(셀프사인 → 확장 가능) | 실습/운영 난이도가 낮고 온프레미스에 현실적 |

<br/>

---

## Additional Components 

### Runtime / Storage / Web
| Layer | Tech | 책임 | 선정 근거 |
|---|---|---|---|
| Container Build/Debug | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) | 이미지 빌드/디버깅 생산성 | ARM64 포함 다양한 환경에서 빌드/디버깅 생산성이 높음 |
| PVC Provisioner | ![local-path](https://img.shields.io/badge/local--path--provisioner-k3s-326CE5?style=flat-square&logo=kubernetes&logoColor=white) | 테스트 환경 PVC 빠른 구성 | PoC 환경에서 외부 스토리지 없이 PVC 구성 용이 |
| Web Server (UI) | ![Nginx](https://img.shields.io/badge/Nginx-Web_Server-009639?style=flat-square&logo=nginx&logoColor=white) | 정적 파일 서빙 + 캐싱 | UI 배포 시 정적 파일 서빙 최적화 |

<br>

### Reliability / Realtime / Ops
| Layer | Tech | 책임 | 선정 근거 |
|---|---|---|---|
| Resilience (Backend) | ![Resilience4j](https://img.shields.io/badge/Resilience4j-CB%2FRetry%2FTimeout-6DB33F?style=flat-square) | 장애 전파 차단(CB/Retry/Fallback) | AI/스토리지 장애 시 서비스 영향 최소화 |
| Realtime UI | ![WebSocket](https://img.shields.io/badge/WebSocket-STOMP-9B51E0?style=flat-square) | 추론 결과 실시간 반영 | 대시보드 실시간 업데이트에 적합 |
| Alerting (Optional) | ![Alertmanager](https://img.shields.io/badge/Alertmanager-Slack-FF4A4A?style=flat-square) | 알람 → Slack 수신 | 운영형 알림 흐름 검증(선택) |
| Simulator Ingestion (Optional) | ![CronJob](https://img.shields.io/badge/CronJob-Simulator-555?style=flat-square) | 자동 업로드/파이프라인 구동 | MANUAL/CRONJOB/SIMULATOR 입력 소스 확장(선택) |
| Retention (Optional) | ![CronJob](https://img.shields.io/badge/CronJob-Retention-555?style=flat-square) | 오브젝트/레코드 정리 | 장기 운영 시 저장소 관리(선택) |


---

## Data & Model Choices
| Item | Decision | Rationale |
|---|---|---|
| Dataset | WM-811K (LSWMD), 9-class | 공개 데이터 기반 디지털 트윈 PoC 재현 |
| Input/Output | 26×26×3 RGB → 9-class 확률 | 경량 입력 기반 실시간 분류 |
| Framework/Serving | TF/Keras + FastAPI + H5 | 경량 서빙/배포 단위 분리/버전 관리 용이 |

---

## Ops Notes (운영 전제/스코프)
- GitLab/Registry는 클러스터와 분리된 외부(별도 서버)에서 운영하고, Runner만 클러스터에서 Job을 수행합니다.
- PoC 범위에서는 DB(MySQL) 단일 인스턴스를 기본으로 두고, 장애/백업·복구 시나리오는 별도 문서로 관리합니다.
- 보안은 Ingress TLS Termination + SealedSecret + RBAC + NetworkPolicy의 기본기 적용을 우선합니다.