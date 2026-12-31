---
layout: post
title: "[오픈소스 추천] everettjf/PocketNT — Android에서 Windows 프로그램을 VM 없이 돌리는 유저 모드 NT 커널 (ARM64 네이티브 · x64/x86은 Windows Prism · ★ 3,904 · GPL-3.0 · v0.5.5)"
description: "Windows 이미지를 받아 Android 폰에서 Windows 프로그램을 VM 없이 돌리는 유저 모드 NT 커널 PocketNT. 구조, 지원 앱·게임, Wine과의 차이, GPL-3.0과 Windows 라이선스 주의점까지 정리합니다."
date: 2026-12-31 22:08:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "PocketNT", "WindowsOnAndroid", "NT커널", "에뮬레이터", "Android"]
image:
  path: /images/pocketnt-2026-12-31.png
  alt: "everettjf/PocketNT 대표 이미지 — 크림색 배경의 파스텔 톤 아이소메트릭 일러스트. 가운데 안드로이드 스마트폰이 작은 무대처럼 서 있고, 그 화면 안에는 여러 창이 뜬 Windows 스타일 데스크톱과 작업 표시줄이 들어 있습니다. 스마트폰 아래로 단면이 드러난 받침대가 층층이 쌓여 있는데, 맨 위에는 톱니바퀴와 작은 창이 그려진 둥근 커널 블록, 그 아래에는 퍼즐 조각처럼 맞물린 DLL 타일들, 맨 아래에는 옅은 회로 무늬의 기판이 놓여 있습니다. 왼쪽 위 작은 노트북과 오른쪽 위 미니 PC가 소용돌이치는 파스텔 리본으로 스마트폰과 이어져 있고, 스마트폰 주위에는 게임 패드, 붓, 음표 타일이 놓여 있습니다. 오른쪽 아래에는 작은 로봇이 네 칸 색 타일이 그려진 깃발을 들고 서 있습니다(텍스트·로고 없음)"
permalink: /everettjf-pocketnt-windows-on-android/
---

안드로이드 폰에서 Windows 프로그램을 돌리는 일은 오랫동안 "PC 에뮬레이터"의 영역이었습니다. Wine이 Windows API를 다시 구현하고, Box64·FEX가 x86 명령을 ARM64로 번역하고, 그 위에 그래픽 번역층(DXVK 등)을 얹는 식입니다. Winlator 같은 앱이 이 조합을 폰에서 잘 포장해 왔습니다.

[everettjf/PocketNT](https://github.com/everettjf/PocketNT)는 그 경로를 정반대로 골랐습니다. **Windows 라이브러리(DLL)는 Microsoft 것을 그대로 쓰고, 그 아래에서 DLL이 부르는 커널만 새로 쓴** 프로젝트입니다. 저장소의 한 줄 설명은 이렇습니다 — **"Run Windows programs on Android without a virtual machine: ARM64 natively, x64 and 32-bit x86 with Windows' own translator. A user-mode NT kernel."**

2026년 12월 31일 22시(한국 시간) 조회 기준, 별은 **3,904개**, 포크는 **259개**입니다. 그런데 저장소 생성일은 **2026년 12월 26일**, 즉 **닷새 전**입니다. 회사에서 Windows 전용 프로그램을 폰에서 열어 보고 싶다거나, "Wine 말고 다른 길은 없나"가 궁금한 분에게는 짧은 시간에 가장 시끄러워진 프로젝트입니다.

이 글에서는 GitHub API로 메타데이터·이슈·PR·릴리스를 조회하고, README와 `docs/`(architecture·programs·roadmap·windows-image·hardware·install·use·linux·macos)와 `ADDITIONAL-TERMS.md`·`SECURITY.md`·`CHANGELOG.md`를 직접 읽어 정리했습니다. **이 작업 환경에는 안드로이드 실기기가 없어 APK를 설치·실행해 보지는 못했습니다.** 그래서 "돌아간다"는 서술은 모두 저장소 문서와 릴리스 노트 기준이고, 실측하지 못한 부분은 그렇다고 밝혔습니다.

> **이미지 안내**: 맨 위 대표 이미지는 이 글을 위해 새로 만든 AI 개념 일러스트(1344×756, 텍스트·로고 없음)입니다. 실제 앱 화면이 아닙니다. 실제 스크린샷은 저장소 README와 [pocketnt.com](https://pocketnt.com)에 있습니다.

> **검증 범위 안내**: 2026-12-31 22:10~22:20 KST에 GitHub API(`repos/everettjf/PocketNT`, releases, contributors, issues, search/issues, commits)로 메타데이터를 조회하고, `gh api`로 README·`docs/*.md`·`ADDITIONAL-TERMS.md`·`SECURITY.md`·`CHANGELOG.md`·`AGENTS.md`·사이트 블로그 글을 내려받아 확인했습니다. `pocketnt.com` 홈페이지와 Hacker News 스레드도 열어 봤습니다. **APK 다운로드·설치·실행, Windows 이미지 다운로드(6.4 GB), GPU 호환성은 이 환경에서 검증하지 못했습니다.** 수치는 조회 시점 스냅샷이며, 이 프로젝트는 하루에도 여러 번 릴리스하므로 달라질 수 있습니다.

## 3줄 핵심 요약

- **VM 없이 Android 폰에서 Windows 프로그램**: ★ **3,904** · 포크 **259** · `open_issues_count` **153**(열린 이슈 **140** + 열린 PR **13**) · 라이선스 **GPL-3.0**(이름·아이콘 추가 조항 있음) · 릴리스·태그 **30개** · 최신 **`v0.5.5`**(2026-12-31 19:58 KST) · 주 언어 **C++ 82.0% + Java 9.8%** · 저장소 생성 **2026-12-26**(조회 시점 기준 약 5.5일 차) · 커밋 약 **1,214개** · 기여자 **33명**.
- **Windows DLL은 Microsoft 것, 커널은 PocketNT 것**: 앱에는 Windows 파일이 한 개도 없고, 설치할 때 Microsoft 서버에서 Windows 11 Arm64 이미지(**6.4 GB**, 한국어 이미지 6.38 GB)를 받아 SHA-256을 검증합니다. ARM64 프로그램은 폰 CPU에서 **네이티브**로, x64·32비트 x86 프로그램은 Windows 11 Arm이 가진 번역기 **Prism**으로 돕니다. 그래서 **Windows 11 라이선스**와 약 **14 GB 빈 공간**이 필요합니다.
- **아직 젊고, 경계는 Android 앱 하나뿐**: 테스트 기기는 Pixel 10 Pro와 Pixel 6 두 대뿐이고, Store·Settings 같은 패키지 앱과 프린터·방화벽·작업 스케줄러는 안 됩니다. 문서 스스로 **Windows의 내부 경계(파일 권한·토큰·앱 컨테이너)를 강제하지 않는다**고 밝히므로 **신뢰하는 프로그램만** 실행해야 합니다. 라이선스(EULA)와 클린룸 주장에는 커뮤니티에서 이견이 있습니다(아래 본문).

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [everettjf/PocketNT](https://github.com/everettjf/PocketNT) · 기본 브랜치 `main` · **2026-12-26 10:02 KST** 생성 · 홈페이지 [pocketnt.com](https://pocketnt.com) · GitHub 주제 **13개**(`android`·`arm64`·`compatibility-layer`·`direct3d`·`emulation`·`kernel`·`nt-kernel`·`vulkan`·`windows`·`windows-11`·`windows-on-arm`·`x64`·`x86`) · 만든 사람 **Everett**(`everettjf`, GitHub 2012년 가입, 공개 저장소 118개) |
| 별 · 포크 · 이슈 | ★ **3,904** · 포크 **259** · 구독자 **32** · `open_issues_count` **153** = **열린 이슈 140 + 열린 PR 13** · 닫힌 이슈 **532** · 병합된 PR **292**(닫힌 미병합 PR 15) — 2026-12-31 22:10~22:13 KST GitHub API 조회 |
| 릴리스 · 커밋 | 릴리스 **30개** · 태그 **30개** · 첫 릴리스 **`v0.1.0` 2026-12-26 10:02 KST** · 최신 **`v0.5.5` 2026-12-31 19:58 KST** · 다음 **`0.5.6` 작업 중** · 브랜치 **13개** · `main` 커밋 약 **1,214개** · 최신 커밋 **`944bd50`**(2026-12-31 20:28 KST, "Changelog and roadmap for 0.5.6") · `pushed_at` 2026-12-31 21:23 KST |
| 기여자 | REST API 기여자 **33명**(기여 수 합 1,209) — `everettjf` **776** · `BaranBey1331` 100 · `asidko` 78 · `Alihkhawaer` 54 · `sinyuryuu` 42 · `claude` 31 · `juliogiraldo` 19 · `felix021` 19 · `andyching168` 9 · `BIANper` 9 외 23명 |
| 언어 · 라이선스 | **C++ 82.0%**(6,155,189 B) · **Java 9.8%**(733,539 B) · HTML 2.6% · Shell 1.6% · C 0.9% · Python 0.9% · Objective-C 0.8% · TypeScript 0.4% 외, 합계 약 **7.16 MB** · **GPL-3.0**(`LICENSE`, 35,149 B) + [ADDITIONAL-TERMS.md](https://github.com/everettjf/PocketNT/blob/main/ADDITIONAL-TERMS.md)(이름·아이콘 조항, 0.2.9부터 적용) |
| 다운로드 | 누적 릴리스 자산 다운로드 **126,866회**(릴리스 30개·자산 45개 합계) · 최신 `v0.5.5` 자산: **APK 7.50 MB(7,862,885 B, 5,732회)** · Linux ARM64 8.35 MB(637회) · Linux x64 7.56 MB(184회) · macOS ARM64 18.56 MB(201회) |
| 플랫폼 | **Android**(정식, ARM64·Android 10 이상) · **Linux**(베타, ARM64·x64) · **macOS**(베타, Apple 칩·macOS 14 이상) — 커널은 하나이고 아래 계층만 다름 |
| 요구 사양 | 안드로이드: arm64 기기, Android 10 이상, 빈 공간 약 **14 GB**, **Windows 11 라이선스** · Linux: 페이지 크기 **4 KB**, glibc 2.35 이상, 빈 공간 약 14 GB · macOS: Apple 칩, macOS 14 이상, 빈 공간 약 16 GB · GPU는 Vulkan 드라이버 있으면 사용, 없으면 프로세서 렌더링(WARP) |
| 실행 형태 | Android 앱(APK 안에 `libpocketnt.so` 커널, `libpntgpu.so`, `libpntsound.so`, `pntshell.exe`, `pntd3d.dll` 등) · Linux·macOS CLI·데스크톱(같은 `pocketnt` 커널) |
| 공식 문서 | [README](https://github.com/everettjf/PocketNT/blob/main/README.md) · [설치](https://pocketnt.com/docs/install) · [아키텍처](https://pocketnt.com/docs/architecture) · [프로그램 목록](https://pocketnt.com/software) · [로드맵](https://pocketnt.com/docs/roadmap) · [변경 이력](https://github.com/everettjf/PocketNT/blob/main/CHANGELOG.md) · [Discord](https://discord.gg/GJquA7AbEs) · [Telegram](https://t.me/pocketnt) |

> **숫자 이야기**: `open_issues_count` **153**은 열린 이슈 153개가 아니라 **열린 이슈 140 + 열린 PR 13**의 합입니다(GitHub은 PR도 이슈로 셉니다). 이슈만 보면 **열린 140 · 닫힌 532**, PR은 **열린 13 · 병합 292 · 닫힘(미병합) 15**로, 5일 동안 **약 670건의 이슈가 처리**된 셈입니다.
>
> **공개 5.5일 만에 별 3,904개, 하루 평균 약 710개**: 2026-12-26 10:02 KST 생성 이후 2026-12-31 22:10 KST까지 약 5.5일입니다. 이 기간에 **릴리스 30개**(평균 하루 5~6개)가 나왔고, 최신 `v0.5.5`는 12-31 19:58 KST에 올라왔습니다.
>
> **작성 시작 직후에도 별이 하나 늘었다**: 이 글의 초기 조회(22:10 KST)에서는 ★ 3,903이었고, 몇 분 뒤 22:13 KST 조회에서 3,904가 됐습니다. 그만큼 지금도 변화가 빠른 스냅샷입니다.
>
> **주 언어가 C++ 82.0%인 이유**: 커널(`kernel/`), 그래픽·사운드 드라이버(`driver/`), `shell/`(zig로 빌드)까지 저수준 코드가 대부분입니다. Java 9.8%(733,539 B)는 Gradle 없이 빌드하는 앱(`app/`, `scripts/build_apk.sh`)입니다. Objective-C 0.8%와 TypeScript 0.4%는 macOS 앱·사이트 코드입니다.
>
> **APK가 7.5 MB밖에 안 되는 이유**: 앱에 Windows 파일이 한 개도 없기 때문입니다. Windows 11 Arm64 이미지(6.4 GB)는 설치 단계에서 Microsoft 서버에서 따로 받습니다. 반대로 **인터넷 없이는 첫 설치가 불가능**합니다.
>
> **"첫 공개 2026년 12월 25일"이라는 홈페이지 표기**: GitHub `v0.1.0` 릴리스는 **2026-12-26 01:02:45 UTC** = **12-26 10:02 KST**(미국 서부 시간 12-25 17:02)입니다. 같은 사건을 다른 시간대로 적은 것으로 보입니다.

## 프로젝트 소개 — 무엇을 하는가

PocketNT는 "에뮬레이터"라기보다 **유저 모드 NT 커널(user-mode NT kernel)** 입니다. README와 사이트의 설명을 합치면 이렇습니다.

- **Windows 프로그램을 수정하지 않고 그대로 실행**: 일반 프로세스(안드로이드에선 앱 프로세스, 리눅스에선 리눅스 프로세스) 안에 Windows 프로그램과 **Microsoft의 DLL**(`ntdll.dll`, `kernel32.dll`, `user32.dll`, `d3d11.dll` 등)을 그대로 올리고, 그들이 부르는 **시스템 콜을 받아서 대신 응답**합니다. 프로그램은 자기가 Windows 위에 있다고 믿습니다.
- **가상 머신이 없다**: Android와 Linux에서는 VM 없이, root 없이 평범한 앱/프로세스로 돕니다. 예외는 macOS 베타뿐인데, 그때는 PocketNT가 **8 MB짜리 작은 Linux VM**을 하나 띄워 그 안에서 같은 커널을 돌립니다(약 0.2초에 시작, 1분 미사용 시 스스로 종료).
- **번역기도 직접 만들지 않았다**: ARM64 프로그램은 폰 CPU에서 그대로 돕니다. Intel·AMD용 **x64와 32비트 x86** 프로그램은 **Windows 11 for Arm이 기본으로 가진 번역기 Prism**(`xtajit64.dll`)을 씁니다. PocketNT는 그 번역기가 필요로 하는 **커널 쪽 일**(코드/데이터 페이지 구분 비트맵, 스택, 예외 처리 등)을 대신 해 줍니다.
- **Windows 파일은 앱에 없다**: 앱에는 Microsoft 코드가 한 줄도 없고, 사용자가 **Microsoft 서버에서 Windows 11 Arm64 이미지**를 받아 설치합니다. README는 이렇게 못 박습니다 — *"PocketNT is original work, written from public documentation, public structure layouts, and observation of what Windows programs ask for at run time. It contains no Microsoft code."*
- **영감은 iDroid**: iOS를 Android에서 돌리는 [iDroid](https://github.com/tiann/iDroid)가 "다른 OS의 프로그램도 그 OS를 위해 만든 커널 위에서 폰에서 네이티브로 돌 수 있다"는 아이디어를 줬다고 감사 문구에 적고 있습니다.

저장소 루트는 `app`(Android 앱) · `kernel`(NT 커널·win32k·드라이버) · `driver`(그래픽·사운드·UI·sxs) · `shell`(자체 시작 메뉴·작업 표시줄) · `linux` · `macos` · `setup`(Windows 이미지 해제) · `scripts` · `tests` · `site`(pocketnt.com 웹사이트)로 나뉩니다. 이 글의 "동작 원리" 절은 `docs/architecture.md`를, "지원 프로그램" 절은 `docs/programs.md`를 바탕으로 요약한 것입니다.

## 동작 원리 — 부팅부터 첫 창까지 (아키텍처)

`docs/architecture.md`는 프로그램이 시작해서 첫 창을 그리기까지를 일곱 단계로 설명합니다.

1. **로딩**: `boot.cpp`가 `ntdll.dll`과 프로그램을 메모리에 올리고, Windows라면 커널이 만들어 주는 것들(PEB, 첫 스레드의 TEB, `KUSER_SHARED_DATA`, 프로세스 매개변수, API set 스키마, NLS 테이블)을 만듭니다. 스레드는 `LdrInitializeThunk`로 들어가고, **그 뒤는 Microsoft의 `ntdll` 로더**가 DLL을 불러오고 초기화하고 프로그램의 진입점을 부릅니다. PocketNT는 "시스템 콜에 응답"만 합니다.
2. **시스템 콜 가로채기**: ARM64 Windows는 커널로 들어갈 때 `svc #0` 명령과 `x8` 레지스터의 번호를 씁니다. Linux도 `svc`를 쓰기 때문에, PocketNT는 **seccomp 필터**로 "커널 자신의 코드가 보내는 `svc`는 통과, 나머지는 `SIGSYS` 시그널"로 바꿉니다. 시그널 핸들러가 Windows 레지스터를 저장하고 번호로 디스패치합니다.
3. **시스템 콜 번호는 고정하지 않는다**: 번호가 Windows 빌드마다 바뀌므로 표를 하드코딩하지 않고, 시작할 때 사용자의 `ntdll.dll`에서 각 `Nt…` 함수의 `svc` 즉시값을 읽어(`bind_syscalls`) 이름으로 등록된 핸들러에 연결합니다. 그래서 **특정 Windows 빌드에 묶이지 않습니다**.
4. **한 Windows 프로세스 = 한 호스트 프로세스**: Windows 프로세스마다 Linux/Android 프로세스 하나가 `pocketnt`의 사본을 돌립니다. 자식 프로세스는 세션의 **zygote**(seccomp 필터와 스레드가 생기기 전에 복제해 둔 커널)가 포크합니다. Android는 앱당 자식 프로세스 수 제한이 있어 하나를 공유합니다.
5. **메모리 절약(공유 이미지)**: `C:\Windows`와 `C:\Program Files`의 이미지는 페이지 정렬이 안 돼 있어 그대로 매핑할 수 없습니다. 그래서 `rootfs.images`에 **메모리 배치대로 복사본**을 만들어 모든 프로세스가 같은 주소에 매핑합니다. Pixel에서 데스크톱의 13개 프로세스가 이 방식으로 **약 255 MB**, 없이 하면 **620 MB**를 씁니다. 하루 정리 작업이 오래된 항목을 지우고 캐시를 1 GiB로 다듬습니다.
6. **win32k(창 관리자·GDI의 커널 절반)**: `user32`·`gdi32`가 기대하는 `win32k`를 `kernel/src/win32k`에 직접 구현했습니다. 창·메시지, 훅, 그리기(DC·페인트), 세션 호스트(화면 합성), 메뉴·크기 조절·클립보드, TrueType 폰트 래스터라이저(없는 글자는 Microsoft YaHei로 대체), 게임 컨트롤러(Xbox 360 컨트롤러로 인식), 입력, DPI까지 들어 있습니다.
7. **셸**: 바탕 화면 아이콘과 폴더 창은 Microsoft의 `explorer.exe`·`shell32`가 그리고, **시작 메뉴·작업 표시줄·창 전환기·알림 영역·바탕 화면**은 PocketNT가 zig로 만든 자체 셸 `pntshell.exe`가 그립니다. Windows 11의 시작 메뉴·설정이 패키지 앱(XAML)이라 아직 못 쓰기 때문입니다.

### 그래픽·사운드는 어떻게 폰 위에서 도나

```text
프로그램 → d3d11.dll → pntd3d.dll ──링·아레나──► pntgpu → 폰의 Vulkan 드라이버
           Microsoft   driver/umd   공유 메모리      driver/gpu (Android 프로그램)
```

- **Direct3D 11**: Microsoft의 Direct3D 런타임이 PocketNT의 디스플레이 드라이버 `pntd3d.dll`을 불러오고, 드라이버는 명령을 링에 써서 별도 Android 프로그램 **`pntgpu`** 에게 넘깁니다. `pntgpu`가 폰의 Vulkan 드라이버로 그립니다. 셰이더(DXBC)는 SPIR-V로 한 번 번역합니다. GPU가 없거나 Vulkan 드라이버가 맞지 않으면 Microsoft의 소프트웨어 렌더러 **WARP**가 프로세서에서 그립니다.
- **Direct3D 9**: 0.5.2에서 GPU로 그리게 됐습니다(예전 게임 대부분이 D3D9). `sm9.cpp`가 셰이더 모델 1.1~3.0을 D3D10 셰이더로 번역하고, 그 뒤는 D3D11 경로를 탑니다. `POCKETNT_D3D9=warp`로 WARP를 강제할 수 있습니다.
- **OpenGL 3.3**: `pntgl.dll`이 GLSL을 HLSL로 번역하고 D3D11 위에서 그립니다. OpenGL 4가 필요한 프로그램은 안 됩니다.
- **Direct3D 12**: 아직 GPU가 아니라 **WARP(프로세서)** 에서 돕니다.
- **사운드**: PocketNT가 만든 `pntaudio.dll`(WASAPI·wave 함수) 위에서 Microsoft의 DirectSound·XAudio2·Media Foundation·DirectShow가 돕니다. 세션 메모리의 링 버퍼를 Android 프로그램 `pntsound`가 **AAudio** 스트림으로 섞습니다. **AAC 재생은 안 됩니다**(Windows 디코더가 PocketNT에 없는 라이선스 확인을 요구).
- **화면 합성**: DWM이 없습니다. 프레임을 창 표면에 복사하고, DirectComposition 시각 트리는 그린 프로세스가 자기 창의 오버레이로 그립니다.

### x64·32비트는 Windows의 번역기에 얹힌다

- **x64**: `ntdll`이 번역기 Prism(`xtajit64.dll`)을 프로세스에 불러옵니다. 시스템 DLL은 **ARM64EC**(x64 프로그램과 호출 호환되게 만든 ARM64 ABI) 보기로 돌기 때문에 **번역되는 것은 프로그램 자신의 코드뿐**입니다. 커널은 ARM64EC용 페이지 비트맵(`EcCodeBitMap`), 스레드별 두 번째 스택(`CHPEV2_CPUAREA_INFO`), 번역기 도어벨, `XtaCache`(번역 결과 캐시) 등을 Windows 커널 대신 처리합니다.
- **32비트 x86**: Microsoft의 `wow64.dll`·`wow64win.dll`·`xtajit.dll`과 `SysWOW64`의 32비트 DLL로 돕니다. 한 프로세스 안에 32비트 쪽(4 GB 아래)과 64비트 쪽이 함께 있습니다. 0.2.5부터 32비트 프로그램과 **32비트 설치 프로그램**이 돕니다.
- **ARMv8.0 CPU**: Windows 11은 ARMv8.1의 원자 명령(예: LSE)을 곳곳에서 쓰는데, ARMv8.0 CPU에는 없습니다. `oldcpu.cpp`가 공유 이미지를 만들 때 그 명령 자리를 점프로 바꿔 load-exclusive/store-exclusive로 같은 일을 하는 코드로 보냅니다. Snapdragon 680·685 같은 CPU에서도 도는 이유입니다.

### 컴퓨터(Linux·macOS 베타)에서는

| | Android | Linux (베타) | macOS (베타) |
| :--- | :--- | :--- | :--- |
| 프로세서 | ARM64 | ARM64, x64 | Apple 칩 |
| 커널 밑의 Linux | 폰의 것 | 컴퓨터의 것 | PocketNT가 가져온 작은 VM |
| x64 프로그램 | Prism | x64이면 CPU가 직접, ARM64이면 Prism | Prism |
| GPU | 폰의 Vulkan | 시스템의 Vulkan | Metal(MoltenVK 경유) |
| 사운드 | AAudio | PipeWire·PulseAudio·ALSA | Core Audio |
| 창 | `app/` | `linux/desktop`(SDL) | `macos/app`(AppKit) |

### Pixel 10 Pro에서 잰 숫자 (문서 기준, 이 글에서 재현하지 않음)

| 항목 | 값 |
| :--- | :--- |
| 데스크톱 유휴 상태 | 프로세스 13개, 메모리 약 255 MB, 아이콘이 화면에 뜨기까지 7.5초 |
| Direct3D 11 — 텍스처 삼각형 1개 | WARP 16~19 ms · GPU 1.4~2.2 ms |
| Direct3D 11 — 큐브 100개(상수 매번 새로) | WARP 172~182 ms · GPU 3.8~4.4 ms |
| Direct3D 11 — 큐브 2,000개(상수 한 세트) | WARP 186~205 ms · GPU 12~17 ms |
| Direct3D 11 — 화면 전체(픽셀당 50단계) | WARP 141~145 ms · GPU 17~19 ms |
| 프로세스 간 ALPC 왕복 | Pixel에서 0.7~1.7 ms |

## 기존 접근법과 무엇이 다른가 — Wine·Winlator·VM 비교

Windows 프로그램을 Android에서 돌리는 일은 두 가지 다른 문제가 겹쳐 있습니다. 하나는 **명령어 번역**(x86/x64 → ARM64)이고, 다른 하나는 **Windows API/ABI의 대체**입니다. PocketNT는 두 번째를 완전히 다른 방식으로 풉니다.

| 항목 | **PocketNT** (이 글) | Wine + Winlator 같은 조합 | Windows on Arm 노트북 | VM·원격 데스크톱 |
| :--- | :--- | :--- | :--- | :--- |
| Windows API를 누가 구현하나 | **Microsoft DLL을 그대로 사용** | Wine이 `kernel32`·`user32`·`ntdll` 등을 **다시 구현** | Microsoft DLL 그대로 | Windows 그 자체 |
| 커널 쪽 | PocketNT의 **유저 모드 NT 커널**(시스템 콜을 seccomp로 가로채 응답) | Wine의 Unix 백엔드가 Linux 시스템 콜로 변환 | Windows 커널 | Windows 커널 |
| ARM64 프로그램 | 폰 CPU에서 **네이티브** | 보통 Linux/ARM 쪽 바이너리만 네이티브 | 네이티브 | 에뮬레이션일 수 있음 |
| x64·x86 32비트 | **Windows 11 Arm의 Prism** | Box64·Box86·FEX 같은 **별도 번역기** | OS에 내장된 Prism | — |
| 그래픽 | Microsoft D3D 런타임 + PocketNT Vulkan 드라이버(`pntd3d.dll`) | DXVK·VKD3D·WineD3D로 Vulkan 번역 | GPU 벤더 드라이버 | — |
| Windows 파일 | **필요**(Microsoft에서 6.4 GB 다운로드, Windows 11 라이선스) | 불필요(Wine이 Windows 호환층 제공) | Windows 라이선스 | Windows 라이선스 |
| Android에서 root/VM | root 없음, VM 없음 | root 없음(proot 기반 Linux 컨테이너) | — | 보통 root·VM 필요 |
| 라이선스 | GPL-3.0 + 이름·아이콘 추가 조항 | Wine은 LGPL 등, 번역기별 라이선스 | Microsoft | Microsoft |

- **Wine 계열**은 Windows API 수만 개를 다시 구현해야 하는 대신 Windows 이미지가 필요 없습니다. **PocketNT**는 "Microsoft DLL은 그대로 쓰고, 그 아래 좁은 문(시스템 콜)만 새로 쓴다"는 쪽을 택했습니다. 프로젝트의 표현으로는 *"수백 개의 시스템 콜 하나로, 수천 개 DLL의 수만 개 함수 대신"*입니다.
- Hacker News 스레드(2026-12-27, 조회 시 72점·댓글 21개)에서도 이 차이가 토론됐습니다. 한 댓글은 "Wine도 커널 인터페이스를 구현한다"고 반박했고, 다른 댓글은 "(PocketNT는) 커널 인터페이스를 구현하고 Microsoft DLL을 그 위에 올리는 다른 층의 접근"이라고 설명했습니다.
- **이 글에서 Winlator·Wine·Box64·FEX를 직접 실행해 비교하지는 않았습니다.** 위 표의 Wine 계열 서술은 Winlator 공식 저장소·사이트(`brunodev85/winlator`: "run Windows (x86_64) applications with Wine and Box86/Box64")와 공개 문서에 기반한 일반적 설명입니다. Winlator는 `proot` 기반 Linux 컨테이너 위에서 Wine과 Box64를 돌리는 구조로 알려져 있습니다.

## 지원하는 프로그램·게임과 호환성 (저장소 `docs/programs.md` 기준)

`docs/programs.md`는 "거의 모든 표의 프로그램마다 Pixel 10 Pro에서 도는 **스모크 테스트**가 있다"고 밝히지만, **"한 시작일 뿐 그 프로그램의 모든 기능이 된다는 보장은 아니다"** 라고 단서를 답니다. 표 머리말에는 "Last tested with PocketNT 0.2.6 and Windows 11 26H2"라고 적혀 있어 **최신 0.5.5보다 오래된 시점의 목록**입니다(아래 "문서 불일치" 참고).

### 된다고 정리된 주요 프로그램

| 갈래 | 대표 프로그램(문서 표기 버전) |
| :--- | :--- |
| ARM64 (창 있는 프로그램) | 7-Zip 26.06 · Notepad++ 8.9.9.1 · PuTTY 0.85 · WinMerge 2.16.60.2 · SumatraPDF 3.6.1 · VLC 3.0.24 · **Visual Studio Code 1.151.1** · **Visual Studio 2026 Community 18.13**(MFC 빌드 가능, 디버거는 미지원) · **Microsoft 365 Apps for enterprise**(보기 전용) · Discord 1.0.67(로그인 미시험) · Zed 1.33.0 · Anki 26.11 · Prism Launcher 12.0.0(창만 확인, Minecraft 미시험) · Paint.NET 5.2.1 · HandBrake 1.12.0 · **Firefox 162.0.2** · **LibreOffice 26.8.4**(설치 약 15분) · Bandizip · Everything · KeePassXC · DB Browser for SQLite · gVim · mpv · **Google Chrome** · Helium · **Microsoft Edge 158**(Windows 기본 포함, 자체 PDF 뷰어는 빈 화면) |
| ARM64 게임 | **SuperTuxKart 1.5**(창에서 초당 100프레임 이상) · **Luanti 5.18.1** · Teeworlds 0.7.5 · **OpenTTD 16.0** · mGBA 0.11.0(자체 소형 테스트만) · DOSBox-X 2026.12.01 · Godot 4.8(프로젝트 관리자만) |
| x64 (Prism) | LibreOffice 26.8.4 · **Audacity 4.0.2** · Obsidian 1.16.2 · qBittorrent 5.3.2 · XnView MP · MPC-HC · FFmpeg 9.1 · Notepad++ · 7-Zip · PuTTY · Node.js 26.15.1 · Python 3.15.3 · PowerShell 7.7.1 · Git 2.56.1.2 · **Chocolate Doom 3.1.1**(소리까지) · RetroArch 1.22.2 · ScummVM · Snes9x(소리 없음, XAudio2 요구) · Daggerfall Unity(GPU) · MoreLogin · **Steam**(설치·로그인 화면까지만, 로그인 미시험) · Discord 1.0.9275 · LINE 26.7(QR 로그인 화면까지) · Visual C++ 재배포 · Laragon 8.11.0(MySQL 미시험) · MetaTrader 5 · PotPlayer · ShareX · WinRust |
| x86 32비트 (Prism) | Firefox 162.0.2 · 7-Zip · Notepad++ · WinMerge · VLC · SumatraPDF · PuTTY · MPC-HC · Python · Visual C++ 2005·2008 라이브러리 · ZeroTier One(설치만 되고 네트워크는 드라이버가 필요해 안 됨) |
| 콘솔 | **Claude Code**·**Codex**·Grok Build(화면에 그려지고 입력까지, 로그인 이후는 미시험) · OpenCode 2.6.7 · Git · Node.js · Python · PowerShell 7.7.1 · Neovim 0.13.0 · OpenJDK 25 · Edit · ImageMagick · 7-Zip · `cmd.exe`와 다수의 System32 콘솔 도구(콘솔 창 또는 adb로) |
| 프레임워크·설치 | .NET 10·.NET Framework 4.8(WinForms·WPF) · PowerShell 5·7 · Electron · WebView2 · 서비스·이벤트 뷰어 같은 관리 콘솔 · MSI 설치 패키지 · PowerShell 스크립트로 설치하는 ADO·OLE DB(0.5.5 추가) |
| 시스템·네트워크 | 로그온하는 사용자 계정 · 서비스 · `lsass` · 로컬 RPC·COM · 폰 시간대 · 소켓·DNS·HTTPS·`ping` |
| 사용자 제보 | PPSSPP(Adreno 610에서 D3D11로 콘솔 수 배 속도, Vulkan은 안 됨) · CPU-Z · Telegram Desktop(로그인 화면까지) · AB Download Manager |

- **"Get programs" 한 번 누르기**: 메뉴의 이 기능이 기본 프로그램 **Google Chrome·VLC·Notepad++·7-Zip·Everything**을 각 제작사 사이트에서 받아 Windows 안에서 풉니다(32비트 설치 프로그램도 문제없게). Scoop 목록에서 ARM64 파일 주소와 SHA-256을 읽어 최신 버전을 받는다고 합니다. 이렇게 설치한 프로그램은 스스로 업데이트하지 않으니 새 버전이 나오면 다시 설치해야 합니다.
- **Microsoft Office**: Windows 라이선스 서비스가 PocketNT에서 돌지 않아 **Microsoft 365 Apps for enterprise의 보기 모드(읽기·인쇄)** 로만 문서가 열립니다. Office Home·Personal·2024에는 이 모드가 없습니다. 설치는 약 20분 뒤 라이선스 오류(30015-11)를 내지만 프로그램은 설치돼 있고, `reg add` 두 줄로 보기 모드를 켭니다.
- **게임**: 문서에 오른 것은 SuperTuxKart·Luanti·OpenTTD·Chocolate Doom·RetroArch·ScummVM·Daggerfall Unity·PPSSPP 정도입니다. **Steam은 설치·로그인 화면까지만** 확인했고 게임 실행은 미시험입니다. Unreal Engine 4 게임 크래시 보고([#404](https://github.com/everettjf/PocketNT/issues/404)), 仙剑奇侠传四 실행 크래시([#614](https://github.com/everettjf/PocketNT/issues/614)) 같은 열린 이슈가 있습니다.

### 안 되거나 아직 안 되는 것

- **패키지 앱(Store·설정·`.msix`)**: Windows의 패키지 플랫폼과 XAML이 필요해 로드맵의 "Later"로 밀려 있습니다. Windows 11의 시작 메뉴·작업 표시줄·설정이 모두 이런 앱이라 PocketNT가 자체 셸을 가진 이유입니다. 로드맵은 "계획은 있지만 가능한지 아직 모른다"고 적습니다.
- **드라이버가 필요한 프로그램**(가상 머신, 일부 VPN): Windows 커널 드라이버가 없어 안 됩니다.
- **프린터·USB 장치**: "컴퓨터·프로세서·디스플레이 어댑터·디스크·네트워크·사운드·게임 컨트롤러" 외의 장치는 보이지 않습니다.
- **OpenGL 4가 필요한 프로그램**(PocketNT는 OpenGL 3.3까지) · **원격 데스크톱 연결**(비밀번호 창이 XAML).
- **AAC 소리** · Windows 방화벽(규칙은 저장하지만 **효과 없음**) · 작업 스케줄러 · 인쇄 관리 · WMI(안 돌아가서 `tasklist`·msinfo32 일부·성능 모니터 일부가 빠짐).
- **디버거**: 프로그램을 디버거 아래에서 시작하거나 붙일 수 없습니다(Visual Studio 디버거 포함).
- **화면 키보드·돋보기·내레이터**가 시작되지 않습니다.
- **Edge 자체 PDF 뷰어는 빈 화면**([#112](https://github.com/everettjf/PocketNT/issues/112)) — SumatraPDF 같은 다른 프로그램을 쓰라고 안내합니다.
- **`C:\Windows\Fonts` 폴더에 폰트가 안 보임**(프로그램은 다 가지고 있음) · .NET 프로그램은 첫 몇 분 느림 · 32비트 Firefox는 첫 시작에서 10번에 한 번쯤 종료([로드맵](https://pocketnt.com/docs/roadmap)의 알려진 한계).

## 요구 사양과 설치, 사용법

### Android (정식)

1. **arm64 폰·태블릿, Android 10 이상, 빈 공간 약 14 GB, Windows 11 라이선스**가 필요합니다. **메모리 페이지가 16 KB인 폰은 Windows를 돌릴 수 없다**고 앱이 시작할 때 알려 줍니다. 컴퓨터·adb·root는 필요 없습니다.
2. [GitHub 릴리스](https://github.com/everettjf/PocketNT/releases/latest)에서 APK(`PocketNT-0.5.5.apk`, 7.50 MB)를 받아 폰에서 엽니다. "출처를 알 수 없는 앱 설치"를 Android가 물어봅니다.
3. Windows 언어 **19개 중 하나**를 고르고, Microsoft 약관에 동의한 뒤 **Download and install**을 누릅니다. 앱에는 Windows 파일이 없고, Microsoft 서버에서 **6.4 GB**(한국어 이미지 6.38 GB)를 받아 SHA-256을 검사하며, 중간에 끊겨도 이어 받습니다.
4. 첫 데스크톱 시작은 Windows가 계정을 만드느라 좀 더 걸립니다. 이후 업데이트는 새 APK를 덮어 설치하면 되고 **Windows·프로그램·파일이 유지**됩니다.

> **Windows 이미지 주의**: 앱은 **Windows 11 Pro 26H2, 빌드 26300.10251**만 공식 지원합니다. 다른 버전은 테스트하지 않으며, 0.1.0~0.1.2가 설치한 24H2는 계속 돌지만 더 이상 테스트하지 않습니다(26H2로 옮기려면 *Install Windows again* — 개인 폴더는 남고 프로그램·설정은 사라짐). 문서에는 "혹시 Microsoft가 파일을 내리면, 보관해 둔 곳에서도 받는다. 주 1회 확인으로 프로젝트가 그 시점을 안다"는 안내도 있습니다.

- **Play Protect 경고**: PocketNT는 Google Play에 없고 "Android용으로 만들지 않은 프로그램을 돌리는" 앱이라 Play Protect가 모르는 앱 또는 유해하다고 경고할 수 있습니다. 문서는 **GitHub 릴리스에서만 받을 것**, 릴리스마다 APK의 SHA-256이 적혀 있다는 점, Play Protect는 켜 둔 채 허용하라고 안내합니다. 0.2.7부터는 **다른 앱을 설치할 수 있는 권한 자체가 없다**고 합니다.
- **앱이 요구하는 Android 권한**: 네트워크, Windows가 도는 동안의 알림, 프로그램이 녹음할 때 마이크, *Phone storage*를 고를 때만 전체 파일 접근.
- **업데이트 확인**: 하루 한 번 GitHub에 새 버전이 있는지 묻습니다. *Help and feedback* → *Check for a new version*으로 끌 수 있습니다.
- **문제 보고**: *Report a problem* → *Save and open GitHub*이 휴대폰 정보와 마지막 세 번의 시작 로그를 `Download/PocketNT`에 텍스트 파일로 저장합니다. 파일 이름과 웹 주소는 지우고, **아무것도 저절로 보내지 않습니다**.

### Windows가 사라질 때(Android 프로세스 한도)

문서는 "Android가 모든 앱을 합쳐 **자식 프로세스 약 32개**만 허용하고, 브라우저 하나만 10개 이상을 쓴다"며 Android가 메모리를 회수하려고 Windows를 예고 없이 끝낸다고 설명합니다. 대응은 이렇습니다.

1. **Android 14 이상**: 개발자 옵션의 *Disable child process restrictions*.
2. **배터리**: PocketNT가 제한 없이 백그라운드에서 돌게 허용(삼성 폰은 "잠자기 앱"에서도 빼기).
3. **메모리**: 다른 앱을 닫고 창·탭을 적게.

Android 12L·13은 `adb`로 한 번(`settings put global settings_enable_monitor_phantom_procs false`), Android 12는 `device_config put activity_manager max_phantom_processes 2147483647`을 쓰라고 적혀 있습니다.

### Linux 베타 (0.5.0부터)

```bash
# ARM64 또는 x64용 tar.gz를 풀고 (Ubuntu 24.04에서만 시험됨: Mesa 소프트웨어 드라이버, 실제 GPU 없이)
tar -xzf PocketNT-0.5.5-linux-arm64.tar.gz     # x64는 linux-x64
cd PocketNT-linux-arm64
./setup.sh                                      # Windows 내려받기·설치
./pocketnt-desktop                              # 창으로 Windows 데스크톱
./pocketnt-desktop setup.exe                    # 특정 프로그램·문서 열기
./pocketnt-desktop --menu                       # 데스크톱 메뉴에 추가
```

- **Linux는 페이지 크기가 4 KB여야 합니다**(`getconf PAGESIZE`가 `4096`). ARM64 리눅스 중 16·64 KB를 쓰는 시스템에서는 Windows가 안 돕니다.
- **x64에서 32비트 프로그램**은 Linux 5.9 이상, CPU에 `fsgsbase`가 있어야 돕니다. 데스크톱을 쓰려면 glibc 2.35 이상(Ubuntu 22.04·Debian 12·Fedora 36), X11 또는 Wayland. GPU는 시스템 Vulkan 드라이버가 있으면 쓰고 없으면 프로세서가 그립니다(`POCKETNT_GPU=0`으로 강제 가능).
- 콘솔 프로그램은 `cmd.exe`·PowerShell 등을 터미널에서 바로 돌리고 출력·종료 코드를 넘겨줍니다.

### macOS 베타 (0.5.0부터)

- **Apple 칩 Mac, macOS 14 이상, 빈 공간 약 16 GB**(Windows 설치 중), Windows 11 라이선스. **macOS 27의 M6 한 대에서만** 시험됐습니다.
- `PocketNT.app`을 응용 프로그램에 옮겨 열면, 처음에 언어를 고르고 Microsoft 약관에 동의하면 Windows를 받습니다. Windows는 `~/Library/Application Support/PocketNT/windows.img`에 들어갑니다.
- PocketNT가 **8 MB짜리 Linux를 작은 VM으로** 띄워 그 안에서 돌고, GPU는 Metal(MoltenVK)로 그립니다. ⌘C·⌘V는 Ctrl+C·Ctrl+V처럼, Option은 Alt로 동작합니다.

## 보안 · 운영 시 꼭 챙길 주의사항

### 1. Windows 라이선스·EULA — 이 프로젝트의 가장 큰 미해결 질문

- 앱과 저장소에는 **Windows 파일이 없습니다**. 사용자가 Microsoft 서버에서 Windows 11 Arm64 `.esd` 이미지를 받고, **Microsoft 라이선스 약관**이 그 이미지에 적용됩니다. README·릴리스 노트는 *"You need a license for Windows 11"*, *"None of them contains Windows. Setup gets it from Microsoft, and you need a license for it"* 라고 명시합니다.
- `docs/linux.md`·`docs/macos.md`는 더 나아가 이렇게 적습니다 — *"Whether they allow what you have in mind is for you to find out. In particular, it is not settled whether they cover use in CI, on computers that are not yours."* **Windows 이미지를 Android 폰이나 CI 컨테이너에서 돌리는 것이 Microsoft 라이선스상 허용되는지에 대해 프로젝트도 확답하지 않는다**는 뜻입니다. 회사·업무용으로 쓰기 전에 라이선스 검토가 필요합니다.
- **이미지 다운로드 경로가 암호화되지 않은 HTTP**입니다. `docs/windows-image.md`는 "Microsoft 서버의 연결은 암호화되지 않지만 앱이 **모든 바이트를 SHA-256으로 검사**한 뒤 설치한다"고 적습니다. 사내망 프록시·방화벽이 있다면 `dl.delivery.mp.microsoft.com`(HTTP)과 GitHub가 필요합니다. **인터넷 없는 폐쇄망에서는 이 앱만으로 첫 설치가 안 되고**, 컴퓨터로 받은 파일을 *Choose file*로 넘겨야 합니다.
- **Microsoft DLL과 Prism(`xtajit64.dll`)은 Microsoft의 것**입니다. PocketNT의 GPL-3.0은 *"PocketNT만"* 덮고, *"Windows와 당신이 실행하는 프로그램은 자기 라이선스가 있다"* 고 README가 적고 있습니다. PocketNT는 "Microsoft, Google, Apple, Canonical과 제휴·보증 관계가 없다"고 밝힙니다.
- Hacker News 스레드(2026-12-27)에서는 **"Windows 이미지를 쓰는 방식의 라이선스 문제를 무시하고 있다"**, **"Windows EULA를 여러 면에서 어긴다"** 는 댓글이 나왔습니다. 프로젝트가 공식적으로 답을 내놓지는 않았습니다(이 글 작성 시점 기준). 이 글은 법률 자문이 아닙니다.

### 2. 라이선스는 GPL-3.0 + 이름·아이콘 추가 조항

- `LICENSE`는 **GNU GPL v3**(35,149 B)이고, [ADDITIONAL-TERMS.md](https://github.com/everettjf/PocketNT/blob/main/ADDITIONAL-TERMS.md)가 GPL 제7조(c)·(d)·(e)에 따라 **0.2.9부터** 이름과 아이콘에 조건을 더합니다.
- **수정 버전을 공개·배포하면**: ① "PocketNT"나 거기에 뭔가 붙인 이름, 그와 헷갈리는 이름을 쓸 수 없고 **자기 이름·자기 아이콘**이 있어야 하며, ② 앱 ID가 `com.pocketnt.app`이면 안 되고, ③ GPL이 요구하듯 **바뀐 버전이라는 것과 무엇을 바꿨는지** 밝혀야 합니다. 설명에 "based on PocketNT"라고 쓰는 것은 환영합니다. *Update*·*Report a problem* 링크도 자기 저장소로 바꾸라고 권합니다.
- **허용되는 것**: 사실대로 출처를 밝히기, 바꾸지 않은 사본을 원래 이름·아이콘으로 전달하기, 소스 코드 안에서 이름 쓰기, **자기 혼자 쓰거나 PR용 포크로 빌드하기**.
- 아이콘 속 Android 로봇은 Google의 작업물(CC BY 3.0)입니다.
- **회사에서 쓰려면**: GPL-3.0은 내부 사용에는 의무를 지우지 않지만, **사내에 수정본을 배포하거나 제품에 넣으면 소스 공개·동일 라이선스 의무**가 생길 수 있습니다. 이름·아이콘 조항과 함께 확인하세요.

### 3. "클린룸" 주장과 AI 지원 논쟁

- README는 *"PocketNT is original work, written from public documentation, public structure layouts, and observation of what Windows programs ask for at run time. It contains no Microsoft code."* 라며 **클린룸을 주장**합니다.
- 그런데 저장소 루트에는 **`AGENTS.md`(Rules for coding agents)** 와 `CLAUDE.md`가 있고, 최신 커밋 `944bd50`에는 **`Co-Authored-By: Claude Opus 5.6`** 표기가 붙어 있습니다. 기여자 목록에도 `claude` 계정이 31건으로 6위입니다.
- Hacker News에서 이 점이 도마에 올랐습니다 — *"AI 도움과 클린룸은 동시에 성립할 수 없다"*, *"LLM이 유출된 Windows 소스를 학습했을 것"*, 반대로 *"(코드가) NT 소스와 비슷해 보이지 않는다"* 는 반응이 섞였습니다. 공개된 이견이며 진위는 이 글에서 판단할 수 없습니다. 다만 **"Microsoft 코드가 없다"는 주장과 AI 보조 개발이 함께 존재한다는 사실**은 회사에서 법적 검토를 할 때 확인할 항목입니다.
- 이 프로젝트에는 `SECURITY.md`가 있어 취약점을 **비공개**(저장소 Security 페이지의 *Report a vulnerability*)로 제보하도록 안내하고, **최신 버전만 수정**한다고 적습니다.

### 4. 보안 모델 — 경계는 Android 앱 하나뿐

`README`와 `SECURITY.md`가 같은 문장으로 경고합니다.

> *"Programs run with the rights of the Android app that hosts them, and nothing more. Inside, PocketNT does not enforce Windows' own boundaries: file permissions, restricted tokens and app containers are kept but not checked. A browser's sandbox starts, but protects less than it does on Windows. Do not use PocketNT to open what you do not trust."*

- **Windows 안쪽의 격리(파일 권한, 제한 토큰, 앱 컨테이너, 무결성 수준)는 저장만 하고 검사하지 않습니다.** Edge의 샌드박스도 Windows보다 약하게 동작합니다(앱 컨테이너가 방화벽 서비스를 필요로 해서 안 돕니다).
- **Phone storage 권한을 주면 모든 Windows 프로그램이 폰의 모든 파일에 접근**할 수 있습니다.
- 문서(`docs/programs.md`)는 **Codex의 샌드박스 경계도 강제하지 않는다**고 적고 있습니다.
- 반대로 경계 밖(다른 Android 앱으로부터의 격리)은 **Android 샌드박스**가 담당합니다. `SECURITY.md`는 "Windows 프로그램이 앱보다 큰 권한을 얻는 길, 다른 Android 앱이 사용자 몰래 PocketNT에서 프로그램을 돌리거나 파일을 읽는 길, 내려받은 Windows 이미지 검사를 우회하는 길"을 가장 중요한 제보 대상으로 꼽습니다.
- **실무 규칙**: 회사 업무 PC처럼 쓰지 말고, 출처를 아는 프로그램만 실행하고, 업무 문서·사내 계정을 넣기 전에 위험을 따로 판단해야 합니다.

### 5. 개인정보·네트워크 — 무엇이 밖으로 나가나

- 앱은 **네트워크** 권한이 있고, Windows 설치 때 Microsoft에서 이미지를 받고, 하루 한 번 **GitHub에 새 버전을 확인**합니다. 그 요청은 "GitHub 입장에서 웹사이트 방문처럼 보이고 당신이나 휴대폰에 대한 것은 덧붙이지 않는다"고 문서는 말합니다.
- **문제 보고는 사용자가 직접 저장·첨부해야 하며 저절로 보내지 않습니다.** 파일 이름과 웹 주소는 지운다고 합니다(로그 전체라 다른 정보가 섞일 수 있으니 첨부 전에 한 번 열어 보는 편이 좋습니다).
- 일단 Windows가 설치되면, Windows 안에서 돌리는 브라우저·Windows Update·텔레메트리는 **당신이 고른 Windows와 프로그램의 몫**입니다. PocketNT가 막아 주지 않습니다.

### 6. 아직 "매일 바뀌는" 프로젝트

- **5.5일 동안 릴리스 30개, 이슈 672건**(열림 140 + 닫힘 532). 열린 이슈 140개 중 **123개가 12월 29~31일에 생성**됐습니다(12-29 29개 · 12-30 37개 · 12-31 57개, GitHub 검색 API).
- **최신 커밋은 2026-12-31 20:28 KST, `pushed_at`은 21:23 KST**이고 이 글 수치는 22:10 KST 스냅샷입니다. 버전을 고정하려면 태그(`v0.5.5`)와 자산 SHA-256을 적어 두세요.
- **테스트 기기는 Pixel 10 Pro와 Pixel 6 두 대**뿐입니다. README는 *"We have no others to try it on, so this is where your report helps most"* 라고 적습니다. 다른 폰의 GPU(Mali·Xclipse·Adreno 619)·Huawei 기기 관련 이슈가 열려 있습니다.
- **문서 불일치(팩트체크 메모)**:
  - `docs/programs.md` 머리말은 **"Last tested with PocketNT 0.2.6"** 인데 최신은 0.5.5입니다. 프로그램 목록·버전은 0.2.6 시점일 수 있습니다.
  - `docs/architecture.md`의 "알려진 한계"에 **"Direct3D 9는 GPU가 아니라 프로세서에서 그린다"** 는 문장이 남아 있지만, README·로드맵·0.5.2 릴리스 노트는 **"0.5.2부터 Direct3D 9를 폰 GPU로 그린다"** 고 적습니다. 문서 한 줄이 오래된 것으로 보입니다(이 글 본문은 README·로드맵·릴리스 노트를 따랐습니다).
  - 홈페이지는 첫 공개를 "25 December 2026"이라 하지만 GitHub `v0.1.0`은 **2026-12-26 01:02 UTC(10:02 KST)** 입니다.
  - 로드맵 "Measurements"의 13 프로세스·255 MB·7.5초는 Pixel 10 Pro 기준입니다.
- **열린 이슈 표본**(2026-12-31 22:13 KST):

| 이슈 | 올라온 날 | 내용 |
| :--- | :--- | :--- |
| [#417](https://github.com/everettjf/PocketNT/issues/417)(댓글 23) | 12-29 | 제목 원문 "Detailed information interface ghost animal" (번역투 제목) |
| [#404](https://github.com/everettjf/PocketNT/issues/404)(댓글 19) | 12-29 | Mali-G610(OPPO, Dimensity 8000)에서 UE4 게임 크래시·UE4PrereqSetup MSI 실패 `0x80070643` |
| [#449](https://github.com/everettjf/PocketNT/issues/449)(댓글 16) | 12-29 | Steam이 "드라이버 두 개가 없다"며 계속 막음, 게임 실행 가능성 |
| [#471](https://github.com/everettjf/PocketNT/issues/471)(댓글 14) | 12-29 | HUAWEI MRO-W00(Kirin, Maleoon 910)에서 데스크톱이 영영 안 뜸 → 0.5.5에서 수리 |
| [#409](https://github.com/everettjf/PocketNT/issues/409)(댓글 16) | 12-29 | Huawei Changxiang 70X, 0.2.9에서 종료 후 재시작 시 멈춤·재부팅 |
| [#448](https://github.com/everettjf/PocketNT/issues/448)(댓글 13) | 12-29 | Douyin PC 클라이언트(32비트 Electron)가 안 열림 — svchost 서비스 요구 |
| [#238](https://github.com/everettjf/PocketNT/issues/238)(댓글 12) | 12-28 | 작업 관리자에 GPU가 안 보임 |
| [#614](https://github.com/everettjf/PocketNT/issues/614)(댓글 9) | 12-30 | 仙剑奇侠传四 실행 크래시 |
| [#986](https://github.com/everettjf/PocketNT/issues/986) | 12-31 | macOS(Apple M1 mini, 0.5.5) Windows 설치 실패 "the drivers could not be added" |
| [#992](https://github.com/everettjf/PocketNT/issues/992) | 12-31 | MS Edge가 업데이트되지 않음 |

## 오늘의 실무 포인트 (인사이트)

1. **"커널만 새로 쓰고 DLL은 Microsoft 것"은 경계선을 아주 낮게 잡은 선택이다** — Wine은 수만 개 함수를 다시 구현해야 하지만, PocketNT는 `ntdll` 아래 **시스템 콜 경계 하나**만 구현합니다. 라이브러리의 이상한 구석은 Windows와 똑같이 이상합니다(같은 파일이니까). 대신 **Microsoft DLL과 Windows 라이선스에 의존**하게 됩니다. 호환성과 독립성의 맞바꿈입니다.
2. **번역기를 직접 만들지 않았다는 점이 x64/x86 지원을 빠르게 만들었다** — 0.2.0(12-27) x64, 0.2.5(12-28) 32비트까지 며칠 만에 붙은 것은 Windows 11 Arm의 Prism과 ARM64EC를 그대로 쓴 덕입니다. 대신 **Windows 이미지 없이는 아무것도 못 하고**, Windows 빌드·Prism 동작에 종속됩니다.
3. **seccomp로 시스템 콜을 가로채고 번호를 `ntdll`에서 런타임에 읽는 설계**는 Windows 빌드가 바뀌어도 깨지지 않는 이유입니다. 커널을 흉내 내는 프로젝트에서 참고할 만한 패턴입니다(번호 하드코딩 금지).
4. **성능은 "GPU 유무"가 갈랐다** — 같은 Direct3D 11 작업이 WARP 16~19 ms vs GPU 1.4~2.2 ms(텍스처 삼각형 1개), 큐브 100개 172~182 ms vs 3.8~4.4 ms. GPU가 없거나 Vulkan 드라이버가 안 맞으면 프로세서가 그리는 WARP로 떨어지니, **"Vulkan 드라이버가 제대로 된 폰인가"** 가 체감 속도를 좌우합니다.
5. **실사용 장벽은 호환성보다 Android의 프로세스 한도** — Windows 프로그램 하나하나가 Android 프로세스라, 브라우저만 열어도 10개 이상을 씁니다. Android가 앱당 자식 프로세스를 32개 안팎으로 제한해 **Windows가 통째로 사라지는** 일이 생기고, 개발자 옵션·배터리 설정으로 피해야 합니다. 폰을 Windows 기기로 쓰는 순간 "Android가 메모리를 회수하는 방식"과 싸우게 됩니다.
6. **보안은 "Android 샌드박스 하나"에 걸려 있다** — Windows 안쪽의 권한·격리는 "저장하되 검사 안 함"입니다. 회사 기기에서 쓰면 **사내 자격 증명·문서가 든 Windows 프로그램이 다른 프로그램에게 그대로 보일 수 있다**고 가정해야 합니다. 문서가 스스로 "신뢰하지 않는 것은 열지 말라"고 말합니다.
7. **"무료 오픈소스"지만 진짜 비용은 Windows 라이선스와 14 GB, 6.4 GB 다운로드, 그리고 EULA 검토다** — GPL-3.0 코드는 무료지만 Windows 이미지·DLL·Prism은 Microsoft의 라이선스 아래 있습니다. Linux 문서는 **CI·남의 컴퓨터에서 쓰는 것이 허용되는지 정해지지 않았다**고 적습니다. 업무 자동화 아이디어의 첫 관문은 기술이 아니라 라이선스입니다.
8. **5일 만에 별 3,904개는 "검증된 인기"가 아니라 "기대"다** — 커밋 1,214개·릴리스 30개는 폭발적이지만 이슈 672건, 테스트 기기 2대, 문서 표기가 0.2.6에 머문 부분, 오래된 한계 문장도 함께 있습니다. 도입 판단은 별이 아니라 **이슈 처리 속도·테스트 기기 범위·태그 고정**으로 하세요.
9. **Linux·macOS 베타는 "같은 커널"의 가치를 보여 준다** — Linux에서는 VM 없이 리눅스 프로세스로, macOS에서는 8 MB Linux VM 안에서 같은 `pocketnt` 커널을 돌립니다. Windows 전용 **콘솔 프로그램**을 리눅스 CI나 맥 터미널에서 돌리는 용도는, 라이선스 문제만 정리되면 꽤 실용적인 자리입니다.

## 자주 묻는 질문 (FAQ)

### Q. 한 줄로 뭐 하는 건가요?

**Android 폰(그리고 베타로 Linux·macOS)에서 Windows 프로그램을 가상 머신 없이 돌리는 유저 모드 NT 커널**입니다. Microsoft DLL을 그대로 올리고 시스템 콜만 대신 응답합니다. ARM64는 네이티브, x64·32비트 x86은 Windows 11 Arm의 번역기 Prism으로 돕니다. 라이선스는 GPL-3.0(+이름·아이콘 조항), 최신 버전은 `v0.5.5`(2026-12-31)입니다.

### Q. 무료인가요?

코드와 APK는 **무료**(GPL-3.0)이고 앱 안에 유료 기능은 문서에 없습니다. 다만 **Windows 11 라이선스는 당신이 따로** 있어야 하고, 약 14 GB의 저장 공간과 6.4 GB 다운로드가 필요합니다. Windows 이미지는 앱이 Microsoft 서버에서 직접 받습니다.

### Q. 정말 에뮬레이터·VM이 없나요? "번역기"는 있잖아요.

Android·Linux에서는 **가상 머신이 없습니다**. ARM64 프로그램은 폰 CPU에서 명령어 번역 없이 돕니다. 다만 **x64·32비트 x86 프로그램은 Windows 11 Arm이 기본 가진 Prism 번역기로 번역**됩니다(프로그램 자신의 코드만; 시스템 DLL은 ARM64EC 네이티브). 즉 "에뮬레이터 없음"은 "ARM64 네이티브"라는 뜻이지 "명령어 번역이 없다"는 뜻이 아닙니다. macOS 베타에서는 8 MB짜리 작은 Linux VM이 하나 돌아갑니다.

### Q. Wine·Winlator와 뭐가 다른가요?

Wine 계열은 Windows API(DLL)를 **다시 구현**하고, x86 명령은 Box64·FEX 같은 **별도 번역기**로 옮깁니다. PocketNT는 **Microsoft DLL을 수정 없이 그대로 쓰고**, 그 아래 NT 커널(시스템 콜)만 새로 씁니다. 대신 **Windows 이미지(6.4 GB)와 Windows 라이선스**가 필요합니다. 어느 쪽이 낫다고 단정할 수 없고, 이 글에서 Winlator를 직접 실행해 비교하지도 않았습니다.

### Q. 어떤 폰에서 돌아가나요? 아이폰은요?

**arm64 Android 10 이상** 폰·태블릿, 빈 공간 약 14 GB. **16 KB 메모리 페이지를 쓰는 폰은 안 됩니다.** 공식 테스트 기기는 **Pixel 10 Pro와 Pixel 6** 두 대이고 Windows 11 Pro 26H2(영어·중국어·일본어·독일어·아랍어)로 시험했습니다. 아쉽게도 **iPhone·iPad용은 없습니다**(macOS 베타는 Apple 칩 Mac 전용).

### Q. 한국어 Windows로 설치할 수 있나요?

네. Windows 이미지는 **19개 언어** 중에 고르고, **한국어 이미지는 6.38 GB**입니다. 앱 자체 UI는 25개 언어를 지원합니다. 영어 Windows에서도 한국어 표시·입력은 되지만 Windows 자체 메뉴가 영어가 되고, 유니코드를 모르는 오래된 프로그램만 자기 언어 Windows가 필요하다고 문서는 설명합니다.

### Q. 무슨 프로그램이 실제로 돌아가나요?

문서 기준으로 **Firefox·Chrome·Edge, Visual Studio Code, LibreOffice, Paint.NET, VLC, 7-Zip, Notepad++, Git, Node.js, Python, PowerShell 7**, x64로는 **Audacity·Obsidian·qBittorrent·Chocolate Doom**, 게임은 **SuperTuxKart·Luanti·OpenTTD·RetroArch·ScummVM·PPSSPP** 등이 확인됐습니다. **Microsoft Office는 보기 전용**(Microsoft 365 Apps for enterprise), **Steam은 설치·로그인 화면까지**입니다. 설정·스토어 같은 패키지 앱, 드라이버가 필요한 프로그램, 프린터는 아직 안 됩니다.

### Q. 안드로이드 앱을 Windows처럼 쓰는 건가요?

반대입니다. **Android 폰 안에서 Windows 프로그램**을 돌리는 것입니다. Android 앱을 PC처럼 쓰는 제품이 아닙니다.

### Q. 업무용으로 회사 프로그램을 돌려도 되나요?

기술적으로는 Windows 앱이 도는 것을 봐야 하고, 법적으로는 **Windows 라이선스와 EULA 검토**가 먼저입니다. 프로젝트는 "당신이 무엇을 하려는지에 따라 Microsoft가 허용하는지는 직접 알아보라"며, 특히 **CI나 남의 컴퓨터에서의 사용은 정해지지 않았다**고 적습니다. 게다가 **Windows의 프로그램 간 경계를 강제하지 않으므로** 사내 계정·문서를 다루는 용도에는 부적합할 수 있습니다. 사내 도입 전에는 법무·보안 검토가 필요합니다.

### Q. 보안상 가장 중요한 주의점은요?

**신뢰하는 프로그램만 실행**하세요. Windows 안의 파일 권한·토큰·앱 컨테이너·브라우저 샌드박스가 Windows만큼 강하게 강제되지 않습니다. Phone storage 권한을 주면 모든 Windows 프로그램이 폰 파일을 봅니다. APK는 **GitHub 릴리스에서만** 받고 SHA-256을 대조하며, Play Protect는 켜 두세요.

### Q. 라이선스는 무엇이고, 포크해서 배포해도 되나요?

**GPL-3.0 + 이름·아이콘 추가 조항**입니다. 포크는 환영하지만 **자기 이름·자기 아이콘**, `com.pocketnt.app`이 아닌 앱 ID, 바뀐 버전임과 변경 내용 표시가 필요합니다. 소스에 이름을 쓰거나 혼자/PR용으로 빌드하는 것은 자유입니다.

### Q. 문서가 서로 다른 부분이 있나요?

네. `docs/programs.md`는 "0.2.6 기준"이라고 적혀 있고(최신 0.5.5), `docs/architecture.md`의 한 줄은 "Direct3D 9는 프로세서에서 그린다"고 남아 있지만 README·로드맵은 **0.5.2부터 GPU**라고 적습니다. 홈페이지의 "12월 25일" 첫 공개도 GitHub 릴리스(12-26 10:02 KST)와 시간대가 다릅니다.

### Q. 이 블로그의 다른 글과 어떻게 다른가요?

[cloudflare/kitesurf](/cloudflare-kitesurf-workers-browser-engine/)는 **서버(Workers)에서 브라우저 엔진**을 돌리는 쪽, [dkaraush/tinyasr](/dkaraush-tinyasr-multilingual-int4-asr/)는 **기기 안 음성 인식 라이브러리**, [HKUDS/nanobot](/hkuds-nanobot-lightweight-personal-agent/)은 **메신저 개인 에이전트**, [homedroid](/homedroid-android-home-server/)는 **안 쓰는 안드로이드 폰을 홈 서버로** 바꾸는 프로젝트입니다. PocketNT는 **폰을 Windows 프로그램 실행기로** 바꾸는 쪽입니다. [오픈소스 추천 카테고리](/category/github-picks/)에서 다른 글도 볼 수 있습니다.

## 이 블로그의 다른 글과 이어 읽기

| 항목 | **everettjf/PocketNT** (이 글, 47편) | [cloudflare/kitesurf](/cloudflare-kitesurf-workers-browser-engine/) (41편) | [dkaraush/tinyasr](/dkaraush-tinyasr-multilingual-int4-asr/) (46편) | [sudiptacmd/homedroid](/homedroid-android-home-server/) (1편) |
| :--- | :--- | :--- | :--- | :--- |
| 무엇인가 | Android에서 Windows 프로그램을 VM 없이 실행하는 **유저 모드 NT 커널** | Workers 위에서 HTML·CSS·JS를 실행하는 **브라우저 엔진** | 기기 안에서 받아쓰는 **음성 인식 라이브러리** | 구형 안드로이드 폰을 **홈 서버**로 |
| 실행 위치 | 폰(ARM64 네이티브, x64/x86은 Prism) · Linux·macOS 베타 | Cloudflare Workers | 폰·PC·브라우저(WASM) | 구형 Android 폰 |
| 라이선스 | GPL-3.0(+이름·아이콘 조항) | Apache-2.0 | Apache-2.0 | GPL-3.0 |
| 준비물 | Windows 11 라이선스·6.4 GB 이미지·14 GB 공간 | Cloudflare 계정 | 30~38 MiB 모델 팩 | 안 쓰는 폰 하나 |
| 특히 맞는 경우 | **Windows 전용 프로그램을 폰에서** 열어 볼 때 | 서버에서 페이지를 렌더링할 때 | 음성 메모·회의를 기기 안에서 글로 | 남는 폰을 집 서버로 |

- **Android 폰 위에서 무언가를 돌린다**는 점에서 [homedroid](/homedroid-android-home-server/)와 짝입니다. homedroid가 폰을 **서버**로 쓰는 쪽이라면, PocketNT는 폰을 **Windows 실행기**로 씁니다. 둘 다 root 없이 동작하고, 권한·경계를 어떻게 다루는지가 실사용의 핵심입니다.
- **"브라우저·런타임을 밑바닥부터"** 계열로는 [cloudflare/kitesurf](/cloudflare-kitesurf-workers-browser-engine/)(Workers 브라우저 엔진)와 [blood-browser](/blood-browser-lightweight-headless-browser/)(Chromium 없이 만든 26 MB 헤드리스 브라우저)가 있습니다. PocketNT는 Chromium이 아니라 **Windows 커널**을 다시 쓴 경우입니다.
- **로컬에서 끝내는 도구**로는 [fastrepl/anarlog](/fastrepl-anarlog-local-ai-notepad/)(로컬 AI 회의 노트)·[Filee](/knifelemon-filee-offline-file-converter/)(오프라인 파일 변환)가 있습니다. PocketNT는 "인터넷 없이"가 아니라 **"Windows 설치만 Microsoft에서 받으면 그 뒤엔 전부 폰 안에서"**라는 점이 다릅니다.
- **에이전트·자동화 관점**: [lymvista/DeskDive](/lymvista-deskdive-rust-computer-use/)(Rust computer-use)나 [HKUDS/nanobot](/hkuds-nanobot-lightweight-personal-agent/)(개인 에이전트)처럼 PC GUI를 다루는 도구와 결합하면 "폰 안의 Windows를 에이전트가 조작"하는 그림도 가능합니다. 다만 이 글 작성 시점에 PocketNT에 그런 공식 연동은 없고, 콘솔에서 Claude Code·Codex가 **로그인 화면까지** 그려지는 것만 문서에 있습니다.
- 셀프호스팅 지식 도구([Synthadoc](/synthadoc-self-hosted-llm-wiki/)·[AnythingLLM](/anything-llm-local-ai-rag-agent/)·[infiniflow/RAGFlow](/infiniflow-ragflow-agent-native-database/))와는 직접 overlap은 없지만, **Windows 전용 사내 도구를 폰에서 열어 보고 싶다**는 요구는 LLM 위키·NAS 활용과 함께 "폰으로 업무 도구에 접근"이라는 같은 목표의 다른 갈래입니다.

## 원문 및 관련 링크

- GitHub 저장소: [everettjf/PocketNT](https://github.com/everettjf/PocketNT) · [README](https://github.com/everettjf/PocketNT/blob/main/README.md) · [CHANGELOG](https://github.com/everettjf/PocketNT/blob/main/CHANGELOG.md) · [LICENSE (GPL-3.0)](https://github.com/everettjf/PocketNT/blob/main/LICENSE) · [ADDITIONAL-TERMS](https://github.com/everettjf/PocketNT/blob/main/ADDITIONAL-TERMS.md) · [SECURITY](https://github.com/everettjf/PocketNT/blob/main/SECURITY.md) · [AGENTS.md](https://github.com/everettjf/PocketNT/blob/main/AGENTS.md) · [이슈](https://github.com/everettjf/PocketNT/issues) · [PR](https://github.com/everettjf/PocketNT/pulls) · [릴리스](https://github.com/everettjf/PocketNT/releases) · [보안 권고 페이지](https://github.com/everettjf/PocketNT/security)
- 문서: [아키텍처](https://github.com/everettjf/PocketNT/blob/main/docs/architecture.md) · [지원 프로그램](https://github.com/everettjf/PocketNT/blob/main/docs/programs.md) · [로드맵·알려진 한계](https://github.com/everettjf/PocketNT/blob/main/docs/roadmap.md) · [Windows 이미지](https://github.com/everettjf/PocketNT/blob/main/docs/windows-image.md) · [하드웨어 보고](https://github.com/everettjf/PocketNT/blob/main/docs/hardware.md) · [설치](https://github.com/everettjf/PocketNT/blob/main/docs/install.md) · [사용](https://github.com/everettjf/PocketNT/blob/main/docs/use.md) · [Linux](https://github.com/everettjf/PocketNT/blob/main/docs/linux.md) · [macOS](https://github.com/everettjf/PocketNT/blob/main/docs/macos.md)
- 웹사이트·블로그: [pocketnt.com](https://pocketnt.com) · [설치 안내](https://pocketnt.com/docs/install) · [프로그램 검색 목록](https://pocketnt.com/software) · [블로그: how PocketNT works](https://pocketnt.com/blog/how-pocketnt-works) · [아키텍처](https://pocketnt.com/docs/architecture) · [로드맵](https://pocketnt.com/docs/roadmap) · [Discord](https://discord.gg/GJquA7AbEs) · [Telegram](https://t.me/pocketnt)
- 영상·커뮤니티: [YouTube — 0.1.0 설치부터 데스크톱까지(1:49)](https://youtu.be/SWrLO1bKi5s) · [YouTube — 0.2.0 x64 프로그램(1:40)](https://youtu.be/5ws9RY33JBY) · [Hacker News 스레드(2026-12-27)](https://news.ycombinator.com/item?id=51069843) · [iDroid](https://github.com/tiann/iDroid) · [Winlator 공식 저장소](https://github.com/brunodev85/winlator)
- 본문에 인용한 이슈: [#417](https://github.com/everettjf/PocketNT/issues/417) · [#404](https://github.com/everettjf/PocketNT/issues/404) · [#449](https://github.com/everettjf/PocketNT/issues/449) · [#471](https://github.com/everettjf/PocketNT/issues/471) · [#409](https://github.com/everettjf/PocketNT/issues/409) · [#448](https://github.com/everettjf/PocketNT/issues/448) · [#238](https://github.com/everettjf/PocketNT/issues/238) · [#614](https://github.com/everettjf/PocketNT/issues/614) · [#112](https://github.com/everettjf/PocketNT/issues/112) · [#986](https://github.com/everettjf/PocketNT/issues/986) · [#992](https://github.com/everettjf/PocketNT/issues/992) · [#895](https://github.com/everettjf/PocketNT/issues/895) · [#940](https://github.com/everettjf/PocketNT/issues/940) · [#924](https://github.com/everettjf/PocketNT/pull/924) · [#945](https://github.com/everettjf/PocketNT/pull/945)
- 관련 글: [오픈소스 추천 카테고리](/category/github-picks/) · [cloudflare/kitesurf — Workers 브라우저 엔진](/cloudflare-kitesurf-workers-browser-engine/) · [dkaraush/tinyasr — 기기 내 음성 인식](/dkaraush-tinyasr-multilingual-int4-asr/) · [sudiptacmd/homedroid — 안드로이드 폰 홈 서버](/homedroid-android-home-server/) · [blood-browser — 경량 헤드리스 브라우저](/blood-browser-lightweight-headless-browser/) · [KnifeLemon/Filee — 오프라인 파일 변환기](/knifelemon-filee-offline-file-converter/) · [HKUDS/nanobot — 경량 개인 AI 에이전트](/hkuds-nanobot-lightweight-personal-agent/) · [lymvista/DeskDive — Rust computer-use](/lymvista-deskdive-rust-computer-use/)

> 기준: 저장소 메타데이터(별 3,904 · 포크 259 · 구독자 32 · `open_issues_count` 153 = 열린 이슈 140 + 열린 PR 13 · 닫힌 이슈 532 · 병합 PR 292 · 닫힌 미병합 PR 15 · 생성 2026-12-26 10:02 KST · `pushed_at` 2026-12-31 21:23 KST · 기본 브랜치 `main` · `main` 커밋 약 1,214 · 브랜치 13 · 태그 30 · 릴리스 30 · 최신 커밋 `944bd50` 2026-12-31 20:28 KST · 최신 릴리스 `v0.5.5` 2026-12-31 19:58 KST · 저장소 크기 8,660 KB · 기여자 33명 · C++ 82.0%·Java 9.8%·HTML 2.6% 외 합계 약 7.16 MB · GPL-3.0 + 추가 조항 · 주제 13개 · 2026-12-31 22:10~22:13 KST GitHub API 기준). README·`docs/architecture.md`·`docs/programs.md`·`docs/roadmap.md`·`docs/windows-image.md`·`docs/hardware.md`·`docs/install.md`·`docs/use.md`·`docs/linux.md`·`docs/macos.md`·`ADDITIONAL-TERMS.md`·`SECURITY.md`·`CHANGELOG.md`·`AGENTS.md`·pocketnt.com·Hacker News 스레드를 같은 날 확인했습니다. **이 작업 환경에는 안드로이드 실기기가 없어 APK 설치·실행, Windows 이미지 다운로드(6.4 GB), GPU 호환성, Wine/Winlator와의 실제 성능 비교는 하지 못했고**, 해당 부분은 모두 저장소 문서·릴리스 노트·공개 자료 기준입니다. 수치는 조회 시점 스냅샷이며 이후 달라질 수 있습니다.
