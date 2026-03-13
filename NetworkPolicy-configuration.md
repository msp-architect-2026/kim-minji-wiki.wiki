
네임스페이스 간 접근 제어를 위해 Calico NetworkPolicy를 적용했다.  
`kim-minji-infra/network-policy/` Helm chart로 ArgoCD GitOps 방식으로 관리한다.



<details>
<summary><h3>1. 개요</h3></summary>

기본적으로 Kubernetes는 모든 Pod 간 통신을 허용한다.  
서비스 성격별로 네임스페이스를 분리했지만, CNI 레벨에서 접근 제어를 걸지 않으면 네임스페이스 분리는 논리적 구분에 불과하다.  
Calico NetworkPolicy를 적용해 허용된 출처에서만 각 서비스에 접근할 수 있도록 인바운드 트래픽을 제한했다.

### 정책 범위

| 네임스페이스 | 대상 | 허용 인바운드 |
|---|---|---|
| application | frontend | ingress-nginx |
| application | backend | ingress-nginx, frontend, monitoring(Prometheus) |
| ai-serving | ai-serving | ingress-nginx, backend, monitoring(Prometheus) |
| storage | mysql | backend, storage(백업 CronJob) |
| storage | minio | backend, ai-serving, storage(백업 CronJob) |

### GitOps 관리

- 레포지토리: `kim-minji-infra/network-policy/`
- ArgoCD Application: `network-policy`
- syncPolicy: `prune: true`, `selfHeal: true`

</details>

---

<details>
<summary><h3>2. 정책 상세</h3></summary>

### frontend-netpol (application 네임스페이스)

외부 트래픽은 반드시 Ingress를 통해서만 들어오도록 제한한다.  
ingress-nginx 네임스페이스에서 오는 트래픽만 허용한다.

```yaml
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: frontend
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: ingress-nginx
```

---

### backend-netpol (application 네임스페이스)

Ingress 트래픽 외에 frontend Pod와 Prometheus 스크레이핑을 허용한다.

```yaml
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: backend
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: ingress-nginx
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: application
      podSelector:
        matchLabels:
          app.kubernetes.io/name: frontend
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: monitoring
```

---

### ai-serving-netpol (ai-serving 네임스페이스)

backend Pod에서 AI 추론 요청을 받고, Prometheus 메트릭 수집도 허용한다.

```yaml
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: ai-serving
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: ingress-nginx
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: application
      podSelector:
        matchLabels:
          app.kubernetes.io/name: backend
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: monitoring
```

---

### mysql-netpol (storage 네임스페이스)

backend Pod와 storage 네임스페이스(백업 CronJob)에서만 접근을 허용한다.  
`namespaceSelector`만 지정한 storage 규칙은 백업 CronJob Pod가 별도 `podSelector` 없이 동적으로 생성되기 때문이다.

```yaml
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: mysql
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: application
      podSelector:
        matchLabels:
          app.kubernetes.io/name: backend
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: storage
```

---

### minio-netpol (storage 네임스페이스)

backend, ai-serving, 백업 CronJob(storage 네임스페이스)에서 접근을 허용한다.  
ai-serving은 모델 파일 다운로드(`wafer-model` 버킷), backend는 이미지 업로드(`wafer-images` 버킷) 용도로 접근한다.

```yaml
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: minio
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: application
      podSelector:
        matchLabels:
          app.kubernetes.io/name: backend
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: ai-serving
      podSelector:
        matchLabels:
          app.kubernetes.io/name: ai-serving
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: storage
```

</details>

---

<details>
<summary><h3>3. 트래픽 흐름 요약</h3></summary>

```
외부 클라이언트
└─ Nginx Ingress (ingress-nginx)
   ├─ frontend (application)
   │   └─ ← ingress-nginx 만 허용
   ├─ backend (application)
   │   ├─ ← ingress-nginx
   │   ├─ ← frontend (application)
   │   └─ ← monitoring (Prometheus 스크레이핑)
   └─ ai-serving (ai-serving)
       ├─ ← ingress-nginx
       ├─ ← backend (application)
       └─ ← monitoring (Prometheus 스크레이핑)

storage
├─ mysql
│   ├─ ← backend (application)
│   └─ ← storage (백업 CronJob)
└─ minio
    ├─ ← backend (application)
    ├─ ← ai-serving (ai-serving)
    └─ ← storage (백업 CronJob)
```

</details>

---

<details>
<summary><h3>4. 검증</h3></summary>

### 적용된 정책 목록 확인

```bash
kubectl get networkpolicy -A
```

기대 결과

```
NAMESPACE     NAME                 POD-SELECTOR                        AGE
ai-serving    ai-serving-netpol    app.kubernetes.io/name=ai-serving   37h
application   backend-netpol       app.kubernetes.io/name=backend      37h
application   frontend-netpol      app.kubernetes.io/name=frontend     37h
storage       minio-netpol         app.kubernetes.io/name=minio        37h
storage       mysql-netpol         app.kubernetes.io/name=mysql        37h
```

> ArgoCD가 설치 시 기본 생성하는 `default` 네임스페이스의 argocd-* 정책은 Helm chart 관리 범위 외다.

---

### 정책 상세 확인

```bash
kubectl get networkpolicy -n ai-serving ai-serving-netpol -o yaml
kubectl get networkpolicy -n application backend-netpol -o yaml
kubectl get networkpolicy -n application frontend-netpol -o yaml
kubectl get networkpolicy -n storage minio-netpol -o yaml
kubectl get networkpolicy -n storage mysql-netpol -o yaml
```

</details>

---

<details>
<summary><h3>5. 설계 결정 근거</h3></summary>

### ① Ingress 전용 정책 (frontend)

frontend는 React SPA로 외부 공개 서비스다. backend API를 직접 호출하지 않고 브라우저를 통해 api.wafer.local로 별도 요청을 보내는 구조라 frontend → backend 인바운드 규칙은 불필요하다.

### ② namespaceSelector + podSelector 조합

단순히 `namespaceSelector`만 쓰면 해당 네임스페이스의 모든 Pod가 접근 가능해진다.  
`namespaceSelector + podSelector`를 AND 조건으로 묶어 특정 네임스페이스의 특정 Pod만 허용했다.  
예를 들어 application 네임스페이스에 frontend와 backend가 같이 있어도, mysql은 backend Pod에서만 접근 가능하다.

### ③ storage 네임스페이스 전체 허용 (백업 CronJob)

백업 CronJob은 Job으로 동적 생성되어 Pod 이름이 매번 바뀐다.  
고정된 `podSelector`를 걸 수 없어서 storage 네임스페이스 전체를 허용했다.  
mysql과 minio가 같은 storage 네임스페이스에 있어 서로 접근 가능하지만, 실제로 mysql↔minio 간 직접 통신은 없으므로 운영상 문제없다.

### ④ Egress 정책 미적용

Ingress만 제한하고 Egress는 열어뒀다.  
각 서비스가 외부로 나가는 트래픽(DNS 조회, MinIO 다운로드 등)을 일일이 허용 규칙으로 관리하면 운영 복잡도가 높아진다.  
인바운드 접근 제어만으로도 불필요한 서비스 간 접근 차단이라는 핵심 목표는 달성할 수 있다.

</details>



<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [Kubernetes 클러스터 구축](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Kubernetes-Cluster-Provisioning) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [GitLab CI/CD 구축](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/CI-CD-Pipeline-Integration-with-GitLab) |
