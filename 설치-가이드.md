## ▍Quick Start (PoC Environment)
> ARM64 기반 온프레미스 환경에서  
> 멀티노드 k3s 클러스터 및 AI 서빙 인프라를 구성하는 절차

---

<details>
<summary><h3>1. 사전 준비</h3></summary>

<br>

### ▍하드웨어 요구사항

- ARM64 머신 (Apple Silicon 권장)
- 최소 16GB RAM (권장 24GB 이상)
- 3 Node 구성 (Control Plane + 2 Worker)

<br>

### ▍OS 및 필수 패키지

- Ubuntu 22.04 LTS
- docker
- curl
- git
- helm

<br>
</details>

<br>

<details>
<summary><h3>2. Docker 설치</h3></summary>
<br>

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker $USER
```

<br>
</details>

<br>

<details> <summary><h3>3. k3s 설치</h3></summary>

<br>

### ▍Control Plane (Node1)

```bash
curl -sfL https://get.k3s.io | sh -
```

#### 노드 토큰 확인:

```bash
sudo cat /var/lib/rancher/k3s/server/node-token
```

<br>


### ▍Worker Node (Node2, Node3)

```bash
curl -sfL https://get.k3s.io | \
K3S_URL=https://<CONTROL_PLANE_IP>:6443 \
K3S_TOKEN=<NODE_TOKEN> sh -
```

<br>

### ▍클러스터 확인

<br>

```bash
kubectl get nodes
```
<br>

</details>

<br>

<details> <summary><h3>4. Namespace 생성</h3></summary>

<br>

```bash
kubectl create namespace infra
kubectl create namespace gitops
kubectl create namespace application
kubectl create namespace ai-serving
kubectl create namespace storage
kubectl create namespace monitoring
```

<br>

</details>

<br>

<details> <summary><h3>5. Calico CNI 적용</h3></summary>

<br>

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.1/manifests/calico.yaml
```

<br>

</details>

<br>

<details> <summary><h3>6. Nginx Ingress 설치</h3></summary>

<br>

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml
```

<br>
</details>

<br>

<details> <summary><h3>7. Storage 설치</h3></summary>

<br>

### ▍MySQL

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install mysql bitnami/mysql -n storage
```

<br>

### ▍MinIO

```bash
helm repo add minio https://charts.min.io/
helm install minio minio/minio -n storage
```

<br>

</details>

<br>

<details> <summary><h3>8. Monitoring 설치</h3></summary>

<br>
### ▍Prometheus

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install prometheus prometheus-community/prometheus -n monitoring
```

<br>

### ▍Grafana

```bash
helm install grafana prometheus-community/grafana -n monitoring
```

<br>
</details>

<br>

<details> <summary><h3>9. ArgoCD 설치</h3></summary>

<br>

```bash
kubectl create namespace gitops
kubectl apply -n gitops -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

초기 비밀번호 확인:

```bash
kubectl -n gitops get secret argocd-initial-admin-secret \
-o jsonpath="{.data.password}" | base64 -d
```

<br>
</details>

<br>

<details> <summary><h3>10. 애플리케이션 배포</h3></summary>

<br>

### ▍이미지 빌드

```bash
docker build -t <registry>/app:latest .
docker push <registry>/app:latest
```

<br>

### ▍Helm 배포

```bash
helm install app ./chart -n application
```

<br>
</details>

<br>

<details> <summary><h3>11. HPA 설정</h3></summary>

<br>

```bash
kubectl autoscale deployment fastapi \
--cpu-percent=70 \
--min=1 \
--max=5 \
-n ai-serving
```

<br>
</details>

<br>

<details> <summary><h3>12. 상태 확인</h3></summary>

<br>

```bash
kubectl get pods -A
kubectl get svc -A
kubectl get hpa -n ai-serving
```

<br>
</details>

<br>

<details> <summary><h3>13. 기본 트러블슈팅</h3></summary>

<br>

```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl get events --sort-by=.metadata.creationTimestamp
```

<br>
</details>

<br>

<details> <summary><h3>14. 확장 고려사항</h3></summary>

- GPU Node 추가 시 taint/toleration 적용
- Let's Encrypt TLS 적용
- 외부 LoadBalancer 연동
- 외부 S3 스토리지 확장

<br>

</details>

<br>