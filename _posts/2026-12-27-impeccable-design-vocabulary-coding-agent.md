---
layout: post
title: "[오픈소스 추천] impeccable — AI 코딩 에이전트가 만든 'AI 슬롭' UI를 잡는 디자인 어휘·Rust 디텍터 엔진 (pbakaus/impeccable · ★ 131k · Apache-2.0)"
description: "AI 코딩 에이전트에 디자인 어휘를 심는 Anti-Slop 오픈소스. 63개 규칙 디텍터·24개 명령·디자인 훅·라이브 모드, Rust 엔진, 무료 범위와 Pro 요금제·설치법·보안 주의점을 정리합니다."
date: 2026-12-27 23:00:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "impeccable", "AI코딩", "ClaudeCode", "UI디자인", "프론트엔드"]
image:
  path: /images/impeccable-og.png
  alt: "pbakaus/impeccable GitHub 저장소 카드 — 'The design vocabulary for your coding agent. Steer with polish and bolder, review with critique and audit, catch AI slop before it ships.' 설명과 Contributors 82, Used by 130, Stars 131k, Forks 8k 지표"
permalink: /impeccable-design-vocabulary-coding-agent/
---

AI 코딩 에이전트에게 "랜딩 페이지 하나 만들어 줘"라고만 하면 결과는 놀라울 만큼 비슷합니다. 전부 Inter 폰트, 보라에서 파랑으로 가는 그라데이션, 카드 안의 카드, 색 배경 위 회색 글씨, 제목 위에 둥근 정사각형 아이콘 타일. 모델이 달라도, 프로젝트가 달라도 같은 '무난한 기본값'이 반복됩니다. [pbakaus/impeccable](https://github.com/pbakaus/impeccable)은 이 반복되는 기본값을 **"AI 슬롭(slop)"**이라 부르고, 에이전트 안에서 그 슬롭을 걷어내고 품질을 끌어올리는 **디자인 어휘(명령) + 결정론적 디텍터 + 디자인 훅**을 Apache-2.0 오픈소스로 제공합니다.

저장소 설명은 **"The design vocabulary for your coding agent. Steer with polish and bolder, review with critique and audit, catch AI slop before it ships."** 입니다. "Make it pop"처럼 모호하게 시키는 대신 `bolder`, `quieter`, `critique`, `audit`, `polish` 같은 **24개 명령**으로 원하는 방향을 지정하고, 에이전트가 UI 파일을 편집할 때마다 **63개 결정론적 규칙**(LLM·API 키 없음)이 문제를 찾아 되돌려 줍니다. Claude Code·Codex CLI·GitHub Copilot·Gemini CLI 등 **19개 코딩 도구**에서 쓸 수 있고, 명령을 실행하는 엔진은 **Rust로 작성된 정적 바이너리**라 런타임에 Node가 필요 없습니다.

README는 이 프로젝트가 Anthropic의 [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) 스킬에서 출발했다고 밝히고, 라이선스 저작권자는 **Copyright 2025 Paul Bakaus**(운영 주체는 Renaissance Geek, Inc.)입니다. 2025-11-16에 저장소가 만들어져 2026-12-27 현재 별(★) **131,517개**를 모은, 공개 1년 1개월 차 프로젝트입니다.

> **이미지 안내**: 맨 위 대표 이미지는 GitHub 저장소 미리보기 카드(1200×600)로, Contributors 82 · Used by 130 · Stars 131k · Forks 8k가 표시됩니다. 블로그 카드 비율(40:21 ≈ 1.905:1)에 맞춰 좌우가 약 2.4%씩 잘리지만 글자와 아바타가 모두 안쪽에 있어 잘리는 부분이 없습니다. 아래에는 저장소 README의 `docs/images/readme-without.webp`·`readme-with.webp`를 그대로 옮겨(가로 1200px JPEG로 변환) 넣었습니다.

## 3줄 핵심 요약

- **에이전트에게 "디자인 어휘"를 준다**: `/impeccable bolder`, `/impeccable critique`, `/impeccable audit`, `/impeccable polish`처럼 **24개 명령**(그중 `craft`는 사용 중단 별칭)으로 방향 지정·리뷰·마감을 나눠 시킵니다. `critique`는 사용성 휴리스틱으로 점수와 우선순위를, `audit`은 접근성·성능·테마·반응형을 P0(차단)~P3(마감) 등급으로 리포트합니다.
- **63개 결정론적 규칙의 AI 슬롭 디텍터**: LLM도 API 키도 없이 Inter 폰트 남용, 보라→파랑 그라데이션, 카드 속 카드, 낮은 대비, 좁은 패딩, 건너뛴 제목 단계 같은 패턴을 잡습니다. 에이전트 안(디자인 훅) · 터미널·CI(`npx impeccable detect`) · 브라우저 확장(Chrome) 세 가지 경로로 같은 규칙을 돌립니다.
- **오픈소스는 전부 로컬·무료, Pro는 $20/월 별도**: free "Open Source"는 계정 없이 모든 디자인 명령·63개 규칙·디자인 훅·localhost 라이브 모드를 $0로 제공합니다. 그 위에 370 Worlds·Foundations·journeys·렌더링 페이지용 추가 룰 20개·Taste(beta)·1GB 아티팩트·Loop가 들어간 **Pro $20/월**(14일 무료 체험, 카드 등록)이 있고, Team $50/seat/월은 현재 일시 중단 상태입니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) (기본 브랜치 `main` · 2025-11-16 10:52 KST 생성 · 저장소 크기 약 1.01GB · GitHub 주제 태그 5개: `agent-skills`, `ai`, `anti-slop`, `design`, `slop`) |
| 별 · 포크 · 이슈/PR | ★ **131,517** · 포크 **8,055** · 열린 이슈 **38** · 열린 PR **30** (합계 `open_issues_count` 68) · 닫힌 이슈 618 · 닫힌 PR 1,674(병합 1,448) · 구독자 219 · 기여자 API **76명**(익명 포함 81명, GitHub 카드 Contributors 82) · Used by 130 — 2026-12-27 23:00 KST GitHub API 조회 기준 |
| 최신 버전 | 엔진 릴리스 **`engine-v0.1.57`**(2026-12-27 19:10 KST) · Loop `loop-v0.3.3`(12-27 02:57 KST) · Chrome 확장 `ext-v1.5.7`(12-26 11:26 KST) · 스킬·CLI `skill-v4.13.21` / `cli-v4.13.21`(beta, 12-25 10:55 KST) · npm `impeccable` dist-tag `latest`·`beta` 모두 `4.13.21` |
| 릴리스 규모 | 전체 GitHub 릴리스 **217개** — `skill` 64 · `cli` 60 · `engine` 57 · `loop` 18 · `ext` 18 (첫 릴리스 `cli-v2.1.8` 2026-04-28) · `engine`만 2026-12-01 이후 **24개**(0.1.34→0.1.57) |
| 최근 푸시 | `pushed_at` 2026-12-27 19:16 KST(`2026-12-27T10:16:05Z`) · 최신 커밋 `6e77654` "Merge pull request #2367 from pbakaus/loop-pin-0-3-3" (12-27 06:19 KST) |
| 언어 · 라이선스 | **Rust**(Cargo 워크스페이스 `crates/*`, 22개 크레이트) + TypeScript/JS(확장·CLI 래퍼) · **Apache-2.0**(Copyright 2025 Paul Bakaus) · `NOTICE.md`에 제3자 고지(ehmo platform-design-skills MIT, 확장 번들 폰트 3종 OFL) |
| 요구 사양 | `npx`용 **Node만 있으면 설치**, 실행은 즉시 내려받거나 스킬 옆에 동봉된 **정적 엔진 바이너리**(`~/.impeccable/bin/` 캐시). 런타임에 Node 불필요 · URL 스캔은 로컬 Chrome/Edge 사용 · 네이티브 앱은 SwiftUI·Compose·React Native·Flutter 소스 읽기 |
| 배포 · 연동 | npm `impeccable`(`npx impeccable install`·`update`·`detect`·`link`·`ignores`·`telemetry`) · Claude Code 플러그인(마켓플레이스 `pbakaus/impeccable`) · VS Code Copilot 확장 · Chrome 확장(Chrome Web Store) · git 서브모듈 고정 설치 · `impeccable.style` 공식 ZIP 수동 복사 |
| 공식 사이트 | [impeccable.style](https://impeccable.style) · [문서](https://impeccable.style/docs) · [Slop 카탈로그](https://impeccable.style/slop) · [Changelog](https://impeccable.style/changelog) · [Pricing](https://impeccable.style/pricing) · [개인정보처리방침(2026-12-25 시행)](https://impeccable.style/privacy) |
| 만든 곳 | **Paul Bakaus** 개인 프로젝트(법인 Renaissance Geek, Inc.가 사이트·Pro 운영) · README에 "Created by Paul Bakaus" · Anthropic `frontend-design` 스킬에서 출발 |

> **숫자 이야기**: GitHub API의 `open_issues_count` **68**은 이슈 68개가 아니라 **열린 이슈 38 + 열린 PR 30 = 68**이고, 저장소 카드의 "Contributors 82 · Stars 131k · Forks 8k"는 반올림 표시입니다. 닫힌 PR 1,674개 중 1,448개가 병합돼 주간 단위로 변경이 쏟아지는 저장소입니다. 최신 `CI` 워크플로(스케줄, run [52072905704](https://github.com/pbakaus/impeccable/actions/runs/52072905704), 12-27 16:06 KST)는 `success`이고, `release` 워크플로의 최신 실행(run [52091101030](https://github.com/pbakaus/impeccable/actions/runs/52091101030), 12-27 18:54 KST, `workflow_dispatch`)은 `publish` 잡의 **"Verify production Pro rules exist for engine 0.1.57"** 단계에서 **failure**로 끝나 `skill-v4.13.22` 베타 공개가 아직 나오지 않았습니다. 이어서 `release/skill-4.13.22-beta` 브랜치의 **Sync Generated Provider Output** 실행(run [52093559288](https://github.com/pbakaus/impeccable/actions/runs/52093559288), 12-27 19:16 KST)은 `success`입니다. 저장소 크기가 약 1GB로 큰 이유는 도구별 생성 복사본 때문입니다. 저장소의 `docs/SECURITY-REVIEW.md`에 따르면 `live-browser.js` 하나가 23곳에 추적돼 있고, 정적 분석기가 생성 복사본·테스트 픽스처까지 훑으면 같은 패턴이 수십 건으로 불어납니다.

## 프로젝트 소개: "AI 슬롭"과 24개 디자인 명령, 그리고 Rust 엔진

### 왜 주목받나 — README가 꼽는 AI 슬롭의 얼굴

README의 "Why" 절은 슬롭의 전형을 이렇게 적습니다. **Inter for everything. Purple-to-blue gradients. Cards nested in cards, gray text on colored backgrounds, a rounded-square icon tile above every heading.** 별다른 지시 없이 에이전트에게 페이지를 시키면 이런 기본값이 모델과 프로젝트를 가리지 않고 반복된다는 진단입니다. impeccable은 이 반복을 세 가지로 공략합니다.

- **원하는 것을 말하는 단어**: "Make it pop"은 에이전트에게 추측을 맡깁니다. `/impeccable bolder the pricing cards`는 그 한 동작용 플레이북을 불러와 한 대상에 적용합니다.
- **리뷰어**: `critique`는 사용성 휴리스틱으로 디자인을 점수화하고 먼저 고칠 것을 순위로 보여 줍니다. `audit`은 접근성·성능·테마·반응형을 점검해 발견 사항을 P0(차단)부터 P3(마감)까지 등급으로 분류합니다.
- **슬롭 디텍터**: **63개 결정론적 규칙**이 위의 패턴과 좁은 패딩·건너뛴 제목 단계 같은 품질 문제를 표시합니다. LLM도 API 키도 쓰지 않습니다.

같은 모델(README 표기 "Fable 5.1"), 같은 브리프(리가리아 해안의 14실 가족 펜션)로 만든 결과 비교가 README에 실려 있습니다. 첫 번째는 impeccable 없이 나온 "무난한 기본값"(크림 배경, 얇은 세리프, 이탤릭 강조, 알약 버튼, 둥근 카드 속 평면 일러스트)이고, 두 번째는 impeccable과 함께 만든 "파도 위에서 본 야경" 중심의 페이지입니다.

![impeccable 없이 만든 Villa Castagneto 랜딩 페이지 — 크림 배경, 얇은 세리프 제목과 이탤릭 강조, 알약 모양 버튼 2개, 둥근 카드 안 평면 일러스트](/images/impeccable-without.jpg)

![impeccable과 함께 만든 Villa Castagneto 랜딩 페이지 — 바다와 절벽 위 저택의 야경을 화면 가득 채우고, 크림색과 주홍색의 압축 서체 제목, 아래쪽에 월별 스트립을 둔 구성](/images/impeccable-with.jpg)

> 위 두 그림은 저장소 `docs/images/`의 원본(1440px 폭)을 가로 1200px JPEG로 변환한 것입니다. README는 "둘 다 같은 모델, 같은 브리프"라고 못 박아 두었고, 전체 프로젝트 사례는 [Neo Mirai 케이스 스터디](https://impeccable.style/cases/neo-mirai)로 이어집니다.

### 24개 명령 — 다섯 묶음으로 나뉜 디자인 어휘

README 기준 명령 표입니다. 유일한 24번째 `craft`는 일반 빌드 요청의 **사용 중단(deprecated) 별칭**이고, 에이전트에서 `/impeccable`만 치면 목록이 나옵니다. Codex에서는 `/impeccable` 대신 `$impeccable`을 씁니다.

| 묶음 | 명령과 하는 일 |
| :--- | :--- |
| **방향 잡기(Steer)** | `bolder` 안전한 디자인을 키움 · `quieter` 시끄러운 디자인을 낮춤 · `distill` 불필요한 것 제거 · `colorize` 회색 UI에 색 부여 · `typeset` 폰트·위계·크기 교정 · `layout` 간격·리듬 교정 · `animate` 전환·상호작용 피드백 추가 · `delight` 개성 추가 · `overdrive` 셰이더·스프링 물리·스크롤 구동 효과 |
| **리뷰(Review)** | `critique` 점수화된 UX 리뷰 · `audit` 기술 품질 리포트(접근성·성능·테마·반응형, P0~P3) |
| **마감(Finish)** | `polish` 출시 전 최종 패스 · `harden` 오류·i18n·오버플로·엣지 케이스 · `clarify` 불명확한 카피 재작성 · `adapt` 화면 크기·기기 대응 · `optimize` 로딩·렌더링 성능 · `onboard` 첫 실행 흐름·빈 상태 설계 |
| **실시간 반복(Iterate live)** | `live` 브라우저에서 요소를 골라 변형을 돌려 보기 · `generate` 지정 요소의 변형을 수동 선택 없이 생성 |
| **계획·설정(Plan and set up)** | `shape` 코드 전에 UX 계획 · `init` `PRODUCT.md` 작성 · `document` `DESIGN.md` 작성 · `extract` 반복 패턴을 디자인 시스템으로 추출 |

### 동작 방식 — 컨텍스트 파일 두 개가 모든 명령의 기준이 된다

1. 프로젝트마다 한 번 `/impeccable init`을 실행합니다. 에이전트가 코드를 읽고, 추론할 수 없는 것만 묻고(누구를 위한 제품인지, 무엇을 해야 하는지, 제약은 무엇인지), **`PRODUCT.md`** 를 씁니다. 이후 모든 명령이 이 파일을 읽습니다.
2. `/impeccable document`로 기존 시각 체계를 **`DESIGN.md`** 에 기록하면 이후 변경이 브랜드에서 벗어나지 않게 됩니다. `DESIGN.md`가 있으면 디텍터도 문서에 적힌 폰트·색·모서리 반경·타입 크기를 기준으로 이탈을 검사합니다.
3. 그다음에는 **명령 + 대상**을 말합니다. 대상이 좁을수록 결과가 좋습니다(페이지 전체를 한눈에 보는 것보다 한 섹션을 가까이 리뷰). 자주 쓰는 명령은 `/impeccable pin audit`으로 `/audit` 단축 명령으로 고정할 수 있습니다.

```text
/impeccable critique the onboarding flow
/impeccable quieter the landing page
/impeccable polish settings
/impeccable harden checkout
/impeccable redo this hero section
```

### Rust 엔진(`impeccable engine`)의 역할

스킬 본문이 실행하는 모든 명령은 결국 `scripts/impeccable <verb>` 호출입니다. 스킬 옆의 런처가 플랫폼별 **정적 바이너리 하나**를 찾거나 즉시 내려받아 실행하고, 그 바이너리가 이 저장소의 **Cargo 워크스페이스(`crates/*`, 22개 크레이트)** 에서 빌드됩니다. 공식 문서 `docs/ENGINE.md`는 "**런타임에 Node는 없다**"고 명시합니다. Node는 `npx`로 설치할 때만 필요합니다.

- 주요 크레이트: `cli`(명령 라우터·종료 코드) · `detect`(파일 순회·설정·무시·규칙 엔진) · `html`(정적 HTML 파서·캐스케이드·DOM) · `browser`(Chrome 탐색·CDP·스냅샷) · `core`(모든 `check_*`/`scan_*` 규칙 로직) · `hook`(디자인 훅) · `live`(라이브 모드 서버·수동 편집) · `skills`(install/update/check/link) · `comp`·`comp-verbs`(목업 충실도 비교) · `shot`(스크린샷) · `mcp` · `wasm`(브라우저 확장·페이지 내 번들) 등
- 전부 Apache-2.0이고 소스에서 오프라인 빌드가 됩니다. 릴리스 `engine-v0.1.57`은 미리 빌드된 플랫폼별 바이너리를 올리는 용도이고, 런처와 npm 셸은 첫 실행 때 받아 `~/.impeccable/bin/`에 캐시하며 `engine-checksums.txt`와 대조합니다.
- `skill/scripts/live-browser*.js`처럼 페이지에 주입되는 스크립트는 엔진 바이너리와 함께 "실제로 배포되는 4가지"에 포함됩니다(엔진 바이너리, 런처, npm 셸, 라이브 페이지 스크립트). Chrome 확장은 따로 배포됩니다.

### 기존 글과 비교 — [VoltAgent/claude-code-skills](/claude-code-skills-directory/)와 무엇이 다른가

이 블로그에서 소개한 [VoltAgent/claude-code-skills](/claude-code-skills-directory/)가 여러 개발팀의 공식 스킬을 모아 둔 **큐레이션 디렉터리**(링크만 모은 목록, 1,800+ 항목)라면, impeccable은 **디자인 품질이라는 한 문제만 파고드는 단일 스킬 + CLI + 디텍터 + 훅 묶음**입니다. "어떤 스킬을 찾을까"의 목록이 아니라, "에이전트가 만든 UI를 어떤 어휘와 규칙으로 검사하고 고칠까"의 도구 상자입니다.

### 무료 오픈소스와 유료 Pro의 경계

공식 [Pricing](https://impeccable.style/pricing) 페이지 기준입니다. 오픈소스 스킬은 **"$0 forever"** 이고 계정이 없으며 모든 것이 사용자 기기에서 돌아갑니다. 그 옆에 법인(Renaissance Geek, Inc.)이 운영하는 유료 티어가 붙어 있습니다.

| 티어 | 가격 | 포함 내용 |
| :--- | :--- | :--- |
| **Open Source** | $0 (영원히) | 모든 디자인 명령(24개) · 63개 슬롭 체크와 디자인 훅 · localhost 라이브 모드 · 계정 불필요 |
| **Pro** | **$20/월** (14일 무료 체험, 카드 등록 필요, 오늘 청구 없음) | 370 Worlds · Foundations(저장소 3개) · journey 크레딧 월 50개(초과 시 개당 $1, 최소 20개) · **렌더링 페이지를 읽는 추가 Detector 룰 20개** · Taste(opt-in beta) · 에이전트 행동 규칙 · 아티팩트 1GB · 에이전트용 Loop · 비공개 Slack(영업일 1일 내 응답)과 매주 목요일 오피스아워 |
| **Team** | $50/seat/월 | "Pro에 집중하기 위해 일시 중단" 상태 · Loop·아티팩트 협업, PR 자동 critique(실험적), 좌석당 월 50 크레딧(풀링), 공유 아티팩트 10GB |
| **Enterprise** | 문의 | 예정: SSO·SCIM·감사 로그, 계약 인보이싱, 고객 키 기반 프라이버시 약관 |

## 어디에 쓰면 좋을까? (주요 활용처)

- **이미 있는 사내 업무 화면(Operate) 다듬기**: 설정·관리자·결제 같은 화면에 `/impeccable critique settings` → `/impeccable polish settings` → `/impeccable harden checkout` 순으로 적용합니다. README는 "이미 존재하는 인터페이스"에서 가장 강하다고 적습니다.
- **랜딩·마케팅 페이지(Persuade) 첫인상**: `bolder`·`typeset`·`layout`·`animate`, 과감하게 가려면 `delight`·`overdrive`를 씁니다. 결과물이 밋밋한 기본값으로 나왔을 때 방향을 바로잡는 데 유용합니다.
- **디자인 리뷰를 사람 대신 1차로 해 주는 팀**: `critique`(사용성 점수·우선순위)와 `audit`(P0~P3 기술 품질)을 PR 전에 돌려 수정 순서를 정합니다. 디자이너가 없는 개발팀·1인 개발·사이드 프로젝트에서 특히 쓸모가 있습니다.
- **디자인 시스템 정착**: `document`로 `DESIGN.md`를 만들고 `extract`로 반복 패턴을 토큰·컴포넌트로 뽑은 뒤, 디텍터가 문서 밖 폰트·색·반경·크기를 CI에서 잡게 합니다.
- **CI 품질 게이트**: `npx impeccable detect --sarif src/` 결과를 GitHub Code Scanning에 올리거나 `--gitlab` Code Quality 아티팩트로 내보내 PR에서 새 발견만 실패시키는 구성이 가능합니다.
- **접근성·반응형·i18n 점검**: `audit`·`adapt`·`harden`과 `--viewport 390x844` 같은 모바일 뷰포트 URL 스캔을 조합합니다.
- **모바일 앱(iOS·Android) 설계 리뷰**: `PRODUCT.md`의 `## Platform`을 `ios`·`android`·`adaptive`로 지정하면 디자인 명령과 `audit`·`adapt`가 웹 규칙 대신 Apple HIG·Material 3 기준으로 동작합니다. 단 디텍터·라이브 모드·편집 훅은 **웹 전용**입니다.
- **안티패턴 학습·교육**: 공식 [Slop](https://impeccable.style/slop) 페이지가 디자인 시스템 이탈, 타이포그래피, 색·대비, 레이아웃·간격, 모션, 카피, 이미지 등 10개 묶음으로 AI 디자인 안티패턴과 고치는 법을 카드로 정리해 두었습니다. 팀 온보딩 자료로 쓰기 좋습니다.

## 어떻게 쓰는지 (설치 · 주요 워크플로 · 지원 도구)

### 1) 설치 — `npx` 한 줄에서 플러그인·서브모듈·수동 복사까지

프로젝트 루트에서 실행합니다. 계정은 필요 없습니다.

```bash
npx impeccable install
```

설치 프로그램이 쓰고 있는 코딩 도구를 감지해 이 프로젝트에 넣을지 전역으로 넣을지 묻고, 도구가 지원하면 **디자인 훅**을 함께 제안합니다(수락 권장). 그다음 도구를 다시 불러오고 `/impeccable init`을 실행합니다(Codex는 `$impeccable init`). 업데이트는 `npx impeccable update`, 스크립트용으로는 `--providers=claude,codex,cursor --scope=project|global` 인자를 넘깁니다.

```bash
# 스킬·명령 고정 버전으로 설치 인자 지정 예
npx impeccable install --providers=claude,codex,cursor --scope=project

# 훅 승인이 따로 필요한 도구
# Codex: /hooks 열어 프로젝트 훅 승인 (업데이트로 훅이 바뀌면 다시 승인)
hermes plugins enable impeccable-design-hook        # Hermes Agent (플러그인)
# DeepSeek Harness: Plugins → Add plugin 에서 <스킬 폴더>/impeccable/dsh-plugin 추가
```

다른 설치 경로도 있습니다.

- **Claude Code 플러그인**: `/plugin marketplace add pbakaus/impeccable` → `/plugin`에서 Impeccable 설치
- **VS Code Copilot 확장**: Visual Studio Marketplace의 "Impeccable"(퍼블리셔 `renaissance-geek`) 또는 `code --install-extension renaissance-geek.impeccable` — VS Code 1.109.3+, Copilot Chat, 신뢰된 워크스페이스 필요. **스킬만 설치되고 훅은 빠집니다**
- **git 서브모듈 고정(팀 공통 버전)**: `git submodule add https://github.com/pbakaus/impeccable vendor/impeccable` → `npx impeccable link --source=vendor/impeccable --providers=claude,cursor` → 생성된 링크까지 커밋. 링크는 스킬만 설치하고 훅은 설치하지 않습니다
- **수동 복사(Node 불필요)**: [impeccable.style](https://impeccable.style)에서 도구별 ZIP을 받거나 저장소 루트의 각 도구 폴더에서 `skills/impeccable`을 같은 자리(예: 프로젝트 `.claude/skills/`, 전역 `~/.claude/skills/`)로 복사. 훅과 서브에이전트는 빠집니다

### 2) 첫 세팅 — `PRODUCT.md`와 `DESIGN.md`

```text
/impeccable init         # 코드를 읽고 PRODUCT.md 작성 (별칭: teach)
/impeccable document     # 기존 시각 체계를 DESIGN.md로 기록
/impeccable doctor       # 오래된 컨텍스트 파일·안 쓰는 설정·깨진 훅 점검
```

- `init`은 새 랜딩·쇼케이스 화면의 **빌드 경로**도 한 번 묻습니다. 고충실도 목업(comp)을 먼저 생성해 거기에 맞춰 구현하거나(`comp`, 느리지만 야심차게), 코드에서 곧장 빌드하거나(`code`, 가볍고 빠르게). 선택은 `.impeccable/config.json`의 `buildPath`에 저장됩니다. 이미지 생성이 가능한 하네스에서만 이 질문이 나옵니다.
- 작업 파일은 `.impeccable/` 아래에 생깁니다. 저장소에 커밋할 공유 산출물은 `config.json`, `live/config.json`, `design.json`, `design-full.md`, `surfaces/*.md`, `critique/ignore.md`, `audit/ignore.md`이고, 스크린샷·캐시·런타임 상태는 README가 제공하는 `.gitignore` 조각으로 제외합니다. critique 리포트는 `reports.commit`이 참일 때만 저장소에 남습니다.

### 3) 디텍터 CLI — 에이전트 없이 터미널·CI에서

```bash
npx impeccable detect src/                        # 디렉터리 스캔
npx impeccable detect https://example.com         # 렌더링된 페이지 스캔 (로컬 Chrome/Edge 사용)
npx impeccable detect --json .                    # 기계 판독용 JSON
npx impeccable detect --github src/               # GitHub Actions 애노테이션
npx impeccable detect --sarif src/                # SARIF 2.1.0 (code scanning 업로드용)
npx impeccable detect --gitlab src/               # GitLab Code Quality 리포트
npx impeccable detect --list-rules                # 규칙 전체와 id·설명
npx impeccable detect --report-unused-ignores src/  # 아무것도 무시하지 않는 무의미한 예외 주석 찾기
npx impeccable detect --viewport 390x844 http://localhost:3000   # 모바일 폭으로 URL 스캔
npx impeccable detect --scope type,layout src/    # 디자인 도메인 제한
```

- **종료 코드**: `0` = 주요 발견 없음(참고용 어드바이저리는 남을 수 있음), `2` = 주요 발견 있음, `1` = 대상 하나 이상을 스캔하지 못함. CI에서는 `2`는 통과시키고 `1`은 실패로 보는 패턴이 공식 예시입니다.
- **소스 스캔 vs URL 스캔**: JSX·TSX 같은 소스 파일에는 패턴 규칙만 돕니다. 낮은 대비·작은 글씨처럼 **렌더링 결과가 필요한 규칙은 URL 스캔**에서만 돌기 때문에, CI 게이트를 정확히 하려면 로컬 서버 주소도 함께 스캔해야 합니다. HTML 파일 스캔은 글자 뒤에 깔린 로컬 배경 이미지의 픽셀까지 읽고, 원격 이미지는 절대 가져오지 않습니다.
- **GitHub Actions 예시(SARIF 업로드, README 원문)**

```yaml
permissions:
  contents: read
  security-events: write
steps:
  - uses: actions/checkout@v4
  - run: npx impeccable detect --sarif src/ > impeccable.sarif || test $? -eq 2
  - uses: github/codeql-action/upload-sarif@v3
    with:
      sarif_file: impeccable.sarif
      category: impeccable
```

  `category: impeccable`을 주면 CodeQL 결과를 덮어쓰지 않고 옆에 나란히 올라갑니다. 저장소 루트에서 실행해야 경로가 `GITHUB_WORKSPACE` 기준 상대 경로로 기록됩니다. GitLab 무료 티어는 SARIF가 아니라 Code Quality 아티팩트로 MR에 표시하므로 `--gitlab` 결과를 `artifacts:reports:codequality`로 올립니다.
- **의도한 예외는 좁게 기록**: 브랜드 폰트처럼 일부러 쓰는 값은 `npx impeccable ignores add-value overused-font Inter --reason "Brand font"`로 값 단위 예외를 두고, 파일 하나만 예외로 빼려면 `<!-- impeccable-disable overused-font: exported brand doc -->` 주석을 씁니다. 나중에 더 이상 맞지 않는 예외 주석은 `--report-unused-ignores`로 찾아 CI에서 실패시킵니다.

### 4) 디자인 훅 — 에이전트가 UI를 고치는 동안 자동 검사

훅은 에이전트가 편집한 UI 파일을 스캔해 **에이전트가 작업을 끝내기 전에** 발견 사항을 돌려줍니다. README 표현대로 "훅이 없으면 누가 기억해서 돌릴 때만 디텍터가 돌기 때문에, 슬롭 대부분은 이 훅에서 잡힙니다."

- README가 훅 지원을 명시한 도구: **Claude Code, Grok Build, Codex, GitHub Copilot, Hermes Agent, Pi, DeepSeek Harness**. 저장소 `docs/HARNESSES.md` 표에는 Claude Code(`PostToolUse`·Stop, `.claude/settings.json`), Codex CLI(`.codex/hooks.json`), Grok Build(`.cursor/hooks.json`, 제안 쓰기 전 차단 가능), Hermes Agent(플러그인), Pi(확장, Pi 0.87.0+), DeepSeek Harness(플러그인 번들)가 정리돼 있고, 훅 문서는 GitHub Copilot(`.github/hooks/impeccable.json`, Copilot CLI·클라우드 에이전트용) 설정까지 안내합니다.
- Claude Code·Codex는 편집 직후에는 즉시 문제(깨진 이미지, 오버플로, 가독성, 그라데이션 텍스트, 글로우, 디자인 시스템 이탈)를, 턴이 끝날 때(Stop)는 세션에서 건드린 UI 파일 전체를 더 넓게 점검합니다. 이미 보고한 발견은 걸러지고, 새 내용이 없으면 조용합니다. 매 편집마다 전체 규칙을 돌리려면 `hook.perEditRules`를 `"all"`로 둡니다.
- 상태 확인·켜고 끄기: `/impeccable hooks status` · `/impeccable hooks on` · `/impeccable hooks off`

### 5) 라이브 모드와 Chrome 확장

- `/impeccable live`는 돌고 있는 개발 서버에 오버레이를 열고, **요소를 고른 뒤 방향을 골라 변형을 그 자리에서 핫스왑**합니다. 하나를 수락하면 소스에 기록됩니다. Vite, Next, SvelteKit, Astro, Nuxt, 일반 HTML을 지원합니다. 라이브 모드는 **로컬 체크아웃만 편집**하며, 배포된 사이트에 주입하거나 프로덕션 CSP를 약화시키면 안 됩니다.
- Chrome 확장([Chrome Web Store](https://chromewebstore.google.com/detail/impeccable/bdkgmiklpdmaojlpflclinlofgjfpabf))은 같은 규칙의 발견 사항을 **어떤 라이브 페이지에든** 오버레이로 보여 줍니다(내 사이트든 남의 사이트든). 최신 `ext-v1.5.7`에는 좁은 화면의 확인 버튼, 평이한 오류 메시지, Journey가 다른 사이트로 이동하기 전 확인, 로컬 점검 탭 정리 등이 들어갔습니다.

### 6) 지원 도구 19종

README의 "Works with" 목록 기준입니다: **Claude Code, Grok Build, Codex CLI, GitHub Copilot, Devin, Replit Agent, Gemini CLI, OpenCode, Google Antigravity, Kiro, Trae, Rovo Dev, Qoder, Mistral Vibe, Pi, Hermes Agent, DeepSeek Harness, Veto, Muse**.

- Cursor는 `--providers=claude,codex,cursor` 인자와 `.cursor/` 폴더 이름으로 남아 있고, `docs/HARNESSES.md`는 **Grok Build를 "formerly Cursor"** 로 적습니다. 즉 표의 Grok Build가 옛 Cursor 자리를 씁니다.
- 도구별 스킬 폴더가 따로 있습니다(Claude Code `.claude/`, Codex CLI·Replit Agent `.agents/`, GitHub Copilot `.github/`, Gemini CLI `.gemini/`, Cursor 계열 `.cursor/`, OpenCode `.opencode/`, Kiro `.kiro/`, Trae `.trae/`·`.trae-cn/`, Devin `.devin/`, Antigravity `.agent/`, Muse `workspace/` 등). 저장소 루트에 이 폴더들이 전부 커밋돼 있어 저장소가 1GB로 커졌습니다.
- Muse는 사용자 범위(`~/workspace/custom-skills/`)만 지원하고 훅·네이티브 서브에이전트 없이 인라인으로 동작합니다. Grok Build와 Gemini CLI는 설정에서 Agent Skills를 켜야 할 수 있고, OpenCode는 `/impeccable` 명령을 위해 `.opencode/commands/impeccable.md`도 복사해야 합니다.

## 보안 · 운영 시 꼭 챙길 주의사항

- **에이전트 훅은 모델 승인 밖에서 실행됩니다.** README의 "Hooks run outside model approval" 경고에 따르면, Claude Code에서 설치된 명령형 훅은 사용자가 모델의 명령 실행을 거부해도 실행되므로 **첫 편집 때 엔진을 내려받을 수 있습니다**. 무인 실행 전에는 설치된 훅을 검토하고, 한 번 실행에서 끄려면 `--settings '{"disableAllHooks": true}'`를 넘기라고 안내합니다. `npx impeccable install`이 각 도구 설정 파일에 쓰는 훅·스크립트 경로를 사전에 확인하고, Codex·Hermes·Pi·DeepSeek Harness처럼 별도 승인·플러그인 활성화가 필요한 도구는 그 절차를 지키세요.
- **다운로드·설치의 무결성 검증은 있지만, 버전 고정이 기본입니다.** `impeccable install`/`update`는 스킬 ZIP의 **Ed25519 서명을 검증한 뒤** 압축을 풀고, 런처와 npm 셸은 받은 엔진을 `engine-checksums.txt`와 대조하며 캐시 폴더를 `VERSION` 기준으로 잡습니다. 그래도 운영·CI에서는 `npx impeccable@4.13.21`처럼 버전을 명시하고, 사내 레지스트리·미러를 거치게 하는 편이 안전합니다. 참고로 2026-12-27 현재 `skill-v4.13.22` 베타는 release 워크플로 실패로 아직 공개되지 않았고 npm `latest`·`beta`는 `4.13.21`입니다.
- **텔레메트리와 네트워크 호출을 알고 쓰세요.** 새 디자인을 시작할 때 스킬은 `impeccable.style` 카탈로그에서 시각 방향을 가져오고, 텔레메트리가 켜져 있으면 **어떤 방향이 보였고 무엇을 골랐는지를 익명으로 기록**합니다. README는 "프로젝트 이름·파일·코드·`PRODUCT.md`는 절대 보내지 않는다"고 밝히며, 에이전트가 새 디자인에서 카탈로그를 처음 쓸 때 한 번 묻고 답하기 전에는 아무것도 가져오거나 보내지 않는다고 합니다(설치·업데이트는 묻지 않음). 끄는 방법은 `npx impeccable telemetry off`, `DO_NOT_TRACK=1`, `.impeccable/config.json`의 `"telemetry": false`이고, 업데이트 확인은 `IMPECCABLE_NO_UPDATE_CHECK=1`, 모든 네트워크 가져오기는 `IMPECCABLE_OFFLINE=1`로 끕니다.
- **이미지 생성은 OpenAI로 갑니다.** 저장소 `docs/SECURITY-REVIEW.md`의 목록에 따르면 엔진이 요청하는 호스트는 impeccable.style(롤 API·업데이트 확인), 계정 서비스, GitHub Releases(엔진·스킬 다운로드, 체크섬·서명 검증), 그리고 이미지 생성의 **`api.openai.com`** 입니다. 호스트는 환경변수(`IMPECCABLE_API_URL`, `IMPECCABLE_DOWNLOAD_BASE`, `OPENAI_BASE_URL` 등)로만 바꿀 수 있습니다. 사내망·규제 환경에서는 오프라인 플래그와 함께 **이미지 생성 기능을 쓰지 않는 기본값**을 확인하세요.
- **라이브 모드의 권한 경계**: 라이브 모드는 로컬 체크아웃만 편집하고, 배포 사이트에 주입하거나 프로덕션 CSP를 약화시키면 안 됩니다. 카피 편집 적용(Apply)은 `package.json`의 선택 스크립트 `impeccable:manual-edit-validate`를 **사용자 권한으로 실행**하므로 낯선 저장소에서 라이브 모드를 쓰기 전에 이 스크립트를 검토하세요. Apply는 라이브 모드를 돌리는 **채팅 에이전트에만** 스테이징된 카피 편집을 보내며 스스로 에이전트 CLI를 띄우지 않습니다. `IMPECCABLE_LIVE_COPY_AGENT=off`로 Apply를 끕니다.
- **127.0.0.1 바인딩과 알려진 보안 이슈**: `SECURITY-REVIEW.md`는 "엔진이 띄우는 모든 서버는 `127.0.0.1`에만 바인딩"하고 라이브 서버는 세션 토큰, 캡처 서비스는 capability 헤더, 결정 페이지·컴포넌트 리뷰 페이지는 매 요청 `Host` 검사와 POST의 `Origin` 검사를 한다고 설명합니다. 같은 문서는 2026-11-18에 올라온 Veracode 173건 보고(이슈 [#1584](https://github.com/pbakaus/impeccable/issues/1584), [Bug] Veracode findings block our company from adopting Impeccable — 현재 닫힘)를 계기로 검토한 결과 **실제 이슈 2건**을 밝히고 수정했습니다. ① `impeccable font-fetch`가 Google Fonts CSS의 `font-weight` 값을 파일 이름으로 쓰면서 검사하지 않아 Windows에서 `--out` 밖에 파일을 쓸 수 있던 경로 문제(가중치가 숫자 또는 숫자 범위일 때만 허용), ② `impeccable live-poll`·`live-server stop`이 `.impeccable/live/server.json`의 `port`를 그대로 URL에 붙여 조작된 커밋 파일로 다른 호스트에 live 토큰을 보낼 수 있던 SSRF(포트를 1~65535 숫자로만 해석). 정적 분석기를 돌릴 때는 `tests/`·`demos/`·도구별 생성 복사본 폴더를 제외하라고 안내합니다.
- **디텍터는 "알려진 패턴"만 잡습니다.** 63개 규칙은 결정론적이지만 그만큼 한정된 목록이고, `critique`·`audit`의 판단은 에이전트의 LLM 추론입니다. 공식 문서도 "깨끗한 스캔은 이 체크들이 보고할 문제를 찾지 못했다는 뜻이고, 더 넓은 디자인 평가는 critique가 본다"고 적습니다. **접근성·성능·브랜드 일관성은 사람의 검토와 axe·Lighthouse 같은 별도 도구로 교차 검증**하세요. 렌더링 기반 규칙(대비·작은 글씨)은 URL 스캔에서만 돌고, JSX·TSX 소스 스캔은 패턴 규칙만 돕니다.
- **자동 수정은 사람이 최종 승인하는 워크플로로**: `bolder`·`overdrive` 같은 명령은 취향 의존적이고, `harden`·`adapt`·`optimize`는 코드를 실제로 바꿉니다. `PRODUCT.md`·`DESIGN.md`를 최신으로 유지해 에이전트가 기준을 갖게 하고, 의도한 예외만 `ignores`로 좁게 남기며, 커밋 전 diff 리뷰와 테스트를 거치세요. `document` 전에 기존 `DESIGN.md`가 없는 상태에서 `critique`만 돌리면 기준이 없어 평가가 흔들립니다.
- **웹 전용 기능과 네이티브의 경계**: 디텍터·라이브 모드·편집 훅·Chrome 확장은 HTML/CSS를 다루므로 **웹 전용**입니다. `PRODUCT.md`에 `ios`·`android`·`adaptive`를 적으면 `audit`·`adapt` 같은 명령이 HIG·Material 3 기준 네이티브 버전으로 바뀌지만, 훅은 해당 프로젝트를 건너뜁니다.
- **유료 Pro·Team 기능은 별도 계약입니다.** Open Source 티어는 $0에 계정이 없지만, Pro는 $20/월 구독(14일 체험은 카드 등록 필요)이고 Team은 현재 일시 중단, Enterprise는 SSO·SCIM·감사 로그·고객 키 기반 약관이 "예정"입니다. 회사 도입 시에는 ① Pro 기능(Worlds·Foundations·journeys·추가 룰·Loop·Slack)이 데이터를 어디로 보내는지, ② 카드 결제 승인, ③ 개인정보처리방침(2026-12-25 시행)·계약 조건을 별도로 확인해야 합니다.
- **라이선스 고지 유지**: Apache-2.0(Copyright 2025 Paul Bakaus)이라 상업적 사용·수정·재배포가 가능하지만 저작권·라이선스 고지와 `NOTICE.md`의 제3자 고지(ehmo `platform-design-skills` MIT, 확장 번들 폰트 Albert Sans·Alumni Sans·JetBrains Mono OFL)를 유지해야 합니다. README는 Anthropic의 `frontend-design` 스킬에서 출발했다고 밝힙니다.

## 오늘의 실무 포인트 (인사이트)

**첫째, AI 슬롭은 "모델의 문제"가 아니라 "리뷰가 없는 문제"입니다.** 지금까지는 "예쁘게 해 줘"라는 모호한 프롬프트와 사람의 눈에 의존했다면, impeccable은 그 자리를 ① **어휘**(24개 명령으로 방향 지정) ② **규칙**(63개 결정론적 디텍터) ③ **타이밍**(편집 직후 훅 + PR의 SARIF 게이트) 세 가지로 나눕니다. 특히 "훅이 없으면 누가 기억할 때만 디텍터가 돈다"는 README의 표현이 실무의 핵심입니다. 디자인 품질 게이트는 의식이 아니라 **에이전트 기본 동작 흐름에 붙어 있어야** 지켜집니다. 이 블로그에서 소개한 [VoltAgent/claude-code-skills](/claude-code-skills-directory/)가 "어떤 스킬을 쓸까"의 목록이라면, impeccable은 그 목록에서 꺼내 쓰는 대표적인 **단일 목적 스킬 + 도구**입니다.

**둘째, 금융권 사내 화면(Operate)에 붙이려면 "무료 로컬 범위"와 "통제"를 먼저 정해야 합니다.** Open Source 티어는 전부 로컬에서 돌고 계정도 없어, 사내 업무 화면의 접근성·일관성 점검에 현실적인 후보입니다. 다만 도입 전 체크리스트는 이렇습니다. ① **`PRODUCT.md`·`DESIGN.md`를 먼저 만들고**(운영·읽기 화면에서는 절제가 미덕이라고 스킬 문서가 명시), ② **훅이 모델 승인 밖에서 실행**되고 첫 편집 때 엔진을 받는다는 점을 승인·프록시 정책으로 다루며, ③ **텔레메트리·카탈로그·OpenAI 이미지 생성을 끄거나 차단**(`telemetry off`, `IMPECCABLE_OFFLINE=1`, 이미지 생성 미사용)하고, ④ **CI에는 `--sarif` + 종료 코드 규칙**으로 붙여(`|| test $? -eq 2`) 새 발견만 PR에 남깁니다. 감사·감리 관점에서는 의도한 예외를 `ignores add-value --reason`으로 근거와 함께 남기는 습관이 특히 유용합니다.

**셋째, 오픈소스는 "무료 스킬"이고 Pro는 "회사 만들어진 SaaS"라는 경계를 분명히 보세요.** ★ 131,517·기여자 76명·월 24개 엔진 릴리스·Apache-2.0이라는 규모는 매력적이지만, 릴리스 파이프라인은 2026-12-27 현재 `release` 워크플로가 Pro 룰 검증 단계에서 실패해 `4.13.22` 베타가 아직 안 나온 상태이고, Team 티어는 일시 중단, Enterprise는 "예정"입니다. 그래서 도입은 ① `npx impeccable@4.13.21`처럼 **버전 고정**, ② 훅·스크립트 사전 검토와 `docs/SECURITY-REVIEW.md`·Changelog 구독, ③ **핵심은 무료 로컬 스킬로, Pro 기능(370 Worlds·Foundations·journeys·추가 룰 20개·Loop·Slack)은 필요할 때만 14일 체험으로 검증**하는 순서가 현실적입니다. 무료의 강점은 디텍터 63개와 24개 명령이 전부 로컬에서 돈다는 점이고, 유료의 값어치는 "더 읽어 주는 룰 20개 + 카탈로그·여정·협업"에 있습니다.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요? 회사에서 상업적으로 써도 되나요?

네. **Open Source 티어는 $0 forever**이고 **Apache-2.0**(Copyright 2025 Paul Bakaus)입니다. 계정이 필요 없고 모든 디자인 명령·63개 슬롭 체크·디자인 훅·localhost 라이브 모드가 사용자 기기에서 돌아갑니다. 상업적 사용·수정·재배포가 가능하며, 저작권·라이선스 고지와 `NOTICE.md`의 제3자 고지(폰트 OFL 등)를 유지하면 됩니다. 다만 같은 회사(Renaissance Geek, Inc.)가 운영하는 유료 **Pro $20/월**(14일 무료 체험, 카드 등록 필요), Team $50/seat/월(현재 일시 중단), Enterprise(예정)가 별도로 있으며, Worlds·Foundations·journeys·렌더링 페이지용 추가 룰 20개·Taste·Loop·비공개 Slack 같은 기능은 Pro에 포함됩니다.

### Q. 어떤 코딩 도구에서 쓸 수 있나요? Cursor는요?

README 기준 **19개 도구**를 지원합니다: Claude Code, Grok Build, Codex CLI, GitHub Copilot, Devin, Replit Agent, Gemini CLI, OpenCode, Google Antigravity, Kiro, Trae, Rovo Dev, Qoder, Mistral Vibe, Pi, Hermes Agent, DeepSeek Harness, Veto, Muse. **Cursor는 `--providers=claude,codex,cursor` 인자와 `.cursor/` 폴더로 남아 있고, 저장소 `docs/HARNESSES.md`는 Grok Build를 "formerly Cursor"** 로 적습니다. Claude Code·Codex·GitHub Copilot·Grok Build·Hermes Agent·Pi·DeepSeek Harness는 디자인 훅을 지원하고, 나머지는 스킬과 명령만 설치됩니다. Claude Code는 `/impeccable`, Codex는 `$impeccable init`처럼 호출하며, Claude Code 플러그인 마켓플레이스와 VS Code Copilot 확장 경로도 있습니다.

### Q. "AI 슬롭"은 정확히 무엇을 잡나요? LLM을 쓰나요?

디텍터는 **LLM도 API 키도 쓰지 않는 63개 결정론적 규칙**입니다. Inter 폰트 남용, 보라→파랑 그라데이션, 그라데이션 텍스트(`background-clip: text`), 카드 속 카드, 색 배경 위 회색 글씨, 제목 위 둥근 정사각형 아이콘 타일, 낮은 대비, 작은 글씨, 좁은 패딩, 건너뛴 제목 단계, 디자인 시스템(`DESIGN.md`) 밖 폰트·색·반경·크기 같은 패턴을 잡습니다. 일부 규칙(대비·작은 글씨 등)은 **렌더링된 페이지**가 필요해 URL 스캔에서만 돌고, JSX·TSX 소스 스캔에는 패턴 규칙만 돕니다. `critique`·`audit`의 점수·등급 판단은 에이전트(LLM)가 맡습니다.

### Q. 디텍터를 CI 게이트로 돌리려면 어떻게 하나요?

에이전트 없이 `npx impeccable detect --sarif src/ > impeccable.sarif || test $? -eq 2` 후 `github/codeql-action/upload-sarif@v3`로 올리면 됩니다(`category: impeccable`을 주면 CodeQL과 나란히 쌓입니다). 종료 코드는 `0`=주요 발견 없음, `2`=발견 있음(성공 처리), `1`=스캔 실패입니다. GitLab은 `--gitlab` 결과를 Code Quality 아티팩트로 올리고, 단순 애노테이션은 `--github`, JSON은 `--json`을 씁니다. 렌더링 기반 규칙까지 잡으려면 로컬 서버 URL도 `npx impeccable detect http://localhost:3000`처럼 함께 스캔하고, 모바일은 `--viewport 390x844`를 붙입니다.

### Q. 텔레메트리나 데이터는 어디로 가나요? 사내망에서 쓸 수 있나요?

새 디자인을 시작할 때 `impeccable.style` 카탈로그에서 시각 방향을 가져오고, 텔레메트리가 켜져 있으면 **어떤 방향이 보였고 골랐는지만 익명으로 기록**합니다. README는 프로젝트 이름·파일·코드·`PRODUCT.md`는 절대 보내지 않는다고 밝힙니다. `npx impeccable telemetry off`, `DO_NOT_TRACK=1`, `.impeccable/config.json`의 `"telemetry": false`로 끄고, 업데이트 확인은 `IMPECCABLE_NO_UPDATE_CHECK=1`, 모든 네트워크 가져오기는 `IMPECCABLE_OFFLINE=1`로 끕니다. 이미지 생성을 켰을 때만 `api.openai.com`으로 요청이 갑니다(`OPENAI_BASE_URL`로 변경 가능). 엔진이 띄우는 서버는 전부 `127.0.0.1`에만 바인딩합니다.

### Q. 마음에 안 들거나, 회사 규칙상 예외를 둬야 하면? 버전은 어떻게 고정하나요?

`bolder`·`overdrive`처럼 취향이 갈리는 명령은 결과를 보고 조건을 바꾸며 쓰면 됩니다. 브랜드 폰트처럼 일부러 쓰는 값은 `npx impeccable ignores add-value overused-font Inter --reason "Brand font"`로 값 단위 예외를 두고, 파일 하나만 빼려면 `<!-- impeccable-disable overused-font: exported brand doc -->` 주석을 씁니다. 더 이상 맞지 않는 예외 주석은 `--report-unused-ignores`로 찾습니다. 엔진·스킬 릴리스는 빠릅니다(`engine-v0.1.57`, 12월에만 24개) — CI와 설치 스크립트는 `npx impeccable@4.13.21`처럼 버전을 고정하고, `npx impeccable update`·`/impeccable doctor`·Changelog로 업데이트를 점검하세요. 현재 `skill-v4.13.22` 베타는 release 워크플로 실패로 미공개이고 npm `latest`·`beta`는 `4.13.21`입니다.

## 공식 링크 모음

- GitHub 저장소: [https://github.com/pbakaus/impeccable](https://github.com/pbakaus/impeccable) · [Issues](https://github.com/pbakaus/impeccable/issues) · [Releases](https://github.com/pbakaus/impeccable/releases) · [Releases 태그 engine-v0.1.57](https://github.com/pbakaus/impeccable/releases/tag/engine-v0.1.57) · [Actions](https://github.com/pbakaus/impeccable/actions) · [LICENSE(Apache-2.0)](https://github.com/pbakaus/impeccable/blob/main/LICENSE) · [NOTICE.md](https://github.com/pbakaus/impeccable/blob/main/NOTICE.md)
- 공식 사이트·문서: [impeccable.style](https://impeccable.style) · [Docs(명령·워크플로 문서)](https://impeccable.style/docs) · [컨텍스트 파일(PRODUCT.md·DESIGN.md)](https://impeccable.style/docs/context) · [새로 만들기](https://impeccable.style/docs/new-work) · [자동 디자인 체크(훅)](https://impeccable.style/docs/hooks) · [디텍터 스캔](https://impeccable.style/docs/detector) · [설정과 무시](https://impeccable.style/docs/config) · [설치 문제 고치기(doctor)](https://impeccable.style/docs/doctor) · [라이브 반복 튜토리얼](https://impeccable.style/tutorials/iterate-live) · [Slop 카탈로그](https://impeccable.style/slop) · [Neo Mirai 케이스 스터디](https://impeccable.style/cases/neo-mirai) · [Changelog](https://impeccable.style/changelog) · [Pricing](https://impeccable.style/pricing) · [개인정보처리방침](https://impeccable.style/privacy)
- 저장소 문서(소스): [README.md](https://github.com/pbakaus/impeccable/blob/main/README.md) · [docs/HARNESSES.md(도구별 지원·훅 표)](https://github.com/pbakaus/impeccable/blob/main/docs/HARNESSES.md) · [docs/ENGINE.md(Rust 엔진 구조)](https://github.com/pbakaus/impeccable/blob/main/docs/ENGINE.md) · [docs/SECURITY-REVIEW.md(보안 검토 노트)](https://github.com/pbakaus/impeccable/blob/main/docs/SECURITY-REVIEW.md) · [docs/VSCODE-EXTENSION.md](https://github.com/pbakaus/impeccable/blob/main/docs/VSCODE-EXTENSION.md) · [skill/SKILL.src.md](https://github.com/pbakaus/impeccable/blob/main/skill/SKILL.src.md) · [Cargo.toml(엔진 워크스페이스)](https://github.com/pbakaus/impeccable/blob/main/Cargo.toml)
- 설치·배포: [npm `impeccable`](https://www.npmjs.com/package/impeccable) · [Chrome 확장(Chrome Web Store)](https://chromewebstore.google.com/detail/impeccable/bdkgmiklpdmaojlpflclinlofgjfpabf) · [VS Code Copilot 확장](https://marketplace.visualstudio.com/items?itemName=renaissance-geek.impeccable) · [Claude Code 플러그인 설치 안내(README)](https://github.com/pbakaus/impeccable#installation) · [릴리스 `skill-v4.13.21`(beta)](https://github.com/pbakaus/impeccable/releases/tag/skill-v4.13.21) · [릴리스 `cli-v4.13.21`(beta)](https://github.com/pbakaus/impeccable/releases/tag/cli-v4.13.21) · [릴리스 `ext-v1.5.7`](https://github.com/pbakaus/impeccable/releases/tag/ext-v1.5.7) · [릴리스 `loop-v0.3.3`](https://github.com/pbakaus/impeccable/releases/tag/loop-v0.3.3)
- CI 실행·이슈: [CI run 52072905704(success)](https://github.com/pbakaus/impeccable/actions/runs/52072905704) · [release run 52091101030(failure)](https://github.com/pbakaus/impeccable/actions/runs/52091101030) · [Sync Generated Provider Output run 52093559288(success)](https://github.com/pbakaus/impeccable/actions/runs/52093559288) · [이슈 #1584(Veracode 173건 보고, 닫힘)](https://github.com/pbakaus/impeccable/issues/1584) · [Anthropic frontend-design 스킬(출발점)](https://github.com/anthropics/skills/tree/main/skills/frontend-design) · [제3자 고지 원본 ehmo/platform-design-skills](https://github.com/ehmo/platform-design-skills) · [제작자 사이트 Paul Bakaus](https://www.paulbakaus.com) · [제작자 X @pbakaus](https://x.com/pbakaus)

> 기준: 저장소 메타데이터(별 **131,517** · 포크 **8,055** · 구독자 219 · `open_issues_count` 68 = 열린 이슈 38 + 열린 PR 30 · 닫힌 이슈 618 · 닫힌 PR 1,674(병합 1,448) · 기여자 API 76명(익명 포함 81명) · 생성 2025-11-16 10:52 KST · `pushed_at` 2026-12-27 19:16 KST · 최신 커밋 `6e77654` · 기본 브랜치 `main` · 저장소 크기 약 1.01GB · 주제 태그 5개 · Apache-2.0)는 **2026-12-27 23:00 KST GitHub API** 조회 값입니다. 릴리스 217개(engine 57개, 12월 24개)와 `engine-v0.1.57`·`skill-v4.13.21`·`cli-v4.13.21`·`ext-v1.5.7`·`loop-v0.3.3` 노트, npm registry(`impeccable` 4.13.21), Actions 실행 3건도 같은 시각 조회했습니다. 기능·명령·요금·제약은 같은 날 저장소 `README.md`, `docs/ENGINE.md`, `docs/HARNESSES.md`, `docs/SECURITY-REVIEW.md`, `NOTICE.md`, `LICENSE`, `Cargo.toml`, `skill/SKILL.src.md`와 공식 사이트 `impeccable.style`의 `/docs`·`/docs/hooks`·`/docs/detector`·`/docs/config`·`/pricing`·`/slop`·`/privacy`를 확인해 정리했습니다. 수치와 기능은 이후 바뀔 수 있습니다.
