

<details>
<summary><h3>1. 인프라 스택 (Infrastructure Stack)</h3></summary>

<br>

### ▍최종 선택 스택 요약

구분 | 기술 | 선정 근거
-- | -- | --
Image Build | <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/> | 개발 환경에서 컨테이너 이미지 빌드 및 디버깅 생산성이 높음
Container Runtime | <img src="https://img.shields.io/badge/containerd-575757?style=flat-square&logo=containerd&logoColor=white"/> | Kubernetes 네이티브 런타임, CRI 표준 지원
K8s Distribution | <img src="https://img.shields.io/badge/k3s-FFC61C?style=flat-square&logo=kubernetes&logoColor=black"/> | 경량 Kubernetes (<512MB), 단일 바이너리 설치, 멀티노드 실습 환경 적합
CNI | <img src="https://img.shields.io/badge/Calico-326CE5?style=flat-square&logo=calico&logoColor=white"/> | NetworkPolicy 네이티브 지원, 멀티노드 네트워크 정책 관리 가능
Package Manager | <img src="https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white"/> | 템플릿 기반 배포 정의, GitOps 환경과 높은 호환성
Storage | <img src="https://img.shields.io/badge/local--path--provisioner-lightgrey?style=flat-square"/> | k3s 기본 제공 경량 스토리지, 테스트 환경에 적합한 node-local storage
Ingress | <img src="https://img.shields.io/badge/Nginx%20Ingress-009639?style=flat-square&logo=nginx&logoColor=white"/> | Kubernetes 환경에서 사실상 표준, 도메인 기반 라우팅 지원
Autoscaling | <img src="https://img.shields.io/badge/HPA-326CE5?style=flat-square&logo=kubernetes&logoColor=white"/> | CPU/Memory 기반 Pod 자동 확장, Metrics Server 기반 메트릭 사용  


<br>


#### ▍Container Runtime 비교

비교 항목 | containerd | CRI-O | Docker
-- | -- | -- | --
Kubernetes 통합 | 네이티브 | 네이티브 | deprecated (dockershim 제거)
구조 | 경량 런타임 | Kubernetes 전용 | 풀 컨테이너 플랫폼
이미지 빌드 | 불가 | 불가 | 가능
운영 안정성 | 매우 높음 | 높음 | 중간
개발 생산성 | 낮음 | 낮음 | 매우 높음

**선정 결론: containerd**
Kubernetes 클러스터 내부 런타임은 containerd를 사용하며,
개발 환경에서는 Docker를 사용하여 컨테이너 이미지를 빌드한다.
이 구조는 현재 Kubernetes 생태계에서 일반적으로 사용되는 방식이다.

<br>




<br>


#### ▍K8s Distribution 비교


비교 항목 | k3s | kubeadm | MicroK8s
-- | -- | -- | --
설치 난이도 | 매우 쉬움 | 복잡 | 쉬움
리소스 사용량 | 매우 낮음 | 높음 | 중간
멀티노드 확장 | 지원 | 지원 | 지원
HA 구성 | 제한적 | 가능 | 가능
학습용 적합성 | 매우 적합 | 중급 이상 | 적합


**선정 결론: k3s** 

경량 구조(메모리 약 512MB)와 단일 바이너리 설치 방식으로 멀티노드 환경을 빠르게 구성할 수 있다.<br>
실습 및 소형 클러스터에 최적화되어 있다.
<br>
Apple Silicon 기반 온프레미스 환경에서 리소스 제약을 고려해야 하는 본 프로젝트 특성상,
<br>
kubeadm 대비 설치·운영 복잡도가 낮고 경량화된 k3s가 적합하다.

<br>

#### ▍CNI 비교


비교 항목 | Calico | Flannel | Cilium
-- | -- | -- | --
NetworkPolicy | 지원 | 미지원 | 지원
BGP 지원 | 지원 | 미지원 | 미지원
eBPF 기반 | 부분 | 없음 | 완전 지원
성능 | 우수 | 보통 | 매우 우수
운영 복잡도 | 중간 | 낮음 | 높음

**선정 결론: Calico**

멀티노드 환경에서 NetworkPolicy를 네이티브로 지원하며, BGP 기반 네트워크 정책 구성이 가능하다. 
<br>
보안 통제 및 확장성을 고려해 선택하였다.


<br>


#### ▍Package Manager 비교

비교 항목 | Helm | Kustomize | Raw YAML
-- | -- | -- | --
템플릿화 | 지원 | 제한적 | 없음
버전 관리 | 용이 | 가능 | 수동 관리
GitOps 통합 | 매우 적합 | 적합 | 제한적
재사용성 | 매우 높음 | 중간 | 낮음
복잡도 | 중간 | 낮음 | 낮음

**선정 결론: Helm**

Chart 기반 템플릿화와 버전 관리가 가능하며, ArgoCD와의 GitOps 통합에 적합하다. 
<br>
재사용성과 유지보수 측면에서 효율적이다.



<br>


#### ▍Storage 비교



비교 항목 | local-path | NFS | Longhorn
-- | -- | -- | --
설치 난이도 | 매우 쉬움 | 중간 | 높음
HA 지원 | 미지원 | 부분 | 지원
멀티노드 공유 | 불가 (node-local) | 가능 | 가능
리소스 사용량 | 매우 낮음 | 낮음 | 높음
테스트 환경 적합성 | 매우 적합 | 적합 | 과함

**선정 결론: local-path-provisioner**

local-path-provisioner는 node-local 기반 스토리지로
Pod 이동 시 데이터 공유가 불가능하지만,
<br>
테스트 및 실습 환경에서는 빠른 구축과 낮은 리소스 사용량 측면에서 적합하다.



<br>


#### ▍Ingress 비교


비교 항목 | Nginx | Traefik | HAProxy
-- | -- | -- | --
Kubernetes 통합 | 사실상 표준 | 기본 포함(k3s) | 제한적
리버스 프록시 성능 | 우수 | 우수 | 매우 우수
설정 난이도 | 중간 | 낮음 | 높음
커뮤니티 지원 | 매우 활발 | 활발 | 중간
실무 사용 빈도 | 매우 높음 | 중간 | 중간

**선정 결론: Nginx Ingress Controller**

도메인 기반 라우팅과 리버스 프록시 성능이 우수하며, Kubernetes 환경에서 사실상 표준으로 사용된다.


<br>



#### ▍Autoscaling 비교

비교 항목 | HPA | VPA | KEDA
-- | -- | -- | --
스케일 기준 | CPU/Memory | Resource 조정 | 이벤트 기반
설정 난이도 | 낮음 | 중간 | 높음
실습 환경 적합성 | 매우 적합 | 중간 | 복잡
AI 워크로드 적용 | 가능 | 제한적 | 가능

**선정 결론: HPA**

HPA는 Metrics Server 기반 CPU/Memory 메트릭을 사용하여
Pod 수를 자동으로 조정한다.
<br>
설정이 간단하고 Kubernetes 기본 기능으로 제공되기 때문에
멀티노드 테스트 환경에서 효율적인 자동 확장을 구현할 수 있다.



<br>



</details>

<br>


<details>
<summary><h3>2. AI / ML 스택 (AI/ML Stack)</h3></summary>

<br>

<!-- 여기에 AI/ML 스택 선정 근거 내용 작성 -->

### ▍최종 선택 스택 요약
구분 | 기술 | 선정 근거
---|---|---
ML Framework | <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white"/> / <img src="https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white"/> | 성숙한 생태계, ARM64 네이티브 지원, 풍부한 레퍼런스
추론 서버 | <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/> | 경량 (메모리 < 200MB), 비동기 처리, Pydantic 자동 검증, Swagger UI 내장
모델 포맷 | <img src="https://img.shields.io/badge/H5-File%20Format-lightgrey?style=flat-square"/> | 컨테이너 내장 배포, 외부 API 호출 없음 → 데이터 보안
모델 아키텍처 | <img src="https://img.shields.io/badge/CNN-Convolutional%20Neural%20Network-blue?style=flat-square"/> | 소형 이미지에 적합한 합성곱 기반 구조, 연산량 낮음
서빙 방식 | <img src="https://img.shields.io/badge/REST-API-green?style=flat-square"/> | React 연동 용이, Swagger 테스트 지원
입력 데이터 | <img src="https://img.shields.io/badge/Input-26x26x3%20RGB-lightgrey?style=flat-square"/> | 데이터셋 원형 유지, 실시간 추론 적합
출력 클래스 | <img src="https://img.shields.io/badge/Output-9%20Classes-success?style=flat-square"/> | 산업 결함 유형 세부 분류 가능 (Center, Donut, Edge-Loc, Edge-Ring, Loc, Near-full, Random, Scratch, None)

<br>


#### ▍ML Framework 비교


비교 항목 | TensorFlow / Keras | PyTorch | ONNX Runtime
-- | -- | -- | --
생태계 성숙도 | 매우 성숙 | 매우 성숙 | 중간
ARM64 지원 | 네이티브 지원 | 제한적 | 지원
모델 배포 안정성 | 높음 | 중간 | 높음
학습 난이도 | 비교적 쉬움 | 유연하나 학습곡선 존재 | 낮음
프로덕션 적용성 | 매우 높음 | 높음 | 추론 특화
모바일/경량 환경 | TFLite 지원 | TorchScript 필요 | 추론 전용

<br>

**선정 결론: TensorFlow / Keras**

성숙한 생태계와 ARM64 네이티브 지원을 기반으로 Mac M2 환경에 적합하다. 
<br>
Keras의 단순한 API 구조는 빠른 모델 개발과 배포에 유리하며, H5 포맷 기반 컨테이너 내 배포가 용이하다.

<br>

#### ▍추론 서버 비교

비교 항목 | FastAPI | Flask | Spring Boot
-- | -- | -- | --
비동기 처리 | 지원 (ASGI) | 제한적 | 지원
성능 | 매우 우수 | 보통 | 우수
메모리 사용량 | 낮음 (<200MB) | 낮음 | 높음
자동 문서화 | Swagger 자동 생성 | 별도 구성 필요 | 별도 설정
타입 검증 | Pydantic 자동 검증 | 없음 | Bean Validation
AI 서빙 적합성 | 매우 적합 | 적합 | 과함

**선정 결론: FastAPI**

비동기 처리 기반으로 고성능 AI 추론 API 구축이 가능하며, Pydantic 자동 검증과 Swagger UI 내장으로 개발 생산성이 높다. 
<br>
경량 구조로 멀티노드 환경에 적합하다.


<br>

#### ▍모델 포맷 비교

비교 항목 | H5 | SavedModel | ONNX
-- | -- | -- | --
파일 구조 | 단일 파일 | 디렉토리 구조 | 단일 파일
배포 편의성 | 매우 높음 | 중간 | 높음
TensorFlow 최적화 | 네이티브 | 네이티브 | 변환 필요
프레임워크 종속성 | TF 종속 | TF 종속 | 독립적
컨테이너 배포 | 매우 적합 | 적합 | 적합
모델 보안 | 내부 포함 | 내부 포함 | 변환 필요

**선정 결론: H5**

단일 파일 구조로 컨테이너 내 내장 배포가 용이하다. 
<br>
외부 API 호출 없이 모델을 직접 로드하므로 데이터 보안 측면에서 유리하다. 경량 프로젝트 환경에 적합하다.

<br>

#### ▍모델 아키텍처 비교

비교 항목 | CNN | ResNet | Vision Transformer
-- | -- | -- | --
구조 복잡도 | 낮음 | 중간 | 높음
연산량 | 낮음 | 중간 | 높음
소형 이미지 적합성 | 매우 적합 | 적합 | 비효율적
학습 난이도 | 낮음 | 중간 | 높음
26x26 이미지 적합성 | 매우 적합 | 과함 | 부적합
실습/경량 환경 | 적합 | 중간 | 부적합

**선정 결론: CNN**

입력 이미지 크기(26x26)가 작고, 결함 패턴이 국소적 특징을 가지므로 합성곱 기반 지역 특징 추출에 적합하다. 
<br>
연산량이 낮아 Mac M2 환경에서도 효율적이다.

<br>

#### ▍서빙 방식 비교

비교 항목 | REST API | gRPC | Batch
-- | -- | -- | --
구현 난이도 | 낮음 | 중간 | 낮음
실시간 추론 | 지원 | 지원 | 부적합
브라우저 연동 | 매우 쉬움 | 어려움 | 불가
Swagger 지원 | 지원 | 미지원 | 미지원
React 연동 | 매우 쉬움 | 복잡 | 불가
네트워크 효율 | 보통 | 매우 우수 | 낮음


**선정 결론: REST API**

React 프론트엔드와의 연동이 용이하며, Swagger UI를 통한 테스트가 가능하다. 
<br>
실시간 AI 추론 서비스에 적합하다.

<br>

#### ▍입력 데이터 비교

비교 항목 | 26x26 RGB | 224x224 RGB | Grayscale
-- | -- | -- | --
연산량 | 매우 낮음 | 매우 높음 | 낮음
데이터셋 원형 유지 | 유지 | 왜곡 가능 | 정보 손실 가능
모델 복잡도 | 낮음 | 높음 | 낮음
실시간 추론 | 매우 적합 | 부적합 | 적합
Edge 환경 적합성 | 매우 적합 | 부적합 | 적합

**선정 결론: 26x26x3 RGB 이미지**

LSWMD 데이터셋 특성상 26x26 크기의 웨이퍼 맵 이미지가 제공되므로 원형을 유지하였다. 
<br>
연산량이 낮아 실시간 추론 및 멀티노드 환경에 적합하다.

<br>

#### ▍출력 클래스 비교


비교 항목 | 9-Class 분류 | Binary | Multi-label
-- | -- | -- | --
결함 유형 구분 | 상세 구분 가능 | 불가 | 가능
산업 활용성 | 매우 높음 | 낮음 | 중간
모델 복잡도 | 중간 | 낮음 | 높음
해석 가능성 | 높음 | 낮음 | 중간
실제 데이터셋 일치 | 일치 | 불일치 | 불일치

**선정 결론: 9-Class**

LSWMD 데이터셋이 9가지 결함 유형을 정의하고 있으므로 동일한 클래스 구조를 유지하였다. 
<br>
세부 결함 패턴 분석 및 산업 적용 가능성을 고려하여 다중 클래스 분류 구조를 채택하였다.

<br>






</details>

<br>


<details>
<summary><h3>3. 백엔드 스택 (Backend Stack)</h3></summary>

<br>

<!-- 여기에 백엔드 스택 선정 근거 내용 작성 -->

### ▍최종 선택 스택 요약

구분 | 기술 | 선정 근거
---|---|---
Backend | <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white"/> | 엔터프라이즈 표준, Resilience4j 장애 내성, WebSocket 안정성
장애 내성 | <img src="https://img.shields.io/badge/Resilience4j-Circuit%20Breaker-yellow?style=flat-square"/> | Circuit Breaker, Retry, Timeout, Bulkhead 통합 제공
Web Server | <img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white"/> | 정적 파일 서빙 최적화, 리버스 프록시 캐싱


<br>


#### ▍Backend 비교



비교 항목 | Spring Boot | Node.js (Express/Nest) | Django
-- | -- | -- | --
아키텍처/생태계 | 엔터프라이즈 표준, 방대한 생태계 | 경량, 빠른 개발 | 풀스택 프레임워크 중심
안정성/운영성 | 매우 높음(표준화/운영 사례 풍부) | 중간(구성/품질 편차) | 높음(모노리스 성향)
동시성/성능 | 우수(스레드/리액티브 선택 가능) | 우수(이벤트 루프) | 보통(동기 기반이 기본)
타입/계약 안정성 | 강함(Java/Kotlin, 검증/계약 체계) | TS 사용 시 강화 | 파이썬 특성상 런타임 의존
장애내성 통합 | Resilience4j 등과 결합 쉬움 | 라이브러리 조합 필요 | 라이브러리 조합 필요
대규모 확장 | 검증됨 | 검증됨 | 중간

**선정 결론: Spring Boot**

엔터프라이즈 표준 기반으로 안정성과 운영성이 높고, 장애내성(Resilience4j)과 결합해서 <br> 마이크로서비스 환경에서 신뢰성 있는 API 계층을 구성하기에 적합하다.


<br>

#### ▍장애 내성 비교


비교 항목 | Resilience4j | Spring Retry | Istio(서비스 메시)
-- | -- | -- | --
제공 기능 범위 | Circuit Breaker/Retry/Timeout/Bulkhead/RateLimiter | Retry 중심 | L7 트래픽 제어/리트라이/타임아웃/서킷브레이커(정책 기반)
적용 범위 | 애플리케이션(코드 레벨) | 애플리케이션(코드 레벨) | 인프라(사이드카/정책 레벨)
도입 난이도 | 낮음~중간 | 낮음 | 높음
관찰/지표 연동 | Micrometer/Prometheus 연동 용이 | 제한적 | 텔레메트리 강함
프로젝트 규모 적합성 | 소~중 규모에 매우 적합 | 단순 요구에 적합 | 중~대규모에 적합
장애 격리/제어 | 매우 좋음 | 제한적 | 매우 좋음

**선정 결론: Resilience4j**

코드 레벨에서 Circuit Breaker, Retry, Timeout, Bulkhead를 통합 제공하여 장애 전파를 최소화하고, 
<br>
Prometheus 지표 연동이 쉬워 소~중 규모 멀티노드 환경에 적합하다. 
<br>
Istio는 강력하지만 도입/운영 복잡도가 높아 본 프로젝트 규모에서는 과하다.








</details>

<br>


<details>
<summary><h3>4. 프론트엔드 스택 (Frontend Stack)</h3></summary>

<br>

<!-- 여기에 프론트엔드 스택 선정 근거 내용 작성 -->



### ▍최종 선택 스택 요약

구분 | 기술 | 선정 근거
-- | -- | --
Frontend | <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/> | SPA, 컴포넌트 재사용, WebSocket 실시간 업데이트



<br>


#### ▍Frontend 비교

비교 항목 | React | Vue | Angular
-- | -- | -- | --
개발 방식 | 컴포넌트 중심, 생태계 방대 | 진입장벽 낮음, 템플릿 친화 | 프레임워크 일체형, 규칙 강함
재사용성/확장성 | 매우 높음 | 높음 | 매우 높음
실시간 UI/WebSocket | 구현 용이 | 구현 용이 | 구현 용이
커뮤니티/레퍼런스 | 매우 풍부 | 풍부 | 풍부
러닝커브 | 중간 | 낮음 | 높음
SPA 적합성 | 매우 적합 | 매우 적합 | 적합(무거울 수 있음)

**선정 결론: React**

SPA 기반에서 컴포넌트 재사용성이 뛰어나고, 실시간 업데이트(WebSocket) UI 구현에 적합하다. 
<br>
생태계와 레퍼런스가 풍부해 빠른 개발 및 유지보수에 유리하다.

<br>











</details>

<br>


<details>
<summary><h3>5. 데이터 스택 (Data Stack)</h3></summary>

<br>

<!-- 여기에 데이터 스택 선정 근거 내용 작성 -->


### ▍최종 선택 스택 요약

구분 | 기술 | 선정 근거
-- | -- | --
객체 스토리지 | <img src="https://img.shields.io/badge/MinIO-C72E49?style=flat-square&logo=minio&logoColor=white"/> | S3 호환 API, 온프레미스 최적, 경량 (~256MB)
DB | <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/> | 트랜잭션 안정성, Spring Boot JPA 완벽 통합
데이터셋 | WM-811K | 811K 웨이퍼 맵, 9-class 라벨, 공개 데이터셋
<br>


#### ▍객체 스토리지 비교


비교 항목 | MinIO | AWS S3 | Ceph
-- | -- | -- | --
S3 API 호환 | 완전 호환 | 네이티브 | 부분
온프레미스 적합성 | 매우 적합 | 부적합 | 적합
설치/운영 난이도 | 낮음 | 관리 불필요(클라우드) | 높음
리소스 사용량 | 낮음 (~256MB) | 외부 서비스 | 높음
멀티노드 확장 | 지원 | 지원 | 지원
비용 | 무료 | 사용량 기반 과금 | 무료

**선정 결론: MinIO**

S3 API와 완전 호환되며 온프레미스 환경에 적합하다. 
<br>
경량 구조로 멀티노드 실습 환경에서도 빠르게 구축 가능하며, 클라우드 의존성을 제거할 수 있다.

<br>

#### ▍DB 비교


비교 항목 | MySQL | PostgreSQL | MariaDB
-- | -- | -- | --
트랜잭션 안정성 | 높음 | 매우 높음 | 높음
Spring JPA 통합 | 매우 안정적 | 매우 안정적 | 안정적
운영 난이도 | 낮음 | 중간 | 낮음
확장성 | 보통 | 우수 | 보통
산업 사용 사례 | 매우 많음 | 매우 많음 | 많음
학습 난이도 | 낮음 | 중간 | 낮음

**선정 결론: MySQL**

Spring Boot JPA와의 통합이 안정적이며, 트랜잭션 기반 CRUD 처리에 적합하다. 
<br>
운영 난이도가 낮고 레퍼런스가 풍부하다.

<br>

#### ▍데이터셋 비교

비교 항목 | WM-811K | CIFAR-10 | Custom Dataset
-- | -- | -- | --
산업 적용성 | 매우 높음 (웨이퍼 결함) | 낮음 | 매우 높음
클래스 수 | 9 class | 10 class | 자유 설정
데이터 크기 | 811K 웨이퍼 맵 | 60K 이미지 | 데이터 구축 필요
공개 여부 | 공개 | 공개 | 자체 구축
프로젝트 적합성 | 매우 적합 | 부적합 | 시간 소요 큼

**선정 결론: WM-811K**

811K 웨이퍼 맵 기반 공개 데이터셋으로 9개 결함 유형을 제공한다. 
<br>
산업 적용성과 AI 분류 실험에 적합하다.

<br>



</details>

<br>


<details>
<summary><h3>6. 보안 스택 (Security Stack)</h3></summary>

<br>

<!-- 여기에 보안 스택 선정 근거 내용 작성 -->



### ▍최종 선택 스택 요약
| 구분 | 기술 | 선정 근거 |
| --- | --- | --- |
| 민감정보 | <img src="https://img.shields.io/badge/Kubernetes-Secret-326CE5?style=flat-square&logo=kubernetes&logoColor=white"/> + <img src="https://img.shields.io/badge/Sealed%20Secrets-Bitnami-7C3AED?style=flat-square"/> | GitOps 환경에서 암호화된 상태로 Git 커밋 가능 |
| 네트워크 정책 | <img src="https://img.shields.io/badge/Kubernetes-NetworkPolicy-326CE5?style=flat-square&logo=kubernetes&logoColor=white"/> (<img src="https://img.shields.io/badge/Calico-CNI-F16022?style=flat-square"/> ) | Pod 간 최소 권한 통신, 명시적 허용 규칙 |
| TLS | <img src="https://img.shields.io/badge/Ingress-TLS%20Termination-009639?style=flat-square"/> | Self-signed 인증서 (향후 Let's Encrypt 확장) |
| 접근 제어 | <img src="https://img.shields.io/badge/Kubernetes-RBAC-326CE5?style=flat-square&logo=kubernetes&logoColor=white"/> | ServiceAccount 기반 최소 권한 원칙 |

<br>


#### ▍민감정보 비교

비교 항목 | K8s Secret | Sealed Secrets | HashiCorp Vault
-- | -- | -- | --
암호화 상태 Git 저장 | 불가 | 가능 | 가능
GitOps 적합성 | 낮음 | 매우 적합 | 적합
운영 난이도 | 낮음 | 낮음 | 높음
보안 수준 | Base64 수준 | 공개키 암호화 | 고급 정책 기반
프로젝트 규모 적합성 | 소규모 | 중소규모 | 대규모

**선정 결론: K8s Secret + Sealed Secrets**

GitOps 환경에서 암호화된 상태로 Git 저장이 가능하며, 운영 복잡도가 낮다. 
<br>
본 프로젝트 규모에 적합하다.

<br>

#### ▍네트워크 정책 비교

비교 항목 | K8s NetworkPolicy | Istio Policy | Calico GlobalPolicy
-- | -- | -- | --
Pod 간 제어 | 지원 | 지원 | 지원
L7 제어 | 미지원 | 지원 | 부분
운영 복잡도 | 낮음 | 높음 | 중간
멀티노드 적합성 | 적합 | 적합 | 적합
프로젝트 규모 적합성 | 매우 적합 | 과함 | 적합

**선정 결론: K8s NetworkPolicy**

Pod 간 최소 권한 통신 원칙을 구현하기에 충분하며, 운영 복잡도가 낮다.

<br>

#### ▍TLS 비교

비교 항목 | Ingress TLS | Service Mesh mTLS | External LB TLS
-- | -- | -- | --
구현 난이도 | 낮음 | 높음 | 중간
Pod 간 암호화 | 미지원 | 지원 | 미지원
운영 복잡도 | 낮음 | 높음 | 중간
실습 적합성 | 매우 적합 | 과함 | 적합
확장성 | 중간 | 높음 | 중간

**선정 결론: Ingress TLS Termination**

Ingress 레벨에서 TLS를 적용하여 외부 트래픽 암호화를 구현한다. 
<br>
향후 Let’s Encrypt로 확장 가능하다.

<br>

#### ▍접근 제어 비교

비교 항목 | K8s RBAC | ABAC | Service Mesh Policy
-- | -- | -- | --
Kubernetes 표준 | 표준 | 비권장 | 아님
설정 난이도 | 중간 | 낮음 | 높음
세밀한 권한 제어 | 가능 | 제한적 | 가능
ServiceAccount 연동 | 네이티브 | 제한적 | 가능
실무 사용 빈도 | 매우 높음 | 낮음 | 중간

**선정 결론:K8s RBAC**

ServiceAccount 기반 최소 권한 원칙을 적용할 수 있으며, Kubernetes 표준 접근 제어 방식이다.

<br>









</details>

<br>


<details>
<summary><h3>7. 모니터링 스택 (Monitoring Stack)</h3></summary>

<br>

<!-- 여기에 모니터링 스택 선정 근거 내용 작성 -->


### ▍최종 선택 스택 요약
| 구분 | 기술 | 선정 근거 |
| --- | --- | --- |
| 메트릭 | <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white"/> | K8s 표준, Pull 방식 수집, PromQL 쿼리 |
| 시각화 | <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white"/> | 실시간 대시보드, 알림 통합 |

<br>


#### ▍메트릭 비교


비교 항목 | Prometheus | Zabbix | Datadog
-- | -- | -- | --
수집 방식 | Pull 방식 | Agent 기반 | SaaS Agent
Kubernetes 통합 | 네이티브 표준 | 제한적 | 지원
PromQL 지원 | 지원 | 미지원 | 자체 쿼리
온프레미스 적합성 | 매우 적합 | 적합 | 부적합(클라우드 중심)
운영 복잡도 | 중간 | 중간 | 낮음
비용 | 무료 | 무료 | 유료

**선정 결론: Prometheus**

Kubernetes 환경의 사실상 표준 모니터링 도구로, Pull 기반 메트릭 수집과 PromQL 쿼리를 지원한다. 
<br>
멀티노드 클러스터에서 서비스/Pod 단위 지표 수집에 적합하다.

<br>

#### ▍시각화 비교

비교 항목 | Grafana | Kibana | Prometheus UI
-- | -- | -- | --
대시보드 구성 | 매우 유연 | 로그 중심 | 기본 수준
알림 통합 | 지원 | 지원 | 제한적
데이터 소스 확장성 | 매우 높음 | Elastic 중심 | Prometheus 전용
Kubernetes 템플릿 | 풍부 | 제한적 | 없음
운영 복잡도 | 낮음 | 중간 | 낮음

**선정 결론: Grafana**

Prometheus와의 연동이 용이하며, 실시간 대시보드 구성 및 알림 설정이 가능하다. 
<br>
Kubernetes 및 노드/Pod 모니터링에 최적화되어 있다.

<br>






</details>


<br>

<details>
<summary><h3>8. CI / CD 스택 (CI/CD Stack)</h3></summary>

<br>

<!-- 여기에 CI/CD 스택 선정 근거 내용 작성 -->



### ▍최종 선택 스택 요약

| 구분 | 기술 | 선정 근거 |
| --- | --- | --- |
| 형상관리 | <img src="https://img.shields.io/badge/GitLab-FC6D26?style=flat-square&logo=gitlab&logoColor=white"/> | 통합 CI/CD, Container Registry, Issue 추적 |
| CI | <img src="https://img.shields.io/badge/GitLab%20CI%2FCD-FC6D26?style=flat-square&logo=gitlab&logoColor=white"/> | ARM64 Runner 지원, Pipeline as Code |
| CD | <img src="https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&logo=argo&logoColor=white"/> | GitOps 표준, Auto Sync, 롤백 용이 |
| 배포 정의 | <img src="https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white"/> | 템플릿화, 환경별 values 관리 |
| 이미지 저장소 | <img src="https://img.shields.io/badge/GitLab%20Container%20Registry-FC6D26?style=flat-square&logo=gitlab&logoColor=white"/> | private registry, CI/CD 통합 |

<br>


#### ▍형상관리 비교

비교 항목 | GitLab | GitHub + Actions | Bitbucket
-- | -- | -- | --
CI/CD 통합 | 네이티브 통합 | Actions 별도 | Pipelines 제공
Container Registry | 내장 | 별도 설정 필요 | 별도
온프레미스 설치 | 가능 | Enterprise만 가능 | 제한적
Issue/Board 통합 | 내장 | 내장 | 내장
GitOps 연계 | 매우 적합 | 적합 | 적합

**선정 결론: GitLab**

통합 CI/CD와 Container Registry를 제공하며 온프레미스 설치가 가능하다. 프로젝트 관리 기능과 연계하여 DevOps 일원화를 구현할 수 있다.

<br>

#### ▍CI 비교

비교 항목 | GitLab CI | Jenkins | GitHub Actions
-- | -- | -- | --
Pipeline as Code | 지원(.gitlab-ci.yml) | 지원(Jenkinsfile) | 지원
ARM64 Runner | 지원 | 플러그인 필요 | 제한적
설치 난이도 | 낮음 | 높음 | 낮음
유지보수 | 낮음 | 높음 | 낮음
Kubernetes 연동 | 쉬움 | 중간 | 중간

**선정 결론: GitLab CI**

Pipeline as Code 기반으로 YAML 관리가 가능하며, 다양한 아키텍처(Runner) 환경에서 안정적으로 동작한다.

<br>

#### ▍CD 비교

비교 항목 | Argo CD | Flux | Jenkins CD
-- | -- | -- | --
GitOps 표준 | 매우 적합 | 적합 | 미지원
Auto Sync | 지원 | 지원 | 수동 구성
Rollback | 쉬움 | 중간 | 복잡
UI 가시성 | 매우 좋음 | 제한적 | 중간
Kubernetes 친화성 | 매우 높음 | 높음 | 중간

**선정 결론: Argo CD**

GitOps 기반 자동 동기화 및 롤백이 용이하며, UI 가시성이 뛰어나다. 
<br>
Kubernetes 환경에 최적화되어 있다.

<br>

#### ▍배포 정의 비교

비교 항목 | Helm | Kustomize | Raw YAML
-- | -- | -- | --
템플릿화 | 지원 | 제한적 | 없음
환경별 values 관리 | 지원 | 지원 | 수동
GitOps 적합성 | 매우 적합 | 적합 | 제한적
재사용성 | 매우 높음 | 중간 | 낮음
복잡도 | 중간 | 낮음 | 낮음

**선정 결론: Helm Chart**

템플릿 기반 배포 정의가 가능하며 환경별 values 관리가 용이하다. 
<br>
GitOps 환경에서 재사용성과 유지보수성이 뛰어나다.
<br>

#### ▍이미지 저장소 비교

비교 항목 | GitLab Registry | Harbor | Docker Hub
-- | -- | -- | --
CI/CD 통합 | 네이티브 | 별도 구성 | 별도
Private Registry | 지원 | 지원 | 유료
온프레미스 적합성 | 매우 적합 | 매우 적합 | 부적합
운영 복잡도 | 낮음 | 중간 | 낮음
보안 스캔 | 기본 지원 | 고급 지원 | 제한적

**선정 결론: GitLab Container Registry**

GitLab CI와 자연스럽게 통합되며 private registry 구성이 가능하다. 
<br>
별도 인프라 없이 DevOps 파이프라인과 일관된 관리가 가능하다.
<br>









</details>

<br>


<details>
<summary><h3>9. 로그 스택 (Logging Stack)</h3></summary>

### ▍최종 선택 스택 요약

구분 | 기술 | 선정 근거
-- | -- | --
Log Collector | Promtail | Kubernetes Pod 로그 자동 수집
Log Storage | Loki | 경량 로그 저장소, Grafana 네이티브 통합
Visualization | Grafana | 메트릭 + 로그 통합 관측

#### ▍Logging 비교

비교 항목 | Loki | ELK | Fluentd
-- | -- | -- | --
리소스 사용량 | 매우 낮음 | 높음 | 중간
Kubernetes 통합 | 매우 좋음 | 좋음 | 좋음
운영 난이도 | 낮음 | 높음 | 중간
Grafana 연동 | 네이티브 | 별도 구성 | 별도 구성

**선정 결론: Loki**

경량 로그 저장소로 Kubernetes 환경에 적합하며 Grafana와의 네이티브 통합을 통해 메트릭과 로그를 통합 관측할 수 있다.

</details>








<br>





<details>
<summary><h3>10. 백업 스택 (Backup Stack)</h3></summary>

### ▍최종 선택 스택 요약

구분 | 기술 | 선정 근거
-- | -- | --
Backup Tool | Velero | Kubernetes 리소스 및 PVC 백업 지원
Storage Backend | MinIO | S3 호환 스토리지

#### ▍Backup 비교

비교 항목 | Velero | Manual Backup | Database Dump
-- | -- | -- | --
K8s 리소스 백업 | 지원 | 불가 | 불가
PVC 백업 | 지원 | 제한적 | 불가
자동화 | 지원 | 수동 | 수동
운영 편의성 | 높음 | 낮음 | 중간

**선정 결론: Velero**

Kubernetes 리소스와 Persistent Volume을  
통합 백업할 수 있으며  
S3 호환 스토리지와 쉽게 연동된다.

</details>


<br>


<details>
<summary><h3>11. 아키텍처 설계 결정 (Architecture Decision)</h3></summary>

<br>

본 프로젝트는 AI 기반 웨이퍼 결함 분석 서비스를 안정적으로 운영하기 위한  
AI Inference Platform 구축을 목표로 한다.  

따라서 단순한 모델 실행 환경이 아니라  
컨테이너 기반 서비스 운영, 자동 배포, 모니터링 환경을 포함한  
플랫폼 아키텍처를 설계하였다.

주요 아키텍처 설계 원칙은 다음과 같다.

<br>

### ▍Container 기반 서비스 운영

AI 추론 서비스, Backend API, Frontend UI를 각각 독립적인 컨테이너로 구성하였다.  

이를 통해 다음과 같은 장점을 확보할 수 있다.

- 서비스 독립 배포
- 환경 일관성 확보
- 수평 확장 가능

컨테이너 기반 구조는 Kubernetes 환경에서의 운영을 전제로 설계되었다.

<br>

### ▍AI Inference Service 분리

AI 모델 추론 서비스는 Backend와 분리된 별도의 서비스로 구성하였다.

이 구조는 다음과 같은 이유로 선택하였다.

- AI 추론 워크로드와 API 요청 처리 분리
- 모델 업데이트 시 서비스 영향 최소화
- 독립적인 스케일링 가능

이를 통해 AI 워크로드 특성에 맞는 리소스 할당이 가능하다.

<br>

### ▍GitOps 기반 배포 아키텍처

모든 Kubernetes 리소스는 Git Repository를 통해 관리된다.

배포 흐름은 다음과 같다.

GitLab CI → Container Registry → ArgoCD → Kubernetes

이 구조는 다음과 같은 장점을 제공한다.

- 선언형 인프라 관리
- 자동 동기화 배포
- 롤백 용이

GitOps 방식은 Kubernetes 환경에서 점점 표준적인 운영 방식으로 자리잡고 있다.

<br>

### ▍Observability 중심 운영

서비스 운영 안정성을 확보하기 위해  
메트릭 기반 모니터링과 로그 수집 시스템을 구축하였다.

구성 요소

- Prometheus : 메트릭 수집
- Grafana : 시각화
- Loki : 로그 저장
- Promtail : 로그 수집

이를 통해 다음을 실현할 수 있다.

- 서비스 상태 관측
- 장애 원인 분석
- 성능 병목 확인

<br>

</details>

<br>


<details>
<summary><h3>12. Technology Trade-off Analysis</h3></summary>

<br>

기술 스택 선정 과정에서는 단순한 기능 비교뿐 아니라  
운영 복잡도, 리소스 사용량, 학습 환경 적합성을 고려하였다.

주요 Trade-off는 다음과 같다.

<br>

### ▍k3s vs kubeadm

kubeadm은 표준 Kubernetes 설치 방식으로  
고급 클러스터 구성 및 HA 환경 구축에 유리하다.

하지만 다음과 같은 단점이 존재한다.

- 설치 및 초기 설정 복잡
- 높은 리소스 사용량
- 학습 환경 구축 시간 증가

본 프로젝트는 멀티노드 실습 환경을 빠르게 구축하는 것이 목적이므로  
경량 Kubernetes 배포판인 k3s를 선택하였다.

<br>

### ▍Istio vs Application Level Resilience

서비스 메시(Istio)는 다음과 같은 기능을 제공한다.

- 트래픽 제어
- mTLS
- Circuit Breaker
- Observability

그러나 다음과 같은 운영 부담이 존재한다.

- 높은 리소스 사용량
- 사이드카 오버헤드
- 운영 복잡도 증가

본 프로젝트 규모에서는  
Application 레벨 장애 내성 라이브러리인 Resilience4j가  
더 단순하고 효율적인 선택이었다.

<br>

### ▍Longhorn vs Local Storage

Longhorn은 Kubernetes 환경에서  
고가용성 분산 스토리지를 제공한다.

그러나 다음과 같은 단점이 존재한다.

- 높은 리소스 사용량
- 운영 복잡도 증가
- 학습 환경에서는 과도한 구성

본 프로젝트는 테스트 환경이므로  
경량 스토리지인 local-path-provisioner를 사용하였다.

<br>

</details>



<br>



<details>
<summary><h3>13. 기슬 선택 제외 이유 (Technology Exclusion) </h3></summary>

<br>

기술 스택 선정 과정에서 다음 기술들도 검토되었으나  
프로젝트 규모 및 환경 특성을 고려하여 제외하였다.

<br>

### ▍Service Mesh (Istio)

Istio는 강력한 트래픽 제어 및 보안 기능을 제공하지만  
다음과 같은 이유로 제외하였다.

- 사이드카 기반 구조로 리소스 사용량 증가
- 운영 복잡도 증가
- 소규모 프로젝트에서는 과도한 구성

<br>

### ▍Distributed Storage (Ceph)

Ceph는 분산 스토리지 환경에서 높은 확장성과 안정성을 제공한다.

그러나 다음과 같은 단점이 존재한다.

- 복잡한 설치 및 운영
- 높은 리소스 요구사항
- 소규모 실습 환경에는 과도한 구성

<br>

### ▍Event Driven Autoscaling (KEDA)

KEDA는 이벤트 기반 자동 확장을 지원한다.

하지만 본 프로젝트의 AI inference workload는  
CPU 기반 확장이 충분하기 때문에  
구성이 단순한 HPA를 선택하였다.

<br>

</details>


<br>
<br>

<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [프로젝트 소개](https://github.com/msp-architect-2026/kim-minji/wiki/project-introduction) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [요구사항 및 제약](https://github.com/msp-architect-2026/kim-minji/wiki/Requirements-and-Constraints) |
