
## ▍요약

본 문서는 웨이퍼 결함 분류 AI 시스템 프로젝트의  
개발, 배포, 문서화, 협업 과정에서 반드시 준수해야 할  
표준 작업 규칙을 정의한다.

PoC 프로젝트이지만 실제 운영을 가정하여  
코드 품질, Git 관리, 배포 절차, 문서화 수준을  
일관되게 유지하기 위한 기준을 수립한다.

- GitOps 기반 변경 관리
- 브랜치 전략 및 커밋 규칙 정의
- 배포 전 검증 원칙
- 문서 동기화 필수화
- 리소스/보안 변경 시 검토 절차 적용

---

<details>
<summary><h3>1. 기본 원칙</h3></summary>

| 원칙 | 설명 |
|------|------|
| 변경은 기록한다 | 코드/설정 변경은 반드시 Git 반영 |
| 배포는 선언형으로 | kubectl 수동 변경 최소화 |
| 문서와 코드 동기화 | 구조 변경 시 문서 업데이트 필수 |
| 추적 가능성 유지 | 모든 변경은 이슈/릴리즈와 연결 |
| 재현 가능 환경 | 동일 환경 재구성 가능해야 함 |

</details>

<br>

<details>
<summary><h3>2. 브랜치 전략</h3></summary>



### ▍브랜치 구조

| 브랜치 | 목적 |
|--------|------|
| main | 안정 버전 |
| develop | 통합 개발 |


<br>

### ▍규칙

- main 직접 커밋 금지
- feature → develop → main 순으로 Merge
- 릴리즈 시 Git Tag 생성 (vX.X.X)

</details>

<br>

<details>
<summary><h3>3. 커밋 규칙</h3></summary>

### ▍커밋 메시지 형식

```
type: 변경 내용 요약
```

<br>

### ▍type 목록

| type | 의미 |
|------|------|
| feat | 기능 추가 |
| fix | 버그 수정 |
| refactor | 코드 구조 개선 |
| docs | 문서 수정 |
| chore | 설정/환경 변경 |
| perf | 성능 개선 |

<br>

### ▍예시

<br>

```
feat: AI 추론 결과 저장 로직 추가
fix: HPA 설정 값 수정
docs: 릴리즈 로그 업데이트
```

</details>

<br>

<details>
<summary><h3>4. 코드 작성 규칙</h3></summary>



| 항목 | 기준 |
|------|------|
| 가독성 | 의미 있는 변수명 사용 |
| 중복 제거 | 공통 로직 분리 |
| 예외 처리 | try/catch 명확히 |
| 로그 기록 | 오류 발생 시 로그 남김 |
| 테스트 가능성 | 모듈 단위 설계 |

</details>

<br>

<details>
<summary><h3>5. 배포 규칙 (GitOps 기반)</h3></summary>

### ▍배포 전 체크

- 코드 빌드 성공
- Docker 이미지 정상 생성
- Helm values 변경 검토
- 릴리즈 로그 작성

<br>

### ▍배포 절차

1. Git Push
2. ArgoCD Sync
3. Pod 상태 확인
4. Health Endpoint 확인
5. HPA 확인

<br>

### ▍수동 변경 금지

- 운영 중 `kubectl edit` 지양
- 설정 변경은 반드시 Git 반영

</details>

<br>

<details>
<summary><h3>6. 리소스 변경 규칙</h3></summary>

| 항목 | 기준 |
|------|------|
| Requests 수정 | 성능 지표 기반 |
| Limits 수정 | OOM/Throttling 발생 시 |
| HPA 기준 변경 | 부하 테스트 후 |
| 노드 역할 변경 | ADR 기록 필수 |

</details>

<br>

<details>
<summary><h3>7. 보안 작업 규칙</h3></summary>

| 항목 | 정책 |
|------|------|
| Secret | Git에 평문 저장 금지 |
| TLS | 만료 전 갱신 |
| 외부 Webhook | 접근 권한 최소화 |
| DB 접근 | 최소 권한 원칙 |

</details>

<br>

<details>
<summary><h3>8. 문서화 규칙</h3></summary>

### ▍문서 업데이트 필수 항목

- 아키텍처 변경
- 모델 버전 변경
- 릴리즈 발생
- 장애 발생 및 복구

<br>

### ▍연계 문서

| 변경 유형 | 업데이트 문서 |
|------------|----------------|
| 기능 추가 | 릴리즈 로그 |
| 구조 변경 | ADR |
| 장애 발생 | 장애 대응 문서 |
| 리소스 조정 | 리소스 관리 문서 |

</details>

<br>

<details>
<summary><h3>9. 리뷰 및 검증 규칙</h3></summary>

| 항목 | 기준 |
|------|------|
| PR 리뷰 | 최소 1회 검토 |
| 배포 후 검증 | Health, AI, DB 확인 |
| 회고 반영 | 다음 스프린트에 적용 |
| 롤백 가능성 | 항상 확보 |



</details>

<br>

<details>
<summary><h3>10. 금지 사항</h3></summary>



- main 브랜치 직접 수정
- Secret 평문 커밋
- 문서 업데이트 누락
- 테스트 없이 릴리즈
- 리소스 임의 상향 조정

<br>

</details>

<br>


<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [스프린트 회고](https://github.com/msp-architect-2026/kim-minji/wiki/Sprint-Retrospective) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [프로젝트 회고](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Project-Retrospective) |