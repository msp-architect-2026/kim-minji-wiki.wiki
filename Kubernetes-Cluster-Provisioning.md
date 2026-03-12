## ▍Kubernetes 클러스터 구축

본 문서는 로컬 ARM64 환경에서 Kubernetes 클러스터를 구축한 과정과  
네트워크 설계, 설치 절차, 트러블슈팅을 정리한 문서이다.



<details>
<summary><h3>1. 개요</h3></summary>

<br>

MacBook Pro M5 위에 UTM 하이퍼바이저로 3개의 Ubuntu VM을 생성하고  
k3s 기반 Kubernetes 클러스터를 구축하였다.

클러스터 구조

```
Control Plane : 1
Worker Node   : 2
```

기본 CNI인 **Flannel 대신 Calico를 사용**하여  
NetworkPolicy 기반 네임스페이스 간 접근 제어를 구현하였다.

</details>



<details>
<summary><h3>2. 환경 구성</h3></summary>

<br>

### 하드웨어 / 하이퍼바이저

| 항목 | 내용 |
|------|------|
| Host | MacBook Pro M5 |
| Hypervisor | UTM |
| Architecture | ARM64 |

---

### 노드 구성

| 노드 | IP | 역할 | vCPU | RAM |
|------|----|------|------|-----|
| k3s-cp1 | 192.168.0.57 | Control Plane | 4 | 8G |
| k3s-w1 | 192.168.0.157 | Worker (Application) | 4 | 12G |
| k3s-ai2 | 192.168.0.240 | Worker (AI) | 4 | 8G |

---

### 소프트웨어 버전

| 항목 | 버전 |
|------|------|
| OS | Ubuntu 22.04.5 LTS |
| Kernel | 5.15.0 |
| k3s | v1.34.5 |
| Calico | v3.27.3 |
| CoreDNS | 1.14.1 |
| Runtime | containerd |

</details>



<details>
<summary><h3>3. 네트워크 설계</h3></summary>

<br>

클러스터 구축 시 가장 중요한 요소는 **CIDR 대역 분리**이다.

Pod CIDR과 Node CIDR이 겹칠 경우  
Calico가 Node IP를 Pod 내부 주소로 오인하여  
클러스터 전체 통신이 마비될 수 있다.

초기 구축 과정에서 실제로 이 문제로 인해  
클러스터를 전면 초기화하였다.

---

### 네트워크 대역

| 구분 | CIDR | 설명 |
|-----|------|------|
| Node Network | 192.168.0.0/24 | VM IP 대역 |
| Pod Network | 10.42.0.0/16 | Pod Overlay |
| Service Network | 10.43.0.0/16 | ClusterIP |

설계 원칙

```
Node CIDR ≠ Pod CIDR ≠ Service CIDR
```

</details>



<details>
<summary><h3>4. 설치 과정</h3></summary>

<br>

### 4.1 사전 작업 (모든 노드)

```bash
sudo hostnamectl set-hostname k3s-cp1
sudo hostnamectl set-hostname k3s-w1
sudo hostnamectl set-hostname k3s-ai2
```

hosts 등록

```bash
sudo tee -a /etc/hosts <<EOF
192.168.0.57  k3s-cp1
192.168.0.157 k3s-w1
192.168.0.240 k3s-ai2
192.168.0.157 gitlab.local
EOF
```

커널 모듈 확인

```bash
sudo modprobe br_netfilter
sudo modprobe overlay
```

---

### 4.2 Control Plane 설치

```bash
curl -sfL https://get.k3s.io | sh -s - server \
  --node-ip=192.168.0.57 \
  --cluster-cidr=10.42.0.0/16 \
  --service-cidr=10.43.0.0/16 \
  --disable=traefik \
  --flannel-backend=none \
  --disable-network-policy
```

토큰 확인

```bash
sudo cat /var/lib/rancher/k3s/server/node-token
```

kubectl 설정

```bash
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config
```

---

### 4.3 Calico 설치

Operator 방식 설치

```bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.3/manifests/tigera-operator.yaml
```

Installation CR

```yaml
apiVersion: operator.tigera.io/v1
kind: Installation
metadata:
  name: default
spec:
  calicoNetwork:
    ipPools:
    - cidr: 10.42.0.0/16
      blockSize: 26
      encapsulation: VXLAN
      natOutgoing: Enabled
      nodeSelector: all()
```

VXLAN 선택 이유

- UTM 가상 네트워크 환경
- BGP 라우팅 불안정

---

### 4.4 Worker 노드 조인

k3s-w1

```bash
curl -sfL https://get.k3s.io | \
K3S_URL=https://192.168.0.57:6443 \
K3S_TOKEN=<node-token> \
INSTALL_K3S_EXEC="agent --node-ip=192.168.0.157" \
sh -
```

k3s-ai2

```bash
curl -sfL https://get.k3s.io | \
K3S_URL=https://192.168.0.57:6443 \
K3S_TOKEN=<node-token> \
INSTALL_K3S_EXEC="agent --node-label role=ai-serving" \
sh -
```

노드 확인

```bash
kubectl get nodes -o wide
```

</details>



<details>
<summary><h3>5. CoreDNS 설정</h3></summary>

<br>

GitLab 도메인 내부 DNS 등록

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: coredns-custom
  namespace: kube-system
data:
  gitlab.server: |
    gitlab.local:53 {
        hosts {
            192.168.0.157 gitlab.local
            fallthrough
        }
    }
```

DNS 확인

```bash
nslookup gitlab.local
```

---

### CoreDNS 고정 배치

CoreDNS는 클러스터 DNS의 단일 장애점이다.

k3s-ai2로 스케줄링될 경우  
네트워크 문제 발생 시 클러스터 전체 DNS 장애가 발생한다.

따라서 Control Plane에 고정한다.

```bash
kubectl patch deployment coredns -n kube-system
```

</details>



<details>
<summary><h3>6. 클러스터 상태 검증</h3></summary>

<br>

노드 상태

```bash
kubectl get nodes -o wide
```

시스템 Pod

```bash
kubectl get pods -n kube-system
kubectl get pods -n calico-system
```

DNS 확인

```bash
nslookup kubernetes.default
```

Pod 간 통신 확인

```bash
ping <pod-ip>
```

</details>



<details>
<summary><h3>7. 주요 트러블슈팅</h3></summary>

<br>

### Pod CIDR 충돌

증상

```
dial tcp 10.43.0.1:443 timeout
```

원인

```
Node : 192.168.x.x
Pod  : 192.168.x.x
```

해결

```
Pod CIDR → 10.42.0.0/16
```

---

### iptables 모드 불일치

문제

```
iptables-nft vs iptables-legacy
```

Calico 체인 적용 실패

해결

```
iptables-legacy 통일
```

노드 재조인

---

### CoreDNS 스케줄링 문제

증상

```
nslookup kubernetes.default timeout
```

원인

CoreDNS가 네트워크 불안정 노드에 스케줄링

해결

```
nodeSelector로 cp1 고정
```

---

### 신규 노드 조인 후 ArgoCD 장애

증상

```
ComparisonError
argocd redis lookup 실패
```

원인

ArgoCD 컴포넌트가 신규 노드로 이동

해결

```
ArgoCD → cp1 고정 배치
```

</details>

---

<details>
<summary><h3>8. 설계 결정 근거</h3></summary>

<br>

### k3s 선택 이유

- 단일 바이너리 설치
- ARM64 지원
- 낮은 리소스 사용

---

### Calico 선택 이유

Flannel은 NetworkPolicy 미지원

Calico

- NetworkPolicy 지원
- VXLAN 지원

---

### AI 노드 분리 이유

AI 추론은 CPU / Memory 사용량이 높다.

전용 노드

```
k3s-ai2
```

배치

```yaml
nodeSelector:
  role: ai-serving
```

목적

- 서비스 성능 보호
- 리소스 격리

</details>