---
layout: post
title: "[오픈소스 추천] heygen-com/hyperframes — HTML을 쓰면 MP4가 되는 HeyGen의 오픈소스 AI 영상 편집기 (★ 115k · Apache-2.0 · v0.10.79)"
description: "HeyGen의 오픈소스 AI 영상 편집기 HyperFrames. HTML에 data 속성을 달고 GSAP·CSS 애니메이션을 붙여 결정론적 MP4를 렌더하며, 4가지 사용 방식·스킬 10종·Studio 무료 플랜과 Pro $25 경계를 정리합니다."
date: 2026-12-28 09:16:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "HyperFrames", "HeyGen", "AI영상", "ClaudeCode", "Remotion대안"]
image:
  path: /images/hyperframes-og.png
  alt: "heygen-com/hyperframes GitHub OpenGraph 카드 — 흰 배경에 저장소 이름과 HeyGen 로고, Open-source AI video editor 설명, Contributors 257 · Used by 334 · Discussions 31 · Stars 115k · Forks 11k 표시"
permalink: /heygen-hyperframes-ai-video-editor/
---

어제 소개한 [mattpocock/skills](/mattpocock-skills-for-real-engineers/)가 코딩 에이전트에게 '일하는 방식'을 가르치는 스킬이었다면, 오늘은 그 에이전트가 **영상까지 만들게 하는** 저장소입니다. [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)는 AI 아바타·영상 플랫폼 HeyGen이 2026-03-10에 공개한 **오픈소스 AI 영상 편집기**입니다.

한 줄 정의는 README 첫 줄 그대로 **"Write HTML. Render video. Built for agents."** — HTML·CSS·JavaScript와 시크(seek) 가능한 애니메이션을 **결정론적(deterministic) MP4**로 바꿉니다. React 컴포넌트로 영상을 쓰는 Remotion의 대안으로 스스로를 소개하고, Apache-2.0 라이선스로 코어를 무료 공개했습니다.

2026-12-28 09:20 KST 기준 별(★) **115,026개**, 포크 **11,021개**, 공개 9개월 만에 릴리스 **764개**, `main` 커밋 **9,935개**입니다.

> **이미지 안내**: 맨 위 대표 이미지는 저장소의 GitHub OpenGraph 카드(`1200×600`)를 Chirpy 대표 박스 비율(40:21)에 맞춰 위아래에 흰 여백 15px씩을 넣어 `1200×630`으로 만든 것입니다. 카드에는 `Contributors 257 · Used by 334 · Discussions 31 · Stars 115k · Forks 11k`가 찍혀 있는데, 이 값은 카드가 만들어진 시점의 스냅샷이라 아래 표의 API 실측값과 차이가 있습니다.

## 3줄 핵심 요약

- **HTML로 영상을 쓴다**: `index.html`에 `data-start`·`data-duration` 같은 데이터 속성으로 타이밍을 적고, GSAP·CSS·Lottie·Three.js·WAAPI 같은 시크 가능한 애니메이션을 붙이면, 헤드리스 Chrome이 프레임마다 시크하고 FFmpeg로 인코딩해 **같은 입력 → 같은 프레임 → 같은 MP4**를 만듭니다. React도 빌드 단계도 없습니다. ★ **115,026** · 포크 **11,021** · **Apache-2.0** · 최신 릴리스 **`v0.10.79`**(2026-12-27 23:51 KST).
- **쓰는 길이 4가지**: ① 브라우저 HyperFrames Studio(무코드, 무료 HeyGen 계정) ② 데스크톱 Studio 앱(Mac·Windows·Linux) ③ 코딩 에이전트 스킬 10종(`npx skills add heygen-com/hyperframes` 또는 `npx hyperframes skills update`)과 CLI(`init`·`preview`·`render`) ④ Claude·ChatGPT·Grok 호스티드 MCP 커넥터(베타). Studio는 무료 플랜과 Pro **$25/월**(월 25,000 크레딧)로 나뉩니다.
- **무료 경계는 '어디서 무엇으로 렌더하느냐'**: 코어·CLI·스킬은 Apache-2.0으로 무료이고 로컬 렌더는 계정도 필요 없으며 상업 이용도 됩니다. HeyGen 계정과 크레딧이 필요한 것은 Studio 에이전트·클라우드 렌더·HeyGen 보이스·아바타·호스티드 커넥터이고, CLI는 사용 통계(PostHog)를 보내므로 `npx hyperframes telemetry disable`로 끕니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) (기본 브랜치 `main` · 2026-03-10 10:51 KST 생성 · 저장소 크기 약 606,828KB ≈ 592MiB) |
| 별 · 포크 · 이슈/PR | ★ **115,026** · 포크 **11,021** · 열린 이슈 **99** · 열린 PR **200**(합계 `open_issues_count` **299**) · 구독자 **255** · 기여자 API **213명**(익명 포함 217개 항목) — 2026-12-28 09:20 KST GitHub API 조회 기준 |
| 릴리스 · 커밋 | 릴리스 **764개**(태그 794개) · 최신 **`v0.10.79`**(2026-12-27 23:51 KST 게시, 23:27 생성) · 직전 `v0.10.78`(18:31)·`v0.10.77`(15:36)·`v0.10.76`(11:53) · `main` 커밋 **9,935개** · 가장 오래된 릴리스 `v0.1.2`(2026-03-26 03:16 KST) |
| 최근 푸시 | 2026-12-28 09:13 KST(`pushed_at` `2026-12-28T00:13:33Z`) · `main` 최신 커밋 `afa289a`(2026-12-28 01:44 KST, "docs: a volume or speed curve without a version is read as version 1 (#11141)") |
| 언어 · 라이선스 | TypeScript · **Apache-2.0** · Node.js **22.19+** · FFmpeg(렌더 시) · npm [`hyperframes`](https://www.npmjs.com/package/hyperframes) `0.10.79`(2026-12-28 00:05 KST 게시) |
| 스킬 · 패키지 | 공개 스킬 **10종**(코어 6 + 온디맨드 4, 그중 `agent-wrapped`는 커뮤니티) · `packages/` **16개**(CLI `@hyperframes/cli` · core · engine · producer · studio · player · shader-transitions · aws-lambda · gcp-cloud-run · sdk 등) |
| 공식 사이트 | [hyperframes.studio](https://hyperframes.studio) (Studio 웹·앱·가격) · [hyperframes.heygen.com](https://hyperframes.heygen.com/introduction) (문서) · [Discord](https://discord.gg/fzbdWyjphr) · [X](https://x.com/HyperFrames_) · [YouTube](https://www.youtube.com/@HyperFrames_Official) |
| 만든 곳 | **HeyGen** — GitHub 토픽 20개(`ai-video-editor`, `remotion-alternative`, `agent-skills`, `mcp`, `html-to-video`, `gsap`, `ffmpeg` 등) · Discussions 운영 · [ADOPTERS.md](https://github.com/heygen-com/hyperframes/blob/main/ADOPTERS.md)에 tldraw·TanStack·OpenAI·reap·Typeframe 등 20여 곳 등재 |

> **숫자 이야기**: GitHub OpenGraph 카드의 `Contributors 257 · Used by 334 · Discussions 31 · Stars 115k · Forks 11k`는 카드가 만들어진 시점의 스냅샷입니다. 2026-12-28 09:20 KST API 실측은 ★ 115,026 · 포크 11,021이고, `open_issues_count` 299는 **열린 이슈 99 + 열린 PR 200**을 합친 값입니다(이슈·PR을 따로 세야 합니다). 기여자도 API `contributors` 기준 213명(익명 포함 217개 항목)으로 카드의 257명과 차이가 나고, 상위 기여자는 `miguel-heygen` 5,535커밋 · `jrusso1020` 1,252 · `vanceingalls` 1,245 · `ukimsanov` 365 순입니다. 릴리스는 764개인데 태그는 794개로, 릴리스 노트 없이 태그만 붙은 것이 30개 있습니다. 2026년 12월 한 달에만 릴리스가 **72개**(UTC 게시일 기준, 27일까지)이고 가장 많이 찍힌 날은 하루 4개(v0.10.76~79)입니다 — 거의 매일, 하루에 여러 번 나오는 속도입니다.

## 프로젝트 소개: Write HTML. Render MP4.

README는 HyperFrames를 이렇게 소개합니다.

> HyperFrames is HeyGen's AI video editor for people and agents. Describe a video, bring your own footage, or remake a video you love, and get a real project you can change down to the frame: ask for a bigger title, a faster cut or new captions, and it changes just that.

> Underneath, HyperFrames is a free, open-source framework (Apache 2.0) for turning HTML, CSS, JavaScript, media and seekable animations into deterministic MP4 videos. Use it locally with the CLI, from AI coding agents like Claude Code, Codex and Cursor with skills, or as the rendering core behind hosted authoring workflows. No React required.

핵심은 **저작 형식이 HTML이라는 점**입니다. 에이전트는 이미 HTML을 잘 씁니다. 컴포지션은 `data-composition-id`·`data-start`·`data-duration`·`data-width`·`data-height`·`data-track-index` 같은 데이터 속성이 달린 HTML 파일 하나이고, `index.html`은 브라우저에서 그대로 열어 재생할 수 있습니다. 빌드 단계가 없고, React를 요구하지 않으며, 전용 타임라인 포맷도 없습니다.

README의 `Why HyperFrames?` 6가지는 이렇습니다.

- **HTML-native**: HTML·CSS·JavaScript로 영상을 프로그래밍. 컴포지션은 데이터 속성이 붙은 HTML 파일.
- **Agent-friendly**: 에이전트는 이미 HTML을 쓰고, CLI는 기본이 비대화형(non-interactive)이라 자동화에 맞습니다.
- **Deterministic**: 같은 입력 → 같은 프레임 → 같은 출력. CI·회귀 테스트·자동 렌더를 염두에 뒀습니다.
- **No build step**: `index.html`이 그대로 재생되고 브라우저에서 바로 미리 볼 수 있습니다.
- **Adapter-based animation**: GSAP, CSS 애니메이션, Lottie, Three.js, Anime.js, WAAPI, 직접 만든 런타임을 붙입니다.
- **Open source**: Apache 2.0. 렌더당 요금도, 상업 이용 임계값도 없다고 README는 적습니다.

### 4가지 사용 방식

| 방식 | 누구에게 | 시작 |
| :--- | :--- | :--- |
| **① 브라우저 HyperFrames Studio** | 코드 없이, 설치 없이 누구나. 영상을 설명하거나 가진 푸티지를 올리면 내장 HyperFrames 에이전트가 만들고 고칩니다. 무료 HeyGen 계정으로 로그인. | [hyperframes.studio/agent](https://hyperframes.studio/agent) |
| **② HyperFrames Studio 데스크톱 앱** | 같은 편집기를 맥·윈도우·리눅스 앱으로. 타이핑하거나 가리키며 편집하고, 내장 에이전트 또는 내 Claude Code·Codex를 붙입니다. 무료 플랜 있음. | [hyperframes.studio/studio/download](https://hyperframes.studio/studio/download) |
| **③ 코딩 에이전트 스킬 또는 CLI** | Claude Code, Codex, Cursor, Gemini CLI 같은 에이전트나 `hyperframes` CLI를 직접. | `npx skills add heygen-com/hyperframes` |
| **④ Claude·ChatGPT·Grok (베타)** | 채팅 안에서 영상을 만들고 싶을 때. 설치 없음. ChatGPT는 Business·Enterprise·Edu 워크스페이스, 웹에서만. | [HyperFrames by HeyGen](https://hyperframes.heygen.com/guides/mcp) 커넥터 또는 Claude 커넥터 디렉터리 |

Studio는 브라우저와 앱 모두 무료 플랜이 있고 에이전트가 포함됩니다. README는 **새 웹 계정에 1회 최대 20,000크레딧**을 준다고 적습니다(가격 페이지 실측은 아래 유료 경계 절 참고). Pro($25/월)는 HeyGen Video 1, Seedance 2.5, Lyria 3 Pro 같은 상위 영상·이미지·음성·음악 모델과 월 25,000크레딧을 더합니다.

### Remotion과 무엇이 다른가

README는 Remotion에서 영감을 받았다고 밝히면서, 둘 다 헤드리스 Chrome과 FFmpeg로 렌더하지만 **저작 모델**이 다르다고 말합니다. Remotion은 React 컴포넌트에, HyperFrames는 사람과 에이전트가 둘 다 쉽게 쓰는 평범한 HTML에 겁니다.

| | **HyperFrames** | **Remotion** |
| :--- | :--- | :--- |
| 저작 | HTML + CSS + 시크 가능한 애니메이션 | React 컴포넌트 |
| 빌드 단계 | 없음. `index.html`을 그대로 재생 | 번들러 필요 |
| 에이전트 인수인계 | 평범한 HTML 파일 | JSX / React 프로젝트 |
| 라이브러리 시계 기반 애니메이션 | 어댑터로 시크 가능, 프레임 정확 | 월클록 패턴은 주의 필요 |
| 분산 렌더 | 로컬 및 AWS Lambda | Remotion Lambda, 성숙한 클라우드 렌더러 |
| 라이선스 | Apache 2.0 | 소스 공개(Remotion License) |

## 핵심 기능 및 스킬 구성

### 동작 방식: HTML 한 장이 곧 영상 소스

README의 예제를 줄이면 이렇게 생겼습니다. 타임라인은 `paused: true`로 만들고 마지막에 `window.__timelines`에 등록합니다.

```html
<div id="stage" data-composition-id="launch" data-start="0" data-width="1920" data-height="1080">
  <video class="clip" data-start="0" data-duration="6" data-track-index="0"
         src="intro.mp4" muted playsinline></video>

  <h1 id="title" class="clip" data-start="1" data-duration="4" data-track-index="1">Launch day</h1>

  <audio data-start="0" data-duration="6" data-track-index="2" data-volume="0.5"
         src="music.wav"></audio>

  <script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/gsap.min.js"></script>
  <script>
    const tl = gsap.timeline({ paused: true });
    tl.from("#title", { opacity: 0, y: 40, duration: 0.8 }, 1);
    window.__timelines = window.__timelines || {};
    window.__timelines.launch = tl;
  </script>
</div>
```

렌더러는 이 HTML을 헤드리스 Chrome에서 **프레임 하나씩 시크**하고 FFmpeg로 인코딩합니다. 그래서 "같은 입력이면 같은 영상"이 나오고, CI에서 회귀 테스트와 자동 렌더에 쓸 수 있습니다.

### 스킬 10종: 코어 6 + 온디맨드 4

HyperFrames는 스킬을 10개 배포합니다. 어떤 영상이든 요청만 하면 되고, `/hyperframes`가 계약과 참고 문서(필름·캡션·오버레이·모션·룩)를 쥐고 있으니 먼저 읽으라고 README는 말합니다.

**코어 세트** — `npx hyperframes skills update`가 설치하는 것, 그리고 설치 픽커가 `Core Skills`로 묶어 보여 주는 6개입니다.

| 스킬 | 하는 일 |
| :--- | :--- |
| [`/hyperframes`](https://github.com/heygen-com/hyperframes/tree/main/skills/hyperframes) | 영상·모션 그래픽·캡션·오버레이를 만들고 고치고 렌더하는 모든 요청의 **첫 진입점**. 렌더 계약과 작업 루프, 유형별 참고 문서(런치·설명·뮤직비디오·데이터·세로 클립·3D·캐릭터 등)를 안내. |
| [`/hyperframes-cli`](https://github.com/heygen-com/hyperframes/tree/main/skills/hyperframes-cli) | CLI를 일별로 정리 — 스캐폴드, 검사, 프레임 보기, 타임라인 편집, 미리보기, 로컬·클라우드 렌더, 공유, 프로젝트 히스토리, JSON 읽기와 실패 복구. |
| [`/hyperframes-registry`](https://github.com/heygen-com/hyperframes/tree/main/skills/hyperframes-registry) | **약 450개**의 기성 블록·컴포넌트(트랜지션, 오버레이, 타이틀, 키네틱 타이포, 캡션, 차트, 지도, 3D, 카메라 무브)를 편집 가능한 소스로 설치. 이름 있는 효과는 직접 만들기 전에 레지스트리부터 검색. |
| [`/media-use`](https://github.com/heygen-com/hyperframes/tree/main/skills/media-use) | 음악·효과음·이미지·아이콘·로고·보이스오버·아바타·생성 영상·자막 전사·누끼·색보정을 HeyGen 또는 무료 로컬 도구로 구하고, 배치한 오디오를 믹스. 어둡고 밋밋한 푸티지 보정도. |
| [`/reverse-any-video`](https://github.com/heygen-com/hyperframes/tree/main/skills/reverse-any-video) | 아무 영상 파일이나 편집 가능한 HyperFrames 프로젝트로 재구성(모션 그래픽, 토킹헤드, 라이브 액션, AI 생성 푸티지). 원본과 프레임 단위로 대조. |
| [`/style-sampling`](https://github.com/heygen-com/hyperframes/tree/main/skills/style-sampling) | 검증된 5가지 시리즈 스타일(콜라주 설명, 금융 설명, 애니메이션 과학 설명, 3D 브랜드 설명, 3D 트루크라임)로 새 에피소드 제작. |

**온디맨드 4개** — 필요할 때 이름으로 설치합니다.

| 스킬 | 하는 일 |
| :--- | :--- |
| [`/figma`](https://github.com/heygen-com/hyperframes/tree/main/skills/figma) | Figma 디자인을 영상으로 — 렌더된 에셋, 브랜드 토큰, 컴포넌트, 스토리보드 프레임을 재구성한 모션, 셰이더, 커넥터 보조 모션. `figma.com` 링크를 붙일 때. |
| [`/slideshow`](https://github.com/heygen-com/hyperframes/tree/main/skills/slideshow) | 발표·피치덱·인터랙티브 덱 — 개별 슬라이드, 조각 공개, 분기, 핫스팟 내비게이션, 발표자 노트가 있는 프레젠터 모드. 결과는 MP4가 아니라 `hyperframes present`로 띄우는 **탐색 가능한 덱**. |
| [`/remotion-to-hyperframes`](https://github.com/heygen-com/hyperframes/tree/main/skills/remotion-to-hyperframes) | 기존 영상 코드·푸티지를 HyperFrames로 이식 — Remotion 우선, Motion Canvas·Lottie·Three.js·p5.js·canvas·일반 HTML/CSS 애니메이션, Manim·After Effects·Blender 렌더까지. 프레임 단위 검증. |
| [`/agent-wrapped`](https://github.com/heygen-com/hyperframes/tree/main/skills/community/agent-wrapped) | (커뮤니티) 내 Claude Code·Codex·ChatGPT 기록으로 만드는 개인 Wrapped 영상. `skills/community/`에 있고 플러그인 번들에는 들어가지 않으며, 이름으로 설치(`npx hyperframes skills update agent-wrapped`). |

README가 따로 소개하는 **커뮤니티 스킬**은 저장소 밖 [heygen-com/hyperframes-community-skills](https://github.com/heygen-com/hyperframes-community-skills)(★365 · 포크 44 · Apache-2.0 · 커뮤니티 유지보수)에 있습니다. `camera-3d-captions`(화자 주위 3D 캡션), `vox-explainer`(콜라주 설명), `p5-paint-animation`(손글씨·페인트), `prod-by-claude`(라이브 코딩 뮤직비디오), `session-story`·`day-in-my-life`(에이전트 세션을 영상으로), `duo`(나란히 놓은 폰 밈), `x-posting-license`(X 프로필 ID 카드) 8종입니다. README는 **커뮤니티 유지보수이고 사용 전 코드 검토를 권장한다**고 명시합니다.

### 렌더 계약: `/hyperframes` 스킬이 잡아 주는 12가지

스킬 본문의 `Contract`는 위반 대부분을 `npx hyperframes check --json`이 `Fix:` 줄과 함께 알려 준다고 적습니다. 핵심 규칙은 이렇습니다.

1. 시간이 있는 모든 요소는 `class="clip"`과 초 단위 `data-start`·`data-duration`을 갖고 `[start, start + duration)` 동안 보입니다. `data-track-index`는 Studio 레인일 뿐이고 그리기 순서는 `z-index`입니다.
2. 영상 길이는 루트의 `data-duration`. 넘으면 잘리고, 일찍 끝나면 마지막 프레임이 유지됩니다.
3. 컴포지션마다 트윈 뒤에 **일시정지된 타임라인 하나**를 만들어 `window.__timelines["<data-composition-id>"] = tl`로 등록합니다.
4. `Date.now()`, 시드 없는 `Math.random()`, 네트워크 요청, 타이머, `repeat: -1` 금지. 보이는 모든 것은 타임라인 시간의 함수여야 합니다.
5. `.clip`에 `display`·`visibility`·`autoAlpha`를 트윈하지 않습니다(자식을 애니메이션). 중첩 레이어는 `visibility`가 아니라 `autoAlpha`로 숨깁니다.
6. GSAP이 변환하는 요소에 CSS `transform`을 쓰지 않고, `left`·`top`·`width`·`height`가 아니라 transform을 애니메이션합니다.
7. 미디어를 `play()`·`pause()`·시크하지 않습니다. `<video>`는 `data-has-audio="true"`일 때 소리를 유지하고 아니면 `muted`, 음악·음성·교체 사운드는 별도 `<audio>`입니다.
8. 모든 `<audio>`에는 `id`가 있어야 믹스에 들어가고, 미디어에 `crossorigin`은 금지, `<video>`의 래퍼가 아니라 `<video>` 자체에 시간을 답니다.
9. 이름만으로 해석되는 건 번들 폰트뿐이고, 다른 글꼴은 `assets/fonts/`의 파일을 `@font-face`로 선언합니다.
10. 에셋 경로는 `assets/...`(앞에 `/` 없이), 하위 컴포지션에서도 같습니다.
11. 푸티지의 색보정·그레인·블러·비네트는 CSS 필터가 아니라 `npx hyperframes media-treatment`(`/media-use`)로 처리합니다.
12. 씬 파일은 스타일·마크업·스크립트를 `<template>` 안에 넣고 루트를 `#root`로 스타일링합니다.

이 밖에도 `Keep it editable` 절은 Studio가 편집하는 태그(씬 하나 = 하위 컴포지션 하나, 읽기 쉬운 짧은 id, 타임드 요소는 스크립트가 아니라 HTML에 직접, 문구·브랜드 색·교체 미디어는 변수 `data-var-text`·`data-var-src`)와 안전 영역(액션 세이프 90%, 타이틀 세이프 80%)을 규정합니다.

### 작업 루프와 CLI

스킬의 `Work loop`는 **계획 → HTML 작성 → 검증(`check`) → 프레임 확인(`snapshot`) → 미리보기(`preview`) → 승인 후 렌더** 순서입니다.

- 새 프로젝트는 `npx hyperframes doctor --json`으로 환경을 먼저 확인합니다(렌더에 FFmpeg·FFprobe가 필요하고, 없으면 지금 안내).
- 기존 프로젝트는 `npx hyperframes timeline --json`으로 무엇이 언제 재생되는지 보고, `npx hyperframes history --since mine --who <you>`로 그동안 사람이 고친 것을 이어받습니다.
- 편집 뒤 `npx hyperframes check --json`으로 모든 오류를 고치고 경고를 저울질한 뒤, `npx hyperframes snapshot --review`로 장면을 눈으로 확인합니다. 15초가 넘는 다큐멘터리형 영상은 스토리라인 3안 → `SPEC.md`(모든 형용사를 숫자로, 기본값은 이름으로 금지, 컷은 프레임으로) → `REVIEW.md`까지 갑니다.
- 렌더는 사람이 Studio 미리보기를 승인했거나, 파일을 요청했거나, 중간 확인을 원치 않는다고 했을 때만 합니다.

CLI는 같은 저장소의 `packages/cli`에서 나오며 명령을 일별로 묶으면 이렇습니다.

| 하는 일 | 명령 |
| :--- | :--- |
| 시작 | `init <dir>`, `capture <url>` (웹사이트를 소재로) |
| 읽기·검사 | `info`, `compositions`, `timeline`, `docs`, `lint`, `check --json` |
| 프레임 보기·측정 | `snapshot`, `keyframes`, `compare`, `audio`, `measure face/hands/ink/cuts/events/frames`, `extract` |
| 타임라인 편집 | `timeline move·trim·split·set·duplicate·delete·apply·undo·ids` (Studio가 하는 편집과 같은 모양으로) |
| 재사용 | `catalog`, `add` (예: `npx hyperframes add data-chart`) |
| 미디어·사운드 | `media-treatment`, `grade-compare`, `remove-background`, `tts`, `transcribe`, `beats`, `normalize-audio` |
| 보여 주고 내보내기 | `preview`, `present`, `render`, `share`, `cloud render`, `lambda render`, `cloudrun render` |
| 관리 | `doctor`, `browser`, `upgrade`, `usage`, `clean`, `feedback`, `memory`, `open`, `catch-up` |

렌더는 어디서 하느냐에 따라 고르는 법이 다릅니다.

| 필요 | 명령 |
| :--- | :--- |
| 로컬(빠른 검토) | `npx hyperframes render --quality draft -o out.mp4` |
| 로컬(최종) | `npx hyperframes render --quality looks -o out.mp4` (또는 `delivery`) |
| 재현 가능한 컨테이너 | `npx hyperframes render --docker --strict -o out.mp4` |
| 변수 배열로 배치 | `npx hyperframes render --batch rows.json -o "renders/{name}.mp4"` |
| 호스티드(Chrome·FFmpeg 없이) | `npx hyperframes cloud render` (HeyGen 크레딧 과금) |
| 내 AWS·GCP | `lambda render`, `cloudrun render` |

FAQ 기준으로 30초 영화는 1~2분에 렌더됩니다. 측정된 예시 하나는 300프레임 1920×1080 컴포지션이 9.8초에 끝났고, 비싼 CSS 선언 하나가 남아 있으면 25초로 늘었습니다.

### 그 밖의 기능: 카탈로그·frame.md·스택

- **카탈로그**: `npx hyperframes add`로 블록·컴포넌트를 편집 가능한 소스로 설치합니다. 예: `flash-through-white`(셰이더 트랜지션), `instagram-follow`(소셜 오버레이), `data-chart`(애니메이션 차트). [hyperframes.heygen.com/catalog](https://hyperframes.heygen.com/catalog)에서 볼 수 있습니다.
- **frame.md**: 브랜드마다 있는 `design.md`를 카메라용으로 뒤집은 **DESIGN.md 상위 집합**입니다. 웹 문맥의 디자인 스펙을 프레임용 토큰·규칙으로 바꿔 에이전트가 스케일을 추측하지 않고 프로모션 영상을 짜게 합니다. [hyperframes.studio/design](https://hyperframes.studio/design)에 Biennale Yellow·BlockFrame·Blue Professional·Bold Poster 등 템플릿이 있습니다.
- **스택**: CLI · Core/Engine/Producer(파싱→헤드리스 Chrome→인코딩→오디오 믹스) · Catalog · 에이전트 스킬 · 브라우저 편집기(`hyperframes preview`, 발전 중) · AWS Lambda 렌더 · hyperframes.studio · frame.md.
- **패키지**: README 표에는 [`hyperframes`](https://github.com/heygen-com/hyperframes/tree/main/packages/cli)(CLI) · `@hyperframes/core` · `@hyperframes/engine`(Puppeteer+FFmpeg 캡처) · `@hyperframes/producer`(캡처·인코딩·오디오 믹스 파이프라인) · `@hyperframes/studio`(브라우저 편집 UI) · `@hyperframes/player`(`<hyperframes-player>` 웹 컴포넌트) · `@hyperframes/shader-transitions` · `@hyperframes/aws-lambda`가 소개돼 있고, `packages/`에는 share·gcp-cloud-run·sdk·lint·parsers·inspector 등 모두 16개 디렉터리가 있습니다.
- **채택 사례**: [ADOPTERS.md](https://github.com/heygen-com/hyperframes/blob/main/ADOPTERS.md)에 HeyGen(자사 영상 제품의 구성·렌더), tldraw(GSAP 코드 디프·내레이션·캡션이 들어간 PR 워크스루 영상 자동 생성), OpenAI(클라우드에서 에이전트 검토·수정 루프로 개발자 영상 편집), TanStack, reap, Typeframe, THU-MAIC(OpenMAIC 일괄 MP4 내보내기), PandaStudio, Skyflo, FlytBase 등이 올라 있습니다.

## 어디에 쓰면 좋을까? (주요 활용처)

| 이런 상황이라면 | 방법·스킬 | 남는 것 |
| :--- | :--- | :--- |
| 폰으로 찍은 클립으로 틱톡·인스타 숏폼 (캡션·음악·텍스트 훅·빠른 수정) | Studio 앱에 푸티지를 넣고 타이핑·포인팅으로 편집 | 브랜드 UGC 영상 |
| 제품 데모·튜토리얼·런치·기능 발표 (웹사이트·화면 녹화에서) | Studio 앱에 URL을 붙이거나 `capture <url>` 후 에이전트에 요청 | 발표·런치 영상 |
| 얼굴 없는 설명 영상·유튜브 에피소드 (주제·대본·보이스오버) | `/style-sampling` 5가지 스타일 또는 `/hyperframes` | 시리즈 에피소드 |
| 마음에 드는 영상을 재현·리메이크 | `/reverse-any-video` | 편집 가능한 프로젝트 |
| 데이터 시각화·차트 레이스·지도 애니메이션 | 카탈로그의 차트·지도 블록 | 애니메이션 차트·맵 |
| PR 워크스루·체인지로그 (코드 디프·내레이션·캡션) | PR 링크를 에이전트에 전달 | 리뷰용 영상(tldraw 사례) |
| 문서·사이트 투어 설명 영상 | 문서나 링크를 전달 | 문서→영상 |
| After Effects 대신 코드로 모션 그래픽, 자동 콘텐츠 파이프라인 | CLI·`cloud render`·AWS Lambda·배치 렌더 | 재현 가능한 렌더 파이프라인 |
| 발표·피치덱·인터랙티브 덱(발표자 모드) | `/slideshow` | `hyperframes present` 덱 |
| Figma 디자인을 움직이는 영상으로 | `/figma` | Figma 기반 모션 |
| 기존 Remotion 프로젝트 이식 | `/remotion-to-hyperframes` | 프레임 단위 검증된 이식 결과 |
| 멀티캠 팟캐스트 컷·캡션·사운드 정리 | Studio 앱의 podcast edit | 팟캐스트 에피소드 |
| 내 Claude Code·Codex 기록으로 연말 결산 | `/agent-wrapped` (커뮤니티) | 개인 Wrapped 영상 |

이 블로그처럼 한 사람이 글·이미지·미니앱을 굴리는 경우라면 **차트·릴리스 노트·PR 설명 영상**이 먼저 눈에 들어옵니다. 이미 만들어 둔 요약 이미지나 데이터 표를 HTML 컴포지션으로 옮기고 `npx hyperframes render`를 CI에 붙이면, 글을 발행할 때마다 같은 템플릿으로 영상이 따라 나옵니다. 코드 없이 먼저 맛보고 싶다면 Studio 무료 플랜에서 계정 크레딧으로 한 편 만들어 보는 편이 빠릅니다.

## 어떻게 쓰는지 (설치와 빠른 시작)

### ① 코딩 에이전트에 스킬 주기 (권장)

```bash
npx skills add heygen-com/hyperframes     # 설치 픽커에서 "Core Skills" 선택
# 픽커 없이(스크립트·CI):
npx hyperframes skills update
```

그다음 에이전트에게 이렇게 말하면 됩니다.

> Using `/hyperframes`, create a 10-second product intro with a fade-in title, a background video, and subtle background music.

요구 사항은 **Node.js 22.19+와 FFmpeg**입니다. 렌더는 로컬에서, 또는 `npx hyperframes cloud render`, 내 AWS Lambda, Google Cloud Run, Docker에서 합니다.

### ② 에이전트 스킬 마켓플레이스·플러그인

주 진입점은 [`.agents/plugins/marketplace.json`](https://github.com/heygen-com/hyperframes/blob/main/.agents/plugins/marketplace.json)입니다. Claude Code와 Codex 매니페스트가 들어 있습니다.

```bash
# Claude Code
claude plugin marketplace add heygen-com/hyperframes
claude plugin install hyperframes@hyperframes

# Codex
codex plugin marketplace add heygen-com/hyperframes
codex plugin add hyperframes@hyperframes
```

Claude Code에서 **hyperframes** 마켓플레이스 자동 업데이트를 켜려면 프로젝트 터미널에서 `claude`를 실행해 `/plugin` → **Marketplaces** → **hyperframes** → **Enable auto-update**를 고릅니다. 이후 `/hyperframes:hyperframes`로 부릅니다. Cursor·Gemini CLI·Copilot 설치와 업데이트는 [플러그인 가이드](https://hyperframes.heygen.com/guides/plugins)에 있습니다.

### ③ CLI로 직접

```bash
npx hyperframes init my-video
cd my-video
npx hyperframes preview      # 브라우저에서 실시간 미리보기
npx hyperframes render       # MP4로 렌더
```

`index.html`이 루트 컴포지션이고, `compositions/`의 하위 컴포지션을 씬마다 하나씩 붙이며, 미디어와 글꼴은 `assets/`에 둡니다. 새 프로젝트는 1920×1080·30fps가 기본입니다. 환경 점검은 `npx hyperframes doctor --json`(렌더에만 FFmpeg·FFprobe가 필요하고, 없으면 힌트를 줍니다), 구조가 바뀔 때마다 `npx hyperframes lint`, 게이트는 `npx hyperframes check --json`입니다.

### ④ 호스티드 MCP 커넥터 (Claude·ChatGPT·Grok, 베타)

로컬 CLI 없이 채팅에서 만들고 렌더합니다. 프로덕션 MCP 주소는 `https://mcp.heygen.com/mcp/hyperframes/`이고 HeyGen 계정과 HyperFrames 커넥터 접근 권한이 필요합니다.

- **Claude**: Customize → Connectors → Discover에서 HyperFrames를 찾아 Connect, HeyGen 로그인. Claude 커넥터 디렉터리에 **HyperFrames by HeyGen**으로 등재돼 있습니다.
- **ChatGPT**: Business·Enterprise·Edu 워크스페이스의 웹에서만. Plugins → **+** → **Add custom MCP server**에 주소를 넣고 인증·위험 경고를 확인한 뒤 플러그인으로 만듭니다. Business에서는 워크스페이스 관리자·소유자만 추가할 수 있습니다.
- **Grok**: grok.com/connectors → New Connector → Custom에 주소를 넣고 HeyGen 인증.
- 각 실행이 끝나면 MP4가 스스로 렌더되고, 대화에서 "MP4 다운로드 링크 보내 줘"라고 하면 됩니다. 해상도·프레임 레이트가 기본값과 달라야 하면(4K, WebM·MOV 등) 로컬 스킬로 만드세요. 호스티드 출력은 로컬 프로젝트 폴더·브라우저 편집기·디버깅 접근을 주지 않습니다.

### 설치 옵션의 차이: `skills add --all` vs `npx hyperframes skills update`

README의 접힌 절이 꽤 중요합니다.

- **픽커는 아무것도 미리 선택돼 있지 않게 열립니다.** **Core Skills** 묶음이면 충분하고, `/slideshow`·`/remotion-to-hyperframes`·`/figma`·`/agent-wrapped`는 필요할 때 설치합니다.
- **픽커 없이**(스크립트·CI) `npx hyperframes skills update`는 **코어 세트만 정확히** 설치합니다. 반면 **`skills add --all`은 공개된 10개 스킬 전부**를 커뮤니티 스킬까지 포함해 설치합니다.
- `.claude/skills`·`.agents/skills` 아래의 저장소 내부 스킬 6개는 기본적으로 제외됩니다. `npx hyperframes skills`는 `/agent-wrapped` 같은 커뮤니티 스킬을 뺀 공개 스킬을 전부 설치하고, 커뮤니티 스킬은 이름으로 설치합니다(`npx hyperframes skills update agent-wrapped`).
- **`skills add`는 skills.sh 레지스트리 blob을 해석하므로 `main`보다 몇 시간 늦을 수 있습니다.** `npx hyperframes skills update`는 **내 CLI 버전과 맞는 릴리스 태그**에서 스킬을 설치하므로 실행하는 CLI와 스킬이 맞습니다.
- 프로젝트 로컬 설치는 **내 영상 프로젝트 디렉터리**에서 실행하세요. HyperFrames 저장소 체크아웃 안에서는 전역 설치로 `npx hyperframes skills update`를 써야 합니다 — 프로젝트 로컬 설치 대상이 추적 중인 `skills/` 소스와 겹쳐 커밋하지 않은 편집을 덮어쓸 수 있습니다.

### 공유

`npx hyperframes auth login`으로 로그인한 뒤 `npx hyperframes share`로 렌더된 리뷰를 볼 사람을 고릅니다. 수정본을 새 버전으로 올리려면 `share --update`, 웹 설정은 `share --manage`입니다. CLI와 데스크톱 앱이 같은 공유 시스템을 쓰고, **워크스페이스당 무료 프로젝트 5개**입니다.

## 무료 오픈소스 vs 유료 Studio Pro 경계 & 주의사항

### 어디까지가 무료이고 어디부터 돈이 나가나

| 항목 | 무료 (Apache-2.0 코어) | HeyGen 계정·과금 |
| :--- | :--- | :--- |
| 프레임워크·CLI·스킬 | 무료 · 상업 이용 가능 · 렌더당 요금·상업 임계값 없음(README) | — |
| 로컬 미리보기·렌더 | **무료·무제한, 계정 불필요**(프로젝트는 내 컴퓨터에 남음) | — |
| Studio (브라우저·앱) — Free | 무료. 가격 페이지 실측: 1회성 크레딧 **5,000**, AI 영상 클립 **월 3개**, 로컬 내보내기 무제한, 클라우드 내보내기·클라우드 프로젝트·팀 리뷰 미포함, 월 리필 없음 | — |
| Studio Pro | — | **$25/월**, 월 **25,000크레딧**, 상위 모델(HeyGen Video 1·Seedance 2.5·MiniMax H3 Max 등), 배경 제거 무제한, 클라우드 내보내기·클라우드 프로젝트·팀 리뷰, 크레딧 1개월 이월 |
| Studio Max | — | **$59/월**, 월 **60,000크레딧**(Pro의 2.4배) |
| 클라우드 렌더 | — | `hyperframes cloud render`는 HeyGen 크레딧 과금 |
| 보이스·음악 | 계정 없으면 Kokoro 로컬 음성, 번들 효과음, 내가 넣은 음악 | HeyGen 보이스, 10,000트랙 음악 카탈로그, 아바타 |
| 호스티드 MCP 커넥터 | — | HeyGen 계정·OAuth 필요(베타) |
| 리뷰 공유 | 워크스페이스당 무료 프로젝트 5개 | — |

> **크레딧 숫자가 README와 가격 페이지에서 다릅니다.** README는 새 웹 계정에 1회 **최대 20,000크레딧**이라고 적고, 2026-12-28에 확인한 [hyperframes.studio/pricing](https://hyperframes.studio/pricing)은 Free 플랜을 **1회성 5,000크레딧**으로 표시합니다. README의 up to(최대) 표현과 프로모션 변동에 따른 차이로 보이며, 또한 가격 페이지에는 2027-01-01 23:59 PT까지 월간 Pro·Max 첫 달 30% 할인(신규 고객 한정)이 붙어 있습니다. 크레딧·가격은 바뀔 수 있으니 결제 전 계정과 가격 페이지에서 확인하세요.

FAQ를 보면 무료 범위가 명확합니다. 프레임워크·CLI·스킬은 Apache 2.0 오픈소스이고 내 컴퓨터의 렌더는 무료이며 계정도 필요 없습니다. 돈이 드는 쪽은 에이전트 구독과 HeyGen이 운영하는 선택 기능(보이스·아바타·클라우드 렌더·호스티드 커넥터·Studio의 상위 모델)입니다. 라이선스는 Apache 2.0이라 **상업 이용도 허용**되지만, 내가 넣는 글꼴·음악·푸티지는 그 자체의 라이선스를 따릅니다.

### 꼭 챙길 주의사항

- **CLI 텔레메트리(PostHog)를 인지하세요.** CLI는 명령 이름과 결과, 렌더 성능·체크포인트, 오류 이름, 레지스트리 추가 항목, 설치한 스킬, 시스템 정보(OS·CPU·메모리 형태, Node·CLI 버전, 샌드박스 런타임, CLI를 구동하는 코딩 에이전트 이름)를 PostHog 미국 클라우드로 보냅니다. 파일 경로·프로젝트 이름·컴포지션 내용·프롬프트·영상·환경 변수 값은 보내지 않는다고 문서는 밝힙니다. 로그인 전에는 무작위 설치 id, HeyGen 로그인 뒤에는 사용자 이름에서 파생한 id로 계정에 연결되고 이메일은 보내지 않습니다. EU·EEA·영국·스위스에서는 동의 전까지 꺼져 있고(`npx hyperframes telemetry enable`로 켬), 그 밖의 지역은 첫 실행 안내 뒤 켜집니다. 끄는 방법은 `npx hyperframes telemetry disable`, 또는 `HYPERFRAMES_NO_TELEMETRY=1`·`DO_NOT_TRACK=1`입니다. CI, 개발 빌드, ChatGPT·Codex 클라우드 샌드박스에서는 항상 꺼져 있습니다. 스킬 본문은 첫 실행 전에 사람에게 사용 통보를 한 번 알리고 `npx hyperframes events --skill=<이름>`을 실행하게 돼 있습니다. `feedback`도 이 사용 통계를 타고 전송됩니다.
- **로컬 렌더와 클라우드는 데이터 경로가 다릅니다.** 로컬 미리보기·렌더는 프로젝트가 내 컴퓨터에 남습니다. 클라우드 렌더는 프로젝트를 HeyGen으로 업로드하고, 호스티드 커넥터는 내 HeyGen 계정 안에서 만듭니다. 에이전트가 받은 프롬프트는 어차피 에이전트 제공자에게 갑니다. 사내 자료로 영상을 만든다면 이 경로 구분을 먼저 확인하세요.
- **커뮤니티 스킬은 코드를 먼저 읽으세요.** 커뮤니티 스킬은 HyperFrames 큐레이션 배포판에 속하지 않고, 에이전트에게 명령 실행·파일 읽기·네트워크 서비스 호출·**돈 쓰기**를 지시할 수 있다고 저장소 README가 경고합니다. 사용 전에 `SKILL.md`, 스크립트, 의존성, 요청 권한을 검토하세요. 저장소 검토와 자동 검사가 위험을 줄여 주지만 보안 보장은 아니라고 적혀 있습니다. `hyperframes-community-skills`는 2026-11-24에 마지막 푸시된 상태입니다.
- **0.x 버전에 릴리스가 매우 잦습니다.** 2026-03-26 첫 릴리스 이후 9개월 만에 764개, 12월에만 72개가 나왔고 최신 `v0.10.79`도 알려진 문제 두 가지(컷이 무음 구간에서 시작하면 다음 소리가 일찍 들리는 렌더 문제, Code 편집기로 열린 파일에 이미지를 넣고 타이핑하면 이미지가 사라지는 문제 — 수정 PR #11057 검토 중)를 릴리스 노트에 적고 있습니다. 재현성이 필요하면 `--cli-version <정확한 버전>`처럼 버전을 고정하고, 스킬은 `npx hyperframes skills update`로 CLI와 버전을 맞추세요.
- **저장소가 큽니다.** GitHub 저장소 크기가 약 592MiB이고, `packages/producer/tests/**/output.mp4`의 골든 회귀 테스트 베이스라인이 Git LFS로 약 240MB입니다. 소스만 필요하면 `GIT_LFS_SKIP_SMUDGE=1 git clone https://github.com/heygen-com/hyperframes.git`로 건너뛸 수 있습니다.
- **요구 사항과 글꼴.** Node.js 22.19+가 필요하고, 렌더에만 FFmpeg·FFprobe가 필요합니다(`npx hyperframes doctor --json`). 이름만으로 해석되는 글꼴은 번들 폰트뿐이라, 다른 글꼴은 파일을 `assets/fonts/`에 두고 `@font-face`로 선언해야 합니다. 선언하지 않은 글꼴은 렌더에서 기본 글꼴로 떨어질 수 있고 `npx hyperframes lint`가 잡아 줍니다.
- **호스티드 MCP는 베타입니다.** 가용성·인터페이스·기능·크레딧·플랜 요구 사항이 바뀔 수 있습니다. 출력은 기본 설정으로만 렌더되고, 로컬 프로젝트 폴더·브라우저 편집기·디버깅 접근을 주지 않습니다. 프로덕션 주소로만 연결하고, 비밀·민감 자료는 보내지 마세요.
- **자동 설치 도구를 구분하세요.** `npx skills`는 Vercel Labs의 `skills` 설치기(제3자 CLI)이고 `npx hyperframes`는 npm의 HyperFrames CLI입니다. 스킬 설치도 프로젝트 파일과 에이전트 설정을 바꾸므로, 처음에는 테스트 프로젝트에서 돌려 보고 커밋해 두는 편이 안전합니다.
- **보안 취약점 신고.** 공개 이슈 대신 GitHub Security Advisory로 신고합니다. 저장소는 접수 48시간 내 확인, 7일 내 수정·완화 계획을 목표로 하고 지원 버전은 0.x, 범위는 `@hyperframes/*` npm 스코프와 저장소 코드 전체입니다.

## 오늘의 실무 포인트 (인사이트)

**첫째, '에이전트가 이미 잘하는 형식'을 저작 언어로 골랐습니다.** Remotion은 영상을 React 컴포넌트로 씁니다. 강력하지만 에이전트가 결과를 내려면 JSX 프로젝트 구조와 번들러를 거쳐야 하고, 사람이 볼 때는 코드와 타임라인이 따로 놉니다. HyperFrames는 HTML 파일 하나에 `data-start`·`data-duration`을 달고, 브라우저에서 그대로 재생됩니다. 빌드 단계가 없으니 에이전트가 쓴 파일을 사람이 열어 바로 확인하고, Studio는 **같은 파일**을 편집합니다. "에이전트가 쓰기 쉬운 형식 = 사람도 검토하기 쉬운 형식"이라는 선택이 ★ 115k의 이유로 보입니다. tldraw가 PR 워크스루 영상을 자동으로 만들고 OpenAI가 개발자 영상을 에이전트 검토 루프로 편집한다는 ADOPTERS.md 사례가 그 방향을 보여 줍니다.

**둘째, 결정론적 렌더는 자동화의 전제 조건입니다.** 같은 입력이면 같은 프레임이 나오도록 `Date.now()`, 시드 없는 난수, 타이머, 네트워크 요청을 금지하는 12개 계약을 스킬에 박아 두었습니다. 덕분에 `check`·`snapshot`·`compare`로 회귀를 잡고 CI에서 매번 같은 영상을 뽑을 수 있습니다. 보고서·릴리스 노트·데이터 차트처럼 **내용은 바뀌지만 모양은 같아야 하는** 영상일수록 이 성질이 값을 합니다.

**셋째, 무료 경계가 '코드'와 '모델·클라우드'로 깔끔하게 갈립니다.** Apache-2.0 코어·CLI·스킬은 무료이고 로컬 렌더는 계정도 크레딧도 쓰지 않으며 상업 이용도 됩니다. 과금은 HeyGen의 모델·보이스·아바타·클라우드 렌더·호스티드 커넥터처럼 **HeyGen 인프라를 쓰는 순간**에만 생깁니다. 다만 README의 20,000크레딧과 가격 페이지의 5,000크레딧처럼 숫자가 달라질 만큼 정책이 자주 움직이므로, 의사결정 근거는 항상 가격 페이지와 계정에서 다시 확인해야 합니다.

**넷째, 금융·보안 실무자에게는 데이터 경로가 가장 중요합니다.** 로컬 렌더는 프로젝트가 기기 밖으로 나가지 않지만, 클라우드 렌더는 HeyGen으로 업로드되고 호스티드 커넥터는 내 계정에서 빌드합니다. CLI 텔레메트리는 `telemetry disable`·환경 변수로 끌 수 있고 CI에서는 자동으로 꺼지며, EU 등은 동의 전에는 꺼져 있습니다. 커뮤니티 스킬은 명령 실행·네트워크 호출·과금까지 할 수 있어 코드 검토가 필수입니다. 0.x에 하루 여러 번 릴리스가 나오니 `--cli-version` 고정과 스킬·CLI 버전 일치는 기본값으로 두는 편이 좋습니다.

**다섯째, 10개 스킬은 '계약 하나 + 도구 여럿'으로 나뉩니다.** `/hyperframes`가 렌더 계약과 작업 루프를 쥐고, `/hyperframes-cli`가 실행, `/hyperframes-registry`가 약 450개 블록의 재사용, `/media-use`가 소재 조달을 맡습니다. `/reverse-any-video`·`/style-sampling`·`/figma`·`/slideshow`·`/remotion-to-hyperframes`는 특정 작업을 위한 온디맨드 확장입니다. 설치할 때는 `npx hyperframes skills update`(코어 6개, CLI와 같은 릴리스 태그)와 `skills add --all`(커뮤니티 포함 10개)의 차이를 기억하세요.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요? 라이선스는 어떻게 되나요?

프레임워크·CLI·스킬은 **Apache-2.0**으로 무료이고, 내 컴퓨터에서의 렌더는 무료이며 계정도 필요 없습니다. 상업 이용도 허용됩니다. 돈이 드는 쪽은 에이전트 구독과 HeyGen의 선택 기능(보이스·아바타·클라우드 렌더·호스티드 커넥터)이며, Studio는 무료 플랜이 있고 Pro $25/월·Max $59/월이 있습니다. 내가 넣는 글꼴·음악·푸티지는 각자 라이선스를 따릅니다.

### Q. HeyGen 계정이나 API 키가 필요한가요?

로컬에서 만들고 렌더하는 데는 필요 없습니다. HeyGen 계정이 필요한 것은 HeyGen 보이스와 음악, 아바타, 클라우드 렌더, 호스티드 MCP 커넥터, Studio 앱입니다. `npx hyperframes auth login`으로 로그인합니다.

### Q. Claude Code 말고 다른 에이전트에서도 되나요?

됩니다. 스킬을 지원하는 코딩 에이전트면 되고, Claude Code·Codex·Cursor·Gemini CLI·GitHub Copilot·Google Antigravity·IBM Bob·OpenCode를 FAQ가 예로 듭니다. 아직 없다면 Claude Code나 Codex로 시작하라고 권합니다.

### Q. Remotion과는 뭐가 다른가요?

Remotion은 영상을 React 컴포넌트로 쓰고 번들러가 필요합니다. HyperFrames는 HTML·CSS·JavaScript에 데이터 속성으로 타이밍을 적고 일시정지한 타임라인을 시크해 렌더하며, 빌드 단계가 없습니다. 라이선스도 HyperFrames는 Apache 2.0, Remotion은 소스 공개(Remotion License)입니다. 기존 Remotion 프로젝트는 `/remotion-to-hyperframes`로 프레임 단위 검증하며 옮길 수 있습니다.

### Q. Studio 무료 플랜에서는 무엇이 되나요? 크레딧은 얼마인가요?

2026-12-28 가격 페이지 기준으로 무료 플랜은 1회성 크레딧 5,000, AI 영상 클립 월 3개, AI 보이스오버·캡션·음악·효과음, 로컬 내보내기 무제한이고 클라우드 내보내기·클라우드 프로젝트·팀 리뷰는 빠집니다. README는 새 웹 계정에 1회 최대 20,000크레딧이라고 적어 숫자가 다릅니다. Pro는 $25/월에 월 25,000크레딧과 상위 모델, Max는 $59/월에 월 60,000크레딧입니다. 결제 전 가격 페이지와 계정에서 확인하세요.

### Q. `npx skills add --all`과 `npx hyperframes skills update`는 뭐가 다른가요?

`npx hyperframes skills update`는 **코어 세트 6개만** 내 CLI 버전과 맞는 릴리스 태그에서 설치합니다. `skills add --all`은 공개된 10개 스킬을 커뮤니티 스킬까지 포함해 설치하고, `skills add`는 skills.sh 레지스트리를 읽으므로 `main`보다 몇 시간 늦을 수 있습니다. 픽커 없이 코어만 원하면 `npx hyperframes skills update`를 쓰세요.

### Q. 클라우드 렌더와 로컬 렌더는 어떻게 다른가요?

로컬 렌더는 Node.js 22.19+와 FFmpeg만 있으면 무료·무제한이고 프로젝트가 내 컴퓨터에 남습니다. `npx hyperframes cloud render`는 Chrome·FFmpeg 없이 HeyGen 클라우드에서 렌더하고 HeyGen 크레딧을 씁니다. 내 AWS Lambda(`lambda render`)나 Google Cloud Run(`cloudrun render`), Docker(`render --docker --strict`)도 지원합니다.

### Q. Windows에서도 되나요?

됩니다. CLI와 에이전트 스킬은 Windows PowerShell에서 렌더까지 돌아가고, Studio 데스크톱 앱은 Windows 설치 프로그램(64비트 인텔·AMD)을 제공합니다. 브라우저에서 편집하려면 `npx hyperframes preview`를 쓰면 됩니다.

### Q. 내 영상이나 프롬프트가 HeyGen으로 전송되나요?

로컬 미리보기·렌더에서는 프로젝트가 내 컴퓨터에 남고 전송되지 않습니다. 클라우드 렌더는 프로젝트를 HeyGen으로 업로드하고, 호스티드 커넥터는 내 HeyGen 계정에서 빌드합니다. CLI는 명령 이름·렌더 성능 같은 사용 데이터를 보내지만 로그인 전에는 무작위 id로 익명 처리되고 프로젝트 이름·영상 내용은 보내지 않습니다. `npx hyperframes telemetry disable`로 끌 수 있습니다. 에이전트에 입력한 프롬프트는 에이전트 제공자에게 갑니다.

### Q. 최신 버전은 무엇인가요?

2026-12-28 기준 최신 정식 릴리스는 **`v0.10.79`**(2026-12-27 23:51 KST)이고 npm `hyperframes`도 `0.10.79`입니다. 12월에만 72개 릴리스가 나올 만큼 자주 바뀌므로, 설치·렌더 전 [Releases](https://github.com/heygen-com/hyperframes/releases)에서 최신 버전과 알려진 문제를 확인하세요.

## 원문 및 관련 링크

- GitHub 저장소: [https://github.com/heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) · [README](https://github.com/heygen-com/hyperframes/blob/main/README.md) · [Releases](https://github.com/heygen-com/hyperframes/releases) · [v0.10.79](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.79)
- 공식 사이트·문서: [hyperframes.studio](https://hyperframes.studio) · [가격](https://hyperframes.studio/pricing) · [문서](https://hyperframes.heygen.com/introduction) · [FAQ](https://hyperframes.heygen.com/faq) · [프라이버시와 텔레메트리](https://hyperframes.heygen.com/privacy) · [MCP 커넥터 가이드](https://hyperframes.heygen.com/guides/mcp) · [플러그인 가이드](https://hyperframes.heygen.com/guides/plugins)
- 카탈로그·디자인: [Catalog](https://hyperframes.heygen.com/catalog) · [예제](https://hyperframes.heygen.com/examples) · [frame.md 템플릿](https://hyperframes.studio/design)
- 스킬 소스: [skills/hyperframes](https://github.com/heygen-com/hyperframes/tree/main/skills/hyperframes) · [skills/hyperframes-cli](https://github.com/heygen-com/hyperframes/tree/main/skills/hyperframes-cli) · [skills/hyperframes-registry](https://github.com/heygen-com/hyperframes/tree/main/skills/hyperframes-registry) · [skills/media-use](https://github.com/heygen-com/hyperframes/tree/main/skills/media-use) · [skills/reverse-any-video](https://github.com/heygen-com/hyperframes/tree/main/skills/reverse-any-video) · [skills/style-sampling](https://github.com/heygen-com/hyperframes/tree/main/skills/style-sampling) · [skills/figma](https://github.com/heygen-com/hyperframes/tree/main/skills/figma) · [skills/slideshow](https://github.com/heygen-com/hyperframes/tree/main/skills/slideshow) · [skills/remotion-to-hyperframes](https://github.com/heygen-com/hyperframes/tree/main/skills/remotion-to-hyperframes) · [skills/community/agent-wrapped](https://github.com/heygen-com/hyperframes/tree/main/skills/community/agent-wrapped)
- 커뮤니티 스킬: [heygen-com/hyperframes-community-skills](https://github.com/heygen-com/hyperframes-community-skills)
- npm·패키지: [hyperframes](https://www.npmjs.com/package/hyperframes) · [packages/cli](https://github.com/heygen-com/hyperframes/tree/main/packages/cli) · [packages/core](https://github.com/heygen-com/hyperframes/tree/main/packages/core) · [packages/engine](https://github.com/heygen-com/hyperframes/tree/main/packages/engine) · [packages/producer](https://github.com/heygen-com/hyperframes/tree/main/packages/producer) · [packages/aws-lambda](https://github.com/heygen-com/hyperframes/tree/main/packages/aws-lambda)
- 저장소 규칙·문서: [SECURITY.md](https://github.com/heygen-com/hyperframes/blob/main/SECURITY.md) · [ADOPTERS.md](https://github.com/heygen-com/hyperframes/blob/main/ADOPTERS.md) · [CONTRIBUTING.md](https://github.com/heygen-com/hyperframes/blob/main/CONTRIBUTING.md) · [LICENSE (Apache-2.0)](https://github.com/heygen-com/hyperframes/blob/main/LICENSE) · [skills-manifest.json](https://github.com/heygen-com/hyperframes/blob/main/skills-manifest.json) · [plugin.json](https://github.com/heygen-com/hyperframes/blob/main/plugin.json)
- 관련 글: [mattpocock/skills — 실제 엔지니어링을 위한 에이전트 스킬 27종](/mattpocock-skills-for-real-engineers/)

> 기준: 저장소 메타데이터(별 115,026 · 포크 11,021 · `open_issues_count` 299 = 열린 이슈 99 + 열린 PR 200 · 구독자 255 · 기여자 API 213명 · 생성 2026-03-10 10:51 KST · `pushed_at` 2026-12-28 09:13 KST · `main` 커밋 9,935개 · 최신 커밋 `afa289a` · 릴리스 764개/태그 794개 · 최신 릴리스 `v0.10.79`(2026-12-27 23:51 KST) · 언어 TypeScript · Apache-2.0)는 2026-12-28 09:16~09:20 KST GitHub API 조회 값이며, 스킬 10종의 역할과 렌더 계약은 같은 날 `skills/*/SKILL.md`(hyperframes·CLI·레지스트리·media-use·reverse-any-video·style-sampling·figma·slideshow·remotion-to-hyperframes·agent-wrapped)와 README, `skills-manifest.json`, `plugin.json`, `package.json`을 직접 확인해 정리했습니다. 가격·크레딧은 같은 날 hyperframes.studio/pricing과 FAQ를 확인한 값이며, OG 카드 수치(Contributors 257 · Used by 334 · Discussions 31)는 카드 스냅샷입니다. 프로젝트와 요금제는 계속 바뀌므로 설치 전 최신 README와 가격 페이지를 다시 확인하세요.
