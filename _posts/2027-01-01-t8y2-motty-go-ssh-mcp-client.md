---
layout: post
title: "[오픈소스 추천] t8y2/motty — SSH·SFTP·포트 포워딩·VNC/RDP·AI·MCP를 한 창에 담은 Go 네이티브 데스크톱 클라이언트 (★ 6,509 · Apache-2.0 · v0.5.23)"
description: "SSH·SFTP·포트 포워딩·VNC/RDP·AI·MCP를 한 창에 담은 Go 네이티브 SSH 클라이언트 Motty. 웹뷰 없는 Viva GPU 렌더링과 Docker 브라우저 빌드, Termius·MobaXterm·Tabby 비교, 보안 주의점까지 정리합니다."
date: 2027-01-01 13:15:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "Motty", "SSH클라이언트", "Go", "MCP", "데스크톱앱"]
image:
  path: /images/motty-2027-01-01.png
  alt: "t8y2/motty 대표 이미지 — 크림색 배경의 파스텔 톤 아이소메트릭 일러스트. 한가운데 고양이 귀가 달린 흰 로봇이 의자에 앉아 터미널·파일 목록·작은 원격 화면이 나뉜 커다란 앱 창을 쓰고 있고, 왼쪽 서버 타워에는 열쇠 구멍과 방패가 빛나며 굵은 파이프와 화살표가 지구본과 앱 창을 오갑니다. 오른쪽에는 웃는 AI 말풍선과 로봇 팔에 꽂힌 플러그·소켓, 자물쇠와 열쇠, 체크리스트 클립보드가 놓여 있고 점선과 반짝임·잎사귀가 배경을 채웁니다(텍스트·로고 없음)"
permalink: /t8y2-motty-go-ssh-mcp-client/
---

SSH 클라이언트는 터미널 하나로 끝나지 않습니다. 파일을 옮기려면 SFTP 창을 따로 열고, 터널을 세우려면 명령줄로 돌아가고, 서버 화면을 보려면 VNC·RDP 뷰어를 또 띄웁니다. 최근에는 여기에 하나가 더 붙었습니다 — 터미널을 읽고 명령까지 대신 치는 **AI 어시스턴트**와, 외부 에이전트가 그 터미널을 쓰게 해 주는 **MCP 서버**입니다. [t8y2/motty](https://github.com/t8y2/motty)(이하 Motty)는 이 조각들을 **창 하나**에 모은 데스크톱 SSH 클라이언트입니다. 저장소 한 줄 소개는 이렇습니다 — **"SSH, SFTP, port forwarding, VNC/RDP, AI assistant and MCP in one native window — Go desktop app on Viva, no webview. Also runs in a browser via Docker."**

README의 첫 문장은 더 담백합니다. **"Motty is a desktop SSH client. The terminal, the SFTP panel, port forwards, remote desktops and an AI assistant share one window, so a session does not need a second app for files or a browser tab for a screen."** 그리고 같은 문장 뒤에 브라우저 빌드가 붙습니다 — **"A browser build also runs from a Docker image, for a NAS, a headless server or any machine where you would rather not install a desktop app."** Electron도, 내장 브라우저(웹뷰)도, 자바스크립트 UI 레이어도 없이 [Viva](https://github.com/vivaui/viva)라는 Go GPU 네이티브 UI 프레임워크 위에 직접 그린다는 점이 이 프로젝트의 가장 큰 특징입니다.

저장소는 **2026-10-22 18:56 KST**에 만들어졌고, 이 글을 쓰는 **2027-01-01 13:15 KST** 기준 별(★) **6,509개** · 포크 **601개** · 주 언어 **Go** · 라이선스 **Apache-2.0** · 최신 릴리스 **`v0.5.23`** 입니다. 만든 지 **71일** 된 저장소가 릴리스 **155개**를 냈고, 이슈가 **3,111건** 쌓였습니다. 이 글에서는 GitHub API로 메타데이터·이슈·PR·릴리스·기여자·커밋을 조회하고, README·`docs/`·`website/content/docs/` 문서와 소스 트리, 그리고 **v0.5.23 리눅스 바이너리와 Docker 이미지 매니페스트**를 직접 내려받아 확인한 내용을 정리합니다.

> **이미지 안내**: 맨 위 대표 이미지는 이 글을 위해 새로 만든 AI 개념 일러스트(1344×756, 텍스트·로고 없음)입니다. 실제 앱 화면이나 공식 로고가 아닙니다. 공식 사이트는 [motty.page](https://motty.page/)에서, 실제 스크린샷은 저장소 `assets/readme-*.png`와 README에서 볼 수 있습니다.

> **검증 범위 안내**: 2027-01-01 13:10~13:25 KST에 GitHub API(`repos/t8y2/motty`, releases, tags, languages, contributors, commits, branches, security-advisories, 이슈·PR Search API, `vivaui/viva`), Docker Hub·GHCR 레지스트리 API, `motty.page`, `formulae.brew.sh`를 조회했고, 릴리스 `v0.5.23`의 `motty-0.5.23-linux-amd64.tar.gz`(31,137,256 B)를 내려받아 SHA-256을 대조하고 안의 바이너리를 검사했습니다. **GUI 세션·Vulkan·GTK 3이 없는 작업 환경이라 앱 창을 띄우거나 SSH·SFTP·VNC·MCP를 실제로 연결해 보지는 못했고, Docker 이미지도 pull·실행하지 않았습니다.** 그래서 기능 설명·명령·옵션은 저장소 문서와 소스, 바이너리 메타데이터 기준이며, "직접 확인한 것"과 "문서로만 확인한 것"을 본문에서 구분했습니다. 수치는 모두 조회 시점 스냅샷입니다.

## 3줄 핵심 요약

- **SSH 클라이언트의 빈칸을 한 창으로 메운 Go 네이티브 데스크톱 앱**: ★ **6,509** · 포크 **601** · 구독자 **12** · `open_issues_count` **677** = **열린 이슈 591 + 열린 PR 86** · 라이선스 **Apache-2.0** · 최신 **`v0.5.23`**(2027-01-01 01:59 KST) · 주 언어 **Go 약 97.5%** · 리눅스 바이너리 약 **80.1 MiB**(압축 아카이브 29.7 MiB). 터미널, SFTP/SCP 파일 패널, 포트 포워딩 5종, VNC·RDP·SPICE 원격 데스크톱, AI 어시스턴트(Ask/Agent), MCP 서버가 한 창에서 같은 세션을 공유합니다.
- **UI는 Electron·웹뷰 없이 Viva가 Metal·Direct3D·Vulkan으로 직접 그린다**: Motty는 SSH·인증·SFTP·터미널 에뮬레이션·포워딩·원격 데스크톱 프로토콜·저장·제품 흐름을 소유하고, Viva(`vivaui/viva`, ★ 850, Apache-2.0)는 창·입력·텍스트/IME·포커스·레이아웃·컴포넌트·렌더링을 맡습니다. Viva는 저장소에 vendoring하지 않고 `../viva`로 나란히 체크아웃해 빌드합니다(Go 1.26+, macOS Metal/Xcode CLT, Windows 10/11, Linux X11/Wayland+GTK 3). 같은 앱이 `t8y2/motty-web` Docker 이미지(포트 8090)로 브라우저에서도 돕니다.
- **AI와 MCP는 강력한 만큼 기본값과 경계가 분명하다**: AI 프로바이더는 OpenAI 호환 엔드포인트·Anthropic, 그리고 이미 설치된 **로컬 CLI 9종**(Claude Code, Codex, OpenCode, Pi, Qoder, CodeBuddy, Antigravity, Kiro, OMP)을 지원합니다. 명령은 Low/Medium/High/Critical 4단계로 분류해 Low만 자동 실행하고 나머지는 **승인 게이트**를 거치며, 터미널 텍스트는 모델로 가기 전에 비밀을 마스킹합니다. MCP 서버는 **기본 꺼짐 · 루프백 전용 · 베어러 토큰**이고, 호스트별로 에이전트에 개방해야 보이며, 접근 수준은 Observe·Ask·Allow all 3단계입니다. README는 **"승인 게이트는 안전 제어이지 샌드박스가 아니다"** 라고 못 박습니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [t8y2/motty](https://github.com/t8y2/motty) · 기본 브랜치 `main` · **2026-10-22 18:56 KST** 생성 · 소유자 [t8y2](https://github.com/t8y2)(China, 팔로워 1,640) · 첫 커밋 `bb648fa`("feat: init t8y2", 2026-10-22 18:23 KST) · 홈페이지 [motty.page](https://motty.page/)(HTTP 200) · GitHub 주제 **16개**(`ssh`·`ssh-client`·`sftp`·`port-forwarding`·`vnc`·`rdp`·`terminal`·`web-terminal`·`ai-assistant`·`docker`·`golang`·`viva`·`homelab`·`nas`·`self-hosted`·`native`) · 저장소 크기 **66,993 KB**(약 65.4 MiB) · Wiki·Discussions 없음 |
| 별 · 포크 · 이슈 | ★ **6,509** · 포크 **601** · 구독자 **12** · `open_issues_count` **677** = **열린 이슈 591 + 열린 PR 86** · 이슈 누적 **3,111**(닫힘 2,520) · PR 누적 **1,601**(닫힘 1,515) · 공개 보안 권고 **0건** — 2027-01-01 13:15 KST GitHub API·Search API 조회 |
| 릴리스 · 커밋 | 릴리스 **155개** · 태그 **155개** · 프리릴리스 0개 · 첫 릴리스 **`v0.1.0` 2026-10-26 12:26 KST** · 최신 **`v0.5.23` 2027-01-01 01:59:49 KST** · `main` 커밋 **3,546개** · 브랜치 **4개**(`main`, `ci/pr-476`, `feat/adb-scrcpy-2255`, `feat/landing-showcase`) · 최신 커밋 `1fa71f8`("feat(sync): make kept backup versions configurable", 2027-01-01 11:59 KST) · `pushed_at` 2027-01-01 12:00 KST · 릴리스 자산 누적 **2,755개**(릴리스당 22개) · 전체 자산 다운로드 **119,271회** · 최신 릴리스 자산 다운로드 **687회** |
| 기여자 | REST 기여자 **186명** · `t8y2` **2,120** · `DeanCen` 294 · `Ezreal-byte` 112 · `ken0912` 72 · `docooler` 71 · `caichangqing1120` 66 · `onenewcode` 53 · `furina1365` 50 · `xiaou61` 49 — 상위 100명의 기여 합계 3,436. 외부 PR 환영(큰 변경은 이슈 먼저), 이슈에 `/claim`·`/unclaim`·`/close` 명령을 다는 봇 운영 |
| 언어 · 라이선스 | **Go 31,278,172 B(약 97.5%)** · MDX 247,682 B(0.77%) · TypeScript 166,905 B(0.52%) · Shell 162,614 B(0.51%) · Python 125,631 B(0.39%) · JavaScript·PowerShell·CSS·Makefile·HTML·Dockerfile·C 소계, 합계 약 **30.6 MiB** · **Apache-2.0**(`LICENSE` 11,358 B) · **Motty 이름과 로고는 Apache-2.0 라이선스 대상 아님** · RDP 코어는 `gopher-rdp`의 MIT 라이선스 포크(`internal/rdpcore`) · Viva는 별도 프로젝트(Apache-2.0)로 저장소에 미포함 |
| 배포 패키지 | macOS arm64·amd64 `.dmg`·`.zip` · Windows amd64·arm64 설치 `.exe`·포터블 `.zip` · Linux amd64·arm64 `.deb`·`.rpm`·`.tar.gz`·`.AppImage`(+ AUR용 `PKGBUILD`·`SRCINFO`) · Docker `linux/amd64`·`linux/arm64` 브라우저 빌드 · Homebrew cask `motty` · Scoop `t8y2/motty` · 릴리스마다 `SHA256SUMS`와 패키지별 **minisign** 서명 `SIGNATURES` |
| 컨테이너 이미지 | Docker Hub [`t8y2/motty-web`](https://hub.docker.com/r/t8y2/motty-web) 태그 **38개**(`latest`, `0.5.23`…) · 누적 pull **5,589** · 2026-12-17 등록 · GitHub Container Registry `ghcr.io/t8y2/motty`(태그 38개, `0.4.87`~`0.5.23`) · `v0.5.23` amd64 이미지 압축 **132.5 MB**(레이어 4개) |
| 요구 사양 | 데스크톱: macOS(Metal·Xcode CLT) / Windows 10·11 / Linux X11·Wayland + GTK 3 + Vulkan(`libvulkan.so.1`)·`libxcb`·`libcairo` · 빌드: **Go 1.26+**와 `../viva` 체크아웃 · Docker: amd64·arm64, 포트 8090, `/data` 볼륨, uid 1000 |
| UI · 문서 언어 | 앱 UI: 영어·중국어(간체·번체)·러시아어(`internal/i18n`의 `english.go`·`chinese.go`·`traditional.go`·`russian.go`) — **한국어 UI 없음** · README: 영어·중국어·일본어·러시아어 · 문서 사이트: 영어·중국어 · **릴리스 노트는 중국어로 작성** |
| 커뮤니티 | QQ 그룹 `1131573299` · 위챗 그룹 · [Discord](https://discord.gg/6s5tn9H4p2) · linux.do · 이슈 라벨 `bug`·`enhancement`·`good first issue`·`help wanted`·`needs-decision`·`qq-feedback` 등 · 보안 신고는 GitHub 비공개 취약점 신고 |

> **숫자 이야기 1 — 71일 만에 별 6,509개, 릴리스 155개**: 저장소는 2026-10-22에 만들어졌고 첫 릴리스 `v0.1.0`은 나흘 뒤인 10-26, 최신 `v0.5.23`은 2027-01-01 01:59 KST입니다. 첫 릴리스부터 67일 동안 **155개** 릴리스가 나왔으니 **하루 평균 2.3개**꼴이고, 브랜치 번호는 `0.1.x`에서 `0.5.23`까지 올라왔습니다. 릴리스마다 22개 자산(양 플랫폼 설치본·아카이브·체크섬·서명)이 붙어 누적 자산이 2,755개, 전체 다운로드가 **119,271회**입니다. 별 6,509개를 71일로 나누면 하루 약 92개입니다.

> **숫자 이야기 2 — `open_issues_count` 677은 이슈 591 + PR 86이다**: GitHub은 PR도 이슈로 셉니다. 나눠 세면 **열린 이슈 591개·열린 PR 86개**입니다. 누적 이슈 3,111건 중 2,520건, 누적 PR 1,601건 중 1,515건이 이미 닫혀 처리 속도가 매우 빠른 편입니다. 최근 열린 이슈 제목만 봐도 사용자층이 중국어권에 집중돼 있습니다(예: 터미널 자동완성·편집기 인코딩·원격 제어 도구와의 호환·ADB 리소스 모니터 요청). 저장소는 만들어진 지 2달 남짓이지만 이슈 트래픽은 이미 성숙한 데스크톱 앱 수준입니다.

> **숫자 이야기 3 — 코드의 97.5%가 Go, 나머지는 문서 사이트와 스크립트**: Go 31.3 MB에 MDX(문서) 0.25 MB, TypeScript 0.17 MB, Shell·Python·PowerShell 등이 얹힙니다. TypeScript는 통계·문서 사이트 쪽이고, 데스크톱 앱 화면에는 자바스크립트가 들어가지 않습니다. 내부 패키지는 `internal/workbench`(상태·화면·페인팅·입력)가 가장 크고, `internal/completion`·`internal/localshell`·`internal/rdpcore`(RDP)·`internal/ai`(어시스턴트·도구·위험 게이트·MCP)·`internal/i18n`·`internal/term`·`internal/sftpclient`·`internal/sshconn`·`internal/spice`가 뒤를 잇습니다.

> **숫자 이야기 4 — 기여자 186명이지만 소유자가 절반 이상의 커밋을 쓴다**: REST 기여자 목록은 186명이고, 1위 `t8y2`의 기여도가 2,120으로 2위 `DeanCen`(294)의 7배가 넘습니다. 상위 100명의 기여 합계가 3,436인데 전체 `main` 커밋이 3,546개이므로, 소유자 1인이 중심이 되고 커뮤니티가 버그 수정·기능 추가로 붙는 구조입니다. 이슈에 `/claim` 명령으로 작업을 선점하고 PR이 합쳐지면 `/close`로 닫는 봇 운영도 README에 적혀 있습니다.

> **숫자 이야기 5 — 릴리스 노트는 중국어, UI는 4개 언어**: README는 영어·중국어·일본어·러시아어 4개 언어로 있지만, 앱 UI 번역 파일은 영어·중국어(간체·번체)·러시아어 4종이고 일본어·한국어 UI는 없습니다. 최근 릴리스(`v0.5.19`~`v0.5.23`) 노트도 모두 중국어(`## 新功能`·`## 改进`·`## 修复`)로 올라옵니다. 한국어 사용자는 UI를 영어로 두고 쓰게 됩니다.

## 프로젝트 소개 — "터미널·파일·터널·화면·AI를 한 창에"

Motty가 겨냥하는 불편은 README의 "Why Motty?" 절에 네 카드로 정리돼 있습니다.

- **호스트가 정리된다**: 그룹·태그·색·아이콘. OpenSSH config, PuTTY, MobaXterm을 포함한 여러 클라이언트에서 가져올 수 있고, 비밀번호는 **AES-256-GCM 볼트**에 들어가며 볼트 키는 시스템 비밀 저장소에 둡니다.
- **세션을 지켜볼 수 있다**: 페인을 나누고 셸 옆에서 호스트의 CPU·메모리·디스크·네트워크를 읽습니다.
- **화면도 필요할 때 본다**: VNC와 RDP로 연결하고, 서버가 루프백에만 열려 있으면 SSH 호스트를 거쳐 붙습니다. 문서에는 **SPICE**(QEMU/KVM) 클라이언트도 세 번째 원격 데스크톱 백엔드로 적혀 있습니다.
- **터널이 눈에 보인다**: 로컬·리모트·SOCKS5·HTTP CONNECT·리모트 SOCKS5 규칙은 기본적으로 루프백에만 바인딩되고, 저장되며, 내가 시작할 때만 열립니다. 터널은 그 터널을 가진 SSH 탭과 함께 멈춥니다.

여기에 README가 강조하는 태도가 네 가지 더 있습니다. **키보드 우선**(탭·분할·SFTP·포워딩·어시스턴트가 명령 팔레트에 있고 마우스는 선택), **네트워크가 바뀌어도 터미널을 지키는 Mosh**, **한계를 숨기지 않음**(`docs/remote-desktop.md`가 VNC·RDP 구현이 하지 않는 일을 나열하고, 릴리스 노트는 실제 하드웨어에서 테스트한 플랫폼을 밝힌다고 적습니다), 그리고 **분석(analytics) 없음**입니다. 기본 상태에서는 데스크톱 앱이 5초 뒤 한 번, 이후 한 시간마다 `dl.motty.page`에 업데이트를 확인하고, **Settings → About → Check automatically**를 끄면 이 확인도 멈춥니다.

만든 사람은 GitHub `t8y2`(중국)이고, 그가 공개한 Go GPU 네이티브 UI 프레임워크 Viva(`vivaui/viva`, ★ 850 · 포크 120 · Apache-2.0, `vivaui.dev`)가 이 앱의 화면을 그립니다. 두 저장소는 같은 날(2026-10-22) 만들어졌습니다. README에는 협찬사(Infistar AI 게이트웨이) 링크가 한 자리 붙어 있습니다.

## 어떻게 동작하나 — 기능 지도

Motty는 동작을 **프로토콜 백엔드 + 워크벤치(화면)** 로 나눈 구조입니다. 공개 문서와 저장소 소스를 따라가며 정리하면 아래와 같습니다.

### 1) 터미널 — PTY 위의 실제 셸

- 실제 PTY 세션, 256색·트루컬러, 대체 화면, 스크롤백 **5,000줄**, 폭 넓은 문자·결합 문자, 마우스 리포트, 입력기(IME), pty를 따르는 창 리사이즈.
- 동기화 갱신(**DECSET 2026**)으로 전체 화면 다시 그리기를 원자적으로 처리하고, kitty 키보드 프로토콜(누름·뗌·모호하지 않은 Escape/Alt), Windows 로컬 셸의 `win32-input-mode`를 지원합니다. 고정폭 격자 안에서 폰트 합자(ligature)를 조판합니다.
- 탭은 순서 변경·가로/세로 분할·창 간 이동·재연결 없는 복원이 됩니다. 세로 탭 목록(그룹핑 옵션), 툴바 아이콘 도킹, **200종 넘는 색 구성표**, 키워드 하이라이트, 인라인 명령 제안, 선택 영역에서 다시 붙여넣기(스니펫), 분할 탭 입력 방송(브로드캐스트), 세션 기록을 파일로 남기기, Kitty/iTerm2/SIXEL 이미지 표시, OSC 8 링크, 출력 트리거(특정 문자열에 알림·제목·로컬 명령 실행)를 지원합니다.
- **Mosh** 호스트는 같은 SSH 설정(키·비밀번호·OTP·호스트 키·프록시·점프)으로 부트스트랩한 뒤 UDP로 터미널을 옮겨, Wi-Fi·핫스팟·VPN이 바뀌어도 세션을 유지하고 느린 링크에서 입력을 먼저 그립니다. 대신 Mosh 세션에서는 **파일 패널·포트 포워딩·원격 모니터·서버에서 실행하는 어시스턴트 명령·X11/ssh-agent 포워딩이 빠집니다**(`docs/mosh.md`).
- 로컬 셸(macOS·Linux pty, Windows ConPTY)에서 PowerShell·CMD·Git Bash·설치된 WSL 배포판을 탭마다 골라 씁니다. WSL 배포판은 `\\wsl.localhost` 공유를 통해 파일 패널이 셸의 폴더를 따라가고 리소스 모니터가 배포판 자체를 샘플링합니다. `motty --dir "my project"`처럼 폴더에서 바로 로컬 터미널을 여는 실행 옵션도 있습니다.

### 2) 호스트와 인증 — 자격 증명을 보내기 전에 호스트 키부터

- 호스트 키는 자격 증명을 보내기 **전에** Motty 자체 `known_hosts`로 검증합니다.
- 인증: ssh-agent 키, 아이덴티티 파일, OpenSSH 사용자 인증서(`-cert.pub` 짝 자동 인식, CA가 `@cert-authority`로 등록돼 있으면 프롬프트 없이 연결), PuTTY `.ppk`(v2·v3, Argon2id 포함), 비밀번호, 키보드 인터랙티브. PAM 스택이 비밀번호와 OTP를 함께 묻는 여러 질문 라운드는 질문마다 필드를 가진 한 대화상자로 보여 줍니다.
- **하드웨어 보안 키**(`sk-ssh-ed25519`, `sk-ecdsa-sha2-nistp256`)는 OpenSSH의 `ssh-agent`와 `ssh-sk-helper`를 통해 인증합니다. CTAP을 직접 다루지는 않고, 연결마다 짧게 사는 에이전트를 띄워 PIN·패스프레이즈 프롬프트를 창 안 대화상자로 띄웁니다(`docs/security-keys.md`). OpenSSH 도구에 FIDO 지원이 있어야 합니다.
- 호스트 가져오기: README가 나열한 형식만 세면 **OpenSSH config, PuTTY, Xshell, Xftp, MobaXterm, WindTerm, Electerm, Netcatty, SecureCRT, FinalShell, Xterminal, XPipe, Tabby, WinSCP, Remote Desktop Manager, UniTerm, mRemoteNG 17종**이고, 최신 릴리스 노트에는 FileZilla 최근 연결 가져오기가 추가됐습니다. Electerm·Netcatty는 읽을 수 있는 SSH 비밀번호를 **명시 동의**가 있을 때만 저장하고, SecureCRT·FinalShell·Xterminal·XPipe·mRemoteNG는 비밀번호가 암호화돼 있어 **연결 정보만** 가져옵니다. UniTerm의 암호화 내보내기는 내보내기 비밀번호로 로그인 비밀번호를 풀 수 있습니다.
- TOTP/HOTP 시드도 볼트에 넣어 자동 입력할 수 있고, 호스트별로 로컬 ssh-agent 전달(기본 꺼짐)을 켤 수 있습니다.
- OpenSSH config 가져오기·동기화는 호스트별 `ServerAliveInterval`·`ServerAliveCountMax`·`IdentitiesOnly`·지정 아이덴티티 파일을 보존합니다. 자동 인증 호스트는 고급 설정에서 같은 제한을 걸어, 큰 에이전트 키 집합이 서버 인증 예산을 다 써 버리기 전에 로컬 키를 먼저 시도하게 할 수 있습니다.

### 3) 파일 — SFTP·SCP·내장 편집기

- SFTP 탐색(다중 선택, 재귀 업로드·다운로드, 로컬↔서버 복사·붙여넣기, 크기 제한이 있는 전송 큐, 재개, 취소/재시도, 이름 변경, 삭제, 권한, 북마크).
- 파일 교체는 부분 복사로 스테이징하고, 이어붙인 앞부분을 검증한 뒤 **완전히 동기화된 복사가 끝난 뒤에만 원자적으로 이름을 바꿉니다**. 실패하면 이전 파일이 그대로 남습니다.
- 내장 편집기는 UTF-8 파일을 **최대 1 MiB**까지 열고, 스테이징 전후로 원격 파일을 해시해 확인하며 권한을 보존합니다. 줄 번호·구문 색·괄호 매칭·자동 들여쓰기·블록 들여쓰기·주석 토글·줄 이동/복제/삭제·찾기/바꾸기(정규식 포함)·줄 이동을 지원합니다.
- **sudo 토글**: SSH 계정으로 읽을 수는 있지만 바꿀 수 없는 파일(예: root 소유 설정)을 위해 원격 패널 제목 옆의 sudo를 켜면, 그 파일 브라우저와 전송·열린 문서가 권한 있는 SFTP 서버로 바뀝니다. 비밀번호는 연결 동안만 들고 저장하지 않으며, 기본은 꺼짐이고 터미널을 승격하지는 않습니다. 원격에 `sudo`와 OpenSSH `sftp-server`가 있어야 하고 Windows 서버·SCP 전용 서버는 쓸 수 없습니다.
- SFTP가 없는 서버는 내장 SCP로 대체하고, ZMODEM/XMODEM/YMODEM/trzsz 전송도 지원합니다(원격에 `rz`·`sz` 필요). 폴더 패널은 Bash·Zsh에서 SSH 터미널의 현재 폴더를 따라가고, 원격 폴더를 VS Code나 Zed의 URL 스킴으로 넘겨 열 수도 있습니다(점프 호스트를 Motty만 아는 경우는 거부).

### 4) 포워딩과 점프 체인

- 규칙 종류: **로컬, 리모트, SOCKS5, HTTP CONNECT, 리모트 SOCKS5**. 모두 기본적으로 루프백에만 바인딩되고, 저장되며, 명시적으로 시작해야 합니다. 리모트 SOCKS5는 서버에서 듣고 목적지 선택은 이 컴퓨터에서 합니다. 터널은 소유한 SSH 탭과 함께 멈춥니다.
- 점프 경로는 홉마다 호스트 키 검증과 인증을 독립적으로 합니다. 전역 아웃바운드 SOCKS5/HTTP 프록시, 호스트별 상속/직접/자체 프록시, `cloudflared access ssh` 같은 `ProxyCommand`까지 지원합니다.
- X11 포워딩은 세션마다 가짜 쿠키를 검증한 뒤 로컬 Xauthority 쿠키로 바꿔 치환합니다.

### 5) 원격 데스크톱 — VNC·RDP·SPICE

- **VNC**: RFB 3.3/3.7/3.8(RealVNC 5.0 배너 포함), None·VNC Authentication·RealVNC RA2 시스템 계정 로그인, Raw/CopyRect/RRE/Hextile/ZRLE, 데스크톱 리사이즈, 포인터·키보드·텍스트 클립보드.
- **RDP**: TLS(NLA 선호), 서버 인증서는 **명시적 신뢰 결정 뒤에 핀**, 원격으로 파일 복사(붙여넣기 또는 화면에 끌어놓기). RDP 코어는 MIT 라이선스 `gopher-rdp` 포크입니다.
- **SPICE**: QEMU/KVM용 순수 Go 클라이언트로 QXL 디스플레이 채널, QUIC/LZ/GLZ/LZ4/JPEG 디코딩, 스캔코드 입력, 커서 모양, 티켓 비밀번호 프롬프트, 명시적 TLS, 게스트 `spice-vdagent`를 통한 클립보드·리사이즈를 다룹니다(`docs/remote-desktop.md`).
- VNC와 RDP는 서버가 루프백에만 열려 있을 때 SSH 호스트를 경유해 붙을 수 있습니다. `docs/remote-desktop.md`가 각 구현의 정확한 한계를 나열하고, 문서는 이렇게 경고합니다 — **"VNC Authentication and Telnet are not secure on their own; use SSH to carry them."**

### 6) AI 어시스턴트 — Ask와 Agent, 그리고 위험 게이트

**Ask**는 화면에 보이는 터미널을 문맥으로 질문에 답하고, **Agent**는 그 터미널에서 명령을 실행하고, SFTP로 파일을 읽고 바꾸며, 저장된 호스트와 그룹을 읽고 관리(생성·수정·삭제)할 수 있습니다. 호스트 편집은 무엇이 바뀌는지 보여 주고 승인을 먼저 요청하며, 비밀번호·키 같은 비밀은 도구 인자로 받거나 저장하지 않습니다. Ask 모드에서 요청이 도구를 필요로 하면 어시스턴트가 Agent 전환을 요청하고, 승인하면 Agent 모드로 재시도하고 그 선택을 기억합니다.

모든 명령은 실행 전에 네 단계로 분류됩니다.

| 단계 | 뜻 |
| :--- | :--- |
| Low | 부작용 없는 읽기 전용 검사 |
| Medium | 파일·설정 변경, 효과가 제한적 |
| High | 데이터 삭제, 권한·권한 상승 변경, 서비스 중지, 보이지 않는 코드 실행 등 되돌리기 어려운 일 |
| Critical | 기계·데이터·원격 접근을 파괴할 수 있는 일 |

Low는 그냥 실행되고 나머지는 승인을 먼저 받습니다. 문서는 경고 상자에 이렇게 적습니다 — **"승인 게이트는 안전 제어이지 샌드박스가 아니다. 잘못된 명령이 용서되지 않는 호스트에는 에이전트를 겨누지 마세요."** 어시스턴트가 실행한 명령은 터미널 왼쪽 여백에 강조 표시로 실제 명령만 보이고, Motty는 캡처용 래퍼와 마커를 화면과 자체 명령 기록에서 숨깁니다(원격 셸의 기록은 Motty 밖입니다).

- **프로바이더**: OpenAI 호환 엔드포인트와 Anthropic을 HTTP로 지원하고, 이미 설치된 로컬 CLI 9종을 고를 수 있습니다 — Claude Code, Codex, OpenCode, Pi, Qoder, CodeBuddy, Antigravity, Kiro, OMP(oh-my-pi). CLI 프로바이더는 Motty에 엔드포인트·API 키가 필요 없고 CLI가 자기 자격 증명을 유지합니다. Motty는 CLI 자격 증명을 볼트로 가져오지도, CLI 설정을 바꾸지도 않습니다.
- **CLI 격리**: AI 요청마다 사설 작업 디렉터리와 그 창·모드에 한정된 짧은 MCP 엔드포인트를 씁니다. CLI의 셸/파일/브라우저/서브에이전트 실행 채널은 꺼 두고, 터미널·SFTP 작업은 Motty의 승인 게이트로 보냅니다. 격리 제어를 지원하지 않는 CLI는 약한 대체 경로 대신 명확히 실패합니다. 다만 문서는 **"설치된 CLI 실행 파일은 Motty가 샌드박싱하는 적대적 프로그램이 아니라 신뢰하는 소프트웨어"** 라고 적습니다.
- **비밀 마스킹**: 터미널 텍스트가 모델에 닿기 전에 키 파일·할당문·URL 내장 자격 증명·잘 알려진 토큰 형식을 가립니다(기본 켜짐). 프로바이더 키는 볼트에 있습니다.
- **웹 조회**(네이티브 데스크톱 Agent 모드만): 공개 정보를 묻으면 Bing 검색이나 HTTPS 페이지 읽기를 합니다. 요청 하나의 첫 웹 호출만 검색어·URL을 승인받고, 같은 요청의 뒤 호출은 묻지 않으며 다음 요청에 다시 묻습니다. SSH 호스트에 인터넷이 필요 없고, 브라우저 빌드에서는 쓸 수 없으며 외부 MCP에 노출되지도 않습니다.
- 그 밖에 연결 수 제한(질문당 **1~64**, 기본 7), 사용자 지시(최대 256자), 첨부(텍스트 파일 1·4·8 MiB, 이미지, Office 텍스트 추출 — 바이너리 전송 아님), SFTP 업로드 버튼(승인 후 스트리밍, 기존 파일 덮어쓰지 않음)이 있습니다.

### 7) MCP 서버 — 외부 에이전트에게 열어 주는 터미널

Motty는 **MCP 클라이언트(소비자)** 이자 **MCP 서버(공급자)** 입니다. 서버는 데스크톱에서 두 가지 전송을 지원합니다.

- **데스크톱 HTTP MCP**: **기본 꺼짐**. 켜면 **루프백 전용**으로 듣고 **베어러 토큰**을 요구합니다. 포트를 비우면 자동 선택이고 `17890`을 먼저 시도한 뒤 빈 포트로 넘어가며, 한 번 잡은 포트를 기억합니다. 예: `http://127.0.0.1:17890/mcp`. 클라이언트 설정은 Settings → MCP에서 복사합니다.
- **stdio `motty mcp-serve`**: 창도 포트도 필요 없습니다. 에이전트가 자식 프로세스로 띄우고, Motty 창이 닫혀 있어도 에이전트에 개방한 호스트에서 동작합니다. 예: `claude mcp add motty-hosts -- /path/to/motty mcp-serve`. `--host`로 이 클라이언트가 볼 호스트를 정확히 하나씩 지정하고, `--access`(`observe`·`ask`·`allow-all`)와 `--allow-tool`로 상한을 겁니다.
- **브라우저(Docker) 빌드의 MCP**: Settings → MCP에서 공유할 SSH 호스트를 고르고 켜면, 페이지와 같은 출처의 `/mcp`에 Streamable HTTP로 서비스합니다. 인증은 **별도 베어러 토큰**이며 브라우저 비밀번호·세션 쿠키·`MOTTY_TOKEN`·데스크톱 토큰으로는 MCP에 접근할 수 없습니다. 승인 요청은 가장 최근에 로그인한 페이지로 가고, 페이지가 없거나 끊기거나 2분이 지나면 거절됩니다. 브라우저를 닫아도 서비스는 계속 돌고 권한·설정은 `/data`에 남습니다.

접근 수준은 세 단계입니다.

| 수준 | 클라이언트가 할 수 있는 일 |
| :--- | :--- |
| Observe | 읽기 전용 |
| Ask | Low 위험은 자동 실행, 나머지는 Motty AI 패널에서 승인(Critical은 직접 입력 확인) |
| Allow all | 승인 없이 명령 실행, 파일 읽기·변경·삭제, Critical 작업까지 수행 |

문서 표에 이름이 오르는 툴만 **39개**이고, 전송(데스크톱 HTTP·stdio·브라우저 릴레이)과 접근 수준에 따라 노출이 달라집니다. 성격별로 묶으면 이렇습니다.

- **세션·터미널**: `list_sessions`, `terminal_read`, `terminal_exec`, `terminal_exec_many`, `terminal_send`, 장시간 작업용 `terminal_start`/`terminal_poll`/`terminal_stop`, 긴 출력 페이징 `tool_output_read`. 데스크톱 HTTP에는 `terminal_open`, `terminal_duplicate`, `session_reconnect`, `session_close`가 더해집니다.
- **호스트 개방**: `list_hosts`(그룹 표시·필터), README 기준 `host_update`(승인된 SSH 프로파일 라벨·로그인 변경). stdio에는 `host_resources`, `host_activity`와 전체 접근 시 지속 셸·sudo용 `terminal_shell_open`·`terminal_shell_send`·`terminal_sudo_exec`가 있습니다.
- **파일**: `sftp_list`, `sftp_read`, `sftp_write`, `sftp_remove`, `sftp_upload`, `sftp_download`, `transfer_status`, `rzsz_upload`, `rzsz_download`. 데스크톱 HTTP 전송은 설정한 **로컬 전송 폴더** 안에서만, 기호 링크 성분 없이, 한 번에 파일 하나만 옮깁니다.
- **포워딩·프록시**: `forward_list`, `forward_create`, `forward_update`, `forward_remove`, `forward_start`, `forward_stop`, `local_proxy_status`, `local_proxy_start`, `local_proxy_stop`, `local_proxy_test`.
- **원격 화면·장치 콘솔**: `desktop_screenshot`, `desktop_act`(RDP·VNC 화면 캡처와 마우스·키보드 입력), `serial_close`, `serial_reopen`.
- **노트**: `note_query`(Observe부터), `note_edit`(Allow all만).

안전 장치로 **호스트별 개방**이 있습니다. 호스트 고급 설정의 **Allow MCP agents to connect to this host**를 켜기 전에는 어떤 MCP 서버도 그 호스트에 붙지 못하고, 이 선택은 이 컴퓨터에만 저장되어 다른 기기에서 동기화된 호스트는 닫힌 채로 시작합니다. **명령 차단 목록**(Go 정규식 한 줄씩)을 저장하면 `terminal_send`·`terminal_shell_open`·`terminal_shell_send`가 비활성화되고 기존 MCP 지속 셸이 닫힙니다. 최근 호출(호스트·툴·명령 또는 경로·결과)은 **30일** 동안 Settings → MCP에 남고 출력은 보관하지 않습니다. 감사 로그를 열 수 없으면 아무것도 서비스하지 않습니다.

### 8) 백업과 동기화

- 암호화된 `.mottybak` 내보내기.
- 레코드 단위 동기화: WebDAV, S3 호환 스토리지, GitHub Gist, Gitee 스니펫, Gitea·GitLab·CNB 저장소. 레코드에 하이브리드 논리 시계와 **90일 삭제 톰스톤**이 있어 여러 컴퓨터가 서로를 덮어쓰지 않고 수렴합니다. 탭·창 배치·단축키·폰트·키 경로·클라우드 자격 증명은 로컬에만 남습니다.
- 원격 WebDAV·S3·Gitea·GitLab 주소는 기본적으로 HTTPS를 요구하고, 신뢰하는 LAN의 HTTP 서비스를 쓰려면 **Allow insecure remote HTTP**를 직접 켜야 합니다(연결은 암호화되지 않고 인증 정보가 가로채질 수 있으며, 올리는 백업 파일 자체는 암호화됩니다). WebDAV 다운로드는 AList/OpenList의 302 리디렉션을 최대 5번 따르되, 다른 출처에는 자격 증명·쿠키·리퍼러를 보내지 않고 HTTPS에서 HTTP로 내려가지 않습니다.

### 9) 브라우저 빌드(Docker)

`t8y2/motty-web` 이미지는 페이지와 SSH·SFTP·포트 포워드·원격 데스크톱·AI 어시스턴트 서비스를 한 컨테이너에서 돌리고 **8090 포트**로 페이지를 엽니다. 모든 데이터는 `/data` 볼륨에 있고(설정, known hosts, 저장된 비밀번호와 볼트 키, RDP·VNC 인증서 핀, 명령 기록, 세션 로그, 어시스턴트 데이터), 이미지는 uid **1000**으로 실행됩니다. 데스크톱 전용 기능(로컬 파일 목록, 연결된 Markdown 노트, OpenSSH config 동기화, 터미널 출력 로그, ZMODEM/trzsz, 배경 그림, 외부 편집기, 다른 클라이언트 세션 가져오기)은 숨겨지고, 리모트 포워드 목적지는 브라우저가 아니라 **컨테이너 네트워크**에서 접속합니다. 업데이트 확인·다운로드도 하지 않으므로 이미지를 바꿔 끼웁니다.

## 기존 SSH 클라이언트와 비교 — Termius · MobaXterm · Tabby · Motty

| 항목 | **t8y2/motty** (이 글) | Termius | MobaXterm | Tabby(구 Terminus) |
| :--- | :--- | :--- | :--- | :--- |
| 라이선스·가격 | **Apache-2.0 무료** | 독점. Starter 무료, Pro 월 $10·Team $20/좌석·Business $30/좌석(연간 결제 기준), Enterprise 별도 견적 | 독점. Home 무료(세션 12·SSH 터널 2·매크로 4·Tftp/Nfs/Cron 360초 제한), Professional **$69/49€**(사용자당) | **MIT 무료** |
| 구현 | **Go + Viva**(GPU 네이티브, 웹뷰·Electron·JS 없음) | 독점 데스크톱·모바일 앱 | 독점 Windows 앱(내장 X 서버) | **Electron/TypeScript**(README 스스로 "not lightweight") |
| 플랫폼 | macOS·Windows·Linux + **Docker 브라우저 빌드** | 데스크톱 + iOS·Android | **Windows 전용** | macOS·Windows·Linux + 웹 앱 |
| SSH·파일 | SSH, SFTP·SCP, ZMODEM/trzsz, 내장 편집기·sudo SFTP | SSH·SFTP | SSH, 자동 SFTP 브라우저, X11 포워딩·내장 X 서버 | SSH2, SFTP, Telnet, 시리얼, Zmodem |
| 터널·인증 | 로컬·리모트·SOCKS5·HTTP CONNECT·리모트 SOCKS5, 점프 경로, ProxyCommand, X11·agent 포워딩, 보안 키 | 포트 포워딩, 점프 호스트, 에이전트 포워딩, SOCKS/HTTP 프록시, 시리얼, SSH 인증서·FIDO2 | SSH 터널(Home 2개), X11 포워딩, Mosh | X11·포트 포워딩, 자동 점프 호스트, 에이전트 포워딩, 시리얼 |
| 원격 데스크톱 | **VNC·RDP·SPICE**(SSH 경유 가능) | 없음(터미널 중심) | RDP·VNC·Xdmcp | 없음(터미널·시리얼 중심) |
| AI·에이전트 | **내장 AI 어시스턴트(Ask/Agent 승인 게이트) + MCP 서버(HTTP·stdio)** | AI 자동완성(에이전트·MCP 서버 아님) | 없음 | 플러그인 생태계(공식 README 기준 에이전트·MCP 없음) |
| 동기화 | 종단 암호화 레코드 동기화(WebDAV·S3·Gist·Gitee·Gitea·GitLab·CNB) — 서비스 계정 없음 | **Pro부터 클라우드 볼트·기기 동기화** | 없음(포트블·INI) | 플러그인(Gist·Gitee 설정 동기화 등) |
| 규모(조회 시점) | ★ **6,509** · v0.5.23(2027-01-01) | 독점(별 수 없음) | 독점, v26.7(2026-12-11) | ★ 약 76,000 · v1.0.238(2026-10-07) |

세 제품의 가격·기능은 각 사 공개 페이지와 제3자 정리(2026-12~2027-01 조회) 기준이고, MobaXterm의 Home 라이선스는 회사 내 재배포·공유 설치를 금지하며 회사 사용은 Professional을 요구합니다. 이 표에서 Motty가 돋보이는 칸은 **원격 데스크톱과 AI·MCP의 통합, 그리고 종단 암호화 동기화가 무료 오픈소스라는 점**이고, 반대로 Termius·Tabby가 앞서는 칸은 **모바일 앱·생태계 성숙도·문서 번역 범위**입니다.

### Motty와 Tabby — 같은 "무료 오픈소스", 다른 뼈대

Tabby는 Electron 위의 TypeScript 앱으로 플러그인·테마 생태계와 76,000개 가까운 별을 가진 성숙한 터미널이고, VNC·RDP 같은 원격 데스크톱은 범위가 아닙니다. Motty는 **웹뷰·런타임을 아예 두지 않고** Go가 Metal·Direct3D·Vulkan으로 직접 그리며, SSH·SFTP·터미널뿐 아니라 원격 데스크톱 프로토콜과 AI·MCP까지 저장소 안에서 소유합니다. 대신 Tabby의 별·이슈 규모와 UI 번역·문서 생태계에는 한참 못 미치고, Motty는 아직 0.5.x입니다. "가볍고 통합된 원격 작업대"가 필요하면 Motty, "터미널 자체의 완성도와 플러그인"이 필요하면 Tabby가 맞습니다.

### Motty와 Termius — 무료 범위와 데이터 위치

Termius는 무료 Starter에도 SSH·SFTP·포트 포워딩·AI 자동완성이 들어가지만, **기기 간 동기화·세션 로그·스니펫 자동화는 유료 Pro($10/월, 연간 결제)** 부터이고 모바일 앱이 강점입니다. Motty는 동기화를 자체 계정 없이 **내 WebDAV·S3·Git 저장소에 종단 암호화 레코드**로 하고, AI 어시스턴트와 MCP 서버를 기본 기능에 넣습니다. 대신 Termius처럼 회사가 운영하는 클라우드·SSO·감사 기능은 없습니다.

### Motty와 MobaXterm — Windows 전용의 강자와의 차이

MobaXterm은 Windows에서 X 서버·RDP·VNC·SFTP를 한 창에 담은 오래된 강자이지만 독점이고, Home 무료판은 세션 12개·터널 2개 제한에 회사 내 배포가 금지됩니다. Motty는 크로스 플랫폼 오픈소스(Apache-2.0)이고, X 서버를 내장하지 않는 대신 SSH를 통한 VNC·RDP·SPICE와 MCP를 제공합니다.

## 이 블로그의 다른 글과 연결 — TwinDesk · DeskDive · engram 사이에서

- [#21 InukaAsith/TwinDesk](/twindesk-one-desk-every-device/)(GPL-3.0): 맥·PC·리눅스·안드로이드·아이폰을 **하나의 책상**으로 묶어 마우스·키보드·화면·파일·클립보드를 공유합니다. 같은 "원격 접속"이지만 TwinDesk는 **같은 공간의 내 기기들**을 잇고, Motty는 **SSH 서버·장비**를 한 창에서 다루는 도구입니다. 둘 다 클립보드·파일 전송을 다루지만 Motty의 초점은 서버 비밀번호·호스트 키·터널처럼 장비 권한입니다.
- [#39 lymvista/DeskDive](/lymvista-deskdive-rust-computer-use/)(MIT/Apache-2.0): 25 MiB 미만 Rust 바이너리로 데스크톱을 조종하는 **컴퓨터 유즈 에이전트**이고 stdio MCP로 코딩 에이전트에 손을 내줍니다. DeskDive가 "에이전트의 손"이라면, Motty는 "에이전트가 붙는 서버 장비의 문"입니다. 둘 다 승인 게이트(DeskDive의 Confirm, Motty의 Low 외 승인)를 두고, MCP를 에이전트에게 열어 주는 쪽입니다. DeskDive가 **내 데스크톱 화면**을 조종한다면, Motty의 `desktop_screenshot`·`desktop_act`는 **Motty가 열어 둔 RDP·VNC 세션**만 다룹니다.
- [#43 Gentleman-Programming/engram](/gentleman-programming-engram-ai-agent-memory/)(MIT): Go 단일 바이너리(SQLite FTS5 + MCP 27툴)로 에이전트에게 기억을 붙입니다. Motty도 Go이고 MCP 서버(HTTP·stdio)를 제공하지만, 모양은 **GUI 데스크톱 앱 + 별도 Viva UI 프레임워크**입니다. engram이 대화 맥락을 저장하는 데이터 계층이라면 Motty는 터미널·파일·화면을 실행하는 작업 계층이고, 대신 Motty의 메모리(노트 라이브러리)는 `note_query`·`note_edit`로만 MCP에 열립니다.
- [#3 AnythingLLM](/anything-llm-local-ai-rag-agent/)·[#23 CoplayDev/unity-mcp](/coplaydev-unity-mcp-bridge/)는 MCP를 **소비하는** 쪽, Motty는 MCP를 **공급하는** 쪽입니다. [#40 usestrix/strix](/usestrix-strix-ai-pentest/)·[#50 KeygraphHQ/shannon](/keygraphhq-shannon-ai-pentester/)([카테고리](/category/github-picks/))에서 본 침투 테스트 에이전트에게 "허가된 대상"이 코드였다면, Motty MCP에게 허가된 대상은 **내가 명시적으로 연 호스트**입니다. 설정 잘못 하나로 공격 표면이 넓어질 수 있다는 점에서는 같은 교훈을 줍니다.

## 실측 — v0.5.23 리눅스 바이너리와 Docker 이미지 가벼운 확인

GUI·Vulkan·GTK 3이 없는 환경이라 앱을 띄우지는 못했지만, 릴리스 산출물 자체는 내려받아 확인했습니다.

1. **릴리스 자산 내려받기·체크섬 대조**: `motty-0.5.23-linux-amd64.tar.gz`를 받아 크기 **31,137,256 B**를 확인하고, 릴리스의 `SHA256SUMS`와 대조했습니다. 실제 SHA-256은 `6a6c75f216e8a6aa3b2489a656494136b81c50c97903056ef7a60995a1b43a96`으로 **일치**했습니다.
2. **아카이브 구성**: `motty-0.5.23-linux-amd64/` 안에 `motty`(실행 파일), `install.sh`, `README.txt`, `motty.desktop`, `motty.mime.xml`, `motty.png` 6개가 들어 있었습니다. `README.txt`는 `./install.sh`로 `~/.local/bin`에 설치하거나 `--prefix`로 위치를 바꾸는 방법, 그리고 **"Vulkan 드라이버(`libvulkan.so.1`)와 `libxcb`, `libcairo`가 필요하다"** 는 요구 사항을 적고 있습니다.
3. **바이너리 메타데이터**: `motty`는 **ELF 64-bit LSB executable, x86-64, stripped**, 크기 **83,972,325 B(약 80.1 MiB)**. `ldd`에 보이는 직접 의존은 `libdl`·`libpthread`·`libc`뿐이고, GTK·Vulkan·X11은 실행 시 연동(로드)하는 구조였습니다. 즉 단일 실행 파일에 UI 프레임워크(Viva)와 Go 런타임이 모두 들어 있는 정적에 가까운 배포본입니다.
4. **실행 시도**: 이 컨테이너에서 `./motty --version`을 실행하면 `linux: GTK 3 is not installed (cannot open libcairo.so.2): install libgtk-3-0 (Debian, Ubuntu) or gtk3 (Fedora, Arch)`라는 메시지와 함께 종료합니다. README·`README.txt`의 Linux 요구 사항(GTK 3·Vulkan·libcairo)과 정확히 맞는 실패이고, 이 환경에는 해당 라이브러리가 없어 **창을 띄우는 검증은 여기서 멈췄습니다**. 실행 시도는 `~/.config/motty/logs`에 로그를 남기려 했는데, 이 경로 역시 문서의 Linux 데이터 폴더(`~/.config/motty`)와 일치했습니다.
5. **Docker 이미지 매니페스트**: Docker Hub 레지스트리 API에서 `t8y2/motty-web:0.5.23`의 인덱스를 조회해 `linux/amd64`와 `linux/arm64` 두 플랫폼(+attestation 매니페스트)이 있음을 확인했습니다. amd64 매니페스트는 레이어 **4개**의 압축 크기 합이 **132.5 MB**(28.3 + 3.3 + 30.8 + 70.1 MB)였습니다. 이미지를 pull해 실행하지는 않았습니다.
6. **릴리스 서명 구조 확인**: `SIGNATURES` 파일은 패키지마다 한 줄씩 minisign 서명을 담고 있고(`untrusted comment: signature from the Motty release key`), 문서(`docs/release.md`)는 체크섬 잡이 패키지 전체에 서명하고 `SHA256SUMS`를 쓰며, 설치본 자동 업데이터가 서명된 업데이트 피드(`dl.motty.page`)와 컴파일에 박힌 공개 키로 업데이트를 검증한다고 적습니다.

> 참고로 README는 "Windows 패키지는 Windows 8·Server 2012 이상, 로컬 터미널은 Windows 10 1809 이상"이라고 적고, 문서 사이트의 Install 페이지는 "Windows 10 또는 Server 2016 이상"이라고 적습니다. 최소 버전 표기가 두 문서에서 다르니, 오래된 Windows를 쓴다면 설치 페이지보다 README의 더 낮은 기준이 실제 동작 기준일 가능성이 큽니다(직접 측정은 못 함).

## 어떻게 쓰는지 (설치부터 Docker·MCP까지)

### 1) 설치

| 플랫폼 | 패키지 |
| :--- | :--- |
| macOS(arm64, amd64) | `.dmg`, `.zip` |
| Windows(amd64, arm64) | 설치 `.exe`, 포터블 `.zip`(`motty.exe` 옆 `motty-data`에 데이터) |
| Linux(amd64, arm64) | `.deb`, `.rpm`, `.tar.gz`, `.AppImage`(+ `PKGBUILD`·`SRCINFO`, AUR는 아직 없음) |
| Docker(amd64, arm64) | `t8y2/motty-web`, `ghcr.io/t8y2/motty` |

```bash
# macOS (Homebrew cask)
brew install --cask motty
# 문서 사이트 표기: brew install --cask t8y2/tap/motty

# Windows (Scoop)
scoop bucket add t8y2 https://github.com/t8y2/scoop-bucket
scoop install t8y2/motty

# Linux 아카이브
tar xzf motty-0.5.23-linux-amd64.tar.gz
cd motty-0.5.23-linux-amd64 && ./install.sh        # ~/.local/bin에 설치
./motty                                            # 설치 없이 바로 실행
```

macOS 빌드는 서명·공증(자격 증명이 있는 릴리스), Windows는 인증서가 설정된 릴리스에서 서명되며, **Linux 패키지는 코드 서명하지 않습니다**. 각 릴리스의 `SHA256SUMS`·`SIGNATURES`로 무결성을 확인할 수 있습니다.

### 2) 첫 연결

1. **Hosts → New host**에서 이름·주소·계정을 넣습니다.
2. 인증을 고릅니다 — 실행 중인 ssh-agent, 개인 키 파일, 비밀번호.
3. 연결하면 호스트 키 지문을 서버와 비교해 한 번만 신뢰하거나 저장합니다.
4. 탭이 로그인 셸로 열리고, 일회용 코드를 묻는 서버는 추가 필드를 자동으로 띄웁니다.
5. 명령 팔레트는 macOS `Command+Shift+P`, 그 외 `Control+Shift+P`이고, 기본 단축키는 터미널 찾기 `Cmd/Ctrl+F`, 명령 기록 `Cmd/Ctrl+Shift+H`, 파일 패널 `Cmd/Ctrl+Shift+S`, 새 창 `Cmd/Ctrl+Shift+N`입니다(변경 가능).

### 3) 포워딩·점프 호스트

UI에서 로컬/리모트/SOCKS5/HTTP CONNECT/리모트 SOCKS5 규칙을 표로 관리합니다. 리스닝 주소는 기기별 선택이고 기본은 루프백입니다. 점프 경로가 있는 호스트는 홉마다 검증·인증하고, 서버가 루프백에만 여는 VNC·RDP는 같은 SSH 호스트를 경유해 붙입니다.

### 4) AI 어시스턴트 설정

**Settings → AI assistant**에서 프로바이더를 추가합니다.

- **HTTP 프로바이더**: OpenAI 호환 엔드포인트 또는 Anthropic. 키는 설정 파일이 아니라 볼트에 저장됩니다.
- **로컬 CLI 프로바이더**: Claude Code·Codex·OpenCode·Pi·Qoder·CodeBuddy·Antigravity·Kiro·OMP 중 하나를 고르면 설치된 실행 파일을 찾아(경로를 비우면 자동 탐색, 셸 명령·추가 인자는 불가) 모델 목록을 읽습니다. **Sign in**을 누르면 그 CLI의 공식 로그인 명령이 전용 민감 터미널에서 실행되고, 그 터미널의 출력·입력은 AI 문맥·기록·동기화에 들어가지 않습니다. 로그인 후 요청을 수동으로 다시 보냅니다.
- **Custom instructions**: 최대 256자. 권한·승인 규칙은 바꾸지 않습니다.
- 질문별로 연결을 여러 개 고르거나 `@mention`할 수 있고, 연결 수 상한은 1~64(기본 7)입니다.

### 5) MCP 서버 열기

데스크톱 HTTP를 켜고 클라이언트 설정을 복사하는 방식은 이렇습니다.

```json
{
  "mcpServers": {
    "motty": {
      "url": "http://127.0.0.1:17890/mcp",
      "headers": {
        "Authorization": "Bearer <토큰>"
      }
    }
  }
}
```

창이 필요 없으면 stdio가 더 간단합니다.

```bash
claude mcp add motty-hosts -- /path/to/motty mcp-serve
# 특정 호스트만, 읽기 전용 상한으로
motty mcp-serve --host staging --access observe
# 별도 HTTP 클라이언트 토큰 발급(토큰은 한 번만 출력)
motty mcp-serve --http-client ops --host staging --access allow-all --allow-shell --sudo-nopasswd
# 토큰 폐기
motty mcp-serve --revoke-http-client ops
```

stdio 클라이언트는 `--host`(호스트 ID·라벨·주소·`user@address:port`)로 볼 호스트를 고정할 수 있고, 이름이 중복되면 호스트 ID를 씁니다. 호스트 키는 Motty가 이미 신뢰하는 키만 허용하고, 모르거나 바뀐 키는 거절합니다. 일회용 코드를 묻는 서버는 stdio에서 쓸 수 없습니다(창에서 한 번 연결해 두면 됩니다).

### 6) Docker 브라우저 빌드

```bash
docker run -d --name motty \
  -p 127.0.0.1:8090:8090 \
  -e 'MOTTY_PASSWORD=change-me' \
  -v motty-data:/data \
  t8y2/motty-web:latest
```

`http://localhost:8090`에서 `MOTTY_PASSWORD`로 로그인합니다. Compose에서는 반드시 매핑 형식(`MOTTY_PASSWORD: change-me`)으로 써야 합니다 — 목록 형식 `- MOTTY_PASSWORD='change-me'`는 따옴표까지 값이 됩니다. 호스트 디렉터리를 `/data`에 바인드 마운트하면 uid 1000 소유로 만들어야 합니다(`sudo chown -R 1000:1000 data`). 외부에 노출할 때는 TLS 리버스 프록시를 앞에 두고 `MOTTY_SECURE_COOKIES=1`을 설정하세요. 고정 토큰(`MOTTY_TOKEN`), 허용 호스트(`MOTTY_PUBLIC_HOST`), 릴레이가 대신 접속할 대상 제한(`-allow host:port,...`) 환경 변수도 있습니다.

### 7) 소스에서 빌드

```bash
git clone https://github.com/t8y2/motty
git clone https://github.com/vivaui/viva
cd motty
go run ./cmd/motty
```

요구 사항은 **Go 1.26+**, 저장소 옆 `../viva` 체크아웃, 그리고 macOS(Metal·Xcode CLT)/Windows 10·11/Linux(X11·Wayland·GTK 3)입니다. 테스트·헤드리스 빌드는 `gofmt -l .`, `go vet ./...`, `go test ./...`, `go test -race ./...`, `go build -tags vivahead -o /tmp/motty-head ./cmd/motty`, 그리고 `tools/headless_drive.py`로 돌립니다. 개발 빌드는 `make run`(창·트레이에 `Motty Dev`, Dock에 `DEV` 배지)과 `make dev`(변경 시 재빌드, `fswatch` 필요)로 나뉘고, 개발 데이터는 `motty-dev`에 따로 저장돼 릴리스 빌드와 나란히 쓸 수 있습니다.

### 8) 업데이트와 설정 동기화

데스크톱 앱은 시작 5초 뒤 한 번, 이후 한 시간마다 `dl.motty.page`(실패 시 GitHub Releases)에 업데이트를 확인하고, 서명 검증을 거쳐 제자리 업데이트합니다. AppImage는 자동 업데이트하지 않으며, 포터블 ZIP은 서명된 릴리스가 있을 때 `motty-data`를 유지한 채 업데이트합니다. 설정 동기화는 WebDAV·S3 호환·Gist·Gitee·Gitea·GitLab·CNB 중 하나를 골라 켜고, 암호화 `.mottybak`으로 내보내 백업할 수도 있습니다.

## 보안 · 운영 시 꼭 챙길 주의사항

### 1. 승인 게이트는 샌드박스가 아니다 — README 경고 원문

README와 문서의 경고 상자는 이렇게 적습니다. **"승인 게이트는 안전 제어이지 샌드박스가 아니다. 잘못된 명령이 용서되지 않는 호스트에는 에이전트를 겨누지 마세요."** Agent 모드는 Low 위험 외 명령을 승인받아 실행하지만, 승인을 누르는 순간 그 명령은 원격 계정 권한 그대로 실행됩니다. 운영 서버에는 가급적 Ask 모드나 읽기 전용 접근으로 쓰고, 파괴적 작업은 사람이 직접 치세요.

### 2. MCP는 기본 꺼짐 — 켜는 순간 강력한 원격 셸이 열린다

- 데스크톱 HTTP MCP는 **기본 꺼짐·루프백 전용·베어러 토큰**이지만, 토큰을 가진 사람은 **선택한 접근 수준**을 그대로 얻습니다. **Allow all**은 Critical 작업까지 승인 없이 실행되므로, 위험 확인 대화상자를 읽고 고르세요. 문서도 이렇게 경고합니다 — **"Anyone who has the HTTP token can use the access level chosen for the HTTP service. Keep it out of shared configuration."**
- **호스트별 개방**을 기본값(닫힘)으로 두고, 꼭 필요한 호스트만 켜세요. 이 선택은 이 컴퓨터에만 저장되고, 동기화로 들어온 호스트는 닫힌 채 시작합니다.
- **명령 차단 목록**(Go 정규식)을 저장하면 `terminal_send`·`terminal_shell_open`·`terminal_shell_send`가 비활성화됩니다. `rm -rf` 같은 파괴적 패턴을 정규식으로 걸어 두는 것이 Allow all을 쓸 때의 최소 안전장치입니다. 다만 목록은 제출된 명령 텍스트에만 맞으므로 원격 계정 권한과 스크립트 내용까지 막지는 못합니다.
- 브라우저(Docker) 빌드의 MCP 토큰은 브라우저 비밀번호·세션 쿠키·`MOTTY_TOKEN`과 **별도**입니다. 토큰을 재설정하거나 껐다 켜면 클라이언트 설정을 다시 복사해야 하고, 승인 요청은 가장 최근 로그인 페이지 하나가 받으므로 그 페이지가 닫히면 2분 뒤 거절됩니다.
- 최근 호출 기록은 30일간 보관되고 출력은 남지 않지만, 이 기록은 "무엇이 실행됐는지"를 증명하는 감사 로그로는 부족합니다. 원격 셸 자체의 기록·서버 감사와 함께 보세요.

### 3. 볼트와 키 파일 — 폴더를 복사할 수 있으면 읽을 수 있다

저장된 비밀번호·키 패스프레이즈는 **AES-256-GCM 볼트**에 있고, 볼트 키는 시스템 비밀 저장소(macOS 키체인·Windows 자격 증명 관리자 등)에 둡니다. 다만 **시스템 비밀 저장소가 없는 곳(또는 포터블 사본)에서는 볼트 옆 키 파일**에 키를 둡니다. README의 원문 그대로 **"그 폴더를 복사할 수 있는 사람은 볼트를 읽을 수 있습니다."** 포터블 ZIP은 저장된 비밀번호를 마스터 비밀번호로만 보호하므로 다른 컴퓨터로 들고 갈 거라면 **Settings → Security에서 마스터 비밀번호를 먼저 설정**하세요.

### 4. AI로 나가는 데이터 경로를 확인하라

터미널 텍스트에 비밀 마스킹이 기본으로 걸리고, 프로바이더 키는 볼트에 있으며, CLI 프로바이더는 CLI 자체 자격 증명을 그대로 씁니다. 그러나 마스킹은 **패턴 기반**이라 태그 없이 찍힌 비밀은 걸러질 수 있고, 질문에 붙인 터미널 문맥·첨부·웹 검색어는 결국 선택한 프로바이더나 검색엔진(Bing)·대상 사이트로 갑니다. **"사설"이 유지되는 건 로컬 모델(로컬 엔드포인트)이나 로컬 CLI를 쓸 때**입니다. 사내 규정에 따라 프로바이더·게이트웨이를 고르고, 공개 정보 조회의 첫 웹 호출에 묻는 승인을 읽으세요.

### 5. 브라우저(Docker) 빌드의 노출면

페이지는 기본 HTTP 8090에서 열립니다. `docker run`의 `-p 127.0.0.1:8090:8090`처럼 로컬에만 바인드하거나, 앞에 TLS 리버스 프록시를 두고 **`MOTTY_SECURE_COOKIES=1`** 을 설정하세요. 문서의 표현대로 **"세션·저장된 비밀번호·로컬 셸은 그 전송이 얼마나 사적인지에 달려 있습니다."** 리모트 포워드 목적지는 브라우저가 아니라 컨테이너 네트워크에서 접속하므로, `-allow host:port,...`로 대상을 제한하는 습관이 좋습니다. 컨테이너의 `/data`에는 볼트 키까지 들어가니 볼륨 권한·백업을 다르게 다뤄야 합니다.

### 6. Telnet·VNC Authentication은 그 자체로 안전하지 않다

저장소 문서가 명시합니다 — **"VNC Authentication과 Telnet은 그 자체로 안전하지 않으니 SSH로 감싸 쓰라."** Telnet은 암호화도 자체 인증도 없어 입력이 그대로 흐릅니다. RDP는 TLS(NLA 선호)로 연결하고 서버 인증서를 **명시적 신뢰 결정 뒤에 핀**합니다.

### 7. 설치 파일의 서명 상태와 업데이트 경로

릴리스마다 `SHA256SUMS`와 패키지별 minisign `SIGNATURES`가 올라오고, 문서는 체크섬 잡이 패키지를 서명·검증한다고 적습니다. 다만 **Linux 패키지는 코드 서명되지 않고**, macOS·Windows 서명은 릴리스가 해당 비밀값을 가졌을 때만 붙습니다. 자동 업데이트는 기본으로 `dl.motty.page`에 시간마다 접속하고 GitHub Releases로 넘어갈 수 있으니(요청하는 서버는 IP를 봅니다), 폐쇄망이거나 조용히 쓰려면 **Settings → About → Check automatically**를 끄세요.

### 8. 다른 클라이언트에서 가져오기

MobaXterm·PuTTY·Xshell·SecureCRT 등에서 호스트를 가져올 때, **Electerm·Netcatty**는 읽을 수 있는 SSH 비밀번호를 명시 동의가 있을 때만 저장하고, **SecureCRT·FinalShell·Xterminal·XPipe·mRemoteNG**는 암호화돼 있어 연결 정보만 가져옵니다. **UniTerm**의 암호화 내보내기는 내보내기 비밀번호로 로그인 비밀번호를 풀 수 있습니다. 출처가 섞인 목록을 가져온 뒤에는 한 번 훑어 보세요.

### 9. 애플리케이션 잠금은 화면 잠금이다

Settings → Security → Application lock에서 최소 6자의 마스터 비밀번호를 정하면 `Ctrl+Shift+L`(macOS `Command+Shift+L`)로 모든 Motty 창을 숨길 수 있고, Windows Hello·Touch ID·시스템 비밀번호를 켤 수도 있습니다. 다만 문서는 이렇게 적습니다 — **"Application lock controls access to Motty's interface. Motty stores a local password verifier. Connection settings and credentials use their existing storage, and other software can read the profile with its existing file permissions."** 잠금만으로 디스크 암호화를 대신할 수 없습니다.

### 10. 라이선스·상표·제3자 코드

코드는 **Apache-2.0**입니다. 다만 README는 **"Motty 이름과 로고는 Apache-2.0 라이선스 대상이 아니다"** 라고 못 박습니다. RDP 코어는 MIT `gopher-rdp` 포크이고, Windows 로컬 터미널은 Microsoft ConPTY 바이너리(MIT), 색 구성표는 iTerm2-Color-Schemes·Tabby(MIT)에서 왔으며 각 라이선스·고지가 `THIRD_PARTY_NOTICES.md`와 각 폴더에 들어 있습니다. 포크해 브랜드를 붙일 계획이면 이름·로고를 따로 확인해야 합니다.

### 11. 빠른 릴리스 속도와 열린 이슈 큐

71일 동안 155개 릴리스는 곧 코드가 하루 여러 번 바뀐다는 뜻이고, 열린 이슈는 591건입니다. 재현성·감사가 필요한 환경이라면 **버전을 고정하고 릴리스 노트를 확인**한 뒤 올리세요. 릴리스 노트와 UI 일부가 중국어라서 한국어 사용자는 변경 사항을 읽는 데 한 번 더 손이 갑니다.

### 12. 문서의 작은 불일치

Windows 최소 버전이 README("Windows 8·Server 2012 이상, 로컬 터미널은 Windows 10 1809 이상")와 Install 페이지("Windows 10·Server 2016 이상")에서 다릅니다. README는 "릴리스 노트가 실제 하드웨어에서 테스트한 플랫폼을 밝힌다"고 하지만 `v0.5.23` 중국어 노트에는 그 항목이 보이지 않았습니다.

## 미실측 범위 — 이 글에서 직접 확인하지 못한 것

- **앱 실행·GUI 검증 없음**: 이 환경에는 GTK 3(`libcairo.so.2`)·Vulkan·X11/Wayland가 없어 바이너리가 시작 단계에서 멈췄습니다. 창 렌더링, Viva의 GPU 드로잉, 입력/IME, 폰트 합자, 다크/라이트 테마는 문서·소스 기준입니다.
- **실제 SSH·SFTP·포워딩·VNC·RDP·SPICE 연결 없음**: 서버를 세워 접속하거나 터널·원격 화면을 열어 보지 않았습니다. 프로토콜 지원 범위·제한은 README·`docs/`·`website/content/docs/` 문서 기준입니다.
- **AI 어시스턴트·MCP 실동작 없음**: 프로바이더 키가 없어 Ask/Agent, 승인 게이트, 비밀 마스킹, `motty mcp-serve`, HTTP MCP, 브라우저 MCP를 실행해 보지 않았습니다. 툴 이름·접근 수준·옵션은 문서 기준입니다.
- **Docker 이미지 pull·실행 없음**: 레지스트리 API로 인덱스·레이어 크기만 확인했습니다(amd64 압축 132.5 MB). `docker run`·로그인·브라우저 세션·MCP 릴레이는 확인하지 않았습니다.
- **macOS·Windows 패키지 미검사**: macOS `.dmg`·Windows `.exe`의 서명·공증 여부는 내려받아 검증하지 않았고, 문서의 서명 절차 설명에 의존합니다.
- **다운로드 수·별·이슈 수는 스냅샷**: 2027-01-01 13:15 KST 조회 값이며, 몇 시간 뒤에도 달라집니다.
- **Termius·MobaXterm·Tabby의 세부 기능·가격**: 각 사 공개 페이지와 제3자 정리(2026-12~2027-01 조회)를 참고했고, 직접 설치해 비교하지는 않았습니다.

## 어디에 쓰면 좋을까? (주요 활용처)

1. **리눅스 서버·홈랩·NAS를 여러 대 굴리는 사람의 원격 작업대**: 호스트 그룹·태그, 점프 경로, 터미널+파일 패널 분할, 호스트별 자원 모니터를 한 창에서 봅니다. Docker 브라우저 빌드는 데스크톱 앱을 깔기 싫은 NAS·헤드리스 서버에서 같은 작업대를 브라우저로 엽니다.
2. **방화벽 너머의 사내 장비를 다룰 때**: 로컬/리모트/SOCKS5/HTTP CONNECT 터널을 표로 관리하고, 서버가 루프백에만 여는 VNC·RDP를 SSH 경유로 붙입니다. 규칙이 기본 루프백 바인딩이고 시작할 때만 열려 실수로 외부에 노출될 위험이 작습니다.
3. **AI 어시스턴트에게 장기 실행 작업을 맡기고 싶을 때**: Ask로 로그를 읽어 원인을 묻고, Agent로 명령을 승인·실행합니다. 장시간 작업은 `terminal_start`·`terminal_poll`·`terminal_stop`으로 백그라운드 잡처럼 다룹니다.
4. **외부 코딩 에이전트에 서버 터미널을 열어 줄 때**: stdio `motty mcp-serve`로 프로젝트별 클라이언트에 특정 호스트만, 읽기 전용·Ask·Allow all 중 원하는 상한으로 엽니다. `list_hosts`·`terminal_exec`·`sftp_*`·`forward_*`가 그대로 도구가 됩니다.
5. **Telnet·시리얼·ADB까지 한 앱에서**: 네트워크 장비 콘솔(시리얼·Telnet·SSH 네트워크 장비 CLI 모드), 안드로이드 기기(ADB), Windows의 WSL 배포판을 같은 터미널 탭 종류로 다룹니다.
6. **여러 컴퓨터의 호스트 목록을 맞출 때**: WebDAV·S3·Gist·Gitea·GitLab·CNB에 종단 암호화 레코드로 동기화해, 계정 서비스 없이 기기 간에 호스트·설정을 수렴시킵니다.
7. **보안 학습·홈랩 실습**: VNC·RDP·SPICE와 SSH 터널을 직접 구성해 보면서, MCP 접근 수준·차단 목록·호스트별 개방이 공격 표면을 어떻게 바꾸는지 관찰하기 좋습니다.

## 오늘의 실무 포인트 (인사이트)

1. **"SSH 클라이언트가 AI 에이전트의 입구가 된다"는 전환점** — 예전 SSH 클라이언트의 차이는 탭·테마·단축키였습니다. Motty는 MCP 서버를 내장해 **외부 에이전트가 내 서버 터미널을 도구로 호출**하게 합니다. 이때 위험 모델은 "터미널 앱"이 아니라 "원격 실행 권한 위임"입니다. 기본 꺼짐·루프백·베어러 토큰·호스트별 개방·Observe/Ask/Allow all·명령 차단 목록·30일 호출 기록은 모두 그 위임을 좁히려는 장치이므로, 도입 전에 "누가 어떤 호스트에 어떤 수준으로 붙는가"를 표로 먼저 정하세요.
2. **승인 게이트와 샌드박스는 다르다** — Motty의 위험 분류(4단계)와 승인은 **사람이 보는 안전 제어**이고, 명령은 원격 계정 권한으로 그대로 실행됩니다. 이 구분은 이 블로그에서 본 [strix](/usestrix-strix-ai-pentest/)·[shannon](/keygraphhq-shannon-ai-pentester/)의 "허가받은 대상 한정"과 같은 뿌리입니다. 도구가 제공하는 구조적 통제(기본값·토큰·호스트 개방·차단 목록)와 사람의 약속(허가·운영 서버 금지·승인 검토)을 섞지 마세요.
3. **"Electron 없이 Go로 데스크톱"은 선택지가 되었다** — Motty는 웹뷰 없이 Viva(Metal·Direct3D·Vulkan)로 UI를 그리고, 그 프레임워크를 별도 오픈소스(Apache-2.0)로 분리했습니다. 리눅스 배포본이 80 MiB 단일 ELF에 GTK·Vulkan을 실행 시 로드하는 구조라는 점이 그 결과입니다. 관건은 생태계·성숙도(Tabby의 Electron 생태계와 ★ 76,000)이고, Motty는 71일·0.5.x로 그 격차를 정면으로 마주합니다. "가벼움·통합"과 "성숙도·번역"의 맞바꿈으로 읽으면 됩니다.
4. **통합의 경계는 "같은 세션"이다** — SFTP 패널·자원 모니터·원격 데스크톱·AI 어시스턴트가 별도 앱이 아니라 **지금 열린 SSH 세션**에 붙습니다. 그래서 파일 패널이 셸의 폴더를 따라가고, AI가 같은 터미널을 읽고 칩니다. 반대로 Mosh처럼 SSH 서버가 세션에서 빠지는 순간 파일·터널·원격 모니터가 함께 빠지는 한계도 문서가 숨기지 않습니다. 기능 목록보다 **"무엇이 같은 연결을 공유하는가"**를 먼저 보세요.
5. **기본값을 먼저 읽는 습관** — MCP는 꺼짐, 원격 호스트 개방은 꺼짐, sudo는 꺼짐, ssh-agent 전달은 꺼짐, WebDAV HTTP는 꺼짐, 분석은 없음, 업데이트 확인은 켜짐. 보안 도구를 고를 때 기능 수보다 **기본값과 옵트인 지점**이 실제 위험을 좌우합니다.
6. **라이선스는 Apache-2.0, 이름·로고는 별도** — 코드는 자유롭게 포크·사내 배포·수정할 수 있지만 브랜드는 라이선스 밖이고, RDP 코어는 MIT 포크의 고지 의무를 따라야 합니다. "오픈소스 SSH 클라이언트"를 사내 배포본으로 개조할 계획이라면 이 구분을 계약·법무에 미리 알리세요.
7. **71일·155릴리스 프로젝트를 도입하는 법** — 릴리스가 하루 2.3개 나오는 초기 프로젝트는 버그 수정도 빠르지만 회귀도 빨리 들어옵니다. 버전을 고정하고, `SHA256SUMS`·`SIGNATURES`로 검증하고, Linux 서버용은 공통 릴리스 노트(중국어)를 읽는 담당을 정하거나 원문 자동 번역을 붙여 두는 편이 좋습니다.
8. **Docker 브라우저 빌드는 "편의"와 "노출"이 한 몸** — 한 컨테이너에서 SSH·SFTP·MCP까지 서비스하는 만큼, TLS·보안 쿠키·바인드 주소·전송 폴더·토큰 분리를 빠뜨리면 NAS 하나가 여러 서버의 관문이 됩니다. 특히 브라우저 MCP 승인은 열려 있는 페이지 하나에 달려 있으니, 남이 볼 수 있는 세션에서 켜 둔 채 자리를 뜨지 마세요.
9. **한국어 사용자에게는 "영어 UI + 중국어 노트"라는 현실** — UI 번역 파일은 영어·중국어(간체·번체)·러시아어뿐이고 한국어 문서는 없습니다. 반면 CLI 옵션·URI 스킴·MCP 도구 이름은 영어로 문서화돼 있어, 키보드 우선 설계와 명령 팔레트 덕에 원문 문서만으로도 쓸 수 있습니다. 국내 팀 도입을 검토한다면 UI 번역(`internal/i18n`) 기여가 비교적 덜 막힌 첫걸음입니다.

## 자주 묻는 질문 (FAQ)

### Q. 한 줄로 뭐 하는 앱인가요? 무료인가요?

**터미널·SFTP·포트 포워딩·원격 데스크톱(VNC·RDP·SPICE)·AI 어시스턴트·MCP 서버를 한 창에 담은 Go 네이티브 데스크톱 SSH 클라이언트**입니다. 코드는 **Apache-2.0 무료**이고, macOS·Windows·Linux 패키지와 Docker 브라우저 빌드를 내려받아 쓸 수 있습니다. 요금제·클라우드 계정·텔레메트리 분석은 없고, 데스크톱 앱의 업데이트 확인(기본 켜짐)만 끌 수 있습니다. Motty 이름과 로고는 라이선스 대상이 아닙니다.

### Q. Electron을 안 쓰나요? 얼마나 가벼운가요?

맞습니다. **Electron도 웹뷰도 자바스크립트 UI 레이어도 없습니다.** Go로 쓴 앱이 Viva(`vivaui/viva`)를 통해 **Metal·Direct3D·Vulkan**으로 직접 그리며, 만지지 않는 창은 다시 그리지 않습니다. 이 글에서 확인한 v0.5.23 리눅스 아카이브는 **29.7 MiB**(압축)이고 안의 바이너리는 **80.1 MiB** 단일 ELF(x86-64, stripped, 실행 시 GTK 3·Vulkan 로드)였습니다. 다만 앱을 띄워 메모리·CPU 사용량을 직접 재지는 못했습니다.

### Q. 어떤 프로토콜을 지원하나요?

SSH(에이전트 키·인증서·`.ppk`·보안 키·키보드 인터랙티브), SFTP·SCP, ZMODEM/XMODEM/YMODEM/trzsz, **Mosh**, 포트 포워딩 5종(로컬·리모트·SOCKS5·HTTP CONNECT·리모트 SOCKS5), 점프 호스트·`ProxyCommand`, X11·ssh-agent 포워딩, **VNC·RDP·SPICE**, Telnet, 시리얼, ADB, 로컬 셸(Windows WSL 포함)입니다. Telnet과 VNC Authentication은 그 자체로 안전하지 않아 SSH 경유를 권합니다.

### Q. Docker 브라우저 빌드는 데스크톱 앱과 뭐가 다른가요?

터미널·SFTP·포트 포워드·원격 데스크톱·AI 어시스턴트·MCP는 컨테이너에서 그대로 돌고, 8090 포트로 브라우저에서 씁니다. 다만 **로컬 파일 목록이 없어 파일 패널은 원격 파일만 보이고**, 리모트 포워드 목적지는 브라우저가 아니라 컨테이너 네트워크에서 접속하며, 노트 파일 연결·OpenSSH config 동기화·ZMODEM·배경 그림·외부 편집기·다른 클라이언트 세션 가져오기는 빠집니다. 업데이트도 이미지를 바꿔 끼워야 합니다. 데이터는 전부 `/data` 볼륨(uid 1000)에 있습니다.

### Q. AI 어시스턴트는 어떤 모델을 쓰나요? API 키가 꼭 필요한가요?

**OpenAI 호환 엔드포인트**와 **Anthropic**을 HTTP 프로바이더로 넣을 수 있고, 이미 설치된 **로컬 CLI 9종**(Claude Code, Codex, OpenCode, Pi, Qoder, CodeBuddy, Antigravity, Kiro, OMP)을 고르면 Motty에 API 키가 필요 없습니다(CLI가 자기 자격 증명을 유지). 프로바이더 키는 볼트에 저장되고, CLI의 실행 채널은 꺼 둔 채 Motty의 승인 게이트를 거치는 도구만 씁니다. 웹 검색·페이지 읽기는 네이티브 데스크톱 Agent 모드에서만 쓸 수 있고, 첫 호출마다 승인을 묻습니다.

### Q. MCP 서버는 어떻게 켜고, 얼마나 위험한가요?

**Settings → MCP**에서 데스크톱 HTTP 서버를 켜면 **루프백(기본 17890 시도) + 베어러 토큰**으로 열리고, 창 없이 쓰려면 `motty mcp-serve`를 stdio로 띄웁니다. 서버는 **기본 꺼짐**이고, 호스트별로 **Allow MCP agents to connect to this host**를 켜야 그 호스트에 접근합니다. 접근 수준은 Observe(읽기 전용)·Ask(Low 자동, 나머지 승인)·Allow all(승인 없음)이고, 토큰을 가진 클라이언트는 선택한 수준을 그대로 얻으므로 **Allow all은 곧 원격 셸 위임**입니다. 명령 차단 목록과 호스트별 개방으로 범위를 좁히고, 토큰은 공유 설정에 넣지 마세요.

### Q. 이슈가 3,111건·열린 이슈 591건이나 되는데, 아직 불안정하지 않나요?

저장소는 2026-10-22에 만들어져 **71일** 됐고, 릴리스가 **155개**(하루 평균 2.3개) 나왔습니다. 열린 이슈 591건 중 다수는 기능 요청과 중국어권 사용자 피드백(`qq-feedback` 라벨)이고, 누적 이슈의 81%(2,520건)·PR의 95%(1,515건)가 이미 닫혔습니다. 개발 속도는 빠르지만 **0.5.x**이므로 버전을 고정하고 릴리스 노트를 확인한 뒤 올리는 편이 안전합니다.

### Q. 한국어 UI·문서가 있나요?

**없습니다.** 앱 UI는 영어·중국어(간체·번체)·러시아어, 문서 사이트는 영어·중국어, README는 영어·중국어·일본어·러시아어이고 릴리스 노트는 중국어입니다. 명령 팔레트·단축키·CLI 옵션이 영어로 일관돼 있어 원문 문서로 쓸 수 있고, UI 번역은 `internal/i18n`의 언어 파일을 추가하는 방식입니다.

### Q. 라이선스는 회사에서 써도 되나요?

**Apache-2.0**이라 사내 사용·수정·내부 배포·CI 활용은 자유롭고, 수정본을 배포할 때는 라이선스·고지(NOTICE, 제3자 고지)를 따라야 합니다. **Motty 이름·로고는 라이선스 대상이 아니고**, RDP 코어(MIT 포크)·ConPTY·아이콘·색 구성표 등 제3자 코드는 각자의 라이선스를 유지합니다. MobaXterm Home처럼 회사 내 재배포를 막는 조항은 없습니다.

## 원문 및 관련 링크

- GitHub 저장소: [t8y2/motty](https://github.com/t8y2/motty) · [README](https://github.com/t8y2/motty/blob/main/README.md) · [LICENSE](https://github.com/t8y2/motty/blob/main/LICENSE) · [NOTICE](https://github.com/t8y2/motty/blob/main/NOTICE) · [이슈](https://github.com/t8y2/motty/issues) · [PR](https://github.com/t8y2/motty/pulls) · [릴리스](https://github.com/t8y2/motty/releases) · [v0.5.23 릴리스](https://github.com/t8y2/motty/releases/tag/v0.5.23) · [보안 신고](https://github.com/t8y2/motty/security/policy)
- 저장소 문서(영어 사이트 원본): [문서 첫 페이지](https://github.com/t8y2/motty/blob/main/website/content/docs/index.mdx) · [Ask and Agent](https://github.com/t8y2/motty/blob/main/website/content/docs/assistant/ask-and-agent.mdx) · [MCP server](https://github.com/t8y2/motty/blob/main/website/content/docs/assistant/mcp.mdx) · [Docker](https://github.com/t8y2/motty/blob/main/website/content/docs/guides/docker.mdx) · [Install](https://github.com/t8y2/motty/blob/main/website/content/docs/guides/install.mdx) · [Security](https://github.com/t8y2/motty/blob/main/website/content/docs/reference/security.mdx) · [Serial·Telnet·ADB·local shell](https://github.com/t8y2/motty/blob/main/website/content/docs/connections/other-protocols.mdx) · [호스트와 인증](https://github.com/t8y2/motty/blob/main/website/content/docs/connections/hosts-and-authentication.mdx) · [SFTP·SCP](https://github.com/t8y2/motty/blob/main/website/content/docs/files/sftp-and-scp.mdx) · [포트 포워딩](https://github.com/t8y2/motty/blob/main/website/content/docs/network/port-forwarding.mdx) · [VNC](https://github.com/t8y2/motty/blob/main/website/content/docs/remote-desktop/vnc.mdx) · [RDP](https://github.com/t8y2/motty/blob/main/website/content/docs/remote-desktop/rdp.mdx) · [백업·동기화](https://github.com/t8y2/motty/blob/main/website/content/docs/data/backup-and-sync.mdx) · [아키텍처](https://github.com/t8y2/motty/blob/main/website/content/docs/development/architecture.mdx)
- 기술 노트: [원격 데스크톱 한계](https://github.com/t8y2/motty/blob/main/docs/remote-desktop.md) · [Mosh](https://github.com/t8y2/motty/blob/main/docs/mosh.md) · [보안 키](https://github.com/t8y2/motty/blob/main/docs/security-keys.md) · [릴리스 파이프라인·서명](https://github.com/t8y2/motty/blob/main/docs/release.md) · [개발](https://github.com/t8y2/motty/blob/main/docs/development.md)
- 공식 사이트: [motty.page](https://motty.page/) · [문서](https://motty.page/en/docs) · [Docker 가이드](https://motty.page/en/docs/guides/docker) · [다운로드](https://motty.page/en/download) · [Discord](https://discord.gg/6s5tn9H4p2)
- 배포: [Docker Hub t8y2/motty-web](https://hub.docker.com/r/t8y2/motty-web) · [GHCR t8y2/motty](https://github.com/t8y2/motty/pkgs/container/motty) · [Homebrew cask motty](https://formulae.brew.sh/cask/motty) · [Scoop 버킷 t8y2](https://github.com/t8y2/scoop-bucket)
- 기반 프레임워크: [vivaui/viva](https://github.com/vivaui/viva) · [vivaui.dev](https://vivaui.dev/)
- 비교 대상: [Termius 요금](https://termius.com/pricing) · [MobaXterm 다운로드·에디션](https://mobaxterm.mobatek.net/download.html) · [Eugeny/tabby](https://github.com/eugeny/tabby)
- 관련 글: [오픈소스 추천 카테고리](/category/github-picks/) · [InukaAsith/TwinDesk — 하나의 책상으로 묶는 오픈소스](/twindesk-one-desk-every-device/) · [lymvista/DeskDive — 25 MiB 미만 Rust 데스크톱 에이전트](/lymvista-deskdive-rust-computer-use/) · [Gentleman-Programming/engram — 에이전트 메모리](/gentleman-programming-engram-ai-agent-memory/) · [KeygraphHQ/shannon — 자율 AI 펜테스터](/keygraphhq-shannon-ai-pentester/) · [CoplayDev/unity-mcp — Unity MCP 브리지](/coplaydev-unity-mcp-bridge/)

> 기준: 저장소 메타데이터(★ 6,509 · 포크 601 · 구독자 12 · `open_issues_count` 677 = 열린 이슈 591 + 열린 PR 86 · 이슈 누적 3,111 · PR 누적 1,601 · 공개 권고 0 · 생성 2026-10-22 18:56 KST · 첫 커밋 `bb648fa` 2026-10-22 18:23 KST · 기본 브랜치 `main` · 커밋 3,546개 · 브랜치 4개 · 태그 155개 · 릴리스 155개 · 최신 커밋 `1fa71f8` 2027-01-01 11:59 KST · `pushed_at` 2027-01-01 12:00 KST · 최신 릴리스 `v0.5.23` 2027-01-01 01:59:49 KST · 첫 릴리스 `v0.1.0` 2026-10-26 12:26 KST · 저장소 크기 66,993 KB · 기여자 186명 · Go 약 97.5%·MDX 0.77%·TypeScript 0.52% 외 합계 약 30.6 MiB · Apache-2.0 · 주제 16개 · 2027-01-01 13:15 KST GitHub API 기준). 릴리스 자산 2,755개·전체 다운로드 119,271회, Docker Hub `t8y2/motty-web` 태그 38개·누적 pull 5,589(2026-12-17 등록), `v0.5.23` amd64 이미지 압축 132.5 MB. 문서는 README·`docs/`·`website/content/docs/`·`go.mod`·`internal/i18n`·소스 트리를 조회 시점 기준으로 읽었고, `motty-0.5.23-linux-amd64.tar.gz`는 내려받아 SHA-256 일치를 확인했습니다. **앱 실행·SSH 연결·Docker pull·AI/MCP 실행은 하지 않았습니다.**
