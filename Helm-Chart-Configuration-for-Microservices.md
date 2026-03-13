<details>
<summary><h3>1. 개요</h3></summary>
<br>

### 레포지토리 구조

이 문서는 웨이퍼 결함 탐지 시스템의 각 마이크로서비스를 Kubernetes에 배포하기 위해 구성한 Helm Chart 구조와 설계 결정을 기록한다.

애플리케이션 Chart는 `kim-minji-helm`, 인프라 Chart는 `kim-minji-infra` 레포지토리에서 관리하며, ArgoCD가 두 레포지토리를 감시해 GitOps 방식으로 자동 배포한다.

```
kim-minji-helm/          ← 애플리케이션 Chart
├── backend/
├── frontend/
├── ai-serving/
├── mysql/
└── minio/

kim-minji-infra/         ← 인프라 Chart
├── ingress/
├── monitoring/
├── backup/
├── loki/
└── network-policy/
```

각 Chart는 독립적으로 버전 관리되며, ArgoCD Application 단위로 분리 배포된다. 장애 발생 시 영향 범위를 Chart 단위로 격리하고, 개별 롤백이 가능한 구조다.

---

### Chart별 templates 구성

| Chart | templates 구성 | 비고 |
|---|---|---|
| backend | deployment, service, hpa, configmap, secret(SealedSecret), servicemonitor | 유일하게 SealedSecret 적용 |
| frontend | deployment, service, hpa, configmap-nginx, ingress, httproute, serviceaccount | SPA nginx fallback 포함 |
| ai-serving | deployment, service, hpa, servicemonitor | nodeSelector로 전용 노드 고정 |
| mysql | statefulset, service, secret, configmap, configmap-init-sql | StatefulSet + PVC |
| minio | statefulset, service | Secret은 values.yaml 참조 |

각 Chart에는 `_helpers.tpl`이 포함되어 있으며, label 및 name 생성 헬퍼 함수를 정의한다.

</details>

<br>

<details>
<summary><h3>2. Chart별 핵심 설계</h3></summary>
<br>

### backend

Spring Boot 기반 API 서버. DB, MinIO, AI 서빙 주소 등 민감 정보를 SealedSecret으로 관리한다.

**values.yaml 핵심 설정:**

```yaml
replicaCount: 1

image:
  repository: gitlab.local:5050/root/kim-minji-backend
  tag: "31920aab"       # CI가 CI_COMMIT_SHORT_SHA로 자동 교체
  pullPolicy: Always

service:
  type: ClusterIP
  port: 8080

resources:
  requests:
    cpu: 250m
    memory: 512Mi
  limits:
    cpu: 1000m
    memory: 1Gi

env:
  SPRING_PROFILES_ACTIVE: "prod"
  AI_SERVER_URL: "http://kim-minji-ai-serving-ai-serving.ai-serving.svc.cluster.local:8000"

secret:
  name: backend-secret   # SealedSecret으로 관리

probes:
  readiness:
    path: /actuator/health
    initialDelaySeconds: 10
    periodSeconds: 10
  liveness:
    path: /actuator/health
    initialDelaySeconds: 20
    periodSeconds: 20

autoscaling:
  enabled: false
```

**Secret 관리 (SealedSecret):**

DB 접속 정보, MinIO 자격증명 7개 항목을 Bitnami Sealed Secrets로 암호화. Git에는 암호문만 저장되며, 클러스터 내 controller가 복호화해 Secret을 생성한다.

```yaml
# backend/templates/secret.yaml
apiVersion: bitnami.com/v1alpha1
kind: SealedSecret
metadata:
  name: backend-secret
  namespace: application
spec:
  encryptedData:
    SPRING_DATASOURCE_URL: AgCBvl89...
    SPRING_DATASOURCE_USERNAME: AgCUHCy...
    SPRING_DATASOURCE_PASSWORD: AgCgppW...
    MINIO_ENDPOINT: AgCGxdz...
    MINIO_ACCESS_KEY: AgA6N4L...
    MINIO_SECRET_KEY: AgCu82V...
    MINIO_BUCKET: AgCzNdK...
```

암호화 방법:
```bash
kubectl create secret generic backend-secret \
  --from-literal=SPRING_DATASOURCE_URL="jdbc:mysql://..." \
  --from-literal=SPRING_DATASOURCE_USERNAME="admin" \
  --from-literal=SPRING_DATASOURCE_PASSWORD="..." \
  --dry-run=client -o yaml | \
kubeseal --controller-namespace kube-system \
         --controller-name sealed-secrets \
         --format yaml > backend/templates/secret.yaml
```

**ServiceMonitor:**

Prometheus가 `/actuator/prometheus` 엔드포인트를 30초 간격으로 수집하도록 ServiceMonitor를 Chart에 포함했다. `release: monitoring` 라벨이 있어야 kube-prometheus-stack이 자동으로 감지한다.

---

### ai-serving

FastAPI 기반 AI 추론 서버. 모델 Cold Start 문제, HPA, 전용 노드 고정이 모두 이 Chart에서 관리된다.

**values.yaml 핵심 설정:**

```yaml
replicaCount: 1

image:
  repository: gitlab.local:5050/root/kim-minji-ai
  tag: "6b1d2baf"
  pullPolicy: Always

resources:
  requests:
    cpu: 500m
    memory: 1Gi
  limits:
    cpu: 1500m
    memory: 3Gi

env:
  MINIO_ENDPOINT: "http://minio-minio.storage.svc.cluster.local:9000"
  MODEL_BUCKET: "wafer-model"
  MODEL_KEY: "wafer_defect_model.h5"

# Cold Start 대응 - 모델 로딩 완료 전까지 트래픽 차단
probes:
  readiness:
    path: /health
    initialDelaySeconds: 60   # 모델 다운로드 여유 시간
    periodSeconds: 10
    timeoutSeconds: 10
    failureThreshold: 12      # 최대 2분(10s × 12) 대기 허용
  liveness:
    path: /health
    initialDelaySeconds: 120
    periodSeconds: 30
    failureThreshold: 6

hpa:
  enabled: true
  minReplicas: 1
  maxReplicas: 4
  targetCPUUtilizationPercentage: 70

nodeSelector:
  kubernetes.io/hostname: k3s-ai2
```

**Readiness Probe 설계 근거:**

ai-serving은 기동 시 MinIO에서 533MB 모델 파일을 다운로드해 메모리에 로드한다. `/health` 엔드포인트는 모델 로딩 완료 전까지 503을 반환하며, Readiness Probe가 실패하는 동안 pod는 NotReady 상태로 트래픽을 받지 않는다.

```
pod 기동
  └─ MinIO에서 모델 다운로드 (533MB, 약 70~80초)
     └─ /health → 503 (model_ready=False) → Readiness Probe 실패 → NotReady
        └─ 모델 로딩 완료
           └─ /health → 200 (model_ready=True) → Readiness Probe 통과 → Ready → 트래픽 수신
```

실측 결과 pod 기동부터 Ready까지 약 79초 소요.

**HPA 설계 근거:**

CPU requests 500m 기준 70% = 350m 초과 시 스케일아웃. 최대 4개까지 확장하며, k3s-ai2(vCPU4, RAM 8G) 노드 한계를 고려해 상한을 4개로 제한했다. 4개 pod 동시 기동 시 모델 다운로드가 겹쳐 안정화까지 약 5분 소요된다 (부하테스트에서 확인).

---

### frontend

React SPA를 nginx로 서빙. 빌드 타임에 API URL이 번들에 포함되므로 환경변수를 CI 단계에서 주입한다.

**values.yaml 핵심 설정:**

```yaml
image:
  repository: gitlab.local:5050/root/kim-minji-frontend
  tag: "e39a9c53"
  pullPolicy: IfNotPresent

resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 300m
    memory: 256Mi

nginxSpaFallback:
  enabled: true    # React Router 새로고침 시 404 방지

ingress:
  enabled: false   # Ingress는 별도 infra chart로 관리
```

**nginx SPA Fallback 설계:**

React Router는 클라이언트 사이드 라우팅이라 `/records/123` 같은 경로로 직접 접근하면 nginx가 해당 파일을 찾지 못해 404를 반환한다. `nginxSpaFallback: enabled: true`로 `try_files $uri $uri/ /index.html`을 configmap-nginx.yaml에 주입해 모든 경로를 index.html로 fallback 처리한다.

**빌드 타임 환경변수 주입:**

```yaml
# .gitlab-ci.yml (frontend)
script:
  - /kaniko/executor
    --build-arg VITE_API_URL=$VITE_API_URL  # CI/CD Variable에서 주입
    --destination $IMAGE_NAME:$IMAGE_TAG
```

React(Vite)는 빌드 시 `VITE_*` 환경변수를 JS 번들에 정적으로 포함시키므로 API URL이 바뀌면 이미지를 다시 빌드해야 한다.

---

### mysql

StatefulSet으로 배포. PVC로 데이터 영속성을 보장하며, k3s-w1 노드에 고정한다.

**values.yaml 핵심 설정:**

```yaml
image:
  repository: mysql
  tag: "8.0"

persistence:
  enabled: true
  storageClassName: ""   # local-path-provisioner (k3s 기본)
  accessModes: ["ReadWriteOnce"]
  size: 10Gi

resources:
  requests:
    cpu: 200m
    memory: 512Mi
  limits:
    cpu: 1000m
    memory: 1Gi

nodeSelector:
  kubernetes.io/hostname: k3s-w1
```

**Secret 관리 현황 및 한계:**

mysql/templates/secret.yaml은 현재 일반 `kind: Secret`으로 관리되며, `MYSQL_PASSWORD`와 `MYSQL_ROOT_PASSWORD`는 `CHANGE_ME`가 그대로 적용되어 있다.

```bash
kubectl get secret mysql-secret -n storage \
  -o jsonpath='{.data.MYSQL_PASSWORD}' | base64 -d
# 출력: CHANGE_ME
```

보안 취약점으로, 운영 환경에서는 backend와 동일하게 SealedSecret으로 전환이 필요하다. 현재는 학습 목적의 로컬 환경으로 외부 노출이 없으므로 허용 가능한 수준이나, 프로덕션 전환 시 반드시 개선해야 할 항목이다.

**두 개의 ConfigMap:**

- `configmap.yaml`: `MYSQL_HOST`, `MYSQL_PORT` 등 비민감 설정
- `configmap-init-sql.yaml`: 초기 스키마 DDL. 현재 `initSchema.enabled: false`로 비활성화되어 있으며, JPA `ddl-auto: update`로 대체 중이다.

---

### minio

오브젝트 스토리지. StatefulSet으로 배포하며, `wafer-images`, `wafer-model`, `wafer-backup` 버킷을 사용한다.

**values.yaml 핵심 설정:**

```yaml
image:
  repository: minio/minio
  tag: "RELEASE.2024-01-16T16-07-38Z"

service:
  apiPort: 9000      # S3 API (boto3, mc 클라이언트 접근)
  consolePort: 9001  # MinIO 웹 콘솔

persistence:
  size: 10Gi
  storageClassName: ""   # local-path-provisioner

auth:
  existingSecret:
    name: minio-secret
    accessKeyKey: accessKey
    secretKeyKey: secretKey

probes:
  liveness:
    path: /minio/health/live
    initialDelaySeconds: 30
  readiness:
    path: /minio/health/ready
    initialDelaySeconds: 20

nodeSelector:
  kubernetes.io/hostname: k3s-w1
```

minio-secret은 chart 외부에서 생성된 Secret을 참조하는 구조(`auth.existingSecret`)다. mysql-secret과 마찬가지로 현재 SealedSecret 미적용 상태이며, 향후 개선 대상이다.

</details>

<br>

<details>
<summary><h3>3. 이미지 태그 자동 업데이트 (CI 연동)</h3></summary>
<br>

### 전체 흐름

```
git push (main 브랜치)
  └─ GitLab CI build stage
     └─ kaniko로 ARM64 이미지 빌드
        └─ gitlab.local:5050에 push
           └─ update-helm.sh 실행
              └─ kim-minji-helm clone
                 └─ sed로 values.yaml tag 교체
                    └─ git push → ArgoCD 감지 → 자동 배포
```

---

### update-helm.sh

```bash
#!/bin/sh
apk add --no-cache git
git config --global user.email "gitlab-ci@gitlab.local"
git config --global user.name "GitLab CI"
git config --global http.sslVerify false

git clone http://root:${HELM_REPO_TOKEN}@gitlab.local:8929/root/kim-minji-helm.git
cd kim-minji-helm

# values.yaml의 tag 필드를 현재 커밋 SHA로 교체
sed -i "s/tag:.*/tag: \"${CI_COMMIT_SHORT_SHA}\"/" backend/values.yaml

git add backend/values.yaml
git commit -m "ci update backend tag ${CI_COMMIT_SHORT_SHA}"
git push origin main
```

`HELM_REPO_TOKEN`은 GitLab CI/CD Variables에 등록된 Personal Access Token으로, 소스 레포에서 helm 레포로 push할 수 있는 권한을 부여한다.

---

### 브랜치 전략

| 브랜치 | build | update-helm | 비고 |
|---|---|---|---|
| develop | ✅ | ❌ | 이미지 빌드만, 배포 안 함 |
| main | ✅ | ✅ | 빌드 + helm values 업데이트 → 자동 배포 |

develop에서 빌드 검증 후 main에 머지하면 배포까지 이어지는 구조다.

</details>

<br>

<details>
<summary><h3>4. 노드 배치 전략</h3></summary>
<br>

### 배치 현황

| 서비스 | 배치 노드 | nodeSelector | 이유 |
|---|---|---|---|
| backend | k3s-w1 | 없음 (기본 스케줄링) | frontend와 같은 노드, RAM 12G |
| frontend | k3s-w1 | 없음 | — |
| ai-serving | k3s-ai2 | `kubernetes.io/hostname: k3s-ai2` | AI 워크로드 격리, 다른 서비스 영향 방지 |
| mysql | k3s-w1 | `kubernetes.io/hostname: k3s-w1` | PVC 데이터 노드 고정 필요 |
| minio | k3s-w1 | `kubernetes.io/hostname: k3s-w1` | PVC 데이터 노드 고정 필요 |

---

### nodeSelector 고정이 필수인 이유

mysql과 minio는 `local-path-provisioner`를 사용하므로 PV가 특정 노드의 로컬 경로에 생성된다. nodeSelector 없이 pod가 다른 노드로 스케줄링되면 기존 PV에 접근할 수 없어 데이터를 잃게 되므로 노드 고정이 필수다.

</details>

<br>

<details>
<summary><h3>5. 검증</h3></summary>
<br>

### 배포 상태 확인 명령어

```bash
# ArgoCD Application 동기화 상태 전체 확인
kubectl get applications -n gitops

# 각 Chart 배포 상태
kubectl get pods -n application    # frontend, backend
kubectl get pods -n ai-serving     # ai-serving
kubectl get pods -n storage        # mysql, minio

# HPA 상태 확인
kubectl get hpa -n ai-serving

# SealedSecret 복호화 확인
kubectl get secret backend-secret -n application
kubectl describe sealedsecret backend-secret -n application

# ServiceMonitor 등록 확인
kubectl get servicemonitor -n monitoring
```

</details>

<br>

<details>
<summary><h3>6. 한계 및 향후 개선</h3></summary>
<br>

### mysql/minio Secret 평문 관리

현재 mysql-secret, minio-secret은 SealedSecret 미적용 상태로 `CHANGE_ME` 등 평문값이 Git에 노출되어 있다. backend와 동일하게 kubeseal로 암호화해 SealedSecret으로 전환이 필요하다.

```bash
# 개선 방향 (향후)
kubectl create secret generic mysql-secret \
  --from-literal=MYSQL_ROOT_PASSWORD="실제비밀번호" \
  --from-literal=MYSQL_PASSWORD="실제비밀번호" \
  --dry-run=client -o yaml | \
kubeseal --controller-namespace kube-system --format yaml \
  > mysql/templates/secret.yaml
```

---

### Chart 버전 관리 미흡

현재 Chart.yaml의 `version`과 `appVersion`은 수동 관리 중이다. CI에서 `appVersion`을 `CI_COMMIT_SHORT_SHA`로 자동 업데이트하면 이미지 태그와 chart 버전이 일치해 추적이 용이해진다.

---

### values.yaml 환경별 분리 미적용

현재 단일 `values.yaml`만 존재한다. `values-dev.yaml`, `values-prod.yaml`로 환경별 분리 시 리소스 설정이나 replica 수를 환경에 따라 다르게 관리할 수 있다.

</details>



<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [GitLab CI/CD 구축](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/CI-CD-Pipeline-Integration-with-GitLab) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [ArgoCD GitOps 구성](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/GitOps-Implementation-via-ArgoCD) |