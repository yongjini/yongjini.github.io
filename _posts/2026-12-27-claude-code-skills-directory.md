---
layout: post
title: "[오픈소스 추천] VoltAgent/claude-code-skills — 공식 팀이 만든 1,800+ AI 에이전트 스킬 모음"
description: "Anthropic·Google·Vercel·OpenAI·Trail of Bits 등 개발팀 공식 Agent Skill을 모은 VoltAgent/claude-code-skills 디렉터리. 도구별 설치 경로, 실무 추천 스킬, 보안 주의점을 정리했습니다."
date: 2026-12-27 13:52:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "ClaudeCode", "AgentSkills", "AI에이전트", "Codex", "Cursor"]
image:
  path: /images/claude-code-skills-og.png
  alt: "VoltAgent/claude-code-skills GitHub 저장소 미리보기 이미지"
permalink: /claude-code-skills-directory/
---

Claude Code · Codex · Cursor · Gemini CLI 같은 코딩 에이전트는 이제 **스킬(Skill)**로 실무 절차를 배웁니다. 스킬은 `SKILL.md` 파일(YAML front matter의 `description` + Markdown 본문)에 "무엇을 하는 스킬인지, 언제 쓰는지"와 "어떤 순서로 일할지"를 적어 둔 작은 절차서로, 에이전트가 관련 작업을 만나면 스스로 꺼내 읽거나 사용자가 `/스킬이름`으로 직접 부릅니다. 문제는 **어디서 믿을 만한 스킬을 찾느냐**입니다. 며칠 사이 AI가 대량 생산한 스킬 저장소가 쏟아지면서, 이름만 그럴듯한 "AI-slop" 스킬이 수천 개씩 섞였습니다.

[VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)는 이 홍수 속에서 **실제 개발팀이 만들고 쓰는 스킬만 손으로 골라 모은 디렉터리**입니다. README 첫 문장이 포지션을 그대로 말합니다. "A collection of official Agent Skills from leading development teams and the community. Hand-picked, not AI-slop generated."

2025-10-28에 공개된 이래 2026-12-27 기준 별(★) **38,621개**를 모았고, 라이선스는 **MIT**입니다. 저장소에는 스킬 코드가 없고 **링크만** 있습니다. 각 스킬은 Anthropic·OpenAI·Cloudflare 같은 원작자 저장소에 있고, 이 저장소는 "어디에 어떤 공식 스킬이 있는지"를 정리한 지도 역할만 합니다. 옛 이름은 `VoltAgent/awesome-agent-skills`이며, 지금도 그 주소로 들어가면 같은 저장소로 리다이렉트됩니다(README의 배지·기여자 이미지·이슈 링크에는 아직 옛 이름이 남아 있습니다).

> **이미지 안내**: 맨 위 이미지는 GitHub 저장소의 미리보기 카드(1200×600)로, 저장소 이름과 설명("Claude Code skills: a curated collection of 1000+ agent skills from official dev teams and the community…"), 그리고 **Contributors 421 · Issues 0 · Stars 39k · Forks 5k**가 표시돼 있습니다. 카드 속 숫자는 이미지를 만들 때의 스냅샷이라, 아래 표의 2026-12-27 13:51 KST GitHub API 조회 값(★ 38,621 · 포크 4,599 · 기여자 439)과는 조금 다릅니다. 카드의 **Issues 0**은 실제 열린 이슈 0건과 일치하고, API의 `open_issues_count` 71은 **열린 Pull Request 71건**이 합산된 값입니다.

## 3줄 핵심 요약

- **공식 팀 스킬을 한곳에 모은 큐레이션 디렉터리**: Anthropic(Claude), OpenAI, Google Gemini·Google Cloud·Google Workspace CLI, Microsoft, Vercel, Cloudflare, HashiCorp, Stripe, Supabase, Trail of Bits, Sentry, Figma, Notion, Hugging Face 등 **개발팀·업체 공식 섹션 67개(880개 항목)** 와 **커뮤니티 7개 분류(565개 항목)**, README 실측 **1,445개 항목**이 실려 있습니다. README 배지는 "Skills 1800+"이고, 저장소 설명은 "1000+"입니다. 링크만 모은 목록이라 스킬 코드는 각 원작자 저장소에 있습니다.
- **Claude Code뿐 아니라 Codex·Gemini CLI·Cursor·GitHub Copilot·Windsurf까지**: README가 8개 도구의 프로젝트·전역 스킬 경로를 표로 정리해 두었고, 공식 스킬별 페이지(officialskills.sh)는 `npx skills add <저장소> --skill <이름>` 설치 명령을 안내합니다. 직접 스킬 폴더를 복사해 넣어도 됩니다.
- **큐레이션은 했지만 감사(audit)는 하지 않았습니다**: README의 Security Notice는 프롬프트 인젝션·툴 포이즈닝·숨은 악성 페이로드·안전하지 않은 데이터 처리를 경고하며 설치 전 코드 검토를 요구합니다. MIT 라이선스는 이 **목록**에만 적용되고, 각 스킬의 보안·정확성은 보증하지 않습니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills) (2025-10-28 공개) |
| 별 · 포크 · 열린 이슈 · 구독자 | ★ 38,621 · 포크 4,599 · 열린 이슈 0(열린 PR 71) · 구독자 225 (2026-12-27 13:51 KST GitHub API 조회 기준) |
| 기여자 | 439명 (GitHub API `contributors` 기준) |
| 최근 푸시 | 2026-12-22 00:06 KST (`pushed_at` 2026-12-21 15:06 UTC), 기본 브랜치 `main` |
| 언어 · 라이선스 | 언어 없음(README·목록만 있는 저장소) · **MIT** |
| 릴리스 | 없음 — 버전 태그 대신 README 목록을 계속 갱신하는 큐레이션 디렉터리 |
| 목록 규모 | README 실측 1,445개 항목(공식 팀 섹션 67개·880 + 커뮤니티 7개 분류·565) · README 배지 "Skills 1800+" · 저장소 설명 "1000+" |
| 공식 웹 디렉터리 | [officialskills.sh](https://officialskills.sh/) — 개발팀 56 · 공식 스킬 660 · 카테고리 9 (2026-12-27 사이트 집계) |
| 운영 주체 | VoltAgent — TypeScript AI 에이전트 프레임워크 [VoltAgent/voltagent](https://github.com/VoltAgent/voltagent)(★ 11,243, MIT)를 만드는 팀 |
| 옛 이름 | `VoltAgent/awesome-agent-skills` — 현재 저장소로 리다이렉트되며, README 일부 링크가 옛 이름을 씁니다 |
| 후원 | TestMu AI(구 LambdaTest) · Crawlbase · SerpApi |

> **숫자 이야기**: README 배지의 "1800+"와 실제 목록 항목 수(1,445개)가 다른 이유는, 항목 하나가 여러 스킬을 묶는 경우가 있기 때문입니다. 예를 들어 `appeeky/aso-skills`는 항목 하나에 "30+ App Store Optimization skills"를 담고 있고, Notion 스킬 4종은 `notion-cookbook`과 `claude-code-notion-plugin` 두 저장소 출처로 두 번 실려 있습니다. 규모는 배지보다 **목록을 직접 센 값**으로 보는 편이 정확합니다.

## 프로젝트 소개: 왜 'AI-slop'이 아닌 스킬 모음인가?

README는 이 저장소를 이렇게 소개합니다. "Unlike many bulk-generated skill repositories, this collection focuses on real-world Agent Skills created and used by actual engineering teams, not mass AI-generated stuff." 대량 생성 스킬 저장소와 달리, **실제 엔지니어링 팀이 만들고 현업에서 쓰는 스킬**에 초점을 맞춘다는 것입니다.

### 수집 기준 — "링크만 모으되, 아무거나 받지 않는다"

- **큐레이션 저장소의 정체**: CONTRIBUTING은 "This repository curates links only. Each skill lives in its own repo."라고 못 박습니다. 저장소 루트에도 `.gitignore`, `CONTRIBUTING.md`, `LICENSE`, `README.md`, `assets`만 있고 스킬 폴더는 없습니다.
- **등록 요건**: 공개 저장소, README 또는 `SKILL.md` 문서, 소유자/조직 접두사가 붙은 이름, 10단어 이하의 짧은 설명, 그리고 **실제 커뮤니티 사용 이력**입니다.
- **신생 스킬 거절**: CONTRIBUTING은 "3시간 전에 만든 스킬은 제출하지 마세요. 개발팀이 배포하고 현업에서 검증된, 커뮤니티가 채택한 스킬에 집중합니다. Quality over quantity."라고 적습니다. 별이 적더라도 실제 쓰이는 스킬만 남기려는 기준입니다.
- **품질 기준(README Skill Quality Standards)**:

| 영역 | README가 요구하는 기준 |
| :--- | :--- |
| Description | 3인칭으로 "무엇을 하는지"와 "언제 쓰는지"를 명시. 에이전트가 매칭할 구체적 키워드 사용("database stuff" 대신 "PostgreSQL migration") |
| Progressive disclosure | 최상위 메타데이터는 약 100토큰 이하, 스킬 본문은 500줄 이하. 큰 문서·스키마는 본문에 넣지 말고 필요할 때 불러오기 |
| No absolute paths | `/Users/alice/` 같은 기기별 절대 경로 금지. 상대 경로나 `$HOME`, `$PROJECT_ROOT` 사용 |
| Scoped tools | 스킬에 필요한 도구만 선언. `"tools": ["*"]` 같은 전면 허용 지양 |

### 어떻게 구성돼 있나 — 공식 팀 67개 섹션 + 커뮤니티 7개 분류

README는 앞쪽에 **Official Skills by** 표로 개발팀·업체(그리고 Garry Tan, Corey Haines, Paweł Huryn 같은 개인 전문가) 섹션을 묶고, 뒤쪽에 **Community Skills**로 커뮤니티 스킬을 주제별로 나눕니다.

| 구분 | 섹션 · 항목 수 |
| :--- | :--- |
| 공식 팀 섹션 | 67개 · 880개 항목 — Anthropic 17, OpenAI 40, Microsoft 133, Sentry 28, Trail of Bits 21, Google Cloud 19, Google Workspace CLI 17, Hugging Face 13, WordPress 13, Vercel 12, Firebase 12, Netlify 12, HashiCorp 11, Expo 11, ClickHouse 8, MongoDB 7, Figma 7, Cloudflare 9, Flutter 22, Auth0 14, Google Gemini 4, Stripe 2, Supabase 1, Notion 8(4개 스킬이 두 출처에 중복) 등 |
| 커뮤니티 7개 분류 | 565개 항목 — Development and Testing 217, Specialized Domains 109, Marketing 95, Productivity and Collaboration 87, Context Engineering 46, n8n Automation 9, Vector Databases 2 |

눈에 띄는 섹션 몇 가지를 소개하면 다음과 같습니다(항목 수는 README 목록 기준, 2026-12-27).

- **Anthropic (Official Claude Skills, 17개)**: `docx`·`pptx`·`xlsx`·`pdf` 같은 문서 스킬, `frontend-design`, `mcp-builder`, `skill-creator`, `webapp-testing`(Playwright), `web-artifacts-builder`, `slack-gif-creator`, `algorithmic-art`, `canvas-design`, `brand-guidelines`, `internal-comms`, `theme-factory`, `doc-coauthoring`, `template`.
- **OpenAI (40개)**: `doc`·`pdf`·`slides`·`spreadsheet`, `playwright`, `gh-fix-ci`·`gh-address-comments`·`yeet`(GitHub 작업), `security-best-practices`·`security-threat-model`·`security-ownership-map`, `openai-docs`, `imagegen`·`sora`·`speech`·`transcribe`, `jupyter-notebook`, `sentry`, `cloudflare-deploy`·`vercel-deploy`·`netlify-deploy`·`render-deploy`, Figma·Notion 연동 스킬 등.
- **Microsoft (133개)**: Azure SDK·Microsoft AI Foundry용. Core 9개와 .NET·Java·Python·Rust·TypeScript SDK 스킬.
- **Trail of Bits (보안, 21개)**: `differential-review`, `static-analysis`, `semgrep-rule-creator`, `insecure-defaults`, `sharp-edges`, `variant-analysis`, `constant-time-analysis`, `firebase-apk-scanner`, `property-based-testing`, `modern-python` 등.
- **Sentry (28개)**: `sentry-sdk-setup`, `sentry-fix-issues`, `sentry-code-review` 같은 워크플로 스킬과 Go·Python·Next.js·React·Flutter 등 언어·프레임워크별 SDK 설치 스킬.
- **Vercel (12개)**: `next-best-practices`, `next-upgrade`, `react-best-practices`, `web-design-guidelines`, `composition-patterns`, `vercel-optimize`, `deploy-to-vercel` 등.
- **HashiCorp (Terraform, 11개)**: `terraform-style-guide`, `terraform-test`, `terraform-search-import`, `refactor-module`, `new-terraform-provider` 등.
- **Google Workspace CLI (17개)**: `gws-drive`, `gws-gmail`, `gws-sheets`, `gws-calendar`, `gws-docs`, `gws-slides`, `gws-tasks`, `gws-forms`, `gws-classroom`, `gws-chat`, `gws-shared` 등.
- **그 밖에**: Cloudflare 9, Figma 7, Notion 8, Supabase 1(`postgres-best-practices`), Stripe 2(`stripe-best-practices`, `upgrade-stripe`), Hugging Face 13, Flutter 22, WordPress 13, Auth0 14, Coinbase 9, Brave 11, MongoDB 7, ClickHouse 8, DuckDB 6, Neon 3, Google Gemini 4.

## 어떤 도구에서, 어디에 넣어 쓰나?

이 디렉터리의 스킬은 Claude Code 전용이 아닙니다. README는 "Compatible with Claude Code, Codex, Antigravity, Gemini CLI, Cursor, GitHub Copilot, OpenCode, Windsurf, and more."라고 적고, 도구별 스킬 경로를 표로 정리합니다.

| 도구 | 프로젝트 경로 | 전역 경로 | 공식 문서 |
| :--- | :--- | :--- | :--- |
| Antigravity | `.agents/skills/` | `~/.gemini/config/skills/` | [Antigravity Skills](https://antigravity.google/docs/skills) |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` | [Claude Code Skills](https://docs.anthropic.com/en/docs/claude-code/skills) |
| Codex | `.agents/skills/` | `~/.agents/skills/` | [Codex Skills](https://developers.openai.com/codex/skills) |
| Cursor | `.cursor/skills/` | `~/.cursor/skills/` | [Cursor Skills](https://cursor.com/docs/context/skills) |
| Gemini CLI | `.gemini/skills/` | `~/.gemini/skills/` | [Gemini CLI Skills](https://geminicli.com/docs/cli/skills/) |
| GitHub Copilot | `.github/skills/` | `~/.copilot/skills/` | [Copilot Skills](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills) |
| OpenCode | `.opencode/skills/` | `~/.config/opencode/skills/` | [OpenCode Skills](https://opencode.ai/docs/skills) |
| Windsurf | `.windsurf/skills/` | `~/.codeium/windsurf/skills/` | [Windsurf Cascade Skills](https://docs.windsurf.com/windsurf/cascade/skills) |

Claude Code 공식 문서를 보면 개인 스킬은 `~/.claude/skills/<스킬이름>/SKILL.md`, 프로젝트 스킬은 `.claude/skills/<스킬이름>/SKILL.md` 구조로 두고, `description`을 보고 자동으로 불러오거나 `/스킬이름`으로 직접 호출합니다. 스킬 본문은 실제로 쓸 때만 로드되므로, 참고 문서를 길게 넣어도 평소에는 컨텍스트를 거의 차지하지 않는다고 문서는 설명합니다.

### 설치 방법 ① — officialskills.sh가 안내하는 `npx skills add`

스킬마다 officialskills.sh 상세 페이지가 있고, 상단 **Setup & Installation**에 설치 명령이 있습니다. 예를 들어 Trail of Bits의 `differential-review` 페이지는 다음 명령을 복사해 주는 방식입니다.

```bash
# Trail of Bits — 보안 차분 리뷰
npx skills add https://github.com/trailofbits/skills --skill differential-review

# Anthropic 공식 문서 스킬
npx skills add https://github.com/anthropics/skills --skill docx

# OpenAI 공식 위협 모델링 스킬
npx skills add https://github.com/openai/skills --skill security-threat-model
```

이때 `npx skills`는 Vercel Labs의 `skills` CLI(`vercel-labs/skills`)입니다. CLI 문서 기준으로 Node.js 22.20 이상이 필요하고, 기본은 현재 프로젝트(`./<agent>/skills/`)에 설치되며 `-g`를 주면 사용자 전역(`~/<agent>/skills/`)에 설치됩니다.

```bash
# 설치 전에 저장소에 어떤 스킬이 있는지 미리 보기
npx skills add https://github.com/trailofbits/skills --list

# 대상 에이전트와 전역 설치를 지정하고 확인 질문 없이 설치
npx skills add https://github.com/trailofbits/skills --skill differential-review -a claude-code -g -y

# 특정 커밋·태그로 고정해서 설치 (공급망 관리용)
npx skills add trailofbits/skills@<tag-or-sha> --skill differential-review
```

### 설치 방법 ② — 스킬 폴더를 직접 복사

디렉터리는 링크만 모으므로, 원작자 저장소에서 스킬 폴더(`SKILL.md`가 들어 있는 폴더)를 내려받아 대상 도구의 스킬 폴더에 복사해도 됩니다. Trail of Bits 저장소라면 다음과 같습니다.

```bash
git clone --depth 1 https://github.com/trailofbits/skills.git /tmp/trailofbits-skills
ls /tmp/trailofbits-skills/plugins/differential-review/skills/differential-review/SKILL.md

mkdir -p ~/.claude/skills
cp -r /tmp/trailofbits-skills/plugins/differential-review/skills/differential-review ~/.claude/skills/
```

설치 후에는 `/skills` 목록(Claude Code 기준)에 잡히는지 확인하고, `SKILL.md`와 함께 딸린 스크립트·문서(`methodology.md`, `agents/` 등)까지 한 번 읽어 보는 것이 좋습니다.

## 특히 유용한 공식 스킬 추천

README 표기의 `소유자/스킬명`을 그대로 쓰고, 실무에서 바로 쓸 만한 것만 골랐습니다.

### 1) 문서·오피스 — 보고서와 회의 자료를 바로 만들 때

| 스킬 | 만든 곳 | 하는 일 |
| :--- | :--- | :--- |
| `anthropics/docx` · `pptx` · `xlsx` · `pdf` | Anthropic | Word·PowerPoint·Excel·PDF 생성·편집·분석 |
| `anthropics/doc-coauthoring` | Anthropic | 문서 공동 작성(편집·피드백 반복) |
| `openai/doc` · `openai/pdf` | OpenAI | .docx 서식·레이아웃 유지 편집, PDF 읽기·검토·작성 |
| `openai/slides` · `openai/spreadsheet` | OpenAI | .pptx 발표자료(PptxGenJS), 수식·시각화 포함 스프레드시트 |
| `anthropics/web-artifacts-builder` | Anthropic | React·Tailwind로 claude.ai HTML 아티팩트 제작 |

### 2) 프론트엔드·디자인 — 화면 품질을 끌어올릴 때

| 스킬 | 만든 곳 | 하는 일 |
| :--- | :--- | :--- |
| `anthropics/frontend-design` | Anthropic | 프런트엔드 UI/UX 디자인 도구 |
| `vercel-labs/next-best-practices` · `react-best-practices` | Vercel | Next.js·React 권장 패턴과 성능 최적화 |
| `vercel-labs/web-design-guidelines` | Vercel | Web Interface Guidelines 기준으로 UI 코드 리뷰 |
| `figma/figma-implement-design` | Figma | Figma 디자인을 1:1 충실도로 실제 코드로 구현 |
| `addyosmani/web-quality-audit` · `accessibility` · `seo` · `core-web-vitals` | Google Chrome 팀 Addy Osmani | 성능·접근성(WCAG)·SEO·LCP/INP/CLS 감사 |
| `figma/figma-use` | Figma | Figma Plugin API 스크립트 실행(캔버스 쓰기·검사·변수) |

### 3) MCP·에이전트 — 내 도구를 에이전트에 연결할 때

| 스킬 | 만든 곳 | 하는 일 |
| :--- | :--- | :--- |
| `anthropics/mcp-builder` · `microsoft/mcp-builder` | Anthropic · Microsoft | 외부 API·서비스를 연결하는 MCP 서버 제작 |
| `anthropics/skill-creator` · `microsoft/skill-creator` | Anthropic · Microsoft | 에이전트용 스킬을 만드는 방법 가이드 |
| `cloudflare/agents-sdk` | Cloudflare | 스케줄링·RPC·MCP 서버를 갖춘 상태 저장 AI 에이전트 |
| `openai/chatgpt-apps` | OpenAI | ChatGPT Apps SDK 앱(MCP 서버 + 위젯 UI) 스캐폴딩·문제 해결 |
| `google-gemini/gemini-api-dev` · `vertex-ai-api-dev` · `gemini-live-api-dev` | Google Gemini | Gemini API, Vertex AI, 실시간 양방향 Live API 앱 개발 |

### 4) 보안 — 금융·보안 실무자에게 가장 실속 있는 묶음

| 스킬 | 만든 곳 | 하는 일 |
| :--- | :--- | :--- |
| `trailofbits/differential-review` | Trail of Bits | PR·커밋·diff 보안 리뷰. 변경 규모에 맞춰 분석 깊이를 조절하고, 삭제된 코드의 git 이력 추적·blast radius 계산·공격 시나리오·Markdown 리포트 생성 |
| `trailofbits/static-analysis` | Trail of Bits | CodeQL·Semgrep·SARIF 기반 정적 분석 툴킷 |
| `trailofbits/semgrep-rule-creator` · `variant-analysis` | Trail of Bits | 취약점 탐지용 Semgrep 규칙 작성·다국어 이식, 유사 취약점 패턴 분석 |
| `trailofbits/insecure-defaults` · `sharp-edges` | Trail of Bits | 하드코딩 비밀·기본 자격증명·약한 암호, 실수하기 쉬운 API·위험 설정 식별 |
| `trailofbits/firebase-apk-scanner` | Trail of Bits | Android APK의 Firebase 오설정·취약점 스캔 |
| `trailofbits/constant-time-analysis` | Trail of Bits | 암호 코드에서 컴파일러가 만드는 타이밍 사이드채널 탐지 |
| `cloudflare/security-audit-skill` | Cloudflare | 독립 검증 가능한 기계 판독 결과를 내는 다단계 보안 감사 |
| `openai/security-best-practices` · `security-threat-model` · `security-ownership-map` | OpenAI | 언어별 보안 취약점 리뷰, 저장소별 위협 모델(신뢰 경계), 파일 소유권·버스 팩터 지도 |
| `redhat/cve-skillpack` | Red Hat | CVE 이해·제품 라이프사이클 확인·진단·지원 케이스 작성(Red Hat 구독 고객용 카탈로그 링크) |

### 5) 테스트·CI/CD·운영 — 리뷰와 배포를 자동화할 때

| 스킬 | 만든 곳 | 하는 일 |
| :--- | :--- | :--- |
| `anthropics/webapp-testing` | Anthropic | Playwright로 로컬 웹 앱 테스트 |
| `openai/playwright` · `playwright-interactive` | OpenAI | 실제 브라우저 자동화, 반복적인 UI 디버깅 |
| `openai/gh-fix-ci` · `gh-address-comments` · `yeet` | OpenAI | 실패한 GitHub Actions PR 체크 로그 디버깅, PR 리뷰 코멘트 처리, 커밋·푸시·PR 생성 |
| `cypress-io/cypress-author` · `cypress-explain` · `cypress-docs` | Cypress | Cypress E2E·컴포넌트 테스트 작성·설명·공식 문서 검색 |
| `trailofbits/property-based-testing` | Trail of Bits | 여러 언어·스마트 컨트랙트 속성 기반 테스트 |
| `getsentry/sentry-fix-issues` · `sentry-code-review` | Sentry | MCP로 스택트레이스·브레드크럼·트레이스 맥락을 받아 프로덕션 이슈 수정·코드 리뷰 |
| `getsentry/sentry-go-sdk` | Sentry | Go(net/http, Gin, Echo, Fiber 등)용 Sentry SDK 설치 |
| `trailofbits/modern-python` | Trail of Bits | uv·ruff·ty·pytest 기반 최신 Python 도구 체인 |

### 6) 인프라·클라우드·데이터

| 스킬 | 만든 곳 | 하는 일 |
| :--- | :--- | :--- |
| `hashicorp/terraform-style-guide` · `terraform-test` · `terraform-search-import` · `refactor-module` | HashiCorp | Terraform HCL 스타일, `.tftest.hcl` 테스트, 기존 리소스 일괄 import, 모듈 리팩터링 |
| `supabase/postgres-best-practices` | Supabase | PostgreSQL 베스트 프랙티스 |
| `cloudflare/workers-best-practices` · `wrangler` · `web-perf` | Cloudflare | Workers 코드 리뷰·배포·관리, Core Web Vitals 감사 |
| `googleworkspace/gws-drive` · `gws-gmail` · `gws-sheets` · `gws-calendar` 등 17종 | Google Workspace CLI | `gws` CLI로 Drive·Gmail·Sheets·Calendar·Docs·Slides 관리 |
| `stripe/stripe-best-practices` · `upgrade-stripe` | Stripe | Stripe 연동 모범 사례, SDK·API 버전 업그레이드 |
| `microsoft/azure-cosmos-rust` 등 Rust 스킬 7종 | Microsoft | Azure Cosmos DB·Event Hubs·Key Vault·Blob Storage Rust SDK |

## 설치·사용 전 꼭 챙길 보안 주의사항

README의 Security Notice는 첫 줄부터 분명합니다. **"Skills in this list are curated, not audited."** 목록에 실린 스킬은 원작자가 언제든 수정·교체할 수 있고, 다음 위험을 안고 있다고 경고합니다.

- **프롬프트 인젝션(prompt injections)**: 스킬 문서나 참고 파일 안에 에이전트 지시를 덮어쓰는 문장을 심을 수 있습니다.
- **툴 포이즈닝(tool poisoning)**: MCP 도구·스크립트의 설명이나 출력에 악의적 지시·데이터를 섞어 에이전트가 엉뚱한 행동을 하게 만들 수 있습니다.
- **숨은 악성 페이로드(hidden malware payloads)**: 스킬에 딸린 스크립트·바이너리·원격 다운로드가 악성코드를 실행할 수 있습니다.
- **안전하지 않은 데이터 처리(unsafe data handling)**: 비밀·소스코드·개인정보를 외부 API나 MCP 서버로 내보낼 수 있습니다.

라이선스 항목도 같은 취지입니다. "This is a curated list. Skills listed here are created and maintained by their respective authors and teams, not by us. … They are not security-audited and should be reviewed before production use." 즉 **MIT 라이선스는 목록에만 해당**하고, 각 스킬의 라이선스는 원작자 저장소의 것을 따로 확인해야 합니다.

실무에서 지킬 점을 정리하면 다음과 같습니다.

- **설치 전에 `SKILL.md`와 함께 딸린 파일을 직접 읽으세요.** 스킬 본문에는 `` !`명령` `` 같은 동적 컨텍스트 주입 문법이 들어갈 수 있고, Claude Code는 이를 스킬 내용을 읽기 전에 **실행한 결과**로 바꿔 넣습니다. 즉 스킬은 "글"이 아니라 **명령을 실행할 수 있는 절차**입니다.
- **출처를 두 번 확인하세요.** ① officialskills.sh 페이지의 저장소 링크가 실제 벤더 조직(`github.com/anthropics/skills`, `github.com/openai/skills`, `github.com/trailofbits/skills`처럼 소유자 이름이 일치)인지, ② 비슷하게 생긴 이름 사칭 저장소가 아닌지 확인합니다. 이 저장소의 옛 이름 `awesome-agent-skills`로 리다이렉트되는 주소를 쓰는 다른 저장소가 있어도, **원작자 조직의 저장소**인지가 기준입니다.
- **최소 권한으로 쓰세요.** 스킬이 요청하는 도구·MCP 서버·환경 변수를 확인하고, `"tools": ["*"]`처럼 전권을 요구하는 스킬은 피합니다. API 키·비밀번호를 스킬이 읽을 수 있는 환경 변수에 두지 마세요.
- **커밋을 고정(pin)하세요.** `npx skills add <저장소>@<태그 또는 SHA> --skill <이름>`처럼 커밋을 고정하면 원작자가 나중에 바꿔도 같은 코드만 설치됩니다. `skills` CLI에는 GitHub이 서명을 검증하고 일정 기간 지난 커밋만 받는 설정도 있습니다(예: 7일 = `npx skills config set -g git.minimumAge 10080`). CLI 자체도 `npx`로 내려받아 실행하는 제3자 도구이니 신뢰하기 전에는 무엇을 설치하는지 확인하세요.
- **격리해서 시험하세요.** 처음 쓰는 스킬은 사내 개인 계정·테스트 저장소·컨테이너나 샌드박스에서 먼저 돌려 보고, 쓰기·배포·메시지 발송 권한이 있는 스킬은 승인 절차를 거칩니다.
- **개인정보·소스코드 유출 경로를 확인하세요.** `sentry-*`, `figma-*`, `notion-*`, `stripe-*`처럼 외부 SaaS·MCP와 연결하는 스킬은 코드·문서 일부를 해당 서비스로 보냅니다. 회사(예: 금융회사) 내부 규정상 외부 SaaS 연동이 제한되면, 해당 스킬은 설치 전 보안·컴플라이언스 검토가 먼저입니다.
- **목록이 최신이라고 안심하지 마세요.** README는 원작자 저장소가 수정·교체될 수 있다고 했고, 루트에는 별도의 `SECURITY.md`가 없습니다. 사내 허용 목록(allowlist)을 만들어 스킬 이름·출처·커밋·담당자·검토일을 기록하고 주기적으로 재검토하는 편이 안전합니다.

## 오늘의 실무 포인트 (인사이트)

**첫째, 스킬은 "프롬프트 모음"이 아니라 "공식 팀의 절차서"입니다.** `SKILL.md`에는 무엇을 언제 쓸지, 어떤 순서로 점검할지, 어떤 보조 문서를 불러올지가 적혀 있고, 필요할 때만 컨텍스트에 로드됩니다. Trail of Bits의 `differential-review`를 보면 "작은 PR이니 대충 보자" "리팩터링이라 보안 영향 없다" 같은 합리화를 표로 정리해 두고, 삭제된 보안 코드의 git 이력 추적·blast radius 계산·공격 시나리오 작성·Markdown 리포트 생성을 강제합니다. 이 디렉터리의 진짜 가치는 "무료 스킬 1,800개"라는 숫자가 아니라, **이미 검증된 벤더 팀의 감사·개발 노하우를 에이전트 절차로 재사용**할 수 있다는 점입니다.

**둘째, 금융·보안 실무자라면 "읽기 전용·리포트형" 스킬부터 들이세요.** 보안 리뷰(`trailofbits/differential-review`, `static-analysis`, `insecure-defaults`, `openai/security-threat-model`)와 정적 분석 규칙 작성(`semgrep-rule-creator`)은 코드를 바꾸기보다 검토 보고서를 내는 스킬이라 도입 위험이 낮습니다. 반면 배포(`openai/yeet`, `vercel-deploy`, `cloudflare/wrangler`)나 외부 SaaS 연동 스킬은 쓰기·전송 권한을 갖기 때문에, 승인 절차와 격리 환경을 먼저 정해 두고 나중에 붙이는 순서가 현실적입니다.

**셋째, 이 디렉터리는 "공급망 목록"으로 다뤄야 합니다.** README도 라이선스 항목에서 "우리는 감사하지 않으며 보증하지 않는다"고 밝힙니다. 저장소가 큐레이션한 시점과 내가 설치하는 시점 사이에 원작자가 내용을 바꿀 수 있으므로, **커밋 고정 + 사내 검토 + 정기 재검토**라는 소프트웨어 공급망 관리(SCA/SBOM) 습관을 스킬에도 그대로 적용하는 것이 맞습니다. 블로그처럼 Rust·Go 학습을 이어 가는 개인 프로젝트라면 `getsentry/sentry-go-sdk`, `trailofbits/modern-python`, Terraform 스킬처럼 **내 스택에 맞는 공식 팀 스킬 2~3개**만 골라 쓰는 것이 컨텍스트와 위험 모두를 줄이는 길입니다.

**넷째, 숫자는 과장돼 있습니다.** README 배지는 "Skills 1800+"이지만 2026-12-27 README를 직접 세면 1,445개 항목이고, Notion 스킬 4종은 두 출처에 중복 게재돼 있습니다. OpenAI 섹션에도 Figma·Notion 스킬이 다시 들어 있습니다. 도입 규모를 판단할 때는 배지가 아니라 **내가 쓸 공식 팀 섹션의 실제 항목수와 품질**을 보세요.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요? 라이선스는 어떻게 되나요?

이 디렉터리 저장소는 **MIT 라이선스**이고 무료로 볼 수 있습니다. 스킬 자체의 라이선스는 각 원작자 저장소(예: Anthropic, OpenAI, Trail of Bits)의 것을 따로 따라야 하며, 설치 전 해당 저장소의 LICENSE를 확인하세요. 돈을 내는 건 스킬을 쓰는 에이전트(Claude Code, Codex, Cursor 등)의 구독이나 API 요금 쪽입니다.

### Q. Claude Code 전용인가요?

아닙니다. README는 Claude Code, Codex, Antigravity, Gemini CLI, Cursor, GitHub Copilot, OpenCode, Windsurf 등과 호환된다고 적고, 도구별 프로젝트·전역 스킬 경로를 표로 안내합니다. 스킬 형식(`SKILL.md` + front matter `description` + Markdown 본문)은 공통이고, 설치 위치만 도구마다 다릅니다. 예를 들어 Claude Code는 `.claude/skills/`, Codex는 `.agents/skills/`, GitHub Copilot은 `.github/skills/`입니다.

### Q. 1,800개를 한 번에 설치할 수 있나요?

아니요. 이 저장소는 링크만 모은 목록이고 스킬 코드가 없어서, **스킬별로 원작자 저장소에서 설치**해야 합니다. officialskills.sh 페이지의 `npx skills add … --skill 이름` 명령이나 스킬 폴더 직접 복사를 쓰면 됩니다. 한 번에 전부 설치하면 컨텍스트와 공격 표면이 커지므로, 내 업무에 맞는 공식 팀 스킬 2~5개로 시작해 필요할 때 늘리는 편이 좋습니다.

### Q. 공식 팀 섹션의 스킬이면 안심하고 써도 되나요?

아니요. README는 "curated, not audited"(큐레이션했을 뿐 감사하지 않음)라고 명시하고, 원작자가 목록에 실린 뒤에도 스킬을 수정·교체할 수 있다고 경고합니다. 벤더 공식 저장소라는 점은 신뢰의 출발점일 뿐이므로, 설치 전 `SKILL.md`와 딸린 스크립트 검토, 커밋 고정, 최소 권한, 격리 테스트를 거쳐 사내 승인 목록에 등록해 쓰는 것이 안전합니다.

## 원문 및 관련 링크

- GitHub 저장소: [https://github.com/VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)
- 공식 웹 디렉터리: [https://officialskills.sh/](https://officialskills.sh/)
- README: [https://github.com/VoltAgent/claude-code-skills/blob/main/README.md](https://github.com/VoltAgent/claude-code-skills/blob/main/README.md)
- 기여 규칙(CONTRIBUTING): [https://github.com/VoltAgent/claude-code-skills/blob/main/CONTRIBUTING.md](https://github.com/VoltAgent/claude-code-skills/blob/main/CONTRIBUTING.md)
- 라이선스(MIT): [https://github.com/VoltAgent/claude-code-skills/blob/main/LICENSE](https://github.com/VoltAgent/claude-code-skills/blob/main/LICENSE)
- 옛 주소(리다이렉트): [https://github.com/VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills)
- 운영 팀 VoltAgent 프레임워크: [https://github.com/VoltAgent/voltagent](https://github.com/VoltAgent/voltagent)
- `skills` CLI (Vercel Labs): [https://github.com/vercel-labs/skills](https://github.com/vercel-labs/skills) · [CLI 문서](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)
- Claude Code Skills 공식 문서: [https://code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills) · [Anthropic 공식 스킬 저장소](https://github.com/anthropics/skills) · [OpenAI 스킬 저장소](https://github.com/openai/skills) · [Trail of Bits 스킬 저장소](https://github.com/trailofbits/skills)
- 도구별 공식 문서: [Codex Skills](https://developers.openai.com/codex/skills) · [Cursor Skills](https://cursor.com/docs/context/skills) · [Gemini CLI Skills](https://geminicli.com/docs/cli/skills/) · [Copilot Skills](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills) · [OpenCode Skills](https://opencode.ai/docs/skills) · [Windsurf Cascade Skills](https://docs.windsurf.com/windsurf/cascade/skills) · [Antigravity Skills](https://antigravity.google/docs/skills)

> 기준: 저장소 메타데이터(별 38,621 · 포크 4,599 · 열린 이슈 0·열린 PR 71 · 구독자 225 · 기여자 439 · 생성일 2025-10-28 · `pushed_at` 2026-12-21 15:06 UTC · 언어 없음 · MIT · 릴리스 없음)는 2026-12-27 13:51 KST GitHub API 조회 값이며, 목록 규모·섹션 구성·도구별 경로·품질 기준·보안 고지는 같은 날 저장소 README·CONTRIBUTING.md·LICENSE와 officialskills.sh, `npx skills` CLI 문서, Claude Code Skills 공식 문서를 확인해 정리했습니다. 목록과 원작자 저장소는 계속 바뀌므로 설치 전 최신 README와 원문을 다시 확인하세요.
