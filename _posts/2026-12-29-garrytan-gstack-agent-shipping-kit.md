---
layout: post
title: "[오픈소스 추천] garrytan/gstack — 에이전트가 쓴 코드를 리뷰·파괴 명령 가드·증거 PR로 믿고 배포하는 코딩 에이전트 스킬 세트 (★ 146,259 · MIT · v1.116.1.0)"
description: "YC CEO Garry Tan의 코딩 에이전트 스킬 세트 gstack. /office-hours·/review·/gstack-ship 워크플로, 파괴 명령 가드와 /freeze, 설치·훅·텔레메트리·보안 주의점까지 정리합니다."
date: 2026-12-29 14:10:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "gstack", "ClaudeCode", "AI에이전트", "코드리뷰", "YCombinator"]
image:
  path: /images/gstack-og.png
  alt: "garrytan/gstack GitHub OpenGraph 카드 — Ship agent-written code you can trust: review, QA, a destructive-command guard and PRs that carry their own evidence, for Claude Code and other coding agents. — Contributors 306 · Issues 37 · Stars 146k · Forks 22k"
permalink: /garrytan-gstack-agent-shipping-kit/
---

코딩 에이전트가 코드를 쓰는 속도는 이제 사람을 앞지릅니다. 문제는 그 코드를 **믿고 머지·배포하는 일**입니다. 테스트는 통과하는데 페이지네이션 경계에서 주문이 빠지고, PR 설명은 “완료”라고만 적혀 있으며, 에이전트가 셸을 열어 `rm -rf src`나 `git push --force main`을 칠 수도 있습니다. [garrytan/gstack](https://github.com/garrytan/gstack)은 이 마지막 구간을 겨냥한 **코딩 에이전트용 스킬 세트**입니다.

저장소 한 줄 소개는 **“Ship agent-written code you can trust: review, QA, a destructive-command guard and PRs that carry their own evidence, for Claude Code and other coding agents.”** — 리뷰, QA, 파괴 명령 가드, 그리고 근거를 스스로 달고 오는 PR로 에이전트가 쓴 코드를 믿고 배포하도록 돕는 도구라는 뜻입니다. 만든 사람은 **Garry Tan**으로 README에 스스로 **Y Combinator의 President & CEO**라고 밝히고 있으며, MIT 라이선스로 무료 공개돼 있습니다. 저장소는 **2026-03-12 06:22 KST**에 열렸고, 이 글을 쓰는 **2026-12-29 14:14 KST** 기준 별 **146,259**개 · 포크 **21,570**개, 주 언어는 **TypeScript**(91.6%)입니다. 최신 릴리스는 **2026-12-29 08:28 KST**에 나온 **`v1.116.1.0`**입니다.

> **이미지 안내**: 맨 위 대표 이미지는 저장소의 GitHub OpenGraph 카드(`1200×600`)를 Chirpy 대표 박스 비율(40:21)에 맞춰 위아래에 흰 여백 15px씩을 넣어 `1200×630`으로 만든 것입니다. 카드에는 `garrytan/gstack`, 저장소 설명 문장, Garry Tan 프로필 사진, 그리고 `306 Contributors · 37 Issues · 146k Stars · 22k Forks`가 찍혀 있습니다. 이 숫자는 카드가 만들어질 당시의 스냅샷이라 아래 표의 API 실측(★ 146,259 · 포크 21,570 · 열린 이슈 37 + 열린 PR 38 · 기여자 REST API 이름 있는 계정 16개)과 차이가 있으며, 특히 Contributors 306이 왜 다른지는 아래 ‘숫자 이야기’에서 풀어 두었습니다.

## 3줄 핵심 요약

- **에이전트 작업의 세 관문을 명령 하나씩으로 나눴다**: `/office-hours`는 짓기 전에 아이디어를 질문으로 다듬어 설계 문서를 쓰고, `/review`는 브랜치의 변경(커밋 안 한 작업 포함)을 읽어 **증명할 수 있는 버그만 고치고** 커밋·푸시는 하지 않으며, `/gstack-ship`은 베이스 브랜치 병합·테스트·키 스캔을 거쳐 **무엇을 어떻게 테스트했고 어떻게 되돌리는지 적은 PR**을 엽니다. 기본 설치에는 핵심 10개 스킬과 업데이터(`/gstack-upgrade`)가 들어가고, 새 Claude Code 세션에 추가되는 컨텍스트는 **753토큰**뿐입니다(전체 63개 스킬은 팩으로 선택 설치). ★ **146,259** · 포크 **21,570** · 열린 이슈 **37** + 열린 PR **38** · **MIT** · 최신 **`v1.116.1.0`**(2026-12-29 08:28 KST) · TypeScript 91.6%.
- **사고 예방 장치를 훅으로 기본 켜 둔다**: Claude Code에서는 `~/.claude/settings.json`에 **파괴 명령 가드**(모든 Bash·PowerShell 명령 검사)와 세션 로그 마감 훅 두 개가 기본 등록되고, `/freeze`는 편집을 한 폴더 안으로 가둡니다. README 기준 v1.115.0.0에서 에이전트 명령 **254,322개**를 재생했을 때 파괴적 명령 **948개 중 931개**를 잡았고, 무해한 명령을 잘못 묻거나 막은 비율은 **0.39%**였습니다. 다만 사람이 자리에 없는 `claude -p`·Agent SDK 실행에서는 948개 중 **5개만 차단**하고 대부분 경고에 그쳤습니다.
- **솔직한 성적표와 빠른 보안 수정이 이 프로젝트의 성격이다**: README는 Claude Opus 5.6 기준으로 **아직 어떤 스킬도 명확한 이점을 보이지 못했다**고 적고, 비용만 되고 성과가 없던 `/qa`·`/design-review`는 삭제했습니다. 최신 `v1.116.1.0`은 **보안 수정 포함**을 권고하며, gbrain에 저장된 노트에 비밀번호·키가 남을 수 있던 문제를 다룹니다. 새 설치에서는 익명 사용 집계(텔레메트리)가 기본 켜짐이고, 외부 모델 리뷰는 코드·계획을 다른 제공자에게 보내므로 도입 전에 스위치를 확인해야 합니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [garrytan/gstack](https://github.com/garrytan/gstack) · 기본 브랜치 `main` · **2026-03-12 06:22 KST** 생성 · 저장소 크기 **360,168 KB**(약 351.7 MB) · 파일 **5,046개**(재귀 트리 기준) · GitHub 주제 5개(`agent-skills`, `ai-agents`, `claude-code`, `code-review`, `codex`) · Discussions 없음 · 홈페이지 필드 없음(README가 문서 역할) |
| 별 · 포크 · 이슈 | ★ **146,259** · 포크 **21,570** · 구독자 **761** · `open_issues_count` **75** = **열린 이슈 37 + 열린 PR 38** · 이슈 누적 1,435개(열린 37 + 닫힌 1,398) · PR 누적 4,496개(열린 38 + 닫힌 4,458) · 기여자 REST API: 이름 있는 계정 **16개**(사람 14 + 봇 2) + 이메일만 있는 익명 저자 2명 — 2026-12-29 14:14 KST GitHub API 조회 기준 |
| 릴리스 · 커밋 | 최신 **`v1.116.1.0`**(2026-12-29 08:28 KST) · `v1.116.0.0`(2026-12-28 08:26 KST) · `v1.115.0.0`(2026-12-26 14:49 KST) · 릴리스 **48개**·태그 **48개**(가장 오래된 릴리스 `v1.91.242.0`, 2026-10-26 21:01 KST) · `main` 누적 커밋 **2,229개**(그중 `garrytan` **2,175개**) · 최신 커밋 `8399c65`(2026-12-29 14:08 KST, “Ten fixes from people outside the project, tested and landed together (#5983)”) · 최근 푸시 2026-12-29 14:12 KST · 브랜치 **2,641개** |
| 언어 · 라이선스 | **TypeScript 52,305,111 B(91.6%)** · Shell 2,941,492 B(5.2%) · Go Template 1,162,192 B(2.0%) · JavaScript 505,536 B(0.9%) · 그 밖에 Awk·CSS·Swift·Python·HTML·PowerShell·PLpgSQL · **MIT** |
| 요구 사양 | [Git](https://git-scm.com/) · [Bun](https://bun.sh/) **v1.4.2+**(테스트 기준 버전, 1.3.3 미만은 거부 — 프로젝트 `.env`를 읽을 수 있는 버전이라며 막음. `--yes`를 주면 체크섬 검증된 Bun을 대신 설치) · Windows는 [Node.js](https://nodejs.org/) 추가 · 호스트: Claude Code, Codex CLI, Capy 또는 [docs/hosts.md](https://github.com/garrytan/gstack/blob/main/docs/hosts.md)의 다른 에이전트 · macOS는 [Aside](https://aside.com) 브라우저(macOS 15+) 권장(없으면 자체 Chromium 빌드) |
| 지원 등급 | **전체 지원**: macOS·Linux, Claude·OpenAI 모델(호스트·리뷰어 모두) · **최소 지원**: Windows(Git Bash/WSL), Gemini 모델 — “완전히 망가지지 않은 수준 이상은 약속하지 않는다”고 [docs/support-tiers.md](https://github.com/garrytan/gstack/blob/main/docs/support-tiers.md)에 명시 |
| 구성 | 스킬 **63개**(기본 core 10 + 업데이터, 나머지는 선택 팩) · Claude Code 훅(파괴 명령 가드 기본 켜짐, 타임라인 Stop 훅 기본 켜짐) · 컴파일 바이너리(`browse`, `design`, `pdf` 등) · 브라우저 엔진 2종(Aside 우선, 없으면 번들 Chromium) · Claude Code 플러그인 마켓 · 팀 모드 |
| 만든 곳 | **Garry Tan**(README 기준 Y Combinator President & CEO · X [@garrytan](https://x.com/garrytan)) · 평가 결과 공개 저장소 [garrytan/gstack-evals](https://github.com/garrytan/gstack-evals) · 보안 신고 [GHSA 비공개 신고](https://github.com/garrytan/gstack/security/advisories/new) |

> **숫자 이야기**: 공식 OpenGraph 카드에는 **Contributors 306 · Issues 37 · Stars 146k · Forks 22k**가 찍혀 있습니다. 2026-12-29 14:14 KST API 실측과 맞는 값은 **Issues 37**(열린 이슈 37건과 정확히 일치, `open_issues_count` 75는 여기에 열린 PR 38건을 더한 값) · **Stars 146k**(146,259) · **Forks 22k**(21,570)입니다. **Contributors 306**만 실측과 크게 다릅니다. REST API `/contributors`가 돌려주는 이름 있는 계정은 **16개**(`garrytan` 2,175커밋, `test22345` 17, `16francej` 7, `time-attack` 6, `github-actions[bot]` 5, `dependabot[bot]` 4, 그 외 1커밋 계정 10개)에 이메일만 있는 익명 저자 2명을 더한 규모입니다. 최근 커밋 100개의 메시지를 세어 보면 `Co-authored-by` 트레일러가 **140줄**(그중 `capy-ai[bot]` 110줄) 붙어 있어, GitHub 저장소 화면·OG 카드가 세는 Contributors 수는 공동 작성자(co-author)까지 포함하는 GitHub 자체 집계로 보입니다(이 해석은 관찰에 근거한 추정입니다). 참고로 약 30분 전 브리핑 조회(13:41 KST)의 ★ 146,253 · `open_issues_count` 86에서 ★ 146,259 · 열린 PR 38개로 조금 움직였는데, 이 저장소는 PR이 몇 분 단위로 머지·정리될 만큼 활동이 빠릅니다. 숫자는 모두 조회 시점의 스냅샷입니다.

## 프로젝트 소개: “명령 세 개로 시작해서, 증거가 붙은 PR로 끝낸다”

### 누가, 왜 만들었나

gstack은 README 첫 줄에서 스스로를 **“코딩 에이전트를 위한 명령 세트”**라고 소개합니다. 하나는 짓기 전에 아이디어를 질문하고(`/office-hours`), 하나는 변경을 리뷰하고(`/review`), 하나는 무엇이 검증됐는지 말하는 PR을 엽니다(`/gstack-ship`). 대상은 Claude Code, Codex CLI, 또는 다른 코딩 에이전트로 제품을 만드는 사람입니다. Garry Tan은 X(트위터)에서 공개적으로 활동하는 YC 대표이자 이 저장소의 주 저자이며, 최근 100개 커밋 메시지에도 그가 직접 올린 변경과 외부 기여분(#5983)이 섞여 있습니다. 라이선스는 MIT이고 README 마지막 줄은 “MIT licensed. Free forever.”입니다.

저장소가 다루는 문제의식은 세 가지입니다. 첫째, **테스트를 통과해도 리뷰가 놓치는 버그**가 있다는 것. 둘째, **에이전트가 실행하는 파괴적 명령**(재귀 삭제, `DROP TABLE`, 기본 브랜치 강제 푸시, `git reset --hard`)이 사고로 이어진다는 것. 셋째, **PR이 “완료”라고만 말하고 근거를 말하지 않는다**는 것입니다. gstack은 이 셋을 각각 스킬, PreToolUse 훅, `/gstack-ship`의 PR 본문 규격으로 대응시킵니다.

### gstack 루프 — 설계 문서에서 증거 PR까지

README에 실린 흐름은 이렇습니다.

1. `/office-hours`가 아이디어를 한 번에 한 질문씩 다듬고 2~3가지 구현 대안을 제시한 뒤 설계 문서를 씁니다(코드는 쓰지 않음).
2. `/autoplan`이 요청을 승인받을 하나의 계획으로 바꿉니다.
3. 에이전트가 구현합니다.
4. `/review`가 심각한 버그를 찾아 **증명할 수 있는 것은 고치고**, 설계 선택이 필요한 것은 사람에게 묻습니다.
5. 에이전트가 앱을 직접 테스트하고 깨지는 것을 고칩니다.
6. `/gstack-ship`이 PR을 열며 무엇을 확인했는지 보여줍니다.
7. Claude Code에서는 그 사이 모든 셸 명령을 파괴 명령 가드가 검사합니다.

### 먼저 쓸 세 명령

| 명령 | 언제 | 하는 일 | 하지 않는 일 |
| :--- | :--- | :--- | :--- |
| `/office-hours` | 짓기 전 | 아이디어를 질문으로 파고들어 설계 문서 작성, 구현 대안 2~3가지 제시. 지휘자는 ‘YC Office Hours’ 역할 | 코드 작성 |
| `/review` | 변경이 생겼을 때 | 브랜치의 모든 변경(커밋 안 한 작업 포함)을 읽고 **증명 가능한 버그**를 고침. 되돌리기로 피해가 회복되지 않는 변경이거나 요청하면 레드팀·두 번째 모델을 추가 | 커밋·푸시. 설계 선택은 대신 결정하지 않고 질문 |
| `/gstack-ship` | 배포할 준비가 됐을 때 | 베이스 브랜치를 합치고 프로젝트 테스트를 돌리고 문서를 확인하고 커밋 메시지의 키를 스캔한 뒤 푸시하고 PR 생성·갱신. PR에 무엇을 테스트했고 어떻게 되돌리는지 기록 | 자동 머지(머지는 요청했을 때만, 테스트한 정확한 커밋만) |

Codex CLI에서는 `/` 대신 `$`로 부릅니다(`$review`, `$gstack-ship`, `$office-hours`).

### 리뷰 결과는 이런 모습이다

README는 작은 데모 숍의 주문 목록에 페이지를 추가하고 버그를 심어 둔 뒤 `/review`를 돌린 사례를 싣습니다. 테스트는 통과했지만 리뷰는 이렇게 답했습니다.

```text
Pre-Landing Review: 3 issues (1 critical, 2 informational)

[CRITICAL] src/orders.js:7 - page 1 skipped the 20 newest orders. Fixed.
  Pages count from 1, but the offset was page * PAGE_SIZE.
  A customer with 5 orders saw none.

[INFORMATIONAL] test/orders.test.js:7 - the rewritten test lost its key checks. Open.
  It still passes if I put the page bug back.

[INFORMATIONAL] src/server.js:14 - page isn't validated. Open.
  ?page=abc gives no orders.

Your call
1. The dropped test checks:  A) Restore them (recommended)  B) Keep the test as is ...
2. A bad page value:         A) Return a 400 (recommended)  B) Fall back to page 1
```

‘고쳤다(Fixed)’와 ‘열려 있다(Open)’를 구분하고, 사람이 정할 것은 선택지로 돌려줍니다. 전체 변경과 답변은 저장소의 [docs/example-review.md](https://github.com/garrytan/gstack/blob/main/docs/example-review.md)에 있습니다.

### 이 버전에 대해 우리가 아는 것 — 스스로 공개한 성적표

README의 “What we know about this version”은 v1.116.1.0(2026-12-28) 기준으로 직접 측정한 결과를 숨기지 않고 적습니다. 돈이 드는 평가를 돌려 이기면 남기고 **지면 지우는** 방식이라, 도입 여부를 판단할 근거가 README 안에 있습니다.

| Claude Opus 5.6 기준 | gstack 없이 같은 모델과 비교한 결과 |
| :--- | :--- |
| `/review` | 이 버전·v1.115.0.0 모두 불명확. 아래 숫자 참고 |
| `/gstack-ship` | 이점 미확인. gstack 없는 Opus 5.6이 어려운 브랜치 11개 중 9개를 세 번 모두 맞혀 개선 여지가 없었고, 그래서 스킬을 돌리지 않았다 |
| `/plan-eng-review`, `/autoplan` | 이 버전에서는 비교 안 함. 11월 Opus 5.5에서 구버전은 실제 버그 64개에서 명확한 차이 없음 |
| `/plan-ceo-review`, `/office-hours` | 이 버전에서는 비교 안 함 |
| `/qa` | 동점(심어 둔 버그를 같은 수만큼 찾음), 비용은 약 2배. **삭제됨** |
| `/design-review` | 패배(평범한 요청이 더 적은 비용으로 더 나은 페이지 생성). **삭제됨** |

- **`/review` 숫자**: 이 버전(커밋 `712b5085`에서 테스트, 이후 소수 수정)은 PR 19개에서 실행으로 증명 가능한 심각한 문제 **35개**를 찾았고 회당 비용 **$1.33**. 평범한 리뷰 1회는 25개($0.46), 4회 합치면 44개($1.84)여서 4회와 비교하면 불명확합니다. `/review`는 35개 중 29개를 고쳤다고 답했고 다시 나타난 것은 없었습니다. v1.115.0.0에서는 심각한 버그가 증명된 다른 PR 11개에서 둘 다 같은 7개를 잡았고, `/review` 평균 비용은 **$9.36**, 평범한 리뷰는 $0.58이었습니다(사례가 적어 차이를 단정할 수 없음).
- **컨텍스트 청구서**: 기본 설치는 스킬 10개 + 업데이터라 새 Claude Code 세션에 **753토큰**을 더합니다. 스킬의 전체 지침은 실제로 실행될 때 로드됩니다. 스킬별 크기는 [docs/context-bill.md](https://github.com/garrytan/gstack/blob/main/docs/context-bill.md)에 공개돼 있습니다.
- **파괴 명령 가드**: v1.115.0.0에서 에이전트 명령 **254,322개**를 재생한 결과, 파괴적 948개 중 **931개**를 잡았고 무해한 명령을 잘못 묻거나 막은 비율은 **0.39%**였습니다. 사람이 답할 수 없는 `claude -p`·Agent SDK에서는 948개 중 5개만 차단하고 나머지는 경고했습니다. 같은 명령 세트로 가드를 개선한 뒤라 새 명령에 대한 예측은 아니며, 재생은 반복하지 않았다고 적습니다.
- **지침 준수**: Claude Opus 5.6에서 릴리스 검사 58회 모두 스킬이 지침대로 동작했습니다(전체 실행 57회 + 검사 자체를 고친 뒤 마지막 1회). 다만 이는 “지침대로 한다”는 뜻이지 “에이전트의 일이 더 나아진다”는 뜻은 아니라고 구분합니다.
- **지금은 새 테스트가 돌지 않는다**: “No skill has shown a clear benefit on Opus 5.6 yet, and no new test is running right now.”라고 밝힙니다.

### 스킬 63개 — 기본은 11개만, 나머지는 팩으로 고른다

[docs/skills.md](https://github.com/garrytan/gstack/blob/main/docs/skills.md) 기준으로 전체 63개 스킬을 9개 등급(Core, Sprint, Review·test·safety, Design, Browser, iOS, Docs and memory, Factory, Maintainer)으로 나눠 정리합니다. 기본 `./setup`은 **core 팩 10개**(`office-hours`, `autoplan`, `plan-ceo-review`, `plan-eng-review`, `review`, `ship`, `captain`, `careful`, `freeze`, `unfreeze`)와 항상 켜지는 `/gstack-upgrade`를 설치합니다. 나머지는 [packs/skill-packs.json](https://github.com/garrytan/gstack/blob/main/packs/skill-packs.json)의 선택 팩으로 들어갑니다.

| 팩 | 스킬 수 | 추가되는 것 |
| :--- | ---: | :--- |
| `core`(기본) | 10 (+ 업데이터 1) | `office-hours`, `autoplan`, `plan-ceo-review`, `plan-eng-review`, `review`, `ship`, `captain`, `careful`, `freeze`, `unfreeze`, `gstack-upgrade` |
| `design` | 6 | `design-consultation`, `design-html`, `design-motion`, `design-shotgun`, `design-taste`, `plan-design-review` |
| `ios` | 5 | `ios-clean`, `ios-design-review`, `ios-fix`, `ios-qa`, `ios-sync` |
| `browser` | 6 | `browse`, `open-gstack-browser`, `pair-agent`, `scrape`, `setup-browser-cookies`, `skillify` |
| `release` | 9 | `build-check`, `canary`, `document-release`, `gstack-upgrade`, `land-and-deploy`, `landing-report`, `merge-queue`, `modernize`, `setup-deploy` |
| `ops` | 12 | `benchmark`, `benchmark-models`, `ci-audit`, `complexity-killer`, `context-restore`, `context-save`, `eval-plan`, `health`, `learn`, `retro`, `runaway-stopper`, `ubicloud` |
| `dev-tools` | 15 | `claude-code`, `codex`, `deslop-shared-libs`, `devex-review`, `diagram`, `digital-twin`, `document-generate`, `guard`, `make-pdf`, `plan-devex-review`, `plan-tune`, `port`, `spec`, `test-audit`, `write-skill` |
| `gbrain` | 2 | `setup-gbrain`, `sync-gbrain` |
| `full` | 전체 | core와 모든 선택 팩 |

눈여겨볼 스킬 몇 가지를 골라 보면 이렇습니다.

- **계획·리뷰**: `/plan-ceo-review`(제품 관점에서 문제 재정의), `/plan-eng-review`(아키텍처·데이터 흐름·테스트 고정), `/plan-design-review`(디자인 10점 척도), `/plan-devex-review`(개발자 경험), `/autoplan --full`(CEO→design→DX→eng 순차 리뷰), `/build-check`(저장소 검사와 테스트를 초록이 될 때까지 반복), `/retro`(주간 회고).
- **안전**: `/careful`(파괴 명령 경고), `/freeze`(편집을 한 디렉터리로 제한), `/guard`(`careful`+`freeze`), `/unfreeze`. 파괴 명령 검사는 스킬을 부르지 않아도 Claude Code 세션에서 기본으로 돕니다.
- **다른 모델의 두 번째 의견**: `/codex`(Claude Code 밖에서 Codex 리뷰 호출), `/claude-code`(Codex에서 Claude Code 리뷰 호출), `/autoplan --full`의 교차 모델 리뷰.
- **브라우저**: `/browse`(에이전트에 눈을 달아 줌. macOS 15+에서 Aside가 있으면 실제 로그인 세션을 쓰고, 없으면 번들 Chromium), `/scrape`, `/setup-browser-cookies`, `/open-gstack-browser`, `/pair-agent`.
- **디자인·문서·iOS**: `/design-shotgun`(디자인 시안 비교 보드), `/design-taste`, `/design-html`, `/design-motion`, `/make-pdf`, `/diagram`, `/ios-qa`(USB로 연결한 실제 아이폰·아이패드 QA), `/ios-fix`, `/ios-design-review`.
- **여러 에이전트 운영**: `/captain`(하루 지출 한도 안에서 여러 작업자를 돌림), `/runaway-stopper`(돈을 쓰고 성과가 없는 팀을 멈춤), `/ubicloud`(임시 4-vCPU VM에서 테스트·빌드), `/land-and-deploy`(머지→CI→배포→프로덕션 건강 확인), `/canary`(배포 후 모니터링), `/merge-queue`, `/modernize`.
- **유지보수**: `/eval-plan`, `/benchmark-models`, `/write-skill`, `/test-audit`, `/health`, `/ci-audit`.

### 지원 호스트 — Claude Code와 Codex CLI가 ‘전체 지원’

[docs/hosts.md](https://github.com/garrytan/gstack/blob/main/docs/hosts.md)는 여러 코딩 에이전트에서의 설치·등급을 표로 정리합니다.

| 호스트 | 등급 | 설치·호출 |
| :--- | :--- | :--- |
| Claude Code | **full** | `./setup --host claude`(기본) · `/office-hours` 등 |
| OpenAI Codex CLI | **full** | `./setup --host codex` → `${CODEX_HOME:-~/.codex}/skills/gstack-*/` · `$office-hours` 등. Codex 0.170+에서 gstack 훅을 신뢰하면 안전 스킬이 강제됨 |
| OpenCode · Cursor · Factory Droid · Kiro · GitHub Copilot CLI · Antigravity CLI · Gemini CLI | experimental | `--host <이름>` · 안전 스킬은 권고만 하고 차단하지 않음 |
| OpenClaw · Hermes | experimental | 에이전트 하네스에 스킬을 등록. 추적 중인 작업에 맞는 스킬을 엽니다 |
| Slate · GBrain(mod) | instruction-only | 설치 없이 안내문만 출력 |
| Capy([capy.ai](https://capy.ai)) | — | README의 세 호스트 중 하나로 부트스트랩 스크립트 제공 |

어떤 규칙이라도 읽는 에이전트(Zed, Amp, Jules 등)는 설치 없이 2KB짜리 요약 [agents-digest/gstack-AGENTS.md](https://github.com/garrytan/gstack/blob/main/agents-digest/gstack-AGENTS.md)를 쓰도록 안내합니다. 외부 리뷰(다른 모델의 두 번째 의견)는 Claude Code에서는 Codex CLI가, Codex에서는 Claude Code CLI가 로그인돼 있어야 합니다.

### v1.116.1.0까지 — 최근 무슨 일이 있었나

릴리스 노트가 공개하는 최근 변화 중 운영에 바로 닿는 것들입니다.

- **v1.116.1.0(2026-12-29 08:28 KST) — 보안 수정 포함**: gbrain(크로스 머신 세션 메모리)에 저장한 리뷰·계획·노트에 비밀번호나 키가 들어 있을 수 있어, 업데이트 후 한 번 점검·정리하라고 노트를 올렸습니다. 새 버전은 비밀번호·키일 수 있는 줄을 `[left out by gstack: this line may hold a password or key]`로 바꿔 저장합니다. 같은 릴리스에서 gstack이 시작한 Codex 실행은 MCP 서버·앱·플러그인 없이 동작하고(당신의 Codex는 그대로), `/careful`은 프로젝트 밖 삭제·비우기(`rsync --delete` 원격, 네임스페이스 지정 `kubectl delete`, `docker rm --force`, `git clean -i`) 앞에서 더 자주 묻습니다. Chrome 사이드 패널은 한 번 키를 등록해야 합니다(`gstack-extension key`).
- **v1.116.0.0(2026-12-28 08:26 KST) — 보안 수정 포함**: 새 설치의 익명 사용 집계가 기본 켜짐으로 바뀌었습니다(기존 설치의 설정은 유지). `/gstack-ship`은 이제 코드 리뷰·테스트 작성·문서 감사를 곁들이지 않습니다. 그게 필요하면 `/review`, `/test-audit`, `/document-release`를 따로 부릅니다. 프로젝트 안에 둔 브라우저 스킬은 실행 전 한 번 묻고, 프로젝트 안의 gstack 사본보다 내 전역 설치가 항상 우선합니다. `/design-html`은 작업한 폴더에 평범한 CSS로 페이지를 저장합니다.
- **v1.115.0.0(2026-12-26 14:49 KST) — 보안 수정 포함**: `/qa`, `/qa-only`, `/design-review`가 삭제됐습니다. `/gstack-ship`은 되돌릴 수 있는 변경에는 리뷰어를 자동으로 띄우지 않고, 데이터 삭제·유출·송금처럼 되돌릴 수 없는 변경에는 PR 설명에 `Can't be undone: ...`(피해)를 적게 해 다른 모델이나 사람의 두 번째 확인을 받게 합니다. 머지 전에는 세 가지만 묻습니다 — 이 커밋에서 테스트가 통과했나, 심각한 발견·보류·거부된 승인이 남았나, 되돌릴 수 없는 변경은 두 번째 확인을 받았나(`gstack-land-check --pr <번호> --sha <커밋>`).
- **v1.114.1.0(2026-12-24 18:03 KST) — 보안 수정 포함**: `/review`가 짧아져 한 에이전트가 변경을 한 문서와 대조해 읽고, 되돌리기로 피해가 회복되지 않을 때나 요청할 때만 레드팀·두 번째 모델이 합류합니다. `/review --army`·`--deep`는 없어졌습니다. Windows는 업데이트 후 `./setup`을 다시 실행해야 합니다.

최근 네 릴리스가 모두 “보안 수정을 포함하니 업데이트하라”는 안내로 시작한다는 점이 이 프로젝트의 속도를 말해 줍니다.

## 어디에 쓰면 좋을까? (주요 활용처)

### 1. Claude Code·Codex로 실제 제품을 만드는 개인 개발자와 소규모 팀

아이디어 정리(`/office-hours`)부터 계획 승인(`/autoplan`), 구현, 리뷰(`/review`), 출시(`/gstack-ship`)까지 한 세션 안에서 이어지는 ‘한 스프린트’의 기본 골격이 필요할 때 가장 먼저 꺼내 쓸 만합니다. [docs/tutorial-first-sprint.md](https://github.com/garrytan/gstack/blob/main/docs/tutorial-first-sprint.md)가 첫 스프린트를 단계별로 안내합니다. 기본 설치가 11개 스킬로 작게 시작하므로, 쓰지 않는 팩은 켜지 않는 편이 컨텍스트와 혼란을 줄입니다.

### 2. 에이전트가 쓴 코드의 머지 전 품질 게이트

테스트가 초록이어도 경계 조건 버그가 남는 영역(목록 페이지네이션, 입력 검증, 테스트가 약해진 곳)에서 `/review`가 ‘증명할 수 있는 것만 고치고 나머지는 선택지로 돌려주는’ 방식은 리뷰 부담을 사람에게 다시 나눠 줍니다. 되돌릴 수 없는 변경에 대해서는 `/gstack-ship`이 두 번째 확인을 요구하므로, 위험한 변경만 무겁게 검토하는 비대칭 규칙을 만들 수 있습니다.

### 3. 파괴 명령 사고 예방과 편집 범위 잠금

프로덕션 근처에서 작업하거나, 디버깅 중에 에이전트가 관계없는 코드를 ‘고쳐’ 주지 않았으면 할 때 `/careful`, `/freeze`, `/guard`를 씁니다. `/freeze src/billing`처럼 폴더를 지정하면 그 세션에서 그 밖의 Edit·Write·NotebookEdit를 막습니다. 파괴 명령 가드는 스킬을 부르지 않아도 Claude Code 세션에서 기본으로 켜져 있습니다.

### 4. 팀 전체에 같은 에이전트 워크플로를 강제하기 — 팀 모드

팀 모드는 저장소에 vendored 파일을 넣지 않고도 팀원들이 Claude Code 세션을 열 때 gstack을 자동으로 쓰게 합니다. 안내된 명령은 다음과 같습니다.

```bash
(cd ~/.claude/skills/gstack && ./setup --team) && ~/.claude/skills/gstack/bin/gstack-team-init required && git add .claude/ CLAUDE.md && git commit -m "require gstack for AI-assisted work"
```

`required`는 팀원을 막는 훅(매 세션 자동 업데이트 확인은 1시간에 한 번으로 제한)을 걸고, 완벽히 강제하지 않으려면 `optional`을 씁니다. `required` 훅은 Node.js가 필요하며 Claude Code 2.1.295 이상에서는 Node.js가 없거나 훅 파일이 없으면 세션을 막습니다.

### 5. 다른 모델의 교차 검토(second opinion)

`/codex`·`/claude-code`는 상대 에이전트 CLI의 로그인을 이용해 다른 모델의 리뷰를 받습니다. `/autoplan --full`, `/review`, `/gstack-ship`의 적대적 패스, `/design-consultation`, `/office-hours`, `/spec`도 교차 모델 검토를 부를 수 있습니다. 한 모델의 맹점을 다른 계열 모델로 메우는 용도이지만, 코드·계획이 다른 제공자에게 전송된다는 점은 아래 보안 절에서 다룹니다.

### 6. 브라우저·디자인·iOS·문서까지 넓히고 싶을 때(선택 팩)

`browser` 팩의 `/browse`·`/scrape`는 실제 로그인 세션(Aside 우선)으로 페이지를 읽고 스크린샷을 남깁니다. `design` 팩은 디자인 시스템·HTML·모션·시안 비교를, `ios` 팩은 USB로 연결한 실제 아이폰·아이패드에서 QA·수정을 합니다. `ops`·`dev-tools` 팩에는 `/make-pdf`, `/diagram`, `/health`, `/ci-audit`, `/context-save`·`/context-restore` 등이 있습니다. 같은 저장소의 UI 개선 감각이 궁금하면 [impeccable — AI 슬롭 UI를 잡는 디자인 어휘](/impeccable-design-vocabulary-coding-agent/)와 비교해 읽어 볼 만합니다.

### 7. 여러 에이전트를 동시에 굴리는 ‘공장’ 모드

`/captain`은 하루 지출 한도 안에서 여러 작업자를 돌리고 각 작업자가 자기 변경을 랜딩하게 합니다. `/runaway-stopper`는 팀이 성과 없이 돈을 쓰면 작업자에게 달러와 고칠 점을 알리고 새 작업자를 시작하지 않습니다. `/ubicloud`는 임시 4-vCPU VM에서 테스트·빌드·평가를 돌립니다. ‘한 명의 에이전트’에서 ‘여러 명의 에이전트를 감독하는 규칙’으로 넘어가는 팀에 참고가 됩니다.

### 8. 하네스·에이전트 스킬을 공부하는 사람에게

gstack은 [affaan-m/ECC](/affaan-m-ecc-agent-harness-system/)(스킬 329·에이전트 72·훅·메모리), [mattpocock/skills](/mattpocock-skills-for-real-engineers/)(실제 엔지니어용 워크플로 스킬), [VoltAgent/claude-code-skills](/claude-code-skills-directory/)(공식 팀이 만든 1,800+ 스킬 디렉터리), [google-gemini/demolab](/google-gemini-demolab-agent-skills/)(Gemini 팀의 데모·프론트엔드 스킬)과 나란히 놓고 보면 스킬 설계의 네 갈래가 잘 보입니다. gstack은 그중 **릴리스 게이트·증거 PR·파괴 명령 가드라는 ‘배포 안전’**에 무게를 두고, 자기 스킬을 계속 평가하고 지우는 운영 방식이 특징입니다. [NVIDIA/NOCA](/nvidia-noca-open-computer-agent/)가 ‘권한을 모델 밖으로 빼는’ 에이전트 런타임 연구라면, gstack은 ‘코딩 에이전트의 마지막 한 마일’을 다루는 실전 규칙 세트입니다.

## 어떻게 쓰는지 (설치부터 적용까지)

### ① 가장 쉬운 설치 — 에이전트에게 말로 시키기

Claude Code, Codex CLI 또는 Capy를 열고 이렇게 말하면 됩니다.

```text
Install gstack from https://github.com/garrytan/gstack
```

에이전트가 README의 설치 절차를 읽고 해당 호스트용 설치를 실행합니다. 설치 뒤에는 아직 푸시하지 않은 변경이 있는 브랜치에서 `/review`를 실행해 보면 됩니다(Codex CLI는 `$`). 비대화형 셸에서 Bun이 없거나 1.3.3 미만이면 `--yes`를 넘겨야 합니다.

### ② 수동 설치 — Claude Code, Codex CLI, Capy

```bash
# Claude Code
git clone --branch stable --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && GSTACK_UPDATE_CHANNEL=stable ./setup

# Codex CLI
git clone --branch stable --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/gstack && cd ~/gstack && GSTACK_UPDATE_CHANNEL=stable ./setup --host codex

# Capy
git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git /tmp/gstack-bootstrap && bash /tmp/gstack-bootstrap/capy/bootstrap.sh
```

**준비물**은 Git과 Bun **v1.4.2+**(테스트 기준), Windows는 Node.js까지입니다. `./setup`은 Bun 1.3.3 미만을 거부합니다(그 버전이면 컴파일된 도구가 프로젝트의 `.env`를 읽을 수 있어서입니다). 1.3.3~1.4.1이면 경고하고, `--yes`·`GSTACK_INSTALL_BUN=1`·대화형 확인 중 하나를 주면 고정된 체크섬 검증 Bun을 설치합니다. 공식 문서에는 4-vCPU Linux 클라우드 머신에서 클린 HOME 상태의 `./setup`이 바이너리 빌드와 Chromium 다운로드를 포함해 **31초** 걸렸다고 적혀 있습니다(v1.91.13.0 기준).

### ③ Claude Code 플러그인으로 설치

Claude Code 2.1.275 이상에서는 플러그인으로도 설치할 수 있습니다.

```text
/plugin marketplace add garrytan/gstack
/plugin install gstack@gstack
/gstack:gstack-setup
```

이전 버전에서는 `/plugin install gstack --marketplace garrytan/gstack`을 씁니다. `/gstack:gstack-setup`이 저장소를 복제하고 컴파일 도구를 빌드합니다. 플러그인 자체는 7개 파일(약 165 KiB)만 복사합니다.

### ④ `./setup`이 바꾸는 것 — 훅과 파일

Claude Code에서는 다음을 합니다.

- 핵심 스킬 10개와 `/gstack-upgrade`를 `~/.claude/skills/` 아래에 링크합니다. 업데이트는 ‘테스트된 릴리스’에서 받습니다.
- `~/.claude/settings.json`에 **훅 두 개**를 추가합니다: 모든 Bash·PowerShell 명령 앞에 `/careful`의 검사를 돌리는 파괴 명령 가드(`PreToolUse`), 세션이 중단돼도 세션 타임라인 항목을 닫는 Stop 훅(`gstack-timeline-stop`, 2초 안에 항상 exit 0으로 실패-오픈). 끄는 법은 각각 `./setup --no-destructive-guard`, `./setup --no-timeline-stop-hook` 또는 `gstack-config set destructive_guard off`, `gstack-config set timeline_stop_hook off`입니다.
- `/plan-tune`이 쓰는 AskUserQuestion `PreToolUse`·`PostToolUse` 훅은 **등록 전에 묻습니다**(`--plan-tune-hooks`·`--no-plan-tune-hooks`로 미리 답 가능). 스킬 계약(`--skill-contracts`)과 스킬 라우팅(`--skill-routing`) 훅은 기본 꺼짐입니다.
- 상태 루트(`~/.gstack`)에 덮어쓰지 않는 시작 파일 `owner.md`와 `notes/README.md`를 만듭니다. 맨몸 `./setup`은 프로젝트 저장소 안에 쓰거나 `CLAUDE.md`·`AGENTS.md`를 고치지 않습니다. `browser` 팩을 켰을 때만 프로젝트 `CLAUDE.md`에 `/browse` 규칙 한 줄을 넣도록 안내합니다.
- 훅 등록은 항상 정식 설치 경로(`~/.claude/skills/gstack`)를 가리키게 하고, 매 `./setup`은 먼저 끊긴 훅 항목을 정리·재연결합니다.

### ⑤ 스킬 팩 추가·교체

```bash
~/.claude/skills/gstack/setup                            # 기본 core + /gstack-upgrade
~/.claude/skills/gstack/setup --add-include digital-twin # 저장된 팩 설정을 유지한 채 스킬 하나 추가
~/.claude/skills/gstack/setup --pack design,browser      # 저장된 선택 팩 목록을 교체
~/.claude/skills/gstack/setup --pack full                # 모든 팩
~/.claude/skills/gstack/setup --include codex,retro      # 단일 스킬 포함 목록 교체
GSTACK_SKILL_PACKS=design ~/.claude/skills/gstack/setup  # 이번 한 번만 적용
```

업그레이드는 기존 설치에서 스킬을 멋대로 빼지 않습니다. 팩 도입(1.106.4.0) 이전 설치가 유지하던 스킬은 `skill_includes`에 저장해 유지하고, 무엇이 제거됐는지 그 이유와 함께 이름을 알려 줍니다. 기본으로 돌아가려면 `./setup --refresh-registered --pack core --include ""`를 씁니다.

### ⑥ 업데이트 채널과 업그레이드

새 설치는 `stable` 채널을 따릅니다 — 태그된 릴리스(월요일·목요일, 최소 72시간 간격, 중요한 수정은 하루 안에, 일주일 이상 뒤처지지 않음)와 검증된 보안·회귀 수정입니다. 설정은 `gstack-config set update_channel stable`(또는 `main`)로 바꿉니다. `/gstack-upgrade`는 등록된 모든 호스트 설치를 갱신하고, 실패한 호스트를 알려 줍니다. 업무 중에는 업그레이드 뒤 `cat ~/.claude/skills/gstack/VERSION`으로 버전을 확인하는 습관이 좋습니다.

### ⑦ 첫 작업 흐름 예시

```text
# 1) 아이디어를 설계 문서로
/office-hours

# 2) 계획 하나를 승인받기 (더 많은 검토가 필요하면 --full)
/autoplan

# 3) (에이전트가 구현)

# 4) 변경 리뷰 — 증명 가능한 버그만 고치고 커밋·푸시는 안 함
/review

# 5) 테스트·문서 확인·키 스캔·푸시·증거 PR
/gstack-ship
```

계획 단계만 따로 보고 싶으면 `/plan-ceo-review`, `/plan-eng-review`, `/plan-design-review`, `/plan-devex-review`를 씁니다. 리뷰 뒤 앱을 실제로 만져 보게 하려면 `/qa`가 삭제됐으므로 README가 안내하는 평문 지시(“주소를 사용자처럼 테스트해 보고 본 일을 보고만 해 달라” 등)를 쓰면 됩니다.

### ⑧ 문제가 생겼을 때 — 진단과 제거

```bash
~/.claude/skills/gstack/bin/gstack-doctor          # 설치·상태 루트·Bun·훅·바이너리 등을 점검, 문제마다 고치는 명령 출력
~/.claude/skills/gstack/bin/gstack-doctor --live   # Codex 모델 상태까지 유료 호출 1회로 확인
./setup --status                                   # 다른 호스트: 설치별 호스트·등급·버전·경로 한 줄씩
```

제거는 `gstack-uninstall`과 [docs/uninstall.md](https://github.com/garrytan/gstack/blob/main/docs/uninstall.md)를 따릅니다. `gstack-harness unregister <하네스>`는 하네스 등록을 되돌립니다. 오류 메시지의 의미는 [docs/troubleshooting.md](https://github.com/garrytan/gstack/blob/main/docs/troubleshooting.md)에 문장별로 정리돼 있습니다.

### ⑨ 플랫폼·환경별 메모

- **macOS**: 모든 기능이 돕니다. Aside 브라우저(macOS 15+)가 열려 로그인돼 있으면 브라우저 스킬·`/make-pdf`·`/diagram`이 그것을 쓰고, 없으면 `./setup`이 번들 브라우저(Chromium)를 빌드합니다. gstack은 Aside를 몰래 설치하지 않습니다.
- **Linux**: 모든 기능이 번들 브라우저로 돕니다. Chromium이 설치되지만 실행이 안 되면(우분투 24.04+ AppArmor의 비특권 사용자 네임스페이스 차단) `GSTACK_CHROMIUM_NO_SANDBOX=1`을 씁니다 — 샌드박스를 끄는 설정이니 신뢰하는 페이지만 여세요.
- **Windows**: Git Bash 또는 WSL에서 동작하는 **최소 지원**입니다. Bun 외에 Node.js가 필요하고(Playwright 파이프 전송 관련 Bun 버그), PowerShell에서는 `.\setup.ps1`이 Git for Windows·Bun·Node.js를 확인한 뒤 Git Bash로 `./setup`을 실행합니다. **Smart App Control이 켜진 Windows 11에서는 서명되지 않은 컴파일 바이너리가 차단**됩니다([이슈 #2595](https://github.com/garrytan/gstack/issues/2595)) — WSL에서 실행하거나 Smart App Control을 끄는 우회가 안내돼 있습니다. 개발자 모드가 아니면 심링크 대신 파일 복사로 설치되므로 `git pull` 뒤 `./setup`을 다시 실행해야 합니다.
- **Gemini 모델**: 핵심 워크플로가 끝까지 돌아가는지만 수동·저렴한 스모크로 확인하는 **최소 지원**입니다.

## 보안 · 운영 시 꼭 챙길 주의사항

### 1. 훅과 설정 파일을 바꾼다 — 무엇이 등록되는지 먼저 확인한다

`./setup`은 `~/.claude/settings.json`에 파괴 명령 가드(`PreToolUse`)와 타임라인 Stop 훅을 기본으로 씁니다. 각 세션마다 셸 명령을 검사하는 코드가 실행된다는 뜻이므로, 사내 정책상 Claude Code 훅을 통제하는 조직이라면 `--no-destructive-guard`·`--no-timeline-stop-hook`으로 끄거나 `settings.json`의 변경 내용을 검토한 뒤 설치하세요. `--team` 모드는 `SessionStart` 자동 업데이트 훅까지 등록합니다. `gstack-doctor`와 `./setup --status`로 등록 상태를 확인할 수 있습니다.

### 2. 파괴 명령 가드는 ‘제어’가 아니라 ‘사고 예방’이다

[docs/skills.md](https://github.com/garrytan/gstack/blob/main/docs/skills.md)와 v1.116.1.0 릴리스 노트가 명시하는 한계입니다.

- 검사하는 것은 **셸 명령 문자열**입니다. 스크립트 파일·Makefile 대상·npm 스크립트 안의 삭제, 다른 프로그램이 계산한 경로, 프로그램 출력·셸 설정에서 온 경로, `>`·`cp`·`mv`로 덮어쓰는 변경, MCP나 다른 데이터베이스 도구로 보내는 삭제, `psql -f cleanup.sql` 같은 SQL 파일은 보지 못하거나 일부러 통과시킵니다. 세션 폴더 안의 평범한 `rm`(Git이 한 번도 본 적 없는 파일 포함)은 묻지 않습니다.
- 그래도 세 가지는 명령이 어떻게 적혔든 **하드 거부**합니다: 파일시스템 루트·홈 디렉터리·최상위 시스템 폴더·`~/.ssh`·`~/Documents` 같은 개인 폴더의 재귀 삭제, `main`·`master`·기본 브랜치로의 강제 푸시(`--force-with-lease` 단독은 제외), 디스크 전체의 원시 쓰기·포맷·와이프. 하드 거부를 우회하려면 기본 파괴 명령 가드를 끄고 `/careful`·`/guard`를 부르지 않아야 합니다.
- **사람이 없는 실행에서는 약해집니다**: `claude -p`·Agent SDK·`codex exec`처럼 답할 사람이 없으면 대부분 경고만 하고 실행하며, v1.115.0.0 재생에서는 파괴적 948개 중 5개만 차단했습니다. CI·봇·백그라운드 작업에서는 가드를 안전망으로 믿지 말고, 권한을 좁히고 백업을 두세요. Codex는 물어볼 수 없어 대화형 세션에서는 차단하고, 무인 세션에서는 치명적 형태만 차단합니다.
- `/freeze`는 Edit·Write·NotebookEdit만 막습니다. Bash의 `sed` 등으로 경계 밖 파일을 고칠 수 있어 **보안 샌드박스가 아니라 사고 방지**입니다. 프로덕션 작업 때만 `/guard`를 쓰고, 끝나면 `/unfreeze`합니다.
- 오탐·누락 패턴을 보태려면 `~/.gstack/careful-patterns.txt`(전역) 또는 `~/.gstack/projects/<slug>/careful-patterns.txt`(프로젝트)에 POSIX ERE 한 줄씩 씁니다. 사용자 패턴은 경고만 추가하고 기본 규칙을 없애지 못합니다.

### 3. 보안 수정이 잦다 — 오래된 버전은 따로 패치되지 않는다

[SECURITY.md](https://github.com/garrytan/gstack/blob/main/SECURITY.md)는 “수정은 `main`에 들어가고 다음 릴리스에 실린다. 오래된 버전은 별도로 패치하지 않는다”고 못 박습니다. v1.114.1.0·v1.115.0.0·v1.116.0.0·v1.116.1.0 최근 네 릴리스가 연달아 “보안 수정을 포함하니 업데이트하라”고 안내합니다. 확인할 것들입니다.

- **v1.116.1.0의 gbrain 노트 점검**: 리뷰·계획·노트가 gbrain에 저장되며 비밀번호나 키가 들어 있을 수 있었습니다. 업데이트해도 **이미 저장된 노트는 바뀌지 않으므로**, 노트에 비밀번호·키가 있다는 걸 안다면 먼저 그 서비스에서 키를 바꾸고, `gbrain 0.60.893.0` 이상과 `jq`로 노트를 내보내 `password`·`passwd`·`token`·`secret`·`api_key`·`URL 자격 증명` 패턴을 찾아 정리해야 합니다. 노트를 다시 쓰면 이전 버전·생성일·첨부 파일이 사라지고, `~/.gstack`을 Git으로 동기화한다면 그 **히스토리에 옛 줄이 남습니다**. 정리 절차는 [v1.116.1.0 릴리스 노트](https://github.com/garrytan/gstack/releases/tag/v1.116.1.0)에 명령까지 적혀 있습니다.
- **공개 보안 권고**: 2026-12-29 현재 공개된 GitHub Security Advisory는 1건입니다. [GHSA-249x-w96r-pw6c](https://github.com/garrytan/gstack/security/advisories/GHSA-249x-w96r-pw6c)(High, CVSS 7.8, 2026-10-21 KST 공개)는 gstack이 실행되는 저장소의 `bunfig.toml` `preload`와 `.env`를 통해 임의 코드 실행·설정 탈취가 가능했던 문제로, **1.91.159.0**에서 수정됐습니다. 이보다 오래된 설치가 남아 있다면(`cat ~/.claude/skills/gstack/VERSION`) 즉시 올려야 하고, 당시 다른 사람의 PR을 리뷰했다면 그 저장소들에 모르는 `bunfig.toml`·`GSTACK_*` 환경 변수가 있는지 확인하라고 권고에 적혀 있습니다.
- **키 검사도 패턴 기반**: v1.116.1.0의 “알려진 제한”에는 비밀번호·키 검사가 패턴으로 동작해 주변 문맥이 없는 비밀번호는 통과할 수 있고, 푸시 검사는 64MB 넘는 파일에서 두 커밋에 걸쳐 쪼갠 키나 HTML 엔티티로 적은 줄을 놓칠 수 있다고 적혀 있습니다.
- **업데이트 채널**: 보안·회귀 수정은 `stable` 채널 릴리스에 실려 나오므로, `main`을 수동으로 따라가기보다 `stable`과 `/gstack-upgrade`를 유지하는 편이 안전합니다. `VERSION` 확인을 루틴에 넣으세요.

### 4. 텔레메트리·업데이트 확인·외부 모델 리뷰 — 무엇이 밖으로 나가는가

[docs/privacy.md](https://github.com/garrytan/gstack/blob/main/docs/privacy.md)가 세 가지 네트워크 트래픽과 각각의 스위치를 공개합니다.

| 트래픽 | 기본값 | 나가는 것 | 끄는 법 |
| :--- | :--- | :--- | :--- |
| 사용 집계(텔레메트리) | **새 설치만 익명 켜짐**(v1.116.0.0+) · 유럽 시간대·UTC·시간대 미상은 먼저 묻고 답이 없으면 꺼짐 | 스킬 이름·이벤트 유형·성공/오류/중단·소요 시간·gstack 버전·OS·CPU 아키텍처·브라우저 사용 여부·실전/테스트 여부·세션 ID·오류 분류·호스트(`claude_code`, `codex`, `cursor` 등)·모델 계열(`claude_opus` 등)·호출 주체·종료 이유·검사 통과 여부·라우팅 설정 단어. **코드·파일 경로·저장소 이름·브랜치 이름·프롬프트·오류 메시지는 보내지 않음**(구버전은 오류 메시지·실패 단계를 최대 200자씩 보냈음) | `gstack-config set telemetry off` 또는 환경 변수 `DO_NOT_TRACK=1`. `gstack-telemetry-sync --show`로 보내질 내용을 미리 확인 |
| 업데이트 확인 | 켜짐(텔레메트리 설정과 무관) | GitHub에 대한 `git ls-remote`·`VERSION` GET·커밋 비교. 텔레메트리가 켜져 있으면 버전·OS도 Supabase로 전송 | `gstack-config set update_check false` |
| 외부 모델 리뷰 | 켜짐(처음 보낼 때 안내 출력) | 리뷰 프롬프트와 관련 코드·diff·계획을 다른 제공자(Claude Code 아래에서는 Codex, Codex 아래에서는 Claude Code)로 **당신의 로그인으로** 전송 | `gstack-config set codex_reviews disabled` |

텔레메트리는 Supabase로 가고 스키마가 저장소 `supabase/migrations/`에 공개돼 있습니다. gstack이 시작하는 모든 오프머신 전송은 `~/.gstack/security/egress.jsonl`에 해시 체인 감사 영수증을 먼저 남기고, `gstack-egress list`로 보고 `gstack-egress verify`로 검증할 수 있습니다. 사내 정책이 엄격하다면 설치 직후 텔레메트리·외부 리뷰·업데이트 확인 세 스위치를 먼저 정하고, 설치한 사람이 여럿이면 각자 새 설치에서 기본값이 켜진다는 점을 공유하세요.

### 5. 신뢰하지 않는 저장소에서의 실행 — 내 자격 증명으로 내 컴퓨터에서 돈다

[SECURITY.md](https://github.com/garrytan/gstack/blob/main/SECURITY.md)는 gstack을 “당신의 컴퓨터에서 당신의 자격 증명으로 도는 스킬·스크립트·보조 바이너리”라고 정의합니다. 낯선 PR을 리뷰할 때도 gstack 스킬과 훅이 그 저장소 안에서 실행되므로, 위의 GHSA 사례처럼 저장소가 실행 환경에 영향을 줄 수 있었던 통로가 과거에 있었고, 그래서 빠른 업데이트가 중요합니다. 또 v1.116.1.0의 알려진 제한에는 **Codex는 프로젝트 밖 파일도 읽을 수 있고**(읽기 전용 모드는 쓰기만 막음), 사이트를 제한한 브라우저 페어링 에이전트도 허용된 페이지가 백그라운드로 불러오는 것까지 막지는 못한다고 적혀 있습니다. 신뢰할 수 없는 저장소·페이지에서 작업할 때는 별도 계정·격리 환경을 쓰는 편이 안전합니다.

### 6. 성능 기대치와 비용 — README의 숫자를 먼저 본다

README 스스로 “Opus 5.6에서 아직 어떤 스킬도 명확한 이점을 보이지 못했다”고 적습니다. `/review`는 한 번에 $1.33로 35개를 찾았지만 평범한 리뷰 $0.46이 25개, 4회면 44개($1.84)여서 우열이 불명확했고, v1.115.0.0에서는 `/review` $9.36 대 평범한 리뷰 $0.58로 차이가 입증되지 않았습니다. `/qa`·`/design-review`는 비용 대비 이득이 없어 삭제됐고, `/gstack-ship`은 v1.116.0.0부터 리뷰·테스트 작성·문서 감사를 하지 않습니다. 스킬이 호출하는 교차 모델 리뷰와 `/captain`의 여러 작업자는 별도의 모델 요금을 씁니다. “스킬이 알아서 좋게 해 준다”가 아니라 **반복 가능한 절차와 증거를 남기는 도구**로 기대치를 잡는 편이 맞습니다.

### 7. 컨텍스트·토큰 비용

기본 설치(스킬 10개 + 업데이터)는 새 Claude Code 세션마다 **753토큰**을 더합니다. 스킬의 전체 지침은 실행될 때 로드됩니다. 여기에 `design`, `dev-tools`, `ops`, `full` 같은 팩을 켜면 스킬 카탈로그가 커지므로, 실제로 쓰는 팩만 켜고 `./setup --status`·[docs/context-bill.md](https://github.com/garrytan/gstack/blob/main/docs/context-bill.md)로 크기를 확인하세요.

### 8. 윈도우·리눅스·macOS 로컬 보안 설정

Windows에서 Chromium이 시작되지 않아 `GSTACK_CHROMIUM_NO_SANDBOX=1`을 쓰면 Chromium 샌드박스가 꺼져 나쁜 페이지가 파일·계정에 닿을 수 있으니, 신뢰하는 페이지만 열고 원인이 아니면 즉시 되돌리세요. macOS는 번들 Chromium 대신 Aside를 쓸 때 실제 로그인 세션을 에이전트가 보게 되므로, 브라우저 스킬이 어떤 사이트에 닿는지 확인해야 합니다. 브라우저 스킬을 프로젝트 안에 두면 gstack이 한 번 묻고, 프로젝트 안의 사본은 내 전역 설치가 없을 때만 쓰입니다. `.claude/skills/` 안의 출처를 모르는 스킬·훅은 그대로 신뢰하지 마세요(훅은 셸 명령을 실행합니다).

## 오늘의 실무 포인트 (인사이트)

- **“에이전트가 쓴 코드를 믿는 문제”를 프롬프트가 아니라 워크플로·게이트·증거로 다룬다.** PR이 무엇을 테스트했고 어떻게 되돌리는지 스스로 말하게 하고, 되돌릴 수 없는 변경만 두 번째 확인을 받게 하는 비대칭 규칙이 핵심입니다. 사람의 검토 시간을 줄이는 게 아니라, 검토할 거리와 근거를 남기는 설계입니다.
- **자기 스킬을 팔지 않고 지운다는 태도.** README에 이긴 결과와 진 결과를 함께 싣고, 지는 스킬(`/qa`, `/design-review`)은 삭제하며, 기본 설치를 11개 스킬·753토큰으로 작게 유지합니다. 사내 에이전트 스킬을 도입할 때 “컨텍스트 청구서”와 “지우는 기준”을 함께 정하라는 좋은 본보기입니다.
- **가드는 사람이 있을 때 가장 세다.** 파괴 명령 가드는 대화형 세션에서 948개 중 931개를 잡았지만 무인 `claude -p`에서는 5개만 막았습니다. CI·봇·백그라운드 에이전트에는 가드 대신 최소 권한·격리·백업을 두고, 가드는 사고 예방으로만 기대해야 합니다.
- **빠른 릴리스는 곧 자주 업데이트해야 안전하다는 뜻이다.** 최근 네 릴리스가 모두 보안 수정을 포함했습니다. `stable` 채널, `/gstack-upgrade`, `VERSION` 확인, 텔레메트리·외부 리뷰 스위치 점검을 설치 첫날의 루틴으로 정해 두면 좋습니다.

## 자주 묻는 질문 (FAQ)

### Q. 어떤 코딩 에이전트에서 쓸 수 있나요?

Claude Code와 OpenAI Codex CLI가 **전체 지원(full)** 입니다. OpenCode, Cursor, Factory Droid, Kiro, GitHub Copilot CLI, Antigravity CLI, Gemini CLI, OpenClaw, Hermes는 실험적(experimental) 등급이고, Capy는 README의 부트스트랩 절차가 있습니다. Slate·GBrain은 instruction-only(설치 없이 안내문만)이며, Zed·Amp·Jules처럼 규칙 문서를 읽는 에이전트는 2KB 요약을 설치 없이 쓸 수 있습니다.

### Q. 무료인가요? 라이선스는?

MIT 라이선스로 무료입니다. README 마지막 줄은 “MIT licensed. Free forever.”입니다. 다만 스킬이 호출하는 모델 API 요금, 교차 모델 리뷰, `/captain`의 여러 작업자, `/ubicloud`의 임시 VM 같은 부분은 별도 비용입니다.

### Q. 설치 방법을 한 줄로?

Claude Code·Codex CLI·Capy에서 `Install gstack from https://github.com/garrytan/gstack`이라고 말하는 것이 가장 빠릅니다. 수동 설치는 Claude Code의 경우 `git clone --branch stable --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && GSTACK_UPDATE_CHANNEL=stable ./setup`입니다. Codex CLI는 같은 명령에 `./setup --host codex`를 붙이고 `~/gstack`에 클론합니다. Git과 Bun 1.4.2+(Windows는 Node.js 추가)가 필요합니다.

### Q. Codex CLI에서는 `/review`를 어떻게 부르나요?

`$` 접두사를 씁니다. `$review`, `$gstack-ship`, `$office-hours`처럼 부릅니다. `/gstack-upgrade`로 모든 등록 호스트 설치를 함께 갱신하고, `./setup --status`로 호스트별 등급·범위·버전·경로를 확인합니다.

### Q. 기본 설치에는 스킬이 몇 개이고, 컨텍스트를 많이 먹나요?

기본 설치는 core 팩 10개(`office-hours`, `autoplan`, `plan-ceo-review`, `plan-eng-review`, `review`, `ship`, `captain`, `careful`, `freeze`, `unfreeze`) + `/gstack-upgrade` = 11개입니다. 새 Claude Code 세션에 753토큰을 더하고, 스킬의 전체 지침은 실행될 때 로드됩니다. 나머지 52개는 `design`, `ios`, `browser`, `release`, `ops`, `dev-tools`, `gbrain` 팩으로 선택 설치하고, `--pack full`로 모든 팩을 켤 수 있습니다.

### Q. 파괴 명령 가드는 얼마나 믿을 만한가요?

사람이 지켜보는 대화형 세션에서는 강하지만(254,322개 명령 재생에서 파괴적 948개 중 931개 포착, 무해 명령 오경고 0.39%) 만능이 아닙니다. 스크립트·MCP·DB 도구 안의 삭제, 프로그램이 계산한 경로, 파일 덮어쓰기는 보지 못하고, 무인 `claude -p` 실행에서는 948개 중 5개만 차단했습니다. `claude -p`·CI·봇에서는 최소 권한과 백업이 우선이고, 가드는 ‘사고 예방’으로만 기대해야 합니다. `/freeze`도 Edit·Write·NotebookEdit만 막고 Bash 명령까지 막지는 못합니다.

### Q. 텔레메트리와 외부 모델 리뷰를 끄려면?

새 설치에서 익명 사용 집계는 기본 켜짐입니다. `gstack-config set telemetry off` 또는 환경 변수 `DO_NOT_TRACK=1`로 끄고, `gstack-telemetry-sync --show`로 보내질 항목을 미리 볼 수 있습니다. 교차 모델 리뷰는 `gstack-config set codex_reviews disabled`, 업데이트 확인은 `gstack-config set update_check false`로 끕니다. 텔레메트리는 코드·파일 경로·저장소·브랜치 이름·프롬프트·오류 메시지를 보내지 않지만, 구버전은 오류 메시지·실패 단계를 최대 200자까지 보냈으므로 업데이트해야 멈춥니다.

### Q. 성능은 실제로 좋아지나요?

README가 공개한 숫자가 가장 정직합니다. Claude Opus 5.6 기준으로 **아직 어떤 스킬도 명확한 이점을 보이지 못했고**, 지금은 새 테스트도 돌지 않습니다. `/review`는 이 버전에서 PR 19개에서 증명 가능한 심각한 문제 35개를 회당 $1.33에 찾았고 평범한 리뷰 4회(44개, $1.84)와 비교하면 불명확했습니다. v1.115.0.0에서는 `/review` $9.36 대 평범한 리뷰 $0.58이었습니다. `/qa`·`/design-review`는 비용 대비 이득이 없어 삭제됐습니다. 반대로 가드·워크플로·증거 PR 같은 절차적 가치는 측정표 밖에서도 팀에 도움이 될 수 있으니, 한두 작업에 직접 붙여 비용과 결과를 재 보는 것이 빠릅니다.

### Q. Windows에서도 되나요?

Git Bash 또는 WSL에서 동작하는 **최소 지원**입니다. Bun과 Node.js가 필요하고, PowerShell에서는 `.\setup.ps1`을 씁니다. 게다가 Smart App Control이 켜진 Windows 11은 서명되지 않은 컴파일 바이너리(`browse`, `design`, `pdf` 등)를 막습니다(이슈 #2595) — WSL에서 실행하거나 Smart App Control을 끄는 우회가 있습니다. 개발자 모드가 아니면 파일 복사로 설치되므로 `git pull` 뒤 `./setup`을 다시 실행해야 합니다.

### Q. gbrain에 비밀번호가 남는 문제는 무엇인가요?

v1.116.1.0 릴리스 노트에 따르면 이전 gstack이 gbrain에 저장한 리뷰·계획·노트에 비밀번호나 키가 들어 있을 수 있었습니다. 업데이트해도 이미 저장된 노트는 바뀌지 않으므로, `gbrain 0.60.893.0` 이상과 `jq`로 노트를 내보내 패턴을 찾고, 아는 비밀번호·키는 해당 서비스에서 먼저 바꾼 뒤 노트를 정리하라고 안내합니다. 호스팅 gbrain.io에서는 직접 정리할 수 없어 해당 서비스에서 키를 바꿔야 합니다. `~/.gstack`을 Git으로 동기화한다면 히스토리에도 옛 줄이 남습니다.

### Q. 예전에 있던 `/qa`, `/design-review`는 어디로 갔나요?

v1.115.0.0에서 삭제됐습니다. 테스트 결과 `/qa`는 심어 둔 버그를 같은 수만큼 찾았지만 비용이 약 2배였고, `/design-review`는 평범한 요청보다 적은 비용으로 더 나은 페이지를 얻지 못했습니다. README는 대신 에이전트에게 직접 평문으로 요청하는 예(“주소를 사용자처럼 테스트해 보고 본 일을 보고만 해 달라”, “데스크톱·휴대폰 너비로 열어 이상한 곳을 고치고 전후 스크린샷을 보여 달라”)를 안내합니다. 같은 이름의 내 스킬은 삭제되지 않습니다.

### Q. 만든 사람과 유지보수는 어떤가요?

만든 사람은 Garry Tan(README 기준 Y Combinator President & CEO)입니다. REST API 기준 이름 있는 기여자는 16개 계정(사람 14 + 봇 2)과 익명 이메일 저자 2명이고, `garrytan`이 커밋 2,229개 중 2,175개를 올렸습니다. 최신 커밋에는 외부 기여분 10건을 묶어 머지한 PR(#5983)이 있고, 최근 커밋 100개에 공동 작성자 트레일러가 140줄 붙어 있을 만큼 자동화·공동 작업이 활발합니다. README는 YC 소프트웨어 팀 채용 안내도 싣고 있습니다.

### Q. 아쉬운 점이나 한계는 무엇인가요?

- **성능 이점 미입증**: README 스스로 Opus 5.6에서 명확한 이점을 보인 스킬이 없다고 밝히고, 새 평가도 돌지 않습니다.
- **릴리스가 매우 빠름**: 2026-10-26 첫 릴리스부터 48개, 최근 네 릴리스가 모두 보안 수정 포함. 자주 업데이트하지 않으면 보안·동작 변경에서 뒤처집니다.
- **가드의 사각지대**: 스크립트·MCP·DB 도구 안의 삭제, 덮어쓰기, 무인 실행에서 약함. `/freeze`도 Edit·Write만 차단합니다.
- **Windows·Gemini는 최소 지원**: Smart App Control 이슈, Node.js 추가 요구, Git Bash/WSL 제약.
- **텔레메트리 기본 켜짐(새 설치)·외부 모델 리뷰 기본 켜짐**: 사내 정책에 맞게 스위치를 정해야 합니다.
- **저장소 규모**: 약 351.7 MB, 파일 5,046개, 브랜치 2,641개로 크고 활동이 빠릅니다. 얕은 클론(`--depth 1`)과 `stable` 채널을 권합니다.
- **English-first 문서**: README·문서·릴리스 노트가 모두 영어이고, 이 글의 한국어 설명은 2026-12-29 기준 문서를 옮긴 것입니다.

## 원문 및 관련 링크

- GitHub 저장소: [https://github.com/garrytan/gstack](https://github.com/garrytan/gstack) · 저장소 내 문서 [README.md](https://github.com/garrytan/gstack/blob/main/README.md) · [docs/README.md](https://github.com/garrytan/gstack/blob/main/docs/README.md) · [ARCHITECTURE.md](https://github.com/garrytan/gstack/blob/main/ARCHITECTURE.md) · [CHANGELOG.md](https://github.com/garrytan/gstack/blob/main/CHANGELOG.md) · [SECURITY.md](https://github.com/garrytan/gstack/blob/main/SECURITY.md)
- 설치·운영 문서: [docs/install.md](https://github.com/garrytan/gstack/blob/main/docs/install.md) · [docs/skills.md](https://github.com/garrytan/gstack/blob/main/docs/skills.md) · [docs/hosts.md](https://github.com/garrytan/gstack/blob/main/docs/hosts.md) · [docs/support-tiers.md](https://github.com/garrytan/gstack/blob/main/docs/support-tiers.md) · [docs/privacy.md](https://github.com/garrytan/gstack/blob/main/docs/privacy.md) · [docs/troubleshooting.md](https://github.com/garrytan/gstack/blob/main/docs/troubleshooting.md) · [docs/uninstall.md](https://github.com/garrytan/gstack/blob/main/docs/uninstall.md) · [docs/claude-plugin.md](https://github.com/garrytan/gstack/blob/main/docs/claude-plugin.md) · [docs/context-bill.md](https://github.com/garrytan/gstack/blob/main/docs/context-bill.md) · [docs/example-review.md](https://github.com/garrytan/gstack/blob/main/docs/example-review.md) · [docs/cut-skills.md](https://github.com/garrytan/gstack/blob/main/docs/cut-skills.md) · [docs/tutorial-first-sprint.md](https://github.com/garrytan/gstack/blob/main/docs/tutorial-first-sprint.md)
- 릴리스: [v1.116.1.0](https://github.com/garrytan/gstack/releases/tag/v1.116.1.0) · [v1.116.0.0](https://github.com/garrytan/gstack/releases/tag/v1.116.0.0) · [v1.115.0.0](https://github.com/garrytan/gstack/releases/tag/v1.115.0.0) · [v1.114.1.0](https://github.com/garrytan/gstack/releases/tag/v1.114.1.0) · [전체 릴리스](https://github.com/garrytan/gstack/releases)
- 평가·보안: [garrytan/gstack-evals](https://github.com/garrytan/gstack-evals)(README가 결과 링크의 근거로 가리키는 공개 평가 저장소) · [GHSA-249x-w96r-pw6c](https://github.com/garrytan/gstack/security/advisories/GHSA-249x-w96r-pw6c) · [보안 신고](https://github.com/garrytan/gstack/security/advisories/new) · [이슈 #2595 (Windows Smart App Control)](https://github.com/garrytan/gstack/issues/2595)
- 외부 도구: [Bun](https://bun.sh/) · [Git](https://git-scm.com/) · [Node.js](https://nodejs.org/) · [Aside](https://aside.com) · [Capy](https://capy.ai) · [Supabase](https://supabase.com)
- 관련 글: [오픈소스 추천 카테고리](/category/github-picks/) · [affaan-m/ECC — 에이전트 하네스 시스템](/affaan-m-ecc-agent-harness-system/) · [mattpocock/skills — 실제 엔지니어용 스킬](/mattpocock-skills-for-real-engineers/) · [VoltAgent/claude-code-skills — 1,800+ 스킬 디렉터리](/claude-code-skills-directory/) · [google-gemini/demolab — Gemini 팀 에이전트 스킬](/google-gemini-demolab-agent-skills/) · [NVIDIA/NOCA — 컴퓨터 유즈 에이전트](/nvidia-noca-open-computer-agent/) · [bytedance/deer-flow — SuperAgent 하네스](/bytedance-deer-flow-superagent-harness/) · [openhackai/OpenHack — 로컬 AI 보안 스캐너](/openhack-ai-security-scanner-pentest/) · [impeccable — AI 슬롭 UI 디자인 어휘](/impeccable-design-vocabulary-coding-agent/)

> 기준: 저장소 메타데이터(별 146,259 · 포크 21,570 · 구독자 761 · `open_issues_count` 75 = 열린 이슈 37 + 열린 PR 38 · 이슈 누적 1,435 · PR 누적 4,496 · 기여자 REST API 이름 있는 계정 16개(사람 14 + 봇 2) + 익명 이메일 저자 2명 · 생성 2026-03-12 06:22 KST · 최근 푸시 2026-12-29 14:12 KST · 기본 브랜치 `main` · 누적 커밋 2,229개 · 최신 커밋 `8399c65` 2026-12-29 14:08 KST · 릴리스 48개·태그 48개 · 최신 릴리스 `v1.116.1.0` 2026-12-29 08:28 KST · 가장 오래된 릴리스 `v1.91.242.0` 2026-10-26 21:01 KST · 저장소 크기 360,168 KB · 파일 5,046개 · 브랜치 2,641개 · GitHub 언어 TypeScript 52,305,111 B + Shell 2,941,492 B + Go Template 1,162,192 B + JavaScript 505,536 B + 기타 · MIT · 주제 5개 · 조회 2026-12-29 14:14 KST GitHub API 기준). OpenGraph 카드(Contributors 306 · Issues 37 · Stars 146k · Forks 22k)는 스냅샷으로 실측과 차이가 있습니다.
