
> 웨이퍼 결함 탐지 시스템의 프론트엔드는 React(Vite) 기반 SPA로 구현했다.  
> 웨이퍼 이미지 업로드, AI 추론 결과 확인, 통계 시각화를 제공하는 운영자용 대시보드다.
> 정적 파일은 **Nginx**로 서빙되며 Helm Chart + ArgoCD GitOps 파이프라인으로 배포된다.

<br>

<details>
<summary><h3>1. 기술 스택</h3></summary>

| 항목 | 기술 | 버전 |
|------|------|------|
| UI Framework | React | 19 |
| Build Tool | Vite | 6 |
| Routing | react-router-dom | 7 |
| HTTP Client | axios | 1 |
| Chart | recharts | 3 |
| Styling | TailwindCSS | 3 |
| Static Server | Nginx Alpine | latest |

### 선택 이유

React

```
컴포넌트 기반 UI
```

Vite

```
빠른 빌드
빠른 HMR
```

Recharts

```
React 친화적인 차트 라이브러리
```

</details>

<br>

<details>
<summary><h3>2. 프로젝트 구조</h3></summary>

```
kim-minji-frontend
├ Dockerfile
├ .gitlab-ci.yml
├ update-helm.sh
├ vite.config.js
├ tailwind.config.js
├ index.html
└ src
   ├ main.jsx
   ├ App.jsx
   ├ api
   ├ components
   ├ utils
   └ pages
```

### 주요 페이지

```
Dashboard
UploadAndAnalyze
RecordList
RecordDetail
Analytics
Monitoring
```

</details>

<br>

<details>
<summary><h3>3. Dashboard</h3></summary>

경로

```
/
```

구성

```
KPI 카드
최근 추론 목록
```

사용 API

```
/wafer/stats
/wafer/records
```

### 결함 색상 매핑

운영자가 결함 유형을 빠르게 구분하도록  
각 결함 패턴에 고유 색상을 부여했다.

```js
export const DEFECT_COLORS = {
  'Center': { bg:'#e8f0ff', color:'#0071e3' },
  'Donut': { bg:'#fff0e8', color:'#ff6b00' },
  'Edge-Loc': { bg:'#e8fff0', color:'#34c759' },
  'Edge-Ring': { bg:'#ffe8f0', color:'#ff2d55' },
}
```

</details>

<br>

<details>
<summary><h3>4. UploadAndAnalyze</h3></summary>

경로

```
/analyze
```

주요 기능

```
웨이퍼 이미지 업로드
AI 추론 요청
결과 표시
```

### 동작 흐름

```
파일 선택
→ POST /ai/predict
→ 결과 카드 표시
→ 상세 페이지 이동
```

### UX 요소

```
드래그앤드롭 지원
로딩 인디케이터
confidence 시각화
```

주의

```
26×26 웨이퍼 맵 이미지 입력 필요
```

</details>

<br>

<details>
<summary><h3>5. RecordList</h3></summary>

경로

```
/records
```

기능

```
전체 추론 결과 조회
결함 유형 필터
페이지네이션
CSV 내보내기
```

### 필터 방식

```
All
Center
Donut
Edge-Ring
...
```

### CSV 다운로드

프론트에서 직접 생성한다.

```js
const blob = new Blob([csv], {type:'text/csv'});
```

옵션

| 옵션 | 설명 |
|---|---|
| 전체 | 모든 데이터 |
| 유형 | 특정 결함 |
| 기간 | 날짜 범위 |

</details>

<br>

<details>
<summary><h3>6. RecordDetail</h3></summary>

경로

```
/records/:id
```

표시 정보

```
파일명
prediction
confidence
이미지 경로
```

API

```
GET /wafer/records/{id}
```

</details>

<br>

<details>
<summary><h3>7. Analytics</h3></summary>

경로

```
/analytics
```

차트

```
라인 차트
파이 차트
분포 테이블
```

사용 API

```
/wafer/stats/daily
/wafer/stats/defect-distribution
```

</details>

<br>

<details>
<summary><h3>8. Monitoring</h3></summary>

경로

```
/monitoring
```

Grafana Dashboard를 iframe으로 임베드한다.

### 포함 대시보드

```
Cluster Metrics
Backend Metrics
AI Metrics
Logs
```

### Grafana 설정

```yaml
auth.anonymous:
 enabled: true
 security:
 allow_embedding: true
```

주의

```
프로덕션에서는 anonymous 비활성화 필요
```

</details>

<br>

<details>
<summary><h3>9. 공통 UI</h3></summary>

### 네비게이션

고정 헤더 구조

```
Logo
Dashboard
Upload
Records
Analytics
Monitoring
```

현재 경로는 active 스타일로 표시한다.

### API 모듈

모든 API 호출은

```
src/api/recordApi.js
```

에 모듈화되어 있다.

</details>

<br>

<details>
<summary><h3>10. 환경변수 주입</h3></summary>

React는

```
빌드 타임 환경변수
```

만 지원한다.

따라서 CI에서 build arg로 주입한다.

```bash
--build-arg VITE_API_URL
```

Dockerfile

```dockerfile
ARG VITE_API_URL
RUN echo "VITE_API_URL=$VITE_API_URL" > .env
```

</details>

<br>

<details>
<summary><h3>11. Dockerfile</h3></summary>

멀티 스테이지 빌드

```dockerfile
FROM node:20-alpine
RUN npm install
RUN npm run build
```

runtime

```
nginx:alpine
```

정적 파일

```
/usr/share/nginx/html
```

</details>

<br>

<details>
<summary><h3>12. SPA Fallback</h3></summary>

React Router는

```
client side routing
```

이므로 새로고침 시 404가 발생할 수 있다.

이를 방지하기 위해

```
try_files $uri /index.html
```

fallback을 적용했다.

</details>

<br>

<details>
<summary><h3>13. CI/CD 파이프라인</h3></summary>

파이프라인 구조

```
build
update-helm
```

이미지 빌드

```
kaniko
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
<summary><h3>14. Helm Chart</h3></summary>

구조

```
kim-minji-helm/frontend
```

핵심 설정

```
replicaCount 1
CPU 100m
Memory 128Mi
```

Ingress

```
infra chart에서 관리
```

</details>

<br>

<details>
<summary><h3>15. 배포 확인</h3></summary>

Pod 확인

```bash
kubectl get pod -n application
```

이미지 태그 확인

```bash
kubectl get pod -o jsonpath
```

SPA fallback 테스트

```bash
curl /records/1
```

</details>

<br>

<details>
<summary><h3>16. 한계 및 개선</h3></summary>

| 문제 | 개선 |
|---|---|
| 런타임 환경변수 없음 | envsubst |
| 미사용 의존성 | 제거 |
| 에러 처리 부족 | 토스트 알림 |
| 웨이퍼 시각화 없음 | Canvas 렌더링 |
| 비동기 추론 미지원 | WebSocket |

</details>