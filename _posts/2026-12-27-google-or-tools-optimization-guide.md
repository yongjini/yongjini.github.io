---
layout: post
title: "[오픈소스 추천] Google OR-Tools — 근무표·배송 경로·예산 배분을 푸는 구글의 최적화 툴킷 (CP-SAT · Routing · MIP · ★ 15.7k · Apache-2.0)"
description: "직원 근무표(CP-SAT), 배송 경로(VRP), 예산 배분(MIP)을 푸는 OR-Tools 활용법. 문제 유형별 솔버 선택 가이드, 실제 실행 검증한 Python 예제 3선, v9.15 변경점과 실무 주의점까지 정리합니다."
date: 2026-12-27 23:58:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "OR-Tools", "최적화", "Python", "알고리즘", "스케줄링"]
image:
  path: /images/or-tools-og.png
  alt: "google/or-tools GitHub 저장소 카드 — 'Google's Operations Research tools:' 설명과 Contributors 193, Used by 394, Discussions 967, Stars 16k, Forks 3k 지표"
permalink: /google-or-tools-optimization-guide/
---

다섯 명이 3교대로 일주일을 채우는 근무표를 손으로 짜면 반나절이 걸립니다. 야간 다음 날 휴무, 연속 근무 일수, 주말 공평 배분, 개인 희망까지 조건이 얽히면 "어떻게든 맞춰 놓고 누가 야간을 더 했는지 세는" 일이 반복됩니다. [google/or-tools](https://github.com/google/or-tools)는 이걸 **제약(constraint)과 목적(objective)을 적어 주면 솔버가 최적의 표를 찾아 주는** 구글의 오픈소스 최적화 툴킷입니다. 근무표뿐 아니라 배송 경로, 작업 순서, 예산 배분, 자원 할당까지 "경우의 수가 폭발하는 조합 최적화" 문제를 한 세트의 라이브러리로 풉니다.

2015년에 공개돼 2026-12-28 기준 별(★) **15,757개**를 모은 프로젝트이고, C++로 작성한 코어를 Python·Java·C#(.NET)에서 그대로 씁니다. Apache-2.0 라이선스라 회사 업무에도 무료로 쓸 수 있고, `pip install ortools` 한 줄이면 설치가 끝납니다. 이 글에서는 공식 문서 예제를 그대로 옮기는 데서 그치지 않고, **실무 시나리오 3개(근무표·배송 경로·예산 배분)를 골라 직접 실행해 결과까지 확인**한 코드와 활용법을 담았습니다.

> **이미지 안내**: 맨 위 대표 이미지는 GitHub 저장소 카드(1200×600)로 Contributors 193 · Used by 394 · Discussions 967 · Stars 16k · Forks 3k가 표시됩니다. 블로그 카드 비율(40:21 ≈ 1.905:1)에 맞춰 좌우가 약 2.4%씩 잘리지만 글자와 로고가 모두 안쪽에 있어 잘리는 부분이 없습니다.

## 3줄 핵심 요약

- **한 툴킷에 다섯 갈래 솔버**: CP-SAT(정수 제약·스케줄링), Glop·PDLP(선형 계획 LP), SCIP·CBC·HiGHS 래퍼(혼합 정수 계획 MIP), Routing Library(TSP·VRP), Assignment·Graph(할당·최대 유량)를 Python·C++·Java·.NET에서 같은 패키지로 씁니다.
- **솔버 선택이 절반**: 스케줄표·배정은 CP-SAT, 순회·배송은 Routing Library, 연속 변수가 섞인 배분은 MIP(`pywraplp`의 SCIP), 순수 연속 LP는 GLOP입니다. 공식 문서도 "정수만 남으면 CP-SAT, 연속 변수가 섞이면 SCIP"를 기준으로 안내합니다.
- **`pip install ortools` 한 줄, 실무에서는 시간 제한이 필수**: 이 글에서 Python 3.12.16 + `ortools 9.15.6755`로 예제 3개를 직접 실행해 출력까지 확인했습니다. 큰 문제는 `max_time_in_seconds`로 탐색을 끊어 최선해를 받아야 하고, CP-SAT는 정수 변수만 다룹니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [google/or-tools](https://github.com/google/or-tools) (기본 브랜치 `main` · 2015-02-21 10:25 KST 생성 · 저장소 크기 약 1.26GiB · GitHub 주제 태그 5개: `combinatorial-optimization`, `linear-programming`, `operations-research`, `optimization`, `or-tools`) |
| 별 · 포크 · 이슈/PR | ★ **15,757** · 포크 **2,725** · 열린 이슈 **92** · 열린 PR **49**(합계 `open_issues_count` 141) · 닫힌 이슈 3,289 · 닫힌 PR 1,202(병합 920) · 구독자 323 · 기여자 API **190명**(익명 이메일 포함 244명, GitHub 카드 Contributors 193) · Used by 394 · Discussions 967 — 2026-12-28 00:03 KST GitHub API 조회 기준 |
| 최신 버전 | 안정 릴리스 **`v9.15`**(2026-01-13 00:38 KST 공개) · PyPI **`ortools 9.15.6755`**(2026-01-15 00:38 KST 업로드) · 최신 프리릴리스 **`v10.0-rc.1`**(2026-11-24 02:40 KST, `prerelease: true`) |
| 최근 푸시 | `pushed_at` 2026-12-24 22:55 KST(`2026-12-24T13:55:36Z`) · `main` 최신 커밋 `017b6e2` "sat: Infer partial cumulative cuts via SharedClasses and drop jobshop_sat flag."(12-24 22:21 KST) |
| 언어 · 라이선스 | **C++**(코드 약 38MB) 코어 + Python·Java·C#·Julia 바인딩 · **Apache-2.0** |
| 요구 사양 | pip 휠은 **CPython 3.9~3.14**(Linux x86_64/aarch64, macOS x86_64/arm64, Windows x64, 휠 34개) · 소스 빌드는 Ubuntu 18.04 이상·macOS·Windows VS 2022, C++17(v10.0-rc.1부터 C++20) |
| 공식 문서 · 커뮤니티 | [developers.google.com/optimization](https://developers.google.com/optimization/) · [Release notes](https://developers.google.com/optimization/support/release_notes) · [GitHub Discussions](https://github.com/google/or-tools/discussions) · [Discord](https://discord.gg/ENkQrdf) |

> **숫자 이야기**: `open_issues_count` **141**은 이슈 141개가 아니라 **열린 이슈 92 + 열린 PR 49**이고, GitHub 저장소 카드의 "Contributors 193 · Stars 16k · Forks 3k"는 반올림·별도 집계 표시입니다(API 기준 기여자 190명·별 15,757·포크 2,725). 안정 릴리스 `v9.15`는 2026-01-13 공개 뒤 약 11개월째 유지 중이고, 2026-11-24 공개된 `v10.0-rc.1`은 아직 **프리릴리스**라 PyPI 최신 패키지도 `9.15.6755`입니다. 릴리스 리듬은 `v9.12`(2025-02-17) → `v9.13`(2025-06-06) → `v9.14`(2025-06-19) → `v9.15`(2026-01-12 UTC)처럼 한 해 두세 번 새 버전을 내고 그 사이 `main`에 패치를 쌓는 편입니다.

## 프로젝트 소개: OR-Tools는 무엇을 푸는 도구인가?

README는 OR-Tools를 **"Google's software suite for combinatorial optimization"**(조합 최적화 소프트웨어 제품군)이라고 한 줄로 소개합니다. "Operations Research(OR, 운영연구·경영과학)"는 공장·물류·인력·자금처럼 한정된 자원을 어떻게 배분할지 수학적으로 푸는 분야이고, OR-Tools는 그 분야의 표준 문제 유형을 거의 다 덮습니다. README가 나열하는 구성 요소는 이렇습니다.

- **제약 프로그래밍 솔버 2종**: CP-SAT(그리고 레거시 CP*) — 정수 변수와 제약으로 스케줄·배정·퍼즐을 풉니다.
- **선형 계획(LP) 솔버 2종**: Glop(심플렉스), PDLP(1차 방법) — 연속 변수의 선형 목적·제약을 풉니다.
- **상용·오픈소스 솔버 래퍼**: MPSolver(`pywraplp`)와 MathOpt — SCIP·CBC·HiGHS·GLOP·CP-SAT은 물론 Gurobi·CPLEX·Xpress까지 같은 인터페이스로 부릅니다.
- **전용 알고리즘**: 빈 패킹(bin packing), set covering, 배낭(knapsack), TSP·차량 경로(VRP), 그래프 알고리즘(최단 경로·최소 비용 흐름·최대 유량·선형 합 할당).

C++로 작성한 코어를 Python·C#·Java 래퍼로 감싸, 같은 개념(변수·제약·목적)을 어떤 언어에서든 그대로 쓸 수 있습니다(v9.15에서 Julia용 `ORToolsBinaries.jl`이 더해졌습니다).

### 핵심 솔버 지도

| 솔버 | 성격 | 주로 푸는 문제 | Python 진입점 |
| :--- | :--- | :--- | :--- |
| **CP-SAT** | 제약 프로그래밍 + SAT 기반 최적화 | 0/1 선택·배정, 스케줄링(`AddNoOverlap`, `AddNoOverlap2D`, `AddCumulative`), 퍼즐, 순수 정수 계획(ILP) | `from ortools.sat.python import cp_model` → `cp_model.CpModel()`, `cp_model.CpSolver()` |
| **Glop** | 구글 자체 개발 심플렉스 LP 솔버 | 연속 변수 선형 계획법(LP): 배합 비율, 운송, 예산 비율 배분 | `pywraplp.Solver.CreateSolver("GLOP")` |
| **PDLP** | 1차(first-order) LP 솔버 | 변수·제약이 매우 큰 LP | `pywraplp.Solver.CreateSolver("PDLP")` |
| **SCIP · CBC · HiGHS · SAT** | MPSolver(`pywraplp`) 래퍼에 물린 MIP 백엔드 | 정수와 연속 변수가 섞인 혼합 정수 계획법(MIP) | `pywraplp.Solver.CreateSolver("SCIP")` — pip 휠에 포함 |
| **MathOpt** | 모델링과 솔버를 분리한 새 계층 | LP·MIP·2차(QP/QCP) 목적·제약, 다목적, SOS·indicator 제약, 솔버 교체(GSCIP·CP-SAT·GLOP·PDLP·GLPK·HiGHS·Gurobi·Xpress·OSQP·ECOS·SCS) | `from ortools.math_opt.python import mathopt` |
| **Routing Library** | 차량 경로 최적화(메타휴리스틱) | TSP, VRP, 용량 제약 CVRP, 시간창 VRPTW, pickup & delivery, 다중 출발지 | `ortools.constraint_solver.pywrapcp` + `routing_enums_pb2` |
| **Assignment · Graph** | 그래프·조합 알고리즘 | 1:1 할당(`SimpleLinearSumAssignment`), 최대 유량(`SimpleMaxFlow`), 최소 비용 흐름(`SimpleMinCostFlow`), 최단 경로 | `ortools.graph.python.linear_sum_assignment`·`max_flow`·`min_cost_flow` |
| **Bin packing · Knapsack** | 전용 알고리즘 | 빈 패킹, 배낭 문제, set covering | `ortools.algorithms.python.knapsack_solver` 등 |

> **확인 메모**: pip 휠 `ortools 9.15.6755`에서 `pywraplp.Solver.CreateSolver()`로 `SCIP`·`CBC`·`SAT`·`HIGHS`·`GLOP`·`PDLP`·`CP-SAT`·`BOP`는 모두 생성됐고, `GUROBI`·`CPLEX`·`XPRESS`는 `None`을 반환했습니다(동적 라이브러리·라이선스 없음).

## 문제 유형별 솔버 선택 가이드

| 하고 싶은 일 | 고를 솔버 | 이렇게 시작 |
| :--- | :--- | :--- |
| 직원 근무표·당직표(교대, 휴무 규칙, 공평 배분) | **CP-SAT** | 하루·교대·사람마다 `new_bool_var`, `sum(...) == 1`, 휴무·연속 근무는 선형 부등식 (예제 1) |
| 작업 순서·기계 배정(Job Shop), 회의실·장비 스케줄 | **CP-SAT** | 구간 변수 + `AddNoOverlap`/`AddNoOverlap2D`, 자원 용량 `AddCumulative` |
| 배송·순회 경로(TSP·VRP·CVRP·VRPTW) | **Routing Library** | 거리 행렬 + `RoutingIndexManager` + `RegisterTransitCallback` (예제 2) |
| 예산·인력·재고 배분, 투자 우선순위(0/1 선택) | **CP-SAT**(순수 정수) 또는 **SCIP**(연속 변수 혼합) | `pywraplp.Solver.CreateSolver("SCIP")`, `IntVar(0, 1)` (예제 3) |
| 연속 변수만 있는 선형 계획(원료 배합·운송·비율) | **GLOP**(대규모는 PDLP) | `NumVar`, `solver.Add(선형식 <= 상수)`, `solver.Minimize`/`Maximize` |
| 1:1 매칭(작업→기계, 인원→좌석·장비) | **Assignment**(`linear_sum_assignment`) — 추가 제약이 있으면 CP-SAT | 비용 행렬 하나로 `SimpleLinearSumAssignment` |
| 최대 유량·최소 비용 흐름(네트워크 관제·배분) | **Graph** | `SimpleMaxFlow`·`SimpleMinCostFlow`에 호를 추가하고 `Solve()` |
| 빈 패킹(컨테이너 적재·서버 통합), 배낭 | **CP-SAT** 또는 `knapsack_solver` | 용량별 빈 변수 + `AddCumulative`, 또는 `KnapsackSolver("multiple_knapsack")` |
| 2차 목적·제약(QP·QCP), 여러 목적을 순위대로 | **MathOpt** | `mathopt.Model()`, 솔버 타입을 enum으로 교체(GSCIP·CP-SAT 등) |
| Gurobi·CPLEX·Xpress 같은 상용 솔버 사용 | **MathOpt** 또는 **MPSolver** | 별도 라이선스와 동적 라이브러리 필요(소스 빌드) |

**고르는 순서**는 단순합니다. "이 문제의 변수가 전부 정수(0/1 포함)인가? → **CP-SAT**. 일부라도 연속(소수·비율)인가? → **MIP(SCIP)**. 순서·경로가 핵심인가? → **Routing Library**." 공식 문서의 MIP 안내도 "정수 선형 문제(ILP)에는 CP-SAT, 정수와 연속이 섞인 MIP에는 SCIP를 권장"이라고 명시합니다.

## 어디에 쓰면 좋을까? (실무 활용처 6선)

1. **근무표·당직표(교대 스케줄링)** — 간호사 3교대, 콜센터 상담원, 보안관제(SOC) 24시간 교대. "매일 각 교대에 정확히 1명", "야간 다음 날 휴무", "주당 최대 5교대", "개인 희망 반영" 같은 규칙을 제약으로 그대로 옮기고, 희망 충족 수나 교대 수 편차를 목적으로 둡니다. 예제 1이 이 시나리오입니다.
2. **배송·순회 경로(VRP)** — 물류센터 1곳에서 고객 N곳을 차량 K대로 도는 최단 경로. 적재량(CVRP)과 방문 시간창(VRPTW)은 `AddDimension`으로 얹습니다. 지점 점검 순회, 방문 영업·설치 기사 스케줄, 검침 경로처럼 "차량·인원이 여러 곳을 순서대로 도는" 일이면 모두 같은 틀입니다.
3. **서버·클라우드 자원 배치** — VM을 물리 서버에 빈 패킹하거나 마이크로서비스 레플리카를 노드에 배치해 최대 부하를 낮추는 문제. 자원(CPU·메모리)을 `AddCumulative`·`AddNoOverlap2D`로 모델링합니다.
4. **작업 일정(Job Shop)** — 설비·작업 순서가 얽힌 생산·배치 일정. 공식 문서의 [Job Shop](https://developers.google.com/optimization/scheduling/job_shop) 예제처럼 작업별 구간 변수를 만들고 기계마다 `AddNoOverlap`을 겁니다. 취약점 점검·패치 작업의 서버별 시간대 배정에도 그대로 씁니다.
5. **예산·포트폴리오 배분** — 한정된 예산과 인력(PM) 안에서 투자 항목을 고르는 0/1 선택. "필수 항목", "선행 조건", "동시 선택 불가" 같은 규칙을 선형 제약 한 줄씩으로 적습니다(예제 3).
6. **창고·배낭·할당·유량** — 트럭·컨테이너 적재(빈 패킹), 짐 선택(배낭), 인원-좌석 1:1 매칭(할당), 파이프라인·네트워크 용량 배분(최대 유량·최소 비용 흐름).

금융권 실무에 빗대면 콜센터·관제센터 교대표, 영업점·지점 순회 점검 일정, 내부감사·취약점 점검 일정 배정, 보안 투자 우선순위 결정처럼 **"사람·시간·예산이 한정된 배정 문제"** 대부분이 이 툴킷의 대상입니다. 엑셀 수작업을 없애는 것보다, 근거 있는 최적안과 "왜 이 배정인지"를 숫자로 설명하는 것이 진짜 효과입니다.

## 바로 따라 하는 Python 실전 활용법 (예제 3선)

### 0) 설치 — `pip install ortools`

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install ortools                # 2026-12-28 기준 9.15.6755
python -c "import ortools; print(ortools.__version__)"
```

> 위 명령을 새 가상환경에서 실행해 **`ortools 9.15.6755`** 설치를 확인했습니다. 이 글의 예제 3개는 모두 **Python 3.12.16 · Linux x86_64 · ortools 9.15.6755**에서 실제로 돌려 아래 출력을 그대로 받은 것입니다. 마지막 줄은 `9.15.6755`를 출력합니다.

pip 휠에 어떤 솔버 백엔드가 들어 있는지 먼저 확인해 봅니다.

```python
from ortools.linear_solver import pywraplp

for name in ["SCIP", "CBC", "SAT", "HIGHS", "GLOP", "PDLP", "CP-SAT", "BOP"]:
    print(name, "OK" if pywraplp.Solver.CreateSolver(name) else "없음")
```

```text
SCIP OK
CBC OK
SAT OK
HIGHS OK
GLOP OK
PDLP OK
CP-SAT OK
BOP OK
```

(`GUROBI`·`CPLEX`·`XPRESS`를 넣으면 "Could not find the Gurobi shared library" 같은 경고와 함께 `없음`이 나옵니다.)

### 예제 1: 직원 근무표·당직표 자동 배정 (CP-SAT)

**문제**: 간호사 5명이 7일 동안 하루 3교대(주간·오후·야간)를 나눠 맡습니다.

- 조건: ① 매일 각 교대는 정확히 1명 ② 한 사람은 하루 최대 1교대 ③ 야간 근무 다음 날은 휴무 ④ 연속 근무는 최대 5일, 주당 최대 5교대 ⑤ 21교대 ÷ 5명 → 각자 4~5교대(공평 배분)
- 목적: 개인 희망 6건의 최대 충족

```python
# 예제 1: 5명·7일·3교대 근무표 자동 배정 (CP-SAT)
from ortools.sat.python import cp_model

NURSES = ["김", "이", "박", "최", "정"]
DAYS = range(7)                       # 월~일
SHIFTS = ["주간", "오후", "야간"]      # shift 0, 1, 2

model = cp_model.CpModel()

# x[n, d, s] = 1 이면 n번 간호사가 d일 s교대 근무
x = {}
for n in range(len(NURSES)):
    for d in DAYS:
        for s in range(len(SHIFTS)):
            x[n, d, s] = model.new_bool_var(f"x_{n}_{d}_{s}")

# 1) 하루의 각 교대는 정확히 1명
for d in DAYS:
    for s in range(len(SHIFTS)):
        model.add(sum(x[n, d, s] for n in range(len(NURSES))) == 1)

# 2) 한 사람은 하루에 최대 1개 교대
for n in range(len(NURSES)):
    for d in DAYS:
        model.add(sum(x[n, d, s] for s in range(len(SHIFTS))) <= 1)

# 3) 야간 근무 다음 날은 휴무 (최소 24시간 휴식)
for n in range(len(NURSES)):
    for d in DAYS[:-1]:
        model.add(x[n, d, 2] + x[n, d + 1, 1] + x[n, d + 1, 2] <= 1)
        model.add(x[n, d, 2] + x[n, d + 1, 0] <= 1)

# 4) 한 사람이 연속으로 일하는 날은 최대 5일
for n in range(len(NURSES)):
    work = [model.new_bool_var(f"work_{n}_{d}") for d in DAYS]
    for d in DAYS:
        model.add(work[d] == sum(x[n, d, s] for s in range(len(SHIFTS))))
    for start in range(0, 7 - 5 + 1):
        model.add(sum(work[start:start + 5]) <= 5)
    model.add(sum(work) <= 5)          # 주당 최대 5교대

# 5) 주당 근무 횟수 공평 배분: 21교대 ÷ 5명 → 각자 4~5교대
for n in range(len(NURSES)):
    model.add(sum(x[n, d, s] for d in DAYS for s in range(len(SHIFTS))) >= 4)

# 6) 개인 희망(요청) — 배정되면 +1
requests = {
    (0, 2, 0): "김: 수요일 주간 희망",
    (0, 3, 0): "김: 목요일 주간 희망",
    (1, 5, 2): "이: 토요일 야간 희망",
    (2, 1, 1): "박: 화요일 오후 희망",
    (3, 6, 0): "최: 일요일 주간 희망",
    (4, 0, 2): "정: 월요일 야간 희망",
}
satisfied = []
for (n, d, s), label in requests.items():
    satisfied.append(x[n, d, s])
model.maximize(sum(satisfied))

solver = cp_model.CpSolver()
solver.parameters.max_time_in_seconds = 10.0
solver.parameters.num_search_workers = 8     # 병렬 탐색
status = solver.solve(model)
print("상태:", solver.status_name(status))
if status in (cp_model.OPTIMAL, cp_model.FEASIBLE):
    print(f"충족된 희망: {int(solver.objective_value)} / {len(requests)}  ({solver.wall_time:.3f}s)")
    print("요일  " + "  ".join(f"{s:4}" for s in SHIFTS))
    for d in DAYS:
        row = []
        for s in range(len(SHIFTS)):
            who = next(n for n in range(len(NURSES)) if solver.value(x[n, d, s]) == 1)
            row.append(f"{NURSES[who]:4}")
        print(f" {d+1}일  " + "  ".join(row))
    print()
    for n in range(len(NURSES)):
        cnt = sum(solver.value(x[n, d, s]) for d in DAYS for s in range(len(SHIFTS)))
        print(f"{NURSES[n]}: 총 {cnt}교대")
    for (n, d, s), label in requests.items():
        print(("  충족 " if solver.value(x[n, d, s]) else "  미충족 ") + label)
```

실행 결과:

```text
상태: OPTIMAL
충족된 희망: 6 / 6  (0.014s)
요일  주간    오후    야간  
 1일  박     이     정   
 2일  이     박     최   
 3일  김     박     이   
 4일  김     정     최   
 5일  정     김     박   
 6일  최     김     이   
 7일  최     박     정   

김: 총 4교대
이: 총 4교대
박: 총 5교대
최: 총 4교대
정: 총 4교대
  충족 김: 수요일 주간 희망
  충족 김: 목요일 주간 희망
  충족 이: 토요일 야간 희망
  충족 박: 화요일 오후 희망
  충족 최: 일요일 주간 희망
  충족 정: 월요일 야간 희망
```

> 탐색 시간(`0.014s`)과 8스레드 병렬 탐색이 고른 근무표 배치는 실행 환경·실행마다 조금씩 달라질 수 있습니다. 최적값(희망 6/6)은 동일합니다.

**포인트**: `cp_model.CpModel()`에 변수 → 제약 → 목적 순으로 쌓고 `CpSolver().solve(model)`로 푸는 4단계가 CP-SAT의 전부입니다. 5×7×3 = 105개 불리언 변수와 규칙 6가지를 넣은 이 문제는 **0.014초**에 `OPTIMAL`로 풀렸습니다. `model.maximize(...)` 대신 `model.minimize(...)`를 쓰면 비용 최소화입니다. 반환 상태는 `solver.status_name(status)`로 `OPTIMAL`·`FEASIBLE`·`INFEASIBLE`·`MODEL_INVALID`·`UNKNOWN`을 확인합니다.

### 예제 2: 배송 차량 경로 최적화 (VRP · 용량 제약)

**문제**: 물류센터(노드 0)에서 고객 8곳에 화물을 보냅니다. 차량 2대, 차량당 적재 한도 30. 모든 고객을 한 번씩 방문하는 총 이동 거리가 가장 짧은 경로 조합을 찾습니다. 좌표는 km 단위 예시 값이고, 거리 행렬은 유클리드 직선거리를 미터 단위 정수로 반올림해 만듭니다(Routing Library는 비용을 **정수**로 받습니다).

```python
# 예제 2: 물류센터 1곳 + 고객 8곳, 차량 2대 배송 경로 최적화 (CVRP)
import math
from ortools.constraint_solver import routing_enums_pb2
from ortools.constraint_solver import pywrapcp

# 노드 0 = 물류센터(Depot), 1~8 = 고객. 좌표는 (x, y) km 단위 예시
NODES = {
    0: (0, 0),    # 물류센터
    1: (2, 1), 2: (4, 0), 3: (5, 3), 4: (7, 2),
    5: (1, 5), 6: (3, 6), 7: (6, 6), 8: (8, 5),
}
DEMANDS = [0, 8, 6, 7, 9, 5, 6, 8, 7]       # 고객별 화물 수량
VEHICLES = 2                                 # 차량 대수
CAPACITY = 30                                # 차량 1대당 적재 한도

def build_distance_matrix():
    matrix = []
    for i in NODES:
        row = []
        for j in NODES:
            (x1, y1), (x2, y2) = NODES[i], NODES[j]
            row.append(int(round(math.hypot(x1 - x2, y1 - y2) * 1000)))  # 미터 단위 정수
        matrix.append(row)
    return matrix

def main():
    distance_matrix = build_distance_matrix()

    # 1) 경로 관리자: 노드 수, 차량 수, 출발지(Depot) 노드 번호
    manager = pywrapcp.RoutingIndexManager(len(distance_matrix), VEHICLES, 0)
    # 2) 라우팅 모델
    routing = pywrapcp.RoutingModel(manager)

    # 3) 이동 거리(비용) 콜백 → 모든 차량의 호 간 비용으로 등록
    def distance_callback(from_index, to_index):
        return distance_matrix[manager.IndexToNode(from_index)][manager.IndexToNode(to_index)]

    transit_index = routing.RegisterTransitCallback(distance_callback)
    routing.SetArcCostEvaluatorOfAllVehicles(transit_index)

    # 4) 적재량 차원(용량 제약) — 차량별 한도 30
    def demand_callback(from_index):
        return DEMANDS[manager.IndexToNode(from_index)]

    demand_index = routing.RegisterUnaryTransitCallback(demand_callback)
    routing.AddDimensionWithVehicleCapacity(
        demand_index,
        0,                        # slack 없음
        [CAPACITY] * VEHICLES,    # 차량별 최대 적재량
        True,                     # 출발 시 누적값 0으로 고정
        "Capacity",
    )

    # 5) 탐색 전략: 초기해 = 최소 호 선택, 개선 = GUIDED_LOCAL_SEARCH
    params = pywrapcp.DefaultRoutingSearchParameters()
    params.first_solution_strategy = routing_enums_pb2.FirstSolutionStrategy.PATH_CHEAPEST_ARC
    params.local_search_metaheuristic = (
        routing_enums_pb2.LocalSearchMetaheuristic.GUIDED_LOCAL_SEARCH
    )
    params.time_limit.FromSeconds(2)

    solution = routing.SolveWithParameters(params)
    if not solution:
        print("해를 찾지 못했습니다.")
        return

    total_distance = 0
    for v in range(VEHICLES):
        index = routing.Start(v)
        route, load = [], 0
        route_distance = 0
        while not routing.IsEnd(index):
            node = manager.IndexToNode(index)
            route.append(node)
            load += DEMANDS[node]
            prev = index
            index = solution.Value(routing.NextVar(index))
            route_distance += routing.GetArcCostForVehicle(prev, index, v)
        route.append(manager.IndexToNode(index))   # 출발지로 복귀
        total_distance += route_distance
        print(f"차량 {v}: {' -> '.join(map(str, route))}")
        print(f"         거리 {route_distance / 1000:.2f} km · 적재 {load}/{CAPACITY}")
    print(f"총 이동 거리: {total_distance / 1000:.2f} km")
    print("상태:", routing.status())

if __name__ == "__main__":
    main()
```

실행 결과:

```text
차량 0: 0 -> 5 -> 6 -> 7 -> 8 -> 0
         거리 22.00 km · 적재 26/30
차량 1: 0 -> 1 -> 3 -> 4 -> 2 -> 0
         거리 15.68 km · 적재 30/30
총 이동 거리: 37.69 km
상태: 1
```

**검산**: 고객 8곳을 두 차량에 나누는 254가지 분할과 각 경로 순열을 전부 계산한 최소 총거리가 **37,689m(37.69km)**로, 2초 탐색 결과와 일치했습니다. `routing.status()`의 `1`은 `ROUTING_SUCCESS`(유효한 해를 찾음)입니다. Routing Library는 메타휴리스틱이라 시간 제한 안의 최선해를 주고 최적을 보장하지는 않으므로, 중요한 결과라면 시간을 늘리거나 이렇게 검산·하한 비교를 붙입니다.

**핵심 API 4줄**: `RoutingIndexManager(노드 수, 차량 수, 출발 노드)` → `RoutingModel(manager)` → `RegisterTransitCallback(거리 콜백)` → `SetArcCostEvaluatorOfAllVehicles(인덱스)`. 용량 제약은 `AddDimensionWithVehicleCapacity(..., [30]*2, ..., "Capacity")`로 차원 하나만 얹으면 됩니다. 시간창(VRPTW)은 같은 `AddDimension`에 누적 시간 콜백을 넣고 각 노드의 `CumulVar`에 `SetRange(시작, 종료)`를 걸어 확장합니다. 시간 제한은 `params.time_limit.FromSeconds(2)`입니다.

### 예제 3: 한정된 예산·시간 안에서 이익 최대화 (정수 계획법 · `pywraplp`)

**문제**: 보안팀이 후보 사업 7개 중에서 **예산 100(백만원)·인력 20(인월) 안**에서 기대 효과 합계가 가장 큰 조합을 고릅니다.

- 규칙 ① ISMS-P 인증 대응은 필수 ② EDR 교체와 DR 센터는 동시 선택 불가 ③ 망분리 개선은 취약점 진단 자동화가 먼저 있어야 함

```python
# 예제 3: 한정된 예산·인력으로 보안 투자 우선순위 정하기 (정수 계획법 · pywraplp)
from ortools.linear_solver import pywraplp

# 후보 사업: (이름, 비용[백만원], 투입 인월[PM], 기대 효과[점])
PROJECTS = [
    ("EDR 교체",            45, 6, 30),
    ("DR 센터 구축",        55, 8, 40),
    ("취약점 진단 자동화",  25, 4, 22),
    ("전 직원 보안 교육",   15, 3, 10),
    ("ISMS-P 인증 대응",    30, 5, 20),
    ("모의해킹 점검",       20, 4, 16),
    ("망분리 환경 개선",    40, 9, 28),
]
BUDGET = 100      # 백만원
PM_LIMIT = 20     # 인월

def solve(backend: str, integer: bool):
    solver = pywraplp.Solver.CreateSolver(backend)
    if solver is None:
        raise RuntimeError(f"{backend} 솔버를 만들 수 없습니다")

    # integer=True → 0/1 정수 변수, False → 0~1 연속 변수(LP 완화)
    var_type = solver.IntVar if integer else solver.NumVar
    x = [var_type(0, 1, f"x{i}") for i in range(len(PROJECTS))]

    solver.Add(sum(c * x[i] for i, (_, c, _, _) in enumerate(PROJECTS)) <= BUDGET)
    solver.Add(sum(p * x[i] for i, (_, _, p, _) in enumerate(PROJECTS)) <= PM_LIMIT)

    # 규칙 1: ISMS-P 인증 대응(4)은 필수
    solver.Add(x[4] == 1)
    # 규칙 2: EDR 교체(0)와 DR 센터(1)는 같은 예산 항목이라 동시 선택 불가
    solver.Add(x[0] + x[1] <= 1)
    # 규칙 3: 망분리 개선(6)을 하려면 취약점 진단 자동화(2)가 먼저 있어야 함
    solver.Add(x[6] <= x[2])

    solver.Maximize(sum(v * x[i] for i, (_, _, _, v) in enumerate(PROJECTS)))
    status = solver.Solve()
    return solver, x, status

solver, x, status = solve("SCIP", integer=True)
print("SCIP 상태:", status, "(0=OPTIMAL, 1=FEASIBLE)")
if status in (pywraplp.Solver.OPTIMAL, pywraplp.Solver.FEASIBLE):
    chosen = [PROJECTS[i][0] for i in range(len(PROJECTS)) if x[i].solution_value() > 0.5]
    cost = sum(PROJECTS[i][1] for i in range(len(PROJECTS)) if x[i].solution_value() > 0.5)
    pm = sum(PROJECTS[i][2] for i in range(len(PROJECTS)) if x[i].solution_value() > 0.5)
    print(f"선택: {', '.join(chosen)}")
    print(f"총 효과 {solver.Objective().Value():.0f}점 · 비용 {cost}백만원/{BUDGET} · 인력 {pm}/{PM_LIMIT} PM")

# 교차 검증: 같은 모델을 CP-SAT 백엔드로도 풀어 본다
solver2, x2, status2 = solve("SAT", integer=True)
print(f"SAT 백엔드: 상태 {status2} · 목표값 {solver2.Objective().Value():.0f}")

# 참고: LP 완화(연속 변수) — 정수해의 상한(upper bound)을 준다
solver_lp, x_lp, status_lp = solve("GLOP", integer=False)
print(f"GLOP LP 완화: 목표값 {solver_lp.Objective().Value():.2f} (정수 제약을 푼 상한)")
print("  완화 해:", {PROJECTS[i][0]: round(x_lp[i].solution_value(), 2) for i in range(len(PROJECTS))})
```

실행 결과:

```text
SCIP 상태: 0 (0=OPTIMAL, 1=FEASIBLE)
선택: EDR 교체, 취약점 진단 자동화, ISMS-P 인증 대응
총 효과 72점 · 비용 100백만원/100 · 인력 15/20 PM
SAT 백엔드: 상태 0 · 목표값 72
GLOP LP 완화: 목표값 76.18 (정수 제약을 푼 상한)
  완화 해: {'EDR 교체': 0.0, 'DR 센터 구축': 0.45, '취약점 진단 자동화': 1.0, '전 직원 보안 교육': 0.0, 'ISMS-P 인증 대응': 1.0, '모의해킹 점검': 1.0, '망분리 환경 개선': 0.0}
```

**포인트**:

- `SCIP` 백엔드로 얻은 최적해는 **72점**(EDR 교체·취약점 진단 자동화·ISMS-P 인증 대응, 비용 100/100, 인력 15/20 PM)입니다. 7개 선택지를 전수 확인(128가지)한 값과 같습니다.
- 같은 모델을 `SAT` 백엔드(`CreateSolver("SAT")`, CP-SAT 기반)로도 풀어 **72점**으로 교차 검증했습니다.
- `GLOP`으로 변수를 연속형(0~1)으로 바꿔 푼 **LP 완화**는 76.18점으로, 정수해의 **상한(upper bound)** 입니다. "완화 76.18 vs 정수해 72"의 차이는 정수 제약 때문에 포기한 4.18점이라는 뜻입니다.
- `solver.Solve()`의 반환값은 `0=OPTIMAL`, `1=FEASIBLE`, `2=INFEASIBLE`(이 환경에서 확인)입니다. `FEASIBLE`은 시간 제한 등으로 **최적 보장 없이 찾은 유효해**이므로, `status`를 확인하지 않고 `solution_value()`를 쓰면 안 됩니다.

## 운영 · 실무 도입 시 꼭 챙길 주의사항

- **시간 제한은 선택이 아니라 필수**: CP-SAT는 `solver.parameters.max_time_in_seconds = 10.0`, Routing은 `params.time_limit.FromSeconds(2)`, `pywraplp`는 `solver.SetTimeLimit(밀리초)`. 제한이 없으면 큰 문제에서 탐색이 끝없이 이어질 수 있습니다. 상태가 `FEASIBLE`(MIP)나 `ROUTING_SUCCESS`(Routing)면 "시간 안의 최선해"일 뿐 최적 증명이 아닙니다. CP-SAT 진행 로그는 `solver.parameters.log_search_progress = True`.
- **CP-SAT는 정수 변수만 다룹니다**: `new_int_var(0, 2.5)`처럼 소수를 넣으면 `TypeError: incompatible constructor arguments ... Domain(arg0: int, arg1: int)`가 납니다. 금액은 원·센트, 시간은 분·초 단위로 **스케일링**해서 정수로 넣으세요(예: 0.5시간 → 30분, 3.5% → 35). 반올림한 계수는 최적해를 아주 조금 바꿀 수 있으니 스케일 기준을 코드 주석·문서에 남깁니다. 소수 연산이 꼭 필요하면 `NumVar` + SCIP/GLOP, 또는 MathOpt를 씁니다.
- **해가 없을 때(INFEASIBLE)는 제약을 의심**: CP-SAT는 `status_name(status)`가 `INFEASIBLE`이면 제약이 서로 모순이라는 뜻이고, 시간 안에 해를 못 찾으면 `UNKNOWN`입니다. `log_search_progress`로 어느 제약에서 막히는지 보고, `model.add_assumption(...)`으로 의심 제약을 표시한 뒤 `solver.sufficient_assumptions_for_infeasibility()`로 충돌 원인을 찾는 방법이 있습니다. MIP/`pywraplp`는 `solver.Solve() == 2`(`INFEASIBLE`)로 구분합니다. 실무에서는 제약을 하나씩 빼며 "최소 모순 집합"을 찾는 편이 빠릅니다.
- **Python·OS 지원 버전과 v9.15 변경점**: PyPI `ortools 9.15.6755`는 **Python 3.9~3.14**를 지원하고(3.8 지원 제거), Linux x86_64/aarch64·macOS x86_64/arm64·Windows x64 휠 34개가 올라와 있습니다. v9.15의 주요 변화는 Python 3.14 지원, **SCIP 10.0.0·HiGHS 1.12.0** 반영, CP-SAT의 `no_overlap_2d` 개선·실험적 **집합 변수(set variables)** 지원·LRAT 증명, Routing 샘플 재작성, MathOpt의 XPressMP 로딩, Gurobi 12·13 지원입니다. 다음 메이저 **`v10.0-rc.1`(2026-11-24, 프리릴리스)** 은 C++20·JDK 21·Python 3.10 이상을 요구하고 Python 바인딩을 SWIG에서 pybind11로 바꾸는 큰 변경이 있어, 운영에는 아직 9.15를 쓰고 `requirements.txt`에 `ortools==9.15.6755`처럼 **버전을 고정**하는 편이 안전합니다.
- **외부 솔버는 라이선스가 다릅니다**: pip 휠에는 무료 오픈소스 백엔드(CP-SAT·GLOP·PDLP는 구글 Apache-2.0, SCIP는 Apache-2.0, HiGHS는 MIT, CBC는 EPL-2.0)가 함께 들어 있습니다. Gurobi·CPLEX·Xpress는 **상용 라이선스**와 동적 라이브러리가 따로 필요하고(이 환경에서 `CreateSolver("GUROBI")`는 `None`과 함께 "Could not find the Gurobi shared library" 로그를 냈습니다), 공식 문서도 "외부 솔버와 쓰려면 소스에서 빌드"라고 안내합니다. 회사 정책상 상용 솔버·클라우드 OR API(Google Cloud 최적화 서비스)를 쓰면 비용·데이터 반출 검토가 필요합니다.
- **보안·데이터 경계**: OR-Tools 라이브러리는 **내 컴퓨터 안에서 솔버를 실행**하고 모델·데이터를 외부로 보내지 않습니다. 다만 공식 문서가 함께 안내하는 "Google's Operations Research API"는 클라우드 유료 서비스라 근무표·고객 주소 같은 민감 데이터를 그대로 보내면 안 됩니다. 사내망에서는 pip 휠을 내부 미러에서 설치하고, 근무표 결과 파일은 개인정보가 섞이지 않도록 이름 대신 사번·별칭으로 저장하세요.
- **결과를 그대로 믿지 말고 검증 코드를 붙이세요**: 이 글의 예제 1은 "야간 다음 날 휴무·연속 5일·4~5교대"를 풀이 후 `solver.value()`로 다시 세어 확인했고, 예제 2는 전수 검산(37.689km), 예제 3은 전수 확인(72점)과 LP 상한(76.18)으로 검증했습니다. 실무에서는 ① 제약 위반 검사 함수 ② 작은 인스턴스 전수 검산 ③ 목적값 하한·상한 비교 중 하나는 자동 테스트로 남기길 권합니다.
- **재현성**: CP-SAT와 Routing 모두 병렬 탐색(예: `num_search_workers = 8`)을 쓰면 같은 최적값이라도 근무표·경로 배치가 실행마다 달라질 수 있습니다. "같은 입력 → 같은 표"가 필요하면 `num_search_workers = 1`로 고정하고, 자동화 파이프라인에서는 해시로 결과를 비교하기보다 목적값과 제약 충족 여부로 비교하세요.
- **라이선스 고지**: OR-Tools 본체는 Apache-2.0으로 상업적 사용·수정·재배포가 가능하며, 배포 시 저작권·라이선스 고지와 `LICENSE` 사본을 유지하면 됩니다. 함께 링크된 SCIP·HiGHS·CBC 등은 각자 라이선스가 있어 재배포 시 고지가 필요합니다.

## 오늘의 실무 포인트 (인사이트)

**첫째, 어려운 건 '푸는 것'이 아니라 '규칙을 글로 적는 것'입니다.** 예제 1은 105개 불리언 변수를 0.014초에 풀었습니다. 반나절 걸리던 근무표를 만드는 데 걸리는 시간은 솔버의 계산 시간이 아니라 "야간 다음 날은 꼭 쉬어야 하는가", "주말 근무는 어떻게 공평하게 나누는가" 같은 **암묵적 규칙을 명시적 제약으로 바꾸는 시간**입니다. 솔버를 도입한 조직이 얻는 진짜 자산은 근무표가 아니라 **규칙이 문서화된 모델**입니다. 규칙이 바뀌면 제약 한 줄만 고치면 됩니다.

**둘째, 보안·금융 업무에는 '세 가지 모델링 문장'만 있으면 바로 쓸 수 있습니다.** ① **누가 언제 어디를 맡을까** → CP-SAT 근무표·당직표(교대표, 점검 일정), ② **어떤 순서로 어디를 돌까** → Routing Library(지점·지사 순회 점검, 취약점 점검 일정, 현장 지원 방문), ③ **한정된 돈과 사람을 어디에 쓸까** → MIP/CP-SAT(보안 투자 우선순위, 감사 계획 배분). 세 문장에 맞춰 문제를 분해하면 "AI에게 물어보기"보다 재현 가능하고 설명 가능한 답이 나옵니다.

**셋째, 솔버 선택과 검증이 결과의 품질을 가릅니다.** 같은 문제라도 CP-SAT(정수 제약), SCIP(MIP), GLOP(LP 완화)로 푸는 속도와 보장이 다르고, LP 완화값(76.18)과 정수해(72)의 차이처럼 "얼마나 최적에 가까운지"를 숫자로 말할 수 있어야 합니다. 또 Routing Library는 메타휴리스틱이라 최적을 보장하지 않으므로, 작은 문제에서는 전수 검산(37.689km)으로 신뢰를 쌓고 큰 문제에서는 시간 제한과 상태 확인, 제약 위반 검사로 품질을 지키세요. **"결과 표가 나왔다"가 아니라 "왜 이 표가 최선인지"를 말할 수 있을 때 최적화가 업무 도구가 됩니다.**

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요? 회사에서 상업적으로 써도 되나요?

네. OR-Tools 본체는 **Apache-2.0** 라이선스(상업 사용·수정·재배포 가능, 저작권·라이선스 고지 유지)이고 `pip install ortools` 패키지에 들어 있는 CP-SAT·GLOP·PDLP·SCIP·HiGHS·CBC 등 오픈소스 백엔드도 무료입니다. 다만 Gurobi·CPLEX·Xpress는 상용 라이선스가 따로 필요하고, 공식 문서의 클라우드 "OR API" 서비스는 별도 유료 서비스입니다.

### Q. Python 버전과 설치 요구사항은? v10.0은 써도 되나요?

2026-12-28 기준 PyPI 최신은 **`ortools 9.15.6755`**이고 **Python 3.9~3.14**(CPython, 3.8 이하 미지원)를 지원합니다. Linux x86_64·aarch64, macOS x86_64·arm64, Windows x64 휠이 제공됩니다. `v10.0-rc.1`은 2026-11-24 공개된 **프리릴리스**로 C++20·JDK 21·Python 3.10 이상을 요구하고 Python 바인딩을 pybind11로 바꾸는 등 변경이 크므로 아직 운영에는 쓰지 말고, `pip install ortools==9.15.6755`처럼 버전을 고정하세요.

### Q. CP-SAT, SCIP(MPSolver), GLOP 중 어떤 걸 골라야 하나요?

공식 문서 기준으로 **정수 변수만 있는 문제(ILP, 0/1 선택, 스케줄링)는 CP-SAT**, **정수와 연속 변수가 섞인 MIP는 SCIP**, **연속 변수만 있는 LP는 GLOP**(변수·제약이 매우 크면 PDLP)입니다. CP-SAT는 정수만 다루지만 스케줄링 제약(`AddNoOverlap` 등)과 병렬 탐색이 강해 순수 정수 문제에서는 보통 CP-SAT가 빠릅니다. `pywraplp`에서 `CreateSolver("SCIP")`가 실패하는 배포판이 흔해 공식 Python MIP 예제도 `CreateSolver("SAT")`(CP-SAT 백엔드)를 쓰지만, 이 글에서 쓴 9.15.6755 pip 휠에는 SCIP이 포함돼 있습니다.

### Q. 비용·확률·비율 같은 소수(실수) 데이터는 어떻게 넣나요?

CP-SAT는 정수만 받기 때문에 **스케일링**이 답입니다. 예를 들어 금액은 원·센트 단위로, 시간은 분·초 단위로, 비율은 0.01%=1처럼 정수로 곱해 넣습니다. 반올림 오차는 최적해에 영향을 줄 수 있으니 스케일 기준을 코드에 주석으로 남기세요. 소수를 그대로 다뤄야 하면 `pywraplp`의 `NumVar`(GLOP·SCIP)나 MathOpt를 쓰면 됩니다. 예제 3처럼 LP 완화를 함께 풀어 정수해와의 차이(gap)를 보는 것도 좋은 점검법입니다.

### Q. 해가 없다(INFEASIBLE)고 나오면 어떻게 디버깅하나요?

먼저 상태를 정확히 구분하세요. CP-SAT는 `solver.status_name(status)`가 `INFEASIBLE`(제약이 서로 모순)인지 `UNKNOWN`(시간 안에 해를 못 찾음)인지 알려 주고, `pywraplp`는 `solver.Solve()` 반환값 `2`가 `INFEASIBLE`입니다. `log_search_progress = True`로 로그를 보거나, 제약을 하나씩 빼며 **최소 모순 집합**을 찾고, CP-SAT에서는 `add_assumption()`으로 표시한 제약들 중 충돌 원인을 `sufficient_assumptions_for_infeasibility()`로 확인할 수 있습니다. 실무에서는 "필수 인원 > 가용 인원", "휴무 규칙과 최소 근무 일수가 양립 불가" 같은 데이터 오류가 원인인 경우가 많습니다.

### Q. 문제가 커서 시간이 오래 걸리면 어떻게 하나요?

① **시간 제한을 반드시 걸고** 그 안의 최선해를 받습니다(`max_time_in_seconds`, `time_limit.FromSeconds`, `SetTimeLimit`). ② Routing은 `PATH_CHEAPEST_ARC` 같은 초기해 전략 + `GUIDED_LOCAL_SEARCH` 같은 개선 메타휴리스틱을 지정하고 시간을 늘려 갑니다. ③ CP-SAT는 `add_hint()`로 좋은 초기해(예: 지난주 근무표)를 주고, 병렬 스레드(`num_search_workers`)를 씁니다. ④ 문제를 기간·지역·차량군으로 나눠 순차 푸는 분해(rolling horizon)도 효과적입니다. ⑤ 결과는 `status`와 제약 위반 검사로 확인하세요.

## 공식 링크 모음

- GitHub 저장소: [google/or-tools](https://github.com/google/or-tools) · [Releases](https://github.com/google/or-tools/releases) · [v9.15 릴리스 노트](https://github.com/google/or-tools/releases/tag/v9.15) · [v10.0-rc.1(프리릴리스)](https://github.com/google/or-tools/releases/tag/v10.0-rc.1) · [Issues](https://github.com/google/or-tools/issues) · [Discussions](https://github.com/google/or-tools/discussions) · [LICENSE(Apache-2.0)](https://github.com/google/or-tools/blob/main/LICENSE) · [Python 예제 디렉터리](https://github.com/google/or-tools/tree/main/examples/python) · [shift_scheduling_sat.py](https://github.com/google/or-tools/blob/main/examples/python/shift_scheduling_sat.py)
- 공식 문서: [OR-Tools 문서 홈](https://developers.google.com/optimization/) · [시작 가이드](https://developers.google.com/optimization/introduction/get_started) · [Python 시작하기](https://developers.google.com/optimization/introduction/python) · [Python 설치(pip)](https://developers.google.com/optimization/install/python) · [Release notes](https://developers.google.com/optimization/support/release_notes)
- 솔버 가이드: [CP-SAT Solver](https://developers.google.com/optimization/cp/cp_solver) · [직원 근무표(Employee Scheduling)](https://developers.google.com/optimization/scheduling/employee_scheduling) · [Job Shop Scheduling](https://developers.google.com/optimization/scheduling/job_shop) · [Vehicle Routing(VRP)](https://developers.google.com/optimization/routing/vrp) · [CVRP(용량)](https://developers.google.com/optimization/routing/cvrp) · [VRPTW(시간창)](https://developers.google.com/optimization/routing/vrptw) · [Dimensions(누적 제약)](https://developers.google.com/optimization/routing/dimensions) · [TSP](https://developers.google.com/optimization/routing/tsp)
- LP·MIP·할당·유량: [LP 예제](https://developers.google.com/optimization/lp/lp_example) · [Glop](https://developers.google.com/optimization/lp/glop) · [MIP(정수 계획)](https://developers.google.com/optimization/mip/integer_opt) · [MathOpt](https://developers.google.com/optimization/math_opt) · [Assignment(할당)](https://developers.google.com/optimization/assignment/assignment_example) · [Maximum Flow(최대 유량)](https://developers.google.com/optimization/flow/maxflow) · [Knapsack(배낭)](https://developers.google.com/optimization/pack/knapsack) · [Bin Packing(빈 패킹)](https://developers.google.com/optimization/bin/bin_packing) · [Google Cloud 최적화 서비스](https://developers.google.com/optimization/service)
- 패키지·API 참조: [PyPI `ortools`](https://pypi.org/project/ortools/) · [cp_model API 문서](https://or-tools.github.io/docs/pdoc/ortools/sat/python/cp_model.html) · [pywraplp API 문서](https://or-tools.github.io/docs/pdoc/ortools/linear_solver/pywraplp.html)

> 기준: 저장소 메타데이터(별 **15,757** · 포크 **2,725** · 구독자 323 · `open_issues_count` 141 = 열린 이슈 92 + 열린 PR 49 · 닫힌 이슈 3,289 · 닫힌 PR 1,202(병합 920) · 기여자 API 190명(익명 포함 244명) · 생성 2015-02-21 10:25 KST · `pushed_at` 2026-12-24 22:55 KST · 최신 커밋 `017b6e2` · 기본 브랜치 `main` · 저장소 크기 약 1.26GiB · 라이선스 Apache-2.0 · 안정 릴리스 `v9.15`(2026-01-13 00:38 KST) · 프리릴리스 `v10.0-rc.1`(2026-11-24 02:40 KST))는 2026-12-28 00:03 KST GitHub API로 확인했습니다. 예제 3개는 Python 3.12.16·Linux x86_64·`ortools 9.15.6755`에서 직접 실행했고, 예제 2는 전수 검산(37,689m), 예제 3은 전수 확인(72점)과 GLOP LP 완화(76.18)로 교차 검증했습니다. 본문의 공식 문서·GitHub·PyPI 링크는 2026-12-28 00:07 KST 기준 HTTP 200을 확인했습니다.
