
<details>
<summary><h3>1. 개요</h3></summary>

<br>

이 문서는 웨이퍼 결함 탐지 시스템의 실제 부하 처리 능력을 측정하고, 병목 지점을 식별하기 위해 수행한 부하 테스트 전 과정을 기록한다.

테스트 대상은 `POST /ai/predict` 단일 엔드포인트로, 이미지 업로드 → MinIO 저장 → AI 추론 → DB 저장의 복합 I/O 파이프라인이다. 단순 API 응답시간이 아닌 **end-to-end 처리 능력**을 측정하는 것이 핵심이다.

</details>



<details>
<summary><h3>2. SLA 목표</h3></summary>

<br>

| 항목 | 목표값 | 설정 근거 |
|------|--------|-----------|
| p95 응답시간 | 500ms 이하 | 이미지 업로드 + AI 추론 + DB 저장 복합 작업 특성 반영 |
| 평균 응답시간 | 200ms 이하 | 웜업 후 기본 응답시간(84ms) 대비 2배 여유 |
| 에러율 | 1% 미만 | 산업용 시스템 기준 |
| 가용성 | 99% 이상 | 로컬 VM 3노드 환경 기준 |

</details>



<details>
<summary><h3>3. 테스트 환경</h3></summary>

<br>

### 인프라

| 노드 | 역할 | 스펙 |
|------|------|------|
| k3s-cp1 (192.168.0.57) | Control Plane, ArgoCD, Ingress | vCPU4, RAM 8G |
| k3s-w1 (192.168.0.157) | frontend, backend, mysql, minio | vCPU4, RAM 12G |
| k3s-ai2 (192.168.0.240) | ai-serving 전용 | vCPU4, RAM 8G |

### 도구 및 설정

| 항목 | 내용 |
|------|------|
| 부하 도구 | k6 (Grafana) |
| 실행 환경 | 맥북 Pro M5 (단일 클라이언트) |
| 테스트 대상 | `POST http://api.wafer.local:32088/ai/predict` |
| 요청 형식 | multipart/form-data (웨이퍼 이미지 PNG) |
| 모니터링 | Prometheus + Grafana |

### 테스트 이미지 준비

WM-811K 데이터셋에서 Kaggle 노트북으로 9개 클래스별 대표 이미지를 추출했다. 픽셀값(0,1,2)을 RGB 3채널로 변환(0→빨강/배경, 1→초록/정상, 2→파랑/결함) 후 64×64로 resize해서 PNG 저장.

```python
# Kaggle 노트북 - 클래스별 100개 샘플링 후 PNG 저장
sample_df = df.groupby('failureType').apply(
    lambda x: x.sample(n=min(len(x), 100), random_state=42)
).reset_index(drop=True)
```

추출된 이미지는 로컬 `/Users/mjkim/Desktop/wafer_images/` 에 클래스별 폴더로 저장해서 k6 스크립트에서 직접 참조했다.

</details>



<details>
<summary><h3>4. 테스트 시나리오</h3></summary>

<br>

| 단계 | 목적 | VU | sleep | 시나리오 |
|------|------|-----|-------|---------|
| 0단계 | Cold Start 검증 | 1 | - | 단건 curl |
| 1단계 | 베이스라인 측정 | 최대 10 | 0.5s | 30s 램프업 → 1분 유지 → 10s 램프다운 |
| 2단계 | 혼합 부하 테스트 | 최대 10 | 0.5s | 30s 램프업 → 1분 유지 → 10s 램프다운 |
| 3단계 | HPA 스케일아웃 검증 | 최대 30 | 0.1s | 30s 램프업 → 2분 유지 → 30s 램프다운 |

</details>



<details>
<summary><h3>5. 단계별 테스트 결과</h3></summary>

<br>

### 0단계 - Cold Start 검증

ai-serving은 모델 파일(533MB)을 컨테이너 이미지에 포함하지 않고, pod 최초 기동 시 MinIO에서 다운로드해 메모리에 로드하는 Lazy Loading 방식이다.

```bash
# pod 재시작 직후 즉시 요청
kubectl rollout restart deployment/ai-serving-ai-serving -n ai-serving

# Cold Start 측정
time curl -s -X POST http://api.wafer.local:32088/ai/predict \
  -F "file=@/Users/mjkim/Desktop/wafer_images/Near-full/Near-full_508.png" | jq .

# 웜업 후 요청
time curl -s -X POST http://api.wafer.local:32088/ai/predict \
  -F "file=@/Users/mjkim/Desktop/wafer_images/Near-full/Near-full_508.png" | jq .
```

| 구분 | 응답시간 | prediction | confidence |
|------|---------|-----------|------------|
| 최초 요청 (Cold Start) | 9.77s | Near-full | 1.0 |
| 웜업 후 요청 | 0.18s | Near-full | 1.0 |
| 개선율 | **54배** | - | - |

MinIO에서 533MB 모델 다운로드 및 메모리 로드에 약 10초 소요. 이후는 메모리에서 바로 추론하므로 0.18초로 단축된다.

> **이 Cold Start는 3단계 HPA 스케일아웃 시 새 pod 기동 때도 동일하게 발생하며, 스케일아웃 효과가 즉시 나타나지 않는 핵심 원인이다.**

---

### 1단계 - 베이스라인 테스트

단일 이미지(Near-full_508.png)를 반복 요청해 시스템 기본 처리 성능을 측정했다.

```javascript
// /tmp/wafer_test.js
import http from 'k6/http';
import { check, sleep } from 'k6';

const file = open('/Users/mjkim/Desktop/wafer_images/Near-full/Near-full_508.png', 'b');

export const options = {
  stages: [
    { duration: '30s', target: 10 },
    { duration: '1m',  target: 10 },
    { duration: '10s', target: 0 },
  ],
};

export default function () {
  const data = { file: http.file(file, 'Near-full_508.png', 'image/png') };
  const res = http.post('http://api.wafer.local:32088/ai/predict', data);
  check(res, { 'status is 200': (r) => r.status === 200 });
  sleep(0.5);
}
```

**k6 결과**

| 항목 | 수치 | SLA 목표 | 달성 |
|------|------|---------|------|
| 총 요청 수 | 1,368건 | - | - |
| 성공률 | 100% | 99% 이상 | ✅ |
| 평균 응답시간 | 84ms | 200ms 이하 | ✅ |
| p50 | 70ms | - | - |
| p90 | 135ms | - | - |
| p95 | 168ms | 500ms 이하 | ✅ |
| 최대 응답시간 | 416ms | - | - |
| 처리율 | 13.6 req/s | - | - |
| 에러율 | 0% | 1% 미만 | ✅ |

**클러스터 리소스 (피크)**

| 항목 | 수치 |
|------|------|
| CPU Utilisation | 2.79% |
| Memory Utilisation | 36.9% |
| ai-serving CPU 피크 | 0.65 core |
| ai-serving 메모리 피크 | 442 MiB |

단일 이미지 반복은 추론 패턴이 고정적이고 메모리 부담이 적어 에러 없이 안정적으로 처리됐다. **평균 84ms, 처리율 13.6 req/s가 이 시스템의 기본 성능 기준선이다.**

<!-- 📸 스크린샷: 1단계 Grafana 대시보드 (응답시간, CPU 그래프) 여기에 첨부 -->

---

### 2단계 - 혼합 부하 테스트

실제 운영환경 시뮬레이션을 위해 9개 클래스 이미지를 랜덤으로 요청했다.

```javascript
// /tmp/wafer_mixed_test.js
import http from 'k6/http';
import { check, sleep } from 'k6';

const images = [
  open('/Users/mjkim/Desktop/wafer_images/Center/Center_61.png', 'b'),
  open('/Users/mjkim/Desktop/wafer_images/Donut/Donut_101.png', 'b'),
  open('/Users/mjkim/Desktop/wafer_images/Edge-Loc/Edge-Loc_245.png', 'b'),
  open('/Users/mjkim/Desktop/wafer_images/Edge-Ring/Edge-Ring_303.png', 'b'),
  open('/Users/mjkim/Desktop/wafer_images/Loc/Loc_490.png', 'b'),
  open('/Users/mjkim/Desktop/wafer_images/none/none_833.png', 'b'),
  open('/Users/mjkim/Desktop/wafer_images/Near-full/Near-full_503.png', 'b'),
  open('/Users/mjkim/Desktop/wafer_images/Random/Random_620.png', 'b'),
  open('/Users/mjkim/Desktop/wafer_images/Scratch/Scratch_704.png', 'b'),
];
const names = [
  'Center_61.png', 'Donut_101.png', 'Edge-Loc_245.png',
  'Edge-Ring_303.png', 'Loc_490.png', 'none_833.png',
  'Near-full_503.png', 'Random_620.png', 'Scratch_704.png',
];

export const options = {
  stages: [
    { duration: '30s', target: 10 },
    { duration: '1m',  target: 10 },
    { duration: '10s', target: 0 },
  ],
};

export default function () {
  const idx = Math.floor(Math.random() * images.length);
  const data = { file: http.file(images[idx], names[idx], 'image/png') };
  const res = http.post('http://api.wafer.local:32088/ai/predict', data);
  check(res, { 'status is 200': (r) => r.status === 200 });
  sleep(0.5);
}
```

**k6 결과**

| 항목 | 수치 | SLA 목표 | 달성 |
|------|------|---------|------|
| 총 요청 수 | 983건 | - | - |
| 성공률 | 99.5% | 99% 이상 | ✅ |
| 평균 응답시간 | 338ms | 200ms 이하 | ❌ |
| p50 | 73ms | - | - |
| p90 | 196ms | - | - |
| p95 | 284ms | 500ms 이하 | ✅ |
| 최대 응답시간 | 33.86s | - | - |
| 처리율 | 7.56 req/s | - | - |
| 에러율 | 0.5% | 1% 미만 | ✅ |

**에러 상세**

| 에러 종류 | 발생 위치 | 원인 |
|-----------|---------|------|
| AiServerException | backend → ai-serving | AI pod 과부하로 500 응답 |
| SdkClientException | backend → MinIO | 동시 업로드 중 연결 타임아웃 |
| MultipartException | client → backend | 동시 요청 폭증으로 파일 업로드 실패 |

9개 클래스 이미지를 랜덤 처리하자 ai-serving 메모리 사용량이 442MiB → 1.25GiB로 183% 증가했다. 클래스마다 특징 맵 처리 패턴이 달라 메모리 압박이 증가한 것으로 판단된다. 평균 응답시간이 SLA 목표를 초과했고, 최대 33초의 지연이 발생했다. **단일 ai-serving pod의 처리 한계가 확인됐으며 HPA 스케일아웃의 필요성을 뒷받침한다.**

<!-- 📸 스크린샷: 2단계 Grafana 대시보드 (메모리 급증 구간 포함) 여기에 첨부 -->

---

### 3단계 - HPA 스케일아웃 검증

VU 30, sleep 0.1s로 2단계 대비 요청 밀도를 3배 높여 HPA CPU 70% 임계값 초과를 유도했다.

```javascript
// /tmp/wafer_hpa_test.js
export const options = {
  stages: [
    { duration: '30s', target: 30 },
    { duration: '2m',  target: 30 },
    { duration: '30s', target: 0 },
  ],
};

export default function () {
  const idx = Math.floor(Math.random() * images.length);
  const data = { file: http.file(images[idx], names[idx], 'image/png') };
  const res = http.post('http://api.wafer.local:32088/ai/predict', data);
  check(res, { 'status is 200': (r) => r.status === 200 });
  sleep(0.1);
}
```

```bash
# HPA 상태 실시간 모니터링 (k3s-cp1에서)
watch -n 5 kubectl get hpa -n ai-serving
kubectl describe hpa ai-serving-ai-serving -n ai-serving
```

**k6 결과**

| 항목 | 수치 | SLA 목표 | 달성 |
|------|------|---------|------|
| 총 요청 수 | 2,032건 | - | - |
| 성공률 | 96.6% | 99% 이상 | ❌ |
| 평균 응답시간 | 2,290ms | 200ms 이하 | ❌ |
| p50 | 734ms | - | - |
| p90 | 1,010ms | - | - |
| p95 | 1,240ms | 500ms 이하 | ❌ |
| 최대 응답시간 | 60s (timeout) | - | - |
| 처리율 | 10.66 req/s | - | - |
| 에러율 | 3.4% (69건) | 1% 미만 | ❌ |

**HPA 스케일아웃 타임라인**

| 시각 | 이벤트 | pod 수 |
|------|--------|--------|
| 16:56 | 테스트 시작 전 | 1개 |
| 16:58~16:59 | 부하 시작, 첫 에러 발생 | 1개 |
| ~17:00 | HPA 스케일아웃 트리거 (CPU 70% 초과) | 1→3개 |
| ~17:00 | 추가 스케일아웃 | 3→4개 |
| 17:00~17:04 | 새 pod Cold Start (모델 로딩 중) | 4개 |
| ~17:04 | 4개 pod 모두 모델 로딩 완료 | 4개 |
| ~17:07 | 부하 해소, 스케일다운 | 4→2→1개 |

스케일아웃 트리거부터 완전 안정화까지 **약 5분 소요**. Cold Start가 주요 원인이다.

<!-- 📸 스크린샷: HPA 스케일아웃 Grafana 그래프 (pod 수 변화 + CPU 그래프) 여기에 첨부 -->
<!-- 📸 스크린샷: kubectl describe hpa 출력 결과 여기에 첨부 -->

</details>



<details>
<summary><h3>6. 전체 결과 종합</h3></summary>

<br>

| 항목 | 베이스라인 | 혼합 10VU | HPA 30VU |
|------|-----------|----------|----------|
| VU | 10 | 10 | 30 |
| 성공률 | **100%** ✅ | 99.5% ✅ | 96.6% ❌ |
| 평균 응답시간 | **84ms** ✅ | 338ms ❌ | 2,290ms ❌ |
| p95 | **168ms** ✅ | 284ms ✅ | 1,240ms ❌ |
| 최대 응답시간 | 416ms | 33.86s | 60s |
| 처리율 | 13.6 req/s | 7.56 req/s | 10.66 req/s |
| ai-serving pod 수 | 1개 | 1개 | 최대 4개 |
| ai-serving 메모리 피크 | 442 MiB | 1.25 GiB | 1.75 GiB |
| 에러율 | **0%** ✅ | 0.5% ✅ | 3.4% ❌ |

**SLA 달성 요약**

| 단계 | p95 500ms | 평균 200ms | 에러율 1% | 가용성 99% | 종합 |
|------|-----------|-----------|----------|----------|------|
| 베이스라인 | ✅ | ✅ | ✅ | ✅ | **전체 달성** |
| 혼합 10VU | ✅ | ❌ | ✅ | ✅ | **부분 달성** |
| HPA 30VU | ❌ | ❌ | ❌ | ❌ | **미달성** |

</details>



<details>
<summary><h3>7. 병목 분석 및 개선 방향</h3></summary>

<br>

테스트를 통해 확인된 병목은 세 가지다.

**① AI 서빙 Cold Start (우선순위: 높음)**

새 pod 기동 시마다 MinIO에서 533MB 모델을 다운로드해 약 10초의 지연이 발생한다. HPA 스케일아웃 시 새 pod 4개가 동시에 같은 MinIO 버킷에 접근하면서 병목이 더 심해진다. Readiness Probe를 모델 로드 완료 후 Ready 전환되도록 강화해 Cold Start 중인 pod에 트래픽이 유입되지 않도록 보장하는 방향으로 개선했다. → [Readiness Probe 검증](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Liveness-&-Readiness-Probe-Verification) 참조

**② Circuit Breaker 미적용 (우선순위: 높음)**

AI 서빙 타임아웃 시 백엔드가 최대 60초 대기 후 강제 실패 처리돼 스레드를 점유하는 연쇄 장애 구조였다. Resilience4j Circuit Breaker를 도입해 장애 격리와 빠른 실패 처리를 구현했다. → [Circuit Breaker 검증](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Fault-Tolerance:-Circuit-Breaker-Testing) 참조

**③ MinIO 동시 접근 (우선순위: 중간)**

30VU 동시 요청에서 SdkClientException 발생. MinIO 업로드와 AI 추론이 동기적으로 처리되는 구조가 원인이다. 비동기 처리 도입으로 개선 가능하나 이번 범위에서는 미구현. → [향후 개선 계획](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Future-Work-&-Strategic-Roadmap) 참조

</details>



<details>
<summary><h3>8. 테스트 한계</h3></summary>

<br>

- 맥북 단일 클라이언트에서 발생시킨 부하라 실제 분산 트래픽과 다를 수 있음
- 로컬 VM 환경(UTM 하이퍼바이저)으로 실제 프로덕션 대비 네트워크/스토리지 성능 제한
- k6 기본 타임아웃(60s) 적용으로 그 이상 지연된 요청은 강제 실패 처리됨
- 테스트 이미지가 64×64 PNG로 실제 반도체 공정 웨이퍼 맵과 스펙이 다름 (WM-811K 공개 데이터셋 기반)

</details>


<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [Backup 시스템 구축](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Data-Backup-&-Disaster-Recovery-(DR)-System) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [HPA 검증](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Horizontal-Pod-Autoscaler-(HPA)-Validation) |