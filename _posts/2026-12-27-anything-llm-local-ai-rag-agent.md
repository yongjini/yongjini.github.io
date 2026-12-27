---
layout: post
title: "[오픈소스 추천] AnythingLLM — 내 문서와 로컬 LLM으로 만드는 올인원 AI 에이전트"
description: "PDF·DOCX 문서를 넣고 로컬 LLM으로 답하는 올인원 AI 에이전트 AnythingLLM. 문서 RAG, Docker·데스크톱 설치 명령어, 텔레메트리 끄기와 보안·운영 주의점, 실무 인사이트를 정리했습니다."
date: 2026-12-27 09:00:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "AnythingLLM", "로컬LLM", "RAG", "AI에이전트", "Docker"]
image:
  path: /images/anything-llm-og.png
  alt: "Mintplex-Labs/anything-llm GitHub 저장소 미리보기 이미지 — AnythingLLM 앱 로고와 저장소 설명, 별 70k·포크 8k 표시"
permalink: /anything-llm-local-ai-rag-agent/
---

사내 규정집과 매뉴얼을 AI에게 물어보는 RAG 챗봇을 직접 만들려면 LLM 서버, 임베딩 모델, 벡터 데이터베이스, 프런트엔드 UI를 하나하나 붙여야 합니다. [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm)은 이 조각들을 **하나의 앱**으로 묶은 오픈소스입니다. 저장소 설명 그대로 "Stop renting your intelligence. Own it with AnythingLLM" — 남의 AI를 빌려 쓰지 말고, **내 문서와 내가 고른 LLM(로컬이든 클라우드든)으로 내 AI 에이전트를 직접 소유**하라는 프로젝트입니다.

2023-06-04에 공개된 이래 2026-12-27 기준 별(★) **69,660개**를 모았고, 2026-12-11 공개된 최신 버전 `v1.21.0`에서는 멀티유저용 **커스텀 역할·권한**과 **범위 한정(scoped) 개발자 API 키**가 들어왔습니다. MIT 라이선스입니다.

> **이미지 안내**: 맨 위 이미지는 GitHub 저장소의 공식 미리보기(OG) 이미지로, AnythingLLM 로고와 저장소 설명이 담겨 있습니다. 이미지 속 숫자(별 70k·이슈 315 등)는 GitHub이 이미지를 만들 때의 스냅샷이라, 글 아래 표에 적은 2026-12-27 API 조회 값(별 69,660·열린 이슈 376)과는 다릅니다.

## 3줄 핵심 요약

- **문서 RAG 올인원 앱**: PDF·TXT·DOCX 등 문서를 드래그&드롭으로 올리면 기본 벡터 DB인 **LanceDB**에 인덱싱하고, 출처를 인용하며 답하는 워크스페이스 챗을 만듭니다. OpenAI·Anthropic·Gemini·Ollama·LM Studio·LocalAI·Bedrock·DeepSeek·Groq·OpenRouter·xAI 등 README에 올라 있는 LLM 연동 38종, 벡터 DB 9종(LanceDB·PGVector·Astra DB·Pinecone·Chroma·Weaviate·Qdrant·Milvus·Zilliz)을 지원합니다.
- **로컬 우선(Local-first)**: Docker에서 `ENABLE_BUILT_IN_LLM=true`를 켜면 **Lemonade + llama.cpp 기반 내장 로컬 LLM 엔진**이 컨테이너 안에서 돌고, 기본 임베더(AnythingLLM Native Embedder)와 LanceDB까지 합쳐 외부 API 없이 문서 Q&A를 구성할 수 있습니다. 데스크톱 앱(Mac·Windows·Linux)은 원클릭 설치로 1인용으로 씁니다.
- **에이전트·자동화까지 내장**: 노코드 AI 에이전트 빌더, MCP 호환, 스케줄 태스크(cron), 자동·사용자 관리 메모리, 동적 모델 라우팅, 도구 수를 제한하지 않으면서 토큰 사용량을 최대 80% 줄인다고 주장하는 지능형 스킬 선택을 갖췄습니다. 멀티유저·커스텀 역할·화이트라벨링·임베드 채팅 위젯은 **Docker 버전 전용**이며 라이선스는 **MIT**입니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm) (2023-06-04 공개) |
| 별 · 포크 · 열린 이슈 | ★ 69,660 · 포크 7,944 · 열린 이슈 376 (2026-12-27 09:00 KST GitHub API 조회 기준) |
| 최신 버전 | `v1.21.0` (2026-12-11 릴리스 · 커스텀 역할·권한, 범위 한정 API 키, 스레드 지원 임베드 위젯) |
| 최근 푸시 | 2026-12-24 14:06 KST (`pushed_at` 2026-12-24 05:06 UTC) |
| 언어 · 라이선스 | JavaScript (Vite+React 프런트엔드, Node.js Express 서버·컬렉터) · **MIT** |
| 배포 형태 | Desktop(Mac·Windows·Linux, 1인용) · Docker(웹 UI·멀티유저) · Android 앱([anythingllm-mobile](https://github.com/Mintplex-Labs/anythingllm-mobile)) |
| 기본 포트 | `3001` (Docker) — 접속 주소 `http://localhost:3001` |
| 요구 사항 | Docker 설치 문서 기준 **RAM 2GB 이상·디스크 10GB 이상 권장** (저장 데이터량에 비례), Docker 이미지는 `amd64`·`arm64` 지원 |
| 공식 사이트 · 문서 | [anythingllm.com](https://anythingllm.com) · [docs.anythingllm.com](https://docs.anythingllm.com) · 다운로드 [anythingllm.com/download](https://anythingllm.com/download) |

## 프로젝트 소개: AnythingLLM이란?

AnythingLLM은 "ChatGPT 같은 것을 내 손에"라는 목표로 만든 **올인원 AI 애플리케이션**입니다. 하나의 인스턴스 안에 로컬·클라우드 LLM 연결, 문서 수집·파싱 파이프라인, 벡터 데이터베이스, 워크스페이스 단위 채팅, 에이전트, 멀티유저 권한, 임베드 위젯, 개발자 API가 모두 들어 있습니다. 별도의 RAG 프레임워크를 조립하지 않고도 **문서를 올리고 질문하면 근거 문서를 인용해 답하는 챗**을 몇 분 안에 띄울 수 있다는 점이 인기 요인입니다.

저장소는 모노레포로, `frontend`(ViteJS + React), `server`(Node.js Express — 벡터 DB·LLM 연동), `collector`(문서 파싱), `docker`, `embed`(웹 임베드 위젯 서브모듈), `browser-extension`(Chrome 확장 서브모듈)으로 나뉩니다. 저장소 토픽에도 `rag`, `local-ai`, `self-hosted-ai`, `ai-agents`, `mcp` 계열 키워드가 붙어 있습니다.

### 데스크톱 vs Docker — 무엇이 다른가

공식 문서는 두 배포판을 모두 오픈소스라면서도 기능 차이를 분명히 적어 둡니다.

| 기능 | Desktop | Docker |
| :--- | :---: | :---: |
| 멀티유저 · 사용자 관리 · 워크스페이스 접근 권한 | ❌ | ✅ |
| 비밀번호 보호 · 사용자 초대 | ❌ | ✅ |
| 임베드 채팅 위젯(웹사이트에 붙이는 챗봇) | ❌ | ✅ |
| 화이트라벨링(브랜드 색·테마 커스터마이징) | ❌ | ✅ |
| 브라우저에서 접근하는 웹 UI | ❌ | ✅ |
| 원클릭 설치 | ✅ | ❌ |
| 내장 LLM(로컬 엔진) | ✅ | ✅ (`ENABLE_BUILT_IN_LLM=true` 옵트인) |
| 문서 RAG · 벡터 DB · LLM 연동 · 에이전트 · 스킬 · 개발자 API · 채팅 로그 | ✅ | ✅ |

정리하면 **혼자 PC에서 가볍게 쓰려면 Desktop**, **여러 명이 쓰거나 사내 서버·웹 위젯이 필요하면 Docker**입니다. 아직 서버에 익숙하지 않다면 Desktop으로 먼저 감을 잡고, 팀 단위로 옮길 때 Docker로 가는 순서가 자연스럽습니다.

### v1.21.0에서 달라진 점 (2026-12-11)

- **커스텀 역할·권한**: 멀티유저 모드가 Admin·Manager·Default 3단계를 넘어, 관리자가 권한 조합으로 자신만의 역할을 만들어 부여할 수 있습니다(모든 워크스페이스 접근, 멤버·문서 관리, 전체 채팅 열람, 임베드 관리, 이벤트 로그 열람 등). 위험한 권한은 편집기에서 표시되고, 사용자 관리 권한자는 자기보다 높은 역할을 줄 수 없습니다(**Settings → Admin → Roles**).
- **범위 한정 개발자 API 키**: API 키가 더 이상 전체 권한일 필요 없이 Chat·Workspaces·Documents·OpenAI compatible·Embeds·MCP servers·Users·SSO 중 필요한 범위만 고르고 특정 워크스페이스로 제한할 수 있습니다. 기존 키는 전체 권한을 유지합니다.
- **새 임베드 채팅 위젯**: 디자인이 바뀌고 **채팅 스레드**(방문자가 여러 대화를 전환·삭제)와 답변 복사·좋아요 피드백이 추가됐습니다. 스레드는 기본 켜짐이고 `data-threads="off"`로 끕니다.
- **Prisma 7 업그레이드와 성능 개선**: 스레드 이력 조회 227.9ms → 0.68ms, 1,000개 채팅 내보내기 17.9초 → 23ms, 유휴 서버 메모리 165MB → 129MB 같은 개선 수치를 릴리스 노트에 적어 두었습니다. 모델 라우터 규칙에 OR 조건도 쓸 수 있습니다.
- **업그레이드 전 주의**: Chroma Cloud가 종료돼 `chromacloud` 벡터 DB 공급자가 제거됐습니다(자가 호스팅 Chroma는 영향 없음). 베어메탈 설치는 Prisma 7 때문에 Node 20.19 이상이 필요하고, Docker 이미지는 영향이 없습니다.

## 어디에 쓰면 좋을까? (주요 활용처)

### 1. 사내 문서·규정 RAG 지식 창구

상품 약관, 내부 규정, 보안 지침, 매뉴얼 PDF·DOCX를 워크스페이스에 올려 두고 "이 경우 어떤 절차를 따라야 하나?"처럼 자연어로 묻는 용도입니다. 답변에 출처 문서가 인용되고, 문서별·워크스페이스별로 접근 권한을 나눌 수 있어(Docker) 부서별 지식 창구로도 쓸 수 있습니다. 문서 수가 많은 환경을 위한 최적화를 내장하고 있다고 README가 소개합니다.

### 2. 데이터가 밖으로 나가면 안 되는 로컬 LLM 비서

외부 API에 문서를 보낼 수 없는 환경이라면 **내장 로컬 LLM 엔진**(Lemonade + llama.cpp)이나 Ollama·LM Studio·LocalAI를 붙여 완전 로컬 구성으로 돌릴 수 있습니다. 임베딩도 기본값이 AnythingLLM Native Embedder라 문서 임베딩이 자동으로 외부로 나가지 않습니다. NVIDIA(CUDA)·AMD/Intel(Vulkan) GPU 가속도 공식 문서가 안내합니다. 다만 내장 엔진은 Docker에서 기본 꺼짐(옵트인)이고 데스크톱은 기본 제공이라는 차이가 있습니다.

### 3. AI 에이전트·업무 자동화

노코드 **AI 에이전트 빌더**로 웹 검색·문서 조작 같은 도구를 쓰는 에이전트를 만들고, **Agent Flows**로 흐름을 짜고, **MCP** 서버로 사내 시스템을 연동하고, **Scheduled Tasks**(cron)로 매일 아침 정해진 프롬프트를 자동 실행하게 할 수 있습니다. **자동·사용자 관리 메모리**로 워크스페이스가 나에 대한 정보를 기억하게 하거나, **동적 모델 라우팅**으로 대화 내용에 따라 모델을 바꿔 보낼 수도 있습니다.

### 4. 고객 지원 챗 위젯과 개발자 API 연동

웹사이트에 **임베드 채팅 위젯**(Docker 전용)을 붙여 방문자에게 문서 기반 답변을 제공하고, **개발자 API**로 사내 시스템·봇과 연결할 수 있습니다. v1.21.0의 범위 한정 API 키와 커스텀 역할을 쓰면 연동별·사용자별 최소 권한 설계가 한결 쉬워졌습니다.

## 어떻게 쓰는지 (데스크톱 · Docker 설치)

### 1) 데스크톱 — 원클릭 설치

1. [anythingllm.com/download](https://anythingllm.com/download)에서 Mac·Windows·Linux용 설치 파일을 받아 설치합니다.
2. 첫 실행 온보딩에서 **내장 LLM**(로컬 모델 다운로드)이나 외부 제공자(Ollama, OpenAI, Anthropic, Gemini 등)를 고르고 워크스페이스를 만듭니다.
3. Desktop은 계정·비밀번호 인증이 없는 1인용 앱입니다. **Settings → Admin → General → Enable network discovery**를 켜면 API가 `127.0.0.1` 대신 `0.0.0.0`에 열리지만(기본 꺼짐), 이것도 UI가 아니라 API만 여는 것이고 앱을 재시작해야 적용됩니다. 공식 문서는 데스크톱 앱을 인터넷에 노출하지 말라고 명시합니다.

### 2) Docker — 공식 문서 검증 명령어

GitHub의 [`docker/HOW_TO_USE_DOCKER.md`](https://github.com/Mintplex-Labs/anything-llm/blob/master/docker/HOW_TO_USE_DOCKER.md)에 실린 권장 절차입니다. 먼저 이미지를 받습니다(amd64·arm64 지원).

```bash
docker pull mintplexlabs/anythingllm
```

**Linux·macOS** — 데이터를 호스트 폴더에 마운트해 컨테이너를 실행합니다.

```bash
export STORAGE_LOCATION=$HOME/anythingllm && \
mkdir -p $STORAGE_LOCATION && \
touch "$STORAGE_LOCATION/.env" && \
docker run -d --rm -p 3001:3001 \
--cap-add SYS_ADMIN \
-v ${STORAGE_LOCATION}:/app/server/storage \
-v ${STORAGE_LOCATION}/.env:/app/server/.env \
-e STORAGE_DIR="/app/server/storage" \
mintplexlabs/anythingllm
```

**Windows(PowerShell)** — 같은 절차를 PowerShell로 옮긴 공식 명령입니다.

```powershell
$env:STORAGE_LOCATION="$HOME\Documents\anythingllm"; `
If(!(Test-Path $env:STORAGE_LOCATION)) {New-Item $env:STORAGE_LOCATION -ItemType Directory}; `
If(!(Test-Path "$env:STORAGE_LOCATION\.env")) {New-Item "$env:STORAGE_LOCATION\.env" -ItemType File}; `
docker run -d --rm -p 3001:3001 `
--cap-add SYS_ADMIN `
-v "$env:STORAGE_LOCATION`:/app/server/storage" `
-v "$env:STORAGE_LOCATION\.env:/app/server/.env" `
-e STORAGE_DIR="/app/server/storage" `
mintplexlabs/anythingllm;
```

실행 후 브라우저에서 `http://localhost:3001`로 접속합니다. 데이터는 호스트의 `STORAGE_LOCATION`(`$HOME/anythingllm`)에 남아서, 이미지를 새로 받아도 유지됩니다. 공식 문서는 `.env`에 `JWT_SECRET`(20자 이상 임의의 긴 문자열) 등을 넣는 Docker Compose 예시도 함께 제공합니다.

```yaml
version: '3.8'
services:
  anythingllm:
    image: mintplexlabs/anythingllm
    container_name: anythingllm
    ports:
      - "3001:3001"
    cap_add:
      - SYS_ADMIN
    environment:
      # 내 환경에 맞게 조정
      - STORAGE_DIR=/app/server/storage
      - JWT_SECRET="20자 이상의 무작위 문자열"
      - LLM_PROVIDER=ollama
      - OLLAMA_BASE_PATH=http://127.0.0.1:11434
      - OLLAMA_MODEL_PREF=llama2
      - OLLAMA_MODEL_TOKEN_LIMIT=4096
      - EMBEDDING_ENGINE=ollama
      - EMBEDDING_BASE_PATH=http://127.0.0.1:11434
      - EMBEDDING_MODEL_PREF=nomic-embed-text:latest
      - EMBEDDING_MODEL_MAX_CHUNK_LENGTH=8192
      - VECTOR_DB=lancedb
      - WHISPER_PROVIDER=local
      - TTS_PROVIDER=native
      - PASSWORDMINCHAR=8
      # 그 밖의 키는 docker/.env.example 참고
    volumes:
      - anythingllm_storage:/app/server/storage
    restart: always

volumes:
  anythingllm_storage:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /path/on/local/disk
```

### 3) (선택) Docker에서 내장 로컬 LLM 엔진 켜기

Ollama나 LM Studio를 따로 띄우지 않고 컨테이너 안에서 모델을 돌리려면 `ENABLE_BUILT_IN_LLM=true`를 더해 실행합니다. 엔진은 [Lemonade](https://lemonade-server.ai)가 [llama.cpp](https://github.com/ggml-org/llama.cpp)를 감싼 형태이고 기본값은 꺼져 있습니다.

```bash
export STORAGE_LOCATION=$HOME/anythingllm && \
mkdir -p $STORAGE_LOCATION && \
touch "$STORAGE_LOCATION/.env" && \
docker run -d -p 3001:3001 \
--cap-add SYS_ADMIN \
-v ${STORAGE_LOCATION}:/app/server/storage \
-v ${STORAGE_LOCATION}/.env:/app/server/.env \
-e STORAGE_DIR="/app/server/storage" \
-e ENABLE_BUILT_IN_LLM=true \
mintplexlabs/anythingllm
```

- 첫 부팅 때 엔진(수 MB)을 `<STORAGE_LOCATION>/engines/embedded-lemonade`로 내려받고, 모델은 UI 모델 표에서 골라 받으면 `<STORAGE_LOCATION>/models/embedded-lemonade`에 저장됩니다. 첫 채팅 때 하드웨어에 맞는 llama.cpp 런타임을 받기 때문에 첫 응답만 조금 느립니다.
- 엔진은 컨테이너 내부에서만 접근 가능하고(기본 포트 `13355`) 네트워크에 새로 노출되는 것은 없습니다.
- GPU 가속은 엔진이 보이는 GPU에 맞춰 자동 선택합니다(리눅스 기준 NVIDIA → CUDA, AMD·Intel → Vulkan).

| 호스트 | NVIDIA | AMD / Intel |
| :--- | :---: | :---: |
| Linux | ✅ CUDA | ✅ Vulkan |
| Windows(Docker Desktop) | ✅ CUDA | CPU only |
| macOS(Docker Desktop) | - | CPU only |

NVIDIA는 `--gpus all`(리눅스는 NVIDIA Container Toolkit 선설치, Turing/RTX 20 시리즈 이상), AMD·Intel은 `--device /dev/dri --group-add $(getent group render | cut -d: -f3)`를 docker run 명령에 더합니다.

### 4) 호스트의 Ollama 등에 연결할 때

컨테이너 안의 AnythingLLM은 호스트의 `localhost:11434`를 볼 수 없으므로, 공식 문서는 호스트에서 도는 Ollama·LM Studio·Chroma 등을 부를 때 `http://host.docker.internal:11434` 같은 주소를 쓰라고 안내합니다. 같은 문서에서 리눅스는 `--add-host=host.docker.internal:host-gateway`를 추가해야 해석되고, 그래도 안 되면 `http://172.17.0.1:xxxx`를 쓰라고 적고 있습니다.

## 보안 · 운영 시 꼭 챙길 주의사항

- **텔레메트리는 꺼 둘 수 있습니다.** AnythingLLM은 익명 사용 이벤트(설치 유형 Docker/Desktop, 문서 추가·삭제 "사건", 사용 중인 벡터 DB 종류, LLM 공급자·모델 태그, 채팅 전송 "사건")를 PostHog로 보냅니다. 문서 내용·채팅 내용·IP·식별 정보는 수집하지 않는다고 README에 명시돼 있습니다. 끄려면 서버 또는 Docker `.env`에 `DISABLE_TELEMETRY=true`를 넣거나 사이드바 **Privacy**에서 텔레메트리를 끄면 됩니다.
- **텔레메트리를 꺼도 외부 통신이 남습니다.** 공식 문서는 `DISABLE_TELEMETRY=true` 상태에서도 ① 외부 LLM·임베딩·벡터 DB·도구를 쓰면 해당 제공자와 통신, ② 모델 미러 CDN `cdn.anythingllm.com`(모델 다운로드), ③ `github/githubusercontent.com`(컨텍스트 윈도우 캐시용 파일) 통신이 있을 수 있다고 적어 둡니다. "로컬 우선"은 기본값일 뿐, 클라우드 LLM을 연결하면 문서 청크가 그 제공자로 전송됩니다 — 민감 문서는 내장 LLM·로컬 Ollama 조합으로 분리하세요.
- **멀티유저·역할·API 키는 최소 권한으로.** Docker 버전은 여러 사람이 쓰는 만큼 v1.21.0의 커스텀 역할(위험 권한 표시, 자기보다 높은 역할은 부여 불가)과 범위 한정 API 키를 활용해 워크스페이스별 접근·관리 권한을 좁게 나누는 것이 좋습니다. 관리자 계정 수는 최소로, 사용하지 않는 키는 바로 폐기하세요.
- **Docker 컨테이너는 `--cap-add SYS_ADMIN`으로 돌아갑니다.** 공식 실행 명령이 부여하는 이 권한은 컨테이너에 강한 능력을 주므로, 3001 포트를 인터넷에 그대로 열지 말고 신뢰된 내부망·VPN 뒤에 두거나 인증·TLS가 붙은 리버스 프록시 뒤에 두세요. `.env`(JWT_SECRET 포함)와 `STORAGE_LOCATION`(문서·벡터·채팅 DB)은 정기적으로 백업하고 접근 권한을 제한하세요.
- **데스크톱 앱에는 인증이 없습니다.** 공식 문서도 "데스크톱 앱을 인터넷에 노출하지 말 것 — 사용자 계정과 인증이 없다"고 명시합니다. 네트워크 검색(Enable network discovery)을 켜면 LAN의 다른 기기에서 API를 호출할 수 있으니, 켤 때는 신뢰된 LAN으로만 제한하고 끌 때는 앱을 완전히 재시작하세요.
- **올린 문서가 곧 민감정보입니다.** RAG는 모든 업로드 문서를 청크로 잘라 벡터 DB에 저장합니다. 워크스페이스·문서 권한을 나누고, 외부 벡터 DB(Pinecone·Weaviate 등)나 외부 임베딩 API를 쓰는 구성에서는 데이터가 어디로 가는지 먼저 확인하세요. 문서를 삭제해도 백업·로그에 남았을 수 있습니다.
- **업그레이드 전 체크리스트.** 새 이미지로 올릴 때는 스토리지 볼륨을 마운트해 두면 데이터가 유지됩니다. v1.21.0에서는 Chroma Cloud 공급자가 제거됐으니(자가 호스팅 Chroma는 무관) `chromacloud`를 쓰고 있었다면 다른 벡터 DB로 옮기고 재임베딩이 필요합니다. 베어메탈 설치는 Node 20.19 이상이 필요합니다.

## 오늘의 실무 포인트 (인사이트)

금융·보안 실무자 입장에서 AnythingLLM의 진짜 가치는 "AI 챗봇"이 아니라 **통제 가능한 내부 RAG 플랫폼을 며칠이 아니라 몇 시간 만에 세울 수 있다**는 점입니다. 규정집·약관·보안 지침서를 워크스페이스에 올리고 출처 인용이 붙은 답변을 받는 흐름은, 별도 솔루션 도입 심의를 기다리지 않고 사내 검증(PoC)을 해 볼 때 상당히 현실적인 선택지입니다. v1.21.0의 커스텀 역할·범위 한정 API 키는 "누가 어떤 문서에 접근하고 무엇을 자동화할 수 있는가"를 최소 권한으로 설계할 수 있게 해 줍니다.

또 하나 강조하고 싶은 건 **"셀프호스팅 ≠ 로컬"**이라는 점입니다. AnythingLLM은 Docker에서 내장 LLM이 기본 꺼짐이고, 클라우드 LLM·임베딩·벡터 DB를 붙이는 순간 문서 데이터는 그 제공자로 흘러갑니다. 반대로 `ENABLE_BUILT_IN_LLM=true` + 내장 임베더 + LanceDB 조합으로 맞추고 `DISABLE_TELEMETRY=true`까지 걸면, 모델을 한 번 내려받은 뒤에는 외부로 나가는 문서가 없는 구성이 됩니다. 다만 텔레메트리를 꺼도 모델 CDN과 GitHub 파일 조회는 남는다는 점을 알고, 내부망에서 허용할 도메인 목록을 먼저 정해 두는 게 보안 검토의 출발점입니다.

마지막으로, 인기 오픈소스치고 열린 이슈가 376개로 적지 않고 기능이 매달 크게 바뀝니다. 투입 전에는 최신 릴리스 노트의 "Before you upgrade" 항목(예: v1.21.0의 Chroma Cloud 제거, Node 20.19 요구)을 꼭 읽고, 테스트 VLAN·격리된 스토리지에서 먼저 검증한 뒤 사내 서비스에 올리는 순서를 권합니다.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요? 라이선스는 무엇인가요?
AnythingLLM 저장소는 **MIT** 라이선스 오픈소스이고, Desktop·Docker 모두 직접 내려받아 무료로 셀프호스팅할 수 있습니다. 다만 OpenAI·Anthropic·Gemini 같은 유료 모델 API를 연결하면 각 제공자의 요금이 따로 들고, 호스팅 인스턴스(유료 서비스)도 별도로 제공됩니다. 내장 로컬 LLM 엔진과 LanceDB·내장 임베더를 쓰면 모델·API 비용 없이 로컬 하드웨어에서 돌릴 수 있습니다.

### Q. 데스크톱과 Docker 중 어떤 걸 골라야 하나요?
혼자 PC에서 쓰고 문서를 내 기기 밖으로 안 보내면 **Desktop**(원클릭 설치, 1인용, 내장 LLM 기본 제공)이 가장 쉽습니다. 대신 Desktop은 멀티유저·사용자 관리·비밀번호 보호·접근 권한·임베드 위젯·화이트라벨링·브라우저 UI가 없습니다. 여러 사람이 쓰거나 사내 서버, 웹 위젯, 세밀한 권한이 필요하면 **Docker**를 고르세요. 공식 문서도 두 배포판의 기능 표를 이렇게 안내합니다.

### Q. 인터넷 없이 완전히 로컬로만 돌릴 수 있나요?
로컬 구성을 지원합니다. Docker에 `ENABLE_BUILT_IN_LLM=true`를 주면 Lemonade + llama.cpp 기반 내장 LLM 엔진이 컨테이너 안에서 돌고, 기본 임베더(AnythingLLM Native Embedder)와 LanceDB까지 더하면 외부 API 없이 문서 Q&A를 돌릴 수 있습니다. 단, 엔진과 모델은 첫 사용 때 내려받아야 하므로 최초에는 인터넷이 필요하며, 텔레메트리를 꺼도 `cdn.anythingllm.com`·GitHub 파일 조회 같은 외부 통신은 남을 수 있으니 폐쇄망에서는 사전에 모델을 반입하고 방화벽 허용 목록을 정해야 합니다.

## 원문 및 다운로드 링크

- GitHub 저장소: [https://github.com/Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm)
- 공식 사이트 · 문서: [https://anythingllm.com](https://anythingllm.com) · [https://docs.anythingllm.com](https://docs.anythingllm.com)
- 데스크톱 다운로드: [https://anythingllm.com/download](https://anythingllm.com/download)
- Docker 사용 가이드: [https://github.com/Mintplex-Labs/anything-llm/blob/master/docker/HOW_TO_USE_DOCKER.md](https://github.com/Mintplex-Labs/anything-llm/blob/master/docker/HOW_TO_USE_DOCKER.md)
- v1.21.0 릴리스 노트: [https://github.com/Mintplex-Labs/anything-llm/releases/tag/v1.21.0](https://github.com/Mintplex-Labs/anything-llm/releases/tag/v1.21.0)
- AnythingLLM Mobile(Android, 오픈소스): [https://github.com/Mintplex-Labs/anythingllm-mobile](https://github.com/Mintplex-Labs/anythingllm-mobile)

> 기준: 저장소 메타데이터(별 69,660 · 포크 7,944 · 열린 이슈 376 · 생성일 2023-06-04 · `pushed_at` 2026-12-24 05:06 UTC · JavaScript · MIT · 최신 릴리스 `v1.21.0` 2026-12-11)는 2026-12-27 09:00 KST GitHub API 조회 값이며, 기능·설치 명령·요구 사항·텔레메트리·Desktop/Docker 차이는 같은 날 저장소 README, `docker/HOW_TO_USE_DOCKER.md`, `docs.anythingllm.com` 설치 문서, v1.21.0 릴리스 노트를 확인해 정리했습니다. 프로젝트는 업데이트가 잦으니 설치 전 최신 문서를 다시 확인하세요.
