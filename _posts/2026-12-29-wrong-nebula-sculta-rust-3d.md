---
layout: post
title: "[오픈소스 추천] wrong-nebula/sculta — AI 에이전트가 몇 줄 스크립트로 수밀 3D 모델·B-rep STEP을 뽑는 순수 Rust 헤드리스 3D 모델링 엔진 (★ 41,342 · MIT · v0.6.0)"
description: "AI 에이전트가 짧은 스크립트로 수밀 3D 모델과 B-rep STEP, 미리보기 PNG를 만드는 순수 Rust 헤드리스 3D 모델링 엔진 Sculta. MCP 4툴·CLI·WASM 구성, 설치·실행, v0.6.0 MIT 전환과 보안 주의점을 정리합니다."
date: 2026-12-29 13:52:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "Sculta", "Rust", "3DCAD", "MCP", "AI에이전트"]
image:
  path: /images/sculta-og.png
  alt: "wrong-nebula/sculta GitHub OpenGraph 카드 — A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and... — Contributors 50 · Used by 6 · Stars 41k · Forks 3k"
permalink: /sculta-rust-headless-3d-modeling-engine/
---

AI 코딩 에이전트는 코드는 잘 씁니다. 그런데 “3D 모델 하나 만들어 줘”가 붙는 순간 Blender의 Python API(`bpy`)를 붙잡아야 하고, 설치본은 1GB 가까이 되며, 스크립트는 버텍스 번호를 외워야 하고, 불리언 연산 하나가 깨진 메시를 조용히 내놓습니다. [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)는 이 문제를 정면으로 겨냥한 **순수 Rust 헤드리스 3D 모델링 엔진**입니다. 몇 줄짜리 텍스트 스크립트를 넣으면 검증된(watertight) 3D 모델과 미리보기 이미지, CAD 파일이 나옵니다. Blender도 GPU도 필요 없습니다.

저장소 한 줄 소개는 **“A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server”** — AI 에이전트를 위한 순수 Rust 3D 모델링 엔진이자 헤드리스 Blender의 독립 대안이라는 뜻입니다. 저장소는 2026년 12월 2일에 **Forma**라는 이름으로 열렸고(12월 7일 상표 충돌로 **Sculta**로 개명), 이 글을 쓰는 **2026-12-29 13:53 KST** 기준 별 **41,342**개 · 포크 **3,164**개, **MIT** 라이선스, 주 언어는 **Rust**입니다. 최신 릴리스는 2026년 12월 29일 02:24 KST에 공개된 **`v0.6.0`**입니다.

> **이미지 안내**: 맨 위 대표 이미지는 저장소의 GitHub OpenGraph 카드(`1200×600`)를 Chirpy 대표 박스 비율(40:21)에 맞춰 위아래에 흰 여백 15px씩을 넣어 `1200×630`으로 만든 것입니다. 카드에는 `wrong-nebula/sculta`, 저장소 설명 첫 줄(“A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and…”), 저장소 아바타, 그리고 `50 Contributors · 6 Used by · 41k Stars · 3k Forks`가 찍혀 있습니다. 이 카드의 숫자·문구는 스냅샷이라 아래 표의 API 실측(★ 41,342 · 포크 3,164 · 열린 이슈 86 · 기여자 이름 있는 계정 46개)과 조금 다르며, 그중 **1.2 MB**는 초기 Forma 시절에 붙은 설명이라 지금 바이너리(약 7.6 MB)와 맞지 않습니다. 이 차이는 아래 ‘숫자 이야기’에서 풀어 두었습니다.

## 3줄 핵심 요약

- **AI 에이전트를 위해 만든 헤드리스 3D 모델링 엔진**: `Sculta-Pipe`라는 짧은 파이프라인 언어로 `box` → `cut(cyl(...))` → `bevel(vertical, ...)`처럼 파이프 연산자로 이어 쓰면, 평가 → 수밀성(`WT=ok NM=0`) 검사 → 실패 시 자동 롤백 → 약 100토큰짜리 텍스트 관측값 반환까지 한 번에 합니다. 결과는 `.glb`·`.step`(해석적 B-rep)·`.3mf`·`.stl`·`.obj`·`.svg`·`.png` 등으로 내보냅니다. ★ **41,342** · 포크 **3,164** · 열린 이슈 **86**(Pull requests는 꺼져 열린 PR 0) · **MIT**(v0.6.0부터) · 최신 **`v0.6.0`**(2026-12-29 02:24 KST) · Rust 81.9%.
- **Node.js 18+면 설치가 필요 없습니다**: `npx -y sculta-3d eval --out flange.glb --render flange.png` 한 줄이면 README의 5구멍 플랜지가 나옵니다. macOS·Linux는 설치 스크립트(curl → sh), Windows는 PowerShell 설치 스크립트(irm → iex), 소스 빌드는 Rust 1.82+의 `cargo build --release`. MCP 클라이언트에는 `npx -y -p sculta-3d sculta-mcp --root <project-dir>`를 넣으면 툴 4개(`eval`·`inspect`·`tx`·`export`)가 붙습니다. 이 글에서 v0.6.0 리눅스 바이너리(SHA-256 검증)로 README 예제를 직접 돌려 **3.01 ms**, `V=328 F=672 WT=ok NM=0 B=0 g=5 vol=2.576`을 확인했습니다.
- **강점만큼 라이선스·배포 이력을 봐야 합니다**: v0.4.2(12-03)에 GPL-3.0-or-later로 바뀌었다가 **v0.6.0(12-29 02:24 KST)에서 MIT로 돌아왔습니다**. v0.5.1 이하 릴리스와 npm 0.5.1 이하는 GPL 그대로이니 상업적으로 쓰려면 **v0.6.0 이상을 고정**해야 합니다. 공식이 아닌 `sculta.cc`에서 악성 동작(코인 마이닝 의심) 신고가 올라와 있고(#821), MCP는 `--root`로 파일 접근을 가두지 않으면 제한이 없습니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) — **2026-12-03 03:09 KST** 생성(처음 이름 `wrong-nebula/forma`, 12-07 `sculta`로 개명, 옛 주소는 리다이렉트) · 기본 브랜치 `main` · 저장소 크기 **41,205 KB**(약 40.2 MB) · 파일 **572개**(재귀 트리 기준) · GitHub 주제 8개(`3d`, `3mf`, `ai-agents`, `cad`, `gltf`, `mcp`, `rust`, `step`) · 공식 사이트 [wrong.systems/sculta](https://www.wrong.systems/sculta/) · Pull requests 꺼짐(이슈만 받음) · Discussions 없음 |
| 별 · 포크 · 이슈 | ★ **41,342** · 포크 **3,164** · 구독자 **120** · `open_issues_count` **275**(API 필드지만 PR이 꺼져 있어 실제 구성과 달라짐 — 아래 ‘숫자 이야기’) · **열린 이슈 86** · 이슈 누적 377개(열린 86 + 닫힌 291) · 열린 PR 0(Pull requests 비활성) · 기여자 REST API: 이름 있는 계정 **46개**, 익명 이메일 항목 포함 **47개** — 2026-12-29 13:53 KST GitHub API 조회 기준 |
| 릴리스 · 커밋 | 최신 **`v0.6.0`**(2026-12-29 02:24 KST) · `v0.5.1`(12-25 17:10 KST) · `v0.5.0`(12-24 13:35 KST) · `v0.4.8`(12-24 09:41 KST) · `v0.4.7`(12-14 17:53 KST) · `v0.4.1`(12-03 08:48 KST) · 릴리스 11개·태그 11개 · `main` 누적 커밋 **765개** · 최신 커밋 `7d8270e`(2026-12-29 13:05 KST, `fix(fem): stop unsound passes and report real surface stress`) · **`main`은 `v0.6.0` 태그보다 5커밋 앞** |
| 언어 · 라이선스 | **Rust 7,563,655 B(81.9%)** · Python 1,277,876 B(13.8%) · TypeScript 186,661 B(2.0%) · JavaScript 177,680 B(1.9%) · Jupyter Notebook 23,447 B(0.3%) · Shell 3,035 B · PowerShell 2,218 B · Nix 2,171 B · Dockerfile 621 B · C 589 B · **MIT**(v0.6.0부터; v0.4.1은 출시 시 MIT, v0.4.2~v0.5.1은 GPL-3.0-or-later) |
| 요구 사양 | **Node.js 18+**(npm/WASM) 또는 네이티브 바이너리 · 소스 빌드는 **Rust 1.82 이상** · GPU 없음 · 리눅스 x86_64 musl `sculta` **7,596,040 B**(약 7.6 MB), `sculta-mcp` 7,338,024 B, 릴리스 아카이브 6.94 MB · npm `sculta-3d@0.6.0` unpacked 3.44 MB(파일 36개) · npm 지난주 다운로드 **91,901회**(12/21~12/27) |
| 구성 | 코어 4크레이트 `sculta-core`(폴리메시 커널·CSG·소프트웨어 렌더러·I/O) · `sculta-lang`(Sculta-Pipe/DSL·GBNF 문서법) · `sculta-cli` · `sculta-mcp`(툴 4개) + 선택 크레이트 `sculta-wasm`(npm `sculta-3d`) · `sculta-server`(HTTP) · 확장/애드온 `sculta-print`(3D 프린팅 Tier 1) · `sculta-cad`(STEP·스케치 제약) · `sculta-sheet` · `sculta-fem` |
| 출력 포맷 | 웹·게임·AR: `.glb`·`.gltf`·`.usda`·`.usdz`·`.x3d`·`.wrl` · 3D 프린팅·메시: `.3mf`·`.stl`·`.obj`·`.ply`·`.off`·`.amf` · CAD·2D: `.step`·`.dxf`·`.svg` · 에디터·복셀: `.dae`·`.vox`·`.fbx`·`.blend` · 렌더·도면: `.png`·`.svg`(3면 도면)·`.pdf` 도면 |
| 만든 곳 | GitHub 계정 **wrong-nebula**(표시 이름 `Nebula`, 사이트 [wrong.systems](https://www.wrong.systems/), X `@WrongNebula`) — 실명 미공개 · 계정 2026-02-25 생성, 공개 저장소 64개 · 커밋 상위: `wrong-nebula` 525 · `tupizz` 69 · `ShuaixinHuang` 29 · `onlinegill` 15 · `claude` 14 · `cykaan` 12 |

> **숫자 이야기**: 공식 OpenGraph 카드에는 **Contributors 50 · Used by 6 · Stars 41k · Forks 3k**가 찍혀 있습니다. 2026-12-29 13:53 KST API 실측과 맞는 값은 **Stars 41k**(41,342) · **Forks 3k**(3,164) · **Used by 6**(의존 저장소 페이지에 6개 저장소가 실제로 나옴)입니다. **Contributors 50**만 다릅니다. REST 기여자 API로는 이름 있는 계정이 **46개**, 익명 이메일 항목까지 넣으면 **47개**라서, 카드의 50은 카드가 만들어질 당시의 집계로 보입니다. **`open_issues_count` 275**는 GitHub이 이슈와 PR을 합쳐 세는 값인데, 이 저장소는 PR이 꺼져 있어(`/pulls` API가 404, PR 검색 0건) 지금은 **열린 이슈 86건**이 전부입니다(누적 이슈 377 = 열린 86 + 닫힌 291). 그래서 이 글은 열린 이슈를 **86**으로 적습니다. 숫자는 모두 조회 시점의 스냅샷입니다.

## 프로젝트 소개: Forma에서 Sculta로, ‘에이전트가 고칠 수 있는’ 3D 엔진

### 이름과 라이선스 — 27일 동안 바뀐 이름과 GPL 왕복

- 저장소는 2026-12-02 18:09 UTC(12-03 03:09 KST)에 `wrong-nebula/forma`로 열렸고, 12월 7일 **Autodesk Forma와의 상표 겹침**을 피하려고 `wrong-nebula/sculta`로 이름을 바꿨습니다(PR #328 — PR 기능이 꺼져 있어 이 PR 페이지는 지금 404입니다. 옛 주소는 리다이렉트). npm 패키지도 v0.4.7(12-14)에서 `forma-3d`에서 **`sculta-3d`**로 옮겼습니다.
- 라이선스는 더 궂은 길을 걸었습니다. 출시 때 MIT였다가 **v0.4.2(12-03 09:57 KST)**에 Blender와 같은 **GPL-3.0-or-later**로 바꿨고, 12월 8일 기여자 동의를 받는 이슈 **#362**(MIT OR Apache-2.0 재허여)를 연 뒤 **v0.6.0(2026-12-29 02:24 KST)**에서 **MIT**로 돌아왔습니다. 릴리스 노트는 “동의하지 않은 기여자의 코드와 테스트는 이번 릴리스를 위해 다시 작성했다”고 적고, **v0.5.1 이하 릴리스는 게시 당시 라이선스(GPL-3.0-or-later) 그대로**라고 못 박습니다. npm 레지스트리에서도 0.5.1까지는 `GPL-3.0-or-later`, 0.6.0만 `MIT`입니다. #362 이슈 자체는 12-29 13:53 KST 기준 아직 열려 있습니다.
- 만든 계정은 **wrong-nebula**(표시 이름 Nebula)입니다. 프로필에는 법적 실명이 없고, 사이트 [wrong.systems](https://www.wrong.systems/)와 X `@WrongNebula`로 연결됩니다. 계정은 2026-02-25에 만들어졌고 공개 저장소 64개를 가집니다. 저장소의 다른 도구로는 [Clipen](https://github.com/wrong-nebula/clipen)(2D 벡터 CAD), [Hullyeah](https://github.com/wrong-nebula/hullyeah)(리토폴로지·베이킹), [BoneDry](https://github.com/wrong-nebula/bonedry)(리깅·애니메이션), [Jolteon](https://github.com/wrong-nebula/jolteon)(렌더링), [Planner](https://github.com/wrong-nebula/planner)가 있습니다.
- 이름과 달리 **Blender를 다시 쓴 프로젝트는 아닙니다**. 초기 Hacker News 제목이 “헤드리스 Blender의 순수 Rust 재작성”이었다가, README는 지금 **“an independent alternative to headless Blender”**로 적고 Blender Foundation과 무관하다고 밝힙니다. `.blend`는 로컬에 설치한 Blender를 거쳐 읽고 쓰며, `.fbx` 쓰기도 Blender가 필요합니다. GUI·리깅·스컬프팅·텍스처 페인팅·최종 패스 트레이싱 렌더링은 범위 밖이고 동반 앱으로 나눕니다.

### 왜 만들었나 — `bpy`가 에이전트 앞에서 무너지는 네 가지

README와 [Why Sculta exists](https://github.com/wrong-nebula/sculta/blob/main/docs/explanation/why-sculta.md)는 데스크톱 3D 도구를 에이전트가 다룰 때 반복되는 실패를 네 가지로 정리합니다.

1. **취약한 정수 인덱스**: `faces[14]` 같은 번호로 버텍스·엣지를 고르면, 앞선 불리언이나 서브디비전 한 번에 번호가 전부 바뀌어 작은 수정이 조용히 형상을 망칩니다.
2. **장황한 명령형 코드**: 파이썬으로 브래킷 하나를 만드는 데 오브젝트 모드 전환·모디파이어·bmesh 갱신이 수십 줄 듭니다. 토큰이 늘면 비용·지연·오류 기회도 늘어납니다.
3. **조용한 비매니폴드 실패**: 불리언이 열린 경계, 뒤집힌 와인딩, 면적 0인 면을 만들고도 예외를 던지지 않아 슬라이서나 게임 엔진이 나중에 발견합니다.
4. **무거운 설치 크기**: 1GB 가까운 데스크톱 런타임은 CI 러너·엣지 워커·에어갭 샌드박스에 넣기 어렵습니다.

그래서 Sculta는 커널 수준에서 네 가지를 다르게 잡았습니다.

- **의미 선택자(semantic selector)**: 프리미티브와 연산이 면 태그(`top`, `bottom`, `front`, `back`, `left`, `right`, `hole`, `bevel`, `side`)를 유지하고, `vertical`·`horizontal`·`top_rim`·`bottom_rim`·`outer_rim`·`sharp`·`sharp:<deg>`·`seam`·`between(a, b)`·`on(face)`·`boundary` 같은 이름으로 엣지를 고릅니다. 불리언 다섯 번을 거친 뒤에도 “모든 수직 모서리”에 베벨을 걸 수 있습니다.
- **수밀성을 기본 불변식으로**: `f64` 폴리메시에 단일 패스 위상 검사(`MeshInvariants`)를 돌려 열린 경계 0, 비매니폴드 엣지 0, 일관된 와인딩, 유한 좌표, 0이 아닌 부피를 확인하고, 어기면 그 편집을 거부합니다.
- **카피온라이트 트랜잭션**: 이름 붙은 파트를 `Arc<PolyMesh>`로 들고 있어 스냅샷이 O(1)이고, 오류나 strict 실패가 나면 형상·스칼라 변수·단위·히스토리를 이전 상태로 되돌립니다.
- **짧은 텍스트 관측값**: 이미지를 매 단계 디코딩하는 대신 정점·면 수, `WT`·`NM`·`B`, 종수(genus), 부피, 바운딩 박스, 태그 분포, 이전 상태와의 차이를 약 100토큰으로 돌려줍니다. 시각 확인이 필요할 때만 PNG·SVG를 뽑습니다.

### 구조 — 6개 크레이트, 4개 런타임 표면

[Architecture](https://github.com/wrong-nebula/sculta/blob/main/docs/explanation/architecture.md)에 따르면 저장소는 순수 Rust 코어 하나와 얇은 표면 네 개로 나뉩니다. 파싱·실행·불변식 검사·렌더·내보내기를 모두 같은 크레이트에 위임하기 때문에, 어디서 돌리든 같은 스크립트가 같은 형상을 냅니다.

| 크레이트 / 표면 | 기본 포함 | 하는 일 |
| :--- | :--- | :--- |
| `sculta-core` | 코어 | `f64` PolyMesh 커널, BVH 지역화 CSG 불리언(코플래너·슬리버 처리, 동요 재시도), 비대면·베벨·쉘·디폼·곡선·UV·리메시, `Scene` 트랜잭션 관리자, `MeshInvariants`, 순수 Rust PNG 래스터라이저와 SVG 정투상 도면기, 단위계, 입출력기 |
| `sculta-lang` | 코어 | `Sculta-Pipe` 파이프라인 방언, 줄 단위 `Sculta-DSL`(compact), 내장 GBNF 문서법(`grammar/sculta_pipe.gbnf`), 컴파일된 언어 명세와 주제별 `spec_topic` |
| `sculta-cli` (`sculta`) | 코어 | 네이티브 바이너리. 터미널 플래그·종료 코드를 `sculta-lang`·`sculta-core`에 연결 |
| `sculta-mcp` (`sculta-mcp`) | 코어 | stdio JSON-RPC 2.0 MCP 서버. 툴 **4개**(`eval`, `inspect`, `tx`, `export`)만 노출, 스키마는 4,200 B 미만 예산(문서 기준 3,842 B, 약 1,265 `o200k` 토큰) |
| `sculta-wasm` → npm `sculta-3d` | 선택 | `wasm32-unknown-unknown` 빌드(2.96 MB, `wasm-opt -Oz`). `lib/index.mjs`(Node·Bun·Deno), `lib/edge.mjs`(브라우저·엣지), `lib/workerd.mjs`(Cloudflare Workers) 진입점, **의존성 0** |
| `sculta-server` | 선택 | 의존 없는 멀티스레드 HTTP/1.1 워커 마이크로서비스. 요청마다 `allow_fs_import = false`, 명령문 1,024개, 16 MiB 본문 한도, 15초 소켓 타임아웃 |
| `sculta-print` | 애드온 | 3D 프린팅 Tier 1: 프린터 프로필 18종, 재료 9종, 히트셋 인서트 6종, 순수 Rust DFM 검사 9종, 4뷰 DFM 히트맵 PNG, 자동 방향 정렬, 3MF·STEP(mm) 내보내기, 선택적 MCP 서버, E2E 테스트 222개 |
| `sculta-cad` · `sculta-sheet` · `sculta-fem` | 애드온 | STEP 입력·스케치 제약·운동학 조인트, 판금 굽힘·언폴드, 8절점 육면체 선형 FEM 응력 검사. 모두 `default-members`에서 빠져 코어에는 0바이트 추가 |

스크립트 하나의 수명 주기는 `파싱 → Scene 스냅샷(O(1) Arc CoW) → PolyMesh 연산·BVH CSG → MeshInvariants 게이트(WT=ok, NM=0) → 실패 시 자동 롤백 / 성공 시 ~100토큰 공간 요약`입니다. 불리언 결과가 도구를 밀어야만 나오면 strict 모드가 `SCULTA_BOOLEAN_APPROXIMATE`로 거부하고 아무것도 쓰지 않은 채 종료 코드 3을 냅니다(종료 코드: 0 성공, 1 스크립트·I/O 오류, 2 인자 오류, 3 strict 불변식 실패).

### 엔진이 할 수 있는 것 — 수치로 본 범위

- **프리미티브**: `box`, `cyl`, `cone`, `sphere`, `icosphere`, `torus`, `revolve`, `arc_tube`, `tube`, `extrude2d`(구멍 포함), `pipe`, `gear`(인벌류트 스퍼 기어), `loft`, `facets`, `thread`, `sweep`, `text3d`(TrueType `.ttf` 글꼴 포함). v0.4.8에서 헬리컬·내접 링·베벨·웜 기어 패밀리가 추가됐습니다.
- **연산**: `add`·`cut`·`intersect`, C¹ 스무드 불리언 `smooth_add`/`smooth_cut`/`smooth_intersect`, 2D 스케치(`rect2d`, `circle2d`, `ellipse2d`, `slot2d`, `regpoly2d`, `fillet2d`, `chamfer2d`, `offset2d`, `union2d`, `cut2d`, `intersect2d`), 패턴(`mirror`, `array`, `radial`, `inst`), 위상 수정(`shell`, `subsurf`, `bevel`, `extrude`, `inset`, `grid_on`, `repair`), 변형(`move`, `rot`, `scale`, `align`, `on`, `deform`, `solidify`), 재질(`mat`, `color`), 선택 표면 매핑 `map_surface(...)`.
- **주제별 명세를 따로 부릅니다**: `sculta spec --topic deform`, `curves`, `uv`, `remesh`, `scene`, `stdlib`(물리적으로 검증된 `cbore_hole`, `heatset_boss`, `snap_hook`, `gusset`, `pip_hinge_leaf`, `living_hinge_cuts`, `d_shaft`, `oring_groove` 매크로 8종). 기본 스키마에 토큰을 쓰지 않고 `inspect({ topic })`로 필요할 때만 불러옵니다.
- **제약 검증**: `assert` 계약(`grounded`, `connected`, `swing_clear`, `slide_clear`), `clearance()`, `section()`, `section_loops()`로 조립체 접촉·간극을 검사합니다.
- **한도**: 평가당 명령문 4,096개(서버 1,024), 파트/프로토타입당 면 200,000개, 가져오기 파일 32 MB·인스턴스 4,096개·노드 방문 16,384회, `range()`·`at=[...]`·불리언 배치 512개, 내포 연산 8,192단계, 매크로 호출 2,048회(깊이 16), 파서 128단계.

### 벤치마크 — 프로젝트가 말하는 숫자와 전제

[BENCHMARKS.md](https://github.com/wrong-nebula/sculta/blob/main/docs/BENCHMARKS.md)는 **v0.5.0까지의 여러 버전**에서 측정했고 **v0.6.0에서 다시 돌리지는 않았다**고 밝힙니다. 숫자는 프로젝트 자체 측정치입니다.

| 지표 | 헤드리스 Blender 5.3(`bpy`) | Sculta | 차이 |
| :--- | ---: | ---: | ---: |
| 콜드 스타트 평가 + GLB 내보내기 | 1,306.8 ms | 15.3 ms(8모델 스위트, 배치 플랜지 3.9 ms) | 약 77~89배 빠름 |
| 완성 토큰(12모델 평균) | 294,661 | 84,551 | 3.49배 적음(최대 15.5배) |
| 통과율(12모델·9개 랩) | 79.1% | 95.5% | +16.4 pp |
| 바이너리·설치 크기 | 953 MB | 네이티브 약 5.7~7.2 MB(v0.5.0 측정, v0.6.0 실제 7.6 MB), WASM 2.96 MB | 약 130~320배 작음 |
| 최대 상주 메모리 | 223 MB | 약 6~14 MB | 약 16~36배 적음 |
| MCP 툴 스키마 | — | 툴 4개 / 3,842 B(약 1,265 `o200k` 토큰) | 한 번 호출에 eval+out[] 융합 |

- 12개 모델·9개 랩·67쌍 시험이며, 독립 검증은 `trimesh`+`scipy`로 챔퍼 거리·하우스도르프-99·일반화 와인딩 수 부피 IoU·수밀성·16층 슬라이스 가능성을 쟀다고 적습니다. **가장 어려운 모델에서 약한 모델의 성적은 0에 가깝기도 합니다**(예: 한 모델은 bpy 1/6 → Sculta 3/6).
- 또 다른 12과제·4모델군 144회 시험에서는 Pass@1 81.2% 대 68.8%, Pass@3 97.9% 대 85.4%, 중앙 코드 토큰 115 대 644를 보고합니다. 100개 장면 스트레스 매트릭스는 100/100 통과, 원시→WASM→`trimesh` 교차 일치를 주장합니다.
- 이 수치는 *초기 버전*과 *특정 과제 세트*의 결과입니다. 내 업무에 맞는지는 직접 첫 부품 하나로 재 보는 것이 가장 빠릅니다.

### v0.5~v0.6에서 달라진 것

- **v0.5.0(12-24 13:35 KST) — 성능 46개 패스**: 스크립트 평가기·BVH4 불리언·메시 불변식·소프트웨어 렌더러를 다시 쓴 릴리스입니다. Apple Silicon 측정으로 `pipe_macro_128` 1.806 → 0.286 ms(6.3배), `prim_spheres_32` 5.229 → 1.747 ms(3.0배), 16파트 증분 PNG 프리뷰 40~65% 시간 절감을 보고합니다. 출력은 바이트 단위로 같다고 합니다.
- **v0.5.1(12-25 17:10 KST) — 스튜디오 PBR 프리뷰**: 쿡-토런스 GGX 스페큘러, 러프니스 블러 소프트박스 반사, ACES 톤매핑, 바닥 접촉 그림자를 소프트웨어 렌더러에 넣었습니다. `map_surface()`(곡면에 무늬·노블·환기구 투영), `extrude2d(plane="xz")`, 코너별 `fillet2d`, `--profile visual` 린트, `patterns` 명세 주제가 추가됐습니다.
- **v0.6.0(12-29 02:24 KST) — MIT 전환과 결정성**: `hull()`·`imprint()`가 실행할 때마다 다른 파일을 쓰던 문제, 얇은 경사판 결합이 어떤 실행은 성공하고 어떤 실행은 `SCULTA_BOOLEAN_APPROXIMATE`로 실패하던 문제를 고쳐 **같은 스크립트가 항상 같은 파일**을 내게 했습니다. 아주 얇은 삼각형이 GLB에서 빠지던 버그도 고쳐(세 번 베벨한 기어의 열린 엣지 1,024 → 0) 테스트 모델 394개의 파일이 전체 0.6% 커졌습니다.
- **업그레이드 시 주의(v0.6.0 노트)**: 자동 UV 레이아웃이 v0.5.1과 달라 텍스처를 구웠다면 다시 구워야 하고, `hull`·`imprint`를 쓰는 스크립트의 출력 파일 맵·체크섬도 달라집니다. 오류·경고 문구가 바뀌었으니 문구가 아닌 코드(`SCULTA_BOOLEAN_APPROXIMATE`)로 맞추라고 안내합니다.

## 어디에 쓰면 좋을까? (주요 활용처)

### 1. AI 코딩 에이전트가 기계 부품·브래킷·인클로저를 만들 때

이 프로젝트의 중심 사용처입니다. 예를 들어 README의 5구멍 플랜지는 이렇습니다.

```text
flange = box(4, 2, 0.4)
  | mat("steel", color=(0.55, 0.68, 0.85), metallic=0.9)
  | cut(cyl(0.5, 1))
  | cut(cyl(0.25, 1), at=[(-1.4,-0.5,0), (-1.4,0.5,0), (1.4,-0.5,0), (1.4,0.5,0)])
```

에이전트가 MCP로 `eval`을 부르면 스크립트는 한 트랜잭션으로 돌고, 결과가 수밀하지 않으면 이전 상태로 되돌아가며, 정상이면 `WT=ok NM=0`, 정점·면 수, 부피, 크기, 태그가 텍스트로 돌아옵니다. `out`으로 GLB와 512px 4뷰 PNG를 같은 호출에 뽑습니다. 사람이 모델링 앱을 열 필요 없이 CI에서 매번 수밀성을 검증하는 용도로도 쓸 수 있습니다.

### 2. 3D 프린팅 전 점검 — `sculta-print` 애드온

`crates/sculta-print`는 선택 크레이트로, 프린터 프로필 18종·재료 9종·히트셋 인서트 6종, 순수 Rust DFM 검사 9종(오버행·브리지·캔틸레버·베드 접착 등), 4뷰 DFM 히트맵 PNG, 자동 방향 정렬, Deflate AMS/MMU `.3mf`와 mm 단위 `.step` 내보내기, 오프라인 연구 RAG 지식베이스, 222개 E2E 테스트를 갖췄습니다.

```bash
cargo build --release -p sculta-print
sculta-print check part.sculta
```

핵심 `sculta lint --profile print`도 쓸 수 있지만, 이 프로젝트는 “깨끗한 print 린트도 지원되지 않는 선반은 놓칠 수 있다”며 `sculta-print`로 오버행·브리지·캔틸레버·베드 접착을 보라고 안내합니다. SLA 속이기·2D 플레이트 네스팅·자동 분할은 로드맵의 다음 단계(아직 미구현)입니다.

### 3. 게임·AR용 로우폴리 소품과 씬 에셋

`.glb`/`.gltf`(PBR 스칼라 팩터, `TEXCOORD_0`, 정점 색 `COLOR_0`, 인스턴스 `EXT_mesh_gpu_instancing`), `.usdz`(애플 Quick Look용 64바이트 정렬), `.usda`, `.x3d`, `.wrl`, `.dae`, `.vox`(MagicaVoxel)로 내보냅니다. `--scene`(MCP `scene: true`)으로 이름 붙은 파트를 하나의 GLB 씬 그래프로 유지하고, 그룹·파트 피벗, `--pivot base`(엔진이 기대하는 바닥 중심 원점)를 지정합니다. 스켈레톤·스킨·모프 타깃·애니메이션·카메라·라이트는 내보내지 않고 Blender나 전용 도구로 넘기는 경계입니다.

같은 카테고리의 다른 글과 역할이 다릅니다: [Agent Sprite Forge](/agent-sprite-forge-2d-game-art-skills/)는 2D 픽셀 캐릭터·모션·맵, [game-agent-skills](/game-agent-skills-24-skills-46-tools/)는 게임 개발 에이전트 스킬 24종, [CoplayDev/unity-mcp](/coplaydev-unity-mcp-bridge/)는 Unity 에디터 조작 브리지, [AI 미니게임 제작기](/ai-minigame-devlog-2026-12-29/)는 브라우저 미니게임 3종의 제작 기록입니다. Sculta는 그중 **기하(메시)** 를 맡는 도구로, Unity·Blender로 넘길 `.glb` 소품·부품을 에이전트가 스크립트로 만들고 검증하는 데 맞습니다.

### 4. 20개 넘는 3D·2D 포맷 변환과 점검·복구

`sculta convert`는 입력·출력 합쳐 20개 넘는 포맷을 다룹니다. `.dxf`·`.svg`는 2D 외곽선으로 읽어 입체로 자동 압출(`--extrude <depth>`, 구멍 자동 중첩)하고, 3D 메시는 `--section <z>`로 2D 단면(`LWPOLYLINE`)을 뽑습니다. `--repair`는 정점 용접, 중복·퇴화 면 정리, T-교차 분할, 비매니폴드 가지치기, 와인딩 전파·구멍 덮기를 합니다. `sculta inspect file.glb`는 기존 파일의 불변식·평면·원통 특징을 측정합니다.

```bash
sculta convert part.glb -o part.step,part.3mf,preview.png
sculta inspect part.glb
sculta convert mesh.obj -o out.stl --repair --to-unit mm
```

### 5. 서버·엣지·브라우저에 3D 생성을 이식하기

- **JS/WASM**: `npm install sculta-3d` 후 `exportMesh(code, "glb")`, `renderPng(code, 512)`, 세션 `eval`·`exportSceneBytes`·투명 배경 컷아웃 렌더를 부릅니다. 의존성이 0이고 Node·Bun·Deno, 브라우저, Cloudflare Workers(`workerd` 조건)에서 돕니다.
- **HTTP 마이크로서비스**: `sculta-server`를 `--profile static-release`로 빌드하면 `POST /v1/eval`(JSON `{ code, strict?, format?, size? }`)이 JSON·텍스트·GLB·STL·3MF·STEP·PNG·SVG를 돌려주고 `X-Sculta-Exec-Ms`·`X-Sculta-Watertight` 헤더를 붙입니다. `POST /v1/process`는 base64 자산을 변환·리메시·데시메이트합니다. `FROM scratch` Docker 이미지가 약 15MB라 Cloud Run·Lambda 컨테이너 등에 붙이기 좋습니다.
- **에어갭**: 릴리스의 `sculta-sandbox-linux-x86_64.zip`은 정적 musl `sculta`와 의존성 없는 `sandbox/sculta.py`, `SKILL.md`를 담아 인터넷 없는 코드 샌드박스에서도 Python으로 `sculta.eval_pipe(...)`를 부를 수 있습니다.

### 6. 로컬 LLM을 문법으로 묶기 — GBNF

`npx sculta-3d spec --gbnf`(또는 `sculta spec --gbnf`)로 Sculta-Pipe의 GBNF 문법을 뽑아 `llama.cpp`·vLLM·XGrammar 같은 로컬 샘플러에 넘기면, 모델이 매 생성마다 문법에 맞는 문장만 내게 됩니다. 에이전트에는 `npx skills add wrong-nebula/sculta`로 스킬(`skills/sculta/SKILL.md`)을 붙이고, `AGENTS.md`·`docs/agent-setup.md`가 설정을 안내합니다. v0.5.1부터는 정밀 치수 CAD를 위한 **모드 A(Exact-Spec CAD)** 와 레퍼런스 없는 히어로 소품을 위한 **모드 B(Open-Ended Hero Prop)** 워크플로를 명세에 넣었습니다.

### 7. 4뷰 렌더·3면 도면·치수 검증을 코드로

`sculta render`는 GPU 없이 4뷰(정면·우측·상면·등각) PNG를 그립니다. 프로젝트는 “약 4 ms 4뷰 스튜디오 PNG 렌더러”라고 적고, `--mode section`(중간 절단 해치), `wire`(와이어 오버레이), `scale`(눈금·스케일 바), `--aa`(2배 슈퍼샘플링), 투명 배경(`transparent: true`)을 지원합니다. `sculta draw`는 치수가 붙는 3면 정투상 SVG 도면을 뽑습니다. 아래는 README의 플랜지 예시 4뷰입니다.

![Sculta README의 5구멍 플랜지 4뷰 프리뷰 — 정면·우측·상면·등각과 선택자(top_rim·vertical·outer_rim·sides), 자동 롤백(WT=OK), ~100토큰 공간 요약을 함께 보여 주는 구성도](/images/sculta-quad-views.png)

### 8. Rust 학습용 코드베이스

코어 4크레이트가 765커밋·Rust 7.56 MB 규모로 작고 의존성이 적으며, `cargo test`와 `npm run build:wasm && npm test`로 검증합니다. 기여는 이슈만 받고 PR은 닫혀 있지만, 파일럿·불리언·불변식 API·JSON-RPC MCP 서버·WASM 빌드를 읽을 재료로는 좋은 표본입니다. Rust 연재와 함께 보려면 [Rust 기초 #0](/rust-basics-syntax-00/), [Rust 실전 #4 — tokio async](/rust-async-tokio-semaphore-04/)를 함께 보면 좋습니다.

## 어떻게 쓰는지 (설치부터 실행까지)

### ① 사전 준비

- **가장 가벼운 길**: Node.js **18 이상**이면 설치할 것이 없습니다. `npx -y sculta-3d …`가 WASM 빌드를 내려받아 돌립니다.
- **네이티브 바이너리**: 다운로드만 하고 Node·Rust가 필요 없습니다. GPU는 어느 길도 필요 없습니다.
- **소스 빌드**: **Rust 1.82 이상**으로 `cargo build --release`.

```bash
node --version   # 18 이상 (npm/WASM 경로)
rustc --version  # 1.82 이상 (소스 빌드)
```

### ② 가장 빠른 길 — npx 한 줄

```bash
npx -y sculta-3d eval --out flange.glb --render flange.png <<'EOF'
flange = box(4, 2, 0.4)
  | mat("steel", color=(0.55, 0.68, 0.85), metallic=0.9)
  | cut(cyl(0.5, 1))
  | cut(cyl(0.25, 1), at=[(-1.4,-0.5,0), (-1.4,0.5,0), (1.4,-0.5,0), (1.4,0.5,0)])
EOF
```

- 지금(2026-12-29) npm `latest`는 **0.6.0**입니다(0.6.0 게시 12-29 02:31 KST, 배포 이력 6개 버전: 0.4.6·0.4.7·0.4.8·0.5.0·0.5.1·0.6.0).
- npm CLI에서는 `convert`·`inspect`가 빠져 있습니다. 그 두 명령과 더 빠른 시작이 필요하면 네이티브 바이너리를 쓰세요.

### ③ 네이티브 설치 — 스크립트 또는 수동 다운로드

macOS·Linux(설치 위치 `~/.local/bin`):

```bash
curl -fsSL https://raw.githubusercontent.com/wrong-nebula/sculta/main/scripts/install.sh | sh
```

Windows(64비트 인텔·AMD, PowerShell):

```powershell
irm https://raw.githubusercontent.com/wrong-nebula/sculta/main/scripts/install.ps1 | iex
```

수동으로 받으려면 [GitHub Releases](https://github.com/wrong-nebula/sculta/releases)에서 플랫폼에 맞는 아카이브와 `.sha256`을 내려받아 검증합니다. v0.6.0 자산 이름은 다음 표와 같습니다.

| 플랫폼 | CLI·MCP 아카이브 | 크기(압축) |
| :--- | :--- | ---: |
| Linux x86_64(musl 정적) | `sculta-linux-x86_64-musl.tar.gz` | 6.94 MB |
| Linux aarch64(musl 정적) | `sculta-linux-aarch64-musl.tar.gz` | 5.99 MB |
| macOS Apple silicon | `sculta-macos-aarch64.tar.gz` | 5.76 MB |
| macOS Intel | `sculta-macos-x86_64.tar.gz` | 6.51 MB |
| Windows x64 | `sculta-windows-x86_64.zip` | 7.28 MB |

```bash
curl -sL -O https://github.com/wrong-nebula/sculta/releases/download/v0.6.0/sculta-linux-x86_64-musl.tar.gz
curl -sL -O https://github.com/wrong-nebula/sculta/releases/download/v0.6.0/sculta-linux-x86_64-musl.sha256
sha256sum sculta-linux-x86_64-musl.tar.gz
tar xzf sculta-linux-x86_64-musl.tar.gz   # sculta, sculta-mcp
./sculta --version                        # sculta 0.6.0
```

- 아카이브에는 `sculta`(네이티브 CLI)와 `sculta-mcp`(네이티브 MCP 서버)가 들어 있고, HTTP 서버는 `sculta-server-*` 아카이브로 따로 받습니다.
- 소스 빌드: 클론한 뒤 `cargo build --release`. 서버는 `cargo build --profile static-release -p sculta-server`, 3D 프린팅 애드온은 `cargo build --release -p sculta-print`처럼 선택 크레이트로 짓습니다.

### ④ AI 에이전트에 MCP로 붙이기

어떤 MCP 클라이언트든(Claude Code의 `.mcp.json`, Cursor의 `.cursor/mcp.json`, Antigravity의 `mcp_config.json`, Codex MCP 설정) 아래처럼 넣습니다.

```json
{
  "mcpServers": {
    "sculta": {
      "command": "npx",
      "args": ["-y", "-p", "sculta-3d", "sculta-mcp", "--root", "/path/to/project"]
    }
  }
}
```

- 네이티브 바이너리를 빌드했다면 `"command"`를 `"/절대/경로/target/release/sculta-mcp"`로 바꾸면 시작이 더 빠릅니다.
- `--root`는 에이전트의 읽기·쓰기를 프로젝트 폴더 안으로 가둡니다. 반복 지정할 수 있고, 환경 변수 `SCULTA_MCP_ROOT`로도 줍니다.
- 서버가 살아 있는지는 아래처럼 확인합니다. 기대 결과는 `id: 2` 응답에 **`eval`, `inspect`, `tx`, `export`** 네 툴이 나오는 것입니다.

```bash
printf '%s\n%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' \
  | npx -y -p sculta-3d sculta-mcp --root .
```

- 프로토콜 버전은 `2024-11-05`이고 서버 식별자는 `sculta-mcp` 0.6.0입니다. `initialize`·`ping`·`tools/list`·`tools/call`을 지원합니다.
- 툴 사용법 요약:

| 툴 | 인자 | 하는 일 |
| :--- | :--- | :--- |
| `eval` | `{ code, strict?, out?, part?, scene?, size?, view?, mode?, inline? }` | Sculta-Pipe를 한 트랜잭션으로 실행. strict 기본 true. 오류·불변식 실패 시 장면 복원. `out`으로 같은 호출에 파일 내보내기·PNG 렌더(기본 인라인 반환) |
| `inspect` | `{ topic?, part?, lint? }` | 주제별 명세(`deform`·`curves`·`uv`/`normals`·`remesh`·`scene`) 또는 장면 상태·불변식·태그·린트 결과 |
| `tx` | `{ action, tag? }` | `checkpoint`·`rollback`·`undo`·`reset`으로 O(1) 스냅샷 관리 |
| `export` | `{ path?, paths?, part?, scene?, size?, view?, mode?, inline? }` | `.glb`·`.step`·`.3mf`·`.stl`·`.obj`·`.svg`·`.blend`(로컬 Blender 필요)·`.png` 쓰기 |

- 개발 팁: 한 부품·조립체를 1~2번의 `eval`로 배치하세요. 스칼라 변수는 MCP 호출 사이에 유지되고 `tx`로 되돌아갑니다. `def name(p1, p2=default) = expr` 매크로, `[expr for i in range(n)]` 리스트 컴프리헨션, `_` 접두 메시 변수(로컬), `del("name")`을 씁니다. `eval`이 오류 시 이미 자동 롤백하므로 `tx`의 `checkpoint`는 버릴지도 모르는 탐색 편집 전에만 쓰면 됩니다.

### ⑤ 에이전트 스킬과 문서

```bash
npx skills add wrong-nebula/sculta
```

또는 `skills/sculta/SKILL.md`를 에이전트의 스킬 폴더에 직접 복사합니다. 스킬은 “모드 A(치수·공차가 주어진 CAD 파트)”와 “모드 B(레퍼런스 없는 복합 소품)”를 나눠, 모드 B에서는 `patterns` 명세를 읽고 2~3패스 렌더·수정 루프를 돌라고 안내합니다. 스킬 없이 에이전트가 스스로 설정하게 하려면 `docs/agent-setup.md`를 읽고 설정하라고 한 줄로 시키면 됩니다.

### ⑥ CLI 명령 한눈에

```bash
sculta spec                                    # 언어 한 장 요약(13줄, 2,142 B)
sculta spec --topic deform                    # 주제별 명세
sculta spec --gbnf > sculta_pipe.gbnf         # 로컬 LLM용 GBNF
sculta eval --out part.glb part.sculta        # 모델을 짓고 검사
sculta eval --render preview.png --scene part.sculta
sculta render --out part.png part.sculta      # 4뷰 미리보기(--view quad|front|iso ...)
sculta draw --out part.svg part.sculta        # 치수 붙은 3뷰 도면
sculta lint part.sculta                       # 얇은 벽·틈·겹침·접촉 검사
sculta inspect part.glb                       # 기존 파일 측정
sculta convert part.glb -o part.step,part.3mf # 포맷 변환
sculta doctor                                 # 환경 자가 점검
```

- `eval`은 기본이 **strict**라 수밀·비매니폴드 0·유한 좌표·0이 아닌 부피를 강제합니다. `--no-strict`로 풀 수 있고, `--critique`는 린트를 덧붙입니다.
- 파트가 여러 개면 `--scene`을 줘야 전체를 함께 내보냅니다(안 주면 마지막으로 바뀐 파트만 나오고 stderr에 NOTE가 찍힘).
- `--unit`(m·cm·mm·um·in·ft, 기본 `m`), 스크립트 안 `units("mm")`로 단위를 정하며 좌표계는 오른손 Z-up입니다(glTF 내보낼 때 Y-up으로 자동 변환).
- 배열·이름: `range()`·`at=[...]`·불리언 배치 512개, 패턴 `array`/`radial` 최대 256개(겹치는 CSG 결합 64개). 큰 반복은 `inst(proto, at=[...])`가 낫습니다.

### ⑦ Sculta-Pipe 맛보기

```text
units("mm")
m = 2.0
z1 = 12
z2 = 24
h = 8.0
cd = m * (z1 + z2) / 2

def ring(n, r, z=0) = [(r * cos(2 * pi * i / n), r * sin(2 * pi * i / n), z) for i in range(n)]

_hole = cyl(2.5, h + 4)
pinion = gear(z1, module=m, h=h, bore=3, z0=0)
  | mat("steel", color=(0.62, 0.68, 0.76), metallic=0.9, roughness=0.25)
wheel = gear(z2, module=m, h=h, bore=4, z0=0)
  | cut(_hole, at=ring(6, 13, h / 2))
  | rot(0, 0, 180 / z2)
  | move(cd, 0, 0)
  | mat("brass", color=(0.82, 0.66, 0.28), metallic=0.88, roughness=0.28)
```

- `#`가 주석입니다. `//`는 정수 나눗셈이고 `/* */` 주석은 없습니다.
- 오류가 나면 Sculta-Pipe는 `; fix: <고친 줄>`을 덧붙입니다. 메서드 체이닝(`box(...).cut(...)`), OpenSCAD 습관(`cube`, `difference`, `$fn`), `fillet`/`chamfer` 같은 외부 관용구를 고친 줄을 제안하고, 고친 스크립트가 샌드박스 사본에서 실제로 평가를 통과할 때만 보여 줍니다.
- 관통 구멍용 커터는 대상 판보다 길게, `add()`로 붙이는 부분은 조금 겹치게(0.02), `bevel()`은 `shell()`보다 먼저 겹쳐 주는 것이 요령입니다.

### ⑧ JavaScript·TypeScript·엣지에서 부르기

```bash
npm install sculta-3d
```

```js
import { exportMesh, renderPng } from "sculta-3d";

const code = "plate = box(4, 2, 0.4) | cut(cyl(0.5, 1))";
const glb = await exportMesh(code, "glb");
const png = await renderPng(code, 512);
```

- 내보내는 함수: `loadSculta`, `evalPipe`, `exportMesh`, `renderPng`, `drawSvg`, `getSpec`, `getSpecTopic`. 세션은 `eval`, `inspect`, `tx`, `exportBytes`, `exportSceneBytes`, `invariants`, `exportViewPngBytes`(투명 배경·라벨 끄기), `free`.
- 진입점 조건은 `node`/`default`(`lib/index.mjs`), `edge-light`·`fastly`·`browser`(`lib/edge.mjs`), `workerd`(`lib/workerd.mjs`)입니다. WASM 트랩(OOM 등)이 나면 엔진이 스스로 캐시를 비워 다음 호출을 정상 인스턴스로 돌립니다.
- Cloudflare Workers·브라우저·엣지 런타임에는 `docs/how-to/embed-wasm-js.md`, HTTP 서버 배포는 `docs/how-to/deploy-http-server.md`를 보세요.

### ⑨ HTTP 서버로 돌리기

```bash
cargo build --profile static-release -p sculta-server
./target/static-release/sculta-server --bind 127.0.0.1:8080 --workers 4
curl -s http://127.0.0.1:8080/health
# {"status":"ok","version":"0.6.0","workers":4}
```

- 라우트는 `GET /health`, `GET /spec`(선택 `gbnf=1`·`dialect=compact`·`topic=`), `POST /v1/eval`, `POST /v1/process`입니다.
- `POST /v1/eval`은 `format`으로 `json`(기본)·`text`·`glb`·`obj`·`stl`·`3mf`·`step`·`png`·`svg`를 고릅니다. 이진 응답에는 `X-Sculta-Exec-Ms`, `X-Sculta-Watertight` 헤더가 붙습니다.
- 도커는 `docker build -t sculta-server:0.6.0 .` → `docker run --rm -p 8080:8080 -e SCULTA_WORKERS=4 sculta-server:0.6.0`이고, 이미지가 약 15MB의 `FROM scratch`입니다.

### ⑩ 실제로 돌려 본 결과 (v0.6.0 · 2026-12-29)

이 글을 쓰며 리눅스 x86_64 musl 아카이브를 내려받아 `.sha256`과 대조해 일치를 확인한 뒤(아카이브 `60230f20…`), README의 플랜지 예시를 그대로 실행했습니다.

```text
$ ./sculta --version
sculta 0.6.0

$ ./sculta eval --out flange.glb --render flange.png < flange.sculta
OK [3.01ms] parts=1
- flange: V=328 F=672 WT=ok NM=0 B=0 g=5 vol=2.576 bbox=[-2.00,-1.00,-0.20]..[2.00,1.00,0.20] size=[4.00,2.00,0.40]
  tags: back(2) bottom(172) front(2) left(2) right(2) side(320) top(172)
diff: +flange (vol=2.576)
```

- 3.01 ms에 328정점·672면짜리 수밀(WT=ok, 비매니폴드 0) 플랜지가 나왔고, `flange.glb` 24,796 B와 512px 4뷰 `flange.png` 35,543 B가 생겼습니다. PNG를 열어 보니 정면·우측·상면·등각에 5개 구멍(가운데 1, 모서리 4)이 정확히 보였습니다.
- `sculta spec`은 13줄·2,142 B, `sculta inspect flange.glb`는 불변식과 함께 평면 6개·원통 5개의 특징을 다시 읽어 냈습니다.
- 네이티브 `sculta-mcp --root .`에 `initialize`와 `tools/list`를 보내 **`sculta-mcp` 0.6.0 · 프로토콜 2024-11-05 · 툴 `eval`·`inspect`·`tx`·`export`** 응답을 받았고, 압축한 스키마 크기는 3,968 B(문서 기준 3,842 B, 예산 4,200 B)였습니다.
- 바이너리 크기는 `sculta` 7,596,040 B, `sculta-mcp` 7,338,024 B입니다. README의 “네이티브 프로그램 각각 9 MB 미만, WASM 3 MB”와 맞고, 저장소 설명의 “1.2 MB”와는 다릅니다.

### ⑪ 파일 포맷 표

| 용도 | 포맷 | 비고 |
| :--- | :--- | :--- |
| 웹·게임·AR | `.glb` `.gltf` `.usda` `.usdz` `.x3d` `.wrl` | 대부분 읽기·쓰기. glTF 내보내기는 미터·Y-up으로 변환, `.usdz`는 애플 Quick Look용 정렬 |
| 3D 프린팅·메시 | `.3mf` `.stl` `.obj` `.ply` `.off` `.amf` | `.3mf`는 단위 선언·멀티 오브젝트·재질 색, STL/PLY는 바이너리 기본·`--ascii` 선택 |
| CAD·2D | `.step` `.dxf` `.svg` | STEP AP214 쓰기는 해석적 표면(평면·원통·원뿔·구·토러스) 리프팅, 단평면 폴백. **STEP 읽기는 별도 도구 `sculta-cad` 필요** |
| 에디터·복셀 | `.dae` `.vox` `.fbx` `.blend` | `.vox`는 `--voxel-res 4..=128`. **`.fbx` 쓰기와 `.blend` 양방향은 로컬 Blender가 필요** |
| 렌더·도면 | `.png` `.svg` `.pdf` | `.png` 4뷰/단일 뷰, `.svg` 3뷰 치수 도면(`draw`), `.pdf` 벡터 도면(`--draw part.pdf`) |

- `.dxf`·`.svg`를 읽을 때는 평평한 외곽선으로 읽어 입체로 압출합니다. 그 밖의 포맷은 대부분 읽고 씁니다.
- glTF 왕복에서 노멀·탄젠트는 버리고 내보낼 때 다시 계산하며, 스켈레톤·스킨·모프 타깃·애니메이션·카메라·라이트는 놓칩니다. 노멀·메탈러프니스·오클루전 맵도 버립니다. `load()`는 버린 맵을 경고합니다.

### ⑫ 진단·환경 점검

```bash
sculta doctor            # CLI 버전·플랫폼, wasm 상태, node·npm 버전, SCULTA_MCP_ROOT 검증
sculta version
sculta help eval
```

- `sculta doctor`는 오프라인 자가 점검입니다. 선택 도구(node·npm)가 없다는 안내는 정보일 뿐이고, `SCULTA_MCP_ROOT`가 잘못되면 종료 코드 1로 알려 줍니다.
- 릴리스는 개발 중 매주 월요일에 검토해 사용자 변화가 있을 때만 냅니다(0.4.1 → 0.6.0까지 27일간 11개).

## 보안 · 운영 시 꼭 챙길 주의사항

### 1. 공식 배포 경로만 쓰세요 — `sculta.cc`는 프로젝트 사이트가 아닙니다

- README 경고: Sculta는 **GitHub Releases, npm `sculta-3d`, 이 저장소**에서만 받으세요. “`sculta.cc` 같은 다른 사이트는 우리 것이 아닙니다.”라고 못 박고 [SECURITY.md](https://github.com/wrong-nebula/sculta/blob/main/SECURITY.md)를 가리킵니다.
- 실제로 이슈 **#821 “Potentially Malicious Software Distribution: sculta.cc”**(2026-12-21, 열림)가 있습니다. 신고자는 그 사이트가 배포하는 Windows용 v0.4.7 실행 파일을 돌렸더니 동의 없이 가상화폐 마이닝으로 보이는 동작이 관찰됐다고 적었습니다. 이름·버전 번호·다운로드 링크가 공식과 비슷해 혼동하기 쉽다는 점도 지적합니다.
- npm `sculta-3d@0.6.0`은 GitHub Actions에서 **`--provenance`(SLSA provenance) 증명**과 함께 게시됐고, 릴리스 아카이브에는 `.sha256` 체크섬 파일이 있습니다. 이 글에서도 체크섬 일치를 직접 확인했습니다.
- 취약점은 공개 이슈가 아니라 GitHub 비공개 취약점 신고(저장소 Security 탭)로 냅니다. 2026-12-29 기준 공개 보안 권고는 0건입니다.

### 2. 설치 스크립트를 파이프로 바로 실행하지 마세요

- 설치 스크립트를 파이프로 받아 실행하는 방식은 편하지만, `curl` 결과를 눈으로 보지 않고 셸에 넘깁니다. 회사·서버 환경에서는 스크립트 내용을 먼저 내려받아 읽거나, 릴리스 아카이브를 받아 `.sha256` 검증 후 설치하세요.
- Windows의 `irm` → `iex` 방식도 마찬가지입니다. 설치 위치는 `~/.local/bin`이니 PATH와 관리 권한에 주의합니다.

### 3. MCP·CLI의 파일 접근 경계를 반드시 설정하세요

- SECURITY.md의 첫 번째 권고: `sculta-mcp`(네이티브 또는 npm), `sculta-cad --mcp`, `sculta-print --mcp`를 **`--root <project-dir>`(반복 가능) 또는 `SCULTA_MCP_ROOT`와 함께 시작**하세요. 에이전트가 신뢰할 수 없는 내용의 영향을 받을 수 있다면 그때 특히 필요합니다.
- `--root`를 줬을 때는 심볼릭 링크(끊어진 링크 포함)를 해석하고 `..`를 접은 뒤 확인하며, 루트 밖 경로가 하나라도 있으면 쓰기 전에 요청 전체를 거부합니다. 빈 루트, 폴더가 없는 `--root`, 존재하지 않는 루트는 종료 코드 2로 끝냅니다. **루트를 주지 않으면 제한 없는 동작이 유지됩니다.**
- CLI에서 신뢰할 수 없는 스크립트를 평가할 때는 `--no-fs` 또는 `--fs-root <dir>`을 씁니다. `load()`·`import()`·`heightfield()`·`load_csv()` 같은 파일 읽기도 같은 한도를 따릅니다.
- 서버(`sculta-server`)는 요청마다 `allow_fs_import = false`로 돌고 16 MiB 본문 한도·명령문 1,024개·15초 소켓 타임아웃·작업자 수 × 8 큐를 둡니다. 그래도 인터넷에 열기 전에는 인증·TLS·요청 크기 제한 리버스 프록시 뒤에 두세요.

### 4. 계산 한도를 알고 쓰세요

- 가져오기 한도: 파일 32 MB, 가져오기당 200,000면, 메시 인스턴스 4,096개, 노드 방문 16,384회.
- 평가 한도: 기본 명령문 4,096개(서버 1,024), `range()`·`at=[...]`·불리언 배치 512개, 내포 8,192단계, 매크로 2,048회(깊이 16), 파서 128단계, 문자열 결합 16 MiB.
- MCP 네이티브 서버는 한 줄 요청이 16 MiB를 넘으면 `-32600`으로 거부하고 줄을 비웁니다. `--log`/`SCULTA_MCP_LOG` 감사 저널을 켜 두면 툴 호출 기록을 남길 수 있습니다.
- `--max-faces`·`--max-import-bytes`로 상한을 조절하고, 3D 프린팅은 `sculta-print`, STEP 입력은 `sculta-cad`처럼 큰 작업은 선택 크레이트로 나눠 돌리는 구조입니다.

### 5. 라이선스 이력 — 상업적 사용은 v0.6.0 이상만

- **v0.4.2~v0.5.1은 GPL-3.0-or-later**이고, v0.6.0부터 MIT입니다. 릴리스 노트는 “**v0.5.1 이하 릴리스는 게시 당시 라이선스로 남는다**”고 명시합니다. npm도 0.5.1 이하가 `GPL-3.0-or-later`, 0.6.0만 `MIT`입니다.
- MIT 전환은 이슈 #362에서 기여자 동의를 받아 이뤄졌고, 동의하지 않은 기여자의 코드·테스트는 이번 릴리스에서 다시 작성됐습니다. #362 이슈는 아직 열려 있으니, 법무 검토가 필요한 조직은 v0.6.0의 LICENSE 파일과 릴리스 노트를 직접 확인하세요.
- 소스만 받아 쓰는 게 아니라 배포물을 다시 패키징한다면 이 라이선스 차이와 `LICENSE`·저작권 고지를 확인해야 합니다.
- 저장소 설명의 **“1.2 MB”**는 초기 Forma 시절 문구입니다. 이슈 #12(2026-12-02)에서 당시 1.2 MB는 WASM 크기였고 네이티브 바이너리는 1.8~2.2 MB라고 지적됐으며, 지금 v0.6.0은 네이티브 7.6 MB·WASM 약 3 MB입니다. 크기·벤치마크 문구는 릴리스 노트 `docs/BENCHMARKS.md`와 실제 자산 크기로 확인하세요.

### 6. 출력 호환성과 결정성 — 업그레이드마다 확인할 것

- v0.6.0은 `hull()`·`imprint()`와 홀 채우기·단면 면·DAE·STEP 색 순서·프린트 검사·GLB 얇은 삼각형에서 **같은 입력에 같은 출력**을 내도록 바꿨습니다. 대신 v0.5.1과 출력 파일이 다릅니다. 저장해 둔 체크섬·스냅샷·자동 UV 텍스처 베이킹은 다시 해야 합니다.
- 오류·경고 문구가 바뀌었으니 스크립트의 분기 조건은 문구가 아니라 코드(`SCULTA_BOOLEAN_APPROXIMATE` 등)로 쓰세요.
- 알려진 한도: strict 모드는 얇은 경사판 일부 결합, 같은 반지름 원통과 90도 회전한 구 사이 일부 절단을 여전히 거부합니다.
- `main`은 v0.6.0 태그보다 5커밋 앞서 있고, 릴리스는 개발 중 매주 월요일 스냅샷입니다. 프로덕션은 `sculta-3d@0.6.0`·`v0.6.0` 태그로 고정하세요.

### 7. 유지보수 구조와 이슈 트래커

- 커밋 765개 중 최다 기여자는 `wrong-nebula`(525커밋)이고 2위 `tupizz` 69커밋입니다. 단일 계정 중심의 빠른 개발입니다.
- **Pull requests는 꺼져 있고 이슈만 받습니다.** 기여자 가이드는 “아키텍처 일관성을 위해 유지보수자가 직접 구현한다”고 적습니다. 열린 이슈 86개, 누적 이슈 377개로 빠르게 움직이는 만큼 버그 신고가 쌓이는 편입니다.
- 열린 이슈에는 GLB 왕복에서 노드·재질 `extras`와 피벗이 사라지거나, 그룹 피벗이 바뀌는 문제(#976, #977), 베벨 돌출 모서리 문제(#983), 2D 오프셋 붕괴(#984)처럼 지엽적인 지오메트리 결함이 계속 올라오고 있습니다. 내가 쓰는 연산이 이슈에 있는지 한 번 검색해 보세요.

### 8. “Blender 대안”의 범위를 오해하지 마세요

- Sculta는 **헤드리스 모델링 커널**입니다. GUI, 기존 `.blend` 씬 편집, 리깅·스키닝, 키프레임 애니메이션, 유기체 스컬프팅, 텍스처 페인팅/맵 베이킹, 최종 패스 트레이싱 렌더링은 하지 않습니다(`.blend`·`.fbx`는 로컬 Blender 브리지로 넘김).
- STEP **입력**은 `sculta-cad`를 소스에서 빌드해야 하고, FBX 쓰기·BLEND 양방향은 로컬 Blender가 필요합니다. README의 파일 포맷 표에 “읽기/쓰기 예외”가 정리돼 있습니다.
- 벤치마크는 **v0.5.0까지 여러 버전에서 잰 프로젝트 자체 측정치**이고 v0.6.0에서 다시 돌리지 않았습니다. 초기 12종 AI 모델 비교(95.5% 대 79.1%)도 이전 버전 기준입니다. 도입 판단은 내 작업 1~2개로 직접 재 보는 것이 정확합니다.
- README의 초기 문구(“Blender 5.3과 동등한 재작성”)는 “독립 대안”으로 정정됐고, Blender Foundation과 무관합니다. Blender의 코드를 복사하지 않는다는 문구도 README에 있습니다.

### 9. 텔레메트리와 외부 통신

- npm 패키지는 의존성이 0이고, README·문서 어디에도 텔레메트리·자동 업로드 언급이 없습니다. `eval`은 로컬 계산이고, 파일을 읽고 쓰는 것은 명시적인 `load()`·`out` 경로뿐입니다. 다만 에이전트가 MCP를 통해 부르면 에이전트 쪽 모델 호출은 어차피 외부로 나갑니다.
- `sculta-server`·`sculta-mcp`를 인터넷에 노출하면 그 자체가 서비스가 됩니다. 루트·인증·네트워크 경계를 함께 설계하세요.
- `sculta-print`의 오프라인 연구 지식베이스(`research/`)와 MCP 서버는 로컬 파일만 다룹니다.

## 오늘의 실무 포인트 (인사이트)

**1. 에이전트가 3D를 다룰 때 먼저 바꿔야 할 것은 ‘도구’가 아니라 ‘관측값’입니다.** Sculta는 렌더 이미지를 매 단계 디코딩하게 하지 않고 `WT=ok NM=0`, 정점·면 수, 부피, 태그, 이전과의 차이를 100토큰 남짓으로 돌려줍니다. 화면이 없어도 “내가 만든 것이 맞나”를 텍스트로 검증할 수 있게 만든 것이 이 엔진의 첫 번째 설계입니다. 이미지 생성 모델과 달리 3D는 구조화된 수치로 스스로를 증명할 수 있습니다.

**2. 정수 인덱스 대신 의미 선택자.** `faces[14]`가 아니라 `vertical`, `top_rim`, `outer_rim`, `sharp:30`, `between(top, sides)`를 쓰게 했습니다. 불리언이 위상을 아무리 바꿔도 “수직 모서리”는 수직 모서리입니다. 에이전트가 만드는 스크립트가 깨지지 않게 하는 가장 값싼 방법이 명명 규칙이라는 점을 잘 보여 줍니다.

**3. 수밀성을 ‘기본 불변식’으로, 실패는 ‘자동 롤백’으로.** `--strict`가 기본이고 깨지면 그 편집을 되돌린 뒤 왜 거부했는지 알려 줍니다. 모델이 만든 깨진 메시가 후속 단계로 흘러가는 것을 막는 fail-closed 설계로, CI에서 3D 결과를 검증하는 관점과 잘 맞습니다.

**4. 컨텍스트 예산은 기능이 아니라 건축입니다.** MCP 툴은 4개, 스키마는 4,200 B 미만(문서 기준 3,842 B, 약 1,265 `o200k` 토큰), 나머지 연산 문서는 `inspect({ topic })`로 필요할 때만 부릅니다. “모든 것을 프롬프트에 넣는” 대신 “필요할 때 꺼내는” 구조가 에이전트 도구 설계의 표준에 가까워지고 있습니다.

**5. 배포 신뢰는 기능만큼 중요합니다.** 27일 만에 이름을 바꾸고, 라이선스를 MIT → GPL → MIT로 옮기고, 악성 의심 사이트 신고까지 받은 프로젝트입니다. GitHub Releases·npm·`--provenance`·체크섬·`--root` 샌드박스처럼 **받는 경로와 실행 경계를 좁히는 장치**가 README에 앞서 나옵니다. 새 인기 저장소를 쓸 때 먼저 볼 것은 별 수가 아니라 릴리스 자산과 서명·라이선스 이력입니다.

**6. 953 MB를 7.6 MB로 줄인 것이 곧 ‘에이전트 네이티브’입니다.** GPU 없이 3 ms에 수밀 모델을 뽑고, WASM으로 브라우저·엣지·Node에서 돌고, `FROM scratch` 이미지가 15 MB입니다. 작은 바이너리와 짧은 콜드 스타트가 있어야 CI·샌드박스·엣지에서 3D 검증을 상시 돌릴 수 있습니다.

**7. ‘모델링’과 ‘나머지’를 나눠 동반 앱으로 잇습니다.** 리토폴로지는 Hullyeah, 리깅·애니메이션은 BoneDry, 렌더링은 Jolteon, 스케치 제약·판금·FEM은 선택 크레이트로 나눠 코어의 토큰·바이너리 예산을 지킵니다. 한 저장소가 모든 것을 하지 않고 `.glb`의 해석적 표면·쿼드 메타데이터 같은 계약으로 핸드오프하는 구조는 다른 도구 통합에서도 참고할 만합니다.

**8. 결과는 ‘검증 가능한 파일’로 남습니다.** `sculta eval`이 남기는 것은 GLB뿐 아니라 `WT=ok NM=0`라는 증거, 4뷰 PNG, SVG 도면, `assert` 계약 결과입니다. “AI가 만들어 줬다”에서 “내가 검증할 수 있는 산출물이 있다”로 넘어가는 데 필요한 것이 무엇인지 이 프로젝트의 출력이 잘 보여 줍니다.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요? 라이선스는요?

Sculta는 오픈소스입니다. **v0.6.0부터 MIT**라 상업적 사용·변경·폐쇄 소스 배포가 가능합니다(저작권·라이선스 고지 유지). 다만 **v0.4.2~v0.5.1은 GPL-3.0-or-later**이고 npm 0.5.1 이하도 GPL이므로, 라이선스 확인 없이 쓰려면 `sculta-3d@0.6.0` 이상으로 고정하세요. 유료 플랜이나 클라우드 서비스는 README에 없습니다.

### Q. Blender를 대체하나요?

아닙니다. Sculta는 **헤드리스 모델링·불리언·검증·내보내기**에 특화된 독립 대안이고, GUI·스컬프팅·리깅·애니메이션·텍스처 페인팅·최종 렌더링은 Blender나 동반 앱의 몫입니다. `.blend`를 읽고 쓰려면 로컬 Blender가 필요하고, “Blender 재작성”이라는 초기 표현은 README에서 “독립 대안”으로 정정됐습니다.

### Q. 어떤 AI 도구에 붙나요?

MCP를 지원하는 클라이언트면 무엇이든 됩니다: Claude Code, Cursor, Codex, Antigravity 등. 터미널이 있는 에이전트(Claude Code, Codex, E2B, Modal, Daytona 등)는 `npx skills add wrong-nebula/sculta`로 스킬을 붙이면 MCP 설정 없이 `sculta` CLI를 부를 수 있습니다. 로컬 LLM은 GBNF 문법(`sculta spec --gbnf`)으로 문장을 제약합니다.

### Q. 최소 요구 사양은 얼마인가요?

**Node.js 18 이상**(npm/WASM)이면 충분하고 GPU는 필요 없습니다. 네이티브 바이너리는 Node·Rust 없이 돌고, 소스 빌드는 **Rust 1.82 이상**이 필요합니다. 네이티브 실행 파일이 약 7.6 MB, npm 패키지가 3.44 MB라 가벼운 노트북·CI·엣지·무료 티어 람다에서도 돌아갑니다.

### Q. 설치 방법을 한 줄로?

Node가 있으면 `npx -y sculta-3d eval --out flange.glb --render flange.png`로 바로 씁니다. 상시 설치하려면 위 ③번의 macOS·Linux(curl 설치 스크립트)나 Windows(PowerShell 설치 스크립트) 설치를 쓰거나, Releases 아카이브를 `.sha256`으로 검증해 설치합니다.

### Q. MCP 툴 4개로 뭐가 되나요?

`eval`로 Sculta-Pipe를 한 트랜잭션 실행(동시에 GLB·PNG 내보내기), `inspect`로 주제별 명세·장면 상태·불변식·린트 조회, `tx`로 체크포인트·롤백·언두·리셋, `export`로 파일 쓰기입니다. “툴을 많이 넣는 대신 적은 툴에 깊이를 두고 필요할 때 명세를 꺼내는” 방식입니다. 이 글에서 직접 확인한 스키마 크기는 3,968 B였습니다.

### Q. Python에서 쓸 수 있나요?

공식 Python SDK는 별도로 없고, 인터넷이 없는 샌드박스용 `sandbox/sculta.py` 래퍼(릴리스의 `sculta-sandbox-linux-*.zip`)가 `sculta.eval_pipe(...)`를 제공합니다. 그 밖에는 CLI를 `subprocess`로 부르거나, `sculta-server`의 HTTP API(`/v1/eval`)를 requests로 호출하면 됩니다. 저장소에는 Python 래퍼 `python/sculta_api`도 있습니다(v0.4.8 릴리스 노트 #886).

### Q. STEP 같은 CAD 파일을 쓸 수 있나요?

쓰기는 됩니다. 태그된 프리미티브·불리언 결과를 **해석적 B-Rep 표면**(평면, 원통, 원뿔, 구, 토러스)으로 STEP AP214에 리프팅하고, 해석 표면이 없는 메시는 수밀 평면 폴리곤으로 폴백합니다. 다만 **STEP을 읽으려면** `sculta-cad`를 소스에서 빌드해야 합니다(`sculta-cad convert`). `.3mf`·`.stl`·`.obj`·`.glb`는 코어에서 바로 읽고 씁니다.

### Q. 한국어를 지원하나요?

문서·README·CLI는 현재 **영어만** 제공합니다(저장소 트리에 한국어 번역 문서가 없습니다). 다만 `Sculta-Pipe` 문법은 짧은 영문 키워드와 기호 위주라, 한국어로 지시하면 한국어로 응답하는 모델이 스크립트만 작성하면 됩니다. 오류 메시지는 영어이므로 `; fix:` 줄을 그대로 따라가면 됩니다.

### Q. 어떤 버전을 골라야 하나요?

**`v0.6.0` / npm `sculta-3d@0.6.0`**입니다. 이 버전부터 MIT이고, `hull`·`imprint`와 GLB 얇은 삼각형 버그가 고쳐졌습니다. `main`은 v0.6.0보다 5커밋 앞지만 새 릴리스는 아직 없으니, 최신 실험 기능이 필요할 때만 체크아웃해서 쓰고 기본은 태그를 고정하세요. 업그레이드 전에는 `v0.6.0` 릴리스 노트의 “Changes you may notice when upgrading”(UV 레이아웃·출력 파일·오류 문구 변경)을 읽으세요.

### Q. 아쉬운 점이나 한계는 무엇인가요?

- 모델링 전용입니다. GUI·스컬프팅·리깅·애니메이션·텍스처 페인팅·최종 렌더링은 동반 앱이나 Blender 몫입니다. `.fbx` 쓰기·`.blend` 양방향은 로컬 Blender, STEP 읽기는 `sculta-cad`가 필요합니다.
- 라이선스가 27일 만에 MIT → GPL → MIT로 바뀌었고, npm 0.5.1 이하는 여전히 GPL입니다. 릴리스 노트를 따라가지 않으면 라이선스·호환성 함정에 빠질 수 있습니다.
- 유지보수가 `wrong-nebula` 한 계정 중심(525/765커밋)이고 PR이 닫혀 있습니다. 열린 이슈 86개, 지엽적인 지오메트리 결함 이슈가 계속 올라옵니다.
- 저장소 설명의 “1.2 MB”는 낡은 수치이고(실제 네이티브 7.6 MB), 벤치마크 수치는 프로젝트 자체 측정이며 v0.6.0에서 다시 돌리지 않았습니다. 초기 “Blender 재작성” 표현도 “독립 대안”으로 바뀌었습니다.
- `sculta.cc` 같은 비공식 배포 사이트에서 악성 동작 신고가 있었습니다. 공식 채널(GitHub Releases·npm·저장소) 밖에서 받지 말고, MCP는 `--root`로 가두세요.
- 한국어 문서가 없습니다.

## 원문 및 관련 링크

- GitHub 저장소: [https://github.com/wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) · 공식 사이트 [wrong.systems/sculta](https://www.wrong.systems/sculta/) · npm [sculta-3d](https://www.npmjs.com/package/sculta-3d) · X `@WrongNebula` · 이전 주소 [wrong-nebula/forma](https://github.com/wrong-nebula/forma)
- 문서: [README.md](https://github.com/wrong-nebula/sculta/blob/main/README.md) · [Why Sculta exists](https://github.com/wrong-nebula/sculta/blob/main/docs/explanation/why-sculta.md) · [Architecture](https://github.com/wrong-nebula/sculta/blob/main/docs/explanation/architecture.md) · [BENCHMARKS.md](https://github.com/wrong-nebula/sculta/blob/main/docs/BENCHMARKS.md) · [ROADMAP.md](https://github.com/wrong-nebula/sculta/blob/main/ROADMAP.md) · [CONTRIBUTING.md](https://github.com/wrong-nebula/sculta/blob/main/CONTRIBUTING.md) · [SECURITY.md](https://github.com/wrong-nebula/sculta/blob/main/SECURITY.md) · [CLI 레퍼런스](https://github.com/wrong-nebula/sculta/blob/main/docs/reference/cli.md) · [MCP·JS·HTTP API](https://github.com/wrong-nebula/sculta/blob/main/docs/reference/apis.md) · [언어·단위·포맷](https://github.com/wrong-nebula/sculta/blob/main/docs/reference/language-and-formats.md) · [AI 에이전트 연결](https://github.com/wrong-nebula/sculta/blob/main/docs/how-to/connect-ai-agents.md) · [WASM 임베드](https://github.com/wrong-nebula/sculta/blob/main/docs/how-to/embed-wasm-js.md) · [HTTP 서버 배포](https://github.com/wrong-nebula/sculta/blob/main/docs/how-to/deploy-http-server.md) · [에이전트 설정 런북](https://github.com/wrong-nebula/sculta/blob/main/docs/agent-setup.md) · [스킬 SKILL.md](https://github.com/wrong-nebula/sculta/blob/main/skills/sculta/SKILL.md) · [AGENTS.md](https://github.com/wrong-nebula/sculta/blob/main/AGENTS.md) · [GBNF 문법](https://github.com/wrong-nebula/sculta/blob/main/grammar/sculta_pipe.gbnf)
- 릴리스: [v0.6.0](https://github.com/wrong-nebula/sculta/releases/tag/v0.6.0) · [v0.5.1](https://github.com/wrong-nebula/sculta/releases/tag/v0.5.1) · [v0.5.0](https://github.com/wrong-nebula/sculta/releases/tag/v0.5.0) · [v0.4.8](https://github.com/wrong-nebula/sculta/releases/tag/v0.4.8) · [v0.4.7](https://github.com/wrong-nebula/sculta/releases/tag/v0.4.7) · [v0.4.2(GPL 전환)](https://github.com/wrong-nebula/sculta/releases/tag/v0.4.2) · [전체 릴리스](https://github.com/wrong-nebula/sculta/releases) · [이슈 트래커](https://github.com/wrong-nebula/sculta/issues) · [비공개 취약점 신고](https://github.com/wrong-nebula/sculta/security/advisories/new)
- 관련 이슈: [#821 sculta.cc 악성 의심 신고](https://github.com/wrong-nebula/sculta/issues/821) · [#362 MIT 재허여 기여자 동의](https://github.com/wrong-nebula/sculta/issues/362) · [#12 바이너리 크기·1.2 MB 지적](https://github.com/wrong-nebula/sculta/issues/12)
- 관련 글: [오픈소스 추천 카테고리](/category/github-picks/) · [Agent Sprite Forge — 2D 게임 아트 에이전트 스킬](/agent-sprite-forge-2d-game-art-skills/) · [game-agent-skills — 게임 개발 스킬 24종](/game-agent-skills-24-skills-46-tools/) · [CoplayDev/unity-mcp — Unity MCP 브리지](/coplaydev-unity-mcp-bridge/) · [AI 미니게임 제작기](/ai-minigame-devlog-2026-12-29/) · [Rust 기초 #0](/rust-basics-syntax-00/) · [Rust 실전 #4 — tokio async](/rust-async-tokio-semaphore-04/) · [bytedance/deer-flow — SuperAgent 하네스](/bytedance-deer-flow-superagent-harness/) · [affaan-m/ECC — 에이전트 하네스 시스템](/affaan-m-ecc-agent-harness-system/) · [mattpocock/skills — 실제 엔지니어링용 에이전트 스킬](/mattpocock-skills-for-real-engineers/) · [Google OR-Tools — 최적화 툴킷](/google-or-tools-optimization-guide/) · [Thysrael/Horizon — 개인 AI 뉴스 레이더](/horizon-personal-ai-news-radar/)

> 기준: 저장소 메타데이터(별 41,342 · 포크 3,164 · 구독자 120 · `open_issues_count` 275 · 열린 이슈 86 · 열린 PR 0 · 이슈 누적 377 = 열린 86 + 닫힌 291 · 기여자 REST API 이름 있는 계정 46개·익명 포함 47개 · 생성 2026-12-03 03:09 KST · 최근 푸시 2026-12-29 13:18 KST · 기본 브랜치 `main` · `main` 누적 커밋 765개 · 최신 커밋 `7d8270e` 2026-12-29 13:05 KST · 릴리스 11개·태그 11개 · 최신 릴리스 `v0.6.0` 2026-12-29 02:24 KST · `v0.5.1` 2026-12-25 17:10 KST · `v0.5.0` 2026-12-24 13:35 KST · `v0.4.8` 2026-12-24 09:41 KST · `v0.4.7` 2026-12-14 17:53 KST · `v0.4.2` 2026-12-03 09:57 KST · 저장소 크기 41,205 KB · 파일 572개 · GitHub 언어 Rust 7,563,655 B + Python 1,277,876 B + TypeScript 186,661 B + JavaScript 177,680 B + Jupyter Notebook 23,447 B + Shell 3,035 B + PowerShell 2,218 B + Nix 2,171 B + Dockerfile 621 B + C 589 B · MIT · `main`은 `v0.6.0`보다 5커밋 앞섬 · 홈페이지 wrong.systems/sculta · 조회 2026-12-29 13:53 KST GitHub API 기준 · npm `sculta-3d@0.6.0` unpacked 3,441,821 B·파일 36개·지난주 다운로드 91,901회(12/21~12/27) · 실제 실행: 리눅스 x86_64 musl v0.6.0, SHA-256 일치 확인, README 플랜지 예제 3.01 ms·V=328 F=672·WT=ok NM=0 B=0 g=5 vol=2.576). OpenGraph 카드(Contributors 50 · Used by 6 · Stars 41k · Forks 3k · “1.2 MB”)는 스냅샷으로, Contributors·”1.2 MB” 문구는 실측과 차이가 있습니다.
