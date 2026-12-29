---
layout: post
title: "[오픈소스 추천] bytedance/deer-flow — 샌드박스·메모리·스킬·서브에이전트로 몇 시간짜리 작업을 맡는 오픈소스 SuperAgent 하네스 (★ 87,119 · MIT · v2.2.0)"
description: "샌드박스·메모리·툴·스킬·서브에이전트·메시지 게이트웨이를 갖춘 LangGraph 기반 SuperAgent 하네스 DeerFlow. Docker·로컬 설치와 프로바이더, 보안·운영 주의점 정리."
date: 2026-12-29 09:50:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "DeerFlow", "SuperAgent", "AI에이전트", "LangGraph", "샌드박스"]
image:
  path: /images/deer-flow-og.png
  alt: "bytedance/deer-flow GitHub OpenGraph 카드 — An open-source long-horizon SuperAgent harness — Contributors 830 · Issues 679 · Discussions 181 · Stars 87k · Forks 12k"
permalink: /bytedance-deer-flow-superagent-harness/
---

챗봇에게 “조사해서 보고서 써 줘”라고 하면 한 번의 답이 돌아옵니다. 하지만 진짜로 오래 걸리는 일 — 웹을 여러 번 뒤지고, 코드를 실행하고, 파일을 만들고, 슬라이드를 뽑고, 필요하면 작업을 쪼개 여러 갈래로 돌리는 일 — 을 맡기려면 **에이전트가 일할 ‘작업장’(하네스)** 이 필요합니다. [bytedance/deer-flow](https://github.com/bytedance/deer-flow)는 그 작업장을 통째로 오픈소스로 내놓은 프로젝트입니다.

저장소 한 줄 소개는 이렇습니다. **“An open-source long-horizon SuperAgent harness that researches, codes, and creates. With the help of sandboxes, memories, tools, skill, subagents and message gateway, it handles different levels of tasks that could take minutes to hours.”** — 샌드박스, 메모리, 툴, 스킬, 서브에이전트, 메시지 게이트웨이를 갖춘 롱호라이즌 SuperAgent 하네스가 조사·코딩·창작을 하고, 몇 분에서 몇 시간이 걸리는 다양한 수준의 작업을 처리한다는 뜻입니다. 2025년 5월 7일에 저장소가 열린 뒤 이 글을 쓰는 **2026-12-29 10:00 KST** 기준 별 **87,119**개 · 포크 **12,470**개를 모았고, **MIT** 라이선스에 주 언어는 **Python**입니다. 최신 릴리스는 2026년 11월 4일에 나온 **`v2.2.0`**입니다.

> **이미지 안내**: 맨 위 대표 이미지는 저장소의 GitHub OpenGraph 카드(`1200×600`)를 Chirpy 대표 박스 비율(40:21)에 맞춰 위아래에 흰 여백 15px씩을 넣어 `1200×630`으로 만든 것입니다. 카드에는 `bytedance/deer-flow`, 저장소 설명(“An open-source long-horizon SuperAgent harness that researches, codes, and creates…”), 파란 계단 모양 로고, 그리고 `830 Contributors · 679 Issues · 181 Discussions · 87k Stars · 12k Forks`가 찍혀 있습니다. 이 숫자는 스냅샷이라 아래 표의 API 실측(★ 87,119 · 포크 12,470 · 열린 이슈 676 + 열린 PR 557 · Discussions 181 · 기여자 이름 있는 계정 457개)과 조금 다르며, 차이는 아래 ‘숫자 이야기’에서 풀어 두었습니다.

## 3줄 핵심 요약

- **딥 리서치 프레임워크를 버리고 ‘하네스’로 다시 쓴 v2**: DeerFlow 2.0은 v1과 코드를 공유하지 않는 처음부터의 재작성(ground-up rewrite)입니다. LangGraph·LangChain 위에 파일시스템, 장기 메모리, 스킬, 샌드박스 실행, 서브에이전트 위임, 예약 작업, IM 채널(텔레그램·슬랙·Feishu/Lark·디스코드 등), TUI, API를 한 런타임에 넣었습니다. ★ **87,119** · 포크 **12,470** · 열린 이슈 **676** + 열린 PR **557**(`open_issues_count` 1,233) · **MIT** · 최신 **`v2.2.0`**(2026-11-04 21:56 KST) · Python 81.4% + TypeScript 14.5%.
- **4개 서비스가 127.0.0.1:2026 한 포트 뒤에**: Nginx(2026)만 공개되고 FastAPI Gateway(8001, LangGraph 호환 런타임 내장)와 Next.js 프런트엔드(3000), 선택적 프로비저너(8002)가 뒤에 숩니다. 게이트웨이·프런트엔드는 루프백에만 바인드되고, Docker Compose와 로컬 실행 모두 기본이 `127.0.0.1`입니다. `make setup`(약 2분 마법사) → `make docker-init` → `make docker-start` 또는 `make check` → `make install` → `make dev`로 뜹니다.
- **강력한 만큼 전제가 분명합니다**: README도 보안 문서도 “로컬 신뢰 환경용”이라고 못 박습니다. 에이전트는 셸 명령과 파일 읽기·쓰기를 할 수 있고, **Gateway 관리자 계정은 호스트 코드 실행과 같습니다**. **런타임 도구 승인(HITL)은 기본 꺼짐**이며, Docker 샌드박스를 프로비저너 없이 쓰면 게이트웨이 호스트에 루트급 Docker 접근(Docker 소켓)이 붙습니다. `v2.2.0` 공개 후 `main`은 `2.3.0-dev`로 **1,112커밋** 더 나아가 있습니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [bytedance/deer-flow](https://github.com/bytedance/deer-flow) · 표시 이름 **DeerFlow**(Deep Exploration and Efficient Research Flow) · 기본 브랜치 `main` · **2025-05-07 11:50 KST** 생성 · 저장소 크기 **135,959 KB**(약 132.8 MB) · 파일 5,490개(재귀 트리 기준) · GitHub 주제 18개(`agent`, `agentic-framework`, `deep-research`, `harness`, `langgraph`, `llm`, `multi-agent`, `superagent` …) · 공식 사이트 [deerflow.tech](https://deerflow.tech) · Discussions 켜짐(글 181개) |
| 별 · 포크 · 이슈 | ★ **87,119** · 포크 **12,470** · 구독자 **336** · `open_issues_count` **1,233** = **열린 이슈 676 + 열린 PR 557** · 이슈 누적 3,102개 · PR 누적 6,568개 · 기여자 REST API: 이름 있는 계정 **457개**, 익명 이메일 항목 포함 **836개** — 2026-12-29 10:00 KST GitHub API 조회 기준 |
| 릴리스 · 커밋 | 최신 **`v2.2.0`**(2026-11-04 21:56 KST) · **`v2.1.0`**(2026-09-24 19:40 KST) · **`v2.0.0`**(2026-06-26 01:23 KST) · 릴리스 3개·태그 12개(`v2.2.0-rc0`, `v2.1.0-rc0` 포함) · `main` 누적 커밋 **5,680개** · 최신 커밋 `3c9fcc0`(2026-12-29 08:30 KST, “fix(scheduler): use Gateway timezone rules for local schedule inputs (#9899)”) · **`main` 버전 2.3.0-dev**(`backend/pyproject.toml`, `frontend/package.json`, Helm 차트) · `main`은 `v2.2.0` 태그보다 **1,112커밋 앞서고 6커밋 뒤(diverged)** |
| 언어 · 라이선스 | **Python 48,565,602 B(81.4%)** · TypeScript 8,670,897 B(14.5%) · MDX 1,701,389 B(2.9%) · Shell 275,657 B · HTML 192,257 B · CSS 91,779 B · JavaScript 88,789 B … · **MIT** |
| 요구 사양 | Docker 경로: Docker Engine/Desktop + **Docker Compose v2.24+** · 로컬 경로: **Node.js 22+**, pnpm 10.26.2+(Corepack), **uv**, nginx, Python 3.12+ · 메모리: 로컬 평가 4 vCPU·8 GB·20 GB SSD(권장 8/16), Docker 개발 4/8/25(권장 8/16), 상시 서버 8/16/40(권장 16/32) · **2 vCPU·4 GB는 보통 부족** · Windows 로컬 개발은 Git Bash만 지원 |
| 서비스 구성 | Nginx **2026**(유일한 공개 포트) → Gateway API **8001**(FastAPI + LangGraph 호환 런타임) · Frontend **3000**(Next.js 16·React 19·Tailwind v4) · Provisioner **8002**(선택, K8s 샌드박스 모드) · Redis·PostgreSQL(멀티 인스턴스·영속 저장) · Python 클라이언트 `DeerFlowClient` 내장 |
| 규모 | 공개 스킬 **23종** · LLM 프로바이더 프리셋 **28종**·웹 검색 **13종**·페이지 가져오기 **10종**(`main` 2.3.0-dev 기준, `v2.2.0` 태그는 25·12·9종) · IM 채널 **8종**(Telegram·Slack·Feishu/Lark·WeChat·WeCom·QQ·DingTalk·Buzz) + GitHub 웹훅 · 샌드박스 4계열(로컬·Docker·K8s·클라우드) |
| 만든 곳 | GitHub 조직 **bytedance**(ByteDance) · 핵심 저자 Daniel Walnut(`hetaoBackend`)·Henry Li(`MagicCube`) · 자매 프로젝트 [LLM Space](https://github.com/deer-flow/llm-space) · README에 BytePlus Agent Plan·InfoQuest 소개 섹션과 제휴(UTM) 링크 포함 |

> **숫자 이야기**: 공식 OpenGraph 카드에는 **Contributors 830 · Issues 679 · Discussions 181 · Stars 87k · Forks 12k**가 찍혀 있습니다. 2026-12-29 10:00 KST API 실측과 맞는 값은 **Discussions 181**(정확히 일치) · **Stars 87k**(87,119) · **Forks 12k**(12,470)입니다. **Issues 679**는 열린 이슈 676건보다 3건 많은데 조회 시점 차이로 보이며, API의 `open_issues_count` **1,233**은 이슈와 PR의 합이므로 **열린 이슈 676건 + 열린 PR 557건**으로 나눠 셌습니다. **Contributors 830**은 REST 기여자 API의 이름 있는 계정 **457개**와 익명 이메일 항목까지 포함한 **836개** 사이의 값으로, 익명 커밋 작성자를 포함한 집계로 보입니다. 숫자는 모두 조회 시점의 스냅샷이며, 최근 하루 사이에도 별 수가 몇 개씩 움직입니다.

## 프로젝트 소개: 딥 리서치 프레임워크에서 ‘슈퍼 에이전트 하네스’로

### 이름과 v1에서 v2로

DeerFlow는 **D**eep **E**xploration and **E**fficient **R**esearch **Flow**의 앞글자를 딴 이름입니다. 처음에는 딥 리서치(Deep Research) 프레임워크로 시작했고, 2026년 2월 28일 v2 출시 직후 GitHub 트렌딩 1위를 기록했다고 README가 적고 있습니다. README는 이렇게 말합니다. **“That told us something important: DeerFlow wasn't just a research tool. It was a harness — a runtime that gives agents the infrastructure to actually get work done.”** 커뮤니티가 리서치 밖에서 데이터 파이프라인, 슬라이드 제작, 대시보드, 콘텐츠 워크플로에 쓰는 것을 보고 “에이전트가 실제로 일을 끝내게 하는 런타임”으로 다시 정의했다는 것입니다.

- **DeerFlow 2.0은 처음부터의 재작성**이며 v1과 코드를 공유하지 않습니다. 원래의 딥 리서치 프레임워크는 `main-1.x` 브랜치에서 유지됩니다.
- 릴리스 흐름: `v2.0.0`(2026-06-26 01:23 KST) → `v2.1.0`(2026-09-24 19:40 KST) → **`v2.2.0`**(2026-11-04 21:56 KST, 2.1.0 이후 **1,068개 PR 머지**).
- **LangGraph·LangChain 기반**이고 모델은 가볍게 갈아 끼웁니다. “OpenAI 호환 API를 구현한 어떤 LLM과도 작동”하며, 긴 문맥(100k+ 토큰) · 추론 · 멀티모달 입력 · 강한 툴 호출을 갖춘 모델에서 가장 잘 동작한다고 안내합니다.

### 4개 서비스가 한 포트 뒤에

`make dev`든 Docker 스택이든 네 서비스가 함께 돕니다. Nginx가 유일한 공개 진입점입니다.

| 서비스 | 포트 | 역할 |
| :--- | :--- | :--- |
| **Nginx** | `2026` | 통합 리버스 프록시 — 브라우저에서 여는 주소 |
| **Gateway API** | `8001` | FastAPI REST API + 내장 LangGraph 호환 에이전트 런타임 |
| **Frontend** | `3000` | Next.js 16·React 19 웹 UI |
| **Provisioner** | `8002` | 선택 — 샌드박스가 프로비저너/K8s 모드일 때만 |

Nginx는 `/api/langgraph/*`를 게이트웨이의 네이티브 `/api/*`로 바꿔 넘기고, 나머지 `/api/*`는 게이트웨이 REST 라우터로, 비 API 경로는 프런트엔드로 보냅니다. 덕분에 표준 LangGraph SDK 클라이언트가 별도 LangGraph 서버 없이 DeerFlow에 붙습니다. Compose 파일도 로컬 `make dev`·`make start`도 **게이트웨이 8001을 절대 공개하지 않고** nginx를 `127.0.0.1`에만 바인드하며, 이 규칙은 저장소의 테스트(`backend/tests/test_compose_default_bind_host.py`, `test_local_dev_loopback_bind.py`)로 CI에서 고정돼 있습니다.

### 하네스를 이루는 부품들

| 부품 | 내용 |
| :--- | :--- |
| **샌드박스** | 계열 4가지: 로컬 워크스페이스(파일 도구만) · Docker 실행(AIO 프로바이더) · Kubernetes 포드(프로비저너) · 클라우드 샌드박스(BytePlus veFaaS, E2B, OpenSandbox, boxd, Tenki). 대화 스레드마다 데이터 디렉터리가 분리되고, 가상 경로 `/mnt/user-data/...`로 업로드·출력·작업 공간을 매핑합니다. `LocalSandboxProvider`(로컬 직접 실행)는 개발용이고, 운영 격리는 `AioSandboxProvider`를 권장합니다 |
| **메모리** | 장기 메모리 백엔드 선택자 `memory.manager_class`에 `deermem`(기본) · `mem0` · `openviking` · `noop`. DeerMem은 대화별 디바운스(기본 30초, 최대 300초), 사실 상한 100개, 신뢰도 문턱 0.7, 주입 토큰 예산 2,000, 90일 지연 정리(staleness review) 같은 기본값을 갖고, `Settings > Memory`에서 가져오기·초기화·사실 편집을 합니다 |
| **툴** | 내장 `present_files`·`ask_clarification`·`view_image`·`review_skill_package` + 설정 툴 `bash`·`read_file`·`write_file`·`str_replace`·`ls`·`web_search`·`web_fetch` + MCP 툴. 툴은 세 출처가 합쳐져 한 목록으로 제공됩니다 |
| **스킬** | `skills/public/`에 23종이 커밋돼 있고(`deep-research`, `ppt-generation`, `podcast-generation`, `newsletter-generation`, `data-analysis`, `chart-visualization`, `academic-paper-review`, `systematic-literature-review`, `image-generation`, `video-generation`, `music-generation`, `frontend-design`, `web-design-guidelines`, `vercel-deploy`, `github-deep-research`, `code-documentation`, `consulting-analysis`, `claude-to-deerflow`, `skill-creator`, `skill-reviewer`, `find-skills`, `surprise-me`, `bootstrap`) 사용자 스킬은 `skills/custom/`에 둡니다. `Capability Center`에서 검색·가져오기·내보내기(`.skill` 아카이브) |
| **서브에이전트** | `task`·`batch_task`로 작업을 위임하고 서버 쪽 `execution_id`로 추적합니다. 실행당 총량 상한(`subagents.max_total_per_run`), 툴 제한, 선택적 SQLite 체크포인트 히스토리, 배치 항목별 결과 검토를 지원합니다 |
| **메시지 게이트웨이** | 텔레그램·슬랙·Feishu/Lark·위챗·WeCom·QQ·딩톡·Buzz(노스트르 릴레이) 채널과 GitHub 웹훅. 롱폴링·WebSocket·Socket Mode라 **공개 IP가 필요 없고**, `channel_connections`를 켜면 로그인 사용자가 사이드바나 `Settings > Channels`에서 자기 봇을 연결합니다 |
| **그 밖에** | 예약 작업(`/workspace/scheduled-tasks`, cron·1회·종료 시각), 프로젝트(지침·프로젝트 메모리·문서 선반), 컨텍스트(`/goal`, `/compact`), 확장(풀스택 플러그인·에이전트 팀·스크립트 워크플로), 선택적 Computer Use(데스크톱 자동화, `main`), 터미널 TUI(`deerflow`), REST API + 개인 액세스 토큰(PAT), 임베디드 Python 클라이언트 `DeerFlowClient`, 추적(LangSmith·Langfuse·Monocle) |

에이전트 실행은 Gateway 안의 `RunManager` → `run_agent()` → `StreamBridge` 경로를 타고, 리드 에이전트는 모델 호출 전에 8개 미들웨어 체인을 통과합니다: 스레드 데이터(작업공간·업로드·출력 경로) → 업로드 목록 주입 → 샌드박스 획득 → 요약(컨텍스트 축소) → 제목 자동 생성 → 할 일 목록 → 이미지 처리(비전 모델) → 확인 질문(`ask_clarification`). 백엔드는 `deerflow.*` 하네스 패키지와 `app.*` 게이트웨이·채널 패키지로 나뉘고, “앱은 하네스를 부르지만 하네스는 앱을 부르지 않는다”는 단방향 의존이 CI로 강제됩니다.

### v2.2.0이 바꾼 것 (2026-11-04)

v2.2.0 릴리스 노트는 “2.1의 슈퍼 에이전트 하네스를 **운영 가능한 플랫폼**으로” 바꾼 릴리스라고 요약합니다. 2.1.0 이후 **1,068개 PR**이 머지됐습니다.

- **예약 작업이 목표 기반 워크플로로**: 대화 안에서 스케줄을 만들고 관리하며 실행별 목표·중지 조건·안전 상한을 붙입니다. 소유자별 동시 실행 상한(`scheduler.max_concurrent_runs_per_user`, 기본 2)과 대기 큐, 생명주기 이벤트의 영구 기록, IM 알림이 들어왔습니다.
- **멀티 인스턴스 준비**: IM 채널이 게이트웨이 여러 인스턴스에서 리더 리스(펜싱 에포크·자동 페일오버)로 돌고, Helm·Compose에 다중 레플리카 구성(공유 JWT 비밀, PodDisruptionBudget)이 생겼습니다. 로컬에서 두 게이트웨이를 띄우는 `make dev-multi`도 추가됐습니다.
- **익스텐션 플랫폼 성숙**: 한 네임스페이스에 브라우저 페이지·대화 액션·모델 툴을 등록하는 풀스택 플러그인, `@` 멘션으로 협업하는 에이전트 팀, QuickJS 서브프로세스에서 도는 스크립트 워크플로 익스텐션, `Capability Center` 갤러리.
- **지식 검색의 프로바이더 독립**: RAGFlow·LightRAG 결과를 통합하고 인라인 인용을 검증 가능하게 유지, WeKnora·knowledge-platform 익스텐션 추가.
- **모델 관리**: 관리자가 `Settings → Models`에서 공유 모델을 암호화 카탈로그로 관리(프리셋·낙관적 리비전 검사).

**호환성에 영향이 있는 변경(Breaking changes)** 도 많습니다. 업그레이드 전에 한 번 읽어야 합니다.

- **로컬 개발이 루프백에만 바인드** — `make dev`·`make start`가 더 이상 모든 인터페이스에 열리지 않습니다. 노출하려면 `.env`에 `BIND_HOST=0.0.0.0`.
- **저장 자격 증명 암호화** — 새 환경 변수 `DEER_FLOW_CREDENTIALS_KEY`(Fernet, 쉼표로 여러 개 로테이션)가 IM 채널 자격 증명과 MCP OAuth 리프레시 토큰을 보호합니다. 봇 자격 증명은 평문 `channels/runtime-config.json`에서 `channel_runtime_configs` 테이블로 옮겨졌습니다(다운그레이드하면 UI에서 다시 입력).
- **멀티 프로세스 게이트 강화** — `GATEWAY_WORKERS > 1`이면 Redis 스트림 브리지가 필수이고, GitHub을 제외한 IM 채널을 쓰면 `channels.leader_lease`가 켜져 있어야 합니다.
- **스케줄러 계약 변경** — `/api/scheduled-tasks*` 오류가 구조화된 봉투(`detail.code`·`message`·`params`)로, `scheduler.max_concurrent_runs_per_user` 기본 2, DST로 건너뛰는 1회 실행 시각은 422로 거부.
- **스레드 삭제 캐스케이드** — 스레드를 지우면 실행·이벤트·피드백도 함께 지워집니다.
- **모델 바운드 히스토리는 append-only** — 이전 `write_file` 페이로드 생략이 opt-in(`tool_output.elide_superseded_writes`, 기본 false)으로 바뀌었고, 스킬 `allowed-tools`는 호환 메타데이터로만 남았습니다.
- **툴 인가가 미들웨어 툴까지** — 플랜 모드 `write_todos`와 확장 미들웨어 툴도 1층 인가를 통과합니다.
- **Fail-closed 보안 기본값** — 위임된 `web_fetch`·`web_capture` 백엔드(Browserless·Crawl4AI·Firecrawl·fastCRW)가 루프백·사설 기본 주소를 거부하고, SSRF 가드가 CGNAT 대역 `100.64.0.0/10`을 거부하며(테일넷은 `allow_private_addresses: true`), Slack·DingTalk·QQ·Telegram의 `allowed_users` 파싱이 실패하면 모두 거부합니다. 외부의 `system`·`developer` 메시지는 400으로 거부합니다.
- **업로드·경로 엄격화**(Windows 예약 장치 이름 거부, 동명 업로드는 `_N` 접미사, 마크다운 동반 파일 덮어쓰기 금지), **컴포저 슬래시 메뉴 축소**(`/goal`·`/compact`만 두고 스킬은 `@` 인라인 참조), **API 응답 형태 정리**.

### v2.2.0 이후의 `main`은 2.3.0-dev

설치 안내와 릴리스가 가리키는 것은 `v2.2.0` 태그이지만, 저장소의 `main`은 그 태그보다 **1,112커밋 앞서** 있습니다(2026-12-29 기준, `compare` API로 `ahead_by` 1,112·`behind_by` 6). 버전 문자열도 `2.3.0-dev`입니다. `CHANGELOG.md`의 Unreleased(2.3.0 마일스톤) 구간만 7,500줄이 넘습니다. 눈에 띄는 것만 추리면 이렇습니다.

- **백그라운드 워커(coordination)** — 대화에서 리드 에이전트가 지속 백그라운드 워커를 띄우고, 메인 컴포저에서 직접 참조하며 `GET /api/coordination/tasks`로 목록을 봅니다.
- **모델 폴백 체인** — 모델 프로필에 `fallbacks`를 선언하면 주 프로바이더가 재시도 예산을 다 쓰거나 회로가 열리면 다음 모델로 이어 갑니다.
- **Computer Use 2단계** — 웹 UI의 라이브 데스크톱 뷰와 사람의 개입(take over), `Capability Center` 설정 패널, 승인 게이트가 붙은 비밀 입력, Kubernetes 데스크톱 템플릿, 순수 MIT 데스크톱 런타임(Firefox ESR on Xvfb).
- **루프 감지 강화** — 정확히 같은 호출 해시 외에 `pingpong_cycle`(2~3주기 번갈아 호출)과 `jitter_stagnation`(비슷한 재시도·같은 오류 서명 반복) 두 겹이 기본 켜짐입니다.
- 예약 작업의 서브에이전트 위임(`subagent_enabled`), `batch_task`의 `item_template`, 문서 변환기 레지스트리(익스텐션 API 0.2.16), NVIDIA NIM·BytePlus Agent Plan·MiniMax Token Plan 프리셋, OpenSandbox·veFaaS 샌드박스 프로바이더, `make docker-start-nightly`(업스트림 nightly 이미지) 등도 `main`에 들어와 있습니다.
- 2.3.0 로드맵 이슈 [#7884](https://github.com/bytedance/deer-flow/issues/7884)(2026-11-04)는 핵심 안정성·업그레이드·성능, 워크스페이스 격리와 권한(OIDC/SSO·RBAC·PAT는 이미 `main`), 에이전트 평가와 장기 실행 작업을 세 축으로 내걸었습니다.

## 어디에 쓰면 좋을까? (주요 활용처)

### 1. 주제 하나로 ‘리서치 → 보고서·슬라이드·팟캐스트’ 파이프라인

`deep-research` 스킬로 웹을 뒤지고, 결과를 `data-analysis`(DuckDB·xlsx/xls/csv)로 다지고, `chart-visualization`으로 차트를 그리고, `ppt-generation`으로 발표자료를, `podcast-generation`·`newsletter-generation`으로 다른 매체를 뽑습니다. `academic-paper-review`·`systematic-literature-review`·`consulting-analysis` 같은 학술·컨설팅용 스킬도 기본 포함입니다. 대화 스레드마다 업로드·출력 폴더가 분리되고 Office 미리보기와 파일 첨부가 들어가 있어, “조사해서 파일로 받아 보는” 흐름에 맞습니다.

### 2. 매일·매주 반복되는 일을 예약 작업으로

스케줄은 1회·cron·종료 시각을 받고, 브라우저 형식과 무관하게 게이트웨이의 다음 실행 시각(선택한 시간대와 UTC)을 미리 보여 줍니다. v2.2.0부터 실행마다 목표·중지 조건·안전 상한을 붙이는 목표 기반 워크플로가 되었고, 대화 안에서 스케줄을 만들 수도 있습니다. 소유자별 동시 실행은 기본 2개로 제한되며, 결과는 IM으로 알림을 보낼 수 있습니다.

### 3. 메신저를 에이전트의 앞단으로

텔레그램·슬랙·Feishu/Lark·디스코드·딩톡·위챗·WeCom·QQ·Buzz를 채널로 붙입니다. 공개 IP 없이 롱폴링·WebSocket·Socket Mode로 연결하고, 채널 명령은 `/new`, `/status`, `/models`, `/model`, `/memory`, `/agent list`, `/agent use`, `/help`입니다. 회사 슬랙의 봇이 DeerFlow의 스레드를 열도록 붙이면, 별도 프런트엔드 없이 팀원이 쓰던 메신저가 그대로 에이전트 UI가 됩니다.

### 4. 사내 코드·데이터를 다루는 격리 작업대

Docker 샌드박스나 Kubernetes 포드에서 셸을 돌리고 파일을 쓰게 할 수 있습니다. `code-documentation`, `frontend-design`, `vercel-deploy`, `github-deep-research` 스킬과 MCP 서버, 스킬·툴 권한을 조합하면 “코드 읽고 고치고 배포 문서까지” 같은 작업을 한 스레드에 묶을 수 있습니다. CI에서는 개인 액세스 토큰(`dfp_...`)으로 REST API를 호출하고, 스크립트에서는 `DeerFlowClient`로 프로세스 안에서 같은 실행 생명주기를 돌립니다.

### 5. 로컬 모델·사내 게이트웨이와 함께 쓰는 프라이빗 에이전트

모델은 OpenAI 호환 API면 무엇이든 됩니다. 설치 마법사에 Ollama(Qwen3·Gemma), vLLM, MindIE, Rapid-MLX(로컬), OpenRouter, NVIDIA NIM, API Route, Codex CLI, Claude Code OAuth, 그리고 일반 “OpenAI 호환 엔드포인트”가 있습니다. 사내 게이트웨이나 로컬 추론 서버를 `base_url`로 붙이면 데이터가 모델 프로바이더 밖으로 나가지 않는 구성을 만들 수 있습니다. 다만 DeerFlow는 하네스일 뿐 모델 자체는 아니므로, 로컬 LLM의 GPU·운영 비용은 별도로 잡아야 합니다.

### 6. AI 코딩 에이전트와 이어 붙이기

README는 Claude Code·Codex·Cursor·Windsurf 같은 코딩 에이전트에게 `Install.md`를 한 줄로 넘겨 설치를 맡기는 프롬프트를 소개합니다. 반대 방향도 있습니다. `claude-to-deerflow` 스킬을 Claude Code에 설치하면(`npx skills add https://github.com/bytedance/deer-flow --skill claude-to-deerflow`) 터미널을 떠나지 않고 DeerFlow에 리서치 작업을 보내고 스레드를 관리합니다(실행 모드 flash·standard·pro·ultra). 비슷한 결의 도구로 [Horizon](/horizon-personal-ai-news-radar/)(RSS·HN·X를 0~10점 루브릭으로 거르는 뉴스 레이더), [Alma](/alma-ai-agent-harness-herdr-gui/)(herdr GUI 에이전트 하네스), [OpenHack](/openhack-ai-security-scanner-pentest/)(로컬 AI 보안 스캐너), [mattpocock/skills](/mattpocock-skills-for-real-engineers/)(엔지니어링용 에이전트 스킬)가 각각 다른 층을 맡습니다.

## 어떻게 쓰는지 (설치부터 실행까지)

### ① 사전 준비와 요구 사양

- **Docker 경로(권장)**: Docker Engine 또는 Docker Desktop, **Docker Compose v2.24+**(`docker compose version`으로 확인). 더 오래된 Compose는 선택적 `env_file` 문법을 읽지 못합니다.
- **로컬 경로**: Node.js 22+, pnpm 10.26.2+(프런트엔드 `packageManager`에 고정, Corepack 사용 가능), uv, nginx. 백엔드 배지는 Python 3.12+입니다.
- **Windows**: 로컬 개발 흐름은 **Git Bash**에서만 지원합니다. 네이티브 `cmd.exe`·PowerShell은 스크립트 때문에 안 되고, WSL도 보장되지 않습니다. Docker 경로를 쓰는 편이 낫습니다.
**하드웨어**는 Docker든 로컬이든 DeerFlow 본체 기준이며(로컬 LLM은 별도), 문서가 안내하는 출발점은 이렇습니다.

| 용도 | 최소 출발점 | 권장 |
| :--- | :--- | :--- |
| 로컬 평가 · `make dev` | 4 vCPU · 8 GB RAM · 20 GB SSD | 8 vCPU · 16 GB RAM |
| Docker 개발 · `make docker-start` | 4 vCPU · 8 GB RAM · 25 GB SSD | 8 vCPU · 16 GB RAM |
| 상시 서버 · `make up` | 8 vCPU · 16 GB RAM · 40 GB SSD | 16 vCPU · 32 GB RAM |

- 2 vCPU·4 GB는 보통 부족합니다. 상시 서버는 **Linux + Docker**가 권장 배포 대상이고, macOS·Windows는 개발·평가용으로 보라는 안내입니다. CPU·메모리가 계속 꽉 차면 동시 실행 수를 먼저 줄이세요.

### ② 가장 빠른 길 — Docker로 띄우기

```bash
git clone https://github.com/bytedance/deer-flow.git
cd deer-flow
make setup          # 대화형 마법사: config.yaml·.env 생성(약 2분)
```

`make setup`은 LLM 프로바이더, 선택적 웹 검색 프로바이더, 실행·안전 설정(샌드박스 모드, bash 접근, 파일 쓰기 툴)을 물어 최소 설정 파일과 `.env`를 만듭니다. 설정 파일 전체 템플릿이 필요하면 `make config`가 `config.example.yaml`을 복사합니다.

```bash
make docker-init    # 샌드박스 이미지 받기(처음 한 번, 이미지가 바뀔 때)
make docker-start   # 서비스 시작
make docker-logs    # 로그 보기
make docker-stop    # 중지
```

브라우저에서 `http://localhost:2026`을 엽니다. `make docker-start`는 `config.yaml`의 샌드박스 모드를 읽어 프로비저너 모드일 때만 프로비저너를 함께 띄웁니다.

### ③ 로컬 개발로 띄우기

```bash
make check          # Node.js 22+, pnpm, uv, nginx 확인
make install        # 백엔드 + 프런트엔드 의존성 + pre-commit 훅 설치
make setup-sandbox  # (선택) Docker/Apple Container 샌드박스 이미지 미리 받기
make dev            # 서비스 시작(개발 모드, 핫 리로드)
```

- 접속 주소는 역시 `http://localhost:2026`입니다. 로컬 서비스는 내부 포트(`8001`·`3000`·`2026`)를 쓰고, 루트 `.env`의 `PORT`는 Docker 진입 포트에만 적용됩니다.
- 런타임 상태는 기본으로 저장소 안 `backend/.deer-flow`에 쌓이고 `DEER_FLOW_HOME`으로 옮길 수 있습니다. 설정 파일은 `DEER_FLOW_CONFIG_PATH`(상대 경로는 `backend/` 기준)나 `DEER_FLOW_PROJECT_ROOT`로 지정합니다.
- 차가운 시작이 느리면 `DEER_FLOW_GATEWAY_STARTUP_TIMEOUT=240 make dev`처럼 게이트웨이 대기 시간을 늘립니다(기본 30초).
- 모델 자격 증명을 넣은 뒤 `make doctor`를 돌리세요. 자리표시자 API 키를 “미완성 설정”으로 잡아 줍니다.

### ④ 첫 접속과 관리자 계정

처음 띄우면 계정이 하나도 없습니다. `/setup`에서 첫 관리자 계정을 만드세요. **루프백이 아닌 곳에 노출할 배포라면 호스트가 닿기 전에 이 단계를 먼저 끝내야 합니다.** 로그인은 로컬 계정(생성·비밀번호 변경은 8자 이상, 로그인은 6자 이상)이고, `main`(2.3.0-dev) 문서에는 OIDC/SSO 로그인과 관리자 계정 정지·복원(`Settings → Users`)도 들어 있습니다. 브라우저 세션은 `HttpOnly` 쿠키이고, HTTPS나 localhost에서만 “로그인 유지”가 세션을 연장합니다.

### ⑤ 모델·프로바이더 연결

설치 마법사에는 LLM 프로바이더 프리셋이 **28종**(`main` 기준, `v2.2.0` 태그는 25종) 있습니다.

- **글로벌**: OpenAI, OpenAI Responses API, Anthropic, Google Gemini, Gemini OpenAI 호환, DeepSeek, Moonshot Kimi, MiniMax·MiniMax CN, Z.AI GLM-5.3-Flash, Xiaomi MiMo, Novita AI, OpenRouter, OrcaRouter, Opper, NVIDIA NIM, API Route
- **ByteDance 계열**: BytePlus Agent Plan, Volcengine Doubao, Volcengine Coding Plan
- **로컬·셀프호스트**: Ollama Qwen3, Ollama Gemma, vLLM, MindIE, Rapid-MLX(로컬)
- **구독 CLI·기타**: Codex CLI, Claude Code OAuth, Other OpenAI-compatible

설정 파일을 직접 쓰는 방법은 이렇습니다(`config.yaml`의 `models` 목록).

```yaml
models:
  - name: gpt-4o
    display_name: GPT-4o
    use: langchain_openai:ChatOpenAI
    model: gpt-4o
    api_key: $OPENAI_API_KEY

  - name: qwen3-32b-vllm
    display_name: Qwen3 32B (vLLM)
    use: deerflow.models.vllm_provider:VllmChatModel
    model: Qwen/Qwen3-32B
    api_key: $VLLM_API_KEY
    base_url: http://localhost:8000/v1
```

- OpenAI 모델을 `/v1/responses`로 돌리려면 `langchain_openai:ChatOpenAI`에 `use_responses_api: true`, `output_version: responses/v1`을 붙입니다. OpenRouter 같은 호환 게이트웨이는 `base_url`만 더하면 됩니다.
- 관리자는 `Settings → Models`에서 공유 모델을 관리합니다. 암호화 카탈로그와 로컬 암호화 키가 `$DEER_FLOW_HOME/managed-models/`에 저장되니 디렉터리째 백업하세요(키를 잃으면 복원만이 답입니다). 모델 선택창의 별표(즐겨찾기)는 브라우저별로 저장됩니다.
- **웹 검색**은 13종(`v2.2.0`은 12종)입니다: DuckDuckGo(무료, 키 불필요), Tavily(권장, 무료 티어), InfoQuest, Exa, Firecrawl, fastCRW, Brave Search, Serply, Sofya, GroundRoute, Webz.io News Search, You.com, SpecStream. **웹 페이지 가져오기**는 10종(`v2.2.0`은 9종)입니다: Jina AI Reader(키 없이도 낮은 속도 제한으로 동작), Exa, InfoQuest, Firecrawl, GroundRoute, fastCRW, Sofya, Unbrowse, Crawl4AI, SpecStream. 키는 `.env`에 둡니다(`SERPER_API_KEY`, `EXA_API_KEY`, `TAVILY_API_KEY`, `JINA_API_KEY`, `INFOQUEST_API_KEY` …).
- 모델은 길게 물고 늘어지는 작업을 잘하려면 **긴 문맥(100k+ 토큰) · 추론 · 멀티모달 · 강한 툴 호출**을 갖춘 것이 좋다고 README가 안내합니다.

### ⑥ 대화에서 바로 쓰는 기능

- **스레드·스트리밍·아티팩트**: 대화마다 스레드가 생기고, 응답은 SSE로 흐르며, 생성 파일·할 일 목록·목표 상태가 함께 갱신됩니다. `Steps` 패널에서 툴 호출 과정을 봅니다.
- **슬래시 명령**: `/goal`(스레드 단위 완료 조건)과 `/compact`(수동 컨텍스트 압축)가 기본입니다. v2.2.0부터 슬래시 메뉴가 이 둘로 줄었고, 스킬은 입력창에서 `@`로 인라인 참조합니다.
- **컨텍스트 관리**: 세션 목표, 수동 압축, 컨텍스트 엔지니어링, 작업 노트, 증거 기반 결정 문서가 있습니다. v2.2.0 이후 `main`에는 컴포저 옆에 컨텍스트 사용량 링을 보여 주는 기능도 추가됐습니다.
- **프로젝트**: 지침, 프로젝트 메모리(규칙 변경은 소유자 검토 큐), 문서 선반, 휴지통.
- **워크스페이스**: 토큰 사용량 대시보드, 채팅 아카이브, 대화·메시지 검색, 사이드바 메뉴 정리.
- **터미널 TUI**: `uv pip install 'deerflow-harness[tui]'` 후 `deerflow`를 실행하면 게이트웨이·프런트엔드·nginx·Docker 없이 `DeerFlowClient` 위에서 돕니다. `deerflow --print "summarize this repo"`(한 번 실행), `deerflow --json "hello"`(NDJSON StreamEvents), `--continue`·`--resume THREAD`도 됩니다.
- **API·자동화**: REST는 `/api/*`, LangGraph 호환은 `/api/langgraph/*`입니다. 개인 액세스 토큰은 `POST /api/v1/auth/pats`로 만들고 `dfp_...` 원문은 한 번만 보이며 저장소엔 SHA-256 다이제스트만 남습니다. 토큰은 소유자 신원을 쓰고 스코프로 권한을 좁히며, 허용 목록 라우트(스레드·실행·프로젝트 등)만 호출할 수 있습니다. PAT는 SQLite나 PostgreSQL이 필요합니다.
- **임베디드 Python 클라이언트**: `from deerflow.client import DeerFlowClient`로 HTTP 서비스 없이 같은 실행 생명주기를 코드에서 돌립니다.
- **관측**: LangSmith·Langfuse·Monocle을 콜백으로 붙일 수 있습니다.

### ⑦ IM 채널로 연결하기

| 채널 | 전송 방식 |
| :--- | :--- |
| Telegram | Bot API 롱폴링(쉬움) |
| Slack | Socket Mode |
| Feishu / Lark | WebSocket |
| WeChat | Tencent iLink 롱폴링 |
| WeCom | WebSocket |
| QQ | WebSocket(텍스트 전용 C2C·그룹 @멘션) |
| DingTalk | Stream Push(WebSocket) |
| Buzz | Nostr 릴레이(WebSocket, NIP-42) |
| GitHub | 웹훅 기반 이벤트 에이전트 |

- 채널은 설정하면 자동으로 시작되고 **공개 IP가 필요 없습니다**.
- `channel_connections`를 켜면 로그인 사용자가 사이드바나 `Settings > Channels`에서 자기 텔레그램·슬랙·디스코드·Feishu/Lark·딩톡·위챗·WeCom·QQ·Buzz 봇을 바인드합니다. 봇 자격 증명은 `DEER_FLOW_CREDENTIALS_KEY`로 암호화해 DB에 저장됩니다.
- 채널 명령: `/new`, `/status`, `/models`, `/model`, `/memory`, `/agent list`, `/agent use`, `/help`.
- QQ·디스코드·Buzz는 선택 의존성이라 `make setup`에서 고르거나 `UV_EXTRAS`에 넣어야 합니다.

### ⑧ 예약 작업

`/workspace/scheduled-tasks`에서 1회·cron·종료 시각을 넣습니다. 폼은 게이트웨이 기준 다음 실행 시각(선택 시간대와 UTC)을 미리 보여 주고, 브라우저 시간대가 다르면 그것도 함께 보여 줍니다. 스케줄러는 `config.yaml`의 `scheduler.enabled`로 켜고, 비대화형 실행은 `ask_clarification`을 버립니다. v2.2.0부터는 대화에서도 스케줄을 만들고 관리하며, `scheduler.max_concurrent_runs_per_user`(기본 2)로 소유자별 동시 실행을 제한합니다. 실행 한도는 `scheduler.recursion_limit`으로 따로 잡습니다.

### ⑨ 운영 배포: Docker 프로덕션·Helm·멀티 게이트웨이

```bash
make up         # 이미지 빌드 + 프로덕션 서비스 시작(게이트웨이 /health/ready 통과까지 대기)
make prod-logs  # 프로덕션 컨테이너 로그
make down       # 중지·제거
```

- **Helm 차트**는 `deploy/helm/deer-flow/`에 있습니다(차트/appVersion 2.3.0-dev). 게이트웨이·프런트엔드·nginx·프로비저너·PostgreSQL·Redis·PVC·잉그레스·PodDisruptionBudget을 템플릿으로 제공합니다.
- **단일 호스트 번들 PostgreSQL**은 `.env`에 `DEER_FLOW_COMPOSE_POSTGRES=1`과 비밀번호를 넣어 씁니다. 영속 배포라면 `database.backend`를 `sqlite`나 `postgres`로 두세요.
- **멀티 인스턴스**: 기본은 게이트웨이 단일 워커(`GATEWAY_WORKERS=1`)입니다. 워커를 늘리거나 Kubernetes 레플리카를 여러 개 두려면 PostgreSQL, Redis 스트림 브리지(`stream_bridge.type: redis`), `run_ownership.heartbeat_enabled: true`, `run_events.backend: db`, 공유 `DEER_FLOW_CREDENTIALS_KEY`가 필요하고, K8s에서는 `deployment.multi_instance: true`(또는 `DEER_FLOW_MULTI_INSTANCE=1`)를 선언해야 기동 게이트가 같은 전제를 검사합니다. 로컬에서 두 게이트웨이를 맛보려면 `make dev-multi`·`make dev-multi-check`·`make dev-multi-down`.
- **nightly**: `make docker-start-nightly`는 업스트림 nightly 이미지를 받아 띄웁니다(프로덕션용 아님).
- 리버스 프록시 뒤에 둘 때는 바깥 프록시가 `Forwarded`·`X-Forwarded-*`를 덮어쓰거나 지워야 하고, 분리된 오리진이면 `GATEWAY_CORS_ORIGINS`에 정확한 오리진을 넣습니다. 로그인 실패 잠금은 `auth.local.max_login_attempts`·`lockout_seconds`(기본 저장소는 SQLite/Postgres 공유 테이블)로 조절합니다.

### ⑩ 업그레이드와 진단

```bash
# 설정 파일(config.yaml·.env·extensions_config.json)은 그대로 두고
make docker-stop        # 또는 make down / make stop
git pull --ff-only
make config-upgrade     # 새 버전이 설정 변경을 요구할 때
make docker-start       # 같은 모드로 다시 시작

make doctor             # 설정 점검(자리표시자 키 등)
make support-bundle     # 진단용 번들
```

일상적인 소스 업그레이드에서는 `make config`나 `make docker-init`을 다시 돌리지 않습니다. `config.yaml`은 백엔드가 다음 설정 접근 때 자동으로 다시 읽지만, `sandbox.use` 변경은 게이트웨이 재시작이 필요하고, `database.checkpoint_channel_mode`·`checkpoint_delta.snapshot_frequency`는 프로세스가 처음 에이전트를 조립할 때 고정됩니다.

### ⑪ 확장: 익스텐션·MCP·스킬

- **익스텐션**: `make extension-install SOURCE="deerflow-extension-workflows==0.4.0"`처럼 설치합니다. 에이전트 팀 익스텐션은 [deer-flow/deerflow-extension-agent-teams](https://github.com/deer-flow/deerflow-extension-agent-teams), 스크립트 워크플로는 [deer-flow/deerflow-extension-workflows](https://github.com/deer-flow/deerflow-extension-workflows)에 있습니다. `make extension-list`·`extension-enable`·`extension-disable`·`extension-remove`도 있습니다.
- **MCP**: `extensions_config.json`에 MCP 서버를 등록하고, `mcp_agent_auth`로 사용자별 인증을 붙입니다. 게이트웨이 관리자가 stdio MCP 서버를 등록할 수 있으므로 명령 목록은 `npx`·`uvx` 허용 목록(`DEER_FLOW_MCP_STDIO_COMMAND_ALLOWLIST`)으로 좁혀 두었습니다.
- **스킬**: `Capability Center`에서 `Plugins`(MCP·Lark/Feishu 통합)와 `Skills`를 관리합니다. `skill-creator`로 새 스킬을 만들고 `skill-reviewer`로 품질을 검토하며, `My skills → View details → Export`로 `.skill` 아카이브를 내려받습니다. 커뮤니티 탭에서 `.skill` 가져오기도 됩니다.

## 보안 · 운영 시 꼭 챙길 주의사항

### 1. 기본값은 ‘루프백 전용’ — 바깥에 열기 전에 읽어야 할 문서가 있습니다

- 보안 문서(`docs/guide/security.md`)는 DeerFlow가 “기본적으로 **로컬 신뢰 환경(127.0.0.1 루프백으로만 접근)** 에 배포되도록 설계”됐다고 적습니다. Docker 스택은 `127.0.0.1:2026`에만 게시하고, 로컬 `make dev`·`make start`도 nginx·게이트웨이·프런트엔드를 루프백에 바인드합니다. 다른 머신에서 접근하려면 `.env`에 `BIND_HOST=0.0.0.0`을 주어야 하는데, 로컬 실행에서는 이 값이 nginx(2026)에만 적용되고 게이트웨이·프런트엔드는 계속 루프백 뒤에 있습니다.
- README 경고: **“DeerFlow can execute commands and read and write files. It is designed to run in a local trusted environment, and a Gateway admin account is equivalent to code execution on the host.”**
- LAN·퍼블릭 클라우드·다중 엔드포인트에 노출하려면: **IP 허용 목록**(iptables 또는 하드웨어 방화벽·ACL), **인증 게이트웨이**(nginx 등에서 강한 사전 인증), **네트워크 격리**(전용 VLAN), **최신 보안 업데이트 유지**, 선택 기능인 Computer Use의 격리 요건을 먼저 갖추라고 권고합니다.
- 노출 배포라면 **첫 실행 직후 `/setup`으로 관리자 계정을 만드세요.** 계정이 없는 새 인스턴스를 그대로 열어 두면 안 됩니다.

### 2. 에이전트는 셸과 파일을 만집니다 — 샌드박스 격리 모델을 먼저 정하세요

- **로컬 워크스페이스**(`LocalSandboxProvider`)는 파일 도구 전용이고, Bash가 필요하면 격리된 샌드박스 프로바이더로 바꾸라고 안내합니다. `allow_host_bash: true`로 호스트 Bash를 허용한 설정도 로컬 프로바이더에서 마이그레이션 경고를 남깁니다. 빈 값·알 수 없는 `sandbox.use`는 **fail-closed**로 Bash를 막습니다.
- **Docker 샌드박스(AIO)와 프로비저너의 차이가 큽니다.** `AioSandboxProvider`에서 `provisioner_url`을 비워 두면 Docker Compose가 **Docker 소켓 오버레이**를 켜고, 이는 게이트웨이 호스트에 **루트에 준하는 Docker 접근**을 준다는 뜻입니다. 더 강한 격리가 필요하면 `sandbox.provisioner_url: http://provisioner:8002`와 `PROVISIONER_API_KEY`로 프로비저너 모드를 쓰세요(프로비저너는 키가 없거나 틀리면 모든 `/api/*`에 401). `sandbox.use`를 바꾸면 게이트웨이를 재시작해야 합니다.
- 클라우드 샌드박스(BytePlus veFaaS, E2B, OpenSandbox, boxd, Tenki)는 각각 자체 자격 증명·과금·격리 모델을 가집니다.
- 스레드 격리: 대화마다 `backend/.deer-flow/threads/{thread_id}/` 아래 데이터 디렉터리가 분리되고 업로드는 경로 순회를 검사하며 `.upload-*.part`로 먼저 쓴 뒤 원자적으로 바꿉니다. v2.2.0은 Windows 예약 장치 이름·동명 업로드·마크다운 동반 파일 덮어쓰기까지 조였습니다.

### 3. 런타임 도구 승인(HITL)은 기본 꺼짐입니다

- README가 경고합니다. **“Runtime tool approval is disabled by default. The Gateway warns at startup when it is disabled.”** 꺼져 있으면 툴 호출이 사람 검토 없이 실행되고 게이트웨이 시작 시 경고 로그가 남습니다.
- `hitl_approval.enabled`를 켜면 모드를 고를 수 있습니다: **Ask**(실행 전 완전한 작업을 보여 주고 승인), **Auto**(툴 없는 별도 심사 호출로 위험·권한을 판단해 불확실할 때만 사람에게), **Full**(운영자 정책 안에서 개별 검토 생략). `hitl_approval.allowed_modes`와 `always_ask_tools`로 범위를 정합니다.
- 승인 카드는 허용·거부·인자 편집과 대화 단위 정확한 작업 허가(툴 권한에서 취소 가능)를 지원하고, 루트 승인은 체크포인트로 재시작을 견딥니다. 다만 **무인 실행(예약 작업·IM·웹훅)은 사람을 기다릴 수 없습니다.** 어떤 툴을 무인에 허용할지 정책으로 정해야 합니다.
- Computer Use(선택)는 세션 동의와 호스트 드라이버 설치에 HITL(`always_ask_tools`)을 요구합니다. `computer_type_secret` 툴은 비밀 값을 인자·승인 카드·툴 메시지·체크포인트·가드레일 입력·추적·로그에서 빼지만, **스크린샷에는 비밀이 보일 수 있고** 마스킹은 현재 비밀 값의 정확히 같은 문자열만 지웁니다.

### 4. 자격 증명은 암호화해 저장하되, 키를 잃으면 읽을 수 없습니다

- `DEER_FLOW_CREDENTIALS_KEY`는 저장 자격 증명(IM 채널 자격·MCP OAuth 리프레시 토큰)의 저장 시 암호화 키(Fernet)이고, 쉼표로 여러 개를 두어 로테이션합니다. 지정하지 않으면 단일 인스턴스가 `DEER_FLOW_HOME/.credentials_key`를 생성하고 `make up`은 같은 파일을 유지합니다. 인스턴스들이 `DEER_FLOW_HOME`을 공유하지 않으면 모두 같은 값을 지정해야 합니다. **백업하세요 — 잃으면 저장한 자격 증명을 읽을 수 없습니다.**
- `Settings → Models`의 관리 모델 카탈로그도 `$DEER_FLOW_HOME/managed-models/`에 로컬 암호화 키와 함께 저장되므로 디렉터리째 백업하고 파일시스템 접근을 제한하세요. 카탈로그를 복호화하지 못하면 덮어쓰지 않고 읽기·쓰기 실패로 끝납니다.
- `.env`의 프로바이더 키는 gitignore 대상이고, 체크아웃에서 빌드한 이미지는 `.dockerignore` 덕분에 `config.yaml`·`.env`·자격 증명 파일을 담지 않습니다.
- PAT(`dfp_...`)는 원문이 한 번만 표시되고 SHA-256 다이제스트만 저장됩니다. 폐기는 다음 요청부터 적용되고, 스코프로 권한을 좁힙니다.
- 채널 자격 증명은 v2.2.0부터 `channel_runtime_configs` 테이블에 암호화 저장됩니다. **다운그레이드하면 UI에서 봇을 다시 입력해야 합니다.**

### 5. 프롬프트 인젝션과 외부 입력

- v2.2.0은 외부에서 들어온 `system`·`developer` 역할 메시지를 HTTP 400으로 거부합니다. 다만 이 검사는 **새 주입만 막고 기존 체크포인트를 고쳐 쓰지 않습니다.** 옛 버전이 주입된 시스템 메시지를 받아들였다면 새 스레드를 쓰거나 운영자가 상태를 검토·정리해야 합니다. **서비스를 재시작해도 저장된 지시는 사라지지 않고, 옛 체크포인트를 복원하면 다시 살아납니다.**
- 웹 페이지·첨부 파일·IM 메시지는 모두 신뢰할 수 없는 입력입니다. 에이전트가 셸과 파일을 다루는 만큼, 프롬프트 인젝션 방어는 “가드레일 + 샌드박스 + 도구 승인 + 네트워크 격리”를 겹쳐야 합니다.
- v2.2.0의 fail-closed 기본값: 위임된 `web_fetch`·`web_capture` 백엔드가 루프백·사설 기본 주소를 거부, SSRF 가드가 CGNAT `100.64.0.0/10` 거부(테일넷은 `allow_private_addresses: true`), Slack·DingTalk·QQ·Telegram의 `allowed_users` 파싱 실패 시 **모두 거부**.
- stdio MCP 허용 목록(`npx`·`uvx`)은 “방어 심화(defense in depth)”이지 경계가 아닙니다. 문서 스스로 **“게이트웨이 관리자를 호스트 코드 실행과 동등하게 다루라”**고 적습니다.

### 6. 비용 — 모델·검색·클라우드 샌드박스가 각각 청구됩니다

- DeerFlow 자체는 MIT 무료 오픈소스이고, 비용은 연결한 LLM 프로바이더에서 나옵니다. 저장소 소개 그대로 “몇 분에서 몇 시간” 걸리는 작업을 맡기는 하네스라, 딥 리서치 루프·서브에이전트 배치·긴 컨텍스트가 모델 호출을 빠르게 늘립니다. 실행 한도는 `lead_agent.max_turns`(기본 50), `recursion_limit`(기본 100, 상한 `max_recursion_limit` 1000), `subagents.max_total_per_run`, `scheduler.recursion_limit`으로 잡습니다.
- **웹 검색·가져오기 API 키**(Exa·Tavily·Firecrawl·Serper·Jina·InfoQuest 등)는 별도 과금입니다. DuckDuckGo는 키 없이 무료입니다.
- **클라우드 샌드박스**(E2B·boxd·BytePlus veFaaS·Tenki)와 이미지·영상 생성 프로바이더(BytePlus Agent Plan의 Seedream·Seedance 등)도 각각 별도 계정·과금입니다.
- **예약 작업은 무인으로 돈다는 점**을 잊지 마세요. 소유자별 동시 실행 상한(기본 2)이 있지만, 목표·중지 조건·모델을 정하지 않으면 조용히 비용이 쌓입니다.

### 7. 빠른 릴리스 속도와 버전 고정

- `v2.2.0`은 2026-11-04 공개이고, `main`은 `2.3.0-dev`로 **1,112커밋 앞서** 있습니다(`CHANGELOG.md` Unreleased 구간이 7,500줄 이상). `v2.2.0`의 Breaking changes는 위에 정리한 것만으로도 열 가지가 넘으니, 업그레이드 전에 릴리스 노트와 CHANGELOG를 읽고 `make config-upgrade`를 함께 돌려야 합니다.
- `SECURITY.md`는 아직 “공식 릴리스가 없다”는 옛 문구를 달고 있지만 릴리스는 3개가 있고, 취약점 신고는 [저장소 보안 페이지](https://github.com/bytedance/deer-flow/security)로 안내합니다. 2026-12-29 기준 공개된 보안 권고(security advisories)는 없습니다.
- nightly 이미지(`make docker-start-nightly`)는 최신이지만 프로덕션용이 아닙니다. 태그(`v2.2.0`)를 고정하고, 소스 업그레이드는 `git pull --ff-only` 뒤 `make config-upgrade` 순서로 하세요.
- 저장소가 큽니다(약 132.8 MB, 파일 5,490개). Docker 빌드는 업스트림 `uv` 인덱스를 기본으로 하고 `uv.lock`이 `pypi.org/simple`을 고정하므로, 미러를 쓰려면 `UV_INDEX_URL`을 그대로 두거나 락을 다시 만들어야 합니다.

### 8. 유지보수 계열과 제휴(중립성)

- ByteDance 소유 저장소이고, README에는 **BytePlus Agent Plan**·**InfoQuest** 소개 섹션과 `utm_campaign=deer_flow`가 붙은 링크가 들어 있습니다. 설치 마법사의 프로바이더 목록도 BytePlus·Volcengine이 앞에 옵니다. 기능상 자유롭게 다른 프로바이더를 고를 수 있지만, 기본값이 무엇을 권하는지는 알고 고르는 편이 좋습니다. 자매 프로젝트로 에이전트 하네스 디버깅 데스크톱 도구 [LLM Space](https://github.com/deer-flow/llm-space)도 함께 공개돼 있습니다.
- 공식 사이트의 데모 사례는 로그인 없이 열람 가능한 허용 목록 읽기 전용 쇼케이스로 열립니다.

### 9. 운영 한계(멀티 인스턴스·플랫폼)

- 게이트웨이는 기본 단일 워커(`GATEWAY_WORKERS=1`)이고, 실행 태스크를 프로세스 메모리에 들고 있습니다. 워커·레플리카를 늘리려면 PostgreSQL + Redis 스트림 브리지 + 소유권 하트비트 + DB 이벤트 + 공유 암호화 키가 모두 필요합니다. 하나라도 빠지면 기동 게이트가 거부합니다.
- 개인 액세스 토큰은 SQLite나 PostgreSQL이 필요하고, 메모리 백엔드(`database.backend: memory`)에서는 `load_memory_sample.py --all-users` 같은 일부 도구가 거부됩니다.
- 웹 UI 언어는 `en-US`와 `zh-CN` 두 가지입니다(README는 한국어 포함 7개 언어 번역 제공). 응답 언어는 `Settings > Appearance > Language`에서 고른 선호 언어를 따르고, 예약 실행·MCP 작업 알림 실행은 이 설정을 물려받지 않고 메시지 언어로 추론합니다.
- IM 채널은 GitHub을 제외하면 리더 리스(`channels.leader_lease`)가 필요하고, 텔레그램 외 다수 채널은 봇 토큰·앱 자격을 각 플랫폼에서 발급받아야 합니다.

## 오늘의 실무 포인트 (인사이트)

**1. ‘프레임워크’를 버리고 ‘하네스’를 택한 재작성.** DeerFlow 1.x는 딥 리서치 프레임워크였습니다. v2는 그 코드를 하나도 쓰지 않고 처음부터 다시 썼습니다. 이유는 README에 그대로 적혀 있습니다 — 사용자들이 리서치 밖에서 데이터 파이프라인·슬라이드·대시보드·콘텐츠 워크플로에 쓰기 시작했고, 그것은 “리서치 도구”가 아니라 “에이전트가 일을 끝내게 하는 런타임”의 문제였다는 것입니다. 에이전트 제품을 만든다면 먼저 물어야 할 질문(“모델이 아니라 무엇이 일을 끝내게 하는가”)에 대한 좋은 사례입니다.

**2. 네트워크 경계를 코드가 아니라 테스트로 고정한다.** Nginx(2026)만 공개하고 게이트웨이(8001)는 절대 게시하지 않습니다. Compose의 `ports`는 `127.0.0.1` 바인드를 명시해야 하고, 그것을 `test_compose_default_bind_host.py`와 `test_local_dev_loopback_bind.py`가 CI에서 검사합니다. v2.2.0은 여기서 한 걸음 더 나아가 로컬 개발까지 루프백으로 바꿨습니다. 보안 기본값은 문서가 아니라 테스트가 지켜야 오래갑니다.

**3. ‘로컬 신뢰 환경’이라는 전제를 숨기지 않는다.** 보안 문서는 첫 문단에서 “부적절한 배포는 보안 위험을 만든다”고 말하고, 게이트웨이 관리자 = 호스트 코드 실행, 외부 `system` 역할 거부, HITL 기본 꺼짐(기동 시 경고)을 모두 문서에 드러냅니다. 도구를 평가할 때 기능 목록보다 이 ‘전제와 한계’가 먼저 읽히는 프로젝트는 신뢰도가 다릅니다.

**4. 격리는 ‘단계’로 설계돼 있다.** 로컬(파일 도구만) → Docker(AIO) → Kubernetes 프로비저너 → 클라우드(E2B·veFaaS·OpenSandbox·boxd·Tenki). 그리고 Docker 소켓 오버레이(루트급)와 프로비저너 모드(API 키 인증)를 문서가 분명히 구분합니다. “어디까지 격리할지”를 비용과 함께 고르게 해 주는 이 계단식 설계는 사내 에이전트 플랫폼을 만들 때 그대로 참고할 만합니다.

**5. 무인 실행과 승인의 긴장.** HITL은 기본 꺼짐이지만 예약 작업·IM·웹훅 같은 무인 실행은 사람을 기다릴 수 없습니다. 그래서 `hitl_approval.allowed_modes`·`always_ask_tools`·IM `allowed_users`(fail-closed)·SSRF 가드(CGNAT 차단)·stdio MCP 허용 목록처럼 “사람이 없는 곳에서의 경계”를 따로 둡니다. 자동화를 늘릴수록 승인 정책은 대화형이 아니라 정책 파일로 관리해야 한다는 뜻입니다.

**6. 오래 걸리는 작업을 위한 작은 장치들.** 리드 에이전트의 8단계 미들웨어 체인, 스레드 단위 `/goal` 완료 조건, `/compact`와 요약 미들웨어, DeerMem(디바운스 30초·사실 100개·신뢰도 0.7·90일 지연 정리), 서브에이전트 배치와 항목별 검토, `main`의 루프 감지(핑퐁·지터 정체)와 컨텍스트 예산 가드, 모델 폴백 체인, 토큰 사용량 대시보드까지 — “몇 시간짜리 작업”이 실패하지 않게 만드는 부품이 문서와 코드에 함께 공개돼 있습니다. 사내 하네스를 직접 만들 계획이라면 설계 참고서로 값어치가 큽니다.

**7. 거대하지만 리듬이 빠르다 — 도입은 태그로, 변경은 CHANGELOG로.** 별 87k, 기여자 이름 있는 계정 457개, 열린 이슈 676 + 열린 PR 557, `main` 누적 커밋 5,680개. `v2.2.0` 공개 이후에도 `main`은 1,112커밋 전진했습니다. 프로덕션 도입이라면 `v2.2.0` 태그(또는 nightly가 아닌 정식 릴리스)로 고정하고, Breaking changes와 `make config-upgrade`를 업그레이드 절차에 넣는 것이 현실적입니다.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요? 라이선스는요?

DeerFlow 자체는 **MIT** 라이선스의 무료 오픈소스입니다. 비용은 연결한 LLM 프로바이더와 웹 검색·클라우드 샌드박스 같은 외부 서비스 계정에 청구됩니다.

### Q. 어떤 모델을 쓸 수 있나요? 로컬 LLM도 되나요?

OpenAI 호환 API를 구현한 LLM이면 됩니다. 설치 마법사에 28개 프리셋이 있고(OpenAI·Anthropic·Google Gemini·DeepSeek·Moonshot Kimi·MiniMax·Z.AI·Xiaomi MiMo·NVIDIA NIM·OpenRouter·Ollama·vLLM·MindIE·Rapid-MLX·Codex CLI·Claude Code OAuth 등), `config.yaml`의 `models`에 직접 적어도 됩니다. Ollama·vLLM 같은 로컬 서버를 `base_url`로 붙일 수 있습니다.

### Q. 최소 사양은 얼마인가요?

로컬 평가·`make dev`는 4 vCPU·8 GB RAM·20 GB SSD에서 시작하고 권장은 8 vCPU·16 GB입니다. Docker 개발은 4/8/25(권장 8/16), 상시 서버(`make up`)는 8/16/40(권장 16/32)입니다. 2 vCPU·4 GB는 보통 부족합니다. 로컬 LLM을 함께 돌린다면 그 몫은 따로 잡아야 합니다.

### Q. Docker가 꼭 필요한가요?

로컬 개발(`make check` → `make install` → `make dev`)은 Node.js 22+·pnpm·uv·nginx만 있으면 됩니다. Docker 경로는 샌드박스 실행과 운영 배포를 위해 권장됩니다. Docker는 Docker Engine/Desktop과 **Docker Compose v2.24+**가 필요합니다.

### Q. 설치·실행은 얼마나 걸리나요?

`make setup` 대화형 마법사가 약 2분이고, Docker는 `make docker-init`(샌드박스 이미지 한 번 받기) → `make docker-start`, 로컬은 `make install` → `make dev`입니다. 둘 다 브라우저에서 `http://localhost:2026`을 엽니다. 첫 접속 후 `/setup`에서 관리자 계정을 만드세요.

### Q. 한국어로 쓸 수 있나요?

응답 언어는 `Settings > Appearance > Language`에서 고른 선호 언어를 따릅니다(명시적 요청이 우선). 다만 웹 UI 번역은 현재 `en-US`와 `zh-CN` 두 가지이고, README는 한국어를 포함한 7개 언어 번역이 있습니다.

### Q. 웹 검색은 어떻게 붙이나요?

`make setup`에서 웹 검색 프로바이더를 고르거나 `.env`에 키를 넣습니다. 검색 13종(DuckDuckGo 무료·Tavily·InfoQuest·Exa·Firecrawl·fastCRW·Brave Search·Serply·Sofya·GroundRoute·Webz.io·You.com·SpecStream)과 페이지 가져오기 10종(Jina AI Reader·Exa·InfoQuest·Firecrawl·GroundRoute·fastCRW·Sofya·Unbrowse·Crawl4AI·SpecStream)이 있습니다.

### Q. 매일 아침 뉴스 요약 같은 예약 작업을 돌릴 수 있나요?

네. `/workspace/scheduled-tasks`에서 1회·cron·종료 시각을 정하고 시간대별 다음 실행 시각을 미리 확인합니다. v2.2.0부터 실행별 목표·중지 조건·안전 상한을 붙일 수 있고, 소유자별 동시 실행은 기본 2개로 제한됩니다(`scheduler.max_concurrent_runs_per_user`).

### Q. 슬랙이나 텔레그램에서 쓸 수 있나요?

네. 텔레그램·슬랙·Feishu/Lark·디스코드·딩톡·위챗·WeCom·QQ·Buzz 채널이 있고, 공개 IP 없이 롱폴링·WebSocket·Socket Mode로 붙습니다. `channel_connections`를 켜면 로그인 사용자가 자기 봇을 웹 UI에서 연결합니다.

### Q. 인터넷에 노출해도 되나요?

기본은 루프백 전용이고, 노출은 권장하지 않습니다. 꼭 필요하면 `BIND_HOST=0.0.0.0` 등으로 열기 전에 IP 허용 목록, 인증 게이트웨이, 네트워크 격리(VLAN), 최신 업데이트, 첫 실행 `/setup` 관리자 생성을 먼저 끝내세요. 게이트웨이 관리자 계정은 호스트 코드 실행과 같다고 봐야 합니다.

### Q. 에이전트가 승인 없이 명령을 실행하나요?

런타임 도구 승인(HITL)은 기본으로 꺼져 있고 게이트웨이가 시작 시 경고를 남깁니다. `hitl_approval.enabled`를 켜고 Ask·Auto·Full 모드와 `always_ask_tools`를 정하세요. 샌드박스 격리(Docker·K8s·클라우드)와 같이 쓰는 것이 전제입니다.

### Q. 다른 프로그램에서 API로 호출할 수 있나요?

네. REST는 `/api/*`, LangGraph 호환은 `/api/langgraph/*`이고, 개인 액세스 토큰(`dfp_...`)을 `Authorization: Bearer`로 보냅니다. Python에서는 `DeerFlowClient`로 임베디드로 돌리고, 터미널에서는 `deerflow --print "..."`나 `--json`으로 한 번씩 실행합니다.

### Q. 어떤 버전을 골라야 하나요?

정식 설치는 **`v2.2.0`** 태그입니다. `main`은 `2.3.0-dev`로 1,112커밋 앞서 있고 CHANGELOG Unreleased 구간이 계속 커지므로, 새 기능이 꼭 필요하지 않다면 태그를 고정하고 업그레이드 시 Breaking changes와 `make config-upgrade`를 확인하세요.

### Q. 아쉬운 점이나 한계는 무엇인가요?

- 기본 보안 모델이 “로컬 신뢰 환경”이라, 여러 사람이 쓰는 서비스로 만들려면 인증·네트워크·격리 작업을 직접 얹어야 합니다.
- HITL이 기본 꺼짐이고 무인 실행은 승인을 기다릴 수 없어, 정책 설계를 소홀히 하면 위험합니다.
- Docker 소켓 오버레이(프로비저너 미사용 시)는 호스트 루트급 접근을 줍니다.
- `main`이 `v2.2.0`보다 1,112커밋 앞서 있어 문서·코드·릴리스 간 차이가 큽니다. 웹 UI 번역은 영어·중국어 두 가지입니다.
- 저장소와 기능 범위가 매우 커서(파일 5,490개, CHANGELOG 1.6 MB) 처음 읽는 사람에게는 학습 곡선이 있습니다.

## 원문 및 관련 링크

- GitHub 저장소: [https://github.com/bytedance/deer-flow](https://github.com/bytedance/deer-flow) · 공식 사이트 [deerflow.tech](https://deerflow.tech) · 자매 프로젝트 [LLM Space](https://github.com/deer-flow/llm-space)
- 아래 문서 링크는 `main`(2.3.0-dev) 기준입니다. `v2.2.0` 태그에는 `docs/guide/` 가이드가 아직 분리되지 않아 대부분의 내용이 README 한 파일(4,081줄, 약 365 KB)에 모여 있습니다.
- 문서: [README.md](https://github.com/bytedance/deer-flow/blob/main/README.md) · [한국어 README](https://github.com/bytedance/deer-flow/blob/main/README_ko.md) · [아키텍처 개요](https://github.com/bytedance/deer-flow/blob/main/docs/ARCHITECTURE.md) · [보안 안내](https://github.com/bytedance/deer-flow/blob/main/docs/guide/security.md) · [배포·실행 가이드](https://github.com/bytedance/deer-flow/blob/main/docs/guide/deployment.md) · [설정 가이드](https://github.com/bytedance/deer-flow/blob/main/docs/guide/configuration.md) · [샌드박스](https://github.com/bytedance/deer-flow/blob/main/docs/guide/sandbox.md) · [스킬·툴](https://github.com/bytedance/deer-flow/blob/main/docs/guide/skills-and-tools.md) · [장기 메모리](https://github.com/bytedance/deer-flow/blob/main/docs/guide/memory.md) · [예약 작업](https://github.com/bytedance/deer-flow/blob/main/docs/guide/scheduled-tasks.md) · [IM 채널](https://github.com/bytedance/deer-flow/blob/main/docs/guide/im-channels.md) · [서브에이전트](https://github.com/bytedance/deer-flow/blob/main/docs/guide/subagents.md) · [TUI](https://github.com/bytedance/deer-flow/blob/main/docs/guide/tui.md) · [`Install.md`](https://github.com/bytedance/deer-flow/blob/main/Install.md) · [`SECURITY.md`](https://github.com/bytedance/deer-flow/blob/main/SECURITY.md) · [`CHANGELOG.md`](https://github.com/bytedance/deer-flow/blob/main/CHANGELOG.md)
- 릴리스: [v2.2.0](https://github.com/bytedance/deer-flow/releases/tag/v2.2.0) · [v2.1.0](https://github.com/bytedance/deer-flow/releases/tag/v2.1.0) · [v2.0.0](https://github.com/bytedance/deer-flow/releases/tag/v2.0.0) · [전체 릴리스](https://github.com/bytedance/deer-flow/releases) · [v2.2.0...main 비교(1,112커밋)](https://github.com/bytedance/deer-flow/compare/v2.2.0...main) · [2.3.0 로드맵 이슈 #7884](https://github.com/bytedance/deer-flow/issues/7884) · [보안 신고 페이지](https://github.com/bytedance/deer-flow/security)
- 익스텐션: [deerflow-extension-agent-teams](https://github.com/deer-flow/deerflow-extension-agent-teams) · [deerflow-extension-workflows](https://github.com/deer-flow/deerflow-extension-workflows)
- 관련 글: [오픈소스 추천 카테고리](/category/github-picks/) · [openhackai/OpenHack — 소스 스캔·Docker 샌드박스 펜테스트 로컬 AI 보안 스캐너](/openhack-ai-security-scanner-pentest/) · [Thysrael/Horizon — 개인 AI 뉴스 레이더](/horizon-personal-ai-news-radar/) · [Alma — Claude Code·Codex를 채팅처럼 다루는 herdr GUI 에이전트 하네스](/alma-ai-agent-harness-herdr-gui/) · [mattpocock/skills — 실제 엔지니어링을 위한 에이전트 스킬 27종](/mattpocock-skills-for-real-engineers/) · [AnythingLLM — 내 문서와 로컬 LLM으로 만드는 AI 에이전트](/anything-llm-local-ai-rag-agent/) · [VoltAgent/claude-code-skills — 1,800+ 에이전트 스킬 디렉터리](/claude-code-skills-directory/) · [CoplayDev/unity-mcp — 자연어로 Unity 에디터를 다루는 MCP 브리지](/coplaydev-unity-mcp-bridge/)

> 기준: 저장소 메타데이터(별 87,119 · 포크 12,470 · 구독자 336 · `open_issues_count` 1,233 = 열린 이슈 676 + 열린 PR 557 · 이슈 누적 3,102 · PR 누적 6,568 · 기여자 REST API 이름 있는 계정 457개·익명 포함 836개 · 생성 2025-05-07 11:50 KST · 최근 푸시 2026-12-29 08:30 KST · 기본 브랜치 `main` · `main` 누적 커밋 5,680개 · 최신 커밋 `3c9fcc0` · 릴리스 3개·태그 12개 · 최신 릴리스 `v2.2.0` 2026-11-04 21:56 KST · `v2.1.0` 2026-09-24 19:40 KST · `v2.0.0` 2026-06-26 01:23 KST · 저장소 크기 135,959 KB · 파일 5,490개 · GitHub 언어 Python 48,565,602 B + TypeScript 8,670,897 B + MDX 1,701,389 B + Shell 275,657 B + HTML 192,257 B + CSS 91,779 B + JavaScript 88,789 B · MIT · `main` 버전 2.3.0-dev · `v2.2.0` 대비 1,112커밋 앞섬(6커밋 뒤) · Discussions 181 · 홈페이지 deerflow.tech · 조회 2026-12-29 10:00 KST GitHub API 기준). OpenGraph 카드(Contributors 830 · Issues 679 · Discussions 181 · Stars 87k · Forks 12k)는 스냅샷으로 실측과 차이가 있습니다.
