---
layout: post
title: "[게임 개발] OpenGame GCD — 상업 무료 3D 캐릭터 2,375명·애니메이션 168종 + 무인증 MCP 서버"
description: "상업용 게임에도 무료인 리깅 3D 캐릭터 2,375명과 애니메이션 168종, API 키 없는 원격 MCP 서버를 제공하는 OpenGame GCD. GLB·FBX, Mixamo 본 호환, 엔진별 사용법, 재배포 금지 주의점과 Game UI Database까지 정리합니다."
date: 2026-12-29 16:05:00 +0900
categories: ["게임 개발"]
tags: ["게임개발", "OpenGame", "3D캐릭터", "MCP", "무료에셋", "게임UI"]
image:
  path: /images/opengame-gcd-2026-12-29.png
  alt: "OpenGame Game Character Database를 주제로 한 에디토리얼 일러스트 — 판타지 궁수, 정비공, 우주 조종사, 여우 마스코트, 생존 탐험가 캐릭터가 어두운 청록색 스튜디오 그리드 위에 나란히 서 있고 뒤로 푸른 와이어프레임 스켈레톤 리그와 애니메이션 궤적이 떠 있다"
permalink: /opengame-gcd-free-3d-characters-mcp/
---

AI와 함께 게임 하나를 만들 때 가장 먼저 막히는 곳은 코드가 아니라 **에셋**입니다. 코드는 에이전트가 몇 분 만에 써 내지만, 리깅까지 끝난 3D 캐릭터를 구하려면 로그인하고, 라이선스를 읽고, 본 이름이 맞는지 확인해야 합니다. [OpenGame GCD(Game Character Database)](https://opengame.io/gcd)는 이 관문을 통째로 없앤 라이브러리입니다. **오리지널 리깅 3D 캐릭터 2,375명과 애니메이션 168종**을 회원가입·API 키·출처 표기 없이 내려받을 수 있고, 코딩 에이전트가 직접 캐릭터를 검색하고 모델을 끌어오는 **원격 HTTP MCP 서버**까지 열려 있습니다.

이 글은 2026년 12월 29일 [opengame.io/gcd](https://opengame.io/gcd), [에이전트 가이드(llms.txt)](https://opengame.io/gcd/llms.txt), [MCP 안내 페이지](https://opengame.io/gcd/for/coding-agents-mcp), [Unity 가이드](https://opengame.io/gcd/for/unity), [Mixamo 가이드](https://opengame.io/gcd/for/mixamo)와 자매 사이트 [Game UI Database](https://opengame.io/gui)를 직접 열어 확인한 내용을 정리한 것입니다. 실제 API를 호출해 캐릭터 검색과 애니메이션 목록이 응답하는 것까지 확인했습니다.

> **이미지 안내**: 맨 위 대표 이미지는 이 글을 위해 AI로 생성한 텍스트 없는 에디토리얼 일러스트(16:9, 1344×756)입니다. 판타지 궁수·정비공·우주 조종사·여우 마스코트·생존 탐험가가 스튜디오 그리드 위에 서 있고, 뒤로 와이어프레임 스켈레톤 리그가 떠 있는 구성입니다. 화면에 글자·로고는 넣지 않았습니다. 본문 중간에는 2026-12-29 16:06 KST에 직접 접속해 찍은 `opengame.io/gcd` 첫 화면 스크린샷을 넣었습니다.

## 3줄 핵심 요약

- **리깅·텍스처·애니메이션까지 끝난 캐릭터 2,375명**: 모두 OpenGame 오리지널이며, 각 캐릭터는 **GLB와 FBX** 두 형식으로 받고 168종 애니메이션이 어느 캐릭터에나 재생됩니다. T포즈·A포즈 4면 이미지와 브라우저 미리보기도 함께 제공합니다.
- **상업용 게임에도 무료, 회원가입·API 키·출처 표기 불필요**: 만든 게임을 팔아도 되고 크레딧도 요구하지 않습니다. 대신 **캐릭터·애니메이션 파일을 재배포하거나 패키지·템플릿·에셋팩·라이브러리에 담아 배포하면 안 됩니다**.
- **코딩 에이전트가 직접 뽑아 쓰는 무인증 MCP 서버**: `https://characters.opengame.io/mcp`를 Claude Code·Codex·Cursor 등에 한 줄로 추가하면 `search_characters`·`get_character` 같은 도구로 검색·조회·다운로드까지 에이전트가 스스로 합니다. MCP가 없으면 **Open API와 CLI**(`npm i -g @opengamehq/cli`)로 같은 데이터를 씁니다.

## 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 이름 | **OpenGame Game Character Database(GCD)** — [opengame.io/gcd](https://opengame.io/gcd) |
| 규모 | **캐릭터 2,375명** · **애니메이션 168종** (2026-12-29 16:05 KST 기준, 사이트 표기와 API 응답 모두 일치) |
| 캐릭터 구성 | 전원 OpenGame 오리지널 · 리깅 완료 · 텍스처 포함 · 키 1.8 m · 발이 지면에 닿고 +Z 방향을 봄 · T포즈·A포즈 4면 이미지 제공 |
| 스켈레톤 | 전 캐릭터 공통 휴머노이드 리그, **Mixamo 본 이름**(`mixamorig:Hips` 등, 손가락 본 포함) |
| 애니메이션 | 168종 · 10개 그룹(Idle & stance, Locomotion, Emotes & social, Dance & fun, Melee & sword, Martial arts, Jump & parkour, Magic & powers, Ranged & combat, Hit & death) · 모든 캐릭터에 재생 · 루프 클립은 제자리 동작 |
| 다운로드 형식 | **GLB**(애니메이션 포함 glTF 2.0 한 파일) · **FBX**(FBX + color·normal·orm 텍스처 + 애니메이션별 FBX를 묶은 zip) · 웹용 **small**(약 절반 크기, Draco·WebP 로더 필요) |
| 엔진 지원 | Unity · Unreal Engine · Godot · Blender · three.js · Babylon.js · React Three Fiber (엔진별 가이드 제공) |
| 라이선스 | **상업적 이용 무료**(판매하는 게임 포함) · 출처 표기 불필요 · 회원가입 불필요 / **재배포·에셋팩·템플릿·라이브러리 재포함 금지** |
| 원격 MCP | `https://characters.opengame.io/mcp` (HTTP, **API 키 불필요**) · 서버 이름 `opengame-game-character-database` · 툴 6개 |
| Open API | `https://characters.opengame.io/v1` · 전체 카탈로그 `https://characters.opengame.io/catalogue.json` |
| CLI | `npm i -g @opengamehq/cli` → `opengame characters search knight --style anime` |
| 필터 | 스타일 6(`stylized-3d`, `photoreal`, `anime`, `storybook`, `retro-low-poly`, `painterly`) · 장르 7 · 역할 6 · 체형 5(`athletic`, `compact`, `heavy`, `creature`, `mech`) |
| 자매 사이트 | **Game UI Database(GUI)** — [opengame.io/gui](https://opengame.io/gui) · 화면 15,112장 · 게임플레이 영상 1,574개 · 세트 1,574개 · MCP `https://gui.opengame.io/mcp` |
| 문의 | 모델 오류·삭제 요청: `team@opengame.io` |

![OpenGame Game Character Database 첫 화면 — 상단에 2,375 original characters and 168 animations 안내, 가운데 검색창과 Coding agent·API·CLI 탭, 아래에 Claude Code 등 에이전트별 MCP 설정 안내가 보인다](/images/opengame-gcd-site-2026-12-29.png)

*▲ 2026-12-29 16:06 KST에 직접 접속해 찍은 `opengame.io/gcd` 첫 화면. 위쪽에 "2,375 original characters and 168 animations, free for people and agents"가, 그 아래 Coding agent·API·CLI 탭과 에이전트별 MCP 설정 안내가 보입니다.*

## 무엇이 다른가 — Mixamo와 비교

3D 캐릭터를 무료로 구하던 가장 흔한 길은 Adobe의 Mixamo였습니다. GCD는 Mixamo를 대체하는 도구라기보다, **Mixamo 가입 장벽과 클립 재사용 문제를 뺀 캐릭터 라이브러리**에 가깝습니다. 사이트도 "기성 캐릭터를 구하는 용도라면 Mixamo의 대안"이라고 설명하면서, Mixamo만 할 수 있는 일(내 모델 자동 리깅)은 하지 않는다고 분명히 적어 둡니다.

| 비교 항목 | OpenGame GCD | Mixamo |
| :--- | :--- | :--- |
| 바로 쓰는 캐릭터 수 | **2,375명**(오리지널) | 자체 제공 캐릭터 풀 |
| 회원가입·로그인 | **없음**(다운로드까지 무계정) | Adobe 계정 로그인 필요 |
| 상업용 게임 사용 | 가능(무료, 크레딧 불필요) | Mixamo 약관에 따름 |
| 본 이름 | Mixamo 본 이름과 동일 | Mixamo 표준 |
| 내 모델 자동 리깅 | **지원하지 않음** | 지원 |
| 파일 형식 | GLB, FBX(텍스처 포함 zip) | FBX 등 |
| 아트 스타일 | 스타일 6종(스타일라이즈드 3D, 포토리얼, 애니메, 스토리북, 레트로 로우폴리, 페인터리) | 주로 사실적·스타일라이즈드 |
| 코딩 에이전트 연동 | **무인증 원격 MCP·Open API·CLI** | 계정 기반 |

실무에서 중요한 건 **본 이름이 같다**는 점입니다. GCD 캐릭터는 `mixamorig:Hips`, `mixamorig:Spine`처럼 Mixamo와 같은 본 이름에 손가락 본까지 갖췄기 때문에, 이미 가진 Mixamo 클립을 올리고 리깅할 필요 없이 이름으로 바로 붙습니다. 반대로 GCD의 애니메이션을 Mixamo 캐릭터에 재생하는 것도 같은 원리로 됩니다.

다만 단위에는 함정이 있습니다. 사이트 안내에 따르면 **Mixamo FBX는 cm, GLB는 m 단위**라서, three.js에서 캐릭터가 화면 밖으로 솟구치면 힙(hip) 이동 값을 0.01로 줄여야 합니다. 또 유휴·달리기 동작에서 캐릭터가 뜨거나 가라앉으면 다리 길이가 클립과 맞지 않는 것이므로 **키 차이만큼 힙 이동을 스케일**하면 됩니다.

## 코딩 에이전트 MCP 연동 방법

GCD의 가장 큰 특징은 **에이전트가 스스로 캐릭터를 고르고 내려받는** 구조라는 점입니다. MCP 주소는 하나이고 API 키도 로그인도 없습니다.

- **MCP 서버 주소**: `https://characters.opengame.io/mcp` (원격 HTTP)
- **서버 이름**: `opengame-game-character-database`
- **제공 툴 6개**: `list_types`(필터 값과 스타일·장르·역할·체형별 캐릭터 수) · `search_characters`(키워드 + style·genre·role·body·istra 필터) · `list_animations`(애니메이션 찾기) · `get_character`(모델 주소, 애니메이션 포함 모델, Unity·Unreal용 FBX, 미리보기 이미지) · `get_animation`(동작 하나) · `get_my_library`(저장해 둔 캐릭터, OpenGame 토큰 필요)

### 에이전트별 추가 한 줄

**Claude Code** (프로젝트 폴더에서 실행)

```bash
claude mcp add --transport http opengame-game-character-database https://characters.opengame.io/mcp
```

**Cursor** — `.cursor/mcp.json`에 추가

```json
{ "mcpServers": { "opengame-game-character-database": { "url": "https://characters.opengame.io/mcp" } } }
```

**Codex** — `~/.codex/config.toml`에 추가

```toml
[mcp_servers.opengame-game-character-database]
url = "https://characters.opengame.io/mcp"
```

**VS Code** — `.vscode/mcp.json`에 추가

```json
{ "servers": { "opengame-game-character-database": { "type": "http", "url": "https://characters.opengame.io/mcp" } } }
```

**Gemini CLI**

```bash
gemini mcp add --transport http opengame-game-character-database https://characters.opengame.io/mcp
```

설정을 직접 만지는 게 번거로우면, 사이트가 안내하는 아래 문장을 에이전트에게 붙여 넣어도 됩니다.

```text
Add the OpenGame Game Character Database as an MCP server named "opengame-game-character-database". It is a remote HTTP server at https://characters.opengame.io/mcp and needs no API key. Add it to your own MCP settings, then use it to find rigged, animated 3D characters whenever we build a game.
```

### 연결 확인과 첫 프롬프트

1. **연결 확인**: 에이전트에게 `list_types`를 호출해 보라고 합니다. 모든 아트 스타일·장르·역할·체형과 각 분류의 캐릭터 수가 돌아옵니다.
2. **검색**: `search_characters`에 단어와 사이트와 같은 필터(style, genre, role, body, istra)를 넘깁니다. 움직임은 `list_animations`로 찾습니다.
3. **받기**: `get_character`가 모델 주소와 애니메이션 포함 모델, FBX, 미리보기 이미지를 함께 주므로 에이전트가 눈으로 확인한 뒤 고릅니다.

사이트가 예로 드는 첫 프롬프트는 이렇습니다.

```text
Call search_characters on the opengame-game-character-database MCP server with body ["mech"], limit 5. Look at the first with get_character, describe it, and give me its page link.
```

### MCP 없이 쓰기 — Open API와 CLI

MCP를 지원하지 않는 도구라면 **Open API**(JSON 응답)와 **CLI**가 같은 데이터를 제공합니다. 실제로 호출해 확인한 엔드포인트는 다음과 같습니다.

| 용도 | 주소·명령 |
| :--- | :--- |
| 전체 주소 목록 | `https://characters.opengame.io/v1` |
| 캐릭터 검색 | `https://characters.opengame.io/v1/characters?q=knight&style=anime&limit=12` (파라미터: q, style, genre, role, body, istra=1, sort, limit, offset) |
| 캐릭터 하나 | `https://characters.opengame.io/v1/characters/{id}` — GLB, 애니메이션 포함 GLB, FBX, 웹용 small, 4면 이미지, 움직이는 루프 |
| 애니메이션 목록 | `https://characters.opengame.io/v1/animations` (q, group, limit, offset, `all_in_one`, `all_as_fbx`) |
| 필터 값과 개수 | `https://characters.opengame.io/v1/types` |
| 저장한 라이브러리 | `https://characters.opengame.io/v1/library` (OpenGame 토큰을 `Authorization: Bearer`로) |
| 전체 카탈로그 한 파일 | `https://characters.opengame.io/catalogue.json` |

예를 들어 `q=knight&style=anime`으로 호출하면 결과가 4명(`total: 4`) 돌아오고, 각 항목에 `id`, `name`, `art_styles`, `genres`, `roles`, `model`(GLB 주소), `picture`, `page` 주소가 담깁니다. 애니메이션 목록은 `total: 168`과 함께 10개 그룹을 돌려줬고, 첫 항목 `breathing_idle`은 9.93초 루프 클립으로 GLB 285,324바이트, FBX 496,300바이트였습니다.

CLI는 npm 패키지 하나로 설치합니다.

```bash
npm i -g @opengamehq/cli

# 검색
opengame characters search knight --style anime

# 애니메이션 포함 GLB로 받기(three.js·Babylon.js·Blender·Godot용)
opengame characters get --animated

# Unity·Unreal용 FBX와 특정 애니메이션 받기
opengame characters get istra-flint-of-observatory --fbx --model-only --animation breathing_idle,standard_run --out .

# 웹용 절반 크기(small) 변형
opengame characters get --small
```

## 엔진별 사용법 (Unity·Unreal·Godot·Blender·웹)

핵심은 **어떤 파일을 받을지**입니다. GCD는 같은 캐릭터를 용도별로 여러 형태로 내려줍니다.

| 받을 파일 | 내용 | 쓰는 곳 |
| :--- | :--- | :--- |
| **model_with_animations** (GLB) | glTF 2.0 GLB 한 파일에 모든 애니메이션이 클립 id 이름으로 들어 있음 | three.js · Babylon.js · Blender · Godot · React Three Fiber |
| **model** (GLB) | 캐릭터만 담은 GLB | 애니메이션을 따로 붙일 때 |
| **fbx** (zip) | FBX + color·normal·orm 텍스처 + 애니메이션별 FBX | Unity · Unreal Engine |
| **small** | 약 절반 크기의 웹용. 로더에 Draco·WebP 지원 필요(Unity·Unreal·Godot은 거부) | 용량이 중요한 공개 웹 페이지 |

### Unity

1. 캐릭터 페이지에서 **FBX for Unity, Unreal**을 눌러 zip을 받고, 원하는 애니메이션 페이지에서도 각각 FBX를 받습니다. CLI로는 `--fbx --animation ...`입니다.
2. zip을 풀어 텍스처가 FBX 옆에 있게 한 채 `Assets`로 끌어 넣습니다. 노멀 맵을 고치겠냐고 물으면 **Fix now**를 누릅니다.
3. 캐릭터를 선택해 **Rig 탭 → Animation Type을 Humanoid → Apply**. 애니메이션 파일에도 똑같이 적용합니다. 팔이 어색하면 **Configure → Pose → Enforce T-Pose**를 누릅니다.
4. 캐릭터를 씬에 끌어 놓고 Animator에 컨트롤러를 붙인 뒤 클립을 넣습니다. 걷기·달리기·대기는 **Loop Time**을 켭니다.

Unity는 glTFast 패키지로 GLB도 열 수 있지만 GLB에는 Humanoid 옵션이 없어서, **여러 캐릭터가 Animator 하나를 공유하게 하려면 FBX**를 받으라고 안내합니다. 텍스처 중 `orm`은 **R은 앰비언트 오클루전, G는 러프니스, B는 메탈**입니다.

### Unreal Engine

Unity와 같은 FBX zip을 받습니다. 사이트는 **노멀 맵의 그린 채널을 뒤집으라**고 안내합니다. Mixamo 클립을 붙일 때는 클립을 캐릭터의 스켈레톤에 임포트합니다.

### Godot · Blender

GLB를 **그대로 엽니다**(model_with_animations). 별도 애니메이션 설정 없이 클립이 들어 있고, 루프 클립은 제자리에서 돕니다. 개별 동작이 필요하면 `model` GLB에 `get_animation`으로 받은 GLB를 붙이면 됩니다.

### 웹 — three.js · Babylon.js · React Three Fiber

같은 GLB를 씁니다. 사이트는 three.js·Babylon.js·React Three Fiber용 가이드를 각각 제공합니다. glTFLoader로 GLB를 불러오면 애니메이션 클립이 그대로 들어오고, `breathing_idle` 같은 루프 클립을 재생하면 됩니다. Mixamo FBX 클립을 섞는다면 앞서 말한 cm/m 단위 차이(힙 이동 0.01배)를 기억하세요.

### 언제 무엇을 쓸까

- 기본은 **GLB(model_with_animations)**입니다. 파일 하나로 끝나고 애니메이션까지 들어 있습니다.
- Unity·Unreal에서 Humanoid 리타기팅이나 Animator 공유가 필요하면 **FBX zip**.
- 휴대폰 브라우저처럼 용량이 민감하면 **small**(Draco·WebP 로더 필수).

## 자매 사이트: Game UI Database

GCD 페이지 위쪽에 "Related: Game UI Database" 링크가 걸려 있습니다. [Game UI Database(GUI)](https://opengame.io/gui)는 **게임 UI를 디자인할 때 참고하는 레퍼런스 도구**로, GCD처럼 내려받아 게임에 집어넣는 에셋이 아닙니다. HUD·타이틀 화면·인벤토리·설정 메뉴 같은 UI를 에이전트와 함께 설계할 때 **실제 출시작의 스타일을 본떠 만든 오리지널 화면**을 찾아보고 참고하는 용도입니다.

| 항목 | Game UI Database(GUI) 내용 |
| :--- | :--- |
| 주소 | [opengame.io/gui](https://opengame.io/gui) |
| 규모 | **화면 15,112장** · **게임플레이 영상 1,574개** · **완성 세트 1,574개** |
| 세트 성격 | 출시작 1종의 스타일을 본떠 만든 **오리지널 콘셉트 세트**. 타이틀 화면부터 설정까지 여러 장이 한 세트, 모든 화면 **1920×1080** |
| 게임플레이 영상 | 세트마다 **6초 클립 1개**. 해당 UI가 실제로 움직이는 모습을 AI로 생성한 영상이며 출시작의 실제 플레이 영상이 아님 |
| 원작 표기 | 세트마다 영감을 준 원작 게임이 **credited** 표기(예: "Inspired by Dragon Quest XI") |
| 저작권자 요청 | 원작 게임을 보유한 쪽이 삭제를 원하면 `team@opengame.io`로 메일하면 즉시 처리한다고 안내 |
| 이용 조건 | 사람과 코딩 에이전트 모두 무료. 단 **화면 이미지 자체를 재판매하는 것은 금지** |
| 원격 MCP | `https://gui.opengame.io/mcp` (HTTP, **API 키·계정·설치 불필요**) · 서버 이름 `opengame-gui` |
| MCP 툴 | `list_types`(화면 유형·아트 스타일·장르·플랫폼·시대·시점 필터 값) · `search_screens`(단일 화면) · `search_sets`(세트) · `get_set`(세트 전체 화면) · `get_screen`(화면 1장과 이미지) · `get_gameplay_video`(세트 클립 주소) |
| 필터 | type, category, style, genre, platform, era, view, has_video |
| Open API | `https://gui.opengame.io/v1` — `/v1/search`, `/v1/sets`, `/v1/sets/{set}`, `/v1/sets/{set}/{screen}`, `/v1/videos`, `/v1/types` · 카탈로그 `https://gui.opengame.io/catalogue.json` |
| CLI | `npm i -g @opengamehq/cli` 후 `opengame gui search` (GCD와 같은 패키지) |

### GUI에도 붙이는 MCP 한 줄

**Claude Code**

```bash
claude mcp add --transport http opengame-gui https://gui.opengame.io/mcp
```

**Cursor** — `.cursor/mcp.json`

```json
{ "mcpServers": { "opengame-gui": { "url": "https://gui.opengame.io/mcp" } } }
```

**Codex** — `~/.codex/config.toml`

```toml
[mcp_servers.opengame-gui]
url = "https://gui.opengame.io/mcp"
```

**VS Code** — `.vscode/mcp.json`

```json
{ "servers": { "opengame-gui": { "type": "http", "url": "https://gui.opengame.io/mcp" } } }
```

**Gemini CLI**

```bash
gemini mcp add --transport http opengame-gui https://gui.opengame.io/mcp
```

첫 프롬프트 예시: `Call list_types on the opengame-gui MCP server. Then call search_screens with type ["title"] and era ["1990s"], limit 5, open the first result with get_screen and describe what you see.`

### GUI에는 어떤 화면이 있나

에이전트 가이드(llms.txt)에 공개된 분류별 수치입니다(2026-12-29 확인).

| 화면 유형 | 화면 수 / 세트 수 | 아트 스타일 | 화면 수 / 세트 수 |
| :--- | :--- | :--- | :--- |
| HUD | 2,727 / 1,431 | Stylized 3D | 3,385 / 353 |
| Gameplay | 1,690 / 1,235 | Realistic | 2,758 / 284 |
| Title screens | 1,507 / 1,493 | Fantasy | 1,635 / 166 |
| Settings menus | 1,495 / 1,383 | Retro 3D | 1,513 / 157 |
| Results | 1,006 / 970 | Pixel art | 1,442 / 155 |
| Main menus | 991 / 983 | Dark and gritty | 1,449 / 149 |
| Loading | 906 / 905 | Hand-drawn 2D | 1,147 / 124 |
| Map | 807 / 778 | Sci-fi | 1,164 / 122 |
| Mode and level select | 533 / 474 | Minimalist | 565 / 59 |
| Pause menus | 522 / 482 | Voxel | 54 / 5 |

| 장르 | 화면 수 / 세트 수 | 플랫폼 | 화면 수 / 세트 수 |
| :--- | :--- | :--- | :--- |
| Action adventure | 4,323 / 447 | PlayStation | 9,153 / 955 |
| Shooter and survival | 3,198 / 331 | PC | 8,322 / 878 |
| RPG | 2,954 / 307 | Nintendo | 7,867 / 825 |
| Racing and sports | 2,258 / 230 | Xbox | 7,022 / 735 |
| Platformer | 1,843 / 194 | Arcade and mobile | 1,906 / 199 |
| Puzzle and casual | 1,426 / 153 | Sega | 952 / 99 |
| Strategy | 1,203 / 127 | VR | 774 / 80 |

시대별로는 **2010년대 5,219장 / 537세트**, **2000년대 4,988장 / 517세트**, **1990년대 1,503장 / 160세트**, **1980년대 60장 / 7세트**가 공개돼 있습니다. 예를 들어 "1990년대 타이틀 화면 5장"을 에이전트에게 찾아보게 하고 마음에 드는 세트 하나를 고른 뒤, 그 세트 전체(타이틀·HUD·인벤토리·설정)를 화면별로 참고하며 내 게임 UI를 만들면 됩니다.

GCD로 캐릭터를 뽑고 GUI로 화면을 참고하면, **캐릭터와 UI 두 축의 시각 자료를 에이전트가 같은 방식(MCP)으로 다루는** 조합이 됩니다. GUI 화면은 레퍼런스이므로 원작 게임의 에셋을 베끼는 데 쓰지 말고, 구조·레이아웃·색감 같은 참고로만 쓰세요.

## 라이선스 · 주의사항 (재배포 금지)

GCD의 이용 조건은 짧고 분명합니다.

- **허용**: 내가 만드는 게임(판매하는 게임 포함)에서 모든 캐릭터와 애니메이션을 쓸 수 있고, 고칠 수 있으며, **출처 표기도 필요 없습니다**. 팀이나 회사 단위 사용도 됩니다.
- **금지**: 캐릭터·애니메이션 **파일 자체를 재배포(무료라도)**, **패키지·템플릿·에셋팩·라이브러리에 담아 배포**하는 것. 공유하고 싶으면 파일을 넘기는 대신 [opengame.io/gcd](https://opengame.io/gcd) 주소를 알려 주면 상대가 무료로 직접 받을 수 있습니다.
- **복제 확인**: 페이지는 모든 캐릭터가 OpenGame 오리지널이며 다른 게임의 캐릭터가 아니라고 밝힙니다. 모델 결함이 보이면 `team@opengame.io`로 알리면 됩니다.

실무에서 특히 조심할 지점 다섯 가지입니다.

1. **Git 공개 저장소에 캐릭터 파일을 커밋하지 마세요.** 공개 저장소는 누구나 내려받을 수 있어 파일 재배포로 볼 수 있습니다. `.gitignore`로 에셋 폴더를 막고, 모델·FBX·텍스처는 저장소 밖에서 받아 쓰는 것이 안전합니다.
2. **유료 에셋팩·스타터 템플릿에 넣지 마세요.** 내 게임이 출시되는 곳에 파일이 그대로 노출되는 형태(예: 템플릿 판매, 에셋 라이브러리 서비스)는 금지입니다. 게임 빌드에 포함해 배포하는 것은 게임에서의 사용입니다.
3. **게임 UI Database의 화면 이미지는 별도 조건입니다.** 사람과 에이전트가 자유롭게 참고할 수 있지만 **이미지 자체를 재판매하면 안 되고**, 원작 게임은 각 권리자 소유입니다. 원작 인게임 에셋을 대신하는 용도로 쓰면 안 됩니다.
4. **단위·축·로더 차이**. 모델은 1.8 m·+Z 방향·지면 기준입니다. Mixamo FBX(cm)와 GCD GLB(m)를 섞으면 힙 이동을 0.01배로 맞추세요. Unreal은 노멀 맵 그린 채널 반전, 웹용 small은 Draco·WebP 로더가 필요하고 Unity·Unreal·Godot에서는 열리지 않습니다.
5. **에이전트에 맡길 때는 경로를 정해 주세요.** MCP는 파일을 프로젝트 안에 내려받는 도구입니다. 다운로드 폴더와 import 폴더를 지정하고, 받아온 모델을 공개 저장소에 커밋하지 않도록 지시문에 명시하는 편이 안전합니다.

## 오늘의 실무 포인트 (인사이트)

AI가 코드를 다 써 주는 시대에 게임 개발의 병목은 **라이선스와 리깅이 깔끔한 에셋을 빨리 구하는 일**로 옮겨 갑니다. GCD는 캐릭터 라이브러리 자체도 충분히 쓸 만하지만, 더 중요한 건 **무인증 원격 MCP 서버로 라이브러리를 에이전트의 도구로 바꿔 놓은 설계**입니다. "MCP로 캐릭터 3명 찾아 스타일을 맞춰 보여 주고, 고르면 Unity용 FBX로 받아 Animator부터 연결해 줘"를 사람의 개입 없이 한 번에 시킬 수 있습니다.

라이선스도 실무적으로 영리합니다. **상업 사용은 완전히 열고 파일 재배포만 막는** 방식은, 게임을 만드는 사람은 부담 없이 쓰되 에셋집에 다시 풀리는 것은 막는 구조입니다. 반대로 나는 파일을 밖으로 내보내는 순간 규칙을 어기게 되니, 공개 저장소·템플릿·에셋 모음이 되는 곳에는 넣지 않는 것이 첫 번째 체크포인트입니다.

마지막으로 GCD(캐릭터)와 GUI(UI 레퍼런스)가 같은 OpenGame 생태계에서 같은 MCP 패턴을 쓰는 점을 눈여겨볼 만합니다. 캐릭터는 게임에 넣는 에셋, UI는 참고만 하는 레퍼런스로 성격이 다르므로 그 구분만 지키면, 1인 개발이나 게임 잼 수준에서 시각 자료를 구하던 시간을 크게 줄일 수 있습니다.

## 자주 묻는 질문 (FAQ)

### Q. 정말 회원가입 없이 받을 수 있나요?

네. 사이트와 에이전트 가이드 모두 **계정·로그인·API 키 없이** GLB·FBX를 내려받는다고 명시합니다. OpenGame 토큰이 필요한 기능은 "내 라이브러리"(`get_my_library`, `/v1/library`)뿐입니다.

### Q. 만든 게임을 팔아도 되나요? 출처 표기는요?

판매하는 게임에도 쓸 수 있고, **크레딧 표기도 필요 없습니다**. 다만 그 게임의 빌드 밖으로 캐릭터·애니메이션 파일을 꺼내 재배포하거나 패키지·에셋팩에 넣으면 안 됩니다.

### Q. Mixamo의 캐릭터·애니메이션과 함께 쓸 수 있나요?

네. GCD 캐릭터는 **Mixamo와 같은 본 이름**을 쓰므로 기존 Mixamo 클립이 업로드나 리깅 없이 이름으로 붙습니다. 단위 차이(FBX는 cm, GLB는 m)만 조정하면 됩니다.

### Q. 내가 만든 3D 모델을 리깅해 주나요?

아니요. 사이트는 **내 모델 자동 리깅은 지원하지 않는다**고 명시합니다. 그 용도는 Mixamo 같은 서비스가 맡고, GCD는 이미 리깅된 기성 캐릭터 2,375명을 빠르게 꺼내 쓰는 데 초점이 있습니다.

### Q. 애니메이션은 몇 종류인가요? 캐릭터마다 다 있는 건가요?

**168종**이며, 사이트는 애니메이션이 **어느 캐릭터에나 재생된다**고 설명합니다. 2026-12-29 API 응답 기준 10개 그룹(Idle & stance, Locomotion, Emotes & social, Dance & fun, Melee & sword, Martial arts, Jump & parkour, Magic & powers, Ranged & combat, Hit & death)이고, 예를 들어 `breathing_idle`은 9.93초 루프 클립입니다. 전체를 한 파일로 받으려면 `/v1/animations`의 `all_in_one`(GLB) 또는 `all_as_fbx`(zip)를 씁니다.

### Q. MCP 툴이 정확히 무엇을 하나요?

`list_types`로 필터 값과 개수를 보고, `search_characters`로 조건에 맞는 캐릭터를 찾고, `get_character`로 GLB·애니메이션 포함 GLB·FBX·미리보기 이미지 주소를 받습니다. `list_animations`·`get_animation`은 동작을 찾고 받으며, `get_my_library`는 저장한 캐릭터를 읽습니다.

### Q. Game UI Database는 게임 에셋인가요?

아니요. GUI는 **게임 UI 레퍼런스 도구**입니다. 화면 15,112장은 출시작의 스타일을 본떠 만든 오리지널 콘셉트 이미지로 원작이 표기돼 있고, 이미지 자체를 재판매하는 것만 금지돼 있습니다. 게임에 넣을 에셋은 GCD에서 받으세요.

### Q. 한국어를 지원하나요?

확인한 사이트·가이드·MCP 문서·CLI 도움말은 **영어**입니다. 다만 MCP로 검색할 때 한국어로 장르를 말해도 에이전트가 `style`·`genre`·`role`·`body` 필터 값(예: `anime`, `fantasy-rpg`)으로 바꿔 호출하면 됩니다. 요청 자체는 한국어로 해도 됩니다.

## 관련 링크

- OpenGame Game Character Database: [https://opengame.io/gcd](https://opengame.io/gcd) · 에이전트 가이드 [llms.txt](https://opengame.io/gcd/llms.txt) · [MCP 안내](https://opengame.io/gcd/for/coding-agents-mcp) · [Unity 가이드](https://opengame.io/gcd/for/unity) · [Mixamo 가이드](https://opengame.io/gcd/for/mixamo)
- GCD API·MCP: `https://characters.opengame.io/v1` · `https://characters.opengame.io/mcp` · `https://characters.opengame.io/catalogue.json`
- Game UI Database: [https://opengame.io/gui](https://opengame.io/gui) · [GUI 에이전트 가이드](https://opengame.io/gui/llms.txt) · [GUI MCP 안내](https://opengame.io/gui/for/mcp-server) · `https://gui.opengame.io/mcp`
- 문의: `team@opengame.io`
- 관련 글: [게임 개발 카테고리](/category/game-dev/) · [AI와 함께 1인 미니게임 3종 만들고 개선한 과정](/ai-minigame-devlog-2026-12-29/) · [wrong-nebula/sculta — 순수 Rust 헤드리스 3D 모델링 엔진](/sculta-rust-headless-3d-modeling-engine/) · [CoplayDev/unity-mcp — Unity MCP 브리지](/coplaydev-unity-mcp-bridge/) · [johunsang/game-agent-skills — 게임 개발 AI 에이전트 스킬 24종](/game-agent-skills-24-skills-46-tools/) · [Agent Sprite Forge — 2D 게임 아트 에이전트 스킬](/agent-sprite-forge-2d-game-art-skills/) · [오픈소스 추천 카테고리](/category/github-picks/)

> 기준: 2026-12-29 16:05 KST에 `opengame.io/gcd`·`/gcd/llms.txt`·`/gcd/for/coding-agents-mcp`·`/gcd/for/unity`·`/gcd/for/mixamo`·`opengame.io/gui`·`/gui/llms.txt`·`/gui/for/mcp-server`를 직접 열어 확인. 같은 날 `characters.opengame.io/v1`·`/v1/characters?q=knight&style=anime`·`/v1/animations`과 `gui.opengame.io/v1`을 호출해 캐릭터 2,375명·애니메이션 168종(10그룹)·GUI 화면 15,112장·세트 1,574개·영상 1,574개 숫자를 대조했습니다. 라이선스 조건과 엔진별 안내는 사이트 원문을 그대로 옮겼습니다.
