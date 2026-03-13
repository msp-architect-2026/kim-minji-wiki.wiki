
HPA 스케일아웃 시 새 pod가 모델 로딩 완료 전에 Ready 상태로 전환되어 트래픽을 받는 문제를 해결하기 위해 Readiness Probe를 강화했다.  
이 문서는 문제 정의, 개선 내용, 검증 결과를 기록한다.



<br>

<details>
<summary><h3>문제 정의</h3></summary>

기존 `/health` 엔드포인트는 서버 기동 즉시 `200`을 반환했다.  
pod가 Ready 상태로 전환된 후에도 모델이 메모리에 없어 첫 요청 시 MinIO에서 **533MB 다운로드**가 발생하는 구조였다.

```python
# 기존 코드 - 문제 있음
@app.get("/health")
def health():
    return {"status": "UP"}  # 모델 로딩 상태 무관하게 항상 200
```

**영향:**

- Cold Start 중인 pod에 트래픽 유입 → 첫 요청 **9.77초 지연**
- Circuit Breaker `HALF_OPEN` 시 Cold Start pod로 요청 → 10초 타임아웃 → 다시 `OPEN` 전환 반복

</details>

<br>

<details>
<summary><h3>개선 내용</h3></summary>

**app.py 변경**

```python
# 개선 후 - FastAPI lifespan으로 startup 시 모델 미리 로딩
from contextlib import asynccontextmanager

model_ready = False

@asynccontextmanager
async def lifespan(app: FastAPI):
    global model_ready
    logger.info("startup: 모델 로딩 시작")
    get_model()  # MinIO에서 모델 다운로드 + 메모리 로드
    model_ready = True
    logger.info("startup: 모델 로딩 완료")
    yield

@app.get("/health")
def health():
    if not model_ready:
        raise HTTPException(status_code=503, detail="Model not ready")
    return {"status": "UP"}
```

**values.yaml Probe 설정 변경**

```yaml
# ai-serving values.yaml
readinessProbe:
  httpGet:
    path: /health
    port: 8000
  initialDelaySeconds: 60   # 30s → 60s (동시 다운로드 여유 확보)
  periodSeconds: 10          # 15s → 10s (더 자주 체크)
  failureThreshold: 12       # 6   → 12  (최대 120s 대기 허용)

livenessProbe:
  httpGet:
    path: /health
    port: 8000
  initialDelaySeconds: 120  # 60s → 120s (readiness보다 여유 있게)
  periodSeconds: 30
  failureThreshold: 6
```

> `initialDelaySeconds: 60`으로 설정한 이유:  
> HPA 스케일아웃 시 새 pod 3개가 동시에 MinIO에서 533MB를 다운로드하는 상황을 고려했다.  
> 단일 다운로드는 약 10초이나, 동시 다운로드 시 MinIO 대역폭 경합으로 지연될 수 있다.

</details>

<br>

<details>
<summary><h3>검증</h3></summary>

**검증 명령어**

```bash
# pod 재시작 후 Ready 전환 시간 측정
kubectl rollout restart deployment/ai-serving-ai-serving -n ai-serving

# NotReady 상태 확인
kubectl get pods -n ai-serving -w

# Ready 전환 시각 확인
kubectl get pod <pod-name> -n ai-serving \
  -o jsonpath='{.status.conditions[?(@.type=="Ready")].lastTransitionTime}'

# 모델 로딩 로그 확인
kubectl logs -n ai-serving deployment/ai-serving-ai-serving -f
```

**검증 결과**

```
# pod 기동 로그
startup: 모델 로딩 시작
Downloading model from MinIO: wafer-model/wafer_defect_model.h5
Model downloaded to /tmp/wafer_defect_model.h5
Model loaded successfully
startup: 모델 로딩 완료
GET /health → 200 OK  ← 로딩 완료 후에만 200 반환
```

```bash
# Ready 전환 시각
kubectl get pod ai-serving-ai-serving-68ffccb5c8-rwb7c -n ai-serving \
  -o jsonpath='{.status.conditions[?(@.type=="Ready")].lastTransitionTime}'
→ 2026-03-10T11:08:39Z
# pod 기동부터 Ready까지 약 79초
```

모델 로딩 완료 후에만 `/health` `200` 반환 → Readiness Probe 통과 → Ready 전환 → 트래픽 수신 구조 확인 완료.

<!-- 📸 스크린샷: kubectl get pods -w 출력 (NotReady → Ready 전환 과정) 여기에 첨부 -->

</details>



<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [Circuit Breaker 검증](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Fault-Tolerance:-Circuit-Breaker-Testing) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [장애 주입 테스트](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Chaos-Engineering:-Fault-Injection-Testing) |
