---
layout: post
title: "[오픈소스 추천] alibaba/open-code-review — 결정론 파이프라인 + LLM 에이전트 하이브리드 코드 리뷰 CLI (★ 62,347 · Apache-2.0 · v1.15.6)"
description: "알리바바 내부 리뷰 도구에서 나온 결정론 파이프라인 + LLM 에이전트 하이브리드 AI 코드 리뷰 CLI. 내장 규칙 문서 71개·모델 제공자 31개, GitHub Actions 연동과 리뷰당 2.5M 토큰·오탐·코드 외부 전송 주의점까지 정리합니다."
date: 2026-12-30 12:40:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "코드리뷰", "AI에이전트", "정적분석", "보안룰셋", "Go"]
image:
  path: /images/open-code-review-2026-12-30.png
  alt: "alibaba/open-code-review 대표 이미지 — 왼쪽에는 코드 파일 카드가 컨베이어 벨트 위 필터·기어를 지나며 묶음으로 정리되고, 가운데 둥근 AI 로봇이 돋보기로 줄이 강조된 코드 diff 화면을 살피며 줄 단위 코멘트를 남기고, 오른쪽에는 자물쇠·벌레·스레드·데이터베이스 방패 타일과 체크리스트로 이어지는 하이브리드 코드 리뷰 개념 일러스트(텍스트 없음)"
permalink: /alibaba-open-code-review/
---

AI 코딩 에이전트가 코드를 쓰는 속도가 사람 리뷰어를 앞지르면서, "리뷰도 에이전트에게 맡기면 되지 않나" 싶지만 막상 써 보면 세 가지 불만이 반복됩니다. 큰 변경에서는 일부 파일만 대충 훑고, 지적한 줄 번호가 실제 코드와 어긋나고, 프롬프트를 살짝 바꾸면 품질이 널뛰는 것입니다. 원인은 단순합니다 — **언어로만 굴러가는 구조에는 리뷰 과정에 대한 '단단한 제약'이 없기** 때문입니다.

[alibaba/open-code-review](https://github.com/alibaba/open-code-review)는 이 문제를 **"결정론적 엔지니어링 × LLM 에이전트 하이브리드"**로 정면에서 다루는 오픈소스 AI 코드 리뷰 CLI입니다. 저장소 한 줄 소개는 **"Secure, fast, efficient, battle-tested at Alibaba's scale. Hybrid architecture code review tool: deterministic pipelines + LLM Agent, precise line-level comments, built-in multi-language ruleset (NPE, thread-safety, XSS, SQL injection), OpenAI & Anthropic compatible."** — 알리바바 규모에서 검증한, 결정론 파이프라인과 LLM 에이전트를 합친 줄 단위 코드 리뷰 도구라는 뜻입니다. README에 따르면 알리바바 그룹 내부의 공식 AI 코드 리뷰 도우미로 출발해 **지난 2년간 수만 명의 개발자**가 썼고 **수백만 건의 코드 결함**을 찾아냈다고 하며, 2026년 5월 18일 오픈소스로 공개됐습니다. 저장소는 이 글을 쓰는 **2026년 12월 30일 12:40 KST** 기준 별 **62,347**개입니다.

이 글에서는 GitHub API와 문서를 직접 조회한 숫자로 저장소 규모와 릴리스 속도를 정리하고, 결정론 파이프라인과 LLM 에이전트가 각각 무엇을 맡는지, 내장 규칙 문서 71개와 모델 제공자 31개가 무엇인지, GitHub Actions·GitLab CI에 붙이는 방법과 **코드 외부 전송·토큰 비용·오탐** 같은 주의점까지 한 번에 다룹니다.

> **이미지 안내**: 맨 위 대표 이미지는 이 글을 위해 새로 만든 AI 개념 일러스트(1344×756, 텍스트·로고 없음)입니다. 저장소의 스크린샷·로고는 싣지 않았고, 본문에 인용한 문장은 모두 짧은 인용과 출처 표시로만 사용했습니다.

## 3줄 핵심 요약

- **알리바바 내부 도구에서 나온 Apache-2.0 · Go 코드 리뷰 CLI**: 2026-05-18 공개, ★ **62,347** · 포크 **4,851** · 기여자 **268명** · 커밋 **1,047개** · 릴리스 **176개**(2026-07-08 `v1.7.5` → 2026-12-30 **`v1.15.6`**). GitHub Actions·GitLab CI·Bitbucket·Gerrit 같은 CI, VS Code·IntelliJ 확장, Claude Code·Codex·Cursor 같은 코딩 에이전트 플러그인과 **Agent Skills**까지 붙일 수 있습니다.
- **'틀리면 안 되는 단계'는 코드가 맡고, '판단'은 에이전트가 맡는다**: 파일 선택 → 규칙 매칭 → 관련 파일 묶음(그룹) → 그룹별 병렬 서브 에이전트 → 코멘트 위치 보정·반영(reflection) 모듈은 결정론적 파이프라인이 처리하고, 에이전트는 `file_read`·`code_search` 같은 **도구 6종**으로 근거를 모아 `code_comment`로 `bug`·`security`·`performance` 등 카테고리·심각도를 붙여 보고합니다. 내장 규칙 문서는 **71개**(Java·Go·Python·TypeScript/JS·Rust·SQL·GitHub Actions 등 70개 + 기본 fallback 1개), 모델 제공자는 **31개**입니다.
- **도구는 무료, 비용은 LLM(내 계정)에서 나온다 — 리뷰 한 건에 2.5M 토큰**: 프로젝트가 공개한 AACR-Bench(50개 저장소·실제 PR 200개·10개 언어)에서 1위(OpenCodeReview v1.14.6 + Qwen3.8-Flash)는 **F1 33.82% · 정밀도 24.59% · 재현율 54.11% · 평균 11분 57초 · 평균 2,514.6K 토큰**입니다. `review`는 변경분과 관련 코드를, `scan`은 파일 전체를 선택한 모델 제공자로 보내며 **비밀 정보를 자동으로 마스킹하지 않으므로** 사내 정책 확인이 먼저입니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [alibaba/open-code-review](https://github.com/alibaba/open-code-review) · 기본 브랜치 `main` · **2026-05-18 11:16 KST** 생성 · 저장소 크기 **64,985 KB**(약 63.5 MiB) · 파일 **1,524개**(디렉터리 포함 1,738항목) · GitHub 주제 6개(`agent`, `agent-skills`, `code-review`, `code-review-assistant`, `harness`, `repository-level-context`) · Discussions 있음 · 홈페이지 `https://open-codereview.ai` |
| 별 · 포크 · 이슈 | ★ **62,347** · 포크 **4,851** · 구독자 **188** · `open_issues_count` **343** = **열린 이슈 111 + 열린 PR 232** · 이슈 누적 **762**(열린 111 + 닫힌 651) · PR 누적 **1,618**(열린 232 + 닫힌 1,386, 그중 병합 862) · 기여자 REST API **268명** — 2026-12-30 12:40 KST GitHub API 조회 |
| 커밋 · 릴리스 | 누적 커밋 **1,047개** · 브랜치 **18개** · 릴리스 **176개**(`v1.7.5` 2026-07-08 ~ **`v1.15.6`** 2026-12-30 12:42 KST) · 최신 `main` 커밋 `6b811e1`(2026-12-29 21:43 KST, “refactor(review): share planning and streamline review and scan execution (#2395)”) · `pushed_at` 2026-12-30 12:25 KST · npm `@alibaba-group/open-code-review` 최신 **1.15.5**(배포된 버전 164개, 패키지 최초 공개 2026-05-21 — 릴리스 `v1.15.6`보다 한 버전 뒤) |
| 언어 · 라이선스 | **Go** 5,658,011 bytes(69.3%) · TypeScript 926,509(11.3%) · JavaScript 917,586(11.2%) · Kotlin 373,813(4.6%) · CSS 133,708 · Python 62,923 · HTML 40,898 · Shell 37,124 · Makefile 7,461 · PowerShell 5,678 · **Apache-2.0**(`LICENSE` 11,356 bytes, “Copyright 2026 alibaba/open-code-review Contributors”) |
| 규모 | `internal/` 597항목(에이전트·오케스트레이션·세션·툴·뷰어 등) · `pages/` 404(문서 사이트 소스) · `extensions/` 217(VS Code·IntelliJ·frontend) · `acp/` 135 · `cmd/opencodereview/` 130(CLI) · `plugins/` 65 · `examples/` 27(CI 예시 6종) · `skills/` 6 · 내장 규칙 문서 **71개** · 내장 모델 제공자 **31개** · 에이전트 도구 **6종** · 코딩 에이전트 통합 **9종** |
| 통합 | GitHub Actions(루트 `action.yml`) · GitLab CI · Bitbucket Pipelines · CodeUp · GitFlic · Gerrit · VS Code 확장 · IntelliJ IDEA 플러그인 · Claude Code·Codex·Copilot CLI·Cursor·Google Antigravity·Kimi Code·MiniMax Code·OpenCode·QCA Forward · Agent Skills(`npx skills add alibaba/open-code-review`) · MCP 클라이언트 |
| 문서 | [공식 사이트](https://open-codereview.ai) · [문서](https://open-codereview.ai/docs) · 문서 사이트 **24페이지 × 8개 언어**(en·zh·ja·ko·ru·tr·pt·id) · README 10개 언어(한국어 `docs/i18n/README.ko-KR.md` 포함) · CONTRIBUTING 한국어 번역 있음 · README에 OpenSSF Best Practices Gold 배지(`bestpractices.dev/projects/13328`) · GitHub 커뮤니티 프로필 건강도 87% |

> **숫자 이야기**: `open_issues_count` 343은 이슈 111개와 PR 232개의 합입니다(GitHub은 PR도 이슈로 셉니다). **열린 PR(232)이 열린 이슈(111)의 두 배가 넘습니다** — 개발이 활발한 만큼 PR 큐가 깁니다. 누적 PR 1,618개 중 862개(53.3%)가 병합됐고, 닫힌 PR 1,386개입니다.
>
> **릴리스 176개, 거의 하루에 하나꼴**: 첫 릴리스 `v1.7.5`(2026-07-08 14:25 KST)부터 최신 `v1.15.6`(2026-12-30 12:42 KST)까지 약 175일 동안 176개입니다. `v1.15.6`은 태그(12:16 KST) 직후 릴리스(12:42 KST)로 공개됐고, 기능 1건(리뷰 요약에 리네임 경로·모드 변경 표시 #2538)과 수정 3건(스캔 루트 경로 거부 #2492·빈 파일 건너뛰기 #2455·동기 툴 실행 시간 유지 #2531), 리팩터링 #2395가 들어 있습니다. npm 최신 버전은 이 글을 쓰는 시점에 아직 `1.15.5`입니다.
>
> **기여자 268명, 하지만 상위 1명이 3분의 1**: REST API 기준 `lizhengfeng101` 358커밋(34.2%) · `wu21-web` 43 · `chethanuk` 40 · `Qiyuanqiii` 30 · `stay-foolish-forever` 23으로 상위 5명이 494커밋(47.2%)입니다. 나머지 263명이 절반 조금 넘는 커밋을 나눠 가진, 회사 주도 + 넓은 커뮤니티 구조입니다.
>
> **별 수는 분 단위로도 움직입니다**: 모든 수치는 2026-12-30 12:40~12:43 KST 스냅샷이며, 이후 달라질 수 있습니다.

## 프로젝트 소개: "알리바바에서 2년, 내부 리뷰 도구를 그대로 열었다"

### 만든 배경 — 알리바바 내부 공식 AI 코드 리뷰 도우미

README 첫 문단은 프로젝트의 출신을 분명히 밝힙니다. “Open Code Review is an AI-powered code review CLI tool. It originated as Alibaba Group's internal official AI code review assistant — over the past two years, it has served tens of thousands of developers and identified millions of code defects. After thorough validation at massive scale, we incubated it into an open source project for the community. Simply configure a model endpoint to get started.” — 알리바바 그룹 내부의 공식 AI 코드 리뷰 어시스턴트로 수년간 수만 명이 썼고, 대규모에서 검증한 뒤 오픈소스로 공개했다는 것입니다. 저장소는 `alibaba` 조직 아래 있고, 라이선스 고지도 “Copyright 2026 alibaba/open-code-review Contributors”입니다.

하는 일은 이렇습니다. Git diff를 읽고, 바뀐 파일을 **도구를 쓸 수 있는 에이전트**에게 보내 파일 전체 내용을 읽고, 코드베이스를 검색하고, 다른 변경 파일을 참고해 **줄 단위로 정확한 구조화된 리뷰 코멘트**를 만들게 합니다. diff가 의미 없는 코드베이스(낯선 저장소 전체를 감사할 때)를 위해 `ocr scan`으로 파일 전체를 리뷰하는 모드도 있습니다.

### 일반 코딩 에이전트 리뷰의 세 가지 문제

README는 범용 에이전트(예: Skills를 붙인 Claude Code)에게 코드 리뷰를 맡길 때 겪는 불편을 셋으로 정리합니다.

| 문제 | README의 설명 | open-code-review의 대응 |
| :--- | :--- | :--- |
| **불완전한 커버리지** | 큰 변경에서 에이전트가 '대충 넘어가' 일부 파일만 골라 리뷰하고 나머지를 놓친다 | 파일 선택과 그룹 분할을 **결정론 로직**이 보장(그룹당 10파일 상한, 그룹별 격리된 컨텍스트) |
| **위치 어긋남(position drift)** | 지적한 문제가 실제 코드 위치와 맞지 않고 줄 번호·파일 참조가 흔들린다 | `existing_code`를 diff와 대조해 매칭하고, 실패하면 모델에 재배치를 요청하는 **독립 위치 보정 모듈**, 마지막에 diff와 대조해 명백히 틀린 발견을 거르는 필터 |
| **불안정한 품질** | 자연어 Skill은 디버깅이 어렵고 프롬프트가 조금만 바뀌어도 품질이 널뛴다 | **템플릿 엔진 기반 규칙 매칭**(`internal/config/rules/rule_docs`)과 시나리오 전용 프롬프트·툴셋 |

핵심 철학은 README의 표현 그대로 **"Deterministic Engineering × Agent Hybrid"** — 각자가 잘하는 일만 맡긴다는 것입니다. '틀리면 안 되는 단계'는 엔지니어링 로직이 정확성을 보장하고, 에이전트는 동적 판단과 동적 컨텍스트 수집에 집중합니다.

### 저장소 구조 — 파일 지도

| 경로 | 들어 있는 것 | 실측 |
| :--- | :--- | :--- |
| `cmd/opencodereview/` | `ocr` CLI — `review`, `scan`, `delegate`, `config`, `rules check`, `session`, `viewer`, `llm` 등 | 130항목(소스 + `_test.go`) |
| `internal/` | 핵심 엔진 — `agent`(선택·그룹·디스패치), `diff`, `llm`, `llmloop`(툴 루프·압축), `tool`, `config/rules`, `reviewtask`, `scan`, `session`, `viewer`, `telemetry`, `mcp` 등 | 597항목 |
| `internal/config/rules/rule_docs/` | 내장 규칙 문서 71개(언어·템플릿·매니페스트 규칙 70 + `default.md`) | 예: `go.md` 69줄, `python.md` 77줄, `rust.md` 66줄, `java.md` 41줄 |
| `action.yml` + `scripts/` | GitHub Actions 복합 액션 — PR 줄 단위 코멘트, 고정 요약(sticky summary), 증분 비파괴 게시 | 루트 `action.yml` |
| `examples/` | CI 예시 6종 — `github_actions`, `gitlab_ci`, `bitbucket_pipelines`, `codeup_ci`, `gitflic_ci`, `gerrit_ci` | 27항목 |
| `extensions/` | VS Code 확장 · IntelliJ IDEA 플러그인 · `frontend` | 217항목(Kotlin 373,813 bytes가 IDEA 플러그인) |
| `skills/` + `plugins/` | Agent Skills 2종(`open-code-review` 네이티브, `open-code-review-delegate` 위임)과 코딩 에이전트별 플러그인 | 6 + 65항목 |
| `acp/` | ACP(Agent Client Protocol) 서버 — 에디터·에이전트에서 로컬 리뷰를 호출하는 통로 | 135항목 |
| `pages/` + `docs/i18n/` | 공식 문서 사이트 소스와 번역. 24페이지 × 8개 언어(en·zh·ja·ko·ru·tr·pt·id), README 10개 언어 | 404항목 |
| `.opencodereview/rule.json` | **이 저장소 자신의 리뷰 규칙** — `internal/llm/providers.go` 변경 시 문서 4개 언어 동기화와 테스트를 강제 | 규칙 1개(`merge_system_rule: true`) |
| `.github/workflows/ocr-review.yml` | 이 저장소의 PR 리뷰 워크플로 — 루트 `action.yml`을 `uses: ./`로 **셀프 호스팅 러너에서 자기 자신으로 실행** | self-hosted + `node:24.22.1-trixie` 컨테이너 |

전체 파일은 **1,524개**(디렉터리 214개 포함 1,738항목)입니다. 루트에는 `LICENSE`, `README.md`, `CONTRIBUTING.md`, `GOVERNANCE.md`, `ROADMAP.md`, `ASSURANCE_CASE.md`, `AGENTS.md`, `CLAUDE.md`, `install.sh`, `install.ps1`, `action.yml`이 있고, 별도 `NOTICE` 파일은 없습니다(뷰어 아이콘·문서 아이콘 폴더에 아이콘용 NOTICE 2개만 있음).

## 핵심 아키텍처 및 보안 룰셋

### 1. 결정론 파이프라인 — "틀리면 안 되는 단계는 코드가 보장한다"

문서의 리뷰 파이프라인은 `Git diff → 필터·규칙 → 병렬 그룹 → (Plan) → 메인 루프 ↔ 도구 → 발견 검증 → Text / JSON / SARIF` 순서입니다. `ocr review --preview`를 쓰면 모델을 호출하지 않고 입력과 제외 목록을 먼저 볼 수 있습니다.

- **정확한 파일 선택**: 리뷰할 파일과 걸러낼 파일을 결정론적으로 정합니다. `include`는 기본 확장자·경로 필터를 넘어서 파일을 추가할 수 있지만, 바이너리·비밀 경로·명시적 `exclude`·Git diff 공급자가 이미 건너뛴 디렉터리는 되살릴 수 없습니다. 삭제된 파일과 너무 큰 패치는 대상에서 빠집니다.
- **스마트 파일 묶음(그룹)**: 관련 파일을 한 리뷰 단위로 묶습니다(예: `message_en.properties`와 `message_zh.properties`). 기본적으로 2~3개 파일을 묶고, 추가·삭제 줄이 **200줄 미만**이면 대체로 합칩니다. 200줄 이상이면 강한 연결만 합치고 나머지는 따로 리뷰합니다. 그룹은 최대 **10파일**, 각 그룹은 격리된 컨텍스트의 서브 에이전트로 돌아 **병렬 리뷰**가 가능합니다. 그룹 경계를 넘는 관련 파일은 읽기 전용 근거로 최대 2개까지 붙습니다(800토큰, 프롬프트 예산의 10% 이내).
- **세밀한 규칙 매칭**: 파일 특성에 맞는 규칙을 템플릿 엔진으로 고릅니다. 순수 자연어 안내보다 안정적이고 예측 가능합니다.
- **외부 위치 보정·반영 모듈**: 코멘트 위치와 내용 정확도를 독립 모듈로 끌어올립니다. 작업자는 에이전트가 계속 도는 동안 `existing_code`를 diff와 맞추고, 실패하면 재배치를 요청합니다. 줄 번호 `0`은 위치를 확인하지 못했다는 뜻입니다.
- **동시성**: `--concurrency`가 활성 그룹 수를 제한합니다(기본 **8**).

### 2. LLM 에이전트 루프 — 도구 6종으로 근거를 모은다

에이전트는 **Plan(선택) → Main → `--effort` 라운드** 순서로 동작합니다. Plan은 기본 꺼져 있고(`--plan`), 큰 변경에서 그룹당 체크리스트 요청을 한 번 보냅니다(모델은 도구를 호출할 수 없음). 본 루프에서 모델은 내장 도구로 근거를 모으고 `code_comment`로 발견을 보고한 뒤 `task_done`으로 라운드를 끝냅니다. `--effort`는 `low`·`medium`(기본)·`high`가 각각 최대 1·2·3라운드를 허용하고, 새 발견이 없는 라운드는 그룹 리뷰를 끝냅니다.

| 도구 | 하는 일 | Review | Scan |
| :--- | :--- | :---: | :---: |
| `file_read` | 파일의 줄 범위를 읽는다(최대 500줄·256 KiB, 줄당 2,048 bytes) | ✓ | ✓ |
| `file_read_diff` | 같은 변경 세트의 패치를 본다 | ✓ | — |
| `file_find` | 파일 이름으로 최대 100개 경로를 찾는다 | ✓ | ✓ |
| `code_search` | `git grep`으로 파일 내용을 검색한다(최대 100줄·줄당 512 bytes) | ✓ | ✓ |
| `code_comment` | 발견을 제출한다 — `path`, `content`, `existing_code`, `category`, `severity`, `suggestion_code`(선택) | ✓ | ✓ |
| `task_done` | 툴 루프를 끝낸다(`DONE`/`FAILED`) | ✓ | ✓ |

이 밖에 `--analysis`를 붙이면 별도 태스크가 `context_read`로 근거를 읽고 `submit_analysis`로 **동작·영향 분석** 보고서를 따로 냅니다(텍스트·JSON만). `code_comment`의 `category`는 `bug`·`security`·`performance`·`maintainability`·`test`·`style`·`documentation`·`other`, `severity`는 `critical`·`high`·`medium`·`low` 4단계입니다. 도구는 기본 제공만 쓰며 런타임에 끄거나 재정의할 수 없고, MCP 도구로 대체되지 않습니다. **MCP 서버는 커밋·범위 리뷰에서만** 붙습니다.

토큰 예산은 로컬 추정치로 관리합니다: `--max-tokens`(태스크별 입력 상한, 60% 초과 시 백그라운드 압축, 80% 이상이면 동기 압축 후 80%면 중단), `--max-tokens-budget`(리뷰 전체 입력+출력 소프트 상한, `0`은 무제한). `--max-tools`는 한 라운드 안의 도구 호출 턴 수를 제한합니다.

### 3. 내장 다중 언어 보안 룰셋 — 규칙 문서 71개

`internal/config/rules/rule_docs/`에 **71개** 규칙 문서가 들어 있습니다. 70개는 언어·템플릿·매니페스트별 규칙이고, 나머지 1개(`default.md`)는 어느 패턴에도 걸리지 않을 때 쓰는 fallback입니다.

| 분류 | 내장 규칙 문서(예) | 규칙이 보는 것 |
| :--- | :--- | :--- |
| 주력 언어 | `java.md` · `go.md` · `python.md` · `ts_js_tsx_jsx.md` · `kotlin.md` · `swift.md` · `csharp.md` · `php.md` · `ruby.md` · `scala.md` · `rust.md` | NPE(널 포인터), 논리 오류·경계 조건, 스레드 안전성(경쟁 조건·비원자적 복합 연산·이중 검사 잠금·비안전 컬렉션 동시 수정), 교착·goroutine 누수, N+1 쿼리, 데드 코드 |
| C 계열·임베디드·스마트 컨트랙트 | `c.md` · `cpp.md` · `cuda_hip.md` · `objc.md` · `verilog.md` · `vhdl.md` · `solidity.md` · `vyper.md` · `move.md` · `rego.md` · `shader.md` | 메모리·동시성·권한·재진입 등 언어별 위험 |
| 웹 템플릿 | `jinja.md` · `freemarker.md` · `erb.md` · `ejs_liquid_njk.md` · `handlebars_mustache.md` · `haml_slim.md` · `pug.md` · `astro.md` | SSTI·XSS·이스케이프 누락 |
| 데이터·설정·매니페스트 | `sql.md` · `github_workflows.md` · `github_config.md` · `yaml.md` · `terraform.md` · `bicep.md` · `json.md` · `pom_xml.md` · `build_gradle.md` · `package_json.md` · `cargo_toml.md` · `composer_json.md` · `protobuf.md` · `graphql.md` · `prisma.md` | SQL 인젝션·마이그레이션, 워크플로 권한·스크립트 인젝션, IaC 노출, 의존성 |
| 인프라·셸 | `powershell.md` · `nushell.md` · `nix.md` · `dhall.md` · `starlark.md` · `jsonnet.md` | 스크립트 위험·설정 오류 |
| 기타 언어 | `julia.md` · `r.md` · `haskell.md` · `elm.md` · `fsharp.md` · `ocaml.md` · `clojure.md` · `nim.md` · `zig.md` · `capnp.md` · `thrift.md` · `matlab.md` · `po.md` · `pot.md` · `properties.md` · `mapper_dao_xml.md` 등 | 각 언어 관용·호환성 규칙 |

Go 규칙 문서의 첫머리는 이 프로젝트의 리뷰 철학을 그대로 보여 줍니다. “Favor precision over recall: report only defects that are likely real in the changed code and its reachable context. A false positive costs reviewer trust. Treat correctness and security findings as blocking; style-only suggestions are non-blocking.” — **정확도를 재현율보다 우선**하고, `go vet`·Staticcheck·`go test -race`·컴파일러·`gofmt`가 이미 잡아 주는 것은 diff에 구체적인 사용자 영향이 보이지 않는 한 중복 보고하지 말라고 적어 두었습니다. Java 규칙 문서는 NPE 위험, `if` 조건 오류, 경계 조건, `switch` fall-through, 루프 안 DB 쿼리·N+1, 스레드 안전성(경쟁 조건·비원자적 복합 연산·불안전 지연 초기화·`ArrayList`/`HashMap` 동시 수정)을 다루고, **로컬 변수·단일 스레드 문맥·읽기 전용·불변 객체·이미 동기화된 코드는 보고하지 말라**는 예외 조건까지 명시합니다.

#### 규칙 우선순위 4단계와 커스텀 규칙

규칙은 경로마다 다음 순서로 해석되고 **처음 일치한 패턴이 이깁니다**.

| 우선순위 | 출처 | 경로 | 성격 |
| :---: | :--- | :--- | :--- |
| 1 (최상) | `--rule` 플래그 | 사용자가 지정 | CLI 한정 오버라이드 — 주면 항상 이김 |
| 2 | 프로젝트 설정 | `<repo>/.opencodereview/rule.json` | 커밋해도 되는 팀 규칙 |
| 3 | 전역 설정 | `~/.opencodereview/rule.json` | 사용자 개인 규칙 |
| 4 (최하) | 시스템 기본 | 바이너리에 내장된 `system_rules.json` | 언어별 내장 규칙 |

```json
{
  "exclude": ["**/generated/**", "**/*.gen.go"],
  "rules": [
    {
      "path": "src/api/**/*.go",
      "rule": "Validate request parameters before processing an order.",
      "merge_system_rule": true
    }
  ]
}
```

`merge_system_rule: true`를 빼면 그 경로의 기본 규칙을 **대체**하고, 넣으면 기본 규칙과 함께 적용합니다. 규칙이 어느 파일에 걸리는지는 `ocr rules check src/api/user.go`로 확인할 수 있습니다. 경로 패턴은 `doublestar/v4` 방식(`*`, `**`, `{a,b}`, `?`, `[abc]`)이고 대소문자를 구분하지 않습니다.

#### 기본 제외 목록과 비밀 경로

파일 선택 단계에서 **비밀 경로는 `include`로도 되살릴 수 없습니다** — `**/.ssh/**`, `**/id_rsa`, `**/id_dsa`, `**/id_ecdsa`, `**/id_ed25519`, `**/.netrc`, `**/_netrc`, `**/.npmrc`, `**/.pypirc`, `**/.dockercfg`, 그리고 `.env`와 모든 `.env.*`(단 `.env.example`·`.env.sample`·`.env.template` 제외)입니다. 기본 제외 목록은 테스트 파일(`**/*_test.go`, `**/*.spec.*`, `**/__tests__/**` 등), 스냅샷·픽스처, 생성 코드(`**/*.pb.go`, `**/*.gen.go`, `**/*.min.{js,css}`), 의존성·캐시·빌드 산출물(`node_modules`, `vendor`, `dist`, `target`, `.venv`, `.terraform` 등)을 다룹니다. `**/build/**`와 `**/bin/**`은 손으로 쓴 소스를 두는 경우가 있어 의도적으로 빠져 있습니다. Go 테스트 파일(`**/*_test.go`)처럼 기본 제외 목록에 걸리는 파일은 프로젝트 규칙의 `include`나 `exclude` 조정으로 리뷰 대상에 넣을 수 있습니다 — 기본 설정이 테스트 코드를 자동으로 리뷰하지 않는다는 점은 팀에 따라 장점이자 단점입니다.

### 4. 모델 제공자 31개 — OpenAI·Anthropic 호환 + 커스텀 게이트웨이

`ocr llm providers`로 설치된 CLI의 제공자 목록을 볼 수 있고, 문서 기준 내장 제공자는 **31개**입니다.

| 묶음 | 제공자 |
| :--- | :--- |
| 대화형 API | `anthropic`(Anthropic Messages) · `openai`(Chat Completions) · `openai-responses` · `bedrock`(AWS 자격 증명 체인) · `chatgpt`(ChatGPT 로그인, Responses API — 프리뷰) |
| 글로벌 라우터·클라우드 | `openrouter` · `edenai` · `gemini` · `litellm`(기본 `http://localhost:4000/v1`) · `ollama-cloud` · `xai` · `mistral` · `novita` · `siliconflow` · `siliconflow-cn` |
| 중국계 클라우드 | `dashscope` · `dashscope-tokenplan` · `qwen-cloud` · `volcengine` · `deepseek` · `tencent-tokenhub` · `hy-tokenplan` · `iflytek` · `kimi` · `kimi-global` · `z-ai` · `z-ai-coding` · `mimo` · `minimax` · `minimax-cn` · `baidu-qianfan` |
| 직접 연결 | `custom_providers.<이름>` — 사내 게이트웨이의 URL·프로토콜(`anthropic`/`openai`/`openai-responses`)·모델·키를 지정 |

프로토콜은 Anthropic Messages와 OpenAI 호환(Chat Completions·Responses)을 지원합니다. `ocr llm test`로 연결을 확인하고, `ocr config provider`·`ocr config model`로 대화형 설정을 합니다. 로컬 모델(Ollama 등)은 **네이티브 도구 호출(tool calls)**을 지원해야 하며, 지원하지 않으면 “No tool calls parsed” 오류가 납니다. 모델마다 thinking 파라미터 처리가 달라서 액션의 `llm_extra_body` 기본값은 `{"thinking": {"type": "disabled"}}`로 thinking을 끄고 시작합니다.

### 5. 출력과 세션 — Text·JSON·SARIF, 세션 뷰어

- `--format`은 `text`·`json`·`sarif` 중 선택입니다. SARIF는 GitHub Code Scanning 같은 도구로 넘기기 좋습니다.
- 세션은 `<OCR_HOME>/sessions/`(`~/.opencodereview/sessions/`)에 JSONL로 저장되고, `ocr session list`로 목록을, `ocr viewer`로 브라우저에서 리뷰 세션을 열어 **리뷰된 파일·토큰 사용량**을 보고 코멘트를 fixed/ignored로 표시할 수 있습니다.
- 중단된 범위·커밋 리뷰는 `--resume <session-id>`로 이어서 하며, 이미 리뷰한 파일 결과를 재사용합니다. 단, 선택한 변경이 저장된 세션과 일치해야 합니다(워크스페이스는 `HEAD`와 입력 일치, 커밋·범위는 양 끝 리비전 일치).
- `ocr scan`은 diff 없이 파일 전체를 리뷰합니다(`ocr scan --path internal/agent`, `--resume`).

## 설치·활용법

### 1. 설치 — npm·Homebrew·설치 스크립트·릴리스 바이너리

요구 사항은 **Git 2.41 이상**, Windows·macOS·Linux입니다. Node.js 자체는 필수가 아니고 npm 설치도 정적 바이너리를 받는 방식입니다.

```bash
# 1) npm (권장)
npm install -g @alibaba-group/open-code-review

# 2) Homebrew (macOS / Linux)
brew install open-code-review

# 3) 설치 스크립트 (macOS / Linux, amd64·arm64)
curl -fsSL https://open-codereview.ai/install.sh | sh

# 4) GitHub Releases 바이너리 — sha256sum.txt와 대조 후 PATH에 두기
# 설치 확인
ocr version
ocr review --help
```

Windows는 PowerShell 5.1+에서 `irm https://open-codereview.ai/install.ps1 | iex`를 씁니다(기본 설치 위치 `%LOCALAPPDATA%\Programs\ocr`). npm 설치본은 `ocr`를 실행할 때마다 백그라운드로 최신 버전을 확인해 **자동 업그레이드**합니다(18분 쿨다운). 끄려면 `OCR_NO_UPDATE=1`입니다.

### 2. 모델 설정과 연결 확인

```bash
ocr config provider      # 내장 제공자 선택 또는 커스텀 추가 — API 키 입력, 연결 테스트까지
ocr config model         # 활성 제공자에서 모델 선택
ocr llm test             # 연결 확인 (401/403이면 자격 증명·모델 접근 권한 점검)
ocr llm providers        # 설치된 CLI의 제공자·프로토콜·base URL·환경변수 목록
```

리뷰 언어도 바꿀 수 있습니다. `ocr config set language Chinese`처럼 저장하거나, 한 번만 `OCR_LANGUAGE=Japanese ocr review`처럼 환경변수로 지정합니다(문서 예시). 저장된 값이 환경변수보다 우선하고, 아무것도 없으면 영어입니다.

### 3. 리뷰 실행 — 워크스페이스·브랜치 범위·커밋·전체 스캔

```bash
cd your-project

# 워크스페이스 모드 — staged·unstaged·untracked 변경 전부
ocr review

# 현재 브랜치 — main과 갈라진 뒤의 변경 (--to 기본값은 HEAD)
ocr review --from main

# 브랜치 범위 — merge-base 기준
ocr review --from main --to feature-branch

# 단일 커밋
ocr review --commit abc123

# 중단된 리뷰 이어 가기
ocr session list
ocr review --from main --to feature-branch --resume <session-id>

# 파일 전체 스캔 — diff·git 이력 없이 파일을 통째로 감사
ocr scan
ocr scan --path internal/agent

# 결과를 JSON 파일로 저장 (AI 호스트 에이전트에 권장)
ocr review --format json --output result.json

# 모델을 호출하지 않고 선택·제외·규칙만 미리 보기
ocr review --preview
ocr rules check src/api/user.go

# 위임 모드 — 호스트 에이전트가 직접 리뷰 (OCR LLM 설정 불필요)
ocr delegate preview
ocr delegate rule src/main.go src/handler.go
```

자주 쓰는 비용·품질 조절 옵션은 `--effort low`(빠른 1라운드 점검), `--exclude '**/generated/**'`(생성 파일 제외), `--concurrency 4`(동시 그룹 수), `--max-tokens-budget`(전체 토큰 상한), `--plan`(그룹별 체크리스트), `--background`/`--background-file`(이번 리뷰에만 줄 배경 설명)입니다.

### 4. GitHub Actions 통합 — PR에 줄 단위 코멘트

문서는 저장소의 [`examples/github_actions/ocr-review.yml`](https://github.com/alibaba/open-code-review/blob/main/examples/github_actions/ocr-review.yml)을 기본 브랜치의 `.github/workflows/ocr-review.yml`로 저장하라고 안내합니다. 전체 템플릿은 `pull_request_target`(opened·synchronize·reopened)과 `issue_comment`(`/open-code-review` 또는 `@open-code-review`로 재리뷰 요청) 트리거, PR 단위 동시성 그룹, 봇·비멤버 댓글 차단을 포함합니다. 핵심만 줄이면 다음과 같습니다.

{% raw %}
```yaml
name: OpenCodeReview PR Review
on:
  pull_request_target:
    types: [opened, synchronize, reopened]
permissions:
  contents: read
  pull-requests: write
jobs:
  code-review:
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - name: Run OpenCodeReview
        uses: alibaba/open-code-review@main
        with:
          llm_url: ${{ secrets.OCR_LLM_URL }}
          llm_auth_token: ${{ secrets.OCR_LLM_AUTH_TOKEN }}
          llm_model: ${{ vars.OCR_LLM_MODEL }}
          llm_use_anthropic: ${{ vars.OCR_LLM_USE_ANTHROPIC }}
          language: English
          effort: medium
          review_concurrency: '4'
          stream_progress: 'true'
          incremental: 'true'
```
{% endraw %}

Secrets·Variables 설정은 **Settings → Secrets and variables → Actions**에서 합니다: `OCR_LLM_URL`(모델 API 엔드포인트), `OCR_LLM_AUTH_TOKEN`(토큰)은 Secret, `OCR_LLM_MODEL`(모델 ID), `OCR_LLM_USE_ANTHROPIC`(Anthropic Messages는 `true`, OpenAI Chat Completions는 `false`)은 Variable입니다. 작은 PR 하나를 열어 **OpenCodeReview PR Review** 실행과 PR의 요약·줄 단위 코멘트를 확인하면 됩니다.

| 주요 액션 입력 | 용도 |
| :--- | :--- |
| `llm_protocol` | `anthropic`·`openai`·`openai-responses` — `llm_use_anthropic`보다 우선 |
| `llm_reasoning_effort` | `minimal`·`low`·`medium`·`high`·`max` — OpenAI 호환 프로토콜 전용 |
| `effort` | 리뷰 라운드 `low`·`medium`·`high`(CLI ≥ 1.10.0) |
| `max_tokens_budget` | 전체 입력+출력 토큰 소프트 상한, `0`은 무제한. 예산이 부르면 부분 커버리지로 성공(exit 0)할 수 있음 |
| `review_concurrency` · `stream_progress` | `ocr review --concurrency`, 진행 로그 실시간 출력 |
| `rule` · `background` | 커스텀 규칙 JSON 경로, 이번 리뷰 배경 설명 |
| `ocr_version` · `github_token` | CLI 버전(기본 `latest`, `v1.9.6` 이상), 코멘트 게시 토큰(기본 `GITHUB_TOKEN`) |

위 스니펫은 최소 골격이고, 실제로 쓸 때는 저장소의 전체 템플릿을 그대로 쓰는 편이 좋습니다. 전체 템플릿은 PR 단위 동시성 그룹(`concurrency`)으로 오래된 리뷰를 취소하고, `issue_comment` 트리거는 봇 댓글을 빼고 `MEMBER`·`OWNER`·`COLLABORATOR`가 `/open-code-review`·`@open-code-review`로 시작하는 댓글을 남길 때만 실행되며, `issue_comment` 이벤트에서는 `actions/github-script`로 PR의 `base_ref`·`head_sha`를 따로 조회해 넣습니다. 이 게이트를 빼면 누구나 댓글로 LLM 쿼터를 소모시킬 수 있으니 그대로 두는 것이 좋습니다.

### 5. 다른 CI와 코딩 에이전트에서 쓰기

- **GitLab CI**: `.gitlab-ci.yml`과 `post_review.py` 두 파일을 저장소 루트에 복사하고 CI/CD 변수에 `OCR_LLM_URL`·`OCR_LLM_AUTH_TOKEN`·`OCR_LLM_MODEL`을 둡니다. 게시에는 `api` 스코프의 `GITLAB_API_TOKEN`이 필요하고, `GIT_DEPTH: 0`을 유지해야 merge-base를 찾습니다. 이미 파이프라인이 있으면 템플릿을 `ci/ocr-review.yml`로 두고 `include`하면 됩니다.
- **그 밖의 CI**: Bitbucket Pipelines·CodeUp·GitFlic·Gerrit용 예시가 `examples/`에 있습니다.
- **에이전트 스킬 2종**: 리뷰할 프로젝트에서 `npx skills add alibaba/open-code-review`를 실행해 스킬과 에이전트를 고릅니다. Claude Code·Codex·Copilot CLI·Cursor·Google Antigravity·Kimi Code·MiniMax Code·OpenCode·QCA Forward용 플러그인과 수동 설치 안내는 `plugins/open-code-review/`에 있습니다.

| 모드 | 네이티브(native) | 위임(delegation) |
| :--- | :--- | :--- |
| 스킬 | `open-code-review` | `open-code-review-delegate` |
| 리뷰하는 주체 | OCR의 전용 리뷰 에이전트·파이프라인 | 지금 쓰는 코딩 에이전트가 OCR의 파이프라인·가드레일을 따르며 수행 |
| 모델·인증 | OCR 자체 제공자 설정 | 호스트 에이전트의 기존 모델·인증 |
| 고를 때 | OCR용 모델 엔드포인트가 있고 전체 파이프라인을 쓰고 싶을 때 | 별도 API 키가 없거나 기존 에이전트 구독·설정을 쓰고 싶을 때 |

위임 모드에서 OCR CLI와 스킬은 파일 선택·규칙 해석·커버리지 요구·구조화된 보고를 제공하지만, **OCR의 전체 네이티브 파이프라인을 돌리는 것은 아니며** 호스트 에이전트의 구독·사용 한도·비용은 그대로 듭니다. 호스트 에이전트 구독이 네이티브 모드의 API 자격 증명이 되는 것도 아닙니다.

- **에디터**: VS Code 확장과 IntelliJ IDEA 플러그인이 발견을 편집기 안에 인라인으로 보여 줍니다(IDEA 플러그인은 소스에서 빌드·로컬 설치 가능).
- **MCP**: `ocr review`가 MCP 클라이언트로 외부 도구 서버를 붙일 수 있습니다(커밋·범위 리뷰 전용).

## 라이선스 · 활용 시 꼭 챙길 주의사항

### 1. Apache-2.0 — 상업적 이용 가능, 특허 실시권 포함, 고지 의무

`LICENSE`는 **11,356 bytes**의 Apache License 2.0 전문이고 마지막에 “Copyright 2026 alibaba/open-code-review Contributors”가 적혀 있습니다. GitHub API의 `spdx_id`도 `Apache-2.0`입니다.

| Apache-2.0이 뜻하는 것 | 실무 해석 |
| :--- | :--- |
| 상업적 이용·수정·배포·사적 이용 허용 | 회사 업무에 쓰고, 고쳐서 사내 배포하는 것도 됩니다. |
| **특허 실시권 부여** | 기여자가 가진 특허를 사용 권한으로 함께 허락합니다(특허 소송을 걸면 그 권한이 끊김). MIT에는 없는 조항입니다. |
| 저작권 고지·라이선스 사본 포함, 변경 사항 명시 | 코드를 재배포할 때 `LICENSE` 사본과 저작권 고지를 함께 넣고, 수정했다면 그 사실을 밝혀야 합니다. |
| 상표권 부여 없음 · 보증 없음 | “open-code-review”라는 이름·로고를 쓸 권리는 따로 허락을 받아야 하고, 소프트웨어는 “AS IS”입니다. |

루트에 `NOTICE` 파일은 없습니다(Apache-2.0은 NOTICE가 있을 때 그 내용을 전달하도록 요구). 내장 뷰어 아이콘과 문서 사이트 아이콘 폴더에 아이콘 출처용 NOTICE 파일 2개가 있으니, 그 자산을 따로 떼어 배포할 때는 확인하는 편이 좋습니다. 법률 자문이 아니므로 상업적 재배포 전에는 원문과 전문가 확인이 필요합니다.

### 2. 코드가 외부 LLM으로 전송된다 — 가장 먼저 따져야 할 것

FAQ의 답은 분명합니다. “`review` sends changes and relevant code to the selected model provider. `scan` sends entire files. Delegation uses your agent's model. Local logs can also contain code.” — `review`는 변경분과 **관련 코드**를, `scan`은 **파일 전체**를 선택한 모델 제공자에게 보냅니다. 위임 모드에서는 호스트 에이전트의 모델로 갑니다. 그리고 “OCR does not automatically redact secrets in file contents.” — **파일 내용의 비밀 정보를 자동으로 마스킹하지 않습니다.** 제외되는 비밀 경로(`.env`·`id_rsa`·`.netrc` 등)는 파일 선택 단계의 목록일 뿐, 코드 안에 하드코딩된 키·토큰·고객 데이터를 걸러 주지 않습니다.

| 경로 | 무엇이 남나 | 기본값 |
| :--- | :--- | :--- |
| 모델 제공자(외부 API) | 변경분·관련 코드(`review`), 파일 전체(`scan`), 프롬프트·도구 결과 | 항상 — 제공자 선택은 사용자 몫 |
| 로컬 세션 JSONL | `~/.opencodereview/sessions/`의 세션 기록 — **소스 코드가 들어갈 수 있음** | 항상 저장 |
| 텔레메트리(OpenTelemetry) | 모델명·저장소 경로·오류·토큰 수. 프롬프트·응답 본문은 **미포함** | **꺼짐(off)** |
| 원시 HTTP 로깅 | 요청·응답 본문 그대로(재시도 포함), 헤더만 마스킹. `~/.opencodereview/raw/...` | 꺼짐(`OCR_RAW_LOGGING=1`로 켬) |

내부 정책상 외부 LLM 전송이 안 된다면 두 가지 길이 있습니다. ① 사내 OpenAI 호환 게이트웨이를 `custom_providers`로 붙이거나 ② **위임 모드**(별도 OCR 자격 증명 없이 이미 승인된 호스트 에이전트 모델 사용)를 고릅니다. `curl | sh` 설치본이 아니라 npm·바이너리로 버전을 고정하고, 세션 디렉터리(`~/.opencodereview`)의 보관·삭제 정책을 정해 두는 것도 함께 챙기세요. 내장 제공자 31개 중 상당수가 중국계 클라우드(`dashscope`, `deepseek`, `kimi`, `z-ai` 등)라는 점도 조직 정책상 먼저 확인할 부분입니다.

```bash
# 사내 게이트웨이 예시 — OpenAI Chat Completions + 도구 호출 지원 모델
ocr config set provider gateway
ocr config set custom_providers.gateway.url https://gateway.example.com/v1
ocr config set custom_providers.gateway.protocol openai
ocr config set custom_providers.gateway.model my-model
ocr config set custom_providers.gateway.api_key "$GATEWAY_API_KEY"
ocr llm test
```

### 3. 토큰 비용 — 리뷰 한 건에 2.5M 토큰

프로젝트가 공개한 벤치마크 표(아래)에서 1위 조합의 리뷰 한 건당 평균 토큰은 **2,514.6K(약 251만 토큰)**, 평균 시간은 **11분 57초**입니다. 2위 Claude-5-Opus 조합은 1,952.6K 토큰·17분 7초, 3위 Qwen3.8-Max 조합은 1,620.9K 토큰·20분 40초입니다. PR 하나에 이 정도 토큰이 들면 모델 단가에 따라 **PR당 비용이 꽤 커집니다**. 비용을 줄이는 수단은 문서가 안내하는 그대로입니다.

- `--effort low`(1라운드), 생성 파일·큰 잠금 파일은 `--exclude` 또는 `.opencodereview/rule.json`의 `exclude`
- `--max-tokens-budget`으로 전체 상한을 걸고, 상한에 걸리면 `manifest.coverage.failed`와 경고를 확인(부분 리뷰로 exit 0이 나올 수 있음)
- 큰 변경은 커밋을 쪼개고, 리뷰가 필요 없는 저장소는 `--preview`로 먼저 확인
- GitHub Actions에서는 PR 라벨·경로 필터로 큰 PR에만 돌리거나 `review_concurrency`를 낮춰 동시 호출을 제한

### 4. 오탐 — 벤치마크 정밀도 24.59%

프로젝트는 **AACR-Bench**로 리뷰 품질을 공개합니다. 인기 오픈소스 저장소 50곳에서 고른 **실제 PR 200개**, **10개 프로그래밍 언어**이고, 판정 모델은 **Claude Sonnet 5.5**(AACR-Bench v2.1 기본 프롬프트·파라미터)입니다. 사이트에는 80명 이상 시니어 엔지니어가 교차 검증했다고 적혀 있습니다. 이 글을 쓰는 시점의 공개 리더보드 상위 3위는 다음과 같습니다(모두 OpenCodeReview **v1.14.6**).

| 순위 | 모델 | F1 | 정밀도(Precision) | 재현율(Recall) | 평균 시간 | 평균 토큰 |
| :---: | :--- | ---: | ---: | ---: | ---: | ---: |
| 1 | Qwen3.8-Flash (Alibaba) | **33.82%** | 24.59% (408/1659) | 54.11% (467/863) | 11m 57s | 2,514.6K |
| 2 | Claude-5-Opus (Anthropic) | 32.09% | 24.98% (349/1397) | 44.84% (387/863) | 17m 7s | 1,952.6K |
| 3 | Qwen3.8-Max (Alibaba) | 31.96% | 26.78% (304/1135) | 39.63% (342/863) | 20m 40s | 1,620.9K |
| 11 | GPT-6-Astra (OpenAI) | 22.93% | 26.77% (155/579) | 20.05% (173/863) | 17m 19s | 766.3K |

숫자를 읽는 법이 중요합니다. **정밀도 24.59%는 “보고한 코멘트 4개 중 1개만 실제 결함”**이라는 뜻이고, 재현율 54.11%는 “실제 결함의 절반 정도를 찾았다”는 뜻입니다. 1위의 F1이 33.82%라는 것은 **줄 단위 리뷰가 여전히 어려운 과제**라는 뜻이지, “사람 리뷰어를 대체한다”는 뜻이 아닙니다. 게다가 이 벤치마크는 도구를 만든 회사가 공개한 자체 벤치마크이고, 판정 모델도 그 시점의 최상위 모델입니다. 실제 리뷰에서도 오탐은 사람이 걸러야 하며, 문서 스스로 `--effort`·예산이 부족하면 **부분 리뷰인데도 exit 0**이 나올 수 있다고 경고합니다. 자동 머지 차단 게이트로 쓰기보다 **사람 리뷰어의 보조·1차 필터**로 쓰고, 심각도(`critical`·`high`)와 카테고리(`security`·`bug`)로 노이즈를 관리하는 편이 현실적입니다.

최근 열린 이슈가 보여 주는 한계도 있습니다.

- **이슈 #2533** (2026-12-29, 열림): v1.15.4에서 약 +1만 줄 규모의 큰 diff를 리뷰하면 **중간에 출력 없이 오래 멈춘다**는 보고입니다. 장기간 재현되는 문제라고 합니다.
- **이슈 #2530** (2026-12-28, 열림, 댓글 3): v1.15.0에 추가된 “Evidence checkpoint” 메시지가 `code_search` 3라운드 뒤 리뷰를 일찍 끝내도록 유도해, **v1.15.1이 v1.14.17은 잡아낸 심각한 버그를 놓쳤다**는 보고입니다. 패치 버전 사이 회귀가 있는 만큼 버전을 고정하고 업그레이드 때 재검증하는 편이 좋습니다.

### 5. GitHub Actions의 pull_request_target — 비밀을 포크 PR에 노출하는 구조

공식 템플릿은 포크 PR에서도 Secrets를 쓸 수 있도록 `pull_request_target`을 씁니다. 문서의 경고는 명확합니다. “`pull_request_target` can access repository secrets even for forks. Keep the trusted base checkout and comment author checks. Never run untrusted PR code in this job.” — 액션은 diff만 읽고 PR 코드를 실행하지 않기 때문에 안전하다는 전제이고, 템플릿에는 **신뢰할 수 있는 base 브랜치 체크아웃**, 봇 댓글 제외, `MEMBER`·`OWNER`·`COLLABORATOR`만 허용하는 댓글 트리거 게이트가 이미 들어 있습니다. 이 부분을 수정하거나 빼지 말고 그대로 쓰세요.

- 워크플로 파일의 `uses: alibaba/open-code-review@main`은 움직이는 참조입니다. 공급망 안전을 위해 **태그나 커밋 SHA로 고정**하는 편이 낫습니다.
- 권한은 템플릿처럼 `contents: read`·`pull-requests: write`로 최소화하고, `timeout-minutes: 30` 같은 상한을 유지합니다.
- 커스텀 `rule` 파일도 코드와 같은 리뷰 대상이니 외부 PR이 규칙을 바꿀 수 없는지(base에서 읽는지) 확인합니다.

### 6. npm 자동 업데이트 — 조용히 백그라운드로 업그레이드

문서에 따르면 npm으로 설치하면 `ocr`가 실행될 때마다 백그라운드에서 레지스트리의 최신 버전을 확인하고 **조용히 자동 업그레이드**합니다(18분 쿨다운, `OCR_UPDATE_INTERVAL`로 조정). 정적 바이너리는 이 동작에서 빠집니다. 통제된 CI·사내 환경에서는 `OCR_NO_UPDATE=1`로 끄고, `npm install -g @alibaba-group/open-code-review@1.15.5`처럼 **버전을 고정**하는 것이 예측 가능합니다. 액션의 `ocr_version` 입력(기본 `latest`)도 같은 이유로 고정할 수 있습니다.

### 7. 설치 스크립트·미러 주의

공식 설치 스크립트(`curl ... | sh`)와 별개로, GitHub 접근이 느린 지역을 위해 `OCR_GITHUB_MIRROR` 환경변수를 제공합니다. 문서 스스로 “The mirror is a third-party service”라며, 미러를 쓰면 **바이너리와 `sha256sum.txt`를 모두 미러에서 받으므로 악성 미러가 변조된 바이너리와 그에 맞는 체크섬을 함께 줄 수 있다**고 경고합니다. 미러를 쓰지 않는다면 릴리스 페이지의 `sha256sum.txt`와 직접 대조하세요. 요구 사항인 **Git 2.41 이상**도 사내 개발자 PC·러너에서 먼저 확인해야 합니다.

### 8. 활동량·성숙도 — 하루가 멀다 하고 릴리스, 그만큼 빠른 변경

- **릴리스 176개**가 약 175일 동안 나왔습니다. `v1.15.5`(12-29 11:51 KST) 다음 날 `v1.15.6`(12-30 12:42 KST)이 나와, 주 단위가 아니라 **일 단위로 바뀝니다**. npm 패키지도 릴리스보다 늦게 따라옵니다(`v1.15.6` 릴리스 시점 npm 최신은 `1.15.5`).
- **커밋 1,047개 · 기여자 268명**이지만 상위 1명이 34.2%, 상위 5명이 47.2%입니다. 회사 주도 개발이 빠른 속도를 만들지만, 방향은 회사가 정합니다.
- **열린 PR 232개**가 쌓여 있어 이슈·PR 응답이 즉각적이지 않을 수 있습니다. 커뮤니티 PR 병합률은 누적 기준 53.3%(862/1,618)입니다.
- `main`은 매일 바뀌므로 액션·CLI 모두 **버전 고정 + 업그레이드 시 재검증**이 안전합니다.

### 9. 숫자 읽는 법

- `open_issues_count` 343은 **이슈 111 + PR 232**의 합계입니다. GitHub은 PR을 이슈로 합쳐 세므로, 이슈만 세려면 검색 API에서 `is:issue`·`is:pr`로 나눠야 합니다.
- 별·포크·이슈·구독자·기여자·릴리스 숫자는 **2026-12-30 12:40~12:43 KST** GitHub API 스냅샷입니다.
- 커밋 1,047개는 `main` 기준 REST API의 마지막 페이지(1,047번째 페이지에 1건, 1,048번째 페이지 0건)로 확인했습니다.
- 벤치마크 수치는 2026-12-30 `open-codereview.ai/benchmark` 공개 리더보드(v1.14.6 기준)이며, 이후 버전에서 달라질 수 있습니다.

## 오늘의 실무 포인트 (인사이트)

- **리뷰 자동화에서 '재현성'이 필요한 부분은 결정론으로, '판단'이 필요한 부분만 에이전트로.** 파일 선택·그룹 분할·규칙 매칭·위치 검증을 코드가 맡고 모델은 근거 수집과 판단에만 씁니다. 이 분업은 코드 리뷰뿐 아니라 로그 분석·문서 생성·QA 자동화에도 그대로 옮겨 쓸 수 있는 설계입니다. "에이전트가 자주 틀리는 단계는 무엇이고, 그것을 결정론 코드로 바꿀 수 있나"를 먼저 묻는 습관이 품질을 바꿉니다.
- **규칙은 프롬프트가 아니라 버전 관리되는 파일로.** `.opencodereview/rule.json`에 팀 규칙을 커밋하고 `merge_system_rule`로 내장 규칙에 얹는 방식은, 사내 코드 표준을 코드 리뷰에 기계적으로 반영하는 가장 현실적인 방법입니다. 이 저장소 자신도 `providers.go`를 건드리면 문서 4개 언어와 테스트를 함께 고치라고 규칙으로 강제합니다.
- **벤치마크는 정밀도부터 읽어야 한다.** 1위의 F1 33.82%·정밀도 24.59%는 "코멘트 4개 중 3개는 사람이 버려야 할 수 있다"는 뜻입니다. 자가 벤치마크라는 점까지 감안하면, 도입 전 **우리 저장소의 실제 PR 5~10개**로 오탐·미탐을 직접 세어 보는 것이 공개 점수보다 정확합니다.
- **위협 모델은 '코드가 나가는 세 갈래'로 정리한다.** ① 모델 제공자(항상), ② 로컬 세션 JSONL(항상, 소스 코드 포함 가능), ③ 텔레메트리·원시 로깅(기본 꺼짐). 자동 비밀 마스킹이 없다는 점을 전제로, 사내에서는 게이트웨이·위임 모드·세션 보관 정책을 먼저 정하세요. 제공자 목록에 중국계 클라우드가 많다는 점도 정책 검토 대상입니다.
- **비용은 리뷰당 250만 토큰 — 작은 PR에만 돌리면 대부분 해결된다.** `--effort low`, `--exclude`, `--max-tokens-budget`, 경로·라벨 필터로 큰 변경에만 돌리고, 부분 리뷰 exit 0을 성공으로 오해하지 않도록 `manifest.coverage.failed`를 함께 보세요.
- **CI에서는 `pull_request_target` 게이트와 액션 참조 고정이 핵심.** 공식 템플릿의 작성자 게이트(댓글 트리거를 MEMBER/OWNER/COLLABORATOR로 제한)와 base 체크아웃을 유지하고, `@main` 대신 태그·SHA로 고정하세요. npm 자동 업데이트도 `OCR_NO_UPDATE=1`로 끄는 편이 안전합니다.
- **한국어를 포함한 8개 언어 문서와 `language` 옵션.** 문서 24페이지가 한국어를 포함해 8개 언어로 번역돼 있고, `OCR_LANGUAGE`·액션 `language`로 리뷰 코멘트 언어를 바꿀 수 있습니다(문서 예시는 `Japanese`·`Chinese`·`English`). 사내 도입 시 온보딩 문서를 따로 번역할 부담이 적습니다.
- **이미 같은 주제의 도구와 함께 비교해 보라.** 소스·웹 취약점 스캔은 [openhackai/OpenHack](/openhack-ai-security-scanner-pentest/), LLM 자체의 약점 테스트는 [NVIDIA/garak](/nvidia-garak-llm-vulnerability-scanner/), 런타임 방어는 [Dynamic Immunity](/dynamic-immunity-ai-runtime-defense/), 에이전트 산출 코드의 리뷰·배포 가드는 [garrytan/gstack](/garrytan-gstack-agent-shipping-kit/)이 다룹니다. open-code-review는 그중 **PR 단위 코드 리뷰**에 특화된 자리에 선 도구입니다.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요?

**도구 자체는 Apache-2.0 오픈소스로 무료**입니다. 다만 네이티브 모드(`ocr review`, `ocr scan`, 스킬 `open-code-review`)는 **사용자의 LLM API 계정과 토큰 비용**이 듭니다. 별도 API 키 없이 기존 코딩 에이전트 구독·설정을 쓰고 싶다면 위임 모드(`open-code-review-delegate`, `/open-code-review:delegate-review`)를 쓰면 되지만, 이때도 호스트 에이전트의 구독·사용 한도·비용은 그대로 듭니다. 호스트 에이전트 구독이 네이티브 모드의 API 자격 증명이 되지는 않습니다.

### Q. 어떤 모델을 써야 하나요?

OpenAI(Completions·Responses)·Anthropic(Messages)·Bedrock·Gemini·OpenRouter·DeepSeek·Qwen(DashScope)·Kimi·Z.AI·xAI·Mistral·Ollama Cloud·LiteLLM과 사내 게이트웨이까지 **31개 내장 제공자**를 고를 수 있습니다. **도구 호출(native tool calls)을 지원하는 모델·엔드포인트**여야 하고(로컬 모델은 “No tool calls parsed” 오류가 날 수 있음), 코드 리뷰 품질과 토큰 단가는 벤치마크 표를 참고하세요. 프라이버시상 사내 게이트웨이나 위임 모드를 고르는 것도 방법입니다.

### Q. OpenAI·Anthropic 호환이 무슨 뜻인가요?

모델 API가 **Anthropic Messages 프로토콜** 또는 **OpenAI 호환(Chat Completions·Responses) 프로토콜**이면 그대로 붙는다는 뜻입니다. 액션에서는 `llm_use_anthropic`(true/false) 또는 `llm_protocol`(`anthropic`·`openai`·`openai-responses`)로 정하고, CLI에서는 `ocr config provider`·`ocr config model`로 설정합니다. `llm_extra_body`·`llm_reasoning_effort`로 thinking·추론 강도를 조절할 수 있습니다(Anthropic 프로토콜은 모르는 본문 필드를 거부하므로 `llm_reasoning_effort`는 OpenAI 호환 전용입니다).

### Q. 로컬 LLM으로도 돌릴 수 있나요?

가능하지만 **모델이 네이티브 도구 호출을 지원해야** 합니다. `custom_providers.<이름>`(URL·프로토콜·모델·키)이나 `litellm`(기본 `http://localhost:4000/v1`)·`ollama-cloud` 제공자를 쓰고, 느린 로컬 모델은 타임아웃을 늘리세요. 도구 호출을 흉내만 내는 모델은 “No tool calls parsed”로 실패합니다.

### Q. GitHub Actions에서 쓰려면 무엇이 필요한가요?

저장소의 `examples/github_actions/ocr-review.yml`을 `.github/workflows/ocr-review.yml`로 복사하고, Settings의 Actions Secrets에 `OCR_LLM_URL`·`OCR_LLM_AUTH_TOKEN`, Variables에 `OCR_LLM_MODEL`·`OCR_LLM_USE_ANTHROPIC`을 넣습니다. 워크플로 권한은 `contents: read`와 `pull-requests: write`입니다. 공개 저장소라면 Settings → Actions → Policies에서 `pull_request_target` 허용 여부를 확인해야 하고, 댓글로 재리뷰를 하려면 `issue_comment` 이벤트가 필요합니다. 재리뷰는 `/open-code-review` 또는 `@open-code-review`로 시작하는 댓글(멤버·오너·콜라보레이터만)로 트리거됩니다. 리뷰가 불완전하면 run 아티팩트의 `ocr-stderr.log`와 `ocr-result.json`의 `manifest.coverage`를 보세요.

### Q. 코드가 외부로 나가나요? 개인정보·비밀은?

나갑니다. `review`는 변경분과 관련 코드를, `scan`은 파일 전체를 선택한 모델 제공자로 보내며, 위임 모드는 호스트 에이전트의 모델로 보냅니다. **자동 비밀 마스킹은 없고**, `.env`·`id_rsa`·`.netrc` 같은 비밀 경로만 파일 선택에서 자동 제외됩니다. 텔레메트리(OpenTelemetry)는 기본 꺼져 있고 켜도 프롬프트·응답 본문은 보내지 않지만, 로컬 세션 JSONL에는 소스 코드가 들어갈 수 있으며 `OCR_RAW_LOGGING=1`을 켜면 요청·응답 본문이 그대로 저장됩니다. 민감 코드가 있다면 사내 게이트웨이·위임 모드·세션 보관 정책을 먼저 정하세요.

### Q. `ocr review`와 `ocr scan`은 뭐가 다른가요?

`ocr review`는 Git 변경(diff)을 대상으로 워크스페이스·브랜치 범위·단일 커밋을 리뷰합니다. `ocr scan`은 diff 없이 **파일 전체**를 리뷰해 낯선 저장소나 diff가 의미 없는 디렉터리를 감사할 때 씁니다(`--path`로 디렉터리·파일 지정). `--format`은 `text`·`json`·`sarif`를 지원합니다.

### Q. 라이선스는 무엇이고, 상업적으로 써도 되나요?

**Apache-2.0**입니다. 상업적 이용·수정·배포·사적 이용이 허용되고 특허 실시권도 함께 부여됩니다. 재배포할 때는 `LICENSE` 사본과 저작권 고지(“Copyright 2026 alibaba/open-code-review Contributors”)를 포함하고 변경 사항을 밝혀야 합니다. 상표 사용 권한은 없고 보증도 하지 않습니다. 루트 `NOTICE` 파일은 없고, 뷰어·문서 아이콘 폴더의 NOTICE 2개는 그 자산을 배포할 때 확인하세요. 법률 자문이 아니므로 상업적 재배포 전 원문 확인이 필요합니다.

### Q. 한국어 문서가 있나요?

있습니다. README 링크에 **한국어**(`docs/i18n/README.ko-KR.md`, 253줄)가 있고, 문서 사이트 24페이지도 한국어를 포함한 8개 언어로 번역돼 있습니다. CONTRIBUTING 한국어 번역도 있습니다. 리뷰 코멘트 출력 언어는 `language`(액션) 또는 `OCR_LANGUAGE`(환경변수)로 바꿀 수 있습니다.

### Q. 아쉬운 점이나 한계는 무엇인가요?

- **정밀도 24.59%**: 자체 벤치마크에서도 코멘트 4개 중 3개는 오탐일 수 있어 사람의 선별이 필요합니다.
- **리뷰당 2.5M 토큰·12분 안팎**: 모델 단가에 따라 PR당 비용이 커지고, 큰 diff에서는 오래 멈추는 이슈(#2533)가 열려 있습니다.
- **패치 버전 회귀**: v1.15.1이 v1.14.17이 잡은 버그를 놓쳤다는 이슈(#2530)처럼 하루 단위 릴리스의 부작용이 있습니다.
- **자동 비밀 마스킹 없음·외부 전송 기본 구조**: 사내 정책 확인과 게이트웨이·위임 모드 검토가 필요합니다.
- **테스트 파일은 기본 제외**: `**/*_test.go` 같은 테스트 코드는 기본 제외 목록에 있어, 리뷰하려면 `include`나 규칙으로 따로 켜야 합니다.
- **열린 PR 232개**: 기여·수정 제안의 처리 대기열이 깁니다.

## 원문 및 관련 링크

- GitHub 저장소: [alibaba/open-code-review](https://github.com/alibaba/open-code-review) · [README.md](https://github.com/alibaba/open-code-review/blob/main/README.md) · [한국어 README](https://github.com/alibaba/open-code-review/blob/main/docs/i18n/README.ko-KR.md) · [LICENSE](https://github.com/alibaba/open-code-review/blob/main/LICENSE) · [action.yml](https://github.com/alibaba/open-code-review/blob/main/action.yml) · [ROADMAP.md](https://github.com/alibaba/open-code-review/blob/main/ROADMAP.md) · [rule_docs 폴더](https://github.com/alibaba/open-code-review/tree/main/internal/config/rules/rule_docs) · [examples (CI 예시)](https://github.com/alibaba/open-code-review/tree/main/examples)
- 공식 사이트·문서: [open-codereview.ai](https://open-codereview.ai) · [문서](https://open-codereview.ai/docs) · [Quickstart](https://open-codereview.ai/docs/quickstart) · [Installation](https://open-codereview.ai/docs/installation) · [Architecture](https://open-codereview.ai/docs/architecture) · [Review Rules](https://open-codereview.ai/docs/review-rules) · [Configuration](https://open-codereview.ai/docs/configuration) · [CI/CD](https://open-codereview.ai/docs/cicd) · [Delegation Mode](https://open-codereview.ai/docs/delegate) · [Viewer](https://open-codereview.ai/docs/viewer) · [Telemetry](https://open-codereview.ai/docs/telemetry) · [FAQ](https://open-codereview.ai/docs/faq) · [AACR-Bench 리더보드](https://open-codereview.ai/benchmark)
- 패키지·배지: [npm @alibaba-group/open-code-review](https://www.npmjs.com/package/@alibaba-group/open-code-review) · [GitHub Releases](https://github.com/alibaba/open-code-review/releases) · [OpenSSF Best Practices 프로젝트 페이지](https://www.bestpractices.dev/projects/13328) · [AACR-Bench 데이터셋 (Hugging Face)](https://huggingface.co/datasets/Alibaba-Aone/aacr-bench) · [aacr-bench 저장소](https://github.com/alibaba/aacr-bench)
- 최근 이슈: [이슈 #2533 (큰 diff에서 리뷰가 오래 멈춤)](https://github.com/alibaba/open-code-review/issues/2533) · [이슈 #2530 (Evidence checkpoint 이후 조기 종료·회귀)](https://github.com/alibaba/open-code-review/issues/2530) · [이슈 #2546 (원격 MCP 클라이언트 종료 지연)](https://github.com/alibaba/open-code-review/issues/2546) · [이슈 #2544 (토큰 예산 초과 시 무예산 라운드)](https://github.com/alibaba/open-code-review/issues/2544)
- 이 블로그의 관련 글: [openhackai/OpenHack — AI 보안 스캐너·펜테스트](/openhack-ai-security-scanner-pentest/) · [NVIDIA/garak — LLM 레드티밍 스캐너](/nvidia-garak-llm-vulnerability-scanner/) · [Dynamic Immunity — AI 런타임 방어 엔진](/dynamic-immunity-ai-runtime-defense/) · [garrytan/gstack — 에이전트 코드 리뷰·배포 가드](/garrytan-gstack-agent-shipping-kit/) · [Decepticon — 자율 레드팀 에이전트](/decepticon-autonomous-red-team-agent/)
