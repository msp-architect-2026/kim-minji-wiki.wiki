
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

<details>
<summary><h3>개선 3: MES 검사 상태 전이 경로의 SQL 왕복 축소 (#255 → #257)</h3></summary>

<br>

### 배경 — 후보 3개 중 실제 병목을 측정으로 고르기

코드 분석에서 DB 성능 저하 후보 3개를 찾았고, 개선 전에 Baseline부터 측정했다. 운영 helm limit과 같은 자원 제한(backend 1CPU/1Gi, MySQL 1CPU/1Gi), AI는 고정 응답 stub(AI CPU 포화가 DB 병목을 가리지 않도록), Lot 8,000 / 웨이퍼 20만 / 이력·이벤트 각 80만 행 시드, 60초 고정 도착률.

| 후보 | 측정 | Baseline 결과 | 판단 |
|---|---|---|---|
| ① Track-In: `IDENTITY`라 JDBC 배치가 꺼져 웨이퍼 25장 = INSERT 25회 | 웨이퍼 1·13·25장 Lot, TrackIn 5~40/s | 1장 vs 25장 p95 차이 1~2ms. 초당 INSERT 1,000건에서도 TrackIn p95 6.4ms | 병목 아님 → 미개선 |
| ② 같은 Lot 동시 요청의 `SELECT ... FOR UPDATE` 대기 | 동시 Lot 수 50·5·1, 한 Lot에 몰린 검사 + 다른 Lot 저부하 | 한 Lot에 80/s까지 잠금 대기 평균 2ms, 커넥션 대기 0. 120/s에서만 대기 트랜잭션이 pool(10)을 채워 무관한 Lot p99가 1초대 | 비현실적 집중에서만 발생 → 기록 |
| **③ 검사 상태 전이** | Lot 분산 검사 10~200/s | **검사 1건당 SQL 35문장, commit 4회.** 160/s부터 backend CPU 최대 95%, Hikari 대기, 반복 누락 → 처리 한계 | **개선 대상** |

### 원인 — 검사 1건의 실제 SQL (general_log + statement digest)

```
SELECT inspection WHERE idempotency_key=?                          (트랜잭션 밖)
[tx1] SET autocommit=0 / SELECT wafer JOIN lot / INSERT inspection / UPDATE wafer
      / INSERT event(RECEIVED) / UPDATE inspection(traceId) / COMMIT / SET autocommit=1
      ── MinIO 업로드 ──
[tx2] SET / SELECT inspection / SELECT wafer / INSERT event(UPLOADED) / UPDATE inspection / COMMIT / SET
[tx3] SET / SELECT inspection / SELECT wafer / INSERT event(INFERRING) / UPDATE inspection / COMMIT / SET
      ── AI 호출 ──
[tx4] SET / SELECT lot_id / SELECT lot FOR UPDATE / SELECT inspection / SELECT wafer / INSERT event
      / UPDATE inspection / UPDATE wafer / SELECT COUNT GROUP BY / UPDATE lot / COMMIT / SET
```

| 낭비 | 원인 |
|---|---|
| `SET autocommit` 8문장 | Hikari auto-commit 기본값 true → 트랜잭션마다 끄고 켬 |
| tx2·tx3 분리 | 업로드 완료와 추론 시작 사이에 외부 호출이 없는데 트랜잭션이 따로 → 조회 2회·UPDATE 1회·COMMIT 1회 중복 |
| INSERT 직후 UPDATE | `saveAndFlush` 뒤에 traceId를 넣어 dirty → 전체 컬럼 UPDATE 1회 추가 |
| inspection·wafer 따로 조회 | 지연 로딩 |

### 구현

| 변경 | 문장 수 |
|---|---|
| 업로드 완료·추론 시작을 한 트랜잭션으로 (전이 이벤트 2건은 그대로 기록) | 35 → |
| traceId를 생성자에서 넣어 INSERT 직후 UPDATE 제거 | |
| inspection + wafer fetch join, 재전송 확인을 검사 시작 트랜잭션 안으로 | → 25 |
| `spring.datasource.hikari.auto-commit=false` + `hibernate.connection.provider_disables_autocommit=true` | 25 → **19** |

**트레이드오프**: autocommit=false에서는 트랜잭션 밖 쓰기가 커밋되지 않고 커넥션 반납 시 롤백된다. 운영 코드에는 트랜잭션 밖 쓰기가 없고(JPA `@Modifying`은 트랜잭션 없이 실행하면 예외), 테스트의 `JdbcTemplate` 쓰기 6곳을 `TransactionTemplate`으로 감쌌다.

### 측정 방법 — 환경 노이즈를 걸러내기까지

처음 순차 측정은 결론을 낼 수 없었다. 같은 jar인데 실행할수록 p95가 수십 배 나빠졌다.

| 함정 | 근거 | 대응 |
|---|---|---|
| AI stub이 지연의 66%를 차지 | 응답 헤더·본문을 따로 write → Nagle + 지연 ACK로 약 40ms | `TCP_NODELAY`, 한 번에 write |
| stub listen backlog 5 | 동시 새 연결 200개 중 29개 리셋 → 서킷 브레이커 OPEN | backlog 1024 |
| MySQL 컨테이너가 메모리 한도(1Gi)에 닿음 | COMMIT 평균 0.9 → 9.6ms. `memory.events max` 2.5만 회, direct reclaim 239만 회 | 매 측정 전 DB 스냅샷 복원 |
| 막 띄운 JVM(1CPU)에 목표 부하 | backend CPU 99%, p95 5초 | 40/s로 60초 예열 |
| 호스트(Mac) 앱 부하 | 같은 조건에서도 실행 간 편차 큼 | 개선 전후를 **번갈아** 3회씩, 같은 시간대 쌍끼리 비교 |

### 전후 비교

**① 부하·환경과 무관한 지표** (모든 실행에서 같은 값)

| 지표 (검사 1건당) | 개선 전 | 개선 후 | 변화 |
|---|---|---|---|
| SQL 문장 | 35 | **19** | **-46%** |
| `SET autocommit` | 8 | 0 | -100% |
| COMMIT | 4 | 3 | -25% |
| binlog 바이트 | 4,150 | 3,060 | -26% |

**② 같은 시간대 쌍 비교** (stub AI, 60초, 1~3회차는 개선 전 → 개선 후 순서로 연속 측정)

| 조건 | 지표 | 1회차 | 2회차 | 3회차 |
|---|---|---|---|---|
| 80/s (여유) | MySQL CPU % | 24.1 → 19.6 | 21.4 → 14.5 | 17.2 → 14.2 |
| | p95 ms | 25 → 33 | 19 → 10 | 12 → 20 |
| 120/s | MySQL CPU % | 39.5 → 31.5 | 38.0 → 18.9 | 24.8 → 19.1 |
| | p95 ms | 219 → 288 | 445 → **11** | 21 → 21 |
| 160/s (Baseline 한계) | MySQL CPU % | 39.0 → 40.7 | 39.9 → 24.1 | 35.3 → 26.3 |
| | p95 ms | 736 → 2,971 | 657 → **41** | 270 → **33** |
| | Hikari 대기 최대 | 122 → 188 | 93 → 13 | 40 → 3 |

- MySQL CPU는 **12쌍 중 11쌍에서 감소** (중앙값 80/s -32%, 120/s -50%, 160/s -33%)
- 지연은 **포화 구간에서만** 차이가 난다: 160/s에서 2·3회차 p95 -94%, -88%. 여유 구간(80/s)은 차이 없음
- 1회차는 두 jar 모두 backend CPU 70~97%로 호스트 부하가 큰 구간이었다 (개선 후 쪽이 더 나쁨) — 단일 측정이었다면 반대 결론을 냈을 것
- 한 Lot에 몰린 검사(②번 후보)는 Lot 잠금 직렬화가 지배해 이번 개선으로 뚜렷한 차이가 없었다 (목표 외)

**③ 기여도 분해** (개선 jar에서 autocommit 설정만 원래대로, 2회)

| | SQL/건 | 120/s p95 | 160/s p95 |
|---|---|---|---|
| 구조 개선만 | 25 | 22 / 23ms | 30 / 32ms |
| 구조 + autocommit | 19 | 21ms (중앙값) | 41ms (중앙값) |

문장 수는 구조 개선 10개, autocommit 6개 감소. 이 환경에서 두 변형의 지연 차이는 측정 편차 안이다 — `SET`은 서버 CPU를 거의 쓰지 않는 왕복(평균 0.02ms)이고, DB 시간의 대부분은 COMMIT(fsync)이었다.

### 정합성

모든 비교 실행에서 불변식 위반 0건 (이벤트 체인, 검사·웨이퍼·Lot 상태 일치, Lot 완료 수량, 자동 Hold 누락, 수락 요청과 DB 대조). 전체 테스트 70/70.

### 배운 점

- 후보를 코드만 보고 고르지 않고 Baseline으로 골랐다. 가장 "나빠 보이던" Track-In INSERT 25회는 실제 병목이 아니었다
- DB 경로 비용의 대부분은 문장 수가 아니라 **COMMIT(fsync)** 이었다. 문장 수보다 트랜잭션 수를 줄이는 쪽이 효과가 컸다
- 로컬 부하 테스트에서 측정 도구·환경이 만든 지연(stub Nagle, backlog, cgroup 메모리, JIT, 호스트 부하)이 실제 개선보다 컸다. 출발점을 스냅샷으로 맞추고 번갈아 반복 측정한 뒤에야 비교가 가능했다

</details>



<br>
<br>
<br>
<br>


---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [백업 및 복구 테스트](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Backup-&-Restoration-Reliability-Test) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [트러블슈팅](https://github.com/msp-architect-2026/kim-minji/wiki/Troubleshooting) |
