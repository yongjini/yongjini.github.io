---
layout: post
title: "[오픈소스 추천] Synthadoc — 문서를 출처 줄까지 인용하는 셀프호스팅 LLM 위키"
description: "PDF·PPT·웹·유튜브를 출처 줄까지 인용하는 Markdown LLM 위키로 컴파일하는 셀프호스팅 Synthadoc. RAG와 다른 점, v1.6.0 팀 권한·HTTPS, pip·Docker 설치, 보안 주의점을 정리했습니다."
date: 2026-12-27 12:25:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "Synthadoc", "LLM위키", "RAG대안", "Obsidian", "MCP"]
image:
  path: /images/synthadoc-graph.png
  alt: "Synthadoc 5,000페이지 위키 클러스터 그래프 화면"
permalink: /synthadoc-self-hosted-llm-wiki/
---

사내 문서에 질문하는 RAG 챗봇은 보통 **질문하는 순간** 문서 조각을 검색해 답을 만듭니다. 질문이 끝나면 근거는 사라지고, 어떤 문서의 어느 부분이 답을 뒷받침했는지 나중에 추적하기 어렵습니다. [axoviq-ai/synthadoc](https://github.com/axoviq-ai/synthadoc)은 이 순서를 뒤집습니다. 문서를 넣는 **수집(ingest) 시점에 LLM으로 합성해 Markdown 위키 페이지로 컴파일**해 두고, 질문할 때는 이미 교차 링크된 위키를 읽어 **출처 줄 번호까지** 붙여 답하는 **셀프호스팅 LLM 위키 엔진**입니다. 저장소 설명 그대로 "an open-source, self-hosted, self-improving LLM wiki and knowledge compiler. A RAG alternative with MCP, Obsidian and team sign-in"입니다.

2026-04-11에 공개된 이래 2026-12-27 기준 별(★) **2,132개**를 모았고, 2026-12-22(UTC) 공개된 최신판 **`v1.6.0 - Synthadoc Community Edition`**에서는 팀 단위 공유를 위한 로그인·4단계 권한·API 키·내장 HTTPS가 들어왔습니다. 라이선스는 **AGPL-3.0**입니다.

> **이미지 안내**: 맨 위 이미지는 Synthadoc 웹 UI의 **Graph 탭** 화면(5,000페이지 테스트 위키)입니다. 상단 문구 그대로 노드 5,000개·엣지 100,801개를 24개 클러스터로 요약했고, 버블마다 대표 페이지 이름이 붙어 있으며 클릭하면 해당 클러스터 안 페이지를 펼쳐 볼 수 있습니다. README는 이 규모의 클러스터 개요가 약 6초 만에 열린다고 설명합니다. 화면 속 페이지 이름은 일부가 `...`로 잘려 있고, 아래 표의 별 수치는 2026-12-27 GitHub API 조회 값입니다.

## 3줄 핵심 요약

- **수집 시점에 컴파일하는 위키**: PDF·DOCX·PPTX·XLSX/CSV·Markdown·TXT·이미지(비전)·웹 페이지·YouTube 자막·AI 세션 기록(`.jsonl`)을 LLM으로 합성해 `[[위키링크]]`로 연결된 Markdown 페이지로 만듭니다. 결과물은 평범한 Markdown + YAML front matter라 Obsidian에서 바로 열고 git으로 백업할 수 있으며, OKF v0.3 번들로 내보낼 수도 있습니다. CLI, 웹 UI(`/app`), Obsidian 플러그인, REST API, MCP 서버(12개 도구)로 씁니다.
- **줄 단위 인용과 감사 추적**: 모든 주장에 `^[file:L-L]` 형식의 출처 줄 인용을 붙이고, 인용이 실제 원문에 근거하는지 `audit citations --faithfulness`로 검증합니다. 수집·질의·상태 변경·비용 이력은 추가 전용 SQLite `audit.db`에 남고, 비용은 소프트 경고·하드 차단 임계값으로 제어합니다. 모순 해결·고아 페이지 링크·깨진 인용 수정 등 9종 유지보수 워크플로가 diff 확인 후 롤백 가능한 방식으로 위키를 유지합니다. Python 3.11+ · AGPL-3.0.
- **v1.6.0 팀 공유, 기본은 로컬 우선**: 기본값은 `127.0.0.1` 바인딩·로그인 없음(로컬 우선)이고, `[auth] enforce = true` 한 줄로 **viewer·contributor·operator·admin 4단계 권한**, 임시 비밀번호, 만료·즉시 폐기가 되는 API 키, 루프백 전용 관리자 키, 스테이징 검토, 내장 HTTPS(TLS 1.2+)를 켭니다. Docker 이미지 `chenp/synthadoc`(amd64·arm64)으로 컨테이너 하나에 위키 하나를 서빙합니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [axoviq-ai/synthadoc](https://github.com/axoviq-ai/synthadoc) (2026-04-11 공개) |
| 별 · 포크 · 열린 이슈 · 구독자 | ★ 2,132 · 포크 192 · 열린 이슈 6 · 구독자 18 (2026-12-27 12:25 KST GitHub API 조회 기준) |
| 최신 버전 | `v1.6.0` — Synthadoc Community Edition (2026-12-22 18:54 UTC / 12-23 03:54 KST 릴리스 · 팀 로그인·4단계 권한·API 키·스테이징 검토·내장 HTTPS) |
| 최근 푸시 | 2026-12-27 11:34 KST (`pushed_at` 2026-12-27 02:34 UTC), 기본 브랜치 `main` |
| 언어 · 라이선스 | Python 3.11+ (엔진) · TypeScript(웹 UI·Obsidian 플러그인, 플러그인 빌드에 Node.js 22+) · **AGPL-3.0** |
| 실행 형태 | pip 패키지 · Docker 이미지 `chenp/synthadoc`(linux/amd64·arm64) · 웹 UI(`/app`) · Obsidian 플러그인(번들) · CLI · MCP 서버 |
| 기본 포트 | `7070` (`http://localhost:7070/app`, 기본 바인딩 `127.0.0.1`) |
| 프로젝트 규모 | AI 에이전트 12종 · 스킬 10종 · MCP 도구 12종 · CLI 명령 79개 · Obsidian 명령 15개 · 유지보수 워크플로 9종 · 도메인 템플릿 30개(9개 분류) — README 배지 기준 |
| 지원 LLM | Gemini(기본, 무료 티어) · Anthropic · OpenAI · DeepSeek · MiniMax · Qwen · Kimi · Groq · Ollama(로컬, GPU 필요) · Claude Code/Opencode CLI(구독만 있으면 API 키 불필요, Docker 미지원) |
| 공식 사이트 · 문서 | [axoviq.com/resources/synthadoc](https://axoviq.com/resources/synthadoc) · [Quick Start](https://github.com/axoviq-ai/synthadoc/blob/main/docs/user-quick-start-guide.md) · [Docker](https://github.com/axoviq-ai/synthadoc/blob/main/docs/docker-deploy.md) · [인증 핸드북](https://github.com/axoviq-ai/synthadoc/blob/main/docs/auth-handbook.md) |

## 프로젝트 소개: Synthadoc이란?

Synthadoc은 "LLM이 위키를 대신 유지하게 하자"는 아이디어에서 출발한 **LLM 지식 컴파일러**입니다. README는 Andrej Karpathy의 "The LLM should be able to maintain a wiki for you"(LLM Wiki gist)를 영감으로 인용합니다. 보통의 지식관리 도구가 질문 시점에 검색·요약하는 것과 달리, Synthadoc은 원문 문서를 넣을 때마다 LLM이 기존 위키와 대조해 페이지를 쓰고 교차 링크(`[[wikilink]]`)를 걸며, 모순·고아 페이지·오래된 내용을 표시합니다. 새 문서 하나가 조각 하나를 덧붙이는 게 아니라 **위키 전체를 더 촘촘하게 연결**하는 구조이고, 질문은 그렇게 만들어진 위키를 읽어 출처 줄을 밝히며 답합니다.

### 기존 RAG · NotebookLM과 무엇이 다른가

README가 스스로 "일반적인 RAG · Gemini Notebook(구 NotebookLM) · Notion AI"와 비교한 표를 근거로 정리한 차이입니다(프로젝트 측 주장).

| 항목 | 일반적인 RAG | Synthadoc |
| :--- | :--- | :--- |
| 지식이 만들어지는 시점 | 질문할 때 문서 조각을 검색해 합성 | 문서를 넣을 때 위키 페이지로 **컴파일** |
| 결과물 | 벡터 저장소 안의 조각, 일시적인 답변 | 편집·열람 가능한 **Markdown 위키**(도구 없이도 읽힘) |
| 인용 | 문서 단위이거나 불명확한 경우가 많음 | `^[file:L-L]` **줄 단위 인용** + 인용 충실도 검사 |
| 모순 | 서로 다른 내용이 조용히 섞임 | `status: contradicted`로 표시하고 해결 워크플로로 유도 |
| 감사·비용 | 대개 없음 | `audit.db`(원문 해시·토큰·비용·이벤트), 비용 경고·차단 임계값 |
| 팀 공유 | 별도 호스팅 제품에 의존 | v1.6.0 로그인·4단계 권한·HTTPS를 내 서버에서 |

### 위키를 신뢰할 수 있게 만드는 장치들

- **수집 시점 합성과 상태 기계**: 페이지는 `draft → active → contradicted / stale → archived` 5단계 상태를 갖습니다. BM25 검색 색인에는 `active`와 `stale` 페이지만 들어가고, 아카이브하면 다른 페이지에 남은 `[[slug]]` 링크도 함께 정리됩니다.
- **모순 탐지와 사람 검토 보호**: 새 원문이 기존 내용과 충돌하면 페이지를 `status: contradicted`로 표시합니다. `active`로 승격된(사람이 검토한) 페이지는 덮어쓰지 않고, 충돌하는 원문을 검토 대상으로 올립니다.
- **적대적 2차 LLM 검토**: 별도 LLM 패스가 과장된 주장·근거 없는 최상급 표현·이견이 있을 법한 사실을 페이지별로 표시하고, 설정된 임계값을 넘으면 페이지를 자동으로 `contradicted`로 내립니다.
- **말단 인용 검증**: `^[file:L-L]` 인용, Obsidian Source Viewer, PDF 페이지 매핑, 깨진 인용 린트에 더해, 인용된 줄이 정말 그 주장을 뒷받침하는지 LLM으로 확인하는 `audit citations --faithfulness`(페이지별 캐시)가 있습니다.

### 감사 로그(`audit.db`)와 비용 제어

위키마다 세 가지 기록이 남습니다. 사람이 읽는 `log.md`, JSON 라인으로 회전 저장되는 `.synthadoc/logs/synthadoc.log`, 그리고 **추가 전용 SQLite `audit.db`**입니다. `audit.db`에는 수집·질의·페이지 상태 변경·비용 이벤트가 원문 해시, 토큰 수, 타임스탬프와 함께 기록되어 "무엇이 언제, 누구에 의해, 얼마의 비용으로 바뀌었나"를 나중에 확인할 수 있습니다.

```bash
synthadoc audit history -w my-wiki      # 수집 이력: 원문·페이지·토큰·비용
synthadoc audit queries -w my-wiki      # 질의 이력: 질문·하위 질문·토큰·비용
synthadoc audit cost --days 7 -w my-wiki  # 토큰·비용 합계와 일별 내역
synthadoc audit events -w my-wiki       # 모순 발견·자동 해결·비용 차단 이벤트
```

비용은 작업별 토큰·비용 기록 위에 **소프트 경고(soft-warn)와 하드 차단(hard-gate) 임계값**을 둘 수 있고, 임베딩·LLM 응답·제공자 프롬프트 3층 캐시로 같은 작업을 반복해도 토큰이 거의 들지 않습니다. README가 Claude Haiku 5.5로 측정한 수치는 17페이지 배치 수집 약 **4센트**, 린트 1회 약 **1센트**, 모순 해결(2페이지) 약 **2센트**, 고아 페이지 해결(5페이지) 약 **7센트**입니다. README는 수집·질의·린트·유지보수 모두에 작은 모델로 충분하다고 적습니다(Claude Haiku 5.5, DeepSeek 비사고 모드, MiniMax M3 `thinking = "disabled"` 등).

### 9종 유지보수 워크플로 — "알아서 고치되, 승인 전에는 쓰지 않는다"

| 워크플로 | 하는 일 |
| :--- | :--- |
| Contradiction resolver | 모순 표시된 페이지를 충돌 원문과 대조해 재작성안 제시 → 승인 후 적용 → 재린트 |
| Stale-pages bulk reingest | 오래된(stale) 페이지를 찾아 차례로 재수집한 뒤 린트 |
| Page-by-slug reingest | 지정한 페이지 하나를 상태와 무관하게 재수집 |
| Orphan resolver | 들어오는 링크가 없는 고아 페이지에 관련 페이지로의 자연스러운 `[[wikilink]]` 제안 |
| Broken wikilinks scan and fix | 존재하지 않는 `[[slug]]` 참조를 찾아 수정안 제시 |
| Broken citation resolver | 깨지거나 범위를 벗어난 `^[file:L-L]` 인용 표식을 고침 |
| Content health resolver | 중복 섹션(LLM 없이 병합), 빈 섹션, 깨진 마크다운 구조를 진단·수정 |
| Lint run and full report | 전체 린트를 돌리고 보고서를 한 번에 정리 |
| Scaffold and report | `index.md`·`purpose.md`·`AGENTS.md`·`CLAUDE.md`·`GEMINI.md` 재생성 |

모든 워크플로는 웹 채팅 UI나 `synthadoc workflow` CLI에서 대화형으로 돌고, **쓰기 전에 diff를 보여 주고 승인을 기다리며, 쓰기 전 스냅샷을 남겨 롤백**할 수 있습니다. 콘텐츠 건강 검사는 LLM 없는 빠른 휴리스틱 스캐너가 수집·워크플로 쓰기·전체 린트 직후마다 돌아 문제 페이지를 먼저 표시합니다.

### 검색·확장성·연동

- **하이브리드 검색**: BM25 키워드 검색에 로컬 임베딩(`BAAI/bge-small-en-v1.5`, 약 65MB) 의미 검색을 융합합니다. `pip install "synthadoc[vectors]"` 또는 Docker 이미지에 기본 포함됩니다. README 기준으로 2,000페이지 위키의 키워드 검색은 약 20ms, 의미 검색은 "내 말로 물어본 질문"의 상위 5위 적중률을 48%에서 70%로 올렸다고 합니다. 단, README는 **중국어·일본어·한국어(CJK) 텍스트는 키워드 검색에 남는다**고 명시합니다.
- **지식 그래프**: `[[위키링크]]`와 같은 원문에서 나온 페이지끼리를 잇는 가중 엣지, Louvain 클러스터링을 웹 UI Graph 탭에서 봅니다. 300페이지를 넘는 위키는 클러스터 개요로 열리고(이미지가 그 화면), 5,000페이지도 약 6초에 60fps로 그린다고 합니다.
- **위키 간 질의(Cross-wiki)**: 등록된 여러 위키에 질문 하나를 동시에 보내 `[[wiki-name::PageTitle]]` 형식 인용이 붙은 답을 합성합니다. 로그인이 켜져 있으면 위키 간 키(`cross-wiki link`)를 링크해야 하고, `sensitive`로 지정한 위키는 허용하지 않은 코디네이터의 읽기를 거부합니다.
- **컨텍스트 팩·내보내기**: 목표를 하위 질문으로 쪼개 토큰 예산(기본 4,000) 안의 인용 팩을 만드는 `synthadoc context build`, 그리고 `llms.txt`·`llms-full.txt`·GraphML·JSON·OKF v0.3 번들 내보내기(추가 LLM 호출 0회)를 지원합니다.
- **MCP 서버(도구 12개)**: Claude Desktop(stdio), Claude Code(SSE), n8n·LangGraph(HTTP/SSE)에 연결해 위키를 AI 에이전트의 지식·기억으로 씁니다.
- **도메인 템플릿 30개**: business·education·finance·healthcare·legal·operations·real-estate·research·technology 9개 분류로 나뉜 템플릿이 에이전트 지침·라우팅·시작 페이지를 미리 갖춰 줍니다.

## v1.6.0 핵심 변화: 팀 공유·권한·HTTPS

v1.6.0은 "한 사람의 로컬 도구"였던 Synthadoc에 **팀·조직이 함께 쓰는 지식 플랫폼** 기능을 더한 릴리스입니다. 그래도 기본값은 로컬 우선 그대로라, `[auth] enforce = true`를 켜기 전까지는 아무것도 바뀌지 않습니다.

### 4단계 역할 — 뒤로 갈수록 앞 역할을 포함

| 역할 | 할 수 있는 일 |
| :--- | :--- |
| **viewer** | 질문하고 읽기 |
| **contributor** | viewer에 더해 소스 수집(ingest). 단 `--force` 재수집은 불가 |
| **operator** | contributor에 더해 유지보수 워크플로 실행, 스테이징된 페이지 승격·폐기 |
| **admin** | operator에 더해 사용자·API 키·감사 로그·스케줄 작업·비용·정책 관리 |

모든 API 경로, MCP 도구, 채팅 동작이 호출자의 역할로 검사되고, 역할 분류가 없는 것은 **기본 거부(deny by default)**입니다.

### 로그인·키·검토·암호화

- **사람은 비밀번호, 프로그램은 API 키**: 임시 비밀번호는 첫 로그인 때 반드시 바꿔야 하고, 비밀번호는 Argon2id로 저장되며 12~128자·흔한 비밀번호 금지·사용자 이름 포함 금지 정책을 따릅니다. 로그인 추측은 지연(throttle)시키되 계정을 잠그지는 않습니다. 세션은 유휴 12시간·전체 7일 고정입니다.
- **이름이 붙은 API 키**: 만료 기한, 만료 전 경고, 즉시 폐기(`key revoke`)를 지원합니다. CI·스크립트·MCP 클라이언트마다 키를 하나씩 발급합니다.
- **루프백 전용 관리자 키**: 서버가 도는 같은 컴퓨터의 CLI만 쓸 수 있고, CLI는 그 키를 자기 것을 증명한 서버에만 보냅니다.
- **스테이징 검토**: 정책을 켜면 새 페이지가 `wiki/candidates/`에 대기하고 operator가 승격·폐기합니다. 감사 로그에 **누가 승격·폐기했는지** 남고, 검토자는 자기가 연 텍스트만 승인할 수 있습니다. contributor는 대기 페이지를 읽을 수는 있지만 승격·폐기는 operator 권한입니다. 템플릿(`--template`)으로 설치하면 기본으로 켜지고, 일반 설치·데모는 꺼져 있습니다.
- **내장 HTTPS**: `[server] tls_cert`와 `tls_key`에 인증서·키를 가리키면 서버가 직접 HTTPS(TLS 1.2 이상, 현대 암호 스위트만)를 서빙합니다. 시작 시 인증서를 검사하고 만료를 경고합니다. 리버스 프록시나 터널을 앞에 두는 구성도 지원합니다.
- **계정 책임 추적**: 감사 로그에 작업한 사람이 남고, 키와 비밀번호는 로그에 나타나지 않으며, 원문 URL에 섞인 비밀 값(`?api_key=...`)은 경고 후 표시되는 곳마다 마스킹합니다.
- **Docker 강화**: 이미지가 임의의 사용자 ID(`--user`)로 돌고, `SYNTHADOC_HOME`을 위한 `/state` 마운트를 제공하며, 상태 저장소가 망가진 위키는 헬스 체크가 보고합니다. CLI가 쓴 파일이 더 이상 전 사용자 쓰기 가능(world-writable)이 아니고, 백업은 소유자 전용 권한으로 만들어집니다.

### 팀 공유 켜는 명령 (README 검증 예시)

```bash
synthadoc user add --name dan --role admin -w my-wiki        # 첫 관리자; 비밀번호는 두 번 묻습니다
synthadoc stop -w my-wiki                                    # 서버를 멈춘 뒤
# my-wiki/.synthadoc/config.toml 의 [auth] 에서 enforce = true 로 변경
synthadoc serve -w my-wiki                                   # 이제 웹 UI는 로그인, API는 키 필요
synthadoc key create --name ci-ingest --role contributor --expires 90d -w my-wiki
```

v1.6.0 이전에 만든 위키는 `config.toml`이 자동으로 다시 쓰이지 않으므로 `[auth]` 절을 직접 추가해야 합니다. Docker에서 로그인을 켜면 사용자·키 저장소가 컨테이너와 함께 사라지지 않도록 `-v synthadoc-state:/state -e SYNTHADOC_HOME=/state`를 붙입니다.

## 어디에 쓰면 좋을까?

### 1. 개인 연구자·1인 지식 노동자

논문·보고서·강의 영상·웹 자료를 주제별 위키로 쌓아 두고 Obsidian에서 읽는 개인 지식 관리에 맞습니다. 결과물이 Markdown 파일이라 도구가 없어도 읽히고 git으로 버전 관리할 수 있습니다. 혼자 쓸 때는 로그인을 켜지 않고, 무료 티어 Gemini Flash나 GPU가 있는 PC의 Ollama로 비용 없이 돌릴 수 있습니다.

### 2. 소규모 팀(3~20명)의 내부 지식베이스

부서 규정·매뉴얼·기술 문서를 한 위키로 모으고, v1.6.0의 4단계 권한으로 "질문만 하는 사람(viewer) · 원문을 올리는 사람(contributor) · 검토하고 승격하는 사람(operator) · 관리자(admin)"를 나누는 구성입니다. 스테이징 검토와 감사 로그로 "누가 무엇을 승인해 위키에 넣었는지" 남길 수 있고, CI·MCP 클라이언트는 API 키로 붙입니다.

### 3. 규제·컴플라이언스에 민감한 조직

금융·보안처럼 근거 추적이 중요한 조직에서 **주장마다 원문 줄을 인용**하고, 수집·질의·상태 변경·비용을 `audit.db`에 남기며, 민감 정보(API 키·이메일·주민번호·신용카드·사용자 패턴)를 `[REDACTED]`로 마스킹하는 `retract` 기능은 감사 대응에 유리한 요소입니다. 다만 라이선스(AGPL-3.0)와 외부 LLM API로 원문이 나가는 문제를 먼저 검토해야 합니다.

### 4. AI 코딩 에이전트의 '기억'으로

MCP 도구 12개로 Claude Code·Claude Desktop이 위키를 검색·읽기·쓰기하게 하거나, `context build`로 만든 인용 팩을 다른 LLM 대화에 근거 자료로 붙일 수 있습니다. `AGENTS.md`·`CLAUDE.md`·`GEMINI.md` 지침 파일을 scaffold가 함께 갱신합니다.

## 어떻게 쓰는지 (설치 · 빠른 시작 · Docker)

### 1) pip으로 설치하고 데모 위키 띄우기 (Python 3.11+)

Node.js·Git·빌드 도구는 필요 없습니다. 의미 검색까지 포함한 설치를 권장합니다.

```bash
pip install "synthadoc[vectors]"   # recommended — includes semantic search
pip install synthadoc              # lightweight install, no semantic search
synthadoc --version                # confirm it works
```

'History of Computing' 데모 위키를 설치하고 서버를 시작합니다(기본 바인딩 `http://localhost:7070`, 콘솔이 붙는 전면 실행이 아니면 `--background`).

```bash
synthadoc install history-of-computing --target ~/wikis --demo
synthadoc serve -w history-of-computing
# 백그라운드로 띄우려면
synthadoc serve -w history-of-computing --background
# 멈추려면
synthadoc stop -w history-of-computing
```

서버가 떠 있는 동안 Obsidian 플러그인·CLI 수집·질의가 모두 이 서버와 통신합니다. 로그는 `<wiki>/.synthadoc/logs/synthadoc.log`에 남습니다.

### 2) LLM API 키 설정

LLM API 키가 **하나 이상** 필요합니다(Claude Code나 Opencode를 제공자로 쓰면 별도 API 키가 필요 없습니다). 기본 제공자는 무료 티어 Gemini Flash(15 RPM·하루 100만 토큰, 카드 등록 없음)이고 키는 [aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)에서 만듭니다.

```bash
# macOS / Linux — ~/.bashrc 또는 ~/.zshrc에 넣으면 유지됩니다
export GEMINI_API_KEY=AIza…          # default — free tier, 1M tokens/day
export ANTHROPIC_API_KEY=sk-ant-…    # paid — highest quality
export OPENAI_API_KEY=sk-…           # paid
export MINIMAX_API_KEY=…             # paid
export DEEPSEEK_API_KEY=…            # paid — text rates (no image support)
export TAVILY_API_KEY=tvly-…         # web search (optional)
```

웹 검색 수집(`search for: …`)을 쓸 때만 Tavily 키가 추가로 필요합니다. 제공자를 바꾸려면 `<wiki-root>/.synthadoc/config.toml`의 `[agents]`에서 `default =` 줄을 바꾸고 `synthadoc serve`를 재시작합니다.

```toml
[agents]
default = { provider = "anthropic", model = "claude-haiku-5-5" }
```

### 3) 내 위키 만들고 문서 수집하기

```bash
synthadoc templates list
synthadoc install my-market-wiki --target ~/wikis --template research/market-research
synthadoc use my-market-wiki   # 기본 위키로 지정 — 이후 -w 생략 가능

# 템플릿 없이 도메인 설명만 줄 수도 있습니다
synthadoc install my-wiki --target ~/wikis --domain "Your domain description"
```

설치가 끝나면 위키 폴더에 `seeds.md`(도메인별 시작 안내)가 생깁니다. 원문은 `raw_sources/`에 넣거나 URL로 바로 수집합니다.

```bash
synthadoc ingest raw_sources/ --batch          # 로컬 파일 일괄 수집
synthadoc ingest "https://example.com/report"  # 웹 URL
synthadoc ingest "search for: Bank of Canada rate outlook 2025"  # 웹 검색(Tavily 키 필요)
synthadoc jobs list                            # 작업 진행 확인
```

템플릿 설치는 새 페이지를 `candidates/`에 대기시키므로 검토 후 승격합니다.

```bash
synthadoc candidates list
synthadoc candidates promote --all     # 또는 개별 slug로 승격
synthadoc candidates discard <slug>
synthadoc staging policy all           # 검토 정책을 직접 바꿀 때
```

### 4) 질문 · 린트 · 유지보수 워크플로

```bash
synthadoc query "What are the current consumer confidence trends in Canada?"
synthadoc lint run              # 페이지 검증, 깨끗한 draft를 active로 승격
synthadoc lint report           # 문제와 인용 위반 확인
synthadoc scaffold              # index.md를 더 풍부한 카테고리 링크로 재생성
synthadoc status                # 페이지 수·상태·작업 큐 확인
```

린트와 scaffold는 기본으로 매주 일요일 오전 2시·3시에 예약 실행되고, `index.md`·`purpose.md`에서 `<!-- synthadoc:scaffold -->` 표시 위에 사용자가 쓴 내용은 덮어쓰지 않습니다. 유지보수 워크플로는 이렇게 실행합니다.

```bash
synthadoc workflow list
synthadoc workflow run --name contradiction-resolver -w my-wiki
synthadoc workflow run --name orphan-resolver -w my-wiki
synthadoc workflow run --name broken-citation-resolver -w my-wiki
synthadoc workflow run --name content-health -w my-wiki
```

MCP 서버에 Claude Code를 붙이는 명령은 이렇습니다(포트는 `synthadoc serve`가 알려 준 값).

```bash
claude mcp add --transport sse synthadoc-my-market-wiki http://localhost:7070/mcp/sse
```

### 5) Docker로 실행하기

Python·pip 없이 컨테이너만으로 돌립니다. 한 컨테이너가 위키 하나를 서빙하고, HTTP API·웹 UI(`/app`)·MCP(`/mcp`)가 위키의 포트 하나를 함께 씁니다. 아래는 Docker 가이드의 Linux/macOS 명령 그대로입니다(Windows는 경로 형식과 줄바꿈만 다릅니다).

```bash
mkdir -p ~/wikis
docker run --rm -v ~/wikis:/wikis chenp/synthadoc:latest \
  synthadoc install history-of-computing --target /wikis --demo
```

`~/wikis/.env`에 LLM API 키를 적습니다(명령줄 `-e KEY=value` 금지 — 셸 히스토리에 남습니다).

```bash
# ~/wikis/.env
MINIMAX_API_KEY=sk-...
# optional — enables web search ingest
TAVILY_API_KEY=tvly-...
```

`~/wikis/history-of-computing/.synthadoc/config.toml`의 `[agents]`에서 고른 제공자와 같은 키를 쓰도록 `default =`를 바꾼 뒤 컨테이너를 띄웁니다. 포트는 `-p` 양쪽에 같은 번호로, `127.0.0.1`을 붙여 이 컴퓨터에서만 닿게 합니다.

```bash
docker run -d --name history-of-computing \
  -v ~/wikis/history-of-computing:/wiki \
  -p 127.0.0.1:7070:7070 \
  --env-file ~/wikis/.env \
  chenp/synthadoc:latest
```

브라우저에서 `http://localhost:7070/app`을 열거나, 컨테이너 안에서 CLI를 실행합니다.

```bash
docker exec history-of-computing synthadoc query "Who was Alan Turing?"
docker exec history-of-computing synthadoc lint run --wait
```

Docker Compose를 쓸 때는 공식 `single-wiki.yml`을 받아 `.env`에 `WIKI_PATH`와 API 키를 넣고 띄웁니다.

```bash
cd ~/wikis
curl -fsSL -o docker-compose.yml https://raw.githubusercontent.com/axoviq-ai/synthadoc/main/docker/compose/single-wiki.yml
docker compose up -d
```

기억할 점: `config.toml`을 고치면 `docker restart <컨테이너>`, `.env`를 바꾸면 컨테이너를 지우고 다시 만들어야 합니다. 예약 작업은 컨테이너의 UTC 시계를 따르므로 로컬 시간으로 돌리려면 `-e TZ=Asia/Seoul`을 붙입니다. `claude-code`·`opencode` 제공자는 컨테이너 안에 그 프로그램이 없어 Docker에서는 동작하지 않습니다.

### 6) 팀 공유(로그인·HTTPS) Docker 메모

인증을 켤 때는 상태 볼륨을 함께 붙이고, 인증서·키는 Docker Desktop 환경에서 권한 문제가 없도록 볼륨으로 복사하는 Docker 가이드 Step 6 절차를 따릅니다. `config.toml`에는 컨테이너 안 경로를 적습니다.

```toml
[server]
tls_cert = "/certs/cert.pem"
tls_key  = "/certs/key.pem"

[auth]
enforce = true
```

## 보안 · 라이선스 · 운영 시 주의사항

- **라이선스는 AGPL-3.0입니다.** 네트워크로 서비스하는 경우에도 수정본 소스 공개 의무가 걸리는 강한 카피레프트입니다. 사내에서 수정 없이 쓰는 것과 달리, 코드를 수정해 직원·외부 고객에게 서비스 형태로 제공할 계획이면 법무·오픈소스 정책 검토가 먼저입니다. 라이선스 문의는 저장소의 CONTRIBUTING·LICENSE를 확인하세요.
- **기본값은 '로컬 우선'이지 '안전 설정 완료'가 아닙니다.** 서버는 기본으로 `127.0.0.1`에만 바인딩되고 로그인은 꺼져 있습니다. Docker 가이드는 "포트에 닿을 수 있는 누구나 위키를 읽고 고치고, 서버를 멈추고, 내 LLM 키로 요금이 청구되는 질의를 돌릴 수 있다"고 경고합니다. 포트를 `-p 7070:7070`처럼 주소 없이 게시하면 모든 인터페이스(IPv4·IPv6)에 열리고, 리눅스에서 Docker가 게시한 포트는 `ufw` 규칙을 우회하므로 Docker Engine 28 이상을 쓰라고 안내합니다. 팀에 공유할 때는 반드시 `[auth] enforce = true` + HTTPS(내장 TLS 또는 프록시/터널/VPN)를 쓰세요.
- **클라우드 LLM을 쓰면 원문이 제공자로 전송됩니다.** "로컬 우선"은 데이터가 내 기기에 저장된다는 뜻이고, README도 "LLM API 자체 외에는 클라우드 의존성이 없다"고 적습니다. Gemini·Anthropic·OpenAI 등 클라우드 제공자를 고르면 수집 원문이 그 제공자에게 전송됩니다. 민감 문서는 Ollama 같은 로컬 모델로 분리하고, 로컬 우선이 곧 오프라인은 아니라는 점을 전제로 방화벽 허용 목록을 정하세요.
- **로컬 LLM(Ollama)은 GPU가 필요합니다.** README는 GPU 없는 CPU 추론이 i7 노트북에서 질의 하나에 15분가량 걸려 실사용이 어렵다고 적고, GPU가 없으면 무료 클라우드 제공자(Gemini Flash Lite)로 가라고 권합니다. 로컬 모델은 `thinking = "disabled"`를 붙이고 VRAM이 적으면 `max_num_ctx`를 낮추세요.
- **사전 LLM 입력 살균과 경로·URL 보호가 내장돼 있습니다.** 모든 LLM 호출 전에 원문에서 제로폭 문자, bidi(양방향) 오버라이드, 숨은 HTML, 지시 덮어쓰기 문구를 제거하는 **pre-LLM 소스 살균기**가 돌고, 파일 접근은 위키 루트로 한정되며 외부 파일 경로(`allow_external_paths`)는 기본 꺼짐입니다. URL 수집은 SSRF 가드를 거쳐 사설·루프백·클라우드 메타데이터 주소를 거부합니다(`allow_private_urls` 옵트인). 리버스 프록시 뒤에서는 프록시가 루프백으로 요청을 넘겨 모든 호출자가 `127.0.0.1`로 보이므로 `allow_external_paths`를 켜지 마세요.
- **민감 정보 마스킹(`retract`)을 활용하세요.** API 키·이메일·주민번호·신용카드·사용자 패턴을 스캔해 `[REDACTED]`로 바꾸고, 서버는 수집 작업이 끝날 때마다 자동 스캔합니다. 감사 기록에는 패턴 이름과 횟수만 남고 민감 값 자체는 남지 않습니다. 공유 전에는 `synthadoc retract scan -w my-wiki`로 한 번 더 확인하세요.
- **팀 공유 시 운영 주의.** CLI와 Obsidian 플러그인은 서버의 로컬 관리자 키를 쓰며 역할 제한을 받지 않으므로, **서버 컴퓨터에 접근 권한을 주는 것은 관리자 권한을 주는 것과 같습니다**. 위키 폴더는 서버에 두고 공유 드라이브에 두지 마세요(읽고 쓸 수 있으면 로그인·역할을 우회합니다). Windows는 키 파일 권한을 검사하지 않고, 세션 수명은 유휴 12시간·전체 7일로 고정이며, Docker에서 로그인을 켜면 `SYNTHADOC_HOME=/state` 볼륨이 사실상 필수이고(백업 zip에는 비밀 저장소가 포함되지 않으므로) 상태 볼륨은 따로 백업해야 합니다. Podman은 이미지의 헬스체크를 표시하지 않습니다.
- **비용·모델 선택.** 필요하면 하드 차단 임계값을 걸어 두세요. 기본 모델인 `gemini-2.5-flash-lite`는 무료 티어라 매력적이지만, README는 "인용 주석 품질을 위해 Gemini 2.5 Flash 이상을 쓰라"고 권고합니다. 모르는 문서를 대량으로 넣기 전에 데모 위키로 토큰·비용을 먼저 재 보세요.
- **성숙도와 업그레이드.** 2026-04에 공개된 비교적 젊은 프로젝트이고 열린 이슈는 6개로 적지만 변경이 잦습니다. v1.6.0은 Python 테스트 7,465개·웹 UI 369개·Obsidian 플러그인 289개를 통과했다고 밝히며, 보안 취약점은 공개 이슈가 아니라 GitHub 비공개 제보로 받습니다(최신 안정판만 패치). 참고로 `SECURITY.md`의 지원 버전 표는 아직 `1.5.x`로 적혀 있으나 최신 릴리스는 1.6.0이니 실제 설치 전에는 최신 릴리스 노트를 확인하세요. 업그레이드는 `pip install --upgrade "synthadoc[vectors]"` 후 서버 재시작과 `synthadoc plugin upgrade`, `synthadoc templates sync --force`; Docker는 `docker pull` 후 같은 `docker run` 명령으로 컨테이너를 재생성하고 컨테이너 안에서 같은 두 명령을 돌립니다. 기존 위키의 `config.toml`은 자동으로 바뀌지 않습니다.

## 오늘의 실무 포인트 (인사이트)

금융·보안 실무자 관점에서 Synthadoc의 핵심은 답변 품질보다 **"근거를 감사할 수 있는 지식 자산"**이라는 점입니다. 질문 시점에 조각을 섞어 답하는 RAG는 편리하지만 "이 답의 어느 문장이 어느 문서 몇 행에서 나왔고, 언제 누가 승인했으며, 얼마를 썼나"를 증명하기 어렵습니다. Synthadoc은 결과를 Markdown 파일로 남기고, 주장마다 `^[file:L-L]` 인용을 달고, 수집·질의·상태 변경·비용을 `audit.db`에 추가 전용으로 남깁니다. 규정집·약관·보안 지침처럼 "출처와 경위"를 물어야 하는 문서에 특히 잘 맞습니다.

거버넌스 기본값도 눈여겨볼 만합니다. 모순을 조용히 섞지 않고 `contradicted`로 표시해 사람 검토를 거치게 하고, 사람이 승인한 `active` 페이지는 새 원문이 덮어쓰지 못하게 하며, 적대적 2차 검토·스테이징 승인·역할별 기본 거부·비용 하드 차단을 모두 내장했습니다. 큰 솔루션 도입 심의를 기다리지 않고 **작은 데모 위키 + 무료 Gemini 티어**로 출발해 비용(README 측정으로 Haiku 5.5 기준 17페이지 약 4센트)과 인용 품질을 먼저 검증한 뒤, 팀에 공유할 때 `[auth] enforce = true`와 TLS를 켜는 순서가 현실적입니다.

다만 도입 전에 세 가지는 반드시 확인하세요. 첫째, **AGPL-3.0**은 네트워크 서비스에 수정본을 쓰는 경우까지 소스 공개 의무가 미치는 강한 라이선스이므로 사내 정책·법무 검토가 필요합니다. 둘째, 클라우드 LLM을 쓰면 원문이 해당 제공자로 가므로 "로컬 우선"이라는 문구만 믿지 말고 민감 문서는 로컬 모델로 분리하거나 데이터 처리 계약을 확인해야 합니다. 셋째, 한국어는 의미 검색이 아니라 키워드 검색으로 처리되고 로컬 LLM은 GPU 없이는 사실상 쓰기 어렵다는 점입니다. 비민감 문서로 한 달 정도 파일럿을 돌려 인용 정확도와 비용을 측정한 뒤 확대하는 것을 권합니다.

## 자주 묻는 질문 (FAQ)

### Q. AnythingLLM 같은 RAG 도구와 무엇이 다른가요?

AnythingLLM류 RAG는 문서를 벡터 저장소에 넣고 **질문할 때** 관련 조각을 찾아 LLM에 넘깁니다. Synthadoc은 문서를 넣는 **수집 시점**에 LLM이 위키 페이지를 쓰고 `[[위키링크]]`로 연결하며, 모순·고아 페이지·오래된 내용을 표시합니다. 질문은 완성된 위키를 읽고 `^[file:L-L]` 줄 단위 인용으로 답합니다. 결과가 검색 엔진 속 조각이 아니라 **편집 가능한 Markdown 위키**로 남는다는 점, 감사 로그와 비용 임계값이 내장됐다는 점이 큰 차이입니다. 둘은 대립하기보다 용도가 다릅니다 — 원문에 대해 묻는 즉답형 창구가 필요하면 RAG, 여러 문서를 하나의 근거 있는 지식으로 축적·검토하려면 Synthadoc이 맞습니다.

### Q. 무료인가요? 어떤 모델이 필요한가요?

Synthadoc Community Edition은 **AGPL-3.0** 오픈소스이고 pip·Docker로 직접 셀프호스팅하면 소프트웨어 사용료는 없습니다. LLM 비용은 별도로, 기본값인 Gemini Flash는 무료 티어(15 RPM·하루 100만 토큰)를 쓰고, Anthropic·OpenAI·DeepSeek·MiniMax 등은 각 제공자 요금을 냅니다. README는 수집·질의·린트·유지보수 모두 작은 모델로 충분하다며 Claude Haiku 5.5 기준 17페이지 수집 약 4센트를 제시합니다. Claude Code나 Opencode를 제공자로 고르면 구독만으로 API 키 없이 쓸 수 있지만 Docker에서는 동작하지 않습니다. Ollama 로컬 모델은 무료이지만 GPU가 필요합니다.

### Q. 팀에서 쓰려면 로그인·HTTPS를 꼭 켜야 하나요?

혼자 로컬에서 쓸 때는 끈 채로(기본값) 두면 됩니다. 하지만 여러 사람이 쓰거나 다른 컴퓨터에서 접속한다면 `[auth] enforce = true`로 **viewer·contributor·operator·admin 4단계 권한**을 켜고 HTTPS(내장 TLS 또는 리버스 프록시)를 걸어야 합니다. 포트만 열면 위키를 읽고 고치고 내 LLM 키로 비용을 쓰게 만들 수 있습니다. Docker에서 인증을 켜면 `SYNTHADOC_HOME=/state` 볼륨을 붙여 사용자·키가 컨테이너 재생성 후에도 남게 하세요.

### Q. 한국어 문서도 잘 되나요?

README는 중국어·일본어·한국어(CJK) 질의를 지원하고 거짓 지식 공백(false knowledge gap)을 만들지 않는다고 설명합니다. 다만 **의미 검색(임베딩)은 CJK 텍스트에 대해 꺼지고 BM25 키워드 검색으로 처리**되므로, 동의어·바꿔 말하기에 기대는 검색 품질은 영어보다 낮을 수 있습니다. 또 README는 인용 주석이 잘 붙도록 Gemini 2.5 Flash 이상을 권장하므로, 무료 기본값(`gemini-2.5-flash-lite`)으로 먼저 결과를 보고 인용 품질이 아쉬우면 모델을 올려 보세요.

## 원문 및 문서 링크

- GitHub 저장소: [https://github.com/axoviq-ai/synthadoc](https://github.com/axoviq-ai/synthadoc)
- 공식 리소스: [https://axoviq.com/resources/synthadoc](https://axoviq.com/resources/synthadoc)
- Quick Start Guide: [https://github.com/axoviq-ai/synthadoc/blob/main/docs/user-quick-start-guide.md](https://github.com/axoviq-ai/synthadoc/blob/main/docs/user-quick-start-guide.md)
- Docker Deployment Guide: [https://github.com/axoviq-ai/synthadoc/blob/main/docs/docker-deploy.md](https://github.com/axoviq-ai/synthadoc/blob/main/docs/docker-deploy.md)
- Authentication Handbook · Threat Model: [auth-handbook.md](https://github.com/axoviq-ai/synthadoc/blob/main/docs/auth-handbook.md) · [auth-threat-model.md](https://github.com/axoviq-ai/synthadoc/blob/main/docs/auth-threat-model.md)
- 설계 문서: [https://github.com/axoviq-ai/synthadoc/blob/main/docs/design.md](https://github.com/axoviq-ai/synthadoc/blob/main/docs/design.md)
- v1.6.0 릴리스 노트: [https://github.com/axoviq-ai/synthadoc/releases/tag/v1.6.0](https://github.com/axoviq-ai/synthadoc/releases/tag/v1.6.0)
- Docker Hub 이미지: [https://hub.docker.com/r/chenp/synthadoc](https://hub.docker.com/r/chenp/synthadoc)
- 보안 정책: [https://github.com/axoviq-ai/synthadoc/blob/main/SECURITY.md](https://github.com/axoviq-ai/synthadoc/blob/main/SECURITY.md)
- 데모 영상: [From Documents to Wiki](https://www.youtube.com/watch?v=rIGO6zi9XQE) · [Four Interfaces: CLI, Obsidian, Web UI & MCP](https://youtu.be/ue_kHhG0iog) · [Agentic Maintenance Workflow](https://www.youtube.com/watch?v=ojBtNlXVHQk)

> 기준: 저장소 메타데이터(별 2,132 · 포크 192 · 열린 이슈 6 · 구독자 18 · 생성일 2026-04-11 · `pushed_at` 2026-12-27 02:34 UTC · Python · AGPL-3.0 · 최신 릴리스 `v1.6.0` 2026-12-22 18:54 UTC)는 2026-12-27 12:25 KST GitHub API 조회 값이며, 기능·설치 명령·Docker 절차·보안 주의사항은 같은 날 저장소 README, `docs/docker-deploy.md`, `docs/user-quick-start-guide.md`, v1.6.0 릴리스 노트, `SECURITY.md`, 공식 리소스 페이지를 확인해 정리했습니다. 대표 이미지는 README에 실린 5,000페이지 테스트 위키 Graph 탭 화면입니다. 프로젝트는 업데이트가 잦으니 설치 전 최신 문서를 다시 확인하세요.
