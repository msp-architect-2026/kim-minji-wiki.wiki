<details>
<summary><h3>1. 개요</h3></summary>
<br>

Spring Boot 3.3.4 기반 REST API 서버. 웨이퍼 이미지 업로드 → MinIO 저장 → AI 서빙 호출 → MySQL 저장의 동기 파이프라인을 담당한다. 반도체 웨이퍼 결함 탐지 시스템의 오케스트레이션 레이어 역할이며, AI 서빙 장애 시 Circuit Breaker로 장애 전파를 차단한다.

</details>

<br>

---

<details>
<summary><h3>2. 기술 스택 및 의존성</h3></summary>
<br>

| 라이브러리 | 버전 | 용도 |
|---|---|---|
| Spring Boot | 3.3.4 | 프레임워크 |
| Spring Data JPA | Boot 관리 | MySQL ORM |
| Spring Web MVC | Boot 관리 | REST API |
| Spring Actuator | Boot 관리 | 헬스체크 / Prometheus 메트릭 |
| Micrometer Prometheus | Boot 관리 | `/actuator/prometheus` 노출 |
| spring-cloud-starter-circuitbreaker-resilience4j | 3.1.2 | Circuit Breaker |
| resilience4j-micrometer | 2.2.0 | CB 상태 메트릭 Prometheus 연동 |
| aws-java-sdk-s3 | 1.12.603 | MinIO S3 호환 API 클라이언트 |
| mysql-connector-j | Boot 관리 | MySQL 드라이버 |
| Lombok | - | 보일러플레이트 제거 |
| Java | 17 | LTS 런타임 |

---

### AWS SDK v1 선택 이유

MinIO는 S3 호환 API를 제공하므로 별도 MinIO SDK 없이 AWS SDK로 접근 가능. v2 대비 v1이 설정 복잡도가 낮고 S3v4 서명 방식이 MinIO와 안정적으로 호환됨.

</details>

<br>

---

<details>
<summary><h3>3. 패키지 구조</h3></summary>
<br>

```
com.minjikim.codecobainbackend
├── controller
│   ├── AiPredictionController.java   # POST /ai/predict
│   ├── AiRecordController.java       # GET /wafer/records/**
│   └── StatsController.java          # GET /wafer/stats/**
├── service
│   ├── AiAnalysisService.java        # AI 서빙 호출 + Circuit Breaker
│   ├── WaferImageService.java        # DB CRUD
│   └── StatsService.java             # 통계 집계
├── repository
│   └── WaferImageRepository.java     # JPA + JPQL 쿼리
├── entity
│   └── WaferImageEntity.java
├── dto
│   └── response
│       ├── AiPredictionResponse.java
│       ├── AiRecordResponseDto.java
│       ├── StatsResponseDto.java
│       ├── DailyStatsDto.java
│       └── DefectDistributionDto.java
├── exception
│   ├── AiServerException.java
│   ├── AiRequestSendException.java
│   ├── InvalidAiResponseException.java
│   └── FileProcessingException.java
├── util
│   ├── MinioUploader.java
│   └── ImageFileValidator.java
└── config
    ├── CorsConfig.java
    └── RestTemplateConfig.java
```

</details>

<br>

---

<details>
<summary><h3>4. API 명세</h3></summary>
<br>

### AI 추론 파이프라인

```
POST /ai/predict
Content-Type: multipart/form-data
Request: file (PNG/JPG)
Response: { id, prediction, confidence }
```

**처리 흐름 (동기):**

```
1. ImageFileValidator.validate(file)     → 확장자/MIME 타입 검사
2. MinioUploader.upload(file, bucket)    → wafer-images/{year}/{month}/{day}/{uuid}.png
3. AiAnalysisService.analyze(objectKey) → POST /predict { bucket_name, object_key }
4. WaferImageService.save(...)          → MySQL INSERT
5. return { id, prediction, confidence }
```

**예외 처리:**

| 예외 | 처리 방식 | HTTP 상태 |
|---|---|---|
| `FileProcessingException` | 컨트롤러 내 `@ExceptionHandler` | 400 |
| `AiServerException` (CB OPEN 포함) | Spring 기본 처리 | 500 |
| `InvalidAiResponseException` | Spring 기본 처리 | 500 |

> ⚠️ **개선 포인트**: GlobalExceptionHandler 미구현으로 AI 관련 예외는 Spring 기본 500으로 떨어짐. 클라이언트 입장에서 에러 원인 구분 불가. 운영 전환 시 `@ControllerAdvice` 도입 필요.

---

### 조회 API

```
GET /wafer/records                                              → 전체 목록
GET /wafer/records/pages?search=&page=&size=                   → 페이지네이션
GET /wafer/records/{id}                                        → 단건 상세
GET /wafer/records/export?prediction=&startDate=&endDate=      → 필터 조회 (CSV용)
```

**페이지네이션 로직:**
- `search` 없음 → `findByPredictionContainingIgnoreCaseOrderByCreatedAtDesc("")` (전체)
- `search` 있음 → `findByPredictionIgnoreCaseOrderByCreatedAtDesc(search)` (정확히 일치)

**export 로직:**
- 날짜 파라미터 없으면 `2000-01-01 ~ now()` 범위 처리
- `findByCreatedAtBetween` (JPQL)으로 날짜 범위 조회 후 Java 스트림에서 prediction 필터
- DB 레벨이 아닌 애플리케이션 레벨 필터링 → 데이터 증가 시 성능 주의

---

### 통계 API

```
GET /wafer/stats                      → 전체 통계 (totalCount, defectCount, defectRate, avgConfidence)
GET /wafer/stats/daily?days=7         → 일별 추세 (date, totalCount, defectCount, defectRate)
GET /wafer/stats/defect-distribution  → 결함 유형별 분포 (prediction, count, ratio)
```

</details>

<br>

---

<details>
<summary><h3>5. 핵심 구현: Circuit Breaker</h3></summary>
<br>

### 설계 배경

부하테스트 3단계(30VU)에서 AI 서빙 장애 시 백엔드가 기본 타임아웃인 60초까지 대기하다 강제 실패하는 문제 확인. 60초 대기 동안 스레드가 점유되어 연쇄 장애로 이어지는 구조였음.

반도체 검사 시스템 특성상 AI 서버 장애 시 이미지는 MinIO에 이미 저장되어 있으므로, 빠르게 실패를 알려 재처리 가능한 구조가 더 적합하다고 판단.

---

### 구현 방식

`CircuitBreakerRegistry`를 직접 주입받아 `decorateCallable()`로 AI 호출 래핑. `@PostConstruct`로 상태 전환 이벤트 리스너 등록.

```java
@PostConstruct
public void registerEventListener() {
    CircuitBreaker cb = circuitBreakerRegistry.circuitBreaker("aiServing");
    cb.getEventPublisher()
        .onStateTransition(event ->
            logger.warn("Circuit Breaker 상태 변화: {} → {}",
                event.getStateTransition().getFromState(),
                event.getStateTransition().getToState()));
}

public AiPredictionResponse analyze(String objectKey) {
    CircuitBreaker cb = circuitBreakerRegistry.circuitBreaker("aiServing");
    return CircuitBreaker.decorateCallable(cb, () -> callAiServer(objectKey)).call();
}
```

---

### 설정값

```yaml
resilience4j:
  circuitbreaker:
    instances:
      aiServing:
        sliding-window-type: COUNT_BASED
        sliding-window-size: 10
        failure-rate-threshold: 50
        wait-duration-in-open-state: 30s
        permitted-number-of-calls-in-half-open-state: 3
        automatic-transition-from-open-to-half-open-enabled: true
  timelimiter:
    instances:
      aiServing:
        timeout-duration: 10s   # 기존 60s → 10s 단축
```

---

### 상태 전환 흐름

```
CLOSED (최근 10건 실패율 < 50%)
  ↓ 실패율 50% 초과
OPEN (30초 대기, 모든 요청 즉시 차단 → AiServerException)
  ↓ 30초 후 자동 전환
HALF_OPEN (3건 테스트 요청)
  ↓ 성공 → CLOSED
  ↓ 실패 → OPEN (재진입)
```

---

### Cold Start와 HALF_OPEN 상호작용 (실측 로그)

```
09:56:11 - OPEN → HALF_OPEN
09:56:14 - HALF_OPEN에서 ai-serving으로 요청 전송
09:57:06 - HALF_OPEN → OPEN (새 pod Cold Start로 10s 타임아웃 초과)
09:57:36 - OPEN → HALF_OPEN (30초 후 재전환)
```

HPA 스케일아웃 시 새 pod가 MinIO에서 533MB 모델을 다운로드하는 약 80초 동안, HALF_OPEN 테스트 요청이 타임아웃(10s)으로 실패 → 다시 OPEN → 30초 대기 사이클이 반복됨. **이것이 CB+Readiness 테스트에서 p95가 9,060ms까지 오른 직접 원인.**

Readiness Probe 강화(모델 로딩 완료 후 Ready 전환)로 이 사이클을 끊었고, 에러율이 3.4% → 0.82%로 개선됨.

---

### Fallback 미구현 의사결정

현재 CB OPEN 시 `AiServerException`을 던져 클라이언트에 500을 반환. Fallback 응답 대신 명시적 실패를 선택한 이유는 웨이퍼 결함 탐지 특성상 **추정값 반환이 오히려 위험**하기 때문. 반도체 공정에서 결함 웨이퍼를 정상으로 오분류하면 후속 공정 오염으로 이어질 수 있어, 불확실한 상태에서는 명시적 실패가 적합하다고 판단.

</details>

<br>

---

<details>
<summary><h3>6. Repository 쿼리 설계</h3></summary>
<br>

```java
// 메서드명 쿼리 (Spring Data JPA 자동 생성)
Page<WaferImageEntity> findByPredictionContainingIgnoreCaseOrderByCreatedAtDesc(String keyword, Pageable pageable);
Page<WaferImageEntity> findByPredictionIgnoreCaseOrderByCreatedAtDesc(String prediction, Pageable pageable);

// JPQL (직접 작성)
@Query("SELECT w FROM WaferImageEntity w WHERE w.createdAt >= :from ORDER BY w.createdAt ASC")
List<WaferImageEntity> findByCreatedAtAfter(@Param("from") LocalDateTime from);

@Query("SELECT AVG(w.confidence) FROM WaferImageEntity w")
Double findAvgConfidence();

@Query("SELECT w FROM WaferImageEntity w WHERE w.createdAt BETWEEN :start AND :end ORDER BY w.createdAt DESC")
List<WaferImageEntity> findByCreatedAtBetween(@Param("start") LocalDateTime start, @Param("end") LocalDateTime end);
```

`findByCreatedAtAfter`와 `findByCreatedAtBetween`은 메서드명으로도 생성 가능하지만 JPQL로 직접 작성한 이유는 정렬 방향 명시와 쿼리 의도를 코드에서 명확히 하기 위함.

</details>

<br>

---

<details>
<summary><h3>7. CORS 설정</h3></summary>
<br>

```java
registry.addMapping("/**")
    .allowedOrigins(
        "http://localhost:5173",        // 로컬 개발 (Vite dev server)
        "http://app.wafer.local:32088", // 클러스터 NodePort 접근
        "http://app.wafer.local"        // Ingress 표준 포트
    )
    .allowedMethods("*")
    .allowedHeaders("*")
    .allowCredentials(true);
```

로컬 개발 환경(Vite)과 클러스터 환경(NodePort/Ingress) 두 가지 Origin을 허용. 운영 전환 시 와일드카드 메서드/헤더를 명시적으로 제한 필요.

</details>

<br>

---

<details>
<summary><h3>8. 메트릭 수집 구조</h3></summary>
<br>

```
Spring Actuator + Micrometer
  └── /actuator/prometheus
        ├── http_server_requests_seconds_count  (요청 처리율)
        ├── http_server_requests_seconds_sum    (응답시간 합산)
        ├── resilience4j_circuitbreaker_state   (CB 상태)
        └── resilience4j_circuitbreaker_calls   (CB 호출 통계)

ServiceMonitor (monitoring 네임스페이스)
  └── Prometheus 30s interval 자동 수집
        └── Grafana 대시보드
              ├── 요청 처리율:    rate(http_server_requests_seconds_count{job="backend-backend"}[1m])
              ├── 평균 응답시간:  rate(...sum[1m]) / rate(...count[1m])
              └── 에러율:        sum(rate(...{status=~"5.."}[1m])) or vector(0)
```

`resilience4j-micrometer` 의존성으로 CB 상태(CLOSED/OPEN/HALF_OPEN)와 성공/실패 건수가 자동으로 Prometheus에 노출됨.

</details>

<br>

---

<details>
<summary><h3>9. 빌드 및 배포</h3></summary>
<br>

### 로컬 빌드 확인 (맥북)

```bash
cd backend/
./gradlew bootJar
ls -la build/libs/  # codecobain-backend-0.0.1-SNAPSHOT.jar 확인
```

---

### CI/CD 파이프라인 (GitLab CI + kaniko)

```
stages:
  - build       # kaniko ARM64 이미지 빌드 → gitlab.local:5050 push
  - update-helm # kim-minji-helm values.yaml 태그 자동 업데이트

브랜치 전략
  develop → build만 실행 (검증용)
  main    → build + update-helm (실제 배포)
```

---

### Dockerfile (멀티스테이지)

```dockerfile
# 빌드 스테이지
FROM --platform=linux/arm64 eclipse-temurin:17-jdk-jammy AS build
WORKDIR /app
COPY . .
RUN ./gradlew bootJar

# 런타임 스테이지
FROM --platform=linux/arm64 eclipse-temurin:17-jre-jammy
RUN useradd -m appuser
USER appuser
COPY --from=build /app/build/libs/*.jar app.jar
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75.0", "-jar", "app.jar"]
```

`-XX:MaxRAMPercentage=75.0`: 컨테이너 메모리 limits(1Gi) 기준 75% → 약 768Mi를 JVM Heap에 할당. OOM Kill 방지를 위해 고정값(`-Xmx`) 대신 컨테이너 메모리 연동 방식 채택.

---

### 배포 후 확인 명령어

```bash
# Pod 상태 확인 (k3s-cp1에서)
kubectl get pod -n application -l app=backend

# 로그 확인
kubectl logs -n application -l app=backend --tail=50

# ArgoCD 동기화 상태 확인
kubectl get application -n gitops backend
```

</details>

<br>

---

<details>
<summary><h3>10. Readiness / Liveness Probe</h3></summary>
<br>

```yaml
readinessProbe:
  httpGet:
    path: /actuator/health
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 10

livenessProbe:
  httpGet:
    path: /actuator/health
    port: 8080
  initialDelaySeconds: 20
  periodSeconds: 20
```

Spring Boot Actuator `/actuator/health`로 JPA, MinIO 연결 상태를 포함한 전체 헬스 체크. ai-serving과 달리 모델 로딩 같은 무거운 초기화가 없어 initialDelay를 짧게 설정.

</details>

<br>

---

<details>
<summary><h3>11. 한계 및 개선 방향</h3></summary>
<br>

| 항목 | 현재 상태 | 개선 방안 |
|---|---|---|
| GlobalExceptionHandler 부재 | `AiServerException`이 500으로만 떨어짐, 에러 원인 구분 불가 | `@ControllerAdvice` 도입, 에러 코드/메시지 표준화 |
| export API 애플리케이션 레벨 필터링 | DB에서 날짜 범위 전체 가져온 후 Java 스트림 필터 | `@Query`에 prediction 조건 추가해 DB 레벨 필터링으로 전환 |
| `/wafer/records` Entity 직접 반환 | 내부 구조 노출, 불필요한 필드 포함 | DTO 변환 적용 (`AiRecordResponseDto::from` 패턴 통일) |
| 비동기 처리 미구현 | MinIO 업로드 + AI 추론 동기 직렬 처리 → MinIO 병목 | `@Async` 또는 메시지 큐로 업로드/추론 분리, p95 개선 가능 |
| Fallback 미구현 | CB OPEN 시 500 반환 | 도메인 특성상 현재 명시적 실패가 적합, 필요 시 상태 코드 503 분리 검토 |
| CORS 와일드카드 | `allowedMethods("*")`, `allowedHeaders("*")` | 운영 전환 시 명시적 메서드/헤더 목록으로 제한 |

</details>



<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [AI Serving 구현](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/AI-Model-Serving-&-Inference-Pipeline) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [Frontend 구현](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Frontend-Interface-Implementation) |
