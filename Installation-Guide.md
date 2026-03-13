

> 본 문서는 ARM64 기반 온프레미스 Kubernetes 클러스터 환경에서  
> **AI 기반 웨이퍼 결함 분석 플랫폼**을 구축하기 위한 인프라 설치 가이드이다.  
>  
> VM 생성부터 Kubernetes 클러스터 구성, GitOps 기반 애플리케이션 배포까지  
> 전체 시스템 환경을 재현할 수 있도록 단계별 절차를 설명한다.

---

<details>
<summary><h3>1. 사전 요구사항 (Prerequisites)</h3></summary>

<br>

본 프로젝트는 ARM64 기반 온프레미스 Kubernetes 환경에서 동작하도록 설계되었다.  
실습 환경은 Apple Silicon 기반 Mac 환경과 UTM Hypervisor를 사용하여 구성하였다.

### 1.1 호스트 환경

| 항목 | 내용 |
|---|---|
| Host | MacBook Pro M5 |
| Hypervisor | UTM |
| OS | Ubuntu 22.04 ARM64 |

### 1.2 VM 구성

| VM | vCPU | RAM | 역할 |
|---|---|---|---|
| k3s-cp1 | 4 | 8G | Control Plane, ArgoCD, Ingress |
| k3s-w1 | 4 | 12G | Frontend / Backend / MySQL / MinIO / GitLab |
| k3s-ai2 | 4 | 8G | AI Inference 전용 노드 |

### 1.3 네트워크 설계

| VM | IP | Gateway |
|---|---|---|
| k3s-cp1 | 192.168.0.57 | 192.168.0.1 |
| k3s-w1 | 192.168.0.157 | 192.168.0.1 |
| k3s-ai2 | 192.168.0.240 | 192.168.0.1 |

클러스터는 `192.168.0.0/24` 내부 네트워크에서 동작하며  
Pod 네트워크는 Kubernetes 내부 CIDR `10.42.0.0/16`을 사용한다.

</details>

<br>

<details>
<summary><h3>2. UTM VM 생성</h3></summary>

<br>

UTM을 사용하여 ARM64 Ubuntu VM 3대를 생성한다.

### 생성 절차

1️⃣ UTM 실행  
2️⃣ `+` → **Virtualize**  
3️⃣ **Linux 선택**  
4️⃣ Ubuntu ARM64 ISO 선택  
5️⃣ CPU / RAM 설정  
6️⃣ 디스크 50GB 이상 할당  
7️⃣ Network Mode : **Bridged**

Bridged 모드를 사용해야 VM이 물리 네트워크에 직접 연결되어  
노드 간 통신이 가능하다.

### VM 이름

```
k3s-cp1
k3s-w1
k3s-ai2
```

</details>

<br>

<details>
<summary><h3>3. Ubuntu 초기 설정</h3></summary>

<br>

세 VM 모두 동일하게 수행한다.

### 3.1 패키지 업데이트

```bash
sudo apt update && sudo apt upgrade -y
```

운영 환경 안정성을 위해 최신 패키지를 유지한다.

### 3.2 필수 패키지 설치

```bash
sudo apt install -y curl wget git vim net-tools
```

| 패키지 | 목적 |
|---|---|
| curl | Kubernetes 설치 |
| git | GitOps |
| net-tools | 네트워크 확인 |
| vim | 설정 편집 |

### 3.3 hostname 설정

```bash
sudo hostnamectl set-hostname k3s-cp1
```

각 VM에 맞게 hostname을 설정한다.

hostname은 Kubernetes node 이름으로 사용된다.

### 3.4 hosts 설정

클러스터 내부 노드 이름 해석을 위해 `/etc/hosts`를 설정한다.

```bash
sudo tee -a /etc/hosts <<EOF
192.168.0.57  k3s-cp1
192.168.0.157 k3s-w1
192.168.0.240 k3s-ai2
192.168.0.157 gitlab.local
EOF
```

### 검증

```bash
ping k3s-cp1
ping gitlab.local
```

### 3.5 Swap 비활성화

k3s는 swap이 활성화된 환경에서 정상 동작하지 않는다.

```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab
```

확인

```bash
free -h
```

Swap 값이 `0`이어야 한다.

</details>

<br>

<details>
<summary><h3>4. 네트워크 설정 (Netplan)</h3></summary>

<br>

각 VM에 고정 IP를 설정한다.

### 설정 파일 생성

```bash
sudo tee /etc/netplan/10-static.yaml
```

### 예시 (k3s-cp1)

```yaml
network:
  version: 2
  ethernets:
    enp0s1:
      dhcp4: false
      addresses:
        - 192.168.0.57/24
      routes:
        - to: default
          via: 192.168.0.1
      nameservers:
        addresses: [8.8.8.8,8.8.4.4]
```

### 적용

```bash
sudo netplan apply
```

### 검증

```bash
ip addr
ping 192.168.0.1
```

</details>

<br>

<details>
<summary><h3>5. k3s 클러스터 구축</h3></summary>

<br>

본 프로젝트는 경량 Kubernetes 배포판인 **k3s**를 사용한다.

### k3s 선택 이유

- ARM64 환경 호환성
- 경량 Control Plane
- 온프레미스 환경에 적합

또한 기본 CNI인 **flannel 대신 Calico**를 사용하기 위해  
flannel을 비활성화한다.

### 5.1 Control Plane 설치

`k3s-cp1`에서 실행

```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="\
  --disable traefik \
  --disable servicelb \
  --flannel-backend=none \
  --cluster-cidr=10.42.0.0/16 \
  --disable-network-policy \
  --node-ip=192.168.0.57" sh -
```

| 옵션 | 의미 |
|---|---|
| disable traefik | Ingress를 nginx로 대체 |
| flannel-backend=none | flannel 비활성화 |
| cluster-cidr | Pod 네트워크 범위 |

### 5.2 kubeconfig 설정

```bash
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config
```

환경 변수 설정

```bash
echo 'export KUBECONFIG=~/.kube/config' >> ~/.bashrc
source ~/.bashrc
```

### 검증

```bash
kubectl get nodes
```

### 5.3 Worker 노드 Join

토큰 확인

```bash
sudo cat /var/lib/rancher/k3s/server/node-token
```

Worker join

```bash
curl -sfL https://get.k3s.io | \
K3S_URL=https://192.168.0.57:6443 \
K3S_TOKEN=<NODE_TOKEN> \
INSTALL_K3S_EXEC="--node-ip=192.168.0.157" sh -
```

### 검증

```bash
kubectl get nodes -o wide
```

</details>

<br>

<details>
<summary><h3>6. Calico CNI 설치</h3></summary>

<br>

Calico는 Kubernetes에서 네트워크 정책과 고급 네트워크 기능을 제공하는 CNI이다.

### Calico 사용 이유

- NetworkPolicy 지원
- VXLAN 기반 Overlay 네트워크
- 멀티노드 안정성

### 설치

```bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/tigera-operator.yaml
```

### Calico 네트워크 설정

```bash
kubectl apply -f calico-custom-resources.yaml
```

설정

- CIDR : `10.42.0.0/16`
- Encapsulation : `VXLAN`

### 설치 확인

```bash
kubectl get pods -n calico-system
```

모든 Pod가 Running 상태가 될 때까지 대기한다.

</details>

<br>

<details>
<summary><h3>7. GitLab 설치</h3></summary>

<br>

GitLab은 CI/CD 파이프라인과 Container Registry를 제공한다.

메모리 사용량이 높기 때문에  
RAM이 가장 많은 `k3s-w1`에서 Docker 기반으로 실행한다.

### Docker 설치

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
newgrp docker
```

### GitLab 실행

```bash
docker run -d \
--name gitlab \
--restart always \
--hostname gitlab.local \
-p 8929:80 \
-p 5050:5050 \
-v /srv/gitlab/config:/etc/gitlab \
-v /srv/gitlab/logs:/var/log/gitlab \
-v /srv/gitlab/data:/var/opt/gitlab \
gitlab/gitlab-ce:latest
```

</details>

<br>

<details>
<summary><h3>8. CoreDNS Custom 설정</h3></summary>

<br>

Kubernetes Pod 내부에서 `gitlab.local` 도메인을 해석할 수 있도록 CoreDNS를 수정한다.

```bash
kubectl edit configmap coredns -n kube-system
```

추가 설정

```yaml
gitlab.local:53 {
    hosts {
        192.168.0.157 gitlab.local
        fallthrough
    }
}
```

</details>

<br>

<details>
<summary><h3>9. ArgoCD 설치</h3></summary>

<br>

ArgoCD는 GitOps 방식으로 Kubernetes 배포를 자동화하는 도구이다.

### 설치

```bash
kubectl create namespace gitops
kubectl apply -n gitops -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

### 확인

```bash
kubectl get pods -n gitops
```

</details>

<br>

<details>
<summary><h3>10. Nginx Ingress 설치</h3></summary>

<br>

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml
```

### 검증

```bash
kubectl get pods -n ingress-nginx
```

</details>

<br>

<details>
<summary><h3>11. GitLab Runner 설치</h3></summary>

<br>

GitLab Runner는 CI Pipeline을 실행하는 역할을 한다.

### 설치

```bash
docker run -d \
--name gitlab-runner \
--restart always \
-v /srv/gitlab-runner/config:/etc/gitlab-runner \
-v /var/run/docker.sock:/var/run/docker.sock \
gitlab/gitlab-runner:latest
```

</details>

<br>

<details>
<summary><h3>12. Sealed Secrets 설치</h3></summary>

<br>

Sealed Secrets는 GitOps 환경에서 Kubernetes Secret을 암호화하여  
Git 저장소에 안전하게 저장하기 위한 도구이다.

### 설치

```bash
kubectl apply -f https://github.com/bitnami-labs/sealed-secrets/releases/latest/download/controller.yaml
```

</details>

<br>

<details>
<summary><h3>13. 애플리케이션 배포 (GitOps)</h3></summary>

<br>

ArgoCD를 통해 Helm 기반 애플리케이션을 배포한다.

### 배포

```bash
kubectl apply -f argocd-applications.yaml
```

### 배포 확인

```bash
kubectl get applications -n gitops
```

</details>

<br>




<details>
<summary><h3>14. 배포 흐름 (Deployment Flow)</h3></summary>

<br>

본 프로젝트는 **GitLab CI + Container Registry + ArgoCD**를 결합한  
GitOps 기반 배포 구조를 사용한다.

전체 배포 흐름은 다음과 같다.

```text
Developer Push
↓
GitLab Repository
↓
GitLab CI Pipeline
↓
Container Image Build (Kaniko)
↓
GitLab Container Registry
↓
Helm values 이미지 태그 업데이트
↓
ArgoCD Sync
↓
Kubernetes Cluster 반영
```

### 단계별 설명

#### 14.1 소스코드 반영

개발자가 애플리케이션 소스코드를 GitLab 저장소에 push하면  
GitLab CI 파이프라인이 자동으로 실행된다.

#### 14.2 이미지 빌드

GitLab Runner는 Kaniko를 사용하여 ARM64 환경에서  
컨테이너 이미지를 빌드하고 GitLab Container Registry에 push한다.

#### 14.3 배포 정의 갱신

CI 단계에서 Helm values 파일의 이미지 태그를  
최신 커밋 기준으로 자동 갱신한다.

#### 14.4 GitOps 동기화

ArgoCD는 Git 저장소의 변경 사항을 감지하고  
클러스터 상태를 Git 선언 상태와 동기화한다.

#### 14.5 Kubernetes 반영

최종적으로 Kubernetes 클러스터에 Deployment / Service / Ingress 등  
리소스가 반영되어 서비스가 업데이트된다.

### 검증 명령어

ArgoCD Application 확인

```bash
kubectl get applications -n gitops
```

배포 상태 확인

```bash
kubectl get pods -A
kubectl get deploy -A
kubectl get ingress -A
```

이미지 반영 확인

```bash
kubectl describe deployment -n application <deployment-name>
```

</details>

<br>

<details>
<summary><h3>15. 클러스터 검증 (Cluster Validation)</h3></summary>

<br>

설치가 완료된 후에는 노드 / 네트워크 / 플랫폼 / 애플리케이션 / 관측 시스템이  
정상적으로 동작하는지 단계적으로 검증해야 한다.

### 15.1 노드 상태 검증

모든 노드가 Ready 상태인지 확인한다.

```bash
kubectl get nodes -o wide
```

확인 기준

- `k3s-cp1`, `k3s-w1`, `k3s-ai2` 모두 Ready
- 내부 IP 정상 설정
- Roles 정상 표시

### 15.2 시스템 Pod 상태 검증

전체 네임스페이스 Pod 상태 확인

```bash
kubectl get pods -A -o wide
```

확인 기준

- CrashLoopBackOff 없음
- Pending 장기 지속 없음
- 주요 시스템 Pod Running

확인 대상 Namespace

- kube-system
- calico-system
- gitops
- ingress-nginx
- application
- storage
- ai-serving

### 15.3 네트워크 검증

CoreDNS 확인

```bash
kubectl get pods -n kube-system | grep coredns
kubectl get configmap coredns -n kube-system -o yaml
```

Pod 내부 DNS 테스트

```bash
kubectl run dns-test --rm -it \
--image=busybox:1.36 \
--restart=Never \
-- nslookup gitlab.local
```

Service 확인

```bash
kubectl get svc -A
```

확인 대상

- Backend
- MinIO
- MySQL
- AI Serving

### 15.4 Ingress 검증

Ingress 리소스 확인

```bash
kubectl get ingress -A
```

외부 접근 테스트

```bash
curl -I http://app.wafer.local
curl -I http://api.wafer.local
curl -I http://ai.wafer.local/health
```

확인 기준

- Frontend 응답
- Backend 응답
- AI Serving `/health` 응답

### 15.5 스토리지 검증

PVC 상태 확인

```bash
kubectl get pvc -A
```

확인 기준

- MySQL / MinIO PVC `Bound`
- Pending 없음

Pod-PVC 연결 확인

```bash
kubectl describe pod -n storage <mysql-pod-name>
kubectl describe pod -n storage <minio-pod-name>
```

### 15.6 ArgoCD 검증

ArgoCD Application 상태 확인

```bash
kubectl get applications -n gitops
```

확인 기준

- Synced
- Healthy

상세 확인

```bash
kubectl describe application -n gitops <app-name>
```

### 15.7 AI 서비스 검증

```bash
kubectl get pods -n ai-serving -o wide
kubectl logs -n ai-serving <ai-serving-pod-name> --tail=100
```

확인 포인트

- 모델 로딩 성공
- `/health` readiness 정상
- 예외 로그 없음

### 15.8 Backend 검증

```bash
kubectl get pods -n application -o wide
kubectl logs -n application <backend-pod-name> --tail=100
```

확인 포인트

- MinIO 연결 성공
- MySQL 연결 성공
- AI Serving 호출 오류 없음

### 15.9 모니터링 검증

```bash
kubectl get pods -n monitoring
kubectl get svc -n monitoring
```

ServiceMonitor 확인

```bash
kubectl get servicemonitor -A
```

Grafana 접속 확인

```bash
curl -I http://grafana.wafer.local
```

확인 기준

- Grafana 응답
- Prometheus Target 수집
- Loki / Promtail Running

### 15.10 최종 검증 체크리스트

| 항목 | 검증 기준 |
|---|---|
| 노드 상태 | 모든 노드 Ready |
| 시스템 Pod | 주요 Pod Running |
| DNS | gitlab.local 내부 해석 가능 |
| Ingress | app/api/ai/grafana 도메인 접근 가능 |
| 스토리지 | PVC Bound |
| GitOps | ArgoCD Synced / Healthy |
| AI Serving | 모델 로딩 완료 및 health 응답 |
| Monitoring | Prometheus / Grafana / Loki 정상 구동 |

</details>

<br>

<details>
<summary><h3>16. 트러블슈팅 (Troubleshooting)</h3></summary>

<br>

본 프로젝트 환경에서 자주 발생할 수 있는 대표적인 문제와  
점검 방법을 정리한다.

### 16.1 Worker 노드 Join 실패

증상

- `kubectl get nodes`에 worker 노드 미표시
- join 실패

점검

```bash
curl -k https://192.168.0.57:6443
sudo cat /var/lib/rancher/k3s/server/node-token
sudo journalctl -u k3s-agent -f
```

원인 후보

- 토큰 오류
- 네트워크 차단
- node-ip 오입력

---

### 16.2 Calico Pod 비정상

증상

- calico-system Pod Pending / CrashLoopBackOff

점검

```bash
kubectl get pods -n calico-system
kubectl describe pod -n calico-system <pod>
kubectl logs -n calico-system <pod>
```

원인 후보

- flannel 비활성화 미설정
- CIDR 충돌
- Custom Resource 오류

---

### 16.3 CoreDNS gitlab.local 해석 실패

증상

- Pod 내부에서 gitlab.local 접근 불가

점검

```bash
kubectl get configmap coredns -n kube-system -o yaml
kubectl get pods -n kube-system | grep coredns
```

DNS 테스트

```bash
kubectl run dns-test --rm -it \
--image=busybox:1.36 \
--restart=Never \
-- nslookup gitlab.local
```

조치

```bash
kubectl rollout restart deployment coredns -n kube-system
```

---

### 16.4 Ingress 접속 실패

증상

- `app.wafer.local` 접속 불가

점검

```bash
kubectl get ingress -A
kubectl describe ingress -A
kubectl get pods -n ingress-nginx
```

클라이언트 hosts 확인

```bash
cat /etc/hosts
```

---

### 16.5 PVC Pending

증상

- MySQL / MinIO Pod Pending

점검

```bash
kubectl get pvc -A
kubectl describe pvc -n storage <pvc>
kubectl get storageclass
```

---

### 16.6 ArgoCD Sync 실패

증상

- Application OutOfSync

점검

```bash
kubectl get applications -n gitops
kubectl describe application -n gitops <app>
kubectl logs -n gitops deployment/argocd-application-controller
```

---

### 16.7 AI Serving Health 실패

증상

- `/health` 503

점검

```bash
kubectl get pods -n ai-serving
kubectl logs -n ai-serving <pod> --tail=200
```

확인

- 모델 다운로드
- MinIO 연결
- readiness probe

---

### 16.8 Backend → AI 호출 실패

점검

```bash
kubectl logs -n application <backend-pod>
kubectl get svc -n ai-serving
kubectl get svc -n storage
```

확인

- Service 이름
- Endpoint
- Secret 환경변수

---

### 16.9 GitLab Runner 실행 실패

점검

```bash
docker ps | grep gitlab-runner
docker logs gitlab-runner --tail=100
```

원인 후보

- Runner 등록 미완료
- Docker socket 문제
- ARM64 이미지 미지원

---

### 16.10 기본 진단 명령어

```bash
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl get svc -A
kubectl get ingress -A
kubectl get pvc -A
kubectl get applications -n gitops
kubectl get servicemonitor -A
kubectl describe pod -A
kubectl logs -n <namespace> <pod-name> --tail=200
```

위 명령어만으로 대부분의 초기 장애 상황을 빠르게 확인할 수 있다.

</details>

<br>

<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [로드맵](https://github.com/msp-architect-2026/kim-minji/wiki/Roadmap) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [문제 정의](https://github.com/msp-architect-2026/kim-minji/wiki/Problem-Statement) |