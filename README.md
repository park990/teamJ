# <img src="https://raw.githubusercontent.com/park990/teamJ/dev/front/asset/img/sakura2.png" width="32" height="32" alt=""> 보밍 (Booming)

모임을 열고, 처음 만난 사람과 1:1로 대화하는 모바일 커뮤니티입니다. 앱은 Flutter와 Riverpod으로, 서버는 Spring Boot로 만들었습니다.

[앱 코드](https://github.com/park990/teamJ/tree/dev/front/lib) · [서버 코드](https://github.com/park990/teamJ/tree/dev/backend/src/main/java/com/teamj) · [로컬 실행](https://github.com/park990/teamJ/blob/dev/README.md#로컬-실행) · [박재윤의 커밋](https://github.com/park990/teamJ/commits/dev/?author=park990)

- **home**에서 이번 주 인기 모임을 둘러봅니다. ‘한강 러닝 크루’ 같은 모임을 직접 열 때는 지역과 정원을 정합니다.
- **wChat**은 모임에 가입하지 않아도 쓸 수 있는 1:1 랜덤 채팅입니다.
- **Bom**은 글 하나에 사진을 10장까지 올릴 수 있는 자유게시판입니다. 로그인 없이도 글을 읽을 수 있습니다.

## 개발 기록

### 좋아요 수는 맞는데 하트가 비어 있을 때

[글 목록을 내려줄 때](https://github.com/park990/teamJ/blob/dev/backend/src/main/java/com/teamj/service/bbs_service/BbsService.java#L68-L76) 서버는 누구에게나 좋아요 수를 보내지만, 내가 하트를 눌렀는지는 로그인한 경우에만 확인합니다.

앱을 막 켜면 자동 로그인을 확인하는 동안에도 `isLoggedIn`은 `false`입니다. 그 사이에 비회원으로 글을 불러오면 어제 좋아요를 누른 글에도 빈 하트가 뜹니다.

로그인 여부와 확인이 끝났는지를 구분하려고 `authResolved`를 따로 뒀습니다. [첫 페이지 10건](https://github.com/park990/teamJ/blob/dev/front/lib/screen/bom_screen/controller/post_list_controller.dart#L20-L40)은 확인이 끝난 뒤에 불러옵니다. 탭을 옮겼다가 돌아오면 이미 확인한 세션을 그대로 씁니다.

[첫 조회 시점 변경 #106](https://github.com/park990/teamJ/pull/106) · [피드 탭 재진입 #108](https://github.com/park990/teamJ/pull/108)

### 매칭을 기다리다 앱을 나가면

매칭 도중에 다른 앱으로 넘어가면 [보밍이 매칭 취소 요청을 보냅니다](https://github.com/park990/teamJ/blob/dev/front/lib/screen/random_chat_screen/random_chat_main.dart#L34-L49). 그런데 연결이 먼저 끊기면 이 요청이 서버에 도착하지 않습니다. 그래서 서버에서도 [WebSocket 연결 종료를 감지해](https://github.com/park990/teamJ/blob/dev/backend/src/main/java/com/teamj/config/WebSocketDisconnectListener.java#L22-L53) 해당 사용자를 Redis 대기열에서 빼도록 했습니다.

---

현재는 개발을 중단했습니다. 기획했던 AI 대화 코칭은 이 버전에 포함되지 않았습니다.

[개발 브랜치](https://github.com/park990/teamJ/tree/dev) · [MIT License](LICENSE)
