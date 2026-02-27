
**외부 노출 최소화**와 내부 통신 최소 허용(Zero Trust)을 목표로 합니다.

---


<details>
<summary><h3>1. 트래픽 경로 (외부->내부)</h3></summary>

### ▍Ingress 라우팅 규칙

- 외부 진입은 `infra`의 NGINX Ingress 단일화
- 내부 서비스는 전부 `ClusterIP`로 고정(직접 외부 노출 금지)

<br>

| Path | Route | Namespace | Service:Port |
|---|---|---|---|
| `/` | React Dashboard | `application` | `web-frontend:80` |
| `/api` | Spring Boot API | `application` | `api-orchestrator:8080` |
| `/ws` | WebSocket | `application` | `api-orchestrator:8080` |

</details>

<br>


<details>
<summary><h3>2. 내부 통신 흐름(허용 목록)</h3></summary>

- `application` → `ai-serving` : 8000 (Spring → FastAPI)
- `application` → `storage/mysql` : 3306
- `application` → `storage/minio` : 9000
- `monitoring` → (각 서비스 metrics 포트) : 9090/9100/actuator 등
- 모든 Namespace → `kube-dns` : 53 (DNS)

</details>


<br>




<details>
<summary><h3>3. NetworkPolicy 설계</h3></summary>

1) `ai-serving`, `storage`에 **Default Deny** 적용  
2) `application`에서 필요한 목적지로만 **Allow** 규칙 추가  
3) `monitoring`의 scrape 목적 **Allow** 규칙 추가  
4) DNS 허용 규칙 추가

</details>


<br>


<details>
<summary><h3>4. YAML 파일</h3></summary>

### ▍ai-serving: default-deny

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: ai-serving
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```





### ▍application → ai-serving 허용


```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-from-application
  namespace: ai-serving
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
          kubernetes.io/metadata.name: application
    ports:
    - protocol: TCP
      port: 8000
```


### ▍application: allow-to-ai-serving (Egress)

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-to-ai-serving
  namespace: application
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: api-orchestrator
  policyTypes:
  - Egress
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: ai-serving
      podSelector:
        matchLabels:
          app.kubernetes.io/name: ai-serving
    ports:
    - protocol: TCP
      port: 8000
```



### ▍application → storage 허용(MySQL/MinIO)


```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-to-storage
  namespace: application
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: api-orchestrator
  policyTypes:
  - Egress
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: storage
    ports:
    - protocol: TCP
      port: 3306   # mysql
    - protocol: TCP
      port: 9000   # minio s3
```





</details>

<br>

<details>
<summary><h3>5. DNS 허용</h3></summary>



- kube-system의 CoreDNS로 53/UDP,TCP 허용
- (운영 편의) 공통 템플릿으로 Helm에 포함 권장

</details>


<br>