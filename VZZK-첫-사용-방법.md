VZZK을 처음 사용하시나요? 이 가이드를 따라하면 5분 안에 방송 준비를 완료할 수 있어요! 🎉

## 1단계: 네이버 로그인하기

1. VZZK을 실행합니다.
2. **네이버 로그인** 버튼을 클릭합니다.
3. 브라우저에서 **방송용 네이버 계정**으로 로그인합니다.
4. 로그인 성공 시 VZZK에서 '로그인 성공' 메시지가 표시됩니다.

> [!TIP]
> 로그인한 네이버 계정의 치지직 채널에서 봇이 작동합니다. 반드시 방송용 계정으로 로그인하세요!

## 2단계: 원하는 기능 활성화하기

로그인 후 **콘솔** 화면에서 각 기능을 설정할 수 있습니다.

모든 기능은 기본적으로 활성화되어 있습니다. 사용하지 않을 기능은 해당 설정 페이지에서 토글을 끄면 됩니다.

### 사용 가능한 기능

| 기능                                                                                                                                                                                                                                   | 설명                  |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------- |
| [투표](https://github.com/auejin/vzzk-bot/wiki/%ED%88%AC%ED%91%9C)                                                                                                                                                                     | 시청자 투표 진행      |
| [추첨](https://github.com/auejin/vzzk-bot/wiki/%EC%8B%9C%EC%B2%AD%EC%9E%90-%EC%B6%94%EC%B2%A8)                                                                                                                                         | 시청자 추첨           |
| [룰렛](https://github.com/auejin/vzzk-bot/wiki/%EB%A3%B0%EB%A0%9B)                                                                                                                                                                     | 커스텀 룰렛 돌리기    |
| [SR봇](https://github.com/auejin/vzzk-bot/wiki/SR%EB%B4%87-%E2%80%90-%EB%B0%A9%EC%86%A1-%EC%9D%8C%EC%95%85-%EC%B6%94%EC%B2%9C-%ED%94%8C%EB%9F%AC%EA%B7%B8%EC%9D%B8)                                                                    | 시청자 음악 신청      |
| [자동 응답 봇](https://github.com/auejin/vzzk-bot/wiki/%EC%9E%90%EB%8F%99-%EC%9D%91%EB%8B%B5-%EB%B4%87-%E2%80%90-%EB%AA%85%EB%A0%B9%EC%96%B4-%EA%B8%B0%EB%B0%98%EC%9D%98-%EC%9E%90%EB%8F%99-%EC%9E%85%EB%A0%A5-%EC%B1%97%EB%B4%87)     | 명령어 자동 답변      |
| [채팅 읽기 봇](https://github.com/auejin/vzzk-bot/wiki/%EC%B1%84%ED%8C%85-%EC%9D%BD%EA%B8%B0-%EB%B4%87-%E2%80%90-%EC%B9%98%EC%A7%80%EC%A7%81-%EC%B1%84%ED%8C%85%EC%9D%84-%EC%9D%BD%EC%96%B4%EC%A3%BC%EB%8A%94-TTS-%EB%B4%87)           | 채팅 TTS              |
| [자동 자막](https://github.com/auejin/vzzk-bot/wiki/%EC%9E%90%EB%8F%99-%EC%9E%90%EB%A7%89-%E2%80%90-%EC%8B%A4%EC%8B%9C%EA%B0%84-%EC%9D%8C%EC%84%B1-%EC%9D%B8%EC%8B%9D-%EC%9E%90%EB%A7%89-%EC%98%A4%EB%B2%84%EB%A0%88%EC%9D%B4)         | 실시간 음성 인식 자막 |
| [도네이션 목표](https://github.com/auejin/vzzk-bot/wiki/%EB%8F%84%EB%84%A4%EC%9D%B4%EC%85%98-%EB%AA%A9%ED%91%9C-%E2%80%90-%ED%9B%84%EC%9B%90-%EB%AA%A9%ED%91%9C-%EC%A7%84%ED%96%89%EB%A5%A0-%EC%98%A4%EB%B2%84%EB%A0%88%EC%9D%B4)      | 후원 목표 진행률 표시 |
| [TITS](https://github.com/auejin/vzzk-bot/wiki/TITS-%E2%80%90-%EB%B2%84%ED%8A%9C%EB%B2%84%EB%A5%BC-%EC%9C%84%ED%95%9C-%EB%AC%BC%EA%B1%B4-%EB%8D%98%EC%A7%80%EA%B8%B0-%EB%A6%AC%EC%95%A1%EC%85%98-%ED%94%8C%EB%9F%AC%EA%B7%B8%EC%9D%B8) | 버튜버용 물건 던지기  |

> [!NOTE]
> 기능의 활성화 여부와 관계없이 설정은 언제든 자유롭게 수정할 수 있습니다!

## 3단계: 방송 오버레이 추가하기 (선택)

VZZK의 기능을 방송 화면에 표시하려면 OBS에 오버레이를 추가하세요.

1. 각 기능의 설정 페이지에서 **오버레이 URL**을 복사합니다.
2. OBS에서 **브라우저 소스**를 추가합니다.
3. 복사한 URL을 붙여넣습니다.

자세한 방법은 [방송 오버레이](https://github.com/auejin/vzzk-bot/wiki/%EB%B0%A9%EC%86%A1-%EC%98%A4%EB%B2%84%EB%A0%88%EC%9D%B4) 문서를 참고하세요.

> [!IMPORTANT]
> **SR봇을 사용하시면 sr-player 오버레이는 필수입니다!**
> sr-player가 실제로 음악을 재생하므로 OBS에 반드시 추가해야 합니다.

## 이제 준비 완료! 🎊

방송을 시작하면 VZZK이 자동으로 작동합니다.

각 기능의 자세한 사용법은 위키의 해당 문서를 참고해주세요!

---

## 문제가 있으신가요?

- [VZZK 공식 디스코드](https://discord.gg/nej5zmZADX)에서 도움을 받으실 수 있습니다.
- 버그 제보나 기능 제안도 환영해요!
