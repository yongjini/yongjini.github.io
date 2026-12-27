---
layout: post
title: "[오픈소스 추천] Dynamic Immunity — AI가 미탐·오탐을 분석해 방어 규칙을 제안하는 오픈소스 런타임 방어 엔진 (Coraza WAF · Claude Code 훅 · MCP 프록시)"
description: "AI가 미탐·오탐을 분석해 새 방어 규칙을 제안하고, 공격이 없는 사이 과거 사건으로 검증하는 오픈소스 AI 런타임 방어 엔진. Coraza WAF·MCP 프록시·Claude Code 훅, 데모 대시보드와 설치법·보안 주의점."
date: 2026-12-27 22:15:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "DynamicImmunity", "AI보안", "WAF", "MCP보안", "런타임방어"]
image:
  path: /images/dynamic-immunity-dashboard.png
  alt: "Dynamic Immunity 운영 대시보드 — 다크 모드 화면에 면역 강도, 클라이언트·세션 상태, 사건 목록과 Defender의 제안(propose_antibody·escalate)이 표시된 v0.1.0 로컬 데모 데이터"
permalink: /dynamic-immunity-ai-runtime-defense/
---

웹 방화벽(WAF)을 뚫으려는 요청은 갈수록 빨라지고, AI 에이전트는 도구를 호출하기 전에 그 도구가 안전한지 누가 판단할지가 문제가 됩니다. [dkssudgo112/dynamic-immunity](https://github.com/dkssudgo112/dynamic-immunity)는 그 두 문제를 한 엔진으로 다루려는 오픈소스 **AI 런타임 방어 엔진**입니다. 웹 서비스와 AI 에이전트, 데이터베이스, 기업 업무 시스템 앞뒤에 붙어 요청과 도구 호출을 **실행 전에** 검사하고, AI는 놓친 공격(미탐)과 잘못 막은 요청(오탐)을 살펴 새 방어 규칙을 제안합니다. 공격이 없는 동안에는 과거 사건을 재현해 그 규칙이 정말 괜찮은지 시험합니다.

저장소 설명은 **"AI-assisted runtime defense for web services, AI agents, and enterprise systems. Learns from incidents and tests new defenses between attacks. Pre-release."** 입니다. 2026-12-11 공개 이후 16일 만에 GitHub 별 **94개**를 모았고, 최신 릴리스는 **v0.2.0(pre-release)** — 이번 버전에서 **Coraza 3.8.1과 OWASP CRS 4.31.0**을 번들한 웹 배포판, 요청 차단을 승인제로 켜는 흐름, 방어 지식 그래프 등이 들어왔습니다. README와 운영 문서 상당수가 **한국어(`README.ko.md`·`docs/*.ko.md`)**로 제공됩니다.

> **이미지 안내**: 맨 위 대표 이미지는 저장소 `docs/assets/dashboard.png`(2720×1496)로, README가 **"운영 대시보드 · 로컬 데모 데이터"**라고 표기한 **v0.1.0 격리 실습 기록** 화면입니다. 원본 비율이 1.82:1이라 블로그 대표 이미지 칸(40:21 ≈ 1.90:1)에서 위아래가 아주 조금 잘리는 정도입니다. 다크 모드 화면 왼쪽 위에 면역 강도(58)와 defender·drill·coverage·memory·tolerance 막대, 가운데에 클라이언트·세션 상태(정상 8 · watch 2 · quarantine 0 · blocked 1)와 규칙 57개·학습된 규칙 1개·관찰 중 1개, 오른쪽에 "승인 대기 없음", 아래에 사건 목록(`ip:203.0.113.9` watch, `ip:198.51.100.23` blocked)과 그 사건의 Defender 조치 내역이 보입니다. 사건 상세에는 `/env` 미끼 경로를 읽은 뒤 내보내기를 시도한 클라이언트를 8시간 차단하고 `propose_antibody`(규칙 제안)와 `escalate`(격리)를 남긴 기록이 찍혀 있습니다. 같은 저장소에 1200×600 OpenGraph 카드(`dynamic-immunity-og.png`)도 있습니다.

## 3줄 핵심 요약

- **요청 경로의 판정은 결정론적 규칙, AI는 그 밖에서 규칙을 씁니다**: 로컬 엔진이 요청과 도구 호출을 실행 전에 검사하므로 현장 판정이 모델 응답을 기다리지 않습니다. AI Defender는 사건 기록에서 미탐·오탐을 분석해 새 방어 규칙(antibody)을 **제안**하고, 공격이 없는 사이 과거 사건을 Drill·Arena League·Memory Dreaming으로 재현·검증합니다. 모델에는 승인·해제·규칙 폐기 권한이 없습니다.
- **웹·에이전트·DB·인프라를 한 엔진으로 묶습니다**: 웹판은 **Coraza 3.8.1 + OWASP CRS 4.31.0**을 번들하고 Python·Rust 리버스 프록시, nginx 인가 요청, ASGI·WSGI, **Claude Code 훅 · stdio MCP 프록시**, PostgreSQL·MySQL·SQLite·Redis·Valkey·Memcached, Git·Jenkins·Kubernetes·Envoy, Guacamole·QEMU까지 연결합니다. Slack·Discord·Telegram 승인 흐름과 로컬 대시보드(`127.0.0.1:9190`)가 함께 있습니다.
- **빠르게 크는 16일째 신생 Pre-release(★ 94)**: 커밋 326개·기여자 1명, 릴리스 3개(v0.0.3 → v0.1.0 → v0.2.0)가 **모두 pre-release**입니다. 새 설치는 기본 차단 모드로 시작하므로 **관찰 모드로 먼저**, WAF는 관찰 → 검증 → 담당자 승인 → 재시작, AI에는 데이터 전송 범위·권한·예산을 먼저 정해야 합니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [dkssudgo112/dynamic-immunity](https://github.com/dkssudgo112/dynamic-immunity) (2026-12-11 17:41 KST 생성 · 기본 브랜치 `main` · 커밋 326개) |
| 별 · 포크 · 이슈/PR | ★ 94 · 포크 19 · 열린 이슈 1 · 열린 PR 0 (API `open_issues_count` 1) · 닫힌 이슈 4 · 병합된 PR 4 · 구독자 0 · 기여자 1명 — 2026-12-27 22:15 KST GitHub API 조회 기준 |
| 최신 버전 | **v0.2.0 (pre-release)** — 2026-12-22 11:29 KST 게시 · 릴리스 3개(v0.0.3 12-17 20:25 KST → v0.1.0 12-21 20:08 KST → v0.2.0) 모두 pre-release라 `releases/latest` API는 404 |
| 최근 푸시 | 2026-12-27 12:22 KST (`pushed_at` 2026-12-27T03:22:52Z · 최신 커밋 `72207b2`) |
| 언어 · 라이선스 | **Python 3.10+** (저장소 주 언어) · Rust Edge 프록시 별도 빌드 · **Apache-2.0** (선택형 Linux 드라이버는 GPL-2.0-only) |
| 지원 플랫폼 | Linux · macOS · Windows. 웹판 `1web` 휠은 Linux x86-64 / macOS 15+ Apple Silicon / Windows x64 |
| 배포 | v0.2.0 릴리스의 휠 4종(경량판 `py3-none-any` 1종 + 웹판 `1web` 3종) · `SHA256SUMS` · `BUILDINFO.json` · 소스 설치(`v0.2.0.zip`) |
| 문서 | `README.ko.md`(한국어) · `docs/README.ko.md`(사용 설명서) · `docs/waf.ko.md`(WAF) · `docs/safety.md`(안전) · `docs/threat-model.md`(위협 모델) · `docs/architecture.md` |
| GitHub 주제 태그 | 10개 — `ai-agents`, `ai-security`, `claude-code`, `llm-security`, `mcp`, `prompt-injection`, `python`, `runtime-security`, `security`, `waf` |

> **숫자 이야기**: GitHub API의 `open_issues_count` 1은 이슈와 PR을 합친 값입니다. 나눠 보면 **열린 이슈 1건(#9 "약점 자동 수정과 사례 학습: 진행 상황과 남은 작업") · 열린 PR 0건**이고, 닫힌 이슈 4건(#1~#4)과 병합된 PR 4건(#5~#8)은 모두 저장소 주인이 직접 올린 작업 기록입니다. 기여자는 REST contributors 기준 **1명(`dkssudgo112`, 기여 326)**이고 구독자(watchers)는 0명입니다. `releases/latest`가 404인 이유는 릴리스 3개가 모두 `prerelease: true`로 표시돼 있기 때문이지, 릴리스가 없는 게 아닙니다. 저장소 크기는 약 31MB(`size` 32075KB)입니다.

## 프로젝트 소개: "AI가 규칙을 제안하고, 검증한 뒤에만 차단합니다"

README 첫 문장은 **"Dynamic Immunity는 공격을 실시간으로 막고 새로운 방어 규칙을 스스로 찾아내는 오픈소스 AI 보안 엔진입니다. 웹 서비스와 AI 에이전트, 데이터베이스, 기업 업무 시스템에 연결해 씁니다."** 입니다. 흔히 보는 "LLM이 요청을 판정하는 프록시"와 순서가 다릅니다. **요청 경로의 판정은 로컬의 결정론적 코드**가 하고, **AI(Defender)는 요청 경로 밖에서 사건 기록을 분석**합니다.

### 작동 방식: 판정은 규칙, 학습은 AI

- **실시간 판정**: 요청과 도구 호출은 로컬 엔진이 실행 전에 검사합니다. AI Defender는 별도로 사건 기록을 분석하므로 현장에서 위험한 작업을 막을 때 모델의 답을 기다릴 필요가 없습니다. 모델이 없거나 모든 모델이 실패해도 엔진은 계속 차단하고, 모델 없는 내장 학습기가 학습을 이어받습니다.
- **규칙 제안 → 재현 → 관찰 → 적용**: AI는 놓친 공격과 잘못 차단한 요청을 살펴 새 규칙(antibody)을 제안합니다. 새 규칙은 재현과 관찰(기본 `learning.observe_seconds` 86400초 = 하루)을 거치고, 정상 업무와 충돌하면 적용 범위를 좁히거나 폐기합니다. 규칙은 접속자·세션별 위험도를 반영하고, 범위와 만료를 가집니다.
- **공격이 없는 동안의 훈련**: **Drill**은 과거 사건을 변형해 재현하고(이미 막힌 요청만 엔진 안에서 dry-run으로 평가하며 원본 서버로는 보내지 않음), **Arena League**는 운영 정책과 복제본의 판정을 대조하며 가상 업무를 시험하고, **Memory Dreaming**은 반복해서 놓친 사례와 이후 결과로 다음 실험의 우선순위를 정합니다.
- **연구 역할(선택)**: 모델에 연구 역할을 주면 규칙을 찾는 학습기(`learn`)와 다음 실험을 고르는 절차(`revise`)의 변경까지 제안하게 할 수 있습니다. 평가기는 새로운 사례와 이전에 맞힌 사례를 모두 검사하고, 채택된 학습기가 제안한 규칙도 개별 검증을 거칩니다.
- **AI의 권한은 "조이기"뿐**: 모델은 알림(`notify`)·규칙 제안(`propose`)·격리(`contain`) 권한을 따로 받고, 클라이언트 해제·규칙 폐기·설정 변경·도구 정의 변경 승인은 운영자 명령입니다. 모델에는 그런 도구가 없습니다. Claude Code 훅도 `deny`와 `ask`만 더하고 `allow`는 대신 답하지 않습니다.

### 웹 방어: 번들 Coraza WAF + OWASP CRS (v0.2.0)

v0.2.0의 웹 배포판(`1web` 휠)에는 **Coraza 3.8.1과 OWASP CRS 4.31.0**이 들어 있습니다. 새 설치 홈에서 HTTP 프록시를 시작하면 **WAF는 관찰만** 하고 Dynamic Immunity가 자기 정책대로 독립적으로 판정합니다. 담당자가 별도 라벨 검증 결과를 승인하고 같은 원본 서버로 다시 시작해야 WAF도 차단에 나섭니다.

| 단계 | 무슨 일이 일어나나 |
| :--- | :--- |
| 1. DI 검사 | 프록시가 받은 요청을 DI 엔진이 먼저 검사하고 사건 기록을 남깁니다. DI가 차단하거나 유인 응답을 내리면 그 응답을 그대로 유지합니다. |
| 2. WAF 전달 | DI가 허용한 요청만 로컬 Coraza로 넘겨 판정을 받습니다. 승인 전이면 WAF는 관찰 결과만 남기고 원본 서버로 보냅니다. |
| 3. 승인 후 차단 | 승인하고 재시작한 홈에서는 WAF 거절이 **HTTP 403**이 됩니다. WAF 판정이 없거나 늦으면 승인한 장애 정책을 따릅니다(기본 `--on-error di`는 DI 결정 유지, `--on-error deny`는 503). |
| 4. 차이 검토 | 두 엔진의 판정 차이(`both`·`immunity_only`·`waf_only`·`neither`)는 담당자가 24시간 안에 `immunity waf review EVENT_ID normal` 또는 `restricted`로 라벨링합니다. 확정된 집계(최근 검토 1,000건 중 90일 이내, 종류별 최대 100)만 다음 연구 피드백에 쓰고, 요청 원문과 ID는 모델에 보내지 않습니다. |

- **검증 명령**: `immunity waf validate validation.jsonl --upstream http://127.0.0.1:8000`은 `normal`과 `restricted` 라벨이 모두 있어야 하고, WAF가 정상 사례를 하나라도 거절하거나 제한 사례를 하나도 잡지 못하면 승인 요청 자체를 만들지 않습니다. 운영자 `keep` 목록과 서버 업무 허용 예제도 함께 대조합니다.
- **한도**: 대기열 32건, 묶음 최대 8건, 요청 대상 8,192바이트 초과나 본문이 64 KiB와 현장 한도 중 작은 값을 넘으면 WAF 판정은 "미확인"입니다. 기본 대기는 100ms이며 1~3,000ms 범위에서 승인합니다.
- **로컬 측정치**: 같은 일정 조회 서비스에 대해 단일 클라이언트·루프백으로 잰 응답 시간 p95는 Rust Edge가 DI 단독 0.3428ms → WAF 차단 0.6804ms(p99 1.5615ms), Python이 0.4860ms → 0.9118ms(p99 1.5151ms)였습니다. 문서 스스로 **"한 번의 로컬 측정으로 동시 연결, 대용량 업로드, 실서비스 오차단률을 판단할 수 없다"**고 밝힙니다.
- **공개 자료 비교**: 공개 요청 815,660건을 같은 요청 필드로 양쪽에 보낸 표가 `docs/waf.ko.md`에 있습니다. 예를 들어 SR-BH의 공격 167,413건 중 양쪽 탐지 41,144 · DI만 6,967 · WAF만 25,975 · 모두 놓침 93,327건이고, 정상 441,378건 중 양쪽 개입 11,321 · DI만 732 · WAF만 363 · 양쪽 허용 428,962건입니다. **두 겹으로 차단하면 합집합이라 어느 한쪽의 오차단도 함께 들어오므로**, 서비스별 정상 표본으로 먼저 비교하라고 안내합니다. CSIC의 이상 요청이 모두 실제 공격은 아니고, 서비스별 튜닝도 하지 않은 재생 결과입니다.

### 워크로드별 연동

| 대상 | 연결 방식과 설정 문서 |
| :--- | :--- |
| 웹 서비스·API | Python·Rust 리버스 프록시, nginx 인가 요청, ASGI·WSGI — [서버 배포](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/deployment.md#servers) · [WAF 비교](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/waf.ko.md) |
| AI 에이전트 | Claude Code 훅, 표준 입출력 방식 MCP 프록시, 도구 정의 변경 검토 — [에이전트 설정](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/deployment.md#ai-agents) · [권한 관리](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/ai-gateway.ko.md) |
| DB·캐시 | PostgreSQL, MySQL, SQLite, Redis, Valkey, Memcached — [접속 관리](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/databases.ko.md) · [명령 검사](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/stream-commands.ko.md) · [쓰기 보호](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/write-protection.ko.md) |
| 개발 인프라 | Git, Gerrit, Jenkins, Kubernetes, Envoy — [제품 훅](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/extensions.ko.md) · [작업 승인](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/catalogs.ko.md) · [서비스 메시](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/mesh.ko.md) |
| 원격 접속 | Guacamole, 로그인 세션, QEMU, libvirt — [원격 데스크톱](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/guacamole.ko.md) · [세션](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/sessions.ko.md) · [가상 머신](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/virtualization.ko.md) |
| 자산 관리·관측 | 서명된 자산 명부, 호스트 감사, OpenTelemetry, 작업별 검사 이력 — [명부](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/inventory.ko.md) · [텔레메트리](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/telemetry.ko.md) · [검사 범위](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/connecting-products.ko.md) |

### AI 연결과 담당자 승인

| 연결 | 모드와 지원 도구 |
| :--- | :--- |
| **CLI** | `routed` · Codex, Claude Code, Gemini CLI, Antigravity(`agy`) |
| **로컬** | `local` · Ollama, LM Studio, vLLM, llama.cpp, LocalAI, MLX |
| **API** | `routed` · OpenAI, Anthropic, Google, Azure, Vertex AI, Bedrock, LiteLLM, 사용자 지정 엔드포인트 |

Codex·Gemini·`agy`는 서비스 계정의 CLI 로그인을 쓰고, Claude Code 자동 호출에는 전용 키를 등록합니다(기본 환경 변수 `IMMUNITY_CLAUDE_CLI_API_KEY`). 로컬 서버는 숫자로 된 루프백 주소만, 원격 API는 허용한 인증 정보 위치만 받습니다. 사건 조사·권고 분석·연구까지 맡기려면 역할 5를, 연구만 필요하면 역할 2를 고릅니다. 알림(`notify`)·규칙 제안(`propose`)·격리(`contain`) 권한은 따로 지정합니다.

담당자는 대시보드, CLI, 또는 **Slack·Discord·Telegram**에서 검토 내용과 근거를 확인합니다. 메신저 봇은 `IMMUNITY_SLACK_TOKEN`·`IMMUNITY_DISCORD_TOKEN`·`IMMUNITY_TELEGRAM_TOKEN` 중 필요한 것만 환경 변수로 두고 `~/.immunity-site/config.json`에 채널과 승인권자 ID를 추가합니다. 담당자는 원본 요청에 `info`·`analyze`·`research`로 답해 근거를 확인하거나 추가 분석을 요청하고, 승인권자는 `approve ID` 또는 `deny ID`로 결정합니다. 기본 기한은 30분이며 거절하거나 기한이 지나면 실행되지 않습니다.

### 안전 설계가 문서에 적힌 방식

- **남의 시스템으로 트래픽을 보내지 않습니다.** 스캐너도 익스플로잇 러너도 없고, Drill은 이미 막힌 요청을 엔진 안에서만 다시 평가합니다.
- **모델이 쓴 명령을 그대로 실행하지 않습니다.** 업데이트는 등록한 명령을 사람이 승인하고 승인 내용과 아직 일치할 때만 실행하며, 코드 패치는 별도 작업 사본에서 초안을 만들고 테스트·승인 뒤에만 병합합니다.
- **홈으로 전화하지 않습니다(텔레메트리 없음).** 선택형 nginx·CISA KEV 감시는 공개 목록을 내려받아 로컬에서 비교합니다. 그 밖의 연결은 원본 서버, 설정한 모델 제공자, 의존성 확인용 OSV.dev, 켠 fleet 피어, 알림 채널뿐입니다.
- **위협 분류 체계 태그**: 규칙마다 OWASP LLM Top 10(2026), OWASP Agentic Top 10(2026), OWASP MCP Top 10(Beta), MITRE ATLAS(v2026.11), CWE·MITRE ATT&CK 태그를 달아 차단을 공개 분류로 추적합니다.

### 무엇이 되고, 무엇이 아직 안 되나 (Pre-release)

| 구분 | 내용 |
| :--- | :--- |
| **되는 것** | 웹 리버스 프록시(Python·Rust Edge)·nginx 인가·ASGI/WSGI 보호, 번들 Coraza+CRS 관찰·승인 후 차단, Claude Code 훅·stdio MCP 프록시·도구 정의 변경 검토, DB·캐시 명령 검사와 쓰기 보호, Git·Jenkins·K8s·Envoy 훅, Guacamole·QEMU, 미탐 분석(gaps)·소스 검토(adapt)·장기 잠복 징후(persistence), 권고 감시·가상 패치·업데이트 검증·복구, 독립 검증·서명·시범 배포·서버 간 공유(fleet), 로컬 대시보드와 CLI, Slack·Discord·Telegram 승인 |
| **아직 안 되거나 미검증** | **모든 릴리스가 pre-release**, 실제 서비스와 제3자 재현은 미검증(학습 효과 수치는 생성된 8개 서비스 실험), 범용 HTTP 탐지는 "더 개선해야 한다"고 문서가 자체 평가, 커널 수준 가시성·대용량 DDoS·보호 지점을 거치지 않는 공격·모델 자체 안전성(탈옥 저항)은 범위 밖, WAF는 요청 단계만 검사(응답 본문·업그레이드 후 메시지 X)이고 외부 인가·ASGI/WSGI·MCP·DB 경로에는 적용되지 않음, 웹 가상 패치·아레나 한시 승인이 필요한 현장은 Python 경로 유지, Rust Edge는 현재 버전으로 다시 빌드 필요, 외부 WAF를 정책 집행기로 쓰는 내보내기 기능 없음(향후 선택지) |

## 어디에 쓰면 좋을까? (주요 활용처)

- **웹 서비스·API 관찰 → 차단**: 기존 WAF가 있으면 관찰·비교군으로 먼저 붙이고, 없으면 관찰 모드로 우리 서비스의 정상 요청을 모은 뒤 `keep` 목록을 만들고 차단으로 전환합니다. 기본 규칙이 정상 요청에 걸리면 `disabled_rules`로 빼거나 범위를 좁힙니다.
- **AI 코딩 에이전트 보호**: `immunity install-hooks`로 Claude Code 도구 실행 전후 훅을 걸고, 신뢰하는 stdio MCP 서버 명령을 `immunity protect --mcp`로 감싸 도구 호출을 검사합니다. 도구 설명·스키마가 승인 뒤 바뀌면 잡아내고, `.env`·SSH·클라우드 자격 증명 읽기, 외부로 나가는 인자, 프롬프트 인젝션 뒤의 유출을 봅니다.
- **DB·캐시 위험 작업 차단**: PostgreSQL·MySQL·SQLite·Redis·Valkey·Memcached 접속을 감싸 실행 전에 명령을 검사하고 쓰기를 보호합니다. 감사 로그만 연결하면 이미 끝난 작업을 조사하는 데 씁니다.
- **CI/CD·개발 인프라**: Git·Gerrit·Jenkins·Kubernetes·Envoy 훅과 작업 승인 카탈로그로 설정 변경·배포 작업을 검사합니다.
- **원격 접속·가상 머신**: Guacamole 원격 데스크톱, 관리 세션, QEMU·libvirt를 거치는 작업을 검사합니다.
- **취약점 대응**: nginx·CISA KEV 권고 감시, 가상 패치(미끼·임시 규칙), 업데이트 검증, 복구 절차를 한 홈에서 관리합니다.
- **여러 서버 정책 배포**: 독립 검증과 서명, 시범 배포, Fleet 허브-노드 공유로 여러 시스템에 같은 정책을 나눠 줍니다.
- **사건 조사와 규칙 검토**: 사건별 타임라인(`immunity incidents <id>`), 판정 근거, 방어 지식 그래프, 정상 업무 등록(`immunity keep`)으로 오탐을 줄입니다.

## 어떻게 쓰는지 (데모 대시보드 · HTTP 프록시 · AI 연결)

### 1) 설치하고 데모 대시보드 열기

Python 3.10 이상 새 가상 환경에서 v0.2.0 소스 zip을 설치합니다. **API 키는 필요 없습니다** — `immunity demo dashboard`는 임시 서버와 미리 준비한 모델 응답을 씁니다.

```sh
python3 -m venv .venv
source .venv/bin/activate   # Windows PowerShell: .\.venv\Scripts\Activate.ps1
python -m pip install https://github.com/dkssudgo112/dynamic-immunity/archive/refs/tags/v0.2.0.zip
immunity demo dashboard
```

- 위 명령은 **경량판**입니다. Coraza가 든 **웹판**은 [v0.2.0 릴리스](https://github.com/dkssudgo112/dynamic-immunity/releases/tag/v0.2.0)에서 운영체제·CPU에 맞는 `1web` 휠과 `SHA256SUMS`를 받아 `python -m pip install ./파일명.whl`로 설치하고 SHA-256을 먼저 대조합니다.
- [로컬 대시보드](http://127.0.0.1:9190)를 열고 **터미널에 표시된 일회용 코드를 5분 안에** 입력합니다. 로그인은 그 탭에서 1시간 유효합니다. Ctrl+C로 종료하면 임시 데이터가 정리됩니다.
- `--live`를 붙이면 연결한 실제 모델을 쓰며 비용이 들 수 있습니다. `immunity demo server`·`agent`·`cve`·`all`도 있습니다.

### 2) 운영 전에는 관찰 모드로 먼저

새 설치는 기본이 `enforce`(차단)입니다. 정상 업무에 미치는 영향을 먼저 보려면 **별도 홈**으로 관찰 모드를 띄웁니다. `protect`는 기존 관찰 홈을 임의로 차단 모드로 바꾸지 않습니다.

```sh
immunity --home "$HOME/.immunity-observe" init --mode observe --no-ai
immunity --home "$HOME/.immunity-observe" proxy --upstream http://127.0.0.1:8000 --listen 127.0.0.1:8081
```

1. 접속자 식별, 프록시 경유 횟수, 검사 지점까지 작업이 실제로 전달되는지 확인합니다.
2. `immunity keep`으로 정상 요청을 등록하고 `immunity keep list`, `immunity antibody list`, `immunity check-normal`을 확인합니다.
3. 과부하 처리와 백업·복구 방법, 저장 표본에 민감한 정보가 있는지도 봅니다.
4. 검토를 마친 뒤 해당 홈의 `config.json`에서 `"mode": "enforce"`로 바꾸고 재시작합니다. 일부 트래픽부터 적용하고 문제가 생기면 이전 설정을 복원합니다.

### 3) HTTP 프록시로 웹 서비스 보호

같은 서버 8000번 포트에서 웹 서비스를 운영한다면:

```sh
immunity --home "$HOME/.immunity-site" protect --ai --upstream http://127.0.0.1:8000
immunity --home "$HOME/.immunity-site" status --json
immunity --home "$HOME/.immunity-site" dashboard --port 9190
```

- `--ai`의 첫 실행 때 모델, 전송 범위, 권한, 예산을 정합니다. 모델 없이 로컬 규칙만 쓰려면 `--no-ai`입니다.
- `protect`는 Python 엔진으로 HTTP 프록시 **`127.0.0.1:8080`**을 기본 주소로 씁니다. 앞단에서 TLS를 처리하고 요청을 이 주소로 보내며 **원본 서버 직접 접근은 막습니다**.
- **시작할 때 미끼 경로 확인용 GET 요청**을 원본에 보내 기존 서비스 경로와 겹치는지 봅니다. 시작 로그에서 이 확인 결과를 살펴보세요.
- 상태 확인은 `immunity status --json`의 `engine.protect_last_decision.proxy` 시각이 새 요청 뒤 갱신됐는지로 합니다.
- Rust Edge·직접 TLS 종료가 필요하면 `proxy` 명령을 씁니다. `proxy --listen`의 기본값은 `0.0.0.0:8080`이라 원하지 않으면 `127.0.0.1`을 명시하세요.
- nginx·Traefik·Envoy 같은 앞단이 이미 있으면 `immunity protect --authz nginx`(또는 `traefik`·`envoy`)로 **`127.0.0.1:9191`** 인가 요청을 씁니다. 이 경로는 메타데이터만 보고 본문은 보지 않습니다.

### 4) 웹판 WAF: 관찰 → 검증 → 승인 → 차단

```sh
export IMMUNITY_HOME="$HOME/.immunity-web"
immunity waf status
immunity waf validate validation.jsonl --upstream http://127.0.0.1:8000 --on-error di --timeout-ms 100
immunity approvals show ID
immunity approvals approve ID
immunity waf status
```

- `validation.jsonl`은 정상 업무와 제한 업무를 독립적으로 라벨링한 요청 목록(`normal` / `restricted`)입니다. 헤더와 본문도 넣어 대표 표본을 준비합니다.
- 승인 후 `mode_on_restart`를 확인하고 **같은 원본 서버 주소로 프록시를 다시 시작**해야 차단이 켜집니다. 승인 없이 `--waf enforce`만 주면 시작을 거절합니다.
- 원복은 `immunity waf mode observe` 또는 `immunity waf mode off` 후 재시작이고, 이번 실행만 바꾸려면 `--waf observe`·`--waf off`를 붙입니다. 대기 중 요청과 기존 승인은 철회됩니다.
- 판정 차이는 `immunity waf review EVENT_ID normal|restricted`로 확정하고, 기존 외부 WAF와 비교할 때는 각 행에 `waf_blocked`를 넣어 `immunity waf compare review.jsonl --recorded`를 씁니다.

### 5) AI 연결과 권한·예산

```sh
immunity --home "$HOME/.immunity-site" ai catalog
immunity --home "$HOME/.immunity-site" ai setup
immunity --home "$HOME/.immunity-site" ai status
immunity --home "$HOME/.immunity-site" ai test PROFILE
immunity --home "$HOME/.immunity-site" ai usage --days 7
```

`ai catalog`는 네트워크 호출 없이 설치된 도구를 확인합니다. 전송 모드는 `off`(모델 호출 중지), `local`(숫자 루프백 주소만), `routed`(등록한 CLI와 외부 API 경로 허용) 중에서 고릅니다. 설정 화면의 역할 5는 사건 조사·권고 분석·연구를 함께 허용하고, 2는 연구만 허용합니다. `ai test`는 실제 호출이라 비용이 들 수 있습니다.

### 6) AI 에이전트 보호: Claude Code 훅 · MCP 프록시

```sh
immunity install-hooks                                   # 변경 내용 미리 보기
immunity install-hooks --write --scope project           # 프로젝트 설정 백업 후 훅 병합
immunity --home "$HOME/.immunity-site" protect --mcp SERVER -- COMMAND ARGUMENTS
immunity mcp pins                                        # 도구 정의 변경 검토·승인
```

훅은 도구 실행 전후에 작동하고, 무인 실행 환경에서는 `agent.headless`가 확인 요청을 어떻게 처리하는지 먼저 검토합니다. 업그레이드할 때는 신뢰할 홈을 지정해 훅을 다시 등록합니다. 훅만 쓸 때는 같은 홈에서 `immunity protect --worker`를 실행합니다. MCP 하위 프로세스에는 실행 경로·언어·임시 폴더 같은 환경 변수만 전달되며, 서버 인증은 서버 쪽에서 따로 설정합니다.

### 7) 알림과 승인 (Slack · Discord · Telegram)

봇을 만든 뒤 작업자 환경에 토큰을 두고 `~/.immunity-site/config.json`의 `outbox.channels`에 사용할 채널만 추가합니다. 알림만 받으려면 `"approvers": []`로 둡니다. 작업자를 재시작하면 `protect`와 함께 돌고 있으면 별도 작업자는 필요 없습니다. 대기 목록은 `immunity --home "$HOME/.immunity-site" approvals list`로 봅니다.

```json
{
  "outbox": {
    "channels": {
      "slack":    {"type": "slack",    "channel": "CHANNEL_ID", "approvers": ["MEMBER_ID"]},
      "discord":  {"type": "discord",  "channel": "CHANNEL_ID", "approvers": ["USER_ID"]},
      "telegram": {"type": "telegram", "chat": "CHAT_ID",       "approvers": ["USER_ID"]}
    }
  }
}
```

## 보안 · 운영 시 꼭 챙길 주의사항

- **Pre-release, 공개 16일째 신생 저장소입니다.** 2026-12-11 공개, ★ 94, 기여자 1명(커밋 326개), 릴리스 3개 모두 pre-release입니다. `SECURITY.md`는 스스로 **"틈틈이 유지하는 pre-release 프로젝트"**라고 밝히며 취약점 회신 7일, 수정은 더 걸릴 수 있다고 적고, 지원 버전은 최신 릴리스뿐입니다. 운영 핵심 경로에 바로 넣지 말고 관찰 모드·파일럿으로 먼저 검증하세요.
- **새 설치는 기본 차단(enforce)으로 시작합니다.** README도 "정상 업무에 미치는 영향을 먼저 살피려면 관찰 모드를 선택하라"고 안내합니다. `--mode observe` 홈에서 `keep` 목록을 쌓고 `check-normal`을 본 뒤에 `enforce`로 바꾸세요. 새로 배우는 규칙도 모드와 별개로 기본 하루 동안 관찰됩니다.
- **시작할 때 미끼 경로 확인용 GET 요청이 나갑니다.** `protect --upstream`·`proxy`는 유인 경로가 기존 서비스와 겹치는지 보려고 원본에 GET을 보냅니다. 우리 서비스 경로와 충돌하지 않는지, 접근 로그에 그 GET이 남는지 확인하세요. 웹판은 첫 프록시 실행·검증 때 번들에서 WAF 실행 파일을 꺼내 해시와 기동을 확인합니다.
- **원본 서버 직접 접근을 막고 바인딩을 확인하세요.** 트래픽은 `127.0.0.1:8080`으로 보내고 원본의 직접 접근을 제한하며 TLS는 앞단에서 끝냅니다. `protect`의 기본 프록시는 `127.0.0.1:8080`이지만 **`proxy --listen`의 기본값은 `0.0.0.0:8080`**이므로 원하지 않으면 루프백을 명시하세요. `server.trust_forwarded_for`(기본 `false`)는 신뢰하는 프록시 뒤에서만 켜고, 실제 프록시 수와 `forwarded_hops`가 맞는지 확인합니다.
- **AI 연결의 비용·권한·데이터 공유를 먼저 정하세요.** 첫 `--ai` 실행에서 모델·전송 범위·권한·예산을 정하고 `immunity ai usage --days 7`로 사용량을 봅니다. 역할 5는 사건·권고·연구 자료를 모두 허용하므로 연구만 필요하면 2를 고르고, `notify`·`propose`·`contain` 권한은 따로 줍니다. 모델이 보는 것은 사건의 정규화된 요청 줄(method·path·query·본문 발췌·UA), 엔진 결정, 집계이며, patrol은 보통 요청과 다른 클라이언트 요청도 보여 줍니다(`defender.timers.patrol`을 `0`으로 끔). `local` 모드도 로컬 서버가 요청을 다른 곳으로 보낼 수 있으니 서버 설정을 확인하고, 데이터 처리 정책이 맞는 제공자를 고르세요.
- **저장 데이터와 홈 권한**: 홈 디렉터리(`.immunity/` 또는 `--home` 경로, 예시 `~/.immunity-site/`)에 `config.json`(미끼용 가짜 자격 증명 포함), `immunity.db`(SQLite), `alerts.jsonl`이 쌓입니다. 이벤트는 최대 50,000행, 정상 요청 표본 최대 5,000건(표시 요청 본문은 4KB까지), `Authorization`·`Cookie`는 짧은 해시로 저장하고 자격 증명 형태 파라미터는 `<redacted>`로 바꿉니다. 다만 **`pin`·`otp`처럼 이름이 자격 증명처럼 보이지 않는 값은 보낸 그대로 저장될 수 있고**, 관찰 모드에서도 요청 일부·정상 표본·도구 인자가 저장됩니다. 홈 디렉터리 쓰기 권한을 제한하고 저장소에 커밋하지 마세요(`.gitignore`에 포함).
- **WAF는 쿠키·헤더·본문을 처리합니다.** 웹판 새 홈은 WAF 관찰로 시작하고, 승인 없이 `--waf enforce`만 지정하면 시작을 거절합니다. `--on-error deny`는 503을 반환해 정상 업로드에도 영향을 줄 수 있으므로 기본 `--on-error di`와 비교해 고르세요. 검사는 요청 단계만이고 본문은 앞부분 최대 64 KiB, 대상 8,192바이트 초과·포화·시간 초과는 "미확인"으로 처리됩니다. 처리 권한이 허용된 홈에서만 쓰고, 공개 자료 비교 수치를 그대로 믿지 말고 우리 서비스 표본으로 `waf validate`·`waf compare`를 먼저 돌리세요.
- **과부하 때 통과할 수 있습니다.** `server.max_wait_ms` 기본 50, `server.overload` 기본 `allow`라 대기 한도를 넘으면 Python 엔진이 판정하지 못하고 통과시킬 수 있습니다. `not_judged`를 확인하고 트래픽이 많은 서비스는 부하 시험과 한도 조정을 마치세요.
- **범위 밖을 알고 쓰세요.** 커널 수준 가시성(Falco·Tetragon·EDR), 대용량 DDoS, 보호 지점을 거치지 않는 공격, 모델 자체의 안전성(탈옥 저항)은 다루지 않습니다. 문서도 **패치·최소 권한·네트워크 분할을 대체하는 게 아니라 그 위에 얹는 층**이라고 말합니다.
- **학습하는 방어는 학습 자체가 공격 표면입니다.** 위협 모델은 과대 규칙(가용성 공격), 자기 독성, 거부권(veto), 심어 둔 표본, 작성기 조종, 미끼 규칙(red herring) 등을 정리하고, 범위·재생·관찰·만료·광범위 검사·정상 표본 5개 독립 클라이언트 조건 같은 대응을 적습니다. 그래도 오탐은 남을 수 있으니 `immunity antibody false-positive <id>`, `keep` 목록, 관찰 기간을 세트로 운용하세요.
- **신고·라이선스**: 취약점은 공개 이슈가 아니라 GitHub Security → **Report a vulnerability**(비공개 신고)로 보냅니다. 라이선스는 Apache-2.0, 제3자 고지는 `NOTICE`, 선택형 Linux 드라이버는 GPL-2.0-only입니다. 데모 표본 앱은 일부러 약하게 만든 것이라 취약점으로 접수하지 않는다고 명시돼 있습니다.

## 오늘의 실무 포인트 (인사이트)

**첫째, "AI 보안"이지만 요청 경로에 모델이 없습니다.** 흔한 LLM 기반 방어는 매 요청을 모델에게 물어보느라 지연·비용·프롬프트 인젝션이라는 새 위험을 들여옵니다. Dynamic Immunity는 **판정은 결정론적 로컬 규칙, AI는 요청 경로 밖에서 규칙을 제안·검증**하는 구조라서, "AI가 잘못 판단해 서비스가 막히면?"이라는 반대에 답하기 쉽습니다. 모델에는 승인·해제 권한이 없고, 새 규칙은 재현·관찰·만료를 거칩니다. 다만 이건 설계의 장점이지 성숙도의 증거는 아닙니다 — 16일 된 pre-release이므로 **관찰 모드 → `keep` 목록 → `check-normal` → 일부 트래픽 차단** 순서로 파일럿을 거치는 게 맞습니다.

**둘째, 금융·사내 시스템 관점에서 눈에 띄는 건 "관찰과 승인"을 기본값으로 둔 점입니다.** 웹판 WAF는 새 홈에서 관찰로 시작하고, 별도 라벨 검증과 담당자 승인 후 재시작해야 차단이 켜지며, 두 엔진의 판정 차이는 사람이 라벨링한 집계만 연구에 씁니다. 기존 ModSecurity·CRS·상용 WAF가 있으면 갈아치우기보다 **비교군으로 병존**시키고, 두 겹 차단은 각자 지키는 업무가 명확히 다를 때만 검증 후 켜세요(합집합은 어느 한쪽의 오차단도 포함). AI 에이전트 쪽은 Claude Code 훅·MCP 프록시를 `deny`/`ask`만 더하는 안전한 기본값으로 시험해 보기에 좋고, 도구 정의 변경 검토(`immunity mcp pins`)는 에이전트 보안 체크리스트로 바로 쓸 수 있습니다.

**셋째, 숫자는 우리 환경에서 다시 재야 합니다.** 학습 효과 수치는 생성된 8개 서비스 실험, WAF 비교는 서비스별 튜닝 없는 공개 자료 재생, 지연은 단일 클라이언트 루프백 측정입니다. 문서가 스스로 "실제 서비스와 제3자 재현은 아직 검증되지 않았다"고 밝히고, 로컬 측정 한 건으로 오차단률을 판단할 수 없다고 말합니다. 도입 검토라면 ① 우리 서비스 정상 요청 표본으로 `waf validate`·`waf compare`, ② 관찰 모드에서 `incidents`·`check-normal`으로 오탐 확인, ③ AI 연결 시 전송 범위(`local`/`routed`)·역할(2 vs 5)·예산 한도와 `ai usage` 확인, ④ 홈 디렉터리 권한과 저장 표본 점검 — 네 가지를 먼저 끝내는 것이 좋습니다.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요? 회사에서 상업적으로 써도 되나요?

네. **Apache-2.0** 라이선스라 상업적 사용·수정·재배포가 가능합니다. 제3자 구성요소 고지는 `NOTICE`, 릴리스 `1web` 휠의 제3자 라이선스는 `dynamic_immunity/_web/NOTICES.txt`에 들어 있고, 선택형 Linux 드라이버는 GPL-2.0-only입니다. 다만 OpenAI·Anthropic 같은 **유료 API 모델을 Defender로 연결하면 그 비용은 별도**이고(`immunity ai usage --days 7`로 확인), 모든 릴리스가 pre-release이며 **최신 릴리스만 지원**합니다.

### Q. 무엇을 막아 주나요? 어떤 시스템에 붙이나요?

요청과 도구 호출이 보호 지점을 지날 때 그 안에서 위험한 작업을 막습니다. 웹 서비스·API(Python·Rust 리버스 프록시, nginx 인가, ASGI·WSGI), AI 에이전트(Claude Code 훅, stdio MCP 프록시, 도구 정의 변경 검토), DB·캐시(PostgreSQL·MySQL·SQLite·Redis·Valkey·Memcached), Git·CI·Kubernetes·Envoy, Guacamole·QEMU·libvirt, 자산 명부·호스트 감사·OpenTelemetry가 대상입니다. 위협 모델은 신규 CVE 급속 악용, 머신 속도 스캔·크리덴셜 스터핑, SSRF, 인젝션, 간접 프롬프트 인젝션·도구 오염·자격 증명 탈취·메모리 오염 같은 에이전트 공격을 다룹니다. **커널 수준 가시성, 대용량 DDoS, 보호 지점을 거치지 않는 공격, 모델 자체의 탈옥 저항은 범위 밖**입니다.

### Q. AI가 규칙을 마음대로 바꾸거나 서비스를 막을 수 있나요?

모델은 **제안과 격리 요청만** 합니다. 클라이언트 해제, 규칙 폐기, 설정 변경, 도구 정의 변경 승인은 운영자 명령이고 모델에는 그런 도구가 없습니다. 새 규칙은 재현과 관찰(기본 24시간), 폭넓음 검사, 만료를 거치며, 정상 업무와 충돌하면 범위를 좁히거나 폐기합니다. 그래도 오탐은 남을 수 있어 `immunity antibody false-positive <id>`, 정상 업무 등록(`keep`), 관찰 기간을 함께 씁니다. **새 설치는 기본 차단 모드**이므로, 도입 전에는 별도 홈으로 `--mode observe`에서 시작해 검토 뒤 `enforce`로 바꾸세요.

### Q. 설치 방법과 지원 환경은?

Python **3.10 이상** 새 가상 환경에서 `python -m pip install https://github.com/dkssudgo112/dynamic-immunity/archive/refs/tags/v0.2.0.zip`으로 경량판을 설치하거나, [v0.2.0 릴리스](https://github.com/dkssudgo112/dynamic-immunity/releases/tag/v0.2.0)의 휠을 받습니다. 웹판 `1web` 휠은 **Linux x86-64 / macOS 15+ Apple Silicon / Windows x64**용 3종이고, 경량판은 `py3-none-any` 1종입니다. 받은 파일은 `SHA256SUMS`로 대조하고 `BUILDINFO.json`에서 소스 커밋과 의존성을 확인할 수 있습니다. Rust Edge 프록시는 Cargo로 따로 빌드하며, Linux·macOS·Windows를 지원합니다. 소스에서 웹 휠을 직접 빌드하려면 Go 1.25.6 이상과 고정된 CRS 소스가 필요하지만, 설치본에는 Go도 추가 규칙 다운로드도 필요 없습니다.

### Q. 데모에 API 키가 필요한가요? 어떻게 실행하나요?

필요 없습니다. `python -m pip install .../v0.2.0.zip` 뒤 **`immunity demo dashboard`**를 실행하고 [http://127.0.0.1:9190](http://127.0.0.1:9190)에서 터미널의 일회용 코드를 **5분 안에** 입력하면 됩니다. 임시 서버와 미리 준비한 모델 응답을 쓰고, Ctrl+C로 종료하면 임시 데이터가 정리됩니다. 실제 모델을 쓰려면 `--live`를 붙이면 되고 이때는 비용이 들 수 있습니다. `immunity demo server`·`agent`·`cve`·`all`도 있습니다.

### Q. 기존 WAF(ModSecurity·CRS·클라우드 WAF)가 있는데 바꿔야 하나요?

아니요. 문서는 기존 WAF가 있거나 새 WAF를 검토할 때 **"한쪽만 집행하고 다른 쪽은 관찰"하는 방식을 권장 도입 방식**으로 꼽습니다. DI 프록시에서 Coraza의 관찰 결과를 비교하거나, 기존 WAF의 판정 기록을 `immunity waf compare review.jsonl --recorded`로 재생해 비교합니다. 두 겹으로 차단하는 것은 각자 지키는 업무가 명확히 다를 때, 검증 후 승인한 홈에서만 켜며, 합집합은 어느 한쪽의 오차단도 모두 포함한다는 점을 기억하세요. 기존 WAF를 정책 집행기로 계속 쓰면서 DI가 내보내는 쪽은 문서상 **향후 선택지**이고 현재 내보내기 기능은 없습니다.

## 공식 링크 모음

- GitHub 저장소: [https://github.com/dkssudgo112/dynamic-immunity](https://github.com/dkssudgo112/dynamic-immunity)
- 릴리스: [v0.2.0 (pre-release)](https://github.com/dkssudgo112/dynamic-immunity/releases/tag/v0.2.0) · [v0.1.0](https://github.com/dkssudgo112/dynamic-immunity/releases/tag/v0.1.0) · [v0.0.3](https://github.com/dkssudgo112/dynamic-immunity/releases/tag/v0.0.3) · [v0.1.0에서 v0.2.0 변경 비교](https://github.com/dkssudgo112/dynamic-immunity/compare/v0.1.0...v0.2.0) · [소스 zip(v0.2.0)](https://github.com/dkssudgo112/dynamic-immunity/archive/refs/tags/v0.2.0.zip) · [SHA256SUMS](https://github.com/dkssudgo112/dynamic-immunity/releases/download/v0.2.0/SHA256SUMS) · [BUILDINFO.json](https://github.com/dkssudgo112/dynamic-immunity/releases/download/v0.2.0/BUILDINFO.json)
- README: [한국어 README.ko.md](https://github.com/dkssudgo112/dynamic-immunity/blob/main/README.ko.md) · [English README.md](https://github.com/dkssudgo112/dynamic-immunity/blob/main/README.md) · [변경 이력 CHANGELOG.md](https://github.com/dkssudgo112/dynamic-immunity/blob/main/CHANGELOG.md)
- 문서: [사용 설명서(한국어)](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/README.ko.md) · [CLI 레퍼런스(한국어)](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/cli.ko.md) · [웹 방화벽 관찰과 승인](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/waf.ko.md) · [AI Gateway](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/ai-gateway.ko.md) · [안전과 저장 항목](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/safety.md) · [위협 모델](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/threat-model.md) · [아키텍처](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/architecture.md) · [서버 배포](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/deployment.md) · [데이터베이스](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/databases.ko.md) · [제품 훅](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/extensions.ko.md) · [방어 규칙 수명주기](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/rules.md) · [Arena League](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/arena-league.ko.md) · [Memory Dreaming](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/dreaming.ko.md) · [방어 지식](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/knowledge.md) · [기업 정책](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/enterprise.ko.md) · [Fleet](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/fleet.md) · [문서 전체 목록](https://github.com/dkssudgo112/dynamic-immunity/tree/main/docs)
- 소개 영상(v0.1.0): [한국어 MP4](https://github.com/dkssudgo112/dynamic-immunity/releases/download/v0.1.0/dynamic-immunity-0.1.0-ko.mp4) · [English MP4](https://github.com/dkssudgo112/dynamic-immunity/releases/download/v0.1.0/dynamic-immunity-0.1.0-en.mp4)
- 검증·벤치마크: [WAF 로컬 승인 측정](https://github.com/dkssudgo112/dynamic-immunity/blob/v0.2.0/benchmarks/results/waf/approved-loopback.json) · [WAF 재현 절차](https://github.com/dkssudgo112/dynamic-immunity/blob/main/benchmarks/external/WAF.md) · [외부 벤치마크 목록(AgentDojo 등)](https://github.com/dkssudgo112/dynamic-immunity/blob/main/benchmarks/external/DISCOVERY.md) · [HTTP 성능](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/performance.md) · [연구 근거와 한계](https://github.com/dkssudgo112/dynamic-immunity/blob/main/docs/research-evidence.ko.md)
- 이슈·PR·CI: [https://github.com/dkssudgo112/dynamic-immunity/issues](https://github.com/dkssudgo112/dynamic-immunity/issues) · [https://github.com/dkssudgo112/dynamic-immunity/pulls](https://github.com/dkssudgo112/dynamic-immunity/pulls) · [CI 테스트 워크플로](https://github.com/dkssudgo112/dynamic-immunity/actions/workflows/ci.yml)
- 보안·라이선스·기여: [SECURITY.md](https://github.com/dkssudgo112/dynamic-immunity/blob/main/SECURITY.md) · [비공개 취약점 신고](https://github.com/dkssudgo112/dynamic-immunity/security/advisories/new) · [LICENSE](https://github.com/dkssudgo112/dynamic-immunity/blob/main/LICENSE) · [NOTICE](https://github.com/dkssudgo112/dynamic-immunity/blob/main/NOTICE) · [CONTRIBUTING.md](https://github.com/dkssudgo112/dynamic-immunity/blob/main/CONTRIBUTING.md)

> 기준: 저장소 메타데이터(별 94 · 포크 19 · 열린 이슈 1 · 열린 PR 0 · API `open_issues_count` 1 · 닫힌 이슈 4 · 병합된 PR 4 · 기여자 1명 · 커밋 326개 · 생성 2026-12-11 17:41 KST · `pushed_at` 2026-12-27 12:22 KST · 릴리스 3개 모두 pre-release · 최신 v0.2.0 게시 2026-12-22 11:29 KST · Apache-2.0)는 2026-12-27 22:15 KST GitHub API 조회 값입니다. 기능·명령·측정치·보안 내용은 같은 날 저장소의 `README.ko.md`, `README.md`, `CHANGELOG.md`, `SECURITY.md`, `docs/waf.ko.md`, `docs/README.ko.md`, `docs/cli.ko.md`, `docs/safety.md`, `docs/threat-model.md`와 v0.2.0 릴리스 노트를 확인해 정리했습니다. 수치와 기능은 이후 바뀔 수 있습니다.
