---
layout: post
title: "[오픈소스 추천] Thysrael/Horizon — RSS·HN·X·레딧을 0~10점 루브릭으로 걸러 내 일일 브리핑을 만드는 개인 AI 뉴스 레이더 (★ 22,103 · MIT · v2.1.0)"
description: "RSS·해커뉴스·X·레딧 등을 모아 프로필별 0~10점 루브릭으로 걸러 내 일일 브리핑을 만드는 개인 AI 뉴스 레이더 Horizon. Processing Profiles·11개 소스·MCP·uv 설치법과 보안 주의점을 정리합니다."
date: 2026-12-28 20:57:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "Horizon", "AI뉴스", "RSS", "MCP", "자동화"]
image:
  path: /images/horizon-og.png
  alt: "Thysrael/Horizon GitHub OpenGraph 카드 — Your personal AI news radar. Less noise, more signal. | 用 AI 构建你专属的新闻雷达 — Contributors 100 · Issues 6 · Discussions 9 · Stars 22k · Forks 3k"
permalink: /horizon-personal-ai-news-radar/
---

좋은 글은 RSS 피드, 해커뉴스, 레딧, X 타임라인, 텔레그램 채널, 메일 뉴스레터에 흩어져 있는데 읽을 시간은 한정돼 있습니다. [Thysrael/Horizon](https://github.com/Thysrael/Horizon)은 이 흩어진 소스를 한곳에 모아 **거르고, 중복을 합치고, 맥락과 커뮤니티 반응을 붙여** 매일 아침 브리핑 한 장으로 돌려주는 **개인 AI 뉴스 레이더**입니다.

저장소 소개문은 한 줄로 이렇습니다. **“📡 Your personal AI news radar. Less noise, more signal.”**(중국어 병기: “用 AI 构建你专属的新闻雷达”) — “개인용 AI 뉴스 레이더. 노이즈는 줄이고 시그널만 남긴다”는 뜻입니다. README 첫머리의 슬로건은 **“Enjoy the News itself. Leave others to Horizon”**(뉴스 자체를 즐기고, 나머지는 Horizon에 맡겨라)입니다. 2026-02-20에 저장소가 열린 뒤 이 글을 쓰는 **2026-12-28 21:00 KST** 기준 별 **22,103**개 · 포크 **2,919**개를 모았고, MIT 라이선스에 주 언어는 **Python**입니다. 최신 릴리스는 오늘 낮(12:11 KST)에 나온 **`v2.1.0`**입니다.

> **이미지 안내**: 맨 위 대표 이미지는 저장소의 GitHub OpenGraph 카드(`1200×600`)를 Chirpy 대표 박스 비율(40:21)에 맞춰 위아래에 흰 여백 15px씩을 넣어 `1200×630`으로 만든 것입니다. 카드에는 `Thysrael/Horizon`, 저장소 설명 앞부분(“Your personal AI news radar. Less noise, more signal.”과 “用 AI 构建你专属的新闻雷达”), 청록색 원 안에 들어간 검은 미어캣 로고, 그리고 `Contributors 100 · Issues 6 · Discussions 9 · Stars 22k · Forks 3k`가 찍혀 있습니다. 이 숫자는 스냅샷이라 아래 표의 API 실측(★ 22,103 · 포크 2,919 · 열린 이슈 7 + 열린 PR 32)과 조금 다르며, 차이는 아래 ‘숫자 이야기’에서 풀어 두었습니다. 본문 중간에는 README의 **Ranked Daily Briefing** 스크린샷(`docs/assets/overview_en.png`, 1598×1594)을 그대로 넣어, “38개 아이템 중 16개를 골랐다”는 머리말 아래 9.0·8.0·7.0 점 배지가 붙은 목록이 실제로 어떻게 보이는지 보여 줍니다.

## 3줄 핵심 요약

- **11종 소스를 모아 프로필별 0~10점 루브릭으로 걸러 냅니다**: 해커뉴스·RSS/Atom·레딧·텔레그램·X·Bluesky·Mastodon·GitHub·OpenBB·GDELT·Google News에서 최근 24시간(기본) 글을 모아 URL 중복을 합치고, 글마다 프로필을 하나 골라 점수·요약·태그를 매긴 뒤 프로필별 컷오프(예: `tech-news` 7.0 · `tech-blog` 4.0)를 넘는 것만 남깁니다. 이어 같은 토픽 중복 제거(`topic_dedup`), 카테고리·프로필별 할당량(`category_groups`), 전체 상한(`max_items`)으로 다듬습니다. ★ **22,103** · 포크 **2,919** · 열린 이슈 **7** + 열린 PR **32**(`open_issues_count` 39) · **MIT** · 최신 **`v2.1.0`**(2026-12-28) · Python **3.11.5+**.
- **“Processing Profiles”가 이 프로젝트의 핵심입니다**: 2.0에서 하나로 고정돼 있던 프롬프트·0~10점·출력 형식을 프로필 폴더 4개 파일(`profile.json`·`match.md`·`analysis.md`·`enrichment.md`)로 쪼갰습니다. 기본 프로필은 `tech-news`·`tech-blog`·`finance-news`·`ai-creator`·`flightsim-news` 5종이고, 폴더를 복사해 Markdown만 고치면 Python 없이 내 기준의 프로필을 만들 수 있습니다. 소스에 프로필을 못 박거나(`"profile": "tech-blog"`), 후보 배열(`["tech-news", "finance-news"]`)을 주거나, 비워 두면 AI가 고릅니다.
- **오늘 나온 `v2.1.0`이 Bluesky·GitHub Trending·WeCom을 더했습니다**: 저장소 안에 **MCP 서버**(`uv run horizon-mcp`, 툴 13개·리소스 7개)와 **에이전트 스킬**(`npx skills add Thysrael/Horizon --skill horizon -g`)이 들어 있고, 결과는 Markdown·GitHub Pages·이메일·웹훅(Feishu/Lark·DingTalk·Slack·Discord)·위챗·**WeCom(기업위챗) 그룹 로봇**으로 받습니다. 다만 이제 열 달 된 프로젝트라 PR이 하루에 수십 개씩 올라오고, X 키워드 검색은 유료 Apify만 되며, 레딧 비로그인 수집은 현재 막혀 있습니다(이슈 #405).

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [Thysrael/Horizon](https://github.com/Thysrael/Horizon) · 표시 이름 **Horizon** · 기본 브랜치 `main`(`gh-pages` 브랜치 별도) · **2026-02-20 17:22 KST** 생성 · 저장소 크기 **20,143 KB**(약 20 MB) · GitHub 주제 태그 9개(`aggregator`, `feishu-bot`, `llm`, `mcp`, `news`, `openclaw`, `personal-assistant`, `python`, `webhook`) · Discussions 활성 · 홈페이지 [horizon1123.top](https://www.horizon1123.top) · 데모 사이트 [thysrael.github.io/Horizon](https://thysrael.github.io/Horizon/) |
| 별 · 포크 · 이슈 | ★ **22,103** · 포크 **2,919** · 구독자 **64** · `open_issues_count` **39** = **열린 이슈 7 + 열린 PR 32** · Discussions **9** · 기여자 API **95명**(익명 1명 포함, 계정 94개) · 상위 기여자 `Thysrael` 352 · `rudycelekli` 29 · `arjunbattula17` 17 · `AdithyanandanArun` 17 · `SanderYaz` 12 — 2026-12-28 21:00 KST GitHub API 조회 기준 |
| 릴리스 · 커밋 | 최신 **`v2.1.0`**(2026-12-28 12:11 KST, “v2.1.0: Bluesky, GitHub Trending & WeCom Delivery”) · 직전 `v2.0.0`(2026-12-24 16:45 KST, “v2.0.0: Custom Profiles”) · 태그 3개(`v1.0.0`·`v2.0.0`·`v2.1.0`, GitHub Release는 2개) · `main` 누적 커밋 **593개** · 최신 커밋 `d90bdd6`(2026-12-28 12:37 KST “refactor(scrapers): share social feed handling and preserve remote Mastodon handles”) · 최근 푸시 2026-12-28 12:37 KST |
| 언어 · 라이선스 | GitHub 언어 바이트 **Python 1,432,581**(약 99.7%) · Shell 3,247 · Dockerfile 1,254 · **MIT**(Copyright © Thysrael) |
| 요구 사양 | **Python 3.11.5+**(`requires-python = ">=3.11.5"`) · 패키지 관리·실행은 `uv` 권장(`pip install -e .`, Docker Compose 가능) · 에이전트 스킬 설치만 **Node.js 22.20+**(`npx skills add …`) · 선택 extras: `openbb`(OpenBB 재무 뉴스), `twitter`(Playwright + Chromium), `litellm`, `dev`(pytest) |
| 규모 | 지원 소스 **11종** · 기본 프로필 **5종** · 전달 채널 **5종** + v2.1.0 WeCom 그룹 로봇 · MCP 툴 **13개**(README 표에는 12개가 적혀 있고 `hz_send_webhook`이 `src/mcp/server.py`에 추가로 있음) · MCP 리소스 **7개** · 고정 UI 라벨 언어 **5종**(`en`·`zh`·`ru`·`ar`·`fr`) · 요약은 `ai.languages`로 어떤 언어든 가능 · CLI 엔트리포인트 6개(`horizon`·`horizon-mcp`·`horizon-wizard`·`horizon-chatgpt`·`horizon-webhook`·`horizon-wechat`) |
| 만든 곳 | GitHub 사용자 [Thysrael](https://github.com/Thysrael)(개인 프로젝트, README에 “maintained in spare time”) · README 하단에 Modelflare·Compshare·OfoxAI·AstraFlow·APIXO·APINEBULA 등 **스폰서 6곳** 표기 · QQ 커뮤니티 2개(1군 1106121909 정원, 2군 1139539935 개방) · 커뮤니티 프로젝트 MastHead(로컬 웹 콘솔)·Hovq(Android 관리 앱) |

> **숫자 이야기**: 공식 OpenGraph 카드에는 **Contributors 100 · Issues 6 · Discussions 9 · Stars 22k · Forks 3k**가 찍혀 있습니다. 21:00 KST API 실측과 맞는 값은 Discussions 9 · Stars 22k(실제 22,103) · Forks 3k(실제 2,919)이고, **Issues 6은 카드 스냅샷 시점의 열린 이슈 수**로 지금은 7건입니다. 그 사이에 하나 늘었는데, 2026-12-28 19:12 KST에 올라온 #462 “add Sinhala (si) fixed interface localization”이 바로 그것입니다. API의 `open_issues_count` 39는 이슈와 PR의 합이므로 따로 셌습니다: **열린 이슈 7건 + 열린 PR 32건**. Contributor 100과 REST 기여자 집계 95명(익명 1명 포함)의 5명 차이는 카드 갱신 시점·집계 방식 차이로 보이며, 기여자 상위 5명이 API 집계 기여 581건 중 427건(73.5%)을 차지하는 **1인 주도 프로젝트**입니다(`Thysrael` 352커밋). 같은 시각 별도 22,101에서 22,103으로 두 개 늘어 있었습니다 — 숫자는 **조회 시점의 스냅샷**으로 보세요.

## 프로젝트 소개: 수집이 아니라 ‘편집 정책’을 설정하는 뉴스 레이더

README는 Horizon을 이렇게 소개합니다. **“Good reads are scattered across feeds, forums, and timelines, while your attention is finite. Horizon collects, filters, and deduplicates them, then brings the worthwhile ones to you with context and community discussion.”** — 좋은 글은 피드·포럼·타임라인에 흩어져 있고 주의력은 한정돼 있으니, Horizon이 모아서 거르고 중복을 합친 뒤, 읽을 가치가 있는 것만 맥락과 커뮤니티 토론을 붙여 가져온다는 것입니다. 그리고 한 줄 더: **“Your taste shapes both what you read and what you want out of it. Breaking news calls for ‘why it matters’; an engineering deep dive calls for ‘what I can use.’”**

### README가 내세우는 6가지 원칙

- **📡 소스를 한곳으로** — RSS, Hacker News, Reddit, Telegram, X, GitHub, 금융 뉴스 등을 한곳에서 추적합니다.
- **🎯 읽을 가치를 정하기** — 프로필별 0~10점 루브릭을 정의하고, 프로필별 컷오프를 정하고, 프로필별로 반복 보도를 합칩니다.
- **🧩 읽을거리마다 맞는 옷** — 요약·배경·해결책·시사점을 평범한 Markdown 프롬프트와 JSON 블록 정의로 바꿉니다.
- **💬 헤드라인 밖으로** — 지난 브리핑 맥락(`history_search`), 웹 배경(`web_search`), 커뮤니티 토론을 더합니다.
- **⚖️ 모든 관심사에 자리 배분** — 전체 길이 상한과 카테고리·프로필별 할당량으로 한 토픽이 전체를 잡아먹지 못하게 합니다.
- **📬 늘 보는 곳에서 읽기** — 다국어 Markdown 브리핑을 만들어 GitHub Pages에 올리거나 이메일·위챗·웹훅으로 보냅니다.

### 5단계 파이프라인

아키텍처 도표(`docs/assets/architecture.svg`)는 이렇게 말합니다. **“Ten source types feed a shared pipeline: collect and merge, route to one profile, analyze and select, enrich selected items, and render a briefing.”** (도표의 “Ten source types”는 Bluesky가 들어오기 전 숫자입니다 — 뒤의 소스 표 메모 참고.)

| 단계 | 하는 일 | 세부 |
| :--- | :--- | :--- |
| ① 수집·병합 | 여러 소스를 동시에 가져와 합칩니다 | 동시 수집 · URL 중복 제거 · 출처별 실패를 보고용 리포트로 보존 |
| ② 프로필 라우팅 | 아이템 하나를 프로필 하나로 보냅니다 | 고정(`"profile": "tech-blog"`) · 자동(`"auto"` 또는 생략) · 후보 목록(`["tech-news", "finance-news"]`) 중 AI 선택 |
| ③ 분석·선별 | 0~10점 채점 → 컷오프 → 주제 중복 제거 → 할당량 | 프로필의 `analysis.md` 루브릭, `threshold`, `topic_dedup`, `category_groups` 큐, `max_items`, `profile_order` |
| ④ 보강(enrich) | 선택된 아이템만 출력 블록으로 씁니다 | `enrichment.md`의 블록 계약, 블록별 허용 툴(`history_search`·`web_search`), 언어별 1회 생성 |
| ⑤ 렌더링 | 언어별 Markdown 브리핑을 조립합니다 | 최종 AI 호출 없이 프로필별로 묶어 렌더 · `data/summaries/` 저장 · GitHub Pages·이메일·웹훅·위챗·WeCom 전달 |

CLI(`uv run horizon`)나 MCP 툴(`hz_run_pipeline`, 단계별 `hz_*`) 어느 쪽으로도 같은 파이프라인을 부릅니다.

### Processing Profiles: 다섯 벌의 편집 규칙

| 무엇을 따라 읽나 | 기본 프로필 | 무엇을 받나 |
| :--- | :--- | :--- |
| 기술 뉴스 | `tech-news` | 구체적인 사건과 배경, 필요하면 과거 보도·영향·커뮤니티 토론 |
| 엔지니어링 심층 글 | `tech-blog` | 문제 배경, 해결책, 옮겨 쓸 수 있는 시사점 |
| 금융 뉴스 | `finance-news` | 시장·기업 요약과 배경, 직접 영향 |
| AI 크리에이터 소재 | `ai-creator` | 요약, 시의적절한 훅·콘텐츠 앵글·커뮤니티 토론 |
| 플라이트 시뮬레이션 | `flightsim-news` | 발표와 배경, 시머에게 갖는 의미, 커뮤니티 토론 |

프로필 하나는 폴더 하나이고, 그 안의 파일은 넷으로 정해져 있습니다.

```text
profiles/tech-blog/
├── profile.json    # 출력 섹션, 글자 예산, 샘플링, 툴
├── match.md        # 자동 라우팅 때 이 프로필에 맞는 콘텐츠 기준
├── analysis.md     # 0~10점 채점 루브릭
└── enrichment.md   # 출력 섹션별 작성 방식
```

`profile.json`에는 `content` 예산이 들어 있습니다. `tech-blog`는 `analysis_max_chars: 16000`, `enrichment_max_chars: 24000`, `sampling: "head-middle-tail"`이라서 4,000단어짜리 디버깅 회고 글도 머리·가운데·꼬리를 나눠 24,000자까지 읽습니다. `finance-news`는 4,000/8,000자에 `prefix`(앞부분)입니다. 긴 글을 한 편에 24,000자까지 넣는다는 건 토큰 사용량도 그만큼 커진다는 뜻이라, 뒤의 비용 절에서 다시 짚습니다.

나만의 프로필을 만드는 법은 간단합니다. **기존 폴더를 복사해 Markdown 프롬프트만 고치면 Python은 건드리지 않습니다.** 2.0 릴리스 노트는 “무엇이 8/10이 되고 3/10이 되는지, Horizon이 글을 얼마나 읽을지, 각 섹션이 어떤 툴(`history_search`, `web_search`)을 부를 수 있을지, 최종 브리핑에 어떤 섹션이 나올지”를 직접 정한다고 설명합니다.

### 점수는 어떻게 매기나 — 프로필별 0~10 루브릭

점수는 AI가 프로필의 `analysis.md` 루브릭으로 0~10을 주고, 점수·이유·한 줄 요약·태그를 JSON으로 받아 검증합니다. `tech-news` 프로필의 눈금은 이렇습니다.

| 점수 | 등급 | 뜻 |
| :--- | :--- | :--- |
| 9~10 | 획기적 | 주요 돌파, 패러다임 전환, 주요 버전, 중대한 연구, 업계를 바꾸는 발표 |
| 7~8 | 높은 가치 | 중요한 발전, 기술 심층 분석, 새 접근, 통찰력 있는 분석, 유용한 도구 |
| 5~6 | 흥미로움 | 점진적 개선, 유용한 튜토리얼, 보통 수준의 관심 |
| 3~4 | 낮은 우선순위 | 일상적 업데이트, 상식, 얕은 다룸, 홍보 위주 |
| 0~2 | 노이즈 | 스팸, 주제 밖, 사소한 업데이트, 순수 홍보 |

`tech-news` 프롬프트는 **기술 깊이, 신규성, 예상 영향, 출처 품질, 관련성, 구체적 근거, 실질적 커뮤니티 토론**을 봅니다. 응답 파싱에 실패하면 지수 백오프로 재시도하고, 잘못된 분석 응답은 한 번 고쳐 쓰게 한 뒤에도 검증을 통과하지 못하면 점수를 `null`로 저장합니다.

컷오프는 `processing.profile_settings.<프로필>.threshold`에 0~10 사이 값으로 둡니다. `null`이거나 프로필 설정을 빼면 점수 필터를 끕니다.

```json
{
  "processing": {
    "profile_settings": {
      "tech-news": { "threshold": 7.0, "topic_dedup": true },
      "tech-blog": { "threshold": 4.0, "topic_dedup": false }
    }
  }
}
```

저장소의 예제 설정(`data/config.example.json`)은 `tech-news` 7.0, `tech-blog` 4.0, `finance-news` 7.0, `ai-creator` 7.0, `flightsim-news` 7.0입니다. 긴 심층 글은 4.0으로 낮게, 속보는 7.0으로 높게 — 프로필마다 눈높이를 다르게 두는 것이 이 설계의 요점입니다.

### 지원 소스 11종

| 소스 | 가져오는 것 | 댓글 | 인증·비고 |
| :--- | :--- | :--- | :--- |
| **Hacker News** | 점수순 톱 스토리 | 예(상위 N개) | `fetch_top_stories`, `min_score` |
| **RSS / Atom** | 모든 RSS·Atom 피드(선택적 전문 추출) | — | `content_extractor`: `trafilatura`는 기본 포함, Firecrawl·Outcrawl·SpecStream 선택 |
| **Reddit** | 서브레딧 글 + 사용자 글 | 예(상위 N개) | 비로그인 수집. 차단되면 로그인 리다이렉트·JSON 403·RSS 404로 실패 보고 |
| **Telegram** | 공개 채널 메시지 | — | API 키 불필요(`https://t.me/s/<channel>`), 공개 채널만 |
| **Twitter / X** | 사용자 타임라인(Apify 또는 Playwright), 키워드 검색(Apify만) | 예(Apify만) | `APIFY_TOKEN`(유료) 또는 로그인 쿠키(Playwright) |
| **Bluesky** | 공개 사용자 피드·키워드 검색 | — | 로그인 불필요(비인증 ATProto AppView API) — **v2.1.0 신규** |
| **Mastodon** | 공개 계정 피드·해시태그 타임라인 | — | 로그인 불필요 |
| **GitHub** | 사용자 이벤트, 저장소 릴리스 & Trending | — | `GITHUB_TOKEN` 권장(시간당 60 → 5,000회) · Trending은 **v2.1.0 신규** |
| **OpenBB** | 워치리스트·제공자별 기업 금융 뉴스(공시 포함) | — | `uv sync --extra openbb`, `fetch_filings`·`filings_provider` |
| **GDELT** | 검색 질의에 맞는 뉴스 | — | HTTP 429면 한 번 재시도 |
| **Google News** | RSS 기반 뉴스 검색 | — | `query`, `language`, `country`, `max_results` |

> **문서 지연 하나**: 아키텍처 도표 설명문은 아직 “Ten source types”이고 그림 안에는 이미 삭제된 `OSS Insight` 소스가 남아 있습니다(설정 문서에 “OSS Insight (Removed)” 항목이 따로 있음). v2.1.0에서 Bluesky가 더해지며 README의 소스 표(11종)가 먼저 갱신된 것으로 보입니다.

### v2.1.0 — Bluesky, GitHub Trending & WeCom Delivery (2026-12-28 12:11 KST)

오늘 낮에 나온 최신 릴리스입니다. 릴리스 노트는 “더 많은 소스, 더 많은 언어, 더 많은 전달 방법”이라고 요약합니다.

- **새 소스·범위** — **Bluesky**(로그인·API 키 없이 공개 계정을 팔로우하고 키워드로 검색), **GitHub Trending**(프로그래밍 언어와 기간으로 저장소 발견), **OpenBB**(금융 뉴스 옆에 기업 공시를 함께 추적).
- **다국어 브리핑** — 아랍어 다이제스트를 오른쪽→왼쪽(RTL) 레이아웃으로, 프랑스어는 제목·라벨까지 번역. GitHub Pages에서 같은 브리핑의 다른 번역본 사이를 전환하고, 아랍어 성조 부호 유무와 상관없이 과거 보도를 더 안정적으로 찾습니다.
- **전달·CLI** — **WeCom(기업위챗)** 그룹 채팅에 그룹 로봇으로 브리핑 전송, 한 번의 CLI 요약으로 무엇을 모았고 저장했고 보냈는지 확인, 429 레이트리밋 웹훅 메시지를 제한된 대기 시간 안에서 재시도.
- **내부 개선** — AI 제공자 호환성과 폴백 처리, 더 깨끗한 RSS 본문, 더 완전한 X 게시물, 더 정확한 교차 소스 중복 제거, MCP·설정 마법사·알림 안정성 수정.

릴리스 노트는 상단 요약 12줄과 Added 7건 · Fixed 88건 · Performance 1건을 합쳐 **총 108개 항목**으로 정리돼 있습니다(v2.0.0 이후 나흘 사이에 머지된 것 포함). GitHub Trending은 `type: "trending"`으로 설정하고 `since`(`daily` 기본·`weekly`·`monthly`), `language`, `spoken_language`를 고를 수 있습니다.

```json
{
  "sources": {
    "github": [
      {
        "type": "trending",
        "since": "weekly",
        "language": "python",
        "spoken_language": "zh",
        "enabled": true,
        "category": "github-trending",
        "profile": "tech-news"
      }
    ]
  }
}
```

GitHub에는 공개 Trending API가 없어서 Trending 페이지를 긁어옵니다. 아이템 ID가 `github:trending:<YYYY-MM-DD>:<owner>/<repo>`처럼 날짜별로 붙어서, 연속으로 트렌딩한 저장소는 이틀 연속 다시 들어오고 같은 저장소가 여러 차트에 나타나면 다이제스트 하나로 합칩니다.

### v2.0.0 — 한 벌의 규칙에서 프로필로 (2026-12-24 16:45 KST)

4일 전 릴리스 노트는 이렇게 운을 뗍니다. **“In Horizon 1.x, every item went through one hardcoded prompt, one 0-10 score, and one summary format. That worked well enough for breaking tech news, and badly for long-form writing.”** 4,000단어짜리 디버깅 회고 글도 속보와 같은 루브릭으로 채점되고, 앞부분만 읽은 채 잘려 짧은 요약이 됐으며, 취향이 기본 프롬프트와 다르면 Python을 고치고 포크를 유지해야 했다는 것입니다. 2.0은 이 고정 파이프라인을 Processing Profiles로 바꿨습니다.

> **1.x에서 올라가면 주의**: 최상위 `filtering`과 `version` 키는 더 이상 받지 않습니다. `docs/upgrading.md` 마이그레이션 안내를 먼저 보라고 릴리스 노트가 적고 있습니다.

### 실제 결과물: Ranked Daily Briefing

![Horizon Ranked Daily Briefing 화면 — 머리말 "From 38 items, 16 important content pieces were selected", 1번부터 16번까지 제목마다 9.0·8.0·7.0 점 배지가 붙은 목록](/images/horizon-overview.png)

README의 **Ranked Daily Briefing** 스크린샷입니다. “From 38 items, 16 important content pieces were selected”라는 머리말 아래 1번부터 16번까지 제목이 있고, 가장 높은 **9.0점**은 “Cloudflare and OpenAI launch Agent Cloud for enterprise AI agent deployment with GPT-5.4”, 그 아래 **8.0점** 8건, **7.0점** 7건 순입니다. 점수 배지는 색으로 구분됩니다(9.0은 자주색, 8.0·7.0은 주황색). 데모 사이트 `thysrael.github.io/Horizon` 첫 화면에는 언어별로 최근 다이제스트 20개씩(확인한 순간 중국어 2026-12-07~12-28, 영어 2026-07-10~07-30)이 링크돼 있었고, `2026/12/28/summary-zh.html`·`summary-en.html` 같은 날짜별 페이지와 언어별 Atom 피드(`feed-zh.xml`·`feed-en.xml`)도 제공됩니다. 반면 저장소 홈페이지 `horizon1123.top`은 이 글을 쓰는 순간 HTTP 500을 돌려주어 직접 확인하지 못했습니다(일시 장애인지 확인되지 않음).

### 전달 채널 5종 + WeCom 그룹 로봇

| 채널 | 하는 일 |
| :--- | :--- |
| **Markdown 아카이브** | `data/summaries/`에 다국어 일일 브리핑 저장 |
| **GitHub Pages 일일 사이트** | 생성된 Markdown을 `docs/`로 복사해 매일 갱신되는 브리핑 사이트로 게시 |
| **이메일 구독** | SMTP로 구독자에게 발송, IMAP으로 구독·해지 메일 처리(`SUBSCRIBE`·`UNSUBSCRIBE`) |
| **웹훅 알림** | 성공·실패 카드를 Feishu/Lark·DingTalk·Slack·Discord 또는 사용자 지정 엔드포인트로 푸시 |
| **WeChat 알림** | iLink Bot으로 전달(QR 로그인 뒤 봇에게 첫 메시지를 보내야 함, 위챗 답장 한도 적용) |
| **WeCom(기업위챗) 그룹 로봇** | v2.1.0 — `platform: "wecom"` 웹훅. 4,096바이트를 넘으면 `template_card`(text_notice)로 요약 카드 전송 |

웹훅은 `delivery`로 전체 요약 한 통(`summary`)인지, 개요 + 아이템별 한 통씩(`summary_and_items`)인지 고르고, `platform`은 `generic`·`feishu`·`lark`·`wecom`, `layout`은 `markdown` 또는 Feishu/Lark용 접이식 카드(`collapsible`)입니다. 템플릿 변수는 `#{date}`·`#{language}`·`#{important_items}`·`#{all_items}`·`#{result}`·`#{timestamp}`·`#{message_title}`·`#{message_kind}`·`#{summary}`, 아이템별 메시지에는 `#{item_index}`·`#{item_count}`·`#{item_title}`·`#{item_url}`·`#{item_score}` 등이 더해집니다. HTTP 429를 받으면 `Retry-After`를 따라 최대 3번 재시도하고, 언어별 배치마다 총 대기 예산은 60초입니다.

WeCom 카드는 `published_url` 템플릿(예: `…/#{year}/#{month}/#{day}/summary-#{language}.html`)을 주면 전체 브리핑 링크로 열리고, 주지 않으면 마크다운 파일(`Horizon-<date>-<lang>.md`)을 로봇의 `upload_media`로 올려 첨부로 붙입니다.

### MCP 서버와 에이전트 스킬

Horizon에는 **MCP 서버가 내장**돼 있습니다. `uv run horizon-mcp`가 stdio로 뜨고, “MCP 계층은 Horizon 비즈니스 로직을 다시 구현하지 않고 기존 fetch·score·filter·enrich·summarize 모듈을 그대로 재사용”합니다.

| 묶음 | 툴 |
| :--- | :--- |
| 설정 | `hz_validate_config` — 설정과 필요한 환경 변수 검증 |
| 단계별 실행 | `hz_fetch_items`(수집·중복 제거 → `raw`) · `hz_score_items`(→ `scored`) · `hz_filter_items`(→ `filtered`) · `hz_enrich_items`(→ `enriched`) · `hz_generate_summary`(Markdown 생성) |
| 한 번에 | `hz_run_pipeline` — fetch → score → filter → enrich → summarize |
| 실행 기록 | `hz_list_runs` · `hz_get_run_meta` · `hz_get_run_stage` · `hz_get_run_summary` |
| 운영 | `hz_get_metrics` · `hz_send_webhook`(README 표에는 아직 없고 코드에 있음) |

리소스 7개는 `horizon://server/info`, `horizon://metrics`, `horizon://runs`, `horizon://runs/{run_id}/meta`, `horizon://runs/{run_id}/items/{stage}`, `horizon://runs/{run_id}/summary/{language}`, `horizon://config/effective`입니다. 실행마다 `data/mcp-runs/<run_id>/` 아래에 `meta.json`·`raw_items.json`·`scored_items.json`·`filtered_items.json`·`enriched_items.json`·`summary-<lang>.md`가 남고, 단계 하나를 다시 돌리면 그 뒤 단계의 산출물과 요약이 지워집니다. 같은 `run_id`를 다시 쓰려 하면 `HZ_RUN_ID_EXISTS`를 돌려주고 기존 산출물은 건드리지 않습니다.

```json
{
  "mcpServers": {
    "horizon": {
      "command": "uv",
      "args": ["run", "horizon-mcp"],
      "cwd": "/absolute/path/to/Horizon"
    }
  }
}
```

MCP가 아니라 **에이전트 스킬**로도 설정·실행·프로필 작성을 시킬 수 있습니다. Node.js 22.20+에서 `npx skills add Thysrael/Horizon --skill horizon -g`로 Claude Code·Codex·OpenCode·OpenClaw에 설치하고, 데모 사이트의 `downloads/horizon-skill.zip`으로도 받을 수 있습니다. 문서의 예시는 “Horizon으로 AI 추론·오픈소스 도구를 다루는 중국어 뉴스 레이더를 하루 최대 10건으로 만들어 줘”, “오늘 브리핑의 원문 링크를 보여 줘”, “해결책과 트레이드오프를 강조하는 엔지니어링 글 프로필을 만들어 줘” 같은 요청입니다.

## 어디에 쓰면 좋을까? (주요 활용처)

### 1. 매일 아침 개인 뉴스 레이더

AI·보안·개발 소식을 매일 30분씩 훑는 대신, 관심 피드 20~30개를 넣어 두고 하루 한 장 브리핑만 받습니다. 24시간 창(`collection.time_window_hours: 24`) 안의 글 중 컷오프를 넘는 것만 남으니, 읽는 시간이 줄고 “왜 중요한지”가 함께 붙습니다. 플라이트 시뮬레이션(`flightsim-news`)처럼 취미용 프로필을 따로 둬도 같은 브리핑에 넣을 수 있습니다.

### 2. 자동 뉴스 블로그·뉴스레터 운영

Markdown 출력 + GitHub Pages 게시 + 매일 도는 워크플로 템플릿이 이미 들어 있어서, “수집 → 점수 → 선별 → 보강 → 게시” 파이프라인을 그대로 뉴스레터·블로그 운영에 씁니다. 이 블로그의 AI·IT·보안 동향 자동 발행과 비교하면, Horizon은 **프로필 단위로 분류·루브릭·출력 형식을 분리**한다는 점이 다릅니다. 이메일 구독(SMTP·IMAP)으로 구독자에게 보내는 뉴스레터 형태도 가능합니다.

### 3. 보안·취약점·패치 동향 추적

KISA 보호나라·CISA·보안 블로그·CVE 관련 피드를 `tech-news`나 별도 보안 프로필에 물리면, 점수 높은 항목만 매일 정리됩니다. `history_search`로 “지난 90일 브리핑에서 이 제품 언급을 찾아줘” 같은 보강이 가능해, 같은 취약점의 후속 보도를 놓치지 않게 해 줍니다.

### 4. 엔지니어링 블로그 심층 읽기

`tech-blog` 프로필은 4,000단어짜리 글도 머리·가운데·꼬리를 나눠 24,000자까지 읽고 “문제 → 해결책 → 시사점”으로 요약합니다. 컷오프를 4.0처럼 낮게 둬서 신규성보다 **1차 증거와 솔직한 트레이드오프**가 있는 글을 잡는 설계입니다.

### 5. 투자·재무 뉴스

`finance-news`에 OpenBB(워치리스트·공시)와 CNBC·금융 RSS를 연결하면 종목별 뉴스와 공시를 한 다이제스트로 봅니다. OpenBB는 선택 extra(`uv sync --extra openbb`)이고 `fetch_filings`·`filings_provider`(예: `sec`)로 공시 수집을 켭니다.

### 6. 콘텐츠 크리에이터의 소재 발굴

`ai-creator` 프로필은 “시의적절한 훅·콘텐츠 앵글·커뮤니티 토론”을 블록으로 뽑아 줍니다. 키워드 검색이 되는 Apify 모드를 쓰면 X·검색어 기반으로 소재를 넓힐 수 있습니다.

### 7. 에이전트·MCP 워크플로에 뉴스 수집을 붙이기

Claude Code 같은 MCP 클라이언트에서 `hz_run_pipeline`이나 단계별 툴을 부르면, 대화 중에 “지금 소스에서 새 글을 수집하고 7점 이상만 요약해 줘” 같은 작업을 시킬 수 있습니다. 단계별로 `run_id`를 이어 가며 중간 산출물(`scored_items.json` 등)을 들여다볼 수 있는 것도 장점입니다.

## 어떻게 쓰는지 (설치부터 일일 브리핑까지)

### ① 사전 준비

- **Python 3.11.5+** 와 [`uv`](https://github.com/astral-sh/uv) (pip 설치·Docker도 가능)
- LLM API 키 하나(Anthropic·OpenAI·Gemini·DeepSeek·MiniMax·DashScope·Doubao·Atlas Cloud·Azure OpenAI 등) 또는 로컬 Ollama
- 선택: `GITHUB_TOKEN`(GitHub 소스 레이트리밋 60 → 5,000회/시간), `APIFY_TOKEN`(X 수집), Node.js 22.20+(에이전트 스킬 설치만)

### ② 설치

```bash
git clone https://github.com/Thysrael/Horizon.git
cd Horizon
uv sync
```

### ③ 설정 — 마법사 또는 수동 `config.json`

가장 빠른 길은 대화형 마법사입니다.

```bash
uv run horizon-wizard
```

“LLM inference”, “web security”처럼 관심사를 물어 보고 `data/config.json`을 만들어 줍니다. ChatGPT 유료 구독자는 OpenAI API 키 없이 **Sign in with ChatGPT**(`openai-chatgpt` 제공자)를 고를 수도 있습니다(`uv run horizon-chatgpt login` → `uv run horizon-chatgpt models`).

수동으로 하려면 `.env`와 설정 파일을 복사해 고칩니다.

```bash
cp .env.example .env                          # Add your API keys
cp data/config.example.json data/config.json  # Customize your sources
```

README의 최소 설정 예시입니다.

```jsonc
{
  "ai": {
    "provider": "openai",
    "model": "gpt-5.6-sol",
    "api_key_env": "OPENAI_API_KEY"
  },
  "sources": {
    "rss": [
      {
        "name": "Simon Willison",
        "url": "https://simonwillison.net/atom/everything/",
        "profile": "tech-news"
      }
    ]
  },
  "processing": {
    "profiles_dir": "profiles",
    "default_profile": "tech-news",
    "profile_settings": {
      "tech-news": { "threshold": 7.0, "topic_dedup": true }
    }
  }
}
```

### ④ API 키와 모델 폴백

`api_key_env`는 **키 값이 아니라 환경 변수 이름**입니다. 실제 키는 `.env`에 둡니다(예: `OPENAI_API_KEY=sk-your-key`, Gemini는 `"provider": "gemini"`, `"model": "gemini-3.6-flash"`, `"api_key_env": "GOOGLE_API_KEY"`). `data/config.json`의 어떤 문자열이든 `${VAR_NAME}` 문법으로 환경 변수를 끼워 넣을 수 있어서, 비공개 RSS URL이나 웹훅 토큰을 설정 파일에 직접 쓰지 않아도 됩니다.

모델 폴백은 `ai.models` 배열로 정합니다. 요청은 항상 첫 항목에서 시작하고, 빈 응답·레이트리밋·결제 오류(HTTP 402)·서버 오류(5xx)·연결 실패가 나면 같은 프롬프트를 다음 항목으로 넘깁니다. 첫 번째 비어 있지 않은 응답이 이깁니다.

```json
{
  "ai": {
    "models": [
      { "provider": "deepseek", "model": "deepseek-v4-flash", "api_key_env": "DEEPSEEK_API_KEY" },
      { "provider": "openai", "model": "gpt-5-mini", "api_key_env": "OPENAI_API_KEY" }
    ],
    "temperature": 0.3,
    "languages": ["ko"]
  }
}
```

로컬 모델은 Ollama 제공자를 씁니다(`"provider": "ollama"`, `"base_url": "http://localhost:11434"` 생략 시 기본, `"api_key_env": ""`).

### ⑤ 첫 실행과 출력

```bash
uv run horizon [OPTIONS]
```

| 옵션 | 기본값 | 설명 |
| :--- | :--- | :--- |
| `--hours N` | `24` | 최근 N시간 안의 글을 가져옴 |
| `-d`, `--data-dir PATH` | `data` | 상태 디렉터리(요약·구독자·기본 `config.json` 위치) |
| `-c`, `--config PATH` | `<data-dir>/config.json` | 설정 파일 경로(상태 디렉터리는 그대로) |
| `-l`, `--log-level LEVEL` | `WARNING` | 로그 레벨(`DEBUG`/`INFO`/`WARNING`/`ERROR`/`CRITICAL`) |

생성된 브리핑은 `data/summaries/`(또는 `<data-dir>/summaries/`)에 저장됩니다. 실행이 끝나면 CLI가 수집·저장·전달 결과를 요약해 줍니다(v2.1.0).

### ⑥ 나만의 프로필 만들기

1. `profiles/`에서 가까운 프로필 폴더(예: `tech-blog`)를 복사해 `profiles/my-profile/`로 이름을 바꿉니다.
2. `profile.json`의 `id`·`name`과 블록 예산, `match.md`·`analysis.md`·`enrichment.md`의 프롬프트를 고칩니다.
3. 소스에 `"profile": "my-profile"`로 못 박거나, `"auto"`로 두거나, `["tech-news", "my-profile"]`처럼 후보 목록을 줍니다. 없는 프로필 ID는 오류입니다.
4. 블록에서 검색을 쓰려면 블록의 `tools` 배열에 `web_search`·`history_search`를 선언합니다(`[]`면 도구 없음).

### ⑦ 균형 잡힌 다이제스트(할당량) 설정

`digest` 아래에서 전체 상한과 그룹별 할당량을 정합니다. 할당량은 프로필 필터와 주제 중복 제거 **뒤**, 보강(enrich) **앞**에 적용돼, 최종 다이제스트에 들어갈 수 있는 아이템만 비싼 보강 호출을 받게 됩니다.

```jsonc
{
  "digest": {
    "max_items": 20,
    "category_groups": {
      "ai": { "limit": 5, "categories": ["ai-news", "ai-tools", "machine-learning"] },
      "finance": { "limit": 5, "categories": ["finance", "business", "equities"] }
    },
    "default_group": "other",
    "default_group_limit": 3
  }
}
```

`"group_by": "profile"`로 두면 카테고리 대신 프로필 ID로 묶습니다(예: `tech-news` + `tech-blog` 합쳐 12건). `profile_order`는 최종 요약의 섹션 순서입니다.

### ⑧ 전달 채널 설정 — 이메일·웹훅·WeCom·위챗

**이메일**은 `email.enabled: true`로 켜고 SMTP(발송)·IMAP(구독·해지 메일 확인)를 적습니다. 비밀번호는 `password_env`가 가리키는 환경 변수에 둡니다. Resend SMTP 예시는 `smtp.resend.com:465`, `imap_enabled: false`이고 수신자는 `data/subscribers.json`에서 읽습니다.

**웹훅**은 아래처럼 켭니다.

```json
{
  "webhook": {
    "enabled": true,
    "url_env": "HORIZON_WEBHOOK_URL",
    "delivery": "summary",
    "platform": "generic",
    "layout": "markdown",
    "request_body": { "text": "#{message_title}\n#{summary}" }
  }
}
```

**WeCom 그룹 로봇**은 `platform: "wecom"`에 `published_url`을 넣으면 카드가 호스팅된 다이제스트를 엽니다.

```json
{
  "webhook": {
    "enabled": true,
    "url_env": "HORIZON_WEBHOOK_URL",
    "platform": "wecom",
    "delivery": "summary",
    "languages": ["zh"],
    "published_url": "https://example.github.io/Horizon/#{year}/#{month}/#{day}/summary-#{language}.html"
  }
}
```

**위챗 알림**은 iLink Bot(Tencent의 `openclaw-weixin` 클라이언트 프로토콜)으로 보냅니다. `wechat.enabled: true`, `chunk_size` 기본 4,000자이고, 아래 명령으로 로그인·상태 확인·테스트를 합니다. 세션은 `<data-dir>/wechat_session.json`에 저장되며 POSIX에서 권한 `0600`입니다.

```bash
uv run horizon-wechat login                     # WeChat으로 스캔한 뒤 봇에게 메시지 하나 보내기
uv run horizon-wechat status                    # 연결 상태와 남은 추정 답장 수
uv run horizon-wechat test --lang zh --dry-run  # 연결·전송 없이 미리보기
uv run horizon-wechat test --lang zh            # 테스트 발송
```

문서에 따르면 실제 테스트에서 **컨텍스트 하나당 10회 답장** 한도가 관찰됐고, 봇에게 다시 메시지를 보내 컨텍스트를 새로 고쳐야 합니다. 일일 한도 초기화 여부는 확인되지 않았다고 적혀 있습니다.

### ⑨ GitHub Pages와 매일 자동 실행

`docs/` 폴더가 그대로 GitHub Pages 사이트가 됩니다. 저장소에는 꺼져 있는 워크플로 템플릿 **`.github/workflows/daily-summary.yml.disabled`**가 들어 있고, 설정을 채워 이름을 `daily-summary.yml`로 바꾸면 매일 돌기 시작합니다. 템플릿의 cron은 `0 23 * * *`(UTC) — 한국 시간 **08:00**입니다. 주석에는 “GitHub 예약 워크플로가 늦게 도는 현상을 상쇄하려고 일부러 일찍 잡았다”고 적혀 있습니다. 단계는 checkout → Python 3.12 → uv → `uv sync` → `cp data/config.github.json data/config.json` → `uv run horizon --hours 24` → 언어 인덱스 스크립트 → `peaceiris/actions-gh-pages`로 `./docs` 게시(`keep_files: true`)입니다. API 키는 워크플로의 `env:`에 `secrets`로 연결합니다.

{% raw %}
```yaml
env:
  OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
  ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
  GOOGLE_API_KEY: ${{ secrets.GOOGLE_API_KEY }}
  HORIZON_WEBHOOK_URL: ${{ secrets.HORIZON_WEBHOOK_URL }}
```
{% endraw %}

### ⑩ Docker로 실행

```bash
git clone https://github.com/Thysrael/Horizon.git
cd Horizon

# 선택: 첫 실행 전에 쉼표로 구분한 extras와 함께 빌드
docker compose build --build-arg EXTRAS=openbb horizon

docker compose run --rm horizon [OPTIONS]
```

전문 추출에 쓰는 `trafilatura`는 기본 설치에 포함됩니다. `twitter` extra는 Playwright 브라우저와 시스템 패키지가 필요해서 기본 Dockerfile에는 깔리지 않습니다.

### ⑪ MCP 서버와 에이전트 스킬

```bash
uv run horizon-mcp          # MCP 클라이언트가 띄우는 stdio 서버
uv run python scripts/check_mcp.py   # 모듈 임포트·경로·설정·메트릭 스모크 체크
```

MCP 클라이언트 설정은 위 “MCP 서버와 에이전트 스킬” 절의 JSON을 쓰면 되고, 비밀값은 `.env` 대신 `data/mcp.secrets.json` 같은 파일에 둘 수도 있습니다. 다른 경로의 비밀 파일을 쓰려면 서버 환경에 `HORIZON_MCP_SECRETS_PATH`를 지정합니다.

```bash
npx skills add Thysrael/Horizon --skill horizon -g   # Node.js 22.20+
```

## 보안 · 운영 시 꼭 챙길 주의사항

### 라이선스·유지보수·신고 창구

- **MIT 라이선스**로 상업적 사용·수정·재배포가 가능합니다. 다만 README 하단에 Modelflare·Compshare·OfoxAI·AstraFlow·APIXO·APINEBULA 등 스폰서 링크가 붙어 있고, 이들은 프로젝트와 별개 상용 서비스입니다.
- 만든 사람은 개인 개발자 **Thysrael**이고 README에 “여가 시간에 유지보수하는 오픈소스 프로젝트”라고 적혀 있습니다. 커뮤니티는 QQ 그룹 중심이고, 문서(README 번역·문서 사이트)는 영어·중국어·일본어·프랑스어가 중심입니다.
- 보안 취약점은 공개 이슈가 아니라 **`thysrael@gmail.com`으로 비공개 신고**합니다(`SECURITY.md`). 접수 확인 목표는 7일 이내, 지원 버전은 최신 유지보수 버전뿐입니다.
- 프로젝트가 매우 빠르게 움직입니다. v2.1.0은 v2.0.0 이후 나흘 만에 나온 릴리스이고, 열린 PR이 32건입니다(2026-12-28 기준). **운영에는 태그 고정**(`git checkout v2.1.0`)과 변경 로그 확인을 권합니다.

### API 키·토큰 관리 — 무엇이 `.gitignore`에 있고 없는지

`.gitignore`는 `.env`, `data/config.json`, `data/seen.json`, `data/summaries/*.md`, `data/subscribers.json`, `data/mcp.secrets.json`, `data/mcp-secrets.json`, `data/mcp-runs/`, `data/x_cookies_*.json`, `data/wechat_session.json`을 무시합니다. 설정 문서도 “`api_key_env`에는 환경 변수 이름만, 실제 키는 `.env`에”라고 강조합니다.

다만 MCP 비밀 파일로 지원되는 **`.cursor/mcp.secrets.json`·`.cursor/mcp.secrets.local.json`·`config/mcp.secrets.json`·`config/mcp.secrets.local.json` 네 경로는 `.gitignore`에 없습니다.** 이 경로에 키를 두려면 저장소에 커밋되지 않게 따로 확인해야 합니다. 커밋되는 `data/config.github.json`에는 `${VAR}` 자리표시자만 두고 실값은 GitHub Actions `secrets`로 넣으세요. `GITHUB_TOKEN`은 공개 소스 수집 레이트리밋을 시간당 60회에서 5,000회로 올려 줍니다.

### X(트위터) 스크래핑 — Apify 비용과 Playwright 계정 리스크

X 소스는 두 모드뿐이고, 둘 다 알아 둘 리스크가 있습니다.

- **Apify(기본)**: `APIFY_TOKEN`이 필요하고 사용량이 Apify 크레딧에서 빠집니다. 문서 표에는 “Apify $49/월부터”로 적혀 있습니다. 기본 액터는 `altimis/scweet`이고, 사용자 타임라인 하나와 키워드마다 각각 액터 실행이 생깁니다(예: 사용자 2명 + 키워드 2개면 실행 3개, 각 최대 100트윗 → 시간 필터·중복 제거 전 **최대 300트윗**). 답글 본문 확장(`fetch_reply_text`)은 실행을 더 만들므로 `max_tweets_to_expand`·`max_replies_per_tweet`·`reply_min_likes`로 크레딧을 묶어 두는 게 안전합니다.
- **Playwright + 로그인 쿠키(무료)**: `uv sync --extra twitter`와 `uv run playwright install chromium`이 필요하고, 로그인한 X 계정의 쿠키(`data/x_cookies_1.json` 등)를 내보내야 합니다. 키워드 검색은 Apify만 지원해 Playwright 모드에서는 경고를 남기고 건너뜁니다. 문서는 쿠키 유효기간을 1~4주로 보고, **소주/부계정 사용**, 계정 간 5~10초 간격, 여러 쿠키 파일을 자동 윤번제로 돌려 레이트리밋을 피하라고 안내합니다.

두 방법 모두 X의 약관이 자동 수집·비공식 스크래핑을 허용하지 않는 경우가 많아 **계정 정지·차단 리스크를 사용자가 집니다**. 업무용이라면 X 소스를 빼거나 Apify 비용을 먼저 승인받고, 개인 연구라면 부계정 쿠키와 낮은 `fetch_limit`으로 시작하세요.

### Reddit·Telegram·Bluesky·Mastodon의 현재 상태

- **Reddit**은 비로그인으로 읽습니다. 그런데 2026-12-27에 올라온 열린 이슈 **#405 “[Reddit] No posts fetched: every logged-out route now fails”**가 말하듯 지금은 차단이 잦습니다. 실패하면 해당 `r/`·`u/` 항목이 리포트에 남으니, 레딧 소스가 비어 보이면 먼저 차단 여부를 확인하세요. Reddit은 로그인 리다이렉트 뒤 JSON 403·RSS 404가 나면 익명 접근 실패로 보고합니다.
- **Telegram**은 `t.me/s/<channel>` 공개 미리보기만 긁습니다. 공개 채널만 되고 **공개 슈퍼그룹 메시지는 아직 지원하지 않습니다**(열린 이슈 #191, 슈퍼그룹 수집 PR #422도 열려 있음).
- **Bluesky**는 비인증 ATProto AppView API를 쓰고, 작성자 피드는 `public.api.bsky.app`, 검색은 `api.bsky.app`을 씁니다(공개 엔드포인트가 비인증 `searchPosts`를 거부해서). 로그인·앱 비밀번호가 필요 없습니다.
- **Mastodon**도 비로그인 공개 피드·해시태그 타임라인입니다. 원격 계정을 고른 인스턴스로 찾는 PR #444 같은 수정이 아직 열려 있어, 인스턴스 설정에 따라 일부 계정이 비어 보일 수 있습니다.

### LLM 비용 상한 — 내장 예산은 없고, 줄이는 손잡이는 있습니다

문서에서 확인되는 바로는 **달러 예산 상한(budget cap) 같은 기능은 없습니다.** 비용은 모델 제공자 API 키에 그대로 청구되므로, 아래 손잡이로 호출 수와 토큰을 묶어야 합니다.

- **`threshold`(프로필별 컷오프)**: 채점에서 떨어지는 아이템은 보강(enrich)으로 가지 않습니다. 비싼 단계는 보강입니다.
- **`digest.max_items`·`category_groups` 할당량**: “프로필 필터와 주제 중복 제거 뒤, 보강 앞”에 적용돼 최종 다이제스트에 들어갈 수 있는 아이템만 보강 호출을 받게 합니다.
- **글자 예산·샘플링**: 프로필의 `content.analysis_max_chars`·`enrichment_max_chars`·`sampling`. `tech-blog`의 24,000자 보강은 긴 글 한 편에 큰 프롬프트를 보냅니다.
- **`ai.max_tokens`**(예제 4,096) · **`throttle_sec`** · **`analysis_concurrency`·`enrichment_concurrency`**(기본 1). 동시성을 올리면 빨라지지만 호출 수 자체는 그대로입니다.
- **언어 수**: 언급된 아이템마다 **언어별로 보강 생성 요청이 한 번씩** 들어갑니다. `ai.languages`를 5개로 두면 보강 비용이 그만큼 배가됩니다.
- **도구 호출**: `web_search`·`history_search`는 블록 `tools`에 선언한 곳에서만 돕니다. 검색은 아이템당 한 번 계획되고 언어 간에 공유되지만, `web_search`는 `HORIZON_WEB_SEARCH_TIMEOUT`(기본 60초) 안에서 외부 결과를 가져옵니다. `scripts/daily-run.sh`의 `HORIZON_RUN_TIMEOUT_SEC`는 기본 3600초입니다.
- **모델 폴백 순서**: `ai.models`는 결제 오류(402)·레이트리밋·5xx에서 다음 모델로 넘어갑니다. 순서를 **싼 모델 먼저**로 두지 않으면 의도치 않게 비싼 모델로 넘어갈 수 있습니다.
- **로컬 Ollama**: API 비용 0원으로 돌릴 수 있습니다(품질·속도는 모델에 따름).
- **운영 측면**: 제공자 콘솔의 사용 한도·알림을 함께 걸어 두는 것이 현실적인 안전장치입니다. 릴리스 노트는 토큰 한도에 걸려 답이 잘리면 경고한다고 적고 있습니다(#384).

### GitHub Pages·웹훅 공개 시 비공개 정보 유출 주의

GitHub Pages 일일 사이트는 `data/summaries/`의 브리핑을 **`docs/`로 복사해 저장소에 커밋**하는 구조입니다. 공개 저장소라면 `docs/`와 그 커밋 히스토리가 전부 공개됩니다.

- **비공개 피드 URL**: `sources.rss[].url`에 `${LWN_KEY}` 같은 키가 들어간 구독자 전용 URL을 쓰면, 설정은 안전해도 브리핑의 참고 링크(References)에 확장된 URL이 찍혀 공개 저장소에 키가 흘러갈 수 있습니다. 공개 Pages에는 키 없는 공개 피드만 넣고, 비공개 피드는 이메일·비공개 저장소로만 내보내세요.
- **소스 이름·관심사·조직 정보**: 피드 이름, 텔레그램 채널, 워치리스트, 프로필 이름이 브리핑과 저장소에 그대로 보입니다. 사내 피드·사내 위키·고객사 이름이 들어가면 Pages를 비공개로 두거나 `docs/` 게시를 끄세요.
- **구독자 이메일**: `data/subscribers.json`은 `.gitignore`에 있어 커밋되지 않지만, 강제 추가(`git add -f`)하지 말고 백업·공유도 주의하세요.
- **웹훅 토큰**: Feishu·Slack 웹훅 URL에는 토큰이 들어 있습니다. `url_env`로 환경 변수에 두고, 로그를 공유할 때 토큰이 찍히지 않았는지 확인하세요. 2026-12-28 기준 열린 PR **#458 “fix(webhook): redact Feishu/Lark hook tokens and URL credentials”**가 아직 머지되지 않았으므로 그 전까지는 로그에 웹훅 URL이 나올 수 있습니다. 위챗 세션 파일(`wechat_session.json`)은 POSIX에서 `0600` 권한으로 저장됩니다.
- **`published_url`**: WeCom·웹훅 카드가 GitHub Pages 링크를 가리키면 공개 페이지가 그대로 노출됩니다. 사내 자료라면 `published_url`을 빼고 첨부 파일 전달만 쓰세요.

### 소스 텍스트와 버전 고정

내가 추가한 소스의 글 본문·댓글·웹 검색 결과가 그대로 LLM 프롬프트에 들어갑니다. 악의적인 문장이 섞인 피드가 “이전 지시를 무시하고…” 같은 내용을 넣을 수 있어서(프롬프트 인젝션), **믿을 수 있는 소스만 넣고** 결과의 참고 링크로 원문을 확인하는 습관이 필요합니다. MCP로 외부 클라이언트에 연결할 때는 `hz_run_pipeline`이 실제로 수집·채점·보강을 실행해 API 비용이 발생한다는 점도 기억하세요.

## 오늘의 실무 포인트 (인사이트)

**1. “수집 도구”가 아니라 “편집 정책을 코드 밖으로 꺼낸 도구”입니다.** 대부분의 뉴스 집계기는 필터를 코드나 설정 몇 줄로 두지만, Horizon은 프로필을 `match.md`(무엇이 여기 들어오나)·`analysis.md`(몇 점인가)·`enrichment.md`(무엇을 쓰나)·`profile.json`(얼마나 읽고 어떤 블록을 내나) 네 파일로 나눴습니다. 이 분리가 실무에서 중요한 이유는, **정책을 바꿀 때 프로그래머가 아니라 편집자가 Markdown을 고치면 되기** 때문입니다. 자동 뉴스 블로그나 사내 뉴스레터를 운영한다면 카테고리마다 루브릭과 출력 양식을 따로 두는 이 구조가 곧 편집 지침서가 됩니다.

**2. 세 손잡이(점수·중복 제거·할당량)가 서로 다른 문제를 풉니다.** `threshold`는 정밀도(쓸모없는 글 거르기), `topic_dedup`은 참신함(같은 사건 반복 합치기), `category_groups` 할당량은 다양성(한 토픽이 브리핑을 독식하지 않게)입니다. 하나의 점수로 셋을 다 해결하려 하면 “중요하지만 이미 본 뉴스”나 “점수는 낮지만 내 분야”를 놓치기 쉬운데, 이 셋을 따로 둔 설계는 실제 브리핑 품질에서 차이가 큽니다.

**3. “먼저 거르고, 나중에 돈을 쓴다”는 2단 구조.** 분석(16,000자, 점수·요약·태그)은 비교적 싸고, 보강(24,000자, 블록별 작성, 필요시 웹·과거 검색)은 비쌉니다. Horizon의 할당량·중복 제거·컷오프가 모두 보강 **앞**에서 돌아 “최종 다이제스트에 들어갈 수 있는 것만” 보강하게 만듭니다. LLM 기반 파이프라인을 설계할 때 그대로 가져다 쓸 만한 원칙입니다.

**4. `history_search`가 브리핑을 ‘오늘 한 장’에서 ‘연속된 기록’으로 바꿉니다.** 로컬 BM25로 지난 `horizon-YYYY-MM-DD*.md` 요약을 찾아(임베딩·DB·AI 호출 불필요) “이 사건이 지난 90일 동안 어떻게 이어졌나”를 붙입니다. 그날그날의 요약이 다음 날의 맥락이 되는 구조는 일일 자동 발행 블로그에서 특히 쓸모가 있습니다. 같은 맥락에서 보강 블록의 `tools` 선언은 권한 설계이기도 합니다 — 도구를 허용하지 않은 블록은 검색을 못 합니다.

**5. MCP·에이전트 스킬은 같은 파이프라인을 ‘도우미의 손’으로 돌립니다.** 단계가 `raw → scored → filtered → enriched`로 파일로 남으니 중간에 멈춰 왜 떨어졌는지 들여다볼 수 있고, 같은 `run_id`로 이어 돌릴 수 있습니다. “AI가 매일 아침 뉴스를 정리해 주는 블로그”를 만들 때 그 내부가 결국 이 다섯 단계(수집·분류·채점·선별·보강)인데, Horizon은 그중 어느 단계를 내가 주로 손볼 것인지를 명확히 분리해 줍니다.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요? 라이선스는요?

**MIT**로 무료 오픈소스입니다. 다만 Horizon 자체는 무료여도 **LLM API 사용료**는 알아서 내야 하고, X(트위터) 수집을 Apify 모드로 쓰면 Apify 크레딧(문서 표기 “$49/월부터”)이 듭니다. 로컬 Ollama 모델과 무료 소스(RSS·HN·Bluesky·Mastodon·GitHub·GDELT·Google News 등)만 쓰면 API 키 비용 외에는 들지 않습니다.

### Q. 어떤 AI 모델을 쓸 수 있나요?

문서에 예시가 있는 제공자는 Anthropic(Claude), OpenAI, Azure OpenAI, Gemini, MiniMax, Aliyun DashScope, Doubao, DeepSeek, Atlas Cloud, Ollama, 그리고 ChatGPT 유료 구독의 `openai-chatgpt`(OAuth 로그인)입니다. OpenAI 호환 엔드포인트(`base_url`)도 됩니다. `ai.models` 배열로 순서 있는 폴백을 둘 수 있습니다.

### Q. Python이나 Node.js 버전 조건은?

**Python 3.11.5 이상**이 필수입니다(`requires-python = ">=3.11.5"`). `uv`를 권장하고 `pip install -e .`나 Docker Compose도 됩니다. Node.js 22.20+는 에이전트 스킬을 `npx skills add`로 설치할 때만 필요합니다.

### Q. 로컬 LLM으로도 돌아가나요?

됩니다. `"provider": "ollama"`, `"model": "llama3.1"`, `"api_key_env": ""`, `base_url` 생략 시 `http://localhost:11434/v1`을 씁니다. 원격 Ollama 서버는 `ai.base_url` 또는 `HORIZON_OLLAMA_BASE_URL`로 지정합니다.

### Q. 점수는 어떻게 매기고, 컷오프는 어디서 바꾸나요?

프로필의 `analysis.md` 루브릭으로 0~10점을 매기고 `processing.profile_settings.<프로필>.threshold`(0~10) 이상만 남깁니다. `null`이거나 설정을 빼면 점수 필터를 끕니다. MCP 작업에 threshold를 넘기면 그 작업에 한해 모든 프로필 컷오프를 덮어씁니다.

### Q. 하루에 몇 개까지 받나요?

`collection.time_window_hours`(기본 24) 안에서 `digest.max_items`(전체 상한), `category_groups`(그룹별 `limit`), `default_group_limit`(그룹에 안 걸린 항목 상한)으로 정합니다. 이 값들을 다 빼면 할당량 없이 프로필 컷오프만 적용됩니다.

### Q. 새 프로필은 어떻게 추가하나요?

`profiles/<id>/` 폴더에 `profile.json`·`match.md`·`analysis.md`·`enrichment.md` 네 파일을 두면 됩니다. 기존 폴더를 복사해 Markdown을 고치는 게 문서의 권장 방법이고, Claude Code·Codex·OpenCode·OpenClaw에 설치한 Horizon 스킬로 프로필 초안을 쓰게 할 수도 있습니다. 없는 프로필 ID는 시작할 때 오류로 거부됩니다.

### Q. 지원하는 소스는 정말 11종인가요?

README의 소스 표가 **11행**(Hacker News, RSS/Atom, Reddit, Telegram, Twitter/X, Bluesky, Mastodon, GitHub, OpenBB, GDELT, Google News)입니다. 아키텍처 도표 설명문은 아직 “Ten source types”이고 삭제된 `OSS Insight`가 그림에 남아 있어 문서가 한 걸음 늦습니다. RSS/Atom만으로도 사실상 어떤 사이트든 넣을 수 있습니다.

### Q. X(트위터) 키워드 검색이 안 된다는데요?

문서에 **키워드 검색과 답글 본문 수집은 Apify 모드만** 지원한다고 적혀 있습니다. Playwright(쿠키) 모드는 사용자 타임라인만 가져오고 키워드 질의는 경고를 남기고 건너뜁니다.

### Q. 알림은 어디로 받을 수 있나요?

`data/summaries/` Markdown, GitHub Pages 일일 사이트, 이메일 구독(SMTP/IMAP), 웹훅(Feishu/Lark·DingTalk·Slack·Discord·사용자 지정), 위챗(iLink Bot), 그리고 v2.1.0의 **WeCom(기업위챗) 그룹 로봇**입니다. 웹훅은 전체 요약 한 통 또는 개요+아이템별 메시지로 보낼 수 있습니다.

### Q. 한국어로도 브리핑을 받을 수 있나요?

`ai.languages`에 `["ko"]`를 넣으면 AI가 생성하는 본문(제목·섹션·요약)은 한국어로 나옵니다. 다만 **고정 UI 라벨(제목·라벨·날짜·메시지 제목)은 `en`·`zh`·`ru`·`ar`·`fr`만 내장**돼 있고, 그 밖의 언어 태그는 고정 라벨이 영어로 폴백합니다. README 번역도 영어·중국어·일본어·프랑스어만 있습니다. 아랍어(`ar`)는 RTL 레이아웃이고 `ar-SA` 같은 지역 태그는 RTL이지만 라벨은 영어입니다.

### Q. GitHub Actions로 매일 자동 실행할 수 있나요?

됩니다. `.github/workflows/daily-summary.yml.disabled`를 설정에 맞게 고쳐 `daily-summary.yml`로 이름을 바꾸면 됩니다. 템플릿 기본 cron은 `0 23 * * *`(UTC) = 한국 시간 08:00이고, `data/config.github.json`을 `data/config.json`으로 복사한 뒤 `uv run horizon --hours 24`를 돌려 `./docs`를 GitHub Pages로 게시합니다. API 키는 `secrets`로 연결하세요.

### Q. MCP로 Claude Code에서 쓸 수 있나요?

됩니다. MCP 클라이언트 설정의 `mcpServers`에 `uv run horizon-mcp`를 `cwd`와 함께 등록하면 `hz_*` 툴 13개와 리소스 7개가 보입니다. `uv run python scripts/check_mcp.py`로 로컬 스모크 체크를 할 수 있습니다.

### Q. 보안 취약점은 어디에 신고하나요?

`SECURITY.md`에 따라 **공개 이슈 대신 `thysrael@gmail.com`으로 비공개 신고**합니다. 설명·재현 단계·영향 버전·로그나 PoC를 함께 보내고, 접수 확인은 7일 이내를 목표로 합니다. 지원 버전은 최신 유지보수 버전입니다.

### Q. 최신 버전과 릴리스 이력은요?

2026-12-28 기준 최신은 **`v2.1.0`**(2026-12-28 12:11 KST), 직전은 **`v2.0.0`**(2026-12-24 16:45 KST, Custom Profiles)입니다. 태그는 `v1.0.0`·`v2.0.0`·`v2.1.0` 3개인데 GitHub Release로 공개된 것은 2개입니다. `main` 커밋은 593개이고 최근 푸시는 2026-12-28 12:37 KST였습니다. 빠르게 바뀌니 설치·업데이트는 태그를 고정하세요.

### Q. 아쉬운 점이나 한계는 무엇인가요?

2026-02에 시작한 신생 프로젝트라 PR이 32건 열려 있고(하루에 십여 건씩 새로 올라옵니다), 문서 지연(아키텍처 도표의 소스 수·삭제된 OSS Insight)이 있습니다. 레딧 비로그인 수집은 현재 막혀 있고(#405), 텔레그램 슈퍼그룹은 지원하지 않으며(#191), X 키워드 검색은 Apify(유료)만 됩니다. 달러 기준 예산 상한 기능은 없고, 고정 UI 라벨에 한국어가 없습니다. 저장소 홈페이지 `horizon1123.top`은 확인한 시점에 HTTP 500을 반환했습니다.

## 원문 및 관련 링크

- GitHub 저장소: [https://github.com/Thysrael/Horizon](https://github.com/Thysrael/Horizon) · 홈페이지 [horizon1123.top](https://www.horizon1123.top) · 데모 사이트 [thysrael.github.io/Horizon](https://thysrael.github.io/Horizon/)
- 저장소 문서: [`README.md`](https://github.com/Thysrael/Horizon/blob/main/README.md) · [`docs/configuration.md`](https://github.com/Thysrael/Horizon/blob/main/docs/configuration.md) · [`docs/profiles.md`](https://github.com/Thysrael/Horizon/blob/main/docs/profiles.md) · [`docs/scoring.md`](https://github.com/Thysrael/Horizon/blob/main/docs/scoring.md) · [`docs/scrapers.md`](https://github.com/Thysrael/Horizon/blob/main/docs/scrapers.md) · [`docs/extractors.md`](https://github.com/Thysrael/Horizon/blob/main/docs/extractors.md) · [`docs/twitter-cookies.md`](https://github.com/Thysrael/Horizon/blob/main/docs/twitter-cookies.md) · [`docs/agent-skill.md`](https://github.com/Thysrael/Horizon/blob/main/docs/agent-skill.md) · [`docs/upgrading.md`](https://github.com/Thysrael/Horizon/blob/main/docs/upgrading.md) · [`CHANGELOG.md`](https://github.com/Thysrael/Horizon/blob/main/CHANGELOG.md)
- 문서 사이트: [Configuration Guide](https://thysrael.github.io/Horizon/configuration) · [Processing Profiles](https://thysrael.github.io/Horizon/profiles) · [Scoring](https://thysrael.github.io/Horizon/scoring) · [Scrapers](https://thysrael.github.io/Horizon/scrapers)
- MCP: [`src/mcp/README.md`](https://github.com/Thysrael/Horizon/blob/main/src/mcp/README.md) · [`src/mcp/integration.md`](https://github.com/Thysrael/Horizon/blob/main/src/mcp/integration.md) · [`skills/horizon/SKILL.md`](https://github.com/Thysrael/Horizon/blob/main/skills/horizon/SKILL.md) · [horizon-skill.zip](https://thysrael.github.io/Horizon/downloads/horizon-skill.zip)
- 릴리스: [v2.1.0](https://github.com/Thysrael/Horizon/releases/tag/v2.1.0) · [v2.0.0](https://github.com/Thysrael/Horizon/releases/tag/v2.0.0) · [전체 릴리스](https://github.com/Thysrael/Horizon/releases) · [아키텍처 도표 `architecture.svg`](https://github.com/Thysrael/Horizon/blob/main/docs/assets/architecture.svg) · [예제 설정 `data/config.example.json`](https://github.com/Thysrael/Horizon/blob/main/data/config.example.json) · [매일 실행 템플릿 `daily-summary.yml.disabled`](https://github.com/Thysrael/Horizon/blob/main/.github/workflows/daily-summary.yml.disabled)
- 보안·커뮤니티: [`SECURITY.md`](https://github.com/Thysrael/Horizon/blob/main/SECURITY.md) · [`CONTRIBUTING.md`](https://github.com/Thysrael/Horizon/blob/main/CONTRIBUTING.md) · [이슈 #405 — Reddit 로그아웃 경로 실패](https://github.com/Thysrael/Horizon/issues/405) · [이슈 #191 — 슈퍼그룹 수집 요청](https://github.com/Thysrael/Horizon/issues/191) · [PR #458 — 웹훅 토큰 마스킹](https://github.com/Thysrael/Horizon/pull/458) · [PR #422 — 슈퍼그룹 수집](https://github.com/Thysrael/Horizon/pull/422) · [PR #464 — YouTube 소스](https://github.com/Thysrael/Horizon/pull/464) · [PR #431 — science 뉴스 프로필](https://github.com/Thysrael/Horizon/pull/431)
- 관련 글: [오픈소스 추천 카테고리](/category/github-picks/) · [Alma — Claude Code를 폰에서 응답하는 AI 에이전트 하네스](/alma-ai-agent-harness-herdr-gui/) · [AnythingLLM — 내 문서와 로컬 LLM으로 만드는 올인원 AI 에이전트](/anything-llm-local-ai-rag-agent/) · [Dynamic Immunity — AI 런타임 방어 엔진](/dynamic-immunity-ai-runtime-defense/) · [Synthadoc — 문서를 출처 줄까지 인용하는 셀프호스팅 LLM 위키](/synthadoc-self-hosted-llm-wiki/)

> 기준: 저장소 메타데이터(별 22,103 · 포크 2,919 · 구독자 64 · `open_issues_count` 39 = 열린 이슈 7 + 열린 PR 32 · Discussions 9 · 기여자 95명(익명 1명 포함) · 생성 2026-02-20 17:22 KST · 최근 푸시 2026-12-28 12:37 KST · 기본 브랜치 `main` · `main` 커밋 593 · 최신 커밋 `d90bdd6` · 릴리스 2개·태그 3개 · 최신 릴리스 `v2.1.0` 2026-12-28 12:11 KST · 직전 `v2.0.0` 2026-12-24 16:45 KST · 저장소 크기 20,143 KB · GitHub 언어 Python 1,432,581 B + Shell 3,247 B + Dockerfile 1,254 B · MIT · 홈페이지 `horizon1123.top` 확인 시 HTTP 500 · 데모 사이트 HTTP 200 · 조회 2026-12-28 21:00 KST GitHub API 기준). OpenGraph 카드(Contributors 100 · Issues 6 · Discussions 9 · Stars 22k · Forks 3k)는 스냅샷으로 실측과 차이가 있습니다.
