

<details>
<summary><h3>1. 개요</h3></summary>
<br>

### 시스템 데이터 구조

본 시스템의 영속 데이터는 두 스토리지로 구분된다.

| 스토리지 | 역할 | 위치 |
|---|---|---|
| MySQL (waferdb) | 추론 결과 메타데이터 (구조화) | k3s-w1 · storage 네임스페이스 |
| MinIO | 웨이퍼 이미지 + AI 모델 파일 (바이너리) | k3s-w1 · storage 네임스페이스 |

두 스토리지는 `wafer_image.filepath` 컬럼(MinIO object key)으로 연결된다. 따라서 **MySQL과 MinIO 백업의 일관성(consistency)** 이 복구 가능성을 결정한다. MySQL 백업 시점과 MinIO 백업 시점이 크게 벌어지면, 복구 후 DB에는 레코드가 존재하나 실제 이미지가 없거나 그 반대 상황이 발생한다.

---

### 백업 정책 요약

| 항목 | MySQL | MinIO 이미지/모델 |
|---|---|---|
| 방식 | Full Dump (mysqldump) | 증분 미러 (mc mirror) |
| 주기 | 매일 02:00 KST | 매일 03:00 KST |
| 저장 위치 | wafer-backup 버킷 | wafer-backup/wafer-images, wafer-backup/wafer-model |
| 보존 | 최근 3회 Job 이력 | 증분 누적 (삭제 미동기화) |
| 실행 주체 | Kubernetes CronJob | Kubernetes CronJob |

MySQL → MinIO 순서로 백업하여 DB 레코드보다 이미지 백업이 최소 1시간 이상 후행하는 구조다. 이미지가 더 늦게 백업되므로 DB 레코드가 존재하는 이미지는 반드시 MinIO 백업에도 포함된다.

---

### 인프라 배치

```
k3s-w1 (192.168.0.157, RAM 12G)
├─ MySQL StatefulSet  (storage 네임스페이스)
│   └─ PVC: 10Gi (local-path-provisioner → /var/lib/rancher/k3s/storage/)
├─ MinIO StatefulSet  (storage 네임스페이스)
│   └─ PVC: 10Gi (local-path-provisioner)
└─ Backup CronJob    (storage 네임스페이스)
    ├─ mysql-backup  → mysqldump → MinIO wafer-backup
    └─ minio-backup  → mc mirror → MinIO wafer-backup
```

</details>



<details>
<summary><h3>2. 백업 아키텍처</h3></summary>
<br>

### 전체 백업 흐름

```
[MySQL waferdb]
     │  mysqldump (매일 02:00)
     ▼
[MinIO wafer-backup/mysql/backup_YYYYMMDD_HHMMSS.sql]

[MinIO wafer-images]
     │  mc mirror (매일 03:00)
     ▼
[MinIO wafer-backup/wafer-images/]

[MinIO wafer-model]
     │  mc mirror (매일 03:00)
     ▼
[MinIO wafer-backup/wafer-model/]
```

MinIO 자체가 백업 저장소 역할도 겸한다. wafer-backup 버킷은 별도 PVC(10Gi)에 할당되어 있으며, 프로덕션 버킷(wafer-images, wafer-model)과 물리 분리되어 있다.

---

### 버킷 구조

```
MinIO
├─ wafer-images       ← 운영: 업로드된 웨이퍼 이미지
├─ wafer-model        ← 운영: AI 모델 파일 (wafer_defect_model.h5, 533MB)
└─ wafer-backup       ← 백업 전용
    ├─ mysql/
    │   └─ backup_20260310_020000.sql
    │   └─ backup_20260309_020000.sql
    ├─ wafer-images/  ← mc mirror 증분 동기화
    └─ wafer-model/   ← mc mirror 증분 동기화
```

---

### 커스텀 백업 이미지

Docker-in-Docker 없이 kaniko로 빌드한 ARM64 전용 커스텀 이미지를 사용한다.

| 베이스 | 포함 도구 | 용도 |
|---|---|---|
| debian:bookworm-slim | default-mysql-client (mysqldump) | MySQL 덤프 |
| debian:bookworm-slim | mc (MinIO Client, linux-arm64) | MinIO 미러링 |

```
GitLab CI (kaniko ARM64 빌드)
    └─ GitLab Registry (gitlab.local:5050)
        └─ CronJob imagePullSecrets: gitlab-registry-secret
```

표준 `mysql:8.0` 이미지에는 mc가 없고, `minio/mc` 이미지에는 mysqldump가 없어서 두 도구를 모두 포함한 단일 커스텀 이미지를 사용한다.

</details>



<details>
<summary><h3>3. MySQL 백업 CronJob</h3></summary>
<br>

### 스펙

| 항목 | 값 |
|---|---|
| schedule | `0 2 * * *` (매일 02:00 KST) |
| namespace | storage |
| restartPolicy | OnFailure |
| successfulJobsHistoryLimit | 3 |
| failedJobsHistoryLimit | 1 |
| nodeSelector | k3s-w1 고정 |

---

### 핵심 동작

```bash
# 1. 파일명 생성 (타임스탬프 포함)
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
FILENAME="backup_${TIMESTAMP}.sql"

# 2. mysqldump 실행 (waferdb 전체)
mysqldump \
  -h mysql-mysql.storage.svc.cluster.local \
  -u $MYSQL_USER \
  -p$MYSQL_PASSWORD \
  waferdb > /tmp/${FILENAME}

# 3. mc로 MinIO wafer-backup 버킷에 업로드
mc alias set minio http://minio-minio.storage.svc.cluster.local:9000 \
  $MINIO_ACCESS_KEY $MINIO_SECRET_KEY
mc cp /tmp/${FILENAME} minio/wafer-backup/mysql/${FILENAME}
```

---

### 환경 변수 (Secret 참조)

```yaml
env:
  - name: MYSQL_USER
    valueFrom:
      secretKeyRef:
        name: mysql-secret
        key: MYSQL_USER
  - name: MYSQL_PASSWORD
    valueFrom:
      secretKeyRef:
        name: mysql-secret
        key: MYSQL_PASSWORD
  - name: MINIO_ACCESS_KEY
    valueFrom:
      secretKeyRef:
        name: minio-secret
        key: accessKey
  - name: MINIO_SECRET_KEY
    valueFrom:
      secretKeyRef:
        name: minio-secret
        key: secretKey
```

---

### 수동 실행 (즉시 백업)

**k3s-cp1에서 실행**

```bash
# CronJob에서 Job을 즉시 생성
kubectl create job mysql-backup-manual \
  --from=cronjob/mysql-backup \
  -n storage

# 로그 확인
kubectl logs -n storage -l job-name=mysql-backup-manual -f
```

---

### 검증 결과

수동 Job 실행 후 MinIO에서 확인한 백업 파일 크기: **16.40 KiB**  
(waferdb 기준, 레코드 수에 따라 변동)

```bash
# MinIO 백업 파일 목록 확인 (k3s-w1에서 mc 직접 실행 또는 kubectl exec)
kubectl exec -n storage deployment/minio-minio -- \
  mc ls minio/wafer-backup/mysql/
```

</details>



<details>
<summary><h3>4. MinIO 백업 CronJob</h3></summary>
<br>

### 스펙

| 항목 | 값 |
|---|---|
| schedule | `0 3 * * *` (매일 03:00 KST) |
| namespace | storage |
| restartPolicy | OnFailure |
| successfulJobsHistoryLimit | 3 |
| failedJobsHistoryLimit | 1 |
| nodeSelector | k3s-w1 고정 |

---

### 핵심 동작

```bash
# MinIO alias 설정
mc alias set minio http://minio-minio.storage.svc.cluster.local:9000 \
  $MINIO_ACCESS_KEY $MINIO_SECRET_KEY

# wafer-images 증분 미러 (신규/변경 파일만 동기화)
mc mirror \
  minio/wafer-images \
  minio/wafer-backup/wafer-images

# wafer-model 증분 미러 (AI 모델 파일)
mc mirror \
  minio/wafer-model \
  minio/wafer-backup/wafer-model
```

`mc mirror`는 소스와 대상을 비교해 신규·변경 파일만 복사한다. `--remove` 플래그를 쓰지 않으므로 운영 버킷에서 삭제된 파일도 백업에는 보존된다.

---

### 수동 실행

**k3s-cp1에서 실행**

```bash
kubectl create job minio-backup-manual \
  --from=cronjob/minio-backup \
  -n storage

kubectl logs -n storage -l job-name=minio-backup-manual -f
```

---

### 검증 결과

수동 Job 실행 후 wafer-backup/wafer-model 크기: **509 MiB**  
(wafer_defect_model.h5 533MB 기준, 압축 없는 단순 복사)

---

### NetworkPolicy 접근 허가

백업 CronJob Pod는 storage 네임스페이스에 배치되어 있고, MySQL/MinIO NetworkPolicy에서 storage 네임스페이스 발신 트래픽을 허용한다.

```yaml
# mysql NetworkPolicy 인바운드 허용 대상
- from:
  - namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: application
  - namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: storage   # ← 백업 Job 허용
```

</details>



<details>
<summary><h3>5. GitOps 배포 (ArgoCD)</h3></summary>
<br>

### ArgoCD Application 구성

백업 CronJob은 `kim-minji-infra` 레포의 `backup/` 경로로 관리된다.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: backup
  namespace: gitops
spec:
  project: default
  source:
    repoURL: http://gitlab.local:8929/kim-minji/kim-minji-infra.git
    targetRevision: main
    path: backup
  destination:
    server: https://kubernetes.default.svc
    namespace: storage
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

`prune: true` + `selfHeal: true`를 적용해 Git 상태를 엄격하게 강제한다. CronJob schedule 변경이나 환경변수 수정은 Git push만으로 반영된다.

---

### 디렉터리 구조

```
kim-minji-infra/
└─ backup/
    ├─ Chart.yaml
    ├─ values.yaml
    └─ templates/
        ├─ mysql-backup-cronjob.yaml
        └─ minio-backup-cronjob.yaml
```

---

### 배포 확인

**k3s-cp1에서 실행**

```bash
# ArgoCD 동기화 상태
kubectl get application backup -n gitops

# CronJob 등록 확인
kubectl get cronjob -n storage

# 예상 출력
# NAME           SCHEDULE    SUSPEND   ACTIVE   LAST SCHEDULE
# mysql-backup   0 2 * * *   False     0        <timestamp>
# minio-backup   0 3 * * *   False     0        <timestamp>
```

</details>


<details>
<summary><h3>6. 복구 절차</h3></summary>
<br>

### 복구 시나리오 분류

| 시나리오 | 영향 범위 | 복구 대상 |
|---|---|---|
| A. MySQL 데이터 손상/삭제 | 추론 결과 메타데이터 소실 | MySQL만 복구 |
| B. MinIO 이미지 버킷 손상 | 이미지 파일 소실 (추론 재실행 불가) | MinIO wafer-images 복구 |
| C. AI 모델 파일 손상 | ai-serving 기동 불가 | MinIO wafer-model 복구 |
| D. 전체 스토리지 장애 | 서비스 전체 중단 | MySQL + MinIO 동시 복구 |

---

### 시나리오 A: MySQL 복구

**k3s-cp1에서 실행**

```bash
# 1. 백업 파일 목록 확인
kubectl exec -n storage deployment/minio-minio -- \
  mc ls minio/wafer-backup/mysql/

# 2. 복구할 덤프 파일을 로컬로 다운로드 (최신 파일 기준)
kubectl exec -n storage deployment/minio-minio -- \
  mc cp minio/wafer-backup/mysql/backup_YYYYMMDD_HHMMSS.sql \
  /tmp/restore.sql

# 3. MySQL Pod로 복사
kubectl cp storage/$(kubectl get pod -n storage -l app=mysql -o jsonpath='{.items[0].metadata.name}'):/tmp/restore.sql /tmp/restore.sql
# 역방향: 로컬 → MySQL pod
kubectl cp /tmp/restore.sql \
  storage/$(kubectl get pod -n storage -l app=mysql \
  -o jsonpath='{.items[0].metadata.name}'):/tmp/restore.sql

# 4. MySQL 복구 실행
kubectl exec -n storage \
  $(kubectl get pod -n storage -l app=mysql -o jsonpath='{.items[0].metadata.name}') \
  -- bash -c "mysql -u root -p\$MYSQL_ROOT_PASSWORD waferdb < /tmp/restore.sql"

# 5. 복구 결과 검증
kubectl exec -n storage \
  $(kubectl get pod -n storage -l app=mysql -o jsonpath='{.items[0].metadata.name}') \
  -- mysql -u root -p\$MYSQL_ROOT_PASSWORD -e "SELECT COUNT(*) FROM waferdb.wafer_image;"
```

---

### 시나리오 B: MinIO wafer-images 복구

```bash
# 백업에서 운영 버킷으로 역방향 미러
kubectl exec -n storage deployment/minio-minio -- \
  mc mirror \
  minio/wafer-backup/wafer-images \
  minio/wafer-images

# 복구 후 오브젝트 수 확인
kubectl exec -n storage deployment/minio-minio -- \
  mc ls --recursive minio/wafer-images | wc -l
```

---

### 시나리오 C: AI 모델 파일 복구

모델 파일(wafer_defect_model.h5)은 ai-serving Pod가 기동 시 자동으로 MinIO에서 다운로드한다.  
MinIO wafer-model 버킷만 복구하면 Pod 재시작으로 자동 반영된다.

```bash
# 1. 모델 파일 복구
kubectl exec -n storage deployment/minio-minio -- \
  mc mirror \
  minio/wafer-backup/wafer-model \
  minio/wafer-model

# 2. ai-serving Pod 재시작 (모델 재다운로드 트리거)
kubectl rollout restart deployment/ai-serving-ai-serving -n ai-serving

# 3. 모델 로딩 완료 확인 (약 79초 소요)
kubectl get pod -n ai-serving -w
# STATUS: Running → Ready (모델 로딩 완료 후 Readiness Probe 통과)
```

---

### 시나리오 D: 전체 복구 (권장 순서)

```
1. MinIO StatefulSet 복구 및 기동 확인
2. MySQL 복구 (시나리오 A 절차)
3. MinIO wafer-images 복구 (시나리오 B 절차)
4. MinIO wafer-model 복구 (시나리오 C 절차)
5. ai-serving rollout restart
6. backend/frontend 정상 확인
7. GET /wafer/stats 호출로 데이터 정합성 검증
```

MinIO를 먼저 복구하는 이유: MySQL 복구 후 backend가 기동되면 MinIO 접근을 즉시 시도하기 때문이다.

---

### 복구 후 정합성 검증

```bash
# DB 레코드 수와 MinIO 이미지 수 비교
DB_COUNT=$(kubectl exec -n storage \
  $(kubectl get pod -n storage -l app=mysql -o jsonpath='{.items[0].metadata.name}') \
  -- mysql -u root -p$MYSQL_ROOT_PASSWORD -sNe "SELECT COUNT(*) FROM waferdb.wafer_image;")

MINIO_COUNT=$(kubectl exec -n storage deployment/minio-minio -- \
  mc ls --recursive minio/wafer-images | wc -l)

echo "DB records: $DB_COUNT"
echo "MinIO objects: $MINIO_COUNT"
# 두 값이 일치하면 정합성 확보
```

> ⚠️ **주의**: 백업 시점 차이(MySQL 02:00 / MinIO 03:00)로 인해 1시간 이내에 추론된 레코드는 DB에 존재하나 MinIO 백업에 없을 수 있다. 이 경우 해당 레코드는 DB에서 직접 삭제하거나, 원본 이미지를 재업로드해 재추론하는 방식으로 처리한다.

</details>




<details>
<summary><h3>7. PersistentVolume 구조 및 데이터 경로</h3></summary>
<br>

### local-path-provisioner 기반 PV

k3s 기본 스토리지 프로비저너(local-path-provisioner)가 동적으로 PV를 생성한다.  
모든 PVC는 k3s-w1의 로컬 경로에 바인딩된다.

```
k3s-w1
└─ /var/lib/rancher/k3s/storage/
    ├─ pvc-<uid>/   ← MySQL 데이터 디렉터리
    └─ pvc-<uid>/   ← MinIO 데이터 디렉터리
```

---

### PVC 현황

| PVC | 네임스페이스 | 용량 | 바인딩 노드 |
|---|---|---|---|
| mysql-pvc | storage | 10Gi | k3s-w1 |
| minio-pvc | storage | 10Gi | k3s-w1 |

---

### PV 경로 확인

**k3s-cp1에서 실행**

```bash
# PVC → PV 바인딩 확인
kubectl get pvc -n storage

# PV 실제 경로 확인
kubectl get pv \
  $(kubectl get pvc mysql-pvc -n storage -o jsonpath='{.spec.volumeName}') \
  -o jsonpath='{.spec.hostPath.path}'
```

---

### 주의사항

`local-path-provisioner`는 `ReadWriteOnce` 모드만 지원한다. StatefulSet replica를 2 이상으로 늘리면 PV가 단일 노드에 고정되어 있어 새 Pod가 다른 노드에 스케줄되면 PVC 마운트에 실패한다.  
현재 MySQL/MinIO 모두 `nodeSelector: k3s-w1`로 고정되어 있어 이 제약에서 안전하다.

</details>



<details>
<summary><h3>8. 비동기 처리 설계 (미구현 · 개선 방향)</h3></summary>
<br>

### 현재 동기 처리 구조와 문제점

현재 `/ai/predict` 요청은 아래 5단계가 모두 동기적으로 처리된다.

```
POST /ai/predict
    │
    ├─ 1. 파일 유효성 검사         (~1ms)
    ├─ 2. MinIO 업로드             (~50~200ms, 네트워크/파일 크기 가변)
    ├─ 3. AI 서빙 호출 (HTTP)      (~80~500ms, 모델 추론)
    ├─ 4. MySQL 저장              (~5ms)
    └─ 5. HTTP 응답 반환
           총 p95: ~280ms (10VU) / ~9,060ms (30VU HPA 스케일아웃 구간)
```

부하테스트에서 30VU 고부하 시 HPA 스케일아웃 구간 p95가 9,060ms까지 치솟는 구조적 원인이 이 동기 파이프라인이다.  
MinIO 업로드와 AI 추론이 직렬로 묶여 있어, MinIO 연결 지연이 AI 추론 응답시간에 직접 영향을 준다.

---

### 부하테스트 결과로 확인된 병목

| 단계 | 30VU 시 에러 종류 | 원인 |
|---|---|---|
| MinIO 업로드 | `SdkClientException` | 동시 30건 업로드로 연결 풀 고갈 |
| AI 추론 | `AiServerException` | 단일 Pod 과부하, HPA 지연 |
| HTTP 계층 | `MultipartException` | 요청 폭증 시 파일 업로드 자체 실패 |

---

### 비동기 처리 설계안

MinIO 업로드와 AI 추론을 분리해 클라이언트는 즉시 `202 Accepted`를 받고, 추론 결과는 폴링 또는 웹소켓으로 수신하는 구조다.

```
[비동기 흐름]

POST /ai/predict (파일 업로드)
    │
    ├─ 1. 파일 유효성 검사
    ├─ 2. MinIO 업로드 (동기 유지 - presigned URL 방식으로 대체 가능)
    ├─ 3. Job 큐에 추론 요청 등록 (task_id 발급)
    └─ 4. 202 Accepted { task_id } 즉시 반환
           │
           └─ [비동기 Worker]
               ├─ 큐에서 task 소비
               ├─ AI 서빙 호출
               ├─ MySQL 저장
               └─ task 상태 → COMPLETED

GET /ai/predict/status/{task_id}
    └─ { status: PENDING | PROCESSING | COMPLETED | FAILED,
         result: { prediction, confidence } }
```

---

### 구현 방안 비교

| 방안 | 기술 스택 | 장점 | 단점 |
|---|---|---|---|
| 인메모리 큐 | Spring `@Async` + ThreadPoolTaskExecutor | 추가 인프라 없음, 구현 단순 | Pod 재시작 시 큐 소실, 단일 인스턴스 한계 |
| Redis 큐 | Spring + Lettuce + Redis | 내구성, 분산 처리 가능 | Redis 추가 배포 필요 |
| Kafka | Spring Kafka + Kafka Cluster | 고처리량, 재처리 용이 | 운영 복잡도 높음, 소규모에 과도 |

현재 환경(로컬 VM 3노드, 학습 목적) 기준으로는 **Spring `@Async` 방식**이 현실적이다.  
프로덕션 전환 시에는 Redis 큐가 적절한 선택이다.

---

### Spring @Async 기반 구현 설계 (권장)

**1. ThreadPoolTaskExecutor 설정**

```java
@Configuration
@EnableAsync
public class AsyncConfig {
    @Bean("aiExecutor")
    public TaskExecutor aiTaskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(4);
        executor.setMaxPoolSize(8);
        executor.setQueueCapacity(50);
        executor.setThreadNamePrefix("ai-worker-");
        executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        executor.initialize();
        return executor;
    }
}
```

**2. 추론 Job 상태 관리**

```java
@Component
public class AiJobStore {
    // 실제 프로덕션에서는 Redis로 교체
    private final ConcurrentHashMap<String, AiJobStatus> store = new ConcurrentHashMap<>();

    public String createJob() {
        String taskId = UUID.randomUUID().toString();
        store.put(taskId, AiJobStatus.PENDING);
        return taskId;
    }

    public void updateStatus(String taskId, AiJobStatus status) {
        store.put(taskId, status);
    }

    public AiJobStatus getStatus(String taskId) {
        return store.getOrDefault(taskId, AiJobStatus.NOT_FOUND);
    }
}
```

**3. 비동기 추론 서비스**

```java
@Service
public class AsyncAiAnalysisService {

    @Async("aiExecutor")
    public CompletableFuture<Void> analyzeAsync(
            String taskId, String bucket, String objectKey) {

        jobStore.updateStatus(taskId, AiJobStatus.PROCESSING);
        try {
            AiPredictionResponse result = aiAnalysisService.analyze(bucket, objectKey);
            waferImageService.save(objectKey, result);
            jobStore.updateStatus(taskId, AiJobStatus.COMPLETED);
        } catch (Exception e) {
            jobStore.updateStatus(taskId, AiJobStatus.FAILED);
        }
        return CompletableFuture.completedFuture(null);
    }
}
```

**4. 컨트롤러 변경**

```java
// 기존 (동기)
@PostMapping("/predict")
public ResponseEntity<AiResultDto> predict(@RequestParam MultipartFile file) {
    String objectKey = minioUploader.upload(file);
    AiPredictionResponse result = aiAnalysisService.analyze(objectKey); // 블로킹
    Long id = waferImageService.save(objectKey, result);
    return ResponseEntity.ok(new AiResultDto(id, result));
}

// 변경 후 (비동기)
@PostMapping("/predict")
public ResponseEntity<TaskAcceptedDto> predict(@RequestParam MultipartFile file) {
    String objectKey = minioUploader.upload(file);  // MinIO 업로드는 동기 유지
    String taskId = jobStore.createJob();
    asyncAiAnalysisService.analyzeAsync(taskId, "wafer-images", objectKey);
    return ResponseEntity.accepted().body(new TaskAcceptedDto(taskId));
}

@GetMapping("/predict/status/{taskId}")
public ResponseEntity<JobStatusDto> getStatus(@PathVariable String taskId) {
    return ResponseEntity.ok(new JobStatusDto(taskId, jobStore.getStatus(taskId)));
}
```

---

### Frontend 폴링 연동

```javascript
// 추론 요청 후 폴링으로 결과 수신
const submitAndPoll = async (file) => {
  const { taskId } = await uploadAndAnalyze(file);     // POST /ai/predict → 202
  
  for (let i = 0; i < 30; i++) {                       // 최대 30초 폴링
    await new Promise(r => setTimeout(r, 1000));
    const { status, result } = await getStatus(taskId); // GET /ai/predict/status/{taskId}
    
    if (status === 'COMPLETED') return result;
    if (status === 'FAILED') throw new Error('추론 실패');
  }
  throw new Error('타임아웃');
};
```

웹소켓(STOMP) 방식으로 전환하면 폴링 오버헤드를 제거할 수 있으나, 현재 Nginx Ingress 설정에서 WebSocket 업그레이드 헤더(`Upgrade`, `Connection`) 처리를 위한 추가 어노테이션이 필요하다.

```yaml
# Ingress 어노테이션 추가 필요
nginx.ingress.kubernetes.io/proxy-read-timeout: "3600"
nginx.ingress.kubernetes.io/proxy-send-timeout: "3600"
nginx.ingress.kubernetes.io/configuration-snippet: |
  proxy_set_header Upgrade $http_upgrade;
  proxy_set_header Connection "upgrade";
```

---

### 비동기 처리 도입 시 기대 효과

| 항목 | 현재 (동기) | 비동기 도입 후 |
|---|---|---|
| 클라이언트 응답시간 | p95 9,060ms (30VU) | ~200ms (MinIO 업로드 완료 후 즉시 반환) |
| MinIO 병목 영향 | AI 추론 응답시간에 직접 반영 | 분리됨 (업로드 레이어만 영향) |
| AI 서빙 장애 시 | 클라이언트 타임아웃까지 블로킹 | Circuit Breaker + 즉시 FAILED 반환 |
| HPA 스케일아웃 Cold Start 영향 | p95 급등 | Worker 큐 버퍼링으로 흡수 |

---

### 미구현 사유 및 향후 계획

시간 제약으로 이번 구현 범위에서 제외했다. 현재는 Circuit Breaker + Readiness Probe 강화로 동기 구조의 단점을 부분적으로 완화한 상태다. 비동기 처리 도입은 프로덕션 전환 시 1순위 개선 항목이다.

</details>



<details>
<summary><h3>9. Circuit Breaker와 백업/복구 연계</h3></summary>
<br>

### AI 서빙 장애 시 데이터 일관성

Circuit Breaker(Resilience4j)가 OPEN 상태일 때 `/ai/predict` 요청은 `AiServerException`으로 즉시 반환된다. 이 경우 MinIO에 이미지가 업로드되었으나 MySQL에는 레코드가 저장되지 않는 **고아 이미지(orphan object)** 가 발생할 수 있다.

```
MinIO 업로드 성공
    ↓
AI 서빙 호출 → Circuit Breaker OPEN → 즉시 실패
    ↓
MySQL 저장 스킵
    ↓
MinIO에 이미지는 있으나 DB에 레코드 없음 (orphan)
```

---

### 고아 이미지 정리 방안

현재는 별도 정리 로직이 없다. MinIO 용량이 문제가 되는 시점에 아래 방식으로 정리할 수 있다.

```bash
# DB에 있는 filepath 목록 추출
kubectl exec -n storage \
  $(kubectl get pod -n storage -l app=mysql -o jsonpath='{.items[0].metadata.name}') \
  -- mysql -u root -p$MYSQL_ROOT_PASSWORD -sNe \
  "SELECT filepath FROM waferdb.wafer_image;" > /tmp/db_paths.txt

# MinIO 오브젝트 목록 추출
kubectl exec -n storage deployment/minio-minio -- \
  mc ls --recursive minio/wafer-images \
  --json | jq -r '.key' > /tmp/minio_paths.txt

# DB에 없는 MinIO 오브젝트 = 고아 이미지
comm -23 <(sort /tmp/minio_paths.txt) <(sort /tmp/db_paths.txt)
```

---

### Circuit Breaker 상태와 백업 권장 시점

| CB 상태 | 백업 권장 여부 | 이유 |
|---|---|---|
| CLOSED | ✅ 정상 | 정상 운영 상태 |
| OPEN | ⚠️ 주의 | 고아 이미지 발생 가능 구간, MySQL 백업은 안전 |
| HALF_OPEN | ✅ 정상 | 복구 검증 구간, 이미 OPEN 구간은 지남 |

OPEN 상태에서 수동 백업 시 MySQL과 MinIO 데이터 불일치 가능성이 있다. CLOSED 상태 확인 후 수동 백업을 실행하는 것을 권장한다.

```bash
# Circuit Breaker 상태 확인 (Actuator 메트릭)
curl -s http://api.wafer.local:32088/actuator/prometheus \
  | grep resilience4j_circuitbreaker_state
# resilience4j_circuitbreaker_state{name="aiCircuitBreaker",state="closed"} 1.0 ← 정상
```

</details>



<details>
<summary><h3>10. 운영 레퍼런스</h3></summary>
<br>

### 백업 상태 점검 체크리스트

**k3s-cp1에서 실행**

```bash
# 1. CronJob 스케줄 확인
kubectl get cronjob -n storage

# 2. 최근 Job 실행 이력 확인
kubectl get jobs -n storage --sort-by=.status.startTime

# 3. 마지막 백업 Job 로그 확인
kubectl logs -n storage \
  $(kubectl get pod -n storage -l job-name=mysql-backup \
  --sort-by=.metadata.creationTimestamp -o jsonpath='{.items[-1].metadata.name}')

# 4. MinIO 백업 버킷 용량 확인
kubectl exec -n storage deployment/minio-minio -- \
  mc du minio/wafer-backup
```

---

### 장애 대응 Quick Reference

| 증상 | 확인 명령 | 조치 |
|---|---|---|
| ai-serving 기동 불가 | `kubectl describe pod -n ai-serving` | wafer-model 버킷 파일 확인, 시나리오 C 복구 |
| 추론 결과 조회 불가 | `kubectl logs -n application -l app=backend` | MySQL 연결 확인, 시나리오 A 복구 |
| 이미지 표시 안 됨 | `kubectl exec minio -- mc ls wafer-images` | 시나리오 B 복구 |
| 백업 Job 실패 | `kubectl get jobs -n storage` | Job 로그 확인, 수동 재실행 |

---

### 한계 및 프로덕션 전환 시 개선 항목

현재 시스템은 학습 목적의 로컬 VM 환경으로 아래 한계가 있다.

**스토리지 단일 장애점**

- MySQL: Primary-Replica 이중화 미적용 (단일 StatefulSet)
- MinIO: 단일 Pod, Erasure Coding 미적용

→ CronJob 기반 정기 백업으로 RPO(Recovery Point Objective) ≈ 24시간 수준으로 보완

**백업 저장소 분리 미흡**

- 현재 백업이 동일 k3s-w1 노드의 MinIO에 저장됨
- k3s-w1 노드 자체 장애 시 운영 데이터와 백업이 동시에 소실될 수 있음

→ 프로덕션 전환 시 외부 오브젝트 스토리지(AWS S3, GCP GCS 등)로 오프사이트 백업 필수

**RTO(Recovery Time Objective)**

- MySQL 복구: 약 5~10분 (덤프 용량, 네트워크 속도에 따라 가변)
- MinIO 모델 복구 + ai-serving 재기동: 약 2~3분 (Readiness Probe 79초 포함)
- 전체 복구: 약 15~20분

</details>




<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [릴리즈 기록](https://github.com/msp-architect-2026/kim-minji/wiki/Release-Notes) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [리소스 및 비용 관리](https://github.com/msp-architect-2026/kim-minji/wiki/Resource-and-Cost-Management) |
