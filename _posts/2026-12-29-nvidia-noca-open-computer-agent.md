---
layout: post
title: "[오픈소스 추천] NVIDIA/NOCA — 격리된 타깃 머신에서 데스크톱·브라우저·터미널을 조종하는 엔비디아의 컴퓨터 유즈 에이전트 & CLI (★ 14,116 · Apache-2.0 · v0.0.2)"
description: "격리된 OpenShell 샌드박스에서 데스크톱·브라우저·터미널을 조종하는 NVIDIA/NOCA 컴퓨터 유즈 에이전트 & CLI. 5가지 보안 통제, 설치·실행, 요구 사양과 운영 주의점을 정리합니다."
date: 2026-12-29 14:02:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "NOCA", "NVIDIA", "컴퓨터유즈에이전트", "AI에이전트", "보안격리"]
image:
  path: /images/noca-og.png
  alt: "NVIDIA/NOCA GitHub OpenGraph 카드 — NVIDIA Open Computer Agent (NOCA): a computer-use agent and CLI for desktop, browser, and terminal workflows on isolated target machines. — Contributors 5 · Issues 120 · Stars 14k · Forks 1k"
permalink: /nvidia-noca-open-computer-agent/
---

컴퓨터 유즈 에이전트(computer-use agent)는 사람처럼 화면을 보고, 마우스와 키보드를 움직이고, 브라우저를 열고, 터미널에 명령을 칩니다. API가 없는 오래된 데스크톱 앱도, 사내 포털도, 웹 브라우저도 그대로 쓸 수 있다는 점이 이 방식의 최대 장점이자 최대 위험이기도 합니다. 에이전트가 읽는 웹 페이지나 문서에 악의적인 지시가 들어 있을 수 있고, 그 상태로 에이전트가 내 계정 권한을 쥐고 있으면 피해는 작업 범위를 넘어 퍼질 수 있습니다. [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)는 이 문제를 정면으로 다루는 엔비디아의 오픈소스 **컴퓨터 유즈 에이전트이자 CLI**입니다.

저장소 한 줄 소개는 **“NVIDIA Open Computer Agent (NOCA): a computer-use agent and CLI for desktop, browser, and terminal workflows on isolated target machines.”** — 격리된 타깃 머신에서 데스크톱·브라우저·터미널 워크플로를 수행하는 컴퓨터 유즈 에이전트와 CLI라는 뜻입니다. README는 스스로를 “AI 에이전트의 안전한 컴퓨터 사용을 연구하는 연구자용 **실험적 툴킷(experimental toolkit)**”이라고 소개합니다. 저장소는 2026년 7월 21일에 열렸고(초기 이름은 **NemoCUA**였다가 12월에 NOCA로 개명), 이 글을 쓰는 **2026-12-29 14:03 KST** 기준 별 **14,116**개 · 포크 **1,269**개, **Apache-2.0** 라이선스, 주 언어는 **Python**(50.4%)이고 **Go**(37.6%)가 뒤를 잇습니다. 최신 릴리스는 2026년 12월 23일 13:48 KST에 공개된 **`v0.0.2`**입니다.

> **이미지 안내**: 맨 위 대표 이미지는 저장소의 GitHub OpenGraph 카드(`1200×600`)를 Chirpy 대표 박스 비율(40:21)에 맞춰 위아래에 흰 여백 15px씩을 넣어 `1200×630`으로 만든 것입니다. 카드에는 `NVIDIA/NOCA`, 저장소 설명 문장, NVIDIA 로고 아바타, 그리고 `5 Contributors · 120 Issues · 14k Stars · 1k Forks`가 찍혀 있습니다. 이 숫자는 카드가 만들어질 당시의 스냅샷이라 아래 표의 API 실측(★ 14,116 · 포크 1,269 · 열린 이슈 121 + 열린 PR 13 · 기여자 이름 있는 계정 5개)과 조금 다르며, 차이는 아래 ‘숫자 이야기’에서 풀어 두었습니다.

## 3줄 핵심 요약

- **에이전트는 샌드박스에, 컴퓨터는 타깃에 따로 둔다**: NOCA는 계획·실행·평가를 맡는 Python 에이전트를 NVIDIA **OpenShell** 샌드박스 안에서 돌리고, 별도 타깃 머신의 데스크톱(8000)·브라우저(8001)·터미널(8002) HTTPS 컨트롤러를 원격으로 조종합니다. 모델 키와 SSH 자격 증명은 호스트에만 남고 샌드박스로 들어가지 않습니다. ★ **14,116** · 포크 **1,269** · 열린 이슈 **121** + 열린 PR **13**(`open_issues_count` 134) · **Apache-2.0** · 최신 **`v0.0.2`**(2026-12-23 13:48 KST) · Python 50.4% + Go 37.6%.
- **승인·재조정·증거 기반 완료라는 5가지 통제를 모델 밖에서 강제한다**: 권한 분리, 관측에 묶인 행동(observation-bound action), 재실행 대신 재조정(reconciliation), 정확한 호출 단위 승인, 근거를 인용해야만 완료로 인정하는 평가자가 그것입니다. CLI(`noca`)는 macOS Apple Silicon·Linux·WSL2에서 돌고 Docker(유닉스 소켓)·Cosign·OpenShell v0.1.4(자동 다운로드)·Multipass 조합으로 우분투 24.04 데스크톱 VM을 띄워 `noca task start` 한 줄로 태스크를 돌립니다. 모델 없이 직접 컨트롤러를 두드리는 **Lite 모드**와 Codex 실행 모드도 있습니다.
- **성숙도와 경계를 먼저 봐야 한다**: README와 논문이 스스로 밝히듯 아직 `0.0.x` 연구용 툴킷이고, 에이전트는 **타깃 계정의 권한을 그대로 물려받습니다**. 승인·재조정·증거 게이트는 Native 런타임에만 붙고 Lite·Codex 경로에는 붙지 않습니다. 요구 사양 문서에는 “현재 패키지로는 리눅스 운영 호스트의 보호된 VM 저장소가 리눅스 타깃에 컨트롤러 배포를 끝내지 못한다”는 제약도 적혀 있으며, 12월 29일 현재 브라우저 텍스트에서 CJK 문자가 빠지는 버그(#217) 같은 열린 이슈가 121건 있습니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) · 표시 이름 **NVIDIA-Labs Open Computer Agent (NOCA)** · 기본 브랜치 `main` · **2026-07-22 07:04 KST** 생성(첫 커밋 7월 21일, 10월 15일 ‘initial commit for NemoCUA’, 12월 7일 NOCA로 개명) · 저장소 크기 **94,803 KB**(약 92.6 MB) · 파일 **3,952개**(재귀 트리 기준) · GitHub 주제 0개 · 공식 문서 [docs.nvidia.com/noca](https://docs.nvidia.com/noca/docs/overview) · Discussions 없음 · Pull requests 켜짐 |
| 별 · 포크 · 이슈 | ★ **14,116** · 포크 **1,269** · 구독자 **66** · `open_issues_count` **134** = **열린 이슈 121 + 열린 PR 13** · 이슈 누적 142개(열린 121 + 닫힌 21) · PR 누적 82개(열린 13 + 닫힌 69) · 기여자 REST API: 사람 계정 **5개**(`samsat701` 60커밋 · `abhipi` 43 · `ljoenvidia` 30 · `samirn-dev` 3 · `sanjsomayajula` 1) + `nv-automation[bot]` 1개 — 2026-12-29 14:03 KST GitHub API 조회 기준 |
| 릴리스 · 커밋 | 최신 **`v0.0.2`**(2026-12-23 13:48 KST · `0807956`) · **`v0.0.1`**(2026-12-17 04:56 KST · `9f8e546`) · 릴리스 2개·태그 2개 · `main` 누적 커밋 **140개** · 최신 커밋 `e95d9cd`(2026-12-29 07:47 KST, “Update open source checklist for NOCA v0.0.2 (#222)”) · 최근 푸시 2026-12-29 09:15 KST · 브랜치 30개 |
| 언어 · 라이선스 | **Python 5,394,277 B(50.4%)** · **Go 4,024,555 B(37.6%)** · MDX 1,067,952 B(10.0%) · Shell 146,979 B(1.4%) · Batchfile 22,336 B · Dockerfile 10,197 B · JavaScript 9,568 B · PowerShell 9,555 B · HTML 5,439 B · CSS 5,029 B · **Apache-2.0**(NVIDIA가 작성한 코드 기준, 제3자 구성요소는 자체 라이선스) |
| 요구 사양 | **운영 호스트**: Linux amd64/arm64(systemd 사용자 매니저) 또는 macOS Apple Silicon(launchd GUI 도메인), Windows는 **WSL2** · **Docker CLI + 리눅스 컨테이너 엔진**(절대 경로 `unix://` 소켓만) · **Cosign**(기본 이미지 서명 검증, 릴리스 서명 v3.1.3 기준) · `lsof` · **Multipass**(`vm create`용) · OpenShell **v0.1.4**(첫 실행 때 자동 다운로드) · 소스 빌드 Go 1.26.12, 에이전트 Python 3.12 + uv 0.12.7 · **모델 가중치 미포함**(OpenAI 호환 엔드포인트 필요) |
| 타깃 머신 | 관리형 Multipass VM(**Ubuntu 24.04 + Xfce**, `vm create`) · 기존 머신 등록(BYOVM, SSH 비밀번호 인증) · 운영 호스트 자체(`vm add local`) · 지원 OS: Linux amd64/arm64(**X11 필요**, Wayland 전용 미지원) · Windows amd64 · macOS arm64 · 브라우저는 Chrome/Chromium(CDP, **Safari 미지원**), 셸은 `/bin/bash` 또는 PowerShell |
| 구성 | **CLI**(Go, `noca`) · **Agent**(Python, Pydantic AI, 컨테이너 이미지 `ghcr.io/nvidia/noca`) · **컨트롤러 3종**(Computer HTTPS 8000 · Browser 8001 · Terminal 8002, 서명된 컨트롤러 패키지) · **문서 사이트**(Fern, `hosted_docs/`) |
| 실행 모드 | **Native**(플래너·실행자·평가자 에이전트가 자율 수행) · **Codex**(샌드박스 안에서 Codex 실행) · **Lite**(모델 없이 로컬 코딩 에이전트나 사람이 컨트롤러를 직접 호출) |
| 만든 곳 | **NVIDIA** — 저장소 [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) · 논문 [arXiv:2612.29645](https://arxiv.org/abs/2612.29645)(2026-12-17) · 연구 블로그 [Five Controls That Help Keep Computer-Use Agents Within Scope](https://research.nvidia.com/ai-security/five-controls-help-keep-computer-use-agents-within-scope)(2026-12-18) |

> **숫자 이야기**: 공식 OpenGraph 카드에는 **Contributors 5 · Issues 120 · Stars 14k · Forks 1k**가 찍혀 있습니다. 2026-12-29 14:03 KST API 실측과 맞는 값은 **Contributors 5**(사람 계정 5개 — `nv-automation[bot]`을 빼면 정확히 5개) · **Stars 14k**(14,116) · **Forks 1k**(1,269)입니다. **Issues 120**만 실측 **열린 이슈 121건**과 1건 다르며, 이는 카드 스냅샷 이후 이슈가 하나 더 열렸기 때문으로 보입니다. API의 `open_issues_count` **134**는 이슈와 PR을 합쳐 세는 값이라 **열린 이슈 121건 + 열린 PR 13건**으로 나눠 셌습니다(이슈 누적 142 = 열린 121 + 닫힌 21, PR 누적 82 = 열린 13 + 닫힌 69). 또 약 1시간 반 전 브리핑 조회(12:37 KST)의 ★ 14,099 · 포크 1,268에서 ★ 14,116 · 포크 1,269로 조금 움직였습니다. 숫자는 모두 조회 시점의 스냅샷입니다.

## 프로젝트 소개: ‘모델은 제안하고, 권한은 모델 밖이 쥔다’

### NemoCUA에서 NOCA로 — 5개월 남짓의 짧은 이력

- 저장소의 첫 커밋은 2026년 7월 21일 템플릿 초기화였고, 10월 15일에 **“initial commit for NemoCUA”**가 들어왔습니다. 이후 10~11월에 CLI·에이전트·컨트롤러를 한 저장소로 옮기는 정리(monorepo 마이그레이션, OpenShell v0.1.4 전환, 라이선스 공지·Fern 문서 이전)가 이어졌습니다.
- 12월 7일 **“Noca public name”**(#46), 12월 11일 명령·릴리스 자산 이름 변경(#49), 12월 15일 전체 리네임 완료(#50)를 거쳐 공개 이름이 **NVIDIA-Labs Open Computer Agent (NOCA)**로 바뀌었습니다. 같은 날 저장소 설명도 “desktop, browser, and terminal workflows on isolated target machines”로 정리됐습니다.
- 12월 17일 04:56 KST(UTC 12월 16일)에 **`v0.0.1`**이 공개됐고, 같은 날 **arXiv 논문**(arXiv:2612.29645v1, *NVIDIA-Labs Open Computer Agent (NOCA): Secure, Scalable Computer Use*)이 올라왔으며 12월 18일 NVIDIA Research 보안 블로그 글이 나왔습니다. 12월 23일 **`v0.0.2`**가 두 번째 릴리스입니다.
- 논문 저자는 Xuelin Li, Abhishek Pillai, Samir Kumar Nayak, Yuan Chen, Samyak Shrimali, Sanjana Somayajula, Michael Fu, Kris Murphy, Nicola Sessions 9명이며, README의 BibTeX도 이 논문을 인용합니다. NVIDIA는 NOCA를 “모델을 학습하는 프로젝트가 아니라, 에이전트 런타임과 통제 장치를 연구하는 프레임워크”라고 설명합니다.

### 왜 만들었나 — 영속적인 실제 머신에서 생기는 네 가지 문제

벤치마크 환경은 보통 회차마다 초기화되고 평가자가 최종 상태를 직접 들여다봅니다. 하지만 사람이 쓰는 실제 머신은 그렇지 않습니다. 논문은 영속적인 머신에서 컴퓨터 유즈 에이전트가 부딪히는 문제를 네 가지로 정리합니다.

1. **권한 문제**: 신뢰할 수 없는 웹 페이지나 문서를 읽으면서 사용자의 자격 증명을 쥐고 있으면, 그 권한 전체가 위험에 노출됩니다.
2. **결과를 보기 전에 실행되는 행동**: 행동이 먼저 일어나고 결과는 나중에 관측되면, 중복 실행이나 불확실한 상태가 남습니다.
3. **관측과 행동 사이의 화면 변화**(TOCTOU): 모델이 판단한 스크린샷과 실제로 클릭이 떨어지는 순간의 화면이 다르면 엉뚱한 창을 누르게 됩니다.
4. **근거 없는 완료 선언**: 모델이 “다 됐다”고 말하는 것은 완료의 증거가 아닙니다.

NOCA의 답은 **제안(proposal)과 권한(authority)의 분리**입니다. 모델은 계획·행동·완료 평가를 *제안*만 하고, 모델 바깥의 결정론적 런타임·컨트롤러·호스트 서비스가 무엇이 실제로 효력을 가지는지, 무엇까지 닿을 수 있는지, 언제 완료인지를 정합니다. 보안을 “모델이 늘 옳은 선택을 하리라”는 가정에 맡기지 않는다는 것입니다.

### 네 조각으로 나뉜 구조 — 호스트 · 샌드박스 · 타깃 · 런타임

- **운영 호스트(operator host)**: `noca` CLI, OpenShell 게이트웨이, 에이전트 샌드박스, 호스트 로컬 모델 라우터(고정 포트 8090)가 돕니다. 모델 제공자 키·도구 자격 증명·SSH 로그인은 여기 남고 샌드박스로 들어가지 않습니다.
- **에이전트 샌드박스**: NVIDIA **OpenShell** v0.1.4가 만든 격리 환경에서 Python 에이전트가 돕니다. 파일시스템·네트워크·프로세스 정책이 걸리고, 바깥으로는 선언된 허용 목록과 자기 타깃의 컨트롤러에만 닿습니다.
- **타깃 머신**: 실제로 조종당하는 데스크톱입니다. 타깃에는 NOCA가 설치한 **컨트롤러 3종**이 돕니다 — Computer(화면 캡처·접근성 트리·입력, HTTPS 8000), Browser(페이지 상태 인덱싱·탭·다운로드, `browser-use` + Chrome DevTools Protocol, HTTPS 8001), Terminal(영속 Bash/PowerShell 셸 + 파일 읽기·쓰기, HTTPS 8002). 셋 다 인증된 HTTPS API이고 연결할 때 베어러 토큰과 CA 신뢰를 샌드박스에 심습니다.
- **태스크 런타임**: 에이전트 안에서 돌며 모든 제안을 검증하고, 행동을 기록하고, 근거를 모아 완료를 판정합니다. 상태는 로컬 SQLite에 저장돼 일시정지·중단·재개·새 지시가 가능합니다.

한 줄로 요약하면 **“CLI가 VM과 샌드박스를 만들고 → 샌드박스 안 에이전트가 타깃 서비스에 HTTPS로 요청하고 → 모델 엔드포인트에 다음 행동을 묻고 → 라우터가 자격 증명을 대신 들고 나른다”**입니다. README는 이 구조로 VM 8대·샌드박스 8개·태스크 8개를 한 터미널에서 병렬로 돌리는 예시 영상을 싣고 있습니다.

### 저장소 구성 요소 4가지

| 구성요소 | 하는 일 | 시작점 |
| :--- | :--- | :--- |
| **CLI**(Go) | VM과 에이전트 샌드박스를 만들고 관리, 모델 요청 라우팅, 태스크 시작·모니터링 | [`docs/cli/README.md`](https://github.com/NVIDIA/NOCA/blob/main/docs/cli/README.md) |
| **Agent**(Python) | 컴퓨터·브라우저·터미널 도구로 계획·실행·결과 평가. OpenShell 샌드박스 안에서 실행 | [`agent/`](https://github.com/NVIDIA/NOCA/tree/main/agent) · [에이전트 문서](https://github.com/NVIDIA/NOCA/blob/main/agent/docs/README.md) |
| **VM 서비스(컨트롤러)** | 타깃 머신에서 화면·브라우저·터미널을 제어하는 HTTPS 서비스. GitHub 릴리스 아카이브로 배포되고 CLI가 설치 | [`docs/cli/README.md`](https://github.com/NVIDIA/NOCA/blob/main/docs/cli/README.md#vm-usage) |
| **문서 사이트** | 설정 가이드·아키텍처·CLI 레퍼런스. Fern으로 빌드 | [`hosted_docs/`](https://github.com/NVIDIA/NOCA/tree/main/hosted_docs) |

에이전트는 [Pydantic AI](https://ai.pydantic.dev) 위에 만들어졌고 컨테이너 이미지 `ghcr.io/nvidia/noca`로 배포됩니다. **플래너**(단계 제안), **실행자**(컴퓨터·브라우저·터미널 도구로 수행), **평가자**(태스크 요구사항 충족 여부 평가) 세 역할이 있습니다. 계획과 실행은 서로 다른 OpenAI 호환 엔드포인트를 쓸 수 있고, 평가자는 계획 모델 설정을 따릅니다. **모델 가중치는 번들되지 않습니다.** MCP 서버의 도구를 붙일 수 있고, 모델 없이 컨트롤러에 직접 요청을 보내는 **Lite 모드**도 있습니다.

### 다섯 가지 통제 — “모델 밖에서” 권한을 제한하는 방법

NVIDIA Research 블로그(12월 18일)와 논문이 정리한 핵심은 다음 다섯 가지입니다. 각각은 앞의 세 조건 — **제한된 권한(bounded authority)**, **의도한 효과만(intended effects only)**, **검증 가능한 결과(verifiable outcomes)** — 중 하나를 담당합니다.

1. **권한 분리(Separation of Authority)** — 위협 모델은 “샌드박스가 이미 뚫렸다”는 최악을 가정합니다. 호스트 자격 증명(모델 키·도구 자격 증명·SSH 로그인)은 샌드박스에 절대 들어가지 않고, 호스트가 중계하는 도구 호출과 승인은 **정확한 인수에 묶어 서명**해 위조·재전송을 막습니다. 샌드박스는 자기 타깃의 컨트롤러에만 닿고, 외부 통신은 선언한 허용 목록으로 좁힙니다.
2. **관측에 묶인 행동(Observation-bound Actions)** — 데스크톱 관측마다 식별자와 버전이 있고, 모든 제안 행동이 이를 함께 들고 다닙니다. 실행 직전에 컴퓨터 컨트롤러가 관측이 아직 최신인지, 포커스·기하·가림(preflight)이 그대로인지 실제로 검사하고, 화면이 바뀌었으면 행동을 거부하고 에이전트가 다시 관측합니다. 데이터베이스의 낙관적 동시성 제어와 같은 방식이고, 컨트롤러 안에서 검사하므로 NOCA 에이전트가 아닌 호출자에게도 똑같이 적용됩니다.
3. **재실행 대신 재조정(Reconciliation instead of Replay)** — 결과가 불확실한 중단 상황에서 단순 재시도는 같은 파일을 두 번 옮기거나 폼을 두 번 제출할 수 있습니다. NOCA는 **디스패치 전에 실행 중인 단계를 먼저 기록**하고, 중단 뒤에는 결과를 ‘불확실’로 표시해 타깃을 새로 관측해 해결하거나 기계가 답할 수 없으면 사람에게 묻습니다. 효과가 불확실한 행동은 재실행하지 않습니다.
4. **정확한 호출 승인(Exact-call Approvals)** — 사람의 승인은 **실제로 실행될 바로 그 호출과 인수**에 묶입니다. 데스크톱 행동의 인수에는 관측이 들어가므로 승인 하나가 관측된 화면 상태 하나를 덮습니다. 타깃이 바뀐 뒤 태스크를 재개하면 대기 중이던 승인은 무효가 됩니다. 호스트가 중계하는 도구의 승인은 호스트에 기록되고 한 번만 쓸 수 있습니다.
5. **증거로만 열리는 완료(Evidence-gated Completion)** — 플래너가 요청을 명시적 요구사항이 달린 타입화된 계획으로 쪼개고, 평가자가 요구사항마다 판정합니다. 런타임은 **모든 충족 요구사항이 실행 중 기록된 관측(스크린샷·페이지 상태·명령 출력)을 인용하고, 효과가 미해결인 행동이 없을 때만** 성공을 받아들입니다. 이는 “인용이 자격은 있지만 관련이 있는지는 평가자의 판단”이라는 한계까지 문서가 명시합니다.

이 다섯 가지는 Native 런타임에 들어 있는 것이라, 같은 컨트롤러를 Lite나 Codex 경로로 몰면 1~2번의 바깥 통제는 적용되지만 3~5번은 빠집니다. NVIDIA는 화이트페이퍼에서 진입 경로별로 어떤 보호가 적용되는지 표로 정리했다고 밝힙니다.

### 벤치마크 — README가 밝히는 숫자와 전제

README의 결과는 **NOCA 태스크 런타임(Native)** 으로 측정한 값입니다. OSWorld는 첫 숫자가 전부 성공(full success) 비율이고 괄호 안이 부분 점수 포함 비율입니다. 태스크당 한 번 시도, best-of-N 없이 벤치마크 자체 평가자로 채점했다고 합니다.

| 벤치마크 | 사용 모델 | 태스크 수 | 지표 | 결과 |
| :--- | :--- | ---: | :--- | ---: |
| OSWorld 1.0 | Claude Opus 5.5 | 360 | 전부 성공(부분 점수) | **88.1% (90.8%)** |
| OSWorld 2.1 | Claude Opus 5.5 | 108 | 전부 성공(부분 점수) | **44.4% (83.0%)** |
| WebArena-Verified | Claude Opus 5.5 | 678 / 812 | 통과율 | **76.4%** |
| MyPCBench | Claude Opus 4.8 | 184 | 완벽 수행 태스크 | **63.6%** |
| MyPCBench | GPT-5.6-sol | 184 | 완벽 수행 태스크 | **60.3%** |
| WeaveBench | Claude Opus 4.7 | 114 | 통과율(점수 0.80 이상) | **42.1%** |

- 데모 기록 런은 모든 역할에 **Claude Opus 5.5**(비전 지원, OpenAI 호환 엔드포인트)를 썼고, 플래너·평가는 추론 노력 max·출력 128,000토큰, 실행자는 high·65,536토큰, 비전 보조는 none·32,768토큰이었습니다. 응답은 스트리밍이었고 모델 요청 하나에 최대 1시간, 태스크 하나에 최대 15시간까지 돌았다고 합니다.
- 다만 CLI 기본 패키지 설정은 추론 노력·출력 한도를 정하지 않으므로 제공자 기본값이 적용되고, **모델 요청당 180초 제한**이 걸립니다. CLI에는 아직 바꾸는 옵션이 없어서 “CLI로 돌리면 기록된 설정과 정확히 같지는 않다”고 README가 적습니다(`noca router route add`의 `--timeout 600` 이상을 권장).
- 같은 모델을 쓰는 다른 하네스와 비교해 MyPCBench·WeaveBench에서 더 높았다고 주장하고, OSWorld 2.1 평균 부분 점수(83.0%) 기준으로 리더보드 1위라고 밝힙니다. 어디까지나 특정 모델·설정·태스크 세트에서 나온 숫자이니, 내 업무에 맞는지는 데모 하나로 직접 재 보는 것이 빠릅니다.

### 세 가지 실행 모드

| 모드 | 누가 행동을 고르나 | CLI 인터페이스 | 승인·재조정·증거 게이트 |
| :--- | :--- | :--- | :--- |
| **Native** | NOCA 에이전트가 설정된 모델 라우트로 자율 수행 | `task start`·상태·이벤트·승인·중단 | 적용 |
| **Codex** | 샌드박스 태스크 러너 안에서 Codex가 수행(Responses API 라우트) | 같은 자율 태스크 인터페이스 | 일부 빠짐 |
| **Lite** | 로컬 코딩 에이전트나 사람이 관측을 읽고 요청을 직접 고름(모델 라우트 불필요) | `task session`·`task view`·`task send` | 빠짐 |

### v0.0.2에서 달라진 것

- **모델 호환성 자동 설정**: Qwen, DeepSeek, Kimi, GLM, Gemma, Nemotron, Inkling 일부 릴리스에 대해 계획 스키마·도구 인수·스크린샷 좌표·도구 호출 방식을 자동으로 맞춥니다. 잘못된 인수나 제공자의 스키마 거부에 대한 모델별 복구도 추가됐습니다(기존 요청 한도·검증·승인 규칙은 그대로).
- `noca sandbox config set`·`view`·`reset`으로 일반 Native 샌드박스의 모델 호환 설정을 관리하고, 새 태스크를 시작할 때 `--model-config <file>`로 저장할 수 있습니다.
- Native·Codex 태스크에서 `noca task events --after <seq>` 증분 이벤트 폴링이 추가됐습니다.
- 저장소 안에 **Codex 하네스와 Docker 이미지 빌드**가 들어왔습니다(공유 태스크 저장소, 영속 이벤트, 브라우저·컴퓨터·터미널 도구).
- 수정: 시각 행동 뒤 스크린샷 중복 첨부, X11 다시 그리기 대기, 일부 모델의 스크린샷 좌표 매핑, 리눅스 샌드박스 링크, Multipass cloud-init 입력 등. 컨트롤러 런타임 SBOM 생성·검증, 벤치마크 결과·논문·연구 블로그 링크도 들어왔습니다.
- 업그레이드 주의: Codex 샌드박스는 이제 **로컬에서 빌드한 `noca-codex:local` 이미지**가 필요하고, 스크린샷 좌표가 픽셀에서 0~1000 격자로 바뀌는 모델은 **진행 중인 데스크톱 태스크를 끝낸 뒤에** 올려야 합니다.

## 어디에 쓰면 좋을까? (주요 활용처)

### 1. 컴퓨터 유즈 에이전트 보안 연구 — 격리·승인·증거를 한 변수씩 바꿔 보는 실험대

NOCA가 스스로 밝히는 첫 번째 용도입니다. 샌드박스 정책, 자격 증명 분리, 도구 승인이 에이전트의 접근과 행동을 얼마나 좁히는지 연구하고, 같은 컨트롤러·같은 격리 위에서 다른 에이전트를 돌려 비교할 수 있습니다. 개입(승인, 타깃 계정, 타깃 네트워크 정책)을 하나씩 바꿔 가며 “행동을 시도했는지 · 막혔는지 · 탐지했는지 · 목표를 달성했는지”를 기록하는 측정 방법도 논문에 실려 있습니다. 에이전트에게는 실험을 준비·초기화·채점하는 권한이 닿지 않도록 설계했다고 합니다.

### 2. ‘실제 머신’에서의 평가와 모델 비교

OSWorld 1.0·2.1, WebArena-Verified, MyPCBench, WeaveBench처럼 벤치마크를 돌릴 때, 계획 모델과 실행 모델을 따로 바꿔 볼 수 있고, 타깃 VM을 ‘준비된 베이스 이미지’에서 새로 복제해 매 실행을 같은 상태에서 시작할 수 있습니다. VM·샌드박스·태스크를 여러 개 동시에 굴리는 점대점 실험에도 적합합니다.

### 3. GUI밖에 없는 업무를 위한 격리된 ‘작업실’

오래된 데스크톱 앱, 사내 포털, 정부·기관 웹사이트처럼 API가 없는 소프트웨어는 컴퓨터 유즈 에이전트만이 다룰 수 있습니다. NOCA는 그 작업을 **나와 분리된 타깃 머신**에서 하도록 설계돼 있어, 실험 목적이면 우분투 VM 한 대를 통째로 ‘허름한 작업실’로 내줄 수 있습니다. 다만 타깃 계정 권한을 그대로 물려받는다는 점(아래 보안 절)을 먼저 이해하고, 작업에 필요한 권한만 가진 계정을 따로 만들어 주는 것이 전제입니다.

### 4. README에 실린 데모 5선 — 실제로 돌아간 기록

저장소의 [데모 디렉터리](https://github.com/NVIDIA/NOCA/tree/main/examples/demos)에는 요청 프롬프트, VM 준비 스크립트, 입력 파일까지 묶인 재현 가능한 태스크 5개가 있습니다.

| 데모 | 에이전트가 하는 일 | 기록된 실행 규모 |
| :--- | :--- | :--- |
| [사진 색 보정 복제](https://github.com/NVIDIA/NOCA/tree/main/examples/demos/gimp-color-grade) | 원본·편집본 사진 쌍의 느낌을 익혀 GIMP에서 다른 사진에 같은 색감을 입힘 | 약 30회 모델 요청 |
| [대시보드 GIF 시연](https://github.com/NVIDIA/NOCA/tree/main/examples/demos/dashboard-gif) | 화면 녹화기를 설치해 7쪽짜리 사이트를 클릭하며 돌아 다니고 1MiB 이하 GIF로 내보냄 | 약 80회 모델 요청 |
| [사진 촬영 장소 찾기](https://github.com/NVIDIA/NOCA/tree/main/examples/demos/photo-geolocation) | 거리 사진의 간판을 읽고 Google Street View에서 장면을 맞춰 좌표를 좁힘 | 약 30분 |
| [심박계 회로 기판 고치기](https://github.com/NVIDIA/NOCA/tree/main/examples/demos/kicad-heart-rate) | KiCad에서 빠진 아날로그 프런트엔드 칩을 회로도에 추가·배선하고 PCB 구리선을 라우팅 | 약 2.6시간 |
| [둘을 위한 기차 여행 예약](https://github.com/NVIDIA/NOCA/tree/main/examples/demos/train-booking) | 매진된 노선에서 좌석·도착 시각·비용 제약을 지켜 두 구간 기차 여정을 예약 | 약 1.7시간 |

가장 오래 걸린 두 기록은 각각 **약 260회·290회 모델 요청**을 썼고 대부분 스크린샷이 붙었습니다. 먼저 제공자 요금과 속도 한도를 확인하라고 README는 권합니다. 데모의 VM은 영상 속 그 머신이 아니라 Xfce 데스크톱이고, 일부는 Google Maps 같은 외부 서비스에 의존합니다.

### 5. 로컬 코딩 에이전트의 손발 — Lite 모드와 에이전트 스킬

`noca task view <target>`로 화면을 캡처하고 `noca task send <target> --service computer --method ... --path ...`로 요청을 한 번씩 보낼 수 있습니다. 이 Lite 경로에는 모델 라우트가 필요 없어 **내가 쓰는 로컬 코딩 에이전트가 판단하고 NOCA는 격리된 손발 역할**만 합니다. 거기에 `noca agent-skill install`을 실행하면 CLI에 번들된 **`noca-cli` 스킬**이 Codex·Claude·공용 에이전트 스킬 디렉터리에 설치돼, 코딩 에이전트가 명령 사용법을 스스로 익힙니다. 이 구조는 [bytedance/deer-flow](/bytedance-deer-flow-superagent-harness/)처럼 샌드박스를 두고 에이전트가 스스로 도구를 쓰는 하네스 계열, [Blood Browser](/blood-browser-lightweight-headless-browser/)처럼 같은 브라우저 자동화를 가볍게 하려는 도구와 비교해서 읽으면 재미있습니다.

### 6. MCP 도구와 사내 앱 연결, 그리고 선택적 입력 가드레일

MCP 서버의 도구를 샌드박스에 붙일 수 있고, 호스트가 중계하는 도구 호출은 호스트에 기록되고 한 번만 쓰는 승인을 받습니다. `noca guardrail start`로 **NeMo Guardrails** 기반 입력 사전 점검을 켤 수도 있습니다(기본은 꺼짐). OAuth가 필요한 MCP 서버는 호스트 자격 증명을 유지하도록 설계돼 있습니다.

### 7. 보안·플랫폼 엔지니어에게: “모델 밖으로 권한 빼기”의 참고 구현

직접 쓰지 않더라도, 에이전트 도구 승인·샌드박스 격리·감사 로그를 설계하는 팀이라면 읽어 볼 만한 설계 문서가 많습니다. 같은 엔비디아의 LLM 취약점 스캐너 [NVIDIA/garak](/nvidia-garak-llm-vulnerability-scanner/)이 “모델을 공격해 약점을 찾는” 쪽이라면, NOCA는 “에이전트를 뚫었다고 가정하고 권한을 어떻게 가둘지”를 다루는 쪽입니다. 공격 표면을 로컬에서 돌려 보는 [openhackai/OpenHack](/openhack-ai-security-scanner-pentest/)과 함께 보면 AI 보안의 양쪽을 한 벌로 훑을 수 있습니다.

## 어떻게 쓰는지 (설치부터 실행까지)

NOCA는 **운영 호스트**(CLI·게이트웨이·샌드박스·라우터)와 **타깃 머신**(실제 데스크톱)을 나눠 둡니다. 같은 기계일 수도 있지만 요구 사항은 따로입니다. 아래는 공식 Quickstart(v0.0.2 기준)를 한국어 독자를 위해 풀어 쓴 순서입니다. 모든 명령은 Bash 한 창에서 이어서 실행하고, `NOCA_TAG`처럼 릴리스 버전은 **CLI·컨트롤러·에이전트 이미지에 같은 태그**를 씁니다.

### ① 사전 준비 — 운영 호스트와 타깃

- **운영 호스트**: Linux amd64/arm64(systemd 사용자 매니저·`systemctl --user` 동작) 또는 **macOS Apple Silicon**(로그인된 launchd GUI 도메인). Windows는 **WSL2**(Linux CLI + systemd + 유닉스 소켓 도커). Intel macOS용 CLI는 있지만 관리형 OpenShell 런타임이 없어 게이트웨이·샌드박스 경로는 지원하지 않습니다.
- **도구**: `noca` CLI, Docker CLI와 **리눅스 컨테이너 엔진**(절대 경로 `unix://` 소켓만 허용 — TCP·SSH 도커 엔드포인트 거부), **Cosign**(기본 이미지 검증용, `/usr/bin`, `/usr/local/bin`, `/opt/homebrew/bin`에서 찾고 없으면 `NOCA_COSIGN_BIN`에 절대 경로), `lsof`, Multipass(`vm create`를 쓸 때만).
- macOS에서 Colima를 쓴다면 대표 명령은 이렇습니다.

```bash
brew install docker colima cosign
brew install --cask multipass
colima start
export DOCKER_HOST="unix://$HOME/.colima/default/docker.sock"
docker info        # Server: Name: colima, OSType: linux
cosign version     # GitVersion: 줄 확인
multipass list     # 목록 또는 No instances found.
```

- Linux에서는 Docker 엔진과 `cosign`(`NOCA_COSIGN_BIN`으로 경로 지정 가능), `lsof`, `curl`, `tar`, `sha256sum`을 준비하고 `export DOCKER_HOST="unix:///var/run/docker.sock"`를 씁니다. 자격 증명 백엔드 설정은 CLI를 설치한 뒤 ②에서 이어갑니다.

### ② CLI 설치와 OpenShell 게이트웨이

```bash
NOCA_TAG=v0.0.2
curl -fsSL "https://github.com/NVIDIA/NOCA/releases/download/$NOCA_TAG/install.sh" | NOCA_INSTALL_VERSION="$NOCA_TAG" sh
export PATH="$HOME/.local/bin:$PATH"
noca version        # noca 0.0.2 를 커밋·빌드 날짜와 함께 출력
```

`install.sh`는 운영 호스트에 맞는 `noca_<version>_<os>_<arch>.tar.gz`를 받아 `checksums.txt`의 SHA-256과 대조한 뒤 `~/.local/bin`에 설치합니다(설치 디렉터리는 `NOCA_INSTALL_DIR`로 변경). 소스에서 빌드하려면 Go 1.26.12 이상에서 `go build -o noca .`입니다.

**Linux·WSL2만** 타깃을 등록하기 전에 자격 증명 백엔드를 설정하고 점검합니다(macOS는 건너뜁니다).

```bash
noca credentials configure --backend secret-service
noca credentials doctor
```

이어서 게이트웨이를 켭니다.

```bash
noca gateway start  # 첫 실행 때 OpenShell v0.1.4를 내려받아 관리형 사용자 서비스로 시작
noca gateway status # connected 확인
```

### ③ 모델 라우터 — `noca/planning`과 `noca/general`

퀵스타트는 NVIDIA API 카탈로그([build.nvidia.com](https://build.nvidia.com))에서 키와 모델 ID 두 개를 받으라고 안내합니다. 두 모델 모두 Chat Completions와 **강제 도구 호출(forced tool call)**을 지원해야 하고, 일반 모델은 스크린샷을 받아야 합니다(같은 모델을 둘 다에 써도 됩니다). 라우터에는 NVIDIA 외에 `nvcf`·`openai`·`anthropic`·`local` 타입 프로바이더를 붙일 수 있습니다.

```bash
read -r -s -p 'NVIDIA API key: ' NVIDIA_API_KEY
export NVIDIA_API_KEY
read -r -p 'Planning model ID: ' PLANNING_MODEL
read -r -p 'Vision-capable general model ID: ' GENERAL_MODEL

noca router provider create --name docs-nvidia --type nvidia \
  --base-url https://integrate.api.nvidia.com --from-existing
noca router route add --alias noca/planning --provider docs-nvidia \
  --model "$PLANNING_MODEL" --timeout 600
noca router route add --alias noca/general --provider docs-nvidia \
  --model "$GENERAL_MODEL" --timeout 600

noca router start          # 호스트 로컬 고정 포트 8090
noca router status         # Status: running (PID …)
noca router route list     # 두 라우트 확인
```

라우터는 키를 시작한 터미널 환경에서 읽어 가고, 샌드박스는 `http://host.openshell.internal:8090/v1`로 라우터에 닿습니다. **제공자 자격 증명은 샌드박스 밖에 머뭅니다.**

### ④ 타깃 데스크톱 만들기 — Multipass VM 또는 기존 머신

```bash
noca vm create --service-tag "$NOCA_TAG"   # Ubuntu 24.04 + Xfce 데스크톱 VM 생성·컨트롤러 설치
noca vm list
read -r -p 'Target name from vm list: ' TARGET_VM
noca vm test "$TARGET_VM"
noca vm services status "$TARGET_VM"       # computer·browser·terminal 서비스 준비 확인
```

- macOS/Linux는 Multipass로 Ubuntu 24.04 데스크톱 VM을 만들고 **View desktop** URL(noVNC 터널)을 출력합니다. 처음 쓰면 `noca-vm-base` 베이스 VM을 새로 만들고, 이미 있으면 거기에 설치된 컨트롤러를 복제합니다.
- **Windows(WSL2)**는 WSL 안에서 Multipass VM을 만들지 못하므로, **SSH로 접근 가능한 기존 우분투 데스크톱**(활성 X11 세션·비밀번호 인증·sudo)을 `noca vm add --service-tag "$NOCA_TAG"`로 등록합니다. 이때 WSL2 호스트와 샌드박스 모두 타깃의 컨트롤러 포트 8000·8001·8002에 닿아야 합니다.
- 자기 데스크톱을 타깃으로 쓰려면 `noca vm add local`을 씁니다.
- 참고: 리눅스 운영 호스트에서는 이 `vm create` 경로의 관리형 컨트롤러 배포가 현재 패키지로 끝나지 않는다고 요구 사양 문서에 적혀 있습니다(아래 보안 절 5번).

### ⑤ 샌드박스 만들고 타깃에 링크하기

```bash
noca sandbox create --name docs-native --base-tag "$NOCA_TAG" --pull-policy always
noca sandbox link docs-native "$TARGET_VM"
noca sandbox info docs-native    # linked VM 확인
noca router probe docs-native    # 샌드박스→라우터 연결 확인(모델 호출은 하지 않음)
```

샌드박스를 만들 때 CLI는 `ghcr.io/nvidia/noca` 이미지를 받아 **내장 공개 키로 Cosign 서명을 검증**하고, 검증된 매니페스트 다이제스트로 샌드박스를 만듭니다. `--codex`는 Codex 런타임, `--lite`는 Lite용 샌드박스, `--parser`는 선택적 Omniparser 라우트를 켭니다.

### ⑥ 첫 태스크 — 스크린샷을 찍어 화면을 설명하게 하기

```bash
noca task start docs-native --task-id docs-screenshot-1 \
  --query 'Take a screenshot of the current desktop and describe what is visible. Do not interact with applications or change files on the target.'

noca task status docs-native --task-id docs-screenshot-1   # completed(succeeded) 또는 입력 대기까지 반복
noca task events docs-native --task-id docs-screenshot-1 --limit 100
noca task result docs-native --task-id docs-screenshot-1   # 최종 답 확인
```

`task start`의 확인 응답은 “시작했다”는 뜻일 뿐 완료가 아닙니다. 결과는 **View desktop** 창에서 눈으로 본 화면과 비교하고, 이벤트에서 스크린샷 관측·저장된 산출물 참조를 찾아 답의 근거를 확인하라고 문서는 안내합니다.

### ⑦ 에이전트가 입력이나 승인을 요구할 때

```bash
noca task feedback list docs-native --task-id docs-screenshot-1     # 대기 중인 요청 확인
read -r -p 'Approval request ID: ' REQUEST_ID
noca task respond docs-native --task-id docs-screenshot-1 \
  --request-id "$REQUEST_ID" --decision approve                    # 질문이면 --message '답변'
noca task start docs-native --task-id docs-screenshot-1            # --query 없이 재개
```

승인은 기본으로 켜져 있습니다. 질문에는 `--message`로 답하고, 같은 태스크를 이어 갈 때는 `--query`를 붙이지 않습니다. 새 실험은 새 태스크 ID로 시작합니다.

### ⑧ 정리

```bash
noca sandbox destroy docs-native
noca vm destroy "$TARGET_VM"      # WSL2에서 vm add로 등록한 타깃은 등록만 해제, 외부 머신은 남음
```

남기고 싶은 결과·산출물을 먼저 저장한 뒤 지웁니다. 게이트웨이와 라우터는 그대로 둡니다.

### ⑨ Lite 모드 — 모델 없이 직접 요청하기

```bash
noca sandbox create --name docs-lite --lite --base-tag "$NOCA_TAG"   # Lite용 샌드박스
noca sandbox link docs-lite "$TARGET_VM"
noca task view docs-lite            # 스크린샷과 state_id 캡처
noca actions                        # 서비스별 Lite 요청 모양 확인
noca task session start docs-lite --session-id lite-1
noca task send docs-lite --service computer --method <method> --path <path> --json '<body>'
noca task session status docs-lite --session-id lite-1
noca task session terminate docs-lite --session-id lite-1 --status succeeded
```

Lite는 로컬 코딩 에이전트가 관측을 해석하고 각 컨트롤러 요청을 고르는 인터페이스입니다. 모델 라우트가 필요 없지만, 승인·재조정·증거 기반 완료 같은 Native 런타임의 통제는 붙지 않습니다.

### ⑩ 에이전트 스킬 설치와 단독 실행

```bash
noca agent-skill install     # 번들된 noca-cli 스킬을 Codex·Claude·공용 디렉터리에 설치
```

에이전트만 따로 돌려 볼 수도 있습니다. Python 3.12와 uv가 필요하고, `agent/` 디렉터리에서 `uv sync --locked --no-dev` 뒤 `noca-agent --help`로 확인합니다.

```bash
noca-agent --config agent.toml config --check
noca-agent --config agent.toml run --task-id demo \
  --query "Open the text editor and save a file named hello.txt containing 'hello'" \
  --mode sequential
```

단독 실행에서는 기본적으로 타깃을 바꿀 수 있는 모든 행동 전에 멈춰 승인을 기다리고, `--approve-tools`를 주면 그 태스크의 도구 실행을 미리 승인합니다. 기존 파일을 덮어쓰는 전송은 여전히 묻습니다.

### ⑪ CLI 명령 한눈에

| 묶음 | 대표 명령 | 하는 일 |
| :--- | :--- | :--- |
| 게이트웨이 | `gateway start` · `status` · `stop` · `destroy` | OpenShell 게이트웨이 시작·조회·중지·삭제 |
| 태스크 | `task start` · `status` · `events` · `logs` · `stop` · `result` · `feedback list` · `respond` | 태스크 시작·재개, 상태·이벤트·로그 조회, 협조적 중지, 승인·응답 |
| 샌드박스 | `sandbox create` · `destroy` · `info` · `list` · `link` · `unlink` · `upload` · `log` · `tools` | 샌드박스 생성·링크·파일 업로드·TUI 로그 |
| 라우터 | `router start` · `status` · `route add/list/remove` · `provider create/update/list/delete` · `probe` | 모델 라우트·프로바이더·연결 점검 |
| VM | `vm create` · `add` · `list` · `test` · `services status/start/stop/restart` · `tunnel` · `dashboard` · `credentials` | 타깃 VM 생성·등록·점검·대시보드·터널 |
| Lite | `task view` · `task session start/status/terminate` · `task send` · `actions` | 모델 없는 직접 제어 |
| 기타 | `version` · `completion` · `agent-skill install` · `guardrail start/disable` | 버전·셸 완성·에이전트 스킬·NeMo Guardrails |

### ⑫ 포트·환경 변수·자원 요약

| 항목 | 값 |
| :--- | :--- |
| 컨트롤러 포트(타깃) | Computer **HTTPS 8000** · Browser **HTTPS 8001** · Terminal **HTTPS 8002**(등록한 CA와 베어러 토큰 사용) |
| 샌드박스→라우터 | `http://host.openshell.internal:8090/v1` (라우터는 호스트 고정 포트 8090) |
| 프로바이더 타입 | `nvidia` · `nvcf` · `openai` · `anthropic` · `local` · 라우트 별칭 기본값 `noca/planning` · `noca/general` |
| 환경 변수 | `NOCA_*` 접두사로 통일(`NOCA_TAG`, `NOCA_INSTALL_DIR`, `NOCA_COSIGN_BIN`, `NOCA_CREDENTIAL_ROOT` 등) · 에이전트 단독 실행은 `NOCA_AGENT_MODELS__DEFAULT__API_KEY`, `NOCA_AGENT_SERVICES__AUTH_TOKEN` |
| 호스트 상태 | 기본 디렉터리 `~/.noca`(설정·자격 증명·게이트웨이 등록·VM 기록) · 컨트롤러 기본 설치 경로 Linux `/opt/noca/services`, macOS `~/.noca/services`, Windows `%TEMP%/noca-services` |
| 릴리스 자산 크기 | `v0.0.2` CLI 아카이브: darwin_arm64 13.2 MB · linux_amd64 13.9 MB · linux_arm64 13.1 MB · darwin_amd64 13.9 MB · 컨트롤러 패키지: linux x86_64 161 MB · linux arm64 155 MB · macOS arm64 81 MB · Windows zip 82.6 MB |
| 릴리스 다운로드(누적) | `v0.0.2` linux_amd64 CLI 6,032회 · darwin_arm64 2,347회 · linux x86_64 컨트롤러 3,863회 · Windows 컨트롤러 zip 3,817회 · `v0.0.1`도 대략 비슷한 규모 |

## 보안 · 운영 시 꼭 챙길 주의사항

### 1. 위협 모델의 전제 — “샌드박스가 뚫렸다”고 가정한다

논문과 블로그는 “에이전트가 읽은 것에 속아 완전히 장악됐다면(attacker code running in the sandbox)”을 출발점으로 삼습니다. 그래서 호스트 자격 증명(모델 키·도구 자격 증명·SSH 로그인)을 샌드박스에 넣지 않고, 중계 호출과 승인을 정확한 인수에 묶어 서명하며, 샌드박스의 출구를 선언된 허용 목록으로 좁혔습니다. **내가 운영 정책을 바꿀 때 이 전제를 무너뜨리는 선택**(예: 모델 키를 샌드박스 환경 변수에 직접 넣기, `--skip-image-verification`의 상시 사용, 타깃에 과한 권한의 계정 부여)을 하지 않는 것이 기본입니다.

### 2. 타깃 계정의 권한을 그대로 물려받는다 — “경계는 여기까지”

NOCA 문서에서 가장 솔직한 부분입니다. 컨트롤러는 **타깃 사용자 세션을 통해** 행동하므로, 에이전트는 그 계정의 권한을 전부 가집니다. 인터페이스 하나를 좁혀도 다른 경로로 같은 효과가 납니다. 터미널 컨트롤러로 명령을 돌릴 수도 있고, 데스크톱 입력으로 터미널을 열어 같은 명령을 칠 수도 있으며, 데이터는 브라우저·명령·클립보드 어느 쪽으로도 나갈 수 있습니다. 따라서 **타깃 계정에는 그 워크플로가 실제로 필요로 하는 만큼의 접근만 주고**, 효과가 실제로 일어나는 지점에서 범위를 강제하라고 권합니다. 테스트용 VM이라면 스냅숏이나 새 복제본에서 시작하는 것이 안전합니다.

### 3. 승인·재조정·증거 완료는 Native 런타임에만 붙는다

OpenShell·호스트·컨트롤러의 통제는 모든 샌드박스 진입 경로에 적용되지만, **도구 승인·재조정·증거 기반 완료는 Native 런타임이 추가하는 것**입니다. Codex 샌드박스나 Lite 모드, 직접 요청으로 같은 컨트롤러를 몰면 그 통제 없이 돕니다. Lite는 “내가 직접 판단하는 만큼만 안전하다”는 점을 알고 써야 합니다.

### 4. 이미지 서명 검증과 `--skip-image-verification`

- 기본 에이전트 이미지는 `ghcr.io/nvidia/noca:latest`이고, CLI에 내장된 공개 키(`security/cosign.pub`)로 **Cosign 서명을 기본 검증**합니다. 서명이 없거나, 검증기를 못 찾거나, 다이제스트·저장소 신원이 맞지 않으면 샌드박스를 만들기 전에 멈춥니다. 캐시된 이미지나 `--pull-policy never`여도 검증은 그대로 돕니다.
- 정상 검증 플래그는 **`--skip-image-verification`**입니다. 로컬에서 만든 서명 없는 개발 이미지(`noca-agent:dev`)에만 명시적으로 쓰고, 생성할 때마다 샌드박스 메타데이터에 `image_verification_skipped: true`가 기록됩니다. 이 플래그는 그 생성 한 번에만 적용되고, 컨트롤러 패키지 서명 검증은 끄지 못합니다.
- **Codex 이미지 경로는 Native 이미지 서명 키 검사를 하지 않습니다.** v0.0.2부터 Codex 샌드박스는 Docker 데몬에 로컬로 빌드해 둔 `noca-codex:local` 이미지가 필요합니다.
- 컨트롤러 아카이브는 서명된 매니페스트(`noca-service-package-manifest+jws`)와 짝으로 배포되고 CLI 안에서 검증됩니다. 릴리스 서명 도구는 Cosign **v3.1.3** 기준이며, 현재 서명 형식은 `--insecure-ignore-tlog`로 투명 로그 검사를 끄고 검증합니다(문서가 한계로 명시).

### 5. 운영 호스트 제약 — 문서에 적힌 것부터 확인한다

- **“현재 패키지로는 리눅스 운영 호스트의 보호된 VM 저장소가 리눅스 타깃에 관리형 컨트롤러 배포를 끝내지 못한다.”** (요구 사양 문서의 *Managed deployment availability*) CLI 프로비저닝 경로의 제약이고, 단독 컨트롤러는 TLS 인증서·개인 키·베어러 토큰 파일로 따로 배포할 수 있다고 적혀 있습니다. 리눅스 호스트에서 바로 시작하려는 사람은 이 문장을 먼저 봐야 합니다.
- **Intel macOS**용 CLI는 있지만 관리형 OpenShell 런타임이 없어 게이트웨이·샌드박스 워크플로는 Apple Silicon·Linux·WSL2만 지원합니다.
- **WSL2**에서는 Multipass VM을 만들지 못하므로 SSH로 닿는 기존 우분투 데스크톱이 있어야 합니다.
- **자격 증명 백엔드**: 리눅스는 잠금 해제된 Secret Service 로그인 컬렉션 또는 `systemd-creds --user` 기반 systemd 백엔드 중 하나를 써야 합니다. 잠김·사용 불가·거부된 백엔드는 **평문으로 떨어지지 않고 실패**하며, 메타데이터 백업만으로 다른 기계에서 OS 암호화 비밀을 복구할 수 없습니다.

### 6. 타깃 세션 요구 — 화면이 있어야 조종할 수 있다

- **리눅스 타깃**: X11 데스크톱이 필수입니다(시각 캡처·입력). Wayland 전용 세션은 그 경로를 제공하지 않습니다. 의미 기반 제어에는 AT-SPI 레지스트리가 필요합니다.
- **Windows 타깃**: 로그인·잠금 해제된 대화형 데스크톱이 필요하고, SSH 세션이나 세션 0의 서비스로는 안 됩니다. 보안 데스크톱과 더 높은 무결성 수준의 앱은 캡처·입력을 제한합니다.
- **macOS 타깃**: 로그인·잠금 해제된 Aqua 세션이 필요하고, 실제 설치된 `computer_controller` 실행 파일에 **화면 기록·손쉬운 사용** 권한을 주고 컨트롤러를 다시 시작해야 합니다(개발용 Python 프로세스는 권한 신원이 다릅니다).
- 세션 유지가 조건입니다. **로그아웃·화면 잠금·원격 데스크톱 연결 해제**로 디스플레이가 사라지면 캡처나 입력이 막힐 수 있습니다.

### 7. 네트워크 포트·VNC·로컬 접근

- 컨트롤러는 **HTTPS 8000·8001·8002**로 직접 통신하고, SSH는 프로비저닝과 파일 전송에만 씁니다. Firewall은 쓰는 경로만 열어 두세요. `127.0.0.1`은 샌드박스 안에서 샌드박스 자신을 가리키므로, 로컬 타깃도 등록 시 기록된 닿을 수 있는 주소를 씁니다.
- 대시보드용 VM에는 **VM별 VNC 비밀번호**를 만들어 `~/.noca/credentials.json`에 저장하고, 원시 VNC 서비스는 VM 네트워크 인터페이스에 열립니다. Multipass noVNC는 localhost 터널을 거치도록 안내하고, BYOVM의 noVNC는 네트워크가 허용할 때 바로 VM 호스팅 URL을 쓸 수 있습니다. VM 네트워크를 넓게 공유하는 환경이라면 이 부분을 점검하세요.
- 라우터는 호스트 루프백에만 묶도록 바뀌었습니다(12월 15일 커밋 “Restrict router to loopback”). `noca vm credentials <name>`과 `credentials read <ref> --raw`는 자격 증명을 **의도적으로 드러내는** 명령이니 로그·화면 공유에 주의합니다.
- VNC·컨트롤러 토큰·모델 키는 서로 별개 자격 증명입니다. GitHub API 토큰, GHCR 도커 자격 증명, 모델 API 키를 섞어 쓰지 말고 **명령 인수에 비밀 값을 넣지 말라고** 문서는 거듭 강조합니다(`--password-stdin` 사용).

### 8. 비용 — “모델 요청이 몇 백 번”이 기본값일 수 있다

데모 두 건이 각각 약 260·290회 모델 요청을 썼고 대부분 스크린샷이 첨부됐습니다. OSWorld 같은 긴 태스크는 최대 15시간까지 돌았습니다. 제공자 요금·속도 한도를 먼저 보고, 에이전트 단독 실행에서는 예산·재시도 설정([Budgets, retries and audit](https://github.com/NVIDIA/NOCA/blob/main/agent/docs/guides/budgets-and-audit.md))과 CLI의 요청 타임아웃(기본 180초, 라우트 `--timeout`)을 함께 조정하세요.

### 9. 아직 0.0.x 실험적 툴킷이다 — 열린 이슈에서 읽은 것들

릴리스가 두 개(`v0.0.1`, `v0.0.2`)뿐이고, 12월 29일 기준 열린 이슈 121건·열린 PR 13건이 있습니다. 최근 이슈만 봐도 쓰기 전에 알아 둘 만한 것이 많습니다.

- **#217**: 브라우저 컨트롤러 `content` 명령이 ASCII로 매핑되지 않는 문자를 지워 **CJK(한국어 포함)와 비ASCII 문자가 모두 빠진다** — 오류 없이 조용히 사라집니다. 한글 웹페이지 텍스트를 읽히려면 이 버그가 고쳐질 때까지 주의해야 합니다.
- **#220**: macOS arm64에서 `computer_controller`가 시작하지 않아 `noca vm add local`이 실패한다는 보고(12-28).
- **#223**: Docker 샌드박스가 슈퍼바이저 준비 전에 종료되는 `ControlSupervisorStartFailed`.
- **#216·#212**: Windows 11/WSL2에서 게이트웨이 시작(TLS CA 인증서 누락), BYOVM 등록(`acquire VM service lock: EOF`) 실패 보고 두 건.
- **#205**: macOS Colima 환경에서 샌드박스 도구 실행이 `execution_error`로 실패하고 Multipass 브리지 서브넷의 VM에 라우팅되지 않는다는 보고.
- **#199**: macOS에서 `noca vm create`의 cloud-init 대기가 “No route to host”로 실패하는 보고.
- **#209·#208·#200**: 터미널 리더가 비UTF-8 1바이트에 멈추거나, 표준 입력을 읽는 명령이 완료 표식을 삼키거나, 터미널 출력이 무한정 커져 OOM이 날 수 있다는 보고.
- **#207**: Anthropic 스트리밍에서 SSE 줄 형식·크기에 따라 텍스트가 빠지는 버그.
- **#213·#211·#210**: Gemini의 잘못된 `computer_action` JSON이 한 단계를 실패시키거나, 중복 위치 인수로 계획 단계가 조용히 빠지거나, 대문자 `LOCALHOST` MCP URL이 호스트 중계 배치를 우회하던 문제. 상위 PR(#221~#226)이 12월 28~29일에 열려 있어 수정이 진행 중입니다.

보안 취약점은 GitHub 공개 이슈가 아니라 [NVIDIA PSIRT](https://www.nvidia.com/en-us/security/)와 [보안 취약점 제출 폼](https://www.nvidia.com/object/submit-security-vulnerability.html)(이메일 `psirt@nvidia.com`)으로 신고합니다. NVIDIA는 버그 바운티 프로그램은 없지만 조정된 공개 정책에 따라 외부 신고를 고지한다고 밝힙니다.

### 10. 라이선스와 재배포

- NVIDIA가 작성한 프로젝트 코드는 **Apache-2.0**(NOTICE 포함)이고, 제3자 구성요소는 자체 라이선스를 유지합니다. 에이전트 이미지는 NVIDIA가 관리하는 Ubuntu 24.04 베이스(`nvcr.io/nvidia/base/ubuntu:24.04`) 위에 빌드되고, 이미지의 GPL·LGPL 사용 내역과 라이선스 감사 문서(`compliance/`, `THIRD_PARTY_NOTICES.md`)를 함께 배포합니다. 사내 배포 전에는 이미지·컨트롤러 패키지에 포함된 제3자 고지를 확인하세요.
- 문서가 “실험적(experimental) 연구용 툴킷”이며 “제공되는 그대로(AS IS)”라고 밝히므로, 운영 업무 자동화에 바로 넣기보다 격리된 랩 환경에서 평가한 뒤 결정하는 편이 안전합니다.

## 오늘의 실무 포인트 (인사이트)

1. **“제안은 모델, 권한은 모델 밖”은 NOCA만의 이야기가 아니다.** 사내 AI 에이전트·자동화 도구를 만들 때, 모델이 “무엇을 할지” 고르게 하되 “무엇이 실제로 효력을 가지는지”는 결정론적 코드가 정하게 하는 패턴을 그대로 가져올 수 있습니다. 프롬프트 인젝션 방어를 “모델이 잘 버티길”에 기대지 않는 구조입니다.
2. **관측에 행동을 묶는 낙관적 동시성 제어는 GUI 자동화의 오류율과 보안을 동시에 줄인다.** “스크린샷 버전 N을 보고 누른 버튼”만 실행하고, 화면이 그 사이 바뀌었으면 거부한 뒤 다시 관측하라는 설계는 RPA·브라우저 자동화를 직접 만들 때도 그대로 차용할 가치가 있습니다.
3. **중단 후 ‘재시도’가 아니라 ‘재조정’이다.** 송금·예약·파일 전송처럼 두 번 일어나면 안 되는 행동은 디스패치 전에 먼저 기록하고, 결과가 불확실하면 새 관측으로 확인하거나 사람에게 묻습니다. 에이전트를 업무에 붙일 때 가장 사고가 잦은 지점이 바로 이 재시도입니다.
4. **승인은 ‘행동’이 아니라 ‘정확한 호출·정확한 화면 상태’에 묶어야 한다.** 타깃이 바뀐 뒤 재개하면 기존 승인을 무효화하는 것, 호스트 중계 도구 승인을 1회용으로 두는 것이 좋은 예입니다. 승인 UI를 만들 때 ‘승인한 그 순간의 인수’를 저장해 두어야 합니다.
5. **완료 선언은 근거 인용 없이는 인정하지 않는다.** NOCA의 평가자는 요구사항마다 실행 중 기록된 관측을 인용해야만 통과입니다. 다만 문서가 스스로 “인용이 자격이 있음을 확인할 뿐, 그 관측이 요구사항을 증명하는지는 평가자의 판단”이라고 한계를 적어 두었는데, 이 겸손한 문장이 오히려 이 프로젝트를 신뢰하게 만듭니다.
6. **보안 연구 프레임워크는 ‘경계가 어디서 끝나는지’를 먼저 적는다.** “에이전트가 타깃 계정 권한을 그대로 갖는다”, “Lite·Codex에는 승인이 없다”를 숨기지 않고 쓴 문서는, 도입 여부를 판단하는 사람에게 가장 중요한 자료입니다. 에이전트 도구를 고를 때 이 절이 있는지부터 보는 습관이 좋습니다.
7. **지금의 실용적 사용법**: 0.0.x·이슈 121건·문서화된 배포 제약을 감안하면, (a) 리눅스 운영 호스트가 리눅스 타깃에 컨트롤러를 관리형 배포하는 경로는 아직 막혀 있고 (b) macOS arm64·WSL2 초기 설정 실패 보고가 잇따르며 (c) 한국어 페이지는 #217의 영향을 받습니다. 당장은 **보안 연구·평가 실험용**으로 macOS Apple Silicon에서 Multipass VM과 함께 소규모로 시험해 보고, 리눅스 호스트를 쓴다면 저 배포 제약이 풀렸는지부터 확인하는 것이 현실적입니다.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요? 라이선스는요?

코드는 **Apache-2.0**으로 무료 공개돼 있습니다(제3자 구성요소는 자체 라이선스). 다만 에이전트를 돌리려면 OpenAI 호환 모델 엔드포인트가 필요하고 모델 가중치는 포함되지 않으므로, 모델 API 요금은 별도로 듭니다.

### Q. 한 줄로 뭐 하는 건가요?

격리된 OpenShell 샌드박스 안의 AI 에이전트가, 별도의 타깃 머신에서 데스크톱(스크린·마우스·키보드)·브라우저(Chrome/Chromium CDP)·터미널(Bash/PowerShell)을 조종하는 **컴퓨터 유즈 에이전트 + CLI**입니다. CLI가 VM·샌드박스·모델 라우팅·태스크 모니터링을 맡습니다.

### Q. 어떤 운영체제에서 돌아가나요?

운영 호스트는 **macOS Apple Silicon**, **Linux amd64/arm64**, **Windows WSL2**입니다. 타깃은 Linux amd64/arm64(X11 필요)·Windows amd64·macOS arm64를 지원하고, 관리형 VM은 Multipass의 **Ubuntu 24.04 + Xfce**입니다. Intel Mac용 CLI는 있지만 관리형 OpenShell 런타임은 없습니다.

### Q. GPU가 필요한가요?

NOCA는 모델을 학습하거나 가중치를 번들하지 않고, 모델은 라우터를 통해 외부 엔드포인트로 호출합니다. 문서의 요구 사양에 GPU는 없습니다. 무거운 것은 모델이 아니라 Docker·VM·스크린샷 처리 쪽입니다.

### Q. 어떤 모델을 쓸 수 있나요?

Chat Completions와 **강제 도구 호출**을 지원하고, 일반(general) 역할은 스크린샷을 받을 수 있어야 합니다. 라우터 프로바이더 타입은 `nvidia`, `nvcf`, `openai`, `anthropic`, `local`이 있고, OpenAI 호환 엔드포인트라면 됩니다. `v0.0.2`는 Qwen·DeepSeek·Kimi·GLM·Gemma·Nemotron·Inkling 일부 릴리스용 호환 설정을 자동으로 붙입니다. 데모 기록은 Claude Opus 5.5를 썼고, 벤치마크에는 Opus 5.5·4.8·4.7과 GPT-5.6-sol이 등장합니다.

### Q. 설치 명령을 한 줄로?

공식 안내는 릴리스의 `install.sh`를 받아 `NOCA_INSTALL_VERSION="v0.0.2"`를 넘겨 `sh`로 실행하는 한 줄입니다(`curl -fsSL`로 내려받는 주소는 릴리스 `v0.0.2` 자산의 `install.sh`). 이어서 `export PATH="$HOME/.local/bin:$PATH"`, `noca version`, `noca gateway start` 순서입니다. 사전에 Docker(유닉스 소켓)·Cosign·Multipass(VM을 만들 경우)가 준비돼 있어야 합니다. 설치 스크립트 내용을 먼저 확인하고 싶다면 같은 릴리스에서 `install.sh`와 `checksums.txt`를 내려받아 검증 후 실행하세요.

### Q. 첫 태스크를 바로 돌리려면?

먼저 타깃 데스크톱(`noca vm create`)과 샌드박스(`noca sandbox create`, `noca sandbox link`)를 만들고, 모델 라우터(`noca router start`)를 켠 뒤 `noca task start <sandbox> --task-id <id> --query "..."`를 실행합니다. 이어 `noca task status`, `noca task result`, `noca task events`로 확인합니다.

### Q. 타깃은 꼭 VM이어야 하나요?

아니요. Multipass 관리형 VM(`vm create`), SSH로 닿는 기존 머신(`vm add`, BYOVM), 운영 호스트 자체(`vm add local`) 중에서 고를 수 있습니다. 다만 에이전트가 **타깃 계정의 권한을 그대로** 물려받으므로, 내가 매일 쓰는 계정을 그대로 내주기보다 전용 계정이나 격리된 VM을 권합니다.

### Q. Lite 모드는 뭐가 다른가요?

모델 라우트 없이 사람이나 로컬 코딩 에이전트가 `noca task view`로 화면을 캡처하고 `noca task send`로 컨트롤러 요청을 한 번씩 보내는 방식입니다. 유연하지만 Native 런타임의 승인·재조정·증거 기반 완료는 적용되지 않습니다.

### Q. 승인을 매번 받지 않게 할 수 있나요?

단독 실행하는 `noca-agent`에서는 `run`에 `--approve-tools`를 주면 그 태스크의 도구 실행을 미리 승인합니다(기존 파일 덮어쓰기 전송은 여전히 질문). CLI 경유 태스크는 기본적으로 “타깃을 바꿀 수 있는 행동” 앞에서 멈춰 `noca task respond --decision approve`를 기다립니다. 승인을 없애는 대신 타깃 계정과 네트워크 권한을 좁히는 쪽이 안전합니다.

### Q. 한국어 웹페이지를 읽게 할 수 있나요?

주의가 필요합니다. 2026-12-29 기준 열린 이슈 **#217**(브라우저 `content` 명령이 CJK·비ASCII 문자를 조용히 지움)이 있습니다. 터미널·스크린샷 경로는 별개지만, 브라우저 페이지 본문 텍스트를 인덱싱해 읽는 경로는 이 버그가 고쳐졌는지 릴리스 노트를 확인하세요.

### Q. 어떤 사람이 만들고 유지하나요?

NVIDIA의 소규모 팀입니다. 12월 29일 기준 사람 기여자 계정은 5개(`samsat701`, `abhipi`, `ljoenvidia`, `samirn-dev`, `sanjsomayajula`)이고 자동화 봇 1개가 더 있습니다. 최근 커밋 대부분은 `samsat701`과 `abhipi`가 올렸고, 공개된 지 2주 남짓 된 0.0.x 프로젝트라 유지보수 속도는 꽤 빠릅니다.

### Q. 아쉬운 점이나 한계는 무엇인가요?

- **실험적 0.0.x**: 릴리스 2개, 열린 이슈 121건·열린 PR 13건, 초기 설정 관련 macOS·WSL2 버그 보고가 잇따릅니다(#220, #216, #212, #205, #199).
- **리눅스 호스트→리눅스 타깃 관리형 배포 제약**이 문서에 적혀 있습니다.
- **타깃 계정 권한 상속**과 **Native 전용 통제**라는 보안 경계를 이해하지 않으면 오히려 위험합니다.
- **비용**: 데모 한 건이 모델 요청 260~290회, 최대 15시간까지 갑니다.
- **한국어**: 브라우저 본문에서 CJK 문자가 빠지는 버그(#217)가 열려 있습니다.
- 리눅스 타깃은 X11 필수, Safari 미지원 등 데스크톱 세션 조건이 까다롭습니다.

## 원문 및 관련 링크

- GitHub 저장소: [https://github.com/NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) · 공식 문서 [docs.nvidia.com/noca/docs/overview](https://docs.nvidia.com/noca/docs/overview) · Quickstart [docs.nvidia.com/noca/docs/quickstart](https://docs.nvidia.com/noca/docs/quickstart)
- 논문: [NVIDIA-Labs Open Computer Agent (NOCA): Secure, Scalable Computer Use (arXiv:2612.29645)](https://arxiv.org/abs/2612.29645) · 연구 블로그 [Five Controls That Help Keep Computer-Use Agents Within Scope](https://research.nvidia.com/ai-security/five-controls-help-keep-computer-use-agents-within-scope) · 화이트페이퍼 미리보기 [noca-whitepaper-preview.pdf](https://github.com/NVIDIA/NOCA/blob/main/whitepaper/noca-whitepaper-preview.pdf)
- 저장소 문서: [README.md](https://github.com/NVIDIA/NOCA/blob/main/README.md) · [CLI 문서](https://github.com/NVIDIA/NOCA/blob/main/docs/cli/README.md) · [에이전트 README](https://github.com/NVIDIA/NOCA/blob/main/agent/README.md) · [에이전트 문서](https://github.com/NVIDIA/NOCA/blob/main/agent/docs/README.md) · [아키텍처](https://github.com/NVIDIA/NOCA/blob/main/docs/architecture.md) · [플랫폼 요구 사양](https://github.com/NVIDIA/NOCA/blob/main/hosted_docs/docs/quickstart/requirements.mdx) · [설치](https://github.com/NVIDIA/NOCA/blob/main/hosted_docs/docs/quickstart/installation.mdx) · [플랫폼 오버뷰](https://github.com/NVIDIA/NOCA/blob/main/hosted_docs/docs/overview.mdx) · [데모 태스크 5선](https://github.com/NVIDIA/NOCA/tree/main/examples/demos) · [서명된 에이전트 이미지](https://github.com/NVIDIA/NOCA/blob/main/docs/signed-agent.md) · [자격 증명 저장](https://github.com/NVIDIA/NOCA/blob/main/docs/credential-storage.md) · [SECURITY.md](https://github.com/NVIDIA/NOCA/blob/main/SECURITY.md) · [CHANGELOG.md](https://github.com/NVIDIA/NOCA/blob/main/CHANGELOG.md)
- 릴리스: [v0.0.2](https://github.com/NVIDIA/NOCA/releases/tag/v0.0.2) · [v0.0.1](https://github.com/NVIDIA/NOCA/releases/tag/v0.0.1) · [전체 릴리스](https://github.com/NVIDIA/NOCA/releases) · [이슈 #217 (CJK 문자 누락)](https://github.com/NVIDIA/NOCA/issues/217) · [이슈 #220 (macOS arm64 컨트롤러)](https://github.com/NVIDIA/NOCA/issues/220) · [이슈 #223 (Docker 샌드박스 슈퍼바이저)](https://github.com/NVIDIA/NOCA/issues/223)
- 샌드박스 기반: [NVIDIA/OpenShell](https://github.com/NVIDIA/OpenShell)(현재 `ai-openshell/openshell`, Apache-2.0, ★ 22,844, 12-29 조회) · 컨테이너 이미지 `ghcr.io/nvidia/noca`
- 관련 글: [오픈소스 추천 카테고리](/category/github-picks/) · [NVIDIA/garak — LLM 취약점 레드티밍 스캐너](/nvidia-garak-llm-vulnerability-scanner/) · [openhackai/OpenHack — 로컬 AI 보안 스캐너](/openhack-ai-security-scanner-pentest/) · [bytedance/deer-flow — 오픈소스 SuperAgent 하네스](/bytedance-deer-flow-superagent-harness/) · [Blood Browser — 경량 헤드리스 브라우저](/blood-browser-lightweight-headless-browser/) · [affaan-m/ECC — 에이전트 하네스 시스템](/affaan-m-ecc-agent-harness-system/) · [wrong-nebula/sculta — Rust 헤드리스 3D 엔진](/sculta-rust-headless-3d-modeling-engine/) · [Thysrael/Horizon — 개인 AI 뉴스 레이더](/horizon-personal-ai-news-radar/)

> 기준: 저장소 메타데이터(별 14,116 · 포크 1,269 · 구독자 66 · `open_issues_count` 134 = 열린 이슈 121 + 열린 PR 13 · 이슈 누적 142 · PR 누적 82 · 기여자 REST API 사람 계정 5개 + 봇 1개 · 생성 2026-07-22 07:04 KST · 최근 푸시 2026-12-29 09:15 KST · 기본 브랜치 `main` · 누적 커밋 140개 · 최신 커밋 `e95d9cd` 2026-12-29 07:47 KST · 릴리스 2개·태그 2개 · 최신 릴리스 `v0.0.2` 2026-12-23 13:48 KST · `v0.0.1` 2026-12-17 04:56 KST · 저장소 크기 94,803 KB · 파일 3,952개 · GitHub 언어 Python 5,394,277 B + Go 4,024,555 B + MDX 1,067,952 B + Shell 146,979 B + 기타 · Apache-2.0 · 홈페이지 docs.nvidia.com/noca/docs/overview · 조회 2026-12-29 14:03 KST GitHub API 기준). OpenGraph 카드(Contributors 5 · Issues 120 · Stars 14k · Forks 1k)는 스냅샷으로 실측과 차이가 있습니다.
