---
layout: post
title: "[오픈소스 추천] HKUDS/nanobot — 메신저 18종·WebUI·TUI·MCP·예약 작업을 파이썬 게이트웨이 하나에 담은 경량 개인 AI 에이전트 (Memory Dream · ★ 51,131 · MIT · v0.5.1)"
description: "무거운 데스크톱 런타임 없이 파이썬 게이트웨이 하나로 도는 개인 AI 에이전트 nanobot. WebUI·TUI·메신저 채널 18종·MCP 프리셋 133개·Dream 메모리·자동화, 설치법과 보안 주의점까지 정리합니다."
date: 2026-12-31 19:12:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "nanobot", "AI에이전트", "개인AI비서", "MCP", "자체호스팅"]
image:
  path: /images/nanobot-2026-12-31.png
  alt: "HKUDS/nanobot 대표 이미지 — 크림색 배경의 파스텔 톤 아이소메트릭 일러스트. 가운데 둥근 원형 단상 위에 고양이 귀가 달린 작은 흰색 로봇이 앉아 있고, 왼쪽에서 여러 색의 빈 말풍선과 작은 채팅 타일이 흐르는 띠를 따라 로봇에게 모입니다. 로봇의 오른손 옆에는 책갈피가 꽂힌 펼친 노트 두 권과 돋보기, 그 위에는 화살표가 감긴 분홍빛 알람시계, 오른쪽에는 퍼즐 조각이 끼워진 빈 화면 창이 놓여 있습니다(텍스트·로고 없음)"
permalink: /hkuds-nanobot-lightweight-personal-agent/
---

개인용 AI 비서를 하나 집에 두고 싶다고 해서, 꼭 무거운 데스크톱 앱이나 클로드 코드 같은 코딩 에이전트를 설치해야 하는 것은 아닙니다. 텔레그램이나 슬랙, 위챗처럼 **이미 매일 쓰는 메신저**에 봇을 붙여 두고, 집 서버나 맥미니 한 대에서 조용히 돌게 하면 충분한 경우가 많습니다. [HKUDS/nanobot](https://github.com/HKUDS/nanobot)은 바로 그 자리를 노린 오픈소스입니다. 저장소 한 줄 설명은 **"Your lightweight open-source personal agent."** — 가벼운 오픈소스 **개인 에이전트**입니다.

README의 첫 문단은 이렇게 시작합니다. **"A fast, self-hosted workspace for getting real work done with AI models—from your browser, terminal, or the chat apps you already use. Built around a single lightweight Python gateway and a WebUI we spend serious time crafting, it keeps parallel conversations smooth without heavyweight desktop runtimes."** — 브라우저(WebUI), 터미널(TUI), 이미 쓰는 채팅 앱 어디서든 쓰는 자체 호스팅 작업 공간이고, 무게 중심은 **가벼운 파이썬 게이트웨이 하나**입니다.

2026년 2월 1일 공개된 지 11개월 만에 별이 **5만 1천 개**를 넘었고, 홍콩대학교 HKUDS(Data Intelligence Lab@HKU) 연구실이 관리합니다. 이 글에서는 GitHub API·저장소 문서·공개 보안 권고와 함께 **PyPI의 `nanobot-ai` v0.5.1을 실제로 설치해 CLI를 실행한 결과**를 대조해, 무엇을 할 수 있는지, 어떻게 띄우는지, 지금 무엇이 아슬아슬한지 정리합니다.

> **이미지 안내**: 맨 위 대표 이미지는 이 글을 위해 새로 만든 AI 개념 일러스트(1344×756, 텍스트·로고 없음)입니다. 저장소 README에는 WebUI 데모 영상(GIF 대신 MP4·WebP)과 SVG 커버가 있지만, 시리즈 톤을 맞추려고 파스텔 아이소메트릭 일러스트를 새로 만들었습니다.

> **검증 범위 안내**: 이 작업 환경(리눅스 x86_64, Python 3.12.16)에서 `uv`로 가상환경을 만들고 PyPI의 **`nanobot-ai==0.5.1`을 설치**해 `nanobot --version`·`--help`·`plugins list`·`channels status`·`onboard`·`status`·`agent -m "Hello!"`·각 하위 명령 도움말을 실행했습니다. 다만 **모델 API 키를 넣지 않아 실제 모델 응답(채팅)은 받지 못했고**, 이 환경에 Docker·bubblewrap·macOS가 없어 **WebUI 화면·게이트웨이 상주 실행·Docker Compose·샌드박스는 직접 띄워 보지 못했습니다.** 그래서 실행으로 확인한 것과 문서 기준을 본문에서 나눠 적었습니다.

## 3줄 핵심 요약

- **파이썬 게이트웨이 하나에 붙은 개인 비서**: ★ **51,131** · 포크 **8,878** · `open_issues_count` **444**(열린 이슈 **220** + 열린 PR **224**) · 라이선스 **MIT** · 최신 **`v0.5.1`**(2026-12-15 04:35 KST) · 주 언어 **Python 53.0% + TypeScript 43.1%** · `main` 커밋 **6,121** · 기여자 REST **388개 계정**(익명 포함 508) · 릴리스 **25**. `nanobot` CLI 하나로 **WebUI(127.0.0.1:8765)·터미널 UI·게이트웨이(127.0.0.1:18790)** 를 모두 띄우고, **Node.js나 프런트엔드 빌드 없이** 배포 휠만 설치하면 됩니다.
- **채널 18종 · MCP 프리셋 133개 · 자동화 · Dream 메모리**: 설치된 v0.5.1에서 직접 확인한 `nanobot plugins list`는 **채널 19개 항목(채팅 앱 18 + WebSocket)** 과 기능 4종을 보여 주며, 기본 `config.json`에는 **제공자 항목 45개**가 들어 있습니다. 문서 기준 **MCP 프리셋 133개**(호스팅 109 + 로컬 24), 스킬 마켓(skills.sh·SkillHub), `nanobot-document` 내장 스킬, cron·로컬 트리거 자동화, 4계층 메모리(`SOUL`·`USER`·`MEMORY`·`wiki/`)를 **Dream**이 주기적으로 정리하고 워크스페이스 Git으로 버전을 남깁니다.
- **가볍지만 경계는 분명히**: 기본 `restrictToWorkspace`는 `onboard`가 켜 주지만 셸 샌드박스(`bwrap`/`seatbelt`)는 **기본값이 비어 있고**, 네트워크 격리·stdio MCP·플러그인 샌드박스는 없습니다. 공개 보안 권고 **8건**(치명적 2건 — 발신자 ID 주입 인증 우회, WebFetch SSRF), 열린 이슈 **220건**(2026년 12월 생성분만 53건), v0.5.1에서 **옛 JSONL 대화 이력은 더 이상 읽지 않는** 업그레이드 주의점이 있습니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [HKUDS/nanobot](https://github.com/HKUDS/nanobot) · 기본 브랜치 `main` · **2026-02-01 16:16 KST** 공개 · 저장소 크기 **167,120 KB**(약 163.2 MiB) · GitHub 주제 **20개** · Discussions 있음(위키 없음) · 홈페이지 [nanobot.wiki](https://nanobot.wiki) · 만든 곳 **HKUDS**(Data Intelligence Lab@HKU, 홍콩대) |
| 별 · 포크 · 이슈 | ★ **51,131** · 포크 **8,878** · 구독자 **215** · `open_issues_count` **444** = **열린 이슈 220 + 열린 PR 224** · 이슈 누적 **1,860** · PR 누적 **5,413**(병합 **2,945**) · 기여자 REST API **388개 계정**(익명 포함 508) — 2026-12-31 19:10 KST GitHub API 조회 |
| 릴리스 · 커밋 | 릴리스 **25개** · 태그 **25개** · 브랜치 **299개** · `main` 커밋 **6,121개** · 최신 커밋 **`e3cf538`**(2026-12-31 18:29 KST, PR #7777 "feat(desktop): follow the WebUI language in the Windows tray") · `pushed_at` 2026-12-31 18:29 KST · 월별 `main` 커밋 **2026-09 391 · 10월 530 · 11월 291 · 12월 659** |
| 최신 버전 | **`v0.5.1`**(2026-12-15 04:35 KST) ← `v0.5.0`("Brand New Day", 2026-12-08 00:28 KST) ← `v0.4.2`(11-21) ← `v0.4.1`(11-07) ← `v0.4.0`(10-28) ← `v0.3.5`(09-16) ← `v0.3.0`(07-25) |
| 언어 · 라이선스 | **Python 52.99%**(14,582,341 B) · **TypeScript 43.05%**(11,846,388 B) · CSS 0.97% · C# 0.74% · JavaScript 0.63% · Swift 0.55% · PowerShell 0.35% · TLA 0.33% · Shell 0.25% · GLSL·NSIS·HTML·Dockerfile·C 소계 0.15%(전체 약 26.3 MiB) · **MIT**(`LICENSE`, "Copyright (c) 2025-present Xubin Ren and the nanobot contributors") |
| 실행 형태 | PyPI 패키지 `nanobot-ai`(**Python ≥ 3.11**) · 공식 설치 스크립트(macOS/Linux `curl`, Windows PowerShell) · 릴리스 자산 **17개**(휠 5종 + TUI 압축본 5종 + sdist + 체크섬 + 매니페스트) · Docker Compose(저장소 `Dockerfile` 빌드) · Linux systemd·macOS LaunchAgent · Render 블루프린트 · Python SDK · ACP(로컬 stdio) · WebUI·TUI·CLI |
| 포트 | **WebUI `8765`**(기본 `127.0.0.1`) · **게이트웨이 상태/헬스 `18790`**(기본 `127.0.0.1`) · Vite 개발 서버 `5173`(소스 개발용) |
| 요구 사양 | Python ≥ 3.11 · **Node.js 불필요**(패키지에 WebUI·TUI 포함, 소스의 TUI는 Bun 1.3.x/1.4.x 사용) · Docker Compose 기본 상한 CPU 1개·메모리 1 GB · v0.5.1 리눅스 x86_64 휠 59.7 MB, 설치 후 `.venv` 368 MB·`site-packages/nanobot` 162 MB(실측) |
| 공식 문서 | [nanobot.wiki](https://nanobot.wiki/docs/latest/getting-started/nanobot-overview)(영어·중국어 간체/번체·스페인어·프랑스어·인도네시아어·일본어·한국어·러시아어·베트남어 10개 언어 링크) · [docs/](https://github.com/HKUDS/nanobot/tree/main/docs) · [Discord](https://discord.gg/MnCvHqpUGB) · [X @nanobot_project](https://x.com/nanobot_project) |

> **숫자 이야기**: `open_issues_count` **444**는 열린 이슈 444개가 아니라 **열린 이슈 220 + 열린 PR 224**의 합입니다(GitHub은 PR도 이슈로 셉니다). 포크/별 비율은 **17.4%**(8,878 / 51,131)입니다.
>
> **공개 333일째, 하루 평균 별 153개꼴**: 2026-02-01 공개 이후 2026-12-31까지 333일, 별 51,131개입니다. 이슈와 PR도 활발합니다 — PR 누적 **5,413**개 중 병합 **2,945**개, 이슈 누적 **1,860**개입니다.
>
> **커밋은 12월에 가장 많다 — 월 659개**: 2026년 9월 391개, 10월 530개, 11월 291개, 12월 **659개**입니다. 하루 평균 21개꼴로, 릴리스 간격도 짧습니다(0.4.0 → 0.4.1 → 0.4.2 → 0.5.0 → 0.5.1이 10월 말~12월 중순에 모두 나왔습니다).
>
> **기여자는 넓게 보이지만 실제 작업은 두 사람에게 쏠려 있다**: REST API 기여자 목록(상위 100명)의 기여 합은 **5,445**인데, 1위 `Re-bin`(Xubin Ren, 관리자) **2,340(43.0%)** 과 2위 `chengyongru`(Yongru Cheng, 관리자) **2,128(39.1%)** 가 **82.0%** 를 차지합니다. 3위 `Athemis`는 47커밋, 상위 10명이 87.0%, 상위 20명이 90.5%입니다. README의 Contributors 목록이 수백 명으로 길지만 **설계와 릴리스는 관리자 2인 체제**로 보는 편이 정확합니다. (병합 커밋 등이 빠져 `main` 커밋 6,121보다 합계가 적습니다.)
>
> **PyPI 다운로드는 최근 30일 8만 9천 건**: pypistats.org 조회(2026-12-31) 기준 `nanobot-ai`는 최근 하루 **2,732**건, 최근 7일 **16,149**건, 최근 30일 **89,112**건입니다(표본 추정치입니다).
>
> **릴리스 자산**: `v0.5.1`은 자산 17개입니다 — `nanobot_ai` 휠 5종(macOS arm64·x86_64, manylinux aarch64·x86_64, win_amd64; 40.6~59.7 MB), `nanobot-tui` 압축본 5종(darwin arm64·x64, linux arm64·x64, win32-x64; 26.9~45.9 MB), 소스 `tar.gz`(13.4 MB), 체크섬 10개, `release-manifest.json`. 자산 다운로드 수 합계는 1,633회, 화면 표시 주제는 `agent-framework`·`ai-agent`·`mcp`·`personal-ai-assistant`·`self-hosted`·`openclaw` 등 20개입니다.

## 프로젝트 소개: "가벼운 개인 에이전트"라는 포지션

### 만든 곳과 사람 — HKUDS와 관리자 2인

HKUDS는 홍콩대학교의 **Data Intelligence Lab@HKU**입니다. GitHub 조직 설명이 "✨Data Intelligence Lab@HKU✨", 위치가 Hong Kong, 공개 저장소가 93개입니다. nanobot의 관리자는 README에 두 사람으로 적혀 있습니다.

- **Xubin Ren**(`re-bin`) — 홍콩대학교 박사과정, HKUDS 소속
- **Yongru Cheng**(`chengyongru`) — 커밋 2,128개로 두 번째로 많은 기여자

`pyproject.toml`의 패키지 이름은 `nanobot-ai`, 설명은 **"A lightweight personal AI assistant framework"**, 분류는 아직 **`Development Status :: 3 - Alpha`** 입니다. 별 5만 개를 넘긴 프로젝트가 스스로를 알파 단계로 표기하고 있다는 점은, 변동 폭이 큰 프로젝트라는 신호로 읽어야 합니다.

저장소의 `LICENSE`는 MIT이고 저작권 줄은 **"Copyright (c) 2025-present Xubin Ren and the nanobot contributors"** 입니다(저장소 자체의 공개일은 2026-02-01입니다). 저장소 깃발로 쓰는 마스코트는 고양이입니다 — `nanobot --version`을 치면 **`🐈 nanobot v0.5.1`** 이 찍힙니다.

### 2026년 한 해 동안 무엇이 바뀌었나

릴리스 25개의 타임라인에서 굵직한 줄기만 추리면 이렇습니다.

- **2026-02~06, v0.1.x**: 초기 개발. 이 기간에 보안 권고가 집중적으로 나왔습니다(아래 "보안 권고" 절 참고).
- **2026-07-25 v0.3.0 · 2026-09-15 v0.3.5**: 3만 자가 넘는 릴리스 노트가 붙는 등 기능이 빠르게 불어났습니다.
- **2026-10-28 v0.4.0**: 대화 이력과 브라우저 트랜스크립트를 **SQLite**로 옮기고, 기존 JSONL 대화를 가져오는 기능, 앱 안에서 업데이트 확인·설치·재시작(사용자 확인 후), **원격 인스턴스** 연결, 터미널의 Mermaid 다이어그램 보기를 넣었습니다.
- **2026-11-06 v0.4.1**: TLS 인증서 검증, 샌드박스 셸 실행·워크스페이스 권한 버그 수정, 파일 컨텍스트 그래프(파일 미리보기·로컬 Markdown 링크) 추가.
- **2026-11-21 v0.4.2**: SSH로 원격 게이트웨이 연결(Windows 호스트 포함), 앱 카탈로그 정리, **Dream이 자세한 지식을 Markdown 위키로 정리**하는 기능(#4477). 같은 릴리스에서 **독립 API 서버(`nanobot serve`, `/v1` 엔드포인트, `nanobot-api` Compose 서비스)가 폐기**됐습니다.
- **2026-12-07 v0.5.0 "Brand New Day"**: 브라우저 작업대 개편 — **Chats**(진행 중·읽지 않은 답장 상태 표시, 기기 간 대화 순서 동기화), **최대 4개 토픽 분할 패널**, **이전 메시지를 고쳐 다시 보내기**(Edit and resend), **새 설치는 제한된 워크스페이스 접근(Restricted)이 기본**, MCP 서버의 도구를 **필요할 때 발견(on-demand discovery)**, 프로젝트의 `.agents/skills/`·`~/.agents/skills/` 스킬 인식. 릴리스 노트는 로컬 리눅스 벤치마크(**저장된 대화 1,063개, 16개 반환**)에서 활성 세션 목록 요청 중앙값이 **3,123 ms → 42 ms(콜드)**, **74 ms → 5.1 ms(웜)** 로 줄었다고 적습니다(릴리스 노트 주장이며 이 글에서 재현하지 않았습니다). 파일 편집 도구 `edit_file`은 **`apply_patch`** 로 바뀌었습니다.
- **2026-12-14 v0.5.1**: 긴 대화에서 **도구 호출 사이의 안정적인 프롬프트 재사용**, 복구 체크포인트 기록 축소, 오프라인용 `cl100k_base` 토크나이저 내장, **WebUI 재연결 시 진행 중 답장 복원**, 스트리밍 코드 줄 번호, 모바일 좁은 화면·회전 처리, TUI 유휴 시 불필요한 다시 그리기 제거, MCP가 도구 출력 오류 때문에 재연결하던 문제 수정.

### v0.5.1의 가장 중요한 문장 — "옛 JSONL 이력은 이제 읽지 않는다"

v0.5.1 릴리스 노트의 업그레이드 안내는 꽤 단호합니다. **"0.5.1 leaves old JSONL files untouched but no longer reads them. Old per-feature proxy URLs are ignored without warning"** — 옛 JSONL 이력 파일은 건드리지 않지만 **더 이상 읽지 않고**, 기능별 프록시 URL도 경고 없이 무시합니다. 이력이 아직 JSONL에 있다면 **0.5.0을 먼저 거쳐 SQLite로 옮겨야 하고**, 그마저도 **업그레이드 전에 뜬 백업 사본 위에서** 하라고 적혀 있습니다. "0.5.0으로 마이그레이션을 놓쳤다면 업그레이드 전 백업의 복사본에 0.5.0을 쓰라, 새 데이터베이스에는 절대 쓰지 말라"는 문장까지 있습니다.

## 주요 기능 지도 — 무엇을 할 수 있나

| 영역 | 기능 | 한 줄 설명 |
| :--- | :--- | :--- |
| 브라우저 작업대 | **WebUI** | `nanobot webui`로 `127.0.0.1:8765`에 뜨는 작업 공간. 영구 토픽·임시 대화, **최대 4개 토픽 분할 패널**, `@`로 다른 토픽 참조, `!`로 셸 명령 직접 실행, 이미지·PDF·Office 문서·동영상 첨부(동영상은 1개 20 MiB까지, 내용 분석은 아직 불가), 음성 입력, 이미지 생성, 추론·도구 호출·파일 diff·토큰/캐시 사용량·파일 그래프 표시 |
| 터미널 | **TUI · CLI · ACP** | `nanobot`은 대화형 터미널 UI, `nanobot agent -m "..."`는 한 줄 실행, `nanobot acp`는 **Agent Client Protocol** 클라이언트(로컬 stdio, ACP v1 또는 v2 Preview)에서 nanobot을 에이전트로 씀 |
| 채팅 앱 | **채널 18종**(+ WebSocket) | 설치된 v0.5.1의 `nanobot plugins list` 실측: Telegram·Discord·Slack·Feishu·WeChat(weixin)·WeCom·WhatsApp·WhatsApp Agent Platform·QQ·Napcat(OneBot v11)·DingTalk·Matrix·Mattermost·Microsoft Teams(MVP, DM만)·Signal·Linear·Email·Mochat·WebSocket. 대기 응답 **페어링 코드**, `allowFrom` 허용 목록, 그룹 정책 |
| 모델 | **제공자 45개**(기본 config 실측) | 클라우드(Anthropic·OpenAI·Gemini·DeepSeek·OpenRouter·xAI·Mistral·Zhipu·Moonshot·MiniMax·Qwen/DashScope 등), **OAuth 구독**(OpenAI Codex·xAI Grok·GitHub Copilot), 로컬(Ollama·vLLM·LM Studio·OVMS·Atomic Chat), 게이트웨이(OpenRouter·OrcaRouter·Eden AI·AIHubMix·SiliconFlow 등). 명명된 모델 프리셋과 `fallbackModels` 폴백 |
| 도구 | 파일·셸·웹 | 파일 읽기/쓰기/`apply_patch`, 셸 실행(`tools.exec`, 기본 최대 실행 3,600초·유휴 300초), 웹 검색(기본 DuckDuckGo, `ddgs`)·웹 가져오기(Jina Reader 기본 사용), 이미지 생성, 음성 전사(기본 Groq), PDF·DOCX·XLSX·PPTX 텍스트 추출 |
| 확장 | **MCP** | stdio·HTTP·SSE MCP 서버를 앱 화면에서 추가. 문서 기준 **내장 프리셋 133개**(호스팅 109 + 로컬 24, Notion·Linear·Stripe·GitHub·Playwright·Figma·Google Workspace·Microsoft 365·Supabase 등) |
| 확장 | **스킬·플러그인·CLI 앱** | 내장 스킬(예: 설치된 문서를 읽어 설정을 안내하는 `nanobot-document`), 스킬 마켓(skills.sh는 Node.js/`npx`, SkillHub는 `npx` 불필요), 프로젝트의 `.agents/skills/`·`~/.agents/skills/` 자동 인식, 워크스페이스 `plugins/`의 **Agent Plugins**(스킬·MCP 묶음), 호스트 명령줄 도구 어댑터 **CLI Apps**(제공자 API 키 없이 제한 환경에서 실행) |
| 기억 | **메모리 4계층 + Dream** | 활성 대화 → 대화 요약(`memory/history.jsonl`) → 상주 기억(`SOUL.md`·`USER.md`·`memory/MEMORY.md`) → 지식 위키(`memory/wiki/`). `/compact` 요약, **Dream**이 새 요약을 검토해 상주 기억·위키를 고치고 **워크스페이스 Git으로 버전 관리** |
| 자동화 | **예약·트리거·백그라운드 체크** | 1회 날짜·반복 간격·cron(IANA 시간대 지원), 로컬 트리거(`nanobot trigger`), 조용한 조건 감시("변화 있을 때만 알림"), WebUI **Automations** 화면, 옛 `HEARTBEAT.md`는 30분 간격 백그라운드 체크로 한 번 가져옴 |
| 개발 연동 | **Python SDK · Langfuse** | `from nanobot import Nanobot`의 비동기 SDK(`Nanobot.from_config()`, 스트리밍 이벤트·세션·훅), 선택 기능으로 Langfuse 관측성 연동 |
| 배포 | Docker·서비스·호스팅 | Docker Compose(저장소 `Dockerfile` 빌드, 비루트 UID 1000, `bwrap` 사전 설치), `nanobot gateway install-service`(systemd 사용자 서비스·macOS LaunchAgent), Render 블루프린트(유료 Starter·1 GB 디스크 필요), 원격 인스턴스 페어링 |

## 시스템 아키텍처 — 게이트웨이 하나, 세 가지 창구

README·`docs/webui.md`·`docs/deployment.md`·`docs/configuration.md`와 실측 기본값을 합치면 실행 모습은 이렇습니다.

```text
브라우저 WebUI   http://127.0.0.1:8765  ─┐
터미널 TUI / CLI / ACP(로컬 stdio)        ─┼─▶ nanobot gateway (Python 프로세스)
메신저 채널 18종(플러그인) · 로컬 트리거 ─┘        ├─ 헬스/상태 포트 127.0.0.1:18790
                                                  ├─ 에이전트 런타임: 세션 · 도구 · 스킬 · 서브에이전트
                                                  ├─ 모델 제공자(클라우드 / OAuth / 로컬)
                                                  ├─ 자동화(cron·트리거) · Heartbeat
                                                  └─ 메모리 · Dream(워크스페이스 Git)

~/.nanobot/config.json      제공자·모델·채널·도구·게이트웨이 설정
~/.nanobot/workspace/       AGENTS.md · HEARTBEAT.md · SOUL.md · USER.md
                            memory/MEMORY.md · memory/history.jsonl · memory/wiki/ · prompts/ · skills/
~/.nanobot/sessions/        대화 이력(SQLite, v0.4.0부터)
```

`nanobot onboard`를 실제로 실행했을 때 만들어진 워크스페이스는 다음과 같았습니다(실측).

```text
~/.nanobot/config.json
~/.nanobot/workspace/AGENTS.md        (178 B, 워크스페이스 지시)
~/.nanobot/workspace/HEARTBEAT.md     (836 B)
~/.nanobot/workspace/SOUL.md          (410 B, 에이전트 말투·원칙)
~/.nanobot/workspace/USER.md          (842 B, 사용자 프로필 서식)
~/.nanobot/workspace/memory/MEMORY.md (408 B, 장기 기억 서식)
~/.nanobot/workspace/memory/history.jsonl
~/.nanobot/workspace/prompts/README.md
~/.nanobot/workspace/skills/
~/.nanobot/workspace/.git/            (워크스페이스 자체가 Git 저장소)
```

### 기본 설정값 (v0.5.1 `onboard` 직후 `config.json` 실측)

| 항목 | 기본값 | 비고 |
| :--- | :--- | :--- |
| `agents.defaults.model` | `anthropic/claude-opus-4-5` | `provider: auto`, `maxTokens 8192`, 컨텍스트 200,000 토큰 |
| `agents.defaults.timezone` | `Asia/Seoul`(자동 감지) | `timezoneMode: auto` |
| `agents.defaults.maxToolIterations` | `200` | 최대 동시 서브에이전트 `4`, 도구 결과 최대 문자 `16,000` |
| `agents.defaults.idleCompactAfterMinutes` | `15` | 유휴 시 자동 요약 |
| `agents.defaults.dream` | `enabled: true`, `intervalH: 2` | Dream 주기 |
| `gateway` | `host 127.0.0.1`, `port 18790`, `heartbeat.enabled true`(1,800초) | 상태 포트는 지역 바인딩 |
| `tools.restrictToWorkspace` | **`true`** | `onboard`·WebUI 설정·Docker 부트스트랩이 프로필 생성 시 켬(문서) |
| `tools.exec` | `maxRuntime 3600`, `idleTimeout 300`, `sandbox ""` | **샌드박스는 기본 비어 있음** |
| `tools.web` | 검색 `duckduckgo`(결과 5개), 가져오기 `useJinaReader true` | 외부 서비스 호출 포함 |
| `channels` | 채널 항목 19개(모두 `enabled: false`, `websocket` 예외) | `websocket`은 WebUI용 |

### 포트와 접근 경로

| 포트 | 무엇 | 기본 바인딩 |
| :--- | :--- | :--- |
| **8765** | WebUI·WebSocket 채널 | `127.0.0.1`(로컬만). LAN 공개는 `0.0.0.0` + `tokenIssueSecret` 필요 |
| **18790** | 게이트웨이 헬스·상태 | `127.0.0.1` |
| 5173 | Vite 개발 서버(`nanobot webui --dev`) | 소스 개발 전용 |

## 리소스 요구사항 — "가볍다"는 말의 실제 크기

| 항목 | 값 | 출처 |
| :--- | :--- | :--- |
| Python | **3.11 이상**(pyproject `requires-python >=3.11`) | pyproject·README |
| Node.js / Bun | **패키지 설치에는 불필요**(WebUI·TUI 번들 포함). 소스의 TUI는 Bun 1.3.x/1.4.x를 쓰고, 없으면 캐시 런타임이나 다운로드 사용 | README·quick-start |
| 배포 휠 크기 | v0.5.1 `manylinux_2_17_x86_64` **59.7 MB**, macOS arm64 40.6 MB, win_amd64 58.8 MB | 릴리스 자산 |
| 설치 후 크기(실측) | `.venv` 전체 **368 MB**(패키지 디렉터리 224개), `site-packages/nanobot` **162 MB** | 이 글 실측(Python 3.12.16, 리눅스 x86_64) |
| Docker Compose | 기본 상한 **CPU 1개·메모리 1 GB**(예약 0.25 CPU·256 MB), 이미지에 `NANOBOT_CHANNELS` 기본 `whatsapp` 포함해 빌드 | `docker-compose.yml` |
| Render | **유료 Starter 플랜**(영구 디스크 필요) + 1 GB 디스크 | docs/deployment.md |
| 샌드박스 | Linux **bubblewrap(`bwrap`)**, macOS **`sandbox-exec`(Seatbelt)**. 공식 Docker 이미지에는 `bwrap` 사전 설치. **Windows는 OS 셸 샌드박스 없음** | SECURITY.md·configuration.md |

- 설정 파일 하나에 제공자·채널·도구가 다 들어가고, 채널은 필요할 때만 `nanobot plugins enable telegram`처럼 채널 이름을 붙여 켜는 구조입니다. "일단 띄워서 모델 한 개 붙이기"까지의 부하는 작지만, **채널 18종을 다 켜면 그만큼 SDK 의존성이 따라옵니다**(채널별 매니페스트 의존성 설치).
- 폐쇄망이라면 PyPI 휠(또는 Docker 이미지) + 로컬 모델(Ollama·vLLM·LM Studio) 조합이 가능하지만, **기본 웹 검색·가져오기가 외부 서비스(DuckDuckGo, Jina Reader)** 를 쓰므로 `tools.web`을 끄거나 사내 대체로 바꿔야 합니다.

## 어떻게 쓰는지 (설치부터 채널·MCP·자동화까지)

> 아래 명령은 README·`docs/quick-start.md`·`docs/webui.md`·`docs/chat-apps.md`·`docs/deployment.md`를 대조해 정리했고, **CLI 부분은 v0.5.1을 실제로 설치해 실행한 결과**로 확인했습니다. WebUI·게이트웨이 상주·Docker는 실행하지 못해 문서 기준입니다.

### 1) 설치 — 한 줄 스크립트, 또는 `uv`·`pip`

```bash
# 공식 설치 스크립트 (macOS / Linux) — 격리된 환경을 만들고 로컬 데스크톱이면 WebUI를 자동으로 엽니다
curl -fsSL https://raw.githubusercontent.com/HKUDS/nanobot/main/scripts/install.sh | sh

# Windows PowerShell
irm https://raw.githubusercontent.com/HKUDS/nanobot/main/scripts/install.ps1 | iex

# uv (이 글에서 실제로 쓴 방법)
uv tool install nanobot-ai        # 또는: uv venv && uv pip install nanobot-ai==0.5.1
nanobot webui

# pip (가상환경 안에서)
python -m pip install nanobot-ai
nanobot webui
```

- 설치 스크립트는 먼저 `--dry-run`으로 내용을 미리 볼 수 있습니다(`sh -s -- --dry-run`).
- 공식 설치본은 **백그라운드 게이트웨이**로 돌아 브라우저나 터미널을 닫아도 살아 있고, `nanobot gateway status | logs | restart | stop`으로 관리합니다. `uv`·`pip` 설치라면 `nanobot webui --detach` 또는 `nanobot gateway --background`가 필요합니다.
- README는 **`main`을 따라가고 설치 스크립트는 최신 안정 릴리스(v0.5.1)를 설치**한다고 명시합니다. 문서 첫머리에도 "이 문서는 최신 개발 버전 기준"이라는 안내가 있습니다.

### 2) 첫 실행 — WebUI에서 모델 붙이기

1. 설치 스크립트가 브라우저를 열었다면 그대로 이어가고, 아니면 `nanobot webui`를 실행합니다(기본 `http://127.0.0.1:8765`).
2. **Settings → Models → New preset**에서 제공자를 고르고(API 키 입력 또는 OAuth 로그인) 모델 ID를 선택합니다.
3. 워크스페이스 폴더를 고르고 `Hello!`를 보냅니다. 답장이 오면 설정이 끝난 것입니다.
4. 서버·SSH처럼 브라우저가 없으면 터미널에서 `nanobot onboard --wizard`로 같은 설정을 합니다. 대화 중에는 `/config`로 설정을 다시 엽니다.

```bash
nanobot status                      # 모델 요청 없이 Config·Workspace·모델 상태 확인
nanobot agent -m "Hello!"           # 터미널 한 줄 테스트
nanobot                             # 대화형 TUI (Enter 전송, Shift+Enter/Ctrl+J 줄바꿈, Tab은 답장 중 메시지 예약)
```

손으로 설정한다면 `~/.nanobot/config.json`에 제공자와 명명된 모델 프리셋을 합쳐 넣습니다(문서의 최소 예시).

```json
{
  "providers": {
    "custom": { "apiKey": "${PROVIDER_API_KEY}", "apiBase": "https://api.example.com/v1" }
  },
  "modelPresets": {
    "primary": { "provider": "custom", "model": "model-id-from-your-provider" }
  },
  "agents": { "defaults": { "modelPreset": "primary" } }
}
```

- API 키는 `config.json`에 그대로 적지 말고 **`${VAR}` 환경 변수 참조**가 권장됩니다(SECURITY.md).
- 원격 서버의 WebUI는 SSH 터널로 접는 것이 가장 단순합니다.

```bash
# 서버에서
nanobot webui --no-open
# 내 PC에서
ssh -N -L 127.0.0.1:8765:127.0.0.1:8765 user@SERVER
# 서버가 출력한 로그인 링크 전체(http://127.0.0.1:8765/#... 의 # 이하 포함)를 열 것
```

### 3) 채팅 앱(채널) 연결

```bash
nanobot plugins list                     # 켤 수 있는 채널·기능 목록 (실측)
nanobot plugins enable telegram          # 채널 하나를 켜면 매니페스트 의존성을 설치
nanobot channels status                  # 채널 활성 상태 (실측)
nanobot channels login whatsapp          # WhatsApp·WeChat 등 QR/대화형 로그인
nanobot gateway                          # 게이트웨이 상주 시작 (채널은 게이트웨이가 있어야 동작)
```

- WebUI의 **Channels** 화면에서 플랫폼을 검색해 자격 증명·QR 흐름을 따라가는 것이 정석이고, 원격 브라우저에서는 기본적으로 패키지 설치를 막아 둡니다(`tools.webuiAllowRemotePackageInstall`).
- **접근 제어**: 채널마다 `allowFrom` 허용 목록 또는 **페어링 코드**(첫 DM에 코드가 오면 `/pairing approve` 뒤에 코드를 붙여 승인)를 씁니다. 빈 `allowFrom`은 **모두 거부**이고(0.1.4.post4부터), `["*"]`만이 전체 허용입니다. Slack·Mattermost의 DM은 기본이 열림 정책이므로 `dm.policy: "allowlist"`를 직접 설정하라는 안내가 보안 가이드에 있습니다.

### 4) MCP·스킬·플러그인 붙이기

- **Apps → MCP**: stdio·HTTP·SSE 서버를 추가하거나 내장 프리셋 133개(문서 기준)에서 고릅니다. 원격 HTTP/SSE 서비스가 프록시를 요구하면 **Settings → Advanced → Shared proxy**를 먼저 설정합니다.
- **Skills**: 설치된 스킬을 켜고 끄거나, 스킬 마켓(skills.sh — Node.js/`npx` 필요, SkillHub — `npx` 불필요)에서 설치합니다. 프로젝트의 `.agents/skills/`와 게이트웨이의 `~/.agents/skills/`도 인식합니다(v0.5.0).
- **Agent Plugins**: 워크스페이스 `plugins/` 아래 로컬 패키지(스킬·MCP 묶음)입니다. 문서는 "플러그인은 nanobot과 **같은 OS 권한**으로 실행되며 선언된 권한은 설명일 뿐 샌드박스가 아니다 — 신뢰하는 것만 설치하라"고 못 박습니다.
- 첫 설정을 채팅으로 맡길 수 있습니다. 내장 `nanobot-document` 스킬을 켜 두면 설치 버전에 포함된 문서를 읽고 설정을 안내합니다. 예: `$nanobot-document Explain how sessions, workspaces, and memory relate in this installation.`

### 5) 자동화 — 예약 작업과 로컬 트리거

- 예약 작업은 **결과를 받고 싶은 채팅(토픽·채널)에서 그냥 말로** 만듭니다. *"Every weekday at 9am, check open pull requests and summarize blockers here."* / *"Tomorrow at 4pm, remind me to send the release notes."*
- 조건 감시도 됩니다. *"Every 30 minutes, check the weather in Vancouver, BC. Only notify me here if a storm warning is in effect."* — 보고할 게 없으면 그 채팅은 조용합니다.
- **로컬 트리거**는 스크립트·CI·웹훅에서 작업을 시작합니다. 대상 채팅에서 `/trigger PR review`로 만들면 `nanobot trigger trg_8K4P2Q9X "Review PR #4502"` 같은 명령이 나오고, `generate-report | nanobot trigger trg_8K4P2Q9X`처럼 표준 입력도 넘길 수 있습니다.
- 예약 실행은 **원래 대화 이력을 싣지 않은 새 백그라운드 채팅**에서 돌기 때문에, 지시문에 필요한 맥락을 다 적어야 합니다.
- WebUI **Automations**에서 상태별 필터(All·Active·Disabled·Needs attention), 검색(`chat:WeChat`, `status:paused` 등), 즉시 실행·일시중지·이름 변경·삭제를 합니다.

### 6) 메모리 확인·관리

```text
/compact                 현재 대화를 지금 요약 (대화 이력은 그대로 보임)
/dream                   Dream 정리 지금 실행
/dream-log               마지막 Dream 변경 보기 (/dream-log 뒤에 커밋 해시로 특정 변경)
/dream-restore           최근 버전 목록 (/dream-restore 뒤에 커밋 해시로 그 이전 상태로 복원)
/dream-prompt init       워크스페이스에 prompts/dream.md 편집본 생성
```

- "기억해 둬"라고 말하면 쓰기 권한이 있는 채팅에서는 즉시 메모리 파일을 고칠 수 있지만, 문서는 **에이전트의 "알겠어, 기억할게"가 곧 저장을 보장하지는 않는다**고 솔직하게 적어 두었습니다. 어느 파일이 바뀌었는지 물어 새 토픽에서 확인하라고 합니다.
- Dream은 `nanobot gateway`가 돌 때만 돕니다. 주기는 `agents.defaults.dream.intervalH`(기본 2시간) 또는 cron, 전용 모델은 `modelOverride`로 바꿉니다.

### 7) Python SDK

```python
import asyncio
from nanobot import Nanobot

async def main() -> None:
    async with Nanobot.from_config() as bot:      # ~/.nanobot/config.json·workspace 재사용
        result = await bot.run("What time is it in Tokyo?")
    print(result.content)

asyncio.run(main())
```

SDK는 같은 게이트웨이·워크스페이스·세션·메모리를 쓰는 비동기 런타임입니다(문서 기준).

### 8) Docker Compose

```bash
git clone https://github.com/HKUDS/nanobot.git
cd nanobot
export NANOBOT_WEB_TOKEN="$(openssl rand -hex 32)"   # 첫 기동 전에 직접 정하길 권장
docker compose up -d
docker compose logs
# 브라우저에서 http://<호스트>:8765 → 비밀번호 입력 후 Settings → Models
curl --fail http://127.0.0.1:18790/health
```

- 공식 안내는 "**저장소의 `Dockerfile`로 직접 빌드**하고, Docker Hub의 서드파티 이미지는 유지보수되지 않는다"고 적습니다. 이미지에는 `NANOBOT_CHANNELS`(기본 `whatsapp`)를 넣어 채널 의존성을 미리 설치합니다.
- `docker-compose.yml`은 `8765`를 **모든 인터페이스에 게시**하고 `18790`만 `127.0.0.1`에 묶습니다. 방화벽이나 SSH 터널로 8765를 좁히라는 것이 문서의 조언입니다.

### 9) 업그레이드할 때 꼭 읽을 것

- 수동 업그레이드 전에는 **nanobot을 멈추고 설정·데이터·워크스페이스를 백업**합니다. 원래 설치 방식(설치 스크립트·`uv tool`·`pipx`·Compose·데스크톱 앱 업데이터)과 같은 방식으로 올립니다. **번들 데스크톱 앱은 pip/uv로 업데이트하는 대상이 아닙니다.**
- **0.5.1은 옛 JSONL 대화 이력을 읽지 않습니다.** JSONL·기능별 프록시를 쓰던 설치는 **0.5.0을 먼저 거쳐** 마이그레이션한 뒤 0.5.1로 올립니다.
- v0.5.0에서 `edit_file` 도구가 **`apply_patch`** 로 바뀌었습니다. v0.4.2에서 **독립 API 서버(`nanobot serve`, `/v1`)가 폐기**되어 드롭인 HTTP 대체가 없습니다(복원 요청 이슈 #7718이 열려 있습니다).

### v0.5.1 CLI 실제 실행 결과 (리눅스 x86_64, Python 3.12.16, 2026-12-31 19:10 KST)

```text
$ nanobot --version
🐈 nanobot v0.5.1

$ nanobot --help
Commands: update, acp, onboard, trigger, webui, agent, status, remote,
          gateway, channels, plugins, provider

$ nanobot plugins list
┏━━━━━━━━━━━━━━━━┳━━━━━━━━━┳━━━━━━━━━┓
┃ Name           ┃ Type    ┃ Enabled ┃
┡━━━━━━━━━━━━━━━━╇━━━━━━━━━╇━━━━━━━━━┩
│ azure          │ feature │ no      │
│ bedrock        │ feature │ no      │
│ dingtalk       │ channel │ no      │
│ discord        │ channel │ no      │
│ email          │ channel │ no      │
│ feishu         │ channel │ no      │
│ langfuse       │ feature │ no      │
│ linear         │ channel │ no      │
│ matrix         │ channel │ no      │
│ mattermost     │ channel │ no      │
│ mochat         │ channel │ no      │
│ msteams        │ channel │ no      │
│ napcat         │ channel │ no      │
│ olostep        │ feature │ no      │
│ qq             │ channel │ no      │
│ signal         │ channel │ no      │
│ slack          │ channel │ no      │
│ telegram       │ channel │ no      │
│ websocket      │ channel │ yes     │
│ wecom          │ channel │ no      │
│ weixin         │ channel │ no      │
│ whatsapp       │ channel │ no      │
│ whatsapp_agent │ channel │ no      │
└────────────────┴─────────┴─────────┘            ← 채널 19개 항목 + 기능 4개

$ nanobot status            # onboard 전
Config: .../.nanobot/config.json ✗
Workspace: .../.nanobot/workspace ✗
Agent: ✗ configuration file not found
  WebUI: run nanobot webui --config "..." → Settings → Models
  CLI:   run nanobot onboard --wizard --config "..."

$ nanobot onboard
✓ Created config at .../.nanobot/config.json
  Created HEARTBEAT.md / AGENTS.md / USER.md / SOUL.md / memory/MEMORY.md
  Created prompts/README.md / memory/history.jsonl
✓ nanobot is ready. Run: nanobot webui

$ nanobot agent -m "Hello!" --no-markdown     # 모델 API 키 없이 실행
Agent cannot start: No provider is configured for model
'anthropic/claude-opus-4-5'.
Complete provider/model setup: ... (WebUI 또는 onboard --wizard 안내)
```

- `nanobot channels status`는 새 설치 직후 **16행**(DingTalk·Discord·Email·Feishu·Linear·Mattermost·Mochat·Microsoft Teams·Napcat·QQ·Signal·WebSocket·WeCom·WeChat·WhatsApp·WhatsApp Agent Platform)을 보여 줬고 WebSocket만 `✓`였습니다. `plugins list`·`config.json`에는 Telegram·Slack·Matrix도 있는데 이 표에는 보이지 않았습니다(플러그인 미설치 상태와 관련된 것으로 보이나 원인은 문서로 확인하지 못했습니다).
- `nanobot gateway --help`에는 `status·logs·stop·restart·install-service·uninstall-service`, `nanobot webui --help`에는 `--port`·`--gateway-port`·`--no-open`·`--detach`·`--yes`·`--dev`가 있었습니다. `nanobot provider --help`에는 `login`·`logout`(OAuth 제공자용)이 있었습니다.
- 설치된 `.venv`는 368 MB, 그중 `site-packages/nanobot`이 162 MB(이미지·WebUI 번들 포함), `site-packages` 하위 항목 224개였습니다. 이 환경에는 Docker가 없어 Compose는 실행하지 못했습니다.

## 지금의 한계 — 열린 이슈·공개 보안 권고·문서에서 읽는 것

2026-12-31 19:10 KST 기준 **열린 이슈 220개, 열린 PR 224개**입니다. 열린 이슈 220개를 만든 달로 나누면 **2026년 12월 53개(24%)**, 11월 24개, 3월 41개, 2월 21개 순입니다. 라벨은 `enhancement` 43, `bug` 19, `stale` 12, `priority: p2` 11, `feature request` 9개입니다. 최근 이슈는 UI 다듬기 요청과 함께 **권한 경계·보안 관련 보고**가 눈에 띕니다.

| 이슈 | 올라온 날 | 요약 |
| :--- | :--- | :--- |
| [#7782](https://github.com/HKUDS/nanobot/issues/7782) | 12-31 | (버그) `ExecTool`의 `deny_patterns`·`allow_patterns`에 **대문자가 들어가면 절대 매칭되지 않음**(명령은 소문자로 비교) |
| [#7773](https://github.com/HKUDS/nanobot/issues/7773) | 12-31 | (버그) `fork_session()`이 `Session.policy`(`disabled_tools`·`persist`·`log_content`)를 잃음 |
| [#7771](https://github.com/HKUDS/nanobot/issues/7771) | 12-30 | (버그) Chat Completions 어댑터가 도구 메시지에 `name`을 붙여 엄격한 게이트웨이가 스트리밍에서 400 |
| [#7673](https://github.com/HKUDS/nanobot/issues/7673) | 12-28 | `web_fetch`가 `maxChars`로 자르기 전에 **응답 본문을 크기 제한 없이 버퍼링** |
| [#7621](https://github.com/HKUDS/nanobot/issues/7621) | 12-26 | (버그) 유휴 요약(idle compaction)이 실패한 세션을 백오프 없이 매 스캔 재시도 |
| [#7618](https://github.com/HKUDS/nanobot/issues/7618) | 12-26 | (버그) `memory/history.jsonl`의 잘못된 UTF-8 바이트 하나가 Dream 이력 읽기·추가를 막음 |
| [#7515](https://github.com/HKUDS/nanobot/issues/7515) | 12-22 | 제한(Restricted) WebUI 세션이 `AGENTS.md`를 고쳐 다음 Full 세션이 워크스페이스 밖에 쓰게 만들 수 있음 |
| [#7514](https://github.com/HKUDS/nanobot/issues/7514) | 12-22 | `exec_session` 입력이 `restrictToWorkspace`가 막는 셸 명령을 실행 |
| [#7511](https://github.com/HKUDS/nanobot/issues/7511) | 12-22 | `run_cli_app`의 경로 인자가 `restrictToWorkspace`를 우회 |
| [#7510](https://github.com/HKUDS/nanobot/issues/7510) | 12-22 | 제한 채팅이 `send_session_message`로 Full 권한 세션을 구동할 수 있음 |
| [#7365](https://github.com/HKUDS/nanobot/issues/7365) | 12-15 | (버그) OpenAI 호환 어댑터가 도구 메시지에 `image_url` 블록을 보냄 |
| [#7356](https://github.com/HKUDS/nanobot/issues/7356) | 12-15 | WeCom 답장·예약 보고가 속한 메시지가 아니라 **가장 최근 캐시된 메시지에 답장으로** 발송 |

최근 닫힌 이슈도 회전이 빠릅니다. 다만 #7510·#7511·#7514·#7515 같은 **권한 경계 우회 보고 4건이 12월 22일에 한꺼번에** 올라와 있고 #7782(대문자 패턴 미매칭)처럼 방어 규칙 자체의 버그도 남아 있습니다. "제한 모드"를 켰다고 해서 완전히 안전하다고 가정하면 안 되는 단계입니다.

### 공개 보안 권고 8건 — 치명적 2건 포함

GitHub Security Advisories에 공개된 권고는 **8건**이고, 심각도는 **치명적(critical) 2건 + 높음(high) 6건**입니다.

| GHSA | CVE | 심각도(CVSS) | 공개일 | 요약 (영향 범위) |
| :--- | :--- | :--- | :--- | :--- |
| [GHSA-g6cf-xjwr-pm77](https://github.com/HKUDS/nanobot/security/advisories/GHSA-g6cf-xjwr-pm77) | CVE-2026-31977 | 치명적 | 2026-03-11 | `is_allowed` 권한 우회 — 파이프 문자로 구분한 발신자 ID 주입 (0.1.4.post3 미만) |
| [GHSA-vc5v-6vwm-wf9m](https://github.com/HKUDS/nanobot/security/advisories/GHSA-vc5v-6vwm-wf9m) | 없음(ZDI-CAN-29369) | 치명적(9.3) | 2026-09-02 | WebFetch 서버 사이드 요청 위조(SSRF) (0.3.0 미만) |
| [GHSA-4gmr-2vc8-7qh3](https://github.com/HKUDS/nanobot/security/advisories/GHSA-4gmr-2vc8-7qh3) | CVE-2026-33654 | 높음 | 2026-03-27 | 이메일 폴링을 통한 **제로클릭 간접 프롬프트 인젝션과 인증 우회** (0.1.4.post5 이하) |
| [GHSA-v5j3-4q66-58cf](https://github.com/HKUDS/nanobot/security/advisories/GHSA-v5j3-4q66-58cf) | CVE-2026-35589 | 높음(8.0) | 2026-04-14 | WhatsApp 브리지의 교차 사이트 WebSocket 하이재킹(CSWSH) (0.1.4.post6 이하) |
| [GHSA-3f63-vcp3-hvqr](https://github.com/HKUDS/nanobot/security/advisories/GHSA-3f63-vcp3-hvqr) | CVE-2026-48716 | 높음(8.7) | 2026-05-24 | WhatsApp 문서 `fileName` 미검증으로 경로 순회 → **임의 파일 쓰기** (브리지 0.1.5.post3 이하) |
| [GHSA-5v87-m222-qr94](https://github.com/HKUDS/nanobot/security/advisories/GHSA-5v87-m222-qr94) | CVE-2026-121864 | 높음(8.5) | 2026-11-08 | 호출자가 고른 셸 실행 파일을 통한 **샌드박스 탈출** (0.2.1 이상 ~ 0.4.1 미만) |
| [GHSA-hg87-wf6q-3m38](https://github.com/HKUDS/nanobot/security/advisories/GHSA-hg87-wf6q-3m38) | CVE-2026-121865 | 높음(7.6) | 2026-11-08 | 일반 WebSocket 클라이언트가 설정된 권한 밖의 워크스페이스를 고를 수 있음 (0.3.5 이상 ~ 0.4.0 이하) |
| [GHSA-mxwj-93g9-cc5r](https://github.com/HKUDS/nanobot/security/advisories/GHSA-mxwj-93g9-cc5r) | 없음 | 높음 | 2026-11-08 | OpenAI Codex 제공자가 TLS 인증서 검증 없이 재시도 (0.1.4 이상 ~ 0.4.0 이하) |

- 8건 모두 GitHub 권고 필드의 **수정 버전(`first_patched_version`)은 비어 있습니다**(none). 영향 범위의 상한으로 보면 2026년 11월 8일 권고 3건은 **v0.4.1·v0.4.2 이후**에서 정리된 것으로 읽히고, 0.3.0 미만을 가리키는 SSRF 권고도 v0.3.0 이후 버전이 대상입니다. 즉 **현재 v0.5.1은 알려진 권고의 영향 범위 밖**에 있지만, "어느 버전에서 고쳤다"를 권고만으로 확인할 수는 없습니다.
- SECURITY.md는 취약점 신고 절차와 함께 **알려진 한계**를 스스로 적어 둡니다: 요청 속도 제한 없음, `config.json`의 API 키 평문 저장, 세션 만료 관리 없음, 명령 필터는 뻔한 위험 패턴만 차단, 감사 로그 제한. 문서의 최종 갱신일은 **2026-07-21**로, 그 뒤의 기능(Chats·분할 패널·원격 인스턴스·MCP 발견)을 반영하지 않은 부분이 있습니다.
- 보안 권고 이력만 보면 계열이 뚜렷합니다. **채널 입력(이메일·WhatsApp) → 인증·파일 처리**, **셸·샌드박스 → 탈출**, **WebSocket·워크스페이스 선택 → 권한 경계**. 메신저에 AI 에이전트를 붙이는 제품이 가장 먼저 다쳐 온 곳입니다.

### 문서가 직접 밝히는 한계

- **워크스페이스 제한은 OS 샌드박스가 아닙니다.** `restrictToWorkspace`는 애플리케이션 수준의 가드이고, 셸 명령을 커널 수준에서 가두려면 `tools.exec.sandbox`에 `bwrap`(리눅스) 또는 `seatbelt`(macOS)를 따로 켜야 합니다. **Windows는 OS 셸 샌드박스가 없고**, 두 샌드박스 모두 **네트워크는 막지 않습니다**. 플러그인과 stdio MCP 프로세스는 샌드박스 밖입니다.
- **메모리는 프로젝트·토픽별로 격리되지 않습니다.** 작업 폴더를 바꿔도 장기 기억은 하나이고, 새 토픽도 마찬가지입니다. 고객·사용자별로 기억을 나누려면 **인스턴스 자체를 여러 개** 띄워야 합니다(`docs/multiple-instances.md`).
- **WebUI에는 사용자 역할·토픽 소유권이 없습니다.** 문서는 접근을 신뢰하는 관리자에게만 공유하라고 말합니다. 원격 인스턴스·LAN 공개는 곧 전체 관리자 권한 공유에 가깝습니다.
- **자동화는 놓친 실행을 되돌려 주지 않습니다.** 게이트웨이가 꺼져 있던 동안의 예약은 재시작해도 재실행되지 않고, 간격 기반 일정은 실행이 끝난 뒤 다시 계산됩니다. 정확한 시각이 중요하면 cron을 쓰라고 합니다. 로컬 트리거는 **최소 한 번(at-least-once)** 전달이라 중복을 견디는 스크립트여야 하고, 공개 웹훅은 스스로 호스팅하지 않습니다.
- **입력 크기·첨부 한도**: 동영상 첨부는 메시지당 1개·20 MiB까지이고 에이전트가 내용을 분석하지는 못합니다. WebUI 메시지 크기 표시(64 KB 카운터)가 관련 이슈(#7727)에 언급됩니다.
- **문서와 릴리스의 시점 차이**: README는 `main`을 따르고 설치본은 최신 안정을 설치합니다. 문서 첫머리도 "최신 개발 버전 기준"이라고 밝힙니다. 실제로 `docs/mcp-presets.md`의 프리셋 목록(133개)과 `docs/chat-apps.md`의 채널 목록은 `main` 기준이라, v0.5.1에서 보이는 화면과 조금 다를 수 있습니다.
- **기여 방식**: README는 "먼저 이슈로 논의하고, **풀 리퀘스트는 저장소 협력자로 제한**"된다고 명시합니다. 대신 채택된 이슈 작성자는 해당 PR이 병합될 때 공동 저자로 기록됩니다.
- **릴리스 분류가 아직 Alpha**이고 **관리자 2인이 커밋의 82%** 를 쓰는 구조라, 버전을 고정하지 않고 따라가면 동작이 바뀌는 속도가 빠릅니다(12월에만 `main` 커밋 659개).

## 기존 글과 비교 — nanobot vs AnythingLLM vs deer-flow vs Alma

이 블로그에서 먼저 다룬 "내 AI를 내 서버에서" 계열과 나란히 놓으면 nanobot의 자리가 분명해집니다.

| 항목 | **HKUDS/nanobot** (이 글, 45편) | [Mintplex-Labs/anything-llm](/anything-llm-local-ai-rag-agent/) (3편) | [bytedance/deer-flow](/bytedance-deer-flow-superagent-harness/) (26편) | [yetone/alma](/alma-ai-agent-harness-herdr-gui/) (2편) |
| :--- | :--- | :--- | :--- | :--- |
| 한 줄 정의 | 메신저·WebUI·터미널에서 쓰는 **경량 개인 에이전트 게이트웨이** | 내 문서 + 로컬 LLM **올인원 RAG 앱** | 샌드박스·메모리·스킬·서브에이전트를 갖춘 **장기 작업 SuperAgent 하네스** | Claude Code·Codex 세션을 채팅처럼 보고 폰에서 답하는 **herdr GUI·하네스** |
| 실행 형태 | pip/uv 패키지 하나(WebUI·TUI 번들) · Docker Compose · systemd·LaunchAgent · Render · ACP | Docker(웹·멀티유저) · 데스크톱 앱 · Android | LangGraph 기반 · Docker·로컬 설치 | Go 데스크톱 + 모바일 앱 + Node.js 사이드카 |
| 언어·라이선스 | Python 53% + TypeScript 43% · **MIT** | JavaScript(Node·React) · **MIT** | Python·TypeScript · **MIT** | Go · **MIT** |
| 규모(각 글 조회 시점) | ★ **51,131** · v0.5.1 (12-31) | ★ 69,660 (12-27) · v1.21.0 | ★ 87,119 (12-29) · v2.2.0 | ★ 5,900+(12-27) |
| 인터페이스 | **WebUI·TUI·CLI·ACP + 채팅 앱 18종** | 웹 UI·데스크톱 | 웹 UI·메시지 게이트웨이(Telegram·Slack·Feishu) | 데스크톱·iPhone·Android 앱 |
| 모델 | 제공자 45개(클라우드·OAuth·로컬·게이트웨이) + 프리셋·폴백 | 로컬 LLM·클라우드 제공자 | 프로바이더 설정 | OpenAI·Anthropic·Gemini·DeepSeek·OpenRouter 등 |
| 기억 | `SOUL`·`USER`·`MEMORY`·`wiki/` + **Dream**·Git 버전 | 자동·사용자 관리 메모리 | 메모리·스킬 축적 | 편집 가능한 로컬 메모리 |
| 자동화 | **cron·트리거·백그라운드 체크·Heartbeat** | 스케줄 태스크 | 장기 실행 작업 | 세션 관리 중심 |
| 확장 | **MCP 프리셋 133개**·스킬 마켓·Agent Plugins·Python SDK | 노코드 에이전트 빌더·MCP | 스킬·MCP·서브에이전트·샌드박스 | Skills·MCP·아티팩트·내장 브라우저 |
| 특히 맞는 경우 | **메신저 상주 개인 비서·집 서버 자동화** | 노트북·PC에서 빠른 로컬 문서 Q&A | 몇 시간짜리 조사·보고서·코딩 위임 | 여러 코딩 에이전트를 폰에서 지휘 |

> 표의 AnythingLLM·deer-flow·Alma 수치는 각 글을 쓸 때 조회한 스냅샷이라 지금과 다를 수 있습니다.

**고르는 기준을 한 줄로 줄이면** 이렇습니다.

- "매일 쓰는 메신저에 붙여 두고 **알림·정리·예약 작업을 대신하게** 하고 싶다" → **nanobot**.
- "내 문서에 대해 **사람이 묻고 답하는 검색 앱**"이 목표다 → [AnythingLLM](/anything-llm-local-ai-rag-agent/).
- "**조사·코딩·보고서**처럼 오래 걸리는 일을 통째로 맡기고 싶다" → [deer-flow](/bytedance-deer-flow-superagent-harness/).
- "이미 쓰는 **Claude Code·Codex 세션**을 폰에서 관리하고 싶다" → [Alma](/alma-ai-agent-harness-herdr-gui/).

### 다른 글과 이어 읽기 — 기억·보안·컨텍스트

- **기억(#43)**: 전날 다룬 [Gentleman-Programming/engram](/gentleman-programming-engram-ai-agent-memory/)은 **코딩 에이전트가 작업하며 배운 경험**을 SQLite+FTS5에 쌓는 단일 Go 바이너리이고, nanobot의 메모리는 **파일(Markdown) + Dream + Git 버전**입니다. engram이 "검색되는 관측 저장소"라면 nanobot은 "사람도 열어 읽을 수 있는 기억 노트"에 가깝습니다.
- **스킬 보안(#42)**: nanobot은 skills.sh·SkillHub 마켓과 `plugins/`, MCP 프리셋 133개를 붙입니다. 그 전에 [NVIDIA/SkillSpector](/nvidia-skillspector-agent-skill-scanner/)로 스킬과 플러그인을 **실행 전에 검사**하는 습관이 자연스럽게 이어집니다.
- **컨텍스트 인프라(#44)**: [infiniflow/RAGFlow](/infiniflow-ragflow-agent-native-database/)가 조직 문서를 에이전트가 물어보는 **컨텍스트 계층**이라면, nanobot은 개인용 **에이전트 본체**입니다. RAGFlow의 MCP 서버(`POST /api/v1/mcp`)를 nanobot의 Apps → MCP에 붙여 사내 지식을 쓰게 하는 조합도 가능합니다.
- **위키 도구**: 셀프호스팅 LLM 위키 [Synthadoc](/synthadoc-self-hosted-llm-wiki/)과 AnythingLLM은 각각 기억·문서 저장 쪽이고, nanobot의 `memory/wiki/`는 그보다 가벼운 개인 노트 구조입니다.

## 어디에 쓰면 좋을까? (주요 활용처)

- **메신저 상주 개인 비서**: Telegram·Slack·Discord·Feishu·WeChat 등 한 채널에 붙여 두고 아침 요약, 리마인더, 링크 정리, 간단한 조사·초안을 그 자리에서 시킵니다. 채널마다 페어링·허용 목록으로 나만 쓰게 좁힙니다.
- **집 서버·맥미니의 자동화 두뇌**: cron 예약과 로컬 트리거로 매일 정해진 보고를 만들고, 조건이 맞을 때만 알립니다. WebUI **Automations**에서 실행 이력을 봅니다.
- **여러 토픽을 나란히 보는 작업대**: WebUI에서 최대 4개 토픽을 분할 패널로 열어 두고, `@토픽`으로 다른 대화의 내용을 참조합니다. 임시 대화로 잡담을 분리합니다.
- **개인 위키·기억 축적**: `USER.md`·`memory/wiki/`에 선호·프로젝트 맥락을 쌓고 Dream에게 정리를 맡깁니다. Git 이력이 남아 `/dream-restore`로 되돌릴 수 있습니다.
- **로컬 모델·OAuth 구독 활용**: API 키 없이 Ollama·vLLM·LM Studio로 돌리거나, OpenAI Codex·xAI·GitHub Copilot OAuth로 구독을 붙입니다.
- **회사·팀 업무 도구와 MCP 연결**: Notion·Linear·Stripe·GitHub·Playwright·Google Workspace 등 프리셋으로 적은 설정으로 도구를 붙입니다. 단, 계정 권한과 데이터 전송 범위는 따로 검토합니다.
- **스크립트·CI에서 에이전트 호출**: `nanobot trigger`로 빌드 실패·로그 요약을 채팅으로 보내고, Python SDK로 내 스크립트 안에서 같은 에이전트를 호출합니다.
- **다른 에이전트 클라이언트에 끼워 넣기**: `nanobot acp`로 ACP 클라이언트에서 nanobot을 로컬 에이전트로 씁니다.
- **안 맞는 경우**: 사용자별 역할·격리가 필요한 다중 사용자 서비스(역할·토픽 소유권 없음), 기억을 고객별로 나눠야 하는 용도(인스턴스 분리 필요), 서버 없이 무거운 장기 자율 작업만 원하는 경우(deer-flow 쪽), 인터넷에 인증 없이 노출하는 용도.

## 보안 · 운영 시 꼭 챙길 주의사항

### 1. 최신 버전으로, 격리해서 — 공개 권고 8건의 교훈

위에서 정리한 대로 인증 우회(치명적), WebFetch SSRF(치명적), 이메일 폴링을 통한 간접 프롬프트 인젝션, WhatsApp 브리지 CSWSH·경로 순회, 샌드박스 탈출, WebSocket 워크스페이스 이탈, Codex TLS 검증 누락이 2026년 한 해에 공개됐습니다. 규칙은 단순합니다.

- **v0.5.1(최신 안정)** 로 올려 쓰고, 이전 버전은 쓰지 않습니다. 자동 업데이트는 켜지 말고 릴리스 노트를 보고 올립니다.
- 인터넷에 직접 노출하지 말고 인증·TLS 뒤에 둡니다. WebUI는 기본이 `127.0.0.1`이고, `0.0.0.0` 바인딩은 토큰·비밀번호·프록시 인증 없이는 **게이트웨이가 거부**합니다.
- 원격은 SSH 터널이나 Cloudflare Tunnel + Access 같은 신뢰 프록시 뒤에 둡니다. WebUI를 공유하면 관리자 권한을 통째로 공유하는 것과 같습니다.

### 2. 메신저 채널의 입구를 좁혀라

- 채널마다 **`allowFrom` 허용 목록** 또는 **페어링 코드 승인**을 설정합니다. 빈 `allowFrom`은 모두 거부(0.1.4.post4부터), `["*"]`는 페어링을 건너뛰고 모든 발신자를 허용합니다.
- **Slack·Mattermost의 DM은 기본이 열림**이므로 `dm.policy: "allowlist"`와 빈 `dm.allowFrom`으로 페어링을 요구하라고 보안 가이드가 안내합니다. 그룹 답장은 기본이 멘션 시 응답인 경우가 많지만, Matrix·WhatsApp은 기본이 열린 그룹 응답입니다.
- **이메일·메시지 본문은 신뢰하지 않는 입력**으로 다뤄야 합니다. 이메일 폴링 제로클릭 인젝션 권고(CVE-2026-33654)가 있었고, 채팅 채널로 들어온 지시는 도구 호출(셸·파일)로 이어질 수 있습니다. 외부용 채널에는 셸·파일 쓰기를 좁히거나 별 인스턴스로 분리합니다.

### 3. 셸·파일 — `restrictToWorkspace`만으로는 부족하다

- `onboard`·WebUI 설정·Docker 부트스트랩이 만들어 준 프로필은 `tools.restrictToWorkspace: true`로 시작합니다(실측). 하지만 이는 **애플리케이션 수준 가드**이고, 셸 명령은 `tools.exec.sandbox`에 **`bwrap`(리눅스) 또는 `seatbelt`(macOS)** 를 따로 켜야 커널 수준 파일시스템 격리가 됩니다(실측 기본값은 빈 문자열).
- 문서의 한계를 그대로 옮기면: 샌드박스는 **네트워크를 막지 않고**, **stdio MCP 프로세스와 플러그인은 샌드박스 밖**이며, **Windows는 OS 셸 샌드박스가 없습니다**. 필요 없으면 `tools.exec.enable: false`로 셸 자체를 끄라고 합니다.
- `denyPatterns`·`allowPatterns`는 모든 접근 모드에 적용되지만 **명령을 소문자로 비교**하므로 대문자 패턴은 매칭되지 않는다는 열린 이슈(#7782)가 있습니다. 내장 거부 패턴·경로 검사는 워크스페이스 제한이나 셸 샌드박스가 켜져 있을 때만 돕니다(SECURITY.md).
- `tools.exec.sandboxLauncher`는 신뢰하는 관리자가 지정한 절대 경로만 받습니다. NAS 패키지 등에서 임의 경로를 넣지 말고, **Check sandbox**(Settings → Advanced)로 확인하세요.

### 4. API 키와 비밀 — 평문 저장을 전제로 다뤄라

- SECURITY.md는 **API 키가 `config.json`에 평문으로 저장**된다고 적습니다. `${VAR}` 환경 변수 참조를 쓰면 설정 파일에는 자리표시자만 남고 실제 값은 런타임 메모리에만 존재합니다. 파일 권한 `chmod 600 ~/.nanobot/config.json`, 디렉터리 `chmod 700 ~/.nanobot`.
- `nanobot onboard`가 만든 워크스페이스는 Git 저장소입니다. 비밀을 워크스페이스 안에 두지 마세요. 샌드박스 기본 레이아웃은 워크스페이스의 **부모 디렉터리**(`~/.nanobot/config.json`이 있는 곳)를 거부합니다.
- Docker로 띄운다면 **`NANOBOT_WEB_TOKEN`을 첫 기동 전에 직접 정하세요**(로그에 찍히는 랜덤 비밀번호도 있지만 직접 지정이 안전). WhatsApp 세션 DB(`~/.nanobot/whatsapp-auth`)는 `0700`으로 보관하고, `whatsapp_agent` 채널의 API 토큰은 비밀로 취급합니다.

### 5. Docker Compose의 8765 노출을 확인하라

`docker-compose.yml`은 `8765:8765`로 **모든 인터페이스에 WebUI를 게시**하고 `18790`만 `127.0.0.1`에 묶습니다. 문서는 "원격 서버라면 8765를 방화벽으로 제한하거나 SSH 터널을 쓰라"고 적지만, `ports`를 `127.0.0.1:8765:8765`로 직접 바꾸는 편이 더 확실합니다. 컨테이너는 UID 1000(`nanobot`)으로 돌고, `no-new-privileges`와 capabilities 최소화(`CHOWN`·`SETGID`·`SETUID`만)가 기본입니다. 셸 샌드박스를 컨테이너 안에서 켜려면 `docker-compose.bwrap.yml`을 함께 적용해야 하고, 호스트가 비특권 사용자 네임스페이스를 허용해야 합니다.

### 6. 플러그인·스킬·MCP는 신뢰 경계 밖이다

- 문서는 **Agent Plugins가 nanobot과 같은 OS 권한으로 실행**되며 선언된 권한은 설명일 뿐 OS 샌드박스가 아니라고 못 박습니다. `skills.sh`(npx로 설치)·`SkillHub` 마켓 스킬도 마찬가지입니다. 실행 전에 내용을 보고, 의심스러우면 [NVIDIA/SkillSpector](/nvidia-skillspector-agent-skill-scanner/) 같은 스캐너로 먼저 검사하세요.
- **CLI Apps**는 제공자 API 키 없이 제한 환경에서 호스트 명령을 감싸 실행하는 어댑터이지만, 역시 사용자가 붙인 명령입니다.
- 원격 브라우저에서 패키지·마켓 스킬 설치를 허용하는 `tools.webuiAllowRemotePackageInstall`은 기본 꺼짐입니다. **신뢰하는 사설 배포에서만** 켜세요.
- MCP 프리셋은 서비스마다 **본인 계정과 권한**이 필요합니다. OAuth로 붙인 서버가 노출하는 도구가 곧 에이전트가 쓸 수 있는 권한입니다. 도구 허용 목록·타임아웃은 Configuration 문서의 MCP 절을 참고해 좁히세요.

### 7. 모델·웹 도구로 데이터가 나가는 경로

- 기본값에서 **웹 검색은 DuckDuckGo, 웹 가져오기는 Jina Reader**를 씁니다(실측 `tools.web`). 검색어·URL이 외부 서비스로 나가므로 폐쇄망·민감 자료 환경에서는 끄거나 사내 대체로 바꿔야 합니다.
- 모델은 내가 등록한 제공자로 호출됩니다. 로컬 Ollama·vLLM·LM Studio를 쓰면 추론이 밖으로 나가지 않지만, **채널 SDK(Telegram·Slack 등)와 MCP 프리셋은 각각 외부 서비스와 통신**합니다.
- `network.proxy`와 기능별 `useProxy`가 v0.5.1부터는 기능별 프록시 URL을 무시합니다. 프록시 환경이라면 업그레이드 후 `network.proxy`와 각 기능의 `useProxy`를 확인하세요.
- `tools.ssrfWhitelist`는 좁게(단일 호스트 CIDR) 유지하라고 문서가 권고합니다. 셸 명령과 stdio MCP의 네트워크는 이 가드 밖입니다.

### 8. 자동화 운영 함정

- 게이트웨이가 꺼져 있던 동안의 예약은 **재실행되지 않습니다**. 정확한 시각이 필요하면 간격이 아니라 **cron**을 쓰세요.
- 로컬 트리거는 **최소 한 번** 전달이라 재시작 중복이 있을 수 있고, **트리거 ID는 자격 증명이 아닙니다**. 신뢰하는 수신자가 이벤트를 검증한 뒤 게이트웨이 호스트에서 명령을 실행해야 합니다. 공개 웹훅은 제공하지 않습니다.
- 예약 작업은 원래 대화 이력 없이 새로 돌기 때문에, 지시문에 필요한 맥락·알림 조건·대상 채팅을 명시해야 합니다. 다른 채팅으로 옮길 때는 **Automations → Run and reply in**에서 바꾸고, 새 채팅 참여자가 앞으로의 결과를 보게 된다는 점을 기억하세요.
- 옛 `HEARTBEAT.md`는 업그레이드 후 30분 간격 백그라운드 체크로 **한 번만** 가져오고, 그 뒤로는 파일 편집·`gateway.heartbeat` 설정이 그 작업을 제어하지 않습니다. Automations 화면에서 관리하세요.

### 9. 업그레이드·복구 함정

- v0.5.1은 **옛 JSONL 이력을 읽지 않고**, 기능별 프록시 URL을 경고 없이 무시합니다. JSONL을 쓰던 설치는 **0.5.0을 먼저 거쳐** 마이그레이션하고, 실패 시 **업그레이드 전 백업의 복사본**에서만 다시 시도하세요. 새 데이터베이스 위에서 0.5.0을 돌리지 마세요(릴리스 노트 명시).
- 수동 업그레이드 전에는 nanobot을 멈추고 **설정·데이터·워크스페이스**를 백업합니다. 데스크톱 앱은 자체 업데이터로 올리고, pip/uv로 손대지 않습니다.
- `nanobot serve`·`/v1` API·`nanobot-api` Compose 서비스는 v0.4.2에서 폐기됐습니다. 외부 프로그램이 이 엔드포인트를 호출하고 있었다면 대체 없이 끊깁니다(게이트웨이·WebUI·Python SDK는 유지).
- `edit_file` 도구를 직접 호출하던 프롬프트·스킬·클라이언트는 **`apply_patch`** 로 바꿔야 합니다(v0.5.0).

### 10. 라이선스와 기여 방식

저장소 라이선스는 **MIT**입니다(상업적 사용·수정·재배포 가능, 저작권·라이선스 고지 유지). `THIRD_PARTY_NOTICES.md`에 제3자 고지가 따로 있고, `sigstore`·`sigstore-models` 같은 패키지로 릴리스 검증(서명) 기반이 들어 있습니다. 다만 **PR은 저장소 협력자만** 보낼 수 있으므로, 기능을 고치고 싶으면 포크해서 쓰거나 이슈로 논의하는 것이 공식 경로입니다. `nanobot.wiki` 문서 사이트와 저장소 코드의 라이선스 범위를 구분해 확인하세요.

## 오늘의 실무 포인트 (인사이트)

1. **개인 에이전트의 무게중심은 모델이 아니라 게이트웨이다** — nanobot은 "무거운 데스크톱 런타임 없이 파이썬 게이트웨이 하나"라는 문장 하나를 전면에 내세우고, WebUI·TUI·채널 18종을 모두 그 게이트웨이에 붙였습니다. 어디서 대화하든 **세션·설정·기억·자동화가 한 곳에 모입니다**. 개인 비서를 만들 때 먼저 정할 것은 모델이 아니라 **게이트웨이의 위치와 접근 경로**입니다.
2. **메신저가 곧 인터페이스가 되면서 위험의 입구도 메신저로 옮겨 왔다** — 공개 권고 8건 중 3건이 이메일·WhatsApp 입력과 브리지에서 나왔습니다. "내가 아는 사람만 보내는 채널"이라는 가정은 페어링·허용 목록으로 **기술적으로 강제**해야 합니다.
3. **기억을 파일+Git으로 두는 선택은 검사 가능성을 준다** — `SOUL.md`·`USER.md`·`MEMORY.md`·`wiki/`는 사람이 열어 고칠 수 있고, Dream 변경마다 Git 버전이 남아 `/dream-restore`로 되돌립니다. SQLite FTS5의 engram(#43)과 비교하면 "검색 성능" 대신 "사람이 읽고 검토할 수 있는 기억"을 고른 셈입니다.
4. **도구 시장은 '프리셋'으로 표준화되고 있다** — MCP 프리셋 133개(호스팅 109 + 로컬 24), skills.sh·SkillHub 마켓, Agent Plugins. 설치가 쉬워진 만큼 **공급망 검사**(스킬 스캐너, 플러그인 코드 검토)가 새 기본 절차가 됩니다.
5. **"가볍다"는 것은 의존성이 아니라 배포 형태의 문제다** — Node.js 없이 휠 하나(리눅스 x86_64 59.7 MB)로 WebUI·TUI까지 깔리고, 설치 후 디스크는 368 MB(venv 기준, 실측)입니다. 대신 채널·마켓·MCP를 하나씩 켤 때마다 그 매니페스트 의존성이 따라옵니다.
6. **성능 주장은 벤치마크 조건과 함께 읽어라** — v0.5.0의 "3,123 ms → 42 ms"는 **저장된 대화 1,063개 중 16개를 반환하는 목록 요청**의 중앙값이고, 시작 시간 전체가 아닙니다. 숫자가 좋아 보일수록 측정 대상이 무엇인지 확인하는 습관이 필요합니다.
7. **보안 이력의 패턴은 "기능이 먼저, 경계는 나중"** — 첫 10개월에 치명적 2건을 포함해 8건이 나왔고, 12월에도 권한 경계 우회 이슈 4건이 열려 있습니다. 버전 분류도 아직 Alpha입니다. 도입 판단은 별 수가 아니라 **"어떤 네트워크·계정 권한에서 돌릴지"** 로 해야 합니다.
8. **관리자 2인 체제는 장점이자 리스크다** — 커밋의 82%를 관리자 두 명이 씁니다. 방향 전환이 빠른 대신, 버전 고정·백업·릴리스 노트 확인 없이 따라가면 업그레이드 한 번에 이력이 안 읽히는(v0.5.1 JSONL) 식의 변화를 그대로 맞습니다.
9. **폐쇄망에서 쓰려면 '기본값'을 먼저 끄라** — 로컬 모델(Ollama·vLLM)은 쉽지만, 기본 웹 검색(DuckDuckGo)·가져오기(Jina Reader)·스킬 마켓·MCP 프리셋은 모두 바깥으로 나가는 통로입니다. 사내 문서 위키(RAGFlow·Synthadoc 등)를 MCP로 붙이는 조합이면 **채널 입력과 외부 도구를 각각 닫고** 시작하는 편이 안전합니다.

## 자주 묻는 질문 (FAQ)

### Q. 한 줄로 뭐 하는 건가요?

브라우저(WebUI)·터미널(TUI)·메신저 채팅 앱에서 쓰는 **자체 호스팅 개인 AI 에이전트**입니다. 파이썬 게이트웨이 하나가 모델 호출, 도구(파일·셸·웹 검색·이미지·음성), MCP·스킬, 자동화(cron·트리거), 메모리(Dream)를 묶습니다. 라이선스는 **MIT**, 최신 버전은 **v0.5.1**(2026-12-15)입니다.

### Q. 무료인가요?

오픈소스 코드는 MIT로 무료이고 셀프호스팅에 라이선스 비용이 없습니다. 비용은 내 서버 자원과 **모델 API 사용료**(또는 OAuth 구독, 로컬 모델의 전기·GPU)입니다. Render 배포는 유료 Starter 플랜이 필요합니다. README에 Kimi·MiniMax 같은 오픈소스 파트너 링크(제휴 코드 포함)가 있지만 코드 사용과는 별개입니다.

### Q. 최소 사양은? 노트북에서 돌아가나요?

**Python 3.11 이상**이면 되고 Node.js나 프런트엔드 빌드는 필요 없습니다. 휠 하나(리눅스 x86_64 59.7 MB)를 설치하면 WebUI·TUI가 함께 들어오고, 설치 후 디스크는 약 368 MB(venv 기준, 실측)입니다. Docker Compose는 CPU 1개·메모리 1 GB 상한이 기본입니다. "자주 쓰는 메신저에 붙여 두는" 용도라면 맥미니·미니PC·NAS 컨테이너로 충분한 크기입니다.

### Q. 한국어는 되나요? 한국어 문서가 있나요?

README·문서 상단의 언어 목록에 **한국어(`nanobot.wiki/ko/`)** 문서 링크가 포함돼 있습니다(영어·중국어·스페인어·프랑스어·인도네시아어·일본어·한국어·러시아어·베트남어 10개 언어). UI 언어 전환은 v0.5.1의 데스크톱 변경점(Windows 트레이가 WebUI 언어를 따름)에서도 보듯 WebUI 기준으로 동작합니다. 다만 **응답 품질과 채널별 동작은 붙인 모델에 달려 있고**, 이 글에서 한국어 응답 품질은 측정하지 않았습니다.

### Q. 텔레그램 말고 어떤 채팅 앱을 붙일 수 있나요?

설치된 v0.5.1의 `nanobot plugins list` 기준 채널은 **19개 항목**입니다 — Telegram·Discord·Slack·Feishu·WeChat(weixin)·WeCom·WhatsApp·WhatsApp Agent Platform·QQ·Napcat(OneBot v11)·DingTalk·Matrix·Mattermost·Microsoft Teams(DM만)·Signal·Linear·Email·Mochat·WebSocket. 채널은 `nanobot plugins enable` 뒤에 채널 이름을 붙여 켜고, 게이트웨이가 돌아야 동작합니다.

### Q. 메신저에 붙였는데 아무나 말을 걸 수 있나요?

아니요. 기본은 빈 `allowFrom`이 **모두 거부**이고, 페어링 코드로 승인하거나 `allowFrom`에 발신자 ID를 적어야 합니다. `["*"]`만이 전체 허용입니다. 단 **Slack·Mattermost의 DM은 기본 열림 정책**이라 `dm.policy: "allowlist"` 설정이 필요하고, Matrix·WhatsApp 그룹은 기본이 열린 응답입니다. 설정 후 `nanobot channels status`로 상태를 확인하세요.

### Q. 내 PC에서만 쓰면 안전한가요?

기본 바인딩이 `127.0.0.1`이고 `onboard`가 `restrictToWorkspace`를 켜 주지만, **셸 샌드박스는 기본값이 비어 있고** 네트워크 격리·stdio MCP·플러그인 샌드박스는 없습니다. 데스크톱에서 쓴다면 Settings → Advanced에서 `bwrap`(리눅스)·`seatbelt`(macOS)를 켜고, 필요 없으면 셸 실행을 끄세요. Windows는 OS 셸 샌드박스가 없습니다. 외부 채널(이메일·WhatsApp)을 붙이면 그만큼 입력 공격면이 늘어납니다.

### Q. v0.4에서 v0.5.1로 바로 올릴 수 있나요?

대화 이력이 이미 SQLite라면 원래 설치 방식으로 바로 올려도 된다고 v0.5.1 노트가 안내합니다. 하지만 **아직 JSONL 이력을 쓰거나 기능별 프록시 URL을 쓰고 있었다면 0.5.0을 먼저 거쳐야** 하고, 0.5.1은 그 파일들을 읽지 않습니다. 업그레이드 전에 설정·데이터·워크스페이스를 백업하고, 가능하면 0.5.0에서 옛 대화를 한 번 열어 확인한 뒤 올리세요.

### Q. 12월에 열린 '제한 모드 우회' 이슈들은 심각한가요?

#7510·#7511·#7514·#7515는 제한(Restricted) 세션이 다른 세션·CLI 앱·세션 메시지·`AGENTS.md` 수정을 통해 워크스페이스 밖으로 나갈 수 있다는 보고입니다. 2026-12-31 기준으로 아직 열려 있습니다. 여러 사용자가 한 인스턴스를 공유하거나 신뢰하지 않는 채널의 입력을 받는 환경이라면, **제한 모드를 유일한 방어선으로 두지 말고** 별 인스턴스·컨테이너·OS 사용자로 분리하고, 셸·도구 권한을 최소화하세요. 업데이트가 나오면 우선 적용하세요.

### Q. AnythingLLM·deer-flow와 뭐가 다른가요?

[AnythingLLM](/anything-llm-local-ai-rag-agent/)은 **문서 Q&A에 특화된 올인원 RAG 앱**, [deer-flow](/bytedance-deer-flow-superagent-harness/)는 **몇 시간짜리 조사·보고서·코딩을 위임하는 SuperAgent 하네스**입니다. nanobot은 **메신저·WebUI·터미널을 하나로 묶은 개인 비서 게이트웨이**로, 자동화와 기억을 파일·Git으로 관리하는 점이 다릅니다. 위 비교표를 참고하세요.

### Q. 아쉬운 점이나 한계는요?

- **권한 경계가 아직 거칠다**: 12월에 열린 우회 이슈 4건, ExecTool 대문자 패턴 미매칭(#7782), 공개 권고 8건. Windows 샌드박스 없음, 네트워크 격리 없음.
- **메모리·WebUI 격리 없음**: 토픽·프로젝트를 바꿔도 기억은 하나, WebUI에는 사용자 역할이 없음.
- **업그레이드 함정**: 0.5.1은 JSONL 이력을 읽지 않고, 독립 HTTP API 서버는 0.4.2에서 폐기.
- **기여·유지보수 구조**: PR은 협력자만, 커밋 82%가 관리자 2인, 분류가 아직 Alpha, 12월 `main` 커밋 659개.
- **문서 시점 차이**: README·docs는 `main` 기준, 설치본은 최신 안정(v0.5.1).

### Q. 이 블로그의 다른 글과 어떻게 다른가요?

[AnythingLLM](/anything-llm-local-ai-rag-agent/)·[RAGFlow](/infiniflow-ragflow-agent-native-database/)·[Synthadoc](/synthadoc-self-hosted-llm-wiki/)은 **문서를 지식으로 바꾸는 도구**, [deer-flow](/bytedance-deer-flow-superagent-harness/)·[Alma](/alma-ai-agent-harness-herdr-gui/)는 **작업을 위임하는 하네스**, [engram](/gentleman-programming-engram-ai-agent-memory/)은 **에이전트 메모리 저장소**입니다. nanobot은 **메신저와 작업대에 상주하는 개인 에이전트 본체**입니다. [오픈소스 추천 카테고리](/category/github-picks/)에서 다른 글도 볼 수 있습니다.

## 원문 및 관련 링크

- GitHub 저장소: [HKUDS/nanobot](https://github.com/HKUDS/nanobot) · [Releases](https://github.com/HKUDS/nanobot/releases) · [v0.5.1 릴리스 노트](https://github.com/HKUDS/nanobot/releases/tag/v0.5.1) · [v0.5.0 릴리스 노트](https://github.com/HKUDS/nanobot/releases/tag/v0.5.0) · [v0.4.0 릴리스 노트](https://github.com/HKUDS/nanobot/releases/tag/v0.4.0) · [PyPI nanobot-ai](https://pypi.org/project/nanobot-ai/) · [공식 문서 nanobot.wiki](https://nanobot.wiki/docs/latest/getting-started/nanobot-overview) · [한국어 문서](https://nanobot.wiki/ko/docs/latest/getting-started/nanobot-overview)
- 저장소 문서: [README](https://github.com/HKUDS/nanobot/blob/main/README.md) · [docs/README](https://github.com/HKUDS/nanobot/blob/main/docs/README.md) · [Install & Quick Start](https://github.com/HKUDS/nanobot/blob/main/docs/quick-start.md) · [WebUI](https://github.com/HKUDS/nanobot/blob/main/docs/webui.md) · [Chat Apps](https://github.com/HKUDS/nanobot/blob/main/docs/chat-apps.md) · [Providers & Models](https://github.com/HKUDS/nanobot/blob/main/docs/providers.md) · [Memory & Dream](https://github.com/HKUDS/nanobot/blob/main/docs/memory.md) · [Automations](https://github.com/HKUDS/nanobot/blob/main/docs/automations.md) · [MCP Presets](https://github.com/HKUDS/nanobot/blob/main/docs/mcp-presets.md) · [Deployment](https://github.com/HKUDS/nanobot/blob/main/docs/deployment.md) · [Configuration](https://github.com/HKUDS/nanobot/blob/main/docs/configuration.md) · [CLI & TUI Reference](https://github.com/HKUDS/nanobot/blob/main/docs/cli-reference.md) · [Python SDK](https://github.com/HKUDS/nanobot/blob/main/docs/python-sdk.md) · [Updating nanobot](https://github.com/HKUDS/nanobot/blob/main/docs/updating.md) · [Multiple Instances](https://github.com/HKUDS/nanobot/blob/main/docs/multiple-instances.md) · [Secure a local AI agent](https://github.com/HKUDS/nanobot/blob/main/docs/guides/secure-local-ai-agent.md) · [SECURITY.md](https://github.com/HKUDS/nanobot/blob/main/SECURITY.md) · [docker-compose.yml](https://github.com/HKUDS/nanobot/blob/main/docker-compose.yml) · [pyproject.toml](https://github.com/HKUDS/nanobot/blob/main/pyproject.toml) · [LICENSE](https://github.com/HKUDS/nanobot/blob/main/LICENSE) · [providers/registry.py](https://github.com/HKUDS/nanobot/blob/main/nanobot/providers/registry.py)
- 이슈·권고(본문에 인용): [#7782](https://github.com/HKUDS/nanobot/issues/7782) · [#7773](https://github.com/HKUDS/nanobot/issues/7773) · [#7771](https://github.com/HKUDS/nanobot/issues/7771) · [#7673](https://github.com/HKUDS/nanobot/issues/7673) · [#7621](https://github.com/HKUDS/nanobot/issues/7621) · [#7618](https://github.com/HKUDS/nanobot/issues/7618) · [#7515](https://github.com/HKUDS/nanobot/issues/7515) · [#7514](https://github.com/HKUDS/nanobot/issues/7514) · [#7511](https://github.com/HKUDS/nanobot/issues/7511) · [#7510](https://github.com/HKUDS/nanobot/issues/7510) · [#7365](https://github.com/HKUDS/nanobot/issues/7365) · [#7356](https://github.com/HKUDS/nanobot/issues/7356) · [#7718](https://github.com/HKUDS/nanobot/issues/7718) · [#7727](https://github.com/HKUDS/nanobot/pull/7727) · [보안 권고 목록](https://github.com/HKUDS/nanobot/security/advisories)
- 관련 글: [오픈소스 추천 카테고리](/category/github-picks/) · [AnythingLLM — 내 문서 RAG 에이전트](/anything-llm-local-ai-rag-agent/) · [Synthadoc — 셀프호스팅 LLM 위키](/synthadoc-self-hosted-llm-wiki/) · [infiniflow/RAGFlow — 에이전트 네이티브 데이터베이스](/infiniflow-ragflow-agent-native-database/) · [Gentleman-Programming/engram — AI 코딩 에이전트 메모리](/gentleman-programming-engram-ai-agent-memory/) · [NVIDIA/SkillSpector — 에이전트 스킬 보안 스캐너](/nvidia-skillspector-agent-skill-scanner/) · [bytedance/deer-flow — SuperAgent 하네스](/bytedance-deer-flow-superagent-harness/) · [yetone/alma — herdr GUI·AI 에이전트 하네스](/alma-ai-agent-harness-herdr-gui/) · [cloudflare/kitesurf — Workers 브라우저 엔진](/cloudflare-kitesurf-workers-browser-engine/)

> 기준: 저장소 메타데이터(별 51,131 · 포크 8,878 · 구독자 215 · `open_issues_count` 444 = 열린 이슈 220 + 열린 PR 224 · 이슈 누적 1,860 · PR 누적 5,413(병합 2,945) · 기여자 REST 388개 계정(익명 포함 508) · 생성 2026-02-01 16:16 KST · `pushed_at` 2026-12-31 18:29 KST · 기본 브랜치 `main` · `main` 커밋 6,121 · 브랜치 299 · 태그 25 · 릴리스 25 · 최신 커밋 `e3cf538` 2026-12-31 18:29 KST · 최신 릴리스 `v0.5.1` 2026-12-15 04:35 KST · 저장소 크기 167,120 KB · Python 52.99%·TypeScript 43.05% 외 · MIT · 2026년 12월 `main` 커밋 659 · 조회 2026-12-31 19:10 KST GitHub API 기준). PyPI 다운로드 수는 같은 날 pypistats.org 조회값(최근 30일 89,112)입니다. 저장소 문서 README·docs/README·quick-start·webui·chat-apps·providers·memory·automations·mcp-presets·deployment·configuration·cli-reference·python-sdk·updating·multiple-instances·guides/secure-local-ai-agent·SECURITY.md·docker-compose.yml·pyproject.toml·LICENSE·providers/registry.py를 같은 날 확인했습니다. 실측은 PyPI `nanobot-ai==0.5.1`을 `uv` 가상환경(Python 3.12.16, 리눅스 x86_64)에 설치해 `nanobot --version`·`--help`·`plugins list`·`channels status`·`onboard`·`status`·`agent -m "Hello!"`·하위 명령 도움말을 실행하고, 생성된 `config.json`·워크스페이스 파일·설치 크기를 확인한 결과입니다. 모델 API 키가 없어 실제 모델 응답은 받지 못했고, Docker·bubblewrap·macOS가 없어 WebUI·게이트웨이 상주·Docker Compose·샌드박스는 문서 기준으로 정리했습니다. 수치는 조회 시점 스냅샷이며 이후 달라질 수 있습니다.
