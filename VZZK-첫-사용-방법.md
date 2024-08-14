## 첫 사용 방법

1. 왼쪽에 있는 설정 탭에서 '치지직' 클릭
2. 방송할 치지직 채널 주소 붙여넣기
3. 아래에 있는 [네이버 쿠키 얻는 법](#네이버-쿠키-얻는-법) 보고 `NID_AUT`랑 `NID_SES` 값 복사해오기
4. 왼쪽 VZZK 탭에서 '연결하기' 누르기
5. 오른쪽에 있는 회색 토글 버튼 누르면 방송 준비 끝!

## 네이버 쿠키 얻는 법

1. [네이버 로그인](https://nid.naver.com/nidlogin.login?svctype=262144&url=https%3A%2F%2Fchzzk.naver.com%2F328e7f44058c9ed319417ed930079985) 하기
2. F12 키 눌러서 개발자 도구 열기
3. Chrome의 경우 '애플리케이션(Application)' 탭 선택, Edge의 경우 '+' 버튼 누르고 '응용 프로그램' 탭 선택
4. 왼쪽에서 '쿠키(Cookie)' 더블클릭하고 `https://chzzk.naver.com` 선택
5. `NID_AUT`랑 `NID_SES` 값 복사하기

## VZZK 간단 사용 방법

* 프로그램을 켜게 되면 VZZK은 사용자의 `NID_SES`, `NID_AUT`값을 확인합니다.
* 위 두 값이 비어있지 않으면 VZZK은 활성화 된 플러그인을 모두 연결합니다.
* 방송에서 사용하지 않는 플러그인은 `플러그인 사용` 토글을 눌러서 비활성화 할 수 있습니다.
* NID_SES, NID_AUT값은 유효기간이 있습니다. 이 기간이 지나면 치지직 계정에 로그인을 할 수 없게 되며, 이를 업데이트 해달라는 팝업이 뜨게 됩니다.

## VZZK 화면 구성

### VZZK 영역

방송 중에 사용할 수 있는 영역입니다.

* 연결하기
  * 플러그인의 연결 상태를 확인할 수 있습니다.
* 방송 도우미
  * 방송을 진행하는 도중에 사용할 수 있는 도구입니다.
  * 현재 [투표](https://github.com/auejin/vzzk-bot/wiki/%ED%88%AC%ED%91%9C) 기능과 [시청자 추첨](https://github.com/auejin/vzzk-bot/wiki/%EC%8B%9C%EC%B2%AD%EC%9E%90-%EC%B6%94%EC%B2%A8) 기능을 제공합니다.
* [SR봇](https://github.com/auejin/vzzk-bot/wiki/SR%EB%B4%87-%E2%80%90-%EB%B0%A9%EC%86%A1-%EC%9D%8C%EC%95%85-%EC%B6%94%EC%B2%9C-%ED%94%8C%EB%9F%AC%EA%B7%B8%EC%9D%B8)
  * SR봇 플러그인이 활성화 된 경우 사용할 수 있습니다.
  * 방송 음악을 실시간으로 제어하고, 대기열을 관리할 수 있습니다.

### 설정 영역

방송하지 않을 때에 사용하는 영역입니다. 모든 플러그인의 설정을 제어할 수 있습니다.

* 치지직
  * 치지직 계정에 로그인하기 위해 필요한 정보를 입력받는 곳 입니다.
* [SR 봇](https://github.com/auejin/vzzk-bot/wiki/SR%EB%B4%87-%E2%80%90-%EB%B0%A9%EC%86%A1-%EC%9D%8C%EC%95%85-%EC%B6%94%EC%B2%9C-%ED%94%8C%EB%9F%AC%EA%B7%B8%EC%9D%B8)
  * 시청자가 방송 배경 음악을 제어할 수 있게 해주는 플러그인 입니다.
* [자동 응답 봇](https://github.com/auejin/vzzk-bot/wiki/%EC%9E%90%EB%8F%99-%EC%9D%91%EB%8B%B5-%EB%B4%87-%E2%80%90-%EB%AA%85%EB%A0%B9%EC%96%B4-%EA%B8%B0%EB%B0%98%EC%9D%98-%EC%9E%90%EB%8F%99-%EC%9E%85%EB%A0%A5-%EC%B1%97%EB%B4%87)
  * 시청자의 명령어, 키워드에 따라 자동으로 답변을 해주는 플러그인 입니다.
* [채팅 읽기 봇 (TTS)](https://github.com/auejin/vzzk-bot/wiki/%EC%B1%84%ED%8C%85-%EC%9D%BD%EA%B8%B0-%EB%B4%87-%E2%80%90-%EC%B9%98%EC%A7%80%EC%A7%81-%EC%B1%84%ED%8C%85%EC%9D%84-%EC%9D%BD%EC%96%B4%EC%A3%BC%EB%8A%94-TTS-%EB%B4%87)
  * 시청자의 채팅 내용을 스트리머가 듣기 편하게 바꿔서 읽어주는 플러그인 입니다.
* [Twitch Integrated Throwing System (TITS)](https://github.com/auejin/vzzk-bot/wiki/TITS-%E2%80%90-%EB%B2%84%ED%8A%9C%EB%B2%84%EB%A5%BC-%EC%9C%84%ED%95%9C-%EB%AC%BC%EA%B1%B4-%EB%8D%98%EC%A7%80%EA%B8%B0-%EB%A6%AC%EC%95%A1%EC%85%98-%ED%94%8C%EB%9F%AC%EA%B7%B8%EC%9D%B8)
  * 시청자가 채팅으로 VTube Studio (2D), VSeeFace (3D) 버튜버 아바타에 물건을 던질 수 있게 해주는 플러그인 입니다.