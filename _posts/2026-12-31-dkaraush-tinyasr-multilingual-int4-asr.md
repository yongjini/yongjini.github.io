---
layout: post
title: "[오픈소스 추천] dkaraush/tinyasr — 36 MB INT4 모델로 73개 언어를 기기 안에서 받아쓰는 Rust 음성 인식 라이브러리 (한국어 CER 5.5 · WASM 4스레드 실측 · ★ 13,484 · Apache-2.0)"
description: "36 MB INT4 모델로 73개 언어를 기기 안에서 받아쓰는 Rust 음성 인식 라이브러리 tinyasr. 한국어 CER·벤치마크, WASM 데모 실측, 라이선스 변경 주의점까지 정리합니다."
date: 2026-12-31 21:18:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "음성인식", "TinyASR", "온디바이스AI", "Rust", "WebAssembly"]
image:
  path: /images/tinyasr-2026-12-31.png
  alt: "dkaraush/tinyasr 대표 이미지 — 크림색 배경의 파스텔 톤 아이소메트릭 일러스트. 가운데 둥근 원형 단상 위에 민트·라벤더색 마이크가 서 있고, 왼쪽에서 여러 색의 음성 파형 말풍선 타일들이 흐르는 무지개빛 음성 물결을 따라 마이크로 모입니다. 마이크에서 나온 물결은 오른쪽의 노트북·스마트폰·브라우저 창으로 이어지고, 그 옆에 작은 반도체 칩 위에 층층이 쌓인 모델 블록이 놓여 있습니다. 오른쪽 아래에는 작은 로봇이 별이 든 말풍선을 들고 있습니다(텍스트·로고 없음)"
permalink: /dkaraush-tinyasr-multilingual-int4-asr/
---

구글 번역이나 클라우드 STT API에 음성을 보내면 정확도는 좋지만, 회의 녹음·음성 메모·통화처럼 **기기 밖으로 보내고 싶지 않은 오디오**는 보내는 순간부터 고민이 생깁니다. 반대로 스마트폰에 기본으로 들어 있는 음성 인식은 편하지만, 그 OS·그 기기 안에서만 쓸 수 있고, 어떤 모델로 어떤 데이터를 학습했는지 들여다보기 어렵습니다.

[dkaraush/tinyasr](https://github.com/dkaraush/tinyasr)는 이 사이의 빈자리를 겨냥한 오픈소스입니다. 저장소 한 줄 설명은 **"Lightweight speech recognition library and collection of quantized INT4 models bringing competitive, multilingual ASR accuracy at a tiny download size (~30–38 MiB per model) for 75 languages to every device — mobile, desktop, and browser (WebAssembly)."** — 모델 하나에 **30~38 MiB**, INT4로 양자화한 Zipformer 계열 모델을 **Rust 라이브러리** 하나로 돌려 모바일·데스크톱·브라우저(WebAssembly) 어디서든 받아쓰는 **기기 내(on-device) 음성 인식 라이브러리**입니다.

공개된 지 얼마 안 된 프로젝트입니다. GitHub 저장소 생성은 **2026-11-09**, 첫 커밋은 **2026-11-10**인데 2026-12-31 조회 시점 별이 이미 **13,484개**입니다. 하루 평균 약 **259개**씩 별이 붙은 셈입니다. Hugging Face 조직 이름이 **TelegramMessenger**이고([TelegramMessenger/TinyASR](https://huggingface.co/TelegramMessenger/TinyASR)), 공식 Telegram Android 저장소(`TelegramMessenger/Telegram-Android`) 코드 검색에서 tinyasr를 참조하는 파일이 **23개**(`tinyasr_jni.c`·`tinylid_jni.c`·`Dictation/*.java`·`VoiceLive`·`LiveCaptions`·`StoryCaptions`·`TranscribeButton` 등) 잡힙니다. 벤치마크 페이지도 이 모델을 **"Telegram (tinyasr)"** 로 표기합니다. README도 실제 통합 예시로 Telegram-Android를 가리킵니다.

이 글에서는 GitHub API·저장소 문서·C 헤더·벤치마크 페이지를 조회하고, **공식 웹 데모에 한국어 음성 클립을 직접 넣어 받아쓰기까지 실행**해 본 결과를 대조합니다. 무엇을 할 수 있는지, 한국어는 실제로 어떻게 나오는지, 어떻게 붙여 쓰는지, 지금 무엇이 아슬아슬한지 정리합니다.

> **이미지 안내**: 맨 위 대표 이미지는 이 글을 위해 새로 만든 AI 개념 일러스트(1344×756, 텍스트·로고 없음)입니다. 본문의 웹 데모 스크린샷은 이 글 작성 중에 공식 데모를 직접 실행해 찍은 것입니다.

> **검증 범위 안내**: 2026-12-31 21:20~21:30 KST에 GitHub API로 저장소 메타데이터·커밋·이슈·PR·언어 비율·라이선스를 조회하고 README·`Cargo.toml`·`include/tinyasr.h`·`include/tinylid.h`·`src/lib.rs`·`src/zapformer.rs`·`web/index.html`·`web/sw.js`·`web/build.sh`를 확인했습니다. 실측은 이 작업 환경에 Rust 컴파일러(`cargo`)가 없어 **네이티브 빌드는 하지 못했고**, 대신 **공식 웹 데모(WebAssembly 빌드)에 16초짜리 한국어 음성 클립을 넣어 파일 받아쓰기와 자동 언어 감지를 실행**했습니다. C API 코드 예시는 헤더 주석과 `src/lib.rs` 문서 주석에서 옮긴 것으로, 이 글에서 컴파일해 실행하지는 않았습니다.

## 3줄 핵심 요약

- **30 MB대 모델 하나로 73개 언어를 기기 안에서**: ★ **13,484** · 포크 **1,415** · `open_issues_count` **98**(열린 이슈 **48** + 열린 PR **50**) · 라이선스 **Apache-2.0** · 릴리스·태그 **0개** · `main` 커밋 **94개** · 주 언어 표시는 **HTML 63.2% + Rust 35.7%**(HTML은 대부분 생성된 벤치마크 페이지) · 저장소에 **언어 팩 38개(`.tzf.gz`) 1,361 MB**가 직접 들어 있습니다. 한국어는 `models/ko.tzf.gz` **37.77 MB(36.0 MiB)** 입니다.
- **한국어 CER 5.5( FLEURS ) · 5.1(Common Voice 17) · 5.7(Zeroth-Korean)**: 벤치마크에서 MLKit·Apple Dictation보다 낮고, FLEURS에서는 Apple Speech(5.3)와 0.2%p 차이입니다. 공식 웹 데모에 16초 한국어 클립을 넣어 직접 돌려 보니 **문장부호까지 찍힌 한국어 받아쓰기**가 나왔고, **자동 언어 감지(tinylid)는 `ko 94%`** 로 맞혔습니다(이 작업 환경의 원격 Chrome, 4스레드, **실시간 대비 7.1~8.9배**).
- **강력하지만 아직 0.1.0, 번역 중인 프로젝트**: 정식 릴리스·태그가 없고 crates.io의 `0.1.0`(2026-12-16)은 **아직 GPL-3.0·구 API**입니다. 라이선스가 **2026-12-29에 GPL-3.0에서 Apache-2.0으로 바뀌었는데** 외부 기여분 재라이선싱 동의를 묻는 이슈([#143](https://github.com/dkaraush/tinyasr/issues/143))와 학습 데이터(YODAS) 출처·저작자 표시 질문([#126](https://github.com/dkaraush/tinyasr/issues/126))이 아직 답을 기다립니다. 열린 PR **50개**, 파일 모드 꼬리 유실([#107](https://github.com/dkaraush/tinyasr/issues/107))·빔 서치 단어 누락([#91](https://github.com/dkaraush/tinyasr/issues/91))·라이브 세션 메모리 증가([#127](https://github.com/dkaraush/tinyasr/issues/127)) 같은 보고도 열려 있습니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [dkaraush/tinyasr](https://github.com/dkaraush/tinyasr) · 기본 브랜치 `main` · **2026-11-09 20:36 KST** 생성 · 첫 커밋 **2026-11-10 21:11 KST** · 저장소 크기 **2,023,610 KB**(약 1.93 GiB) · GitHub 주제 **15개**(`speech-recognition`·`speech-to-text`·`rust`·`zipformer`·`model` 등) · Wiki·Discussions·Pages 사용 · 웹 데모 [dkaraush.github.io/tinyasr/web](https://dkaraush.github.io/tinyasr/web/) · 벤치마크 [benchmark.html](https://dkaraush.github.io/tinyasr/benchmark.html) · Hugging Face [TelegramMessenger/TinyASR](https://huggingface.co/TelegramMessenger/TinyASR) · 만든 사람 **Dmytro Karaush**(`dkaraush`, 우크라이나) |
| 별 · 포크 · 이슈 | ★ **13,484** · 포크 **1,415** · 구독자 **69** · `open_issues_count` **98** = **열린 이슈 48 + 열린 PR 50** · 닫힌 이슈 **37** · 병합된 PR **3**(닫힌 PR **14**) — 2026-12-31 21:20~21:27 KST GitHub API 조회 |
| 릴리스 · 커밋 | 릴리스 **0개** · 태그 **0개** · 브랜치 **1개**(`main`) · `main` 커밋 **94개**(2026년 11월 **39** · 12월 **55**) · 최신 커밋 **`c2e03f2`**(2026-12-29 23:22 KST, "Update README.md: Zipformer mention") · `pushed_at` 2026-12-29 23:22 KST |
| 기여자 | REST API 기여자 **4개 계정** — `dkaraush` **90** · `bigbruno` 2 · `morethanwords` 1 · `miletskiy` 1 |
| 언어 · 라이선스 | **HTML 63.2%**(1,297,918 B) · **Rust 35.7%**(733,271 B) · C 1.0%(19,649 B) · Shell 0.1%(2,084 B) · JavaScript 0.05%(927 B), 합계 약 2.05 MB · **Apache-2.0**(`LICENSE`, 2026-12-29 커밋 `ded454f`에서 GPL-3.0 → Apache-2.0) |
| 실행 형태 | Rust 라이브러리(crate `tinyasr` 0.1.0, edition 2024, 의존성 **0개**, `rlib`+`staticlib`) · C API(`include/tinyasr.h`·`include/tinylid.h`, API 버전 10) · WebAssembly 빌드 4종(SIMD128 / Relaxed SIMD × 단일 스레드 / 멀티스레드) · crates.io `tinyasr` 0.1.0(2026-12-16) · Hugging Face 체크포인트·학습 스크립트 |
| 모델 | `models/`에 언어 팩 **38개**(`.tzf.gz`, 합계 **1,361.0 MB**) + `silero_vad.onnx.gz` 1.94 MB + `tinylid.bin.gz` 3.88 MB + `tinypar.tpar.gz` 0.71 MB · 한국어 `ko.tzf.gz` **37.77 MB(36.0 MiB)** · 가장 작은 팩 28.7 MiB(Khmer·en-fa)~가장 큰 팩 37.9 MiB(광둥어) |
| Cargo.toml | `name = "tinyasr"`, `version = "0.1.0"`, `license = "Apache-2.0"`, `edition = "2024"`, `[dependencies]` 비어 있음, features `default = ["std"]` · `std` · `c-api` |
| 공식 문서 | [README](https://github.com/dkaraush/tinyasr/blob/main/README.md) · [include/tinyasr.h](https://github.com/dkaraush/tinyasr/blob/main/include/tinyasr.h) · [include/tinylid.h](https://github.com/dkaraush/tinyasr/blob/main/include/tinylid.h) · [Hugging Face 모델 카드](https://huggingface.co/TelegramMessenger/TinyASR) · [웹 데모](https://dkaraush.github.io/tinyasr/web/) · [전체 벤치마크](https://dkaraush.github.io/tinyasr/benchmark.html) |

> **숫자 이야기**: `open_issues_count` **98**은 열린 이슈 98개가 아니라 **열린 이슈 48 + 열린 PR 50**의 합입니다(GitHub은 PR도 이슈로 셉니다). 포크/별 비율은 **10.5%**(1,415 / 13,484)입니다.
>
> **공개 52일째, 하루 평균 별 259개꼴**: 2026-11-09 생성 이후 2026-12-31까지 52일, 별 13,484개입니다. 커밋은 94개뿐인데 PR이 **64개**(열림 50, 닫힘 14, 병합 3) 올라와 있습니다 — 별이 붙는 속도보다 **외부 기여가 몰리는 속도**가 더 빠른 상태입니다.
>
> **주 언어가 HTML로 보이는 이유**: GitHub 언어 비율의 HTML 1,297,918 B는 애플리케이션 코드가 아니라 **`benchmark.html`(1,242,894 B) + `web/index.html`(55,024 B)** 의 합입니다. 실제 엔진은 Rust(733,271 B, 35.7%)이고, C 19,649 B는 C 소스가 아니라 **헤더 두 개**(`include/tinyasr.h` 12,693 B + `include/tinylid.h` 6,956 B)입니다. Shell 2,084 B는 `web/build.sh`, JavaScript 927 B는 `web/sw.js`입니다.
>
> **저장소가 1.93 GiB인 이유는 모델 파일**: `models/` 아래 `.tzf.gz` 38개가 **1,361 MB**를 차지합니다. 모델을 Git 저장소에 직접 넣어 두어 `git clone`이 무겁습니다. Hugging Face 모델 카드도 **필요한 팩만 따로 받는 방법**을 안내합니다 — `hf download TelegramMessenger/TinyASR models/ko.tzf.gz --local-dir .`
>
> **릴리스·태그 0개**: GitHub Releases와 태그가 없고, 최신 `main`이 곧 최신 버전입니다. crates.io에는 **2026-12-16에 `0.1.0`이 한 번** 올라가 누적 다운로드 **4,632회**를 기록했는데, 이슈 [#106](https://github.com/dkaraush/tinyasr/issues/106)에 따르면 그 버전은 **아직 GPL-3.0 라이선스에 구 API**입니다.
>
> **Hugging Face에는 체크포인트와 학습 스크립트까지**: HF 저장소(2026-12-17 생성, 좋아요 **3,472**)에는 런타임 모델뿐 아니라 **float32 체크포인트 40개**(원본 30 + 역양자화 10, `.safetensors`)와 `train/` 레시피(데이터 준비·토크나이저·학습·미세조정·QAT·`.tzf.gz` 내보내기)가 공개돼 있다고 모델 카드가 설명합니다. GitHub 저장소에는 `models/`만 들어 있습니다.

## 프로젝트 소개 — 무엇을 하는 라이브러리인가

tinyasr는 "앱"이 아니라 **라이브러리**입니다. README의 기능 목록과 소스 주석을 합치면 구성은 이렇습니다.

- **Rust 코어에 의존성 0개**: `Cargo.toml`의 `[dependencies]`가 비어 있습니다. `std` 없이(`no_std`)도 빌드되도록 되어 있어 모바일·임베디드에 얹기 좋은 구조이고, `cargo build --release --features c-api`를 실행하면 정적 라이브러리 `target/release/libtinyasr.a`와 헤더 `include/tinyasr.h`·`include/tinylid.h`가 나옵니다.
- **INT4 양자화 Zipformer 모델(TZF7 파일)**: 모델 파일(`.tzf`) 하나에 인식기와 발화 끝(end-of-turn) 헤드가 들어 있고, 호스트가 gzip을 풀어 바이트로 넘깁니다. C 헤더에는 새 모델 계열 **Zapformer**(`zapformer_v10`, causal 인코더)가 Zipformer2와 TZF 가중치 형식·SIMD 커널·Fbank 프런트엔드·TDT+LSTM 디코더/조이너를 공유한다고 적혀 있습니다. 2026-12-29 커밋 `c2e03f2`로 README 표현이 "Zipformer"로 정리됐습니다.
- **두 가지 인식 모드**: `Session`(마이크 라이브 — 스트리밍 1차 패스 + 멈출 때마다 전체 문맥으로 다시 디코드)와 `Transcription`(녹음 파일 전체 — 전체 문맥 패스만, 문장 크기 조각으로 잘라 순서대로 출력). 라이브 세션은 **Silero VAD**로 말소리/무음을 가르고, 모델의 **발화 끝 헤드**가 "말이 끝났는지"를 판단해 문장을 확정합니다.
- **한 번에 한 언어**: `tinyasr_session_new`/`tinyasr_file_new`는 정확히 하나의 언어 코드만 받습니다. NULL·빈 문자열·`"en,ru"` 같은 목록은 오류입니다. 언어를 모르면 **tinylid**(말소리 언어 식별, 78개 언어, 4비트 Whisper-tiny 인코더, 약 4 MiB)로 먼저 한 번 고릅니다. tinylid는 **Silero VAD가 찾은 말소리만** 듣습니다(음악·소음·무음은 제외).
- **출력물이 바로 쓸 수 있는 형태**: 문장부호, 대소문자, 단어별 타임스탬프(`{"type":"commit","words":[{"text":"Hello,","start":0.52,"end":0.9},...]}`), 발화 끝 확률(`{"type":"eou","at":3.1,"p":0.93}`), 300자 넘는 긴 글의 자동 문단 나눔(700 KB `tinypar` 모델), 채팅 제목·설명·캡션으로 문맥을 보정하는 **컨텍스트 바이어싱** API(`tinyasr_session_set_context`).
- **SIMD와 스레드**: ARM `i8mm`·`dotprod`·NEON, x86_64 AVX-512 VNNI·AVX-VNNI·AVX2·AVX, WebAssembly SIMD128·Relaxed SIMD 커널을 갖추고 있고, `tinyasr_set_threads` 또는 호스트의 병렬 루프(`tinyasr_set_parallel_for`)로 멀티스레드 디코드를 합니다. 헤더 주석에 따르면 Snapdragon 8 Elite 2스레드에서 약 1.5배, Apple M5 Pro 4스레드에서 파일 기준 약 2배·스트리밍 약 1.7배이고, 스레드 수와 무관하게 **비트 단위로 같은 결과**가 나온다고 합니다.

### 모델 팩 38개, 언어 73개(문자 변형 포함 81행)

README 표는 언어·문자 변형별로 **81행**이고, 괄호 안 변형을 합치면 **기본 언어 73개**(중국어 간체/번체, 일본어 3표기, 우즈베키스탄어 3표기, 세르비아어 2문자, 쿠르드어 2방언, 노르웨이어 2표기)입니다. 저장소 설명은 "75 languages", 벤치마크 페이지는 "73 languages and 209 benchmarks"라고 적어 **세 표기가 조금씩 다릅니다**. 언어 팩 파일은 **38개**이고, 여러 언어가 한 팩에 묶인 경우가 많습니다.

| 팩 | 들어 있는 언어 | 크기(`.gz`) |
| :--- | :--- | ---: |
| `ko.tzf.gz` | 한국어(Hangul + 인라인 영어 기술/브랜드 + ITN) | 37.77 MB(36.0 MiB) |
| `en-ru-uk.tzf.gz` | 영어, 러시아어, 우크라이나어 | 33.40 MB |
| `zh.tzf.gz` | 중국어 간체·번체 | 37.25 MB |
| `ja.tzf.gz` | 일본어(한자+가나, 히라가나, 가타카나) | 38.76 MB |
| `en-es-it-pt.tzf.gz` | 스페인어, 이탈리아어, 포르투갈어 | 32.20 MB |
| `fr-de.tzf.gz` | 프랑스어, 독일어 | 32.27 MB |
| `ar.tzf.gz` | 아랍어 표준 + 방언 11종 | 31.29 MB |
| `hi-mr-ur.tzf.gz` | 힌디어, 마라티어, 우르두어 | 31.85 MB |
| `nl-sv-no-da-is-af.tzf.gz` | 네덜란드어, 스웨덴어, 노르웨이어, 덴마크어, 아이슬란드어, 아프리칸스어 | 38.28 MB |
| `bg-sr-hr-bs-sl-mk.tzf.gz` | 불가리아어, 세르비아어, 크로아티아어, 보스니아어, 슬로베니아어, 마케도니아어 | 36.79 MB |
| `ta-te-kn-ml.tzf.gz` | 타밀어, 텔루구어, 칸나다어, 말라얄람어 | 38.75 MB |
| `gu-bn-pa-si-or-as.tzf.gz` | 구자라트어, 벵골어, 펀자브어, 신할라어, 오디아어, 아삼어 | 38.29 MB |

- 나머지 26개 팩은 단일 언어 또는 2~3개 묶음입니다: 우즈베키스탄어(`uz`), 페르시아어, 크메르어, 벵골어, 영어+페르시아어(`en-fa`), 인도네시아어+말레이어, 튀르키예어+아제르바이잔어, 폴란드어+체코어+슬로바키아어, 베트남어, 히브리어, 카자흐어+키르기스어, 태국어+라오어, 버마어, 헝가리어+핀란드어+에스토니아어, 루마니아어+알바니아어, 그리스어, 조지아어+아르메니아어, 리투아니아어+라트비아어, 쿠르드어, 타타르어+바슈키르어, 몽골어, 타지크어, 투르크멘어, 암하라어, 벨라루스어, 광둥어(`yue`). 공식 웹 데모는 이 가운데 **37개 팩**을 고를 수 있고 `en-fa.tzf`는 목록에 없습니다.
- 웹 데모의 한국어 항목 주석은 **"Korean (TZF7, tinyasr 9: Zapformer c6 NO LSTM, Hangul + inline English tech/brands + ITN)"** 입니다 — 한글 중심에 영어 기술 용어·브랜드가 섞인 발화와 숫자 변환(ITN)을 염두에 둔 모델이라는 설명입니다.

## 주요 기능 지도 — 무엇을 해 주나

| 영역 | 기능 | 한 줄 설명 |
| :--- | :--- | :--- |
| 라이브 인식 | `tinyasr_session_*` | 스트리밍 1차 패스로 말하는 동안 열린 문장을 갱신하고, 멈출 때 전체 문맥으로 다시 디코드. Silero VAD와 발화 끝 헤드로 문장을 확정. 이벤트는 `commit`·`partial`·`replace`·`eou` JSON 배열 |
| 파일 인식 | `tinyasr_file_*` | 녹음 파일 전체를 전체 문맥 패스로 문장 조각씩 디코드. 오디오 RAM 약 2~3 MiB로 일정(긴 녹음도 가능), `tinyasr_file_next`로 조각을 하나씩 소비 |
| 언어 식별 | `tinylid_*` | 78개 언어, Whisper-tiny 4비트 인코더, 약 4 MiB. `tinylid_set_vad`로 VAD가 찾은 말소리만 듣고, `tinylid_detect`로 한 번에 언어 선택 |
| 문단 나눔 | `tinypar`(약 700 KB) | 300자 넘는 긴 글을 문단·줄바꿈으로 나눔. `tinyasr_set_para`로 켜면 `replace` 이벤트로 전체를 다시 내려줌 |
| 문맥 보정 | `*_set_context(title, description, caption, score)` | 채팅 제목·설명·미디어 캡션 같은 원문 텍스트로 인명·제품명 같은 단어에 가중치. 기본 점수 1.5 |
| 전처리 | Silero VAD(ONNX v5/v6), Fbank 프런트엔드 | VAD·Fbank·디코더·조이너가 라이브러리 안에 들어 있어 **의존성 0개** |
| 플랫폼 | Rust · C API · WebAssembly | ARM(i8mm·dotprod·NEON), x86_64(AVX-512 VNNI·AVX-VNNI·AVX2·AVX), WASM(SIMD128·Relaxed SIMD, 공유 메모리+Web Workers 스레드) |
| 빌드 | `cargo build --release --features c-api` | 결과물 `libtinyasr.a` + 헤더 2개. `std` 없이(`no_std`) 빌드 가능. 패닉은 `abort`, LTO thin |
| 실사용 사례 | Telegram Android | `TelegramMessenger/Telegram-Android`에 `tinyasr_jni.c`·`tinylid_jni.c`와 **Dictation**(받아쓰기)·**VoiceLive**·**LiveCaptions**·**StoryCaptions**·**TranscribeButton** 관련 파일이 있음 |
| 생태계(커뮤니티) | .NET·Python·ComfyUI·데스크톱 | 열린 이슈·PR로 `.NET` 바인딩 2종(NuGet `TinyAsrSharp`, `TinyAsr.NET`), Python 패키지+자체 호스팅 API/MCP 서버, ComfyUI 자막 노드, macOS/Linux 푸시투토크 데스크톱, Android 데모 앱, iOS SwiftUI 예제 PR이 올라와 있음 |

## 한국어는 얼마나 되나 — 벤치마크

README의 표와 벤치마크 페이지에서 한국어 부분만 옮기면 이렇습니다. 한국어는 **문자 오류율(CER, %)** 기준이고, 낮을수록 좋습니다.

| 데이터셋 | **tinyasr**(36.0 MiB) | MLKit | Apple Speech | Apple Dictation |
| :--- | ---: | ---: | ---: | ---: |
| FLEURS | 5.5 | 8.2 | **5.3** | 8.5 |
| Common Voice 17 | **5.1** | 11.9 | 6.4 | 15.9 |
| Zeroth-Korean | **5.7** | 8.5 | 6.1 | 10.3 |

- **FLEURS**에서는 Apple Speech(5.3)가 tinyasr(5.5)보다 0.2%p 낮고, **Common Voice 17**에서는 tinyasr(5.1)이 Apple Speech(6.4)보다 1.3%p 낮습니다. MLKit·Apple Dictation보다는 세 데이터셋 모두에서 낮습니다. 벤치마크 페이지의 Zeroth-Korean은 tinyasr 5.68 · MLKit 8.52 · Apple Speech 6.09 · Apple Dictation 10.31입니다.
- 영어처럼 경쟁이 치열한 언어와 비교하면: 영어는 FLEURS에서 tinyasr 7.8 vs Apple Speech 7.4, Common Voice 17에서 13.5 vs 11.7로 **Apple Speech가 앞섭니다**. 한국어는 그보다 더 대등하게 붙는 편입니다.
- 전체 평균은 벤치마크 페이지 기준으로 이렇습니다(낮을수록 좋음, **모델마다 측정한 벤치마크 수가 달라 평균을 곧이곧대로 비교하면 안 됩니다**).

| 모델 | 파라미터 | 다운로드 | 평균 오류율(벤치마크 수) | 속도(Fold7 / macOS / RTX PRO 6000) |
| :--- | ---: | ---: | ---: | :---: |
| **Telegram (tinyasr)** | ~60M | **~34 MB** | **12.3**(209개) | 38.7× / 120× / 1,317× |
| Google MLKit Basic | ? | ~50 MB | 16.6(80개) | 12.5× / — / — |
| Apple Dictation | ? | ~540 MB | 17.4(114개) | — / 34.4× / — |
| Apple Speech | ? | ~182 MB | 29.6(70개) | — / 65.7× / — |
| Whisper Large v3 | 1.55B | 3.1 GB | 33.8(197개) | — / 18.9× / 260× |
| Whisper Tiny | 39M | 78 MB | 100.4(197개) | — / 124× / 2,072× |

- 벤치마크 페이지 머리말은 **"73개 언어·209개 벤치마크(벤치마크당 최대 400클립), 온디바이스·오픈 가중치·클라우드 ASR 모델과 비교, 전체 문맥 beam=4"** 라고 밝힙니다.
- **속도 수치가 문서마다 다릅니다(팩트체크 메모)**: GitHub README는 **Galaxy Z Fold7 ~48×, Apple Silicon M5 Pro 4스레드 ~155×, 단일 스레드 WebAssembly ~65×(Chrome 4스레드 ~90×+)**, RAM 약 **120 MiB**라고 적습니다. Hugging Face 모델 카드는 **~39× / ~120× / ~60×, RAM ~100 MiB**이고, 벤치마크 페이지 표는 **Fold7 38.7× / macOS 120× / RTX PRO 6000 1,317×** 입니다. README 쪽이 가장 최근에 고쳐진 값으로 보이지만(마지막 커밋이 README 수정), 어느 쪽도 이 글에서 재현하지 않았습니다.

## 직접 실측 — 공식 웹 데모에서 한국어 받아쓰기

Rust 컴파일러가 없는 환경이라 네이티브 빌드는 못 했지만, **공식 웹 데모(https://dkaraush.github.io/tinyasr/web/)** 는 브라우저에서 바로 돌아가므로 한국어 성능을 직접 확인했습니다.

**실험 방법**

1. 한국어 문장을 음성 합성으로 만든 **16.0초 클립**(24 kHz → ffmpeg로 16 kHz 모노 PCM WAV 변환). 원문은 **"안녕하세요. 오늘은 이십이월 삼십일일 금요일이고, 지금은 작은 음성 인식 모델을 테스트하고 있습니다. 인터넷 연결 없이 기기 안에서 바로 한국어를 받아쓰는지 확인해 보겠습니다. 깃허브에서 내려받은 모델은 약 삼십육 메가바이트입니다."**
2. 공식 웹 데모를 열고 모델 목록에서 **Korean**을 고른 뒤, "Transcribe a file…"에 WAV를 넣었습니다. 페이지는 "Speech recognition running in this page (WebAssembly): no audio leaves the device."라고 안내하고, 상태 줄에 **Ready (4 threads)** 가 떴습니다. 스레드를 쓰기 위해 `web/sw.js` 서비스 워커가 COOP/COEP 헤더를 붙여 `SharedArrayBuffer`를 가능하게 해 주는 구조입니다.
3. 이어서 언어 목록을 **Auto-detect language**로 바꿔 같은 파일을 한 번 더 넣었습니다(모델은 캐시된 상태).

![tinyasr 공식 웹 데모에서 16초 한국어 클립을 받아쓴 화면 — 상단에 Auto-detect language 선택과 'Done (Korean): 8.9× faster than real time on this device', tinylid 결과 'ko 94% · en 1% · pt 0% · km 0% · ru 0%'가 보이고, 아래 상자에 '안녕하세요. 오늘은 22월 31일 금요일이고 지금은 작은 음성 인식 모델을 테스트하고 있습니다. 인터넷 연결 없이 기기 안에서 바로 한국어를 받아쓰는지 확인해 보겠습니다. GitHub보에서 내려받은 모델은 약 36MIT입니다.'가 표시됨](/images/tinyasr-web-demo-2026-12-31.png)

**결과**

| 항목 | 결과 |
| :--- | :--- |
| 받아쓰기(한국어 선택) | **"안녕하세요. 오늘은 22월 31일 금요일이고 지금은 작은 음성 인식 모델을 테스트하고 있습니다. 인터넷 연결 없이 기기 안에서 바로 한국어를 받아쓰는지 확인해 보겠습니다. GitHub보에서 내려받은 모델은 약 36MIT입니다."** — 문장부호와 띄어쓰기까지 나옴 |
| 속도(첫 실행, 한국어 선택) | **실시간 대비 7.1배** |
| 속도(두 번째, 자동 감지) | **실시간 대비 8.9배** |
| 자동 언어 감지(tinylid) | **"tinylid, 16.0 s of speech: ko 94% · en 1% · pt 0% · km 0% · ru 0%"** → 한국어 모델 자동 선택 |
| 모델 다운로드 | 페이지 표시 "The speech model downloads when you first use it (about 31 MB)" 이후 선택한 한국어 팩(36.0 MiB)을 내려받아 캐시 |

**원문과 대조해 보면**

- **맞은 것**: 문장 구조·조사·띄어쓰기·마침표가 거의 그대로 나왔습니다. "인터넷 연결 없이 기기 안에서 바로 한국어를 받아쓰는지 확인해 보겠습니다."까지 정확합니다.
- **숫자·단위(ITN)에서 흠**: "이십이월 삼십일일"이 **"22월 31일"** 로, "삼십육 메가바이트"가 **"36MIT"** 로 바뀌었습니다. 숫자 변환을 켜 두어 숫자는 맞혔지만 **"메가바이트"를 영어 약어 "MIT"로** 잘못 바꿨습니다.
- **인라인 영어 브랜드**: "깃허브에서"가 **"GitHub보에서"** 로 나왔습니다. 한글 안에 영어 브랜드를 섞어 쓰는 모델 특성이 그대로 드러난 사례로, 영어 표기는 맞혔지만 조사 결합에서 틀렸습니다.
- **속도**: 이 작업 환경의 원격 Chrome(Windows, 4스레드)에서 **7.1~8.9배**가 나왔습니다. README가 적은 Apple M5 Pro 기준(65~155배)과는 기기·CPU가 달라 직접 비교할 수 없습니다. 16초 클립이 2초 안팎에 끝났다는 뜻이고, 짧은 클립이라 모델 적재·스레드 준비 시간의 영향도 섞여 있습니다.
- **이 실측으로 확인하지 못한 것**: 마이크 라이브 스트리밍(세션 모드), 문맥 보정, 화자 구분, 네이티브 C API 실행, 실제 시끄러운 환경의 정확도. 위 결과는 **깨끗한 합성 음성 1개 클립**에 대한 것입니다.

## 어떻게 쓰는지 (빌드부터 C API·Rust·WASM까지)

> 아래 명령과 코드는 README와 `include/tinyasr.h`·`include/tinylid.h`·`src/lib.rs` 주석을 바탕으로 정리했습니다. 이 환경에 `cargo`가 없어 **네이티브 빌드와 C API 실행은 하지 못했고**, 웹 데모 부분만 실측했습니다.

### 1) 저장소와 모델 받기

```bash
# 전체 저장소 (모델 1.3 GB 포함, 무겁습니다)
git clone https://github.com/dkaraush/tinyasr.git
cd tinyasr

# 또는 Hugging Face에서 필요한 팩만
hf download TelegramMessenger/TinyASR models/ko.tzf.gz --local-dir .
gunzip -k models/ko.tzf.gz            # .tzf.gz -> .tzf (호스트가 풀어서 넘김)
```

모델 파일은 압축된 상태로 저장소에 들어 있고, 라이브러리는 **압축을 풀지 않은 바이트**를 받습니다(호스트가 풉니다). VAD용 `models/silero_vad.onnx.gz`도 함께 필요하고, 문단 나눔을 쓰려면 `models/tinypar.tpar.gz`를 추가합니다.

### 2) 네이티브 빌드 (문서 기준)

```bash
cargo build --release --features c-api
# 결과물: target/release/libtinyasr.a
# 헤더:   include/tinyasr.h, include/tinylid.h
```

`std` 없이(`no_std`)도 빌드됩니다. `Cargo.toml`에 외부 크레이트가 없어 오프라인 빌드에 유리합니다.

### 3) C API — 파일 받아쓰기 최소 흐름 (헤더 주석 기반, 미실행)

```c
#include "tinyasr.h"
#include "tinylid.h"

/* 1) 모델과 VAD, 문단 모델 로드 (오류는 err에 이유가 담깁니다) */
char err[512];
tinyasr_models *m = tinyasr_load_file("ko.tzf", "silero_vad.onnx", err, sizeof err);
tinyasr_set_para_file(m, "tinypar.tpar", err, sizeof err);
tinyasr_set_threads(m, 4);                 /* 선택: 라이브러리 자체 스레드 풀 */

/* 2) 언어 고르기: 정확히 하나. 모르면 tinylid로 먼저 감지 */
const char *lang = "ko";                   /* 또는 tinylid_detect(...) 결과 */

/* 3) 파일 모드: 16 kHz 모노 float [-1,1] 오디오를 조각내어 넣고 조각 결과를 꺼냄 */
tinyasr_file *f = tinyasr_file_new(m, lang, 4 /* beam */, err, sizeof err);
tinyasr_file_push(f, pcm, n);              /* 원하는 만큼 반복 */
tinyasr_file_finish(f);
const char *json;
while ((json = tinyasr_file_next(f)) != NULL) {
    puts(json);                            /* [{"text":"...","start":0.52,"end":1.9}, ...] */
}
tinyasr_file_free(f);
```

- **라이브(마이크)** 는 `tinyasr_session_new(m, lang, clock, beam, low_cpu, err, sizeof err)` 뒤 `tinyasr_session_push`/`tinyasr_session_finish`를 부르고, 돌려받는 JSON 배열의 이벤트(`commit`·`partial`·`replace`·`eou`)를 처리합니다. `clock`은 단조 증가 초를 돌려주는 함수 포인터입니다.
- **언어 자동 선택**은 헤더 첫 주석의 예시처럼 합니다: `tinylid_detect(lid, pcm, n, "ko,en,ja", lang, sizeof lang, &p)` — 후보 목록 안에서 고르고, 말소리가 없으면 1이 아닌 값을 돌려줍니다. 실패하면 기본 언어로 떨어뜨리는 코드를 헤더가 직접 보여 줍니다.
- **스레드**: `tinyasr_set_threads(m, n)`(내부 스레드 n-1개) 또는 `tinyasr_set_parallel_for(m, parallel_for, user, n)`(호스트 풀 사용; GCD의 `dispatch_apply_f`가 시그니처와 같음). Android는 큰 코어에 스레드를 고정(`sched_setaffinity`)한 뒤 그 수만큼 스레드를 주라고 헤더가 예제 코드와 함께 안내합니다.
- 모든 함수는 NULL 객체를 받으면 아무것도 하지 않고 NULL/0/-1을 돌려주며, 모델 파일은 로드할 때 검사해 **손상되었거나 버전이 다른 파일이면 충돌 없이 NULL과 이유**를 돌려줍니다(헤더 주석).

### 4) Rust에서 (lib.rs 문서 주석 예시, 미실행)

```rust
let (asr, vad) = (std::fs::read("ko.tzf").unwrap(), std::fs::read("silero_vad.onnx").unwrap());
let models = tinyasr::Models::load(tinyasr::Files { asr: &asr, vad: &vad }).unwrap();
let mic: Vec<f32> = /* 16 kHz 모노 f32 */;

// 언어를 모르면 tinylid로 모델이 가진 언어 중에서 고름
let mut lid = tinyasr::lid::Model::from_bytes(&std::fs::read("tinylid.bin").unwrap()).unwrap();
lid.set_vad(&vad).unwrap();
let lang = lid.detect(&mic, &models.langs()).map_or("ko".to_string(), |(l, _p)| l);

let mut s = tinyasr::Session::new(&models, &lang, Default::default()).unwrap();
for e in s.push(&mic).into_iter().chain(s.finish()) {
    if let tinyasr::Event::Commit(words) = e { println!("{words:?}") }
}
```

### 5) WebAssembly와 웹 데모

- `web/build.sh`가 **4가지 wasm**을 만듭니다: SIMD128 단일 스레드(`tinyasr.wasm`), Relaxed SIMD 단일(`tinyasr-relaxed.wasm`), 그리고 atomics+공유 메모리 멀티스레드 2종(`tinyasr-mt.wasm`·`tinyasr-mt-relaxed.wasm`, nightly Rust + `-Z build-std`). 크기는 각각 약 0.88~0.94 MB입니다.
- 스레드 빌드는 `SharedArrayBuffer`가 필요해서 정적 호스팅(GitHub Pages)에서는 COOP/COEP 헤더를 직접 줄 수 없습니다. 그래서 `web/sw.js` 서비스 워커가 모든 응답에 `Cross-Origin-Opener-Policy: same-origin`·`Cross-Origin-Embedder-Policy: require-corp`를 붙여 **브라우저에서 4스레드가 돌게** 합니다(이 글 실측에서도 Ready (4 threads)).
- 자체 앱에 wasm을 넣는다면 `web/wasm/src/lib.rs`가 보여 주는 C API 재수출 + `tinyasr_alloc`/`tinyasr_dealloc` 버퍼 패턴, 그리고 `env.now`(성능 시계)·`env.parallel_for`(호스트 병렬 루프) 두 임포트를 그대로 따라 하면 됩니다.
- 데모 페이지에서 직접 해 보려면: 페이지를 열고 → 언어 목록에서 모델을 고르거나 Auto-detect를 두고 → "Transcribe a file…"로 오디오·비디오 파일을 넣으면 됩니다. 오디오는 서버로 보내지 않습니다.

### 6) crates.io를 쓰면 안 되는 이유 (지금 시점)

crates.io의 `tinyasr 0.1.0`은 **2026-12-16**에 올라간 한 버전이고, 이슈 [#106](https://github.com/dkaraush/tinyasr/issues/106)에 따르면 **아직 GPL-3.0에 구 API**입니다. 12-23 `39021c5`에서 언어 인자를 하나만 받도록 API가 바뀌었고(버전 10) 라이선스도 12-29에 Apache-2.0으로 바뀌었으니, **crates.io 버전을 쓰지 말고 Git의 `main`을 고정 커밋으로 받아 쓰거나 새 릴리스를 기다리는 편**이 맞습니다. 같은 이슈는 릴리스 바이너리에 AVX-512 명령이 남아 정적 검사를 통과하지 못한다며 CPU 기능을 끄는 Cargo 기능 플래그도 요청하고 있습니다.

## 기존 글과 비교 — 온디바이스 음성 인식 선택지

이 블로그에서 다룬 "로컬에서 처리한다" 계열 글과 나란히 두면 tinyasr의 자리가 분명해집니다.

| 항목 | **dkaraush/tinyasr** (이 글, 46편) | [fastrepl/anarlog](/fastrepl-anarlog-local-ai-notepad/) (38편) | [cloudflare/kitesurf](/cloudflare-kitesurf-workers-browser-engine/) (41편) | Apple Speech / Google MLKit |
| :--- | :--- | :--- | :--- | :--- |
| 무엇인가 | 기기 내 ASR **라이브러리**(Rust+C+WASM) | 로컬 퍼스트 **AI 회의 노트패드** | Workers에서 도는 **브라우저 엔진** | OS에 내장된 음성 인식 |
| 언어·라이선스 | Rust·Apache-2.0(모델 포함) | Rust/GPUI·MIT+상용 혼합 | TypeScript/Rust·Apache-2.0 | OS 전용(클로즈드) |
| 모델 크기 | 30~38 MiB / 팩 | whisper.cpp `.bin` 등 사용자 선택 | — | ~50 MB / ~182 MB |
| 한국어 | CER 5.5(FLEURS)·5.1(CV17) | 전사 백엔드(Apple Speech·Whisper 등) | 해당 없음 | Apple 5.3·6.4 / MLKit 8.2·11.9 |
| 인터넷 없이 | 예(오디오가 기기 밖으로 안 나감) | 예(온디바이스 모드) | Workers(클라우드) | 예 |
| 속도 | Fold7 38.7×·macOS 120× (벤치마크 페이지) | 전사 백엔드에 따름 | — | MLKit Fold7 12.5× 등 |
| 특히 맞는 경우 | 앱·기기·브라우저에 **음성 인식 부품**을 넣을 때 | 회의를 기록·요약할 때 | 서버에서 브라우저가 필요할 때 | 이미 그 OS만 쓸 때 |

> 표의 anarlog·kitesurf 수치는 각 글을 쓸 때 조회한 스냅샷이고, Apple·MLKit·tinyasr 수치는 tinyasr 벤치마크 페이지 기준입니다. 벤치마크 수가 모델마다 다르므로 평균끼리 직접 비교하지 말고 한국어처럼 같은 데이터셋 행끼리 보세요.

**한 줄 고르기**

- "**내 앱·기기·브라우저에서 인터넷 없이** 한국어·다국어 받아쓰기를 붙이고 싶다" → **tinyasr**.
- "회의 녹음을 **노트·요약까지** 로컬에서 끝내고 싶다" → [anarlog](/fastrepl-anarlog-local-ai-notepad/).
- "**서버(Workers)에서** 브라우저를 돌려야 한다" → [kitesurf](/cloudflare-kitesurf-workers-browser-engine/).
- "이미 iPhone·Android 앱 안에서 **OS 기본 인식**으로 충분하고, 모델을 직접 들고 다닐 필요가 없다" → Apple Speech·MLKit. 대신 OS·기기·버전에 묶이고, 오디오 처리 조건을 직접 통제하기 어렵습니다.

### 다른 글과 이어 읽기 — 음성 입력이 붙는 자리

- **로컬 전사 앱(#38)**: [fastrepl/anarlog](/fastrepl-anarlog-local-ai-notepad/)는 온디바이스 전사 모델로 Apple Speech·Soniqo Parakeet·Whisper `.bin`을 고를 수 있습니다. tinyasr는 그 "전사 엔진 자리"에 들어갈 수 있는 부품입니다(현재 공식 어댑터는 없고, 커뮤니티가 Python API PR [#145](https://github.com/dkaraush/tinyasr/pull/145)를 올려 둔 상태).
- **브라우저에서 도는 엔진(#41)**: [cloudflare/kitesurf](/cloudflare-kitesurf-workers-browser-engine/)가 서버에서 브라우저를 돌리는 쪽이라면, tinyasr는 **브라우저 안에서 WASM 4스레드**로 디코드를 돌립니다. 정적 호스팅에서 스레드를 살리는 서비스 워커 트릭(`web/sw.js`)은 웹 WASM 프로젝트에 그대로 참고할 만합니다.
- **개인 에이전트의 귀(#45)**: [HKUDS/nanobot](/hkuds-nanobot-lightweight-personal-agent/)은 메신저에 붙는 개인 에이전트이고, 기본 음성 전사는 외부 서비스(Groq)를 씁니다. 대신 tinyasr를 로컬에 붙이면 "음성 메모 → 텍스트 → 에이전트" 경로를 기기 안에서 닫을 수 있습니다.
- **셀프호스팅 위키·RAG**: [Synthadoc](/synthadoc-self-hosted-llm-wiki/)·[AnythingLLM](/anything-llm-local-ai-rag-agent/)·[RAGFlow](/infiniflow-ragflow-agent-native-database/)가 문서를 다루는 쪽이라면, tinyasr는 그 앞단에서 **회의·음성 메모를 텍스트로 바꾸는 입구**입니다.

## 어디에 쓰면 좋을까? (주요 활용처)

- **모바일 앱의 오프라인 받아쓰기·음성 메모**: 36 MiB 모델 하나와 정적 라이브러리 하나로 안드로이드·iOS 앱 안에 넣습니다. 실제로 Telegram Android가 Dictation·VoiceLive·LiveCaptions·StoryCaptions에 붙여 쓰고 있습니다.
- **PC 데스크톱의 푸시투토크·회의 자막**: 라이브 세션의 `partial` 이벤트로 말하는 동안 문장이 갱신되고, 멈추면 전체 문맥으로 다시 디코드됩니다. 발화 끝 헤드(`eou`)로 문장 확정을 자동화할 수 있습니다.
- **브라우저 도구의 기기 내 받아쓰기**: WASM 빌드(0.9 MB)와 모델 팩을 정적 호스팅하면 오디오가 서버로 가지 않는 받아쓰기 페이지를 만들 수 있습니다. 서비스 워커로 COOP/COEP를 붙이면 4스레드까지 씁니다.
- **회의·통화 녹음의 로컬 일괄 전사**: 파일 모드(`tinyasr_file_*`)는 오디오 RAM 2~3 MiB로 일정해 긴 녹음도 처리합니다. `tinypar`로 문단을 나누고 단어 타임스탬프로 자막을 만듭니다.
- **다국어 서비스의 언어 자동 라우팅**: `tinylid`(78개 언어, 4 MiB)로 먼저 언어를 고른 뒤 해당 언어 팩을 불러옵니다(이 글 실측에서 한국어 94%).
- **폐쇄망·사내 도구**: 의존성이 0개이고 오디오가 밖으로 나가지 않아, 인터넷 없는 사내 PC·기기에 붙이기 좋습니다. 다만 모델 파일 자체를 사내로 반입해야 합니다.
- **안 맞는 경우**: 한 세션 안에서 두 언어를 섞어 쓰는 대화(한 번에 한 언어만 인식, 일부 모델은 인라인 영어만 허용), 신뢰도 점수로 자동 제출 여부를 판단하는 용도(신뢰도 노출 API가 아직 없음, 이슈 [#16](https://github.com/dkaraush/tinyasr/issues/16)), GPU/WGPU 가속이 필수인 브라우저 대량 처리(이슈 [#124](https://github.com/dkaraush/tinyasr/issues/124)에서 요청 중), Python만으로 바로 `pip install` 해 쓰는 용도(공식 Python 패키지 아직 없음).

## 보안 · 운영 시 꼭 챙길 주의사항

### 1. 라이선스가 2일 전에 바뀌었고, 재라이선싱 동의 질문이 열려 있다

- 저장소 `LICENSE`는 **Apache-2.0**이고 README는 **"tinyasr, including the model files in `models/`, is licensed under the Apache License 2.0"** 라고 명시합니다. 그런데 이 변경은 **2026-12-29 커밋 `ded454f`("License update from GPL-v3 to Apache 2.0")** 로 이뤄졌고, 그 전날 12-28 커밋 `8bdecc4`는 "license exception for app stores"였습니다. GPL-3.0 시절이었던 **crates.io 0.1.0**도 그대로 남아 있습니다.
- 이슈 [#143](https://github.com/dkaraush/tinyasr/issues/143)(12-30)은 "닫힌 소스 제품에 쓰려는데, GPL-3.0 시절 외부 기여 4개 커밋(3명)이 Apache-2.0으로 재라이선싱되는 데 동의했는지 확인해 달라"고 묻습니다. 2026-12-31 기준 **댓글 0, 열림**입니다. [#113](https://github.com/dkaraush/tinyasr/pull/113)은 `LICENSE`에 저작권자 이름이 없다고 지적하는 PR입니다.
- **실무 판단**: Apache-2.0 전환은 명확히 커밋되어 있지만, **오늘(12-31) 기준으로 "법무 검토가 끝난 라이선스"라고 말하기는 이릅니다**. 상업 제품에 넣기 전에 #143과 #113의 답을 확인하고, 출시 시점의 `LICENSE`·`NOTICE`·crates.io 버전을 다시 대조하세요.

### 2. 학습 데이터 출처 — YODAS 표기가 문서마다 다르다

- README는 모델 학습 데이터를 **YODAS v3**(ESPnet, **CC BY 3.0**)라고 적고 "소스별 저작자 표시는 데이터셋 카드를 보라"고 안내합니다. 그런데 이슈 [#126](https://github.com/dkaraush/tinyasr/issues/126)(12-30)에 따르면 Hugging Face의 YODAS 데이터셋 페이지는 지금 **v3.1 / CC BY 4.0**으로 표시됩니다. 이 이슈는 `ko.tzf.gz`를 상업용 앱에 번들하려며 **정확한 데이터 버전과 앱 라이선스 화면에 넣을 저작자 표시 문구**를 묻고 있고, 아직 답이 없습니다.
- VAD는 **Silero VAD**(MIT)입니다. 모델 파일을 앱에 번들하면 Apache-2.0 고지와 함께 **YODAS·Silero 저작자 표시**를 넣어야 할 수 있으니, 라이선스 화면 문구를 미리 준비해 두는 편이 좋습니다.

### 3. 아직 0.1.0 — 최신 `main`의 버그 보고가 이어진다

2026-12-31 기준 **열린 이슈 48개 전부가 2026년 12월**에 올라온 것이고(12-30에만 21개, 12-29에 8개), 라벨은 하나도 붙어 있지 않습니다. 그중 실제 제품에 넣기 전에 알아야 할 것들입니다.

| 이슈 | 올라온 날 | 요약 |
| :--- | :--- | :--- |
| [#91](https://github.com/dkaraush/tinyasr/issues/91) | 12-29 | **beam=4 파일 모드에서 빠른 연속 발화 구간이 통째로 빈 결과**로 나옴(greedy beam=1은 정상). "병원 진료 받아쓰기에서 약 용량 문장이 사라졌다"는 보고 |
| [#107](https://github.com/dkaraush/tinyasr/issues/107) | 12-30 | **파일 모드**에서 내부 멈춤 뒤 발화가 `finish()`에서 유실되고, 앞에 무음 없이 시작하면 빈/부분 결과. "깨끗한 합성 음성에서는 안 나오고 실제 녹음에서 나온다"고 보고 |
| [#127](https://github.com/dkaraush/tinyasr/issues/127) | 12-30 | **라이브 세션**: VAD는 말소리로 듣는데 모델이 단어를 쓰지 않으면 열린 구간·메모리·디코드 시간이 **무한히 증가** |
| [#162](https://github.com/dkaraush/tinyasr/issues/162) | 12-31 | Zapformer 모델의 **라이브 1차 텍스트 정확도가 크게 낮음** — `Stream::chunk`가 미완성 청크 프레임을 읽음(수정안 포함) |
| [#41](https://github.com/dkaraush/tinyasr/issues/41) | 12-27 | **아랍어가 자동 인식되지 않음**(스튜디오 품질 20개 파일 모두 실패했다는 보고, 댓글 2) |
| [#124](https://github.com/dkaraush/tinyasr/issues/124) | 12-30 | Electron 앱용 **WebGPU/GPU 가속** 지원 요청 |
| [#16](https://github.com/dkaraush/tinyasr/issues/16) | 12-07 | 부분/확정 결과의 **보정된 신뢰도 점수** 노출 요청(없으면 자동 제출 판단을 못 함) |
| [#139](https://github.com/dkaraush/tinyasr/issues/139)·[#145](https://github.com/dkaraush/tinyasr/pull/145) | 12-30·12-31 | **공식 Python 패키지** 제안과 Python API PR |
| [#134](https://github.com/dkaraush/tinyasr/issues/134)·[#62](https://github.com/dkaraush/tinyasr/issues/62) | 12-30·12-29 | **문맥 보정(컨텍스트 바이어싱)** 이 이탈리아어 팩에서 안 먹거나 튀르키예어 점 있는 İ가 든 단어를 떨어뜨림 |
| [#48](https://github.com/dkaraush/tinyasr/issues/48)·[#12](https://github.com/dkaraush/tinyasr/issues/12) | 12-28·12-05 | 카자흐어·키르기스어, 이탈리아어에서 **말한 금액의 0이 사라짐**(400 000 → 4000, ventimila → 2000) |

- **열린 PR이 50개인데 12-30·12-31 이틀 동안 `main` 커밋이 없습니다**(최신 푸시 12-29 23:22). 지금 `main`을 고정하면 위 수정들이 들어오지 않고, 최신 `main`을 따라가면 검증되지 않은 변경이 섞입니다. **커밋 해시로 고정하고, 이슈 알림을 켜 두세요.**
- [#106](https://github.com/dkaraush/tinyasr/issues/106)이 지적한 대로 바이너리에 최신 CPU 명령(AVX-512)이 들어가 **구형 x86에서 실행 전에 죽을 수 있는** 배포 이슈도 남아 있습니다. 배포 대상을 정하고 빌드하는 것이 안전합니다.
- 그 밖에 생태계 요청이 쏟아집니다: 네팔어([#154](https://github.com/dkaraush/tinyasr/issues/154)), 요루바어([#130](https://github.com/dkaraush/tinyasr/issues/130)), 이그보어([#37](https://github.com/dkaraush/tinyasr/issues/37)), 필리핀어·세부아노어([#75](https://github.com/dkaraush/tinyasr/issues/75)), 로만 우르두어([#40](https://github.com/dkaraush/tinyasr/issues/40)) 같은 언어 추가 요청과 .NET 바인딩([#137](https://github.com/dkaraush/tinyasr/issues/137)·[#151](https://github.com/dkaraush/tinyasr/issues/151)), ComfyUI 노드([#142](https://github.com/dkaraush/tinyasr/issues/142)), 데스크톱 앱([#90](https://github.com/dkaraush/tinyasr/issues/90)) 같은 쇼케이스가 올라와 있습니다. **지원 언어 목록에 없는 언어는 아직 모델이 없습니다**.

### 4. 설계상의 경계 — 알아 두면 실수 줄이는 것들

- **한 번에 한 언어**: 라이브 세션·파일 모두 언어 코드 하나만 받습니다. 대화 중 언어가 바뀌면 **새 세션을 만들어야** 합니다. 여러 팩을 묶은 모델은 "그 안의 여러 언어를 한 문장에 섞어"가 아니라 **핵심 언어 하나에 영어 기술 단어가 섞이는** 식으로 설계돼 있습니다(README: `en-ru-uk`는 영어만, 나머지 모델도 영어 단어는 맞춤).
- **모델 파일은 호스트가 압축 해제**: `.tzf.gz`를 그대로 넘기면 안 되고 풀어서 넘겨야 합니다. 파일이 손상되거나 라이브러리 버전과 맞지 않으면 로드가 실패합니다(충돌하지 않음).
- **오디오 포맷**: 16 kHz 모노 float32, `[-1, 1]`. 리샘플링·채널 변환은 호스트 몫입니다(이 글 실측에서도 ffmpeg로 16 kHz 모노 WAV로 바꿔 넣었습니다).
- **메모리**: README는 모델 하나에 RAM 약 120 MiB(HF 카드는 ~100 MiB)를 말합니다. 웹 빌드는 초기 64 MiB·최대 1 GiB 공유 메모리로 잡혀 있습니다(`web/build.sh`).
- **속도 수치의 조건**: 38~155배 같은 숫자는 **전체 문맥 2차 패스, beam=4, 기기별 4스레드** 등 조건이 붙습니다. 스트리밍 1차 패스나 저사양 기기, 웹 브라우저에서는 크게 달라집니다(이 글 실측 7~9배).

### 5. 개인정보 — "오디오가 기기 밖으로 안 나간다"의 범위

- 웹 데모 페이지는 **"Speech recognition running in this page (WebAssembly): no audio leaves the device."** 라고 안내하고, 실제로 브라우저 안에서 모델을 돌립니다. 다만 **페이지를 처음 열 때 모델 파일(수십 MB)을 내려받고**, `sw.js` 서비스 워커가 페이지·워커 응답에 헤더를 붙이는 구조라 **모델 다운로드 경로와 서비스 워커 동작은 운영자가 통제해야 합니다**.
- 자체 앱에 넣을 때도 마찬가지입니다: 라이브러리 자체에는 네트워크 코드가 없으니(의존성 0개) **모델을 어디서 받게 할지**(앱 번들 vs 외부 다운로드)와 **받은 파일의 무결성·라이선스 고지**만 챙기면 됩니다.
- 반대로 말하면, **모델을 앱에 번들하면 배포 크기가 36 MiB 늘고**, 필요할 때 받게 하면 첫 사용 시 다운로드가 필요합니다.

### 6. 유지보수 구조 — 별 1.3만 개 vs 커밋 94개

- 커밋 94개 중 관리자(`dkaraush` + 같은 사람의 다른 표기)가 **90개**이고 외부 기여는 4개뿐입니다. PR 64개 중 병합은 **3개**입니다. 프로젝트가 "커뮤니티 협업"보다 **한 사람이 만들고 외부가 이슈·PR로 뒤따르는** 단계입니다.
- 릴리스·태그가 없어 **버전을 고정할 기준이 커밋 해시**뿐입니다. crates.io 배포도 2주 전 0.1.0에서 멈춰 있습니다. 장기 운영에 넣는다면 **커밋 해시 고정 + 자체 빌드·회귀 테스트**를 권합니다.

## 오늘의 실무 포인트 (인사이트)

1. **"30 MB·60M 파라미터"로 1.3만 별이 붙는 이유는 숫자의 조합이다** — 평균 오류율 12.3(209개 벤치마크)에 다운로드 ~34 MB, 파라미터 ~60M, 73개 언어. Whisper Large v3(3.1 GB·1.55B)와 같은 테이블에 나란히 놓이는 숫자는 **"기기 안에서 도는 선"** 을 실제로 낮춘 결과입니다. 다만 **같은 데이터셋 행끼리 비교**해야 합니다(벤치마크 수 209 vs 70 vs 80).
2. **한국어는 "Apple Speech와 번갈아 이기는" 수준** — FLEURS CER 5.5 vs Apple 5.3, Common Voice 17 5.1 vs 6.4. OS 기본 인식을 대체할 명분은 정확도 차이보다 **오프라인·오픈 라이선스·앱에 직접 번들·스트리밍 제어**에서 나옵니다.
3. **실측 결과가 말해 주는 진짜 약점은 숫자 변환과 혼종 표기다** — 16초 한국어에서 의미·문장부호는 거의 완벽했지만 "삼십육 메가바이트 → 36MIT", "깃허브 → GitHub보"처럼 **ITN·인라인 영어가 오히려 오류를 만들었습니다**. 음성 명령·번호·금액이 중요한 앱이라면 이 부분을 별도로 테스트해야 합니다(#48·#12의 금액 0 소실 보고도 같은 뿌리).
4. **오픈소스 라이선스 변경은 "커밋"이 아니라 "동의 기록"까지 봐야 한다** — GPL-3.0 → Apache-2.0 전환은 상업 사용에 유리하지만, 2일 뒤에 외부 기여분 재라이선싱 동의를 묻는 이슈가 열렸습니다. 상업 도입 검토는 **커밋 날짜와 질문 날짜를 함께** 봐야 합니다.
5. **텔레그램 안드로이드가 이 모델로 이미 받아쓰기를 한다** — 공식 저장소에 Dictation·VoiceLive·LiveCaptions·StoryCaptions가 tinyasr를 참조한다는 것은, "연구 데모"가 아니라 **수억 대 기기에서 돌도록 설계된 엔진**이라는 방증입니다. 대신 그만큼 **모바일 제약(스레드 고정, 큰 코어 수, 공유 메모리)** 이 그대로 문서에 적혀 있습니다.
6. **정적 호스팅에서 WASM 멀티스레드를 쓰는 법은 서비스 워커 하나** — COOP/COEP 헤더를 서비스 워커로 덧붙여 `SharedArrayBuffer`를 가능하게 하는 `web/sw.js`는 다른 WASM 프로젝트에도 그대로 쓸 수 있는 작은 패턴입니다.
7. **의존성 0개·`no_std`·SIMD 직접 구현은 유지보수의 양날** — Rust 크레이트 하나에 외부 의존성이 없어 폐쇄망·임베디드 반입과 오프라인 빌드가 쉽습니다. 그 대신 Fbank·ONNX(VAD)·TDT 디코더·양자화 커널을 **모두 직접 들고 있어** 이슈도 커널·디코더 버그에 집중됩니다.
8. **별 수가 아니라 "열린 PR 50개 vs 병합 3개"를 보라** — 커뮤니티가 고친 것이 아직 `main`에 들어오지 않았습니다. 도입 결정은 별이 아니라 **커밋 고정·이슈 모니터링·자체 회귀 테스트**로 해야 합니다.
9. **"기기 내"라는 말은 데이터 경로 전체로 검증하라** — 라이브러리에 네트워크 코드가 없어도, 웹 배포판은 서비스 워커와 모델 다운로드가 붙고 앱은 모델 번들·라이선스 고지가 붙습니다. 폐쇄망에서는 **모델 파일 반입과 고지 문구**가 실제 작업의 절반입니다.

## 자주 묻는 질문 (FAQ)

### Q. 한 줄로 뭐 하는 건가요?

**기기 안에서 도는 다국어 음성 인식 라이브러리**입니다. 30~38 MiB짜리 INT4 모델 팩 38개로 73개 기본 언어(문자 변형 포함 81행)를 받아쓰고, Rust 라이브러리·C API·WebAssembly로 쓸 수 있습니다. 라이선스는 **Apache-2.0**(2026-12-29 변경), 릴리스·태그는 아직 없습니다.

### Q. 무료인가요?

네. 코드와 모델 파일(`models/`) 모두 Apache-2.0이고 라이선스 비용·API 사용료가 없습니다. 비용은 내 기기의 CPU·메모리·배터리와, 모델을 번들할 경우 앱 크기(36 MiB 안팎)입니다. **crates.io의 0.1.0은 아직 GPL-3.0**이므로 Git `main`을 쓰세요.

### Q. 한국어는 잘 받아쓰나요?

README 기준 한국어 CER은 **FLEURS 5.5 · Common Voice 17 5.1 · Zeroth-Korean 5.7**입니다. Apple Speech(5.3·6.4·6.1)와 번갈아 이기고 MLKit(8.2·11.9·8.5)·Apple Dictation(8.5·15.9·10.3)보다 낮습니다. 직접 실행에서는 16초 한국어 문장이 문장부호까지 나왔고, **숫자·단위("삼십육 메가바이트" → "36MIT")와 한글+영어 혼종("깃허브" → "GitHub보")** 에서 오류가 있었습니다.

### Q. 어떤 기기에서 돌아가나요?

Rust가 도는 곳이면 됩니다: 안드로이드(큰 코어 고정 + 스레드), iOS·macOS·리눅스·윈도우, 그리고 브라우저(WebAssembly). SIMD는 ARM(i8mm·dotprod·NEON), x86_64(AVX-512 VNNI·AVX-VNNI·AVX2·AVX), WASM(SIMD128·Relaxed SIMD)을 씁니다. 공식 벤치마크 속도는 Fold7 38.7×, macOS 120×, RTX PRO 6000 1,317×입니다(README에는 M5 Pro 기준 48~155×, 웹 65~90×+).

### Q. 한국어 모델만 받으려면?

`models/ko.tzf.gz` **37.77 MB(36.0 MiB)** 와 VAD용 `models/silero_vad.onnx.gz`(1.94 MB)를 받아 풉니다. 문단 나눔을 쓰려면 `models/tinypar.tpar.gz`(0.71 MB), 언어 자동 감지를 쓰려면 `models/tinylid.bin.gz`(3.88 MB)를 추가합니다. 전체 저장소는 모델 1.3 GB를 포함해 약 1.93 GiB입니다.

### Q. Python에서 바로 쓸 수 있나요?

2026-12-31 기준 **공식 Python 패키지는 없습니다**. 커뮤니티가 제안 이슈([#139](https://github.com/dkaraush/tinyasr/issues/139))와 PR([#145](https://github.com/dkaraush/tinyasr/pull/145))을 올려 둔 상태입니다. 지금은 C ABI 정적 라이브러리라 `ctypes`/`cffi`로 감싸거나, 커뮤니티가 공개한 자체 호스팅 API/MCP 서버 쇼케이스([#102](https://github.com/dkaraush/tinyasr/issues/102))를 참고해야 합니다.

### Q. 웹 데모는 어떻게 써 보나요?

https://dkaraush.github.io/tinyasr/web/ 를 열고 언어 목록에서 모델(예: Korean)을 고르거나 **Auto-detect language**를 둔 뒤 "Transcribe a file…"로 오디오·비디오 파일을 넣습니다. 처음 쓰는 모델은 그때 내려받습니다. 이 글 실측에서는 4스레드로 돌았고 16초 한국어 클립이 실시간 대비 7~9배로 끝났습니다.

### Q. 상업용 앱에 넣어도 되나요?

라이선스 파일은 Apache-2.0이고 README도 모델 파일까지 Apache-2.0이라고 밝힙니다. 다만 ① **GPL-3.0 시절 외부 기여분 재라이선싱 동의**([#143](https://github.com/dkaraush/tinyasr/issues/143)), ② **YODAS 데이터 버전·저작자 표시 문구**([#126](https://github.com/dkaraush/tinyasr/issues/126)), ③ crates.io 0.1.0의 GPL-3.0이 아직 열린 질문입니다. 출시 전에 이 세 가지 답과 당시의 `LICENSE`를 확인하고, 앱 라이선스 화면에 Apache-2.0·YODAS·Silero VAD 고지를 준비하세요.

### Q. 한국어·영어를 섞어 말하면?

원칙은 **한 번에 한 언어**입니다. 한국어 모델 주석은 "Hangul + inline English tech/brands"라서 영어 기술 용어·브랜드가 섞인 한국어 발화는 염두에 두고 학습됐지만, 실측에서 "깃허브 → GitHub보"처럼 조사 결합이 틀렸습니다. 문장 단위로 언어가 바뀌는 대화라면 문장마다 언어를 다시 골라 새 세션을 만드는 편이 낫습니다.

### Q. 아쉬운 점이나 한계는요?

- **릴리스 없음·crates.io 구버전**: `main` 커밋 해시로 고정해야 하고, crates.io 0.1.0은 GPL-3.0·구 API입니다.
- **버그 보고가 많다**: 빔 서치 단어 누락(#91), 파일 모드 꼬리 유실(#107), 라이브 메모리 증가(#127·#72), Zapformer 라이브 정확도(#162), 아랍어 자동 감지(#41), 금액 0 소실(#48·#12).
- **열린 PR 50개·병합 3개**: 12-29 이후 `main` 커밋이 없어 고친 것이 반영되지 않았습니다.
- **기능 공백**: 공식 Python 패키지 없음, 신뢰도 점수 없음(#16), GPU/WebGPU 없음(#124), 한 언어만 인식.
- **문서 수치 불일치**: 속도·RAM 수치가 README·HF 카드·벤치마크 페이지에서 서로 다르고, 언어 수(73·75)도 표기마다 다릅니다.
- **라이선스·데이터 출처 질문 미해결**: #143·#126.

### Q. 이 블로그의 다른 글과 어떻게 다른가요?

[anarlog](/fastrepl-anarlog-local-ai-notepad/)는 **회의 기록·요약 앱**, [kitesurf](/cloudflare-kitesurf-workers-browser-engine/)는 **서버에서 도는 브라우저 엔진**, [nanobot](/hkuds-nanobot-lightweight-personal-agent/)은 **메신저 개인 에이전트**입니다. tinyasr는 그 앞단에 끼워 넣는 **기기 내 음성 인식 부품**입니다. [오픈소스 추천 카테고리](/category/github-picks/)에서 다른 글도 볼 수 있습니다.

## 원문 및 관련 링크

- GitHub 저장소: [dkaraush/tinyasr](https://github.com/dkaraush/tinyasr) · [README](https://github.com/dkaraush/tinyasr/blob/main/README.md) · [`Cargo.toml`](https://github.com/dkaraush/tinyasr/blob/main/Cargo.toml) · [`LICENSE`](https://github.com/dkaraush/tinyasr/blob/main/LICENSE) · [이슈 목록](https://github.com/dkaraush/tinyasr/issues) · [PR 목록](https://github.com/dkaraush/tinyasr/pulls) · [보안 권고(없음)](https://github.com/dkaraush/tinyasr/security/advisories)
- C 헤더·소스: [include/tinyasr.h](https://github.com/dkaraush/tinyasr/blob/main/include/tinyasr.h) · [include/tinylid.h](https://github.com/dkaraush/tinyasr/blob/main/include/tinylid.h) · [src/lib.rs](https://github.com/dkaraush/tinyasr/blob/main/src/lib.rs) · [src/zapformer.rs](https://github.com/dkaraush/tinyasr/blob/main/src/zapformer.rs) · [web/index.html](https://github.com/dkaraush/tinyasr/blob/main/web/index.html) · [web/sw.js](https://github.com/dkaraush/tinyasr/blob/main/web/sw.js) · [web/build.sh](https://github.com/dkaraush/tinyasr/blob/main/web/build.sh) · [web/wasm/src/lib.rs](https://github.com/dkaraush/tinyasr/blob/main/web/wasm/src/lib.rs)
- 웹 데모·벤치마크: [dkaraush.github.io/tinyasr/web](https://dkaraush.github.io/tinyasr/web/) · [전체 벤치마크(73개 언어·209개 벤치마크)](https://dkaraush.github.io/tinyasr/benchmark.html)
- Hugging Face: [TelegramMessenger/TinyASR](https://huggingface.co/TelegramMessenger/TinyASR) · [YODAS v3 데이터셋](https://huggingface.co/datasets/espnet/yodas3) · [Silero VAD](https://github.com/snakers4/silero-vad) · [Telegram-Android](https://github.com/TelegramMessenger/Telegram-Android)
- crates.io: [tinyasr 0.1.0](https://crates.io/crates/tinyasr) (2026-12-16 공개, 누적 다운로드 4,632회)
- 본문에 인용한 이슈·PR: [#143](https://github.com/dkaraush/tinyasr/issues/143) · [#126](https://github.com/dkaraush/tinyasr/issues/126) · [#113](https://github.com/dkaraush/tinyasr/pull/113) · [#106](https://github.com/dkaraush/tinyasr/issues/106) · [#91](https://github.com/dkaraush/tinyasr/issues/91) · [#107](https://github.com/dkaraush/tinyasr/issues/107) · [#127](https://github.com/dkaraush/tinyasr/issues/127) · [#72](https://github.com/dkaraush/tinyasr/issues/72) · [#162](https://github.com/dkaraush/tinyasr/issues/162) · [#41](https://github.com/dkaraush/tinyasr/issues/41) · [#124](https://github.com/dkaraush/tinyasr/issues/124) · [#16](https://github.com/dkaraush/tinyasr/issues/16) · [#139](https://github.com/dkaraush/tinyasr/issues/139) · [#145](https://github.com/dkaraush/tinyasr/pull/145) · [#134](https://github.com/dkaraush/tinyasr/issues/134) · [#62](https://github.com/dkaraush/tinyasr/issues/62) · [#48](https://github.com/dkaraush/tinyasr/issues/48) · [#12](https://github.com/dkaraush/tinyasr/issues/12) · [#154](https://github.com/dkaraush/tinyasr/issues/154) · [#130](https://github.com/dkaraush/tinyasr/issues/130) · [#37](https://github.com/dkaraush/tinyasr/issues/37) · [#75](https://github.com/dkaraush/tinyasr/issues/75) · [#40](https://github.com/dkaraush/tinyasr/issues/40) · [#137](https://github.com/dkaraush/tinyasr/issues/137) · [#151](https://github.com/dkaraush/tinyasr/issues/151) · [#142](https://github.com/dkaraush/tinyasr/issues/142) · [#90](https://github.com/dkaraush/tinyasr/issues/90) · [#102](https://github.com/dkaraush/tinyasr/issues/102) · [#71](https://github.com/dkaraush/tinyasr/issues/71) · [#93](https://github.com/dkaraush/tinyasr/pull/93)
- 관련 글: [오픈소스 추천 카테고리](/category/github-picks/) · [fastrepl/anarlog — 로컬 AI 회의 노트패드](/fastrepl-anarlog-local-ai-notepad/) · [cloudflare/kitesurf — Workers 브라우저 엔진](/cloudflare-kitesurf-workers-browser-engine/) · [HKUDS/nanobot — 경량 개인 AI 에이전트](/hkuds-nanobot-lightweight-personal-agent/) · [Synthadoc — 셀프호스팅 LLM 위키](/synthadoc-self-hosted-llm-wiki/) · [AnythingLLM — 내 문서 RAG 에이전트](/anything-llm-local-ai-rag-agent/) · [infiniflow/RAGFlow — 에이전트 네이티브 데이터베이스](/infiniflow-ragflow-agent-native-database/)

> 기준: 저장소 메타데이터(별 13,484 · 포크 1,415 · 구독자 69 · `open_issues_count` 98 = 열린 이슈 48 + 열린 PR 50 · 닫힌 이슈 37 · 병합 PR 3 · 생성 2026-11-09 20:36 KST · 첫 커밋 2026-11-10 21:11 KST · `pushed_at` 2026-12-29 23:22 KST · 기본 브랜치 `main` · `main` 커밋 94 · 브랜치 1 · 태그 0 · 릴리스 0 · 최신 커밋 `c2e03f2` 2026-12-29 23:22 KST · 저장소 크기 2,023,610 KB · HTML 63.2%·Rust 35.7%·C 1.0% 외 · Apache-2.0(2026-12-29 `ded454f`에서 GPL-3.0에서 변경) · 2026-12-31 21:20~21:27 KST GitHub API 기준). README·`Cargo.toml`·`include/tinyasr.h`·`include/tinylid.h`·`src/lib.rs`·`src/zapformer.rs`·`web/index.html`·`web/sw.js`·`web/build.sh`·`web/wasm/src/lib.rs`·벤치마크 페이지·Hugging Face 모델 카드·crates.io API를 같은 날 확인했습니다. 실측은 공식 웹 데모(https://dkaraush.github.io/tinyasr/web/)를 이 작업 환경의 원격 Chrome(Windows, 4스레드 WebAssembly)으로 열어, 음성 합성으로 만든 16.0초 한국어 클립(16 kHz 모노 WAV)을 Korean 선택과 Auto-detect language로 각각 받아쓴 결과입니다. 이 환경에 Rust 컴파일러가 없어 네이티브 빌드·C API 실행·마이크 라이브 세션은 하지 못했고, 코드 예시는 헤더·문서 주석 기준입니다. 수치는 조회 시점 스냅샷이며 이후 달라질 수 있습니다.
