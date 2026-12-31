---
layout: post
title: "[오픈소스 추천] Gentleman-Programming/engram — 세션이 끝나면 잊는 AI 코딩 에이전트에 '기억'을 붙이는 단일 Go 바이너리 (SQLite+FTS5 · MCP 27툴 · TUI · ★ 8,769 · MIT · v3.9.0)"
description: "AI 코딩 에이전트에 영구 메모리를 붙이는 단일 Go 바이너리 Gentleman-Programming/engram. SQLite FTS5·MCP 27툴·HTTP API·TUI·Git 동기화, 리눅스 바이너리 실측 결과와 보안·주의점까지 정리합니다."
date: 2026-12-31 12:50:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "Engram", "AI에이전트", "메모리시스템", "MCP", "SQLite"]
image:
  path: /images/engram-2026-12-31.png
  alt: "Gentleman-Programming/engram 대표 이미지 — 크림색 배경의 파스텔 톤 아이소메트릭 일러스트. 둥근 플랫폼 위의 작은 아기 코끼리가 분홍빛 기억 카드들이 담긴 소용돌이를 내쉬고, 카드들이 여러 서랍이 열린 파일 캐비닛으로 모여듭니다. 캐비닛 위에는 돋보기로 들여다보는 메모리 카드 하나, 옆에는 추상적인 코드 줄이 그어진 빈 터미널 창, 점선으로 이어진 태그 조각들이 떠 있습니다(텍스트·로고 없음)"
permalink: /gentleman-programming-engram-ai-agent-memory/
---

Claude Code·Codex CLI·Gemini CLI 같은 AI 코딩 에이전트를 며칠 써 보면 같은 불편을 겪습니다. 어제 꼬박 설명한 아키텍처, 지난주에 고친 버그의 원인, 팀에서 정한 명명 규칙을 **오늘 새 세션은 하나도 기억하지 못합니다**. `CLAUDE.md`나 `AGENTS.md`에 적어 둔 정적 규칙은 남지만, "왜 이렇게 바꿨는지" 같은 **작업하면서 쌓인 경험**은 세션이 닫히는 순간 사라집니다.

[Gentleman-Programming/engram](https://github.com/Gentleman-Programming/engram)(이하 Engram)은 이 문제를 정면으로 다룹니다. README의 첫 문장은 이렇습니다. **"Your AI coding agent forgets everything when the session ends. Engram gives it a brain."** — 에이전트가 세션 중에 배운 것을 구조화해 저장하고, 다음 세션에서 다시 꺼내 쓰게 하는 **영구 메모리 시스템**입니다. 형태는 **단일 Go 바이너리 하나**이고, 저장소는 **SQLite 파일 하나(`~/.engram/engram.db`)**, 검색은 SQLite 내장 **FTS5 전문 검색**입니다. Node.js도 Python도 Docker도 필요 없습니다.

저장소는 **2026년 2월 16일 22:38 KST**에 공개됐고, 이 글을 쓰는 **2026년 12월 31일 12:45 KST** 기준 별(★) **8,769개** · 포크 **864개** · 주 언어 **Go** · 라이선스 **MIT** · 최신 릴리스 **`v3.9.0`(2026년 12월 23일 07:16 KST)** · 릴리스 **139개**입니다. 작성자는 [Alan Buscaglia](https://github.com/Gentleman-Programming)(Gentleman Programming, 유튜브 프로그래밍 채널 운영자)입니다. README는 이 프로젝트가 [claude-mem](https://github.com/thedotmack/claude-mem)에서 영감을 받았지만 "agent-agnostic, simpler, and built different"라고 소개합니다.

이 글에서는 GitHub API·저장소 문서(README·DOCS.md·docs/ARCHITECTURE.md·docs/INSTALLATION.md·docs/privacy.md·COMPARISON.md·SECURITY.md·go.mod)와 열린 이슈를 대조하고, **공식 릴리스 `engram_3.9.0_linux_amd64.tar.gz`를 내려받아 체크섬을 검증한 뒤 CLI 저장·검색·`<private>` 마스킹·HTTP API·MCP 서버(27개 툴)·자체 테스트를 실제로 돌린 결과**까지 담았습니다. 무엇을 어떻게 기억하는지, 지금 무엇이 안 되는지, 이 블로그에서 다룬 관련 오픈소스들과 무엇이 다른지, 그리고 **인증·동기화·업데이트 확인·Windows 서명** 주의점을 한 번에 정리합니다.

> **이미지 안내**: 맨 위 대표 이미지는 이 글을 위해 새로 만든 AI 개념 일러스트(1344×756, 텍스트·로고 없음)입니다. 저장소는 공식 배너 GIF(`assets/branding/engram-banner.gif`)와 TUI 스크린샷을 제공하지만, 시리즈 톤을 맞추려고 파스텔 아이소메트릭 일러스트를 새로 만들었습니다.

## 3줄 핵심 요약

- **AI 코딩 에이전트에 "세션을 넘어 남는 기억"을 붙이는 단일 Go 바이너리**: ★ **8,769** · 포크 **864** · `open_issues_count` **116**(열린 이슈 **82** + 열린 PR **34**) · 라이선스 **MIT** · 최신 **`v3.9.0`**(2026-12-23 07:16 KST) · Go 86.97% · 기여자 66개 계정 · 릴리스 139개. 에이전트가 정리한 관측(observation)을 **SQLite + FTS5**에 저장하고, 에이전트는 **MCP(27개 툴)**, 사람은 **CLI·TUI**, 다른 프로그램은 **로컬 HTTP API**로 같은 메모리를 읽고 씁니다.
- **에이전트가 고르고 Engram이 보관한다 — 자동 캡처 파이프라인은 없다**: 원시 툴 호출을 통째로 긁지 않고 에이전트가 `mem_save`로 **What/Why/Where/Learned** 구조의 요약을 저장합니다. 검색은 `mem_search` → `mem_timeline` → `mem_get_observation` 3단계 점진 공개, `topic_key`로 진화하는 주제를 덮어쓰기(upsert), `review_after` 검토 주기, 저장 시 유사 메모리를 찾아 `mem_judge`로 판정하는 **충돌 감지**, `<private>` 태그를 플러그인과 저장소 2중으로 지우는 프라이버시 처리가 들어 있습니다. Claude Code·Pi·OpenCode·Gemini CLI·Codex 등 **14개 에이전트 설치 타깃**과 MCP 호환 에이전트를 지원합니다.
- **실측으로 확인했지만, 경계를 알고 써야 한다**: 리눅스 바이너리 v3.9.0을 내려받아 저장·검색·`<private>` 마스킹(저장 시 `[REDACTED]`)·한국어 검색·HTTP `/health`·MCP 27/23/6툴·자체 테스트 PASS(131ms)를 확인했습니다. 다만 로컬 HTTP는 **인증 없는 단일 사용자 신뢰 모델**이고, 검색은 어휘(FTS5) 기반이라 단어가 겹치지 않으면 찾지 못하며, 기본 업데이트 확인이 GitHub API를 호출하고, Windows 바이너리는 아직 서명이 없고, **보안 수정은 최신 안정 버전만** 받습니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [Gentleman-Programming/engram](https://github.com/Gentleman-Programming/engram) · 기본 브랜치 `main` · **2026-02-16 22:38 KST** 생성 · 저장소 크기 **40,393 KB**(약 39.4 MB) · 파일 **1,242개** + 디렉터리 114개 · 브랜치 170개 · GitHub 주제 **1개**(`gentle-shell-package`) · Discussions·위키 있음 · GitHub Pages 없음 · 홈페이지 [gentlemanprogramming.com/engram](https://gentlemanprogramming.com/engram/) · 별도 사이트 [engram.gentlemanprogramming.com](https://engram.gentlemanprogramming.com/) |
| 별 · 포크 · 이슈 | ★ **8,769** · 포크 **864** · 구독자 **36** · `open_issues_count` **116** = **열린 이슈 82 + 열린 PR 34** · 이슈 누적 **1,372**(닫힘 1,290) · PR 누적 **1,292**(열림 34, 병합 1,015) · 기여자 REST API **66개 계정**(익명 포함) — 2026-12-31 12:48 KST GitHub API 조회 |
| 릴리스 · 커밋 | 릴리스 **139개** = 안정 `v*` **113** + Pi 동반 패키지 `pi-v*` **14** + 프리릴리스 `v2.0.0-rc.1~12` **12** · 첫 릴리스 **`v0.1.0`**(2026-02-17 01:47 KST) → **`v3.9.0`**(2026-12-23 07:16 KST) · `main` 커밋 **1,476개** · 최신 `main` 커밋 **`0308b9c`**(2026-12-27 01:21 KST, PR #2648 "test: strengthen autosync gate tests and remove repeated ones") · `pushed_at` 2026-12-30 06:16 KST(다른 브랜치 `fix/codex-late-registration` 푸시) · 2026년 12월 `main` 커밋 **48개** |
| 언어 · 라이선스 | **Go 11,047,294 B(86.97%)** · JavaScript 1,017,080 B(8.01%) · TypeScript 336,394 B(2.65%) · Shell 1.19% · templ 0.49% · PowerShell 0.28% · CSS 0.28% · PLpgSQL 0.12% · Makefile · Dockerfile · **MIT**(`LICENSE` 1,071 B, Copyright (c) 2026 Alan Buscaglia) |
| 요구 사양 | **바이너리는 런타임 의존성 0** — 릴리스 자산은 macOS·Linux·Windows의 amd64/arm64 6종. **소스 빌드는 Go 1.26.12**(`go.mod`) 필요 · 순수 Go SQLite 드라이버 `modernc.org/sqlite v1.58.0`(CGO 불필요) · MCP `github.com/mark3labs/mcp-go v0.44.0` · TUI `bubbletea v1.3.10` · Cloud 서버는 PostgreSQL(`pgx/v5`) |
| 설치 | Homebrew `brew install gentleman-programming/tap/engram` · `go install github.com/Gentleman-Programming/engram/v3/cmd/engram@latest` · GitHub Releases 아카이브(linux amd64 8.68 MB) · Windows는 `go install` 또는 사전 빌드 zip |
| 실행 방식 | ① CLI `engram ...` ② **MCP stdio 서버** `engram mcp`(기본 27툴, `--tools=agent` 23, `admin` 6, `core` 6) ③ **로컬 HTTP API** `engram serve`(기본 `127.0.0.1:7437`) ④ **TUI** `engram tui` ⑤ 선택: Engram Cloud(`engram cloud serve`, 별도 서버) |
| 데이터 저장 | `~/.engram/engram.db`(SQLite, WAL) — `ENGRAM_DATA_DIR`로 절대 경로 변경 · 관측 2건 시점 **380,928 B**, 파일 권한 `0600` · **NFS·SMB/CIFS 데이터 디렉터리는 거부** |
| 에이전트 지원 | Claude Code · Pi · OpenCode · Gemini CLI · Codex · Antigravity · Windsurf · Qwen Code · Kiro · Cursor · VS Code(Copilot) · Kilo Code · Kimi Code · CommandCode **14곳** + 임의의 MCP 호환 에이전트 |
| 공식 문서 | [README](https://github.com/Gentleman-Programming/engram/blob/main/README.md) · [DOCS.md(기술 레퍼런스, 2,454줄)](https://github.com/Gentleman-Programming/engram/blob/main/DOCS.md) · [docs/ARCHITECTURE.md](https://github.com/Gentleman-Programming/engram/blob/main/docs/ARCHITECTURE.md) · [docs/INSTALLATION.md](https://github.com/Gentleman-Programming/engram/blob/main/docs/INSTALLATION.md) · [docs/AGENT-SETUP.md](https://github.com/Gentleman-Programming/engram/blob/main/docs/AGENT-SETUP.md) · [docs/COMPARISON.md](https://github.com/Gentleman-Programming/engram/blob/main/docs/COMPARISON.md) · [docs/privacy.md](https://github.com/Gentleman-Programming/engram/blob/main/docs/privacy.md) |

> **숫자 이야기**: `open_issues_count` **116**은 열린 이슈 116개가 아니라 **열린 이슈 82 + 열린 PR 34**의 합입니다(GitHub은 PR도 이슈로 셉니다). 포크/별 비율은 **9.9%**(864 / 8,769)입니다.
>
> **기여자 66개 계정, 기여 합 1,476 = `main` 커밋 1,476**: REST API로 끝까지 받은 기여자 목록의 커밋 수를 다 더하면 1,476으로 `main` 커밋 수와 정확히 같습니다. 상위는 `dnlrsls` **781**, `Alan-TheGentleman` **534**, `danielgap` 35, `Reaan06` 13, `egdev6` 12입니다. 상위 2개 계정이 **1,315커밋(89.1%)**, 상위 10개 계정이 **1,399커밋(94.78%)**을 차지하고, 3커밋 이하인 계정이 **55개(전체의 83%)**입니다. 사실상 소수 핵심 개발자 중심의 저장소이고, 기여자 66개는 이슈·PR을 가볍게 거든 사람들까지 포함한 수입니다.
>
> **릴리스 139개, 10개월에 v0.1.0 → v3.9.0**: 2026년 2월 17일 첫 릴리스 이후 12월 23일까지 139개 릴리스가 나왔습니다. 최근 `v3.8.0`(2026-12-17 06:31 KST) 릴리스 노트는 "v3.7.2 이후 병합 PR 131개(수정 80·기능 5·성능 15·테스트 18 등)"를 담았다고 적습니다. 기능이 빠르게 들어오는 만큼 **버전을 고정하지 않으면 동작이 달라질 수 있습니다**.
>
> **v3.9.0 자산 다운로드 18,264회**: 저장소 최신 릴리스의 6개 플랫폼 아카이브 다운로드 수를 더한 값입니다(linux amd64 8,586 · windows amd64 5,723 · darwin arm64 3,368 · linux arm64 349 · darwin amd64 189 · windows arm64 49). 여기에 `checksums.txt` 7,997회가 더해집니다.
>
> **12월 `main` 커밋은 48개**: PR 번호(#2648)에 비해 `main`에 직접 들어온 커밋 수가 적어 보이지만, `main` 최신 커밋이 12월 27일이고 이후 활동은 다른 브랜치(`fix/codex-late-registration` 등)와 이슈·PR 검토에 집중돼 있습니다. 2026-12-31 12:48 KST 기준 열린 PR 34개 중 상당수는 dependabot 버전 올리기 PR입니다.

## 프로젝트 소개: "에이전트는 세션이 끝나면 다 잊는다"

### 이름과 출발점 — 해마에 남는 흔적처럼

README는 **engram**이라는 단어를 신경과학 용어로 먼저 풉니다. **"the physical trace of a memory in the brain"**(뇌에 남는 기억의 물리적 흔적)입니다. 프로젝트의 한 줄 소개는 **"Persistent memory for AI coding agents."**, 슬로건은 **"One brain. Local or cloud. Agent-agnostic, single binary, zero dependencies."** 입니다.

저장소는 2026년 2월 16일 공개됐고, 같은 날 `v0.1.0`이 나왔습니다. 작성자 Alan Buscaglia는 유튜브 채널 **Gentleman Programming**을 운영하며, Engram은 같은 저자가 만드는 [Gentle-AI](https://github.com/Gentleman-Programming/gentle-ai)의 메모리 레이어이자 **어떤 MCP 호환 에이전트와도 쓸 수 있는 독립 도구**입니다. README는 투자 없이 GitHub Sponsors 후원으로 운영한다고 밝히며, **"Sponsorship never buys rankings, default selections or endorsements"**(후원이 순위·기본 선택·추천을 사지 않는다)를 명시합니다.

`docs/COMPARISON.md`는 영감을 준 [claude-mem](https://github.com/thedotmack/claude-mem)과의 차이를 표로 정리합니다.

| | **Engram** | **claude-mem**(저장소 문서 기준) |
| :--- | :--- | :--- |
| 언어 | Go (단일 바이너리, 런타임 의존성 0) | TypeScript + Python(Node.js·Bun·uv 필요) |
| 에이전트 종속 | 없음. 아무 MCP 에이전트나 가능 | Claude Code 전용(Claude 플러그인 훅) |
| 검색 | SQLite FTS5(내장, 설정 없음) | ChromaDB 벡터 DB(별도 프로세스) |
| 저장 대상 | **에이전트가 정리한 요약만** | 원시 툴 호출 + AI 압축 |
| 압축 | 에이전트가 인라인으로(이미 LLM을 들고 있음) | agent-sdk로 Claude API 별도 호출 |
| 프로세스 | 바이너리 하나(또는 MCP stdio면 없음) | 포트 37777 워커 서비스 + ChromaDB |
| 데이터베이스 | `~/.engram/engram.db` 파일 하나 | SQLite + ChromaDB 두 저장소 |
| 화면 | 터미널 TUI(`engram tui`) | localhost:37777 웹 뷰어 |
| 프라이버시 | `<private>` 태그 2중 제거 | `<private>` 태그 제거 |
| 자동 캡처 | **안 함. 에이전트가 중요도를 판단** | 모든 툴 호출을 캡처 후 압축 |
| 라이선스 | MIT | AGPL-3.0 |

> 표의 claude-mem 항목은 Engram 저장소의 `docs/COMPARISON.md`(영문) 서술을 그대로 옮긴 것입니다. claude-mem 저장소를 따로 조회해 대조하지는 않았습니다.

### 무엇을 저장하나 — 관측(observation)·세션·프롬프트

Engram의 메모리 단위는 **관측(observation)** 입니다. 에이전트가 `mem_save`를 호출할 때 다음을 넘깁니다.

- **title**: 짧고 검색 가능한 제목(예: "Upload retry idempotency")
- **type**: `decision` · `architecture` · `bugfix` · `pattern` · `config` · `discovery` · `learning` 등
- **content**: **What / Why / Where / Learned** 구조의 본문
- **scope**: `project`(기본) · `personal` · `global`
- **topic_key**(선택): `architecture/auth-model` 처럼 **주제 식별자**를 주면 같은 주제의 기존 관측을 새 행으로 쌓지 않고 **제자리에서 갱신(upsert)** 합니다(`revision_count` 증가)
- **capture_prompt**(선택): 이 저장과 함께 현재 사용자 프롬프트를 별도 테이블에 남길지(기본 `true`)

여기에 세션(`sessions`)과 **세션 요약**(`mem_session_summary`: Goal · Instructions · Discoveries · Accomplished · Next Steps · Relevant Files), **사용자 프롬프트**(`user_prompts`, FTS5 인덱스)가 함께 저장됩니다. README는 프롬프트 저장 이유를 **Gives future sessions the 'why' behind the 'what'** — "무엇" 뒤의 "왜"를 남기기 위해서라고 설명합니다.

반대로 Engram이 **일부러 하지 않는 것**이 있습니다. 툴 호출을 모두 긁는 자동 캡처입니다. DOCS.md의 표현은 이렇습니다. **"Engram does not record a firehose of raw tool calls."** 원시 툴 호출(`edit: {file: ...}` 같은 것)은 검색을 오염시키니, 에이전트가 자기 LLM으로 정리한 요약만 저장한다는 설계입니다. 그래서 **메모리 품질은 에이전트가 `mem_save`를 얼마나 잘 부르는지에 달려 있습니다.**

## 어떻게 동작하나 — 단일 Go 바이너리 위의 메모리 스택

### 구조: 에이전트 → MCP stdio → Go 바이너리 → SQLite + FTS5

README가 그린 그림은 세 줄입니다.

```text
Agent (Claude Code / OpenCode / Gemini CLI / Codex / VS Code / Antigravity / ...)
    ↓ MCP stdio
Engram (single Go binary)
    ↓
SQLite + FTS5 (~/.engram/engram.db)
```

DOCS.md의 **Design Decisions** 8가지는 설계의 이유를 짧게 적어 둡니다.

1. **Go over TypeScript** — 단일 바이너리, 크로스 플랫폼, 런타임 없음. 첫 프로토타입은 TS였다가 다시 썼습니다.
2. **SQLite + FTS5 over vector DB** — "FTS5 covers 95% of use cases". ChromaDB·Pinecone 같은 별도 벡터 저장소를 두지 않습니다.
3. **Agent-agnostic core** — Go 바이너리가 두뇌이고, 에이전트별 얇은 플러그인만 붙습니다.
4. **Agent-driven compression** — 에이전트가 이미 LLM을 들고 있으니 별도 압축 서비스를 두지 않습니다.
5. **Privacy at two layers** — 플러그인(TypeScript)과 저장소(Go) 양쪽에서 `<private>` 태그를 제거합니다.
6. **Pure Go SQLite(`modernc.org/sqlite`)** — CGO 없이 크로스 플랫폼 바이너리를 배포합니다.
7. **No raw tool-call auto-capture** — 원시 툴 호출 대신 에이전트의 요약을 저장합니다.
8. **TUI with Bubbletea** — 터미널 UI를 같은 바이너리에 넣습니다.

### 저장소: SQLite + FTS5, 살아 있는 스키마는 32개 테이블

DOCS.md의 "Database Schema"는 주요 테이블로 `sessions`, `session_finalizations`, `observations`, `observations_fts`(FTS5 가상 테이블, 트리거로 동기화), `user_prompts`, `prompts_fts`, `sync_chunks`, `sync_state`, `sync_mutations`, `sync_delete_tombstones`, `memory_relations` 등을 소개합니다. SQLite 설정은 **WAL 모드 · `busy_timeout` 5000ms · `synchronous` NORMAL · 외래키 ON** 입니다.

이 글의 실측에서 관측 2건을 저장한 직후 `engram.db`를 열어 보니 **테이블 32개 + 트리거 8개**였습니다. `observations_fts`·`prompts_fts`와 그 보조 테이블(`*_config`·`*_data`·`*_docsize`·`*_idx`), `observation_versions`, `observation_save_operations`, `review_clear_events`, `prompt_source_confirmations`, `capture_project_provenance`, `sync_chunk_delete_evidence`, `cloud_upgrade_state` 등이 들어 있었습니다. DOCS.md도 **"the live migration in `internal/store/store.go`을 정본으로 보라"**고 못 박아 두었기 때문에, 표 수는 문서 요약보다 실제가 더 많습니다.

데이터 디렉터리에는 함정이 하나 있습니다. **네트워크 파일시스템(NFS·SMB/CIFS)에서 SQLite WAL은 안전하지 않아 Engram이 데이터 디렉터리를 열기 전에 거부**합니다. NAS 공유 폴더에 `ENGRAM_DATA_DIR`을 두면 안 되고, 로컬 디스크에 둬야 합니다.

### 검색: 어휘 기반 FTS5 — v3.9.0에서 크게 바뀜

Engram 검색은 임베딩이 아니라 **FTS5 전문 검색**입니다. `observations_fts`가 `title`·`content`·`tool_name`·`type`·`project`·`topic_key`를 인덱스하고, 색인 검색은 **악센트를 무시**(`video` ↔ `vídeo`)하면서 부분 문자열을 유지합니다. **trigram 매칭은 최소 3글자**가 필요하고, 3글자 미만만 있는 질의와 프롬프트 검색은 **최신순 LIKE 폴백**을 씁니다. 질의는 단어마다 따옴표로 감싸 FTS5 문법 오류를 막습니다.

`v3.9.0`(2026-12-23)의 가장 큰 변화가 바로 검색 기본값입니다. 릴리스 노트에 따르면 이제 **기본 검색은 쿼리의 모든 단어가 메모리에 있어야 하는 게 아닙니다.**

- 결과의 **앞 절반(올림)은 쿼리 전체 단어를 포함한 메모리**에 예약되고, 나머지는 관련도 순으로 채웁니다. (예: `limit` 10이면 1~5번은 전체 일치, 나머지 5개는 관련도 순)
- 에이전트에게는 **메모리가 저장된 언어로 2~3개 키워드**를 물어보라고 안내합니다. 스페인어 질문이 영어로 저장된 메모리를 찾을 수 있게 되었다고 합니다(#2629, closes #233).
- 엄격함이 필요하면 `match_mode: "all"`(CLI `--match all`)을 씁니다. `"any"`는 관련도 순만 씁니다.
- 대가도 릴리스 노트에 적혀 있습니다. **"Search takes about twice as long"** — 27,871개 메모리 저장소에서 한 단어 검색이 5ms → 9ms, 일반 검색 20~75ms, 100단어 쿼리는 약 460ms입니다. **"An empty result is now rare"** — "결과 없음"을 "그런 건 없다"로 읽는 스크립트는 `all` 모드로 바꿔야 합니다.
- 단어가 하나도 겹치지 않는 질의는 여전히 아무것도 찾지 못하고, **프롬프트 검색(`mem_search_prompts`)은 여전히 모든 단어를 요구**합니다.

릴리스 노트가 소개하는 측정 결과도 흥미롭습니다. 대부분 영어 메모리인 실제 저장소에서 **스페인어 질문 100개 중 82개**가 대상 메모리를 상위 10개 안에 넣었고(3.8.0은 두 번째 검색을 합쳐 18개), 다른 기여자가 157개 메모리·70개 질문으로 반복한 실험에서는 스페인어 질문이 0 → 51개로 올랐고 영어 키워드로는 43 → 54개였다고 합니다.

### 3단계 점진 공개와 메모리 위생

**점진 공개(Progressive Disclosure)** 는 토큰을 아끼는 3층 패턴입니다.

```text
1. mem_search "auth middleware"     → 결과 목록 + ID (각 ~100토큰)
2. mem_timeline observation_id=42  → 앞뒤 시간 맥락
3. mem_get_observation id=42       → 잘리지 않은 전체 내용
```

**메모리 위생(Memory Hygiene)** 규칙은 다음과 같습니다.

- **정확 중복 방지**: 정규화된 내용 해시 + project + scope + type + title 조합으로 굴러가는 시간창 안에서 중복 저장을 합칩니다(`duplicate_count`·`last_seen_at` 갱신).
- **`topic_key` upsert**: 같은 `project + scope + topic_key`의 관측을 제자리에서 갱신합니다. 형식은 소문자 케밥 케이스 두 단계(`architecture/auth-model`)를 권장하고, `mem_suggest_topic_key`가 타입·제목으로 키를 제안합니다.
- **검토 주기(`review_after`)**: 새 관측에 타입별 검토 시점이 붙습니다. `config`·`preference` **3개월**, `discovery`·`pattern`·`decision` **6개월**, `architecture`·`bugfix`·`policy` **12개월**. 실측에서 2026-12-31에 저장한 `decision`의 `review_after`는 **`2027-07-01 03:46:12`**(UTC)로 6개월 뒤였습니다. DOCS.md는 이 값을 **"review prompts, not empirically calibrated expiration deadlines"** — 경험적으로 보정된 만료일이 아니라 검토 알림이라고 강조합니다. 기한이 지나도 검색에서 숨기거나 지우지 않고 `state="needs_review"`로 표시하며, `mem_review`로 확인 처리합니다.
- **소프트 삭제**: `mem_delete`는 기본이 `deleted_at` 소프트 삭제이고 `--hard`가 영구 삭제입니다.
- **충돌 감지(Conflict Surfacing)**: `mem_save`가 저장 직후 FTS5로 비슷한 기존 관측을 찾아 임계값을 넘으면 응답에 `candidates[]`와 `judgment_required: true`를 붙입니다. 에이전트는 `mem_judge`로 관계(`supersedes`·`conflicts_with`·`related`·`compatible`·`scoped`·`not_conflict`)를 판정합니다. 판정과 함께 확신도 0.7 미만이거나 `architecture`·`policy`·`decision`을 `supersedes`/`conflicts_with`로 정할 때는 사용자에게 묻도록 서버 지침이 정해져 있습니다. 이후 `mem_search` 결과에 `supersedes: #<id> (<title>)`, `conflicts: #<id> (<title>)` 같은 주석이 붙습니다. 별도로 `mem_compare`·`engram conflicts scan --semantic`이 있지만, 이 의미 비교는 `claude` 또는 `opencode` CLI 제공자에게 메모리를 보냅니다(docs/privacy.md).

### 프로젝트 인식과 세션 수명

Engram은 **프로젝트별로 메모리를 분리**합니다. 프로젝트 결정 순서는 **명시적 요청 프로젝트 → 프로세스 기본값(`engram mcp --project`, `ENGRAM_PROJECT`) → `.engram/config.json` → cwd 자동 감지** 입니다. cwd 감지는 git remote, git 루트, 하위 디렉터리, 디렉터리 이름 순으로 추정합니다. 실측에서 `origin`이 `https://github.com/example/demo-app.git`인 저장소에서 `engram save`는 프로젝트를 **`demo-app`**(`project_source: git_remote`)으로 잡았습니다. 특정 이름을 고정하려면 프로젝트 폴더에서 `engram init <name>`을 실행해 `.engram/config.json`에 `{"project_name":"<name>"}`을 씁니다.

주의할 동작도 문서에 있습니다. 저장소가 아직 git이 아니었다가 나중에 `git init`을 하면 프로젝트 이름이 바뀔 수 있는데, 이때 조용히 바꾸지 않고 **`project_transition_conflict`** 로 멈춥니다. 또 **홈 디렉터리 자체가 git 저장소**인 dotfiles 환경에서는 추적되지 않는 하위 폴더 캡처에 명시적 프로젝트 지정(`--project`, `ENGRAM_PROJECT`, `.engram/config.json`)을 요구합니다. `--all`(HTTP `all_projects=true`)로 모든 프로젝트를 한 번에 읽을 수 있습니다.

### 인터페이스 4개: CLI · MCP(27툴) · HTTP API · TUI

| 인터페이스 | 시작 명령 | 무엇을 하나 |
| :--- | :--- | :--- |
| **CLI** | `engram <command>` | `setup`, `serve`, `mcp`, `tui`, `run/ps/stop/logs/restart`(도커식 데몬 관리), `test`, `init`, `search`, `save`, `delete`, `timeline`, `context`, `stats`, `export`·`import`, `sync`, `conflicts`, `doctor`, `compatibility`, `migrate-copy`, `projects`, `obsidian-export`, `cloud`, `version` |
| **MCP stdio** | `engram mcp` | 기본 **27개 툴**(`all`). `--tools=agent` **23개**, `--tools=admin` **6개**, `--tools=core` **6개**. 에이전트가 직접 호출 |
| **로컬 HTTP API** | `engram serve` (기본 `127.0.0.1:7437`) | `GET /health`, `/search?q=`, `/context`, `/timeline`, `/stats`, `/sessions`, `/observations`, `/prompts`, `/export`·`/import`, `/conflicts/*`, `/sync/status`, `/project/current`, `/compatibility` 등. `ENGRAM_SOCKET`으로 POSIX 유닉스 소켓도 가능 |
| **TUI** | `engram tui` | Bubbletea 터미널 UI. Dashboard·Search·Search Results·Recent Observations·Observation Detail·Timeline·Sessions·Session Detail |

**MCP 툴 27개**는 DOCS.md 기준으로 `mem_search`, `mem_search_prompts`, `mem_save`, `mem_update`, `mem_review`, `mem_pin`, `mem_unpin`, `mem_suggest_topic_key`, `mem_delete`, `mem_save_prompt`, `mem_context`, `mem_stats`, `mem_timeline`, `mem_get_observation`, `mem_session_summary`, `mem_session_finalize`, `mem_session_start`, `mem_session_end`, `mem_capture_passive`, `mem_merge_projects`, `mem_current_project`, `mem_list_projects`, `mem_doctor`, `mem_judge`, `mem_consolidate`, `mem_judge_many`, `mem_compare`입니다. DOCS.md는 `agent`(23)와 `admin`(6)이 **`mem_judge_many`·`mem_session_finalize` 둘을 공유**하므로 23 + 6 - 2 = 27이 된다고 설명합니다. `core` 6개는 일상 연산만 노리는 최소 프로필입니다(실측에서 `--tools=core` 6개 확인).

**TUI**는 `j`/`k` 또는 화살표로 이동, `Enter`로 상세 진입, `c`로 내용을 클립보드(OSC 52)로 복사, `t`로 타임라인, `s` 또는 `/`로 검색, `Esc`/`q`로 뒤로 가기·종료입니다. 활성 세션의 항목에는 `(active)` 배지가 붙고 위로 정렬됩니다.

### 동기화·공유: Git Sync(청크) · Export/Import · Engram Cloud(옵션) · Obsidian(베타)

**로컬이 정본**입니다. 다른 기기와 나누는 방법은 세 가지입니다.

1. **Git Sync(청크)**: `engram sync`가 새 메모리를 `.engram/chunks/` 아래 **gzip 압축 JSONL 청크**로 내보내고 `.engram/manifest.json`(작은 append-only 색인)이 목록을 관리합니다. 청크는 내용 해시(SHA-256 접두)로 이름이 붙어 **한 번만 import**되므로, 여러 개발자가 각자 청크를 만들어도 git merge 충돌이 나지 않습니다. 문서 예시로 세션 8개 + 관측 10개가 **약 2KB**입니다.
   - 기본적으로 **프롬프트(`user_prompts`)는 내보내지 않습니다.** `--include-prompts`로 명시적으로 켤 때만 포함되고, `--all`·`--project NAME`과 함께 쓸 수 있습니다.
   - `engram sync --import`(매니페스트에 있는 미수입 청크 가져오기), `--status`(로컬·원격 청크 수)도 있습니다.
2. **Export / Import**: `engram export`는 세션·관측·프롬프트·핀 상태·관계 메타데이터를 담은 **버전 붙은 JSON 백업**(현재 `0.2.0`, `0.1.0` 호환)이고, `engram import <file>`은 하나의 트랜잭션으로 불러옵니다.
3. **Engram Cloud(옵션)**: 프로젝트 단위 복제·공유와 브라우저 대시보드를 제공하는 **별도 서버**(`engram cloud serve`, PostgreSQL 필요, `ENGRAM_DATABASE_URL`)입니다. 클라이언트 자동 동기화(autosync)는 **옵트인**이며 `ENGRAM_CLOUD_AUTOSYNC=1` · `ENGRAM_CLOUD_TOKEN` · `ENGRAM_CLOUD_SERVER` 세 값이 모두 있어야 시작합니다. 서버는 `ENGRAM_JWT_SECRET`과 프로젝트 허용 목록(`ENGRAM_CLOUD_ALLOWED_PROJECTS`)을 요구하고, 인증 없는 `ENGRAM_CLOUD_INSECURE_NO_AUTH=1` 모드는 로컬 개발 전용입니다. 동기화 대상은 프로젝트 하나이고 `sync --cloud --all`은 설계상 거부됩니다.
4. **Obsidian Brain(베타)**: `engram obsidian-export`로 메모리를 Obsidian 지식 그래프(Markdown)로 내보냅니다.

### 에이전트 연결: 14개 타깃 + 임의의 MCP 에이전트

`engram setup <agent>` 한 줄로 그 에이전트의 MCP·통합 설정을 씁니다(멱등). 그 뒤 에이전트를 재시작하면 됩니다.

| 에이전트 | 설정 명령 | 에이전트 | 설정 명령 |
| :--- | :--- | :--- | :--- |
| Claude Code | `engram setup claude-code` | Kiro | `engram setup kiro` |
| Pi | `engram setup pi` | Cursor | `engram setup cursor` |
| OpenCode | `engram setup opencode` | VS Code(Copilot) | `engram setup vscode-copilot` |
| Gemini CLI | `engram setup gemini-cli` | Kilo Code | `engram setup kilocode` |
| Codex | `engram setup codex` | Kimi Code | `engram setup kimi` |
| Antigravity CLI | `engram setup antigravity-cli` | CommandCode | `engram setup commandcode` |
| Windsurf | `engram setup windsurf` | Qwen Code | `engram setup qwen` |

그 밖의 MCP 호환 에이전트는 `engram mcp`(stdio)를 수동으로 등록합니다.

- **Claude Code**는 플러그인 경로가 따로 있습니다. `claude plugin marketplace add Gentleman-Programming/engram` → `claude plugin install engram`으로 플러그인 자산(세션 훅·압축 복구·Memory Protocol 스킬)을 받고, `engram setup claude-code`가 MCP 등록(`engram mcp --tools=agent`)과 플러그인 갱신을 맡습니다. 훅에 `jq`와 `curl`이 필요하고, 이미 설치된 플러그인은 **user 스코프 사본만 갱신**합니다. plug-in 없이 bare MCP만 쓸 때는 컨텍스트 압축(compaction) 뒤에 Engram을 다시 떠올리게 하는 문장을 `CLAUDE.md`에 넣기를 권합니다.
- **Pi**는 `gentle-engram`이라는 동반 패키지가 따로 릴리스됩니다(최신 `pi-v0.10.0`, 2026-12-23 07:17 KST). npm 패키지 `gentle-engram`으로 배포되고, Go MCP 서버 대신 HTTP 런타임을 쓰는 네이티브 통합입니다.
- **OpenCode**는 `engram setup opencode`가 `~/.config/opencode/plugins/engram.ts`(세션 추적·Memory Protocol·compaction 복구)와 MCP 등록을 함께 씁니다. 필요하면 엔진이 HTTP 서버를 자동으로 띄웁니다.
- 에이전트가 컨텍스트를 압축(요약)해 버리면 Engram을 잊을 수 있습니다. 문서는 압축 직후 **먼저 요약을 `mem_session_summary`로 보존하고 `mem_context`를 부르라**는 규칙을 권장합니다.

## 실측 — v3.9.0 리눅스 바이너리를 내려받아 직접 돌려봤다

문서 설명만으로 끝내지 않고, 이 작업 환경(Linux x86_64, Go 툴체인 없음)에서 **공식 릴리스 자산을 내려받아** 실제로 돌려봤습니다. 시각은 모두 **2026년 12월 31일 12:45~12:49 KST**입니다.

### ① 내려받기와 체크섬 검증

```bash
curl -sL -o engram_3.9.0_linux_amd64.tar.gz \
  https://github.com/Gentleman-Programming/engram/releases/download/v3.9.0/engram_3.9.0_linux_amd64.tar.gz
curl -sL -o checksums.txt \
  https://github.com/Gentleman-Programming/engram/releases/download/v3.9.0/checksums.txt
sha256sum engram_3.9.0_linux_amd64.tar.gz
# aaea383d0c99e7c134718c79326c748891672d1387b6e42c1e429ed00aa3eb98  engram_3.9.0_linux_amd64.tar.gz  ← checksums.txt와 일치
tar tzf engram_3.9.0_linux_amd64.tar.gz
# tools/cloud-sync-projects.ps1
# tools/cloud-sync-projects.sh
# engram
```

- 아카이브 **8,677,102 B(8.68 MB)** → 압축을 풀면 `engram` 바이너리 **23,376,034 B(약 23.4 MB)** 하나입니다.
- 아카이브 안에는 `tools/cloud-sync-projects.sh`·`.ps1` 두 스크립트가 함께 있습니다.

### ② 버전과 첫 실행 — 기본 업데이트 확인이 보인다

```text
$ ./engram version
engram 3.9.0

$ ENGRAM_DATA_DIR=/workspace/.../test/data engram stats   # 첫 실행
Could not check for updates: GitHub API returned 401 Unauthorized. Set GH_TOKEN or GITHUB_TOKEN to reduce rate limits.

Engram Memory Stats
  Sessions:     0
  Observations: 0
  Prompts:      0
  Projects:     none yet
  Database:     /workspace/.../test/data/engram.db
```

첫 줄이 **기본 업데이트 확인이 실제로 GitHub API를 호출한다**는 증거입니다. 이 환경에서는 토큰 없이 호출해 401이 났고, 확인 결과(실패 포함)는 24시간 동안 캐시됩니다. `ENGRAM_NO_UPDATE_CHECK=1`을 주면 이 호출이 사라집니다(뒤의 실측은 모두 이 값을 줬습니다).

### ③ 저장 → 검색 → `<private>` 마스킹

프로젝트 폴더를 git 저장소로 만들고 `origin`을 `https://github.com/example/demo-app.git`으로 두었습니다. `ENGRAM_DATA_DIR`은 임시 폴더로 지정해 홈 디렉터리는 건드리지 않았습니다.

```bash
engram save "Upload retry idempotency" "**What**: Added retry-safe upload handling.
**Why**: Retries could create duplicate records.
**Where**: internal/upload/handler.go
**Learned**: Reuse the request id as the idempotency key." --type decision

engram save "Auth model uses JWT RS256" "**What**: Auth tokens are RS256 JWTs issued by the gateway. Secret: <private>sk-supersecret123</private>" --type architecture

engram search "retry idempotency"
engram search "supersecret123"
engram search "gateway"
```

```text
Memory saved: #1 "Upload retry idempotency" (decision)
Memory saved: #2 "Auth model uses JWT RS256" (architecture)

Found 1 memories:
[1] #1 (decision) — Upload retry idempotency
    **What**: Added retry-safe upload handling.
    ...
    2026-12-31 12:46:12 | project: demo-app | scope: project

No memories found for: "supersecret123"

Found 1 memories:
[1] #2 (architecture) — Auth model uses JWT RS256
    **What**: Auth tokens are RS256 JWTs issued by the gateway. Secret: [REDACTED]
```

- `<private>sk-supersecret123</private>`는 저장 단계에서 **`[REDACTED]`** 로 바뀌었고, 원래 비밀 문자열로 검색하면 **아무것도 나오지 않았습니다**. SQLite 원본 행을 직접 열어 봐도 `Secret: [REDACTED]`만 있었습니다.
- 프로젝트는 git remote에서 **`demo-app`** 으로 자동 인식됐습니다(`project_source: git_remote`).

### ④ 한국어 검색 — 두 글자도 LIKE 폴백으로 찾힌다

```bash
engram save "SQLite FTS5 검색 설정" "**What**: 토큰화는 trigram이고 3글자 미만은 LIKE 폴백. ..." --type discovery
engram search "검색 설정"   # 4자 → trigram
engram search "검색"        # 2자 → LIKE 폴백
engram search "토큰화"      # 3자 → trigram
engram search "SQLite 검색" # 혼합
```

네 번 모두 **#3 관측을 찾아냈습니다**. 한국어 메모리도 별도 형태소 분석기 없이 trigram(3글자 이상)·LIKE(짧은 말) 조합으로 동작합니다. 다만 공식 문서가 보장하는 한국어 전용 튜닝은 아니고, 짧은 말은 **최신순 LIKE 폴백**이라 결과가 많아지면 관련도 순이 아닙니다.

### ⑤ 컨텍스트·타임라인·통계·내보내기·진단

```text
$ engram context
## Memory from Previous Sessions
### Recent Sessions
- **demo-app** (2026-12-31 12:46:12) [2 observations]
### Recent Observations
- [architecture] **Auth model uses JWT RS256**: ... Secret: [REDACTED]
- [decision] **Upload retry idempotency**: ...

$ engram timeline 1
Session: demo-app (2026-12-31 03:46:12.444438207)
Total observations in session: 2
>>> #1 [decision] Upload retry idempotency <<<
─── After ───
  #2 [architecture] Auth model uses JWT RS256 — ... Secret: [REDACTED]

$ engram stats
  Sessions: 1 · Observations: 2 → (한국어 샘플 저장 후) 3 · Prompts: 0 · Projects: demo-app

$ engram export backup.json
  Sessions: 1 · Observations: 2 · Prompts: 0

$ engram doctor
  ... 모든 점검 항목 [ok] — orphaned_observation_session, sqlite_lock_contention, sync_target_closed_space 등
```

- DB 파일은 관측 2건 시점 **380,928 B**, 권한 **`-rw-------`(0600)**, 디렉터리 `0700`이었습니다. 관측 3건에서는 385,024 B가 됐습니다.
- `engram doctor`는 읽기 전용 진단으로, 이 저장소에서는 모든 체크가 `[ok]`였습니다.

### ⑥ Git Sync — 청크 파일 크기

```text
$ engram sync --project demo-app
Warning: sessions, observations, and any included prompts may contain sensitive content.
Review .engram/ before sharing; committed content can remain permanently in Git history.
...
.engram/manifest.json            221 B
.engram/chunks/e3e35961.jsonl.gz 537 B
```

관측 2~3건짜리 저장소의 청크는 **537 B**였습니다. 명령이 출력한 경고 문구가 그대로 보안 주의점입니다 — 프롬프트는 기본 제외지만 **세션·관측 자체에 비밀이 들어갈 수 있으니** `.engram/`을 확인하고 커밋하라고 합니다.

### ⑦ 자체 테스트 `engram test --quick`

```text
$ engram test --quick
Engram self-test (all suite, quick mode)
PASS  reliability/database_save_search_context  15ms
PASS  reliability/concurrent_local_writes  32ms
PASS  performance/store_search  83ms  20 operations  537.8 ops/s
Result: PASS (131ms)
```

저장→검색→컨텍스트, 동시 로컬 쓰기, 검색 성능 3개 스위트가 **131ms** 만에 PASS했습니다.

### ⑧ HTTP API — `engram serve`

```text
$ engram serve 7437 &
GET /health
{"capabilities":{"isolated_session_registration":true,"root_session_resume":true,"runtime_session_conditional_end":true,"runtime_session_resolution":true},"instance_id":"f0ef03...","service":"engram","status":"ok","version":"3.9.0"}

GET /project/current
{"available_projects":null,"cwd":".../test/proj","project":"demo-app","project_path":"...","project_source":"git_remote"}

GET /stats
{"total_sessions":1,"total_observations":2,"total_prompts":0,"projects":["demo-app"]}

GET /search?q=retry
[{"id":1,"sync_id":"obs-b7aaa9482948ec0c","session_id":"manual-save-demo-app","type":"decision","title":"Upload retry idempotency",...}]
```

실제로 돌려보니 두 가지 함정이 보였습니다.

- 검색 파라미터 이름은 `query`가 아니라 **`q`** 입니다. `?query=retry`로 보내면 `{"error":"q parameter is required"}`가 돌아옵니다. 응답은 텍스트 래퍼 없이 **JSON 배열**입니다.
- `ENGRAM_HTTP_TOKEN`을 설정하지 않은 상태에서 `DELETE /observations/1`을 보내면 **400**이 돌아옵니다. 관측 변경·삭제에는 호출자가 `expected_project`(소유 프로젝트 단언)를 함께 보내야 하며, 이는 인증이 아니라 정합성 검사입니다.

### ⑨ MCP 서버 — 초기화·툴 목록·실제 호출

`engram mcp`를 stdio 자식 프로세스로 띄워 JSON-RPC로 말을 걸었습니다.

```text
initialize → serverInfo {"name":"engram","version":"3.9.0"}, protocolVersion 2025-06-18
tools/list → all(기본) 27개 / --tools=agent 23개 / --tools=core 6개
tools/call mem_search {"query":"retry idempotency"}
→ {"project":"demo-app","project_source":"git_remote","result":"Found 1 memories, best full matches first, then by relevance ...",
   "results":[{"id":1,...,"type":"decision","state":"active","review_after":"2027-07-01 03:46:12",...}]}
```

- 기본 27개, `agent` 23개, `core` 6개가 문서와 **정확히 일치**했습니다.
- `mem_search` 응답에 `review_after`(2026-12-31 저장 → 2027-07-01)가 붙어, `decision` 6개월 검토 주기도 실제와 같았습니다.

### 실측하지 않은 것

아래는 이 환경에서 돌려보지 않았고 문서 기준으로만 정리한 부분입니다. 결과를 확인한 것처럼 쓰지 않으려고 따로 적어 둡니다.

- **TUI**(`engram tui`) — 상호작용 터미널 UI라 자동으로 돌리지 않았습니다.
- **Engram Cloud 서버**(`engram cloud serve`) — PostgreSQL이 필요해 띄우지 않았습니다.
- **실제 에이전트 연결**(`engram setup claude-code` 등) — 이 환경에 해당 에이전트가 없습니다. 설정 명령·파일 경로는 문서 기준입니다.
- **Go 소스 빌드** — Go 툴체인이 없어 릴리스 바이너리로만 검증했습니다.
- **macOS·Windows 바이너리**, **의미 비교(`conflicts scan --semantic`)**, **Obsidian 내보내기**.

> 이 실측은 제가 만든 3건의 샘플에 대한 결과입니다. 실제 저장소 규모(수만 건)에서의 검색 속도·정확도는 릴리스 노트가 보고한 수치에 의존합니다.

## 지금의 한계 — 열린 이슈와 문서에서 읽는 것

2026년 12월 31일 기준 **열린 이슈 82개, 열린 PR 34개**입니다. 최근에 올라온 이슈를 보면 지금 무엇이 아쉬운지 잘 드러납니다.

| 이슈 | 올라온 날 | 요약 |
| :--- | :--- | :--- |
| [#2672](https://github.com/Gentleman-Programming/engram/issues/2672) | 12-30 | (기능·승인됨) Cloud에 옵트인 TOTP 로그인, 그룹 기반 프로젝트 접근, 관리자 감사 로그 |
| [#2671](https://github.com/Gentleman-Programming/engram/issues/2671) | 12-30 | (기능) TUI에 외부 변경을 반영하는 Reload(`r`) 동작 |
| [#2670](https://github.com/Gentleman-Programming/engram/issues/2670) | 12-30 | (기능) 어휘 토큰이 겹치지 않을 때만 쓰는 **옵트인 시맨틱 리콜** — 즉 기본 검색은 여전히 단어 겹침이 필요 |
| [#2669](https://github.com/Gentleman-Programming/engram/issues/2669) | 12-30 | (버그) v3.9.0에서 Cloud autosync가 켜져 있으면 isolated 세션을 재개할 수 없음 |
| [#2666](https://github.com/Gentleman-Programming/engram/issues/2666) | 12-29 | (기능) 답할 수 없는 다단어 검색에서 약한 단일 토큰 OR 일치를 기권 처리 |
| [#2665](https://github.com/Gentleman-Programming/engram/issues/2665) | 12-29 | (기능) 동기화 시 **의도치 않은 비밀 유출 차단**과 로컬 비밀 정리 — 지금은 비밀 필터가 없음 |
| [#2664](https://github.com/Gentleman-Programming/engram/issues/2664) | 12-29 | (버그) MCP delivery guarantee가 사용자 응답을 중복 표시할 수 있음 |
| [#2649](https://github.com/Gentleman-Programming/engram/issues/2649) | 12-27 | (버그) `setup gemini-cli`가 사용자의 기존 `system.md`를 덮어씀 |
| [#2673](https://github.com/Gentleman-Programming/engram/issues/2673) | 12-31 | (문서) Gentle AI 동기화 후 Codex 프롬프트 덮어쓰기 확인 방법 |

최근 닫힌 이슈도 비슷한 결입니다. [#2524](https://github.com/Gentleman-Programming/engram/issues/2524)(12-29 닫힘, MCP 인자를 다르게 표기하면 툴에 닿기 전에 거부), [#2520](https://github.com/Gentleman-Programming/engram/issues/2520)(Windows Git Bash safe mode에서 조용히 프롬프트 캡처를 건너뜀), [#2618](https://github.com/Gentleman-Programming/engram/issues/2618)(CLI 숫자 플래그가 잘못돼도 기본값으로 실행)처럼 **빠르게 고치면서도 거친 모서리가 남아 있는** 단계입니다. 이슈는 대부분 며칠 안에 PR로 이어지지만, 버전을 고정하지 않으면 동작이 달라질 수 있습니다.

문서가 직접 밝히는 한계와 주의점은 이렇습니다.

- **검색은 어휘 기반이다.** 단어가 하나도 겹치지 않는 질의는 찾지 못하고, 프롬프트 검색은 모든 단어를 요구합니다. 임베딩·시맨틱 검색은 옵트인 제안(#2670) 상태입니다. v3.9.0에서 검색 시간이 약 2배가 됐습니다.
- **로컬 저장소는 단일 사용자·신뢰된 로컬 클라이언트 모델이다.** DOCS.md 원문은 **"The local store supports one user with trusted local clients and processes. It does not promise isolation between mutually untrusted clients or projects. Loopback TCP alone does not authenticate callers"** 입니다. 멀티테넌트 격리·프로젝트 권한은 로컬에 없습니다.
- **`ENGRAM_HTTP_TOKEN`은 선택적이다.** 설정해도 `DELETE /sessions/{id}`, `DELETE /observations/{id}`, `DELETE /prompts/{id}`, `GET /export`, `POST /import`, `POST /projects/rescue-ownership`만 베어러 인증을 요구하고, 다른 경로는 열려 있습니다(관측 PATCH는 이 래퍼의 대상이 아닙니다). 토큰이 없으면 기본값은 "설정 없는 로컬"입니다.
- **네트워크 파일시스템 거부.** NFS·SMB/CIFS 데이터 디렉터리에서는 열지 않습니다.
- **업데이트 확인이 기본 켜짐.** 24시간에 한 번 GitHub API에 최신 릴리스 번호를 묻습니다(메모리·프로젝트 이름은 보내지 않지만 IP는 전달, `GH_TOKEN`/`GITHUB_TOKEN`이 있으면 그 토큰도 전송). `docs/privacy.md`에 명시돼 있고 `ENGRAM_NO_UPDATE_CHECK=1`로 끕니다.
- **Windows 바이너리는 미서명.** Windows Defender·ESET·Brave가 사전 빌드 Go 바이너리를 가짜 양성(`Trojan:Script/Wacatac.H!ml` 등)으로 잡은 사례가 있고, Windows 11 Smart App Control이 실행 자체를 막은 이슈([#1703](https://github.com/Gentleman-Programming/engram/issues/1703))도 문서에 적혀 있습니다. SignPath Foundation의 무료 코드 서명 프로그램에는 합격했지만 **프로덕션 인증서는 아직 발급되지 않았습니다**.
- **보안 수정은 최신 안정 버전만.** `SECURITY.md`는 최신 안정 릴리스만 보안 수정을 받고 RC·구버전은 보장하지 않는다고 못 박습니다. 접수 후 48시간 내 확인, 5영업일 내 초기 평가, 심각·높음 30일 내 수정 목표입니다.
- **소스 빌드는 Go 1.26.12**가 필요합니다. 사전 빌드 바이너리를 쓰면 Go가 없어도 됩니다.
- **문서가 방대하다.** `DOCS.md`만 2,454줄, `docs/AGENT-SETUP.md` 1,126줄, `CONTRIBUTING.md` 1,093줄입니다. 문서와 코드가 어긋나면 코드·테스트가 정본이라고 DOCS.md가 스스로 적어 둡니다.
- **기여가 소수에 집중돼 있다.** 상위 2개 계정이 커밋의 89.1%, 상위 10개가 94.78%입니다. 핵심 개발자 둘이 거의 모든 커밋을 내는 구조입니다.

### 문서·수치 팩트체크

- **초기 조회와 달라진 점**: 이 작업을 맡을 때 참고한 수치(★ 8,769 · 포크 864 · `open_issues_count` 115 · 최근 푸시 2026-12-29)는 12-31 12:48 KST에 별·포크·`pushed_at`이 그대로였고, `open_issues_count`만 **115 → 116**으로 늘었습니다(열린 PR 하나 증가). `pushed_at` 12-29 21:16 UTC는 `main` 커밋이 아니라 새 브랜치 `fix/codex-late-registration` 푸시 때문이었습니다.
- **"릴리스 139개"의 구성**: GitHub Releases API 두 페이지(100 + 39)를 합친 값입니다. 이 안에 Pi 동반 패키지 `pi-v*` 14개와 프리릴리스 `v2.0.0-rc.1~12` 12개가 들어 있어, **코어 안정 `v*` 릴리스는 113개**입니다. 태그 목록에는 `v3.5.3`이 있지만 Releases에는 대응 항목이 없습니다.
- **"27개 툴" = 23 + 6 - 2**: 실행한 MCP `tools/list`가 27·23·6으로 문서와 일치했습니다.
- **DOCS.md 요약 표와 실제 스키마**: DOCS.md의 "Database Schema"가 나열한 테이블은 20개 남짓인데, 실제 `engram.db`에는 테이블 32개 + 트리거 8개가 있었습니다. 문서가 "마이그레이션이 정본"이라고 밝힌 대로 실제가 더 많습니다.
- **의존성 버전**: DOCS.md의 의존성 표(`modernc.org/sqlite v1.58.0`, `mcp-go v0.44.0`, `bubbletea v1.3.10`)은 `go.mod`와 일치했습니다.
- **v3.9.0 릴리스 노트의 수치·기능**(검색 기본값 변경, 프롬프트 2,000자 절단 제거, Windows `ENGRAM_DATA_DIR` 회귀 수정)은 릴리스 노트 서술이며, 이 환경에서는 `--match all|any` 옵션 존재와 응답의 "best full matches first, then by relevance" 안내 문구까지만 확인했고, 절반 예약 동작 자체를 수치로 측정하지는 않았습니다.
- **비교 문서의 claude-mem 수치("28K+ stars")** 는 Engram 문서의 서술로만 인용했고 claude-mem 저장소를 따로 조회하지 않았습니다.

## 기존 글과 비교 — 이 블로그의 "메모리·에이전트·SQLite" 글들 사이에서

이 블로그에는 이미 AI 에이전트 하네스·메모리·SQLite를 다룬 글이 여럿 있습니다. 나란히 놓으면 Engram의 자리가 분명해집니다.

| 프로젝트(글) | 무엇을 하는가 | 메모리·저장 방식 | 실행 형태 | 라이선스 · 규모(각 글 조회 시점) |
| :--- | :--- | :--- | :--- | :--- |
| **Gentleman-Programming/engram** (이 글, 43편) | **AI 코딩 에이전트의 영구 메모리**(관측·세션·프롬프트) | **SQLite + FTS5**, 에이전트가 정리한 요약 | 단일 Go 바이너리(CLI·MCP·HTTP·TUI) | MIT · ★ **8,769** · `v3.9.0` |
| [axoviq-ai/synthadoc](/synthadoc-self-hosted-llm-wiki/) (4편) | 문서를 출처 줄까지 인용하는 셀프호스팅 LLM 위키 | 벡터 저장소 + Markdown 위키 | Python 엔진 + TS 웹 UI·Docker | AGPL-3.0 · ★ 2,132(12-27 조회) |
| [Mintplex-Labs/anything-llm](/anything-llm-local-ai-rag-agent/) (3편) | 내 문서와 로컬 LLM으로 만드는 올인원 RAG 에이전트 | 문서 임베딩(벡터) | Docker·데스크톱 앱 | MIT · ★ 69,660(12-27 조회) |
| [bytedance/deer-flow](/bytedance-deer-flow-superagent-harness/) (26편) | 샌드박스·메모리·스킬·서브에이전트를 묶은 SuperAgent 하네스 | 하네스의 한 부품으로 장기 메모리(DeerMem 등) | Docker·Python·Node.js 풀스택 | MIT · ★ 87,119 · `v2.2.0`(12-29 조회) |
| [affaan-m/ECC](/affaan-m-ecc-agent-harness-system/) (27편) | 스킬 329·에이전트 72·훅·인스팅트·메모리로 만든 코딩 하네스 | 마크다운 메모리 볼트(선택적 MCP) | 에이전트 플러그인 세트 | MIT · ★ 331,180 · `v2.2.3`(12-29 조회) |
| [garrytan/gstack](/garrytan-gstack-agent-shipping-kit/) (30편) | 코드 리뷰·파괴 명령 가드·증거 PR을 붙이는 스킬 세트 | (메모리는 범위 밖) | 에이전트 스킬 폴더 | MIT · ★ 146,259 · `v1.116.1.0`(12-29 조회) |
| [yetone/alma](/alma-ai-agent-harness-herdr-gui/) (2편) | Claude Code·Codex를 채팅처럼 읽고 폰에서 응답하는 하네스 GUI | (에이전트 세션 관리) | Go 데스크톱 + 모바일 | MIT · ★ 5,969(12-27 조회) |
| [Go 실전 #5](/go-database-sql-sqlite-todo-api-05/) (연재) | `database/sql` + `modernc.org/sqlite`로 Todo API 만들기 | SQLite (순수 Go 드라이버) | Go 학습 예제 | — |

**표의 숫자는 각 글을 쓸 때 조회한 스냅샷**이라 지금과 다를 수 있습니다. 비교의 핵심은 수치보다 층위입니다.

### Go 실전 #5와 연결 — 같은 `modernc.org/sqlite`를 실제 제품은 이렇게 쓴다

이 블로그의 [Go 실전 #5](/go-database-sql-sqlite-todo-api-05/)는 C 컴파일러 없이 크로스 컴파일하려고 **`modernc.org/sqlite`** 를 썼습니다. Engram도 정확히 같은 드라이버를 씁니다(연재 예제 `v1.64.0` vs Engram `v1.58.0`). 연재에서 다룬 **DSN `_pragma`로 연결마다 WAL·`busy_timeout`·외래키 걸기**, 커넥션 풀, 트랜잭션, `*sqlite.Error` 코드 확인 같은 주제가 Engram에서 어떻게 제품 수준으로 확장되는지 비교해 읽으면 좋습니다.

- 연재의 Todo API는 테이블 몇 개 + `database/sql` 직접 질의지만, Engram은 **`observations_fts` FTS5 가상 테이블과 트리거**, 스키마 마이그레이션(`Store.migrate`), 소프트 삭제 톰스톤, 동기화 저널, 읽기 전용 진단 연결까지 갖췄습니다.
- Engram이 "왜 Go + SQLite인가"에 대한 답(**CGO 없는 단일 바이너리, 서버급 DB 없이도 95%의 검색 요구 충족**)은 연재 1편의 드라이버 선택 기준과 같은 맥락입니다.

### AnythingLLM(#3)·Synthadoc(#4)와 비교 — "문서를 찾아 주는 RAG" vs "경험을 기억하는 메모리"

[AnythingLLM](/anything-llm-local-ai-rag-agent/)과 [Synthadoc](/synthadoc-self-hosted-llm-wiki/)은 **내가 가진 문서**를 임베딩해 질문에 답하는 RAG·위키입니다. Engram은 문서를 넣지 않습니다. **에이전트가 작업 중에 배운 결정·버그 원인·규칙**을 짧은 관측으로 쌓고, 단어로 찾습니다.

- RAG: "매뉴얼에 뭐라고 쓰여 있나?" → 벡터 검색, 문서 조각 인용.
- Engram: "이 저장소에서 인증을 왜 JWT RS256으로 바꿨었나?" → 프로젝트별 관측 검색·타임라인.
- 실측에서 본 것처럼 검색은 **임베딩 없이 FTS5**라 별도 모델·벡터 DB가 필요 없고, 대화 한 줄이면 저장됩니다. 대신 **문서 요약·의미 유사 검색은 못 합니다.**

### ECC(#27)·deer-flow(#26)·gstack(#30)과 비교 — "하네스의 한 부품" vs "독립 메모리 레이어"

[ECC](/affaan-m-ecc-agent-harness-system/)와 [deer-flow](/bytedance-deer-flow-superagent-harness/)는 메모리를 **자기 하네스의 한 기능**으로 안고 있습니다. ECC에는 마크다운 메모리 볼트(`.ecc/memory/`, `ecc memory`)와 선택적 `ecc-memory-mcp`가 있고, deer-flow는 `memory.manager_class`로 DeerMem·mem0 등을 고릅니다. [gstack](/garrytan-gstack-agent-shipping-kit/)은 배포·리뷰 쪽 스킬 세트라 메모리 자체는 범위 밖입니다.

Engram은 반대로 **메모리만 따로 떼어 낸 도구**입니다. 그래서 조합이 자연스럽습니다.

- 하네스(ECC·gstack·deer-flow)는 그대로 쓰고, 그 위에서 **기억 레이어만 Engram으로 통일**하면 에이전트를 바꿔도 메모리가 남습니다.
- ECC의 `ecc-memory-mcp` 같은 자체 메모리와 역할이 겹치므로, 둘을 같이 설치하면 에이전트에게 "어느 메모리에 무엇을 쓸지" 규칙을 정해 줘야 합니다. Engram의 Memory Protocol은 `mem_save`를 언제 부를지 스스로 기준을 제시합니다.

> 한 줄 정리: **문서를 찾으려면 AnythingLLM·Synthadoc**, **에이전트 전체를 키트로 묶으려면 ECC·gstack·deer-flow**, **에이전트가 작업하며 배운 것을 세션 너머로 이어 가려면 Engram**입니다.

## 어디에 쓰면 좋을까? (주요 활용처)

- **몇 주에 걸친 프로젝트의 "왜"를 기억하기**: 버그 원인·아키텍처 결정·설정 변경을 `decision`·`bugfix`·`architecture` 관측으로 남기고 다음 세션에서 `mem_context`·`mem_search`로 복구합니다. 실측에서 `engram context`가 "Memory from Previous Sessions"로 최근 세션·관측을 그대로 돌려줬습니다.
- **`CLAUDE.md`·`AGENTS.md`의 보완**: 정적 규칙은 그대로 두고, 거기 적기 애매한 **축적된 경험**을 Engram에 쌓습니다. README의 운영 계약도 "트랜스크립트 저장소가 아니라 **큐레이션된 프로젝트 메모리**로 쓰라"고 합니다.
- **여러 프로젝트·모노레포 분리**: git remote 이름으로 프로젝트를 자동 인식하고, `engram init <name>`으로 고정하며, `--all`·`all_projects`로 전체 조회합니다. 실측처럼 `demo-app`으로 자동 분류됐습니다.
- **에이전트 갈아타기**: Claude Code로 시작해 Codex나 Gemini CLI로 옮겨도, MCP로 연결해 같은 SQLite 파일을 읽게 하면 기억이 따라옵니다(agent-agnostic).
- **팀 공유(옵션)**: `engram sync`로 만든 청크를 사내 비공개 git 저장소에 커밋해 공유하거나, 자체 호스팅 Engram Cloud로 프로젝트 단위 복제·웹 대시보드를 씁니다. `docs/TEAM-USAGE.md`에 공유 규칙이 있습니다.
- **프라이버시가 중요한 로컬 작업**: 텔레메트리·광고 없음(`docs/privacy.md`), 데이터는 로컬 SQLite 파일 하나, `<private>` 태그 2중 제거, 클라우드 없이 완전 오프라인 동작.
- **작업 회고·감사**: `engram timeline`, `engram export`(JSON 백업), TUI 브라우즈, `engram doctor` 진단으로 "무엇을 언제 왜 정했는지"를 사람이 확인할 수 있습니다.
- **동기화가 필요한 폐쇄망·단일 PC**: 바이너리 하나와 DB 파일 하나를 복사하면 됩니다(`migrate-copy`·`compatibility` 도구도 제공).
- **안 맞는 경우**: 임베딩 기반 의미 검색이 꼭 필요하거나, 여러 사용자를 권한으로 격리하는 서버가 필요하거나, 원시 로그·대화 전문을 통째로 보관하려는 용도라면 다른 도구가 맞습니다.

## 어떻게 쓰는지 (설치부터 MCP·HTTP·TUI까지)

> **검증 범위 안내**: 아래 명령·옵션은 저장소 README·DOCS.md·docs/INSTALLATION.md·docs/AGENT-SETUP.md·`go.mod`와 실행한 바이너리 v3.9.0의 출력을 대조해 정리했습니다. **설치(바이너리)·저장·검색·`<private>` 마스킹·한국어 검색·HTTP `/health`·MCP 27/23/6툴·자체 테스트**는 이 환경에서 실제로 확인했고 위 실측 절이 그 결과입니다. **에이전트 setup·Cloud 서버·TUI·Windows/macOS**는 문서 기준입니다.

### 1) 설치 — 바이너리 하나, 또는 Homebrew·Go

```bash
# 릴리스 바이너리 (macOS/Linux, 이 글이 검증한 경로)
# https://github.com/Gentleman-Programming/engram/releases 에서 플랫폼에 맞는 아카이브를 받고
sha256sum engram_3.9.0_linux_amd64.tar.gz   # checksums.txt와 비교
tar xzf engram_3.9.0_linux_amd64.tar.gz
install -m 0755 engram ~/.local/bin/engram
engram version                              # engram 3.9.0

# Homebrew (macOS/Linux)
brew install gentleman-programming/tap/engram

# Go 1.26.12 이상이 있으면 소스에서
go install github.com/Gentleman-Programming/engram/v3/cmd/engram@latest
```

- 아카이브는 `engram_3.9.0_<os>_<arch>.tar.gz`(macOS·Linux) 또는 `.zip`(Windows)이고 `darwin`·`linux`·`windows` × `amd64`·`arm64` 6종입니다.
- `go install`은 버전 문자열이 `dev`로 찍힙니다. 버전을 남기려면 `go build -ldflags="-X main.version=local-$(git describe --tags --always)" -o engram ./cmd/engram`처럼 넣습니다.
- **Windows**: 사전 빌드 zip을 풀어 PATH에 두거나 `go install`을 씁니다. 백신 오탐·Smart App Control 차단 사례가 문서에 적혀 있으니, 막히면 정책을 끄지 말고 보안 관리자에게 문의하라고 안내합니다.

### 2) 에이전트에 연결

```bash
# 예: Claude Code
engram setup claude-code

# 예: Codex
engram setup codex

# 그 밖의 MCP 호환 에이전트 — 수동 stdio 등록
# command: engram   args: ["mcp", "--tools=agent"]
engram mcp --tools=agent      # 직접 띄워 확인할 때
```

- `engram setup <agent>`는 MCP·통합 설정을 쓰고 **MCP 툴 프로필을 기본 `agent`(23개)로** 등록합니다(Claude Code는 `claude mcp add ... engram -- <경로> mcp --tools=agent`).
- 설정 후 **에이전트를 재시작**해야 새 훅·툴이 로드됩니다. Engram 서버는 보통 MCP stdio로 세션마다 뜨므로 미리 띄워 둘 필요가 없습니다.
- `engram setup claude-code`는 Claude 플러그인(마켓플레이스 `engram`)이 이미 있으면 **user 스코프 사본을 갱신**하고, `~/.claude/settings.json`의 `permissions.allow`에 Engram 툴을 넣을지 물어봅니다. 실행 전에 에이전트 설정 파일을 백업해 두면 안전합니다.

### 3) 첫 메모리 — 저장하고, 찾고, 맥락 보기

```bash
# 프로젝트 고정 (선택) — .engram/config.json 생성
engram init my-app

# 저장
engram save "Upload retry idempotency" "**What**: Added retry-safe upload handling.
**Why**: Retries could create duplicate records.
**Where**: internal/upload/handler.go
**Learned**: Reuse the request id as the idempotency key." --type decision

# 검색 (기본: 앞 절반 전체 일치 + 나머지 관련도 순) / 엄격 모드
engram search "retry idempotency"
engram search "retry file" --match all

# 최근 맥락 · 타임라인 · 통계
engram context
engram timeline 1
engram stats
```

- 에이전트에게는 `mem_save`(요약 저장), `mem_search`(2~3 키워드), `mem_timeline`, `mem_get_observation`, `mem_session_summary`(세션 마무리 요약)를 쓰게 하면 됩니다. README의 "For agents" 7개 규칙이 그대로 운영 계약입니다.
- 데이터 위치는 `~/.engram/engram.db`이고, 다른 곳에 두려면 **절대 경로**로 `ENGRAM_DATA_DIR=/data/engram`을 줍니다(상대 경로는 거부).
- 비밀은 본문에 `<private>...</private>`로 감싸면 저장 전에 `[REDACTED]`로 지워집니다. 다만 관측 **제목**은 태그 제거 대상이 아니므로 제목에 비밀을 넣지 마세요.

### 4) 로컬 HTTP API

```bash
engram serve            # 기본 127.0.0.1:7437
engram serve 7437       # 포트 지정 (ENGRAM_PORT로도)
ENGRAM_SOCKET=/run/user/1000/engram.sock engram serve   # POSIX 유닉스 소켓 (TCP와 동시 사용 불가)
ENGRAM_HTTP_TOKEN=... engram serve                      # 선택적 베어러 인증(일부 경로만)
```

- 자주 쓰는 경로: `GET /health`, `GET /search?q=단어`, `GET /context`, `GET /timeline`, `GET /stats`, `GET /project/current`, `GET /export`, `POST /import`, `GET /conflicts`, `GET /sync/status`, `GET /compatibility`.
- **검색 인자는 `q`** 입니다(실측). 응답은 JSON 배열입니다.
- 관측 변경·삭제(`PATCH`/`DELETE /observations/{id}`)에는 `expected_project`를 함께 보내야 하고, 없으면 400입니다.

### 5) MCP 툴 프로필

```bash
engram mcp                     # all: 27개 (기본)
engram mcp --tools=agent       # 23개 — setup이 등록하는 기본값
engram mcp --tools=admin       # 6개 — 삭제·병합·통계 등 관리용
engram mcp --tools=core        # 6개 — 일상 연산 최소 세트
engram mcp --tools=agent,admin # 조합 지정도 가능 (도움말 기준)
engram mcp --project my-app    # 프로세스 기본 프로젝트 고정 (ENGRAM_PROJECT와 동일)
```

`--project`는 cwd 감지보다 우선하고, 명시적 요청 프로젝트보다는 낮습니다.

### 6) Git으로 팀·기기 간 공유

```bash
engram sync --project my-app      # .engram/chunks/*.jsonl.gz + manifest.json 생성 (프롬프트 제외)
engram sync --project my-app --include-prompts   # 프롬프트까지 의도적으로 포함
engram sync --import              # 매니페스트에 있는 미수입 청크 가져오기
engram sync --status              # 로컬·원격 청크 수 확인
```

- `.engram/engram.db`는 gitignore 대상이고, **청크와 매니페스트만** 커밋합니다.
- 커밋 전에 반드시 `.engram/` 내용을 눈으로 확인하세요. 문서도 "prompt exclusion is not automatic redaction or a guarantee that a chunk is safe to publish"라고 경고합니다.
- 백업·이전은 `engram export backup.json` / `engram import backup.json`(트랜잭션 단위)입니다.

### 7) TUI

```bash
engram tui
```

`j`/`k`·화살표 이동, `Enter` 상세, `c` 클립보드 복사(OSC 52), `t` 타임라인, `s` 또는 `/` 검색, `Esc`/`q` 뒤로·종료, `Ctrl+C` 강제 종료. (이 글에서는 자동 검증하지 않았습니다.)

### 8) 진단·자체 테스트·업그레이드

```bash
engram doctor                 # 읽기 전용 운영 진단 (--json, --project P, --check CODE)
engram test --quick           # 격리된 자체 테스트 (실측 131ms PASS)
engram compatibility --data-dir /absolute/path --json   # 기존 저장소를 열지 않고 헤더만 관찰
ENGRAM_NO_UPDATE_CHECK=1 engram stats                    # 업데이트 확인 끄기
```

- 업그레이드는 **바이너리를 바꾸는 것만으로는 부족**합니다. 실행 중인 `engram serve`와 에이전트가 띄운 `engram mcp` 프로세스를 재시작하고 `/health`의 `version`이 새 버전인지 확인하세요.
- `engram run -d` / `ps` / `stop` / `logs` / `restart`로 `engram serve` 데몬을 관리할 수 있습니다(`run -d`가 띄운 데몬만 다룸).

### 9) Engram Cloud(선택) — 자체 호스팅

```bash
# 서버 (PostgreSQL 필요)
ENGRAM_DATABASE_URL="postgres://engram:...@127.0.0.1:5433/engram_cloud?sslmode=disable" \
ENGRAM_JWT_SECRET="<32바이트 이상 무작위>" \
ENGRAM_CLOUD_TOKEN="<토큰>" \
ENGRAM_CLOUD_ALLOWED_PROJECTS="my-project" \
engram cloud serve

# 클라이언트
engram cloud config --server https://cloud.example.com
engram cloud enroll my-project
engram cloud status

# 자동 동기화 (옵트인, 세 값 모두 필요)
ENGRAM_CLOUD_AUTOSYNC=1 ENGRAM_CLOUD_TOKEN=... ENGRAM_CLOUD_SERVER=https://cloud.example.com engram serve
```

- `docker-compose.cloud.yml`로 로컬 서버를 띄울 수 있고, 인증 없는 `ENGRAM_CLOUD_INSECURE_NO_AUTH=1`은 **로컬 개발 스모크 전용**입니다. 원격 노출 전에는 인증·TLS·프로젝트 허용 목록을 반드시 확인하세요.

## 보안 · 운영 시 꼭 챙길 주의사항

### 1. 로컬 HTTP는 인증되지 않은 단일 사용자 서비스다

DOCS.md 원문 그대로 **"Loopback TCP alone does not authenticate callers"** 입니다. `engram serve`는 기본으로 `127.0.0.1:7437`에만 붙고, 같은 PC의 다른 프로세스·다른 사용자·브라우저 탭이 닿을 수 있으면 누구든 읽고 쓸 수 있습니다. `ENGRAM_HTTP_TOKEN`을 설정해도 **일부 경로만** 베어러 인증이 걸립니다(관측 DELETE·프롬프트 DELETE·세션 DELETE·export·import·rescue-ownership). PATCH는 래퍼 대상이 아닙니다. **`0.0.0.0` 바인딩·리버스 프록시·포트 포워딩으로 밖에 열지 마세요.** 원격 사용이 필요하면 Engram Cloud(인증·프로젝트 grant)를 쓰세요.

### 2. 데이터 디렉터리는 로컬 디스크에 둘 것

SQLite WAL은 네트워크 파일시스템에서 안전하지 않아 Engram이 **NFS·SMB/CIFS를 거부**합니다. 집 NAS의 SMB 공유나 가상 드라이브를 `ENGRAM_DATA_DIR`로 지정하면 열리지 않습니다. 백업이 필요하면 `engram export` JSON이나 git sync 청크를 쓰세요.

### 3. 기본 업데이트 확인이 GitHub API를 호출한다

`docs/privacy.md`가 밝히듯 로컬 명령이 24시간에 한 번 GitHub API에 최신 릴리스 번호를 묻습니다. 메모리·프로젝트 이름은 보내지 않지만 IP가 GitHub에 전달되고, `GH_TOKEN`·`GITHUB_TOKEN`이 환경에 있으면 그 토큰이 함께 나갑니다. 실측에서 첫 명령에 `Could not check for updates: GitHub API returned 401 ...`가 찍힌 것이 이 기능입니다. 폐쇄망·익명성을 원하면 **`ENGRAM_NO_UPDATE_CHECK=1`** 을 설정하세요.

### 4. `<private>` 태그와 Git·Export 유출

- `<private>...</private>`는 플러그인과 Go 저장소 **2중으로 제거**됩니다(실측: `[REDACTED]`). 하지만 태그를 빠뜨린 비밀은 그대로 저장되고 검색됩니다.
- `engram sync`는 프롬프트를 기본 제외하지만 **세션·관측에 비밀이 들어가면 그대로 청크에 들어가고, git 푸시 후에는 히스토리에서 지우기 어렵습니다.** 열린 이슈 [#2665](https://github.com/Gentleman-Programming/engram/issues/2665)는 "동기화 시 의도치 않은 비밀 유출 차단"을 요청하며, **지금은 그런 차단이 없습니다**.
- `engram export` JSON과 Obsidian 내보내기도 같은 내용을 담으므로 보관·전송 시 암호화·접근 제어를 직접 챙겨야 합니다.

### 5. Cloud autosync와 데이터가 나가는 경로

`docs/privacy.md`가 정리한 "기기를 떠나는 데이터"는 다음뿐입니다.

| 기능 | 나가는 것 | 어디로 |
| :--- | :--- | :--- |
| Git Sync | 내보낸 메모리(커밋·푸시 후) | 내가 고른 git 원격 |
| Engram Cloud | 등록한 프로젝트의 데이터 | 내가 설정한 서버 |
| `conflicts scan --semantic` | 비교 중인 메모리 | 선택한 `claude`·`opencode` CLI 제공자 |
| 원격 `ENGRAM_URL` | 프롬프트·메모리·세션·프로젝트 정보 | 그 URL의 서버 |

다만 `docs/privacy.md`는 **"Claude Code, Codex, Pi 통합은 Engram을 Cloud autosync 켜진 상태로 시작한다"** 고 적습니다. 서버·토큰이 모두 설정돼 있을 때만 실제로 동작하지만, 토큰을 넣어 둔 적이 있다면 `engram cloud config --clear`와 환경변수 해제 후 **Engram·에이전트를 재시작**하라고 안내합니다(실행 중 프로세스는 옛 설정을 유지). 마지막으로 **에이전트(LLM 제공자)는 Engram이 돌려준 메모리를 모델 제공자에게 보낼 수 있습니다.** 회사 코드·고객 정보가 메모리에 들어간다면 그 경로도 함께 검토하세요.

### 6. `engram setup`은 에이전트 설정 파일을 바꾼다

`engram setup claude-code`는 `~/.claude.json`의 `mcpServers.engram`을 Claude CLI를 통해 쓰고, 마켓플레이스 플러그인을 설치·갱신하며, `~/.claude/settings.json`의 `permissions.allow`에 Engram 툴을 넣을지 묻습니다. 다른 에이전트도 설정 파일을 갱신합니다. 열린 이슈 [#2649](https://github.com/Gentleman-Programming/engram/issues/2649)는 `setup gemini-cli`가 **사용자의 기존 `system.md`를 덮어쓴** 버그입니다. 실행 전에 에이전트 설정을 백업하거나 git으로 관리하세요.

### 7. Windows에서는 서명이 없는 바이너리다

배포되는 Windows 바이너리는 아직 **코드 서명이 없습니다.** 백신 가짜 양성과 Smart App Control 차단(#1703)이 보고돼 있고, 문서는 "백신·Smart App Control을 끄지 말고 보안 관리자에게 정책 검토를 요청하거나 `go install`로 직접 빌드하라"고 안내합니다. 조직 PC에서 강제 설치하지 말고 정책 담당자와 상의하세요.

### 8. 보안 지원은 최신 안정 버전만 — 버전을 고정하고 올리라

`SECURITY.md`·`docs/RELEASE-POLICY.md` 기준으로 **최신 안정 릴리스만** 보안 수정을 받습니다. RC와 구버전은 보장이 없습니다. 취약점 제보는 공개 이슈가 아니라 GitHub Security Advisories로, 접수 48시간 내 확인·5영업일 내 평가·심각·높음 30일 내 수정 목표입니다. 10개월에 139개 릴리스가 나온 만큼, 배포할 때는 **버전·체크섬을 고정**하고 업그레이드 전 릴리스 노트와 마이그레이션 주의사항(예: 3.8.0 → 3.9.0에서 Windows `ENGRAM_DATA_DIR` 회귀 수정)을 읽으세요.

### 9. 삭제·프라이버시의 경계

- `mem_delete`는 소프트 삭제이고 `--hard`가 영구 삭제입니다. `delete project <name> --hard`는 관측과 참조 없는 세션까지 지웁니다. 백업 없이 실행하지 마세요.
- `user_prompts`에 사용자가 입력한 원문이 저장됩니다. Pi의 독립 수명주기 캡처는 `capture_prompt=false`로 꺼지지 않는다고 문서에 적혀 있습니다. 프롬프트를 남기고 싶지 않으면 통합 설정을 확인하세요.
- 로컬 DB를 지우려면 데이터 디렉터리(`~/.engram`)를 지우고, git 청크·export 파일·Obsidian 내보내기·Cloud 서버 사본은 **따로** 지워야 합니다.

### 10. `review_after`·충돌 감지·점수를 과신하지 말 것

- `review_after`는 "검토 프롬프트"이고 경험적으로 보정된 만료일이 아닙니다. 기한이 지나도 메모리는 검색됩니다.
- `mem_save`의 충돌 감지가 실패해도 저장은 성공하고 `candidate_detection_status: "incomplete"`만 붙습니다. "후보 없음"이 "충돌 없음"을 뜻하지는 않습니다.
- Memory Protocol은 에이전트를 위한 산문 계약입니다(서버가 강제하는 권한이 아님). 에이전트가 규칙을 어기면 엉뚱한 메모리가 쌓입니다. 저장 규칙·`topic_key`를 팀 문서로 정해 두세요.

### 11. 라이선스와 상표

코드는 **MIT**(`LICENSE`, Copyright (c) 2026 Alan Buscaglia)입니다. 상업적 사용·수정·재배포가 가능하고 저작권·라이선스 사본 유지 조건이 붙습니다. 다만 **Engram™ 이름과 로고는 상표**(`TRADEMARKS.md`)이고, MIT는 제휴·보증을 암시하는 사용을 허락하지 않습니다. 저장소 안 `plugin/`(OpenCode·Pi·Obsidian 플러그인)과 Cloud 대시보드(templ)는 JavaScript/TypeScript·SQL 코드도 포함합니다(전체의 약 11%).

## 오늘의 실무 포인트 (인사이트)

1. **메모리는 스택이 아니라 "바이너리 하나 + 파일 하나"로 충분하다** — Engram은 벡터 DB도 서버도 런타임도 없이 Go 바이너리 + SQLite 파일로 "세션을 넘는 기억"을 만들어 냈습니다. 순수 Go `modernc.org/sqlite`(CGO 없음)를 쓴 덕에 6개 플랫폼 바이너리를 같은 코드로 배포합니다. 사내 도구를 배포할 때 **설치 부담을 거의 0으로 만드는** 좋은 사례입니다.
2. **저장을 "에이전트의 판단"에 맡기되, 형식을 계약으로 정하라** — 원시 툴 호출을 다 긁는 대신 에이전트가 What/Why/Where/Learned와 세션 요약으로 압축합니다. 압축 비용은 이미 들고 있는 LLM에 얹고, 저장되는 내용은 검색 품질이 높은 요약만 남습니다. 대신 **에이전트에게 "무엇을 언제 저장할지"를 프롬프트 계약(Memory Protocol)으로 알려 줘야** 품질이 나옵니다.
3. **3단계 점진 공개는 토큰 예산 설계다** — 검색 결과는 짧은 미리보기(~100토큰), 필요할 때 타임라인과 전체 내용으로 내려갑니다. 컨텍스트 윈도가 비싼 에이전트 시대에 **메모리 도구가 지켜야 할 기본 예절**입니다.
4. **기억에는 "신선도 관리"가 필요하다 — topic_key·review_after·충돌 판정** — 진화하는 주제는 `topic_key`로 덮어쓰고, 오래된 관측은 `needs_review`로 띄우고, 새 관측이 기존과 겹치면 `mem_judge`로 `supersedes`/`conflicts_with`를 남깁니다. 지우지 않고 **틀렸다는 사실을 기록**한다는 점이 인상적입니다.
5. **git을 동기화 전송로로 재사용하기** — append-only gzip JSONL 청크 + content-hash + 작은 manifest라 merge 충돌이 나지 않고, 이미 쓰는 비공개 git 저장소로 팀 공유가 됩니다. 프롬프트는 기본 제외하되 "제외는 삭제가 아니다"라고 정직하게 경고하는 문서 태도도 참고할 만합니다.
6. **보안 경계를 문서가 정직하게 적어 둔다** — "loopback TCP는 호출자를 인증하지 않는다", "로컬은 단일 사용자 신뢰 모델", "선택적 토큰은 일부 경로만", "Windows 바이너리 미서명", "최신 안정만 보안 지원". 이런 문장을 README·DOCS·SECURITY에 명시해 두면 도입하는 쪽이 **어디까지 믿고 어디부터 직접 통제할지** 판단하기 쉬워집니다.
7. **업데이트 확인·텔레메트리의 기본값을 알고 시작하라** — "텔레메트리 없음"이라고 해도 업데이트 확인은 GitHub에 닿습니다. 끄는 스위치(`ENGRAM_NO_UPDATE_CHECK=1`)와 어떤 값이 나가는지(docs/privacy.md 표)를 확인하는 습관이 폐쇄망·규제 환경 도입의 첫 단계입니다.
8. **에이전트 설정을 건드리는 도구는 백업과 diff가 필수다** — `engram setup`은 편의를 위해 남의 설정 파일(`~/.claude.json`, `system.md` 등)을 고칩니다. 편한 한 줄 명령 뒤에 설정 덮어쓰기 버그(#2649)가 실제로 있었다는 점을 기억하세요.

## 자주 묻는 질문 (FAQ)

### Q. 한 줄로 뭐 하는 건가요?

AI 코딩 에이전트가 세션 중에 배운 결정·버그 원인·규칙을 **SQLite + FTS5**에 관측(observation)으로 저장하고, 다음 세션에서 MCP·CLI·HTTP·TUI로 다시 꺼내 쓰게 하는 **영구 메모리 시스템**입니다. 단일 Go 바이너리이고 라이선스는 MIT입니다.

### Q. 무료인가요?

네. 코드는 MIT, 로컬 기능(CLI·MCP·HTTP·TUI·git sync·export)은 전부 무료입니다. Engram Cloud는 **자체 호스팅 오픈소스 서버**이고, 비용은 내가 띄운 서버·Postgres·네트워크 몫입니다. README는 투자·페이월 없이 GitHub Sponsors로 운영한다고 밝힙니다.

### Q. 어떤 에이전트에서 쓰나요?

Claude Code, Pi, OpenCode, Gemini CLI, Codex, Antigravity, Windsurf, Qwen Code, Kiro, Cursor, VS Code(Copilot), Kilo Code, Kimi Code, CommandCode **14곳**을 `engram setup <agent>`로 지원하고, MCP를 말할 수 있는 에이전트면 `engram mcp`로 수동 연결할 수 있습니다.

### Q. 데이터는 어디에 저장되나요?

기본은 `~/.engram/engram.db` SQLite 파일 하나입니다(WAL, 파일 권한 0600). `ENGRAM_DATA_DIR`에 절대 경로를 주면 바꿀 수 있고, NFS·SMB 같은 네트워크 파일시스템은 거부됩니다. 텔레메트리·광고는 없고, 유일한 기본 외부 통신은 24시간에 한 번의 GitHub 업데이트 확인입니다(`ENGRAM_NO_UPDATE_CHECK=1`로 끔).

### Q. 클라우드 없이 쓸 수 있나요?

네. 로컬 SQLite가 정본이고 Cloud는 완전히 선택입니다. 기기·팀 간 공유는 git sync 청크나 `export`/`import` JSON만으로도 가능합니다.

### Q. 검색은 시맨틱(임베딩)인가요?

아니요. **SQLite FTS5 어휘 검색**입니다. v3.9.0부터 기본 모드가 "앞 절반은 쿼리의 모든 단어를 포함한 메모리, 나머지는 관련도 순"으로 바뀌어 단어가 일부만 겹쳐도 찾지만, **겹치는 단어가 하나도 없으면 찾지 못합니다.** 임베딩·시맨틱 검색은 옵트인 제안(#2670) 단계입니다.

### Q. 한국어 메모리도 검색되나요?

실측에서 한국어 4자("검색 설정"), 2자("검색"), 3자("토큰화") 질의가 모두 저장해 둔 한국어 관측을 찾았습니다. trigram(3글자 이상)과 LIKE 폴백(짧은 말, 최신순) 조합으로 동작하지만, 한국어 전용 형태소 분석기나 임베딩이 있는 것은 아닙니다. 질의는 **메모리가 저장된 언어로 2~3개 키워드**를 쓰는 게 가장 잘 맞습니다.

### Q. MCP 툴이 27개인데 다 켜야 하나요?

아니요. `engram setup`은 기본으로 **`agent` 프로필(23개)** 을 등록합니다. `--tools=admin`(6개)은 삭제·병합·통계 같은 관리용, `--tools=core`(6개)는 일상 연산만 남긴 최소 세트입니다. 프로필은 편의를 위한 묶음이지 권한 경계가 아닙니다.

### Q. `<private>` 태그는 얼마나 안전한가요?

본문에 `<private>...</private>`로 감싼 부분은 플러그인과 저장소(Go) 두 단계에서 지워지고 `[REDACTED]`로 저장됩니다(실측 확인). 다만 태그를 안 쓴 비밀은 그대로 저장되고, 제목은 제거 대상이 아니며, git sync 청크·export 파일에는 남은 내용이 그대로 담깁니다. `engram sync`시 비밀 차단 기능은 아직 없습니다(#2665).

### Q. 팀에서 같이 쓸 수 있나요?

네. ① `engram sync`로 만든 `.engram/chunks/`를 비공개 git 저장소에 커밋해 공유하거나 ② 자체 호스팅 Engram Cloud로 프로젝트 단위 복제·대시보드를 씁니다. 로컬 HTTP API는 인증되지 않은 단일 사용자 모델이라 팀 서버로 열면 안 됩니다.

### Q. Windows에서 쓰기 어렵나요?

핵심 기능(CLI·MCP·TUI·HTTP·Git Sync)은 네이티브로 동작하고 WSL이 필요 없습니다. 다만 사전 빌드 바이너리가 **서명되지 않아** 백신 가짜 양성·Smart App Control 차단 사례가 문서에 적혀 있습니다. 막히면 보안 정책을 끄지 말고 관리자와 상의하거나 `go install`(Go 1.26.12)로 직접 빌드하세요.

### Q. 아쉬운 점이나 한계는요?

- 검색이 어휘 기반이라 단어가 겹치지 않으면 못 찾고, v3.9.0에서 검색 시간이 약 2배가 됐습니다.
- 로컬 HTTP에 인증이 없고(`ENGRAM_HTTP_TOKEN`도 일부 경로만), 멀티테넌트 격리가 없습니다.
- Windows 바이너리 미서명, 최신 안정 버전만 보안 지원.
- 기여가 상위 2계정(89.1%)에 집중, 10개월에 139개 릴리스로 변화가 빠름.
- 문서가 방대하고, DOCS.md 요약과 실제 스키마(32테이블)가 다소 어긋납니다(문서가 "마이그레이션이 정본"이라고 밝힘).
- 열린 이슈 82·PR 34. Cloud autosync 세션 재개 버그(#2669), `setup gemini-cli`의 `system.md` 덮어쓰기(#2649) 같은 거친 모서리가 남아 있습니다.

### Q. 이 블로그의 다른 글과 어떻게 다른가요?

[AnythingLLM](/anything-llm-local-ai-rag-agent/)·[Synthadoc](/synthadoc-self-hosted-llm-wiki/)은 **문서 RAG**, [ECC](/affaan-m-ecc-agent-harness-system/)·[deer-flow](/bytedance-deer-flow-superagent-harness/)는 **하네스의 한 부품으로 메모리**를 다룹니다. Engram은 **에이전트가 작업하며 배운 경험을 세션 너머로 잇는 독립 메모리 레이어**이고, [Go 실전 #5](/go-database-sql-sqlite-todo-api-05/)와는 같은 `modernc.org/sqlite`를 실제 제품에서 어떻게 쓰는지 비교해 읽을 수 있습니다.

## 원문 및 관련 링크

- GitHub 저장소: [Gentleman-Programming/engram](https://github.com/Gentleman-Programming/engram) · [Releases](https://github.com/Gentleman-Programming/engram/releases) · [v3.9.0 릴리스 노트](https://github.com/Gentleman-Programming/engram/releases/tag/v3.9.0) · [공식 사이트](https://gentlemanprogramming.com/engram/) · [문서 사이트](https://engram.gentlemanprogramming.com/)
- 저장소 문서: [README](https://github.com/Gentleman-Programming/engram/blob/main/README.md) · [DOCS.md](https://github.com/Gentleman-Programming/engram/blob/main/DOCS.md) · [docs/ARCHITECTURE.md](https://github.com/Gentleman-Programming/engram/blob/main/docs/ARCHITECTURE.md) · [docs/INSTALLATION.md](https://github.com/Gentleman-Programming/engram/blob/main/docs/INSTALLATION.md) · [docs/AGENT-SETUP.md](https://github.com/Gentleman-Programming/engram/blob/main/docs/AGENT-SETUP.md) · [docs/COMPARISON.md](https://github.com/Gentleman-Programming/engram/blob/main/docs/COMPARISON.md) · [docs/privacy.md](https://github.com/Gentleman-Programming/engram/blob/main/docs/privacy.md) · [docs/RELEASE-POLICY.md](https://github.com/Gentleman-Programming/engram/blob/main/docs/RELEASE-POLICY.md) · [docs/TEAM-USAGE.md](https://github.com/Gentleman-Programming/engram/blob/main/docs/TEAM-USAGE.md) · [SECURITY.md](https://github.com/Gentleman-Programming/engram/blob/main/SECURITY.md) · [CONTRIBUTING.md](https://github.com/Gentleman-Programming/engram/blob/main/CONTRIBUTING.md) · [TRADEMARKS.md](https://github.com/Gentleman-Programming/engram/blob/main/TRADEMARKS.md) · [LICENSE](https://github.com/Gentleman-Programming/engram/blob/main/LICENSE) · [go.mod](https://github.com/Gentleman-Programming/engram/blob/main/go.mod)
- 이슈(본문에 인용): [#2673](https://github.com/Gentleman-Programming/engram/issues/2673) · [#2672](https://github.com/Gentleman-Programming/engram/issues/2672) · [#2671](https://github.com/Gentleman-Programming/engram/issues/2671) · [#2670](https://github.com/Gentleman-Programming/engram/issues/2670) · [#2669](https://github.com/Gentleman-Programming/engram/issues/2669) · [#2666](https://github.com/Gentleman-Programming/engram/issues/2666) · [#2665](https://github.com/Gentleman-Programming/engram/issues/2665) · [#2664](https://github.com/Gentleman-Programming/engram/issues/2664) · [#2649](https://github.com/Gentleman-Programming/engram/issues/2649) · [#2524](https://github.com/Gentleman-Programming/engram/issues/2524) · [#2520](https://github.com/Gentleman-Programming/engram/issues/2520) · [#2618](https://github.com/Gentleman-Programming/engram/issues/2618) · [#1703](https://github.com/Gentleman-Programming/engram/issues/1703)(Windows Smart App Control) · [#233](https://github.com/Gentleman-Programming/engram/issues/233)(v3.9.0 검색 개선) · [#2629](https://github.com/Gentleman-Programming/engram/pull/2629) · [#2634](https://github.com/Gentleman-Programming/engram/pull/2634)
- 관련 글: [오픈소스 추천 카테고리](/category/github-picks/) · [Go 실전 #5 — database/sql + SQLite Todo API](/go-database-sql-sqlite-todo-api-05/) · [Rust 실전 #5 — sqlx + SQLite](/rust-sqlx-sqlite-todo-cli-05/) · [AnythingLLM — 내 문서 RAG 에이전트](/anything-llm-local-ai-rag-agent/) · [Synthadoc — 셀프호스팅 LLM 위키](/synthadoc-self-hosted-llm-wiki/) · [affaan-m/ECC — 에이전트 하네스 시스템](/affaan-m-ecc-agent-harness-system/) · [bytedance/deer-flow — SuperAgent 하네스](/bytedance-deer-flow-superagent-harness/) · [garrytan/gstack — 에이전트 스킬 세트](/garrytan-gstack-agent-shipping-kit/) · [yetone/alma — herdr GUI 하네스](/alma-ai-agent-harness-herdr-gui/) · [NVIDIA/SkillSpector — 스킬 보안 스캐너](/nvidia-skillspector-agent-skill-scanner/)

> 기준: 저장소 메타데이터(별 8,769 · 포크 864 · 구독자 36 · `open_issues_count` 116 = 열린 이슈 82 + 열린 PR 34 · 이슈 누적 1,372 · PR 누적 1,292(병합 1,015) · 기여자 66개 계정 · 생성 2026-02-16 22:38 KST · `pushed_at` 2026-12-30 06:16 KST · 기본 브랜치 `main` · `main` 커밋 1,476 · 브랜치 170 · 최신 `main` 커밋 `0308b9c` 2026-12-27 01:21 KST · 릴리스 139 · 최신 `v3.9.0` 2026-12-23 07:16 KST · 저장소 크기 40,393 KB · 파일 1,242 · Go 86.97% 외 · MIT · 2026년 12월 `main` 커밋 48 · 조회 2026-12-31 12:48 KST GitHub API 기준). 저장소 문서 README·DOCS.md·docs/ARCHITECTURE.md·docs/INSTALLATION.md·docs/AGENT-SETUP.md·docs/COMPARISON.md·docs/privacy.md·docs/RELEASE-POLICY.md·SECURITY.md·go.mod·LICENSE를 같은 날 확인했습니다. 실측은 이 작업 환경(Linux x86_64)에서 공식 릴리스 `engram_3.9.0_linux_amd64.tar.gz`(SHA-256 검증)를 내려받아 `ENGRAM_DATA_DIR` 임시 폴더로 CLI 저장·검색·프라이버시 태그 마스킹·한국어 검색·context·timeline·stats·export·doctor·sync·`test --quick`·HTTP `engram serve`·MCP stdio(`initialize`·`tools/list`·`mem_search`)를 실행한 결과입니다. TUI·Engram Cloud·실제 에이전트 setup·Go 소스 빌드·macOS/Windows 바이너리는 문서를 대조해 정리했습니다. 수치는 조회 시점 스냅샷이며 이후 달라질 수 있습니다.
