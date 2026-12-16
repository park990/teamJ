# <img src="https://raw.githubusercontent.com/park990/teamJ/dev/front/asset/img/sakura2.png" width="32" height="32" alt=""> 보밍 (Booming)

[프로젝트 소개](https://github.com/park990/teamJ#readme) · [Flutter 앱](front/lib) · [Spring Boot 서버](backend/src/main/java/com/teamj) · [데이터 구조](#데이터-구조) · [채팅 확인](#두-기기에서-채팅-확인하기)

Flutter 앱은 `front/`에서 실행합니다. 화면 상태는 Riverpod 2.x로 관리합니다. `flutter_front/`는 초기에 쓰던 프로젝트입니다.

## 로컬 실행

```bash
git clone --branch dev https://github.com/park990/teamJ.git
cd teamJ
```

### 서버

[Spring Boot 3.5.7](backend/build.gradle)과 JDK 21을 씁니다. [Gradle 설정](backend/gradle/wrapper/gradle-wrapper.properties)에 적힌 버전은 9.2.1입니다. 저장소에 `gradle-wrapper.jar`가 없어서 아래 명령은 로컬에 설치한 Gradle로 실행합니다.

**MySQL 테이블을 먼저 준비해야 합니다.** [서버 설정](backend/src/main/resources/application.yml)에서 `ddl-auto`를 `none`으로 뒀고, 저장소에 초기화 SQL은 없습니다. 빈 DB로 시작한다면 [엔티티](backend/src/main/java/com/teamj/entity)에 맞춰 스키마를 만들어야 합니다. [Docker Compose](backend/docker-compose.yml)로는 Redis만 올라옵니다.

서버를 실행할 터미널이나 IDE에 환경 변수를 설정합니다.

| 환경 변수 | 설정값 |
| --- | --- |
| `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` | MySQL JDBC URL, 사용자 이름, 비밀번호 |
| `REDIS_HOST`, `REDIS_PORT` | 로컬 Compose 기준 `localhost`, `6379` |
| `JWT_SECRET_KEY` | HS256 서명 키를 Base64로 인코딩한 값 |
| `AWS_ACCESS_KEY`, `AWS_SECRET_KEY` | 사진 업로드에 쓸 S3 접근 키와 비밀 키 |

S3 버킷과 리전은 `application.yml`에 지정돼 있습니다. 다른 버킷을 쓴다면 두 값도 함께 바꿔 주세요.

```bash
cd backend
docker compose up -d redis
gradle bootRun
```

서버 기본 포트는 `8080`입니다. 아래 두 요청은 [로그인 없이 호출할 수 있습니다][SecurityConfig-L51-L67]. 새 터미널에서 피드와 모임 목록이 정상적으로 조회되는지 확인합니다.

```bash
curl -i 'http://localhost:8080/api/post/getList?page=0&size=10'
curl -i 'http://localhost:8080/api/gathering/hotList'
```

피드는 응답의 `data.content`에, 모임은 `data`에 목록이 들어옵니다. 서버 테스트는 같은 환경에서 `backend/`로 이동해 `gradle test`로 실행합니다.

### Flutter 앱

[pubspec.yaml](front/pubspec.yaml)의 Dart 버전 조건은 `^3.10.1`입니다. Flutter SDK에 포함된 Dart 버전을 확인한 뒤 `front/.env`를 만듭니다. 아래는 Android 에뮬레이터 기준입니다.

```dotenv
API_URL=http://10.0.2.2:8080
WEBSOCKET_URL=http://10.0.2.2:8080
KAKAO_NATIVE_APP_KEY=
```

[채팅 클라이언트](front/lib/data/data_source/remote/websocket_client.dart#L102)는 SockJS로 연결하면서 `/ws`를 붙입니다. `API_URL`과 `WEBSOCKET_URL` 모두 포트까지만 적고, 뒤에 `/api`나 `/ws`를 붙이지 않습니다. 실기기에서는 `10.0.2.2`를 개발 PC의 IP로 바꿉니다. 카카오 로그인에는 [네이티브 앱 키](front/lib/config/init_setting.dart)가 필요합니다.

새 터미널을 열고 저장소 루트에서 실행합니다.

```bash
cd front
flutter pub get
flutter run
```

## 데이터 구조

[서버 엔티티](backend/src/main/java/com/teamj/entity) 중 모임, 채팅, 피드에 쓰는 여섯 테이블의 관계입니다. 그림의 필드명은 JPA 엔티티와 복합 키 클래스에서 가져왔습니다.

```mermaid
erDiagram
    users ||--o{ participant : "참여"
    meet_room ||--o{ participant : "참여자"
    users ||..o{ bbs : "작성"
    bbs ||..o{ bbs_media : "사진 첨부"
    users ||--o{ bbs_reaction : "좋아요"
    bbs ||--o{ bbs_reaction : "반응"
    users {
        Long usersIdx PK
    }
    meet_room {
        Long roomIdx PK
        String roomType
        int max
    }
    participant {
        Long roomIdx PK, FK
        Long usersIdx PK, FK
    }
    bbs {
        Long bbsIdx PK
        Long usersIdx FK
        int likeCount
    }
    bbs_reaction {
        Long userIdx PK, FK
        Long bbsIdx PK, FK
    }
    bbs_media {
        Long mediaIdx PK
        String imageUrl
    }
```

| 기록 | JPA 복합 키 | 예시 |
| --- | --- | --- |
| 방 참여 | [ParticipantId][ParticipantId] `(roomIdx, usersIdx)` | 12번과 27번 회원이 42번 방에서 만나면 `(42, 12)`, `(42, 27)` 두 건을 저장합니다. |
| 글에 누른 좋아요 | [BbsReactionId][BbsReactionId] `(userIdx, bbsIdx)` | 12번 회원이 80번 글에 좋아요를 누르면 `(12, 80)`이 생기고 취소하면 사라집니다. |

[매칭 서비스][MatchService-L127-L155]는 방을 만들고 두 참여자를 저장합니다. [채팅 서비스][ChatService-L52-L81]는 메시지마다 UUID를 발급해 실시간으로 전달합니다. 현재 대화 내역을 저장하거나 다시 불러오는 기능은 없습니다.

## 로그인과 토큰 재발급

기존 회원이 [카카오로 로그인][AuthService-L59-L108]하면 보밍 서버가 액세스 토큰과 리프레시 토큰을 발급합니다. 앱은 [기기 보안 저장소](front/lib/data/data_source/local/wazzup_token_storage.dart)에 두 토큰을 보관합니다. 서버는 Redis에 `RT:{userIdx}` 키로 리프레시 토큰을 7일간 보관합니다.

앱을 다시 열면 [저장된 토큰으로 내 정보][Auth_repository-L10-L27]를 조회합니다. 요청에 인증 오류가 돌아오면 앱이 토큰 재발급을 시도합니다.

```mermaid
sequenceDiagram
    participant App as Flutter
    participant API as Spring Boot
    participant R as Redis
    App->>API: GET /api/auth/me
    API-->>App: 401 또는 403
    App->>API: POST /api/auth/reissue
    API->>API: 리프레시 토큰 검증
    API->>R: 회원별 토큰 조회
    R-->>API: 저장된 토큰
    alt 토큰 일치
        API->>R: 새 리프레시 토큰 저장
        API-->>App: 새 토큰 두 개
        App->>API: 새 액세스 토큰으로 원래 요청 재시도
    else 저장된 값이 없거나 불일치
        API-->>App: 401
        App->>App: 로그아웃 처리
    end
```

[HTTP 클라이언트][api_client-L230-L259]가 요청 전에 만료를 확인하면 재발급부터 시도합니다. [서버][AuthService-L126-L158]는 새 토큰을 발급할 때 Redis에 저장한 값도 교체합니다. [사진 업로드를 다시 시도할 때][api_client-L184-L222]는 같은 파일로 multipart 요청을 새로 만들어 전송합니다.

## 두 기기에서 채팅 확인하기

1. 다른 대기자가 없는 환경에서 기기 두 대에 서로 다른 계정으로 로그인합니다.
2. 첫 기기에서 **wChat → 랜덤채팅 시작! → 랜덤채팅**을 누릅니다. 매칭 대기 화면이 뜨면 두 번째 기기에서도 같은 순서로 신청합니다.
3. 양쪽 화면 상단의 `Room` 번호가 같은지 확인합니다. 한쪽에서 ‘안녕하세요’를 보내면 양쪽에 말풍선이 하나씩 보여야 합니다.
4. 대기 취소도 따로 확인할 수 있습니다. 첫 기기만 매칭을 신청한 뒤 다른 앱으로 전환합니다. 취소 처리가 끝나고 두 번째 기기에서 신청했을 때 첫 기기와 연결되지 않고 대기 상태에 남아야 합니다.

### STOMP 전송과 구독

[서버 설정][WebSocketConfig-L38-L70]에서 SockJS 연결 경로는 `/ws`입니다. [앱][websocket_client-L102-L113]은 STOMP `CONNECT` 헤더에 액세스 토큰을 넣습니다. 회원별로 매칭 결과를 받을 경로를 먼저 구독하고 나서 신청합니다.

| 순서 | 동작 | 경로 | 전송 본문 |
| --- | --- | --- | --- |
| 1 | 매칭 결과 구독 | `/queue/match/{userIdx}` | — |
| 2 | [매칭 신청][random_match_repository-L58-L80] | `/app/match/enter` | `{"genderOption":"random"}` |
| 3 | 매칭 성공 후 방 구독 | `/topic/room/{roomIdx}` | — |
| 4 | [메시지 전송][chat_repository-L84-L108] | `/app/chat/{roomIdx}/send` | `{"content":"안녕하세요"}` |

대기 중 취소는 [`/app/match/cancel`][random_match_repository-L83-L93]에 `{}`를 보냅니다. Redis는 매칭 대기열을 관리하고, 구독한 앱으로 메시지를 전달하는 일은 Spring의 내장 브로커가 맡습니다.

### 매칭 결과 예시

12번과 27번 회원이 42번 방에서 만났다면 [서버가 보내는 값][MatchData-L10-L24]은 아래와 같습니다.

```json
{
  "status": "MATCHED",
  "roomIdx": 42,
  "partnerIdx": 27
}
```

위 응답은 12번 회원이 받습니다. 27번 회원의 응답은 `partnerIdx`만 `12`로 바뀝니다. [앱에서 같은 말을 연달아 보내면][random_chat_controller-L52-L73] 작성자와 본문이 일치하는 두 번째 메시지가 중복으로 처리될 수 있습니다.

## 사진과 글 올리기

[사진 선택 화면][post_write_controller-L55-L68]에서 최대 너비를 1,024px, 이미지 품질을 60으로 설정합니다. 이미 8장을 골랐다가 4장을 더 고르면 기존 사진부터 순서대로 10장만 남습니다.

[앱][post_repository-L41-L51]은 `POST /api/post/submit`으로 본문을 `content`, 사진들을 `images`에 담아 보냅니다. [서버][BbsService-L38-L55]는 파일을 S3에 올리고 이미지 URL을 `bbs_media`에 저장해 게시글과 연결합니다.

[피드][post_list_controller-L20-L55]는 자동 로그인 확인을 마친 뒤 글을 10개씩 불러옵니다. 스크롤 도중 이미 다음 페이지를 요청했거나 마지막 페이지에 도달했으면 추가 요청을 건너뜁니다. [좋아요 요청][post_list_controller-L74-L104]에 실패하면 화면의 하트와 개수를 요청 직전 상태로 되돌립니다.

## 모임 API 연결 상태

모임 목록은 앱과 서버 모두 `/api/gathering/hotList`와 `/api/gathering/newList`를 사용합니다. 아래 세 곳은 [Flutter 쪽 요청][gathering_repository-L16-L60]과 [Spring 컨트롤러][GatheringController-L45-L84]가 서로 달라 연동할 때 확인이 필요합니다. 경로 앞의 `/api/gathering`은 생략했습니다.

| 기능 | 앱이 보내는 값 | 서버가 받는 값 |
| --- | --- | --- |
| 상세 조회 | `GET /detail?roomIdx=42` | `GET /42` |
| 참가 | `POST /join?roomIdx=42` | `POST /42/join` |
| 생성할 때 첨부한 사진 | [공통 업로드 함수][api_client-L192-L203]의 `images` | `POST /create`의 `image` |

[모임 생성 화면][gathering_create_screen-L86-L145]에서는 이름을 30자 이내, 설명을 10자 이상, 정원을 2명 이상으로 제한합니다. [참가 API][GatheringService-L190-L216]는 이미 참가한 회원이거나 정원이 찬 경우 요청을 거절합니다.

[프로젝트 소개](https://github.com/park990/teamJ#readme) · [MIT License](LICENSE)

[SecurityConfig-L51-L67]: backend/src/main/java/com/teamj/config/SecurityConfig.java#L51-L67
[ParticipantId]: backend/src/main/java/com/teamj/entity/doubleKey_entity/ParticipantId.java
[BbsReactionId]: backend/src/main/java/com/teamj/entity/doubleKey_entity/BbsReactionId.java
[MatchService-L127-L155]: backend/src/main/java/com/teamj/service/match_service/MatchService.java#L127-L155
[ChatService-L52-L81]: backend/src/main/java/com/teamj/service/chat_service/ChatService.java#L52-L81
[AuthService-L59-L108]: backend/src/main/java/com/teamj/service/myPage_service/oauth_service/AuthService.java#L59-L108
[Auth_repository-L10-L27]: front/lib/data/repository/Auth_repository.dart#L10-L27
[api_client-L230-L259]: front/lib/data/data_source/remote/api_client.dart#L230-L259
[AuthService-L126-L158]: backend/src/main/java/com/teamj/service/myPage_service/oauth_service/AuthService.java#L126-L158
[api_client-L184-L222]: front/lib/data/data_source/remote/api_client.dart#L184-L222
[WebSocketConfig-L38-L70]: backend/src/main/java/com/teamj/config/WebSocketConfig.java#L38-L70
[websocket_client-L102-L113]: front/lib/data/data_source/remote/websocket_client.dart#L102-L113
[random_match_repository-L58-L80]: front/lib/data/repository/random_match_repository.dart#L58-L80
[chat_repository-L84-L108]: front/lib/data/repository/chat_repository.dart#L84-L108
[random_match_repository-L83-L93]: front/lib/data/repository/random_match_repository.dart#L83-L93
[MatchData-L10-L24]: backend/src/main/java/com/teamj/dto/randomChat_dto/MatchData.java#L10-L24
[random_chat_controller-L52-L73]: front/lib/screen/random_chat_screen/controller/random_chat_controller.dart#L52-L73
[post_write_controller-L55-L68]: front/lib/screen/bom_screen/controller/post_write_controller.dart#L55-L68
[post_repository-L41-L51]: front/lib/data/repository/bbs/post_repository.dart#L41-L51
[BbsService-L38-L55]: backend/src/main/java/com/teamj/service/bbs_service/BbsService.java#L38-L55
[post_list_controller-L20-L55]: front/lib/screen/bom_screen/controller/post_list_controller.dart#L20-L55
[post_list_controller-L74-L104]: front/lib/screen/bom_screen/controller/post_list_controller.dart#L74-L104
[gathering_repository-L16-L60]: front/lib/data/repository/gathering_repository.dart#L16-L60
[GatheringController-L45-L84]: backend/src/main/java/com/teamj/controller/gathering_control/GatheringController.java#L45-L84
[api_client-L192-L203]: front/lib/data/data_source/remote/api_client.dart#L192-L203
[gathering_create_screen-L86-L145]: front/lib/screen/gathering_screen/widgets/gathering_create_screen.dart#L86-L145
[GatheringService-L190-L216]: backend/src/main/java/com/teamj/service/gathering_service/GatheringService.java#L190-L216
