---
layout: post
title: "[오픈소스 추천] mattpocock/skills — '바이브 코딩'이 아닌 실제 엔지니어링을 위한 에이전트 스킬 27종 (Matt Pocock · ★ 358k · MIT · v1.3.2)"
description: "Matt Pocock이 매일 쓰는 에이전트 스킬 27종. /grill-me 인터뷰, GLOSSARY·ADR 공유 언어, /tdd, /diagnosing-bugs, 아키텍처 개선 스킬의 원리와 설치·주의점을 정리합니다."
date: 2026-12-28 07:32:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "MattPocock", "ClaudeCode", "AgentSkills", "TDD", "AI코딩"]
image:
  path: /images/mattpocock-skills-dark.png
  alt: "mattpocock/skills 대표 이미지 — 어두운 배경에 AI Hero 로고와 'AI Skills for Real Engineers' 문구, 오른쪽에 Matt Pocock 인물 사진, 아래쪽에 색상 기하 도형"
permalink: /mattpocock-skills-for-real-engineers/
---

AI 코딩 에이전트에게 "어떻게 일할지"를 가르치는 **스킬(Skill)** 생태계는 이제 저장소 숫자로 셀 수 없을 만큼 커졌습니다. 불과 하루 전 소개한 [VoltAgent/claude-code-skills](/claude-code-skills-directory/)만 해도 개발팀·업체 공식 스킬을 1,445개 항목(README 배지로는 1,800+) 모아 둔 디렉터리였죠. 그렇다면 정작 **현업 엔지니어 한 사람은 어떤 스킬을 매일 쓸까요?**

[mattpocock/skills](https://github.com/mattpocock/skills)는 TypeScript 강의 플랫폼 Total TypeScript와 AI Hero를 만든 **Matt Pocock**이 자기 `.agents` 디렉터리에서 매일 쓰는 스킬만 꺼내 공개한 저장소입니다. README 첫 줄 그대로 **"Skills for Real Engineers. Straight from my .agents directory."** — "바이브 코딩이 아니라 실제 엔지니어링(not vibe coding)을 위해 매일 쓰는 내 에이전트 스킬"이라고 소개합니다.

2026-02-03에 공개돼 2026-12-28 기준 별(★) **358,578개**를 모았고, 포크만 30,358개입니다. MIT 라이선스이고 공식 사이트는 [aihero.dev/skills](https://aihero.dev/skills)입니다. 12-28 06:33 KST에도 커밋이 들어왔을 만큼 활발히 다듬어지고 있습니다.

> **이미지 안내**: 맨 위 대표 이미지는 저장소 README의 다크 모드 배너(`skills-repo-dark_2x.png`, Cloudinary 호스팅)로, 왼쪽에 AI Hero의 별 모양 로고와 **"AI Skills for Real Engineers"**, 오른쪽에 Matt Pocock의 인물 사진, 아래쪽에 색상 블록 기하 도형이 있는 738×388 이미지입니다. 블로그 대표 이미지 칸 비율(40:21 ≈ 1.905)과 거의 같아(1.902) 잘림 없이 그대로 올렸습니다. 저장소의 GitHub OpenGraph 카드(1200×600)에는 `Contributors 7 · Issues 195 · Discussions 191 · Stars 358k · Forks 30k`가 찍혀 있는데, 이는 카드가 만들어진 시점의 스냅샷이라 아래 표의 API 실측값과 차이가 있습니다.

## 3줄 핵심 요약

- **매일 쓰는 스킬 27개만 남긴 '실전 워크플로 셋'**: `skills/engineering` **20개**(사용자 호출 11 · 모델 호출 9)와 `skills/productivity` **7개**(사용자 호출 5 · 모델 호출 2)가 Claude Code 플러그인(`mattpocock-skills@claude-plugins-official`)과 `skills.sh`(`npx skills add mattpocock/skills`)로 설치됩니다. Codex·GitHub Copilot·Gemini CLI 설치법도 README에 있습니다. GitHub ★ **358,578** · 포크 **30,358** · 최신 릴리스 **`v1.3.2`**(2026-10-29).
- **'바이브 코딩'이 아니라 4가지 실패 모드를 고치는 장치**: ① 에이전트가 내가 원한 걸 안 만든다 → `/grill-me`·`/grill-with-docs`(설계 트리를 라운드마다 추천 답과 함께 질문), ② 말이 너무 길다 → 공유 언어(`GLOSSARY.md`·ADR, ubiquitous language), ③ 코드가 안 돌아간다 → `/tdd`(red-green-refactor)와 `/diagnosing-bugs`(6단계 진단 루프), ④ 진흙 덩어리가 된다 → `/codebase-design`·`/improve-codebase-architecture`(deep module 어휘와 HTML 조사 리포트).
- **설치는 '에이전트당 한 가지 방법'으로, 끝나고 저장소마다 `/setup-matt-pocock-skills` 한 번**: 플러그인과 `skills.sh`를 둘 다 깔면 스킬이 두 벌씩 생깁니다. 16개 스킬은 `disable-model-invocation: true`라 사람이 이름을 불러야만 실행되고, 모델이 자동으로 부르는 스킬은 11개뿐입니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [mattpocock/skills](https://github.com/mattpocock/skills) (기본 브랜치 `main` · 2026-02-03 20:15 KST 생성 · 저장소 크기 약 2.7MiB) |
| 별 · 포크 · 이슈/PR | ★ **358,578** · 포크 **30,358** · 열린 이슈 **187** · 열린 PR **40**(합계 `open_issues_count` **227**) · 구독자 **1,801** · 기여자 API **5명**(`mattpocock` 571커밋 · `claude` 15 · `github-actions[bot]` 9 · `TESTPERSONAL` 8 · `joelhooks` 1, 익명 포함 11명) — 2026-12-28 07:43 KST GitHub API 조회 기준 |
| 최신 릴리스 | **`v1.3.2`** — 2026-10-29 19:27 KST 게시 · 직전 `v1.3.1`·`v1.3.0`(2026-10-04) · `package.json`·`.claude-plugin/plugin.json` 버전도 `1.3.2` |
| 최근 푸시 | 2026-12-28 06:34 KST(`pushed_at` `2026-12-27T21:34:04Z`) · `main` 최신 커밋 `a4351dd` "implement: call tdd before changing behaviour (#1654)"(06:33 KST) · 최신 태그 `v1.3.2`보다 `main`이 **77커밋 앞** |
| 언어 · 라이선스 | Shell(14,375바이트) · JavaScript(7,154바이트, 보조 스크립트) · **MIT**(© 2026 Matt Pocock) |
| 스킬 구성 | 플러그인 탑재 **27개**(`engineering` 20 + `productivity` 7) — 사용자 호출 16 · 모델 호출 11 · 그 밖에 `in-progress` 9개(공개 베타, 플러그인 제외) · `misc` 3개(동결) |
| 공식 사이트 | [aihero.dev/skills](https://aihero.dev/skills) — 27개 스킬별 문서 `https://www.aihero.dev/skills-<이름>` · 설치 집계 [skills.sh/mattpocock/skills](https://skills.sh/mattpocock/skills) |
| 만든 사람 | **Matt Pocock** — Total TypeScript · AI Hero · 뉴스레터 구독자 약 6만 명 · 스킬 입문 7레슨 이메일 코스 운영 |

> **숫자 이야기**: GitHub OpenGraph 카드의 `Contributors 7 · Issues 195 · Discussions 191 · Stars 358k · Forks 30k`는 카드가 만들어진 시점의 스냅샷입니다. 2026-12-28 07:43 KST API 실측은 ★ 358,578 · 포크 30,358이고, `open_issues_count` 227은 **열린 이슈 187 + 열린 PR 40**을 합친 값입니다. 기여자도 API `contributors` 기준 5명(봇·서비스 계정 포함)으로, 익명 커밋까지 넣으면 11명입니다. 또 [skills.sh](https://skills.sh/mattpocock/skills) 페이지는 "58 skills · 38.2M total installs"로 집계하는데, 저장소의 현재 스킬 디렉터리는 39개(승격 27 + `in-progress` 9 + `misc` 3)뿐입니다. 나머지 19개(`to-prd`·`to-issues`·`chief-of-staff`·`ubiquitous-language` 등)는 현재 저장소 트리에 없는 옛 스킬 이름이 skills.sh 목록에 남아 있는 것입니다. **설치 기준은 README와 플러그인의 27개**로 잡으면 됩니다.

## 프로젝트 소개: 왜 'Real Engineers'를 내걸었나

Matt Pocock은 TypeScript 교육자로 널리 알려진 사람입니다(Total TypeScript, AI Hero). 저장소의 README는 자신의 스킬을 이렇게 위치시킵니다.

> My agent skills that I use every day to do real engineering - not vibe coding.

> Developing real applications is hard. Approaches like GSD, BMAD, and Spec-Kit try to help by owning the process. But while doing so, they take away your control and make bugs in the process hard to resolve.

> These skills are designed to be small, easy to adapt, and composable. They work with any model. They're based on decades of engineering experience. Hack around with them. Make them your own. Enjoy.

요점은 **프로세스의 소유권**입니다. GSD·BMAD·Spec-Kit 같은 프레임워크는 "이렇게 일해라"라는 절차 전체를 가져가고, 그 절차가 안 맞을 때 고치기 어렵습니다. 이 스킬들은 작고, 읽고 고치기 쉽게, 서로 조합되도록 만들어졌습니다. 특정 모델에 묶이지 않는다고 README는 적습니다. 마지막은 이렇게 끝납니다. **"Software engineering fundamentals matter more than ever."**

### 해결하는 4가지 실패 모드

README는 Claude Code·Codex 같은 코딩 에이전트에서 자주 보는 실패 모드 네 가지를 꼽고, 각각의 해결책을 스킬로 내놓습니다.

| # | 실패 모드 | README가 말하는 문제 | 해결 스킬 | 함께 인용한 원전 |
| :--- | :--- | :--- | :--- | :--- |
| ① | **The Agent Didn't Do What I Want** | 가장 흔한 실패는 '정렬(misalignment)'. 개발자가 원하는 걸 안다고 생각하지만, 결과물을 보고서야 "전혀 이해하지 못했다"는 걸 알게 됩니다. | **`/grill-me`**(비코드용) · **`/grill-with-docs`**(코드용). "내가 가장 인기 있는 스킬" — 바꿀 일이 있을 때마다 쓰라고 권합니다. | 《The Pragmatic Programmer》 — "No-one knows exactly what they want" |
| ② | **The Agent Is Way Too Verbose** | 프로젝트마다 용어를 즉석에서 알아내느라 1단어면 될 걸 20단어로 씁니다. | **공유 언어(ubiquitous language)** 문서. `/grill-with-docs`에 내장돼 인터뷰하면서 `GLOSSARY.md`와 ADR을 갱신합니다. | Eric Evans, 《Domain-Driven Design》 |
| ③ | **The Code Doesn't Work** | 피드백 루프 없이 코드를 만들면 에이전트가 눈을 가린 채 날아갑니다. | 정적 타입·브라우저 접근·자동 테스트. **`/tdd`**(red-green-refactor)와 **`/diagnosing-bugs`**(단계별 게이트가 있는 진단 루프). | 《The Pragmatic Programmer》 — "The rate of feedback is your speed limit" |
| ④ | **We Built a Ball of Mud** | 에이전트가 코딩을 가속하는 만큼 소프트웨어 엔트로피도 빨라집니다. | **`/to-spec`**이 스펙을 쓰기 전에 건드리는 모듈을 퀴즈로 캐묻고, **`/improve-codebase-architecture`**가 deep module 후보를 HTML 리포트로 조사합니다. | Kent Beck, 《Extreme Programming Explained》 · John Ousterhout, 《A Philosophy of Software Design》 |

②번의 예시가 꽤 와닿습니다. README는 Matt Pocock의 `course-video-manager` 저장소 용어집에서 아래 두 문장을 비교합니다.

- **BEFORE**: "There's a problem when a lesson inside a section of a course is made 'real' (i.e. given a spot in the file system)"
- **AFTER**: "There's a problem with the materialization cascade"

공유 언어를 쓰면 문장이 짧아지는 것 말고도 이름(변수·함수·파일)이 일관되고, 코드베이스를 찾기 쉬워지고, 에이전트가 더 짧은 언어로 생각하느라 토큰도 덜 쓴다고 합니다. README는 이걸 두고 "이 저장소에서 가장 멋진 테크닉일지도 모른다"고 적습니다.

④번에서 저자는 솔직합니다. `/improve-codebase-architecture`를 며칠에 한 번 돌리라고 권하면서, "It is a survey, not a rescue" — 오래된 코드베이스에서 진짜 후보를 찾아 주기는 해도 진흙을 대신 풀어 주지는 않는다고 말합니다.

### 호출 방식 두 축: 사용자 호출(User-invoked) vs 모델 호출(Model-invoked)

README의 Reference 절은 스킬을 '누가 부를 수 있나'로 나눕니다.

- **사용자 호출(user-invoked)**: 사용자가 `/grill-me`처럼 직접 쳐야만 닿습니다. 역할은 **흐름을 조율(orchestrate)**하는 것. 이 저장소에는 16개가 있고, front matter에 `disable-model-invocation: true`가 붙어 있습니다.
- **모델 호출(model-invoked)**: 사용자가 불러도 되고, 에이전트가 작업에 맞다고 판단하면 **자동으로 꺼내 쓰기도** 합니다. 재사용 가능한 '원리·규율'을 담습니다. 11개입니다.

규칙은 하나입니다. 사용자 호출 스킬은 모델 호출 스킬을 부를 수 있지만, **다른 사용자 호출 스킬은 부르지 못합니다.** `/grill-me`는 본문이 한 줄입니다 — "Skill 도구로 `grilling`을 불러라." 실제 질문법은 모델 호출 스킬 `grilling`에 있고, `/grill-with-docs`는 여기에 `domain-modeling`을 더 부릅니다. 흐름(도장)과 규율(참고서)을 분리해 둔 구조입니다.

## 핵심 스킬 전체 구성

2026-12-28 기준 `skills/engineering/` 20개와 `skills/productivity/` 7개, **27개 전부**입니다. 스킬 이름에 걸린 링크는 공식 문서 페이지(`aihero.dev/skills-<이름>`)입니다.

### Engineering — 사용자 호출 (11)

| 스킬 | 하는 일 |
| :--- | :--- |
| [`ask-matt`](https://www.aihero.dev/skills-ask-matt) | 지금 상황에 어떤 스킬·흐름이 맞는지 물으면 이 저장소의 사용자 호출 스킬 라우터가 안내. |
| [`grill-with-docs`](https://www.aihero.dev/skills-grill-with-docs) | 문서까지 남기는 grilling 세션 — 계획을 파고들며 용어를 벼리고 `GLOSSARY.md`·ADR을 그 자리에서 갱신. |
| [`triage`](https://www.aihero.dev/skills-triage) | 이슈와 외부 PR을 triage 역할 상태기계(`needs-triage`·`needs-info`·`ready-for-agent`·`ready-for-human`·`wontfix` + `bug`/`enhancement`)로 옮기고, 분류·검증·필요하면 grilling·에이전트용 브리프 작성. 트래커에 AI가 쓴 코멘트에는 `This was generated by AI during triage.` 면책 줄을 단다. |
| [`improve-codebase-architecture`](https://www.aihero.dev/skills-improve-codebase-architecture) | 코드베이스에서 모듈을 더 깊게(deepening) 만들 기회를 스캔해 **자체 HTML 리포트**로 제시 → 고르면 grilling으로 이어서 설계. |
| [`setup-matt-pocock-skills`](https://www.aihero.dev/skills-setup-matt-pocock-skills) | 저장소당 한 번 실행하는 초기 설정 — 이슈 트래커, triage 라벨, 도메인 문서 배치를 정해 `docs/agents/*.md`와 `CLAUDE.md`/`AGENTS.md`에 기록. |
| [`to-spec`](https://www.aihero.dev/skills-to-spec) | 지금까지의 대화를 스펙으로 정리해 이슈 트래커에 게시. 인터뷰 없이 이미 논의한 것만 합성. |
| [`to-tickets`](https://www.aihero.dev/skills-to-tickets) | 계획·스펙·대화를 **tracer-bullet 티켓**으로 쪼개고 각 티켓의 **blocking edge**(먼저 끝나야 하는 티켓)를 선언. 로컬 파일이면 텍스트로, 실제 트래커면 네이티브 차단 링크로. |
| [`implement`](https://www.aihero.dev/skills-implement) | 스펙·티켓의 작업을 구현. 동작을 바꾸기 전에 `/tdd`를 부르고, 타입체크·단일 테스트를 자주, 전체 테스트는 끝에 한 번. 현재 브랜치에 커밋한 뒤 `/code-review`로 리뷰. |
| [`implement-spec`](https://www.aihero.dev/skills-implement-spec) | 스펙 하나를 **통합 브랜치 하나**에 통째로 구현. 티켓을 작업 그래프로 읽고 준비된 frontier마다 구현 서브에이전트를 병렬로 돌린다. v1.3.0에서 정식 승격. |
| [`wayfinder`](https://www.aihero.dev/skills-wayfinder) | 에이전트 세션 하나로는 감당 못 할 큰 작업을 이슈 트래커의 **결정 티켓 지도**로 만들고, 하나씩 풀어 목적지까지 가는 길을 밝힌다. |
| [`retro`](https://www.aihero.dev/skills-retro) | 코딩 세션을 회고해 에이전트의 **환경**(길찾기·자동 검사·코딩 표준·steering 파일·도구) 개선안을 심각한 순으로 제안. v1.3.0에서 정식 승격. |

### Engineering — 모델 호출 (9)

| 스킬 | 하는 일 |
| :--- | :--- |
| [`prototype`](https://www.aihero.dev/skills-prototype) | 설계 질문 하나를 던지고 버릴 프로토타입을 만들어 확인. 상태·로직 질문이면 공유 가능한 HTML 한 파일, UI 질문이면 한 라우트에서 토글하는 서로 다른 UI 변형 여럿. |
| [`diagnosing-bugs`](https://www.aihero.dev/skills-diagnosing-bugs) | 어려운 버그·성능 회귀를 위한 6단계 진단 루프: **이 버그에서 red가 되는 피드백 루프 만들기** → 재현·최소화 → 가설 3~5개 순위 → 계측 → 수정·회귀 테스트 → 정리. 비밀은 `<REDACTED>`로 지우게 돼 있다. |
| [`research`](https://www.aihero.dev/skills-research) | 질문을 **1차 자료**(공식 문서·소스코드·스펙)에 대고 조사해, 주장마다 출처를 단 Markdown 파일로 저장. 백그라운드 에이전트로 돌려 그동안 다른 일을 계속한다. |
| [`tdd`](https://www.aihero.dev/skills-tdd) | red-green-refactor의 규칙 — **합의한 seam에서만** 테스트, 세로 조각(vertical slice) 하나씩, 안티패턴(구현 결합·동어반복·mock drift·수평 슬라이싱) 경계. 리팩터링은 루프가 아니라 리뷰 단계로. |
| [`domain-modeling`](https://www.aihero.dev/skills-domain-modeling) | 프로젝트의 도메인 모델을 적극적으로 벼린다 — 용어를 용어집에 대고 이의 제기, 모서리 사례 시나리오로 스트레스 테스트, `GLOSSARY.md`·ADR을 그 자리에서 갱신. |
| [`codebase-design`](https://www.aihero.dev/skills-codebase-design) | **deep module** 설계 어휘와 원칙: module·interface·depth·seam·adapter·leverage·locality. "API·컴포넌트·서비스·경계" 같은 말 대신 이 용어를 정확히 쓰게 한다. |
| [`code-review`](https://www.aihero.dev/skills-code-review) | 고정점(커밋·브랜치·태그·merge-base) 이후 diff를 **두 축**으로 병렬 서브에이전트 리뷰: Standards(저장소 코딩 표준 + Fowler 냄새 기준선)와 Spec(원래 이슈·스펙을 충실히 구현했나). |
| [`pr`](https://www.aihero.dev/skills-pr) | PR 본문의 모양 — 변경을 가장 작게 보여 주는 시각 요약, 동작 전/후 증거, merge-danger 판정(일방향문/양방향문 + 폭발 반경). 원작은 HumanLayer의 `show-me` 스킬(출처 표기). v1.3.0에서 정식 승격. |
| [`wizard`](https://www.aihero.dev/skills-wizard) | **사람만 할 수 있는 단계**(인프라 프로비저닝, 자격증명·CI 시크릿, 낯선 제3자 콘솔, 일회성 마이그레이션)를 안내하는 대화형 bash 위저드 생성. `template.sh`에 진행 표시·확인 게이트·비밀 입력·`.env` 멱등 갱신·`gh secret` 쓰기가 들어 있다. |

### Productivity — 사용자 호출 (5)

| 스킬 | 하는 일 |
| :--- | :--- |
| [`grill-me`](https://www.aihero.dev/skills-grill-me) | 계획·설계를 두고 설계 트리의 모든 갈래가 풀릴 때까지 집요하게 인터뷰. 본문은 `grilling` 호출 한 줄. |
| [`handoff`](https://www.aihero.dev/skills-handoff) | 현재 대화를 다음 에이전트가 이어받을 인수인계 문서로 압축. OS 임시 폴더(`$TMPDIR` 또는 `/tmp`)에 저장하고, "그때는 참이었지만 지금은 다를 수 있으니 상태를 확인하라"는 문장과 '제안 스킬' 절을 넣고, 비밀·개인정보는 지운다. |
| [`teach`](https://www.aihero.dev/skills-teach) | 현재 디렉터리를 여러 세션에 걸친 **상태 저장 학습 공간**으로 삼아 개념·기술을 가르친다. `MISSION.md`, HTML 레슨 `lessons/0001-...html`, 참고 자료, 학습 기록을 남긴다. |
| [`to-questionnaire`](https://www.aihero.dev/skills-to-questionnaire) | 혼자 답할 수 없는 결정을 다른 사람이 비동기로(또는 미팅에서 함께) 채울 Markdown 설문지로 만든다. 주제가 아니라 **설문을 보내는 일**(누구에게, 무엇을 돌려받을지)부터 캐묻는다. |
| [`wait-what`](https://www.aihero.dev/skills-wait-what) | 메시지가 이해되지 않을 때 던진다. 에이전트가 빠뜨린 맥락을 채워 **ASD-STE100 간이 기술 영어**와 `GLOSSARY.md` 용어로 다시 설명한다. |

### Productivity — 모델 호출 (2)

| 스킬 | 하는 일 |
| :--- | :--- |
| [`grilling`](https://www.aihero.dev/skills-grilling) | `grill-me`·`grill-with-docs`·`triage`·`wayfinder`·`improve-codebase-architecture`가 함께 쓰는 인터뷰 원형. 설계 트리를 **라운드**로 푼다 — 전제가 정해진 결정만 모은 **frontier**를 번호와 **추천 답**을 붙여 한 라운드에 묻고, 답이 오면 frontier를 다시 계산. 사실 조사는 에이전트가 하고, 결정은 사용자에게 남긴다. |
| [`writing-for-agents`](https://www.aihero.dev/skills-writing-for-agents) | 에이전트가 읽는 문서(스킬, `AGENTS.md`/`CLAUDE.md`, 포인터로 닿는 문서) 쓰기. 컨텍스트 포인터, 두 가지 부하, 정보 위계, 단계와 완료 기준, 언제 쪼갤지, leading words, 다듬기. |

### 조금 더 들여다보기 — README와 스킬 본문이 강조하는 세 가지

**① `grilling`의 질문 형식.** 스킬 본문은 라운드마다 이런 모양으로 묻게 합니다.

```
❓ **Q1** - **<질문 제목>**: <질문 본문, 선택지 포함 가능>

➡️ <추천 답>
```

- 질문마다 추천 답을 붙이고, **"예"라고 답하면 추천 답을 받아들이는 방식**으로 문장을 씁니다(v1.3.2 변경). 라운드가 끝나면 사용자의 답으로 트리가 바뀌고, 다음 frontier를 다시 계산해 다음 라운드를 묻습니다. frontier가 비면 세션이 끝나고, 사용자가 "이해가 맞다"고 확인하기 전에는 실행하지 않습니다.
- "사실(fact)을 찾는 건 에이전트의 일이지 사용자의 일이 아니다" — 파일·도구로 알 수 있는 건 서브에이전트로 찾으라고 못 박습니다.

**② `tdd`의 '합의한 seam'.**
- 좋은 테스트는 구현이 아니라 **공개 인터페이스의 동작**을 검증합니다. 코드가 통째로 바뀌어도 테스트는 살아남아야 하고, 스펙처럼 읽혀야 합니다.
- 테스트는 **사전에 합의한 seam에서만** 씁니다. 테스트 전에 seam 목록을 적어 사용자와 확인하고, 제안된 seam마다 "무엇을 잡고 무엇을 놓치는지" 한 줄을 붙입니다.
- 안티패턴: 내부 협력자를 모킹하는 **구현 결합**, 기대값을 코드와 같은 방식으로 다시 계산하는 **동어반복**, 실제 의존성이 절대 하지 않을 일을 하는 mock을 만드는 **mock drift**, 테스트를 먼저 몽땅 쓰고 구현을 나중에 쓰는 **수평 슬라이싱**(상상 속 동작을 시험하게 된다). 대신 테스트 하나 → 구현 하나의 **tracer bullet** 세로 조각으로 갑니다.

**③ `diagnosing-bugs`의 1단계가 전부다.** 스킬 본문은 "맞는 피드백 루프를 만들면 버그는 90% 고친 것(fixed)"이라고 말합니다. 실제로 "이 스킬의 전부는 1단계"라고 못 박습니다.
- 1단계의 완료 기준은 **이미 한 번 돌려 본, 한 개의 명령** — 사용자가 말한 바로 그 증상을 잡는 red-capable(이 버그에서 실패할 수 있음), 결정적, 몇 초 안에 끝남, 에이전트가 무인으로 돌릴 수 있음.
- 루프 후보 순서: 실패하는 테스트 → curl/HTTP 스크립트 → CLI + 픽스처 diff → 헤드리스 브라우저(Playwright/Puppeteer) → 캡처한 트레이스 재생 → 일회용 하네스 → 프로퍼티/퍼즈 루프 → 바이섹션 하네스 → 차분 비교 루프 → 사람 손이 꼭 필요할 때만 HITL 스크립트.
- 2단계는 재현·최소화, 3단계는 **순위 매긴 가설 3~5개**(각각 반증 가능한 예측 포함), 4단계는 가설별로 예측에 연결된 계측을 한 번에 변수 하나씩, 5단계는 수정 전 회귀 테스트(올바른 seam이 있을 때만), 6단계는 정리.
- 루프 없이 코드만 읽으며 가설을 세우려 하면 **멈추라고** 적어 둡니다. "No red-capable command, no Phase 2."

## 어디에 쓰면 좋을까? (주요 활용처)

| 이런 상황이라면 | 추천 스킬·흐름 | 남는 것 |
| :--- | :--- | :--- |
| 새 기능이 아직 흐릿할 때 | `/grill-with-docs` → `/to-spec` → `/to-tickets` → `/implement` → `/code-review` → `/retro` | 공식 사이트가 "idea→ship spine"이라 부르는 메인 플로: 인터뷰 → 스펙 → 티켓 → 구현 → 리뷰 → 회고 |
| 상의는 다 했는데 문서가 없을 때 | `/to-spec` → `/to-tickets` | 인터뷰 없이 대화 내용만 합성한 스펙과 blocking edge가 붙은 티켓 |
| 버그가 안 잡히고 추측만 늘 때 | `/diagnosing-bugs` | red-capable 피드백 루프, 최소 재현, 회귀 테스트 |
| 테스트 없이 기능을 넣기 직전 | `/tdd`(또는 `/implement`) | 합의한 seam, red-green 세로 조각, 남아도는 안티패턴 점검 |
| 코드가 점점 복잡해질 때 | `/improve-codebase-architecture` → 고른 후보를 grilling, 어휘는 `/codebase-design` | deepening 후보 HTML 리포트 → deep module 설계 논의 |
| 이슈·PR 상자가 쌓였을 때 | `/triage` | 상태 라벨과 에이전트가 집어 갈 브리프 |
| 컨텍스트가 꽉 차 다음 세션으로 넘길 때 | `/handoff` | 임시 폴더의 인수인계 문서(제안 스킬 목록 포함) |
| 나 혼자 답할 수 없는 결정이 있을 때 | `/to-questionnaire` | 다른 사람이 비동기로 채울 Markdown 설문 |
| 세션 하나로는 못 담을 큰 계획 | `/wayfinder` | 결정 티켓 지도 |
| 설계 질문 하나만 빠르게 확인 | `/prototype` | 버릴 프로토타입(HTML 한 파일 또는 UI 변형) |
| 외부 문서·API 사실이 필요할 때 | `/research` | 1차 자료에 근거한 출처 인용 Markdown(백그라운드) |
| 새로 배우고 싶을 때 | `/teach` | 미션 기반 HTML 레슨과 학습 기록 |
| 셋업·시크릿·마이그레이션을 사람이 해야 할 때 | `/wizard` | 단계별 확인 게이트가 있는 bash 위저드 |
| 뭘 쓸지 모르겠을 때 | `/ask-matt` | 상황에 맞는 스킬 라우팅 |

이 블로그처럼 한 사람이 글·미니앱·연재를 AI와 함께 굴리는 경우라면 넷이 먼저입니다. `/grill-me`로 기획을 다듬고, 긴 작업은 `/handoff`로 세션 사이에 넘기고, Rust·Go 연재처럼 여러 세션에 걸쳐 배우는 주제는 `/teach`로 현재 디렉터리에 미션·레슨·학습 기록을 쌓고, 스크립트·미니앱을 고칠 때는 `/tdd`를 씁니다. 여기에 버그가 어려울 때 `/diagnosing-bugs`, 저장소가 커졌을 때 `/improve-codebase-architecture`·`/code-review`를 더하면 실전 세트가 됩니다.

## 어떻게 쓰는지 (설치와 초기 설정)

README의 "Installation (30-second setup)"은 순서가 셋입니다 — ① 스킬 가져오기 ② `/setup-matt-pocock-skills` ③ 끝. 핵심 규칙은 **에이전트당 설치 방법을 하나만 고르라**는 것입니다. 플러그인은 스스로 업데이트되고, skills.sh는 프로젝트에 편집 가능한 파일을 복사해 두고 손으로 업데이트합니다. **둘 다 깔면 모든 스킬이 두 벌씩 생깁니다.**

### ① 에이전트별 설치 명령

| 에이전트 | 명령 | 업데이트 |
| :--- | :--- | :--- |
| **Claude Code** | `claude plugin install mattpocock-skills@claude-plugins-official` | 기본 자동 |
| **Codex** | `codex plugin marketplace add mattpocock/skills`<br>`codex plugin add mattpocock-skills@mattpocock` | 시작 시 자동 |
| **GitHub Copilot** (CLI·VS Code) | `copilot plugin marketplace add mattpocock/skills`<br>`copilot plugin install mattpocock-skills@mattpocock` | 아래 `settings.json` 설정 시 매일 자동 |
| **Gemini CLI** | `gemini skills install https://github.com/mattpocock/skills.git --path skills/engineering`<br>`gemini skills install https://github.com/mattpocock/skills.git --path skills/productivity` | 수동(둘 다 다시 실행) |
| **그 밖의 에이전트·편집 가능한 파일** | `npx skills@latest add mattpocock/skills -a <agent>` | 수동 |

GitHub Copilot은 설치 뒤 한 번 `~/.copilot/settings.json`에 아래를 추가합니다. VS Code에서는 명령 팔레트의 **Chat: Install Plugin From Source**에 `https://github.com/mattpocock/skills`를 넣어도 됩니다(매일 업데이트).

```json
{
  "extraKnownMarketplaces": {
    "mattpocock": { "source": { "source": "github", "repo": "mattpocock/skills" }, "autoUpdate": true }
  }
}
```

`npx skills` 쪽은 `-a` 뒤에 `cursor`, `opencode`, `devin`, `windsurf`, `amp`, `pi`를 넣고, 빼면 대화형으로 고릅니다. 설치기가 어떤 스킬을 가져올지 물으면 **`setup-matt-pocock-skills`를 꼭 포함**하세요. 업데이트는 `npx skills@latest update`, 새로 생긴 스킬은 `add`를 다시 실행합니다.

특정 커밋의 모습 그대로(복사본으로) 설치하려면 SHA를 고정합니다.

```bash
# 예: domain-modeling을 특정 커밋의 모습 그대로 설치 (설치기 버전도 고정)
npx skills@1.10.1 add https://github.com/mattpocock/skills/tree/<full-sha>/skills/engineering/domain-modeling --copy
```

이때 `skills-lock.json`에 설치한 커밋이 기록됩니다.

### ② `/setup-matt-pocock-skills` — 저장소마다 한 번

에이전트에서 저장소마다 한 번 실행합니다. README 기준으로 세 가지를 묻습니다.

1. **이슈 트래커** — GitHub(기본, `gh` CLI) · GitLab(`glab` CLI) · 로컬 마크다운(`.scratch/<feature>/`) · 그 밖의 것(Jira·Linear 등은 워크플로를 한 단락으로 설명).
2. **triage 라벨** — 이슈를 분류할 때 다는 라벨. 기본은 다섯 역할: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`.
3. **문서 위치** — `GLOSSARY.md`와 ADR을 어디에 둘지. 기본은 저장소 루트의 `GLOSSARY.md` + `docs/adr/`(single-context)이고, bounded context가 여럿일 때만 `GLOSSARY-MAP.md`(multi-context)를 제안합니다.

실제로는 스킬이 저장소를 먼저 살펴(`git remote`, `CLAUDE.md`/`AGENTS.md`, 기존 `GLOSSARY.md`·`docs/adr/` 등) 초안을 보여 주고 확인을 받은 뒤 다음을 씁니다.

- `docs/agents/issue-tracker.md` · `docs/agents/triage-labels.md`(triage 설치 시) · `docs/agents/domain.md`
- `CLAUDE.md`가 있으면 그것을, 없으면 `AGENTS.md`의 `## Agent skills` 블록. 둘 다 없으면 어느 걸 만들지 사용자에게 묻습니다. **이미 `CLAUDE.md`가 있으면 `AGENTS.md`를 새로 만들지 않습니다.**
- GitHub/GitLab 트래커면 없는 triage 라벨을 만듭니다(`gh label create`).

예전 `CONTEXT.md`·`CONTEXT-MAP.md`가 용어집이라면 `GLOSSARY.md`·`GLOSSARY-MAP.md`로 `git mv`할 것도 제안합니다(v1.3에서 이름이 바뀜).

### ③ 첫 흐름

설치가 끝나면 에이전트에게 `/ask-matt`로 뭘 쓸지 물어봐도 되고, 바로 메인 플로를 타도 됩니다.

```text
/grill-with-docs  →  /to-spec  →  /to-tickets  →  /implement  →  /code-review  →  /retro
```

- `/grill-with-docs`는 질문하면서 `GLOSSARY.md`와 `docs/adr/`에 결정을 남깁니다.
- `/implement`는 동작을 바꾸기 전에 `/tdd`를 부르고, 끝나면 현재 브랜치에 커밋한 뒤 `/code-review`로 두 축 리뷰를 겁니다.
- 리뷰에서 나온 수정은 추가 커밋으로 쌓습니다.

## 사용 시 꼭 챙길 주의사항

- **중복 설치 금지.** README 첫 문단 그대로 "Pick one per agent, because installing both gives you every skill twice." 플러그인(관리형, 읽기 전용, 자동 업데이트)과 skills.sh(프로젝트에 복사되는 편집 가능 파일, 수동 업데이트)는 목적이 다릅니다. 스킬을 직접 고치고 싶으면 skills.sh, 손대지 않고 최신만 받고 싶으면 플러그인입니다.
- **스킬 수에 속지 않기.** [skills.sh](https://skills.sh/mattpocock/skills)는 58개를 센다고 표시하지만, 저장소 현재 디렉터리는 39개이고 플러그인에 실리는 승격 스킬은 **27개**입니다. 58에는 `in-progress`(9)와 `misc`(3), 그리고 현재 저장소에 없는 옛 이름 19개가 섞여 있습니다. `in-progress`는 "공개 베타 — 바뀌거나 사라질 수 있다"고 밝히므로 운영용으로는 승격 27개 기준으로 고르세요.
- **에이전트가 이슈 트래커와 내 파일에 씁니다.** `/to-spec`·`/to-tickets`는 이슈를 만들고, `/triage`는 이슈·PR에 라벨을 붙이고 코멘트를 답니다. `/setup-matt-pocock-skills`는 라벨을 만들고 `CLAUDE.md`/`AGENTS.md`를 편집합니다. `/implement`는 현재 브랜치에 커밋하고, `/implement-spec`은 통합 브랜치·워크트리·서브에이전트를 만듭니다. 회사 저장소라면 로컬 마크다운 트래커나 개인 저장소에서 먼저 시험해 보세요.
- **모델이 스스로 부르는 스킬이 11개나 됩니다.** `tdd`·`diagnosing-bugs`·`code-review`·`grilling` 같은 모델 호출 스킬은 사용자가 부를 수도 있지만 에이전트가 자동으로 꺼내 쓰기도 합니다. 자동 호출이 부담스러우면 해당 스킬을 설치 목록에서 빼거나 `disable-model-invocation` 설정을 켜세요. 반대로 사용자 호출 16개는 사람이 부르지 않으면 실행되지 않습니다.
- **`npx skills`는 제3자 CLI입니다.** Vercel Labs의 `skills` CLI를 `npx`로 내려받아 실행합니다. 특정 SHA를 고정(`--copy`)하고 `skills-lock.json`을 커밋 관리하세요. 처음 쓰는 스킬은 샌드박스나 테스트 저장소에서 먼저 돌려 보는 편이 좋습니다.
- **릴리스 태그와 `main`은 다릅니다.** 최신 릴리스는 `v1.3.2`(2026-10-29)이지만 `main`은 그 뒤 77커밋 앞서 있고, 2026-12-28 06:33 KST에도 커밋이 들어왔습니다. `skills.sh`는 저장소의 파일을 그대로 가져옵니다. 재현성이 필요하면 SHA 고정을 쓰세요.
- **템플릿이 바뀌면 설정을 새로 받으세요.** CHANGELOG v1.3.2 항목은 "Re-run /setup-matt-pocock-skills to refresh docs/agents/"를 다시 실행하라는 문장을 여러 곳에 넣고 있습니다. 스킬은 플러그인으로 최신이 되지만, 저장소에 써 둔 `docs/agents/*.md`는 다시 실행해야 갱신됩니다.
- **서브에이전트의 컨텍스트.** 저장소 AGENTS.md는 "서브에이전트를 부르는 스킬은 반드시 **새 컨텍스트 창**으로 시작하라고 말하라"고 적습니다. Codex처럼 부모 대화를 기본으로 fork하는 하네스는 컨텍스트 절약이라는 서브에이전트의 취지를 지워 버립니다.
- **`improve-codebase-architecture`는 HTML에 외부 CDN을 씁니다.** 리포트는 임시 폴더에 자체 HTML로 쓰이는데, 스타일에 Tailwind CDN, 그림에 Mermaid CDN을 씁니다. 사내망에서 CDN이 막히면 그림이 안 그려질 수 있습니다.
- **보안·비밀.** `diagnosing-bugs`는 명령 출력·트레이스의 비밀을 `<REDACTED>`로 지우라고 요구하고, `handoff`도 API 키·비밀번호·개인정보를 지우라고 합니다. 그러나 스킬은 지침일 뿐 강제 장치는 아닙니다. 스킬이 요구하는 도구·권한을 확인하고, 사내 규정상 외부 도구·API에 코드가 나가면 안 되는 환경이면 어떤 에이전트·모델로 도는지 먼저 확인하세요.
- **기여는 사실상 닫혀 있습니다.** SCOPE.md는 새 스킬 제안·기여를 닫고, 이슈도 "실제 세션에서 관찰된 실패"가 있고 철학에 맞아야 받습니다. 동작을 기존 스킬 조합으로 만들 수 있으면 새 스킬을 만들지 않습니다. 커스터마이즈는 각자 포크나 자기 `CLAUDE.md`/`AGENTS.md`에서 하라는 게 저장소 방침입니다.

## 오늘의 실무 포인트 (인사이트)

**첫째, 어제 소개한 [VoltAgent/claude-code-skills](/claude-code-skills-directory/)와는 정반대 전략입니다.** 그 글의 결론은 "1,445개 목록의 디렉터리에서 내 스택에 맞는 공식 팀 스킬 2~3개만 골라, 커밋을 고정해 쓰라"였습니다. mattpocock/skills는 숫자를 늘리는 대신 **27개로 줄이고 버렸습니다**. SCOPE.md의 기준은 "실제 세션에서 관찰된 실패"이고, 새 스킬 제안은 닫았으며, 기존 스킬 조합으로 되는 것은 만들지 않고, `misc`는 동결했습니다. ★ 358k는 "많아서"가 아니라 "한 엔지니어가 매일 쓰는 것만 남겼다"는 신호로 봐야 합니다. 도입 전에는 지난 글의 체크리스트(출처 확인·커밋 고정)와 이 글의 원칙(작게 시작)을 함께 쓰면 좋습니다.

**둘째, 모두가 같은 질문을 합니다 — '누가 통제권을 갖는가'.** GSD·BMAD·Spec-Kit은 프로세스 전체를 프레임워크에 넘깁니다. 이 스킬들의 4가지 장치는 전부 통제권을 개발자 쪽에 남기는 일을 합니다. 질문마다 추천 답을 붙여 "예"로 수락하게 만드는 grilling(결정은 사람), 테스트 전에 seam을 합의하는 tdd(시험 지점은 사람), 16개 스킬의 `disable-model-invocation: true`(호출은 사람). AI에게 일을 맡기되 판단 기준은 넘기지 않는 설계입니다. 한 줄로: **"에이전트가 더 많이 일하게 하되, 더 많이 결정하게는 하지 않는다."**

**셋째, 스킬 하나보다 '사슬'이 중요합니다.** `/to-tickets`의 티켓은 각자 blocking edge를 갖고, `/implement-spec`은 그걸 작업 그래프로 읽어 frontier만큼 병렬로 서브에이전트를 돌립니다. `/code-review`는 Standards와 Spec 두 축을 병렬로 보고, `/retro`가 그 세션의 환경을 고칩니다. 각 스킬은 작아도 출력이 다음 스킬의 입력이 되는 구조라, 한 단계씩 손보면 전체가 나아집니다(공식 사이트의 "Skills form a chain").

**넷째, 금융·보안 실무자에게 그대로 쓸 수 있는 부품이 있습니다.** `/code-review`의 두 축(저장소 표준 + Fowler 냄새 기준선, 그리고 원래 스펙 충족 여부)과 `/tdd`의 안티패턴 목록(구현 결합·동어반복·mock drift·수평 슬라이싱)은 사내 코드 리뷰 체크리스트로 옮겨 적기 좋습니다. `writing-for-agents`는 `AGENTS.md`·스킬·포인터 문서를 쓰는 법을 다루므로, 사내 에이전트 운영 가이드의 뼈대로 쓸 수 있습니다. 다만 `/setup-matt-pocock-skills`·`/triage`·`/to-tickets`가 이슈 트래커에 실제로 글을 쓰고 라벨을 만든다는 점은 사내 정책 확인이 먼저입니다.

**다섯째, 작게 시작하는 편이 이깁니다.** 27개를 한꺼번에 켜면 모델 호출 스킬의 자동 실행과 컨텍스트 비용이 함께 늘어납니다. 개인 프로젝트라면 `/grill-me`·`/handoff`·`/teach`·`/tdd` 4개에서 출발해, 버그가 어려울 때 `/diagnosing-bugs`, 리뷰가 필요할 때 `/code-review`를 더하는 식이 현실적입니다.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요? 라이선스는 어떻게 되나요?

저장소·스킬은 **MIT 라이선스**(© 2026 Matt Pocock)라 무료로 쓰고 고칠 수 있습니다. 돈이 드는 쪽은 스킬을 돌리는 에이전트(Claude Code·Codex·Copilot·Gemini CLI 등)의 구독·API 요금입니다. 뉴스레터(약 6만 구독자)와 7레슨 이메일 코스는 별도입니다.

### Q. Claude Code 전용인가요? 다른 에이전트에서도 되나요?

아니요. README에 Claude Code·Codex·GitHub Copilot(CLI·VS Code)·Gemini CLI 설치법이 있고, `npx skills` 쪽은 `cursor`·`opencode`·`devin`·`windsurf`·`amp`·`pi`를 명시합니다. README는 "any model에서 동작한다"고 적고, AI Hero 사이트도 Claude Code·Cursor·Codex·Amp·Copilot을 듭니다.

### Q. 지난번에 소개한 VoltAgent/claude-code-skills와는 뭐가 다른가요?

[VoltAgent/claude-code-skills](/claude-code-skills-directory/)는 개발팀·업체 공식 스킬 1,445개 항목(README 배지 1,800+)을 모은 **디렉터리(링크 목록)**이고, 스킬 코드는 각 원작자 저장소에 있습니다. mattpocock/skills는 한 사람이 매일 쓰는 스킬 27개의 **실제 코드**가 있는 저장소이고, 특히 인터뷰(grilling)·스펙·티켓·TDD·아키텍처 개선 같은 **개발 워크플로 자체**를 다룹니다. 둘은 경쟁이 아니라 역할이 다릅니다 — 문서·디자인·보안 리뷰 같은 공식 팀 스킬은 VoltAgent에서, 내가 일하는 순서(질문→스펙→티켓→구현→리뷰)는 mattpocock/skills에서 고르면 됩니다.

### Q. 27개를 다 설치해야 하나요?

아니요. 플러그인 설치는 전체 세트를 한 번에 깔지만, `npx skills@latest add mattpocock/skills`는 설치기가 어떤 스킬을 가져올지 물어봅니다(이때 `setup-matt-pocock-skills`를 꼭 포함). 개인적으로는 4~6개부터 권합니다.

### Q. 스킬이 내 저장소에 무슨 일을 하나요? 되돌릴 수 있나요?

스킬은 지침서라 스스로 무엇도 바꾸지 않지만, 그 지침을 받은 **에이전트**가 파일·이슈를 바꿉니다. `/setup-matt-pocock-skills`는 `docs/agents/*.md`와 `CLAUDE.md`/`AGENTS.md`를 쓰고 라벨을 만들고, `/to-spec`·`/to-tickets`·`/triage`는 이슈·라벨·코멘트를 만들고, `/implement`는 커밋합니다. Git으로 되돌릴 수 있는 것(문서·커밋)은 `git diff`로 확인하면 되고, 이슈 트래커에 올라간 것은 외부에 남습니다. 처음에는 테스트 저장소나 로컬 마크다운 트래커로 써 보세요.

### Q. 매번 `/setup-matt-pocock-skills`를 실행해야 하나요?

저장소마다 **한 번**입니다. 그 뒤에는 `docs/agents/*.md`를 직접 고쳐 써도 됩니다. 이슈 트래커를 바꾸거나, 템플릿이 바뀐 뒤 `docs/agents/`를 최신으로 맞출 때만 다시 실행합니다. CHANGELOG v1.3.2도 템플릿이 바뀌었으니 재실행하라고 적고 있습니다.

### Q. 최신 버전은 무엇인가요? 태그는 10월이 마지막인데요.

공식 최신 릴리스는 **`v1.3.2`**(2026-10-29)이고 `package.json`·플러그인 버전도 1.3.2입니다. 다만 `main`은 그 뒤로 77개 커밋이 더 쌓여 있고(2026-12-28 06:33 KST 커밋까지) 거의 매일 바뀝니다. README 기준으로 플러그인은 스스로 업데이트되고, `skills.sh`·Gemini CLI는 수동 업데이트입니다. 같은 동작을 재현해야 한다면 SHA를 고정하세요.

## 원문 및 관련 링크

- GitHub 저장소: [https://github.com/mattpocock/skills](https://github.com/mattpocock/skills) · [README](https://github.com/mattpocock/skills/blob/main/README.md) · [Releases](https://github.com/mattpocock/skills/releases) · [v1.3.2](https://github.com/mattpocock/skills/releases/tag/v1.3.2) · [CHANGELOG.md](https://github.com/mattpocock/skills/blob/main/CHANGELOG.md)
- 공식 사이트: [https://aihero.dev/skills](https://aihero.dev/skills) · 스킬 문서 예: [tdd](https://www.aihero.dev/skills-tdd) · [grill-with-docs](https://www.aihero.dev/skills-grill-with-docs) · [diagnosing-bugs](https://www.aihero.dev/skills-diagnosing-bugs) · [improve-codebase-architecture](https://www.aihero.dev/skills-improve-codebase-architecture)
- 설치 집계: [https://skills.sh/mattpocock/skills](https://skills.sh/mattpocock/skills) · 뉴스레터: [https://www.aihero.dev/s/skills-newsletter](https://www.aihero.dev/s/skills-newsletter)
- 저장소 규칙: [SCOPE.md](https://github.com/mattpocock/skills/blob/main/SCOPE.md) · [AGENTS.md](https://github.com/mattpocock/skills/blob/main/AGENTS.md) · [CONTRIBUTING.md](https://github.com/mattpocock/skills/blob/main/CONTRIBUTING.md) · [LICENSE (MIT)](https://github.com/mattpocock/skills/blob/main/LICENSE)
- 플러그인 정의: [.claude-plugin/plugin.json](https://github.com/mattpocock/skills/blob/main/.claude-plugin/plugin.json) · [.claude-plugin/marketplace.json](https://github.com/mattpocock/skills/blob/main/.claude-plugin/marketplace.json)
- 스킬 소스: [skills/engineering](https://github.com/mattpocock/skills/tree/main/skills/engineering) · [skills/productivity](https://github.com/mattpocock/skills/tree/main/skills/productivity) · [skills/in-progress](https://github.com/mattpocock/skills/tree/main/skills/in-progress) · [skills/misc](https://github.com/mattpocock/skills/tree/main/skills/misc)
- 스킬 본문 예: [grilling](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md) · [tdd](https://github.com/mattpocock/skills/blob/main/skills/engineering/tdd/SKILL.md) · [diagnosing-bugs](https://github.com/mattpocock/skills/blob/main/skills/engineering/diagnosing-bugs/SKILL.md) · [setup-matt-pocock-skills](https://github.com/mattpocock/skills/blob/main/skills/engineering/setup-matt-pocock-skills/SKILL.md)
- 관련 글: [VoltAgent/claude-code-skills — 공식 팀이 만든 1,800+ AI 에이전트 스킬 모음](https://blog.hoduri.com/claude-code-skills-directory/)

> 기준: 저장소 메타데이터(별 358,578 · 포크 30,358 · `open_issues_count` 227 = 열린 이슈 187 + 열린 PR 40 · 구독자 1,801 · 기여자 API 5명 · 생성 2026-02-03 20:15 KST · `pushed_at` 2026-12-28 06:34 KST · 최신 커밋 `a4351dd` · 최신 태그 `v1.3.2`(2026-10-29 19:27 KST), `main`이 77커밋 앞 · 언어 Shell/JavaScript · MIT)는 2026-12-28 07:32~07:43 KST GitHub API 조회 값이며, 스킬 27종의 목록과 역할은 같은 날 `skills/engineering/*`(20)·`skills/productivity/*`(7)의 `SKILL.md`와 README, `AGENTS.md`, `SCOPE.md`, `.claude-plugin/plugin.json`을 직접 확인해 정리했습니다. OG 카드 수치와 skills.sh 집계(58 skills)는 각 서비스가 표시하는 스냅샷입니다. 스킬과 저장소는 계속 바뀌므로 설치 전 최신 README를 다시 확인하세요.
