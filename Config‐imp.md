

## 1. 설정 구조 개요

<details>
<summary><h3>전체 설정 파일 구조</h3></summary>

<br>

```
project-root/
├── backend/
│   ├── src/main/resources/
│   │   ├── application.yml          ← 공통 설정 (base)
│   │   ├── application-local.yml    ← 로컬 개발 환경
│   │   └── application-prod.yml     ← 운영(k8s) 환경
│   ├── src/main/java/.../config/
│   │   ├── CorsConfig.java          ← CORS 허용 설정
│   │   ├── RestTemplateConfig.java  ← HTTP 클라이언트 Bean
│   │   └── MinioConfig.java         ← S3Client Bean (리팩토링 후)
│   └── .env                         ← 로컬 민감정보 (gitignore)
│
├── ai-server/
│   ├── app.py                       ← FastAPI 진입점
│   ├── predict.py                   ← 모델 로드 및 추론
│   └── .env                         ← 로컬 민감정보 (gitignore)
│
├── k8s/
│   ├── configmap/
│   │   ├── minio-config.yaml        ← 비민감 MinIO 설정 (Git 포함 가능)
│   │   ├── mysql-config.yaml        ← 비민감 DB 설정 (Git 포함 가능)
│   │   └── backend-config.yaml      ← 비민감 공통 설정 (Git 포함 가능)
│   └── sealed-secrets/              ← Sealed Secrets (Git 포함 가능 — 암호화됨)
│       ├── sealed-minio-credentials.yaml
│       └── sealed-mysql-credentials.yaml
│
├── helm/
│   ├── backend/values.yaml
│   └── ai-server/values.yaml
│
├── .env.example                     ← 키 목록만 포함 (Git 포함 가능)
└── .gitignore                       ← **/.env 반드시 포함
```

<br>

### ▍설정 우선순위

| 우선순위 | 소스 | 설명 |
|----------|------|------|
| 1 (최고) | 환경 변수 (k8s Secret/ConfigMap) | 운영 환경에서 Pod에 주입 |
| 2 | `application-{profile}.yml` | 프로파일별 설정 |
| 3 | `application.yml` | 공통 기본값 |
| 4 (최저) | 코드 내 기본값 (`${KEY:default}`) | 폴백 |

<br>

### ▍보안 원칙

| 원칙 | 구현 방법 |
|------|-----------|
| Secret 평문 Git 저장 금지 | 로컬: `.gitignore` / K8s: Secret 오브젝트 / Helm: `existingSecret` 참조 |
| 환경별 분리 | 로컬 `.env` / Docker `env_file` / K8s ConfigMap+Secret / Helm values |
| 비민감/민감 분리 | endpoint·bucket·region → ConfigMap \| access·secret key → Secret |
| GitOps 원칙 | `values.yaml`에 구조만 정의, 실제 Secret은 사전 생성 후 참조 |

<br>

</details>

---

## 2. MinIO 접속정보 설계

<details>
<summary><h3>필수 접속 파라미터 정의</h3></summary>

<br>

MinIO는 AWS S3 호환 API를 제공하므로 기존 S3 SDK를 그대로 사용할 수 있다.  
단, **endpoint를 MinIO 주소로 교체**하고 **path-style 접근 방식을 활성화**해야 한다.

<br>

| 파라미터 Key | 예시 값 | 설명 | 관리 방식 |
|------------|---------|------|-----------|
| `MINIO_ENDPOINT` | `http://minio-svc:9000` | MinIO 서버 주소 (K8s 내부: 서비스명 사용) | ConfigMap |
| `MINIO_ACCESS_KEY` | `minio-access-key` | MinIO 액세스 키 (S3의 Access Key ID에 대응) | **Secret 필수** |
| `MINIO_SECRET_KEY` | `minio-secret-key` | MinIO 시크릿 키 (S3의 Secret Access Key에 대응) | **Secret 필수** |
| `MINIO_REGION` | `us-east-1` | 리전 (MinIO는 실제 리전 무관, SDK 호환용 더미값) | ConfigMap |
| `MINIO_USE_SSL` | `false` | SSL/TLS 사용 여부 (온프레미스 내부망 false, 외부 노출 시 true) | ConfigMap |
| `MINIO_BUCKET_RAW` | `wafer-raw` | 업로드된 원본 웨이퍼 이미지 버킷명 (prefix: `raw/`) | ConfigMap |
| `MINIO_BUCKET_INFERENCE` | `wafer-inference` | AI 추론 결과 저장 버킷명 (prefix: `inference/`) | ConfigMap |
| `MINIO_BUCKET_ARCHIVE` | `wafer-archive` | 장기 보관 아카이브 버킷명 (prefix: `archive/`) | ConfigMap |
| `MINIO_PATH_STYLE` | `true` | Path-style URL 강제 사용 (**MinIO 필수**, virtual-host style 사용 불가) | ConfigMap |

<br>

> 🔐 `MINIO_ACCESS_KEY`와 `MINIO_SECRET_KEY`는 절대 Git에 평문 저장하지 않는다.  
> 로컬은 `.env` 파일(gitignore), Docker는 `env_file`, K8s는 Secret 오브젝트로 분리 관리한다.

<br>

</details>

<details>
<summary><h3>환경별 MinIO Endpoint URL</h3></summary>

<br>

| 환경 | Endpoint URL | 비고 |
|------|-------------|------|
| 로컬 | `http://localhost:9000` | MinIO를 로컬에서 직접 실행 |
| Docker Compose | `http://minio:9000` | 서비스명으로 내부 통신 |
| K8s 클러스터 내부 | `http://minio-svc.storage.svc.cluster.local:9000` | 완전한 FQDN 형태 (권장) |
| K8s 동일 NS | `http://minio-svc:9000` | 같은 네임스페이스 내 단축 |
| 외부 접근 (Ingress) | `https://minio.wafer.local` | Ingress + TLS, `MINIO_USE_SSL=true` 필수 |

<br>

</details>

<details>
<summary><h3>로컬 개발 환경 (.env 파일)</h3></summary>

<br>

### ▍디렉토리 구조

```
project-root/
├── ai-server/
│   └── .env            # AI 서버용 환경변수
├── backend/
│   └── .env            # 백엔드(Spring Boot)용 환경변수
└── .gitignore          # **/.env 반드시 포함
```

<br>

### ▍ai-server/.env

```bash
# MinIO 접속 정보 (AI 서버 - FastAPI)
MINIO_ENDPOINT=http://localhost:9000
MINIO_ACCESS_KEY=local-dev-access-key
MINIO_SECRET_KEY=local-dev-secret-key
MINIO_REGION=us-east-1
MINIO_USE_SSL=false
MINIO_PATH_STYLE=true
MINIO_BUCKET_RAW=wafer-raw
MINIO_BUCKET_INFERENCE=wafer-inference
MINIO_BUCKET_ARCHIVE=wafer-archive
```

<br>

### ▍backend/.env

```bash
# MinIO 접속 정보 (백엔드 - Spring Boot)
MINIO_ENDPOINT=http://localhost:9000
MINIO_ACCESS_KEY=local-dev-access-key
MINIO_SECRET_KEY=local-dev-secret-key
MINIO_REGION=us-east-1
MINIO_USE_SSL=false
MINIO_PATH_STYLE=true
MINIO_BUCKET_RAW=wafer-raw
MINIO_BUCKET_INFERENCE=wafer-inference
MINIO_BUCKET_ARCHIVE=wafer-archive

# DB 접속 정보
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_DATABASE=wafer_defect
MYSQL_USERNAME=root
MYSQL_PASSWORD=rootpass

# AI 서버
AI_SERVER_BASE_URL=http://localhost:8000
```

<br>

> ⚠️ `.gitignore`에 반드시 `**/.env`를 등록한다.  
> `.env.example` 파일은 키 목록만 포함한 예시 파일로 Git에 포함 가능하다.

<br>

</details>

<details>
<summary><h3>Docker Compose 환경</h3></summary>

<br>

```yaml
# docker-compose.yml
services:
  minio:
    image: minio/minio:latest
    command: server /data --console-address ':9001'
    ports:
      - "9000:9000"   # API
      - "9001:9001"   # Console
    environment:
      MINIO_ROOT_USER: ${MINIO_ACCESS_KEY}
      MINIO_ROOT_PASSWORD: ${MINIO_SECRET_KEY}
    volumes:
      - minio-data:/data

  ai-server:
    build: ./ai-server
    env_file:
      - ./ai-server/.env

  backend:
    build: ./backend
    env_file:
      - ./backend/.env

volumes:
  minio-data:
```

<br>

> ⚠️ Docker Compose에서 MinIO endpoint는 서비스명(`minio`)을 사용한다.  
> `http://minio:9000` — 로컬 `.env`의 `localhost:9000`과 다름에 주의한다.

<br>

</details>

<details>
<summary><h3>.env.example 템플릿 (Git 포함 가능)</h3></summary>

<br>

```bash
# .env.example — 로컬 개발환경 환경변수 예시 (Git 포함 가능)
# 실제 값을 채워서 .env 파일로 복사하여 사용한다 (cp .env.example .env)

# ── MinIO 접속 설정 ──────────────────────────────────────
MINIO_ENDPOINT=http://localhost:9000
MINIO_ACCESS_KEY=                      # 로컬 MinIO 액세스 키
MINIO_SECRET_KEY=                      # 로컬 MinIO 시크릿 키
MINIO_REGION=us-east-1
MINIO_USE_SSL=false
MINIO_PATH_STYLE=true

# ── 버킷 이름 ────────────────────────────────────────────
MINIO_BUCKET_RAW=wafer-raw
MINIO_BUCKET_INFERENCE=wafer-inference
MINIO_BUCKET_ARCHIVE=wafer-archive

# ── DB 접속 설정 ─────────────────────────────────────────
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_DATABASE=wafer_defect
MYSQL_USERNAME=                        # 로컬 DB 사용자명
MYSQL_PASSWORD=                        # 로컬 DB 비밀번호

# ── AI 서버 ──────────────────────────────────────────────
AI_SERVER_BASE_URL=http://localhost:8000
```

<br>

</details>

---

## 3. MySQL DB 설정 설계

<details>
<summary><h3>DB 접속 파라미터 전체 목록</h3></summary>

<br>

| 파라미터 Key | 예시 값 | 관리 방식 | 비고 |
|------------|---------|-----------|------|
| `MYSQL_HOST` | `mysql-svc` | ConfigMap | K8s: 서비스명, 로컬: localhost |
| `MYSQL_PORT` | `3306` | ConfigMap | 기본 포트 |
| `MYSQL_DATABASE` | `wafer_defect` | ConfigMap | 데이터베이스명 |
| `MYSQL_USERNAME` | `wafer_app` | **Secret 🔐** | 애플리케이션 전용 계정 (root 사용 금지) |
| `MYSQL_PASSWORD` | *(비밀)* | **Secret 🔐** | 절대 Git 저장 금지 |
| `MYSQL_ROOT_PASSWORD` | *(비밀)* | **Secret 🔐** | MySQL 컨테이너 초기화용, 앱에서 미사용 |
| `MYSQL_POOL_SIZE` | `10` | ConfigMap | HikariCP 최대 커넥션 풀 크기 |
| `MYSQL_CONN_TIMEOUT` | `30000` | ConfigMap | 커넥션 타임아웃 (ms) |
| `MYSQL_CHARSET` | `utf8mb4` | ConfigMap | 캐릭터셋 (이모지 포함 지원) |
| `MYSQL_TZ` | `Asia/Seoul` | ConfigMap | 타임존 설정 |

<br>

> 🔐 `MYSQL_USERNAME`, `MYSQL_PASSWORD`, `MYSQL_ROOT_PASSWORD`는 Secret으로 관리한다.  
> ConfigMap에는 절대 포함하지 않는다.

<br>

</details>

<details>
<summary><h3>Spring Boot application.yml DB 주입 구조</h3></summary>

<br>

```yaml
spring:
  datasource:
    url: jdbc:mysql://${MYSQL_HOST}:${MYSQL_PORT}/${MYSQL_DATABASE}?characterEncoding=${MYSQL_CHARSET:utf8mb4}&serverTimezone=${MYSQL_TZ:Asia/Seoul}&useSSL=false
    username: ${MYSQL_USERNAME}
    password: ${MYSQL_PASSWORD}
    driver-class-name: com.mysql.cj.jdbc.Driver
    hikari:
      maximum-pool-size: ${MYSQL_POOL_SIZE:10}
      minimum-idle: 2
      connection-timeout: ${MYSQL_CONN_TIMEOUT:30000}
      idle-timeout: 600000
      max-lifetime: 1800000
  jpa:
    hibernate:
      ddl-auto: validate       # 운영: validate (스키마 자동 변경 금지)
    show-sql: false
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQLDialect
```

<br>

</details>

<details>
<summary><h3>Docker Compose DB 환경 구성</h3></summary>

<br>

```yaml
# docker-compose.yml (DB 관련 부분)
services:
  mysql:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USERNAME}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - ./schema.sql:/docker-entrypoint-initdb.d/schema.sql  # 자동 초기화
      - mysql-data:/var/lib/mysql

  backend:
    env_file:
      - ./backend/.env
```

<br>

</details>

<details>
<summary><h3>환경별 DB 설정 비교</h3></summary>

<br>

| 환경 | `MYSQL_HOST` | 인증 정보 관리 | 설정 주입 방식 |
|------|-------------|---------------|----------------|
| 로컬 | `localhost` | `.env` 파일 (gitignore) | Spring Boot 자동 로드 |
| Docker | `mysql` (서비스명) | `.env` 파일 + `env_file` | docker-compose `env_file` 참조 |
| K8s | `mysql-svc.storage.svc.cluster.local` | Secret (`kubectl create`) | Deployment `secretKeyRef` + `configMapKeyRef` |
| Helm | `values.yaml` 참조 | `existingSecret` 참조 | values.yaml → configmap/secret 렌더링 |

<br>

</details>

---

## 4. Spring Boot Config 클래스

<details>
<summary><h3>MinioConfig.java (리팩토링 후)</h3></summary>

<br>

### ▍역할

AWS S3 SDK를 사용하여 MinIO에 연결하는 `S3Client` Bean을 등록한다.  
`S3Uploader`에서 의존성 주입으로 사용된다.

<br>

```java
package com.minjikim.codecobainbackend.config;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import software.amazon.awssdk.auth.credentials.AwsBasicCredentials;
import software.amazon.awssdk.auth.credentials.StaticCredentialsProvider;
import software.amazon.awssdk.regions.Region;
import software.amazon.awssdk.services.s3.S3Client;

import java.net.URI;

@Configuration
public class MinioConfig {

    @Value("${MINIO_ENDPOINT}")
    private String endpoint;         // ConfigMap에서 주입

    @Value("${MINIO_ACCESS_KEY}")
    private String accessKey;        // Secret에서 주입

    @Value("${MINIO_SECRET_KEY}")
    private String secretKey;        // Secret에서 주입

    @Value("${MINIO_REGION:us-east-1}")
    private String region;

    @Bean
    public S3Client s3Client() {
        return S3Client.builder()
            .endpointOverride(URI.create(endpoint))
            .credentialsProvider(
                StaticCredentialsProvider.create(
                    AwsBasicCredentials.create(accessKey, secretKey)
                )
            )
            .region(Region.of(region))
            .forcePathStyle(true)    // MinIO 필수: path-style URL 강제
            .build();
    }
}
```

<br>

### ▍리팩토링 전후 S3Uploader 변경 사항

| 항목 | 리팩토링 전 (AWS S3) | 리팩토링 후 (MinIO) |
|------|---------------------|---------------------|
| endpoint | AWS 자동 설정 | `endpointOverride(URI.create(endpoint))` 추가 |
| path-style | 미설정 (virtual-host 기본) | `.forcePathStyle(true)` 필수 |
| region | `ap-northeast-2` (실제 리전) | `us-east-1` (더미값, MinIO는 리전 무관) |
| URL 반환 | `https://{bucket}.s3.{region}.amazonaws.com/{key}` | `{endpoint}/{bucket}/{key}` |

<br>

```java
// ─── 리팩토링 전 — AWS S3 Public URL 생성 ───────────────────────
String uploadedUrl = "https://" + bucket + ".s3." + region + ".amazonaws.com/" + key;

// ─── 리팩토링 후 — MinIO 내부 URL 생성 ──────────────────────────
String uploadedUrl = endpoint + "/" + bucket + "/" + key;
// 결과: http://minio-svc.storage.svc.cluster.local:9000/wafer-raw/raw/2025/07/01/uuid.png
```

<br>

</details>

<details>
<summary><h3>CorsConfig.java</h3></summary>

<br>

### ▍현재 코드

```java
package com.minjikim.codecobainbackend.config;

import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.CorsRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class CorsConfig implements WebMvcConfigurer {

    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/**")
                .allowedOrigins("http://localhost:5173") // Vite 개발 서버 주소
                .allowedMethods("*")
                .allowedHeaders("*")
                .allowCredentials(true);
    }
}
```

<br>

### ▍설정 항목 설명

| 항목 | 현재 값 | 설명 |
|------|---------|------|
| `addMapping` | `/**` | 모든 API 경로에 CORS 정책 적용 |
| `allowedOrigins` | `http://localhost:5173` | Vite 로컬 개발 서버만 허용 (현재 하드코딩 상태) |
| `allowedMethods` | `*` | 모든 HTTP 메서드 허용 |
| `allowedHeaders` | `*` | 모든 요청 헤더 허용 |
| `allowCredentials` | `true` | 쿠키/인증 헤더 포함 요청 허용 |

<br>

### ▍운영 환경 전환 시 변경 포인트

> ⚠️ 현재 `allowedOrigins`가 `http://localhost:5173` 하드코딩 상태이다.  
> 운영 환경 배포 전에 환경 변수 기반으로 전환해야 한다.

```java
// 운영 환경 적용 예시 — 환경 변수로 분리
@Value("${CORS_ALLOWED_ORIGINS}")
private String[] allowedOrigins;

@Override
public void addCorsMappings(CorsRegistry registry) {
    registry.addMapping("/**")
            .allowedOrigins(allowedOrigins)
            .allowedMethods("GET", "POST", "PUT", "DELETE", "OPTIONS")
            .allowedHeaders("*")
            .allowCredentials(true)
            .maxAge(3600);
}
```

```yaml
# backend-config ConfigMap에 추가
CORS_ALLOWED_ORIGINS: "https://wafer.local"
```

<br>

</details>

<details>
<summary><h3>RestTemplateConfig.java</h3></summary>

<br>

### ▍현재 코드

```java
package com.minjikim.codecobainbackend.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestTemplate;

@Configuration
public class RestTemplateConfig {

    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
}
```

<br>

### ▍운영 환경 적용 코드 (타임아웃 설정)

현재는 타임아웃 설정이 없어 AI 서버 지연 시 무한 대기가 발생할 수 있다.

```java
@Bean
public RestTemplate restTemplate() {
    HttpComponentsClientHttpRequestFactory factory =
        new HttpComponentsClientHttpRequestFactory();

    factory.setConnectTimeout(3000);           // 연결 타임아웃: 3초
    factory.setReadTimeout(10000);             // 읽기 타임아웃: 10초
    factory.setConnectionRequestTimeout(3000); // 커넥션 풀 대기: 3초

    return new RestTemplate(factory);
}
```

> ℹ️ Resilience4j `@TimeLimiter`와 함께 사용하는 경우  
> `RestTemplate` 타임아웃 ≥ Resilience4j `timeoutDuration`으로 설정해야 한다.

<br>

</details>

---

## 5. FastAPI 설정

<details>
<summary><h3>app.py — 엔드포인트 및 MinIO 연동 방식</h3></summary>

<br>

FastAPI는 Spring Boot가 전달한 MinIO URL에 HTTP GET 요청을 보내 이미지를 다운로드한다.  
`app.py` 코드 자체는 변경 불필요 — 백엔드가 넘겨주는 `imageUrl`이 MinIO URL로 바뀌면 자동 반영된다.

<br>

```python
@app.post("/predict-image")
def predict_image_api(request: ImageUrlRequest):
    # 1. MinIO URL에 HTTP GET으로 이미지 다운로드
    response = requests.get(request.imageUrl)
    if response.status_code != 200:
        raise HTTPException(status_code=400, detail="이미지를 불러올 수 없습니다.")

    # 2. 임시 파일 저장 → 예측 → 즉시 삭제 (MinIO에 저장 안 함)
    with tempfile.NamedTemporaryFile(delete=False, suffix=".png") as temp_file:
        temp_file.write(response.content)
        temp_path = temp_file.name

    label, confidence = predict_from_file(temp_path)
    os.remove(temp_path)

    return {"prediction": label, "confidence": round(confidence, 4)}
```

<br>

### ▍MinIO 전환 시 주의사항

FastAPI는 MinIO에서 직접 이미지를 다운로드하므로 아래 두 가지가 필요하다.

- MinIO `wafer-raw` 버킷의 읽기 권한을 FastAPI Pod에서 접근 가능하도록 설정
- K8s NetworkPolicy에서 `ai-serving` Namespace → `storage` Namespace (Port 9000) 허용

<br>

### ▍Endpoint 목록

| Method | Path | 설명 | 호출 주체 |
|--------|------|------|-----------|
| `POST` | `/predict-image` | 이미지 URL 수신 → 추론 → 결과 반환 | Spring Boot (내부 전용) |
| `GET` | `/` | 서버 상태 확인 | - |
| `GET` | `/health` | Liveness Probe | Kubernetes |
| `GET` | `/health/ready` | Readiness Probe (모델 로드 완료 확인) | Kubernetes |
| `GET` | `/metrics` | Prometheus 메트릭 스크래핑 | Prometheus |

<br>

### ▍Probe Endpoint 추가 (운영 배포 전 필수)

```python
from prometheus_fastapi_instrumentator import Instrumentator

Instrumentator().instrument(app).expose(app)

@app.get("/health")
def health():
    return {"status": "ok"}

@app.get("/health/ready")
def ready():
    if model is None:
        raise HTTPException(status_code=503, detail="모델 로드 중")
    return {"status": "ready"}
```

<br>

</details>

<details>
<summary><h3>predict.py — 모델 설정</h3></summary>

<br>

### ▍모델 설정 항목

| 항목 | 값 | 설명 |
|------|----|------|
| 모델 파일 | `wafer_defect_model.h5` | 컨테이너 이미지에 내장 (외부 스토리지 의존 없음) |
| 입력 크기 | `26 × 26 × 3` | RGB, LSWMD 데이터셋 원본 크기 |
| 정규화 | `/ 255.0` | 픽셀값 0~1 범위로 변환 |
| 출력 형태 | softmax 9차원 | 각 클래스별 확률 반환 |
| 최종 예측 | argmax | 가장 높은 확률 클래스 선택 |

<br>

### ▍FastAPI 환경 변수

| 환경 변수 | 기본값 | 설명 |
|-----------|--------|------|
| `MODEL_PATH` | `wafer_defect_model.h5` | 모델 파일 경로 |
| `PORT` | `8000` | 서버 포트 |
| `LOG_LEVEL` | `info` | uvicorn 로그 레벨 |

```python
# 환경 변수 기반 모델 경로 처리 (권장)
import os
MODEL_PATH = os.getenv("MODEL_PATH", "wafer_defect_model.h5")
model = load_model(MODEL_PATH)
```

<br>

</details>

---

## 6. application.yml 전체 구성

<details>
<summary><h3>application.yml (공통 base)</h3></summary>

<br>

```yaml
spring:
  application:
    name: wafer-backend

  servlet:
    multipart:
      enabled: true
      max-file-size: 10MB
      max-request-size: 10MB

  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: false
    properties:
      hibernate:
        format_sql: true
        dialect: org.hibernate.dialect.MySQLDialect

server:
  port: 8080

ai:
  server:
    url: ${AI_SERVER_BASE_URL}
  endpoint:
    predict: /predict-image

management:
  endpoints:
    web:
      exposure:
        include: health, prometheus, info
  endpoint:
    health:
      show-details: always
      probes:
        enabled: true
  health:
    livenessState:
      enabled: true
    readinessState:
      enabled: true
  metrics:
    export:
      prometheus:
        enabled: true

logging:
  level:
    root: INFO
    com.minjikim.codecobainbackend: DEBUG
```

<br>

</details>

<details>
<summary><h3>application-local.yml (로컬 개발)</h3></summary>

<br>

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/wafer_defect?useSSL=false&serverTimezone=Asia/Seoul
    username: ${MYSQL_USERNAME}
    password: ${MYSQL_PASSWORD}
    driver-class-name: com.mysql.cj.jdbc.Driver
  jpa:
    hibernate:
      ddl-auto: update    # 로컬: 자동 스키마 생성/수정

ai:
  server:
    url: http://localhost:8000

cors:
  allowed-origins: "http://localhost:5173"

logging:
  level:
    com.minjikim.codecobainbackend: DEBUG
```

<br>

</details>

<details>
<summary><h3>application-prod.yml (운영 — k8s)</h3></summary>

<br>

```yaml
spring:
  datasource:
    url: jdbc:mysql://${MYSQL_HOST}:${MYSQL_PORT}/${MYSQL_DATABASE}?characterEncoding=${MYSQL_CHARSET:utf8mb4}&serverTimezone=${MYSQL_TZ:Asia/Seoul}&useSSL=false
    username: ${MYSQL_USERNAME}
    password: ${MYSQL_PASSWORD}
    driver-class-name: com.mysql.cj.jdbc.Driver
    hikari:
      maximum-pool-size: ${MYSQL_POOL_SIZE:10}
      minimum-idle: 2
      connection-timeout: ${MYSQL_CONN_TIMEOUT:30000}
      idle-timeout: 600000
      max-lifetime: 1800000
  jpa:
    hibernate:
      ddl-auto: validate    # 운영: 스키마 자동 변경 금지

ai:
  server:
    url: ${AI_SERVER_BASE_URL}

cors:
  allowed-origins: "${CORS_ALLOWED_ORIGINS:https://wafer.local}"

logging:
  level:
    root: INFO
    com.minjikim.codecobainbackend: INFO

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

</details>

---

## 7. 환경별 설정 분리 전략

<details>
<summary><h3>환경별 전체 비교표</h3></summary>

<br>

| 항목 | 로컬 (`local`) | Docker Compose | 운영 k8s (`prod`) |
|------|---------------|----------------|-------------------|
| Spring Profile | `local` | `local` or `prod` | `prod` |
| DB 주소 | `localhost:3306` | `mysql:3306` | `mysql-svc.storage.svc.cluster.local:3306` |
| MinIO 주소 | `localhost:9000` | `minio:9000` | `minio-svc.storage.svc.cluster.local:9000` |
| AI 서버 주소 | `localhost:8000` | `ai-server:8000` | `fastapi-service.ai-serving.svc.cluster.local:8000` |
| CORS Origin | `localhost:5173` | `localhost:5173` | `https://wafer.local` |
| 민감정보 관리 | `.env` 파일 | `.env` + `env_file` | Kubernetes Secret |
| 비민감 설정 | `.env` 파일 | `.env` 파일 | Kubernetes ConfigMap |
| `ddl-auto` | `update` | `update` | `validate` |
| 로그 레벨 | `DEBUG` | `INFO` | `INFO` |
| MinIO path-style | `true` | `true` | `true` |

<br>

</details>

<details>
<summary><h3>Profile 활성화 방법</h3></summary>

<br>

### ▍로컬 실행

```bash
# 방법 1: 환경 변수
SPRING_PROFILES_ACTIVE=local ./gradlew bootRun

# 방법 2: Gradle 인수
./gradlew bootRun --args='--spring.profiles.active=local'

# 방법 3: IDE Run Configuration VM Options
-Dspring.profiles.active=local
```

<br>

### ▍K8s 운영 환경 (ConfigMap으로 주입)

```yaml
# backend-config ConfigMap
data:
  SPRING_PROFILES_ACTIVE: "prod"
```

<br>

</details>

---

## 8. Kubernetes ConfigMap / Secret 설계

<details>
<summary><h3>ConfigMap 정의 (Git 커밋 가능)</h3></summary>

<br>

### ▍minio-config.yaml

```yaml
# k8s/configmap/minio-config.yaml
# ✅ 이 파일은 Git 커밋 가능 (민감 정보 없음)
apiVersion: v1
kind: ConfigMap
metadata:
  name: minio-config
  namespace: application
data:
  MINIO_ENDPOINT: "http://minio-svc.storage.svc.cluster.local:9000"
  MINIO_REGION: "us-east-1"
  MINIO_USE_SSL: "false"
  MINIO_PATH_STYLE: "true"
  MINIO_BUCKET_RAW: "wafer-raw"
  MINIO_BUCKET_INFERENCE: "wafer-inference"
  MINIO_BUCKET_ARCHIVE: "wafer-archive"
```

> `ai-serving` Namespace에도 동일한 ConfigMap을 생성한다.

<br>

### ▍mysql-config.yaml

```yaml
# k8s/configmap/mysql-config.yaml
# ✅ 이 파일은 Git 커밋 가능 (민감 정보 없음)
apiVersion: v1
kind: ConfigMap
metadata:
  name: mysql-config
  namespace: application
data:
  MYSQL_HOST: "mysql-svc.storage.svc.cluster.local"
  MYSQL_PORT: "3306"
  MYSQL_DATABASE: "wafer_defect"
  MYSQL_POOL_SIZE: "10"
  MYSQL_CONN_TIMEOUT: "30000"
  MYSQL_CHARSET: "utf8mb4"
  MYSQL_TZ: "Asia/Seoul"
```

<br>

### ▍backend-config.yaml

```yaml
# k8s/configmap/backend-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: backend-config
  namespace: application
data:
  SPRING_PROFILES_ACTIVE: "prod"
  AI_SERVER_BASE_URL: "http://fastapi-service.ai-serving.svc.cluster.local:8000"
  CORS_ALLOWED_ORIGINS: "https://wafer.local"
```

<br>

</details>

<details>
<summary><h3>Secret 생성 및 Sealed Secrets 변환</h3></summary>

<br>

### ▍MinIO Secret 생성

```bash
# application Namespace
kubectl create secret generic minio-credentials \
  --from-literal=MINIO_ACCESS_KEY='my-access-key' \
  --from-literal=MINIO_SECRET_KEY='my-secret-key' \
  -n application

# ai-serving Namespace (FastAPI도 MinIO 접근 필요)
kubectl create secret generic minio-credentials \
  --from-literal=MINIO_ACCESS_KEY='my-access-key' \
  --from-literal=MINIO_SECRET_KEY='my-secret-key' \
  -n ai-serving
```

<br>

### ▍MySQL Secret 생성

```bash
kubectl create secret generic mysql-credentials \
  --from-literal=MYSQL_USERNAME='wafer_app' \
  --from-literal=MYSQL_PASSWORD='your-password' \
  --from-literal=MYSQL_ROOT_PASSWORD='your-root-password' \
  -n application
```

<br>

### ▍Sealed Secrets 변환 (GitOps — Git에 안전하게 커밋)

```bash
# Sealed Secrets Controller 설치
kubectl apply -f https://github.com/bitnami-labs/sealed-secrets/releases/download/v0.24.0/controller.yaml

# Secret → SealedSecret 변환
kubectl create secret generic minio-credentials \
  --from-literal=MINIO_ACCESS_KEY='my-access-key' \
  --from-literal=MINIO_SECRET_KEY='my-secret-key' \
  --dry-run=client -o yaml | \
  kubeseal --format yaml > k8s/sealed-secrets/sealed-minio-credentials.yaml

# Git에 커밋 (암호화 상태이므로 안전)
git add k8s/sealed-secrets/
git commit -m "feat: add sealed credentials"
```

<br>

</details>

<details>
<summary><h3>Deployment env 설정 — ConfigMap + Secret 참조</h3></summary>

<br>

```yaml
# Spring Boot Deployment — env 설정
env:
  # ✅ ConfigMap에서 주입 (비민감 설정)
  - name: MINIO_ENDPOINT
    valueFrom:
      configMapKeyRef:
        name: minio-config
        key: MINIO_ENDPOINT
  - name: MINIO_BUCKET_RAW
    valueFrom:
      configMapKeyRef:
        name: minio-config
        key: MINIO_BUCKET_RAW
  - name: MYSQL_HOST
    valueFrom:
      configMapKeyRef:
        name: mysql-config
        key: MYSQL_HOST
  - name: SPRING_PROFILES_ACTIVE
    valueFrom:
      configMapKeyRef:
        name: backend-config
        key: SPRING_PROFILES_ACTIVE

  # 🔐 Secret에서 주입 (민감 인증 정보)
  - name: MINIO_ACCESS_KEY
    valueFrom:
      secretKeyRef:
        name: minio-credentials
        key: MINIO_ACCESS_KEY
  - name: MINIO_SECRET_KEY
    valueFrom:
      secretKeyRef:
        name: minio-credentials
        key: MINIO_SECRET_KEY
  - name: MYSQL_USERNAME
    valueFrom:
      secretKeyRef:
        name: mysql-credentials
        key: MYSQL_USERNAME
  - name: MYSQL_PASSWORD
    valueFrom:
      secretKeyRef:
        name: mysql-credentials
        key: MYSQL_PASSWORD
```

또는 `envFrom`으로 ConfigMap 전체를 한 번에 주입할 수 있다.

```yaml
envFrom:
  - configMapRef:
      name: backend-config
  - configMapRef:
      name: minio-config
  - configMapRef:
      name: mysql-config
  - secretRef:
      name: minio-credentials
  - secretRef:
      name: mysql-credentials
```

<br>

</details>

---

## 9. Helm Values 구조

<details>
<summary><h3>values.yaml 설계 원칙 및 구조</h3></summary>

<br>

GitOps 원칙에 따라 `values.yaml`에 설정 구조만 정의하고,  
**실제 Secret 값은 절대 values.yaml에 직접 작성하지 않는다.**

<br>

```yaml
# helm/backend/values.yaml
# ✅ Git 커밋 가능 (Secret 값 미포함)

minio:
  endpoint: "http://minio-svc.storage.svc.cluster.local:9000"
  region: "us-east-1"
  useSsl: false
  pathStyle: true
  buckets:
    raw: "wafer-raw"
    inference: "wafer-inference"
    archive: "wafer-archive"
  # 인증 정보는 existingSecret 참조 (값 직접 기입 금지)
  existingSecret: "minio-credentials"
  secretKeys:
    accessKey: "MINIO_ACCESS_KEY"
    secretKey: "MINIO_SECRET_KEY"

mysql:
  host: "mysql-svc.storage.svc.cluster.local"
  port: 3306
  database: "wafer_defect"
  poolSize: 10
  connTimeout: 30000
  charset: "utf8mb4"
  tz: "Asia/Seoul"
  existingSecret: "mysql-credentials"
  secretKeys:
    username: "MYSQL_USERNAME"
    password: "MYSQL_PASSWORD"

aiServer:
  url: "http://fastapi-service.ai-serving.svc.cluster.local:8000"

cors:
  allowedOrigins: "https://wafer.local"

replicaCount: 2

image:
  repository: registry.gitlab.com/<group>/wafer/backend
  tag: "latest"   # GitLab CI에서 커밋 SHA로 자동 업데이트
  pullPolicy: IfNotPresent
```

<br>

> 🚫 `accessKey`, `secretKey`, `password` 실제 값을 `values.yaml`에 절대 작성하지 않는다.  
> `existingSecret`으로 사전 생성된 Secret을 참조하는 구조를 사용한다.

<br>

</details>

---

## 10. 보안 체크리스트

<details>
<summary><h3>MinIO 보안 체크리스트</h3></summary>

<br>

| 체크 항목 | 로컬 | K8s |
|-----------|------|-----|
| `.env` 파일 `.gitignore` 등록 | ✅ 필수 | N/A |
| `MINIO_ACCESS_KEY` Git 평문 저장 금지 | ✅ 필수 | ✅ 필수 |
| `MINIO_SECRET_KEY` Git 평문 저장 금지 | ✅ 필수 | ✅ 필수 |
| Sealed Secrets 적용 (Git 암호화 커밋 가능) | N/A | ✅ 필수 |
| `values.yaml`에 Secret 값 직접 기재 금지 | N/A | ✅ 필수 |
| MinIO 계정 최소 권한 부여 (버킷별 정책) | 권장 | ✅ 필수 |
| 외부 노출 시 TLS (`MINIO_USE_SSL=true`) 적용 | N/A | ⚠️ 권장 |
| `.env.example` 파일로 키 목록만 Git 관리 | ✅ 필수 | N/A |
| NetworkPolicy로 MinIO 접근 서비스 제한 | N/A | ✅ 필수 |

<br>

</details>

<details>
<summary><h3>MySQL 보안 체크리스트</h3></summary>

<br>

| 체크 항목 | 로컬 | K8s |
|-----------|------|-----|
| `MYSQL_PASSWORD` Git 평문 저장 금지 | ✅ 필수 | ✅ 필수 |
| root 계정 대신 전용 계정 (`wafer_app`) 사용 | ✅ 필수 | ✅ 필수 |
| `.env` 파일 `.gitignore` 등록 | ✅ 필수 | N/A |
| K8s Secret `type: Opaque` 사용 | N/A | ✅ 필수 |
| 애플리케이션 DB 계정에 최소 권한만 부여 (SELECT/INSERT/UPDATE) | 권장 | ✅ 필수 |
| NetworkPolicy로 MySQL 접근 Pod 제한 | N/A | ✅ 필수 |

<br>

</details>

<details>
<summary><h3>전체 환경 변수 목록 (최종 정리)</h3></summary>

<br>

### ▍Spring Boot (Backend)

| 환경 변수 | 예시 값 | 분류 | 출처 |
|-----------|---------|------|------|
| `SPRING_PROFILES_ACTIVE` | `prod` | 일반 | ConfigMap |
| `MYSQL_HOST` | `mysql-svc.storage.svc.cluster.local` | 일반 | ConfigMap |
| `MYSQL_PORT` | `3306` | 일반 | ConfigMap |
| `MYSQL_DATABASE` | `wafer_defect` | 일반 | ConfigMap |
| `MYSQL_USERNAME` | `wafer_app` | **민감** | Secret |
| `MYSQL_PASSWORD` | `********` | **민감** | Secret |
| `MYSQL_POOL_SIZE` | `10` | 일반 | ConfigMap |
| `MYSQL_CONN_TIMEOUT` | `30000` | 일반 | ConfigMap |
| `MYSQL_CHARSET` | `utf8mb4` | 일반 | ConfigMap |
| `MYSQL_TZ` | `Asia/Seoul` | 일반 | ConfigMap |
| `MINIO_ENDPOINT` | `http://minio-svc.storage.svc.cluster.local:9000` | 일반 | ConfigMap |
| `MINIO_ACCESS_KEY` | `minioadmin` | **민감** | Secret |
| `MINIO_SECRET_KEY` | `********` | **민감** | Secret |
| `MINIO_REGION` | `us-east-1` | 일반 | ConfigMap |
| `MINIO_USE_SSL` | `false` | 일반 | ConfigMap |
| `MINIO_PATH_STYLE` | `true` | 일반 | ConfigMap |
| `MINIO_BUCKET_RAW` | `wafer-raw` | 일반 | ConfigMap |
| `MINIO_BUCKET_INFERENCE` | `wafer-inference` | 일반 | ConfigMap |
| `MINIO_BUCKET_ARCHIVE` | `wafer-archive` | 일반 | ConfigMap |
| `AI_SERVER_BASE_URL` | `http://fastapi-service.ai-serving.svc.cluster.local:8000` | 일반 | ConfigMap |
| `CORS_ALLOWED_ORIGINS` | `https://wafer.local` | 일반 | ConfigMap |

<br>

### ▍FastAPI (AI Serving)

| 환경 변수 | 예시 값 | 분류 | 출처 |
|-----------|---------|------|------|
| `MODEL_PATH` | `wafer_defect_model.h5` | 일반 | ConfigMap |
| `PORT` | `8000` | 일반 | ConfigMap |
| `LOG_LEVEL` | `info` | 일반 | ConfigMap |

<br>

</details>


<br>

<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [환경 설정 정책](https://github.com/msp-architect-2026/kim-minji/wiki/Config%E2%80%90policy) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [모니터링 및 로깅 설계](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Observability-and-Monitoring) |
