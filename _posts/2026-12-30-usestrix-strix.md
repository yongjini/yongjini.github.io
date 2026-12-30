---
layout: post
title: "[오픈소스 추천] usestrix/strix — 앱 취약점을 찾아 PoC로 증명하고 수정까지 돕는 자율 AI 침투 테스트 에이전트 (★ 83,312 · Apache-2.0 · v1.8.1)"
description: "Kali Docker 샌드박스에서 스스로 정찰·공격해 취약점을 실제 PoC로 검증하는 오픈소스 AI 침투 테스트 에이전트 Strix. 멀티 에이전트 그래프, 도구·스킬 78종, LLM 설정, GitHub Actions 연동, 비용·권한·텔레메트리 주의점까지 정리합니다."
date: 2026-12-30 14:38:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "Strix", "AI보안", "침투테스트", "펜테스트", "자율에이전트"]
image:
  path: /images/strix-2026-12-30.png
  alt: "usestrix/strix 대표 이미지 — 파스텔 톤 아이소메트릭 일러스트. 웹앱을 뜻하는 방패 앞에서 돋보기를 든 흰색·라보엔더 AI 보안 로봇이 화면을 점검하고, 옆 체크리스트에는 벌레(취약점 발견)·초록 체크(검증 완료)·반창고(패치) 배지가 붙어 있으며, 점선 화살표가 방패에서 컨테이너 상자(샌드박스)와 방패·검(공격 도구), 말아 놓은 리포트로 이어지는 모습(텍스트 없음)"
permalink: /usestrix-strix-ai-pentest/
---

AI 코딩 에이전트가 코드를 쓰는 속도가 빨라질수록 "이 코드가 정말 공격당하는가?"를 확인하는 일이 새 병목이 됩니다. 정적 분석기는 의심스러운 줄을 가리키지만 실제로 악용 가능한지 증명하지 못하고, 수동 침투 테스트는 며칠에서 몇 주가 걸립니다. [usestrix/strix](https://github.com/usestrix/strix)(이하 Strix)는 이 간극을 **자율 AI 침투 테스트 에이전트**로 메우려는 오픈소스 프로젝트입니다. 저장소 한 줄 소개는 **"Open-source AI penetration testing tool to find and fix your app's vulnerabilities."** — 앱의 취약점을 찾고 고치도록 돕는 오픈소스 AI 침투 테스트 도구입니다.

README의 첫 문장은 더 공격적입니다. **"The open-source AI pentesting tool. Autonomous AI hackers that find and fix your app's vulnerabilities."** 개요 절은 어떻게 동작하는지 이렇게 씁니다. **"Strix are autonomous AI penetration testing agents that act just like real hackers — they run your code dynamically, find vulnerabilities, and validate them through actual proofs-of-concept."** — 진짜 해커처럼 코드를 실제로 실행해 보고, 취약점을 찾은 뒤 **실제 PoC(개념 증거)로 검증한다**는 것입니다.

저장소는 **2025년 8월 6일 06:28 KST**(UTC 08-05 21:28)에 만들어졌고, 이 글을 쓰는 **2026년 12월 30일 14:43 KST** 기준 별(★) **83,312개** · 포크 **9,879개** · 주 언어 **Python** · 라이선스 **Apache-2.0** · 최신 릴리스 **`v1.8.1`**입니다. 만든 곳은 GitHub 조직 `usestrix`이고, `LICENSE`의 저작권 표기는 **Copyright 2025 OmniSecure Inc.** 입니다.

이 글에서는 GitHub API와 저장소 문서(README·AGENTS.md·docs/·소스 일부)를 직접 확인한 내용을 바탕으로, Strix가 어떤 구성으로 움직이는지, Kali 샌드박스·멀티 에이전트 그래프·스킬이 각각 무엇을 맡는지, 앞서 다룬 AI 보안·코드 리뷰 오픈소스 4종과 무엇이 다른지, 그리고 설치 명령과 **허가·비용·데이터·샌드박스 권한** 주의점을 한 번에 정리합니다.

> **이미지 안내**: 맨 위 대표 이미지는 이 글을 위해 새로 만든 AI 개념 일러스트(1344×756, 텍스트·로고 없음)입니다. 저장소의 스크린샷·로고는 싣지 않았고, 본문에 인용한 문장은 짧은 인용과 출처 표시로만 사용했습니다.

## 3줄 핵심 요약

- **코드를 실행하고 PoC로 증명하는 자율 AI 침투 테스트 에이전트**: ★ **83,312** · 포크 **9,879** · `open_issues_count` **822**(열린 이슈 **315** + 열린 PR **507**) · 라이선스 **Apache-2.0** · 최신 **`v1.8.1`**(2026-12-12 04:44 KST) · Python 79.4%. 하나의 Docker(Kali Linux 기반) 샌드박스 안에서 정찰 → 공격 → PoC 검증 → 리포트까지 에이전트가 직접 이어 갑니다.
- **팀으로 움직이고, 도구와 보안 지식을 쥐고 있다**: 오케스트레이터가 `create_agent`로 서브에이전트를 만들고 `send_message_to_agent`·`wait_for_agents`로 결과를 모읍니다(에이전트 그래프). 샌드박스에는 Nuclei·SQLMap·ffuf·Subfinder·httpx·Katana·ZAP·Trivy·TruffleHog·jwt_tool 같은 실전 도구와 Caido 프록시·Playwright 브라우저가 미리 깔려 있고, 내부 스킬 문서 **78개**(취약점 30·도구 13·기술 7·프레임워크 5 등)를 최대 5개씩 프롬프트에 주입합니다. 모델은 LiteLLM으로 **100개 이상 제공자**를 붙이며 추천은 GLM-5.3(`vercel_ai_gateway/zai/glm-5.3` 또는 `openrouter/z-ai/glm-5.3`)입니다.
- **강력한 만큼 경계는 직접 확인해야 한다**: 로컬 소스 폴더는 샌드박스에 **읽고 쓰기 가능**으로 그대로 마운트되고, 네트워크 범위(scope)는 **시스템 프롬프트 규칙**입니다. 위험 동작에 대한 사람 승인(`STRIX_ACTION_APPROVALS`)은 **기본 꺼짐**이고 LLM 판정 방식입니다. 텔레메트리(PostHog·Scarf)는 **기본 켜짐**(`STRIX_TELEMETRY=0`으로 끔), 코드는 모델 제공자에게 전송됩니다. README는 **허가받은 대상에만 실행하라**고 경고합니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [usestrix/strix](https://github.com/usestrix/strix) · 기본 브랜치 `main` · **2025-08-06 06:28 KST** 생성 · 저장소 크기 **20,605 KB**(약 20.1 MB) · 파일 **579개** + 디렉터리 94개(트리 673항목) · GitHub 주제 **20개**(`ai-penetration-testing`, `ai-pentesting`, `ai-security`, `bug-bounty`, `cybersecurity-tools`, `ethical-hacking`, `llm-security`, `offensive-security`, `pentest`, `red-teaming`, `security-automation` 등) · Discussions 없음 · 홈페이지 [strix.ai](https://strix.ai) |
| 별 · 포크 · 이슈 | ★ **83,312** · 포크 **9,879** · 구독자 **323** · `open_issues_count` **822** = **열린 이슈 315 + 열린 PR 507** · 이슈 누적 **540**(열린 315 + 닫힌 225) · PR 누적 **1,477**(열린 507 + 닫힌 970, 그중 병합 **581**) · 기여자 REST API **82명**(익명 항목 2개 포함 84) — 2026-12-30 14:43 KST GitHub API 조회 |
| 릴리스 · 커밋 | 릴리스 **33개**·태그 **34개**(숫자만 다른 옛 태그 `0.6.0` 1개 포함) · 첫 공개 릴리스 `v0.3.1`(2025-11-01) → `v0.4.0`(2025-11-25) → `v0.8.3`(2026-03-23) → `v1.0.0`(2026-05-26) → `v1.7.1`(2026-11-10) → `v1.8.0`(2026-12-01 01:36 KST) → **`v1.8.1`**(2026-12-12 04:44 KST, UTC 12-11 19:44) · 커밋 **1,112개** · 브랜치 **387개** · 최신 `main` 커밋 `0477eb6`(2026-12-30 01:18 KST, "fix(resume): verify restored mounts and keep run records read-only (#1888)") · `pushed_at` 2026-12-30 10:21 KST · 최근 7일 커밋 2개, 최근 14일 21개 · PyPI `strix-agent` **1.8.1**(배포 이력 52개 버전) |
| 언어 · 라이선스 | **Python 3,433,866 B(79.43%)** · Go 454,254 B(10.51%) · TypeScript 336,288 B(7.78%) · Jinja 1.24% · Shell 0.46% · Dockerfile 0.34% · CSS·Makefile·HTML 소량 · **Apache-2.0**(`LICENSE` 11,345 B, "Copyright 2025 OmniSecure Inc." · `NOTICE`·`SECURITY.md` 파일은 저장소 루트에 없음) |
| 요구 사양 | **Docker 실행 중** · LLM API 키(또는 ChatGPT 구독 로그인, 또는 Ollama 같은 로컬 모델) · 소스 설치 시 Python **3.12 이상** · 공식 단일 바이너리: **linux-x86_64 · linux-arm64 · macos-arm64 · macos-x86_64 · windows-x86_64** · 샌드박스 이미지 기본값 `ghcr.io/usestrix/strix-sandbox:1.4.2` |
| 실행 방식 | ① **오픈소스 CLI**(무료·로컬 Docker·내 LLM 키) ② **Strix Cloud**(`app.strix.ai`, Docker·키 불필요, 유료 크레딧) ③ **Enterprise**(SSO·컴플라이언스 리포트·VPC/셀프호스팅·BYOK) · CLI 하위 명령 `strix view`·`strix auth`·`strix cloud`·`strix completions` |
| 지원 대상 | 로컬 코드 디렉터리 · GitHub 저장소 URL · 라이브 웹앱 URL · 도메인·IP · **API 스펙 파일**(OpenAPI/Swagger·Postman 컬렉션) · `postman://` 컬렉션 ID · `--target-list` 파일로 다중 대상 |
| 규모 | 에이전트 도구: 에이전트 그래프 6종(`create_agent` 등) + 프록시·브라우저·셸·파일·Python·웹 검색·노트·위협 모델·커버리지·리포트·MCP 브리지 · 샌드박스 사전 설치 도구 20종 이상 · **내부 스킬 78개**(11개 분류) · **코딩 에이전트용 스킬 9개**(`npx skills add usestrix/strix`) · 스캔 모드 3종(`quick`·`standard`·`deep`) |
| 벤치마크 | [XBEN](https://github.com/usestrix/benchmarks/tree/main/XBEN) 104개 웹 보안 챌린지(CTF 형식)에서 **96%(100/104)** 블랙박스 성공 — 단, 저장소 README에 적힌 것은 **`v0.4.0` 기준**이고 평균 풀이 약 19분·100개 총비용 약 **$337**입니다. 벤치마크 하네스는 별도 저장소 [usestrix/benchmarks](https://github.com/usestrix/benchmarks)(★ 29)에 있습니다 |
| 만든 곳 | GitHub 조직 [usestrix](https://github.com/usestrix)(법인명 OmniSecure, Inc. — GitHub 조직 생성 2024-11-07 · 외부 기업정보 기준 2025년 설립) · 공동 창업자 Ahmed Allam·Alex Schapiro(외부 기업정보 기준) · GitHub 최다 기여 계정 `0xallam`(680커밋) · 공식 사이트 [strix.ai](https://strix.ai) · 문서 [docs.strix.ai](https://docs.strix.ai) · X [@strix_ai](https://x.com/strix_ai) · [Discord](https://discord.gg/strix-ai) |

> **숫자 이야기**: `open_issues_count` **822**는 이슈 822개가 아니라 **열린 이슈 315 + 열린 PR 507**의 합입니다(GitHub은 PR도 이슈로 셉니다). 이슈보다 PR 큐가 훨씬 길어서 **열린 PR이 열린 이슈의 1.6배**이고, 누적 PR 1,477개 중 병합은 581개(39.3%)입니다. 최근 PR 번호는 `#2113`(2026-12-29, Android Frida 런타임 계측 도구)까지 올라와 있습니다.
>
> **기여자 82명, 그러나 중심은 스타트업 팀**: REST API 기준 `0xallam` **680커밋** · `bearsyankees` 99 · `devin-ai-integration[bot]` 67 · `yoni-at-strix` 60 · `ian-at-strix` 58 · `dependabot[bot]` 24 · `seanturner83` 7 · `octovimmer` 5 순입니다. 상위 기여자 여럿이 `-at-strix` 계정이고, 봇과 함께 커뮤니티 PR도 꾸준히 들어옵니다. v1.8.1 릴리스 노트에는 신규 기여자 `aneesh-at-strix`가 올라 있습니다.
>
> **릴리스 33개, 최근에는 한 달에 한두 번쯤**: 0.x 시기(2025-11~2026-03)에 자주 끊었다가, 2026-05-26 `v1.0.0` 이후 `v1.7.1`(11-10) → `v1.8.0`(12-01) → `v1.8.1`(12-12)로 간격이 길어졌고 `main`은 계속 활발합니다. 최신 커밋 `0477eb6`은 재개(resume) 시 복원된 마운트를 재검증하고 실행 기록을 읽기 전용으로 유지하는 보안 수정입니다.
>
> **별 수는 분 단위로도 움직입니다**: 2026-12-30 14:36 KST ★ 83,310 → 14:43 KST ★ 83,312. 위 모든 숫자는 2026-12-30 14:43 KST 스냅샷이며 이후 달라질 수 있습니다.

## 프로젝트 소개: "스캐너가 아니라, 실제로 공격해 증명하는 에이전트"

### 누가 만들었나 — 샌프란시스코의 오픈코어 보안 스타트업

Strix는 GitHub 조직 `usestrix`가 공개한 프로젝트이고, 라이선스 파일에는 **Copyright 2025 OmniSecure Inc.** 라고 적혀 있습니다. `LICENSE`와 저장소만 보면 법인명이 OmniSecure, Inc.이고 제품·사이트 이름이 Strix입니다. 외부 기업 정보(PitchBook·LinkedIn 등)에 따르면 2025년 설립, 샌프란시스코 소재, 공동 창업자 Ahmed Allam·Alex Schapiro, 2026년 6월 시드 670만 달러 조달로 소개되지만, 이 글의 핵심 근거는 어디까지나 저장소와 공식 문서입니다.

오픈소스 CLI는 무료(Apache-2.0)이고, 같은 회사가 유료 관리형 플랫폼을 함께 운영하는 **오픈코어** 구조입니다. 저장소 README는 실행 방법을 셋으로 나눕니다.

| 방식 | 비용·전제 | 무엇이 들어 있나 |
| :--- | :--- | :--- |
| **오픈소스 CLI** | 무료 · Docker 실행 · 내 LLM API 키 | 로컬에서 풀 기능 스캔, 결과 파일은 `strix_runs/<run-name>`에 저장 |
| **Strix Cloud** (`app.strix.ai`) | 유료 크레딧 · Docker·키·설치 불필요 | 검증된 발견과 PoC, 원클릭 오토픽스 PR, 지속 스캔, GitHub·GitLab·Slack·Jira·Linear 연동 |
| **Enterprise** | 별도 계약 | SSO(SAML/OIDC), SOC 2·ISO 27001·PCI DSS용 리포트, VPC·셀프호스팅, BYOK, SLA |

공식 가격 페이지(2026-12-30 확인) 기준으로 Cloud는 **Pro 플랜 개발자당 월 $29**(PR 보안 리뷰 개발자당 월 50회 포함, 초과 시 건당 $1, `/deep` 리뷰는 3건 차감)에 **펜테스트는 별도 과금**입니다. 1회성 펜테스트는 **$100~$400**, "1 크레딧 = $1"이라고 적혀 있고, AGENTS.md에는 소스 전용 코드 리뷰가 **60 크레딧부터** 시작한다고 쓰여 있습니다. **공개 오픈소스 저장소는 무료**라고 가격 페이지가 안내합니다. 오픈소스 CLI만 쓸 때는 이 비용이 전혀 들지 않고, 대신 LLM 제공자 API 요금을 내게 됩니다.

### 하는 일 — 네 가지 용도

README는 Strix의 용도를 넷으로 정리합니다.

1. **애플리케이션 보안 테스트**: 앱의 중요한 취약점을 찾아 실제로 악용 가능한지 검증합니다.
2. **빠른 침투 테스트**: 몇 주 대신 몇 시간 안에 침투 테스트와 컴플라이언스용 리포트를 만듭니다.
3. **버그 바운티 자동화**: 버그 바운티 조사를 자동화하고 보고용 PoC를 만듭니다.
4. **CI/CD 통합**: 파이프라인에서 돌려 취약한 코드가 프로덕션에 도달하기 전에 막습니다.

README는 정적 분석 도구의 **거짓 양성(false positives)**과 수동 침투 테스트의 **오버헤드**를 Strix가 줄인다고 주장합니다. 문장을 그대로 옮기면 **"Built for developers and security teams who need fast, accurate security testing without the overhead of manual pentesting or the false positives of static analysis tools."** 실제로 어떤 주장인지는 뒤의 주요 기능과 벤치마크 절에서 따져 보겠습니다.

### 한 줄로 무엇이 다른가 — "동적 실행 + PoC 검증"

Strix의 차별점은 세 가지 행동을 한 에이전트 루프 안에서 한다는 점입니다.

- **동적으로 실행한다**: 소스만 읽는 게 아니라, 샌드박스 안에서 대상 앱·API·저장소를 실제로 띄우거나 겨냥해 요청을 보냅니다.
- **PoC로 검증한다**: 의심스러운 입력 하나를 찾고 끝내지 않고, 재현 가능한 개념 증거(스크립트·요청·응답)를 만들어 실제로 통하는지 확인합니다.
- **고치도록 돕는다**: 발견마다 재현 절차와 수정 안내를 붙여 리포트를 만들고, 클라우드에서는 패치 PR까지 이어 갑니다. 오픈소스 쪽에서는 `fix-security-vulnerabilities-with-strix` 스킬로 코딩 에이전트가 수정과 재검증을 이어 갑니다.

## 주요 기능과 아키텍처

### 1. 실행 골격 — CLI/TUI → 에이전트 → Docker 샌드박스

Strix를 처음 실행하면 `strix.ai/install` 스크립트가 단일 실행 파일을 `~/.strix/bin`에 내려받고, 첫 스캔 때 Docker 샌드박스 이미지를 자동으로 받습니다. 스캔이 도는 동안 흐름은 이렇습니다.

| 계층 | 구성 요소 | 하는 일 |
| :--- | :--- | :--- |
| 진입점 | `strix` CLI · TUI · `strix view` · `strix cloud` · `strix auth` | 대상·모드·예산을 받아 실행하거나, 저장된 실행 결과를 로컬 대시보드로 엽니다 |
| 에이전트 런타임 | Python 프로세스 + [openai-agents](https://github.com/openai/openai-agents-python) SDK(`openai-agents[litellm]`) | 오케스트레이터(루트) 에이전트와 서브에이전트를 만들고 대화·도구 호출을 조율합니다 |
| 샌드박스 | Docker 컨테이너 (`ghcr.io/usestrix/strix-sandbox:1.4.2`, Kali Linux rolling 기반) | 셸·보안 도구·Caido 프록시·Playwright 브라우저가 사는 실제 작업장. 컨테이너 안에서는 `pentester` 계정으로 실행됩니다 |
| 결과 | `strix_runs/<run-name>/` | 리포트·취약점 문서·JSON·SARIF·실행 기록을 디스크에 남깁니다 |

샌드박스는 평범한 컨테이너가 아닙니다. 소스(`strix/runtime/docker_client.py`)를 보면 이런 설정이 들어 있습니다.

- **`NET_ADMIN`·`NET_RAW` 권한 추가** — `nmap -sS` 같은 로우 소켓 도구를 쓰기 위해서입니다.
- **`extra_hosts`에 `host.docker.internal: host-gateway`** — 에이전트가 내 컴퓨터에서 띄운 앱에 접근할 수 있게 합니다.
- **로컬 소스 디렉터리를 바인드 마운트** — 기본이 **읽고 쓰기**입니다. 공식 CLI 문서도 **"로컬 디렉터리는 샌드박스에 실시간으로 마운트되며 쓰기 가능하다. 에이전트가 실제 파일을 고친다(`.git` 제외). 먼저 커밋하거나 스태시해 두라"**고 경고합니다.
- **리소스 상한은 선택** — `STRIX_SANDBOX_MEM_LIMIT`·`STRIX_SANDBOX_SHM_SIZE`·`STRIX_SANDBOX_CPUS`·`STRIX_SANDBOX_PIDS_LIMIT`을 주면 cgroup 상한이 걸리고, 안 주면 Docker 기본값(무제한)입니다. 컨테이너 로그 크기 상한은 기본으로 켜져 있습니다.

### 2. 샌드박스에 깔린 도구 — "침투 테스터의 작업대"를 통째로

Strix는 새 도구를 스스로 짜서 쓰는 대신, 전문 침투 테스터가 쓰는 도구를 미리 설치해 둔 Kali 기반 컨테이너에서 돌립니다. [docs/tools/sandbox.mdx](https://github.com/usestrix/strix/blob/main/docs/tools/sandbox.mdx) 기준으로 주요 도구는 이렇습니다.

| 분류 | 대표 도구 |
| :--- | :--- |
| 정찰 | Subfinder(서브도메인), Naabu(포트 스캔), httpx(HTTP 프로빙), Katana(크롤링), ffuf(웹 퍼징), Nmap(네트워크·서비스 탐지) |
| 웹 테스트 | Arjun(파라미터 발견), Dirsearch(디렉터리 브루트포스), wafw00f(WAF 지문), GoSpider |
| 자동 스캐너 | **Nuclei**(템플릿 취약점 스캔), **SQLMap**(SQL 인젝션), Wapiti, OWASP **ZAP** |
| 자바스크립트 분석 | JS-Snooper, jsniper, Retire.js(취약 JS 라이브러리), ESLint, js-beautify, JSHint |
| 소스 인지(화이트박스) | **Opengrep**(빠른 SAST·커스텀 룰), ast-grep(`sg`), Tree-sitter, Bandit(Python) |
| 비밀 탐지 | **TruffleHog**(코드·히스토리의 비밀), Gitleaks |
| 인증 테스트 | jwt_tool(JWT 공격), Interactsh(아웃오브밴드 상호작용 탐지) |
| 컨테이너·공급망 | Trivy(파일시스템·컨테이너 취약점, 설정 오류, 비밀, 라이선스) |
| 프록시·브라우저 | **Caido**(HTTP 가로채기·재전송), **Playwright**(헤드리스 브라우저) |

이 외에 에이전트는 **Python 런타임**을 써서 직접 익스플로이트 스크립트를 쓰고 실행할 수 있고, **파일 편집 도구**(`apply_patch`)로 소스를 읽고 고칠 수 있으며, **웹 검색**(Exa 우선, Perplexity 대체)으로 OSINT·취약점 조사를 합니다. 저장소 안 `containers/opengrep-rules/`에는 GitHub Actions 공급망 룰(액션을 커밋 SHA에 고정했는지) 같은 커스텀 SAST 룰도 들어 있습니다.

### 3. 에이전트가 쓰는 도구 — 프록시·브라우저·노트·리포트·MCP

사람이 터미널에서 명령을 고르듯, 에이전트는 상황에 맞는 도구를 스스로 고릅니다. [docs/tools/overview.mdx](https://github.com/usestrix/strix/blob/main/docs/tools/overview.mdx)와 소스(`strix/tools/`)를 보면 도구는 대략 이렇게 나뉩니다.

| 도구 묶음 | 하는 일 |
| :--- | :--- |
| HTTP 프록시 (`proxy/`) | Caido 기반 요청·응답 가로채기, 재전송, 기록 검색 |
| 브라우저 (`agent_browser`) | Playwright 크롬 자동화. XSS·CSRF·클릭재킹·인증 우회 흐름을 브라우저로 확인 |
| 셸·파일·Python | 샌드박스 셸 명령, 파일 읽기·수정, PoC 스크립트 실행 |
| 웹 검색 (`web_search`) | Exa(`EXA_API_KEY`) 또는 Perplexity(`PERPLEXITY_API_KEY`)로 실시간 조사. `web_get_contents`는 페이지 전문을 가져옵니다 |
| 사고·계획 | `think`, `todo`, `threat_model`(위협 모델 작성), `coverage`(테스트한 표면 기록), `notes`(발견 노트) |
| 검증·기록 | `test_objects`(테스트가 만든 객체 등록), `view_image`, `wait_for_user`(사용자에게 물어보기) |
| 리포트 | `reporting` — CVSS 점수·OWASP 분류·재현 절차가 붙은 취약점 보고서 생성 |
| 스킬 로더 | `load_skill` — 필요한 보안 지식 팩을 대화 중에 불러옵니다 |
| MCP 브리지 | 내가 연결한 MCP 서버의 도구를 `list_mcps`·`search_mcp_tools`·`get_mcp_tool_schema`·`call_mcp`로 발견·호출 |
| 에이전트 그래프 | `create_agent`·`send_message_to_agent`·`wait_for_agents`·`view_agent_graph`·`stop_agent`·`agent_finish` |

### 4. 멀티 에이전트 그래프 — `create_agent`로 분화하는 팀

Strix는 하나의 똑똑한 에이전트가 아니라 **에이전트 팀**입니다. 루트(오케스트레이터) 에이전트가 목표를 쪼개고, 필요한 곳에 **서브에이전트를 만들어** 병렬로 조사하게 합니다.

- **분화**: `create_agent(task=..., name=..., skills=[...])` — 서브에이전트마다 새 컨텍스트 창과 맡은 작업·스킬이 주어집니다.
- **협업**: `send_message_to_agent`로 메시지를 주고받고, `wait_for_agents`로 결과를 기다리며, `view_agent_graph`로 현재 팀 구성을 봅니다.
- **정리**: `stop_agent`로 멈추고, 서브에이전트는 `agent_finish`로, 루트는 `finish_scan`으로 작업을 끝냅니다.
- **한도**: `--max-turns`(기본 **500**)은 에이전트 **각각**에 적용되고, `--max-budget`(USD)은 루트와 모든 서브에이전트를 합산한 **총액**입니다. 예산에 가까워지면 루트는 70%·85%·95%, 서브에이전트는 75%·80%·85%에서 마무리 경고를 받고, 서브에이전트는 90%에서 먼저 멈춰 남은 10%를 루트의 최종 리포트용으로 남깁니다.

README는 이 구조를 "Graph of Agents"라 부르며 **"정보 정찰·익스플로잇·사후 익스플로잇을 맡는 전문화된 AI 에이전트"**, **"에이전트들이 발견을 공유하고 취약점을 연쇄(chain)시키며 레드팀처럼 협업"**한다고 설명합니다. `strix view` 대시보드에는 이 에이전트 팀의 **실시간 그래프**가 표시됩니다.

### 5. 스킬 78개 — LLM의 얕은 보안 지식을 깊게 채우는 문서 팩

Strix의 스킬은 **에이전트 프롬프트에 주입되는 보안 지식 문서**입니다(≈ Markdown + YAML frontmatter). 저장소 `strix/skills/`에 **78개**(README 제외)가 들어 있고, 에이전트를 만들 때 관련도 높은 **최대 5개**를 골라 넣습니다. 분류별 개수는 이렇습니다.

| 분류 | 개수 | 예시 |
| :--- | ---: | :--- |
| `vulnerabilities` | 30 | `authentication_jwt`(JWT 공격), `idor`, `sql_injection`, `xss`, `ssrf`, `rce`, `business_logic`, `race_conditions`, `semantic_confusion`, `llm_prompt_injection`, `agentic_system_security`, `browser_security` |
| `tooling` | 13 | `nmap`, `nuclei`, `httpx`, `ffuf`, `subfinder`, `naabu`, `katana`, `sqlmap`, `opengrep`, `hurl`, `hypothesis`, `python` |
| `technologies` | 7 | `supabase`, `firebase`, `auth0`, `grafana_prometheus`, `llm_applications`, `electron_desktop_apps`, `active_directory` |
| `frameworks` | 5 | `fastapi`, `nextjs`, `django`, `nestjs`, `springboot` |
| `analysis` | 4 | `source_aware_discovery`, `counterevidence`, `severity_calibration`, `fix_verification` |
| `cloud` | 4 | `aws`, `azure`, `gcp`, `kubernetes` |
| `custom` | 4 | `api_spec_testing`, `dependency_cve_scanning`, `npx_confusion`, `source_aware_sast` |
| `scan_modes` | 4 | `quick`, `standard`, `deep`, `diff` |
| `reconnaissance` | 3 | `asset_discovery`, `internal_network`, `infrastructure_lifecycle` |
| `coordination` | 2 | `root_agent`, `source_aware_whitebox` |
| `protocols` | 2 | `graphql`, `oauth` |

`--skills idor,mass_assignment,custom/my_method`처럼 스캔 전에 스킬을 강제로 넣을 수 있고, `--skills-dir`·`STRIX_SKILLS_DIR`로 내가 만든 스킬을 추가하거나 같은 경로의 내장 스킬을 덮어쓸 수 있습니다.

또 하나, **코딩 에이전트용 스킬 9개**가 저장소 루트 `skills/`에 따로 있습니다. `npx skills add usestrix/strix`로 설치하며, Claude Code·Cursor·Codex 같은 SKILL.md 호환 에이전트가 Strix를 호출해 펜테스트를 돌리고, 발견을 고치고, CI 스캔을 붙이도록 안내합니다: `penetration-testing-with-strix`, `web-app-penetration-testing`, `api-security-testing`, `owasp-top-10-testing`, `application-security-testing`, `find-security-vulnerabilities-in-code`, `fix-security-vulnerabilities-with-strix`, `ci-security-scanning-with-strix`, `managed-pentesting-with-strix`.

### 6. 세 가지 스캔 모드 — `quick`·`standard`·`deep`

| 모드 | 예상 시간 | 동작 | 맞는 상황 |
| :--- | :--- | :--- | :--- |
| `quick` | 몇 분 | 빠르게 뻔한 취약점을 확인 | PR마다, 빠른 스모크 테스트 |
| `standard` | 30분~1시간 | 루틴 보안 검토. 화이트박스에서는 소스 인지 매핑·정적 트리아지로 동적 검증 대상을 우선순위화 | 정기 점검, 릴리스 전 확인 |
| `deep` (기본값) | 1~4시간 | 모서리 사례·연쇄 취약점·복잡한 공격 경로까지 탐색. 화이트박스에서는 `opengrep`·AST 구조 검색·비밀·공급망 검사로 넓게 트리아지한 뒤 상위 후보를 동적으로 검증 | 종합 감사, 프로덕션 직전 검토, 버그 바운티 |

CI에서 헤드리스(`-n`)로 돌릴 때는 PR을 감지하면 `quick` 스캔이 **변경 파일(diff) 범위**로 자동 축소됩니다. 이 동작은 `--scope-mode`(`auto`·`diff`·`full`)와 `--diff-base origin/main`으로 제어하며, diff 기준점을 찾으려면 전체 히스토리가 필요하므로 GitHub Actions에서 `fetch-depth: 0`을 권합니다.

### 7. 모델 — LiteLLM으로 100개 이상, 로컬 모델도

Strix는 [LiteLLM](https://docs.litellm.ai/docs/providers)으로 모델을 붙입니다. `STRIX_LLM`에 `제공자/모델` 형식을, `LLM_API_KEY`에 키를 넣고, 로컬 모델이면 `LLM_API_BASE`를 더합니다. 설정은 `~/.strix/cli-config.json`에 자동 저장됩니다.

README가 추천하는 모델은 이렇습니다.

| 모델 | LiteLLM 식별자 | 비고 |
| :--- | :--- | :--- |
| Z.ai GLM-5.3 (Vercel AI Gateway) | `vercel_ai_gateway/zai/glm-5.3` | **README 추천 1순위** |
| Z.ai GLM-5.3 (OpenRouter) | `openrouter/z-ai/glm-5.3` | README 추천 |
| DeepSeek V4.1 Flash | `openrouter/deepseek/deepseek-v4.1-flash-1017` | |
| DeepSeek V4 Pro | `deepseek/deepseek-v4-pro` | |
| Moonshot Kimi K3.1 Pro | `moonshot/kimi-k3.1-pro` | |
| OpenAI GPT-6.1 Sol | `openai/gpt-6.1-sol` | **Daybreak** 사이버 접근 프로그램 필요 |
| Anthropic Claude Opus 5.5 | `anthropic/claude-opus-5-5` | **CVP**(Cyber Verification Program) 접근 필요 |
| Google Gemini 4 Argon | `vertex_ai/gemini-4-argon` | **Fairwind** 프로그램 접근 필요 |

문서가 강조하는 점은 **최신 프런티어 모델은 보안 테스트용 사이버 접근 프로그램 승인이 필요하다**는 것입니다(OpenAI Daybreak, Anthropic CVP, Google Fairwind). 그래서 문서의 빠른 시작 예시는 추천 모델 GLM-5.3로 바로 시작합니다. 한편 문서에는 OpenAI·Anthropic·Google Vertex·AWS Bedrock·Azure OpenAI·OpenRouter·로컬 모델 가이드가 모두 있습니다.

- **로컬 모델**: `STRIX_LLM="ollama/llama4"`, `LLM_API_BASE="http://localhost:11434"`처럼 Ollama·LM Studio·OpenAI 호환 서버를 붙입니다. 다만 열린 이슈 중에는 로컬 모델에서 JSON 오류·도구 호출 실패를 보고한 사례(#580)와 컨텍스트 관리 안내(#286)가 있어, 클라우드 모델만큼 매끄럽지 않습니다.
- **ChatGPT 구독 로그인**: API 키 대신 `strix auth login chatgpt` 후 `STRIX_LLM="chatgpt/gpt-5.4"`로 Plus/Pro 구독을 쓸 수 있습니다. `strix auth status`로 상태를 봅니다.
- **역할별 모델**: `STRIX_EFFORT_LLMS`로 루트는 큰 모델, 서브에이전트는 작은 모델처럼 effort 수준별 모델을 나눌 수 있습니다(`STRIX_MODEL_CONNECTIONS`로 다른 연결을 줄 수도 있음). 중복 발견 판정은 `STRIX_DEDUPE_MODEL`(기본은 루트 모델)이 맡습니다.

### 8. 결과물 — 리포트·SARIF·`run.json`·로컬 뷰어

스캔은 실행하면서 결과를 디스크에 계속 씁니다. 실행 하나의 산출물은 `strix_runs/<run-name>/` 아래에 모입니다.

| 산출물 | 내용 |
| :--- | :--- |
| `penetration_test_report.md` | 최종 침투 테스트 리포트 |
| `vulnerabilities/*.md` · `vulnerabilities.json` | 취약점별 문서와 구조화 목록(심각도·재현·영향·수정 안내) |
| `findings.sarif` | SARIF 2.1.0 — 코드 스캐너·코드 스캐닝(GitHub Code Scanning)에 붙일 수 있는 형식 |
| `run.json` | 실행 상태(`status`), 모델 사용량·비용(`llm_usage.cost`), 예산 대비 지출 |
| `events.jsonl` | 로컬 실행 텔레메트리(이벤트 로그) |

헤드리스 모드는 **종료 코드**로 결과를 신호합니다: `0` 취약점 없음(또는 `--fail-on` 기준 미만), `1` 실행 오류, `2` 취약점 발견. `--fail-on high`처럼 심각도 문턱을 주면 그 이상만 빌드 실패로 처리하고, 문턱 미만 발견은 리포트에 남되 종료 코드는 0입니다. 종료 코드 0이어도 `run.json`의 `status`와 비용을 확인하라는 안내가 AGENTS.md에 있습니다.

**로컬 뷰어**는 명령 한 줄로 열립니다.

```bash
strix view                 # 가장 최근 실행
strix view my-run-name     # 이름으로 특정 실행
strix view --host 0.0.0.0 --port 8080 --no-open
```

README는 "결과는 디스크에 있고, UI는 미리 빌드돼 포함되며, 아무것도 기계 밖으로 나가지 않는다"고 설명합니다. 뷰어에는 개요(심각도 분포), 취약점 목록, **에이전트 그래프 실시간 맵**, 실행 중인 스캔에 지시를 보내는 **조종(Steering)**, 과거 실행 기록이 있습니다. 다만 과거 실행 목록 잠금 해제와 이메일 리포트 전송은 **이메일 인증을 거쳐 Strix 릴레이를 사용**하고, 화면에 Pro(클라우드) 안내도 붙어 있습니다(뒤의 주의사항에서 설명).

### 9. CI/CD · 코딩 에이전트 · MCP 연동

**GitHub Actions**는 README에 드는 가장 짧은 예시가 그대로 CI 워크플로가 됩니다. PR마다 `quick`으로 돌리고 취약점이 있으면 잡이 실패합니다.

{% raw %}
```yaml
name: strix-penetration-test

on:
  pull_request:

jobs:
  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 0

      - name: Install Strix
        run: curl -sSL https://strix.ai/install | bash

      - name: Run Strix
        env:
          STRIX_LLM: ${{ secrets.STRIX_LLM }}
          LLM_API_KEY: ${{ secrets.LLM_API_KEY }}
        run: strix -n -t ./ --scan-mode quick --fail-on high
```
{% endraw %}

GitLab CI·Jenkins·CircleCI 예시도 [docs/integrations/ci-cd.mdx](https://github.com/usestrix/strix/blob/main/docs/integrations/ci-cd.mdx)에 있고, 모든 CI 플랫폼에서 **Docker 접근이 필요**합니다. Docker Compose로 띄운 로컬 앱을 블랙박스로 스캔하려면 두 컨테이너를 같은 Docker 네트워크에 묶고 `STRIX_DOCKER_SANDBOX_NETWORK`를 지정합니다(샌드박스는 호스트의 `/etc/hosts`를 읽지 않으므로 네트워크 별칭을 씁니다).

**코딩 에이전트**는 `npx skills add usestrix/strix`로 스킬 9개를 받아 로컬 CLI나 클라우드를 호출합니다. **MCP 서버**는 `~/.strix/mcp-servers.json`에 `stdio` 또는 `http` 항목을 적으면 스캔 중 에이전트가 그 도구를 쓸 수 있습니다 — 데이터베이스 스키마·권한 정책을 직접 읽거나, 배포 설정·환경 변수 이름, 이슈 트래커의 기존 위험, 로그로 공격이 실제로 들어갔는지 확인하는 용도입니다. 외부 서버 도구는 `<name>_<tool>`처럼 이름 공간이 붙고, `allowed_tools`로 허용 도구를 좁힐 수 있습니다.

### 10. 안전·통제 장치 — 무엇이 실제로 막고, 무엇은 설계상 막지 않는가

Strix는 "공격하는 AI"인 만큼 통제 장치를 어디에 두었는지가 중요합니다. 소스와 문서로 확인한 그대로 정리하면 이렇습니다.

| 장치 | 실제 상태 |
| :--- | :--- |
| **Docker 샌드박스 격리** | 셸·보안 도구가 샌드박스 안에서 돕니다. `NET_ADMIN`·`NET_RAW` 권한이 붙고 `host.docker.internal`로 내 호스트에 닿을 수 있습니다. 로컬 소스는 **쓰기 가능 마운트**. Docker 자체가 경계이므로 호스트 Docker 데몬 권한이 있는 사용자와 같은 수준으로 보아야 합니다 |
| **스코프(대상 범위)** | 대상은 CLI `--target`과 에이전트 **시스템 프롬프트**(`scope.jinja`)로 주어집니다. 문서·소스에서 이그레스(egress) 프록시처럼 호스트를 결정론적으로 강제하는 장치는 확인되지 않았습니다. 프롬프트는 "사용자가 정의한 범위가 전부이고, 사용자만 범위를 바꿀 수 있다"고 못박습니다 |
| **위험 동작 승인** | `STRIX_ACTION_APPROVALS`로 켜는 선택 기능(기본 **꺼짐**). `exec_command`·`write_stdin`·`repeat_request`·`call_mcp`·`apply_patch`를 **LLM 판사**가 보고, `ask` 모드에서 사람 승인을 기다립니다(제한 시간 300초, 시간 초과 시 기본 `block`). 코드 주석은 이 장치가 **"실수하는 에이전트를 겨냥한 것이지 적대적 에이전트를 가두는 경계가 아니다"**라고 스스로 밝힙니다 |
| **예산·턴 한도** | `--max-budget`(USD 총액), `--max-turns`(에이전트당 기본 500). 둘 다 선택 사항이며, 안 주면 예산 상한이 없습니다 |
| **CI 게이트** | `-n` + `--fail-on` + 종료 코드 `2`. `--scope-mode diff`로 변경분만 |

즉 Strix의 안전은 **"허가된 자산·격리된 테스트 환경에서만 사람이 통제해 돌린다"**는 전제 위에 서 있습니다. 신뢰할 수 없는(적대적인) 입력을 만지는 환경에서 "샌드박스가 알아서 막아 주겠지"라고 기대할 구조는 아닙니다. 이 점은 뒤의 비교 절에서 다른 도구들과 비교해 다시 짚습니다.

## 기존 AI 보안·침투 테스트 오픈소스 비교

이 블로그에는 이미 같은 영역을 다룬 글이 4편 있습니다. 실제로 겨냥하는 대상과 실행 구조가 어떻게 다른지 나란히 놓으면 Strix의 위치가 분명해집니다.

| 프로젝트(글) | 무엇을 공격하나 | 핵심 방식 | 라이선스 · 규모(각 글 조회 시점) |
| :--- | :--- | :--- | :--- |
| **usestrix/strix** (이 글, 40편) | 소스 코드·웹앱·API·도메인·IP | 멀티 에이전트 + Kali Docker 샌드박스에서 동적 공격·PoC 검증·리포트 | Apache-2.0 · ★ 83,312 · v1.8.1 · Python |
| [openhackai/OpenHack](/openhack-ai-security-scanner-pentest/) (25편) | 내 소스 코드(스캔) + 실행 중 웹앱(펜테스트) | 소스 스캔과 Docker 샌드박스 펜테스트를 로컬 대시보드에서. 펜테스트는 이그레스 프록시로 범위 호스트만 허용 | AGPL-3.0-only · ★ 6,478 · v2.1.1 · TypeScript |
| [BitterSecurity/Decepticon](/decepticon-autonomous-red-team-agent/) (17편) | 인가된 레드팀 인게이지먼트(AD·클라우드·공급망 등) | 킬체인·도메인별 전문 에이전트 16종 + Kali 샌드박스 + Neo4j. RoE를 OpenShell 정책으로 기계 강제(fail-closed) | Apache-2.0 · ★ 26,015 · v2.2.2 · Python |
| [NVIDIA/garak](/nvidia-garak-llm-vulnerability-scanner/) (6편) | **LLM 자체**(챗봇·RAG·에이전트·가드레일) | 190개 이상 프로브로 프롬프트 인젝션·탈옥·데이터 유출 등을 던지고 탐지기로 채점 | Apache-2.0 · ★ 13,388 · v0.18.0 · Python |
| [alibaba/open-code-review](/alibaba-open-code-review/) (37편) | PR·변경 코드(diff)와 파일 전체 | 결정론 파이프라인 + LLM 에이전트 하이브리드 코드 리뷰. 공격 실행은 하지 않음 | Apache-2.0 · ★ 62,347 · v1.15.6 · Go |

**표의 숫자는 각 글을 쓸 때 조회한 스냅샷**이라 지금과 다를 수 있습니다. 비교 기준일을 함께 적어 두었으니 수치보다는 설계 차이를 봐 주세요.

### Strix와 OpenHack — "같은 Docker 웹앱 펜테스트, 다른 무게중심"

25편에서 다룬 [OpenHack](/openhack-ai-security-scanner-pentest/)과 Strix는 가장 가까운 이웃입니다. 둘 다 **Docker 샌드박스에서 실행 중 웹앱을 공격하는 로컬 도구**이고, "찾은 취약점을 실제로 재현해 증명한다"는 목표도 같습니다. 다른 점은 책임의 배분입니다.

- **OpenHack**은 소스 스캔과 펜테스트를 **대시보드 두 개의 하네스**로 나누고, 펜테스트는 별도 에이전트가 발견을 재현한 뒤 PoC를 작성해 하네스가 실행합니다. 에이전트 컨테이너의 **이그레스 프록시가 범위 호스트만 허용**하고 모든 요청에 `X-OpenHack-Engagement` 헤더를 붙입니다. 대신 펜테스트에만 Docker가 필요하고, 라이선스는 **AGPL-3.0-only**입니다.
- **Strix**는 하나의 에이전트 팀이 소스(화이트박스)·웹앱(블랙박스)·API 스펙을 **같은 샌드박스**에서 다루고, 스캔 모드 `quick`(몇 분)부터 `deep`(1~4시간)까지 폭이 넓습니다. GitHub Actions·코딩 에이전트 스킬·MCP 연결이 문서화돼 있고 라이선스는 **Apache-2.0**입니다. 대신 범위 강제는 프롬프트 규칙이고, 로컬 소스는 쓰기 가능으로 마운트되며, 위험 동작 승인은 기본 꺼짐입니다.

> 한 줄 정리: **범위 강제와 격리를 구조에 박고 싶고 AGPL을 받아들일 수 있으면 OpenHack**, **Apache-2.0·다양한 모드·코딩 에이전트/CI 연동·큰 생태계를 원하면 Strix**가 맞습니다.

### Strix와 Decepticon — "앱 보안 점검 vs 인가된 레드팀 작전"

17편의 [Decepticon](/decepticon-autonomous-red-team-agent/)은 같은 자율 해킹 에이전트이지만 문제 설정이 다릅니다. Decepticon은 **운영자가 승인한 교전 규칙(RoE)**을 출발점으로 삼아 정찰·초기 침투·권한 상승·횡이동·C2까지 킬체인을 운영하고, RoE를 기계 판독 정책으로 컴파일해 위반을 fail-closed로 막습니다. 도메인 전문가 13종을 포함한 16개 에이전트, Neo4j 지식 그래프, Docker Compose 스택이 필요합니다.

Strix는 그보다 **개발자 일상에 붙은 앱 보안 점검**에 가깝습니다. 단일 Docker 컨테이너로 돌고, `quick`은 몇 분 만에 끝나며, PR 게이트·코딩 에이전트 스킬·리포트(SARIF) 중심입니다. 다만 Strix는 RoE 문서를 기계 강제하지 않고, 위협 모델링·커버리지 기록·테스트 객체 등록으로 "무엇을 시험했는지"를 남기는 데 무게를 둡니다.

벤치마크도 직접 비교는 조심해야 합니다. Decepticon은 **XBOW 102/104(98.08%)**, Strix는 **XBEN 96%(100/104, `v0.4.0` 기준, 블랙박스)**를 공개했습니다. 같은 104개 챌린지 계열이라도 버전·시점·조건이 다르고, Strix 저장소의 벤치마크 표는 v1.x 이후 갱신되지 않았습니다.

### Strix와 garak — "앱을 공격 vs 모델을 공격"

6편의 [NVIDIA/garak](/nvidia-garak-llm-vulnerability-scanner/)은 대상이 LLM 모델·엔드포인트입니다. 190개 이상의 프로브를 던져 프롬프트 인젝션·탈옥·데이터 유출·환각 같은 실패를 탐지기로 채점합니다. Strix에도 `llm_applications`·`llm_prompt_injection` 스킬과 OWASP LLM Top 10을 다루는 스킬이 있어 LLM 앱을 겨냥할 수는 있지만, garak은 **정해진 프로브 라이브러리를 많은 양으로 반복**하는 평가 키트이고, Strix는 **에이전트가 스스로 가설을 세워 공격·검증**하는 범용 침투 도구입니다. 두 도구는 경쟁이라기보다 층이 다릅니다: 모델 자체의 레드티밍은 garak, 그 모델을 쓰는 앱·API·배포의 침투 점검은 Strix.

### Strix와 open-code-review — "고치기 전에 찾기 vs 공격해 증명하기"

37편의 [alibaba/open-code-review](/alibaba-open-code-review/)는 PR 코드 리뷰 CLI입니다. 결정론 파이프라인이 파일 선택·규칙 매칭·병렬 서브 에이전트 실행을 맡고, LLM 에이전트가 줄 단위 코멘트를 답니다. **공격을 실행하지 않습니다.** Strix는 반대로 샌드박스에서 실제 요청을 보내 취약점을 증명합니다.

둘은 보완 관계로 쓰는 편이 좋습니다. **매 PR마다**: 정적 규칙과 리뷰(open-code-review)로 빠르게 거르고 **정기 또는 릴리스 전**: Strix를 격리된 테스트 환경에서 `standard`/`deep`으로 돌려 실제 악용 가능성을 확인하는 식입니다. Strix 자체도 CI에서는 `quick` 모드를 권합니다.

## 설치·활용법

> **검증 범위 안내**: 아래 명령과 옵션은 저장소의 README·docs·AGENTS.md·릴리스 노트와 소스 코드를 대조해 정리한 것입니다. 이 글을 쓰는 환경에서는 Docker 기반 스캔을 실제로 실행해 보지 않았습니다. 명령을 그대로 복사하기 전에 공식 문서(버전별로 바뀔 수 있음)를 함께 확인하세요.

### 1. 전제 조건

- **Docker가 실행 중**이어야 합니다(Docker Desktop·OrbStack·Colima의 컨텍스트를 자동으로 읽습니다. `DOCKER_HOST`로 지정도 가능).
- **LLM 제공자 키**가 필요합니다. 빠른 시작 기본값은 GLM-5.3(`vercel_ai_gateway/zai/glm-5.3` 또는 `openrouter/z-ai/glm-5.3`)입니다.
- 소스 설치(pipx·uv·pip)는 **Python 3.12 이상**이 필요하고, 공식 단일 바이너리는 Python 없이 돕니다.

### 2. 설치

```bash
# 방법 1: 공식 설치 스크립트 (단일 바이너리를 ~/.strix/bin에 설치)
curl -sSL https://strix.ai/install | bash

# 방법 2: pipx / uv
pipx install strix-agent
# 또는
uv tool install strix-agent
```

설치 스크립트는 `linux-x86_64`·`linux-arm64`·`macos-x86_64`·`macos-arm64`·`windows-x86_64` 다섯 조합을 지원하고, 최신 GitHub 릴리스 바이너리를 받습니다. 업데이트는 `strix --update`(단일 바이너리) 또는 pipx·uv·pip로 설치했다면 해당 도구의 업그레이드 명령(`pipx upgrade strix-agent` 등)입니다.

> Windows 네이티브 설치는 **릴리스에 `windows-x86_64` 빌드가 있지만** 공식 문서의 설치 안내는 `curl … | bash`와 pipx 중심입니다. Windows만 따로 다룬 설치 문서는 아직 없고 이슈 #1265가 열려 있습니다. Windows에서는 WSL 2나 Git Bash 환경을 권합니다.

### 3. 모델 설정

```bash
export STRIX_LLM="vercel_ai_gateway/zai/glm-5.3"   # 또는 openrouter/z-ai/glm-5.3
export LLM_API_KEY="your-api-key"

# 로컬 모델을 쓰려면 (예: Ollama)
export STRIX_LLM="ollama/llama4"
export LLM_API_BASE="http://localhost:11434"
```

설정은 첫 실행 뒤 `~/.strix/cli-config.json`에 저장돼 매번 다시 넣지 않아도 됩니다. ChatGPT 구독으로 돌리려면 `strix auth login chatgpt` 후 `export STRIX_LLM="chatgpt/gpt-5.4"`처럼 지정합니다.

### 4. 첫 스캔 — 대상 네 가지

```bash
# 로컬 코드베이스
strix --target ./app-directory

# GitHub 저장소
strix --target https://github.com/org/repo

# 라이브 웹앱 (블랙박스)
strix --target https://your-app.com

# 소스 + 배포된 앱 동시에 (화이트박스)
strix -t https://github.com/org/app -t https://your-app.com
```

첫 실행 때 `ghcr.io/usestrix/strix-sandbox:1.4.2` 이미지를 자동으로 내려받고, 결과는 `strix_runs/<run-name>`에 저장됩니다. **로컬 디렉터리는 샌드박스에 쓰기 가능으로 마운트**되므로, 스캔 전에 `git commit` 또는 `git stash`로 작업 내용을 지켜 두세요(`.git`은 마운트에서 제외된다고 문서에 적혀 있습니다).

### 5. API 스펙·인증 테스트·다중 대상

```bash
# OpenAPI/Swagger 파일 + 실제 API 주소
strix --target ./openapi.yaml --target https://api.your-app.com

# Postman 컬렉션 (내보낸 파일 또는 컬렉션 ID — 후자는 POSTMAN_API_KEY 필요)
strix --target postman://<collection-uuid> --target https://api.your-app.com

# 인증이 필요한 그레이박스 테스트 (지시문에 계정 전달)
strix --target https://your-app.com --instruction "Perform authenticated testing using credentials: user:pass"

# 여러 대상 / 파일에서 대상 목록 읽기
strix --target-list ./targets.txt
```

API 스펙을 주면 Strix가 스펙을 워크스페이스에 복사하고 그 안에 선언된 base URL을 범위에 넣어, 크롤링으로 엔드포인트를 추측하는 대신 **선언된 표면 전체**를 시험합니다. `--workspace-file ./wordlist.txt`나 `--workspace-file ./openapi.yaml:specs/openapi.yaml`처럼 추가 파일을 샌드박스 `/workspace`에 넣을 수도 있습니다.

### 6. 스캔 모드·비용·턴 제한

```bash
# 모드 지정 (기본은 deep)
strix --target ./app --scan-mode quick

# 비용 상한(USD, 루트+서브에이전트 합산)과 에이전트당 턴 상한(기본 500)
strix --target ./app --max-budget 25 --max-turns 300

# 헤드리스 모드 + 심각도 게이트 (CI용)
strix -n --target ./ --scan-mode quick --fail-on high
```

- **`--max-budget`**: 응답 하나가 돌아올 때마다 누적 비용을 확인합니다. 헤드리스에서는 상한에 닿으면 `stopped` 상태로 깔끔하게 끝나고, 대화형에서는 일시정지했다가 메시지를 보내면 원래 예산만큼 상한을 늘려 재개합니다. 이미 진행 중이던 호출 때문에 약간 초과할 수 있고, 가격을 노출하지 않는 제공자는 비용이 적게 집계될 수 있다고 문서가 한계를 밝힙니다.
- **`--max-turns`**: 모델 응답과 도구 왕복 한 번이 1턴. 에이전트마다 별도로 셉니다.
- **`--scope-mode diff --diff-base origin/main`**: 변경 파일만 보도록 강제합니다. `--scope-mode full`은 diff 축소를 끕니다.
- **대상 파일**: `--target-list ./targets.txt`는 빈 줄과 `#` 주석을 무시하고 한 줄에 하나씩 읽습니다.

### 7. 로컬 뷰어로 결과 보기

```bash
strix view                 # 가장 최근 실행을 브라우저로
strix view my-run-name     # 이름으로 지정
strix view --host 0.0.0.0 --port 8080 --no-open
```

기본은 `127.0.0.1`에만 바인딩되고, 실행 데이터에 접근할 수 있는 **토큰이 붙은 링크**를 출력합니다. 다른 기기에서 열려면 `--host 0.0.0.0`으로 열고 방화벽으로 포트를 좁혀야 하며, 토큰 링크는 신뢰하는 사람에게만 공유하라고 경고합니다.

### 8. 코딩 에이전트 스킬과 MCP 서버

```bash
# Claude Code·Cursor·Codex 등 SKILL.md 호환 에이전트에 Strix 스킬 9개 설치
npx skills add usestrix/strix
```

MCP 서버를 붙이려면 `~/.strix/mcp-servers.json`을 만듭니다. 예:

```json
[
  {
    "name": "github",
    "transport": "http",
    "url": "https://api.githubcopilot.com/mcp/",
    "auth": { "kind": "bearer", "token": "your-token" },
    "allowed_tools": ["list_issues"]
  }
]
```

도구 이름은 `github_list_issues`처럼 서버 이름이 접두사로 붙습니다. `allowed_tools`를 생략하면 그 서버의 모든 도구가 노출되므로, 읽기 전용 서버나 읽기 전용 모드로 좁혀 쓰라고 문서가 권합니다.

### 9. 클라우드 CLI 맛보기 (유료)

Docker와 키 없이 관리형 플랫폼을 터미널에서 쓰려면 `strix cloud` 명령을 씁니다.

```bash
strix cloud login                                   # 브라우저 로그인
strix cloud scans start --source . --yes --wait     # 로컬 코드 스캔 (업로드 승인)
strix cloud vulns list --severity critical
```

로컬 소스를 올릴 때는 `--dry-run --show-files --json`으로 **업로드될 파일 목록과 `source.archive_sha256`을 먼저 확인**한 뒤, 같은 선택 옵션에 `--approve-sha256 HASH`를 붙여 승인하는 2단계 방식을 문서가 권합니다. 기본 제외 대상은 `.git`·심볼릭 링크·의존성/빌드 산출물·비밀처럼 보이는 파일명·중첩 압축 등이고, 한도는 파일 20,000개·파일당 25 MiB·펼친 용량 250 MiB·압축 50 MiB입니다.

## 라이선스 · 활용 시 꼭 챙길 주의사항

### 1. Apache-2.0 — 상업적 사용은 자유, 상표와 보증은 별도

`LICENSE`는 Apache License 2.0(11,345바이트)이고 저작권자는 **Copyright 2025 OmniSecure Inc.** 입니다. 상업적 사용·수정·배포가 허용되고 특허 조항이 포함됩니다. 변경된 파일에는 변경 사실을 표시하고 라이선스 사본을 함께 배포해야 합니다. 루트에 `NOTICE` 파일은 없으며, Strix 이름·로고 같은 상표는 라이선스가 허락하지 않습니다. 소프트웨어는 **"AS IS"**로 보증이 없습니다.

### 2. 허가받은 대상에만 — README 경고 원문

README 마지막 경고는 이렇습니다. **"Authorized use only. Strix actively tests the targets you point it at, so only run it against systems you own or have explicit, written permission to test, and stay within the agreed scope. Unauthorized testing is illegal in most jurisdictions."** — 당신이 소유한 시스템이나 **명시적 서면 허가**를 받은 대상에만 실행하고, 합의된 범위를 지키라는 것입니다. 무단 테스트는 대부분 국가에서 불법이며, 허가를 받고 법을 지킬 책임은 전적으로 사용자에게 있습니다.

특히 자율 에이전트는 지시하지 않은 행동을 할 수 있고, **연쇄 취약점 탐색 과정에서 쓰기·삭제·서비스 지연**이 일어날 수 있습니다. 운영 중인 서비스에 `deep`을 돌리기 전에는 사본 환경(스테이징·로컬 컨테이너)을 쓰고, 운영 대상이라면 변경·부하 실험을 어디까지 허용할지 서면으로 정해 두세요.

### 3. LLM 비용은 상한이 없다 — 예산을 먼저 걸어라

오픈소스 CLI는 무료지만 모델 비용은 사용자 몫입니다. **`--max-budget`을 주지 않으면 지출 상한이 없습니다.** `deep`(기본값)은 대상에 따라 1~4시간, 에이전트당 최대 500턴, 서브에이전트 여러 명이 병렬로 돌기 때문에 첫 실행부터 큰 모델로 `deep`을 돌리지 않는 편이 좋습니다.

참고할 만한 공개 숫자는 XBEN 벤치마크입니다. 104개 중 100개를 푸는 데 **총 약 $337(챌린지당 약 $3.37)**, 평균 풀이 시간 약 19분이었다고 저장소가 적습니다(단, `v0.4.0`·당시 모델 기준). 실제 앱에서는 코드 크기와 시간에 비례해 더 나올 수 있습니다. `quick`으로 시작해 `--max-budget 10`처럼 낮은 상한을 걸고, 결과를 확인한 뒤 늘리세요. 루트보다 싼 모델을 서브에이전트에 쓰는 `STRIX_EFFORT_LLMS`도 비용 절감 수단입니다.

### 4. 코드·스캔 내용이 모델 제공자에게 간다

스캔은 로컬에서 돕니다만, 에이전트가 읽은 코드·요청·응답의 내용은 **선택한 LLM 제공자**에게 전송됩니다. 사내 정책상 소스가 외부로 나가면 안 된다면:

- **로컬 모델**(Ollama·LM Studio·`LLM_API_BASE`)로 돌리거나,
- 승인된 제공자(게이트웨이·기업 계약)만 쓰고, `--workspace-file`·`--instruction`에 비밀 값(API 키·운영 비밀번호)을 그대로 넣지 마세요.

수집한 증거를 과정에 읽어 들이기 때문에, 테스트 대상의 응답 안에 비밀 정보가 들어 있으면 그것도 모델에게 갑니다. 테스트 계정은 전용·최소 권한으로 만드는 것이 안전합니다.

### 5. 샌드박스는 만능 격리가 아니다 — 로컬 소스가 쓰기 가능으로 마운트된다

앞서 본 대로 이 구조에는 미묘한 지점이 있습니다.

- 로컬 소스 디렉터리는 **읽고 쓰기 가능한 바인드 마운트**입니다. 에이전트가 공격·검증 과정에서 소스나 설정 파일을 고칠 수 있습니다. 먼저 커밋·스태시하고, 가능하면 **일회용 클론에서** 실행하세요.
- 샌드박스에는 `NET_ADMIN`·`NET_RAW` 권한과 `host.docker.internal` 경로가 있습니다. 이는 정상적인 침투 테스트에 필요한 기능이지만, 샌드박스 안에서 뭐가 잘못돼도 호스트가 100% 안전하지는 않다는 뜻이기도 합니다.
- 리소스 상한(`STRIX_SANDBOX_MEM_LIMIT` 등)은 **선택 사항**이고 기본은 무제한입니다. 무거운 `deep` 스캔을 돌릴 때는 메모리·CPU·PID 상한을 주는 편이 좋습니다.
- 저장소에는 **호스트 마운트 없이 로컬 코드를 전달하는 방식**을 요구하는 이슈 [#1080](https://github.com/usestrix/strix/issues/1080)(2026-08-14 생성, 열림)이 있습니다. "마운트를 정책상 금지하는 환경"에서 쓰려면 아직 우회가 없다는 뜻입니다.

### 6. 범위(scope)는 프롬프트 규칙이고, 위험 동작 승인은 기본 꺼짐

Strix는 대상 범위를 **시스템 프롬프트**로 지시합니다. 문서·소스에서 OpenHack처럼 이그레스 프록시로 호스트를 막거나 Decepticon처럼 RoE를 정책으로 컴파일하는 장치는 확인되지 않았습니다. 따라서 "이 도메인만 건드려라"는 지시를 에이전트가 100% 지킬 것이라 가정하지 말고, **Docker 네트워크 분리**(예: 테스트용 네트워크만 붙이기, `STRIX_DOCKER_SANDBOX_NETWORK`)와 개인 방화벽·호스트 파일로 물리적인 경계를 함께 두세요.

v1.8.0에서 들어온 **액션 승인**(`STRIX_ACTION_APPROVALS=1`)을 켜면 `exec_command`·`write_stdin`·`repeat_request`·`call_mcp`·`apply_patch`처럼 위험해 보이는 동작을 LLM 판사가 분류해 사람에게 물어봅니다. 유용하지만 기본값은 **꺼짐**이고, 판사가 **LLM**이며, 코드 주석이 스스로 "실수하는 에이전트를 겨냥한 것"이라고 밝히듯 **적대적 입력을 가두는 보안 경계는 아닙니다**. 운영 자산을 다룬다면 켜 두는 편이 낫고, 시간 초과 기본값(`block`)도 그대로 두세요.

### 7. 텔레메트리는 기본 켜짐 — 끄는 방법은 한 줄

`STRIX_TELEMETRY`의 기본값은 **1(켜짐)**입니다. [strix/telemetry/README.md](https://github.com/usestrix/strix/blob/main/strix/telemetry/README.md)에 따르면 PostHog·Scarf로 이벤트를 보내고, 원격 OTEL export는 `TRACELOOP_BASE_URL`·`TRACELOOP_API_KEY`를 둘 다 설정할 때만 켜집니다. 수집 항목은 세션 오류 유형·OS·버전·스캔 모드, 쓰인 LLM 모델 이름과 API 키/구독 여부, 사용된 내장 스킬 목록, 심각도·CWE별 취약점 개수 집계 등이고, **코드·대상 URL·파일 경로·취약점 내용·프롬프트 응답은 수집하지 않는다**고 밝힙니다. 세션마다 임의 UUID를 쓰며 저장하지 않는다고 합니다.

끄려면 실행 전 `export STRIX_TELEMETRY=0` 한 줄이면 됩니다. 참고로 2026-12-29 올라온 열린 PR [#2111](https://github.com/usestrix/strix/pull/2111)("fix(telemetry): check consent before preparing session analytics"), [#2110](https://github.com/usestrix/strix/pull/2110)(명시적 텔레메트리 설정이 재로드 뒤에도 유지되게), [#2106](https://github.com/usestrix/strix/pull/2106)(PostHog·Scarf가 무엇을 받는지 문서화)이 아직 병합 전입니다. 기본값·동의 절차가 바뀔 수 있는 영역이므로 도입 전에 설정을 직접 확인하세요.

### 8. `strix view`의 이메일 인증과 토큰 링크

로컬 뷰어는 결과를 디스크에서 직접 읽지만, **과거 실행 목록 잠금 해제와 이메일 리포트 전송**은 Strix 릴레이(`STRIX_APP_URL`)를 거칩니다. 소스(`strix/interface/viewer/auth.py`)를 보면 이메일 OTP 인증을 요청하고, 일부 무료·개인 이메일 도메인은 "회사 이메일이 필요하다"고 거부합니다. 인증 상태는 `~/.strix/viewer-auth.json`(0600)에 저장됩니다. 뷰어에는 피드백 제출(이메일+메시지 전송)과 Pro 안내 화면도 있습니다. **아무것도 기기 밖으로 나가지 않는다**는 README 설명은 스캔 결과 표시에 해당하고, 이메일 인증·리포트 전송·피드백은 별개라고 이해해 두세요. `strix view --host 0.0.0.0`은 토큰 링크 하나만 있으면 실행 데이터와 진행 중 스캔 조종 권한까지 열리므로 사내망이라도 신중해야 합니다.

### 9. 열린 이슈에서 읽은 현실적인 한계 (2026-12-30 기준, 열린 이슈 315건)

- **리포트가 저장되지 않는다는 보고** ([#294](https://github.com/usestrix/strix/issues/294), 2026-01-25, 댓글 7): 스캔 중 리포트를 만든 것처럼 보이지만 종료 뒤 `.md` 파일이 없고 0건으로 끝난다는 버그 보고가 오래 열려 있습니다.
- **샌드박스 초기화 실패** ([#478](https://github.com/usestrix/strix/issues/478), 2026-05-06, 댓글 6): "Tool server failed to start / Container initialization timed out" 사례.
- **커스텀 `LLM_API_BASE`에서 첫 호출 실패** ([#1095](https://github.com/usestrix/strix/issues/1095), 2026-08-17): 자체 게이트웨이나 로컬 엔드포인트를 쓸 때 `api_key` 인자 중복 오류가 난다는 보고(v1.5.3 기준).
- **로컬 모델에서 JSON·도구 호출 오류** ([#580](https://github.com/usestrix/strix/issues/580), 2026-06-19).
- **Windows 설치 경로 미문서화** ([#1265](https://github.com/usestrix/strix/issues/1265), 2026-09-04).
- **호스트 마운트 없는 로컬 코드 전송 요구** ([#1080](https://github.com/usestrix/strix/issues/1080), 2026-08-14, 댓글 9).

열린 PR이 507개로 쌓여 있어, 고쳐졌는데 아직 릴리스에 안 들어갔거나 리뷰를 기다리는 수정이 섞여 있을 수 있습니다.

### 10. 빠른 변화 · 버전 고정 · 한국어 미지원

- CLI·바이너리는 v1.8.1이지만 샌드박스 이미지 기본값은 `1.4.2`처럼 **따로 버전이 흐릅니다**. 재현성을 원하면 `STRIX_IMAGE`와 `STRIX_LLM`을 고정하세요.
- 문서와 저장소는 **영문만** 제공됩니다. 한국어 README나 한국어 UI는 없습니다(2026-12-30 확인).
- CI에서는 전체 히스토리(`fetch-depth: 0`)가 없으면 diff-scope 해석이 실패할 수 있습니다.

## 오늘의 실무 포인트 (인사이트)

1. **"증명 없는 발견은 목록일 뿐"** — Strix가 강조하는 건 취약점 개수가 아니라 **재현 가능한 PoC**입니다. 사내 보안 리포트 템플릿에 "재현 절차·관찰한 응답·영향·증거"를 필수 칸으로 두면 AI가 만든 발견이든 사람이 만든 발견이든 품질이 오릅니다.
2. **자율 공격 도구의 안전은 "권한을 얼마나 좁히나"에서 나온다** — Strix의 샌드박스는 `NET_ADMIN`·`NET_RAW`와 쓰기 가능 마운트를 가집니다. 도입할 때는 (a) 일회용 클론, (b) 전용 Docker 네트워크, (c) 전용 테스트 계정, (d) `--max-budget`과 리소스 상한, (e) `STRIX_ACTION_APPROVALS=1`을 기본 체크리스트로 두는 게 좋습니다. 이건 Strix뿐 아니라 어떤 자율 스캐너에도 통하는 원칙입니다.
3. **여러 도구의 경계를 비교하면 "누가 무엇을 강제하나"가 보인다** — OpenHack은 이그레스 프록시로 범위를, Decepticon은 RoE 정책을 기계로 강제하고, Strix는 프롬프트 규칙 + 선택형 LLM 승인 판사에 기댑니다. 보안 도구를 고를 때 "문서에 강제라고 적혀 있는가"보다 **"어느 계층이 결정론적으로 막는가"**를 보세요. Strix는 그 대신 Apache-2.0·개발자 친화 연동·넓은 모드 선택으로 승부합니다.
4. **멀티 에이전트 + 예산 배분 설계는 가져갈 만한 패턴** — 루트+서브에이전트에 공통 예산을 걸고 서브에이전트를 90%에서 먼저 멈춰 10%를 최종 보고용으로 남기는 방식, 70/85/95% 마무리 경고, 에이전트당 턴 상한은 사내 AI 에이전트를 만들 때도 그대로 쓸 수 있는 안전장치입니다.
5. **보안 지식을 "스킬 문서"로 분리해 두면 모델을 바꿔도 자산이 남는다** — `strix/skills/`의 78개 Markdown은 취약점별 기법·페이로드·검증법을 프롬프트 밖 문서로 둡니다. 사내 보안팀의 노하우를 이 형식으로 정리해 두면 어떤 에이전트·모델에도 붙일 수 있습니다. `--skills-dir`로 내 스킬을 끼워 넣는 것도 가능합니다.
6. **PR 게이트는 `quick` + `--fail-on high`로 좁게, 넓은 점검은 따로** — Strix가 CI에서 diff-scope를 자동 적용하는 이유는 피드백 속도입니다. 매 PR마다 `deep`을 돌리면 비용과 대기 시간이 모두 터집니다. open-code-review 같은 정적 리뷰를 PR에, Strix는 야간·릴리스 전 `standard`/`deep`에 배치하는 분업이 현실적입니다.
7. **도구를 뽑기 전에 라이선스와 데이터 출구를 같이 본다** — Strix는 Apache-2.0, OpenHack은 AGPL-3.0-only, Decepticon과 garak은 Apache-2.0입니다. 어느 쪽도 스캔 내용이 기본값으로 로컬에만 머물지는 않습니다(보통 LLM 제공자로 전송, 로컬 모델로 바꿀 수는 있음). "코드가 어디까지 나가는가"를 먼저 정하고, 허용 범위 밖이면 로컬 모델로 떨어뜨리는 경로를 미리 만들어 두세요.

## 자주 묻는 질문 (FAQ)

### Q. 한 줄로 뭐 하는 건가요?

앱·API·소스 코드를 **자율 AI 에이전트 팀이 실제로 공격해 보고 취약점을 PoC로 증명**하는 오픈소스 침투 테스트 도구입니다. Kali Linux 기반 Docker 샌드박스에서 정찰·공격·검증·리포트를 수행하고, 라이선스는 Apache-2.0입니다.

### Q. 무료인가요?

오픈소스 CLI는 **무료(Apache-2.0)**이고, 로컬에서 돌리며 비용은 **내 LLM 제공자 API 요금**만 듭니다. 관리형 클라우드(`app.strix.ai`)는 유료 크레딧 기반(Pro 월 $29/개발자 + 펜테스트 별도 $100~$400·1크레딧=$1, 공개 오픈소스 저장소는 무료)이고, Enterprise는 별도 계약입니다.

### Q. Docker가 꼭 필요한가요?

오픈소스 CLI는 **예** — Docker가 실행 중이어야 합니다. 관리형 클라우드(`strix cloud`)는 Docker도 LLM 키도 필요 없습니다. 로컬 Docker는 Docker Desktop·OrbStack·Colima 컨텍스트를 자동으로 읽습니다.

### Q. 인터넷 없이(로컬 모델로) 돌릴 수 있나요?

`STRIX_LLM="ollama/llama4"` + `LLM_API_BASE="http://localhost:11434"`로 Ollama·LM Studio 같은 OpenAI 호환 로컬 서버를 붙일 수 있습니다. 다만 로컬 모델에서는 JSON 오류·도구 호출 실패 보고(#580)가 있고, 샌드박스 이미지를 처음 받을 때는 인터넷이 필요합니다.

### Q. 어떤 모델을 추천하나요?

README 추천은 **GLM-5.3**(`vercel_ai_gateway/zai/glm-5.3` 또는 `openrouter/z-ai/glm-5.3`)입니다. OpenAI GPT-6.1 Sol은 Daybreak, Anthropic Claude Opus 5.5는 CVP, Google Gemini 4 Argon은 Fairwind라는 **사이버 접근 프로그램** 승인이 필요합니다. ChatGPT Plus/Pro 구독을 쓰면 `strix auth login chatgpt` + `chatgpt/gpt-5.4`로 대체할 수 있습니다.

### Q. 스캔은 얼마나 걸리고 비용은 얼마나 드나요?

`quick` 몇 분, `standard` 30분~1시간, `deep`(기본) 1~4시간입니다. 비용은 모델·코드 크기에 비례하며 **`--max-budget`을 주지 않으면 상한이 없습니다**. 공개된 XBEN 벤치마크(v0.4.0)는 104개 챌린지에 약 $337·평균 19분이었습니다. 첫 실행은 `quick` + `--max-budget 10`처럼 시작하세요.

### Q. 오픈소스 CLI가 취약점을 자동으로 고쳐 주나요?

CLI의 핵심 범위는 **스캔·PoC 검증·리포트**이고, 리포트에는 재현 절차와 수정 안내가 붙습니다(README는 자동 패치·리포팅을 기능으로 나열). 원클릭 오토픽스 PR 생성은 Cloud 기능이며, 오픈소스 쪽에서는 루트 `skills/`의 `fix-security-vulnerabilities-with-strix` 스킬을 코딩 에이전트에 붙여 수정·재검증을 이어 갑니다.

### Q. 소스 코드가 외부로 새나가나요?

에이전트가 읽은 코드·요청·응답은 **선택한 LLM 제공자에게 전송**됩니다. 텔레메트리(PostHog·Scarf)는 기본 켜짐이지만 코드·대상·프롬프트 내용은 수집하지 않는다고 밝히며, `STRIX_TELEMETRY=0`으로 끌 수 있습니다. 외부 전송이 안 되면 로컬 모델을 쓰거나 `--workspace-file`·`--instruction`에 비밀 값을 넣지 마세요.

### Q. GitHub Actions에서 PR마다 돌릴 수 있나요?

예. `strix -n -t ./ --scan-mode quick --fail-on high`를 워크플로에 넣으면 되고, `STRIX_LLM`·`LLM_API_KEY`는 저장소 시크릿으로 넘깁니다. PR 실행에서는 diff-scope가 자동 적용되며 `actions/checkout`에 `fetch-depth: 0`이 필요합니다. 종료 코드 `2`가 "취약점 발견"이며 `--fail-on`으로 문턱을 정합니다.

### Q. Claude Code·Cursor 같은 코딩 에이전트에서 부를 수 있나요?

예. `npx skills add usestrix/strix`로 SKILL.md 호환 에이전트에 스킬 9개를 설치하면 스캔 실행·수정·CI 연동을 에이전트가 안내대로 호출합니다. 저장소의 `AGENTS.md`에도 에이전트용 빠른 참조 명령이 있습니다.

### Q. 다른 도구(OpenHack·Decepticon·garak·open-code-review)와 뭐가 다른가요?

OpenHack(#25)은 로컬 대시보드형 소스 스캔+Docker 펜테스트(AGPL-3.0, 이그레스 프록시로 범위 강제), Decepticon(#17)은 RoE를 기계 강제하는 인가된 레드팀 작전 에이전트(16개 전문 에이전트·Neo4j), garak(#6)은 LLM 모델 자체의 레드티밍 스캐너, open-code-review(#37)는 공격 없이 PR 코드를 리뷰하는 CLI입니다. Strix는 **Apache-2.0 + 멀티 에이전트 + 넓은 모드(quick~deep) + CI·코딩 에이전트·MCP 연동**에 초점을 맞춘 범용 앱 침투 테스트 에이전트입니다.

### Q. 보안상 가장 조심할 것은요?

(1) **허가받은 대상에만** 실행, (2) 로컬 소스가 쓰기 가능으로 마운트되므로 **일회용 클론**에서 실행, (3) `--max-budget` 상한과 리소스 제한 설정, (4) 범위 강제는 프롬프트 규칙임을 전제로 **네트워크 분리**, (5) `STRIX_ACTION_APPROVALS=1`로 위험 동작 승인 켜기, (6) `STRIX_TELEMETRY=0` 검토, (7) `strix view` 토큰 링크·`--host 0.0.0.0` 주의입니다.

### Q. 오픈소스 라이선스로 상업적으로 써도 되나요?

Apache-2.0이므로 상업적 사용·수정·재배포가 가능합니다. 변경 파일 표시·라이선스 사본 포함 등 조건을 지키고, Strix 상표는 별도로 존중해야 합니다. 클라우드 서비스는 별도 약관·요금이 적용됩니다.

### Q. 아쉬운 점이나 한계는요?

- 열린 이슈 **315건**·열린 PR **507건**. 리포트 미저장(#294), 샌드박스 초기화 실패(#478), 커스텀 `LLM_API_BASE` 오류(#1095) 같은 보고가 남아 있습니다.
- **범위 강제가 프롬프트 규칙**이고, 로컬 소스 쓰기 가능 마운트·기본 무제한 리소스·액션 승인 기본 꺼짐은 운영 환경에서 직접 보완해야 합니다.
- 벤치마크 표(XBEN 96%)가 **`v0.4.0` 기준**으로 오래됐고, 최신 v1.8.1 기준 재측정치는 저장소에 없습니다.
- 문서·UI가 **영문만**이고, Windows 설치는 문서화가 부족합니다.

## 원문 및 관련 링크

- GitHub 저장소: [usestrix/strix](https://github.com/usestrix/strix) · 공식 사이트 [strix.ai](https://strix.ai) · 문서 [docs.strix.ai](https://docs.strix.ai) · 클라우드 [app.strix.ai](https://app.strix.ai) · 가격 [strix.ai/pricing](https://strix.ai/pricing) · [Discord](https://discord.gg/strix-ai) · X [@strix_ai](https://x.com/strix_ai)
- 릴리스: [v1.8.1](https://github.com/usestrix/strix/releases/tag/v1.8.1) · [v1.8.0](https://github.com/usestrix/strix/releases/tag/v1.8.0) · [v1.7.1](https://github.com/usestrix/strix/releases/tag/v1.7.1) · [전체 릴리스](https://github.com/usestrix/strix/releases) · PyPI [strix-agent](https://pypi.org/project/strix-agent/)
- 문서: [README](https://github.com/usestrix/strix/blob/main/README.md) · [AGENTS.md](https://github.com/usestrix/strix/blob/main/AGENTS.md) · [Quick Start](https://docs.strix.ai/quickstart) · [CLI Reference](https://docs.strix.ai/usage/cli) · [Scan Modes](https://docs.strix.ai/usage/scan-modes) · [Sandbox Tools](https://docs.strix.ai/tools/sandbox) · [Configuration](https://docs.strix.ai/advanced/configuration) · [Skills](https://docs.strix.ai/advanced/skills) · [GitHub Actions](https://docs.strix.ai/integrations/github-actions) · [MCP Servers](https://docs.strix.ai/integrations/mcp) · [LLM Providers](https://docs.strix.ai/llm-providers/overview) · [llms.txt (문서 색인)](https://docs.strix.ai/llms.txt)
- 소스에서 확인한 부분: [샌드박스 Docker 클라이언트](https://github.com/usestrix/strix/blob/main/strix/runtime/docker_client.py) · [액션 승인](https://github.com/usestrix/strix/blob/main/strix/core/action_approvals.py) · [스코프 프롬프트](https://github.com/usestrix/strix/blob/main/strix/agents/prompts/scope.jinja) · [설정 모델](https://github.com/usestrix/strix/blob/main/strix/config/settings.py) · [텔레메트리 안내](https://github.com/usestrix/strix/blob/main/strix/telemetry/README.md) · [뷰어 인증](https://github.com/usestrix/strix/blob/main/strix/interface/viewer/auth.py) · [내장 스킬 목록](https://github.com/usestrix/strix/tree/main/strix/skills)
- 벤치마크·관련 저장소: [usestrix/benchmarks](https://github.com/usestrix/benchmarks) · [XBEN 챌린지](https://github.com/usestrix/benchmarks/tree/main/XBEN) · [usestrix/firewall](https://github.com/usestrix/firewall)(공급망 방화벽, Rust)
- 이슈·PR: [#1080](https://github.com/usestrix/strix/issues/1080) · [#294](https://github.com/usestrix/strix/issues/294) · [#478](https://github.com/usestrix/strix/issues/478) · [#1095](https://github.com/usestrix/strix/issues/1095) · [#580](https://github.com/usestrix/strix/issues/580) · [#1265](https://github.com/usestrix/strix/issues/1265) · [#2111](https://github.com/usestrix/strix/pull/2111) · [#2110](https://github.com/usestrix/strix/pull/2110) · [#2106](https://github.com/usestrix/strix/pull/2106)
- 관련 글: [오픈소스 추천 카테고리](/category/github-picks/) · [openhackai/OpenHack — 로컬 AI 보안 스캐너](/openhack-ai-security-scanner-pentest/) · [Decepticon — 인가된 레드팀 자율 해킹 에이전트](/decepticon-autonomous-red-team-agent/) · [NVIDIA/garak — LLM 취약점 스캐너](/nvidia-garak-llm-vulnerability-scanner/) · [alibaba/open-code-review — 하이브리드 AI 코드 리뷰 CLI](/alibaba-open-code-review/) · [NVIDIA/NOCA — 컴퓨터 유즈 에이전트](/nvidia-noca-open-computer-agent/)

> 기준: 저장소 메타데이터(별 83,312 · 포크 9,879 · 구독자 323 · `open_issues_count` 822 = 열린 이슈 315 + 열린 PR 507 · 이슈 누적 540 · PR 누적 1,477(병합 581) · 기여자 82 · 생성 2025-08-06 06:28 KST · 최근 푸시 2026-12-30 10:21 KST · 기본 브랜치 `main` · 커밋 1,112 · 브랜치 387 · 최신 `main` 커밋 `0477eb6` 2026-12-30 01:18 KST · 릴리스 33 · 태그 34 · 최신 릴리스 `v1.8.1` 2026-12-12 04:44 KST · 저장소 크기 20,605 KB · 파일 579 · GitHub 주제 20 · Python 3,433,866 B 외 · Apache-2.0 · 홈페이지 strix.ai · 조회 2026-12-30 14:43 KST GitHub API 기준). 수치는 조회 시점 스냅샷입니다.
