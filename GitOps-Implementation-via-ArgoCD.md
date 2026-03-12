> 이 문서는 ArgoCD를 활용한 GitOps 배포 파이프라인 구현 내용을 기록한다.
GitOps의 핵심 원칙은 Git을 **Single Source of Truth**로 사용해  
클러스터 상태를 선언적으로 관리하는 것이다.
개발자가 Git에 push하면 ArgoCD가 변경을 감지해 클러스터에 자동 반영하며  
수동 `kubectl apply`는 원칙적으로 사용하지 않는다.

<details>
<summary><h3>1. ArgoCD 설치 및 접근</h3></summary>

ArgoCD는 `gitops` 네임스페이스에 배포되어 있으며  
k3s Control Plane 노드(k3s-cp1)에서 운영된다.

```bash
kubectl get pods -n gitops
```

CLI 로그인

```bash
argocd login localhost:32080 --username admin --insecure
```

Application 상태 확인

```bash
argocd app list
```

</details>

<details>
<summary><h3>2. Git 레포지토리 구성</h3></summary>

ArgoCD가 감시하는 Git 레포지토리는 다음 두 개다.

| 레포지토리 | 용도 |
|---|---|
| kim-minji-helm | 애플리케이션 Helm Chart |
| kim-minji-infra | 인프라 Helm Chart |

Git 주소

```
kim-minji-helm
http://gitlab.local:8929/root/kim-minji-helm.git

kim-minji-infra
http://gitlab.local:8929/root/kim-minji-infra.git
```

레포를 분리한 이유

- 애플리케이션 배포 주기가 훨씬 빠름
- 인프라 변경은 안정성 요구가 높음
- 앱 배포가 인프라 설정에 영향을 주지 않도록 격리

</details>

<details>
<summary><h3>3. ArgoCD Application 구성</h3></summary>

현재 운영 중인 Application 목록

| Application | Namespace |
|---|---|
| backend | application |
| frontend | application |
| ai-serving | ai-serving |
| mysql | storage |
| minio | storage |
| ingress | infra |
| monitoring | monitoring |
| backup | storage |
| loki | monitoring |
| network-policy | default |

총 10개의 Application이 GitOps 방식으로 관리된다.

현재 상태

```
Synced
Healthy
```

</details>

<details>
<summary><h3>4. syncPolicy 설계</h3></summary>

### 애플리케이션 레포

```yaml
syncPolicy:
  automated: {}
  syncOptions:
    - CreateNamespace=true
```

특징

- Git push 시 자동 배포
- 수동 변경을 자동으로 되돌리지는 않음

개발 환경에서 임시 테스트가 가능하도록 여지를 남긴 설정이다.

### 인프라 레포

```yaml
syncPolicy:
  automated:
    prune: true
    selfHeal: true
  syncOptions:
    - CreateNamespace=true
```

특징

- Git 상태 강제 유지
- 수동 변경 자동 복구
- 리소스 삭제 자동 반영

Ingress / NetworkPolicy 같은 인프라 리소스는 안정성이 중요하기 때문에  
`selfHeal`을 활성화했다.

</details>

<details>
<summary><h3>5. Monitoring Application 추가 옵션</h3></summary>

```yaml
syncOptions:
  - CreateNamespace=true
  - ServerSideApply=true
```

이 옵션이 필요한 이유

kube-prometheus-stack CRD 크기가 커서  
기본 client-side apply 시 다음 오류 발생

```
metadata.annotations too long
```

ServerSideApply를 사용하면 서버에서 직접 apply를 처리하여 문제를 해결할 수 있다.

</details>

<details>
<summary><h3>6. Application 매니페스트 예시</h3></summary>

backend Application 예시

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

frontend / ai-serving / mysql / minio도 동일한 구조이며  
path와 namespace만 다르다.

</details>

<details>
<summary><h3>7. GitOps 배포 파이프라인 흐름</h3></summary>

전체 배포 흐름

```
git push (main)
   ↓
GitLab CI 실행
   ↓
kaniko 이미지 빌드
   ↓
GitLab Registry push
   ↓
update-helm.sh 실행
   ↓
values.yaml tag 업데이트
   ↓
ArgoCD Git polling 감지
   ↓
Helm Chart 렌더링
   ↓
Kubernetes apply
```

ArgoCD 기본 polling 주기

```
3분
```

즉시 배포가 필요하면 수동 sync 가능

```bash
argocd app sync backend
```

</details>

<details>
<summary><h3>8. 실제 배포 이력</h3></summary>

backend Application 배포 이력 예시

| id | revision | trigger |
|---|---|---|
| 27 | 7636d882 | admin |
| 28 | fe8868c3 | admin |
| 29 | 63da16c0 | automated |

`automated`는 CI 파이프라인이 values.yaml을 업데이트한 후  
ArgoCD가 자동 감지하여 배포한 경우다.

배포 이력 조회

```bash
argocd app history backend
```

롤백

```bash
argocd app rollback backend <id>
```

</details>

<details>
<summary><h3>9. Namespace 자동 생성</h3></summary>

모든 Application에 다음 옵션이 적용되어 있다.

```yaml
CreateNamespace=true
```

따라서 ArgoCD가 최초 배포 시 네임스페이스를 자동 생성한다.

생성된 네임스페이스 예시

```
application
ai-serving
storage
infra
monitoring
```

</details>

<details>
<summary><h3>10. Cross Namespace 리소스 관리</h3></summary>

Application의 destination namespace와  
실제 리소스 namespace가 다른 경우도 존재한다.

대표적인 예

ServiceMonitor

예시

```
Application namespace
application

ServiceMonitor namespace
monitoring
```

Helm `_helpers.tpl`에서 ServiceMonitor namespace를 명시적으로 지정해 해결한다.

</details>

<details>
<summary><h3>11. 검증</h3></summary>

전체 Application 상태 확인

```bash
kubectl get applications -n gitops
```

특정 Application 상태

```bash
argocd app get backend
```

OutOfSync만 확인

```bash
argocd app list | grep -v Synced
```

리소스 목록

```bash
argocd app resources backend
```

</details>

<details>
<summary><h3>12. 한계 및 향후 개선</h3></summary>

### Git polling 지연

현재 polling 방식이라 최대 3분 배포 지연 발생

개선 방법

```
GitLab Webhook → ArgoCD
```

push 즉시 배포 가능

### ArgoCD Project 미분리

현재 모든 Application이 `default` project 사용

팀 환경에서는

```
dev
staging
prod
```

project 분리 필요

### Notification 미설정

배포 성공 / 실패 알림 없음

개선

```
ArgoCD Notifications
Slack / Email 알림
```

</details>