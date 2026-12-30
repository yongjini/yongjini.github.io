---
layout: post
title: "[오픈소스 추천] lymvista/DeskDive — 25 MiB 미만 단일 Rust 바이너리로 데스크톱을 조종하는 컴퓨터 유즈 에이전트 (★ 7,123 · MIT/Apache-2.0 · v0.5.2)"
description: "25 MiB 미만 단일 Rust 바이너리로 데스크톱을 조종하는 컴퓨터 유즈 에이전트. 6 ms 미만 캡처, 코딩 에이전트용 stdio MCP, 즉시 인수와 로컬 Confirm 게이트, v0.5.2 보안·정책 설정, NVIDIA/NOCA 비교까지 정리합니다."
date: 2026-12-30 13:05:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "DeskDive", "컴퓨터유즈에이전트", "Rust", "MCP", "데스크톱자동화"]
image:
  path: /images/deskdive-2026-12-30.png
  alt: "lymvista/DeskDive 대표 이미지 — 데스크톱 모니터 화면에 점선 캡처 프레임과 커서 화살표, 옆의 반투명 경량 큐브, 케이블로 연결된 MCP 허브 칩, 손가락으로 누르는 물리 키, 번개 표시가 있는 스톱워치가 놓인 초경량 컴퓨터 유즈·데스크톱 제어 개념 일러스트(텍스트 없음)"
permalink: /lymvista-deskdive-rust-computer-use/
---

2026년 12월 14일 OpenAI가 발표한 **Skydive**는 ChatGPT 데스크톱 앱에서 화면을 보고 마우스·키보드를 움직여 일을 대신 처리하는 "컴퓨터 유즈" 인터페이스입니다. 말하거나 타이핑하면 실시간으로 화면을 읽고 클릭·입력을 이어 가고, 사용자가 마우스를 움직이면 언제든 끼어들 수 있습니다. 다만 Skydive는 ChatGPT Pro·Business Premium 구독에 묶여 있고, macOS 26 이상과 Windows 10 2004 이상에서만 동작하며 Linux는 지원하지 않습니다.

[lymvista/DeskDive](https://github.com/lymvista/DeskDive)는 그 방향을 **오픈소스·네이티브 Rust·단일 바이너리**로 다시 푼 프로젝트입니다. 저장소 한 줄 소개는 **“Native Rust alternative to OpenAI Skydive (&lt;= 25 MiB) for Linux, macOS &amp; Windows. &lt;6 ms capture, MCP for coding agents, instant takeover, any model.”** — 25 MiB 미만 단일 바이너리, 6 ms 미만 화면 캡처, 코딩 에이전트용 MCP, 즉시 제어권 인수, 모델은 무엇이든 쓴다는 뜻입니다. README 첫 문장도 **“Give any AI model or coding agent desktop eyes and hands in one binary under 25 MiB.”**입니다.

저장소는 **2026년 12월 15일 18:45 KST**에 만들어졌고, 같은 날 18:52 KST에 첫 릴리스 `v0.1.0`이 나왔습니다. 이 글을 쓰는 **2026년 12월 30일 13:08 KST** 기준, 15일 만에 **v0.5.2**까지 왔고 별은 **7,123**개입니다.

이 글에서는 GitHub API로 직접 조회한 숫자와 저장소 문서를 바탕으로, 단일 바이너리가 실제로 어디까지 제어하는지, 코딩 에이전트에 붙이는 방법(MCP), "안전 검사는 모델 밖에"를 어떻게 구현했는지, 어제 다룬 [NVIDIA/NOCA](/nvidia-noca-open-computer-agent/)와 무엇이 다른지, 그리고 설치·라이선스·보안 주의점을 한 번에 정리합니다.

> **이미지 안내**: 맨 위 대표 이미지는 이 글을 위해 새로 만든 AI 개념 일러스트(1344×756, 텍스트·로고 없음)입니다. 저장소의 스크린샷·로고는 싣지 않았고, 본문에 인용한 문장은 모두 짧은 인용과 출처 표시로만 사용했습니다.

## 3줄 핵심 요약

- **25 MiB 미만 단일 Rust 바이너리, VM 없이 내 데스크톱에 직접 붙는다**: ★ **7,123** · 포크 **806** · 열린 이슈 **20** + 열린 PR **11**(`open_issues_count` 31) · **MIT OR Apache-2.0** · 최신 **`v0.5.2`**(2026-12-27 00:49 KST) · Rust 92.1%. 공식 스트립 바이너리는 플랫폼별 **14.80~19.50 MiB**로 모두 상한 `<= 25 MiB` 아래이고, Linux X11 1080p 캡처 **5.74 ms**, Stop 응답 **10.74 ms**를 기록했습니다.
- **코딩 에이전트에게 데스크톱 눈과 손을 stdio MCP로 준다**: `deskdive connect claude-code` 한 줄로 Claude Code·Codex·OpenCode·Cursor·Antigravity·GitHub Copilot CLI 6개 호스트에 붙고, `desktop_observe`·`desktop_act`·`overlay_annotate`·`session_status`·`session_resume`·`session_stop` 6개 도구와 최대 12단계 `workflow_v1`을 노출합니다. 모델은 5역할(speech·brain·decide·motor·verify)로 나뉘어 어떤 로컬·클라우드 모델이든 쓸 수 있고, Ollama로 루프백에서 완전 로컬 실행도 됩니다.
- **제어권은 사람에게, 안전 검사는 모델 밖의 로컬 데몬에**: 마우스를 움직이거나 키를 누르면 즉시 멈추고 눌린 키를 놓으며, 위험한 동작은 모델이나 MCP가 누를 수 없는 **로컬 HUD `Confirm`**에서 멈춥니다. v0.5.0은 `ReviewPolicy`(Standard·Reduced·Unattended), `denied_apps`, `excluded_apps`, `credential set --stdin` 자격 증명 핸드오프를 넣었습니다. 다만 Wayland는 아직 캡처 중심이고, macOS·Windows 바이너리는 서명·공증 전이며, 유료 제3자 보안 감사는 아직 없습니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [lymvista/DeskDive](https://github.com/lymvista/DeskDive) · 기본 브랜치 `main` · **2026-12-15 18:45 KST** 생성 · 저장소 크기 **20,570 KB**(약 20.1 MB) · 파일 **582개**(재귀 트리 기준) · GitHub 주제 **20개**(`claude-code`, `codex`, `computer-use`, `desktop-agent`, `mcp`, `ollama`, `openai-skydive`, `rust`, `wayland`, `windows` 등) · Discussions 있음(12개) · 홈페이지 [deskdive.dev](https://deskdive.dev/) |
| 별 · 포크 · 이슈 | ★ **7,123** · 포크 **806** · 구독자 **32** · `open_issues_count` **31** = **열린 이슈 20 + 열린 PR 11** · 이슈 누적 **133**(열린 20 + 닫힌 113) · PR 누적 **283**(열린 11 + 닫힌 272, 그중 병합 149) · 기여자 REST API **47개 계정** — 2026-12-30 13:08 KST GitHub API 조회 |
| 릴리스 · 커밋 | 릴리스 **10개**·태그 **10개**: `v0.1.0`(2026-12-15 18:52 KST) → `v0.5.0`(12-25 22:49) → `v0.5.1`(12-26 01:23) → **`v0.5.2`**(2026-12-27 00:49 KST · `629a229`) · 커밋 **167개** · 최신 커밋 `68349a8`(2026-12-29 22:16 KST, “test(windows): verify fresh WGC sessions and frame pools (#409)”) · 최근 푸시 2026-12-29 22:16 KST · 브랜치 1개 · 최근 7일(12-23 이후) 커밋 **61개** |
| 언어 · 라이선스 | **Rust 11,054,955 B(92.1%)** · HTML 718,001 B(6.0%) · Python 115,016 B(1.0%) · Objective-C 61,919 B(0.5%) · CSS 33,378 B(0.3%) · Shell 7,719 B · JavaScript 5,780 B · PowerShell 5,428 B · **MIT OR Apache-2.0**(`Cargo.toml` 기준 · `LICENSE-MIT` + `LICENSE-APACHE` + `NOTICE` + `THIRD_PARTY_LICENSES/`, 루트 `LICENSE` 파일은 없음 · GitHub 감지 결과는 Apache-2.0) |
| 플랫폼 | **Linux X11**(전체 기능) · **Linux Wayland**(캡처 중심, 네이티브 입력은 하드웨어 검증 대기) · **macOS**(Apple Silicon·Intel) · **Windows x64** · Linux 공식 배포본은 `GLIBC 2.39`(Ubuntu 24.04) 기준, 소스 빌드는 Rust 1.89 이상 |
| 바이너리 · 성능 | 공식 v0.5.2 스트립 바이너리 **14.80~19.50 MiB** · X11 1080p 캡처 **5.74 ms**, Stop 응답 **10.74 ms** · macOS 해제 **5.6~10.6 ms p50**, Vision OCR 60.7 ms · Windows Escape 해제 **2.6 ms**, UIA 포커스 확인 69.1 ms · Wayland KWin `ScreenShot2` 21.24 ms · 기본 GPU 불필요 |
| 모델 · 인터페이스 | 5역할(`speech`·`brain`·`decide`·`motor`·`verify`) 라우팅, 기본값은 speech/brain 꺼짐·decide local·motor direct·verify os · OpenAI 호환·Anthropic·Gemini·Ollama 등 로컬·클라우드 모델 · TUI 4뷰(한국어 포함 9개 언어, v0.5.2에서 튀르키예어 추가) · CLI 하위 명령 다수(`--json`) · stdio MCP 도구 6개 · 포그라운드 `agent_shell` 14개 프리셋 + `custom` |
| 만든 곳 | [lymvista](https://github.com/lymvista) 개인 저장소(2026-12-30 기준 기여자 47명, 커밋의 약 45%가 `lymvista`) · 공식 사이트 [deskdive.dev](https://deskdive.dev/) · 한국어 README [docs/i18n/README.ko.md](https://github.com/lymvista/DeskDive/blob/main/docs/i18n/README.ko.md) |

> **숫자 이야기**: `open_issues_count` 31은 **이슈 20개 + PR 11개**의 합입니다(GitHub은 PR도 이슈로 셉니다). 이슈보다 PR이 활발해서, 12-30 12:17 KST에도 새 PR(#429)이 올라왔습니다.
>
> **15일, 릴리스 10개**: 저장소 생성(12-15 18:45 KST) 7분 뒤 `v0.1.0`이 나왔고, 이후 `v0.2.0`(12-16) → `v0.3.0`(12-17) → `v0.4.0`(12-19) → `v0.4.2`(12-21) → `v0.5.0`(12-25) → `v0.5.1`·`v0.5.2`(12-26~27) 순으로 **약 1.5일에 한 번꼴**로 릴리스가 나왔습니다. 최근 7일 커밋은 61개로 하루 평균 9개꼴이고, `main` 브랜치 하나에서 작업합니다.
>
> **기여자 47명, 그러나 핵심은 창립자 한 명**: REST API 기준 `lymvista` 76커밋, `YichengQiao` 7, `reneleonhardt` 6, `LastMagni` 5, `ameencaslam`·`i12hacku` 4, `lunar-me`·`luixpers`·`SusmithBarigidad`·`junwen-lu` 3 순입니다. v0.5.0 릴리스 노트에는 40명 넘는 기여자 이름이 감사 인사로 올라 있을 만큼 이슈·PR로 들어오는 패치가 많습니다.
>
> **별 수는 분 단위로도 움직입니다**: 12-30 12:38 KST 조회의 ★ 7,117에서 13:08 KST ★ 7,123으로 30분 사이 6개 늘었습니다. 위 모든 숫자는 2026-12-30 13:08 KST 스냅샷이며, 이후 달라질 수 있습니다.

## 프로젝트 소개: "Skydive가 보여 준 방향을 단일 바이너리로"

### Skydive 이후 2주 — 무엇이 나왔나

- **2026-12-14**: OpenAI가 ChatGPT 데스크톱 앱(macOS)에서 **Skydive**를 공개했습니다. ChatGPT Pro(EEA·영국·스위스 제외)와 Business Premium이 대상이고, 화면을 보며 클릭·타이핑·스크롤을 하고, 말로 끼어들어 방향을 바꾸는 방식입니다.
- **2026-12-15**: `lymvista/DeskDive` 저장소 생성. 같은 날 첫 릴리스 `v0.1.0`.
- **2026-12-18**: OpenAI가 Skydive의 Windows 지원을 발표했습니다(macOS 26+ / Windows 10 2004+). DeskDive는 그날 `v0.3.0`을 냈습니다.
- **2026-12-25**: **`v0.5.0`** — 포그라운드 `agent_shell` 런처, 가드 붙은 `workflow_v1` MCP 멀티스텝, `ReviewPolicy`·`denied_apps`·`excluded_apps`·자격 증명 핸드오프 등 정책·프라이버시 강화, 8개 언어 사이트.
- **2026-12-26~27**: `v0.5.1`(Windows Graphics Capture 종료 크래시 수정 등) → **`v0.5.2`**(Windows 11 DWM-cloaked 창 오탐 수정, macOS Dock 배경 수정, Wayland niri·KDE RemoteDesktop portal 입력, stateless MCP `2026-07-28`, 튀르키예어, Windows ARM64 TLS).

README와 릴리스 노트가 스스로 밝히듯 DeskDive는 **"OpenAI Skydive의 오픈소스 대안"**을 표방하지만, 단순 클론은 아닙니다. Skydive가 ChatGPT 앱 안의 소비자용 인터페이스라면, DeskDive는 **코딩 에이전트(Claude Code·Codex 등)에 표준 stdio MCP로 데스크톱 도구를 주는 개발자용 부품**에 가깝습니다. 저장소가 README 비교표로 내세우는 차이는 다섯 가지입니다.

| 항목 | DeskDive (README 비교표) | OpenAI Skydive (OpenAI 공개 문서 기준) |
| :--- | :--- | :--- |
| 라이선스 | `MIT OR Apache-2.0` | 독점(비공개) |
| 모델 | 5역할에 걸쳐 로컬·클라우드 모델 아무거나 | OpenAI 모델 전용 |
| 플랫폼 | Linux(X11·Wayland), macOS, Windows | macOS 26+·Windows 10 2004+의 ChatGPT 앱(Linux 없음) |
| 인터페이스 | TUI 4뷰, CLI(`--json`), MCP, `agent_shell` | 소비자용 ChatGPT 데스크톱 UI |
| 배포 | 단일 바이너리(`<= 25 MiB`), 내 API 키 또는 로컬 | ChatGPT 구독 등급(Pro·Business Premium), 체험 프로모션은 2027-01-02 10:00 PT 종료 예정 |

Skydive 쪽 조건은 OpenAI 도움말 센터와 발표 글(2026-12-14, 2026-12-18 업데이트)에서 확인한 내용입니다. DeskDive README에도 "날짜가 찍힌 가격·지역·트레이드오프 메모" 페이지를 따로 둔다고 적혀 있으니, 정확한 가격 비교는 양쪽 원문을 같은 날짜에 놓고 보는 편이 좋습니다.

### 하는 일 — "데스크톱에 눈과 손을 준다"

DeskDive는 화면을 캡처해 모델에게 보여 주고(눈), 마우스·키보드 입력을 OS API로 보냅니다(손). 그 자체로 에이전트를 대체하지 않습니다. README는 쓰는 방법을 네 가지로 정리합니다.

1. **코딩 에이전트에 MCP 도구를 붙인다**: `deskdive connect claude-code`로 Claude Code·Codex·OpenCode·Cursor·Antigravity·GitHub Copilot CLI에 등록하고, 에이전트가 `desktop_observe`·`desktop_act`로 화면을 보고 조작합니다.
2. **설치된 포그라운드 CLI를 DeskDive가 실행한다**: `agent_shell` 프리셋 14개(`claude`, `codex`, `agy`, `opencode`, `gemini`, `dsh`, `cursor`, `copilot`, `qwen`, `goose`, `droid`, `grok`, `cline`, `kiro`) + `custom`. 각 CLI는 자기 인증·권한을 그대로 유지합니다.
3. **로컬 Ollama로 오프라인 실행**: `brain`을 `http://127.0.0.1:11434`로 두고 `max_session_micro_usd = 0`으로 과금 클라우드 호출을 막습니다.
4. **실시간 음성·주석·Guide 모드**: 클릭 없이 화면에 표시만 하거나, 음성으로 대화하며 안내합니다.

### 네 계층 구조 — 모든 요청이 지나가는 단일 로컬 데몬

README의 아키텍처 절은 한 문장으로 요약됩니다. **"DeskDive keeps safety checks outside the model."** UI, CLI, MCP 호스트, 포그라운드 에이전트 어디서 온 요청이든 **하나의 로컬 데몬(Owner)**을 거쳐 권한과 로컬 `Confirm` 게이트를 통과한 뒤에야 교체 가능한 모델과 네이티브 OS 백엔드로 갑니다.

- **진입점**: `deskdive ui`(마법사 + 4뷰 TUI), CLI, `deskdive mcp`·`connect`, 네이티브 HUD·트레이.
- **상주 데몬·호스트**: 로컬 IPC v2(전용 Unix 소켓 또는 현재 사용자에게 잠긴 Windows 명명 파이프), `ExternalHost`, 표시 서버별 `DesktopClaim`, `Owner`/`Authority`/정책 게이트.
- **5역할 추론·세션 컨텍스트**: `SessionContext`, `Catalog`/`RoutePlan`(TOML `version = 2`), 바운드 HTTP·Realtime WebSocket.
- **표면·보조 헬퍼**: Linux X11, Linux Wayland, macOS, Windows 백엔드와 기본 꺼짐인 Frame Tap·기록.

여기서 중요한 설계는 **모델이 "무엇을 할지" 제안해도 "무엇이 실제로 효력을 가지는지"는 모델 밖의 로컬 코드가 정한다**는 점입니다. 뒤에서 비교할 NVIDIA/NOCA가 "제안은 모델, 권한은 모델 밖"이라는 같은 철학을 샌드박스 VM과 결정론적 런타임으로 구현했다면, DeskDive는 **내 PC 위의 로컬 데몬 + 물리 입력 우선권 + 로컬 HUD 확인**으로 구현합니다.

## 주요 기능과 아키텍처

### 1. 단일 Rust 바이너리와 네이티브 OS 백엔드

공식 v0.5.2 스트립 바이너리는 **14.80~19.50 MiB**로, Linux·macOS·Windows 다섯 타깃 모두 `<= 25 MiB`(26,214,400 B) 상한 아래입니다. v0.5.1까지의 21 MiB 상한을 v0.5.2에서 25 MiB로 올리면서 "바이너리 크기 예산"을 릴리스마다 측정해 표로 남깁니다.

| 플랫폼 | v0.5.2 바이너리 | 측정 요약 | 현재 지원 범위 |
| :--- | ---: | :--- | :--- |
| Linux X11 | `18.51 MiB` | `5.74 ms` 1080p 캡처, `10.74 ms` Stop 응답 | 캡처·입력·HUD·로컬 Confirm 전체 |
| Linux Wayland | `18.51 MiB` | KWin `ScreenShot2` `21.24 ms`, Sway `1.0~1.5x` 배율 | 캡처 중심. v0.5.2에서 opt-in KDE portal 입력·가상 포인터·niri 지원 추가, 물리 `evdev` 인수는 하드웨어 검증 대기 |
| macOS Apple Silicon | `14.80 MiB` | `5.6~10.6 ms p50` 해제, `60.7 ms` Vision OCR | ScreenCaptureKit·CGEvent·AX 네이티브, 물리 USB HID는 미측정 |
| Windows x64 | `19.50 MiB` | `2.6 ms` Escape 해제, `69.1 ms` UIA 포커스 확인 | Win32·UIA·DWM 네이티브 캡처·입력 |

OS API를 직접 호출한다고 문서에 적혀 있습니다 — X11은 MIT-SHM·XTest·XI2·AT-SPI2, Wayland는 ScreenShot2/Portal, macOS는 ScreenCaptureKit·CGEvent·Accessibility·Vision, Windows는 Win32·UIA·DWM. Electron이나 WebView 런타임이 없습니다. README는 기본적으로 GPU(CUDA)가 필요 없다고 밝히며, 기본 `motor`(직접 좌표)와 `verify`(OS 확인)는 네트워크 호출도 하지 않습니다.

참고로 저장소 문서의 시작·RSS 표도 인상적입니다. `deskdive --version`은 Linux Wayland 빌드에서 **1.05 ms 벽시계·피크 RSS 6,236 KB**, `deskdive doctor --json`(전체 표시·기능 프로브)은 1.7초·48,612 KB입니다. **메모리가 아니라 바이너리 크기**가 25 MiB 미만이라는 점을 혼동하지 마세요.

### 2. 코딩 에이전트를 위한 stdio MCP — 도구 6개와 `workflow_v1`

`deskdive connect <host>`는 Claude Code·Codex·OpenCode·Cursor·Antigravity·GitHub Copilot CLI **6개 호스트**의 설정 파일에 DeskDive를 등록합니다. `deskdive mcp`는 JSON-RPC stdio 서버로 다음 6개 도구를 노출합니다.

| MCP 도구 | 하는 일 |
| :--- | :--- |
| `desktop_observe` | HUD를 뺀 깨끗한 JPEG 캡처. 선택적 ROI 크롭, `include_image: false`로 픽셀 없이 의미 스냅샷 요청 |
| `desktop_act` | 최신 관찰에 묶어 단일 동작·업데이트·가드 붙은 `workflow` 제출. Guide 모드에서는 입력 차단, DryRun은 계획만 반환 |
| `overlay_annotate` | 캡처 화면 위에 도형·주석 추가(Guide 모드에서도 가능) |
| `session_status` | 세션 상태 조회, 결과 ID 조회, 이 클라이언트에 온 HUD 명령 확인 |
| `session_resume` | 로컬 제어권이 돌아왔는지 읽기 전용 확인(일시정지·정지·검토 대기를 해제하지 못함) |
| `session_stop` | 자동화 중지, 눌린 입력 해제, 오디오 플러시 |

v0.5.0에서 들어온 **`workflow_v1`**은 한 창에 묶어 **1~12단계**를 한 번에 제출하는 가드 붙은 멀티스텝입니다. 단계마다 입장 심사(per-step admission)를 거치고, 체크포인트는 최대 3개, 이미지는 최대 4장(각 786,432 B 이하 JPEG)입니다. 전체 관찰에서 시작해 10진 문자열 `request_id`로 묶고, 응답을 잃어버렸을 때 재전송하지 말고 ID로 결과를 조회하라고 스킬 문서는 안내합니다. **로컬 `Confirm` 카드는 어떤 MCP 도구나 모델 호출로도 누를 수 없습니다.**

연결 방법은 두 갈래입니다. 하나는 `deskdive connect` CLI, 다른 하나는 저장소의 에이전트 스킬(`npx skills add lymvista/DeskDive`)입니다. 스킬은 `skills/deskdive/SKILL.md`에 있고, 코딩 에이전트가 읽고 스스로 설치·점검·등록하게 설계돼 있습니다.

### 3. 5역할 추론 — 모델 하나로도, 로컬에서도

DeskDive는 데스크톱 자동화를 다섯 역할로 쪼갭니다. 각 역할은 서로 다른 제공자·엔드포인트에 묶을 수 있고, 기본값만으로 모델 없이도 기본 동작이 됩니다.

| 역할 | 하는 일 | 기본값 |
| :--- | :--- | :--- |
| `speech` | 음성을 텍스트로 바꾸거나 실시간 오디오 전달 | `disabled`(실시간 음성·화면 모델을 쓰면 `passthrough`) |
| `brain` | 목표와 스크린샷을 읽고 다음 단계 계획 | `disabled`(로컬 추론을 쓰려면 설정) |
| `decide` | 호출 대상 여부·위험 점검 같은 빠른 예/아니오 판단 | `local`(내장 결정론 규칙) |
| `motor` | 대상을 포인터 좌표로 변환 | `direct`(직접 좌표, CUDA 불필요) |
| `verify` | 행동 결과 확인(포커스·제목·클립보드 다이제스트·픽셀 차이) | `os`(네트워크 호출 없음) |

모델 선택 폭이 넓습니다. HTTP·Realtime WebSocket 양쪽에서 OpenAI 호환 엔드포인트, Anthropic, Gemini Live, DeepSeek, Ollama, `vllm-omni-realtime`, `sglang-omni-realtime` 같은 로컬 실시간 서버까지 붙습니다. 로컬 실행 예시는 이렇습니다.

```toml
[providers.lan]
kind = "ollama"
endpoint = "http://127.0.0.1:11434"
model = "local-vision"

[routing]
speech = "disabled"
brain = "lan"
decide = "local"
motor = "direct"
verify = "os"

[control]
max_session_micro_usd = 0
```

`max_session_micro_usd = 0`은 과금 클라우드 호출을 막고 무료 로컬 라우트만 허용합니다. 다만 MCP 클라이언트(코딩 에이전트)가 자기 모델로 쓰는 비용은 DeskDive가 막지 못합니다. 또한 DeskDive의 `Local` 판정은 호스트명·주소 휴리스틱이라 LAN 주소(`192.168.x.x`, `.local`)도 포함하며, 방화벽을 보증하지 않습니다. **루프백(`127.0.0.1`, `::1`, `localhost`)만 기기 밖으로 나가지 않습니다.**

### 4. 즉시 제어권 인수와 로컬 Confirm

컴퓨터 유즈 에이전트에서 가장 무서운 순간은 "내 마우스와 키보드를 남이 쥐고 있는데 멈추지 않을 때"입니다. DeskDive의 답은 이렇습니다.

- **물리 입력이 최우선**: 마우스를 움직이거나 키를 누르면 자동화가 즉시 일시정지하고, 눌린 키를 바로 놓습니다. 아키텍처 문서는 물리 입력(`Physical`)이 합성 입력·외부 주입 입력·동반 신호보다 우선한다고 적습니다.
- **중지는 여러 경로**: HUD의 `Stop` 클릭, 물리 `Esc` 두 번(350 ms 이내), `deskdive stop`, `deskdive session stop`, Unix `SIGUSR1`, MCP `session_stop`. 측정값은 Linux X11 Stop 응답 10.74 ms, Windows Escape 해제 2.6 ms, macOS 해제 5.6~10.6 ms p50, Linux X11 드래그 중 취소 0.64 ms입니다.
- **HUD는 캡처에서 빠진다**: `desktop_observe`는 HUD를 뺀 JPEG를 돌려주고, DeskDive의 HUD 제외 증명은 창이 cloaked 상태여도 fail-closed로 유지됩니다.
- **로컬 Confirm**: 위험한 단계는 로컬 HUD의 `Confirm` 창에서 멈춥니다. MCP 도구는 이 창을 누르지도, 우회하지도 못합니다. macOS 문서는 창이 뜬 뒤 250 ms를 기다렸다가 마우스·트랙패드로 눌러야 한다고 안내합니다.

정책은 `ReviewPolicy` 세 단계와 실행 모드로 나뉩니다.

| 정책·모드 | 동작 | 경계 |
| :--- | :--- | :--- |
| `Standard` | 위험 단계마다 로컬 HUD `Confirm` 요청 | 기본값. MCP는 `Confirm` 승인 불가 |
| `Reduced` | 일상 편집 확인 생략 | 명시 규칙·거부 목록·보호 입력은 유지 |
| `Unattended` | 내장 고영향 확인도 생략 | **로컬 시작 시 선택만 가능**. 일시정지·인수 후 `Standard`로 복귀 |
| `Guide` | 관찰·화면 주석만 | 모드 변경 전까지 입력 주입 0 |
| `Watch` | 수동 조건 감시(기본 꺼짐) | 일시정지 후에도 감시·녹화가 남을 수 있음 |

`Unattended`는 TOML에 `review_policy = "unattended"`라고 적는 것만으로는 **Owner 시작이 실패**합니다. `--review-policy unattended`를 로컬에서 넘기거나 TUI에서 직접 골라야 합니다. `deskdive mcp --print-config`도 `unattended`를 거부하고, 생성되는 등록 정보에는 켜지 않습니다.

### 5. v0.5.0~v0.5.2에서 강화된 정책·보안 조각

v0.5.0 릴리스 노트가 정리한 핵심은 **"정책, 프라이버시, 진단 강화"**입니다.

- **`ReviewPolicy::{Standard, Reduced, Unattended}`**: 위 표의 세 단계. TOML `control.review_policy`와 `--review-policy`로 Owner 시작 시 선택.
- **`denied_apps`**: `[policy]` 아래 앱 ID 목록으로, 허용 목록에 있어도 해당 대상 행동을 차단합니다. Windows는 실행 파일명·`.exe` 줄기(대소문자 무시)와 등록된 `AppUserModelID`를 함께 적어야 합니다.
- **`excluded_apps`**: `[privacy]` 아래 목록으로, 제외·미식별 앱이 화면에 걸리면 **크롭 전에 관찰 자체를 보류**합니다. `denied_apps`는 행동만 막고 픽셀은 보입니다.
- **자격 증명 핸드오프**: `printf '%s\n' "$MY_API_KEY" | deskdive credential set work --stdin`처럼 표준 입력(`--stdin`)만 받아 `~/.config/deskdive/env`(0600)에 둡니다. 보호된(비밀번호) 입력란에 닿으면 자동 입력을 멈추고 `HandoffReady`를 기다렸다가 사람이 직접 입력한 뒤 물리 HUD에서 재개합니다.
- **`policy.review_actions` / `denied_actions` / `allowed_apps` / `allowed_url_hosts`**: `launch_app`, `open_url`, `still_export` 같은 공개 행동 분류(11개)를 리뷰 필수·거부·허용 목록으로 다룹니다.
- **외부 정책 평가자**: `[policy] external`에 로컬 프로그램을 지정하면 단계별로 판정을 받습니다. 평가자에게는 단계 분류·앱·URL 호스트만 가고 전체 페이로드·전체 URL은 가지 않으며, 실패는 차단으로 처리됩니다.
- **`config migrate --preview`**: v0.4 이하 설정을 옮기기 전에 변경 사항을 미리 봅니다. `uplink` 제거, `cline`에 `desktop = "off"` 요구 같은 파괴적 변경을 먼저 확인할 수 있습니다.

v0.5.2까지 포함한 작은 수정도 실사용에 가까운 것들입니다. Windows 11에서 DWM-cloaked 비-HUD 창 때문에 세션이 거부되던 오탐(#355)을 고쳤고, macOS Dock 전체 화면 배경 레이어를 무시하도록 했고, Wayland에 `niri` 지원·opt-in 가상 포인터/키보드·KDE `RemoteDesktop` portal 입력을 더했습니다. MCP는 stateless `2026-07-28` 듀얼 모드와 OpenCode 풀링을 지원하고, TUI에 튀르키예어를 추가했습니다.

### 6. 감시와 데이터 경계 — "무엇이 컴퓨터를 떠나는가"

README는 프라이버시를 세 가지 별개 고지로 나눕니다(SECURITY.md): (1) 자동 리포팅 없음(다만 `~/.config/deskdive/telemetry/`에 로컬 사용·세션 이력 JSONL은 남음), (2) 운영 로그는 프롬프트·응답·스크린샷·마이크 오디오·클립보드·API 키를 기록하지 않도록 설계(원격 제공자 에러 본문이 stderr로 새는 경우는 별개), (3) 자격 증명·선택적 메모리·세션 이력·녹화·내보낸 스틸 같은 다른 로컬 저장소는 따로 존재.

| 명령·모드 | 컴퓨터 밖으로 나가는 것 | 목적지 |
| :--- | :--- | :--- |
| `deskdive self-check` | 없음(완전 오프라인 로컬 점검) | 로컬 |
| `doctor` / `doctor --auth` | 비인증 프로브 / 인증된 HTTP 카탈로그·WS 핸드셰이크(미디어 없음) | 설정된 엔드포인트 |
| 로컬 `Ollama`(`127.0.0.1`) | 없음(LAN 호스트는 기기 밖) | 루프백 |
| 클라우드 HTTP·Realtime API | HUD 제외 프레임, 프롬프트, 선택적 마이크 오디오 | 설정한 제공자 URL |

기본 꺼짐인 기능이 많다는 점도 기억할 만합니다. 화면 녹화, Frame Tap(로컬 구독자에게 깨끗한 프레임 공유), Watch(수동 조건 감시), 세션 이벤트 스트림은 모두 명시적 opt-in입니다. 메모리 `zeroize`(1.9.2)는 민감 데이터의 수명을 줄이지만, 스왑·크래시 덤프·TLS 커널 버퍼까지 지우는 계약은 아니라고 문서가 한계를 밝힙니다.

## NVIDIA/NOCA(29편)와 비교

어제 다룬 [NVIDIA/NOCA](/nvidia-noca-open-computer-agent/)와 DeskDive는 같은 문제를 다룹니다 — **"화면을 보고 마우스·키보드를 움직이는 AI 에이전트에게, 모델 밖에서 언제든 멈출 수 있는 권한 경계를 어떻게 씌우나."** 그러나 푸는 방식과 무게가 정반대에 가깝습니다.

| 항목 | NVIDIA/NOCA (29편) | lymvista/DeskDive (이 글) |
| :--- | :--- | :--- |
| 한 줄 정의 | 격리된 타깃 머신에서 데스크톱·브라우저·터미널을 조종하는 연구용 컴퓨터 유즈 에이전트 + CLI | 내 데스크톱에 직접 붙어 코딩 에이전트·모델에 데스크톱 도구를 주는 단일 바이너리 |
| 실행 구조 | 운영 호스트(Docker·Cosign·OpenShell v0.1.4·모델 라우터) + 샌드박스 + **Multipass VM 등 타깃 머신** | 로컬 데몬(Owner) 1개 + 네이티브 OS 백엔드. VM 없음 |
| 언어·규모 | Python 50.4% + Go 37.6% · ★ 14,116 · Apache-2.0 · `v0.0.2`(12-23) — 29편 조회 시점 | Rust 92.1% · ★ 7,123 · MIT OR Apache-2.0 · `v0.5.2`(12-27) |
| 권한 모델 | 샌드박스 격리 + 호스트 자격 증명 분리 + 정확한 호출 승인 + 관측에 묶인 행동 + 재조정 + 증거 기반 완료(5통제) | 로컬 데몬의 정책 게이트 + 물리 입력 우선 인수 + 로컬 HUD `Confirm` + `ReviewPolicy`·`denied_apps`·`excluded_apps`·보호 입력 핸드오프 |
| 모델 | 모델 라우터(OpenAI 호환), 모델 가중치 미포함 | 5역할 라우팅, OpenAI 호환·Anthropic·Gemini Live·Ollama 등 자유, 로컬 루프백 가능 |
| 타깃 계정 권한 | 타깃 계정 권한을 그대로 물려받음(문서에 명시) | 내 사용자 계정에서 돈다. 대신 관찰·행동 경계를 앱 목록·HUD 확인·보호 입력으로 좁힘 |
| 인터페이스 | `noca` CLI, Native·Codex·Lite 3모드 | TUI 4뷰, CLI, stdio MCP 6도구, `agent_shell` 14프리셋 |
| 성숙도 | 실험적 0.0.x 연구용 툴킷(열린 이슈 121) | 0.5.x, 15일 만에 10개 릴리스, 열린 이슈 20·PR 11, 제3자 감사 없음 |
| 누구에게 맞나 | 에이전트 보안 연구, 벤치마크 평가, 격리된 랩 작업실 | 매일 쓰는 개발 데스크톱을 코딩 에이전트에게 잠시 빌려주기 |

두 프로젝트의 공통점이 더 흥미롭습니다. 둘 다 **모델을 신뢰하지 않고 결정론적 코드가 권한을 쥐며**, **관측과 행동을 묶어 오래된 화면에 대한 클릭을 거부**하고, **사람이 물리적으로 끼어들 수 있는 경로**를 설계의 중심에 둡니다. NOCA의 "재실행 대신 재조정", "증거 없이는 완료 아님"은 DeskDive의 `request_id` 멱등성·`session_resume` 읽기 전용 확인·관찰 ID에 묶인 `desktop_act`와 같은 문제의식에서 나왔습니다. 차이는 **격리 위치**입니다. NOCA는 "에이전트가 뚫렸다고 가정하고 별도 VM에서 일하게 한다"이고, DeskDive는 "내 계정에서 일하되 로컬 HUD와 물리 입력이 언제나 이긴다"입니다. NOCA 문서가 밝힌 "운영 호스트 제약(리눅스 호스트→리눅스 타깃 관리형 배포 미완)"과 Docker·VM 설치 부담을 생각하면, **당장 내 노트북에서 코딩 에이전트에게 화면을 보여 주고 싶다면 DeskDive**, **실험실에서 에이전트를 안전하게 평가·연구하고 싶다면 NOCA**로 나누어 읽으면 됩니다.

## 설치·활용법

### 1. 설치 — macOS·Linux·Windows

공식 배포는 [GitHub Releases](https://github.com/lymvista/DeskDive/releases)와 [deskdive.dev](https://deskdive.dev/)뿐입니다. 스크립트 설치가 가장 빠릅니다.

```sh
# macOS 또는 Linux(Linux 공식 배포본은 Wayland 기능 포함)
curl -fsSL https://deskdive.dev/install.sh | sh
```

```powershell
# Windows PowerShell
irm https://deskdive.dev/install.ps1 | iex
```

스크립트를 그대로 실행하는 게 찝찝하면 릴리스의 `SHA256SUMS`로 검증하며 직접 받습니다. v0.5.2 아카이브는 5개 타깃입니다.

| 플랫폼 | 아카이브 | 압축 해제 크기 |
| :--- | :--- | ---: |
| Windows x64 | `deskdive-x86_64-pc-windows-msvc.zip` | `19.50 MiB` |
| Linux x86_64 | `deskdive-x86_64-unknown-linux-gnu.tar.gz` | `18.51 MiB` |
| Linux ARM64 | `deskdive-aarch64-unknown-linux-gnu.tar.gz` | `16.57 MiB` |
| macOS Intel | `deskdive-x86_64-apple-darwin.tar.gz` | `15.88 MiB` |
| macOS Apple Silicon | `deskdive-aarch64-apple-darwin.tar.gz` | `14.80 MiB` |

```sh
# 소스에서 빌드(v0.5.2, Rust 1.89 이상; Linux는 --features wayland 추가)
cargo install --locked --git https://github.com/lymvista/DeskDive
```

첫 실행 전 OS별 주의사항은 이렇습니다.

- **macOS**: 아직 서명·공증 전이라 Gatekeeper 경고가 날 수 있습니다. 체크섬을 확인한 뒤 `xattr -d com.apple.quarantine "$(command -v deskdive)"`를 실행하고, 시스템 설정 → 개인정보 보호 및 보안에서 **화면 기록**과 **손쉬운 사용** 권한을 각각 주고 터미널·에이전트 호스트를 다시 열어야 합니다.
- **Linux**: 배포본은 `GLIBC 2.39`(Ubuntu 24.04) 이상을 대상으로 합니다. KDE Plasma 사용자는 한 번 `deskdive register`를 실행합니다.
- **Windows**: 아직 코드 서명 전(SignPath 인증서 발급 대기)이라 `SHA256SUMS` 확인이 필수입니다. 관리자 권한으로 상승한 창에는 입력을 거부합니다.

### 2. 준비물 확인 — `self-check`와 `doctor`

API 키를 넣기 전에 먼저 오프라인 점검을 돌립니다.

```sh
deskdive self-check
deskdive doctor --json
```

`self-check`는 완전 오프라인이고, `doctor`는 설정된 엔드포인트에 쿼리 없는 프로브만 보냅니다. 인증까지 확인하려면 `deskdive doctor --auth`를 따로 붙입니다. Linux에서는 `Input injection`(원시 주입 능력)과 `Supervised actions`(물리 감시·캡처·100 ms 이내 인수)를 분리해 보여 주고, 주입 프로브가 성공만 해도 제어 권한이 부여되지는 않습니다.

### 3. 코딩 에이전트에 MCP 연결

가장 빠른 길은 코딩 에이전트에게 아래 프롬프트를 붙여 넣는 것입니다. 설치 스킬을 쓰려면 `npx skills add lymvista/DeskDive`도 있습니다.

```text
Read https://raw.githubusercontent.com/lymvista/DeskDive/main/skills/deskdive/SKILL.md and set up DeskDive for me. Install the binary, run `deskdive self-check` and `deskdive doctor --json`, and register it with `deskdive connect <claude-code|codex|opencode|cursor|antigravity|github-copilot>` without changing existing providers or environment variables.
```

직접 등록하려면 호스트 이름을 붙입니다.

```sh
deskdive connect claude-code   # 또는 codex, opencode, cursor, antigravity, github-copilot
deskdive disconnect codex      # 해제(자동 추가한 항목만 제거)
deskdive mcp --print-config    # 등록될 명령을 미리 확인
```

호스트별로 알아 둘 점이 있습니다.

- **Codex(Linux)**: Codex는 기본적으로 MCP 서버에 display 환경 변수를 넘기지 않아, `deskdive connect codex`가 `WAYLAND_DISPLAY`·`DISPLAY`·`XDG_RUNTIME_DIR` 같은 **이름만** `env_vars`에 적어 줍니다. 값은 적지 않습니다. 예전 항목을 고치려면 다시 실행하면 됩니다.
- **GitHub Copilot CLI**: `~/.copilot/mcp-config.json`(또는 `COPILOT_HOME` 절대 경로 아래)에 `mcpServers.deskdive`로 씁니다. VS Code 워크스페이스 설정 `.vscode/mcp.json`은 다루지 않습니다.
- **JSON에 BOM이 있어도** 원자적 교체로 DeskDive 항목만 고치고 BOM은 보존합니다.
- **Linux Wayland**에서는 보호된 포그라운드 워크플로를 쓸 수 없다고 `doctor`가 알려 줍니다.

연결 후에는 코딩 에이전트에게 이렇게 물어볼 수 있습니다. README가 단 데모 질문 예시입니다.

- 열려 있는 브라우저 탭에서 좁은 화면에 사이드바가 겹치는 원인을 찾고 CSS를 고쳐 달라.
- 로컬 앱 설정 창을 열어 내보내기 흐름을 돌아보고 깨진 컨트롤을 알려 달라.
- 빌드 중인 터미널 창을 지켜보다 끝나거나 오류가 나면 알려 달라.

### 4. 모델 라우팅과 자격 증명

CLI로 OpenAI 호환 제공자를 붙이는 예시입니다.

```sh
# 로컬 OpenAI 호환 서버(vLLM 등)를 brain 역할에 연결
deskdive provider add local_vllm --kind openai-compat --endpoint http://127.0.0.1:8000/v1 --model my-model
deskdive provider route brain local_vllm

# 비밀 값은 argv에 남기지 말고 표준 입력으로 저장
printf '%s\n' "$MY_API_KEY" | deskdive credential set work --stdin
deskdive credential list
```

기본값은 `speech = disabled`, `brain = disabled`, `decide = local`, `motor = direct`, `verify = os`입니다. 즉, **모델 키가 없어도 `self-check`·`doctor`·기본 motor/verify는 동작**하고, `brain`을 붙이는 순간부터 실제 지능 동작이 시작됩니다. `deskdive run`을 설정 파일 없이 실행하면 환경 변수·파일에 있는 자격 증명을 자동으로 고르고(음성은 Gemini Live, `--text-only`는 DeepSeek 우선), TUI `Models` 뷰에서 제공자·역할을 바꿀 수 있습니다.

### 5. 실행과 정책 선택

```sh
deskdive ui                                 # TUI: Live·Models·Activity·System 4뷰
deskdive run --text-only --review-policy standard
deskdive daemon run --review-policy reduced
deskdive run --config ./deskdive.toml --text-only
deskdive mcp --review-policy standard
deskdive connect opencode                   # MCP 등록
deskdive config migrate --preview           # v0.4 이하 설정 변경 미리보기
```

`--review-policy`는 **데스크톱을 소유(Owner)하는 프로세스**에 줍니다. 이미 떠 있는 데몬에 붙는 `run`·`mcp`는 데몬의 정책을 따르고, 정책을 바꾸려면 그 데몬을 로컬에서 원하는 값으로 재시작해야 합니다.

내 앱 보호 설정은 TOML로 적습니다. 아래 예시는 Windows에서 셸과 비밀번호 관리자를 행동 금지(`denied_apps`)와 화면 제외(`excluded_apps`) 양쪽에 넣는 공식 레시피입니다. macOS는 번들 ID(`com.apple.Terminal`), Linux는 X11 클래스를 씁니다.

```toml
# denied_apps governs actions. Use excluded_apps for screen privacy.
[policy]
denied_apps = ["cmd.exe", "powershell.exe", "pwsh.exe", "WindowsTerminal.exe", "KeePassXC.exe"]
review_actions = ["launch_app", "open_url"]
require_verified_non_protected_entry = true

[privacy]
excluded_apps = ["cmd.exe", "powershell.exe", "pwsh.exe", "WindowsTerminal.exe", "KeePassXC.exe"]
```

`denied_apps`만 걸면 픽셀은 여전히 보이고, `excluded_apps`는 크롭 전에 관찰 자체를 막습니다. 비밀번호 관리자의 브라우저 확장은 브라우저와 같은 앱 신원을 공유할 수 있어 "브라우저도 제외"가 필요할 수 있습니다. 정책 파일 수정은 Owner 재시작 후 반영되고, TUI에는 내장 TOML 편집기가 없습니다.

### 6. 멈추는 법과 정리

- 데스크톱 동작 중지: HUD `Stop` 클릭, 물리 `Esc` 두 번(350 ms 이내), `deskdive stop`, `deskdive session stop`, MCP `session_stop`, Unix `SIGUSR1`.
- 세션 정책 초기화: `deskdive session reset`.
- 데몬 종료: `deskdive daemon stop`(소유 계정에서).
- 녹화 중지: `deskdive record stop`. 일반 일시정지는 Watch·녹화를 남길 수 있으니, 비밀 정보를 타이핑하기 전에 공유가 멈췄는지 확인합니다.

`Stop`은 대기 작업을 취소하고 눌린 입력을 놓지만, **이미 누른 클릭을 되돌리거나 이미 보낸 데이터를 회수하거나 다른 앱에서 돌고 있는 명령을 취소하지는 못합니다.** 그래서 위험한 동작 앞에서 미리 멈추는 `Confirm`이 핵심입니다.

### 7. v0.4에서 올라온다면

v0.5.0은 파괴적 변경을 포함합니다. `deskdive uplink`와 레거시 ACP 데몬 uplink가 제거됐고, 인바운드 MCP(`deskdive connect <host>`) 또는 아웃바운드 포그라운드 `agent_shell`(`[shells.*]`)로 옮겨야 합니다. `cline`을 `agent_shell`로 띄우면 `desktop = "off"`가 필수입니다. 업그레이드 전 `deskdive config migrate --preview`로 확인하고, 자세한 안내는 [v0.5.0 아키텍처·업그레이드 노트](https://deskdive.dev/notes/v0-5-architecture/)(한국어 [ko](https://deskdive.dev/notes/v0-5-architecture/ko/))에 있습니다.

## 라이선스 · 활용 시 꼭 챙길 주의사항

### 1. `MIT OR Apache-2.0` 듀얼 라이선스 — 파일 구성과 GitHub 표시가 다르다

`Cargo.toml`의 라이선스는 **`MIT OR Apache-2.0`**입니다. 저장소 루트에는 `LICENSE-MIT`(MIT, “Copyright (c) 2026 DeskDive contributors”)와 `LICENSE-APACHE`(Apache-2.0), `NOTICE`, `THIRD_PARTY_LICENSES/` 디렉터리가 있고, **루트 `LICENSE` 파일은 없습니다**. GitHub의 라이선스 감지기는 `LICENSE-APACHE`를 보고 **Apache-2.0**으로 표시하므로, API 응답만 보면 MIT가 보이지 않을 수 있습니다. 사내 도입·재배포 전에는 두 파일을 모두 확인하고 원하는 라이선스를 고르면 됩니다.

`NOTICE`에는 설계·프로토콜 참고 프로젝트(opendyv, open-skydive, freefall 등)가 이름과 라이선스와 함께 적혀 있고, "업스트림 애플리케이션 코드나 모델 가중치는 번들하지 않는다"고 밝힙니다. 사내 배포 전에는 `THIRD_PARTY_LICENSES/`도 확인하세요.

### 2. 서명·공증·감사 상태 — 아직 "서명 전, 감사 전"이다

SECURITY.md의 `Current signing and audit status`가 솔직합니다.

- **Windows**: SignPath.io·SignPath Foundation 무료 코드 서명이 연동돼 있지만, 운영 인증서 발급이 끝나는 동안 **배포 아카이브는 서명 없이** 나가고 `SHA256SUMS`로 검증합니다. 서명 단계는 `vars.SIGNPATH_RELEASE_ENABLED` 뒤에 살아 있습니다.
- **macOS**: 바이너리는 **서명도 공증도 되지 않았습니다**. 체크섬 확인 후 `xattr -d com.apple.quarantine`으로 격리 속성을 지우거나 소스에서 빌드합니다.
- **제3자 보안 감사**: 유료 독립 침투 테스트는 **아직 수행하지 않았습니다.** 소스·락파일·위협 모델 문서·회귀 스위트가 공개돼 있어 누구나 감사할 수 있다는 입장입니다.
- **공식 배포만 사용**: 공식 다운로드는 `deskdive.dev`와 GitHub Releases뿐이며, **`deskdive.org`는 무관한 비공식 제3자 사이트**라고 README와 SECURITY.md가 명시합니다. 취약점 신고는 공개 이슈가 아니라 GitHub Security Advisories로 받습니다.

### 3. 권한 경계 — VM이 아니라 내 계정에서 돈다

DeskDive는 NOCA처럼 별도 VM에 격리하지 않습니다. 데스크톱을 조종하는 에이전트는 **내 사용자 세션의 권한**으로 동작하므로, 아래 경계를 이해하고 써야 합니다.

- **관찰은 fail-closed**: `privacy.excluded_apps`가 활성화된 동안 제외 앱이나 신원 미확인 앱이 화면에 걸리면 크롭 전에 관찰이 보류됩니다. 다만 "다른 앱이 같은 정보를 복제해 보여 주는" 경우는 DeskDive가 알 수 없습니다. 민감한 창은 닫거나 숨기세요.
- **행동 금지와 화면 제외는 다르다**: `denied_apps`는 행동만 막고 픽셀은 보입니다. `excluded_apps`는 화면 자체를 가립니다. 비밀번호 관리자가 `protect_password_managers`(기본 `true`)로 보호되지만, 브라우저 확장은 브라우저 신원을 공유합니다.
- **IDE 터미널의 함정**: `allowed_apps`에 IDE 하나만 넣어도 그 안의 통합 터미널에서 명령을 칠 수 있고, 에이전트 자체 도구는 DeskDive 밖에서 돕니다. 샌드박스 자체를 제한하라고 문서는 권합니다.
- **Unattended는 로컬 시작 전용**: 일시정지·물리 인수·입력 감시 상실 뒤에는 `Standard`로 돌아가고, 물리 HUD 클릭이나 Owner의 `/resume` 없이는 되돌아가지 않습니다. 붙어 있는 `deskdive session resume`·reset·재연결로는 해제되지 않습니다.
- **보호된 입력란은 사람이 직접**: 확정된 보안 입력란은 항상 자동 입력·붙여넣기를 막고 수동 핸드오프를 요구합니다. `HandoffReady`를 기다렸다가 타이핑하고, 재개 전에 캡처·녹화가 멈췄는지 확인하세요.
- **MCP·모델은 Confirm을 누를 수 없다**: `desktop_act`의 `workflow`도 단계마다 입장 심사를 받고, 로컬 거부(local denial)가 있으면 외부 평가자도 부르지 않습니다. 하지만 `Unattended`를 로컬에서 골라 두면 내장 고영향 확인은 건너뜁니다.

### 4. 데이터 출구 — 루프백만 "기기 안"이다

- `127.0.0.1`, `::1`, `localhost`만 기기 안입니다. **LAN 주소(`192.168.x.x`, `.local`)도 기기 밖**이고, 그 서버·프록시가 데이터를 어디로 보낼지는 DeskDive가 보증하지 않습니다.
- 클라우드 Brain·Realtime에는 **HUD를 뺀 프레임·프롬프트·선택적 마이크 오디오**가 갑니다. MCP 호스트(코딩 에이전트)도 요청한 JPEG·기하·창 메타데이터(또는 의미 스냅샷)를 받습니다. 이 호스트의 네트워크 행동은 호스트가 정합니다.
- `doctor`는 인증 없이 DNS/TCP/TLS/HTTP GET·WS 프로브를 보내고, `doctor --auth`는 인증된 카탈로그 조회·핸드셰이크를 합니다. `provider test`도 같은 프로브입니다. **`bench`와 `bench --gui`는 설정된 라우트로 실제 데스크톱 캡처를 보낼 수 있습니다.**
- 자동 분석·크래시 업로더는 없지만, `~/.config/deskdive/telemetry/`에 로컬 사용·세션 이력 JSONL은 남습니다. 운영 로그는 프롬프트·이미지·API 키를 기록하지 않도록 설계됐지만, 원격 제공자의 에러 본문이 stderr로 나오는 대화형 경로는 예외입니다.
- `zeroize`는 메모리에서 민감 값의 수명을 줄이는 범위이며, 스왑·크래시 덤프·프롬프트·트랜스크립트·스크린샷·PCM 버퍼 전체를 지우는 계약은 아닙니다.

### 5. 플랫폼별 한계

- **Linux Wayland**: README의 현재 범위는 "캡처 중심, 네이티브 입력은 하드웨어 검증 대기"입니다. v0.5.2에서 opt-in KDE `RemoteDesktop` portal 입력·가상 포인터/키보드·`niri`가 들어왔지만, Hyprland에서 X11 캡처는 검고 네이티브 Wayland 입력은 거부된다는 현장 보고(#312, #259)가 열려 있습니다. X11은 전체 기능입니다.
- **macOS**: 화면 기록·손쉬운 사용 권한이 각각 필요하고, 권한을 바꾼 뒤 터미널·호스트 재시작이 필요합니다. 소스 빌드는 macOS 14 SDK 이상을 권장하며, 배포 타깃은 `MACOSX_DEPLOYMENT_TARGET=11.0`입니다. 물리 USB HID 테스트는 미측정입니다.
- **Windows**: 관리자 권한으로 상승한 창에는 입력을 거부하고 UAC 상승 대상을 사전에 거부합니다. 샌드박스(AppContainer) 클라이언트는 명명 파이프에서 거부될 수 있어, 그런 클라이언트가 `Stop`을 보내지 못할 수 있습니다(물리 `Esc` 두 번·HUD 사용).
- **공통**: 스크린샷을 32 MiB 픽셀 버퍼 예산으로 다루고, macOS 12.3 이상에서만 ScreenCaptureKit 스트림 재사용을 지원합니다. WSL2·컨테이너는 표시 서버가 없으면 데스크톱 입력이 불가능하고 대화만 됩니다.

### 6. 비용 — 모델 요금은 별도, 상한 설정 가능

DeskDive 자체는 무료 오픈소스지만, 클라우드 모델을 붙이면 사용한 만큼 요금이 나옵니다. `control.max_session_micro_usd`(마이크로달러 단위)로 세션 지출 상한을 둘 수 있고, `0`이면 무료 로컬 라우트만 허용합니다. 다만 **MCP 호스트(코딩 에이전트)의 모델 비용은 DeskDive가 통제하지 못합니다.** 실제 비용은 제공자 요금표와 `deskdive usage --days 7`로 확인하세요.

### 7. 빠른 개발 속도와 버전 고정

15일 만에 10개 릴리스·167커밋이라 `main`이 매일 바뀝니다. 12-30 기준 `Cargo.toml`은 `0.5.2`인데 `docs/architecture.md`와 일부 문서 첫 줄은 이미 **`v0.6.0`**을 언급하는 등 다음 릴리스 준비가 문서에 먼저 들어와 있습니다. 소스에서 빌드할 때는 커밋·태그를 고정하고, 릴리스 노트(특히 파괴적 변경)를 읽는 편이 안전합니다.

### 8. 열린 이슈에서 읽은 한계 (2026-12-30 13:08 KST 기준, 20건)

- **#420 (12-29)**: `Standard` 정책에서 원격 명령 실행이 사실상 불가능하다는 보고. Return/뉴라인 입력은 설계상 리뷰를 부르는데 확인 카드가 닿기 어렵다는 내용입니다.
- **#416 (12-28)**: Windows 0.5.2에서 `press_button`이 모든 앱에 "Incomplete button traversal"을 돌려준다는 버그(`IsPassword Unsupported`를 치명으로 처리).
- **#427 (12-29)**: Ollama `qwen4`에서 멀티스텝 프롬프트 두 번째 동작이 `INVALID_TOOL_ARGUMENTS (field_count=2)`로 실패.
- **#421 (12-29)**: Gemini Live 음성에서 첫 응답에 도구 호출이 있으면 연결이 닫힘.
- **#372 (12-26)**: 멀티모니터 Windows에서 `monitor_id`를 생략한 `desktop_observe`가 전체 가상 데스크톱을 캡처해 글자를 읽을 수 없는 레터박스가 됨.
- **#312·#259·#253·#182 (12-19~24)**: Hyprland Wayland 현장 보고, Windows 10에서 입력 없이 즉시 멈춤, Windows가 다른 프로그램이 주입한 입력을 무시해 원격 제어·화상 키보드로 멈추지 못하는 문제.
- **#123**: v0.3.0 바이너리 AUR 패키지 요청(비공식 패키징 문의).
- 반면 12-30 12:17 KST에도 새 PR(#429, 정규화 좌표를 1,000으로 나누지 않도록)이 올라오는 등 수정 속도가 빠릅니다.

### 9. 한국어 사용자에게

- 한국어 README가 있습니다: [docs/i18n/README.ko.md](https://github.com/lymvista/DeskDive/blob/main/docs/i18n/README.ko.md), 웹사이트 한국어판 [deskdive.dev/ko](https://deskdive.dev/ko/).
- TUI 첫 실행 마법사와 `deskdive ui`는 한국어(`ko`)를 포함한 9개 언어를 지원하고, 세부 기술 문서(`docs/*.md`)는 영문입니다.
- 한국어 README의 벤치마크 표도 영문 README와 같은 v0.5.2 수치로 갱신돼 있습니다. 다만 상세 문서가 영문이므로 스크립트·이슈를 찾을 때는 영문 키워드(`review_policy`, `excluded_apps`, `credential handoff`)가 검색에 유리합니다.

## 오늘의 실무 포인트 (인사이트)

1. **"안전 검사는 모델 밖에"는 두 가지 구현을 비교하면 잘 이해된다.** NOCA는 샌드박스 VM + 결정론적 런타임, DeskDive는 로컬 데몬 + 물리 입력 우선권 + 로컬 HUD 확인입니다. 사내 AI 자동화 도구를 만들 때는 "모델이 제안하고, 실제 효력은 로컬 코드가 정한다"는 골격만 가져가도 상당한 사고를 줄일 수 있습니다.
2. **바이너리 크기·시작 시간·RSS를 릴리스 게이트로 걸어 두는 습관.** DeskDive는 `<= 25 MiB` 상한, 22 MiB 초과 시 attribution review라는 감시선, 플랫폼별 실측 표를 벤치마크 문서에 매 릴리스 남깁니다. "Electron 없는 네이티브 Rust"라는 주장을 숫자로 검증 가능하게 만든 점이 인상적입니다.
3. **중지 경로는 기능보다 먼저 설계한다.** 물리 마우스·키 입력이 항상 합성 입력보다 우선하고, `Esc` 두 번·HUD `Stop`·`deskdive stop`·`SIGUSR1`·`session_stop`이 모두 같은 중지로 모입니다. 취소 중 드래그를 놓는 시간은 Linux X11 0.64 ms, macOS는 AX가 멈춘 상황에서도 5.6 ms입니다. 브라우저·데스크톱 자동화를 직접 만들 때도 "누가 언제 어떤 신호로 멈추는지"를 먼저 표로 적는 게 좋습니다.
4. **승인 UI는 로컬·물리 클릭에만 묶는다.** HUD `Confirm`은 MCP나 모델이 누를 수 없고, `--print-config`도 `unattended`를 거부하며, 붙어 있는 클라이언트는 정책을 느슨하게 만들 수만 있고 조이지는 못합니다. 승인 기능을 설계할 때 그 승인을 읽고 처리하는 주체의 권한을 승인 대상보다 낮게 두는 게 핵심입니다.
5. **비밀 값은 argv가 아니라 표준 입력으로 흐르게 한다.** `deskdive credential set work --stdin`과 `0600` 파일, 보호된 입력란에서의 수동 핸드오프는 같은 원칙의 두 얼굴입니다. 에이전트에게 비밀번호를 물려줄 일이 있으면 "에이전트가 읽을 수 없는 곳에 두고, 사람이 직접 친다"가 기본값이어야 합니다.
6. **"무엇이 컴퓨터를 떠나는가" 표를 README에 둔다.** 루프백만 기기 안, LAN도 밖, `doctor`는 프로브만, `bench --gui`는 실제 캡처를 보냄 — 이렇게 명령별 출구를 표로 만든 문서는 도입 결정에 가장 쓸모 있는 자료입니다. 내부 도구 문서에도 같은 표를 권합니다.
7. **지금의 실용적 선택**: (a) X11 Linux·macOS·Windows x64에서 코딩 에이전트에 데스크톱 도구를 붙이는 용도로는 충분히 써 볼 만합니다. (b) Wayland는 캡처 중심임을 전제로, `Unattended`는 격리된 계정·테스트 머신에서만, 서명 없는 바이너리는 체크섬 확인 후 쓰는 것이 현실적입니다. (c) 조직에서 운영 자동화에 넣기 전에는 아직 제3자 감사·서명이 없다는 점을 위험 등록부에 올려 두세요.

## 자주 묻는 질문 (FAQ)

### Q. 한 줄로 뭐 하는 건가요?

화면을 캡처해 AI 모델·코딩 에이전트에게 보여 주고, 마우스·키보드 입력을 OS API로 보내는 **컴퓨터 유즈 에이전트**입니다. 25 MiB 미만 단일 Rust 바이너리로 Linux·macOS·Windows에서 돌고, 코딩 에이전트에는 stdio MCP로 6개 도구를 노출합니다.

### Q. 무료인가요? 라이선스는요?

코드는 **MIT OR Apache-2.0 듀얼 라이선스**로 무료입니다(`LICENSE-MIT`·`LICENSE-APACHE`). 클라우드 모델을 쓰면 제공자 API 요금은 별도이고, Ollama 같은 로컬 모델로 루프백 실행하면 모델 비용은 없습니다.

### Q. OpenAI Skydive와 뭐가 다른가요?

Skydive는 ChatGPT 데스크톱 앱의 독점 기능이고(Pro·Business Premium 제한, macOS 26+·Windows 10 2004+), DeskDive는 오픈소스·단일 바이너리이며 OpenAI 호환·Anthropic·Gemini·Ollama 등 **어떤 모델이든** 쓸 수 있고 Linux도 지원합니다. Skydive가 소비자용 인터페이스라면 DeskDive는 코딩 에이전트에 데스크톱 도구를 주는 개발자용 부품에 가깝습니다.

### Q. GPU나 유료 API 키가 꼭 필요한가요?

아니요. `self-check`, `doctor`, 기본 `motor`(direct)·`verify`(os)는 GPU나 네트워크 호출 없이 동작합니다. 로컬 Ollama를 `127.0.0.1:11434`에 두면 오프라인으로 모델까지 돌릴 수 있습니다.

### Q. 어떤 모델을 쓸 수 있나요?

`speech`·`brain`·`decide`·`motor`·`verify` 5역할로 나뉘고, OpenAI 호환 HTTP·Anthropic·Gemini Live·DeepSeek·Ollama·`vllm-omni-realtime`·`sglang-omni-realtime` 등을 붙일 수 있습니다. v0.5.2는 Gemini 네이티브 파라미터 검증과 실시간 듀플렉스 개선을 넣었습니다.

### Q. 설치 명령을 한 줄로?

macOS·Linux는 `curl -fsSL https://deskdive.dev/install.sh | sh`, Windows PowerShell은 `irm https://deskdive.dev/install.ps1 | iex`입니다. 소스 빌드는 `cargo install --locked --git https://github.com/lymvista/DeskDive`(Rust 1.89 이상, Linux는 `--features wayland`)입니다.

### Q. 승인을 매번 받지 않게 할 수 있나요?

`Standard`가 기본이고, 덜 묻고 싶으면 `--review-policy reduced`를 쓸 수 있습니다. `unattended`는 `--review-policy unattended`나 TUI의 로컬 선택으로만 켜지며, TOML에만 적으면 Owner 시작이 실패합니다. `Unattended`도 일시정지·인수 뒤에는 `Standard`로 돌아가고, 명시적 리뷰·보호 입력은 유지됩니다. 승인을 없애기보다 `denied_apps`·`excluded_apps`·`allowed_url_hosts`로 범위를 좁히는 편이 안전합니다.

### Q. 멈추는 방법은요?

HUD `Stop` 클릭, 물리 `Esc` 두 번(350 ms 이내), `deskdive stop`, `deskdive session stop`, MCP `session_stop`, Unix `SIGUSR1`입니다. 마우스를 움직이거나 키를 누르는 것만으로도 일시정지되고 눌린 키가 놓입니다. 이미 일어난 클릭·전송은 되돌릴 수 없습니다.

### Q. Wayland에서 되나요?

공식 Linux 배포본은 Wayland 기능을 포함하고 KWin `ScreenShot2` 캡처(21.24 ms)를 지원하지만, README의 현재 범위는 **캡처 중심**이고 네이티브 입력은 하드웨어 검증 대기입니다. v0.5.2에서 opt-in KDE portal 입력·가상 포인터·`niri`가 추가됐으나 Hyprland 현장 보고가 남아 있어, 전체 기능이 필요하면 X11을 권합니다.

### Q. macOS·Windows에서 경고가 나오는데 괜찮나요?

macOS는 아직 서명·공증 전이라 Gatekeeper 경고가 날 수 있고, `SHA256SUMS` 확인 후 `xattr -d com.apple.quarantine`으로 격리 속성을 지운 뒤 화면 기록·손쉬운 사용 권한을 줍니다. Windows도 SignPath 인증서 발급 전이라 서명 없이 배포되며 체크섬 검증이 필요합니다. 공식 배포는 `deskdive.dev`와 GitHub Releases뿐이고 `deskdive.org`는 비공식 사이트입니다.

### Q. 한국어도 되나요?

한국어 README(`docs/i18n/README.ko.md`)와 한국어 사이트(`deskdive.dev/ko`)가 있고, TUI 마법사·콘솔은 한국어를 포함한 9개 언어를 지원합니다. 다만 상세 기술 문서는 영문입니다.

### Q. 라이선스는 상업적으로 써도 되나요?

MIT 또는 Apache-2.0 중 원하는 라이선스로 쓰면 됩니다. Apache-2.0을 고르면 NOTICE·특허 조항·변경 표시 의무가 붙습니다. 루트에 `LICENSE` 파일이 없어 GitHub가 Apache-2.0만 표시하므로 두 파일을 직접 확인하세요.

### Q. 아쉬운 점이나 한계는 무엇인가요?

- **서명·감사 전**: Windows·macOS 바이너리 미서명, 유료 제3자 침투 테스트 없음.
- **Wayland 캡처 중심**, Hyprland 등 현장 이슈 남음.
- **격리 VM이 아니라 사용자 계정에서 실행**: 앱 목록·제외·보호 입력·HUD 확인을 제대로 설정해야 합니다.
- **빠른 0.5.x 개발**: 15일 10릴리스, 파괴적 변경(`uplink` 제거)과 문서-릴리스 시차(문서에 v0.6.0 준비).
- **열린 이슈 20건**: Windows `press_button`(#416), Gemini Live 첫 도구 호출 연결 종료(#421), `Standard` 정책의 Return 확인 카드 문제(#420) 등.

### Q. 어떤 사람이 만들고 유지하나요?

`lymvista` 개인 저장소로 시작했고, 12-30 기준 기여자 계정은 47개입니다. `lymvista`가 76커밋으로 핵심이고, v0.5.0 릴리스 노트에는 40명 넘는 커뮤니티 기여자가 감사 인사로 올라 있습니다. Discussions(12개)와 PR이 활발하고 릴리스 간격이 짧습니다.

## 원문 및 관련 링크

- GitHub 저장소: [https://github.com/lymvista/DeskDive](https://github.com/lymvista/DeskDive) · 공식 사이트 [deskdive.dev](https://deskdive.dev/) · 한국어 사이트 [deskdive.dev/ko](https://deskdive.dev/ko/) · 한국어 README [docs/i18n/README.ko.md](https://github.com/lymvista/DeskDive/blob/main/docs/i18n/README.ko.md)
- 릴리스: [v0.5.2](https://github.com/lymvista/DeskDive/releases/tag/v0.5.2) · [v0.5.1](https://github.com/lymvista/DeskDive/releases/tag/v0.5.1) · [v0.5.0](https://github.com/lymvista/DeskDive/releases/tag/v0.5.0) · [전체 릴리스](https://github.com/lymvista/DeskDive/releases) · [v0.5.0 아키텍처·업그레이드 노트](https://deskdive.dev/notes/v0-5-architecture/) · [SHA256SUMS](https://github.com/lymvista/DeskDive/releases/download/v0.5.2/SHA256SUMS)
- 문서: [README.md](https://github.com/lymvista/DeskDive/blob/main/README.md) · [docs/architecture.md](https://github.com/lymvista/DeskDive/blob/main/docs/architecture.md) · [docs/configuration.md](https://github.com/lymvista/DeskDive/blob/main/docs/configuration.md) · [docs/cli-and-tui.md](https://github.com/lymvista/DeskDive/blob/main/docs/cli-and-tui.md) · [docs/host-protocol.md](https://github.com/lymvista/DeskDive/blob/main/docs/host-protocol.md) · [docs/benchmarks.md](https://github.com/lymvista/DeskDive/blob/main/docs/benchmarks.md) · [docs/macos.md](https://github.com/lymvista/DeskDive/blob/main/docs/macos.md) · [docs/windows.md](https://github.com/lymvista/DeskDive/blob/main/docs/windows.md) · [docs/wayland.md](https://github.com/lymvista/DeskDive/blob/main/docs/wayland.md) · [SECURITY.md](https://github.com/lymvista/DeskDive/blob/main/SECURITY.md) · [SKILL.md](https://github.com/lymvista/DeskDive/blob/main/skills/deskdive/SKILL.md)
- 정책·프라이버시 페이지: [what-leaves-your-computer](https://deskdive.dev/what-leaves-your-computer/) · [local-first](https://deskdive.dev/local-first/) · [cost math](https://deskdive.dev/skydive-cost-math/) · [inside-deskdive](https://deskdive.dev/inside-deskdive/) · [llms.txt](https://deskdive.dev/llms.txt)
- OpenAI Skydive 공개 자료(비교용): [Meet Skydive (2026-12-14)](https://openai.com/index/meet-skydive/) · [Using Skydive on Mac and Windows (OpenAI Help Center)](https://help.openai.com/en/articles/20001745-using-skydive-on-mac-and-windows) · [Skydive | ChatGPT Learn](https://learn.chatgpt.com/docs/features/skydive)
- 릴리스·이슈: [v0.5.2 릴리스 노트](https://github.com/lymvista/DeskDive/releases/tag/v0.5.2) · [이슈 #420](https://github.com/lymvista/DeskDive/issues/420) · [이슈 #416](https://github.com/lymvista/DeskDive/issues/416) · [이슈 #427](https://github.com/lymvista/DeskDive/issues/427) · [이슈 #421](https://github.com/lymvista/DeskDive/issues/421) · [이슈 #312](https://github.com/lymvista/DeskDive/issues/312) · [Discussions](https://github.com/lymvista/DeskDive/discussions)
- 관련 글: [오픈소스 추천 카테고리](/category/github-picks/) · [NVIDIA/NOCA — 격리된 타깃 머신에서 데스크톱·브라우저·터미널을 조종하는 컴퓨터 유즈 에이전트](/nvidia-noca-open-computer-agent/) · [alibaba/open-code-review — 하이브리드 AI 코드 리뷰 CLI](/alibaba-open-code-review/) · [fastrepl/anarlog — 로컬 SQLite AI 회의 노트패드](/fastrepl-anarlog-local-ai-notepad/) · [Rust·Go 실전 #5 — sqlx SQLite Todo CLI](/rust-sqlx-sqlite-todo-cli-05/) · [affaan-m/ECC — 에이전트 하네스 시스템](/affaan-m-ecc-agent-harness-system/) · [bytedance/deer-flow — SuperAgent 하네스](/bytedance-deer-flow-superagent-harness/) · [openhackai/OpenHack — 로컬 AI 보안 스캐너](/openhack-ai-security-scanner-pentest/) · [wrong-nebula/sculta — Rust 헤드리스 3D 엔진](/sculta-rust-headless-3d-modeling-engine/)

> 기준: 저장소 메타데이터(별 7,123 · 포크 806 · 구독자 32 · `open_issues_count` 31 = 열린 이슈 20 + 열린 PR 11 · 이슈 누적 133 · PR 누적 283(병합 149) · 기여자 47 · 생성 2026-12-15 18:45 KST · 최근 푸시 2026-12-29 22:16 KST · 기본 브랜치 `main` · 커밋 167개 · 최신 커밋 `68349a8` 2026-12-29 22:16 KST · 릴리스 10개·태그 10개 · 최신 릴리스 `v0.5.2` 2026-12-27 00:49 KST · 저장소 크기 20,570 KB · 파일 582개 · GitHub 주제 20개 · Discussions 12개 · Rust 11,054,955 B 외 · MIT OR Apache-2.0 · 홈페이지 deskdive.dev · 조회 2026-12-30 13:08 KST GitHub API 기준). 수치는 조회 시점 스냅샷입니다.
