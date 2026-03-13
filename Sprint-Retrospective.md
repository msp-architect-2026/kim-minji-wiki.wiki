
> 웨이퍼 결함 탐지 시스템 — 2주 프로젝트 스프린트 회고  
> 포맷: KPT (Keep · Problem · Try)



<details>
<summary><h3>Sprint 1 회고 — 인프라 · 스토리지 · CI/CD · GitOps (M1~M3)</h3></summary>

<br>

### 📅 스프린트 정보

| 항목 | 내용 |
|------|------|
| Sprint # | 1 |
| 기간 | Week 1 (M1 ~ M3) |
| 목표 | ARM64 k3s 멀티노드 클러스터 구성, 스토리지 계층 구축, GitOps CI/CD 파이프라인 완성 |

---

### 🟢 Keep — 계속 유지할 것은?

**1. 워크로드 성격 기반 노드 분리 전략**

AI 추론 전용 노드(`k3s-ai2`)를 분리해 다른 서비스에 리소스 경합이 발생하지 않았다. GitLab을 RAM이 가장 큰 `k3s-w1`에 배치한 것도 실측 메모리 사용량 기준의 합리적 판단이었다.

| Node | 역할 | 주요 워크로드 |
|---|---|---|
| k3s-cp1 | Control Plane + GitOps | ArgoCD, Nginx Ingress |
| k3s-w1 | App + Storage + CI/CD | frontend, backend, MySQL, MinIO, GitLab |
| k3s-ai2 | AI Serving 전용 | FastAPI, HPA |

**2. 네임스페이스 기반 논리 격리**

`application / ai-serving / storage / infra / gitops / monitoring` 으로 워크로드 성격에 따라 네임스페이스를 분리했다. ClusterIP 통신 기반으로 내부 서비스 노출을 최소화하고, 외부는 단일 Ingress만 노출하는 구조는 보안과 운영 모두에서 효과적이었다.

**3. GitOps 선언형 배포 일관성 유지**

ArgoCD + Helm Chart + GitLab CI 조합으로 `git push → 이미지 빌드 → values.yaml 태그 업데이트 → ArgoCD 자동 배포` 파이프라인이 흔들림 없이 동작했다. `CI_COMMIT_SHORT_SHA` 태그 전략으로 롤백 추적도 명확했다.

**4. Calico VXLAN CNI 선택**

`vxlanMode: Always`로 노드 간 Pod 통신을 VXLAN 터널로 encapsulate해 Pod IP 대역(`10.42.0.0/16`)을 VM 네트워크(`192.168.0.x`)와 완전 분리했다. 온프레미스 환경에서 NetworkPolicy 적용 기반도 함께 마련됐다.

**5. kaniko 기반 ARM64 이미지 빌드**

Docker-in-Docker 없이 컨테이너 내부에서 ARM64 이미지를 빌드할 수 있었다. 맥북 M5 기반 VM 환경에서 아키텍처 불일치 문제 없이 파이프라인이 동작한 것은 초기 설계 결정의 가장 큰 성과다.

**6. StatefulSet + local-path-provisioner PVC**

MySQL, MinIO 모두 StatefulSet + PVC로 데이터 영속성을 확보했다. 온프레미스 환경에서 별도 스토리지 솔루션 없이 `local-path-provisioner`로 동적 볼륨 할당이 가능했던 점도 계속 유지할 구성이다.

---

### 🔴 Problem — 문제였던 것은?

**1. 네트워크 대역 전환 시 반복 트러블**

학원/집 환경 전환 시 `netplan` 설정 파일(`.off` 확장자 방식)을 수동으로 껐다 켜는 방식이 반복적인 트러블의 원인이었다. 결국 학원 단일 환경으로 고정하여 해결했지만, 초기 환경 설계 시 고려했어야 할 부분이다.

**2. CoreDNS custom 설정 범위의 한계**

`coredns-custom` ConfigMap이 k3s 전용 확장 방식이라 표준 CoreDNS 설정과 다르게 동작한다. 팀 내 k3s 외 환경으로 이식 시 재설계가 필요하며, 문서화 없이는 유지보수 부담이 크다.

**3. GitLab Docker 네트워크와 k3s Pod 간 통신 복잡성**

GitLab은 `k3s-w1`의 Docker 네트워크(`172.18.0.2`)에 있고, gitlab-runner는 k3s Pod으로 존재해 `extra_hosts` 주입 + `clone_url` 내부 IP 직접 지정 + iptables DNAT 규칙을 모두 맞춰야 했다. 설정 요소가 3개 레이어에 분산되어 디버깅 비용이 높았다.

**4. syncPolicy 일관성 부재**

앱(`backend`, `frontend` 등)은 `automated` 만 적용하고 인프라(`ingress`, `monitoring`)는 `prune + selfHeal`을 적용했는데, 초기에 정책 기준이 명확히 문서화되지 않아 혼선이 있었다.

**5. Secret 관리 후처리 비용**

Sealed Secrets는 프로젝트 후반부에 적용됐다. 초기부터 도입했다면 `values.yaml` 평문 credentials 노출 기간을 줄일 수 있었다. Git 히스토리에 평문이 남은 것은 실제 운영 환경에서는 허용 불가 수준의 문제다.



---

### 🟡 Try — 다음에 시도할 것은?

- **환경 추상화 레이어 도입**: 학원/집 등 환경 전환 시 단일 스크립트 또는 Ansible playbook으로 처리
- **GitLab을 k3s 내부 Pod으로 이전 검토**: Docker 직접 운영 대신 k3s 내부에서 Helm chart로 관리하면 네트워크 복잡도가 낮아짐
- **Sealed Secrets를 Day 1 도입**: 첫 커밋 전부터 적용해 평문 credentials이 Git에 남지 않도록
- **syncPolicy 정책 문서화 선행**: `prune/selfHeal` 적용 기준을 팀 컨벤션으로 명시 후 구현


---

### 📊 정량 지표

| 항목 | 결과 |
|------|------|
| 계획 대비 완료율 | M1 100% / M2 100% / M3 100% |
| 장애 발생 건수 | 네트워크 대역 전환 트러블 반복 (해결: 학원 환경 고정) |
| 롤백 횟수 | 0 (ArgoCD GitOps 안정 동작) |
| 평균 API 응답 시간 | 측정 미실시 (M4 이후 측정) |
| 평균 추론 시간 | 측정 미실시 (M4 이후 측정) |

---

### 🔁 다음 스프린트 반영 사항

| 항목 | 담당 | 적용 여부 |
|------|------|------------|
| Sealed Secrets Day 1 도입 | 인프라 담당 | Sprint 2에서 후처리로 적용 완료 |
| syncPolicy 정책 문서화 | GitOps 담당 | Sprint 2 반영 |
| 웨이퍼 맵 도메인 명세 정리 | AI 담당 | Sprint 2 AI 파이프라인 설계 시 반영 |

---

### 📌 종합 메모

- **구조적 안정성 평가**: GitOps 파이프라인과 노드 분리 전략은 흔들림 없이 유지됐다. 다만 GitLab의 Docker 직접 운영은 k3s 생태계 밖의 존재라 관리 복잡도가 지속적으로 발생한다.
- **기술적 개선 포인트**: CoreDNS custom 설정, iptables DNAT, `extra_hosts` 조합은 동작은 하지만 변경에 취약한 구조다. 프로덕션이라면 GitLab을 클러스터 내부로 이전하는 것이 타당하다.
- **문서화 상태 점검**: 인프라 구조, CI/CD 흐름은 문서화 양호. 그러나 Secret 관리 정책과 syncPolicy 기준은 뒤늦게 정리됐다.
- **리소스 사용 개선 방향**: GitLab의 메모리 소비(k3s-w1 배치 이유)가 향후 스케일아웃 시 병목이 될 수 있다. SaaS GitLab 전환 또는 Gitea 경량 대체 검토 필요.

</details>

<br>

---

<details><summary><h3>Sprint 2 회고 — AI 서비스 · 안정성 · 모니터링 · 보안 · 사용자 기능 (M4~M7)</h3></summary>

<br>

### 📅 스프린트 정보

| 항목 | 내용 |
|------|------|
| Sprint # | 2 |
| 기간 | Week 2 (M4 ~ M7) |
| 목표 | AI 추론 파이프라인 구현, Circuit Breaker + HPA 안정성, 모니터링/백업/보안 운영 체계, 사용자 기능 완성 |

---

### 🟢 Keep — 계속 유지할 것은?

**1. AI 모델 Lazy Loading + Readiness Probe 연동 구조**

모델 파일(533MB)을 컨테이너 이미지에 포함하지 않고 런타임에 MinIO에서 다운로드하는 Lazy Loading은 이미지 크기를 줄이고 모델 교체 시 재배포 불필요라는 두 가지 이점을 모두 달성했다. 여기에 FastAPI `lifespan`으로 startup 시 모델을 미리 로드하고, `model_ready` 플래그와 Readiness Probe(`/health` 503 반환)를 연동해 모델 로딩 완료 전 트래픽 유입을 차단한 것은 구조적으로 올바른 설계다.

```
pod 기동 → MinIO에서 533MB 다운로드 → 메모리 로드 완료
→ /health 200 반환 → Readiness Probe 통과 → Ready → 트래픽 수신
(기동부터 Ready까지 약 79초)
```

**2. Circuit Breaker (Resilience4j) 구현 및 상태 전환 검증**

AI 서빙 장애 시 백엔드 스레드 점유를 차단하고 빠른 실패(Fast Fail)를 보장하는 구조가 완성됐다. CLOSED → OPEN → HALF_OPEN → CLOSED 전환 로그를 통해 동작이 정확히 검증됐다.

| 설정 | 값 | 효과 |
|---|---|---|
| failure-rate-threshold | 50% | 실패 10건 중 5건 초과 시 OPEN |
| wait-duration-in-open-state | 30s | OPEN 유지 후 자동 HALF_OPEN |
| timeout-duration | 10s (기존 60s) | 장애 시 대기시간 6배 단축 |

**3. HPA 자동 스케일아웃 동작 확인**

CPU 70% 임계값 초과 감지 → 1→4 자동 스케일아웃 → 부하 해소 후 자동 스케일다운까지 정상 동작했다. AI 전용 노드(`k3s-ai2`) 분리로 스케일아웃 시 다른 서비스에 미치는 영향이 없었다.

**4. 3단계 부하테스트 비교 프레임워크**

`구현 전 → CB 구현 후 → CB+Readiness 후` 3단계 비교로 각 개선 조치의 효과를 정량적으로 측정했다. 에러율 3.4% → 20.88% → **0.82%** 의 변화 추이는 설계 결정의 근거로 재활용 가능한 데이터다.

**5. GitOps 기반 모니터링 스택 운영**

kube-prometheus-stack을 ArgoCD GitOps로 배포하고, Grafana 대시보드를 `values.yaml`의 `dashboards` 섹션으로 코드화해 영구 보존했다. 대시보드가 Git에 있어서 클러스터 재구성 시에도 복구 가능한 구조다.

**6. 역할 분리된 스토리지 아키텍처**

MinIO(바이너리 오브젝트) + MySQL(추론 결과 메타데이터) 역할 분리, `filepath` 컬럼으로 두 스토리지를 연결하는 구조는 반도체 공정 데이터 관리 관점에서도 표준적인 패턴이다.

**7. AutoEncoder 기반 데이터 증강**

클래스 불균형 완화를 위해 일반 flip/rotate 대신 AutoEncoder latent space에 가우시안 노이즈를 주입해 synthetic wafer map을 생성한 접근은 도메인 특성을 반영한 올바른 선택이다. 단, 샘플 수가 극히 적은 클래스(Donut 1건, Near-full 16건)는 정확도가 100%로 나와도 통계적 신뢰도가 낮다는 점은 명심해야 한다.

---

### 🔴 Problem — 문제였던 것은?

**1. Cold Start가 HPA 스케일아웃 효과를 지연시킴**

새 pod 기동 시마다 MinIO에서 533MB 모델을 다운로드하는 구조 때문에 스케일아웃 트리거 후 4개 pod 모두 Ready까지 약 5분이 소요됐다. 이 구간에 기존 1개 pod가 30VU 전체 부하를 혼자 처리해 p95가 1,240ms → 9,060ms로 악화됐다.

```
HPA 스케일아웃 트리거
→ 새 pod 4개 동시 기동
→ 4개 pod 동시에 MinIO에서 533MB 다운로드
→ MinIO 병목 + 기존 pod 단독 부하 처리
→ p95 9,060ms
```

**2. 30VU 고부하에서 SLA 부분 미달**

| 항목 | SLA 목표 | CB+Readiness 결과 |
|---|---|---|
| p95 응답시간 | 500ms 이하 | 9,060ms ❌ |
| 평균 응답시간 | 200ms 이하 | 2,410ms ❌ |
| 에러율 | 1% 미만 | 0.82% ✅ |
| 가용성 | 99% 이상 | 99.17% ✅ |

10VU 이하에서는 p95 168ms로 SLA 달성. 문제는 고부하(30VU) 환경에서만 발생하지만, 이는 구조적 한계다.

**3. MinIO 동시 접근 병목**

30VU 동시 요청에서 `SdkClientException` 발생. 이미지 업로드(MinIO)와 AI 추론이 동기적으로 처리되는 구조가 근본 원인이다. 비동기 분리 없이는 MinIO 리소스를 늘려도 근본 해결이 어렵다.

**4. CB 구현 후 일시적 에러율 급등**

Circuit Breaker 단독 적용 후 에러율이 3.4% → 20.88%로 상승했다. 타임아웃 60s→10s 단축으로 빠른 실패 건수가 증가한 것이 원인이지만, 맥락 없이 지표만 보면 개악으로 오인될 수 있다. 측정 방식과 해석 기준을 사전에 팀과 공유해야 했다.

**5. AI 모델의 반도체 도메인 한계 미명시**

모델 정확도 99%는 WM-811K 데이터셋 기준이다. 실제 반도체 팹(fab)의 공정 이미지와는 아래와 같은 근본적 차이가 있다.

- 입력이 26×26 wafer map (픽셀값 0/1/2)이지 실제 웨이퍼 사진이 아님
- none 클래스가 13,489건(94%)으로 압도적 다수 → 경계 샘플이 none으로 흡수
- Donut(1건), Near-full(16건) 등 극소수 클래스는 샘플 수 자체가 통계적 의미가 없음
- 공개 데이터셋 기반이라 실제 공정 데이터 분포와 차이 존재

이를 시스템 README와 UI에 명확히 표시하지 않으면 비전문가가 오해할 수 있다.

**6. 비동기 처리 미구현**

MinIO 업로드와 AI 추론 분리를 통한 비동기 처리는 p95 개선의 핵심 방안으로 식별됐으나 시간 제약으로 미구현됐다. 프론트엔드 폴링/웹소켓 연동도 함께 필요해 범위가 커서 Sprint 2 내 완료가 어려웠다.

**7. M7(사용자 기능 완성) 30% 완료에 그침**

CSV 내보내기, 결함 색상 적용 등 사용자 기능은 구현됐으나, 아키텍처 다이어그램, ADR, 트러블슈팅 문서 등 산출물 패키징 작업이 미완성으로 남았다. 기술 구현에 집중하다 문서화가 후순위로 밀린 전형적인 패턴이다.

---

### 🟡 Try — 다음에 시도할 것은?

**1. 비동기 처리 도입**

MinIO 업로드와 AI 추론을 분리해 p95 개선. 구체적으로는 업로드 후 즉시 `202 Accepted` 반환 → 비동기 추론 → 완료 시 폴링 또는 웹소켓으로 결과 전달하는 구조.

**2. 모델 사전 캐싱 (PV 마운트 또는 Init Container)**

새 pod 기동 시 MinIO 다운로드 없이 모델을 사용할 수 있도록 PersistentVolume에 모델을 캐싱하거나 Init Container로 미리 다운로드해 Cold Start 시간을 단축.

**3. 부하테스트 자동화**

k6 스크립트를 GitLab CI 파이프라인에 통합해 배포 후 자동으로 성능 검증이 실행되도록. 임계값 초과 시 자동 롤백 트리거 연동.

**4. 반도체 도메인 한계 UI 명시**

업로드 화면과 결과 페이지에 "WM-811K 웨이퍼 맵 전용 모델 — 실제 웨이퍼 사진 미지원" 경고 배너 추가. 모델 한계를 숨기지 않는 것이 신뢰성의 기본이다.

**5. Ingress TLS 적용**

현재 HTTP 운영 중. Let's Encrypt + cert-manager로 TLS 인증서를 자동 발급해 프로덕션 수준의 보안 구성.

**6. MySQL Primary-Replica 이중화 검토**

현재 단일 StatefulSet으로 운영 중. CronJob 백업으로 데이터 손실을 최소화하고 있지만, RTO 관점에서 복제본 구성이 필요하다.

**7. 산출물 문서화 Sprint 내 완료**

ADR, 아키텍처 다이어그램, 트러블슈팅 문서를 구현과 병행해 작성. 마지막 날 몰아서 쓰는 패턴을 반복하지 않기 위해 이슈 완료 조건에 문서화를 포함.

---

### 📊 정량 지표

| 항목 | 결과 |
|------|------|
| 계획 대비 완료율 | M4 100% / M5 100% / M6 100% / M7 30% |
| 장애 발생 건수 | CB 검증용 의도적 장애 주입 1회 (ai-serving replicas=0) |
| 롤백 횟수 | 0 |
| 평균 API 응답 시간 (베이스라인 10VU) | 84ms ✅ |
| 평균 API 응답 시간 (고부하 30VU) | 2,290ms ~ 2,410ms ❌ |
| 평균 추론 시간 (웜업 후) | 180ms |
| Cold Start (최초 요청) | 9.77s (모델 533MB 다운로드 포함) |
| HPA 스케일아웃 안정화까지 | 약 5분 (Cold Start 주원인) |
| AI 모델 정확도 (WM-811K 기준) | 99% (Macro avg F1 0.97) |

---

### 🔁 다음 스프린트 반영 사항

| 항목 | 담당 | 적용 여부 |
|------|------|------------|
| 비동기 처리 도입 (MinIO + AI 추론 분리) | Backend/AI 담당 | 미구현 (시간 제약) |
| 모델 PV 캐싱으로 Cold Start 단축 | AI Infra 담당 | 미구현 |
| k6 CI 파이프라인 자동화 | DevOps 담당 | 미구현 |
| Ingress TLS 적용 | 인프라 담당 | 미구현 |
| 반도체 도메인 한계 UI 명시 | Frontend 담당 | 미구현 |
| 산출물 문서화 완성 (ADR, 다이어그램) | 전체 | M7 진행 중 (30%) |

---

### 📌 종합 메모

- **구조적 안정성 평가**: 10VU 이하 정상 부하에서는 에러 0%, SLA 전항목 달성. 30VU 고부하에서 구조적 한계(Cold Start + 동기 처리 병목)가 드러났다. 인프라 설계는 견고하지만 애플리케이션 레이어의 비동기 처리 부재가 확장성의 발목을 잡고 있다.
- **기술적 개선 포인트**: MinIO 업로드와 AI 추론의 동기 결합이 가장 큰 병목이다. 비동기 분리만으로 p95를 SLA 이내로 끌어올릴 수 있을 것으로 판단된다.
- **문서화 상태 점검**: 인프라 구조, CI/CD 흐름, 부하테스트 결과는 상세히 기록됐다. ADR과 아키텍처 다이어그램은 미완성으로 남아 있다.
- **리소스 사용 개선 방향**: ai-serving 메모리 피크 1.75GiB(4pod 합산). 모델 자체가 169MB이고 Dense 파라미터가 44M 중 대부분을 차지한다. 실제 프로덕션 전환 시 모델 경량화(pruning/quantization) 또는 Triton Inference Server 도입을 검토해야 한다.
- **반도체 도메인 관점**: 현재 모델은 웨이퍼 맵 패턴 분류기다. 실제 팹 환경에서는 광학 현미경(OM), SEM 이미지 기반의 결함 분석이 요구되며, 이는 완전히 다른 데이터 도메인이다. 시스템의 적용 범위를 명확히 한정하지 않으면 현장 엔지니어에게 오해를 줄 수 있다.

</details>

<br>



<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [2주차 회의록](https://github.com/msp-architect-2026/kim-minji/wiki/feedback(2)) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [작업 규칙](https://github.com/msp-architect-2026/kim-minji/wiki/Working-Guidelines) |
