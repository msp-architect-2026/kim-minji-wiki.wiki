

<details>
<summary><h3>개요</h3></summary>

<br>

ai-serving은 CPU 사용률 기반 HPA를 적용해 트래픽 급증 시 자동으로 pod를 확장한다.
이 문서는 실제 부하 조건에서 HPA 스케일아웃/스케일다운이 설계대로 동작하는지 검증한 과정을 기록한다.

</details>

<details>
<summary><h3>HPA 설정</h3></summary>

<br>

```yaml
# ai-serving values.yaml
autoscaling:
  enabled: true
  minReplicas: 1
  maxReplicas: 4
  targetCPUUtilizationPercentage: 70
```

| 항목 | 값 |
|---|---|
| 트리거 메트릭 | CPU 사용률 70% 초과 |
| 최소 pod | 1개 |
| 최대 pod | 4개 |
| CPU requests | 500m |
| CPU limits | 1500m |
| Memory requests | 1Gi |
| Memory limits | 3Gi |

</details>

<details>
<summary><h3>검증 방법</h3></summary>

<br>

```bash
# 맥북에서 - HPA 부하 테스트 실행
k6 run /tmp/wafer_hpa_test.js

# k3s-cp1에서 - 별도 터미널로 실시간 모니터링
watch -n 5 kubectl get hpa -n ai-serving

# 스케일아웃 이벤트 상세 확인
kubectl describe hpa ai-serving-ai-serving -n ai-serving

# pod 수 변화 실시간 확인
watch -n 3 kubectl get pods -n ai-serving
```

</details>

<details>
<summary><h3>스케일아웃 타임라인</h3></summary>

<br>

| 시각 | 이벤트 | pod 수 | 비고 |
|---|---|---|---|
| 16:56 | 테스트 시작 전 | 1개 | 정상 대기 |
| 16:58~16:59 | 부하 시작, 첫 에러 발생 | 1개 | CPU 70% 초과 감지 시작 |
| ~17:00 | HPA 스케일아웃 트리거 | 1→3개 | CPU 임계값 초과 |
| ~17:00 | 추가 스케일아웃 | 3→4개 | max 도달 |
| 17:00~17:04 | 새 pod Cold Start 진행 | 4개 | 모델 로딩 중 |
| ~17:04 | 4개 pod 모두 모델 로딩 완료 | 4개 | 응답시간 안정화 시작 |
| ~17:07 | 부하 해소, 스케일다운 | 4→2→1개 | 자동 스케일다운 완료 |

> 스케일아웃 트리거부터 완전 안정화까지 약 **5분** 소요

<!-- 📸 스크린샷: kubectl describe hpa 출력 결과 여기에 첨부 -->
<!-- 📸 스크린샷: Grafana pod 수 변화 + CPU 그래프 여기에 첨부 -->

</details>

<details>
<summary><h3>스케일아웃 전후 응답시간 변화</h3></summary>

<br>

Backend 평균 응답시간 기준 (Grafana 측정값)

| 구간 | 시각 | 평균 응답시간 | 상태 |
|---|---|---|---|
| 부하 전 | 16:56~16:58 | ~0ms | 정상 |
| 부하 시작 | 16:59 | 10~30ms | 에러 발생 시작 |
| 스케일아웃 진행 중 | 17:00~17:01 | 70~200ms | Cold Start 지연 |
| Cold Start 피크 | 17:02~17:04 | 200~290ms | 응답시간 최고점 |
| 스케일아웃 완료 | 17:04~ | ~0ms | 완전 안정화 |

</details>

<details>
<summary><h3>리소스 사용량 (피크 기준)</h3></summary>

<br>

| 항목 | 수치 |
|---|---|
| ai-serving CPU 피크 | 1.8 core (4개 pod 합산) |
| ai-serving 메모리 피크 | 1.75 GiB |
| ai-serving 메모리 (테스트 후) | 499 MiB (자동 해제) |

</details>

<details>
<summary><h3>검증 결과</h3></summary>

<br>

HPA 자동 스케일아웃/스케일다운 자체는 설계대로 정상 동작했다.
다만 두 가지 한계가 확인됐다.

**① Cold Start 지연 (5분)**

새 pod 기동 시마다 MinIO에서 533MB 모델을 다운로드한다. 스케일아웃 트리거부터 새 pod가 실제로 트래픽을 처리할 수 있게 되기까지 약 5분이 소요됐다. 기존 Readiness Probe가 모델 로딩 완료 여부를 체크하지 않아 Cold Start 중인 pod에 트래픽이 유입되는 문제도 함께 발생했다.

→ Readiness Probe 강화로 개선. Readiness Probe 검증 참조

**② 동시 Cold Start로 인한 MinIO 병목**

스케일아웃 시 새 pod 3개가 동시에 MinIO wafer-model 버킷에 접근해 533MB 모델을 다운로드하면서 MinIO 연결 타임아웃이 발생했다. 이 구간에 기존 1개 pod가 전체 부하를 감당해 p95가 급등했다.

</details>


<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [부하 테스트](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Load-Testing-&-Benchmarking) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [Circuit Breaker 검증](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Fault-Tolerance:-Circuit-Breaker-Testing) |
