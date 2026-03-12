
> 본 문서는 웨이퍼 결함 탐지 시스템의 각 마이크로서비스를 Kubernetes에 배포하기 위해 구성한 Helm Chart 구조와 설계 결정을 정리한 문서이다.
애플리케이션 Chart는 `kim-minji-helm` 레포지토리에서 관리하고, 인프라 Chart는 `kim-minji-infra` 레포지토리에서 관리한다.  
ArgoCD가 두 레포지토리를 감시하여 GitOps 방식으로 자동 배포가 이루어진다.

<br>

<details>
<summary><h3>1. 레포지토리 구조</h3></summary>

```
kim-minji-helm/
├── backend/
├── frontend/
├── ai-serving/
├── mysql/
└── minio/

kim-minji-infra/
├── ingress/
├── monitoring/
├── backup/
├── loki/
└── network-policy/
```

각 Chart는 독립적으로 버전 관리되며 ArgoCD Application 단위로 분리 배포된다.

이 구조의 목적

- 장애 영향 범위 Chart 단위 격리
- 개별 서비스 롤백 가능
- GitOps 배포 구조 단순화

</details>

<details>
<summary><h3>2. Chart별 templates 구성</h3></summary>

| Chart | templates 구성 | 비고 |
|---|---|---|
| backend | deployment, service, hpa, configmap, secret(SealedSecret), servicemonitor | SealedSecret 적용 |
| frontend | deployment, service, hpa, configmap-nginx, ingress, httproute | SPA nginx fallback |
| ai-serving | deployment, service, hpa, servicemonitor | 전용 노드 배치 |
| mysql | statefulset, service, secret, configmap, init-sql | StatefulSet |
| minio | statefulset, service | Secret 외부 참조 |

모든 Chart에는 `_helpers.tpl`이 포함되며 label 및 name 생성 헬퍼 함수를 정의한다.

</details>

<details>
<summary><h3>3. Backend Chart</h3></summary>

Spring Boot 기반 API 서버이며 DB, MinIO, AI 서버 주소 등 민감 정보는 SealedSecret으로 관리한다.

### values.yaml 주요 설정

```yaml
replicaCount: 1

image:
  repository: gitlab.local:5050/root/kim-minji-backend
  tag: "31920aab"
  pullPolicy: Always

service:
  type: ClusterIP
  port: 8080
```

### 리소스 설정

```yaml
resources:
  requests:
    cpu: 250m
    memory: 512Mi
  limits:
    cpu: 1000m
    memory: 1Gi
```

### 환경 변수

```yaml
env:
  SPRING_PROFILES_ACTIVE: "prod"
  AI_SERVER_URL: "http://kim-minji-ai-serving-ai-serving.ai-serving.svc.cluster.local:8000"
```

### SealedSecret

```yaml
apiVersion: bitnami.com/v1alpha1
kind: SealedSecret
metadata:
  name: backend-secret
spec:
  encryptedData:
    SPRING_DATASOURCE_URL: AgCBvl89...
```

SealedSecret은 Git에 암호문만 저장되고 클러스터 내부 controller가 복호화하여 Secret을 생성한다.

</details>

<details>
<summary><h3>4. AI Serving Chart</h3></summary>

FastAPI 기반 AI 추론 서버이며 모델 다운로드와 HPA 스케일링을 고려한 설정을 포함한다.

### values.yaml 주요 설정

```yaml
replicaCount: 1

image:
  repository: gitlab.local:5050/root/kim-minji-ai
  tag: "6b1d2baf"
```

### 리소스

```yaml
resources:
  requests:
    cpu: 500m
    memory: 1Gi
  limits:
    cpu: 1500m
    memory: 3Gi
```

### 모델 설정

```yaml
env:
  MINIO_ENDPOINT: "http://minio-minio.storage.svc.cluster.local:9000"
  MODEL_BUCKET: "wafer-model"
  MODEL_KEY: "wafer_defect_model.h5"
```

### Readiness Probe

모델 다운로드 완료 전까지 트래픽을 받지 않도록 설계했다.

```
Pod Start
   ↓
Model Download
   ↓
/health → 503
   ↓
Readiness 실패
   ↓
Model Loaded
   ↓
/health → 200
   ↓
Pod Ready
```

실측 기준 Pod Ready까지 약 79초 소요.

### HPA

```yaml
hpa:
  minReplicas: 1
  maxReplicas: 4
  targetCPUUtilizationPercentage: 70
```

### 노드 고정

```yaml
nodeSelector:
  kubernetes.io/hostname: k3s-ai2
```

AI 추론 워크로드를 전용 노드에 격리한다.

</details>

<details>
<summary><h3>5. Frontend Chart</h3></summary>

React SPA를 nginx로 서빙한다.

### values.yaml

```yaml
image:
  repository: gitlab.local:5050/root/kim-minji-frontend
  tag: "e39a9c53"
```

### nginx SPA fallback

React Router 새로고침 시 404를 방지한다.

```
try_files $uri $uri/ /index.html
```

### 빌드 타임 환경 변수

```yaml
--build-arg VITE_API_URL=$VITE_API_URL
```

React(Vite)는 빌드 타임에 환경 변수가 번들에 포함된다.

</details>

<details>
<summary><h3>6. MySQL Chart</h3></summary>

StatefulSet으로 배포하며 PVC 기반 영속 스토리지를 사용한다.

### values.yaml

```yaml
image:
  repository: mysql
  tag: "8.0"
```

### PVC

```yaml
persistence:
  enabled: true
  size: 10Gi
```

### 노드 고정

```yaml
nodeSelector:
  kubernetes.io/hostname: k3s-w1
```

local-path-provisioner 사용 시 PV는 특정 노드에 생성되므로 노드 고정이 필요하다.

</details>

<details>
<summary><h3>7. MinIO Chart</h3></summary>

오브젝트 스토리지로 StatefulSet 기반 배포한다.

### values.yaml

```yaml
image:
  repository: minio/minio
  tag: RELEASE.2024-01-16T16-07-38Z
```

### 서비스 포트

| 포트 | 용도 |
|---|---|
| 9000 | S3 API |
| 9001 | Console |

### 노드 고정

```yaml
nodeSelector:
  kubernetes.io/hostname: k3s-w1
```

</details>

<details>
<summary><h3>8. 이미지 태그 자동 업데이트</h3></summary>

### CI → Helm → ArgoCD 흐름

```
git push
   ↓
GitLab CI
   ↓
kaniko build
   ↓
registry push
   ↓
update-helm.sh
   ↓
values.yaml tag 변경
   ↓
ArgoCD 감지
   ↓
자동 배포
```

### update-helm.sh

```bash
sed -i "s/tag:.*/tag: \"${CI_COMMIT_SHORT_SHA}\"/" backend/values.yaml
```

이미지 태그를 현재 커밋 SHA로 교체한다.

</details>

<details>
<summary><h3>9. 노드 배치 전략</h3></summary>

| 서비스 | 노드 |
|---|---|
| backend | k3s-w1 |
| frontend | k3s-w1 |
| ai-serving | k3s-ai2 |
| mysql | k3s-w1 |
| minio | k3s-w1 |

AI 워크로드를 별도 노드로 분리하여 리소스 경쟁을 방지한다.

</details>

<details>
<summary><h3>10. 검증</h3></summary>

배포 상태 확인

```bash
kubectl get pods -n application
kubectl get pods -n ai-serving
kubectl get pods -n storage
```

HPA 확인

```bash
kubectl get hpa -n ai-serving
```

ServiceMonitor 확인

```bash
kubectl get servicemonitor -n monitoring
```

</details>

<details>
<summary><h3>11. 한계 및 향후 개선</h3></summary>

### Secret 관리

mysql, minio secret은 현재 평문 관리 상태

→ SealedSecret 적용 필요

### Chart 버전 관리

현재 Chart.yaml version 수동 관리

→ CI 자동 업데이트 필요

### values 환경 분리

현재 단일 values.yaml

→ 향후

```
values-dev.yaml
values-prod.yaml
```

환경별 리소스 관리 가능

</details>

<br>