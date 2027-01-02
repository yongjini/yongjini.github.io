---
layout: post
title: "[오픈소스 추천] Agent Sprite Forge — 프롬프트 한 줄로 픽셀 캐릭터·모션·맵·브라우저 게임까지 만드는 2D 게임 아트 에이전트 스킬 (★ 8.9k · MIT · v1.1.2)"
description: "프롬프트 한 줄로 픽셀 캐릭터·공격 모션·회전 물체·맵·브라우저에서 플레이하는 HTML 게임까지 만드는 2D 게임 아트 에이전트 스킬. AI 4종 조합 비교(Codex·Grok·Claude Code), 설치법, 한계와 주의점까지 정리합니다."
date: 2026-12-28 06:24:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "AgentSpriteForge", "게임개발", "픽셀아트", "ClaudeCode", "AgentSkills"]
image:
  path: /images/agent-sprite-forge-banner.png
  alt: "Agent Sprite Forge 대표 배너 — 모루 위에서 픽셀 스프라이트를 망치로 두드리는 대장장이 로봇과 'agent-sprite-forge / Agent Skills for turning prompts into 2D GIFs & sprite sheets' 문구"
permalink: /agent-sprite-forge-2d-game-art-skills/
---

게임을 하나 만들려면 그림이 필요합니다. 주인공 한 명의 서 있는 그림에서 시작해 걷기·달리기·공격·피격 동작이 붙고, 상자가 열리고 부서지는 모습과 맵 위를 여덟 방향으로 걷는 캐릭터, 그리고 직접 걸어 다닐 수 있는 화면까지 이어집니다. 보통은 이 과정이 **그림 그리는 사람과 엔진 작업자의 왕복**으로 몇 주가 걸립니다. [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)(이하 ASF)는 이 왕복을 **AI 코딩 에이전트가 스스로 처리하게 만드는 스킬 모음**입니다. 이미 쓰고 있는 Claude Code·Codex·Grok·Antigravity에 스킬로 설치하면, "겨울 항구 마을에서 우산 든 소년이 달리는 횡스크롤을 만들어 줘" 같은 한 문장에서 시작해 **브라우저에서 바로 플레이되는 HTML 파일 하나**까지 나옵니다.

저장소 소개문은 이렇게 한 줄입니다. "Agent skills that turn a request into 2D game art: characters, moves, maps, and now whole games you can play in the browser." 2026-04-24에 공개돼 2026-12-28 기준 별(★) **8,863개**를 모았고, MIT 라이선스에 주 언어는 Python입니다. **API 키 없이 이미 로그인한 AI 구독 CLI(Codex·Antigravity·Grok)로 그림을 그리고**, 원하면 API 키(OpenAI·Gemini·xAI·BytePlus·fal.ai)를 따로 붙일 수도 있습니다. 한국어 README(`README.ko.md`)도 제공됩니다.

> **이미지 안내**: 맨 위 배너는 저장소 README의 공식 배너(`src/banner.png`, 2172×724)입니다. 블로그 대표 이미지 칸(40:21 ≈ 1.905:1)에서 좌우가 잘리지 않도록 원본 위아래에 배너 가장자리의 어두운 남색 배경(약 `rgb(1,11,24)`)을 이어 붙여 **2172×1140(40:21)** 으로 맞췄고, 그림 내용은 원본 그대로입니다. 모루 위에서 픽셀 스프라이트를 망치로 두드리는 대장장이 로봇과 **agent-sprite-forge** 로고, "Agent Skills for turning prompts into 2D GIFs & sprite sheets" 문구가 보입니다. GitHub OpenGraph 카드(별도로 확인한 1200×600 스냅샷)에는 `Contributors 2 · Issues 11 · Stars 9k · Forks 816`이 찍혀 있는데, 아래 표의 API 실측값과 조금 다릅니다(차이는 표 아래에서 설명).

## 3줄 핵심 요약

- **AI가 그리고, 도구가 재고 고친다**: Claude Code·Codex·Grok·Antigravity에서 쓰는 **2D 게임 아트 스킬 5종**(`generate2dsprite`, `video2dsprite`, `generate2dmap`, `generate2dmedia`, `codeart2d`). 말로 키 드로잉을 받아 동작을 만들고(`painted_motion.py`), 한 그림을 **32방향 회전·조명·파괴 물체**로(`solid_forms.py`), **8방향 이동 캐릭터**로(`eight_ways.py`), 탑다운·횡스크롤·HD-2D **단일 HTML 플레이 페이지**로 만들고, 픽셀 격자·팔레트·타이밍·발 미끄러짐을 결정론적 Python 도구로 검사합니다.
- **구독 하나면 시작, 추천은 Claude Code + Codex + Grok**: API 키 없이 기존 Codex/Antigravity/Grok CLI 구독으로 동작합니다. 저자 비교(2026-12-27, 같은 51×90 픽셀 스프라이트에 발차기+달리기)에서 Codex 단독 13분·그림 6장, Grok 단독 22분·클립 3개, Claude Code+Codex 101분·그림 12장, **Claude Code+Codex+Grok 65분·그림 13장+클립 2개**였습니다. 한 번씩만 돌린 결과라 "순위"가 아니라 "할 수 있는 것"의 시연입니다.
- **아직 Windows 11 한 대에서만 검증**: 개발·측정이 Windows 11 + RTX 4090 + Chrome/Edge 기준이고 Linux·macOS·Safari·실제 폰은 시험하지 않았습니다. 수치 QA는 해부·동일성·모션 품질을 승인하지 않으므로 **손과 얼굴은 매 컷 확대해 직접 봐야 하고**, 플레이 페이지는 엔진 프로젝트가 아닌 웹 페이지(단일 HTML 14~21MB)입니다. 최신은 **`v1.1.2`**(2026-12-28 01:57 KST)입니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) (기본 브랜치 `main` · 2026-04-24 05:52 KST 생성 · 저장소 크기 약 154MiB · GitHub 주제 태그 9개: `agent-skills`, `antigravity`, `claude-code`, `codex`, `gemini`, `grok`, `grok-build`, `pixel-art`, `sprite-generator`) |
| 별 · 포크 · 이슈/PR | ★ **8,863** · 포크 **816** · 열린 이슈 **11** · 열린 PR **14**(합계 `open_issues_count` 25) · 닫힌 이슈 2 · 닫힌 PR 2(병합 1) · 구독자 28 · 기여자 API **1명**(`0x0funky`, 커밋 309개) — 2026-12-28 06:30 KST GitHub API 조회 기준 |
| 최신 버전 | **`v1.1.2`** — 2026-12-28 01:57 KST 게시("What each AI can do, and a README one can read") · 직전 `v1.1.1`(12-27 23:30 KST, "Whole moves with Grok alone") · `v1.1.0`(12-27 19:21 KST, "Moves from words, things that turn, eight directions") · `v1.0.2`(12-26 10:13 KST) · `v1.0.1`(12-25 23:20 KST) · `v1.0.0`(12-24 15:23 KST) · 릴리스 누적 9개(`v0.4.0` 10-06 → `v1.1.2`) · Claude Code 플러그인 버전 `1.1.2` |
| 최근 푸시 | 2026-12-28 01:57 KST(`pushed_at` `2026-12-27T16:57:19Z`) · `main` 최신 커밋 `6b4e565` "ASF 1.1.2: a README one can read, and what each AI can do"(12-28 01:56 KST) |
| 언어 · 라이선스 | **Python**(에이전트 스킬 `SKILL.md` + 결정론적 Python 처리 스크립트, 일부 JS 런타임·node 테스트) · **MIT**(© 2026 0x0funky — 저장소 코드·문서에 적용, **생성물에는 적용되지 않음**) |
| 요구 사양 | Python 3.10+ · `numpy>=1.26`, `Pillow>=10.1`, `scipy>=1.11` · 영상·스프라이트 세트는 **ffmpeg 5.1+**(libvpx-vp9·libx264) · HD-2D 전투·횡스크롤은 **Blender 4.2+**(무료) · 플레이 페이지 검사·촬영은 Chrome/Edge/Chromium · 선택: node 22, codeart2d SVG용 `resvg-py>=0.5,<0.6` |
| 지원 호스트 | Claude Code(플러그인 `agent-sprite-forge@agent-sprite-forge`) · Codex(`--host codex`) · Grok(`--host grok`) · Antigravity CLI 1.5.16+(`--host agents`) |
| 문서 | [README.ko.md](https://github.com/0x0funky/agent-sprite-forge/blob/main/README.ko.md) · [docs/which-ai.md](https://github.com/0x0funky/agent-sprite-forge/blob/main/docs/which-ai.md) · [docs/tools.md](https://github.com/0x0funky/agent-sprite-forge/blob/main/docs/tools.md) · [docs/prompts.md](https://github.com/0x0funky/agent-sprite-forge/blob/main/docs/prompts.md) · [docs/known-limitations.md](https://github.com/0x0funky/agent-sprite-forge/blob/main/docs/known-limitations.md) |

> **숫자 이야기**: API의 `open_issues_count` **25**는 이슈 25개가 아니라 **열린 이슈 11 + 열린 PR 14**입니다. GitHub OpenGraph 카드의 `Issues 11`은 열린 이슈 수와 일치하고, `Stars 9k`는 8,863의 반올림, `Forks 816`은 API와 같습니다. `Contributors 2`는 카드가 셈한 값인데 API 기여자 목록(익명 포함)에는 **`0x0funky` 1명(커밋 309개)**만 나옵니다. 릴리스는 2026-12-24 15:23 KST `v1.0.0` 이후 **나흘 사이에 6개**(`v1.0.1`, `v1.0.2`, `v1.1.0`, `v1.1.1`, `v1.1.2`)가 나올 만큼 갱신이 빠르므로, 도입할 때는 버전을 고정하고 발행 직전 값도 다시 확인하는 편이 안전합니다.

## 프로젝트 소개: ASF는 무엇을 만들어 주는가?

ASF는 자체 모델이나 엔진이 아니라 **"에이전트에게 주는 절차서(`SKILL.md`) + 그 절차를 실행하는 Python 도구"** 묶음입니다. 그림 자체는 이미 로그인된 Codex·Grok·Antigravity CLI(또는 설정한 API 키)가 그리고, ASF의 도구가 결과를 **픽셀 격자·팔레트·크기·타이밍·발 위치** 기준으로 측정하고, 잘못된 한 컷만 다시 그리게 합니다. README가 설명하는 작업 순서는 네 단계입니다.

1. **원하는 것을 말합니다** — 빠진 것은 에이전트가 묻고 크기·시점·동작을 정합니다.
2. **AI가 그립니다** — 이미 쓰고 있는 AI면 되고, 첫 그림을 승인해야 다음으로 넘어갑니다.
3. **도구가 재고 고칩니다** — 배경, 픽셀 격자, 크기, 색, 타이밍, 미끄러지면 안 되는 발을 검사합니다. 다시 그리는 것은 잘못된 한 컷뿐입니다.
4. **엔진에서 쓸 파일이 나옵니다** — 타이밍이 담긴 PNG 프레임·시트, Aseprite, Godot 4, 웹용 WebM(알파)·MP4, 맵은 Tiled·LDtk, 플레이 페이지는 HTML 파일 하나입니다.

### 들어 있는 스킬 5종

| 스킬 | 하는 일 | 주요 출력 |
| :--- | :--- | :--- |
| **`generate2dsprite`** | 마스터 원화, 캐릭터·크리처·소품·아이콘·FX, 시트, **말에서 만드는 동작**(`painted_motion.py`), **회전·조명·파괴 물체**(`solid_forms.py`), **8방향 캐릭터**(`eight_ways.py`), 픽셀 룩, 픽셀 편집 | `master.json`, 픽셀 격자에 정합된 프레임, 60Hz 틱·이벤트가 담긴 클립(`clips.json`), 팔레트, QA, Aseprite/Godot 내보내기 |
| **`video2dsprite`** | 마스터 원화 하나에서 대기·걷기·달리기·공격·점프·피격을 **영상 클립 하나씩**으로 만들기(`sprite_set.py`), 또는 넘긴 클립 하나 처리 | 소프트 매트·정합·루프·리타임된 프레임, `animation.json` 3.0, WebM 알파, MP4, PNG 대체본 |
| **`generate2dmap`** | 탑다운·횡스크롤 맵, 타일, 소품 키트, 패럴랙스, HD-2D 플레이트, **살아있는 맵**(`top_down.py`), **횡스크롤 레벨**(`side_view.py`), **HD-2D 보스전**(`hd2d_stage.py`·`hd2d_page.py`) | `map_bundle.v2`, 충돌·길찾기 검사, Tiled 1.10/Godot 4.3+/LDtk 1.5.3 내보내기, 단일 HTML 플레이 페이지 |
| **`generate2dmedia`** | 모든 이미지·클립 생성 경로(`route_media.py`): API 5개 제공사, 로컬 Codex/Antigravity/Grok CLI, 능력 점검(`forge_doctor.py`) | 영수증, `.forge/ledger.jsonl` 원장, 경로 증명 |
| **`codeart2d`** | 코드로 그리는 픽셀 스프라이트·플랫 벡터·FX·오토타일·레이아웃·패럴랙스 — **마지막 수단**(다른 경로가 없을 때 또는 요청 시) | 정확한 팔레트의 프레임·클립, `fx.v1` 런타임, 이음매 검증 타일셋, 플레이 가능 번들 |

> 다섯 스킬 폴더는 서로의 스크립트를 상대 경로로 부르므로 **함께 설치**해야 합니다. `generate2dmedia`의 경로 우선순위는 ① 설정한 API 키 → ② 로컬 CLI(Codex `image_gen` → Antigravity → Grok) → ③ 코드 아트(`codeart2d`, `no-route`일 때만) 순입니다.

### 만들 수 있는 것 (README 기준)

- **말로 만드는 동작** — 무슨 일이 일어나는지 말하면 이미지 모델이 키 드로잉 6장과 그 사이 그림을 그립니다. 영상도 뼈대도 쓰지 않습니다(v1.1.0). 예: 여우 검객의 도약 13컷(화면에는 7컷), 네 발 달린 돌사자 걷기·발굽질 17장.
- **돌고, 빛을 받고, 부서지는 물건** — 그림 한 장이 **32개 방향**과 조각 더미가 됩니다. 노멀 맵까지 뽑고, 브라우저에서 돌리고 등불을 옮겨 보는 페이지도 만듭니다(수레·우물·보트·우체통·대포 등).
- **여덟 방향 이동 캐릭터** — 탑다운 맵용 작은 캐릭터의 서 있기·걷기. 다섯 면을 그리고 세 면은 좌우 반전하며, 머리와 얼굴은 모든 컷에서 같게 유지합니다.
- **살아 움직이는 맵과 플레이 가능한 게임(v1.0)** — **HD-2D 보스전**, **진짜 깊이가 있는 횡스크롤**, **바람·물·등불이 있는 탑다운 맵**. 각각 **HTML 파일 하나**(14~21MB)로 열어서 바로 플레이합니다. 저자들이 만든 예시는 여우 검객 대 석등 거인(HD-2D), 비 오는 밤 항구 거리의 우산 쓴 배달 소년, 풀숲이 갈라지는 꼬마 화가의 마을입니다.
- **원화 한 장 → 동작 세트** — 한 장을 승인하면 대기·걷기·달리기·공격·점프·피격이 클립 하나씩 이어집니다. HD도 픽셀도 됩니다.
- **AI 그림을 진짜 픽셀로** — 같은 격자에 맞춘 1x 스프라이트. 좋아하는 그림 한 장의 화풍을 따라가거나, 평면·무테(hibit) 스타일로도 만듭니다.
- **그 밖에** — 충돌 정보가 있는 맵(Tiled·Godot 4·LDtk 내보내기), 아이콘, 소품, 이펙트, 패럴랙스, 오토타일.

### v1.1에서 달라진 점 (요청 → 이전 → 지금)

| 요청 | 이전 | 지금 |
| :--- | :--- | :--- |
| 공격·도약 | 영상 클립을 만들고 찢어진 프레임을 다시 그림 | **말에서 키 드로잉 6장 → 사이 그림**, 클립 불필요 |
| 네 발 달린 괴물 | 클립이 다리를 처리하는 대로 | 그리는 동안 다리마다 신호색을 칠해 가까운 다리·먼 다리가 바뀌지 않음 |
| 수레·우물·상자 | 한쪽 면 그림 하나 | 한 그림에서 **32면**, 게임 조명, 조각으로 부서짐 |
| 맵 위 캐릭터 | 앞·뒤·옆 | **8방향**, 살아있는 맵에 한 줄로 배치 |

다만 **동작 세트 전체를 만들 때는 여전히 "한 동작에 클립 하나"가 기본값**이고, Grok만 있는 사용자에게도 그것이 방법입니다. 저자 시험에서 Grok은 회전 물체·8방향용 입체 형태 그림을 따라오지 못했습니다.

## 어디에 쓰면 좋을까? (주요 활용처)

1. **인디 게임·게임잼·해커톤 프로토타입** — 주인공 원화 한 장에서 `idle`·`run`·`attack`·`hurt` 세트를 뽑아 Godot 4나 Aseprite로 내보내거나, 바로 플레이되는 HTML 한 장으로 시연합니다. 사내 해커톤·교육용 게임 제작 실습에도 그림 저작권·일정 부담을 크게 줄입니다.
2. **픽셀 캐릭터·보스·NPC 제작** — 측면 뷰 마스터 원화를 3가지 시안으로 받아 하나를 고르고, 키 드로잉 기반 동작(사람·늑대·돌사자, 57~98행 크기)이나 8방향 이동 세트로 확장합니다. 손과 얼굴만 사람이 확대해 검수하는 흐름입니다.
3. **RPG·탑다운 게임의 소품과 회전 물체** — 상자·수레·우물·대포처럼 열리고, 돌고, 부서지는 오브젝트를 32방향 + 조각 + 노멀 맵으로 만들어 게임의 등불에 따라 밝기가 변하게 합니다.
4. **브라우저에서 바로 도는 데모·교육 콘텐츠** — HD-2D 보스전, 깊이 있는 횡스크롤, 살아있는 탑다운 맵을 **HTML 파일 하나**로 만들어 링크 하나로 공유합니다. 설치·엔진·빌드 도구가 필요 없습니다.
5. **마케팅·콘텐츠용 소재** — 캐릭터·아이콘·이펙트·패럴랙스 배경·맵 타일을 짧은 시간에 대량으로 만들고, 픽셀 룩(`pixel_look.py`)으로 브랜드 그림의 화풍에 맞춥니다.
6. **기존 에이전트 워크플로에 "그림 담당" 추가** — `generate2dmedia`가 기존 구독 CLI를 그림 경로로 씁니다. 개발·보안 업무의 문서·다이어그램·교육 자료에 필요한 일러스트를 코드 아트(`codeart2d`)나 CLI 경로로 뽑는 데도 쓸 수 있습니다. 단, 사내망·계정 정책상 외부 모델로 회사 자료를 보내도 되는지 먼저 확인해야 합니다.

## AI 조합별 역할과 비교

ASF는 **지휘(계획·선택·검사·수정)**와 **그림**이라는 두 역할을 나눠 봅니다. 어떤 구독은 둘 다 되고, 어떤 것은 하나만 됩니다. 저자들은 가이드만 쥐여 준 새 에이전트에게 같은 일을 맡겨 결과를 비교했습니다(2026-12-27, Windows PC 1대, 에이전트마다 한 번씩).

### 어떤 AI가 무엇을 하나

| 가진 AI | 할 수 있는 것 | 옆에 필요한 것 |
| :--- | :--- | :--- |
| **Codex** | 지휘 + 그림: 정지 원화, 픽셀 캐릭터 동작, 회전 물체, 8방향, 맵 | 자체 영상 모델이 없어 **HD 캐릭터 동작은 클립으로** — Grok 또는 xAI 키 추가 |
| **Grok** | 지휘 + 그림 + 영상: 정지 원화, 맵, 클립에서 뽑는 동작 | 회전 물체·8방향은 Codex나 Antigravity를 화가로 (Grok은 입체 형태 그림을 못 따라옴) |
| **Antigravity** | 지휘 + 그림 | 영상 모델 없음. 그림 허용량 확인 먼저 — 저자들 사례에서는 그림 2장 뒤 허용량이 소진됨 |
| **Claude Code** | 지휘: 계획·선택·검사·수정. 비교 실험 모두에서 가장 오래 걸렸고 가장 많이 고침 | **그림을 못 그려서** 같은 PC에서 Codex·Grok·Antigravity CLI에 로그인하거나 API 키를 설정해야 함 |

### 같은 캐릭터, 같은 요청 — 네 조합 비교

완성된 51×90 픽셀 스프라이트 하나에 "날아차기와 달리기"를 요청했습니다.

| 조합 | 쓴 재료 | 전체 시간 | 발차기 | 달리기 | 약점(저자 기록) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Codex** (GPT-6.3 Astra) | 그림 6장 | 13분 | 16컷 · 0.93초 | 12컷 · 0.53초 | 착지 한 컷에서 땋은 머리 끝이 잘림, 허리띠가 급하게 돎 |
| **Grok** (Grok 4.7) | 클립 3개(1개 미사용) | 22분 | 8컷 · 0.72초 | 6컷 · 0.50초 | 컷이 적어 덜 매끄러움, 공중에서 주먹이 얼굴에 붙음 |
| **Claude Code + Codex** | 그림 12장(1장 반려) | 101분 | 13컷 · 0.98초 | 12컷 · 0.60초 | 발차기 첫·끝 스텝에서 가까운 팔뚝이 꺾여 보임 |
| **Claude Code + Codex + Grok** (추천) | 그림 13장 + 클립 2개 | 65분 | 16컷 · 1.12초 | 10컷 · 0.50초 | 내려올 때 팔꿈치가 튀어나옴, 달리기 2컷에서 팔·다리가 거의 가려짐 |
| **Antigravity** (Gemini 4 Neon) | 다른 로봇으로 시험: 그림 2장 | 23분 | — | — | 그림 2장 뒤 허용량 소진 → 키 드로잉 사이 그림을 못 넣음 |

같은 실험에서 **Codex·Grok 각각 한 문장**만으로 수달 나무꾼을 만들게 한 결과도 있습니다. Codex는 13분에 그림 2장으로 85×70 픽셀 수달과 도끼질 12컷(1.08초)을, Grok은 30분에 그림 6장과 클립 1개로 65×69 픽셀 수달과 도끼질 9컷(0.88초)을 만들었습니다. v1.1의 새 방식 세 가지도 Codex 단독으로 시험했습니다(마녀와 빗자루 13컷·11분, 배 대포 32면·16조각·6분, 우주비행사 8방향·그림 6장·8분).

### 추천 조합은 이렇게 일합니다

Claude Code가 지휘하고, Grok이 움직임을 보여 주고, Codex가 매 컷을 그립니다.

1. **Grok이 완성된 스프라이트를 영상으로 만듭니다** — 몸이 어떻게 움직이는지는 알지만 빠른 순간은 찢어집니다.
2. **Claude가 순간을 고르고** 스프라이트의 도트에 맞춘 밑그림(rough)을 만듭니다. 두 다리를 보라·분홍으로 염색해 섞이지 않게 합니다.
3. **Codex가 밑그림을 깨끗하게 그립니다** — 한 시트에 두 컷씩.
4. **Claude가 조립합니다** — 원래 색을 되돌리고, 스프라이트의 얼굴을 모든 컷에 넣고, 발을 땅에 세우고, 컷마다 시간을 붙입니다.

클립의 도트는 결과물에 하나도 남지 않습니다. 저자 표현으로 "주인공 하나에는 쓸 만하고, 그 밖에는 구독 하나로 충분"하며, 이 조합을 쓰려면 같은 컴퓨터에서 Codex·Grok CLI에 로그인한 뒤 Claude Code에 이렇게 말합니다.

```text
Use $video2dsprite and $generate2dsprite on my finished sprite hero.png: [the move, from the
wind-up to the way back to standing]. Take the movement from a Grok clip, then have Codex paint
every drawing clean on the sprite's own dots. Show me the frames you chose before you paint.
```

## 어떻게 쓰는지 (설치와 프롬프트 예시)

### 1) Claude Code — 플러그인으로 설치

```bash
claude plugin marketplace add 0x0funky/agent-sprite-forge --sparse .claude-plugin skills
claude plugin install agent-sprite-forge@agent-sprite-forge
python -m pip install "numpy>=1.26" "Pillow>=10.1" "scipy>=1.11"
```

`--sparse`는 플러그인 매니페스트와 `skills/`만 받고 쇼케이스 미디어는 받지 않습니다. 저장소 전체는 약 **154MiB**라, 이 글을 쓰는 리눅스 작업 환경에서 얕은 전체 클론을 시도했더니 HTTP 413으로 거절당했고 README·문서는 GitHub API로 읽었습니다. 전체 클론이 부담스러우면 `--sparse` 경로를 쓰는 편이 가볍습니다.

### 2) Codex · Grok · Antigravity — 클론 후 스킬 설치

```bash
git clone https://github.com/0x0funky/agent-sprite-forge.git
cd agent-sprite-forge
python -m pip install -r requirements.txt
python tools/install_skills.py --apply --host codex     # Grok: --host grok
                                                        # Antigravity CLI 1.5.16+: --host agents
python tools/install_skills.py --check --host codex     # 나중에 설치본과 차이(드리프트) 확인
```

- `--apply`는 기존에 설치된 스킬 폴더를 백업한 뒤 교체하고 sha256 매니페스트를 씁니다. 실패하면 이전 폴더를 되돌리고 매니페스트를 쓰지 않습니다.
- 프로젝트 하나에만 설치하려면 `--dest <프로젝트>/.agents/skills`(또는 `.claude/skills`), 일부 스킬만 고르려면 `--skills generate2dsprite,generate2dmap`을 붙입니다.
- 설치 후 **새 에이전트 세션**을 열어야 스킬이 로드됩니다. 영상을 쓰려면 `ffmpeg 5.1+`가 `PATH`에 있어야 합니다.

### 3) 선택 — API 키와 지출 한도

API 키는 환경변수 또는 사용자 설정 파일에서만 읽고(프로젝트 안의 파일은 읽지 않음), 키가 있으면 **API가 로컬 CLI보다 먼저** 호출됩니다.

| 시스템 | 설정 파일 |
| :--- | :--- |
| Windows | `%APPDATA%\agent-sprite-forge\config.json` |
| macOS · Linux | `~/.config/agent-sprite-forge/config.json` (또는 `$XDG_CONFIG_HOME/agent-sprite-forge/config.json`) |

환경변수 이름은 제공사별로 `OPENAI_API_KEY`, `GOOGLE_API_KEY`(또는 `GEMINI_API_KEY`), `XAI_API_KEY`, `ARK_API_KEY`(BytePlus), `FAL_KEY`입니다. 모든 호출은 `<프로젝트>/.forge/ledger.jsonl`에 추정 비용·작업 ID·sha256으로 기록됩니다. **기본 지출 상한은 없고** `--budget-usd`, `--max-calls`, `FORGE_MAX_PAID_REQUESTS`, `FORGE_SESSION_IMAGES`/`FORGE_SESSION_VIDEOS`를 직접 걸어야 생깁니다. macOS·Linux에서는 설정 파일을 `chmod 600`으로 두세요.

### 4) 프롬프트 예시 (README 원문)

대괄호를 내 세계로 바꾸면 되고, 빠진 것은 에이전트가 묻습니다.

```text
Use $generate2dsprite to make a master still of [who] for a 2D [kind of game], side view, facing
right. Show me three takes. Then use $video2dsprite to turn the one I approve into idle, run,
attack and hurt, and export it for Godot.
```

```text
Use $generate2dsprite on my finished sprite hero.png and let the image model design an attack
from key drawings, no video clip: [what happens, from the wind-up to the way back to standing,
and what each hand does]. Show me the six key drawings before you go on.
```

```text
Use $generate2dmap to make a living map from above that I can walk through in the browser: [a
place], [when], made of [two or three materials]. Only there one finds [three things].
```

```text
Use $generate2dmap to make an HD-2D boss battle I can play in the browser: [who] against [what],
in [where and when]. [Which parts of it] can break off, and then it fights in another way. First
show me four manners to choose from.
```

`docs/prompts.md`에는 회전 물체, 8방향 캐릭터, 픽셀 룩, 맵, 게임 전체를 만드는 프롬프트가 더 있습니다.

### 5) 결과물을 어디에서 쓰나

- **스프라이트** — PNG 프레임·시트 + 타이밍, `clips.json`(60Hz 틱·이벤트·전환·히트스톱), Aseprite JSON, Godot 4 `SpriteFrames`/`AnimatedSprite3D`, WebM 알파, MP4.
- **맵** — `map_bundle.v2`, 충돌·길찾기 검사(`map_nav.py`), Tiled 1.10, Godot 4.3+, LDtk 1.5.3, 단일 HTML 미리보기. 탑다운 살아있는 맵은 게임용 데이터로도 내보냅니다.
- **플레이 페이지** — HTML 파일 하나와 같은 화면을 녹화한 영상. 브라우저에서 열면 바로 걷고 싸웁니다.

## 사용 시 꼭 챙길 주의사항 · 한계

- **손과 얼굴은 사람이 확대해 봐야 합니다.** 수치 QA는 해부·동일성·모션 품질·매력을 승인하지 않습니다(모든 QA 기록의 `notProven` 항목). 저자 시험에서 경비 자세의 키 드로잉 사이 6컷 중 3컷이 손잡이를 놓고 있었고, 여우 소녀 도약 컷 하나에는 손이 세 개 있었습니다. 도구는 미끄러지는 발·떨림·크기 오류·없거나 두 번 그려진 팔다리를 숫자로 알려 줄 뿐입니다.
- **검증 범위가 Windows 11 한 대입니다.** 개발과 모든 측정이 Windows 11(Python 3.13, numpy 2.5, Pillow 12.3, scipy 1.18, ffmpeg 8.0.1, node 22)에서 이뤄졌고, 플레이 페이지는 RTX 4090 + Chrome/Edge에서 시험했습니다. **Linux·macOS, Pillow 10.1/numpy 1.26 하한은 실행해 보지 않았고**, Safari·Firefox·실제 폰도 시험하지 않았습니다(WebKit 엔진으로 Windows에서 페이지 종류별 1장만 그려 봄; WebGL 합성기는 headless Edge/Chrome의 SwiftShader에서만 돌림; 실제 하드웨어 GPU 측정 없음). Blender 4.2는 허용되는 최저 버전이지만 실행된 적이 없습니다.
- **플레이 페이지는 엔진 프로젝트가 아닙니다.** 단일 HTML(14~21MB) 웹 페이지이고, 그림과 조각을 Godot·Unity로 수동 이관할 수는 있어도 빛·바람·물은 내보내기가 없습니다. 탑다운 맵은 데이터(`top_down.py bundle`)로 내보냅니다. `play`는 누락·종료·도달 가능성을 확인하는 테스트이고 재미·공정성·타격감을 판정하지 않습니다. 사운드 일부는 코드로 만들며, 청취 모델이 대부분의 경우 알아듣는다는 기록만 있고 녹음음과 비교하지는 않았습니다.
- **AI·화가 편차가 큽니다.** HD-2D 장면 대부분은 Claude Opus 5.6이 만들었고, 가이드만 준 새 에이전트 9개(Claude Sonnet 5.6 3, Claude Opus 5.6 1, Codex with GPT-6.3 Astra 4, Antigravity with Gemini 4 Neon 1)의 결과에는 결함이 적혀 있습니다(`docs/validation-2026-12-27.md`). 시험 그림 101장 중 99장을 Codex CLI가 그렸고 2장은 Antigravity를 통한 Nano Banana 3가 그린 뒤 허용량이 비었습니다. **Grok은 에이전트로 시험한 적이 없고**, 회전 물체·8방향은 Grok 단독으로는 안 됩니다. 비교표의 숫자는 조합마다 한 번씩만 돌린 결과입니다.
- **엔진 가져오기(import)는 대부분 검증되지 않았습니다.** `export_engine.py`가 만든 5세트(149컷, 20클립)를 Godot 4.5.1에 창 없이 로드해 컷 수·시간·루프가 맞는 것까지만 확인했고 씬에서 본 사람은 없습니다. Godot 4.3+, LDtk 1.5.3, Aseprite, Phaser, PixiJS, Unity 출력은 파싱 수준 검증만, Tiled는 재렌더 검증만(아이콘 GUI 아님) 했습니다.
- **Codex 샌드박스 주의.** Windows에서 관리자 권한 없이 설정된 Codex 샌드박스는 두 번째 프로세스도 브라우저도 띄우지 못합니다. v1.1.0부터 도구들이 한 프로세스로 처리하지만(느려지고 결과는 같음) `play`·`film`은 멈추고 샌드박스 밖에서 실행하라고 알립니다. 다른 에이전트·다른 OS의 샌드박스는 시험하지 않았습니다.
- **공급망·설치 주의.** `install_skills.py`는 스킬 폴더의 **점으로 시작하지 않는 모든 파일(추적되지 않은 파일 포함)을 복사**하므로 깨끗한 체크아웃에서 설치하세요. Codex·Antigravity·Grok을 로컬 경로로 쓰면 **내 구독 허용량**을 소비하며, 공급사가 모더레이션 거절을 하면 다른 경로로 재시도하지 않습니다.
- **라이선스와 저작권.** 저장소 코드·문서는 MIT(상업 사용·수정·재배포 가능, 고지 유지)이지만 **AI로 생성한 그림·영상은 해당 AI 제공사의 약관을 따릅니다.** 본인 소유가 아닌 캐릭터나 실존 인물을 따라 그리거나 프롬프트로 만들지 마세요. 선택 기능인 픽셀 이펙트 경로는 별도 MIT 프로젝트 [pixelfx](https://github.com/patch-gg/pixelfx)를 직접 클론해 쓰며, 렌더마다 `CREDITS.txt`가 생기므로 프레임과 함께 보관하고 게임에 크레딧을 표기해야 합니다.
- **재현성·버전.** PNG·GIF·WebP·영상 바이트는 같은 Pillow/zlib/libwebp/ffmpeg 빌드에서만 반복됩니다. 빌드가 다르면 디코딩한 픽셀로 비교하세요. `v1.0.2` 이전에 만든 횡스크롤 페이지는 Safari/iPhone에서 집이 검게 나오는 버그가 있었으니(`side_view.py pack`·`build`를 다시 실행) 이전 빌드로 만든 결과물이 있다면 다시 패키징해야 합니다. 나흘 사이 릴리스 6개가 나온 만큼 플러그인 버전(`1.1.2`)을 고정하고 변경 기록을 확인하세요.

## 오늘의 실무 포인트 (인사이트)

**첫째, 생성은 AI에게 맡기고 "채점"은 코드가 합니다.** 이 프로젝트의 핵심은 그림을 그리는 모델이 아니라 **픽셀 격자·팔레트·크기·타이밍·발 미끄러짐을 숫자로 재고 잘못된 한 컷만 다시 그리게 하는 도구**입니다. 저자들이 v1.0.0에서 공개한 "AI가 찢어 놓은 12컷 중 4컷만 찾아 다시 그려 12컷을 완성"한 방식이 그 예입니다. 보고서·코드·데이터를 다루는 우리 업무에도 그대로 적용됩니다. AI 결과를 그대로 받지 말고, 검증은 결정론적 규칙·테스트·수치로 하고, 실패한 조각만 되돌려 고치는 구조가 품질과 시간을 모두 아낍니다.

**둘째, "새 구독"이 아니라 "이미 있는 구독"을 그림 경로로 씁니다.** ASF는 API 키 없이 Claude Code·Codex·Grok·Antigravity CLI에 이미 로그인한 구독 허용량을 씁니다. Claude Code는 지휘만 하고 Codex가 그리는 식으로 역할을 나누면 비용을 새로 들이지 않고도 동작합니다. 다만 키를 설정하면 API가 먼저 호출되고 기본 지출 상한이 없으므로, **키를 둘지 말지, 상한을 걸지**가 곧 비용 통제 지점입니다. 도입 전에 이 한 줄부터 정해 두는 게 좋습니다.

**셋째, 결과물이 "엔진 프로젝트"가 아니라 "링크 하나"일 때 검증과 공유가 쉬워집니다.** HD-2D 보스전도 횡스크롤도 탑다운 맵도 HTML 파일 하나로 끝나기 때문에, 기획 검토·교육·시연에서 설치 없이 화면을 보여 줄 수 있습니다. 대신 공식 문서가 밝힌 대로 Windows 11 + Chrome/Edge 한 대 검증이고, 손과 얼굴은 사람이 봐야 하며, 엔진으로 옮길 때는 빛·바람·애니메이션 일부가 빠집니다. **프로토타입·교육·콘텐츠는 지금 바로, 상용 출시는 엔진 이관 검증과 라이선스·저작권 검토를 거쳐** 나눠 쓰는 것이 현실적인 도입법입니다.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요? 회사에서 상업적으로 써도 되나요?

저장소(코드·문서)는 **MIT**라 상업 사용·수정·재배포가 가능합니다(저작권·라이선스 고지 유지). 다만 **ASF로 생성한 그림·영상은 MIT가 아니라 그 AI 모델 제공사의 약관을 따릅니다.** API 경로(OpenAI·Gemini·xAI·BytePlus·fal.ai)는 별도 사용료가 들 수 있고, Tools·Blender·ffmpeg는 무료 오픈소스입니다.

### Q. API 키가 꼭 필요한가요?

아니요. **API 키 없이도** 이미 로그인한 Codex·Antigravity·Grok CLI의 구독 허용량으로 그림을 그립니다. 다만 API 키를 설정했다면 그 키의 API가 로컬 CLI보다 먼저 호출되고, 지출 상한은 직접 걸어야 합니다. Claude Code는 그림을 그리지 못하므로 같은 PC의 화가 CLI나 API 키 중 하나가 옆에 있어야 합니다.

### Q. 어떤 AI 조합을 쓰면 좋나요?

Codex 하나만 있어도 마스터 원화·픽셀 동작·회전 물체·8방향·맵까지 됩니다. Grok만 있으면 영상 클립에서 뽑는 동작까지 되지만 회전 물체·8방향은 Codex나 Antigravity가 필요합니다. Antigravity는 그림 허용량을 먼저 확인하세요. Claude Code는 지휘 전문이라 화가가 함께 있어야 합니다. **주인공처럼 투자할 캐릭터**는 Claude Code + Codex + Grok(저자 측 65분, 그림 13장+클립 2개)이 가장 좋은 결과를 냈고, 일반 캐릭터는 구독 하나로 충분하다는 것이 저자들의 정리입니다.

### Q. Windows에서만 돌아가나요? Mac·Linux에서는요?

개발과 모든 측정은 **Windows 11 한 대**에서 했고, Linux·macOS·Safari·Firefox·실제 폰은 시험하지 않았습니다. 플레이 페이지는 Chrome/Edge 기준이며, iPhone/Safari는 `v1.0.2`에서 일부 버그를 고쳤지만 실제 아이폰에서는 아직 시험하지 않았습니다. Mac·Linux에서의 동작은 공식 문서가 보증하지 않으니 도입 전에 작은 캐릭터 하나로 먼저 시험해 보는 편이 안전합니다.

### Q. Godot·Unity 같은 게임 엔진에서 바로 쓸 수 있나요?

PNG 프레임·시트, Aseprite JSON, Godot 4(`SpriteFrames`·`AnimatedSprite3D`) 출력이 있고, 콜라이더·길찾기 데이터가 담긴 맵은 Tiled·Godot 4.3+·LDtk로 내보냅니다. 다만 엔진 쪽 검증은 Godot 4.5.1에 5세트를 창 없이 로드한 수준이고 씬에서의 동작은 아직 확인되지 않았습니다. **플레이 가능한 결과물은 웹 페이지(HTML 한 장)이지 Godot·Unity 프로젝트가 아닙니다.**

### Q. 한 캐릭터 만들 때 얼마나 걸리나요?

저자 기록으로는 항구 거리와 보스까지 **약 2시간(그림 136장·클립 19개)**, 사막 도서관 보스전 **3시간 미만**, 꼬마 화가의 맵 4장과 이야기 **4시간 20분(그림 112장·클립 15개)**이었고, 가이드만 받은 새 에이전트는 가을 마을을 **29분(그림 12장)** 만에 만들었습니다. 조합 비교에서 발차기·달리기 한 동작은 13~101분이었습니다. 대부분 AI 호출과 검수 시간이라 모델·요금제·네트워크에 따라 크게 달라집니다.

### Q. 최신 버전에서 무엇이 바뀌었고, 안정된 편인가요?

`v1.1.2`는 1,490줄로 길어진 README를 다섯 언어 **한 페이지**로 줄이고, 상세 내용을 `docs/` 주제별 페이지(영어·번체 중국어)로 나눴습니다. "어떤 AI가 무엇을 하는가" 비교(`docs/which-ai.md`)와 클립에서 동작을 그리는 방식(7절)이 새로 들어왔지만 **도구·기본값·경로는 바뀌지 않았습니다.** 2026-12-24 `v1.0.0`부터 나흘간 6개 릴리스가 나온 활발한 프로젝트라, 운영에 쓸 때는 플러그인 버전을 고정하고 `CHANGELOG.md`를 확인하세요.

## 공식 링크 모음

- GitHub 저장소: [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) · [Releases](https://github.com/0x0funky/agent-sprite-forge/releases) · [v1.1.2](https://github.com/0x0funky/agent-sprite-forge/releases/tag/v1.1.2) · [v1.1.0 (75초 영상)](https://github.com/0x0funky/agent-sprite-forge/releases/tag/v1.1.0) · [v1.0.0](https://github.com/0x0funky/agent-sprite-forge/releases/tag/v1.0.0) · [Issues](https://github.com/0x0funky/agent-sprite-forge/issues) · [CHANGELOG.md](https://github.com/0x0funky/agent-sprite-forge/blob/main/CHANGELOG.md) · [LICENSE(MIT)](https://github.com/0x0funky/agent-sprite-forge/blob/main/LICENSE) · [THIRD_PARTY_NOTICES.md](https://github.com/0x0funky/agent-sprite-forge/blob/main/THIRD_PARTY_NOTICES.md)
- README: [한국어](https://github.com/0x0funky/agent-sprite-forge/blob/main/README.ko.md) · [English](https://github.com/0x0funky/agent-sprite-forge/blob/main/README.md) · [日本語](https://github.com/0x0funky/agent-sprite-forge/blob/main/README.ja.md) · [简体中文](https://github.com/0x0funky/agent-sprite-forge/blob/main/README.zh-CN.md) · [繁體中文](https://github.com/0x0funky/agent-sprite-forge/blob/main/README.zh-TW.md)
- 핵심 문서: [Which AI do you have?](https://github.com/0x0funky/agent-sprite-forge/blob/main/docs/which-ai.md) · [Moves from words, things that turn, eight directions](https://github.com/0x0funky/agent-sprite-forge/blob/main/docs/moves-things-directions.md) · [From one hero to a playable game](https://github.com/0x0funky/agent-sprite-forge/blob/main/docs/playable-games.md) · [Pixel styles](https://github.com/0x0funky/agent-sprite-forge/blob/main/docs/pixel-styles.md) · [One still, a whole set of actions](https://github.com/0x0funky/agent-sprite-forge/blob/main/docs/sprite-sets.md)
- 설치·운영: [Install, skills, tools, requirements](https://github.com/0x0funky/agent-sprite-forge/blob/main/docs/tools.md) · [Routes, providers and API keys](https://github.com/0x0funky/agent-sprite-forge/blob/main/docs/routes-and-keys.md) · [Suggested prompts](https://github.com/0x0funky/agent-sprite-forge/blob/main/docs/prompts.md) · [Maps](https://github.com/0x0funky/agent-sprite-forge/blob/main/docs/maps.md) · [Showcase](https://github.com/0x0funky/agent-sprite-forge/blob/main/docs/showcase.md)
- 검증·한계: [Known limitations](https://github.com/0x0funky/agent-sprite-forge/blob/main/docs/known-limitations.md) · [Live tests 2026-12-27](https://github.com/0x0funky/agent-sprite-forge/blob/main/docs/validation-2026-12-27.md) · [Worlds 2026-12-24](https://github.com/0x0funky/agent-sprite-forge/blob/main/docs/worlds-2026-12-24.md) · [한국어 더 보기(docs/ko/more.md)](https://github.com/0x0funky/agent-sprite-forge/blob/main/docs/ko/more.md)
- 저장소 구성: [`.claude-plugin/plugin.json`](https://github.com/0x0funky/agent-sprite-forge/blob/main/.claude-plugin/plugin.json) · [`tools/install_skills.py`](https://github.com/0x0funky/agent-sprite-forge/blob/main/tools/install_skills.py) · [`skills/generate2dsprite/SKILL.md`](https://github.com/0x0funky/agent-sprite-forge/blob/main/skills/generate2dsprite/SKILL.md) · [`skills/video2dsprite/SKILL.md`](https://github.com/0x0funky/agent-sprite-forge/blob/main/skills/video2dsprite/SKILL.md) · [`skills/generate2dmap/SKILL.md`](https://github.com/0x0funky/agent-sprite-forge/blob/main/skills/generate2dmap/SKILL.md) · [`skills/generate2dmedia/SKILL.md`](https://github.com/0x0funky/agent-sprite-forge/blob/main/skills/generate2dmedia/SKILL.md) · [`skills/codeart2d/SKILL.md`](https://github.com/0x0funky/agent-sprite-forge/blob/main/skills/codeart2d/SKILL.md)

> 기준: 저장소 메타데이터(별 **8,863** · 포크 **816** · 구독자 28 · `open_issues_count` 25 = 열린 이슈 11 + 열린 PR 14 · 닫힌 이슈 2 · 닫힌 PR 2(병합 1) · 기여자 API 1명(`0x0funky`, 커밋 309개) · 생성 2026-04-24 05:52 KST · `pushed_at` 2026-12-28 01:57 KST · 최신 커밋 `6b4e565` · 기본 브랜치 `main` · 저장소 크기 약 154MiB · 라이선스 MIT · 최신 릴리스 `v1.1.2` 2026-12-28 01:57 KST)는 2026-12-28 06:30 KST GitHub API로 확인했습니다. 비교 수치·요구 사양·한계는 저장소 README와 `docs/which-ai.md`·`docs/tools.md`·`docs/known-limitations.md`·`docs/routes-and-keys.md`·`docs/playable-games.md`·`docs/moves-things-directions.md`·`CHANGELOG.md`를 대조했습니다. 이 글에서는 ASF를 직접 설치·실행하지 않았고(리눅스 작업 환경의 전체 얕은 클론은 HTTP 413으로 실패), 저장소 문서와 GitHub API로 사실을 확인했습니다. 공식 문서·GitHub 링크는 2026-12-28 06:30 KST 기준 HTTP 200을 확인했습니다.
