---
layout: post
title: "[오픈소스 추천] google-gemini/demolab — Gemini 팀이 공개한 데모·프론트엔드·리서치 에이전트 스킬 4종 (★ 11,351 · Apache-2.0)"
description: "Gemini 팀이 데모 제작에 쓰는 에이전트 스킬 4종(딥리서치·프론트엔드 디자인·4K 패럴랙스·리서치 시각화). Claude Code·Cursor·Codex 설치법, 구글 자체 평가 수치 해석, 요구 사양과 보안 주의점을 정리합니다."
date: 2026-12-28 11:04:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "GeminiDemoLab", "AgentSkills", "Gemini", "NanoBanana", "ClaudeCode"]
image:
  path: /images/demolab-og.png
  alt: "google-gemini/demolab GitHub OpenGraph 카드 — Skills, prompts, and scripts used to build and reproduce Gemini model demos — Contributors 4 · Issues 4 · Stars 11k · Forks 696, 구글 G 로고"
permalink: /google-gemini-demolab-agent-skills/
---

에이전트 스킬(Skills)은 이제 "각자 만드는 도구"를 넘어 **모델을 만드는 팀이 직접 쓰는 작업 지침**이 공개되는 단계로 오고 있습니다. [google-gemini/demolab](https://github.com/google-gemini/demolab)(Gemini DemoLab)은 Gemini 팀이 데모·앱·리서치 보고서를 만들 때 쓰는 스킬·프롬프트·스크립트를 모아 공개한 저장소입니다. 규모는 작습니다. `SKILL.md` 4개, 스크립트 3개, 라이선스 문서까지 해도 62 KB입니다. 그런데 내용은 꽤 묵직합니다. 딥리서치 오케스트레이션, 웹 인터페이스 디자인 지침, 4K 패럴랙스 스토리 사이트 파이프라인, 리서치 결과의 시각화가 각각 **별도의 스킬**로 들어 있고, Claude Code·Cursor·OpenAI Codex·Antigravity·Vercel skills CLI·Context7에서 설치하는 경로를 모두 제공합니다.

저장소 소개문은 한 줄로 이렇습니다. **“Skills, prompts, and scripts used to build and reproduce Gemini model demos”** — Gemini 모델 데모를 만들고 재현하는 데 쓰는 스킬·프롬프트·스크립트라는 뜻입니다. 2026-10-20에 저장소가 열린 뒤 두 달 남짓 동안 스킬이 하나씩 추가됐고, 이 글을 쓰는 **2026-12-28 11:17 KST** 기준 별 **11,351**개 · 포크 **701**개 · 기여자 4명을 기록 중인 Apache-2.0 저장소입니다.

> **이미지 안내**: 맨 위 대표 이미지는 저장소의 GitHub OpenGraph 카드(`1200×600`)를 Chirpy 대표 박스 비율(40:21)에 맞춰 위아래에 흰 여백 15px씩을 넣어 `1200×630`으로 만든 것입니다. 카드에는 `google-gemini/demolab`, 저장소 설명(“Skills, prompts, and scripts used to build and reproduce Gemini model demos”), 구글 G 로고, 그리고 `Contributors 4 · Issues 4 · Stars 11k · Forks 696`이 찍혀 있습니다. 이 카드 속 숫자는 스냅샷이라 아래 표의 API 실측(★ 11,351 · 포크 701 · 열린 이슈 4 + 열린 PR 9)과는 조금 다릅니다. 카드의 **Issues 4**는 실제 열린 이슈 4건과 일치하고, API의 `open_issues_count` 13은 거기에 **열린 Pull Request 9건**이 합산된 값입니다.

## 3줄 핵심 요약

- **Gemini 팀이 만든 에이전트 스킬 4종**: ① `deep-research`(병렬 서브에이전트 멀티에이전트 리서치와 출처 인용 보고서) ② `gemini-frontend-design`(웹 인터페이스 시각 방향·첫 화면·타이포·이미지·모션·금지 패턴·납품 전 검수 체크리스트) ③ `nano-banana-parallax`(Gemini Nano Banana 3의 투명 PNG와 Node.js·Playwright 파이프라인으로 만드는 스크롤 구동 4K 2.5D 패럴랙스 스토리 사이트) ④ `research-visuals`(검증된 근거를 HTML/SVG·Nano Banana 3로 도식·차트·해부도·지도로 바꾸는 딥리서치 동반 스킬). ★ **11,351** · 포크 **701** · 열린 이슈 **4** + 열린 PR **9**(`open_issues_count` 13) · **Apache-2.0** · 릴리스·태그 없음 · `main` 커밋 **12개** · 기여자 **4명** · 플러그인 버전 표기 1.3.0.
- **앞의 두 스킬은 프롬프트만, 뒤의 두 스킬은 스크립트·API 키가 필요**: `deep-research`(2,286바이트, 22줄)와 `gemini-frontend-design`(15,982바이트, 246줄)은 `SKILL.md` 한 파일에 코드가 없습니다. `nano-banana-parallax`(26,663바이트, 460줄)는 **Node.js 22 이상**과 `sharp`·`@google/genai`·Playwright(Chromium)를 쓰는 자산 파이프라인 `layer_pipeline.mjs`·`qa_capture.mjs`가 있고, `research-visuals`(4,852바이트, 31줄)는 Python 3 표준 라이브러리만 쓰는 `nb3.py`가 **`GEMINI_API_KEY`** 로 Gemini Interactions API를 호출합니다. 설치 경로는 Vercel skills CLI·Context7·Antigravity·Claude Code·Cursor·Codex, 그리고 플러그인 버전 표기는 **1.3.0**입니다.
- **평가 수치는 구글 자체 블라인드 평가이고, 공식 지원 제품이 아닙니다**: README의 "90%", "67% / 75%", "78/80(97.5%)"는 모두 **구글이 Gemini 4 모델로 수행한 자체 블라인드 평가** 결과이며 독립 재현이나 제3자 검증이 아닙니다. README 맨 아래에는 **"구글의 공식 지원 제품이 아니며 Google 오픈소스 소프트웨어 취약점 신고 포상(OSS VRP) 대상에서도 제외"** 라고 명시돼 있습니다. 릴리스·태그가 없어 버전은 커밋 해시로 고정하고, Antigravity 24KB 잘림(#6 PR) · README 실행 사전조건 누락(#14 이슈) 같은 미병합 이슈도 함께 보고 도입하세요.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [google-gemini/demolab](https://github.com/google-gemini/demolab) · 설명 “Skills, prompts, and scripts used to build and reproduce Gemini model demos” · 기본 브랜치 `main` · **2026-10-20 19:05 KST** 생성 · 저장소 크기 **62 KB** · 플러그인 이름 `demolab`(표시 이름 `Gemini DemoLab`) · 플러그인 버전 **1.3.0** · 하위 레지스트리 매니페스트 `.claude-plugin` · `.codex-plugin` · `.cursor-plugin` · `.agents/plugins` · 남아 있는 `add-*` 브랜치 4개(`add-deep-research`, `add-gemini-frontend-design`, `add-nano-banana-parallax`, `add-research-visuals`) |
| 별 · 포크 · 이슈 | ★ **11,351** · 포크 **701** · 구독자 **35** · `open_issues_count` **13** = **열린 이슈 4 + 열린 PR 9** · 기여자 **4명**(`genevieve-h` 5커밋 · `philschmid` 5커밋 · `ASCCJR` 1커밋 · `bebechien` 1커밋) · Discussion 비활성 — 2026-12-28 11:17 KST GitHub API 조회 기준. 같은 날 11:04 KST 조회 때는 ★ 11,342 · 포크 700이었습니다 |
| 릴리스 · 커밋 | **릴리스 0 · 태그 0**(버전 고정은 커밋 해시로) · `main` 커밋 **12개** · 최신 커밋 `19edd06`(**2026-12-25 00:00 KST**, “Merge pull request #12 from ASCCJR/fix/deep-research-match-user-language”) · 최근 푸시 **2026-12-25 00:00 KST** — 최근 사흘간 새 커밋·새 릴리스 없음 |
| 언어 · 라이선스 | GitHub 언어 통계는 **JavaScript 42,498 B**(`nano-banana-parallax`의 `layer_pipeline.mjs` 28,238 B + `qa_capture.mjs` 14,260 B) · **Python 6,066 B**(`research-visuals/scripts/nb3.py`)입니다. 여기에 GitHub 언어 통계에 잡히지 않는 **스킬 지침서** `SKILL.md` 4개 합계 **49,783 B**와 참고 문서 2개(18,290 B)가 함께 있습니다. **Apache-2.0**(스크립트에 `Copyright 2026 Google LLC`, `SPDX-License-Identifier: Apache-2.0` 헤더) |
| 스킬 4종 구성 | `skills/deep-research/SKILL.md`(2,286 B · 22줄) · `skills/gemini-frontend-design/SKILL.md`(15,982 B · 246줄) · `skills/nano-banana-parallax/`(SKILL.md 26,663 B · 460줄 + `references/prompt-recipes.md` 10,308 B + `scripts/layer_pipeline.mjs` 28,238 B + `scripts/qa_capture.mjs` 14,260 B + `package.json`·`package-lock.json` 37,898 B) · `skills/research-visuals/`(SKILL.md 4,852 B · 31줄 + `references/nano-banana-3.md` 7,982 B + `scripts/nb3.py` 6,066 B) |
| 요구 사양 | `deep-research`·`gemini-frontend-design`: **없음**(프롬프트 전용, 스크립트·의존성·API 키 없음) · `nano-banana-parallax`: **Node.js ≥ 22.0.0** · `@google/genai` ^3.8.0 · `sharp` ^0.35.6 · `playwright` ^1.52.0 + `npx playwright install chromium` · **`GEMINI_API_KEY` 또는 `GOOGLE_API_KEY`** · 기본 이미지 모델 `gemini-nano-banana-3`(환경 변수 `GEMINI_IMAGE_MODEL`로 변경) · `research-visuals`: HTML→PNG 렌더용 **Chrome(헤드리스)** · 이미지 모드에서 Python 3 + **`GEMINI_API_KEY`**(표준 라이브러리만 사용) |
| 만든 곳 | GitHub 조직 [google-gemini](https://github.com/google-gemini). 매니페스트의 저자는 **Google**, 저장소 `CODEOWNERS`는 `@philschmid` · `@osanseviero` · `@fofr` · `@markmcd`. README는 **“구글 공식 지원 제품이 아님 · Google OSS VRP 대상 제외”** 를 명시합니다 |

> **숫자 이야기**: 공식 OpenGraph 카드에는 **Contributors 4 · Issues 4 · Stars 11k · Forks 696** 이 찍혀 있습니다. 11:17 KST API 실측과 맞는 값은 Contributors 4와 Issues 4(열린 이슈만)이고, 별은 11k로 반올림돼 실제 11,351과 다르며, 포크는 701로 5개 늘었습니다. 별 수는 이 글을 쓰는 13분 동안에도 11,342에서 11,351로 9개 늘었을 만큼 빠르게 움직이니, 아래 표와 이 글의 숫자는 **조회 시점의 스냅샷**으로 보세요. `open_issues_count` 13은 이슈와 PR을 합친 값이라 열린 이슈 목록과 열린 PR 목록을 따로 받아 셌습니다: **이슈 4건(#19, #17, #14, #4) + PR 9건(#18, #16, #15, #13, #11, #9, #7, #6, #3)**. 참고로 #19는 `[phantomstars] Automated fake-engagement analysis` 라는 자동 게시글 형태의 이슈이고, 실제 기능·문서 이슈는 #17·#14·#4 세 건입니다.

## 프로젝트 소개: 한 저장소에 담긴 네 갈래 스킬

README는 스킬을 **"코딩 에이전트에게 작업에 딱 필요할 때 재사용 가능한 수법(craft)·디자인 방향·워크플로 지침을 주는 가벼운 기법"** 으로 소개하며, [agentskills.io](https://agentskills.io/)를 함께 연결합니다. 이 저장소의 스킬들은 "코딩 방법론"보다 **결과물의 그럴듯함**에 초점이 있습니다. 리서치의 근거 추적, 웹 화면의 시각적 방향, 스크롤 스토리 사이트의 깊이감, 보고서 속 시각물의 밀도가 각각의 목표입니다.

### 스킬 4종 한눈에

| 스킬 | 무엇을 하는가 | 파일 크기 | 실행 코드 | 핵심 요점(저장소 문서 기준) |
| :--- | :--- | :--- | :--- | :--- |
| [`deep-research`](https://github.com/google-gemini/demolab/blob/main/skills/deep-research/SKILL.md) | 복합 주제를 **병렬 서브에이전트**로 조사해 1차 출처를 검증하고 인용 보고서로 합성 | 2,286 B · 22줄 | 없음(프롬프트 전용) | 광범위 조사·다각도 분석·비교용, **단순 사실 조회에는 쓰지 말 것**. 넓은 주제는 겹치지 않는 3~5개 하위 질문(느린 모델·많은 추론 모델은 2~3개)으로 나눠 `research` 서브에이전트에 각 **8~12회** 검색·도구 호출 예산 부여, 라이브·인증 페이지 전체 열람이 필요하면 `browser` 사용, 막힌 트랙은 취소, 고위험·데이터 많은 보고서만 별도 검증 서브에이전트, 최종 보고서에 **인라인 인용·2문장 요약·Unresolved 절**, 사용자 언어로 작성(영어는 Simplified Technical English) |
| [`gemini-frontend-design`](https://github.com/google-gemini/demolab/blob/main/skills/gemini-frontend-design/SKILL.md) | 웹사이트·웹 앱의 **시각 방향·첫 화면·타이포·이미지·모션·복사 규칙·납품 전 검수** | 15,982 B · 246줄 | 없음(프롬프트 전용) | 5장 구성: ① 시각 방향(베이지+테라코타, 다크+네온 같은 상투구를 피하고 주제의 실제 재료에서 팔레트를 끌어내기) ② 첫 화면 형식(뉴스·블로그·대시보드·문서·도구는 **히어로 배너 없이** 본문부터, 랜딩은 좌우 50/50 분할 금지) ③ 아트 디렉션 이미지(`generate_image`·상대 경로·화면 비율 일치)와 140~240ms 모션·`prefers-reduced-motion` ④ 피할 UI·카피 패턴(eyebrow kicker, 장식 배지·칩, 버튼 벽, 카드 속 카드, 가짜 상태 표시, `transition: all`, 장식적 번호 `01·02`) ⑤ 납품 전 체크리스트와 **데스크톱 + 390×844 모바일 스크린샷 직접 검수** |
| [`nano-banana-parallax`](https://github.com/google-gemini/demolab/blob/main/skills/nano-banana-parallax/SKILL.md) | **스크롤 구동 4K 2.5D 패럴랙스 스토리텔링 사이트**를 5단계로 설계·자산 생성·구현·검증 | 26,663 B · 460줄 + 참고 문서 + 스크립트 2개 | Node.js ≥ 22 · `@google/genai`·`sharp`·Playwright · `GEMINI_API_KEY` | 5~6개 장면(풀블리드 오프닝 커버 + 미들 3개 이상 + 피날레), 첫 화면은 표지처럼 큰 제목·상단 바 없음, 장면마다 **최대 3개 실깊이 레이어**(`z-scene`·`z-mid`·`z-near`), `16:9` 공용 컨테이너·**3840×2160 WebP**, Nano Banana 3의 **네이티브 투명 PNG**(`background: transparent`)로 잘라낸 앞 레이어, `layer_pipeline.mjs`로 생성·RGBA 정리·알파 검사, `qa_capture.mjs`로 여러 뷰포트 캡처와 **픽셀 WCAG 대비 자동 검사**(본문·작은 글씨 ≥ 4.5:1, 큰 표시 글자 ≥ 3.0:1, 하위 15% 픽셀·하단 30% 마지막 줄까지) |
| [`research-visuals`](https://github.com/google-gemini/demolab/blob/main/skills/research-visuals/SKILL.md) | 검증된 근거를 **차트·다이어그램·하드웨어 해부도·편집/과학 일러스트·지도**로 시각화 | 4,852 B · 31줄 + 참고 문서 + `nb3.py` | Chrome 헤드리스 렌더 · 이미지 모드에서 Python 3 + `GEMINI_API_KEY` | **텍스트만 원하면 시각물 0개**, 텍스트 중심 주제는 0~2개, 그 밖에는 서로 다른 계열 2~4개. **표·스펙 매트릭스는 PNG가 아니라 네이티브 Markdown/HTML**. 차트·정확한 데이터·타임라인·소프트웨어 흐름은 **외부 URL·matplotlib 없이 standalone HTML + 인라인 CSS/SVG**를 써서 Chrome 헤드리스 2배율(`--force-device-scale-factor=2`, 960×640)로 캡처. 해부도·지도·일러스트는 Nano Banana 3로 투명 컷아웃을 만들고 **글자는 HTML로**, 불필요한 요소를 빼는(subtractive) 방향으로 다듬고 최종 PNG를 전부 눈으로 검수 |

### `deep-research`: 리서치를 "한 명의 리드"처럼 오케스트레이션

`deep-research`의 본문은 5단계 워크플로로 짧게 정리돼 있습니다. ① **방향 잡기** — 주제가 진짜 애매할 때만 범위를 묻고, 낯선 주제면 빠른 검색 한 번으로 판을 파악합니다. ② **병렬 수집** — `research` 서브에이전트에 서로 다른 각도·시간 범위·출처 범위와 **8~12회**의 검색·도구 호출 예산을 주고 동시에 띄웁니다. 서브에이전트 도구가 없으면 직접 검색 트랙을 실행합니다. ③ **1차 출처 우선** — 검색 스니펫이 아니라 원문에서 주장을 확인하고, 핵심 숫자는 정확한 인용이나 원시 출력을 남기며, 예산이 다하면 무한 반복 대신 **부분 검증 결과와 남은 공백**을 반환하게 합니다. ④ **공백 해소·느린 작업자 정리** — 대부분이 끝났는데 한 트랙이 멈춰 있으면 취소하고 넘어가며, 중요한 공백이 남을 때만 한 번 더 확인합니다. ⑤ **합성** — 세션 아티팩트 디렉터리가 있으면 파일로, 없으면 응답으로 보고서를 쓰고 인라인 인용과 2문장 톱라인, 출처가 충돌하거나 빠진 데이터가 있으면 짧은 Unresolved 절을 붙입니다.

흥미로운 점은 이 스킬이 **"무엇을 하지 말라"** 는 말을 명시한다는 것입니다. 단순한 사실 조회에는 이 스킬을 쓰지 말라고 `description`에 적어 두었고, 느린 모델·추론 모델에서는 하위 질문을 2~3개로 줄이라고 합니다. 최근 저장소 이력에서도 이 스킬의 언어 처리가 조정됐습니다: 원래 영어를 쓸 때 Simplified Technical English를 강제하던 부분을 **사용자의 언어를 따르도록** 고치는 PR #12가 2026-12-24에 병합돼(#8 이슈 종결) 최신 커밋이 됐습니다.

### `gemini-frontend-design`: "AI 슬롭"을 막는 긴 지시서

README는 이 스킬을 **"모델마다 고유한 디자인 버릇이 있다"** 는 전제로, Gemini 4 모델의 프론트엔드 디자인에서 최선을 끌어내려고 쓴 스킬이라고 소개합니다. 실제 문서는 일반적인 "예쁘게 만들어" 안내와 성격이 다릅니다. 대표적인 문장을 옮기면 이렇습니다.

- "강한 웹 디자인은 **거부할 수 없는 시각적 관점**에 약속하고, 페이지의 진짜 목적에 맞춘 첫 화면으로 시작하며, **타이포그래피·비례·색·이미지·모션**이 장식용 UI 크롬 대신 전체 경험을 끌고 가게 합니다."
- "모델들은 종종 따뜻한 베이지·크림에 러스트·테라코타를 짝지어 내놓거나(‘장인’, ‘공예’, ‘음식’, ‘따뜻한’ 같은 단어만 나와도) 어두운 슬레이트에 네온 보라 글로우로 갑니다. 과제가 요구하지 않았다면 **베이지·다크 네온 밖의 넓은 색 스펙트럼을 탐색**하세요."
- "본문 글자 크기는 **최대 3단계**로 묶고, 글꼴은 **최대 2종**, 접기 위쪽에 13px 미만 글자는 두지 않습니다. 본문 단락과 목록은 같은 크기로 둡니다."
- "섹션은 `<h1>`/`<h2>`로 **바로 시작**합니다. 눈썹(kicker) 라벨, 모양을 불문한 장식 배지·칩, `01`/`02` 번호, 가짜 `LIVE` 점·`SCROLL` 큐, 이모지 남발을 쓰지 않습니다."

그리고 마지막 장에는 네 가지 점검 항목을 담은 체크리스트와 "데스크톱 첫 화면·아래 접힌 섹션 + 390×844 모바일 스크린샷을 직접 보고 단 한 번의 집중 수정으로 고치라"는 지시가 있습니다. [impeccable](/impeccable-design-vocabulary-coding-agent/)(#14)처럼 별도 CLI·룰 엔진이 없고, **에이전트가 스스로 지켜야 할 디자인 계약**을 글로 적어 둔 방식입니다.

### `nano-banana-parallax`: 이미지 생성 모델의 '투명 PNG'를 2.5D 깊이로 쓰는 파이프라인

이 저장소에서 가장 공을 들인 스킬입니다. 목표는 3840×2160 레이어를 겹쳐 놓고 스크롤에 따라 레이어가 다른 속도로 움직이는 **자체 완결형 정적 사이트**입니다. 다섯 단계는 이렇습니다.

1. **장면부터 설계** — 5~6개 장면의 Shot·Sightline·Continuity 계획을 먼저 씁니다. 오프닝 커버는 상단 바를 숨긴 영화 타이틀처럼, 거대한 제목을 **배경 레이어와 앞쪽 실루엣 사이**에 끼워(z-샌드위치) 2.5D 깊이를 만듭니다. 장면마다 배경 히어로(`z-scene`), 아래·옆으로 걸쳐 나온 중경 피사체(`z-mid`), 렌즈 앞 프레임·창틀(`z-near`)의 **세 평면**과 글자가 앉을 조용한 여백(카피 포켓)을 계획합니다.
2. **주제 고유의 정체성·타이포·카피** — 이전 빌드의 레이아웃을 재사용하지 않고, 레퍼런스에서 **1문장 스타일 앵커**를 뽑은 뒤 폰트·카피를 정합니다. 저작권 안전을 위해 `--ref`에는 자신이 만든 4K 플레이트나 사용자가 소유한 소재만 넘깁니다.
3. **4K 자산을 레이어별로 생성·검사** — `scripts` 폴더에서 `npm install && npx playwright install chromium` 후 `layer_pipeline.mjs`로 `z-scene`을 불투명하게 생성하고, 그 원본을 `--ref`로 넘겨 `--background transparent`로 `z-mid`·`z-near`를 만든 뒤 `clean-rgba`·`inspect-alpha`로 RGBA 경계를 다듬고 검사합니다. **순차 생성(또는 최대 2개 동시)** 을 권고하며 4K 타임아웃·속도 제한을 피합니다. 이 단계에서 `@google/genai` SDK가 **`GEMINI_API_KEY`(또는 `GOOGLE_API_KEY`)** 를 환경 변수에서 읽습니다.
4. **스테이지 구현** — `position: fixed` 스테이지 + 스크롤 스페이서, 공용 16:9 컨테이너에 6~10% 오버스캔, 높이까지 반영한 `clamp()` 카피 스케일, 한 방향 전환 와이프, 최대 6개의 활성 4K 텍스처, `prefers-reduced-motion`과 굵은 포인터(coarse)에서 패럴랙스 끄기, 모든 상태를 스크롤 진행도 `p`의 **가역 함수**로 정의.
5. **뷰포트 검증과 픽셀 대비 QA** — `app.js`에 `?p=0..1`·`?screenshot=1`·`?reducedMotion=1` 훅을 넣고, `qa_capture.mjs`로 `1440×900`(16:10) · `1366×768`(짧은 16:9 노트북) · `390×844`(모바일) · `?reducedMotion=1` · 전환 경계 프레임을 캡처합니다. 데스크톱 두 뷰포트에서는 **WCAG 2.1 대비를 픽셀 단위로 자동 측정**해 본문·작은 글씨 4.5:1 미만, 큰 글씨 3.0:1 미만이면 실패로 종료합니다. `check-contrast` 단독 실행으로 특정 스크린샷만 검사할 수도 있습니다.

이미지 모델은 기본 **`gemini-nano-banana-3`** 이고(환경 변수 `GEMINI_IMAGE_MODEL`로 덮어쓰기), 문서는 Nano Banana 3를 **"네이티브 이미지 투명도를 가진 첫 Nano Banana 모델"** 로 설명합니다. `references/prompt-recipes.md`에는 스타일 앵커 예시와 장면별 프롬프트 패턴, 자주 겪는 문제 해결이 138줄로 붙어 있습니다.

### `research-visuals`: 표는 표로, 나머지는 '빼기' 중심 시각물로

`research-visuals`는 `deep-research`의 **동반 스킬**을 자처합니다. 핵심 원칙은 "검증된 근거에서 시작해 **하나의 여백 없는 주제를 원래 크기로 놓고, 걷어내면 이해가 깨질 때만** 틀을 더한다"는 절제입니다. 장르별로 만드는 방법이 나뉩니다.

- **표·스펙 매트릭스** → 항상 네이티브 Markdown/HTML. **PNG로 만들지 않습니다.**
- **차트·정확한 데이터·타임라인·소프트웨어 흐름** → 외부 URL·matplotlib 없이 standalone HTML + 인라인 CSS/SVG로 쓰고 Chrome 헤드리스로 2배율 PNG 캡처(이미지 도구나 `GEMINI_API_KEY`가 없을 때도 이 경로).
- **플랫 도식·UI 프레임·분류·공간 배치** → Nano Banana 3로 레이아웃 스케치를 잠깐 참고용으로만 뽑고, 실제 결과물은 HTML/SVG로 다시 그립니다. 정량 차트에는 쓰지 않습니다.
- **해부도·하드웨어 조립·라벨 있는 생물·인체** → 글자 없는 **투명 컷아웃**을 Nano Banana 3로 만들고, 평평한 HTML 캔버스 위에 늘리지 않고 올린 뒤 HTML 라벨과 가는 지시선을 여백에 답니다. 불투명 래스터 위에 글자를 얹지 않습니다.
- **지도·생물·자연과학** → Nano Banana 3로 직접 생성하되 이미지 안에는 짧은 라벨만. 정확한 위치가 중요하면 HTML/SVG 초안을 먼저 검증해 다듬습니다.

색은 리포트 전체에 **하나의 평평한 바탕**(기본 순백 `#FFFFFF`, 필요하면 쿨 그레이 `#F5F5F7`, 따뜻한 크림·베이지 금지), 잉크 `#111111`, 보조 텍스트 `#575B5F`, 헤어라인 `#D8DCE0`, 강조색 하나를 쓰고 카드 박스·그림자·그라데이션·장식용 배지·그림 번호·캔버스 안 출처 푸터를 금지합니다. 표본 통화 숫자는 `tabular-nums`, 아래첨자·위첨자는 유니코드로 씁니다.

이 스킬에는 **Python 3 표준 라이브러리만으로 된 보조 CLI `scripts/nb3.py`** 가 들어 있습니다. 모드는 `generate`, `transparent`, `svg`, `restyle`, `upscale` 다섯 가지이고, 호출 대상은 `gemini-nano-banana-3` 모델입니다. API 계약을 적어 둔 `references/nano-banana-3.md`는 엔드포인트 `POST https://generativelanguage.googleapis.com/v1beta/interactions`, 헤더 `x-goog-api-key`·`Api-Revision: 2026-05-20`, 허용 비율 14종(`16:10`은 400 오류라 기본 `3:2`), `image_size` `1K/2K/4K/8K`, `thinking_level` `minimal/medium/high`, 투명 배경은 `image/png` 필수 같은 실전 함정을 정리합니다.

### 성능 수치는 '구글 자체 블라인드 평가'입니다

README의 "Performance" 절에는 눈길을 끄는 숫자들이 있습니다. 그러나 이 숫자들은 모두 **구글이 자사 모델(Gemini 4)로 수행한 자체 블라인드 평가** 결과입니다. 독립 연구실 재현이나 제3자 벤치마크가 아닙니다. 읽는 방법을 정리하면 이렇습니다.

| 스킬 | README가 주장하는 수치 | 평가 방식(README 문구 기준) | 읽을 때 주의할 점 |
| :--- | :--- | :--- | :--- |
| `deep-research` | 심사자(judges)가 스킬로 만든 결과를 **90% 초과**로 선호 | Gemini 4 모델로 "수백 번의 블라인드 평가" | 비교 대상(스킬 없이 만든 결과)과 질문 세트·심사자 구성이 공개되지 않음 |
| `gemini-frontend-design` | 스킬 없이 만든 프론트엔드 디자인 대비 **67%**, **"인기 있는 제3자 프론트엔드 디자인 스킬"** 대비 **75%** 선호 | 구글 평가 결과 | 제3자 스킬의 이름·버전이 밝혀지지 않음. 평가 대상 모델도 Gemini 4 |
| `nano-banana-parallax` | (수치 없음) 레이아웃 일관성·주제 가림 없음·WCAG 대비·Playwright 자동 QA를 "광범위하게 테스트" | 자체 테스트 설명 | 수치가 아니라 절차 설명. 실제 품질은 프로젝트와 모델에 따라 달라짐 |
| `research-visuals` | 40개 주제 블라인드 **멀티모달 AI 심사**에서 `deep-research` 단독(Mermaid 렌더) 대비 **78/80 지시 비교 승**(맞바꾼 쌍 38-0-2, 승률 97.5%). 이전 57줄 버전 대비 39개 주제에서 **54-17-7**(맞바꾼 쌍 24-6-9). DeepSearchQA 하위 집합 정확도 **5/5(100%)**, 텍스트 전용 요청에는 시각물 **0개** | Gemini 4 기반 블라인드 멀티모달 AI-judge | 심사자가 AI이고, 이전 버전·Mermaid 대조군 중심의 자사 비교. "텍스트 전용 0개"처럼 지침 준수 여부는 유용한 신호 |

> **정리**: "구글이 Gemini 4로 직접 블라인드 평가했고 그 결과가 좋았다"는 것은 이 스킬들을 써 볼 만한 근거가 됩니다. 다만 **마케팅 숫자로 인용하거나 사내 도입 심사 근거로 쓰기 전에는 본인 업무 샘플로 직접 비교**하는 편이 안전합니다. 같은 글에서 이 블로그가 다룬 [impeccable](/impeccable-design-vocabulary-coding-agent/) 같은 제3자 디자인 스킬이 어떤 평가에 포함됐는지는 README에 적혀 있지 않습니다.

### 패키징: 한 저장소, 여러 에이전트 플러그인 형식

이 저장소의 또 다른 볼거리는 **같은 스킬 폴더를 여러 코딩 에이전트 생태계의 플러그인 형식으로 동시에 포장**해 둔 점입니다.

| 파일 | 내용 |
| :--- | :--- |
| `plugin.json` | 이름 `demolab`, 표시 이름 `Gemini DemoLab`, 버전 **1.3.0**, 저자 Google, 라이선스 Apache-2.0, 키워드 16개(`gemini`, `deep-research`, `research-visuals`, `frontend-design`, `nano-banana`, `parallax`, `storytelling`, `skills` 등) |
| `.claude-plugin/plugin.json` · `marketplace.json` | Claude Code용. `marketplace.json`은 `name: demolab`, 플러그인 `demolab`의 `source: "./"`. README의 `/plugin marketplace add google-gemini/demolab` → `/plugin install demolab@demolab` 순서와 맞물립니다 |
| `.codex-plugin/plugin.json` | OpenAI Codex용. `"skills": "./skills"` 경로 지정 |
| `.cursor-plugin/plugin.json` | Cursor용. 역시 `"skills": "./skills"` |
| `.agents/plugins/marketplace.json` | Antigravity용 레지스트리 매니페스트(`displayName: Gemini DemoLab`, 정책 `installation: AVAILABLE`, `authentication: ON_INSTALL`, 분류 `Developer Tools`) |
| `CONTRIBUTING.md` | Google CLA 서명, Google 오픈소스 커뮤니티 가이드라인, 새 스킬은 `skills/<name>/SKILL.md`(필수 frontmatter `name`·`description`)로 추가, 선택으로 `README.md`·`scripts/`, 모든 제출은 PR과 승인 리뷰 최소 1개, Apache-2.0 저작권 헤더, 공개 Gemini API만 사용, 비밀·내부 참조 금지 |
| `.github/CODEOWNERS` | `@philschmid` · `@osanseviero` · `@fofr` · `@markmcd` |

### 만들어진 순서(커밋 12개)

짧은 이력이지만 어떤 순서로 모였는지가 분명합니다. **2026-10-20** Google 오픈소스 컴플라이언스 파일로 초기화 → **11-10** `gemini-frontend-design` 스킬과 플러그인 매니페스트 → **11-27** `deep-research` → **12-08** `nano-banana-parallax` → **12-18** `research-visuals` → **12-21** 계약자 `ASCCJR`의 deep-research 언어 수정(사용자 언어 따르기) → **12-24** 그 PR #12 병합(`19edd06`). 그 뒤 2026-12-28까지 `main`에 새 커밋·새 릴리스는 없고, 대신 커뮤니티 PR 9건과 이슈 4건이 열려 있습니다.

## 기존 블로그 에이전트 스킬 글과 비교하면

이 블로그의 `오픈소스 추천` 코너에는 이미 에이전트 스킬을 다룬 글이 여러 편 있습니다. demolab은 그중 어디에 놓일까요? 성격이 겹치는 순서로 나열하면 이렇습니다.

| | **이 글 · demolab**(#22) | [VoltAgent/claude-code-skills](/claude-code-skills-directory/)(#5) | [impeccable](/impeccable-design-vocabulary-coding-agent/)(#14) | [mattpocock/skills](/mattpocock-skills-for-real-engineers/)(#18) | [johunsang/game-agent-skills](/game-agent-skills-24-skills-46-tools/)(#20) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 성격 | **모델 개발팀이 만든 스킬 4종** + 스크립트 | 공식·커뮤니티 스킬 **1,800+ 디렉터리**(링크 모음) | 디자인 지시 **24개 명령 + 63개 규칙 디텍터** | 실전 엔지니어링 스킬 **27종** | 게임 개발 스킬 **24종** + 도구 46종 큐레이션 |
| 별(★) | **11,351** | 38,621 | 131,517(★ 131k) | 358,578 | 6 |
| 라이선스 | **Apache-2.0** | MIT(목록에만) | Apache-2.0(Pro 별도) | MIT | MIT |
| 코드·스크립트 | 앞의 2개는 프롬프트만, 뒤의 2개는 **Node.js·Python 스크립트** | 스킬 코드 없음(링크만) | Rust 디텍터·훅·CLI | 스킬 지침 문서 | 지침 문서 + 검증 스크립트 |
| 설치는 | Vercel skills CLI·Context7·Antigravity·Claude Code·Cursor·Codex | 각 원작자 저장소·공식 스킬 페이지 | `npx impeccable`·훅·확장 | Claude Code 플러그인·`skills.sh` | `npx skills`·수동 복사 |
| 주로 하는 일 | 리서치·프론트엔드 설계·패럴랙스 사이트·리서치 시각화 | 어디에 어떤 스킬이 있는지 찾기 | UI 생성 **뒤의 점검·교정** | 코드 품질·설계 인터뷰·TDD | 게임 기획·아트·전투·출시 |
| 겹치는 곳 | 제3자 스킬 비교군·설치 생태계(`skills.sh`) 공유 | 디렉터리에 향후 게재될 수 있는 원천 | **프론트엔드 디자인** 지침이라는 목표가 겹침 | 방식은 다르나 "실제로 쓰는 스킬만" 철학은 유사 | 도메인은 다르나 직접 쓴 스킬 묶음·멀티 에이전트 배포 |

**어떻게 나눠 쓰면 좋을까요?** 세 가지로 정리됩니다.

1. **"디자인을 시작할 때"와 "디자인을 감사할 때"는 다릅니다.** [impeccable](/impeccable-design-vocabulary-coding-agent/)(#14)은 63개 결정론적 규칙으로 생성된 UI를 **탐지·감사·교정**하는 도구이고, demolab의 `gemini-frontend-design`은 에이전트가 **처음부터 화면을 설계할 때 지킬 시각 방향과 금지 패턴**을 긴 문서로 심는 스킬입니다. 둘은 경쟁 관계라기보다 **생성(gemini-frontend-design) → 점검(impeccable)** 순서로 겹쳐 쓰기 좋습니다. 다만 README가 말한 "인기 있는 제3자 프론트엔드 디자인 스킬 대비 75% 선호"의 그 제3자가 무엇인지는 밝혀지지 않았으니, "둘 중 뭐가 더 낫다"는 식으로 받아들이지 말고 본인 화면으로 비교해 보세요.
2. **"스킬을 찾는 지도"와 "직접 만든 스킬"은 역할이 다릅니다.** [VoltAgent/claude-code-skills](/claude-code-skills-directory/)(#5)는 공식 팀과 커뮤니티 스킬을 모아 둔 **디렉터리**이고, demolab은 Gemini 팀이 직접 만든 **작은 스킬 팩**입니다. demolab 4종은 규모(스킬 4개)보다 **완성도 있는 지침서와 검증 파이프라인**이 특징이라, "한두 개에 집중해 깊게 파는" 쪽에 가깝습니다.
3. **"엔지니어링 워크플로"와는 다른 축입니다.** [mattpocock/skills](/mattpocock-skills-for-real-engineers/)(#18)가 코드베이스 설계·TDD·디버깅처럼 **개발 과정**을 다룬다면, demolab은 **리서치·디자인·프레젠테이션**이라는 결과물의 인상과 근거를 다룹니다. 개발 작업에 demolab을 쓰려면 `deep-research`(조사)와 `research-visuals`(도표)가 특히 맞고, 게임 개발이라면 [game-agent-skills](/game-agent-skills-24-skills-46-tools/)(#20)나 [Agent Sprite Forge](/agent-sprite-forge-2d-game-art-skills/)(#16), 영상 통합은 [HyperFrames](/heygen-hyperframes-ai-video-editor/)(#19)가 더 직접적입니다.

> 이 블로그가 다룬 다른 스킬 글: [VoltAgent/claude-code-skills](/claude-code-skills-directory/) (#5) · [impeccable](/impeccable-design-vocabulary-coding-agent/) (#14) · [Agent Sprite Forge](/agent-sprite-forge-2d-game-art-skills/) (#16) · [mattpocock/skills](/mattpocock-skills-for-real-engineers/) (#18) · [HyperFrames](/heygen-hyperframes-ai-video-editor/) (#19) · [game-agent-skills](/game-agent-skills-24-skills-46-tools/) (#20)

## 어디에 쓰면 좋을까? (주요 활용처)

### 1. 출처가 붙은 기술·시장 조사 보고서 (`deep-research`)

"이 기술 분야를 넓게 훑어 비교해 줘" 같은 요청에서 에이전트가 한 줄씩 검색하고 요약하는 대신 **3~5개 각도로 나눠 병렬 리서치**하고 원문 인용을 붙입니다. 보고서에 **2문장 톱라인**과 **미해결(Unresolved)** 절이 붙는 형식이 일관돼, 팀 공유용 조사 메모·도입 검토 배경 자료에 바로 쓰기 좋습니다. 결과는 세션 아티팩트 폴더에 파일로 남기게 할 수 있습니다. 단순 사실 확인에는 쓰지 말라고 명시했으니 간단한 질문은 일반 검색으로 돌리는 게 맞습니다.

### 2. 조사 보고서에 도식까지 이어 붙이기 (`deep-research` + `research-visuals`)

`research-visuals`는 딥리서치가 만든 근거를 **표·차트·도식·해부도**로 바꾸는 동반 스킬입니다. "표는 HTML/Markdown 그대로, 차트는 정확한 데이터로 SVG, 삽화는 Nano Banana 3로"라는 분업이 명확해, 발표 자료나 블로그 글에 넣을 시각물을 **검증된 숫자에서** 만들기 좋습니다. 특히 라벨이 적은 도식·해부도(하드웨어 구성, 프로토콜 흐름, 시스템 아키텍처)에 강합니다.

### 3. 랜딩 페이지·데모 페이지·대시보드의 첫인상 잡기 (`gemini-frontend-design`)

"이 기능 소개 페이지를 만들어 줘" 같은 요청에서 모델이 흔히 내놓는 **보라 그라데이션·3열 카드·과한 히어로·장식 배지**를 피하도록 글로 못 박아 둔 지침입니다. 특히 대시보드·문서·블로그처럼 **히어로 배너 없이 바로 내용으로 들어가야 하는 화면**과 모바일 390px 검수까지 규칙이 있어, "데모는 그럴듯한데 실제 화면은 별로"라는 흔한 아쉬움을 줄이는 데 도움이 됩니다. `generate_image` 도구가 있는 에이전트에서는 비율에 맞춘 이미지 생성까지 지시합니다.

### 4. 제품·전시·여행 콘텐츠의 스크롤 스토리 마이크로사이트 (`nano-banana-parallax`)

5~6장면으로 스크롤하며 카메라가 앞으로 나아가는 듯한 **4K 2.5D 패럴랙스 사이트**를 만듭니다. 제품 출시 티저, 전시·행사 안내, 여행지·지역 소개, 게임 세계관 소개처럼 **사진 한 장으로는 밋밋한 스토리**에 어울립니다. 다만 장면마다 배경·중경·전경을 나눠 4K 이미지를 여러 장 생성하므로 **Gemini API 사용량과 시간이 꽤 듭니다**.

### 5. 여러 코딩 에이전트를 섞어 쓰는 팀의 "스킬 배포 템플릿"

`skills/<name>/SKILL.md` 하나를 Claude Code·Cursor·Codex·Antigravity 매니페스트로 동시에 감싼 구조는, 사내에서 스킬 팩을 배포할 때 참고할 만한 **작은 표준 예시**입니다. `.claude-plugin/marketplace.json`, `.codex-plugin/plugin.json`, `.cursor-plugin/plugin.json`, `.agents/plugins/marketplace.json`의 필드를 그대로 베껴 팀 저장소에 적용할 수 있습니다.

### 6. 보안·인프라 문서의 삽화·구성도

`research-visuals`의 "투명 컷아웃 + HTML 라벨" 방식은 서버·네트워크·클라우드 구성처럼 **글자 없는 장비 그림에 정확한 라벨을 얹어야 하는** 문서에 적합합니다. 다만 AI가 그린 장비·지도의 세부는 사실과 다를 수 있어 **최종 이미지를 직접 보고 검수**해야 합니다(스킬 자체도 그렇게 요구합니다).

## 어떻게 쓰는지 (설치와 빠른 시작)

### ① 설치: 한 스킬만, 또는 플러그인 전체

README는 **개별 스킬 설치를 권장**합니다. 필요 없는 스킬·스크립트를 함께 들이지 않는 편이 가볍고 감사도 쉽습니다.

```sh
# Vercel skills CLI (skills.sh) — 개별 스킬 설치 권장
npx skills add google-gemini/demolab --skill deep-research
npx skills add google-gemini/demolab --skill gemini-frontend-design
npx skills add google-gemini/demolab --skill nano-banana-parallax
npx skills add google-gemini/demolab --skill research-visuals

# 대화형으로 목록 보고 고르기
npx skills add google-gemini/demolab --list
```

```sh
# Context7 skills CLI
npx ctx7 skills install /google-gemini/demolab deep-research
npx ctx7 skills install /google-gemini/demolab gemini-frontend-design
npx ctx7 skills install /google-gemini/demolab nano-banana-parallax
npx ctx7 skills install /google-gemini/demolab research-visuals
```

```text
# Claude Code — 마켓플레이스 등록 후 플러그인 설치
/plugin marketplace add google-gemini/demolab
/plugin install demolab@demolab

# Cursor — 편집기에서 명령 입력
/add-plugin google-gemini/demolab
```

```sh
# Antigravity — AGY CLI
agy plugin install https://github.com/google-gemini/demolab

# OpenAI Codex — 마켓플레이스 소스 추가 후 플러그인 설치
codex plugin marketplace add https://github.com/google-gemini/demolab
codex plugin add demolab@demolab
```

> **버전 고정**: 저장소에 태그·릴리스가 없습니다. 2026-12-28 기준 최신 `main`은 커밋 `19edd06`(2026-12-25)이고 매니페스트의 버전 표기는 1.3.0입니다. 재현성이 필요하면 commit SHA를 적어 두고 설치하거나 저장소를 해당 커밋으로 클론해 `skills/` 폴더를 직접 복사하세요.

### ② 스킬을 부르는 법: 요청 문장으로 발동

스킬은 별도 명령어를 치는 방식이 아니라, 에이전트가 `description`을 읽고 "지금 이 요청에 필요하다"고 판단하면 불러옵니다. 그래서 **요청 문장에 스킬이 겨냥하는 상황을 분명히 적는 것**이 중요합니다.

| 스킬 | 이렇게 요청해 보세요 | 발동 조건(description 요약) |
| :--- | :--- | :--- |
| `deep-research` | “최근 금융권 AI 보안 규제 동향을 여러 각도에서 조사해서 1차 출처를 인용한 보고서로 정리해 줘. 남은 쟁점도 적어 줘.” | 넓은 조사·다각도 조사·철저한 비교. 단순 사실 조회는 제외 |
| `gemini-frontend-design` | “이 제품 소개 랜딩 페이지를 처음부터 만들어 줘. 화면을 다 만든 뒤 데스크톱과 모바일 스크린샷으로 직접 확인해 줘.” | 웹 인터페이스를 새로 만들거나 다시 디자인할 때 |
| `research-visuals` | “위 보고서의 핵심 수치를 도표 2개와 시스템 구성도 1개로 시각화해 줘. 표는 표로 남겨 줘.” | 검증된 근거를 모은 뒤 차트·도식·해부도·지도가 필요할 때 |
| `nano-banana-parallax` | “이 주제로 스크롤에 따라 움직이는 4K 2.5D 패럴랙스 스토리 마이크로사이트를 만들어 줘.” | 몰입형 스크롤 2.5D 마이크로사이트·레이어드 비주얼 스토리 |

### ③ `nano-banana-parallax`의 준비물과 빠른 명령

코드가 있는 두 스킬 중 먼저 `nano-banana-parallax`입니다. 스킬 폴더의 `scripts`에서 의존성을 설치하고, **Node.js 22 이상**과 Chromium을 준비합니다.

```sh
cd {skill_dir}/scripts && npm install && npx playwright install chromium
export GEMINI_API_KEY="..."        # GOOGLE_API_KEY도 인식, 기본 모델 gemini-nano-banana-3
```

```sh
# 1) 배경(z-scene)을 불투명 4K로 생성 → 내보내기
node {skill_dir}/scripts/layer_pipeline.mjs generate --background opaque \
  --prompt "<4K 장면 프롬프트>" --out work/s1_scene_raw.png
node {skill_dir}/scripts/layer_pipeline.mjs export-base \
  --src work/s1_scene_raw.png --out assets/layers/s1-scene-3840.webp

# 2) 중경(z-mid)을 투명 PNG로 생성 → RGBA 정리 → 알파 검사
node {skill_dir}/scripts/layer_pipeline.mjs generate --background transparent \
  --prompt "<카운터 균형을 맞춘 중경 피사체>" --ref work/s1_scene_raw.png --out work/s1_mid_raw.png
node {skill_dir}/scripts/layer_pipeline.mjs clean-rgba \
  --src work/s1_mid_raw.png --bleed 12,16,14 --out assets/layers/s1-mid-3840.webp
node {skill_dir}/scripts/layer_pipeline.mjs inspect-alpha --src assets/layers/s1-mid-3840.webp
```

```sh
# 3) 로컬 서버로 띄운 뒤 여러 뷰포트 캡처 + 데스크톱 픽셀 대비 QA
node {skill_dir}/scripts/qa_capture.mjs --url "http://localhost:8124" \
  --out-dir "./qa-captures" --chapters "0.00,0.06,0.22,0.44,0.66,0.88,0.98" \
  --transitions "0.14:0.20,0.36:0.42,0.58:0.64,0.80:0.86" --cover-allow-busy-bg

# 특정 스크린샷만 단독 대비 검사
node {skill_dir}/scripts/layer_pipeline.mjs check-contrast \
  --image ./qa-captures/qa_169_p0_000.png --boxes ./qa-captures/qa_169_p0_000_boxes.json
```

`layer_pipeline.mjs`의 하위 명령은 `generate` · `export-base` · `clean-rgba` · `inspect-alpha` · `check-contrast`입니다. API 키는 환경 변수나 `node --env-file=.env {skill_dir}/scripts/layer_pipeline.mjs ...`로만 넘기고, 저장소·`dist/`·명령행 인자에 남기지 않도록 문서가 강조합니다. **완성된 정적 사이트는 런타임에 API를 호출하지 않고 키도 포함하지 않습니다.** 생성은 순차로, 속도 제한에 걸리면 동시 실행을 줄이세요.

### ④ `research-visuals`의 준비물과 `nb3.py`

```sh
python3 {skill_dir}/scripts/nb3.py --help

# 투명 컷아웃(해부도·장비 삽화용) 2K PNG 생성 예시
GEMINI_API_KEY=... python3 {skill_dir}/scripts/nb3.py transparent \
  --prompt "<글자 없는 투명 배경 장비 컷아웃>" --ratio 3:2 --size 2K --thinking high --out visuals/01.png
```

`nb3.py`는 Python 3 표준 라이브러리만 쓰며, 모드는 `generate`·`transparent`·`svg`·`restyle`·`upscale`입니다. **키가 없거나 이미지 도구가 없으면 모든 시각물을 HTML/SVG 코드로** 만들도록 스킬이 지시하므로, 차트·도식만 필요하면 API 키 없이도 시작할 수 있습니다. 이때 HTML→PNG 캡처는 Chrome 헤드리스로 합니다.

```sh
google-chrome --headless=new --disable-gpu --no-sandbox --force-device-scale-factor=2 \
  --window-size=960,640 --hide-scrollbars --screenshot=visuals/01_<slug>.png file://<abs.html>
```

## 보안 · 라이선스 · 운영 시 주의사항

### 라이선스와 지원 범위

- **Apache-2.0**: 무료로 쓰고, 고치고, 상업적으로 배포할 수 있고 특허 허여 조항이 포함됩니다. 재배포 시 라이선스·저작권 고지를 유지하고 수정한 파일에 변경 사실을 알려야 합니다. 스크립트에는 `Copyright 2026 Google LLC` · `SPDX-License-Identifier: Apache-2.0` 헤더가 붙어 있습니다. 기여하려면 `CONTRIBUTING.md`에 따라 Google CLA와 승인 리뷰 1개 이상이 필요합니다.
- **공식 지원 제품 아님 · Google OSS VRP 제외**: README는 "이것은 구글이 공식적으로 지원하는 Google 제품이 아니며 Google OSS VRP(오픈소스 취약점 신고 포상) 대상이 아니다"라고 못 박습니다. 그래서 (1) SLA·보안 패치 약속 같은 공식 지원을 기대할 수 없고, (2) 이 저장소 코드에서 취약점을 찾아도 Google VRP로 포상 신고를 할 수 없습니다. 사내 도입 시에는 일반 오픈소스와 같은 자체 검토·버전 고정 절차가 필요합니다.

### 키·데이터·비용

- **`GEMINI_API_KEY` 취급**: `nano-banana-parallax`는 `@google/genai` SDK로, `research-visuals`의 `nb3.py`는 `generativelanguage.googleapis.com`의 Interactions API로 키를 보냅니다. 문서는 키를 소스·CLI 인자·저장소·`dist/`에 넣지 말라고 강조하지만, 개발자 PC의 `.env` 파일과 셸 환경 변수, CI 시크릿에 키가 남습니다. 키 발급 시 **API 키 제한**(허용 API·애플리케이션 제한)과 사용량 알림·할당량을 먼저 걸어 두세요.
- **외부로 나가는 데이터**: 스킬이 생성하는 프롬프트와 **참조 이미지(`--ref`, `--input`, `--mask`)** 가 Google Gemini API로 전송됩니다. 제품 사진·내부 화면·고객 자료를 참조 이미지로 넘기기 전에 외부 전송이 허용되는 자료인지 확인해야 합니다. 반면 완성된 정적 사이트는 런타임 API 호출이 없습니다.
- **비용과 시간**: 4K 이미지 생성은 호출당 비용·시간이 큽니다. 패럴랙스 사이트는 5~6장면 × (배경 + 중경 + 전경)에 전환 와이프까지 더해 **수십 장의 이미지**를 생성합니다. 문서도 4K 요청 타임아웃과 속도 제한(HTTP 429·503)을 언급하며, `2K` + `thinking_level: "high"` 생성은 60초를 넘기기 쉽다고 적습니다. 실행 전 Gemini API 요금제·쿼터를 확인하고, 먼저 1개 장면으로 파이프라인을 끝까지 돌려 소요를 가늠하세요.
- **헤드리스 Chrome의 `--no-sandbox`**: `research-visuals`가 제시하는 HTML→PNG 캡처 명령에는 `--no-sandbox`가 들어 있습니다. 이 옵션은 Chrome 샌드박스를 끄는 것이라, 에이전트가 웹 내용을 섞어 만든 HTML을 렌더하는 상황에서는 **격리된 컨테이너·VM·전용 작업 폴더**에서 실행하는 편이 안전합니다. Playwright Chromium 캡처(`qa_capture.mjs`)도 같은 원칙으로 다루세요.

### 에이전트가 따라 하는 지침서라는 점

- **스킬은 코드가 아니라 프롬프트**입니다(특히 `deep-research`·`gemini-frontend-design`). 에이전트가 스킬을 읽고 스스로 검색·파일 쓰기·명령 실행을 결정하므로, **도구 승인 정책(자동 승인 범위)** 을 그대로 둔 채 긴 리서치·사이트 빌드를 맡기지 마세요. 파일 쓰기·명령 실행·네트워크 접근은 승인 단계를 두는 것이 안전합니다.
- **딥리서치의 브라우저·인증 페이지**: `deep-research`는 하위 질문이 라이브·인증 페이지의 전체 열람을 필요로 하면 `browser` 도구를 쓰라고 적습니다. 에이전트의 브라우저가 로그인된 프로필을 공유한다면 리서치 서브에이전트가 **로그인 상태의 페이지까지 읽을 수 있습니다**. 업무 리서치에서는 스코프를 공개 자료로 제한하고, 인증 브라우저는 따로 두세요.
- **프롬프트 인젝션과 인용 품질**: 리서치와 시각화는 외부 웹 페이지 내용을 에이전트 컨텍스트로 끌어옵니다. 페이지 안의 지시문을 따르지 않도록(데이터로 취급) 설정하고, 최종 보고서의 인용은 표본을 직접 열어 확인하세요. 저장소에도 **열린 개선 PR**이 있습니다: #13(열어 본 URL의 인용 귀속 강제와 최신성 우선순위), #18(사용자 언어로 출처 검색), #16(시각물 SVG 덮어쓰기 방지·thinking_level 기본값 정렬). 즉 최신 `main`은 아직 이 보완들이 들어가지 않은 상태입니다.
- **AI 생성 이미지의 사실성**: Nano Banana 3로 만든 해부도·지도·일러스트는 **글자·수치·배치가 틀릴 수 있습니다**. 스킬은 "모든 최종 PNG를 열어 철자·지시선·화살표·눈금·범례·단위·잘림을 확인하라"고 요구합니다. 보도·보고서용으로 쓰기 전에 사실 확인은 사람이 해야 합니다.

### 버전·호환성 주의

- **태그·릴리스가 없습니다**: 2026-12-28 기준 `main` 최신 커밋은 `19edd06`(2026-12-25), 매니페스트 버전은 1.3.0이지만 git 태그로 강제되지 않습니다. 팀에 배포할 때는 커밋 해시를 기록하세요.
- **Antigravity 24KB 잘림(미병합 PR #6 보고)**: PR #6 작성자에 따르면 Antigravity는 스킬 본문을 **24,000바이트까지만** 불러오는데 `nano-banana-parallax/SKILL.md` 본문(프런트매터 제외)을 26,269바이트로 측정해, Antigravity로 설치하면 `## 6. Things to Avoid` 뒷부분(약 2.2KB)이 잘린다는 보고입니다. 이 글에서 확인한 `SKILL.md` 파일 전체 크기는 26,663바이트입니다. 2026-12-28 기준 수정 PR #6은 열려 있습니다. Antigravity에서 쓴다면 이 스킬의 잘림 여부를 확인하거나, 다른 스킬만 설치하거나, 다른 에이전트(Claude Code·Cursor·Codex 등)에서 설치하세요.
- **README의 실행 사전조건 누락(이슈 #14)**: README 설치 절에는 `nano-banana-parallax`의 Node.js ≥ 22 · `npm install` · Chromium, `research-visuals`의 Python 3 + `GEMINI_API_KEY` 같은 사전조건이 적혀 있지 않습니다(보완 PR #15 열림). 이 글의 "요구 사양"은 저장소의 `package.json`·`SKILL.md`·참고 문서에서 직접 확인한 내용입니다.
- **커뮤니티 제안 스킬을 바로 설치하지 마세요**: 열린 PR #9(`reel-maker`), #11(`animated-explainer`)처럼 새 스킬을 추가하려는 외부 제출이 있습니다. 병합 전에는 공식 `main`에 없는 코드이니, 포크를 설치지침에 넣지 말고 검토 후에 쓰세요.
- **의존성**: `nano-banana-parallax`의 `scripts`는 npm 패키지 3종(`@google/genai`, `sharp`, `playwright`)을 받고 `package-lock.json`이 있습니다. 사내망에서는 레지스트리 미러·라이선스 목록 확인을 거치고, `npm install`이 실행하는 설치 스크립트를 검토하세요.
- **모델 이름·API 리비전**: 스킬 문서는 `gemini-nano-banana-3`, `Gemini 4`, Interactions API `Api-Revision: 2026-05-20`을 기준으로 쓰여 있습니다. 모델 교체·은퇴나 API 변경이 있으면 유효 비율·리비전·`thinking_level` 같은 값이 바뀔 수 있으니 실행 전 원문과 실패 메시지를 확인하세요. 이미지 모델은 `GEMINI_IMAGE_MODEL`로 바꿀 수 있습니다.
- **회사·금융권 환경**: 내부 코드·문서·도면을 외부 API(Google)로 보내게 되고, 앱이 아니라 에이전트 지침이라는 점, 공식 지원 제품이 아니라는 점을 함께 놓고 **정보보호·보안 담당 부서의 승인 범위를 먼저 확인**하세요. 개인 계정·공개 자료·비민감 주제로 먼저 검증한 뒤 승인 자료(전송 데이터, API 키 관리, 의존성, 실제 출력물 검수 절차)를 준비하는 순서를 권합니다.

## 오늘의 실무 포인트 (인사이트)

**첫째, "구글(Gemini 팀)이 만들었다"와 "구글이 지원하는 제품"은 다릅니다.** 이 저장소는 Apache-2.0이고 만든 주체가 Google Gemini 팀이라 신뢰할 근거는 충분하지만, README 스스로 공식 지원 제품이 아니며 취약점 포상(OSS VRP) 대상에서도 빠진다고 적습니다. 즉 **기술적으로는 인상적이지만 지원·보증은 없는 팀 오픈소스**로 대하세요. 도입 검토서에는 "구글 팀 오픈소스, 공식 지원·VRP 없음, 태그·릴리스 없음(커밋 고정 필요)"을 함께 적는 것이 정확합니다.

**둘째, 스킬의 가치는 기능 목록보다 "무엇을 하지 말라"는 수십 KB의 태도에 있습니다.** `gemini-frontend-design`은 베이지·네온 보라·눈썹 라벨·장식 배지·카드 속 카드 같은 흔한 모델 버릇을 이름을 짚어 금지하고, `nano-banana-parallax`는 WCAG 대비를 **픽셀 단위로 실패 처리**하며, `research-visuals`는 "텍스트만 원하면 시각물 0개, 표는 PNG로 만들지 않는다"고 선을 긋습니다. 이런 규칙이 실제로 지켜지는지 확인하는 장치(자체 체크리스트·Playwright QA·검사 스크립트)까지 붙어 있는 것이 이 저장소가 단순 프롬프트 모음과 다른 점입니다.

**셋째, 시작은 가벼운 두 스킬로, 무거운 두 스킬은 예산·검수를 정한 뒤에.** `deep-research`와 `gemini-frontend-design`은 코드·키·비용 없이 바로 시도해 볼 수 있습니다. 반대로 `nano-banana-parallax`와 `research-visuals`(이미지 모드)는 Node 22·Python·`GEMINI_API_KEY`·Gemini API 사용량이 들고, 생성 결과를 사람이 검수해야 합니다. 또한 이 저장소는 마크다운 지침서 비중이 높고 커뮤니티 PR이 활발해 **인용할 숫자(90%·67%·75%·97.5%)는 벤더 자체 블라인드 평가**로, **미병합 PR·이슈(Antigravity 24KB 잘림, 사전조건 문서 누락)** 를 함께 읽어야 하는 프로젝트입니다. 블로그·문서·제안서처럼 "근거와 인상"이 필요한 작업부터 발라 쓰면 바로 값어치를 합니다.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요? 라이선스는요?

스킬과 스크립트는 **무료 오픈소스 Apache-2.0**입니다. 계정·구독·유료 플랜은 없습니다. 다만 `nano-banana-parallax`와 `research-visuals`의 이미지 생성(Nano Banana 3)은 **Gemini API를 호출**하므로 Google AI 쪽 API 사용량(쿼터·과금 정책)이 따로 듭니다. 앞의 두 스킬(`deep-research`, `gemini-frontend-design`)은 키 없이 씁니다.

### Q. 구글이 공식 지원하는 제품인가요?

아닙니다. README의 Disclaimer에 **"구글의 공식 지원 제품이 아니며 Google 오픈소스 소프트웨어 취약점 신고 포상(OSS VRP) 대상도 아니다"** 라고 명시돼 있습니다. 매니페스트의 저자는 Google, `CODEOWNERS`는 Google 직원 계정들로 보이지만, 지원 약속·SLA·보안 포상 경로는 공식 제품과 다릅니다.

### Q. 어떤 코딩 에이전트에서 쓸 수 있나요?

README가 안내하는 경로는 **Vercel skills CLI(`npx skills`)**, **Context7(`npx ctx7`)**, **Antigravity(`agy plugin install`)**, **Claude Code(`/plugin marketplace add` → `/plugin install`)**, **Cursor(`/add-plugin`)**, **OpenAI Codex(`codex plugin marketplace add` → `codex plugin add`)** 입니다. 스킬은 `SKILL.md` 4개짜리 저장소이고 매니페스트도 각 생태계별로 따로 들어 있어, 스킬을 읽는 다른 에이전트에서도 폴더를 복사해 쓸 수 있습니다. 다만 각 에이전트의 서브에이전트·브라우저·이미지 도구 유무에 따라 결과가 달라집니다.

### Q. `deep-research`는 그냥 웹 검색과 뭐가 다른가요?

한 번에 한 줄씩 검색하는 대신 **하위 질문 3~5개를 병렬 서브에이전트**에 맡기고, 각자 **8~12회** 예산 안에서 1차 출처를 확인해 인용·원시 출력을 남긴 뒤, 늦어지는 트랙은 취소하고, 필요한 경우 검증 서브에이전트를 추가하며, 인라인 인용·2문장 요약·Unresolved 절이 있는 보고서로 합칩니다. 단순 사실 조회에는 쓰지 말라고 명시돼 있습니다.

### Q. 스킬 4종을 다 설치해야 하나요?

아닙니다. README는 **특정 스킬만 설치(`--skill <이름>`)** 하는 것을 권장합니다. 예를 들어 리서치만 필요하면 `deep-research`만, 디자인 지침만 필요하면 `gemini-frontend-design`만 설치하세요. `nano-banana-parallax`는 의존성과 Chromium 설치가 따로 필요해, 안 쓸 거라면 빼는 편이 가볍습니다.

### Q. `nano-banana-parallax`를 실행했는데 잘 안 되거나, Antigravity에서 문장이 잘려 보입니다.

확인 순서는 이렇습니다. ① Node.js가 **22 이상**인지(`package.json`의 `engines`), ② `{skill_dir}/scripts`에서 `npm install`과 `npx playwright install chromium`을 했는지, ③ `GEMINI_API_KEY` 또는 `GOOGLE_API_KEY`가 환경 변수에 있는지, ④ Antigravity라면 `SKILL.md` 본문이 **24,000바이트** 제한으로 잘릴 수 있다는 열린 PR #6 보고를 참고해 다른 설치 경로를 쓰거나 잘린 절을 직접 확인하세요.

### Q. README의 90%, 67%, 75%, 97.5%는 믿어도 되나요?

모두 **구글이 Gemini 4 모델로 진행한 자체 블라인드 평가** 수치이고, `research-visuals`의 97.5%(78/80)는 **멀티모달 AI 심사자**가 매긴 결과입니다. 어떤 질문 세트로, 어떤 제3자 스킬과, 누가 심사했는지는 모두 공개되지 않았습니다. 참고 지표로는 유용하지만 독립 검증 결과로 인용하지는 마세요.

### Q. 한국어로 요청해도 되나요?

됩니다. `deep-research`는 최종 보고서를 **사용자 언어**로 쓰도록 되어 있고(영어일 때만 Simplified Technical English), 원래 언어 강제 문제를 고친 PR #12가 2026-12-24 병합됐습니다. 다만 "출처 검색도 사용자 언어로 하라"는 이슈 #17과 수정 PR #18은 아직 열려 있어, 한국어 질문에서 영어 출처가 더 많이 나올 수 있습니다.

### Q. 최신 버전과 업데이트는 어떻게 확인하나요?

릴리스·태그가 없어 GitHub의 `Releases` 페이지는 비어 있습니다. `main`의 최신 커밋과 `plugin.json`의 버전(현재 1.3.0), 열린 이슈·PR을 함께 보세요. 2026-12-28 11:17 KST 기준 최신 커밋은 `19edd06`(2026-12-25 00:00 KST)이고, 그 뒤로 새 커밋은 없습니다.

### Q. 아쉬운 점이나 한계는 무엇인가요?

스킬이 4종뿐이고, 두 종류는 프롬프트 전용이라 결과가 모델·에이전트에 크게 좌우됩니다. 코드가 있는 두 스킬은 Node 22·Python 3·`GEMINI_API_KEY`·Chrome/Chromium이 필요하고, README에 그 사전조건이 빠져 있습니다(이슈 #14, PR #15). Antigravity에서는 `nano-banana-parallax`가 24KB 제한에 잘릴 수 있으며(PR #6), 성능 수치는 자체 평가이고, 태그·릴리스가 없어 버전 고정이 커밋 해시로만 가능합니다. 2026-12-25 이후 `main` 커밋은 멈춰 있지만 커뮤니티 PR이 9건 열려 있어 다음 업데이트를 기대할 수 있습니다.

## 원문 및 관련 링크

- GitHub 저장소: [https://github.com/google-gemini/demolab](https://github.com/google-gemini/demolab)
- 스킬: [`deep-research/SKILL.md`](https://github.com/google-gemini/demolab/blob/main/skills/deep-research/SKILL.md) · [`gemini-frontend-design/SKILL.md`](https://github.com/google-gemini/demolab/blob/main/skills/gemini-frontend-design/SKILL.md) · [`nano-banana-parallax/SKILL.md`](https://github.com/google-gemini/demolab/blob/main/skills/nano-banana-parallax/SKILL.md) · [`nano-banana-parallax/references/prompt-recipes.md`](https://github.com/google-gemini/demolab/blob/main/skills/nano-banana-parallax/references/prompt-recipes.md) · [`research-visuals/SKILL.md`](https://github.com/google-gemini/demolab/blob/main/skills/research-visuals/SKILL.md) · [`research-visuals/references/nano-banana-3.md`](https://github.com/google-gemini/demolab/blob/main/skills/research-visuals/references/nano-banana-3.md)
- 스크립트: [`layer_pipeline.mjs`](https://github.com/google-gemini/demolab/blob/main/skills/nano-banana-parallax/scripts/layer_pipeline.mjs) · [`qa_capture.mjs`](https://github.com/google-gemini/demolab/blob/main/skills/nano-banana-parallax/scripts/qa_capture.mjs) · [`package.json`](https://github.com/google-gemini/demolab/blob/main/skills/nano-banana-parallax/scripts/package.json) · [`nb3.py`](https://github.com/google-gemini/demolab/blob/main/skills/research-visuals/scripts/nb3.py)
- 문서·라이선스: [`README.md`](https://github.com/google-gemini/demolab/blob/main/README.md) · [`CONTRIBUTING.md`](https://github.com/google-gemini/demolab/blob/main/CONTRIBUTING.md) · [`LICENSE`(Apache-2.0)](https://github.com/google-gemini/demolab/blob/main/LICENSE) · [`plugin.json`](https://github.com/google-gemini/demolab/blob/main/plugin.json) · [`.claude-plugin/marketplace.json`](https://github.com/google-gemini/demolab/blob/main/.claude-plugin/marketplace.json) · [`CODEOWNERS`](https://github.com/google-gemini/demolab/blob/main/.github/CODEOWNERS)
- 이슈·PR: [#14 실행 사전조건 문서 누락 이슈](https://github.com/google-gemini/demolab/issues/14) · [#17 사용자 언어로 출처 검색 이슈](https://github.com/google-gemini/demolab/issues/17) · [#4 deep-research 이름 변경 요청](https://github.com/google-gemini/demolab/issues/4) · [PR #6 Antigravity 24KB 제한 대응(미병합)](https://github.com/google-gemini/demolab/pull/6) · [PR #13 인용 귀속·최신성 보강(미병합)](https://github.com/google-gemini/demolab/pull/13) · [PR #18 사용자 언어 검색 수정(미병합)](https://github.com/google-gemini/demolab/pull/18) · [PR #15 사전조건 문서 보완(미병합)](https://github.com/google-gemini/demolab/pull/15)
- 관련 외부: [Agent Skills(agentskills.io)](https://agentskills.io/) · [Vercel skills CLI(skills.sh)](https://skills.sh) · [Context7](https://context7.com) · [google-gemini/gemini-skills(API·SDK용 스킬)](https://github.com/google-gemini/gemini-skills) · [Google OSS VRP 안내](https://bughunters.google.com/open-source-security)
- 관련 글: [VoltAgent/claude-code-skills — 공식 팀 스킬 디렉터리](/claude-code-skills-directory/) · [impeccable — AI 슬롭 UI를 잡는 디자인 어휘·디텍터](/impeccable-design-vocabulary-coding-agent/) · [mattpocock/skills — 실제 엔지니어링을 위한 스킬 27종](/mattpocock-skills-for-real-engineers/) · [johunsang/game-agent-skills — 게임 개발 스킬 24종](/game-agent-skills-24-skills-46-tools/) · [Agent Sprite Forge — 2D 게임 아트 스킬](/agent-sprite-forge-2d-game-art-skills/) · [HyperFrames — HTML을 MP4로 만드는 AI 영상 편집기](/heygen-hyperframes-ai-video-editor/) · [오픈소스 추천 카테고리](/category/github-picks/)

> 기준: 저장소 메타데이터(별 11,351 · 포크 701 · 구독자 35 · `open_issues_count` 13 = 열린 이슈 4 + 열린 PR 9 · 기여자 4명 · 생성 2026-10-20 19:05 KST · 최근 푸시 2026-12-25 00:00 KST · 기본 브랜치 `main` · `main` 커밋 12개 · 최신 커밋 `19edd06` · 릴리스 0 · 태그 0 · 저장소 크기 62 KB · GitHub 언어 JavaScript 42,498 B + Python 6,066 B · 라이선스 Apache-2.0 · 플러그인 버전 1.3.0)는 2026-12-28 11:17 KST GitHub API 조회 값이며, 기능·구성·요구 사양·평가 수치·주의사항 설명은 같은 날 저장소의 `README.md` · `CONTRIBUTING.md` · `plugin.json`과 각 생태계 매니페스트 · `skills/deep-research/SKILL.md` · `skills/gemini-frontend-design/SKILL.md` · `skills/nano-banana-parallax/SKILL.md`(460줄 전체) · `skills/nano-banana-parallax/references/prompt-recipes.md` · `skills/nano-banana-parallax/scripts/package.json` · `skills/research-visuals/SKILL.md` · `skills/research-visuals/references/nano-banana-3.md` · `skills/research-visuals/scripts/nb3.py`와 열린 이슈·PR 목록을 직접 확인해 정리했습니다. OpenGraph 카드 수치(Contributors 4 · Issues 4 · Stars 11k · Forks 696)는 스냅샷이라 API 실측과 차이가 있습니다. 이 글 작성 과정에서 스킬·파이프라인·`nb3.py`를 실제로 실행해 검증하지는 않았습니다(문서·코드 확인 기준). 별·이슈·커밋은 발행 직후에도 변할 수 있으므로 설치 전 원문 저장소와 릴리스·이슈 목록을 다시 확인하세요.
