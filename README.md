# HQP Radio Player

HQP Radio Player는 인터넷 라디오의 AAC·MP3·HLS 스트림을 PCM/WAV로 변환하여 HQPlayer로 재생하는 로컬 서버입니다.

설치판에는 Python 실행 환경과 FFmpeg가 포함되어 있으므로 Python이나 FFmpeg를 별도로 설치할 필요가 없습니다.

## 설치 파일 다운로드

[최신 버전 다운로드](https://github.com/dongchulp-hash/HQP_Radio_Player_Releases/releases/latest)

- Apple Silicon Mac: `HQP-Radio-Player-macOS-apple-silicon.dmg`
- Intel Mac: `HQP-Radio-Player-macOS-intel.dmg`
- Windows 10/11 x64: `HQP-Radio-Player-Setup-Windows-x64.exe`

## 사용 전 준비

- 같은 네트워크에서 HQPlayer를 실행합니다.
- HQPlayer의 네트워크 제어를 허용합니다.
- 라디오를 재생하기 전에 같은 HQPlayer를 제어하는 JPLAY 재생을 중지하고 가능하면 앱을 닫습니다.

## macOS 설치

1. Mac 종류에 맞는 DMG를 다운로드합니다.
2. DMG를 열고 `HQP Radio Player.app`을 `Applications` 폴더로 드래그합니다.
3. `응용 프로그램` 폴더에서 앱을 한 번 실행합니다.

현재 macOS 설치판은 Apple Developer ID로 서명·공증되지 않았으므로 첫 실행이 차단될 수 있습니다. 이 저장소에서 받은 공식 설치 파일인지 확인한 다음 아래 순서로 한 번 승인합니다.

1. `HQP Radio Player.app`을 우클릭하고 `열기`를 선택합니다.
2. 그래도 차단되면 `시스템 설정 → 개인정보 보호 및 보안`으로 이동합니다.
3. 보안 영역의 `HQP Radio Player` 차단 안내에서 `확인 없이 열기`를 누릅니다.
   (버전에 따라 일반 → 다음에서 다운로드한 앱 허용 을 해줍니다.)
4. macOS 로그인 암호 또는 Touch ID로 승인한 뒤 앱을 다시 실행합니다.
5. 시동시 자동 실행을 위해서 `시스템 설정 → 일반 →  로그인 시 열기` 에서 HQP Radio Player 항목을 앱 백그라운 활동 활성화 선택합니다. 

출처를 확인할 수 없는 설치 파일에는 보안 승인을 허용하지 마십시오.

## Windows 설치

1. Windows x64 EXE를 다운로드하여 설치 프로그램을 실행합니다.
2. 필요하면 바탕 화면 바로가기와 로그인 시 자동 실행을 선택합니다.
3. Windows 방화벽이 네트워크 접근을 요청하면 개인 네트워크를 허용합니다.

## 접속과 사용

서버를 실행하면 기본 브라우저에서 제어 화면이 열립니다. 같은 네트워크의 iPhone, iPad 또는 다른 PC에서는 서버 Mac/PC의 LAN IP와 포트 `8877`로 접속합니다.

예: `http://192.168.1.9:8877`

상단의 HQPlayer 기기명 버튼에서 출력 장치를 선택한 다음 방송국 카드의 재생 버튼을 누릅니다. 같은 버튼으로 일시 정지하고 다시 누르면 현재 라이브 시점부터 재개합니다.

## 사용자 설정 보존

방송국과 HQPlayer 설정은 설치 폴더와 분리되어 있어 프로그램을 업데이트해도 유지됩니다.

- macOS: `~/Library/Application Support/HQP Radio Player`
- Windows: `%APPDATA%\HQP_Radio_Player`

## 배포 저장소 안내

이 저장소는 HQP Radio Player의 공개 설치 파일과 설치 안내만 제공합니다. GitHub Release에 자동 표시되는 `Source code` ZIP/TAR 파일에는 이 README만 포함되며 애플리케이션 원본 소스는 포함되지 않습니다.
