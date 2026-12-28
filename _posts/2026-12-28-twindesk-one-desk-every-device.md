---
layout: post
title: "[오픈소스 추천] InukaAsith/TwinDesk — 맥·PC·리눅스·안드로이드·아이폰을 하나의 책상으로 묶는 오픈소스 (★ 8,101 · GPL-3.0 · v3.5.1)"
description: "맥·윈도우·리눅스·안드로이드·아이폰을 하나의 책상으로 묶는 무료 오픈소스 TwinDesk. 마우스·키보드 공유, 화면 미러링, 파일·클립보드·전화·문자, 플러그인 스토어와 TwinDesk Pro, 아이폰 연결법과 보안 주의점을 정리합니다."
date: 2026-12-28 11:01:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "TwinDesk", "아이폰연결", "KVM", "화면공유", "GPLv3"]
image:
  path: /images/twindesk-hero.jpg
  alt: "TwinDesk 3.5 대표 이미지 — 'One desk, every device' 문구 아래 Windows PC(TwinDesk 앱, Pixel 9 연결 상태)와 태블릿·안드로이드 폰·아이폰 두 대에 같은 TwinDesk Home 화면이 떠 있는 구성"
permalink: /twindesk-one-desk-every-device/
---

맥북 한 대, 윈도우 PC 한 대, 리눅스 서버, 그리고 늘 손에 들고 있는 아이폰. 기기는 많은데 책상은 하나뿐이라 키보드가 두 개, 파일은 메신저로 나에게 보내고, 폰 화면을 보려면 고개를 돌려야 합니다. [InukaAsith/TwinDesk](https://github.com/InukaAsith/TwinDesk)는 이 기기들을 **하나의 책상(one desk)** 으로 묶는 무료 오픈소스(GPL-3.0) 앱입니다.

한 줄 소개는 이렇습니다. **“All your computers and your phone/iPhone, working as one desk. Screens, apps, files, clipboard, calls, texts, notifications, mouse and keyboard, shared between Mac, Windows, Linux, Android, Web and iOS/iPadOS. Free and open source. No account, no cloud, and no shared network needed.”** — 마우스·키보드 공유(KVM)부터 화면·앱 미러링, 파일·클립보드, 전화·문자·알림, 아이폰·아이패드 연동, 브라우저만으로 붙는 TwinDesk Web까지 한 앱에 담았고, **계정·클라우드·텔레메트리 없이** 기기끼리 직접 TLS로 연결합니다. 2026-10-14에 저장소가 열린 뒤 두 달 반 만에 **v3.5.1**까지 17번의 릴리스를 냈고, 이 글을 쓰는 2026-12-28 11:05 KST 기준 별 **8,101**개를 받은 프로젝트입니다.

> **이미지 안내**: 맨 위 대표 이미지는 저장소 `.github/assets`의 **TwinDesk 3.5 히어로 이미지**(`v35-hero-desks.jpg`, 1800×900)를 Chirpy 대표 박스 비율(40:21)에 맞춰 위 22px·아래 23px을 각각 위·아래 가장자리 색으로 채워 **1800×945**로 만든 것입니다. 그림에는 “One desk, every device — Windows, Mac, Linux, Android, iPhone, iPad and any browser” 문구와 함께 Windows PC의 TwinDesk 앱 화면(왼쪽, Pixel 9가 Wi-Fi 3 ms로 연결된 상태), 태블릿, 안드로이드 폰, 아이폰 두 대의 Home 화면이 나옵니다. 화면 속 기기 이름(“Studio PC”, “Pixel 9”)과 연결 지연(3 ms)은 홍보용 예시 화면이고, 저장소의 별·이슈 같은 실측 수치는 아래 ‘프로젝트 한눈에 보기’ 표에 따로 적었습니다.

## 3줄 핵심 요약

- **맥·윈도우·리눅스·안드로이드·아이폰·아이패드·브라우저를 한 책상으로**: 화면 가장자리로 마우스·키보드를 넘기는 KVM, 클립보드·파일 양방향 공유, 화면 확장·미러링(최대 4K, H.264/H.265 하드웨어 인코딩), 다른 컴퓨터의 앱을 자기 창으로 열기, 카메라·마이크·알림·소리 공유, 안드로이드 폰 전화·문자(WhatsApp·Instagram·Telegram 포함)·앱 미러링, 아이폰은 앱 없이 Safari에서 **`twindesk.local`** 로 붙는 TwinDesk Web 또는 AltStore·SideStore로 설치하는 IPA 앱. ★ **8,101** · 포크 **690** · 열린 이슈 **52**(PR 0) · **GPL-3.0** · 최신 **v3.5.1**(2026-12-26 오전) · 생성 2026-10-14 · **1,879 커밋**.
- **계정·클라우드·텔레메트리 없는 직접 연결**: 기기끼리 로컬 네트워크·USB·블루투스 LE·Wi-Fi Direct·Tailscale로 직접 붙고, 세션은 인증서 고정 TLS, 입력 레인(tdv2)은 네이티브 **Rust**로 UDP 위 AES-256-GCM 암호화. v3.5에서 **플러그인 스토어**(Notchie, AI 에이전트, 커맨드 팔레트, 자동화 등)와 새 디자인 **Aether**, **TwinDesk Pro도 무료**(윈도우·리눅스 전용: 잠금 화면·로그인 화면·UAC·Ctrl+Alt+Del, 생체 인증 잠금 해제).
- **빠르게 크는 신생 프로젝트라 아이폰 한계와 주의점을 먼저 보세요**: iOS 제약으로 아이폰은 **전화·문자·아이폰 알림 전달·저장소 접근·포인터 이동이 안 되고**, 배경에서는 블루투스로 내려가며 화면·큰 파일은 앱을 열어야 합니다. 앱 스토어 버전이 없어 아이폰 IPA는 무료 Apple ID 서명(7일마다 갱신), macOS는 공증되지 않았고(#75), 컴퓨터의 아이폰 서명 기능은 Apple 로그인 실패 이슈(#572)가 열려 있습니다. 회사 PC·내부망 반입은 보안 정책 확인이 먼저입니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [InukaAsith/TwinDesk](https://github.com/InukaAsith/TwinDesk) · 홈페이지 [twindesk.org](https://twindesk.org) · 기본 브랜치 `main` · 2026-10-14 10:19 KST 생성 · 저장소 크기 **52,910 KB**(약 52 MB) · GitHub 주제 태그 20개(`android`, `ios`, `ios-windows`, `apple-ecosystem`, `electron`, `kvm`, `mouse-sharing`, `screen-sharing`, `file-sharing`, `phone-link-alternative`, `kde-connect-alternative`, `intel-unison-alternative`, `synergy-alternative`, `sidecar-alternative` 등) |
| 별 · 포크 · 이슈 | ★ **8,101** · 포크 **690** · 구독자 **42** · `open_issues_count` **52** = **열린 이슈 52 + 열린 PR 0** · Discussion **31** · 기여자 API **67명**(그중 `InukaAsith`가 1,348커밋) — 2026-12-28 11:05 KST GitHub API 조회 기준 |
| 릴리스 · 커밋 | 최신 **`v3.5.1`** (2026-12-26 09:15 KST · 릴리스 노트 “Make it yours. Plugins, Automations, themes and a fully customizable TwinDesk”) · 직전 `v3.4.2`(12-25) · `v3.4.1`(12-24) · `v3.3.5`(12-15) · `v3.0.0`(11-09, 아이폰·아이패드·TwinDesk Web 첫 지원) · `v0.1.0`(10-14) — 릴리스 총 **17개**, `main` 커밋 **1,879개**, 최신 커밋 `922ad7f`(2026-12-28 06:11 KST “Flick has its own page on the phones and the computers, choose which plugins show on a phone, Android Files tile, fewer waits on iPhone”) · 최근 푸시 2026-12-28 06:11 KST |
| 언어 · 라이선스 | 주 언어 **JavaScript**(22.5 MB, Electron 앱과 세션 로직) · Kotlin(2.49 MB, 안드로이드) · Swift(1.93 MB, 맥 헬퍼·iOS) · C(1.02 MB, 리눅스 헬퍼) · C#(0.85 MB, 윈도우 헬퍼) · **Rust 140 KB**(`native/tdfast` 입력 레인 tdv2) · 그 밖에 C++·CSS·HTML 등 · **GPL-3.0** (Copyright © 2026 inukaasith · 일부 코드는 DeskPad(MIT)에서 적응했고, AirPlay 수신기는 UxPlay와 그 기반 프로젝트에서 적응 — 자세한 내용은 `THIRD_PARTY_NOTICES`) |
| 지원 기기 · 요구 사양 | **macOS 13 Ventura+**(Apple silicon·Intel) · **Windows 10/11**(ARM은 Windows 11 on ARM) · **Linux**(X11·Wayland, .deb·AppImage·Arch·NixOS) · **Android 10+**(화면·앱·터치·카메라·소리는 무선 디버깅을 쓰므로 Android 11+) · **Android TV 7.0+** · **iOS/iPadOS 16+**(사이드로드) · **모든 최신 브라우저**(TwinDesk Web) |
| 릴리스 파일 | v3.5.1 자산 **22개**(합계 약 **2.26 GB**, 2026-12-28 11:05 KST까지 내려받기 **16,380회** · 전 릴리스 누적 **285,950회**) — Windows 설치·포터블·Pro, macOS dmg 2종, Linux .deb·AppImage·Arch·Pro, Android APK 2종·TV APK, `TwinDesk.ipa`(6.29 MB), `SHA256SUMS.txt` |
| 만든 곳 | GitHub 사용자 [InukaAsith](https://github.com/InukaAsith)(Inuka Asith, 개인 개발자). 저장소 소개: “free and open source software (GPL-3.0), made by one developer, Inuka Asith” · 기여자 67명 · 기업 공식 제품이 아닌 개인·커뮤니티 프로젝트 |

> **숫자 이야기**: 공식 OpenGraph 카드(`opengraph.githubassets.com/1/InukaAsith/TwinDesk`)에는 **Contributors 72 · Issues 52 · Discussions 31 · Stars 8k · Forks 690** 이 찍혀 있습니다. 11:05 KST API 실측과 맞는 값은 이슈 52 · 토론 31 · 포크 690이고, 별은 8k로 반올림돼 실제 8,101과 다릅니다. **Contributors 72는 API 기여자 목록 67명(전체 페이지 조회)과 5명 차이**가 나는데, OG 카드는 스냅샷이라 집계 시점·방식이 다를 수 있습니다. 이 글은 OG 카드가 아니라 **API 실측**을 기준으로 적었습니다. `open_issues_count` 52는 이슈와 PR을 합친 값이라 열린 이슈 목록을 전부 받아 확인했고, **52건 모두 이슈이고 연결된 PR은 0건**입니다(GraphQL `pullRequests(states: OPEN)`도 0). 최근 열린 이슈를 보면 HyperOS 재부팅 뒤 알림 설정 풀림(#759), Wayland 화면 확장 시 배율 변경(#758), 화면 창 깜빡임(#750), Linux Hyprland에서 Notchie 창 장식(#740), iPad 확장 화면 터치 위치(#647), 내장 iOS 서명 Apple 로그인 실패(#572) 등이 올라와 있습니다. 릴리스 노트는 **“3.5.1이 3.5.0을 대체한다”** 고 적고 있으며, 릴리스 목록에 `v3.5.0`은 없습니다.

## 프로젝트 소개: 양쪽 기기를 한 책상처럼

TwinDesk의 기본 동작은 단순합니다. 컴퓨터에 TwinDesk를 깔면 **Electron 앱**이 창·페어링·세션을 맡고, 그 옆의 **네이티브 헬퍼**(macOS Swift, Windows C#, Linux C)가 입력 캡처·주입, 가상 디스플레이, 창 캡처, 네이티브 드래그 앤 드롭처럼 OS가 쥐고 있는 일을 합니다. 헬퍼 안에는 **Rust로 짠 입력 레인 `tdfast`** 가 들어가 마우스 이동을 UDP 위 암호화 패킷으로 나릅니다. 기기 사이의 연결은 로컬 네트워크의 **TLS 세션(TCP 47800)**, 폰의 USB 케이블(adb), **블루투스 LE**(TwinDesk 자체 GATT 파이프), 필요할 때 켜는 **Wi-Fi Direct·핫스팟** 중 상황에 맞는 것을 쓰고, 발견은 UDP 47801로 합니다.

### 핵심 기능을 한 묶음으로 보면

| 영역 | 무엇을 하나 | 세부 사실(README 기준) |
| :--- | :--- | :--- |
| 마우스·키보드 | 화면 가장자리로 포인터·키보드를 넘겨 여러 컴퓨터를 하나처럼 | 트랙패드 제스처·미디어 키·Caps Lock·밝기 따라감, 커서 고정(Scroll Lock, Mac F14), 키를 누르고 있는 동안만 넘기는 “Hold a key to cross”, 비상 복귀 `Control+Alt+Command+Esc`, 오른쪽 Ctrl(맥은 오른쪽 Command)으로 창을 다른 컴퓨터로 드래그 |
| 화면·앱 | 확장 디스플레이·미러링·원격 화면, 다른 컴퓨터의 앱을 별도 창으로 | H.264/H.265 하드웨어 인코딩 최대 4K, Fastest/Smooth/Steady, 프레임 상한·프레임 생성 선택, 필압·기울기·지우개 펜 입력, 윈도우는 확장 크기 320~7680 커스텀, Linux는 GNOME·X11에서 확장 |
| 파일·클립보드 | 파일을 화면 가장자리로 끌어다 놓기, 양방향 클립보드, 공유 폴더, `ssh twindesk` | 클립보드 이미지 최대 10 MB, 비밀번호 관리자 항목 제외, 최근 목록·암호화 기록(1일~1년), 폴더는 네트워크 드라이브처럼, TwinDesk Drive는 클라우드 없이 모든 컴퓨터의 한 폴더 동기화(안드로이드 11+·아이폰은 앱이 열려 있을 때) |
| 소리·카메라·알림 | 한 컴퓨터 소리·마이크를 다른 쪽으로, 카메라를 **TwinDesk Camera** 웹캠으로, 알림을 네이티브 알림으로 | 기능마다 양방향 스위치가 따로, Wake-on-LAN, ReZume(보던 웹페이지·영상 시점·문서를 다른 컴퓨터에서 이어 보기 — 끄는 게 기본) |
| 안드로이드 폰 | 전화 받기·걸기, 문자(SMS·WhatsApp·Instagram·Telegram), 사진·앱 미러링, 단일 앱 창, 폰 카메라·마이크 | 화면·앱 창·터치·마우스·키보드·카메라는 **무선 디버깅**(Android 11+) 필요, 파일·클립보드·알림·전화·문자·사진은 불필요, 폰 전체 저장소(Phone Files), 맥에서는 Finder에 Mount |
| 아이폰·아이패드 | 앱 없이 `twindesk.local`(**TwinDesk Web**), 또는 사이드로드한 **IPA 앱**, 아이폰 화면은 **AirPlay** 수신 | 아래 ‘아이폰·아이패드’ 절에서 자세히 |
| 멀티데바이스(Mesh) | 최대 **10대**를 한 번에 연결, 장치 지도·클립보드·알림 풀·화면 맵 공유 | 셋 이상일 때만 켜기 권장, 폰은 한 번에 한 컴퓨터, Linux는 같은 Wi-Fi만, 문서 드래그는 아직 한 대씩 |

### v3.5의 플러그인 스토어와 새 디자인 ‘Aether’

v3.5의 캐치프레이즈는 **“Make it yours”** 입니다. TwinDesk를 쓰는 사람이 기능 자체를 플러그인으로 붙이는 구조로 바뀌었습니다.

- **플러그인 스토어**: **General › Plugins & Modules › Open › Browse**(Mac·윈도우·리눅스, 3.4 이상). 설치 전에 각 플러그인이 무엇을 쓸 수 있는지 보여 주고, 모든 플러그인은 오픈소스이며 목록에 올리기 전에 읽어 본다고 합니다. README에 소개된 플러그인은 **Notchie**(화면 가장자리 노치형 대시보드, MacBook에서는 진짜 노치 사용, 3.4.2 필요), **AI agents**(Claude·Cursor·Codex 등이 문자 조회·연락처 찾기·사진 저장·파일 전송을 대신하되 권한은 Off/Ask/Allow, 보내기 전 정확한 내용을 창으로 보여 주고 Stop 버튼 상시), **Command palette**(단축키 하나로 모든 동작·기기·연락처·설정 검색), **Crossing animations**(포인터가 화면을 넘을 때 8가지 애니메이션), **Key mapping**(폰 게임을 키보드·마우스·컨트롤러로), **Automations**(“걸어 나가면 잠금” 같은 규칙 12종 기본 제공), **LocalSend**(LocalSend 앱과 파일·텍스트 주고받기), **Pastels** 테마, **TwinDesk CLI**(터미널·스크립트용 명령 24개), **Ping**(컴퓨터 응답 속도)입니다. 플러그인 저장소 [`InukaAsith/twindesk-plugins`](https://github.com/InukaAsith/twindesk-plugins)(GPL-3.0, 2026-12-23 생성)에는 2026-12-28 기준 **16개 폴더**가 있습니다(`ai-agents`, `automations`, `classic-glass`, `classic-simple`, `command-palette`, `crossing-animations`, `flick`, `key-mapping`, `localsend`, `neko`, `notchie`, `pastels`, `ping`, `shared-canvas`, `shared-notepad`, `twindesk-cli`). **플러그인을 하나도 켜지 않으면 아무것도 돌지 않습니다.**
- **새 디자인 Aether**: 유리 아이콘, 차분한 카드, 강조색을 따라가는 배경, 그림으로 고르는 설정 화면, 아이콘·그룹이 있는 검색(⌘K/Ctrl+K), 단색 강조색. 안드로이드·아이폰·아이패드도 같은 모습이고, 예전 디자인(Classic Glass·Classic Simple)은 스토어 테마가 됐습니다. 테마는 색과 모서리만 바꾸는 것이라 코드 없이 누구나 만들 수 있습니다.
- **그 밖의 v3.5 변경**: 블루투스 없이 컴퓨터로 폰 통화 소리 듣기(Android 13+, 무선 디버깅 또는 USB), WhatsApp·Discord·게임 보이스챗 소리, 양방향 미디어 카드, 메시지 보관·읽음 처리·폰에서 삭제·여러 명에게 보내기, Android Deck의 책상 시계, 연결 문제 진단 도구, 스피커 여러 개 동시 출력, 프랑스어·인도네시아어 추가(총 16개 언어), 할 일 없을 때 작업을 거의 하지 않는 가벼운 창.
- **v3.4의 변화도 함께 기억할 만합니다**: 홈 화면을 카드로 직접 구성, 사이드바 재정렬·그룹, 나만의 페이지, 기기 종류별 레이아웃, 기능별 on/off 창, **QR 코드로 파일·폴더·텍스트 공유**(TwinDesk 없는 기기도 브라우저로 받기, 링크는 10분 뒤 만료), 끊긴 대용량 전송 이어하기, 아이폰·안드로이드에서도 TwinDesk Drive와 동기화 폴더.

### 에디션: Standard · Professional(TwinDesk Pro, 무료) · Portable

모든 에디션이 무료 오픈소스(GPL-3.0)이고 계정도 결제도 없습니다. 어느 에디션 위에 덮어 설치해도 페어링과 설정은 유지됩니다.

- **TwinDesk(Standard)**: 일반 다운로드. 컴퓨터와 폰 사이의 모든 기능.
- **TwinDesk Professional**(파일 이름이 `FullKVM`, README 버튼에는 “TwinDesk Pro”): **윈도우와 리눅스 전용**이며 **무료**입니다. 시스템 서비스를 추가해 일반 앱이 닿지 못하는 **UAC 프롬프트, 잠금 화면, Ctrl+Alt+Del, 관리자 권한으로 실행한 창, polkit, 재시작·로그아웃 뒤 로그인 화면**까지 마우스·키보드가 작동합니다(**Login & UAC** 페이지, Linux는 **Login & admin**). 폰의 지문·Face ID나 Touch ID·Windows Hello로 컴퓨터 잠금을 풀고 로그인하는 **생체 인증 잠금 해제**, Mesh 관리자 기능도 들어 있습니다. Standard 에디션은 이 페이지들을 보여 주지만 안에 그 기능은 없습니다.
- **TwinDesk Portable**(윈도우): 설치 없이 실행하는 exe 하나. 관리자 권한으로 실행하면 방화벽·폴더 공유·Wake-on-LAN까지 하고, 드라이버·Login & UAC·통화 소리는 설치판이 필요합니다.

> **언어 이야기**: GitHub 언어 비율은 **JavaScript 22.5 MB**가 압도적이지만(TypeScript가 아니라 Electron의 JS), README가 강조하는 성능 핵심은 JavaScript 밖에 있습니다. 마우스 이동은 JavaScript를 거치지 않고 OS 입력 훅 → 네이티브 헬퍼 → **Rust `tdfast`** → UDP 소켓으로 지나가고, 파일은 별도 유틸리티 프로세스(**fx2**)가 병렬 범위로 나눠 옮깁니다. README 측정치로 PC에서 맥으로 작은 파일 10,000개를 **48초 안에** 옮겼고, 맥북 에어에서 창을 열고 안드로이드 폰을 연결한 상태로 모든 TwinDesk 프로세스 합계가 **147 MB**(상주 메모리), 맥 트레이에서 앱 CPU 약 **0.3%**·헬퍼 0%였다고 합니다. 수치는 README 작성 시점의 자체 측정입니다.

## 기존 대안과 비교: Phone Link · KDE Connect · Synergy · Intel Unison

TwinDesk는 저장소 주제 태그부터 `phone-link-alternative`, `kde-connect-alternative`, `intel-unison-alternative`, `synergy-alternative`, `sidecar-alternative`를 달고 있습니다. README의 비교표는 **2026년 11월 작성**된 프로젝트 자체 정리이고, 인텔 유니슨은 외부 공식 문서로 상태를 따로 확인했습니다.

| | **TwinDesk** | Microsoft Phone Link | KDE Connect | Synergy 3 | Intel Unison | Apple Continuity·Universal Control·Sidecar |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 컴퓨터 | Mac·윈도우·리눅스 | 윈도우 | 리눅스·윈도우·맥 | Mac·윈도우·리눅스 | 윈도우 11(중단) | Mac |
| 폰 | 안드로이드·아이폰·아이패드·브라우저 | 안드로이드(전체), 아이폰(기능 적음) | 안드로이드(전체), 아이폰(기능 적음) | — | 안드로이드·아이폰(중단) | 아이폰·아이패드 |
| 마우스·키보드 넘기기(KVM) | ✅ 컴퓨터 간 + 안드로이드 폰까지 | ✗ | ✗ | ✅ | ✗ | iPad만 |
| 클립보드·파일 양방향 | ✅ 텍스트·이미지·파일·폴더 | ✅ | ✅ 텍스트·파일 | ✅ 텍스트(이미지 ◐) | 중단 | ✅ (AirDrop) |
| 화면 미러링·제어, 폰 앱을 창으로 | ✅ (안드로이드 전체, 아이폰은 컴퓨터 화면 보기·앱은 iOS 제약) | ✅ 일부 폰 | ✗ | ✗ | 중단 | ✅ (EU 밖) |
| 확장 디스플레이·원격 화면 | ✅ 최대 4K | ✗ | ✗ | ✗ | 중단 | ✅ Sidecar |
| 전화 받기·문자 | ✅ 안드로이드(SMS·WhatsApp·Instagram·Telegram) | ✅ SMS | ◐ 알림·음소거 / ✅ SMS | ✗ | 중단 | ✅ iMessage·SMS |
| 계정·라이선스 | **없음 · 무료(GPL-3.0)** | Microsoft 계정 | 없음 · 무료 | **유료 라이선스** | — | Apple ID |
| 클라우드 의존 | 없음(기기 직접 연결, 선택한 Tailscale·자체 릴레이) | 있음 | 없음 | 없음 | 있음 | iCloud·Apple |

> **본지 확인(2026-12-28)**: **Intel Unison은 이미 종료된 제품**입니다. 인텔 고객지원 문서(Article 000102120, 2026-01-05 검토)는 “2025년 6월 제조 중단, **2026년 1월 1일부터 제품·드라이버 다운로드 불가**, 인텔 지원 종료”라고 안내하고, Lenovo Aura Edition PC 이용자는 **Lenovo Smart Connect**를 쓰라고 적습니다. 즉 TwinDesk의 ‘인텔 유니슨 대안’이라는 표현은 **지금은 사라진 선택지의 빈자리**를 겨냥한 것입니다. 나머지 비교표 항목은 TwinDesk README가 2026년 11월에 정리한 **자체 평가**이며, 본지가 Phone Link·KDE Connect·Synergy를 직접 써서 검증한 것이 아닙니다. 예를 들어 경쟁 제품의 기능은 버전이 올라가면 달라질 수 있으니 도입 전 각 제품 공식 문서를 함께 보세요.

정리하면 이렇습니다. **윈도우 + 안드로이드만** 있다면 Phone Link가 기본 내장이라 가장 간단합니다. **애플 기기끼리**만 있다면 Continuity·Universal Control·Sidecar가 매끄럽습니다. **맥과 윈도우 PC, 리눅스가 섞여 있고 여기에 아이폰까지 붙이면서 클라우드 없이** 쓰고 싶다면, Synergy(유료, 키보드·마우스만)와 Deskflow·ShareMouse(같은 역할, 무료 포함)로는 화면·파일·전화가 안 되고, KDE Connect는 화면 미러링·확장 디스플레이가 없으며, Phone Link는 맥·리눅스를 지원하지 않습니다. 그 빈칸을 한 앱으로 채우는 것이 TwinDesk의 자리입니다.

## 어떻게 쓰는지: 아이폰·윈도우·맥별 설치와 연결

TwinDesk의 기본 순서는 어느 OS든 같습니다. ① 각 기기에 앱을 설치(아이폰은 설치 없이 웹으로도 가능) → ② 양쪽에서 TwinDesk를 엽니다(같은 네트워크·블루투스·폰 USB 케이블이면 서로 찾음) → ③ **6자리 코드 확인 또는 QR 스캔으로 한 번만 페어링**(USB 케이블이면 Allow) → ④ 필요한 기능만 켭니다. **모든 기능은 새 설치에서 꺼져 있고, 켜기 전에는 메모리에 올라오지도 않습니다.**

### ① 아이폰·아이패드: 세 갈래 길

용진 님처럼 아이폰을 쓰는 분에게 중요한 부분이라 세 가지 길을 나눠 설명합니다. 결론부터 말하면 **처음엔 TwinDesk Web(`twindesk.local`)** 으로 10초 만에 붙어 보고, 마음에 들면 **IPA 앱**을 사이드로드해 백그라운드 블루투스·아이폰 화면 공유·사진 기능을 얻고, **아이폰 화면 미러링**만 필요하면 **AirPlay 수신**을 쓰는 조합이 자연스럽습니다.

| | 🌐 **TwinDesk Web** | 📱 **IPA 앱** | 📺 **AirPlay 수신** |
| :--- | :--- | :--- | :--- |
| 설치 | 없음. Safari에서 열고 *홈 화면에 추가* 가능 | AltStore·SideStore·서명 도구(본인 Apple ID) 또는 컴퓨터의 TwinDesk iPhone 페이지 | 아이폰은 아무것도 안 함(iOS 기본 AirPlay) |
| 붙는 방식 | **같은 Wi-Fi만** | Wi-Fi·USB 케이블(맥만)·블루투스 | 같은 Wi-Fi |
| 컴퓨터 화면 보기·확장 | ✅ 미러·확장, 터치, 트랙패드 모드, 키보드, 소리, 아이패드는 Apple Pencil 펜 | ✅ 같음 + 필압·기울기·지우개 | ✗ (반대 방향) |
| 아이폰 화면을 컴퓨터로 | 컴퓨터의 AirPlay 수신기를 통해 미러링 | ✅ **Share Screen**(전체 앱을 창으로, AirPlay도 가능) | ✅ **이것이 목적**(화면+소리) |
| 파일·클립보드·컴퓨터 알림·Ring/Lock/Sleep·Remote(트랙패드·키보드·게임패드)·카메라·마이크 | ✅ | ✅ | ✗ |
| 아이폰 사진을 컴퓨터에서 | Shortcuts 경유 | ✅ 사진 페이지 | ✗ |
| 사진을 컴퓨터에서 · 미디어 · Shortcuts · Back Tap | Shortcuts(사진은 Shortcuts 경유) | ✅ 사진 페이지, 컴퓨터 Now Playing을 잠금 화면에, Shortcuts·Back Tap | ✗ |
| 백그라운드 | 블루투스 전환 없음(같은 Wi-Fi 세션만) | 블루투스로 내려가고, 화면·큰 파일은 앱 열면 재개 | ✗ |
| 알림 받기 | *홈 화면에 추가* 시 Web Push(자기 컴퓨터가 보냄) | 컴퓨터 알림만 아이폰으로 | ✗ |

#### (a) TwinDesk Web — 앱 없이 `twindesk.local`

1. **컴퓨터에서**: TwinDesk › **TwinDesk Web** 페이지를 열고 스위치를 켭니다. 페어링 코드와 QR 코드가 나타납니다(Mac·윈도우·리눅스, 1:1 및 멀티데바이스 모드 지원).
2. **아이폰에서**: 같은 Wi-Fi에 연결한 뒤 Safari를 열고 주소창에 **`twindesk.local`** 을 입력하거나, 카메라로 QR 코드를 비춥니다.
3. **코드를 한 번 입력**하면 페어링 끝. 컴퓨터 사이드바에 브라우저가 기기 하나로 나타납니다.
4. **권장(선택)**: 공유 › **홈 화면에 추가**. 앱처럼 열리고 스스로 연결되며, 컴퓨터 알림이 **Web Push**(중간 서버 없이 자기 컴퓨터가 보냄)로 진짜 알림처럼 도착합니다.

브라우저에서 되는 일은 컴퓨터 화면 받기(미러 또는 추가 디스플레이, 터치·트랙패드 모드·키보드·소리, 아이패드는 **Apple Pencil 펜**), 파일 양방향과 **Drop**(메모·링크·사진을 주고받는 채팅 같은 공간), 클립보드 양방향, 컴퓨터 알림, **Ring·Lock·Sleep**, Remote(터치패드·키보드·게임패드·폰 카메라·마이크), Shortcuts 동작입니다. 같은 네트워크에 컴퓨터가 여러 대면 페어링 페이지에 목록이 나와 고를 수 있습니다.

**Web의 한계**는 분명합니다. **같은 Wi-Fi에서만** 되고(USB·블루투스·Wi-Fi Direct 없음), **아이폰 Safari에서는 아이폰 자기 화면을 보내는 기능이 빠집니다**(화면 송출은 AirPlay 또는 IPA 앱의 Share Screen). 드래그 앤 드롭, TwinDesk Drive, ReZume, 아이폰 알림의 컴퓨터 전달, 전화·문자는 Web에서도 iOS 제약대로 안 됩니다. 공유 폴더는 컴퓨터 폴더만 보입니다.

#### (b) IPA 앱 — AltStore·SideStore 또는 컴퓨터 서명

TwinDesk는 아직 App Store에 없습니다(README는 앱 스토어 등록 비용을 스폰서십으로 마련한다고 적습니다). 대신 **서명되지 않은 IPA**(v3.5.1, 6.29 MB, 번들 `com.twindesk.ios`, 최소 iOS/iPadOS 16.0)를 본인 Apple ID로 서명해 설치합니다.

- **AltStore·SideStore 방식**: 아이폰에 [AltStore](https://altstore.io) 또는 [SideStore](https://sidestore.io)를 설치한 뒤 저장소 `https://raw.githubusercontent.com/InukaAsith/TwinDesk/main/altstore.json` 을 추가하고 TwinDesk를 설치합니다. 저장소가 새 버전을 알려 주며, **무료 Apple ID로 설치한 앱은 7일마다 다시 서명**해야 하는데 AltStore·SideStore가 백그라운드에서 자동 갱신합니다. 처음 한 번은 **설정 › 일반 › VPN 및 기기 관리**에서 Apple ID를 개발자로 신뢰해야 할 수 있습니다.
- **컴퓨터가 대신 서명(3.2의 선택 기능, 기본 꺼짐)**: Mac·윈도우·리눅스의 **TwinDesk iPhone** 페이지에서 본인의 무료 Apple ID로 서명해 케이블이나 Wi-Fi로 설치하고 만료 전에 갱신합니다. 업데이트도 같은 방식으로 합니다. 개인정보 문서에 따르면 Apple ID와 비밀번호는 **Apple에만** 보내고 저장하지 않으며, 인증서·로그인 세션은 아이폰 키체인에, *Keep a copy*를 끄지 않으면 암호화된 사본이 컴퓨터의 시스템 보안 저장소에 보관됩니다. 다만 Apple 로그인에 필요한 기기 식별 데이터를 **제3자 anisette 서버(`ani.iloader.app`)** 에서 받습니다. 또한 2026-12-28 기준 **내장 iOS 서명기가 Apple 로그인에 실패한다는 이슈 #572**(-29004, macOS 27.3·TwinDesk 3.3.5)가 열려 있으니, 컴퓨터 서명이 막히면 AltStore/SideStore로 돌아가세요.

**IPA 앱에서 늘어나는 것**: 컴퓨터 화면을 아이폰·아이패드에 미러·확장(터치, 트랙패드 모드, Apple Pencil 필압·기울기·지우개), **Share Screen**(방송 확장으로 아이폰의 모든 앱 화면을 컴퓨터 창에 — 화상회의 발표처럼), 파일 양방향과 공유 시트의 *Send to Computer*·*Files*의 컴퓨터 폴더, 컴퓨터의 Photos 페이지에서 아이폰 사진·동영상(최신순), 클립보드 양방향·컴퓨터 알림·컴퓨터 소리를 아이폰으로, 아이폰 카메라·마이크를 컴퓨터로, Remote(터치패드·키보드·게임패드·음성 입력), Media(컴퓨터의 Now Playing을 잠금 화면에), **Wi-Fi·USB 케이블(맥)**·**블루투스**(화면이 꺼지면 세션이 블루투스로 내려갔다가 TwinDesk를 열면 Wi-Fi로 복귀), Shortcuts·Back Tap입니다. iOS 26에서는 탭 바(리퀴드 글라스), 아이패드는 두 칸 사이드바·드래그 앤 드롭·키보드 단축키를 씁니다.

**아이폰의 한계(iOS 제약)** — 저장소의 정식 제한사항 문서(`docs/guide/known-limitations.md`)에 적힌 내용입니다.

- App Store 버전이 없습니다. IPA는 AltStore·SideStore 또는 컴퓨터의 TwinDesk iPhone 페이지로 설치하며, 무료 Apple ID 서명은 7일마다 자동 갱신됩니다.
- **전화·문자·폰 저장소 접근 불가**: iOS가 앱에 그 권한을 주지 않습니다. (안드로이드에 있는 전화 받기·문자·Phone Files가 아이폰에는 없습니다.)
- **컴퓨터 마우스가 아이폰 화면으로 넘어가지 않습니다**: iOS가 다른 앱의 입력 주입을 허용하지 않습니다.
- **배경에서는 블루투스로 내려가고**, 화면과 큰 파일은 TwinDesk를 다시 열 때까지 기다립니다.
- Wi-Fi Direct·핫스팟 없음, 화면 가장자리로 파일 끌기 없음, ReZume 없음, TwinDesk Drive는 앱이 열려 있을 때만, 공유 폴더는 컴퓨터 폴더만 Files에 보임, Mesh에서는 한 번에 컴퓨터 한 대.

#### (c) AirPlay 수신 — 아이폰 화면을 컴퓨터로

TwinDesk **3.0**부터 **윈도우 PC와 리눅스 PC가 AirPlay 수신기**가 됩니다(수신기는 UxPlay 기반, Mac은 macOS 자체 AirPlay 수신기 사용 — TwinDesk 페이지가 켜는 곳과 아이폰에서 누를 세 단계를 안내). 아이폰 제어 센터 › **화면 미러링**에서 Apple TV 옆에 컴퓨터 이름이 보이고, 고르면 **아이폰 화면과 소리가 통째로** 컴퓨터에 나타납니다. 앱 설치가 필요 없고, 프레젠테이션·데모·게임 화면·사진 앱의 AirPlay(영상·음악만 보내기)에도 씁니다. 단 **단방향 화면·소리 미러링**이라 컴퓨터에서 아이폰을 조작하거나 파일·클립보드를 주고받지는 못합니다. 아이폰 파일을 주고받으려면 TwinDesk Web·IPA 앱의 Files/공유 시트를 쓰면 됩니다.

### ② 윈도우 PC

- **내려받기**: [릴리스 v3.5.1](https://github.com/InukaAsith/TwinDesk/releases/tag/v3.5.1)에서 `TwinDesk-Setup-3.5.1.exe`(x64) 또는 ARM은 `TwinDesk-Setup-3.5.1-arm64.exe`. 설치 없는 **Portable**은 `TwinDesk-Portable-3.5.1.exe`, 잠금 화면·UAC·Ctrl+Alt+Del까지 쓰는 **Pro(무료)** 는 `TwinDesk-FullKVM-Setup-3.5.1.exe`입니다. 해시는 같은 릴리스의 `SHA256SUMS.txt`로 확인합니다(PowerShell: `Get-FileHash .\TwinDesk-Setup-3.5.1.exe`).
- **첫 실행**: 브라우저가 “자주 내려받지 않는 파일”이라고 경고하면 **유지**(Edge는 ⋯ › 유지 › 자세히 보기 › 계속 유지), 설치 파일이 **Windows protected your PC**(SmartScreen)를 띄우면 **추가 정보 › 실행**을 누릅니다. **Smart App Control**이 켜진 윈도우 11에서는 서명 없는 앱이 ‘실행’ 버튼도 없이 막히고, 끄는 것 말고 방법이 없으며 윈도우 11 많은 버전에서 다시 켜려면 윈도우를 재설치해야 합니다. 방화벽 규칙은 설치 파일이 모든 네트워크 프로필용으로 추가합니다. 화면 **확장**을 처음 쓰면 가상 디스플레이 드라이버를 설치합니다.
- **윈도우 제약**: **Windows on ARM은 Extend(확장) 불가**(가상 디스플레이 드라이버를 코드 무결성이 거부, #14), 블루투스 헤드셋이 PC에 연결돼 있으면 폰 통화 소리가 폰에 머묾, UAC·잠금 화면은 Standard에서 안 되고 Pro의 Login & UAC 페이지에서 켜야 함(Pro는 윈도우·리눅스만 지원).
- **확인**: Windows Defender가 오래된 설치 파일을 `Trojan:Win32/Wacatac.B!ml`로 오탐한 이슈 #12가 열려 있습니다(개발 도구가 흔히 겪는 오탐으로 README도 제한사항에 적음). 출처가 GitHub 릴리스이고 SHA-256이 맞는지 확인한 뒤 예외 처리 여부를 판단하세요.

### ③ 맥 (macOS 13 Ventura 이상)

- **내려받기**: Apple silicon은 `TwinDesk-3.5.1-arm64.dmg`, Intel은 `TwinDesk-3.5.1-x64_Intel.dmg`. 가장 쉬운 길은 Homebrew로, 설치 즉시 Gatekeeper 단계 없이 열립니다.

```sh
brew install --cask inukaasith/twindesk/twindesk
brew upgrade --cask twindesk   # 업데이트 (실행 중이었다면 스스로 다시 열림)
```

- **dmg로 설치하면**: Applications로 끌어다 놓고 열면 macOS가 “확인할 수 없음”을 띄웁니다. **완료**(Move to Bin 아님)를 누른 뒤 **시스템 설정 › 개인정보 보호 및 보안** 아래 보안에서 “TwinDesk가 차단됨” 옆 **그래도 열기** → 암호 → 다시 **그래도 열기**. “손상되었습니다”가 뜨면 손상된 게 아니라 격리 속성 때문이므로 터미널에서 아래를 실행한 뒤 다시 엽니다.

```sh
xattr -dr com.apple.quarantine /Applications/TwinDesk.app
```

- **첫 실행 권한**: **화면 기록**, **손쉬운 사용**, **입력 모니터링**을 한 번 요청하고, 이후에는 General 페이지에서 권한 상태를 보여 줍니다. DMG는 **공증(notarization)되지 않았습니다**(#75 열림).
- **맥 참고**: 맥은 macOS 자체 AirPlay 수신기가 있어 아이폰 화면 미러링은 그쪽을 씁니다. TwinDesk Professional(로그인·잠금 화면 제어, 생체 인증 잠금 해제)은 **윈도우·리눅스 전용**이라 맥에는 없습니다(맥용 요청 이슈 #703). 맥은 TwinDesk iPhone 페이지의 서명·설치도 할 수 있습니다.

### ④ 리눅스 · 안드로이드 · TV (짧게)

- **리눅스**: `.deb`(amd64·arm64), AppImage, Arch `pkg.tar.zst`, Nix(`nix run github:InukaAsith/TwinDesk`), APT 저장소. X11과 Wayland 모두 지원하며, Wayland에서는 입력 접근을 **TwinDesk 헬퍼에만** 주는 setgid 복사본을 설치하고(계정을 `input` 그룹에 넣지 않음) 한 번 로그아웃·로그인합니다. `firewalld`가 인바운드 UDP를 막으면 입력 레인이 서지 않고 기존 TCP 세션으로 자동 폴백합니다.
- **안드로이드**: Android 10+에서 `TwinDesk-3.5.1.apk`(일반) 또는 `TwinDesk-3.5.1-full.apk`(전체: 알림 접근·SMS 권한·손쉬운 사용 추가). Play Protect가 다운로드한 앱의 알림·문자·손쉬운 사용 권한을 막기 때문에, **전체 앱은 컴퓨터가 무선 디버깅으로 대신 설치**해 주는 방식이 편합니다(설정·페어링 유지). 손으로 설치했다면 Android 13+에서 **설정 › 앱 › TwinDesk › ⋮ › 제한된 설정 허용**을 켜야 합니다. 샤오미·레드미·POCO는 **USB 디버깅(보안 설정)** 도 추가로 켜야 터치·마우스·키보드가 됩니다.
- **무선 디버깅 한 번**: 개발자 옵션 › 무선 디버깅 › 페어링 코드로 기기 페어링에서 6자리 코드를 컴퓨터에 입력합니다. 이후에는 TwinDesk가 필요할 때 무선 디버깅을 스스로 켜고 포트를 따라갑니다.
- **Android TV·Google TV**: `TwinDesk-TV-3.5.1.apk`(Android TV 7.0+)를 설치해 페어링하면 컴퓨터 화면·소리·파일을 TV로 보내고, TV 설정 › 접근성에서 커서·키보드를 켜면 포인터가 TV까지 넘어갑니다.

### ⑤ 첫 연결과 페어링

- **같은 네트워크**에서 양쪽 TwinDesk를 열면 Nearby devices에 서로 나타납니다. 컴퓨터끼리는 상대를 고르고 양쪽에 같은 **6자리 코드**가 뜨는지 확인, 폰은 Connect › Nearby 또는 컴퓨터 QR 스캔, USB 케이블이면 **Allow**를 누릅니다.
- **블루투스로 페어링**(공유 네트워크가 없을 때): 양쪽 Bluetooth를 켜고, 컴퓨터의 **General › Network and Bluetooth**에서 “Bluetooth with phones”(기본 켜짐)·“Bluetooth with computers”(기본 꺼짐)를 켠 뒤 Nearby devices에서 고르고 양쪽 코드를 확인합니다. 시스템 블루투스 설정에서 페어링하는 게 아닙니다.
- **집 밖**: 양쪽이 같은 **Tailscale** 테일넷에 있으면 서로 찾습니다. 공유기 포트를 여는 대신, 직접 돌리는 **자체 릴레이**(`node relay/twindesk-relay.js --port 47100 --key 'choose-a-secret'`, General › Your own relay)를 선택적으로 쓸 수 있습니다. TwinDesk 회사 서버나 클라우드 릴레이는 없습니다.
- 포트는 **TCP 47800**(세션·파일), **UDP 47801**(발견), 입력 레인과 fx2는 세션마다 양쪽이 정한 포트입니다.

## 어디에 쓰면 좋을까? (주요 활용처)

### 1. 아이폰 사용자의 ‘제2 화면 + 알림·클립보드 허브’

앱을 하나도 설치하지 않고 컴퓨터에서 TwinDesk Web만 켜면, 아이폰 Safari에서 `twindesk.local` 한 줄로 아이패드·아이폰이 컴퓨터의 서브 디스플레이(터치·Apple Pencil 포함)가 됩니다. 컴퓨터 알림이 아이폰에 뜨고, 클립보드·파일이 양방향으로 오가며, Ring·Lock·Sleep으로 컴퓨터를 재우거나 잠글 수 있습니다. “아이폰으로 윈도우 PC를 잠깐 조종하고 싶다”는 상황에서 무료·무계정으로 쓸 수 있는 몇 안 되는 선택지입니다.

### 2. 맥 + 윈도우 PC를 오가는 금융·개발 업무 책상

맥북 옆에 윈도우 데스크톱이나 리눅스 개발 상자를 두는 분이라면, 마우스·키보드 넘기기, 클립보드 공유, 화면 가장자리로 파일 끌어다 놓기, 윈도우 앱을 맥의 자기 창으로 열기, `ssh twindesk` 터미널이 한 앱에서 해결됩니다. TwinDesk Drive로 클라우드 없이 한 폴더를 맞춰 둘 수 있고, v3.4의 **QR 공유**는 TwinDesk가 없는 옆자리 기기에도 파일을 넘기는 데 쓸 수 있습니다.

### 3. 발표·화상회의·강의

아이폰 화면을 **AirPlay 수신**으로 윈도우·리눅스 PC에 띄워 그대로 화면 공유하거나, IPA 앱의 **Share Screen**으로 아이폰 전체 앱 화면을 컴퓨터 창에 띄웁니다. 안드로이드 폰은 무선 디버깅으로 화면·앱·카메라를 컴퓨터로 보내고, **TwinDesk Camera** 웹캠으로 Zoom·Teams·Meet에서 폰 카메라를 쓸 수 있습니다.

### 4. 클라우드에 올리지 않고 폰과 PC 정리

문자·알림·사진·파일이 기기 사이에서만 직접 TLS로 오가므로, 사진 앨범을 클라우드 동기화 없이 컴퓨터 폴더로 옮기거나, 폰 알림·문자를 PC에서 처리하고 싶지만 클라우드 중계를 피하고 싶은 개인·소규모 팀에 맞습니다.

### 5. 안드로이드 태블릿·거실 TV 활용

안드로이드 태블릿을 확장 모니터로 쓰고, Android TV에는 TwinDesk TV를 설치해 컴퓨터 화면·파일을 보내면서 마우스·키보드로 TV 앱을 조작합니다. 안 쓰는 태블릿이 있다면 [Homedroid](/homedroid-android-home-server/)로 홈 서버를 만드는 것과도 조합할 수 있습니다.

### 6. 집밖·이동 중 연결

같은 Wi-Fi가 없어도 블루투스(폰은 “Bluetooth with phones”가 기본 켜짐), 폰 USB 케이블, Wi-Fi Direct·핫스팟(화면·큰 파일용), Tailscale 조합으로 이어집니다. 다만 보안을 위해 아래 주의사항을 먼저 읽으세요.

## 보안 · 프라이버시 · 운영 시 주의사항

### 설계상 좋은 점 (문서 확인)

- **계정·서버·텔레메트리 없음**: TwinDesk는 회원가입도 회사 서버도 없고, 분석·광고·원격측정·충돌 보고를 보내지 않습니다. 기기끼리 로컬 네트워크·블루투스 LE·Wi-Fi Direct·USB·Tailscale·(선택한) 자체 릴레이로만 통신합니다. 외부 요청은 **GitHub 공개 릴리스 업데이트 확인**(General › Updates에서 끌 수 있음)뿐입니다.
- **페어링**: 양쪽에 6자리 코드가 뜨고(호스트 인증서 지문과 양쪽 논스에서 파생, 어느 쪽도 코드를 고를 수 없음) 양쪽 사용자가 확인합니다. 같은 주소에서 5번 실패·취소하면 10분 동안 잠깁니다. 인증 전 소켓은 70초 뒤 닫고 주소당 최대 16개만 유지합니다.
- **세션 암호화**: 모든 세션은 페어링 기기 인증서에 **핀 고정된 TLS**(TCP 47800)이고, 토큰은 저장된 해시와 상수 시간 비교합니다. 입력 레인(tdv2)은 UDP 위 **AES-256-GCM**, 세션마다 HKDF-SHA256으로 방향별 키를 만들고 64패킷 재전송 창을 씁니다. **파일 전송은 기본 암호화**이며 파일 페이지의 *Encrypt file transfers*를 끄면 속도를 위해 로컬 네트워크에서만 평문으로 가되 세션 토큰은 유지합니다.
- **권한 최소화**: 기능마다 스위치가 있고 기본은 모두 꺼짐. 비밀번호 관리자가 비공개로 표시한 항목은 클립보드로 안 보냄. 클립보드·알림 기록은 켤 때만 암호화 보관. **Connection › Forget**을 하면 그 기기의 토큰이 즉시 무효화됩니다.

### 꼭 챙길 주의사항

- **라이선스(GPL-3.0)**: 무료로 쓰고 고쳐 쓰는 것은 자유지만, 수정본을 배포(사내 배포·파생 제품 포함)하면 GPL-3.0 조건에 따라 소스 제공·고지 의무가 생깁니다. DeskPad(MIT)·UxPlay 등 제3자 코드는 `THIRD_PARTY_NOTICES`에 따로 정리돼 있습니다.
- **페어링 토큰은 키체인이 아니라 파일**: 앱 데이터 폴더(`%APPDATA%\MacShare`(윈도우), `~/Library/Application Support/MacShare`(macOS), `~/.config/MacShare`(리눅스))에 OS 파일 권한으로만 보호됩니다. PC 계정을 쓸 수 있는 사람은 토큰을 복사할 수 있으니, 공유 PC·다중 사용자 계정에서는 쓰지 말고 디스크 암호화·계정 잠금을 함께 쓰세요.
- **네트워크 노출 범위**: 페어링 코드가 사실상 유일한 입구(비밀번호·2단계 인증·계정 없음)입니다. **공유기 포트 포워딩으로 인터넷에 열지 말고**, Tailscale·자체 릴레이처럼 접근이 제한된 경로만 쓰세요. 발견용 UDP 47801은 기기 이름·ID·종류·포트·인증서 지문을 LAN에 뿌리고, 블루투스 LE도 탐색 중에는 이름을 advertisement합니다.
- **윈도우 방화벽 규칙은 모든 네트워크 프로필**: 윈도우는 새 Wi-Fi를 대개 ‘공용’으로 두고, TwinDesk가 거기서도 동작해야 해서 생긴 설계입니다(페어링은 여전히 컴퓨터 앞 사람의 승인 필요). 카페·호텔 공용 Wi-Fi에서는 필요한 기능만 켜고, 불필요하면 **Connection › Forget** 또는 기능 스위치를 끄세요. Tailscale에서는 **테일넷 접근 규칙을 그대로 따르므로**, 테일넷에 들어올 수 있는 누구나 페어링을 시도할 수 있습니다.
- **TwinDesk Pro(전체 KVM)는 관리자 권한 서비스**: 잠금 화면·로그인 화면·UAC·Ctrl+Alt+Del·생체 인증 잠금 해제를 다루는 만큼 권한이 큽니다. 회사 PC에서는 허가 없이 설치하지 말고, 승인받을 때는 이 기능 범위를 함께 적으세요. 생체 인증은 지문·얼굴이 기기를 떠나지 않고 일회용 챌린지 서명(Windows Hello·Touch ID)으로 확인하며, 몇 번 틀리면 15분 잠금이지만, 잠금 해제용 폰·인증키가 오염되면 위험이 커집니다.
- **아이폰 IPA와 Apple ID**: 앱 스토어 밖 사이드로드 앱이고 7일마다 무료 서명을 갱신해야 합니다. **TwinDesk iPhone** 서명 기능은 Apple ID·비밀번호를 Apple에만 보내고 저장하지 않지만, Apple 로그인에 필요한 **제3자 anisette 서버(`ani.iloader.app`)** 를 쓰고, *Keep a copy*를 끄지 않으면 암호화 인증서 사본이 컴퓨터에 남습니다. 회사 Apple ID로는 쓰지 말고, 개인 Apple ID로 쓰거나 AltStore·SideStore로 대신 서명하세요. 서명 실패 이슈 #572도 확인하세요.
- **서명·백신 오탐**: README 첫 실행 안내는 “Apple·Microsoft 서명이 없다”고 적지만, 별도 **Code signing policy**에는 **윈도우 설치 파일만 SignPath.io(SignPath Foundation)를 통해 서명**된다고 밝힙니다(저장소의 Build Windows 워크플로에서 빌드된 것만, 수동 승인). **macOS DMG는 공증되지 않아** Gatekeeper 경고를 봅니다(#75). 백신 오탐 이슈 #12도 있어, 다운로드 전 `SHA256SUMS.txt` 확인과 VirusTotal 조회 등 상식적인 검증을 거치세요.
- **플러그인 보안 검토**: 스토어 플러그인은 모든 게 오픈소스이고 목록에 올리기 전에 읽어 본다고 하지만, 내 TwinDesk 안에서 기능·권한을 확장하는 제3자 코드입니다. **AI 에이전트 플러그인은 에이전트가 읽은 내용(문자·연락처·사진 등)을 해당 AI 제공자(Claude·Cursor·Codex 등)에게 보냅니다.** 권한은 Off/Ask/Allow로 두고, 보내기 전 정확한 텍스트·파일을 확인하는 창과 Stop 버튼이 있다고 해도 회사·민감 정보에는 쓰지 말고, **출처가 확인된 플러그인만** 설치하세요. Notchie의 Gemini 기능은 본인 API 키로 Google에 질문을 보내고, Key mapping은 온라인 게임 규칙이 금지하는 경우가 있으니 확인 후 사용하세요.
- **안드로이드 무선 디버깅·전체 앱**: 무선 디버깅 페어링 코드와 adb는 화면·입력·앱 설치까지 닿는 큰 권한이고, 전체 APK는 알림·문자·손쉬운 사용에 접근합니다. 필요할 때만 켜고, 쓰지 않으면 페어링을 취소하고 기기에서 무선 디버깅을 끄세요. Xiaomi 계열의 ‘USB 디버깅(보안 설정)’을 켜는 것도 같은 이유로 승인 범위에 포함해야 합니다.
- **파일 암호화 옵션과 기록**: 파일 암호화를 끄면 LAN에서 파일 바이트가 평문으로 갑니다. *Keep history*와 클립보드·알림 기록은 켤 때만 암호화 저장되며 언제든 지울 수 있습니다. 앱을 지우거나 데이터 폴더를 삭제하면 기록도 사라집니다.
- **회사 PC·내부망 반입은 정책 확인이 먼저**: 원격 입력 주입, 화면 캡처, 방화벽 규칙(모든 프로필), adb·무선 디버깅, 로그인 화면을 다루는 시스템 서비스(Pro), 제3자 anisette 서버를 쓰는 서명 기능이 한 앱에 있습니다. 금융사 등 보안 규제가 있는 환경의 업무 PC·업무망에는 **정보보호·보안 담당 부서의 승인 없이 설치하지 말고**, 개인 기기·집 네트워크에서 먼저 검증한 뒤 승인 자료(기능·포트·권한·데이터 흐름)를 준비하세요.
- **빠르게 움직이는 프로젝트**: 2026-10-14 생성, 2.5개월에 17개 릴리스·1,879커밋·열린 이슈 52건, 개발자 1명이 1,348커밋을 맡았습니다. v3.5.1이 v3.5.0을 대체했고 `v3.5.0` 릴리스는 목록에 없습니다. 운영 도입 전 **버전 고정·CHANGELOG 확인·테스트 기기 검증**을 거치고, 양쪽 기기를 같은 버전으로 맞추세요(새 기능은 양쪽에 다 있을 때 켜짐).

## 오늘의 실무 포인트 (인사이트)

**첫째, ‘아이폰 사용자’에게 TwinDesk의 진입 장벽은 거의 0입니다.** 앱 스토어도, 계정도, 설치도 없이 컴퓨터에서 TwinDesk Web을 켜고 아이폰 Safari에 `twindesk.local`을 치면 끝입니다. 화면을 넣는 것과 파일·클립보드·알림을 주는 것을 동시에 이렇게 쉽게 시도할 수 있는 무료 도구는 드뭅니다. 다만 이 단계의 한계(같은 Wi-Fi만, 아이폰 화면 송출은 AirPlay로, 백그라운드 블루투스·사진은 IPA 앱에서)를 먼저 알고 시작해야 기대와 어긋나지 않습니다.

**둘째, TwinDesk의 차별점은 기능 목록이 아니라 ‘구조’입니다.** 기기 사이에 회사 서버를 두지 않고 TLS 인증서 고정·AES-256-GCM 입력 레인·기본 암호화 파일 전송으로 기기끼리만 붙습니다. 계정이 없다는 것은 곧 **원격 계정 탈취·클라우드 유출 경로가 없다**는 뜻이지만 동시에 **페어링 코드 하나가 문**이라는 뜻이기도 합니다. 그래서 공용 네트워크에 열어 두지 않고, 토큰 파일 권한·방화벽 프로필·테일넷 접근 규칙을 함께 관리하는 것이 이 도구를 안전하게 쓰는 핵심입니다.

**셋째, 회사 업무에 쓰기 전에는 ‘경계 밖 개인 기기’에서 검증하세요.** 로그인 화면과 UAC까지 닿는 Pro 시스템 서비스, adb·무선 디버깅, 방화벽 규칙, AI 에이전트 플러그인의 외부 전송은 모두 보안 검토 대상입니다. 반대로 개인 맥·PC·아이폰 조합, 사진·파일을 클라우드 없이 옮기는 용도, 발표용 AirPlay 수신, 안 쓰는 안드로이드 태블릿을 확장 모니터로 쓰는 용도는 승인 부담 없이 바로 시도해 볼 수 있습니다. 설치·운영 전에는 항상 `SHA256SUMS.txt`로 해시를 확인하고, 버전을 고정해 두고 업데이트 노트를 읽는 습관을 붙이면 좋습니다.

## 자주 묻는 질문 (FAQ)

### Q. 정말 무료인가요? 라이선스는요?

무료 오픈소스 **GPL-3.0**(Copyright © 2026 inukaasith)이고 계정·구독·광고가 없습니다. 잠금 화면·UAC까지 다루는 **TwinDesk Pro(Professional)도 무료**입니다. 다만 수정본을 배포하면 GPL-3.0의 소스 제공 의무가 생깁니다.

### Q. 아이폰은 앱을 꼭 설치해야 하나요?

아닙니다. **TwinDesk Web**은 컴퓨터에서 TwinDesk Web을 켜고 같은 Wi-Fi의 아이폰 Safari에서 **`twindesk.local`** 을 열어 코드를 한 번 넣으면 됩니다. *홈 화면에 추가*를 하면 앱처럼 실행되고 컴퓨터 알림을 Web Push로 받습니다. 다만 아이폰 화면 송출, 백그라운드 블루투스 연결, 사진·Shortcuts·Back Tap은 **IPA 앱**이 있어야 합니다.

### Q. TwinDesk Web와 IPA 앱의 차이는 무엇인가요?

Web은 설치가 필요 없고 같은 Wi-Fi에서만 되며, 아이폰 자기 화면을 보내는 기능이 빠지고 TwinDesk Drive·ReZume·파일 끌기·USB·블루투스가 없습니다. IPA 앱은 Wi-Fi·USB(맥)·블루투스로 붙고 Share Screen(아이폰 화면 전체), Photos, Shortcuts·Back Tap, TwinDesk Drive(앱이 열려 있을 때)까지 됩니다. 둘 다 컴퓨터 화면 보기·확장, 파일·클립보드, 컴퓨터 알림, Remote를 제공합니다.

### Q. AltStore 무료 Apple ID 서명은 7일마다 갱신해야 하나요?

무료 Apple ID로 사이드로드한 앱의 서명은 7일간 유효하고, AltStore·SideStore가 백그라운드에서 자동으로 갱신합니다. 또는 컴퓨터의 **TwinDesk iPhone** 페이지(3.2, 선택 기능)가 케이블·Wi-Fi로 설치하고 만료 전에 갱신해 줄 수 있습니다. 서명 실패 이슈 #572가 열려 있으니 막히면 AltStore·SideStore로 쓰세요.

### Q. AirPlay는 무엇을 해 주나요?

윈도우·리눅스 PC를 AirPlay 수신기로 만들어, 아이폰 제어 센터 › 화면 미러링에서 컴퓨터를 고르면 **아이폰 화면과 소리가 그대로** 컴퓨터에 나오게 합니다. 앱 설치는 필요 없고 단방향 미러링입니다. 맥은 macOS 자체 AirPlay 수신기를 씁니다. TwinDesk Web의 ‘Send screen’과 IPA 앱의 Share Screen도 이 AirPlay(또는 방송 확장)를 통해 아이폰 화면을 컴퓨터로 보냅니다.

### Q. 아이폰에서 전화·문자도 컴퓨터로 오나요?

안 됩니다. iOS가 앱에 전화·문자·연락처·저장소 접근권을 주지 않아, 전화 받기·문자(WhatsApp·Instagram·Telegram 포함)·Phone Files는 **안드로이드 폰 전용**입니다. 아이폰은 컴퓨터 화면 보기, 파일·클립보드, 컴퓨터 알림 받기, 카메라·마이크, Remote, Share Screen, 사진 등이 됩니다.

### Q. 계정이나 클라우드, 텔레메트리가 있나요?

없습니다. TwinDesk 회사 계정·서버·클라우드 릴레이·분석·광고·텔레메트리·충돌 보고가 없고, 기기끼리 직접 연결합니다. 외부 요청은 GitHub 업데이트 확인(끌 수 있음)과, 컴퓨터 서명을 쓸 때만 Apple 로그인과 제3자 anisette 서버(`ani.iloader.app`)입니다. 이동 중 연결을 위해 Tailscale이나 **직접 돌리는 자체 릴레이**를 선택적으로 쓸 수 있습니다.

### Q. TwinDesk Pro는 무엇이 다른가요?

윈도우·리눅스에서 시스템 서비스를 추가해 **잠금 화면, 로그인 화면, UAC 프롬프트, Ctrl+Alt+Del, 관리자 창, polkit**까지 마우스·키보드가 닿게 하고, 폰 지문·Face ID·Touch ID·Windows Hello로 컴퓨터를 잠금 해제·로그인하는 **생체 인증 잠금 해제**와 Mesh 관리 기능을 줍니다. Standard 위에 덮어 설치하면 페어링·설정이 유지됩니다. Mac은 지원하지 않습니다.

### Q. 회사 PC에 설치해도 되나요?

설치 전에 보안 정책 확인이 먼저입니다. TwinDesk는 원격 입력 주입·화면 캡처·모든 프로필 방화벽 규칙·adb 무선 디버깅·로그인 화면 접근(Pro)·제3자 anisette 서버(아이폰 서명)를 한 앱에 담고 있습니다. 보안 담당 부서 승인 없이 업무 PC·업무망에 설치하지 말고, 개인 기기·집 네트워크에서 검증한 뒤 승인 자료(기능, 포트 TCP 47800·UDP 47801, 요구 권한, 데이터 흐름)를 준비하세요.

### Q. 어떤 버전을 쓰고, 업데이트는 어떻게 하나요?

2026-12-28 기준 최신은 **v3.5.1**(2026-12-26 09:15 KST)입니다. 앱 안 **About › Install now**(설치 중인 에디션 그대로 업데이트), macOS Homebrew(`brew upgrade --cask twindesk`), Debian·Ubuntu APT(`apt upgrade`), 아이폰 AltStore·SideStore 저장소가 각각 업데이트를 전합니다. 새 버전은 구버전과도 연결되지만, 새 기능은 양쪽에 다 있을 때 켜지므로 함께 업데이트하세요.

### Q. 아직 부족한 점은 무엇인가요?

macOS DMG 공증 없음(#75), 내장 iOS 서명 로그인 실패 이슈(#572), Windows on ARM의 화면 확장 불가(#14), 윈도우11 Smart App Control 환경에서 실행 불가, Linux Wayland 일부 제약(파일 끌어내기·다른 컴퓨터에 앱 창 열기는 Xorg 세션 필요), 아이폰의 전화·문자·알림 전달·포인터 이동 불가, Android TV 등 일부는 한 번에 기기 하나, Mesh 최대 10대 등이 열린 제약입니다. 열린 이슈 52건과 최근 커밋을 보며 사용할 버전을 고정하는 편이 안전합니다.

## 원문 및 관련 링크

- GitHub 저장소: [https://github.com/InukaAsith/TwinDesk](https://github.com/InukaAsith/TwinDesk) · 홈페이지 [https://twindesk.org](https://twindesk.org) · [다운로드 페이지](https://www.twindesk.org/download/) · [사용자 가이드](https://github.com/InukaAsith/TwinDesk/tree/main/docs/guide) · [알려진 제한사항](https://github.com/InukaAsith/TwinDesk/blob/main/docs/guide/known-limitations.md) · [FAQ](https://github.com/InukaAsith/TwinDesk/blob/main/docs/guide/faq.md)
- 문서·보안: [README.md](https://github.com/InukaAsith/TwinDesk/blob/main/README.md) · [SECURITY.md](https://github.com/InukaAsith/TwinDesk/blob/main/SECURITY.md) · [PRIVACY.md](https://github.com/InukaAsith/TwinDesk/blob/main/PRIVACY.md) · [CHANGELOG.md](https://github.com/InukaAsith/TwinDesk/blob/main/CHANGELOG.md) · [THIRD_PARTY_NOTICES](https://github.com/InukaAsith/TwinDesk/blob/main/THIRD_PARTY_NOTICES) · [LICENSE (GPL-3.0)](https://github.com/InukaAsith/TwinDesk/blob/main/LICENSE)
- 릴리스: [v3.5.1](https://github.com/InukaAsith/TwinDesk/releases/tag/v3.5.1) · [전체 릴리스](https://github.com/InukaAsith/TwinDesk/releases) · [iOS AltStore/SideStore 소스 `altstore.json`](https://github.com/InukaAsith/TwinDesk/blob/main/altstore.json) · [플러그인 스토어 저장소](https://github.com/InukaAsith/twindesk-plugins)
- 참고 이슈: [#75 macOS 공증·패키징](https://github.com/InukaAsith/TwinDesk/issues/75) · [#572 내장 iOS 서명 Apple 로그인 실패](https://github.com/InukaAsith/TwinDesk/issues/572) · [#12 Windows Defender 오탐](https://github.com/InukaAsith/TwinDesk/issues/12) · [#703 맥 로그인·잠금 화면 제어 요청](https://github.com/InukaAsith/TwinDesk/issues/703)
- 외부 확인: [Intel 지원 문서 — Intel Unison 단종 안내(Article 000102120)](https://www.intel.com/content/www/us/en/support/articles/000102120/software.html) · [HP — Intel Unison 종료 안내](https://www.hp.com/us-en/tech-takes/connectivity/explainer/what-is-intel-unison.html)
- 관련 글: [Filee — 300+ 포맷 무료 오프라인 파일 변환기](/knifelemon-filee-offline-file-converter/) · [Alma — Claude Code를 폰에서 응답하는 AI 에이전트 하네스](/alma-ai-agent-harness-herdr-gui/) · [Homedroid — 안 쓰는 안드로이드 폰을 홈 서버로](/homedroid-android-home-server/) · [오픈소스 추천 카테고리](/category/github-picks/)

> 기준: 저장소 메타데이터(별 8,101 · 포크 690 · 구독자 42 · `open_issues_count` 52 = 열린 이슈 52 + 열린 PR 0 · Discussion 31 · 기여자 67명 · 생성 2026-10-14 10:19 KST · 최근 푸시 2026-12-28 06:11 KST · 기본 브랜치 `main` · `main` 커밋 1,879 · 최신 커밋 `922ad7f` · 릴리스 17개 · 최신 `v3.5.1` 2026-12-26 09:15 KST · 저장소 크기 52,910 KB · 주 언어 JavaScript · 라이선스 GPL-3.0 · v3.5.1 자산 22개·내려받기 16,380회)는 2026-12-28 11:05 KST GitHub API 조회 값이며, 기능·요구 사양·제한사항·보안·프라이버시 설명은 같은 날 저장소의 `README.md`(1,687줄 전체) · `SECURITY.md` · `PRIVACY.md` · `docs/guide/known-limitations.md` · `docs/guide/faq.md` · `docs/guide/getting-started.md` · `docs/guide/privacy-and-security.md` · `altstore.json` · `docs/relay.md` · v3.5.1 릴리스 노트와 플러그인 저장소·이슈 목록을 직접 확인해 정리했습니다. OpenGraph 카드 수치(Contributors 72 · Issues 52 · Discussions 31 · Stars 8k · Forks 690)는 스냅샷이라 API 실측과 차이가 있습니다. Intel Unison 종료 사실은 인텔 고객지원 문서(2026-01-05 검토)로 확인했습니다. 별·이슈·버전은 발행 직후에도 변할 수 있으므로 설치 전 원문 저장소와 릴리스 노트를 다시 확인하세요.
