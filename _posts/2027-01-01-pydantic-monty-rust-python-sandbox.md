---
layout: post
title: "[오픈소스 추천] pydantic/monty — AI가 쓴 코드를 1ms 만에 격리하는 Rust 제작 파이썬 샌드박스 (★ 10,550 · MIT · v1.7.0)"
description: "AI가 쓴 파이썬 코드를 1ms 만에 격리해 실행하는 Rust 기반 보안 샌드박스 pydantic/monty. 파일·환경변수·네트워크가 없는 언어 수준 격리 구조, 리소스 한도·스냅샷·타입 검사, Python 서브셋의 한계와 실측 결과까지 정리합니다."
date: 2027-01-01 12:50:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "파이썬샌드박스", "monty", "Rust", "AI에이전트", "코드실행"]
image:
  path: /images/monty-2027-01-01.png
  alt: "pydantic/monty 대표 이미지 — 크림색 배경의 파스텔 톤 아이소메트릭 일러스트. 가운데 둥근 받침 위에 투명한 유리 큐브 샌드박스가 놓여 있고, 그 안에는 귀여운 로봇과 짧은 초록빛 뱀이 작은 터미널 타일과 코드 블록 타일 옆에서 계산하고 있습니다. 큐브 왼쪽 슬롯 앞에는 바깥의 작은 AI 로봇이 빛나는 코드 타일을 쟁반에 얹어 건네고 있고, 오른쪽 원형 구멍에는 파이프 두 개가 호스트 도구 타일(폴더·키·톱니)이 놓인 받침과 연결되어 있습니다. 큐브 주위에는 금지 표시가 붙은 네트워크 구름, 저장 디스크, 방패 아이콘이 떠 있고, 받침 오른쪽 아래에는 게 모양 문양이 들어간 큰 톱니바퀴가 있습니다. 구름, 별, 반짝임, 작은 점들이 배경을 채웁니다(텍스트·로고 없음)"
permalink: /pydantic-monty-rust-python-sandbox/
---

AI 에이전트가 도구를 하나씩 호출하는 대신 **짧은 파이썬 프로그램을 직접 써서 실행**하는 '코드 모드(code mode)'가 빠르게 퍼지고 있습니다. Cloudflare의 code mode, Anthropic의 programmatic tool calling·code execution with MCP, Hugging Face의 smolagents가 모두 같은 방향이고, Monty의 문서도 " LLM은 도구 호출을 하나씩 하는 대신 도구를 부르는 짧은 프로그램을 쓰는 쪽이 더 빠르고 저렴하며 정확할 때가 많다"고 그 배경을 설명합니다. 문제는 그 프로그램을 **아무도 검토하지 않은 코드**라는 점입니다.

모델이 쓴 코드를 `exec()`로 그대로 돌리면 그 순간 코드는 서버의 파일·환경 변수·네트워크를 다 쓸 수 있습니다. 그래서 Docker 컨테이너나 원격 샌드박스 서비스를 붙이는데, 그러면 요청마다 컨테이너를 띄우고 지우는 지연과 비용이 따라옵니다. 컨테이너 하나를 새로 띄우는 데만 195ms, 명령 10개를 돌리는 에이전트 한 번이면 900ms가 됩니다.

[pydantic/monty](https://github.com/pydantic/monty)는 그 사이를 노린 오픈소스입니다. 저장소 한 줄 설명은 이렇습니다 — **"A secure Python sandbox, written in Rust, for code written by AI."** Pydantic 팀(Pydantic AI, Pydantic Logfire를 만드는 회사)이 공개했고, **컨테이너도 seccomp 필터도 VM도 없이** 인터프리터 자체가 호스트를 만지는 연산을 아예 구현하지 않는 **언어 수준 샌드박스**입니다. 파일시스템·환경 변수·네트워크가 샌드박스 안에 존재하지 않고, 호스트에는 내가 넘겨준 함수와 마운트를 통해서만 닿습니다.

2027년 1월 1일 13시 기준, 별은 **10,550개**, 포크는 **638개**입니다. 이 글에서는 GitHub API로 메타데이터·이슈·PR·릴리스·언어 비율을 조회하고, README와 `docs/`의 보안 모델(`security/architecture.md`·`security/threat-model.md`), 리소스 한도, Python 서브셋 제한, 대안 비교, 스냅샷, 타입 검사 문서를 직접 읽었습니다. 여기에 더해 **이 작업 환경(Linux x86_64, Python 3.12.16)에 `pydantic-monty==1.7.0`을 실제로 설치해 샌드박스의 차단 동작·리소스 한도·스냅샷 복원·타입 검사·마운트를 실측**했습니다.

> **이미지 안내**: 맨 위 대표 이미지는 이 글을 위해 새로 만든 AI 개념 일러스트(1344×756, 텍스트·로고 없음)입니다. 실제 앱 화면이나 공식 로고가 아닙니다. 공식 문서는 [pydantic.dev/docs/monty](https://pydantic.dev/docs/monty/)에서 볼 수 있습니다.

> **검증 범위 안내**: 2027-01-01 12:55~13:05 KST에 GitHub API(`repos/pydantic/monty`, releases, tags, languages, contributors, commits, check-runs, issues, security-advisories, branches), PyPI(`pydantic-monty`·`pydantic-monty-client`·`pydantic-monty-runtime`), npm registry, crates.io, pypistats, npm 다운로드 API를 조회했습니다. 실측은 Python 3.12.16 가상환경에 `pip install pydantic-monty==1.7.0`을 설치해 진행했습니다. **Node.js·Rust 바인딩, 브라우저 WebAssembly 빌드, Pydantic Logfire의 유료 'Agent Sandboxes', 실제 공격 코드를 이용한 탈출 시도는 실행하지 못했습니다**(이유는 아래 "직접 확인한 것" 절에 적었습니다). 수치는 모두 조회 시점 스냅샷입니다.

## 3줄 핵심 요약

- **AI 코드용 경량 파이썬 샌드박스**: ★ **10,550** · 포크 **638** · 구독자 **44** · `open_issues_count` **397** = **열린 이슈 120 + 열린 PR 277** · 라이선스 **MIT** · 최신 안정 **`v1.7.0`**(2026-11-24 23:37 KST) · 프리릴리스 **`v1.8.0-beta.4`**(2026-12-18 19:44 KST) · 주 언어 **Rust 69.8% + Python 25.8% + TypeScript 4.2%** · 저장소 생성 **2023-05-28**, 첫 커밋 **2023-05-06**, 첫 릴리스 **`v0.0.1` 2026-01-27** · `main` 커밋 **1,248개** · 기여자 **103명**.
- **Docker·exec() 대신 '언어 수준 격리'**: 컨테이너·seccomp·VM이 없고, 바이트코드 VM에 파일·환경 변수·네트워크를 만지는 연산 자체가 없습니다. 호스트에는 **호스트 함수(`external_lookup`) · 호스트 객체(`ClassInstance`/`ClassType`) · 마운트와 `os` 콜백(`MountDir`/`OSAccess`)** 세 통로로만 닿고, 모두 옵트인입니다. 세션 하나는 작업자(`monty`) **서브프로세스**에서 돌고, 새 샌드박스는 풀에서 꺼내 **1ms 안에** 시작합니다(문서 기준 0.80ms, 통합 1.20ms).
- **실측으로 확인한 차단과 한도**: Python 3.12.16 + `pydantic-monty 1.7.0`에서 `open('/etc/passwd')` → `PermissionError`, `import socket` → `ModuleNotFoundError`, `__import__('os')` → `NameError`, `'x' * 10**12` → `MemoryError`, `while True: pass`(1초 한도) → `TimeoutError`를 확인했습니다. 풀→체크아웃→`1+1` 중앙값은 **0.458ms**, 세션 한 개를 `dump()`한 **1,024바이트**를 새 풀에서 복원해 변수 상태(`x = 40`)가 유지되는 것도 확인했습니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [pydantic/monty](https://github.com/pydantic/monty) · 기본 브랜치 `main` · **2023-05-28 20:13 KST** 생성(2023-05-28 11:13 UTC) · 조직 [pydantic](https://github.com/pydantic) · 첫 커밋 `35cd1dc`("basic parsing", **2023-05-06 20:49 KST**) · 홈페이지 [pydantic.dev/docs/monty](https://pydantic.dev/docs/monty/)(302 → `/docs/monty/get-started/`, HTTP 200) · GitHub 주제 **4개**(`python`·`rust`·`sandbox`·`sandboxing`) · 저장소 크기 **32,187 KB** |
| 별 · 포크 · 이슈 | ★ **10,550** · 포크 **638** · 구독자 **44** · `open_issues_count` **397** = **열린 이슈 120 + 열린 PR 277** · **닫힌 이슈 164** · 닫힌 PR **1,225** — 2027-01-01 12:55 KST GitHub API·Search API 조회 · 공개된 보안 권고 **0건** |
| 릴리스 · 커밋 | 릴리스 **44개** · 태그 **46개** · 첫 릴리스 **`v0.0.1` 2026-01-27 23:58 KST** · 최신 안정 **`v1.7.0` 2026-11-24 23:37 KST** · 최신 프리릴리스 **`v1.8.0-beta.4` 2026-12-18 19:44 KST** · 브랜치 **105개** · `main` 커밋 **1,248개** · 최신 커밋 **`14ddf4b`**("Resolve `from __future__` imports in the type checker (#1784)", 2026-12-28 03:28 KST) · `pushed_at` 2026-12-28 23:54 KST · 최신 커밋 CI 체크 **98개 중 93 success·5 skipped** |
| 기여자 | REST API 기여자 **103명**(익명 제외) · 릴리스 노트에 Pydantic 창립자 `samuelcolvin`, PyO3 메인테이너 `davidhewitt`, `tomhoule`·`jaheba` 등이 PR 작성자·릴리스 담당으로 이름을 올립니다 · 커뮤니티 바인딩 [gomonty](https://github.com/ewhauser/gomonty/)(Go), [dart_monty](https://github.com/runyaga/dart_monty)(Dart/Flutter) |
| 언어 · 라이선스 | **Rust 69.8%**(13,158,073 B) · **Python 25.8%**(4,871,667 B) · **TypeScript 4.2%**(790,644 B) · Makefile 0.1% · JavaScript 0.1% · Shell 0.03%, 합계 약 **18.86 MB** · **MIT**(`LICENSE`, 1,100 B, "Copyright (c) Pydantic Services Inc. 2026 to present") · npm 패키지의 라이선스 표기는 `MIT AND Python-2.0.1 AND Apache-2.0`(벤더링한 CPython 소스 포함) |
| 패키지 | PyPI [`pydantic-monty`](https://pypi.org/project/pydantic-monty/) **1.7.0**(안정, 2026-11-25 00:39 KST) / `1.8.0b4`(프리, 2026-12-18) · npm [`@pydantic/monty`](https://www.npmjs.com/package/@pydantic/monty) latest **1.7.0**, next **1.8.0-beta.4** · crates.io [`monty`](https://crates.io/crates/monty)·[`monty-pool`](https://crates.io/crates/monty-pool) 최신 안정 **1.7.0**, 최신 **1.8.0-beta.4** — 세 배포처가 같은 버전 번호를 씁니다 |
| 다운로드 규모 | PyPI `pydantic-monty` 최근 30일 **9,086,674**(pypistats 2027-01-01: 하루 223,680·일주일 1,737,043) · `pydantic-monty-client` 최근 30일 9,408,891 · npm `@pydantic/monty` 최근 30일(12-01~12-30) **1,007,118** · crates.io 누적 `monty` **479,065**·`monty-pool` **520,387** |
| 실행 형태 | Python **3.11+** 메타패키지(`pydantic-monty` = `pydantic-monty-client` + `pydantic-monty-runtime`) · Node **>= 22.18** 바인딩(플랫폼별 선택 패키지 7종) · Rust 크레이트(`monty` 인프로세스 / `monty-pool` 서브프로세스 풀) · CLI `monty`(REPL·파일·`-c`·`--mount`·`--type-check`) · 브라우저 Web Worker·Node `worker_threads`용 WebAssembly 빌드 · 유료 호스팅 **Agent Sandboxes**(Pydantic Logfire, 베타) |
| 공식 문서 | [README](https://github.com/pydantic/monty/blob/main/README.md) · [시작하기](https://pydantic.dev/docs/monty/get-started/) · [보안 모델](https://pydantic.dev/docs/monty/concepts/security/) · [위협 모델](https://github.com/pydantic/monty/blob/main/docs/security/threat-model.md) · [리소스 한도](https://pydantic.dev/docs/monty/concepts/resource-limits/) · [Python 서브셋·제한](https://pydantic.dev/docs/monty/limitations/) · [대안 비교](https://pydantic.dev/docs/monty/reference/alternatives/) · [스냅샷](https://pydantic.dev/docs/monty/concepts/snapshots/) · [타입 검사](https://github.com/pydantic/monty/blob/main/docs/type-checking.md) · [CLI](https://github.com/pydantic/monty/blob/main/docs/cli.md) · [Agent Sandboxes](https://pydantic.dev/docs/monty/server/) |

> **숫자 이야기 1 — `open_issues_count` 397은 이슈가 아니라 대부분 PR이다**: GitHub은 PR도 이슈로 셉니다. 실제로 나눠 보면 **열린 이슈 120개 + 열린 PR 277개**이고, 지금까지 **닫힌 이슈 164개·닫힌 PR 1,225개**가 처리됐습니다. PR이 이슈보다 훨씬 많은, 전형적인 "PR로 개발하는" 저장소입니다.
>
> **숫자 이야기 2 — 저장소는 2023년에 태어났고, 첫 릴리스는 2026년 1월이다**: 저장소 생성은 2023-05-28이지만 첫 커밋은 그보다 앞선 **2023-05-06 "basic parsing"** 입니다. 이름 있는 릴리스 `v0.0.1`은 **2026-01-27**에야 나왔습니다. 파서부터 하나씩 쌓아 만든 3년짜리 프로젝트라는 뜻이고, 지금의 1.x대로는 2026년 하반기에 왔습니다(PyPI 1.0.0은 2026-09-25 등록).
>
> **숫자 이야기 3 — 안정판은 1.7.0, 1.8은 아직 베타다**: GitHub·PyPI·npm·crates.io 모두 최신 안정을 `1.7.0`으로, 최신 프리릴리스를 `1.8.0-beta.4`(PyPI `1.8.0b4`)로 표기합니다. 1.8 베타에서는 `io` 모듈(StringIO·BytesIO), `errno` 모듈, 제너레이터 함수와 `yield from`, 패키지 상대 임포트, `textwrap` 벤더링, `object()` 등이 추가됐습니다.
>
> **숫자 이야기 4 — 태그는 46개, 릴리스는 44개**: 차이 나는 두 태그는 **`v1.0.1`** 과 **`v1.8.0-beta.1`** 입니다. 1.8.0-beta.2 릴리스 노트는 "v1.8.0-beta.1은 버전 번호 실수로 푸시되지 않았다"고 적고, PyPI에도 `1.8.0b1`·`1.0.1`은 없습니다. 버전 번호를 건너뛴 흔적입니다.
>
> **숫자 이야기 5 — 다운로드 수가 이미 상당하다**: pypistats 기준 `pydantic-monty` 최근 30일 다운로드가 **908만 회**이고, npm `@pydantic/monty`는 최근 한 달에 **100만 회** 넘게 받아졌습니다. Pydantic AI의 Code Mode가 Monty를 돌린다는 점, 1.7.0의 클라이언트 바이너리 휠이 12개 OS·아키텍처 조합으로 배포된다는 점을 감안해도 큰 숫자입니다(다운로드 수의 구체적 출처는 API로 확인할 수 없습니다).

## 프로젝트 소개 — 무엇을 하는가

Monty는 **"모델이 쓴 파이썬 코드를 안전하게 돌리는 곳"** 입니다. README가 스스로 소개하는 모습은 이렇습니다.

- **두 가지 형태**: 저장소 문서는 "OSS Monty — 패키지로 설치하는 MIT 라이선스 파이썬 샌드박스"와 "Agent Sandboxes — 같은 샌드박스를 Pydantic Logfire에서 호스팅하는 상품"으로 나눕니다. 이 글의 초점은 MIT 오픈소스인 **OSS Monty**입니다.
- **핵심 약속**: "컨테이너 기반 샌드박스의 지연·복잡도·비용을 피한다." 새 샌드박스는 이미 돌고 있는 풀에서 꺼내 **1ms 미만**, 샌드박스 서비스(약 1500ms)와 비교됩니다.
- **닿을 수 있는 것**: "파일시스템·환경 변수·네트워크는 샌드박스 안에 존재하지 않습니다. 호스트에는 넘겨준 함수와 마운트를 통해서만 닿습니다."
- **Pydantic 제품군의 일부**: [Pydantic AI](https://github.com/pydantic/pydantic-ai)(타입 안전 에이전트 프레임워크)의 **Code Mode**가 Monty를 실제로 돌리고, [Pydantic Logfire](https://pydantic.dev/logfire)(관측성)와 Logfire AI Gateway가 같은 스택을 이룹니다.
- **만든 계보**: 첫 커밋이 "basic parsing"인 Rust 파이썬 파서 실험에서 출발해(초기에는 `rustpython-parser`를 쓰다가 다른 파서로 옮긴 흔적이 첫 커밋 이력에 남아 있습니다) 2026년 1월 `v0.0.1`을 냈습니다.

README의 대표 예제는 모델이 "초콜릿 바 하나로 전구를 몇 시간 켤 수 있나"를 계산하는 코드를 써서 넘기는 상황입니다.

```python
from pydantic_monty import Monty

code = """
kcal = nutrition('chocolate bar')['kcal']
hours = kcal * 4184 / (bulb_watts * 3600)
print(f'a chocolate bar powers a {bulb_watts} W bulb for {hours:.1f} hours')
"""

with Monty() as pool:
    with pool.checkout() as session:
        session.feed_run(
            code,
            inputs={'bulb_watts': 10},
            external_lookup={'nutrition': lambda food: {'kcal': 230}},
        )
        #> a chocolate bar powers a 10 W bulb for 26.7 hours
```

`nutrition`은 **호스트에서** 돌고 샌드박스는 그 반환값만 봅니다. 샌드박스 안에는 계산 말고 아무것도 없고, 바깥세상에 닿을 통로는 내가 넘긴 `nutrition` 하나뿐입니다. 이 환경에서 같은 예제를 그대로 실행해 출력 `a chocolate bar powers a 10 W bulb for 26.7 hours`와 반환값 `26.73111111111`을 확인했습니다.

## 왜 Docker도 exec()도 아닌 '언어 수준 샌드박스'인가

문서의 "대안 비교" 페이지는 흔히 나오는 선택지를 하나씩 짚고 왜 Monty를 만들었는지 적습니다. 핵심은 **"모델이 쓴 코드를 요청마다, 아무것도 곁들이지 않고 돌릴 곳"** 이었다는 것입니다.

| 기술 | 언어 완성도 | 보안 | 실행 위치 | 새 샌드박스 | 라이선스·비용 | 설치 난이도 | 파일 마운트 | 스냅샷 |
| :--- | :--- | :--- | :--- | ---: | :--- | :--- | :--- | :--- |
| **OSS Monty** | 부분(Python 서브셋) | 엄격(언어 수준) | 로컬 | **0.8ms**, 새 풀 5ms | 무료·MIT | 쉬움 | 쉬움 | 인터프리터, 킬로바이트 |
| Agent Sandboxes | 부분 | 엄격 | 원격 | 24ms | 유료 | 쉬움 | 볼륨 | 인터프리터, 킬로바이트 |
| Docker | 전체 | 양호 | 로컬 | 195ms | 무료·OSS | 중간 | 쉬움 | CRIU 이미지(실험적) |
| Pyodide | 전체 | 취약 | 로컬 | 2700ms | 무료·OSS | 중간 | 쉬움 | 없음 |
| starlark-rust | 매우 제한 | 양호 | 로컬 | 1.3ms | 무료·OSS | 쉬움 | 없음 | 없음 |
| WASI / wasmtime | 부분(거의 전체) | 엄격 | 로컬 | 16ms | 무료·OSS | 중간 | 쉬움 | 없음 |
| 샌드박스 서비스 | 전체 | 엄격 | 원격 | 1500ms | 유료 | 중간 | 어려움 | VM 메모리 이미지, 수백 MB |
| `exec()`·그냥 파이썬 | 전체 | 없음 | 로컬 | 0.1ms | 무료·OSS | 쉬움 | 쉬움(위험) | 없음 |

### 문서가 잰 지연 시간 — 표로 비교하면

| 샌드박스 | 새 샌드박스 | 에이전트 실행(명령 10개) | 합계 | 실행 위치 |
| :--- | ---: | ---: | ---: | :--- |
| **OSS Monty(풀 이미 열림)** | **0.80 ms** | **0.40 ms** | **1.20 ms** | 로컬 |
| OSS Monty(새 풀) | 5 ms | 0.4 ms | 5 ms | 로컬 |
| Agent Sandboxes(예열된 클라이언트 풀) | 24 ms | 125 ms | 150 ms | 원격 |
| WASI / wasmtime(미리 컴파일한 CPython) | 16 ms | 180 ms | 200 ms | 로컬 |
| Docker(컨테이너 실행 중, `docker exec`) | 195 ms | 700 ms | 900 ms | 로컬 |
| 샌드박스 서비스(Daytona 샌드박스 기존 것) | 1500 ms | 400 ms | 1900 ms | 원격 |
| Pyodide(Deno 샌드박스 실행 중) | 2700 ms | 35 ms | 2700 ms | 로컬 |

- **측정 조건을 먼저 봐야 합니다**: 문서에 따르면 대부분은 **2026-09-03**에 Apple M3 Max(96 GB, macOS 26.5.2)에서 CPython 3.14.7로, 새 샌드박스당 한 번씩 잰 값입니다. OSS Monty의 새 샌드박스 0.77ms는 **2026-09-24**에 `pydantic-monty 1.0.0b3`으로 20회 중앙값이고, 새 풀 4.5ms는 `0.0.21`로 7회 중앙값입니다. Agent Sandboxes는 2026-11-25에 GCP `us-east4-a`에서 Logfire 미국 리전까지의 네트워크 왕복을 포함한 15개 세션 중앙값입니다.
- **공정한 비교를 위해 "리플레이" 규칙을 씁니다**: Monty는 세션이 유지돼 명령 10개가 각각 `feed_run` 한 번이지만, 세션이 없는 경쟁자들은 n번째 명령이 1~n번 명령을 다시 실행합니다. 이 규칙은 스크립트(`scripts/startup_performance.py`)에 공개돼 있습니다.
- **Docker도 "로컬"입니다**: 문서는 Docker를 "애플리케이션 호스트에서 도는 데몬"으로 보고, 데몬을 다른 머신·Kubernetes에 두면 그때부터 직접 운영하는 샌드박스 서비스가 된다고 적습니다.
- **스냅샷이 진짜 차이입니다**: Monty는 인터프리터 수준에서 실행 상태를 직렬화합니다. 문서는 "스냅샷이란 코드를 실행 중간에 멈춰 상태를 직렬화하고, 나중에 다른 곳에서, 혹은 여러 번 재개하는 것"이라며 "인터프리터 수준에서 이걸 할 수 있는 건 그렇게 설계된 인터프리터뿐"이라고 말합니다. 반면 마이크로VM의 메모리 스냅샷은 수백 MB, 수백 ms 이상이고 호스트 CPU·커널에 묶입니다. 실측에서 세션 하나(`x = 40` 상태)를 덤프한 크기는 **1,024바이트**였습니다.

### 대가: "Python 서브셋"이라는 조건

Monty의 트레이드오프는 분명합니다. **완전한 CPython이 아니라 모델이 의도를 표현하기에 충분한 만큼의 서브셋**입니다. 서드파티 패키지는 쓸 수 없고( `sys.path`도 site-packages도 없음), NumPy·pandas·requests가 필요한 작업은 Monty로 안 됩니다. 대신 "완전한 CPython에 가깝다"는 쪽은 WASI나 Pyodide이고, 문서는 그쪽이 설치 복잡도와 시작 지연(16ms~2700ms)에서 밀린다고 비교합니다. **"빠르고 가벼운 대신 서브셋"** 이 Monty가 고른 자리입니다.

## '보안'이 여기서 뜻하는 것 — 구조를 뜯어보면

### 컨테이너도 seccomp도 VM도 없다

보안 문서의 첫 문장은 이렇습니다 — **"Monty는 OS 수준 샌드박스가 아니라 언어 수준 샌드박스다. 컨테이너도, seccomp 필터도, 가상머신도 없다."** 격리는 인터프리터에서 나옵니다. 샌드박스 코드가 호스트를 만지는 연산을 표현할 수 없도록, **인터프리터가 그런 연산을 아예 구현하지 않았습니다.** 문서가 강조하는 표현은 "차단된 것이 아니라, 바이트코드 VM에 그 기능(capability)이 존재하지 않는다"입니다.

- **주변 권한(ambient authority)이 없습니다**: 마운트도 호스트 함수도 설정하지 않으면 샌드박스는 파일을 읽지도, 환경 변수를 보지도, 소켓을 열지도, 프로세스를 띄우지도 못합니다. 예외는 시계와 OS 엔트로피뿐인데, 그것도 바꾸거나 끌 수 있습니다.
- **인터프리터는 파일 I/O를 전혀 하지 않습니다**: 하고 싶으면 "하고 싶은 연산"을 설명하고 서스펜드하면 호스트 구성요소가 결정합니다. 파일시스템 코드는 `monty-fs`라는 별도 크레이트에 있습니다.
- **FFI도 C 의존성도 없습니다**: 네이티브 코드를 부를 방법이 없습니다.

### 호스트로 나가는 통로는 세 가지(모두 옵트인)

| 통로 | API | 무엇을 여나 | 안전하게 쓰는 법 |
| :--- | :--- | :--- | :--- |
| 호스트 함수 | `external_lookup` | 샌드박스가 모르는 이름을 호출하면 실행이 멈추고 **내 코드**가 호스트에서 돌아 결과를 돌려줌 | 인자를 믿지 말고 검증. 경로·URL을 받는 함수는 사실상 파일·네트워크 원시 연산 |
| 호스트 객체·클래스 | `ClassInstance`·`ClassType` | 호스트 객체의 메서드·속성·생성자를 허용 목록으로 노출 | `eager_attrs`·`lazy_attrs`·`allowed_methods` 기본값은 **없음**, `init` 기본값은 **False**. `'all'`도 밑줄로 시작하는 이름은 건너뜀 |
| 마운트·`os` 콜백 | `MountDir`·`OSAccess`·`AbstractOS`, `external_modules` | 호스트 디렉터리를 가상 경로에 마운트, `os.getenv`·`os.environ`·`os.urandom`·나머지 `pathlib` 연산은 콜백이 처리 | 마운트마다 `cap_std::fs::Dir` 디스크립터를 한 번 열고 모든 연산이 그 기준으로 상대 실행. `..`·심링크로 빠져나갈 수 없음. `/tmp`·`/etc`·`/proc`·`~`는 마운트하기 전엔 닿지 못함 |

- **호스트 모듈**: `checkout(external_modules=...)`로 세션 코드가 `import`할 이름을 고르는 매핑입니다. 바인딩은 그 매핑에서만 답하고 **호스트의 실제 `import` 시스템은 절대 건드리지 않습니다.** 매핑에 없는 모듈은 작업 디렉터리의 `name/__init__.py`나 `name.py`를 마운트 안에서 찾아 샌드박스 코드로 실행합니다(그래서 파일 임포트도 샌드박스 권한을 넘지 못합니다).
- **마운트 격리는 "검사"가 아니라 "구조"입니다**: 문서 표현으로 "심볼릭 링크나 도중에 바뀐 디렉터리도 마운트 밖으로 나갈 수 없다. 해석 단계 자체가 밖으로 나갈 수 없기 때문". 절대 경로 심링크는 읽기 전용·읽기-쓰기 마운트에서 거부되고, overlay 마운트는 심링크 자체를 거부합니다.
- **시계·난수·잠자기도 권한입니다**: 모든 세션은 기본으로 UTC 시스템 시계를 읽고 작업자 OS 엔트로피로 `random`을 시드합니다. `os_policy`로 시각을 고정(`datetime(2026,1,1,9,30)` 등)하거나, `'call_host'`로 호스트에 위임하거나, 타임존을 정할 수 있습니다. `os.urandom()`은 `max_urandom_bytes`(기본 1 MiB) 상한이 붙고, `time.sleep`은 한 번에 `sleep_system_max`(기본 10초)로 잘리고 `max_total_sleep_secs`로 총량이 제한됩니다.

### 작업자(worker) 서브프로세스 격리

Python·JavaScript의 로컬 풀은 **모든 세션을 `monty` 작업자 서브프로세스에서** 돌립니다. 작업자가 패닉·중단으로 죽어도 호스트는 살아남고, 풀이 죽은 작업자를 버리고 새 작업자를 띄운 뒤 해당 호출은 `MontyCrashedError`로 실패시킵니다.

- **작업자는 빈 환경으로 시작합니다**(Windows는 `SystemRoot`만 유지). 호스트 비밀값이 작업자 메모리에 처음부터 없습니다.
- **클라이언트는 작업자가 보내는 모든 프레임을 믿지 않는 입력으로 취급합니다.** 디코딩이 값을 검증하고 버퍼를 키우기 전에 할당 예산을 지키며, 프로토콜을 어기는 작업자는 버려집니다.
- **작업자는 재사용됩니다.** 기본적으로 **체크아웃 1,000회마다** 교체되니, 서로를 믿지 않는 호출자가 있다면 `max_checkouts_per_worker=1`로 세션마다 새 작업자를 쓰라고 안내합니다.
- **WebAssembly 빌드는 서브프로세스가 아닙니다**: 브라우저 Web Worker나 Node `worker_threads`에서 도는데, JS 엔진 크래시나 프로세스 전체 OOM은 호스트에 영향을 줄 수 있어 메모리·크래시 격리가 더 약합니다.

### 보장이 약해지는 곳 — 위협 모델이 밝힌 한계

- **내 콜백**: 호스트 함수, `ClassInstance`/`ClassType`으로 노출한 메서드, `os` 콜백, `CallbackFile`은 모두 **호스트 프로세스 권한**으로 돕니다. 문서는 "Monty는 넘겨준 것 외에는 닿지 못한다는 것만 보장한다. 넘겨준 것이 안전하다는 것은 보장하지 않는다"고 못 박습니다. `MemoryFile` 기반 `OSAccess`는 완전히 샌드박스지만 `CallbackFile`은 내 콜백만큼만 안전합니다.
- **인프로세스 실행**: Rust `monty` 크레이트는 호출한 프로세스 안에서 인터프리터를 돌립니다. 언어 수준 샌드박스는 유지되지만 크래시 격리는 없습니다. Python·JavaScript API는 인프로세스 실행 모드를 아예 제공하지 않습니다. `monty` CLI도 abort·OOM·타임아웃에 대한 보장이 없습니다.
- **원격 작업자**: `AsyncMontyRemote`·`MontyRemote`·`PoolConfig::remote`는 gRPC로 원격 작업자에 닿습니다. 문서는 "**원격 피어가 Monty 샌드박스일 필요조차 없다. 샌드박스 없는 진짜 CPython일 수 있다**"며 이 문서의 보장은 그 경계를 넘어가지 않는다고 적습니다.
- **작업자 바이너리를 고정하라**: 작업자 바이너리는 명시 경로 → `MONTY_BIN` → 번들된 플랫폼 패키지 → `PATH` 순으로 찾습니다. 신뢰할 수 없는 코드를 돌린다면 `PATH`에 맡기지 말고 `binary_path`로 명시하라고 안내합니다.
- **스냅샷은 인증되지 않습니다**: 스냅샷은 **신뢰하는 호환 생산자가 만든, 변조되지 않은 결과물**이어야 합니다. Monty는 스냅샷을 인증하지 않으며, 잘못된 스냅샷은 잘못된 결과·패닉·프로세스 종료·무한 실행까지 갈 수 있습니다. "같이 넘어온 체크섬은 인증이 아니다"라고 적습니다. 신뢰할 수 있는 저장소에 두거나 MAC·서명을 먼저 검증해야 합니다.
- **가장 보안에 민감한 두 곳**: `crates/monty/src/heap/`(힙 아레나·프리리스트·참조 카운팅)와 `crates/monty-fs/src/mount_table.rs`(마운트 경계)입니다. 저장소에는 이 둘을 검토하기 위한 `review-security` 스킬이 `.agents/skills/` 아래 따로 있습니다.

### 취약점으로 인정하는 범위

`docs/security/threat-model.md`는 "문서화된 보안 경계를 현실적인 공격자가 깨는 것"만 취약점으로 봅니다. **샌드박스 탈출**(마운트 밖 접근, 호스트 객체 정책 위반, 스냅샷 복원으로 권한 밖 도달), **호스트 측 크래시·자원 고갈**, **작업자 메시지 악용**, **정보 노출**, **원격 전송 인증서 오류**가 그 목록이고, "공격자가 Monty가 신뢰하는 것(내 마운트·콜백·변조한 스냅샷·다른 원격 서버)을 통제해야 하는 보고"는 무효로 봅니다. 작업자 안에서만 끝나는 크래시·한도 초과는 취약점이 아니라 버그(공개 이슈)입니다.

- **지원 버전은 최신 릴리스뿐**입니다. 고치면 새 릴리스로 내보내고 백포트하지 않습니다.
- 보안 권고는 GitHub security advisory로 공개되고 **Pydantic의 CVE 번호부여기관(CNA)이 CVE를 부여**합니다. 2027-01-01 조회 시점에 공개된 권고는 **0건**입니다.

## Python 서브셋 — 무엇이 되고 무엇이 안 되나

문서는 "Monty는 샌드박스이지 완전성을 목표로 한 파이썬 구현이 아니다"라고 시작합니다. 구현한 것은 **CPython(메인 문서 기준 3.15)과 똑같이 동작하도록** 하고, 다른 부분은 모듈·내장 함수·구문별로 전부 문서(`docs/limitations/`)에 적어 둡니다. 실측으로 확인한 것들을 문서와 함께 정리합니다.

### 되는 것(문서 기준 요약)

- `def`·`async def`·중첩 함수·클로저·`lambda`, 제너레이터 함수와 `yield`·`yield from`·`send()`
- 간단한 클래스(인스턴스 메서드, `__init__`, `__repr__`/`__str__`, 비교·해시·이터레이션 등의 던더, 프로퍼티·`classmethod`·`staticmethod`, 다중 상속, 인자 없는 `super()`), `@dataclass`(단 `eq=`·`frozen=` 옵션과 `field()`만, `fields()`·`asdict()`는 없음)
- 리스트·딕셔너리·집합 컴프리헨션, `try/except/else/finally`, `match`(PEP 634 패턴 전부), f-문자열(디버그 `=` 형식 포함)·`str.format()`, `with`
- `async`/`await`와 `asyncio.run`·`gather`·`create_task`·`wait`·`sleep`(샌드박스 안에 이벤트 루프는 없고 이 이름들만 있음)
- `import`, `from ... import`, `from m import *`, 파일 패키지의 상대 임포트, `lazy import`
- `eval`·`exec`(소스 텍스트만), `locals()`

**파싱 시점에 거부**되는 것(실행 전 `NotImplementedError`): async 제너레이터, `try*`/`except*` 예외 그룹, PEP 695 `type` 별칭, `async with`·`async for`·비동기 컴프리헨션, t-strings, 컴프리헨션 결과식의 언패킹.

**다른 방식으로 빠진 것**: 사용자 정의 예외 클래스와 내장 타입 서브클래스(클래스는 파이썬 클래스와 `object`만 상속), `compile`·`globals`·`__import__`(셋 다 `NameError`), 3.15의 `frozendict`·`sentinel`, **서드파티 패키지 전부**(`sys.path`도 site-packages도 없음).

### 표준 라이브러리 — 51개 모듈, 없는 것도 분명

문서의 모듈 표를 세면 **51개 모듈**입니다(그중 `pydantic` 서브셋은 Monty가 네이티브로 구현한 것). `asyncio`·`base64`·`collections`·`csv`·`dataclasses`·`datetime`·`decimal`·`functools`·`hashlib`·`io`·`itertools`·`json`·`math`·`os`·`os.path`·`pathlib`·`random`·`re`·`statistics`·`string`·`sys`·`time`·`tomllib`·`types`·`typing`·`unicodedata` 등이 있고, `colorsys`·`difflib`·`fnmatch`·`heapq`·`html`·`shlex`·`textwrap`·`token` 등은 CPython 소스를 벤더링해 돌립니다.

**눈에 띄게 없는 것**: `enum`, `contextlib`, `struct`, `inspect`, `logging`, `traceback`, `uuid`, `urllib`. 그리고 **`socket`, `subprocess`, `multiprocessing`, `threading`, `ctypes`는 설계상 의도적으로 없습니다** — 샌드박스를 깨뜨릴 모듈이니까요. 실측에서도 이 여덟 개는 모두 `ModuleNotFoundError`였습니다.

### CPython과 다르게 동작하는 것

- **`assert` 실패 메시지가 pytest 스타일**입니다(`assert 2 == 5` → `AssertionError: assert 2 == 5`). `checkout(assert_message_annotations=False)`로 끕니다.
- **`enumerate`·`zip`·`reversed`가 지연(lazy)이 아니라 즉시(eager)** 입니다. `enumerate(itertools.count())`는 한도가 걸릴 때까지 돕니다. `map`·`filter`는 지연입니다.
- **`re`는 CPython 엔진이 아니라 Rust의 `fancy-regex`** 가 받칩니다. `finditer`는 이터레이터가 아니라 리스트를 반환합니다(실측에서도 리스트가 나왔습니다).
- **`__getattr__` 계열은 조용히 무시**되고, 증강 할당은 제자리 던더 대신 이항 연산을 씁니다.
- **코덱은 UTF-8·ASCII·Latin-1·UTF-16·UTF-32만** 지원합니다.

### 타입 검사 — Astral의 `ty`를 같은 바이너리에 넣었습니다

문서에 따르면 Monty는 **Astral의 타입 검사기 `ty`를 같은 바이너리에 번들**해 두었고, 설치할 것이 더 없습니다. 기본값은 꺼짐이고 세션마다 `pool.checkout(type_check=True)`로 켭니다. 기준 타입 정의는 `monty-typeshed`(Monty 런타임 표면에 맞게 고친 typeshed 서브셋)이고, 검사기는 호스트 OS와 무관하게 `sys.platform == 'monty'`로 동작합니다.

실측에서 `pool.checkout(type_check=True)` 세션에 `1 + 'a'`를 넣자 실행 전에 **`error[unsupported-operator]: Unsupported + operation`** 진단이 나왔고, 같은 세션에서 정상 코드 `len([1,2,3]) + 1`은 4를 반환했습니다. 문서는 이 기능의 의미를 "LLM이 코드를 쓸 때 흔한 런타임 실패를 모델에게 그대로 돌려줄 수 있는 진단으로 바꾸는 것"이라고 설명합니다. Monty 서브셋에는 없는 API가 많으니 실무에서는 먼저 켜 보는 편이 좋습니다.

## 리소스 한도 — 메모리·시간·재귀·서스펜션

한도는 풀 체크아웃 때 세션마다 정합니다. `'x' * 10**12`처럼 터무니없는 할당은 **할당하기 전에** `MemoryError`로 거절합니다(README의 표현 그대로).

| 설정(Python) | 무엇을 제한하나 | 기본값 |
| :--- | :--- | :--- |
| `max_memory` | 작업자가 할당자에 요청한 세션 메모리(바이트) | **제한 없음** |
| `max_feed_duration_secs` | 피드(스니펫) 한 번의 **실행 시간** | **제한 없음** |
| `max_turn_duration_secs` | 호스트 왕복 사이 한 턴의 실행 시간 | **제한 없음** |
| `max_recursion_depth` | 파이썬 호출 중첩 | 1000 |
| `max_suspensions` | 세션당 호스트가 필요한 호출·이벤트 횟수 | 1000 |
| `max_total_sleep_secs` | 시스템 sleep 누적 시간 | **제한 없음** |
| `gc_interval` | 가비지 컬렉션 사이 할당 횟수 | 100,000 |

- **기본이 "제한 없음"이라는 점이 핵심입니다**: 문서는 "신뢰할 수 없는 코드에는 `request_timeout`과 기간 한도 중 하나 이상을 반드시 설정하라"고 적습니다. 로컬 풀의 `request_timeout` 기본값은 **마감 없음**이고, 원격 풀만 10초로 정해져 있습니다.
- **메모리 한도는 프로세스 RSS가 아니라 작업자가 할당자에 요청한 양**입니다. 할당자 밖 메모리(스레드 스택 등), 호스트 프로세스 메모리, 호스트 객체·콜백이 붙든 메모리는 포함하지 않습니다. 컨테이너 안에서 호스트와 작업자가 메모리를 같이 쓴다면 `max_processes`와 컨테이너 메모리 여유를 함께 계산하라고 안내합니다.
- **시간 한도는 벽시계가 아니라 실행 시간**입니다. 호스트 함수·OS 콜백·sleep를 기다리는 동안에는 멈춥니다. 대신 **세션 전체 수명에 대한 예산은 없습니다** — 피드마다 예산이 다시 시작하니 반복 호출되는 세션의 총량은 호스트가 직접 끊어야 합니다.
- **호스트 측 백스톱**: `request_timeout`은 턴 하나의 벽시계 마감이고, 한도에 도달한 작업자가 스스로 `TimeoutError`를 낼 시간을 주는 `feed_duration_limit_grace`·`turn_duration_limit_grace`가 기본 1초로 붙습니다. Linux에서는 벽시계 대신 CPU 실행 시계(`Monty(execution_clock='cpu', request_timeout=2)`)를 쓸 수 있고, 이 모드에는 유한한 `request_timeout`이 필요합니다.
- **한도가 터진 뒤에는 세션을 버리세요**: `MemoryError`·`TimeoutError`는 샌드박스 코드가 잡을 수 없고, 이후 힙 상태·참조 카운트에 대한 보장이 없습니다. 풀이 알아서 세션을 버려 주지 않습니다.
- **`max_suspensions`가 호스트 호출 폭주를 막습니다**: 거절된 호출을 반복하는 스니펫은 시간 예산이 멈춰 있는 동안 호출 횟수만 늘릴 수 있어서, 한도 초과 첫 호출에서 잡히지 않는 `RuntimeError`로 피드를 끝냅니다.

## 스냅샷·서스펜드 — 사람이 끼어드는 에이전트를 위해

문서는 이 기능을 Monty의 차별점으로 내세웁니다. "외부 함수 호출에서, 또는 REPL 스니펫이 끝날 때 세션 전체 상태를 바이트로 덤프"할 수 있어 **긴 외부 함수 호출과 사람이 중간에 끼어드는(human-in-the-loop) 흐름**이 값싸집니다.

실측으로 확인한 두 가지 모습은 이렇습니다.

```python
from pydantic_monty import Monty, FunctionSnapshot, MontyComplete

with Monty() as pool:
    with pool.checkout() as s:
        snap = s.feed_start("get_price('B2') * 2", external_lookup={'get_price': lambda sku: 12.0})
        # FunctionSnapshot  get_price  ('B2',)
        out = snap.resume({'return_value': 12.0})
        # MontyComplete 24.0

        s.feed_run('x = 40')
        blob = s.dump()      # 1,024 바이트
# 새 풀에서 복원
with Monty() as pool2:
    with pool2.checkout() as s2:
        s2.load_session(blob)
        s2.feed_run('x + 2')   # 42
```

- **두 종류의 스냅샷**: 피드 사이 상태는 `dump()` → `load_session()`(세션 덤프, 전역·함수·클래스·시간 예산), 피드 도중 서스펜션 지점은 `feed_start()`가 돌려주는 스냅샷 → `load_snapshot()`(멈춘 호출 스택까지 포함). 둘 다 불투명한 바이트이고, 잘못된 로더로 불러오면 오류가 납니다.
- **한 번 복원하거나, 여러 번 복원해 갈라치기**: 스냅샷을 여러 세션에 복원하면 같은 지점에서 작업을 팬아웃(fork)할 수 있습니다.
- **복원 세션은 복원한 체크아웃의 `os_policy`(시계·타임존·sleep·프로세스 시계·엔트로피)를 씁니다**. 스냅샷에 저장된 한도는 유지되지만 복원 체크아웃의 한도에 다시 상한이 걸립니다. 서스펜션 카운트는 복원 시 초기화됩니다.
- **보안 주의는 앞 절 그대로**: 스냅샷은 인증되지 않습니다. "신뢰하는 생산자의, 변조되지 않은 것"만 복원하세요.

## 어떻게 쓰는지 (설치부터 실행까지)

### 설치 — 세 배포처, 같은 버전

```bash
uv add pydantic-monty        # Python (또는 pip install pydantic-monty)
npm install @pydantic/monty  # JavaScript / TypeScript (Node >= 22.18)
cargo add monty-pool         # Rust — 서브프로세스 풀(신뢰할 수 없는 코드에는 이쪽 권장)
cargo add monty              # Rust — 인프로세스 인터프리터
```

- **Python 3.11 이상**이 필요합니다(1.7.0 릴리스 노트에 EOL인 Python 3.10 지원 제거가 들어왔습니다). `pydantic-monty`는 코드 없는 메타패키지이고, `pydantic-monty-client`(내가 import하는 `pydantic_monty` 모듈)와 `pydantic-monty-runtime`(작업자 서브프로세스가 실행하는 `monty` 바이너리)을 같은 버전으로 고정합니다.
- **바이너리 위치**: `Monty(binary_path=...)` → `MONTY_BIN` → 환경의 scripts 디렉터리 → `PATH` 순. **신뢰할 수 없는 코드를 돌린다면 `binary_path`를 명시**하라고 문서는 거듭 말합니다.
- **Rust**: README는 `cargo add monty`로 소개하지만, 보안 문서는 "Rust에서는 인프로세스 `monty` 크레이트보다 `monty-pool`을 진입점으로 권장"한다고 적습니다. 두 크레이트 모두 crates.io에 `1.7.0`(안정)·`1.8.0-beta.4`가 있습니다.

### Python — 풀, 체크아웃, 피드

```python
from pydantic_monty import Monty

with Monty() as pool:                    # 워커 프로세스들은 with에 들어갈 때 뜬다
    with pool.checkout() as session:     # 워커 하나를 REPL 세션 하나에 전용
        session.feed_run('x = 40')
        print(session.feed_run('x + 2')) #> 42 — 세션 상태는 피드 사이에 유지
```

- `inputs`는 코드가 읽을 값을 미리 바인딩하고, `external_lookup`은 이름을 읽을 때 지연 해석합니다(호출 가능한 항목은 호스트 함수가 됨).
- 세션 `with` 블록을 나가면 작업자는 풀로 돌아가고 상태는 사라집니다.
- **임포트 프렐루드**: 풀 세션은 흔한 모듈을 지연 임포트하는 상태로 시작해서 `import json`을 잊어도 돈다고 합니다. `pool.checkout(import_prelude=False)`로 끌 수 있습니다.
- **오가는 값**: `None`, `bool`, 임의 정밀도 `int`, `float`, `complex`, `str`, `bytes`, `list`, `tuple`, `dict`, `set`, `frozenset`, `datetime`·`date`·`timedelta`·`timezone`, `Decimal`(문자열 형태로 정확히), 네임드튜플, 예외 인스턴스, Monty가 모델링한 타입 객체가 양방향 변환됩니다.

### 한도와 정책을 함께 걸기

```python
limits = {
    'max_memory': 10_000_000,        # 10 MB
    'max_feed_duration_secs': 1.0,
    'max_recursion_depth': 100,
}
with Monty() as pool:
    with pool.checkout(limits=limits) as session:
        session.feed_run('x = [0] * 100_000_000')   # MontyRuntimeError: MemoryError
```

### 마운트로만 파일을 허용하기

```python
from pydantic_monty import Monty, MountDir

with Monty() as pool:
    with MountDir(host_path='/srv/data', virtual_path='/data', mode='read-only') as mount:
        with pool.checkout() as session:
            session.feed_run("open('/data/notes.txt').read()", mount=mount)
```

모드로 `read-only`·`read-write`·`overlay`(메모리 오버레이)를 고릅니다. CLI `--mount`는 `/host/path::/virtual/path::ro` 형식이고, 문서는 "**`rw`에서는 샌드박스가 쓴 파일이 호스트에 남아 나중에 당신의 도구가 실행할 수도 있다. `overlay`를 권한다**"고 경고합니다.

### 타입 검사 켜기

```python
with Monty() as pool:
    with pool.checkout(type_check=True) as session:
        session.feed_run("1 + 'a'")
        # MontyTypingError: error[unsupported-operator]: Unsupported `+` operation
```

### JavaScript / TypeScript

```ts
import { Monty } from '@pydantic/monty'

await using pool = await Monty.create()
await using session = await pool.checkout()
const result = await session.feedRun("get_price('B2') * 2", { externalLookup: { get_price: (sku: string) => 12.0 } })
```

- npm 패키지는 **Node 22.18 이상**을 요구하고, 플랫폼별 선택 패키지 7종(darwin x64·arm64, linux x64 gnu·musl, linux arm64 gnu·musl, win32 x64 msvc)을 옵션 의존성으로 둡니다. 브라우저에서는 Web Worker에서 도는 WebAssembly 빌드를 씁니다.
- 문서는 "React Native에서는 `@pydantic/monty/node`의 `MountDir`를 쓸 수 없다"처럼 플랫폼별 차이를 따로 적어 둡니다(자세한 것은 TypeScript 빠른 시작 참고).

### Rust

```rust
// monty-pool: 서브프로세스 풀 (신뢰할 수 없는 코드용 권장 진입점)
// monty: 인프로세스 인터프리터 — 크래시 격리 없음
```

Rust 쪽 API는 문서의 [Rust 빠른 시작](https://pydantic.dev/docs/monty/quickstart/rust/)과 [monty-pool API 문서](https://pydantic.dev/docs/monty/api/rust/monty-pool/)에 있습니다. 1.6.0 릴리스 노트는 "macOS 27 빌드가 로드되도록 Rust 1.98 요구"라고 적습니다.

### CLI — REPL, 파일, `-c`, 마운트

```bash
monty                       # 빈 대화형 REPL (monty v1.7.0 REPL. Type `exit` to exit.)
monty script.py             # 파일 실행
monty -c "print(6*7)"       # -> 42
monty -c "print(open('/etc/hostname').read())"   # OS function 'open' not implemented with standard execution
monty -m /srv/data::/data::ro -c "print(open('/data/a.txt').read())"   # 마운트해야만 읽힌다
monty -t script.py          # 타입 검사 먼저
```

실측에서 마운트 없이 CLI로 파일을 열면 `NotImplementedError: OS function 'open' not implemented with standard execution`이 났고, 마운트한 뒤에는 `mounted text`가 읽혔습니다. CLI에는 `subprocess` 하위 명령(프로토콜 워커)도 있지만 "손으로 부를 용도가 아니라 클라이언트가 부른다"고 문서에 적혀 있습니다.

### Agent Sandboxes — 같은 워커를 Logfire에서 호스팅(유료)

- Logfire Cloud에서 같은 `monty` 워커를 돌리는 상품입니다. **베타이고 미국·EU 리전**에서 제공됩니다.
- 한도는 고정입니다 — **실행당 처리 시간 50ms**(호스트 함수 대기 제외), **세션당 메모리 20 MiB**, **세션당 호스트 함수 호출 1,000회**.
- 세션은 Logfire가 **7일간** 보관하고 `dump()`는 상태 바이트 대신 **짧은 ID**를 돌려줍니다. 유휴 60초·연결 끊김·서버 재배포 시에도 자동 저장되고, `load_session()`으로 여러 갈래로 팬아웃할 수 있습니다.
- 과금은 호출(`feed_run()`·`feed_start()`)당이고 Logfire 요금제마다 무료 호출이 붙습니다.
- **데이터 주의**: 샌드박스 코드·입력·호스트 함수 인자와 결과·출력이 Logfire로 전송돼 프로젝트에 기록됩니다. 문서는 "클라이언트 측 스크러빙이 이들을 가리지 않으며, `ephemeral=True` 세션도 추적(trace)된다"고 적습니다.

## 직접 확인한 것 — 패키지 설치와 샌드박스 실측

이 작업 환경(Linux x86_64, Python 3.12.16)에 가상환경을 만들고 **`pip install pydantic-monty==1.7.0`** 을 설치해 확인한 것입니다. 함께 깔린 것은 `pydantic-monty-client 1.7.0`, `pydantic-monty-runtime 1.7.0`, `typing-extensions`뿐입니다.

| 확인한 것 | 결과 |
| :--- | :--- |
| Linux x86_64·CPython 3.12 휠 크기 | `pydantic-monty-runtime` **17.12 MB** + `pydantic-monty-client` **4.82 MB** + 메타패키지 7.7 KB → **내려받기는 약 22 MB** |
| 설치 후 차지하는 크기 | `venv/bin/monty` 바이너리 **35 MB**, `site-packages/pydantic_monty` **11 MB** |
| `monty --version` | `monty-runtime 1.7.0` / `Monty — a secure Python sandbox written in Rust.` · REPL 배너 `Monty v1.7.0 REPL` |
| README 예제(초콜릿 바) | 출력 `a chocolate bar powers a 10 W bulb for 26.7 hours`, 반환 `26.73111111111` |
| 세션 상태 유지 | `x = 40` 다음 피드 `x + 2` → `42` |
| `open('/etc/passwd').read()` | `MontyRuntimeError` → **`PermissionError: Permission denied: '/etc/passwd'`** |
| `import os` 후 `os.listdir('/')` | `PermissionError: Permission denied: '/'`(마운트 없음) |
| `import os` 후 `os.environ.get('HOME')` | `RuntimeError: 'os.environ' is not supported in this environment` |
| `import socket` / `import subprocess` | `ModuleNotFoundError: No module named 'socket'` / `No module named 'subprocess'` |
| `__import__('os')` | `NameError: name '__import__' is not defined` |
| `().__class__.__bases__[0].__subclasses__()` | `AttributeError: 'tuple' object has no attribute '__class__'` |
| `'x' * 10**12`(`max_memory=10_000_000`) | `MemoryError: memory limit exceeded: 1000000043393 bytes > 10000000 bytes` — 할당 전에 거절 |
| `while True: pass`(1초 한도) | `TimeoutError: feed time limit exceeded: 1.000053116s > 1s` |
| `enum`·`contextlib`·`uuid`·`logging`·`urllib`·`struct`·`inspect`·`traceback`·`threading`·`ctypes` | 모두 `ModuleNotFoundError` (10개 전부) |
| `csv`·`datetime`·`decimal`·`statistics`·`tomllib`·`base64`·`hashlib`·`json`·`re` | 모두 import와 기본 동작 성공 |
| 사용자 예외 클래스 `class MyError(Exception): pass` | `TypeError: Monty does not support subclassing 'Exception'` |
| `sys.platform`·`sys.version` | `'monty'` · `'3.14.0 (Monty)'` · `version_info(3, 14, 0)` |
| `datetime.now()`를 `os_policy={'datetime': datetime(2026,1,1,9,30)}`로 고정 | `datetime.datetime(2026, 1, 1, 9, 30)` — 시계가 멈춘다 |
| `MountDir(mode='read-only')` 읽기 / 쓰기 / `..` 탈출 | 읽기 성공, 쓰기 `PermissionError: [Errno 30] Read-only file system`, `..` `PermissionError: Permission denied: '/etc/passwd'` |
| 타입 검사 세션에서 `1 + 'a'` | `MontyTypingError: error[unsupported-operator]: Unsupported + operation`, 같은 세션에서 `len([1,2,3]) + 1` → `4` |
| 호스트 함수에서 멈춤(`feed_start`)과 재개 | `FunctionSnapshot get_price ('B2',)` → `resume({'return_value': 12.0})` → `MontyComplete 24.0` |
| 세션 `dump()`와 새 풀 복원 | `x = 40` 상태 덤프 **1,024바이트**, 새 풀에서 `load_session` 후 `x + 2` → `42` |
| 작업자 프로세스 분리 | 호스트 PID 3 ≠ `session.worker_pid` 8 · 한도 오류 뒤에도 같은 풀의 새 체크아웃에서 `6*7` → `42` |
| 시작 지연(이 환경) | 풀 생성 **1.6ms**, 유휴 후 `checkout()`+`feed_run('1+1')` 10회 중앙값 **0.458ms**(최소 0.367·최대 0.573), 한 세션에서 피드 10회 **0.72ms** |
| CLI | `monty -c "print(6*7)"` → `42`, `-m ...::ro` 마운트 읽기 성공, 마운트 없이 `open` → `NotImplementedError` |

**하지 못한 것(솔직히 밝힙니다)**: Node.js(`@pydantic/monty`)·Rust(`monty`·`monty-pool`) 바인딩과 브라우저 WebAssembly 빌드는 설치해 보지 못했습니다. **Pydantic Logfire의 Agent Sandboxes는 유료·계정 상품이라 실행하지 않았습니다.** 실제 공격자가 쓰는 수준의 탈출 시도(힙 손상 유도, 스냅샷 변조, 프로토콜 프레임 조작)는 하지 않았고, 위 표의 차단 확인은 일반적인 접근 시도 수준입니다. Docker·WASI·Pyodide·Daytona 지연 수치는 모두 Pydantic 문서가 공개한 값이며 제가 다시 측정한 것이 아닙니다. 시작 지연 실측은 공유 가상 환경의 단일 기기 값이라 문서 수치(0.80ms)와 측정 조건이 다릅니다.

## 어디에 쓰면 좋을까? (주요 활용처)

1. **Code-mode 에이전트의 실행 계층**: Pydantic AI의 Code Mode가 이미 Monty를 돌립니다. 모델이 "도구를 부르는 짧은 프로그램"을 쓰는 설계라면, 그 프로그램을 받아 돌릴 곳으로 가장 자연스러운 선택입니다.
2. **여러 사용자가 쓰는 SaaS에서의 사용자·모델 코드 실행**: 세션당 작업자 하나, 호스트 자원은 넘겨준 함수로만. 다만 서로를 믿지 않는 호출자라면 `max_checkouts_per_worker=1`, `request_timeout`, 기간 한도를 반드시 걸어야 합니다.
3. **모델 산술·데이터 변환의 '머릿속 계산' 방지**: README의 초콜릿 바 예제처럼 모델이 암산하면 틀리는 계산을 코드로 쓰게 하되, 호스트 도구(`nutrition`) 호출은 내가 통제합니다.
4. **사람이 중간에 답하는 흐름(human-in-the-loop)**: 호스트 함수에서 `feed_start`로 멈추고, 사람이 승인하면 `resume`, 상태는 1KB 남짓 스냅샷으로 보관·분기할 수 있습니다.
5. **긴 REPL 세션·여러 접근 탐색**: 스냅샷을 여러 세션에 복원해 같은 출발점에서 여러 갈래를 시도하고 좋은 것을 고르는 패턴.
6. **LLM이 쓴 코드의 사전 타입 검사**: `ty` 번들로 Monty 서브셋에서 안 도는 API를 실행 전에 진단해 모델에게 재시도 프롬프트로 돌려줍니다.
7. **로컬 개발·테스트와 CI**: 데몬·이미지·API 키 없이 `pip install` 하나로 끝나고, Docker(50 MB 이미지 + 데몬) 없이 "모델 코드용 칸막이"를 로컬에 둘 수 있습니다.

**맞지 않는 경우**: NumPy·pandas·requests 같은 서드파티 라이브러리, `enum`·`contextlib`·`dataclasses.fields()` 등 Monty가 아직 구현하지 않은 표준 라이브러리 기능, 완전한 CPython 동작(서브클래싱·`__getattr__`·이벤트 루프)에 기대는 코드, 그리고 OS 수준 격리가 요구되는 규제 환경(이때는 컨테이너·VM·원격 서비스가 같이 필요합니다).

## 다른 글과 이어 읽기 — 에이전트를 '검사'하고 '기억'하고 '가두는' 도구들

최근 오픈소스 추천 글에서 다룬 에이전트 보안·실행 도구와 나란히 두면 Monty의 자리가 보입니다.

| 항목 | **pydantic/monty** (이 글, 49편) | [NVIDIA/SkillSpector](/nvidia-skillspector-agent-skill-scanner/) (42편) | [Gentleman-Programming/engram](/gentleman-programming-engram-ai-agent-memory/) (43편) | [cloudflare/kitesurf](/cloudflare-kitesurf-workers-browser-engine/) (41편) |
| :--- | :--- | :--- | :--- | :--- |
| 하는 일 | AI가 쓴 파이썬 코드를 격리 실행하는 샌드박스 | 설치 전에 에이전트 스킬을 검사하는 정적 보안 스캐너 | 코딩 에이전트에 영구 메모리를 붙이는 단일 Go 바이너리 | Chromium·컨테이너 없이 Workers에서 도는 브라우저 엔진 |
| 언제 개입하나 | **실행 중**(런타임 격리) | **설치 전**(정적 분석) | **세션 사이**(기억 저장) | **브라우저 실행 중** |
| 언어·스택 | Rust 인터프리터 + Python/TS/Rust 바인딩 | 패턴 71·17 범주 + 선택적 LLM 의미 분석 | SQLite+FTS5, MCP 27툴 · v3.9.0 | TypeScript/Rust · Apache-2.0 |
| 규모(조회 시점) | ★ 10,550 · MIT · v1.7.0 | ★ 31,270 · Apache-2.0 · v2.14.0 | ★ 8,769 · MIT | ★ 3,201 · Apache-2.0 |
| 특히 맞는 경우 | 모델이 쓴 코드를 안전하게 돌리기 | 스킬을 쓰기 전에 위험 신호 거르기 | 에이전트가 잊지 않게 하기 | 헤드리스 브라우저가 무거울 때 |

- **'검사'와 '격리'는 짝이다**: [SkillSpector](/nvidia-skillspector-agent-skill-scanner/)(42편)는 스킬을 **설치하기 전에** 정적으로 검사해 위험한 권한·패턴을 걸러 냅니다. Monty는 한 단계 뒤에서, 이미 모델이 쓴 코드를 **돌리는 동안** 닿을 수 있는 범위를 언어 수준에서 좁힙니다. 정적 검사로 다 거르기 어려운 '모델이 그때그때 생성하는 코드'는 Monty 같은 런타임 격리가 받쳐 줘야 한다는 그림이 됩니다.
- **'무거운 표준'을 가벼운 것으로 바꾼 계열**: [kitesurf](/cloudflare-kitesurf-workers-browser-engine/)(41편)가 Chromium·컨테이너 없이 Workers 위에서 HTML·CSS·JS를 실행하듯, Monty는 Docker·seccomp 없이 Rust VM 위에서 파이썬을 실행합니다. 둘 다 "모델·에이전트가 쓰는 코드를 수만 개 동시에 돌리려면 기존 런타임이 너무 무겁다"는 같은 문제의식에서 나왔고, 대가로 서브셋·제약을 받아들입니다.
- **'상태를 다루는 방식'**: [engram](/gentleman-programming-engram-ai-agent-memory/)(43편)이 세션이 끝나면 잊는 에이전트에게 **기억**을 붙인다면, Monty의 스냅샷은 반대로 **실행 중인 샌드박스 하나의 상태**를 1KB 바이트로 붙잡아 두는 도구입니다. 에이전트 입장에서는 "오래 사는 작업"을 두 축(기억·실행 상태)에서 받쳐 주는 조합이라고 볼 수 있습니다.
- **에이전트 프레임워크 축**: [HKUDS/nanobot](/hkuds-nanobot-lightweight-personal-agent/)(45편)처럼 자체 호스팅 개인 에이전트에 코드 실행을 붙일 때도, 모델이 만든 코드는 Monty로 넘기면 호스트의 파일·키를 그대로 내주지 않아도 됩니다.
- **"기기 안에서 다 한다" 계열**: [loudreader/loudkit](/loudreader-loudkit-local-tts/)(48편)·[dkaraush/tinyasr](/dkaraush-tinyasr-multilingual-int4-asr/)(46편)처럼 로컬에서 도는 것도 "밖으로 내보내지 않는다"를 내세우지만, Monty가 지키는 것은 데이터가 아니라 **실행 권한**입니다.
- [오픈소스 추천 카테고리](/category/github-picks/)에서 다른 글을 볼 수 있습니다.

## 보안 · 운영 시 꼭 챙길 주의사항

### 1. 한도는 기본이 '꺼짐'이다 — 먼저 걸어라

- `max_memory`·`max_feed_duration_secs`·`max_turn_duration_secs`·`max_total_sleep_secs`의 기본값은 **제한 없음**이고, 로컬 풀의 `request_timeout`은 **마감 없음**입니다. 문서가 직접 "신뢰할 수 없는 코드에는 `request_timeout`과 기간 한도 중 하나 이상을 설정하라"고 말합니다.
- 한도가 터지면 **세션을 버리세요**. Monty는 힙 상태·참조 카운트를 보장하지 않습니다.
- **세션 수명 예산은 없습니다**. 피드마다 예산이 다시 시작하므로 반복 호출되는 세션은 호스트가 총량을 정해 끊어야 합니다.
- 서로를 믿지 않는 호출자가 같은 풀을 쓰면 `max_checkouts_per_worker=1`로 작업자 재사용을 막으세요(기본 1,000회).
- **작업자 바이너리를 고정**하세요(`binary_path`). `PATH`가 정하는 바이너리가 샌드박스가 되면 안 됩니다.

### 2. 진짜 공격면은 내가 넘겨준 호스트 함수·객체·콜백이다

- 호스트 함수와 `ClassInstance`·`ClassType` 메서드, `os` 콜백은 **호스트 프로세스의 전체 권한**으로 돕니다. "Monty는 넘겨준 것 외에는 못 닿게 보장하고, 넘겨준 것이 안전한지는 보장하지 않는다." 경로·URL·쿼리를 받는 함수는 그 자체가 파일·네트워크·DB 원시 연산이니 인자를 검증하세요.
- `ClassInstance`의 `allowed_methods='all'`도 밑줄 이름은 건너뛰지만, **기본값은 아무것도 노출하지 않음**입니다. 메서드가 돌려주는 다른 객체는 `convert_value` 훅으로 정책을 골라 감싸지 않으면 변환에 실패합니다.
- `os='call_host'`나 `CallbackFile`은 내 콜백이 곧 보안 경계입니다. `MemoryFile` 기반 `OSAccess`는 완전히 샌드박스 안입니다(기본 상한: 메모리 파일 50 MB, 엔트로피 요청 1 MiB).
- `external_modules` 매핑에 dict를 넣으면 공개 항목 전부가 노출되고 호출 가능한 값은 호스트에서 돕니다. `ClassInstance`로 감싼 쪽은 정책만큼만 노출됩니다.

### 3. 스냅샷은 인증되지 않는다 — 신뢰 저장소에 두라

- `dump()` 결과를 사용자 입력·외부 저장소에서 받아 그대로 `load_session`·`load_snapshot`하면 같은 권한을 물려받은 상태를 주입받는 것과 같습니다. 문서는 "변조하지 않은, 신뢰하는 호환 생산자의 스냅샷만" 복원하고, 신뢰할 수 없는 경로로 받았다면 **MAC·서명을 먼저 검증**하라고 적습니다. "같이 딸려 온 체크섬은 인증이 아니다."
- 잘못된 스냅샷은 잘못된 결과·패닉·프로세스 종료·무한 실행까지 갈 수 있습니다.

### 4. 원격·서버리스로 가면 보장이 넘어가지 않는다

- **Agent Sandboxes(Logfire)** 는 같은 인터프리터를 쓰지만 **코드·입력·호스트 함수 인자·결과·출력이 Logfire로 전송돼 기록**됩니다. 클라이언트 측 스크러빙은 이들을 가리지 않고, `ephemeral=True`도 추적됩니다. 사내·고객 데이터를 넣기 전에 데이터 처리 조건을 확인하세요. 유료이고 베타(미국·EU)이며 한도는 50ms·20 MiB·호출 1,000회로 고정입니다.
- 원격 풀(`AsyncMontyRemote`·`MontyRemote`)은 gRPC 피어가 **Monty가 아닐 수도** 있습니다. `https` 인증서는 OS 신뢰 저장소로 검증하지만, 리눅스는 폐기(revocation) 확인을 하지 않고 CA 번들이 없으면 `https` 풀을 만들 수 없습니다.
- **인프로세스 Rust 크레이트와 `monty` CLI, WebAssembly 작업자**는 파닉·OOM·타임아웃에 대한 보장이 로컬 서브프로세스 풀보다 약합니다. Node 브라우저 작업자에서는 JS 엔진 크래시·프로세스 전체 OOM이 호스트에 영향을 줄 수 있습니다.

### 5. Python 서브셋 — "CPython에서 되던 코드"가 다르게 굴 수 있다

- 실측 기준 `sys.version`은 `3.14.0 (Monty)`이고 `sys.platform`은 `monty`입니다. CPython 3.15 호환을 표방하지만 코드가 OS·버전을 분기하면 다르게 굴 수 있습니다.
- `re`는 Rust `fancy-regex`라 일부 패턴·동작이 CPython과 다릅니다(`finditer`가 리스트). `enumerate`·`zip`·`reversed`는 즉시 평가라 한도와 만나면 바로 터집니다. `assert` 메시지도 다릅니다.
- `enum`·`contextlib`·`struct`·`logging`·`traceback`·`uuid`·`urllib` 등은 아직 없고, 서드파티 패키지는 처음부터 범위 밖입니다. **타입 검사(`type_check=True`)를 켜서 이런 실패를 실행 전에 거르는 것**이 운영 팁입니다.
- `eval`·`exec`는 있습니다. 샌드박스 코드 안에서 동적 코드를 만들어도 호출한 코드의 한도·호스트 경계 안에서 돕니다(컴파일은 실행 시간 예산에 포함됩니다).

### 6. 라이선스 — MIT지만 패키지마다 표기가 조금씩 다르다

- 저장소 `LICENSE`는 **MIT**("Copyright (c) Pydantic Services Inc. 2026 to present")입니다. 상업적 이용·수정·재배포가 가능합니다.
- 다만 npm `@pydantic/monty` 패키지의 라이선스 표기는 **`MIT AND Python-2.0.1 AND Apache-2.0`** 입니다. CPython 표준 라이브러리 일부를 벤더링해 들어갔기 때문으로 보입니다(문서: `colorsys`·`difflib`·`textwrap` 등은 벤더링한 CPython 소스를 실행). 사내 정책상 SPDX 표기를 그대로 쓰는 곳이라면 이 AND 조합을 확인해야 합니다.
- crates.io의 `monty`·`monty-pool`은 이 글을 쓸 때 API 응답에 라이선스 필드가 비어 있었습니다. 저장소 LICENSE(MIT)와 패키지 메타데이터를 먼저 확인하세요. 이 글은 법률 자문이 아닙니다.

### 7. 문서와 실측이 다른 부분 (팩트체크 메모)

- **다운로드 크기**: 문서는 "다운로드는 약 4.5 MB"라고 적지만, 이 환경에서 받은 휠은 `pydantic-monty-runtime` **17.12 MB**(작업자 바이너리) + `pydantic-monty-client` **4.82 MB**로 합계 약 **22 MB**였습니다. 4.5 MB는 클라이언트 휠 한 개 크기(4.82 MB)와 비슷합니다. 설치 후에는 바이너리 35 MB + 패키지 11 MB를 차지합니다.
- **Python 버전 표기**: README는 "MIT 라이선스 Python 3.15 샌드박스"라고 하고 메인 문서의 `limitations/sys.md`는 `sys.version`을 `"3.15.3 (Monty)"`로 적지만, **PyPI 안정판 1.7.0에서 실측한 `sys.version`은 `'3.14.0 (Monty)'`** 였습니다. 3.15 표기는 1.8 라인의 문서로 보입니다(확인은 1.7.0에서만 했습니다).
- **Rust 설치 명령**: README는 `cargo add monty`, 문서 빠른 시작은 `cargo add monty-pool`입니다. 둘은 다른 크레이트(인프로세스 vs 풀)이고, 보안 문서는 `monty-pool`을 권장합니다.
- **태그와 릴리스 수**: 태그 46개 vs 릴리스 44개. `v1.8.0-beta.1`은 "버전 번호 실수로 푸시되지 않음", `v1.0.1`은 GitHub 릴리스도 PyPI 패키지도 없습니다.
- **`pushed_at`(2026-12-28 23:54 KST)과 `main` 최신 커밋(2026-12-28 03:28 KST)이 다릅니다**. 그 사이 푸시는 다른 브랜치에 있었던 것으로 보이지만 모든 브랜치를 일일이 확인하지는 않았습니다.
- **커뮤니티 규모**: 기여자 103명, 열린 PR 277개·닫힌 PR 1,225개로 활발합니다. 다만 공개 보안 권고는 아직 0건이고 "최신 릴리스만 지원" 정책이므로, 보안 패치가 나오면 곧바로 올려야 합니다.

## 오늘의 실무 포인트 (인사이트)

1. **"모델이 코드를 쓴다"는 순간 샌드박스는 선택이 아니라 기본값이다** — 도구 호출 10번보다 코드 한 번이 빠르고 싼 이유는 LLM 벤더(Cloudflare·Anthropic·Hugging Face)가 모두 같은 말을 하고, 그 코드를 받아 돌릴 곳이 필요해서 Pydantic이 Python 인터프리터를 Rust로 새로 쓴 것입니다. 우리 팀이 에이전트에 코드 실행을 붙일 때 `exec()`로 출발하지 않도록, 시작이 1ms인 가벼운 선택지가 생겼다는 점이 핵심입니다.
2. **"컨테이너를 없앤" 게 아니라 "컨테이너가 막아 주던 것을 언어에서 없앤" 것이다** — Monty에는 파일·네트워크·프로세스 연산이 아예 없고 호스트 통로는 셋뿐입니다. 그래서 위험은 "인터프리터가 뚫리는가"에서 **"내가 넘겨준 호스트 함수·마운트·콜백이 안전한가"** 로 옮겨 갑니다. 마운트는 `overlay`나 `ro`로, 호스트 함수는 인자 검증과 함께 설계하세요.
3. **기본값이 안전 쪽으로 켜져 있지 않다** — 메모리·시간 한도가 기본 "제한 없음", 로컬 풀 `request_timeout`도 기본 마감 없음입니다. `limits={'max_memory': ..., 'max_feed_duration_secs': ...}`와 `request_timeout`을 반드시 같이 걸고, 한도가 터진 세션은 버리세요. "데모는 그냥 돌아간다"가 운영에서도 그렇다고 착각하기 쉬운 지점입니다.
4. **1ms 샌드박스는 "요청마다 새 환경"을 가능하게 한다** — Docker 195ms·서비스 1500ms와 비교하면, 사용자 한 명이 코드 모드를 한 번 쓸 때마다 새 샌드박스를 꺼내 줘도 부담이 없습니다. 반대로 작업자 재사용(기본 1,000회)은 그만큼 세션 간 격리가 약해지는 선택이니, 멀티테넌트에서는 `max_checkouts_per_worker=1`을 검토하세요.
5. **스냅샷 1KB는 human-in-the-loop 에이전트의 새 카드다** — 승인 대기·긴 외부 호출에서 멈추고 `dump()`한 1KB를 저장했다가, 다른 프로세스·다른 날에 복원해 이어 가거나 여러 갈래로 팔 수 있습니다. 에이전트의 "오래 걸리는 작업"을 세션 하나로 붙잡고 있을 필요가 없어집니다. 단, 스냅샷은 인증이 없으니 저장 위치·무결성은 직접 보장해야 합니다.
6. **타입 검사를 에이전트의 되먹임 루프에 넣어라** — Monty 서브셋에서 안 도는 API는 실행 전에 `ty` 진단(`error[unsupported-operator]` 등)으로 잡힙니다. 이 진단을 모델에게 그대로 돌려주면 실패한 실행·부작용 없이 재시도를 유도할 수 있습니다. "작은 서브셋"의 약점을 도구로 메우는 설계로 읽힙니다.
7. **'검사(SkillSpector) → 격리(Monty) → 기억(engram)'으로 에이전트 안전을 층층이 쌓는다** — 설치 전 스킬 검사, 실행 중 코드 격리, 세션 사이 기억. 각각 다른 시점에 개입하는 도구라 서로 대체하지 않고 겹쳐 쓸 수 있습니다.
8. **벤더링 라이선스와 문서-실측 차이를 확인하라** — 코드는 MIT여도 npm 패키지는 `MIT AND Python-2.0.1 AND Apache-2.0`입니다. 또 문서의 "약 4.5 MB 다운로드"는 실측 약 22 MB(런타임 휠 포함), `sys.version`은 1.7.0에서 3.14.0(Monty)이었습니다. 도입 전 `pip download` 크기와 실제 버전을 한 번 확인하는 습관이 좋습니다.
9. **★ 10,550·기여자 103명·PR 1,225건 — Pydantic이 회사 차원에서 미는 프로젝트다** — PyO3 메인테이너와 Pydantic 창립자가 PR에 이름을 올리고, PyPI 다운로드가 월 900만 회를 넘습니다. 1인 프로젝트의 생명력 걱정은 덜하지만, "최신 릴리스만 지원" 정책이라 업그레이드를 따라가는 비용은 직접 챙겨야 합니다. 버전을 고정할 때는 안정판(`1.7.0`)과 프리릴리스(`1.8.0-beta.4`)를 구분하세요.

## 자주 묻는 질문 (FAQ)

### Q. 한 줄로 뭐 하는 건가요? 무료인가요?

**AI(LLM)가 쓴 파이썬 코드를 안전하게 실행하는 Rust 제작 파이썬 샌드박스**입니다. 오픈소스 OSS Monty는 **MIT 무료**이고, `pip install pydantic-monty`·`npm install @pydantic/monty`·`cargo add monty-pool`로 설치합니다. 같은 워커를 Pydantic Logfire에서 호스팅해 주는 **Agent Sandboxes**는 유료(호출당 과금, Logfire 요금제마다 무료 호출 포함)이고 아직 베타입니다. 무료 쪽은 내 기계에서 서브프로세스 풀을 돌리고, 한도·마운트·호스트 접근을 내가 직접 정합니다.

### Q. Docker나 `exec()` 대신 이걸 써야 하는 이유가 뭔가요?

Docker는 완전한 CPython과 라이브러리를 쓰는 대신 새 샌드박스에 195ms, 에이전트 한 번에 900ms가 걸리고 데몬·이미지·오케스트레이션이 필요합니다. `exec()`는 0.1ms지만 보안이 아예 없습니다. Monty는 그 사이에서 **새 샌드박스 0.80ms·통합 1.20ms**를 내고, 호스트에는 넘겨준 함수·객체·마운트로만 닿습니다. 대신 **Python 서브셋**이고 서드파티 라이브러리가 없습니다. NumPy·requests가 꼭 필요하면 Docker·WASI·원격 서비스가 맞고, 모델이 쓴 짧은 계산·도구 호출 코드라면 Monty가 맞습니다.

### Q. 얼마나 안전한가요? 무엇을 조심해야 하나요?

격리 자체는 "인터프리터에 그 연산이 없다"는 구조적 보장입니다. 이 환경 실측에서도 `open('/etc/passwd')` → `PermissionError`, `import socket` → `ModuleNotFoundError`, `__import__('os')` → `NameError`였습니다. 다만 안전은 **내가 넘긴 것**에 달렸습니다. ① 호스트 함수·호스트 객체·`os` 콜백은 호스트 권한으로 돌므로 인자를 검증해야 합니다. ② 메모리·시간 한도는 기본이 꺼짐이라 직접 걸어야 합니다(`request_timeout` 포함). ③ 스냅샷은 인증되지 않으니 신뢰하는 저장소에서만 복원해야 합니다. ④ 서로를 믿지 않는 호출자가 있으면 `max_checkouts_per_worker=1`, 작업자 바이너리 고정(`binary_path`)을 함께 쓰세요. ⑤ 원격(Agent Sandboxes)은 코드와 출력이 Logfire로 전송·기록됩니다.

### Q. 우리가 쓰는 파이썬 코드를 그대로 돌릴 수 있나요? 무엇이 안 되나요?

**그대로는 안 됩니다.** Monty는 CPython의 서브셋입니다. `def`·`class`·`async/await`·`match`·f-문자열·컴프리헨션·`dataclasses`(일부)·`json`·`re`·`datetime`·`decimal` 등은 되지만, **서드파티 패키지(NumPy·pandas·requests)**, 사용자 정의 예외 클래스, 내장 타입 서브클래스, `enum`·`contextlib`·`struct`·`inspect`·`logging`·`traceback`·`uuid`·`urllib`는 없습니다. `socket`·`subprocess`·`threading`·`ctypes`는 설계상 없습니다. 실측에서 `sys.version`은 `3.14.0 (Monty)`, `sys.platform`은 `monty`였습니다. `pool.checkout(type_check=True)`로 Astral의 `ty` 검사를 켜면 Monty에서 안 도는 API를 실행 전에 진단으로 걸러낼 수 있습니다.

### Q. 어떤 경우에 쓰면 좋고, 어떤 경우엔 피해야 하나요?

**좋은 경우**: code-mode 에이전트의 코드 실행 계층(Pydantic AI Code Mode가 이미 사용), 멀티테넌트 SaaS의 사용자·모델 코드 실행, 모델 산술·데이터 변환, 승인이 필요한 human-in-the-loop(스냅샷 1KB로 멈췄다 이어 가기), 긴 REPL 세션의 분기 탐색, LLM 출력 코드의 사전 타입 검사. **피해야 하는 경우**: 무거운 데이터 라이브러리가 필요한 분석, 완전한 CPython 동작에 기대는 기존 코드, 커널 수준 격리를 요구하는 규제 환경(컨테이너·VM을 함께 두세요).

## 원문 및 관련 링크

- GitHub 저장소: [pydantic/monty](https://github.com/pydantic/monty) · [README](https://github.com/pydantic/monty/blob/main/README.md) · [LICENSE](https://github.com/pydantic/monty/blob/main/LICENSE) · [SECURITY.md](https://github.com/pydantic/monty/blob/main/SECURITY.md) · [CONTRIBUTING.md](https://github.com/pydantic/monty/blob/main/CONTRIBUTING.md) · [이슈](https://github.com/pydantic/monty/issues) · [PR](https://github.com/pydantic/monty/pulls) · [릴리스](https://github.com/pydantic/monty/releases) · [보안 권고 페이지](https://github.com/pydantic/monty/security) · [v1.7.0 릴리스](https://github.com/pydantic/monty/releases/tag/v1.7.0) · [v1.8.0-beta.4](https://github.com/pydantic/monty/releases/tag/v1.8.0-beta.4)
- 공식 문서: [시작하기(pydantic.dev/docs/monty)](https://pydantic.dev/docs/monty/get-started/) · [Python 빠른 시작](https://pydantic.dev/docs/monty/quickstart/python/) · [JavaScript 빠른 시작](https://pydantic.dev/docs/monty/quickstart/javascript/) · [Rust 빠른 시작](https://pydantic.dev/docs/monty/quickstart/rust/) · [보안 모델](https://pydantic.dev/docs/monty/concepts/security/) · [리소스 한도](https://pydantic.dev/docs/monty/concepts/resource-limits/) · [스냅샷](https://pydantic.dev/docs/monty/concepts/snapshots/) · [Python 서브셋(제한)](https://pydantic.dev/docs/monty/limitations/) · [대안 비교](https://pydantic.dev/docs/monty/reference/alternatives/) · [서버(Agent Sandboxes)](https://pydantic.dev/docs/monty/server/)
- 저장소 문서 원문: [위협 모델](https://github.com/pydantic/monty/blob/main/docs/security/threat-model.md) · [보안 아키텍처](https://github.com/pydantic/monty/blob/main/docs/security/architecture.md) · [리소스 한도](https://github.com/pydantic/monty/blob/main/docs/resource-limits.md) · [타입 검사](https://github.com/pydantic/monty/blob/main/docs/type-checking.md) · [CLI](https://github.com/pydantic/monty/blob/main/docs/cli.md) · [파일시스템](https://github.com/pydantic/monty/blob/main/docs/filesystem.md) · [호스트 함수](https://github.com/pydantic/monty/blob/main/docs/host-functions.md) · [호스트 객체](https://github.com/pydantic/monty/blob/main/docs/host-objects.md) · [시작 지연 측정 스크립트](https://github.com/pydantic/monty/blob/main/scripts/startup_performance.py)
- 패키지: [PyPI pydantic-monty](https://pypi.org/project/pydantic-monty/) · [npm @pydantic/monty](https://www.npmjs.com/package/@pydantic/monty) · [crates.io monty](https://crates.io/crates/monty) · [crates.io monty-pool](https://crates.io/crates/monty-pool) · [crates.io monty-typeshed](https://crates.io/crates/monty-typeshed)
- 관련: [Pydantic AI](https://github.com/pydantic/pydantic-ai) · [Pydantic Logfire Agent Sandboxes](https://pydantic.dev/logfire/agent-sandboxes) · [Cloudflare code mode](https://blog.cloudflare.com/code-mode/) · [Anthropic code execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp) · 커뮤니티 바인딩 [gomonty(Go)](https://github.com/ewhauser/gomonty/) · [dart_monty(Dart/Flutter)](https://github.com/runyaga/dart_monty)
- 관련 글: [오픈소스 추천 카테고리](/category/github-picks/) · [NVIDIA/SkillSpector — 에이전트 스킬 보안 스캐너](/nvidia-skillspector-agent-skill-scanner/) · [Gentleman-Programming/engram — 에이전트 영구 메모리](/gentleman-programming-engram-ai-agent-memory/) · [cloudflare/kitesurf — Workers 브라우저 엔진](/cloudflare-kitesurf-workers-browser-engine/) · [HKUDS/nanobot — 경량 개인 AI 에이전트](/hkuds-nanobot-lightweight-personal-agent/) · [loudreader/loudkit — 로컬 TTS](/loudreader-loudkit-local-tts/) · [dkaraush/tinyasr — 기기 내 음성 인식](/dkaraush-tinyasr-multilingual-int4-asr/)

> 기준: 저장소 메타데이터(★ 10,550 · 포크 638 · 구독자 44 · `open_issues_count` 397 = 열린 이슈 120 + 열린 PR 277 · 닫힌 이슈 164 · 닫힌 PR 1,225 · 공개 권고 0 · 생성 2023-05-28 20:13 KST · 첫 커밋 `35cd1dc` 2023-05-06 20:49 KST · 기본 브랜치 `main` · `main` 커밋 1,248개 · 브랜치 105개 · 태그 46개 · 릴리스 44개 · 최신 커밋 `14ddf4b` 2026-12-28 03:28 KST · `pushed_at` 2026-12-28 23:54 KST · 최신 안정 `v1.7.0` 2026-11-24 23:37 KST · 최신 프리릴리스 `v1.8.0-beta.4` 2026-12-18 19:44 KST · 첫 릴리스 `v0.0.1` 2026-01-27 23:58 KST · 저장소 크기 32,187 KB · 기여자 103명 · 최신 커밋 CI 체크 98개 중 93 success·5 skipped · Rust 69.8%·Python 25.8%·TypeScript 4.2% 외 합계 약 18.86 MB · MIT · 주제 4개 · 2027-01-01 12:55~13:05 KST GitHub API 기준). PyPI(`pydantic-monty` 1.7.0·`1.8.0b4`, `pydantic-monty-client`·`pydantic-monty-runtime` 1.7.0 휠 크기와 의존성, pypistats 최근 30일 9,086,674·일주일 1,737,043·하루 223,680), npm registry(`@pydantic/monty` latest 1.7.0·next 1.8.0-beta.4·다운로드 최근 30일 1,007,118), crates.io(`monty`·`monty-pool` 1.7.0/1.8.0-beta.4, 누적 479,065·520,387), README·`docs/`(보안 아키텍처·위협 모델·리소스 한도·제한·대안 비교·스냅샷·타입 검사·서버·빠른 시작)·`limitations/sys.md`를 같은 날 확인했습니다. 실측은 Linux x86_64·Python 3.12.16 가상환경에 `pydantic-monty==1.7.0`을 설치해 차단 동작·한도·타입 검사·마운트·스냅샷 덤프와 복원·호스트 함수 서스펜드·작업자 PID·시작 지연·CLI를 실행한 결과이며, **Node.js·Rust 바인딩, 브라우저 WebAssembly, Agent Sandboxes, 실제 공격 수준의 탈출 시도는 하지 못했습니다.** 지연 비교표와 Docker·WASI·Pyodide·Daytona 수치는 Pydantic 문서의 발표 값입니다. 수치는 조회 시점 스냅샷이라 이후 달라질 수 있습니다.
