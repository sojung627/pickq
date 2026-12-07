
# PickQ

**스포츠 용품 역경매 기반 중고 거래 웹 서비스**

![PickQ 메인 화면](docs/images/pickq_main.png)

- 프로젝트 유형: 웹 개발 팀 프로젝트 및 리팩토링
- 개발 범위: 역경매 거래 서비스 → React 프론트엔드 분리 → JPA 기반 데이터 접근 → 실시간 통신 → AI 기능 확장 → 배포 환경 구성
- 기존 프로젝트: [PickQ Legacy](https://github.com/sojung627/pickq-legacy)

## 1. 프로젝트 소개 및 개발 배경

구매자가 원하는 스포츠 용품과 희망 예산을 등록하면 판매자가 상품과 가격을 제안하는 역경매 방식의 중고 거래 서비스입니다.

구매자가 여러 판매자의 상품을 직접 검색하고 조건을 비교해야 하는 불편함을 줄이고자 기획했습니다. 경매 등록부터 입찰 및 낙찰과 결제 및 배송과 구매확정까지 이어지는 거래 흐름을 구현했습니다.

기존 팀 프로젝트의 Thymeleaf 및 MyBatis 기반 구조를 React와 Spring Data JPA 기반으로 리팩토링했으며 리뷰 키워드 추출과 AI 이용 도우미 등 기능을 확장했습니다.

## 2. 주요 기능

- 회원가입, 로그인, 로그아웃, 회원 탈퇴 및 네이버 소셜 로그인
- 아이디 중복 확인, SOLAPI 문자 인증 및 비밀번호 찾기
- 회원 정보, 프로필, 배송지 및 대표 배송지 관리
- 스포츠 용품 역경매 등록, 검색, 카테고리 분류 및 마감
- 판매자 입찰, 입찰 취소 및 구매자 낙찰 처리
- Toss Payments 결제 요청 및 승인 처리
- 판매자 배송 정보 등록과 구매자 구매확정
- WebSocket 기반 실시간 채팅 및 알림
- 게시판, 댓글, 답글 및 좋아요
- 거래 리뷰, 별점, 회원 등급 및 활동 점수 관리
- Gemini 기반 리뷰 핵심 키워드 추출
- AI 이용 도우미 피키와 대화 세션 및 메시지 관리

## 3. 기술 스택

| 영역            | 기술                                              |
| --------------- | ------------------------------------------------- |
| Language        | Java 21, JavaScript, SQL, HTML/CSS                |
| Backend         | Spring Boot 3.4.1, Spring MVC                     |
| Data Access     | Spring Data JPA, Hibernate, Entity, Repository    |
| Authentication  | HttpSession, Spring Security, BCrypt              |
| Frontend        | React 19, Vite 8, React Router, Tailwind CSS 4    |
| HTTP Client     | Axios, Fetch API                                  |
| UI              | Bootstrap Icons, Flatpickr                        |
| Real-time       | WebSocket, STOMP, SockJS                          |
| Database        | MySQL                                             |
| External API    | Toss Payments, Naver OAuth, SOLAPI, Google Gemini |
| Build           | Gradle, npm                                       |
| Deployment      | Docker, Docker Compose, Nginx, Railway 설정       |
| Version Control | Git, GitHub                                       |

## 4. 기존 PickQ와 리팩토링 버전 비교

| 항목          | PickQ Legacy                          | PickQ (현재)                                  |
| ------------- | ------------------------------------- | --------------------------------------------- |
| 개발 방식     | Spring MVC 기반 서버 사이드 렌더링    | React SPA 및 Spring REST API 중심             |
| Spring Boot   | 3.5.0                                 | 3.4.1                                         |
| 화면 기술     | Thymeleaf, Bootstrap                  | React, Tailwind CSS                           |
| 화면 이동     | 서버 템플릿 및 링크                   | React Router                                  |
| 데이터 접근   | MyBatis 3.0.3, XML Mapper, VO         | Spring Data JPA, Entity, Repository, DTO      |
| 백엔드 패키지 | com.springbootstudy.bbs               | org.example.bbs                               |
| 패키지 구성   | Controller, Service, Mapper 등 계층별 | auction, bid, board 등 기능별                 |
| 인증          | HttpSession 및 LoginCheckInterceptor  | HttpSession, BCrypt 및 Spring Security 설정   |
| 실시간 통신   | WebSocket, STOMP, SockJS              | 기존 통신 기술 유지 및 React 화면 연동        |
| 데이터베이스  | MySQL, 스키마 22개 테이블             | MySQL, 스키마 26개 테이블                     |
| 리뷰          | 거래 리뷰 및 별점                     | 리뷰 유지 및 Gemini 핵심 키워드 추출          |
| 좋아요        | 별도 좋아요 테이블 없음               | 게시글 및 댓글 좋아요 테이블 추가             |
| AI 도우미     | 해당 구현 없음                        | 피키 및 회원별 대화 기록 추가                 |
| 배포          | 백엔드 Dockerfile                     | 백엔드·프론트엔드 Dockerfile, Nginx, Compose |

### 리팩토링 전후 구조

```mermaid
flowchart TD
    subgraph Legacy
        A["브라우저"] --> B["Spring MVC / Thymeleaf"]
        B --> C["MyBatis Mapper"]
        C --> D["MySQL"]
    end
    subgraph PickQ
        E["React SPA"] --> F["Spring REST API"]
        F --> G["Service / JPA Repository"]
        G --> H["MySQL"]
    end
```

기존의 핵심 거래 기능을 유지하면서 화면과 백엔드의 책임을 분리하고 SQL Mapper 기반 데이터 접근 구조를 JPA 기반으로 변경했습니다.

## 5. 시스템 아키텍처

```mermaid
flowchart TD
    A["사용자"] --> B["React / React Router"]
    B --> C["Nginx 또는 Vite Proxy"]
    C --> D["Spring Boot"]
    D --> E["Controller / Service"]
    E --> F["JPA Repository"]
    F --> G["MySQL"]
    E --> H["외부 API"]
    B <-->|STOMP / SockJS| I["WebSocket 처리"]
    I --> E
```

프론트엔드와 백엔드를 별도 애플리케이션으로 구성합니다. REST 방식 요청 및 실시간 메시지를 처리하며 외부 API를 통해 결제, 소셜 로그인, 문자 인증과 AI 기능을 연동합니다.

## 6. 역경매 및 주문 처리

```mermaid
flowchart TD
    A["구매 요청 등록"] --> B["판매자 입찰"]
    B --> C["구매자 낙찰 선택"]
    C --> D["결제 요청 및 승인"]
    D --> E["배송 정보 등록"]
    E --> F["구매확정"]
    F --> G["거래 리뷰"]
```

| 구성                          | 역할                                  |
| ----------------------------- | ------------------------------------- |
| AuctionService                | 경매 등록 및 조회와 상태 관리         |
| BidService                    | 입찰 처리                             |
| AuctionScheduler              | 경매 상태 갱신 및 패널티 처리         |
| PaymentService                | 결제 주문 정보 조회 및 Toss 승인 요청 |
| OrderService                  | 주문 조회, 배송 및 구매확정 처리      |
| ReviewService                 | 리뷰 관리 및 핵심 키워드 추출         |
| GradeService / PenaltyService | 회원 등급 및 패널티 관리              |

경매 상태 점검과 패널티 처리에는 스케줄러를 적용했습니다. 주요 거래 처리에는 트랜잭션을 사용합니다.

## 7. 데이터베이스 설계

| 영역        | 테이블                                                           |
| ----------- | ---------------------------------------------------------------- |
| 회원        | member, member_profile, member_addr, role, grade, member_penalty |
| 역경매      | auction, auction_status, item, item_category, bid, bid_status    |
| 주문        | orders, payment, delivery, review                                |
| 커뮤니티    | board, board_type, reply, board_like, reply_like                 |
| 실시간 통신 | chatroom, chatmessage, notification                              |
| AI 대화     | picky_chat_session, picky_chat_message                           |

### 거래 데이터 관계 개요

```mermaid
flowchart TD
    A["회원"] --> B["경매"]
    A --> C["입찰"]
    B --> C
    C --> D["주문 / 결제"]
    D --> E["배송"]
    D --> F["리뷰"]
```

리팩토링 버전에는 기존 스키마 대비 `board_like`, `reply_like`, `picky_chat_session`, `picky_chat_message`가 추가되었습니다.
리뷰 테이블에는 Gemini 추출 결과를 저장하는 `review_keywords` 컬럼이 포함되어 있습니다.

## 8. 실시간 채팅 및 알림

- WebSocket 연결에 SockJS를 적용하고 STOMP 메시지 브로커를 사용
- 채팅방과 메시지 정보를 MySQL에 저장
- 채팅 기록 조회, 읽음 처리 및 읽지 않은 채팅 수 조회
- 알림 목록과 읽음 및 전체 읽음 처리
- React의 ChatOverlay, NotificationDropdown, NotificationPage 및 Toast 컴포넌트 활용

## 9. AI 기능

### 리뷰 핵심 키워드 추출

```mermaid
flowchart LR
    A["리뷰 본문"] --> B["ReviewService"]
    B --> C["GeminiService"]
    C --> D["키워드 추출"]
    D --> E["review_keywords 저장"]
```

리뷰 작성 시 Gemini를 호출하여 핵심 키워드를 추출하며 기존 리뷰의 누락된 키워드를 채우는 처리도 구성했습니다.

### AI 이용 도우미 피키

- 서비스 이용 관련 질의응답
- 회원별 AI 대화 세션 생성 및 메시지 저장
- 저장된 대화 조회 및 삭제 처리
- 대화 문맥을 Gemini 요청에 포함

AI 모델을 직접 학습한 프로젝트는 아니며 외부 Gemini API를 활용한 기능입니다.

## 10. 주요 API

| Method     | Endpoint                                     | 역할               |
| ---------- | -------------------------------------------- | ------------------ |
| GET        | `/api/home`                                | 홈 데이터 조회     |
| POST       | `/members/signUp`                          | 회원가입           |
| POST       | `/members/login`                           | 로그인             |
| POST       | `/members/logout`                          | 로그아웃           |
| GET        | `/members/me`                              | 로그인 사용자 조회 |
| GET / POST | `/auctions`                                | 경매 조회 및 등록  |
| GET        | `/auctions/{auctionIdx}`                   | 경매 상세          |
| POST       | `/auctions/{auctionIdx}/bids`              | 입찰               |
| POST       | `/auctions/{auctionIdx}/bids/{bidIdx}/win` | 낙찰               |
| POST       | `/bids/{bidIdx}/cancel`                    | 입찰 취소          |
| GET        | `/api/payment/order-info`                  | 결제 주문 정보     |
| POST       | `/api/payment/confirm`                     | 결제 승인          |
| POST       | `/api/payment/ship`                        | 배송 등록          |
| POST       | `/api/payment/confirm-receipt`             | 구매확정           |
| GET        | `/chats/{chatroomIdx}/messages`            | 채팅 이력          |
| GET        | `/api/notifications`                       | 알림 목록          |
| GET        | `/boards/`                                 | 게시글 목록        |
| POST       | `/mypage/reviews/reviewWrite`              | 리뷰 작성          |
| POST       | `/picky/chat`                              | AI 대화            |
| GET        | `/picky/sessions`                          | AI 대화 세션 목록  |

## 11. 구현 과정에서 적용한 처리

| 항목             | 적용 방향                                             |
| ---------------- | ----------------------------------------------------- |
| 프론트엔드 분리  | Thymeleaf 화면을 React 컴포넌트 및 라우팅 구조로 전환 |
| 데이터 접근 변경 | MyBatis XML Mapper에서 JPA Repository로 변경          |
| 로그인 유지      | 세션 기반 인증 유지 및 BCrypt 적용                    |
| 화면 새로고침    | SPA 진입 요청과 API 호출 구분                         |
| 소셜 로그인      | Naver OAuth 이동 및 콜백 경로 프록시 처리             |
| 실시간 통신      | WebSocket 요청에 대한 프록시 설정                     |
| 데이터 확장      | 좋아요 및 AI 대화 관련 테이블 추가                    |
| 배포 구성        | 프론트엔드와 백엔드 이미지 분리                       |

## 12. 프로젝트 구조

```text
pickq/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── auction/
│   │   │   ├── bid/
│   │   │   ├── board/
│   │   │   ├── chat/
│   │   │   ├── members/
│   │   │   ├── notification/
│   │   │   ├── order/
│   │   │   ├── payment/
│   │   │   ├── picky/
│   │   │   └── review/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── Dockerfile
│   ├── nginx.conf.template
│   └── package.json
├── src/main/
│   ├── java/org/example/bbs/  # 기능별 Controller, Service, Entity, Repository
│   └── resources/
│       ├── SQL/
│       └── application.yml
├── uploads/
├── Dockerfile
├── compose.yaml
├── build.gradle
└── README.md
```

## 13. 실행 방법

Java 21, MySQL, Node.js 및 Gradle 환경이 필요합니다.

### 데이터베이스 준비

`src/main/resources/SQL/`에 스키마 및 개발용 데이터 SQL이 포함되어 있습니다.

**주의:** `all_schema.sql`은 기존 final 데이터베이스를 삭제하는 구문을 포함합니다. 기존 데이터가 있는 환경에 실행하지 않으며 신규 격리 개발 환경에서만 검토 후 사용합니다.

### 환경 설정

백엔드는 아래 환경 변수를 사용합니다. 실제 인증 정보는 저장소에 포함하지 않습니다.

| 환경 변수                                                | 설정 목적                       |
| -------------------------------------------------------- | ------------------------------- |
| DB_URL, DB_USERNAME, DB_PASSWORD                         | MySQL 접속                      |
| UPLOAD_ROOT_DIR                                          | 업로드 파일 저장 경로           |
| SOLAPI_KEY, SOLAPI_SECRET_KEY, SOLAPI_SENDER_NUMBER      | 문자 인증                       |
| NAVER_CLIENT_ID, NAVER_CLIENT_SECRET, NAVER_REDIRECT_URI | 네이버 로그인                   |
| TOSS_SECRET_KEY                                          | 결제 승인                       |
| GEMINI_API_KEY                                           | Gemini API                      |
| VITE_TOSS_CLIENT_KEY                                     | 프론트엔드 결제 클라이언트 설정 |

### 백엔드 실행

Windows:

```bash
./gradlew.bat bootRun
```

Linux / macOS:

```bash
./gradlew bootRun
```

### 프론트엔드 실행

```bash
cd frontend
npm ci
npm run dev
```

| 항목     | 주소                  |
| -------- | --------------------- |
| Backend  | http://localhost:8080 |
| Frontend | http://localhost:5173 |

Vite 프록시는 로컬 백엔드 8080 포트를 사용합니다.

### Docker 및 배포 구성

| 항목             | 구성                         |
| ---------------- | ---------------------------- |
| Backend Build    | gradle:8.11.1-jdk21          |
| Backend Runtime  | eclipse-temurin:21-jre       |
| Frontend Build   | node:22-alpine               |
| Frontend Runtime | Nginx                        |
| Compose 포트     | Backend 8080 / Frontend 3000 |
| 파일 저장 볼륨   | pickq-uploads                |

현재 Nginx 템플릿에는 Railway 전용 내부 백엔드 주소가 설정되어 있으므로 로컬 Compose 실행을 위해서는 프록시 대상과 환경 변수 전달 방식을 별도로 검증해야 합니다.
이번 문서에는 실제 배포 성공 또는 테스트 통과 수치를 기재하지 않았습니다.

## 14. 한계 및 개선 방향

- 세션 인증 및 요청별 소유권 검사와 CSRF 보호 보강
- 거래 금액 검증 및 결제 예외 상황 테스트 확대
- 로컬 개발과 Railway 배포 설정 분리 및 환경 변수 관리 개선
- 실시간 메시지 및 알림 연결 안정성 검증
- AI 응답 정확도와 리뷰 키워드 품질 평가
- 기존 운영 데이터 보존을 고려한 스키마 마이그레이션 및 자동화 테스트 확장

## 15. 개발 과정

| 단계                | 주요 작업                                          |
| ------------------- | -------------------------------------------------- |
| 기존 팀 프로젝트    | Thymeleaf, MyBatis 기반 역경매 및 거래 서비스 개발 |
| 프론트엔드 리팩토링 | React 기반 화면 및 라우팅 구성                     |
| 백엔드 리팩토링     | JPA 및 도메인별 패키지 구조 적용                   |
| 기능 확장           | 좋아요 및 AI 리뷰 분석과 피키 대화 기능            |
| 배포 구성           | Docker 이미지 분리 및 Nginx 프록시 설정            |

---

- GitHub: [PickQ](https://github.com/sojung627/pickq)
- 기존 프로젝트: [PickQ Legacy](https://github.com/sojung627/pickq-legacy)
