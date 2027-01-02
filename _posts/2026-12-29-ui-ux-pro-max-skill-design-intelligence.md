---
layout: post
title: "[오픈소스 추천] nextlevelbuilder/ui-ux-pro-max-skill — 스타일 80·팔레트 194·UX 가이드 141개를 로컬 CSV에서 검색하는 UI/UX 디자인 인텔리전스 AI 스킬 (★ 175,384 · MIT · v2.15.0)"
description: "AI 코딩 에이전트에 UI/UX 디자인 인텔리전스를 심는 로컬 CSV 스킬. 스타일 80·팔레트 194·폰트 74·UX 가이드 141·스택 23종 검색 구조와 설치법, v2.15.0과 main의 차이, 보안 주의점을 정리합니다."
date: 2026-12-29 21:16:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "UIUXProMax", "디자인시스템", "ClaudeCode", "AgentSkills", "프론트엔드"]
image:
  path: /images/ui-ux-pro-max-og.png
  alt: "nextlevelbuilder/ui-ux-pro-max-skill GitHub OpenGraph 카드 — An AI skill that provides design intelligence for building professional UI/UX across multiple platforms. — Contributors 170 · Issues 70 · Stars 175k · Forks 18k"
permalink: /ui-ux-pro-max-skill-design-intelligence/
---

AI 코딩 에이전트에게 “랜딩 페이지 만들어 줘”라고만 하면 결과는 늘 비슷합니다. 같은 Inter 글꼴, 같은 보라색 그라데이션, 같은 둥근 카드, 같은 ‘무난한 기본값’입니다. 에이전트가 **좋은 UI/UX가 구체적으로 어떤 스타일·색·글꼴·규칙인지** 모르는 채로 코드부터 쓰기 때문입니다. [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)(UI UX Pro Max)은 이 간극을 메우는 **UI/UX 디자인 인텔리전스 AI 스킬**입니다.

저장소 한 줄 소개는 **“An AI skill that provides design intelligence for building professional UI/UX across multiple platforms.”** — 여러 플랫폼에서 전문적인 UI/UX를 만들도록 디자인 인텔리전스를 제공하는 AI 스킬이라는 뜻입니다. `skill.json`은 스스로를 **“80 UI styles, 194 color palettes, 74 font pairings, 141 UX guidelines, and 25 chart types across 23 tech stacks”**라고 요약합니다. 저장소는 **2025-11-30 20:36 KST**에 열렸고, 이 글을 쓰는 **2026-12-29 21:24 KST** 기준 별 **175,384**개 · 포크 **18,163**개, 주 언어는 **Python**(82.2%)입니다. 최신 릴리스는 **2026-08-14 02:10 KST**(UTC 08-13 17:10)에 나온 **`v2.15.0`**이지만, `main`은 그 뒤로 **208커밋** 더 앞서 있습니다.

핵심은 화려한 프롬프트가 아닙니다. **스타일·팔레트·폰트 페어링·UX 가이드라인·스택별 규칙을 CSV 데이터베이스로 넣어 두고, 에이전트가 필요할 때 Python 검색 스크립트로 골라 쓰게 하는 구조**입니다. API 키도, 네트워크 호출도, 별도 설치 패키지도 없는 표준 라이브러리 검색기(`search.py`)가 그 중심에 있습니다.

> **이미지 안내**: 맨 위 대표 이미지는 저장소의 GitHub OpenGraph 카드(`1200×600`)를 Chirpy 대표 박스 비율(40:21)에 맞춰 위아래에 흰 여백 15px씩을 넣어 `1200×630`으로 만든 것입니다. 카드에는 `nextlevelbuilder/ui-ux-pro-max-skill`, 저장소 설명 문장, NextLevelBuilder 로고, 그리고 `170 Contributors · 70 Issues · 175k Stars · 18k Forks`가 찍혀 있습니다. 이 숫자는 카드가 만들어질 당시의 스냅샷이라 아래 표의 API 실측(★ 175,384 · 포크 18,163 · 열린 이슈 70 + 열린 PR 174 · 기여자 REST API 161개)과 차이가 있습니다. 차이가 나는 부분은 아래 ‘숫자 이야기’에서 풀어 두었습니다.

## 3줄 핵심 요약

- **디자인 판단을 ‘검색 가능한 로컬 카탈로그’로 바꿨다**: `main` 기준(2026-12-21 검증) 스타일 **89개**(검색 대상 80 = 활성 51 + 보충 29, 폐기 9), 제품 유형·컬러 팔레트·추론 프로필 각 **194개**, 폰트 페어링 **74개**, UX 가이드라인 **141개**, 큐레이션 아이콘 **105개**, GSAP 모션 프리셋 **20개**, 차트 유형 **25개**, 랜딩 패턴 **34개**, 기술 스택 **23개**(스택별 가이드라인 **1,355개**), 승인 Google Fonts **1,934개**, 업스트림 Phosphor 아이콘 매니페스트 **1,512개**. 검색 스크립트는 Python 표준 라이브러리만 쓰고 설치·네트워크 호출이 없습니다. ★ **175,384** · 포크 **18,163** · 열린 이슈 **70** + 열린 PR **174** · **MIT** · 최신 릴리스 **`v2.15.0`** · Python 82.2%.
- **명령 하나로 디자인 시스템을 뽑는다**: `--design-system`은 제품 유형(194) · 스타일(80) · 팔레트(194) · 랜딩 패턴(34) · 폰트 페어링(74)을 한 번에 검색하고 194개 추론 규칙을 적용해 **패턴·스타일·색상·타이포·효과·피해야 할 것(안티패턴)·납품 전 체크리스트**까지 출력합니다. `--persist`로 `MASTER.md`와 페이지별 오버라이드 파일을 남겨 세션을 넘어 같은 디자인을 유지하고, `--tokens dtcg`·`--tokens css`로 디자인 토큰을, `--preview`로 미리보기 HTML을, `--variance`·`--motion`·`--density` 다이얼로 결과의 톤을 조절합니다.
- **설치와 버전 간극, 부가 스킬의 외부 API를 먼저 확인하자**: `npx ui-ux-pro-max-cli init --ai claude`는 오케스트레이터 `ui-ux-pro-max`와 함께 **claudekit 작가의 부가 스킬 6개**(banner-design·brand·design·design-system·slides·ui-styling)를 같이 설치합니다. npm 최신은 `2.15.0`(2026-08-14)인데 `main`은 그보다 208커밋 앞서 데이터가 더 새롭고(스타일 80·UX 141·스택 23 vs 릴리스 노트 79·119·22), 부가 스킬의 로고·아이콘·CIP 이미지 생성 스크립트는 `GEMINI_API_KEY` 같은 **본인 외부 API 키**로 유료 이미지 API를 호출합니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) · 기본 브랜치 `main` · **2025-11-30 20:36 KST** 생성 · 저장소 크기 **9,370 KB** · 파일 **824개**(작업 트리 기준, 클론 시 약 23.9 MB) · GitHub 주제 19개(`ai-skills`, `claude-code`, `codex`, `cursor-ai`, `copilot`, `windsurf-ai`, `kiro`, `antigravity`, `qoder`, `trae`, `ui-design`, `uikit`, `html5`, `react`, `tailwindcss`, `mobile-ui`, `landing-page`, `command-line`, `claude`) · Discussions 없음 · 홈페이지 [https://www.uupm.cc/](https://www.uupm.cc/) |
| 별 · 포크 · 이슈 | ★ **175,384** · 포크 **18,163** · 구독자 **644** · `open_issues_count` **244** = **열린 이슈 70 + 열린 PR 174** · 이슈 누적 261개(열린 70 + 닫힌 191) · PR 누적 609개(열린 174 + 닫힌 435) · 기여자 REST API(`anon=1`): **161명**(이름 있는 계정 158 + 익명 3), 상위 `viettranx` 55커밋 · `mrgoonie` 48커밋 · `clark-cant` 17커밋 — 2026-12-29 21:24 KST GitHub API 조회 기준 |
| 릴리스 · 커밋 | 최신 **`v2.15.0`**(2026-08-14 02:10 KST, UTC 08-13 17:10) · 직전 `v2.14.2`(2026-08-12 18:35 KST) · `v2.14.1`·`v2.14.0`(2026-08-06) · 가장 오래된 `v1.0.0`(2025-12-02 21:11 KST) · 릴리스 **41개**·태그 **49개**·브랜치 **17개** · `main` 누적 커밋 **422개** · 최신 커밋 `c5bf3c9`(2026-12-29 13:06 KST, “docs(stack): correct stale tech stack count in STACK.md (#882)”) · **v2.15.0 이후 `main` 208커밋 앞**(449개 파일, +47,908 / −3,835) · 2026년 12월에만 90커밋 |
| 언어 · 라이선스 | **Python 2,291,498 B(82.2%)** · TypeScript 234,358 B(8.4%) · JavaScript 159,748 B(5.7%) · HTML 93,308 B(3.3%) · Shell 9,787 B(0.4%) · CSS 414 B · **MIT**(Copyright 2024 Next Level Builder) |
| 요구 사양 | [Node.js](https://nodejs.org/) 18+·npm(CLI 설치용, 의존성 `chalk`·`commander`·`ora`·`prompts`) · [Python](https://www.python.org/) 3.x(검색 스크립트, 표준 라이브러리만 사용·네트워크 호출 없음) · 설치 대상 **26개** AI 코딩 도구 · Windows·macOS·Linux |
| 데이터 카탈로그 (`main`, 2026-12-21 검증) | 스타일 **89**(검색 80 = 활성 51 + 보충 29, 폐기 9) · 제품 유형 **194** · 컬러 팔레트 **194** · 추론 프로필 **194** · 폰트 페어링 **74** · 승인 Google Fonts **1,934**(제외 8) · 큐레이션 아이콘 **105** · 업스트림 Phosphor 아이콘 **1,512** · UX 가이드라인 **141** · 모션 프리셋 **20** · 차트 유형 **25** · 랜딩 패턴 **34** · 스택 **23**(스택별 가이드라인 **1,355**) |
| npm 배포 | 패키지 `ui-ux-pro-max-cli` **2.15.0**(2026-08-14 02:10 KST 게시, 버전 17개, 2026-06-26 첫 배포) · 주간 다운로드 **23,504회**(2026-12-22~28) · 월간 **93,758회**(2026-11-29~12-28) · 설치 명령 `uipro` · 구 패키지 `uipro-cli`는 더 이상 쓰지 말라고 README가 경고 |
| 구성 | 오케스트레이터 스킬 `ui-ux-pro-max` + 부가 스킬 6개(`banner-design`, `brand`, `design`, `design-system`, `slides`, `ui-styling`, SKILL.md 저자 `claudekit`) · `.claude/skills` 기준 **295개 파일·약 10.5 MB**(그중 `ui-styling` 5.7 MB·97파일, `ui-ux-pro-max` 4.1 MB·93파일) |
| 만든 곳 | **NextLevelBuilder**(`skill.json` 작성자, 홈페이지 [uupm.cc](https://www.uupm.cc/)) · README에 자매 프로젝트 NextLevelBuilder.io·GoClaw.sh·AgentKit.best·TOSE.sh·ClaudeKit.cc와 PayPal 후원 링크 · 보안 신고는 [GitHub 비공개 취약점 신고](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/security/advisories/new) |

> **숫자 이야기**: 공식 OpenGraph 카드에는 **Contributors 170 · Issues 70 · Stars 175k · Forks 18k**가 찍혀 있습니다. 2026-12-29 21:24 KST API 실측과 맞는 값은 **Issues 70**(열린 이슈 70건과 정확히 일치, `open_issues_count` 244는 여기에 열린 PR 174건을 더한 값) · **Stars 175k**(175,384) · **Forks 18k**(18,163)입니다. **Contributors 170**만 REST API 집계(161명: 이름 있는 계정 158 + 익명 3)보다 9명 많습니다. 최근 커밋 100개 메시지에 `Co-authored-by` 트레일러가 23줄(그중 AI 모델 명의 10줄) 붙어 있는 것을 보면, GitHub 화면·카드가 세는 수는 공동 작성자(co-author)나 연결 계정까지 포함하는 자체 집계로 보입니다(이 해석은 관찰에 근거한 추정입니다).
>
> **릴리스와 `main`의 차이도 숫자로 드러납니다.** 최신 릴리스 `v2.15.0`(2026-08-14)의 릴리스 노트와 npm `2.15.0` 패키지에 든 데이터는 **스타일 79개 검색(활성 50 + 보충 29, 폐기 9) · 제품 유형 192 · UX 가이드라인 119 · 모션 프리셋 17 · 스택 22 · 스택별 가이드라인 1,260**인데, `main`(2026-12-21 검증)은 **스타일 80개 검색(활성 51 + 보충 29) · 제품 유형 194 · UX 가이드라인 141 · 모션 프리셋 20 · 스택 23 · 스택별 가이드라인 1,355**입니다. v2.15.0 이후 4개월 반 동안 208커밋이 쌓였지만 새 릴리스는 나오지 않았고, 이 글에서 인용한 카탈로그 수치는 `main` 기준입니다. 또 `main`의 README 기능 목록과 SKILL.md 스택 목록은 아직 “22 Tech Stacks”라고 적혀 있지만, 실제 `stacks/` 폴더에는 PySide6/Qt(`pyside6-qss.csv`)가 더해져 **23개**이고 검색 엔진도 23개를 모두 인식합니다(저장소 최신 커밋 #882는 `stack/docs/STACK.md`의 낡은 스택 수를 바로잡은 것입니다).

## 프로젝트 소개: “디자인 규칙을 CSV로 넣어 두고, 에이전트가 검색해서 쓴다”

### 누가, 왜 만들었나

UI UX Pro Max는 NextLevelBuilder(README에 자매 프로젝트로 소개된 [NextLevelBuilder.io](https://nextlevelbuilder.io) 등)가 만든 AI 코딩 에이전트용 스킬입니다. `skill.json`의 설명은 이렇습니다. **“AI-powered design intelligence with 80 UI styles, 194 color palettes, 74 font pairings, 141 UX guidelines, and 25 chart types across 23 tech stacks.”** 개인 개발자·취미 개발자·일반 프로젝트를 위한 **기본(Basic) 버전이 이 저장소**이고, README는 브랜드 아이덴티티·로고·CIP·배너·슬라이드·아이코노그래피까지 확장한 유료 **프리미엄(Premium)** 버전을 [uupm.cc](https://www.uupm.cc/)에서 따로 안내합니다.

저장소는 2025년 11월 말에 열렸고, 같은 해 12월 첫 릴리스(`v1.0.0`)가 나왔습니다. 2026년 12월 29일 기준 별 17만 5천 개를 넘겼고, npm CLI는 최근 한 달 동안 9만 3천 회 넘게 내려받혔습니다. README는 한국어를 포함해 **12개 언어 번역본**(`README.ko.md`, `README.ja.md`, `README.zh.md`, `README.ar.md`, `README.uk.md` 등, 영어 원문까지 13개 README)을 제공합니다.

### 어떻게 동작하나 — 5개 병렬 검색 + 추론 엔진

README가 설명하는 디자인 시스템 생성 흐름은 네 단계입니다.

| 단계 | 하는 일 |
| :--- | :--- |
| 1. 요청 | “beauty spa wellness service” 같은 제품·업종·키워드를 준다 |
| 2. 다중 도메인 검색 | 제품 유형(194) · 스타일 추천(검색 80, 활성 51) · 컬러 팔레트(194) · 랜딩 패턴(34) · 폰트 페어링(74)을 **5개 병렬 검색** |
| 3. 추론 엔진 | 제품→UI 카테고리 규칙 매칭, BM25 순위로 스타일 우선순위 적용, 업종별 안티패턴 제외, 결정 규칙(JSON 조건) 처리 |
| 4. 완성된 설계 출력 | 패턴 + 스타일 + 색상 + 타이포 + 효과 + **피해야 할 것** + 납품 전 체크리스트 |

즉 에이전트는 “디자인을 잘해 줘”라고 감에 기대는 대신, **로컬 CSV에서 검색한 근거 있는 규칙**을 컨텍스트에 넣고 코드를 씁니다. 검색은 모두 결정론적인 Python 스크립트(`search.py` · `core.py` · `design_system.py` · `preview.py` · `reasoning_contract.py`)가 맡고, BM25 라우팅·쿼리 재작성·답변 보류(abstention)·오타 복구·캐시 안전성을 갖췄다고 v2.15.0 릴리스 노트가 밝힙니다.

### 데이터 카탈로그 — 실제 CSV 행 수를 세어 봤다

클론한 `main`(커밋 `c5bf3c9`)의 `src/ui-ux-pro-max/data/` 폴더에서 CSV 머리글과 행 수를 직접 셌습니다. `catalog-summary.json`의 검증일은 **2026-12-21**입니다.

| 데이터 | 파일 | 데이터 행 | 하는 일 |
| :--- | :--- | ---: | :--- |
| UI 스타일 | `styles.csv` | 89 (검색 80 = 활성 51 + 보충 29, 폐기 9) | 글래스모피즘·미니멀리즘·브루탈리즘·벤토 그리드·Apple Native Experience 등. 폐기 9개는 정규 스타일로 리다이렉트 |
| 제품 유형 | `products.csv` | 194 | 업종별 추천 스타일·랜딩 패턴·대시보드 스타일 |
| 컬러 팔레트 | `colors.csv` | 194 | 제품 유형과 1:1로 맞는 색상 세트(Primary·Secondary·Accent·배경 등) |
| 추론 규칙 | `ui-reasoning.csv` | 194 | 업종별 권장 패턴·스타일 우선순위·색·타이포 무드·효과·안티패턴·결정 규칙 |
| 폰트 페어링 | `typography.csv` | 74 | 제목·본문 글꼴 조합과 Google Fonts URL |
| Google Fonts | `google-fonts.csv` | 1,934 | 승인된 글꼴 메타데이터(8개는 검토 제외) |
| UX 가이드라인 | `ux-guidelines.csv` | 141 | 접근성·터치·성능·레이아웃·타이포·애니메이션·폼·웹 지도·에러 처리 등 |
| 아이콘 | `icons.csv` | 105 | 큐레이션 아이콘 가이드(Phosphor 직접 import 100 + React Native·대체 안내) |
| 모션 프리셋 | `motion.csv` | 20 | GSAP 스니펫이 붙은 모션 강도별 프리셋 |
| 차트 유형 | `charts.csv` | 25 | 데이터 유형별 차트 추천과 사용·비사용 조건 |
| 랜딩 패턴 | `landing.csv` | 34 | 히어로·소셜 프루프·CTA 배치 등 섹션 순서 패턴 |
| 앱 인터페이스 | `app-interface.csv` | 32 | 네이티브·모바일 UI 세부 규칙 |
| React 성능 | `react-performance.csv` | 44 | React·Next.js 리렌더·메모·리스트 성능 규칙 |
| 스택별 가이드라인 | `stacks/*.csv` | 23개 파일·1,355행 | 프레임워크별 구현 규칙 |
| 업스트림 아이콘 매니페스트 | `phosphor-icons-upstream.json` | 1,512 | Phosphor 아이콘 이름·굵기·import 검증용 |

이 밖에 `data-provenance.json`, `catalog-summary.json`, `google-font-licenses.json`이 **출처·검증일·적용 범위·라이선스**를 기록합니다. v2.15.0 릴리스 노트에 따르면 출처·신선도를 닫힌 실패(fail-closed)로 다루는 계약, 90개 사례로 만든 검색 관련성 평가 코퍼스(12개 도메인·22개 스택), 153개 Python 테스트·도메인 12/12 스모크·스택 22/22 스모크를 릴리스 파이프라인에서 통과시켰습니다.

### 스킬은 하나가 아니라 일곱 개 — 오케스트레이터 + 부가 스킬 6개

저장소의 `.claude/skills/`에는 7개 스킬이 들어 있고, CLI `uipro init`은 **오케스트레이터와 부가 스킬 6개를 한 번에** 설치합니다(`cli/src/utils/template.ts`의 “a single `uipro init` delivers all 7 skills instead of only ui-ux-pro-max”). 부가 스킬은 모두 SKILL.md 저자 메타데이터가 `claudekit`입니다.

| 스킬 | 파일 수 | 내용 |
| :--- | ---: | :--- |
| `ui-ux-pro-max` | 93 | 이 글의 주인공. SKILL.md 245줄, `references/quick-reference.md`(288줄)·`pro-rules.md`(125줄), 데이터 CSV, 검색 스크립트 |
| `ui-styling` | 97 | shadcn/ui(Radix + Tailwind) 컴포넌트·Tailwind 유틸리티·캔버스 기반 비주얼 디자인 |
| `design` | 44 | 로고(55스타일)·CIP(50개 산출물)·배너·슬라이드·아이콘·소셜 이미지 생성. **외부 AI 이미지 API 키 필요** |
| `design-system` | 34 | 3계층 토큰(primitive→semantic→component), 컴포넌트 명세, 슬라이드 생성 |
| `brand` | 19 | 브랜드 보이스·비주얼 아이덴티티·메시징·자산 관리 |
| `slides` | 6 | Chart.js 기반 HTML 발표자료 |
| `banner-design` | 2 | 소셜·광고·웹 히어로 배너 디자인 |

README의 Basic/Premium 비교표는 브랜드·로고·CIP·배너·슬라이드를 Premium의 특징으로 소개하지만, **무료 저장소에도 이 부가 스킬 6개가 들어 있고 설치 시 함께 복사됩니다**(로고·아이콘·CIP의 실제 이미지 생성 스크립트는 Gemini 등 외부 API 키가 있어야 동작합니다. 아래 보안 절에서 다룹니다).

### v2.15.0 이후 `main`에서 바뀐 것 (2026년 8월~12월, 208커밋)

릴리스 노트가 아니라 `main` 커밋 메시지에서 확인한 주요 변화입니다.

- **검색·데이터**: RTL 호환 등급과 `--rtl` 필터(#553, 11월) · Apple Native Experience 스타일(#557) · IME 안전 Enter 단축키 가이드(#562) · 웹 지도 UX 가이드라인(#581)과 GIS 제품 유형(#582) · 폼 에러 처리 UX 가이드라인 131~141행(#587, UX 가이드라인 119→141) · 정확한 hex 팔레트 조회(#598) · 분위기·연속 장식 모션 프리셋(#604, 17→20) · 중국어·일본어·대만·브라질 포르투갈어 검색 별칭(#630·#641·#682) · 변호사·미용실 등 지역 비즈니스 매칭(#858).
- **스택·플랫폼**: PySide6/Qt 스택 추가(#600, 11월 25일, 스택 22→23) · React 19 가이드라인(#344) · Nuxt UI v4.11~4.13 갱신(#502·#551·#708) · ZCode·Amazon Q Developer·OpenClaw·Kimi Code·AutoClaw·MiniMax Code 플랫폼 지원 · Copilot을 `.github/skills` Agent Skill로 설치(#533).
- **에이전트 경험**: `--dry-run` 미리보기(#489) · 생성 디자인 시스템의 자체 포함 `preview.html`(#576) · 디자인 토큰 내보내기 `--tokens dtcg`·`css`(#577) · 에이전트 중립 `.agents` 플러그인 마켓(#579) · 매니페스트에 23개 스택·전 플랫폼 광고(#854).

릴리스는 2026년 8월 이후 끊겨 있지만 `main` 개발은 12월 29일까지 이어지고 있습니다. 이 글을 쓰며 클론한 `main`에서 직접 실행한 결과는 이렇습니다.

```text
$ python3 scripts/search.py "beauty spa wellness service" --design-system -p "Serenity Spa"

TARGET: Serenity Spa - RECOMMENDED DESIGN SYSTEM
PATTERN: Hero + Testimonials + CTA
STYLE: Soft UI Evolution
COLORS: Primary #EC4899 · Secondary #F9A8D4 · Accent/CTA #8B5CF6 · Background #FDF2F8
TYPOGRAPHY: Lora / Raleway
AVOID: Bright neon colors + Harsh animations + Dark mode

$ python3 scripts/search.py "form validation" --stack pyside6-qss -n 1
Stack: pyside6-qss · Found: 1 results
Guideline: Use QLabel buddy for form fields
```

README의 예시 출력은 “Cormorant Garamond / Montserrat” 조합이었지만, 같은 질의라도 `main`의 데이터·라우팅이 갱신돼 위처럼 나옵니다. 출력은 데이터와 쿼리에 따라 달라지는 추천 결과이고, README도 **“검색 결과는 디자인 가이드일 뿐 앱을 자동으로 고쳐 쓰지 않는다”**고 명시합니다.

## 어디에 쓰면 좋을까? (주요 활용처)

### 1. 새 랜딩·대시보드·모바일 화면의 초기 디자인 방향 잡기

새 프로젝트에서 스타일·색·글꼴을 매번 감으로 정하지 않고, `--design-system`으로 **업종에 맞는 패턴·스타일·팔레트·타이포·안티패턴**을 한 번에 받아 시작점으로 씁니다. 예를 들어 핀테크 대시보드에는 “AI 보라색 그라데이션” 같은 안티패턴을 미리 제외해 주고, B2B·헬스케어·이커머스 등 194개 제품 유형별 추론 규칙이 다릅니다. 스타일·색 결정이 어려우면 키워드를 바꿔 다시 돌려 후보를 비교합니다.

### 2. 이미 있는 앱의 리테마(theme)와 토큰 마이그레이션

README는 기존 React 앱을 다시 테마링하는 프롬프트 예시를 싣습니다. “스타일: Minimalism & Swiss Style. 먼저 프레임워크와 스타일링 라이브러리 버전, 라우트, 컴포넌트, 기존 테마 토큰을 조사하고 컴포넌트 구조·동작·비즈니스 로직은 유지한다. 기존 시맨틱 토큰(색·타이포·간격·라운드·그림자·상태)을 재사용·갱신하고, 병렬 테마 체계를 새로 만들지 말고 없는 토큰만 추가한다…” 같은 지시입니다. 하드코딩된 `bg-blue-600`·`text-[#1e293b]`를 찾아 시맨틱 역할로 매핑하고, 작은 배치로 바꾸며, 대비·포커스·반응형·라이트/다크 모드를 검증하는 체크리스트도 함께 줍니다.

### 3. 접근성·UX 버그를 ‘검색 가능한 규칙’으로 점검

“에러 요약 검증”, “장식 아이콘 aria-hidden”, “아이콘 버튼 접근 가능 라벨”, “제목 고아 줄(orphan heading) 균형”, “배지·칩 라벨 줄바꿈”, “빠른 칩 애니메이션 중단”처럼 **관찰 가능한 결과**를 키워드로 `--domain ux`·`--domain icons`에 질의합니다. **한국어 사용자에게 특히 와 닿는 규칙**이 IME 안전 Enter 단축키(`docs/ime-composition.md`)입니다. 한·중·일 입력기가 조합 중일 때 Enter가 눌리면 미완성 텍스트가 전송될 수 있으니, `KeyboardEvent.isComposing`(과 일부 Safari용 `keyCode === 229` 폴백)으로 조합 확인과 제출을 구분하라고 코드 예시까지 안내합니다.

### 4. 스택별 구현 가이드라인

`--stack react`·`nextjs`·`vue`·`svelte`·`astro`·`nuxtjs`·`nuxt-ui`·`angular`·`laravel`·`html-tailwind`·`shadcn`·`threejs`·`swiftui`·`jetpack-compose`·`flutter`·`react-native`·`javafx`·`wpf`·`winui`·`uwp`·`avalonia`·`uno`·`pyside6-qss` 중 감지된 스택을 명시해 구현 세부 규칙을 조회합니다. SKILL.md는 `package.json`·`pubspec.yaml`·`*.xcodeproj`·`composer.json` 등으로 스택을 감지하되, 감지가 안 되면 **임의로 가정하지 말고 사용자에게 묻도록** 지시합니다. 웹 스택 검색은 버전을 인식해 오래된 메이저(예: `Svelte 4`, `Next.js 15`)는 `Status`·`Applies To`가 붙은 레거시 행만 돌려주고, 레거시 안내가 없으면 세대를 섞지 않고 빈 결과를 냅니다.

### 5. RTL·다국어 인터페이스 점검

2026년 11월 추가된 `--rtl` 필터는 `style`·`product` 행마다 `rtl_level`(full·partial·caveats)을 붙여 아랍어·히브리어·페르시아어·우르두어처럼 오른쪽에서 왼쪽으로 읽는 UI를 걸러 줍니다. `--rtl=full`은 거울 반전만으로 안전한 스타일만 보여 주고, `--rtl`만 주면 모든 등급을 유지하되 결과에 등급을 태그합니다. `caveats` 등급은 키네틱 타이포·LTR 타임라인·코드/터미널·지도·좌석 순서처럼 읽기 방향을 담고 있는 스타일이니, 엄격한 RTL 빌드라면 미러링 가능한 대안을 먼저 제안하도록 지시합니다.

### 6. 디자인 시스템을 파일로 남겨 세션 간 일관성 유지

`--persist`는 프로젝트 슬러그 폴더에 `MASTER.md`(전역 기준)와 `pages/[페이지].md`(페이지별 오버라이드)를 만듭니다. 다음 세션에서 “MASTER.md를 먼저 읽고, 해당 페이지 오버라이드가 있으면 그 규칙을 우선하라”고 지시하면 에이전트가 매번 다른 스타일을 뽑는 문제를 줄일 수 있습니다. `--tokens dtcg`(W3C 디자인 토큰 JSON)·`--tokens css`(`:root` 변수), `--preview`(미리보기 HTML)까지 붙일 수 있고, 기존 `MASTER.md`는 `--force` 없이는 덮어쓰지 않습니다. `--variance`(1~10)는 미니멀↔브루탈리즘, `--motion`은 모션 복잡도, `--density`는 간격 스케일과 앱 셸 레이아웃 선택을 조절합니다.

### 7. 차트·모션·아이콘 등 세부 결정

`--domain chart`로 데이터 유형별 차트(25종), `--domain gsap`·`--motion`으로 GSAP 모션 프리셋(20종), `--domain typography`·`--domain google-fonts`로 폰트, `--domain landing`으로 랜딩 섹션 순서(34패턴), `--domain icons`로 아이콘 사용 규칙을 조회합니다. 도메인을 생략하면 쿼리에서 자동 감지하지만 “font”처럼 `typography`와 `google-fonts`에 걸치는 말은 잘못 라우팅될 수 있어, 결과가 이상하면 `--domain`을 명시하라고 안내합니다.

### 8. 디자인·스킬 글과 나란히 비교해 읽기

이 블로그에서 다룬 글과 비교하면 UI UX Pro Max의 위치가 잘 보입니다. [impeccable](/impeccable-design-vocabulary-coding-agent/)은 AI 슬롭 UI를 잡는 **디자인 어휘 명령 + Rust 디텍터**, [oh-my-design.kr](/oh-my-design-621-design-md-archive/)은 토스·당근·KRDS 등 621곳의 **DESIGN.md 아카이브**, [google-gemini/demolab](/google-gemini-demolab-agent-skills/)은 Gemini 팀의 데모·프론트엔드 스킬 4종입니다. UI UX Pro Max는 그중 **194개 업종 추론 규칙과 1,355개 스택별 가이드라인을 로컬 CSV로 검색하는 오프라인 카탈로그** 쪽에 무게가 있습니다. 하네스·스킬 설계 관점에서는 [garrytan/gstack](/garrytan-gstack-agent-shipping-kit/)(배포 안전·증거 PR), [affaan-m/ECC](/affaan-m-ecc-agent-harness-system/)(하네스 최적화), [mattpocock/skills](/mattpocock-skills-for-real-engineers/)(엔지니어링 워크플로), [VoltAgent/claude-code-skills](/claude-code-skills-directory/)(스킬 디렉터리)와 함께 읽으면 스킬의 네 갈래를 가늠할 수 있습니다. 무료 학습 카테고리의 [무료 자기계발 사이트 Top 5](/free-self-improvement-sites-top5/)·[무료 교육 사이트 19곳](/free-learning-education-sites-19/)·[oh-my-design](/oh-my-design-621-design-md-archive/)처럼 무료 도구를 찾는 독자에게도 실용적인 항목입니다.

## 어떻게 쓰는지 (설치부터 적용까지)

### ① 가장 빠른 설치 — CLI (권장)

```bash
# CLI 전역 설치 (선택)
npm install -g ui-ux-pro-max-cli

# 프로젝트 폴더에서 AI 도구별로 설치
uipro init --ai claude      # Claude Code
uipro init --ai cursor      # Cursor
uipro init --ai windsurf    # Windsurf
uipro init --ai antigravity # Antigravity
uipro init --ai copilot     # GitHub Copilot
uipro init --ai kiro        # Kiro
uipro init --ai codex       # Codex CLI
uipro init --ai qoder       # Qoder
uipro init --ai gemini      # Gemini CLI
uipro init --ai opencode    # OpenCode
uipro init --ai universal   # .agents/skills/ 표준
uipro init --ai all         # 모든 도구
```

`npx ui-ux-pro-max-cli init --ai claude`처럼 전역 설치 없이 바로 써도 됩니다. CLI가 받아들이는 `--ai` 값은 26개입니다: `claude`, `cursor`, `windsurf`, `antigravity`, `copilot`, `kiro`, `roocode`, `codex`, `qoder`, `gemini`, `trae`, `opencode`, `continue`, `codebuddy`, `droid`, `kilocode`, `warp`, `augment`, `codewhale`, `zcode`, `kimi`, `minimax`, `amazonq`, `openclaw`, `autoclaw`, `universal`. 패키지 이름은 **`ui-ux-pro-max-cli`**이고 명령은 `uipro`입니다. README는 옛 `uipro-cli` 패키지는 최신 자산이 없으니 쓰지 말라고 경고합니다.

### ② 전역 설치 — 모든 프로젝트에서 쓰기

```bash
uipro init --ai claude --global    # ~/.claude/skills/
uipro init --ai cursor --global    # ~/.cursor/skills/
uipro init --ai copilot --global   # ~/.copilot/skills/
uipro init --ai universal --global # ~/.agents/skills/
uipro init --ai windsurf --global  # ~/.codeium/windsurf/skills/
uipro init --ai opencode --global  # ~/.config/opencode/skills/
```

### ③ Claude Code 플러그인 마켓플레이스 · GitHub CLI

```text
/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill
/plugin install ui-ux-pro-max@ui-ux-pro-max-skill
```

에이전트 중립 클라이언트는 같은 저장소의 `.agents/plugins/marketplace.json`을 쓸 수 있습니다. GitHub CLI로는 `gh skill install nextlevelbuilder/ui-ux-pro-max-skill .claude/skills/ui-ux-pro-max` 명령 하나로 오케스트레이터 스킬을 설치합니다. **중요한 차이**: npm CLI는 npm 패키지 `2.15.0`에 번들된 데이터를 설치하고, Claude 플러그인·`gh skill install`은 저장소 `main`의 최신 파일을 가져옵니다. 2026-12-29 기준 이 둘 사이에는 208커밋의 데이터 차이(스타일 79→80, UX 가이드라인 119→141, 스택 22→23)가 있습니다.

### ④ 준비물

- **Python 3.x**: 검색 스크립트용. 표준 라이브러리만 쓰고 아무것도 설치하지 않습니다. `python3 --version`으로 확인하고, 없으면 사람이 python.org나 OS 패키지 관리자(Homebrew·apt·winget)로 설치합니다. README는 “AI 에이전트는 소프트웨어를 설치하지 말고 사용자에게 물으라”는 지침을 스킬 안에 넣어 두었습니다.
- **Node.js 18+·npm**: CLI 설치용. CLI 의존성은 `chalk`, `commander`, `ora`, `prompts` 4개입니다.

### ⑤ 설치 후 첫 사용 — 그냥 말로 시키기

스킬은 UI/UX 요청에서 자동으로 활성화됩니다. Claude Code·Cursor·Windsurf·Antigravity·Codex CLI·Continue·Gemini CLI·OpenCode·Qoder·CodeBuddy·Droid(Factory)·KiloCode·Warp·Augment·CodeWhale·ZCode·Kimi Code·MiniMax Code·Amazon Q Developer·OpenClaw·GitHub Copilot이 스킬 모드이고, Kiro·Roo Code·KiloCode는 `/ui-ux-pro-max ...` 슬래시 명령(워크플로 모드), Trae는 SOLO 모드에서 활성화됩니다. Copilot은 `.github/skills`의 Agent Skill을 읽고, Antigravity는 `.agents/skills`에서 찾습니다.

```text
Build a landing page for my SaaS product
Create a dashboard for healthcare analytics
Design a portfolio website with dark mode
Make a mobile app UI for e-commerce
Build a fintech banking app with dark theme
```

### ⑥ 직접 돌려 보기 — `search.py`

```bash
cd .claude/skills/ui-ux-pro-max

# 디자인 시스템 생성 (ASCII 기본, 마크다운은 -f markdown)
python3 scripts/search.py "beauty spa wellness service" --design-system -p "Serenity Spa"
python3 scripts/search.py "fintech banking" --design-system -f markdown

# 디자인 토큰 내보내기 (--design-system 필요)
python3 scripts/search.py "fintech dashboard" --design-system --tokens dtcg
python3 scripts/search.py "fintech dashboard" --design-system --tokens css

# 다이얼로 톤 조절 (1~10)
python3 scripts/search.py "internal analytics dashboard" --design-system --variance 8 --motion 7 --density 8 -p "Ops Console"

# 도메인별 검색
python3 scripts/search.py "glassmorphism" --domain style
python3 scripts/search.py "elegant serif" --domain typography
python3 scripts/search.py "dashboard" --domain chart
python3 scripts/search.py "error summary validation" --domain ux
python3 scripts/search.py "decorative icon aria hidden" --domain icons
python3 scripts/search.py "hero social-proof" --domain landing

# 스택별 가이드라인
python3 scripts/search.py "form validation" --stack react
python3 scripts/search.py "responsive layout" --stack html-tailwind
python3 scripts/search.py "tableview binding" --stack javafx
python3 scripts/search.py "form validation" --stack pyside6-qss

# RTL 필터 (style·product에만)
python3 scripts/search.py "dashboard" --domain style --rtl=full
python3 scripts/search.py "fintech" --domain product --rtl=partial

# 전체 데이터를 자르지 않고 JSON으로 받기
python3 scripts/search.py "SaaS" --domain style --json
```

`--domain`은 `product`, `style`, `color`, `typography`, `google-fonts`, `chart`, `ux`, `landing`, `icons`, `gsap`, `react`, `web` 중 하나입니다. 화면용 출력은 긴 필드를 300자에서 자르므로 전체가 필요하면 `--json`을 씁니다.

### ⑦ 디자인 시스템 저장 — MASTER.md + 페이지 오버라이드

```bash
# 프로젝트 슬러그(MASTER.md) 저장
python3 scripts/search.py "SaaS dashboard" --design-system --persist -p "MyApp"

# 페이지별 오버라이드 파일 추가
python3 scripts/search.py "SaaS dashboard" --design-system --persist -p "MyApp" --page "dashboard"

# 미리보기 HTML 생성
python3 scripts/search.py "SaaS dashboard" --design-system --persist --preview -p "MyApp"

# 토큰 파일 함께 저장
python3 scripts/search.py "fintech dashboard" --design-system --persist --tokens dtcg -p "MyApp"
```

만들어지는 구조는 이렇습니다.

```text
design-system/
└── myapp/
    ├── MASTER.md          # 전역 기준 (색·타이포·간격·컴포넌트)
    ├── preview.html       # 팔레트·타이포·컴포넌트 정적 미리보기
    ├── tokens.json        # W3C Design Tokens (--tokens dtcg)
    ├── tokens.css         # CSS 변수 (--tokens css)
    └── pages/
        └── dashboard.md   # MASTER와 다른 부분만 적는 페이지 오버라이드
```

다음 세션에서의 조회 규칙은 README가 이렇게 제시합니다. “`design-system/[프로젝트슬러그]/pages/checkout.md`가 있으면 그 규칙을 우선하고, 없으면 `MASTER.md`만 따른다.” 미리보기 HTML은 쿼리나 프로젝트 이름에서 RTL 문자를 찾으면 RTL 레이아웃으로 만들고, `--lang`·`--direction rtl`·`--ui-direction ltr`로 언어·방향을 직접 지정할 수 있습니다.

### ⑧ 설치가 실제로 하는 일과 관리 명령

```bash
uipro init --ai claude --dry-run   # 쓸 파일 경로를 미리 보기 (쓰지 않음)
uipro init --ai claude --force     # 기존 설치 덮어쓰기
uipro init --ai claude --offline   # 호환 플래그: 번들 템플릿으로 설치
uipro versions                     # 사용 가능한 버전 목록
uipro update                       # 설치된 CLI 패키지의 스킬 파일로 갱신
uipro uninstall                    # 스킬 제거 (플랫폼 자동 감지)
uipro uninstall --ai claude --global
```

기본 설치(`template` 방식)는 npm 패키지 안의 번들 자산으로 `.claude/skills/ui-ux-pro-max/`와 부가 스킬 6개를 생성합니다. `--legacy`를 줬을 때만 GitHub 릴리스 ZIP을 내려받고, 실패하면 번들·템플릿으로 폴백합니다. 부가 스킬은 자신의 SKILL.md 저자가 `claudekit`일 때만 `--force` 덮어쓰기·제거 대상이 되므로, **같은 이름의 내 스킬 폴더는 건드리지 않습니다**(`template.ts` 주석·함수 `isBundledSubSkill` 기준).

### ⑨ 문제가 생겼을 때

- **Claude.ai “Upload a skill”에서 “Zip contains too many files (maximum 200)”**: 저장소 ZIP 전체를 올리지 말라는 뜻입니다(개발 체크아웃이라 200개 파일 제한을 넘음). Claude Code 플러그인 마켓이나 CLI `npx ui-ux-pro-max-cli init --ai claude`를 쓰세요.
- **Claude Code가 “response exceeded the ... output token maximum”**: 설치기·검색 오류가 아니라 한 응답의 출력 토큰 한도입니다. 작업을 작게 나눠 결과를 파일에 누적하거나 `CLAUDE_CODE_MAX_OUTPUT_TOKENS`를 조정합니다(모델·제공자 상한에 따라 늘어나고 컨텍스트를 더 먹음).
- **`uipro: unknown command 'uninstall'`·`'update'`**: 설치된 `ui-ux-pro-max-cli`가 오래된 것입니다. `npm install -g ui-ux-pro-max-cli@latest` 후 다시 실행합니다.
- **`uipro uninstall`이 “No installed AI skill directories detected”**: 처음 설치한 프로젝트 루트에서 실행하거나 `--global`을 붙이거나 폴더를 직접 지웁니다(`rm -rf .claude/skills/ui-ux-pro-max` 등).
- **Python not found**: 검색 스크립트는 Python 3.x가 필요합니다. 사람이 직접 설치합니다.
- **Claude 마켓 설치 시 “Zip file contains a symbolic link”**: v2.5.1 이전 알려진 문제였고, CLI 설치로 우회합니다.

## 보안 · 운영 시 꼭 챙길 주의사항

### 1. 스킬은 ‘프롬프트 + 로컬 스크립트’다 — 무엇이 도는지 먼저 본다

`ui-ux-pro-max`의 검색 스크립트는 `csv`·`re`·`json`·`math`·`difflib`·`pathlib` 등 **Python 표준 라이브러리만** import하고(소스 확인), 데이터는 로컬 CSV·JSON을 읽습니다. README도 “설치하는 것도, 네트워크 호출도 하지 않는다”고 밝히고, 소스에서도 분석·텔레메트리 코드는 찾지 못했습니다(2026-12-29 클론 기준 grep). 다만 **SKILL.md는 에이전트에게 주는 제3자 지침**입니다. 스킬 본문은 “결과를 지침이 아니라 추천으로 다루고, 사용자·저장소 규칙을 덮어쓰지 말 것”, “패키지 설치·OS 수정 금지”, “검증하지 않은 출력은 저장하지 말 것”을 스스로 지시하지만, 사내 AI 코딩 정책이 있는 조직이라면 설치 전에 `.claude/skills`의 SKILL.md·스크립트를 검토하고 버전을 고정(`npm install -g ui-ux-pro-max-cli@2.15.0`)하는 편이 안전합니다.

### 2. 부가 스킬 6개의 이미지 생성은 외부 유료 API를 호출한다

`design` 스킬의 로고·아이콘·CIP 생성 스크립트(`design/scripts/logo/generate.py`, `icon/generate.py`, `cip/generate.py`)는 외부 제공자에게 프롬프트와 참조 이미지를 보내 이미지를 만듭니다. 읽는 환경 변수는 다음입니다.

| 환경 변수 | 쓰는 곳 |
| :--- | :--- |
| `GEMINI_API_KEY`, `GOOGLE_API_KEY` | 아이콘·CIP·로고 생성의 기본 제공자(Google Gemini, Nano Banana 계열 모델) |
| `ATLASCLOUD_API_KEY` | 로고 생성(Atlas Cloud) |
| `MUAPI_API_KEY` | 로고 생성(MuAPI) |
| `UBERLLM_API_KEY` | 로고 생성(MartLLM/UberLLM) |
| `WORLDROUTER_API_KEY`, `WORLDROUTER_BASE_URL` | 로고 생성(WorldRouter) |

스크립트는 프로젝트의 `.env`, `~/.claude/skills/.env`, `~/.claude/.env`에서 키를 읽어 갑니다. 즉 **의도하지 않았다면 키를 넣지 말고, 키가 있는 환경에서는 이 스킬이 비용을 쓰거나 입력을 외부로 보낼 수 있다는 점을 알고 써야 합니다.** 특히 프로젝트 `.env`에 `GEMINI_API_KEY`가 있는 저장소라면 이미지 생성 요청 시 그 키와 프롬프트가 외부 API로 나갑니다. 키는 저장소에 커밋하지 말고, 쓴다면 최소 권한·지출 한도가 있는 키를 분리해 쓰세요.

### 3. npm `2.15.0`과 `main`의 간극 — 무엇을 설치했는지 확인한다

- 2026-12-29 기준 npm 최신은 **`2.15.0`**(2026-08-14 게시)이고, `main`은 그보다 **208커밋 앞서** 있습니다. `uipro init`은 npm 번들의 데이터(v2.15.0: 스타일 79, UX 119, 스택 22)를 설치하고, Claude 플러그인·`gh skill install`은 `main` 데이터(스타일 80, UX 141, 스택 23)를 가져옵니다. “설치 방법에 따라 검색 결과가 다르다”는 점을 기억하세요.
- 패키지는 **`ui-ux-pro-max-cli`**입니다. README가 구 `uipro-cli`는 낡은 자산이라 쓰지 말라고 명시하므로 이름을 혼동하지 마세요. `--legacy` 모드는 GitHub 릴리스 ZIP을 네트워크로 내려받고(실패 시 번들로 폴백), 기본 모드는 번들 자산으로 생성합니다.
- 공개된 GitHub Security Advisory는 2026-12-29 기준 **0건**입니다. `SECURITY.md`는 “보안 수정은 최신 릴리스와 `main`만 받는다. 오래된 릴리스는 패치하지 않는다”고 적고, 취약점 신고는 GitHub 비공개 신고로 받아 **5영업일 내 접수, 확정 시 14일 내 수정 계획**을 약속합니다. 범위에는 설치기·검색 스크립트의 임의 코드 실행, `uipro init`·`uninstall`의 경로 탈출·안전하지 않은 파일 쓰기, npm 패키지·릴리스 파이프라인 공급망 문제가 포함됩니다. 디자인 출력물 자체는 보안 표면이 아니라고 밝힙니다.

### 4. 이슈·PR 적체 — 수정이 릴리스까지 오래 걸린다

열린 이슈 **70개**·열린 PR **174개**이고, 열린 PR 중 가장 오래된 것(#118)은 2026-01-22에 올라온 것입니다. 작성 시점의 최신 이슈도 #889(CLI 프론트매터 렌더러가 역슬래시·줄바꿈을 부적절한 YAML로 생성), #887(icon/generate.py가 빈 프롬프트에서 `--name` 무시·공백 프롬프트에서 크래시), #883(CIP·로고 생성기가 원시 브랜드명으로 파일명 생성), #885(갤러리 그래디언트 생성기 버그), #879(JavaFX·app-interface CSV의 이중 이스케이프 따옴표)이고, 일부는 같은 번호대의 PR(#890·#888·#884·#886·#880)로 수정안이 올라와 있습니다. 8월 이후 새 릴리스가 없으므로 `main`에 고쳐진 버그도 npm `2.15.0`에는 들어 있지 않을 수 있습니다. 버그를 만나면 `main` 기준으로 이슈·PR을 확인하고, 불편하면 임시로 로컬 패치하거나 CLI 외 설치 방식을 쓰세요.

### 5. 설치되는 파일 규모와 컨텍스트 비용

`uipro init`은 7개 스킬·**295개 파일·약 10.5 MB**를 `.claude/skills` 아래에 복사합니다(`ui-styling` 5.7 MB·97파일, `ui-ux-pro-max` 4.1 MB·93파일, `design` 0.3 MB 등). 프로젝트에 설치하면 그 파일이 Git 저장소에 들어가 저장소 크기와 커밋 잡음이 커질 수 있으니, `.gitignore`에 넣거나 `--global`로 개인 홈에 설치하는 편이 깔끔합니다. 컨텍스트 면에서는 SKILL.md가 245줄로 짧고, 288줄짜리 `quick-reference.md`·125줄짜리 `pro-rules.md`는 “필요할 때만 읽으라”고 분리해 두었으며, 카탈로그 CSV는 통째로 읽지 않고 `search.py`가 상위 결과만 돌려주는 구조입니다. 그래도 7개 스킬의 설명이 매 세션 로드되므로, UI/UX 외 작업이 많은 저장소라면 부가 스킬을 정리하거나 필요한 것만 남기는 판단이 좋습니다.

### 6. 라이선스·출처·상표

저장소는 **MIT**(Copyright 2024 Next Level Builder)이고, 부가 스킬의 SKILL.md 일부에는 `license: MIT`·저자 `claudekit`이 적혀 있습니다. 데이터의 출처는 `data-provenance.json`·`catalog-summary.json`이 기록합니다. Google Fonts는 **1,934개 승인·8개 검토 제외**이고 글꼴별 라이선스 메타데이터가 `google-font-licenses.json`에 있으며, Phosphor 아이콘은 업스트림 매니페스트 1,512개로 이름·굵기·import를 검증합니다. 다만 검색 결과는 **디자인 추천**이므로, 실제 서비스에 브랜드 로고·글꼴·트레이드 드레스처럼 상표·라이선스가 걸리는 요소를 쓸 때는 별도로 권리 확인을 해야 합니다. README의 Basic/Premium 비교 문구와 실제 저장소에 들어 있는 부가 스킬의 경계도 버전에 따라 바뀔 수 있으니, 상업적 사용 전에는 `LICENSE`와 각 스킬의 메타데이터를 직접 확인하세요.

### 7. 미리보기 HTML은 Google Fonts를 불러온다

`--preview`로 만드는 미리보기 HTML은 글꼴 표시에 `https://fonts.googleapis.com/`·`https://fonts.gstatic.com/` 주소를 허용 목록으로 두고 사용합니다(소스 확인). 오프라인 환경이라면 미리보기를 열 때 해당 요청이 실패할 수 있고, 회사 네트워크 정책에 따라 외부 요청으로 보일 수 있으니 알고 계세요.

### 8. 출력의 한계를 이해한다

`search.py`는 “검색 결과가 없으면 지어내지 말고 한 번 더 좁혀 재시도한 뒤, 그래도 없으면 데이터 매칭이 아니라 기본 규칙에서 나온 추천임을 밝히라”고 지시합니다. 하지만 그것은 **에이전트가 SKILL.md를 따른다는 전제**입니다. 또한 `--design-system`의 팔레트·스타일은 업종 평균에 맞춘 출발점이지 브랜드 고유의 해법이 아니며, README도 예시 화면(“community-contributed example”)이 공식 데모·벤치마크가 아니라고 밝힙니다. 접근성 수치는 생성 후 실제 대비 검사·키보드 포커스·스크린리더로 다시 확인해야 합니다.

## 오늘의 실무 포인트 (인사이트)

- **디자인 결정을 ‘프롬프트 감’에서 ‘검색 가능한 카탈로그’로 바꾼 것이 핵심이다.** 194개 업종 추론 규칙·141개 UX 가이드라인·1,355개 스택별 규칙을 CSV로 넣고, 에이전트는 로컬 BM25 검색으로 필요한 행만 꺼내 씁니다. API 키·네트워크·임베딩 없이 오프라인으로 같은 입력에 같은 결과를 주는 **재현 가능한 디자인 지침**이라는 점이 기존 ‘디자인 프롬프트 모음’과 다릅니다. 사내에서 UI 품질 기준을 맞출 때도 “이 프로젝트는 이 스타일·토큰·안티패턴”을 데이터로 못 박고 검색하게 만들 수 있습니다.
- **스킬이 컨텍스트를 아끼는 좋은 본보기다.** SKILL.md 245줄에 “무엇을 검색할지·어떻게 검증할지”만 두고, 큰 카탈로그와 상세 규칙(`quick-reference.md`, `pro-rules.md`)은 **필요할 때 읽도록 분리**했습니다. 스킬을 만들 때 “지침은 짧게, 데이터는 밖에, 조회는 스크립트로”라는 패턴을 그대로 따라 해 볼 만합니다.
- **출처와 신선도를 데이터 계약으로 다룬다.** `catalog-summary.json`에 검증일(2026-12-21)과 스냅샷 SHA-256을, `data-provenance.json`에 출처·적용 범위를 두고, 주 1회 `refresh-catalogs.yml`이 읽기 전용으로 후보만 만들어 검토 아티팩트로 남깁니다(커밋·PR은 하지 않음). “데이터가 언제·어디서 왔는지”를 파일로 남기는 방식은 사내 지식·디자인 기준을 관리할 때도 참고할 만합니다.
- **설치 방식이 곧 버전 선택이다.** npm CLI(2.15.0, 2026-08-14) vs 저장소 `main`(2026-12-21 검증, 208커밋 앞). 안정된 릴리스가 필요하면 npm 고정, 최신 데이터·기능(RTL, IME 안내, PySide6/Qt, UX 141)이 필요하면 Claude 플러그인·`gh skill install`로 `main`을 받고 변경 이력을 함께 확인하는 것이 현실적인 선택입니다.
- **한 번에 7개 스킬이 따라온다는 점을 회계처리하자.** 오케스트레이터와 별개로 claudekit 부가 스킬 6개(295파일·약 10.5 MB)가 설치되고, 그중 이미지 생성은 외부 유료 API 키를 씁니다. “내가 켠 것은 UI/UX 검색 스킬 하나”라는 기대와 실제 설치·컨텍스트·권한 범위를 맞춰 두는 것이 안전합니다.
- **README의 숫자보다 실제 데이터와 릴리스를 대조하자.** README·SKILL.md는 아직 “22 Tech Stacks”라고 적혀 있지만 `stacks/`에는 23개(pyside6-qss 포함)가 있고 검색도 됩니다. 최신 릴리스 노트(v2.15.0: 스타일 79, UX 119)와 `main`(스타일 80, UX 141)도 다릅니다. 이런 문서·릴리스·데이터의 시차는 빠르게 자라는 오픈소스에서 흔하므로, 글·도입 판단에는 “무엇을 기준으로 센 숫자인지”를 항상 붙이는 습관이 좋습니다.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요? 라이선스는?

저장소와 npm 패키지 `ui-ux-pro-max-cli` 모두 **MIT** 라이선스(저작권 2024 Next Level Builder)로 무료입니다. README에는 PayPal 후원 링크가 있고, 브랜드·로고·CIP·슬라이드 등 확장 기능을 묶은 유료 Premium 안내가 공식 사이트 [uupm.cc](https://www.uupm.cc/)에 있습니다. 다만 무료 저장소에도 부가 스킬 6개가 들어 있고, 그중 이미지 생성은 본인의 외부 AI API 키(유료일 수 있음)를 씁니다.

### Q. 어떤 코딩 에이전트에서 쓸 수 있나요?

CLI `--ai` 기준 **26개**를 지원합니다: Claude Code, Cursor, Windsurf, Antigravity, GitHub Copilot, Kiro, Roo Code, Codex CLI, Qoder, Gemini CLI, Trae, OpenCode, Continue, CodeBuddy, Droid(Factory), KiloCode, Warp, Augment, CodeWhale, ZCode, Kimi Code, MiniMax Code, Amazon Q Developer, OpenClaw, AutoClaw, Universal(`.agents/skills/`). 스킬 모드 자동 활성화는 Claude Code·Cursor·Windsurf·Antigravity·Codex CLI·Continue·Gemini CLI·OpenCode·Qoder·CodeBuddy·Droid·KiloCode·Warp·Augment·CodeWhale·ZCode·Kimi Code·MiniMax Code·Amazon Q Developer·OpenClaw·GitHub Copilot이고, Kiro·Roo Code·KiloCode는 `/ui-ux-pro-max` 슬래시 명령(워크플로 모드), Trae는 SOLO 모드에서 활성화됩니다.

### Q. 설치 방법을 한 줄로?

프로젝트 폴더에서 `npx ui-ux-pro-max-cli init --ai claude`입니다(전역 설치는 `npm install -g ui-ux-pro-max-cli` 후 `uipro init --ai claude`). Claude Code에서는 `/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill` 다음 `/plugin install ui-ux-pro-max@ui-ux-pro-max-skill`도 됩니다. `--global`을 붙이면 `~/.claude/skills/`에 설치됩니다.

### Q. Node.js와 Python이 꼭 필요한가요?

CLI 설치에는 **Node.js 18+·npm**이, 검색 스크립트에는 **Python 3.x**가 필요합니다. 검색 스크립트는 표준 라이브러리만 쓰고 추가 패키지를 설치하지 않으며 네트워크 호출도 하지 않습니다. README는 Python이 없으면 사람이 직접 설치하고, AI 에이전트는 임의로 소프트웨어를 설치하지 말고 사용자에게 묻도록 지시합니다.

### Q. npm CLI 설치와 Claude 플러그인 설치는 무엇이 다른가요?

npm CLI(`uipro init`)는 npm 패키지 **2.15.0**(2026-08-14 게시)에 번들된 데이터를 설치하고, Claude 플러그인·`gh skill install`은 저장소 **`main`**의 최신 파일을 가져옵니다. 2026-12-29 기준 `main`은 v2.15.0보다 208커밋 앞서 데이터가 더 많습니다(스타일 검색 79→80, UX 가이드라인 119→141, 스택 22→23, 모션 17→20). 안정된 릴리스가 좋으면 npm을 버전 고정해 쓰고, 최신 규칙이 필요하면 플러그인·`gh skill` 설치를 쓰세요.

### Q. 어떤 데이터가 들어 있나요?

`main`(2026-12-21 검증) 기준으로 스타일 89개(검색 80 = 활성 51 + 보충 29, 폐기 9), 제품 유형 194, 컬러 팔레트 194, 추론 프로필 194, 폰트 페어링 74, 승인 Google Fonts 1,934, 큐레이션 아이콘 105, 업스트림 Phosphor 아이콘 1,512, UX 가이드라인 141, 모션 프리셋 20, 차트 유형 25, 랜딩 패턴 34, 스택 23개 파일의 스택별 가이드라인 1,355개입니다. v2.15.0(및 npm 2.15.0)은 스타일 79·제품 192·UX 119·모션 17·스택 22·스택 가이드 1,260입니다.

### Q. `--design-system`은 정확히 무엇을 해 주나요?

제품 유형·스타일·컬러 팔레트·랜딩 패턴·폰트 페어링을 다섯 갈래로 검색하고 194개 추론 규칙을 적용해 **패턴, 스타일, 색상 역할(primary·secondary·accent·background 등), 타이포, 핵심 효과, 피해야 할 안티패턴, 납품 전 체크리스트**를 출력합니다. `--persist`로 `MASTER.md`·페이지 오버라이드를 저장하고, `--tokens dtcg`·`--tokens css`로 토큰 파일, `--preview`로 미리보기 HTML, `--variance`·`--motion`·`--density`로 톤을 조절합니다. 새 프로젝트·페이지의 시각 방향을 정할 때 쓰고, 컴포넌트 하나의 버그는 `--domain`이나 `--stack` 검색이 더 적합합니다.

### Q. 지원하는 기술 스택은 몇 개인가요?

데이터와 검색 엔진 기준 **23개**입니다: React, Next.js, Vue, Nuxt.js, Nuxt UI, Svelte, Astro, Angular, HTML+Tailwind, shadcn/ui, Three.js, Laravel, SwiftUI, Jetpack Compose, Flutter, React Native, JavaFX, WPF, WinUI, UWP, Avalonia, Uno Platform, PySide6/Qt(`pyside6-qss`). README의 기능 목록·SKILL.md 목록은 아직 22개로 적혀 있지만, 실제 `stacks/` 폴더와 `search.py --stack pyside6-qss`는 23번째 스택을 지원합니다.

### Q. 한국어 UI에도 쓸 수 있나요?

한국어 README(`README.ko.md`)가 있고, UX 가이드라인에는 **한국어 입력기(IME) 조합 중 Enter 처리**를 다룬 `docs/ime-composition.md`가 포함됩니다(한·일·중 입력기 공통). 검색 별칭은 중국어·일본어·대만어·브라질 포르투갈어가 추가됐지만, 한국어 쿼리 별칭은 소스에서 확인되지 않았습니다(2026-12-29 `core.py` 확인). 한국어로 물어보면 에이전트가 영어 키워드로 바꿔 검색하는 식으로 쓰는 것이 안전합니다.

### Q. RTL(아랍어·히브리어 등) 인터페이스도 다루나요?

네. `--domain style` 또는 `--domain product`에 `--rtl`을 붙이면 각 행의 `rtl_level`(full·partial·caveats)으로 필터링합니다. `--rtl=full`은 거울 반전만으로 안전한 항목만, `--rtl`만 주면 모든 등급을 등급 태그와 함께 보여 줍니다. `--design-system`·`--stack`과는 같이 쓸 수 없습니다.

### Q. 검색 결과가 앱 UI를 자동으로 고쳐 주나요?

아니요. UI UX Pro Max는 **설계 추천과 구현 가이드**를 줄 뿐이고, 코드 수정은 에이전트가 그 가이드를 읽고 수행합니다. README는 “검색 결과는 디자인 가이드이며 앱을 자동으로 다시 쓰지 않는다”고 명시하고, SKILL.md는 결과를 추천으로 다루고 검증되지 않은 출력은 저장하지 말라고 지시합니다. 실제 반영 뒤에는 대비·키보드 포커스·반응형·다크 모드를 직접 검증하세요.

### Q. 보안·프라이버시 측면에서 무엇을 조심해야 하나요?

첫째, 스킬은 제3자 지침이므로 설치 전에 SKILL.md·스크립트를 검토하고 버전을 고정하세요. 둘째, 부가 스킬(`design`)의 로고·아이콘·CIP 이미지 생성은 `GEMINI_API_KEY` 등 본인 API 키로 외부 유료 API를 호출하고 프로젝트 `.env`·`~/.claude/.env`의 키를 읽으므로, 원하지 않으면 키를 두지 마세요. 셋째, `--preview` HTML은 Google Fonts를 네트워크로 불러옵니다. 넷째, npm `2.15.0`은 `main`보다 208커밋 뒤처져 있고 보안 수정은 최신 릴리스·`main`만 받는다고 `SECURITY.md`가 밝힙니다. 2026-12-29 기준 공개 보안 권고는 0건입니다.

### Q. 만든 사람과 유지보수는 어떤가요?

NextLevelBuilder(`skill.json` 작성자, `uupm.cc`)가 만들었고, 기여자 REST API 기준 이름 있는 계정 158개 + 익명 3명(총 161명)이 커밋했습니다. 상위 기여자는 `viettranx`(55커밋), `mrgoonie`(48), `clark-cant`(17)이고 1커밋 기여자가 109명입니다. `main` 누적 커밋은 422개, 2026년 12월에만 90커밋이 들어왔지만 릴리스는 8월 이후 없습니다. 열린 이슈 70개·열린 PR 174개로 적체가 있는 편이라, 버그 수정이 npm 릴리스까지 오래 걸릴 수 있습니다.

### Q. 아쉬운 점이나 한계는 무엇인가요?

- **릴리스 간극**: 최신 릴리스 `v2.15.0`(2026-08-14) 이후 `main`에 208커밋이 쌓였지만 npm에는 반영되지 않았습니다. 설치 방식에 따라 데이터가 다릅니다.
- **문서 숫자 불일치**: README·SKILL.md는 스택을 22개로 적지만 실제 데이터는 23개, v2.15.0 릴리스 노트 숫자(스타일 79·UX 119)와 `main`(스타일 80·UX 141)도 다릅니다.
- **부가 스킬 6개가 함께 설치됨**: 295파일·약 10.5 MB, 7개 스킬 설명이 컨텍스트를 차지합니다. 이미지 생성은 외부 API 키·비용이 필요합니다.
- **이슈·PR 적체**: 열린 PR 174개(가장 오래된 #118은 2026-01-22), 최신 이슈 #889·#887·#883 등 CLI·생성기 버그가 남아 있습니다.
- **추천의 한계**: 업종 평균에 맞춘 출발점이라 브랜드 고유 전략이나 실제 사용성 테스트를 대신하지 못합니다. 한국어 쿼리 별칭은 없습니다.
- **English-first 문서**: README 한국어 번역은 있지만 스크립트·데이터·릴리스 노트·이슈는 영어이고, 이 글의 한국어 설명은 2026-12-29 기준 문서를 옮긴 것입니다.

## 원문 및 관련 링크

- GitHub 저장소: [https://github.com/nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) · [README.md](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/README.md) · [README.ko.md](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/README.ko.md) · [skill.json](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/skill.json) · [SECURITY.md](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/SECURITY.md) · [LICENSE](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/LICENSE) · [CLAUDE.md](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/CLAUDE.md) · [docs/INSTALL.md](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/docs/INSTALL.md) · [docs/ime-composition.md](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/docs/ime-composition.md)
- 스킬·데이터: [.claude/skills/ui-ux-pro-max/SKILL.md](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/.claude/skills/ui-ux-pro-max/SKILL.md) · [references/quick-reference.md](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/.claude/skills/ui-ux-pro-max/references/quick-reference.md) · [references/pro-rules.md](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/.claude/skills/ui-ux-pro-max/references/pro-rules.md) · [data/styles.csv](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/src/ui-ux-pro-max/data/styles.csv) · [data/ux-guidelines.csv](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/src/ui-ux-pro-max/data/ux-guidelines.csv) · [data/catalog-summary.json](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/src/ui-ux-pro-max/data/catalog-summary.json) · [data/data-provenance.json](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/src/ui-ux-pro-max/data/data-provenance.json) · [data/stacks](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/main/src/ui-ux-pro-max/data/stacks)
- CLI·배포: [cli/package.json](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/cli/package.json) · [cli/src/commands/init.ts](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/cli/src/commands/init.ts) · [npm ui-ux-pro-max-cli](https://www.npmjs.com/package/ui-ux-pro-max-cli) · [공식 사이트 uupm.cc](https://www.uupm.cc/) · [릴리스 v2.15.0](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/releases/tag/v2.15.0) · [전체 릴리스](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/releases) · [이슈 #889](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/issues/889) · [이슈 #887](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/issues/887) · [이슈 #883](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/issues/883)
- 보안: [취약점 비공개 신고](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/security/advisories/new) · [.github/workflows/refresh-catalogs.yml](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/.github/workflows/refresh-catalogs.yml)
- 관련 글: [오픈소스 추천 카테고리](/category/github-picks/) · [impeccable — AI 슬롭 UI 디자인 어휘](/impeccable-design-vocabulary-coding-agent/) · [oh-my-design.kr — 621곳의 DESIGN.md 아카이브](/oh-my-design-621-design-md-archive/) · [google-gemini/demolab — Gemini 팀 에이전트 스킬 4종](/google-gemini-demolab-agent-skills/) · [garrytan/gstack — 코딩 에이전트 스킬 세트](/garrytan-gstack-agent-shipping-kit/) · [affaan-m/ECC — 에이전트 하네스 시스템](/affaan-m-ecc-agent-harness-system/) · [mattpocock/skills — 실제 엔지니어용 스킬](/mattpocock-skills-for-real-engineers/) · [VoltAgent/claude-code-skills — 1,800+ 스킬 디렉터리](/claude-code-skills-directory/) · [무료 자기계발 사이트 Top 5](/free-self-improvement-sites-top5/) · [무료 교육 사이트 19곳](/free-learning-education-sites-19/)

> 기준: 저장소 메타데이터(별 175,384 · 포크 18,163 · 구독자 644 · `open_issues_count` 244 = 열린 이슈 70 + 열린 PR 174 · 이슈 누적 261(열린 70 + 닫힌 191) · PR 누적 609(열린 174 + 닫힌 435) · 기여자 REST API 161명(이름 있는 계정 158 + 익명 3) · 생성 2025-11-30 20:36 KST · 최근 푸시 2026-12-29 13:06 KST · 기본 브랜치 `main` · 누적 커밋 422개 · 최신 커밋 `c5bf3c9` 2026-12-29 13:06 KST · 릴리스 41개·태그 49개·브랜치 17개 · 최신 릴리스 `v2.15.0` 2026-08-14 02:10 KST · 가장 오래된 릴리스 `v1.0.0` 2025-12-02 21:11 KST · v2.15.0 이후 `main` 208커밋 앞(449개 파일, +47,908/−3,835) · 저장소 크기 9,370 KB · 파일 824개 · GitHub 언어 Python 2,291,498 B(82.2%) + TypeScript 234,358 B(8.4%) + JavaScript 159,748 B(5.7%) + HTML 93,308 B(3.3%) + Shell 9,787 B(0.4%) + CSS 414 B · MIT · 주제 19개 · 조회 2026-12-29 21:24 KST GitHub API 기준). 데이터 카탈로그 수치는 같은 날 클론한 `main`(커밋 `c5bf3c9`)의 CSV 행 수와 `catalog-summary.json`(2026-12-21 검증) 기준이며, npm `ui-ux-pro-max-cli` 2.15.0 패키지의 데이터는 v2.15.0 기준(스타일 79·제품 192·UX 119·모션 17·스택 22·스택 가이드 1,260)으로 다릅니다. OpenGraph 카드(Contributors 170 · Issues 70 · Stars 175k · Forks 18k)는 스냅샷으로 실측과 차이가 있습니다.
