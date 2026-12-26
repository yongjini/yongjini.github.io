---
layout: post
title: "[오픈소스 추천] Alma — Claude Code·Codex를 채팅처럼 읽고 폰에서 응답하는 herdr GUI·AI 에이전트 하네스"
description: "Claude Code·Codex·pi 세션을 채팅형 UI로 보여 주고 폰에서 응답·원격 화면 제어까지 하는 Go 오픈소스 Alma. herdr GUI와 독립 AI 에이전트 하네스의 기능, 설치법, 보안 주의점을 정리했습니다."
date: 2026-12-27 00:25:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스", "Alma", "AI에이전트", "herdr", "ClaudeCode", "Codex"]
image:
  path: /images/alma-og.png
  alt: "Alma 공식 사이트 대표 이미지 — 앱 아이콘과 macOS 앱 화면"
permalink: /alma-ai-agent-harness-herdr-gui/
---

코딩 에이전트를 여러 개 띄워 두면 터미널 창이 금세 미로가 됩니다. 어느 에이전트가 질문을 기다리는지, 어느 것이 아직 일하는지 창을 하나씩 뒤져야 하고, 자리를 비우면 승인 요청 하나 때문에 작업이 멈춰 있습니다. [yetone/alma](https://github.com/yetone/alma)는 이 문제를 정면으로 겨냥한 오픈소스입니다. **Claude Code · Codex · pi 같은 에이전트 세션을 깔끔한 채팅으로 보여 주고, "지금 나를 찾는 에이전트"를 맨 위로 올려 주며, 책상 앞이든 휴대폰이든 버튼 한 번으로 답하게 해 주는** AI 에이전트 하네스이자 herdr GUI 클라이언트입니다.

저장소는 2026-12-24에 만들어졌는데 공개 사흘째인 12-27 00시 기준 별이 **5,900개를 넘었습니다**. 데스크톱 앱을 Go 네이티브로 새로 쓴 점, iPhone·Android 앱까지 같은 저장소에 들어 있다는 점이 눈에 띕니다.

## 3줄 핵심 요약

- **herdr GUI 클라이언트**: macOS · Windows · Linux · iPhone(TestFlight) · Android(APK)에서 Claude Code, Codex, pi(및 omp, Antigravity/agy, OpenCode, Grok Build) 세션을 터미널 스크롤백이 아닌 **채팅형 트랜스크립트**로 보여 주고, 질문·권한 요청으로 멈춘 에이전트를 `Needs input`으로 상단에 모아 푸시 알림을 보냅니다.
- **폰에서 원격 제어**: 데스크톱과 페어링 코드만 찍으면 **종단간 암호화(Alma 릴레이)** 또는 같은 Wi-Fi 직접 연결로 에이전트에 응답하고, 내장 브라우저를 실시간(PIP)으로 보고, macOS·Windows·Linux 데스크톱의 **원격 화면(Remote Screen)까지 폰에서 조작**할 수 있습니다.
- **독립 하네스로도 동작**: herdr 없이도 OpenAI · Anthropic · Gemini · DeepSeek · OpenRouter 등 호환 API 모델을 한 창에서 쓰고, 편집 가능한 로컬 메모리, Skills · MCP, 아티팩트(문서·차트·미니앱), 내장 웹 검색·브라우저를 씁니다. Go 기반 데스크톱 + Node.js 사이드카 구조, **MIT** 라이선스입니다.

![Alma 공식 앱 화면 및 소개](/images/alma-og.png)

> **이미지 안내**: 공식 사이트 `alma.now`의 대표 이미지(OG 이미지)로, Alma 아이콘과 슬로건("A powerful harness of its own, and the best herdr GUI.") 그리고 실제 macOS 앱 화면이 함께 들어 있습니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [yetone/alma](https://github.com/yetone/alma) (2026-12-24 공개) |
| 별 · 포크 · 열린 이슈 | ★ 5,969 · 포크 944 · 열린 이슈 361 (2026-12-27 00:35 KST 조회 기준) |
| 언어 · 라이선스 | Go (데스크톱 네이티브) + TypeScript/Node.js · Swift · Kotlin · **MIT** |
| 저장소 구조 | `desktop-native/`(Go + Mygo), `electron/`(Node.js `alma-server` 사이드카), `server-go/`(Go 포팅), `ios-native/`(SwiftUI), `android-native/`(Kotlin Compose), `relay-server/`(E2E 릴레이) |
| 최신 업데이트 | 2026-12-27 00:05 KST (`pushed_at` 2026-12-26 15:05 UTC) |
| 배포 | GitHub Release 없음 — 설치 파일은 공식 사이트 [alma.now/#download](https://alma.now/#download)에서 제공 |
| 공식 사이트 · 문서 | [alma.now](https://alma.now/) · [alma.now/docs](https://alma.now/docs/) · herdr 가이드 [alma.now/docs/features/herdr](https://alma.now/docs/features/herdr) |
| 지원 OS | macOS(Apple Silicon·Intel) · Windows · Linux, iPhone(TestFlight 베타) · Android(APK) |
| 주요 연동 에이전트 | Claude Code, Codex, pi, omp, Antigravity(agy), OpenCode, Grok Build (그 밖의 터미널 에이전트는 실시간 터미널로 표시) |

## Alma는 어떤 프로젝트인가?

Alma는 크게 두 가지 얼굴을 가진 앱입니다. 하나는 **herdr용 GUI 클라이언트**, 다른 하나는 **자체 AI 에이전트 하네스**입니다.

먼저 herdr부터 짚어야 합니다. [herdr](https://herdr.dev)는 Claude Code · Codex · pi 같은 코딩 에이전트가 상주하는 오픈소스(Apache-2.0) 런타임입니다. 에이전트가 앱 창이 아니라 로컬 서버(`herdr-core`) 안에서 돌기 때문에 앱을 닫거나 업데이트해도 작업이 계속되고, 에이전트는 상태(작업 중 · 완료 · 나를 기다림)를 사이드바에 보고합니다. Alma는 이 herdr 서버에 자동으로 연결해, 각 팬(pane)의 에이전트를 터미널 화면이 아닌 **대화**로 다시 그려 줍니다.

- **트랜스크립트, 스크롤백이 아님**: Claude Code · Codex · pi · omp · Antigravity(agy) · OpenCode · Grok Build의 세션을 도구 호출·서브에이전트·파일 변경 순서대로 정리된 채팅으로 읽습니다. 그 밖의 에이전트는 실시간 터미널 그대로 보입니다.
- **나를 찾는 에이전트가 먼저**: 사이드바가 `Needs input`(질문 대기) · `Working` · `Done`으로 묶여, 질문이나 권한 요청으로 멈춘 에이전트가 맨 위로 올라오고 데스크톱 알림이 갑니다. 에이전트가 일하는 동안에는 컴퓨터가 잠들지 않게 막아 줍니다(뚜껑을 닫는 건 예외).
- **남은 사용량 한눈에**: 사이드바 아래쪽에 Claude Code · Codex · Antigravity 계정의 남은 쿼터가 표시됩니다. 이들은 따로 설정 없이 그 컴퓨터에 기록된 사용량을 읽고, Magpie를 프로바이더로 쓰면 관리 중인 계정도 나옵니다. 한 에이전트에 계정을 여러 개 등록해 채팅마다 골라 쓰는 것도 됩니다.
- **워크스페이스 · 탭 · 워크트리**: 새 탭·새 워크스페이스 시작, 이름 변경·순서 변경·음소거, 그리고 채팅마다 별도 브랜치·별도 폴더 사본을 만들어 주는 **Worktree**까지 herdr의 기능을 그대로 씁니다.
- **자체 하네스 기능**: OpenAI · Anthropic · Gemini · DeepSeek · OpenRouter 또는 호환 엔드포인트를 등록해 스레드 도중에 모델을 바꿀 수 있고, 대화를 넘어 기억하는 **로컬 메모리**(보고·편집·삭제 가능), **Skills & MCP** 서버, 스레드 안에서 문서·차트·미니앱으로 바뀌는 **아티팩트**, 내장 웹 검색·브라우저가 있습니다. 스레드와 키는 내 컴퓨터에 두는 **로컬 우선(SQLite)** 설계입니다.

## 어디에 쓰면 좋을까?

### 1. 여러 코딩 에이전트를 굴리는 개발자 — "누가 나를 부르는지" 한 화면에

Claude Code로 백엔드를, Codex로 리뷰를, OpenCode로 테스트를 돌리는 식으로 **에이전트를 동시에 여러 개** 띄워 두는 사람에게 가장 맞습니다. 터미널 창 5개를 번갈아 보는 대신, 질문을 기다리는 에이전트가 위로 올라오고 선택지가 버튼으로 바뀝니다. 파일을 첨부해 보내거나, 여러 선택지를 골라 답하고, 다음 메시지를 줄 세워 두고, 필요하면 진짜 터미널 화면으로 한 번에 전환할 수 있습니다.

### 2. 자리를 비울 때 — 폰으로 승인·질문을 처리

저녁에 빌드를 돌려 두고 나오거나 회의에 들어가야 할 때, **승인 요청 하나 때문에 에이전트가 멈춘 채** 시간이 흐르는 경우가 많습니다. 휴대폰에 페어링해 두면 에이전트가 멈추는 순간 푸시가 오고, 버튼으로 승인·답장·터미널 입력을 할 수 있습니다. 여러 컴퓨터를 페어링해 두면 컴퓨터별로 라벨이 붙은 목록에서 한 번에 보고, 답장은 원래 컴퓨터로 돌아갑니다. 같은 네트워크가 아니면 **종단간 암호화 Alma 릴레이**를 거칩니다.

### 3. 데스크톱 원격 화면(Remote Screen) — 폰에서 컴퓨터 화면을 직접 조작

macOS · Windows · Linux 모두에서 컴퓨터 화면 전체를 폰으로 실시간으로 보고 조작할 수 있습니다. 터치가 마우스가 되어 탭은 클릭, 길게 누르기는 우클릭, 끌기는 스크롤, 핀치는 줌이고, 가로로 돌리면 화면을 꽉 채웁니다. 에이전트가 띄운 GUI 도구를 확인하거나, 폰에 없는 데스크톱 앱을 잠깐 만질 때 유용합니다. iOS 시뮬레이터나 Android 에뮬레이터도 같은 방식으로 지켜보고 조종할 수 있습니다.

### 4. herdr 없이, 멀티 모델 개인 에이전트 창으로

herdr를 쓰지 않아도 Alma의 자체 하네스는 그대로 쓸 수 있습니다. 한 창에서 작업 성격에 따라 GPT 계열·Claude 계열·Gemini·DeepSeek를 바꿔 가며 쓰고, 자주 쓰는 지침은 Skills로, 사내 시스템 연동은 MCP 서버로 붙이고, 조사 결과는 내장 브라우저로 확인하고 아티팩트로 정리하는 식입니다. 집 PC 외에 SSH로 닿는 서버(비밀번호 없이 `ssh`가 되는 곳)를 추가하면 그 서버에서 워크스페이스를 열 수도 있습니다.

## 어떻게 쓰나? (시작하기)

### 일반 사용자 — 빌드 없이 설치 파일로

1. **내려받기**: [alma.now/#download](https://alma.now/#download)에서 OS에 맞는 설치 파일을 받습니다. macOS는 Apple Silicon용 `.dmg`와 Intel용 `.dmg`가 따로 있고, Windows는 `.exe` 설치 파일, Linux는 AppImage · `.deb` · `.rpm`, Android는 APK, iPhone은 TestFlight 베타입니다. macOS는 보안 경고가 뜨면 앱을 우클릭(Control-클릭) → **Open**, "Alma is damaged"가 뜨면 터미널에서 `xattr -cr /Applications/Alma.app`을 실행하면 됩니다.
2. **(선택) herdr 설치**: herdr GUI 기능을 쓰려면 [herdr.dev](https://herdr.dev) 안내대로 herdr를 설치해 실행합니다. 소켓 경로는 따로 설정할 필요가 없습니다 — Alma가 herdr와 같은 방식으로 찾고, 로그인 셸의 환경 변수(`HERDR_SESSION`, `HERDR_SOCKET_PATH`)도 읽습니다. 사이드바 상단 토글(맥은 `⌘⇧A`)로 에이전트 보기로 전환합니다.
3. **모델 키 등록 후 시작**: 자체 하네스를 쓰려면 설정에서 OpenAI · Anthropic · Gemini · DeepSeek · OpenRouter 등의 API 키를 넣고 첫 스레드를 엽니다. 휴대폰은 iPhone이면 TestFlight 초대([testflight.apple.com/join/rSzrhtBH](https://testflight.apple.com/join/rSzrhtBH)), Android는 APK를 설치한 뒤 **컴퓨터의 Alma → Settings › Remote Access → 페어링 코드**를 폰 앱으로 스캔하면 끝입니다.

### 개발자 — 소스에서 직접 빌드

요구 사항은 **Go**(버전은 `desktop-native/go.mod`) · **Node.js 22+** · **pnpm 10**입니다.

```bash
pnpm install
pnpm build:server                 # bin/server.mjs — alma-server 번들
cd desktop-native && go run .     # 데스크톱 앱 실행 (alma-server를 23001+ 포트에서 띄움)

# 모바일
cd ios-native && xcodegen generate && open Alma.xcodeproj
cd android-native && ./gradlew :app:assembleDebug
```

데스크톱 앱은 Go + Mygo 네이티브지만, 아직 다 옮기지 못한 서버 기능은 `server-go/`가 포트를 잡고 Node.js `alma-server`를 자식 프로세스로 돌리는 하이브리드 구조입니다. 테스트는 `desktop-native`와 `server-go`에서 `go test ./...`, 루트에서 `pnpm exec vitest run`·`pnpm typecheck`로 돌립니다.

## 보안 · 운영 시 주의점

- **API 키는 로컬에, 모델 제공자가 내 키를 받아 갑니다.** 공식 사이트는 "키는 내 컴퓨터에 저장되고 제공자에게 바로 간다"는 **로컬 우선**을 내세웁니다. 반대로 말하면 그 키가 곧 비용과 데이터 접근 권한이라는 뜻이므로, 개인 키와 업무 키를 분리하고, 결제 한도가 있는 키나 최소 권한 키를 쓰는 편이 안전합니다.
- **원격 화면은 강력한 만큼 위험도 큽니다.** Remote Screen은 폰에서 데스크톱 화면 전체를 보고 조작할 수 있으니, 개인 기기끼리만 페어링하고 기기 잠금·화면 잠금을 반드시 켜세요. macOS는 Screen Recording과 Accessibility 권한을 요구하고, GNOME·KDE Wayland는 컴퓨터 쪽에서 한 번 공유를 허용해야 합니다. 릴레이 구간은 종단간 암호화지만 길을 잃은 기기나 공유된 페어링 링크는 곧 내 컴퓨터 열쇠입니다. **회사 지급 노트북에는 정보보안 정책과 먼저 상의**하는 게 맞습니다.
- **에이전트의 승인 버튼은 곧 명령 실행입니다.** 버튼 한 번으로 승인하는 건 편하지만, 어떤 명령·어떤 파일 변경을 승인하는지 읽지 않고 누르면 위험합니다. 권한 요청이 온 에이전트가 맞는지, 작업 디렉터리가 어디인지(가능하면 Worktree로 격리) 확인하는 습관이 필요합니다.
- **신생 프로젝트입니다.** 저장소가 2026-12-24에 열렸고 열린 이슈만 361개라 기능이 하루가 다르게 바뀝니다. 처음에는 업무 핵심 PC나 메인 계정이 아니라 **격리된 작업 폴더·전용 계정**에서 써 보고, 버전을 고정하고 변경 내역(`postmortem/` 문서 포함)을 확인하며 올리는 편이 좋습니다.
- **설치 파일은 공식 사이트에서만.** GitHub Release가 없어 GitHub에서 설치 파일을 받을 수 없습니다. `alma.now` 도메인이 맞는지 확인하고, iPhone 앱은 아직 TestFlight 베타라는 점도 감안하세요. 소스는 MIT지만 함께 포함된 서드파티 코드는 자체 라이선스(`desktop-native/THIRD_PARTY_NOTICES.md`)를 따릅니다.
- **SSH로 서버를 추가할 때**는 비밀번호 없이 `ssh`가 되는 컴퓨터만 대상이 되고, Herdr Core가 없으면 Alma가 설치를 제안합니다. 운영 서버를 넣기 전에는 어떤 계정·권한으로 접속하는지 확인하세요.

## 오늘의 실무 포인트 (인사이트)

금융·보안 실무자 입장에서 Alma가 흥미로운 지점은 **"에이전트에게 일을 맡기는 일" 자체를 통제 가능한 화면으로 바꿨다**는 것입니다. 에이전트가 기다리는 상태를 명시적으로 드러내고(Needs input), 승인을 버튼으로 만들고, 남은 쿼터를 사이드바에 보여 주는 건 편의 기능이면서 동시에 **감독(supervision) 기능**입니다. 에이전트를 여러 개 쓰는 팀일수록 "무엇이 언제 승인됐는가"를 눈으로 확인할 수 있어야 하는데, 터미널 스크롤백보다 채팅 트랜스크립트와 상태 목록이 그에 유리합니다.

또 하나 눈여겨볼 점은 구조입니다. 데스크톱 UI를 Go 네이티브로 다시 쓰면서도 아직 다 옮기지 못한 서버는 Node.js 사이드카로 남겨 두고(`server-go`가 포트를 잡고 자식으로 실행), 릴레이·iOS·Android·공유 타입을 한 저장소에서 관리합니다. **작게 시작해 점진적으로 이식하는 현실적인 아키텍처**로, 사내 도구를 만들 때 참고할 만합니다. 다만 공개 사흘이 지난 프로젝트가 별 6천을 받은 건 기대와 관심이 먼저라는 뜻이기도 하니, 보안·운영 검토를 마친 뒤 실무 도입을 판단하는 게 순서입니다.

## 자주 묻는 질문 (FAQ)

### Q. herdr가 뭐고, Alma를 쓰려면 꼭 설치해야 하나요?
herdr는 Claude Code · Codex · pi 같은 코딩 에이전트가 상주하는 오픈소스(Apache-2.0) 런타임입니다. herdr GUI 기능을 쓰려면 [herdr.dev](https://herdr.dev)에서 herdr를 설치해야 합니다. 다만 Alma는 자체 에이전트 하네스(멀티 모델, 메모리, Skills & MCP, 아티팩트, 내장 브라우저)를 갖고 있어 **herdr 없이도 단독으로** 쓸 수 있습니다.

### Q. 무료인가요? 라이선스는 무엇인가요?
Alma 저장소는 **MIT** 라이선스 오픈소스이고 설치 파일도 공식 사이트에서 무료로 받습니다. 다만 Claude Code · Codex 같은 에이전트나 OpenAI · Anthropic · Gemini 같은 모델 API는 각 제공자의 계정·요금 체계를 따릅니다. GitHub Release는 없고 설치 파일은 `alma.now`의 다운로드 페이지에서만 받을 수 있습니다.

### Q. 아이폰·안드로이드에서도 쓸 수 있나요?
네. iPhone/iPad는 TestFlight 베타(초대 링크로 참여), Android는 APK로 설치합니다. 컴퓨터의 Alma에서 Settings › Remote Access의 페어링 코드를 폰으로 스캔하면 되고, 같은 Wi-Fi 직접 연결 또는 종단간 암호화 Alma 릴레이를 통해 에이전트 응답·푸시 알림·Remote Screen을 씁니다.

### Q. 어떤 코딩 에이전트를 지원하나요?
Claude Code, Codex, pi, omp, Antigravity(agy), OpenCode, Grok Build는 도구 호출·서브에이전트·파일 변경이 정리된 **채팅 트랜스크립트**로 표시되고, 모델·추론 강도를 바꿀 수 있는 에이전트는 입력창 아래에서 바꿀 수 있습니다. 그 밖의 터미널 에이전트도 실시간 터미널 화면으로 표시됩니다.

## 원문 및 다운로드 링크

- GitHub 저장소: [https://github.com/yetone/alma](https://github.com/yetone/alma)
- 공식 사이트 · 다운로드: [https://alma.now/](https://alma.now/) · [https://alma.now/#download](https://alma.now/#download)
- herdr GUI 가이드: [https://alma.now/docs/features/herdr](https://alma.now/docs/features/herdr)
- 설치 안내: [https://alma.now/docs/guide/installation](https://alma.now/docs/guide/installation)
- iPhone TestFlight 초대: [https://testflight.apple.com/join/rSzrhtBH](https://testflight.apple.com/join/rSzrhtBH)
- herdr: [https://herdr.dev](https://herdr.dev)

> 기준: 저장소 메타데이터(별 5,969 · 포크 944 · 열린 이슈 361 · 생성일 2026-12-24 · `pushed_at` 2026-12-26 15:05 UTC · MIT · Go)는 2026-12-27 00:35 KST GitHub API 조회 값이며, 기능·구조·설치 방법은 같은 날 공식 사이트 `alma.now`, 문서, 저장소 README를 확인해 정리했습니다. 프로젝트가 초기 단계라 기능과 화면은 업데이트에 따라 달라질 수 있습니다.
