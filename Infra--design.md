

## 1. 인프라 개요

<details>
<summary><h3>설계 목적 및 원칙</h3></summary>

<br>

본 인프라는 반도체 웨이퍼 결함 분류 AI 서비스를 **온프레미스 멀티노드 환경**에서 운영하기 위한 설계이다.  
단순한 기능 동작 검증(PoC)을 넘어, **운영 안정성·보안·확장성**을 갖춘 프로덕션 수준의 구조를 목표로 한다.

<br>

### ▍핵심 설계 원칙

| 원칙 | 내용 |
|------|------|
| **워크로드 격리** | Namespace 및 Node 단위로 계층 분리, AI 추론 전용 노드 운영 |
| **Zero-Trust 보안** | 최소 권한 NetworkPolicy, Sealed Secrets, RBAC 기반 |
| **GitOps 운영** | 모든 인프라 상태를 Git으로 선언·관리, Argo CD Auto Sync |
| **자가 치유** | Liveness/Readiness Probe, 자동 재시작, HPA 기반 동적 확장 |
| **장애 내성** | Resilience4j Circuit Breaker, Fallback, Retry |
| **폐쇄형 추론** | 외부 AI API 0%, 클러스터 내부에서 추론 완결 |

<br>

### ▍환경 특성

| 항목 | 내용 |
|------|------|
| CPU 아키텍처 | ARM64 (Apple Silicon) |
| 클러스터 | k3s 3노드 멀티노드 |
| 런타임 | Docker (개발) / containerd (k3s 내부) |
| 네트워크 | Calico CNI (BGP 기반) |
| 외부 클라우드 의존 | 없음 (완전 온프레미스) |

<br>

</details>

---

## 2. 하드웨어 토폴로지

<details>
<summary><h3>노드 구성 및 역할</h3></summary>

<br>

본 클러스터는 3노드로 구성되며, 각 노드는 역할을 명확히 분리하여 리소스 간섭을 최소화한다.

<br>

```
┌─────────────────────────────────────────────────────────────────┐
│                   On-Premise Cluster                            │
│                                                                 │
│   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐       │
│   │    Node 1    │   │    Node 2    │   │    Node 3    │       │
│   │ Control Plane│   │    Worker    │   │  AI Worker   │       │
│   │              │   │              │   │  (Tainted)   │       │
│   │ - k3s server │   │ - k3s agent  │   │ - k3s agent  │       │
│   │ - Ingress    │   │ - MySQL      │   │ - FastAPI    │       │
│   │ - Spring Boot│   │ - MinIO      │   │ - HPA        │       │
│   │ - React      │   │ - Prometheus │   │              │       │
│   │ - ArgoCD     │   │ - Grafana    │   │              │       │
│   │              │   │ - GL Runner  │   │              │       │
│   └──────────────┘   └──────────────┘   └──────────────┘       │
└─────────────────────────────────────────────────────────────────┘
```

<br>

| 노드 | 역할 | 주요 워크로드 | 설계 의도 |
|------|------|---------------|-----------|
| **Node 1** (Control Plane) | 클러스터 관리 + 애플리케이션 | Ingress, React, Spring Boot, ArgoCD | API 트래픽 진입점 집중 |
| **Node 2** (Worker) | 스토리지 + 관측 + CI | MySQL, MinIO, Prometheus, Grafana, GitLab Runner | IO 집약 워크로드 분리 |
| **Node 3** (AI Worker) | AI 추론 전용 | FastAPI AI Serving (Taint 적용) | 추론 부하 완전 격리 |

<br>

### ▍Taint/Toleration 설계

Node 3에 AI 추론 전용 Taint를 적용하여 의도하지 않은 워크로드의 스케줄링을 방지한다.

```yaml
# Node 3 Taint 설정
kubectl taint nodes node3 role=ai-serving:NoSchedule

# FastAPI Deployment에 Toleration 및 NodeAffinity 설정
tolerations:
  - key: "role"
    operator: "Equal"
    value: "ai-serving"
    effect: "NoSchedule"

affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
        - matchExpressions:
            - key: role
              operator: In
              values:
                - ai-serving
```

<br>

</details>

<details>
<summary><h3>권장 하드웨어 사양</h3></summary>

<br>

| 항목 | Control Plane (Node 1) | Worker (Node 2) | AI Worker (Node 3) |
|------|------------------------|-----------------|---------------------|
| CPU | 4 Core 이상 | 4 Core 이상 | 4 Core 이상 |
| RAM | 8GB 이상 | 16GB 이상 | 8GB 이상 |
| 디스크 | 50GB SSD | 100GB SSD | 50GB SSD |
| 아키텍처 | ARM64 | ARM64 | ARM64 |
| OS | Ubuntu 22.04 LTS | Ubuntu 22.04 LTS | Ubuntu 22.04 LTS |

> ⚠️ 실습 환경에서는 Apple Silicon Mac에서 Multipass 또는 Lima 기반 VM으로 구성 가능하다.

<br>

</details>

---

## 3. 네트워크 설계

<details>
<summary><h3>네트워크 전체 구조</h3></summary>

<br>

```
[외부 사용자]
      │
      │ HTTPS (443)
      ▼
┌─────────────────────────────────────┐
│      Node 1 - Nginx Ingress         │
│      TLS Termination                │
│      (infra Namespace)              │
└──────────────┬──────────────────────┘
               │ HTTP (ClusterIP)
               ▼
┌──────────────────────────────────────┐
│       application Namespace          │
│  ┌──────────┐     ┌──────────────┐   │
│  │  React   │     │ Spring Boot  │   │
│  │(Frontend)│◄────│  (Backend)   │   │
│  └──────────┘     └──────┬───────┘   │
└─────────────────────────┼────────────┘
                           │ HTTP (ClusterIP)
                           ▼
┌──────────────────────────────────────┐
│       ai-serving Namespace           │
│  ┌────────────────────────────────┐  │
│  │  FastAPI (AI Serving)          │  │
│  │  + HPA (min:1, max:5)          │  │
│  └────────────────────────────────┘  │
└──────────────────────────────────────┘
                           │
          ┌────────────────┴────────────────┐
          │ HTTP (ClusterIP)                 │ TCP (3306 / 9000)
          ▼                                  ▼
┌─────────────────────────────────────────────────────┐
│                 storage Namespace                   │
│   ┌─────────────────┐   ┌─────────────────────┐    │
│   │      MySQL      │   │       MinIO          │    │
│   │  (Port 3306)    │   │  (Port 9000/9001)    │    │
│   └─────────────────┘   └─────────────────────┘    │
└─────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────┐
│              monitoring Namespace                │
│   ┌───────────────┐     ┌──────────────────┐    │
│   │  Prometheus   │────►│     Grafana       │    │
│   │  (Port 9090)  │     │  (Port 3000)      │    │
│   └───────────────┘     └──────────────────┘    │
└──────────────────────────────────────────────────┘
```

<br>

</details>

<details>
<summary><h3>CNI 설계 (Calico)</h3></summary>

<br>

Calico CNI를 채택하여 멀티노드 환경에서의 BGP 기반 네트워크 라우팅과 NetworkPolicy를 지원한다.

<br>

### ▍Pod CIDR 구성

| 항목 | 값 | 비고 |
|------|-----|------|
| Pod CIDR | `10.244.0.0/16` | Calico 기본 범위 |
| Service CIDR | `10.96.0.0/12` | k3s 기본 |
| Node CIDR (Node 1) | `10.244.0.0/24` | Control Plane |
| Node CIDR (Node 2) | `10.244.1.0/24` | Worker |
| Node CIDR (Node 3) | `10.244.2.0/24` | AI Worker |

<br>

### ▍Calico 설치

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.1/manifests/calico.yaml
```

<br>

### ▍BGP 피어링

Calico는 BGP를 사용하여 노드 간 Pod 라우팅을 처리한다.  
각 노드는 BGP 피어로 등록되어 Pod CIDR 정보를 교환한다.

```yaml
apiVersion: projectcalico.org/v3
kind: BGPPeer
metadata:
  name: node-peer
spec:
  peerIP: <Node_IP>
  asNumber: 64512
```

<br>

</details>

<details>
<summary><h3>Ingress 트래픽 흐름</h3></summary>

<br>

외부 트래픽은 Nginx Ingress Controller를 통해 진입하며, TLS Termination 후 내부 Service로 라우팅된다.

<br>

### ▍Ingress 라우팅 규칙

| Host / Path | 대상 Service | Namespace | 포트 |
|-------------|--------------|-----------|------|
| `/api/*` | spring-boot-service | application | 8080 |
| `/` | react-service | application | 80 |
| `/ws` | spring-boot-service (WebSocket) | application | 8080 |
| `/argocd/*` | argocd-server-service | gitops | 80 |
| `/grafana/*` | grafana-service | monitoring | 3000 |

<br>

### ▍TLS 구성

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: main-ingress
  namespace: infra
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/proxy-body-size: "50m"
spec:
  tls:
    - hosts:
        - wafer.local
      secretName: tls-secret
  rules:
    - host: wafer.local
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: spring-boot-service
                port:
                  number: 8080
```

> 현재는 Self-signed 인증서를 사용하며, 향후 Let's Encrypt 도입을 고려한다.

<br>

</details>

<details>
<summary><h3>NetworkPolicy 설계</h3></summary>

<br>

Zero-Trust 원칙에 따라 **기본 전체 차단 후 명시적 허용** 방식으로 Namespace 간 통신을 제어한다.

<br>

### ▍통신 허용 매트릭스

| 출발 (From) | 도착 (To) | 허용 포트 | 비고 |
|------------|-----------|-----------|------|
| `infra` | `application` | 8080, 80 | Ingress 라우팅 |
| `application` | `ai-serving` | 8000 | FastAPI 추론 요청 |
| `application` | `storage` (MySQL) | 3306 | DB 연결 |
| `application` | `storage` (MinIO) | 9000 | 이미지 업로드/조회 |
| `ai-serving` | `storage` (MinIO) | 9000 | 이미지 다운로드 (추론용) |
| `monitoring` | 모든 Namespace | 메트릭 포트 | Prometheus Scrape |
| `gitops` | 모든 Namespace | Kubernetes API | Argo CD Sync |
| **그 외** | **-** | **차단** | 기본 Deny |

<br>

### ▍NetworkPolicy 예시 — application → ai-serving 허용

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-backend-to-ai
  namespace: ai-serving
spec:
  podSelector:
    matchLabels:
      app: fastapi
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: application
          podSelector:
            matchLabels:
              app: spring-boot
      ports:
        - protocol: TCP
          port: 8000
```

<br>

### ▍기본 Deny 정책 (각 Namespace 적용)

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: ai-serving
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

<br>

</details>

---

## 4. Kubernetes 클러스터 설계

<details>
<summary><h3>k3s 클러스터 구성</h3></summary>

<br>

### ▍k3s 버전 및 기본 설정

| 항목 | 값 |
|------|----|
| 배포판 | k3s (Lightweight Kubernetes) |
| 버전 | v1.28.x 이상 권장 |
| Container Runtime | containerd (k3s 내장) |
| 기본 CNI | 비활성화 (Calico 사용) |
| 기본 Ingress | 비활성화 (Nginx Ingress 사용) |

<br>

### ▍클러스터 설치

```bash
# Control Plane (Node 1) - Calico 기본 CNI 비활성화
curl -sfL https://get.k3s.io | sh -s - \
  --flannel-backend=none \
  --disable-network-policy \
  --cluster-cidr=10.244.0.0/16

# 노드 토큰 확인
sudo cat /var/lib/rancher/k3s/server/node-token

# Worker Node 2, 3 조인
curl -sfL https://get.k3s.io | \
  K3S_URL=https://<CONTROL_PLANE_IP>:6443 \
  K3S_TOKEN=<NODE_TOKEN> sh -
```

<br>

### ▍Node Label 지정

```bash
# 역할별 Label 부여
kubectl label nodes node1 role=control-plane
kubectl label nodes node2 role=worker
kubectl label nodes node3 role=ai-serving

# Node 3 Taint (AI 전용 격리)
kubectl taint nodes node3 role=ai-serving:NoSchedule
```

<br>

</details>

<details>
<summary><h3>Nginx Ingress Controller 설치</h3></summary>

<br>

```bash
# Nginx Ingress Controller 설치
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml

# Node 1에 고정 배포 (NodeSelector)
kubectl patch deployment ingress-nginx-controller \
  -n ingress-nginx \
  --patch '{"spec":{"template":{"spec":{"nodeSelector":{"role":"control-plane"}}}}}'
```

<br>

</details>

<details>
<summary><h3>Probe 설계</h3></summary>

<br>

모든 서비스에 Liveness/Readiness/Startup Probe를 적용하여 자가 치유 및 무중단 롤링 배포를 보장한다.

<br>

### ▍Spring Boot Probe 설정 예시

```yaml
livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10
  failureThreshold: 3

readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  initialDelaySeconds: 15
  periodSeconds: 5
  failureThreshold: 3
```

<br>

### ▍FastAPI Probe 설정 예시

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8000
  initialDelaySeconds: 20
  periodSeconds: 10
  failureThreshold: 3

readinessProbe:
  httpGet:
    path: /health/ready
    port: 8000
  initialDelaySeconds: 10
  periodSeconds: 5
  failureThreshold: 3
```

<br>

### ▍Probe Endpoint 명세

| 서비스 | Liveness | Readiness | 비고 |
|--------|----------|-----------|------|
| Spring Boot | `/actuator/health/liveness` | `/actuator/health/readiness` | Spring Actuator |
| FastAPI | `/health` | `/health/ready` | 커스텀 구현 |
| React (Nginx) | `/` | `/` | HTTP 응답 확인 |

<br>

</details>

---

## 5. Namespace 설계

<details>
<summary><h3>Namespace 구조 및 역할</h3></summary>

<br>

워크로드 책임 분리, 보안 경계 설정, 리소스 격리를 위해 6개의 Namespace로 분리한다.

<br>

```
┌──────────────────────────────────────────────────────┐
│                  Kubernetes Cluster                  │
│                                                      │
│  ┌──────────┐  ┌──────────┐  ┌───────────────────┐  │
│  │  infra   │  │  gitops  │  │    application    │  │
│  │ (Ingress)│  │ (ArgoCD) │  │ (React+SpringBoot)│  │
│  └──────────┘  └──────────┘  └───────────────────┘  │
│                                                      │
│  ┌────────────────┐  ┌─────────┐  ┌─────────────┐   │
│  │  ai-serving    │  │ storage │  │  monitoring │   │
│  │ (FastAPI+HPA)  │  │(DB+Obj) │  │ (Prom+Graf) │   │
│  └────────────────┘  └─────────┘  └─────────────┘   │
└──────────────────────────────────────────────────────┘
```

<br>

| Namespace | 구성 요소 | 배포 노드 | 주요 역할 |
|-----------|-----------|-----------|-----------|
| `infra` | Nginx Ingress Controller | Node 1 | 외부 트래픽 진입점, TLS Termination |
| `gitops` | Argo CD | Node 1 | GitOps 선언형 배포 자동화 |
| `application` | React, Spring Boot | Node 1 | 사용자 요청 처리 계층 |
| `ai-serving` | FastAPI, HPA | Node 3 (전용) | AI 추론 전용 계층 |
| `storage` | MySQL, MinIO | Node 2 | 데이터 영속화 계층 |
| `monitoring` | Prometheus, Grafana | Node 2 | 관측 및 모니터링 |

<br>

</details>

<details>
<summary><h3>Namespace 생성 및 Label 설정</h3></summary>

<br>

```bash
kubectl create namespace infra
kubectl create namespace gitops
kubectl create namespace application
kubectl create namespace ai-serving
kubectl create namespace storage
kubectl create namespace monitoring

# Namespace Label 부여 (NetworkPolicy selector 용)
kubectl label namespace infra         kubernetes.io/metadata.name=infra
kubectl label namespace gitops        kubernetes.io/metadata.name=gitops
kubectl label namespace application   kubernetes.io/metadata.name=application
kubectl label namespace ai-serving    kubernetes.io/metadata.name=ai-serving
kubectl label namespace storage       kubernetes.io/metadata.name=storage
kubectl label namespace monitoring    kubernetes.io/metadata.name=monitoring
```

<br>

</details>

---

## 6. 스토리지 설계

<details>
<summary><h3>스토리지 구성 개요</h3></summary>

<br>

본 시스템은 두 가지 유형의 스토리지를 운영한다.

| 종류 | 기술 | 역할 | Namespace |
|------|------|------|-----------|
| 객체 스토리지 | MinIO | 웨이퍼 원본 이미지 저장/조회 | `storage` |
| 관계형 DB | MySQL | 추론 결과 및 메타데이터 영속화 | `storage` |

<br>

```
[Spring Boot] ──────────────────────────────────────────────►[MinIO]
     │                (이미지 업로드/URL 반환)                 │
     │                                                       │
     │◄── imageUrl ───────────────────────────────────────────┘
     │
     │────── imageUrl ─────►[FastAPI]
                                │
                                │ GET imageUrl (이미지 다운로드)
                                ▼
                             [MinIO]
                                │
                                │ 원본 이미지 반환
                                ▼
                           [CNN 모델 추론]
                                │
                                ▼
[Spring Boot]◄── prediction + confidence ──[FastAPI]
     │
     ▼
  [MySQL]
  (추론 결과 저장)
```

> **현재 상태 (리팩토링 전):** AWS S3 → MinIO 전환 작업 중  
> **리팩토링 전 코드**는 `S3Uploader.java`가 AWS SDK로 S3에 직접 업로드하는 구조이다.  
> **리팩토링 후** MinIO의 S3 호환 API를 활용하여 동일 코드 최소 변경으로 전환한다.

<br>

</details>

<details>
<summary><h3>MinIO 설계</h3></summary>

<br>

### ▍MinIO 역할

- 웨이퍼 이미지 원본 파일을 객체 단위로 저장
- S3 호환 API 제공 → Spring Boot SDK 코드 그대로 활용
- FastAPI에서 이미지 URL로 다운로드하여 추론 수행

<br>

### ▍버킷 구조

| 버킷명 | 용도 | 경로 패턴 |
|--------|------|-----------|
| `wafer-images` | 웨이퍼 원본 이미지 | `wafer/{YYYY}/{MM}/{DD}/{uuid}_{filename}` |

<br>

### ▍Helm 설치

```bash
helm repo add minio https://charts.min.io/
helm install minio minio/minio \
  --namespace storage \
  --set rootUser=minioadmin \
  --set rootPassword=minioadmin \
  --set persistence.storageClass=local-path \
  --set persistence.size=20Gi \
  --set service.type=ClusterIP
```

<br>

### ▍MinIO Endpoint 구성

| 항목 | 값 |
|------|----|
| API Endpoint | `http://minio.storage.svc.cluster.local:9000` |
| Console | `http://minio.storage.svc.cluster.local:9001` |
| 버킷 접근 정책 | 클러스터 내부 전용 (외부 노출 없음) |

<br>

### ▍S3Uploader → MinIO 전환 포인트

리팩토링 시 `S3Uploader.java`의 `getS3Client()` 메서드에 MinIO Endpoint를 지정하면 된다.

```java
// 리팩토링 후 S3Client 설정 (MinIO 호환)
return S3Client.builder()
    .region(Region.of("us-east-1"))         // MinIO는 region 값 임의 지정
    .endpointOverride(URI.create("http://minio.storage.svc.cluster.local:9000"))
    .credentialsProvider(
        StaticCredentialsProvider.create(
            AwsBasicCredentials.create(accessKey, secretKey)
        )
    )
    .build();
```

<br>

### ▍현재 코드 구조 (리팩토링 전)

```java
// 현재: AWS S3 Public URL 반환
String uploadedUrl = "https://" + bucket + ".s3." + region + ".amazonaws.com/" + key;

// 리팩토링 후: MinIO 내부 URL 반환
String uploadedUrl = "http://minio.storage.svc.cluster.local:9000/" + bucket + "/" + key;
```

<br>

</details>

<details>
<summary><h3>MySQL 설계</h3></summary>

<br>

### ▍MySQL 역할

- 추론 결과 (prediction, confidence) 및 이미지 메타데이터 영속화
- Spring Boot JPA를 통한 CRUD 처리

<br>

### ▍스키마 설계

```sql
CREATE TABLE wafer_image (
    id          BIGINT        AUTO_INCREMENT PRIMARY KEY,
    filename    VARCHAR(255)  NOT NULL,
    filepath    TEXT          NOT NULL,      -- MinIO Object URL
    prediction  VARCHAR(100),               -- 9-Class 결함 유형
    confidence  DOUBLE,                     -- 신뢰도 (0.0 ~ 1.0)
    created_at  DATETIME      NOT NULL
);
```

<br>

### ▍Helm 설치

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install mysql bitnami/mysql \
  --namespace storage \
  --set auth.rootPassword=rootpass \
  --set auth.database=waferdb \
  --set auth.username=waferuser \
  --set auth.password=waferpass \
  --set primary.persistence.storageClass=local-path \
  --set primary.persistence.size=10Gi
```

<br>

### ▍운영 범위 및 제약

| 항목 | 내용 |
|------|------|
| 운영 모드 | 단일 인스턴스 (PoC 범위) |
| HA 구성 | 미적용 (DR 범위 외) |
| 백업 | CronJob 기반 정기 덤프 → MinIO 저장 |
| 장애 대응 | Pod 재시작 + PVC 재마운트 |

<br>

### ▍백업 CronJob 예시

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: mysql-backup
  namespace: storage
spec:
  schedule: "0 2 * * *"    # 매일 새벽 2시
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: backup
              image: bitnami/mysql:latest
              command:
                - /bin/sh
                - -c
                - |
                  mysqldump -h mysql -u $MYSQL_USER -p$MYSQL_PASSWORD waferdb \
                  | gzip > /backup/waferdb-$(date +%Y%m%d).sql.gz
          restartPolicy: OnFailure
```

<br>

</details>

<details>
<summary><h3>PersistentVolume 설계</h3></summary>

<br>

k3s 기본 제공 `local-path-provisioner`를 사용하여 동적 PVC 프로비저닝을 처리한다.

<br>

| PVC 이름 | 사용 Pod | 크기 | StorageClass |
|----------|----------|------|--------------|
| mysql-pvc | MySQL | 10Gi | local-path |
| minio-pvc | MinIO | 20Gi | local-path |
| prometheus-pvc | Prometheus | 10Gi | local-path |
| grafana-pvc | Grafana | 5Gi | local-path |

<br>

> `local-path-provisioner`는 단일 노드 로컬 스토리지 기반이므로 노드 간 데이터 이동이 불가하다.  
> 노드 장애 시 해당 노드의 PV 데이터에 접근 불가 → 정기 백업 전략 필수

<br>

</details>

---

## 7. 보안 설계

<details>
<summary><h3>보안 설계 개요</h3></summary>

<br>

본 인프라는 Zero-Trust 원칙에 따라 4가지 보안 레이어를 적용한다.

```
┌────────────────────────────────────────────────┐
│              Security Layers                   │
│                                                │
│  Layer 1: TLS Termination (Ingress)            │
│  Layer 2: RBAC (ServiceAccount 최소 권한)       │
│  Layer 3: NetworkPolicy (Pod 간 통신 제어)      │
│  Layer 4: Sealed Secrets (암호화된 민감정보)    │
└────────────────────────────────────────────────┘
```

<br>

</details>

<details>
<summary><h3>Sealed Secrets 설계</h3></summary>

<br>

GitOps 환경에서 민감정보를 Git에 커밋하기 위해 Bitnami Sealed Secrets를 사용한다.  
공개키로 암호화된 SealedSecret 리소스는 Git에 안전하게 저장 가능하다.

<br>

### ▍관리 대상 Secret 목록

| Secret 이름 | 내용 | 사용 위치 |
|-------------|------|-----------|
| `mysql-credentials` | DB 접속 정보 | Spring Boot |
| `minio-credentials` | MinIO Access/Secret Key | Spring Boot, FastAPI |
| `argocd-github-token` | GitLab 인증 토큰 | Argo CD |
| `slack-webhook-url` | Slack 알림 URL | Spring Boot |
| `tls-secret` | TLS 인증서/키 | Ingress |

<br>

### ▍Sealed Secrets 사용법

```bash
# Sealed Secrets Controller 설치
kubectl apply -f https://github.com/bitnami-labs/sealed-secrets/releases/download/v0.24.0/controller.yaml

# Secret 생성 및 암호화
kubectl create secret generic mysql-credentials \
  --from-literal=username=waferuser \
  --from-literal=password=waferpass \
  --dry-run=client -o yaml | \
  kubeseal --format yaml > sealed-mysql-credentials.yaml

# Git에 커밋 후 ArgoCD가 자동 배포
git add sealed-mysql-credentials.yaml && git commit -m "Add sealed mysql credentials"
```

<br>

</details>

<details>
<summary><h3>RBAC 설계</h3></summary>

<br>

각 서비스는 전용 ServiceAccount를 사용하며, 최소 권한 원칙에 따라 Role을 부여한다.

<br>

### ▍ServiceAccount 구성

| ServiceAccount | Namespace | 부여 권한 | 비고 |
|----------------|-----------|-----------|------|
| `spring-boot-sa` | application | Pods 읽기, ConfigMap 읽기 | 최소 권한 |
| `fastapi-sa` | ai-serving | 없음 (인프라 API 접근 불필요) | 격리 |
| `argocd-sa` | gitops | 모든 Namespace 배포 권한 | GitOps 전용 |
| `prometheus-sa` | monitoring | 모든 Namespace 메트릭 읽기 | Scrape 전용 |

<br>

### ▍RBAC 예시 — Spring Boot ServiceAccount

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: spring-boot-sa
  namespace: application
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: spring-boot-role
  namespace: application
rules:
  - apiGroups: [""]
    resources: ["pods", "configmaps"]
    verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: spring-boot-rolebinding
  namespace: application
subjects:
  - kind: ServiceAccount
    name: spring-boot-sa
roleRef:
  kind: Role
  name: spring-boot-role
  apiGroup: rbac.authorization.k8s.io
```

<br>

</details>

<details>
<summary><h3>TLS 설계</h3></summary>

<br>

| 구간 | 암호화 방식 | 비고 |
|------|------------|------|
| 외부 → Ingress | TLS 1.2+ (Self-signed) | 향후 Let's Encrypt 전환 예정 |
| Ingress → Service | HTTP (ClusterIP) | 클러스터 내부 통신 |
| Pod 간 통신 | HTTP (ClusterIP) | NetworkPolicy로 접근 제어 |

<br>

### ▍Self-signed 인증서 생성

```bash
# Self-signed 인증서 생성
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=wafer.local/O=wafer"

# Kubernetes Secret으로 등록
kubectl create secret tls tls-secret \
  --key tls.key \
  --cert tls.crt \
  -n infra
```

<br>

</details>

---

## 8. 고가용성 및 장애 내성 설계

<details>
<summary><h3>HA 구성 개요</h3></summary>

<br>

| 계층 | HA 방식 | 비고 |
|------|---------|------|
| Ingress | Deployment (replica ≥ 1) | Node 1 고정 |
| Spring Boot | Multi-Replica (replica ≥ 2) | 롤링 배포 |
| FastAPI | HPA (min 1 / max 5) | AI Worker Node 전용 |
| React (Nginx) | Deployment (replica ≥ 1) | 정적 파일 서빙 |
| MySQL | 단일 인스턴스 (PoC 범위) | PVC 영속화 |
| MinIO | 단일 인스턴스 (PoC 범위) | PVC 영속화 |

<br>

> 서비스 계층(FastAPI/Spring Boot)은 HA 구성으로 운영하며, DB는 PoC 범위에서 단일 인스턴스로 운영한다.

<br>

</details>

<details>
<summary><h3>HPA 설계 (FastAPI)</h3></summary>

<br>

FastAPI AI Serving Pod는 CPU 사용량 기반으로 자동 확장된다.

<br>

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: fastapi-hpa
  namespace: ai-serving
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: fastapi
  minReplicas: 1
  maxReplicas: 5
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

<br>

### ▍HPA 동작 조건

| 조건 | 동작 |
|------|------|
| CPU 사용률 > 70% | Scale Out (최대 5 Pod) |
| CPU 사용률 < 50% (안정 유지) | Scale In (최소 1 Pod) |
| Pod 장애 (CrashLoop) | 자동 재시작 + CB Open |

<br>

</details>

<details>
<summary><h3>Circuit Breaker 설계 (Resilience4j)</h3></summary>

<br>

Spring Boot에서 FastAPI 추론 요청 시 Resilience4j를 통해 장애 전파를 차단한다.

<br>

### ▍Circuit Breaker 동작 흐름

```
Spring Boot → FastAPI 호출
                │
      ┌─────────┴─────────┐
      │                   │
   정상 응답           오류/타임아웃
      │                   │
  결과 반환        실패 횟수 누적
                          │
              실패율 >= 50% (임계치 초과)
                          │
                   CB OPEN 전환
                          │
               Fallback 응답 반환
               ("AI 서버 점검 중")
                          │
              일정 시간 후 HALF-OPEN
                          │
              테스트 요청 성공 → CLOSED
```

<br>

### ▍Resilience4j 설정 (application.yml)

```yaml
resilience4j:
  circuitbreaker:
    instances:
      aiService:
        slidingWindowSize: 10
        minimumNumberOfCalls: 5
        failureRateThreshold: 50
        waitDurationInOpenState: 30s
        permittedNumberOfCallsInHalfOpenState: 3
  retry:
    instances:
      aiService:
        maxAttempts: 3
        waitDuration: 1s
  timelimiter:
    instances:
      aiService:
        timeoutDuration: 5s
```

<br>

### ▍Fallback 처리

```java
// AiAnalysisService.java - CB 적용 후 구조
@CircuitBreaker(name = "aiService", fallbackMethod = "analyzeFallback")
@Retry(name = "aiService")
@TimeLimiter(name = "aiService")
public AiPredictionResponse analyze(String imageUrl) {
    // FastAPI 호출 로직
}

public AiPredictionResponse analyzeFallback(String imageUrl, Exception e) {
    log.warn("AI 서버 장애로 Fallback 응답 반환: {}", e.getMessage());
    return AiPredictionResponse.fallback(); // 기본 응답 반환
}
```

<br>

</details>

<details>
<summary><h3>롤링 배포 전략</h3></summary>

<br>

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1          # 최대 1개 추가 Pod 허용
    maxUnavailable: 0    # 다운타임 없이 배포
```

<br>

</details>

---

## 9. GitOps CI/CD 파이프라인 설계

<details>
<summary><h3>전체 파이프라인 흐름</h3></summary>

<br>

```
개발자 Git Push
      │
      ▼
┌─────────────────────────────┐
│      GitLab CI              │
│  1. 코드 빌드 & 테스트       │
│  2. Docker 이미지 빌드       │
│  3. GitLab Registry Push    │
│  4. Helm values 이미지 태그 │
│     자동 업데이트           │
└──────────────┬──────────────┘
               │ values.yaml 변경 Push
               ▼
┌─────────────────────────────┐
│      Argo CD                │
│  Git 변경 감지 (Auto Sync)  │
│      │                      │
│      ▼                      │
│  Helm Chart 렌더링          │
│      │                      │
│      ▼                      │
│  Kubernetes 배포 적용       │
│  (Rolling Update)           │
└─────────────────────────────┘
```

<br>

</details>

<details>
<summary><h3>GitLab CI 파이프라인 설계</h3></summary>

<br>

### ▍`.gitlab-ci.yml` 구조

```yaml
stages:
  - test
  - build
  - deploy

variables:
  REGISTRY: registry.gitlab.com/<group>/<project>
  IMAGE_TAG: $CI_COMMIT_SHORT_SHA

# ─── Stage 1: 테스트 ─────────────────────────────────
test:backend:
  stage: test
  image: gradle:8-jdk17-alpine
  script:
    - ./gradlew test
  only:
    - main
    - develop

test:ai:
  stage: test
  image: python:3.11-slim
  script:
    - pip install -r requirements.txt
    - pytest tests/
  only:
    - main

# ─── Stage 2: 빌드 ───────────────────────────────────
build:backend:
  stage: build
  image: docker:24
  services:
    - docker:dind
  script:
    - docker build --platform linux/arm64 -t $REGISTRY/backend:$IMAGE_TAG ./backend
    - docker push $REGISTRY/backend:$IMAGE_TAG
  only:
    - main

build:ai:
  stage: build
  image: docker:24
  services:
    - docker:dind
  script:
    - docker build --platform linux/arm64 -t $REGISTRY/ai-serving:$IMAGE_TAG ./ai
    - docker push $REGISTRY/ai-serving:$IMAGE_TAG
  only:
    - main

# ─── Stage 3: 배포 트리거 (Helm values 업데이트) ────────
deploy:update-helm:
  stage: deploy
  image: alpine/git
  script:
    - git clone https://oauth2:$GITLAB_TOKEN@gitlab.com/<group>/helm-values.git
    - cd helm-values
    - sed -i "s|tag:.*|tag: $IMAGE_TAG|g" values/production.yaml
    - git commit -am "chore: update image tag to $IMAGE_TAG [skip ci]"
    - git push
  only:
    - main
```

<br>

</details>

<details>
<summary><h3>Argo CD 설계</h3></summary>

<br>

### ▍Argo CD 설치

```bash
kubectl create namespace gitops
kubectl apply -n gitops \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# 초기 비밀번호 확인
kubectl -n gitops get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d
```

<br>

### ▍Application 등록 예시

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: wafer-backend
  namespace: gitops
spec:
  project: default
  source:
    repoURL: https://gitlab.com/<group>/helm-values.git
    targetRevision: HEAD
    path: charts/backend
    helm:
      valueFiles:
        - values/production.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: application
  syncPolicy:
    automated:
      prune: true       # 삭제된 리소스 자동 제거
      selfHeal: true    # 수동 변경 감지 시 자동 복구
    syncOptions:
      - CreateNamespace=true
```

<br>

### ▍Argo CD 운영 Namespace

| App 이름 | Source Path | 대상 Namespace |
|----------|-------------|----------------|
| `wafer-backend` | `charts/backend` | application |
| `wafer-frontend` | `charts/frontend` | application |
| `wafer-ai-serving` | `charts/ai-serving` | ai-serving |
| `wafer-storage` | `charts/storage` | storage |
| `wafer-monitoring` | `charts/monitoring` | monitoring |

<br>

</details>

<details>
<summary><h3>Helm Chart 구조 설계</h3></summary>

<br>

```
helm-values/
├── charts/
│   ├── backend/
│   │   ├── Chart.yaml
│   │   ├── templates/
│   │   │   ├── deployment.yaml
│   │   │   ├── service.yaml
│   │   │   ├── hpa.yaml
│   │   │   └── configmap.yaml
│   │   └── values.yaml        ← 기본값
│   ├── ai-serving/
│   │   ├── Chart.yaml
│   │   ├── templates/
│   │   └── values.yaml
│   └── storage/
│       ├── Chart.yaml
│       ├── templates/
│       └── values.yaml
└── values/
    └── production.yaml        ← CI에서 이미지 태그 자동 업데이트
```

<br>

### ▍values/production.yaml 예시

```yaml
backend:
  image:
    repository: registry.gitlab.com/<group>/wafer/backend
    tag: "abc1234"   # CI에서 자동 업데이트

aiServing:
  image:
    repository: registry.gitlab.com/<group>/wafer/ai-serving
    tag: "abc1234"

replicaCount:
  backend: 2
  aiServing: 1
```

<br>

</details>

---

## 10. 관측 가능성 설계

<details>
<summary><h3>모니터링 스택 구성</h3></summary>

<br>

```
┌─────────────────────────────────────────────────────────────────┐
│                    monitoring Namespace                         │
│                                                                 │
│  ┌──────────────────────────────┐                               │
│  │         Prometheus           │                               │
│  │  - 모든 Namespace 메트릭 수집 │◄── /metrics (각 서비스)       │
│  │  - 15s 주기 Scrape            │                               │
│  │  - 30일 보존 (PVC)            │                               │
│  └──────────────┬───────────────┘                               │
│                 │ DataSource                                     │
│                 ▼                                               │
│  ┌──────────────────────────────┐                               │
│  │          Grafana             │                               │
│  │  - 실시간 대시보드            │                               │
│  │  - Node/Pod/서비스 지표       │                               │
│  │  - Slack 알림 연동            │                               │
│  └──────────────────────────────┘                               │
└─────────────────────────────────────────────────────────────────┘
```

<br>

</details>

<details>
<summary><h3>Prometheus 설계</h3></summary>

<br>

### ▍Helm 설치

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.storageClassName=local-path \
  --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.resources.requests.storage=10Gi
```

<br>

### ▍수집 대상 (ServiceMonitor)

| 서비스 | 메트릭 경로 | 포트 |
|--------|------------|------|
| Spring Boot | `/actuator/prometheus` | 8080 |
| FastAPI | `/metrics` | 8000 |
| MySQL (Exporter) | `/metrics` | 9104 |
| MinIO | `/minio/v2/metrics/cluster` | 9000 |
| Node Exporter | `/metrics` | 9100 |
| kube-state-metrics | `/metrics` | 8080 |

<br>

### ▍주요 모니터링 지표

| 카테고리 | 지표 | PromQL 예시 |
|----------|------|-------------|
| 추론 요청 | 초당 요청 수 | `rate(http_requests_total{job="fastapi"}[1m])` |
| 추론 지연 | 평균 응답 시간 | `histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))` |
| Circuit Breaker | CB 상태 | `resilience4j_circuitbreaker_state{name="aiService"}` |
| HPA | 현재 레플리카 | `kube_horizontalpodautoscaler_status_current_replicas` |
| Pod 상태 | CrashLoop 감지 | `kube_pod_container_status_restarts_total > 5` |
| 스토리지 | MinIO 가용 용량 | `minio_cluster_disk_free_bytes` |

<br>

</details>

<details>
<summary><h3>Grafana 대시보드 설계</h3></summary>

<br>

### ▍Helm 설치

```bash
helm install grafana prometheus-community/grafana \
  --namespace monitoring \
  --set persistence.enabled=true \
  --set persistence.storageClassName=local-path \
  --set persistence.size=5Gi \
  --set adminPassword=grafanapass
```

<br>

### ▍대시보드 구성

| 대시보드 ID | 이름 | 목적 |
|------------|------|------|
| `kubernetes-cluster` | Cluster Overview | 노드/Pod 전체 현황 |
| `ai-serving` | AI Serving Metrics | 추론 요청/지연/CB 상태 |
| `spring-boot` | Backend Metrics | API 성능, JVM 지표 |
| `storage` | Storage Dashboard | MySQL/MinIO 상태 |

<br>

### ▍Alerting (Slack 연동)

```yaml
# grafana-alerting.yaml
apiVersion: 1
contactPoints:
  - orgId: 1
    name: slack-alerts
    receivers:
      - uid: slack-uid
        type: slack
        settings:
          url: <SLACK_WEBHOOK_URL>
          title: "[Wafer Infra] 알림"
          text: "{{ .Message }}"
```

<br>

### ▍주요 Alert 규칙

| Alert 이름 | 조건 | 심각도 |
|------------|------|--------|
| `PodCrashLoop` | Pod 재시작 5회 초과 | Critical |
| `CircuitBreakerOpen` | CB 상태 = OPEN | Warning |
| `HighInferenceLatency` | p95 지연 > 1s | Warning |
| `LowDiskSpace` | 디스크 사용률 > 80% | Warning |
| `HPAMaxReplica` | HPA 최대 레플리카 도달 | Info |

<br>

</details>

---

## 11. 리소스 할당 설계

<details>
<summary><h3>Pod 리소스 요청/제한</h3></summary>

<br>

ARM64 환경의 리소스 제약을 고려하여 각 Pod의 requests/limits를 설정한다.

<br>

| 서비스 | CPU Request | CPU Limit | Memory Request | Memory Limit |
|--------|-------------|-----------|----------------|--------------|
| Spring Boot | 250m | 1000m | 512Mi | 1Gi |
| FastAPI (AI Serving) | 500m | 2000m | 512Mi | 2Gi |
| React (Nginx) | 50m | 200m | 64Mi | 256Mi |
| MySQL | 250m | 1000m | 512Mi | 1Gi |
| MinIO | 250m | 500m | 256Mi | 512Mi |
| Prometheus | 250m | 500m | 512Mi | 1Gi |
| Grafana | 100m | 500m | 256Mi | 512Mi |
| Argo CD | 250m | 500m | 256Mi | 512Mi |

<br>

### ▍Deployment 리소스 예시 (FastAPI)

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "512Mi"
  limits:
    cpu: "2000m"
    memory: "2Gi"
```

<br>

</details>

<details>
<summary><h3>LimitRange 설계</h3></summary>

<br>

Namespace 단위로 LimitRange를 설정하여 리소스 남용을 방지한다.

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limit
  namespace: ai-serving
spec:
  limits:
    - type: Container
      default:
        cpu: "1000m"
        memory: "1Gi"
      defaultRequest:
        cpu: "500m"
        memory: "512Mi"
      max:
        cpu: "2000m"
        memory: "2Gi"
```

<br>

</details>


<br>

