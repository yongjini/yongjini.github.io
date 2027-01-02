---
layout: post
title: "[오픈소스 추천] johunsang/game-agent-skills — 게임 개발 AI 에이전트 스킬 24종 + 라이선스 신호등으로 고른 오픈소스 46종 (★ 6 · MIT)"
description: "게임 개발용 AI 에이전트 스킬 24종(기획·아트·전투·성능·라이선스·출시)과 라이선스 신호등으로 추린 오픈소스 도구 46종을 한·영으로 담은 MIT 저장소. 설치법, 기존 스킬 저장소와의 차이, 주의점을 정리합니다."
date: 2026-12-28 10:07:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "GameAgentSkills", "게임개발", "ClaudeCode", "AgentSkills", "MIT라이선스"]
image:
  path: /images/game-agent-skills-og.png
  alt: "johunsang/game-agent-skills GitHub OpenGraph 카드 — 24 built-in MIT AI Agent Skills + 46 curated open-source tools for game development (EN/KO) — Claude Code, Antigravity, Cursor,… 설명과 Contributor 1 · Issues 0 · Stars 6 · Forks 0, 강아지 아바타"
permalink: /game-agent-skills-24-skills-46-tools/
---

오늘 아침 [Agent Sprite Forge](/agent-sprite-forge-2d-game-art-skills/)가 2D 게임 아트 한 갈래를 스킬 5종으로 파고들었다면, [johunsang/game-agent-skills](https://github.com/johunsang/game-agent-skills)는 게임 개발의 **기획부터 출시까지**를 24개의 스킬로 덮고, 그 옆에 오픈소스 도구 46개를 **라이선스 신호등**(🟢·🟡·🔴)과 함께 붙여 둔 저장소입니다.

저장소 소개문은 한 줄로 이렇습니다. **“24 built-in MIT AI Agent Skills + 46 curated open-source tools for game development (EN/KO) — Claude Code, Antigravity, Cursor, Codex & Gemini CLI”** — 직접 만든 MIT 스킬 24종과 게임 개발용으로 골라 라이선스를 직접 확인한 외부 오픈소스 46종을 한국어·영어로 함께 제공한다는 뜻입니다. 상단 배지에도 `MIT`, `내장 스킬 24종`, `외부 오픈소스 46종`, `언어 한국어 | EN`, `Agents Claude Code · Antigravity · Cursor · Codex`가 나란히 걸려 있습니다.

저장소는 2026-12-28 07:27 KST에 만들어졌습니다. 이 글을 쓰는 10:08 KST 기준으로 생성 3시간이 채 안 된 따끈한 저장소이고, 커밋 3개, 별(★) 6개, 포크 0개, 릴리스 없음입니다. 그런데도 눈여겨볼 까닭은 숫자가 아니라 **구성**입니다. 스킬 24종은 4단계로 나뉘어 무엇을 어떤 순서로 보고 무엇을 산출물로 남길지 적어 두었고, 46종 목록은 라이선스를 🟢·🟡·🔴로 갈라 “상업 게임에 넣어도 되는가”를 먼저 묻습니다.

> **이미지 안내**: 맨 위 대표 이미지는 저장소의 GitHub OpenGraph 카드(`1200×600`)를 Chirpy 대표 박스 비율(40:21)에 맞춰 위아래에 흰 여백 15px씩을 넣어 `1200×630`으로 만든 것입니다. 카드에는 `johunsang/game-agent-skills`와 저장소 설명 앞부분(“24 built-in MIT AI Agent Skills + 46 curated open-source tools for game development (EN/KO) — Claude Code, Antigravity, Cursor,…”), 강아지 아바타, 그리고 `Contributor 1 · Issues 0 · Stars 6 · Forks 0`이 찍혀 있습니다. 이 수치는 2026-12-28 10:08 KST API 실측(★ 6 · 포크 0 · 열린 이슈 0 · 기여자 1명)과 일치합니다.

## 3줄 핵심 요약

- **게임 개발용 스킬 24종을 직접 쓴 MIT로**: ① 기획·레벨·밸런스·AI 6종 → ② 그래픽·3D·2D·모션·사운드 7종 → ③ 전투·카메라·물리·엔지니어링 6종 → ④ 성능·접근성·라이선스·출시 5종. 24개 모두 `SKILL.md` 파일 하나씩(44~55줄, 합계 약 78KB)이고 실행 스크립트·에셋·의존성은 없습니다. `description`에 영어 설명과 한국어 키워드가 함께 들어 있어 “전투 타격감 점검해 줘”처럼 한국어로 시켜도 에이전트가 골라 씁니다. ★ **6** · 포크 **0** · **MIT** · 릴리스·태그 없음 · 커밋 3개.
- **옆에 붙은 46종은 '설치되는 도구'가 아니라 '큐레이션 목록'**: 공용 AI 에이전트 스킬 6 · 게임·엔진·영상·클라우드 AI 스킬 6 · 3D 에셋·동작·인물 파이프라인 6 · 웹 셰이더·3D·물리·모션 라이브러리 14 · 오픈소스 게임 엔진·멀티플레이 8 · 참고 전용 6. 라이선스 신호등 **🟢 38 · 🟡 2 · 🔴 6**으로 나누고 각 항목에 용도와 설치 명령을 적었습니다. 이 블로그에서 다룬 `pbakaus/impeccable`(#14)과 `heygen-com/hyperframes`(#19)도 이 목록 안에 있습니다.
- **아침에 열린 신생 저장소라는 점을 감안하세요**: 2026-12-28 07:27 KST 생성, 커밋 3개, 기여자 1명, CI 없음. `scripts/validate_skills.py`가 24개 스킬 머리말·상대 링크·46개 저장소 등재 여부·개인 정보 누출은 점검해 주지만(실행 결과 통과), 스킬 내용의 정확성까지 보장하지는 않습니다. 스킬은 프롬프트 지침이므로 결과는 직접 검수해야 하고, 라이선스 신호등도 참고용이라 배포 전 원문 확인이 필수입니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [johunsang/game-agent-skills](https://github.com/johunsang/game-agent-skills) (기본 브랜치 `main` · 2026-12-28 07:27 KST 생성 · 저장소 크기 **88KB** · 파일 32개·폴더 27개 · GitHub 주제 태그 10개: `agent-skills`, `ai-agents`, `antigravity`, `claude-code`, `codex`, `cursor`, `game-development`, `gamedev`, `korean`, `open-source`) |
| 별 · 포크 · 이슈 | ★ **6** · 포크 **0** · 열린 이슈 **0** · 열린 PR **0** · 구독자 **0** · 기여자 API **1명**(`johunsang`, 커밋 3개) — 2026-12-28 10:08 KST GitHub API 조회 기준 |
| 릴리스 · 커밋 | 릴리스 **0개** · 태그 **0개** · `main` 커밋 **3개**: `a996a5f`(07:24 KST “Initial commit: bilingual open-source AI agent game skills collection”) → `d4a569e`(07:27 KST “Polish bilingual GitHub READMEs with badges, diagram, and repo slug”) → `88fa88b`(08:37 KST “Expand to 24 built-in MIT game skills and 46 curated open-source links on README”) · 최근 푸시 2026-12-28 08:37 KST |
| 언어 · 라이선스 | **Python**(저장소 자체 코드는 점검 스크립트 `scripts/validate_skills.py` 하나) · **MIT**(Copyright (c) 2026 game-agent-skills contributors) — 외부 46종은 각 저장소의 라이선스를 따름 |
| 구성 | `skills/<이름>/SKILL.md` **24개** · `README.md`·`README.ko.md`(각 198줄, 한·영 미러) · `docs/SKILLS_CATALOG.en.md`·`docs/SKILLS_CATALOG.ko.md`(각 139줄) · `CONTRIBUTING.md` · `LICENSE` · `scripts/validate_skills.py` |
| 내장 스킬 | **24종**(4단계 6·7·6·5) · 각 44~55줄 · `description` 188~252자(영어+한국어 트리거) · 모두 `When to Use`·`Workflow`·`QA Checklist`·`Copy-Paste Prompts`(EN/KO) 네 칸 포함 |
| 큐레이션 | 외부 오픈소스 **46종**(🟢 38 · 🟡 2 · 🔴 6) — 45곳은 GitHub 저장소, 1곳(`patch.gg/blendi/motion-lab`)은 GitHub 밖 링크 · 카탈로그에 별 수 스냅샷 표 **35개** 저장소 |
| 지원 에이전트 | Claude Code · Google Antigravity · Cursor · Codex · Gemini CLI (`npx skills` 또는 수동 복사) |
| 만든 곳 | GitHub 사용자 [johunsang](https://github.com/johunsang) (공개 저장소 37개 · 팔로워 171명 · 계정 2014년 개설). 개인·커뮤니티 저장소이고 기업 공식 저장소가 아님 |

> **숫자 이야기**: OpenGraph 카드의 `Contributor 1 · Issues 0 · Stars 6 · Forks 0`은 10:08 KST API 실측(★ 6 · 포크 0 · 열린 이슈 0 · 구독자 0 · 기여자 1명)과 그대로 맞습니다. 첫 커밋 `a996a5f`의 작성 시각(07:24 KST)이 저장소 생성 시각 `created_at`(07:27 KST)보다 3분 앞서는데, 로컬에서 먼저 커밋한 뒤 저장소를 만들어 푸시한 순서로 보입니다. 3번째 커밋 `88fa88b`(08:37 KST)의 제목이 말하듯, 처음에는 작게 시작해 한 시간 남짓 뒤에 **24종 스킬 + 46종 링크**로 확장됐습니다. `open_issues_count`는 0으로, 이슈와 PR이 모두 없습니다. 카탈로그 46종 가운데 GitHub 링크 45곳은 10:09 KST GitHub API로 하나씩 조회해 존재를 확인했고, 1곳(`patch.gg/blendi/motion-lab`)은 GitHub 밖 링크입니다.

## 프로젝트 소개: 스킬 24종과 큐레이션 46종, 두 묶음

저장소 구조는 단순합니다. `skills/` 아래 24개 폴더가 있고, 각 폴더에는 `SKILL.md` 파일 **하나씩만** 있습니다. 실행 스크립트도, 이미지도, 의존성 파일도 없습니다. 루트에는 한·영 README 두 벌과 상세 카탈로그 두 벌, `CONTRIBUTING.md`, `LICENSE`, 그리고 24개 스킬을 점검하는 `scripts/validate_skills.py` 하나가 전부입니다.

`SKILL.md` 하나의 모습은 이렇습니다. 맨 위 YAML 머리말에 `name`(폴더 이름과 정확히 같아야 함)과 `description`이 있고, `description`에는 영어 설명 뒤에 한국어 키워드와 사용 시점이 이어집니다. 예를 들어 `game-combat-feel-qa`의 설명은 “전투 가독성, 적 공격 예고(텔레그래프), 히트박스/허트박스, 타격감(히트스톱·쉐이크·사운드), 전투 시험 점수표 및 QA 점검 시 사용합니다.”로 끝납니다. 본문은 24개 모두 같은 네 칸을 가집니다.

1. **When to Use / 언제 쓰나요** — 이 스킬을 꺼내는 상황
2. **Workflow / 작업 절차** — 번호를 붙인 작업 순서
3. **QA Checklist / 완료 체크리스트** — 끝내기 전에 확인하는 항목
4. **Copy-Paste Prompts / 그대로 복사해 쓰는 프롬프트** — 영어·한국어 한 쌍

README에는 작업 흐름이 한 장짜리 mermaid 다이어그램으로도 그려져 있습니다. 자연어 요청(한국어/English) → 24종 중 맞는 `SKILL.md` 자동 선택 → 설계·제작(기획·아트·사운드·코드) → 검수·감사(타격감·성능·접근성·라이선스) → 출시 준비(트레일러·빌드·스토어·NOTICE).

### 1단계. 기획 · 레벨 · 밸런스 · AI (6종)

| 스킬 | 다루는 분야 | 주요 산출물 |
| :--- | :--- | :--- |
| [`game-design-loop`](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-design-loop/SKILL.md) | 핵심 루프·조작감·난이도·플레이테스트 | 루프 요약, 조작 변수, 플레이테스트 시트 |
| [`game-level-design-graybox`](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-level-design-graybox/SKILL.md) | 시선 유도·페이싱·그레이박싱·스케일 | 4비트 배치, 랜드마크·길찾기 QA |
| [`game-narrative-quest-structure`](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-narrative-quest-structure/SKILL.md) | 분기 퀘스트·환경 스토리텔링·대사 | 상태 전이표, 소프트락 방지, 짧은 대사 |
| [`game-economy-balance-sheet`](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-economy-balance-sheet/SKILL.md) | 성장 곡선·재화 획득/소모·드랍 확률 | 밸런스 시트, 천장·악용 점검 |
| [`game-procedural-gen-rules`](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-procedural-gen-rules/SKILL.md) | 시드 RNG·제약조건·클리어 검증 | 결정론적 생성기·BFS 검증 규칙 |
| [`game-ai-npc-behavior`](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-ai-npc-behavior/SKILL.md) | FSM/행동트리·공격 토큰·감지 | 분대 간격 조정·디버그 오버레이 |

### 2단계. 그래픽 · 3D · 2D · 모션 · 사운드 (7종)

| 스킬 | 다루는 분야 | 주요 산출물 |
| :--- | :--- | :--- |
| [`game-visual-critic-loop`](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-visual-critic-loop/SKILL.md) | 목표 시안 대비 스크린샷 반복 개선 | 점수 로그·핵심 결함 3개 수정 루프 |
| [`game-animation-rigging-pipeline`](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-animation-rigging-pipeline/SKILL.md) | 손 포즈·보행·BVH 모캡·헤어 | 리타겟팅 규격·데이터 라이선스 검문 |
| [`game-3d-pbr-asset-pipeline`](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-3d-pbr-asset-pipeline/SKILL.md) | 폴리곤 예산·PBR·LOD·glTF/FBX | 러프니스/텍셀 QA·Meshopt/KTX2 계획 |
| [`game-shader-webgl-effects`](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-shader-webgl-effects/SKILL.md) | Three.js/WebGL/WebGPU 셰이더·FX | 경량 우선 레이어·60fps 예산 점검 |
| [`game-2d-pixel-craft`](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-2d-pixel-craft/SKILL.md) | 가상 해상도·정수 배율·패럴랙스 | 팔레트 잠금·믹셀 제거·루프 QA |
| [`game-ui-motion-polish`](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-ui-motion-polish/SKILL.md) | HUD·메뉴·패드 포커스·이징 | 포커스 지도·곡선·AI 티 제거 검수 |
| [`game-audio-sfx-direction`](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-audio-sfx-direction/SKILL.md) | 오디오 버스·덕킹·효과음 풀·루프 | 우선순위 믹스·변형 풀·클리핑 QA |

### 3단계. 전투 · 카메라 · 물리 · 엔지니어링 (6종)

| 스킬 | 다루는 분야 | 주요 산출물 |
| :--- | :--- | :--- |
| [`game-combat-feel-qa`](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-combat-feel-qa/SKILL.md) | 예고·히트박스·히트스톱·QA | 공격 4단계 타이밍·5항목 점수표 |
| [`game-camera-juice-feel`](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-camera-juice-feel/SKILL.md) | 감쇠 추적·룩어헤드·트라우마 쉐이크 | 벽 끼임 방지·멀미 완화 설정 |
| [`game-physics-collision-tuning`](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-physics-collision-tuning/SKILL.md) | 고정 타임스텝·CCD·레이어 매트릭스 | 터널링 방지·경사면·안정성 QA |
| [`game-multiplayer-netcode-basics`](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-multiplayer-netcode-basics/SKILL.md) | 권한 서버·예측·보간·재접속 | 대역폭 예산·패킷 손실 테스트 |
| [`game-save-state-architecture`](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-save-state-architecture/SKILL.md) | 버전 스키마·원자적 쓰기·복구 | `tmp → bak → live`·마이그레이션 테스트 |
| [`game-mobile-touch-perf`](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-mobile-touch-perf/SKILL.md) | 엄지 영역·노치·지연·발열 최적화 | `pointerdown` UX·3단계 품질 프리셋 |

### 4단계. 성능 · 접근성 · 라이선스 · 출시 (5종)

| 스킬 | 다루는 분야 | 주요 산출물 |
| :--- | :--- | :--- |
| [`game-perf-profiling-budget`](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-perf-profiling-budget/SKILL.md) | `16.6ms`/`8.3ms`·드로우콜·GC·누수 | p95 프레임표·5회 재시작 누수 점검 |
| [`game-accessibility-l10n`](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-accessibility-l10n/SKILL.md) | 색약 큐·키 리매핑·다국어 | 다채널 신호·+35% 문자열 넘침 QA |
| [`game-license-auditor`](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-license-auditor/SKILL.md) | 코드·에셋·AI 모델 라이선스 감사 | 신호등 분류표·`NOTICE` 고지문 초안 |
| [`game-trailer-capture-kit`](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-trailer-capture-kit/SKILL.md) | 0초 실플레이 훅·60fps 클린 촬영 | 구성표·`16:9` / `9:16` 동시 구도 |
| [`game-release-store-kit`](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-release-store-kit/SKILL.md) | 출시 빌드 QA·스토어 소개문 | 하드웨어 검문·캡처 5장·AI 티 제거 문구 |

### 스킬 하나를 들여다보면: `game-combat-feel-qa`

README 표만으로는 스킬이 얼마나 구체적인지 보이지 않습니다. 24개 가운데 `game-combat-feel-qa`(53줄)를 열어 보면 이렇습니다.

- **공격 4단계 타이밍표**: 모든 공격을 예고(Anticipation/Telegraph) → 판정 활성(Active) → 적중 피드백(Hit/Contact) → 후딜레이(Recovery)로 나눠 프레임·밀리초를 적게 합니다. 히트스톱은 `40–100 ms`(일반적인 값)에 플래시·방향성 넉백·불꽃·겹친 효과음을 같은 프레임에 맞춥니다.
- **가독성 원칙**: 위험 구역은 바닥 소품과 겹치지 않는 고대비 색을 쓰고, 막을 수 없는 강공격은 확실히 긴 예고와 고유한 소리·색 단서를 붙입니다. 색만으로 구분하지 않게 해 색약 접근성도 챙깁니다.
- **히트박스 공정성 점검**: 플레이어 피격 판정(허트박스)은 보이는 몸통·실루엣을 넘지 않는 선에서 조금 관대하게, 공격 판정은 휘두름이 화면에 들어오는 순간 시작해 팔로스루가 떨어지기 전에 끝나게 합니다. 구석 끼임·고저차·동시 타격·무적 프레임 같은 경계 조건도 시험합니다.
- **전투 시험 점수표(각 1~5점, 통과 기준 ≥ 4)**: 예고 가독성 · 판정 일치 · 타격감 · 조작 반응 · 공정성과 후딜레이, 다섯 항목입니다.
- **완료 체크리스트 5개**와 영어·한국어 복사용 프롬프트 한 쌍이 붙습니다.

또 하나 눈에 띄는 스킬은 `game-license-auditor`입니다. 게임에 들어가는 모든 외부 항목(코드·셰이더·FBX/glTF/BVH·텍스처·폰트·효과음·AI 모델 가중치·전처리 도구)을 목록화해 🟢(MIT·Apache-2.0·BSD·CC0·ISC) / 🟡(MIT + Commons Clause, CC-BY, LGPL, 외부 학습·전처리 의존 모델) / 🔴(GPL-3.0·AGPL, 라이선스 파일 없음, 재사용 금지, 미확인)로 분류하고 `THIRD_PARTY_NOTICES.md` 초안을 만듭니다. “대표 저장소가 MIT여도 의존성·데이터셋을 따로 보라”면서 `RMBG-1.4`·Truebones·폰트 임베딩 제한을 예로 들고, 마지막 체크 항목에 “애매한 것은 사람의 법률 검토로 넘길 것(법률 검토를 지어내지 말 것)”을 넣었습니다.

### 큐레이션 46종: 라이선스 신호등

README.ko.md와 상세 카탈로그(`docs/SKILLS_CATALOG.ko.md`)에는 외부 공개 저장소 46곳이 6개 묶음으로 정리돼 있습니다. 신호등 기준은 이렇습니다.

- 🟢 **사용 가능**: `MIT`, `Apache-2.0`, `BSD-2-Clause`, `BSD-3-Clause`, `CC0` — 상업 게임에 쓸 수 있고, 저작권 표시와 라이선스 원문은 보관합니다.
- 🟡 **조건 확인**: `MIT + Commons Clause` 또는 학습 데이터 별도 조건이 붙은 AI 모델 — 배포 전에 세부 조건을 확인합니다.
- 🔴 **넣지 말 것**: `GPL-3.0`, 사용권 없음, 재사용 금지, 미확인 — 구경·참고 전용입니다.

| 묶음 | 수 | 대표 항목 | 신호등 |
| :--- | ---: | :--- | :--- |
| A. 공용 AI 에이전트 스킬 | 6 | `emilkowalski/skills`(UI 모션), `pbakaus/impeccable`(이 블로그 #14), `petergyang/no-ai-slop`(AI 글 버릇 제거), `achimala/dream-loop`(목표 시안→구현→비평 루프), `vercel-labs/agent-desktop`(데스크톱 앱 제어), `morluto/rea`(배포된 실행 파일·패키지 역분석) | 🟢 6 |
| B. 게임·엔진·영상·클라우드 AI 스킬 | 6 | `MengTo/Skills`, `EpicGames/unreal-engine-skills-for-claude-code-plugin`(에픽 공식 언리얼 플러그인), `xikhar/pixelcore`, `heygen-com/hyperframes`(이 블로그 #19), `cloudflare/skills`, `ChromeDevTools/chrome-devtools-mcp` | 🟢 6 |
| C. 3D 에셋·동작·인물 파이프라인 | 6 | `kevintngo/handcraft`(양손 동작 64개), `na-bey/gait-motion`, `phongdaot/MocapAnything`(영상→BVH 모캡), `vibegameengine/mesh-2-hair`, `azakhary/humanoit`, `directed-games/charbaby` | 🟢 5 · 🟡 1 |
| D. 웹 셰이더·3D·물리·모션 라이브러리 | 14 | `mrdoob/three.js`, `pmndrs/react-three-fiber`, `pmndrs/drei`, `liabru/matter-js`, `darkroomengineering/lenis`, `paper-design/shaders`, `DavidHDev/canvas-ui`, `shuding/cobe`, `vasturiano/globe.gl`, `tengbao/vanta` 등 | 🟢 13 · 🟡 1 |
| E. 오픈소스 게임 엔진·멀티플레이 서버 | 8 | `godotengine/godot`, `bevyengine/bevy`, `phaserjs/phaser`, `pixijs/pixijs`, `BabylonJS/Babylon.js`, `colyseus/colyseus`, `excaliburjs/Excalibur`, `kaplayjs/kaplay` | 🟢 8 |
| F. 참고 전용 / 상업 게임 제외 | 6 | `gokayfem/conceptual-smooth-rigging`(사용권 없음), `scenario-labs/blender-plugin`(GPL-3.0 + 유료), `MengTo/kage`·`towers`·`sublevel-studio`(사용권 없음·재사용 금지), `patch.gg/blendi/motion-lab`(라이선스 미확인) | 🔴 6 |
| **합계** | **46** | | **🟢 38 · 🟡 2 · 🔴 6** |

🟡 두 곳은 `phongdaot/MocapAnything`(MIT지만 `RMBG-1.4`·Truebones 제외, 출시 전 상업 조건 재확인)과 `DavidHDev/canvas-ui`(`MIT + Commons Clause` — 완성 게임에는 쓸 수 있지만 부품만 따로 판매할 수 없음)입니다. 카탈로그 7절에는 35개 저장소의 별 수 스냅샷(2026-12-28 조회: `three.js` 123,032 · `godot` 123,011 · `hyperframes` 115,016 · `emilkowalski/skills` 68,706 …)도 표로 들어 있습니다.

> **본지 확인(2026-12-28 10:09 KST)**: 카탈로그의 GitHub 링크 45곳을 GitHub API로 하나씩 조회해 보니 모두 존재했고, 라이선스 표기는 카탈로그의 신호등과 일치했습니다. 🟡로 표시한 `phongdaot/MocapAnything`와 `DavidHDev/canvas-ui`는 GitHub API가 라이선스 필드를 `Other`로만 분류해 자동 판별하지 못하는 경우였고, 나머지는 `MIT`·`Apache-2.0`·`BSD-2-Clause`·`BSD-3-Clause`·`GPL-3.0`·`NONE`으로 표기돼 저장소의 분류와 같았습니다. 별 수는 조회 시점에 따라 조금씩 다릅니다(`three.js` 123,050 · `godot` 123,014 · `hyperframes` 115,042 · `impeccable` 131,725).

## 기존 블로그 에이전트 스킬 글과 비교하면

이 블로그에서 `오픈소스 추천`으로 다룬 스킬·게임 관련 글과 나란히 놓으면 이 저장소의 자리가 분명해집니다.

| 글 | 무엇인가 | 규모 | 범위 |
| :--- | :--- | :--- | :--- |
| [VoltAgent/claude-code-skills](/claude-code-skills-directory/) (#5) | 개발팀 공식 스킬을 모은 **디렉터리**(링크만) | 1,445개 항목 | 전 분야 |
| [pbakaus/impeccable](/impeccable-design-vocabulary-coding-agent/) (#14) | AI 티 나는 UI를 잡는 디자인 어휘·Rust 디텍터 | 24개 명령·63개 규칙 | UI 디자인 |
| [Agent Sprite Forge](/agent-sprite-forge-2d-game-art-skills/) (#16) | 2D 게임 아트 생성 파이프라인(Python 도구 포함) | 스킬 5종 | 2D 게임 아트 |
| [mattpocock/skills](/mattpocock-skills-for-real-engineers/) (#18) | 현업 엔지니어가 매일 쓰는 실무 스킬 | 스킬 27종 | 엔지니어링 일반 |
| [heygen-com/hyperframes](/heygen-hyperframes-ai-video-editor/) (#19) | HTML을 MP4로 렌더하는 영상 편집기 | 스킬 10종 | 영상 제작 |
| **johunsang/game-agent-skills** (오늘, #20) | 게임 개발 전 과정 스킬 + 라이선스 판정이 붙은 큐레이션 | **스킬 24종 + 링크 46종** | **게임 개발** |

- **VoltAgent/claude-code-skills와의 차이**: 둘 다 “링크를 모아 둔 저장소”에 스킬을 얹지만, VoltAgent 쪽은 전 세계 개발팀의 공식 스킬을 찾아 주는 **지도**이고 스킬 코드가 없습니다. game-agent-skills는 **게임 도메인**을 골라 24종을 직접 썼고, 외부 46종에는 남의 저장소를 고르는 판단 기준으로 **라이선스 신호등**을 붙였습니다.
- **impeccable·HyperFrames와의 접점**: 이 두 프로젝트는 게임 개발과 직접 관계가 없는데도 큐레이션 목록에 그대로 들어 있습니다(A의 `impeccable`, B의 `hyperframes`). 46종이 아무거나 긁어모은 목록이 아니라는 것을 보여 주는 대목이기도 하고, 이 블로그에서 이미 자세히 다룬 프로젝트를 같은 목록에서 다시 만나는 셈입니다.
- **Agent Sprite Forge와의 차이**: ASF는 AI가 그림을 그리고 Python 도구가 픽셀 격자·타이밍을 재는 **제작 파이프라인**입니다. game-agent-skills 24종에는 그림을 그리는 스킬이 없고, 대신 무엇을 어떤 기준으로 만들고 검수할지 적은 **절차서**입니다. ASF가 뽑은 스프라이트를 검사하는 기준으로는 `game-2d-pixel-craft`(가상 해상도·정수 배율·팔레트 잠금·믹셀 제거·루프 QA)와 `game-visual-critic-loop`(목표 시안과 스크린샷을 비교하는 반복 루프)이 대응합니다. 반대로 ASF·HyperFrames처럼 **실행되는 도구**는 46종 목록의 몫입니다(ASF 자체는 46종에 없습니다).
- **mattpocock/skills와의 차이**: mattpocock/skills가 TDD·버그 진단·아키텍처 개선 같은 언어·프레임워크 중립적인 엔지니어링 스킬이라면, 이 저장소는 코요테 타임·입력 버퍼·히트스톱, 트라우마 기반 카메라 쉐이크, `16.6ms`/`8.3ms` 프레임 예산, `tmp → bak → live` 세이브 쓰기, `+35%` 문자열 넘침 같은 **게임 특유의 수치와 함정**을 기준으로 삼습니다.

## 어디에 쓰면 좋을까? (주요 활용처)

| 이런 상황이라면 | 쓸 스킬·자료 | 남는 것 |
| :--- | :--- | :--- |
| 게임 아이디어를 핵심 루프와 조작감으로 다듬기 | `game-design-loop` | 루프 요약, 코요테 타임·입력 버퍼·히트스톱 같은 조작 변수, 플레이테스트 시트 |
| 레벨 동선·시선 유도·그레이박스 | `game-level-design-graybox` | 4비트 배치, 랜드마크·길찾기 QA |
| 전투가 불공정하거나 밍밍할 때 | `game-combat-feel-qa` | 공격 4단계 타이밍표, 5항목 점수표(≥4) |
| 카메라 추적·화면 흔들림·멀미 | `game-camera-juice-feel` | 감쇠·룩어헤드·트라우마 쉐이크, 벽 끼임 방지·멀미 설정 |
| 2D·도트 게임의 해상도와 배율 | `game-2d-pixel-craft` | 가상 해상도·정수 배율·팔레트 잠금·루프 QA |
| 3D 에셋 예산과 내보내기 | `game-3d-pbr-asset-pipeline` | 폴리곤 예산·텍셀 밀도·LOD·glTF/FBX QA |
| 셰이더·이펙트가 60fps를 넘길 때 | `game-shader-webgl-effects` | 경량 우선 이펙트 계획, 60fps 예산 |
| p95 프레임이 튀거나 메모리가 샐 때 | `game-perf-profiling-budget` | p95 프레임표, 5회 재시작 누수 점검 |
| 모바일 터치·노치·발열 | `game-mobile-touch-perf` | 엄지 영역 재배치, 3단계 품질 프리셋 |
| 멀티플레이 동기화 설계 | `game-multiplayer-netcode-basics` | 권한 서버·예측·보간, 대역폭 예산·재접속 복구 |
| 세이브 파일이 깨지지 않게 | `game-save-state-architecture` | 버전 스키마, `tmp → bak → live`, 마이그레이션 테스트 |
| 출시 전 외부 부품 라이선스 정리 | `game-license-auditor` | 신호등 분류표, `THIRD_PARTY_NOTICES.md` 초안 |
| 스토어 출시·트레일러·숏폼 캡처 | `game-release-store-kit`, `game-trailer-capture-kit` | 빌드 QA, 캡처 5장, `16:9`/`9:16` 구성표 |
| 색약·키 리매핑·다국어 대응 | `game-accessibility-l10n` | 다채널 신호, `+35%` 문자열 넘침 QA |
| 무료로 쓸 외부 라이브러리·엔진 고르기 | 카탈로그 D·E 묶음 | `three.js`, `Godot`, `Phaser`, `Babylon.js`, `Colyseus` 등 🟢 목록 |

이 블로그처럼 혼자서 웹 게임 미니앱을 만들고 스토어에 올린다면 먼저 챙길 것이 넷입니다. **`game-combat-feel-qa`**(전투·조작이 있다면), **`game-perf-profiling-budget`**(폰에서 도는지), **`game-license-auditor`**(외부 에셋·코드가 들어갔다면), **`game-release-store-kit`**(스토어 소개문과 캡처). 남의 저장소를 고를 때는 카탈로그의 🟢 표시가 붙은 항목부터 보면 됩니다.

## 어떻게 쓰는지 (설치와 빠른 시작)

### ① 내장 스킬 24종 설치 (`npx skills`)

```bash
# 내장 게임 스킬 24종 한 번에 설치
npx skills add johunsang/game-agent-skills

# 원하는 스킬 1개만 설치
npx skills add johunsang/game-agent-skills --skill game-combat-feel-qa

# 전역 설치 (모든 프로젝트 공용)
npx skills add johunsang/game-agent-skills --global
```

`npx skills`는 Vercel Labs가 배포하는 스킬 설치기(제3자 CLI)입니다. HyperFrames 글이나 mattpocock/skills 글에서도 다뤘던 그 도구로, 저장소의 스킬을 에이전트의 스킬 폴더에 내려받습니다. README에는 `--skill <이름>`으로 하나만 고르거나 `--global`로 전역 설치하는 예가 적혀 있습니다.

### ② 수동 클론·복사

```bash
git clone https://github.com/johunsang/game-agent-skills.git
cp -r game-agent-skills/skills/* ~/.agents/skills/    # 공용 (Antigravity / Codex / 멀티 에이전트)
# 또는: cp -r game-agent-skills/skills/* ~/.claude/skills/   # Claude Code
# 또는: cp -r game-agent-skills/skills/* ~/.cursor/skills/   # Cursor
```

README가 수동 복사 경로 예시로 드는 것은 `.agents`·`.claude`·`.cursor` 세 가지입니다. 지원 에이전트로는 Gemini CLI도 써 있지만 수동 복사 경로는 빠져 있으니, Gemini CLI에 손으로 넣는다면 Gemini CLI 문서에서 스킬 경로를 확인하세요.

### ③ 에이전트에게 부르는 법

스킬이 설치되면 평소 말투로 시키면 됩니다. 스킬마다 “그대로 복사해 쓰는 프롬프트”가 영어·한국어 한 쌍씩 들어 있습니다.

```text
EN: Use game-combat-feel-qa to audit our melee enemy attack phases, hitbox honesty,
    and output a 5-item combat QA scorecard.
KO: game-combat-feel-qa로 근접 적의 공격 4단계 타이밍과 히트박스 일치 여부를 점검하고
    5항목 전투 QA 점수표를 만들어줘.
```

처음 게임을 만든다면 순서를 이렇게 잡아 볼 수 있습니다. ① `game-design-loop`로 핵심 루프와 조작 변수를 정하고 → ② `game-level-design-graybox`로 레벨을 종이·박스 단계에서 점검 → ③ 만드는 동안 `game-2d-pixel-craft`·`game-shader-webgl-effects`·`game-ui-motion-polish`로 화면을 다듬고 → ④ `game-combat-feel-qa`·`game-visual-critic-loop`·`game-perf-profiling-budget`으로 검수 → ⑤ `game-license-auditor`→`game-trailer-capture-kit`→`game-release-store-kit` 순으로 출시 패키지를 만듭니다.

### ④ 기여·검증 스크립트

```bash
python3 scripts/validate_skills.py
```

이 저장소의 유일한 코드입니다. ① `skills/` 아래 24개 `SKILL.md`의 YAML 머리말(`name`=폴더 이름, 비지 않은 `description`) ② README·CONTRIBUTING·카탈로그·SKILL.md의 상대 링크 존재 ③ 공개 파일에 개인 로컬 경로·이메일·강의 관련 토큰이 들어갔는지 스캔 ④ 46개 저장소가 `README.md`·`README.ko.md`·`docs/SKILLS_CATALOG.en.md`·`docs/SKILLS_CATALOG.ko.md` 네 문서에 모두 있는지를 봅니다. 본지가 저장소 파일을 받아 그대로 실행했을 때 이렇게 출력됐습니다.

```text
VALIDATION PASSED: 24 skills, 29 markdown files, 46 repos verified across all 4 docs, 0 privacy/lecture leaks.
```

설치 명령은 README에 적힌 그대로이며, 본지가 실제로 에이전트에 설치까지 해 보지는 않았습니다. 처음에는 테스트 프로젝트에서 `npx skills add`로 받아 설치된 `SKILL.md`를 눈으로 확인하는 편이 안전합니다.

## 보안 · 라이선스 · 운영 시 주의사항

- **아침에 열린 신생 저장소입니다.** 2026-12-28 07:27 KST 생성, 커밋 3개, 기여자 1명, ★ 6 · 포크 0 · 릴리스·태그 0, CI 없음. `main` 브랜치가 곧 최신 버전입니다. 도입할 때는 `88fa88b` 같은 커밋 SHA를 적어 두거나 받은 폴더를 직접 읽고 고정하세요.
- **스킬은 프롬프트 지침이지 실행 코드가 아닙니다.** 24개 `SKILL.md`에는 스크립트·훅·MCP 설정·번들 에셋이 없습니다(파일 하나씩, 44~55줄). 에이전트가 절차를 따라 답하는 방식이므로 결과의 정확성은 사람이 검수해야 합니다. 예를 들어 `game-combat-feel-qa`의 히트스톱 `40–100 ms`도 “일반적인 값(typical)”이라는 단서가 붙은 출발점이지 절대 기준이 아닙니다. 에이전트가 내놓은 수치·타이밍·점수표를 그대로 릴리스 문서나 QA 증적으로 옮기지 마세요.
- **라이선스 신호등은 참고용입니다.** 🟢 38 · 🟡 2 · 🔴 6은 저장소가 2026-12-28에 원문을 보고 붙인 판정입니다. 실제 배포 전에는 각 저장소의 `LICENSE` 원문을 직접 확인하세요. 🟡 두 곳은 데이터·Commons Clause 조건이 붙어 있고, 🔴 6곳은 GPL-3.0·사용권 없음·재사용 금지·미확인입니다. `game-license-auditor` 스킬도 같은 원칙(애매하면 사람의 법률 검토, 법률 검토를 지어내지 말 것)을 말합니다.
- **대표 라이선스만 보면 놓치는 파이프라인 조건이 있습니다.** MocapAnything(🟡)은 학습·전처리에 쓰는 `RMBG-1.4`와 Truebones 데이터를 제외하고 출시 전 상업 조건을 다시 확인하라고 카탈로그에 적어 두었습니다. 코드 대부분이 MIT여도 모델 가중치·샘플 데이터·폰트 임베딩 조건이 따로 붙을 수 있습니다.
- **46종 전체가 “무료로 상업 게임에 쓸 수 있다”는 뜻이 아닙니다.** 🟢도 저작권 표시와 라이선스 원문 보존이 조건이고, 🟡는 조건 확인, 🔴는 구경·참고 전용입니다. 46곳의 라이선스 표기는 본지가 GitHub API로 대조해 일치를 확인했지만, API의 라이선스 필드는 요약일 뿐이라 원문을 대신하지 못합니다.
- **설치 도구가 제3자입니다.** `npx skills`는 Vercel Labs의 CLI이고, 저장소는 그 CLI의 `--skill`·`--global` 플래그를 안내합니다. 받는 저장소는 GitHub의 `main`이라 언제든 바뀔 수 있으니 처음에는 테스트 프로젝트에서 돌려 보세요.
- **개인·커뮤니티 저장소입니다.** 기업 공식 저장소가 아니고 이슈 대응·유지보수도 기여자 1명에게 달려 있습니다. `CONTRIBUTING.md`에는 새 스킬을 더할 때 한·영 양쪽 카탈로그를 함께 고치고 `python3 scripts/validate_skills.py`를 통과시키라고 적혀 있습니다. 검증 스크립트는 개인 경로(`/Users/`)·이메일·특정 강의 토큰이 공개 파일에 들어가지 않았는지도 스캔합니다.
- **스킬이 에이전트에게 무엇을 시키는지 먼저 읽으세요.** 스킬은 지침이라 에이전트가 어떤 명령·파일 읽기·네트워크 호출을 하게 될지 사람이 확인해야 합니다. 24개 파일은 합쳐도 약 78KB이고 한 개가 3~4KB라 전부 읽는 데 부담이 적습니다. 사내 코드에 적용하기 전에는 해당 스킬의 `Workflow`와 `QA Checklist`를 직접 확인하세요.

## 오늘의 실무 포인트 (인사이트)

**첫째, 게임 개발의 실제 순서를 그대로 스킬 축으로 삼았습니다.** 24종은 기획·레벨·밸런스·AI(6) → 그래픽·모션·사운드(7) → 전투·카메라·물리·엔지니어링(6) → 성능·접근성·라이선스·출시(5)로 나뉩니다. 앞 단계에서 정하고 뒤 단계에서 검수한다는 제작 흐름과 같고, 24개 이름이 모두 `game-`으로 시작해 스킬 목록이 한눈에 게임용으로 묶입니다. `description`의 한국어 키워드 덕분에 “전투 타격감 점검해 줘”처럼 한국어로 물어도 에이전트가 찾아냅니다. 24개 모두에 영어·한국어 프롬프트 예시를 한 쌍씩 넣은 것도 실무에서 바로 효과가 나는 선택입니다.

**둘째, “46종은 도구가 아니라 라이선스 판정표”라는 점이 이 저장소의 진짜 차이입니다.** AI 코딩으로 남의 코드·에셋·모델을 빌려오는 일이 흔해졌는데, 정작 사람들이 잘 안 보는 것이 라이선스입니다. 이 저장소는 목록을 🟢·🟡·🔴로 나누고 “부품만 따로 판매 불가(Commons Clause)”, “`RMBG-1.4`·Truebones 제외” 같은 함정을 항목마다 적었습니다. 물론 그 신호등도 남의 판단이므로, `game-license-auditor` 스킬이 시키는 대로 **내 저장소의 외부 항목을 전수 목록화하고 원문을 확인하는 일**은 여전히 내 몫입니다.

**셋째, 검증 스크립트는 “기계가 볼 수 있는 것”만 봅니다.** 24개 머리말 일치, 상대 링크 존재, 46개 저장소가 네 문서에 모두 있는지, 개인 정보·강의 토큰 누출은 자동으로 잡아 주지만(실행 결과 통과), 스킬 내용의 정확성과 품질은 판정하지 못합니다. 그래서 별 6개·릴리스 0개인 신생 저장소를 쓸 때는 검증 통과만 믿지 말고 `SKILL.md`를 직접 읽어 기준이 내 프로젝트에 맞는지 봐야 합니다.

**넷째, 이미 다룬 프로젝트와 대조하는 것이 큐레이션 품질을 가늠하는 빠른 기준입니다.** 이 블로그에서 깊게 읽어 본 `pbakaus/impeccable`(#14)과 `heygen-com/hyperframes`(#19)가 목록 A·B에 그대로 들어 있고, 그 둘의 라이선스(Apache-2.0)와 성격도 카탈로그와 일치했습니다. 반대로 Agent Sprite Forge·mattpocock/skills·VoltAgent 디렉터리는 목록에 없습니다. 46개 목록을 아주 신뢰하기보다는 “읽어 본 것에서 어긋나지 않는가”를 먼저 보는 편이 현실적입니다.

**다섯째, 라이선스 신호등을 받아도 사람의 최종 확인은 남습니다.** 본지가 GitHub API로 45개 GitHub 저장소를 대조한 결과 라이선스 표기는 카탈로그와 일치했고, 🟡 두 곳은 GitHub가 `Other`로 분류하는 커스텀 조건이었습니다. 다만 별 수·이슈·유지보수는 계속 변하고, 한 저장소가 🟢여도 그 안의 모델·데이터가 별도 조건을 가질 수 있습니다. “신호등 = 배포 전 원문 확인의 시작점”으로 읽어야 합니다.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요? 라이선스는 어떻게 되나요?

저장소의 자체 제작 스킬·문서·스크립트는 **MIT**(Copyright (c) 2026 game-agent-skills contributors)입니다. 외부 오픈소스 46종은 각 저장소의 라이선스를 따르며, 46종 전체가 한 가지 라이선스인 것은 아닙니다.

### Q. 이 저장소가 게임을 만들어 주나요?

아닙니다. 24개 `SKILL.md`는 게임 개발 절차와 체크리스트를 적은 **프롬프트 지침**입니다. 그림을 그려 주는 모델이나 엔진 코드는 없고, 설치한 에이전트가 그 절차를 따라 작성·검수합니다. 실제로 만들려면 Godot·Three.js·Phaser 같은 엔진·라이브러리는 카탈로그의 46종(🟢)에서 고르고, 그림·사운드·영상 도구는 따로 붙여야 합니다.

### Q. 어떤 에이전트에서 쓸 수 있나요?

README는 **Claude Code, Google Antigravity, Cursor, Codex, Gemini CLI**를 지원 대상으로 적습니다. 스킬이 `SKILL.md` 지침서이므로 같은 형식의 스킬을 읽는 에이전트이면 대체로 쓸 수 있습니다.

### Q. 설치는 어떻게 하나요?

`npx skills add johunsang/game-agent-skills`로 24종을 한 번에 설치합니다. 하나만 고르려면 `--skill game-combat-feel-qa`, 전역 설치하려면 `--global`을 붙입니다. `git clone`한 뒤 `skills/*`를 `~/.agents/skills/`, `~/.claude/skills/`, `~/.cursor/skills/` 중 하나로 복사해도 됩니다.

### Q. 스킬은 몇 개이고 어떻게 나뉘나요?

**24종**입니다. 1단계 기획·레벨·밸런스·AI 6종, 2단계 그래픽·3D·2D·모션·사운드 7종, 3단계 전투·카메라·물리·엔지니어링 6종, 4단계 성능·접근성·라이선스·출시 5종입니다.

### Q. 46종은 모두 상업 게임에 써도 되나요?

아닙니다. 🟢 사용 가능 38 · 🟡 조건 확인 2 · 🔴 참고 전용 6입니다. 🟢도 저작권 표시·라이선스 원문 보존이 조건이고, 🟡 두 곳(`MocapAnything`, `canvas-ui`)은 데이터·Commons Clause 조건을 확인해야 하며, 🔴 6곳은 GPL-3.0·사용권 없음·재사용 금지·미확인이라 상업 게임에 넣지 말아야 합니다. 배포 전 원문 확인은 필수입니다.

### Q. 한국어로 시켜도 되나요?

됩니다. 24개 스킬의 `description`에 모두 영어 설명과 한국어 키워드가 들어 있고, 스킬마다 한국어 프롬프트 예시가 영어와 한 쌍으로 있습니다. 예: “game-combat-feel-qa로 근접 적의 공격 4단계 타이밍과 히트박스 일치 여부를 점검하고 5항목 전투 QA 점수표를 만들어줘.”

### Q. 최신 버전이나 업데이트는 어떻게 확인하나요?

릴리스와 태그가 없어 버전 번호가 없습니다. 2026-12-28 08:37 KST 기준 최신 커밋은 `88fa88b`이고 `main`이 곧 최신입니다. 재현성이 필요하면 커밋 SHA를 적어 두고 그 시점으로 고정하세요.

### Q. 라이선스 신호등이 틀릴 수도 있나요?

가능합니다. 신호등은 저장소가 확인한 시점의 참고 판정이고, 라이선스는 저장소 쪽에서 바뀔 수도 있습니다. 본지가 GitHub API로 확인했을 때 45개 GitHub 저장소의 표기는 카탈로그와 일치했고 🟡 두 곳은 GitHub가 `Other`로 분류하는 조건부 라이선스였습니다. 배포 전 각 저장소의 `LICENSE` 원문을 확인하세요.

## 원문 및 관련 링크

- GitHub 저장소: [https://github.com/johunsang/game-agent-skills](https://github.com/johunsang/game-agent-skills) · [README.ko.md](https://github.com/johunsang/game-agent-skills/blob/main/README.ko.md) · [README.md](https://github.com/johunsang/game-agent-skills/blob/main/README.md) · [LICENSE](https://github.com/johunsang/game-agent-skills/blob/main/LICENSE) · [CONTRIBUTING.md](https://github.com/johunsang/game-agent-skills/blob/main/CONTRIBUTING.md) · [scripts/validate_skills.py](https://github.com/johunsang/game-agent-skills/blob/main/scripts/validate_skills.py) · [커밋 `88fa88b`](https://github.com/johunsang/game-agent-skills/commit/88fa88b)
- 상세 카탈로그: [SKILLS_CATALOG.ko.md](https://github.com/johunsang/game-agent-skills/blob/main/docs/SKILLS_CATALOG.ko.md) · [SKILLS_CATALOG.en.md](https://github.com/johunsang/game-agent-skills/blob/main/docs/SKILLS_CATALOG.en.md)
- 스킬 폴더: [skills/](https://github.com/johunsang/game-agent-skills/tree/main/skills) — [game-design-loop](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-design-loop/SKILL.md) · [game-combat-feel-qa](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-combat-feel-qa/SKILL.md) · [game-2d-pixel-craft](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-2d-pixel-craft/SKILL.md) · [game-perf-profiling-budget](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-perf-profiling-budget/SKILL.md) · [game-license-auditor](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-license-auditor/SKILL.md) · [game-release-store-kit](https://github.com/johunsang/game-agent-skills/blob/main/skills/game-release-store-kit/SKILL.md)
- 큐레이션 대표 프로젝트: [pbakaus/impeccable](https://github.com/pbakaus/impeccable) · [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) · [godotengine/godot](https://github.com/godotengine/godot) · [mrdoob/three.js](https://github.com/mrdoob/three.js) · [phaserjs/phaser](https://github.com/phaserjs/phaser) · [emilkowalski/skills](https://github.com/emilkowalski/skills)
- 관련 글: [VoltAgent/claude-code-skills — 공식 팀이 만든 1,800+ AI 에이전트 스킬 모음](/claude-code-skills-directory/) · [impeccable — AI 코딩 에이전트의 'AI 슬롭' UI를 잡는 디자인 어휘·Rust 디텍터 엔진](/impeccable-design-vocabulary-coding-agent/) · [Agent Sprite Forge — 2D 게임 아트 에이전트 스킬](/agent-sprite-forge-2d-game-art-skills/) · [mattpocock/skills — 실제 엔지니어링을 위한 에이전트 스킬 27종](/mattpocock-skills-for-real-engineers/) · [HyperFrames — HTML을 쓰면 MP4가 되는 HeyGen의 오픈소스 AI 영상 편집기](/heygen-hyperframes-ai-video-editor/)

> 기준: 저장소 메타데이터(별 6 · 포크 0 · 열린 이슈 0 · 구독자 0 · 기여자 1명(`johunsang`) · 생성 2026-12-28 07:27 KST · `pushed_at` 2026-12-28 08:37 KST · `main` 커밋 3개 · 최신 커밋 `88fa88b` · 릴리스·태그 0 · 언어 Python · 라이선스 MIT · 저장소 크기 88KB · 파일 32개)는 2026-12-28 10:08 KST GitHub API 조회 값이며, 24개 `SKILL.md`의 머리말·구성과 46개 큐레이션 항목은 같은 날 `README.md`·`README.ko.md`·`docs/SKILLS_CATALOG.en.md`·`docs/SKILLS_CATALOG.ko.md`·`CONTRIBUTING.md`·`scripts/validate_skills.py`를 직접 확인하고, 저장소의 `python3 scripts/validate_skills.py` 실행 결과(`VALIDATION PASSED: 24 skills, 29 markdown files, 46 repos verified across all 4 docs, 0 privacy/lecture leaks.`)와 45개 GitHub 저장소의 라이선스 API 조회로 대조해 정리했습니다. 수치·라이선스는 발행 직후에도 변할 수 있으므로 설치 전 원문 README와 각 저장소의 라이선스를 다시 확인하세요.
