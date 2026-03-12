## ▍Backup System Setup

웨이퍼 결함 탐지 시스템의 영속 데이터는 두 가지다.

```
MySQL
MinIO
```

두 데이터의 특성이 다르기 때문에  
백업 전략도 서로 다르게 설계했다.

<br>

<details>
<summary><h3>1. 백업 대상</h3></summary>

| 대상 | 내용 |
|---|---|
| MySQL | 추론 결과 메타데이터 |
| MinIO | 이미지 파일 + AI 모델 |

데이터 유형

```
MySQL → 구조화 데이터
MinIO → 바이너리 오브젝트
```

따라서 백업 방식도 다르게 적용했다.

</details>

<br>

<details>
<summary><h3>2. 백업 전략</h3></summary>

| 대상 | 방식 | 스케줄 |
|---|---|---|
| MySQL | mysqldump | 02:00 |
| MinIO | mc mirror | 03:00 |

백업 저장 위치

```
wafer-backup bucket
```

파일 구조

```
wafer-backup
 ├ backup_YYYYMMDD.sql
 ├ wafer-images
 └ wafer-model
```

백업 간격을 1시간 둔 이유

```
MinIO 동시 write 방지
```

</details>

<br>

<details>
<summary><h3>3. 커스텀 백업 이미지</h3></summary>

mysqldump + mc를 동시에 포함한  
커스텀 이미지를 직접 빌드했다.

Dockerfile

```dockerfile
FROM debian:bookworm-slim

RUN apt-get update \
 && apt-get install default-mysql-client curl \
 && curl -O https://dl.min.io/client/mc/release/linux-arm64/mc \
 && chmod +x mc \
 && mv mc /usr/local/bin/mc
```

이미지

```
mysql-backup
```

사용 용도

```
MySQL 백업
MinIO 백업
```

</details>

<br>

<details>
<summary><h3>4. MySQL Backup CronJob</h3></summary>

스케줄

```
02:00
```

핵심 명령

```bash
mysqldump waferdb
```

백업 흐름

```
mysqldump
→ /tmp dump 생성
→ mc cp
→ MinIO wafer-backup
```

옵션

```
--no-tablespaces
```

MySQL 8 권한 문제 해결용이다.

</details>

<br>

<details>
<summary><h3>5. MinIO Backup CronJob</h3></summary>

스케줄

```
03:00
```

핵심 명령

```bash
mc mirror
```

백업 대상

```
wafer-images
wafer-model
```

mirror 특징

```
증분 백업
```

이미 동기화된 파일은 전송하지 않는다.

</details>

<br>

<details>
<summary><h3>6. CronJob 공통 설정</h3></summary>

| 설정 | 값 |
|---|---|
| successfulJobsHistoryLimit | 3 |
| failedJobsHistoryLimit | 1 |
| restartPolicy | OnFailure |
| imagePullPolicy | Always |

설정 목적

```
로그 유지
디버깅 가능
캐시 방지
```

</details>

<br>

<details>
<summary><h3>7. ArgoCD GitOps 관리</h3></summary>

Backup CronJob도

```
GitOps
```

로 관리한다.

Application

```yaml
kind: Application
metadata:
 name: backup
```

동기화 정책

```
prune true
selfHeal true
```

목적

```
Git 상태 = 클러스터 상태
```

</details>

<br>

<details>
<summary><h3>8. 백업 실행 확인</h3></summary>

CronJob 확인

```bash
kubectl get cronjob -n storage
```

Job 확인

```bash
kubectl get job -n storage
```

예시

```
mysql-backup
minio-backup
```

</details>

<br>

<details>
<summary><h3>9. MySQL 백업 로그</h3></summary>

로그 확인

```bash
kubectl logs job/mysql-backup
```

예시

```
backup_20260312.sql
1.41 MiB dump
```

정상 상태

```
MinIO 업로드 성공
```

</details>

<br>

<details>
<summary><h3>10. MinIO 백업 로그</h3></summary>

로그 확인

```bash
kubectl logs job/minio-backup
```

예시

```
34개 이미지 전송
83KiB
```

모델 백업

```
0B 전송
```

이는 정상이다.

이유

```
mc mirror 증분 방식
```

</details>

<br>

<details>
<summary><h3>11. 수동 백업 실행</h3></summary>

즉시 백업

```bash
kubectl create job mysql-backup-manual
```

또는

```bash
kubectl create job minio-backup-manual
```

상태 확인

```bash
kubectl get job
```

</details>

<br>

<details>
<summary><h3>12. 한계 및 개선</h3></summary>

현재 한계

| 문제 | 설명 |
|---|---|
| 보존 정책 없음 | 백업 파일 계속 증가 |
| 암호화 없음 | SQL 평문 |
| 복구 자동화 없음 | 수동 복구 |
| 알림 없음 | Job 실패 감지 불가 |

개선 방향

```
Lifecycle policy
Backup encryption
Restore automation
Alertmanager 연동
```

</details>

<br>

<details>
<summary><h3>13. 복구 절차</h3></summary>

MySQL 복구

```bash
mysql < backup.sql
```

MinIO 복구

```bash
mc mirror wafer-backup wafer-images
```

</details>