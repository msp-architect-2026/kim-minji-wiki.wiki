
<details>
<summary><h3>1. 개요</h3></summary>

MacBook Pro M5 위에 UTM 하이퍼바이저로 3개의 Ubuntu 22.04 VM을 생성하고,  
k3s v1.34.5 기반의 단일 Control Plane + 2 Worker 구조의 클러스터를 구축했다.  
CNI는 기본 Flannel 대신 Calico를 사용해 NetworkPolicy 기반 네임스페이스 간 접근 제어를 구현했다.

</details>

---

<details>
<summary><h3>2. 환경 구성</h3></summary>

### 하드웨어 / 하이퍼바이저

| 항목 | 내용 |
|------|------|
| 호스트 | MacBook Pro M5 |
| 하이퍼바이저 | UTM |
| 아키텍처 | ARM64 (linux/arm64) |

---

### 노드 구성

| 노드 | IP | 역할 | vCPU | RAM |
|------|----|------|------|-----|
| k3s-cp1 | 192.168.0.57 | Control Plane | 4 | 8G |
| k3s-w1 | 192.168.0.157 | Worker (앱 전용) | 4 | 12G |
| k3s-ai2 | 192.168.0.240 | Worker (AI 전용) | 4 | 8G |

---

### 소프트웨어 버전

| 항목 | 버전 |
|------|------|
| OS | Ubuntu 22.04.5 LTS |
| Kernel | 5.15.0-171-generic |
| k3s | v1.34.5+k3s1 |
| Calico | v3.27.3 |
| CoreDNS | 1.14.1 |
| Container Runtime | containerd 2.1.5-k3s1 |

</details>

---

<details>
<summary><h3>3. 네트워크 설계</h3></summary>

클러스터 구축 전 네트워크 대역 설계가 가장 중요하다.  
**Pod CIDR과 Node CIDR이 겹치면 Calico 라우팅이 Node IP를 Pod 내부 주소로 오인해 전체 클러스터 통신이 마비된다.**  
실제로 초기 구축 시 이 문제로 클러스터를 전면 초기화하고 재구축했다. (트러블슈팅 섹션 참고)

| 대역 | CIDR | 비고 |
|------|------|------|
| Node Network | 192.168.0.0/24 | VM IP 대역 |
| Pod Network | 10.42.0.0/16 | Node 대역과 완전 분리 |
| Service Network | 10.43.0.0/16 | ClusterIP 대역 |

</details>

---

<details>
<summary><h3>4. 설치 과정</h3></summary>

### 4-1. 사전 작업 (전체 노드 공통)

각 VM에 고정 IP를 할당하고 호스트명을 설정한다.

```bash
# 호스트명 설정 (각 노드에서 실행)
sudo hostnamectl set-hostname k3s-cp1   # cp1
sudo hostnamectl set-hostname k3s-w1    # w1
sudo hostnamectl set-hostname k3s-ai2   # ai2

# /etc/hosts에 노드 간 이름 등록 (전체 노드 공통)
sudo tee -a /etc/hosts <<EOF
192.168.0.57  k3s-cp1
192.168.0.157 k3s-w1
192.168.0.240 k3s-ai2
192.168.0.157 gitlab.local
EOF
```

```bash
# 커널 모듈 로드 확인 (k3s가 systemd에서 자동 처리하지만 사전 확인)
sudo modprobe br_netfilter
sudo modprobe overlay
```

---

### 4-2. Control Plane 설치 (k3s-cp1)

Flannel을 비활성화하고 Calico를 CNI로 사용하기 위해 `--flannel-backend=none` 옵션을 준다.  
기본 내장 NetworkPolicy 컨트롤러도 비활성화해서 Calico가 전담하도록 한다.

```bash
curl -sfL https://get.k3s.io | sh -s - server \
  --node-ip=192.168.0.57 \
  --cluster-cidr=10.42.0.0/16 \
  --service-cidr=10.43.0.0/16 \
  --disable=traefik \
  --flannel-backend=none \
  --disable-network-policy
```

```bash
# 설치 후 노드 토큰 확인 (워커 조인 시 사용)
sudo cat /var/lib/rancher/k3s/server/node-token

# kubectl 설정
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config
```

---

### 4-3. Calico 설치 (k3s-cp1)

Calico는 Tigera Operator 방식으로 설치한다.  
Operator가 Installation CR을 감시하며 Calico 컴포넌트를 관리한다.

```bash
# Tigera Operator 설치
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.3/manifests/tigera-operator.yaml
```

```bash
# Installation CR 적용 (Pod CIDR을 k3s와 맞춤)
kubectl apply -f - <<EOF
apiVersion: operator.tigera.io/v1
kind: Installation
metadata:
  name: default
spec:
  calicoNetwork:
    ipPools:
    - blockSize: 26
      cidr: 10.42.0.0/16
      encapsulation: VXLAN
      natOutgoing: Enabled
      nodeSelector: all()
EOF
```

> **설계 의도:** `encapsulation: VXLAN`을 선택한 이유는 UTM 가상 네트워크 환경에서 BGP 라우팅이 불안정하기 때문이다. VXLAN은 노드 간 Pod 통신을 L2 터널로 encapsulation해서 하이퍼바이저 네트워크 제약을 우회한다.

```bash
# Calico 정상 기동 확인 (모두 Running 확인 후 다음 단계 진행)
watch kubectl get pods -n calico-system
```

---

### 4-4. Worker 노드 조인

**k3s-w1 (앱 전용 워커)**

```bash
curl -sfL https://get.k3s.io | \
  K3S_URL=https://192.168.0.57:6443 \
  K3S_TOKEN=<node-token> \
  INSTALL_K3S_EXEC="agent --node-ip=192.168.0.157" \
  sh -
```

**k3s-ai2 (AI 전용 워커)**

AI 워크로드 전용 노드임을 명시하기 위해 `role=ai-serving` 레이블을 조인 시점에 부여한다.  
ai-serving Helm chart의 `nodeSelector`가 이 레이블을 참조한다.

```bash
curl -sfL https://get.k3s.io | \
  K3S_URL=https://192.168.0.57:6443 \
  K3S_TOKEN=<node-token> \
  INSTALL_K3S_EXEC="agent --node-name k3s-ai2 --node-label role=ai-serving" \
  sh -
```

```bash
# 조인 확인 (k3s-cp1에서)
kubectl get nodes -o wide
```

기대 결과

```
NAME      STATUS   ROLES           VERSION        INTERNAL-IP
k3s-cp1   Ready    control-plane   v1.34.5+k3s1   192.168.0.57
k3s-w1    Ready    <none>          v1.34.5+k3s1   192.168.0.157
k3s-ai2   Ready    <none>          v1.34.5+k3s1   192.168.0.240
```

---

### 4-5. CoreDNS Custom 설정

클러스터 내부에서 `gitlab.local` 도메인을 해석할 수 있도록 CoreDNS custom 플러그인을 등록한다.  
k3s는 `coredns-custom` ConfigMap을 자동으로 감지해서 CoreDNS에 반영한다.

```bash
sudo tee /var/lib/rancher/k3s/server/manifests/coredns-custom.yaml <<EOF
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
EOF
```

```bash
# 적용 확인
kubectl get configmap coredns-custom -n kube-system
kubectl exec -it -n kube-system $(kubectl get pod -n kube-system -l k8s-app=kube-dns -o jsonpath='{.items[0].metadata.name}') \
  -- nslookup gitlab.local
```

---

### 4-6. CoreDNS 고정 배치

CoreDNS가 k3s-ai2에 스케줄링될 경우 클러스터 DNS 전체가 장애를 일으킨다. (트러블슈팅 #185 참고)  
k3s-cp1에 고정한다.

```bash
kubectl patch deployment coredns -n kube-system --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/nodeSelector","value":{"kubernetes.io/hostname":"k3s-cp1"}}]'
```

</details>

---

<details>
<summary><h3>5. 최종 클러스터 상태 검증</h3></summary>

```bash
# 노드 상태
kubectl get nodes -o wide

# 시스템 Pod 상태
kubectl get pods -n kube-system
kubectl get pods -n calico-system

# DNS 동작 확인
kubectl run dns-test --image=busybox --restart=Never --rm -it -- nslookup kubernetes.default
kubectl run dns-test --image=busybox --restart=Never --rm -it -- nslookup gitlab.local

# Pod 간 통신 확인 (다른 노드 간)
kubectl run nettest --image=busybox --restart=Never --rm -it -- ping -c3 <다른 노드 Pod IP>
```

</details>

---

<details>
<summary><h3>6. 트러블슈팅</h3></summary>

### [TROUBLE #180, #182] Pod CIDR과 Node CIDR 충돌로 클러스터 전체 통신 마비

**증상**
- Pod → Node IP 통신 실패
- `dial tcp 10.43.0.1:443: i/o timeout` (API Server 접근 불가)
- ArgoCD, Calico controller 전체 장애

**원인**

초기 설계에서 Pod CIDR을 `192.168.0.0/16`으로 설정했는데, Node IP 대역도 `192.168.45.0/24`로 같은 사설 대역이었다.  
Pod 입장에서 Node IP(`192.168.45.57`)가 Pod 네트워크 내부 주소로 인식되어 VXLAN overlay로 라우팅이 시도되고, 실제 Node에 패킷이 전달되지 않았다.

```
# 잘못된 설계
Node Network : 192.168.45.0/24
Pod Network  : 192.168.0.0/16  ← 같은 192.168.x.x 대역 충돌
```

**해결**

Pod CIDR을 완전히 다른 대역으로 변경했으나 기존 규칙이 꼬여 클러스터를 전면 초기화하고 재구축했다.

```
# 올바른 설계
Node Network    : 192.168.0.x
Pod Network     : 10.42.0.0/16   ← 완전 분리
Service Network : 10.43.0.0/16
```

> **교훈:** 클러스터 초기 설계 시 Node / Pod / Service 세 대역을 반드시 서로 다른 CIDR로 분리해야 한다. 구축 이후 변경은 클러스터 전체 재구축을 수반한다.

---

### [TROUBLE #191, #190] k3s-ai2 iptables 모드 불일치로 Pod 네트워크 단절

**증상**
- ai-serving Pod CrashLoopBackOff
- `Liveness/Readiness probe failed: context deadline exceeded`
- Pod 내부 `curl localhost:8000/health`는 정상 응답
- `tcpdump`에서 cali 인터페이스로 패킷은 들어오지만 응답 패킷이 호스트로 반환 안 됨

**원인**

Calico는 모든 노드에서 동일한 iptables 모드를 사용해야 한다.  
k3s-cp1, k3s-w1은 `iptables-legacy`인데 k3s-ai2만 `iptables-nft`로 설정되어 있어  
Calico가 생성한 체인이 커널에서 정상 적용되지 않아 Pod IP 네트워크가 단절됐다.

```bash
# 노드별 iptables 모드 확인
iptables --version
# iptables v1.x.x (nf_tables)  ← 문제 상태
# iptables v1.x.x (legacy)     ← 정상 상태
```

**해결**

1차 시도: iptables 모드만 변경 → nft 잔여 규칙이 남아 복구 실패  
2차 해결: 노드를 클러스터에서 완전히 제거 후 초기화하고 재조인

```bash
# k3s-cp1에서 노드 제거
kubectl drain k3s-ai2 --ignore-daemonsets --delete-emptydir-data --force
kubectl delete node k3s-ai2
```

```bash
# k3s-ai2에서 완전 초기화
sudo /usr/local/bin/k3s-agent-uninstall.sh
sudo iptables-legacy -F && sudo iptables-legacy -X
sudo iptables-legacy -t nat -F && sudo iptables-legacy -t nat -X
sudo nft flush ruleset
sudo ip link delete vxlan.calico 2>/dev/null || true
sudo rm -rf /etc/cni/net.d/* /var/lib/cni/ /var/lib/rancher/k3s/ /run/k3s/
sudo reboot
```

```bash
# 재부팅 후 iptables-legacy 고정
sudo update-alternatives --set iptables /usr/sbin/iptables-legacy
sudo update-alternatives --set ip6tables /usr/sbin/ip6tables-legacy

# 재조인
curl -sfL https://get.k3s.io | \
  K3S_URL=https://192.168.0.57:6443 \
  K3S_TOKEN=<node-token> \
  INSTALL_K3S_EXEC="agent --node-name k3s-ai2 --node-label role=ai-serving" \
  sh -
```

> **교훈:** 새 노드 조인 전 반드시 `iptables --version`으로 기존 노드들과 모드가 일치하는지 확인해야 한다.

---

### [TROUBLE #185] CoreDNS가 k3s-ai2에 스케줄링되어 클러스터 DNS 전체 장애

**증상**
- 클러스터 내부 서비스 간 통신 전면 실패
- `nslookup kubernetes.default` → `connection timed out`

**원인**

CoreDNS Pod가 k3s-ai2 노드에 스케줄링됐다.  
k3s-ai2는 iptables 이슈로 네트워크가 불안정한 상태였고,  
CoreDNS가 API Server(`10.43.0.1`)에 접근하지 못하면서 클러스터 전체 DNS가 중단됐다.

**해결**

CoreDNS를 k3s-cp1에 고정했다. (4-6 참고)

> **교훈:** CoreDNS는 클러스터 DNS의 단일 장애점이다. 안정적인 노드에 고정 배치하지 않으면 신규 노드 조인 같은 이벤트에서 예기치 않게 이동해 전체 서비스 통신이 마비될 수 있다.

---

### [TROUBLE #177, #178, #179] 신규 노드 조인 후 ArgoCD 전체 장애

**증상**
- ArgoCD UI NodePort 접속 불가
- `dial tcp: lookup argocd-redis: i/o timeout`
- 모든 앱 ComparisonError

**원인**

AI 전용 노드 조인 직후 nodeSelector가 없는 ArgoCD 컴포넌트들이 신규 노드로 스케줄링됐다.  
신규 노드는 Calico 네트워크가 아직 안정화되지 않은 상태라 노드 간 Pod 통신이 안 됐고,  
redis DNS 조회 실패 → application-controller 장애 → 전체 앱 ComparisonError로 연쇄 장애가 발생했다.

**해결**

ArgoCD 전체 컴포넌트를 k3s-cp1에 고정했다.

```bash
for component in argocd-server argocd-repo-server argocd-applicationset-controller \
  argocd-dex-server argocd-notifications-controller argocd-redis; do
  kubectl patch deployment $component -n gitops --type=json \
    -p='[{"op":"add","path":"/spec/template/spec/nodeSelector","value":{"kubernetes.io/hostname":"k3s-cp1"}}]'
  kubectl rollout restart deployment $component -n gitops
done

kubectl patch statefulset argocd-application-controller -n gitops --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/nodeSelector","value":{"kubernetes.io/hostname":"k3s-cp1"}}]'
kubectl rollout restart statefulset argocd-application-controller -n gitops
```

> **교훈:** 인프라 컴포넌트(ArgoCD, CoreDNS 등)는 설치 직후 반드시 안정적인 노드에 고정해야 한다. 신규 노드 조인 후 CNI 안정화까지 시간이 필요하며, 이 구간에 핵심 컴포넌트가 이동하면 연쇄 장애로 이어진다.

</details>

---

<details>
<summary><h3>7. 설계 결정 근거</h3></summary>

### ① k3s를 선택한 이유

kubeadm 대신 k3s를 선택한 이유는 단일 바이너리로 설치가 단순하고, ARM64 아키텍처(M5 기반 VM)를 공식 지원하기 때문이다.  
etcd 대신 SQLite를 기본으로 사용해 Control Plane 메모리 부담도 낮다.

### ② Calico를 선택한 이유

기본 내장 Flannel은 NetworkPolicy를 지원하지 않는다.  
네임스페이스 간 접근 제어(frontend는 ingress-nginx에서만, mysql은 backend에서만 등)를 구현하려면 NetworkPolicy를 지원하는 CNI가 필요하다.  
Calico는 NetworkPolicy를 완전히 지원하면서 VXLAN 모드로 UTM 가상 네트워크 환경에서도 안정적으로 동작한다.

### ③ AI 노드를 분리한 이유

AI 추론은 CPU와 메모리를 집중적으로 사용한다.  
같은 노드에 배치하면 피크 부하 시 frontend, backend, mysql 등 다른 서비스의 리소스를 빼앗는다.  
k3s-ai2를 전용 노드로 분리하고 `nodeSelector: role=ai-serving`으로 ai-serving Pod만 스케줄링되도록 했다.

</details>



<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [설계 대비 변경 사항](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Design-Revisions-&-Updates) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [NetworkPolicy 구성](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/NetworkPolicy-configuration) |