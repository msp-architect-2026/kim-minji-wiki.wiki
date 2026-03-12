Installation Guide
1. 사전 요구사항

본 프로젝트는 ARM64 기반 온프레미스 Kubernetes 클러스터 환경에서 AI 기반 웨이퍼 결함 분석 플랫폼을 구축하기 위한 인프라 설치 가이드이다.
본 문서를 통해 VM 생성부터 Kubernetes 클러스터 구성, GitOps 기반 애플리케이션 배포까지 전체 환경을 재현할 수 있다.

1.1 호스트 환경
<html><head></head><body>
항목 | 내용
-- | --
Host | MacBook Pro M5
Hypervisor | UTM
OS | Ubuntu 22.04 ARM64

</body></html>

1.2 VM 구성
<html><head></head><body>
VM | vCPU | RAM | 역할
-- | -- | -- | --
k3s-cp1 | 4 | 8G | Control Plane, ArgoCD, Ingress
k3s-w1 | 4 | 12G | frontend / backend / mysql / minio / GitLab
k3s-ai2 | 4 | 8G | AI inference 전용 노드

</body></html>



1.3 네트워크 설계
<html><head></head><body>
VM | IP | Gateway
-- | -- | --
k3s-cp1 | 192.168.0.57 | 192.168.0.1
k3s-w1 | 192.168.0.157 | 192.168.0.1
k3s-ai2 | 192.168.0.240 | 192.168.0.1

</body></html>
클러스터는 192.168.0.0/24 내부 네트워크에서 동작하며,
Pod 네트워크는 Kubernetes 내부 CIDR 10.42.0.0/16을 사용한다.



2. UTM VM 생성

UTM을 사용하여 ARM64 Ubuntu VM 3대를 생성한다.

생성 절차

1️⃣ UTM 실행
2️⃣ + → Virtualize
3️⃣ Linux 선택
4️⃣ Ubuntu ARM64 ISO 선택
5️⃣ CPU / RAM 설정
6️⃣ 디스크 50GB 이상
7️⃣ Network Mode : Bridged

Bridged 모드를 사용해야 VM이 물리 네트워크에 직접 연결되어 노드 간 통신이 가능하다.

VM 이름은 다음과 같이 설정한다.
k3s-cp1
k3s-w1
k3s-ai2


3. Ubuntu 초기 설정

세 VM 모두 동일하게 수행한다.

3.1 패키지 업데이트
sudo apt update && sudo apt upgrade -y

운영 환경 안정성을 위해 최신 패키지를 유지한다.


3.2 필수 패키지 설치
sudo apt install -y curl wget git vim net-tools

패키지 | 목적
-- | --
curl | Kubernetes 설치
git | GitOps
net-tools | 네트워크 확인
vim | 설정 편집

3.3 hostname 설정
sudo hostnamectl set-hostname k3s-cp1
각 VM에 맞게 변경한다.

hostname은 Kubernetes node 이름으로 사용된다.


3.4 hosts 설정

클러스터 내부 노드 이름 해석을 위해 설정한다.

sudo tee -a /etc/hosts <<EOF
192.168.0.57  k3s-cp1
192.168.0.157 k3s-w1
192.168.0.240 k3s-ai2
192.168.0.157 gitlab.local
EOF

검증

ping k3s-cp1
ping gitlab.local



3.5 swap 비활성화

k3s는 swap이 활성화된 환경에서 정상 동작하지 않는다.

sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab

확인

free -h

Swap 값이 0이어야 한다.



4. 네트워크 설정 (netplan)

각 VM에 고정 IP를 설정한다.

설정 파일 생성
sudo tee /etc/netplan/10-static.yaml

예시 (k3s-cp1)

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

적용

sudo netplan apply

검증

ip addr
ping 192.168.0.1


5. k3s 클러스터 구축

본 프로젝트는 경량 Kubernetes 배포판인 k3s를 사용한다.

k3s 선택 이유

ARM64 환경 호환성

경량 Control Plane

온프레미스 환경 적합

또한 기본 CNI인 flannel 대신 Calico를 사용하기 위해 flannel을 비활성화한다



5.1 Control Plane 설치

k3s-cp1에서 실행

curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="\
  --disable traefik \
  --disable servicelb \
  --flannel-backend=none \
  --cluster-cidr=10.42.0.0/16 \
  --disable-network-policy \
  --node-ip=192.168.0.57" sh -


<html><head></head><body>
옵션 | 의미
-- | --
disable traefik | Ingress를 nginx로 대체
flannel-backend=none | flannel 비활성화
cluster-cidr | Pod 네트워크 범위

</body></html>


5.2 kubeconfig 설정
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config


환경변수 설정

echo 'export KUBECONFIG=~/.kube/config' >> ~/.bashrc
source ~/.bashrc

검증

kubectl get nodes




5.3 Worker 노드 Join
토큰 확인

sudo cat /var/lib/rancher/k3s/server/node-token

Worker join

curl -sfL https://get.k3s.io | \
K3S_URL=https://192.168.0.57:6443 \
K3S_TOKEN=<NODE_TOKEN> \
INSTALL_K3S_EXEC="--node-ip=192.168.0.157" sh -

검증

kubectl get nodes -o wide



6. Calico CNI 설치

Calico는 Kubernetes에서 네트워크 정책과 고급 네트워크 기능을 제공하는 CNI이다.

본 프로젝트에서는 다음 이유로 Calico를 사용한다.

NetworkPolicy 지원

VXLAN 기반 Overlay 네트워크

멀티노드 안정성



설치

kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/tigera-operator.yaml


Calico 네트워크 설정

kubectl apply -f calico-custom-resources.yaml

설정

CIDR : 10.42.0.0/16
encapsulation : VXLAN



설치 확인

kubectl get pods -n calico-system

모든 Pod가 Running 상태가 될 때까지 대기한다.


7. GitLab 설치

GitLab은 CI/CD 파이프라인과 Container Registry를 제공한다.

메모리 사용량이 높기 때문에 RAM이 가장 많은 k3s-w1에서 Docker 기반으로 실행한다.

Docker 설치

curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
newgrp docker

GitLab 실행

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



8. CoreDNS Custom 설정
Kubernetes Pod 내부에서 gitlab.local을 해석하도록 CoreDNS를 수정한다

kubectl edit configmap coredns -n kube-system
추가
gitlab.local:53 {
    hosts {
        192.168.0.157 gitlab.local
        fallthrough
    }
}



9. ArgoCD 설치

ArgoCD는 GitOps 방식으로 Kubernetes 배포를 자동화한다.
설치
kubectl create namespace gitops
kubectl apply -n gitops -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml


확인
kubectl get pods -n gitops


10. Nginx Ingress 설치

kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml


검증

kubectl get pods -n ingress-nginx



11. GitLab Runner 설치

GitLab Runner는 CI Pipeline을 실행하는 역할을 한다.

설치
docker run -d \
--name gitlab-runner \
--restart always \
-v /srv/gitlab-runner/config:/etc/gitlab-runner \
-v /var/run/docker.sock:/var/run/docker.sock \
gitlab/gitlab-runner:latest


12. Sealed Secrets 설치

Sealed Secrets는 GitOps 환경에서 Secret을 암호화하여 Git에 저장하기 위한 도구이다.

설치

kubectl apply -f https://github.com/bitnami-labs/sealed-secrets/releases/latest/download/controller.yaml



13. 앱 배포 (GitOps)

ArgoCD를 통해 Helm 기반 애플리케이션을 배포한다.

kubectl apply -f argocd-applications.yaml

배포 확인

kubectl get applications -n gitops


