
<br>

| 영역 | 링크 | 포함 범위 |
|---|---|---|
| 🧱 인프라 | [Kubernetes](https://github.com/msp-architect-2026/kim-minji/wiki/Kubernetes) | Ingress / DNS / NetworkPolicy / k3s / 노드 |
| 🧪 파이프라인 | [GitLab CI, ArgoCD](https://github.com/msp-architect-2026/kim-minji/wiki/GitLab-CI,-ArgoCD) | Runner / Registry / Deploy / Sync / Rollback |
| 🧩 애플리케이션 | [Spring Boot (Application)](https://github.com/msp-architect-2026/kim-minji/wiki/Spring-Boot-(Application)) | API / WebSocket / 오류코드 / 성능 |
| 🤖 AI | [FastAPI (AI Serving)](https://github.com/msp-architect-2026/kim-minji/wiki/FastAPI-(AI-Serving)) | 모델 로딩 / 추론 지연 / OOM / 버전 |
| 🗄️ 스토리지 | [Storage (MySQL, MinIO)](https://github.com/msp-architect-2026/kim-minji/wiki/Storage(MySQL,MinIO)) | DB 연결 / 업로드 / Presigned URL / 권한 |
| 📈 모니터링 | [monitoring](https://github.com/msp-architect-2026/kim-minji/wiki/monitoring) | Prometheus / Grafana / Alert / Scrape |


<br>

---

<details>
<summary><h3>1. 트러블슈팅 작성 원칙</h3></summary>

<br>

| 원칙 | 설명 |
|---|---|
| 재현 가능성 | 동일 문제 재현 가능하도록 상세 기록 |
| 원인 중심 | 증상이 아닌 Root Cause 분석 |
| 계층 분리 | Application / AI / Infra / Storage 구분 |
| 회고 포함 | 재발 방지 방안 명시 |
| 명령어 기록 | 실제 사용한 kubectl/log 명령 포함 |

<br>

</details>

<br>

<details>
<summary><h3>2. 트러블슈팅 분류 체계</h3></summary>

<br>

| 분류 | 예시 영역 |
|---|---|
| Kubernetes | Pod CrashLoop, HPA 미동작 |
| CI/CD | 이미지 빌드 실패, ArgoCD Sync 오류 |
| Application | API 500 오류, DB 연결 실패 |
| AI Serving | 모델 로딩 실패, 추론 타임아웃 |
| Storage | MySQL 접속 오류, MinIO 업로드 실패 |
| Network | Ingress 라우팅 오류, DNS 문제 |
| Resource | CPU 부족, 메모리 OOM |

<br>

</details>

<br>

<details>
<summary><h3>3. 트러블슈팅 기록 템플릿</h3></summary>

> 아래 템플릿을 복사하여 각 이슈별로 작성한다.

<br>

### Issue-XX: (문제 제목)

### 1️⃣ 발생 일시
- YYYY-MM-DD HH:MM

### 2️⃣ 발생 위치
- Namespace:
- Pod:
- 서비스 계층: (Application / AI / Storage / Infra)

### 3️⃣ 증상 (Symptoms)
- 사용자 관점:
- 시스템 로그:
- 에러 메시지:

### 4️⃣ 재현 방법
1.
2.
3.

### 5️⃣ 원인 분석 (Root Cause)
- 직접 원인:
- 간접 원인:
- 구조적 원인:

### 6️⃣ 해결 방법 (Resolution)
- 적용 조치:
- 수정 파일:
- 변경된 설정:

### 7️⃣ 검증 방법
- 확인 명령어:
- 정상 동작 확인 결과:

### 8️⃣ 재발 방지 대책
- 구조 개선:
- 모니터링 보완:
- 문서 업데이트:

<br>

</details>

<br>



<details>
<summary><h3>4. 장애 심각도 등급 정의</h3></summary>

<br>

| 등급 | 설명 | 대응 기준 |
|---|---|---|
| P1 | 전체 서비스 중단 | 즉시 롤백 |
| P2 | 주요 기능 장애 | 긴급 수정 |
| P3 | 일부 기능 오류 | 계획 수정 |
| P4 | 경미한 설정 오류 | 차기 스프린트 반영 |

<br>

</details>

<br>

<details>
<summary><h3>5. 명령어 기록 영역 (공통 참고)</h3></summary>

<br>

| 목적 | 명령어 |
|---|---|
| Pod 확인 | `kubectl get pods -A` |
| 상세 로그 | `kubectl logs <pod> -n <ns>` |
| Pod 상세 | `kubectl describe pod <pod> -n <ns>` |
| HPA 확인 | `kubectl get hpa -n ai-serving` |
| 이벤트 확인 | `kubectl get events -A` |

<br>

</details>

<br>