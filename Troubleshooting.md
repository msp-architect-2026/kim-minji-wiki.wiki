
> 웨이퍼 결함 탐지 시스템 — 구축 전 과정에서 발생한 이슈와 해결 과정을 계층별로 정리한 문서다.  
> 각 이슈는 **Root Cause 중심**으로 작성했으며, 단순 증상 기록이 아닌 원인 분석과 재발 방지 관점에서 서술한다.




<details>
<summary><h3>Infra — 클러스터 / 네트워크</h3></summary>
<br>

### Issue-01: Pod CIDR ↔ Node CIDR 충돌로 클러스터 네트워크 전체 마비 `#180 #182` `P1`

#### 1️⃣ 발생 일시
- W01

#### 2️⃣ 발생 위치
- Namespace: 클러스터 전체
- 서비스 계층: Infra (CNI / Calico)

#### 3️⃣ 증상

| 항목 | 내용 |
|---|---|
| 사용자 관점 | 전체 서비스 접근 불가 |
| 에러 로그 | `dial tcp 10.43.0.1:443: i/o timeout` |
| 확인 명령 | `kubectl exec -n application deployment/echo -- ping -c3 192.168.45.57` → 0/3 received |

ArgoCD CrashLoopBackOff, Calico controller API 접근 실패, DNS 장애가 동시에 발생했다.

#### 4️⃣ 재현 방법
1. `--cluster-cidr=192.168.0.0/16` 으로 k3s 설치
2. Node IP 대역이 `192.168.45.0/24` 인 상태에서 Calico 설치
3. Pod 생성 후 Node IP로 ping 시도

#### 5️⃣ 원인 분석

```
# 잘못된 설계
Node Network : 192.168.45.0/24
Pod Network  : 192.168.0.0/16  ← 동일한 192.168.x.x 대역 → 충돌
```

Pod 입장에서 Node IP(`192.168.45.57`)가 Pod 네트워크 내부 주소로 인식된다. Calico는 해당 트래픽을 VXLAN overlay로 라우팅하려 하고 실제 Node에는 패킷이 도달하지 않는다. iptables `cali-from-wl-dispatch` 체인 맨 아래에 `DROP all -- Unknown interface` 규칙이 붙으며 신규 Pod의 veth가 felix에 등록되지 않아 패킷이 전부 DROP된다.

#### 6️⃣ 해결 방법

**근본 해결: 클러스터 전면 재구축**

잔여 iptables 규칙이 꼬인 상태라 IPPool 변경만으로는 복구 불가. 클러스터 전체를 초기화하고 아래 CIDR 구조로 재구축했다.

```bash
# k3s Control Plane 설치 시 CIDR 명시
curl -sfL https://get.k3s.io | sh -s - server \
  --node-ip=192.168.0.57 \
  --cluster-cidr=10.42.0.0/16 \
  --service-cidr=10.43.0.0/16 \
  --flannel-backend=none \
  --disable-network-policy
```

```
# 올바른 설계
Node Network    : 192.168.0.x
Pod Network     : 10.42.0.0/16  ← 완전 분리
Service Network : 10.43.0.0/16
```

#### 7️⃣ 검증 방법

```bash
# k3s-cp1에서 실행
kubectl run nettest --image=busybox --restart=Never --rm -it \
  -- ping -c3 192.168.0.157   # Node IP로 ping 성공 여부 확인
kubectl get ippool -o wide    # cidr: 10.42.0.0/16 확인
```

#### 8️⃣ 재발 방지 대책
- **클러스터 초기 설계 시 Node / Pod / Service 세 대역을 반드시 서로 다른 /8 또는 /16으로 분리**
- 구축 이후 CIDR 변경은 클러스터 전체 재구축을 수반하므로 초기에 확정
- Calico Installation CR 적용 전 `ipPools[].cidr` 과 k3s `--cluster-cidr` 값 일치 여부 교차 확인

---

### Issue-02: k3s-ai2 iptables 모드 불일치로 Pod 네트워크 단절 `#190 #191` `P1`

#### 1️⃣ 발생 일시
- W01

#### 2️⃣ 발생 위치
- Node: k3s-ai2
- Namespace: ai-serving
- 서비스 계층: Infra (CNI / Calico)

#### 3️⃣ 증상

| 항목 | 내용 |
|---|---|
| Pod 상태 | `ai-serving-xxxxx CrashLoopBackOff` |
| Probe 에러 | `Liveness/Readiness probe failed: context deadline exceeded` |
| 내부 확인 | Pod 내부에서 `curl localhost:8000/health` 는 정상 |
| tcpdump | cali 인터페이스로 패킷은 인입되지만 응답 패킷이 호스트로 반환 안 됨 |

#### 4️⃣ 재현 방법
1. k3s-cp1, k3s-w1은 `iptables-legacy` 인 상태
2. k3s-ai2를 `iptables-nft` 기본값 그대로 클러스터 조인
3. ai-serving Deployment 배포 후 probe 확인

#### 5️⃣ 원인 분석

Calico CNI는 모든 노드에서 동일한 iptables 모드를 전제로 규칙을 생성한다. k3s-ai2만 `iptables-nft` 모드여서 Calico가 만든 `iptables-legacy` 체인이 커널에서 적용되지 않아 Pod IP 네트워크가 단절됐다.

```bash
# 노드별 iptables 모드 확인 (각 노드에서 실행)
iptables --version
# k3s-cp1, k3s-w1: iptables v1.x.x (legacy)  ← 정상
# k3s-ai2:         iptables v1.x.x (nf_tables) ← 문제
```

1차 시도 — k3s-ai2에서 iptables 모드만 legacy로 변경했으나 기존 nft 잔여 규칙이 남아 복구 실패.

#### 6️⃣ 해결 방법

**노드 완전 제거 후 초기화 재조인 (k3s-cp1에서 실행)**

```bash
kubectl drain k3s-ai2 --ignore-daemonsets --delete-emptydir-data --force
kubectl delete node k3s-ai2
```

**k3s-ai2에서 완전 초기화**

```bash
sudo /usr/local/bin/k3s-agent-uninstall.sh
sudo iptables-legacy -F && sudo iptables-legacy -X
sudo iptables-legacy -t nat -F && sudo iptables-legacy -t nat -X
sudo nft flush ruleset
sudo ip link delete vxlan.calico 2>/dev/null || true
sudo rm -rf /etc/cni/net.d/* /var/lib/cni/ /var/lib/rancher/k3s/ /run/k3s/
sudo reboot
```

**재부팅 후 iptables-legacy 고정 후 재조인 (k3s-ai2에서 실행)**

```bash
sudo update-alternatives --set iptables /usr/sbin/iptables-legacy
sudo update-alternatives --set ip6tables /usr/sbin/ip6tables-legacy

curl -sfL https://get.k3s.io | \
  K3S_URL=https://192.168.0.57:6443 \
  K3S_TOKEN=<node-token> \
  INSTALL_K3S_EXEC="agent --node-name k3s-ai2 --node-label role=ai-serving" \
  sh -
```

#### 7️⃣ 검증 방법

```bash
# k3s-ai2에서 실행
iptables --version   # v1.x.x (legacy) 확인

# k3s-cp1에서 실행
kubectl get pods -n ai-serving   # 1/1 Running 확인
kubectl describe pod <ai-serving-pod> -n ai-serving  # probe 정상 통과 확인
```

#### 8️⃣ 재발 방지 대책
- **새 노드 조인 전 반드시 `iptables --version` 으로 기존 노드와 모드 일치 여부 확인**
- 노드 초기화 시 nft 잔여 규칙 (`sudo nft flush ruleset`) 제거 필수
- 클러스터 구성 문서에 "iptables-legacy 고정" 절차 명시

---

### Issue-03: 학원 ↔ 집 네트워크 전환 후 Calico BGP 피어링 실패로 통신 마비 `#174` `P1`

#### 1️⃣ 발생 일시
- W01 (네트워크 전환 시점)

#### 2️⃣ 발생 위치
- Node: k3s-cp1 calico-node
- 서비스 계층: Infra (CNI / 네트워크)

#### 3️⃣ 증상

- 브라우저에서 `gitlab.local` 접속 시 504 Gateway Timeout
- k3s-cp1의 `calico-node` Pod가 0/1 상태
- Calico가 `192.168.45.157`, `192.168.45.240` (집 대역)으로 BGP 피어링 시도 후 실패

#### 4️⃣ 원인 분석

k3s-cp1의 `/etc/hosts` 에 `gitlab.local → 192.168.45.157` (집 네트워크 대역)이 남아 있었다. 학원 네트워크로 이동해도 Calico가 해당 IP로 BGP 피어링을 시도했고, 실패한 결과 노드 간 Pod 통신이 전체 마비됐다.

#### 5️⃣ 해결 방법

```bash
# k3s-cp1에서 실행
sudo sed -i 's/192.168.45.157 gitlab.local/192.168.0.157 gitlab.local/' /etc/hosts

# Ingress ExternalIP 변경
kubectl patch svc ingress-nginx-controller -n ingress-nginx \
  -p '{"spec":{"externalIPs":["192.168.0.57"]}}'

# k3s 및 Calico 재시작
sudo systemctl restart k3s
sleep 30
kubectl rollout restart daemonset calico-node -n calico-system
```

#### 6️⃣ 재발 방지 대책
- 네트워크 환경 변경 시 **모든 노드의 `/etc/hosts` 와 Ingress ExternalIP 설정 일괄 점검**
- Calico는 노드 IP 기반으로 BGP 피어링하므로 잘못된 IP가 하나라도 남으면 전체 통신이 영향받음
- 환경 전환용 netplan 설정을 `.off` 확장자로 껐다 켜는 방식은 이런 부작용을 유발하므로 학원 고정 운영 결정

---

### Issue-04: CoreDNS가 k3s-ai2에 스케줄링되어 클러스터 DNS 전체 장애 `#185` `P1`

#### 1️⃣ 발생 일시
- W01

#### 2️⃣ 발생 위치
- Namespace: kube-system (CoreDNS)
- 서비스 계층: Infra (DNS)

#### 3️⃣ 증상

- 클러스터 내부 서비스 간 통신 전면 실패
- `kubectl exec -it <pod> -- nslookup kubernetes.default` → `connection timed out`
- CoreDNS Pod 위치 확인 결과 k3s-ai2에 스케줄링되어 있었음

#### 4️⃣ 원인 분석

CoreDNS는 Service Endpoint를 조회하기 위해 `10.43.0.1 (API Server ClusterIP)` 에 접근해야 한다. k3s-ai2(Worker 노드)에서 API Server와의 네트워크 접근이 불안정해 DNS 레코드 생성 자체가 안 됐다.

#### 5️⃣ 해결 방법

```bash
# k3s-cp1에서 실행 — CoreDNS를 cp1에 고정
kubectl patch deployment coredns -n kube-system --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/nodeSelector",
        "value":{"kubernetes.io/hostname":"k3s-cp1"}}]'
```

#### 6️⃣ 재발 방지 대책
- **CoreDNS, Ingress Controller, ArgoCD 등 클러스터 핵심 인프라는 반드시 cp1에 nodeSelector 고정**
- AI 전용 노드(k3s-ai2)에 인프라 워크로드가 스케줄링되지 않도록 Taint 검토

---

### Issue-05: ArgoCD 컴포넌트가 AI 노드에 스케줄링되어 전체 GitOps 장애 `#177 #178 #179` `P1`

#### 1️⃣ 발생 일시
- W01 (k3s-ai2 최초 조인 직후)

#### 2️⃣ 발생 위치
- Namespace: gitops (ArgoCD)
- 서비스 계층: Infra / GitOps

#### 3️⃣ 증상

- ArgoCD UI(NodePort 32285) 외부 접속 불가
- `argocd-application-controller`, `argocd-server`, `argocd-repo-server` → CrashLoopBackOff / ComparisonError
- 로그: `dial tcp: lookup argocd-redis: i/o timeout` 반복

#### 4️⃣ 원인 분석

k3s-ai2 노드 조인 직후 nodeSelector가 없는 ArgoCD 컴포넌트들이 k3s-ai2에 스케줄링됐다. k3s-ai2는 AI 전용 노드 + Calico 네트워크 안정화 전 상태라서 노드 간 Pod 통신이 정상 동작하지 않았고, redis DNS 조회 실패 → 전체 ArgoCD 기능 마비로 이어졌다.

#### 5️⃣ 해결 방법

**k3s-cp1에서 실행 — ArgoCD 모든 컴포넌트 cp1에 고정**

```bash
for resource in \
  "statefulset/argocd-application-controller" \
  "deployment/argocd-server" \
  "deployment/argocd-repo-server" \
  "deployment/argocd-applicationset-controller" \
  "deployment/argocd-dex-server" \
  "deployment/argocd-notifications-controller" \
  "deployment/argocd-redis"; do
  kubectl patch $resource -n gitops --type=json \
    -p='[{"op":"add","path":"/spec/template/spec/nodeSelector",
          "value":{"kubernetes.io/hostname":"k3s-cp1"}}]'
done

kubectl rollout restart statefulset argocd-application-controller -n gitops
kubectl rollout restart deployment -n gitops
```

#### 6️⃣ 재발 방지 대책
- **새 노드 조인 시 핵심 인프라 컴포넌트에 nodeSelector가 설정되어 있는지 반드시 확인**
- 신규 노드 조인 후 `calico-node` DaemonSet이 완전히 Ready 상태가 된 후에 워크로드 배포
- Ingress Controller, CoreDNS, ArgoCD는 nodeSelector를 Helm values에 명시하여 Git으로 관리

---

### Issue-06: NetworkPolicy Egress 누락으로 Backend → AI 서버 통신 실패 `#181` `P2`

#### 1️⃣ 발생 일시
- W01

#### 2️⃣ 발생 위치
- Namespace: application (Backend)
- 서비스 계층: Infra (NetworkPolicy)

#### 3️⃣ 증상

- Backend 로그: `Read timed out`
- NetworkPolicy 확인 결과 `default-deny-egress` 존재, AI 서버 Egress 허용 정책 없음

#### 4️⃣ 원인 분석

`application` 네임스페이스에 `default-deny-egress` NetworkPolicy가 적용되어 모든 Egress가 기본 차단됐다. MySQL / MinIO Egress 허용은 있었지만 `ai-serving` 네임스페이스로 나가는 Egress 정책이 누락됐다.

#### 5️⃣ 해결 방법

**kim-minji-infra/network-policy/application/netpol.yaml 추가 후 Git push → ArgoCD Sync**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-egress-to-ai
  namespace: application
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: backend
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ai-serving
      ports:
        - protocol: TCP
          port: 8000
  policyTypes:
    - Egress
```

#### 6️⃣ 재발 방지 대책
- **`default-deny` 정책 도입 시 모든 서비스 간 통신 경로를 초기 설계 단계에서 NetworkPolicy로 명시**
- 새 서비스 추가 시 Egress/Ingress 정책 체크리스트 포함

</details>



<details>
<summary><h3>Infra — ArgoCD / GitOps</h3></summary>
<br>

### Issue-07: ArgoCD repo-server DNS 해석 불가로 GitLab 연결 실패 `#171 #175` `P2`

#### 1️⃣ 발생 일시
- W01

#### 2️⃣ 발생 위치
- Namespace: gitops
- Pod: argocd-repo-server
- 서비스 계층: Infra / GitOps

#### 3️⃣ 증상

- ArgoCD Settings → Repositories 상태 `Failed`
- `repo-server` 로그: `git fetch origin ... fatal: timeout after 1m40s`

#### 4️⃣ 원인 분석

두 가지 문제가 복합 발생했다.

**1. DNS ndots 문제**  
`argocd-repo-server` Pod의 `/etc/resolv.conf` 에 `ndots:5` 설정 존재. `gitlab.local` 조회 시 k8s search domain이 순차적으로 붙으면서 (`gitlab.local.svc.cluster.local` 등) DNS 조회 지연 및 타임아웃 발생.

**2. Hairpin NAT 문제**  
Pod → `192.168.0.57(cp1 ExternalIP)` → Ingress → `k3s-w1:8929` 경로에서 cp1 내부 Pod가 cp1 외부 IP로 나갔다가 다시 cp1으로 돌아오는 구조라 hairpin NAT 문제 발생.

#### 5️⃣ 해결 방법

`hostAliases` 로 GitLab ClusterIP를 직접 매핑 — DNS와 hairpin NAT 문제 동시 해결

```bash
# k3s-cp1에서 실행
# GitLab external Service ClusterIP 확인
kubectl get svc -n gitops | grep gitlab   # 예: 10.43.35.49

kubectl patch deployment argocd-repo-server -n gitops --type='json' \
  -p='[{"op":"add","path":"/spec/template/spec/hostAliases",
        "value":[{"ip":"10.43.35.49","hostnames":["gitlab.local"]}]}]'
kubectl patch deployment argocd-server -n gitops --type='json' \
  -p='[{"op":"add","path":"/spec/template/spec/hostAliases",
        "value":[{"ip":"10.43.35.49","hostnames":["gitlab.local"]}]}]'
```

ClusterIP는 노드 네트워크 변경과 무관하게 유지되므로 한 번만 설정하면 된다.

#### 6️⃣ 재발 방지 대책
- Pod 내부에서는 로컬 `/etc/hosts` 설정이 공유되지 않음 → 클러스터 내부 접근 도메인은 CoreDNS 또는 `hostAliases` 로 명시
- `ExternalIP` 기반 접근은 hairpin NAT 문제를 유발 → 내부 서비스는 `ClusterIP` 또는 `Service DNS` 사용

---

### Issue-08: ArgoCD GitLab Repository Secret 설정 오류 `#186` `P2`

#### 1️⃣ 발생 일시
- W01

#### 2️⃣ 발생 위치
- Namespace: gitops
- 서비스 계층: Infra / GitOps

#### 3️⃣ 증상

- ArgoCD Repository Status → `Connection failed`
- 기존 잘못된 Secret `repo-3185760633` 이 남아 충돌 발생

#### 4️⃣ 원인 분석

Repository URL이 잘못된 내부 DNS (`gitlab.gitops.svc.cluster.local`) 로 등록됐고, HTTP 서버에 `insecure: "true"` 설정이 누락됐으며, 기존 Secret과 충돌.

#### 5️⃣ 해결 방법

```bash
# k3s-cp1에서 실행
kubectl delete secret repo-3185760633 -n gitops

kubectl apply -f - <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: gitlab-helm-repo
  namespace: gitops
  labels:
    argocd.argoproj.io/secret-type: repository
stringData:
  type: git
  url: http://gitlab.local:8929/root/kim-minji-helm.git
  username: root
  password: <gitlab-access-token>
  insecure: "true"
EOF
```

#### 6️⃣ 재발 방지 대책
- HTTP Git 서버 사용 시 `insecure: "true"` 필수
- 불필요한 Repository Secret은 즉시 정리 — 충돌 원인이 됨

---

### Issue-09: ApplicationSet CRD 누락으로 applicationset-controller CrashLoopBackOff `#172` `P2`

#### 1️⃣ 발생 일시
- W01

#### 2️⃣ 발생 위치
- Namespace: gitops
- Pod: argocd-applicationset-controller
- 서비스 계층: Infra / GitOps

#### 3️⃣ 증상

- `argocd-applicationset-controller` CrashLoopBackOff
- 로그: `applicationsets.argoproj.io` 리소스를 찾지 못함

#### 4️⃣ 원인 분석

ArgoCD ApplicationSet 기능에 필요한 CRD가 클러스터에 없었다. controller가 해당 CRD를 기반으로 동작하므로 CrashLoop 반복.

#### 5️⃣ 해결 방법

```bash
# k3s-cp1에서 실행
# 일반 kubectl apply는 annotation 262144 bytes 초과 에러 발생 → --server-side 필수
curl -s https://raw.githubusercontent.com/argoproj/argo-cd/v3.3.2/manifests/crds/applicationset-crd.yaml \
  | kubectl apply --server-side -f -

kubectl rollout restart deployment argocd-applicationset-controller -n gitops
```

#### 6️⃣ 재발 방지 대책
- 대용량 CRD 매니페스트는 `kubectl apply --server-side` 사용
- ArgoCD 설치 후 전체 컴포넌트 Running 상태 확인 체크리스트 포함

---

### Issue-10: ArgoCD repo-server CrashLoopBackOff (livenessProbe timeout 너무 짧음) `#183` `P2`

#### 1️⃣ 발생 일시
- W01

#### 2️⃣ 발생 위치
- Namespace: gitops
- Pod: argocd-repo-server

#### 3️⃣ 증상

- `argocd-repo-server` CrashLoopBackOff
- Git Repository 연동 실패, Application Sync 실패

#### 4️⃣ 원인 분석

기본 `livenessProbe.timeoutSeconds: 1` 설정. repo-server 초기화 중 Git clone 작업으로 1초 안에 응답 못하면 kubelet이 실패로 판단 → 재시작 반복.

#### 5️⃣ 해결 방법

```bash
# k3s-cp1에서 실행
kubectl patch deployment argocd-repo-server -n gitops --type=json -p='[
  {"op":"replace","path":"/spec/template/spec/containers/0/livenessProbe/timeoutSeconds","value":10},
  {"op":"replace","path":"/spec/template/spec/containers/0/livenessProbe/failureThreshold","value":10},
  {"op":"replace","path":"/spec/template/spec/containers/0/livenessProbe/periodSeconds","value":30}
]'
```

#### 6️⃣ 재발 방지 대책
- 초기화 시간이 긴 서비스는 Probe `timeoutSeconds`와 `failureThreshold` 를 충분히 확보
- repo-server처럼 Git clone이 포함된 컴포넌트는 기본값이 너무 짧을 수 있음

---

### Issue-11: ArgoCD Replace=false 옵션으로 Secret 미갱신 → Backend CrashLoopBackOff `#173` `P2`

#### 1️⃣ 발생 일시
- W01

#### 2️⃣ 발생 위치
- Namespace: application
- Pod: backend
- 서비스 계층: Application / GitOps

#### 3️⃣ 증상

- `kim-minji-backend` CrashLoopBackOff
- 로그: `Driver com.mysql.cj.jdbc.Driver claims to not accept jdbcUrl, CHANGE_ME`
- ArgoCD Sync OK지만 Health = Progressing

#### 4️⃣ 원인 분석

`backend/templates/secret.yaml` 에 `argocd.argoproj.io/sync-options: Replace=false` annotation이 존재했다. 이 옵션 때문에 ArgoCD가 이미 존재하는 Secret을 업데이트하지 않아 `CHANGE_ME` placeholder 상태 그대로 유지됐다.

#### 5️⃣ 해결 방법

**근본 해결: annotation 제거 후 Git 반영**

```bash
# kim-minji-helm/backend/templates/secret.yaml에서 아래 annotation 제거
# argocd.argoproj.io/sync-options: Replace=false
git commit -m "fix: remove Replace=false sync option from backend secret"
git push origin develop
```

**즉시 조치: Secret 강제 갱신 (k3s-cp1에서 실행)**

```bash
kubectl create secret generic backend-secret -n application \
  --from-literal=SPRING_DATASOURCE_URL="jdbc:mysql://mysql-mysql.storage.svc.cluster.local:3306/waferdb?..." \
  --from-literal=SPRING_DATASOURCE_USERNAME="<user>" \
  --from-literal=SPRING_DATASOURCE_PASSWORD="<pass>" \
  --dry-run=client -o yaml | kubectl apply -f -

kubectl rollout restart deployment kim-minji-backend-backend -n application
```

#### 6️⃣ 재발 방지 대책
- GitOps 환경에서 Secret 업데이트 정책(`sync-options`)은 반드시 확인
- `CHANGE_ME` 같은 placeholder + `Replace=false` 조합은 치명적 — 이 패턴 금지
- SealedSecret 도입으로 이 문제 구조적 해결 완료

</details>



<details>
<summary><h3>Infra — GitLab / CI-CD</h3></summary>
<br>

### Issue-12: GitLab 504 Gateway Timeout (k3s svclb 포트 충돌) `#W01` `P2`

#### 1️⃣ 발생 위치
- Node: k3s-w1 (Docker GitLab)
- 서비스 계층: Infra / GitLab

#### 2️⃣ 증상

- `gitlab.local` 접속 시 504 Gateway Timeout
- Ingress는 정상인데 GitLab으로 요청이 전달되지 않음

#### 3️⃣ 원인 분석

1. k3s의 svclb(ServiceLB)가 Node의 **80 포트를 ingress-nginx로 자동 선점**
2. GitLab도 80 포트를 사용하려다 충돌
3. GitLab Omnibus 내부 Puma 웹서버도 8080 포트를 기본 사용 → 8080도 사용 불가

#### 4️⃣ 해결 방법

```bash
# k3s-w1에서 실행 — GitLab 포트를 8929로 변경
# /home/w1/gitlab/docker-compose.yml 수정
# external_url 'http://gitlab.local:8929'
# ports: - "8929:8929"

docker stop gitlab && docker rm gitlab
docker compose up -d
```

```bash
# k3s-cp1에서 실행 — Service, Endpoint, Ingress 포트 수정
kubectl edit svc gitlab-external   # port: 8929
```

#### 5️⃣ 재발 방지 대책
- k3s svclb는 Node의 80/443 포트를 자동 선점 → GitLab 포트는 반드시 충돌 없는 포트(8929) 사용
- GitLab Omnibus 내부 기본 서비스 포트(8080 등) 확인 후 포트 선정

---

### Issue-13: GitLab Registry ARM64 환경에서 Runner helper 이미지 플랫폼 불일치 `#196` `P2`

#### 1️⃣ 발생 위치
- 서비스 계층: CI/CD / GitLab Runner

#### 2️⃣ 증상

```
Failed to pull image "gitlab-runner-helper:x86_64-v18.9.0":
no match for platform in manifest: not found
```

CI Job 실행 불가.

#### 3️⃣ 원인 분석

Helm으로 GitLab Runner 설치 시 `helper_image` 미지정 → 기본값 `x86_64` 이미지 사용. 클러스터 전체가 ARM64(MacBook M5 기반) 이므로 플랫폼 불일치.

#### 4️⃣ 해결 방법

```yaml
# /tmp/runner-values.yaml
runners:
  config: |
    [[runners]]
      [runners.kubernetes]
        helper_image = "registry.gitlab.com/gitlab-org/gitlab-runner/gitlab-runner-helper:arm64-v18.9.0"
```

```bash
# k3s-cp1에서 실행
sudo KUBECONFIG=/etc/rancher/k3s/k3s.yaml helm upgrade gitlab-runner gitlab/gitlab-runner \
  --namespace gitlab-runner \
  -f /tmp/runner-values.yaml
```

#### 5️⃣ 재발 방지 대책
- ARM64 환경에서는 모든 CI/CD 도구의 helper 이미지 아키텍처 사전 확인

---

### Issue-14: Docker Registry HTTPS 오류 → Kaniko 빌드 방식으로 전환 `#197` `P2`

#### 1️⃣ 발생 위치
- 서비스 계층: CI/CD

#### 2️⃣ 증상

```
Get "https://gitlab.local:5050/v2/":
http: server gave HTTP response to HTTPS client
```

Docker login 단계 실패, CI 파이프라인 중단.

#### 3️⃣ 원인 분석

GitLab Runner가 Kubernetes executor로 동작 → CI Pod 내부에 Docker daemon 없음. `/etc/docker/daemon.json` 수정 및 daemon 재시작 불가 → insecure-registry 설정 적용 방법 없음.

#### 4️⃣ 해결 방법

**Docker daemon 없이 이미지 빌드 가능한 Kaniko로 전환**

```yaml
# .gitlab-ci.yml
build_and_push:
  image:
    name: gcr.io/kaniko-project/executor:v1.23.2-debug
    entrypoint: [""]
  script:
    - mkdir -p /kaniko/.docker
    - echo "{\"auths\":{\"gitlab.local:5050\":{\"username\":\"$CI_REGISTRY_USER\",\"password\":\"$CI_REGISTRY_PASSWORD\"}}}" > /kaniko/.docker/config.json
    - /kaniko/executor
        --context $CI_PROJECT_DIR
        --dockerfile $CI_PROJECT_DIR/Dockerfile
        --destination $IMAGE_NAME:$IMAGE_TAG
        --destination $IMAGE_NAME:latest
        --insecure
        --skip-tls-verify
```

#### 5️⃣ 재발 방지 대책
- Kubernetes executor 환경에서는 Docker-in-Docker 대신 Kaniko 사용 — DinD는 권한 문제와 구조적 한계 있음

---

### Issue-15: latest 태그 고정으로 ArgoCD 자동 배포 미동작 `#202` `P3`

#### 1️⃣ 발생 위치
- 서비스 계층: CI/CD / GitOps

#### 2️⃣ 증상

- 코드 변경 후 이미지 빌드 완료, Registry push 완료
- ArgoCD가 배포 변경을 감지하지 않아 Pod 자동 업데이트 없음

#### 3️⃣ 원인 분석

`values.yaml` 에 `tag: "latest"` 고정 → 코드 변경 후 이미지를 push해도 Git 상태 변경 없음 → ArgoCD 입장에서 배포 변경 없음으로 판단.

#### 4️⃣ 해결 방법

**CI에서 commit SHA 기반 태그 자동 업데이트 파이프라인 구성**

```bash
# update-helm.sh
sed -i "s/tag:.*/tag: \"${CI_COMMIT_SHORT_SHA}\"/" backend/values.yaml
git commit -m "ci: update backend tag ${CI_COMMIT_SHORT_SHA}"
git push http://root:${HELM_REPO_TOKEN}@gitlab.local:8929/root/kim-minji-helm.git main
```

```
# 완성된 GitOps 흐름
code push
 → kaniko 이미지 빌드 (SHA 태그)
 → update-helm.sh 실행
 → kim-minji-helm values.yaml 태그 업데이트
 → ArgoCD 변경 감지 (3분 내)
 → 자동 롤링 배포
```

각 레포 CI/CD Variables에 `HELM_REPO_TOKEN` 등록하여 타 레포 push 권한 부여.

#### 5️⃣ 재발 방지 대책
- GitOps 환경에서 `latest` 태그 사용 금지 — commit SHA 기반 태그 사용
- `CI_JOB_TOKEN` 으로는 타 레포 push 권한 없음 → `HELM_REPO_TOKEN` (GitLab Access Token) 별도 등록 필요

---

### Issue-16: CI Pod에서 Docker 내부 IP(172.18.x.x)로 GitLab 접근 불가 `#204` `P2`

#### 1️⃣ 발생 위치
- 서비스 계층: CI/CD

#### 2️⃣ 증상

```
fatal: unable to access 'http://172.18.0.2:8929/root/kim-minji-helm.git/':
Failed to connect to 172.18.0.2 port 8929 after 130692 ms
```

#### 3️⃣ 원인 분석

`172.18.0.2` 는 k3s-w1 Docker bridge 네트워크 내부 GitLab 컨테이너 IP. Kubernetes Pod 환경에서는 Docker bridge 네트워크에 라우팅이 없어 접근 불가.

#### 4️⃣ 해결 방법

```bash
# update-helm.sh 수정
# 수정 전
git clone http://root:${HELM_REPO_TOKEN}@172.18.0.2:8929/root/kim-minji-helm.git
# 수정 후
git clone http://root:${HELM_REPO_TOKEN}@gitlab.local:8929/root/kim-minji-helm.git
```

CoreDNS custom ConfigMap으로 `gitlab.local → 192.168.0.157` DNS 해석이 이미 설정되어 있어 추가 작업 없이 동작.

#### 5️⃣ 재발 방지 대책
- Docker 내부 IP는 컨테이너 외부에서 절대 사용 금지 → DNS 기반 접근 필수
- CI 스크립트에 Docker 내부 IP 하드코딩 금지

---

### Issue-17: docker-compose 네트워크 라벨 충돌로 compose down 실패 `#169` `P3`

#### 1️⃣ 발생 위치
- Node: k3s-w1 (Docker)
- 서비스 계층: Infra / GitLab

#### 2️⃣ 증상

`docker compose down` 실행 시 네트워크 정리 실패

#### 3️⃣ 원인 분석

수동으로 생성한 `gitlab_default` Docker 네트워크의 라벨이 docker-compose가 기대하는 라벨과 달라 compose가 해당 네트워크를 관리 대상으로 인식하지 못함.

#### 4️⃣ 해결 방법

```bash
# k3s-w1에서 실행
sudo docker stop gitlab && sudo docker rm gitlab
sudo docker network rm gitlab_default
sudo docker network create gitlab_default
```

```yaml
# docker-compose.yml
networks:
  gitlab_default:
    external: true
```

#### 5️⃣ 재발 방지 대책
- 기존 네트워크 재사용 시 `external: true` 로 명시적 선언 필수

</details>



<details>
<summary><h3>Infra — Ingress / DNS</h3></summary>
<br>

### Issue-18: Ingress-Nginx Controller CrashLoopBackOff (cloud 매니페스트 사용) `#184` `P1`

#### 1️⃣ 발생 위치
- Namespace: ingress-nginx
- 서비스 계층: Infra / Ingress

#### 2️⃣ 증상

- `ingress-nginx-controller` CrashLoopBackOff
- 외부 → 클러스터 서비스 트래픽 전달 불가

#### 3️⃣ 원인 분석

cloud provider용 매니페스트로 설치 → `Service Type: LoadBalancer` 전제. 온프레미스에 External LoadBalancer 없으므로 Controller 정상 기동 불가.

#### 4️⃣ 해결 방법

```bash
# k3s-cp1에서 실행 — baremetal 매니페스트로 재설치
kubectl delete -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.10.1/deploy/static/provider/cloud/deploy.yaml

kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.10.1/deploy/static/provider/baremetal/deploy.yaml

# cp1에 고정
kubectl patch deployment ingress-nginx-controller -n ingress-nginx --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/nodeSelector",
        "value":{"kubernetes.io/hostname":"k3s-cp1"}}]'
```

#### 5️⃣ 재발 방지 대책
- 온프레미스 환경에서는 반드시 **baremetal 매니페스트** 사용 — cloud 매니페스트 혼동 주의

---

### Issue-19: Ingress-Nginx Admission Webhook TLS 실패로 ArgoCD Sync 실패 `#194` `P2`

#### 1️⃣ 발생 위치
- Namespace: ingress-nginx
- 서비스 계층: Infra / Ingress

#### 2️⃣ 증상

- ArgoCD Sync 시 Ingress 리소스 생성 실패
- `validatingwebhookconfiguration` TLS 검증 오류

#### 3️⃣ 원인 분석

Ingress Nginx 설치 시 자동 생성되는 Admission Webhook의 self-signed TLS 인증서가 로컬 환경에서 검증 실패.

#### 4️⃣ 해결 방법

```bash
# k3s-cp1에서 실행 — 로컬 환경에서는 불필요한 Webhook 제거
kubectl delete validatingwebhookconfiguration ingress-nginx-admission

kubectl patch application ingress -n gitops --type merge -p '{"operation":{"sync":{}}}'
```

#### 5️⃣ 재발 방지 대책
- 온프레미스 로컬 환경에서는 `ValidatingWebhookConfiguration` 제거로 운영 단순화 적용
- Helm chart로 Ingress Controller 설치 시 `admissionWebhooks.enabled: false` 옵션 명시

---

### Issue-20: kubelet gitlab.local hosts 오설정으로 ImagePullBackOff `#176` `P2`

#### 1️⃣ 발생 위치
- Node: k3s-cp1 (kubelet)
- 서비스 계층: Infra / Image Pull

#### 2️⃣ 증상

```
Back-off pulling image "gitlab.local:5050/root/kim-minji-backend:latest"
```

#### 3️⃣ 원인 분석

1. **kubelet은 Pod가 아닌 노드에서 실행** → Pod의 `hostAliases` 는 이미지 pull에 적용 안 됨
2. k3s-cp1 `/etc/hosts` 에 `gitlab.local → 192.168.0.57` (자기 자신) 설정 → hairpin NAT 문제로 Registry(5050) 접근 실패

#### 4️⃣ 해결 방법

```bash
# k3s-cp1에서 실행
sudo sed -i 's/192.168.0.57 gitlab.local/192.168.0.157 gitlab.local/' /etc/hosts
```

#### 5️⃣ 재발 방지 대책
- 이미지 pull은 kubelet(노드)이 수행 → **노드의 `/etc/hosts`** 설정이 기준
- Pod `hostAliases` 는 이미지 pull에 영향 없음 — 혼동 주의

</details>



<details>
<summary><h3>Application — Backend / AI-Serving</h3></summary>
<br>

### Issue-21: AI-Serving ImagePullBackOff (GitLab Registry 인증 + containerd HTTP Registry 미설정) `#192` `P2`

#### 1️⃣ 발생 위치
- Namespace: ai-serving
- Node: k3s-ai2 (노드 재조인 후)
- 서비스 계층: Application / AI

#### 2️⃣ 증상

```
Failed to pull image "gitlab.local:5050/root/kim-minji-ai:latest"
```

#### 3️⃣ 원인 분석

두 가지 문제 동시 발생.

1. `ai-serving` 네임스페이스에 `gitlab-registry-secret` 없음 → Private Registry 인증 실패
2. k3s-ai2 노드 재조인으로 `registries.yaml` 초기화됨 → containerd가 HTTP Registry를 HTTPS로 시도 → TLS 오류

#### 4️⃣ 해결 방법

```bash
# k3s-cp1에서 실행 — imagePullSecret 생성
kubectl create secret docker-registry gitlab-registry-secret \
  --docker-server=gitlab.local:5050 \
  --docker-username=root \
  --docker-password=<password> \
  -n ai-serving
```

```bash
# k3s-ai2에서 실행 — containerd insecure registry 설정
sudo tee /etc/rancher/k3s/registries.yaml <<'EOF'
mirrors:
  "gitlab.local:5050":
    endpoint:
      - "http://gitlab.local:5050"
EOF
sudo systemctl restart k3s-agent
```

```yaml
# kim-minji-helm/ai-serving/values.yaml
imagePullSecrets:
  - name: gitlab-registry-secret
```

#### 5️⃣ 재발 방지 대책
- 노드 재조인 시 `registries.yaml` 재설정 필수 — 초기화됨
- 새 네임스페이스에 워크로드 배포 시 `imagePullSecret` 존재 여부 사전 확인

---

### Issue-22: Helm Chart deployment.yaml env 블록 누락으로 환경변수 미주입 `#193` `P3`

#### 1️⃣ 발생 위치
- Namespace: ai-serving
- 서비스 계층: Application / AI

#### 2️⃣ 증상

- Pod 내부 `kubectl exec ... -- env` 확인 시 `MINIO_ENDPOINT` 없음
- 로그: `EndpointConnectionError` — 기본값(`minio.storage.svc.cluster.local`)으로 접근 시도

#### 3️⃣ 원인 분석

`kim-minji-helm/ai-serving/templates/deployment.yaml` 의 `containers` 섹션에 env 렌더링 코드 자체가 없었다. values.yaml에 아무리 설정해도 template에서 렌더링 연결이 없으면 Pod spec에 반영 안 됨.

#### 4️⃣ 해결 방법

```yaml
# deployment.yaml containers 섹션에 추가
{{- if .Values.env }}
env:
  {{- range $key, $value := .Values.env }}
  - name: {{ $key }}
    value: {{ $value | quote }}
  {{- end }}
{{- end }}
```

#### 5️⃣ 재발 방지 대책
- values.yaml에 설정 추가 전 **template에 해당 값을 렌더링하는 코드가 있는지 먼저 확인**
- `helm template . -f values.yaml` 으로 실제 렌더링 결과 검증

---

### Issue-23: AI-Serving TensorFlow 모델 로드 중 OOM (메모리 limit 부족) `#195` `P2`

#### 1️⃣ 발생 위치
- Namespace: ai-serving
- 서비스 계층: Application / AI

#### 2️⃣ 증상

- Pod `Exit Code: 137` (OOMKill)
- 로그: `Allocation of 177209344 exceeds 10% of free system memory`

#### 3️⃣ 원인 분석

모델 파일 크기 533MB이지만 TensorFlow 모델 로드 시 실제 메모리 사용량은 모델 파일보다 훨씬 크게 증가한다 (가중치 로드 + 그래프 초기화 + 중간 버퍼). 기존 `memory limit: 1Gi` 로는 부족.

#### 4️⃣ 해결 방법

```yaml
# kim-minji-helm/ai-serving/values.yaml
resources:
  requests:
    cpu: 500m
    memory: 1Gi
  limits:
    cpu: 1500m
    memory: 3Gi   # 1Gi → 3Gi
```

#### 5️⃣ 재발 방지 대책
- AI/ML 워크로드는 **모델 파일 크기의 3~5배 메모리를 limits으로 확보**
- TensorFlow 모델 서빙 시 모델 크기를 기준으로 메모리 설계

---

### Issue-24: AI-Serving 모델 입력 shape 불일치 (Grayscale 28×28 vs RGB 26×26) `#198` `P2`

#### 1️⃣ 발생 위치
- Namespace: ai-serving
- 서비스 계층: Application / AI

#### 2️⃣ 증상

```
ValueError: Input 0 ... expected shape=(None, 26, 26, 3), found shape=(1, 28, 28)
```

#### 3️⃣ 원인 분석

모델은 `(26, 26, 3)` RGB 입력을 기대하지만 `predict.py` 의 `preprocess_image` 함수가 Grayscale(L) 변환 + 28×28 resize로 구현되어 있었다. 모델 학습 방식이 변경됐지만 inference 전처리 코드가 미업데이트 상태.

#### 4️⃣ 해결 방법

```python
# predict.py 수정
def preprocess_image(image_bytes: bytes):
    img = Image.open(io.BytesIO(image_bytes)).convert("RGB")  # L → RGB
    img = img.resize((26, 26))                                # 28 → 26
    img_array = np.array(img) / 255.0
    img_array = img_array.reshape(1, 26, 26, 3)
    return img_array
```

```bash
# k3s-cp1에서 실행
kubectl rollout restart deployment ai-serving -n ai-serving
```

#### 5️⃣ 재발 방지 대책
- 모델 변경 시 **전처리 코드(입력 크기, 채널 수, batch shape)도 함께 업데이트 검증** 필수
- 학습 시 입력 shape을 명세화하고 코드로 관리

---

### Issue-25: imagePullPolicy IfNotPresent 로 인한 코드 변경 미반영 `#199 #200` `P3`

#### 1️⃣ 발생 위치
- 서비스 계층: Application / Kubernetes

#### 2️⃣ 증상

- 코드 수정 → 이미지 빌드 → Registry push → rollout restart 후에도 Pod에 이전 코드 존재
- 이벤트 로그: `Container image "...gitlab.local:5050/...:latest" already present on machine`

#### 3️⃣ 원인 분석

`imagePullPolicy: IfNotPresent` + `latest` 태그 고정 조합. 동일 태그 이미지가 노드에 이미 존재하면 새 이미지를 pull하지 않는다.

#### 4️⃣ 해결 방법

**근본 해결: commit SHA 태그 전략 도입 (앞서 Issue-15 참고)**

**즉시 해결: 노드 캐시 이미지 직접 삭제**

```bash
# k3s-w1에서 실행
sudo crictl rmi gitlab.local:5050/root/kim-minji-frontend:latest

# k3s-cp1에서 실행
kubectl rollout restart deployment/frontend-frontend -n application
```

#### 5️⃣ 재발 방지 대책
- `latest` 태그 + `IfNotPresent` 조합은 운영 환경에서 사용 금지
- commit SHA 기반 태그로 전환하면 이 문제는 구조적으로 해결됨

</details>



<details>
<summary><h3>Storage — MySQL / MinIO</h3></summary>
<br>

### Issue-26: MySQL Service targetPort 오설정으로 Endpoints 미생성 `#187` `P2`

#### 1️⃣ 발생 위치
- Namespace: storage
- 서비스 계층: Storage

#### 2️⃣ 증상

- Backend 로그: `Connection refused`
- `kubectl get endpoints mysql -n storage` → `<none>`
- MySQL Service 존재하지만 실제 Pod로 트래픽 전달 안 됨

#### 3️⃣ 원인 분석

`mysql/templates/service.yaml` 에서 `targetPort: http` 로 설정되어 있었다. 실제 MySQL Pod의 `containerPort.name` 은 `mysql` 이므로 Service가 존재하지 않는 포트명을 참조 → Kubernetes가 Pod와 Service 매칭 불가 → Endpoints 미생성.

#### 4️⃣ 해결 방법

```yaml
# kim-minji-helm/mysql/templates/service.yaml 수정
ports:
  - port: 3306
    targetPort: mysql   # http → mysql
    name: mysql
```

Git push → ArgoCD Sync 후 Endpoints 정상 생성 확인.

#### 5️⃣ 재발 방지 대책
- Service `targetPort` 와 Pod `containerPort.name` 이 **정확히 일치**해야 Endpoints 생성됨
- 디버깅 순서: `kubectl get endpoints` → `kubectl describe pod` containerPort 확인

---

### Issue-27: MySQL StatefulSet PVC Terminating 상태로 재배포 실패 `#188` `P2`

#### 1️⃣ 발생 위치
- Namespace: storage
- 서비스 계층: Storage

#### 2️⃣ 증상

- MySQL StatefulSet 수정 후 `mysql-mysql-0` → ContainerCreating에서 멈춤
- `kubectl describe pod` → `MountVolume.SetUp failed`
- 기존 PVC가 `Terminating` 상태로 완전 삭제 안 됨

#### 3️⃣ 원인 분석

PVC에 finalizer가 남아 삭제가 완료되지 않았다. 또한 k3s-w1의 `/var/lib/rancher/k3s/storage/` 에 기존 데이터 디렉토리가 남아 새 PVC 생성 시 경로 충돌 발생.

#### 4️⃣ 해결 방법

```bash
# k3s-cp1에서 실행
# StatefulSet orphan 삭제 — Pod와 PVC 분리
kubectl delete statefulset mysql-mysql -n storage --cascade=orphan

kubectl delete pod mysql-mysql-0 -n storage

# ArgoCD로 재동기화
kubectl patch application mysql -n gitops \
  --type=merge \
  -p='{"operation":{"initiatedBy":{"username":"admin"},"sync":{"syncStrategy":{"hook":{}}}}}'
```

#### 5️⃣ 재발 방지 대책
- StatefulSet PVC 삭제 시 `finalizer` 잔존 여부 반드시 확인
- local-path-provisioner 사용 시 노드 로컬 스토리지 경로에 데이터 잔존 여부도 확인
- StatefulSet 문제 → **orphan 삭제 후 재생성** 패턴 사용

---

### Issue-28: MinIO Pod가 다른 노드에 스케줄링되어 PVC 마운트 실패 `#189` `P2`

#### 1️⃣ 발생 위치
- Namespace: storage
- Node: k3s-ai2 (잘못 스케줄링됨)
- 서비스 계층: Storage

#### 2️⃣ 증상

- `minio-minio-0` CrashLoopBackOff
- `MountVolume.SetUp failed`
- PVC는 Bound 상태이지만 Pod가 마운트 불가

#### 3️⃣ 원인 분석

MinIO PVC는 k3s-w1에서 생성됐다. `local-path-provisioner` 는 PVC 생성 노드에 종속되는 구조. MinIO Pod가 k3s-ai2에 스케줄링되자 다른 노드의 로컬 스토리지 마운트 불가.

#### 4️⃣ 해결 방법

```yaml
# kim-minji-helm/minio/values.yaml
nodeSelector:
  kubernetes.io/hostname: k3s-w1
```

```bash
# k3s-cp1에서 실행 — finalizer 제거 후 PVC 삭제
kubectl patch pvc data-minio-minio-0 -n storage \
  --type=json -p='[{"op":"remove","path":"/metadata/finalizers"}]'
kubectl delete pvc data-minio-minio-0 -n storage

# ArgoCD Sync로 재배포
```

#### 5️⃣ 재발 방지 대책
- **local-path-provisioner 사용 시 StatefulSet 기반 스토리지는 반드시 nodeSelector로 스토리지 노드 고정**
- MySQL / MinIO 모두 k3s-w1 nodeSelector 명시 필수

---

### Issue-29: MinIO Helm Chart PVC 중복 생성으로 ArgoCD Health Progressing `#201 #203` `P3`

#### 1️⃣ 발생 위치
- Namespace: storage
- 서비스 계층: Storage / GitOps

#### 2️⃣ 증상

- ArgoCD minio 앱 Health 상태 `Progressing` 지속
- Pod는 `1/1 Running` 정상
- `kubectl get pvc -n storage` → `minio-minio-data: Pending` 확인

#### 3️⃣ 원인 분석

Helm Chart에서 PVC가 두 번 생성됐다.

1. `templates/pvc.yaml` → `minio-minio-data`
2. `statefulset.yaml` 의 `volumeClaimTemplates` → `data-minio-minio-0`

StatefulSet은 `volumeClaimTemplates` 로 PVC를 자동 생성하므로 `templates/pvc.yaml` 로 만든 PVC는 어떤 Pod에서도 사용되지 않는 orphan PVC가 됐다. `WaitForFirstConsumer` 정책으로 영구적 Pending → ArgoCD Progressing 판단.

#### 4️⃣ 해결 방법

```bash
# kim-minji-helm/minio/templates/pvc.yaml 파일 삭제 후 Git push
# syncPolicy에 prune 옵션 없어서 기존 PVC 자동 삭제 안 됨 → 수동 삭제

# k3s-cp1에서 실행
kubectl delete pvc minio-minio-data -n storage
```

#### 5️⃣ 재발 방지 대책
- StatefulSet에서는 `volumeClaimTemplates` 가 PVC를 자동 생성 → **별도 PVC 템플릿 중복 작성 금지**
- Progressing 지속 시 `kubectl get pvc -n <ns>` 로 Pending PVC 존재 여부 확인

</details>



<details>
<summary><h3>Monitoring — Prometheus / Grafana / Loki</h3></summary>
<br>

### Issue-30: Grafana 대시보드 Pod 재시작 시 초기화 `#218` `P3`

#### 1️⃣ 발생 위치
- Namespace: monitoring
- 서비스 계층: Monitoring

#### 2️⃣ 증상

- Grafana Pod 재시작 후 직접 생성했던 Backend/AI 메트릭 대시보드 소실
- 매 재시작마다 대시보드 재생성 필요

#### 3️⃣ 원인 분석

Grafana는 기본적으로 대시보드를 Pod 내부 SQLite DB에 저장한다. PersistentVolume 없이 운영 중이므로 Pod 재시작 시 내부 데이터 전체 초기화. kube-prometheus-stack 기본 설정에서 Grafana PV 미설정.

#### 4️⃣ 해결 방법

Grafana UI에서 대시보드 Export → JSON 추출 후 `monitoring/values.yaml` 의 `dashboards` 섹션에 선언

```yaml
# kim-minji-infra/monitoring/values.yaml
kube-prometheus-stack:
  grafana:
    dashboardProviders:
      dashboardproviders.yaml:
        apiVersion: 1
        providers:
          - name: default
            orgId: 1
            folder: ''
            type: file
            disableDeletion: false
            editable: true
            options:
              path: /var/lib/grafana/dashboards/default
    dashboards:
      default:
        backend-ai:
          json: |
            { ... 대시보드 JSON ... }
```

Git push → ArgoCD Sync 후 재시작해도 대시보드 유지 확인.

```bash
# k3s-cp1에서 검증
kubectl rollout restart deployment -n monitoring monitoring-grafana
kubectl get pods -n monitoring -w   # Running 확인 후 Grafana 접속
```

#### 5️⃣ 재발 방지 대책
- **Grafana 대시보드는 처음부터 values.yaml JSON으로 관리** — UI 직접 생성 후 방치 금지
- Git이 Single Source of Truth → Pod 재시작, 클러스터 재구성 후 자동 복원 보장

---

### Issue-31: Backend /actuator/prometheus 404 — 메트릭 수집 실패 원인이 CI 파이프라인 충돌 `#209` `P3`

#### 1️⃣ 발생 위치
- Namespace: application
- 서비스 계층: Application / Monitoring

#### 2️⃣ 증상

- Prometheus Targets에서 backend 서비스 DOWN
- `Error scraping target: server returned HTTP status 404`
- ServiceMonitor는 정상 생성됨

#### 3️⃣ 원인 분석

증상만 보면 `application.properties` 설정 문제처럼 보이지만 실제 원인은 달랐다. `.gitlab-ci.yml` 에 merge 충돌이 발생해 CI 파이프라인이 실패 → 새 이미지가 빌드/배포 안 됨 → 클러스터에는 `/actuator/prometheus` 엔드포인트가 없는 이전 버전 이미지가 실행 중.

#### 4️⃣ 해결 방법

```bash
# 깨진 .gitlab-ci.yml 수정 → pipeline 재실행
# 새 이미지 빌드 + ArgoCD 자동 배포
```

#### 5️⃣ 재발 방지 대책
- **모니터링 설정 문제처럼 보여도 "실제 배포된 이미지 버전"부터 확인**
- 디버깅 순서: CI 파이프라인 상태 → 배포된 이미지 tag → 애플리케이션 설정 반영 여부

---

### Issue-32: Helm subchart 값 전달 실패로 Grafana auth.anonymous 미적용 `#W01` `P3`

#### 1️⃣ 발생 위치
- Namespace: monitoring
- 서비스 계층: Monitoring

#### 2️⃣ 증상

- Grafana `auth.anonymous` 설정이 적용되지 않아 iframe embed 시 로그인 페이지로 리다이렉트

#### 3️⃣ 원인 분석

values.yaml에서 subchart 이름 없이 최상위에 설정을 배치했다. Helm은 subchart에 값을 전달할 때 **subchart 이름을 최상위 키로 사용**해야 하므로 값이 전달되지 않았다.

```yaml
# 잘못된 설정 — subchart에 전달 안 됨
grafana:
  grafana.ini:
    auth.anonymous:
      enabled: true

# 올바른 설정
kube-prometheus-stack:
  grafana:
    grafana.ini:
      auth.anonymous:
        enabled: true
```

#### 4️⃣ 해결 방법

```bash
# 검증
helm template . -f values.yaml | grep anonymous
kubectl get configmap monitoring-kube-prometheus-grafana-datasource \
  -n monitoring -o yaml | grep anonymous
```

#### 5️⃣ 재발 방지 대책
- **Helm subchart 값 전달 시 반드시 subchart 이름을 최상위 키로 사용**
- 설정 변경 후 `helm template` 으로 실제 렌더링 결과를 먼저 검증

---

### Issue-33: Loki Grafana DataSource URL 충돌 (loki-stack 자동 주입) `#222` `P3`

#### 1️⃣ 발생 위치
- Namespace: monitoring
- 서비스 계층: Monitoring

#### 2️⃣ 증상

```
Unable to connect with Loki. Please check the server logs for more details.
```

Loki Pod는 정상 Running이지만 Grafana에서 연결 실패.

#### 3️⃣ 원인 분석

`loki-stack` chart가 자체적으로 `loki-stack-datasource.yaml` 을 Grafana에 주입하고 있었다. 이 파일의 URL이 `http://loki:3100` 으로 설정되어 우리가 `additionalDataSources` 로 설정한 `http://loki.monitoring.svc.cluster.local:3100` 보다 우선순위가 높아 충돌.

```bash
# 실제 Pod 내부 파일 확인으로 원인 발견
kubectl exec -n monitoring deployment/monitoring-grafana -c grafana \
  -- ls /etc/grafana/provisioning/datasources/
# 결과: datasource.yaml, loki-stack-datasource.yaml (두 개 존재)
```

#### 4️⃣ 해결 방법

```yaml
# loki/values.yaml — loki-stack 자동 주입 비활성화
loki-stack:
  grafana:
    enabled: false
    sidecar:
      datasources:
        enabled: false   # ← 이게 핵심
```

Git push → ArgoCD Sync → Grafana Pod 재시작 후 정상 연결 확인.

#### 5️⃣ 재발 방지 대책
- Helm chart 중첩 사용 시 각 chart가 사이드카 리소스를 자동 주입하는지 확인
- **설정 적용 안 될 때는 값만 확인하지 말고 Pod 내부 파일을 직접 `kubectl exec` 로 확인**

</details>



<details>
<summary><h3>부하테스트 — Circuit Breaker / Readiness</h3></summary>
<br>

### Issue-34: Readiness Probe 미통과로 Cold Start 중 트래픽 유입 → Circuit Breaker HALF_OPEN → OPEN 반복 `#219` `P2`

#### 1️⃣ 발생 일시
- 부하테스트 3단계 (HPA 스케일아웃 검증)

#### 2️⃣ 발생 위치
- Namespace: ai-serving
- 서비스 계층: Application / AI

#### 3️⃣ 증상

```
# k3s-cp1에서 확인
kubectl logs -n application -l app=backend --tail=100 -f

09:56:11 - OPEN → HALF_OPEN
09:56:14 - HALF_OPEN에서 ai-serving으로 요청 전송
09:57:06 - HALF_OPEN → OPEN (타임아웃)
09:57:36 - OPEN → HALF_OPEN (재시도)
```

k6 p95가 3,460ms로 급등, HALF_OPEN → OPEN 전환 반복.

#### 4️⃣ 재현 방법
1. HPA 스케일아웃 트리거 (VU 30, sleep 0.1s)
2. 새 pod 4개 동시 기동 → 각 pod가 MinIO에서 533MB 모델 다운로드
3. Readiness Probe가 모델 로딩 완료 전 통과 → Ready 전환 → 트래픽 유입
4. 모델 없는 상태에서 추론 요청 → 10s 타임아웃 → CB OPEN 반복

#### 5️⃣ 원인 분석

기존 `/health` 엔드포인트가 모델 로딩 상태 무관하게 서버 기동 즉시 200 반환. Pod가 Ready로 전환된 후에도 메모리에 모델이 없어 첫 요청 시 MinIO에서 533MB 다운로드 발생(Cold Start ~10초) → Circuit Breaker 10s 타임아웃 초과 → HALF_OPEN → OPEN 반복.

**구조적 문제:**
- Readiness Probe가 실제 서비스 가능 상태가 아닌 단순 서버 기동 여부만 체크
- 모델 로딩 중에도 트래픽이 유입되는 상태였음

#### 6️⃣ 해결 방법

**1. ai-serving app.py 수정 (맥북 IDE에서 수정 후 GitLab push)**

```python
from contextlib import asynccontextmanager

model_ready = False

@asynccontextmanager
async def lifespan(app: FastAPI):
    global model_ready
    print("startup: 모델 로딩 시작")
    get_model()       # startup 시 모델 preload
    model_ready = True
    print("startup: 모델 로딩 완료")
    yield

app = FastAPI(lifespan=lifespan)

@app.get("/health")
def health():
    if not model_ready:
        raise HTTPException(status_code=503, detail="Model not ready")
    return {"status": "UP"}
```

**2. values.yaml Readiness Probe 수정**

| 설정 | 변경 전 | 변경 후 | 이유 |
|---|---|---|---|
| initialDelaySeconds | 30s | 60s | 동시 다운로드 여유 확보 |
| periodSeconds | 15s | 10s | 더 자주 체크 |
| failureThreshold | 6 | 12 | 최대 2분(10s×12) 대기 허용 |
| liveness initialDelaySeconds | 60s | 120s | readiness보다 여유 있게 |

#### 7️⃣ 검증 방법

```bash
# k3s-cp1에서 실행
# pod 기동부터 Ready까지 시간 측정
kubectl get pod -n ai-serving \
  -o jsonpath='{.items[*].status.conditions[?(@.type=="Ready")].lastTransitionTime}'

# startup 로그 확인
kubectl logs -n ai-serving -l app=ai-serving --tail=50
# 기대: startup: 모델 로딩 완료 → GET /health → 200 OK
```

**검증 결과**: pod 기동부터 Ready까지 약 79초. 모델 로딩 완료 후에만 200 반환 확인.

#### 8️⃣ 재발 방지 대책
- **Readiness Probe는 단순 서버 기동이 아닌 실제 서비스 가능 상태를 체크해야 한다**
- 초기화 시간이 걸리는 작업(모델 로딩, DB 연결 등)은 반드시 Probe에 반영
- `lifespan` 으로 startup 시 필수 초기화 완료 후 ready 플래그 설정

---

### Issue-35: Circuit Breaker 구현 후 에러율 3.4% → 20.88% 급증 — 원인 오인 `#220` `P4`

#### 1️⃣ 발생 일시
- 부하테스트 Circuit Breaker 구현 직후 재측정

#### 2️⃣ 발생 위치
- Namespace: application (Backend)
- 서비스 계층: Application

#### 3️⃣ 증상

Circuit Breaker 구현 후 k6 재테스트에서 에러율이 오히려 3.4% → 20.88% 로 증가. 성능 저하로 오인.

#### 4️⃣ 원인 분석

성능 저하가 아닌 **타임아웃 정책 변경에 따른 측정 방식 차이**였다.

| 항목 | 구현 전 | 구현 후 |
|---|---|---|
| AI 서버 타임아웃 | 60s | 10s |
| k6 집계 방식 | 60초 대기 → 성공으로 집계 | 빠르게 실패 처리 → 에러 카운트 증가 |
| 처리율 | 10.66 req/s | 12.65 req/s (실제 개선) |
| 실제 사용자 경험 | 60초 대기 후 실패 | 10초 내 즉시 실패 |

처리율이 10.66 → 12.65 req/s 로 증가한 것이 실제 성능 개선의 근거.

#### 5️⃣ 재발 방지 대책
- **단일 지표(에러율)만 보지 않고 처리율, 응답시간, 최대 응답시간을 함께 분석**
- 타임아웃 정책 변경 시 측정 기준도 함께 변경됨을 인지
- `kubectl logs ... | grep "Circuit Breaker"` 로 상태 전환 로그를 직접 확인하여 동작 검증

---

### 부하테스트 최종 결과 요약

| 단계 | VU | 성공률 | 평균 응답시간 | p95 | 에러율 | SLA 종합 |
|---|---|---|---|---|---|---|
| 베이스라인 | 10 | 100% | 84ms | 168ms | 0% | ✅ 전체 달성 |
| 혼합 10VU | 10 | 99.5% | 338ms | 284ms | 0.5% | ⚠️ 평균 미달 |
| HPA 30VU | 30 | 96.6% | 2,290ms | 1,240ms | 3.4% | ❌ 미달 |
| CB 구현 후 | 30 | 79.1% | 1,880ms | 3,460ms | 20.88% | ❌ (측정 왜곡) |
| **CB+Readiness** | 30 | **99.17%** | 2,410ms | 9,060ms | **0.82%** | ✅ 에러율/가용성 달성 |

**30VU 고부하 환경에서 p95·평균 응답시간 SLA 미달은 구조적 원인(동시 Cold Start + MinIO 병목)으로 비동기 처리 도입 없이는 해결 불가. 현재 범위에서는 미구현.**

</details>

<details>
<summary><h3>MES — 데이터 정합성</h3></summary>
<br>

### Issue-36: 같은 Lot의 마지막 웨이퍼가 동시에 판정되면 결함 Lot이 자동 Hold 없이 완료된다 — 잠금 전에 만들어진 읽기 스냅샷 `#256` `P1`

#### 1️⃣ 발생 일시
- 2026-11-10, MES DB 경로 Baseline 측정을 설계하며 판정 트랜잭션 SQL을 분석하던 중 (#255)

#### 2️⃣ 발생 위치
- 서비스 계층: Application (backend 판정 확정 `InspectionLifecycle.complete`, 엔지니어 리뷰 확정 `InspectionReviewService.review`)
- 데이터: MySQL 8.0.46, InnoDB, REPEATABLE READ (기본값)

#### 3️⃣ 증상

25장 Lot에서 결함 8장은 자동 Hold 대상이다 (기준 결함률 8%에서 p=0.0005 < 유의수준 0.001). 마지막 두 장이 **순차로** 판정되면 Hold가 걸리는데, **동시에** 판정되면 Hold 없이 Lot이 `COMPLETED`가 됐다. 결함 Lot이 다음 공정으로 넘어가는, MES에서 가장 피해야 할 유형의 오류다.

- 에러 로그·예외 없음, 모든 요청 200 → 모니터링으로는 알 수 없는 **조용한 정합성 오류**
- Lot 완료 판정은 정상(25장 모두 판정됨)이라 각 데이터만 보면 이상이 없다

#### 4️⃣ 재현 방법

타이밍에 기대지 않도록 결정적으로 재현했다 (`HoldEvaluationConcurrencyIntegrationTest`, MySQL 8.0.46 Testcontainers).

1. 25장 Lot에 양품 17장 → 결함 6장을 순차 판정 (23장 시점 p=0.008, Hold 없음)
2. 별도 커넥션이 `SELECT ... FROM lot WHERE id=? FOR UPDATE`로 Lot을 잠근다
3. 슬롯 24·25를 결함으로 동시에 판정 요청 → 두 트랜잭션 모두 Lot 잠금 대기 (processlist로 2건 대기 확인)
4. 잠금을 놓아준다 → 두 판정이 차례로 커밋

| 경우 | 수정 전 |
|---|---|
| 슬롯 24·25 순차 판정 (대조군) | HOLD |
| 슬롯 24·25 동시 판정 | **3/3회 Hold 없음, COMPLETED** |
| 슬롯 24 판정 + 슬롯 25 리뷰 확정 동시 | **Hold 없음, COMPLETED** |

#### 5️⃣ 원인 분석

판정 확정 트랜잭션이 실제로 보내는 SQL 순서 (general_log 캡처):

```
SELECT w.lot_id FROM inspection JOIN wafer WHERE inspection.id=?      ← ① 일반 SELECT: 여기서 RR 읽기 스냅샷 생성
SELECT ... FROM lot WHERE id=? FOR UPDATE                             ← ② 다른 판정이 커밋할 때까지 대기
INSERT inspection_event / UPDATE inspection / UPDATE wafer
SELECT lot_id, status, COUNT(*) FROM wafer WHERE lot_id=? GROUP BY ... ← ③ Hold 판단: 스냅샷 읽기 → ②에서 기다린 판정이 안 보임
UPDATE lot SET status='COMPLETED' WHERE ... NOT EXISTS (SELECT ... FROM wafer ...)  ← ④ 완료 판단: 잠금 읽기 → 최신값
```

- **직접 원인**: REPEATABLE READ에서 읽기 스냅샷은 트랜잭션의 첫 일반 SELECT(①)에서 만들어진다. lotId를 구하는 조회가 잠금(②)보다 먼저 실행돼, 잠금을 기다리는 동안 커밋된 다른 웨이퍼 판정이 Hold 집계(③)에서 빠졌다. 두 판정 모두 24장 중 7장(p=0.0021)만 보고 Hold하지 않았다
- **간접 원인**: 완료 조건(④)은 `UPDATE`의 서브쿼리라 잠금 읽기로 최신값을 본다. **같은 트랜잭션 안에서 Hold 판단과 완료 판단이 서로 다른 시점의 데이터를 봤다**
- **구조적 원인**: 250번(데드락)에서 넣은 Lot 선잠금이 쓰기 순서는 직렬화했지만, 읽기 시점까지 직렬화한다고 가정했다

**원인 검증**: 코드는 그대로 두고 격리 수준만 READ COMMITTED(문장마다 최신 커밋을 읽음)로 바꾸면 두 동시성 테스트가 통과한다 → 스냅샷 생성 시점이 원인임을 확인

#### 6️⃣ 해결 방법

**Lot 잠금을 판정 트랜잭션의 첫 문장으로** 옮겼다. 잠금을 얻은 뒤의 첫 일반 SELECT에서 스냅샷이 만들어지므로 앞선 판정의 커밋이 보인다.

| 경로 | 변경 |
|---|---|
| 웨이퍼 검사 | lotId는 요청 경로에 이미 있으므로 `complete(id, lotId, result)`로 넘긴다 (조회 1회 감소) |
| 재시도 | 별도 읽기 트랜잭션에서 lotId를 구한 뒤 판정 트랜잭션 시작 |
| 리뷰 확정 | 별도 읽기 트랜잭션에서 lotId → `TransactionTemplate`으로 Lot 잠금부터 시작 |
| 방어 | 넘겨받은 lotId가 검사의 실제 Lot과 다르면 예외 (`requireSameLot`) |

검토했지만 택하지 않은 방법:
- 전역 READ COMMITTED: SPC 집계 등 다른 모든 트랜잭션의 동작이 바뀐다
- 집계 쿼리를 `FOR SHARE`로: lotId를 얻으려면 여전히 잠금 전에 읽어야 하고, 웨이퍼 → Lot 순서 잠금이 생겨 250번 데드락이 돌아올 수 있다

#### 7️⃣ 검증 방법

```bash
./gradlew test --tests '*HoldEvaluationConcurrencyIntegrationTest'   # 결정적 재현
python3 loadtest/bench.py ... --env HOT_LOTS=1 --env DEFECT_RATIO=0.2  # 부하 상황 (kim-minji-infra)
```

| 검증 | 수정 전 | 수정 후 |
|---|---|---|
| 동시 판정 / 리뷰 동시 확정 (결정적) | Hold 누락 3/3회 | HOLD 3/3회 |
| 250번 데드락 회귀 테스트 | — | 통과 |
| 전체 테스트 | — | 70/70 |
| 부하 상황: 한 Lot에 검사 40/s, 결함 20%, 60초 × 7회 (잠금을 인위적으로 잡지 않음) | 완료 Lot 570개 중 **Hold 누락 1개** | 완료 Lot 555개 중 0개 |

부하 상황의 누락은 VM CPU 경합으로 판정 트랜잭션이 Lot 잠금을 오래 기다린 회차에서만 나왔다. 드물지만 결함 Lot이 출하되는 결과라 빈도와 무관하게 P1로 분류했고, 근거는 결정적 재현 테스트로 삼았다.

#### 8️⃣ 재발 방지 대책
- **"잠근 다음 읽는다"를 트랜잭션 첫 문장 수준에서 지킨다.** `lockLot` 주석에 이유를 남기고, 잠금 전 조회가 없도록 lotId를 호출 경로에서 받는다
- 판정 정합성은 에러가 나지 않으므로 **불변식으로 검사**한다: `loadtest/mes-invariants.sql` + 자동 Hold 누락(최종 집계로 이항검정 재계산)을 부하 테스트마다 실행
- 비관적 잠금을 넣을 때는 쓰기 순서뿐 아니라 **읽기 시점**(일반 SELECT는 스냅샷, `FOR UPDATE`·`UPDATE` 서브쿼리는 최신값)을 함께 설계한다

</details>

---

## 공통 참고 명령어

| 목적 | 명령어 |
|---|---|
| 전체 Pod 상태 확인 | `kubectl get pods -A` |
| Pod 상세 로그 | `kubectl logs <pod> -n <ns> --tail=100` |
| Pod 상세 이벤트 | `kubectl describe pod <pod> -n <ns>` |
| HPA 확인 | `kubectl get hpa -n ai-serving` |
| 전체 이벤트 확인 | `kubectl get events -A --sort-by='.lastTimestamp'` |
| PVC 상태 | `kubectl get pvc -A` |
| NetworkPolicy 확인 | `kubectl get networkpolicy -n <ns>` |
| ArgoCD 앱 상태 | `kubectl get application -n gitops` |
| Circuit Breaker 로그 | `kubectl logs -n application -l app=backend \| grep "Circuit Breaker"` |
| iptables 모드 확인 | `iptables --version` |
| 노드 이미지 캐시 삭제 | `sudo crictl rmi <image>` (각 노드에서) |




<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [성능 개선 기록](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Performance-Optimization-Records) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [향후 개선 계획](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Future-Work-&-Strategic-Roadmap) |
