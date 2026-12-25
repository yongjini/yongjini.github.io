---
layout: post
title: "[GitHub 트렌딩] 2026년 12월 4주차 주간 인기 프로젝트 TOP 10"
description: "[GitHub 트렌딩] 2026년 12월 4주차 GitHub Trending Weekly 인기 오픈소스 TOP 10을 정리했습니다. 코딩 에이전트와 AI 스킬 생태계, Rust+GPUI 앱 Argus, NVIDIA garak LLM 취약점 스캐너, Immich까지 소개합니다."
date: 2026-12-25 20:25:00 +0900
future: false
categories: ["GitHub 트렌딩"]
tags: ["GitHub", "오픈소스", "트렌딩", "AI 에이전트", "Rust", "보안"]
image:
  path: /images/github-trending-2026-12-25.png
---

이번 주(2026년 12월 4주차) **GitHub Trending Weekly**에서 가장 많은 관심을 받은 오픈소스 프로젝트 **TOP 10**을 정리했습니다. AI 코딩 에이전트와 스킬 생태계가 계속 주도하는 가운데, **Rust + GPUI** 기반 네이티브 데스크톱 앱과 **LLM 보안 점검** 도구가 눈에 띄게 치고 올라온 한 주였습니다.

> 기준: `github.com/trending?since=weekly` 조회 시점(2026-12-25 KST) 표시 순위 및 스타 수 기준. 순위와 주간 증가 스타는 조회 시점에 따라 달라질 수 있습니다.

## 한눈에 보는 TOP 10

| 순위 | 프로젝트 | 언어 | 누적 별 | 주간 별 | 한 줄 요약 |
| :---: | :--- | :---: | :---: | :---: | :--- |
| 1 | [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | TypeScript | ★ 12,609 | +★ 9,476 | 코딩 에이전트로 만드는 시네마틱 런치 필름·모션 디자인 |
| 2 | [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | C++ | ★ 12,751 | +★ 2,094 | AI 학습·추론 워크로드용 고성능 분산 파일 시스템 |
| 3 | [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | Python | ★ 10,747 | +★ 3,416 | 웹사이트를 타입 안전 API 클라이언트로 리버스 엔지니어링 |
| 4 | [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | Rust | ★ 14,383 | +★ 3,757 | 로컬 SQLite·BYOK 기반 프라이빗 회의 AI 노트패드 |
| 5 | [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | HTML | ★ 75,796 | +★ 3,798 | 바이브 코딩에서 에이전틱 엔지니어링으로 넘어가는 실전 가이드 |
| 6 | [NVIDIA/garak](https://github.com/NVIDIA/garak) | Python | ★ 13,123 | +★ 2,487 | LLM 취약점 자동 스캐너 |
| 7 | [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | ★ 43,610 | +★ 3,183 | 개인용 AI 트레이딩 에이전트 |
| 8 | [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | Python | ★ 54,999 | +★ 3,231 | 재사용 가능한 AI 에이전트 스킬 3,946+종 카탈로그 |
| 9 | [Ray-lea/Argus](https://github.com/Ray-lea/Argus) | Rust | ★ 36,779 | +★ 11,887 | Rust + GPUI Kit 기반 현대적 Windows 작업 관리자 |
| 10 | [immich-app/immich](https://github.com/immich-app/immich) | TypeScript | ★ 123,982 | +★ 2,210 | 고성능 셀프호스팅 사진·동영상 관리 솔루션 |

---

## 프로젝트별 상세 설명

### 1. Leonxlnx/cinetic

**TypeScript** · 누적 **★ 12,609** · 이번 주 **+★ 9,476**

<a href="https://github.com/Leonxlnx/cinetic" target="_blank" rel="noopener"><img src="https://opengraph.githubassets.com/1/Leonxlnx/cinetic" alt="Leonxlnx/cinetic GitHub 미리보기" style="width:100%;max-width:680px;border-radius:10px;border:1px solid var(--main-border-color,#d0d7de);margin:0.5rem 0 0.75rem;" loading="lazy"></a>

- **무슨 프로젝트인가?** 코딩 에이전트가 코드로 **시네마틱 제품 런치 영상과 모션 디자인**을 디렉팅하고 제작할 수 있게 해 주는 프로젝트입니다.
- **주목 포인트:** 개발자가 에프터이펙트 같은 영상 툴을 배우지 않고도, 제품 설명과 코드만으로 프로모션 영상을 뽑아내는 흐름이 빠르게 커지고 있습니다.

### 2. deepseek-ai/3FS

**C++** · 누적 **★ 12,751** · 이번 주 **+★ 2,094**

<a href="https://github.com/deepseek-ai/3FS" target="_blank" rel="noopener"><img src="https://opengraph.githubassets.com/1/deepseek-ai/3FS" alt="deepseek-ai/3FS GitHub 미리보기" style="width:100%;max-width:680px;border-radius:10px;border:1px solid var(--main-border-color,#d0d7de);margin:0.5rem 0 0.75rem;" loading="lazy"></a>

- **무슨 프로젝트인가?** DeepSeek이 공개한 **AI 학습·추론 워크로드 전용 고성능 분산 파일 시스템**입니다.
- **주목 포인트:** GPU 클러스터의 병목이 연산보다 데이터 I/O로 옮겨 가는 상황에서, 대용량 학습 데이터를 빠르게 먹이는 인프라 오픈소스라는 점이 강점입니다.

### 3. kalil0321/reverse-api-engineer

**Python** · 누적 **★ 10,747** · 이번 주 **+★ 3,416**

<a href="https://github.com/kalil0321/reverse-api-engineer" target="_blank" rel="noopener"><img src="https://opengraph.githubassets.com/1/kalil0321/reverse-api-engineer" alt="kalil0321/reverse-api-engineer GitHub 미리보기" style="width:100%;max-width:680px;border-radius:10px;border:1px solid var(--main-border-color,#d0d7de);margin:0.5rem 0 0.75rem;" loading="lazy"></a>

- **무슨 프로젝트인가?** 임의의 웹사이트 동작을 분석해 **타입이 지정된 API 클라이언트**로 역설계(Reverse Engineering)해 주는 도구입니다. Claude Code, Codex, Cursor, OpenCode와 함께 동작합니다.
- **주의할 점:** 자동화·연동 개발에는 매우 강력하지만, 대상 서비스의 이용약관(ToS)·권한 범위·보안 정책을 반드시 확인한 뒤 자기 서비스나 허가된 환경에서만 써야 합니다.

### 4. fastrepl/anarlog

**Rust** · 누적 **★ 14,383** · 이번 주 **+★ 3,757**

<a href="https://github.com/fastrepl/anarlog" target="_blank" rel="noopener"><img src="https://opengraph.githubassets.com/1/fastrepl/anarlog" alt="fastrepl/anarlog GitHub 미리보기" style="width:100%;max-width:680px;border-radius:10px;border:1px solid var(--main-border-color,#d0d7de);margin:0.5rem 0 0.75rem;" loading="lazy"></a>

- **무슨 프로젝트인가?** 회의방에 봇을 초대하지 않고, **로컬 SQLite와 BYOK(내 API 키)** 방식으로 동작하는 프라이빗 AI 회의 노트패드입니다. Rust + GPUI 네이티브 앱으로, Granola의 오픈소스 대안을 표방합니다.
- **주목 포인트:** "민감한 회의 내용을 외부 서버에 맡기기 싫다"는 수요와 Rust 네이티브 GUI 흐름이 정확히 만났습니다.

### 5. shanraisshan/claude-code-best-practice

**HTML** · 누적 **★ 75,796** · 이번 주 **+★ 3,798**

<a href="https://github.com/shanraisshan/claude-code-best-practice" target="_blank" rel="noopener"><img src="https://opengraph.githubassets.com/1/shanraisshan/claude-code-best-practice" alt="shanraisshan/claude-code-best-practice GitHub 미리보기" style="width:100%;max-width:680px;border-radius:10px;border:1px solid var(--main-border-color,#d0d7de);margin:0.5rem 0 0.75rem;" loading="lazy"></a>

- **무슨 프로젝트인가?** 단순 '바이브 코딩'을 넘어 **에이전틱 엔지니어링**으로 넘어가기 위한 Claude Code 실전 모범 사례 모음입니다.
- **주목 포인트:** 누적 별이 **7.5만**을 넘겼습니다. 이제는 "AI를 쓰느냐 마느냐"가 아니라 "규칙·프롬프트·검증 워크플로를 어떻게 설계하느냐"가 생산성 격차를 가릅니다.

### 6. NVIDIA/garak

**Python** · 누적 **★ 13,123** · 이번 주 **+★ 2,487**

<a href="https://github.com/NVIDIA/garak" target="_blank" rel="noopener"><img src="https://opengraph.githubassets.com/1/NVIDIA/garak" alt="NVIDIA/garak GitHub 미리보기" style="width:100%;max-width:680px;border-radius:10px;border:1px solid var(--main-border-color,#d0d7de);margin:0.5rem 0 0.75rem;" loading="lazy"></a>

- **무슨 프로젝트인가?** NVIDIA의 오픈소스 **LLM 취약점 스캐너**입니다. 모델·엔드포인트를 대상으로 다양한 공격 시나리오를 돌려 취약점을 점검합니다.
- **주목 포인트:** 사내 챗봇·에이전트 도입이 늘면서, 웹/WAS 취약점 점검처럼 **LLM 레드티밍을 CI·보안 심의 절차에 포함**하려는 움직임이 커지고 있습니다.

### 7. HKUDS/Vibe-Trading

**Python** · 누적 **★ 43,610** · 이번 주 **+★ 3,183**

<a href="https://github.com/HKUDS/Vibe-Trading" target="_blank" rel="noopener"><img src="https://opengraph.githubassets.com/1/HKUDS/Vibe-Trading" alt="HKUDS/Vibe-Trading GitHub 미리보기" style="width:100%;max-width:680px;border-radius:10px;border:1px solid var(--main-border-color,#d0d7de);margin:0.5rem 0 0.75rem;" loading="lazy"></a>

- **무슨 프로젝트인가?** 홍콩대 데이터 사이언스 그룹(HKUDS) 계열에서 공개한 **개인용 AI 트레이딩 에이전트**입니다.
- **주의할 점:** 아이디어와 리서치 참고용으로는 흥미롭지만, 실전 매매 적용 시에는 데이터 지연·슬리피지·규제·손실 통제 장치를 훨씬 보수적으로 검증해야 합니다.

### 8. sickn33/agentic-awesome-skills

**Python** · 누적 **★ 54,999** · 이번 주 **+★ 3,231**

<a href="https://github.com/sickn33/agentic-awesome-skills" target="_blank" rel="noopener"><img src="https://opengraph.githubassets.com/1/sickn33/agentic-awesome-skills" alt="sickn33/agentic-awesome-skills GitHub 미리보기" style="width:100%;max-width:680px;border-radius:10px;border:1px solid var(--main-border-color,#d0d7de);margin:0.5rem 0 0.75rem;" loading="lazy"></a>

- **무슨 프로젝트인가?** Claude Code, Codex, Cursor, Gemini CLI 등에서 바로 재사용할 수 있는 **AI 에이전트 스킬 3,946+종**을 모은 저장소입니다. CLI·MCP·플러그인을 함께 지원합니다.
- **주의할 점:** 최근 스킬 마켓에서 **악성·과권한 스킬** 이슈도 잦은 만큼, 설치 전 반드시 스크립트 내용과 요청 권한을 직접 검토하는 습관이 필요합니다.

### 9. Ray-lea/Argus

**Rust** · 누적 **★ 36,779** · 이번 주 **+★ 11,887**

<a href="https://github.com/Ray-lea/Argus" target="_blank" rel="noopener"><img src="https://opengraph.githubassets.com/1/Ray-lea/Argus" alt="Ray-lea/Argus GitHub 미리보기" style="width:100%;max-width:680px;border-radius:10px;border:1px solid var(--main-border-color,#d0d7de);margin:0.5rem 0 0.75rem;" loading="lazy"></a>

- **무슨 프로젝트인가?** **Rust와 GPUI Kit**으로 만든 현대적인 Windows 작업 관리자입니다. 이번 주 TOP 10 중 주간 별 증가 폭이 **+★ 11,887**로 가장 큽니다.
- **주목 포인트:** 무거운 Electron 대신 가볍고 빠른 Rust 네이티브 GUI를 선택하는 흐름이 뚜렷합니다.

### 10. immich-app/immich

**TypeScript** · 누적 **★ 123,982** · 이번 주 **+★ 2,210**

<a href="https://github.com/immich-app/immich" target="_blank" rel="noopener"><img src="https://opengraph.githubassets.com/1/immich-app/immich" alt="immich-app/immich GitHub 미리보기" style="width:100%;max-width:680px;border-radius:10px;border:1px solid var(--main-border-color,#d0d7de);margin:0.5rem 0 0.75rem;" loading="lazy"></a>

- **무슨 프로젝트인가?** 개인 서버(NAS·홈서버)에 직접 띄우는 **고성능 사진·동영상 관리 솔루션**입니다. 누적 별이 **12.3만**을 넘긴 대표 셀프호스팅 프로젝트입니다.
- **주목 포인트:** 클라우드 구독료 부담과 프라이버시 우려 때문에 사진 백업을 직접 운영하려는 개발자들이 꾸준히 찾고 있습니다.

---

## 오늘의 실무 포인트 (인사이트)

이번 주 트렌딩을 한 문장으로 요약하면 **「AI 에이전트의 '손발(스킬·도구)' + '보안' + 'Rust 네이티브 복귀'」**입니다.

1. **에이전트 생태계의 중심이 '모델'에서 '스킬과 워크플로'로 옮겨 갔습니다.** `claude-code-best-practice`, `agentic-awesome-skills`, `reverse-api-engineer`가 나란히 상위권에 오른 건, 이제는 같은 모델을 써도 **어떤 작업 절차를 재사용 가능하게 묶어 두느냐**가 핵심이라는 뜻입니다.
2. **보안 담당자라면 '스킬 공급망'과 'LLM 레드티밍'을 같이 봐야 합니다.** 수천 개의 외부 스킬을 에이전트에 붙이는 시대에는 `NVIDIA/garak` 같은 모델 자체 점검 도구뿐 아니라, 설치하려는 스킬·MCP가 어떤 파일과 네트워크에 접근하는지 확인하는 절차가 필수입니다.
3. **로컬·네이티브 앱에서 Rust(+GPUI)의 존재감이 확실해졌습니다.** `anarlog`, `Argus`처럼 "빠르고, 가볍고, 데이터는 내 PC에 둔다"는 철학이 다시 사랑받고 있어, 지금 공부 중인 Rust의 실전 활용처가 데스크톱 유틸리티·보안 도구로 넓어지고 있습니다.

> 이번 주 프로젝트 중 특히 **보안 점검용 `NVIDIA/garak`**이나 **Rust + GPUI**가 눈에 들어오네요. 다음엔 실제 설치·실행 후기도 다뤄 볼까요?
