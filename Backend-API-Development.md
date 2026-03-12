

Spring Boot 기반 REST API 서버.

웨이퍼 이미지 업로드 → MinIO 저장 → AI 서빙 호출 → MySQL 저장까지의  
**동기 파이프라인 오케스트레이션 레이어** 역할을 한다.

AI 서빙 장애 시 **Circuit Breaker**로 장애 전파를 차단한다.

<br>

<details>
<summary><h3>1. 기술 스택</h3></summary>

| 라이브러리 | 버전 | 용도 |
|---|---|---|
| Spring Boot | 3.3.4 | 프레임워크 |
| Spring Data JPA | Boot 관리 | MySQL ORM |
| Spring Web MVC | Boot 관리 | REST API |
| Spring Actuator | Boot 관리 | 헬스체크 / 메트릭 |
| Micrometer Prometheus | Boot 관리 | Prometheus |
| resilience4j | 3.1.2 | Circuit Breaker |
| aws-java-sdk-s3 | 1.12.603 | MinIO 접근 |
| mysql-connector-j | Boot 관리 | MySQL 드라이버 |
| Lombok | - | 코드 단순화 |
| Java | 17 | 런타임 |

### AWS SDK v1 선택 이유

MinIO는 S3 호환 API를 제공한다.

AWS SDK v2보다

```
설정 단순
MinIO 호환성 안정
```

장점이 있어 v1을 선택했다.

</details>

<br>

<details>
<summary><h3>2. 패키지 구조</h3></summary>

```
com.minjikim.codecobainbackend
├ controller
├ service
├ repository
├ entity
├ dto
├ exception
├ util
└ config
```

### Controller

```
AiPredictionController
AiRecordController
StatsController
```

### Service

```
AiAnalysisService
WaferImageService
StatsService
```

### Util

```
MinioUploader
ImageFileValidator
```

</details>

<br>

<details>
<summary><h3>3. AI 추론 API</h3></summary>

```
POST /ai/predict
```

Request

```
multipart/form-data
file
```

Response

```json
{
 "id":1,
 "prediction":"Edge-Ring",
 "confidence":0.97
}
```

### 처리 흐름

```
파일 검증
→ MinIO 업로드
→ AI 서버 호출
→ MySQL 저장
→ 결과 반환
```

구체적 흐름

```
1 ImageFileValidator.validate()
2 MinioUploader.upload()
3 AiAnalysisService.analyze()
4 WaferImageService.save()
5 Response 반환
```

### 예외 처리

| 예외 | HTTP |
|---|---|
| FileProcessingException | 400 |
| AiServerException | 500 |
| InvalidAiResponseException | 500 |

현재 GlobalExceptionHandler가 없어 일부 예외는 Spring 기본 500으로 처리된다.

</details>

<br>

<details>
<summary><h3>4. 조회 API</h3></summary>

전체 목록

```
GET /wafer/records
```

페이지 조회

```
GET /wafer/records/pages
```

단건 조회

```
GET /wafer/records/{id}
```

CSV Export

```
GET /wafer/records/export
```

### 페이지네이션 전략

search 파라미터 없음

```
ContainingIgnoreCase
```

search 존재

```
Prediction 정확히 일치
```

주의점

search가 없을 때

```
keyword ""
```

으로 쿼리를 수행한다.

</details>

<br>

<details>
<summary><h3>5. 통계 API</h3></summary>

전체 통계

```
GET /wafer/stats
```

일별 통계

```
GET /wafer/stats/daily
```

결함 분포

```
GET /wafer/stats/defect-distribution
```

Response 예시

```json
{
 "totalCount":1200,
 "defectCount":230,
 "defectRate":19.1
}
```

</details>

<br>

<details>
<summary><h3>6. Circuit Breaker</h3></summary>

### 설계 배경

부하 테스트 중

```
AI 서버 장애
→ backend 60초 대기
→ 스레드 고갈
→ 연쇄 장애
```

문제가 발생했다.

따라서

```
빠른 실패 (Fail Fast)
```

전략을 채택했다.

### 구현

Resilience4j CircuitBreaker 사용.

```java
CircuitBreaker.decorateCallable(
    circuitBreaker,
    () -> callAiServer(objectKey)
)
```

### 설정

```yaml
sliding-window-size: 10
failure-rate-threshold: 50
wait-duration-in-open-state: 30s
timeout-duration: 10s
```

### 상태 전환

```
CLOSED
→ 실패율 증가
OPEN
→ 30초 대기
HALF_OPEN
→ 테스트 요청
→ 성공 → CLOSED
→ 실패 → OPEN
```

### Cold Start 문제

AI Pod가 새로 뜨면

```
모델 다운로드 (80초)
```

동안 요청이 실패한다.

이로 인해

```
HALF_OPEN → OPEN 반복
```

현상이 발생했다.

Readiness Probe 강화로 해결했다.

</details>

<br>

<details>
<summary><h3>7. Repository 설계</h3></summary>

메서드 기반 쿼리

```java
findByPredictionContainingIgnoreCaseOrderByCreatedAtDesc
```

JPQL 쿼리

```java
SELECT AVG(w.confidence)
```

JPQL을 사용한 이유

```
정렬 명시
쿼리 의도 명확화
```

</details>

<br>

<details>
<summary><h3>8. CORS 설정</h3></summary>

허용 Origin

```
localhost
app.wafer.local
```

설정

```java
.allowedOrigins(...)
.allowedMethods("*")
.allowedHeaders("*")
```

운영 환경에서는

```
method 제한
header 제한
```

이 필요하다.

</details>

<br>

<details>
<summary><h3>9. 메트릭 구조</h3></summary>

메트릭 수집 구조

```
Spring Actuator
→ /actuator/prometheus
→ Prometheus
→ Grafana
```

수집 항목

```
http_server_requests_seconds
circuitbreaker_state
circuitbreaker_calls
```

Grafana 주요 지표

```
요청 처리율
평균 응답시간
에러율
```

</details>

<br>

<details>
<summary><h3>10. 빌드 및 배포</h3></summary>

로컬 빌드

```bash
./gradlew bootJar
```

CI/CD

```
GitLab CI
→ kaniko 이미지 빌드
→ Helm values 업데이트
→ ArgoCD 배포
```

브랜치 전략

| 브랜치 | build | deploy |
|---|---|---|
| develop | O | X |
| main | O | O |

</details>

<br>

<details>
<summary><h3>11. Dockerfile</h3></summary>

멀티 스테이지 빌드

```dockerfile
FROM eclipse-temurin:17-jdk-jammy
```

JVM 메모리 설정

```
-XX:MaxRAMPercentage=75
```

컨테이너 메모리 limits에 맞춰 자동 계산된다.

</details>

<br>

<details>
<summary><h3>12. Probe 설정</h3></summary>

Readiness

```
/actuator/health
```

초기 지연

```
10초
```

Liveness

```
20초
```

Spring Actuator가

```
DB
MinIO
```

연결 상태까지 포함해 체크한다.

</details>

<br>

<details>
<summary><h3>13. 한계 및 개선 방향</h3></summary>

| 문제 | 현재 상태 | 개선 |
|---|---|---|
| GlobalExceptionHandler 없음 | 에러 구분 어려움 | ControllerAdvice 도입 |
| export API | 애플리케이션 필터 | DB 필터 |
| Entity 직접 반환 | 내부 구조 노출 | DTO 적용 |
| 동기 파이프라인 | MinIO 병목 | 비동기 처리 |
| Fallback 없음 | 500 반환 | 필요 시 503 분리 |
| CORS 와일드카드 | 보안 약함 | 명시적 제한 |

</details>