---
layout: post
title: "[오픈소스 추천] donnemartin/system-design-primer — 시스템 설계 주제 15개·문제 풀이 14개·Anki 56장을 담은 교과서형 면접 가이드 (★ 382,082 · CC BY 4.0)"
description: "대규모 시스템 설계와 면접 준비를 위한 교과서형 저장소. 시스템 설계 주제 15개, 문제 풀이 14개, Python 예제 1,062줄, Anki 56장을 실측 수와 함께 정리하고 CC BY 4.0 라이선스와 system-design-101과의 차이를 비교합니다."
date: 2026-12-30 06:38:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "SystemDesign", "시스템설계", "면접준비", "Anki", "소프트웨어아키텍처"]
image:
  path: /images/system-design-primer-2026-12-30.png
  alt: "donnemartin/system-design-primer 대표 이미지 — 지구본(CDN 엣지)에서 화살표가 그려진 로드 밸런서 상자로 이어지고, 여러 대의 애플리케이션 서버, 컨베이어 벨트 모양의 메시지 큐, 데이터베이스 원통, 캐시 칩, 톱니바퀴 워커 장비가 파스텔 색 연결선으로 이어진 시스템 설계 아키텍처 개념 일러스트(텍스트 없음)"
permalink: /system-design-primer-interview-guide/
---

지난 글에서 도식 400장으로 시스템 설계 주제를 훑는 [ByteByteGoHq/system-design-101](/bytebytego-system-design-101-visual-guides/)을 소개했습니다. 그림 한 장으로 감을 잡는 데는 그만이지만 “왜 이 선택이 저 선택보다 나은가”, “트래픽이 10배 늘면 어디부터 병목인가”, “면접에서 어떤 순서로 말해야 하는가”까지 채워 주지는 않습니다. 그 빈칸을 2017년부터 채워 온 저장소가 [donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer)입니다.

저장소 소개글은 **“Learn how to design large-scale systems. Prep for the system design interview. Includes Anki flashcards.”** — 대규모 시스템을 설계하는 법을 배우고, 시스템 설계 면접을 준비하도록 도우며, Anki 플래시카드까지 들어 있다는 뜻입니다. README의 Motivation 절도 두 문장으로 시작합니다. “Learn how to design large-scale systems.” 그리고 “Prep for the system design interview.”

저장소는 **2017년 2월 27일 01:15 KST**에 만들어졌고(첫 커밋 `976d90f`는 2017-02-26 22:08 KST), 이 글을 쓰는 **2026년 12월 30일 06:45 KST** 기준 별 **382,082**개 · 포크 **59,672**개 · 구독자 **6,934**명입니다. GitHub가 감지한 주 언어는 **Python**이고, 라이선스 칸에는 **NOASSERTION**이라고 적혀 있지만 실제 `LICENSE.txt` 원문은 **CC BY 4.0**입니다. 이 글에서는 저장소를 직접 클론해 센 숫자로 무엇이 들어 있는지 정리하고, system-design-101과 무엇이 다른지, 라이선스와 주의사항, 실무 인사이트까지 이어 가겠습니다.

> **이미지 안내**: 맨 위 대표 이미지는 이 글을 위해 새로 만든 AI 개념 일러스트(1344×756, 텍스트·로고 없음)입니다. 본문의 시스템 구성도는 저장소 README 첫머리에 걸린 `images/jj3A5N8.png`(1234×1666, “Design a system that scales to millions of users on AWS”)를 투명 배경만 흰색으로 합성해 실은 것이며, 원저작자는 Donne Martin, 라이선스는 CC BY 4.0, 출처는 donnemartin/system-design-primer입니다(합성 사실 표시).

## 3줄 핵심 요약

- **2017년 공개된 시스템 설계 면접·입문 교과서**: ★ **382,082** · 포크 **59,672** · 기여자 **121명** · 커밋 **343개** · Python · **CC BY 4.0** · 최신 커밋 `ae9bbd7`(2026-03-20 10:52 KST). README 1,839줄(약 12,029단어)에 시스템 설계 주제 **15개**, 문제 풀이 **14개**(시스템 설계 8 + 객체지향 6), 추가 질문 **23개**, 실세계 아키텍처 **20개**, 회사 아키텍처 **23개**, 엔지니어링 블로그 **40개**가 들어 있습니다.
- **트레이드오프 중심 서술 + 풀이 + 암기 카드**: 주제마다 장단점(`Disadvantage(s)` 항목 24곳)과 더 읽을 자료(20곳)가 붙어 있고, 문제마다 Step 1~4(요구사항·제약 → 고수준 설계 → 핵심 컴포넌트 → 확장) 풀이 README 8편 2,855줄, Python 풀이·스니펫 14개 모듈 1,062줄, Jupyter 노트북 6개, **Anki 플래시카드 3종 56장**(42+8+6)이 그대로 들어 있습니다.
- **라이선스는 CC BY 4.0 — 출처를 밝히면 재사용 가능**: GitHub API에는 `Other` / `NOASSERTION`으로 나오지만 `LICENSE.txt` 원문은 CC BY 4.0(출처 표시)입니다. 지난 글 system-design-101의 CC BY-NC-ND 4.0(비영리·변형 금지)과 달리 도식과 본문을 복사·수정해 다시 올릴 수 있습니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer) · 기본 브랜치 `master` · **2017-02-27 01:15 KST** 생성 · 저장소 크기 **11,273 KB** · 작업 트리 **139개 파일·13,584,837 bytes(약 13.0 MB)** · GitHub 주제 13개(`design`, `design-patterns`, `design-system`, `development`, `interview`, `interview-practice`, `interview-questions`, `programming`, `python`, `system`, `web`, `web-application`, `webapp`) · Discussions 없음 · 홈페이지 없음 |
| 별 · 포크 · 이슈 | ★ **382,082** · 포크 **59,672** · 구독자 **6,934** · `open_issues_count` **670** = **열린 이슈 296 + 열린 PR 374** · 이슈 누적 **425**(열린 296 + 닫힌 129) · PR 누적 **778**(열린 374 + 병합 210 + 닫힌 194) · 기여자 REST API **121명**(`donnemartin` 175커밋, `satob` 10, `fluency03` 6, 나머지는 대부분 1~2커밋) — 2026-12-30 06:45 KST GitHub API 조회 |
| 커밋 · 릴리스 | 누적 커밋 **343개**(`master`) · 브랜치 **2개**(`master`, `develop` — `develop`은 2020-07-07 이후 갱신 없이 `master`보다 41커밋 뒤) · 릴리스 **0개** · 태그 **1개**(`pre-2026-refresh`, 현재 `master` 최신 커밋을 가리킴) · 첫 커밋 `976d90f`(2017-02-26 22:08 KST, “Initial commit”) · 최신 커밋 `ae9bbd7`(**2026-03-20 10:52 KST**, “Fix link for UDP vs TCP (#1153)”) · 마지막 병합 PR #1153(2026-03-20) · API `pushed_at` 2026-09-15 10:10 KST |
| 언어 · 라이선스 | GitHub 언어 **Python**(57,260 bytes) + Shell(1,192 bytes) — `.gitattributes`가 `*.ipynb`를 Python으로 지정 · **CC BY 4.0**(`LICENSE.txt`·README 하단, Copyright 2017 Donne Martin) → GitHub API `license: Other` / SPDX **`NOASSERTION`** |
| 내용 규모 | README **1,839줄**·약 **12,029단어**(109,830 bytes) · H2 섹션 29개 · 외부 링크 352개 · 주제 15개 · 문제 풀이 14개 · 추가 질문 23개 · Anki **56장** · Python 26개 파일(그중 14개 모듈 **1,062줄**) · 노트북 6개 · 다이어그램 이미지 59개 · OmniGraffle 원본 17개 |
| 만든 곳 | **Donne Martin**([@donnemartin](https://github.com/donnemartin)) — GitHub 프로필 “Tech Lead @facebook”, README 라이선스 절에도 “my employer (Facebook)”라고 명시 · 2017년 개인 프로젝트로 시작 · 자매 저장소 [interactive-coding-challenges](https://github.com/donnemartin/interactive-coding-challenges)(★ 32,032) |

> **숫자 이야기**: `open_issues_count` 670은 이슈 296개와 PR 374개의 합입니다(GitHub은 PR도 이슈로 셉니다). 이슈만 세면 296개, PR만 세면 374개입니다.
>
> **최신 커밋 3월, `pushed_at` 9월**: `master`의 최신 커밋은 2026-03-20이지만 API의 `pushed_at`은 2026-09-15입니다. 태그(`pre-2026-refresh`) 같은 다른 ref가 푸시된 시각으로 보이며, `master` 내용 변경은 3월이 마지막입니다. 2026년 4월 이후 올라온 PR은 아직 병합되지 않았습니다.
>
> **커밋 343개와 별 38만 개**: 커밋의 92%(317개)가 2017~2020년에 몰려 있고, 2021년 이후 커밋은 26개입니다. 그중 2026년 커밋 7개는 모두 링크·문법 수정입니다. 별 수는 “얼마나 많은 사람이 참고했는가”이지 “지금도 활발한가”가 아닙니다.
>
> **Python 26개 파일**: 12개는 빈 `__init__.py`이고, 코드가 든 모듈은 14개(1,062줄)입니다. 객체지향 설계 6문제의 `.py` 파일은 빈 메서드를 둔 연습용 뼈대이고, 해답 코드는 `.ipynb` 안에 있습니다.

## 프로젝트 소개: 2017년에 쓴 ‘시스템 설계 교과서’

### 만든 사람과 배경 — Donne Martin

저장소는 2017년 2월 26일 Donne Martin이 “Initial commit”(`976d90f`)으로 시작한 개인 프로젝트입니다. GitHub 프로필 소개는 **“Tech Lead @facebook”**이고, README 라이선스 절에도 “Because this is my personal repository, the license you receive to my code and resources is from me and not my employer (Facebook).”라고 적어 라이선스가 개인에게서 온다고 선을 그어 두었습니다.

README의 Credits 절은 이 저장소가 참고한 자료를 밝힙니다 — Hired in tech, Cracking the Coding Interview, High Scalability, checkcheckzz/system-design-interview, shashank88/system_design, mmcgrana/services-engineering, System design cheat sheet, A distributed systems reading list, Cracking the system design interview. 각 주제와 풀이 곳곳에도 “Source(s) and further reading” 링크가 붙어 있어, 원래는 **“웹에 흩어진 좋은 자료를 한곳에 모은 정리 노트”**에서 출발했음을 알 수 있습니다(README: “There are a vast number of resources scattered throughout the web on system design principles. This repo is an organized collection of resources to help you learn how to build systems at scale.”).

자매 저장소로 코딩 인터뷰용 [interactive-coding-challenges](https://github.com/donnemartin/interactive-coding-challenges)(★ 32,032)가 있고, 이쪽에는 Coding Anki 덱이 하나 더 있습니다.

### 어떻게 공부하도록 설계됐나 — Study guide와 4단계 답변 프레임

README는 “무엇을 얼마나 봐야 하나”에 대한 답을 **Study guide** 표로 먼저 줍니다. 면접까지 남은 시간에 따라 세 가지 경로를 제시합니다.

| 구간 | 목표 | 문제 풀이 |
| :--- | :--- | :--- |
| **Short** | 시스템 설계 주제를 넓게(breadth) | 몇 문제(some) |
| **Medium** | 넓게 + 약간 깊게 | 많은 문제(many) |
| **Long** | 넓게 + 더 깊게 | 대부분의 문제(most) |

표에는 “시스템 설계 주제 훑기”, “지원할 회사의 엔지니어링 블로그 몇 편 읽기”, “실세계 아키텍처 몇 편 읽기”, “면접 질문 접근법 복습하기”처럼 세 구간 모두에 해당하는 항목과, 문제 풀이량만 구간별로 달라지는 항목이 나뉘어 있습니다. “면접에서 여기 있는 모든 것을 알아야 하나요?”라는 질문에는 **“No, you don't need to know everything here to prepare for the interview”**라고 답합니다. 경력·직무·회사·운에 따라 요구가 다르니 전부 외우지 말라는 것입니다.

면접 답변은 4단계로 진행하도록 안내합니다(README의 “How to approach a system design interview question”). “시스템 설계 면접은 열린 대화(open-ended conversation)이고, 이끄는 것은 지원자”라는 전제입니다.

1. **Step 1 — Outline use cases, constraints, and assumptions**: 사용 사례·제약·가정을 정리합니다. “누가 쓸 것인가”, “얼마나 많은 사용자·데이터·초당 요청인가”, “읽기 대 쓰기 비율은”, “입력과 출력은 무엇인가” 같은 8가지 질문이 예시로 붙습니다.
2. **Step 2 — Create a high level design**: 주요 컴포넌트와 연결을 스케치하고 근거를 댑니다.
3. **Step 3 — Design core components**: 핵심 컴포넌트를 파고듭니다. 예시는 URL 단축 서비스(Pastebin/Bit.ly)로, MD5·Base62 해시, 해시 충돌, SQL 또는 NoSQL, 데이터베이스 스키마, API·객체지향 설계까지 이어집니다.
4. **Step 4 — Scale the design**: 주어진 제약에서 병목을 찾아 로드 밸런서·수평 확장·캐시·샤딩 같은 해법과 **트레이드오프**를 논합니다. “Everything is a trade-off.”

여기에 **Back-of-the-envelope calculations**(종이 위 어림 계산)가 붙습니다. 부록(Appendix)의 **Powers of two table**(2의 거듭제곱 ↔ KB·MB·GB·TB)과 **Latency numbers every programmer should know**가 재료입니다. 예를 들면 L1 캐시 참조 0.5ns, 메인 메모리 참조 100ns, SSD에서 4KB 랜덤 읽기 150µs, 같은 데이터센터 왕복 500µs, 미국 캘리포니아→네덜란드→캘리포니아 패킷 왕복 150ms입니다. 함께 적힌 “Handy metrics”는 HDD 30MB/s, 1Gbps 이더넷 100MB/s, SSD 1GB/s, 메인 메모리 4GB/s, 세계 왕복 초당 6~7회, 데이터센터 안 왕복 초당 2,000회입니다.

README 끝의 **Under development**에는 MapReduce 분산 컴퓨팅, Consistent hashing, Scatter gather 세 주제가 “아직 쓰는 중”으로 남아 있습니다(2017년 공개 이후 끝내 채워지지 않은 항목입니다).

### 저장소 구조 — 파일 지도

| 경로 | 들어 있는 것 | 실측 |
| :--- | :--- | ---: |
| `README.md` | 본문·목차 전체 | 1,839줄 · 109,830 bytes |
| `solutions/system_design/` | 시스템 설계 문제 8개 + 템플릿(`template`) | 풀이 README 8편 2,855줄 · PNG 22개 · `.graffle` 16개 · Python 8모듈 |
| `solutions/object_oriented_design/` | 객체지향 설계 문제 6개 | 노트북 6개(1,038줄) + `.py` 뼈대 6개 |
| `resources/flash_cards/` | Anki 덱 3개 | `.apkg` 3개 · 카드 56장 |
| `images/` | README 도식 이미지 | 36개(31 PNG + 5 JPG, 8.5 MB) |
| `README-ja.md` · `README-zh-Hans.md` · `README-zh-TW.md` | 저장소에 병합된 번역 3종 | 137,561 / 101,490 / 126,363 bytes |
| `TRANSLATIONS.md` | 번역 상태표 | 19개 언어(완료 3 · 진행 2 · 중단 14) |
| `generate-epub.sh` · `epub-metadata.yaml` | Pandoc으로 EPUB 생성 | README와 풀이를 합쳐 `README.epub` |
| `CONTRIBUTING.md` · `.github/PULL_REQUEST_TEMPLATE.md` | 기여 규칙 | GitHub Actions 워크플로 없음 |

전체 작업 트리는 **139개 파일**입니다. Markdown 23개, Python 26개, 노트북 6개, PNG 54개·JPG 5개, OmniGraffle(`.graffle`) 17개, Anki 덱(`.apkg`) 3개, 셸 스크립트 1개, YAML 1개, TXT 1개(LICENSE), 설정 파일 2개가 전부입니다.

## 무엇이 들어 있나 — 주제 15개·문제 풀이 14개·Anki 56장·Python 1,062줄

![시스템 설계 다이어그램: Client에서 DNS와 CDN을 거쳐 Load Balancer, Web Server, Write API·Read API, Memory Cache, SQL Write Master-Slave·SQL Read Replicas·NoSQL·Object Store로 이어지고 Worker Service와 Queue, Sharding·Federation이 가지로 뻗는 구성도](/images/system-design-primer-diagram-2026-12-30.png)

*▲ README 첫머리에 걸린 도식 `images/jj3A5N8.png`(1234×1666), “Design a system that scales to millions of users on AWS”. Client → DNS·CDN → Load Balancer → Web Server → Write API·Read API → Memory Cache → SQL Write Master-Slave·SQL Read Replicas·NoSQL·Object Store, 그리고 Worker Service·Queue와 Sharding·Federation까지 한 장에 담았습니다. 이미지: Donne Martin, donnemartin/system-design-primer, CC BY 4.0(투명 배경을 흰색으로 합성).*

### 1. 시스템 설계 주제 15개 — 장단점을 함께 읽는 색인

README의 “Index of system design topics”는 “Summaries of various system design topics, including pros and cons. **Everything is a trade-off**. Each section contains links to more in-depth resources.”라는 문장으로 시작합니다. 목차 81줄이 가리키는 본문 주제 섹션 15개는 이렇습니다.

| # | 주제 | 다루는 내용 |
| ---: | :--- | :--- |
| 1 | Performance vs scalability | 성능(작업 단위 시간)과 확장성(부하 증가 시 처리 능력)의 구분 |
| 2 | Latency vs throughput | 지연 시간과 처리량 |
| 3 | Availability vs consistency | CAP 정리, CP(일관성·분할 내성)와 AP(가용성·분할 내성) |
| 4 | Consistency patterns | Weak · Eventual · Strong consistency |
| 5 | Availability patterns | Fail-over(active-passive·active-active), Replication(master-slave·master-master), Availability in numbers(nines) |
| 6 | Domain name system | DNS 계층 구조와 동작, 단점 |
| 7 | Content delivery network | Push CDN과 Pull CDN |
| 8 | Load balancer | Active-passive·active-active, Layer 4·Layer 7, Horizontal scaling |
| 9 | Reverse proxy (web server) | 리버스 프록시와 로드 밸런서의 차이 |
| 10 | Application layer | Microservices, Service Discovery |
| 11 | Database | RDBMS(복제·Federation·Sharding·Denormalization·SQL tuning), NoSQL(Key-value·Document·Wide column·Graph), SQL or NoSQL |
| 12 | Cache | Client·CDN·Web server·Database·Application caching, 갱신 전략 Cache-aside·Write-through·Write-behind·Refresh-ahead |
| 13 | Asynchronism | Message queues, Task queues, Back pressure |
| 14 | Communication | HTTP, TCP, UDP, RPC, REST와 “RPC vs REST calls comparison” |
| 15 | Security | 보안 주제와 추가 자료 |

각 주제에는 `Disadvantage(s)`로 시작하는 장단점 항목이 붙어 있습니다(README 전체 24곳). 예를 들어 로드 밸런서 절의 “Disadvantage(s): load balancer”는 로드 밸런서가 단일 장애점이 될 수 있고 성능 병목이 될 수 있다는 점을 짚습니다. `Source(s) and further reading` 절은 README 전체에 20곳, 외부 링크는 352개(이 중 146개가 `http://`)이고 이미지 참조는 10곳입니다. 주제 순서 자체가 답변 순서의 힌트입니다 — 확장성·지연 → 일관성·가용성 → DNS·CDN·로드 밸런서·프록시 → 애플리케이션·DB·캐시·비동기·통신 → 보안.

### 2. 문제 풀이 14개 — 시스템 설계 8 + 객체지향 6

“System design interview questions with solutions” 절에는 풀이까지 들어 있는 문제가 8개, “Object-oriented design interview questions with solutions” 절에는 6개가 있습니다(이 절에는 “Note: This section is under development”라고 적혀 있습니다). 풀이는 모두 `solutions/` 아래 폴더로 이어집니다.

| 유형 | 문제 | 풀이 분량 |
| :--- | :--- | ---: |
| 시스템 설계 | Design Pastebin.com (or Bit.ly) | README 332줄 |
| 시스템 설계 | Design the Twitter timeline and search (or Facebook feed and search) | README 333줄 |
| 시스템 설계 | Design a web crawler | README 353줄 |
| 시스템 설계 | Design Mint.com | README 441줄 |
| 시스템 설계 | Design the data structures for a social network | README 349줄 |
| 시스템 설계 | Design a key-value store for a search engine (query cache) | README 306줄 |
| 시스템 설계 | Design Amazon's sales ranking by category feature | README 338줄 |
| 시스템 설계 | Design a system that scales to millions of users on AWS | README 403줄 |
| 객체지향 설계 | Design a hash map | 노트북 121줄 |
| 객체지향 설계 | Design a least recently used cache (LRU cache) | 노트북 141줄 |
| 객체지향 설계 | Design a call center | 노트북 206줄 |
| 객체지향 설계 | Design a deck of cards | 노트북 195줄 |
| 객체지향 설계 | Design a parking lot | 노트북 204줄 |
| 객체지향 설계 | Design a chat server | 노트북 171줄 |

시스템 설계 풀이 8편은 모두 Step 1~4 구성(요구사항·제약 → 고수준 설계 → 핵심 컴포넌트 → 확장)을 따르고, 문제마다 다이어그램 원본(`.graffle`)과 PNG, 코드 스니펫이 붙습니다. 풀이 README 8편의 분량은 합계 **2,855줄**로, 한 문제가 300~440줄쯤 됩니다. 8편 모두 중국어 간체 번역(`README-zh-Hans.md`)이 함께 들어 있습니다.

객체지향 6문제는 Jupyter 노트북(`.ipynb`)이 해답입니다. 노트북 1개는 마크다운 4칸 + 코드 1칸(5셀) 구성으로, 앞 세 칸에 제목·제약과 가정·“Solution” 안내가 있고 코드 칸이 `%%writefile lru_cache.py`처럼 답안 파일을 씁니다. 같은 폴더의 `.py` 파일은 메서드 본문이 비어 있는 연습용 뼈대이니, 실행할 답안은 노트북에서 꺼내 써야 합니다.

### 3. 추가 질문 23개 · 실세계 아키텍처 20개 · 회사 아키텍처 23개 · 엔지니어링 블로그 40개

풀이가 없는 연습용 목록도 두껍습니다. 부록(Appendix)과 본문에 이렇게 들어 있습니다.

| 목록 | 개수 | 예시 |
| :--- | ---: | :--- |
| Additional system design interview questions | **23** | Dropbox 같은 파일 동기화, Google 같은 검색 엔진, Google Docs, Redis 같은 key-value 저장소, Memcached, Amazon 추천 시스템, WhatsApp 채팅, Instagram 사진 공유, Facebook 뉴스피드·타임라인·채팅·그래프 검색, CloudFlare 같은 CDN, 트렌딩 토픽, 랜덤 ID 생성(Snowflake), 상위 k 요청, 멀티 데이터센터, 멀티플레이 카드 게임, 가비지 컬렉션, API 레이트 리미터, 주식 거래소 |
| Real world architectures | **20** | MapReduce, Spark, Storm, Bigtable, HBase, Cassandra, DynamoDB, MongoDB, Spanner, Memcached, Redis, GFS, HDFS, Chubby, Dapper, Kafka, Zookeeper |
| Company architectures | **23** | Amazon, Dropbox, ESPN, Google, Instagram, Facebook(TAO·memcached·사진 저장소), Netflix, Pinterest, Salesforce, Stack Overflow, Twitter, Uber, WhatsApp, YouTube 등 |
| Company engineering blogs | **40** | Airbnb, AWS, Dropbox Tech, Etsy Code as Craft, Facebook Engineering, GitHub Engineering, Google Research, High Scalability, Instagram Engineering, LinkedIn Engineering, Netflix Tech Blog, Slack Engineering, Spotify Labs, Stripe Engineering, Uber Engineering 등 |

추가 질문 23개는 “질문 + 참고 링크”만 있고 풀이는 직접 해 보는 형태입니다. 실세계·회사 아키텍처 목록은 2011~2017년 무렵 High Scalability 글과 컨퍼런스 발표·논문이 많아, 최신 사례보다는 **고전 아키텍처 사례집**으로 보는 편이 맞습니다.

### 4. Anki 플래시카드 3종 56장

README의 “Anki flashcards” 절은 간격 반복(spaced repetition)으로 개념을 외우도록 [Anki](https://apps.ankiweb.net/) 덱 3개(`.apkg`)를 제공합니다. 앱으로 직접 열어 카드 수와 앞면 제목을 세어 보니 모두 **56장**이었습니다.

| 덱 | 파일 | 카드 수 | 카드 앞면에 담긴 것 |
| :--- | :--- | ---: | :--- |
| System Design | `System Design.apkg` | **42** | Performance vs scalability부터 RPC vs REST 비교까지 핵심 개념(캐시 전략, SQL or NoSQL, HTTP/TCP/UDP/RPC/REST, Powers of two, latency numbers, MD5·Base62·HATEOAS 등) |
| System Design Exercises | `System Design Exercises.apkg` | **8** | 시스템 설계 문제 8개(Design Mint.com, Pastebin, Amazon sales rank, web crawler, social network, Twitter timeline, key-value cache, AWS 확장) |
| OO Design | `OO Design.apkg` | **6** | 객체지향 설계 문제 6개(deck of cards, call center, hash map, LRU cache, online chat, parking lot) |
| **합계** | | **56** | |

읽는 것만으로는 손에 붙지 않는 용어·수치(예: “L1 캐시 0.5ns”, “Refresh-ahead 캐시 갱신”)를 출퇴근길에 카드로 돌리기 좋습니다. 개념만 빠르게 돌리려면 `System Design.apkg` 하나만, 문제 연습까지 하려면 나머지 두 덱을 함께 가져오면 됩니다.

### 5. Python 코드·노트북·EPUB 실측

직접 클론한 `master`(커밋 `ae9bbd7`)에서 센 값입니다. 재현 명령은 아래와 같습니다.

```bash
git clone --depth 1 https://github.com/donnemartin/system-design-primer.git
cd system-design-primer

wc -l -w -c README.md            # 1839줄 12029단어 109830 bytes
grep -c '^## ' README.md         # H2 섹션 29개
grep -oE '\]\(https?://' README.md | wc -l   # 외부 링크 352개
find . -name '*.py' -not -path './.git/*' | wc -l   # 26개 (__init__.py 12개 포함)
find . -name '*.ipynb' -not -path './.git/*' | wc -l # 6개
find solutions -name '*.png' | wc -l  # 22개
```

- **Python 26개 파일 = `__init__.py` 12개 + 코드 모듈 14개(1,062줄)**. 14개 모듈은 객체지향 풀이 뼈대 6개, 시스템 설계 스니펫 4개(`*_snippets.py`), MapReduce 스니펫 4개(`*_mapreduce.py`, `pastebin.py`)입니다. 가장 큰 파일은 `parking_lot.py` 125줄, 가장 작은 파일은 `web_crawler_mapreduce.py` 25줄입니다.
- **의존성 파일이 없습니다.** `requirements.txt`도 `pyproject.toml`도 없고, 4개 MapReduce 모듈이 `from mrjob.job import MRJob`을 import합니다. 실제로 `python3 solutions/system_design/pastebin/pastebin.py`를 돌려 보면 `ModuleNotFoundError: No module named 'mrjob'`로 멈춥니다(`pip install mrjob` 필요).
- **나머지는 실행해도 조용합니다.** 객체지향 `.py` 6개와 스니펫 4개를 `python3`로 실행하면 오류 없이 끝나지만 출력은 없습니다(클래스·메서드 정의가 전부이고, 일부 메서드 본문은 `pass`입니다). 노트북 6개도 코드가 1칸뿐이라, “실습 프로젝트”라기보다 **면접 답안용 코드 조각**으로 읽어야 합니다.
- **노트북 6개**는 합계 1,038줄이고, 모두 `%%writefile`로 파일을 쓰는 1셀짜리 코드입니다.
- **EPUB 생성 스크립트** `generate-epub.sh`는 `pandoc --metadata-file=epub-metadata.yaml --metadata=lang:...`으로 README(또는 README+풀이)를 `README.epub`로 묶습니다. 메타데이터 파일의 날짜는 `date: 2018`입니다.

### 6. 번역 — 일본어·중국어 3종만 저장소에, 한국어는 2017년부터 In Progress

README 첫 줄에는 영어를 포함해 20개 언어 링크가 늘어서 있고, `TRANSLATIONS.md`가 상태를 정리합니다. **Live(저장소에 병합)** 3개는 일본어(`README-ja.md`), 중국어 간체(`README-zh-Hans.md`), 중국어 번체(`README-zh-TW.md`)입니다. **In Progress** 2개는 한국어와 러시아어이고, 나머지 **14개 언어는 Stalled**(유지관리자 없음)입니다.

한국어는 2017년 9월 15일 열린 이슈 [#102 “Korean Translation”](https://github.com/donnemartin/system-design-primer/issues/102)(책임자 bonomoon, mingrammer / 댓글 16개 / 마지막 갱신 2026-03-05)과 2017년 9월 16일 올라온 PR [#103 “kr: Add Korean translation”](https://github.com/donnemartin/system-design-primer/pull/103)(커밋 56개·파일 17개 / 미병합 / 마지막 갱신 2020-07-05 00:24 KST)이 아직 열려 있습니다. 번역 포크 [mingrammer/system-design-primer](https://github.com/mingrammer/system-design-primer)의 `korean` 브랜치에는 `README-kr.md`(106,549 bytes)가 있지만, 마지막 커밋이 2018-07-22이고 포크의 마지막 푸시도 2019-12-22라 지금의 영문 README와는 차이가 큽니다. **저장소에 병합된 한국어 번역은 없습니다.**

## system-design-101과 뭐가 다를까?

지난 글의 [ByteByteGoHq/system-design-101](/bytebytego-system-design-101-visual-guides/)과 나란히 놓으면 차이가 선명합니다.

| 항목 | ByteByteGoHq/system-design-101 (32편) | donnemartin/system-design-primer (이 글) |
| :--- | :--- | :--- |
| 성격 | 도식 400장 카탈로그(가이드 인덱스) | 글로 읽는 교과서 + 문제 풀이 |
| 분량 | 가이드 400편 · 본문 76,307단어(편당 중앙값 184단어) | README 1,839줄·12,029단어 + 풀이 README 8편 2,855줄 |
| 주제 구성 | 15개 카테고리 · 400편 | 시스템 설계 주제 15개 섹션(장단점·추가 자료 포함) |
| 면접 연습 | 400개 제목을 범위 점검표로 활용 | 4단계 답변 프레임 + 풀이 14개 + 추가 질문 23개 |
| 코드 | README 목차를 만드는 TypeScript 1개 | Python 14개 모듈 1,062줄 + 노트북 6개 |
| 암기 | 없음 | Anki 덱 3종 56장 |
| 실무 사례 | Real World Case Studies 32편 | 실세계 아키텍처 20개 · 회사 아키텍처 23개 · 엔지니어링 블로그 40개 |
| 라이선스 | CC BY-NC-ND 4.0(출처 표시·비영리·변형 금지) | CC BY 4.0(출처 표시만) |
| 최신 커밋 | 2026-12-27 `8b7c285` | 2026-03-20 `ae9bbd7` |
| 별 · 포크 | ★ 91,990 · 포크 10,240 | ★ 382,082 · 포크 59,672 |
| 만든 곳 | ByteByteGo(Alex Xu·Sahn Lam) | Donne Martin(개인) |

둘은 경쟁 관계라기보다 역할이 다릅니다. system-design-101이 **지도**(무엇을 알아야 하는지 한눈에 훑는 도식 목차)라면, system-design-primer는 **교과서와 문제집**(왜 그런지, 숫자를 어떻게 계산하는지, 면접에서 어떤 순서로 말하는지)입니다. 처음 보는 주제는 101의 도식으로 감을 잡고, 깊이와 연습은 primer로 채운 뒤, 최신 사례와 수치는 공식 문서·엔지니어링 블로그로 보완하는 조합이 효율적입니다. 라이선스도 달라서, 재사용이 필요하면 두 저장소의 차이를 먼저 확인해야 합니다(101은 NC-ND, primer는 BY).

## 라이선스 · 활용 시 꼭 챙길 주의사항

### 1. CC BY 4.0 — 출처만 밝히면 복사·수정·상업 이용까지 허용

`LICENSE.txt` 원문은 이렇습니다.

> I am providing code and resources in this repository to you under an open source license. Because this is my personal repository, the license you receive to my code and resources is from me and not my employer (Facebook).
>
> Copyright 2017 Donne Martin
>
> Creative Commons Attribution 4.0 International License (CC BY 4.0)

README 하단의 License 절에도 같은 내용과 [CC BY 4.0 원문](https://creativecommons.org/licenses/by/4.0/) 링크가 있습니다. 조항을 풀어 쓰면 이렇습니다(법률 자문이 아니므로 이용 전 원문 확인이 필요합니다).

| 요소 | 뜻 | 이 저장소에 적용하면 |
| :--- | :--- | :--- |
| **BY** (Attribution) | 저작자 표시, 라이선스 링크, 변경 여부 표시 | “Donne Martin, system-design-primer”를 출처로 밝히고 라이선스(CC BY 4.0) 링크를 건다. 변형했다면 변경 사실도 적는다 |
| **NC** (비영리) | CC BY 4.0에는 **없는** 조항 | 광고 붙은 블로그·유료 자료·사내 교육 자료에도 쓸 수 있다 |
| **ND** (변형 금지) | CC BY 4.0에는 **없는** 조항 | 번역·요약·도식 수정·재편집도 허용된다 |

정리하면 **개인 학습은 물론 블로그·강의·사내 문서·상업 자료에 복사·수정·번역해 써도 되고, 조건은 출처 표시(BY)입니다.** 다만 출처를 밝히지 않거나 라이선스 링크를 빼면 조건 위반입니다. 이 글 본문의 도식도 투명 배경을 흰색으로 합성해 싣고 캡션에 저작자·출처·라이선스·변경 사실을 적었습니다. 같은 CC BY 4.0인데도 GitHub API에 `NOASSERTION`으로 보이는 이유는 아래에 설명합니다.

### 2. GitHub에는 NOASSERTION으로 보이는 이유

GitHub API의 `license` 필드는 `Other` / SPDX **`NOASSERTION`**으로 나옵니다. 라이선스가 없다는 뜻이 아닙니다. GitHub의 라이선스 자동 판별이 `LICENSE.txt`를 표준 라이선스 전문과 맞추지 못해 `Other`로 분류한 것으로 보입니다. `LICENSE.txt`는 Creative Commons의 표준 전문이 아니라 “개인 저장소이며 라이선스가 고용주(Facebook)의 것이 아니다”라는 머리말이 붙은 365 bytes짜리 짧은 고지문이고, 그 안에 “Creative Commons Attribution 4.0 International License (CC BY 4.0)”이라고 분명히 적혀 있습니다. **판단은 API 칸이 아니라 `LICENSE.txt` 원문을 기준으로** 해야 합니다.

### 3. 인용할 때 적는 출처 문구 예시

CC BY 4.0이 요구하는 것은 저작자·저작물 이름·라이선스·원문 위치·변경 여부입니다. 예를 들어 이렇게 적습니다.

> Donne Martin, “system-design-primer” (github.com/donnemartin/system-design-primer), CC BY 4.0. 변경: 원본 도식의 투명 배경을 흰색으로 합성.

문서·슬라이드·블로그 어디에 쓰든 이 정도의 문구와 라이선스 링크([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))를 함께 두면 조건을 갖춥니다. 코드 스니펫을 쓸 때도 같은 원칙이고, 출처를 적는 것 외에 추가 허락을 구할 필요는 없습니다.

### 4. 외부 링크·인용 자료는 라이선스가 따로다

저장소의 CC BY 4.0은 Donne Martin이 쓴 본문·도식·코드에 적용됩니다. README에는 외부 링크가 **352개**(그중 146개가 `http://`) 있고, 대부분 High Scalability 블로그, 회사 엔지니어링 블로그, YouTube 강연, `research.google.com` 논문 PDF, Wikipedia·gist 같은 제3자 자료를 가리킵니다. “Credits and sources are provided throughout this repo.”라고 적힌 만큼 이 자료들의 저작권은 각 원저작자에게 있습니다. **외부 링크의 내용을 복사해 싣기 전에는 그 자료의 라이선스·이용약관을 따로 확인해야 합니다.** 링크만 거는 것은 문제가 되지 않습니다.

### 5. 내용 신선도 — 뼈대는 2017~2018년, 2021년 이후 커밋은 26개

- 커밋 343개를 연도로 나누면 2017년 185개, 2018년 61개, 2019년 32개, 2020년 39개로 **2017~2020년이 317개(92%)**입니다. 2021년 5개, 2022년 6개, 2023년 1개, 2024년 3개, 2025년 4개, 2026년 7개를 합쳐 **2021년 이후는 26개**입니다.
- 2026년 커밋 7개는 모두 링크·문법 수정입니다(예: “Fix link for UDP vs TCP (#1153)”, “Fix broken link to PayPal Developer Blog (#1189)”, “Fix URL for Layer 4 load balancing (#1181)”). 본문의 뼈대는 2017~2018년에 쓰였고, `epub-metadata.yaml`의 `date`도 2018입니다.
- **최신 주제는 없습니다.** README에서 Kubernetes·Serverless·LLM·생성형 AI를 찾으면 0건이고(Microservices 절의 2017년 서술만 남아 있음), AI 시대의 시스템 설계(벡터 DB·LLM 게이트웨이·GPU 스케줄링 등)는 다루지 않습니다.
- “Latency numbers every programmer should know” 같은 수치는 오래된 하드웨어 기준이므로, 실제 어림 계산에는 최신 수치를 대입해 보세요.
- 반대로 **CAP 정리, DNS, 로드 밸런서, 캐시 전략, 메시지 큐, DB 복제·샤딩, HTTP/TCP/UDP/REST 같은 기초 개념은 시간이 지나도 유효합니다.** 2017년 글을 뼈대로, 2026년 시각의 사례를 덧붙여 읽는 것이 맞습니다.

### 6. 이슈·PR 적체 — 열린 PR 374개, 마지막 병합은 2026-03-20

- 열린 이슈 **296개**, 열린 PR **374개**입니다. 누적으로 PR은 778개 중 210개가 병합됐고 194개는 병합되지 않고 닫혔습니다.
- **마지막으로 병합된 PR은 #1153(2026-03-20 10:52 KST)**입니다. 이후에도 PR은 계속 올라옵니다 — 가장 최근 PR은 #1473(2026-12-29 00:37 KST)이고, 2026년 12월 한 달에만 새 PR이 21건 올라왔지만 4월 이후 병합된 PR은 없습니다.
- 2025년 5월 이슈 #1080 “Project Revival & New Home for System Design Primer”는 커뮤니티 포크를 새 보금자리로 제안했다가 2025-05-21에 닫혔습니다. 현재 `master` 최신 커밋에는 `pre-2026-refresh`라는 태그가 붙어 있지만, 저장소 안에 관련 설명 문서는 없습니다.
- 기여하려면 `CONTRIBUTING.md`를 따릅니다. fork → 기능 브랜치 → PR, 번역 PR은 언어 코드 접두사(`es: Improve grammar` 같은 형식)를 붙이고 해당 언어 유지관리자를 지정하며, **한 PR에는 한 언어만** 수정합니다. PR 적체가 심하니 병합까지 오래 걸릴 수 있다는 점을 감안하세요.

### 7. 보안·실행 관점

- **자동 실행 코드가 없습니다.** `.github/`에는 `PULL_REQUEST_TEMPLATE.md` 하나뿐이고 GitHub Actions 워크플로·훅·설치 스크립트가 없습니다. 클론해 읽는 것만으로는 아무것도 실행되지 않습니다.
- 실행할 수 있는 것은 셸 스크립트 `generate-epub.sh`(Pandoc 필요)와 Python 스니펫뿐입니다. Python 4개 모듈은 `mrjob`이 필요하고, `requirements.txt`가 없어 의존성은 직접 확인해야 합니다.
- README 외부 링크 352개 중 **146개가 `http://`(비암호화)** 이고, 2011~2017년 글이 많아 죽은 링크도 섞여 있습니다. 최근 PR들이 바로 그 링크들을 고치고 있습니다. 출처를 확인하기 전에는 링크를 눌러 내려받은 파일을 실행하지 마세요.
- 텔레메트리·네트워크 호출·계정 요구가 없습니다. Anki 덱(`.apkg`)은 Anki 앱에서 여는 카드 뭉치입니다.

### 8. 숫자 읽는 법

- `open_issues_count` 670은 **이슈 296 + PR 374**입니다. 이슈 수만 보려면 296, PR만 보려면 374입니다.
- 별·포크·이슈·구독자 수치는 **2026-12-30 06:45 KST** GitHub API 스냅샷입니다. 수시로 변합니다.
- `wc -w` 기준 12,029단어에는 마크다운 기호와 링크 URL도 포함됩니다. “본문 단어 수”와는 다를 수 있습니다.
- 기여자 121명은 REST API(기본 브랜치) 기준이고, 커밋 343개와는 다릅니다. `donnemartin` 한 사람이 175커밋(51%)을 올렸습니다.

## 오늘의 실무 포인트 (인사이트)

- **“Everything is a trade-off”를 문장으로 익히자.** 15개 주제는 모두 장단점(`Disadvantage(s)` 항목 24곳)을 달고 있습니다. 설계 리뷰에서 “이 선택의 단점은 무엇이고, 어떤 조건이 바뀌면 뒤집히는가”를 묻는 체크리스트로 그대로 씁니다. “로드 밸런서 단일 장애점”, “캐시 무효화 전략별 실패 모드” 같은 질문은 이 저장소의 문장을 그대로 가져다 쓸 수 있습니다.
- **4단계 답변 프레임은 설계 문서에도 통한다.** Step 1 사용 사례·제약·가정 → Step 2 고수준 설계 → Step 3 핵심 컴포넌트 → Step 4 확장. ADR(Architecture Decision Record)이나 설계 리뷰 문서의 목차를 이 순서로 잡으면 빠진 항목이 줄어듭니다. “Step 4에서 바로 최종 설계로 뛰지 말라”는 README의 경고는 리뷰에도 그대로 적용됩니다.
- **백오브더엔벨로프 숫자 몇 개는 외워 두면 대화가 빨라진다.** L1 캐시 0.5ns, 메인 메모리 100ns, SSD 4KB 랜덤 읽기 150µs, 같은 데이터센터 왕복 500µs, 캘리포니아↔네덜란드 왕복 150ms. 1Gbps 회선으로 1KB 보내는 데 10µs, 데이터센터 안 왕복은 초당 2,000회, 세계 왕복은 초당 6~7회. 용량 질문이 나오면 Powers of two table(2^20≈100만, 2^30≈10억, 2^40≈1조)로 바로 환산합니다.
- **별 38만 개보다 ‘마지막 커밋’을 보라.** 마지막 내용 변경이 2026-03-20이고 2021년 이후 커밋은 26개뿐입니다. 이 저장소는 “새 소식을 따라가는 곳”이 아니라 “기초를 다지는 곳”으로 쓰고, 바뀌는 영역(클라우드 네이티브·AI 시스템)은 다른 자료로 채우세요. 이 블로그의 [오픈소스 추천](/category/github-picks/) 시리즈에 있는 system-design-101처럼 최신 시각의 도식 자료와 조합하면 좋습니다.
- **라이선스는 API 칸이 아니라 원문 파일로 판단한다.** GitHub API `license`가 NOASSERTION이어도 `LICENSE.txt`에는 CC BY 4.0이 적혀 있습니다. CC BY 4.0(출처 표시)과 CC BY-NC-ND 4.0(비영리·변형 금지)은 완전히 다르므로, 재사용 전에 `LICENSE.txt` 원문의 조항과 Credits·외부 링크를 확인하세요.
- **PR을 낸다면 적체를 각오한다.** 열린 PR이 374개이고 마지막 병합이 2026-03-20입니다. 번역 PR은 언어 접두사·유지관리자 지정·한 PR에 한 언어라는 `CONTRIBUTING.md` 규칙을 지켜야 합니다.
- **Anki 덱 3종 56장은 출퇴근길 암기용으로 딱 맞는다.** 개념 42장, 문제 8장, 객체지향 6장. 문제 풀이 전에 개념 덱부터 돌리면 용어가 손에 붙어 본문 읽는 속도가 달라집니다.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요?

네. 저장소·README·풀이·Anki 덱 모두 무료이고 계정도 필요 없습니다. CC BY 4.0이므로 출처 표시를 지키면 재사용도 무료입니다. 유료 멤버십이나 스폰서 링크는 README에 없습니다. 다만 README에 링크된 외부 강의·영상·논문·블로그는 각자 조건이 다르니 따로 확인해야 합니다.

### Q. 라이선스가 NOASSERTION으로 나오는데, 실제로는 무엇인가요?

**CC BY 4.0**입니다. `LICENSE.txt`와 README 하단의 License 절이 “Creative Commons Attribution 4.0 International License (CC BY 4.0)”, “Copyright 2017 Donne Martin”이라고 명시합니다. GitHub API `license` 필드가 `Other` / `NOASSERTION`으로 나오는 것은 자동 판별이 `LICENSE.txt`의 고지문 형식을 표준 라이선스 전문과 맞추지 못한 결과로 보이며, 라이선스가 없다는 뜻이 아닙니다.

### Q. 다이어그램·본문을 블로그나 회사 자료에 써도 되나요?

CC BY 4.0(출처 표시)이라 가능합니다. 저작자(Donne Martin)·원문 링크·라이선스(CC BY 4.0)를 밝히고, 수정했다면 변경 사실도 적으세요. 비영리·변형 금지 조항이 없으므로 광고 붙은 블로그·유료 강의·사내 교육 자료에도 쓸 수 있습니다. 단 README에 링크된 **외부 자료**는 라이선스가 따로이니 그 내용은 복사하지 말고 링크만 거세요.

### Q. 한국어 번역이 있나요?

저장소에 병합된 한국어 번역은 **없습니다**. `TRANSLATIONS.md`에 Korean이 “In Progress”로 있고, 2017-09-15에 열린 이슈 #102와 2017-09-16에 올라온 PR #103(커밋 56개·파일 17개, 미병합)이 아직 열려 있습니다. 번역 포크 `mingrammer/system-design-primer`의 `korean` 브랜치에 `README-kr.md`(106,549 bytes)가 있지만 마지막 커밋이 2018-07-22라 현재 영문 README와는 차이가 큽니다. 실용적으로는 브라우저 번역을 쓰거나, 용어는 영어 그대로 두고 읽는 편을 권합니다(용어를 영어로 두는 편이 검색에도 유리합니다).

### Q. 풀이 코드는 실제로 돌아가나요?

완성된 애플리케이션이 아니라 **면접 답안용 코드 조각**입니다. 직접 실행해 보니 이렇습니다.

- Python 14개 모듈(1,062줄) 중 4개는 `mrjob`(하둡 스트리밍 MapReduce)을 import하고 `requirements.txt`가 없어, `pastebin.py`는 `ModuleNotFoundError: No module named 'mrjob'`로 멈춥니다. `pip install mrjob`이 필요합니다.
- 객체지향 `.py` 6개와 스니펫 4개는 `python3`로 오류 없이 실행되지만 클래스 정의 위주라 출력은 없습니다. 객체지향 6문제의 해답은 같은 폴더의 `.ipynb`에 있습니다.

### Q. 면접 준비에 얼마나 써야 하나요?

README의 Study guide가 기준을 줍니다. 시간이 짧으면 **넓게 + 몇 문제**, 중간이면 **넓게 + 약간 깊게 + 많은 문제**, 길면 **넓게 + 더 깊게 + 대부분의 문제**입니다. “여기 있는 모든 것을 알아야 하나요?”라는 질문에는 “No, you don't need to know everything here to prepare for the interview”라고 답합니다. 경력·직무·회사에 따라 요구가 다르니, 풀이 14개와 추가 질문 23개 중 지원 직무와 가까운 것부터 고르는 편이 효율적입니다.

### Q. system-design-101과 뭐가 다른가요?

위의 비교표에서 다뤘습니다. 101은 도식 400장의 시각 카탈로그(CC BY-NC-ND 4.0)이고, primer는 글·풀이·Anki 카드가 있는 교과서(CC BY 4.0)입니다. 101로 넓게 훑고 primer로 깊이와 연습을 채우는 조합을 권합니다. 101 글은 [ByteByteGoHq/system-design-101](/bytebytego-system-design-101-visual-guides/)에서 볼 수 있습니다.

### Q. 최신 주제(쿠버네티스, 서버리스, LLM)도 다루나요?

다루지 않습니다. README에서 Kubernetes·Serverless·LLM·생성형 AI는 검색되지 않고, Microservices 절만 2017년 시점 서술로 남아 있습니다. 저장소의 뼈대는 2017~2018년에 쓰였고 그 뒤로는 링크 수정이 대부분이라, 기초 개념은 이 저장소에서, 최신 주제는 공식 문서나 최신 자료에서 보완하는 분업이 필요합니다.

### Q. 기여하거나 오류를 고치려면?

`CONTRIBUTING.md`를 따릅니다. fork → 기능 브랜치 → PR, 번역 PR은 언어 코드 접두사와 유지관리자 지정, 한 PR에는 한 언어만 수정합니다. 다만 열린 이슈 296개·열린 PR 374개에 마지막 병합이 2026-03-20이라, PR이 병합되기까지 오래 걸릴 수 있습니다.

### Q. 아쉬운 점이나 한계는 무엇인가요?

- **내용 뼈대가 2017~2018년**: 2021년 이후 커밋 26개, 2026년 커밋 7개는 모두 링크·문법 수정입니다.
- **최신 주제 부재**: Kubernetes·Serverless·LLM 시스템 설계는 없습니다.
- **PR 적체**: 열린 PR 374개, 마지막 병합 2026-03-20. `develop` 브랜치는 2020-07-07 이후 멈춰 있고 `master`보다 41커밋 뒤입니다.
- **미완 항목**: Under development의 MapReduce·Consistent hashing·Scatter gather는 끝내 쓰이지 않았습니다.
- **한국어 번역 미병합**: 이슈 #102·PR #103이 2017년부터 열려 있습니다.
- **코드는 스니펫·뼈대 위주**: `requirements.txt` 없음, MapReduce 4모듈은 `mrjob` 필요, 객체지향 `.py`는 빈 메서드 뼈대.

## 원문 및 관련 링크

- GitHub 저장소: [donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer) · [README.md](https://github.com/donnemartin/system-design-primer/blob/master/README.md) · [LICENSE.txt](https://github.com/donnemartin/system-design-primer/blob/master/LICENSE.txt) · [CONTRIBUTING.md](https://github.com/donnemartin/system-design-primer/blob/master/CONTRIBUTING.md) · [TRANSLATIONS.md](https://github.com/donnemartin/system-design-primer/blob/master/TRANSLATIONS.md) · [generate-epub.sh](https://github.com/donnemartin/system-design-primer/blob/master/generate-epub.sh) · [.github/PULL_REQUEST_TEMPLATE.md](https://github.com/donnemartin/system-design-primer/blob/master/.github/PULL_REQUEST_TEMPLATE.md)
- 풀이·자료: [solutions/system_design](https://github.com/donnemartin/system-design-primer/tree/master/solutions/system_design) · [solutions/object_oriented_design](https://github.com/donnemartin/system-design-primer/tree/master/solutions/object_oriented_design) · [resources/flash_cards](https://github.com/donnemartin/system-design-primer/tree/master/resources/flash_cards) · [images](https://github.com/donnemartin/system-design-primer/tree/master/images) · [Anki](https://apps.ankiweb.net/)
- 번역: [README-ja.md](https://github.com/donnemartin/system-design-primer/blob/master/README-ja.md) · [README-zh-Hans.md](https://github.com/donnemartin/system-design-primer/blob/master/README-zh-Hans.md) · [README-zh-TW.md](https://github.com/donnemartin/system-design-primer/blob/master/README-zh-TW.md) · [이슈 #102 (Korean Translation)](https://github.com/donnemartin/system-design-primer/issues/102) · [PR #103 (kr: Add Korean translation)](https://github.com/donnemartin/system-design-primer/pull/103) · [포크 README-kr.md](https://github.com/mingrammer/system-design-primer/blob/korean/README-kr.md)
- 라이선스·기록: [CC BY 4.0 원문](https://creativecommons.org/licenses/by/4.0/) · [PR #1153 (마지막 병합)](https://github.com/donnemartin/system-design-primer/pull/1153) · [이슈 #1080 (Project Revival)](https://github.com/donnemartin/system-design-primer/issues/1080) · [PR #1473 (최근 PR)](https://github.com/donnemartin/system-design-primer/pull/1473) · [저자 GitHub](https://github.com/donnemartin) · [자매 저장소 interactive-coding-challenges](https://github.com/donnemartin/interactive-coding-challenges)
- 관련 글: [ByteByteGoHq/system-design-101 — 도식 400장·15개 카테고리로 복잡한 시스템을 설명하는 면접·입문용 시각 가이드](/bytebytego-system-design-101-visual-guides/) · [오픈소스 추천 카테고리](/category/github-picks/)

> 기준: 저장소 메타데이터(별 382,082 · 포크 59,672 · 구독자 6,934 · `open_issues_count` 670 = 열린 이슈 296 + 열린 PR 374 · 이슈 누적 425(열린 296·닫힌 129) · PR 누적 778(열린 374·병합 210·닫힌 194) · 기여자 REST API 121명 · 커밋 343개 · 생성 2017-02-27 01:15 KST · 최신 커밋 `ae9bbd7` 2026-03-20 10:52 KST · `pushed_at` 2026-09-15 10:10 KST · 브랜치 2개 · 릴리스 0개 · 태그 1개 · 저장소 크기 11,273 KB · 작업 트리 139개 파일·13,584,837 bytes · 언어 Python 57,260 bytes + Shell 1,192 bytes · CC BY 4.0 · 주제 13개 · Discussions 없음 · 조회 2026-12-30 06:45 KST GitHub API 기준). 내용 규모는 같은 날 클론한 `master`(커밋 `ae9bbd7`)를 직접 집계한 값입니다(README 1,839줄·12,029단어·109,830 bytes · H2 29개 · 외부 링크 352개(146개 `http://`) · 이미지 참조 10개 · 주제 15개 · 문제 풀이 14개 · 추가 질문 23개 · 실세계 아키텍처 20개 · 회사 아키텍처 23개 · 엔지니어링 블로그 40개 · Anki 56장 · Python 26개 파일·14개 모듈 1,062줄 · 노트북 6개 · 이미지 59개 · `.graffle` 17개). 대표 이미지는 이 글을 위해 새로 생성한 AI 개념 일러스트(1344×756)이고, 본문 도식은 저장소 `images/jj3A5N8.png`(1234×1666)를 투명 배경만 흰색으로 합성한 것이며 Donne Martin, CC BY 4.0입니다.
