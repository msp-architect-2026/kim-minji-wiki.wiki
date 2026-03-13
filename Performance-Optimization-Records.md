
### 개요

부하테스트 결과를 기반으로 두 가지 구조적 문제를 개선했다. 각 개선 사항의 배경, 구현 내용, 전후 비교를 기록한다.


<details>
<summary><h3>개선 1: Circuit Breaker 도입</h3></summary>

<br>

### 배경

AI 서빙 타임아웃 시 백엔드가 60초 대기 후 강제 실패. 스레드 점유로 인한 연쇄 장애가 발생했다.

### 구현

- Resilience4j Circuit Breaker 적용
- 타임아웃 60s → 10s 단축

### 전후 비교 (30VU 부하 기준)

| 항목 | 구현 전 | CB 구현 후 |
|---|---|---|
| 에러율 | 3.4% | 20.88% |
| 평균 응답시간 | 2,290ms | 1,880ms |
| 최대 응답시간 | 60s | 60s |
| AI 장애 시 대기 | 60s | 즉시 실패 |

> **에러율이 오른 이유**: 타임아웃 60s → 10s 단축으로 빠른 실패 처리가 늘어난 측정 방식 차이다. 실제 사용자 체감 대기시간은 크게 줄었다.

</details>



<details>
<summary><h3>개선 2: Readiness Probe 강화</h3></summary>

<br>

### 배경

모델 로딩 완료 전 pod가 Ready 상태로 전환돼 Cold Start 트래픽이 유입되는 문제가 발생했다.

### 구현

- FastAPI lifespan으로 startup 시 모델 preload
- `/health` 엔드포인트에 모델 상태 체크 추가
- Readiness Probe 설정값 조정

### 전후 비교 (30VU 부하 기준)

| 항목 | CB만 | CB+Readiness |
|---|---|---|
| 에러율 | 20.88% | 0.82% ✅ |
| 가용성 | ❌ | 99.17% ✅ |
| 최대 응답시간 | 60s | 12.22s |
| 에러 패턴 | 길게 지속 | 단일 피크 후 즉시 수렴 |

</details>



<details>
<summary><h3>3단계 비교 종합</h3></summary>

<br>

### 전체 지표 비교

| 항목 | 구현 전 | CB 구현 후 | CB+Readiness 후 |
|---|---|---|---|
| 총 요청 수 | 2,032건 | 2,442건 | 1,818건 |
| 성공률 | 96.6% | 79.1% | 99.17% ✅ |
| 에러율 | 3.4% | 20.88% | 0.82% ✅ |
| 평균 응답시간 | 2,290ms | 1,880ms | 2,410ms |
| p95 | 1,240ms | 3,460ms | 9,060ms |
| 최대 응답시간 | 60s | 60s | 12.22s |
| ai-serving 메모리 피크 | 1.75 GiB | 2.54 GiB | 1.75 GiB |

### p95 지속 상승 원인

30VU 고부하 + 동시 Cold Start 구간에서 새 pod 4개가 동시에 MinIO에서 533MB 모델을 다운로드하는 병목이 해소되지 않았기 때문이다. 이 구간 동안 기존 1개 pod가 전체 부하를 감당한다.

비동기 처리 도입으로 개선 가능하나 이번 범위에서는 미구현.

<!-- 📸 스크린샷: 3단계 비교 Grafana 응답시간 그래프 여기에 첨부 -->

</details>


<br>
<br>
<br>
<br>


---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [백업 및 복구 테스트](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Backup-&-Restoration-Reliability-Test) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [트러블슈팅](https://github.com/msp-architect-2026/kim-minji/wiki/Troubleshooting) |
