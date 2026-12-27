---
layout: post
title: "[오픈소스 추천] Blood Browser — Chromium 없이 Blood로 새로 만든 26MB 단일 파일 헤드리스 브라우저 (Playwright·Puppeteer·Selenium·MCP)"
description: "Chromium 없이 Blood 언어로 처음부터 새로 만든 26MB 단일 파일 헤드리스 브라우저 Blood Browser를 소개합니다. Playwright·Puppeteer·Selenium·MCP 지원, 크롤링 벤치마크, 설치 명령, 보안 주의점까지 정리."
date: 2026-12-27 19:08:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "BloodBrowser", "헤드리스브라우저", "MCP", "크롤링", "Playwright"]
image:
  path: /images/blood-browser-banner.png
  alt: "Blood Browser 대표 배너 — 붉은 도트 레트로 스타일의 'Context.dev / Blood Browser' 문구와 피 한 방울 행성, 브라우저 창 아이콘"
permalink: /blood-browser-lightweight-headless-browser/
---

헤드리스 브라우저라고 하면 보통 Chromium을 떠올립니다. Playwright·Puppeteer로 크롤링하거나 스크린샷을 찍을 때, 실제로는 273MB짜리 `chrome-headless-shell`을 내려받아 띄우는 경우가 대부분입니다. [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser)는 그 전제를 뒤집은 프로젝트입니다. **Chromium을 안에 넣지 않고, HTML 파서부터 CSS·레이아웃·렌더링·JavaScript 엔진까지 Blood 언어로 처음부터 새로 쓴 헤드리스 브라우저**를 **26MB 단일 파일**로 묶었습니다.

저장소 설명은 **"A headless browser written from scratch in Blood: HTML, Markdown, screenshots, Playwright, Puppeteer, Selenium and MCP in one file"** 입니다. 웹 크롤러 회사 [Context.dev](https://context.dev)가 "크롤러를 훨씬 적은 자원으로 더 빠르게 돌릴 수 있을까"를 실험하려고 만든 브라우저로, 2026-12-26 07:36 KST 저장소가 생긴 뒤 하루 반 만에 GitHub 별 **2,570개**를 모았습니다. 기존 Playwright·Puppeteer·Selenium 스크립트는 접속 한 줄만 바꾸면 그대로 돌아가고, Claude Code·Codex·Cursor가 쓰는 **MCP 서버**도 내장돼 있습니다.

> **이미지 안내**: 맨 위 배너는 저장소 `docs/assets/banner.png`(3200×840) 공식 배너입니다. 블로그 대표 이미지 칸(40:21)에서 좌우가 잘리지 않도록 원본 위아래에 배경색을 이어 붙여 3200×1680(40:21)으로 맞췄고, 그림 내용은 원본 그대로입니다. 붉은 배경에 도트(픽셀) 레트로 스타일로 **Context.dev** 로고와 **Blood Browser** 문구, 피 한 방울 행성과 브라우저 창 아이콘이 그려져 있습니다. GitHub OpenGraph 카드(별도로 내려받은 `blood-browser-og.png`)에는 Contributors 27 · Issues 19 · Stars 2k · Forks 155가 찍혀 있는데, 이는 카드가 생성·캐시된 시점의 스냅샷이라 아래 API 조회 값과 조금 다릅니다.

## 3줄 핵심 요약

- **Chromium 없이 Blood로 처음부터 만든 26MB 헤드리스 브라우저**: HTML·CSS·레이아웃·페인트·JavaScript·웹 API를 새로운 언어 Blood로 직접 구현했습니다. 다운로드 용량은 약 13MB, 실행 파일 하나(26.4MB, 배포판 26.9MB)뿐이고 Chrome·드라이버를 따로 설치하지 않습니다.
- **기존 도구를 거의 그대로 씁니다**: Playwright·Puppeteer는 `serve --cdp`, Selenium은 `serve --webdriver`로 CDP·WebDriver를 열고 접속 주소만 `127.0.0.1:9222`로 바꾸면 됩니다. CLI(`html`·`markdown`·`screenshot`·`pdf`·`extract`), HTTP API, **MCP 서버**(Claude Code·Codex·Cursor), Docker(`ghcr.io/context-dot-dev/blood-browser`)까지 한 파일에서 나옵니다.
- **빠르지만 아직 v0.1.x pre-alpha**: 933페이지 크롤링 메모리 29MB vs Headless Chromium 1,011MB(34배 적음) 같은 벤치마크가 눈에 띄지만, 보안 감사 전이고 TLS 코드도 검증되지 않았습니다. 오디오·비디오 미지원, 봇 차단 사이트는 동일 차단, 제어 포트는 신뢰 경계이므로 **루프백 + 토큰 + 격리 환경**을 전제로 써야 합니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) (2026-12-26 07:36 KST 생성 · 기본 브랜치 `main` · 커밋 372개) |
| 별 · 포크 · 이슈 | ★ 2,570 · 포크 164 · 열린 이슈 20(열린 PR 50, API `open_issues_count` 70) · 닫힌 이슈 54 · 닫힌 PR 238 · 구독자 4 · 기여자 25명 — 2026-12-27 19:15 KST GitHub API 조회 기준 |
| 최신 릴리스 | **v0.1.8** — 2026-12-27 19:06 KST 게시(`published_at` 2026-12-27T10:06:57Z) · 릴리스 누적 8개(v0.1.1 12-26 07:42 KST → v0.1.8) |
| 최근 푸시 | 2026-12-27 19:06 KST (`pushed_at` 2026-12-27T10:06:56Z) |
| 언어 · 라이선스 | JavaScript(저장소 주 언어 — 웹사이트·테스트·래퍼 포함 집계) · 엔진·CLI·서비스 본체는 **Blood** 언어로 작성 · **MIT** (© 2026 Context.dev and Blood Browser contributors) |
| 지원 플랫폼 | Linux x64(AVX2) · Linux ARM64(Armv8.2 dot-product, glibc 2.28+) · macOS Apple Silicon · Windows x64 **실험적 CLI**(AVX2) · Intel Mac·Windows 서버 기능은 Docker/WSL |
| 배포 | `install.sh` · `install.ps1` · `npx`(Node 20+) · Docker `ghcr.io/context-dot-dev/blood-browser`(태그 `latest`·`0.1.1`~`0.1.8`) |
| 공식 사이트 | [bloodbrowser.context.dev](https://bloodbrowser.context.dev/) · [문서](https://bloodbrowser.context.dev/docs) · [llms.txt](https://bloodbrowser.context.dev/llms.txt) |
| GitHub 주제 태그 | 10개 — `automation`, `blood`, `browser`, `cdp`, `headless-browser`, `mcp`, `playwright`, `puppeteer`, `selenium`, `web-scraping` |

> **숫자 이야기**: GitHub API의 `open_issues_count` 70은 이슈와 PR을 합친 값입니다. 나눠 보면 **열린 이슈 20건 · 열린 PR 50건**입니다. 기여자는 REST contributors 목록 기준 **25명**(카드의 27은 캐시된 스냅샷)이고, 별·포크는 카드의 "2k · 155"에서 더 늘어 **2,570 · 164**입니다. 저장소가 생긴 12-26 07:36 KST부터 12-27 19:06 KST까지 **약 35시간 반 동안 릴리스 8개**(v0.1.1→v0.1.8)가 나왔습니다. 마지막 v0.1.8 릴리스 노트에는 WebGL 깊이 테스트 드로우 병렬 셰이딩·숨은 샘플 스킵(#352), `extract` 스펙의 HTML 속성명 대소문자 무시(#350), 자식이 많아질 때 목록 리스타일 1회로 줄이기(#355), 워커 힙 검사 완료 후 성공 보고(#358) 4건이 들어 있습니다. **npm 레지스트리 최신은 2026-12-27 18:04 KST 기준 `0.1.7`**이라 v0.1.8은 아직 npm에 없고, Docker(GHCR)는 `0.1.8`까지 올라와 있습니다.

## 프로젝트 소개: "A whole browser in one 26 MB file"

README 첫 줄은 **"A whole browser in one 26 MB file. Built for scraping and automation. Written from scratch in Blood. No Chromium inside."** 입니다. 공식 사이트도 **"The whole engine is ours. HTML, CSS, layout, text, painting and JavaScript are written in Blood. No other browser is linked, embedded or started."** 라고 설명합니다. Chromium을 띄워 CDP로 조종하는 껍데기가 아니라, **브라우저 자체가 단일 실행 파일**이라는 뜻입니다.

### Blood 언어는 어떤 언어인가?

[Blood](https://blood-lang.org)는 [anomalyco/blood](https://github.com/anomalyco/blood)가 만드는 프로그래밍 언어로, 스스로를 **"a stupidly fast language for building anything"**이라고 소개합니다. 메모리 안전, 타입 기반 효과(typed effects), 내장 검증, 가비지 컬렉터 없음이 특징이고 아직 early pre-alpha입니다. 사이트는 "cryptography and TLS are unaudited. do not use them in production."이라고 명시합니다. Blood Browser의 `ROADMAP.md`도 프로젝트 자체를 **pre-alpha**로 규정합니다.

### 설계에서 눈에 띄는 네 가지

- **Pages hold no authority**: Blood는 모든 함수 이름이 사용하는 호스트 서비스를 타입에 적습니다. 브라우저 엔진(HTML·CSS·레이아웃·페인트·JS·웹 API)은 호스트 서비스를 하나도 이름 붙이지 않으므로, **컴파일러가 페이지 코드가 파일을 열거나 소켓을 여는 것을 막습니다**. 페이지는 I/O 스레드에 `net.Handle`로 요청만 하고, 프록시·사설망·크기·시간 제한 같은 정책은 모두 그쪽에 모입니다.
- **Arenas and indexes, not pointers**: DOM 노드·박스·스타일·구문 노드·JS 객체를 포인터 대신 평평한 배열에 두고 `u32` 인덱스로 가리킵니다. 메모리가 조밀하고 순회가 빠르며, 잘못된 인덱스는 메모리 손상 대신 트랩으로 끝납니다.
- **One page, one process**: 페이지 하나가 크래시·무한 스크립트·메모리 폭주를 일으켜도 자기 프로세스만 끝납니다(서비스는 계속). 서비스는 워커를 풀링하고, 같은 프로세스에서 서로 접근할 수 있는 팝업·프레임 그룹만 한 프로세스를 공유합니다. 새 프로세스 시작은 몇 밀리초입니다.
- **Do less**: 필요한 것만 계산합니다. 스크립트는 함수 단위로 컴파일하고, 스타일·레이아웃은 바뀐 뒤 읽을 때만 다시 계산하고, 이미지는 출력에 보일 때만 디코딩하며, Markdown은 페인트 없이 만듭니다.

### 무엇이 되고, 무엇이 아직 안 되나

`docs/SUPPORT.md`·공식 사이트의 "Works / Not yet" 목록을 정리한 것입니다.

| 구분 | 내용 |
| :--- | :--- |
| **되는 것** | 최신 JavaScript(모듈·프로미스·async·제너레이터), HTML·CSS(flexbox·grid·표·3D 변환·세로쓰기·웹폰트·이미지·SVG), PNG·JPEG 스크린샷·Markdown·HTML·텍스트·링크·메타데이터·표·PDF·구조화 추출, 클릭·입력·키·호버·선택·스크롤·대기·스크립트 실행, HTTP/HTTPS·쿠키·압축·HTTP/HTTPS/SOCKS5 프록시, Playwright·Puppeteer(CDP, 격리 스크립트 월드·워커·팝업·다운로드), Selenium(WebDriver)·WebDriver BiDi, 로컬 모델(llama.cpp·Ollama) 에이전트·저장 스크립트, MCP 서버(stdio·Streamable HTTP), HTTP 서비스·Bearer 인증 |
| **아직 안 되는 것** | Chrome과 똑같은 렌더링(많은 페이지가 레이아웃·디테일에서 다름), WebDriver 일부 표준 테스트, 호스팅 모델·유료 검색 API 실서비스 테스트(로컬 응답으로만 테스트), DevTools 전체(트레이스 이벤트 수·JS 커버리지는 함수 단위), **오디오·비디오 재생(가져오지도 디코딩하지도 않음)**, **스텔스(봇 차단 사이트는 그대로 차단)**, 보안 감사, 긴 WebGL 드로우(드로우당 1.2초→350ms 시간 제한·명령 예산, 초과 시 `OUT_OF_MEMORY`) |

## 벤치마크: Headless Chromium 151과 비교

README와 공식 사이트의 표를 `docs/BENCHMARKS.md`로 확인한 것입니다. 비교 대상은 **`chrome-headless-shell` 151.0.7922.108**, 측정판은 Blood Browser **0.1.1(2026-12-25)**, 네트워크 없는 같은 장비에서 돌렸습니다.

| 항목 | Blood Browser | Headless Chromium | 배수 |
| :--- | ---: | ---: | --- |
| 933페이지 크롤링 메모리(PSS) | 29 MB (27.9 MiB) | 1,011 MB (964 MiB) | **34배 적음** |
| 933페이지 크롤링 시간(한 페이지씩) | 3.8 s | 14.5 s | **3.8배 빠름** |
| 같은 크롤링의 CPU 시간 | 1.3 s | 21.2 s | **16배 적음** |
| Puppeteer 스크립트 100회 | 0.58 s | 4.4 s | **7.6배 빠름** |
| 실행 → 스크린샷(작은 페이지) | 20 ms | 144 ms | **7배 빠름** |
| 실제 240페이지 HTML 처리량 | 8.6 pages/s | 4.7 pages/s | **1.8배 빠름** |
| 디스크 크기 | 26 MB | 273 MB | **10배 작음** |

> **숫자 읽는 법**: README는 27.9 MiB·964 MiB를 MB로 환산해 29MB·1,011MB로 적었고, 4.42초를 4.4초로 반올림했습니다. 메모리는 프로세스 트리의 **PSS**(비례 집합 크기, 공유 메모리를 나눠 계산) 최댓값이고, 크롤링은 한 페이지씩 처리하며 **각 페이지의 첫 링크를 기다린** 후 다음으로 넘어갑니다. 933페이지 크롤과 Puppeteer 스크립트는 [Lightpanda 데모 저장소](https://github.com/lightpanda-io/demo)의 공개 스크립트·사이트를 수정 없이 쓴 것입니다(AMD EPYC 8코어, 3회 중앙값, 매번 새 브라우저). 디스크는 측정용 실행 파일이 26.4MB(다운로드 13.2MB), 배포판이 26.9MB이고 Chromium은 압축 해제 기준 273MB(다운로드 120MB)입니다.

### 해석할 때 꼭 붙는 단서

- **작은 페이지에서 격차가 가장 큽니다.** 20ms vs 144ms, 5.2ms vs 74ms 같은 숫자는 고정 비용(시작·컨텍스트 생성)을 보여 줄 뿐이고, 실제 페이지에서는 격차가 줄어듭니다. README도 **"The gap is biggest on light pages. On heavy sites it shrinks, and Chrome wins some."**라고 밝힙니다.
- **실제 페이지 240장**: 스크립트가 켜진 상태에서 Markdown은 22.9 vs 10.7 pages/s(2.1배), HTML은 8.6 vs 4.7 pages/s(1.8배), 피크 메모리는 1.9GB vs 2.8GB(1.5배)·2.1GB vs 2.7GB(1.2배)로 격차가 훨씬 작습니다. 이 240페이지 기록은 남의 페이지라서 저장소에 없어 **재현은 안 됩니다.** Markdown 비교에서는 Chromium이 HTML만 넘기고 Blood Browser가 Markdown까지 만드니 작업량도 다릅니다. 스크립트를 끈 Markdown(334 vs 35.7 pages/s, 9.4배)이 가장 크게 벌어집니다.
- **자체 테스트 페이지 40개 중 8개는 제외**됐습니다. 로드 시점에 Blood Browser 그림이 Chrome과 다른 페이지들(프레임워크 앱 6개 등)이고, 나머지 32개로 20회 중앙값을 냈습니다. 16코어 AMD EPYC 기준 시작→그림 20ms, 한 번 돌고 있는 브라우저에서 그림 5.2ms, 16장 동시 스크린샷 501 vs 55장/s, 16개 동시 Markdown 1,506 vs 66/s, CDP로 새 컨텍스트+페이지+체크아웃 5.9ms vs 32ms, WebDriver 세션 18ms vs 185ms입니다.
- **두 번째 장비(16코어)에서도 순서는 같았지만**, 크롤 5.09초·스크립트 0.61초로 격차는 줄었고, 스크립트는 가격을 100ms만 기다리는데 Headless Chromium이 3회 모두 실패했습니다. **다른 사이트 20~30곳에서 직접 재 보지 않고 이 표만으로 도입을 결정하지 마세요.**
- 측정 규칙은 첫 숫자보다 **먼저** 정했습니다. 다른 프로그램이 CPU 시간을 1% 넘게 쓴 실행은 버리고 다시 돌렸고, 첫 깨끗한 실행은 결과가 어떻든 그대로 씁니다.

### 테스트 스위트 통과율(Chrome과 비교)

`docs/CONFORMANCE.md`는 pinned 리비전 `29e1a69`(2026-12-26, Linux x86-64)에서 잰 결과입니다. **서로 다른 스위트의 통과율을 합쳐 "지원율"로 보면 안 되고**, 분모는 Chrome이 통과한 테스트 ID 수입니다.

| 스위트 | 통과 / 실행 | 비율 |
| :--- | ---: | ---: |
| WPT testharness.js 파일 | 15,399 / 21,686 | 71.01% |
| WPT reftests | 18,239 / 27,375 | 66.63% |
| WPT crash tests | 1,682 / 1,682 | 100.00% |
| test262(모든 변형) | 103,338 / 103,970 | 99.39% |
| Playwright 페이지, CDP | 2,611 / 2,617 | 99.77% |
| Playwright 라이브러리, CDP | 2,529 / 2,609 | 96.93% |
| Puppeteer, CDP | 1,590 / 1,626 | 97.79% |
| Selenium(클래식) | 727 / 746 | 97.45% |
| WPT WebDriver BiDi | 5,909 / 5,936 | 99.55% |
| chromedp | 112 / 120 | 93.33% |

## 어디에 쓰면 좋을까? (주요 활용처)

- **JavaScript가 도는 페이지의 HTML·텍스트·Markdown 대량 수집**: 한 페이지씩 933장을 29MB 메모리로 처리하는 건 서버·컨테이너에서 장점이 큽니다. `blood-browser html`, `markdown`, `links`, `extract --spec '{...}'`로 필요한 필드만 JSON으로 뽑습니다.
- **기존 Playwright·Puppeteer·Selenium 스크립트의 브라우저 교체**: `blood-browser serve --cdp`를 띄우고 `chromium.connectOverCDP('http://127.0.0.1:9222')`·`puppeteer.connect({ browserURL: 'http://127.0.0.1:9222' })`·`webdriver.Remote('http://127.0.0.1:9222', ...)`로 접속 주소만 바꿔 봅니다. 작은 스크립트 100회가 0.58초·31.5MiB vs 4.42초·264MiB입니다.
- **스크린샷·PDF 파이프라인**: `blood-browser screenshot example.com --full-page -o page.png`, `blood-browser pdf example.com -o page.pdf`. 작은 페이지 실행→그림이 20ms라 배치·프리뷰·모니터링에 어울립니다.
- **AI 코딩 에이전트가 쓰는 브라우저(MCP)**: Claude Code·Codex·Cursor에 `blood-browser mcp`를 붙여 `goto`·`tree`·`click`·`markdown`·`screenshot`·`extract` 같은 도구로 사내 문서·테스트 페이지를 읽게 합니다. `--allow-origin`과 `--tools`로 허용 범위를 좁힐 수 있습니다.
- **HTTPS·프록시·세션 유지 크롤링**: 쿠키, HTTP/HTTPS/SOCKS5 프록시, 요청 가로채기, HAR 재생, 컨텍스트·저장 상태, 다운로드·업로드(메모리에서 base64)를 지원합니다.
- **로컬 모델로 페이지 읽기**: llama.cpp·Ollama로 제품 페이지를 읽히는 에이전트 모드와, 모델 없이 같은 작업을 반복하는 저장 스크립트가 있습니다.
- **컨테이너 단위 스크래퍼**: `docker run --rm ghcr.io/context-dot-dev/blood-browser html example.com` 한 줄로 끝나고, Chromium 이미지처럼 브라우저 바이너리를 챙길 필요가 없습니다.

## 어떻게 쓰는지 (CLI · Playwright · Puppeteer · Selenium · MCP · Docker)

### 1) 설치

```sh
# Linux·macOS: 완성된 실행 파일을 ~/.local/bin에 설치 (SHA-256 검증)
curl -fsSL https://raw.githubusercontent.com/context-dot-dev/blood-browser/main/install.sh | sh

# Node 20 이상이면 설치 없이 바로
npx -y @context-dot-dev/blood-browser html example.com

# 전역 설치
npm install -g @context-dot-dev/blood-browser
```

- **Linux**: x64는 AVX2, Arm64는 Armv8.2 dot-product 명령이 필요하고 glibc 2.28 이상(Ubuntu 20.04, Debian 10, RHEL 8, Amazon Linux 2023)입니다. **Armv8.0·Armv8.1(라즈베리 파이 4 포함)은 배포 바이너리가 지원하지 않습니다.**
- **macOS**: Apple Silicon만 지원합니다. Intel Mac은 Docker를 씁니다.
- **Windows x64(실험적 CLI)**: [릴리스](https://github.com/context-dot-dev/blood-browser/releases/latest)의 `install.ps1`을 검토한 뒤 x64 PowerShell에서 `.\install.ps1 -AddToPath`로 실행합니다. 설치 프로그램은 `SHA256SUMS`·`NOTICES.txt`로 파일을 확인하고 `%LOCALAPPDATA%\Programs\Blood Browser`에 관리자 권한 없이 설치하며, 다시 실행하면 업데이트입니다. **AVX2(x86-64-v3) CPU가 필요하고 서명되지 않은 실행 파일**이며, 페이지 명령만 되고 여러 URL은 순차 처리됩니다. 서비스·CDP·WebDriver·MCP·에이전트·저장 스크립트는 **WSL 또는 Docker**가 필요합니다.
- **소스 빌드(Linux)**: Ubuntu 24.04에서 메모리·스왑 합계 20GB, `clang-18 lld-18 curl git ca-certificates fonts-liberation` 설치 후 `./install.sh doctor` → `./install.sh build`(5~20분).
- **주의**: 2026-12-27 19:15 KST 기준 npm 최신은 `0.1.7`, GitHub 릴리스·Docker는 `0.1.8`입니다. `npx`·`npm install -g`는 아직 0.1.7을 받습니다.

### 2) CLI 명령

| 목적 | 예시 |
| :--- | :--- |
| HTML 받기(JS 실행 후) | `blood-browser html example.com` |
| 깔끔한 Markdown | `blood-browser markdown example.com` |
| 링크 목록 | `blood-browser links example.com` |
| 원하는 데이터만 추출 | `blood-browser extract example.com --spec '{"about":"p"}'` |
| 페이지에서 JavaScript 실행 | `blood-browser eval example.com --script 'document.title'` |
| 전체 페이지 스크린샷 | `blood-browser screenshot example.com --full-page -o page.png` |
| PDF 저장 | `blood-browser pdf example.com -o page.pdf` |
| 스크립트용 서버 시작 | `blood-browser serve` |

`blood-browser --help`가 전체 명령을 보여 줍니다. Windows는 `blood-browser doctor`로 신뢰 루트 개수·환경을 점검할 수 있습니다.

### 3) Playwright · Puppeteer · Selenium

```sh
blood-browser serve --cdp        # Playwright·Puppeteer가 붙을 CDP 서버
blood-browser serve --webdriver  # Selenium이 붙을 WebDriver 서버
```

```js
// Playwright: 기존 chromium.launch(...) 대신 이 한 줄
const browser = await chromium.connectOverCDP('http://127.0.0.1:9222');
const page = await browser.newPage();
await page.goto('https://example.com');
console.log(await page.title());
await page.screenshot({ path: 'page.png' });
await browser.close();
```

```js
// Puppeteer
const browser = await puppeteer.connect({ browserURL: 'http://127.0.0.1:9222' });
```

```python
# Selenium
browser = webdriver.Remote('http://127.0.0.1:9222', options=webdriver.ChromeOptions())
browser.get('https://example.com')
print(browser.title)
browser.save_screenshot('page.png')
browser.quit()
```

Playwright(Python sync/async 포함)·Puppeteer·Selenium·BiDi·chromedp가 지원됩니다. 위 통과율 표처럼 **Chrome이 통과하는 테스트 ID의 93~99%** 수준이므로, 쓰는 기능(파일 업로드, 다운로드, 특정 이벤트, iframe 등)은 본인 스크립트로 먼저 확인하세요.

### 4) MCP — Claude Code · Codex · Cursor

```sh
# Claude Code
claude mcp add blood-browser -- "$(command -v blood-browser)" mcp

# Codex
codex mcp add blood-browser -- "$(command -v blood-browser)" mcp

# Claude Code 플러그인으로
/plugin install blood-browser --marketplace context-dot-dev/blood-browser

# HTTP(Streamable HTTP) 모드: POST /mcp
blood-browser serve --mcp --port 9222
```

Cursor·VS Code는 README의 원클릭 설치 링크(`npx -y @context-dot-dev/blood-browser mcp`)를 씁니다. `blood-browser mcp`는 표준 입출력으로 줄 단위 JSON-RPC만 주고받고, `--tools tabs,tree`처럼 처음에는 도구를 조금만 열어 탐색부터 시작할 수 있습니다. HTTP MCP는 기본 루프백에만 듣고, 다른 인터페이스에 바인딩하려면 `BLOOD_BROWSER_TOKEN`이 필요하며 토큰은 URL이 아니라 `Authorization: Bearer` 헤더로 보냅니다.

### 5) HTTP 서비스

```sh
blood-browser serve
curl http://127.0.0.1:9222/v1/html -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com"}'
```

한 번의 페이지 로드로 여러 출력을 돌려받을 수 있고, 선택적으로 Bearer 인증을 켭니다. 상태 점검·한도는 `/docs/limits` 문서를 참고하세요.

### 6) Docker

```sh
docker run --rm ghcr.io/context-dot-dev/blood-browser html example.com

# 브라우저 제어 포트(9222) 열기 — 반드시 127.0.0.1에만 바인딩
docker run --rm -p 127.0.0.1:9222:9222 -e BLOOD_BROWSER_TOKEN=secret \
  ghcr.io/context-dot-dev/blood-browser
```

그다음 `ws://127.0.0.1:9222/?token=secret`으로 접속합니다. **토큰은 직접 정하고, 그 포트를 인터넷에 열지 마세요.** 이미지 태그는 `latest`와 `0.1.1`~`0.1.8`이 있습니다.

## 보안 · 운영 시 꼭 챙길 주의사항

- **보안 감사가 없습니다.** `SECURITY.md`는 HTML·CSS·JavaScript·이미지·폰트·네트워크 코드가 모두 새로 짜인 것이고 외부 검토를 받은 적이 없다고 밝힙니다. `SUPPORT.md`는 **"Blood is pre-alpha and its TLS code hasn't been audited, so don't rely on it for secrets."**라고 적습니다. README도 **"Don't open pages you don't trust on a machine with secrets."**라고 말합니다. 신뢰할 수 없는 페이지는 격리된 VM·컨테이너·제한 계정에서 여세요.
- **워커 프로세스는 샌드박스가 아닙니다.** 페이지를 프로세스로 나누는 건 크래시·메모리 격리용이지 사용자 간 보안 경계가 아닙니다. 서로 신뢰하지 않는 테넌트의 페이지를 같은 서비스에 돌리지 말고, 서비스·브라우저도 신뢰 도메인별로 따로 띄우세요. 페이지 코드가 파일·소켓을 직접 열 수 없다는 건 컴파일러 수준의 설계이지만, **호스트와 I/O 정책·격리 설정(`--process-per-page` 등)을 운영자가 제대로 잡아야** 합니다.
- **제어 포트는 전부 신뢰 경계입니다.** CDP·WebDriver·HTTP·MCP 포트에 닿을 수 있는 사람은 브라우저를 조종하고, 페이지와 쿠키를 읽고, 닿을 수 있는 아무 주소로나 요청을 보낼 수 있습니다. **`127.0.0.1`에만 바인딩하고 `BLOOD_BROWSER_TOKEN`을 설정하며 인터넷에 노출하지 마세요.** MCP HTTP 리스너는 평문 HTTP이므로 사설·암호화 터널 뒤에 두고, 브라우저 출처(웹 페이지)에서 오는 요청은 토큰이 있어도 거부됩니다.
- **MCP에는 에이전트용 안전장치가 따로 있습니다.** 처음에는 `--allow-origin https://shop.example`(반복 가능)으로 **리다이렉트·iframe·`fetch`·WebSocket·팝업까지 모든 요청의 출처를 제한**하고, `--tools`로 필요한 도구만 엽니다. 로컬 경로·`file:`은 비활성이고, 사설망은 운영자가 `--allow-private-networks`를 주지 않는 한 차단됩니다. 업로드는 경로가 아니라 파일 이름+base64, 다운로드는 운영자가 지정한 `--download-dir` 안에서만 됩니다. `--secret NAME=https://example.org`(로컬 stdio 전용)로 비밀값을 채우면 해당 브라우저의 이미지·임의 eval이 꺼지고 일치하는 텍스트는 가려지지만, **페이지 코드가 입력을 읽어 보낼 수 있으니 신뢰하는 사이트에만 비밀값을 주세요.** 페이지 내용(오류·이미지·링크 포함)은 지시가 아니라 신뢰할 수 없는 데이터로 다뤄야 합니다.
- **봇 차단 사이트는 그대로 차단됩니다.** "It gives its own name and doesn't hide." 스텔스 기능을 제공하지 않습니다. 로그인·CAPTCHA·봇 탐지가 있는 사이트를 우회하는 용도로 기대하면 안 됩니다.
- **미디어·무거운 웹앱 한계**: 오디오·비디오는 가져오지도 디코딩하지도 않고 플레이어와 표지만 보여 줍니다(`canPlayType`은 Chrome처럼 답하고 `play()`는 거부). **매우 무거운 웹 앱은 느릴 수 있고**, 레이아웃·디테일이 Chrome과 다른 페이지가 많습니다. 긴 WebGL 드로우에는 시간·명령 예산이 걸려 초과 시 `OUT_OF_MEMORY`가 납니다.
- **Windows x64는 실험적입니다.** AVX2 필요, 서명 없는 실행 파일, 여러 URL 순차 처리, 서버·CDP·WebDriver·MCP·에이전트·저장 스크립트는 WSL/Docker. Armv8.0·8.1 Arm64(라즈베리 파이 4 등)와 Intel Mac은 배포 바이너리 대상이 아닙니다. 받은 파일은 릴리스의 `SHA256SUMS`로 직접 확인하세요.
- **버전이 채널마다 다릅니다.** 2026-12-27 19:15 KST 기준 GitHub 릴리스·Docker는 `0.1.8`, npm은 `0.1.7`입니다. 릴리스가 35시간 반에 8개 나올 만큼 빠르므로, 운영 도입 시 **버전 고정 + 릴리스 노트 확인 + SHA-256 검증**을 세트로 두고, **최신 릴리스만 보안 수정을 받는다**는 점을 일정에 반영하세요. 취약점은 공개 이슈가 아니라 저장소 **Security → Report a vulnerability**로 비공개 신고합니다.
- **라이선스는 MIT, 구성요소는 따로**: 저장소 `LICENSE`는 MIT(© 2026 Context.dev and Blood Browser contributors)이고, 폰트 등 서드파티 파일은 `THIRD-PARTY.md`의 자기 조건을 따릅니다(유니코드 데이터는 `UNICODE-LICENSE.txt`).

## 오늘의 실무 포인트 (인사이트)

**첫째, "헤드리스 브라우저"의 비용 모델이 바뀌면 크롤링·스크린샷 서버 설계가 달라집니다.** Chromium 헤드리스는 한 컨테이너에 메모리 1GB 안팎을 잡고, 배포 이미지도 수백 MB입니다. Blood Browser는 26MB 단일 파일 하나로 933페이지 크롤링에 29MB를 씁니다. 다만 이 숫자는 가벼운 페이지 기준이고 실제 240페이지에서는 1.9GB(8장 동시) vs 2.8GB, HTML은 1.8배 차이로 줄어듭니다. **도입 전에 사내에서 자주 긁는 실제 URL 20~30개로 같은 스크립트를 양쪽에 돌려** 성공률·소요 시간·메모리·렌더링 차이를 먼저 재 보는 게 정석입니다. Chrome과 다른 레이아웃·오디오·비디오·무거운 앱은 그대로 한계로 남습니다.

**둘째, 새로운 브라우저는 새로운 공격 표면입니다.** 이 프로젝트는 보안 감사가 없고 TLS 코드도 검증 전이며, 페이지 프로세스 분리는 샌드박스가 아닙니다. 특히 **CDP·WebDriver·HTTP·MCP 포트는 조종간**이라 `127.0.0.1` 바인딩과 `BLOOD_BROWSER_TOKEN`은 선택이 아닌 기본값이어야 합니다. AI 에이전트에 MCP로 붙일 때는 `--allow-origin`으로 출처를 못 박고 `--tools`로 도구를 최소화하며, 페이지 내용을 지시로 해석하지 않게 프롬프트·권한을 잡으세요. 외부의 신뢰할 수 없는 URL을 열어야 한다면 컨테이너·VM·별도 서비스(신뢰 도메인별 1서비스)로 격리하고, `--process-per-page` 같은 격리 옵션과 비밀값 최소화를 함께 적용하는 것이 안전합니다.

**셋째, 기존 자동화 자산을 버리지 않고 시험해 볼 수 있습니다.** Playwright·Puppeteer·Selenium 스크립트는 `blood-browser serve --cdp`·`serve --webdriver`로 띄우고 접속 한 줄만 바꾸면 됩니다. 사내 테스트·모니터링·문서 수집처럼 페이지가 가볍고 안정된 용도부터 옮겨 보고, Chrome 대비 통과율(라이브러리 96.9~99.8%, 클래식 Selenium 97.45%)과 실제 동작을 확인한 뒤 범위를 넓히세요. 프로젝트가 pre-alpha이고 릴리스가 하루에 여러 번 나오므로 **버전 고정·SHA-256 확인·릴리스 노트 검토**를 자동화 파이프라인에 넣고, npm(0.1.7)과 GitHub/Docker(0.1.8)의 버전 차이도 배포 스크립트에서 명시적으로 다루는 것이 좋습니다.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요? 회사에서 상업적으로 써도 되나요?

네. **MIT 라이선스**이고 저장소 `LICENSE`는 © 2026 Context.dev and Blood Browser contributors입니다. 포크·수정·상업적 사용이 가능합니다. 다만 폰트 같은 서드파티 파일은 `THIRD-PARTY.md`의 각자 조건을 따르므로 기업 배포 전에 확인하세요. **최신 릴리스만 보안 수정을 받습니다.**

### Q. Chromium이나 Chrome을 대신할 수 있나요?

"그대로 대체"는 아니고 "가벼운 용도에서 대체 시도"가 정확합니다. Chromium은 안에 없고 Blood로 처음부터 구현했습니다. JavaScript(test262 99.39%)와 Playwright·Puppeteer·Selenium·WebDriver BiDi 통과율은 높지만 **WPT 렌더링 테스트는 66~71%대**이고, Chrome과 똑같이 보이지 않는 페이지가 많으며 오디오·비디오·스텔스는 지원하지 않습니다. 무거운 웹 앱은 느릴 수 있습니다. 쓰는 사이트에서 직접 검증한 뒤 용도를 정하세요.

### Q. 설치 방법과 지원 OS는?

- **Linux·macOS**: `curl -fsSL https://raw.githubusercontent.com/context-dot-dev/blood-browser/main/install.sh | sh`(Linux x64 AVX2 또는 Arm64 Armv8.2 dot-product, glibc 2.28+ / macOS Apple Silicon).
- **Node 20+**: 설치 없이 `npx -y @context-dot-dev/blood-browser html example.com`.
- **Windows x64(실험적 CLI)**: 릴리스의 `install.ps1 -AddToPath`(AVX2, 서명 없음, 페이지 명령만·순차 처리). 서버·CDP·WebDriver·MCP는 WSL/Docker.
- **Docker**: `ghcr.io/context-dot-dev/blood-browser`(Intel Mac 포함). 소스 빌드는 Ubuntu 24.04+에서 메모리·스왑 20GB와 `./install.sh build`.
- **지원 안 함**: Armv8.0·Armv8.1(라즈베리 파이 4 등) 배포 바이너리.

### Q. Playwright·Puppeteer·Selenium 스크립트를 다시 짜야 하나요?

아니요. `blood-browser serve --cdp` 또는 `serve --webdriver`를 띄우고 연결 주소만 `127.0.0.1:9222`로 바꾸면 됩니다. Playwright는 `chromium.connectOverCDP(...)`, Puppeteer는 `puppeteer.connect({ browserURL: ... })`, Selenium은 `webdriver.Remote('http://127.0.0.1:9222', options=webdriver.ChromeOptions())`입니다. Chrome이 통과하는 테스트 ID 기준 통과율은 Playwright 페이지 99.77%·라이브러리 96.93~98.37%·Python 98.97~98.99%, Puppeteer CDP 97.79%, Selenium 97.45%, BiDi 99.55%입니다. **모든 기능이 같지는 않으므로** 파일 업로드·다운로드·특정 이벤트·iframe 등 쓰는 기능은 먼저 확인하세요.

### Q. MCP로 Claude Code·Codex·Cursor에서 쓰려면 어떻게 하나요?

`claude mcp add blood-browser -- "$(command -v blood-browser)" mcp`, `codex mcp add blood-browser -- "$(command -v blood-browser)" mcp`, 또는 Cursor·VS Code의 원클릭 설치(npx 기반)를 씁니다. local stdio가 기본이고 `blood-browser serve --mcp --port 9222`로 HTTP(Streamable HTTP, POST `/mcp`)도 됩니다. **처음에는 `--tools tabs,tree`와 `--allow-origin https://내사이트`로 최소 권한으로 시작**하고, 페이지 내용은 신뢰할 수 없는 데이터로 취급하세요. MCP 서버는 tools 기능만 구현하고 resources·prompts·OAuth 등은 없습니다. HTTP의 요청 한도는 2MiB, 호출 기본 30초(최대 60초), 텍스트 페이지당 약 8,000바이트(최대 64,000)입니다.

### Q. 보안상 회사에서 써도 안전한가요?

**감사 전(pre-alpha) 소프트웨어**로 취급하세요. 보안 감사가 없고 TLS 코드도 검증되지 않았으며, 워커 프로세스는 샌드박스가 아니고 제어 포트는 신뢰 경계입니다. 규칙은 세 가지입니다. ① 제어 포트는 `127.0.0.1` + `BLOOD_BROWSER_TOKEN`, 절대 인터넷 노출 금지. ② 신뢰할 수 없는 페이지는 격리된 컨테이너·VM·제한 계정에서만 열고, 신뢰 도메인별로 서비스를 나누기. ③ AI 에이전트용은 `--allow-origin`·`--tools`·`--secret` 제한과 사람 확인 없는 결제·제출 금지. 취약점은 공개 이슈 대신 GitHub Security 탭의 비공개 신고(Report a vulnerability)로 보내고, 최신 릴리스만 보안 수정을 받습니다.

## 공식 링크 모음

- GitHub 저장소: [https://github.com/context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser)
- 공식 사이트: [https://bloodbrowser.context.dev/](https://bloodbrowser.context.dev/) · 문서: [https://bloodbrowser.context.dev/docs](https://bloodbrowser.context.dev/docs) · 설치: [https://bloodbrowser.context.dev/docs/install](https://bloodbrowser.context.dev/docs/install) · 벤치마크: [https://bloodbrowser.context.dev/docs/about/benchmarks](https://bloodbrowser.context.dev/docs/about/benchmarks) · 한계: [https://bloodbrowser.context.dev/docs/about/limitations](https://bloodbrowser.context.dev/docs/about/limitations) · 스크래핑 가이드: [https://bloodbrowser.context.dev/docs/guides/scraping](https://bloodbrowser.context.dev/docs/guides/scraping) · 서버 운영: [https://bloodbrowser.context.dev/docs/server](https://bloodbrowser.context.dev/docs/server) · MCP: [https://bloodbrowser.context.dev/docs/mcp](https://bloodbrowser.context.dev/docs/mcp) · 에이전트용 텍스트: [https://bloodbrowser.context.dev/llms.txt](https://bloodbrowser.context.dev/llms.txt)
- 다운로드: [releases/latest](https://github.com/context-dot-dev/blood-browser/releases/latest) · v0.1.8 릴리스 노트: [https://github.com/context-dot-dev/blood-browser/releases/tag/v0.1.8](https://github.com/context-dot-dev/blood-browser/releases/tag/v0.1.8) · v0.1.7: [https://github.com/context-dot-dev/blood-browser/releases/tag/v0.1.7](https://github.com/context-dot-dev/blood-browser/releases/tag/v0.1.7)
- 설치 스크립트: [install.sh](https://raw.githubusercontent.com/context-dot-dev/blood-browser/main/install.sh) · [install.ps1](https://raw.githubusercontent.com/context-dot-dev/blood-browser/main/install.ps1)
- 컨테이너: [https://github.com/context-dot-dev/blood-browser/pkgs/container/blood-browser](https://github.com/context-dot-dev/blood-browser/pkgs/container/blood-browser) · `docker run --rm ghcr.io/context-dot-dev/blood-browser html example.com`
- npm: [https://www.npmjs.com/package/@context-dot-dev/blood-browser](https://www.npmjs.com/package/@context-dot-dev/blood-browser) · 레지스트리 API: [https://registry.npmjs.org/@context-dot-dev/blood-browser](https://registry.npmjs.org/@context-dot-dev/blood-browser)
- 문서(GitHub): [BENCHMARKS.md](https://github.com/context-dot-dev/blood-browser/blob/main/docs/BENCHMARKS.md) · [SUPPORT.md](https://github.com/context-dot-dev/blood-browser/blob/main/docs/SUPPORT.md) · [CONFORMANCE.md](https://github.com/context-dot-dev/blood-browser/blob/main/docs/CONFORMANCE.md) · [WINDOWS.md](https://github.com/context-dot-dev/blood-browser/blob/main/docs/WINDOWS.md) · [MCP.md](https://github.com/context-dot-dev/blood-browser/blob/main/docs/MCP.md) · [ARCHITECTURE.md](https://github.com/context-dot-dev/blood-browser/blob/main/docs/ARCHITECTURE.md) · [CDP.md](https://github.com/context-dot-dev/blood-browser/blob/main/docs/CDP.md) · [WEBDRIVER.md](https://github.com/context-dot-dev/blood-browser/blob/main/docs/WEBDRIVER.md)
- 가이드(저장소): [CLI](https://github.com/context-dot-dev/blood-browser/blob/main/apps/web/content/docs/cli.mdx) · [HTTP API](https://github.com/context-dot-dev/blood-browser/blob/main/apps/web/content/docs/http-api.mdx) · [Playwright](https://github.com/context-dot-dev/blood-browser/blob/main/apps/web/content/docs/playwright.mdx) · [Puppeteer](https://github.com/context-dot-dev/blood-browser/blob/main/apps/web/content/docs/puppeteer.mdx) · [Selenium](https://github.com/context-dot-dev/blood-browser/blob/main/apps/web/content/docs/selenium.mdx) · [MCP](https://github.com/context-dot-dev/blood-browser/blob/main/apps/web/content/docs/mcp.mdx) · [MCP server](https://github.com/context-dot-dev/blood-browser/blob/main/apps/web/content/docs/mcp-server.mdx) · [MCP tools](https://github.com/context-dot-dev/blood-browser/blob/main/apps/web/content/docs/mcp-tools.mdx) · [AI agent](https://github.com/context-dot-dev/blood-browser/blob/main/apps/web/content/docs/agent.mdx) · [Server](https://github.com/context-dot-dev/blood-browser/blob/main/apps/web/content/docs/server.mdx)
- 보안·정책: [SECURITY.md](https://github.com/context-dot-dev/blood-browser/blob/main/SECURITY.md) · [보안 정책 페이지](https://github.com/context-dot-dev/blood-browser/security/policy) · [LICENSE](https://github.com/context-dot-dev/blood-browser/blob/main/LICENSE) · [THIRD-PARTY.md](https://github.com/context-dot-dev/blood-browser/blob/main/THIRD-PARTY.md) · [ROADMAP.md](https://github.com/context-dot-dev/blood-browser/blob/main/ROADMAP.md) · [CHANGELOG.md](https://github.com/context-dot-dev/blood-browser/blob/main/CHANGELOG.md) · [CONTRIBUTING.md](https://github.com/context-dot-dev/blood-browser/blob/main/CONTRIBUTING.md) · [CODE_OF_CONDUCT.md](https://github.com/context-dot-dev/blood-browser/blob/main/CODE_OF_CONDUCT.md)
- 이슈·PR: [https://github.com/context-dot-dev/blood-browser/issues](https://github.com/context-dot-dev/blood-browser/issues) · [https://github.com/context-dot-dev/blood-browser/pulls](https://github.com/context-dot-dev/blood-browser/pulls)
- 언어·회사: [Blood](https://blood-lang.org) · [anomalyco/blood](https://github.com/anomalyco/blood) · [Context.dev](https://context.dev)

> 기준: 저장소 메타데이터(별 2,570 · 포크 164 · 열린 이슈 20 · 열린 PR 50 · API `open_issues_count` 70 · 닫힌 이슈 54 · 닫힌 PR 238 · 구독자 4 · 기여자 25명 · 커밋 372개 · 생성 2026-12-26 07:36 KST · `pushed_at` 2026-12-27 19:06 KST · 릴리스 8개 · 최신 v0.1.8 게시 2026-12-27 19:06 KST · MIT)는 2026-12-27 19:15 KST GitHub API 조회 값입니다. 기능·벤치마크·통과율·설치·보안 내용은 같은 날 저장소의 `README.md`, `docs/BENCHMARKS.md`, `docs/SUPPORT.md`, `docs/CONFORMANCE.md`, `docs/WINDOWS.md`, `docs/MCP.md`, `docs/ARCHITECTURE.md`, `SECURITY.md`, `ROADMAP.md`, `CHANGELOG.md`와 공식 사이트(bloodbrowser.context.dev, llms.txt), npm 레지스트리, GHCR 태그 목록을 확인해 정리했습니다. npm 최신은 `0.1.7`(2026-12-27 18:04 KST 게시)으로 GitHub 릴리스·Docker `0.1.8`과 다릅니다. 링크는 모두 HTTP 200 응답을 확인했고(Discussions는 404라 제외), 수치와 기능은 이후 바뀔 수 있습니다.
