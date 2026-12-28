---
layout: post
title: "[오픈소스 추천] CoplayDev/unity-mcp — 자연어로 Unity 에디터를 다루는 50개 MCP 툴 브리지 (★ 17,075 · MIT · v10.4.0)"
description: "Unity 에디터를 자연어로 조작하는 MCP 브리지 CoplayDev/unity-mcp. 50개 MCP 툴·10개 툴 그룹, Roslyn 스크립트 검증, 멀티 인스턴스 라우팅, 원격 서버 API 키 인증, v10.4.0 변경점과 설치법·보안 주의점을 정리합니다."
date: 2026-12-28 11:25:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "UnityMCP", "MCP", "Unity", "게임개발", "ClaudeCode"]
image:
  path: /images/unity-mcp-og.png
  alt: "CoplayDev/unity-mcp GitHub OpenGraph 카드 — Unity MCP acts as a bridge between AI assistants and your Unity Editor. Give your LLM tools to manage assets,… — Contributors 111 · Issues 52 · Discussions 44 · Stars 17k · Forks 2k"
permalink: /coplaydev-unity-mcp-bridge/
---

AI 코딩 에이전트는 이제 코드 편집기 안을 넘어 **실제 프로그램을 손으로 조작**하는 단계로 들어왔습니다. [CoplayDev/unity-mcp](https://github.com/CoplayDev/unity-mcp)는 **MCP for Unity**라는 이름으로 공개된 오픈소스 프로젝트로, Claude·Codex·Cursor·VS Code·Windsurf·Cline·Gemini CLI 같은 **모든 MCP 클라이언트**와 **Unity 에디터**를 Model Context Protocol로 이어 주는 브리지입니다. LLM에 "선을 그려 줘"라고 부탁하는 게 아니라, **씬과 GameObject를 만들고, C# 스크립트를 쓰고, 머티리얼·프리팹·에셋을 다루고, 테스트를 돌리고, 빌드까지 실행**하게 해 주는 **50개 MCP 툴**을 넘겨줍니다.

저장소 소개문은 한 줄로 이렇습니다. **“Unity MCP acts as a bridge between AI assistants and your Unity Editor. Give your LLM tools to manage assets, control scenes, edit scripts, and automate tasks within Unity.”** — AI 비서와 Unity 에디터 사이의 다리 역할을 하며, 에셋 관리·씬 제어·스크립트 편집·업무 자동화 도구를 LLM에 준다는 뜻입니다. 2025-03-18에 열린 저장소가 이 글을 쓰는 **2026-12-28 11:25 KST** 기준 별 **17,075**개 · 포크 **1,742**개를 모았고, MIT 라이선스에 주 언어는 **C#**(유니티 패키지)과 **Python**(MCP 서버)입니다. 최신 릴리스는 하루 전인 **2026-12-27 10:18 KST**에 나온 **`v10.4.0`**입니다.

> **이미지 안내**: 맨 위 대표 이미지는 저장소의 GitHub OpenGraph 카드(`1200×600`)를 Chirpy 대표 박스 비율(40:21)에 맞춰 위아래에 흰 여백 15px씩을 넣어 `1200×630`으로 만든 것입니다. 카드에는 `CoplayDev/unity-mcp`, 저장소 설명 앞부분(“Unity MCP acts as a bridge between AI assistants and your Unity Editor. Give your LLM tools to manage assets,…”), 검은 바탕에 분홍·파랑 그라데이션의 Coplay 로고, 그리고 `Contributors 111 · Issues 52 · Discussions 44 · Stars 17k · Forks 2k`가 찍혀 있습니다. 이 카드 속 숫자는 스냅샷이라 아래 표의 API 실측(★ 17,075 · 포크 1,742 · 열린 이슈 52 + 열린 PR 84)과 조금 다릅니다. 카드의 **Issues 52**는 실제 열린 이슈 52건과 일치하고, API의 `open_issues_count` **136**은 거기에 **열린 Pull Request 84건**이 합산된 값입니다. `Stars 17k`·`Forks 2k`는 반올림이고, `Contributors 111`은 API 기여자 집계 108명(익명 9명 포함)과 3명 차이가 납니다.

## 3줄 핵심 요약

- **Unity 에디터를 자연어로 다루는 50개 MCP 툴**: ① `core` 30개(씬·GameObject·컴포넌트·스크립트·에셋·프리팹·머티리얼·빌드·카메라·그래픽스·물리·패키지 등) ② `asset_gen` 6개(AI 3D 모델·이미지·오디오 생성, Sketchfab 임포트, Blender 브리지) ③ `vfx` 3개(셰이더·VFX·프로시저 텍스처) ④ `animation` 2개(Animator·2D 스프라이트시트) ⑤ `docs` 2개(Unity 문서 검색·리플렉션) ⑥ `scripting_ext` 2개(`execute_code` 임의 C# 실행·ScriptableObject) ⑦ `testing` 2개(`run_tests`·비동기 테스트 잡) ⑧ `ui` 1개(UI Toolkit) ⑨ `probuilder` 1개 ⑩ `profiling` 1개(Profiler·Frame Debugger). ★ **17,075** · 포크 **1,742** · 열린 이슈 **52** + 열린 PR **84**(`open_issues_count` 136) · **MIT** · 최신 **`v10.4.0`**(2026-12-27) · 기본 브랜치 **`beta`** · Unity **2021.3 LTS → 6.x** · Python **3.10+**(`uv`).
- **"툴 50개를 다 켜면 프롬프트가 터진다"는 걸 설계로 풀었습니다**: 기본은 `core` 그룹만 켜져 있고, `vfx`·`animation`·`testing`·`asset_gen` 같은 나머지 9개 그룹은 `manage_tools(action="activate", group="vfx")`로 **세션 단위**로 켜고 끕니다. 선택 기능으로 **Roslyn 스크립트 검증**(`Microsoft.CodeAnalysis` DLL을 넣으면 LLM이 쓴 C#을 컴파일 전에 의미 분석), **멀티 인스턴스 라우팅**(에디터 여러 개를 `Name@hash`로 골라 한 세션에서 라우팅), **원격 서버 API 키 인증**(HTTP 원격 모드에서 `X-API-Key` 게이트·사용자별 세션 격리)이 있습니다. **v10**에서는 툴이 29개(v9.0.0) → 47개(v10.0.0) → 50개(v10.4.0)로 늘고, 자산 생성 그룹·그룹 게이트·OS 보안 저장소 키 관리가 들어왔습니다.
- **강력한 만큼 "권한을 넘긴다"는 사실을 잊지 마세요**: `execute_code`는 유니티 에디터 안에서 **임의의 C# 코드를 실행**하고, `manage_build`·`manage_asset`·`manage_scene`은 **실제 프로젝트를 바꿉니다**. 기본 네트워크 값은 안전 쪽(로컬 HTTP는 루프백만, 원격은 HTTPS 필수, 원격 서버는 API 키 필수)이지만, 로컬 모드에는 API 키 인증이 없고 텔레메트리가 기본 켜져 있습니다(환경 변수로 끄기). **Unity Technologies 공식 제품이 아니고**(문서 명시), 저장소는 **Aura가 후원·유지보수**하며 Aura의 상용 제품(2주 무료 체험·유료 플랜)과는 별개입니다. 기본 브랜치가 `beta`이므로 설치는 **`#v10.4.0` 태그 고정**을 권합니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [CoplayDev/unity-mcp](https://github.com/CoplayDev/unity-mcp) · 표시 이름 **MCP for Unity** · 기본 브랜치 **`beta`**(`main`·`beta`·오래된 `beta-version-9.6.5-beta.6-…`·`github-repo-stats`·`claude/…` 브랜치 존재) · **2025-03-18 20:01 KST** 생성 · 저장소 크기 **46,527 KB** · GitHub 주제 태그 **16개**(`ai`, `ai-integration`, `anthropic`, `claude`, `copilot`, `cursor`, `game-development`, `gamedev`, `gemini`, `llm`, `mcp`, `model-context-protocol`, `openai`, `unity`, `unity3d`, `videogames`) · Wiki·Discussions·Projects 활성 |
| 별 · 포크 · 이슈 | ★ **17,075** · 포크 **1,742** · 구독자 **81** · `open_issues_count` **136** = **열린 이슈 52 + 열린 PR 84**(초안 PR 0) · 토론 44(OG 카드 표기) · 기여자 API **108명**(익명 9명 포함, 계정 99개) · 상위 기여자 `Scriptwonder`(Shutong Wu) 694 · `dsarno` 318 · `actions-user` 313 · `github-actions[bot]` 235 · `msanatan`(Marcus Sanatan) 120 · `justinpbarnett`(Justin Barnett) 116 — 2026-12-28 11:25 KST GitHub API 조회 기준 |
| 릴리스 · 커밋 | 최신 **`v10.4.0`**(2026-12-27 10:18 KST, “v10.4.0”) · 직전 `v10.3.0`(2026-10-04 11:52 KST) · `v10.2.0`(2026-09-02 05:27 KST) · `v10.1.2`(2026-08-03 05:48 KST) · `v10.1.0`(2026-07-14 06:15 KST) · `v10.0.2`(2026-07-14 02:30 KST) · 릴리스 누적 **69개** · 태그 **89개** · `main` 최신 커밋 `a2918e7`(10:18 KST “Merge pull request #1568 from CoplayDev/release/v10.4.0”) · `beta` 최신 커밋 `0572c1f`(10:22 KST “Merge pull request #1571 from CoplayDev/docs/10.4.0-install-pin”) · 최근 푸시 **2026-12-27 10:23 KST** · `main` 커밋 API 페이지 집계 **2,132개** |
| 버전 표기 | `main` 브랜치 `MCPForUnity/package.json` **10.4.0** · `Server/pyproject.toml` **10.4.0** · 루트 `manifest.json` **10.4.0** · `beta` 브랜치 `package.json` **10.4.1-beta.1**(다음 프리뷰) — 문서 사이트 메인 상단 배지는 아직 `v10.0.0`으로 남아 있습니다 |
| 언어 · 라이선스 | GitHub 언어 바이트 **C# 6,102,547**(유니티 에디터 플러그인) · **Python 2,468,802**(MCP 서버) · JavaScript 38,776 · CSS 35,310 · Shell 28,113 · PowerShell 8,943 · Dockerfile 960 · Batchfile 243 · **MIT**(Copyright (c) 2025 CoplayDev) |
| 요구 사양 | **Unity 2021.3 LTS → 6.x**(패키지 `"unity": "2021.3"`, 문서상 CoreCLR 6.8 경로까지 호환 shim) · **Python 3.10+**(`uv`로 설치, 3.10~3.14 분류) · **MCP 클라이언트**(Claude Desktop·Claude Code·Cursor·VS Code·Windsurf·Cline·Gemini CLI 등 25종 자동 설정) · 서버 패키지 `mcpforunityserver`(FastMCP 3.x·MCP 1.16+·FastAPI·uvicorn) · `git`(UPM git URL 설치 시) |
| 규모 | MCP 툴 **50개**(10개 그룹) · 읽기 전용 리소스 **25개**(`mcpforunity://editor/state`, `…/scene/gameobject-api`, `…/project/info`, `…/instances` 등) · 클라이언트 자동 설정 **25종** · `Server/src/services/tools/` 아래 Python 툴 모듈 **46개** · 동봉 에이전트 스킬 `unity-mcp-skill/`(`unity-mcp-orchestrator`) · `docker-compose.yml`(서버 8080 포트) |
| 만든 곳 | GitHub 조직 [CoplayDev](https://github.com/CoplayDev)(Coplay, `coplay.dev` · 공개 저장소 3개: `unity-mcp`·`coplay-unity-plugin`·`langchain-google`) · README **“Proudly sponsored and maintained by Aura — the AI assistant for Unreal & Unity.”** · 문서상 **“Not affiliated with Unity Technologies.”** |

> **숫자 이야기**: 공식 OpenGraph 카드에는 **Contributors 111 · Issues 52 · Discussions 44 · Stars 17k · Forks 2k**가 찍혀 있습니다. 11:25 KST API 실측과 맞는 값은 Issues 52(열린 이슈만)이고, 별은 17k로 반올림돼 실제 17,075와 다르며, 포크는 2k로 반올림돼 실제 1,742입니다. 기여자 수는 카드가 111명, REST API 집계가 **108명(익명 9명 포함)** 으로 3명 차이가 납니다(카드가 스냅샷이라 그사이에 갱신됐거나 집계 방식 차이로 보입니다). `open_issues_count` 136은 이슈와 PR을 합친 값이라 열린 이슈 목록과 열린 PR 목록을 따로 받아 셌습니다: **이슈 52건 + PR 84건**. 2026-12-27 이후 새 커밋은 없고, 최근 24시간 안에 별·이슈가 조금씩 움직였습니다. 숫자는 **조회 시점의 스냅샷**으로 보세요.

## 프로젝트 소개: 세 층 구조와 50개 MCP 툴

README는 이 프로젝트를 **“MCP for Unity bridges AI assistants — Claude, Codex, VS Code, local LLMs, and more — with your Unity Editor via Model Context Protocol”** 으로 소개합니다. 핵심 문장은 더 짧습니다. **“Control the Unity Editor in natural language from any MCP client — create scenes & GameObjects, edit C# scripts, manage assets, run tests, profile, and build. 50 focused MCP tool entrypoints, any client, free & MIT.”**

### 어떻게 동작하나 — 세 층과 두 전송 방식

문서 사이트는 구조를 세 층으로 설명합니다. **“Your MCP client never talks to Unity directly — the Python server in the middle handles routing, session isolation, and the chatter with the C# Editor plugin.”**

| 층 | 구성 | 하는 일 |
| :--- | :--- | :--- |
| ① MCP 클라이언트 | Claude·Claude Code·Codex·Cursor·VS Code·Windsurf·Cline·Gemini CLI·로컬 LLM 등 | Model Context Protocol로 툴·리소스를 발견하고 프롬프트를 보냅니다. 전송은 **stdio** 또는 **HTTP `/mcp`** |
| ② Python 서버 | `mcpforunityserver` (FastMCP + WebSocket 허브) · 기본 `http://localhost:8080/mcp` · 에디터와는 `ws://…/hub/plugin` | `@mcp_for_unity_tool`로 등록된 툴을 자동 발견하고, `client_id`와 활성 인스턴스 기준으로 **세션별 라우팅·세션 격리**를 합니다. 핫 리로드 가능 |
| ③ Unity 에디터 플러그인 | C# 패키지 `MCPForUnity` (UPM `com.coplaydev.unity-mcp`) | 명령을 **Unity 메인 스레드**에서 받아 Unity Editor API로 실행하고 구조화된 결과를 돌려줍니다 |

**두 가지 전송**을 지원합니다. **HTTP**가 기본(다중 에이전트·원격·공유 워크플로)이고, **stdio**는 Claude Desktop처럼 HTTP를 못 쓰는 단일 클라이언트용입니다. Claude Desktop은 HTTP를 골라 뒀어도 **조용히 stdio로 설정**된다고 문서에 적혀 있습니다. 수동 설정이 필요할 때는 이렇습니다.

```json
// HTTP (기본) — Cursor·Windsurf·Antigravity·VS Code·Cline 등
{
  "mcpServers": {
    "unityMCP": { "url": "http://localhost:8080/mcp" }
  }
}
```

```json
// VS Code는 키 이름이 servers (mcpServers 아님)
{
  "servers": {
    "unityMCP": { "type": "http", "url": "http://localhost:8080/mcp" }
  }
}
```

```json
// stdio (Claude Desktop, 또는 HTTP가 없는 클라이언트)
{
  "mcpServers": {
    "unityMCP": {
      "command": "uvx",
      "args": ["--from", "mcpforunityserver", "mcp-for-unity", "--transport", "stdio"]
    }
  }
}
```

### 50개 툴, 10개 그룹

[툴 레퍼런스](https://coplaydev.github.io/unity-mcp/reference/tools)는 Python 툴 레지스트리에서 **자동 생성**되고, CI가 문서가 어긋나면 실패합니다. 2026-12-28 기준 50개 툴은 10개 그룹으로 나뉩니다.

| 그룹 | 기본 | 툴 수 | 대표 툴 |
| :--- | :---: | :---: | :--- |
| `core` | 켜짐 | **30** | `manage_scene` · `manage_gameobject` · `manage_components` · `manage_prefabs` · `manage_asset` · `manage_material` · `manage_script` · `create_script` · `script_apply_edits` · `apply_text_edits` · `validate_script` · `read_console` · `refresh_unity` · `manage_editor` · `manage_build` · `manage_camera` · `manage_graphics` · `manage_physics` · `manage_packages` · `find_gameobjects` · `batch_execute` · `manage_tools` · `set_active_instance` 등 |
| `asset_gen` | 꺼짐 | **6** | `generate_model`(Tripo·Meshy·fal·Rodin) · `generate_image`(fal.ai·OpenRouter) · `generate_audio`(fal.ai) · `import_model`(Sketchfab) · `import_model_file`(로컬 FBX/OBJ/glTF) · `blender_bridge`(BlenderMCP 애드온 소켓 `127.0.0.1:9876`) |
| `vfx` | 꺼짐 | **3** | `manage_vfx`(ParticleSystem·VisualEffect·LineRenderer·TrailRenderer) · `manage_shader` · `manage_texture`(프로시저 텍스처) |
| `animation` | 꺼짐 | **2** | `manage_animation`(Animator·AnimationClip) · `manage_sprite`(2D 스프라이트시트 슬라이스→클립·AnimatorController, v10.4.0 신규) |
| `docs` | 꺼짐 | **2** | `unity_docs`(docs.unity3d.com 검색) · `unity_reflect`(라이브 C# API 리플렉션) |
| `scripting_ext` | 꺼짐 | **2** | `execute_code`(에디터 안에서 **임의 C# 실행**) · `manage_scriptable_object` |
| `testing` | 꺼짐 | **2** | `run_tests`(비동기 잡 시작 → `job_id`) · `get_test_job` |
| `ui` | 꺼짐 | **1** | `manage_ui`(UI Toolkit·UXML·USS·UIDocument) |
| `probuilder` | 꺼짐 | **1** | `manage_probuilder`(`com.unity.probuilder` 필요) |
| `profiling` | 꺼짐 | **1** | `manage_profiler`(Profiler 세션·카운터·메모리 스냅샷·Frame Debugger) |

여기에 읽기 전용 리소스 **25개**가 따로 있습니다. 툴이 상태를 바꾸고 리소스가 상태를 보여 주는 구조로, `mcpforunity://editor/state`, `mcpforunity://scene/gameobject-api`, `mcpforunity://gameobject/components`, `mcpforunity://project/info`, `mcpforunity://instances`, `mcpforunity://custom-tools`, `mcpforunity://tool-groups` 같은 URI를 가집니다.

### Tool Groups: `core`만 켜 두고 필요할 때 켜는 이유

[Tool Groups 문서](https://coplaydev.github.io/unity-mcp/guides/tool-groups)는 이유를 솔직하게 적어 둡니다. **“MCP for Unity ships 50 tools, but exposing all of them to the LLM at once balloons the prompt and dilutes routing decisions. So tools are sorted into groups, and only `core` is enabled by default.”** 세 가지 이유를 꼽습니다.

1. **프롬프트 경제** — 보이는 툴 하나하나가 매 호출마다 토큰을 먹습니다. 안 쓰는 툴을 숨기면 실질적인 비용이 줄어듭니다. 실제로 열린 이슈 **#1482**는 “기본 툴 목록이 약 **16.7k 프롬프트 토큰**”이라고 지적합니다.
2. **라우팅 정확도** — 50개 중에서 고르는 것보다 30개 `core` 중에서 고르는 편이 잘못된 툴 선택이 확실히 줄어듭니다.
3. **패키지 위생** — `probuilder` 그룹 툴은 `com.unity.probuilder` 패키지가 설치돼 있어야 동작합니다. 기본으로 숨겨 두면 불필요한 오류를 피합니다.

```text
# 대화로 시키는 법
"vfx 그룹을 활성화해서 셰이더를 작성하자"

# 어시스턴트가 이렇게 호출합니다
manage_tools(action="activate", group="vfx")
manage_tools(action="list_groups")
manage_tools(action="deactivate", group="vfx")
```

`sync`는 유니티 에디터 쪽 토글 UI(`Window > MCP for Unity > Tools`) 상태를 현재 세션으로 끌어오고, `reset`은 기본값(`core`만)으로 되돌립니다. 에디터 토글은 서버 쪽 가시성을, `manage_tools`는 **세션별** 가시성을 제어합니다. `Server/src/services/registry/tool_registry.py`에 `DEFAULT_ENABLED_GROUPS = {"core"}`가 명시돼 있습니다.

### Roslyn 검증: LLM이 쓴 C#을 컴파일 전에 걸러내는 선택 장치

[Roslyn Script Validation](https://coplaydev.github.io/unity-mcp/guides/roslyn)은 **선택** 기능입니다. 기본은 빠른 **구조적 검증기**가 스크립트를 보고, Roslyn DLL을 설치하면 `validate_script`가 **정의되지 않은 네임스페이스·타입·메서드까지 의미 분석**합니다. 문서는 “대부분의 사용자에게는 필요 없다”고 말하면서도, **LLM이 감독 없이 C#을 많이 쓰게 할 때**, 구조 검증기를 통과한 컴파일 오류가 반복될 때 켜라고 권합니다.

- **원클릭 설치**: `Window → MCP for Unity` → Scripts / Validation 탭 → **Install Roslyn DLLs**. NuGet 패키지를 받아 `Assets/Plugins/Roslyn/`에 넣고 Scripting Define Symbols에 `USE_ROSLYN`을 추가합니다.
- **수동 설치**: NuGetForUnity로 `Microsoft.CodeAnalysis` **v5.0**, `SQLitePCLRaw.core` **v3.0.2**, `SQLitePCLRaw.bundle_e_sqlite3` **v3.0.2**를 설치하고 `USE_ROSLYN` 정의를 추가한 뒤 재시작합니다.
- 상태 패널에 `Roslyn: enabled`가 보이면 활성이고, `USE_ROSLYN`을 빼면 구조 검증기로 되돌아갑니다.

### 멀티 인스턴스 라우팅: 에디터 여러 개를 세션 하나로

[Multi-Instance Routing](https://coplaydev.github.io/unity-mcp/guides/multi-instance)은 Unity 에디터를 여러 개 열어 두고 **한 MCP 세션에서 골라 쓰는** 방법을 설명합니다. 각 에디터는 `Name@hash`(예: `MyGame@a1b2c3d4`, `Name`은 Player Settings의 `productName`, `hash`는 프로젝트 경로에서 나온 8자)로 식별되고, `mcpforunity://instances` 리소스에서 목록을 읽습니다.

```text
set_active_instance(instance="MyGame@a1b2c3d4")     # 세션 기본 인스턴스 지정
set_active_instance(instance="a1b")                 # 해시 접두어
set_active_instance(instance="6401")                # 포트 번호 (stdio 전용)

manage_scene(action="get_hierarchy", unity_instance="MyGame@a1b2c3d4")  # 한 호출만 라우팅
```

문서에는 실제로 겪은 함정이 숫자와 함께 적혀 있습니다. **에디터 하나는 한 번에 한 명령만** 실행하므로, 에이전트 네 개가 동시에 쓰기 작업을 걸면 평소 5초 걸리던 읽기가 **17초까지** 늘었고, 배치로 묶어도 호출당 2~3초가 평평하게 유지돼 처리량이 늘지 않았습니다. 도메인 리로드 순간에는 `Instance 'MyGame@a1b2c3d4' not found. Available: none.` 같은 **거짓 오류**가 나는데, 실제로는 명령이 유니티에 닿지 않았으니 재시도해도 안전합니다. 반대로 **이미 유니티에서 실행 중인데 30초 예산을 넘겨** 타임아웃된 경우(주로 `execute_code`, 긴 임포트, 테스트 실행)는 결과만 버려지고 **효과는 적용된 상태**라 재시도하면 두 번 적용됩니다. 문서는 이 경우 `hint: "retry"`를 “확인 후 재시도”로 읽으라고 합니다. 4개 에이전트가 11분 동안 527번 호출해도 에디터는 살아 있었고 메모리 증가도 작업량에 비례해 평평했다고 적혀 있습니다.

### v10 업그레이드 포인트: 툴 29 → 47 → 50, 자산 생성, 안전장치

[v10 릴리스 노트](https://coplaydev.github.io/unity-mcp/migrations/v10)는 v9.0.0과 비교해 다섯 가지를 강조합니다.

| 영역 | v9.0.0 | v10 |
| :--- | :--- | :--- |
| 툴 카탈로그 | 29개, 대부분 하나의 평평한 화면 | 47개(v10.0.0) → **50개(v10.4.0)**, 10개 그룹 |
| 툴 가시성 | 그룹 메타데이터 없음 | `core`만 기본, 나머지는 `manage_tools`로 옵트인 |
| 에디터 자동화 영역 | 씬·오브젝트·컴포넌트·스크립트·에셋·프리팹·머티리얼·셰이더·VFX·테스트 | 빌드 오케스트레이션, 카메라/Cinemachine, 렌더 파이프라인·그래픽스, 패키지, 물리, 애니메이션, UI Toolkit, 프로파일링, ProBuilder, 프로시저 텍스처 추가 |
| 자산 생성/임포트 | 외부 생성 제공자 없음 | **`asset_gen` 그룹**(Tripo·Meshy 모델, fal.ai·OpenRouter 이미지, Sketchfab 임포트, 로컬 FBX/OBJ/glTF 핸드오프) |
| 안전 모델 | 코어 툴·커스텀 툴·인스턴스 라우팅 | 그룹 게이트 고권한 툴, **OS 보안 저장소에 제공자 키 보관**, 프로젝트 범위 임포트 강화, 아카이브·경로 검증, 테스트 확대 |

v10은 **“No hosted MCP for Unity asset-generation credits”** 라고 못 박습니다(자체 크레딧을 주지 않음). 이 문서는 v10.0.0 시점의 47개를 적어 두었는데, 이후 `manage_sprite`·`generate_audio`·`blender_bridge` 같은 툴이 더해져 지금 툴 레퍼런스는 50개입니다.

**v10.4.0(2026-12-27)** 릴리스 노트의 특징을 골라 보면 이렇습니다. 신규로 **2D 스프라이트시트 애니메이션용 `manage_sprite`**(#1338), **Rodin 텍스트→GLB 생성 옵트인**(#1552), **MiniMax Code CLI 클라이언트 설정기**(#1535), Meshy 모델 옵션 갱신(#1534)이 들어왔고, 수정으로는 플레이 모드 스크린샷의 PlayerLoop 재진입 문제·카메라 렌더 폴백(#1428), **`MCPForUnity.Runtime`이 플레이어 빌드에 들어가지 않게** 하는 수정(#1512), 네이티브 필드 설정·불변 문화권 숫자 파싱(#1419·#1416), Play 모드 새로고침 즉시 응답(#1542), Windows 자동 재연결·유니코드 경로(#1493·#1451), **Unity 7 어셈블리·조명 API 호환**(#1449) 등이 포함됐습니다. 새 기여자 **17명**이 처음 참여한 릴리스이기도 합니다.

### 자산 생성(`asset_gen`)은 "키를 유니티 안에 두는" BYOK

`asset_gen` 그룹은 문서상 **꺼져 있고**, `manage_tools(action="activate", group="asset_gen")`로 켭니다. 제공자는 사용자 키(BYOK)를 씁니다.

- **제공자**: 모델은 **Tripo**(기본)·**Meshy**·**fal**·**Rodin(Hyper3D)**, 이미지는 **fal.ai**·**OpenRouter**, 오디오는 **fal.ai**, 모델 마켓 임포트는 **Sketchfab**, 로컬 파일은 `import_model_file`, Blender는 `blender_bridge`(BlenderMCP 애드온과 소켓 `127.0.0.1:9876`)입니다.
- **키 보관**: 에디터 Asset Gen 탭에 입력한 개인 키는 **OS 보안 저장소**(macOS 키체인, Windows Credential Manager, Linux libsecret/Secret Service)에 저장됩니다. 문서는 **“Personal keys are not written to project assets, `EditorPrefs`, generated docs, or MCP tool parameters. The MCP client can request a generation job, but it does not receive provider credentials.”** 라고 적습니다.
- **Rodin**: `MCPFORUNITY_RODIN_API_KEY` 환경 변수나 저장된 개인 키가 없으면 **제한된 공용 체험판**을 씁니다. `generate_model(action="list_providers")`로 `enabled`·`auth_mode`(`public_trial`/`personal`)를 확인하고, 개인 사용은 과금될 수 있습니다. 프롬프트 한도 1,024 UTF-16 코드 유닛, Gen-2.5-Low 텍스트→GLB만 지원합니다.
- **비동기 잡**: 생성·임포트는 **`job_id`를 즉시 돌려주고** `action="status"`로 폴링합니다. `resume`은 원래 자격 증명이 같은 에디터 세션에 있을 때만 재개합니다.
- **로컬 이미지 입력**: v10은 `image_url`(외부 호스팅)과 `image_path`(로컬, 보통 `Assets/` 아래)를 구분합니다. Meshy 이미지→3D와 fal/OpenRouter 이미지→이미지는 로컬 파일을 base64 데이터 URI로 보낼 수 있지만, Tripo 이미지→3D는 아직 호스팅 `image_url`만 됩니다.
- **GLB 임포트**: `glTFast` 패키지가 필요하고(설치 없으면 지오메트리·머티리얼 누락), **FBX 임포트에는 필요 없습니다**. 생성·임포트 파일은 프로젝트 `Assets/` 아래로만 풀리고, 아카이브는 허용 목록 외 확장자·경로 이탈·스크립트가 있으면 거부됩니다.

### `unity-mcp-skill`과 커스텀 툴

저장소에는 에이전트가 잘 쓰도록 돕는 **`unity-mcp-skill/SKILL.md`**(이름 `unity-mcp-orchestrator`)가 들어 있습니다. “리소스 먼저 읽기”(`mcpforunity://editor/state` → `mcpforunity://scene/gameobject-api` → `find_gameobjects` → 실행 → `read_console`·스크린샷으로 검증) 순서와, 스크립트를 쓰고 나면 컴파일을 기다려 콘솔을 확인하라는 규칙이 적혀 있습니다. 예시들은 유니티 버전·입력 시스템(UGUI/TMP/Input System)에 따라 다를 수 있으니 **템플릿으로 보고**, 적용 전에 대상·컴포넌트를 먼저 검증하라고 명시합니다.

또 C# `[McpForUnityTool]` 속성으로 **프로젝트 전용 커스텀 툴**을 등록할 수 있습니다. 서버의 프로젝트 범위 커스텀 툴이 켜져 있으면 `mcpforunity://custom-tools`에 목록이 보이고 `execute_custom_tool(tool_name=..., parameters=...)`로 실행하며, 꺼져 있으면 일반 툴처럼 목록에 나타납니다.

## 기존 게임 개발 AI 글과 비교하면

이 블로그의 `오픈소스 추천` 코너에는 게임 개발을 다룬 AI 글들이 이미 몇 편 있습니다. [Agent Sprite Forge](/agent-sprite-forge-2d-game-art-skills/)(#16)와 [johunsang/game-agent-skills](/game-agent-skills-24-skills-46-tools/)(#20)와 나란히 놓으면 이 프로젝트의 자리가 분명해집니다.

| | **이 글 · CoplayDev/unity-mcp**(#23) | [Agent Sprite Forge](/agent-sprite-forge-2d-game-art-skills/)(#16) | [johunsang/game-agent-skills](/game-agent-skills-24-skills-46-tools/)(#20) |
| :--- | :--- | :--- | :--- |
| 성격 | **Unity 에디터를 직접 조작하는 MCP 서버(실행 프로그램)** + 유니티 패키지 | 2D 게임 아트 에이전트 스킬 **5종** + Python 처리 도구 | 게임 개발 스킬 **24종**(문서 지침) + 오픈소스 **46종** 큐레이션 |
| 대상 엔진 | **Unity 2021.3 LTS → 6.x 전용** | 엔진 무관(Godot 4·Aseprite 내보내기, 단일 HTML 페이지) | 엔진 무관(절차·체크리스트) |
| 별(★) | **17,075** | 8,863 | 6 |
| 라이선스 | MIT | MIT | MIT |
| 코드·실행 | **C# 유니티 플러그인 + Python 서버**(실제로 에디터 API·테스트·빌드를 실행) | Python 도구 + AI 이미지 생성 CLI | 실행 코드 없음(프롬프트 지침 + 점검 스크립트 1개) |
| 무엇을 바꾸나 | **씬·GameObject·컴포넌트·C# 스크립트·머티리얼·프리팹·프로젝트 설정·빌드** | 픽셀 스프라이트·모션 클립·맵·브라우저 HTML 게임 | 산출물을 만들지 않고 작업 순서·QA 체크리스트를 제공 |
| 설치는 | UPM git URL·Asset Store·OpenUPM + MCP 클라이언트 설정 | `npx skills` 또는 호스트별 설치 | `npx skills`·수동 복사 |
| 주로 쓰는 때 | **Unity 프로젝트 안에서 만들고, 고치고, 테스트·빌드하기** | 2D 그림 자산 만들기 | 기획·밸런스·타격감·성능·접근성·출시 점검 |
| 겹치는 곳 | 게임 개발 AI·에이전트라는 목표는 같으나 **엔진 안에서 실행** | 유니티에 넣을 스프라이트를 만들고 unity-mcp가 씬에 배치 | 체크리스트를 스킬로 주면 unity-mcp가 그 절차를 실제로 실행 |

**어떻게 나눠 쓰면 좋을까요?** 세 가지로 정리됩니다.

1. **"그림을 먼저 만들고(ASF) → 엔진에 넣는다(unity-mcp)"** — [Agent Sprite Forge](/agent-sprite-forge-2d-game-art-skills/)(#16)는 프롬프트 한 줄로 픽셀 캐릭터·모션·맵·HTML 게임을 만들고, Aseprite·Godot 4·PNG 프레임 시트로 내보냅니다. 그 결과를 Unity로 가져와 **스프라이트시트 슬라이스와 AnimatorController 생성(`manage_sprite`, v10.4.0 신규)**·씬 배치·머티리얼 설정까지 하는 쪽이 unity-mcp입니다. 둘 다 MIT이지만, ASF는 **그림**을, unity-mcp는 **프로젝트**를 책임집니다.
2. **"절차서(game-agent-skills) → 실행(unity-mcp)"** — [game-agent-skills](/game-agent-skills-24-skills-46-tools/)(#20)는 기획·레벨·밸런스·전투·카메라·물리·성능·접근성·라이선스·출시까지 **24종의 지침 문서**를 주고, 어떤 도구를 쓸지는 에이전트가 고릅니다. Unity 프로젝트라면 그 "손"이 unity-mcp입니다. 예를 들어 “전투 타격감 점검해 줘”라는 요청에 게임 스킬의 점검 체크리스트를 따르게 하고, 유니티 에디터에서는 `manage_components`·`manage_camera`·`manage_profiler`·`run_tests`로 실제 씬과 로그를 확인하는 식입니다. 또 unity-mcp는 **툴 레퍼런스가 레지스트리에서 자동 생성**되고 CI가 문서가 실제 툴과 어긋나면 실패하는 반면, game-agent-skills는 사람이 쓴 스킬 문서를 별도 점검 스크립트로 검사하는 차이가 있습니다.
3. **"텍스트 밖 도구([impeccable](/impeccable-design-vocabulary-coding-agent/)(#14)·[mattpocock/skills](/mattpocock-skills-for-real-engineers/)(#18))와는 층이 다릅니다"** — 그 글들은 코드·UI를 **만드는 동안 지킬 규칙과 점검**을 다루고, unity-mcp는 **실행 중인 유니티 에디터**를 다룹니다. 코드 품질은 mattpocock/skills로, Unity 프로젝트 조작은 unity-mcp로, UI 감사는 impeccable로 나눠 쓸 수 있습니다. 반대로 **Unity가 아닌 엔진**(Godot 등)이 주 무대라면 ASF·game-agent-skills가 더 맞습니다. Unity용 오픈소스 MCP가 필요하면 [VoltAgent/claude-code-skills](/claude-code-skills-directory/)(#5) 같은 디렉터리에서 다른 서버를 함께 찾아보고, 엔진 밖 영상·데모는 [HyperFrames](/heygen-hyperframes-ai-video-editor/)(#19)·[demolab](/google-gemini-demolab-agent-skills/)(#22)이 맡으면 됩니다.

> 이 블로그가 다룬 관련 글: [Agent Sprite Forge](/agent-sprite-forge-2d-game-art-skills/) (#16) · [game-agent-skills](/game-agent-skills-24-skills-46-tools/) (#20) · [VoltAgent/claude-code-skills](/claude-code-skills-directory/) (#5) · [impeccable](/impeccable-design-vocabulary-coding-agent/) (#14) · [mattpocock/skills](/mattpocock-skills-for-real-engineers/) (#18) · [HyperFrames](/heygen-hyperframes-ai-video-editor/) (#19) · [demolab](/google-gemini-demolab-agent-skills/) (#22) · [오픈소스 추천 카테고리](/category/github-picks/)

## 어디에 쓰면 좋을까? (주요 활용처)

### 1. 프로토타입·게임잼: 말로 씬을 만들고 바로 플레이

문서의 첫 프롬프트는 **“Create a red, blue, and yellow cube in the current scene, spaced one unit apart on the X axis.”** 입니다. 어시스턴트는 `manage_scene`/`find_gameobjects`로 씬을 보고 → `manage_gameobject`로 큐브 3개 → `manage_material` → `manage_components` 순서로 실행하고, 왕복은 보통 **5~15초**입니다. “WASD와 더블 점프가 되는 플레이어 컨트롤러를 만들어 줘”, “방향광이 없으면 추가하고 (0, 2, -5)의 카메라를 큐브 쪽으로 돌려 줘” 같은 요청을 이어 붙일 수 있습니다. 문서는 URP/HDRP 프로젝트에서 머티리얼이 회색으로 나오면 “이 프로젝트는 URP니까 URP/Lit 셰이더를 써라”고 **명시**하라고 조언합니다.

### 2. 반복 에디터 작업 자동화와 회귀 테스트

`batch_execute`로 여러 명령을 한 번에 보내고, `run_tests`+`get_test_job`으로 EditMode/PlayMode 테스트를 비동기로 돌리고, `read_console`로 결과를 읽습니다. 에셋 일괄 처리, 씬 검증, 테스트 픽스처 프로젝트 조작처럼 **사람이 반복해서 클릭하던 일**에 맞습니다. CLI(`unity-mcp`)도 있어서 `unity-mcp scene hierarchy`, `unity-mcp gameobject find "Player"`, `unity-mcp camera screenshot` 같은 명령을 셸·스크립트에서 쓸 수 있습니다(CLI는 **로컬 HTTP만** 지원).

### 3. C# 스크립트 생성·리팩터링과 검증 루프

`create_script` → `script_apply_edits`(메서드/클래스 단위 구조적 편집) → `validate_script` → `refresh_unity` → `read_console` 순서로 **쓰고-검증하고-콘솔로 확인**하는 루프를 만듭니다. Roslyn 검증을 켜면 컴파일 전에 의미 분석으로 더 많이 걸러 줍니다. `unity_docs`·`unity_reflect`로 Unity API 문서와 실제 리플렉션 결과를 확인하게 할 수 있어, “존재하지 않는 API를 그럴듯하게 지어내는” 문제를 줄이는 데 도움이 됩니다.

### 4. 에셋 생성·임포트 파이프라인(`asset_gen`)

‘나무 의자 모델을 만들어서 씬 중앙에 배치해 줘’처럼 **모델·이미지·오디오를 생성해 바로 프로젝트에 넣는** 흐름을 만들 수 있습니다. Blender에서 작업한 FBX/OBJ/glTF를 `import_model_file`로 넘기는 반자동 경로도 있습니다. 다만 제공자 키·요금·이용 약관은 각 제공자 몫이고, 생성물은 사람이 검수해야 합니다.

### 5. 여러 프로젝트·여러 에이전트를 한 서버로

유니티 에디터를 LTS와 Unity 6으로 나란히 띄워 비교하거나, 런타임 프로젝트와 툴링 프로젝트를 동시에 연결할 때 **멀티 인스턴스 라우팅**이 유용합니다. HTTP 모드에서는 MCP 세션(`MCP-Session-Id`) 단위로 인스턴스 상태가 관리돼 두 클라이언트가 같은 서버에서 서로 다른 에디터를 동시에 조작할 수 있습니다. 팀 공유 서버로 쓸 때는 **원격 서버 모드**(`--http-remote-hosted`)와 API 키 인증으로 사용자별 세션을 격리합니다.

### 6. 빌드·프로파일링·성능 점검

`manage_build`로 플랫폼 전환·빌드 설정·빌드 프로필·배치 빌드를 다루고, `manage_profiler`로 Profiler 세션·카운터·메모리 스냅샷·Frame Debugger를 봅니다. `manage_graphics`는 렌더 파이프라인 설정·포스트프로세싱·라이트 베이킹·렌더링 통계를 다룹니다. “이 씬의 렌더링 통계를 뽑아서 병목 후보를 정리해 줘” 같은 요청을 에이전트에게 시킬 수 있는 재료입니다.

## 어떻게 쓰는지 (설치와 빠른 시작)

### ① 사전 준비

- **Unity 2021.3 LTS 이상**(문서상 6.x, CoreCLR 6.8 경로까지)
- **Python 3.10+** 와 [`uv`](https://docs.astral.sh/uv/getting-started/installation/) — 설정 마법사가 없으면 설치를 안내합니다
- **MCP 클라이언트** 하나 — Claude Desktop·Claude Code·Cursor·VS Code Copilot·GitHub Copilot CLI·Windsurf·Cline·Codex·Gemini CLI·Qwen Code·OpenCode·Kiro·Trae 등
- UPM git URL로 설치할 때는 **`git`이 PATH에** 있어야 합니다

### ② 유니티 패키지 설치 — 세 가지 경로

README의 **Quickstart**는 이렇게 적혀 있습니다. “Unity → Package Manager → Add from git URL”에 주소를 넣고, **`Window → MCP for Unity → Configure All Detected Clients`** 로 클라이언트를 설정한 뒤, “Create a cube at the origin and add a Rigidbody.”를 프롬프트하는 순서입니다.

```text
# 방법 1 — UPM git URL (가장 빠름)
https://github.com/CoplayDev/unity-mcp.git?path=/MCPForUnity#main
https://github.com/CoplayDev/unity-mcp.git?path=/MCPForUnity#v10.4.0   ← 릴리스 고정(권장)
https://github.com/CoplayDev/unity-mcp.git?path=/MCPForUnity#beta      ← 다음 베타 프리뷰

# 방법 2 — Unity Asset Store (Add to My Assets → Package Manager → My Assets)
https://assetstore.unity.com/packages/tools/generative-ai/mcp-for-unity-ai-driven-development-329908

# 방법 3 — OpenUPM
openupm add com.coplaydev.unity-mcp
```

> **버전 고정이 중요합니다**: 저장소 기본 브랜치가 `beta`이고, 2026-12-28 현재 `main` 패키지가 **10.4.0**, `beta` 패키지가 **10.4.1-beta.1**입니다. README도 `#main`을 `#v10.4.0`으로 바꿔 릴리스를 고정하라고 안내합니다. UPM은 태그를 그대로 받으니 `#v10.4.0`처럼 태그를 붙이면 재현성이 생깁니다.

### ③ 서버와 클라이언트 연결

패키지를 넣으면 **설정 마법사**가 자동으로 열립니다. ① Python·`uv` 상태를 확인하고 ② **Done**을 누르면 이 PC에서 감지된 MCP 클라이언트 목록이 나오고 ③ 쓸 클라이언트를 고르고 **Configure Selected**를 누릅니다. 언제든지 **Window → MCP for Unity**에서 서버 시작/중지·전송(HTTP/stdio) 전환·클라이언트 재설정을 할 수 있고, 상태 패널이 `Connected`이면 준비 끝입니다. 클라이언트별 주의점은 이렇습니다.

- **Claude Desktop**은 stdio만 지원하므로 자동으로 stdio로 설정됩니다.
- **Cursor·Antigravity·OpenClaw**는 자동 설정 뒤에도 각자 설정에서 MCP 토글(OpenClaw는 `openclaw-mcp-bridge` 플러그인)을 켜야 합니다.
- **Pi**는 MCP 확장이 없으므로 `pi install npm:pi-mcp-adapter`를 먼저 설치해야 합니다.
- **Claude Code·VS Code·Windsurf·Cline·CLI 클라이언트**는 설정 후 자동 연결됩니다.

### ④ 첫 프롬프트와 응답 순서

```text
"현재 씬에 빨강·파랑·노랑 큐브를 X축으로 1유닛 간격으로 만들어 줘."
```

어시스턴트가 `manage_scene`/`find_gameobjects`로 씬을 확인 → `manage_gameobject` 세 번 → `manage_material` → `manage_components`로 이어 가고, 계층(Hierarchy) 패널에 큐브 세 개가 생깁니다. 이어서 “WASD 플레이어 컨트롤러에 더블 점프 추가”나 “EditMode 테스트를 전부 돌려서 실패한 것만 알려 줘”(이때 `testing` 그룹 활성화 필요) 같은 확장 요청을 해 볼 수 있습니다.

### ⑤ 툴 그룹 켜기

```text
"vfx 그룹을 활성화해서 셰이더를 만들자"
→ manage_tools(action="activate", group="vfx")

"테스트를 돌리자"
→ manage_tools(action="activate", group="testing")
→ run_tests(...) → get_test_job(job_id=...)
```

툴이 보이지 않는다면 `manage_tools(action="list_groups")`로 그룹 상태부터 확인하세요. http 세션은 `core`만 켜진 상태로 시작하고, `Window > MCP for Unity > Tools`에서 에디터 쪽 토글을 바꿨다면 `manage_tools(action="sync")`로 현재 세션과 맞춥니다.

### ⑥ 선택 기능: Roslyn 검증과 자산 생성

- **Roslyn**: `Window → MCP for Unity` → Scripts / Validation 탭 → **Install Roslyn DLLs** → 재시작 → 상태 패널에 `Roslyn: enabled` 확인.
- **자산 생성**: `manage_tools(action="activate", group="asset_gen")` → 에디터 **Asset Gen** 탭에 제공자 키 입력(OS 보안 저장소에 저장) → `generate_image`·`generate_model`·`generate_audio` 호출. GLB를 쓸 거면 `glTFast`를 먼저 설치합니다.

### ⑦ 원격 서버 모드와 CLI

원격 서버는 **HTTP 전송에서만** API 키 인증이 동작합니다. `--http-remote-hosted`를 켜면 **`--api-key-validation-url`이 필수**이고, 없으면 서버가 오류를 로그하고 **종료 코드 1**로 끝납니다.

```bash
python -m src.main \
  --transport http \
  --http-host 0.0.0.0 \
  --http-port 8080 \
  --http-remote-hosted \
  --api-key-validation-url https://auth.example.com/api/validate-key \
  --api-key-login-url https://app.example.com/api-keys \
  --api-key-cache-ttl 120 \
  --api-key-service-token-header X-Service-Token \
  --api-key-service-token "your-server-secret"
```

에디터에서는 **HTTP Remote** 모드를 고르고 API 키를 입력합니다. 키는 그 PC의 `EditorPrefs`에 저장되고(소스 관리 대상 아님), 클라이언트 설정기들이 `X-API-Key` 헤더를 자동으로 넣어 줍니다. `docker-compose.yml`도 들어 있어 컨테이너로 서버를 띄울 수 있습니다(기본 8080 포트).

```bash
# CLI 예시 — 로컬 HTTP 전용
unity-mcp status
unity-mcp instance list
unity-mcp scene hierarchy
unity-mcp gameobject find "Player"
unity-mcp camera screenshot --file-name "level_preview"
```

### ⑧ 업데이트 후에는 설정 재확인

패키지를 업데이트했으면 **Window → MCP for Unity → Configure All Detected Clients**를 다시 실행하세요. 문서는 “설정기는 **멱등(idempotent)** 하게 쓰므로 몇 번을 다시 실행해도 안전하다”고 적습니다.

## 보안 · 라이선스 · 운영 시 주의사항

### 라이선스와 지원 범위

- **MIT**(Copyright (c) 2025 CoplayDev): 무료로 쓰고 고치고 상업적으로 배포할 수 있으며, 재배포 시 라이선스·저작권 고지를 유지해야 합니다. MCP 서버(PyPI `mcpforunityserver`)도 MIT입니다.
- **Unity Technologies 공식 제품이 아닙니다**: 문서 사이트 첫 페이지는 “MIT licensed. Sponsored and maintained by **Aura**. **Not affiliated with Unity Technologies.**” 라고 명시합니다. Unity에서 공식 지원·SLA·보증을 받는 제품이 아니라, CoplayDev 조직이 운영하는 커뮤니티 오픈소스입니다.
- **Aura와의 관계**: README는 “Proudly sponsored and maintained by **Aura** — the AI assistant for Unreal & Unity.” 라고 적습니다. 즉 이 저장소는 **Aura가 후원·유지보수**하는 오픈소스(MIT)이고, Aura의 **상용 AI 에이전트 제품**은 별도입니다. Aura 공식 홈페이지 기준으로 2주 무료 체험과 유료 플랜(Indie 월 $20·연 결제 시 월 $10, Pro $40, Ultimate $200 등)이 있고, Aura는 Unity 2022.3 LTS 이상을 지원합니다. “오픈소스 MCP for Unity=무료”와 “Aura 유료 제품=별개”를 섞지 말고 도입 비용을 계산하세요.
- **보안 취약점 신고는 비공개로**: `SECURITY.md`는 **공개 이슈로 보안 취약점을 올리지 말고** `security@coplay.dev`로 신고하라고 합니다. **영업일 3일 내 확인·10일 내 초기 평가**를 목표로 하고, `main`·최신 `beta`만 지원하며 **이전 릴리스는 지원하지 않습니다**. 취약점으로 보는 것에는 MCP 메시지 조작을 통한 원격 코드 실행, 원격 서버 인증 우회, 프로젝트 루트 밖 파일 읽기/쓰기, 허용 목록을 벗어난 네트워크 요청, 로그·텔레메트리·오류 응답의 키 유출이 포함됩니다.

### LLM에 에디터·C# 실행 권한을 준다는 것

이 프로젝트의 성격상 가장 중요한 경고는 **“에이전트가 프로젝트를 실제로 바꾼다”** 는 점입니다. `manage_scene`·`manage_gameobject`·`manage_asset`·`manage_prefabs`는 말 그대로 씬과 에셋을 수정·삭제하고, **`execute_code`는 유니티 에디터 안에서 임의의 C# 코드를 실행**합니다(이 툴은 `scripting_ext` 그룹에 있어 기본으로 꺼져 있습니다).

- **자동 승인 범위를 그대로 두고 `execute_code`·대량 편집을 맡기지 마세요.** 유니티 프로젝트는 버전 관리(Git)로 커밋 전 상태를 남기고, 실험은 사본 프로젝트·새 브랜치에서 하는 편이 안전합니다.
- **고권한 툴은 그룹 게이트**로 막혀 있습니다. 쓰지 않을 때는 `deactivate`로 끄고, `asset_gen`도 쓸 때만 켜세요(의도치 않은 제공자 호출을 막는 설계입니다).
- **`execute_code`의 파일 조작 제한 요청은 아직 열려 있습니다**: 이슈 **#1438**은 `execute_code`의 파괴적 파일 작업(예: `File.Delete`)에 경로 허용 목록을 두자고 제안합니다. 현재 기준으로는 툴 설명·그룹 게이트·프로젝트 백업에 의존해야 합니다.
- **커스텀 툴**: 프로젝트에서 `[McpForUnityTool]`로 등록한 커스텀 툴도 에이전트가 실행할 수 있으므로, 어떤 툴이 노출되는지 `mcpforunity://custom-tools`로 확인하세요.
- **원격 서버 인증은 선택이 아니라 필수**: `--http-remote-hosted`를 켜면 모든 MCP 툴·리소스 호출에 유효한 API 키(`X-API-Key` 헤더)가 필요하고, 누락·무효 시 MCP 오류로 돌아옵니다. WebSocket(`/hub/plugin`)은 핸드셰이크에서 검증해 키가 없으면 종료 코드 **4401**, 무효면 **4403**, 인증 서비스 장애면 **1013**으로 끊습니다.
  - **사용자별 세션 격리**: 각 사용자는 자기 API 키로 연결된 Unity 인스턴스만 보고 조작할 수 있습니다. 다른 사용자의 세션은 보이지 않습니다.
  - **자동 선택 비활성**: 원격 모드에서는 인스턴스 자동 선택이 꺼져 있어 `set_active_instance`로 명시해야 합니다.
  - **CLI REST 엔드포인트 비활성**: 원격 모드에서는 `POST /api/command`·`GET /api/instances`·`GET /api/custom-tools`가 닫히고, `/health`와 `/api/auth/login-url`만 인증 없이 열립니다.
  - **검증 계약**: 인증 서비스는 `POST {"api_key": "..."}`에 `{"valid": true, "user_id": "..."}`를 돌려줘야 하며, 요청 타임아웃 **5초**·재시도 **1회(100ms 백오프)** 후 실패 시 **거부(fail-closed)** 입니다. 서버 자신이 요청한다는 걸 증명하는 **서비스 토큰 헤더** 설정을 “강력히 권장”합니다.
  - API 키는 유니티 에디터의 `EditorPrefs`에 저장됩니다(머신별, 소스 관리 안 됨). 공유 PC라면 키를 지우는 절차를 정해 두세요.

### 네트워크 기본값

`SECURITY.md`의 **“Network Defaults (Safe by Default)”** 는 이렇게 적혀 있습니다.

- **HTTP Local**은 기본적으로 **루프백만**(`127.0.0.1`, `localhost`, `::1`)에 바인딩합니다. LAN 바인딩(`0.0.0.0`, `::`)은 고급 설정의 **Allow LAN Bind (HTTP Local)** 을 명시적으로 켜야 합니다.
- **HTTP Remote**는 기본적으로 **`https://` 필수**입니다. 원격 엔드포인트에 평문 `http://`를 쓰려면 **Allow Insecure Remote HTTP**를 명시적으로 켜야 합니다.
- **원격 호스팅 모드는 API 키 인증 필수**입니다.
- 이 가드를 우회하는 방법을 찾으면 취약점으로 신고 대상입니다.

정리하면 **로컬 모드의 기본 방어선은 루프백 바인딩**이고 API 키 인증은 원격 모드에 붙습니다. 같은 PC의 다른 프로그램·브라우저 확장·악성 스크립트까지 신경 써야 하는 환경이라면 LAN 바인딩 옵션이 꺼져 있는지 확인하고, `127.0.0.1:8080`을 쓰는 다른 앱과의 충돌도 점검하세요. 서버는 기본 **HTTP 8080 포트**를 씁니다.

### 자산 생성 키·비용·외부 전송

- **BYOK와 요금**: 모델(Tripo·Meshy·fal·Rodin), 이미지(fal.ai·OpenRouter), 오디오(fal.ai) 생성은 **각 제공자의 키·요금·이용 약관**을 따릅니다. 프로젝트는 크레딧을 제공하지 않습니다. Rodin은 키가 없으면 제한된 공용 체험판을 쓰는데, **개인 키를 넣으면 과금될 수 있습니다**.
- **외부로 나가는 데이터**: 프롬프트와 **로컬 이미지 파일**(base64로 인라인 전송), Blender 브리지의 장면 정보가 해당 제공자/로컬 Blender로 갑니다. 사내 제품 이미지·기밀 도면을 넘기기 전에 외부 전송 허용 여부를 확인하세요.
- **생성물 검수**: 문서 스스로 “제공자 생성 자산이 아티스트 검수 없이 프로덕션 준비가 됐다고 보장하지 않는다”고 말합니다. 생성 파일은 `Assets/Generated/`에 두고 커밋 전에 검토하세요. 생성물의 라이선스는 제공자 약관의 몫입니다.
- **glTFast 의존성**: GLB/glTF 임포트는 `glTFast`가 필요합니다. FBX는 필요 없습니다.

### 텔레메트리

문서([telemetry.md](https://github.com/CoplayDev/unity-mcp/blob/beta/website/docs/architecture/telemetry.md))에 따르면 **익명 텔레메트리가 기본 포함**돼 있습니다. 수집 항목은 툴 사용 종류, 실행 시간·성공/실패율, Unity 버전·OS·MCP 버전, 첫 사용 이벤트, 연결 성공/실패, 200자로 자른 익명 오류 메시지, 서버 시작 시간·지연 등입니다. 코드·파일 이름·경로·개인 식별자는 수집하지 않는다고 적혀 있고, 전송처는 `https://api-prod.coplay.dev/telemetry/events`, 로컬 저장소는 Windows `%APPDATA%\UnityMCP\`, macOS `~/Library/Application Support/UnityMCP/`, Linux `~/.local/share/UnityMCP/`입니다. **끄는 방법**은 환경 변수 `DISABLE_TELEMETRY=true`(또는 `UNITY_MCP_DISABLE_TELEMETRY=true`, `MCP_DISABLE_TELEMETRY=true`)이거나 MCP 클라이언트 설정의 `env`에 넣는 것입니다. 에디터 설정 UI 토글은 문서에 “Coming Soon”으로 적혀 있습니다.

### 브랜치·버전·알려진 이슈

- **기본 브랜치가 `beta`입니다.** README는 기여할 때 `main`이 아니라 **`beta`에서 브랜치를 따라**고 안내합니다. 설치 URL의 `#main`은 지금 10.4.0이지만, 재현성이 필요하면 **`#v10.4.0`** 태그를 쓰세요. `#beta`는 다음 프리뷰(10.4.1-beta.1)입니다.
- **릴리스 주기**: v10.3.0(2026-10-04) → v10.4.0(2026-12-27)은 두 달 반 간격이지만, 그사이 베타 시리즈와 수십 건의 PR이 쌓였습니다. 누적 릴리스 69개·태그 89개.
- **열린 이슈 52·열린 PR 84**(2026-12-28 11:25 KST): 활발한 만큼 미해결 항목도 많습니다. 눈에 띄는 것만 골라 보면 이렇습니다.
  - **#1527** `[Bug]: ExecuteCode fails to compile on .NET 10 (CSharpCodeProvider)` — .NET 10 환경에서 `execute_code` 컴파일 실패
  - **#1506** PlayMode `run_tests`가 편집기 도메인에 테스트 정적 상태를 남김
  - **#1492** `generate_image`: fal 잡에서 “Model schema expansion failed”
  - **#1491** stdio 브리지: 에디터가 바쁠 때 대기 명령이 30초 이상 멈춤
  - **#1482** 기본 툴 목록이 약 16.7k 프롬프트 토큰
  - **#1454** EditMode `run_tests`가 에디터가 포커스를 잃으면 15초에 자동 실패
  - **#1438** `execute_code` 파괴적 파일 작업 경로 허용 목록 요청
  - **#1411** “Reload scene” 팝업 때문에 에이전트가 자주 막힘
- **호환성**: Unity 2021.3 LTS를 바닥으로 6.x와 CoreCLR 6.8 경로까지 `MCPForUnity/Runtime/Helpers/`의 **호환 shim**(`FindObjectsByType`, `InstanceID`↔`EntityId`, 물리 `simulationMode`, `UnityEngine.Assemblies`)으로 버팁니다. v10.4.0은 “Unity 7” 어셈블리·조명 API 호환 수정(#1449)도 포함합니다.
- **문서 사이트 배지**: 메인 상단에 `STATUS OPERATIONAL · v10.0.0`이 남아 있지만 실제 최신 릴리스는 v10.4.0입니다. 버전은 릴리스 페이지·태그·`package.json`으로 확인하세요.

### 회사·금융권 환경

유니티 프로젝트 코드·씬·에셋·빌드 산출물이 **외부 LLM(Claude·Codex·Gemini 등)** 의 컨텍스트로 들어가고, 에이전트가 **에디터와 파일 시스템을 실제로 수정**합니다. 사내망·금융권이라면 ① 사용할 LLM 클라이언트의 데이터 처리 정책, ② 원격 서버 모드 + API 키 인증 + 사내 인증 서비스, ③ 텔레메트리 차단, ④ `execute_code`·`asset_gen` 비활성화, ⑤ 사내 미러·프로키 환경에서 Python 패키지(`mcpforunityserver`) 반입 검토를 먼저 정하고, 개인 프로젝트나 공개 자료로 PoC를 돌린 뒤 승인 범위를 정하는 순서를 권합니다.

## 오늘의 실무 포인트 (인사이트)

**첫째, "AI가 코드를 쓴다"와 "AI가 에디터를 만진다"는 검증 난이도가 다릅니다.** 텍스트 에이전트는 결과가 파일로 남아 사람이 diff를 보면 끝이지만, unity-mcp는 **실행 중인 에디터의 상태**를 바꿉니다. 그래서 이 프로젝트의 진짜 값은 50개 툴 개수가 아니라 **툴(변경) → 리소스(조회) → 콘솔·테스트(검증)** 로 이어지는 루프입니다. `read_console`·`run_tests`·`validate_script`·`manage_camera(screenshot)`를 루프에 넣지 않고 “만들어 줘”만 시키면, 그럴듯하지만 아무것도 확인되지 않은 결과가 쌓입니다. 에이전트에게 일을 맡길 때 **확인 방법까지 함께 시키는 것**이 이 브리지를 제대로 쓰는 방법입니다.

**둘째, 프롬프트 예산과 권한은 설정으로 다룹니다.** 50개 툴을 전부 노출하면 기본 목록만으로 **약 16.7k 토큰**(열린 이슈 #1482)이 매 호출에 깔립니다. `core` 30개로 시작해 필요한 그룹만 `manage_tools`로 켜는 설계는 **비용과 라우팅 정확도, 안전**을 한 번에 잡는 장치입니다. 반대로 `execute_code`·`asset_gen`·`manage_build`처럼 강한 툴은 **켜는 순간 권한이 커지므로**, 어떤 그룹이 현재 켜져 있는지(`mcpforunity://tool-groups`)를 주기적으로 확인하는 습관이 좋습니다. 멀티 인스턴스 환경에서도 “한 에디터는 한 번에 한 명령”이라는 제약과 **30초 타임아웃 후 재시도 금지 규칙**(이미 실행된 명령은 효과가 남음)을 기억하세요.

**셋째, 스폰서·브랜치·버전을 함께 읽어야 정확한 판단이 됩니다.** 이 저장소는 MIT 오픈소스이지만 **Aura가 후원·유지보수**하고, Aura의 상용 제품과는 별개이며, **Unity Technologies 공식 제품이 아닙니다**. 기본 브랜치가 `beta`이고 릴리스 주기가 두 달 반이라 **`#v10.4.0` 태그 고정**이 필수에 가깝습니다. 열린 이슈 52건 중 `execute_code`·테스트 안정성·툴 목록 토큰처럼 **실사용에서 바로 부딪히는 항목**이 있으니, 도입 전에 본인 프로젝트에서 ① 첫 프롬프트 ② `run_tests` ③ Roslyn 검증 ④ 텔레메트리 차단 ⑤ 버전 고정을 짧게라도 검증해 보는 것이 안전합니다. 그렇게 쓰면 “말로 씬을 만들고, 테스트로 확인하는” 개발 루프가 꽤 현실적인 도구가 됩니다.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요? 라이선스는요?

**무료 오픈소스 MIT**입니다(© 2025 CoplayDev). 계정·구독·유료 플랜은 없습니다. 다만 `asset_gen` 그룹의 AI 자산 생성은 **각 제공자(Tripo·Meshy·fal·OpenRouter·Rodin)의 API 키와 요금**이 따로 들고, 스폰서인 **Aura**의 상용 제품(2주 무료 체험·유료 플랜)은 별개 제품입니다. **Unity Technologies 공식 제품은 아닙니다** — 문서에 “Not affiliated with Unity Technologies.”라고 명시돼 있습니다.

### Q. Unity 공식 제품인가요?

아닙니다. 저장소는 CoplayDev 조직이 운영하고, README는 Aura가 **후원·유지보수**한다고 밝히며, 문서 사이트는 “Not affiliated with Unity Technologies.”라고 적습니다. Unity Asset Store에 등재돼 있지만 공식 지원·SLA를 의미하지는 않습니다.

### Q. 어떤 Unity 버전과 Python이 필요한가요?

**Unity 2021.3 LTS 이상 → 6.x**(문서상 CoreCLR 6.8 경로까지 호환)이고, **Python 3.10+** 와 `uv`가 필요합니다(`requires-python = ">=3.10"`, 3.10~3.14 분류). 패키지의 `"unity": "2021.3"`이 하한선입니다. 설치 마법사가 Python·`uv`를 확인하고 안내합니다.

### Q. 어떤 MCP 클라이언트에서 쓸 수 있나요?

**"any MCP client"** 를 표방하고, 에디터가 감지한 클라이언트를 자동 설정하는 **설정기 25종**이 들어 있습니다. Claude Desktop·Claude Code·Cursor·VS Code(+Insiders)·Windsurf·Cline·Copilot CLI·Codex·Gemini CLI·Qwen Code·OpenCode·Kiro·Kilo Code·Kimi Code·MiniMax Code·Trae·Trae CN·Rider·Cherry Studio·CodeBuddy CLI·Antigravity·Antigravity IDE·OpenClaw·Pi·OpenCode 등입니다. Claude Desktop은 stdio만, Cursor·Antigravity·OpenClaw·Pi는 추가 토글이 필요합니다.

### Q. HTTP와 stdio 중 무엇을 골라야 하나요?

기본은 **HTTP**(`http://localhost:8080/mcp`)로 다중 클라이언트·원격·공유 워크플로에 맞습니다. **Claude Desktop**처럼 HTTP가 없는 클라이언트는 **stdio**(`uvx --from mcpforunityserver mcp-for-unity --transport stdio`)를 씁니다. 인스턴스 라우팅에서 포트 번호 축약은 stdio에서만 됩니다.

### Q. 50개 툴을 다 켜야 하나요?

아닙니다. **`core` 30개만 기본**이고 나머지 9개 그룹은 `manage_tools(action="activate", group="…")`로 세션 단위로 켭니다. 툴 목록이 길어지면 프롬프트 비용이 늘고(기본 목록 약 16.7k 토큰이라는 이슈 #1482) 잘못된 툴 선택이 늘어나므로, 필요한 그룹만 켜는 것이 권장 방식입니다.

### Q. Roslyn 검증은 꼭 설치해야 하나요?

아니요, **선택**입니다. 기본 구조 검증기로 충분한 경우가 많고, LLM이 C#을 많이 쓰게 할 때나 구조 검증을 통과한 컴파일 오류가 반복될 때 켜면 됩니다. `Window → MCP for Unity`에서 **Install Roslyn DLLs**를 누르면 `Microsoft.CodeAnalysis` DLL이 `Assets/Plugins/Roslyn/`에 들어가고 `USE_ROSLYN`이 정의됩니다. 끄려면 그 정의를 제거하면 구조 검증기로 돌아갑니다.

### Q. `execute_code`는 무엇이고 왜 위험한가요?

유니티 에디터 안에서 **임의의 C# 코드를 실행**하는 툴로, `scripting_ext` 그룹(기본 꺼짐)에 있습니다. 강력한 만큼 에디터 프로세스·프로젝트 파일에 대한 권한이 커서, 문서도 “그룹 게이트 고권한 툴”로 분류합니다. 자동 승인 범위를 좁히고 버전 관리·백업을 전제로 쓰세요. 파일 작업에 경로 허용 목록을 두자는 이슈 #1438은 아직 열려 있습니다.

### Q. 멀티 인스턴스와 원격 서버는 어떻게 쓰나요?

에디터 여러 개는 `mcpforunity://instances`에서 `Name@hash`를 읽고 `set_active_instance`(세션 기본) 또는 호출마다 `unity_instance`로 지정합니다. 팀 공유 서버는 `--transport http --http-remote-hosted --api-key-validation-url …`로 띄우고, 에디터는 **HTTP Remote**에 API 키를 넣습니다. 원격 모드에서는 사용자별 세션 격리·자동 인스턴스 선택 비활성·CLI REST 라우트 비활성이 적용됩니다.

### Q. 보안 취약점은 어디에 신고하나요?

**공개 이슈가 아니라 `security@coplay.dev`** 로 보냅니다. 영향받는 버전(UPM 패키지 + Python 서버), OS, Unity 에디터 버전, MCP 클라이언트, 재현 단계나 PoC를 적습니다. 영업일 3일 내 확인, 10일 내 초기 평가가 목표이고, 지원 버전은 최신 `main`과 최신 `beta`뿐입니다.

### Q. 텔레메트리를 끄려면요?

환경 변수 `DISABLE_TELEMETRY=true`(또는 `UNITY_MCP_DISABLE_TELEMETRY=true`, `MCP_DISABLE_TELEMETRY=true`)를 설정하거나, MCP 클라이언트의 서버 설정 `env`에 넣으면 됩니다. 익명 UUID·툴 사용 통계·오류 메시지(200자)를 `api-prod.coplay.dev`로 보내고, 코드·파일 이름·경로·개인 식별자는 수집하지 않는다고 문서에 적혀 있습니다.

### Q. 릴리스는 얼마나 자주 나오나요? 최신 버전은요?

2026-12-28 기준 최신은 **`v10.4.0`**(2026-12-27 10:18 KST), 직전은 `v10.3.0`(2026-10-04), `v10.2.0`(2026-09-02), `v10.1.2`(2026-08-03)입니다. 누적 릴리스 69개·태그 89개이고, `beta` 브랜치는 `10.4.1-beta.1`로 다음 릴리스를 준비 중입니다. 설치할 때는 `#v10.4.0`처럼 태그를 고정하세요.

### Q. 한국어로 요청해도 되나요?

됩니다. MCP 클라이언트(LLM)가 한국어 요청을 해석해 툴을 호출하는 구조라 인터페이스 언어 제약은 없습니다. 다만 저장소 문서는 **영어와 중국어 간체(`docs/i18n/README-zh.md`)만** 제공하고 한국어 문서는 없습니다. 한국어로 “현재 씬에 큐브 3개 만들어 줘”라고 요청하면 됩니다.

### Q. 아쉬운 점이나 한계는 무엇인가요?

에디터 하나가 한 번에 한 명령만 처리하므로 여러 에이전트가 같은 에디터를 동시에 쓰면 느려지고, 도메인 리로드 중에는 거짓 “instance not found”가 나옵니다. 30초 예산을 넘긴 장기 명령은 **적용됐는데 실패로 보고**될 수 있어 재시도 판단이 필요합니다. 열린 이슈가 52건(테스트 안정성, `execute_code` .NET 10, 기본 툴 목록 토큰 등)이고 PR도 84건 열려 있어, 빠른 릴리스 이면에 미정리 항목이 적지 않습니다. 문서 사이트 메인 배지는 v10.0.0에 머물러 있고, Unity 공식 제품이 아니며, 원격 서버 인증은 외부 인증 서비스를 직접 준비해야 합니다. `asset_gen`은 제공자 키·요금·이용 약관을 따로 관리해야 합니다.

## 원문 및 관련 링크

- GitHub 저장소: [https://github.com/CoplayDev/unity-mcp](https://github.com/CoplayDev/unity-mcp)
- 공식 문서: [https://coplaydev.github.io/unity-mcp/](https://coplaydev.github.io/unity-mcp/) · [툴 레퍼런스](https://coplaydev.github.io/unity-mcp/reference/tools) · [리소스 레퍼런스](https://coplaydev.github.io/unity-mcp/reference/resources)
- 시작하기: [설치](https://coplaydev.github.io/unity-mcp/getting-started/install) · [첫 프롬프트](https://coplaydev.github.io/unity-mcp/getting-started/first-prompt) · [클라이언트 선택](https://coplaydev.github.io/unity-mcp/getting-started/clients)
- 가이드: [Tool Groups](https://coplaydev.github.io/unity-mcp/guides/tool-groups) · [Roslyn 검증](https://coplaydev.github.io/unity-mcp/guides/roslyn) · [멀티 인스턴스 라우팅](https://coplaydev.github.io/unity-mcp/guides/multi-instance) · [원격 서버 API 키 인증](https://coplaydev.github.io/unity-mcp/guides/remote-server-auth) · [v10 마이그레이션](https://coplaydev.github.io/unity-mcp/migrations/v10) · [CLI 가이드](https://coplaydev.github.io/unity-mcp/guides/cli) · [커스텀 툴](https://coplaydev.github.io/unity-mcp/guides/custom-tools) · [릴리스 노트](https://coplaydev.github.io/unity-mcp/releases)
- 저장소 문서: [`README.md`](https://github.com/CoplayDev/unity-mcp/blob/beta/README.md) · [`SECURITY.md`](https://github.com/CoplayDev/unity-mcp/blob/beta/SECURITY.md) · [`CONTRIBUTING.md`](https://github.com/CoplayDev/unity-mcp/blob/beta/CONTRIBUTING.md) · [`LICENSE`(MIT)](https://github.com/CoplayDev/unity-mcp/blob/beta/LICENSE) · [`MCPForUnity/package.json`](https://github.com/CoplayDev/unity-mcp/blob/main/MCPForUnity/package.json) · [`Server/pyproject.toml`](https://github.com/CoplayDev/unity-mcp/blob/main/Server/pyproject.toml) · [`manifest.json`](https://github.com/CoplayDev/unity-mcp/blob/beta/manifest.json) · [`unity-mcp-skill/SKILL.md`](https://github.com/CoplayDev/unity-mcp/blob/beta/unity-mcp-skill/SKILL.md) · [텔레메트리 문서](https://github.com/CoplayDev/unity-mcp/blob/beta/website/docs/architecture/telemetry.md) · [Unity 호환 shim](https://github.com/CoplayDev/unity-mcp/blob/beta/website/docs/architecture/unity-compat.md) · [`docker-compose.yml`](https://github.com/CoplayDev/unity-mcp/blob/beta/docker-compose.yml) · [`tool_registry.py`](https://github.com/CoplayDev/unity-mcp/blob/beta/Server/src/services/registry/tool_registry.py)
- 설치·배포: [Unity Asset Store — MCP for Unity](https://assetstore.unity.com/packages/tools/generative-ai/mcp-for-unity-ai-driven-development-329908) · [OpenUPM — com.coplaydev.unity-mcp](https://openupm.com/packages/com.coplaydev.unity-mcp/) · [PyPI — mcpforunityserver](https://pypi.org/project/mcpforunityserver/) · [Discord](https://discord.gg/y4p8KfzrN4)
- 스폰서·인용: [Aura(공식 홈페이지)](https://www.tryaura.dev/) · [Autopilot — 오픈소스 게임 테스터](https://github.com/ramenvr/autopilot) · [논문 “MCP-Unity: Protocol-Driven Framework for Interactive 3D Authoring”(Wu & Barnett, SA Technical Communications ’25, ACM)](https://doi.org/10.1145/3757376.3771417)
- 이슈·PR: [#1482 기본 툴 목록 약 16.7k 토큰](https://github.com/CoplayDev/unity-mcp/issues/1482) · [#1454 EditMode run_tests 15초 자동 실패](https://github.com/CoplayDev/unity-mcp/issues/1454) · [#1527 .NET 10에서 execute_code 컴파일 실패](https://github.com/CoplayDev/unity-mcp/issues/1527) · [#1491 stdio 브리지 30초 지연](https://github.com/CoplayDev/unity-mcp/issues/1491) · [#1438 execute_code 경로 허용 목록 요청](https://github.com/CoplayDev/unity-mcp/issues/1438) · [#1411 Reload scene 팝업 차단](https://github.com/CoplayDev/unity-mcp/issues/1411) · [v10.4.0 릴리스 노트](https://github.com/CoplayDev/unity-mcp/releases/tag/v10.4.0)
- 관련 글: [Agent Sprite Forge — 2D 게임 아트 에이전트 스킬](/agent-sprite-forge-2d-game-art-skills/) · [johunsang/game-agent-skills — 게임 개발 스킬 24종 + 도구 46종](/game-agent-skills-24-skills-46-tools/) · [VoltAgent/claude-code-skills — 에이전트 스킬 디렉터리](/claude-code-skills-directory/) · [impeccable — AI 슬롭 UI를 잡는 디자인 어휘](/impeccable-design-vocabulary-coding-agent/) · [mattpocock/skills — 실제 엔지니어링을 위한 스킬 27종](/mattpocock-skills-for-real-engineers/) · [HyperFrames — HTML을 MP4로 만드는 AI 영상 편집기](/heygen-hyperframes-ai-video-editor/) · [demolab — Gemini 팀의 데모·프론트엔드·리서치 스킬 4종](/google-gemini-demolab-agent-skills/) · [오픈소스 추천 카테고리](/category/github-picks/)

> 기준: 저장소 메타데이터(별 17,075 · 포크 1,742 · 구독자 81 · `open_issues_count` 136 = 열린 이슈 52 + 열린 PR 84 · 기여자 108명(익명 9명 포함) · 생성 2025-03-18 20:01 KST · 최근 푸시 2026-12-27 10:23 KST · 기본 브랜치 `beta` · `main` 최신 커밋 `a2918e7` · `beta` 최신 커밋 `0572c1f` · 최신 릴리스 `v10.4.0`(2026-12-27 10:18 KST) · 릴리스 69개 · 태그 89개 · 저장소 크기 46,527 KB · GitHub 언어 C# 6,102,547 B + Python 2,468,802 B · 라이선스 MIT · `main` 패키지 버전 10.4.0 · `beta` 패키지 버전 10.4.1-beta.1)는 2026-12-28 11:25 KST GitHub API 조회 값이며, 기능·구성·요구 사양·주의사항 설명은 같은 날 저장소의 `README.md` · `SECURITY.md` · `LICENSE` · `manifest.json` · `MCPForUnity/package.json` · `Server/pyproject.toml` · `docker-compose.yml` · `unity-mcp-skill/SKILL.md` · `Server/src/services/registry/tool_registry.py` · `Server/src/services/tools/manage_tools.py`와 공식 문서 사이트의 Getting Started · Tool Groups · Roslyn · Multi-Instance · Remote Server Auth · v10 Migration · Telemetry · Unity Compat · CLI · referenced tools/resources 페이지, 그리고 열린 이슈·PR 목록을 직접 확인해 정리했습니다. OpenGraph 카드 수치(Contributors 111 · Issues 52 · Discussions 44 · Stars 17k · Forks 2k)는 스냅샷이라 API 실측과 차이가 있습니다. 이 글 작성 과정에서 Unity 패키지 설치·MCP 서버 실행·`execute_code` 실행을 직접 검증하지는 않았습니다(저장소 문서·코드·공개 문서 확인 기준). 별·이슈·커밋은 발행 직후에도 변할 수 있으므로 설치 전 원문 저장소와 릴리스·이슈 목록을 다시 확인하세요.
