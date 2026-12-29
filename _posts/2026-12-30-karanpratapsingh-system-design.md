---
layout: post
title: "[오픈소스 추천] karanpratapsingh/system-design — 5개 챕터·56개 토픽·실전 설계 5편으로 정독하는 시스템 설계 코스 (★ 47,640 · CC BY-NC-ND 4.0)"
description: "5개 챕터 56개 토픽·실전 설계 5편·도식 85장을 README 5,761줄에 담은 시스템 설계 코스. CC BY-NC-ND 4.0 라이선스와 무료 웹·유료 전자책 경계, system-design-101·primer와의 차이를 정리합니다."
date: 2026-12-30 07:05:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "SystemDesign", "시스템설계", "면접준비", "무료강의", "소프트웨어아키텍처"]
image:
  path: /images/karanpratapsingh-system-design-2026-12-30.png
  alt: "karanpratapsingh/system-design 대표 이미지 — 다섯 계단의 등각 플랫폼을 따라 올라가는 길: 지구본·케이블·패킷(네트워크), 데이터베이스 원통·해시 노드 고리(데이터), 마이크로서비스 블록·메시지 큐·게이트(아키텍처), 서킷 브레이커·방패·시계(신뢰성), 링크·말풍선·재생 버튼·자동차 아이콘이 놓인 화면(실전 설계)이 파스텔 톤 연결선으로 이어진 시스템 설계 로드맵 개념 일러스트(텍스트 없음)"
permalink: /karanpratapsingh-system-design-course/
---

앞서 [ByteByteGoHq/system-design-101](/bytebytego-system-design-101-visual-guides/)으로 도식 400장의 **지도**를 펼쳤고, [donnemartin/system-design-primer](/system-design-primer-interview-guide/)로 문제 풀이와 Anki 카드가 붙은 **교과서·문제집**을 꺼냈습니다. 이번에는 세 번째입니다. 순서대로 읽으면 시스템 설계의 전체 그림이 잡히도록 **처음부터 끝까지 한 코스로 엮은 글** — [karanpratapsingh/system-design](https://github.com/karanpratapsingh/system-design)입니다.

저장소의 한 줄 소개는 **“Learn how to design systems at scale and prepare for system design interviews”** — 대규모 시스템을 설계하는 법을 배우고 시스템 설계 면접을 준비하라는 뜻입니다. README 첫머리도 강의처럼 시작합니다. “Hey, welcome to the course. I hope this course provides a great learning experience.” 그리고 그 아래 한 줄: “This course is also available on my website and as an ebook on leanpub. Please leave a ⭐ as motivation if this was helpful!”

저장소는 **2022년 8월 16일 03:59 KST**에 만들어졌고(첫 커밋 `5cd39f4` “feat: system design”은 같은 날 04:00 KST), 이 글을 쓰는 **2026년 12월 30일 07:10 KST** 기준 별 **47,640**개 · 포크 **6,202**개 · 구독자 **371**명입니다. GitHub가 감지한 주 언어는 **없습니다** — 코드가 한 줄도 없는, 마크다운 README 1개와 Excalidraw 도식 원본만 든 문서 저장소이기 때문입니다. 라이선스 칸에는 **NOASSERTION**이라고 적혀 있지만 `LICENSE` 원문은 **CC BY-NC-ND 4.0**(출처 표시 · 비영리 · 변형 금지)입니다.

이 글에서는 저장소를 직접 클론해 센 숫자로 무엇이 들어 있는지 정리하고, system-design-101·system-design-primer와 셋을 나란히 비교한 뒤, 이 저장소에서 가장 중요한 라이선스와 활용 주의사항, 실무 인사이트까지 이어 가겠습니다.

> **이미지 안내**: 맨 위 대표 이미지는 이 글을 위해 새로 만든 AI 개념 일러스트(1344×756, 텍스트·로고 없음)입니다. 저장소의 도식(CC BY-NC-ND 4.0, 변형 금지)은 라이선스 조건을 지키기 위해 본문에 싣지 않았고, 본문에 인용한 문장은 모두 짧은 인용과 출처 표시로만 사용했습니다.

## 3줄 핵심 요약

- **2022년 공개된 무료 시스템 설계 코스**: ★ **47,640** · 포크 **6,202** · 기여자 REST API **14명**(익명 포함 15명) · 커밋 **40개** · 마크다운만 **54개 파일** · **CC BY-NC-ND 4.0** · 최신 커밋 `1d4295e`(2026-12-14 07:47 KST, “TDL server response fix (#74)”). README 한 개가 **5,761줄·약 44,732단어·316,692 bytes**이고, 그 안에 **5개 챕터 · 목차 59항목(챕터 토픽 56개)** · **실전 설계 5편** · **도식 85장** · 외부 링크 505개가 들어 있습니다.
- **“처음부터 끝까지 정독하는 코스” 구조**: Getting Started(시스템 설계란?) → Chapter I 네트워크·인프라(12토픽) → Chapter II 데이터베이스(15토픽) → Chapter III 아키텍처 패턴(12토픽) → Chapter IV 신뢰성·운영·보안(11토픽) → Chapter V 면접 전략 7단계 + 실전 설계 5편(URL Shortener·WhatsApp·Twitter·Netflix·Uber, 합계 13,505단어) → Appendix. 각 토픽에 장단점(Advantages 16곳·Disadvantages 11곳)과 Examples(16곳)가 붙고, 도식 85장은 전부 Excalidraw로 직접 그렸습니다.
- **라이선스는 CC BY-NC-ND 4.0 — 읽고 공유하는 건 되지만 번역·수정 재배포는 안 된다**: GitHub API에는 `Other` / `NOASSERTION`으로 나오지만 `LICENSE` 원문(402줄)이 CC BY-NC-ND 4.0 전문입니다. 출처를 밝히면 그대로 공유할 수 있으나 **비영리 조건**과 **변형 금지(번역도 2차적 저작물)**가 붙습니다. 작성자는 한국어 번역을 묻는 이슈 #35에 “저장소에 기여하는 형태가 아니면 번역은 허락할 수 없다”고 답했습니다. 무료로 읽는 곳은 작성자 웹사이트, 유료 전자책은 Leanpub(최소·권장 19.99달러, 276쪽, PDF·EPUB)입니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [karanpratapsingh/system-design](https://github.com/karanpratapsingh/system-design) · 기본 브랜치 `main` · **2022-08-16 03:59 KST** 생성 · 저장소 크기 **5,572 KB** · 작업 트리 **54개 파일·12,584,802 bytes(약 12.0 MB)** — 대부분 `diagrams/`의 Excalidraw 원본 · GitHub 주제 10개(`architecture`, `distributed-systems`, `engineering`, `interview`, `interview-preparation`, `microservices`, `scalability`, `system-design`, `system-design-interview`, `tech`) · Discussions 없음 · 홈페이지 `leanpub.com/systemdesign` |
| 별 · 포크 · 이슈 | ★ **47,640** · 포크 **6,202** · 구독자 **371** · `open_issues_count` **3** = **열린 이슈 2 + 열린 PR 1** · 이슈 누적 **26**(열린 2 + 닫힌 24) · PR 누적 **48**(열린 1 + 병합 16 + 닫힘 31) · 기여자 REST API **14명**(익명 포함 15명, `karanpratapsingh` 26커밋 · 나머지 13명 각 1커밋) — 2026-12-30 07:10 KST GitHub API 조회 |
| 커밋 · 릴리스 | 누적 커밋 **40개** · 브랜치 **1개**(`main`) · 릴리스 **0개** · 태그 **0개** · 첫 커밋 `5cd39f4`(2022-08-16 04:00 KST, “feat: system design”) · 최신 커밋 `1d4295e`(**2026-12-14 07:47 KST**, “TDL server response fix (#74)”) · 마지막 병합 PR #74 · API `pushed_at` 2026-12-14 07:47 KST · 연도별 커밋: 2022년 22 · 2023년 9 · 2024년 2 · 2025년 2 · 2026년 5 |
| 언어 · 라이선스 | GitHub 언어 감지 **없음**(코드 파일 0 — 마크다운 1 + Excalidraw JSON 44 + 설정 9) · **CC BY-NC-ND 4.0**(`LICENSE` 402줄·19,126 bytes, 첫 줄 “Attribution-NonCommercial-NoDerivatives 4.0 International”) → GitHub API `license: Other` / SPDX **`NOASSERTION`** · README 안에는 라이선스 고지 문장이 없고 `LICENSE` 파일에만 있음 |
| 내용 규모 | README **5,761줄**·약 **44,732단어**(316,692 bytes · 약 309 KB) · H1 **59개 본문 섹션**(제목·목차 제외) · H2 **248** · H3 **308** · 도식 참조 **85회**(고유 82장) · 코드 블록 **25개** · 외부 링크 **505개**(그중 `http://` 11개) · `diagrams/` Excalidraw 원본 **43개** + 라이브러리 1개 |
| 읽는 곳 | 무료 웹 [karanpratapsingh.com/courses/system-design](https://karanpratapsingh.com/courses/system-design) · GitHub [README](https://github.com/karanpratapsingh/system-design/blob/main/README.md) · 유료 전자책 [leanpub.com/systemdesign](https://leanpub.com/systemdesign) (최소·권장 **19.99달러**, 276쪽, PDF·EPUB, DRM 없음, 무료 업데이트) |
| 만든 곳 | **Karan Pratap Singh**([@karanpratapsingh](https://github.com/karanpratapsingh)) — GitHub 프로필 “Engineering @Apple”, Leanpub 저자 소개 “Currently, I am working as a Software Engineer at Apple”, 전 Guardian Life·Curebase·Smithsonian DPO · 글 50편 이상·누적 100만 뷰, 책 2권 자가 출판, Meta React Native(v0.60) 기여 · 자매 저장소 [learn-go](https://github.com/karanpratapsingh/learn-go)(★ 1,395) |

> **숫자 이야기**: `open_issues_count` 3은 이슈 2개와 PR 1개의 합입니다(GitHub은 PR도 이슈로 셉니다). 열린 이슈 둘은 2022년의 “Good job!”(#1, 댓글 35개)과 2025년의 “Can you add a Github wiki?”(#63), 열린 PR 하나는 2022-08-25에 올라온 #13(“update: Transaction isolation levels”, 댓글 8개)입니다.
>
> **커밋 40개와 별 4.7만 개**: 커밋의 55%(22개)가 2022년에 몰려 있고, 2023년 9개, 2024년 2개, 2025년 2개, 2026년 5개입니다. 2026년 커밋 5개는 오타·문법 수정 3개, DNS 응답 설명 수정(#74) 1개, 9월 Idempotency 섹션 추가 1개입니다. 별 수는 “얼마나 많은 사람이 참고했는가”이지 “지금도 활발한가”가 아닙니다.
>
> **도식 85회 참조 · 고유 82장**: README는 이미지 85번을 참조하는데 고유 URL은 82개입니다(지오해싱 그림 3장이 두 챕터에 걸쳐 두 번씩 쓰임). 이미지 파일은 이 저장소가 아니라 작성자의 다른 저장소(`karanpratapsingh/portfolio`)의 `raw.githubusercontent.com` URL에서 불러옵니다. 이 저장소 `diagrams/`에는 Excalidraw 원본 43개가 따로 있습니다.

## 프로젝트 소개: “한 번에 읽는 시스템 설계 코스”

### 만든 사람과 배경 — Karan Pratap Singh

저장소는 2022년 8월 15일(UTC) Karan Pratap Singh이 “feat: system design”(`5cd39f4`)으로 시작한 개인 프로젝트입니다. GitHub 프로필 소개는 **“Engineering @Apple”**이고, Leanpub 저자 소개에는 “Currently, I am working as a Software Engineer at Apple”이라며 Apple·Guardian Life·Curebase·Smithsonian DPO 경력, 기술 글 50편 이상(누적 100만 뷰), 자가 출판 책 2권, React Native 기여를 밝히고 있습니다.

같은 작성자의 다른 저장소로 Go 언어 강의 [learn-go](https://github.com/karanpratapsingh/learn-go)(★ 1,395)가 있고, README의 도식 이미지를 제공하는 [portfolio](https://github.com/karanpratapsingh/portfolio)(★ 312, “My portfolio website with built-in blogs and courses support”)가 있습니다. 즉 이 코스는 **개인의 학습 정리이자, 웹사이트·종이책(전자책)으로 판매하는 강의 콘텐츠의 원본**입니다.

### 어떻게 공부하도록 설계됐나 — 다섯 챕터의 순서

README는 앞에 59항목짜리 목차(Table of Contents)를 두고, 본문은 챕터 순서대로 한 줄기로 이어집니다. 단원마다 “왜 필요한가 → 어떻게 동작하는가 → 종류·구성 → 장점·단점 → 실제 제품 Examples” 순으로 전개하는 같은 틀을 씁니다.

1. **Getting Started — What is system design?**: “시스템 설계는 특정 요구사항을 만족하는 시스템의 아키텍처·인터페이스·데이터를 정의하는 과정”이라는 정의로 시작합니다. 이 결정이 초기에 잘못되면 고치기 어렵다는 점, 그래서 고수준에서 먼저 생각해야 한다는 점을 짚습니다.
2. **Chapter I — 네트워크·인프라 기초(12토픽)**: IP, OSI 7계층, TCP와 UDP, DNS, 로드 밸런싱, 클러스터링, 캐싱, CDN, 프록시, 가용성(Nine's), 확장성(수직·수평), 스토리지(RAID·블록·오브젝트·HDFS).
3. **Chapter II — 데이터베이스(15토픽)**: DBMS, SQL, NoSQL, SQL vs NoSQL, 복제(Master-Slave·Master-Master), 인덱스(밀집·희소), 정규화·비정규화, ACID·BASE, CAP, PACELC, 트랜잭션, 분산 트랜잭션(2PC·3PC·Saga), 샤딩, 일관된 해싱(가상 노드), 데이터베이스 페더레이션.
4. **Chapter III — 아키텍처 패턴(12토픽)**: N-tier, 메시지 브로커, 메시지 큐, Pub/Sub, ESB, 모놀리스와 마이크로서비스, 이벤트 기반 아키텍처, 이벤트 소싱, CQRS, API 게이트웨이, REST·GraphQL·gRPC, 롱폴링·WebSocket·SSE.
5. **Chapter IV — 신뢰성·운영·보안(11토픽)**: 지오해싱·쿼드트리, 서킷 브레이커, 레이트 리미팅, 멱등성(Idempotency), 서비스 디스커버리, SLA·SLO·SLI, 재해 복구, VM·컨테이너, OAuth 2.0·OIDC, SSO, SSL·TLS·mTLS.
6. **Chapter V — 면접과 실전(6토픽)**: 인터뷰 진행 전략 7단계와 실전 설계 5편. 여기서 Chapter I~IV의 용어를 한 문제 안에서 다시 조립합니다.
7. **Appendix**: Next Steps(더 볼 자료 — Martin Kleppmann 분산 시스템 강의, 마이크로서비스.io, Kubernetes, 엔지니어링 블로그 12곳), References(참고 자료 12개 — Cloudflare Learning Center, IBM·Fastly·NS1·AWS 블로그, Microsoft 아키텍처 패턴, Martin Fowler, PagerDuty, 그리고 이 블로그에서 33편으로 소개한 **System Design Primer**도 참고 목록에 있습니다).

### 저장소 구조 — 파일 지도

| 경로 | 들어 있는 것 | 실측 |
| :--- | :--- | :--- |
| `README.md` | 코스 본문·목차 전체 | 5,761줄 · 44,732단어 · 316,692 bytes |
| `diagrams/` | Excalidraw 도식 원본 43개(`.excalidraw`) + 공유 라이브러리 1개(`.excalidrawlib`) + 안내 README | 45개 파일 · 약 12 MB |
| `LICENSE` | CC BY-NC-ND 4.0 법률 전문 | 402줄 · 19,126 bytes |
| `CONTRIBUTING.md` | 기여 규칙(콘텐츠 기여 시 라이선스 부여 문구 포함) | 549 bytes |
| `CODE_OF_CONDUCT.md` | 행동 강령 | 5,229 bytes |
| `.github/` | 이슈·PR 템플릿, `funding.yml`(Buy Me a Coffee·PayPal), `stale.yml`(봇 설정) | 4개 파일 |
| (없음) | 코드·테스트·의존성 파일·CI 워크플로·번역 폴더 | 0 |

전체 작업 트리는 **54개 파일**입니다. Markdown 4개(README·CONTRIBUTING·CODE_OF_CONDUCT·`diagrams/README.md`), Excalidraw 43개, Excalidraw 라이브러리 1개, 라이선스 1개, `.gitignore` 1개, `.github/` 4개가 전부입니다. GitHub Actions 워크플로가 없어 클론해도 실행되는 것은 없습니다.

## 무엇이 들어 있나 — 챕터 5개·토픽 56개·실전 설계 5편·도식 85장

### 1. 다섯 챕터와 목차 59항목 — 실측 분량

README의 목차(Table of Contents)를 파싱해 본문 H1 섹션과 맞춰 보면 **59항목**입니다. Getting Started 1개, Chapter I~V 56개(이 글에서 말하는 “토픽 56개”), Appendix 2개입니다.

| 구분 | 항목 수 | 줄 | 단어 | 도식 | 내용 |
| :--- | ---: | ---: | ---: | ---: | :--- |
| Getting Started | 1 | 17 | 153 | 0 | 시스템 설계란 무엇이고 왜 중요한가 |
| Chapter I | 12 | 848 | 8,572 | 21 | IP·OSI·TCP/UDP·DNS·로드 밸런싱·클러스터링·캐시·CDN·프록시·가용성·확장성·스토리지 |
| Chapter II | 15 | 1,045 | 7,280 | 17 | DBMS·SQL/NoSQL·복제·인덱스·정규화·ACID/BASE·CAP·PACELC·트랜잭션·분산 트랜잭션·샤딩·일관된 해싱·페더레이션 |
| Chapter III | 12 | 1,001 | 7,548 | 16 | N-tier·메시지 브로커·큐·Pub/Sub·ESB·마이크로서비스·EDA·이벤트 소싱·CQRS·API 게이트웨이·REST/GraphQL/gRPC·롱폴링/WebSocket/SSE |
| Chapter IV | 11 | 579 | 5,913 | 11 | 지오해싱·쿼드트리·서킷 브레이커·레이트 리미팅·멱등성·서비스 디스커버리·SLA/SLO/SLI·재해 복구·VM/컨테이너·OAuth 2.0/OIDC·SSO·SSL/TLS/mTLS |
| Chapter V | 6 | 2,132 | 14,417 | 20 | 인터뷰 전략 + 실전 설계 5편 |
| Appendix | 2 | 52 | 229 | 0 | Next Steps·References |
| **합계** | **59**(챕터 토픽 56) | | **44,112**(본문 집계) | **85** | README 전체 44,732단어(차이 620단어는 제목·목차) |

가장 긴 토픽은 **Uber(428줄)**, Twitter(406줄), URL Shortener·Netflix(각 404줄), WhatsApp(385줄)이고, 개념 토픽 중에서는 **REST, GraphQL, gRPC(271줄)**가 가장 깁니다. 가장 짧은 챕터는 Chapter IV(579줄·5,913단어)로, 다른 챕터의 3분의 2 수준입니다.

**토픽 56개 전체 목록**

- **Chapter I(12)**: IP · OSI Model · TCP and UDP · Domain Name System (DNS) · Load Balancing · Clustering · Caching · Content Delivery Network (CDN) · Proxy · Availability · Scalability · Storage
- **Chapter II(15)**: Databases and DBMS · SQL databases · NoSQL databases · SQL vs NoSQL databases · Database Replication · Indexes · Normalization and Denormalization · ACID and BASE consistency models · CAP Theorem · PACELC Theorem · Transactions · Distributed Transactions · Sharding · Consistent Hashing · Database Federation
- **Chapter III(12)**: N-tier architecture · Message Brokers · Message Queues · Publish-Subscribe · Enterprise Service Bus (ESB) · Monoliths and Microservices · Event-Driven Architecture (EDA) · Event Sourcing · Command and Query Responsibility Segregation (CQRS) · API Gateway · REST, GraphQL, gRPC · Long polling, WebSockets, Server-Sent Events (SSE)
- **Chapter IV(11)**: Geohashing and Quadtrees · Circuit breaker · Rate Limiting · Idempotency · Service Discovery · SLA, SLO, SLI · Disaster recovery · Virtual Machines (VMs) and Containers · OAuth 2.0 and OpenID Connect (OIDC) · Single Sign-On (SSO) · SSL, TLS, mTLS
- **Chapter V(6)**: System Design Interviews · URL Shortener · WhatsApp · Twitter · Netflix · Uber

### 2. Chapter V — 면접 7단계와 실전 설계 5편(13,505단어)

“System Design Interviews” 절(912단어)은 면접 답변을 다음 **7단계**로 나눕니다. README는 “면접은 열린 대화이고 이끄는 쪽은 지원자”라고 전제합니다.

| 단계 | 절 이름 | 핵심 질문 |
| ---: | :--- | :--- |
| 1 | Requirements clarifications | Functional(기능)·Non-functional(비기능)·Extended(있으면 좋은 것) 요구사항으로 나눠 묻기 |
| 2 | Estimation and Constraints | 원하는 규모, 읽기/쓰기 비율, 초당 요청 수, 저장 용량 |
| 3 | Data model design | 엔티티·관계·테이블 수, NoSQL이 나은지 |
| 4 | API design | 파라미터·함수·타입·엔티티를 정의하는 간단한 인터페이스 |
| 5 | High-level component design | 로드 밸런서·API 게이트웨이 등 컴포넌트를 골라 첫 설계도 그리기 |
| 6 | Detailed design | 파티셔닝·부하 분산·캐시·트래픽 급증 대응, 장단점과 예시로 근거 제시 |
| 7 | Identify and resolve bottlenecks | DB 복제본·단일 장애점·샤딩·캐시 가용성 점검 |

이 절에는 태도 조언도 들어 있습니다. “NoSQL이 그냥 더 낫고 SQL은 확장이 안 된다” 같은 단정은 면접관에게 좋게 보이지 않는다며, “자기가 아는 것과 모르는 것에 겸손하라”고 말합니다.

이어지는 실전 설계 5편은 모두 같은 틀 — 요구사항 → 추정(트래픽·대역폭·저장소·캐시) → 데이터 모델 → API 설계 → 고수준 설계 → 상세 설계 → 병목 해결 — 로 씁니다.

| 설계 주제 | 줄 | 단어 | 도식 | 다루는 내용(예시) |
| :--- | ---: | ---: | ---: | :--- |
| URL Shortener | 404 | 2,446 | 3 | Bitly·TinyURL 같은 단축 서비스. Base62·MD5 해시, Key Generation Service, 캐시, 샤딩, 만료·정리 |
| WhatsApp | 385 | 2,692 | 3 | 채팅·그룹·미디어(하루 20억 메시지, 5%가 미디어 1억 파일), 최후 저장 전달·오프라인 동기화 |
| Twitter | 406 | 2,841 | 4 | 타임라인·팔로우·검색, 타임라인 서비스(TDL)와 팬아웃 |
| Netflix | 404 | 2,784 | 4 | 영상 업로드·스트리밍·트랜스코딩·CDN·추천 |
| Uber | 428 | 2,742 | 6 | 위치 추적(지오해싱·쿼드트리), 매칭, 실시간 요금 |
| **합계** | **2,132** | **14,417** | **20** | 인터뷰 전략 912단어 포함 · 다섯 편만 합치면 13,505단어 |

예를 들어 URL Shortener 편의 추정치는 이렇습니다. 읽기/쓰기 비율 **100:1**, 월 1억 개 링크 생성 → 쓰기 40개/초, 리디렉션 4,000회/초. 쓰기 대역폭 20 KB/s, 읽기 대역폭 약 2 MB/s. 10년치 레코드 120억 개 × 500 bytes → **6 TB** 저장, 캐시 메모리 약 35 GB/일. 요구사항을 숫자로 바꾸고, 그 숫자가 다시 컴포넌트 선택(캐시·샤딩·KGS)으로 이어지는 흐름을 보여 줍니다.

### 3. 도식 85장과 Excalidraw 원본 43개

README는 이미지를 **85번** 참조하며 고유 URL은 **82개**입니다(지오해싱 도식 3장이 두 번씩 등장). 모두 `raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/...` 형태로, **이 저장소가 아닌 작성자의 portfolio 저장소**에서 불러옵니다.

반면 이 저장소의 `diagrams/`에는 도식 원본 **43개**(`.excalidraw`)와 공유 라이브러리 1개가 들어 있습니다. README 마지막 줄은 “All the diagrams were made using Excalidraw and are available here.”라고 안내하며, `diagrams/README.md`는 “Excalidraw에 파일을 불러와(Import) 보거나 고치거나 내보내라”고 설명합니다. 파일 이름만 봐도 코스의 뼈대가 드러납니다 — `osi`, `tcp-udp`, `domain-name-system`, `caching`, `cdn`, `cap`, `pacelc`, `database-replication`, `consistent-hashing`, `sharding`, `message-queues`, `cqrs`, `event-sourcing`, `geohashing-quadtrees`, `circuit-breaker`, `rate-limiting`, `oauth-openid-connect`, `sso`, `url-shortener`, `whatsapp`, `twitter`, `netflix`, `uber` 등.

### 4. 코드 블록 25개, 외부 링크 505개, 부록

- **코드 블록 25개**: 전부 짧은 예시입니다. 대부분은 API 설계를 보여 주는 TypeScript/TSX 시그니처(20개)이고, GraphQL 2개, SQL 1개, Protobuf 1개, JSON 1개입니다. 실행하는 프로그램이 아니라 “API를 이렇게 적는다”는 인터페이스 예시입니다. 예: `createUser(name: string, email: string): User`.
- **외부 링크 505개**(그중 `http://` 11개): 참고 문헌·Examples(16곳)에서 실제 제품 문서·블로그·논문으로 이어집니다. 2022년에 쓰인 링크가 많아 오래된 주소가 섞여 있습니다.
- **반복 등장하는 절**: `## Examples` 16곳, `## Advantages` 16곳, `## Disadvantages` 11곳, `## Why ...` 14곳. 개념을 “무엇인가 → 왜 쓰나 → 장단점 → 실제 제품” 순으로 반복해서 익히게 만드는 구조입니다.
- **부록**: Next Steps는 더 볼 자료 5개(분산 시스템 강의, 『System Design Interview』 책, microservices.io, Serverless, Kubernetes)와 엔지니어링 블로그 12곳을, References는 참고한 1차 자료 12개를 나열합니다.
- **수식**: README에는 `$$`로 감싼 LaTeX 수식이 들어 있어(추정 계산식 등) GitHub에서 수식으로 렌더됩니다. 오프라인·터미널에서 텍스트만 읽으면 `\frac`, `\times` 같은 기호가 그대로 보입니다.

### 5. 직접 클론해 센 값 — 재현 명령

```bash
git clone --depth 1 https://github.com/karanpratapsingh/system-design.git
cd system-design

wc -l -w -c README.md                        # 5761줄 44732단어 316692 bytes
grep -c '^# ' README.md                     # H1 61 (제목·목차 2 + 본문 59)
grep -c '^## ' README.md                    # H2 248
grep -c '^### ' README.md                   # H3 308
grep -oE '!\[[^]]*\]\([^)]*\)' README.md | wc -l   # 도식 참조 85
grep -oE '\]\(https?://' README.md | wc -l   # 외부 링크 505
find diagrams -name '*.excalidraw' | wc -l   # Excalidraw 원본 43
find . -path ./.git -prune -o -type f -print | wc -l  # 파일 54
```

## system-design-101 · system-design-primer와 뭐가 다를까?

시스템 설계 3부작을 나란히 놓으면 역할이 뚜렷하게 갈립니다.

| 항목 | ByteByteGoHq/system-design-101 (32편) | donnemartin/system-design-primer (33편) | karanpratapsingh/system-design (이 글, 34편) |
| :--- | :--- | :--- | :--- |
| 성격 | 도식 400장 카탈로그(가이드 인덱스) | 글로 읽는 교과서 + 문제 풀이 | 챕터별 코스형 목차로 정독하는 입문~중급 코스 |
| 구조 | 15개 카테고리 · 가이드 400편 | 주제 15개 + 문제 풀이 14개 + 부록 | 챕터 5개 · 목차 59항목(챕터 토픽 56개) + 실전 설계 5편 |
| 분량 | 본문 76,307단어(편당 중앙값 184단어) | README 1,839줄·12,029단어 + 풀이 README 8편 2,855줄 | README 5,761줄·44,732단어(한 문서) |
| 도식 | 802회 참조 · 고유 490장 | 도식 PNG 59개 + OmniGraffle 원본 17개 | 85회 참조 · 고유 82장 + Excalidraw 원본 43개 |
| 면접 대비 | 400개 제목을 범위 점검표로 | 4단계 답변 프레임 + 풀이 14개 + 추가 질문 23개 | 인터뷰 전략 7단계 + 실전 설계 5편(요구사항→추정→API→상세→병목) |
| 연습·암기 | 없음 | Anki 덱 3종 56장 | Anki 없음 · 대신 각 토픽의 Advantages/Disadvantages 절 27곳 |
| 코드 | TypeScript 1개(README 목차 생성) | Python 14모듈 1,062줄 + 노트북 6개 | 코드 0 · API 시그니처 등 코드 블록 25개 |
| 실무 사례 | Real World Case Studies 32편 | 실세계 아키텍처 20 · 회사 아키텍처 23 · 엔지니어링 블로그 40 | 실전 설계 5편(URL Shortener·WhatsApp·Twitter·Netflix·Uber) |
| 라이선스 | CC BY-NC-ND 4.0(출처·비영리·변형 금지) | CC BY 4.0(출처만) | CC BY-NC-ND 4.0(출처·비영리·변형 금지) |
| 최신 커밋 | 2026-12-27 `8b7c285` | 2026-03-20 `ae9bbd7` | 2026-12-14 `1d4295e` |
| 별 · 포크 | ★ 91,990 · 포크 10,240 | ★ 382,082 · 포크 59,672 | ★ 47,640 · 포크 6,202 |
| 만든 곳 | ByteByteGo(Alex Xu·Sahn Lam) | Donne Martin(개인) | Karan Pratap Singh(개인, Apple 엔지니어) |

*(101·primer의 수치는 각 글을 발행한 2026-12-30 06:26·06:45 KST에 조회한 값입니다.)*

셋은 경쟁 관계가 아니라 **읽는 순서가 다른 한 세트**입니다.

- **system-design-101은 지도**: 그림 한 장으로 “무엇을 알아야 하는지”를 넓게 훑습니다. 용어가 낯설 때 첫 장으로 적합합니다.
- **karanpratapsingh/system-design은 코스**: IP·DNS부터 시작해 데이터베이스, 아키텍처 패턴, 운영·보안을 차례로 밟고 마지막에 다섯 개 시스템을 직접 설계해 봅니다. **처음부터 끝까지 순서대로 읽으려면 이 저장소가 가장 자연스럽습니다.** 각 토픽의 “Examples”에 Cloudflare·Redis·Kafka·DynamoDB 같은 실제 제품이 붙어 있어 용어가 제품으로 이어집니다.
- **system-design-primer는 교과서·문제집**: 같은 주제를 장단점·트레이드오프 중심으로 더 길게 다루고, Python 풀이 코드·노트북·Anki로 반복 연습을 시킵니다. 다만 뼈대는 2017~2018년이라 최신 주제(쿠버네티스·서버리스·LLM)는 없습니다.

실용적인 조합은 이렇습니다. **101로 지도를 보고 → 이 저장소로 코스를 한 번 정독하고 → primer의 문제 풀이 14개와 Anki 카드로 연습**합니다. 라이선스도 비교해야 합니다 — 101과 이 저장소는 **CC BY-NC-ND 4.0**(재사용 제한)이고 primer만 **CC BY 4.0**(출처 표시 후 재사용 가능)입니다.

## 라이선스 · 활용 시 꼭 챙길 주의사항

### 1. CC BY-NC-ND 4.0 — 읽고 그대로 공유하는 것은 되지만, 번역·수정 재배포는 안 된다

`LICENSE` 파일 첫 줄은 **“Attribution-NonCommercial-NoDerivatives 4.0 International”**이고, 그 아래 Creative Commons의 법률 전문(402줄·19,126 bytes)이 그대로 들어 있습니다. 저작자 이름을 적은 별도 저작권 고지 줄이나 README의 라이선스 절은 없습니다. 조항을 풀어 쓰면 이렇습니다(법률 자문이 아니므로 이용 전 원문 확인이 필요합니다).

| 요소 | 뜻 | 이 저장소에 적용하면 |
| :--- | :--- | :--- |
| **BY** (Attribution, 출처 표시) | 저작자 표시, 라이선스 링크, 변경 여부 표시 | “Karan Pratap Singh, system-design”과 원문 링크, CC BY-NC-ND 4.0 라이선스 링크를 밝힌다 |
| **NC** (NonCommercial, 비영리) | 주로 상업적 이익·금전적 보상을 목적으로 한 이용 금지 | 광고 붙은 블로그에 본문을 통째로 싣거나, 유료 강의·교재·사내 상업 교육 자료에 재수록하는 것은 허용 범위를 벗어난다 |
| **ND** (NoDerivatives, 변형 금지) | 변형·각색한 저작물(2차적 저작물)을 공유하는 것 금지 | **번역도 2차적 저작물**이다. 요약·재편집·도식 수정본을 공개하거나 재배포할 수 없다. 개인이 따로 고쳐 보는 것은 가능하지만 배포하면 안 된다 |

정리하면 **개인 학습과 링크 공유, 출처를 밝힌 짧은 인용은 자유롭게 할 수 있고, 번역·수정·재배포·상업적 이용은 허가가 필요합니다.** 이 글은 그래서 저장소의 도식을 싣지 않았고, 문장은 짧게 인용하면서 출처를 밝혔습니다.

### 2. GitHub에는 NOASSERTION으로 보이는 이유

GitHub API의 `license` 필드는 `Other` / SPDX **`NOASSERTION`**으로 나옵니다. 라이선스가 없다는 뜻이 아닙니다. `LICENSE` 파일은 표준 CC BY-NC-ND 4.0 법률 전문이지만, 저작자·저작물 이름을 적는 고지 줄이 없고 README에도 라이선스 문단이 없습니다. GitHub의 자동 판별이 이 파일을 표준 라이선스로 확정하지 못해 `Other`로 분류한 것으로 보입니다. **판단은 API 칸이 아니라 `LICENSE` 원문을 기준으로** 해야 합니다. 참고로 이슈 #71(2026-09-14, 아랍어 번역 허가 요청)에도 요청자가 “CC BY-NC-ND 4.0”이라고 적어 같은 라이선스로 인식되고 있습니다.

### 3. 작성자 입장 — “번역은 저장소에 기여하는 형태가 아니면 안 된다”

이 저장소에 자주 올라오는 질문이 “번역해서 내 블로그에 올려도 되나요?”입니다. 2024-01-04 이슈 #35(“Question about transrate and use it”)에서 한국어 사용자가 “한국어로 번역해 내 블로그에 올려도 되냐”고 묻자, 작성자는 2024-01-11에 이렇게 답했습니다(원문 인용).

> “Unfortunately, I cannot allow translation unless it's a **contribution to this repo first** since it's copyrighted material (CC-NC-ND 4.0), and a translation would be derivative which you won't be able to use. I would love to have `translations/ko.md` contributed to this repo then feel free to link it/post it on your website.”

즉 **저장소에 번역을 기여해 병합되면 링크·소개는 자유, 저장소 밖에서 따로 번역해 배포하는 것은 불허**입니다. 같은 취지의 요청이 계속 들어왔지만 지금까지 저장소에 `translations/` 폴더는 없습니다 — 중국어 번역 문의 #38(2024-02-27)과 아랍어 번역 허가 요청 #71(2026-09-14)은 작성자 답 없이 stale 봇이 닫았습니다. 한국어로 읽고 싶다면 브라우저 번역을 쓰거나, 원문 용어를 영어 그대로 두고 읽는 편을 권합니다.

### 4. 기여하면 당신의 내용이 유료 전자책에 들어갈 수 있다

`CONTRIBUTING.md`는 “오타 수정이 아닌 콘텐츠를 기여하면, 그 콘텐츠를 저자(와 출판사)가 적절하다고 판단하는 대로 쓸 수 있는 비독점 라이선스를 부여하는 데 동의하는 것”이라고 명시합니다. 이 저장소의 내용이 Leanpub 유료 전자책의 원본이므로, **PR로 넣은 설명·도식이 전자책에 실릴 수 있다**는 점을 알고 기여해야 합니다.

### 5. 무료 웹 · 유료 전자책 경계

| 경로 | 가격 | 범위 |
| :--- | :--- | :--- |
| GitHub README | 무료 | 코스 전체(2026-09-21 추가된 Idempotency 포함) |
| 작성자 웹사이트 [karanpratapsingh.com/courses/system-design](https://karanpratapsingh.com/courses/system-design) | 무료 | 챕터별 웹 페이지. 로그인·결제 없이 URL Shortener 같은 개별 강의 본문을 읽을 수 있음 |
| Leanpub 전자책 [leanpub.com/systemdesign](https://leanpub.com/systemdesign) | 최소·권장 **19.99달러** | 276쪽, PDF·EPUB, DRM 없음, 무료 업데이트. 목차에 **Chapter IV Idempotency가 없음**(10토픽) — 저장소 README(11토픽)가 더 최신 |

전자책은 GitHub 내용을 PDF·EPUB로 묶은 판본이라 **저장소 README가 항상 가장 최신**입니다. 반대로 오프라인·전자책 리더로 읽고 싶거나 저자를 후원하고 싶다면 Leanpub 쪽이 낫습니다. 저장소 `.github/funding.yml`에는 Buy Me a Coffee와 PayPal 후원 링크도 걸려 있습니다.

### 6. 외부 링크·이미지 호스팅·신선도

- **이미지는 다른 저장소에서 옵니다.** README의 도식 85개는 `karanpratapsingh/portfolio` 저장소의 `raw.githubusercontent.com` URL입니다. 이 저장소만 포크하면 그림이 원본 URL을 계속 가리키므로, 작성자가 portfolio 저장소의 경로·브랜치를 바꾸면 그림이 깨질 수 있습니다. 오프라인 보관용이라면 `diagrams/`의 Excalidraw 원본 43개를 직접 열어 PNG로 내보내야 합니다.
- **외부 링크 505개 중 11개가 `http://`** 입니다. 2022년에 쓰인 링크가 많아 오래된 주소·죽은 링크가 섞여 있습니다. 링크를 눌러 내려받은 파일은 실행하지 말고 출처를 확인하세요.
- **신선도**: 커밋 40개 중 31개가 2022~2023년에 몰려 있고, 클라우드 네이티브·AI 시스템 설계(Kubernetes·Serverless는 예시로만 스치고, LLM·벡터 DB 주제는 없음)는 다루지 않습니다. 2026년 커밋 5개도 오타·문법 수정 3개, DNS 응답 설명 수정(#74), Idempotency 추가가 전부입니다. 다만 **IP·OSI·TCP/UDP·DNS·CAP·정규화·샤딩·캐시·큐·CQRS·OAuth·TLS 같은 기초 개념은 시간이 지나도 유효**해, 기초 교재로는 여전히 값어치가 큽니다.

### 7. 이슈·PR 상태와 stale 봇 — 기여 전에 꼭 알아 둘 것

- 이슈 누적 **26개**(열린 2·닫힌 24), PR 누적 **48개**(열린 1·병합 16·닫힘 31)입니다.
- `.github/stale.yml`에 따라 **7일 무활동이면 `stale`로 표시되고, 다시 7일이 지나면 봇이 닫습니다**(`improvement`, `good first issue`, `help wanted`, `question`, `misc` 라벨은 예외). 2026-12-11에 올라온 PR #75~#77(DNS·캐시 설명 수정)도 2026-12-19에 stale 표시가 붙은 뒤 12-26에 봇이 닫았습니다.
- 열린 PR은 **2022-08-25에 올라온 #13(“update: Transaction isolation levels”) 단 1개**입니다. 마지막으로 병합된 PR은 #74(2026-12-14)입니다.
- 흥미로운 사례가 Idempotency입니다. sunilgentyala가 2026-09-21에 PR #72(“Add Idempotency chapter to Chapter IV”)를 올렸고 그날 닫혔지만, **같은 제목의 커밋 `6dcea40`이 작성자를 sunilgentyala로 한 채 저장소에 들어갔습니다**(커미터는 Karan Pratap Singh, 2026-10-19). PR이 닫혀도 내용이 반영될 수 있다는 예이니, 기여 후에는 저장소 이력을 확인하세요.
- 이슈 #63(GitHub Wiki로 목차를 사이드바에 보고 싶다)은 2025-12-03부터 열려 있지만 답이 없습니다.

### 8. 보안·실행 관점

- **자동 실행되는 코드가 없습니다.** CI 워크플로·설치 스크립트·패키지 매니페스트가 없고, 클론해 읽는 것만으로는 아무것도 실행되지 않습니다. 코드 파일도 0개입니다.
- 코드 블록 25개는 API 시그니처 등 예시일 뿐이라 복사해도 실행할 수 있는 프로그램이 아닙니다.
- 텔레메트리·계정 요구·쿠키가 없습니다. `.excalidraw` 파일은 JSON 텍스트이므로 `excalidraw.com`에 불러오기(Import)하면 도식을 직접 보고 수정할 수 있습니다. 외부 링크 505개는 각자 다른 저작권을 따르니 링크만 거는 편이 안전합니다.

### 9. 숫자 읽는 법

- `open_issues_count` 3 = **이슈 2 + PR 1**입니다.
- 별·포크·이슈·구독자 숫자는 **2026-12-30 07:10 KST** GitHub API 스냅샷입니다. 수시로 변합니다(06:06 KST에는 별 47,632였고 07:00에 47,639, 07:10에 47,640이었습니다).
- `wc -w` 기준 44,732단어에는 마크다운 기호·링크 URL·목차도 포함됩니다. 본문 섹션 합계는 44,112단어입니다.
- 기여자 14명은 REST API 기준이고, 커밋 40개 중 27개는 Karan Pratap Singh이 직접 올렸습니다(나머지 13명 각 1커밋).

## 오늘의 실무 포인트 (인사이트)

- **챕터 순서가 곧 설계 리뷰 순서다.** 이 코스는 “네트워크(Chapter I) → 데이터(Chapter II) → 아키텍처(Chapter III) → 신뢰성·보안(Chapter IV) → 실전(Chapter V)” 순서로 짜여 있습니다. 새 시스템 설계 문서를 쓸 때 이 다섯 묶음을 목차로 삼으면, “로드 밸런싱은 어떻게?”, “캐시는 어디에?”, “복제는 비동기인가?”, “서킷 브레이커·레이트 리미터는?”, “TLS·OIDC는?” 같은 질문을 빠뜨리지 않게 됩니다.
- **인터뷰 7단계는 설계 문서(ADR·리뷰)의 템플릿으로도 통한다.** 요구사항 3분류(기능·비기능·확장) → 규모·읽기/쓰기 비율 추정 → 데이터 모델 → API → 고수준 컴포넌트 → 상세 설계(파티셔닝·캐시·부하 분산) → 병목·단일 장애점 해결. URL Shortener 편처럼 **100:1 읽기/쓰기 비율, 40/초 쓰기, 4,000/초 읽기, 6 TB 저장**처럼 가정을 숫자로 적어 두면 리뷰에서 토론이 빨라집니다.
- **“Everything is a trade-off”를 표로 남겨라.** README에는 Advantages 16곳·Disadvantages 11곳이 붙어 있습니다. 설계 리뷰에서 “이 선택의 단점과, 어떤 조건이 바뀌면 뒤집히는가”를 묻는 체크리스트로 그대로 씁니다. Chapter IV의 멱등성(Idempotency) 절이 설명하듯 “네트워크는 응답을 잃고, 클라이언트는 타임아웃하고, 로드 밸런서는 재시도한다”는 전제에서 **재시도를 안전하게 만드는 것**이 멱등성입니다. 결제·주문 API 설계에서 바로 쓰이는 문장입니다.
- **라이선스가 NC-ND인 점이 이 저장소의 최대 제약이다.** 사내 스터디에 쓰려면 링크를 공유하거나 아주 짧은 인용만 하고, **번역본·요약본 배포·도식 재배포는 저자 허가가 필요**합니다. 이 글의 32편(system-design-101)도 NC-ND이고, 33편(system-design-primer)만 CC BY 4.0이니 재사용 전에는 항상 LICENSE 원문부터 확인하세요.
- **GitHub이 항상 가장 최신판이다.** Idempotency(Chapter IV)는 저장소 README에는 2026년에 추가됐지만 Leanpub 전자책 목차에는 아직 없습니다. 무료 웹·README로 읽고, 종이처럼 들고 다니고 싶을 때만 전자책을 사는 편이 낫습니다.
- **이미지 의존성을 기억하라.** README 도식은 이 저장소가 아니라 `portfolio` 저장소의 raw URL에서 옵니다. 오프라인 보관·사내 미러가 필요하면 `diagrams/`의 Excalidraw 원본 43개를 직접 렌더해 두어야 합니다.
- **읽는 시간을 가늠하라.** 44,732단어는 영어 기준 분당 200단어로 약 3.7시간, 분당 120단어면 약 6시간입니다. Chapter V(실전 5편)가 전체의 3분의 1(14,417단어)이므로, 시간이 없는 사람은 **인터뷰 7단계 + URL Shortener 1편**부터 읽고 Chapter I~IV로 돌아가는 순서도 괜찮습니다.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요?

네. GitHub README와 작성자 웹사이트(karanpratapsingh.com/courses/system-design)의 강의 본문은 무료이고 로그인도 필요 없습니다. 다만 같은 내용을 PDF·EPUB로 묶은 Leanpub 전자책은 최소·권장 19.99달러(276쪽·DRM 없음·무료 업데이트)입니다. README에 링크된 외부 자료(블로그·논문·제품 문서)는 각자 조건이 다릅니다.

### Q. 라이선스가 NOASSERTION으로 나오는데, 실제로는 무엇인가요?

**CC BY-NC-ND 4.0**입니다. `LICENSE` 파일 첫 줄이 “Attribution-NonCommercial-NoDerivatives 4.0 International”이고 Creative Commons 법률 전문 402줄이 그대로 들어 있습니다. GitHub API `license` 칸이 `Other` / `NOASSERTION`인 것은 자동 판별이 이 파일(저작자 고지 줄·README 라이선스 문단이 없는 형태)을 표준 라이선스로 확정하지 못한 결과로 보이며, 라이선스가 없다는 뜻이 아닙니다.

### Q. 한국어 번역이 있나요? 번역해서 올려도 되나요?

저장소에 번역은 **없습니다**. 작성자는 2024-01-11 이슈 #35에서 한국어 번역 요청에 “CC-NC-ND 4.0은 저작권이 있는 자료라 번역은 2차적 저작물이므로 허락할 수 없다. 다만 이 저장소에 `translations/ko.md`로 기여해 병합되면 링크·게시는 자유”라고 답했습니다. 저장소 밖에 번역본을 따로 올리는 것은 허가 대상이며, 현재까지 번역 허가가 공개적으로 확인된 사례는 없습니다.

### Q. 블로그·회사 자료에 인용해도 되나요?

출처(Karan Pratap Singh, karanpratapsingh/system-design)와 라이선스(CC BY-NC-ND 4.0)를 밝히고 **짧게 인용**하는 것은 괜찮습니다. NC(비영리) 조건 때문에 광고 수익이 붙는 페이지에 본문을 통째로 실어 나르거나 유료 자료에 재수록하는 것은 피해야 합니다. ND(변형 금지) 조건 때문에 번역·요약 재편집·도식 수정본 배포는 허가가 필요합니다. 이 글도 도식은 싣지 않고 짧은 인용만 했습니다.

### Q. 전자책과 GitHub 내용이 같은가요?

같은 강의를 바탕으로 한 PDF·EPUB 판본(276쪽)이지만 **GitHub README가 더 최신**입니다. Leanpub 목차의 Chapter IV에는 10개 토픽이 있고, 2026년에 저장소에 추가된 Idempotency(11번째 토픽)가 빠져 있습니다.

### Q. 입문자도 볼 수 있나요?

처음부터 IP·OSI 7계층·TCP/UDP·DNS를 설명하고, NoSQL·정규화·CAP 같은 용어도 예시 제품(Redis, MinIO, Kafka, DynamoDB 등)과 함께 풀어 주므로 **기초가 있는 개발자라면 입문에서 중급까지** 따라갈 수 있습니다. 서버·웹 개발 경험이 전혀 없다면 Chapter I의 첫 토픽(IP, OSI)부터 천천히 읽는 편이 좋습니다.

### Q. 시간이 없을 때 가장 먼저 읽을 곳은 어디인가요?

Chapter V의 “System Design Interviews”(912단어, 7단계)와 URL Shortener 편(2,446단어)부터 읽어 보세요. 답변 순서와 어림 계산이 어떻게 이어지는지 감이 온 뒤에 Chapter I~IV로 돌아가면 설명이 훨씬 빨리 흡수됩니다.

### Q. 실행해 볼 수 있는 코드가 있나요?

없습니다. 코드 파일 0개이고, README의 코드 블록 25개도 API 시그니처(TypeScript/TSX 20개), GraphQL·SQL·Protobuf·JSON 예시일 뿐입니다. 도식 43개를 Excalidraw로 직접 열어 고쳐 보는 것이 유일한 “실습”에 가깝습니다.

### Q. 기여하려면?

`CONTRIBUTING.md`를 따릅니다. 이슈를 먼저 열고, fork → 브랜치 → PR로 올립니다. 오타 수정이 아닌 콘텐츠를 기여하면 저자(와 출판사)가 쓸 수 있는 비독점 라이선스를 부여하는 데 동의하는 것이니 주의하세요. 7일 무활동 시 stale 봇이 닫으므로 PR 후 응답이 없으면 다시 확인하는 편이 좋습니다.

### Q. 아쉬운 점이나 한계는 무엇인가요?

- **검증·연습 문제가 없다**: 문제 풀이·퀴즈·Anki 카드가 없어, 반복 연습은 system-design-primer의 몫입니다.
- **한 문서에 몰린 5,761줄**: README 하나가 316 KB라 읽는 부담이 크고, 태블릿·인쇄용 목차나 챕터 분리가 없습니다(이슈 #63이 GitHub Wiki를 요청한 배경).
- **도식은 다른 저장소 호스팅**: portfolio 저장소의 raw URL에 의존합니다.
- **신선도**: 2022~2023년 중심이며 Kubernetes·Serverless는 예시로만 등장하고 LLM·벡터 DB 같은 최신 주제는 다루지 않습니다.
- **라이선스가 NC-ND**: 번역·재배포·상업적 활용이 제한적입니다.
- **이슈·PR 관리가 뜸함**: 7일 stale 봇으로 PR이 닫히고, 2022년부터 열린 PR #13과 이슈 #63이 아직 열려 있습니다.

## 원문 및 관련 링크

- GitHub 저장소: [karanpratapsingh/system-design](https://github.com/karanpratapsingh/system-design) · [README.md](https://github.com/karanpratapsingh/system-design/blob/main/README.md) · [LICENSE](https://github.com/karanpratapsingh/system-design/blob/main/LICENSE) · [CONTRIBUTING.md](https://github.com/karanpratapsingh/system-design/blob/main/CONTRIBUTING.md) · [CODE_OF_CONDUCT.md](https://github.com/karanpratapsingh/system-design/blob/main/CODE_OF_CONDUCT.md) · [diagrams/](https://github.com/karanpratapsingh/system-design/tree/main/diagrams) · [.github/](https://github.com/karanpratapsingh/system-design/tree/main/.github)
- 읽는 곳·구매: [작성자 웹사이트 강의](https://karanpratapsingh.com/courses/system-design) · [Leanpub 전자책](https://leanpub.com/systemdesign) · [Excalidraw](https://excalidraw.com) · [CC BY-NC-ND 4.0 원문](https://creativecommons.org/licenses/by-nc-nd/4.0/)
- 작성자·관련 저장소: [Karan Pratap Singh GitHub](https://github.com/karanpratapsingh) · [portfolio(도식 이미지 호스팅)](https://github.com/karanpratapsingh/portfolio) · [learn-go](https://github.com/karanpratapsingh/learn-go)
- 이슈·PR 기록: [이슈 #35 (한국어 번역 문의와 작성자 답변)](https://github.com/karanpratapsingh/system-design/issues/35) · [이슈 #38 (중국어 번역 문의)](https://github.com/karanpratapsingh/system-design/issues/38) · [이슈 #71 (아랍어 번역 허가 요청)](https://github.com/karanpratapsingh/system-design/issues/71) · [이슈 #63 (GitHub Wiki 요청)](https://github.com/karanpratapsingh/system-design/issues/63) · [PR #13 (열린 PR, Transaction isolation levels)](https://github.com/karanpratapsingh/system-design/pull/13) · [PR #72 (Idempotency)](https://github.com/karanpratapsingh/system-design/pull/72) · [PR #74 (마지막 병합)](https://github.com/karanpratapsingh/system-design/pull/74)
- 관련 글: [ByteByteGoHq/system-design-101 — 도식 400장·15개 카테고리로 복잡한 시스템을 설명하는 면접·입문용 시각 가이드](/bytebytego-system-design-101-visual-guides/) · [donnemartin/system-design-primer — 시스템 설계 주제 15개· 문제 풀이 14개·Anki 56장을 담은 교과서형 면접 가이드](/system-design-primer-interview-guide/) · [오픈소스 추천 카테고리](/category/github-picks/)

> 기준: 저장소 메타데이터(별 47,640 · 포크 6,202 · 구독자 371 · `open_issues_count` 3 = 열린 이슈 2 + 열린 PR 1 · 이슈 누적 26(열린 2·닫힌 24) · PR 누적 48(열린 1·병합 16·닫힌 31) · 기여자 REST API 14명(익명 포함 15명) · 커밋 40개 · 생성 2022-08-16 03:59 KST · 최신 커밋 `1d4295e` 2026-12-14 07:47 KST · `pushed_at` 2026-12-14 07:47 KST · 브랜치 1개 · 릴리스 0개 · 태그 0개 · 저장소 크기 5,572 KB · 작업 트리 54개 파일·12,584,802 bytes · GitHub 언어 감지 없음 · CC BY-NC-ND 4.0 / API `NOASSERTION` · 주제 10개 · Discussions 없음 · 조회 2026-12-30 07:10 KST GitHub API 기준). 내용 규모는 같은 날 클론한 `main`(커밋 `1d4295e`)을 직접 집계한 값입니다(README 5,761줄·44,732단어·316,692 bytes · H1 61개 중 본문 59 · H2 248 · H3 308 · 목차 59항목(Getting Started 1·Chapter I 12·Chapter II 15·Chapter III 12·Chapter IV 11·Chapter V 6·Appendix 2) · 도식 참조 85회·고유 82장 · 코드 블록 25개 · 외부 링크 505개(`http://` 11) · Examples 16곳 · Advantages 16곳 · Disadvantages 11곳 · Excalidraw 원본 43개). 대표 이미지는 이 글을 위해 새로 생성한 AI 개념 일러스트(1344×756, 텍스트·로고 없음)입니다.
