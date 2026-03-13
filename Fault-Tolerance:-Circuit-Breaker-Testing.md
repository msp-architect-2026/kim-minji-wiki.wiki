




AI 서빙 장애 시 백엔드가 최대 60초 대기 후 강제 실패 처리되는 문제를 해결하기 위해 Resilience4j Circuit Breaker를 도입했다. 이 문서는 구현 내용과 실제 장애 주입을 통한 동작 검증 결과를 기록한다.



<details>
<summary><h3>도입 배경</h3></summary>

3단계 HPA 부하테스트에서 AI 서빙 타임아웃 시 백엔드 스레드가 60초 동안 점유되는 연쇄 장애 구조가 확인됐다. Circuit Breaker 없이는 AI 서버 장애가 백엔드 전체로 전파되는 구조였다.

</details>

<details>
<summary><h3>설정값</h3></summary>

```yaml
# application.properties (backend)
resilience4j:
  circuitbreaker:
    instances:
      aiAnalysis:
        sliding-window-type: COUNT_BASED
        sliding-window-size: 10
        failure-rate-threshold: 50
        wait-duration-in-open-state: 30s
        permitted-number-of-calls-in-half-open-state: 3
        automatic-transition-from-open-to-half-open: true
  timelimiter:
    instances:
      aiAnalysis:
        timeout-duration: 10s
```

| 설정값 | 의미 |
|---|---|
| sliding-window-size | 최근 10건 기준 판단 |
| failure-rate-threshold | 실패율 50% 초과 시 OPEN |
| wait-duration-in-open-state | OPEN 유지 시간 30s |
| permitted-number-of-calls-in-half-open-state | HALF_OPEN 테스트 건수 3 |
| timeout-duration | AI 서버 응답 타임아웃 (기존 60s → 10s) |

</details>

<details>
<summary><h3>구현 방식</h3></summary>

`AiAnalysisService`에 `CircuitBreakerRegistry`를 직접 주입해 AI 서빙 호출을 `CircuitBreaker.decorateCallable()`로 래핑했다. `@PostConstruct`로 상태 전환 이벤트 리스너를 등록해 CLOSED / OPEN / HALF_OPEN 전환 시점을 로그로 추적할 수 있도록 했다.

</details>

<details>
<summary><h3>장애 주입 테스트</h3></summary>

**테스트 방법**

```bash
# k3s-cp1에서 - ai-serving 강제 장애 유발
kubectl scale deployment ai-serving-ai-serving -n ai-serving --replicas=0

# 맥북에서 - 이미지 업로드 반복 요청으로 Circuit Breaker 동작 확인
for i in {1..15}; do
  curl -s -X POST http://api.wafer.local:32088/ai/predict \
    -F "file=@/Users/mjkim/Desktop/wafer_images/Near-full/Near-full_508.png" \
    | jq .
  sleep 1
done

# backend 로그에서 Circuit Breaker 상태 전환 확인
kubectl logs -n application deployment/backend-backend -f | grep "Circuit Breaker"

# ai-serving 복구
kubectl scale deployment ai-serving-ai-serving -n ai-serving --replicas=1
```

**상태 전환 로그**

```
09:35:40 - Circuit Breaker 상태 변화: CLOSED → OPEN   (실패율 50% 초과)
09:35:44 - Circuit Breaker OPEN 상태 - AI 서버 요청 차단됨
09:35:49 - Circuit Breaker OPEN 상태 - AI 서버 요청 차단됨
09:36:10 - Circuit Breaker 상태 변화: OPEN → HALF_OPEN (30초 경과 자동 전환)
           ai-serving 복구 후 추론 성공 → CLOSED 전환
```

**HALF_OPEN 재진입 로그 (Cold Start 지연 시)**

```
09:56:11 - OPEN → HALF_OPEN
09:56:14 - HALF_OPEN에서 ai-serving으로 요청 전송
09:57:06 - HALF_OPEN → OPEN (Cold Start로 10s 타임아웃 초과)
09:57:36 - OPEN → HALF_OPEN (30초 후 재전환)
```

HALF_OPEN에서 요청을 보냈으나 새 pod가 Cold Start 중이라 10초 타임아웃 초과 → 다시 OPEN 전환 → 30초 대기 → 재시도 사이클이 반복됐다. 이게 p95 급등의 직접 원인이었다. Readiness Probe 강화로 모델 로딩 완료 전까지 트래픽이 유입되지 않도록 보장하면서 이 문제가 해소됐다.

</details>

<details>
<summary><h3>개선 효과</h3></summary>

| 항목 | 구현 전 | 구현 후 |
|---|---|---|
| AI 장애 시 대기시간 | 최대 60s | 즉시 실패 |
| 장애 전파 방식 | 백엔드 스레드 점유 | OPEN 상태로 격리 |
| 자동 복구 | 없음 | HALF_OPEN → CLOSED 자동화 |
| 타임아웃 | 60s | 10s |

</details>



<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [HPA 검증](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Horizontal-Pod-Autoscaler-(HPA)-Validation) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [Readiness Probe 검증](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Liveness-&-Readiness-Probe-Verification) |
