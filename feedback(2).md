# 📅 2주차 회의록



인프라 구성 완료 후 CI/CD 파이프라인 설계를 구체화하고,  
GitOps 배포 흐름 전반을 확정하는 회의.  
GitLab 자체 서버 운영, 레포지토리 분리 전략, 배포 일정 확정이 핵심 논의 사항이었다.

<br>


<details>
<summary><h3>📌 3차 회의 — 2025년 3월 11일</h3></summary>

<br>

### 👥 참석자
- 정주신 강사님, 김민지

<br>

### 🎯 회의 목적
- GitOps 기반 CI/CD 파이프라인 최종 구조 확정
- 레포지토리 분리 전략 결정
- 배포 일정 확정 및 시연 목표 수립
- 응답속도 개선 관점 재확인

<br>

### 📋 논의 내용

**GitLab 운영 방식**
- GitHub 대신 **GitLab을 k3s-w1에 Docker로 직접 올려서** 자체 서버로 운영
- GitLab CI Runner도 동일 노드에서 운영
- 클러스터 내부에서 `gitlab.local` 도메인으로 접근 (CoreDNS custom 설정)

**CI/CD 파이프라인 구조 확정**

아래 흐름으로 전체 배포 파이프라인 확정:

```
코드 push
→ GitLab CI가 이미지 빌드 (kaniko)
→ GitLab Registry 저장
→ Helm values.yaml 이미지 태그 자동 업데이트 (update-helm.sh)
→ ArgoCD가 Helm Chart 변경 감지
→ 클러스터에 자동 배포
→ 각 노드가 Registry에서 이미지 pull
→ 파드 기동
```

**레포지토리 분리 전략**
- 서비스별 CI/CD 파이프라인 **각각 분리**
  - `backend` 레포: CI/CD → 이미지 빌드 → ArgoCD application (backend) → 파드 배포
  - `frontend` 레포: CI/CD → 이미지 빌드 → ArgoCD application (frontend) → 파드 배포
  - `ai-serving` 레포: CI/CD → 이미지 빌드 → ArgoCD application (ai-serving) → 파드 배포
- **Helm Chart도 서비스별로 따로** 관리 (`kim-minji-helm` 레포 내 서비스별 디렉토리)
- 인프라 Chart는 별도 레포(`kim-minji-infra`)로 분리

**Ingress 구조**
- Nginx Ingress를 빌드된 소스 앞에 배치
- 프론트엔드 → 백엔드 → AI 서빙 순으로 트래픽 흐름 구성
- DB(MySQL, MinIO)는 ClusterIP로만 노출, 외부 접근 차단

**배포 목표 일정**

| 시점 | 목표 |
|------|------|
| 이번 주 금요일 | 시연 가능한 상태 |
| 다음 주 월요일 | 전체 기능 동작 확인 |
| 다음 주 수요일 | 완성 |
| 다음 주 금요일 | 최종 시연 |

**성능 관점 재확인**
- 이미지 업로드 → AI 추론 → 결과 응답까지의 **전체 응답속도 개선**이 핵심
- SLA 목표: p95 500ms 이하, 평균 200ms 이하, 에러율 1% 미만

<br>

### ⚙️ 기술 결정 사항

| 결정 항목 | 결정 내용 | 근거 |
|-----------|-----------|------|
| GitLab 운영 | k3s-w1 Docker 자체 서버 | 외부 의존성 제거, 클러스터 내부 통합 |
| 레포지토리 구조 | 서비스별 분리 (backend / frontend / ai-serving / infra) | 독립 배포, 롤백 용이 |
| Helm Chart | 서비스별 독립 chart | 개별 배포/롤백 가능 |
| 이미지 빌드 도구 | kaniko | Docker-in-Docker 없이 ARM64 빌드 지원 |
| DB 노출 방식 | ClusterIP 전용 (외부 미노출) | 보안 격리 |
| 배포 자동화 | ArgoCD auto-sync + update-helm.sh | GitOps 원칙 준수 |

<br>

### 📝 Action Item

| 항목 | 담당자 | 기한 | 상태 |
|------|--------|------|------|
| GitLab Docker 설치 및 Runner 구성 | 김민지 | 즉시 | ✅ 완료 |
| CoreDNS gitlab.local 커스텀 설정 | 김민지 | 즉시 | ✅ 완료 |
| 레포지토리 분리 및 GitLab 이관 | 김민지 | 이번 주 내 | ✅ 완료 |
| 서비스별 .gitlab-ci.yml 작성 | 김민지 | 이번 주 내 | ✅ 완료 |
| update-helm.sh 스크립트 작성 | 김민지 | 이번 주 내 | ✅ 완료 |
| ArgoCD Application 등록 (서비스별) | 김민지 | 이번 주 내 | ✅ 완료 |
| kaniko ARM64 빌드 검증 | 김민지 | 이번 주 내 | ✅ 완료 |
| 애플리케이션 설계 문서 신규 작성 | 김민지 | 문서화 단계 | ✅ 완료 |
| 응답속도 SLA 기준 부하테스트로 검증 | 김민지 | 2주차 말 | ✅ 완료 |

<br>

### 🗺️ 확정된 GitOps 배포 흐름

```
개발자 (맥북 IDE)
└─ git push → GitLab (k3s-w1 Docker, 8929 포트)
   └─ GitLab CI 트리거
      └─ gitlab-runner (k3s-w1)
         └─ kaniko로 ARM64 이미지 빌드
            └─ GitLab Registry (gitlab.local:5050) push
               └─ update-helm.sh 실행
                  └─ kim-minji-helm values.yaml 이미지 태그 업데이트
                     └─ ArgoCD (k3s-cp1) 감지 (3분 polling)
                        └─ Helm chart 렌더링 → k3s에 자동 배포
```

<br>

### 🗺️ 확정된 레포지토리 구조

```
kim-minji-helm  (앱 Helm Chart 레포)
├─ backend/
├─ frontend/
├─ ai-serving/
├─ mysql/
└─ minio/

kim-minji-infra  (인프라 Helm Chart 레포)
├─ ingress/
├─ monitoring/
├─ backup/
├─ loki/
└─ network-policy/
```

<br>

### ⚠️ 리스크 / 이슈

- GitLab 자체 서버는 메모리를 많이 소비 → RAM 최대 노드(k3s-w1, 12G)에 배치
- kaniko 빌드 시 VITE_API_URL 빌드 타임 주입 필요 (React 빌드 특성)
- ArgoCD polling 주기(3분)로 인해 배포 반영에 최대 3분 지연 발생 가능
- 이미지 pull 시 `gitlab.local` DNS 해석을 위한 `imagePullSecrets` 및 CoreDNS 설정 사전 확인 필수
- Clone URL은 Docker network 내부 IP(`172.18.0.2:8929`) 사용 → runner 설정 주의

<br>

### 🔁 다음 단계
- 전체 파이프라인 E2E 동작 검증 (push → 파드 기동까지)
- 보안 강화 (Sealed Secrets 적용)
- 부하테스트 및 HPA 동작 검증
- 최종 문서화

</details>





<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [1주차 회의록](https://github.com/msp-architect-2026/kim-minji/wiki/feedback(1)) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [스프린트 회고](https://github.com/msp-architect-2026/kim-minji/wiki/Sprint-Retrospective) |