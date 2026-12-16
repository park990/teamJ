# <img src="https://raw.githubusercontent.com/park990/teamJ/dev/front/asset/img/sakura2.png" width="32" height="32" alt=""> 보밍 (Booming)

[프로젝트 소개](https://github.com/park990/teamJ#readme) · [Flutter 앱](front/lib) · [Spring Boot 서버](backend/src/main/java/com/teamj)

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

기본 포트는 `8080`입니다. 테스트는 같은 환경에서 `gradle test`로 실행합니다.

### Flutter 앱

[pubspec.yaml](front/pubspec.yaml)의 Dart 버전 조건은 `^3.10.1`입니다. Flutter SDK에 포함된 Dart 버전을 확인한 뒤 `front/.env`를 만듭니다. 아래는 Android 에뮬레이터 기준입니다.

```dotenv
API_URL=http://10.0.2.2:8080
WEBSOCKET_URL=http://10.0.2.2:8080
KAKAO_NATIVE_APP_KEY=
```

[채팅 클라이언트](front/lib/data/data_source/remote/websocket_client.dart#L102)는 SockJS로 연결하면서 `/ws`를 붙입니다. `WEBSOCKET_URL`에도 `http://`로 시작하는 서버 주소만 적습니다. 실기기에서는 `10.0.2.2`를 개발 PC의 IP로 바꿉니다. 카카오 로그인에는 [네이티브 앱 키](front/lib/config/init_setting.dart)가 필요합니다.

새 터미널을 열고 저장소 루트에서 실행합니다.

```bash
cd front
flutter pub get
flutter run
```

## 로그인과 랜덤 채팅

카카오로 로그인하면 앱은 [기기 보안 저장소](front/lib/data/data_source/local/wazzup_token_storage.dart)에 액세스 토큰과 리프레시 토큰을 보관합니다. 토큰을 재발급할 때 [서버](backend/src/main/java/com/teamj/service/myPage_service/oauth_service/AuthService.java)는 앱이 보낸 리프레시 토큰을 Redis에 저장한 값과 대조합니다.

### 두 기기에서 채팅 확인하기

다른 대기자가 없는 환경에서 두 기기에 서로 다른 계정으로 로그인합니다. 양쪽에서 **wChat → 랜덤채팅 시작! → 랜덤채팅**을 차례로 누릅니다. 두 화면 상단의 `Room` 번호가 같으면 한쪽에서 메시지를 보내 보세요. 보낸 쪽과 받은 쪽에 말풍선이 하나씩 떠야 합니다.

[서버](backend/src/main/java/com/teamj/jwt/JwtChannelInterceptor.java)는 STOMP 연결 시 JWT를 검증합니다. 매칭 결과는 개인별로 받고, 두 앱이 같은 방 번호를 받으면 그 방의 메시지를 구독합니다.

| 동작 | 전송 경로 | 구독 경로 |
| --- | --- | --- |
| [매칭 신청·취소](front/lib/data/repository/random_match_repository.dart) | `/app/match/enter`, `/app/match/cancel` | `/queue/match/{userIdx}` |
| [채팅](front/lib/data/repository/chat_repository.dart) | `/app/chat/{roomIdx}/send` | `/topic/room/{roomIdx}` |

[매칭 서비스](backend/src/main/java/com/teamj/service/match_service/MatchService.java)가 MySQL에 채팅방과 두 참여자를 저장합니다. [채팅 서비스](backend/src/main/java/com/teamj/service/chat_service/ChatService.java)는 텍스트를 실시간으로 전달하며 대화 내역은 저장하지 않습니다.

### 같은 말을 두 번 보낼 때

전송을 누르면 임시 말풍선이 먼저 뜹니다. 서버에서 내 메시지를 돌려받으면 앱이 이 말풍선을 교체합니다. 현재 [중복 검사](front/lib/screen/random_chat_screen/controller/random_chat_controller.dart#L52-L73)는 보낸 사람과 본문을 비교합니다. 같은 사람이 한 방에서 `ㅋㅋ`를 두 번 보내면 두 번째 메시지까지 중복으로 걸러질 수 있습니다.

## 모임과 피드

모임의 정원은 [앱에서 최소 2명](front/lib/screen/gathering_screen/widgets/gathering_create_screen.dart#L123-L138)으로 제한합니다. [참여 요청](backend/src/main/java/com/teamj/service/gathering_service/GatheringService.java#L193-L216)이 들어오면 서버가 현재 인원과 정원을 다시 비교합니다.

[글 목록](front/lib/screen/bom_screen/controller/post_list_controller.dart#L20-L55)은 자동 로그인 확인이 끝난 뒤 10개씩 가져옵니다. 마지막 페이지에 도달했거나 이미 글을 불러오는 중이면 추가 요청을 보내지 않습니다.

[좋아요](front/lib/screen/bom_screen/controller/post_list_controller.dart#L74-L104)를 누르면 하트와 숫자가 먼저 바뀝니다. 요청이 실패하면 누르기 직전의 목록으로 되돌립니다. [서버](backend/src/main/java/com/teamj/service/bbs_service/BbsService.java#L98-L124)는 누가 어떤 글에 좋아요를 눌렀는지와 전체 개수를 한 트랜잭션에서 갱신합니다.

[MIT License](LICENSE)
