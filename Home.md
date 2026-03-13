
<br>

> 9-Class Wafer Defect AI Infrastructure Multi-Node k3s · GitOps · On-Prem

<br>

<p align="center">

<img src="https://img.shields.io/badge/SpringBoot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white"/>
<img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white"/>
<img src="https://img.shields.io/badge/k3s-FFC61C?style=for-the-badge&logo=kubernetes&logoColor=black"/>
<img src="https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white"/>
<br>
<img src="https://img.shields.io/badge/ArgoCD-FE5D26?style=for-the-badge&logo=argo&logoColor=white"/>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
<img src="https://img.shields.io/badge/MinIO-C72E49?style=for-the-badge&logo=minio&logoColor=white"/>
<img src="https://img.shields.io/badge/GitLabCI-FCA121?style=for-the-badge&logo=gitlab&logoColor=white"/>
<img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white"/>
<img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white"/>

</p>

<br>

### 🤖 딥러닝 모델 기반 웨이퍼 결함 자동 분류
WM-811K 데이터셋 기반으로 **9종 웨이퍼 패턴 결함 분류**를 수행합니다.

| none | scratch | random |
|------|---------|--------|
| <img src="https://github.com/user-attachments/assets/c031f298-ae7f-4d50-9ed4-65650c780f91" width="250"/> | <img src="https://github.com/user-attachments/assets/acacd5a2-510b-4341-a6ff-5562c0f581e6" width="250"/> | <img src="https://github.com/user-attachments/assets/be2e48a0-634f-4f22-ab43-d936e4950c7e" width="250"/> |

| loc | donut | near-full |
|-----|-------|-----------|
| <img src="https://github.com/user-attachments/assets/51864da6-016b-4b4d-8809-b110a397dd8b" width="250"/> | <img src="https://github.com/user-attachments/assets/ab4940bb-7843-42af-832d-856b4e518898" width="250"/> | <img src="https://github.com/user-attachments/assets/7a04f608-c9c7-4881-90e6-b4732247d4e5" width="250"/> |

| center | edge-loc | edge-ring |
|--------|----------|-----------|
| <img src="https://github.com/user-attachments/assets/1b73faca-8462-4dcb-a312-44ef1c2af535" width="250"/> | <img src="https://github.com/user-attachments/assets/e6b8d7f2-a9e3-4110-ab03-3c56e304ac5f" width="250"/> | <img src="https://github.com/user-attachments/assets/d1a2fe6c-3042-494b-9fba-d28902837c8d" width="250"/> |

<br>

### 🖥 통합 운영 대시보드

시스템 전체 분석 현황을 한눈에 확인할 수 있는 **통합 관제 화면**을 제공합니다.  
총 검사 수, 결함 수, 정상 수, 평균 신뢰도 등 핵심 KPI를 실시간으로 확인할 수 있습니다.

<p align="center">
  <img src="https://github.com/user-attachments/assets/528a50c3-a73c-42ac-980a-80a9237098c5" width="620"/>
</p>

### 📊 실시간 분석 대시보드
KPI 카드, 결함 분포, 일별 추이 차트를 통해 분석 현황을 실시간으로 확인할 수 있습니다.

<p align="center">
  <img src="https://github.com/user-attachments/assets/70e48e28-f20f-4eac-9b41-fd6dc42535db" width="620"/>
</p>

### 📦 이력 관리 및 CSV 내보내기
검색, 페이징, 날짜·결함 유형 필터를 지원하며 분석 이력을 날짜별로 CSV로 내보낼 수 있습니다. <br>
각 항목 클릭 시 파일명, 예측 클래스, 신뢰도, 생성 시각을 상세 확인할 수 있습니다.

<p align="center">
  <img src="https://github.com/user-attachments/assets/e2cd6dae-b5f5-4023-a170-146092f67a2c" width="620"/>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/33e47aaa-930d-40d8-bb01-beab847588f8" width="620"/>
</p>





### 🔍 통합 모니터링
Prometheus + Grafana 기반으로 **클러스터 상태, 애플리케이션 메트릭, 운영 로그**를 통합적으로 모니터링합니다.

| 구분 | 화면 |
|------|------|
| **클러스터 모니터링** | <img src="https://github.com/user-attachments/assets/43bc87e9-7dd0-4e7c-bb94-7313614ac96e" width="520"/> |
| **애플리케이션 메트릭** | <img src="https://github.com/user-attachments/assets/b75f66ed-9697-4a8e-b895-7796306a32a1" width="400"/> |
| **로그 모니터링** | <img src="https://github.com/user-attachments/assets/0bd09915-aea4-4b8e-8d68-d66227ddab53" width="520"/> |




## ▍문서 안내



| 문서 | 바로가기 |
|------|----------|
| 📖 Wiki 전체 문서 | [Wiki 이동](https://github.com/msp-architect-2026/kim-minji/wiki) |
| 📋 칸반보드 | [칸반보드 이동](https://github.com/orgs/msp-architect-2026/projects/41) |
| 🖥️ 개발 환경 | [개발 환경 보기](https://github.com/msp-architect-2026/kim-minji/wiki/Development-Environment) |
| 🔗 API 명세 | [API 명세 보기](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/API-Specification-%E2%80%90-final) |
| 🗂 데이터 모델 및 ERD | [데이터 모델 보기](https://github.com/msp-architect-2026/kim-minji-wiki/wiki/Data-Model-and-ERD-%E2%80%90-after) |
| 🛠 트러블슈팅 | [트러블슈팅 보기](https://github.com/msp-architect-2026/kim-minji/wiki/Troubleshooting) |



<br>



## ▍Repository Structure


| Repository | 설명 |
|------------|------|
| 🧱 [kim-minji-infra](https://github.com/msp-architect-2026/kim-minji-infra) | k3s 클러스터 및 GitOps 인프라 구성 |
| 🖥 [kim-minji-frontend](https://github.com/msp-architect-2026/kim-minji-frontend) | React 기반 웹 대시보드 |
| ⚙️ [kim-minji-backend](https://github.com/msp-architect-2026/kim-minji-backend) | Spring Boot API 서버 |
| 🧠 [kim-minji-ai](https://github.com/msp-architect-2026/kim-minji-ai) | FastAPI 기반 AI 추론 서비스 |
| ⛵ [kim-minji-helm](https://github.com/msp-architect-2026/kim-minji-helm) | Kubernetes Helm Chart |



<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| - | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [프로젝트 소개](https://github.com/msp-architect-2026/kim-minji/wiki/project-introduction) |
