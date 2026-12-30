---
layout: post
title: "[오픈소스 추천] fastrepl/anarlog — 봇 없이 로컬 SQLite에 적는 프라이빗 AI 회의 노트패드 (Granola 오픈소스 대체 · ★ 15,368 · MIT · v2.0.22)"
description: "봇 없이 회의 오디오를 직접 받아 로컬 SQLite에 적는 Rust·GPUI AI 회의 노트패드. 온디바이스·BYOK·클라우드 경계, 한국어 지원, CLI·MCP 연동, MIT+상용 혼합 라이선스 주의점까지 정리합니다."
date: 2026-12-30 12:55:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "AI회의노트", "로컬퍼스트", "프라이버시", "Rust", "SQLite"]
image:
  path: /images/anarlog-2026-12-30.png
  alt: "fastrepl/anarlog 대표 이미지 — 노트북 화면에 회의 노트와 오디오 파형이 적히고 옆의 마이크가 소리 물결을 보내며, 책상 아래 자물쇠 달린 로컬 데이터베이스 원통, 오른쪽의 온디바이스 AI 칩, 위쪽의 방패·열쇠·봇 금지 표지·문서가 놓인 로컬 우선 AI 회의 노트패드 개념 일러스트(텍스트 없음)"
permalink: /fastrepl-anarlog-local-ai-notepad/
---

AI 회의 노트 도구는 대부분 같은 구조를 택합니다. 회의 링크에 봇을 초대하거나 데스크톱 앱으로 오디오를 받아 클라우드로 올리고, 클라우드에서 전사·요약한 결과를 계정에 쌓습니다. 편하지만 내부 회의·고객 통화처럼 민감한 대화에는 "이 오디오와 회의록이 어디로 가는가"라는 질문이 먼저 걸립니다.

[fastrepl/anarlog](https://github.com/fastrepl/anarlog)는 이 질문을 정면으로 다루는 오픈소스 AI 회의 노트패드입니다. 저장소 한 줄 소개는 **"Open-source, local-first AI notepad for private meetings. Bot-free, local SQLite, BYOK & native Rust/GPUI alternative to Granola."** — 봇은 회의에 들이지 않고, 회의록은 내 컴퓨터의 로컬 SQLite에 두며, AI는 내 키(BYOK)나 온디바이스 모델, 또는 선택한 클라우드로 돌린다는 뜻입니다. README 첫 문장도 **"The local-first, open-source AI notepad for meetings."**입니다. 프로젝트는 **Hyprnote → char → anarlog**로 이름이 바뀐 이력이 있고, 지금은 MIT 라이선스 커뮤니티 앱과 상용 `enterprise/` 구성요소가 한 저장소에 들어 있습니다. 저장소는 이 글을 쓰는 **2026년 12월 30일 12:55 KST** 기준 별 **15,368**개입니다.

이 글에서는 GitHub API와 문서를 직접 조회한 숫자로 저장소 규모를 정리하고, 전사(Transcription)와 요약·채팅(Intelligence) 두 축의 모델 선택지, "로컬 퍼스트"가 실제로 어디까지 로컬인지(프라이버시 경계), 설치·CLI·MCP 연동 방법과 **MIT+상용 혼합 라이선스** 주의점까지 한 번에 다룹니다.

> **이미지 안내**: 맨 위 대표 이미지는 이 글을 위해 새로 만든 AI 개념 일러스트(1344×756, 텍스트·로고 없음)입니다. 저장소의 스크린샷·로고는 싣지 않았고, 본문에 인용한 문장은 모두 짧은 인용과 출처 표시로만 사용했습니다.

## 3줄 핵심 요약

- **Granola의 오픈소스 대체를 표방하는 Rust/GPUI 데스크톱 AI 회의 노트패드**: ★ **15,368** · 포크 **1,116** · 기여자 계정 **49개**(사람 42 + 봇 7) · 커밋 **11,269개** · 릴리스 **366개**(최신 `desktop_v2.0.22`, 2026-12-26 KST). 전면은 Rust **74.4%**, 커뮤니티 앱은 **MIT**이지만 `enterprise/` 이하는 상용 라이선스인 **경로 기준 혼합 라이선스**입니다.
- **봇 없이 기기 오디오를 직접 받아, 노트·트랜스크립트는 로컬 SQLite에**: 마이크와 시스템 오디오를 데스크톱에서 캡처하고, 전사는 온디바이스(Soniqo Parakeet·Apple Speech·Whisper `.bin`)·로컬 서버·내 API 키·Anarlog Cloud 중에서, 요약·채팅은 로컬(LM Studio·Ollama·Unsloth·Apple Intelligence)·내 API 키·구독·클라우드 중에서 따로 고릅니다. API 키는 OS 보안 자격 증명 저장소에만 두고 앱 DB·동기화로는 보내지 않습니다.
- **앱은 무료, 클라우드는 Pro($14/월) — 다만 "완전 로컬"은 두 설정을 모두 로컬로 바꿔야 성립**: `Settings → Voice`(전사)와 `Settings → Intelligence`(요약·채팅) 중 하나만 로컬이면 나머지는 밖으로 나갑니다. 채팅 웹 검색 질의, 하루 1회 모델 목록 확인, PostHog 사용 분석, Pro의 기본 켜짐 CloudSync까지 — 나가는 경로를 알고 써야 합니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [fastrepl/anarlog](https://github.com/fastrepl/anarlog) · 기본 브랜치 `main` · **2024-12-09 11:51 KST** 생성 · 저장소 크기 **1,062,545 KB**(약 1.01 GiB) · 파일 **5,625개**(디렉터리 포함 6,851항목) · GitHub 주제 13개(`ai-notetaker`, `byok`, `gpui`, `local-first`, `mcp`, `meeting-notes`, `notetaking`, `open-source`, `privacy`, `rust`, `sqlite`, `typescript`, `whisper`) · Discussions 있음 · 홈페이지 `https://anarlog.so` |
| 별 · 포크 · 이슈 | ★ **15,368** · 포크 **1,116** · 구독자 **44** · `open_issues_count` **61** = **열린 이슈 3 + 열린 PR 58** · 이슈 누적 **975**(열린 3 + 닫힌 972) · PR 누적 **8,228**(열린 58 + 닫힌 8,170, 그중 병합 6,856) · 기여자 REST API **49개 계정**(사람 42 + 봇 7) — 2026-12-30 12:53~12:56 KST GitHub API 조회 |
| 커밋 · 릴리스 | 누적 커밋 **11,269개** · 브랜치 **30개** · 릴리스 **366개**(desktop 327 · desktop_nightly 9 · cli 24 · app 6; 첫 `desktop_v0.0.1_nightly` 2025-03-11 ~ 최신 **`desktop_v2.0.22`** 2026-12-26 02:38 KST) · 최신 `main` 커밋 `0d6ad60`(2026-12-30 12:11 KST, “test(desktop): check tray focus before and after an app refresh (#9626)”) · `pushed_at` 2026-12-30 12:52 KST · `release-version.json` `2.0.22` |
| 언어 · 라이선스 | **Rust** 31,460,304 bytes(74.4%) · TypeScript 4,384,560(10.4%) · PLpgSQL 2,258,221(5.3%) · MDX 1,591,049(3.8%) · JavaScript 1,128,325(2.7%) · Swift 609,740(1.4%) · C++ 350,207(0.8%) · Python 223,001 이하 · **MIT**(`LICENSE` 1,079 bytes, “Copyright (c) 2023-present Fastrepl, Inc.”) — 단 **`enterprise/` 이하는 상용**(`LICENSE.enterprise` 875 bytes·`LICENSING.md` 4,311 bytes) |
| 규모 | `crates/` **142개** Rust 라이브러리 · `packages/` **13개** TypeScript 패키지 · `apps/` **7개**(api·cli·desktop·mobile·stripe·watch·web) · `skills/anarlog` 에이전트 스킬 · `enterprise/` 108파일 · 파일 5,625개 |
| 플랫폼 | **macOS 15 이상**(Apple Silicon·Intel) · **Windows 10/11 x64 베타** · **Linux 베타**(Debian 13·Ubuntu 24.04 이상 x64/ARM64, Arch Linux, glibc 2.39 이상 x64/ARM64 AppImage) |
| 가격 | **Free $0** — 온디바이스 전사 무제한, 로컬 녹음·재생, 내 API 키(BYOK), 로컬 API·CLI·MCP·웹훅 · **Pro $14/인/월 또는 $140/인/년**(30일 무료 체험) — 클라우드 전사·AI, 받아쓰기, 동기화·공유, 자동 캡처, 자동화 · **Enterprise** 별도 문의 |

> **숫자 이야기**: `open_issues_count` 61은 **이슈 3개 + PR 58개**의 합입니다(GitHub은 PR도 이슈로 셉니다). 이슈가 3개뿐이라 이슈 트래커는 거의 비어 있고, 대신 **열린 PR 58개**가 작업 중인 큐처럼 쌓여 있습니다. 누적 PR 8,228개 중 6,856개(닫힌 PR의 83.9%)가 병합됐습니다.
>
> **릴리스 366개, 655일 동안**: 첫 릴리스 `desktop_v0.0.1_nightly`(2025-03-11)부터 최신 `desktop_v2.0.22`(2026-12-26 KST)까지 약 655일 동안 366개로, **약 1.8일에 한 번꼴**입니다. 데스크톱 릴리스만 327개(나이트리 9개 별도), CLI 24개, 앱 6개입니다. `v2.0.22`는 macOS에서 `Command+N`·Windows/Linux에서 `Ctrl+N`으로 바로 녹음을 시작하는 단축키, 며칠 앞서 미리 쓰기 시작하는 회의 브리프, Home 옆의 폴더 사이드바 등이 들어간 릴리스입니다.
>
> **기여자 49개 계정, 그러나 사실상 두 사람이 만든 저장소**: REST API 기준 `ComputelessComputer` 4,912커밋 · `yujonglee` 4,721커밋으로 상위 2명이 9,633커밋(전체 합 11,247의 **85.6%**)입니다. 그다음이 AI 에이전트 봇 `devin-ai-integration[bot]` 1,129커밋, 사람 `duckduckhero` 185커밋 순으로, 봇 7개를 빼면 사람은 42명입니다.
>
> **최근 7일 커밋 385개**: 2026-12-23 00:00 UTC 이후 `main` 커밋이 385개로 하루 평균 54개꼴입니다. `main`이 매일 움직이는 저장소이니 소스에서 빌드할 때는 커밋을 고정하는 편이 안전합니다.
>
> **별 수는 분 단위로도 움직입니다**: 모든 수치는 2026-12-30 12:53~12:56 KST 스냅샷이며, 이후 달라질 수 있습니다. 같은 시각 홈페이지 `anarlog.so`에는 캐시된 **15,358 stars**가 표시돼 API 값(15,368)과 10개 차이가 났습니다.

## 프로젝트 소개: "회의에 봇을 들이지 않고, 회의록은 내 컴퓨터에"

### 만든 곳과 이름 이력

저장소는 **Fastrepl, Inc.**(`LICENSE`의 “Copyright (c) 2023-present Fastrepl, Inc.”)가 운영합니다. README의 이름 이력에 따르면 anarlog는 **Hyprnote**로 시작해 잠시 **char**라는 이름을 썼고 지금은 **anarlog**입니다. Fastrepl은 지금 anarlog와 별개 제품 [char](https://char.com)(AI 할 일 노트패드) 두 제품을 만들며, anarlog는 "오픈소스·로컬 퍼스트 회의 노트테이커"로 커뮤니티 클라이언트(MIT)와 상용 엔터프라이즈 제어·고객 호스팅 캡처를 함께 제공한다고 밝힙니다.

하는 일은 이렇습니다. 데스크톱 앱이 **마이크와 시스템 오디오를 기기에서 직접** 받아 녹음하고, 원하면 기기 안에서 전사한 뒤, 요약·제목·채팅을 선택한 모델로 만듭니다. 노트와 트랜스크립트는 **로컬 SQLite 데이터베이스**에 쌓이고, 마크다운으로 언제든 내보낼 수 있습니다. 클라우드 계정은 로컬 녹음·노트에는 필요하지 않습니다.

### Granola·Otter와 무엇이 다른가

README는 같은 일을 하는 세 도구(anarlog·Granola·Otter)를 네 가지 기준으로 비교합니다. 표 자체가 프로젝트의 주장이므로 출처와 함께 그대로 소개합니다. (README에 따르면 경쟁사 정보는 2026년 12월 공개 페이지 기준으로 확인했다고 합니다.)

| 기준 | anarlog | Granola | Otter |
| :--- | :--- | :--- | :--- |
| **회의 안의 봇** | 없음 — 기기 오디오를 직접 캡처 | 없음 — 실시간 전사용으로 기기 오디오를 캡처하고 녹음은 보관하지 않음 | 선택 — Otter Notetaker가 Zoom·Google Meet·Teams에 보이는 참가자로 들어감(데스크톱 앱은 없이 녹음) |
| **회의 데이터가 사는 곳** | 내 컴퓨터의 로컬 SQLite | AWS 미국의 Granola 계정(오프라인 열람용 로컬 캐시) | AWS의 Otter 워크스페이스 |
| **전사와 AI** | 내 선택: 온디바이스 모델, 로컬 서버, 내 API 키, 선택적 Anarlog Cloud(미국) | Granola 클라우드, 자체 모델(BYOM) 불가 | Otter 클라우드, 데스크톱·오프라인 녹음도 전사하려면 업로드 |
| **소스 코드** | MIT, GitHub 공개 | 오픈소스 라이선스 없음 | 오픈소스 라이선스 없음 |

README는 anarlog가 뒤지는 점도 함께 적습니다. “Otter Notetaker는 내가 안 들어간 통화에도 들어갈 수 있고, Granola는 공유·AI 강화 노트를 위한 관리형 워크스페이스를 운영하며, 둘 다 SOC 2 Type II 보고서가 있습니다. anarlog는 SOC 2·ISO 27001·HIPAA를 주장하지 않으며, 선택적 클라우드는 미국에서 돌아갑니다.” — 오픈소스 로컬 도구를 고르는 대가로 인증·관리형 기능을 포기하는 구조임을 스스로 밝혀 둔 셈입니다.

### Anarlog 2.0 — Tauri/WebView를 버리고 GPUI로 다시 씀

2026년 11월 26일 공개된 [Rebuilding Anarlog in GPUI](https://anarlog.so/blog/rebuilding-anarlog-in-gpui/) 글에 따르면, Anarlog 2.0은 Tauri와 시스템 WebView 껍데기를 **Rust·GPUI 단일 프로세스 네이티브 UI**로 바꾸고, 저장소는 같은 로컬 SQLite를 그대로 씁니다(마크다운은 내보내기 전용). 작성자는 **John Jeong**입니다. README에 실린 macOS 비교표는 다음과 같습니다.

| 측정 (macOS, 1.4.35 → 2.0) | 1.4.35 (Tauri) | 2.0 (GPUI) | 변화 |
| :--- | ---: | ---: | ---: |
| 콜드 런치 (노트 5,000개 목록) | 4,404.8 ms | 248.7 ms | **-94.4% (17.7배)** |
| 유휴 메모리 (창 표시) | 985.1 MiB | 52.2 MiB | **-94.7% (18.9배)** |
| Linux 콜드 런치 | 4,404.7 ms | 379.2 ms | -91.4% (11.6배) |
| Linux 유휴 메모리 | 1,794.3 MiB | 251.5 MiB | -86.0% (7.1배) |
| Windows 콜드 런치 | 5,129.6 ms | 448.6 ms | -91.3% (11.4배) |
| Windows 유휴 메모리 | 412.6 MiB | 15.5 MiB | -96.3% (26.6배) |
| 서명된 macOS `.dmg` (1.4.36 → 2.0.0) | 203.9 MiB | 170.2 MiB | -16.5% |
| 메인 바이너리 | 335.5 MiB | 271.4 MiB | -19.1% (dylib 76 → 70개) |

블로그는 한계도 적습니다. 예를 들어 헤드리스 Linux KVM 게스트에서는 소프트웨어 Vulkan(lavapipe)이 리사이즈 프레임 래스터화에 샘플의 86.1%를 써서 **창 크기 조절 CPU가 +48.1%** 늘었고, 메모리는 -84.9%로 줄었습니다. 숫자는 오래 켜 두는 도구에서 WebView 껍데기가 얼마나 비싼지를 보여 주는 사례로 읽으면 됩니다.

## 주요 기능과 아키텍처

### 1. 봇 없는 캡처 — 마이크 + 시스템 오디오를 기기에서 직접

- 회의 링크에 봇을 초대하지 않고 **마이크와 컴퓨터 오디오를 데스크톱에서 직접** 받습니다. 참가자 목록에 아무것도 뜨지 않습니다.
- `Command+N`(macOS)·`Ctrl+N`(Windows/Linux)으로 바로 녹음을 시작하고, 녹음 중이면 새 빈 노트만 엽니다. 다른 앱에 있어도 누르는 즉시 녹음을 켜고 끄는 **녹음 단축키**는 `Settings → Shortcuts`에 있습니다(v2.0.22).
- **자동 캡처**는 프로 기능입니다. Pro는 캘린더 기반 예약 회의를 시간에 맞춰 시작하고, Free도 예정에 없는 통화에 대한 마이크 알림은 받습니다. 다만 **마이크 감지·자동 중지·회의 채팅 캡처는 macOS와 Linux 전용**이며 Windows에는 없습니다(FAQ 문서).
- 홈페이지 소개로는 화면 공유 중에 앱이 숨겨진다고 합니다(“stays hidden while sharing screens”).
- 오디오·SRT·VTT 파일 한 개를 빈 노트에 올려 가져오거나, 다른 회의 어시스턴트의 기록(Granola 공식 내보내기 포함)을 `Settings → Integrations → Import notes`로 가져올 수 있습니다. Zoom 클라우드 녹음 전사 가져오기도 있습니다.
- 메모는 회의 중에 직접 적고, 전사·요약·채팅과 나란히 봅니다. 전사본은 `Write`로 고치고, 화자 라벨을 지정하거나 같은 화자 구간에 일괄 적용할 수 있습니다. Free는 화자 라벨 수동 지정, Pro는 화자 식별이 더 낫습니다.

### 2. 저장 구조 — 로컬 SQLite + 로컬 파일, 검색은 Tantivy

| 무엇 | 구현 | 어디서 |
| :--- | :--- | :--- |
| 노트·트랜스크립트 | 로컬 SQLite(`app.db`) + 로컬 파일 | 내 컴퓨터 |
| 회의 검색 | **Tantivy** 전문(full-text) 색인 — LLM·임베딩 검색이 아님 | 내 컴퓨터 |
| 화자 보이스프린트 | `wespeaker-embedding-onnx-1` 음성 임베딩 | 내 컴퓨터 |
| 오디오 정리·음성 감지 | 번들 ONNX 모델 | 내 컴퓨터 |
| 녹음 | 로컬 파일, 보관 기간 선택 | 내 컴퓨터 |

녹음 보관 기간은 `Settings → Privacy and data`의 **Keep recordings**에서 **저장 안 함 / 1일 / 3일 / 1주 / 1개월 / 영원히** 중에 고릅니다. 주의할 점은 보관 기간이 지나면 **오디오만 영구 삭제**되고 노트와 트랜스크립트는 남는다는 것입니다. 녹음 중에는 끊긴 전사를 복구하기 위한 임시 오디오가 생기며, 복구·정리 후 지워집니다. 문서는 “앱 DB를 직접 편집하지 말 것 — 노트가 손상될 수 있다”고 경고합니다.

### 3. 전사(Transcription) — `Settings → Voice`

전사와 요약·채팅은 **완전히 별개 설정**입니다. 하나를 바꿔도 다른 하나는 바뀌지 않습니다.

#### 온디바이스 전사 모델

문서 기준으로 앱에 내장된 온디바이스 전사 제공자는 세 가지입니다.

| 제공자 | 모델 | 실행 시점 | 요구 사항 |
| :--- | :--- | :--- | :--- |
| **Soniqo** | Parakeet Streaming | 회의 중(라이브) | Apple Silicon · **유럽 언어 25개** 라이브 전사 |
| **Soniqo** | Parakeet Batch | 녹음 후 | Apple Silicon · 화자 라벨 포함 · 유럽 언어 25개 · **1시간 통화에 권장** |
| **Apple Speech** | Apple Speech | 회의 중(라이브) | macOS 26 + 시스템 설정에 해당 언어 추가 · 한 번에 한 언어: 독일어·영어·스페인어·프랑스어·이탈리아어·일본어·**한국어**·포르투갈어·광둥어·중국어 |
| **Whisper(내 파일)** | 내가 고른 whisper.cpp `.bin` | 녹음 후 | Apple Silicon(문서 기준) · `.gguf`(transcribe.cpp)는 아직 미지원 |

Soniqo의 Parakeet Batch는 단어 단위 오디오 타임스탬프를 항상 주지는 않습니다. 정렬이 없으면 단어는 편집 가능한 채로 두고 오디오 채널·처리 청크별로 묶어 보여 주며, 청크 안 채널 간 순서는 확정할 수 없어 정밀 탐색에는 쓸 수 없습니다. **같은 네트워크의 Deepgram 호환 로컬 서버**를 `Custom`(또는 Deepgram의 `Advanced` base URL)으로 가리켜 오디오를 네트워크 밖으로 내보내지 않는 선택도 있습니다. 루프백·사설망 주소에는 `http://`도 허용하지만, API 키를 요구하거나 보내는 공개 엔드포인트는 `https://`가 필요합니다.

> **문서 vs README 불일치(팩트체크 메모)**: README는 “Built-in Whisper models also transcribe on your device on Apple Silicon, Windows, and Linux (on x86-64, a CPU with AVX2, FMA, F16C, and BMI2), in batches rather than live”라고 적어 **Windows·Linux에서도 내장 Whisper 배치 전사를 지원하는 것처럼** 읽힙니다. 반면 문서(Models and providers·FAQ)는 **Soniqo·Apple Speech·Whisper 내 파일이 지원되는 Apple Silicon Mac에서만 보이며, Windows·Linux·Intel Mac에는 내장 온디바이스 전사가 없다**고 합니다. Windows·Linux 사용자는 문서 기준으로 계획을 세우고, 실제 앱의 `Settings → Voice` 목록으로 확인하는 편이 안전합니다.

#### Anarlog Cloud 전사 (Pro)

| 제공자 | 모델 | 용도 |
| :--- | :--- | :--- |
| **Soniox** (1순위) | Soniox 6 — `stt-rt-v6`(라이브), `stt-async-v6`(녹음 후) | 선택한 언어를 지원하면 라이브·녹음 후 모두 주 경로 |
| **Deepgram** (주 폴백) | Nova 3 — `nova-3`(일부 영어 지역 변형은 `nova-3-medical`) | 라이브·녹음 후 폴백 |
| **AssemblyAI** | Universal 3.5 Pro — `universal-3-5-pro-realtime`, `universal-3-5-pro` | 폴백 풀 |
| 그 밖의 자격 있는 폴백 | Gladia(Solaria 1), ElevenLabs, OpenAI, Mistral, Alibaba Cloud Model Studio | 요청 모드·언어를 지원하는 설정된 제공자만 라우트에 들어감 |

스테레오 녹음에서는 Soniox가 마이크 채널과 컴퓨터 오디오 채널을 합쳐 화자 분리(diarization)로 화자를 구분합니다. 문서는 이 경로가 “영구히 고정된 모델 계약이 아니라 현재 구현”이라고 밝힙니다.

#### 내 API 키(BYOK) 전사 — Free에서도 사용 가능

문서가 최근 추가 모델로 소개하는 목록이 깁니다. ElevenLabs **Scribe v3 / Scribe v3 Live**, AssemblyAI **STT 3.7 / 3.7 Realtime**, Google **Gemini 3.5 Transcribe / Transcribe Live**, **Gemini Transcribe 1**, Mistral **Voxtral Mini·Small Transcribe 3**(53개 언어)·**Voxtral Realtime 3**(공개 프리뷰), Cohere **Transcribe 2 / 2 Nano**(14개 언어 자동 감지), Fish Audio **Transcribe 2 Pro / 1 Pro**(요청당 최대 60분, 데스크톱은 55분 단위 분할), **Zoom Scribe**(Zoom AI Services API 키, 기본 엔드포인트 `api.zoom.us`), Azure AI Speech의 **MAI-Transcribe 2.5**(프리뷰), Smallest AI **Pulse / Pulse Pro**, Meta **Muse Voice Transcribe**, Nari Labs, Wispr Flow, Inworld·Gradium·Modulate·Alebex, NVIDIA Speech NIM, Amazon Bedrock(OpenAI 호환 게이트웨이 경유), Scaleway Whisper Large V3 등입니다. 라이브 전용 제공자는 전사가 시작될 때까지 자격 증명을 검증하지 않으므로, 라이브 전사가 실패하면 녹음을 남겨 두고 녹음 후 전사가 되는 제공자로 다시 시도하는 편이 좋습니다.

### 4. 요약·채팅(Intelligence) — `Settings → Intelligence`

| 선택지 | 구성 |
| :--- | :--- |
| **로컬** | LM Studio · Ollama · Unsloth(호환 모델 아무거나) · **Apple Intelligence**(실험적, 텍스트 전용, macOS 26 이상 일부 Mac) |
| **구독 연결** | Claude · ChatGPT(Plus/Pro는 “Sign in with ChatGPT”, 요청은 컴퓨터에서 OpenAI로 직접) · Grok · GitHub Copilot · Kimi Code |
| **내 API 키** | 제공자별 API 키 · **OpenRouter**(EU/US 데이터 리전 base URL 지정 가능, 같은 키로 Voice 전사도 가능) · **LiteLLM 게이트웨이** · **Google Antigravity**(Google의 `antigravity-acp` 에이전트로 Gemini 모델 사용) · Venice · Meta Muse · Scaleway 등 |
| **Anarlog Cloud** | **Auto**(= Pro (Cloud)): 요약·채팅·제목 생성을 OpenRouter의 `~anthropic/claude-sonnet-latest` 별칭으로 보냄 |

문서는 **Auto 별칭이 날짜가 박힌 모델이 아니라 최신 Claude Sonnet 릴리스를 따라간다**고 밝힙니다. 고정 모델 ID가 필요하면 내 제공자를 쓰라고 안내합니다. Google Antigravity는 Google의 **Antigravity 약관**(API 계약 아님)이 적용되어 Google이 기록하고, 사람 검토자를 포함한 제품·머신러닝 개선에 쓸 수 있으며, 기밀 정보를 보내지 말라고 요구한다고 문서가 경고합니다. 또 선택한 로컬 모델·서버가 꺼져 있으면 **Anarlog Cloud로 몰래 넘기지 않고 연결 오류를 보여 줍니다**.

### 5. 프라이버시 경계 — "로컬 퍼스트"는 두 축의 조합이다

README의 **What runs where** 표가 이 앱의 프라이버시 모델을 가장 잘 요약합니다.

| 워크플로 단계 | 어디서 일어나나 |
| :--- | :--- |
| 오디오 캡처·녹음 | **내 기기** |
| 전사 | 내 기기의 온디바이스 모델·로컬 서버, 또는 내가 고른 제공자 |
| 노트·트랜스크립트 저장 | **로컬 SQLite + 로컬 파일** |
| AI 요약·채팅 | 내 선택: 로컬 모델, 내 API 키, 또는 선택적 Anarlog Cloud(미국) |
| 동기화 | Pro가 아니면 로컬만. Pro는 **CloudSync가 기본 켜짐**이고 암호화 설정이 끝나면 시작 — `Settings → Sync`에서 끔 |
| 공유 | 내가 공유할 때만(또는 폴더의 새 노트 공유를 켰을 때만) |

그리고 데이터가 실제로 밖으로 나가는 길은 다음 표와 같습니다. 문서(Data, privacy, and retention·Models and providers) 기준입니다.

| 경로 | 무엇이 나가나 | 언제 |
| :--- | :--- | :--- |
| 호스팅 전사 제공자 | 전사에 필요한 **오디오** | 그 제공자를 골랐을 때 |
| 호스팅 지능 제공자 | 요약·채팅에 필요한 **텍스트·지시문** | 그 제공자를 골랐을 때. 채팅 도구는 다른 회의·연락처·캘린더 결과도 보낼 수 있음(Scaleway 문서 예시) |
| 채팅 웹 검색 | **검색 질의** → 호스팅 리서치 엔드포인트(현재 Exa) | 웹 검색을 쓸 때만. **전사·지능을 모두 로컬로 해도 나갑니다** |
| 모델 목록 갱신 | `fastrepl.github.io/model-catalog/v1/manifest.json`에 평문 GET | `Settings → Voice`·`Intelligence`를 열 때 하루 최대 1회. 계정·기기·사용 식별자 없음. `managed_settings`의 `model_catalog_updates: false`로 끔 |
| 사용 분석 | PostHog 제품 분석·**데스크톱 세션 리플레이** | `Settings → Privacy and data`의 **Share usage data**를 끄지 않으면 켜짐 |
| 오류 보고 | 정제(sanitized)된 크래시·오류 보고 | 같은 화면의 **Error**를 끄지 않으면 켜짐 |
| CloudSync (Pro) | 종단간 암호화된 노트·첨부 이미지·파일 | Pro는 기본 켜짐(암호화 설정 완료 후 시작). `Settings → Sync`에서 끔 |
| Cloud API & Connectors | 서버가 읽을 수 있는 **별도 사본**(제목·노트·요약·참가자·할 일·트랜스크립트) | **명시적으로 켰을 때만**, 끄면 사본 삭제 |
| 공유 링크 | 요약(제목·회의 시간·참가자 포함, 공유 중 계속 갱신) — 녹음은 **Share audio**를 켤 때만 | 공유할 때만. 비공개 메모는 공유되지 않음 |
| 연동 캘린더 | 표시·연결에 필요한 캘린더·이벤트 정보 | 캘린더를 연결했을 때 |

- **API 키**는 앱 DB가 아니라 **운영체제 보안 자격 증명 저장소**에 저장하고, 그 컴퓨터에만 남으며 동기화되지 않습니다.
- **CloudSync 복구 키**는 Anarlog도 읽거나 복구할 수 없다고 문서가 밝힙니다. 설정 때 저장해 둔 키를 잃으면 복구가 안 됩니다.
- **완전 로컬 체크리스트**(문서): ① `Settings → Voice → Model`을 온디바이스 모델로 ② `Settings → Intelligence → Model`을 LM Studio·Ollama·Unsloth·Apple Intelligence로 ③ 클라우드 동기화·공유 링크·Cloud API & Connectors·호스팅 제공자를 그 내용에 쓰지 않기 ④ 채팅 웹 검색은 피하기.
- 기업 관리 기기에서는 MDM `managed_settings.json`으로 텔레메트리·크래시 보고·CloudSync·Intelligence·커스텀 전사 엔드포인트를 잠글 수 있습니다.

### 6. CLI · MCP · 에이전트 스킬 — 로컬 DB를 에이전트의 회의 기억으로

`anarlog` 실행 파일은 **CLI와 로컬 MCP 서버를 겸합니다**. 데스크톱 앱의 로컬 DB를 읽으므로 클라우드 계정 없이도 에이전트가 회의를 검색·열람할 수 있습니다. **포트를 열지 않고, 회의 데이터를 Anarlog 서버로 보내지 않습니다.**

- 설치: 데스크톱 직접 다운로드 빌드의 `Settings → Integrations → Advanced → CLI & MCP → Install`(macOS·Linux는 `~/.local/bin/anarlog`, Windows는 `%LOCALAPPDATA%\Anarlog\bin\anarlog.exe`를 사용자 PATH에 추가). **Mac App Store 빌드는 번들 CLI 설치를 지원하지 않아** 소스에서 빌드해야 합니다.
- 앱을 한 번 열어 DB를 만든 뒤에는 **앱이 닫혀 있어도** CLI·로컬 MCP가 동작합니다. 회의 읽기는 DB를 읽기 전용 질의 모드로 열고, 제안(proposal) 생성·거절과 `anarlog mcp`만 쓰기로 엽니다(마이그레이션은 하지 않음).
- 로컬 MCP는 stdio로 통신하며 `list_meetings`, `get_meeting`, `get_meeting_transcript`(페이지 기본 200단어·최대 500단어), `get_recurring_meeting_history`, `export_meeting`, `propose_summary_edit`, `propose_memo_edit`, `list_proposals`, `get_proposal`, `decline_proposal` 도구와 `anarlog://meetings/...` 리소스를 노출합니다. 편집 제안은 **보류 상태**로만 만들고, 사람이 데스크톱 앱의 **pending edit** 배너에서 적용·거절합니다.
- **Cloud MCP**(`https://api.anarlog.so/mcp`, OAuth)는 **읽기 전용**이고, `Cloud API & Connectors`를 켜야만 업로드된 별도 스냅샷을 봅니다. 스냅샷은 암호화된 CloudSync와 별개입니다.
- 저장소에는 **`skills/anarlog`** 에이전트 스킬이 들어 있습니다(“언제, 어떻게 Anarlog MCP·CLI를 쓸지” 안내 — 로컬 우선, 출처 표시, 전체 내보내기 금지, `--force` 금지 등), `.claude-plugin`·`.cursor-plugin`·`agent-plugins` 폴더도 있습니다.

### 7. 엔터프라이즈 구성

`enterprise/` 아래에 별도 보안·관리 기능이 있습니다: 도메인 **SAML 2.0 SSO**와 MFA, **SCIM 2.0** 프로비저닝, 관리자 정책·보존·사용량 가시성, **MDM `managed_settings.json`**, 고객 호스팅 캡처 데이터 플레인과 셀프호스팅, EU GDPR·DPIA·노사협의회(Betriebsrat) 자료 패키지, SIG Lite/CAIQ 보안 질문지 답변. 다만 이 구성요소는 아래 라이선스 절에서 보듯 **MIT가 아닙니다**.

## 설치·활용법

### 1. 설치 — macOS·Windows·Linux

| 플랫폼 | 설치 방법 | 상태 |
| :--- | :--- | :--- |
| macOS 15 이상(Apple Silicon·Intel) | `brew install --cask anarlog` 또는 `anarlog.so/download`의 DMG | 안정 |
| Windows 10/11 x64 | WinGet 명령(아래) 또는 설치 파일·Microsoft Store | **베타** |
| Debian 13 · Ubuntu 24.04 이상(x64·ARM64) | 서명된 APT 저장소(아래) 또는 `.deb` | **베타** |
| Arch Linux(x64·ARM64) | 저장소의 PKGBUILD로 빌드(아래) | **베타** |
| 그 밖의 Linux(glibc 2.39 이상, x64·ARM64) | Homebrew cask(AppImage 등록) 또는 AppImage | **베타** |

```bash
# macOS (macOS 15 이상) — 또는 anarlog.so/download 에서 DMG
brew install --cask anarlog
```

```powershell
# Windows 10/11 x64 (베타): VC++ 런타임을 먼저 넣고 Microsoft Store에서 설치
winget install --id Microsoft.VCRedist.2015+.x64 --exact --source winget
winget install --id XPDLN196NKSW10 --source msstore
```

```bash
# Debian 13 · Ubuntu 24.04 이상 (베타) — 서명된 APT 저장소
sudo apt update && sudo apt install -y curl ca-certificates

sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://anarlog.so/apt/anarlog-archive-keyring.asc \
  | sudo tee /etc/apt/keyrings/anarlog.asc > /dev/null
sudo chmod a+r /etc/apt/keyrings/anarlog.asc

sudo tee /etc/apt/sources.list.d/anarlog.sources > /dev/null <<'EOF'
Types: deb
URIs: https://anarlog.so/apt
Suites: stable
Components: main
Signed-By: /etc/apt/keyrings/anarlog.asc
EOF

sudo apt update && sudo apt install anarlog
```

```bash
# Arch Linux (베타) — base-devel 필요
mkdir -p anarlog-bin && cd anarlog-bin
curl -fsSLO https://raw.githubusercontent.com/fastrepl/anarlog/main/packaging/aur/anarlog-bin/PKGBUILD
makepkg -si
```

문서에 따르면 Debian·Ubuntu 24.04 이전 릴리스에서는 패키지가 설치돼도 앱이 시작되지 않습니다. 모든 릴리스의 빌드별 SHA-256 체크섬은 GitHub Releases에 있습니다.

### 2. 첫 설정 — 로컬로 쓸지 클라우드로 쓸지 먼저 정하기

1. **`Settings → General → Language & Region`**: 주 언어(Language)와 추가 사용 언어를 고릅니다. 목록에 **한국어**가 있고, 고른 언어를 지원하는 전사 모델을 골라야 합니다.
2. **`Settings → Voice`**(전사): 온디바이스(Soniqo·Apple Speech·Whisper `.bin`), 로컬 Deepgram 호환 서버, 내 API 키, Anarlog Cloud 중 하나를 고르고 모델을 선택합니다. 짧은 테스트 녹음으로 먼저 확인합니다.
3. **`Settings → Intelligence`**(요약·채팅): 로컬(LM Studio·Ollama·Unsloth·Apple Intelligence), 구독, 내 API 키, Anarlog Cloud(Auto) 중 하나를 고릅니다.
4. **`Settings → Privacy and data`**: **Keep recordings**(저장 안 함·1일·3일·1주·1개월·영원히)와 **Share usage data**(PostHog)·**Error** 보고를 정합니다.
5. **`Settings → Sync`**(Pro): CloudSync를 쓸지 정합니다. Pro는 기본 켜짐입니다.

문서의 **목표별 조합**은 다음 네 가지입니다: ① 회의 내용을 컴퓨터 밖으로 안 보내기 = Soniqo·Apple Speech·온디바이스 파일(또는 로컬 Deepgram 호환 서버) + LM Studio·Ollama·Unsloth·Apple Intelligence ② 분당 전사 요금 피하기 = 온디바이스 모델 또는 Pro의 Anarlog Cloud + 로컬·구독·클라우드 지능 ③ 정확한 모델 ID 고정 = 내 제공자 직접 설정 ④ 설정 최소화 = Anarlog Cloud 둘 다.

### 3. CLI·MCP 설치와 연결

```bash
# 방법 A: 데스크톱 직접 다운로드 빌드의 Settings → Integrations → Advanced → CLI & MCP → Install
# 방법 B: 소스에서 CLI만 빌드해 설치 (Mac App Store 빌드 사용자용)
git clone https://github.com/fastrepl/anarlog.git
cd anarlog
cargo install --locked --path apps/cli
anarlog --version

# 로컬 회의 목록을 JSON으로
anarlog --json meetings list

# 다른 DB 경로·데이터 폴더 지정
anarlog --db-path /path/to/app.db --json meetings list
ANARLOG_DB_PATH=/path/to/app.db anarlog --json meetings list
anarlog --base /path/to/anarlog-data --json meetings list
```

로컬 MCP 클라이언트(stdio) 설정은 다음과 같습니다. `anarlog`가 PATH에 없으면 실행 파일의 절대 경로를 쓰고, 설정을 바꾼 뒤 클라이언트를 재시작합니다.

{% raw %}
```json
{
  "mcpServers": {
    "anarlog": {
      "command": "anarlog",
      "args": ["mcp"]
    }
  }
}
```
{% endraw %}

로컬과 Cloud MCP를 함께 붙인다면 서버 이름을 다르게 지어 출처를 구분하도록 문서는 권합니다.

### 4. 소스에서 앱 직접 빌드하기

README의 요구 사항은 **Node.js 22 이상, pnpm 11.1.1, Rust**(루트 `rust-toolchain.toml`과 데스크톱 앱용 `apps/desktop/rust-toolchain.toml`), **process-compose 1.122.0 이상**입니다. Apple Silicon Mac은 MLX 셰이더 라이브러리를 컴파일해야 해서 **Xcode의 Metal Toolchain 구성요소**가 필요합니다(Xcode 26 이상: `xcodebuild -downloadComponent MetalToolchain` — Command Line Tools만으로는 부족). Debian·Ubuntu에서는 `scripts/setup-linux.sh`로 툴체인과 시스템 패키지를 설치할 수 있습니다.

```bash
pnpm install --frozen-lockfile
pnpm dev:desktop
# 또는
pnpm dev:web
```

Process Compose가 공유 UI를 먼저 빌드하고 앱 프로세스와 `.process-compose/`의 로그를 관리합니다. 웹·API·로컬 Supabase까지 함께 띄우려면 선택 백엔드를 설정한 뒤 `pnpm dev`를 씁니다. 데스크톱 앱과 웹사이트는 비밀 값 없이 시작되지만, 호스팅 AI·CloudSync·인증·빌링·연동은 별도 로컬 서비스 설정이 필요합니다. 참고로 저장소 크기는 **약 1.01 GiB**입니다.

## 라이선스 · 활용 시 꼭 챙길 주의사항

### 1. MIT + `enterprise/` 상용 — "MIT"라고만 알고 포크하면 안 되는 경로 기준 혼합 라이선스

`LICENSE`는 **1,079 bytes의 MIT** 라이선스로 “Copyright (c) 2023-present Fastrepl, Inc.”입니다. GitHub API의 `spdx_id`도 `MIT`입니다. 그러나 저장소 루트에는 **`LICENSE.enterprise`(875 bytes)** 와 **`LICENSING.md`(4,311 bytes)** 가 함께 있고, `LICENSING.md`는 이 저장소가 **경로 기준(path-based) 혼합 라이선스**라고 밝힙니다.

| 경로 | 라이선스 | 실무 해석 |
| :--- | :--- | :--- |
| `enterprise/**` | **Anarlog Enterprise Commercial License Notice** + Fastrepl과의 서면 계약 | 소스가 공개돼 있어도 오픈소스가 아닙니다. 접근·평가·프로덕션 사용·수정·재배포·지원·보증 권한은 Fastrepl과의 **서면 계약에서만** 나옵니다. |
| 그 밖의 모든 경로 | **MIT** (더 가까운 라이선스·제3자 고지가 우선) | 데스크톱·웹·모바일·CLI·커뮤니티 서버 앱, 로컬 회의 캡처·전사·저장·내보내기·동기화 클라이언트, 제공자 중립 계약, 공개 API·SDK |

- MIT 층은 **`enterprise/` 없이 빌드·테스트**돼야 하고, MIT가 상용 패키지를 가져오거나 의존하면 안 됩니다(CI가 Rust·JS 매니페스트에서 이 규칙을 강제).
- `enterprise/`에 기여하려면 Fastrepl이 기여 조건을 서면으로 확인해 줘야 하고, 공개 PR 자체가 상용 배포 권한을 주지는 않습니다. `enterprise/` 밖 기여는 MIT로 배포됩니다.
- 상용 라이선스 문의는 `team@fastrepl.com`입니다. 법률 자문이 아니므로 상업적 재포장·재배포 전에는 원문과 전문가 확인이 필요합니다.
- 저장소에 별도 루트 `NOTICE` 파일은 보이지 않았습니다(MIT는 저작권 고지·라이선스 사본 포함을 요구). README·LICENSING가 설명하는 제3자 출처 기록 규칙(AGPL·GPL·SSPL·source-available·불명 라이선스는 서면 법률 승인 없이 포함 금지)도 빌드·재배포 시 확인할 항목입니다.

### 2. "로컬 퍼스트"의 함정 — 설정 두 곳과 기본값을 확인해야 진짜 로컬

가장 흔한 오해가 "앱을 깔면 알아서 로컬"이라는 생각입니다. 문서가 명시하듯 **전사(`Settings → Voice`)와 요약·채팅(`Settings → Intelligence`)은 별개**이고, 하나만 로컬로 바꿔도 다른 하나는 클라우드·내 API 키로 나갑니다. 게다가 다음 기본값·경로를 알아야 합니다.

- **Pro CloudSync는 기본 켜짐**: 암호화 설정이 끝나면 시작되고, `Settings → Sync`에서 끌 수 있습니다. 복구 키는 Anarlog도 못 읽습니다.
- **채팅 웹 검색 질의는 항상 호스팅**: 전사·지능을 모두 로컬로 해도 웹 검색 질의는 호스팅 리서치 엔드포인트(현재 Exa)로 나갑니다.
- **PostHog 사용 분석·세션 리플레이·오류 보고**: `Settings → Privacy and data`에서 끄지 않으면 켜져 있는 것으로 문서에 안내돼 있습니다. 회의 내용 자체를 보내지는 않지만, 감사 환경이면 먼저 끄는 편이 좋습니다.
- **모델 목록 갱신**: `Settings → Voice`·`Intelligence`를 열 때 하루 최대 1회 `fastrepl.github.io`에 평문 GET이 나갑니다(계정·기기·사용 식별자 없음, 저장된 선택·요청 경로·키는 바꾸지 않음). 관리 설정 `model_catalog_updates: false`로 끌 수 있습니다.
- **Cloud API & Connectors**: 명시적으로 켤 때만 서버가 읽을 수 있는 별도 사본을 올리며, 끄면 그 사본을 삭제합니다. 대신 일반 CloudSync(암호화)와는 별개입니다.

### 3. 인증·규정 — SOC 2·ISO 27001·HIPAA 없음, 클라우드는 미국

README 스스로 “anarlog claims no SOC 2, ISO 27001, or HIPAA, and its optional cloud runs in the US”라고 적습니다. Anarlog Cloud(호스팅 AI·CloudSync·공유)는 미국에서 돌고, EU 고객을 위한 GDPR·DPIA·노사협의회 자료 패키지와 보안 질문지(SIG Lite/CAIQ)를 문서로 제공합니다. 인증이 필요하거나 데이터 거주지(국내·EU)가 걸린 조직은 ① 로컬 조합만 사용 ② 내 API 키·로컬 서버(또는 Ollama·LM Studio) ③ 셀프호스팅/고객 호스팅 캡처(상용 계약) 중에서 선택해야 합니다. 호스팅 제공자를 고르면 “그 제공자의 가격·보존·학습 정책이 적용된다”고 문서는 잘라 말합니다.

또한 **회의 녹음 동의**는 나와 참가자가 있는 지역 규칙에 달려 있습니다. 봇이 참가자 목록에 보이지 않는 만큼, 동의를 받았는지는 사람이 챙겨야 합니다. 문서도 “녹음하기 전에 허가를 받았는지 확인하라”고 경고합니다.

### 4. 플랫폼·기능 차이 — Windows·Linux는 베타

- **macOS 15 이상**이 안정, **Windows x64 와 Linux(x64·ARM64)는 베타**입니다.
- 문서 기준으로 **마이크 감지·자동 중지·회의 채팅 캡처는 macOS·Linux 전용**이고 Windows에는 없습니다. 예약 시각 기반 자동 시작은 Pro 기능입니다.
- **온디바이스 내장 전사는 Apple Silicon Mac 중심**이고, 문서는 Windows·Linux·Intel Mac에는 내장 온디바이스 전사가 없다고 합니다(README는 내장 Whisper 배치가 Windows·Linux에서도 돈다고 적어 불일치 — 위 3절의 팩트체크 메모 참고).
- **Mac App Store 빌드는 CLI를 번들하지 않아** 소스에서 빌드해야 합니다.
- Intel Mac에서는 라이브 온디바이스를 쓰기 어려워 로컬 전사 서버나 호스팅·내 키 제공자를 써야 합니다.
- Linux에서 `apt`는 Debian 13·Ubuntu 24.04 이상이 필요합니다.

### 5. 비용 구조 — 무료로도 로컬, 클라우드는 Pro $14/월, 내 키는 제공자 요금

| 비용 모델 | 내는 돈 | 쓸 때 |
| :--- | :--- | :--- |
| 온디바이스 | 모델 다운로드 뒤 추가 요금 없음 | Apple Silicon Mac, 사용료를 내고 싶지 않을 때 |
| Anarlog Cloud | Pro **$14/인/월 또는 $140/인/년**(30일 무료 체험) | API 키 관리 없이 호스팅 전사를 쓸 때 |
| 내 API 키 | 제공자 자체 음성인식 요금 | 이미 크레딧이 있거나 지정 벤더·엔드포인트가 있을 때 |

문서는 제3자 제공자의 실시간 가격표를 싣지 않습니다(요금이 자주 바뀜). 무료 플랜에서도 온디바이스·BYOK 전사, 로컬 녹음·노트·폴더, 채팅·내보내기, 로컬 API·CLI·MCP·웹훅을 쓸 수 있고, 클라우드 전사·클라우드 LLM·받아쓰기·동기화·공유·자동화는 Pro입니다. 채팅 도구가 다른 자료를 끌어와 보내는 경우를 고려하면, 민감한 회의에서는 BYOK 대신 사내 게이트웨이(LiteLLM 등)나 로컬 모델을 고르는 편이 예측 가능합니다.

### 6. AI 제공자 선택 시 점검할 것 — 모델 ID가 따라 움직인다

- Anarlog Cloud의 **Auto 별칭**(`~anthropic/claude-sonnet-latest`)과 전사 라우트(Soniox 6 → Deepgram Nova 3 폴백 등)는 **고정 모델 계약이 아니라 현재 구현**이라고 문서가 밝힙니다. 감사·재현이 필요하면 내 제공자로 모델 ID를 고정합니다.
- **Google Antigravity**는 Antigravity 약관이 적용되어 Google이 기록하고 사람 검토자를 포함한 제품·ML 개선에 쓸 수 있으며, 기밀 정보를 보내지 말라고 요구합니다. 문서는 “Antigravity 약관, API 계약 아님”이라고 강조합니다.
- **OpenRouter**는 Anarlog가 라우팅 선택(폴백·제공자 순서)을 붙이지 않으므로, 내 계정의 프라이버시·제공자·가드레일 설정이 어느 제공자가 요청을 처리할지 정합니다. 데이터 리전이 필요하면 base URL을 `eu.openrouter.ai`·`us.openrouter.ai`로 먼저 바꿔야 합니다. 전사는 `/audio/transcriptions`로 최대 10분 단위 전송이며 라이브는 지원되지 않습니다.
- **DeepSeek Pro·GLM**은 텍스트 전용이라 이미지 첨부가 꺼집니다. 오디오가 포함된 호스팅 지능 요청은 별도 풀(`google/gemini-4-hydrogen`, `google/gemini-3.8-flash`, `mistralai/voxtral-small-24b-2507`)로 갑니다.
- **로컬 모델이 꺼져 있으면** Anarlog는 Anarlog Cloud로 대체하지 않고 오류를 보여 줍니다(문서).

### 7. 빠른 개발 속도 — 버전 고정과 릴리스 노트 확인

- **릴리스 366개(약 1.8일마다 1개)**, 최근 7일 커밋 **385개**. `SECURITY.md`는 “Anarlog moves fast and we only ship fixes forward”라며 **보안 수정은 최신 릴리스에만** 적용한다고 밝힙니다. 오래된 버전은 지원 대상이 아닙니다.
- `desktop_v2.0.22`가 2026-12-26 KST에 나온 최신 — 이 글 쓰는 시점(12-30)에도 `main`에는 그 뒤 커밋이 계속 쌓이고 있습니다. 소스 빌드는 커밋 SHA 고정, 설치본은 릴리스 노트·체크섬 확인 후 업그레이드하는 편이 좋습니다.
- 보안 취약점은 공개 이슈가 아니라 GitHub 비공개 취약점 보고(`security/advisories/new`) 또는 `team@fastrepl.com`으로 보고하도록 안내하며, 영업일 3일 내 접수를 알린다고 합니다.

### 8. 데이터 보관·백업 — 앱 DB를 직접 건드리지 말 것

문서는 “앱 데이터베이스를 직접 편집하지 말라 — 노트가 손상될 수 있다. 이동용 사본이 필요하면 Anarlog의 내보내기 도구를 쓰라”고 경고합니다. 녹음은 로컬 파일이므로 보관 기간이 끝나기 전에 사이드바에서 회의를 우클릭 → **Show in Finder**로 복사해 둬야 합니다. 보관 기간이 지나면 오디오는 영구 삭제되고, 그 오디오로는 불완전한 전사도 복구할 수 없습니다.

### 9. 열린 이슈가 보여 주는 한계

이슈가 3개뿐이라 최근 열린 이슈가 몇 가지 눈에 띕니다.

- **이슈 #9478** (2026-12-28, 열림): 비어 보이는 노트를 삭제하면 그 **녹음과 트랜스크립트까지 영구 삭제**된다는 보고입니다. 보관 기간·백업과 함께 조심해야 할 지점입니다.
- **이슈 #9298** (2026-12-24, 열림, 댓글 3): **초기 부팅 화면을 넘기지 못하는** 문제 보고입니다.
- **이슈 #9253** (2026-12-23, 열림, 댓글 2): macOS에서 **블루투스 스피커를 헤드폰으로 감지**해 에코 캔슬레이션이 꺼진다는 보고입니다.

열린 PR 58개가 동시에 돌고 있는 만큼 고쳐지는 속도도 빠르지만, 오늘 기준 `main`은 늘 변화 중입니다.

### 10. 숫자 읽는 법

- `open_issues_count` 61은 **이슈 3 + PR 58**의 합계입니다. 이슈만 세려면 검색 API에서 `is:issue`·`is:pr`로 나눠 셉니다.
- 별·포크·이슈·구독자·기여자·릴리스 숫자는 **2026-12-30 12:53~12:56 KST** GitHub API 스냅샷입니다.
- 커밋 11,269개는 `main` 기준 REST API 마지막 페이지(11,269번째 페이지 1건, 그다음 0건)로 확인했습니다.
- 기여자 49개 계정의 합 11,247커밋은 기본 브랜치 전체 커밋 11,269와 소폭 차이가 날 수 있습니다(머지·귀속 방식 차이).
- GPUI 성능 수치는 Anarlog 블로그·README에 공개된 벤치마크이며, OS별 측정 기준이 달라 OS 간 메모리를 직접 비교하지 말라고 블로그가 밝힙니다.

## 오늘의 실무 포인트 (인사이트)

- **"로컬 퍼스트"는 스위치 하나가 아니라 두 축(전사 × 지능)의 조합이다.** 이 앱을 포함해 로컬 AI 도구는 대개 오디오 전사와 텍스트 지능이 별개 설정입니다. 도입 전에 "전사는 어디서, 요약·채팅은 어디서"를 표로 그려 보고, 나가는 경로(웹 검색 질의·모델 목록 갱신·분석·동기화 기본값)를 한 장으로 정리하는 것이 가장 빠른 감사입니다. `Settings → Voice`와 `Settings → Intelligence` 두 곳만 바꿔도 통제 수준이 크게 달라집니다.
- **봇 없는 녹음은 "안 보이는 만큼 동의는 사람이 챙긴다"는 뜻이다.** 참가자 목록에 봇이 안 뜨는 장점의 반대편에는 녹음 사실을 아무도 알려 주지 않는다는 책임이 있습니다. 내부 회의라도 녹음 동의·보관 기간(Don't save~Forever)·CloudSync 여부를 팀 규칙으로 먼저 정하는 편이 안전합니다.
- **로컬 SQLite + MCP = 회의록이 에이전트의 데이터 소스가 된다.** `anarlog` 실행 파일이 CLI와 stdio MCP를 겸하고 앱이 닫혀 있어도 로컬 DB를 읽습니다. 회의록을 "챗봇에 붙여 넣는 글"이 아니라 조회·제안·사람 승인(pending edit) 흐름의 데이터로 쓰는 구조는, 이 블로그의 [sqlx + SQLite Todo CLI·API](/rust-sqlx-sqlite-todo-cli-05/)처럼 **로컬 SQLite 파일 하나를 코어로 두는 설계**가 AI 앱에서도 그대로 통한다는 걸 보여 줍니다.
- **라이선스는 "MIT" 한 단어가 아니라 경로 표로 읽는다.** 이 저장소는 커뮤니티 앱은 MIT, `enterprise/`는 상용입니다. 포크·사내 배포 전에는 `LICENSING.md`의 경로 표를 열어 **어느 폴더가 어느 라이선스인지** 확인하고, MIT 층만으로 빌드·테스트되는지 보세요. "GitHub에 소스가 보인다 = 오픈소스"가 아닙니다.
- **Tauri/WebView → 네이티브 GPUI 전환의 값은 '켜 두는 도구'에서 드러난다.** 유휴 메모리 985 MiB → 52 MiB, 콜드 런치 4.4초 → 0.25초는 회의 중 늘 띄워 두는 앱에서 체감 차이를 만듭니다. 반대로 리눅스 VM의 소프트웨어 Vulkan처럼 새 UI 스택의 약점도 함께 공개돼 있어, 벤치마크를 조건과 함께 읽는 자세가 중요합니다.
- **비용은 "무료 앱 + 내 키"와 "유료 클라우드"의 분업으로 설계됐다.** Free에서도 온디바이스·BYOK 전사와 로컬 CLI·MCP가 열려 있고, Pro($14/월)는 클라우드 전사·LLM·동기화·공유·자동화를 얹습니다. API 키 요금은 제공자마다 달라서, 문서는 "분당 비용을 피하려면 온디바이스 또는 Pro 클라우드"라는 기준을 제시합니다. 회의 수가 많은 팀은 전사 분당 요금과 Pro 좌석 비용을 함께 계산해 보는 편이 좋습니다.
- **로컬 회의 AI를 고를 때는 한국어 경로를 먼저 확인한다.** 클라우드 언어 목록(49개)과 Apple Speech 라이브(한국어 포함)에는 한국어가 있지만, Soniqo Parakeet의 25개 언어에 한국어는 없습니다. 한국어 회의를 완전 로컬로 돌리려면 Whisper `.bin`(녹음 후 배치)이나 Apple Speech(라이브, macOS 26), 또는 한국어를 지원하는 내 키·로컬 서버 모델을 골라야 합니다.
- **같은 결의 오픈소스와 비교해 보라.** 내가 고른 모델과 문서로만 돌리는 로컬 RAG는 [AnythingLLM](/anything-llm-local-ai-rag-agent/), 출처 줄까지 인용하는 셀프호스팅 지식 위키는 [Synthadoc](/synthadoc-self-hosted-llm-wiki/), 개인정보 비식별화 도구는 [Presidio](/presidio-pii-detection-anonymization/), 일일 소식 레이더는 [Horizon](/horizon-personal-ai-news-radar/)이 다룹니다. anarlog는 그중 **회의 오디오 캡처와 로컬 회의록**이라는 자리에 선 도구입니다.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요?

**커뮤니티 앱은 MIT 오픈소스로 무료**이고, 무료 플랜(Free $0)에서도 온디바이스 전사 무제한, 로컬 녹음·노트, 내 API 키(BYOK), 로컬 API·CLI·MCP·웹훅을 쓸 수 있습니다. **Pro는 $14/인/월 또는 $140/인/년**(30일 무료 체험)으로 클라우드 전사·클라우드 LLM, 시스템 전체 받아쓰기, CloudSync(종단간 암호화), 공유, 자동 캡처·자동화가 붙습니다. BYOK는 앱이 아니라 **그 API 제공자에게 요금**을 냅니다. 엔터프라이즈 구성요소(`enterprise/`)는 별도 상용 계약입니다.

### Q. 회의에 봇이 들어오나요?

아니요. anarlog는 **마이크와 시스템 오디오를 데스크톱에서 직접** 캡처하므로 Zoom·Google Meet·Teams 참가자 목록에 아무것도 뜨지 않습니다. 홈페이지는 화면 공유 중 앱이 숨겨진다고 소개합니다. 다만 봇이 안 보이는 만큼 녹음 동의는 참가자와 지역 규칙에 따라 직접 챙겨야 합니다.

### Q. 한국어 회의도 되나요?

됩니다. 다만 경로마다 다릅니다.

| 경로 | 한국어 |
| :--- | :--- |
| Anarlog Cloud(Pro) 전사 | 언어 선택 목록(49개)에 **한국어** 포함 — 선택한 언어를 지원하는 제공자로 라우트 |
| Apple Speech(온디바이스 라이브, macOS 26) | **한국어 포함** 10개 언어 중 한 번에 하나 |
| Soniqo Parakeet(온디바이스) | **한국어 없음** — 유럽 언어 25개 |
| Whisper(내 `.bin`), 내 API 키 | 고른 모델의 언어 목록에 따름 — 한국어 지원 모델 선택 필요 |

주 언어(Language)는 채팅과 요약 기본 언어이고 전사 언어에도 항상 포함됩니다. 요약 언어를 바꾼다고 기존 전사본이 번역되지는 않으며, 요약을 다시 생성해야 새 언어가 적용됩니다. 고유명사·약어는 `Settings → Voice → Vocabulary`에 넣습니다.

### Q. 완전히 오프라인으로 쓸 수 있나요?

됩니다. 단 **쓰기 전에** 로컬 모델을 준비해야 합니다: `Settings → Voice`에서 Soniqo·Apple Speech(또는 Apple Silicon에서 Whisper `.bin`)를 고르고 모델을 받은 뒤 테스트 녹음, `Settings → Intelligence`에서 LM Studio·Ollama·Unsloth(또는 적격 Apple Mac의 Apple Intelligence)를 고르고 로컬 서버를 실행합니다. 인터넷 없이도 노트 작성·녹음·재생·내보내기·로컬 전사·로컬 요약·채팅이 됩니다. 호스팅 모델, Google·Outlook 캘린더 동기화, CloudSync, 공유 링크는 연결이 필요합니다. **채팅의 웹 검색은 로컬 모델이어도 질의가 호스팅으로 나가므로** 민감한 회의에서는 피하세요.

### Q. Granola와 뭐가 다른가요?

가장 큰 차이는 **데이터가 사는 곳과 소스 코드**입니다. Granola는 계정의 AWS 미국에, Otter는 Otter 워크스페이스에 저장하고 둘 다 오픈소스 라이선스가 없습니다. anarlog는 로컬 SQLite에 저장하고 MIT로 공개하며, 온디바이스 모델·로컬 서버·내 API 키·선택적 Cloud를 고를 수 있습니다. 반대로 anarlog에는 SOC 2·ISO 27001·HIPAA 인증이 없고, Otter처럼 내가 없는 통화에 들어가는 봇 기능이나 Granola식 관리형 공유 워크스페이스 같은 부분은 뒤진다고 README가 밝힙니다. Granola 공식 내보내기 기록 가져오기도 지원합니다.

### Q. 내 회의 데이터는 어디에 저장되고, 밖으로 나가나요?

노트·트랜스크립트는 **로컬 SQLite(`app.db`)** 와 로컬 파일, 녹음은 로컬 파일입니다. 밖으로 나가는 것은 ① 내가 고른 호스팅 전사 제공자(오디오) ② 내가 고른 호스팅 지능 제공자(텍스트·지시문) ③ 채팅 웹 검색 질의(호스팅 리서치) ④ 하루 1회 모델 목록 GET ⑤ PostHog 사용 분석·세션 리플레이·오류 보고(끄기 가능) ⑥ **Pro의 CloudSync(기본 켜짐, 종단간 암호화)** ⑦ 명시적으로 켠 Cloud API & Connectors의 서버 판독용 사본 ⑧ 공유 링크 — 아래 표대로입니다. 완전 로컬로 쓰려면 두 설정을 모두 로컬로 바꾸고 CloudSync·공유·웹 검색을 끄세요.

### Q. API 키는 안전한가요?

내 API 키는 **운영체제 보안 자격 증명 저장소**에 저장되고 앱 DB에는 들어가지 않으며, 다른 기기로 동기화되지 않습니다. 요청은 데스크톱 앱에서 설정한 base URL로 **직접** 나갑니다. 다만 OpenRouter처럼 키에 따라 리전 base URL을 먼저 바꿔야 하는 경우가 있고, LiteLLM 게이트웨이는 관리자가 설정하면 카드가 잠깁니다. 키를 붙인 제공자의 보존·학습 정책은 그 제공자 약관을 따라야 합니다.

### Q. CLI·MCP로 무엇을 할 수 있나요?

로컬 DB를 읽어 회의 목록·상세·전사(페이지 단위)·반복 회의 이력·내보내기를 조회하고, 요약·메모 편집을 **보류 제안**으로 올린 뒤 사람이 데스크톱 앱에서 적용·거절하게 할 수 있습니다. stdio 로컬 MCP는 포트를 열지 않고 Anarlog 서버로 회의 데이터를 보내지 않으며, 앱이 닫혀 있어도 동작합니다. 원격 에이전트가 필요하면 `Cloud API & Connectors`를 켜고 OAuth로 읽기 전용 Cloud MCP(`https://api.anarlog.so/mcp`)를 붙입니다. `skills/anarlog` 스킬이 에이전트가 언제·어떻게 쓰면 되는지 안내합니다.

### Q. 어떤 OS에서 돌아가나요?

macOS 15 이상(Apple Silicon·Intel), Windows 10/11 x64(베타), Linux x64·ARM64(베타; Debian 13·Ubuntu 24.04 이상, Arch, glibc 2.39 이상). Windows·Linux는 베타이고 마이크 감지·자동 중지·회의 채팅 캡처는 macOS·Linux 전용입니다. Mac App Store 빌드는 CLI 번들이 빠지고, Apple Silicon Mac만 온디바이스 내장 전사(Soniqo·Apple Speech·Whisper `.bin`)의 혜택을 봅니다(문서 기준).

### Q. 라이선스는 무엇이고, 상업적으로 써도 되나요?

**커뮤니티 앱은 MIT**라 상업적 이용·수정·배포·사적 이용이 가능하고, 저작권 고지(“Copyright (c) 2023-present Fastrepl, Inc.”)와 라이선스 사본을 포함하면 됩니다. 그러나 **`enterprise/` 경로는 상용 라이선스**로 MIT가 아니며, 프로덕션 사용·수정·재배포에는 Fastrepl과의 서면 계약이 필요합니다. 경로별 경계는 `LICENSING.md`에 있습니다. 법률 자문이 아니므로 상업적 재배포 전 원문 확인이 필요합니다.

### Q. 아쉬운 점이나 한계는 무엇인가요?

- **인증 부재·미국 클라우드**: SOC 2·ISO 27001·HIPAA 없음, Anarlog Cloud는 미국.
- **문서와 README 불일치**: 온디바이스 Whisper가 Windows·Linux에서도 되는지 문서와 README가 다르게 적혀 있습니다.
- **완전 로컬은 설정 두 곳을 다 바꿔야**: 하나만 로컬이면 다른 쪽은 밖으로 나가고, 웹 검색 질의는 로컬 설정이어도 호스팅으로 갑니다.
- **Pro CloudSync 기본 켜짐**: 복구 키를 잃으면 Anarlog도 복구할 수 없습니다.
- **Windows·Linux 베타**: 자동화·온디바이스 기능이 macOS보다 좁습니다.
- **한국어 온디바이스 선택지가 좁음**: Soniqo는 유럽 언어 25개뿐이라 한국어는 Apple Speech(라이브)나 Whisper `.bin`(배치), 클라우드·내 키에 기대야 합니다.
- **빠른 변경**: 약 1.8일에 한 번 릴리스, 최근 7일 커밋 385개, 보안 수정은 최신 릴리스만.
- **깃허브 저장소 크기 1.01 GiB**: 소스에서 직접 빌드할 때 부담이 있습니다.
- **열린 이슈 3건**: 빈 노트 삭제 시 녹음·전사 영구 삭제(#9478), 초기 부팅 화면 멈춤(#9298), Bluetooth 스피커 에코 캔슬레이션(#9253).

## 원문 및 관련 링크

- GitHub 저장소: [fastrepl/anarlog](https://github.com/fastrepl/anarlog) · [README.md](https://github.com/fastrepl/anarlog/blob/main/README.md) · [LICENSE (MIT)](https://github.com/fastrepl/anarlog/blob/main/LICENSE) · [LICENSE.enterprise](https://github.com/fastrepl/anarlog/blob/main/LICENSE.enterprise) · [LICENSING.md](https://github.com/fastrepl/anarlog/blob/main/LICENSING.md) · [SECURITY.md](https://github.com/fastrepl/anarlog/blob/main/SECURITY.md) · [CONTRIBUTING.md](https://github.com/fastrepl/anarlog/blob/main/CONTRIBUTING.md) · [skills/anarlog/SKILL.md](https://github.com/fastrepl/anarlog/blob/main/skills/anarlog/SKILL.md) · [릴리스](https://github.com/fastrepl/anarlog/releases) · [Discussions](https://github.com/fastrepl/anarlog/discussions)
- 공식 사이트·문서: [anarlog.so](https://anarlog.so) · [다운로드](https://anarlog.so/download) · [가격](https://anarlog.so/pricing) · [변경 기록 2.0.22](https://anarlog.so/changelog/desktop/2.0.22/) · [Rebuilding Anarlog in GPUI (2026-11-26)](https://anarlog.so/blog/rebuilding-anarlog-in-gpui/) · [anarlog vs Granola](https://anarlog.so/blog/anarlog-vs-granola/) · [anarlog vs Otter](https://anarlog.so/blog/anarlog-vs-otter/) · [Security](https://anarlog.so/security) · [EU & GDPR](https://anarlog.so/eu)
- 문서: [문서 홈](https://docs.anarlog.so) · [Models and providers](https://docs.anarlog.so/models-and-providers) · [Data, privacy, and retention](https://docs.anarlog.so/data-and-privacy) · [Use Anarlog offline](https://docs.anarlog.so/offline) · [Use multiple languages](https://docs.anarlog.so/languages) · [CLI installation](https://docs.anarlog.so/installation) · [MCP for agents](https://docs.anarlog.so/agents/mcp) · [Anarlog skill](https://docs.anarlog.so/agents/skills) · [FAQ](https://docs.anarlog.so/help)
- 열린 이슈: [이슈 #9478 (빈 노트 삭제 시 녹음·전사 영구 삭제)](https://github.com/fastrepl/anarlog/issues/9478) · [이슈 #9298 (초기 부팅 화면 멈춤)](https://github.com/fastrepl/anarlog/issues/9298) · [이슈 #9253 (Bluetooth 스피커 에코 캔슬레이션 꺼짐)](https://github.com/fastrepl/anarlog/issues/9253)
- 이 블로그의 관련 글: [Rust 실전 #5 — sqlx + SQLite Todo CLI](/rust-sqlx-sqlite-todo-cli-05/) · [AnythingLLM — 로컬 LLM 올인원 AI 에이전트](/anything-llm-local-ai-rag-agent/) · [Synthadoc — 셀프호스팅 LLM 위키](/synthadoc-self-hosted-llm-wiki/) · [Presidio — 개인정보 탐지·비식별화](/presidio-pii-detection-anonymization/) · [Horizon — 개인 AI 뉴스 레이더](/horizon-personal-ai-news-radar/)
