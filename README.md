# 소리아 · Soria Voice

**이름을 부르면 그 이름에 연결한 단축키를 보냅니다.** 소리아는 Windows에서 무료로 쓸 수 있는 음성 호출 도우미입니다. 한 번에 최대 10개의 호출어를 등록할 수 있습니다.

[**Windows 11 x64 설치 파일 받기**](https://github.com/urgood1225/soria-voice-windows/releases/download/v1.0.16/Soria-Voice-1.0.16-Windows-x64.msi)　·　[ZIP 받기](https://github.com/urgood1225/soria-voice-windows/releases/download/v1.0.16/Soria-Voice-1.0.16-Windows-x64.zip)　·　[버전별 다운로드와 SHA-256](https://github.com/urgood1225/soria-voice-windows/releases/latest)

> **1.0.16 업데이트 안내**  
> 1.0.15에서 추가한 호출어가 화면에만 보이고 저장되지 않던 문제를 고쳤습니다. 트레이에서 소리아를 완전히 종료하고 같은 배포 형식으로 업데이트하세요. 빠진 이름은 **＋ 호출어 추가**로 한 번 다시 등록한 뒤, **설정 저장**을 눌러 저장된 개수를 확인하세요.

## 이렇게 써 보세요

| 부르는 이름 | 단축키 칸에 입력할 내용 | 연결 예시 |
|---|---|---|
| 유리야 | `Ctrl+Shift+1` | 음성 대화 |
| 스카이야 | `Ctrl+Shift+Space` | Skydive |

이름은 자유롭게 정하세요. 예를 들어 ‘스카이야’를 ‘스카이다이브’로 바꿀 수 있어요. 예시의 키는 연결할 앱에서 직접 설정하거나 확인한 조합과 일치해야 합니다.

1. **준비**　마이크와 공식 Windows 앱(`OpenAI.Codex` 패키지)이 필요합니다. 본인 계정으로 로그인한 뒤 단축키를 직접 눌러 원하는 기능이 열리는지 확인하고 음성 세션을 종료하세요.
2. **설치**　MSI를 설치하고 시작 메뉴에서 **Soria Voice**를 엽니다. ZIP을 선택했다면 짧은 경로에 전체를 풀고 `Soria\Soria.exe`를 여세요. 둘 중 하나만 사용하면 됩니다. Python 설치나 테스트 인증서 등록은 필요 없습니다.
3. **등록**　대기 중이면 먼저 **대기 중지**를 누릅니다. **일반 설정 → 호출어와 단축키 → ＋ 호출어 추가**를 선택합니다. 단축키는 칸에 영문으로 입력하거나 위 표에서 복사해 붙여넣고 **설정 저장**을 누르세요.
4. **사용**　마이크와 인식 언어를 선택하고 동의 후 **대기 시작**을 누릅니다. 문장 맨 앞에서 이름을 불러 보세요. 처음에는 중요한 작업을 잠시 멈추고 시험하세요.

등록한 모든 이름이 마이크와 인식 언어를 함께 사용합니다. 같은 단축키, 중복된 이름, 한 이름이 다른 이름의 앞부분과 겹치는 조합은 저장할 수 없습니다. 스페이스바는 `Ctrl+Shift+Space` 조합에서 지원합니다.

## 알아두면 좋은 점

- 소리아는 호출 후 마이크를 놓고 키 조합을 한 번 보냅니다. 대상 앱이 키를 받지 못하면 현재 창이 받을 수 있습니다. Skydive를 열고 음성 입력을 직접 켜야 할 수 있어요. 대기가 돌아오지 않으면 음성 세션을 끄고 소리아에서 다시 시작하세요.
- 소리아는 무료입니다. 연결하는 서비스의 로그인, 기능 지원, 요금, 사용 한도는 별도로 적용됩니다. 이 프로젝트는 OpenAI의 공식 제품이 아닙니다.
- 호출 감지는 PC에서 처리합니다. 소리아는 원음과 대화 내용을 저장하거나 전송하지 않습니다. 호출어와 설정은 사용자별 `%LOCALAPPDATA%\Sodam\VoiceLauncher\config`에 평문으로 보관됩니다. 이후 음성 대화와 화면 처리는 연결한 서비스의 정책과 설정에 따릅니다.
- 스토어판과 별도로 설정을 관리합니다. 자동 시작을 사용한다면 앱을 옮기거나 삭제하기 전에 자동 시작을 끄고 트레이에서 종료하세요. 설정은 제거 후에도 남을 수 있어요.
- 이 배포판에는 공개 코드 서명이 없습니다. [릴리스](https://github.com/urgood1225/soria-voice-windows/releases/latest)의 SHA-256으로 파일을 확인하세요. 보안 정책으로 차단되면 보호 기능을 끄지 말고 실행을 중단하세요.
- 사용법, 개인정보 안내, 외부 구성요소의 출처와 라이선스는 배포본의 `START-HERE.txt`, `PRIVACY.txt`, `COMPONENTS.txt`, `notices`에 있습니다.

**다운로드는 .msi 또는 .zip 파일을 선택하세요.** GitHub의 자동 생성 ‘Source code’ 파일에는 이 안내만 들어 있습니다. [문제 제보](https://github.com/urgood1225/soria-voice-windows/issues)에는 버전과 오류 코드를 적고 계정 정보, 녹음, 개인 설정 파일은 올리지 마세요.

---

## English

**Update to 1.0.16** to fix additional phrases being displayed but left out when settings were saved. Exit Soria from the tray and update the same edition. Add any missing phrases again, save and check the count.

Soria Voice is a free Windows 11 x64 wake-phrase helper. It sends one configured shortcut for each of up to ten names. Install the [MSI](https://github.com/urgood1225/soria-voice-windows/releases/download/v1.0.16/Soria-Voice-1.0.16-Windows-x64.msi) for your Windows account or extract the entire [ZIP](https://github.com/urgood1225/soria-voice-windows/releases/download/v1.0.16/Soria-Voice-1.0.16-Windows-x64.zip) and open `Soria\Soria.exe`. These builds are unsigned. See the [release notes](https://github.com/urgood1225/soria-voice-windows/releases/latest) for checksums.

Sign in to the official Windows app (`OpenAI.Codex` package) and test its shortcuts first. Stop listening in Soria, choose **General → Wake phrases and shortcuts → + Add phrase**, type the shortcut as text, then save. Try **Amy** with `Ctrl+Shift+1` and **Sky** with `Ctrl+Shift+Space` if those are your configured shortcuts. Choose your recognition language and microphone, confirm consent, start listening and say the name first.

Wake detection runs locally. Soria releases its microphone before requesting a shortcut. Opening Skydive may require starting voice input separately. Connected services have their own availability, privacy policies and fees. This is an independent project. See the included English instructions, privacy information and third-party notices. This repository distributes the Windows app through Releases.
