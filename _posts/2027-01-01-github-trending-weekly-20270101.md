---
layout: post
title: "[GitHub 트렌딩] 2027년 1월 1주차 주간 인기 프로젝트 TOP 10"
description: "[GitHub 트렌딩] 2027년 1월 1주차 GitHub Trending Weekly TOP 10을 정리했습니다. 뉴스 레이더 Horizon, 에이전트 스킬, 문서 파싱 MinerU, 자율 레드팀 Decepticon, GPU 렌더 엔진 raea까지 소개합니다."
date: 2027-01-01 07:55:00 +0900
future: false
categories: ["GitHub 트렌딩"]
tags: ["GitHub", "오픈소스", "트렌딩", "AI 에이전트", "보안", "Rust"]
image:
  path: /images/github-trending-2027-01-01.png
---

## 3줄 핵심 요약

- 이번 주 GitHub Trending Weekly 1위는 RSS·Hacker News·Reddit·X·GitHub 등 여러 소스를 모아 AI가 골라 주는 개인 뉴스 레이더 **Thysrael/Horizon**(누적 ★ 24,952, 이번 주 +★ 8,288)입니다.
- TOP 10 중 8개가 **Python**이고, 에이전트에 눈과 손을 붙여 주는 **에이전트 스킬·도구**(2D 게임 아트 `agent-sprite-forge`, UI/UX 디자인 `ui-ux-pro-max-skill`, 웹 역설계 `reverse-api-engineer`, 인터넷 읽기 `Agent-Reach`)와 문서 파싱 `MinerU`가 나란히 상위권에 올랐습니다.
- 보안 쪽에서는 자율 레드팀 에이전트 **BitterSecurity/Decepticon**(+★ 8,483)이 6위에 올라, AI 침투 테스트가 실험실 밖 실무 도구로 들어오는 흐름을 보여 줍니다.

> 기준: `github.com/trending?since=weekly` 조회 시점(2027-01-01 07:53 KST) 표시 순위 및 스타 수 기준. 순위와 주간 증가 스타는 조회 시점에 따라 달라질 수 있습니다.

## 한눈에 보는 TOP 10

| 순위 | 프로젝트 | 언어 | 누적 별 | 주간 별 | 한 줄 요약 |
| :---: | :--- | :---: | :---: | :---: | :--- |
| 1 | [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | Python | ★ 24,952 | +★ 8,288 | RSS·Hacker News·Reddit·X를 묶어 AI가 브리핑하는 개인 뉴스 레이더 |
| 2 | [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Python | ★ 15,896 | +★ 7,338 | 요청 한 줄로 2D 게임 캐릭터·맵·플레이 가능한 게임 아트 생성 |
| 3 | [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | Python | ★ 17,242 | +★ 7,506 | 웹사이트를 타입 안전 API 클라이언트로 역설계하는 에이전트 도구 |
| 4 | [opendatalab/MinerU](https://github.com/opendatalab/MinerU) | Python | ★ 90,532 | +★ 3,770 | PDF·오피스 문서를 LLM용 마크다운·JSON으로 변환하는 파서 |
| 5 | [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Python | ★ 131,757 | +★ 8,092 | X·레딧·유튜브·빌리빌리·샤오홍슈를 읽는 에이전트용 CLI |
| 6 | [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | ★ 33,125 | +★ 8,483 | 인가된 레드팀 침투 테스트용 자율 해킹 에이전트 |
| 7 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Python | ★ 177,327 | +★ 8,594 | 프로 수준 UI/UX 디자인 시스템을 생성하는 AI 스킬 |
| 8 | [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) | TypeScript | ★ 13,712 | +★ 2,377 | 캐릭터 시트·포즈·의상·인물 레퍼런스 7,162종과 ComfyUI 플러그인 |
| 9 | [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) | Python | ★ 9,776 | +★ 2,790 | LinkedIn 게시물·댓글을 내 말투로 쓰는 Claude/Codex 스킬 12종 |
| 10 | [shinyobjectz/raea](https://github.com/shinyobjectz/raea) | TypeScript | ★ 9,496 | +★ 2,202 | 내 GPU로 영상·모션그래픽·3D·게임을 렌더하는 엔진 |

---

## 프로젝트별 상세 설명

### 1. Thysrael/Horizon

**Python** · 누적 **★ 24,952** · 이번 주 **+★ 8,288** · 라이선스 **MIT**

<a href="https://github.com/Thysrael/Horizon" target="_blank" rel="noopener noreferrer"><img src="https://opengraph.githubassets.com/1/Thysrael/Horizon" alt="Thysrael/Horizon GitHub preview" style="border-radius:10px;border:1px solid #e5e7eb;max-width:100%;" /></a>

- **무슨 프로젝트인가?** RSS, Hacker News, Reddit, Telegram, X, GitHub, Bluesky, Mastodon, GDELT, Google News 등 흩어진 소스를 한곳에 모아 **프로필별 0~10점 기준으로 거르고 중복을 합쳐** 매일 영어·중국어 브리핑을 만들어 주는 개인용 AI 뉴스 레이더입니다. 결과는 마크다운, GitHub Pages, 이메일, 웹훅(Feishu/Lark·DingTalk·Slack·Discord), WeChat으로 내보낼 수 있습니다.
- **주목 포인트:** `tech-news`, `tech-blog`, `finance-news`, `science-news` 같은 기본 프로필이 있고, 마크다운만 고쳐 나만의 평가 기준을 만들 수 있습니다. 과거 브리핑 검색(`history_search`)과 웹 배경 조사로 맥락을 보강하고, CLI·MCP·에이전트 스킬(`npx skills add Thysrael/Horizon --skill horizon -g`)로 설치합니다. v2.1.0에서 Bluesky, GitHub Trending, WeCom 전달이 추가됐습니다.
- **주의할 점:** LLM API 키(또는 ChatGPT 유료 구독 로그인)가 필요하고, X 키워드 검색은 Apify 같은 유료 경로가 필요합니다. 소스별 수집 정책은 각 플랫폼 제약을 따릅니다.

### 2. 0x0funky/agent-sprite-forge

**Python** · 누적 **★ 15,896** · 이번 주 **+★ 7,338** · 라이선스 **MIT**

<a href="https://github.com/0x0funky/agent-sprite-forge" target="_blank" rel="noopener noreferrer"><img src="https://opengraph.githubassets.com/1/0x0funky/agent-sprite-forge" alt="0x0funky/agent-sprite-forge GitHub preview" style="border-radius:10px;border:1px solid #e5e7eb;max-width:100%;" /></a>

- **무슨 프로젝트인가?** Claude Code, Codex, Grok, Antigravity에서 쓰는 **에이전트 스킬**로, 요청 한 줄을 2D 게임 아트(캐릭터·동작·맵)와 브라우저에서 바로 돌아가는 게임까지 바꿔 줍니다. 픽셀 아트를 포함한 8가지 스타일을 보여 주고, 별도 API 키 없이 AI 구독만으로 쓸 수 있다고 안내합니다.
- **주목 포인트:** Claude Code는 지휘·픽셀 수정을, Codex가 그림을 담당하는 식으로 여러 에이전트를 나눠 씁니다. Python `numpy`·`Pillow`·`scipy`가 필요하고, Claude Code 플러그인 마켓플레이스로 설치합니다.
- **주의할 점:** README 기준으로 Claude Code는 직접 그림을 그리지 못해 Codex·Grok·Antigravity 중 하나가 함께 있어야 합니다. README에 소개된 샘플 게임(HUNDRED BONES)의 코드와 아트는 이 저장소와 라이선스에 포함되지 않습니다.

### 3. kalil0321/reverse-api-engineer

**Python** · 누적 **★ 17,242** · 이번 주 **+★ 7,506** · 라이선스 **MIT**

<a href="https://github.com/kalil0321/reverse-api-engineer" target="_blank" rel="noopener noreferrer"><img src="https://opengraph.githubassets.com/1/kalil0321/reverse-api-engineer" alt="kalil0321/reverse-api-engineer GitHub preview" style="border-radius:10px;border:1px solid #e5e7eb;max-width:100%;" /></a>

- **무슨 프로젝트인가?** API가 없는 웹사이트를 직접 둘러보거나 에이전트가 탐색하게 해, **페이지 뒤의 요청을 읽고 타입이 지정된 API 클라이언트를 작성·검증**해 주는 도구입니다. `uv tool install reverse-api-engineer`로 내 PC에서 실행하고 Claude Code, Codex, Cursor, OpenCode, Copilot 등과 함께 씁니다.
- **주목 포인트:** 지난주 3위(★ 10,747)에 이어 **2주 연속 3위**로, 한 주 만에 별이 약 6,500개 늘었습니다. 기본 설정으로 인식된 자격 증명을 모델에 숨기고, `purge`로 저장된 녹화·대화를 지울 수 있습니다.
- **주의할 점:** 자동화·연동 개발에는 강력하지만, 대상 서비스의 이용약관(ToS)·권한 범위·보안 정책을 반드시 확인하고 자기 서비스나 허가된 환경에서만 써야 합니다.

### 4. opendatalab/MinerU

**Python** · 누적 **★ 90,532** · 이번 주 **+★ 3,770** · 라이선스 **Apache-2.0 + 추가 조건**

<a href="https://github.com/opendatalab/MinerU" target="_blank" rel="noopener noreferrer"><img src="https://opengraph.githubassets.com/1/opendatalab/MinerU" alt="opendatalab/MinerU GitHub preview" style="border-radius:10px;border:1px solid #e5e7eb;max-width:100%;" /></a>

- **무슨 프로젝트인가?** PDF·OFD, 스캔 이미지, MS Office, WPS, OpenDocument, Apple iWork, LaTeX, EPUB, 웹 문서를 **LLM이 바로 읽을 수 있는 마크다운·구조화 JSON**으로 바꿔 주는 문서 파싱 도구입니다. OCR, 표·수식·그림 추출, 페이지·블록 단위 인용을 지원합니다.
- **주목 포인트:** MinerU 4.5에서 초고세로·초가로·접지 문서와 기울기·원근 왜곡 보정이 추가됐고, 기본 모델 번들을 약 400MB로 줄였습니다. `mineru-kit parse report.pdf -o report.md` 같은 CLI와 에이전트용 `mineru` Skill을 제공합니다. 사내 문서 RAG·LLM 위키 구축에서 가장 먼저 검토할 만한 파서입니다.
- **주의할 점:** 라이선스는 Apache 2.0에 **추가 조건**이 붙어 있습니다. 월간 활성 사용자 1억 명 초과 또는 월 매출 2,000만 달러 초과 시 별도 상용 라이선스가 필요하고, MinerU 기반으로 외부에 온라인 서비스를 제공하면 사용 사실을 표시해야 합니다. 민감 문서는 로컬 파싱을 우선하고 외부 서비스 업로드 여부를 먼저 확인하세요.

### 5. Panniantong/Agent-Reach

**Python** · 누적 **★ 131,757** · 이번 주 **+★ 8,092** · 라이선스 **MIT**

<a href="https://github.com/Panniantong/Agent-Reach" target="_blank" rel="noopener noreferrer"><img src="https://opengraph.githubassets.com/1/Panniantong/Agent-Reach" alt="Panniantong/Agent-Reach GitHub preview" style="border-radius:10px;border:1px solid #e5e7eb;max-width:100%;" /></a>

- **무슨 프로젝트인가?** AI 에이전트에 '인터넷을 보는 눈'을 달아 주는 CLI입니다. X(트위터), Reddit, YouTube, GitHub, Bilibili, 샤오홍슈(小红书), V2EX, 쉐이추(雪球), BOSS 구인, LinkedIn, 샤오위저우(팟캐스트), Facebook, Instagram 등 **14개 채널**을 한 CLI로 검색·읽기 합니다. 무료 오픈소스 로컬판과 유료 클라우드판(60개 이상 데이터 소스)이 있습니다.
- **주목 포인트:** "API 요금 없이" 로그인된 세션으로 중국 커뮤니티와 동영상 자막까지 읽어 오는 점이 차별점입니다. OpenAI·Claude 같은 클라우드 에이전트는 원격 MCP(`https://agent-reach.ai/mcp/`)로 붙일 수 있습니다. 에이전트에 설치 문장 한 줄만 보내면 되는 설치 방식을 씁니다.
- **주의할 점:** 일부 채널(샤오홍슈·Reddit·LinkedIn 등)은 로그인이 필요하고, Twitter·Facebook·Instagram은 '실험' 등급이라 플랫폼 차단 강화에 따라 깨질 수 있습니다. 읽기 전용이며 로그인 상태는 로컬에만 둔다고 밝히지만, 크롤링은 각 플랫폼 약관과 계정 제재 위험을 함께 검토해야 합니다.

### 6. BitterSecurity/Decepticon

**Python** · 누적 **★ 33,125** · 이번 주 **+★ 8,483** · 라이선스 **Apache-2.0**

<a href="https://github.com/BitterSecurity/Decepticon" target="_blank" rel="noopener noreferrer"><img src="https://opengraph.githubassets.com/1/BitterSecurity/Decepticon" alt="BitterSecurity/Decepticon GitHub preview" style="border-radius:10px;border:1px solid #e5e7eb;max-width:100%;" /></a>

- **무슨 프로젝트인가?** Bitter Security가 공개한 **인가된 침투 테스트·레드팀용 자율 해킹 에이전트**입니다. 정찰 → 취약점 공격 → 권한 상승 → 측면 이동 → C2까지 실제 공격자처럼 공격 체인을 실행합니다. Docker Compose 기반으로 돌고, Claude Code·Codex에는 MCP 서버(`decepticon mcp serve`)로 붙이며, PyPI `decepticon` SDK로 라이브러리처럼 쓸 수도 있습니다.
- **주목 포인트:** 자체 공개 평가에서 XBOW validation-benchmarks 104개 중 **102개(98.08%)**를 풀었다고 밝혔습니다(취약점 태그를 힌트로 제공, 소스코드 미제공 조건). 범위(RoE) 승인, 격리 샌드박스, 세션 연속성을 갖춘 '실무형'을 표방합니다.
- **주의할 점:** README도 **시스템 소유자의 명시적 서면 허가가 있을 때만** 사용하라고 강조합니다. 설치 전 Docker가 필요하고, 허가 없는 대상 스캔·공격은 국내 정보통신망법상 침해가 될 수 있으므로 허용 범위와 RoE를 문서화한 뒤 격리된 환경에서만 다뤄야 합니다.

### 7. nextlevelbuilder/ui-ux-pro-max-skill

**Python** · 누적 **★ 177,327** · 이번 주 **+★ 8,594** · 라이선스 **MIT**

<a href="https://github.com/nextlevelbuilder/ui-ux-pro-max-skill" target="_blank" rel="noopener noreferrer"><img src="https://opengraph.githubassets.com/1/nextlevelbuilder/ui-ux-pro-max-skill" alt="nextlevelbuilder/ui-ux-pro-max-skill GitHub preview" style="border-radius:10px;border:1px solid #e5e7eb;max-width:100%;" /></a>

- **무슨 프로젝트인가?** 여러 플랫폼과 프레임워크에 맞는 전문가급 UI/UX를 만들도록 **디자인 지능을 제공하는 AI 스킬**입니다. v2.0의 Design System Generator가 프로젝트 요구를 분석해 패턴, 스타일, 컬러 팔레트, 타이포그래피, 피해야 할 안티패턴, 배포 전 체크리스트를 만들어 줍니다.
- **주목 포인트:** 이번 TOP 10 중 **누적 별이 가장 많은(★ 177,327)** 프로젝트입니다. Claude Code 플러그인(`/plugin install ui-ux-pro-max@ui-ux-pro-max-skill`), `gh skill install`, npm `ui-ux-pro-max-cli`(`uipro init --ai claude` 등)로 Claude Code·Codex·Cursor·Copilot·Windsurf 등에 설치합니다.
- **주의할 점:** 출력은 설계 '추천'이라 접근성·성능 요구는 사람이 검수해야 하고(README도 요구사항 검증을 표시), 열린 이슈가 304건으로 적지 않습니다. 외부 스킬을 설치할 때는 늘 스크립트 내용과 요청 권한을 확인하세요.

### 8. anhao/ai-pose-gallery-zh

**TypeScript** · 누적 **★ 13,712** · 이번 주 **+★ 2,377** · 라이선스 **MIT**

<a href="https://github.com/anhao/ai-pose-gallery-zh" target="_blank" rel="noopener noreferrer"><img src="https://opengraph.githubassets.com/1/anhao/ai-pose-gallery-zh" alt="anhao/ai-pose-gallery-zh GitHub preview" style="border-radius:10px;border:1px solid #e5e7eb;max-width:100%;" /></a>

- **무슨 프로젝트인가?** AI 캐릭터 레퍼런스·합성 워크벤치(중국어판 4합1)입니다. 독자 제작 캐릭터 시트 1,000장(정/측/배면 3면도와 의상 분해), 포즈 1,439장과 Depth 1,439장, 의상 3,224세트, 인물 1,499명 등 **총 7,162건·14,022장의 로컬 고화질 이미지**를 담았습니다.
- **주목 포인트:** 중국어·영어·태국어·한국어 UI를 지원하고, 설치가 필요 없는 Remote MCP(`/mcp`)와 캐릭터 스튜디오, ComfyUI 커스텀 노드 플러그인을 함께 제공합니다. AI 캐릭터·게임 에셋 제작 파이프라인에 바로 붙일 수 있는 레퍼런스입니다.
- **주의할 점:** '개인 학습·합법적 창작' 용도로 한정되며, 18+ 성인향 인체 포즈·의상 일부를 포함해 기본 안전 모드(SFW)로 숨겨 두지만 미성년자는 열람이 금지됩니다. 원본 포즈·의상·인물 자료는 제3자 창작자 출처라 저작권·초상권을 따로 확인해야 합니다.

### 9. sergebulaev/linkedin-skills

**Python** · 누적 **★ 9,776** · 이번 주 **+★ 2,790** · 라이선스 **MIT**

<a href="https://github.com/sergebulaev/linkedin-skills" target="_blank" rel="noopener noreferrer"><img src="https://opengraph.githubassets.com/1/sergebulaev/linkedin-skills" alt="sergebulaev/linkedin-skills GitHub preview" style="border-radius:10px;border:1px solid #e5e7eb;max-width:100%;" /></a>

- **무슨 프로젝트인가?** Claude Code와 Codex용 **LinkedIn 마케팅 스킬 12종**입니다. 내 말투로 게시물·댓글·답글을 쓰고 AI 티를 지우며, 게시 전에는 반드시 승인을 기다리는 구조입니다. 같은 팀이 X, Instagram, YouTube, TikTok, Threads, Facebook용 번들도 운영합니다.
- **주목 포인트:** Codex 플러그인 마켓플레이스, claude.ai 플러그인, 저장소 클론으로 설치하고 별도 코딩 없이 쓸 수 있습니다. '콘텐츠 엔지니어링'이라는 이름대로 내 목소리 규칙을 스킬로 재사용하는 사례입니다.
- **주의할 점:** 웹 플러그인 형태는 코드 실행이 켜진 유료 Claude 요금제(Pro·Max·Team·Enterprise)가 필요합니다. 읽기·게시에 Apify·Publora 같은 외부 서비스 클라이언트를 쓰므로, 자동 게시 전에 플랫폼 약관과 계정 제재 위험을 확인하고 사람이 읽고 승인해야 합니다.

### 10. shinyobjectz/raea

**TypeScript** · 누적 **★ 9,496** · 이번 주 **+★ 2,202** · 라이선스 **FSL-1.1-ALv2(소스 공개)**

<a href="https://github.com/shinyobjectz/raea" target="_blank" rel="noopener noreferrer"><img src="https://opengraph.githubassets.com/1/shinyobjectz/raea" alt="shinyobjectz/raea GitHub preview" style="border-radius:10px;border:1px solid #e5e7eb;max-width:100%;" /></a>

- **무슨 프로젝트인가?** **Render Anything Engine**입니다. AI 에이전트가 편집을 맡고 사용자는 말로 수정을 지시하는 영상·모션그래픽·3D·게임 제작 엔진으로, TypeScript(Solid·Three.js)로 작성하고 내 GPU에서 렌더링합니다. macOS(Apple silicon)·Linux(x86_64)·Windows 10/11을 지원하며 무료·계정 불필요입니다.
- **주목 포인트:** 대본이 아니라 **말한 단어 기준으로 컷을 자르고 자막을 붙이며**, 한 번의 컷으로 여러 오프닝·비율(9:16, 1:1) 버전을 만듭니다. `raea serve`로 브라우저에서 작업을 열어 보고, 에이전트 스킬이 함께 들어 있습니다. README는 180프레임을 0.8초에 렌더했다고 소개합니다.
- **주의할 점:** 라이선스가 OSI 오픈소스인 MIT가 아니라 **Functional Source License 1.1(FSL-1.1-ALv2, 추후 Apache 2.0 전환)** 이라 이를 대체하는 경쟁 제품·동일 기능 상용 서비스에 쓰는 것은 제한됩니다. 내부 사용·수정·비경쟁 용도로 쓰는 경우에만 허용 범위를 확인하세요. 저장소 토픽에 Rust·wgpu·Bevy가 붙어 있어 렌더 엔진 쪽은 Rust로 작성된 것으로 보입니다.

---

## 오늘의 실무 포인트 (인사이트)

이번 주 트렌딩을 한 문장으로 요약하면 **「에이전트에 감각(눈·디자인·손)을 붙이는 스킬 생태계 + 실무 인프라(문서 파싱·보안) + 소스 공개 라이선스의 확산」**입니다.

1. **개발: 스킬이 새로운 패키지 생태계가 됐습니다.** TOP 10 중 `agent-sprite-forge`, `reverse-api-engineer`, `Agent-Reach`, `ui-ux-pro-max-skill`, `linkedin-skills`처럼 Claude Code·Codex에 붙는 스킬·CLI가 절반 가까이 차지했습니다. 설치도 `npx skills add`, `/plugin install` 한 줄이면 끝나서, 이제는 **어떤 스킬을 설치하기 전에 스크립트와 요청 권한을 검토하는 절차**를 팀 표준에 넣어야 할 때입니다.
2. **보안: AI 레드팀과 수집 자동화는 '허가 범위'가 먼저입니다.** `Decepticon`이 6위(주간 +★ 8,483)에 오를 만큼 자율 침투 테스트가 대중화됐지만, README 스스로 서면 허가를 강조하듯 라이선스보다 **RoE·격리 샌드박스·감사 로그**가 먼저입니다. `Agent-Reach` 같은 수집형 도구도 플랫폼 약관과 로그인 계정 보호를 함께 따져야 하며, 사내 도입 시에는 별도 격리 네트워크에서 먼저 평가하는 편이 안전합니다.
3. **Rust/Go 관점: 무거운 렌더·파싱은 네이티브로 내려갑니다.** `raea`는 TypeScript API에 Rust(wgpu·Bevy) 엔진을 얹은 구조이고, `MinerU`·`Decepticon`은 Python이 오케스트레이션을 맡되 모델·파싱은 네이티브 모듈로 처리합니다. 이번 TOP 10 언어는 Python 8개, TypeScript 2개로 **Go 프로젝트는 순위권에 없었고, Rust는 `raea`의 엔진 토픽으로 등장**했습니다. Rust 학습을 이어 가는 입장에서는 렌더링·문서 파싱·보안 도구의 고성능 코어가 좋은 실전 목표가 됩니다.

## 자주 묻는 질문 (FAQ)

### Q. 이번 주 1위 프로젝트는 무엇인가요?

**Thysrael/Horizon**입니다. RSS, Hacker News, Reddit, Telegram, X, GitHub 등 여러 소스를 모아 프로필별 점수 기준으로 걸러 내고 매일 브리핑을 만들어 주는 MIT 라이선스 개인용 AI 뉴스 레이더로, 이번 주에만 +★ 8,288을 얻었습니다.

### Q. 이번 TOP 10에서 눈여겨볼 보안 프로젝트가 있나요?

6위 **BitterSecurity/Decepticon**이 대표적입니다. 인가된 침투 테스트·레드팀을 위한 자율 해킹 에이전트로, 시스템 소유자의 명시적 서면 허가가 있는 환경에서만 사용해야 합니다.

### Q. 라이선스나 데이터 사용에서 주의할 프로젝트가 있나요?

`MinerU`는 Apache 2.0에 추가 조건(대규모 상용 사용 시 별도 라이선스, 온라인 서비스 사용 표시 의무)이 붙어 있고, `raea`는 OSI 오픈소스가 아닌 FSL-1.1-ALv2 소스 공개 라이선스입니다. `ai-pose-gallery-zh`는 제3자 원본 이미지와 성인향 자료를 포함해 이용 범위를 먼저 확인해야 합니다.
