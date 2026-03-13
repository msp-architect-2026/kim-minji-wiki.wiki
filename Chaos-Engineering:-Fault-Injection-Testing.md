
이 문서는 ai-serving 장애 시나리오에서 **Circuit Breaker**와 **Readiness Probe**가 시스템을 어떻게 보호하는지 검증한 결과를 기록한다.




<details>
<summary><h3>시나리오: ai-serving 전체 장애</h3></summary>

### 테스트 방법

```bash
# k3s-cp1에서 - ai-serving 강제 종료
kubectl scale deployment ai-serving-ai-serving -n ai-serving --replicas=0

# 장애 상태 확인
kubectl get pods -n ai-serving

# 맥북에서 - 추론 요청 반복
for i in {1..15}; do
  echo "=== 요청 $i ==="
  curl -s -X POST http://api.wafer.local:32088/ai/predict \
    -F "file=@/Users/mjkim/Desktop/wafer_images/Near-full/Near-full_508.png" \
    | jq .
  sleep 1
done
```

</details>

---

<details>
<summary><h3>Circuit Breaker 동작 확인</h3></summary>

### 로그 모니터링

```bash
kubectl logs -n application deployment/backend-backend -f | grep -E "Circuit Breaker|ERROR"
```

### 기대 동작

| 단계 | 상태 | 설명 |
|---|---|---|
| 초기 요청 | CLOSED | AI 서버 연결 실패 → 에러 응답 |
| 5건 실패 시 | CLOSED → OPEN | 실패율 50% 초과 → 즉시 차단 시작 |
| OPEN 상태 | OPEN | 요청 즉시 차단, AI 서버 접근 없이 빠른 실패 반환 |
| 30초 후 | OPEN → HALF_OPEN | 자동 전환 |
| 복구 후 3건 성공 | HALF_OPEN → CLOSED | 정상화 |

### 실제 결과

```
09:35:40 - CLOSED → OPEN      (실패율 50% 초과, 약 5건 실패 후)
09:35:44 - OPEN 상태 요청 즉시 차단 확인
09:36:10 - OPEN → HALF_OPEN   (30초 후 자동 전환)
```

> 📸 스크린샷: 장애 주입 후 backend 에러 로그 및 Circuit Breaker 상태 전환 캡처 여기에 첨부

</details>

---

<details>
<summary><h3>ai-serving 복구</h3></summary>

### 복구 명령어

```bash
# k3s-cp1에서
kubectl scale deployment ai-serving-ai-serving -n ai-serving --replicas=1

# pod Ready 전환 대기 (모델 로딩 포함 약 79초)
kubectl get pods -n ai-serving -w

# 복구 후 추론 요청 확인
curl -s -X POST http://api.wafer.local:32088/ai/predict \
  -F "file=@/Users/mjkim/Desktop/wafer_images/Near-full/Near-full_508.png" \
  | jq .
```

### 복구 흐름

1. pod 기동 시작
2. MinIO에서 모델 다운로드 (약 10초)
3. `/health` 503 반환 → Readiness Probe 실패 → NotReady 유지
4. 모델 로딩 완료 → `/health` 200 반환 → Ready 전환
5. Circuit Breaker HALF_OPEN에서 테스트 요청 성공 → CLOSED 전환
6. 정상 트래픽 처리 재개

> 📸 스크린샷: 복구 후 `kubectl get pods -n ai-serving` 정상 상태 캡처 여기에 첨부

</details>

---

<details>
<summary><h3>테스트 결과 요약</h3></summary>

| 검증 항목 | 기대 동작 | 실제 결과 | 판정 |
|---|---|---|---|
| Circuit Breaker OPEN 전환 | 실패율 50% 초과 시 차단 | 5건 실패 후 즉시 차단 | ✅ |
| OPEN 상태 빠른 실패 | AI 서버 접근 없이 즉시 에러 반환 | 즉시 차단 확인 | ✅ |
| HALF_OPEN 자동 전환 | 30초 후 자동 전환 | 30초 후 전환 확인 | ✅ |
| 복구 후 CLOSED 전환 | 3건 성공 시 정상화 | 복구 후 CLOSED 전환 확인 | ✅ |
| Readiness Probe 보호 | 모델 로딩 중 트래픽 차단 | NotReady 유지 79초 확인 | ✅ |

</details>



<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [Readiness Probe 검증](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Liveness-&-Readiness-Probe-Verification) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [백업 및 복구 테스트](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Backup-&-Restoration-Reliability-Test) |
