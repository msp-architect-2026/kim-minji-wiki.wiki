
<details>
<summary><h3>1. 개요</h3></summary>

GitLab CE를 k3s-w1 노드에 Docker 컨테이너로 운영하며, kaniko 기반 이미지 빌드와 Helm values 자동 업데이트를 통해 ArgoCD GitOps 배포까지 연결되는 완전 자동화 파이프라인을 구성했다.

### 전체 흐름

```
git push (develop / main)
└─ GitLab CI 트리거
   └─ gitlab-runner (k3s-w1, Docker executor)
      └─ kaniko: ARM64 이미지 빌드 → GitLab Registry push
         └─ (main 브랜치만) update-helm.sh
            └─ kim-minji-helm values.yaml tag 업데이트
               └─ ArgoCD 감지 → k3s 자동 배포
```

</details>

---

<details>
<summary><h3>2. GitLab CE 설치 (k3s-w1 Docker)</h3></summary>

GitLab은 메모리 소비가 크기 때문에 RAM 12G로 가장 여유 있는 k3s-w1에 Docker로 배치했다.

```bash
# k3s-w1에서 실행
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

### gitlab.rb 핵심 설정

```bash
# k3s-w1에서 확인
docker exec gitlab cat /etc/gitlab/gitlab.rb | grep -E "external_url|registry|ssh"
```

```ruby
external_url 'http://gitlab.local'
gitlab_rails['gitlab_shell_ssh_port'] = 8929
registry_external_url 'http://gitlab.local:5050'
```

> HTTP로 운영하는 이유: 로컬 VM 환경에서 자체 서명 인증서 관리 오버헤드를 제거하기 위함. kaniko에서도 `--insecure --skip-tls-verify` 플래그로 대응했다.

</details>

---

<details>
<summary><h3>3. GitLab Runner 설치 및 등록</h3></summary>

### 설치

```bash
# k3s-w1에서 실행
curl -L "https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh" | sudo bash
sudo apt install gitlab-runner -y
```

### 등록

```bash
sudo gitlab-runner register \
  --url "http://gitlab.local" \
  --registration-token "<GitLab UI에서 복사한 토큰>" \
  --executor docker \
  --docker-image "docker:24" \
  --description "vm2-arm64-runner" \
  --tag-list "arm64,docker" \
  --docker-privileged \
  --clone-url "http://172.18.0.2:8929"
```

`--clone-url`을 `172.18.0.2:8929`로 지정한 이유: runner 컨테이너는 `gitlab_default` Docker 네트워크 안에서 실행된다. `gitlab.local`로 DNS 조회하면 `192.168.0.157`(호스트 IP)로 나가는 경로가 불안정하다. 같은 네트워크 안의 gitlab 컨테이너 내부 IP로 직접 접근하는 게 안정적이다.

### 최종 config.toml

```bash
# k3s-w1에서 확인
sudo cat /etc/gitlab-runner/config.toml
```

```toml
concurrent = 1
check_interval = 0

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

| 설정 | 역할 |
|------|------|
| `clone_url` | 소스코드 clone 시 gitlab 컨테이너 내부 IP 직접 접근 |
| `network_mode = "gitlab_default"` | runner가 gitlab과 같은 Docker 네트워크에 합류 |
| `extra_hosts` | kaniko가 registry push 시 `gitlab.local` DNS 해석용 |

> `clone_url`과 `extra_hosts`는 역할이 다르기 때문에 둘 다 필요하다.

</details>

---

<details>
<summary><h3>4. 브랜치 전략</h3></summary>

```
develop 브랜치
└─ build 스테이지만 실행
   └─ 이미지 빌드 + Registry push (SHA 태그, latest 태그)
   └─ Helm 업데이트 없음 → 실제 배포 안 됨

main 브랜치
└─ build + update-helm 모두 실행
   └─ 이미지 빌드 + Registry push
   └─ Helm values.yaml tag 업데이트 → ArgoCD 자동 배포
```

develop에서 충분히 검증 후 main merge 시 배포가 트리거되는 구조다.

</details>

---

<details>
<summary><h3>5. 서비스별 .gitlab-ci.yml</h3></summary>

세 서비스(frontend / backend / ai-serving) 모두 동일한 구조이며, frontend만 빌드 타임 환경변수 주입이 추가된다.

### 공통 구조 (backend / ai-serving)

```yaml
stages:
  - build
  - update-helm

variables:
  IMAGE_NAME: gitlab.local:5050/root/<서비스명>
  IMAGE_TAG: $CI_COMMIT_SHORT_SHA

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
    - echo "{\"auths\":{\"gitlab.local:5050\":{\"username\":\"$CI_REGISTRY_USER\",\"password\":\"$CI_REGISTRY_PASSWORD\"}}}" > /kaniko/.docker/config.json
    - /kaniko/executor \
        --context $CI_PROJECT_DIR \
        --dockerfile $CI_PROJECT_DIR/Dockerfile \
        --destination $IMAGE_NAME:$IMAGE_TAG \
        --destination $IMAGE_NAME:latest \
        --insecure \
        --skip-tls-verify
  only:
    - develop
    - main

update-helm:
  stage: update-helm
  image: alpine:latest
  tags:
    - arm64
    - docker
  script:
    - sh update-helm.sh
  only:
    - main
```

### frontend 차이점

React/Vite는 빌드 타임에 API URL이 번들에 포함된다. 런타임 환경변수 주입이 불가능한 구조라 kaniko 빌드 시 `--build-arg`로 넘겨줘야 한다.

```yaml
    - /kaniko/executor \
        --context $CI_PROJECT_DIR \
        --dockerfile $CI_PROJECT_DIR/Dockerfile \
        --build-arg VITE_API_URL=$VITE_API_URL \   # frontend만 추가
        --destination $IMAGE_NAME:$IMAGE_TAG \
        --destination $IMAGE_NAME:latest \
        --insecure \
        --skip-tls-verify
```

`VITE_API_URL`은 GitLab CI/CD Variables에 `http://api.wafer.local:32088`로 등록해뒀다.

</details>

---

<details>
<summary><h3>6. kaniko를 선택한 이유</h3></summary>

Docker-in-Docker(DinD) 방식은 privileged 컨테이너 안에서 Docker 데몬을 띄우는 구조라 보안 리스크가 있고, ARM64 아키텍처에서 불안정한 케이스가 있다.

kaniko는 데몬 없이 컨테이너 레이어를 직접 조작해서 이미지를 빌드하므로 더 안전하고, ARM64 빌드를 공식 지원한다.

| 항목 | Docker-in-Docker | kaniko |
|------|-----------------|--------|
| Docker daemon 필요 여부 | 필요 | 불필요 |
| ARM64 지원 | 불안정 | 공식 지원 |
| HTTP registry 지원 | daemon.json 수정 필요 | `--insecure` 플래그로 해결 |
| 보안 | privileged 필수 | privileged 불필요 |

`v1.23.2-debug` 태그를 사용한 이유: debug 이미지에 shell이 포함되어 있어서 `entrypoint: [""]` 오버라이드 후 script 블록 실행이 가능하다.

</details>

---

<details>
<summary><h3>7. Registry 인증 처리</h3></summary>

kaniko는 `config.json`을 `/kaniko/.docker/` 경로에서 읽는다. CI/CD 내장 변수인 `CI_REGISTRY_USER`, `CI_REGISTRY_PASSWORD`를 활용해 빌드 시점에 동적으로 생성한다. 별도 Secret 파일을 Git에 커밋하거나 외부에 저장할 필요 없이 처리된다.

```bash
echo "{\"auths\":{\"gitlab.local:5050\":{\"username\":\"$CI_REGISTRY_USER\",\"password\":\"$CI_REGISTRY_PASSWORD\"}}}" \
  > /kaniko/.docker/config.json
```

</details>

---

<details>
<summary><h3>8. update-helm.sh</h3></summary>

```sh
#!/bin/sh
apk add --no-cache git

git config --global user.email "gitlab-ci@gitlab.local"
git config --global user.name "GitLab CI"
git config --global http.sslVerify false

git clone http://root:${HELM_REPO_TOKEN}@gitlab.local:8929/root/kim-minji-helm.git

cd kim-minji-helm
sed -i "s/tag:.*/tag: \"${CI_COMMIT_SHORT_SHA}\"/" backend/values.yaml

git add backend/values.yaml
git commit -m "ci: update backend tag ${CI_COMMIT_SHORT_SHA}"
git push origin main
```

`HELM_REPO_TOKEN`은 GitLab Personal Access Token으로, 각 서비스 레포의 CI/CD Variables에 등록해서 kim-minji-helm 레포에 push 권한을 부여했다.

`sed -i "s/tag:.*/tag: \"${SHA}\"/"` 가 values.yaml의 tag 필드를 커밋 SHA로 교체하면 ArgoCD가 3분 이내 감지해서 자동 배포한다.

서비스별 교체 대상 경로:

| 서비스 | sed 대상 경로 |
|--------|--------------|
| backend | `backend/values.yaml` |
| frontend | `frontend/values.yaml` |
| ai-serving | `ai-serving/values.yaml` |

</details>

---

<details>
<summary><h3>9. CI/CD Variables 설정</h3></summary>

GitLab UI → 각 레포 → Settings → CI/CD → Variables

| 변수명 | 설명 | 비고 |
|--------|------|------|
| `CI_REGISTRY_USER` | GitLab registry 사용자 | 자동 제공 (내장 변수) |
| `CI_REGISTRY_PASSWORD` | GitLab registry 패스워드 | 자동 제공 (내장 변수) |
| `HELM_REPO_TOKEN` | kim-minji-helm push용 PAT | 각 서비스 레포에 등록, Masked 처리 |
| `VITE_API_URL` | React 빌드 타임 API URL | frontend 레포에만 등록 |

</details>

---

<details>
<summary><h3>10. 이미지 태그 전략</h3></summary>

```
gitlab.local:5050/root/kim-minji-backend:abc1234  ← SHA 태그 (롤백 추적)
gitlab.local:5050/root/kim-minji-backend:latest   ← 최신 태그 (동시 push)
```

SHA 태그를 Helm values.yaml에 기록해서 ArgoCD가 어느 커밋 기준으로 배포됐는지 추적 가능하다. 롤백 시 values.yaml의 tag를 이전 SHA로 되돌리면 ArgoCD가 감지해서 자동으로 이전 이미지로 재배포한다.

</details>

---

<details>
<summary><h3>11. 파이프라인 동작 확인 명령어</h3></summary>

```bash
# k3s-w1에서 — runner 상태 확인
sudo gitlab-runner status

# 최근 빌드된 이미지 확인
docker images | grep kim-minji

# runner 로그 확인
sudo journalctl -u gitlab-runner -f
```

```bash
# k3s-cp1에서 — 현재 배포된 이미지 태그 확인
kubectl get deployment -n application backend-backend \
  -o jsonpath='{.spec.template.spec.containers[0].image}'

# ArgoCD 동기화 상태 확인
kubectl get application -n gitops
```

</details>

---

<details>
<summary><h3>12. 트러블슈팅</h3></summary>

---

### T-1. Docker Registry HTTPS 오류 → kaniko 전환

**증상**

초기 `docker login` + `docker build` + `docker push` 조합으로 설계했으나 CI 실행 시 다음 오류 발생.

```
Get "https://gitlab.local:5050/v2/":
http: server gave HTTP response to HTTPS client
```

**원인**

GitLab Registry를 HTTP로 운영 중인데, Docker client는 기본적으로 HTTPS로 연결을 시도한다. 이를 해결하려면 `/etc/docker/daemon.json`에 `insecure-registries`를 추가하고 daemon을 재시작해야 한다.

runner는 Docker executor로 동작하며 CI Job은 컨테이너 안에서 실행된다. `daemon.json` 수정은 host 노드(k3s-w1)에 직접 해야 하는데, CI 파이프라인 안에서는 불가능하다.

**해결**

Docker daemon 없이도 빌드 가능한 kaniko로 전환. `--insecure`, `--skip-tls-verify` 플래그로 HTTP registry 환경에 대응했다.

```yaml
image:
  name: gcr.io/kaniko-project/executor:v1.23.2-debug
  entrypoint: [""]
script:
  - /kaniko/executor --insecure --skip-tls-verify ...
```

**재발 방지**

온프레미스 HTTP registry 환경에서는 처음부터 kaniko 같은 daemonless 빌드 도구를 선택하는 것이 맞다.

---

### T-2. ARM64 환경 helper 이미지 플랫폼 불일치

**증상**

kaniko 전환 후에도 runner가 Job 시작 전 helper 컨테이너를 pull하는 단계에서 실패.

```
standard_init_linux.go:228: exec user process caused: exec format error
```

**원인**

gitlab-runner가 Job 실행 시 자동으로 `gitlab/gitlab-runner-helper` 이미지를 pull하는데, 기본 태그가 `x86_64` 아키텍처 이미지다. k3s-w1은 ARM64(M5 기반 UTM VM)라 실행 불가.

**해결**

`config.toml`에 ARM64용 helper 이미지를 명시적으로 지정한다.

```bash
# k3s-w1에서 실행
sudo vi /etc/gitlab-runner/config.toml
```

```toml
[runners.docker]
  helper_image = "gitlab/gitlab-runner-helper:arm64-latest"
```

```bash
sudo gitlab-runner restart
```

**재발 방지**

ARM64 환경에서 gitlab-runner 설치 시 `helper_image` 설정은 필수다. `exec format error` 메시지가 보이면 가장 먼저 아키텍처를 확인한다.

```bash
# 노드 아키텍처 확인
uname -m  # aarch64 → ARM64
```

---

### T-3. CI_JOB_TOKEN으로 타 레포 push 권한 없음 (403)

**증상**

`update-helm.sh`에서 `kim-minji-helm` 레포에 git push 시도 시 실패.

```
remote: You are not allowed to push code to this project.
fatal: unable to access 'http://gitlab.local:8929/root/kim-minji-helm.git/':
The requested URL returned error: 403
```

**원인**

GitLab의 `CI_JOB_TOKEN`은 현재 파이프라인이 실행 중인 레포에 대해서만 write 권한을 가진다. 애플리케이션 레포(kim-minji-backend 등)의 CI에서 Helm 레포(kim-minji-helm)를 업데이트하는 것은 cross-project write이므로 기본적으로 차단된다.

```sh
# 실패한 방식
git clone http://gitlab-ci-token:${CI_JOB_TOKEN}@gitlab.local:8929/root/kim-minji-helm.git
```

**해결**

GitLab 프로필에서 Personal Access Token(PAT)을 `write_repository` 권한으로 발급하고, 각 서비스 레포의 CI/CD Variables에 `HELM_REPO_TOKEN`으로 등록.

```
GitLab UI → 우측 상단 프로필 → Access Tokens
→ write_repository 권한 선택 → 발급
```

```
Settings → CI/CD → Variables
→ Key: HELM_REPO_TOKEN / Value: glpat-xxxx
→ Masked: ON  ← 파이프라인 로그 노출 방지
→ Protected: ON  ← main 브랜치에서만 사용
```

```sh
# 수정된 방식
git clone http://root:${HELM_REPO_TOKEN}@gitlab.local:8929/root/kim-minji-helm.git
```

**재발 방지**

멀티 레포 GitOps 구조에서는 `CI_JOB_TOKEN`의 scope 제한을 설계 단계에서 인지해야 한다. cross-project write가 필요한 경우 PAT을 사용하되, 최소 권한(`write_repository`만)을 부여하고 반드시 Masked 처리한다.

---

### T-4. GitLab Runner clone 실패 (Docker 내부 IP 문제)

**증상**

T-3 해결 후에도 runner가 소스코드를 clone하는 단계에서 간헐적으로 실패.

```
fatal: unable to access 'http://gitlab.local:8929/root/kim-minji-backend.git/':
Could not resolve host: gitlab.local
```

**원인**

runner 컨테이너는 `gitlab_default` Docker 네트워크 안에서 실행된다. `gitlab.local` DNS 조회 시 `192.168.0.157`(k3s-w1 호스트 IP)를 경유하는 경로가 Docker 네트워크 NAT 처리 방식에 따라 불안정했다. 같은 `gitlab_default` 네트워크 안에 gitlab 컨테이너가 있으므로 내부 IP `172.18.0.2`로 직접 접근하는 게 안정적이다.

**해결**

`config.toml`에 `clone_url`을 gitlab 컨테이너 내부 IP로 고정.

```bash
# k3s-w1에서 실행
sudo vi /etc/gitlab-runner/config.toml
```

```toml
[[runners]]
  clone_url = "http://172.18.0.2:8929"

  [runners.docker]
    network_mode = "gitlab_default"
    extra_hosts = ["gitlab.local:192.168.0.157"]
```

```bash
sudo gitlab-runner restart
```

**재발 방지**

Docker 기반 runner는 `network_mode`를 gitlab과 같은 네트워크로 설정하고, `clone_url`은 항상 컨테이너 내부 IP를 사용한다. 호스트 IP를 경유하는 경로는 NAT 처리 방식에 따라 불안정할 수 있다.

</details>



<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [NetworkPolicy 구성](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/NetworkPolicy-configuration) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [Helm Chart 구성](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Helm-Chart-Configuration-for-Microservices) |