
<details>
<summary><h3>1. 개요</h3></summary>

웨이퍼 결함 분류 모델을 REST API로 서빙하는 `ai-serving` 컴포넌트의 구현 과정을 기술한다. FastAPI 기반으로 구현했으며, MinIO에서 모델을 런타임에 로딩하고 Kubernetes 위에서 HPA로 자동 확장되는 구조다.

**구현 범위:**
- AI 모델 학습 (Kaggle)
- FastAPI 추론 서버 구현
- MinIO 기반 모델 Lazy Loading
- Dockerfile (ARM64)
- GitLab CI/CD 파이프라인
- Helm Chart 배포

> Circuit Breaker, Readiness Probe 강화는 각각 별도 문서에서 다룬다.

</details>

---

<details>
<summary><h3>2. 배경 - 왜 이 구조인가</h3></summary>

### 도메인 컨텍스트

WM-811K는 반도체 제조 공정에서 수집된 웨이퍼 맵 데이터셋이다. 웨이퍼 맵이란 웨이퍼 표면의 다이(die) 단위 합불 정보를 2D 격자로 표현한 것으로, 결함 패턴의 형태가 공정 이상의 원인을 직접적으로 나타낸다.

| 패턴 | 원인 |
|---|---|
| Edge-Ring | 웨이퍼 엣지 전체 링 형태 결함 → 식각(etch) 균일도 불량 |
| Center | 중심부 집중 결함 → CMP(화학기계연마) 압력 불균형 |
| Scratch | 선형 결함 → 핸들링 또는 연마 스크래치 |
| Random | 무작위 분포 → 파티클 오염 |

이 시스템은 해당 패턴을 자동 분류해 공정 엔지니어의 원인 분석 시간을 단축하는 것이 목적이다.

---

### 모델을 이미지에 포함하지 않은 이유

모델 파일 크기가 533MB다. 이를 컨테이너 이미지에 포함하면 아래 문제가 발생한다.

- 이미지 크기 비대 → CI 빌드/push 시간 증가
- 모델 교체 시마다 전체 이미지 재빌드 필요
- GitLab Registry 용량 낭비

대신 MinIO `wafer-model` 버킷에 모델을 저장하고, pod 기동 시 다운로드하는 구조를 채택했다. 모델 교체가 배포 없이 가능하고 이미지는 경량 상태를 유지한다. 단, Cold Start 문제가 발생하며 이는 Readiness Probe 강화로 해결했다(별도 문서 참조).

</details>

---

<details>
<summary><h3>3. AI 모델 학습</h3></summary>

### 데이터셋

- **WM-811K (LSWMD)**: 811,457개 웨이퍼 맵 샘플
- **필터링 조건**: 26×26 크기만 선별, `failureType` 라벨 있는 것만 사용
- **최종 학습 데이터**: 14,366개

---

### 입력 전처리 설계

웨이퍼 맵 픽셀값은 아래 세 가지 의미를 갖는다.

| 값 | 의미 |
|---|---|
| 0 | 배경 (웨이퍼 외부) |
| 1 | 정상 다이 |
| 2 | 결함 다이 |

단순 grayscale→RGB 복사가 아니라 각 값을 3채널 one-hot encoding으로 변환한다. 각 채널이 "배경인가", "정상인가", "결함인가"라는 독립된 의미를 갖게 되어 모델이 결함 패턴을 더 명확하게 학습할 수 있다.

```python
# 픽셀값 (0,1,2) → 3채널 one-hot
img = wafer.reshape(26, 26, 1)
img = np.repeat(img, 3, axis=2)  # (26, 26, 3)
```

최종 입력 shape: `(26, 26, 3)`

---

### 클래스 불균형 해소 - AutoEncoder 증강

WM-811K는 심각한 클래스 불균형이 존재한다. `none` 클래스가 압도적으로 많고 `Donut`은 불과 1개 샘플이다. 일반적인 flip/rotate 증강은 웨이퍼 맵의 공간적 패턴을 훼손할 수 있어, AutoEncoder 기반 생성형 증강을 적용했다.

**AutoEncoder 구조:**

```
Input (26×26×3)
→ Conv2D(64, 3×3, relu, same)
→ MaxPool2D                     ← latent: 13×13×64
→ Conv2DTranspose(64, 3×3, relu, same)
→ UpSampling2D
→ Conv2DTranspose(3, 3×3, sigmoid, same)
→ Output (26×26×3)
```

Encoder로 압축한 latent vector에 가우시안 노이즈를 주입하고 Decoder로 복원하면, 원본과 유사하지만 다른 synthetic 웨이퍼 이미지가 생성된다. 소수 클래스에 이 방식으로 증강 샘플을 추가했다.

---

### CNN 분류기 구조

```
Input: (26, 26, 3)
→ Conv2D(16, 3×3, relu, same)
→ Conv2D(64, 3×3, relu, same)
→ Conv2D(128, 3×3, relu, same)
→ Flatten
→ Dense(512, relu)
→ Dense(128, relu)
→ Dense(9, softmax)

Total params: 44,453,259 (169.58 MB)
```

**Pooling을 사용하지 않은 이유**: 입력이 26×26으로 이미 소형이다. Pooling 적용 시 공간 해상도가 급격히 감소해 `Edge-Ring`, `Scratch` 같은 위치 의존적 결함 패턴의 구분이 어려워진다. same padding Conv만 쌓아 위치 정보를 보존했다.

**학습 설정**: Optimizer Adam, Loss categorical_crossentropy, 3-Fold Cross Validation

---

### 모델 성능

| 항목 | 수치 |
|---|---|
| Accuracy | 99% |
| Macro avg F1 | 0.97 |
| Weighted avg F1 | 0.99 |

주요 오분류 패턴은 `none` 클래스가 13,489개로 압도적이어서 경계 샘플이 `none`으로 흡수되는 경향이 있다. `Donut`(1개), `Near-full`(16개)은 샘플 수 자체가 너무 적어 100% 정확도이지만 통계적 신뢰도가 낮다.

---

### 모델 파일 MinIO 업로드

학습 완료 후 `wafer_defect_model.h5`(533MB)를 MinIO `wafer-model` 버킷에 업로드한다.

```bash
# k3s-w1에서 실행
mc alias set minio http://localhost:9000 <ACCESS_KEY> <SECRET_KEY>
mc cp wafer_defect_model.h5 minio/wafer-model/wafer_defect_model.h5
mc ls minio/wafer-model
```

</details>

---

<details>
<summary><h3>4. FastAPI 서버 구현</h3></summary>

### 디렉토리 구조

```
ai-serving/
├── app/
│   ├── app.py          # FastAPI 앱, lifespan, 엔드포인트
│   └── predict.py      # 모델 로딩, 전처리, 추론 로직
├── requirements.txt
├── Dockerfile
├── .gitlab-ci.yml
└── update-helm.sh
```

---

### requirements.txt

```
fastapi
uvicorn[standard]
pillow
numpy
tensorflow
boto3
prometheus-fastapi-instrumentator
```

`tensorflow`는 버전 고정 없이 latest를 사용한다. `python:3.11-slim` (ARM64) 베이스 이미지 기준으로 pip install 시 tensorflow가 aarch64 wheel을 자동으로 설치하므로 별도 `tensorflow-aarch64` 패키지가 불필요하다.

---

### predict.py

**모델 다운로드 및 싱글턴 로딩:**

```python
import boto3, numpy as np, os
from PIL import Image
import tensorflow as tf

MINIO_ENDPOINT = os.getenv("MINIO_ENDPOINT")
MODEL_BUCKET   = os.getenv("MODEL_BUCKET", "wafer-model")
MODEL_KEY      = os.getenv("MODEL_KEY", "wafer_defect_model.h5")
MODEL_PATH     = "/tmp/wafer_defect_model.h5"

CLASS_NAMES = [
    "Center", "Donut", "Edge-Loc", "Edge-Ring",
    "Loc", "Near-full", "Random", "Scratch", "none"
]

model = None

def download_model_if_needed():
    if not os.path.exists(MODEL_PATH):
        print(f"Downloading model from MinIO: {MODEL_BUCKET}/{MODEL_KEY}")
        s3 = boto3.client(
            "s3",
            endpoint_url=MINIO_ENDPOINT,
            aws_access_key_id=os.getenv("MINIO_ACCESS_KEY"),
            aws_secret_access_key=os.getenv("MINIO_SECRET_KEY"),
            region_name="us-east-1",   # MinIO 호환용 더미값
        )
        s3.download_file(MODEL_BUCKET, MODEL_KEY, MODEL_PATH)
        print(f"Model downloaded to {MODEL_PATH}")

def get_model():
    global model
    if model is None:
        download_model_if_needed()
        model = tf.keras.models.load_model(MODEL_PATH)
        print("Model loaded successfully")
    return model
```

**전처리 파이프라인:**

추론 시 PIL로 이미지를 열면 실제 RGB 픽셀값(0~255)이 들어온다. `/255.0` 정규화를 통해 0~1 범위로 변환한다. AutoEncoder decoder 출력이 이미 0~1 범위의 RGB 이미지 형태이므로 일관성이 유지된다.

```python
def preprocess_image(image_bytes):
    img = Image.open(image_bytes).convert("RGB")
    img = img.resize((26, 26))
    img = np.array(img) / 255.0       # 0~1 정규화
    img = img.reshape(1, 26, 26, 3)   # 배치 차원 추가
    return img
```

**MinIO에서 이미지 가져와 추론:**

```python
def predict_from_minio(bucket_name: str, object_key: str):
    s3 = boto3.client(
        "s3",
        endpoint_url=MINIO_ENDPOINT,
        aws_access_key_id=os.getenv("MINIO_ACCESS_KEY"),
        aws_secret_access_key=os.getenv("MINIO_SECRET_KEY"),
        region_name="us-east-1",
    )
    response   = s3.get_object(Bucket=bucket_name, Key=object_key)
    img        = preprocess_image(response["Body"])
    m          = get_model()
    preds      = m.predict(img)
    class_idx  = np.argmax(preds[0])
    confidence = float(preds[0][class_idx])
    return CLASS_NAMES[class_idx], confidence
```

---

### app.py

**lifespan으로 startup 시 모델 preload:**

기존에는 `/health`가 서버 기동 즉시 200을 반환했다. 이렇게 하면 pod가 Ready 상태가 된 후에도 모델이 메모리에 없어 첫 요청 시 Cold Start가 발생한다. lifespan을 사용해 앱 시작 시 모델을 미리 로딩하고, 완료 전까지 `/health`가 503을 반환하도록 변경했다.

```python
from fastapi import FastAPI, HTTPException
from contextlib import asynccontextmanager
from pydantic import BaseModel
from predict import get_model, predict_from_minio
from prometheus_fastapi_instrumentator import Instrumentator
import asyncio

model_ready = False

@asynccontextmanager
async def lifespan(app: FastAPI):
    global model_ready
    print("startup: 모델 로딩 시작")
    loop = asyncio.get_event_loop()
    await loop.run_in_executor(None, get_model)  # blocking IO를 executor로 처리
    model_ready = True
    print("startup: 모델 로딩 완료")
    yield

app = FastAPI(lifespan=lifespan)
Instrumentator().instrument(app).expose(app)   # /metrics 노출

class PredictRequest(BaseModel):
    bucket_name: str
    object_key: str

@app.get("/health")
def health():
    if not model_ready:
        raise HTTPException(status_code=503, detail="Model not ready")
    return {"status": "UP"}

@app.post("/predict")
def predict(req: PredictRequest):
    if not model_ready:
        raise HTTPException(status_code=503, detail="Model not ready")
    try:
        prediction, confidence = predict_from_minio(req.bucket_name, req.object_key)
        return {"prediction": prediction, "confidence": confidence}
    except FileNotFoundError:
        raise HTTPException(status_code=503, detail="Image not found in MinIO")
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))
```

</details>

---

<details>
<summary><h3>5. Dockerfile</h3></summary>

```dockerfile
FROM --platform=linux/arm64 python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app/ .

EXPOSE 8000
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

**설계 포인트:**

| 항목 | 이유 |
|---|---|
| `--platform=linux/arm64` 명시 | 맥북 M5 기반 UTM VM이 aarch64 아키텍처. kaniko가 ARM64 환경에서 native 빌드 |
| `python:3.11-slim` | 불필요한 패키지 제거로 이미지 경량화 |
| 단일 스테이지 | Python 앱은 빌드 아티팩트 분리가 불필요 (Java 멀티스테이지와 다른 점) |
| 모델 파일 미포함 | 533MB 모델은 MinIO에서 런타임 다운로드 |

</details>

---

<details>
<summary><h3>6. GitLab CI/CD 파이프라인</h3></summary>

### .gitlab-ci.yml

```yaml
stages:
  - build
  - update-helm

variables:
  IMAGE_NAME: gitlab.local:5050/root/kim-minji-ai
  IMAGE_TAG: $CI_COMMIT_SHORT_SHA

build_and_push:
  stage: build
  image:
    name: gcr.io/kaniko-project/executor:v1.23.2-debug
    entrypoint: [""]
  tags:
    - arm64
    - docker
  script:
    - mkdir -p /kaniko/.docker
    - echo "{\"auths\":{\"gitlab.local:5050\":{\"username\":\"$CI_REGISTRY_USER\",\"password\":\"$CI_REGISTRY_PASSWORD\"}}}" > /kaniko/.docker/config.json
    - /kaniko/executor
        --context $CI_PROJECT_DIR
        --dockerfile $CI_PROJECT_DIR/Dockerfile
        --destination $IMAGE_NAME:$IMAGE_TAG
        --destination $IMAGE_NAME:latest
        --insecure
        --skip-tls-verify
  only:
    - develop
    - main

update-helm:
  stage: update-helm
  image: alpine:latest
  tags:
    - arm64
    - docker
  script:
    - sh update-helm.sh
  only:
    - main
```

**설계 포인트:**

| 항목 | 이유 |
|---|---|
| kaniko 사용 | k3s-w1의 gitlab-runner가 Kubernetes executor → Docker daemon 직접 접근 불가. kaniko는 DaemonSocket 없이 컨테이너 내부에서 빌드 가능 |
| `--insecure`, `--skip-tls-verify` | GitLab Registry가 HTTP(포트 5050)로 운영되므로 TLS 검증 비활성화 |
| 이중 태그 | `$CI_COMMIT_SHORT_SHA`(롤백 추적용) + `latest` 동시 push |
| 브랜치 전략 | `develop`: build만 실행(이미지 검증) / `main`: build + update-helm(실제 배포) |

---

### update-helm.sh

```sh
#!/bin/sh
apk add --no-cache git
git config --global user.email "gitlab-ci@gitlab.local"
git config --global user.name "GitLab CI"
git config --global http.sslVerify false

git clone http://root:${HELM_REPO_TOKEN}@gitlab.local:8929/root/kim-minji-helm.git
cd kim-minji-helm
sed -i "s/tag:.*/tag: \"${CI_COMMIT_SHORT_SHA}\"/" ai-serving/values.yaml
git add ai-serving/values.yaml
git commit -m "ci update ai-serving tag ${CI_COMMIT_SHORT_SHA}"
git push origin main
```

**동작 흐름:**

1. alpine에서 git 설치
2. `HELM_REPO_TOKEN`으로 kim-minji-helm 레포 clone
3. `sed`로 `ai-serving/values.yaml`의 `tag:` 값을 SHA로 교체
4. push → ArgoCD 3분 내 감지 → 자동 배포

**`HELM_REPO_TOKEN` 등록:**

```
GitLab → kim-minji-ai → Settings → CI/CD → Variables
→ Add variable
   Key:    HELM_REPO_TOKEN
   Value:  <GitLab Personal Access Token (api, write_repository 권한)>
   Masked: true
```

</details>

---

<details>
<summary><h3>7. Helm Chart 배포 구성</h3></summary>

### ai-serving values.yaml 주요 설정

```yaml
replicaCount: 1

image:
  repository: gitlab.local:5050/root/kim-minji-ai
  tag: "abc1234"   # CI에 의해 자동 업데이트

resources:
  requests:
    cpu: 500m
    memory: 1Gi
  limits:
    cpu: 1500m
    memory: 3Gi

nodeSelector:
  kubernetes.io/hostname: k3s-ai2   # AI 전용 노드 고정

autoscaling:
  enabled: true
  minReplicas: 1
  maxReplicas: 4
  targetCPUUtilizationPercentage: 70

env:
  - name: MINIO_ENDPOINT
    value: "http://minio-minio.storage.svc.cluster.local:9000"
  - name: MODEL_BUCKET
    value: "wafer-model"
  - name: MODEL_KEY
    value: "wafer_defect_model.h5"

readinessProbe:
  httpGet:
    path: /health
    port: 8000
  initialDelaySeconds: 60
  periodSeconds: 10
  failureThreshold: 12

livenessProbe:
  httpGet:
    path: /health
    port: 8000
  initialDelaySeconds: 120
  periodSeconds: 30
  failureThreshold: 6
```

**설계 포인트:**

**① 노드 고정 (k3s-ai2)**: ai-serving은 CPU 집약적 추론 워크로드다. k3s-ai2를 전용 노드로 분리해 frontend/backend/mysql/minio가 올라간 k3s-w1에 영향을 주지 않는다.

**② memory requests 1Gi**: 모델 파일 533MB + 추론 시 텐서 연산 메모리를 감안한 수치다. limits 3Gi는 HPA 스케일아웃 시 pod 4개가 동시에 모델을 올릴 경우(4×1Gi)를 고려해 노드 메모리(8G) 고갈 방지.

---

### ArgoCD syncPolicy

```yaml
syncPolicy:
  automated: {}   # auto-sync만 활성화
  syncOptions:
    - CreateNamespace=true
```

인프라 컴포넌트(ingress, monitoring)와 달리 `prune`, `selfHeal`을 활성화하지 않았다. AI 서빙은 수동으로 replica를 조정하거나 임시 테스트가 필요한 경우가 있어 Git 상태를 엄격하게 강제하지 않는다.

</details>

---

<details>
<summary><h3>8. 배포 검증</h3></summary>

### pod 상태 확인

```bash
# k3s-cp1에서 실행
kubectl get pods -n ai-serving -w
```

기동 직후 `0/1 Running` 상태에서 모델 로딩이 완료되면 `1/1 Running`으로 전환된다.

---

### 모델 로딩 로그 확인

```bash
# k3s-cp1에서 실행
kubectl logs -n ai-serving -l app=ai-serving -f
```

정상 로딩 시 다음 순서로 출력된다.

```
startup: 모델 로딩 시작
Downloading model from MinIO: wafer-model/wafer_defect_model.h5
Model downloaded to /tmp/wafer_defect_model.h5
Model loaded successfully
startup: 모델 로딩 완료
```

---

### 추론 동작 검증

```bash
# 맥북에서 실행
curl -X POST http://ai.wafer.local:32088/predict \
  -H "Content-Type: application/json" \
  -d '{"bucket_name": "wafer-images", "object_key": "wafer-images/2026/03/07/<파일명>.png"}'
```

예상 응답:

```json
{"prediction": "Edge-Ring", "confidence": 0.97}
```

---

### 메트릭 엔드포인트 확인

```bash
# 맥북에서 실행
curl http://ai.wafer.local:32088/metrics | grep http_requests_total
```

</details>

---

<details>
<summary><h3>9. 한계 및 향후 개선</h3></summary>

**① 실제 웨이퍼 이미지 불가**

WM-811K는 웨이퍼 맵(0/1/2 픽셀) 데이터셋이다. 실제 반도체 공정에서 촬영한 현미경 이미지를 입력하면 의미 있는 추론이 불가하다. 이 시스템은 웨이퍼 맵 패턴 분류 데모 목적이다.

**② 동기식 추론으로 인한 병목**

MinIO 업로드와 AI 추론이 직렬로 처리되어 30VU 이상 고부하 시 MinIO 병목이 발생한다. 비동기 분리(프론트엔드 폴링/웹소켓 연동)로 개선 가능하다.

**③ 모델 버전 관리 없음**

MinIO에 단일 파일로 저장되어 롤백 시 수동 교체가 필요하다. MLflow 또는 파일명 기반 버전 관리 체계 도입이 필요하다.

**④ CPU 기반 추론 한계**

GPU 없는 CPU 기반 추론이라 처리 속도에 구조적 한계가 있다. 실제 프로덕션에서는 Triton Inference Server + GPU 노드 도입을 검토해야 한다.

</details>



<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [데이터 모델 및 ERD(after)](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Data-Model-and-ERD-%E2%80%90-after) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [Backend 구현](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Backend-API-Development) |
