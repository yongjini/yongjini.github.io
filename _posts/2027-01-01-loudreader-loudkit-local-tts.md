---
layout: post
title: "[오픈소스 추천] loudreader/loudkit — 기기 안에서 64개 목소리·10개 언어로 읽어 주는 로컬 TTS 툴킷 (한국어 미지원 · SDK 5종 · ★ 70 · Apache-2.0 · v0.2.0)"
description: "64개 목소리와 10개 언어, 10초 음성 복제를 기기 안에서 돌리는 로컬 TTS 툴킷 loudkit. 한국어 미지원 확인, SDK 5종, Apache-2.0·CC-BY 목소리와 클로닝 주의점까지 정리합니다."
date: 2027-01-01 09:40:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "로컬TTS", "loudkit", "온디바이스AI", "보이스클로닝", "음성합성"]
image:
  path: /images/loudkit-2027-01-01.png
  alt: "loudreader/loudkit 대표 이미지 — 크림색 배경의 파스텔 톤 아이소메트릭 일러스트. 가운데 둥근 원형 대 위에 분홍빛과 민트색이 섞인 주크박스 모양의 음성 기계가 서 있고, 그 위에는 작은 마이크가 꽂혀 있습니다. 기계 옆면의 반짝이는 스피커 구멍에서 무지개빛 음파 리본이 뻗어 나와 오른쪽의 다섯 갈래로 갈라지며, 각 끝에는 둥근 받침 위에 놓인 브라우저 창, 스마트폰, 터미널 장치, 톱니바퀴 두 개, 또 다른 앱 창 타일이 있습니다. 왼쪽에는 초상화 실루엣이 그려진 목소리 프로필 카드가 층층이 쌓여 있고 한 장이 기계의 슬롯에 꽂혀 있으며, 그 아래에는 오디오 파형 조각이 놓여 있습니다. 기계 앞쪽에는 발광하는 회로 기판 위에 민트색과 연보라색 모델 블록 두 개가 놓여 있고, 오른쪽 아래에는 작은 로봇이 음성 막대가 그려진 말풍선을 들고 서 있습니다. 구름, 별, 작은 점들이 배경을 채웁니다(텍스트·로고 없음)"
permalink: /loudreader-loudkit-local-tts/
---

클라우드 TTS API에 글을 보내면 목소리는 좋지만, 책 본문·사내 문서·개인 메모처럼 **밖으로 나가면 안 되는 글**은 보내는 순간부터 고민이 생깁니다. 반대로 기기에 들어 있는 기본 읽어 주기 기능은 몇몇 언어만 자연스럽고, 어떤 모델을 어떤 데이터로 만들었는지 들여다보기도 어렵습니다.

[loudreader/loudkit](https://github.com/loudreader/loudkit)은 그 사이를 겨냥한 오픈소스입니다. 저장소 한 줄 설명은 이렇습니다 — **"Local text-to-speech: 64 voices, 10 languages, voice cloning, SDKs for Python, Swift, Go, Rust and TypeScript."** 읽기 앱 [LoudReader](https://loudreader.io)가 실제 음성 엔진으로 쓰는 코드를 Apache-2.0으로 공개한 것이고, README는 이렇게 시작합니다 — **"Text-to-speech that runs on your own hardware."** 첫 모델 다운로드 뒤에는 오프라인으로 돌고, 계정도 텔레메트리도 사용료도 없다고 밝힙니다.

2027년 1월 1일 09시 43분(한국 시간) 조회 기준, 별은 **70개**, 포크는 **10개**입니다. 저장소가 만들어진 것은 **2026년 8월 23일 08시 58분 KST**이니 약 **4개월(131일)** 차입니다. 닷새 만에 별 3,900개가 붙은 어제의 [PocketNT](/everettjf-pocketnt-windows-on-android/)와 달리, 소스·가중치·논문·SDK 5종·CI를 두루 갖췄는데도 별은 아직 **70개인 작고 조용한 프로젝트**입니다. 그만큼 이 글은 "인기"보다 **실제로 무엇을 해 주고, 어디에 못 쓰는지**를 따져 보는 데 초점을 맞췄습니다.

이 글에서는 GitHub API로 메타데이터·이슈·PR·릴리스·언어 비율을 조회하고, README·`VOICES.md`·`NOTICE`·`RESPONSIBLE_USE.md`·`SUPPORTED.md`·`SECURITY.md`·`PRIVACY.md`·`CHANGELOG.md`·`docs/` 가이드·모델 카드·논문(`paper/loudR.pdf`, 22쪽)을 직접 읽었습니다. 여기에 더해 **이 작업 환경(Linux x86_64, Python 3.12)에 `loudkit==0.2.0`을 실제로 설치해 CLI와 한국어 거부 여부를 실측**했습니다. 다만 **합성·복제·속도 측정은 하지 못했습니다**(이유는 아래 "직접 확인한 것" 절에 적었습니다).

> **이미지 안내**: 맨 위 대표 이미지는 이 글을 위해 새로 만든 AI 개념 일러스트(1344×756, 텍스트·로고 없음)입니다. 실제 앱 화면이 아닙니다. 실제 목소리 데모는 [보이스 갤러리](https://loudreader.github.io/loudkit/demo/)와 [Hugging Face 데모](https://huggingface.co/spaces/jer3mi/loudkit)에서 들을 수 있습니다.

> **검증 범위 안내**: 2027-01-01 09:43~09:55 KST에 GitHub API(`repos/loudreader/loudkit`, releases, tags, languages, contributors, commits, check-runs, issues, branches, stargazers)와 Hugging Face API(`loudreader/loudr-1`, `loudreader/loudr-1-turbo`), PyPI·npm·crates.io·Go 모듈 프록시·pypistats를 조회했습니다. 실측은 Python 3.12.16 가상환경에 `pip install loudkit==0.2.0`(기본 의존성만)을 설치해 `loudkit --version`·`--help`·`doctor`·`text`·`voices`·하위 명령 도움말까지 실행한 범위입니다. **torch(추론 백엔드)와 747 MB 가중치를 내려받아 실제로 소리를 만들어 보지는 못했고, 이 환경에는 GPU도 없습니다.** 따라서 음질·화자 유사도·속도 수치는 모두 저장소 문서·모델 카드·논문 값이며, 수치는 조회 시점 스냅샷입니다.

## 3줄 핵심 요약

- **기기 안에서 도는 다국어 TTS 툴킷**: ★ **70** · 포크 **10** · 구독자 **1** · `open_issues_count` **23** = **열린 이슈 0 + 열린 PR 23** · 라이선스 **Apache-2.0** · 최신 **`v0.2.0`**(2026-12-28 03:55 KST) · 주 언어 **Python 41.0% + TypeScript 19.7% + Swift 12.7% + Rust 12.4% + Go 11.9%** · 저장소 생성 **2026-08-23 08:58 KST** · `main` 커밋 **24개** · 기여자 **1명**(`pepinu`).
- **목소리 64개·언어 10개, 한국어는 없다**: 영어 10개와 스페인어·프랑스어·독일어·이탈리아어·폴란드어·포르투갈어(유럽 2 + 브라질 4)·네덜란드어·스웨덴어·덴마크어 각 6개입니다. 텍스트 전처리 계층도 **12개 언어**(위 10개 + 핀란드어·노르웨이어)뿐이라, `loudkit text --language ko`는 실측에서 **`unsupported: 'ko'; known: da, de, en, es, fi, fr, it, nl, no, pl, pt, sv`** 로 거부됐습니다. 한국어 목소리도, 한국어 텍스트 처리도 없습니다.
- **10초 음성으로 복제, SDK 5종, 클라우드 없이**: 5~10초 녹음으로 약 **150 KB** `.safetensors` 프로필을 만들어 Python·Swift·Go·Rust·TypeScript에서 같은 모델(`loudreader/loudr-1`, `loudreader/loudr-1-turbo`)을 씁니다. 코드와 가중치는 모두 **Apache-2.0**이지만 토크나이저·화자 인코더는 Chatterbox의 **MIT**, 내장 목소리 64개의 원본은 **CC0 31개 + CC-BY-4.0 33개**(출처 표시 조건)입니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [loudreader/loudkit](https://github.com/loudreader/loudkit) · 기본 브랜치 `main` · **2026-08-23 08:58 KST** 생성(2026-08-22 23:58 UTC) · GitHub 조직 `loudreader`(2025-10-24 가입, 공개 저장소 3개, 블로그 loudreader.io) · 홈페이지 [loudreader.github.io/loudkit](https://loudreader.github.io/loudkit/) → 실제 안내 사이트 [loudkit.loudreader.io](https://loudkit.loudreader.io/) · GitHub 주제 **14개**(`coreml`·`golang`·`local-ai`·`offline`·`on-device`·`onnx`·`pytorch`·`rust`·`speech-synthesis`·`swift`·`text-to-speech`·`tts`·`typescript`·`voice-cloning`) · 저장소 크기 **52,882 KB** |
| 별 · 포크 · 이슈 | ★ **70** · 포크 **10** · 구독자 **1** · `open_issues_count` **23** = **열린 이슈 0 + 열린 PR 23** · **닫힌 이슈 0** · 닫힌 PR **35**(그중 병합 **15**, 닫힘 미병합 20) — 2027-01-01 09:43 KST GitHub API·Search API 조회 |
| 릴리스 · 커밋 | 릴리스 **4개** · 태그 **9개**(`v0.2.0`·`v0.1.3`·`v0.1.2`·`v0.1.1`·`v0.1.0` + Go 모듈용 `go/v0.2.0`·`go/v0.1.3`·`go/v0.1.1`·`go/v0.1.0`) · 첫 릴리스 **`v0.1.0` 2026-08-26 05:44 KST** · 최신 **`v0.2.0` 2026-12-28 03:55 KST** · 브랜치 **27개**(대부분 dependabot) · `main` 커밋 **24개**(첫 커밋 2026-08-26 04:34 KST) · 최신 커밋 **`5051574`**("Add CITATION.cff so the repository can be cited (#58)", 2026-12-28 08:10 KST) · `pushed_at` 2026-12-28 08:10 KST · 최신 커밋 CI 체크 **31개 모두 success** |
| 기여자 | REST API 기여자 **1명** — `pepinu` 24커밋 · 병합 PR 15개 전부 `pepinu` · GitHub(2014년 가입, 공개 저장소 54개) · 논문 저자 **Jeremi Podlasek**, Hugging Face 데모 Space는 `jer3mi/loudkit` |
| 언어 · 라이선스 | **Python 41.0%**(3,229,861 B) · **TypeScript 19.7%**(1,548,407 B) · **Swift 12.7%**(999,855 B) · **Rust 12.4%**(974,482 B) · **Go 11.9%**(934,780 B) · JavaScript 0.7% · CSS 0.7% · Astro 0.2% 외, 합계 약 **7.87 MB** · **Apache-2.0**(`LICENSE`, 11,308 B) + `NOTICE`(13,069 B, 업스트림 라이선스) |
| 모델 | [loudreader/loudr-1](https://huggingface.co/loudreader/loudr-1) — 합성 체크포인트 **747 MB**(746,632,228 B), HF 다운로드 **263**·좋아요 **4** · [loudreader/loudr-1-turbo](https://huggingface.co/loudreader/loudr-1-turbo) — **714 MB**, 다운로드 **204**·좋아요 **7** · 둘 다 HF 라이선스 표기 **apache-2.0** · 두 저장소 전체 크기는 ONNX·CoreML 그래프까지 합쳐 **5.91 GB**(157개 파일)·**5.76 GB**(165개 파일) |
| 패키지 | PyPI `loudkit` **0.2.0**(2026-12-27 등록) · npm `loudkit` **0.2.0**(2026-12-27 18:53 UTC) · crates.io `loudkit` **0.2.0** · Go 모듈 `github.com/loudreader/loudkit/go` **v0.2.0** · Swift Package Manager **0.2.0** — 다섯 배포처가 같은 날 0.2.0 |
| 다운로드 규모 | PyPI 최근 30일 **453**(pypistats 2027-01-01: 하루 35·일주일 310) · npm 최근 30일(12-01~12-30) **351** · crates.io 누적 **105** · GitHub 릴리스 자산 누적 다운로드 **42회**(4개 릴리스·자산 12개 합계) |
| 실행 형태 | Python 라이브러리 + CLI 8명령(`speak`·`text`·`clone`·`voices`·`download`·`serve`·`verify`·`doctor`) · Swift/Go/Rust/TypeScript 포트 · HTTP·gRPC·MCP(프리뷰) 서버 · Linux Speech Dispatcher 모듈 · Claude Code/ChatGPT/Codex용 플러그인(스킬 4개) · Dockerfile(직접 빌드, 사전 빌드 이미지 없음) |
| 공식 문서 | [README](https://github.com/loudreader/loudkit/blob/main/README.md) · [문서 인덱스](https://github.com/loudreader/loudkit/blob/main/docs/README.md) · [목소리 목록](https://github.com/loudreader/loudkit/blob/main/VOICES.md) · [모델 카드](https://github.com/loudreader/loudkit/blob/main/docs/MODEL_CARD.md) · [책임 있는 사용](https://github.com/loudreader/loudkit/blob/main/RESPONSIBLE_USE.md) · [지원 범위](https://github.com/loudreader/loudkit/blob/main/SUPPORTED.md) · [벤치마크](https://github.com/loudreader/loudkit/blob/main/docs/benchmarks.md) · [논문 PDF](https://github.com/loudreader/loudkit/blob/main/paper/loudR.pdf) |

> **숫자 이야기 1 — `open_issues_count` 23은 이슈가 아니라 전부 PR이다**: GitHub은 PR도 이슈로 셉니다. 실제로 나눠 보면 **열린 이슈 0개**에 열린 PR이 23개(그중 `dependabot[bot]`의 의존성 범프가 **22개**)입니다. 저장소가 열린 뒤 지금까지 **이슈가 단 한 건도 등록되지 않았고**(열림 0·닫힘 0), 작업은 전부 PR로만 이뤄졌습니다(병합 15건 모두 `pepinu`). 열린 dependabot PR 22개는 **2026-09-01~11-17**에 올라온 채 아직 병합되지 않았고, 외부 기여 PR 1개([#54](https://github.com/loudreader/loudkit/pull/54), TensorBlock MCP Index 배지 추가, 12-24)도 대기 중입니다.
>
> **숫자 이야기 2 — 별 70·구독자 1**: 별 70개에 비해 구독자(subscribers)는 1명입니다. 포크 10개 중 **7개는 마지막 푸시가 본체 최신 커밋과 같은 시각**(2026-12-28 08:10 KST)이라, 갈라져 발전한 포크는 사실상 없습니다. 별이 붙은 시점별 추이(스타게이저 타임라인)는 API 권한 제약으로 조회하지 못했습니다.
>
> **숫자 이야기 3 — 릴리스 4개, 그런데 태그는 9개**: `v0.1.2` 태그가 있지만 릴리스·패키지는 없습니다. CHANGELOG는 "0.1.2 태그는 저장소 CI를 통과했으나 별도 Rust 소비자 검사에서 배포가 멈춰 어떤 패키지도 레지스트리에 도달하지 못했다"고 적습니다. 그래서 패키지 버전도 0.1.0 → 0.1.1 → 0.1.3 → 0.2.0으로 건너뜁니다.
>
> **숫자 이야기 4 — 0.2.0은 나흘 전 새벽의 일이다**: GitHub 릴리스 `v0.2.0` 게시 시각은 **2026-12-27 18:55 UTC = 2026-12-28 03:55 KST**이고, 최신 커밋은 같은 날 **08:10 KST**입니다. 이후 이 글을 쓰는 2027-01-01 오전까지 나흘 넘게 새 커밋이 없습니다. 0.2.0 하나에 새 가중치·목소리 64개·스튜디오 정리·논문이 함께 들어온 큰 릴리스입니다.
>
> **숫자 이야기 5 — 최신 커밋 CI 31개 체크가 모두 통과**: macOS·Windows·Linux, Python 3.10~3.14, Node 20·22, Go 1.25, Rust stable·msrv 1.88·CoreML, Swift(macOS), ONNX 패리티, 퍼즈 패리티까지 31개 체크가 모두 `success`입니다. 릴리스마다 CycloneDX SBOM(`loudkit-sbom.cdx.json`, 28 KB)을 자산으로 붙입니다.

## 프로젝트 소개 — 무엇을 하는가

loudkit은 **"말하게 해 주는" 추론 툴킷**입니다. 자기 하드웨어에서 텍스트를 음성으로 바꾸고, 몇 초짜리 녹음으로 목소리를 복제해 그 목소리로 읽게 합니다. README가 스스로 소개하는 범위는 이렇습니다.

- **64개 목소리, 10개 언어**: 목소리 프로필이 모델 저장소의 `voices/`에 들어 있어 이름으로 부릅니다.
- **보이스 클로닝**: 약 10초 분량(5~10초 권장)의 한 사람 녹음으로 목소리 프로필을 만듭니다.
- **네이티브 SDK 5종**: Python(참조 구현), Swift, Go, Rust, TypeScript.
- **첫 다운로드 뒤 오프라인**: 계정 없음, 텔레메트리 없음, 사용료 없음.
- **LoudReader의 음성 엔진**: 읽기 앱 [LoudReader](https://loudreader.io)가 이 가중치를 씁니다. 앱 사이트는 "기기에서 음성이 생성된다, 계정 불필요, 단어 할당량 없음"을 내세웁니다.

계보는 **Chatterbox**입니다. [Resemble AI의 Chatterbox](https://github.com/resemble-ai/chatterbox)(MIT)를 교사 모델로 삼아, 토큰 생성기(generator)와 음향 모델을 각각 가지치기·증류해 더 작고 빠르게 만든 것입니다. 0.2.0에 들어온 논문 제목은 **"loudR: Compact and Fast Multilingual Text-to-Speech with Voice Cloning"**(저자 Jeremi Podlasek, 22쪽)이고, 저장소에는 모델 카드(`docs/MODEL_CARD.md`, `docs/MODEL_CARD-turbo.md`), 벤치마크(`docs/benchmarks.md`), 패리티 리포트(`docs/parity-measured.md`), 신원 계약(`docs/reference/IDENTITY-CONTRACT.md`)이 함께 있습니다.

저장소는 모노레포입니다. `python/`(라이브러리·CLI), `swift/`, `go/`, `rust/`, `js/`, `site/`(Astro Starlight 문서 사이트), `proto/`(gRPC 스키마), `plugins/`(에이전트 플러그인), `integrations/`(Speech Dispatcher·systemd), `research/`(평가·벤치마크 스크립트), `tools/`(릴리스 빌드·ONNX/CoreML 내보내기), `paper/`, `notebooks/`가 나뉘어 있습니다. `loudreader.github.io/loudkit`는 이제 "Loudkit has moved" 안내만 남기고 `loudkit.loudreader.io`로 보냅니다(자바스크립트·메타 리프레시, 둘 다 HTTP 200 확인).

## 목소리 64개와 10개 언어 — 한국어는 없다

이 글에서 가장 먼저 확인해야 할 사실입니다. **loudkit의 64개 목소리와 10개 언어에 한국어는 없습니다.** `VOICES.md` 표 64행을 직접 집계한 결과는 이렇습니다.

| 언어 | 목소리 수 | 대표 이름 | 원본 라이선스 |
| :--- | ---: | :--- | :--- |
| English | 10 | `clara`·`emma`·`henry`·`joe`·`kathleen`·`lucy`·`miles`·`oliver`·`oscar`·`sophie` | CC0 10 |
| Spanish | 6 | `carmen`·`dave`·`diego`·`elena`·`javier`·`pilar` | CC-BY 5 · CC0 1 |
| French | 6 | `antoine`·`colette`·`elise`·`henri`·`julien`·`margot` | CC-BY 6 |
| German | 6 | `anja`·`jonas`·`kerstin`·`lukas`·`stefan`·`thorsten` | CC-BY 4 · CC0 2 |
| Italian | 6 | `dante`·`giulia`·`lorenzo`·`matteo`·`paola`·`silvia` | CC-BY 5 · CC0 1 |
| Polish | 6 | `darkman`·`ewa`·`gosia`·`marek`·`tomasz`·`zofia` | CC-BY 4 · CC0 2 |
| Portuguese | 6 | 유럽(`beatriz`·`tugao`) 2 + 브라질(`caio`·`ines`·`rafael`·`tiago`) 4 | CC-BY 5 · CC0 1 |
| Dutch | 6 | `bram`·`daan`·`joost`·`nathalie`·`pim`·`sander` | CC-BY 4 · CC0 2 |
| Swedish | 6 | `anders`·`astrid`·`erik`·`linnea`·`nils`·`selma` | CC0 6 |
| Danish | 6 | `freja`·`mette`·`mikkel`·`rasmus`·`signe`·`soren` | CC0 6 |
| **합계** | **64** | — | **CC-BY-4.0 33 · CC0 31** |

- **목소리의 출처**: 64개 모두 "음성 기술용으로 기부되거나, 그 사용을 허락한 CC0·CC-BY 코퍼스"에서 나왔고, `docs/voices/roster/provenance.json`에 기부자·동의 근거·원본 녹음 SHA-256·프로필 SHA-256이 기록됩니다. 출처별로는 Multilingual LibriSpeech(MLS) 29개, NST 스웨덴·덴마크 12개, Kyutai(`tts-voices`와 음성 기부) 10개, OHF-Voice(나부카사) 기부 10개, CML-TTS 2개, Thorsten-Voice 1개입니다. 가중치와 별개로 **원본 녹음 WAV는 재배포하지 않습니다**.
- **텍스트 전처리 계층은 12개 언어**: `SUPPORTED.md`는 "숫자·서수·연도·시간·백분율·통화 기호(€·$·£)를 확장하는 텍스트 준비가 12개 언어"라고 적습니다. 실측에서 확인한 목록은 **`da, de, en, es, fi, fr, it, nl, no, pl, pt, sv`** 입니다. 여기에는 **핀란드어(fi)와 노르웨이어(no)** 가 들어 있지만, 이 둘의 **내장 목소리는 없습니다**(목소리 언어는 10개). 텍스트만 처리되고 목소리는 없는 상태이니, 이 언어로 읽히려면 직접 복제한 목소리가 필요합니다.
- **한국어는 두 목록 모두에 없다**: `loudkit text --language ko "안녕하세요."`는 **`unsupported: 'ko'; known: da, de, en, es, fi, fr, it, nl, no, pl, pt, sv`** 를 출력하고 끝났습니다(`--language ja`도 같은 거부). Hugging Face 모델 카드의 `language` 태그도 `en, es, de, pt, fr, it, pl, nl, sv, da` 10개뿐이고, 논문도 "열 개 언어(영어·스페인어·프랑스어·포르투갈어·독일어·이탈리아어·네덜란드어·스웨덴어·덴마크어·폴란드어)로 평가했다"고 밝힙니다. 학습 데이터도 2단계에서 **10개 언어 582,000문장, 화자 423명**입니다. 즉 한국어는 목록에서 빠진 것이 아니라 **애초에 학습·평가 대상이 아닙니다**.
- **영어만 귀로 평가했다**: README와 모델 카드는 "영어만 귀로 평가했고, 나머지 9개 언어는 자동 검사만 했을 뿐 원어민 검토가 없다. 원어민이라면 들어 보고 알려 달라"고 솔직하게 적습니다. 모델 카드에는 "사람을 대상으로 한 청취 테스트(listening test)는 하지 않았다"는 문장도 있습니다.

## 두 모델 — loudr-1과 loudr-1-turbo

| 항목 | **loudr-1** (기본) | **loudr-1-turbo** |
| :--- | :--- | :--- |
| 성격 | 기본 모델 | "더 빠르고, 자연스러움은 조금 덜하다" |
| 논문의 구조 | 토큰 생성기 16층 **177.8 M** 파라미터 · 음향 모델 2스텝 | 토큰 생성기 12층 **161.4 M** · **두 토큰을 한 번에** 예측, 음향 모델 1스텝 |
| 10초 음성의 네트워크 평가 횟수(논문) | **252회** | **126회** |
| 합성 체크포인트 크기 | 747 MB | 714 MB |
| HF 다운로드·좋아요 | 263 · 4 | 204 · 7 |
| WER ↓ (10개 언어, 100문장×3목소리×3회) | **3.15%** | 3.48% |
| 화자 유사도 ↑ | **0.746** | 0.743 |

- **교사 모델과 비교**: 논문·모델 카드는 두 모델이 증류해 온 Chatterbox Multilingual(생성기 30층, 약 520 M, 같은 조건에서 평가 520회)보다 **단어 오류율이 낮다**고 적습니다 — 교사 모델 WER 4.06%, 화자 유사도 0.768. 다만 **화자 유사도는 교사 모델보다 낮고**(0.746·0.743 vs 0.768), "영어 자원자 40명의 목소리를 따라가는 정도는 loudr-1이 0.10, turbo가 0.08 더 낮았다"고 밝힙니다. 논문 초록은 WER를 3.2%·3.5%로 반올림해 적습니다.
- **0.2.0의 새 가중치**: 두 모델 모두 10개 언어 423명 화자로 추가 학습됐습니다. 아키텍처·크기·속도는 그대로지만 **같은 텍스트·목소리·시드라도 0.1.x와 다른 낭독이 됩니다**. 예전 가중치를 쓰려면 `revision="v0.1.3"`으로 고정하면 됩니다.

### 측정된 속도 (README·`docs/benchmarks.md`, 0.1.1 기준)

배수는 실시간 대비 배속(1.0x = 실시간)이고, 높을수록 빠릅니다.

| 경로 | 하드웨어 | loudr-1 | loudr-1-turbo |
| :--- | :--- | ---: | ---: |
| 분리 PyTorch(생성기 CPU + 렌더러 MPS) | Apple M3 Pro | 3.29x | 5.77x |
| Swift 네이티브 생성기 + CoreML 렌더러 | Apple M3 Pro | 2.49x | 3.44x |
| ONNX Runtime CPU 프로바이더 | Apple M3 Pro | 1.14x | 1.59x |
| PyTorch + CUDA graphs | RTX 3090 | **8.55x** | **13.05x** |
| PyTorch + CUDA graphs | Jetson Orin Nano Super 25 W | 1.85x | 2.50x |

- **CPU 참조 구현은 실시간보다 느리다**: 벤치마크 페이지의 M3 Pro 기준 PyTorch CPU 참조가 **0.29x · 0.56x**입니다. 같은 M3 Pro에서도 PyTorch 손잡이를 어떻게 잡느냐(분리 PyTorch 3.29x vs CPU 참조 0.29x)에 따라 11배나 차이가 납니다. **GPU(CUDA·MPS)가 없으면 turbo + ONNX·CoreML이 사실상 기본 선택**입니다. x86 CPU만 있는 서버·NAS라면 "실시간 낭독"은 기대하기 어렵습니다.
- **GPU 서버 벤치마크도 있다**: CUDA graphs 기준 A100 40 GB 7.68x·11.87x, L4 7.50x·11.93x, T4 5.16x·7.95x, GTX 1080 Ti 2.12x·4.26x(그래프 이득 거의 없음). 배치 처리량은 **토큰 생성기만 잰 값**으로 A100 batch 64에서 loudr-1 85.3x·turbo 223.6x인데, 샘플링·프리필·렌더링은 시간에서 빠져 있어 **단일 요청 지연이나 종단 간 RTF가 아닙니다**.
- **주의**: 이 표들은 **버전 0.1.1을 2026-09-06에 잰 값**입니다. 0.2.0 릴리스 노트는 "아키텍처·크기·속도는 그대로"라고 하지만 0.2.0 가중치로 다시 잰 표는 아닙니다.

### 다운로드 크기 (0.2.0, 모델 카드 기준)

| 모델 | Torch | Torch + 복제 | ONNX | ONNX + 복제 | CoreML | CoreML + 복제 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| loudr-1 | 0.75 GB | 1.28 GB | 2.60 GB | 3.13 GB | 2.46 GB | 2.99 GB |
| loudr-1-turbo | 0.72 GB | 1.25 GB | 2.44 GB | 2.97 GB | 2.44 GB | 2.97 GB |

- 합성 체크포인트 `loudr-1.safetensors` 747 MB, 복제용 `loudr-1-enrollment.safetensors` 523 MB, 화자 인코더 `ve.safetensors` 5.7 MB, 목소리 64개 10 MB, 토크나이저 70 KB입니다. **스튜디오 정리 모델은 여기에 없는 1 GB**를 따로 받습니다(아래 복제 절).
- "복제" 크기는 `--with-cloning`으로 받는 등록(enrollment) 자산이 더해진 값입니다. ONNX·CoreML은 백엔드 그래프 가중치까지 포함하므로 Torch보다 2~3배 큽니다.
- Hugging Face 저장소 전체(모든 백엔드 포함)는 loudr-1 5.91 GB(파일 157개), turbo 5.76 GB(파일 165개)입니다. **한 백엔드만 골라 받으려면 `loudkit download --for torch`·`onnx`·`coreml`** 중 하나를 쓰면 됩니다.

## 보이스 클로닝 — 10초 녹음에서 150 KB 프로필까지

```bash
pip install "loudkit[torch,audio,enroll,hub]"
loudkit clone my-recording.wav --checkpoint loudreader/loudr-1 --name my-voice --language en
loudkit speak --voice voices/my-voice.safetensors "Now in a cloned voice." -o cloned.wav
```

Python에서는 같은 일을 `lk.enroll`로 합니다.

```python
import loudkit as lk

mine = lk.enroll("my-recording.wav", "loudreader/loudr-1", name="my-voice")
mine.save("voices/my-voice.safetensors")  # ~150 KB
```

- **입력 규칙**: 로컬 WAV 또는 FLAC **한 파일**, 한 화자의 깨끗한 **5~10초**. 1초 미만, 30초 초과, 무음, NaN·Inf 샘플은 모델을 돌리기 전에 거부합니다. URL·녹음·배치는 지원하지 않습니다.
- **결과물**: 약 **150 KB**짜리 `.safetensors` 프로필 하나. 복사·배포·버전 관리가 모델과 따로 됩니다. POSIX에서 파일 권한은 `0600`으로 저장됩니다. 두 모델 모두 같은 프로필을 받습니다.
- **`--language`는 필수**: loudkit은 목소리의 언어를 스스로 감지하지 않습니다. 이 값이 그 목소리로 글을 읽을 때 적용되는 텍스트 규칙을 정합니다. (한국어는 이 값으로 넣을 수 있는 언어 목록에 없습니다.)
- **스튜디오 정리(0.2.0 신규)**: 기본값으로 녹음을 그대로 등록하지 않고, MIT 라이선스 음성 복원 모델 **Sidon**(Wataru Nakata·Yuki Saito)으로 **깨끗한 48 kHz 음성으로 다시 말하게 한 뒤** 등록합니다. 1 GB 모델을 처음 한 번 내려받고, CPU에서 몇 초 걸립니다. 문서에 따르면 64개 목소리·문장 2개씩 실험에서 **쉼 구간 잡음이 평균 7 dB 줄었지만 화자 유사도는 0.72 → 0.68로 내려갔습니다**. 원음이 이미 깨끗하거나 목소리 닮음이 더 중요하면 `--no-studio`(Python `studio=False`)로 원본 그대로 등록하라고 안내합니다. 스튜디오 정리는 torch가 필요해 `--device onnx`·`coreml`에서는 기본으로 꺼져 있습니다.
- **포트별 차이**: Go·Rust·JavaScript·Swift 패키지의 `enroll`은 스튜디오 정리 없이 녹음을 그대로 등록합니다(정리한 프로필을 읽는 것은 됩니다). MCP 서버에는 복제 도구가 없습니다.

## 다섯 SDK와 설치 — 같은 알고리즘, 같은 시드

### Python (참조 구현)

```bash
pip install "loudkit[torch,audio,hub]"
loudkit speak --voice joe "Hello from loudkit." --play
```

```python
import loudkit as lk

engine = lk.load("loudreader/loudr-1")
voice = engine.voice("joe")

engine.synthesize("Hello from loudkit.", voice, seed=7).save("hello.wav")
```

- `torch`가 모델을 돌리고, `audio`가 WAV를 쓰고, `hub`가 이름으로 릴리스를 받아 옵니다. `engine.voices()`가 64개 이름을 돌려주고, `synthesize`는 긴 글을 잘라 하나의 파형으로, `engine.stream(...)`은 같은 오디오를 조각조각 내줍니다.
- 백엔드는 `device=`로 고릅니다 — `cuda`·`mps`·`cpu`·`onnx`·`coreml`. 기본은 CUDA → Apple 실리콘 → CPU 순입니다. `device="onnx"`는 `pip install "loudkit[onnx,audio,hub]"`가 필요합니다.
- **시드**: 같은 텍스트·목소리·시드는 **같은 모델·빌드·기기·백엔드·실행 설정**에서 같은 파형을 냅니다. 기기나 백엔드가 다르면 파형이 달라질 수 있고(측정된 허용 범위 안), 폴란드어 ONNX는 토큰부터 torch와 갈라진다고 신원 계약 문서에 적혀 있습니다.
- `loudkit text 'Dr. Smith paid $12.' --language en`은 모델을 부르지 않고 **무엇으로 읽힐지**만 미리 보여 줍니다.

### Swift (CoreML, macOS 14+ 또는 iOS 17+)

```swift
import LoudKit

let engine = try await Engine.load("loudreader/loudr-1")
let voice = try engine.voice(named: "joe")
try engine.synthesize("Hello from loudkit.", voice: voice, seed: 7).saveWav("hello.wav")
```

`Package.swift`에 `.package(url: "https://github.com/loudreader/loudkit", from: "0.2.0")`를 추가합니다.

### Go (ONNX Runtime)

`go get github.com/loudreader/loudkit/go@v0.2.0`

```go
eng, err := loudkit.Load("loudreader/loudr-1")
if err != nil { log.Fatal(err) }
defer eng.Close()
v, err := eng.Voice("joe")
if err != nil { log.Fatal(err) }
res, err := eng.Synthesize("Hello from loudkit.", v, loudkit.Options{Seed: 7})
if err != nil { log.Fatal(err) }
if err := res.SaveWav("hello.wav"); err != nil { log.Fatal(err) }
```

### Rust (ONNX Runtime)

`cargo add loudkit@0.2.0`

```rust
use loudkit::{Engine, Options};

let mut engine = Engine::load("loudreader/loudr-1")?;
let voice = engine.voice("joe")?;
let options = Options { seed: 7, ..Default::default() };
engine.synthesize("Hello from loudkit.", &voice, &options)?.save_wav("hello.wav")?;
```

### TypeScript (ONNX Runtime, Node 20)

`npm install loudkit@0.2.0`

```typescript
import { Engine } from "loudkit";

const engine = await Engine.load("loudreader/loudr-1");
const voice = engine.voice("joe");
(await engine.synthesize("Hello from loudkit.", voice, { seed: 7 })).saveWav("hello.wav");
await engine.close();
```

- **공통 조건**: Go와 Rust는 기기에 `libonnxruntime`이 필요합니다(`brew install onnxruntime` 또는 ONNX Runtime 릴리스 빌드). 다섯 구현은 **같은 conformance fixture**를 통과하고, 어디서 토큰이 같고 어디서 달라질 수 있는지 `docs/reference/IDENTITY-CONTRACT.md`에 적어 둡니다. "새 기능은 Python에 먼저 들어오고, fixture와 함께 포트로 옮겨진다"는 규칙도 `SUPPORTED.md`에 있습니다.
- **캐시 위치**: Swift·Go·Rust·JS 포트는 `~/Library/Caches/loudkit/loudreader--loudr-1`(macOS) 또는 `~/.cache/loudkit/loudreader--loudr-1`(Linux)를 함께 씁니다. `$LOUDKIT_CACHE`로 옮길 수 있습니다.
- **미리 받기**: `loudkit download loudreader/loudr-1 --for onnx --local-dir loudr-1`, 목록은 `loudkit voices loudreader/loudr-1`.

## 서버와 에이전트 연동 — 한 번 올리고 여러 요청 받기

747 MB 체크포인트는 불러오는 데 몇 초 걸리므로, 반복 사용은 서버 하나에 엔진을 올려 두는 쪽을 안내합니다. `loudkit serve`는 **HTTP 기본**, `--grpc`, `--mcp`로 전송 방식을 고릅니다.

```bash
pip install "loudkit[server,hub]"
loudkit serve --checkpoint loudreader/loudr-1 --port 8765
```

```bash
curl -X POST localhost:8765/v1/synthesize -H 'Content-Type: application/json' \
  -d '{"text":"Hello.","voice":"joe","seed":7}' -o out.wav
```

- **라우트**: `/v1/voices`, `/v1/synthesize`, `/v1/synthesize/stream`(SSE 스트리밍), `/health`. 한 번에 한 요청을 렌더하고, 대기 포함 최대 32개까지 받습니다(넘으면 `503` + `Retry-After`). 텍스트는 **10,000자 상한**(넘으면 `422`), 본문 크기 상한도 있습니다(`413`).
- **포맷**: `wav`(기본) · `pcm16`(헤더 없는 16비트 리틀엔디언) · `flac` · `ogg`(Vorbis) · `mp3` · `opus`. 인코딩은 `soundfile`이 쓰는 libsndfile이 맡고, mp3·opus 코덱은 `soundfile` 휠에 들어 있습니다(로컬 libsndfile에 그 코덱이 없으면 합성 전에 거부합니다).
- **응답 헤더**: `X-Loudkit-Duration`·`X-Loudkit-Tokens`·`X-Loudkit-Sample-Rate`·`X-Loudkit-Fingerprint`·`X-Loudkit-Truncated`·`X-Loudkit-Continuation`. **`X-Loudkit-Truncated: true`는 토큰 상한에서 잘렸다는 뜻**이니 200 응답이어도 이 헤더를 확인해야 합니다. `X-Loudkit-Continuation` 값을 다음 요청의 `previous_tokens`(최대 4096개)로 보내면 긴 글의 끊긴 이음을 이어 붙입니다.
- **OpenAI 호환 경로**: `POST /v1/audio/speech`가 OpenAI 음성 API와 같은 모양을 받습니다. 그래서 OpenAI 음성 API를 쓰는 에이전트는 **설정만 바꿔** 로컬 loudkit에 붙습니다.

```bash
curl -s http://127.0.0.1:8765/v1/audio/speech \
  -H 'Content-Type: application/json' \
  -d '{"model":"tts-1","input":"Deploy complete.","voice":"joe","response_format":"wav"}' \
  -o out.wav
```

- **OpenAI 경로에서 다른 점**: `model`은 받고 무시, 목소리 이름은 loudkit 라이브러리 이름만(`alloy`·`coral` 등은 `404`), `response_format` 기본값이 `wav`(OpenAI는 mp3), `aac`는 `400`, `speed` 범위는 0.5~2.0(OpenAI는 0.25~4.0), `stream_format: "sse"`는 무시되고 한 번에 응답합니다. 스트리밍은 자체 `/v1/synthesize/stream`의 이벤트 형식으로 받습니다.
- **에이전트 설정 예(문서 기준)**: OpenClaw는 `openai` TTS 제공자에 `baseUrl: "http://127.0.0.1:8765/v1"`·`apiKey: "local"`·`speakerVoice: "joe"`를, Hermes Agent는 `~/.hermes/config.yaml`에 `base_url`·`api_key`·`voice`를 적습니다. 두 에이전트 모두 음성 메모에는 Opus, 그 밖에는 mp3를 요청하는데 서버가 둘 다 돌려줍니다.
- **MCP(프리뷰)**: `pip install "loudkit[mcp,hub]"` 뒤 `loudkit serve --mcp --checkpoint loudreader/loudr-1`. stdio로 세 도구를 엽니다 — `list_voices`, `synthesize(text, voice, seed, language, speed, previous_tokens, format)`, `describe()`. 오디오는 base64로 돌려주고 `format: "flac"`이면 같은 샘플을 절반 크기로 줍니다. 복제 도구는 없습니다.
- **gRPC**: `loudkit serve --grpc`, 스키마는 `proto/loudkit.proto`. **Speech Dispatcher 모듈**은 `integrations/speech-dispatcher/`에 있어 Orca·Firefox·`spd-say` 같은 리눅스 화면 낭독기에서 쓸 수 있습니다.
- **Docker**: 사전 빌드 이미지는 없고 저장소 루트 `Dockerfile`을 직접 빌드합니다. `VARIANT=cpu`(1.45 GB, torch CPU), `cuda`(약 5 GB), `onnx`(779 MB, torch 없음). `python:3.12-slim` 기반에 uid 10001 비특권 사용자, `compose.yaml`이 7개 환경 변수를 읽습니다.
- **출처 표시(프로비넌스)**: Python `Result.save()`가 쓰는 WAV와 서버가 돌려주는 WAV에는 기본으로 **서명 없는 기계 판독 메모**(JUMBF 모양 박스)가 들어가 모델·목소리·시드·백엔드·오디오 체크섬을 적습니다. `loudkit verify`가 이 메모를 읽습니다. **C2PA가 아니고 서명도 없습니다.** Go·Rust·JS·Swift 포트가 쓰는 WAV에는 이 메모가 없습니다.

## 직접 확인한 것 — 패키지 설치와 CLI 실측

이 작업 환경(Linux x86_64, Python 3.12.16)에 가상환경을 만들고 **`pip install loudkit==0.2.0`(기본 의존성만)** 을 설치해 확인한 것입니다. torch·onnxruntime·coremltools·soundfile·librosa·fastapi 등은 설치하지 않았습니다(그래서 함께 깔린 것은 `numpy 2.3.5`·`safetensors 0.8.0`·`tokenizers 1.0.1`과 그 의존성인 `huggingface_hub 2.9.0`뿐입니다).

| 확인한 것 | 결과 |
| :--- | :--- |
| `pip install loudkit==0.2.0` | 성공. PyPI 최신 0.2.0, 요구 Python `>=3.10` |
| `loudkit --version` | `0.2.0` |
| `loudkit --help` | 8개 명령: `speak`·`text`·`clone`·`voices`·`download`·`serve`·`verify`·`doctor` (설명: "Text to speech that behaves the same everywhere.") |
| `loudkit doctor` | `torch`·`onnxruntime`·`coremltools` **missing**, `huggingface_hub` installed, 체크포인트·캐시 없음 — 즉 이 환경은 추론 백엔드 미설치 상태 |
| `loudkit text "Hello from loudkit."` | `Hello from loudkit.` 그대로 출력 |
| `loudkit text --language ko "안녕하세요."` | **`unsupported: 'ko'; known: da, de, en, es, fi, fr, it, nl, no, pl, pt, sv`** |
| `loudkit text --language ja "こんにちは"` | 같은 거부 (일본어도 없음) |
| `loudkit text --language fi "Hyvää päivää."` | 통과 — 텍스트 계층은 핀란드어를 처리하지만 내장 목소리는 없음 |
| `loudkit voices` | **64개 이름** 출력(`anders`…`zofia`). Hugging Face `loudreader/loudr-1` 저장소 파일 목록을 조회해 읽고, `VOICES.md` 64행과 이름이 일치 |
| `loudkit speak --help` | `--device cpu,cuda,mps,onnx,coreml`·`--provider`·`--voice`·`--seed`·`--language`·`--speed 0.5~2.0`·`--no-provenance`·`--play` 확인 |
| `loudkit clone --help` | `--name`·`--language` 필수, WAV·FLAC 5~10초, 30초 초과 거부, `--studio/--no-studio`, `--no-end-in-silence` 확인 |
| `loudkit download --help` | `--for` 선택지 torch·onnx·coreml, `--with-cloning`, `--revision`, `--local-dir` 확인 |

**하지 못한 것(솔직히 밝힙니다)**: torch 설치와 747 MB 가중치 다운로드를 하지 않아 **실제 합성(`speak`)·복제(`clone`)·서버(`serve`) 실행과 속도·음질 측정은 하지 못했습니다.** 이 환경에는 GPU도 없습니다. 위 표의 "실측"은 패키지 설치·CLI 도움말·텍스트 전처리·목소리 목록 조회까지이고, **합성 음질·화자 유사도·속도 수치는 모두 저장소 문서·모델 카드·논문 값**입니다. 목소리 샘플은 [보이스 갤러리](https://loudreader.github.io/loudkit/demo/)(모든 목소리를 짧은·중간·긴 글 세 길이로)와 [Hugging Face Space `loudreader/voices`](https://huggingface.co/spaces/loudreader/voices)에서 직접 들을 수 있습니다.

## 어디에 쓰면 좋을까? (주요 활용처)

1. **영어·유럽 9개 언어 책·문서 낭독**: 이 프로젝트의 본래 용도입니다. LoudReader 앱이 이미 같은 가중치를 쓰고, 64개 목소리로 긴 글을 청크로 나눠 읽고 스트리밍할 수 있습니다. 다만 **한국어 책은 읽지 못합니다**.
2. **접근성(화면 낭독)**: 리눅스 Speech Dispatcher 모듈이 `loudkit serve`로 요청을 넘겨, Orca·Firefox·`spd-say` 같은 응용 프로그램이 loudkit 목소리로 말합니다.
3. **게임·더빙·로컬라이제이션·프로토타이핑**: 성우의 서면 동의를 받은 목소리로 프로필(150 KB)을 만들어 게임 빌드에 넣거나, 같은 대사를 여러 목소리로 미리 들어 보는 용도. 산업용으로는 "10개 언어" 범위 안에서만 가능합니다.
4. **AI 에이전트에 목소리 붙이기**: `loudkit serve`의 OpenAI 호환 `/v1/audio/speech`에 OpenClaw·Hermes Agent 같은 에이전트를 설정만 바꿔 연결합니다. 에이전트가 보내는 텍스트가 외부 TTS 회사로 나가지 않습니다.
5. **음성 연구·재현성 있는 실험**: 같은 시드로 같은 파형을 내는 신원 계약, 다섯 SDK의 conformance fixture, 논문과 벤치마크 스크립트(`research/`, `tools/`)가 공개돼 있어 로컬 TTS 파이프라인을 비교·평가하는 기준으로 쓸 만합니다.
6. **오프라인 내레이션 파이프라인**: 한 번 받아 두면 네트워크 없이 돌고, 계정·요금·할당량이 없습니다. 폐쇄된 환경에서 영어·유럽어 콘텐츠를 읽어 주는 데는 잘 맞습니다.

**맞지 않는 경우**: 한국어·일본어·중국어 낭독, 감정·억양 제어(범위 밖), 모델 학습·파인튜닝(범위 밖), 안드로이드·WebAssembly(범위 밖), 공개 인터넷에 바로 노출하는 프로덕션 TTS 서버(범위 밖).

## 어제의 tinyasr와 짝꿍 — 기기 안 '귀'와 '입'

어제 46번째 글에서 다룬 [dkaraush/tinyasr](/dkaraush-tinyasr-multilingual-int4-asr/)는 **음성을 글로 바꾸는 STT(받아쓰기)** 였고, loudkit은 **글을 음성으로 바꾸는 TTS** 입니다. 둘 다 "모델을 한 번 받으면 기기 안에서, 계정 없이" 돈다는 점은 같지만, 겹치는 언어 범위가 정반대로 어긋납니다.

| 항목 | [dkaraush/tinyasr](/dkaraush-tinyasr-multilingual-int4-asr/) (46편) | **loudreader/loudkit** (이 글, 48편) |
| :--- | :--- | :--- |
| 하는 일 | 음성 → 글 (STT 받아쓰기) | 글 → 음성 (TTS 합성) |
| 언어 | **73개 언어**(한국어 CER 5.5, FLEURS) | **10개 목소리 언어 · 12개 텍스트 언어**, **한국어 없음** |
| 모델 크기 | 30~38 MiB INT4 팩(한국어 36.0 MiB) | 747 MB(합성) + 523 MB(복제) + 1 GB(정리), ONNX·CoreML은 2.4~3.1 GB |
| 런타임 | Rust 라이브러리·C API·WebAssembly | Python(PyTorch/ONNX/CoreML)·Swift·Go·Rust·TypeScript |
| 라이선스 | Apache-2.0(2026-12-29 변경, 재라이선싱 동의 이슈 열림) | Apache-2.0 + 업스트림 MIT + 목소리 CC-BY 33개 |
| 커뮤니티 | ★ 13,484 · 포크 1,415 | ★ 70 · 포크 10 · 기여자 1명 |
| 실측 범위 | 웹 데모에서 한국어 받아쓰기 실행 | 패키지 설치·CLI·한국어 거부 확인(합성은 미실행) |

- **조합 그림**: 회의 녹음을 tinyasr로 받아쓰고 → 그 요약을 loudkit으로 읽어 주는 "기기 안 음성 왕복"은 기술적으로 가능합니다. 다만 **한국어 회의록은 tinyasr이 받아쓰지만 loudkit이 읽지 못합니다.** 한국어로 왕복하려면 TTS 쪽은 다른 엔진이 필요합니다. loudkit이 잘하는 언어(영어·스페인어·프랑스어·독일어 등)의 회의·문서라면 두 프로젝트를 같은 기기에 올려 완전한 오프라인 루프를 만들 수 있습니다.
- **크기 감각**: tinyasr의 한국어 팩은 36 MiB인데, loudkit은 가장 가벼운 Torch 합성만 0.75 GB입니다. 같은 "기기 안"이라도 STT는 경량 INT4, TTS는 0.7 GB대 모델이라는 차이가 있습니다.

## 다른 글과 이어 읽기

| 항목 | **loudreader/loudkit** (이 글, 48편) | [dkaraush/tinyasr](/dkaraush-tinyasr-multilingual-int4-asr/) (46편) | [fastrepl/anarlog](/fastrepl-anarlog-local-ai-notepad/) (38편) | [HKUDS/nanobot](/hkuds-nanobot-lightweight-personal-agent/) |
| :--- | :--- | :--- | :--- | :--- |
| 무엇인가 | 기기 안 로컬 TTS·보이스 클로닝 툴킷 | 기기 안 다국어 음성 인식 라이브러리 | 회의 오디오를 기기에 적는 AI 노트패드 | 메신저로 일하는 경량 개인 에이전트 |
| 음성 역할 | 글 → 소리 | 소리 → 글 | 회의 음성 → 노트 | 에이전트의 음성 답장(연동) |
| 한국어 | **미지원** | 받아쓰기 CER 5.5 | 지원 경로 있음 | 해당 없음 |
| 라이선스 | Apache-2.0(+MIT 업스트림·CC-BY 목소리) | Apache-2.0 | MIT + 상용 | MIT |
| 특히 맞는 경우 | 영어·유럽어 책·문서 낭독, 에이전트 음성 | 한국어 포함 다국어 받아쓰기 | 회의록 자동 정리 | 채팅 채널 자동화 |

- **로컬 음성 3종 세트**: 받아쓰기 [tinyasr](/dkaraush-tinyasr-multilingual-int4-asr/) · 회의 노트 [anarlog](/fastrepl-anarlog-local-ai-notepad/) · 읽어 주기 **loudkit**은 모두 "오디오를 밖으로 보내지 않는다"를 내세우지만, 한국어 커버리지는 tinyasr·anarlog 쪽이 넓고 loudkit은 비어 있습니다.
- **에이전트와 음성**: [HKUDS/nanobot](/hkuds-nanobot-lightweight-personal-agent/) 같은 개인 에이전트에 loudkit의 OpenAI 호환 경로를 붙이면, 메신저 음성 답장을 클라우드 TTS 없이 만들 수 있습니다. 다만 한국어 음성 답장은 loudkit으로는 안 됩니다.
- **"밑바닥부터 다시 쓴 엔진" 계열**: 어제의 [PocketNT](/everettjf-pocketnt-windows-on-android/)(유저 모드 NT 커널)와 [cloudflare/kitesurf](/cloudflare-kitesurf-workers-browser-engine/)(Workers 브라우저 엔진)처럼, loudkit도 Chatterbox를 증류해 추론 그래프·SDK·장치 배치를 직접 다시 잡은 경우입니다.
- [오픈소스 추천 카테고리](/category/github-picks/)에서 다른 글을 볼 수 있습니다.

## 보안 · 운영 시 꼭 챙길 주의사항

### 1. 라이선스는 세 겹이다 — 코드·가중치·목소리

- **코드**: **Apache-2.0**(`LICENSE` 11,308 B). `NOTICE`에 업스트림 구성요소와 라이선스가 정리돼 있습니다.
- **가중치**: Hugging Face `loudreader/loudr-1`과 `loudreader/loudr-1-turbo` 모두 라이선스 표기가 **apache-2.0**이고, 모델 카드도 "코드와 loudr-1·loudr-1-turbo 릴리스는 Apache-2.0"이라고 적습니다.
- **업스트림(MIT)**: loudkit의 가중치는 **Chatterbox(Resemble AI, MIT)** 에서 증류한 파생물입니다. `NOTICE`는 "토크나이저와 등록에 쓰는 화자 인코더(`ve.safetensors`, 5.7 MB)는 업스트림 산출물을 그대로 가져와 MIT 조건으로 재배포한다"고 밝힙니다. 아키텍처 구현은 CosyVoice(Apache-2.0)·S3Tokenizer(Apache-2.0)·3D-Speaker CAM++(Apache-2.0)·FunASR(MIT)·Real-Time-Voice-Cloning(MIT)·Unicode License v3 등 "모두 Apache-2.0과 호환되는 허용적 라이선스"라고 적습니다.
- **내장 목소리의 라이선스**: 64개 프로필은 Apache-2.0 소프트웨어와 별개로 **각자의 조건**을 따릅니다 — **CC0 31개와 CC-BY-4.0 33개**. CC-BY 목소리(MLS 29개, CML-TTS 2개, Kyutai `tts-voices`의 프랑스어 2개)는 출처 표시 조건이 붙으므로, 그 목소리로 만든 결과물을 공개할 때는 `VOICES.md`에 적힌 원본 출처를 함께 적는 것이 안전합니다. 이 글은 법률 자문이 아닙니다.
- **학습 데이터의 빈틈**: 모델 카드는 "Chatterbox 자체의 학습 데이터는 Resemble AI가 관리하며 이 프로젝트는 문서화하지 않는다"고 명시합니다. 교사 모델 쪽 데이터 출처까지 확인해야 하는 상업 이용이라면 이 문장이 걸립니다. loudkit이 추가로 학습한 데이터는 "Project Gutenberg·Wikipedia 텍스트, 8개 목소리 1단계, 10개 언어 582,000문장·423명 화자 2단계(MLS·LibriTTS-R·NST 덴마크·스웨덴)"로 적혀 있습니다.

### 2. 보이스 클로닝 — 동의가 없으면 도구가 아니라 위험이다

- `RESPONSIBLE_USE.md`는 **"loudkit은 목소리 샘플의 주인이 누구인지 검증할 수 없다. 당신이 그 사용 권한을 가졌는지에 대한 책임은 당신에게 있다"** 로 시작합니다. 허용되는 것(본인 목소리, 서면 허락, 공개 라이선스 녹음, 접근성·복원, 동의받은 내레이션·더빙·게임·연구)과 금지되는 것(기만·사기·괴롭힘을 위한 사칭, 음성 인증 우회, 다른 목적으로 공개된 팟캐스트·강의·영상 목소리의 무동의 복제, 무동의 식별 가능 인물의 프로필 배포)을 나눠 적습니다. **"녹음이 공개돼 있다는 것이 동의를 뜻하지는 않는다"** 는 문장이 두 번 나옵니다.
- 유지보수자는 "익명 사칭, 음성 인증 우회, 생성 오디오의 출처 메모 제거를 도와 달라는 이슈·PR은 닫는다"고 명시합니다. 실제로 저장소에는 이슈가 0건이라 그런 요청이 올라온 적은 아직 없습니다.
- **EU AI Act 제50조**를 인용합니다 — 합성 오디오 생성 시스템에 기계 판독 가능한 표시를 요구하는 조항이며, 조문은 형식을 지정하지 않고 C2PA도 이름하지 않습니다. loudkit은 C2PA를 쓰지 않고, 자체 메모도 서명이 없어 **컴플라이언스 판정이 아니라고 스스로 밝힙니다**. Go·Rust·JS·Swift 포트는 메모 없는 일반 PCM을 씁니다. 배포자라면 별도 서명·고지를 직접 붙여야 합니다.
- `loudkit clone`은 프로필을 `0600`으로 저장합니다. `enroll`을 다른 사람에게 열어 주기 전에 `RESPONSIBLE_USE.md`를 먼저 읽으라고 안내합니다.

### 3. 서버 — 샌드박스가 없고, 기본은 인증도 없다

- `SECURITY.md`: **"`loudkit serve`에는 샌드박스가 없다. 기본 바인드인 루프백에서는 인증도 없다 — 그 포트에 닿을 수 있는 누구나 디스크의 모든 목소리로 합성할 수 있다."**
- 루프백이 아닌 주소로 바인드하려면 `--allow-public`이 필요하고, 그때는 **베어러 토큰이 필수**입니다(`LOUDKIT_TOKEN` 환경 변수 권장, `--token`은 다른 계정이 명령줄을 읽을 수 있어 비권장, 최소 16자, 없으면 생성해 stderr에 출력). 공개 바인드에서는 클라이언트 주소별로 **12회 버스트 후 2초에 1회**로 제한하다가 `429`를 줍니다. **TLS는 없습니다** — 토큰과 오디오가 평문으로 지나가므로 Caddy·nginx·로드밸런서·SSH 터널로 앞에서 TLS를 끝내라고 안내합니다.
- 루프백에서는 토큰을 무시하고 속도 제한도 없으며, `Host` 헤더가 `localhost`·`127.0.0.1`·`::1`이 아니면 `403 bad_host`를 줍니다. 리버스 프록시가 루프백 `Host`를 넘기도록 설정해야 합니다(Caddy는 `header_up Host {upstream_hostport}`).
- `SUPPORTED.md`는 **"프로덕션 공개 서버"를 0.1의 범위 밖**으로 못 박습니다. 공개 배포에는 자체 인증·속도 제한·TLS·요금·남용 방지가 앞에 있어야 합니다.
- **목소리 프로필은 열쇠**: 프로필 파일을 읽을 수 있으면 그 목소리로 합성할 수 있습니다. 목소리 디렉터리 접근을 제한하세요.
- **의존성**: `pyproject.toml`은 대부분 최소 버전만 선언하고 Python 잠금 파일이 없습니다(`numpy<2.4`·`mcp<3`·`protobuf<8`만 상한). `SECURITY.md` 스스로 "중요한 배포 전에는 검증된 버전 조합으로 설치를 확인하라"고 적습니다. 핀을 고정하고 SBOM을 활용하세요.
- **텔레메트리**: 공식 ONNX Runtime 빌드는 Microsoft 텔레메트리가 기본 켜짐인데, loudkit은 초기화 전에 `ORT_DISABLE_TELEMETRY=1`을 설정합니다. 다만 "응용 프로그램이 loudkit보다 먼저 ONNX Runtime을 초기화하면 그 프로세스에서는 그쪽 책임"이라고 적습니다.

### 4. 개인정보 — 무엇이 밖으로 나가나

- `PRIVACY.md`: **"우리는 아무것도 수집하지 않는다. 텍스트·오디오·녹음·프로필을 받는 서버를 운영하지 않고, 사용 데이터·분석·오류 보고를 보내지 않는다."**
- 밖으로 나가는 요청은 소프트웨어·모델 내려받기뿐입니다 — **Hugging Face**(모델·목소리·복제 모델, Python 복제의 스튜디오 정리 모델 1 GB)와 패키지 레지스트리(PyPI·npm·crates.io·Go 모듈 프록시·Swift용 GitHub).
- **새 커밋 확인**: Hub에 닿을 수 있으면 `lk.load`가 **프로세스당 한 번 새 커밋을 확인하고 받아옵니다**. 재현성이 중요하면 `revision=`에 **전체 커밋 해시**를 주거나 로컬 릴리스 디렉터리를 쓰세요(해시면 확인을 건너뜁니다).
- 에이전트 플러그인(`plugins/loudkit`, 스킬 4개)은 **지침만 들어 있고 서버가 없습니다**. ChatGPT 안에서는 코드와 명령만 주고, 셸이 있는 코딩 에이전트에서는 사용자의 컴퓨터에서 loudkit을 실행합니다.

### 5. 커뮤니티·유지보수 규모 — 작고 정돈된 1인 프로젝트

- **규모**: ★ 70 · 구독자 1 · 포크 10 · 기여자 1명 · `main` 커밋 24개 · **이슈 0건**. 2026-08-23 생성 이후 약 4개월 동안 릴리스 4개, 패키지 5개 배포처에 같은 날 올리는 꼼꼼함이 있지만, 외부 기여·질문·버그 보고가 쌓여 검증된 프로젝트는 아닙니다.
- **dependabot PR 22개가 머지되지 않은 채 쌓여 있습니다**(2026-09-01~11-17). 의존성 자동 갱신이 사실상 멈춰 있으니, 직접 쓴다면 의존성 버전을 고정하고 보안 업데이트를 직접 챙겨야 합니다.
- **품질 장치**: 최신 커밋 CI 31개 체크 모두 성공, 릴리스마다 CycloneDX SBOM, `RELEASING.md`(54 KB) 릴리스 절차서, `CITATION.cff`, `SECURITY.md`, `PRIVACY.md`, `CODE_OF_CONDUCT.md`, 논문·벤치마크·패리티 리포트. "1인 프로젝트치고는 이례적으로 정돈돼 있다"고 읽을 근거들입니다.
- **최신 활동**: 최신 커밋 2026-12-28 08:10 KST(`5051574`), 이후 이 글 작성(2027-01-01 09:43 KST)까지 나흘 넘게 새 커밋 없음. 버전을 고정해 쓰려면 태그(`v0.2.0`)와 전체 커밋 해시를 적어 두세요.

### 6. 문서가 서로 다른 부분 (팩트체크 메모)

- `SUPPORTED.md` 본문은 **"loudkit 0.2.0 supports the features below"** 인데 제목은 **"What loudkit 0.1 supports"**, 절 제목도 "Out of scope for 0.1", "Download sizes for 0.1.1"로 남아 있습니다. 같은 문서의 다운로드 표도 "for 0.1.1"이라 적혀 있지만, 모델 카드의 표는 "for 0.2.0" 기준입니다.
- 속도 표는 **"measured on 0.1.1 on 2026-09-06"** 이라고 못 박혀 있습니다. 0.2.0의 새 가중치로 다시 잰 표는 아직 없습니다.
- README는 "영어만 **귀로 평가**했다"고, 모델 카드는 "**사람을 대상으로 한 청취 테스트는 하지 않았다**"고 적습니다. 비공식 귀 확인과 공식 청취 테스트를 구분한 문장으로 보이지만, 문구만 보면 서로 어긋나 보입니다.
- 논문 초록의 WER **3.2%·3.5%** 는 모델 카드의 3.15%·3.48%를 반올림한 값입니다.
- LoudReader 앱 사이트는 "10개 언어 23명의 스튜디오 내레이터"를 안내합니다 — 라이브러리의 64개 목소리와 수가 다릅니다(앱이 일부를 골라 쓰는 것으로 보이나, 앱 쪽 문서는 확인하지 못했습니다).
- GitHub 저장소의 홈페이지 필드는 `loudreader.github.io/loudkit/`인데, 실제로는 "Loudkit has moved" 페이지만 남기고 `loudkit.loudreader.io`로 넘깁니다(둘 다 HTTP 200, 2027-01-01 확인).

## 오늘의 실무 포인트 (인사이트)

1. **한국어가 없는 것은 실수가 아니라 설계다** — LoudReader라는 "영어권 포함 10개 언어 독서 앱"의 엔진을 공개한 프로젝트라, 목소리 10개 언어·텍스트 12개 언어 어디에도 한국어·일본어·중국어가 없습니다. 국내 서비스에 검토한다면 "한국어 TTS는 다른 엔진"이 전제이고, loudkit은 **다국어 보조 낭독·영어 문서 읽어 주기** 자리에 두는 것이 현실적입니다. 이 사실을 먼저 확인하지 않고 별 70개와 "64 voices, 10 languages" 문구만 보고 도입하면 바로 막힙니다.
2. **라이선스는 한 덩어리가 아니다** — 코드·가중치는 Apache-2.0이지만 토크나이저·화자 인코더는 MIT, 내장 목소리 33개는 CC-BY-4.0(출처 표시), 교사 모델 Chatterbox의 학습 데이터는 문서화되지 않았습니다. "Apache-2.0이니 다 된다"가 아니라 **어떤 목소리를 썼는지, 결과물에 출처를 적었는지**까지 봐야 합니다.
3. **품질 숫자를 스스로 낮춰 공개한다** — 교사 모델보다 WER는 좋지만(3.15%·3.48% vs 4.06%) 화자 유사도는 낮고(0.746·0.743 vs 0.768), 영어 자원자 목소리에서는 0.10·0.08 더 떨어지며, 사람 청취 테스트는 없습니다. "자기 텍스트로 두 모델을 직접 비교해 보라"고 안내합니다. 벤치마크는 출발점일 뿐입니다.
4. **속도는 "GPU가 있으면"이라는 조건이 붙는다** — RTX 3090 CUDA graphs에서 8.55x·13.05x, M3 Pro에서 3.29x·5.77x지만, 같은 M3 Pro의 PyTorch CPU 참조는 **0.29x·0.56x**(실시간보다 느림)이고 ONNX CPU도 1.14x·1.59x입니다. GPU 없는 노트북·x86 서버·NAS에서는 실시간 낭독이 어렵다고 보고, 먼저 `loudkit doctor`로 백엔드를 확인하세요.
5. **다운로드 크기를 먼저 계산하라** — Torch 합성 0.75 GB, 복제까지 1.28 GB, 스튜디오 정리 +1 GB, ONNX·CoreML은 2.4~3.1 GB입니다. HF 저장소 전체는 5.9 GB. `loudkit download`의 `--for`로 백엔드를 고르고 `--with-cloning`으로 복제 자산을 더해 필요한 것만 받으세요.
6. **"같은 알고리즘을 5개 언어로"를 fixture로 묶은 방법이 참고할 만하다** — Python이 참조 구현이고 Swift·Go·Rust·TS는 호환 포트입니다. 같은 텍스트·목소리·시드가 같은 빌드·기기·백엔드에서 비트 단위 같은 파형을 내는지 신원 계약으로 정의하고, 다섯 구현이 같은 conformance fixture와 패리티 리포트를 통과합니다. 다국어 SDK를 유지하는 팀이라면 이 문서 구조를 그대로 배낄 만합니다.
7. **에이전트에게 목소리를 주는 가장 흔한 길은 OpenAI 호환 경로다** — `loudkit serve`의 `/v1/audio/speech`에 OpenClaw·Hermes Agent를 설정만 바꿔 붙입니다. 다만 이 경로는 스트리밍을 무시하고 한 번에 응답하며, `model` 무시·목소리 이름 제한·`speed` 0.5~2.0 등 OpenAI와 다른 점이 있습니다. 진짜 스트리밍은 자체 `/v1/synthesize/stream`(SSE)입니다.
8. **서버는 "로컬 런타임"이지 "공개 서비스"가 아니다** — 루프백 기본은 인증 없음, 공개 바인드는 토큰·속도 제한이 붙지만 TLS·샌드박스·멀티테넌시가 없습니다. 사내에서 쓴다면 리버스 프록시 뒤 루프백에 두고, 인증·TLS·사용량 관리는 직접 앞에 두세요.
9. **★ 70은 "검증된 인기"가 아니라 "정돈된 초기 프로젝트"다** — 기여자 1명, 이슈 0, dependabot PR 22개 적체, 최근 나흘 넘게 커밋 없음. 반대로 CI 31체크, SBOM, 논문, 릴리스 노트, 보안·개인정보·책임 문서는 잘 갖춰져 있습니다. 도입 판단은 별이 아니라 **태그·커밋 해시 고정, 의존성 핀, 유지보수 지속 여부**로 하세요.

## 자주 묻는 질문 (FAQ)

### Q. 한 줄로 뭐 하는 건가요? 무료인가요?

**자기 하드웨어에서 도는 로컬 텍스트 음성 합성(TTS) 툴킷**입니다. 64개 목소리·10개 언어, 5~10초 녹음으로 목소리를 복제하는 보이스 클로닝, Python·Swift·Go·Rust·TypeScript SDK 5종을 제공합니다. 코드와 가중치(`loudr-1`·`loudr-1-turbo`)는 **Apache-2.0 무료**이고 계정·사용료·텔레메트리가 없습니다. 대신 첫 모델 다운로드(Torch 합성 기준 0.75 GB, 복제까지 1.28 GB, 스튜디오 정리 +1 GB)가 필요하고, 그 뒤에는 오프라인으로 돕니다.

### Q. 한국어를 읽어 주나요? 한국어 목소리가 있나요?

**아니요.** 내장 목소리 64개는 영어 10개와 스페인어·프랑스어·독일어·이탈리아어·폴란드어·포르투갈어·네덜란드어·스웨덴어·덴마크어 각 6개뿐이고, 텍스트 전처리도 12개 언어(`da, de, en, es, fi, fr, it, nl, no, pl, pt, sv`)만 압니다. 이 작업 환경에서 `loudkit text --language ko "안녕하세요."`를 실행하니 **`unsupported: 'ko'; known: da, de, en, es, fi, fr, it, nl, no, pl, pt, sv`** 로 거부됐습니다. 모델 카드의 언어 태그와 논문의 평가 언어에도 한국어는 없습니다. 한국어 목소리를 복제하더라도 `--language ko`로 텍스트를 처리할 수 없으니, 한국어 낭독에는 다른 TTS 엔진이 필요합니다.

### Q. 회사 제품에 넣어도 되나요? 라이선스와 클로닝에서 무엇을 조심해야 하나요?

코드와 가중치는 **Apache-2.0**이라 상업적 이용이 가능하지만, 세 가지를 함께 봐야 합니다. ① 토크나이저·화자 인코더 등 업스트림은 **Chatterbox(MIT)** 유래이고 `NOTICE`에 구성요소별 라이선스가 있습니다. ② 내장 목소리 64개는 **CC0 31개 + CC-BY-4.0 33개**라, CC-BY 목소리로 만든 결과물을 공개할 때는 `VOICES.md`의 출처를 함께 적는 것이 안전합니다. ③ 교사 모델 Chatterbox의 학습 데이터는 이 프로젝트가 문서화하지 않았습니다. 보이스 클로닝은 **동의받은 목소리만** 사용하세요 — 공개된 녹음도 동의가 아니며, loudkit은 프로필을 `0600`으로 저장하고 익명 사칭·음성 인증 우회·출처 메모 제거를 도와 달라는 요청은 닫는다고 밝힙니다. 합성 오디오 표시(EU AI Act 제50조 등)와 서버 보안(루프백 기본, 공개 바인드 시 토큰 필수·TLS 없음)은 별도로 직접 챙겨야 합니다. 이 글은 법률 자문이 아닙니다.

## 원문 및 관련 링크

- GitHub 저장소: [loudreader/loudkit](https://github.com/loudreader/loudkit) · [README](https://github.com/loudreader/loudkit/blob/main/README.md) · [VOICES.md](https://github.com/loudreader/loudkit/blob/main/VOICES.md) · [NOTICE](https://github.com/loudreader/loudkit/blob/main/NOTICE) · [LICENSE](https://github.com/loudreader/loudkit/blob/main/LICENSE) · [SUPPORTED.md](https://github.com/loudreader/loudkit/blob/main/SUPPORTED.md) · [RESPONSIBLE_USE.md](https://github.com/loudreader/loudkit/blob/main/RESPONSIBLE_USE.md) · [SECURITY.md](https://github.com/loudreader/loudkit/blob/main/SECURITY.md) · [PRIVACY.md](https://github.com/loudreader/loudkit/blob/main/PRIVACY.md) · [CHANGELOG.md](https://github.com/loudreader/loudkit/blob/main/CHANGELOG.md) · [이슈](https://github.com/loudreader/loudkit/issues) · [PR](https://github.com/loudreader/loudkit/pulls) · [릴리스](https://github.com/loudreader/loudkit/releases) · [보안 권고 페이지](https://github.com/loudreader/loudkit/security)
- 문서: [문서 인덱스](https://github.com/loudreader/loudkit/blob/main/docs/README.md) · [시작하기](https://github.com/loudreader/loudkit/blob/main/docs/guides/01-getting-started.md) · [목소리 복제](https://github.com/loudreader/loudkit/blob/main/docs/guides/03-cloning-a-voice.md) · [서버와 에이전트](https://github.com/loudreader/loudkit/blob/main/docs/guides/04-server-and-agents.md) · [모델 고르기](https://github.com/loudreader/loudkit/blob/main/docs/guides/11-choosing-a-model.md) · [Swift](https://github.com/loudreader/loudkit/blob/main/docs/guides/10-swift.md) · [Go](https://github.com/loudreader/loudkit/blob/main/docs/guides/08-go.md) · [Rust](https://github.com/loudreader/loudkit/blob/main/docs/guides/09-rust.md) · [JavaScript/TypeScript](https://github.com/loudreader/loudkit/blob/main/docs/guides/07-js-ts.md) · [모델 카드](https://github.com/loudreader/loudkit/blob/main/docs/MODEL_CARD.md) · [터보 모델 카드](https://github.com/loudreader/loudkit/blob/main/docs/MODEL_CARD-turbo.md) · [벤치마크](https://github.com/loudreader/loudkit/blob/main/docs/benchmarks.md) · [신원 계약](https://github.com/loudreader/loudkit/blob/main/docs/reference/IDENTITY-CONTRACT.md) · [Docker](https://github.com/loudreader/loudkit/blob/main/docs/platforms/docker.md) · [CLI 참조](https://github.com/loudreader/loudkit/blob/main/docs/reference/cli.md) · [패리티 리포트](https://loudkit.loudreader.io/parity-measured/) · [논문 loudR.pdf](https://github.com/loudreader/loudkit/blob/main/paper/loudR.pdf)
- 모델·데모: [Hugging Face loudreader/loudr-1](https://huggingface.co/loudreader/loudr-1) · [loudreader/loudr-1-turbo](https://huggingface.co/loudreader/loudr-1-turbo) · [보이스 갤러리](https://loudreader.github.io/loudkit/demo/) · [HF Space — loudreader/voices](https://huggingface.co/spaces/loudreader/voices) · [HF Space — jer3mi/loudkit](https://huggingface.co/spaces/jer3mi/loudkit) · [Colab 퀵스타트](https://colab.research.google.com/github/loudreader/loudkit/blob/main/notebooks/loudkit_quickstart.ipynb) · [제품 사이트 loudkit.loudreader.io](https://loudkit.loudreader.io/) · [LoudReader 앱](https://loudreader.io)
- 패키지: [PyPI loudkit](https://pypi.org/project/loudkit/) · [npm loudkit](https://www.npmjs.com/package/loudkit) · [crates.io loudkit](https://crates.io/crates/loudkit) · [Go 모듈](https://pkg.go.dev/github.com/loudreader/loudkit/go) · [v0.2.0 릴리스](https://github.com/loudreader/loudkit/releases/tag/v0.2.0)
- 관련 글: [오픈소스 추천 카테고리](/category/github-picks/) · [dkaraush/tinyasr — 기기 내 음성 인식](/dkaraush-tinyasr-multilingual-int4-asr/) · [everettjf/PocketNT — Android용 Windows 실행기](/everettjf-pocketnt-windows-on-android/) · [fastrepl/anarlog — 로컬 AI 회의 노트](/fastrepl-anarlog-local-ai-notepad/) · [HKUDS/nanobot — 경량 개인 AI 에이전트](/hkuds-nanobot-lightweight-personal-agent/) · [cloudflare/kitesurf — Workers 브라우저 엔진](/cloudflare-kitesurf-workers-browser-engine/)

> 기준: 저장소 메타데이터(★ 70 · 포크 10 · 구독자 1 · `open_issues_count` 23 = 열린 이슈 0 + 열린 PR 23 · 닫힌 이슈 0 · 닫힌 PR 35 중 병합 15 · 생성 2026-08-23 08:58 KST · `pushed_at` 2026-12-28 08:10 KST · 기본 브랜치 `main` · `main` 커밋 24개 · 브랜치 27개 · 태그 9개 · 릴리스 4개 · 최신 커밋 `5051574` 2026-12-28 08:10 KST · 최신 릴리스 `v0.2.0` 2026-12-28 03:55 KST · 저장소 크기 52,882 KB · 기여자 1명 · CI 체크 31개 모두 success · Python 41.0%·TypeScript 19.7%·Swift 12.7%·Rust 12.4%·Go 11.9% 외 합계 약 7.87 MB · Apache-2.0 · 주제 14개 · 2027-01-01 09:43 KST GitHub API 기준). Hugging Face API(`loudreader/loudr-1` 다운로드 263·좋아요 4·파일 157개 5.91 GB, `loudr-1-turbo` 다운로드 204·좋아요 7·파일 165개 5.76 GB, 둘 다 apache-2.0), PyPI·npm·crates.io·Go 모듈 프록시·pypistats, `VOICES.md`(64행 집계: CC0 31·CC-BY-4.0 33), README·`SUPPORTED.md`·`NOTICE`·`RESPONSIBLE_USE.md`·`SECURITY.md`·`PRIVACY.md`·`CHANGELOG.md`·`docs/` 가이드·모델 카드·논문(22쪽)·`loudkit.loudreader.io`를 같은 날 확인했습니다. **이 작업 환경에는 GPU가 없고 torch와 747 MB 가중치를 내려받지 않아 실제 합성·복제·서버 실행과 속도·음질 측정은 하지 못했으며**, 실측은 Python 3.12.16 가상환경에 `loudkit==0.2.0`(기본 의존성만) 설치 후 `--version`·`--help`·`doctor`·`text`(한국어·일본어 거부, 핀란드어 통과)·`voices`(64개)·하위 명령 도움말까지입니다. 음질·화자 유사도·속도 수치는 모두 저장소 문서·모델 카드·논문 값이며, 수치는 조회 시점 스냅샷이라 이후 달라질 수 있습니다.
