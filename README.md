# Booming (보밍)

**모임을 찾고, 조건이 맞는 상대와 1:1 대화를 시작하는 모바일 커뮤니티입니다.**

[개발 브랜치](https://github.com/park990/teamJ/tree/dev) · [Spring Boot 서버](https://github.com/park990/teamJ/tree/dev/backend) · [Flutter 앱](https://github.com/park990/teamJ/tree/dev/front) · [박재윤의 작업 브랜치](https://github.com/park990/teamJ/tree/jaeyoon)

보밍은 낯선 사람과의 대화를 돕는 AI 코칭을 목표로 기획했고, 현재는 개발을 중단했습니다. 아래는 공개 코드에서 확인할 수 있는 매칭과 채팅, 커뮤니티 기능입니다.

> **개발 브랜치 `dev`** · 서버는 `backend/`, 앱은 `front/`에 있습니다. `flutter_front/`는 초기 버전입니다.

## 주요 기능

| 기능 | 사용자가 할 수 있는 일 | 구현 코드 |
| --- | --- | --- |
| 1:1 채팅 | 두 사람의 조건이 맞으면 채팅방을 만들어 바로 대화를 시작합니다. | [매칭 큐][queue] · [메시지 처리][chat-ui] |
| 모임 | 인기 모임과 새 모임을 둘러보고, 상세 정보를 확인한 뒤 참여하거나 직접 모임을 엽니다. | [모임 서비스][gathering] · [모임 화면][meet-ui] |
| 커뮤니티 | 사진과 글을 올리고 다른 게시글에 댓글이나 좋아요를 남깁니다. | [게시글][post] · [댓글][comment] |
| 로그인 | 카카오로 로그인합니다. 앱은 기기의 보안 저장소에 토큰을 보관합니다. | [토큰 재발급][auth] · [기기 내 저장][storage] |

인증에는 Spring Security와 JWT를 사용합니다. 서버는 토큰을 재발급할 때 앱에서 받은 리프레시 토큰을 Redis에 저장한 값과 대조합니다.

## 매칭부터 첫 메시지까지

아래는 A가 대기 중일 때 B가 매칭을 신청한 예입니다. 서버는 매칭 결과를 각 사용자에게 따로 보내고, 이후 메시지는 두 사람이 함께 구독한 채팅방으로 보냅니다.

```mermaid
sequenceDiagram
    participant A as 사용자 A
    participant S as Spring Boot
    participant R as Redis
    participant B as 사용자 B
    A->>S: 매칭 신청
    S->>R: 상대가 없으면 A를 대기열에 등록
    B->>S: 매칭 신청
    S->>R: 대기 중인 후보 요청
    R-->>S: 대기 중인 A 반환
    S->>S: 두 사람의 조건이 맞는지 확인
    S->>S: MySQL에 채팅방과 참여자 두 명 저장
    S-->>A: 매칭 결과와 방 번호
    S-->>B: 매칭 결과와 방 번호
    Note over A,B: 두 앱이 같은 방의 메시지를 구독
    A->>A: 임시 말풍선 표시
    A->>S: 첫 메시지 전송
    S-->>A: 메시지 전달
    S-->>B: 같은 메시지 전달
    A->>A: 서버 응답으로 말풍선 갱신
```

- **웹소켓 인증** · [JWT 인터셉터][jwt]가 STOMP `CONNECT`에서 토큰을 검증하고 사용자 정보를 세션에 보관합니다. 이후 `SUBSCRIBE`와 `SEND`에서도 같은 사용자를 식별합니다.
- **상대 찾기** · [매칭 큐][queue]는 Redis의 List로 대기 순서를 관리하고 Set으로 중복 대기를 확인합니다. 서로의 조건이 맞으면 [매칭 서비스][match]가 방을 만들고 두 사람을 참여자로 등록합니다.
- **전송 상태 표시** · [Flutter 컨트롤러][chat-ui]는 전송 즉시 임시 말풍선을 표시합니다. 서버에서 메시지가 돌아오면 임시 항목을 교체하고, 전송 중 오류가 발생하면 실패로 표시합니다.

<details>
<summary><strong>STOMP 전송·구독 경로 보기</strong></summary>

[WebSocket 설정][ws]의 연결 지점은 `/ws`입니다. Flutter는 SockJS로 연결합니다.

| 동작 | 앱에서 서버로 전송 | 앱에서 구독 |
| --- | --- | --- |
| [매칭 신청·취소][matching-ctl] | `/app/match/enter` · `/app/match/cancel` | `/queue/match/{userIdx}` |
| [메시지 전송][chat-ctl] | `/app/chat/{roomIdx}/send` | `/topic/room/{roomIdx}` |

[채팅 서비스][chat]는 텍스트 메시지에 UUID와 전송 시각을 붙여 전달합니다. 현재 이 경로에서는 대화 내역을 데이터베이스에 저장하지 않습니다.

</details>

## 로컬 실행

[서버][gradle]는 Java 21과 Spring Boot 3.5.7을 사용합니다. [모바일 앱][pub]에는 Dart `^3.10.1`을 지원하는 Flutter SDK가 필요하며, 상태 관리는 Riverpod 2.x를 사용합니다.

```bash
git clone --branch dev --single-branch https://github.com/park990/teamJ.git
cd teamJ
```

**먼저 MySQL 스키마를 준비하세요.** [서버 설정][yml]의 `ddl-auto`가 `none`이어서 빈 데이터베이스에 테이블이 자동으로 생기지 않습니다. [엔티티][entity]에 맞는 테이블이 필요합니다. [Docker Compose][compose]는 Redis만 실행합니다.

<details>
<summary><strong>1. 서버 환경 변수와 실행 명령</strong></summary>

서버를 실행할 셸이나 IDE에 아래 변수를 설정합니다. 키와 비밀번호는 저장소에 커밋하지 않습니다.

| 변수 | 용도 |
| --- | --- |
| `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` | MySQL JDBC URL과 접속 계정 |
| `REDIS_HOST`, `REDIS_PORT` | 로컬에서 Compose를 사용할 경우 `localhost`, `6379` |
| `JWT_SECRET_KEY` | HS256 서명용 난수 키를 Base64로 인코딩한 값 |
| `AWS_ACCESS_KEY`, `AWS_SECRET_KEY` | 이미지 업로드용 AWS 자격 증명. S3 버킷과 리전 설정도 사용하는 환경에 맞춥니다. |

[Gradle Wrapper 폴더][wrapper]에 `gradle-wrapper.jar`가 없어 로컬에 설치한 Gradle을 사용합니다. 저장소의 Wrapper 설정 버전은 `9.2.1`입니다.

```bash
cd backend
docker compose up -d redis
gradle bootRun
```

서버의 기본 포트는 `8080`입니다. 이미 Redis를 실행 중이라면 Compose 단계는 생략합니다.

</details>

<details>
<summary><strong>2. Flutter 앱 설정과 실행 명령</strong></summary>

`front/.env`를 만듭니다. 아래는 Android 에뮬레이터에서 개발 컴퓨터의 서버로 연결하는 예시입니다.

```dotenv
API_URL=http://10.0.2.2:8080
WEBSOCKET_URL=http://10.0.2.2:8080
KAKAO_NATIVE_APP_KEY=
```

[API 클라이언트][api]와 [WebSocket 클라이언트][socket]가 경로를 붙이므로 주소 끝에 `/api`나 `/ws`를 추가하지 않습니다. 실기기에서는 `10.0.2.2` 대신 개발 컴퓨터의 네트워크 주소를 사용합니다. 카카오 로그인을 사용하려면 [앱 초기화 코드][init]가 읽는 네이티브 앱 키를 입력합니다.

새 터미널을 열고 저장소 루트에서 실행합니다.

```bash
cd front
flutter pub get
flutter run
```

</details>

## 두 기기로 매칭 확인하기

1. 두 기기에서 서로 다른 계정으로 로그인한 뒤 한쪽에서 매칭을 신청합니다.
2. 다른 쪽에서 조건이 맞는 상대를 찾습니다. 두 앱이 같은 방 번호를 받는지 확인합니다.
3. 한쪽에서 메시지를 보냅니다. 보낸 쪽에는 말풍선이 하나만 남고 상대 쪽에는 같은 내용이 한 번 표시되어야 합니다.

## 개발 가이드

- Flutter 화면에서는 Riverpod 2.x를 사용합니다. 화면과 컨트롤러를 분리하고, 데이터 요청은 Repository와 Data Source에서 처리합니다. [매칭 요청](https://github.com/park990/teamJ/blob/dev/front/lib/data/repository/random_match_repository.dart)과 [메시지 송수신](https://github.com/park990/teamJ/blob/dev/front/lib/data/repository/chat_repository.dart) 구현을 참고하세요.
- 서버는 Controller에서 요청을 받고, Service에서 업무 규칙과 트랜잭션을 처리하며, Repository에서 데이터를 읽고 씁니다. 테스트는 서버 환경을 설정한 뒤 `backend/`에서 `gradle test`로 실행합니다.
- 코드를 변경할 때는 별도 브랜치에서 작업한 뒤 Pull Request에 변경 내용과 확인 방법을 적습니다.

## 라이선스

[MIT License](https://github.com/park990/teamJ/blob/main/LICENSE)

[queue]: https://github.com/park990/teamJ/blob/dev/backend/src/main/java/com/teamj/service/match_service/MatchQueueManager.java
[match]: https://github.com/park990/teamJ/blob/dev/backend/src/main/java/com/teamj/service/match_service/MatchService.java
[chat-ui]: https://github.com/park990/teamJ/blob/dev/front/lib/screen/random_chat_screen/controller/random_chat_controller.dart
[gathering]: https://github.com/park990/teamJ/blob/dev/backend/src/main/java/com/teamj/service/gathering_service/GatheringService.java
[meet-ui]: https://github.com/park990/teamJ/tree/dev/front/lib/screen/gathering_screen
[post]: https://github.com/park990/teamJ/blob/dev/backend/src/main/java/com/teamj/service/bbs_service/BbsService.java
[comment]: https://github.com/park990/teamJ/blob/dev/backend/src/main/java/com/teamj/service/bbs_service/CommentsService.java
[auth]: https://github.com/park990/teamJ/blob/dev/backend/src/main/java/com/teamj/service/myPage_service/oauth_service/AuthService.java
[storage]: https://github.com/park990/teamJ/blob/dev/front/lib/data/data_source/local/wazzup_token_storage.dart
[jwt]: https://github.com/park990/teamJ/blob/dev/backend/src/main/java/com/teamj/jwt/JwtChannelInterceptor.java
[ws]: https://github.com/park990/teamJ/blob/dev/backend/src/main/java/com/teamj/config/WebSocketConfig.java
[matching-ctl]: https://github.com/park990/teamJ/blob/dev/backend/src/main/java/com/teamj/controller/randomChat_control/MatchWebSocketController.java
[chat-ctl]: https://github.com/park990/teamJ/blob/dev/backend/src/main/java/com/teamj/controller/randomChat_control/ChatWebSocketController.java
[chat]: https://github.com/park990/teamJ/blob/dev/backend/src/main/java/com/teamj/service/chat_service/ChatService.java
[gradle]: https://github.com/park990/teamJ/blob/dev/backend/build.gradle
[pub]: https://github.com/park990/teamJ/blob/dev/front/pubspec.yaml
[yml]: https://github.com/park990/teamJ/blob/dev/backend/src/main/resources/application.yml
[entity]: https://github.com/park990/teamJ/tree/dev/backend/src/main/java/com/teamj/entity
[compose]: https://github.com/park990/teamJ/blob/dev/backend/docker-compose.yml
[wrapper]: https://github.com/park990/teamJ/tree/dev/backend/gradle/wrapper
[api]: https://github.com/park990/teamJ/blob/dev/front/lib/data/data_source/remote/api_client.dart
[socket]: https://github.com/park990/teamJ/blob/dev/front/lib/data/data_source/remote/websocket_client.dart
[init]: https://github.com/park990/teamJ/blob/dev/front/lib/config/init_setting.dart
