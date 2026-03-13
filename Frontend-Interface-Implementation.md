<details>
<summary><h3>1. 개요</h3></summary>
<br>

웨이퍼 결함 탐지 시스템의 프론트엔드는 React(Vite) 기반 SPA로 구현했다. 반도체 검사 데이터를 시각화하고, 웨이퍼 이미지 업로드 및 AI 추론 결과를 확인하는 운영자용 대시보드다. Nginx로 서빙하며 Helm Chart + ArgoCD GitOps 파이프라인으로 배포된다.

</details>

<br>



<details>
<summary><h3>2. 기술 스택</h3></summary>
<br>

| 항목 | 기술 | 버전 | 선택 이유 |
|------|------|------|-----------|
| UI 프레임워크 | React | 19.1.0 | 컴포넌트 기반 상태 관리, 생태계 |
| 빌드 도구 | Vite | 6.3.5 | 빠른 HMR, ES module 기반 빌드 |
| 라우팅 | react-router-dom | 7.6.1 | SPA 클라이언트 라우팅 |
| HTTP 클라이언트 | axios | 1.9.0 | 인터셉터, 에러 처리 편의성 |
| 차트 | recharts | 3.8.0 | React 친화적 SVG 차트 |
| 스타일링 | Tailwind CSS | 3.4.1 | 유틸리티 클래스 기반 인라인 스타일 |
| 서빙 | Nginx (Alpine) | latest | 경량 정적 파일 서빙, SPA fallback 처리 |

> `jspdf`, `jspdf-autotable`도 의존성에 포함되어 있으나 현재 CSV 내보내기는 Blob 방식으로 직접 구현. 미사용 의존성으로 향후 정리 필요.

</details>

<br>



<details>
<summary><h3>3. 프로젝트 구조</h3></summary>
<br>

```
kim-minji-frontend/
├── Dockerfile
├── .gitlab-ci.yml
├── update-helm.sh
├── vite.config.js
├── tailwind.config.js
├── index.html
├── package.json
└── src/
    ├── main.jsx              # React 진입점
    ├── App.jsx               # 라우팅 + 글로벌 네비게이션
    ├── index.css
    ├── api/
    │   └── recordApi.js      # Backend API 호출 모듈
    ├── components/
    │   └── RecordItem.jsx    # 추론 결과 목록 아이템
    ├── utils/
    │   └── defectColors.js   # 결함 유형별 색상 매핑
    └── pages/
        ├── Dashboard.jsx
        ├── UploadAndAnalyze.jsx
        ├── RecordList.jsx
        ├── RecordDetail.jsx
        ├── Analytics.jsx
        └── Monitoring.jsx
```

</details>

<br>



<details>
<summary><h3>4. 페이지별 구현 상세</h3></summary>
<br>

### Dashboard (`/`)

KPI 카드 + 최근 추론 목록을 제공하는 메인 화면이다.

- KPI 카드: 총 검사 수, 결함 감지 수, 결함률, 평균 신뢰도
- 최근 추론 목록: 결함 유형별 색상 배지 적용
- `/wafer/stats`, `/wafer/records` API 호출

**결함 유형 색상 배지**

운영자가 결과를 한눈에 구분할 수 있도록 `defectColors.js`에서 결함 유형별 고유 색상을 매핑한다. 반도체 도메인에서 결함 심각도보다 **결함 패턴의 종류**가 공정 원인 분석에 더 중요하므로, 심각도 기반 색상이 아닌 클래스별 고유 색상 방식을 채택했다.

```js
// src/utils/defectColors.js
export const DEFECT_COLORS = {
  'Center':    { bg: '#e8f0ff', color: '#0071e3' },
  'Donut':     { bg: '#fff0e8', color: '#ff6b00' },
  'Edge-Loc':  { bg: '#e8fff0', color: '#34c759' },
  'Edge-Ring': { bg: '#ffe8f0', color: '#ff2d55' },
  'Loc':       { bg: '#f0e8ff', color: '#af52de' },
  'Near-full': { bg: '#e8f8ff', color: '#5ac8fa' },
  'Random':    { bg: '#fff8e8', color: '#ff9f0a' },
  'Scratch':   { bg: '#ffe8e8', color: '#ff3b30' },
  'none':      { bg: '#e8f5e9', color: '#2e7d32' },
};
```

---

### UploadAndAnalyze (`/analyze`)

웨이퍼 이미지 업로드 및 AI 추론 결과를 실시간으로 확인하는 핵심 화면이다.

**구현 흐름**

```
드래그앤드롭 or 파일 선택
→ POST /ai/predict (multipart/form-data)
→ 결과 카드 표시 (prediction, confidence, id)
→ "상세보기" 버튼 → /records/:id
```

- 드래그앤드롭 + 파일 선택 두 가지 입력 방식 지원
- 추론 중 로딩 인디케이터 표시
- confidence 값을 퍼센트 바로 시각화

> **도메인 주의사항**: 이 모델은 WM-811K 데이터셋 기반 웨이퍼 맵 패턴 분류 모델이다. 실제 웨이퍼 사진이 아닌 26×26 웨이퍼 맵 이미지를 입력해야 의미 있는 추론 결과가 나온다.

---

### RecordList (`/records`)

전체 추론 결과 목록 조회, 필터링, CSV 내보내기 기능을 제공한다.

**필터 & 페이지네이션**

- 결함 유형 9개 + All 버튼 토글 방식
- 선택된 필터 상태에 따라 `fetchPagedRecords(search, page, 10)` 호출
- 백엔드 서버사이드 페이징 (`GET /wafer/records/pages?page=&size=10`)
- Previous / Next 버튼 + 현재 페이지 / 전체 페이지 표시

**CSV 내보내기 (3가지 옵션)**

| 옵션 | API 호출 | 파일명 |
|------|----------|--------|
| 전체 내보내기 | `exportRecords()` | `wafer_inspection_all_YYYY-MM-DD.csv` |
| 현재 필터 내보내기 | `exportRecords(prediction)` | `wafer_inspection_{type}_YYYY-MM-DD.csv` |
| 날짜 범위 내보내기 | `exportRecords(null, startDate, endDate)` | `wafer_inspection_{start}_{end}.csv` |

CSV 생성은 서버에서 받은 JSON을 프론트에서 Blob으로 변환하는 방식이다. 별도 라이브러리 없이 구현했다.

```js
const downloadCSV = (records, filename) => {
  const header = ['ID', 'Filename', 'Prediction', 'Confidence(%)', 'Date'];
  const rows = records.map(r => [
    r.id, r.filename, r.prediction,
    (r.confidence * 100).toFixed(1),
    r.createdAt?.slice(0, 16).replace('T', ' ')
  ]);
  const csv = [header, ...rows].map(r => r.join(',')).join('\n');
  const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url; a.download = filename; a.click();
  URL.revokeObjectURL(url);
};
```

드롭다운 메뉴는 외부 클릭 시 닫히도록 `useRef` + `mousedown` 이벤트 리스너로 처리했다.

---

### RecordDetail (`/records/:id`)

단건 추론 결과 상세 조회 화면이다.

- 파일명, 추론 결과 배지, confidence 진행 바
- MinIO에 저장된 이미지 경로(filepath) 표시
- `GET /wafer/records/{id}` 호출

---

### Analytics (`/analytics`)

시계열 및 분포 통계 시각화 화면이다.

- 일별 라인차트: `GET /wafer/stats/daily?days=7` → 총 검사 수 / 결함 수 추이
- 결함 분포 파이차트: `GET /wafer/stats/defect-distribution` → 결함 유형별 비율
- 분포 테이블: prediction, count, ratio 표시
- 파이차트 색상은 `CHART_COLORS` 배열로 결함 유형 순서에 맞게 매핑

---

### Monitoring (`/monitoring`)

Grafana 대시보드를 iframe으로 임베드하는 운영 모니터링 화면이다.

- 클러스터 리소스 대시보드 (kube-prometheus-stack 기본 제공)
- 앱 메트릭 대시보드 (Backend 요청 처리율 / 응답시간 / 에러율, AI 추론 처리율 / 응답시간)
- 로그 대시보드 (Loki 연동)

iframe 임베드가 가능하려면 Grafana에 두 가지 설정이 필요하다.

```yaml
# monitoring values.yaml
grafana.ini:
  auth.anonymous:
    enabled: true
    org_role: Viewer        # 인증 없이 Viewer 권한
  security:
    allow_embedding: true   # iframe 임베드 허용
```

> **보안 주의**: anonymous 접근과 allow_embedding은 프로덕션에서는 반드시 제거하고 SSO 또는 Grafana 계정 인증으로 전환해야 한다. 현재는 학습/데모 환경 기준 설정이다.

</details>

<br>



<details>
<summary><h3>5. 공통 구현</h3></summary>
<br>

### 네비게이션 (App.jsx)

고정 헤더 + 현재 경로 활성화 표시 방식이다. `useLocation()`으로 현재 경로를 확인해 active 상태를 인라인 스타일로 처리한다.

```
고정 헤더 (position: fixed, backdrop-filter: blur)
├── 로고: "Wafer AI"
└── 네비게이션 링크: Dashboard / Upload / Records / Analytics / Monitoring
    └── 현재 경로 일치 시: color #1d1d1f + border-bottom 2px solid
```

---

### 환경변수 주입

React는 빌드 타임에 환경변수가 번들에 포함된다. 런타임 주입이 불가능하므로 CI 파이프라인에서 빌드 시 `--build-arg`로 주입한다.

```bash
# .gitlab-ci.yml → kaniko 빌드 시
--build-arg VITE_API_URL=$VITE_API_URL

# Dockerfile 내에서
ARG VITE_API_URL
RUN echo "VITE_API_URL=$VITE_API_URL" > .env
RUN npm run build
```

`VITE_API_URL`은 GitLab CI/CD Variables에 등록되어 있으며, 빌드 이미지에 번들로 포함된다. 값은 `http://api.wafer.local:32088`이다.

---

### API 클라이언트 (recordApi.js)

모든 Backend API 호출은 `src/api/recordApi.js`에 모듈화되어 있다. axios baseURL은 `import.meta.env.VITE_API_URL`에서 읽는다.

</details>

<br>



<details>
<summary><h3>6. Dockerfile (멀티스테이지 빌드)</h3></summary>
<br>

```dockerfile
# ---------- build stage ----------
FROM node:20-alpine AS builder
WORKDIR /app

COPY package*.json ./
RUN npm install --ignore-scripts
RUN ./node_modules/.bin/esbuild --version || npm install esbuild

COPY . .
ARG VITE_API_URL
RUN echo "VITE_API_URL=$VITE_API_URL" > .env
RUN npm run build

# ---------- runtime stage ----------
FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

**esbuild 별도 설치 이유**

`node:20-alpine`에서 Vite가 사용하는 esbuild 바이너리가 alpine musl libc와 호환되지 않는 경우가 있다. `npm install --ignore-scripts`로 post-install 스크립트를 건너뛴 뒤 esbuild를 명시적으로 재설치해서 해결했다.

**이미지 크기 최적화**

builder 스테이지의 node_modules, 소스코드는 최종 이미지에 포함되지 않는다. runtime 이미지는 `nginx:alpine` + `dist` 정적 파일만 포함한다.

</details>

<br>



<details>
<summary><h3>7. Nginx SPA Fallback 설정</h3></summary>
<br>

React Router는 클라이언트 사이드 라우팅이므로, `/records/123` 같은 URL을 브라우저에서 직접 접근하거나 새로고침하면 Nginx가 해당 파일을 찾지 못해 404가 발생한다. 이를 방지하기 위해 모든 요청을 `index.html`로 fallback 처리한다.

**구현 방식**

Dockerfile에 nginx.conf를 포함하지 않고, Helm Chart의 ConfigMap으로 Nginx 설정을 주입한다. `nginxSpaFallback.enabled: true`일 때 ConfigMap이 생성되고 Deployment에 volumeMount로 마운트된다.

```nginx
# configmap-nginx.yaml 렌더링 결과
server {
  listen 80;
  server_name _;
  root /usr/share/nginx/html;
  index index.html;

  location / {
    try_files $uri $uri/ /index.html;  # SPA fallback 핵심
  }

  location /health {
    return 200 'ok';
    add_header Content-Type text/plain; # Probe용 경량 헬스체크
  }
}
```

**Probe 방식**

별도 헬스 엔드포인트 없이 TCP 포트 80 연결 확인 방식을 사용한다. Nginx가 기동되면 곧바로 트래픽 수신 가능하므로 복잡한 헬스체크가 불필요하다.

```yaml
livenessProbe:
  tcpSocket:
    port: 80
  initialDelaySeconds: 10
  periodSeconds: 10
readinessProbe:
  tcpSocket:
    port: 80
  initialDelaySeconds: 5
  periodSeconds: 10
```

</details>

<br>


<details>
<summary><h3>8. CI/CD 파이프라인</h3></summary>
<br>

### 브랜치 전략

| 브랜치 | 실행 단계 | 동작 |
|--------|-----------|------|
| develop | build | kaniko 이미지 빌드 + Registry push (배포 없음) |
| main | build + update-helm | 빌드 + values.yaml 태그 업데이트 → ArgoCD 자동 배포 |

---

### 빌드 파이프라인 흐름

```
git push → GitLab CI 트리거
└── build_and_push (kaniko, arm64 runner)
    ├── GitLab Registry 인증 설정
    ├── kaniko executor 실행
    │   ├── --build-arg VITE_API_URL=$VITE_API_URL  ← CI/CD Variables에서 주입
    │   ├── --destination gitlab.local:5050/root/kim-minji-frontend:$CI_COMMIT_SHORT_SHA
    │   ├── --destination gitlab.local:5050/root/kim-minji-frontend:latest
    │   ├── --insecure        ← HTTP Registry (자체 서명 인증서 미사용)
    │   └── --skip-tls-verify
    └── (main 브랜치만) update-helm
        └── update-helm.sh
            ├── kim-minji-helm 레포 clone
            ├── sed로 frontend/values.yaml tag 교체 ($CI_COMMIT_SHORT_SHA)
            └── git push → ArgoCD 3분 내 감지 → k3s 배포
```

---

### kaniko 선택 이유

GitLab Runner가 k3s Pod로 실행되는 환경에서 Docker-in-Docker(DinD)는 privileged 권한이 필요해 보안상 사용하지 않았다. kaniko는 unprivileged 컨테이너에서 이미지 빌드가 가능하며, ARM64 아키텍처(맥북 M5 기반 VM)도 지원한다.

</details>

<br>



<details>
<summary><h3>9. Helm Chart 구성</h3></summary>
<br>

```
kim-minji-helm/frontend/
├── Chart.yaml
├── values.yaml
└── templates/
    ├── deployment.yaml       # Pod 스펙, volumeMount 조건부 처리
    ├── configmap-nginx.yaml  # Nginx SPA fallback 설정
    ├── service.yaml          # ClusterIP:80
    ├── ingress.yaml          # disabled (별도 ingress chart로 관리)
    ├── hpa.yaml              # disabled
    └── _helpers.tpl
```

**핵심 values**

```yaml
image:
  repository: gitlab.local:5050/root/kim-minji-frontend
  tag: "e39a9c53"           # CI가 SHA로 자동 업데이트

replicaCount: 1             # HPA 미적용

resources:
  requests: { cpu: 100m, memory: 128Mi }
  limits:   { cpu: 300m, memory: 256Mi }

nginxSpaFallback:
  enabled: true             # ConfigMap + volumeMount 조건부 생성

ingress:
  enabled: false            # infra/ingress chart에서 cross-namespace 라우팅으로 처리
```

**Ingress를 별도 chart로 분리한 이유**

Ingress는 `infra` 네임스페이스에 있고, 각 서비스(frontend, backend, ai-serving)는 다른 네임스페이스에 있다. 서비스별 chart에 Ingress를 포함하면 네임스페이스 충돌이 발생하므로 `kim-minji-infra/ingress` chart에서 cross-namespace 라우팅을 일괄 관리한다.

</details>

<br>



<details>
<summary><h3>10. 배포 확인</h3></summary>
<br>

```bash
# ArgoCD 동기화 상태 확인 (k3s-cp1에서 실행)
kubectl get application frontend -n gitops

# Pod 상태
kubectl get pod -n application -l app.kubernetes.io/name=frontend

# 배포된 이미지 SHA 검증
kubectl get pod -n application -l app.kubernetes.io/name=frontend \
  -o jsonpath='{.items[0].spec.containers[0].image}'

# Nginx ConfigMap 확인
kubectl get configmap -n application | grep nginx
kubectl describe configmap frontend-frontend-nginx -n application

# SPA fallback 동작 확인 (새로고침 시 404 여부)
# 맥북에서 실행
curl -I http://app.wafer.local:32088/records/1
# → HTTP/1.1 200 OK 확인

# 로그 확인
kubectl logs -n application -l app.kubernetes.io/name=frontend --tail=50
```

</details>

<br>


<details>
<summary><h3>11. 한계 및 향후 개선</h3></summary>
<br>

| 항목 | 현재 상태 | 개선 방향 |
|------|-----------|-----------|
| 환경변수 런타임 주입 불가 | VITE_API_URL 변경 시 이미지 재빌드 필요 | nginx envsubst 또는 `window.__ENV__` 패턴으로 런타임 주입 전환 |
| 미사용 의존성 | jspdf, jspdf-autotable 미사용 | 의존성 제거로 빌드 크기 최적화 |
| 에러 처리 미흡 | console.error 수준 | 사용자 대상 에러 토스트 알림 구현 |
| 웨이퍼 맵 시각화 부재 | 추론 결과 텍스트 레이블만 표시 | 26×26 픽셀 맵을 Canvas로 렌더링해 결함 패턴 직관적 표시 |
| 비동기 추론 미지원 | 업로드~결과까지 동기 대기 | 비동기 처리 도입 시 폴링/웹소켓 연동 필요 |

> 웨이퍼 맵 시각화는 도메인 완성도 측면에서 가장 임팩트 있는 개선 항목이다. 현재는 "Edge-Ring" 같은 텍스트 레이블만 표시되지만, 실제 결함 패턴(링 모양, 중앙 집중 등)을 Canvas로 렌더링하면 운영자가 결과를 직관적으로 검증할 수 있다.

</details>


<br>

<br>

<br>

<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [Backend 구현](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Backend-API-Development) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [Monitoring 구축](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Observability:-Monitoring-System-Setup) |
