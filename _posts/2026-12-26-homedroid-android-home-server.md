---
layout: post
title: "[오픈소스 추천] Homedroid — 안 쓰는 안드로이드 폰을 루팅 없는 홈 서버로 (2.1.0 한국어 지원)"
description: "구형 안드로이드 폰을 루팅·Termux 없이 Jellyfin·Immich·NAS·로컬 AI 홈 서버로 바꿔 주는 오픈소스 Homedroid 2.1.0의 기능, 설치법, 보안 주의점과 실무 인사이트를 정리했습니다."
date: 2026-12-26 08:45:00 +0900
categories: ["오픈소스 추천"]
tags: ["GitHub", "오픈소스", "홈서버", "Android", "셀프호스팅", "Tailscale"]
image:
  path: /images/homedroid-dashboard.png
  alt: "Homedroid 웹 대시보드 실제 화면 (Forest 다크 테마)"
---

서랍 속에 잠든 구형 안드로이드 폰이 있다면, 이제는 충전만 달아 두지 말고 **홈 서버**로 바꿔 쓸 차례입니다. [sudiptacmd/homedroid](https://github.com/sudiptacmd/homedroid)는 APK 하나, 루팅도 Termux도 없이 Jellyfin · Immich · NAS · Home Assistant · 로컬 AI까지 올려 주는 오픈소스 프로젝트입니다. 2026년 12월 25일 공개된 **v2.1.0**에는 휴대폰 앱 기준 **한국어 UI**가 새로 들어왔습니다.

## 3줄 핵심 요약
- 안드로이드 8.0 이상 구형 폰에 APK 하나만 설치하면 루팅·Termux 없이 Jellyfin, Immich, USB·microSD NAS, Home Assistant, 로컬 llama.cpp까지 돌리는 셀프호스팅 홈 서버로 바꿔 줍니다.
- 2026-12-25 공개된 v2.1.0에서 한국어 UI(휴대폰 앱)가 추가됐고, Syncthing·AdGuard Home 페이지의 대시보드 비밀번호 보호, API 토큰, Navidrome·HolyArrs 모듈이 함께 들어왔습니다.
- 무료 오픈소스(GPL-3.0)이지만 24시간 충전 발열·배터리 스웰링, LAN 구간 HTTP, 배터리 노후에 따른 단일 장애점을 전제로 Tailscale·Cloudflare Tunnel과 별도 백업을 함께 설계해야 합니다.

<a href="https://github.com/sudiptacmd/homedroid" target="_blank" rel="noopener"><img src="https://opengraph.githubassets.com/1/sudiptacmd/homedroid" alt="sudiptacmd/homedroid GitHub 미리보기" style="width:100%;max-width:680px;border-radius:10px;border:1px solid var(--main-border-color,#d0d7de);margin:0.5rem 0 0.75rem;" loading="lazy"></a>

> **이미지 안내**: 맨 위 대시보드 스크린샷은 공식 저장소 README에 실린 화면입니다. 공식 안내대로 실제 대시보드에 예시(mock) API 데이터를 넣은 화면이며 실제 하드웨어 벤치마크가 아니고, 화면 안의 버전 표시(`Update to 0.9.5`)에서 보이듯 이전 빌드에서 캡처한 것이라 최신 2.1.0 화면과 세부 구성이 다를 수 있습니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [sudiptacmd/homedroid](https://github.com/sudiptacmd/homedroid) |
| 별 · 포크 · 열린 이슈 | ★ 5,014 · 포크 477 · 열린 이슈 71 (2026-12-26 조회 기준) |
| 최신 버전 | `v2.1.0` (2026-12-25 업데이트 · **한국어 UI 지원 추가**) |
| 언어 · 라이선스 | Kotlin · GPL-3.0 |
| 요구 사양 | Android 8.0+ (루팅·Termux 불필요) · Immich·Home Assistant·Jellyfin·로컬 AI는 64비트 필요, 로컬 llama.cpp는 Android 10+ |
| 공식 문서 | [homedroid.seltiv.com](https://homedroid.seltiv.com/) |

## 프로젝트 소개: Homedroid란?

Homedroid는 서랍 속 구형 안드로이드 폰을 **self-hosted 홈 서버**로 바꿔 주는 무료 오픈소스 앱입니다. 폰에 남아 있는 CPU, 카메라, Wi-Fi, 저장공간을 그대로 쓰되, 핵심은 **루팅도 Termux도 필요 없다**는 점입니다. APK를 설치하고 **Start server** 버튼을 누른 뒤 브라우저로 웹 대시보드에 접속하면 끝이고, 그 안에서 Jellyfin, Immich, USB 드라이브·microSD를 쓰는 NAS, 웹 앱 호스팅, 로컬 AI, 홈 오토메이션 모듈을 골라 설치합니다.

돌아가는 구조도 단순합니다. Homedroid 본체(네이티브 서버)는 Android가 실행할 수 있도록 `lib*.so` 형태로 패키징돼 있고, Linux 앱들은 proot 위의 Alpine Linux 안에서 동작합니다. Jellyfin 하드웨어 인코딩은 Android의 MediaCodec을 쓰는 별도 FFmpeg로 연결해 주고, 컨테이너 이미지도 Docker 데몬 없이 proot 아래에서 펼쳐 실행합니다. README 기준으로 Homedroid 자체가 쓰는 메모리는 약 75MB입니다.

**v2.1.0에서 바뀐 점**은 이렇습니다.

- **한국어 UI 추가**: 휴대폰 앱의 Overview, Settings, 공통 화면, 앱 잠금 화면이 한국어로 표시됩니다(우크라이나어·독일어·중국어 간체도 함께 추가). 다만 공식 안내 기준으로 한국어는 **휴대폰 앱 전용**이라 웹 대시보드와 앱 라이브러리 일부는 영어로 남습니다.
- **보안 강화**: Syncthing과 AdGuard Home 페이지가 이제 Homedroid 대시보드 비밀번호 뒤로 들어갑니다. 스크립트용 **API 토큰**(읽기 전용/관리자, 만료일 지정, 언제든 취소)도 추가됐습니다.
- **새 모듈**: 음악 스트리밍 **Navidrome**, 미디어 요청·관리를 한 앱으로 묶은 **HolyArrs**, 직접 만든 컨테이너 이미지 실행, All/Running/Installed **모듈 필터**.
- **버그·안정성 수정**: Android가 앱을 닫은 뒤 서비스가 계속 재시작되며 포트를 붙잡던 문제 수정. 비밀번호 없는 요청 하나로 앱이 종료될 수 있던 보안 문제(2.0.2에도 해당)도 고쳤습니다.

## 어디에 쓰면 좋을까? (주요 활용처)

### 1. 저전력 개인 파일·미디어 서버

- **Jellyfin**: 폰의 MediaCodec 인코더로 H.264·HEVC **하드웨어 인코딩**을 지원합니다. 단, 공식 문서대로 인코딩만 하드웨어이고 디코딩·스케일링·자막 입히기·HDR 톤 매핑은 소프트웨어라서, 실제 영상으로 먼저 재생 테스트를 해 보는 게 좋습니다.
- **Immich**: 사진·동영상 백업. 얼굴 인식·스마트 검색 같은 머신러닝 기능은 켜지지 않습니다.
- **Syncthing**: 계정 없이 PC·폰과 폴더를 동기화합니다.
- **USB·microSD NAS**: USB 드라이브와 microSD를 저장소로 붙여 파일 서버처럼 씁니다.
- 메모리 기준: README에 따르면 3GB RAM 폰은 파일 서버·Jellyfin·qBittorrent·소형 서비스 몇 개까지, 미디어 자동화 스택 전체는 4GB, Immich나 로컬 AI는 6GB 이상을 권장합니다.

### 2. 스마트홈·자동화 허브

- **Home Assistant Core**(64비트 폰 전용), **Eclipse Mosquitto**(비밀번호 인증 MQTT 브로커, 18830 포트)
- **n8n** 워크플로 자동화, **Node-RED** IoT·MQTT 플로 편집기
- **AdGuard Home** DNS 필터링(루팅 없는 앱은 53번 포트를 못 쓰므로 DNS는 1053, UI는 3000)
- 참고: Home Assistant는 Core만 지원해 애드온이 없고, USB Zigbee/Z-Wave 라디오나 블루투스도 직접 붙일 수 없습니다.

### 3. 소규모 팀·개발자 테스트베드

- **Caddy**로 `~/www` 정적·웹 앱 호스팅(8080), **Vaultwarden** 비밀번호 금고(8000), **SSH/SFTP**(8022)
- **opencode** AI 코딩 에이전트(4096, 64비트), **로컬 llama.cpp** 채팅·루틴과 OpenAI 호환 API `/v1`(8090, Android 10+·64비트)
- 그 밖에 qBittorrent·Radarr·Sonarr·Prowlarr로 이어지는 `*arr` 미디어 스택, Audiobookshelf, filex, Mail(Stalwart), Minecraft(Paper) 등 README의 서비스 표에는 대시보드까지 합해 41종이 올라 있습니다.

### 4. 데스크톱 보조 기기 (Homedroid Desktop)

Homedroid Desktop은 약 1MB 크기의 **Rust 컴패니언**입니다([Linux](https://github.com/sudiptacmd/homedroid/releases/tag/v2.1.0)·Windows·macOS 빌드 제공, 실행하면 `http://127.0.0.1:8891` 제어 페이지가 열림).

- **무선 웹캠**: 폰 카메라를 PC의 웹캠으로 연결합니다. Linux는 v4l2loopback, Windows 11은 가상 카메라(베타), macOS·Windows 10은 OBS 가상 카메라에 `http://127.0.0.1:8891/stream`을 추가하는 방식입니다.
- **MacroPads**: 6자리 코드로 PC와 페어링(최대 8대)해 핫키·미디어 키·텍스트·명령을 실행하는 버튼 덱. 원격 명령은 PC에서 **Allow commands**를 켜기 전에는 거부됩니다.
- **Dock 모드(스탠바이 시계)**: 충전 중인 폰을 5가지 얼굴의 시계로 쓰고, 서버·배터리·CPU·메모리·저장소 상태 타일을 올릴 수 있습니다. 야간용 레드 모드와 OLED 번인 완화 기능도 있습니다.

## 어떻게 쓰는지 (설치부터 원격 접속까지)

### 1단계. APK 내려받기

GitHub Releases의 [v2.1.0](https://github.com/sudiptacmd/homedroid/releases/tag/v2.1.0)에서 ABI에 맞는 APK를 받습니다. 대부분의 최신 폰은 `arm64-v8a`이고, 용량은 ABI별 약 50~60MB(universal은 더 큼)입니다.

| 폰 | APK |
| :--- | :--- |
| 대부분의 64비트 ARM 폰 | `homedroid-2.1.0-arm64-v8a.apk` |
| 오래된 32비트 ARM 폰 | `homedroid-2.1.0-armeabi-v7a.apk` |
| x86_64 에뮬레이터·호환 Chromebook | `homedroid-2.1.0-x86_64.apk` |
| 잘 모르겠으면 | `homedroid-2.1.0-universal.apk` |

내려받은 APK는 릴리즈의 `SHA256SUMS`와 대조합니다. 폰에서 파일을 열어 설치하거나, PC에서 다음처럼 설치할 수 있습니다.

```bash
adb install homedroid-2.1.0-arm64-v8a.apk
```

### 2단계. 서버 시작과 대시보드 접속

앱을 열고 **Start server**를 누른 뒤 대시보드 주소를 확인합니다(예: `http://192.168.1.20:8800`). **Dashboard login** 항목에 표시되는 비밀번호로 로그인하면 Overview에서 CPU·온도·배터리·메모리·저장소를 보는 웹 대시보드가 열립니다. 같은 신뢰된 네트워크의 브라우저에서 접속하거나 폰의 **Open control panel**을 누르면 됩니다. `http://<phone-ip>:8800/ai`처럼 메뉴마다 직접 링크가 있어 북마크도 가능합니다.

### 3단계. 백그라운드 유지 설정

Android가 서버를 죽이지 않게 **Settings → Battery settings → allow**로 설정합니다. 삼성 폰은 *Never sleeping apps*(절전 제외 앱)에 Homedroid를 추가하고, Android 12+의 백그라운드 프로세스 제한 안내를 따라야 합니다.

### 4단계. 원격 접속 (공유기 포트포워딩 대신)

집 밖에서 접속할 때는 공유기 포트포워딩으로 8800 포트를 여는 대신, **Tailscale**을 켜고 로그인 링크를 따라가거나 **Cloudflare Tunnel**로 서비스의 로컬 포트를 가리키는 호스트네임을 설정하는 것을 권장합니다. 둘 다 CGNAT 환경에서도 포트포워딩 없이 동작합니다. 자체 **Headscale** 서버를 쓴다면 Tailscale 설정의 **Login server**에 `https://` 주소를 넣으면 되고, ZeroTier는 같은 방식으로 동작하지 않습니다.

### 5단계. SSH·SFTP 접속

**Settings → SSH public keys**에 공개키(`~/.ssh/id_ed25519.pub`)를 등록한 뒤, 기본 8022 포트로 접속합니다.

```bash
ssh -p 8022 <phone-ip>                     # 셸 접속 (`alpine` 입력 시 Alpine Linux 진입)
sftp -P 8022 <phone-ip>                    # 파일 전송 (www/ 폴더에 웹사이트 배치)
ssh -p 8022 <phone-ip> torrent 'magnet:?…' # Media/Downloads 폴더로 다운로드
ssh -p 8022 <phone-ip> torrent list        # 다운로드 진행률 확인
```

## 보안 · 운영 시 꼭 챙길 주의사항

- **배터리 안전이 1순위입니다.** 24시간 상시 충전은 발열과 **배터리 스웰링(부풀어 오름)** 위험이 있어, 공식 안내도 “폰을 통풍되게 두고, 제조사 충전 제한이 있으면 쓰고, 손상되거나 부푼 배터리는 절대 사용하지 말라”고 말합니다. 루팅 없이는 충전을 직접 끊을 수 없어서, Homedroid는 **Battery guard**(실험적 기능)로 스마트 플러그(Shelly, Tasmota, Home Assistant 웹훅)를 켜고 꺼 배터리를 기본 상한 80%·하한 30% 사이에 두는 방법을 제공합니다.
- **스토리지 수명**. 로그는 원래 몇 초 단위로 모아서 씁니다. 플래시 메모리 쓰기를 더 줄이고 싶으면 폰이나 대시보드의 **Settings → Keep logs in memory only**를 켜세요. 대신 서버·앱이 재시작되면 로그·SSH 세션 기록·명령 기록이 사라집니다(이 설정을 바꾸면 sshd만 재시작).
- **네트워크 보안**. 기본 LAN 주소(`http://<phone-ip>:8800`)는 암호화되지 않은 HTTP입니다. 신뢰하는 내부망에서만 쓰거나, 원격 접속은 반드시 **Tailscale**(MagicDNS + HTTPS Certificates를 켜고 대시보드를 *Tailnet only*로) 또는 **Cloudflare Tunnel**(민감한 서비스에는 Cloudflare Access 정책) 뒤에서 쓰고, 8800 포트를 인터넷에 그대로 노출하지 마세요.
- **APK 검증**. APK는 반드시 공식 릴리즈와 `SHA256SUMS`를 대조하세요. Play Protect가 경고하면 *More details → Install anyway* 전에 `sha256sum`을 먼저 확인하면 됩니다. v1.2.0에서 `127.0.0.1`발 연결을 무인증으로 신뢰하던 동작을 없앤 것을 시작으로, 1.2.1의 진단 보고서 IP 마스킹, 1.2.3의 MCP 로그 민감 정보 마스킹, 1.3.0의 읽기 전용 뷰어 비밀번호와 보안 감사 반영, 2.1.0의 Syncthing·AdGuard 비밀번호 보호·API 토큰·컨테이너 이미지 버전 고정까지 보안 피드백이 꾸준히 반영되고 있습니다.
- **첫 방문자 선점 주의**. Jellyfin, Immich, Home Assistant, Romm, Seerr는 **가장 먼저 접속한 사람이 관리자 계정을 만드는** 구조입니다. 모듈을 설치하면 바로 접속해 계정을 만들고, Vaultwarden은 열린 가입이 꺼져 있으므로 `/admin`에서 본인 이메일 초대로 첫 계정을 만듭니다.
- **직접 올리는 컨테이너**는 Homedroid의 파일과 격리되지 않습니다. 신뢰하는 이미지만 올리고, HolyArrs는 시작하자마자 `api.holyarrs.com`에 설치를 등록한다는 점도 알고 쓰세요.

## 오늘의 실무 포인트 (인사이트)

개발자·보안 실무자 입장에서 보면, 라즈베리 파이의 가격과 품귀 부담 없이 **이미 서랍에 있는 구형 폰을 초저전력 격리 홈랩(테스트베드)**으로 바로 쓸 수 있다는 게 Homedroid의 가장 큰 매력입니다. 사내 업무망과 분리된 테스트 LAN에 폰 한 대를 물리고 Tailscale로만 접근하게 해 두면, Jellyfin·Immich·Vaultwarden·n8n·로컬 LLM 같은 홈랩 구성을 적은 비용으로 굴려 볼 수 있습니다.

특히 최근 버전(1.2.0~2.1.0)을 따라가 보면 `127.0.0.1` 무인증 신뢰 제거, Syncthing·AdGuard Home 페이지의 대시보드 비밀번호 보호, API 토큰 도입, 민감 로그·진단 마스킹, 컨테이너 이미지 버전 고정처럼 **보안 피드백을 꽤 빠르게 반영**하는 건강한 오픈소스 흐름을 보입니다. 새 모듈을 붙여 볼 때마다 “이 모듈은 필요한 권한·비밀번호 보호·업데이트 경로가 있는가”를 먼저 확인하는 습관이 좋습니다.

다만 메인 개인 사진(Immich)이나 비밀번호 금고(Vaultwarden) 같은 중요 서비스는 **배터리 노후와 단일 장애점**(폰 한 대가 꺼지면 끝)을 감안해, 별도 외부 백업이나 3-2-1 백업 전략을 먼저 세워 둔 뒤 가볍게 시작하는 게 현실적입니다. 상시 충전 폰은 배터리 상태를 주기적으로 눈으로 확인하세요.

## 자주 묻는 질문 (FAQ)

### Q. 루팅이나 Termux를 꼭 설치해야 하나요?
아니요. Homedroid는 루팅 없이 동작하고 Termux도 필요 없습니다. 루팅된 폰이라면 80·53 포트, USB 디스크 포맷, Battery guard의 루트 충전 제어 같은 선택 기능을 따로 켤 수 있지만 기본값은 꺼져 있고, Homedroid가 폰을 루팅하는 일은 없습니다.

### Q. 외부(카페·회사)에서 집 폰 서버에 안전하게 접속하려면 어떻게 하나요?
공유기 포트포워딩 없이 **Tailscale**을 켜고 MagicDNS·HTTPS Certificates로 암호화한 터널 주소를 쓰거나, **Cloudflare Tunnel**로 호스트네임을 만들고 Cloudflare Access 정책을 거는 방법을 권장합니다. LAN의 `http://<phone-ip>:8800`은 암호화되지 않으므로 그 포트를 인터넷에 열지 마세요. ZeroTier는 지원하지 않고, 자체 Headscale 서버는 Login server로 지정할 수 있습니다.

### Q. 오래된 32비트 안드로이드 폰에서도 모든 기능을 쓸 수 있나요?
아니요. 32비트 ARM용 `armeabi-v7a` APK는 있지만, Immich·Home Assistant·Jellyfin·로컬 llama.cpp는 64비트 폰이 필요하고(Home Assistant는 64비트 전용, llama.cpp는 Android 10 이상) 32비트 ARM은 Alpine 시계 관련 문제(#258)의 수정이 실제 32비트 기기에서 아직 확인되지 않았습니다. 가능하면 64비트 폰을 쓰는 편이 안전합니다.

## 원문 및 다운로드 링크

- GitHub 저장소: [https://github.com/sudiptacmd/homedroid](https://github.com/sudiptacmd/homedroid)
- 공식 문서·사이트: [https://homedroid.seltiv.com/](https://homedroid.seltiv.com/)
- v2.1.0 릴리즈(APK·데스크톱·`SHA256SUMS`): [https://github.com/sudiptacmd/homedroid/releases/tag/v2.1.0](https://github.com/sudiptacmd/homedroid/releases/tag/v2.1.0)

> 기준: 저장소 메타데이터(별·포크·열린 이슈)는 2026-12-26 조회 값이며, 기능·요구 사양·기본 포트는 공식 README와 v2.1.0 릴리즈 노트를 확인해 정리했습니다.
