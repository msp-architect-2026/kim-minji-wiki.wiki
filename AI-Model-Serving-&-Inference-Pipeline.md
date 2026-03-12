
웨이퍼 결함 분류 모델을 REST API로 서빙하는 `ai-serving` 컴포넌트 구현 내용을 정리한다.  
FastAPI 기반으로 구현했으며, MinIO에서 모델을 런타임에 로딩하고 Kubernetes에서 HPA로 자동 확장되는 구조다.

**구현 범위**

- AI 모델 학습 (Kaggle)
- FastAPI 추론 서버
- MinIO 기반 모델 Lazy Loading
- Dockerfile (ARM64)
- GitLab CI/CD 파이프라인
- Helm Chart 배포

Circuit Breaker, Readiness Probe 강화는 별도 문서에서 다룬다.

<br>

<details>
<summary><h3>1. 배경 – 왜 이 구조인가</h3></summary>

### 도메인 컨텍스트

WM-811K는 반도체 제조 공정에서 수집된 웨이퍼 맵 데이터셋이다.

웨이퍼 맵은 웨이퍼 표면의 다이(die) 합불 정보를  
2D 격자로 표현한 것으로 결함 패턴 자체가 공정 문제의 원인을 나타낸다.

대표적인 패턴

| 패턴 | 의미 |
|---|---|
| Edge-Ring | 식각 공정 균일도 문제 |
| Center | CMP 압력 불균형 |
| Scratch | 연마 스크래치 |
| Random | 파티클 오염 |

이 시스템의 목적은 공정 엔지니어의 원인 분석 시간을 줄이는 것이다.

### 모델을 이미지에 포함하지 않은 이유

모델 파일 크기

```
533MB
```

이미지에 포함할 경우 문제

- 이미지 크기 증가
- CI 빌드 시간 증가
- 모델 교체 시 전체 이미지 재빌드 필요

따라서

```
MinIO wafer-model 버킷
```

에 모델을 저장하고 Pod 기동 시 다운로드하도록 설계했다.

단점

```
Cold Start
```

문제는 Readiness Probe로 해결했다.

</details>

<br>

<details>
<summary><h3>2. AI 모델 학습</h3></summary>

### 데이터셋

WM-811K (LSWMD)

```
총 샘플: 811,457
학습 데이터: 14,366
```

필터링 기준

- 26×26 웨이퍼 맵만 사용
- failureType 라벨 존재

### 입력 전처리

웨이퍼 픽셀 값 의미

| 값 | 의미 |
|---|---|
| 0 | 배경 |
| 1 | 정상 |
| 2 | 결함 |

단순 grayscale 변환 대신

```
3채널 one-hot encoding
```

을 사용했다.

```python
img = wafer.reshape(26, 26, 1)
img = np.repeat(img, 3, axis=2)
```

최종 입력 shape

```
(26, 26, 3)
```

### 클래스 불균형 해결

WM-811K 데이터는 심각한 클래스 불균형이 존재한다.

예시

```
Donut: 1개
Near-full: 16개
none: 13,489개
```

이를 해결하기 위해

```
AutoEncoder 기반 데이터 증강
```

을 적용했다.

AutoEncoder 구조

```
Input (26×26×3)
→ Conv2D
→ MaxPool
→ latent
→ ConvTranspose
→ UpSampling
→ Output
```

latent vector에 Gaussian noise를 추가해 synthetic 샘플을 생성한다.

### CNN 분류기 구조

```
Input (26×26×3)
→ Conv2D 16
→ Conv2D 64
→ Conv2D 128
→ Flatten
→ Dense 512
→ Dense 128
→ Dense 9
```

Pooling을 사용하지 않은 이유

```
입력 크기가 26×26으로 작기 때문
```

Pooling 사용 시 공간 정보 손실 발생.

### 모델 성능

| 항목 | 값 |
|---|---|
| Accuracy | 99% |
| Macro F1 | 0.97 |
| Weighted F1 | 0.99 |

### 모델 파일 업로드

모델 파일

```
wafer_defect_model.h5
```

MinIO 업로드

```bash
mc alias set minio http://localhost:9000 ACCESS SECRET
mc cp wafer_defect_model.h5 minio/wafer-model/
```

</details>

<br>

<details>
<summary><h3>3. FastAPI 서버 구현</h3></summary>

### 디렉토리 구조

```
ai-serving
 ├ app
 │  ├ app.py
 │  └ predict.py
 ├ requirements.txt
 ├ Dockerfile
 ├ .gitlab-ci.yml
 └ update-helm.sh
```

### 주요 라이브러리

```
fastapi
uvicorn
tensorflow
numpy
pillow
boto3
prometheus-fastapi-instrumentator
```

### 모델 Lazy Loading

```python
def get_model():
    global model
    if model is None:
        download_model_if_needed()
        model = tf.keras.models.load_model(MODEL_PATH)
    return model
```

모델은 싱글턴으로 로딩된다.

### 이미지 전처리

```python
img = Image.open(image_bytes).convert("RGB")
img = img.resize((26,26))
img = np.array(img)/255.0
img = img.reshape(1,26,26,3)
```

### MinIO에서 이미지 가져와 추론

```python
response = s3.get_object(Bucket=bucket, Key=key)
pred = model.predict(img)
```

</details>

<br>

<details>
<summary><h3>4. FastAPI 앱 구조</h3></summary>

### startup 시 모델 preload

```python
@asynccontextmanager
async def lifespan(app):
    await loop.run_in_executor(None, get_model)
```

모델 로딩 완료 전까지

```
/health → 503
```

을 반환한다.

### API 엔드포인트

Health

```
GET /health
```

Predict

```
POST /predict
```

Request

```json
{
 "bucket_name":"wafer-images",
 "object_key":"file.png"
}
```

Response

```json
{
 "prediction":"Edge-Ring",
 "confidence":0.97
}
```

</details>

<br>

<details>
<summary><h3>5. Dockerfile</h3></summary>

```dockerfile
FROM --platform=linux/arm64 python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app/ .

EXPOSE 8000

CMD ["uvicorn","app:app","--host","0.0.0.0","--port","8000"]
```

설계 포인트

- ARM64 환경 명시
- slim 이미지 사용
- 단일 스테이지 빌드
- 모델 파일 미포함

</details>

<br>

<details>
<summary><h3>6. GitLab CI/CD 파이프라인</h3></summary>

파이프라인 구조

```
build
update-helm
```

이미지 빌드

```
kaniko
```

사용 이유

```
Docker daemon 없이 빌드 가능
```

kaniko 실행

```yaml
/kaniko/executor \
 --context $CI_PROJECT_DIR \
 --dockerfile Dockerfile \
 --destination $IMAGE_NAME:$IMAGE_TAG
```

이미지 태그

```
SHA
latest
```

브랜치 전략

| branch | build | deploy |
|---|---|---|
| develop | O | X |
| main | O | O |

</details>

<br>

<details>
<summary><h3>7. Helm Chart 배포</h3></summary>

values.yaml 주요 설정

```yaml
replicaCount: 1

resources:
 requests:
   cpu: 500m
   memory: 1Gi
 limits:
   cpu: 1500m
   memory: 3Gi
```

HPA 설정

```yaml
minReplicas: 1
maxReplicas: 4
targetCPUUtilizationPercentage: 70
```

NodeSelector

```
k3s-ai2
```

AI 워크로드를 전용 노드에 배치한다.

</details>

<br>

<details>
<summary><h3>8. 배포 검증</h3></summary>

Pod 상태 확인

```bash
kubectl get pods -n ai-serving
```

로그 확인

```bash
kubectl logs -n ai-serving -l app=ai-serving
```

정상 로그

```
startup: 모델 로딩 시작
Downloading model from MinIO
Model loaded successfully
startup: 모델 로딩 완료
```

추론 테스트

```bash
curl -X POST http://ai.wafer.local:32088/predict
```

Metrics 확인

```bash
curl /metrics
```

</details>

<br>

<details>
<summary><h3>9. 한계 및 향후 개선</h3></summary>

현재 한계

### 실제 이미지 추론 불가

WM-811K는

```
웨이퍼 맵 데이터
```

실제 현미경 이미지에는 적용 불가.

### 동기식 추론

MinIO + 추론이 직렬 처리된다.

고부하 시 병목 발생 가능.

### 모델 버전 관리 없음

현재

```
단일 모델 파일
```

향후

```
MLflow
모델 버전 관리
```

도입 필요.

### GPU 미사용

현재

```
CPU inference
```

향후

```
GPU + Triton Server
```

도입 가능.

</details>