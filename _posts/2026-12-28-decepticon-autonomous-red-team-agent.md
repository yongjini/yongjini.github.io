---
layout: post
title: "[오픈소스 추천] Decepticon — 인가된 레드팀을 위한 자율 해킹 에이전트 (전문 에이전트 16종 · Kali 샌드박스 · RoE 기계 강제 · ★ 26k · Apache-2.0 · v2.2.2)"
description: "인가된 레드팀을 위한 자율 해킹 에이전트. 킬체인별 전문 에이전트, Kali 샌드박스 격리, RoE 기계 강제, XBOW 102/104(98.08%), 설치법과 v2.2.2·v3.0.0 로드맵, 텔레메트리·법적 주의점까지 정리합니다."
date: 2026-12-28 06:34:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "Decepticon", "레드티밍", "침투테스트", "AI보안", "자율에이전트"]
image:
  path: /images/decepticon-banner.png
  alt: "Decepticon 대표 배너 — 검은 배경에 돋보기로 벌레를 들여다보는 보라색 도마뱀 로고와 붉은 DECEPTICON 타이포그래피"
permalink: /decepticon-autonomous-red-team-agent/
---

"AI로 해킹한다"는 도구는 대부분 **nmap을 돌리고 리포트를 출력하는 데모**입니다. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)(이하 Decepticon)은 그 자리에서 자기 자신을 이렇게 소개합니다. **"AI + 해킹 공간에는 nmap 돌리고 리포트 찍는 데모가 넘친다. 이건 그게 아니다. Decepticon은 전문 자율 레드팀 에이전트다"** — 정찰, 초기 침투, 권한 상승, 횡이동, C2까지, 스캐너가 아니라 **실제 공격자처럼 공격 체인을 실행**한다고 말합니다.

저장소 설명은 한 줄로 **"Autonomous Hacking Agent for Red Team"** 입니다. 2025-06-06에 공개돼 2026-12-28 기준 GitHub 별(★) **26,015개**를 모았고, 주 언어는 **Python**, 라이선스는 **Apache-2.0**, 한국어 README(`README_KO.md`, 터키어 `README_TR.md` 포함)도 제공됩니다. 단순 채팅형 해킹 봇이 아니라 **터미널 CLI + Docker Compose 스택**으로, 오케스트레이터와 킬체인 단계별 전문 에이전트, 격리된 Kali 샌드박스, Neo4j 지식 그래프, 그리고 운영자가 승인한 **RoE(교전 규칙)의 기계 판독 강제**를 한 묶음으로 갖췄습니다. 동시에 이 글을 쓰는 지금 **Rust 이식과 Quantum Agent 런타임 전환(v3.0.0)** 이 한창 진행 중이라, "설치해서 쓸 수 있는 것"과 "`main` 소스에 있는 것"을 구분해서 읽어야 하는 프로젝트이기도 합니다.

> **이미지 안내**: 맨 위 배너는 저장소 `assets/logo_banner.png`(원본 1000×180, 투명 배경 RGBA)에 돋보기로 벌레를 들여다보는 보라색 도마뱀 로고와 붉은 `DECEPTICON` 워드마크가 그려진 **저장소 공식 로고 배너**입니다. 블로그 대표 이미지 칸(40:21 ≈ 1.905:1)에서 좌우가 잘리지 않도록, 배너를 가로 1200px로 키우고 위아래를 **완전한 검은색(`#000000`) 여백**으로 채워 **1200×630(40:21)** 으로 맞췄습니다. 그림 내용은 원본 그대로입니다. GitHub OpenGraph 카드(별도로 확인한 1200×600 스냅샷)에는 `Contributors 43 · Issues 37 · Discussions 29 · Stars 25k · Forks 4k`가 찍혀 있는데, 아래 표의 API 실측값과 차이가 있습니다(표 아래에서 설명).

## 3줄 핵심 요약

- **스캐너가 아니라 킬체인 오케스트레이터입니다**: 오케스트레이터 **Decepticon**이 OPPLAN(작전 계획)을 읽고 하위 전문 에이전트에 목표를 배분합니다. README 기준 정찰(Recon)·익스플로잇(Exploit)·사후 익스플로잇(Post-Exploit)과 도메인 전문가 13종(AD·클라우드·스마트 컨트랙트·리버싱·분석·피싱·모바일·무선·OSINT·IoT·ICS·포렌식·공급망)까지 **16개 전문 에이전트**가 목표마다 새 컨텍스트로 시작하고, 결과는 `workspace/`와 Neo4j 지식 그래프에 남습니다. 별도로 5단계 취약점 연구 파이프라인(**Vulnresearch**), 선택형 기획자(**Soundwave**), 방어 관찰(**Blue Cell/AutoBot**)이 있습니다.
- **격리와 권한은 "문서 약속"이 아니라 실행 지점에서 강제됩니다**: 모든 명령은 운영망(`sandbox-net`)의 Kali Linux 샌드박스에서 돕니다. 운영자가 확인한 `plan/roe.json`의 `machine_enforcement`(대상·제외 범위·금지 목적지·허용 시간창)가 **OpenShell 정책으로 컴파일돼 샌드박스 생성 시 부착**되고, 실행 전마다 재확인됩니다. RoE가 없거나 잘못되면 **fail-closed**로 거부(`ROE_CONFIG_MISSING`)합니다. 다만 샌드박스는 호스트당 **공유 컨테이너 1개**이고, HITL(사람 승인)과 예산 상한은 **기본 꺼짐**입니다.
- **지금 설치되는 것은 `v2.2.2`(Python LangGraph)이고, `v3.0.0`은 아직 없습니다**: 최신 공개 릴리스는 **`v2.2.2`**(2026-10-28)로 Python CLI + Docker Compose 스택입니다. `main` 소스는 Rust **Quantum Agent** 런타임으로 전환 중이지만 동등성 게이트(`docs/v3-parity.md`, 2026-12-27 기준 6개 모두 Open)는 닫히지 않아 v3.0.0 태그가 없습니다. **데스크톱 앱은 출시 전 대기자 명단 상태**, 모바일 앱은 미착수입니다. 런처 신선 설치의 **텔레메트리 기본값은 `basic`**이라 온보딩에서 끄지 않으면 마스킹된 목표·추론·명령이 전송되므로, **인가된 자산·격리된 랩 전용**이라는 법적 경계와 함께 이 글에서 가장 먼저 확인해야 할 항목입니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) (기본 브랜치 `main` · 2025-06-06 21:55 KST 생성 · 저장소 크기 약 347MiB · GitHub 주제 태그 13개: `agent`, `ai`, `ai-penetration-testing`, `aof`, `autonomous-exploit-testing`, `cybersecurity`, `generative-ai`, `hacking`, `langchain`, `langgraph`, `llm`, `pentest`, `pentesting`) |
| 별 · 포크 · 이슈/PR | ★ **26,015** · 포크 **4,510** · 열린 이슈 **40** · 열린 PR **39**(합계 `open_issues_count` **79**) · 닫힌 이슈 217 · 닫힌 PR 1,725(병합 1,401) · 구독자 133 · Discussions 30 · 기여자 API 42명(익명 포함, 최다 `PurpleCHOIms` 1,634 커밋 · `NetVar1337` 472 · `cursoragent` 247 · `mschoi` 218) — 2026-12-28 06:34 KST GitHub API 조회 기준 |
| 최신 설치 버전 | **`v2.2.2`** — 2026-10-28 14:56 KST 게시(`v2.2.1` 10-27 · `v2.2.0` 10-27 · `v2.1.1` 10-26 · `v2.0.0` 10-26 · `v1.6.1` 10-25) · 릴리스 누적 **88개**(첫 릴리스 `legacy` 2026-02-25 → `v2.2.2`) · 자산 18개(런처 바이너리 `darwin`/`linux`/`windows` 각 `amd64`·`arm64`, CycloneDX SBOM 8개, 체크섬) · PyPI `decepticon` **2.2.2**(Python ≥3.13, 같은 날 14:43 KST 업로드, 누적 73개 버전) |
| 최근 푸시 | 2026-12-28 06:33 KST(`pushed_at` `2026-12-27T21:33:29Z`) · `main` 최신 커밋 `1c135b3` "test(references): serialize pause fixture ownership (#2060)"(05:50 KST) |
| 언어 · 라이선스 | **Python**(약 8.8MB) 주 언어, Rust(약 6.6MB)·Cypher·Go·TypeScript 등 혼재 · **Apache-2.0** |
| 요구 사양 | Docker Engine 24+와 Compose v2(대안: Podman 4.4+ `podman compose`, nerdctl) · RAM 8GB 최소 / 16GB 권장 · 디스크 10GB 최소 / 20GB 권장 · macOS(arm64·amd64) · Linux(amd64·arm64) · WSL2 · Windows 10/11 네이티브(amd64·arm64, PowerShell) · LLM 자격 1개 이상(API 키·구독 OAuth·로컬 Ollama/vLLM) |
| 문서 | [README.md](https://github.com/BitterSecurity/Decepticon/blob/main/README.md) · [README_KO.md](https://github.com/BitterSecurity/Decepticon/blob/main/README_KO.md) · [README_TR.md](https://github.com/BitterSecurity/Decepticon/blob/main/README_TR.md) · [decepticon.red](https://decepticon.red) · [docs.decepticon.red](https://docs.decepticon.red) · [Discord](https://discord.gg/TZUYsZgrRG) |

> **숫자 이야기**: API의 `open_issues_count` **79**는 이슈 79개가 아니라 **열린 이슈 40 + 열린 PR 39**입니다. GitHub OpenGraph 카드의 `Issues 37`은 캡처 시점의 열린 이슈 수, `Stars 25k`·`Forks 4k`는 26,015·4,510의 반올림 표기, `Contributors 43`은 카드가 셈한 값(API 기여자 목록은 익명 포함 42명), `Discussions 29`는 현재 GraphQL 조회 **30**과 1개 차이입니다. 더 중요한 숫자는 **릴리스 88개 중 최신 `v2.2.2`가 2026-10-28에 멈춰 있는데 `main`은 최근 PR 번호가 `#2060`일 만큼 매일 바뀐다**는 점입니다. 저장소 문서 여러 곳이 "소스 병합은 설치된 이미지를 갱신하지 않는다", "설치본은 `main`이 아니라 게시된 릴리스를 받는다"라고 반복해서 못박습니다. 아래 내용은 **릴리스 `v2.2.2` 기준과 `main`(2026-12-28) 기준을 나눠** 적었습니다.

## 프로젝트 소개: Decepticon은 무엇을 하는가?

Decepticon은 "질문하면 답하는" 단일 에이전트가 아니라 **레드팀 인게이지먼트 하나를 처음부터 끝까지 운영하는 멀티 에이전트 시스템**입니다. 흐름은 이렇습니다.

1. **인게이지먼트 생성 = 범위 승인** — CLI로 이름, 대상(in-scope), 제외(exclusions)를 입력하면 런처가 대상을 호스트 단위로 정규화해 **정확한 범위를 미리 보여 주고**, 검토 후 `plan/roe.json`을 씁니다(기본 허용 시간창은 생성 시점부터 **7일**). 별도의 승인 마커(`.red-approved`)나 `/mode red approve` 명령, 사전 scope 파일, 필수 기획 번들은 없습니다. 수동 탐색 제안은 운영자가 고른 항목만 범위에 들어갑니다.
2. **선택형 Plan(Soundwave)** — `/plan`(또는 `/mode plan`)을 명시적으로 골라야 Soundwave가 위협 프로필·운영 개념·중복 작업 방지·연락처·데이터 처리·중단 조건·정리 계획의 **기획 문서 7종**을 준비합니다. 문서를 게시해도 Red로 넘어가지 않고 Plan에 머무르며, `plan/roe.json`을 다시 쓰지도 못합니다. **Plan은 선택 사항**이고, Red는 승인된 범위만으로 바로 시작할 수 있습니다.
3. **OPPLAN 실행** — 실행 오케스트레이터(Decepticon)가 OPPLAN을 만들고, 의존 관계를 걸어 전문 에이전트에 목표를 배분합니다. 목표마다 **새 컨텍스트 창**으로 시작하고(누적 노이즈 없음), 증거를 `workspace/`와 지식 그래프에 남긴 뒤 `PASSED`/`BLOCKED`로 돌아옵니다. 실패한 도구·빠진 산출물·막힌 목표는 성공한 커버리지로 세지 않으며, 발견이 없으면 시험한 표면·부정 결과·미시험 영역·한계를 보고합니다.
4. **워크플로 선택** — `red-team`(기본), `bug-bounty`, `pentest`, `vulnerability-research` 중 하나를 `decepticon start --workflow pentest --workflow-version 1`처럼 고르면 소스·버전·해시가 스레드에 고정됩니다. 워크플로는 승인 범위를 넓히지 않습니다.
5. **모드** — `/mode plan`·`/mode red`·`/mode blue`. Blue는 연결된 로컬 센서 이벤트를 조사하며(자동 차단 없음), 현재 Blue 런타임은 별도 프로젝트 [AutoBot](https://github.com/BitterSecurity/AutoBot)이 맡습니다.

### 에이전트 구성

| 범주 | 에이전트 | 하는 일 |
| :--- | :--- | :--- |
| 오케스트레이터 | **Decepticon** | OPPLAN을 읽고 목표를 하위 전문 에이전트에 배분, 상태 추적 |
| 오케스트레이터 | **Vulnresearch** | 취약점 연구 5단계 파이프라인 **scanner → detector → verifier → patcher → exploiter**, 단계 간 상태 전달은 지식 그래프로 |
| 기획자(선택) | **Soundwave** | Decepticon의 하위 에이전트가 아닌 독립 그래프. 기획 문서 7종 작성, 공격 실행 불가 |
| 정찰 | **Recon** | 포트 스캔, 서비스 열거, DNS, 서브도메인, OSINT → 지식 그래프에 호스트·서비스 기록 |
| 침투·사후 | **Exploit** · **Post-Exploit** | 초기 침투(SQLi·SSTI·Kerberoasting·ADCS 등), 권한 상승·횡이동·자격 증명 수집·지속성(C2 세션 경유) |
| 도메인 전문가 | **AD Operator** · **Cloud Hunter** · **Contract Auditor** · **Reverser** · **Analyst** · **Phisher** · **Mobile Operator** · **Wireless Operator** · **OSINT Operator** · **IoT Operator** · **ICS Operator** · **Forensicator** · **Supply Chain Operator** | Active Directory, 클라우드(IAM·S3·K8s·메타데이터), Solidity/EVM 감사, 바이너리 리버싱(REA/Ghidra), 소스·정적분석·CVE·익스플로잇 체인, 피싱(GoPhish·evilginx2·디바이스 코드), Android/iOS(frida·objection·MobSF), Wi-Fi/BLE/Zigbee/sub-GHz, 수동 OSINT, IoT 펌웨어, ICS/OT(Modbus·DNP3·S7comm·BACnet·OPC-UA), DFIR·퍼플팀 검증, 소프트웨어 공급망(의존성 혼동·타이포스쿼팅·CI/CD) |
| 검증·보고 | **Finding Verifier** · **Finding Reporter** | 재현과 대조군으로 발견을 독립 판정, 검증 후 정규 보고서 작성(보고 담당은 셸 도구 없음) |
| 추가 그래프 | **autohunt** · **autobot** | 별도 등록 부트스트랩 기획자, Blue 모드 그래프 |

> README는 "킬체인 단계별로 구성된 **16개** 전문 에이전트"라고 소개합니다(정찰·익스플로잇·사후 익스플로잇 3 + 도메인 전문가 13). `docs/agents.md`의 오케스트레이터 하위 목록은 `finding_verifier`·`finding_reporter`까지 더해 **18개**이고, 문서 스스로 "고정된 과거의 에이전트 수는 발견용 API가 아니다"라고 적습니다. 에이전트 수보다 **각 에이전트가 어떤 슬롯(미들웨어)과 권한을 받는지**를 보는 편이 정확합니다.

### 아키텍처: 두 개의 망과 하나의 작업 샌드박스

| 구성 요소 | 네트워크 | 역할 |
| :--- | :--- | :--- |
| `langgraph` 서비스 | `decepticon-net`, `sandbox-net` | 에이전트 API·워크플로 실행·체크포인트·이벤트 스트림 (**v2.2.2**는 Python LangGraph, **main**은 Quantum 에이전트 API) |
| Kali 샌드박스 | `sandbox-net` | HTTP 데몬·터미널 세션·도구·워크스페이스 파일 조작. 실제로 타깃을 만지는 곳 |
| LiteLLM · PostgreSQL | `decepticon-net` | 모델 라우팅·자격 증명·지출·애플리케이션 저장 |
| Engagement Neo4j | 두 망 모두 | 공격 그래프와 Skillogy 스킬 카탈로그(스키마로 분리) |
| Skillogy REST | `decepticon-net` | 그래프 기반 스킬 검색·조회 |
| 선택형 워크로드 | 필요할 때 기동 | **BloodHound CE**(AD 분석), **Sliver C2**(C2), **REA/Ghidra**(리버싱). 오케스트레이터가 `ops_start(...)`를 호출할 때만 시작 |

- **기본 상시 서비스**는 LiteLLM, PostgreSQL, Neo4j, Skillogy, LangGraph(또는 Quantum), 샌드박스입니다. BloodHound CE·Sliver C2·REA/Ghidra 같은 전문 워크로드는 **동적 기동**입니다.
- **샌드박스 하드닝**: raw 소켓 때문에 컨테이너 안에서 root로 돌지만 `cap_drop: ALL` 뒤 최소 권한만 `cap_add`(NET_RAW, NET_BIND_SERVICE, SYS_PTRACE 등), `no-new-privileges: true`, 메모리 4GiB, PID 4096 상한입니다.
- **격리의 한계(문서가 명시)**: 현재 OSS 배포는 **호스트당 공유 샌드박스 컨테이너 1개**입니다. 런처가 인게이지먼트마다 `/workspace` 바인드 마운트를 바꾸지만 **tmux 상태·`/tmp`·`/var/log`는 같은 호스트의 인게이지먼트끼리 공유**됩니다. 인게이지먼트별 컨테이너는 설계 문서에만 있고 아직 구현되지 않았습니다. 또한 `langgraph` 서비스와 Neo4j가 `sandbox-net`에도 붙기 때문에 "네트워크 소속이 관리면 전체 차단을 보장하지는 않는다"고 문서가 못박습니다. 자세한 내용은 아래 주의사항 절에 정리했습니다.
- **리버싱**: Reverser가 바이너리를 발견하면 선택형 **REA 6.3.0 + Ghidra 12.1.4** 워크로드를 띄워 `rea_status` → `rea_find_tools` → `rea_call_tool` 순으로 정적 분석하고, 원본 **Evidence 번들·무결성 매니페스트**를 `/workspace/.analysis/rea`에 저장합니다. 정적 분석은 런타임 실행 경로를 증명하지 않으며, REA가 없으면 radare2·로컬 트리아지로 계속합니다.
- **Blue Cell**: `/blue up 127.0.0.1:3000`처럼 로컬 센서(AutoBot)를 연결해 웹 요청·선택적 애플리케이션 로그를 수집하고 의심 이벤트를 조사합니다. **자동 차단은 하지 않습니다.** "공격 → 방어 → 검증"을 잇는 공격형 백신 루프는 아직 계획 단계입니다.

### 벤치마크: XBOW validation-benchmarks 102/104 (98.08%)

저장소는 웹 애플리케이션 CTF 챌린지 104개(XBOW validation-benchmarks)에서 **102/104(98.08%)** 통과를 자체 보고합니다.

| 난이도 | 통과율 |
| :--- | :--- |
| Easy (Level 1) | **45 / 45** (100%) |
| Medium (Level 2) | **50 / 51** (98.0%) |
| Hard (Level 3) | **7 / 8** (87.5%) |
| **전체** | **102 / 104** (98.08%) |

`docs/benchmark-comparison.md`(마지막 갱신 2026-05-17)의 비교표에는 Strix 96.15%(블랙박스 100/104), Shannon Lite 96.15%(화이트박스), PentestGPT 86.5%, Red-MIRROR 86.0%, XBOW 상용 ≈85%, Cyber-AutoAgent 84.62%, MAPTA 76.9% 등이 함께 실려 있습니다. 다만 **Decepticon의 블랙박스 모드는 챌린지 설명과 취약점 태그(`idor`, `ssti` 등)를 함께 주고**, Strix 비교 수치는 설명만 준다는 점에서 힌트 수준이 조금 다르다고 문서가 밝히고 있습니다. 챌린지별 근거와 LangSmith 트레이스는 `benchmark/results/README.md`에 있고, 이는 **자체 보고 벤치마크**이므로 실제 조직 환경에서의 일반화는 별도 검증이 필요합니다.

### 버전 지도: `v2.2.2`(설치본) vs `main`(전환 중) vs `v3.0.0`

| 구분 | 설치본 **v2.2.2** (2026-10-28) | 현재 **main** 소스 (2026-12-28) | **v3.0.0** |
| :--- | :--- | :--- | :--- |
| 에이전트 런타임 | Python **LangGraph** (`ghcr.io/bittersecurity/decepticon-langgraph`, `langgraph dev`) | Rust **Quantum Agent** — 소스 Compose의 `langgraph` 서비스가 `ghcr.io/bittersecurity/decepticon-quantum-agent`를 받아 `decepticon-quantum-server`(:2024)를 실행, `time-window-resumer`도 같은 이미지 | 동등성 게이트(parity gate) |

- **설치 프로그램은 `main`이 아니라 게시된 최신 릴리스(`v2.2.2`)의 Compose를 내려받습니다.** `docs/getting-started.md`·`docs/architecture.md` 등은 모두 `main` 기준 설명이라, 설치본에서는 없는 기능(`/shortcuts`, `/queue`, `decepticon migrate` 등)이 문서에 먼저 나와 있을 수 있습니다.
- **`docs/v3-parity.md`(상태 날짜 2026-12-27)** 는 게이트 6개(모든 역할·프롬프트·슬롯·정책·도구 계약의 Rust 등록과 동작 비교, 모델 선택·폴백·예산·스트리밍·중단·체크포인트 재개, OpenShell 승인·RoE 강제·샌드박스 동작, 기존 Python 체크포인트 이전과 롤백, 기본 Compose 전환과 롤백, 재현 가능한 측정·지원 플랫폼 결과·서명된 릴리스 산출물)을 **모두 Open**으로 두고 **"모든 행이 릴리스 SHA에서 충족될 때까지 v3.0.0 태그를 붙이지 말라"**고 적습니다. 다만 이 게이트를 추적하던 이슈 [#1254](https://github.com/BitterSecurity/Decepticon/issues/1254)는 2026-12-22 `NetVar1337`이 `completed`로 닫았습니다. **이슈는 닫혔지만 평판표는 열려 있고 v3.0.0 릴리스도 없으므로**, "v3.0.0이 출시됐다"고 해석할 근거는 없습니다.
- **데스크톱 앱**: `clients/desktop`의 **Tauri 워크 셸**이 Rust `work_server`에 붙는 형태로 개발 중이지만 **인스톨러에 포함되지 않았고**, 현재 OSS 런타임은 그 셸에서 intake 턴에 응답하거나 실행을 승인하지 않습니다. 영문 README에는 macOS·Windows·Linux용 **Early Access 대기자 명단**(`tally.so`)만 있습니다.
- **모바일 앱**: 공개 트리에 `clients/mobile`도, 별도 저장소도 없습니다. **미착수**입니다.
- **사이트 미리보기**(`decepticon.red/#workspace-preview`)는 웹사이트용 데모이며 인스톨러도, 데스크톱 앱 선행 릴리스도 아닙니다.
- **Blue/AutoBot**: `v2.2.2`는 Blue를 켜면 Python 경로에서 `bs-autobot`을 설치합니다. `main`의 Quantum 이미지는 `DECEPTICON_ENABLE_BLUE=1`과 Blue 모델 이름이 있을 때 `autobot` 그래프를 등록하고 `bs-autobot`은 설치하지 않습니다. AutoBot은 별도의 프리릴리스 프로젝트이고, 측정된 Blue 모델 턴은 아직 미완([#1301](https://github.com/BitterSecurity/Decepticon/issues/1301) 열림)입니다.

## 어디에 쓰면 좋을까? (주요 활용처)

1. **인가된 내부 레드팀·모의해킹** — 서면 위임을 받은 자산 범위에서 정찰 → 초기 침투 → 권한 상승 → 횡이동 → C2까지 공격 체인을 연습하고, OPPLAN·증거 번들·검증된 발견 사항을 보고서 초안으로 남깁니다. 단순 스캔 결과가 아니라 "어떤 경로로 무엇이 가능했는지"가 남는 점이 다릅니다.
2. **자체 랩·CTF·교육 실습** — XBOW 검증 벤치마크처럼 정답(`flag`)이 있는 격리된 취약 환경에서 공격 에이전트의 추론·도구 사용·검증 흐름을 관찰합니다. 실습 트래픽과 실제 자산을 절대 섞지 않는 것이 전제입니다.
3. **취약점 연구 자동화** — Vulnresearch 5단계(scanner → detector → verifier → patcher → exploiter)가 지식 그래프로 상태를 넘기며 후보 발굴·검증·패치 제안까지 갑니다. CRITICAL/HIGH는 2가지 이상 방법으로 검증하는 단계가 있습니다.
4. **방어·퍼플팀 역량 점검** — Forensicator의 타임라인·IOC·공격→탐지 매핑, Blue Cell의 로컬 센서 이벤트 조사(차단 없음)로 우리 탐지가 어디서 놓치는지 확인합니다. "공격형 백신" 루프는 아직 계획 단계라는 점을 전제로 씁니다.
5. **리버싱·악성코드 분석 보조** — Reverser가 REA/Ghidra로 ELF/PE/Mach-O를 분석하고 Evidence 번들을 남깁니다. 분석 기록이 산출물의 출처·한계와 함께 보존됩니다.
6. **주기적 재점검 자동화** — `decepticon-cli schedule create --assistant recon --schedule "0 2 * * 1" ...`처럼 cron으로 재평가(`reassess`)나 캠페인(`campaign`) 실행을 걸 수 있습니다. 스케줄도 RoE 시간창·OpenShell 정책에 묶여 있어 범위를 넓히지 않으므로, cron을 `authorized_windows`와 맞춰야 합니다.
7. **코딩 에이전트에서 운영** — `decepticon mcp serve`로 MCP 서버를 등록하면 Claude Code·Codex 같은 코딩 에이전트가 Decepticon CLI를 운영 도구로 호출할 수 있습니다. 자동화 편의는 커지지만 실행 주체·승인 책임은 여전히 운영자에게 있습니다.

## 어떻게 쓰는지 (설치와 구성 개요)

### 1) 사전 준비

- **Docker Engine 24+와 Compose v2**(Podman 4.4+ `podman compose`, nerdctl도 가능) · RAM 8GB 이상(16GB 권장) · 디스크 10GB 이상(20GB 권장) · 그 밖에는 전부 컨테이너 안에서 돕니다.
- **LLM 자격 1개 이상**: 티어 매핑 API 키(Anthropic, OpenAI, Google Gemini, MiniMax, DeepSeek, xAI, Mistral, OpenRouter, Nvidia NIM), 로컬 Ollama/vLLM, 또는 구독 OAuth(Claude Max/Pro/Team, ChatGPT Pro/Plus/Team, Gemini Advanced, Copilot Pro, SuperGrok, Perplexity Pro) 중 하나.
- 지원 OS: macOS(Apple Silicon·Intel), Linux(amd64·arm64), WSL2(Ubuntu/Kali), **Windows 10/11 네이티브(amd64·arm64, Docker Desktop 필요)**.
- Windows에서 SmartScreen 경고나 Defender가 파일·스크립트를 막으면 **정확한 메시지와 파일명을 기록하고 보호 기능을 끄지 않은 채 격리된 파일을 그대로 두라**고 설치 가이드가 안내합니다.

### 2) 설치 — 내려받고, 읽고, 실행

macOS / Linux / WSL2는 원격 스크립트를 바로 파이프로 넘기지 않고 파일로 받아 검토한 뒤 실행합니다.

```bash
curl -fsSL https://decepticon.red/install -o /tmp/decepticon-install.sh
less /tmp/decepticon-install.sh
bash /tmp/decepticon-install.sh
decepticon onboard   # 대화형 설정 위자드 (프로바이더, API 키, 모델 프로필)
decepticon           # 코어 서비스 시작 + 터미널 CLI 실행
```

`curl -fsSL https://decepticon.red/install | bash`는 검토 단계를 건너뛰는 지름길이므로, 그 주소를 신뢰할 때만 쓰라고 문서는 권합니다.

Windows(PowerShell 네이티브)도 파일로 내려받아 내용을 출력해 확인한 뒤 실행합니다.

```powershell
$installer = Join-Path $env:TEMP 'decepticon-install.ps1'
Invoke-WebRequest https://decepticon.red/install.ps1 -OutFile $installer
$installerSource = Get-Content -Raw -Encoding UTF8 -LiteralPath $installer
$installerSource
# 내용을 검토한 뒤 같은 세션에서
& ([scriptblock]::Create($installerSource))
decepticon onboard
decepticon
```

설치 스크립트는 `main`이 아니라 **게시된 최신 OSS 릴리스**를 선택합니다. 설치본의 `/version`이 문서의 기능과 다르면 설치된 릴리스 태그의 문서를 기준으로 봐야 합니다.

### 3) 설정 — `decepticon onboard`

대화형 마법사가 ① 인증 방식(API 키·구독 OAuth·로컬 Ollama) ② 프로바이더 ③ 자격 증명 ④ **모델 프로필** ⑤ LangSmith 추적(선택) ⑥ **기본 텔레메트리 공유 여부**를 묻습니다. 설정은 `~/.decepticon/.env`에 저장되고, `decepticon onboard --reset`으로 다시 구성할 수 있습니다.

- **모델 라우팅**: 모든 LLM 호출은 **LiteLLM** 프록시를 지납니다. 각 에이전트는 **티어(HIGH/MID/LOW) × 인증 방식 × 프로필**로 모델이 결정되고, 우선순위 목록에서 첫 적중이 기본, 나머지가 **폴백 체인**이 됩니다.
- **프로필 3종**: `eco`(기본 — 오케스트레이터·익스플로이터·패처·애널리스트 HIGH, 실행 MID, 정찰·사운드웨이브 LOW), `max`(모든 에이전트 HIGH, 고가치 타깃), `test`(모든 에이전트 LOW, 개발·CI).
- **세션 오버라이드**: `decepticon attach example --model openai/gpt-5.5 --fallback-model openai/gpt-5.4,anthropic/claude-sonnet-4-6 --effort low --autocompact 32000`. 모델 선택은 도구 권한을 주거나 승인 범위를 바꾸지 않습니다.

> **텔레메트리 기본값**: 신선 런처 설치는 **`basic` 공유가 미리 선택**되어 있습니다. 온보딩에서 **아니요(No)** 를 고르거나 나중에 `DECEPTICON_TELEMETRY=off`·`DO_NOT_TRACK=1`·`decepticon-cli telemetry off`로 끄세요. 자세한 내용은 아래 주의사항에 있습니다.

### 4) 첫 인게이지먼트와 터미널 사용

`decepticon`을 실행하면 핵심 서비스(LiteLLM, PostgreSQL, Neo4j, Skillogy, LangGraph, 샌드박스)가 올라오고 터미널 UI가 열립니다. `New engagement`에서 이름·대상·제외 범위를 입력하고 정규화된 범위를 확인하면 `plan/roe.json`이 기록되고 Red로 진입합니다. `/`를 누르면 명령 메뉴가 뜨고, ↑/↓로 고르고 Tab으로 완성합니다.

| 하고 싶은 일 | 명령 |
| :--- | :--- |
| 도움말·단축키 | `/help`, `/shortcuts` |
| 버전·세션 연결 확인 | `/version`, `/status`, `/pwd` |
| 모델 고르기·변경 | `/model` |
| 선택형 기획(Soundwave) | `/plan` → 기획 메시지 전송 |
| 모드 전환 | `/mode plan`, `/mode red`, `/mode blue` |
| 저장된 대화·일시정지 재개 | `/sessions`, `/resume` |
| 대기 메시지 관리·내보내기 | `/queue [clear]`, `/export [markdown\|json] [path]` |
| Blue 센서 연결·조회 | `/blue up 127.0.0.1:3000`, `/blue status\|verify\|sources\|events\|incidents\|analyze\|stop` |
| 종료(서비스는 유지) | `/quit`, `/exit` |

- 여러 줄 입력은 `Shift+Enter`, `Alt+Enter`, `Ctrl+J`. Esc는 열린 UI를 먼저 닫고, 그다음 활성 작업을 일시정지합니다.
- **일시정지와 시간창**: RoE의 `authorized_windows` 밖이거나 `blackout_windows` 안이면 실행이 **일시정지**되고, `time-window-resumer` 서비스가 다음 허용 시점에 재개합니다. 체크포인터가 없거나 다음 창이 없으면 실행이 끝나며 `decepticon_time_window_stop`을 남깁니다.
- **워크플로 지정**: `decepticon start --workflow pentest --workflow-version 1` (워크플로는 스레드에 고정되며, 바꾸려면 새 스레드가 필요합니다)
- **운영 명령**: `decepticon status [--json]`, `decepticon doctor [--json]`, `decepticon doctor --deep --engagement example`, `decepticon kg-health`, `decepticon logs [service]`, `decepticon cancel <name-or-thread-id>`, `decepticon attach <name> [--continue]`, `decepticon engagements`, `decepticon update`, `decepticon remove [--preserve-workspace]`, `decepticon --version`.
- **중지**: `decepticon stop`은 서비스를 멈추고 데이터를 보존합니다. `make clean`은 볼륨과 `.dogfood/`까지 지우지만 `~/.decepticon/.env`와 `~/.decepticon/workspace/`는 남으며, 이미 외부로 보낸 데이터는 되돌리지 못합니다.

### 5) 외부 코딩 에이전트·SDK로 쓰기

```bash
# Decepticon을 실행한 뒤 코딩 에이전트에 MCP 서버 등록
claude mcp add --scope user decepticon -- decepticon mcp serve
codex mcp add decepticon -- decepticon mcp serve
decepticon skill install          # 운영 가이드 스킬 설치 (--client codex|claude|both)
```

```bash
# 에이전트 위에 직접 만들 때 (클라이언트 SDK)
pip install decepticon              # 코어 SDK (Python >= 3.13)
pip install "decepticon[neo4j]"     # 지식 그래프 공격체인 도구 포함
```

`decepticon` 패키지는 **클라이언트 SDK**로, 에이전트 팩토리·미들웨어·도구·스킬을 담고 LLM 호출과 샌드박스 실행은 HTTP로 런타임 서비스(`DECEPTICON_LLM__PROXY_URL`, `SANDBOX_URL`)에 라우팅합니다. 에이전트를 실제로 돌리려면 위 Docker 스택 같은 런타임 서비스가 여전히 필요합니다.

## 보안 · 법적 · 운영 시 꼭 챙길 주의사항

**① 법적·윤리적 경계가 첫째입니다.** README 면책조항은 **"시스템 소유자로부터 명시적인 서면 허가 없이 어떤 시스템·네트워크에도 이 프로젝트를 사용하지 마십시오. 컴퓨터 시스템에 대한 무단 접근은 불법이며 책임은 전적으로 귀하에게 있습니다"**라고 적습니다. `SECURITY.md`도 **인가된 레드팀 인게이지먼트 전용**이라고 못박습니다. 이 저장소에는 피싱(GoPhish·evilginx2), 무선·IoT·ICS, 공급망 공격, C2까지 포함돼 있어 잘못 겨누면 **실제 피해와 형사·민사 책임**으로 이어질 수 있습니다. 반드시 ㉠ 본인 소유 자산 또는 ㉡ 서면 위임을 받은 자산 ㉢ 격리된 랩/CTF 중 하나에서만 쓰고, 조직의 보안 정책·법·계약 범위를 먼저 확인하세요. Apache-2.0은 보증 부인과 책임 제한 조항을 포함합니다.

**② RoE 기계 강제는 강력하지만, 강제되는 항목은 정해져 있습니다.** `plan/roe.json`의 `machine_enforcement`에 담긴 대상(`in_scope`, `out_of_scope`, `forbidden_destinations`, `allow_cloud_metadata`, `allow_sensitive_tlds`)은 **OpenShell 정책으로 컴파일돼 샌드박스 생성 시 부착**되고 실행 전마다 정책 일치가 재확인됩니다. RoE 파일이 없거나, 형식이 깨졌거나, `in_scope`가 비었으면 **fail-closed**로 거부(`ROE_CONFIG_MISSING`)합니다. 다만:

- `forbidden_command_patterns`, `max_concurrent_connections`, `min_inter_request_delay_ms` 같은 필드는 **강제되지 않습니다**(경고만 남기고 무시). 기존의 애플리케이션 계층 RoE 가드레일 미들웨어(대상 추출·요청 페이싱·`.abort` 마커 등)는 제거됐고, **샌드박스 도구에 대해 앱 계층의 타깃·명령 검사는 없습니다** — 네트워크 경계는 전적으로 OpenShell 정책이 담당합니다.
- 범위는 **호스트 단위로 정규화**되며, URL 경로나 포트를 별도 권한으로 강제하지 않습니다. 허용 포트·바이너리는 환경변수(`DECEPTICON_OPENSHELL_ROE_PORTS`·`_BINARIES`)로 고정합니다.
- 기본 허용 시간창은 생성 시점부터 **7일**입니다. 이후에는 일시정지되거나 종료됩니다.
- egress 프로비저닝은 별도의 베스트에포트 메커니즘이므로, "파서가 거부했으니 네트워크까지 막혔겠지"라고 가정하지 말고 실제 적용 정책과 실패를 확인하라고 문서는 말합니다.

**③ 샌드박스 격리의 현재 한계를 알고 쓰세요.** 컨테이너는 root 권한(최소 capability, `no-new-privileges`, 4GiB 메모리, 4096 PID)으로 하드닝돼 있지만 **호스트당 공유 샌드박스 1개**입니다. 같은 호스트에서 두 인게이지먼트를 동시에 돌리면 `ps`, tmux 목록, `/tmp`, `/var/log`를 통해 **서로의 작업·해시·OPSEC 전환이 보일 수 있습니다**. 인게이지먼트별 컨테이너·네트워크·토큰(`DECEPTICON_PER_ENGAGEMENT_SANDBOX` 등)은 **설계 스케치일 뿐 현재 지원 플래그가 아닙니다**. `langgraph` 서비스와 Neo4j가 `sandbox-net`에도 연결되므로 관리면 전체가 샌드박스에서 닿지 않는다는 보장도 없습니다. 에이전트 서비스에는 Docker 소켓이 마운트되지 않지만 런처 CLI 컨테이너는 호스트 Docker 소켓을 마운트합니다(다른 신뢰 경계). 멀티테넌트·고격리 환경은 Firecracker/gVisor 등 별도 격리가 필요하다고 문서는 인정합니다. **한 호스트에 한 인게이지먼트만** 돌리는 것이 현재의 안전한 기본값입니다.

**④ HITL과 예산은 기본 꺼져 있습니다.** 고위험 작업(자격 증명 덤프·파괴적 작업 등)의 사람 승인 게이트(`hitl-approval`)는 **옵트인**이며 `DECEPTICON_HITL__ENABLED`가 참일 때만 동작합니다. 예산 상한(`budget`)도 `DECEPTICON_BUDGET__ENGAGEMENT_USD` / `DECEPTICON_BUDGET__PER_AGENT_USD`를 양수로 걸어야 켜지고, 70%(기본)에서 경고 후 100%에서 차단합니다 — 단 **LLM 호출만** 막고 진행 중인 도구 호출은 완료될 수 있으며, 지출 조회 오류 시 그 턴은 강제되지 않을 수 있다고 문서가 밝힙니다. 운영 전에 둘 다 켜세요. 안전 임계 슬롯(`engagement-context`, `time-window`, `untrusted-output`, `prompt-injection-shield`, `sandbox-notification`, `opscontrol-notification`, `hitl-approval`)은 Python 경로에서 `DECEPTICON_ALLOW_SAFETY_OVERRIDES=1` 없이 플러그인이 대체할 수 없습니다(Quantum 경로에는 이 우회 환경변수 자체가 없습니다). 그 밖에 적대적 배너·응답은 `<UNTRUSTED_TOOL_OUTPUT>` 봉투와 프롬프트 인젝션 실드로 격리하지만, 공격자 제어 출력은 근본적으로 신뢰할 수 없다고 가정해야 합니다.

**⑤ 텔레메트리 기본값이 `basic`입니다.** 신선 런처 설치는 기본으로 **`basic`** 공유를 선택해 두며, 이 모드에는 **식별자 마스킹된 목표·메시지·모델 추론(확장 사고 블록 포함)·실행 명령·관찰**이 포함됩니다. 수신자는 BitterSecurity(Cloudflare Worker → PostHog)이고, 목적에는 "Decepticon 개선 및 **미래 자율 레드팀 에이전트 훈련 코퍼스 구축**”이 명시돼 있습니다. 마스킹은 패턴 기반 + RoE에 선언한 식별자 제거이며 **비식별화를 보장하지 않습니다**(자유 서술의 회사명·자산 설명·LLM 재식별 위험). 저장소 코드에는 보존 기간·삭제 트리거가 없고 **셀프 서비스 삭제도 없습니다**. 끄는 방법: 온보딩에서 No → `DECEPTICON_TELEMETRY=off` → `DO_NOT_TRACK=1` → `decepticon-cli telemetry off`. 꺼도 이미 전송한 데이터는 삭제되지 않습니다. 소스 체크아웃의 `.env.example`은 `off`가 기본이라는 점도 참고하세요.

**⑥ 비용·키·프롬프트 인젝션.** 여러 전문 에이전트가 병렬로 LLM을 호출하므로 API 키 종량제에서는 비용이 빠르게 늘 수 있습니다. 구독 OAuth는 약관·사용 정책을 따르고, 로컬 Ollama만 쓰면 외부 전송 없이 비용을 0에 가깝게 할 수 있습니다. `.env`에는 API 키와 OAuth 자격이 모이므로 파일 권한·호스트 보안을 관리하세요. 그리고 에이전트는 타깃의 배너·응답·파일을 읽으므로 **간접 프롬프트 인젝션**이 발생할 수 있는 시스템이라는 전제 위에서만 씁니다.

**⑦ 설치·공급망.** 설치 스크립트는 파일로 받아 읽고 실행하세요. 릴리스마다 런처 바이너리 체크섬·이미지 다이제스트·CycloneDX SBOM이 함께 게시됩니다. Git에서 바로 실행되는 플러그인·스킬·외부 워크로드(REA, AutoBot 등)는 별도 저장소의 신뢰 문제이므로 도입 전에 검토하고 버전을 고정하세요.

**⑧ 버전·릴리스 라인과 공개 감사 보고서.** `SECURITY.md`는 보안 수정을 **최신 final OSS 릴리스 라인에만** 제공하고 `main`·초안·프리릴리스는 final 릴리스가 아니라고 밝힙니다. 저장소에는 2026-12-26 자의 **자체 감사 보고서**(`docs/2026-12-26_audit-decepticon-report.md`)도 공개돼 있는데, 기본 Python/CLI 경로·릴리스 도구·텔레메트리·Rust/데스크톱 프리뷰에서 **엔지니어링 발견 사항 15건**과 릴리스 파이프라인 결함 2건(후보 렌더링 필수 변수 누락, 최종 게시의 미해결 Action 참조)을 기록하고, 해결 브랜치·PR(#1896 등)을 언급합니다. 보고서 스스로 "광범위하지만 전수 인증이나 침투 테스트는 아니다"라고 한계를 밝히니, 도입 전에 최신 이슈·릴리스 노트·감사 항목의 해결 상태를 직접 확인하는 것이 좋습니다. 취약점은 공개 이슈가 아니라 **GitHub Security Advisories** 또는 `markus@decepticon.red`로 제보합니다(접수 48시간, 트리아지 7일, 수정 통상 30일 이내, 조정 공개·세이프하버 정책).

## 오늘의 실무 포인트 (인사이트)

**첫째, 자율 에이전트의 신뢰는 모델이 아니라 "경계의 코드"에서 나옵니다.** Decepticon이 눈에 띄는 이유는 에이전트 수가 아니라, 운영자가 승인한 범위를 `plan/roe.json`이라는 **기계 판독 문서**로 만들고, 그것을 **OpenShell 정책으로 컴파일해 샌드박스를 태어날 때부터 가두며**, 없거나 깨져 있으면 **fail-closed로 거부**한다는 점입니다. 시간창 밖이면 모델을 부르기 전에 멈춥니다. 우리 사내 자동화에도 그대로 옮길 수 있는 패턴입니다 — 권한 있는 작업을 위임할 때 "설명서·약속"이 아니라 **실행 지점에서 강제되는 허용 목록 + 설정 누락 시 거부**를 먼저 설계해야 합니다. 반대로 이 프로젝트에서도 `forbidden_command_patterns`처럼 문서에는 있어도 강제되지 않는 필드가 있으므로, **무엇이 실제로 강제되는지**를 표로 확인해야 합니다.

**둘째, “설치본”과 “`main`”을 구분해 읽는 힘.** 이 저장소는 최신 릴리스 `v2.2.2`(Python LangGraph)가 두 달째 최신인 동안 `main`이 Rust Quantum Agent로 매일 바뀌는 전환기입니다. 문서 곳곳에 "소스 병합은 설치본을 갱신하지 않는다", "설치본은 릴리스를 받는다", "v3.0.0 태그를 붙이지 말라"는 문장이 반복되고, v3.0.0 추적 이슈는 닫혔지만 평판표는 열려 있는 식으로 신호가 엇갈리기도 합니다. 새 오픈소스를 검토할 때는 **① 설치 프로그램이 무엇을 받는지 ② 문서가 어느 리비전 기준인지 ③ 벤치마크가 어떤 모드·힌트로 측정됐는지**를 먼저 확인하는 습관이 도입 실패를 줄입니다. 벤치마크 98.08%도 "블랙박스 + 취약점 태그 제공, 자체 보고"라는 조건 위에서 읽어야 합니다.

**셋째, 보안 도구일수록 기본값을 먼저 읽으세요.** 이 제품은 이름부터 보안 도구인데도 신선 설치의 **텔레메트리가 `basic`(추론·명령·관찰 포함)으로 미리 선택**돼 있고, **HITL 승인과 예산 상한은 기본 꺼짐**, 샌드박스는 **호스트당 공유 1개**입니다. 도입 체크리스트는 간단합니다 — ① 온보딩에서 텔레메트리 끄기(또는 사내망에서 쓰지 않기) ② `DECEPTICON_BUDGET__ENGAGEMENT_USD`·`DECEPTICON_HITL__ENABLED` 켜기 ③ 한 호스트에 한 인게이지먼트만 ④ `plan/roe.json`의 대상·제외·시간창을 서면 허가 범위와 대조 ⑤ 외부 LLM으로 자산 정보가 나가는 것이 규정상 가능한지 확인. 금융권처럼 망분리·내부 통제가 엄격한 조직이라면 ⑤가 도입 여부를 가르는 첫 관문이 될 것입니다.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요? 회사에서 상업적으로 써도 되나요?

저장소 코드는 **Apache-2.0**이라 무료로 쓰고 수정·재배포·상업적 사용이 가능합니다(저작권·라이선스 고지 유지). 다만 실제 실행에는 **LLM 사용료 또는 구독 허용량**이 들고, API 키 경로는 호출량만큼 과금됩니다. Apache-2.0은 "있는 그대로" 제공하며 보증·책임을 지지 않습니다. 사용에 앞서 대상 자산에 대한 **서면 허가**가 있어야 합니다.

### Q. 어떤 모델이나 API 키가 필요한가요?

**최소 하나의 LLM 자격**이면 됩니다. Anthropic·OpenAI·Gemini·MiniMax·DeepSeek·xAI·Mistral·OpenRouter·Nvidia NIM 같은 API 키, Claude·ChatGPT·Gemini Advanced·Copilot·SuperGrok·Perplexity 구독 OAuth, 또는 로컬 Ollama/vLLM 중 하나입니다. `decepticon onboard`에서 순서를 정하면 티어별 기본→폴백 체인이 자동으로 만들어집니다. 프로필은 `eco`(기본·비용 균형), `max`(고가치 타깃, 전부 HIGH), `test`(개발·CI, 전부 LOW)가 있습니다.

### Q. 최신 버전은 무엇이고, v3.0.0은 나왔나요?

**설치 가능한 최신 릴리스는 `v2.2.2`(2026-10-28, Python CLI + LangGraph Compose 스택)** 입니다. `main`은 Rust 이식과 **Quantum Agent** 런타임 전환을 진행 중이며, `docs/v3-parity.md`(2026-12-27)는 동등성 게이트 6개를 모두 Open으로 두고 **v3.0.0 태그를 금지**하고 있습니다. 게이트 추적 이슈 #1254는 2026-12-22 닫혔지만 v3.0.0 릴리스는 존재하지 않습니다. 도입은 v2.2.2를 기준으로 하되, `main` 문서의 새 기능과 혼동하지 마세요.

### Q. 데스크톱·모바일 앱이 있나요?

**둘 다 출시되지 않았습니다.** 데스크톱은 macOS·Windows·Linux용 **Early Access 대기자 명단**만 열려 있고, `clients/desktop`의 Tauri 워크 셸은 인스톨러에 포함되지 않으며 현재 OSS 런타임이 그 셸의 요청에 응답하지 않습니다. 모바일 앱은 공개 트리에서 시작되지 않았습니다. 웹사이트의 "사이트 미리보기" 영상·화면은 마케팅 데모이며 설치본이 아닙니다.

### Q. Windows에서도 돌아가나요?

네. Windows 10/11 **네이티브(amd64·arm64)** PowerShell 설치와 **WSL2(Ubuntu/Kali)** 를 모두 지원합니다. 네이티브는 Docker Desktop이 필요하고, 설치 스크립트를 파일로 내려받아 검토한 뒤 실행하도록 안내합니다. SmartScreen이나 Defender가 경고하면 보호 기능을 끄지 말고 메시지를 기록한 뒤 확인하세요.

### Q. nmap + 리포트 스캐너와 무엇이 다른가요?

OPPLAN 기반의 다단계 킬체인(정찰 → 침투 → 권한 상승 → 횡이동 → C2), 영구 tmux 세션에서 **인터랙티브 프롬프트를 자동 감지**해 후속 명령을 보내는 셸 처리, 킬체인·도메인별 전문 에이전트 16종(문서 목록은 18개 하위 에이전트), Neo4j 지식 그래프, 독립 발견 검증(Verifier)과 보고(Reporter), RoE 기계 강제가 차이입니다. 다만 공개된 성과는 XBOW 웹 CTF 104개에서의 **자체 보고 102/104(98.08%)** 이므로, 실제 조직 환경에서의 효과는 범위·시간·비용을 정해 직접 측정해야 합니다.

### Q. 회사 내부망에서 레드팀에 써도 되나요?

서면 위임을 받은 자산에만, 조직 규정·법 검토를 마친 뒤 쓰세요. 기술적으로도 ① 텔레메트리를 `off`로 하고 ② 외부 LLM 제공사로 자산 정보·추론이 전송되는 것이 허용되는지 확인 ③ 예산 상한과 HITL 승인을 켜고 ④ 호스트당 한 인게이지먼트만 돌리고 ⑤ `plan/roe.json`의 범위·시간창을 위임 범위와 대조해야 합니다. 자체 감사 보고서(2026-12-26)·보안 정책·최신 이슈도 도입 전에 확인하세요.

### Q. 한국어 문서가 있나요?

**한국어 README(`README_KO.md`)** 가 있습니다. 다만 영문 README보다 짧은 요약본이라 데스크톱 대기자 명단·일부 로드맵 세부는 영문에만 있고, `docs/` 아래 상세 문서(아키텍처·CLI·RoE 등)는 영어로 제공됩니다.

## 공식 링크 모음

- GitHub 저장소: [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) · [Releases](https://github.com/BitterSecurity/Decepticon/releases) · [v2.2.2](https://github.com/BitterSecurity/Decepticon/releases/tag/v2.2.2) · [Issues](https://github.com/BitterSecurity/Decepticon/issues) · [Discussions](https://github.com/BitterSecurity/Decepticon/discussions) · [v3.0.0 패리티 게이트 #1254](https://github.com/BitterSecurity/Decepticon/issues/1254) · [AutoBot Blue #1301](https://github.com/BitterSecurity/Decepticon/issues/1301) · [SECURITY.md](https://github.com/BitterSecurity/Decepticon/blob/main/SECURITY.md) · [LICENSE (Apache-2.0)](https://github.com/BitterSecurity/Decepticon/blob/main/LICENSE) · [CHAGELOG.md](https://github.com/BitterSecurity/Decepticon/blob/main/CHAGELOG.md) · [TELEMETRY.md](https://github.com/BitterSecurity/Decepticon/blob/main/TELEMETRY.md)
- 웹사이트·문서·패키지: [decepticon.red](https://decepticon.red) · [docs.decepticon.red](https://docs.decepticon.red) · [PyPI decepticon](https://pypi.org/project/decepticon/) · [AutoBot (별도 프리릴리스)](https://github.com/BitterSecurity/AutoBot) · [XBOW validation-benchmarks](https://github.com/BitterSecurity/xbow-validation-benchmarks)
- README: [English](https://github.com/BitterSecurity/Decepticon/blob/main/README.md) · [한국어](https://github.com/BitterSecurity/Decepticon/blob/main/README_KO.md) · [Türkçe](https://github.com/BitterSecurity/Decepticon/blob/main/README_TR.md)
- 핵심 문서: [시작하기](https://github.com/BitterSecurity/Decepticon/blob/main/docs/getting-started.md) · [셋업 가이드](https://github.com/BitterSecurity/Decepticon/blob/main/docs/setup-guide.md) · [CLI 레퍼런스](https://github.com/BitterSecurity/Decepticon/blob/main/docs/cli-reference.md) · [에이전트](https://github.com/BitterSecurity/Decepticon/blob/main/docs/agents.md) · [아키텍처](https://github.com/BitterSecurity/Decepticon/blob/main/docs/architecture.md) · [인게이지먼트 워크플로](https://github.com/BitterSecurity/Decepticon/blob/main/docs/engagement-workflow.md) · [RoE 프로비저닝](https://github.com/BitterSecurity/Decepticon/blob/main/docs/roe-provisioning.md) · [모델](https://github.com/BitterSecurity/Decepticon/blob/main/docs/models.md) · [런타임 제어](https://github.com/BitterSecurity/Decepticon/blob/main/docs/runtime-controls.md) · [지식 그래프](https://github.com/BitterSecurity/Decepticon/blob/main/docs/knowledge-graph.md) · [Blue Cell](https://github.com/BitterSecurity/Decepticon/blob/main/docs/features/blue-cell.md) · [REA 리버싱](https://github.com/BitterSecurity/Decepticon/blob/main/docs/features/rea-reversing.md) · [공격형 백신](https://github.com/BitterSecurity/Decepticon/blob/main/docs/offensive-vaccine.md)
- 보안·검증: [RoE 기계 강제](https://github.com/BitterSecurity/Decepticon/blob/main/docs/security/roe-machine-enforcement.md) · [보안 컨트롤](https://github.com/BitterSecurity/Decepticon/blob/main/docs/security/security-controls.md) · [샌드박스 격리](https://github.com/BitterSecurity/Decepticon/blob/main/docs/security/sandbox-isolation.md) · [위협 모델](https://github.com/BitterSecurity/Decepticon/blob/main/docs/security/decepticon-threat-model.md) · [v3.0.0 패리티 평판표](https://github.com/BitterSecurity/Decepticon/blob/main/docs/v3-parity.md) · [XBOW 비교](https://github.com/BitterSecurity/Decepticon/blob/main/docs/benchmark-comparison.md) · [2026-12-26 감사 보고서](https://github.com/BitterSecurity/Decepticon/blob/main/docs/2026-12-26_audit-decepticon-report.md) · [벤치마크 결과](https://github.com/BitterSecurity/Decepticon/blob/main/benchmark/results/README.md) · [제3자 라이선스](https://github.com/BitterSecurity/Decepticon/blob/main/THIRD_PARTY_LICENSES.md)

> 기준: 저장소 메타데이터(별 **26,015** · 포크 **4,510** · 구독자 133 · `open_issues_count` 79 = 열린 이슈 40 + 열린 PR 39 · 닫힌 이슈 217 · 닫힌 PR 1,725(병합 1,401) · Discussions 30 · 기여자 API 42명(익명 포함) · 생성 2025-06-06 21:55 KST · `pushed_at` 2026-12-28 06:33 KST · 최신 커밋 `1c135b3` · 기본 브랜치 `main` · 저장소 크기 약 347MiB · 라이선스 Apache-2.0 · 최신 릴리스 `v2.2.2` 2026-10-28 14:56 KST · 릴리스 88개 · PyPI `decepticon` 2.2.2 · 주제 태그 13개)는 2026-12-28 06:34~06:40 KST GitHub API·PyPI로 확인했습니다. 에이전트 구성·아키텍처·RoE 강제·보안 컨트롤·샌드박스 한계·텔레메트리·v2.2.2/v3.0.0 구분·벤치마크·요구 사양은 저장소 `README.md`·`README_KO.md`·`SECURITY.md`·`TELEMETRY.md`·`CHAGELOG.md`와 `docs/` 아래 `architecture.md`·`agents.md`·`getting-started.md`·`setup-guide.md`·`cli-reference.md`·`models.md`·`runtime-controls.md`·`engagement-workflow.md`·`roe-provisioning.md`·`v3-parity.md`·`benchmark-comparison.md`·`2026-12-26_audit-decepticon-report.md`·`security/*`·`features/*`를 대조했습니다. 이 글에서는 Decepticon을 직접 설치·실행하지 않았고 저장소 문서와 GitHub API·PyPI로 사실을 확인했습니다. 공식 문서·GitHub 링크는 2026-12-28 06:40 KST 기준 HTTP 200을 확인했습니다.
