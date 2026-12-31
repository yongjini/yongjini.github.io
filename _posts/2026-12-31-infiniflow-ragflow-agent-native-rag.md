---
layout: post
title: "[오픈소스 추천] infiniflow/RAGFlow — RAG 엔진에서 '에이전트 네이티브 데이터베이스'로, Go로 다시 쓴 컨텍스트 인프라 (DeepDoc · 하이브리드 검색 · Knowledge Compilation · MCP · ★ 97,294 · Apache-2.0 · v1.1.0)"
description: "문서를 에이전트가 직접 묻는 컨텍스트 레이어로 키운 RAGFlow. Go 재작성 v1.0·v1.1.0, DeepDoc·하이브리드 검색·지식 컴파일·MCP, Docker 구성·리소스·보안 주의점까지 정리합니다."
date: 2026-12-31 13:04:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "RAGFlow", "RAG", "에이전트네이티브DB", "컨텍스트엔지니어링", "MCP"]
image:
  path: /images/ragflow-2026-12-31.png
  alt: "infiniflow/RAGFlow 대표 이미지 — 크림색 배경의 파스텔 톤 아이소메트릭 일러스트. 왼쪽의 문서 더미가 민트색 기계로 들어가 작은 큐브 조각으로 나오고, 큐브들이 흐르는 띠를 따라 오른쪽의 둥근 원통형 저장소로 모입니다. 저장소 옆에는 열쇠 구멍이 그려진 돋보기와 점 격자가 그려진 돋보기가 서 있고, 오른쪽의 작은 둥근 로봇이 저장소에서 점선으로 이어진 카드 세 장을 들고 있습니다(텍스트·로고 없음)"
permalink: /infiniflow-ragflow-agent-native-database/
---

RAG(검색 증강 생성)를 직접 붙여 본 팀이라면 한 번쯤 같은 벽에 부딪힙니다. PDF 안의 표와 스캔본을 조각내고 임베딩해서 벡터 DB에 넣는 것까지는 되는데, 그다음부터가 문제입니다. **어떤 조각을 얼마나 잘게 잘랐는지, 키워드 검색과 벡터 검색의 비중을 어떻게 섞을지, 리랭크는 무엇으로 할지, 그리고 그 조각들을 결국 누가 쓰는지**(사람 검색창인지, 에이전트의 도구 호출인지)를 전부 직접 설계해야 합니다.

[infiniflow/ragflow](https://github.com/infiniflow/ragflow)(RAGFlow)는 2023년 12월 공개된 뒤 별이 **9만 7천 개**를 넘긴 대표적인 오픈소스 RAG 프로젝트입니다. 그런데 지금 저장소 한 줄 설명은 예전의 "RAG 엔진"이 아닙니다. 원문 그대로 **"RAGFlow is an agent-native database: a Retrieval-Augmented Generation (RAG) engine that grew into context infrastructure."** — RAG 엔진이 **컨텍스트 인프라**로 자라났다고 스스로 소개합니다.

이 글에서는 GitHub API·저장소 문서(README·docs·docker)·Docker Hub 메타데이터와 **v1.1.0 릴리스의 CLI 바이너리(리눅스 x86_64)를 직접 실행한 결과**를 대조하고, 열린 이슈와 공개 보안 권고까지 함께 정리합니다. 무엇이 바뀌었는지, 어떻게 띄우는지, 지금 무엇이 안 되는지, 그리고 이 블로그에서 먼저 다룬 [AnythingLLM](/anything-llm-local-ai-rag-agent/)·[Synthadoc](/synthadoc-self-hosted-llm-wiki/)과 무엇이 다른지를 한 번에 비교합니다.

> **이미지 안내**: 맨 위 대표 이미지는 이 글을 위해 새로 만든 AI 개념 일러스트(1344×756, 텍스트·로고 없음)입니다. 저장소는 시스템 구성도(`structure.jpg`)와 데모 GIF를 제공하지만, 시리즈 톤을 맞추려고 파스텔 아이소메트릭 일러스트를 새로 만들었습니다.

> **검증 범위 안내**: 이 작업 환경에는 Docker와 Go가 없어 **Compose 스택을 직접 띄워 보지는 못했습니다.** 그 대신 GitHub API 실측, Docker Hub 이미지 메타데이터, 저장소 문서 대조, 그리고 **v1.1.0 리눅스용 `ragflow-cli` 바이너리 실행(체크섬 검증)** 으로 확인할 수 있는 것만 사실로 적었고, 문서 기준인 부분은 그렇게 표시했습니다.

## 3줄 핵심 요약

- **RAG 엔진이 "에이전트가 직접 묻는 컨텍스트 계층"으로**: ★ **97,294** · 포크 **11,922** · `open_issues_count` **674**(열린 이슈 **276** + 열린 PR **398**) · 라이선스 **Apache-2.0** · 최신 **`v1.1.0`**(2026-12-07 20:54 KST) · 주 언어 **Go 72.37%**(TypeScript 22.08%) · `main` 커밋 **12,346** · 기여자 **452개 계정** · 릴리스 **61**. 2026-11-06 **v1.0.0**에서 전체를 **Go로 다시 썼고**, 릴리스 노트는 도커 이미지 약 **10배 축소**·시작 약 **10배 빠름**·동시성 약 **100배**를 내세웁니다. Docker Hub에서 확인한 amd64 이미지 크기는 `v0.27.3` 3.62 GB → `v1.0.0` 360.6 MB로 **9.2분의 1**이 됐고 `v1.1.0`은 393.3 MB입니다.
- **문서 파싱부터 에이전트·MCP까지 한 제품에**: 레이아웃 분석·OCR·표 구조 인식 **DeepDoc**(ONNX Runtime 인프로세스, 오픈소스 1.0은 **CPU 전용**), 템플릿 청킹과 청킹 시각화, 키워드+벡터 **하이브리드 검색**(키워드 가중치·유사도 임계값·리랭크 후보·리랭크 모델), LLM으로 위키·그래프·트리 등을 만드는 **Knowledge Compilation**, **Agentic Chat**과 에이전트 워크플로, 대화 기억(**Memory**), **MCP 서버(툴 3개)**·MCP 클라이언트, 채팅 채널 7종, 데이터 소스 41종을 묶었습니다.
- **무겁지만 강력하고, 경계를 알고 써야 한다**: 권장 시작 사양 **4 CPU·16 GB RAM·50 GB 디스크**, 기본 스택은 **컨테이너 6개**(Go 프로세스 1개 + Elasticsearch·MySQL·MinIO·Kvrocks·NATS), **Linux x86-64/ARM64만**(Go 백엔드는 macOS 미지원), 관리자 포트 **9381** 기본 비밀번호 `admin`, 커넥터 자격 증명은 `RAGFLOW_CONNECTOR_KEY`를 안 넣으면 **평문 저장**, 공개 보안 권고 **8건**(치명적 5건, SSTI·Zip Slip RCE 포함), 열린 이슈 **276**(2026년 12월 생성분만 102건)입니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [infiniflow/ragflow](https://github.com/infiniflow/ragflow) · 기본 브랜치 `main` · **2023-12-12 15:13 KST** 공개 · 저장소 크기 **221,815 KB**(약 216.6 MB) · GitHub 주제 **16개** · Discussions 있음(위키·GitHub Pages 없음) · 홈페이지 [ragflow.io](https://ragflow.io) · 클라우드 [cloud.ragflow.io](https://cloud.ragflow.io) |
| 별 · 포크 · 이슈 | ★ **97,294** · 포크 **11,922** · 구독자 **365** · `open_issues_count` **674** = **열린 이슈 276 + 열린 PR 398** · 이슈 누적 **8,435** · PR 누적 **15,215**(병합 12,472) · 기여자 REST API **452개 계정**(익명 포함 1,148) — 2026-12-31 13:02 KST GitHub API 조회 |
| 릴리스 · 커밋 | 릴리스 **61개** · 태그 **414개** · 브랜치 **6개** · `main` 커밋 **12,346개** · 최신 커밋 **`8505598`**(2026-12-31 12:51 KST, PR #24435 "fix(admin): bound heartbeat report registry and block public edge exposure") · `pushed_at` 2026-12-31 12:51 KST · 월별 `main` 커밋 **2026-10 835 · 11월 742 · 12월 943** |
| 최신 버전 | **`v1.1.0`**(2026-12-07 20:54 KST) ← `v1.0.0`(2026-11-06 21:31 KST) ← `v1.0.0-rc3`(2026-10-30) ← `v0.27.3`(2026-10-23) ← `v1.0.0-rc2` · 첫 1.0 RC `v1.0.0-rc1`(2026-09-29 14:52 KST) |
| 언어 · 라이선스 | **Go 72.37%**(48,602,958 B) · **TypeScript 22.08%**(14,830,977 B) · C++ 2.48% · Python 2.00% · Shell 0.39% · C 0.25% · Rust 0.09% · Less 0.09% · TLA 0.06% · JavaScript 0.05% 외(전체 약 64.0 MB) · **Apache-2.0**(`LICENSE`, 201줄) |
| 실행 형태 | **Docker Compose**(Go 이미지 + Elasticsearch·MySQL·MinIO·Kvrocks·NATS) · 소스 빌드(Go 1.27.4) · `ragflow-cli` 바이너리(6개 플랫폼) · Python SDK(`sdk/python`) · HTTP API · MCP 엔드포인트 · Tauri 데스크톱 빌드(`desktop/`, 소스 빌드 문서만) |
| 포트 | 웹 `80`/`443`(nginx) · API **`9380`** · Admin **`9381`** · MCP 선택 리스너 `9382`(기본 꺼짐, compose 주석 처리) |
| 요구 사양 | **권장 시작 구성 4 CPU(x86-64 또는 ARM64)·16 GB RAM·50 GB 여유 디스크** · Docker ≥ 24.0.0, Docker Compose ≥ v2.26.1 + BuildKit · Go 백엔드는 **Linux x86-64/ARM64**, macOS 미지원 · Elasticsearch 사용 시 호스트 `vm.max_map_count` ≥ 262144 |
| 도커 이미지 | [infiniflow/ragflow](https://hub.docker.com/r/infiniflow/ragflow) `v1.1.0` amd64 **393.3 MB**·arm64 **379.8 MB**(Docker Hub 표시 크기, 2026-12-07 게시) · 저장소 누적 pull **4,279,642** |
| 공식 문서 | [문서](https://ragflow.io/docs/dev/) · [릴리스 노트](https://ragflow.io/docs/dev/release_notes) · [로드맵 이슈 #12241](https://github.com/infiniflow/ragflow/issues/12241) · [Discord](https://discord.gg/NjYzJD3GM3) · [X @infiniflowai](https://x.com/infiniflowai) |

> **숫자 이야기**: `open_issues_count` **674**는 열린 이슈 674개가 아니라 **열린 이슈 276 + 열린 PR 398**의 합입니다(GitHub은 PR도 이슈로 셉니다). 포크/별 비율은 **12.3%**(11,922 / 97,294)입니다.
>
> **하루 만에도 움직인다**: 이 글을 쓰기 시작한 12:32 KST의 초기 조회값은 ★ 97,281 · 포크 11,921 · `open_issues_count` 678이었고, 30분 뒤인 13:02 KST에는 ★ **97,294** · 포크 **11,922** · `open_issues_count` **674**(열린 이슈 276 + 열린 PR 398)였습니다. 별이 30분에 13개 늘었고, 열린 PR은 줄었습니다.
>
> **커밋이 몰려 있다 — 12월 `main` 커밋 943개**: 2026년 10월 835개, 11월 742개, 12월 **943개**입니다. 하루 평균 30개꼴입니다. 최신 커밋 `8505598`은 2026-12-31 12:51 KST에 올라왔습니다.
>
> **기여자 452개 계정, 상위 10명이 55.2%**: REST API 기여자 목록의 기여 합은 11,580(병합 커밋 등은 빠져 `main` 커밋 12,346보다 적습니다). 상위는 `cike8899` **1,583**, `KevinHuSh` **1,047**, `JinHai-CN` **759**, `chanx88` **564**, `wangq8` **517**, `xugangqiang` 436, `buua436` 427, `writinwaters` 404, `6ba3i` 347, `Lynn-Inf` 304입니다. 상위 10명이 **55.16%**, 상위 20명이 **73.73%**, 3커밋 이하 계정이 **216개(47.8%)** 입니다. 특정 개발자 두세 명에게 쏠린 소규모 프로젝트보다는 **참여 폭이 넓은 프로젝트**입니다.
>
> **도커 이미지 크기 실측 비교(Docker Hub API)**: `v0.20.5`(2025-09-10) **7.59 GB** → `v0.27.3`(2026-10-23) **3.62 GB** → `v1.0.0`(2026-11-06) **360.6 MB** → `v1.1.0` **393.3 MB**. Go 재작성 전후 사이에 **약 9.2배** 차이가 납니다. `v1.1.0`은 arm64 이미지(379.8 MB)도 함께 게시돼 있습니다.

## 프로젝트 소개: "RAG 엔진"에서 "에이전트 네이티브 데이터베이스"로

### 이름과 출발점 — 2023년 12월의 RAG 엔진

RAGFlow는 인피니플로우(InfiniFlow)가 2023년 12월 12일 공개한 오픈소스 RAG 엔진입니다. README의 소개 문단은 아직 이렇게 시작합니다. **"RAGFlow is a leading open-source Retrieval-Augmented Generation (RAG) engine that fuses cutting-edge RAG with Agent capabilities to create a superior context layer for LLMs."** — 최신 RAG와 에이전트 기능을 합쳐 LLM을 위한 **컨텍스트 계층**을 만든다는 설명입니다.

그런데 저장소의 한 줄 설명(About)은 최근에 이렇게 바뀌었습니다. **"RAGFlow is an agent-native database: a Retrieval-Augmented Generation (RAG) engine that grew into context infrastructure."** 저장소 GitHub 주제 16개에도 `agent-native-database`, `context-engine`, `context-engineering`, `context-management`, `harness-engineering`, `knowledge-compilation`, `retrieval-harness`, `search-harness`처럼 **에이전트 하네스·컨텍스트** 쪽 단어가 주르륵 붙어 있습니다.

### "에이전트 네이티브 데이터베이스"가 뭐라고 말하나

저장소 `docs/basics/agent_native_database.md`가 그 개념을 직접 풉니다. 핵심은 **역할 분담**입니다.

- **모델 계층**: 추론하고 답하는 LLM
- **하네스 계층**: 무엇을 검색하고 무엇을 읽을지, 언제 멈출지 정하는 에이전트 루프(RAGFlow의 레퍼런스 하네스, LangGraph 같은 외부 프레임워크, 직접 짠 루프 모두 가능)
- **컨텍스트 계층**: 에이전트 네이티브 데이터베이스. **"the harness orchestrates, the database supplies"** — 하네스가 오케스트레이션하고, 데이터베이스가 공급합니다.

문서는 일반적인 RAG 엔진·벡터 DB와의 차이를 표로 정리합니다. RAG 엔진의 주 소비자는 **사람**, 내놓는 것은 **순위 매긴 문단**, 가치는 **Recall@k**입니다. 에이전트 네이티브 DB의 주 소비자는 **에이전트 하네스**, 내놓는 것은 **가장 작은 충분 문맥**, 가치는 **토큰 비용·출처(provenance)·거버넌스**입니다. 그러면서 **일부러 하지 않는 것**도 못 박습니다. 검색·grep을 대체하지 않고, 벡터 인덱스를 기본으로 두지 않으며(문서 표현 그대로 "하네스 안에서는 dense leg가 루프가 이미 가진 신호를 더해 주지 못했고, 우리 실행에서는 정확도를 낮췄다"), 관계형 DB가 아닙니다.

문서가 내놓는 수치도 인상적입니다. **"claim–evidence 쌍을 잎으로 둔 내비게이션 트리"가 근거가 충분할 때는 질의 토큰 총량을 91% 줄이고, 부족할 때는 1.9% 늘린다** — 평균 38% 감소이고, 이 비대칭의 손익분기점은 2%인데 FRAMES 벤치마크에서 측정한 충분률은 43% 근처라는 것입니다. 같은 문서는 **BM25·grep·MiniMax M3만으로 BrowseComp-Plus의 85%**, 다중 홉 **FRAMES 91%** 를 달성했다고 적습니다(문서 저자의 주장이며, 이 글에서 재현하지는 않았습니다).

> 다만 제품 화면 안에는 여전히 Elasticsearch 기반의 익숙한 **하이브리드 검색**(키워드 가중치, 유사도 임계값, 리랭크 후보·리랭크 모델)이 기본으로 남아 있습니다. "에이전트 네이티브 DB"는 기존 RAG를 버린 것이 아니라, 그 위에 **컴파일된 지식 산출물과 하네스용 도구(MCP)** 를 얹은 모습에 가깝습니다.

### 2026년, Go로 다시 쓴 v1.0과 v1.1.0

릴리스 노트 기준으로 최근 1년의 큰 줄기는 이렇습니다.

- **2026-08-19**: Knowledge Compilation 도입(Wiki·Graph·Tree·PageIndex·Mind Map·Timeline·Skills를 문서·데이터셋 수준에서 생성), Agentic RAG와 사고 모드(Low·Medium·High·Ultra) 도입
- **2026-09-10**: 사이트맵을 통한 웹 콘텐츠 수집
- **2026-09-29**: `v1.0.0-rc1` — Go 구현으로 전환한 첫 RC
- **2026-11-06**: **`v1.0.0` 정식 릴리스.** 릴리스 노트 원문은 이렇게 적습니다. **"Built on a complete rewrite in Go"** — Docker 이미지 **약 10배 작아짐**, 시작 **약 10배 빠름**, 동시성 **약 100배** 향상. 메시지 큐를 Redis에서 **NATS**로, 캐시·체크포인트를 **Kvrocks**로 옮겼고, arm64 이미지를 추가했고, CLI를 Go로 다시 짰습니다. 새로운 **Agentic Chat**이 이전의 Low/Medium/High/Ultra 사고 단계를 대체했고, 에이전트 도구 호출 루프에 **Jev 결정 모델**(근거가 충분한지 판단)이 들어갔습니다. 벤치마크로 **FRAMES 91%**(Agentic Chat + MiniMax M3)를 내세웁니다. 같은 노트는 **DeepDoc은 CPU 환경만 지원**하고, **폐기된 API 별칭은 더 이상 지원하지 않으며**, `v0.27.2` → `v1.0.0` 데이터 마이그레이션은 **되돌릴 수 없다**고 명시합니다.
- **2026-12-07**: **`v1.1.0`.** 하이라이트는 ① UI 리디자인 ② 모델 지원 추가(MiniMax M3.1-Flash, MiniMax M4, Unlimited-OCR-2, PaddleOCR-VL-1.8) ③ 모델 제공자 **12개**·웹 검색 제공자 **3개** 추가 ④ **단일 프로세스 독립 실행 모드** 추가(배포가 단순해지고 자원을 덜 쓴다고 설명). 릴리스 본문은 약 9.6만 자로 v1.0.0 이후 병합된 PR 목록이 빼곡합니다.
- **2026-12-30**: `nightly` 도커 이미지 갱신(403.8 MB)

## 주요 기능 지도 — 무엇을 할 수 있나

| 영역 | 기능 | 한 줄 설명 |
| :--- | :--- | :--- |
| 문서 이해 | **DeepDoc** | 레이아웃 분석(DLA)·OCR(텍스트 검출/인식)·표 구조 인식(TSR)을 ONNX Runtime으로 **프로세스 안에서** 수행. 오픈소스 1.0은 **CPU 추론만** 지원 |
| 파싱 | 템플릿 청킹 | 문서 종류별 청킹 템플릿, 청킹 결과 시각화와 사람의 수정. v1.0.0에서 내장 파서 **12종**을 파이프라인 파서와 통합. MinerU·PaddleOCR·Docling Serve·Unlimited-OCR-2 같은 외부 파서 연동 옵션 |
| 검색 | 하이브리드 검색 | 키워드(전문 검색) + 벡터 유사도 다중 회수와 융합 리랭크. 검색 설정에 **유사도 임계값**, **키워드 유사도 가중치**(0.7이면 전문 검색 0.7 + 벡터 0.3), **리랭크 후보 수**, **리랭크 모델**이 있음. AI 요약·연관 검색·질의 마인드맵도 선택 |
| 지식 구조화 | **Knowledge Compilation** | LLM으로 문서를 **그래프·트리·PageIndex·마인드맵·위키** 산출물로 컴파일. 파이프라인은 Parser → Chunker → Compiler → Indexer |
| 에이전트 | **Agentic Chat**·워크플로 | 질문을 쪼개고 여러 번 검색하며 근거를 검증하는 다단계 답변. 에이전트 캔버스(노드·도구·스킬), 대화의 프롬프트·토큰 사용량·실행 시간 저장 및 표시 |
| 기억 | **Memory** | 대화 원문(`raw`)과 추출된 **기억 사실**(`memory_facts`)을 저장하고, 별도 통합(consolidation) 패스가 **관측(observations)** 으로 합침. 용량 상한 최대 **5 MiB**, 초과 시 오래된 것부터 정리(FIFO) |
| 도구 연동 | **MCP 서버·클라이언트** | RAGFlow가 MCP 서버가 되어 `ragflow_retrieval`·`ragflow_list_datasets`·`ragflow_list_chats` **3개 툴**을 노출하고, 외부 MCP 서버의 툴을 RAGFlow 에이전트에 붙일 수도 있음 |
| 채널 | 채팅 채널 7종 | Discord·DingTalk·Feishu/Lark·QQ Bot·Telegram·WeCom·WhatsApp. 채팅 채널은 Chat/Agent에 연결해야 답을 보냄 |
| 수집 | 데이터 소스 41종 | Confluence·Notion·Google Drive·OneDrive·SharePoint·Box·Dropbox·WebDAV·SeaFile·Zotero·S3·GCS·R2·Azure Blob·MySQL·PostgreSQL·BigQuery·GitHub·GitLab·Bitbucket·Azure DevOps·Jira·Asana·Taskade·Gmail·Outlook·IMAP·Teams·Slack·Discord·Salesforce·Airtable·Zendesk·Moodle·REST API·RSS·Sitemap 등 |
| 인터페이스 | HTTP API · Python SDK · CLI · 웹 UI | UI 로케일 20종에 **한국어(`ko.ts`) 포함** |

### 하이브리드 검색 설정에서 실제로 만지는 것

`docs/guides/search/search_settings.md`가 정리한 검색 설정 항목은 실무에서 꽤 유용합니다.

- **유사도 임계값**: `20`이면 20%. 높이면 엄격해지고, 낮추면 무관한 결과가 늘어남
- **키워드 유사도 가중치(Keyword similarity weight)**: 하이브리드 검색에서 전문 검색의 몫. 제품명·식별자·정확한 용어가 중요하면 올리고, 의미 매칭이 중요하면 내림
- **리랭크 후보(Rerank candidates)**: 리랭크 단계에 들어가는 후보 조각 수(예: 100)
- **리랭크 모델**: 켜면 추가 모델 호출과 지연이 생김. 속도보다 정확도가 우선일 때 켬
- 그리고 생성용 **모델**(AI 요약·연관 검색·질의 마인드맵)과 temperature·top-p 같은 생성 파라미터

### Memory — "기억 사실"과 "관측"

RAGFlow의 Memory는 에이전트 대화에서 오래 남을 사실을 뽑아 두는 기능입니다. 설정 문서 기준으로 저장 형식은 `raw`(대화 원문)와 `memory_facts`(추출 파이프라인)이고, `memory_facts`의 각 행은 `fact_type`(`world`·`assistant`), `fact_kind`(`event`·`conversation`), 발생 시각, `valid_at`(참이 된 시점)을 가집니다. 이 행들을 두 번째 패스인 **통합(consolidation)** 이 **관측**으로 합치고, 값이 바뀌면 이전 문장을 `meta.history`에 남깁니다. 메시지가 한 번이라도 들어간 메모리는 **임베딩 모델·기억 유형을 바꿀 수 없고**, 용량 상한은 최대 **5 MiB**, 공유 범위는 "나만" 또는 "팀"입니다.

## 시스템 아키텍처 — 컨테이너 6개와 Go 프로세스 하나

README의 구성도(`structure.jpg`)와 `docker/README.md`·`docker-compose.yml`·`docker/.env`를 대조하면 배포 모습은 이렇습니다.

```text
UI · SDK · HTTP API · CLI(ragflow-cli)
        │
   nginx (컨테이너 안, 80/443)
        │
   ragflow-cpu — Go 프로세스 하나 (bin/ragflow_server)
     ├─ Admin    :9381  ── 마이그레이션·최초 슈퍼유저 초기화·관리
     ├─ API      :9380  ── 검색·채팅·에이전트·POST /api/v1/mcp
     ├─ Ingestor        ── 파싱·청킹·임베딩 (DeepDoc 인프로세스)
     ├─ Syncer          ── 데이터 소스 동기화
     └─ Chatter         ── 채팅 채널
        │            │            │            │
   Elasticsearch    MySQL        MinIO      Kvrocks + NATS
   (전문+벡터 인덱스) (메타데이터) (객체 저장) (캐시)  (JetStream 큐)
```

| 컨테이너(기본값) | 이미지 | 역할 |
| :--- | :--- | :--- |
| `ragflow-cpu` | `infiniflow/ragflow:v1.1.0` | Go 서버 한 프로세스(Admin·API·Ingestor·Syncer·Chatter) + nginx. 시작 시 DB 마이그레이션과 슈퍼유저 초기화를 먼저 수행 |
| `es01` | `elasticsearch:8.19.4` | 기본 문서 엔진(`DOC_ENGINE=elasticsearch`). 전문 검색·벡터 검색·구문 검색·랭킹 |
| `mysql` | `mysql:8.0.40` | 메타데이터 DB(`DB_TYPE=mysql`) |
| `minio` | `pgsty/silo:RELEASE.2026-08-06T00-00-00Z` | S3 호환 객체 저장소(업로드 파일) |
| `kvrocks` | `apache/kvrocks:2.16.0` | Redis 프로토콜 호환 캐시. v1.0.0에서 Redis를 대체 |
| `nats` | `nats:2.14.2` | JetStream 메시지 큐. v1.0.0에서 Redis 큐를 대체 |
| `clickhouse`(선택) | `clickhouse/clickhouse-server:26.5.5.8` | 프로필 `clickhouse` — 기본 `COMPOSE_PROFILES`에는 없음(아래 참고) |
| `tei-cpu`·`tei-gpu`(선택) | `infiniflow/text-embeddings-inference` | 로컬 임베딩 서비스(기본 모델 `Qwen/Qwen3-Embedding-0.6B`). GPU/CPU 메모리 추가 필요 |
| `jaeger`(선택) | `jaegertracing/jaeger:2.19.0` | 트레이싱. 프로필 `jaeger` |

문서가 밝히는 중요한 성질이 몇 가지 있습니다.

- **OSS 이미지는 모든 서비스를 `bin/ragflow_server` 한 프로세스에서 돌립니다.** "마이그레이션 → Admin 시작·슈퍼유저 초기화 → API → Ingestor·Syncer·Chatter 병렬 실행" 순서이고, 서비스를 따로 고르는 플래그는 없습니다. 컨테이너를 멈추면 모든 서비스가 멈춥니다.
- **DeepDoc은 별도 서비스가 아니라 프로세스 안에서** ONNX Runtime으로 돕니다(정적 링크, `DEEPDOC_MODEL_DIR`로 모델 경로 지정, 모델 파일은 `det.ort`·`layout.ort`·`tsr.ort`·`rec.ort`·`ocr.res`). Docker 이미지에 모델 자산이 들어 있고 **임베딩 모델은 들어 있지 않습니다.**
- **문서 엔진 교체가 가능합니다**: `DOC_ENGINE`에 `elasticsearch`(기본)·`opensearch`(3.9)·`infinity`·`serenedb`·`oceanbase`·`seekdb`·`gaussdb`·`opengauss`·`vastbase`를 고를 수 있고, 메타데이터 DB(`DB_TYPE`)는 `mysql`(기본)·`postgres`·`gaussdb`·`oceanbase`·`vastbase`입니다. 엔진마다 지원 기능이 조금씩 다르다고 문서가 밝힙니다.
- **포크된 Infinity는 같은 회사(InfiniFlow)의 AI 네이티브 DB**이고, FAQ는 "왜 기본이 Elasticsearch냐"는 질문에 전문 검색·벡터 검색·구문 검색·고급 랭킹이 필요해서라고 답합니다.

### 관리자·MCP 포트

| 포트 | 무엇 | 기본 공개 |
| :--- | :--- | :--- |
| 80 / 443 | nginx 웹 UI(`SVR_WEB_HTTP_PORT`/`SVR_WEB_HTTPS_PORT`) | 공개(호스트에 게시) |
| 9380 | Go API(`SVR_HTTP_PORT`) — `POST /api/v1/mcp` 포함 | 게시 |
| **9381** | **Admin 서비스**(`ADMIN_SVR_HTTP_PORT`) | **게시 — 접근 제한 필요** |
| 9382 | 선택적 MCP 리스너(`RAGFLOW_MCP_PORT`) | 기본 꺼짐, compose에서는 주석 처리 |
| 1200·3306·9000/9001·6379·4222/8222 | ES·MySQL·MinIO·Kvrocks·NATS | compose가 호스트에 게시 |

## 리소스 요구사항 — "가볍게 띄워 보기" 전에 알아야 할 것

| 항목 | 권장·기본값 | 출처 |
| :--- | :--- | :--- |
| CPU·RAM·디스크 | **4 CPU(x86-64 또는 ARM64) · 16 GB RAM · 50 GB 여유 디스크**("권장 시작 구성", 실제는 문서 엔진·데이터·파싱량·동시성에 따라 다름, 로컬 모델·OceanBase는 추가) | README·quickstart |
| Docker | **≥ 24.0.0**, Docker Compose **≥ v2.26.1** + BuildKit | README |
| OS·아키텍처 | Linux x86-64·ARM64 도커 이미지(v1.1.0부터 두 아키텍처 게시). **macOS는 Go 백엔드가 임시 미지원** | docker/README·quickstart |
| 컨테이너 메모리 상한 | `MEM_LIMIT=8073741824`(**약 7.52 GiB**, 컨테이너별 상한이지 전체 예약량 아님) | docker/.env |
| Elasticsearch | `vm.max_map_count` **≥ 262144** (Infinity면 보통 불필요) | README |
| 소스 빌드 | **Go 1.27.4**(`go.mod`) · Clang 20 · LLD 20 · CMake ≥ 4.0 · PCRE2 개발 파일 · `uv run tools/scripts/download_dev_deps.py`로 네이티브 라이브러리(pdfium·pdf_oxide·office_oxide·onnxruntime)와 모델 자산 준비 | README·go.mod·build_desktop_app |
| 이미지 크기(실측) | `v1.1.0` amd64 **393.3 MB** / arm64 **379.8 MB** · `v1.0.0` 360.6 MB · `v0.27.3` 3.62 GB · `v0.20.5` 7.59 GB | Docker Hub API |

- **기본 구성은 컨테이너 6개**입니다: `COMPOSE_PROFILES=elasticsearch,cpu,metadata-mysql`이면 `ragflow-cpu`·`es01`·`mysql`·`minio`·`kvrocks`·`nats`가 뜹니다. `docker/README.md`는 "기본 Go 프로필이 Elasticsearch, MySQL, MinIO, Kvrocks, NATS, **ClickHouse**를 쓴다"고 적지만, `docker/.env`의 기본 `COMPOSE_PROFILES`에 `clickhouse`가 없고 `clickhouse` 서비스는 프로필 `clickhouse`로 묶여 있습니다. 그대로 띄우면 ClickHouse는 함께 뜨지 않고, 필요한 사람이 `COMPOSE_PROFILES`에 `clickhouse`를 더해야 합니다.
- 16 GB는 **하한이 아니라 권장 시작점**입니다. ES·MySQL·MinIO·Kvrocks·NATS에 각각 `MEM_LIMIT`이 걸리고, 여기에 Go 프로세스(DeepDoc CPU 추론 포함)와 OS가 더해집니다. 8 GB나 4 GB VM에서 "일단 떠 보자"는 발상은 권장하지 않습니다.
- 폐쇄망 반입을 생각한다면 이미지 6개(선택 기능 포함 최대 8~9개)와 DeepDoc 모델 자산, 임베딩·리랭크 모델(외부 API 또는 로컬 TEI), 그리고 Elasticsearch의 커널 설정까지 한 묶음으로 챙겨야 합니다.

## 어떻게 쓰는지 (Docker 설치부터 MCP 연결까지)

> 아래 명령은 저장소 README·`docker/README.md`·`docs/quickstart.mdx`·MCP 문서를 대조해 정리했습니다. **Docker 스택 실행은 이 환경에 Docker가 없어 검증하지 못했고, CLI 부분만 실제로 내려받아 실행했습니다.**

### 1) 도커로 띄우기 — 다섯 줄

```bash
# 1. (Elasticsearch를 쓰면) 호스트 커널 값부터
sudo sysctl -w vm.max_map_count=262144        # 재부팅 후에도 유지하려면 /etc/sysctl.conf에

# 2. 저장소 받고 릴리스 태그로 이동
git clone https://github.com/infiniflow/ragflow.git
cd ragflow/docker
git checkout v1.1.0

# 3. 첫 기동 전에 docker/.env의 ADMIN_DEFAULT_PASSWORD를 바꿔 둘 것 (기본값은 admin)

# 4. 실행
docker compose -f docker-compose.yml up -d

# 5. 준비 상태 확인 (HTTP 200이면 웹 UI 열기)
curl -f http://localhost/api/v1/system/healthz
docker logs --tail 50 ragflow-cpu
```

- 기본 설정이면 브라우저에서 `http://서버IP`(포트 80 생략)로 열고 로그인합니다. RAGFlow 컨테이너 자체에는 Compose healthcheck가 없어서, 의존 서비스가 `healthy`인지와 이 HTTP 엔드포인트로 확인합니다.
- 로그인 후 **Integrations > Models**에서 **LLM·임베딩·리랭크 모델**을 추가합니다(모델 이름·서비스 주소·API 키). 이 단계를 건너뛰면 파싱한 문서로 답할 수 없습니다.
- DB 마이그레이션과 최초 슈퍼유저 초기화는 컨테이너 entrypoint가 시작 시 자동으로 합니다.

### 2) 문서를 넣고 검색·답변을 붙이기

1. **데이터셋 생성 → 문서 업로드 → 파싱**: 파싱 방식(템플릿 청킹)을 고르고, 청킹 결과를 시각화해 사람이 고칩니다.
2. **검색 설정**: 데이터셋·메타데이터 필터, 유사도 임계값, 키워드 가중치, 리랭크 후보·리랭크 모델을 조정합니다(위 "하이브리드 검색 설정" 참고).
3. **채팅 어시스턴트 또는 에이전트**: 일반 Chat은 검색 결과를 근거로 답하고, 에이전트는 캔버스에서 노드·도구·스킬을 엮습니다. v1.0.0부터는 **Agentic Chat**(여러 번 검색하고 근거가 충분한지 판단)이 기본 경험이 됐습니다.
4. **Knowledge Compilation**을 쓰려면 **Studio > Compilation**에서 템플릿(Graph·Tree·PageIndex·Mindmap·Wiki)을 만들고, **Studio > Pipeline**에서 `Compiler` 노드를 붙인 파이프라인을 만들어 데이터셋 파싱 모드에서 고릅니다. 문서는 "처음에는 대표 문서 몇 개로 먼저 품질을 확인하라"고 권합니다.

### 3) 다른 에이전트에서 RAGFlow를 MCP로 부르기

Go API 서버가 **`POST /api/v1/mcp`**(9380 포트)에 MCP 엔드포인트를 내장하고 있습니다. 외부 MCP 클라이언트는 스트리머블 HTTP로 붙고, **요청마다 `Authorization` 헤더에 RAGFlow API 키**를 보냅니다(공유 링크 베타 토큰은 거부됩니다).

| 툴 | 하는 일 |
| :--- | :--- |
| `ragflow_retrieval` | 데이터셋에서 문단을 검색. `question` 필수, `dataset_ids` 또는 명시적 `search_all=true` 중 하나만. `compact` 기본 `true`(앞 500자), `max_chars` 512~100,000, `page_size` 1~100, `similarity_threshold` 0.2, `vector_similarity_weight` 0.3, `top_k` 1024, 호출당 **60초 서버 타임아웃** |
| `ragflow_list_datasets` | 접근 가능한 데이터셋 목록(ID·이름·설명) |
| `ragflow_list_chats` | 접근 가능한 채팅 어시스턴트 목록 |

- 별도 MCP 리스너(기본 `127.0.0.1:9382`, `RAGFLOW_MCP_ENABLED=false`로 꺼져 있음)를 켜면 `/mcp`(스트리머블 HTTP)와 레거시 SSE(`/sse`, `/messages/`)를 씁니다. 인증 모드는 요청마다 클라이언트 키로 인증하는 **`host` 모드**와, 접속한 모든 클라이언트가 **한 명의 사용자 신원을 공유**하는 `self-host` 모드(기본값, 시작 시 키 필수)가 있습니다.
- 저장소에는 **에이전트 스킬 플러그인**(`plugins/ragflow/`, `.agents/plugins/marketplace.json` 등록)도 들어 있어 RAGFlow 배포·MCP 검색 툴 사용·Python SDK 스크립팅을 스킬로 제공합니다. 플러그인의 `.mcp.json`은 `http://127.0.0.1:9380/api/v1/mcp`에 `RAGFLOW_API_KEY`로 붙습니다.
- 반대 방향도 됩니다: 외부 MCP 서버의 툴을 RAGFlow 에이전트에 연결(에이전트 = MCP 클라이언트)할 수 있습니다.

### 4) API 키·HTTP API·Python SDK·CLI

- **API 키**: 웹 UI에서 발급해 HTTP API와 MCP에 씁니다. 문서는 `docs/develop/acquire_ragflow_api_key.md`·`docs/references/http_api_reference.md`·`docs/references/python_api_reference.md`에 있습니다.
- **Python SDK**: `sdk/python`에 있습니다. (열린 이슈에 SDK 관련 버그 보고가 여럿 있습니다 — 아래 한계 참고)
- **CLI(`ragflow-cli`)**: v1.1.0 릴리스 자산으로 `linux/darwin/windows` × `amd64/arm64` **6종**(29.0~35.0 MB)과 `install.sh`·`install.ps1`·`SHA256SUMS`가 제공됩니다. 다운로드 수는 아직 windows-amd64 732회를 포함해 총 2,369회입니다.

#### 직접 실행해 본 `ragflow-cli` v1.1.0 (리눅스 x86_64, 2026-12-31 13:02 KST)

```bash
curl -sL -o ragflow-cli https://github.com/infiniflow/ragflow/releases/download/v1.1.0/ragflow-cli-v1.1.0-linux-amd64
curl -sL -o SHA256SUMS   https://github.com/infiniflow/ragflow/releases/download/v1.1.0/SHA256SUMS
sha256sum ragflow-cli
# ba90774238fa0752d27b7ab5661f9b9e8a704efbf1d0f4d9d58a19e74d6903cc  ragflow-cli  ← SHA256SUMS와 일치
chmod +x ragflow-cli && ./ragflow-cli --help
```

```text
RAGFlow CLI Client

Usage: ragflow-cli [options] [command]

Options:
  -h, --host string      RAGFlow service address (host:port, default "127.0.0.1:9380")
  -t, --token string     API token for authentication
  -u, --user string      Username for authentication
  -p, --password string  Password for authentication
  -f, --config string    Path to config file (YAML format)
  -o, --output string    Output format: table, plain, json
  -v, --verbose          ...
  --admin                Run in admin mode (prompt: RAGFlow(admin)>)

Commands:
  SQL commands (use quotes): "LIST USERS", "CREATE USER 'email' 'password'", ...
  Filesystem commands (no quotes): ls datasets, search "keyword", cat path, etc.
  Skill commands: install-skill <space> <path|url>, uninstall-skill, search skills -q <query>
```

실제로 해 본 결과입니다.

```text
$ ./ragflow-cli --version
RAGFlow CLI version  unknown

$ ./ragflow-cli ls                      # 서버 없이도 로컬 가상 파일시스템 요약은 출력
datasets directory /datasets 2026-12-31 13:02
skills directory /skills 2026-12-31 13:02
Total: 2

$ ./ragflow-cli ls /datasets            # 서버가 없으면 연결 오류 그대로
Command execution failed: Get "http://127.0.0.1:9380/api/v1/datasets": dial tcp 127.0.0.1:9380: connect: connection refused

$ ./ragflow-cli ls /skills
Command execution failed: failed to list hubs: Get "http://127.0.0.1:9380/api/v1/skills/spaces": dial tcp 127.0.0.1:9380: connect: connection refused
```

- 바이너리 크기는 **34,082,976 B(34.1 MB)**, SHA-256 체크섬이 공식 `SHA256SUMS`와 일치했습니다.
- 기본 대화형 모드에서는 `RAGFlow(user)>`/`RAGFlow(admin)>` 프롬프트에서 **SQL 비슷한 명령어(`LIST USERS` 등)와 파일시스템 명령(`ls datasets`, `search`, `cat`)**, 스킬 명령을 씁니다. 현재 디렉터리의 `rf.yml`을 자동으로 읽습니다.
- **실측에서 걸린 함정**: 도움말에 적힌 옵션 플래그(`--host`, `-f`, `-o`)를 **명령 앞에 두면** `Command execution failed: expected command, got -`, **명령 뒤에 두면** `unknown flag: --host`로 실패했습니다. 이 빌드의 단일 명령 모드에서는 옵션 플래그가 동작하지 않고 기본값(`127.0.0.1:9380`)이나 `rf.yml`에 의존해야 하는 것으로 보입니다. 또 비대화형 셸에서 인자 없이 파이프로 입력을 주면 `panic: runtime error: invalid memory address`가 났습니다. `--help`와 `--version`은 정상 동작했고, `--version`은 버전 문자열을 `unknown`으로 찍었습니다.
- 서버는 있는데 CLI가 버전을 모르면 이 세 가지를 먼저 보세요: `--help` 출력, `rf.yml`의 `host`, 그리고 **서버가 9380 포트를 외부에 열고 있는지**.

### 5) 소스에서 실행하기

```bash
# 필요: Go 1.27.4, Clang 20, LLD 20, CMake ≥ 4.0, PCRE2 개발 파일 (Go는 CGO로 네이티브 정적 라이브러리를 링크)
uv run tools/scripts/download_dev_deps.py      # pdfium·pdf_oxide·office_oxide·onnxruntime + DeepDoc 모델·토크나이저 자산
./build.sh --all                               # 바이너리 빌드

# 의존 서비스만 먼저
docker compose --env-file docker/.env -f docker/docker-compose-base.yml up -d --wait es01 mysql minio nats kvrocks

./bin/ragflow_server                           # OSS 서버: 마이그레이션 + 모든 서비스 한 프로세스
# Admin :9381, API :9380 이 기본. 개발용 프런트엔드는 cd web && npm install (Node.js 필요)
```

- 프런트엔드 개발이 아니라면 Node.js는 필요 없습니다. 도커 배포는 Go 컴파일러 자체가 필요 없습니다.
- `build.sh --desktop`은 외부 의존성(Kvrocks→ratis, NATS 인프로세스, MinIO→versitygw, Infinity 내장, MySQL→SQLite `metadata.db`)을 **프로세스 안에 넣은 데스크톱 바이너리**와 Tauri 패키지 입력을 만듭니다. 다만 문서에 빌드 방법만 있고 v1.1.0 릴리스 자산에는 데스크톱 설치 파일이 없습니다(미검증).

### 6) 업그레이드할 때 꼭 읽을 것

- `v0.27.2` → `v1.0.0` 데이터 마이그레이션은 **되돌릴 수 없습니다.** 업그레이드 전 **전체 백업**이 필수이고, 실패 시 백업으로 복구한 뒤 다시 시도해야 합니다.
- `v0.27.2` 이전 버전에서 오면 **중간 업그레이드 단계**를 먼저 밟아야 합니다(마이그레이션 가이드).
- v1.0.0에서 **폐기된 API 별칭이 제거**됐습니다. 클라이언트 코드가 옛 경로를 쓰고 있다면 깨질 수 있습니다.
- v1.1.0 릴리스 노트에 `v1.0.0.1 resource ID migration` 문서가 언급됩니다 — ID 형식이 바뀐 부분이 있으니 외부 스크립트가 ID를 저장하고 있다면 확인하세요.

## 지금의 한계 — 열린 이슈와 문서에서 읽는 것

2026-12-31 13:02 KST 기준 **열린 이슈 276개, 열린 PR 398개**입니다. 열린 이슈 276개 중 **102개가 2026년 12월에 만들어졌고**(37%), 11월 54개, 10월 28개입니다. 최근 이슈는 코드 리뷰 봇 같은 도구가 올린 듯 제목이 `[Bug]:`로 시작하는 상세한 보고가 많습니다.

| 이슈 | 올라온 날 | 요약 |
| :--- | :--- | :--- |
| [#24566](https://github.com/infiniflow/ragflow/issues/24566) | 12-30 | (버그) **어떤 테넌트 사용자든** `/api/v1/system/config/log`로 서버 전역 로그 레벨을 바꿀 수 있음 |
| [#24581](https://github.com/infiniflow/ragflow/issues/24581) | 12-31 | (요청) 커넥터 자격 증명 말고 **제공자 키·API 토큰·MCP 헤더·채널 설정**도 암호화할 것 |
| [#24576](https://github.com/infiniflow/ragflow/issues/24576) | 12-31 | (버그) 프로세스를 죽이는 작업을 JetStream이 더 이상 재전달하지 않으면 수집 작업이 **영원히 RUNNING** |
| [#24578](https://github.com/infiniflow/ragflow/issues/24578) | 12-31 | (버그) 커넥터 동기화 중 크래시가 **24시간 Redis 락**을 남겨 커넥터가 하루 동안 막힘 |
| [#24579](https://github.com/infiniflow/ragflow/issues/24579) | 12-31 | (버그) 비동기 청크 편집이 순서 없이 적용돼 **오래된 편집이 새 편집을 조용히 덮어씀** |
| [#24572](https://github.com/infiniflow/ragflow/issues/24572) | 12-31 | (버그) 위젯 임베드 스니펫이 RAGFlow가 80·443·9222 포트가 아니면 채팅 창 메시지를 무시 |
| [#24573](https://github.com/infiniflow/ragflow/issues/24573) | 12-31 | (버그) 인용 팝오버가 `sanitizeChunkText`를 건너뛰어 꺾쇠괄호 텍스트가 사라지고 청크 이미지를 불러옴 |
| [#24567](https://github.com/infiniflow/ragflow/issues/24567) | 12-30 | (버그) `docker/.env`가 안내하는 `DB_TYPE=gaussdb`·`postgres`를 서버가 시작 시 거부 |
| [#24467](https://github.com/infiniflow/ragflow/issues/24467) | 12-30 | (버그) `uv.lock`·데스크톱 `Cargo.lock`·빌드 이미지에 알려진 취약 패키지 |
| [#8568](https://github.com/infiniflow/ragflow/issues/8568) | 2025-06-30 | (질문·8댓글) 경로가 붙는 리버스 프록시(`/ragflow`) 접근 시 리소스 404 — **1년 반째 열린 오래된 제약** |

최근 닫힌 이슈도 비슷한 결입니다(12-31 닫힘: TeleOCR 통합 요청, HTML만 있는 EML 본문이 청크에 빠지는 버그, 워크북 스트림 이름이 `WORKBOOK`·`BOOK`인 `.xls` 파싱 실패). 이슈 회전이 빠르지만 **거친 모서리가 꾸준히 나오는 단계**입니다.

### 공개 보안 권고 8건 — RCE 계열이 포함된다

GitHub Security Advisories에 공개된 권고는 **8건**이고, 심각도는 **치명적(critical) 5건 + 높음(high) 3건**입니다.

| GHSA | CVE | 심각도 | 공개일 | 요약 (영향 범위) |
| :--- | :--- | :--- | :--- | :--- |
| [GHSA-c6q8-23rp-32cv](https://github.com/infiniflow/ragflow/security/advisories/GHSA-c6q8-23rp-32cv) | CVE-2026-119337 | 높음 | 2026-10-05 | OpenAI 호환 에이전트 완성 API가 비공개 캔버스 권한 부여를 우회 (0.25.2 ~ 0.27.2) |
| [GHSA-wpg4-h5g2-jxm6](https://github.com/infiniflow/ragflow/security/advisories/GHSA-wpg4-h5g2-jxm6) | CVE-2026-45312 | 치명적 | 2026-05-09 | Prompt Generator의 서버 사이드 템플릿 인젝션(SSTI) → **원격 코드 실행** (≤0.24.0) |
| [GHSA-vvwj-fvwh-4whx](https://github.com/infiniflow/ragflow/security/advisories/GHSA-vvwj-fvwh-4whx) | CVE-2026-28797 | 치명적 | 2026-04-01 | 에이전트 "Text Processing" 컴포넌트의 SSTI → **원격 코드 실행** (v0.24.0) |
| [GHSA-v7cf-w7gj-pgf4](https://github.com/infiniflow/ragflow/security/advisories/GHSA-v7cf-w7gj-pgf4) | CVE-2026-24770 | 치명적 | 2026-01-27 | MinerU 파서의 **Zip Slip 원격 코드 실행** (0.23.1) |
| [GHSA-8xw3-v6c2-j84j](https://github.com/infiniflow/ragflow/security/advisories/GHSA-8xw3-v6c2-j84j) | CVE-2025-68700 | 높음 | 2025-12-31 | 원격 코드 실행 취약점 (v0.22.0대) |
| [GHSA-9j5g-g4xm-57w7](https://github.com/infiniflow/ragflow/security/advisories/GHSA-9j5g-g4xm-57w7) | CVE-2025-69286 | 치명적 | 2025-12-31 | 예측 가능한 토큰 생성으로 **인증 우회** (0.20.5 미만) |
| [GHSA-3gqj-66qm-25jq](https://github.com/infiniflow/ragflow/security/advisories/GHSA-3gqj-66qm-25jq) | CVE-2025-27135 | 치명적 | 2025-02-25 | SQL 인젝션 (≤0.15.1) |
| [GHSA-wc5v-g79p-7hch](https://github.com/infiniflow/ragflow/security/advisories/GHSA-wc5v-g79p-7hch) | CVE-2025-25282 | 높음 | 2025-02-21 | 잠재적 IDOR (v0.13.0) |

- 8건 모두 **1.0(Go) 이전 버전대**를 영향 범위로 적고 있고, GitHub 권고 필드의 **수정 버전(`first_patched_version`)은 전 건이 비어 있습니다**(none). 즉 "어느 버전에서 고쳐졌다"를 권고만으로 확인할 수 없습니다. v1.0.0 릴리스 노트에는 "커뮤니티가 보고한 여러 치명적 버그를 고쳤다"고만 적혀 있습니다.
- v1.1.0 릴리스 노트의 변경 목록에는 보안 관련 수정도 보입니다: **"Remove wildcard CORS headers that exposed the login token to any origin"**(#22179), **커넥터 자격 증명 저장 시 암호화**(#20241), **DingTalk 세션 webhook 쿼리 자격 증명 노출 제거**(#22077). 반면 열린 이슈 #24581·#24467은 아직 정리되지 않은 부분(제공자 키·API 토큰 평문, 의존 패키지 취약점)을 지적합니다.
- 결론은 단순합니다. **인터넷에 그대로 노출하지 말고**, 리버스 프록시 뒤에 인증·TLS를 두고, 관리자 포트(9381)와 의존 서비스 포트를 막고, v1.1.0으로 올린 뒤 릴리스 노트를 추적하세요.

### 문서가 직접 밝히는 한계

- **DeepDoc은 CPU 추론만 지원**합니다(오픈소스 1.0 Go 백엔드). 레이아웃 분석·OCR·표 인식이 모두 CPU에서 돌아 파싱이 느릴 수 있고 GPU 가속을 원하면 외부 OCR·파서(MinerU, PaddleOCR, Docling Serve 등) 또는 유료/엔터프라이즈 쪽을 봐야 합니다.
- **macOS는 Go 백엔드가 임시 미지원**입니다. `docker-compose-macos.yml`은 Go 배포 진입점이 아니라고 명시돼 있습니다.
- **API 호환**: v1.0.0에서 폐기 API 별칭이 제거됐고, `v0.27.2` → `v1.0.0` 마이그레이션은 돌이킬 수 없습니다.
- **MCP `ragflow_retrieval`의 범위 규칙이 엄격해졌습니다**: 예전에는 질문만 보내도 됐지만 지금은 `dataset_ids`를 넘기거나 "모든 데이터셋"을 명시(`search_all=true`)해야 합니다. `page × page_size`는 리랭크 후보 창 512를 넘을 수 없습니다.
- **Memory는 한 번 메시지가 들어가면 임베딩 모델·기억 유형을 바꿀 수 없고**, 용량 상한이 5 MiB(FIFO 정리)입니다.
- **"에이전트 네이티브 DB"는 관계형 DB가 아니고** 검색·grep을 대체하지 않는다고 문서 스스로 밝힙니다. 컴파일 산출물의 품질은 붙인 LLM에 달려 있습니다.
- **문서와 코드가 조금씩 어긋납니다**: 영문 README의 Key Features는 아직 "Agentic Retrieval에서 Low·Medium·High·Ultra 사고 모드 선택"이라고 적지만 v1.0.0 릴리스 노트는 그 사고 단계들을 **Agentic Chat이 대체했다**고 합니다. 한국어 README(`README_ko.md`)에도 같은 옛 표현이 남아 있고, quickstart의 "x86-64 또는 ARM64"·이미지 아키텍처 같은 v1.1.0 내용은 영문에만 반영돼 있습니다. docker README의 "기본 프로필에 ClickHouse 포함"도 `.env` 실제 기본값과 다릅니다(위 리소스 절).
- **CLI v1.1.0 옵션 플래그**는 실측에서 단일 명령 모드로 동작하지 않았습니다(위 실측).
- **기여가 소수에 쏠리지는 않았지만**(상위 10명 55.2%) 한 달에 943커밋이 들어오는 속도라, 포크해서 고쳐 쓰거나 버전을 고정하지 않으면 동작이 달라질 수 있습니다.

## 기존 글과 비교 — RAGFlow vs AnythingLLM vs Synthadoc

이 블로그에서 먼저 다룬 두 "문서를 지식으로 바꾸는" 오픈소스와 나란히 놓으면 RAGFlow의 자리가 분명해집니다.

| 항목 | **infiniflow/RAGFlow** (이 글, 44편) | [Mintplex-Labs/anything-llm](/anything-llm-local-ai-rag-agent/) (3편) | [axoviq-ai/synthadoc](/synthadoc-self-hosted-llm-wiki/) (4편) |
| :--- | :--- | :--- | :--- |
| 한 줄 정의 | RAG 엔진에서 **에이전트 네이티브 데이터베이스(컨텍스트 계층)** 로 | 내 문서 + 로컬 LLM **올인원 RAG 앱** | 문서를 출처 줄까지 인용하는 **Markdown LLM 위키**로 컴파일 |
| 실행 형태 | **Docker Compose 다중 컨테이너**(Go 프로세스 1 + ES·MySQL·MinIO·Kvrocks·NATS) · 소스 빌드 · CLI | Docker(웹·멀티유저) · 데스크톱 앱(Mac·Win·Linux) · Android | pip · Docker 컨테이너 **1개** · 웹 UI·Obsidian 플러그인·CLI·MCP |
| 요구 사양 | **4 CPU·16 GB RAM·50 GB** 권장 · Linux x86-64/ARM64 · **macOS 미지원** | RAM 2 GB+·디스크 10 GB+ 권장 · amd64/arm64 | 컨테이너 하나(문서 기준 상세 사양은 글 참고) |
| 스택·라이선스 | **Go 72.4% + TypeScript 22.1%** · **Apache-2.0** | JavaScript(Node·React) · **MIT** | Python(엔진) + TypeScript(UI) · **AGPL-3.0** |
| 규모(각 글 조회 시점) | ★ **97,294** · v1.1.0 (12-31) | ★ 69,660 (12-27) · v1.21.0 | ★ 2,132 (12-27) · v1.6.0 |
| 문서 파싱 | **DeepDoc**(레이아웃·OCR·표 구조, ONNX 인프로세스, CPU 전용) + 내장 파서 12종 + MinerU·PaddleOCR·Docling 등 외부 파서 | 문서 파서 내장(드래그&드롭) | PDF·DOCX·PPTX·XLSX·Markdown·이미지·웹·YouTube·AI 세션 기록 |
| 저장·검색 | Elasticsearch(기본) 등 문서 엔진에서 **키워드+벡터 하이브리드** + 리랭크 모델 · MySQL 메타 · MinIO 객체 | 기본 **LanceDB** 벡터 DB(9종 선택) · 내장 임베더 | Markdown + YAML front matter 파일, SQLite 감사 로그(`audit.db`) |
| 지식 구조화 | **Knowledge Compilation**: 그래프·트리·PageIndex·마인드맵·위키 | (문서 인덱싱 중심) | `[[위키링크]]` 위키 페이지, 9종 유지보수 워크플로 |
| 에이전트·연동 | **Agentic Chat**·워크플로 캔버스 · **MCP 서버(3툴)·클라이언트** · 채팅 채널 7종 · 데이터 소스 41종 | 노코드 에이전트 빌더 · MCP 호환 · 스케줄 태스크 | AI 에이전트 12·스킬 10·MCP 도구 12 · 4단계 권한 |
| 기억 | **Memory**(대화 원문 + 기억 사실 → 관측) | 자동·사용자 관리 메모리 | (위키·노트 중심) |
| 특히 맞는 경우 | 사내 문서 **대규모 검색·에이전트 컨텍스트 공급**, 폐쇄망 온프레미스 | 노트북·PC에서 **빠르게 로컬 문서 Q&A** | **인용 추적되는 개인·팀 위키**를 파일로 갖고 싶을 때 |

> 표의 AnythingLLM·Synthadoc 수치는 각 글을 쓸 때 조회한 스냅샷이라 지금과 다를 수 있습니다. 비교의 핵심은 수치보다 **층위**입니다.

**고르는 기준을 한 줄로 줄이면** 이렇습니다.

- "내 문서에 대해 **사람이 묻고 답하는 검색 앱**"이 목표이고 가볍게 시작하고 싶다 → [AnythingLLM](/anything-llm-local-ai-rag-agent/).
- "문서를 **읽고 이어 붙인 위키**로 남기고 출처 줄까지 추적"하고 싶다 → [Synthadoc](/synthadoc-self-hosted-llm-wiki/).
- "**여러 데이터 소스(41종)를 계속 동기화**하고, 파싱·하이브리드 검색·리랭크·에이전트·**MCP**까지 한 시스템으로 운영"하고 사내 서버 자원이 있다 → **RAGFlow**.

### engram(#43)과 비교 — "기억"의 두 갈래

전날 다룬 [Gentleman-Programming/engram](/gentleman-programming-engram-ai-agent-memory/)도 "기억"을 내세우지만 결이 다릅니다. Engram은 **코딩 에이전트가 세션 중에 배운 경험**을 SQLite+FTS5에 짧은 관측으로 쌓는 단일 Go 바이너리이고, RAGFlow의 Memory는 **에이전트 대화에서 뽑은 기억 사실**을 임베딩해 검색하는 서버 기능입니다. 전자는 바이너리 하나·런타임 의존성 0을 무기로 하고, 후자는 문서 파싱·벡터 검색·다중 사용자 권한이 있는 플랫폼 안의 한 부품입니다. "에이전트가 작업하며 배운 것을 기억" → engram, "조직의 문서와 대화를 지식으로 공급" → RAGFlow로 나눠 보면 겹치지 않습니다.

## 어디에 쓰면 좋을까? (주요 활용처)

- **사내 문서 검색·QA를 자체 서버에서**: PDF 매뉴얼·스캔본·표가 많은 보고서를 DeepDoc으로 파싱하고, 키워드 가중치·임계값·리랭크 모델을 조정해 하이브리드 검색을 운영합니다. 청킹 시각화로 사람이 직접 고칠 수 있는 점이 실무에서 큽니다.
- **에이전트의 컨텍스트 공급 계층(MCP)**: 이미 Claude Code·Cursor·사내 에이전트가 있다면 RAGFlow를 `POST /api/v1/mcp`로 붙여 `ragflow_retrieval` 툴로 사내 지식의 **출처 붙은 문단**을 가져가게 합니다.
- **여러 저장소를 한곳에 동기화**: Confluence·Notion·Google Drive·SharePoint·Slack·GitHub·Jira·Gmail·RDS·BigQuery 등 41종의 데이터 소스를 데이터셋에 붙여 주기적으로 동기화합니다.
- **지식 컴파일로 위키·그래프 만들기**: 문서 집합을 LLM으로 위키 페이지·지식 그래프·트리·마인드맵으로 컴파일해 탐색형 검색의 보조 자료로 씁니다.
- **사내 메신저 봇**: Feishu/Lark·DingTalk·WeCom·Teams(데이터 소스)·Discord·Telegram·WhatsApp 채널을 Chat/Agent에 연결합니다.
- **온프레미스·폐쇄망 RAG**: 외부 API 없이도 로컬 LLM(Ollama 등)·로컬 임베딩(TEI 프로필)으로 전부 사내에서 돌릴 수 있습니다. 다만 의존 컨테이너 6개와 모델 자산을 함께 반입해야 합니다.
- **문서 파싱 파이프라인을 직접 설계**: Studio > Pipeline에서 Parser→Chunker→Compiler→Indexer를 노드로 엮어 업무별 파싱·청킹·컴파일 규칙을 버전 관리합니다.
- **안 맞는 경우**: 노트북에서 1인용으로 가볍게 돌리기(16 GB RAM 권장, macOS 미지원), GPU DeepDoc이 꼭 필요한 대량 OCR(오픈소스는 CPU 전용), 링크가 잘된 Markdown 위키가 결과물이어야 하는 경우, 인터넷에 아무 인증 없이 노출하는 용도.

## 보안 · 운영 시 꼭 챙길 주의사항

### 1. 관리자 포트 9381과 기본 비밀번호 `admin`

`docker/.env`에 `ADMIN_DEFAULT_PASSWORD=admin`이 들어 있고, Compose는 **Admin 포트 9381을 호스트에 그대로 게시**합니다. `docker/README.md`는 "다른 호스트에서 Admin 서비스에 닿을 수 있다면 **첫 기동 전에** `ADMIN_DEFAULT_PASSWORD`를 배포별 비밀로 바꾸라"고 경고합니다. 이 값은 **최초 슈퍼유저를 만들 때만** 쓰이고, 나중에 바꿔도 기존 계정 비밀번호는 바뀌지 않습니다. 9381을 방화벽·리버스 프록시로 막고 신뢰하는 관리자만 닿게 하세요.

### 2. 비밀번호를 전부 바꾸고 시작하라

`docker/.env` 첫머리에 대문짝만한 경고가 있습니다. **"SECURITY WARNING: DO NOT DEPLOY WITH DEFAULT PASSWORDS"** — 비로컬 배포라면 `ELASTIC_PASSWORD`·`MYSQL_PASSWORD`·`MINIO_PASSWORD` 등 모든 비밀번호를 강한 값으로 바꾸라고 합니다(`openssl rand -hex 32` 예시). 기본값으로 띄우면 ES·MySQL·MinIO·Kvrocks·NATS 포트가 호스트에 열려 있는 순간 그대로 뚫립니다.

### 3. 커넥터 자격 증명은 기본이 평문이다

`RAGFLOW_CONNECTOR_KEY`는 **기본으로 설정돼 있지 않고**, 설정하지 않으면 데이터 소스 커넥터의 자격 증명이 **평문으로 저장**됩니다. 값을 넣으면(표준 base64 32바이트, `openssl rand -base64 32`) 마이그레이션이 이미 저장된 자격 증명까지 암호화합니다. **이 키를 잃으면 저장된 자격 증명을 읽을 수 없어** 커넥터를 다시 입력·재생성해야 합니다. 열린 이슈 [#24581](https://github.com/infiniflow/ragflow/issues/24581)은 커넥터 자격 증명 외에 **제공자 키·API 토큰·MCP 헤더·채널 설정**까지 암호화하자고 요청하며, 지금은 그 범위가 암호화되지 않습니다.

### 4. 공개 보안 권고 이력 — 최신 버전으로, 격리해서

위에서 정리한 대로 SSTI → RCE, Zip Slip RCE, 인증 우회, SQL 인젝션 등 **치명적 5건**을 포함한 권고 8건이 2025~2026년에 공개됐습니다. 모두 1.0 이전 버전대가 영향 범위로 적혀 있고 수정 버전은 권고에 명시되지 않았습니다. 규칙은 단순합니다.

- v1.1.0(최신 안정)으로 올려 쓰고, 이전 버전은 쓰지 않습니다.
- 인터넷에 직접 노출하지 않고 인증·TLS(문서의 Let's Encrypt 예시) 뒤에 둡니다.
- 관리자·의존 서비스 포트(9381, 1200, 3306, 9000/9001, 6379, 4222/8222, 9900/8123)를 호스트에 불필요하게 게시하지 않습니다(`docker-compose.yml`의 ports 줄을 주석 처리).
- 의존 패키지 취약점 보고([#24467](https://github.com/infiniflow/ragflow/issues/24467))와 릴리스 노트의 보안 항목을 계속 확인합니다.

### 5. 멀티테넌트 권한 경계를 과신하지 말 것

테넌트·팀·리소스 공유 기능이 있지만, 열린 이슈 [#24566](https://github.com/infiniflow/ragflow/issues/24566)은 **어떤 테넌트 사용자든 서버 전역 로그 레벨을 바꿀 수 있다**고 보고합니다. 사내 여러 부서가 한 인스턴스를 공유한다면 데이터셋 공유 범위·사용자 역할을 최소 권한으로 두고, 신뢰하지 않는 사용자끼리는 별 인스턴스나 별 네트워크로 나누는 편이 안전합니다. 공유 링크(베타) 토큰은 `/api/v1/mcp`에서 거부된다는 점도 참고하세요.

### 6. MCP 리스너의 두 인증 모드

- 내장 `POST /api/v1/mcp`(9380): 요청마다 **RAGFlow API 키**를 `Authorization`에 담아 보냅니다. 이 포트가 외부에 열리면 API 키를 가진 누구나 데이터셋을 검색할 수 있습니다.
- 별도 리스너(9382): 기본이 **`self-host` 모드**라 **접속한 모든 클라이언트가 설정된 한 사용자의 신원**을 씁니다. 여러 사용자가 쓰는 환경에서는 `host` 모드를 써야 요청별 인증이 됩니다. 문서는 "리스너를 localhost 밖으로 게시하면 닿는 모든 네트워크에 노출"된다고 경고합니다.
- MCP 관련 비밀(헤더·토큰)은 아직 평문 저장 대상입니다(#24581).

### 7. 데이터는 어디에 쌓이고, 업그레이드 전에 무엇을 백업하나

- 업로드 파일은 MinIO(Silo) 볼륨, 메타데이터는 MySQL 볼륨, 인덱스는 Elasticsearch(또는 선택 엔진) 볼륨, 캐시·큐는 Kvrocks·NATS 볼륨에 있습니다.
- `v0.27.2` → `v1.0.0` 마이그레이션은 **비가역**입니다. 업그레이드 전 **전체 백업**, 실패 시 백업 복원 후 재시도가 문서 절차입니다.
- 외부 문서 엔진 인덱스가 이전(예: Python 어댑터로 색인한 openGauss)은 새 스키마로 **재색인**해야 한다고 docker README가 적습니다.

### 8. 데이터가 밖으로 나가는 경로

- 기본 Docker 이미지에 임베딩 모델은 들어 있지 않고, 임베딩·리랭크·LLM은 모두 **내가 등록한 제공자**(외부 API 또는 로컬 Ollama·TEI)로 호출됩니다. 외부 제공자를 쓰면 문서 청크·질문이 그 제공자에게 전송됩니다.
- 해외 인터넷이 제한되면 `HF_ENDPOINT`, 미러 이미지(`swr.cn-north-4`·`registry.cn-hangzhou` 주석 예시) 같은 설정을 씁니다. 미러를 쓰면 이미지 출처를 신뢰할 수 있는지 확인하세요.
- `RAGFLOW_CONNECTOR_KEY`를 안 넣으면 커넥터 자격 증명이 DB에 평문으로 남습니다(위 3번).
- 옵션 프로필 `jaeger`(트레이싱)·`clickhouse`(수집 로그)를 켜면 요청·로그 데이터가 그 저장소에 추가로 쌓입니다.

### 9. 운영 설정 함정

- Elasticsearch 사용 시 `vm.max_map_count ≥ 262144`. 이 값을 `/etc/sysctl.conf`에 넣어야 재부팅 후에도 유지됩니다.
- `MEM_LIMIT`(기본 7.52 GiB)은 **컨테이너별 상한**입니다. 호스트 RAM을 컨테이너 수만큼 곱해서 잡지 않도록 주의하세요.
- `TZ` 기본값은 `Asia/Shanghai`입니다. 로그·스케줄 시각이 한국 시간과 다르게 보이면 `TZ=Asia/Seoul`로 바꾸세요.
- `docker/.env`가 안내하는 `DB_TYPE=gaussdb`·`postgres`를 서버가 시작 시 거부한다는 이슈([#24567](https://github.com/infiniflow/ragflow/issues/24567))가 있습니다. 외부 DB를 붙이기 전에 실제 조합을 먼저 검증하세요.

### 10. 라이선스와 엔터프라이즈 경계

저장소 라이선스는 **Apache-2.0**입니다(상업적 사용·수정·재배포 가능, 저작권·라이선스 사본 유지 조건). 다만 릴리스 노트와 코드에 **엔터프라이즈 에디션(EE) 확장 지점**(`src/ee`, `ee-stub`, ClickHouse 수집 로그 sink 등)이 언급됩니다. 오픈소스 저장소가 Apache-2.0이라는 것과 **EE 전용 기능의 범위**는 별개이므로, 도입 전에 필요한 기능이 OSS에 있는지 확인하세요. `ragflow` 이름과 로고는 별도 상표 문서가 보이지 않아, 상표 사용은 프로젝트에 문의하는 것이 안전합니다.

## 오늘의 실무 포인트 (인사이트)

1. **"RAG 엔진"의 경쟁자가 "에이전트의 컨텍스트 계층"으로 바뀌고 있다** — RAGFlow의 한 줄 설명 변경은 단순 리브랜딩이 아니라 소비자의 이동을 반영합니다. 검색창에 보여 줄 문단을 찾던 RAG는, 이제 **하네스가 도구 호출로 묻는 "가장 작은 충분 문맥"** 을 공급해야 합니다. "the harness orchestrates, the database supplies"라는 문장은 사내 LLM 위키를 설계할 때도 그대로 쓸 수 있는 구도입니다.
2. **이해를 질의 시점에서 인덱스 시점으로 옮긴다** — Knowledge Compilation은 질의할 때마다 LLM으로 문서를 뒤지지 않고, 미리 **claim–evidence 쌍**과 탐색 구조(트리·위키·그래프)를 만들어 둡니다. "한 번 컴파일해서 여러 질의·산출물·세션에서 재사용"이라는 발상은 RAG 비용 구조를 바꿉니다.
3. **Go 재작성의 효과는 이미지 크기로 확인된다** — 릴리스 노트의 "10배" 주장은 홍보 문구지만, Docker Hub에서 비교한 amd64 이미지 크기는 **3.62 GB → 360.6 MB(약 9.2배)** 로 실제입니다. "동시성 100배"는 재현하지 못했지만, 배포·시작 비용이 극적으로 줄어든 것은 객관적입니다.
4. **파싱은 여전히 가장 비싼 단계** — DeepDoc 레이아웃·OCR·표 구조 인식은 **CPU 전용**이고 모델 자산도 이미지에 들어갑니다. 4 CPU·16 GB·50 GB라는 권장 사양의 대부분은 "문서 파싱 + 검색 엔진 + 저장소"가 차지합니다. 문서 품질이 곧 답 품질이라는 원칙("Quality in, quality out")은 비용으로 나타납니다.
5. **컨테이너 6개를 "한 덩어리"로 보라** — `docker compose up -d` 한 줄이지만, 그 안에는 ES·MySQL·MinIO·Kvrocks·NATS와 Go 프로세스가 있고 각각 포트·볼륨·비밀번호·메모리 상한이 있습니다. 폐쇄망 반입 체크리스트에는 이미지 6개 + 모델 자산 + (선택) TEI·ClickHouse가 함께 들어가야 합니다.
6. **"최신 대세" 프로젝트일수록 보안 권고와 열린 이슈를 먼저 읽으라** — 97k 별·월 943커밋 뒤에는 SSTI RCE 같은 치명적 권고 이력, 기본 비밀번호, 평문 자격 증명, 12월에만 102개 새로 열린 이슈가 함께 있습니다. 도입 판단은 별 수가 아니라 **"우리 네트워크에서 어떻게 격리할지"** 로 해야 합니다.
7. **제품보다 문서가 먼저 어긋난다** — ClickHouse 기본 포함 여부, Agentic Chat 대 사고 모드, CLI 옵션 플래그. 버전을 올리고 상태를 확인할 때는 릴리스 노트·코드·실제 실행을 대조하는 습관이 필요합니다.
8. **한국어 사용자에게는 UI와 문자셋이 이미 준비돼 있다** — UI 로케일 20종에 `ko.ts`가 있고(영어의 약 86.5% 크기), 파서는 CP949/ms949/EUC-KR 한글 메일도 처리합니다. 검색 품질은 붙이는 임베딩·리랭크 모델에 달려 있습니다.

## 자주 묻는 질문 (FAQ)

### Q. 한 줄로 뭐 하는 건가요?

문서를 파싱(DeepDoc)·청킹하고 **키워드+벡터 하이브리드 검색**과 리랭크로 답을 찾아 주는 **RAG 플랫폼**입니다. 최근에는 스스로를 **에이전트 네이티브 데이터베이스(컨텍스트 계층)** 로 소개하며, 에이전트 워크플로·지식 컴파일·기억·**MCP 서버**를 함께 제공합니다. 라이선스는 **Apache-2.0**, 최신 버전은 **v1.1.0**(2026-12-07)입니다.

### Q. 무료인가요?

오픈소스 코드는 Apache-2.0으로 무료이고 셀프호스팅에 라이선스 비용이 없습니다. 비용은 내 서버 자원(권장 4 CPU·16 GB·50 GB)과 모델 API 사용료입니다. 공식 관리형 서비스인 **cloud.ragflow.io**는 구독 기반이며, FAQ는 클라우드의 REST API 접근이 구독 플랜에 달려 있다고 안내합니다.

### Q. 전에는 "RAG 엔진"이었는데 왜 "에이전트 네이티브 데이터베이스"라고 하나요?

문서(`docs/basics/agent_native_database.md`)는 소비자가 사람 검색창에서 **에이전트 하네스**로 옮겨 갔다고 봅니다. 에이전트가 도구 호출로 묻는 "이 단계에 필요한 가장 작은 충분 문맥과 출처"를 공급하는 계층이라는 뜻입니다. 다만 제품 안에는 기존의 하이브리드 검색·리랭크도 그대로 있고, 그 위에 컴파일 산출물·MCP·하네스가 얹힌 구조로 보는 게 정확합니다.

### Q. 최소 사양은? 노트북에서 돌아가나요?

문서의 **권장 시작 구성은 4 CPU·16 GB RAM·50 GB 디스크**입니다. Go 백엔드는 **Linux x86-64·ARM64 도커 이미지**만 제공하고 macOS는 임시 미지원이라, 맥북 도커 데스크톱에서 가볍게 돌리는 용도에는 맞지 않습니다. 사양이 작으면 AnythingLLM처럼 더 가벼운 도구를 권합니다.

### Q. 한국어 문서도 되나요?

인터페이스는 한국어 로케일(`ko.ts`, 4,705줄)이 있고 릴리스 노트에 한국어 번역 완료(#15863)와 한국어 UI i18n 보완(#16203)이 기록돼 있습니다. 파일 문자셋도 CP949/ms949/EUC-KR 한글 메일을 처리합니다. **검색 품질은 어떤 임베딩·리랭크 모델을 붙이느냐에 달려 있습니다** — Docker 이미지에 임베딩 모델은 들어 있지 않으므로, 한국어를 잘 다루는 다국어 임베딩·리랭크 모델을 골라 등록하세요.

### Q. v0.27에서 v1.0으로 바로 올릴 수 있나요?

v1.0.0 릴리스 노트는 `v0.27.2`에서 `v1.0.0`으로 **직접 업그레이드**할 수 있고 데이터 마이그레이션이 컨테이너 시작 시 자동으로 돈다고 합니다. 단 마이그레이션은 **되돌릴 수 없으니 전체 백업**이 먼저이고, `v0.27.2` 이전 버전이면 중간 단계를 먼저 밟아야 합니다. 폐기된 API 별칭은 더 이상 지원되지 않습니다.

### Q. DeepDoc에서 GPU를 쓸 수 있나요?

오픈소스 1.0 Go 백엔드의 DeepDoc(레이아웃 분석·OCR·표 인식)은 **CPU 추론만** 지원합니다. FAQ가 "아니요"라고 명시합니다. 대량 OCR이 필요하면 MinerU·PaddleOCR·Docling Serve·Unlimited-OCR-2 같은 외부 파서/OCR 옵션을 파이프라인에 붙이는 방향을 검토하세요.

### Q. 다른 에이전트(Claude Code·Cursor 등)에서 RAGFlow 지식을 쓰려면?

Go API의 **`POST /api/v1/mcp`**(9380)에 MCP 클라이언트를 연결하고 `Authorization`에 RAGFlow API 키를 넣으면 `ragflow_retrieval`·`ragflow_list_datasets`·`ragflow_list_chats` **3개 툴**을 쓸 수 있습니다. 예전처럼 질문만 보내는 호출은 더 이상 통하지 않고 `dataset_ids`나 `search_all=true`로 범위를 명시해야 합니다.

### Q. AnythingLLM·Synthadoc과 뭐가 다른가요?

[AnythingLLM](/anything-llm-local-ai-rag-agent/)은 **가볍게 시작하는 올인원 RAG 앱**(MIT, 데스크톱·Docker), [Synthadoc](/synthadoc-self-hosted-llm-wiki/)은 **인용 추적되는 Markdown LLM 위키**(AGPL-3.0, 컨테이너 하나)입니다. RAGFlow는 **다중 컨테이너·대규모 문서 파싱·하이브리드 검색·에이전트·지식 컴파일·MCP**를 한 플랫폼에 담은, 셋 중 가장 무겁고 가장 넓은 도구입니다. 위 비교표를 참고하세요.

### Q. 아쉬운 점이나 한계는요?

- **무겁습니다**: 컨테이너 6개, 16 GB 권장, macOS 미지원, DeepDoc CPU 전용.
- **보안 주의**: 관리자 포트 9381·기본 비밀번호, 평문 커넥터 자격 증명, 공개 권고 8건(치명적 5건), 멀티테넌트 권한 이슈(#24566).
- **거친 모서리**: 12월에만 열린 이슈 102건(수집 작업이 RUNNING으로 멈춤, 24시간 커넥터 락, 청크 편집 순서 역전 등), `DB_TYPE` 일부 값 시작 거부, CLI 옵션 플래그 미동작(실측).
- **문서 불일치**: README의 사고 모드 설명, ClickHouse 기본 포함 여부, 한국어 README의 구버전 내용.
- **유지보수 속도**: 월 943커밋 — 버전 고정과 릴리스 노트 확인이 필수입니다.

### Q. 이 블로그의 다른 글과 어떻게 다른가요?

[AnythingLLM](/anything-llm-local-ai-rag-agent/)·[Synthadoc](/synthadoc-self-hosted-llm-wiki/)은 문서를 **지식·위키**로 바꾸는 도구이고, [Gentleman-Programming/engram](/gentleman-programming-engram-ai-agent-memory/)은 코딩 에이전트의 **세션 너머 기억**입니다. RAGFlow는 문서·대화·데이터 소스를 **에이전트가 도구로 묻는 컨텍스트 계층**으로 묶는 플랫폼입니다. [오픈소스 추천 카테고리](/category/github-picks/)에서 다른 글도 볼 수 있습니다.

## 원문 및 관련 링크

- GitHub 저장소: [infiniflow/ragflow](https://github.com/infiniflow/ragflow) · [Releases](https://github.com/infiniflow/ragflow/releases) · [v1.1.0 릴리스 노트](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0) · [v1.0.0 릴리스 노트](https://github.com/infiniflow/ragflow/releases/tag/v1.0.0) · [Docker Hub](https://hub.docker.com/r/infiniflow/ragflow) · [공식 문서](https://ragflow.io/docs/dev/) · [클라우드](https://cloud.ragflow.io/)
- 저장소 문서: [README](https://github.com/infiniflow/ragflow/blob/main/README.md) · [README_ko](https://github.com/infiniflow/ragflow/blob/main/README_ko.md) · [Agent Native Database란](https://github.com/infiniflow/ragflow/blob/main/docs/basics/agent_native_database.md) · [Agent Context Engine이란](https://github.com/infiniflow/ragflow/blob/main/docs/basics/agent_context_engine.md) · [Docker 배포 가이드](https://github.com/infiniflow/ragflow/blob/main/docker/README.md) · [quickstart](https://github.com/infiniflow/ragflow/blob/main/docs/quickstart.mdx) · [FAQ](https://github.com/infiniflow/ragflow/blob/main/docs/faq.mdx) · [검색 설정](https://github.com/infiniflow/ragflow/blob/main/docs/guides/search/search_settings.md) · [Knowledge Compilation 개요](https://github.com/infiniflow/ragflow/blob/main/docs/guides/knowledge_compilation/overview.md) · [Memory 설정](https://github.com/infiniflow/ragflow/blob/main/docs/guides/memory/configure_memory.md) · [MCP 개요](https://github.com/infiniflow/ragflow/blob/main/docs/develop/mcp/overview.md) · [MCP 툴](https://github.com/infiniflow/ragflow/blob/main/docs/develop/mcp/mcp_tools.md) · [MCP 서버로 쓰기](https://github.com/infiniflow/ragflow/blob/main/docs/develop/mcp/use_ragflow_as_mcp_server.md) · [채팅 채널](https://github.com/infiniflow/ragflow/blob/main/docs/guides/chatchannel/chat_channels_overview.md) · [데이터 소스](https://github.com/infiniflow/ragflow/blob/main/docs/guides/data_source/data_source_categories_and_selection.md) · [모델 제공자 설정](https://github.com/infiniflow/ragflow/blob/main/docs/guides/models/llm_api_key_setup.md) · [데스크톱 빌드](https://github.com/infiniflow/ragflow/blob/main/docs/develop/build_desktop_app.md) · [LICENSE](https://github.com/infiniflow/ragflow/blob/main/LICENSE) · [go.mod](https://github.com/infiniflow/ragflow/blob/main/go.mod)
- 이슈·권고(본문에 인용): [#24566](https://github.com/infiniflow/ragflow/issues/24566) · [#24581](https://github.com/infiniflow/ragflow/issues/24581) · [#24576](https://github.com/infiniflow/ragflow/issues/24576) · [#24578](https://github.com/infiniflow/ragflow/issues/24578) · [#24579](https://github.com/infiniflow/ragflow/issues/24579) · [#24572](https://github.com/infiniflow/ragflow/issues/24572) · [#24573](https://github.com/infiniflow/ragflow/issues/24573) · [#24567](https://github.com/infiniflow/ragflow/issues/24567) · [#24467](https://github.com/infiniflow/ragflow/issues/24467) · [#8568](https://github.com/infiniflow/ragflow/issues/8568) · [보안 권고 목록](https://github.com/infiniflow/ragflow/security/advisories) · [로드맵 #12241](https://github.com/infiniflow/ragflow/issues/12241)
- 관련 글: [오픈소스 추천 카테고리](/category/github-picks/) · [AnythingLLM — 내 문서 RAG 에이전트](/anything-llm-local-ai-rag-agent/) · [Synthadoc — 셀프호스팅 LLM 위키](/synthadoc-self-hosted-llm-wiki/) · [Gentleman-Programming/engram — AI 코딩 에이전트 메모리](/gentleman-programming-engram-ai-agent-memory/) · [NVIDIA/SkillSpector — 에이전트 스킬 보안 스캐너](/nvidia-skillspector-agent-skill-scanner/) · [usestrix/strix — 자율 AI 침투 테스트 에이전트](/usestrix-strix-ai-pentest/) · [cloudflare/kitesurf — Workers 브라우저 엔진](/cloudflare-kitesurf-workers-browser-engine/)

> 기준: 저장소 메타데이터(별 97,294 · 포크 11,922 · 구독자 365 · `open_issues_count` 674 = 열린 이슈 276 + 열린 PR 398 · 이슈 누적 8,435 · PR 누적 15,215(병합 12,472) · 기여자 452개 계정 · 생성 2023-12-12 15:13 KST · `pushed_at` 2026-12-31 12:51 KST · 기본 브랜치 `main` · `main` 커밋 12,346 · 브랜치 6 · 태그 414 · 릴리스 61 · 최신 커밋 `8505598` 2026-12-31 12:51 KST · 최신 릴리스 `v1.1.0` 2026-12-07 20:54 KST · 저장소 크기 221,815 KB · Go 72.37% 외 · Apache-2.0 · 2026년 12월 `main` 커밋 943 · 조회 2026-12-31 13:02 KST GitHub API 기준). Docker Hub 이미지 크기·pull 수는 같은 날 Docker Hub API 기준입니다. 저장소 문서 README·README_ko·docs/basics·docs/guides·docs/develop/mcp·docs/quickstart·docs/faq·docker/README·docker-compose.yml·docker/.env·go.mod·LICENSE를 같은 날 확인했습니다. 실측은 공식 릴리스 `ragflow-cli-v1.1.0-linux-amd64`(SHA-256 검증)를 내려받아 `--help`·`--version`·`ls`·`ls /datasets`·`ls /skills`와 옵션 플래그 동작을 실행한 결과이며, Docker Compose 스택·웹 UI·파싱·검색은 이 환경에 Docker가 없어 실행하지 못하고 문서 기준으로 정리했습니다. 수치는 조회 시점 스냅샷이며 이후 달라질 수 있습니다.
