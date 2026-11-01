# FAQ — 한국어

[English](https://github.com/NightlyRevenger/TataruHelper/wiki/English) · [Русский](https://github.com/NightlyRevenger/TataruHelper/wiki/Russian) · [Українська](https://github.com/NightlyRevenger/TataruHelper/wiki/Ukrainian) · [Español](https://github.com/NightlyRevenger/TataruHelper/wiki/Spanish) · [Català](https://github.com/NightlyRevenger/TataruHelper/wiki/Catalan) · [Polski](https://github.com/NightlyRevenger/TataruHelper/wiki/Polish) · [Português (Brasil)](https://github.com/NightlyRevenger/TataruHelper/wiki/Portuguese,-Brazilian) · [한국어](https://github.com/NightlyRevenger/TataruHelper/wiki/Korean) · [简体中文](https://github.com/NightlyRevenger/TataruHelper/wiki/Chinese-Simplified) · [Italiano](https://github.com/NightlyRevenger/TataruHelper/wiki/Italian)

문제가 있으면 이 FAQ와 [가이드](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Guide.MD)(영어)를 먼저 확인하세요. 해결되지 않으면 [Discord](https://discord.gg/bSrpbd9)에서 질문하거나 진단 아카이브(**General → Collect diagnostics**)를 첨부해 [이슈를 등록](https://github.com/NightlyRevenger/TataruHelper/issues/new/choose)해 주세요.

### 프로그램은 어떻게 작동하나요? 제재를 받을 수 있나요?

원리는 ACT와 비슷합니다. 알려진 주소에서 게임 메모리를 읽어, 채팅은 채팅 로그에서, 스토리는 대화 상자에서 가져옵니다. 게임이나 게임 파일을 수정하지 않고, 사용자 데이터를 저장하지도 않습니다. 게임과 선택한 번역 엔진(Google Translate, DeepL 등) 사이의 중개자일 뿐입니다. Square Enix 규정은 일반적으로 서드파티 도구를 금지하지만, 이런 방식이 탐지되거나 제재된 사례는 알려진 바 없습니다. 문장을 복사해 브라우저에서 번역하고 결과를 붙여넣는 것과 크게 다르지 않습니다. 다만 아무것도 보장할 수 없으며, 사용은 본인 책임입니다.

### 무엇을 번역하나요?

채팅 로그에 올라오는 모든 것, 말풍선 속 스토리 대화, 컷신 자막입니다.

### 어디서 받고 무엇이 필요한가요?

[Setup.exe](https://github.com/NightlyRevenger/TataruHelper/releases/latest/download/Setup.exe)를 내려받으세요. 64비트 Windows 10 또는 11과 DirectX 11(64비트 클라이언트)로 실행한 게임이 필요합니다. .NET을 따로 설치할 필요는 없습니다. 글로벌 클라이언트(EU/NA/JP)에서 작동하며, 무료 체험판도 가능합니다.

### Linux, macOS, 콘솔에서도 되나요?

Linux: 게임을 Wine으로 실행하면 가능합니다. [Linux에서 TataruHelper 사용하기](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Linux.md)(영어)를 참고하세요. macOS, 32비트 클라이언트, DirectX 9, PlayStation은 지원하지 않습니다.

### 설치할 수 없어요 / 백신이 막아요.

Windows SmartScreen은 아직 알려지지 않은 모든 프로그램에 경고를 띄웁니다. **추가 정보**를 누른 뒤 **실행**을 선택하세요. 일부 백신은 다른 프로그램의 메모리를 읽는 동작에 반응합니다. 예외 목록에 추가하세요(프로그램은 `%LocalAppData%\TataruHelper`에 있습니다). KERNEL32.dll 오류가 나면 대기 중인 Windows 업데이트를 모두 설치하세요.

### 게임이 실행 중인데 “Couldn't find FFXIV process”가 나와요.

순서대로 확인하세요. 게임이 Tataru Helper보다 먼저 실행되었는지(또는 최소한 실행 중인지), Tataru Helper가 관리자 권한으로 실행되는지(스스로 요청하니 취소하지 마세요), 게임이 DirectX 9가 아닌 DirectX 11을 쓰는지, Overwolf나 RivaTuner 같은 오버레이가 게임에 주입되어 있지 않은지, 그래픽 카드가 두 개인 노트북에서 게임과 프로그램이 같은 카드를 쓰는지. 그래도 안 되면 관리자 권한 명령 프롬프트에서 `secedit /configure /cfg %windir%\inf\defltbase.inf /db defltbase.sdb /verbose`로 폴더 권한을 초기화하고 컴퓨터를 다시 시작하세요.

### 상태는 정상인데 아무것도 번역되지 않아요.

가이드(영어)의 [“When nothing is translated”](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Guide.MD#when-nothing-is-translated)를 보세요. 게임의 채팅 메시지 유형, **FF Language**, 채널 체크박스, 다른 엔진을 확인합니다.

### 엔진이 작동을 멈췄어요.

무료 엔진은 웹 인터페이스를 통해 쓰이므로, 특히 요청이 연달아 많을 때 서비스가 한동안 요청을 거부할 수 있습니다. 그러면 프로그램이 다음으로 켜 둔 엔진으로 자동 전환합니다. 한 시간쯤 기다리거나, 프로그램을 다시 시작하거나, VPN을 쓰거나, Translation 페이지에서 다른 엔진을 고르세요. 본인 키를 쓰는 엔진(DeepL API, OpenAI 등)에는 이 문제가 없습니다. 모두에게 엔진이 고장 났다면 [알려 주세요](https://github.com/NightlyRevenger/TataruHelper/issues/new/choose).

### 설정과 로그는 어디에 있나요? 백업은 어떻게 하나요?

설정과 `Log.txt`는 `%AppData%\TataruHelper`에 있습니다. 설정을 백업하려면 그곳의 `UserSettingsNew.json`을 복사하세요. 프로그램 본체는 `%LocalAppData%\TataruHelper`에 있습니다. Linux에서는 게임의 Wine 프리픽스 안에 있습니다: [여기를 참고](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Linux.md#when-something-goes-wrong). **Collect diagnostics**가 로그를 대신 묶어 줍니다.

### 프로그램은 어떻게 업데이트되나요?

자동으로 됩니다. 새 버전이 백그라운드에서 내려받아져 프로그램을 다시 시작할 때 설치됩니다. **General → Tataru Updates**에서 버전을 확인하고 바로 점검할 수 있습니다. 이를 위해 `Setup.exe`를 다시 실행할 필요는 없습니다.

### 글꼴, 색상, 단축키는 어떻게 바꾸나요?

글꼴, 색상, 동작은 Appearance 페이지, 단축키는 Hotkeys 페이지, 채팅 채널 색상은 Translation 페이지에 있습니다. 모두 [가이드](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Guide.MD)(영어)에 설명되어 있습니다. 시스템이나 다른 프로그램이 쓰는 조합은 지정할 수 없고, 같은 조합을 두 번 쓸 수도 없습니다.

### 그래픽 카드가 두 개이거나 Overwolf, RivaTuner 등 오버레이가 있어요.

게임 오버레이를 끄세요. 그래픽 카드가 두 개라면 AMD/Nvidia 제어판에서 게임이 쓸 카드를 지정하세요.

### 프로그램을 켜면 FPS가 떨어져요.

게임에서 “Limit frame rate when client is inactive”가 꺼져 있는지 확인하세요: System Configuration → Display Settings → Frame rate.

### 대사가 두 번 번역되거나, 늦거나, 번역되지 않아요.

게임 패치 직후에는 텍스트를 읽는 방식을 업데이트해야 할 수 있습니다. [Discord](https://discord.gg/bSrpbd9)의 공지를 확인하세요. 그렇지 않으면 위의 “아무것도 번역되지 않아요”를 보고, 제보할 때 진단 아카이브를 첨부해 주세요.

### 외국인과 대화하려고 내 글을 번역하려면?

별도의 채팅 창을 추가하고 필터에서 Echo 채널을 고른 뒤, 게임에서 `/e 내용`으로 쓰세요.

### 번역을 OBS에 넣을 수 있나요?

별도 소스로는 아직 안 됩니다. 지금은 전체 화면이나 게임 창을 캡처하세요.

### 어떻게 도울 수 있나요?

[Crowdin](https://crowdin.com/project/tataru-helper)에서 인터페이스를 번역하거나, [pull request](https://github.com/NightlyRevenger/TataruHelper/blob/master/CONTRIBUTING.md)로 코드를 보내거나, 프로젝트를 주변에 알려 주세요. 질문과 아이디어는 [Discord](https://discord.gg/bSrpbd9)에서 환영합니다.
