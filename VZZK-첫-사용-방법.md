## 첫 사용 방법

1. 왼쪽 VZZK 탭에서 '연결하기'를 누릅니다.
2. 오른쪽 상단에 있는 회색 토글 버튼을 누릅니다. 이 버튼은 '모두 연결하기' 버튼입니다.

    - 윈도우, 크롬 브라우저가 설치되어 있는 맥 또는 리눅스
      1. '치지직 로그인 실패' 팝업이 뜬다면, '확인' 버튼을 눌러 로그인을 시작합니다.
      2. 네이버 로그인 팝업창에서 본인의 계정으로 로그인합니다. 로그인 성공 시 팝업은 자동으로 닫힙니다.
      3. '치지직 로그인 성공' 팝업이 뜬다면 '확인' 버튼을 누릅니다.
      4. 위에서 눌렀던 VZZK 탭의 회색 토글 버튼을 다시 누릅니다.

    - 크롬 브라우저가 없는 맥 또는 리눅스
      1. '치지직 로그인 실패' 팝업이 뜬다면, '확인' 버튼을 눌러 쿠키 값 설정으로 이동합니다.
      3. 아래의 [치지직 쿠키 수동 입력](#치지직-쿠키-수동-입력) 문단을 참고하여 `NID_AUT`랑 `NID_SES` 값을 입력합니다.
      4. 위에서 눌렀던 VZZK 탭의 회색 토글 버튼을 다시 누릅니다.

3. 이제 방송 준비가 완료되었습니다! 🎉

## VZZK 간단 사용 방법

* 프로그램을 켜게 되면 VZZK은 사용자의 쿠키값(`NID_SES`, `NID_AUT`)을 확인합니다.
* 쿠키값이 비어있지 않으면 VZZK은 활성화 된 플러그인을 모두 연결합니다.
* 방송에서 사용하지 않는 플러그인은 `플러그인 사용` 토글을 눌러서 비활성화 할 수 있습니다.
* 쿠키값이 비어있다면 VZZK은 네이버 로그인 팝업을 보여줍니다. 로그인하여 쿠키값을 채워주세요.

## VZZK 화면 구성

### VZZK 영역

방송 중에 사용할 수 있는 영역입니다.

* **연결하기**
  * 플러그인의 연결 상태를 확인할 수 있습니다.
* **방송 도우미**
  * 방송을 진행하는 도중에 사용할 수 있는 도구입니다.
  * 현재 [투표](https://github.com/auejin/vzzk-bot/wiki/%ED%88%AC%ED%91%9C), [룰렛](https://github.com/auejin/vzzk-bot/wiki/%EB%A3%B0%EB%A0%9B), [시청자 추첨](https://github.com/auejin/vzzk-bot/wiki/%EC%8B%9C%EC%B2%AD%EC%9E%90-%EC%B6%94%EC%B2%A8) 기능을 제공합니다.
* [**SR봇**](https://github.com/auejin/vzzk-bot/wiki/SR%EB%B4%87-%E2%80%90-%EB%B0%A9%EC%86%A1-%EC%9D%8C%EC%95%85-%EC%B6%94%EC%B2%9C-%ED%94%8C%EB%9F%AC%EA%B7%B8%EC%9D%B8)
  * SR봇 플러그인이 활성화 된 경우 사용할 수 있습니다.
  * 방송 음악을 실시간으로 제어하고, 대기열을 관리할 수 있습니다.

### 설정 영역

방송하지 않을 때에 사용하는 영역입니다. 모든 플러그인의 설정을 제어할 수 있습니다.

* **치지직**
  * 치지직 계정에 로그인하기 위해 필요한 정보를 입력받는 곳 입니다.
* [**SR 봇**](https://github.com/auejin/vzzk-bot/wiki/SR%EB%B4%87-%E2%80%90-%EB%B0%A9%EC%86%A1-%EC%9D%8C%EC%95%85-%EC%B6%94%EC%B2%9C-%ED%94%8C%EB%9F%AC%EA%B7%B8%EC%9D%B8)
  * 시청자가 방송 배경 음악을 제어할 수 있게 해주는 플러그인 입니다.
* [**자동 응답 봇**](https://github.com/auejin/vzzk-bot/wiki/%EC%9E%90%EB%8F%99-%EC%9D%91%EB%8B%B5-%EB%B4%87-%E2%80%90-%EB%AA%85%EB%A0%B9%EC%96%B4-%EA%B8%B0%EB%B0%98%EC%9D%98-%EC%9E%90%EB%8F%99-%EC%9E%85%EB%A0%A5-%EC%B1%97%EB%B4%87)
  * 시청자의 명령어, 키워드에 따라 자동으로 답변을 해주는 플러그인 입니다.
* [**채팅 읽기 봇** (TTS)](https://github.com/auejin/vzzk-bot/wiki/%EC%B1%84%ED%8C%85-%EC%9D%BD%EA%B8%B0-%EB%B4%87-%E2%80%90-%EC%B9%98%EC%A7%80%EC%A7%81-%EC%B1%84%ED%8C%85%EC%9D%84-%EC%9D%BD%EC%96%B4%EC%A3%BC%EB%8A%94-TTS-%EB%B4%87)
  * 시청자의 채팅 내용을 스트리머가 듣기 편하게 바꿔서 읽어주는 플러그인 입니다.
* [**룰렛 봇**](https://github.com/auejin/vzzk-bot/wiki/%EB%A3%B0%EB%A0%9B)
  * 시청자가 채팅이나 도네이션으로 스트리머가 사전에 만들어둔 룰렛을 돌릴 수 있는 플러그인 입니다.
* [**Twitch Integrated Throwing System** (TITS)](https://github.com/auejin/vzzk-bot/wiki/TITS-%E2%80%90-%EB%B2%84%ED%8A%9C%EB%B2%84%EB%A5%BC-%EC%9C%84%ED%95%9C-%EB%AC%BC%EA%B1%B4-%EB%8D%98%EC%A7%80%EA%B8%B0-%EB%A6%AC%EC%95%A1%EC%85%98-%ED%94%8C%EB%9F%AC%EA%B7%B8%EC%9D%B8)
  * 시청자가 채팅으로 VTube Studio (2D), VSeeFace (3D) 버튜버 아바타에 물건을 던질 수 있게 해주는 플러그인 입니다.


## 치지직 쿠키 자동 입력

쿠키 값은 유효기간이 있습니다. 유효기간이 지나면 치지직 채팅방과 연결할 수 없게 됩니다.

쿠키 값을 비워둔 후 연결을 시도하면, 네이버 로그인을 다시 할 수 있게 됩니다.

1. 왼쪽 설정 탭에서 '치지직'을 누르고, `NID_AUT`와 `NID_SES`값이 채워져있다면 비워둡니다.
2. 왼쪽 VZZK 탭에서 '연결하기' 누르고, 오른쪽 상단에 있는 회색 토글 버튼을 눌러 연결을 시도합니다.
3. 네이버로 로그인하면 `NID_AUT`와 `NID_SES`값이 자동으로 채워집니다.

## 치지직 쿠키 수동 입력

1. [여기 링크](https://nid.naver.com/nidlogin.login?svctype=262144&url=https%3A%2F%2Fchzzk.naver.com%2F328e7f44058c9ed319417ed930079985)를 눌러 로그인 하기

2. 로그인 성공 후 브라우져의 개발자 도구 열기
    - **Arc**: Option + Cmd + S 또는 F12 누르기
    - **Safari**: [여기 링크](https://support.apple.com/ko-kr/guide/safari/sfri20948/mac) 참고
    - **Firefox**: [Firefox Developer Edition](https://www.mozilla.org/ko/firefox/developer/) 설치 후 Option + Cmd + S 또는 F12 누르기

3. `https://chzzk.naver.com`의 쿠키 값을 확인하기
    - **Arc**: '애플리케이션(Application)' 탭 선택, 왼쪽에서 '쿠키(Cookie)' 더블클릭하고 `https://chzzk.naver.com` 선택
    - **Safari** 또는 **Firefox**: '저장소(Storage)' 탭 선택, 왼쪽에서 `Cookies - chzzk.naver.com` 선택

5. `NID_AUT`랑 `NID_SES` 값 복사하기