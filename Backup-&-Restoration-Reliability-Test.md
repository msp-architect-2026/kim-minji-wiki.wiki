<details>
<summary><h3>1. 개요</h3></summary>

<br>

MySQL과 MinIO에 대해 정기 백업 CronJob이 설계대로 동작하는지 검증했다. 백업 파일이 MinIO `wafer-backup` 버킷에 정상 저장되는 것을 확인했다.

</details>

<br>

<details>
<summary><h3>2. 백업 구성</h3></summary>

<br>

| 항목 | MySQL 백업 | MinIO 백업 |
|---|---|---|
| 스케줄 | 매일 새벽 2시 | 매일 새벽 3시 |
| 방식 | mysqldump → SQL 파일 | mc mirror (증분 백업) |
| 저장 위치 | wafer-backup 버킷 | wafer-backup/wafer-images, wafer-backup/wafer-model |
| 파일명 규칙 | backup_YYYYMMDD_HHMMSS.sql | 원본 경로 그대로 미러링 |

</details>

<br>

<details>
<summary><h3>3. 백업 Job 실행 이력 확인</h3></summary>

<br>

```bash
# k3s-cp1에서
kubectl get pods -n storage | grep backup
```

```
minio-backup-29551860-nvtv9   0/1     Completed   0   2d6h
minio-backup-29553300-lskx6   0/1     Completed   0   30h
minio-backup-29554740-6ztt4   0/1     Completed   0   6h29m
mysql-backup-29551800-l9rnw   0/1     Completed   0   2d7h
mysql-backup-29553240-8r5b8   0/1     Completed   0   31h
mysql-backup-29554680-wph8t   0/1     Completed   0   7h29m
```

MySQL / MinIO 모두 3회 연속 Completed. 실패 없음.

</details>

<br>

<details>
<summary><h3>4. MySQL 백업 로그 확인</h3></summary>

<br>

```bash
kubectl logs -n storage mysql-backup-29554680-wph8t
```

```
백업 시작: backup_20260312_020001.sql
Added `local` successfully.
`/tmp/backup_20260312_020001.sql` -> `local/wafer-backup/backup_20260312_020001.sql`
┌──────────┬─────────────┬──────────┬─────────────┐
│ Total    │ Transferred │ Duration │ Speed       │
│ 1.41 MiB │ 1.41 MiB    │ 00m00s   │ 40.06 MiB/s │
└──────────┴─────────────┴──────────┴─────────────┘
백업 완료: wafer-backup/backup_20260312_020001.sql
```

waferdb 전체 덤프 **1.41 MiB**가 MinIO `wafer-backup` 버킷에 정상 저장됐다.

</details>

<br>

<details>
<summary><h3>5. MinIO 백업 로그 확인</h3></summary>

<br>

```bash
kubectl logs -n storage minio-backup-29554740-6ztt4
```

```
MinIO 백업 시작
# wafer-images 버킷 증분 백업 (신규/변경 파일만 전송)
`local/wafer-images/...` -> `local/wafer-backup/wafer-images/...`
...
┌───────────┬─────────────┬──────────┬─────────────┐
│ Total     │ Transferred │ Duration │ Speed       │
│ 83.37 KiB │ 83.37 KiB   │ 00m01s   │ 56.60 KiB/s │
└───────────┴─────────────┴──────────┴─────────────┘
MinIO 백업 완료
```

`mc mirror` 증분 백업으로 신규/변경 파일만 전송됐다.  
`wafer-model` 버킷(533MB AI 모델)은 변경 없어 0B 전송으로 정상 처리됐다.

</details>

<br>

<details>
<summary><h3>6. 수동 백업 실행 방법</h3></summary>

<br>

정기 스케줄 외 즉시 백업이 필요한 경우:

```bash
# k3s-cp1에서 - MySQL 즉시 백업
kubectl create job --from=cronjob/mysql-backup mysql-backup-manual -n storage

# MinIO 즉시 백업
kubectl create job --from=cronjob/minio-backup minio-backup-manual -n storage

# 실행 결과 확인
kubectl logs -n storage job/mysql-backup-manual
kubectl logs -n storage job/minio-backup-manual
```

</details>

<br>

<details>
<summary><h3>7. 한계 및 향후 개선</h3></summary>

<br>

### 현재 한계

- 복구(restore) 절차는 검증하지 않았음. 백업 파일 생성까지만 확인.
- MinIO 자체가 단일 pod라 MinIO pod 장애 시 백업 파일 접근 불가
- 백업 보존 기간 정책 미적용 (오래된 백업 자동 삭제 없음)

---

### 향후 개선

- MySQL restore 절차 문서화 및 주기적 복구 드릴 수행
- MinIO 분산 모드 전환으로 백업 스토리지 가용성 확보
- MinIO Lifecycle Policy로 30일 이상 백업 자동 삭제 적용

</details>



<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [장애 주입 테스트](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Chaos-Engineering:-Fault-Injection-Testing) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [성능 개선 기록](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Performance-Optimization-Records) |