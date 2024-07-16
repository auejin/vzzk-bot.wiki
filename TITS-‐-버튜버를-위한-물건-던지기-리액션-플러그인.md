치지직 채팅으로 버튜버 아바타에 물건을 던질 수 있게 해주는 플러그인 입니다.

## TITS를 처음 사용해본다면?

Twitch Integrated Throwing System (TITS)는 [여기](https://remasuri3.itch.io/tits)에서 다운로드 하실 수 있습니다.

VTube Studio (2D) 아바타를 사용하신다면 [여기](https://www.youtube.com/watch?v=hWOIZqv-u50)를 클릭해 TITS 프로그램 사용법을 배워보세요.

VSeeFace (3D) 아바타를 사용하신다면 [여기](https://www.youtube.com/watch?v=qnBIvTmQBv0)를 클릭해 TITS 프로그램 사용법을 배워보세요.

## TITS를 VZZK과 처음 연결해본다면?

VZZK와 TITS를 연결한 적이 없다면, 아래 과정을 따라해보세요.

### TITS API 활성화 후 Port 번호 확인
1. TITS를 여신 후 우측 하단의 톱니바퀴를 누릅니다.
2. 하단으로 스크롤 해서 `T.I.T.S API` 영역을 찾습니다.
3. Enabled를 눌러서 `ON`으로 만듭니다.
4. Enabled 아래의 Port 번호는 기본 값 `42069`로 유지합니다.
5. VZZK에서 TITS의 [포트 번호](#포트-번호)를 위의 `Port` 값으로 입력합니다.

   <img src="https://i.imgur.com/yRLlydD.png" width="600">

### TITS의 트리거 이름 확인
1. TITS를 여신 후 상단의 `TRIGGER MANAGER` 탭을 눌러 트리거 목록을 확인합니다.
2. 트리거가 없다면 `NEW TRIGGER` 버튼을 눌러 새로 만들고, `Name`에 원하는 이름을 적어줍니다.
3. VZZK에서 던지기 반응 규칙을 정의할 때, [트리거 이름](#트리거-이름)을 방금 정한 `Name` 값으로 입력합니다.

   입력 후 `+` 버튼을 눌러야 규칙이 저장됩니다! 저장된 규칙 옆에는 삭제를 위한 `-` 버튼이 있습니다.

   <img src="https://i.imgur.com/tDnQSrR.png" width="600">

## 설정

### 포트 번호

TITS 프로그램과 통신하기 위한 포트 번호입니다.

TITS 프로그램 내에서 따로 변경하지 않으셨다면 기본 값 `42069`를 사용해주세요. 


### 던지기 반응 규칙

#### 채팅 명령어
시청자가 해당 명령어로 시작하는 채팅을 입력하게 되면 트리거를 활성화 합니다.

#### 트리거 이름
TITS 프로그램에서 정의한 트리거의 이름입니다. 대소문자를 구분해서 적어주세요.