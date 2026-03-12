## ▍GitLab CI/CD 파이프라인 구축

본 문서는 GitLab CI/CD 기반으로  
이미지 빌드 → Helm values 업데이트 → ArgoCD GitOps 배포까지  
자동화된 배포 파이프라인을 구축한 과정을 설명한다.



<details>
<summary><h3>1. 개요</h3></summary>

<br>

GitLab CE를 Docker 컨테이너로 운영하고,  
kaniko 기반 이미지 빌드와 Helm values 자동 업데이트를 통해  
ArgoCD GitOps 배포까지 연결되는 자동화 파이프라인을 구성하였다.

### 전체 파이프라인 흐름

```
git push
   │
   ▼
GitLab CI Pipeline
   │
   ▼
gitlab-runner (Docker executor)
   │
   ▼
kaniko build (ARM64)
   │
   ▼
GitLab Registry push
   │
   ▼
update-helm.sh
   │
   ▼
Helm values.yaml tag 업데이트
   │
   ▼
ArgoCD 감지
   │
   ▼
k3s 자동 배포
```

</details>



<details>
<summary><h3>2. GitLab CE 설치</h3></summary>

<br>

GitLab은 메모리 사용량이 크기 때문에  
RAM이 가장 여유 있는 `k3s-w1` 노드에 Docker 컨테이너로 배치했다.

```bash
docker run -d \
  --name gitlab \
  --restart always \
  --hostname gitlab.local \
  -p 80:80 \
  -p 443:443 \
  -p 8929:8929 \
  -p 5050:5050 \
  -v /srv/gitlab/config:/etc/gitlab \
  -v /srv/gitlab/logs:/var/log/gitlab \
  -v /srv/gitlab/data:/var/opt/gitlab \
  gitlab/gitlab-ce:latest
```

### 주요 설정

```ruby
external_url 'http://gitlab.local'
gitlab_rails['gitlab_shell_ssh_port'] = 8929
registry_external_url 'http://gitlab.local:5050'
```

HTTP로 운영하는 이유

- 로컬 VM 환경
- TLS 인증서 관리 복잡도 감소
- kaniko에서 `--insecure` 옵션으로 대응

</details>



<details>
<summary><h3>3. GitLab Runner 설치 및 등록</h3></summary>

<br>

### Runner 설치

```bash
curl -L https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh | sudo bash
sudo apt install gitlab-runner -y
```

---

### Runner 등록

```bash
sudo gitlab-runner register \
  --url "http://gitlab.local" \
  --registration-token "<token>" \
  --executor docker \
  --docker-image "docker:24" \
  --description "vm2-arm64-runner" \
  --tag-list "arm64,docker" \
  --docker-privileged \
  --clone-url "http://172.18.0.2:8929"
```

`clone-url`을 내부 Docker IP로 설정한 이유

- runner 컨테이너는 `gitlab_default` 네트워크 내부에서 실행
- gitlab.local → host IP 경유보다 내부 IP 접근이 안정적

---

### 최종 config.toml

```toml
concurrent = 1

[[runners]]
  name = "vm2-arm64-runner"
  url = "http://gitlab.local"
  executor = "docker"
  clone_url = "http://172.18.0.2:8929"

  [runners.docker]
    image = "docker:24"
    privileged = true
    network_mode = "gitlab_default"
    extra_hosts = ["gitlab.local:192.168.0.157"]
    volumes = ["/cache", "/var/run/docker.sock:/var/run/docker.sock"]
```

</details>



<details>
<summary><h3>4. 브랜치 전략</h3></summary>

<br>

배포 안정성을 위해 다음 전략을 사용한다.

```
develop
 └─ build만 수행
 └─ Registry push
 └─ 실제 배포 없음

main
 └─ build
 └─ Helm values 업데이트
 └─ ArgoCD 자동 배포
```

</details>



<details>
<summary><h3>5. GitLab CI Pipeline 구조</h3></summary>

<br>

### 공통 파이프라인

```yaml
stages:
  - build
  - update-helm
```

---

### 이미지 빌드 (kaniko)

```yaml
build_and_push:
  stage: build
  image:
    name: gcr.io/kaniko-project/executor:v1.23.2-debug
    entrypoint: [""]
  tags:
    - arm64
    - docker
  script:
    - mkdir -p /kaniko/.docker
    - echo "{...}" > /kaniko/.docker/config.json
    - /kaniko/executor \
        --context $CI_PROJECT_DIR \
        --dockerfile $CI_PROJECT_DIR/Dockerfile \
        --destination $IMAGE_NAME:$IMAGE_TAG \
        --destination $IMAGE_NAME:latest \
        --insecure \
        --skip-tls-verify
```

---

### Helm 업데이트

```yaml
update-helm:
  stage: update-helm
  image: alpine
  script:
    - sh update-helm.sh
  only:
    - main
```

</details>



<details>
<summary><h3>6. kaniko 선택 이유</h3></summary>

<br>

Docker-in-Docker 대신 kaniko를 사용했다.

| 항목 | DinD | kaniko |
|-----|------|-------|
| Docker daemon | 필요 | 불필요 |
| 보안 | 낮음 | 높음 |
| ARM64 지원 | 불안정 | 안정 |
| CI 환경 | 제한 있음 | 적합 |

ARM64 환경에서도 안정적으로 동작한다.

</details>



<details>
<summary><h3>7. Registry 인증 처리</h3></summary>

<br>

kaniko는 다음 위치의 인증 파일을 사용한다.

```
/kaniko/.docker/config.json
```

CI 변수로 동적 생성

```bash
echo "{ \"auths\": {...} }" > /kaniko/.docker/config.json
```

Git에 Secret 파일을 저장할 필요가 없다.

</details>



<details>
<summary><h3>8. update-helm.sh</h3></summary>

<br>

```sh
git clone http://root:${HELM_REPO_TOKEN}@gitlab.local:8929/root/kim-minji-helm.git

cd kim-minji-helm

sed -i "s/tag:.*/tag: \"${CI_COMMIT_SHORT_SHA}\"/" backend/values.yaml

git commit -m "ci: update backend tag"
git push origin main
```

### 서비스별 업데이트 대상

| 서비스 | Helm values 경로 |
|------|----------------|
| backend | backend/values.yaml |
| frontend | frontend/values.yaml |
| ai-serving | ai-serving/values.yaml |

</details>



<details>
<summary><h3>9. CI/CD Variables</h3></summary>

<br>

GitLab UI → Settings → CI/CD → Variables

| 변수 | 설명 |
|----|------|
| CI_REGISTRY_USER | Registry 사용자 |
| CI_REGISTRY_PASSWORD | Registry 패스워드 |
| HELM_REPO_TOKEN | Helm repo push용 PAT |
| VITE_API_URL | Frontend API URL |

</details>



<details>
<summary><h3>10. 이미지 태그 전략</h3></summary>

<br>

```
gitlab.local/backend:abc1234
gitlab.local/backend:latest
```

| 태그 | 목적 |
|-----|------|
| SHA | 배포 추적 |
| latest | 최신 이미지 |

롤백 시 이전 SHA로 values.yaml 수정하면  
ArgoCD가 자동으로 재배포한다.

</details>



<details>
<summary><h3>11. 파이프라인 검증</h3></summary>

<br>

Runner 상태 확인

```bash
sudo gitlab-runner status
```

이미지 확인

```bash
docker images
```

배포 이미지 확인

```bash
kubectl get deployment backend \
-o jsonpath='{.spec.template.spec.containers[0].image}'
```

</details>


<br>
<br>

### ▍트러블슈팅



<details>
<summary><h3>T-1. Docker Registry HTTPS 오류</h3></summary>

<br>

### 증상

```
http: server gave HTTP response to HTTPS client
```

### 원인

Docker client는 기본 HTTPS 연결을 시도

### 해결

kaniko로 전환

```yaml
--insecure
--skip-tls-verify
```

</details>



<details>
<summary><h3>T-2. ARM64 helper 이미지 오류</h3></summary>

<br>

### 증상

```
exec format error
```

### 원인

x86 helper 이미지 사용

### 해결

```toml
helper_image = "gitlab/gitlab-runner-helper:arm64-latest"
```

</details>



<details>
<summary><h3>T-3. CI_JOB_TOKEN 권한 문제</h3></summary>

<br>

### 증상

```
403 push denied
```

### 원인

CI_JOB_TOKEN은 cross-project push 불가

### 해결

PAT 사용

```
HELM_REPO_TOKEN
```

</details>



<details>
<summary><h3>T-4. Runner clone 실패</h3></summary>

<br>

### 증상

```
Could not resolve host: gitlab.local
```

### 원인

Docker 네트워크 DNS 문제

### 해결

```toml
clone_url = "http://172.18.0.2:8929"
network_mode = "gitlab_default"
```

</details>

<br>