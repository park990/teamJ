<h1 align="center">
  <img src="https://raw.githubusercontent.com/park990/teamJ/dev/front/asset/img/sakura2.png" width="38" height="38" alt="">
  보밍 (Booming)
</h1>

<p align="center">
  관심사가 같은 사람들과 모임을 열고, 처음 만난 사람과 1:1로 이야기하는 모바일 커뮤니티
</p>

<p align="center">
  <a href="https://github.com/park990/teamJ/tree/dev/front/lib">Flutter 앱</a> ·
  <a href="https://github.com/park990/teamJ/tree/dev/backend/src/main/java/com/teamj">Spring Boot 서버</a> ·
  <a href="https://github.com/park990/teamJ/blob/dev/README.md#로컬-실행">로컬 실행</a> ·
  <a href="https://github.com/park990/teamJ/blob/dev/README.md#데이터-구조">ERD</a> ·
  <a href="#개발-기록">개발 기록</a>
</p>

## 주요 화면

| 탭 | 화면에서 하는 일 |
| --- | --- |
| [home · 모임][gathering_main] | 최근에 올라온 모임을 카드로 둘러봅니다. 모임을 열 때는 활동 지역과 종류, 정원을 정합니다. |
| [wChat · 랜덤 채팅][random_chat_main] | 모임에 가입하지 않아도 매칭된 상대와 둘만의 채팅방에서 대화합니다. |
| [Bom · 자유게시판][bom_main] | 로그인 전에도 글을 읽을 수 있습니다. 로그인하면 글에 사진을 10장까지 첨부하거나 다른 사람의 글에 좋아요를 남길 수 있습니다. |

## 시스템 구성

```mermaid
flowchart LR
    App("Flutter · Riverpod")
    subgraph Server["Spring Boot"]
        Rest["로그인 · 모임 · 피드"]
        Chat["매칭 · 채팅"]
    end
    App -->|REST| Rest
    App <-->|STOMP| Chat
    Rest -->|사진| S3[("Amazon S3")]
    Rest -->|회원 · 게시글| DB[("MySQL")]
    Rest -->|리프레시 토큰| Cache[("Redis")]
    Chat -->|방 · 참여자| DB
    Chat -->|대기열| Cache
    classDef client fill:#ffe5ee,stroke:#ce789b,color:#502139
    classDef service fill:#e8f0ff,stroke:#7392c8,color:#1e3862
    classDef storage fill:#e4f5ed,stroke:#62a889,color:#143f33
    class App client
    class Rest,Chat service
    class S3,DB,Cache storage
```

앱과 서버 코드는 [`dev` 브랜치][dev]에 있습니다. Flutter 앱은 [HTTP 요청][api_client]과 [채팅 연결][websocket_client]을 분리했습니다. 카카오 로그인이 끝나면 보밍 서버가 발급한 액세스 토큰을 HTTP 요청 헤더와 STOMP `CONNECT` 헤더에 넣습니다.

[서버 인터셉터][JwtChannelInterceptor]는 연결 시 JWT를 검증하고 사용자 정보를 WebSocket 세션에 보관합니다. 이후 앱은 메시지를 보낼 때 본문만 넘기고, 서버가 세션에서 작성자를 찾아 닉네임과 전송 시각을 붙입니다.

## 모임과 채팅방의 공통 구조

[모임 만들기 화면][gathering_create_screen-L224-L256]의 예시인 **한강 러닝 크루**를 정원 6명으로 열면 첫 참가자는 방장입니다. [서버가 방을 만들면서][GatheringService-L318-L351] 개설자를 `HOST`로 등록하기 때문에 처음부터 1명이 차 있고 다섯 자리가 남습니다.

| 구분 | 한강 러닝 크루 | 1:1 랜덤 채팅 |
| --- | --- | --- |
| 방이 생기는 시점 | 개설자가 모임을 등록할 때 | 두 사람의 매칭이 성사될 때 |
| 처음 등록하는 참여자 | 방장 1명 | 매칭된 두 사람 |
| 정원 | 개설자가 정한 6명 | 2명으로 고정 |
| 홈 화면 | 최근 모임 목록에 표시 | 목록에서 제외 |

두 경우 모두 `meet_room`에 방을 한 건 만들고 `participant`에 방 번호와 회원 번호를 묶어 저장합니다. [매칭으로 만든 방][MatchService-L127-L155]에는 `RANDOM_1ON1`이라는 유형을 붙여서 모임을 조회할 때 구분합니다.

### 카드 다섯 장의 참여 인원을 한 번에 조회하기

홈의 ‘이번 주 핫한 모임’은 현재 [랜덤 채팅방을 제외한 최신 모임 5개][GatheringService-L83-L105]를 보여줍니다. 모임마다 인원을 따로 조회하면 카드가 다섯 장일 때 인원 조회만 다섯 번 필요합니다.

목록에서 방 번호를 모아 [JPQL 쿼리 한 번으로 모임별 인원을 집계합니다][ParticipantRepository-L24-L28].

```sql
SELECT p.room.roomIdx, COUNT(p)
FROM Participant p
WHERE p.room.roomIdx IN :roomIdxList
GROUP BY p.room.roomIdx
```

집계 결과는 방 번호를 키로 하는 `Map`으로 바꿔 각 카드에 붙입니다. 목록을 본 뒤 누군가가 마지막 자리를 채웠을 수 있으니 [참가 요청을 처리할 때][GatheringService-L190-L216]는 이미 참가한 회원인지 확인하고 현재 인원과 정원을 다시 비교합니다.

## 1:1 매칭부터 첫 메시지까지

매칭을 신청한 두 사람은 **같은 방 번호**와 **서로 다른 상대 번호**를 받습니다. 예를 들어 12번 회원이 기다리다가 27번 회원과 만나 42번 방에 들어가는 과정은 이렇습니다.

```mermaid
sequenceDiagram
    participant A as 회원 12
    participant S as Spring Boot
    participant R as Redis
    participant B as 회원 27
    A->>S: 매칭 신청
    S->>R: 12번 대기 등록
    S-->>A: WAITING
    B->>S: 매칭 신청
    S->>R: 대기자 조회
    R-->>S: 12번 반환
    S->>S: 조건 확인 후 방과 참여자 저장
    S-->>B: 42번 방 · 상대 12번
    S-->>A: 42번 방 · 상대 27번
    Note over A,B: 두 앱이 42번 방을 구독
    A->>S: 안녕하세요
    S-->>A: 내 말풍선 갱신
    S-->>B: 새 말풍선 표시
```

방 번호를 받기 전에는 [회원별 경로][MatchWebSocketController-L80-L110]인 `/queue/match/{userIdx}`로 결과를 받습니다. 매칭에 성공하면 [개인 구독을 해제하고][random_match_controller-L76-L100] 두 앱 모두 `/topic/room/42`를 구독합니다. 이때부터 서버는 같은 메시지를 두 사람에게 보냅니다. MySQL에는 방과 참여자 정보를 저장하고, 대화 내용은 실시간으로만 전달합니다.

### 앞에서 기다리던 사람이 조건에 맞지 않으면

[매칭 대기열][MatchQueueManager-L99-L148]은 Redis의 List에 대기 순서를 기록하고, Set으로 이미 등록한 회원인지 확인합니다. 앱에서 ‘랜덤채팅’을 누르면 서버는 성별로 나눈 대기열을 차례로 살펴보면서 양쪽 조건이 맞는 첫 사람을 찾습니다.

한 대기열에 **A, B, C, D**가 순서대로 있고 새로 온 사람과 C만 조건이 맞는다고 해 보겠습니다. C를 찾으려면 앞의 A와 B도 일단 꺼내야 합니다. 이 둘을 맨 뒤에 넣으면 먼저 기다린 사람이 D보다 뒤로 밀립니다.

[대기열을 복구하는 반복문][MatchQueueManager-L154-L180]은 B부터 넣고 그 앞에 A를 넣습니다. C가 빠진 뒤 남은 순서는 **A, B, D**입니다.

매칭을 기다리는 중에 다른 앱으로 넘어가면 [Flutter가 취소 요청을 보냅니다][random_chat_main-L34-L49]. 연결이 먼저 끊겨 취소 요청이 도착하지 않는 경우에는 [서버가 연결 종료 이벤트를 받아][WebSocketDisconnectListener-L22-L53] 대기 취소를 처리합니다.

### 내가 보낸 메시지가 내 화면에도 돌아옵니다

전송 버튼을 누르면 [앱이 임시 말풍선을 먼저 그립니다][random_chat_controller-L126-L182]. 서버가 방 전체에 메시지를 보내면 작성자도 같은 메시지를 받기 때문에, 내 화면에서는 기존 말풍선을 찾아 교체하고 상대 화면에만 새 말풍선을 추가합니다.

여기에는 아직 한 가지 문제가 남아 있습니다. [중복 검사][random_chat_controller-L52-L73]가 보낸 사람과 본문을 비교해서, 같은 사람이 `ㅋㅋ`를 두 번 보내면 두 번째 메시지까지 걸러질 수 있습니다. [서버가 매번 발급하는 메시지 ID][ChatService-L52-L81]로 수신 중복을 구분하면 두 번 보낸 말과 두 번 도착한 말을 구별할 수 있습니다.

## 개발 기록

[박재윤 (@park990)][profile]

**보밍은 제가 마지막으로 손코딩한 프로젝트입니다.** 카카오 로그인과 게시판을 만들 때 Flutter 화면과 Spring Boot API를 둘 다 맡았습니다. 아래는 두 기능을 연결하면서 고친 버그입니다.

### 앱을 다시 켜면 내가 누른 하트가 비어 있던 이유

앱을 다시 켜고 곧바로 피드를 열면 글과 사진은 잘 떴습니다. 좋아요 수도 맞았습니다. 그런데 제가 누른 하트만 비어 있었습니다.

[서버에서 글 목록을 만드는 부분][BbsService-L58-L94]을 보면 좋아요 수는 게시글에 저장된 `likeCount`를 읽습니다. 반면 내가 누른 하트인지를 나타내는 `isLiked`는 **내 회원 번호와 글 번호**로 반응 기록을 찾아야 알 수 있습니다. 회원 번호 없이 요청하면 이 값은 항상 `false`입니다.

로그인 전에도 피드가 열리기 때문에 요청을 너무 일찍 보내도 오류가 나지 않았습니다. 앱에서 `isLoggedIn` 하나만 봐서는 아직 자동 로그인을 확인 중인지, 확인을 마친 비회원인지 구분할 수 없었습니다. 그래서 [인증 상태][auth_controller-L59-L96]에 `authResolved`를 따로 뒀습니다.

| 앱을 켠 직후의 상태 | `authResolved` | `isLoggedIn` | 피드 첫 요청 |
| --- | :---: | :---: | --- |
| 기기에 저장된 로그인 정보 확인 중 | `false` | `false` | 대기 |
| 로그인 정보 없음 | `true` | `false` | 비회원으로 조회 |
| 내 계정 확인 완료 | `true` | `true` | 내가 누른 하트까지 조회 |

[#106][pr106]에서 [글 목록 컨트롤러][post_list_controller-L20-L40]가 Riverpod으로 `authResolved`를 지켜보다가 확인이 끝나면 글 10개를 불러오도록 바꿨습니다. [#108][pr108]에서는 다른 탭에 갔다가 돌아올 때 [이미 끝난 자동 로그인을 다시 실행하던 부분][bom_main-L24-L34]도 고쳤습니다.

하트를 누르는 순간에는 반대로 서버 응답을 기다리지 않습니다. [하트와 숫자를 먼저 바꾸고][post_list_controller-L74-L104], 요청에 실패하면 누르기 직전의 목록으로 되돌립니다. [서버에서는][BbsService-L98-L124] 반응 기록과 좋아요 수를 한 트랜잭션에서 갱신합니다.

## 함께 만든 기능

| 기여자 | 주요 Pull Request |
| --- | --- |
| [@park990](https://github.com/park990) | [카카오 로그인 #16][pr16] · [토큰 재발급 #37][pr37] · [피드 좋아요 #88][pr88] · [게시글 삭제 #110][pr110] |
| [@sjs0506](https://github.com/sjs0506) | [매칭 대기열 #49][pr49] · [채팅 메시지 전송 #116][pr116] · [Flutter 채팅 화면 #121][pr121] |
| [@jhg617](https://github.com/jhg617) | [모임 목록 #73][pr73] · [상세 조회와 참가 #111][pr111] · [모임 생성과 사진 업로드 #120][pr120] |

## 로컬 실행

```bash
git clone --branch dev https://github.com/park990/teamJ.git
cd teamJ
```

서버는 Java 21과 Spring Boot 3.5.7, 앱은 Flutter와 Dart `^3.10.1`을 사용합니다. MySQL 테이블을 먼저 준비한 뒤 Redis와 서버를 실행하고 `front/`에서 앱을 시작합니다.

[환경 변수와 실행 순서][setup] · [두 기기에서 채팅 확인하기][repro] · [모임 API 연결 상태][gaps]

---

보밍은 현재 개발을 중단한 프로젝트입니다. 기획했던 AI 대화 코칭은 구현하지 못했습니다.

[MIT License](LICENSE)

[gathering_main]: https://github.com/park990/teamJ/blob/dev/front/lib/screen/gathering_screen/gathering_main.dart
[random_chat_main]: https://github.com/park990/teamJ/blob/dev/front/lib/screen/random_chat_screen/random_chat_main.dart
[bom_main]: https://github.com/park990/teamJ/blob/dev/front/lib/screen/bom_screen/bom_main.dart
[dev]: https://github.com/park990/teamJ/tree/dev
[api_client]: https://github.com/park990/teamJ/blob/dev/front/lib/data/data_source/remote/api_client.dart
[websocket_client]: https://github.com/park990/teamJ/blob/dev/front/lib/data/data_source/remote/websocket_client.dart
[JwtChannelInterceptor]: https://github.com/park990/teamJ/blob/dev/backend/src/main/java/com/teamj/jwt/JwtChannelInterceptor.java
[gathering_create_screen-L224-L256]: https://github.com/park990/teamJ/blob/dev/front/lib/screen/gathering_screen/widgets/gathering_create_screen.dart#L224-L256
[GatheringService-L318-L351]: https://github.com/park990/teamJ/blob/dev/backend/src/main/java/com/teamj/service/gathering_service/GatheringService.java#L318-L351
[MatchService-L127-L155]: https://github.com/park990/teamJ/blob/dev/backend/src/main/java/com/teamj/service/match_service/MatchService.java#L127-L155
[GatheringService-L83-L105]: https://github.com/park990/teamJ/blob/dev/backend/src/main/java/com/teamj/service/gathering_service/GatheringService.java#L83-L105
[ParticipantRepository-L24-L28]: https://github.com/park990/teamJ/blob/dev/backend/src/main/java/com/teamj/repository/meet_repository/ParticipantRepository.java#L24-L28
[GatheringService-L190-L216]: https://github.com/park990/teamJ/blob/dev/backend/src/main/java/com/teamj/service/gathering_service/GatheringService.java#L190-L216
[MatchWebSocketController-L80-L110]: https://github.com/park990/teamJ/blob/dev/backend/src/main/java/com/teamj/controller/randomChat_control/MatchWebSocketController.java#L80-L110
[random_match_controller-L76-L100]: https://github.com/park990/teamJ/blob/dev/front/lib/screen/random_chat_screen/controller/random_match_controller.dart#L76-L100
[MatchQueueManager-L99-L148]: https://github.com/park990/teamJ/blob/dev/backend/src/main/java/com/teamj/service/match_service/MatchQueueManager.java#L99-L148
[MatchQueueManager-L154-L180]: https://github.com/park990/teamJ/blob/dev/backend/src/main/java/com/teamj/service/match_service/MatchQueueManager.java#L154-L180
[random_chat_main-L34-L49]: https://github.com/park990/teamJ/blob/dev/front/lib/screen/random_chat_screen/random_chat_main.dart#L34-L49
[WebSocketDisconnectListener-L22-L53]: https://github.com/park990/teamJ/blob/dev/backend/src/main/java/com/teamj/config/WebSocketDisconnectListener.java#L22-L53
[random_chat_controller-L126-L182]: https://github.com/park990/teamJ/blob/dev/front/lib/screen/random_chat_screen/controller/random_chat_controller.dart#L126-L182
[random_chat_controller-L52-L73]: https://github.com/park990/teamJ/blob/dev/front/lib/screen/random_chat_screen/controller/random_chat_controller.dart#L52-L73
[ChatService-L52-L81]: https://github.com/park990/teamJ/blob/dev/backend/src/main/java/com/teamj/service/chat_service/ChatService.java#L52-L81
[profile]: https://github.com/park990/teamJ/commits/dev/?author=park990
[BbsService-L58-L94]: https://github.com/park990/teamJ/blob/dev/backend/src/main/java/com/teamj/service/bbs_service/BbsService.java#L58-L94
[auth_controller-L59-L96]: https://github.com/park990/teamJ/blob/dev/front/lib/screen/myPage_screen/login/controller/auth_controller.dart#L59-L96
[pr106]: https://github.com/park990/teamJ/pull/106
[post_list_controller-L20-L40]: https://github.com/park990/teamJ/blob/dev/front/lib/screen/bom_screen/controller/post_list_controller.dart#L20-L40
[pr108]: https://github.com/park990/teamJ/pull/108
[bom_main-L24-L34]: https://github.com/park990/teamJ/blob/dev/front/lib/screen/bom_screen/bom_main.dart#L24-L34
[post_list_controller-L74-L104]: https://github.com/park990/teamJ/blob/dev/front/lib/screen/bom_screen/controller/post_list_controller.dart#L74-L104
[BbsService-L98-L124]: https://github.com/park990/teamJ/blob/dev/backend/src/main/java/com/teamj/service/bbs_service/BbsService.java#L98-L124
[pr16]: https://github.com/park990/teamJ/pull/16
[pr37]: https://github.com/park990/teamJ/pull/37
[pr88]: https://github.com/park990/teamJ/pull/88
[pr110]: https://github.com/park990/teamJ/pull/110
[pr49]: https://github.com/park990/teamJ/pull/49
[pr116]: https://github.com/park990/teamJ/pull/116
[pr121]: https://github.com/park990/teamJ/pull/121
[pr73]: https://github.com/park990/teamJ/pull/73
[pr111]: https://github.com/park990/teamJ/pull/111
[pr120]: https://github.com/park990/teamJ/pull/120
[setup]: https://github.com/park990/teamJ/blob/dev/README.md#로컬-실행
[repro]: https://github.com/park990/teamJ/blob/dev/README.md#두-기기에서-채팅-확인하기
[gaps]: https://github.com/park990/teamJ/blob/dev/README.md#모임-api-연결-상태
