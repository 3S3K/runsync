# RunSync (런싱크)

함께 달려 완성하는 실시간 협동 러닝 & AI 경로 추천 서비스

**혼자보다 함께, 빠르게보다 오래**

## 1. 프로젝트 개요

- 교과목/프로그램: 2026학년도 DJU OSS·AI 해커톤 경진대회 (구현형)
- 팀명: 런싱크 (RunSync)
- 지도교수: 황재용 교수
- 참여 학생: 한현우(팀장), 김태경(팀원), 박민경(팀원)
- 수행 기간: ~ 2026.11.28

RunSync는 사용자의 러닝 기록과 지형 정보를 바탕으로 개인 맞춤형 러닝 코스를 추천하고, 여러 러너의 위치와 이동 경로를 실시간으로 공유하는 모바일 웹 러닝 서비스입니다. 여러 사용자가 경로를 나누어 하나의 GPS 아트를 완성하는 협동 러닝 경험을 제공합니다.

| 참여 학생 | 담당 영역 | 주요 역할 |
|---|---|---|
| 한현우 (팀장) | AI·GIS / 인프라 | 지형 고도 데이터(DEM) 및 도로망 데이터 분석, AI 기반 러닝 코스 추천 엔진 개발, AWS 클라우드 서버 구축 및 배포 자동화(CI/CD) |
| 김태경 (팀원) | Backend | ERD 설계 및 API 명세서 작성, 실시간 위치 데이터 송수신 API 개발, 회원 및 크루 관리 API 개발 |
| 박민경 (팀원) | Frontend | 지도 기반 실시간 러닝 화면 구현, 러닝 크루 모집 및 아트 코스 선택 화면 개발, 백엔드 API·소켓 통신 연동 |

### 저장소

| 저장소 | 내용 |
|---|---|
| [runsync-fe](https://github.com/3S3K/runsync-fe) | React 프론트엔드 |
| [runsync-be](https://github.com/3S3K/runsync-be) | Spring Boot 백엔드 (REST API, 실시간 위치 통신) |
| [runsync-ai](https://github.com/3S3K/runsync-ai) | FastAPI 코스 추천·심박 예측 서버 |

- 서비스 주소: https://runsyncs.com

## 2. 문제 정의 및 목표

- 해결하려는 문제:
  - 혼자 달리면 러닝을 지속할 동기가 부족하고, 함께 달리는 과정에서 위치와 경로를 공유하기 어렵습니다.
  - 개인의 운동 수준과 지형 특성에 맞는 러닝 코스를 고르기 어렵습니다.
  - 복잡한 GPS 아트를 혼자 완성하기에는 부담이 있습니다.
  - 러닝 중 네트워크 연결이 끊기면 실시간 위치 공유와 이동 경로의 연속성이 떨어집니다.
- 주요 사용자:
  - 개인 러너: 운동 수준에 맞는 코스를 추천받고 러닝 기록을 확인하는 사용자
  - 대학 러닝 동아리: 구성원의 위치와 이동 경로를 공유하며 함께 운동하는 사용자
  - 지역 러닝 크루: 여러 참여자가 경로를 나누어 공동 GPS 아트를 완성하는 사용자
- 기대효과 (실제 사용자 검증 결과가 아닌 기대 사항입니다):
  - 러닝 기록과 지형 정보를 반영한 추천으로 코스 선택의 부담 감소
  - 실시간 위치 공유와 협동 러닝을 통한 운동 지속 동기 강화
  - 연결이 끊겨도 진행 중인 러닝을 이어갈 수 있어 기록의 연속성 향상

## 3. 기술 스택

| 구분 | 내용 |
|---|---|
| 언어 | Java 21, JavaScript, Python 3.11 |
| 프레임워크 | Spring Boot 3.5, React 19, FastAPI |
| 데이터 | PostgreSQL, Redis, Copernicus DEM(GLO-30), OpenStreetMap 도로망, 사용자 러닝 기록 및 GPS 좌표 |
| OSS 도구 | STOMP.js, Axios, LightGBM, scikit-learn, PostGIS, pgRouting, psycopg, Docker |
| 외부 서비스 | Kakao Maps SDK(지도), Kakao 로그인 |
| 개발환경 | Frontend: Vercel / Backend·AI: AWS(EC2, RDS) / 협업 및 배포 자동화: GitHub, GitHub Actions, Docker Hub |

### 기술 활용 및 자체 구현 영역

| 기술 | 활용 목적 | RunSync 구현 영역 |
|---|---|---|
| React | 웹 UI | 러닝 화면, 코스 추천 화면, 사용자 인터랙션 |
| STOMP.js | 실시간 연결 | 실시간 위치 송수신, 협동 러닝 경로 표시 |
| Spring Boot | 서비스 API | 러닝 세션 관리, 위치 통신, 연결 상태 처리, 모델 재학습 스케줄러 |
| Redis | 위치 데이터 임시 저장 | 러닝 중 좌표 버퍼링, 진행 중인 세션의 누적 경로 보존 |
| LightGBM, FastAPI | 머신러닝 모델, AI 서버 | 러닝 기록 기반 심박(운동 강도) 예측, 코스 추천 API, 자동 재학습 |
| PostGIS, pgRouting | 공간 연산 및 경로 탐색 | 경사도를 반영한 순환 코스 탐색 |
| OpenStreetMap, Copernicus DEM | 도로망·고도 데이터 | 보행 가능 도로 그래프 구축, 구간별 경사도 계산 |

- 시스템 구성: Vercel의 프론트엔드가 AWS의 Spring Boot 서버와 통신하고, Spring Boot가 FastAPI 추천 서버를 호출합니다. 데이터는 PostgreSQL(PostGIS)과 Redis에 저장합니다.
- AI 추천: 출발지에서 여러 방향으로 순환 코스 후보를 만들고, LightGBM 모델로 코스별 예상 운동 강도를 예측해 목표 강도에 맞는 상위 3개를 추천합니다.
  - 경로 탐색 비용에 경사 8% 초과 구간과 계단의 가중치를 더해, 난이도에 따라 가파른 길을 피하거나 포함합니다.
  - 초기에는 실제 기록이 부족해 합성 데이터 8,000건으로 모델을 학습했습니다(콜드 스타트 대응).
  - 매일 새벽 4시에 실제 러닝 기록으로 재학습하고, 교차 검증에서 더 정확할 때만 모델을 교체합니다.
- 실시간 통신: GPS 좌표를 STOMP(WebSocket)로 송수신합니다. 러닝 중 좌표는 Redis에 쌓고 러닝 종료 시 PostgreSQL에 저장합니다.

## 4. 실행 방법

1. 저장소를 복제한다.

   ```bash
   git clone https://github.com/3S3K/runsync-fe.git
   git clone https://github.com/3S3K/runsync-be.git
   git clone https://github.com/3S3K/runsync-ai.git
   ```

2. 필요한 환경을 준비한다.
   - Frontend: Node.js, npm
   - Backend: JDK 21 (Gradle Wrapper 포함)
   - AI: Python 3.11
   - Database: PostgreSQL + PostGIS + pgRouting, Redis
   - 환경변수: 각 저장소 루트에 `.env` 파일을 만들어 설정한다. 실제 값은 공개하지 않는다.
     - Frontend: `REACT_APP_API_BASE_URL`, `REACT_APP_WS_URL`, `REACT_APP_KAKAO_REST_API_KEY`, `REACT_APP_KAKAO_REDIRECT_URI`, `REACT_APP_KAKAO_MAP_JS_KEY`
     - Backend: `RDS_ENDPOINT`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `REDIS_HOST`, `REDIS_PORT`, `KAKAO_CLIENT_ID`, `KAKAO_REDIRECT_URI`, `JWT_SECRET`, `JWT_ACCESS_TOKEN_VALIDITY`, `JWT_REFRESH_TOKEN_VALIDITY`, `COOKIE_DOMAIN`, `COOKIE_SECURE`, `COOKIE_SAME_SITE`
     - AI: `DATABASE_URL`, `INTERNAL_API_KEY`

3. 실행 명령을 입력한다.

   ```bash
   # Frontend
   cd runsync-fe && npm install && npm start

   # Backend
   cd runsync-be && ./gradlew bootRun

   # AI
   cd runsync-ai && pip install -r requirements.txt && uvicorn app.main:app --port 8000
   ```

   - AI 서버는 도로망·고도 데이터가 DB의 `routing` 스키마에 들어 있어야 코스를 추천할 수 있다. 전처리 스크립트는 `runsync-ai/scripts/`에 있다.
   - 배포: `develop` 브랜치에 병합하면 GitHub Actions가 Docker 이미지를 만들어 AWS에 배포한다.

4. 테스트 또는 시연 절차를 확인한다.
   - https://runsyncs.com 접속 후 카카오 로그인 (위치 권한 허용 필요)
   - AI 코스 추천: 출발지·목표 거리·난이도 선택 → 추천 코스 3개와 고도 그래프 확인
   - 러닝 시작 → 지도에 이동 경로 표시 → 종료 후 기록 확인
   - 두 개 이상의 계정으로 협동 러닝에 참여하여 실시간 위치 공유 확인
   - 제한 사항: 코스 추천은 현재 대전 동구 지역에서만 제공한다.

> 실제 비밀번호, API 키, 접속 토큰 등의 민감정보는 공개 저장소에 올리지 않습니다.

## 5. 결과물
- 발표 자료: [RunSync_presentation.pdf](RunSync_presentation.pdf)

- 주요 기능:
  - 러닝 크루 모집 및 참여: 아트 코스와 일정을 정해 방을 만들고 함께 달릴 사용자를 모집합니다.
  - AI 기반 러닝 코스 추천: 러닝 기록과 고도·경사도를 활용해 난이도별 순환 코스 3개를 추천합니다.
  - 실시간 협동 러닝: 같은 러닝룸에 참여한 사용자들의 위치와 이동 경로를 지도에 표시합니다.
  - 협동 GPS 아트: 여러 사용자가 경로를 나누어 하나의 GPS 아트를 완성합니다.
  - 러닝 기록: 완성 경로와 참여자별 거리·페이스·시간을 확인합니다.
  - 연결 유실 감지: 연결이 끊기면 OFFLINE 상태를 친구에게 전달하고, 진행 중이던 러닝은 재접속 후 이어서 진행합니다.

### 1차 트러블슈팅 및 성능 최적화

| 구분 | 문제 | 적용한 해결 방법 |
|---|---|---|
| DB 쓰기 병목 | 1초 주기의 GPS 좌표를 DB에 직접 저장하면 사용자 수에 비례해 쓰기가 급증 | 러닝 중 좌표는 Redis에 쌓고, 러닝 종료 시 PostgreSQL에 저장 |
| DEM 공간 쿼리 | 추천 요청마다 고도 래스터와 도로망을 결합하면 응답이 지연 | 도로 구간별 고도를 약 30m 간격으로 미리 추출해 경사도를 사전 계산하고, 추천 시에는 출발지 주변 영역(Bounding Box)의 도로만 탐색 |

### 2차 검증: 동시 사용자 부하 테스트

실제 러닝 세션의 GPS 송수신 상황을 재현하여 동시 사용자 증가에 따른 동작 안정성을 확인했습니다.

- 시나리오: 접속 → 러닝룸 참여 → 러닝 시작 → GPS 송수신 → 러닝 종료 → 기록 저장
- 환경: 로컬 장비 1대(Apple M4, 16GB)에서 서버·DB·Redis·테스트 클라이언트 실행, 단계별 30초, GPS 1초 주기, 러닝룸 1개

| 측정 항목 | 5명 | 10명 | 50명 | 100명 |
|---|---|---|---|---|
| 접속·러닝 시작 성공률 | 100% | 100% | 100% | 100% |
| 메시지 전송 성공률 | 100% | 100% | 100% | 100% |
| 지연 시간 평균 | 7ms | 9ms | 33ms | 112ms |
| 지연 시간 p95 | 17ms | 25ms | 58ms | 188ms |
| 서버 CPU 사용률 평균 | 3% | 4% | 15% | 52% |
| 서버 메모리 사용량 | 515MB | 475MB | 477MB | 538MB |
| 종료·기록 저장 성공률 | 100% | 100% | 100% | 100% |

- 결과: 100명까지 메시지 유실과 실패 없이 처리했습니다. 지연은 인원이 늘수록 커졌는데, 러닝룸은 한 사람의 위치를 참가자 전원에게 전달하므로 전달량이 인원의 제곱으로 늘기 때문입니다.
- 한계: 로컬 환경의 결과이며 운영 서버의 처리 한계를 나타내지 않습니다. CPU는 코어 하나를 100%로 본 값입니다. 운영 환경 측정과 연결 복구 시간 측정은 하지 않았습니다.
- 검증 자료: 테스트 스크립트와 측정 조건은 [runsync-be/loadtest](https://github.com/3S3K/runsync-be/tree/develop/loadtest)에 있습니다.

### 해커톤 개발 및 고도화 현황

커밋 기록을 기준으로 구분했습니다.

- 기존 개발 성과 (2026.03 ~ 2026.11.26):
  - 카카오 로그인, 러닝 기록, 친구 실시간 위치 공유, 협동 러닝(GPS 아트)
  - 클라우드 인프라 구축 및 배포 자동화, 1차 트러블슈팅
  - AI 추천 엔진 기초: 도로망·고도 전처리, 순환 코스 후보 생성, 심박 예측 모델
- 해커톤 수행 성과 (2026.11.27 ~ 2026.11.28):
  - AI 코스 추천 서비스 연동: 백엔드 추천 API, 추천 화면, AI 서버 배포 자동화
  - 추천 결과 고도화: 코스별 고도 그래프, 경사 구간 표시, 추천 이유, 내 러닝 분석 요약
  - 심박 예측 모델 자동 재학습 (매일 새벽 4시, 실제 러닝 기록 반영)
  - GPS 경로 떨림 보정(오차가 큰 위치·비정상 속도 제외, 경로 보정), 내 위치 버튼, 모바일 UI 개선
  - 러닝 시각의 시간대 처리와 인증·요청 오류 응답 수정
  - 동시 사용자 100명 부하 테스트 및 스크립트·결과 문서 공개

## 6. 공개 범위

- 공개 저장소 여부: 프론트엔드·백엔드·AI 세 저장소의 소스코드를 모두 공개합니다.
- 비공개 항목: API 키와 환경변수(`.env`), 사용자 개인정보 및 GPS 기록, 학습된 모델 파일·전처리된 공간 데이터 등 용량이 큰 산출물
- 대체 증빙자료: 서비스 주소(https://runsyncs.com), 부하 테스트 스크립트와 결과 문서

## 7. 라이선스

| 구분 | 이름 | 라이선스 |
|---|---|---|
| Backend | Spring Boot | Apache-2.0 |
| Frontend | React, Axios | MIT |
| Frontend | STOMP.js | Apache-2.0 |
| AI | FastAPI, LightGBM | MIT |
| AI | scikit-learn | BSD-3-Clause |
| AI | psycopg | LGPL-3.0 |
| Database | PostgreSQL | PostgreSQL License |
| Database | PostGIS, pgRouting | GPL-2.0 이상 |
| Database | Redis 8 | RSALv2 / SSPLv1 / AGPL-3.0 중 선택 (서버를 수정 없이 그대로 사용) |
| 데이터 | OpenStreetMap | ODbL (© OpenStreetMap contributors) |
| 데이터 | Copernicus DEM GLO-30 | 무료 이용, 출처 표시 필요 |

- Kakao Maps SDK와 Kakao 로그인은 오픈소스가 아닌 외부 서비스이며 카카오의 이용 약관을 따릅니다.
- 서비스 화면에 지도 데이터와 고도 데이터의 출처를 표시합니다.
- 자체 개발 소스코드는 MIT License로 공개합니다.
