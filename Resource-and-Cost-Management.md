
## ▍요약

본 문서는 웨이퍼 결함 분류 AI 시스템의  
온프레미스 ARM64 멀티노드 k3s 환경에서  
리소스(CPU/Memory/Storage/GPU) 사용을 최적화하고  
운영 비용을 통제하기 위한 전략을 정의한다.

<br>

PoC 환경이지만 실제 운영을 가정하여  
리소스 요청(Requests) / 제한(Limits),  
HPA 기반 자동 확장,  
스토리지 사용량 관리,  
노드 자원 분배 전략을 체계적으로 설계한다.

<br>

- Namespace 단위 리소스 격리
- Requests / Limits 기반 안정성 확보
- HPA 기반 자동 확장 전략
- 스토리지 사용량 모니터링
- 노드별 역할 기반 자원 분배
- 불필요 리소스 제거 및 최적화 전략

---

<details>
<summary><h3>1. 리소스 관리 기본 원칙</h3></summary>

| 원칙 | 설명 |
|------|------|
| 격리 우선 | Namespace 별 자원 분리 |
| 예측 가능성 | Requests 명시 필수 |
| 과도한 오버스펙 지양 | Limits 합리적 설정 |
| 자동 확장 | HPA 기반 부하 대응 |
| 모니터링 기반 조정 | Metrics 기반 튜닝 |

</details>

<br>
<br>

<details>
<summary><h3>2. 노드 역할 기반 자원 분배 전략</h3></summary>

### ▍노드 역할 구분

| Node | 역할 | 주요 워크로드 |
|------|------|----------------|
| Control Plane | 클러스터 관리 | CoreDNS, Metrics, Ingress |
| App Node | Backend/Frontend | Spring Boot, React |
| AI Node | 추론 전용 | FastAPI, Model |
| Infra Node | 모니터링/CI | Prometheus, Grafana, GitLab Runner |

### ▍노드 분리 목적

- AI 추론 과부하가 App Layer에 영향 주지 않도록 분리
- 모니터링 스택이 서비스 리소스를 잠식하지 않도록 격리
- 장애 발생 시 영향 범위 최소화

</details>

<br>
<br>

<details>
<summary><h3>3. Kubernetes Requests / Limits 전략</h3></summary>

### ▍Backend (Spring Boot)

| 항목 | Requests | Limits |
|------|----------|--------|
| CPU | 250m | 500m |
| Memory | 512Mi | 1Gi |

<br>

### ▍AI Serving (FastAPI)

| 항목 | Requests | Limits |
|------|----------|--------|
| CPU | 500m | 1500m |
| Memory | 1Gi | 2Gi |

<br>

### ▍MySQL

| 항목 | Requests | Limits |
|------|----------|--------|
| CPU | 500m | 1 |
| Memory | 1Gi | 2Gi |

<br>

### ▍전략

- Requests는 안정 실행 최소 보장
- Limits는 노드 자원 초과 방지
- 모니터링 후 조정 (과도한 Throttling 발생 시 재설정)

<br>

</details>

<br>
<br>

<details>
<summary><h3>4. HPA 기반 자동 확장 전략</h3></summary>

### ▍적용 대상

- AI Serving (추론 서비스)


### ▍HPA 기준

| 항목 | 기준 |
|------|------|
| CPU Utilization | 70% 이상 |
| 최소 Replica | 1 |
| 최대 Replica | 3 (PoC 기준) |

### ▍전략 목적

- 피크 트래픽 대응
- 평균 비용 최소화
- 유휴 상태 시 리소스 절감

</details>

<br>
<br>

<details>
<summary><h3>5. 스토리지 관리 전략</h3></summary>

### ▍MySQL 데이터 증가 관리

| 항목 | 전략 |
|------|------|
| 통계 데이터 | 일정 기간 이후 Archive |
| 로그 테이블 | 자동 정리 |
| 인덱스 최적화 | 성능 저하 방지 |

### ▍MinIO 객체 관리

| 항목 | 전략 |
|------|------|
| 이미지 원본 | 필요 시 Lifecycle 정책 |
| 중복 데이터 | 해시 기반 중복 방지 |
| 백업 공간 | 별도 디렉토리 분리 |

</details>

<br>
<br>

<details>
<summary><h3>6. 모니터링 기반 리소스 튜닝</h3></summary>

### ▍확인 지표

| 지표 | 도구 |
|------|------|
| CPU 사용률 | Prometheus |
| Memory 사용률 | Grafana |
| HPA 동작 여부 | kubectl get hpa |
| Pod Restart | kubectl get pods |

### ▍튜닝 절차

1. 평균 사용률 확인
2. Throttling 여부 분석
3. Requests/Limits 조정
4. 재배포 후 재측정

</details>

<br>
<br>

<details>
<summary><h3>7. 비용 관리 전략 (온프레미스 기준)</h3></summary>

### ▍비용 구성 요소

| 항목 | 설명 |
|------|------|
| 하드웨어 비용 | Mac ARM64 장비 |
| 전력 비용 | 서버 상시 운영 |
| 스토리지 비용 | 로컬/외부 스토리지 |
| 운영 시간 비용 | 관리 인력 시간 |

### ▍비용 최적화 전략

- AI Node만 고성능 유지
- Infra 서비스 최소 리소스 운영
- 불필요 Replica 제거
- 로그 보관 기간 제한
- 비활성 환경 종료 (Dev/Test)

</details>

<br>
<br>

<details>
<summary><h3>8. 리소스 초과 시 대응 전략</h3></summary>

### ▍CPU 과부하

- HPA 확장 여부 확인
- Replica 증가
- 추론 요청 Rate 제한

### ▍Memory 부족

- 메모리 Leak 여부 확인
- Limits 상향 또는 코드 최적화

### ▍디스크 부족

- 오래된 백업 제거
- 로그 정리
- MinIO Lifecycle 적용

</details>

<br>
<br>

<details>
<summary><h3>9. 리소스 검증 체크리스트</h3></summary>

| 항목 | 기준 |
|------|------|
| Pod OOM 발생 여부 | 없음 |
| CPU Throttling | 과도하지 않음 |
| 평균 사용률 | 40~70% 유지 |
| HPA 정상 동작 | Yes |
| 노드 자원 여유 | 20% 이상 |

</details>

<br>
<br>

