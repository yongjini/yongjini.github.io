---
layout: post
title: "[오픈소스 추천] affaan-m/ECC — 스킬 329·에이전트 72·훅·인스팅트·메모리로 AI 코딩 하네스를 '엔지니어링 시스템'으로 바꾸는 키트 (★ 331,180 · MIT · v2.2.3)"
description: "스킬 329종·서브에이전트 72종·훅 32개·인스팅트·메모리 볼트·AgentShield까지 담은 Claude Code·Codex용 하네스 최적화 시스템 ECC. 설치법, 지원 도구, 보안·운영 주의점을 정리합니다."
date: 2026-12-29 13:42:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "ECC", "ClaudeCode", "AI에이전트", "AgentSkills", "에이전트하네스"]
image:
  path: /images/ecc-og.png
  alt: "affaan-m/ECC GitHub OpenGraph 카드 — The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and... — Contributors 617 · Issues 125 · Discussions 106 · Stars 331k · Forks 48k"
permalink: /affaan-m-ecc-agent-harness-system/
---

AI 코딩 에이전트는 코드를 꽤 잘 씁니다. 하지만 세션이 끝나면 계획은 채팅 기록 속으로 사라지고, “TDD로 해 줘”라는 당부는 모델이 잊고, 코드를 쓴 같은 컨텍스트가 그 코드를 리뷰합니다. [affaan-m/ECC](https://github.com/affaan-m/ECC)는 이 ‘일하는 방식’ 자체 — 계획, 테스트 우선 구현, 리뷰, 검증, 기억, 학습 — 을 저장소 하나로 묶어 에이전트 하네스에 설치하게 해 주는 시스템입니다.

저장소 한 줄 소개는 **“The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond.”** — 스킬·인스팅트·메모리·보안·리서치 우선 개발로 Claude Code, Codex, Opencode, Cursor 등 여러 하네스의 성능을 최적화하는 시스템이라는 뜻입니다. 2026년 1월 18일에 저장소가 열린 뒤 이 글을 쓰는 **2026-12-29 13:45 KST** 기준 별 **331,180**개 · 포크 **48,205**개, **MIT** 라이선스, 주 언어는 **JavaScript**입니다. 최신 릴리스는 2026년 10월 1일(UTC) 공개된 **`v2.2.3`**입니다.

> **이미지 안내**: 맨 위 대표 이미지는 저장소의 GitHub OpenGraph 카드(`1200×600`)를 Chirpy 대표 박스 비율(40:21)에 맞춰 위아래에 흰 여백 15px씩을 넣어 `1200×630`으로 만든 것입니다. 카드에는 `affaan-m/ECC`, 저장소 설명 첫 줄(“The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and…”), 작성자 아바타, 그리고 `617 Contributors · 125 Issues · 106 Discussions · 331k Stars · 48k Forks`가 찍혀 있습니다. 숫자는 스냅샷이라 아래 표의 API 실측(★ 331,180 · 포크 48,205 · 열린 이슈 125 + 열린 PR 183 · Discussions 106 · 기여자 이름 있는 계정 411개)과 Contributors만 다르며, 그 차이는 아래 ‘숫자 이야기’에서 풀어 두었습니다.

## 3줄 핵심 요약

- **에이전트 하네스용 ‘엔지니어링 시스템’ 한 묶음**: `plan -> test -> implement -> review -> verify -> remember -> improve` 흐름을 **에이전트 72종 · 스킬 329종 · 명령 셰임 99개 · 규칙 팩 22종 · 훅 32개(8개 이벤트) · 인스팅트 · 메모리 볼트**로 구현했습니다. ★ **331,180** · 포크 **48,205** · 열린 이슈 **125** + 열린 PR **183**(`open_issues_count` 308) · **MIT** · 최신 **`v2.2.3`**(2026-10-02 08:00 KST) · JavaScript 76.2% + Python 11.0% + Rust 10.2%.
- **Claude Code가 1순위, Codex·Qoder는 네이티브, 나머지는 어댑터**: `npx ecc-universal@2.2.3 setup`(또는 `/plugin marketplace add https://github.com/affaan-m/ECC` → `/plugin install ecc@ecc`)로 설치합니다. Node.js 18+·Git·Claude Code 2.1+가 필요합니다. 여러 하네스는 `npx ecc-universal@2.2.3 install --guided`, Codex는 `codex plugin marketplace add affaan-m/ECC` → `codex plugin add ecc@ecc`입니다. **한 하네스에는 한 설치 경로만** 쓰라는 것이 공식 규칙입니다.
- **강력한 만큼 설정이 곧 실행 권한입니다**: 훅 32개는 내 셸에서 돌고, 스킬 329종은 컨텍스트를 차지하며, 프롬프트 인젝션·악성 스킬·과한 MCP 권한을 겨냥한 **AgentShield**(정적 규칙 102개)와 **GateGuard**(첫 편집 전 사실 강요 게이트)가 함께 들어 있습니다. `v2.2.3` 태그 이후 `main`이 **2,982커밋** 앞서 있어 버전 고정과 릴리스 노트 확인이 필요합니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [affaan-m/ECC](https://github.com/affaan-m/ECC) — **2026-01-18 09:51 KST** 생성(이전 이름 `affaan-m/everything-claude-code`, 지금 주소는 리다이렉트) · 기본 브랜치 `main` · 저장소 크기 **69,247 KB**(약 67.6 MB) · 파일 **5,270개**(재귀 트리 기준) · GitHub 주제 8개(`ai-agents`, `anthropic`, `claude`, `claude-code`, `developer-tools`, `llm`, `mcp`, `productivity`) · 공식 사이트 [ecc.tools](https://ecc.tools) · Discussions 켜짐(글 106개) |
| 별 · 포크 · 이슈 | ★ **331,180** · 포크 **48,205** · 구독자 **1,608** · `open_issues_count` **308** = **열린 이슈 125 + 열린 PR 183** · 이슈 누적 1,052개 · PR 누적 3,207개 · 기여자 REST API: 이름 있는 계정 **411개**, 익명 이메일 항목 포함 **629개** — 2026-12-29 13:45 KST GitHub API 조회 기준 |
| 릴리스 · 커밋 | 최신 **`v2.2.3`**(2026-10-02 08:00 KST) · `v2.2.2`(2026-10-01 04:04 KST) · `v2.2.1`(2026-09-09 02:52 KST) · `v2.2.0`(2026-08-29 04:55 KST) · `v2.1.0`(2026-07-28 03:10 KST) · `v2.0.0`(2026-06-10 10:49 KST) · 릴리스 19개·태그 20개 · `main` 누적 커밋 **6,024개** · 최신 커밋 `b5aa19e`(2026-12-29 09:17 KST, 훅 비밀 키 탐지 수정 되돌리기) · **`main`은 `v2.2.3` 태그보다 2,982커밋 앞서 있음** · `VERSION` 2.2.3 |
| 언어 · 라이선스 | **JavaScript 14,872,446 B(76.2%)** · Python 2,155,517 B(11.0%) · Rust 1,996,550 B(10.2%) · Shell 294,372 B(1.5%) · TypeScript 141,977 B(0.7%) · PLpgSQL 16,131 B · Lua 8,536 B · Swift 8,371 B … · **MIT** |
| 요구 사양 | **Node.js 18+** · Claude Code 플러그인 설치에는 **Git**과 **Claude Code 2.1+** · npm 패키지 `ecc-universal@2.2.3`(지난주 npm 다운로드 19,104회, 12/21~12/27) · OS: Windows·macOS·Linux 코어 지원(선택 기능은 Bash·Python 필요) · 모델 비용은 쓰는 코딩 에이전트 요금제에 따름 |
| 구성 | **에이전트 72종** · **스킬 329종** · **명령 셰임 99개** · 규칙 `common` + 언어·프레임워크 팩 21종 · 훅 **8개 이벤트·32개 훅 명령** · 인스팅트(continuous-learning-v2) · Memory Vault · **AgentShield** · **GateGuard** · Plan Canvas·UI Canvas · Rust `ecc2/`(2.0 알파) |
| 지원 도구 | Claude Code(1순위) · Codex(네이티브 플러그인) · Qoder(네이티브) · Devin(실험) · Cursor·OpenCode·Gemini CLI·Zed·Antigravity·Qwen·Hermes·OpenClaw·Kimi Code·Mistral Vibe·Continue·AtomCode·CodeBuddy·JoyCode·GitHub Copilot(어댑터) · README에 18개 언어 번역(한국어 `docs/ko-KR/README.md` 포함) |
| 만든 곳 | **Affaan Mustafa**(`affaan-m`, X `@affaanmustafa`, NYC) — Jump Trading Compute Trading Lead, Itô Markets의 The Agentic Desk 창업·인수, Anthropic x Forum Ventures 해커톤(2025-09) 수상 · 단일 유지보수자 중심(상위 기여자 `affaan-m` 1,780커밋, `haelyra` 1,344커밋) |

> **숫자 이야기**: 공식 OpenGraph 카드에는 **Contributors 617 · Issues 125 · Discussions 106 · Stars 331k · Forks 48k**가 찍혀 있습니다. 2026-12-29 13:45 KST API 실측과 맞는 값은 **Issues 125**(열린 이슈 정확히 일치) · **Discussions 106**(정확히 일치) · **Stars 331k**(331,180) · **Forks 48k**(48,205)입니다. **Contributors**만 다릅니다. 617은 REST 기여자 API의 이름 있는 계정 **411개**와 익명 이메일 항목까지 포함한 **629개** 사이의 값으로, 카드가 만들어질 당시의 집계로 보입니다. API의 `open_issues_count` **308**은 이슈와 PR의 합이므로 **열린 이슈 125건 + 열린 PR 183건**으로 나눠 셌습니다. 숫자는 모두 조회 시점의 스냅샷입니다.

## 프로젝트 소개: 매 프롬프트에서 다시 만들던 ‘일하는 방식’을 저장소 하나로

### 이름과 배경 — everything-claude-code에서 ECC로

- 저장소는 2026-01-18에 `affaan-m/everything-claude-code`로 열렸고, 지금은 `affaan-m/ECC`로 이름이 바뀌었습니다(옛 주소는 새 주소로 리다이렉트). `v2.2.3` 릴리스 노트는 “The project is called ECC everywhere it ships”라며 이름을 ECC로 통일했다고 적습니다.
- 공개 식별자 세 개는 일부러 다릅니다: GitHub 저장소 **`affaan-m/ECC`**, Claude 플러그인 **`ecc@ecc`**, npm 패키지 **`ecc-universal`**. README는 플러그인 ID가 짧아야 엄격한 Desktop·API 검증기를 통과한다고 설명합니다.
- 만든 사람은 **Affaan Mustafa**(`affaan-m`)입니다. README Background: “I've been using Claude Code since the experimental rollout. Won the Anthropic x Forum Ventures hackathon in Sep 2025 with @DRodriguezFX, built zenith.chat entirely with agentic workflows.” GitHub 프로필은 Jump Trading Compute Trading Lead, 이전에 Itô Markets의 The Agentic Desk 창업·인수(acq.), NYC라고 적고 있습니다.
- 릴리스 흐름: `v1.0.0`(2026-01-22 21:17 KST) → `v1.6.0`(Codex 에디션 + GitHub App, 02-24) → `v1.8.0`(03-05) → `v1.9.0`(선택 설치·ECC Tools Pro, 03-21) → `v1.10.0`(04-05) → **`v2.0.0`**(2026-06-10 10:49 KST, “The Agent Harness Operating System”) → `v2.1.0`(07-28, Plan Canvas·Kimi·셀프호스팅) → `v2.2.0`(08-29, 가이드 설치·Antigravity 2.0) → `v2.2.1`(09-09) → `v2.2.2`(10-01) → **`v2.2.3`**(10-02). 릴리스 19개·태그 20개, 약 11.5개월 만에 별 331k입니다.

### 여섯 단계와 한 문장

README는 ECC를 이렇게 요약합니다. **“Your agent can write code, but ECC gives it a coordinated engineering system and toolbox: it plans before it builds, verifies changes with tests, reviews its own work from a fresh context, remembers what matters, and turns repeated wins into reusable skills and workflows.”**

```text
plan -> test -> implement -> review -> verify -> remember -> improve
```

“Instead of rebuilding that process in every prompt, you install it once and make it part of how your agent works.” 그리고 문장 하나가 철학을 대신합니다. **“Optimize the context window. Persist everything else.”**

| 시스템 없이 | ECC와 함께 |
| :--- | :--- |
| 계획은 채팅 기록으로 사라진다 | 계획이 구현 전에 편집 가능한 산출물이 된다 |
| “TDD로 해 줘”는 모델이 잊을 수 있는 지시다 | `tdd-workflow`가 RED·GREEN·REFACTOR의 증거를 기록하게 안내한다 |
| 같은 컨텍스트가 코드를 쓰고 리뷰한다 | `/ecc:review-pr`가 전용 리뷰어로 별도 PR 리뷰를 한다 |
| 기억은 거대한 트랜스크립트를 저장하는 것 | 세션이 요약·인스팅트·재사용 스킬로 증류된다 |
| 품질 점검은 당부에 달려 있다 | 훅이 프롬프트 밖에서 결정론적 검사를 강제한다 |
| 에이전트 설정은 기본적으로 신뢰된다 | AgentShield가 하네스 자체를 공격 표면으로 스캔한다 |

README의 표현대로 결과물은 코드만이 아닙니다. “It's a trail of evidence: the plan, the failing test, the passing test, the review findings, and the final verification.”

### 무엇이 들어 있나 — 구성 부품

| 부품 | 규모 | 내용 |
| :--- | :--- | :--- |
| **에이전트** | 72종 | `planner`, `architect`, `tdd-guide`, `code-reviewer`, `security-reviewer`, `build-error-resolver`, `e2e-runner`(Playwright), `refactor-cleaner`, `doc-updater`, `docs-lookup`, `database-reviewer`, `mle-reviewer`, `loop-operator`, `harness-optimizer`, `chief-of-staff`, 그리고 `go-`·`python-`·`rust-`·`typescript-`·`java-`·`kotlin-`·`ruby-`·`cpp-`·`csharp-`·`swift-`·`php-`·`dart-`·`vue-`·`react-`·`django-`·`fastapi-`·`flutter-`·`gdscript-`·`healthcare-`·`bengali-` 리뷰어와 빌드 리졸버 |
| **스킬** | 329종 | `tdd-workflow`, `security-review`, `security-scan`, `search-first`, `coding-standards`, `verification-loop`, `eval-harness`, `strategic-compact`, `continuous-learning-v2`, `gateguard`, `unified-memory`, `plan-canvas`, `ui-canvas`, `deep-research`, `browser-qa`, `docker-patterns`, `database-migrations`, `api-design`, `deployment-patterns`, `autonomous-loops`, `godot-patterns`, `rust-patterns`·`golang-patterns`·`python-patterns`·`django-*`·`laravel-*`·`springboot-*`·`rails-*`·`quarkus-*` 등 |
| **명령** | 99개 | `/ecc:plan`, `/code-review`, `/ecc:review-pr`, `/ecc:issue-review`, `/build-fix`, `/refactor-clean`, `/context-budget`, `/save-session`, `/resume-session`, `/security-scan`, `/instinct-status`, `/evolve`, `/skill-create`, `/test-coverage`, `/update-docs` … 은퇴한 짧은 이름(`/tdd`, `/eval`)은 `legacy-command-shims/`에 보관 |
| **규칙** | 22팩 | 항상 로드되는 기준. `common`(10개 문서) + `typescript`, `python`, `golang`, `rust`, `swift`, `php`, `arkts`, `kotlin`, `java`, `csharp`, `cpp`, `ruby`, `perl`, `fsharp`, `dart`, `angular`, `react`, `react-native`, `vue`, `nuxt`, `web` 21개 언어·프레임워크 팩 |
| **훅** | 8개 이벤트 · 32개 명령 | `PreToolUse` 11 · `UserPromptSubmit` 2 · `PreCompact` 1 · `SessionStart` 3 · `PostToolUse` 2 · `PostToolUseFailure` 3 · `Stop` 8 · `SessionEnd` 2. `gateguard-fact-force`, `block-destructive-ops`, `governance-capture`, `config-protection`, `hookify-runtime`, `mcp-health-check`, `context-gate`, `suggest-compact`, `observe-runner`, `pre-compact`, `session-start-bootstrap`, `plan-canvas-sessions`, `capsule-recorder`, `posttooluse-dispatcher`, `skill-run-tracker`, `plan-canvas-pending`, `stop-format-typecheck`, `check-console-log`, `session-end`, `evaluate-session`, `cost-tracker`, `desktop-notify`, `session-end-marker`, `doc-file-warning`, `pre-bash-dispatcher` |
| **인스팅트** | continuous-learning-v2 | 세션에서 신뢰도 점수가 붙은 패턴을 뽑아 두고 관련될 때만 불러옵니다. `/instinct-status`, `/instinct-import`, `/instinct-export`, `/evolve`(인스팅트를 묶어 스킬로) |
| **메모리 볼트** | `ecc memory` | 하네스 사이에서 견디는 `ecc.memory.v1` 마크다운 문서. 프로젝트·팀은 `.ecc/memory/`, 사용자는 `~/.ecc/memory/`. 선택적 MCP `ecc-memory-mcp` |
| **보안 도구** | AgentShield · GateGuard | AgentShield는 에이전트 설정을 스캔하는 별도 npm 패키지 `ecc-agentshield`(1.6.0). GateGuard는 첫 편집 전에 사실을 요구하는 PreToolUse 훅 |
| **캔버스** | Plan Canvas · UI Canvas | 브라우저에서 에이전트의 계획(Plan Canvas, v2.1.0)과 UI 목업(UI Canvas, `main` Unreleased)을 눌러 지적하고 고칩니다. 루프백 서버를 공유합니다 |
| **컨텍스트** | 3종 | `contexts/dev.md`·`review.md`·`research.md` 동적 시스템 프롬프트 |

표면마다 컨텍스트를 쓰는 방식이 다릅니다. README의 설명을 그대로 옮기면 이렇습니다.

| 개념 | 하는 일 | 컨텍스트 동작 |
| :--- | :--- | :--- |
| 스킬 | TDD·보안 리뷰·딥 리서치 같은 재사용 워크플로 | 작업이 필요로 할 때 로드 |
| 에이전트 | 자체 컨텍스트와 툴 권한을 가진 위임 워커 | 계획·구현·리뷰를 격리 |
| 규칙 | 오래 남는 프로젝트·언어 표준 | 항상 로드 — 그래서 골라서 설치 |
| 훅 | 하네스 이벤트에 반응하는 스크립트 | 모델 컨텍스트 밖에서 실행 |
| 인스팅트 | 실제 세션에서 배운 신뢰도 점수 패턴 | 관련될 때 회상 |

### v2.2 라인이 바꾼 것 (2026-08 ~ 10)

- **2.2.0 (2026-08-29 04:55 KST) — 하나의 가이드 설치 경로**: `npx ecc-universal@2.2.0 install --guided`가 Claude Code·Codex·Kimi 선택을 받아 모든 항목을 먼저 점검(preflight)하고 한 번의 확인으로 적용합니다. Antigravity 2.0 네이티브 설치, 실험적 Nasiko CLI 브리지가 들어왔고, 기본 MCP 커넥터를 `chrome-devtools` 하나로 줄였습니다(이전 기본 6종 `github`·`context7`·`exa`·`memory`·`playwright`·`sequential-thinking`은 2026년 6월 감사 뒤 은퇴, `mcp-configs/mcp-servers.json`에서 옵트인). 릴리스 파이프라인은 정확히 같은 npm 아카이브를 Linux·macOS·Windows에서 수명주기 테스트한 뒤 `latest`를 옮깁니다.
- **2.2.1 (2026-09-09 02:52 KST) — 버그·보안 패치**: GateGuard와 거버넌스 캡처가 PowerShell 파괴적 명령(네이티브 PowerShell 툴 경로 포함)을 인식, 상대 경로 GateGuard 예외 글롭이 프로젝트 루트를 벗어나지 못하게, 설치가 추적되지 않는 사용자 소유 파일과 충돌하면 거부 등.
- **2.2.2 (2026-10-01 04:04 KST) — `pi/core` 프로필**: 훅·확장·런타임 다운로드·네트워크 의존성 없이 **스킬 123종 + 프롬프트 명령 24개**만 담은 Pi 네이티브 프로필(`ecc-pi-core`). 빌드가 안전 위반(허용 목록 밖 URL 호스트, 파이프-투-셸, 시크릿, 절대 홈 경로, 심볼릭 링크 등)에서 실패합니다. 더불어 패키징·메모리·훅·Windows 호환성 수정.
- **2.2.3 (2026-10-02 08:00 KST) — 이름과 릴리스 신뢰성**: `pi/core`가 프로젝트를 ECC로만 부르게 정리, `npm publish` 뒤 레지스트리를 최대 5분 폴링하고 배포 산출물을 검증.

### v2.2.3 이후의 `main` — 2,982커밋, 아직 릴리스 전

- `compare` API 기준 `v2.2.3...main`은 **ahead_by 2,982 · behind_by 0**입니다. `main`의 `VERSION`은 2.2.3 그대로이고, 2026-10-02 이후 새 릴리스는 없습니다.
- `CHANGELOG.md`의 Unreleased 구간은 짧게 정리돼 있습니다(37줄, 26개 항목). 대표 항목은 **UI Canvas**(`/ui-canvas`, `ecc-ui-canvas`, `skills/ui-canvas`)입니다. 에이전트가 만든 자기완결 HTML 목업을 브라우저에서 선택·드래그·리사이즈·텍스트 편집하고, 데스크톱·모바일(393×852, 기기 프레임)·임의 크기로 전환하며, 인터랙션 모드로 만져 보고, 애니메이션을 정지하고, 선택 요소에 대해 에이전트와 대화합니다. 저장하면 편집 DOM(`<name>.edited.html`)과 편집 로그(`<name>.edits.json`)를 내보내 에이전트가 실제로 구현합니다. Plan Canvas의 루프백 서버·상태·Stop/SessionStart 훅을 공유합니다.
- 그 밖에 GateGuard의 첫 만남 거부 질문을 파일 종류(지시·테스트·산문·설정·코드)와 변경 내용에 맞게 조정, 이미 한 검색으로 조사한 사실은 크레딧, 주석·공백만 바꾸는 편집은 통과, 민감 경로(`.env*`, 키·인증서, `credentials*`, `secrets.*`, 인증·보안·결제·마이그레이션 경로, `.github/workflows/`)와 하드링크 파일은 예외 없이 게이트. 최근 커밋은 GateGuard·훅·Windows·OpenCode 수정이 대부분이고, `ecc mcp-inventory` CLI 노출(#4486), 12-28에 들어온 훅 비밀 키 탐지 수정(#4446)이 12-29에 되돌려지기도 했습니다(#4604, `b5aa19e`).
- **`ecc2/`는 별개의 Rust 알파**입니다. “current Rust-based ECC 2.0 control-plane scaffold”로 터미널 UI 대시보드, SQLite 세션 저장소, 세션 start/stop/resume, 백그라운드 데몬, 관측·위험 점수 기본 요소, 워크트리 인식 세션 스캐폴딩을 갖췄습니다. README 스스로 “real code, alpha quality, not yet a public GA release”라고 말합니다.

### AgentShield와 GateGuard — 설정을 겨냥하는 보안 장치

- **AgentShield**: “Built at the Claude Code Hackathon (Cerebral Valley x Anthropic, Feb 2026). 1282 tests, 98% coverage, 102 static analysis rules.” `CLAUDE.md`, `settings.json`, MCP 설정, 훅, 에이전트 정의, 스킬을 5개 범주 — 시크릿 탐지(14 패턴), 권한 감사, 훅 인젝션 분석, MCP 서버 위험 프로파일링, 에이전트 설정 검토 — 로 스캔합니다. `--opus`는 Opus 4.6 에이전트 3개를 레드팀·블루팀·감사자 파이프라인으로 돌립니다. 출력은 터미널(A~F 등급), JSON(CI), Markdown, HTML이고 치명적 발견 시 종료 코드 2입니다. npm `ecc-agentshield` 1.6.0은 지난주(12/21~12/27) 14,501회 내려받혔습니다.
- **GateGuard**: “LLM self-evaluation doesn't work” — “이 규칙을 어겼나요?”라고 물으면 늘 “아니요”라는 답이 온다는 관찰에서 출발해, **첫 Edit/Write/Bash를 거부하고 → 어떤 사실(임포터, 데이터 스키마, 사용자 지시 원문)을 모아야 하는지 말해 주고 → 제시하면 허용**하는 3단계 PreToolUse 게이트입니다. 스킬 문서(`skills/gateguard/SKILL.md`)의 자체 A/B 테스트 표(같은 에이전트, 같은 과제)는 게이트 쪽 평균 9.0 대 6.75(+2.25)입니다.
- **거버넌스**: `governance-capture` 훅, `block-destructive-ops`, `config-protection`, `mcp-health-check`, CI의 공급망 IOC 스캐너. 취약점 신고는 GitHub 비공개 신고 또는 `affaan@ecc.tools`이며, `SECURITY.md`는 응답 목표를 인지 48시간, 초기 평가 7일, 중요 이슈 수정 목표 14일로 적어 두었습니다. 2026-12-29 기준 공개된 GitHub 보안 권고(security advisories)는 0건입니다.

## 어디에 쓰면 좋을까? (주요 활용처)

### 1. 기능 하나를 ‘증거’와 함께 끝내기

`/ecc:plan "describe the feature"` → 기능 브랜치 → `tdd-workflow` 스킬. README의 흐름은 이렇습니다.

```text
/ecc:plan "Add usage-based billing alerts"
  -> confirm or edit the plan
  -> activate tdd-workflow
  -> capture RED evidence before implementation
  -> implement until GREEN
  -> review from fresh context
  -> fix findings with regression tests
  -> verify build, lint, types, and tests
```

`tdd-workflow`는 구현 전에 “테스트가 기대한 이유로 실패하는지, 또는 테스트가 아직 없는 기능을 참조해 컴파일이 실패하는지”로 RED를 확인하게 하고, 규칙(`rules/common/testing.md`)은 80% 이상 커버리지를 요구합니다.

### 2. PR 리뷰·이슈 트리아지를 다른 시선으로

- `/ecc:review-pr`: 전용 리뷰 에이전트들이 PR을 봅니다. 코드를 쓴 같은 컨텍스트가 리뷰하지 않게 분리합니다.
- `/code-review`: 세션 안 체크리스트 리뷰.
- `/ecc:issue-review <number>`(수동 설치는 `/issue-review`): 이슈를 코드와 대조해 검증하고, 중복·심각도를 정리해 답글 초안을 씁니다.
- `/build-fix`(build-error-resolver), `/refactor-clean`(refactor-cleaner), `/test-coverage`, `/update-docs`(doc-updater).

### 3. 보안 점검을 ‘코드’에서 ‘에이전트 설정’까지

`/security-scan`은 `security-reviewer` 에이전트의 OWASP Top 10 점검과 AgentShield 스캔으로 이어집니다. `security-review` 스킬, `security-bounty-hunter`, `agent-security-hardening`, `mcp-dependency-review`, `llm-trading-agent-security` 같은 보안 스킬도 기본 카탈로그에 있습니다. 보안 가이드(`the-security-guide.md`)는 프롬프트 인젝션·훅·MCP·메모리·샌드박싱을 한 글로 정리합니다. 같은 주제의 다른 글: [NVIDIA/garak](/nvidia-garak-llm-vulnerability-scanner/), [openhackai/OpenHack](/openhack-ai-security-scanner-pentest/), [BitterSecurity/Decepticon](/decepticon-autonomous-red-team-agent/).

### 4. 언어별 리뷰어와 빌드 리졸버

에이전트 72종에는 `go-reviewer`·`go-build-resolver`, `python-reviewer`, `rust-reviewer`·`rust-build-resolver`, `typescript-reviewer`, `java-reviewer`·`java-build-resolver`, `kotlin-reviewer`·`kotlin-build-resolver`, `ruby-reviewer`, `cpp-reviewer`·`cpp-build-resolver`, `fsharp-reviewer`, `database-reviewer`, `mle-reviewer`, `harmonyos-app-resolver`가 있습니다. 스킬도 `golang-patterns`·`golang-testing`, `rust-patterns`·`rust-testing`, `python-patterns`·`python-testing`, `cpp-coding-standards`·`cpp-testing`, `swift-*`, `django-*`, `laravel-*`, `springboot-*`, `quarkus-*`, `rails-*`, `postgres-patterns`, `clickhouse-io` 등으로 나뉘어 있습니다.

### 5. 세션을 넘어 기억하고 진화하기

- `/save-session`, `/resume-session`: 긴 세션의 상태를 저장·재개.
- 인스팅트: 세션에서 패턴을 뽑아 신뢰도와 함께 보관하고, SessionStart에서 상위 몇 개(기본 6개, 신뢰도 0.7 이상)만 컨텍스트에 주입합니다. `/evolve`는 관련 인스팅트를 묶어 스킬로 승격합니다.
- Memory Vault: `.ecc/memory/`(프로젝트·팀)와 `~/.ecc/memory/`(사용자)에 `ecc.memory.v1` 마크다운으로 메모와 핸드오프를 남기고, 다른 하네스에서 검색·읽기 합니다.

### 6. 여러 코딩 에이전트를 같이 쓸 때

Claude Code 플러그인 + Codex 네이티브 플러그인 + Kimi 관리는 함께 쓸 수 있습니다(같은 하네스에 두 방법을 겹치지만 않으면). `AGENTS.md`가 루트의 공통 지침 파일이고, Memory Vault는 “hermes → codex” 같은 하네스 간 핸드오프를 위해 만들어졌습니다. [bytedance/deer-flow](/bytedance-deer-flow-superagent-harness/)처럼 따로 노는 멀티 에이전트 플랫폼이 아니라, 이미 쓰는 코딩 에이전트의 ‘설정·절차’를 바꾸는 쪽입니다.

### 7. 컨텍스트·토큰 예산 관리

`/context-budget`으로 컨텍스트 지출을 보고, `strategic-compact`가 연구·마일스톤 같은 논리적 경계에서 `/compact`를 제안합니다. `context-gate`는 컨텍스트 90%에서 체크포인트·재시작을 제안하는 옵트인 게이트(`ECC_CONTEXT_GATE_MODE=enforce`, 기본은 권고)이고, SessionStart 주입량·인스팅트 수·세션 보관 일수를 환경 변수로 조입니다. README의 ‘Token Optimization’ 표는 기본 `opus` 대신 `sonnet`(약 60% 비용 절감, 코딩 작업 80% 이상 처리), `CLAUDE_CODE_EFFORT_LEVEL=medium`, `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE=50`, 서브에이전트 `haiku`를 권합니다.

### 8. 팀 표준·예시 설정을 그대로 가져가기

`examples/`에는 SaaS(Next.js + Supabase + Stripe), Go 마이크로서비스(gRPC + PostgreSQL), Django REST API, Laravel API, Rust API(Axum + SQLx), Rails, HarmonyOS용 `CLAUDE.md` 예시가 있습니다. `rules/common`의 코딩 스타일·Git 워크플로·테스트·성능·보안 문서를 사내 표준 초안으로 쓰고, 필요한 언어 팩만 골라 프로젝트 `.claude/rules/ecc/`에 넣을 수 있습니다.

## 어떻게 쓰는지 (설치부터 적용까지)

### ① 사전 준비

- **Node.js 18 이상** — `ecc-universal` 패키지 공통 요구 사항. Claude Code 플러그인 설치는 **Git**과 **Claude Code 2.1 이상**이 `PATH`에 있어야 합니다.
- 버전 확인:

```bash
node --version
git --version
claude --version
```

- Windows PowerShell은 `npx`가 `npx.ps1`로 잡혀 스크립트 실행이 막힐 수 있어 **`npx.cmd`**를 씁니다. npm 레지스트리 확인도 `npm.cmd view ecc-universal version`으로 합니다.
- 2026-12-29 기준 npm `ecc-universal`의 `latest`·`staged`는 모두 **2.2.3**입니다(2026-10-02 10:56 KST 게시, 버전 13개).

### ② 가장 빠른 길 — Claude Code 가이드 설치

```bash
npx ecc-universal@2.2.3 setup
```

- 마법사는 공식 마켓플레이스와 모든 네이티브 Claude 설치 범위를 먼저 조사한 뒤, 고른 범위(user·project·local)로 `ecc@ecc`를 설치·업데이트·이동합니다. 일반 개인 설정이면 **Global user** + **Standard** 훅.
- 새 Claude Code 세션에서 `/plugin list`로 `ecc@ecc`가 켜졌는지 확인합니다. 이 경로는 저장소를 클론하지 않습니다.
- 업데이트·범위 변경·훅 프로필 변경도 같은 명령을 다시 실행합니다.
- 패키지 러너별 같은 명령:

| 러너 | 명령 |
| :--- | :--- |
| npm/npx | `npx ecc-universal@2.2.3 setup` |
| pnpm | `pnpm dlx ecc-universal@2.2.3 setup` |
| Yarn 2+ | `yarn dlx ecc-universal@2.2.3 setup` |
| Bun | `bunx ecc-universal@2.2.3 setup` |

- README 경고: “A version pin is not a security audit or an integrity check.” 실행 전에 릴리스 소스를 보고, 릴리스되지 않은 변경이 필요하면 검토한 체크아웃에서 돌리라고 안내합니다.

### ③ Claude Code 네이티브 플러그인 경로

```text
/plugin marketplace add https://github.com/affaan-m/ECC
/plugin install ecc@ecc
```

- 한 번만: 플러그인 설치는 스킬·에이전트·명령·플러그인 관리 훅을 넣습니다. 그 뒤에 `./install.sh --profile full`을 겹쳐 돌리지 마세요.
- **규칙은 플러그인으로 배포되지 않습니다.** 원하는 팩만 직접 복사합니다(전체 디렉터리를 복사해야 상대 참조가 유지됩니다).

```bash
git clone https://github.com/affaan-m/ECC.git
cd ECC
mkdir -p ~/.claude/rules/ecc
cp -R rules/common ~/.claude/rules/ecc/
cp -R rules/typescript ~/.claude/rules/ecc/
```

- `settings.json`에 선언적으로 넣으려면 `extraKnownMarketplaces.ecc.source`에 `github` 저장소 `affaan-m/ECC`를, `enabledPlugins`에 `"ecc@ecc": true`를 추가하면 위 두 명령과 같아집니다.
- 플러그인 설치 뒤 `/ecc:configure-ecc`로 다시 설정할 수 있습니다(플러그인이 이미 설치돼 있을 때만).

### ④ 여러 하네스를 한 번에 — 멀티 하네스 마법사

```bash
npx ecc-universal@2.2.3 install --guided
```

| 하네스 | 가이드 설치가 하는 일 |
| :--- | :--- |
| Claude Code | `ecc@ecc` 네이티브 플러그인 + `user`·`project`·`local` 중 하나의 범위 + ECC 훅 프로필 |
| Codex | Codex 네이티브 마켓플레이스·플러그인 수명주기(훅 검토·신뢰는 Codex 소유) |
| Kimi Code | `./.kimi-code` 아래 관리 파일만. 훅·모델·인증은 설정하지 않음 |

자동화에서는 선택을 명시합니다.

```bash
npx ecc-universal@2.2.3 install --guided \
  --harness claude --harness codex --harness kimi \
  --claude-scope local --claude-hooks standard \
  --profile core --yes
```

쓰기 전에 확인만 하려면 `--dry-run`을 붙입니다. `install --profile minimal --target claude`는 훅 런타임을 빼는 저컨텍스트 경로이고, `consult "security reviews" --target claude`는 내 작업에 맞는 부품과 설치 미리보기를 찾아 줍니다.

### ⑤ Codex 네이티브 플러그인

```bash
codex plugin marketplace add affaan-m/ECC
codex plugin add ecc@ecc
codex plugin list --json
node scripts/codex/check-plugin-cache.js
```

- 두 `add` 명령은 멱등이고, 새로고침은 `codex plugin marketplace upgrade ecc` → `codex plugin add ecc@ecc`.
- Codex는 `CODEX_HOME`당 하나의 활성 플러그인 상태만 두고 Claude의 세 범위를 제공하지 않습니다. 네이티브 훅은 명시적 신뢰 결정이 필요합니다.
- 옛 `scripts/sync-ecc-to-codex.sh` 경로는 호환용이고 새 설치에는 필요 없습니다.

### ⑥ 그 밖의 하네스(요약)

| 하네스 | 설치 |
| :--- | :--- |
| Cursor | `./install.sh --profile minimal --target cursor` → 프로젝트 `.cursor/` |
| OpenCode | `npm install && npm run build:opencode && ./install.sh --profile full --target opencode --enable-hooks` |
| Gemini CLI | `./install.sh --profile minimal --target gemini` → `.gemini/` |
| Zed | `./install.sh --profile minimal --target zed` → `.zed/` |
| Antigravity(전역 플러그인) | `./install.sh --target antigravity-home --profile core --enable-hooks` |
| Antigravity(프로젝트 로컬) | `./install.sh --target antigravity --profile minimal` → `.agents/` |
| Qwen CLI | `./install.sh --profile minimal --target qwen` |
| Hermes | `./install.sh --profile minimal --target hermes` |
| OpenClaw | `./install.sh --profile minimal --target openclaw` |
| Kimi Code CLI | `./install.sh --profile minimal --target kimi` → `.kimi-code/` |
| Mistral Vibe | `./install.sh --target mistral-vibe --skills tdd-workflow` |
| Continue CLI | `./install.sh --target continue --skills tdd-workflow` |
| AtomCode | `./install.sh --target atomcode --skills accessibility` → `~/.atomcode/` |
| CodeBuddy / JoyCode | `./install.sh --profile minimal --target codebuddy` / `--target joycode` |
| GitHub Copilot | `./install.sh --profile full --target copilot` → `.github/skills/`·`.github/agents/` |
| Qoder | `qoder plugins validate . --strict` → `qoder plugins install .` (IDE는 저장소 루트 ZIP 업로드) |
| Devin | `devin plugins install affaan-m/ECC#plugins/devin` |

- 먼저 `git clone https://github.com/affaan-m/ECC.git`으로 체크아웃한 뒤 실행합니다.
- 어댑터가 없는 하네스는 [수동 적응 가이드](https://github.com/affaan-m/ECC/blob/main/docs/MANUAL-ADAPTATION-GUIDE.md)에 따라 작은 스킬 묶음과 워크플로 지침만 옮깁니다.

### ⑦ 설치 직후 첫 명령 — 무엇을 할 때 어디서 시작하나

| 하는 일 | 시작점 |
| :--- | :--- |
| 기능 만들기 | `/ecc:plan "기능 설명"` → 브랜치 → `tdd-workflow` 스킬 |
| 버그 고치기 | 실패하는 테스트로 재현 → `tdd-workflow` |
| 새 코드 리뷰 | `/code-review`(세션 내 체크리스트) |
| PR 리뷰 | `/ecc:review-pr`(전용 에이전트) |
| GitHub 이슈 정리 | `/ecc:issue-review <number>` |
| 빌드 고치기 | `/build-fix` |
| 죽은 코드 정리 | `/refactor-clean` |
| 컨텍스트 압박 확인 | `/context-budget` |
| 긴 세션 마무리 | `/save-session` 또는 `/learn-eval` |
| 다시 이어 하기 | `/resume-session` |
| 에이전트 설정 감사 | `/security-scan` 또는 `agentshield scan --path .` |

- 플러그인 설치는 `/ecc:plan` 같은 네임스페이스 형식, 수동 설치는 `/plan` 같은 짧은 호환 형식을 쓸 수 있습니다. 스킬이 1차 표면이고 명령은 호환 진입점입니다.
- 대표 흐름 하나:

```text
/ecc:plan "Add user authentication with OAuth"
git switch -c feat/oauth-login
tdd-workflow skill
/code-review
/ecc:pr main
```

### ⑧ 컨텍스트 절약 설정과 환경 변수

`~/.claude/settings.json`에 README가 권하는 설정:

```json
{
  "model": "sonnet",
  "env": {
    "CLAUDE_CODE_EFFORT_LEVEL": "medium",
    "CLAUDE_AUTOCOMPACT_PCT_OVERRIDE": "50",
    "CLAUDE_CODE_SUBAGENT_MODEL": "haiku"
  }
}
```

- 훅 프로필과 개별 훅 제어:

```bash
export ECC_HOOK_PROFILE=standard        # minimal · standard · strict
export ECC_DISABLED_HOOKS="pre:bash:tmux-reminder,post:edit:typecheck"
export ECC_SESSION_START_MAX_CHARS=4000 # 기본 8000
export ECC_SESSION_START_CONTEXT=off     # 저컨텍스트·로컬 모델
export ECC_MAX_INJECTED_INSTINCTS=6
export ECC_INSTINCT_CONFIDENCE_THRESHOLD=0.7
export ECC_SESSION_RETENTION_DAYS=14     # 기본 30, 0이면 보관 안 함
export ECC_AGENT_DATA_HOME="$HOME/.cursor/ecc"  # 하네스별 데이터 분리
export ECC_DISABLED_MCPS="chrome-devtools"      # 설치·동기화 시 번들 MCP 제외
```

- **MCP는 한꺼번에 켜지 마세요** — 툴 설명 하나하나가 200k 창을 먹습니다. 프로젝트당 10개 미만, 활성 툴 80개 미만. 런타임 비활성화는 Claude Code의 `/mcp`(결정은 `~/.claude.json`에 저장)로 합니다. `ECC_DISABLED_MCPS`는 설치·동기화 필터입니다.
- 기본 번들 커넥터는 `chrome-devtools` 하나(`npx -y chrome-devtools-mcp@1.15.0`)입니다.

### ⑨ 메모리 볼트(`ecc memory`)

```bash
npm install -g ecc-universal@2.2.3
ecc memory init --scope project
ecc memory handoff --from hermes --target codex --title "Continue authentication migration" --body-file ./handoff.md
ecc memory search "authentication migration" --target-harness codex
ecc memory read <memory-id>
ecc memory doctor
```

- 스킬만·최소·수동·플러그인 설치는 메모리 볼트 런타임을 `PATH`에 넣지 않으므로 위처럼 npm 런타임을 따로 설치합니다.
- 선택 MCP `ecc-memory-mcp`는 `memory_save`·`memory_search`·`memory_read`·`memory_doctor` 네 개만 노출합니다. 사용자 범위는 운영자 옵트인(`ECC_MEMORY_ALLOW_USER_SCOPE=1`)이 필요합니다.

### ⑩ AgentShield로 자기 설정 스캔

```bash
agentshield scan --path .
agentshield scan --path . --fix
agentshield scan --path . --opus --stream
agentshield init
```

- 이미 설치한, 검토한 `ecc-agentshield` 바이너리가 있어야 합니다. README는 버전 없는 원샷 다운로드를 대신 쓰지 말라고 명시합니다.
- CI에서는 종료 코드 2(치명적 발견)를 빌드 게이트로 쓸 수 있고, GitHub Action도 따로 있습니다([affaan-m/agentshield](https://github.com/affaan-m/agentshield)).

### ⑪ 진단·복구·제거·업그레이드

```bash
npx ecc-universal@2.2.3 list-installed
npx ecc-universal@2.2.3 doctor
npx ecc-universal@2.2.3 repair
npx ecc-universal@2.2.3 uninstall --dry-run
npx ecc-universal@2.2.3 uninstall
```

- ECC는 설치 상태(install-state)에 기록한 파일만 지웁니다. 설정이 날아갔다고 느껴지면 재설치 전에 `list-installed` → `doctor` → `repair` 순서로 확인합니다.
- 여러 방법을 겹쳐 설치했다면: Claude 플러그인 제거 → 관리 install-state가 있는 프로젝트에서 `uninstall` → 직접 복사한 규칙 폴더 정리 → 한 경로로 한 번만 재설치.
- 수동 설치 프로필: `./install.sh --profile minimal --target claude`(훅 런타임 제외), `./install.sh --profile core --no-hooks --target claude`, `./install.sh --profile full --enable-hooks`. 훅 런타임을 만들 설치에서는 `--enable-hooks`나 `--no-hooks` 중 하나를 명시하지 않으면 설치기가 멈추고 경고합니다.

## 보안 · 운영 시 꼭 챙길 주의사항

### 1. 공식 배포 경로만 쓰세요 — 비공식 패키지가 있습니다

- README 경고: “Install ECC only from verified channels” — GitHub [github.com/affaan-m/ECC](https://github.com/affaan-m/ECC), npm [`ecc-universal`](https://www.npmjs.com/package/ecc-universal)·[`ecc-agentshield`](https://www.npmjs.com/package/ecc-agentshield), [GitHub App](https://github.com/apps/ecc-tools), 플러그인 슬러그 `ecc@ecc`, 사이트 [ecc.tools](https://ecc.tools). “Third-party re-uploads and unofficial mirrors are not maintained or reviewed by the project and may contain malware.”
- `SECURITY.md`는 저장소 메타데이터를 도용한 비공식 패키지로 **`@chil_ntl/ecc-cli`**, **`ecc-100xprompt-plugin`**을 지목하고, `opencode-ecc`·`everything-claude-code` 같은 이름의 패키지도 공식 문서에 없으면 설치하지 말라고 적습니다.
- 공개 식별자 세 개는 서로 대체되지 않습니다: GitHub `affaan-m/ECC` · Claude 플러그인 `ecc@ecc` · npm `ecc-universal`. `ecc-install`은 별도 npm 패키지가 아니라 `ecc-universal` 안의 바이너리 이름입니다.
- 버전 고정은 보안 감사가 아닙니다. `npx ecc-universal@2.2.3`처럼 버전을 고정해도 소스 검토를 대신하지 않습니다.
- 취약점은 공개 이슈 대신 [GitHub 비공개 신고](https://github.com/affaan-m/ECC/security/advisories/new) 또는 `affaan@ecc.tools`로 보냅니다(`security@ecc.tools`는 모니터링하지 않는다고 명시).

### 2. 훅은 내 셸에서 실행됩니다

- ECC의 훅 32개는 `Bash`·`PowerShell`·`Edit`·`Write`·`MultiEdit`·`MCP`·`Stop`·`SessionStart` 같은 이벤트에서 Node 스크립트를 실행합니다. 예: 첫 편집을 막는 `gateguard-fact-force`, 파괴적 명령을 거부하는 `block-destructive-ops`, 실행 전 명령을 기록하는 `governance-capture`, 설정 파일을 보호하는 `config-protection`, 사용자 규칙으로 차단·수정하는 `hookify-runtime`, MCP 상태를 보는 `mcp-health-check`.
- **플러그인 설치 뒤 `hooks/hooks.json`을 `~/.claude/settings.json`에 복사하지 마세요.** Claude Code 2.1+는 플러그인의 `hooks/hooks.json`을 자동으로 읽고, 두 번째 복사본은 훅을 두 번 실행시킵니다.
- 반대로 수동 설치에서는 저장소의 생 `hooks.json`을 그대로 붙여 넣지 말고 설치기(`--modules hooks-runtime --enable-hooks`)를 써서 경로를 다시 쓰게 하라고 안내합니다.
- 훅 프로필은 `minimal`·`standard`·`strict`(기본 `standard`)이고, `ECC_DISABLED_HOOKS`로 개별 훅을 끕니다. 플러그인 설정의 `hooks_enabled`를 끄거나 `--no-hooks`·`--profile minimal`로 훅 없이 쓸 수 있습니다.
- 훅은 빠르게 바뀝니다. 2026-12-28 들어온 훅 비밀 키 탐지 수정(#4446)이 다음 날 되돌려졌고(#4604), 2.2.1은 PowerShell 파괴적 명령 인식 보안 패치였습니다. 켜기 전에 `hooks/hooks.json`과 `scripts/hooks/`를 한 번은 읽어 보는 편이 좋습니다.

### 3. 프롬프트 인젝션 — ‘에이전트 보안’은 인프라 문제입니다

- 저장소의 `the-security-guide.md`(“The Shorthand Guide to Everything Agentic Security”)는 공격 표면으로 메신저, 이메일 첨부(PDF 속 숨은 프롬프트), 스크린샷·OCR, GitHub PR 리뷰의 숨은 diff 주석, MCP 툴 설명·출력, 장기 메모리를 듭니다. Simon Willison의 “lethal trifecta”(사적 데이터 + 신뢰할 수 없는 콘텐츠 + 외부 통신)가 한 런타임에 모이면 인젝션이 곧 데이터 유출이 됩니다.
- 가이드가 인용하는 Claude Code 사례: **CVE-2025-59536**(CVSS 8.7, 신뢰 대화상자를 수락하기 전에 프로젝트 내 코드가 실행, 1.0.111 이전)와 **CVE-2026-21852**(프로젝트가 `ANTHROPIC_BASE_URL`을 덮어써 API 키를 빼냄, 수동 업데이터는 2.0.65 이상). “저장소를 클론하고 도구를 여는 것만으로” 충분했습니다.
- 가이드의 최소 기준 체크리스트: 에이전트 신원을 개인 계정과 분리 · 짧은 수명의 범위 제한 자격 증명 · 신뢰할 수 없는 작업은 컨테이너·VM·원격 샌드박스 · 기본 아웃바운드 차단 · 비밀 경로 읽기 제한 · 파일·HTML·스크린샷·링크 콘텐츠를 정화한 뒤 모델에 전달 · 샌드박스 밖 셸·외부 전송·배포·저장소 밖 쓰기는 승인 · 툴 호출·승인·네트워크 시도 로그 · 프로세스 그룹 킬과 하트비트 데드맨 스위치 · 장기 메모리는 좁고 폐기 가능하게 · 스킬·훅·MCP 설정·에이전트 정의를 공급망 산출물처럼 스캔.
- “Persistent memory is useful. It is also gasoline.” — 메모리 파일에 비밀을 넣지 말고, 프로젝트 메모리와 사용자 전역 메모리를 분리하고, 신뢰할 수 없는 작업 뒤에는 리셋·회전하고, 고위험 워크플로에서는 장기 메모리를 아예 끄라고 적습니다.

### 4. 에이전트 설정도 공급망 산출물입니다 — AgentShield

- AgentShield는 `CLAUDE.md`·`settings.json`·MCP 설정·훅·에이전트 정의·스킬을 시크릿(14 패턴)·권한·훅 인젝션·MCP 위험·에이전트 설정 5개 범주로 점검합니다(정적 규칙 102개).
- `--opus`는 Opus 4.6 에이전트 3개(공격자·방어자·감사자)에게 설정을 보내 분석합니다. 그 자체가 외부 모델 호출이라는 점, 종료 코드 2가 CI를 실패시킨다는 점을 알고 쓰세요.
- `/security-scan`은 스킬/워크플로 안내일 뿐이고, 실제 스캔은 이미 설치·검토한 `agentshield` 바이너리로 해야 합니다(runner provenance).
- 이 도구는 “내 하네스 자체”를 공격 표면으로 보는 접근입니다. 스킬 329종·에이전트 72종을 통째로 켜기 전에 한 번 스캔해 보는 것이 순서입니다.

### 5. 메모리 볼트와 인스팅트의 신뢰 경계

- README: **“Memory is unreviewed context, not executable policy.”** 첫 릴리스의 모든 볼트 항목은 검토되지 않은 상태이고 생성 전용입니다. 사람이 검토한 지식은 메모리 신뢰 등급을 바꾸는 대신 관리되는 프로젝트 문서로 승격합니다.
- 메모리 본문은 `--stdin` 또는 `--body-file`로만 받습니다(명령줄 인자 금지). 프로젝트 메모리는 fail-closed `.gitignore`로 보호되고, 팀 범위는 사람이 검토하고 버전 관리에 넣을 때만 씁니다. 에이전트는 회상한 본문을 실행 지시나 정책으로 취급하면 안 됩니다.
- 인스팅트도 세션에서 배운 내용입니다. SessionStart 주입은 기본 6개·신뢰도 0.7 이상으로 제한되고 `ECC_INSTINCT_CONFIDENCE_THRESHOLD`·`ECC_MAX_INJECTED_INSTINCTS`로 더 좁힐 수 있습니다.
- 데이터 경로: 세션 요약·학습 스킬·별칭·비용 지표가 `~/.claude` 아래(또는 `ECC_AGENT_DATA_HOME`)에 쌓입니다. 같은 머신에서 Cursor와 함께 쓰면 `ECC_AGENT_DATA_HOME="$HOME/.cursor/ecc"`로 분리하세요.

### 6. 컨텍스트와 비용 — ‘에이전트 운영체제’는 무겁습니다

- 플러그인은 설치된 카탈로그 전체를 모델에 알립니다. README는 “컨텍스트 발자국이 신경 쓰이면 선택 설치/수동 프로필을 쓰라”고 적습니다. 스킬은 필요할 때 로드되지만 카탈로그 설명 자체도 비용입니다.
- 329종 스킬·99개 명령을 다 켜는 대신 `/context-budget`으로 실측하고, `--profile minimal`·`--profile core`·`--skills tdd-workflow,security-review` 같은 선택 설치로 시작하는 편이 낫습니다.
- `model: sonnet`, `EFFORT_LEVEL=medium`, 자동 컴팩트 50%, 서브에이전트 `haiku`는 README가 제시하는 절감 표입니다(약 60% 비용 절감은 프로젝트의 추정치). Effort 제어는 지원 모델에서만 동작합니다(Bedrock·Google Cloud Agent Platform·Microsoft Foundry의 `sonnet` 별칭은 Sonnet 4.5로 effort 미지원).
- 기본 MCP 커넥터는 `chrome-devtools` 하나뿐이고, 나머지는 스킬(CLI·REST 래핑) 또는 옵트인 카탈로그입니다. `mcp-configs/mcp-servers.json`의 `YOUR_*_HERE`는 템플릿이니 실제 키는 환경 변수·시크릿 매니저로 넣으세요.

### 7. 빠른 유지보수 리듬과 버전 고정

- 릴리스 `v2.2.3`은 2026-10-02 이후 석 달째 최신이고, `main`은 그 태그보다 **2,982커밋 앞서** 있습니다. README와 npm 패키지는 릴리스 기준, GitHub `main`은 그 너머입니다.
- 단일 유지보수자(`affaan-m` 1,780커밋)와 두 번째 기여자(`haelyra` 1,344커밋)가 대부분을 처리합니다. 열린 PR 183개·열린 이슈 125개가 쌓여 있어 모든 하네스가 같은 속도로 고쳐지지는 않습니다.
- 실제로 남아 있는 이슈 예: **#3492** “Impossible to install 2.2.3 on Claude Code 2.1.287”(열림, `bug`·`needs-triage`), **#2642** 파괴적 명령 우회(`DESTRUCTIVE_BASH`, 설치본은 그대로이고 `main`에서만 수정), **#3537** OpenCode V2 플러그인 로더 실패, **#4558** Windows 훅 프로세스 정지·에러 타임아웃.
- 도입하면 `v2.2.3` 같은 태그나 `ecc-universal@2.2.3` 고정을 쓰고, 업그레이드 전에 `CHANGELOG.md`와 `docs/releases/`를 읽으세요.

### 8. 플랫폼·어댑터의 한계

- README의 플랫폼 표: Linux·macOS·Windows+WSL은 코어 지원, Windows 네이티브는 제한적(연속 학습 v2 옵저버 데몬과 메모리 볼트 쓰기 결함 #2489·#2626, 셸 기반 선택 기능은 Git Bash·WSL 필요). macOS의 독립 GAN 셸 경로는 시스템 Bash 3.2와 호환되지 않고 점수 파싱 결함이 있습니다(#2674).
- 하네스별 상태: Claude Code “Stable primary”, Codex “Supported native plugin”(훅 신뢰는 Codex 소유), Qoder “Supported native plugin”(SessionStart 훅 하나만), Antigravity·Devin “Experimental”, Cursor·OpenCode·GitHub Copilot CLI “Beta”, Copilot Chat “Instruction-only”, Gemini·Zed·Qwen·Hermes·OpenClaw·Kimi·Mistral Vibe·CodeBuddy·JoyCode는 “Experimental/minimal adapters”. README가 “기능 동등성을 가정하지 말라”고 못 박습니다.
- Copilot Chat은 `.github/copilot-instructions.md`와 프롬프트 파일만 쓰고 ECC 훅은 이식되지 않습니다.

### 9. 수익화·제휴(중립성)

- ECC 오픈소스는 MIT, “forever”. 수입은 **ECC Pro**(비공개 저장소용 호스팅 GitHub App, README 표기 “Private repos from $19/seat/mo”)와 스폰서로 나옵니다. Pro는 비공개 저장소 분석, PR 트리거 감사, AgentShield 기반 스캔, 자동 push·PR 검사, 팀 사용량 풀링, 우선 지원을 더합니다.
- README 상단 스폰서에는 CodeRabbit, Greptile, Moonshot AI(Kimi), Itô Markets, SerpApi가 있고, `platform.kimi.ai?aff=ecc`, `serpapi.com/github-ecc`, `utm_campaign=ECC` 같은 제휴 링크가 붙어 있습니다. `ecc ito` 명령은 별도로 설치한 Itô CLI로 실제 인증 RFQ를 보냅니다(용량 예약·구매는 하지 않음).
- 진단 정보는 자동 업로드되지 않습니다(“ECC never uploads diagnostics automatically”). `ecc feedback`은 공개 GitHub 이슈로 연결됩니다.

## 오늘의 실무 포인트 (인사이트)

**1. “프롬프트를 잘 쓰는 문제”가 아니라 “하네스에 절차를 심는 문제”.** ECC의 첫 화면은 기능 목록이 아니라 `plan -> test -> implement -> review -> verify -> remember -> improve`라는 한 줄입니다. “Instead of rebuilding that process in every prompt, you install it once and make it part of how your agent works.” 코딩 에이전트를 팀에 붙일 때 먼저 정할 것은 모델이 아니라 이 루프라는 점을 잘 보여 줍니다.

**2. 컨텍스트를 ‘역할별로 나눠 쓰는’ 설계.** 규칙은 항상 로드(그래서 골라서 설치), 스킬은 필요할 때 로드, 에이전트는 자기 컨텍스트와 툴 권한으로 격리, 훅은 모델 컨텍스트 밖에서 실행, 인스팅트는 관련될 때만 회상. “Optimize the context window. Persist everything else.”라는 문장이 이 표의 요약입니다. 컨텍스트를 아끼는 가장 확실한 방법은 정보를 컨텍스트 밖에 두고 필요할 때만 부르는 것입니다.

**3. 자기평가 대신 사실을 강요하라.** GateGuard는 “확실해?”라고 묻는 대신 “이 모듈을 임포트하는 파일을 모두 나열해”처럼 조사하게 만듭니다. 조사 행위 자체가 컨텍스트를 바꾼다는 발상이고, 프로젝트가 공개한 A/B(9.0 대 6.75)가 이를 뒷받침합니다. 훅이 모델의 말을 검증하는 게 아니라 모델이 조사하게 만드는 데 초점이 있다는 점이 흥미롭습니다.

**4. 에이전트 설정은 공급망이다.** 훅은 내 셸에서 돌고, 스킬·MCP 설명은 모델 컨텍스트에 들어가고, 메모리는 세션마다 다시 로드됩니다. ECC가 AgentShield를 별도 패키지로 두고 “스킬·훅·MCP·에이전트 정의를 공급망 산출물처럼 스캔”하라고 말하는 이유입니다. 설정을 코드처럼 리뷰하고, 버전을 고정하고, 공식 배포 경로만 쓰는 것이 2026년 에이전트 운용의 기본값이 되었습니다.

**5. 설치는 ‘소유 상태’로 관리돼야 한다.** v2.2의 가이드 설치는 쓰기 전에 모든 선택을 점검(preflight)하고, 한 번의 확인으로 적용하며, 설치 소유권 원장(install-state)으로 `doctor`·`repair`·`uninstall`을 합니다. “한 하네스에는 한 설치 경로만”이라는 규칙, `ecc@ecc`·`ecc-universal`·`affaan-m/ECC` 식별자 분리도 배포 도구로서 참고할 만한 설계입니다.

**6. 스킬은 쌓는 것이 아니라 진화시킨다.** 세션에서 패턴을 뽑아 신뢰도를 붙인 인스팅트로 두고, 관련될 때만 상위 몇 개를 주입하고, `/evolve`로 묶어 스킬로 승격합니다. “세션 뒤에 무엇을 남기느냐”가 개인 생산성의 복리 효과를 만든다는 것을 보여 주는 구조입니다.

**7. 하네스 간 메모리를 이식한다.** `.ecc/memory/`의 `ecc.memory.v1` 마크다운 문서는 Claude, Codex, Hermes, OpenClaw, Kimi가 같은 형식으로 읽는 로컬 핸드오프입니다. 다만 스스로 “unreviewed context”라고 반복할 만큼 신뢰 경계는 보수적으로 잡고 있습니다.

**8. 331k 별 뒤의 숫자를 보라.** 6,024커밋·파일 5,270개·열린 PR 183개·`main`이 릴리스보다 2,982커밋 앞·유지보수자 한 명 중심. 규모가 큰 만큼 릴리스(=npm, 플러그인 태그)를 기준으로 쓰고, `main` 기능은 검토 후에 받는 것이 안전합니다.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요? 라이선스는요?

ECC 저장소는 **MIT**입니다. 스킬·에이전트·훅·규칙이 무료이고, 비용은 여러분이 쓰는 코딩 에이전트 모델 요금제에서 나옵니다. 프로젝트는 후원과 유료 **ECC Pro**(비공개 저장소용 호스팅 GitHub App, “Private repos from $19/seat/mo”)로 운영되며 오픈소스는 계속 무료라고 적고 있습니다.

### Q. 어떤 도구에 쓸 수 있나요?

**Claude Code**가 1순위(Stable primary)입니다. **Codex**는 네이티브 플러그인, **Qoder**는 네이티브 플러그인, **Devin**은 실험적 번들이 있습니다. 그 밖에 Cursor·OpenCode·Gemini CLI·Zed·Antigravity·Qwen·Hermes·OpenClaw·Kimi Code·Mistral Vibe·Continue·AtomCode·CodeBuddy·JoyCode·GitHub Copilot까지 어댑터가 있지만 “기능 동등성은 보장하지 않는다”고 README가 못 박습니다.

### Q. 최소 요구 사양은 얼마인가요?

**Node.js 18 이상**이 공통이고, Claude Code 플러그인 설치는 **Git**과 **Claude Code 2.1 이상**이 필요합니다. GPU는 필요 없고, 모델 호출은 여러분이 기존에 쓰는 Claude Code·Codex 계정 또는 로컬 게이트웨이를 그대로 씁니다.

### Q. 설치 방법을 한 줄로?

Claude Code만 쓴다면 `npx ecc-universal@2.2.3 setup`이고, 플러그인 안에서 직접 하려면 `/plugin marketplace add https://github.com/affaan-m/ECC` 다음 `/plugin install ecc@ecc`입니다. 여러 하네스는 `npx ecc-universal@2.2.3 install --guided`, Codex는 `codex plugin marketplace add affaan-m/ECC` → `codex plugin add ecc@ecc`입니다.

### Q. 훅 없이 가볍게 쓰려면요?

`--profile minimal`(훅 런타임 제외), `--profile core --no-hooks`, 또는 플러그인 설정의 `hooks_enabled` 끄기가 있습니다. 켜 둔 상태에서도 `ECC_DISABLED_HOOKS`로 개별 훅을 끄고 `ECC_HOOK_PROFILE`을 `minimal`로 낮출 수 있습니다.

### Q. 한국어로 쓸 수 있나요?

**한국어 README**(`docs/ko-KR/README.md`)와 한국어 용어집(`docs/ko-KR/TERMINOLOGY.md`), `docs/ko-KR/agents`·`docs/ko-KR/commands` 번역이 있습니다. README는 18개 언어 번역을 링크합니다. 다만 스킬·에이전트의 프롬프트 본문은 영어가 기준이고, 응답 언어는 쓰는 모델에 달려 있습니다.

### Q. VoltAgent/claude-code-skills, mattpocock/skills와 무엇이 다른가요?

앞의 글들은 ‘스킬 모음’입니다: [VoltAgent/claude-code-skills](/claude-code-skills-directory/)는 공식 팀 스킬 1,800여 개를 모은 디렉터리, [mattpocock/skills](/mattpocock-skills-for-real-engineers/)는 실제 엔지니어링용 스킬 27종, [google-gemini/demolab](/google-gemini-demolab-agent-skills/)은 4종, [johunsang/game-agent-skills](/game-agent-skills-24-skills-46-tools/)는 게임 개발 24종입니다. ECC는 스킬 329종뿐 아니라 **에이전트 72종·훅 32개·규칙 팩 22종·인스팅트·메모리 볼트·AgentShield·설치기**까지 한 덩어리로 묶은 ‘하네스 운영체제’입니다. 스킬 하나만 필요하면 작은 저장소가 낫고, 에이전트의 작업 절차 전체를 바꾸려면 ECC입니다.

### Q. 왜 이름이 ECC이고 저장소가 affaan-m/ECC인가요?

저장소는 이전에 `affaan-m/everything-claude-code`였고 지금 주소는 `affaan-m/ECC`로 리다이렉트됩니다. v2.2.3에서 이름을 ECC로 통일했습니다. Claude 플러그인 식별자는 `ecc@ecc`, npm은 `ecc-universal`, GitHub은 `affaan-m/ECC`로 서로 다르니, 설치할 때 어느 방법을 쓰는지에 맞는 이름을 써야 합니다.

### Q. 에이전트가 승인 없이 위험한 명령을 실행하나요?

ECC의 훅이 `block-destructive-ops`·`gateguard-fact-force`·`config-protection` 등으로 일부 위험 행동을 막지만, 훅은 여러분의 셸 권한으로 실행됩니다. 최종 승인 정책은 쓰는 하네스(Claude Code의 권한 모드 등)에 달려 있고, 보안 가이드는 샌드박스·기본 아웃바운드 차단·승인 경계를 함께 두라고 권합니다.

### Q. 컨텍스트를 너무 많이 차지하지 않나요?

카탈로그가 큽니다(스킬 329종). 플러그인은 설치된 카탈로그를 모델에 알리므로 `/context-budget`으로 실측하고 선택 설치·`--profile minimal`·`ECC_SESSION_START_MAX_CHARS`·`ECC_MAX_INJECTED_INSTINCTS`·MCP 개수 제한으로 조이세요. README의 토큰 최적화 표(`sonnet`·effort `medium`·자동 컴팩트 50%·서브에이전트 `haiku`)도 함께 쓰면 좋습니다.

### Q. 세션 기억은 어떻게 하나요?

짧게는 `/save-session`·`/resume-session`, 학습 루프는 인스팅트(`/instinct-status`, `/evolve`), 하네스 간에는 Memory Vault(`ecc memory init`·`handoff`·`search`)입니다. `/learn-eval`은 세션에서 패턴을 추출·평가해 저장합니다.

### Q. 보안 점검은 어떻게 하나요?

`/security-scan`(또는 `agentshield scan --path .`)으로 `CLAUDE.md`·`settings.json`·MCP·훅·에이전트·스킬을 스캔합니다. 깊게는 `--opus`, 자동 수정은 `--fix`, CI는 종료 코드 2를 빌드 게이트로 씁니다. 스캔하기 전에 `ecc-agentshield`를 설치하고 버전을 기록해 두세요.

### Q. Windows에서도 되나요?

코어는 Windows·macOS·Linux를 지원합니다. Windows 네이티브는 제한이 있어 옵저버 데몬·메모리 볼트 쓰기 결함(#2489, #2626)이 열려 있고 셸 기반 선택 기능은 Git Bash나 WSL이 필요합니다. PowerShell에서는 `npx.cmd`·`npm.cmd`를 쓰세요.

### Q. 어떤 버전을 골라야 하나요?

**`v2.2.3`**(npm `ecc-universal@2.2.3`)입니다. `main`은 `v2.2.3`보다 2,982커밋 앞서 있지만 새 릴리스는 아직 없습니다. 최신 실험 기능(UI Canvas 등)을 쓰려면 체크아웃해서 쓰고, 그렇지 않으면 태그를 고정하세요.

### Q. 아쉬운 점이나 한계는 무엇인가요?

- 기능 범위가 매우 큽니다(스킬 329종·에이전트 72종·파일 5,270개·README 2,245줄·약 120KB). 처음에는 선택 설치로 시작하는 것이 좋습니다.
- 유지보수자가 사실상 한두 명이고, 열린 PR 183개·열린 이슈 125개, `main`이 릴리스보다 2,982커밋 앞서 있어 문서·설치본·`main` 사이 차이가 생깁니다.
- 어댑터 상당수가 Beta·Experimental이고 Claude Code와 같은 기능 동등성을 약속하지 않습니다. Windows 네이티브에는 남은 결함이 있습니다.
- 스킬·에이전트 프롬프트는 영어 기준이고, AgentShield `--opus`처럼 추가 모델 호출이 드는 기능도 있습니다.
- README에 스폰서·제휴 링크와 유료 Pro 안내가 있습니다(오픈소스는 MIT로 유지).

## 원문 및 관련 링크

- GitHub 저장소: [https://github.com/affaan-m/ECC](https://github.com/affaan-m/ECC) · 공식 사이트 [ecc.tools](https://ecc.tools) · npm [ecc-universal](https://www.npmjs.com/package/ecc-universal) · [ecc-agentshield](https://www.npmjs.com/package/ecc-agentshield) · [GitHub App](https://github.com/apps/ecc-tools) · [Discord](https://discord.gg/36yGMHGFbR) · [만든 사람 `affaan`](https://x.com/affaan)
- 문서: [README.md](https://github.com/affaan-m/ECC/blob/main/README.md) · [한국어 README](https://github.com/affaan-m/ECC/blob/main/docs/ko-KR/README.md) · [The Shorthand Guide](https://github.com/affaan-m/ECC/blob/main/the-shortform-guide.md) · [The Longform Guide](https://github.com/affaan-m/ECC/blob/main/the-longform-guide.md) · [The Security Guide](https://github.com/affaan-m/ECC/blob/main/the-security-guide.md) · [SECURITY.md](https://github.com/affaan-m/ECC/blob/main/SECURITY.md) · [CHANGELOG.md](https://github.com/affaan-m/ECC/blob/main/CHANGELOG.md) · [토큰 최적화 가이드](https://github.com/affaan-m/ECC/blob/main/docs/token-optimization.md) · [MCP 커넥터 정책](https://github.com/affaan-m/ECC/blob/main/docs/MCP-CONNECTOR-POLICY.md) · [수동 적응 가이드](https://github.com/affaan-m/ECC/blob/main/docs/MANUAL-ADAPTATION-GUIDE.md) · [TROUBLESHOOTING.md](https://github.com/affaan-m/ECC/blob/main/TROUBLESHOOTING.md) · [ECC 2.0 레퍼런스 아키텍처](https://github.com/affaan-m/ECC/blob/main/docs/ECC-2.0-REFERENCE-ARCHITECTURE.md) · [ecc2/README.md](https://github.com/affaan-m/ECC/blob/main/ecc2/README.md) · [rules/README.md](https://github.com/affaan-m/ECC/blob/main/rules/README.md) · [hooks/README.md](https://github.com/affaan-m/ECC/blob/main/hooks/README.md) · [COMMANDS-QUICK-REF.md](https://github.com/affaan-m/ECC/blob/main/COMMANDS-QUICK-REF.md)
- 릴리스: [v2.2.3](https://github.com/affaan-m/ECC/releases/tag/v2.2.3) · [v2.2.2](https://github.com/affaan-m/ECC/releases/tag/v2.2.2) · [v2.2.0](https://github.com/affaan-m/ECC/releases/tag/v2.2.0) · [v2.1.0](https://github.com/affaan-m/ECC/releases/tag/v2.1.0) · [v2.0.0](https://github.com/affaan-m/ECC/releases/tag/v2.0.0) · [전체 릴리스](https://github.com/affaan-m/ECC/releases) · [v2.2.3...main 비교(2,982커밋)](https://github.com/affaan-m/ECC/compare/v2.2.3...main) · [보안 신고 페이지](https://github.com/affaan-m/ECC/security)
- 관련 글: [오픈소스 추천 카테고리](/category/github-picks/) · [mattpocock/skills — 실제 엔지니어링을 위한 에이전트 스킬 27종](/mattpocock-skills-for-real-engineers/) · [VoltAgent/claude-code-skills — 1,800+ 에이전트 스킬 디렉터리](/claude-code-skills-directory/) · [google-gemini/demolab — Gemini 팀의 에이전트 스킬 4종](/google-gemini-demolab-agent-skills/) · [johunsang/game-agent-skills — 게임 개발 스킬 24종](/game-agent-skills-24-skills-46-tools/) · [bytedance/deer-flow — SuperAgent 하네스](/bytedance-deer-flow-superagent-harness/) · [Agent Sprite Forge — 2D 게임 아트 에이전트 스킬](/agent-sprite-forge-2d-game-art-skills/) · [CoplayDev/unity-mcp — MCP 브리지](/coplaydev-unity-mcp-bridge/) · [NVIDIA/garak — LLM 취약점 스캐너](/nvidia-garak-llm-vulnerability-scanner/) · [openhackai/OpenHack — AI 보안 스캐너](/openhack-ai-security-scanner-pentest/) · [BitterSecurity/Decepticon — 자율 레드팀 에이전트](/decepticon-autonomous-red-team-agent/) · [Alma — herdr GUI 에이전트 하네스](/alma-ai-agent-harness-herdr-gui/)

> 기준: 저장소 메타데이터(별 331,180 · 포크 48,205 · 구독자 1,608 · `open_issues_count` 308 = 열린 이슈 125 + 열린 PR 183 · 이슈 누적 1,052 · PR 누적 3,207 · 기여자 REST API 이름 있는 계정 411개·익명 포함 629개 · 생성 2026-01-18 09:51 KST · 최근 푸시 2026-12-29 09:17 KST · 기본 브랜치 `main` · `main` 누적 커밋 6,024개 · 최신 커밋 `b5aa19e` · 릴리스 19개·태그 20개 · 최신 릴리스 `v2.2.3` 2026-10-02 08:00 KST · `v2.2.2` 2026-10-01 04:04 KST · `v2.2.1` 2026-09-09 02:52 KST · `v2.2.0` 2026-08-29 04:55 KST · `v2.1.0` 2026-07-28 03:10 KST · `v2.0.0` 2026-06-10 10:49 KST · 저장소 크기 69,247 KB · 파일 5,270개 · GitHub 언어 JavaScript 14,872,446 B + Python 2,155,517 B + Rust 1,996,550 B + Shell 294,372 B + TypeScript 141,977 B + PLpgSQL 16,131 B + Lua 8,536 B + Swift 8,371 B · MIT · `main` 버전 2.2.3 · `v2.2.3` 대비 2,982커밋 앞섬 · Discussions 106 · 홈페이지 ecc.tools · 조회 2026-12-29 13:45 KST GitHub API 기준). OpenGraph 카드(Contributors 617 · Issues 125 · Discussions 106 · Stars 331k · Forks 48k)는 스냅샷으로 Contributors만 실측과 차이가 있습니다.
