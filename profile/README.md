# Factory Tycoon

**실시간 설비 모니터링과 공장 운영 시뮬레이션을 위한 클라우드 기반 스마트팩토리 플랫폼**

Factory Tycoon은 공장 운영 현황을 직관적으로 확인하고, 운영 시나리오를 살펴볼 수 있도록 개발한 웹 서비스입니다. 설비 상태와 생산 정보를 시각화하고, 센서 데이터 기반 이상 탐지와 생성형 AI 질의응답을 제공합니다.

LG CNS AM Inspire Camp 3기에서 진행한 팀 프로젝트로, 가상 센서 데이터를 활용해 데이터 수집부터 저장, 분석, 화면 전송까지의 흐름을 구현했습니다.

| 항목 | 내용 |
| --- | --- |
| 개발 기간 | 2025.11.07 ~ 2026.01.23 |
| 팀 규모 | 7명 |
| 교육 과정 | LG CNS AM Inspire Camp 3기 |
| 수상 | LG CNS AM Inspire Camp 프로젝트 최우수상 |

![Factory Tycoon 메인 화면: 3D 공장 모델과 대시보드](https://raw.githubusercontent.com/factorytycoon/.github/main/profile/assets/main-dashboard.png)

## 주요 기능

| 기능 | 내용 |
| --- | --- |
| 공장 운영 시뮬레이션 | 3D 공장 화면을 통한 운영 현황 시각화, 공장과 설비, 생산 일정, 작업 지시, 재고 관리 |
| 실시간 설비 모니터링 | 센서 데이터와 설비 상태를 WebSocket으로 전달해 화면에 표시 |
| 이상 탐지와 알림 | 센서 데이터 기반 이상 탐지, 설비 관련 알람과 이벤트 조회 |
| AI 컨설턴트 | Amazon Bedrock을 활용한 공장 운영 데이터 분석과 자연어 질의응답 |
| 센서 데이터 시뮬레이션 | 가상 센서 데이터 생성, MQTT 전송, 전송 주기와 데이터 확인 |

## 주요 화면

<details>
<summary>설비 모니터링과 AI 컨설턴트 화면 보기</summary>

### 설비 모니터링

![설비별 센서 값과 상태를 확인하는 모니터링 화면](https://raw.githubusercontent.com/factorytycoon/.github/main/profile/assets/monitoring.png)

### AI 컨설턴트

![공장 상태를 바탕으로 질문하고 응답을 확인하는 AI 컨설턴트 화면](https://raw.githubusercontent.com/factorytycoon/.github/main/profile/assets/ai-assistant.png)

</details>

## 시스템 구성

프론트엔드는 S3와 CloudFront로 제공하고, 공장 관리 API, AI 및 분석 API, WebSocket 서버는 Amazon EKS에 배포하는 구조입니다.

아래는 최종 발표자료의 클라우드 아키텍처입니다. 센서 수집과 데이터 적재 흐름은 다음 절에서 별도로 설명합니다.

![최종 발표자료의 클라우드 아키텍처](https://raw.githubusercontent.com/factorytycoon/.github/main/profile/assets/cloud-architecture.png)

### 센서 데이터 처리

센서 시뮬레이터에서 생성한 데이터를 MQTT로 전송하고, AWS IoT Core와 Lambda를 통해 Redis로 수집하는 흐름을 구성했습니다. 이후 실시간 화면 전달과 데이터 저장 경로를 구분했습니다.

| 처리 경로 | 구성 |
| --- | --- |
| 데이터 수집 | 센서 시뮬레이터 → AWS IoT Core → Lambda → Redis |
| 실시간 전달 | Redis Pub/Sub → FastAPI WebSocket 서버 → 브라우저 |
| 데이터 저장 | Redis → 데이터 적재 Lambda → MongoDB, OpenSearch |

MongoDB는 센서 데이터 이력 저장에, OpenSearch는 데이터 검색과 분석에 활용합니다. FastAPI 서버는 Redis의 센서 데이터와 알람 채널을 구독해 연결된 클라이언트에 전달합니다.

<details>
<summary>데이터 파이프라인 구성도 보기</summary>

![최종 발표자료의 센서 데이터 수집, 실시간 전송 및 분석 흐름](https://raw.githubusercontent.com/factorytycoon/.github/main/profile/assets/data-pipeline.png)

</details>

### 인프라와 배포

Terraform으로 VPC, EKS와 주요 AWS 리소스를 관리하고, Kubernetes 배포 구성은 별도 저장소에서 Helm 차트로 관리합니다.

백엔드는 GitHub Actions에서 컨테이너 이미지를 빌드해 ECR에 업로드하고, Helm의 이미지 태그를 갱신한 뒤 Argo CD가 배포 구성을 동기화하도록 구성했습니다.

```text
소스 변경 → GitHub Actions → 이미지 빌드 및 ECR 업로드
         → Helm 이미지 태그 갱신 → Argo CD 동기화 → EKS 배포
```

프론트엔드는 GitHub Actions에서 빌드한 결과물을 S3에 배포하고 CloudFront를 통해 제공합니다.

<details>
<summary>CI/CD 구성도 보기</summary>

![최종 발표자료의 GitHub Actions, ECR, Argo CD 기반 배포 흐름](https://raw.githubusercontent.com/factorytycoon/.github/main/profile/assets/ci-cd.png)

</details>

## 설계와 개선

**서비스 역할 분리**  
공장 관리, AI 분석, 실시간 데이터 전송을 별도 서비스로 구성하고, 각 서비스의 소스 코드와 배포 설정을 분리해 관리했습니다.

**데이터 용도별 저장 구조**  
공장 운영 데이터는 MariaDB, 센서 데이터 이력은 MongoDB, 검색과 분석은 OpenSearch, 실시간 데이터 처리는 Redis로 나누어 구성했습니다.

**헬스체크 범위 조정**  
외부 연동 서비스의 장애가 애플리케이션의 가용성 판단에 영향을 주는 문제를 확인하고, Kubernetes 헬스체크 범위를 조정했습니다.

## 기술 스택

| 분야 | 기술 |
| --- | --- |
| 프론트엔드 | React, TypeScript, Material UI, Three.js |
| 백엔드 | Java, Spring Boot, Python, FastAPI |
| 데이터 | MariaDB, MongoDB, Redis, OpenSearch |
| 클라우드 | AWS EKS, ALB, S3, CloudFront, ElastiCache |
| 데이터 수집 및 AI | AWS IoT Core, Lambda, Amazon Bedrock, MQTT |
| 인프라 및 배포 | Terraform, Docker, Helm, GitHub Actions, Argo CD |

## 저장소 안내

| 저장소 | 역할 |
| --- | --- |
| [factory-tycoon-frontend](https://github.com/factorytycoon/factory-tycoon-frontend) | 공장 운영 화면, 설비 모니터링, AI 컨설턴트 UI |
| [factory-tycoon-backend](https://github.com/factorytycoon/factory-tycoon-backend) | 인증, 공장과 설비, 작업 지시, 재고 등 핵심 업무 API |
| [factory-tycoon-backend-aws](https://github.com/factorytycoon/factory-tycoon-backend-aws) | Bedrock 기반 AI 분석, OpenSearch 조회, S3 파일 관리 API |
| [factory-tycoon-backend-websocket](https://github.com/factorytycoon/factory-tycoon-backend-websocket) | Redis Pub/Sub 기반 센서 데이터와 알람의 WebSocket 전송 |
| [factory-tycoon-cloud](https://github.com/factorytycoon/factory-tycoon-cloud) | Terraform 기반 AWS 인프라와 Lambda 데이터 처리 구성 |
| [factory-tycoon-k8s](https://github.com/factorytycoon/factory-tycoon-k8s) | Kubernetes 매니페스트, Helm 차트, GitOps 배포 구성 |
| [factory-tycoon-sensor-simulator](https://github.com/factorytycoon/factory-tycoon-sensor-simulator) | 가상 센서 데이터 생성 및 MQTT 전송 |
| [factory-tycoon-opensearch](https://github.com/factorytycoon/factory-tycoon-opensearch) | OpenSearch 데이터 처리, 조회와 이상 탐지 관련 코드 |

설치 방법과 환경변수, 실행 및 배포 절차는 각 저장소의 README에서 확인할 수 있습니다.

<!-- 팀원별 이름, GitHub 계정, 담당 역할은 팀 내 확인을 거쳐 이 아래에 추가합니다. -->
## 개발 규칙

브랜치 전략과 PR, 커밋 규칙은 [개발 가이드](https://github.com/factorytycoon/.github/blob/main/docs/development-guide.md)에서 확인할 수 있습니다.

## 실행 및 배포 안내

재배포 시에는 AWS 계정, 권한, 환경변수, 저장소 참조와 도메인 설정을 사용하는 환경에 맞게 확인해야 합니다. AWS 리소스를 생성하는 배포 작업에는 비용이 발생할 수 있습니다.
