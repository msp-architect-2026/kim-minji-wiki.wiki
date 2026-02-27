

## ▍요약

본 문서는 웨이퍼 결함 분류 AI 시스템의  
데이터 보호 및 장애 발생 시 복구 절차를 정의한다.

PoC 환경이지만, 실제 운영을 가정하여  
MySQL 데이터, MinIO 객체, 모델 파일, Kubernetes 설정에 대한  
백업 및 복구 전략을 체계적으로 설계한다.

- 데이터 계층 우선 보호 (MySQL / MinIO)
- 모델 버전 보존 전략
- GitOps 기반 설정 복구 가능
- 정기 백업 + 수동 복구 절차 정의

---

<details>
<summary><h3>1. 백업 대상 범위</h3></summary>

| 대상 | 유형 | 중요도 |
|------|------|--------|
| MySQL | 추론 결과 / 통계 데이터 | ★★★★★ |
| MinIO | 원본 이미지 객체 | ★★★★★ |
| Model 파일 (.h5) | 추론 모델 | ★★★★☆ |
| Helm Chart | 배포 정의 | ★★★☆☆ |
| Kubernetes Secret | 접근 키/비밀번호 | ★★★★★ |

</details>

<br>

<details>
<summary><h3>2. MySQL 백업 전략</h3></summary>

### ▍백업 방식

| 방식 | 설명 |
|------|------|
| Logical Backup | mysqldump 기반 SQL 백업 |
| 주기 | 일 1회 (권장) |
| 보관 기간 | 7~30일 |
| 저장 위치 | MinIO 또는 별도 스토리지 |

### ▍백업 명령 예시

```bash
mysqldump -u <user> -p<password> waferdb > waferdb_backup_YYYYMMDD.sql
```

### ▍복구 절차

```bash
mysql -u <user> -p<password> waferdb < waferdb_backup_YYYYMMDD.sql
```

### ▍복구 검증

| 항목 | 확인 방법 |
|------|------------|
| 테이블 존재 여부 | SHOW TABLES; |
| 데이터 건수 | SELECT COUNT(*) FROM wafer_image; |
| API 조회 정상 | /api/images 테스트 |

</details>

<br>

<details>
<summary><h3>3. MinIO 백업 전략</h3></summary>

### ▍백업 대상

| Bucket | 설명 |
|--------|------|
| wafer-images | 원본 이미지 |
| wafer-exports | (선택) 리포트 데이터 |

### ▍백업 방식

| 방식 | 설명 |
|------|------|
| Bucket Sync | mc mirror 사용 |
| 주기 | 주 1회 또는 필요 시 |
| 위치 | 외부 스토리지 |

### ▍백업 명령 예시

```bash
mc mirror minio/wafer-images /backup/wafer-images
```

### ▍복구 절차

```bash
mc mirror /backup/wafer-images minio/wafer-images
```

### ▍복구 검증

| 항목 | 확인 방법 |
|------|------------|
| 객체 수 | mc ls |
| 업로드 테스트 | 이미지 업로드 |
| 다운로드 테스트 | Presigned URL 확인 |

</details>

<br>

<details>
<summary><h3>4. 모델 파일 백업 전략</h3></summary>

### ▍보호 대상
- CNN .h5 모델 파일
- 모델 버전별 디렉토리 보관

### ▍전략

| 항목 | 방법 |
|------|------|
| 모델 저장 | Git 제외 (대용량) |
| 모델 버전 | model_version 기준 폴더 관리 |
| 백업 위치 | MinIO 또는 별도 스토리지 |

### ▍복구 절차

1. 모델 파일 복사  
2. Helm values의 modelVersion 수정  
3. ArgoCD Sync  
4. /health/ready 확인  

</details>

<br>

<details>
<summary><h3>5. Kubernetes 설정 복구 전략</h3></summary>

### ▍GitOps 기반 복구

| 대상 | 복구 방식 |
|------|------------|
| Deployment | Git 재동기화 |
| Service | Git 기준 |
| Ingress | Git 기준 |
| Helm Chart | Git Revision 기준 |

### ▍ArgoCD 복구

1. ArgoCD Application 선택  
2. History 확인  
3. 이전 Revision Rollback  
4. Sync 완료 확인  

</details>

<br>

<details>
<summary><h3>6. Secret 복구 전략</h3></summary>

### ▍Secret 관리 원칙

| 항목 | 정책 |
|------|------|
| DB 비밀번호 | 별도 안전 저장 |
| MinIO Key | 암호화 저장 |
| Slack Webhook | 외부 안전 보관 |

### ▍Secret 재적용 예시

```bash
kubectl apply -f secret.yaml -n application
```

</details>

<br>

<details>
<summary><h3>7. 재해 복구 시나리오</h3></summary>

### ▍시나리오 1 — MySQL 손상

1. Pod 상태 확인  
2. 새 DB 기동  
3. 백업 SQL 복원  
4. API 검증  

### ▍시나리오 2 — MinIO 데이터 손실

1. Bucket 상태 확인  
2. 백업 디렉토리에서 복구  
3. 객체 접근 테스트  

### ▍시나리오 3 — 클러스터 재구성

1. k3s 재설치  
2. ArgoCD 설치  
3. Git Repo Sync  
4. Secret 재적용  
5. DB/MinIO 복원  

</details>

<br>

<details>
<summary><h3>8. 백업 주기 권장 표</h3></summary>

| 항목 | 권장 주기 |
|------|------------|
| MySQL | 매일 |
| MinIO | 주 1회 |
| 모델 파일 | 버전 변경 시 |
| Helm Chart | Git 관리 |
| Secret | 변경 시 즉시 |

</details>

<br>

<details>
<summary><h3>9. 백업 검증 체크리스트</h3></summary>

| 항목 | 확인 |
|------|------|
| 백업 파일 생성 여부 | 파일 존재 확인 |
| SQL 복원 테스트 | 테스트 DB 복구 |
| MinIO 복원 테스트 | 일부 객체 복원 |
| 모델 재배포 테스트 | /health/ready 정상 |

</details>

<br>

