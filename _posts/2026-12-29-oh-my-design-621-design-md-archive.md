---
layout: post
title: "[무료 학습] oh-my-design.kr — 토스·당근·KRDS 포함 621곳의 DESIGN.md 아카이브"
description: "oh-my-design.kr이 토스·당근·KRDS 등 기업 621곳의 색상·글꼴·컴포넌트를 DESIGN.md 한 파일로 정리했습니다. Claude Code·Cursor·Codex 설치 명령과 라이선스·상표권 주의점, 실무 활용법을 팩트체크했습니다."
date: 2026-12-29 20:46:00 +0900
categories: ["무료 학습"]
tags: ["무료학습", "디자인시스템", "디자인토큰", "ClaudeCode", "AI코딩", "프론트엔드"]
image:
  path: /images/oh-my-design-2026-12-29.png
  alt: "oh-my-design DESIGN.md 아카이브 대표 이미지 — 색상 팔레트 칩과 UI 컴포넌트 와이어프레임, 타이포그래피 스케일이 담긴 디자인 명세 카드들이 밝은 회색 바닥에 펼쳐진 모습"
permalink: /oh-my-design-621-design-md-archive/
---

AI 코딩 에이전트에게 **"토스 스타일로 만들어 줘"**라고 하면 결과는 늘 비슷한 기본값으로 흘러갑니다. 어느 모델이든 같은 둥근 카드, 같은 보라색 그라데이션, 같은 Inter 폰트가 나오는 이유는 간단합니다. 에이전트가 **"토스답다"는 게 구체적으로 어떤 색·글꼴·간격·상태인지 모르기** 때문입니다.

[oh-my-design](https://oh-my-design.kr/ko/design-systems)은 이 간극을 메우는 **DESIGN.md 아카이브**입니다. **토스·Apple·당근·KRDS·카카오·삼성전자·배달의민족·네이버**를 비롯한 국내외 기업·서비스 **621곳**의 색상·글꼴·컴포넌트·보이스·금지 규칙을 **`DESIGN.md` 한 파일씩**으로 정리해 두었습니다. 사이트는 스스로를 **"한·중·일 화면을 위한 진짜 디자인 시스템"**이라고 소개하며, 값마다 출처를 적고 **확인하지 못한 값은 비워 두는 것**을 원칙으로 합니다.

2026년 12월 29일 오후에 `oh-my-design.kr/ko/design-systems`와 메인·토스·KRDS 상세 페이지, GitHub 저장소(`kwakseongjae/oh-my-design`), npm 패키지 정보, 공식 설치 문서를 직접 열어 확인했습니다. 결론부터 말하면 **무료(MIT)·계정 불필요·API 키 불필요**이고, 프로젝트 루트에서 **`npx oh-my-design-cli@latest` 한 줄**로 Claude Code·Codex·OpenCode·Cursor에 스킬과 아카이브가 설치됩니다. 다만 **MIT는 도구 코드에 대한 라이선스**이고, DESIGN.md 속 디자인과 로고는 각 기업의 자산이므로 그대로 복제하는 용도로 쓰면 안 된다는 점을 먼저 짚어 둡니다.

> **이미지 안내**: 맨 위 대표 이미지는 이 글을 위해 AI로 생성한 텍스트 없는 에디토리얼 일러스트(16:9, 1344×756)로, 색상 팔레트 칩·UI 컴포넌트 와이어프레임·타이포그래피 스케일이 담긴 디자인 명세 카드들이 밝은 회색 바닥에 펼쳐진 모습입니다. 본문 중간에는 2026-12-29 20:46 KST에 `oh-my-design.kr/ko/design-systems` 첫 화면을 직접 접속해 찍은 스크린샷을 넣었습니다.

## 3줄 핵심 요약

- **621곳을 한 파일씩**: 토스·Apple·당근·KRDS·카카오·삼성전자·배달의민족·네이버부터 해외 서비스까지, 색상·글꼴·컴포넌트·보이스·주의점을 `DESIGN.md` 한 파일로 정리했습니다. 값마다 출처와 검증일이 붙고, 확인하지 못한 값은 추측하지 않고 비웁니다.
- **한 줄 설치로 코딩 에이전트에 적용**: 프로젝트 루트에서 `npx oh-my-design-cli@latest`를 한 번 실행하면 Claude Code·Codex·OpenCode·Cursor에 **스킬 33개(공개 12개)·서브에이전트 20개(Claude Code 기준)·DESIGN.md 621개 오프라인 카탈로그**가 설치됩니다. "이 DESIGN.md로 홈 화면 만들어줘"처럼 한 문장으로 적용하고, CLI 없이 `oh-my-design.kr/<id>/design.md` 원문을 직접 받아도 됩니다.
- **무료·MIT지만 '복제 허가'는 아님**: MIT는 CLI·스킬·사이트 코드에 대한 것이고, DESIGN.md는 기업 공식 문서가 아닌 **공개 페이지·공식 문서 기반 재구성**이며 디자인과 로고는 각 기업 소유입니다. 실서비스에는 토큰·원칙만 참고하고 브랜드 폰트·로고·고유 자산은 그대로 쓰지 마세요.

## 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 이름 | oh-my-design (`oh-my-design.kr`) — "한·중·일 화면을 위한 진짜 디자인 시스템" |
| 성격 | 실제 기업·서비스의 `DESIGN.md`(디자인 시스템 명세 마크다운) 아카이브 + 코딩 에이전트용 프론트엔드 스킬 |
| 규모 | `DESIGN.md` **621개** · **14개 분야** · 5개 지역(한국·일본·대만·중국·기타) · 서비스 12곳의 실제 화면 137개 |
| 만든 사람 | 곽성재([kwakseongjae](https://github.com/kwakseongjae)) — GitHub 저장소 `kwakseongjae/oh-my-design` |
| 라이선스 | **MIT** (CLI·스킬·사이트 코드·저장소) · 각 DESIGN.md의 디자인·로고는 해당 기업 소유 |
| 비용 | **무료** · 계정·로그인 불필요 · API 키 불필요 · MCP 서버 불필요 |
| 설치 | `npx oh-my-design-cli@latest` (npm `oh-my-design-cli` v2.0.6) |
| 지원 에이전트 | Claude Code · Codex · OpenCode · Cursor |
| 함께 설치되는 것 | 스킬 33개(공개 12개) · 서브에이전트 20개 · 활성화 훅 4개(Claude Code 기준) · DESIGN.md 621개 오프라인 카탈로그 |
| 언어 | 한국어 · English · 日本語 · 繁體中文 |
| 확인 시점 | 2026-12-29 · GitHub ★ 686 · fork 55 · npm 최근 주 3,575회 / 최근 30일 12,503회 다운로드 |

> 기준: 2026-12-29 20시경 `oh-my-design.kr` 아카이브·메인·상세 페이지, GitHub API, npm registry·다운로드 API 응답을 직접 확인한 값입니다. GitHub 수치는 이 글을 쓰는 시점의 스냅샷이고, npm 다운로드 수는 2026-12-22~28(주)과 2026-11-29~12-28(30일) 집계입니다.

## 무엇이 들어 있나 — 14개 분야, 621개 DESIGN.md

아카이브 페이지의 분야 필터는 **컨슈머 테크 · 핀테크 · 커머스 · AI · SaaS · 생산성 · 개발 도구 · 교육 · 모빌리티 · 백엔드·데브옵스 · 헬스케어 · 디자인 도구 · 마케팅 · 공공**으로 14개이고, 지역 필터는 **한국 · 일본 · 대만 · 중국 · 기타** 5개입니다. 이름 그대로 한국·일본·중국·대만 서비스의 비중이 큽니다.

### 인기 TOP 15 (2026-12-29 기준)

아카이브 카드에 표시된 **'설치' 수** 순으로 정리했습니다. 사이트는 이 숫자를 카드 설명에서 **"복사·내려받기·설치 명령 복사를 합친 수"**라고 정의합니다. 실제 프로젝트 설치 수나 npm 다운로드 수와는 다른 지표입니다.

| 순위 | 서비스 | 분야 | 설치 수 |
| :---: | :--- | :--- | ---: |
| 1 | 토스 | 핀테크 | 9,544 |
| 2 | Apple | 컨슈머 테크 | 4,207 |
| 3 | 당근 | 컨슈머 테크 | 2,781 |
| 4 | KRDS (대한민국 정부 디자인 시스템) | 공공 | 1,806 |
| 5 | 카카오 | 컨슈머 테크 | 1,196 |
| 6 | 삼성전자 | 컨슈머 테크 | 1,095 |
| 7 | 배달의민족 | 컨슈머 테크 | 1,078 |
| 8 | 네이버 | 컨슈머 테크 | 873 |
| 9 | Hyundai Card | 핀테크 | 622 |
| 10 | 29CM | 커머스 | 612 |
| 11 | Banksalad | 핀테크 | 533 |
| 12 | 토스뱅크 | 핀테크 | 520 |
| 13 | 오늘의집 | 컨슈머 테크 | 459 |
| 14 | 현대자동차 | 모빌리티 | 452 |
| 15 | 카카오뱅크 | 핀테크 | 418 |

그 뒤로 **여기어때 388 · Notion 376 · 쏘카 375 · 원티드 358 · Olive Young 358 · 컬리 334 · 네이버페이 323 · 무신사 274 · 토스증권 258 · KREAM 248** 순으로 이어집니다. 국내 서비스가 상위권을 채운 가운데 해외 서비스로는 **Apple(2위) · Notion · Linear · Figma · Vercel · Netflix · Spotify · OpenAI · Claude · Stripe** 등이 눈에 띕니다.

### 분야별 대표 서비스

| 분야 | 대표 서비스 (괄호 안은 설치 수) |
| :--- | :--- |
| 핀테크 | 토스(9,544) · Hyundai Card(622) · Banksalad(533) · 토스뱅크(520) · 카카오뱅크(418) · 네이버페이(323) · 토스증권(258) · K bank(98) |
| 컨슈머 테크 | Apple(4,207) · 당근(2,781) · 카카오(1,196) · 삼성전자(1,095) · 배달의민족(1,078) · 네이버(873) · 오늘의집(459) · 여기어때(388) · 쏘카(375) · 넥슨(184) |
| 공공 | KRDS(1,806) |
| 커머스 | 29CM(612) · Olive Young(358) · 컬리(334) · 무신사(274) · KREAM(248) · Ably(231) · 쿠팡(189) · 지그재그(178) |
| 모빌리티 | 현대자동차(452) · 기아(174) · Tesla(120) · TMAP(84) |
| 생산성 | Notion(376) · 원티드(358) · Linear(213) · 리멤버(115) |
| AI | Claude / Anthropic(173) · OpenAI(123) · Upstage(103) |
| 디자인 도구 | Figma(189) |
| 개발 도구 | Vercel(185) |
| SaaS | Channel Talk(195) · flex(131) · 모두싸인(86) |
| 교육 | 멋쟁이사자처럼(200) · Duolingo(166) · 밀리의서재(138) · 엘리스(121) · 인프런(87) |
| 백엔드·데브옵스 | NHN Cloud(133) |
| 헬스케어 | 닥터다이어리(83) |
| 마케팅 | 데이터라이즈(72) |

### DESIGN.md 한 파일에는 무엇이 들었나 — 토스 편을 열어 보면

토스의 `DESIGN.md`는 약 **28.6 KB**(28,559바이트)짜리 마크다운 파일입니다. 맨 위 YAML 메타데이터에 역할별 색상(`primary: #3182f6`, `foreground: #191f28`, `surface: #f2f4f6` 등)과 grey·blue·red·orange·yellow·green·teal·purple 50~900 열 단계 팔레트, 타이포그래피 토큰(`t1`~`t7`, `st1`~`st13`), 컴포넌트 값이 들어 있고, 본문은 다음 순서로 이어집니다.

- **Overview** — Visual Theme & Atmosphere, Primary tasks, Brand Narrative, Principles, Personas
- **Colors · Typography · Layout · Elevation & Depth · Motion & Easing** — 검증된 값과 "공식 토큰이 아닌 것"을 구분해 표기
- **Components** — TDS Mobile 버튼(xlarge 56px 높이·16px 라운드·17px/600), `toss.im` 마케팅 CTA(`#e8f3ff`/`#1b64da`·40px·7px 라운드) 등 측정된 값과 상태 계약
- **Do's and Don'ts · Voice & Tone · CJK Typesetting · Agent Prompt Guide** — 에이전트가 바로 읽고 따를 지침
- **Governance** — Known Gaps(검증 한계), 검증일(2026-10-13)과 재검증 예정일(2027-01-07)

토스 편의 대표 값은 다음과 같습니다.

| 항목 | 값 |
| :--- | :--- |
| 인터랙션 블루(프로덕트) | `#3182f6` (blue500), hover `#2272eb` |
| 본문·배경 | foreground `#191f28` · body `#4e5968` · muted `#8b95a1` · surface `#f2f4f6` · border `#e5e8eb` |
| TDS Mobile 버튼 xlarge | 배경 `#3182f6` · 글자 `#ffffff` · 높이 56px · 라운드 16px · 17px/600 |
| `toss.im` 마케팅 CTA | 배경 `#e8f3ff` · 글자 `#1b64da` · 높이 40px · 라운드 7px · 15px/600 |
| 대표 글꼴 | Toss Product Sans (브랜드 폰트, 재배포 라이선스 미확인) · 대체 글꼴 IBM Plex Sans + Pretendard Variable |
| 팔레트 | grey·blue·red·orange·yellow·green·teal·purple 각 50~900 10단계 |
| 컴포넌트 측정 범위 | TDS 공개 43개 중 Button·Badge·Text Field·Agreement 4개 측정 |

KRDS 편은 행정안전부가 2024년 4월 공개한 범정부 UI/UX 디자인 시스템을 다룹니다. 정부 블루 `#256EF4`, 글꼴 **Pretendard GOV**, 본문 17px/1.5, 11단계 명도 팔레트와 매직 넘버 대비 규칙, 선명한 화면(고대비) 모드, **KWCAG 2.1 / WCAG 2.1 AA** 준수를 토큰·컴포넌트 단계부터 전제로 합니다.

![oh-my-design.kr DESIGN.md 아카이브 첫 화면 — 상단에 "DESIGN.md 아카이브" 제목과 "잘 만든 서비스 621곳의 색상·글꼴·컴포넌트를 DESIGN.md 한 파일씩으로 정리했어요" 안내, 검색창과 지역·분야·설치순 필터, 토스(9,544)·Apple(4,207)·당근(2,781)·KRDS(1,806)·카카오(1,196)·삼성전자(1,095)·배달의민족(1,078)·네이버(873) 카드가 보인다](/images/oh-my-design-site-2026-12-29.png)

## 코딩 에이전트에 적용하는 방법

### 1단계 — 프로젝트 루트에서 한 번 설치

```bash
npx oh-my-design-cli@latest
```

설치 프로그램이 프로젝트에 있는 코딩 에이전트를 찾아, 각자의 형식으로 스킬·서브에이전트·DESIGN.md 카탈로그를 씁니다. 설치 뒤에는 **에이전트를 재시작**해야 스킬과 서브에이전트가 로드됩니다(Claude Code는 Cmd+Q 후 재실행). 빠진 것이 없는지 확인하려면 `doctor`를 실행합니다.

```bash
npx oh-my-design-cli@latest doctor
```

사이트와 설치 문서 모두 **API 키도, 데몬도, MCP 서버도 필요 없다**고 명시합니다. 설치가 하는 일은 마크다운 파일 복사뿐이고, API 호출이 없으며 아무것도 로컬 밖으로 나가지 않습니다. 추론은 이미 쓰고 있는 코딩 에이전트가 담당합니다.

### 에이전트별 설치 내용

| 에이전트 | 설치 위치 · 내용 |
| :--- | :--- |
| **Claude Code** (기본값) | `.claude/` 아래 스킬 33개 · 서브에이전트 20개 · 활성화 훅 4개 · 오프라인 카탈로그 |
| **Codex** | `.agents/skills/` 스킬 · `.codex/agents/` 서브에이전트 역할 · `.codex/data/` 카탈로그 (프로젝트 로컬 역할은 trust(신뢰) 후 로드) |
| **OpenCode** | `.opencode/{skills,agents,data}/` (전역 설치는 `~/.config/opencode/`) |
| **Cursor** | `.cursor/skills/` Agent Skills · `.cursor/rules/omd-design.mdc` 규칙 · 공유 카탈로그 `.claude/data` — 서브에이전트·훅은 없음 |

### 2단계 — 한 문장으로 적용

설치하고 재시작한 뒤에는 이렇게 한 문장으로 시작합니다. 사이트가 안내하는 첫 문장 예시는 **"Set up a Toss-inspired design system for a family meal-tracking app. Ask before writing DESIGN.md."**이고, 이어서 **"Using this DESIGN.md, design the home screen."**이라고 하면 됩니다. 한국어로는 **"이 DESIGN.md로 홈 화면 만들어줘"**나 **"토스 스타일로 송금 완료 카드 만들어줘"**처럼 말해도 됩니다.

역할은 스킬이 나눠 맡습니다.

- **`omd-init`** — 아카이브에서 제품에 맞는 회사를 골라 프로젝트의 `DESIGN.md` 초안을 만들고, `CLAUDE.md`·`AGENTS.md`·Cursor 규칙을 연결합니다. 제품에 대해 묻기 전에 임의로 정하지 않습니다.
- **`omd-apply`** — "조금 더 따뜻하게"처럼 모호한 요청까지 포함해 모든 UI 변경을 `DESIGN.md` 값에 맞춥니다.
- **`omd-autopilot`** — 프롬프트 하나로 설계 판단 → 질문 한 묶음 → 실제 페이지 제작·검증까지 이어 갑니다.
- **`hangul`** — 한글 줄바꿈(단어 사이에서만 끊기), 자간·줄높이, 맞춤법·띄어쓰기, 한 화면 한 말투, 에러 문구까지 한글 웹 타이포그래피와 카피를 다룹니다.
- **`omd-humanize`** — 한국어·영어·일본어·중국어(간체·번체) 제품 문구를 현지인이 쓴 것처럼 다듬습니다. 사실·숫자·명령·링크는 건드리지 않습니다.
- **`omd-feel`** — 모션 타이밍, 이징, 탭 영역, 포커스 링, 표 숫자(tabular figures) 등 인터페이스 디테일 113개 규칙.
- **`omd-restraint` · `omd-slop-audit`** — "더 단순하게"를 수치로 측정하고, 카드 벽·아이콘 타일·브랜드 이유 없는 그라데이션 같은 AI 티 나는 화면을 규칙 ID와 줄 번호로 짚습니다.
- **`omd-landing` · `omd-shader-hero` · `omd-3d-hero` · `omd-cjk-type-shader`** — 랜딩 페이지와 히어로 연출. 공개 스킬은 총 12개이고, 워크플로가 내부적으로 부르는 스킬까지 합치면 33개입니다.

### 3단계 — CLI 없이 한 개만, 또는 MCP로

- **페이지에서 복사·내려받기**: 각 회사 페이지에서 `DESIGN.md`를 복사하거나 내려받아 에이전트에게 그대로 건넬 수 있습니다. 원문 주소 규칙은 `https://oh-my-design.kr/<id>/design.md`이고, 예를 들어 토스는 `https://oh-my-design.kr/toss/design.md`(28,559바이트), 토스 상세 페이지는 `https://oh-my-design.kr/ko/design-systems/toss`입니다.
- **읽기 전용 원격 MCP**: `https://oh-my-design.kr/api/mcp`(streamable HTTP, 읽기 전용, 로그인 없음)로 아카이브 검색과 토큰·컴포넌트 상태·화면을 조회할 수 있습니다. 로컬 MCP 서버는 필요 없습니다.
- **스킬 하나만 설치**: `npx skills add kwakseongjae/oh-my-design --skill omd-feel`처럼 개별 스킬만 추가할 수도 있습니다.
- **자주 쓰는 옵션**:

```bash
# 특정 에이전트에만, 질문 없이 전체 설치 (claude-code, codex, opencode, cursor)
npx oh-my-design-cli@latest install-skills --agent claude-code --all

# 전역(사용자 단위) 설치 — 훅과 설정은 건드리지 않음
npx oh-my-design-cli@latest install-skills --global

# 업데이트: 설치한 범위와 에이전트만 갱신, 직접 고친 파일은 유지(skipped-drift)
npx oh-my-design-cli@latest update

# 어떤 워크플로가 맡을지 모를 때: 붙여 넣을 프롬프트 한 개를 출력
npx oh-my-design-cli@latest workflows "improve our existing pricing page" --lang ko
```

> 참고: `update`는 직접 수정한 파일을 덮어쓰지 않고 `skipped-drift`로 남기며, `doctor`가 처리 방법을 알려 줍니다. 현재 프로젝트 버전은 `npx oh-my-design-cli --version`, 최신 버전은 `npm view oh-my-design-cli version`으로 확인합니다.

## 실무 활용 시 꼭 챙길 주의사항

- **기업 공식 문서가 아닙니다.** 사이트 FAQ는 각 파일을 **"공개 제품 페이지와 공식 문서로 만든 근거 기반 재구성(evidence-backed reconstruction)"**이라고 밝히고, **"회사의 공식 파일이 아니다(official file from the company가 아님)"**, 디자인은 해당 기업의 것이라고 명시합니다. 각 `DESIGN.md`의 Governance 섹션에도 같은 내용이 적혀 있습니다. 사내 디자인 가이드처럼 "공식"으로 인용하지 마세요.
- **MIT는 도구에 대한 라이선스입니다.** MIT는 CLI·스킬·사이트 코드·저장소에 적용됩니다. 아카이브의 각 DESIGN.md는 해당 기업의 디자인을 교육·참고 목적으로 재구성한 것이고, README도 **"reproduced here for educational reference"**라고 적습니다. 기업 로고·브랜드 자산·실제 화면(서비스 12곳, 137개)은 그 범위 밖이므로 상품·로고·화면을 그대로 복제해 자기 서비스처럼 내세우면 안 됩니다. 실서비스에는 **색·타이포·간격·상태·금지 목록 같은 토큰과 원칙만 참고**해 자기 브랜드로 다시 설계하세요.
- **브랜드 폰트를 그대로 설치하지 마세요.** 토스 편은 Toss Product Sans의 공개 재배포·라이선스 조건이 확인되지 않아 **"대부분의 도입자는 설치할 수 없다"**고 적고, 대체 글꼴로 **IBM Plex Sans(라틴) + Pretendard Variable(한글)**을 제시합니다. 안전한 기본값은 Noto Sans KR + Noto Sans이며, 어느 쪽도 브랜드 글꼴이라고 표기하면 안 됩니다.
- **검증 한계가 문서에 그대로 적혀 있습니다.** 토스 편 Known Gaps에는 ① `#3182f6` 위 흰 글씨 버튼 대비가 **3.71:1**로 WCAG AA(4.5:1) 미달이라 측정값 그대로 기록, ② TDS 공개 43개 컴포넌트 중 **4개만 측정**, ③ 그림자·모션 이징의 공식 수치 없음, ④ spacing·rounded 값은 TDS 토큰이 아니라 문서 페이지에서 측정한 군집, ⑤ 브랜드 폰트 라이선스 미확인 등이 적혀 있습니다. "검증된 값"이라도 범위가 제한적이므로 접근성·브랜드 규정은 자체 검수로 보완해야 합니다.
- **검증일과 재검증 예정일을 확인하세요.** 각 파일은 확인 날짜와 다시 확인할 날짜를 기록합니다. 토스는 **2026-10-13 확인, 2027-01-07 재검증 예정**입니다. 그 사이 실제 서비스가 바뀌었을 수 있으니 배포 전에는 기업의 공식 문서·현재 페이지를 한 번 더 대조하세요.
- **공공·접근성은 원문이 기준입니다.** KRDS 편은 행정안전부가 2024년 4월 공개한 범정부 UI/UX 디자인 시스템으로, 공공기관 웹·앱에는 장애인차별금지법(장차법)과 웹 접근성 국가표준 **KWCAG 2.1(KS X OT 0003) / WCAG 2.1 AA**, 사용자 글자 확대(90~150%), 선명한 화면 모드, 4px 포커스 표시가 기본 동작입니다. DESIGN.md 요약만 믿지 말고 `krds.go.kr` 공식 가이드와 접근성 검수를 병행하세요.
- **에이전트 보안·훅 권한을 검토하세요.** 설치는 마크다운 복사뿐이고 API 키도 필요 없습니다. 다만 Claude Code에는 **활성화 훅 4개**가 함께 설치되고 서브에이전트 20개가 추가되므로, 팀 정책에 따라 훅·권한을 검토하고 필요한 것만 남기세요. `--agent`로 특정 에이전트만 고르거나 `--global`(훅·설정 미변경)을 쓰는 것도 방법입니다. 커뮤니티 저장소이므로 설치 전 버전을 고정하고 변경 기록(CHANGELOG)을 확인하는 습관이 좋습니다.

## 오늘의 실무 포인트 (인사이트)

AI 에이전트가 만드는 UI의 문제는 모델 실력이 아니라 **기준의 부재**에서 옵니다. "토스처럼"이라고 말해도 색·글꼴·간격·상태·금지 목록이 문서로 고정돼 있지 않으면, 에이전트는 학습 데이터의 평균값으로 돌아갑니다. oh-my-design은 이 기준을 **`DESIGN.md`라는 한 장짜리 명세**로 만들어, 매 UI 변경마다 같은 기준을 읽게 합니다. [impeccable](/impeccable-design-vocabulary-coding-agent/)이 "AI 슬롭"을 감사하는 디자인 어휘라면, oh-my-design은 **다른 회사가 실제로 푼 디자인 문제의 레퍼런스**를 곁들인 셈입니다.

오늘 30분만 쓴다면 ① 프로젝트 루트에서 `npx oh-my-design-cli@latest`를 실행하고 `doctor`로 상태를 확인한 뒤, ② 에이전트에게 **"우리 프로젝트에 맞는 DESIGN.md를 토스 스타일에서 출발해 만들어 줘. 쓰기 전에 먼저 물어봐"**라고 해 `omd-init`으로 초안을 만들고, ③ **"이 DESIGN.md로 홈 화면 만들어줘"**로 `omd-apply`를 한 번 돌려 보는 세 단계가 가장 실합니다. 도구 설치가 부담스러우면 `https://oh-my-design.kr/toss/design.md` 원문 하나를 README에 첨부해 에이전트에게 읽히는 것부터 시작해도 됩니다. 621개는 복제 카탈로그가 아니라 **각 기업이 푼 디자인 문제의 해법 모음**으로 쓰는 것이 가장 오래 갑니다.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요? API 키나 계정이 필요한가요?

네, 무료입니다. 사이트 FAQ는 **"CLI는 MIT 라이선스이고 핵심 워크플로에는 API 키가 필요 없다"**, **"설치는 마크다운 파일만 복사하며 API 호출이 없고 아무것도 로컬 밖으로 나가지 않는다"**고 밝힙니다. 아카이브 열람·복사·내려받기·읽기 전용 MCP 모두 로그인과 API 키가 필요 없습니다.

### Q. 어떤 코딩 에이전트에서 쓸 수 있나요?

**Claude Code, Codex, OpenCode, Cursor**를 공식 지원합니다. Cursor는 Agent Skills·규칙·카탈로그만 받고 서브에이전트와 훅은 없으며, 훅은 Claude Code 전용입니다. 설치 프로그램이 기본값으로 프로젝트에서 감지한 모든 에이전트에 설치하고, `--agent claude-code`처럼 특정 에이전트만 고를 수도 있습니다.

### Q. DESIGN.md는 각 회사가 공식 배포한 파일인가요?

아닙니다. 사이트 FAQ와 각 파일의 Governance가 **"회사의 공식 파일이 아니라, 공개 제품 페이지와 공식 문서에서 확인한 값으로 만든 근거 기반 재구성"**이라고 명시합니다. 확인하지 못한 값은 추측하지 않고 비워 두며, 각 파일에는 확인 날짜와 재검증 예정일이 붙습니다.

### Q. 실제 서비스에 그대로 써도 되나요?

MIT는 CLI·스킬·사이트 코드에 대한 것이고, 디자인·로고·브랜드 자산은 각 기업 소유입니다. README는 아카이브를 **"교육·참고 목적"**으로 재현한 것이라고 적습니다. 특정 기업의 로고·브랜드 폰트·실제 화면을 그대로 복제하거나 그 서비스 이름을 걸고 배포하지 말고, 토큰·구성 원칙·금지 목록을 참고해 자기 브랜드의 디자인 시스템으로 다시 설계하세요.

### Q. 토스 스타일처럼 쓰려면 뭐라고 말해야 하나요?

설치 후 에이전트에게 **"Set up a Toss-inspired design system for a family meal-tracking app. Ask before writing DESIGN.md."** 또는 한국어로 **"토스 스타일로 우리 서비스 디자인 시스템 세워 줘. DESIGN.md를 쓰기 전에 먼저 물어봐"**라고 하면 `omd-init`이 아카이브에서 토스를 골라 프로젝트용 DESIGN.md를 만듭니다. 이후부터는 **"이 DESIGN.md로 홈 화면 만들어줘"**처럼 말하지 않아도 모든 UI 변경에 같은 기준이 적용됩니다.

### Q. CLI 없이 한 개만 쓸 수 있나요?

네. 각 회사 페이지에서 복사·내려받기 하거나, `https://oh-my-design.kr/<id>/design.md` 원문 주소로 바로 받습니다. 예를 들어 토스는 `https://oh-my-design.kr/toss/design.md`입니다. 에이전트가 MCP를 지원하면 `https://oh-my-design.kr/api/mcp`로 아카이브를 검색하게 할 수도 있습니다.

### Q. 숫자 '설치 9,544'는 무슨 뜻인가요?

아카이브 카드에 적힌 정의로는 **복사·내려받기·설치 명령 복사를 합친 수**입니다. 실제 프로젝트에 설치된 수나 npm 다운로드 수와는 다릅니다. 참고로 npm `oh-my-design-cli`는 2026-12-22~28 한 주 3,575회, 2026-11-29~12-28 30일간 12,503회 다운로드됐습니다.

### Q. 한국어·일본어·중국어 서비스도 있나요?

네. 사이트 이름 그대로 한·중·일 화면에 초점을 둡니다. 지역 필터는 한국·일본·대만·중국·기타 5개이고, 사이트 자체도 한국어·English·日本語·繁體中文 4개 언어로 제공됩니다. `hangul`, `omd-humanize`, `omd-cjk-type-shader` 스킬이 한·중·일 타이포그래피와 카피를 따로 다룹니다.

### Q. 얼마나 자주 업데이트되나요?

저장소는 2026-04-13에 만들어졌고 2026-12-29에도 커밋이 올라와 있습니다. npm 패키지 최신 버전은 v2.0.6입니다. 각 DESIGN.md에는 확인 날짜와 재검증 예정일이 기록되며, 프로젝트에 설치한 뒤에는 `npx oh-my-design-cli@latest update`로 갱신합니다.

## 관련 링크

- **oh-my-design 아카이브**: [https://oh-my-design.kr/ko/design-systems](https://oh-my-design.kr/ko/design-systems) · [메인](https://oh-my-design.kr/ko) · [서비스 화면 137개](https://oh-my-design.kr/ko/screens) · [문서](https://oh-my-design.kr/docs/ko) · [스킬 문서](https://oh-my-design.kr/docs/ko/skills)
- **토스 DESIGN.md**: [https://oh-my-design.kr/ko/design-systems/toss](https://oh-my-design.kr/ko/design-systems/toss) · 원문 [https://oh-my-design.kr/toss/design.md](https://oh-my-design.kr/toss/design.md)
- **KRDS DESIGN.md**: [https://oh-my-design.kr/ko/design-systems/krds](https://oh-my-design.kr/ko/design-systems/krds)
- **GitHub 저장소**: [kwakseongjae/oh-my-design](https://github.com/kwakseongjae/oh-my-design) · [MIT 라이선스](https://github.com/kwakseongjae/oh-my-design/blob/main/LICENSE)
- **npm 패키지**: [oh-my-design-cli](https://www.npmjs.com/package/oh-my-design-cli) (v2.0.6)
- **읽기 전용 MCP**: `https://oh-my-design.kr/api/mcp`
- **블로그**: [blog.oh-my-design.kr](https://blog.oh-my-design.kr)
- **관련 글**: [무료 학습 카테고리](/category/free-learning/) · [강의팔이가 절대 알면 안 되는 무료 자기계발 사이트 Top 5 (2026 팩트체크)](/free-self-improvement-sites-top5/) · [돈 아끼면서 실력 키우는 무료 교육 사이트 19곳 총정리 (2026 팩트체크)](/free-learning-education-sites-19/) · [impeccable — AI 코딩 에이전트가 만든 'AI 슬롭' UI를 잡는 디자인 어휘·Rust 디텍터 엔진](/impeccable-design-vocabulary-coding-agent/) · [google-gemini/demolab — Gemini 팀이 공개한 데모·프론트엔드·리서치 에이전트 스킬 4종](/google-gemini-demolab-agent-skills/) · [OpenGame GCD — 상업 무료 3D 캐릭터 2,375명·애니메이션 168종 + 무인증 MCP 서버](/opengame-gcd-free-3d-characters-mcp/) · [VoltAgent/claude-code-skills — 공식 팀이 만든 1,800+ AI 에이전트 스킬 모음](/claude-code-skills-directory/)

> 확인 기준: 2026-12-29 20시경 `oh-my-design.kr/ko/design-systems`, 메인, 토스·KRDS 상세 페이지, `oh-my-design.kr/toss/design.md`, 사이트 FAQ, GitHub API(`kwakseongjae/oh-my-design`), npm registry(`oh-my-design-cli` 2.0.6)와 다운로드 API, 저장소의 설치·스킬 문서를 직접 확인했습니다. 설치 수·GitHub 별·npm 다운로드 수는 그 시점의 스냅샷이며, 기업 디자인과 라이선스 조건은 바뀔 수 있으므로 실제 도입 전에 각 기업의 공식 안내를 다시 확인하세요.
