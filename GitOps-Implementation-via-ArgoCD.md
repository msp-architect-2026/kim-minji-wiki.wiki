<details>
<summary><h3>1. 개요</h3></summary>
<br>

### GitOps란

GitOps의 핵심 원칙은 Git을 단일 진실 공급원(Single Source of Truth)으로 삼아 클러스터 상태를 선언적으로 관리하는 것이다. 개발자가 Git에 push하면 ArgoCD가 변경을 감지해 클러스터에 자동 반영하며, 수동 `kubectl apply`는 원칙적으로 배제한다.

---

### ArgoCD 설치 및 접근

ArgoCD는 `gitops` 네임스페이스에 배포되어 있으며 k3s-cp1 노드에서 운영된다.

```bash
# ArgoCD 상태 확인
kubectl get pods -n gitops

# ArgoCD CLI 로그인
argocd login localhost:32080 --username admin --insecure

# 전체 Application 상태 확인
argocd app list
```

</details>
<br>

---

<details>
<summary><h3>2. Git 레포지토리 구성</h3></summary>
<br>

### 레포지토리 목록

| 레포지토리 | 용도 | 주소 |
|---|---|---|
| kim-minji-helm | 앱 Chart (backend, frontend, ai-serving, mysql, minio) | `http://gitlab.local:8929/root/kim-minji-helm.git` |
| kim-minji-infra | 인프라 Chart (ingress, monitoring, backup, loki, network-policy) | `http://gitlab.local:8929/root/kim-minji-infra.git` |

---

### 분리 근거

**배포 주기가 다르기 때문이다.**

- **앱 레포**: CI 파이프라인이 코드 push마다 image tag를 업데이트하며 배포가 자주 일어난다.
- **인프라 레포**: 인프라 설정 변경 시에만 업데이트되며 변경 빈도가 낮고 안정성이 더 중요하다.

레포를 분리함으로써 앱 배포가 인프라 설정에 영향을 주지 않도록 격리했다.

</details>
<br>

---

<details>
<summary><h3>3. ArgoCD Application 전체 구성</h3></summary>
<br>

### Application 목록

| Application | 레포 | 경로 | 대상 네임스페이스 | syncPolicy |
|---|---|---|---|---|
| backend | kim-minji-helm | backend/ | application | automated |
| frontend | kim-minji-helm | frontend/ | application | automated |
| ai-serving | kim-minji-helm | ai-serving/ | ai-serving | automated |
| mysql | kim-minji-helm | mysql/ | storage | automated |
| minio | kim-minji-helm | minio/ | storage | automated |
| ingress | kim-minji-infra | ingress/ | infra | automated + prune + selfHeal |
| monitoring | kim-minji-infra | monitoring/ | monitoring | automated + prune + selfHeal + ServerSideApply |
| backup | kim-minji-infra | backup/ | storage | automated + prune + selfHeal |
| loki | kim-minji-infra | loki/ | monitoring | automated + prune + selfHeal |
| network-policy | kim-minji-infra | network-policy/ | default | automated + prune + selfHeal |

현재 전체 10개 Application 모두 `Synced + Healthy` 상태다.

</details>
<br>

---

<details>
<summary><h3>4. syncPolicy 설계</h3></summary>
<br>

### 앱 레포 (backend, frontend, ai-serving, mysql, minio)

```yaml
syncPolicy:
  automated: {}
  syncOptions:
    - CreateNamespace=true
```

`automated: {}`만 설정되어 있어 Git push 시 자동 배포는 되지만, 수동으로 클러스터를 변경해도 ArgoCD가 되돌리지 않는다. 개발 중 임시로 `kubectl`로 설정을 바꿔볼 수 있는 여지를 남겨둔 것이다.

---

### 인프라 레포 (ingress, monitoring, backup, loki, network-policy)

```yaml
syncPolicy:
  automated:
    prune: true      # Git에서 삭제된 리소스 클러스터에서도 삭제
    selfHeal: true   # 수동 변경 감지 시 Git 상태로 자동 복구
  syncOptions:
    - CreateNamespace=true
```

인프라 설정은 Git 상태를 엄격하게 강제한다. 누군가 실수로 `kubectl delete` 하거나 설정을 바꿔도 ArgoCD가 자동으로 복구한다. Nginx Ingress, NetworkPolicy 같은 인프라 리소스가 의도치 않게 변경되면 전체 서비스에 영향이 가기 때문에 `selfHeal`이 필수다.

---

### monitoring 추가 옵션

```yaml
syncOptions:
  - CreateNamespace=true
  - ServerSideApply=true   # monitoring만 추가
```

kube-prometheus-stack은 CRD 크기가 커서 기본 client-side apply 방식으로는 `metadata.annotations too long` 오류가 발생한다. `ServerSideApply=true`를 추가해 서버 사이드에서 apply하도록 설정해 해결했다.

</details>
<br>

---

<details>
<summary><h3>5. Application 매니페스트 상세</h3></summary>
<br>

### 앱 레포 Application (backend 예시)

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: backend
  namespace: gitops
spec:
  project: default
  source:
    repoURL: http://gitlab.local:8929/root/kim-minji-helm.git
    targetRevision: HEAD
    path: backend
  destination:
    server: https://kubernetes.default.svc
    namespace: application
  syncPolicy:
    automated: {}
    syncOptions:
      - CreateNamespace=true
```

frontend, ai-serving, mysql, minio도 동일한 구조이며 `path`와 `namespace`만 다르다.

---

### 인프라 레포 Application (ingress 예시)

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: ingress
  namespace: gitops
spec:
  project: default
  source:
    repoURL: http://gitlab.local:8929/root/kim-minji-infra.git
    targetRevision: HEAD
    path: ingress
    helm:
      valueFiles:
        - values.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: infra
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

인프라 레포 Application은 `helm.valueFiles`를 명시적으로 지정한다. 앱 레포는 Helm chart 구조를 ArgoCD가 자동 감지하므로 별도 지정 없이도 동작한다.

</details>
<br>

---

<details>
<summary><h3>6. GitOps 배포 파이프라인 전체 흐름</h3></summary>
<br>

### 흐름도

```
개발자 git push (main 브랜치)
  └─ GitLab CI 트리거
     └─ kaniko: ARM64 이미지 빌드
        └─ gitlab.local:5050에 SHA 태그로 push
           └─ update-helm.sh 실행
              └─ kim-minji-helm clone
                 └─ sed: values.yaml의 tag를 CI_COMMIT_SHORT_SHA로 교체
                    └─ git push → kim-minji-helm main 브랜치 업데이트
                       └─ ArgoCD polling (3분 주기)
                          └─ 변경 감지 → Helm chart 렌더링
                             └─ k3s에 apply → Synced + Healthy
```

ArgoCD는 기본적으로 3분마다 Git을 polling해 변경을 감지한다. 즉시 배포가 필요하면 수동으로 sync를 트리거할 수 있다.

---

### 수동 sync 트리거

```bash
# ArgoCD CLI로
argocd app sync backend

# 또는 kubectl로
kubectl -n gitops patch application backend \
  --type merge \
  -p '{"operation":{"initiatedBy":{"username":"admin"},"sync":{"revision":"HEAD"}}}'
```

</details>
<br>

---

<details>
<summary><h3>7. 실제 배포 이력</h3></summary>
<br>

### 배포 이력 확인

`initiatedBy.automated: true`는 ArgoCD가 자동으로 트리거한 배포, `initiatedBy.username: admin`은 수동 sync다.

**backend Application 최근 배포 이력:**

| id | 시각 | revision | 트리거 |
|---|---|---|---|
| 27 | 2026-03-11T00:56 | 7636d882 | admin (수동) |
| 28 | 2026-03-11T05:46 | fe8868c3 | admin (수동) |
| 29 | 2026-03-11T06:07 | 63da16c0 | **automated** (CI push) |

id 29가 CI 파이프라인이 values.yaml을 업데이트한 후 ArgoCD가 자동으로 감지해 배포한 케이스다.

---

### 배포 이력 명령어

```bash
# 특정 Application 배포 이력
argocd app history backend

# 이전 버전으로 롤백
argocd app rollback backend <id>

# 예: id 28로 롤백
argocd app rollback backend 28
```

</details>
<br>

---

<details>
<summary><h3>8. 네임스페이스 자동 생성 & Cross-namespace 리소스</h3></summary>
<br>

### 네임스페이스 자동 생성

모든 Application에 `CreateNamespace=true`가 설정되어 있어 배포 시 대상 네임스페이스가 없으면 자동으로 생성된다. 초기 클러스터 구축 시 네임스페이스를 미리 만들 필요가 없다.

```bash
kubectl get namespaces
# application, ai-serving, storage, infra, monitoring 모두 ArgoCD가 생성
```

---

### Cross-namespace 리소스 관리

ArgoCD Application은 단일 destination namespace를 지정하지만, 일부 리소스는 다른 네임스페이스에 생성된다.

대표적인 예가 **ServiceMonitor**다. backend와 ai-serving의 ServiceMonitor는 `monitoring` 네임스페이스에 있어야 Prometheus가 감지하는데, Application의 destination은 `application`/`ai-serving`이다. Helm chart의 `_helpers.tpl`에서 ServiceMonitor의 namespace를 명시적으로 `monitoring`으로 지정해서 처리한다.

```
servicemonitor.monitoring.coreos.com/backend-servicemonitor
  namespace: monitoring → Synced
```

</details>
<br>

---

<details>
<summary><h3>9. 검증 명령어</h3></summary>
<br>

```bash
# 전체 Application 상태 한눈에
kubectl get applications -n gitops

# 특정 Application 상세 상태
argocd app get backend

# OutOfSync인 것만 표시
argocd app list | grep -v Synced

# ArgoCD가 관리하는 리소스 목록
argocd app resources backend

# 실시간 sync 로그
argocd app logs backend
```

</details>
<br>

---

<details>
<summary><h3>10. 한계 및 향후 개선</h3></summary>
<br>

### Git polling 방식의 배포 지연

현재 3분 polling 주기로 운영 중이라 코드 push 후 최대 3분의 배포 지연이 발생할 수 있다. GitLab Webhook을 ArgoCD에 등록하면 push 즉시 sync를 트리거할 수 있어 지연을 수초 이내로 줄일 수 있다.

```bash
# Webhook 등록 방향 (향후)
# GitLab → Settings → Webhooks
# URL: http://192.168.0.57:<argocd-server-port>/api/webhook
# Secret Token: ArgoCD webhook secret
```

---

### 단일 ArgoCD Project 사용

현재 모든 Application이 `default` project를 사용한다. 팀 환경에서는 Project별로 접근 권한과 배포 대상 클러스터/네임스페이스를 제한할 수 있는데, 개인 프로젝트라 별도 분리하지 않았다.

---

### Notification 미설정

배포 성공/실패 시 Slack 등 알림이 없다. ArgoCD Notifications controller를 설치하면 배포 결과를 채널로 받을 수 있다.

</details>
<br>


<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [Helm Chart 구성](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Helm-Chart-Configuration-for-Microservices) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [API 명세서(final)](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/API-Specification-%E2%80%90-final) |