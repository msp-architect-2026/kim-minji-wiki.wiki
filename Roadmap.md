
> 본 로드맵은 GitHub Milestone 기준으로 프로젝트 진행 단계를 정리한 것이다.


본 프로젝트는 **AI 기반 웨이퍼 결함 분석 플랫폼 구축**을 목표로,  
멀티노드 Kubernetes 인프라 구축부터 AI 서비스 구현, 운영 안정성 검증,  
최종 문서화 및 산출물 패키징까지 총 7개 마일스톤으로 진행되었다.

각 마일스톤은 인프라, 데이터 계층, 배포 자동화, AI 서비스, 운영 안정성,  
보안 및 관측, 최종 산출물 정리 단계로 구분된다.

---

<details>
<summary><h3>M1. 멀티노드 Kubernetes 인프라 구축</h3></summary>

<br>

**목표**  
ARM64 기반 온프레미스 환경에서 k3s 멀티노드 Kubernetes 클러스터를 구성하여  
AI 추론 플랫폼의 실행 기반을 마련한다.

**주요 내용**
- k3s 기반 멀티노드 클러스터 구성
- Calico CNI 적용
- Namespace 분리
- 노드 Label 기반 AI 전용 노드 스케줄링 설계
- Ingress Controller 및 내부 도메인 라우팅 구성

**기대 결과**
- AI 서비스 운영을 위한 기본 클러스터 환경 확보
- 네트워크 정책 및 워크로드 분리 기반 마련

</details>

<br>

<details>
<summary><h3>M2. 데이터 및 스토리지 계층 구축</h3></summary>

<br>

**목표**  
AI 추론 서비스에서 생성되는 이미지, 모델, 분석 결과 데이터를  
안정적으로 저장할 수 있는 스토리지 계층을 구축한다.

**주요 내용**
- PersistentVolume 기반 데이터 영속성 확보
- local-path-provisioner 기반 동적 볼륨 할당
- MinIO StatefulSet 구성
- MySQL StatefulSet 구성
- 이미지 / 모델 / 분석 결과 저장 구조 설계

**기대 결과**
- AI 추론 파이프라인의 데이터 저장 기반 확보
- 스토리지와 데이터 계층 분리 운영

</details>

<br>

<details>
<summary><h3>M3. CI/CD 및 GitOps 배포 파이프라인 구축</h3></summary>

<br>

**목표**  
코드 변경 사항이 자동으로 빌드, 이미지 생성, 클러스터 배포로 이어지는  
DevOps 파이프라인을 구축한다.

**주요 내용**
- GitLab CE 자체 호스팅
- GitLab Runner 및 Kaniko 기반 ARM64 이미지 빌드
- GitLab Container Registry 연동
- Helm Chart 기반 배포 정의
- ArgoCD 기반 GitOps 배포 환경 구성

**기대 결과**
- 자동화된 빌드 및 배포 체계 확보
- 선언형 배포 및 GitOps 운영 기반 마련

</details>

<br>

<details>
<summary><h3>M4. 웨이퍼 결함 분석 AI 서비스 구현</h3></summary>

<br>

**목표**  
웨이퍼 이미지를 입력받아 AI 모델을 통해 결함 유형을 분석하고  
결과를 제공하는 AI 분석 서비스를 구현한다.

**주요 내용**
- FastAPI 기반 AI Serving API 구현
- Spring Boot 기반 Backend 오케스트레이션
- 이미지 업로드 및 추론 요청 처리
- MinIO / MySQL 연동
- React 기반 Frontend UI 구현
- 분석 결과 조회 및 통계 시각화 기능 구성

**기대 결과**
- 사용자 관점에서 동작하는 AI 분석 서비스 제공
- 업로드 → 추론 → 저장 → 조회의 전체 파이프라인 완성

</details>

<br>

<details>
<summary><h3>M5. 서비스 안정성 및 장애 대응 구조 설계</h3></summary>

<br>

**목표**  
AI 추론 서비스의 안정적인 운영을 위해 장애 대응 및 확장 구조를 설계하고 검증한다.

**주요 내용**
- Resilience4j Circuit Breaker 적용
- fallback 응답 처리
- Kubernetes HPA 기반 자동 확장
- AI 모델 startup preload 적용
- Readiness Probe 강화
- 부하 테스트 기반 성능 검증

**기대 결과**
- 장애 전파 차단 구조 확보
- 부하 증가 시 서비스 확장 가능성 검증
- Cold Start 구간 안정성 개선

</details>

<br>

<details>
<summary><h3>M6. 모니터링·백업·보안 운영 체계 구축</h3></summary>

<br>

**목표**  
운영 환경에서 시스템 상태를 관찰하고 데이터 보호 및 보안 정책을 적용할 수 있는 운영 체계를 구축한다.

**주요 내용**
- Prometheus 기반 메트릭 수집
- Grafana 대시보드 구성
- Loki / Promtail 기반 중앙 로그 수집
- CronJob 기반 MySQL / MinIO 백업
- Sealed Secrets 적용
- NetworkPolicy 기반 접근 제어

**기대 결과**
- 운영 가시성 확보
- 로그 및 메트릭 기반 장애 분석 가능
- 데이터 보호 및 보안 정책 적용 기반 마련

</details>

<br>

<details>
<summary><h3>M7. 사용자 기능 완성 및 최종 산출물 패키징</h3></summary>

<br>

**목표**  
시스템 사용성을 개선하고 프로젝트 결과물을 최종 배포 가능한 형태로 정리한다.

**주요 내용**
- 프론트엔드 UI 개선
- CSV 내보내기 기능 추가
- 데이터 조회 기능 보완
- 아키텍처 다이어그램 작성
- API 문서 작성
- ADR 기록
- 트러블슈팅 문서 작성
- README / Quick Start / 운영 가이드 정리

**기대 결과**
- 최종 사용자 기능 완성
- 프로젝트 산출물 문서화 완료
- 배포 및 운영 가능한 형태의 결과물 패키징

</details>



<br>
<br>
<br>
<br>

---

| ← Previous | Archive | Next → |
|-----------|---------|--------|
| [아키텍처](https://github.com/msp-architect-2026/kim-minji/wiki/Architecture) | [Home](https://github.com/msp-architect-2026/kim-minji/wiki) | [설치 가이드](https://github.com/msp-architect-2026/kim-minji/wiki/Installation-Guide) |