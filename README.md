# S-Agent Portfolio

ASP.NET Core 기반 백엔드 시스템을 단독으로 설계하고 구현한 경험을 정리한 포트폴리오입니다.  
실제 회사 소스코드는 포함하지 않았으며, 개발 범위, 시스템 구조, 기술적 의사결정, 문제 해결 사례를 중심으로 작성했습니다.

---
<img width="1487" height="930" alt="image" src="https://github.com/user-attachments/assets/12b59699-ce32-4df2-a383-14b2ff8b61e3" />
<img width="1804" height="914" alt="image" src="https://github.com/user-attachments/assets/a0caf21c-122e-403b-bc52-3b5cda820a8a" />

## 프로젝트 개요

S-Agent는 대시보드 API, 알림 처리, 비동기 메시징 구조를 포함한 백엔드 시스템입니다.

주요 목적은 다음과 같습니다.

- 대시보드 데이터 제공
- VOC / 공지 / 요청 / 스케줄 관련 이벤트 처리
- RabbitMQ 기반 비동기 메시지 발행
- Outbox Pattern 기반 메시지 정합성 확보
- Docker 기반 테스트 서버 운영
- ASP.NET Core 기반 분산 서버 및 로드밸런싱 구조 검토

---

## 사용 기술

### Backend

- C#
- ASP.NET Core
- Entity Framework Core
- Dapper
- BackgroundService
- JWT Authentication

### Database / Infra

- MySQL
- Redis
- RabbitMQ
- Docker
- Nginx

### Architecture

- DTO 기반 API 설계
- Repository Pattern
- Outbox Pattern
- Message Queue 기반 비동기 처리
- Reverse Proxy 구조
- 분산 서버 / 로드밸런싱 구조 검토

---

## 개발 범위

본 프로젝트의 백엔드 영역은 단독으로 설계 및 구현했습니다.

- ASP.NET Core 기반 백엔드 API 전체 설계 및 구현
- 대시보드 데이터 조회 API 설계 및 개발
- DTO / ResponseModel 기반 응답 구조 설계
- Entity Framework Core / Dapper 기반 데이터 접근 구조 구현
- MySQL 기반 데이터 조회 및 집계 쿼리 작성
- JWT 기반 인증 / 권한 처리 구조 구현
- Redis 기반 세션 및 캐시 연동 구조 구현
- RabbitMQ 기반 비동기 메시지 발행 구조 구현
- Outbox Pattern 기반 메시지 정합성 처리 구조 구현
- BackgroundService 기반 Outbox 메시지 처리기 구현
- Docker 기반 테스트 서버 배포 환경 구성
- Nginx Reverse Proxy 구조 검토 및 연동
- 서버 장애, 네트워크, 배포 관련 이슈 트러블슈팅

---

## 시스템 구조

```text
[Client]
   |
   v
[Nginx]
   |
   v
[ASP.NET Core API Server]
   |
   +--> [MySQL]
   |
   +--> [Redis]
   |
   +--> [Outbox Table]
              |
              v
      [BackgroundService]
              |
              v
          [RabbitMQ]
              |
              v
      [Consumer Worker]
              |
              v
   [FCM / SSE / Mail / KakaoTalk]
```

## 주요 구현내용
### 1. ASP.NET Core 기반 API 서버 구현

S-Agent 백엔드 API 서버를 ASP.NET Core 기반으로 설계하고 구현했습니다.

주요 구현 내용은 다음과 같습니다.

- Controller / Service / Repository 계층 분리
- DTO 기반 요청 / 응답 모델 구성
- ResponseModel 기반 공통 응답 구조 적용
- JWT 인증 처리
- MySQL 데이터 조회 및 저장 처리
- Redis / RabbitMQ 등 외부 인프라 연동
- Docker 환경에서 실행 가능한 서버 구성

### 2. 대시보드 API 구현

대시보드 화면에서 필요한 데이터를 제공하기 위한 API를 구현했습니다.

주요 처리 내용은 다음과 같습니다.

- 현황 데이터 조회
- 상태별 데이터 집계
- 기간별 통계 데이터 조회
- 화면 요구사항에 맞춘 응답 DTO 구성
- MySQL 집계 쿼리 작성 및 최적화 검토

### 3. RabbitMQ 기반 비동기 메시징 구조 구현

API 처리 과정에서 발생하는 이벤트를 RabbitMQ Queue로 발행하는 구조를 구현했습니다.

비동기 메시징을 적용한 이유는 다음과 같습니다.

- API 요청 처리와 알림 발송 로직 분리
- 외부 연동 실패가 API 응답에 직접 영향을 주지 않도록 분리
- 메시지 발행 실패 시 재처리 가능성 확보
- 알림, VOC, 요청, 스케줄 이벤트 처리 구조 확장 가능

처리 흐름은 다음과 같습니다.

```text
[API 요청]
   |
   v
[비즈니스 데이터 저장]
   |
   v
[Outbox 메시지 저장]
   |
   v
[BackgroundService]
   |
   v
[RabbitMQ Publish]
   |
   v
[Consumer 처리]
```

### 4. Outbox Pattern 구현

DB 저장과 RabbitMQ 메시지 발행 사이의 정합성을 확보하기 위해 Outbox Pattern을 적용했습니다.

일반적으로 API 처리 중 RabbitMQ로 바로 메시지를 발행하면, DB 저장은 성공했지만 메시지 발행이 실패하는 상황이 발생할 수 있습니다.

이를 방지하기 위해 먼저 DB 트랜잭션 안에서 비즈니스 데이터와 Outbox 메시지를 함께 저장하고, 이후 BackgroundService가 미발송 메시지를 조회하여 RabbitMQ로 발행하도록 구성했습니다.

처리 흐름은 다음과 같습니다.

1. API 요청 수신
2. 비즈니스 데이터 저장
3. 같은 트랜잭션에서 Outbox 메시지 저장
4. BackgroundService가 SEND_DT가 없는 메시지 조회
5. RabbitMQ로 메시지 발행
6. 발행 성공 시 SEND_DT 업데이트
7. 실패 시 ERROR 저장 후 재시도 가능 상태 유지

### 5. BackgroundService 기반 메시지 처리기 구현

ASP.NET Core의 BackgroundService를 사용하여 Outbox 메시지를 주기적으로 처리하는 구조를 구현했습니다.

주요 처리 내용은 다음과 같습니다.

- 미발송 Outbox 메시지 조회
- QueueName / MessageType 기준 메시지 분기
- RabbitMQ 발행
- 발행 성공 시 전송 완료 처리
- 발행 실패 시 에러 정보 저장
- 중복 처리 방지를 위한 Claim 처리 구조 검토

### 6. Docker 기반 테스트 서버 구성

S-Agent 백엔드 서버를 Docker 환경에서 실행할 수 있도록 구성했습니다.

주요 작업은 다음과 같습니다.

- Dockerfile 작성
- ASP.NET Core publish 기반 이미지 구성
- 컨테이너 포트 바인딩
- 환경별 설정 분리
- 컨테이너 내부에서 MySQL / Redis / RabbitMQ 연결 확인
- 배포 환경과 로컬 개발 환경의 차이 분석

## 문제 해결 사례

### 1. Docker 컨테이너와 로컬 개발 서버의 외부 접속 차이
#### 문제

Docker 컨테이너로 실행한 API는 외부 접속이 가능했지만, Rider에서 직접 실행한 ASP.NET Core 개발 서버는 외부에서 접근되지 않는 문제가 있었습니다.

#### 원인

Docker 컨테이너는 포트 바인딩을 통해 외부 접근이 가능했지만, 로컬 개발 서버는 Windows 방화벽 인바운드 규칙에 의해 차단되고 있었습니다.

#### 해결

개발 서버 포트에 대한 Windows 방화벽 인바운드 허용 규칙을 추가했습니다.

#### 배운 점

Docker 컨테이너의 포트 바인딩과 호스트에서 실행되는 개발 서버의 네트워크 접근 경로는 다르기 때문에 각각 별도로 확인해야 한다는 점을 확인했습니다.

### 2. RabbitMQ 메시지 발행 안정성 검토

#### 문제

메시지 발행 중 네트워크 오류나 RabbitMQ 연결 문제가 발생할 경우 메시지 유실 가능성을 고려해야 했습니다.

#### 해결 방향

- Outbox 테이블에 메시지를 먼저 저장
- BackgroundService에서 미발송 메시지를 주기적으로 조회
- RabbitMQ Publisher Confirm 사용
- 발행 성공 시 SEND_DT 업데이트
- 실패 시 ERROR 저장 후 재시도 가능하도록 구성

#### 배운 점

API 처리 중 RabbitMQ로 바로 발행하는 방식보다, Outbox Pattern을 사용하면 DB 저장과 메시지 발행 사이의 안정성을 높일 수 있습니다.

## 보안 안내

이 저장소에는 다음 항목을 포함하지 않습니다.

- 실제 회사 소스코드
- DB 접속 정보
- JWT Secret Key
- API Key
- 실제 서버 IP
- 실제 도메인
- 실제 고객사 정보
- 운영 로그
- 개인정보
