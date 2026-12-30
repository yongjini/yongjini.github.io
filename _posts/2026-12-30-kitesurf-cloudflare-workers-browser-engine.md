---
layout: post
title: "[오픈소스 추천] cloudflare/kitesurf — Chromium도 컨테이너도 없이 Workers 위에서 도는 실험적 브라우저 엔진 (★ 3,201 · Apache-2.0 · TypeScript/Rust)"
description: "Chromium도 컨테이너도 없이 Cloudflare Workers 위에서 HTML·CSS·JS를 실행하는 실험적 브라우저 엔진 Kitesurf. CDP·Puppeteer 호환, WPT 97.2%, 벤치마크, Workers Paid·샌드박스 주의점까지 정리합니다."
date: 2026-12-30 21:40:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "Kitesurf", "CloudflareWorkers", "브라우저엔진", "CDP", "AI에이전트"]
image:
  path: /images/kitesurf-2026-12-30.png
  alt: "cloudflare/kitesurf 대표 이미지 — 크림색 배경의 파스텔 톤 아이소메트릭 일러스트. 둥근 플랫폼 위에서 흰색·라보엔더 로봇이 무지개색 카이트(연)의 컨트롤 바를 잡고 있고, 연의 줄은 웹페이지가 그려진 브라우저 창으로 이어집니다. 주변에는 반투명한 서버리스 큐브 더미(Workers), 작은 페이지가 든 유리 상자(isolate 샌드박스), 산 그림과 해가 있는 스크린샷 카드, 종이 문서 아이콘이 점선 경로로 연결된 모습(텍스트·로고 없음)"
permalink: /cloudflare-kitesurf-workers-browser-engine/
---

AI 에이전트에게 브라우저를 쥐여 주는 일은 보통 **Chromium 컨테이너 한 대를 띄우는 것**입니다. Playwright나 Puppeteer로 스크린샷을 찍고 HTML을 긁으려면 데스크톱용 브라우저 프로세스를 통째로 올려야 하고, 그 한 세션이 메모리를 수백 MiB씩 잡아먹습니다. Cloudflare가 공개한 공식 비교표에서도 HTML 추출 한 번의 메모리는 Chromium(Browser Run) 쪽이 **273.7 MiB**, Kitesurf가 **39.4 MiB**였습니다. 에이전트가 한 작업에 페이지 수십 개를 오가면 이 차이가 그대로 비용과 동시 처리량이 됩니다.

[cloudflare/kitesurf](https://github.com/cloudflare/kitesurf)(이하 Kitesurf)는 그 전제를 바꿔 보려는 실험입니다. 저장소 한 줄 소개는 **“Kitesurf is an experimental browser engine that runs on Cloudflare Workers.”** README 첫 문단은 이렇게 이어집니다. **“It parses HTML, applies CSS, runs page JavaScript, and renders screenshots without Chrome or a browser container.”** — Chrome도, 브라우저 컨테이너도 없이 HTML을 파싱하고 CSS를 입히고 페이지 자바스크립트를 실행해 스크린샷까지 만든다는 뜻입니다.

그리고 **Chrome DevTools Protocol(CDP)** 을 그대로 말합니다. README의 표현은 **“Kitesurf speaks the Chrome DevTools Protocol (CDP), so you can use it with CDP clients such as Puppeteer.”** 이미 쓰고 있는 Puppeteer·Playwright·chrome-remote-interface·Chrome DevTools·chrome-devtools-mcp를 엔진 주소만 바꿔 붙일 수 있다는 말입니다. 공식 사이트 [kitesurf.dev](https://kitesurf.dev/)의 문구는 더 직설적입니다. **“The browser for the Agentic Cloud”** — 에이전트의 클라우드 곁에 두는, 상태 없는(stateless) 브라우저입니다.

저장소는 **2026년 9월 30일 17:51 KST**(UTC 08:51)에 공개됐고, 이 글을 쓰는 **2026년 12월 30일 21:48 KST** 기준 별(★) **3,201개** · 포크 **207개** · 주 언어 **TypeScript**(+ Rust 28.7%) · 라이선스 **Apache-2.0** · 릴리스 **0개**(태그 18개, 최신 `2026.12.7`) · `main` 커밋 **1,068개** · 기여자 **9명**입니다. Cloudflare 공식 블로그가 2026년 8월 6일 “Introducing Kitesurf”로 먼저 공개한 뒤 “오픈소스로 곧 공개하겠다”고 약속했고, 9월 28일 업데이트 글을 거쳐 9월 30일 이 저장소가 문을 열었습니다.

이 글에서는 GitHub API와 저장소 문서(README·AGENTS.md·SECURITY.md·CONTRIBUTING.md·LICENSE/NOTICE·패키지 일부), Cloudflare 공식 블로그 2편, Browser Run 문서, kitesurf.dev의 WPT·벤치마크 페이지를 직접 대조해 확인한 내용으로 정리합니다. 무엇이 들어 있고(Engine·PageScript·PageRenderer·SandboxOutbound), HTML·CSS·JS를 각각 어떤 엔진이 맡고, 무엇이 아직 안 되며, 앞서 다룬 브라우저·에이전트 오픈소스 3종과 무엇이 다른지, 그리고 설치·배포 명령과 **유료 플랜·샌드박스·인증** 주의점을 한 번에 다룹니다.

> **이미지 안내**: 맨 위 대표 이미지는 이 글을 위해 새로 만든 AI 개념 일러스트(1344×756, 텍스트·로고 없음)입니다. 저장소의 로고(`.github/assets/kitesurf_logo.png`)나 스크린샷은 싣지 않았고, 본문에 인용한 문장은 짧은 인용과 출처 표시로만 사용했습니다.

## 3줄 핵심 요약

- **Workers 위에서 HTML·CSS·JS를 직접 돌리는 실험적 브라우저 엔진**: ★ **3,201** · 포크 **207** · `open_issues_count` **55**(열린 이슈 **23** + 열린 PR **32**) · 라이선스 **Apache-2.0** · 릴리스 **0**(태그 18, 최신 `2026.12.7`) · **TypeScript 60.3% + Rust 28.7%** · 2026-09-30 공개 후 3개월. Chromium 프로세스도 컨테이너도 없이 페이지를 파싱·레이아웃·페인트해 스크린샷·PDF·HTML을 뽑고, **CDP**로 말을 걸어 Puppeteer·Playwright·Chrome DevTools·chrome-devtools-mcp가 그대로 붙습니다.
- **역할을 잘게 쪼갠 무상태 구조**: 공개 진입점인 **Engine Worker**가 CDP WebSocket을 잡고, 페이지마다 **Dynamic Workers**로 새 **PageScript** isolate(깨끗한 `globalThis` + DOM shim + Boa)를 띄우며, 픽셀은 상태 없는 **PageRenderer**가 Blitz paint·Vello CPU로 굽습니다. 네트워크는 **SandboxOutbound** 한 곳만 만져 CORS·브라우저형 헤더·페이지별 쿠키 항아리를 강제하고 정책 위반은 403입니다. Rust 코어(Blitz·Stylo·Taffy·Parley·Boa·Krilla)를 Wasm으로 컴파일합니다.
- **“실험적”이라는 말을 그대로 믿어야 한다**: Cloudflare 계정에 직접 배포해 페이지 isolate를 만들려면 **Dynamic Workers**가 필요해 **Workers Paid 플랜**이 전제이고, 로컬 workerd·Docker는 “강화된 샌드박스가 아니라서” 신뢰할 수 없는 사이트를 열면 안 됩니다. 엔진 자체엔 **인증·속도 제한이 없어** Cloudflare Access·게이트웨이·`EngineHost.admit`이 필수입니다. WebGL·WebGPU·WebAudio·WebRTC·동영상 재생·동기 XHR·iframe 내부 스크립트는 범위 밖이고, 표준 구현도 아직 부분적입니다(저장소 스스로 **proof of concept**라 부릅니다).

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [cloudflare/kitesurf](https://github.com/cloudflare/kitesurf) · 기본 브랜치 `main` · **2026-09-30 17:51 KST** 생성 · 저장소 크기 **115,545 KB**(약 112.8 MB) · GitHub 주제 2개(`agents`, `browser-automation`) · Discussions 없음 · 위키·GitHub Pages 없음 · 홈페이지 [kitesurf.dev](https://kitesurf.dev/) |
| 별 · 포크 · 이슈 | ★ **3,201** · 포크 **207** · 구독자 **13** · `open_issues_count` **55** = **열린 이슈 23 + 열린 PR 32** · 이슈 누적 **62**(열린 23 + 닫힌 39) · PR 누적 **373**(열린 32 + 닫힌 341, 그중 병합 **265**) · 기여자 REST API **9명** — 2026-12-30 21:48 KST GitHub API 조회 |
| 릴리스 · 커밋 | **릴리스 0개**(`releases/latest` 404) · **태그 18개** · 최신 태그 **`2026.12.7`**(2026-12-17 22:00 KST 커밋 기준, `2026.12.6`·`2026.12.0`·`2026.11.15`…`2026.11.7`과 `once2-json`·`memory-map-3` 태그) · `main` 커밋 **1,068개** · 브랜치 **1,324개** · 최신 `main` 커밋 **`8ff319c`**(2026-12-19 04:18 KST, “wpt: restore 15s timeout on editing/run/forwarddelete.html?1-1000”) · `pushed_at` 2026-12-30 21:46 KST(다른 브랜치 푸시 포함) |
| 언어 · 라이선스 | **TypeScript 9,108,554 B(60.33%)** · **Rust 4,331,755 B(28.69%)** · JavaScript 966,633 B(6.40%) · HTML 457,574 B(3.03%) · Starlark 193,564 B(1.28%) · Python 12,719 B · CSS 8,220 B · Shell 7,470 B · Dockerfile 6,499 B · Mermaid·Handlebars·C++ 소량 · **Apache-2.0**(`LICENSE` 11,358 B, NOTICE 첫 줄 ‘kitesurf Copyright (c) 2026 Cloudflare, Inc.’, `NOTICE` 11,624 B) |
| 요구 사양 | 빌드: **Bazelisk**(`bazel` 이름으로 설치) · **Node.js 22 이상** · **pnpm 9.15.4**(`package.json` 고정) · macOS는 Apple 개발 도구·macOS SDK · Linux는 GCC와 libstdc++ 개발 파일(`g++`) · Rust는 벤더 크레이트 패치를 편집할 때만(rustup, `rust-toolchain.toml` 고정) · Node.js 22+·pnpm·Bazel이 있으면 Docker 빌드는 호스트에 Bazel·Node·Rust가 없어도 됨 · Cloudflare 배포 시 **Dynamic Workers = Workers Paid 플랜** |
| 실행 방식 | ① **Browser Run**(관리형, 베타 기간 무료·계정별 한도, `?browser=kitesurf`) ② **공개 플레이그라운드** [kitesurf.dev](https://kitesurf.dev/) ③ **로컬** `pnpm run dev`(wrangler dev, `127.0.0.1:8787`) ④ **Docker** `ghcr.io/cloudflare/kitesurf` ⑤ **직접 배포** `pnpm run deploy` + Cloudflare Access ⑥ **터미널 CLI** `kitesurf`(Kitty 그래픽/ANSI, 같은 바이너리로 `kitesurf mcp` MCP 서버) |
| 클라이언트 호환 | **CDP WebSocket**(`/devtools/browser`) — Puppeteer(`puppeteer-core`), Playwright(`chromium.connectOverCDP`), chrome-remote-interface, Chrome DevTools 프런트엔드, **chrome-devtools-mcp**(MCP). HTTP 탐색은 `/json/version`. WebDriver·Selenium은 지원하지 않음 |
| 표준 준수(WPT) | kitesurf.dev/wpt **2026-12-18 20:02 UTC 실행** 기준 서브테스트 **97.2%**(1,814,440 / 1,866,051) · 테스트 파일 **82.1%**(10,532 / 12,832) · 폴더별 dom 98.4% · html 93.5% · editing 97.7% · selection 99.5% · encoding 100.0% · wasm 99.2% · url 99.0% · css 88.0% · fetch 89.1% · shadow-dom 89.9% · WebCryptoAPI 85.2% · **svg 13.7%** · **custom-elements 25.0%** · webgl 0.4% |
| 공식 벤치마크 | kitesurf.dev/benchmarks **2026-12-30 02:34 UTC 실행**, 38페이지 중앙값(각 5회 중앙값): wall **1.83 s / 1.34 s** vs Browser Run 790 ms / 609 ms vs cold Chrome 1.06 s / 896 ms · CPU **565 ms / 403 ms** vs 1.20 s / 802 ms vs 1.01 s / 854 ms · 메모리 **51 MiB / 31 MiB** vs 375 / 370 MiB vs 338 / 324 MiB (두 값은 페이지당 두 작업의 값) |
| 규모 | pnpm 모노레포 패키지: `engine`(Worker+CDP 서버) · `page-script`(페이지 DOM·JS 런타임) · `page-renderer`(씬 래스터) · `dom-shim` · `core`(Rust Wasm) · `renderer-core` · `scene-host-wasm` · `kitesurf-cli`(Rust 터미널 클라이언트) + `worker-script` · `script-gate` · `jsrpc-types` · `engine-server` · Docker 이미지 `ghcr.io/cloudflare/kitesurf`(linux/amd64·linux/arm64) |
| 만든 곳 | **Cloudflare** · 공식 블로그 저자 4명(Celso Martinho · Ruskin Constant · Rui Figueira · Luís Duarte) · 기여자 9명(`BernardoPe` 519 · `ruifigueira` 402 · `LuisDuarte1` 133 · `celso` 4 · 나머지 5명 1~3커밋) · 공식 페이지 [kitesurf.dev](https://kitesurf.dev/) · 문서 [developers.cloudflare.com/browser-run/kitesurf](https://developers.cloudflare.com/browser-run/kitesurf/) · 공개 놀이터 kitesurf.cloudflare.app |

> **숫자 이야기**: `open_issues_count` **55**는 열린 이슈 55개가 아니라 **열린 이슈 23 + 열린 PR 32**의 합입니다(GitHub은 PR도 이슈로 셉니다). 누적 PR 373개 중 병합은 265개(71.0%)로 처리율은 나쁘지 않지만, 열린 PR은 32개가 대기 중입니다.
>
> **기여자 9명, 커밋 합이 `main` 커밋 수와 정확히 일치**: REST API 기여자 목록의 커밋 수를 다 더하면 `BernardoPe` 519 · `ruifigueira` 402 · `LuisDuarte1` 133 · `celso` 4 · `vincentkoc` 3 · `jonnyparris` 3 · `liady` 2 · `mir-ashiq` 1 · `jaypopat` 1 = **1,068**으로 `main` 커밋 수와 같습니다. 핵심 3명이 **1,054커밋(98.7%)** 을 차지하는, 사실상 Cloudflare 팀 프로젝트입니다.
>
> **`main`은 11일째 조용하지만 저장소는 바쁩니다**: 최신 `main` 커밋은 12-19 04:18 KST이고, 최근 병합 PR은 12-18에 몰려 있습니다(#385~#406 — 로드·첫 프레임 비용 절감, 레이아웃·래스터·PNG/JPEG 최적화 등). 그 뒤 12-29~30에는 개인 브랜치(`bpereira/*`·`lduarte/*`)에서 **Boa를 자체 인터프리터 ‘Wind’로 교체하는 대형 PR #449** 같은 작업이 올라와 있습니다. 브랜치가 **1,324개**인 것도 이 개발 방식 때문이고, `pushed_at` 12-30 21:46 KST도 `main`이 아니라 브랜치 푸시 때문입니다.
>
> **릴리스가 없고 태그만 있습니다**: GitHub 릴리스는 0개(`releases/latest` 404)입니다. 대신 `2026.11.7`~`2026.12.7` 날짜형 태그 18개가 있고, README는 **태그가 찍힐 때 Docker 이미지를 `ghcr.io/cloudflare/kitesurf`(linux/amd64·linux/arm64)로 발행**한다고 설명합니다. 버전을 고정하려면 태그나 이미지 다이제스트를 쓰세요.
>
> **예전 글과 숫자 비교**: 공개 직후(3개월) 만의 별 **3,201**은 하루 평균 약 35개 페이스입니다(21:45 KST ★ 3,200 → 21:48 KST ★ 3,201로 3분 만에 1개 늘었습니다). 같은 날 기준 다른 프로젝트와 비교하면 ★ 3,201(이 글) · ★ 2,570(Blood Browser, 9편·12-27 조회) · ★ 7,123(DeskDive, 39편·12-30 13:08 조회) · ★ 14,116(NOCA, 29편·12-29 조회)입니다. 위 모든 숫자는 2026-12-30 21:48 KST 스냅샷이며 이후 달라질 수 있습니다.

## 프로젝트 소개: Cloudflare가 “에이전트 우선 브라우저”를 만든 이유

### 누가 · 언제 만들었나 — 8월 발표, 9월 오픈소스

Cloudflare 블로그가 2026년 8월 6일에 올린 **“Introducing Kitesurf: The agent-first browser that runs in V8 isolates on Cloudflare Workers”**의 저자는 Celso Martinho · Ruskin Constant · Rui Figueira · Luís Duarte입니다. 글은 “Should we build our own browser?”라는 질문이 수년간 사내에서 오갔다가, 12주 전에 “이번엔 다르다”고 시작됐다고 씁니다. 영감의 출발점은 AI 자동화용 Rust 헤드리스 엔진 [obscura](https://github.com/h4ckf0r0day/obscura)였고, 첫 커밋은 5월에 있었습니다. 저장소 공개는 그보다 늦은 **2026-09-30**입니다.

발표 글의 문제의식은 명확합니다.

> “browser engines like Chromium were built for humans, not for agents, and they come with overhead that AI models simply do not need. … AI doesn’t care about tabs, themes, browser extensions, or synchronization across devices. It cares about token count, context windows, scalability, performance, and costs.”

그리고 발표 글 마지막은 이렇게 약속했습니다. **“we’re going to open source Kitesurf once we’re ready — hopefully soon. Our goal is to let any customer deploy their own version of Kitesurf on their own accounts, if they want to.”** 9월 28일 업데이트 글 “The road to the agentic browser: A Kitesurf update”에서 WebMCP 지원, 터미널 클라이언트, WPT 73만+ 서브테스트 통과를 알리며 오픈소스 약속을 다시 확인했고, 이틀 뒤 이 저장소가 공개됐습니다.

### 무엇을 하는가 — Chromium 프로세스도 컨테이너도 없다

공식 사이트 kitesurf.dev는 이렇게 설명합니다. **“Kitesurf is an experimental browser engine that runs on top of Cloudflare Workers. It fetches a page, runs its JavaScript, lays it out and paints it. It speaks the Chrome DevTools Protocol, so the tools you already use can drive it. There is no Chromium process or container behind it.”** 페이지를 가져와(fetch) 자바스크립트를 돌리고 레이아웃을 잡아 페인트합니다. 스크린샷·PDF·렌더된 HTML을 뽑을 수 있고, `POST .../browser-run/screenshot?browser=kitesurf` 같은 Quick Action이나 놀이터의 `/screenshot?url=…`, `/pdf?url=…`, `/html?url=…` 엔드포인트로 바로 받아 볼 수 있습니다.

발표 글은 Kitesurf의 위치를 이렇게 규정합니다.

> “Think of Kitesurf as an ephemeral, fully-isolated, stateless engine designed to exist only for the duration of a task, that scales well for bursty, AI-driven workloads.”

즉 **한 작업이 끝날 때까지만 존재하는 일회용 엔진**입니다. 페이지 하나가 새 isolate에서 시작하고, CDP 세션 소켓이 닫히면 상태가 사라집니다. 그래서 “에이전트가 100개 페이지를 동시에 열어도 비용이 선형으로 적게 늘어나는” 구조를 노립니다.

### 요청 하나가 흐르는 길 — Engine · PageScript · PageRenderer · SandboxOutbound

저장소의 `AGENTS.md`와 발표 글을 대조하면 구성 요소는 크게 넷입니다. 이름과 책임은 다음과 같습니다.

| 계층 | 구성 요소 | 하는 일 |
| :--- | :--- | :--- |
| 진입점 | **Engine Worker** (`packages/engine`) | Kitesurf에서 유일하게 공개된 컴포넌트. CDP WebSocket과 HTTP REST, 랜딩 페이지, 세션 상태를 잡습니다. `BrowserSession`이 브라우저 상태를 들고, **CDP 소켓이 닫히면 세션이 끝납니다**. Durable Object로 상태를 붙들지 않고 연결 간에 아무것도 남지 않습니다 |
| 페이지 런타임 | **PageScript** (`packages/page-script` + `packages/dom-shim`) | 페이지마다 **Dynamic Workers**로 새 isolate를 띄워 `globalThis`와 DOM 문서를 만들고 내비게이션·스크립트 실행·CDP DOM/eval 라우팅을 맡습니다. `Page.navigate`가 올 때마다 `env.LOADER.load`로 **새 익명 worker**를 띄우고 이전 것은 죽입니다. `dom-shim`이 in-sandbox DOM(`buildDocument`, Element·Node·Event·CSSOM 클래스)을 제공하고, `worker-script`가 페이지의 `new Worker()`를, `script-gate`가 SRI·CSP `script-src`·JS MIME/`nosniff`·혼합 콘텐츠·iframe 샌드박스 능력 집합을 같은 정책 한 벌로 강제합니다 |
| 렌더러 | **PageRenderer** (`packages/page-renderer` + `packages/renderer-core`) | 상태 없는 래스터 워커. PageScript가 만든 장면(scene)을 렌더 포트로 가져와 내장 폰트·이미지를 Static Assets에서 받아 픽셀로 굽고, Engine이 Workers RPC `renderFrame()` 한 번으로 PNG를 받습니다. 페이지 상태가 없어(폐기 가능한 캐시뿐) RPC가 실패하거나 멈추면 **안전하게 죽였다 다시 띄울 수 있습니다** |
| 출구 | **SandboxOutbound** (`packages/engine/src/eval/outbound.ts` 등) | **네트워크를 만질 수 있는 유일한 컴포넌트**(Dynamic Workers로 강제). Engine이 문서·스크립트를 처음 가져올 때, PageScript가 스타일시트·이미지·폰트·페이지 `fetch()`를 가져올 때 모두 여기를 거칩니다. CORS를 강제하고 브라우저다운 헤더를 넣고 응답을 거르며 페이지별 쿠키를 자기 항아리에 둡니다. 정책에 걸리면 **403**입니다 |

그리고 이 넷을 받치는 **Rust 코어**(`packages/core`)가 있습니다. AGENTS.md 표현으로 “Rust 코드가 몇 MB의 압축된 WebAssembly로 컴파일되어 얇은 TypeScript 층 뒤에 섭니다.” `DomHandle`, 페인트와 스크린샷, PDF, Boa eval, 네트워크 공급자, 터미널 렌더러(`tty_*`)가 이 안에 있습니다. `renderer-core`는 렌더러 isolate용으로 더 작은 wasm(`SceneRasterizer` 슬라이스), `scene-host-wasm`은 터미널 클라이언트용 로컬 장면 래스터라이저, `kitesurf-cli`는 Rust로 쓴 터미널 클라이언트입니다.

발표 글이 강조하는 설계 원칙도 이 구조와 맞물립니다.

- **테스트를 먼저**: Web Platform Tests(WPT)가 “성공 기준”이 되어 AI 에이전트가 기능을 구현하고 사람은 아키텍처를 보는 방식. WPT만으로는 실제 사이트 렌더를 보장하지 못해 **Chromium과 Kitesurf에 같은 Puppeteer 시나리오를 돌려 단계별 렌더까지 비교하는 시각 회귀 테스트**를 붙였다고 합니다.
- **Rust는 가능한 한 네이티브로 Wasm에**: Emscripten 같은 에뮬레이션 층을 피하고 wasm-bindgen으로 바로 컴파일.
- **예외는 빈 화면으로 내려앉게**: “any failure degrades to a blank frame or a missing element, never a dead session.”
- **모든 페이지 로드는 신뢰할 수 없는 입력**: 매 세션을 새로 시작하고, 컴포넌트마다 필요한 자원만 줍니다.

### HTML · CSS · JS를 각각 누가 맡나 — 오픈소스 엔진 조합

Kitesurf는 브라우저를 백지에서 다 쓴 게 아니라 잘 고른 오픈소스 Rust 프로젝트를 조합하고, 필요한 곳을 패치합니다. README의 “Technology stack” 표를 그대로 정리하면 이렇습니다.

| 영역 | 엔진·라이브러리 | 라이선스 | 하는 일 |
| :--- | :--- | :--- | :--- |
| HTML 파싱 · DOM · 레이아웃 · 페인트 | [Blitz](https://github.com/DioxusLabs/blitz)(DioxusLabs) | MIT OR Apache-2.0 | HTML 이해, DOM, 레이아웃, 페인트. 발표 글 기준 HTML·CSS 파싱에도 Blitz의 일부 사용 |
| CSS 파싱 · 캐스케이드 · 계산 스타일 | [Stylo](https://github.com/servo/stylo)(Servo) | MPL-2.0 | 파이어폭스의 CSS 엔진. 발표 글은 “Firefox’s high-performance CSS parser”로 소개 |
| 페이지 JavaScript | [Boa](https://github.com/boa-dev/boa) | Unlicense OR MIT | Wasm 안에서 도는 JS 인터프리터. AGENTS.md에 따르면 **페이지 스크립트 전체와 `eval`·`new Function`·계산된 `import()`·CDP `Runtime.evaluate`까지** Boa에서 돕니다(뒤의 ‘eval’ 절 참고) |
| 텍스트 레이아웃 · 2D 그래픽 | [Parley](https://github.com/linebender/parley) · [Vello](https://github.com/linebender/vello) · [Kurbo](https://github.com/linebender/kurbo) · [Peniko](https://github.com/linebender/peniko)(Linebender) | Apache-2.0 OR MIT | 글자 모양·줄바꿈·폰트 선택·2D 래스터. AGENTS.md는 Taffy도 레이아웃 구성으로 언급 |
| PDF 출력 | [Krilla](https://github.com/LaurenzV/krilla) | MIT OR Apache-2.0 | PDF 생성 |
| (내장 폰트) | Noto Sans 계열(다국어)·Noto Sans KR 등 | SIL OFL 1.1 | `NOTICE`에 개별 폰트·파생물 표기. 한국어 독자에게 반가운 점은 **Noto Sans KR이 저장소에 내장**돼 있다는 것입니다 |

Kitesurf는 이 Rust 의존성들을 `scripts/patches/<crate>-<version>/`의 패치 시리즈로 고쳐 씁니다(Blitz·Parley·Taffy·Stylo·selectors·Boa 등). Bazel이 빌드할 때 패치를 적용합니다. 열려 있는 PR #449가 “Boa 패치 213,000줄의 유지보수를 끝낸다”고 적은 것처럼, 이 패치 시리즈는 상당히 큽니다.

### eval은 왜 따로 Boa에서 도나

Cloudflare Workers에는 아직 `eval` 실행이 네이티브로 지원되지 않습니다. 발표 글은 이렇게 설명합니다. eval은 보안 때문에 Workers에서 네이티브로 지원되지 않고, 별도 isolate를 띄우자니 `globalThis`에 접근할 수 없어서, **Rust로 쓴 ECMAScript 엔진 Boa를 Wasm으로 컴파일해 Workers에서 돌린다**는 것입니다. 글은 “런타임 위에서 런타임을 돌리는 셈이라 최적은 아니지만 충분히 잘 동작한다, 나중에 Workers의 네이티브 eval이 들어오면 Boa에서 옮겨 가겠다”고 적었습니다.

그래서 AGENTS.md에는 이런 구분이 있습니다.

- 런타임 코드 생성(`Runtime.evaluate`, `eval`, `new Function`, 계산된 `import()`)은 개발·운영 모두 **PageScript isolate 안의 Boa**에서 돕니다.
- 로컬 `workerd`(`engine-server`, Docker 이미지)에서 **`KITESURF_NATIVE_EVAL=1`** 을 주면 V8의 실험적 네이티브 eval 플래그가 붙어 CDP 평가·페이지 `eval`·`new Function`이 V8에서 돕니다. **Cloudflare는 이 플래그를 거부**합니다.
- 같은 변수는 페이지가 **런타임에 WebAssembly를 컴파일하는 것**도 허용하는데, Cloudflare는 그것도 막습니다. 즉 Docker에서 통과한 테스트가 Cloudflare에서 실패할 수 있습니다.

## 지금의 한계 — AGENTS.md가 “범위 밖”이라고 적어 둔 것

저장소의 `AGENTS.md`는 “Out of scope unless asked” 절에서 지원하지 않는 기능을 꽤 솔직하게 나열합니다. README·CONTRIBUTING도 Kitesurf를 **proof of concept**이자 “표준과 동작이 많이 미완인 브라우저 엔진”이라고 밝힙니다. 확인된 범위는 이렇습니다.

| 항목 | 상태 |
| :--- | :--- |
| **iframe 안 스크립트** | 부모 isolate에서 실행하지 않음. iframe은 렌더되고, 스크립트 없는 같은 출처 `contentDocument`는 부분적 `mutation` 하위 집합만 지원. 같은 출처 iframe 스크립트 실행 요구 이슈 [#172](https://github.com/cloudflare/kitesurf/issues/172)는 열려 있음 |
| **워커** | Service worker·shared worker 없음. Dedicated worker는 되지만 **module worker와 계산된 URL의 `importScripts`는 안 됨**(문자열 리터럴 URL만 미리 가져옴) |
| **SVG** | 살아 있는 SVG DOM 없음. 인라인 `<svg>`는 usvg 스냅샷으로 페인트하고 DOM 변경 시 갱신하는 방식이며, SVG 전용 인터페이스는 `Element` 별칭 |
| **동기 XHR** | 없음. workerd는 JS 스레드를 네트워크 I/O로 블록할 방법이 없음 |
| **WebGL · WebGPU · WebAudio · WebRTC · MediaStream · 안티봇 지문** | 범위 밖(README·문서도 “영상 재생, WebGL 렌더, 실제 TLS 지문 기반 봇 챌린지 통과는 아직 안 됨”이라고 명시) |
| **저장소** | 내비게이션 사이 `sessionStorage` 없음. **연결 간 저장소도 없음**. 예외는 연결(browser context) 동안 출처별로 Engine이 들고 있는 `localStorage` |
| **WebDriver** | 없음. Kitesurf는 CDP로 말합니다 |
| **`crypto.subtle`** | 가짜 구현을 두지 않고 Workers가 제공하는 진짜를 씀 |
| **히스토리 API** | `history.pushState`는 URL이 `?ks_refetch_on_pushstate=1`로 명시하지 않는 한 문서를 바꾸지 않음 |
| **Cloudflare vs 로컬** | Cloudflare에서는 eval이 Boa에서 돌아 더 느리고, 페이지의 런타임 Wasm 컴파일이 막힘. 로컬 전용 `KITESURF_NATIVE_EVAL`·`KITESURF_ALLOW_PRIVATE_NETWORK` 같은 차이가 있음 |

열린 이슈 23건에서도 “아직 여기까지다”라는 신호를 읽을 수 있습니다(2026-12-30 기준).

- [#459](https://github.com/cloudflare/kitesurf/issues/459) `<video poster>`가 스크린샷에 그려지지 않음(재생은 범위 밖, 기본 메타데이터만 채우는 수준 요청).
- [#458](https://github.com/cloudflare/kitesurf/issues/458) 내비게이션 뒤 처음 import된 모듈에서, 두 번 읽은 함수가 다른 함수로 나오고 교체한 `fetch`가 무시됨.
- [#454](https://github.com/cloudflare/kitesurf/issues/454) `document.open()`이 기존 내용을 유지해 **Playwright의 `setContent()`가 덧붙여지는** 버그.
- [#453](https://github.com/cloudflare/kitesurf/issues/453) XHTML doctype이 붙은 `text/html` 페이지를 XML로 파싱해 `<br>` 뒤 텍스트가 사라짐.
- [#452](https://github.com/cloudflare/kitesurf/issues/452) 행보다 작은 높이의 표가 뒤따르는 내용 밑에 그려짐.
- [#446](https://github.com/cloudflare/kitesurf/issues/446) Web Crypto `digest`가 `Uint8Array`를 거부, HMAC `importKey`가 `keyUsages` 배열을 거부.
- [#374](https://github.com/cloudflare/kitesurf/issues/374) `CustomElementRegistry.prototype.getName` 누락으로 **authentik 로그인 UI가 깨짐**(수정 PR [#447](https://github.com/cloudflare/kitesurf/pull/447) 열림).
- [#373](https://github.com/cloudflare/kitesurf/issues/373) Boa와 eval·CDP 평가 사이에서 `ArrayBuffer`·형식화 배열이 넘어가지 않음.
- [#333](https://github.com/cloudflare/kitesurf/issues/333) 긴 표현식 체인에서 Boa가 wasm 스택을 넘겨 페이지가 죽음.
- [#172](https://github.com/cloudflare/kitesurf/issues/172) 같은 출처 iframe 스크립트 실행.
- [#159](https://github.com/cloudflare/kitesurf/issues/159) `pnpm run dev`에서 모든 외부 요청에 `CF-Worker: kitesurf-local.example.com` 헤더가 붙어 `example.com`을 차단하는 사이트(webkit.org 등)가 403을 반환.
- [#158](https://github.com/cloudflare/kitesurf/issues/158) `navigator.userAgent`는 “Kitesurf/0.0.1”인데 요청은 Chrome UA를 보내 불일치.
- [#131](https://github.com/cloudflare/kitesurf/issues/131)·[#130](https://github.com/cloudflare/kitesurf/issues/130) Windows에서 로컬 Bazel 빌드 없이 돌리기·`wasm-std` fetch가 Windows 호스트에서 실패.

### 표준 준수(WPT) — 어디까지 왔나

kitesurf.dev는 WPT 결과를 실시간 대시보드([kitesurf.dev/wpt](https://kitesurf.dev/wpt))로 공개합니다. 최신 실행은 **2026-12-18 20:02 UTC**(데이터 빌드 20:09 UTC) 기준입니다.

| 지표 | 값 |
| :--- | :--- |
| 서브테스트 통과 | **97.2%** — 1,814,440 / 1,866,051 |
| 테스트 파일 통과 | **82.1%** — 10,532 / 12,832 |
| 건너뜀 | 파일 60,259개(미등록 60,228 + `SKIP` 표시 31), 서브테스트 373,473개(Chrome 160 집계 기준) |
| 직전 실행 대비 | 서브테스트 ±0 |

폴더별로는 에이전트가 실제로 쓰는 영역이 강하고, 그래픽·미디어 영역이 약합니다.

| 폴더 | 서브테스트 통과 | 폴더 | 서브테스트 통과 |
| :--- | ---: | :--- | ---: |
| encoding | 1,151,651 / 1,151,762 (**100.0%**) | css | 103,831 / 117,958 (88.0%) |
| dom | 57,374 / 58,309 (**98.4%**) | fetch | 4,678 / 5,253 (89.1%) |
| editing | 97,648 / 99,954 (97.7%) | shadow-dom | 3,515 / 3,909 (89.9%) |
| html | 94,266 / 100,867 (93.5%) | WebCryptoAPI | 47,912 / 56,245 (85.2%) |
| selection | 33,905 / 34,084 (99.5%) | webmcp | 140 / 159 (88.1%) |
| wasm | 189,641 / 191,216 (99.2%) | webstorage | 1,112 / 1,112 (100.0%) |
| url | 12,270 / 12,393 (99.0%) | workers | 233 / 254 (91.7%) |
| xhr | 555 / 1,012 (54.8%) | custom-elements | 800 / 3,200 (25.0%) |
| domparsing | 300 / 438 (68.5%) | svg | 259 / 1,884 (13.7%) |
| IndexedDB | 81 / 385 (21.0%) | webgl | 18 / 4,198 (0.4%) |
| webaudio | 12 / 1,168 (1.0%) | webcodecs | 2 / 336 (0.6%) |

시점별로 보면 빠르게 늘었습니다. 발표 글(8/6)은 **“around 215,000+ WPT tests”**, 9/28 업데이트 글은 **“730,000+ WPT subtests”**(발표 때보다 50만 개 늘었다), 그리고 지금 실시간 대시보드는 186만 개 중 97.2%를 통과한 상태입니다.

> 참고로 Browser Run의 Kitesurf 문서 페이지에는 “최근 실행 기준 23만 5천 개 이상 서브테스트 통과”와 함께 영역별 커버리지(DOM 97%·HTML 96%·Selection 99%·SVG 97%·Encoding 99%·CORS 95%·XHR 95%·URL 83%)가 적혀 있는데, 같은 날 kitesurf.dev/wpt의 폴더별 숫자(예: svg 13.7%, xhr 54.8%)와 기준이 달라 보입니다(문서 표는 일부 선택·등록된 테스트 기준으로 보입니다). 수치를 인용할 때는 어느 페이지의 언제 기준인지 함께 적는 것이 안전합니다.

### 공식 벤치마크 — CPU·메모리는 크게 줄고, wall 타임은 느리다

Cloudflare는 “14-URL 말뭉치에서 Browser Run Quick Action 5회 실행의 중앙값”을 공개합니다(발표 글·문서).

| 지표 | Kitesurf | Chromium (warm pool) | 배수 |
| :--- | ---: | ---: | :--- |
| CPU: 스크린샷 | 380 ms | 1,173 ms | Chromium보다 **3.1× 적음** |
| CPU: HTML 추출 | 229 ms | 877 ms | **3.8× 적음** |
| 메모리: 스크린샷 | 57.8 MiB | 271.0 MiB | **4.7× 적음** |
| 메모리: HTML 추출 | 39.4 MiB | 273.7 MiB | **7.0× 적음** |
| 실제 시간(wall): 스크린샷 | 1,148 ms | 637 ms | **1.8× 느림** |
| 실제 시간(wall): HTML 추출 | 820 ms | 472 ms | **1.7× 느림** |

해석도 문서가 직접 붙입니다. “Chromium이 스톱워치를 이기는 건 이미 페이지를 본 JIT이 차가운 소프트웨어 렌더러를 항상 이기기 때문이고, 차이의 대부분은 래스터화와 JPEG/PNG 인코딩”이며 “하지만 메모리와 CPU — 청구서를 움직이는 것 — 에서는 Kitesurf가 3~7배 이긴다”는 것입니다.

현재 운영 중인 자동 벤치마크([kitesurf.dev/benchmarks](https://kitesurf.dev/benchmarks), 마지막 실행 **2026-12-30 02:34 UTC**)는 38페이지에 대해 Kitesurf·Browser Run·콜드 스타트 Chrome을 비교합니다. 페이지별 중앙값(각 5회)을 38페이지에 걸쳐 다시 중앙값으로 낸 결과는 이렇습니다(페이지당 두 값은 두 작업의 값 순서).

| 지표 | Kitesurf | Browser Run | Chrome(cold start) |
| :--- | ---: | ---: | ---: |
| Wall time | 1.83 s / 1.34 s | 790 ms / 609 ms | 1.06 s / 896 ms |
| CPU time | 565 ms / 403 ms | 1.20 s / 802 ms | 1.01 s / 854 ms |
| 메모리 | **51 MiB / 31 MiB** | 375 MiB / 370 MiB | 338 MiB / 324 MiB |

개별 페이지도 극적입니다. 예컨대 `example.com`은 Kitesurf 860 ms·Browser Run 374 ms·Chrome 703 ms, Hacker News는 656 ms·530 ms·984 ms로 **빠른 페이지에서는 Kitesurf가 오히려 빠르고**, Wikipedia 포털(3.59 s vs 974 ms)이나 El Mundo(7.25 s vs 2.70 s)처럼 무거운 페이지는 느립니다.

## 개발 현황 — 12월 29일, Boa를 ‘Wind’로 갈아 끼우는 실험

`main`이 12-19 이후 조용하지만 저장소는 놀고 있지 않습니다. 대표 사례가 **12월 29일 열린 PR [#449](https://github.com/cloudflare/kitesurf/pull/449) “core: run pages on Wind instead of Boa”** 와 바로 위에 쌓인 [#450](https://github.com/cloudflare/kitesurf/pull/450)입니다.

| 항목 | PR #449가 적은 내용 |
| :--- | :--- |
| 무엇 | 페이지 JavaScript를 패치된 Boa 대신, **Kitesurf를 위해 Rust로 새로 쓴 인터프리터 ‘Wind’**에서 실행 |
| 성능 | 같은 프로그램 17개에서 평균 **2.4×**(최대 3.9×) 빠름. Wasm으로 workerd에서 돌릴 때 네이티브 QuickJS보다 Octane 1.41×·JetStream 3 1.54×·작은 연산 2.24×, JIT 없는 JavaScriptCore와 비슷하거나 빠름 |
| 표준 | Test262 실패 **571 → 190**, Boa 때문에 건너뛰던 1,781개 테스트가 이제 실행됨. WPT는 예상 통과 1건(`/dom/nodes/Document-createEvent.https.html`)이 줄고 Playwright는 예상 실패 13건이 통과로 바뀜 |
| 유지보수 | **Boa 패치 213,000줄**의 유지보수를 끝냄. “이 광기는 약 1,600커밋을 30개로 접은 것” |
| 크기 | 페이지 Wasm **27.8 MB → 25.7 MB** |
| 안전성 | `unsafe`를 인터프리터 루프 등 검토된 26곳 빼고 전부 금지. 바이트코드 검증기가 165개 명령 모두의 레지스터·상수·캐시·점프 범위를 거부하는지 **Kani로 증명**, **Miri**로 32/64비트 UB 점검. 세 가지 CI 스위트 모두 통과 |

PR #450은 Wind가 DOM을 V8 없이 직접 쓰도록 하는 기반(프로토타입의 네이티브 getter·setter를 프레임 없이 호출하는 등)이고, 아직 열린 상태입니다. 12-30 기준으로 두 PR 모두 병합 전이므로 이 글의 사실은 “그때의 PR 설명” 기준입니다.

## 기존 브라우저·에이전트 도구 비교 — “전통적 헤드리스 Chromium vs Workers 위 Kitesurf”

이 블로그에는 이미 헤드리스 브라우저·에이전트 도구 글들이 있습니다. 전통적인 헤드리스 Chromium, 9편의 Blood Browser, 29편의 NOCA, 39편의 DeskDive를 나란히 놓으면 Kitesurf의 자리가 분명해집니다.

| 프로젝트(글) | 무엇을 하는가 | 실행 위치 · 엔진 | 클라이언트 프로토콜 | 라이선스 · 규모(각 글 조회 시점) |
| :--- | :--- | :--- | :--- | :--- |
| **cloudflare/kitesurf** (이 글, 41편) | 에이전트용 페이지 렌더 · 스크린샷 · PDF · HTML 추출 | **Cloudflare Workers**(Dynamic Workers isolate) 위 Wasm 엔진(Blitz·Stylo·Boa) — 프로세스·컨테이너 없음 | **CDP**(+ MCP, Quick Actions, 터미널 CLI) | Apache-2.0 · ★ 3,201 · 릴리스 0(태그 `2026.12.7`) · TypeScript+Rust |
| 전통적 헤드리스 Chromium (Playwright·Puppeteer 기본값, Browser Run 기본) | 사람용 브라우저를 그대로 자동화 | 로컬 또는 Docker의 Chromium 프로세스(풀 구현) | CDP · WebDriver | Chromium 라이선스 계열 · 세션당 메모리 수백 MiB(공식 비교표 271~375 MiB) |
| [context-dot-dev/blood-browser](/blood-browser-lightweight-headless-browser/) (9편) | 26MB 단일 파일 헤드리스 브라우저 | 로컬 단일 바이너리(Blood 언어로 새로 작성) | CDP · WebDriver · MCP | MIT · ★ 2,570 · `v0.1.8` · 열린 이슈 20 + 열린 PR 50 |
| [NVIDIA/NOCA](/nvidia-noca-open-computer-agent/) (29편) | 데스크톱 · 브라우저 · 터미널을 조종하는 컴퓨터 유즈 에이전트 | 격리된 타깃 머신의 컨트롤러(에이전트는 OpenShell 샌드박스) | 자체 CLI · 컨트롤러 API(8000/8001/8002) | Apache-2.0 · ★ 14,116 · `v0.0.2` · Python+Go |
| [lymvista/DeskDive](/lymvista-deskdive-rust-computer-use/) (39편) | 내 데스크톱을 직접 조종하는 컴퓨터 유즈 에이전트 | 내 PC의 단일 Rust 바이너리(25 MiB 미만) | 코딩 에이전트용 stdio MCP | MIT OR Apache-2.0 · ★ 7,123 · `v0.5.2` |

**표의 숫자는 각 글을 쓸 때 조회한 스냅샷**이라 지금과 다를 수 있습니다. 비교 기준일을 함께 적어 두었으니 수치보다는 설계 차이를 봐 주세요.

### 전통적인 헤드리스 Chromium vs Kitesurf — 무엇을 포기하고 무엇을 얻나

Cloudflare 문서 스스로 “Kitesurf는 Chromium보다 적은 CPU·메모리를 쓰는 대신 조금 더 느린 wall time과 **픽셀 완벽하지 않은 렌더링**을 대가로 한다”고 말합니다. 축을 나누면 이렇습니다.

| 축 | 헤드리스 Chromium(컨테이너·프로세스) | Kitesurf(Workers isolate) |
| :--- | :--- | :--- |
| 렌더 충실도 | 풀 브라우저 수준, 픽셀 완벽 지향 | 에이전트가 읽고 보는 데 필요한 수준. CSS·DOM·HTML·selection은 강하고(93~99%) SVG·custom-elements·IndexedDB는 약함 |
| 미디어·그래픽 | 영상 재생, WebGL, WebAudio, WebRTC 가능 | **범위 밖**. `<video poster>`조차 이슈로 남아 있음 |
| 봇 챌린지 | 실제 TLS 지문으로 통과 가능(경우에 따라) | 실제 TLS 지문 협상 불가 → Cloudflare도 “그런 경우엔 Browser Run 기본(Chromium)을 쓰라”고 안내 |
| 상태·로그인 세션 | 프로필·스토리지·긴 세션 유지 가능 | **연결 간 상태 없음**, 소켓 닫히면 끝. 장시간 인증 세션 부적합 |
| 자원 | 세션당 메모리 271~375 MiB, CPU 큼 | 31~57 MiB, CPU 3~7× 적음. wall time 1.7~1.8× 느림 |
| 격리 | 컨테이너·프로세스 경계(직접 관리) | Dynamic Workers isolate, 페이지마다 새로 생성. 네트워크 단일 출구 |
| 운영 | Docker·오토스케일러·이미지 패치를 직접 | Browser Run 관리형(현재 베타 무료·한도) 또는 Workers Paid + 직접 배포. 로컬·Docker는 테스트용 |
| 인터페이스 | CDP·WebDriver | **CDP만**(WebDriver 없음) + MCP·Quick Actions |

정리하면 **“모든 사이트가 완벽하게 그려져야 하고, 영상·캔버스·지문·오래 붙잡는 로그인 세션이 필요하면 Chromium”**, **“많은 페이지를 싸게, 일회적으로, 격리해서 스크린샷·HTML·PDF로 읽히면 되는 에이전트 작업이면 Kitesurf”** 입니다.

### Blood Browser(#9)와 비교 — “로컬 단일 바이너리 새 엔진” vs “Workers 위 Wasm 엔진”

9편에서 다룬 [context-dot-dev/blood-browser](/blood-browser-lightweight-headless-browser/)와 Kitesurf는 출발점이 비슷합니다. **Chromium을 안에 넣지 않고 엔진을 새로 만든다**는 것입니다. 갈라지는 곳은 배포 형태와 실행 환경입니다.

| 항목 | Blood Browser(9편) | Kitesurf(이 글) |
| :--- | :--- | :--- |
| 실행 위치 | 내 컴퓨터의 **단일 실행 파일**(26MB) | Cloudflare Workers의 isolate(Wasm) |
| 언어 | Blood 언어로 새로 작성 | TypeScript + Rust(Blitz·Stylo·Boa 등 조합) |
| 프로토콜 | CDP · **WebDriver** · MCP | **CDP만** · MCP(chrome-devtools-mcp·`kitesurf mcp`) |
| 배포물 | GitHub 릴리스·npm·GHCR, `v0.1.1`→`v0.1.8` 빠른 릴리스 | **릴리스 없음**, 태그 18개, Docker 이미지(태그 푸시 시) |
| 컴퓨트 비용 | 내 기계(무료) | Browser Run 베타 무료(한도) 또는 Workers Paid + Dynamic Workers 과금 |
| 강점 | 오프라인·로컬 CI·계정 불필요·WebDriver까지 | 관리형 확장·세션당 메모리·CPU 절감·페이지별 isolate·Access로 접근 통제 |

로컬 CI에서 크롤링·스크린샷을 돌리고 싶고 계정을 만들고 싶지 않다면 Blood Browser 쪽이, 이미 Cloudflare 위에 워크로드가 있고 대량·돌발 트래픽을 싸게 넘기고 싶다면 Kitesurf 쪽이 맞습니다. 둘 다 표준 구현이 완전하지 않으니 **대상 사이트에서 직접 확인**하는 단계는 똑같이 필요합니다.

### NOCA(#29) · DeskDive(#39)와 비교 — “브라우저 엔진” vs “컴퓨터 유즈 에이전트”

29편의 [NVIDIA/NOCA](/nvidia-noca-open-computer-agent/)와 39편의 [lymvista/DeskDive](/lymvista-deskdive-rust-computer-use/)는 같은 “에이전트가 컴퓨터를 쓴다” 계열이지만 층이 다릅니다.

- **NOCA**는 격리된 타깃 머신에서 **데스크톱·브라우저·터미널을 컨트롤러로 조종하는 에이전트**(계획·실행·평가)입니다. 무엇을 클릭할지 스스로 정합니다.
- **DeskDive**는 **내 데스크톱**에 직접 붙는 얇은 컴퓨터 유즈 에이전트(단일 Rust 바이너리, stdio MCP)입니다. 화면 캡처와 물리 입력이 중심입니다.
- **Kitesurf**는 에이전트가 아니라 **브라우저 엔진 그 자체**입니다. 마우스·키보드·데스크톱은 다루지 않고, CDP 엔드포인트를 열어 줄 뿐입니다. 그래서 NOCA·DeskDive 같은 에이전트가 “브라우저” 부분을 Kitesurf로 바꿔 끼울 수 있고, Claude Code·Codex 같은 코딩 에이전트는 **chrome-devtools-mcp**로 Kitesurf에 붙어 페이지를 열고 DOM·콘솔·네트워크를 읽습니다. 터미널에서 사람이 직접 보려면 `kitesurf` CLI로 Kitty 그래픽이나 ANSI 텍스트로 같은 페이지를 열 수 있습니다.

> 한 줄 정리: **브라우저 없는 컨테이너를 싫어하는 로컬 도구를 원하면 Blood Browser**, **데스크톱·터미널까지 통째로 조종하는 에이전트를 원하면 NOCA·DeskDive**, **에이전트에게 쥐여 줄 브라우저 엔진을 Cloudflare 위에서 싸게 굴리고 싶으면 Kitesurf**입니다.

## 어디에 쓰면 좋을까?

- **대량 스크린샷 · HTML 추출 · PDF 생성**: 에이전트가 페이지를 읽기만 하면 되는 돌발 작업에 가장 맞습니다. Browser Run Quick Actions에 `browser=kitesurf`를 붙이거나 Worker 바인딩에서 `browser: "kitesurf"`를 넘기면 끝입니다. Cloudflare가 예로 드는 호환 사이트는 TodoMVC(vanilla·React·Vue·Angular·Preact), Wikipedia, Hacker News, Cloudflare 블로그, Cloudflare 대시보드의 상당 부분입니다.
- **이미 CDP로 돌고 있는 에이전트의 엔진 교체**: Puppeteer·Playwright·chrome-remote-interface·chrome-devtools-mcp 설정에서 엔드포인트 URL에 `browser=kitesurf` 한 조각만 더하면 됩니다. 코드는 거의 그대로입니다.
- **격리가 중요한 일회성 페이지 검사**: 페이지마다 새 isolate가 뜨고 소켓이 닫히면 상태가 사라집니다. 서로 다른 출처의 페이지를 섞어 처리해도 세션·쿠키가 넘어가지 않는 설계(페이지별 쿠키 항아리)를 전제로 할 수 있습니다.
- **Cloudflare Worker 안에서 브라우징이 필요할 때**: `env.BROWSER.quickAction("screenshot", { url, browser: "kitesurf" })`처럼 Worker 코드에서 바로 브라우저를 부릅니다(로컬 개발에선 `dev: { remote: true }` 필요).
- **에이전트가 보는 화면을 사람이 확인**: `kitesurf https://…` 터미널 클라이언트(Ghostty·Kitty 등 Kitty 그래픽 지원 터미널, 아니면 `--mode=ansi`)나 kitesurf.dev 놀이터에서 DevTools를 열어 DOM·콘솔·네트워크·메모리를 봅니다.
- **MCP로 페이지 툴 노출**: `kitesurf mcp`는 엔드포인트의 `Kitesurf.listTools`/`Kitesurf.callTool`을 그대로 중계하고, 페이지가 WebMCP로 제공하는 툴도 `page_` 접두사로 올려 줍니다.
- **엔진을 직접 만져 보기**: Apache-2.0이라 포크·수정·재배포가 가능합니다. 로컬에서 빌드해 WPT·Playwright·Puppeteer 스위트를 돌려 볼 수 있습니다.
- **안 맞는 경우**: 영상 재생·WebGL·실제 TLS 지문 기반 봇 챌린지·오래 유지되는 인증 세션·픽셀 단위 시각 회귀가 필요하면 Browser Run 기본 Chromium(또는 Docker Chromium)을 쓰세요.

## 어떻게 쓰는지 (설치·실행)

> **검증 범위 안내**: 아래 명령과 옵션은 저장소의 README·AGENTS.md·`packages/kitesurf-cli/README.md`·Browser Run 문서·Cloudflare 블로그를 대조해 정리한 것입니다. 이 글을 쓰는 환경에서 Kitesurf를 실제로 빌드·배포해 실행해 보지는 않았습니다. 명령을 그대로 쓰기 전에 공식 문서(버전에 따라 바뀔 수 있음)를 함께 확인하세요.

### 1) 가장 빠른 길 — 공개 놀이터 kitesurf.dev

계정 없이 [kitesurf.dev](https://kitesurf.dev/)에 들어가 URL을 넣으면, 페이지를 Kitesurf가 렌더하는 동안 **Chrome DevTools가 그 안에 주입**되어 DOM·콘솔·네트워크를 읽을 수 있습니다. 같은 놀이터에서 `/screenshot?url=…`, `/pdf?url=…`, `/html?url=…`로 결과물을 바로 받고, CDP 엔드포인트는 `wss://kitesurf.dev/devtools/browser`입니다. CLI에서도 `--playground` 옵션으로 이 공개 놀이터(속도 제한 있음)에 붙을 수 있습니다.

### 2) Browser Run(관리형, 베타 기간 무료)

Cloudflare Browser Run의 CDP·Quick Actions·Worker 바인딩에 **`browser=kitesurf`** 옵션이 들어 있습니다. 베타 기간 동안 계정별 한도 안에서 무료입니다(Browser Run 한도 페이지 확인).

**Quick Actions(REST)로 스크린샷 받기**

```bash
curl -X POST 'https://api.cloudflare.com/client/v4/accounts/<ACCOUNT_ID>/browser-run/screenshot?browser=kitesurf' \
  -H 'Authorization: Bearer <API_TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{
    "url": "https://example.com/"
  }' --output "screenshot.png"
```

**Worker 바인딩에서 부르기**

```js
export default {
  async fetch(request, env) {
    return await env.BROWSER.quickAction("screenshot", {
      url: "https://example.com/",
      browser: "kitesurf",
    });
  },
};
```

바인딩은 엔진 이름을 검증해 `kitesurf` 외의 값은 `Invalid input: expected "kitesurf"`로 실패합니다. `browser`를 생략하면 기본 Chromium입니다. 다만 로컬 개발(`cf dev`·`wrangler dev`)에서는 `browser: "kitesurf"`가 로컬에서 제공되지 않아 오류가 나므로, 브라우저 바인딩에 **`dev: { remote: true }`**(`cloudflare.config.ts`) 또는 `"remote": true`(Wrangler 설정)를 켜야 합니다.

**CDP 엔드포인트로 붙기**

```text
wss://api.cloudflare.com/client/v4/accounts/<ACCOUNT_ID>/browser-run/devtools/browser?browser=kitesurf
```

### 3) Puppeteer · Playwright로 붙이기

로컬 엔진(아래 4번·5번)을 기준으로 한 예입니다. `browserWSEndpoint`만 Browser Run이나 직접 배포한 엔진 주소로 바꾸면 그대로 동작합니다.

```js
import puppeteer from "puppeteer-core";

const browser = await puppeteer.connect({
  browserWSEndpoint: "ws://127.0.0.1:8787/devtools/browser",
});

const page = await browser.newPage();
await page.goto("https://example.com/");
await page.screenshot({ path: "page.png" });

await browser.disconnect();
```

```js
import { chromium } from "playwright";

const browser = await chromium.connectOverCDP("ws://127.0.0.1:8787/devtools/browser");
const page = await browser.contexts()[0].newPage();
await page.goto("https://example.com/");
await page.screenshot({ path: "page.png" });
await browser.close();
```

- HTTP 탐색은 `http://127.0.0.1:8787/json/version`입니다.
- **`/devtools/page/<id>` 페이지 모드는 페이지를 자식 타깃으로 알리지 않으므로 Puppeteer는 반드시 `/devtools/browser`를 쓰세요**(AGENTS.md).
- Kitesurf는 CDP 엔드포인트이지 Chrome 전체 구현이 아닙니다. 일부 DevTools 기능은 아직 동작하지 않습니다(README).
- Cloudflare Access 뒤에 엔진을 두면 CDP 클라이언트는 브라우저 세션이 없어 막힙니다. Access **서비스 토큰**을 만들고 Service Auth 정책으로 허용한 뒤 헤더로 보냅니다.

```js
const browser = await puppeteer.connect({
  browserWSEndpoint: "wss://<worker-host>/devtools/browser",
  headers: {
    "CF-Access-Client-Id": process.env.CF_ACCESS_CLIENT_ID,
    "CF-Access-Client-Secret": process.env.CF_ACCESS_CLIENT_SECRET,
  },
});
```

### 4) 코딩 에이전트에 MCP로 붙이기 (chrome-devtools-mcp)

[chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)의 WebSocket 엔드포인트로 Browser Run의 Kitesurf를 지정하는 예가 공식 문서에 있습니다.

```json
{
  "mcp": {
    "kitesurf": {
      "type": "local",
      "command": [
        "npx",
        "-y",
        "chrome-devtools-mcp@latest",
        "--wsEndpoint=wss://api.cloudflare.com/client/v4/accounts/<ACCOUNT_ID>/browser-run/devtools/browser?browser=kitesurf",
        "--wsHeaders={\"Authorization\":\"Bearer <API_TOKEN>\"}",
        "--category-experimental-webmcp"
      ],
      "enabled": true
    }
  }
}
```

놀이터에 붙이려면 `--wsEndpoint=wss://kitesurf.dev/devtools/browser`를 쓰면 됩니다. 반대로 Kitesurf CLI가 직접 MCP 서버가 되기도 합니다(8번).

### 5) 로컬에서 직접 돌리기 — `pnpm run dev`

**전제 조건**(README): Bazelisk(명령 이름 `bazel`) · Node.js 22 이상 · pnpm 9.15.4 · macOS는 Apple 개발 도구와 macOS SDK · Linux는 `g++`(libstdc++ 개발 파일, 없으면 첫 Rust 호스트 툴 링크에서 `cannot find -lstdc++`) · Rust는 벤더 크레이트 패치를 편집할 때만 rustup.

```bash
git clone https://github.com/cloudflare/kitesurf.git
cd kitesurf

pnpm install --frozen-lockfile
pnpm run dev            # Bazel 빌드 후 wrangler dev, http://127.0.0.1:8787

# 포트가 겹치면
KITESURF_PORT=8799 pnpm run dev
```

- 첫 빌드는 Rust 코어와 벤더 크레이트를 컴파일하느라 오래 걸리고, 이후 빌드는 Bazel 캐시를 재사용합니다.
- `http://127.0.0.1:8787/health`가 응답하면 살아 있는 것입니다. 루트 주소(`/`)는 URL 입력 폼·예제 페이지·CDP 엔드포인트를 보여 주는 랜딩 페이지입니다.
- `wrangler dev`를 직접 띄울 때(예: 컨테이너 안)는 페이지 isolate마다 엔진 wasm이 다시 컴파일되고 이전 코드가 메모리에 남지 않도록 V8 플래그를 직접 줍니다. README에 따르면 이 플래그가 없는 한 Playwright 테스트에서 페이지당 50% 더 오래 걸리고 메모리를 2배 이상 썼습니다.

```bash
# packages/engine 에서, wrangler dev 를 직접 실행할 때
MINIFLARE_WORKERD_V8_FLAGS="--no-flush-liftoff-code" wrangler dev --env local
```

`pnpm run dev`에 이 환경 변수를 직접 설정하면 기본값을 덮어쓰므로 반드시 `--no-flush-liftoff-code`를 함께 넣으세요.

- **DevTools로 보기**: Chrome에서 `http://127.0.0.1:8787/`를 열고 URL을 넣거나, `http://127.0.0.1:8787/?url=https://example.com`·`?inspect=1`(빈 페이지)로 바로 엽니다. `chrome://inspect` → Discover network targets → Configure에 `127.0.0.1:8787`을 추가해도 됩니다(`chrome://inspect`는 HTTPS 엔진에 못 붙습니다).
- 번들 DevTools 프런트엔드(영문 전용, Protocol Monitor 포함)를 로컬 빌드에 넣으려면 첫 다운로드 약 250MB를 감수하고:

```bash
bazel run --config=devtools //packages/engine:dev_build
# 또는 매 빌드에 포함하려면 .bazelrc.user 에 (git 무시 파일)
echo 'common --config=devtools' >> .bazelrc.user
```

- 일상 점검 명령: `pnpm run check` · `pnpm run test:unit` · `pnpm run test:e2e <file-substring>` · `pnpm run lint` · `pnpm run profile:core`(workerd에서 문서 10개 프로파일링).

### 6) Docker — Cloudflare 계정 없이 CI에서

태그가 찍힐 때 `ghcr.io/cloudflare/kitesurf`(linux/amd64·linux/arm64)로 이미지가 발행됩니다. Node.js 없이 workerd 위에서 돌고 Cloudflare 계정도 필요 없습니다. 예를 들어 CI에서 Playwright·Puppeteer E2E 테스트를 돌릴 때 씁니다.

```bash
docker run --rm -p 127.0.0.1:8787:8787 ghcr.io/cloudflare/kitesurf

# 직접 빌드 (호스트에 Bazel·Node·Rust 불필요)
docker build -f docker/Dockerfile -t kitesurf .
```

- 엔진은 **1초 안에** 시작하고 `/health`가 응답하면 준비 완료입니다(페이지를 여는 것과는 별개).
- 엔진은 시작할 때 Wasm을 컴파일해 둡니다. **유휴 약 350 MiB, 페이지를 돌린 뒤 약 550 MiB** 메모리를 씁니다. 페이지가 자기 Wasm을 로드하면 그것도 로드할 때 전부 컴파일됩니다.
- 이미지에는 DevTools 프런트엔드가 약 50MB(압축 11MB) 포함됩니다. 빼려면 `--build-arg DEVTOOLS=0`(그러면 랜딩 페이지가 Chrome이 호스팅하는 프런트엔드를 쓰고, 그건 `127.0.0.1`에만 연결됩니다).
- `docker/examples/`에 Playwright·Puppeteer 테스트 스위트, Compose 파일, GitHub Actions 잡이 들어 있습니다.
- 주요 환경 변수(`docker run -e`):

| 변수 | 의미 |
| :--- | :--- |
| `KITESURF_PORT` | 컨테이너 안 포트(기본 8787) |
| `KITESURF_NATIVE_EVAL` | 이미지 기본값 `1` → CDP 평가·`evaluate`·locator·페이지 `eval`/`new Function`이 V8에서 돎. **빈 값으로 두면 Cloudflare처럼 Boa**를 씀. 페이지의 런타임 WebAssembly 컴파일도 이 변수가 허용하는데 Cloudflare는 막음 |
| `KITESURF_ALLOW_PRIVATE_NETWORK` | `1`이면 공개 페이지가 루프백·사설 주소로 요청 가능. 기본은 차단. 신뢰하는 페이지만 켤 것 |
| `SSL_CERT_FILE` | HTTPS 요청용 CA 번들(TLS 검사 프록시 뒤에서) |
| `WEB_BOT_AUTH_*` 등 | `packages/engine/wrangler.jsonc`의 엔진 변수를 덮어씀 |

- 컨테이너 안에서 `127.0.0.1`은 컨테이너 자신입니다. 호스트 앱은 `host.docker.internal`, Linux는 `--add-host=host.docker.internal:host-gateway`. Compose·CI 서비스에서는 같은 네트워크에 두고 서비스 이름을 씁니다.

### 7) Cloudflare에 직접 배포하기 (Workers Paid + Dynamic Workers)

```bash
# 저장소 루트에서. 패키지 디렉터리라면 pnpm -w run deploy
pnpm run deploy
pnpm run deploy --dry-run        # 빌드만, 업로드 없음
pnpm run deploy:preview          # wrangler versions upload (트래픽은 안 보냄)
```

- `pnpm run deploy`는 Bazel로 빌드(항상 `--config=devtools`)한 뒤 `wrangler deploy`로 올립니다. 계정은 `wrangler login` 또는 `CLOUDFLARE_ACCOUNT_ID` + `CLOUDFLARE_API_TOKEN`으로 지정하고, `--name <worker-name>` 같은 인자를 그대로 넘깁니다(기본 이름 `kitesurf`).
- **배포 직후 URL을 즉시 Cloudflare Access로 막으세요.** `workers.dev` URL은 기본 공개이고 이름이 `kitesurf.<your-subdomain>.workers.dev`로 예측 가능합니다. 게으르면 1단계(배포)와 2단계(Access 설정) 사이에 엔진이 공개 상태가 되므로, 배포 전에 계정 전체 Workers에 Access를 켜 두는 것이 안전합니다. 버전 URL(Version URLs)도 공개이므로 함께 막아야 합니다.
- 엔진은 Worker Loader 바인딩으로 페이지·렌더러마다 별도 worker를 띄웁니다. 이 기능이 **Dynamic Workers**이고 **Workers Paid 플랜**이 필요합니다. 요금 구조(2026-12-30 확인)는 이렇습니다.

| 항목 | 포함량 | 추가 사용 |
| :--- | :--- | :--- |
| 일일 생성 Dynamic Workers | 월 **1,000개** 고유 | +**$0.002** / Dynamic Worker·일 |
| 요청 | 월 1,000만 | +$0.30 / 100만 |
| CPU 시간 | 월 3,000만 CPU-ms | +$0.02 / 100만 CPU-ms |

> 가격 문서는 “ID 없이 `.load(code)`로 부르면 호출마다 1개로 계산”한다고 적어 둡니다. Kitesurf는 `Page.navigate`마다 `env.LOADER.load`로 **새 익명 worker**를 띄우므로, 셀프호스팅 트래픽이 커지면 이 줄부터 확인하세요.

### 8) 터미널 브라우저 CLI와 MCP 서버 — `kitesurf`

Cloudflare 업데이트 글은 Homebrew 설치를 안내합니다(포뮬러 `cloudflare/cloudflare/kitesurf`, 검색 시점 버전 `0.0.5`).

```bash
brew install cloudflare/cloudflare/kitesurf

kitesurf https://blog.cloudflare.com          # Kitty 그래픽 모드(기본)
kitesurf --mode=ansi https://example.com/     # 텍스트 선택 가능한 ANSI 모드
kitesurf login                                 # 브라우저 OAuth 로그인
kitesurf mcp                                   # stdio MCP 서버
```

소스 체크아웃에서 직접 설치하려면 Rust 1.96 이상으로 `cargo install --path packages/kitesurf-cli --locked`입니다.

- 기본은 **Browser Run**(`browser=kitesurf`) 경유이고, 저장된 로그인이 없으면 OAuth를 자동으로 시작합니다(`http://localhost:8976/oauth/callback`에서 최대 5분 대기). 계정·토큰은 OS 자격 증명 저장소(맥은 Keychain, 윈도우는 Credential Manager, 리눅스는 Secret Service)에 저장됩니다.
- CI처럼 자격 증명 저장소가 없으면 **`Browser Rendering - Edit` 권한이 있는 API 토큰**을 `KITESURF_API_TOKEN` + `CLOUDFLARE_ACCOUNT_ID`로 넘깁니다.
- `--playground`는 공개 놀이터(kitesurf.dev), `KITESURF_SERVER`는 Browser Run·OAuth를 건너뛰고 직접 엔진에 붙습니다(원격은 HTTPS, 루프백만 HTTP 허용). `CF_ACCESS_TOKEN`은 Access 뒤 엔진의 WebSocket·폰트 요청에 씁니다.
- 씬은 CDP로 내려오고, CLI가 내려받은 Wasm 래스터라이저(scene-host-wasm, 4 MiB 청크·크기·SHA-256 검증·해시 캐시)로 로컬에서 그립니다. Kitty 그래픽 모드에서는 바뀐 영역(damage rectangle)만 합성하고, ANSI 모드는 전체 씬을 씁니다.
- 주요 옵션: `--mode=kitty|ansi` · `--fps N`(1~60, 기본 60) · `--seconds N` · `--no-display` · `--debug` · `--version`.
- **MCP 서버**: `kitesurf mcp`는 툴을 스스로 갖지 않고, 붙은 엔드포인트의 `Kitesurf.listTools`/`Kitesurf.callTool`을 그대로 중계합니다. 페이지가 WebMCP로 제공하는 툴은 `page_<이름>`(중복 시 번호)으로 함께 올라오고 `notifications/tools/list_changed`로 바뀜을 알립니다. 페이지가 연 탭은 서버 연결에 남아 다음 호출로 이어지며, 유휴 10분에 엔진이 끊지 않도록 1분마다 `Browser.getVersion`을 보냅니다. 그래도 **엔진은 세션을 1시간 뒤 끝내고** 그때 페이지가 닫힙니다. 응답 없는 요청은 보통 30초, 툴 호출은 15분 뒤 오류로 돌아옵니다.

```json
{
  "mcpServers": {
    "kitesurf": {
      "command": "kitesurf",
      "args": ["mcp"]
    }
  }
}
```

Codex 설정(`~/.codex/config.toml`) 예시는 CLI README에 있습니다. 여기서 `default_tools_approval_mode = "approve"`는 이 서버의 모든 툴을 묻지 않고 승인하는 설정이라 그대로 베끼면 위험하니, 필요할 때만 쓰세요.

## 보안 · 운영 시 꼭 챙길 주의사항

### 1. 로컬 Kitesurf(workerd·Docker)로 신뢰할 수 없는 사이트를 열지 마세요

README의 경고 원문은 이렇습니다. **“Do not open untrusted sites with a local Kitesurf. This includes the Docker image. Locally, Kitesurf runs page JavaScript in `workerd`, which is not a hardened sandbox.”** SECURITY.md도 같은 말을 반복합니다. 발표 글의 “모든 페이지 로드는 신뢰할 수 없는 입력”이라는 격리 설계는 **Cloudflare 위**에서 완성됩니다. Docker 이미지는 “컨테이너가 있으니 안전하겠지” 하는 기대를 문서가 직접 부정합니다(“a container does not make it one”). 로컬·Docker는 **신뢰하는 페이지와 테스트**에만 쓰세요.

### 2. 엔진에는 인증·속도 제한이 없다 — ACCESS·게이트웨이가 필수

SECURITY.md 원문: **“The engine has no authentication or rate limit of its own. Anyone who can reach it can open sessions and make it fetch arbitrary URLs, so an embedder must supply admission through `EngineHost.admit` or put a gateway in front of it.”** README가 나열하는 위험은 이렇습니다 — URL을 가진 사람이 DevTools로 내 엔진을 통해 웹을 돌아다니고, Puppeteer·CDP 클라이언트를 붙이고, **내 Cloudflare 계정에서 나가는 요청**을 보내고, **내 계정이 내는 CPU 시간과 Dynamic Workers**를 쓸 수 있습니다. 로컬에서도 포트를 공개망에 열지 말고, Cloudflare에 올릴 땐 Cloudflare Access(Zero Trust)나 다른 인증 계층을 반드시 앞에 두세요. Access 서비스 토큰은 서명한 사용자와 같은 접근 권한을 주므로 절대 노출하지 마세요.

### 3. 배포 직후의 공개 창을 닫아라

`pnpm run deploy`를 마치면 `kitesurf.<your-subdomain>.workers.dev`라는 **예측 가능한 이름의 공개 URL**이 생깁니다. README는 배포 **전에** 계정 전체 Workers에 Access를 켜 두는 방법을 권합니다. `pnpm run deploy:preview`의 버전 URL도 공개이므로 따로 막아야 하고, 커스텀 도메인·라우트를 쓰면 self-hosted Access 애플리케이션으로 보호합니다.

### 4. Cloudflare 위에서도 공격면은 남는다 — 범위(SECURITY.md)

Kitesurf는 남이 쓴 페이지를 렌더하기 때문에 SECURITY.md는 네 가지 부류를 범위 안으로 명시합니다.

- 페이지 isolate에서 엔진이나 호스트 런타임으로 **탈출**하는 버그
- 출처나 세션을 넘는 데이터
- 세션 설정이 허용하지 않는 **네트워크 요청**
- 엔진의 HTTP·CDP 엔드포인트 **인증·인가 우회**

신고는 공개 이슈·PR이 아니라 Cloudflare disclosure 프로그램·HackerOne·`security@cloudflare.com`으로, 저장소 공개 뒤에는 GitHub private vulnerability reporting으로 하라고 적혀 있습니다. 개인정보·민감 데이터는 신고에 넣지 마세요.

### 5. 출구는 하나, 하지만 `KITESURF_ALLOW_PRIVATE_NETWORK`를 함부로 켜지 말 것

네트워크는 SandboxOutbound만 만지고 CORS 강제·브라우저형 헤더·응답 필터·페이지별 쿠키 항아리를 거기서 처리하며 정책 위반은 403입니다. **공개 페이지가 루프백·사설 주소로 요청하는 것은 기본 차단**이고, 사설 주소의 페이지가 자기 리소스를 불러오는 것은 허용됩니다. `KITESURF_ALLOW_PRIVATE_NETWORK=1`은 “신뢰하는 페이지만” 켜라고 문서가 못박고 있습니다. 디버깅 편의로 켜 두면 내부망을 페이지에 열어 주는 셈입니다.

### 6. 비용은 “Dynamic Workers 일일 생성 수”부터 본다

Browser Run의 Kitesurf는 **베타 기간 무료, 계정별 한도**입니다. 셀프호스팅은 **Workers Paid 플랜 + Dynamic Workers 과금**이 붙습니다. 위 요금표처럼 일일 고유 Dynamic Worker 생성 수(월 1,000개 포함, 초과 $0.002/개·일)가 먼저이고, 요청(월 1,000만 포함)·CPU(월 3,000만 CPU-ms 포함)는 Workers Standard 요율로 합산됩니다. Kitesurf가 `Page.navigate`마다 `env.LOADER.load`로 새 익명 worker를 띄운다는 점을 기억하세요. 트래픽이 큰 사이트를 크롤링하기 전에 내 계정의 Workers·Dynamic Workers 사용량을 먼저 계산해 보세요.

### 7. eval은 Boa에서 돈다 — 무거운 eval·런타임 Wasm은 Cloudflare에서 느리거나 막힌다

Cloudflare에서는 `Runtime.evaluate`·`eval`·`new Function`이 **Boa 인터프리터(Wasm)** 에서 돌아 V8보다 느립니다. 로컬 Docker의 `KITESURF_NATIVE_EVAL=1`은 V8로 돌려 주고 페이지의 런타임 WebAssembly 컴파일도 허용하지만, Cloudflare는 그 플래그와 페이지의 런타임 Wasm 컴파일을 모두 거부합니다. **CI(Docker)에서 통과한 테스트가 Cloudflare에서 실패할 수 있다**는 뜻이므로, 운영 전에 실제 Browser Run 또는 배포 환경에서 대상 페이지를 검증하세요.

### 8. 아직 “증명 단계” — 프로덕션 의존은 조심

CONTRIBUTING.md는 **“Kitesurf is a proof-of-concept browser engine, and many standards and behaviors are incomplete. Read the relevant code and its comments before you assume a feature works.”** 라고 적습니다. 열린 이슈 23·열린 PR 32가 있고, 위에서 본 `document.open()`·`setContent()`·표 높이·WebCrypto 같은 버그도 남아 있습니다. 릴리스도 없어 `main`·태그·이미지 중 어디를 기준으로 삼는지 직접 정해야 합니다. 기여하려면 이슈 먼저 → 메인테이너 동의·vouch → 포커스된 PR 순서를 요구하고, vouch 없는 PR은 CI에 `ci:approved` 라벨이 없으면 실패하며, 11일 무활동이면 `stale`, 14일이면 닫힙니다. 리뷰 용량이 제한적이라 **PR을 열어도 머지 의무는 없다**고 명시돼 있습니다.

### 9. 세션·상태를 기대하지 마라

CDP 소켓이 닫히면 세션이 끝나고 연결 간에 아무것도 남지 않습니다. 내비게이션 사이 `sessionStorage`는 없고, `localStorage`만 연결(browser context) 동안 출처별로 Engine이 들고 있습니다. `history.pushState`는 기본적으로 문서를 바꾸지 않습니다. 로그인 상태를 오래 붙잡아야 하는 업무 자동화나 “여러 번 나눠서 같은 세션으로 이어 가는” 시나리오에는 부적합합니다. Browser Run 경유라면 엔진은 **세션을 1시간 뒤 끝냅니다**.

### 10. 라이선스는 Apache-2.0, 그러나 구성요소가 섞여 있다

저장소 자체는 **Apache-2.0**(LICENSE 11,358 B, NOTICE 첫 줄 “kitesurf Copyright (c) 2026 Cloudflare, Inc.”)입니다. 상업적 사용·수정·배포가 가능하고 변경 표시·라이선스 사본 포함·NOTICE 유지 조건이 붙습니다. 다만 안에 들어간 구성요소가 각자 라이선스를 가집니다 — Blitz MIT OR Apache-2.0, Stylo MPL-2.0, Boa Unlicense OR MIT, Linebender 라이브러리 Apache-2.0 OR MIT, Krilla MIT OR Apache-2.0, Noto 폰트 SIL OFL 1.1 등입니다. 저장소의 `NOTICE`(11,624 B)와 `licenses/` 폴더에 원문이 정리돼 있으니, 포크를 배포한다면 그대로 함께 실으세요. Cloudflare·Kitesurf 이름·로고는 라이선스가 허락하는 범위 밖의 상표입니다.

### 11. CLI·MCP에서 조심할 것

- **WebMCP 페이지 툴은 페이지가 씁니다.** `kitesurf mcp`는 서버가 물려받은 연결의 모든 탭 페이지 툴을 `page_` 접두사로 노출합니다(최대 256개, 설명은 1,024자에서 잘림). 페이지가 이름·설명·스키마를 쓰므로 **신뢰하는 페이지만** 열어야 합니다. Codex 설정에서 `default_tools_approval_mode = "approve"`를 넣으면 승인 질문 없이 전부 실행됩니다.
- `--debug`·`--no-display` 같은 진단 옵션은 로그를 stderr로 내보냅니다. 화면 녹화·공유 중일 때 토큰·URL이 섞이지 않게 주의하세요.
- OAuth 콜백은 `http://localhost:8976/oauth/callback`에서 5분간 엽니다. 그 시간에 로컬 다른 앱이 이 포트를 잡고 있지 않은지 확인하세요.

### 12. 문서·UI는 영문만, 한국어 렌더는 내장 폰트로

README·AGENTS.md·CONTRIBUTING·SECURITY·CLI README와 DevTools 번들 프런트엔드는 모두 영문입니다. 한국어 문서는 없습니다. 다만 저장소에 **Noto Sans KR**과 CJK 폰트들이 내장돼 있어 한국어 페이지 렌더 자체는 시도할 수 있습니다. 실제 한국 사이트에서 어디까지 맞게 그려지는지는 놀이터에서 직접 확인해 보세요(이 글에서 한국 사이트 호환성을 검증하지는 않았습니다).

## 오늘의 실무 포인트 (인사이트)

1. **브라우저의 경쟁 축이 “렌더 충실도”에서 “에이전트 루프 단위 비용”으로 옮겨 가고 있다** — Kitesurf는 픽셀 완벽함과 wall time을 포기하는 대신 CPU 3~7×, 메모리 4.7~7× 절감을 내세웁니다. 에이전트는 한 작업에 페이지를 수십~수백 번 오가니 “페이지 한 장이 몇 초 걸리나”보다 “동시에 몇 세션을 얼마에 굴리나”가 병목이 됩니다. 우리 업무에서 브라우저 자동화를 설계할 때도 같은 축(비용·동시성 vs 충실도)으로 도구를 골라야 합니다.
2. **무상태를 구조로 강제하면 실패가 싸진다** — CDP 소켓이 세션의 경계이고, 연결 간 상태가 없으며, 페인트 워커는 죽여도 다시 띄웁니다. “상태가 없으면 복구는 새로 시작하는 것뿐”이라는 발표 글의 말은, 오래 사는 세션을 관리하기 어려운 에이전트 인프라에 그대로 이식할 수 있는 설계 원칙입니다.
3. **기존 프로토콜(CDP)을 구현하면 생태계가 클라이언트가 된다** — 새 API·새 SDK를 만들지 않고 CDP만 말했더니 Puppeteer·Playwright·chrome-remote-interface·Chrome DevTools·chrome-devtools-mcp가 그대로 붙었습니다. 사내 도구를 만들 때도 “새 표준을 발명”하기보다 **이미 모두가 말하는 프로토콜에 올라타는 것**이 채택 비용을 크게 줄입니다.
4. **네트워크 출구를 한 컴포넌트로 좁히는 패턴(SandboxOutbound)** — 문서·스크립트·이미지·폰트·`fetch()` 모두 한 출구를 거쳐 CORS·헤더·쿠키 항아리를 강제하고 위반은 403. 에이전트가 임의 URL을 만지는 환경에서 “격리를 어느 계층이 결정론적으로 강제하는가”를 설계할 때 빌려 올 만한 구조입니다.
5. **WPT를 공개 대시보드로 쪼개 추적한다** — 8월 21.5만 → 9월 73만 → 지금 186만 중 97.2% 통과. “브라우저를 만든다”는 막연한 목표를 폴더별 숫자로 쪼개 매주 얼마나 올라가는지 모두가 볼 수 있게 했습니다. 큰 마이그레이션이나 품질 개선 과제를 관리할 때 참고할 방식입니다.
6. **내부 엔진을 직접 쓰는 결정(Wind)** — Boa 패치 21.3만 줄 유지비를 끊고 평균 2.4× 속도와 표준 준수를 얻는 대신, Kani 증명·Miri 검사·Test262·WPT·Playwright로 안전망을 먼저 깔았습니다. “직접 만든다”를 정당화하는 건 자신감이 아니라 **검증 수단**이라는 사례입니다.
7. **도입 판단 체크리스트를 먼저 통과시켜라** — (a) 로그인 유지가 필요한가, (b) 영상·WebGL·캔버스 렌더가 필요한가, (c) 봇 챌린지를 통과해야 하는가. 하나라도 “예”면 Browser Run 기본 Chromium. 모두 “아니오”면 Kitesurf로 CPU·메모리·비용을 줄입니다. 셀프호스팅이면 Workers Paid·Dynamic Workers 일일 생성 과금·Access 보호를 비용표에 먼저 넣으세요.

## 자주 묻는 질문 (FAQ)

### Q. 한 줄로 뭐 하는 건가요?

Chromium 프로세스도 컨테이너도 없이 **Cloudflare Workers(V8 isolate) 위에서 HTML·CSS·JS를 실행하고 스크린샷·PDF·HTML을 뽑는 실험적 브라우저 엔진**입니다. CDP를 말해서 Puppeteer·Playwright·Chrome DevTools·chrome-devtools-mcp가 그대로 붙습니다. 라이선스는 Apache-2.0입니다.

### Q. Chromium과 무엇이 다른가요?

Chromium은 사람을 위한 풀 브라우저를 통째로 띄우는 방식이고, Kitesurf는 에이전트가 페이지를 **읽고 확인하는 데 필요한 만큼만** 다시 쓴 엔진입니다. CPU 3~7×·메모리 4.7~7× 적게 쓰지만 wall time은 1.7~1.8× 느리고 픽셀 완벽을 보장하지 않습니다. 영상·WebGL·실제 TLS 지문 기반 봇 챌린지·장시간 인증 세션은 지원하지 않습니다.

### Q. 꼭 Cloudflare에서만 도나요? 로컬에서는 못 쓰나요?

로컬에서도 돕니다. `pnpm run dev`(wrangler dev)나 Docker 이미지(`ghcr.io/cloudflare/kitesurf`)는 Cloudflare 계정 없이 workerd 위에서 돌고, 터미널 CLI도 `KITESURF_SERVER`로 직접 엔진에 붙을 수 있습니다. 다만 README·SECURITY.md가 **로컬 workerd를 강화된 샌드박스로 보지 않으므로** 신뢰할 수 없는 사이트를 열면 안 됩니다. 신뢰할 수 없는 페이지를 다룰 환경은 Cloudflare(Browser Run 또는 Workers Paid + Dynamic Workers)입니다.

### Q. 무료인가요?

- **저장소**: Apache-2.0, 무료.
- **Browser Run의 Kitesurf**: 베타 기간 **무료, 계정별 한도**(Browser Run 한도 문서 확인).
- **공개 놀이터·`--playground`**: 무료, 속도 제한 있음.
- **직접 Cloudflare에 배포**: **Workers Paid 플랜 + Dynamic Workers 과금**. 포함량은 월 고유 Dynamic Worker 1,000개·요청 1,000만·CPU 3,000만 CPU-ms이고, 초과 시 Dynamic Worker 생성 $0.002/개·일, 요청 $0.30/100만, CPU $0.02/100만 CPU-ms입니다(2026-12-30 가격 문서 기준).

### Q. Puppeteer·Playwright가 정말 그대로 붙나요?

CDP 클라이언트라면 그대로 붙습니다. Puppeteer는 `browserWSEndpoint`에 `/devtools/browser`를 지정(`puppeteer-core`), Playwright는 `chromium.connectOverCDP(...)`, 또는 Browser Run 엔드포인트에 `browser=kitesurf`를 붙입니다. 단, Kitesurf는 **CDP 엔드포인트이지 Chrome 전체 구현이 아니어서** 일부 DevTools 기능·CDP 메서드는 아직 없고, 일부 동작(예: Playwright `setContent()`가 덧붙는 [#454](https://github.com/cloudflare/kitesurf/issues/454))에 버그가 남아 있습니다. Puppeteer는 `/devtools/page/<id>`가 아니라 반드시 `/devtools/browser`를 쓰세요.

### Q. 어떤 사이트가 잘 그려지나요?

Cloudflare가 공개한 예는 **TodoMVC(vanilla·React·Vue·Angular·Preact), Wikipedia, Hacker News, Cloudflare 블로그, Cloudflare 대시보드의 상당 부분**이고, 놀이터에서는 Paper.js 예제, tldraw 화이트보드, Doom(Wasm) 데모도 보여 줍니다. 다만 “특정 사이트 호환”은 WPT 점수와 별개이므로, **대상 사이트를 놀이터나 `/screenshot?url=…`에서 먼저 확인**하는 것이 가장 빠릅니다.

### Q. 한국어 페이지도 그려지나요?

저장소에 Noto Sans KR을 비롯한 폰트가 내장돼 있어 시도는 가능합니다. 다만 이 글에서 한국 사이트 호환성을 별도로 검증하지 않았고, 열린 이슈에도 CJK 텍스트가 섞인 SVG 아이콘이 빈칸으로 그려지는 문제(#263)가 있어 **직접 확인이 필요**합니다.

### Q. eval·동적 코드는 어떻게 처리하나요?

페이지 자바스크립트 전체와 `eval`·`new Function`·계산된 `import()`·CDP `Runtime.evaluate`는 Wasm으로 컴파일한 **Boa**에서 돕니다. 로컬 Docker(`KITESURF_NATIVE_EVAL=1`)에서는 V8로 돌릴 수 있지만 Cloudflare는 그 플래그를 거부합니다. 12-29 열린 PR #449가 Boa를 자체 인터프리터 **Wind**로 교체할 예정입니다(평균 2.4× 빠르고 Test262 실패 571→190).

### Q. 셀프호스팅 비용은 얼마나 드나요?

Workers Paid 플랜료에 더해 Dynamic Workers 사용량이 붙습니다. 가장 주의할 항목은 **일일 고유 Dynamic Workers 생성 수**(월 1,000개 포함, 초과 $0.002/개·일)입니다. Kitesurf는 `Page.navigate`마다 `env.LOADER.load`로 새 익명 worker를 띄우므로 페이지뷰 수와 직결됩니다. 단순 산식 예시: 하루 페이지 로드 1,000회면 하루 1,000개 × 30일 = 3만 개(일 단위 과금) 수준이고, 포함량 1,000개를 넘는 약 2.9만 개 × $0.002 ≈ 월 $58입니다(요청·CPU 과금과 Workers 플랜료는 별도이며 가격은 변동될 수 있음). 실제 크롤링 규모를 넣어 대시보드 사용량으로 먼저 확인하세요.

### Q. 보안상 가장 조심할 것은요?

(1) 로컬·Docker Kitesurf로 **신뢰할 수 없는 사이트를 열지 않기**, (2) 엔진에 인증이 없으니 **Cloudflare Access·게이트웨이·`EngineHost.admit`** 앞에 두기, (3) 배포 직후 `workers.dev`·버전 URL이 공개되는 창 막기, (4) `KITESURF_ALLOW_PRIVATE_NETWORK=1`·Access 서비스 토큰을 최소 권한으로, (5) MCP의 WebMCP 페이지 툴은 신뢰하는 페이지만, (6) 열린 PR·이슈가 많은 proof-of-concept이라는 점을 감안해 버전 고정·검증 환경 분리입니다.

### Q. 라이선스는 상업적으로 써도 되나요?

Apache-2.0이라 상업적 사용·수정·재배포가 가능합니다. 변경 파일 표시, 라이선스 사본, `NOTICE`(Cloudflare 저작권 표시와 Blitz·Stylo·Boa·Linebender·Krilla·Noto 폰트 등 제3자 고지)를 함께 지켜야 합니다. 상표(Cloudflare·Kitesurf)는 별도입니다.

### Q. 릴리스가 없는데 프로덕션에 써도 되나요?

저장소 자체는 “proof of concept”이고 GitHub 릴리스 0개, `main` 커밋도 12-19 이후 멈춰 있습니다. 직접 배포에 의존하려면 태그·커밋·Docker 이미지 다이제스트를 고정하고, 대상 페이지 회귀 테스트를 따로 두세요. 관리형으로 쓰려면 **Browser Run의 베타 Kitesurf**(`browser=kitesurf`)가 가장 부담이 적고, 호환 안 되는 사이트·작업은 기본 Chromium으로 떨어뜨리면 됩니다.

### Q. 기여하려면 어떻게 하나요?

CONTRIBUTING.md가 **vouch 제도**를 씁니다. 이슈 먼저 → 메인테이너가 동의하고 vouch → 포커스된 PR. 봇·쓰기 권한 협업자·`.github/VOUCHED.td`에 있는 사람은 `vouch:trusted`, 아니면 `vouch:unvouched`이며, vouch 없는 PR은 CI에 `ci:approved` 라벨이 없으면 실패합니다. 11일 무활동이면 `stale`, 14일이면 닫힙니다. 리뷰 용량이 제한적이라 PR을 열어도 머지를 보장하지 않는다고 명시돼 있으니, **작고 분명한 버그 수정**부터 시작하세요.

### Q. 아쉬운 점이나 한계는요?

- **릴리스 없음**(태그 18개만), `main`이 11일째 정적, 큰 리팩터링(Wind)은 아직 열린 PR.
- **표준·기능 편차**: svg 13.7%, custom-elements 25.0%, IndexedDB 21.0%, webgl 0.4%, webaudio 1.0%. iframe 스크립트·모듈 워커·동기 XHR·WebGL·영상·WebDriver 없음.
- **상태**: 연결 간 저장 없음, `sessionStorage` 미유지, 세션 1시간 종료(Browser Run).
- **운영**: 로컬 샌드박스 아님, 엔진 인증 없음, Workers Paid + Dynamic Workers 과금, eval이 Boa에서 느림.
- **문서**: 전부 영문. 번들 DevTools 프런트엔드도 영문 전용.

## 원문 및 관련 링크

- GitHub 저장소: [cloudflare/kitesurf](https://github.com/cloudflare/kitesurf) · 공식 사이트 [kitesurf.dev](https://kitesurf.dev/) · 공개 놀이터 kitesurf.cloudflare.app · Docker 이미지 `ghcr.io/cloudflare/kitesurf` · [Homebrew 포뮬러](https://github.com/cloudflare/homebrew-cloudflare/blob/master/kitesurf.rb)
- 문서: [README](https://github.com/cloudflare/kitesurf/blob/main/README.md) · [AGENTS.md](https://github.com/cloudflare/kitesurf/blob/main/AGENTS.md) · [CONTRIBUTING.md](https://github.com/cloudflare/kitesurf/blob/main/CONTRIBUTING.md) · [SECURITY.md](https://github.com/cloudflare/kitesurf/blob/main/SECURITY.md) · [NOTICE](https://github.com/cloudflare/kitesurf/blob/main/NOTICE) · [docs/PROFILING.md](https://github.com/cloudflare/kitesurf/blob/main/docs/PROFILING.md) · [CLI README](https://github.com/cloudflare/kitesurf/blob/main/packages/kitesurf-cli/README.md) · [Browser Run Kitesurf 문서](https://developers.cloudflare.com/browser-run/kitesurf/)
- Cloudflare 자료: [발표 글 — Introducing Kitesurf](https://blog.cloudflare.com/kitesurf/)(2026-08-06) · [업데이트 글 — The road to the agentic browser](https://blog.cloudflare.com/kitesurf-update/)(2026-09-28) · [WPT 대시보드](https://kitesurf.dev/wpt) · [벤치마크](https://kitesurf.dev/benchmarks) · [벤치마크 말뭉치](https://kitesurf.dev/corpus.txt) · [Dynamic Workers 가격](https://developers.cloudflare.com/dynamic-workers/pricing/) · [Browser Run 한도](https://developers.cloudflare.com/browser-run/limits/)
- 소스에서 확인한 부분: [네트워크 출구(SandboxOutbound)](https://github.com/cloudflare/kitesurf/blob/main/packages/engine/src/eval/outbound.ts) · [호스트·EngineHost](https://github.com/cloudflare/kitesurf/blob/main/packages/engine/src/host.ts) · [임베드](https://github.com/cloudflare/kitesurf/blob/main/packages/engine/src/embed.ts) · [CDP 연결(BrowserSession)](https://github.com/cloudflare/kitesurf/blob/main/packages/engine/src/cdp/connection.ts) · [벤더 크레이트 패치 안내](https://github.com/cloudflare/kitesurf/blob/main/scripts/patches/README.md) · [Dockerfile](https://github.com/cloudflare/kitesurf/blob/main/docker/Dockerfile) · [wrangler 설정 템플릿](https://github.com/cloudflare/kitesurf/blob/main/packages/engine/wrangler.jsonc)
- 이슈·PR: [#172](https://github.com/cloudflare/kitesurf/issues/172) · [#158](https://github.com/cloudflare/kitesurf/issues/158) · [#159](https://github.com/cloudflare/kitesurf/issues/159) · [#333](https://github.com/cloudflare/kitesurf/issues/333) · [#373](https://github.com/cloudflare/kitesurf/issues/373) · [#374](https://github.com/cloudflare/kitesurf/issues/374) · [#449](https://github.com/cloudflare/kitesurf/pull/449) · [#450](https://github.com/cloudflare/kitesurf/pull/450) · [#452](https://github.com/cloudflare/kitesurf/issues/452) · [#453](https://github.com/cloudflare/kitesurf/issues/453) · [#454](https://github.com/cloudflare/kitesurf/issues/454) · [#458](https://github.com/cloudflare/kitesurf/issues/458) · [#459](https://github.com/cloudflare/kitesurf/issues/459)
- 관련 글: [오픈소스 추천 카테고리](/category/github-picks/) · [Blood Browser — Chromium 없이 새로 만든 헤드리스 브라우저](/blood-browser-lightweight-headless-browser/) · [NVIDIA/NOCA — 컴퓨터 유즈 에이전트](/nvidia-noca-open-computer-agent/) · [lymvista/DeskDive — Rust 컴퓨터 유즈 에이전트](/lymvista-deskdive-rust-computer-use/) · [usestrix/strix — 자율 AI 침투 테스트 에이전트](/usestrix-strix-ai-pentest/) · [alibaba/open-code-review — AI 코드 리뷰 CLI](/alibaba-open-code-review/)

> 기준: 저장소 메타데이터(별 3,201 · 포크 207 · 구독자 13 · `open_issues_count` 55 = 열린 이슈 23 + 열린 PR 32 · 이슈 누적 62 · PR 누적 373(병합 265) · 기여자 9 · 생성 2026-09-30 17:51 KST · `pushed_at` 2026-12-30 21:46 KST · 기본 브랜치 `main` · `main` 커밋 1,068 · 브랜치 1,324 · 최신 `main` 커밋 `8ff319c` 2026-12-19 04:18 KST · 릴리스 0 · 태그 18 · 최신 태그 `2026.12.7` 2026-12-17 22:00 KST · 저장소 크기 115,545 KB · GitHub 주제 2 · TypeScript 9,108,554 B(60.33%) · Rust 4,331,755 B(28.69%) 외 · Apache-2.0 · 홈페이지 kitesurf.dev · 조회 2026-12-30 21:48 KST GitHub API 기준). WPT·벤치마크 숫자는 각각 kitesurf.dev/wpt(2026-12-18 20:02 UTC 실행)·kitesurf.dev/benchmarks(2026-12-30 02:34 UTC 실행) 페이지에서, 기능·보안·요금 내용은 같은 날 저장소 README·AGENTS.md·SECURITY.md·CONTRIBUTING.md·CLI README·LICENSE/NOTICE, Cloudflare 블로그 2편, Browser Run 문서·Dynamic Workers 가격 문서에서 확인했습니다. 수치는 조회 시점 스냅샷이며 이후 달라질 수 있습니다.
