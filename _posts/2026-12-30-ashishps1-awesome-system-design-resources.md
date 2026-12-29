---
layout: post
title: "[오픈소스 추천] ashishps1/awesome-system-design-resources — 개념 링크 68개·면접 문제 45개·구현 코드 22파일 833줄로 정리한 시스템 설계 무료 큐레이션 허브 (★ 44,214 · GPL-3.0)"
description: "시스템 설계 개념 링크 68개·면접 문제 45개·구현 코드 22파일(Java·Python 833줄)을 한 README에 모은 무료 큐레이션 허브. GPL-3.0 라이선스와 AlgoMaster 유료 강좌 경계, 시스템 설계·면접 5부작 비교를 정리합니다."
date: 2026-12-30 07:40:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "SystemDesign", "시스템설계", "면접준비", "Java", "구현코드"]
image:
  path: /images/awesome-system-design-resources-2026-12-30.png
  alt: "ashishps1/awesome-system-design-resources 대표 이미지 — 별 모양 북마크와 책장·링크 카드 더미가 놓인 중앙 허브 플랫폼에서 데이터베이스·캐시(번개)·CDN 지구본·서버 랙·로드밸런서·아키텍처 흐름도 타일로 점선 화살표가 뻗어 나가고, 옆에 코드 편집기 창 두 개가 놓인 시스템 설계 큐레이션 허브 개념 일러스트(텍스트 없음)"
permalink: /awesome-system-design-resources-guide/
---

지난 네 편에서 시스템 설계·면접 인터뷰를 준비하는 저장소 넷 — 도식 400장의 [ByteByteGoHq/system-design-101](/bytebytego-system-design-101-visual-guides/), 교과서형 [donnemartin/system-design-primer](/system-design-primer-interview-guide/), 한 코스로 읽는 [karanpratapsingh/system-design](/karanpratapsingh-system-design-course/), 면접 전 과정을 담은 [yangshun/tech-interview-handbook](/tech-interview-handbook-guide/) — 을 차례로 소개했습니다. 앞의 넷은 모두 저자가 직접 쓴 교재·도식·코스·핸드북이었습니다. 오늘 소개하는 다섯 번째 저장소는 결이 다릅니다. 스스로 내용을 쓰는 대신, 이미 세상에 있는 무료 글·영상·논문 가운데 좋은 것을 골라 순서대로 늘어놓은 **큐레이션 허브** — 그리고 그 곁에 핵심 개념을 옮긴 작은 **구현 코드 22파일**을 함께 둔 저장소입니다. [ashishps1/awesome-system-design-resources](https://github.com/ashishps1/awesome-system-design-resources)입니다.

저장소의 한 줄 소개는 **“Learn System Design concepts and prepare for interviews using free resources.”** — 무료 자료로 시스템 설계 개념을 배우고 면접을 준비하라는 뜻입니다. README의 첫 문장도 “This repository contains free resources to learn System Design concepts and prepare for interviews.”입니다.

저장소는 **2023년 10월 25일 10:50 KST**에 만들어졌고(첫 커밋 `f84526a` “Initial commit”, 같은 시각), 이 글을 쓰는 **2026년 12월 30일 07:49 KST** 기준 별 **44,214**개 · 포크 **9,043**개 · 구독자 **474**명입니다. GitHub가 감지한 주 언어는 **Java** — 마크다운 문서 저장소이지만 `implementations/` 폴더에 Java 11개, Python 11개 파일이 있기 때문입니다. 라이선스는 **GPL-3.0**입니다.

이 글에서는 저장소를 직접 클론해 센 숫자로 README에 담긴 링크 143개와 구현 코드 22파일 833줄이 무엇인지 정리하고, 지난 4편과 함께 **시스템 설계·면접 5부작 완결 비교표와 학습 로드맵**을 제안한 뒤, GPL-3.0 라이선스와 AlgoMaster 플랫폼의 무료·유료 경계, 실무 인사이트까지 이어 가겠습니다.

> **이미지 안내**: 맨 위 대표 이미지는 이 글을 위해 새로 만든 AI 개념 일러스트(1344×756, 텍스트·로고 없음)입니다. 저장소의 스크린샷·도식은 싣지 않았고, 본문에 인용한 문장은 모두 짧은 인용과 출처 표시로만 사용했습니다.

## 3줄 핵심 요약

- **시스템 설계 '링크 허브' — 2023년 10월 Ashish Pratap Singh(AlgoMaster)이 공개**: ★ **44,214** · 포크 **9,043** · 기여자 **4명** · 커밋 **156개** · Java 16,514 bytes + Python 13,642 bytes · **GPL-3.0** · 최신 커밋 `a2b0517`(2026-12-05 22:08 KST). README **197줄·767단어**에 마크다운 링크 **143개** — 개념 9개 카테고리 **68개**, 답변 프레임 1개, 면접 문제 **45개**(Easy 10·Medium 23·Hard 12), 강좌 2·뉴스레터 1·책 1·유튜브 채널 7·엔지니어링 글 6·논문 10이 들어 있습니다. `implementations/`에는 **Java 11파일 461줄 + Python 11파일 372줄 = 22파일 833줄**의 구현 코드가 따로 있습니다.
- **다섯 번째 이야기로 '시스템 설계·면접 5부작' 완결 — 앞의 넷과 다르게 '링크 + 코드'다**: 32편은 도식 카탈로그, 33편은 교과서+문제집, 34편은 챕터형 코스, 35편은 면접 전 과정 핸드북이었습니다. 이 저장소는 자기 글을 쓰는 대신 ① 개념을 9개 카테고리 68개 링크로 정리하고 ② 답변 프레임과 면접 문제 45개를 난이도별로 모으고 ③ rate limiting(5종)·load balancing(5종)·consistent hashing(1종)을 Java·Python 코드로 보여줍니다. README의 순서(개념 → 답변 프레임 → 문제 → 참고자료)가 곧 학습 순서입니다.
- **라이선스는 GPL-3.0 — 문서 저장소에 드문 강한 카피레프트, 그리고 링크의 절반은 작성자 플랫폼**: 32·34편은 CC BY-NC-ND 4.0, 33편은 CC BY 4.0, 35편은 MIT였습니다. 이 저장소는 소스 코드 배포 시 같은 라이선스·소스 제공을 요구하는 **GPL-3.0**입니다(README에는 라이선스 문구가 없고 `LICENSE` 파일만 있음). 링크 143개 중 **69개(48.3%)** 가 작성자의 algomaster.io·blog.algomaster.io(개념 링크 68개 중 55개, 81%), **44개(30.8%)** 가 유튜브(면접 문제 45개 중 37개가 영상), 나머지 30개(21.0%)가 제3자 자료입니다. AlgoMaster 강좌는 부분 무료이고 Premium(2026-12-30 기준 월 $39·연 $69 세일·평생 $159)이 따로 있습니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [ashishps1/awesome-system-design-resources](https://github.com/ashishps1/awesome-system-design-resources) · 기본 브랜치 `main` · **2023-10-25 10:50 KST** 생성 · 첫 커밋 `f84526a`(2023-10-25 10:50 KST, “Initial commit”) · 저장소 크기 **2,357 KB** · 작업 트리 **26개 파일**(README 1 · LICENSE 1 · 도식 PNG 2 · 코드 22) · GitHub 주제 10개(`awesome`, `backend`, `computer-science`, `distributed-systems`, `high-level-design`, `hld`, `interview`, `interview-questions`, `scalability`, `system-design`) · Discussions 없음 · 홈페이지 `https://algomaster.io/learn/system-design` |
| 별 · 포크 · 이슈 | ★ **44,214** · 포크 **9,043** · 구독자 **474** · `open_issues_count` **28** = **열린 이슈 9 + 열린 PR 19** · 이슈 누적 **36**(열린 9 + 닫힌 27) · PR 누적 **33**(열린 19 + 닫힌 14 = 병합 3 + 미병합 닫힘 11) · 기여자 REST API **4명**(`ashishps1` 151커밋 · `systemdesign42` 3 · `ajitzero` 1 · `abdulrahim2002` 1) — 2026-12-30 07:49 KST GitHub API 조회 |
| 커밋 · 릴리스 | 누적 커밋 **156개** · 브랜치 **2개**(`main`, `patch-1`) · 릴리스 **0개** · 태그 **0개** · 최신 커밋 `a2b0517`(**2026-12-05 22:08 KST**, “Update README with Master System Design link”) · `pushed_at` 2026-12-05 22:09 KST · 연도별 커밋: 2023년 13 · **2024년 107** · 2025년 27 · 2026년 9 |
| 언어 · 라이선스 | GitHub 언어 **Java** 16,514 bytes + **Python** 13,642 bytes(코드만 집계 — README·도식은 언어 통계에서 빠짐) · **GPL-3.0**(GNU General Public License v3.0, `LICENSE` 674줄·35,149 bytes) · API `license: GPL-3.0` · **README에는 라이선스 언급이 한 줄도 없음** |
| 내용 규모 | README **197줄·767단어·13,648 bytes** · 마크다운 링크 **143개**(HTML 앵커 1개 별도) — 개념 9카테고리 **68** · 답변 프레임 1 · 면접 문제 **45**(Easy 10·Medium 23·Hard 12) · 강좌 2 · 뉴스레터 1 · 책 1 · 유튜브 채널 7 · 엔지니어링 글 6 · 논문 10 · 구현 코드 **22파일 833줄**(Java 11파일 461줄 + Python 11파일 372줄) · 도식 PNG 2장(97 KB + 1.55 MB) |
| 읽는 곳 | GitHub [README](https://github.com/ashishps1/awesome-system-design-resources/blob/main/README.md)(무료·로그인 없음) · [`implementations/` 폴더](https://github.com/ashishps1/awesome-system-design-resources/tree/main/implementations)(README에서 링크되지 않음) · 작성자 플랫폼 [algomaster.io/learn/system-design](https://algomaster.io/learn/system-design) |
| 만든 곳 | **Ashish Pratap Singh**([@ashishps1](https://github.com/ashishps1), 팔로워 14,550) — GitHub 소개 “Building @AlgoMaster-io · YouTube (250k+) · Prev @ Amazon · Interest in Algorithms, Distributed Systems and AI” · AlgoMaster.io 설립자, ex-Amazon·Adobe · X [@ashishps_1](https://x.com/ashishps_1) |

> **숫자 이야기**: `open_issues_count` 28은 이슈 9개와 PR 19개의 합입니다(GitHub은 PR도 이슈로 셉니다). 이 저장소는 **열린 PR(19)이 열린 이슈(9)보다 두 배 많습니다**. 이슈 누적 36개(열린 9·닫힌 27), PR 누적 33개(열린 19·닫힌 14 중 병합 3)입니다.
>
> **커밋 156개 중 107개가 2024년**: 2024년에 커밋 68.6%가 몰려 있습니다. 2023년(10월 생성) 13개, 2025년 27개, 2026년 9개입니다. 2026년 커밋은 1월 3개(Reliability 추가, REST vs GraphQL 추가 등), 2월 4개(도식 교체·확대, 링크 정리), 11월 1개(Database 자료 갱신), 12월 1개(최신 커밋, “Master System Design” 링크 추가)입니다.
>
> **기여자 4명, 사실상 1인 저장소**: 커밋 156개 중 151개(96.8%)를 `ashishps1`이 직접 올렸습니다. 나머지는 `systemdesign42` 3커밋, `ajitzero` 1커밋, `abdulrahim2002` 1커밋입니다. 앞의 4편(기여자 14~177명)과 비교하면 참여 폭이 가장 좁습니다.
>
> **별 수는 분 단위로도 움직입니다**: 06:08 KST 44,205 → 07:39 KST 44,212 → 07:49 KST 44,214였습니다. 이 글의 모든 수치는 2026-12-30 07:49 KST 스냅샷입니다.

## 프로젝트 소개: “무료 링크 143개와 구현 코드 833줄, 시스템 설계의 지도”

### 만든 사람과 배경 — Ashish Pratap Singh, AlgoMaster

저장소는 2023년 10월 25일 Ashish Pratap Singh이 공개했습니다. GitHub 프로필은 **“Building @AlgoMaster-io · YouTube (250k+) · Prev @ Amazon · Interest in Algorithms, Distributed Systems and AI”**이고, 회사는 AlgoMaster.io, 블로그는 algomaster.io입니다. 강좌 소개 페이지의 자기소개는 **“Software Engineer · Educator · Creator (ex-Amazon, Adobe)”**, “I'm the founder of AlgoMaster.io. I've previously worked as a backend engineer at companies like Amazon and Adobe.”입니다.

저장소의 방향은 README 첫머리 두 줄이 압축해 보여 줍니다. “👉 Subscribe to my **AlgoMaster Newsletter** and get a **FREE System Design Interview Handbook** in your inbox.” · “✅ If you are new to System Design, start here: **System Design was HARD until I Learned these 30 Concepts**”. 뉴스레터 구독(무료 핸드북)과 작성자 블로그 글로 이어지는 두 줄이 README 맨 위에 놓여 있고, 바로 아래에 “Master System Design”이라는 algomaster.io 강좌 링크(2026-12-05 마지막 커밋에서 추가)가 있습니다. README 맨 아래 문장은 “If you find this resource helpful, please give it a star ⭐️ and share it with others!”입니다.

이 저장소는 2023년에 만든 **무료 링크 큐레이션**이지만, 그 링크의 절반 가까이가 작성자가 운영하는 AlgoMaster 플랫폼의 글입니다. 무료로 공개된 글을 모아 검색·유입을 만들고, 그 끝에 강좌(Premium)와 뉴스레터를 두는 구조입니다. 이 점은 뒤의 ‘라이선스 · 주의사항’에서 숫자로 다시 다룹니다.

### 저장소 구조 — 파일 지도

| 경로 | 들어 있는 것 | 실측 |
| :--- | :--- | :--- |
| `README.md` | 큐레이션 목차 — 9개 개념 카테고리 + 답변 프레임 + 면접 문제 45개 + 강좌·뉴스레터·책·채널·글·논문 | 197줄 · 767단어 · 13,648 bytes · 마크다운 링크 143개(HTML 앵커 1개 별도) |
| `implementations/java/` | `consistent_hashing` 1 · `load_balancing_algorithms` 5 · `rate_limiting` 5 | 11파일 · 461줄 · 16,514 bytes |
| `implementations/python/` | 같은 3개 주제 11파일 | 11파일 · 372줄 · 13,642 bytes |
| `diagrams/system-design-github.png` | README 상단 대표 도식 — Client 1·2 → Load Balancer → App Server 1·2 → Database·Cache | 1758×1028 · 97 KB · `algomaster.io` 워터마크 포함 |
| `diagrams/interview-template.png` | 7단계 답변 템플릿 — Step 1 Clarify Requirements → Capacity Estimation → High-Level Design → Database Design → API Design → Dive into Key Components → Address Key Issues(Scalability, Reliability) | 2048×1432 · 1.55 MB · **README에서 연결되지 않음** |
| `LICENSE` | GNU General Public License v3.0 전문 | 674줄 · 35,149 bytes · 프로젝트명·저작권자 한 줄 없이 GPL 표준 문구만 |

전체 작업 트리는 **26개 파일**입니다. `.github` 폴더가 없어 **CI·테스트도 없고**, `implementations/` 안에는 별도 README나 예제 문서가 없습니다. README 본문에 `implementations`라는 단어가 **한 번도 나오지 않습니다** — 구현 코드는 README에서 안내하지 않는 곁가지입니다.

## 무엇이 들어 있나 — 개념 링크 68개·면접 문제 45개·구현 코드 22파일 833줄

### 1. 개념 링크 9개 카테고리·68개

README는 시스템 설계 기본기를 9개 카테고리로 나눠 각 항목에 링크 1개씩을 달아 두었습니다. 합계 **68개**입니다.

| 카테고리 | 항목 수 | README에 실린 항목(예시) |
| :--- | :---: | :--- |
| ⚙️ Core Concepts | 9 | Scalability · Availability · Reliability · SPOF · Latency vs Throughput vs Bandwidth · Consistent Hashing · CAP Theorem · Failover · Fault Tolerance |
| 🌐 Networking Fundamentals | 8 | OSI Model · IP Addresses · DNS · Proxy vs Reverse Proxy · HTTP/HTTPS · TCP vs UDP · Load Balancing · Checksums |
| 🔌 API Fundamentals | 8 | APIs · API Gateway · REST vs GraphQL · WebSockets · Webhooks · Idempotency · Rate limiting · API Design |
| 🗄️ Database Fundamentals | 9 | Databases Types · ACID Transactions · SQL vs NoSQL · Database Scaling · Database Indexes · Database Partitioning · Database Sharding · Database Replication · Bloom Filters |
| ⚡ Caching Fundamentals | 5 | Caching 101 · Caching Strategies · Cache Eviction Policies · Distributed Caching · Content Delivery Network (CDN) |
| 🔄 Asynchronous Communication | 4 | Pub/Sub · Message Queues · Message Brokers · Change Data Capture (CDC) |
| 🧩 Distributed System and Microservices | 8 | HeartBeats · Service Discovery · Consensus Algorithms · Distributed Locking · Gossip Protocol · Circuit Breaker · Disaster Recovery · Distributed Tracing |
| 🖇️ Architectural Patterns | 5 | Client-Server · Microservices · Serverless · Event-Driven · Peer-to-Peer (P2P) |
| ⚖️ System Design Tradeoffs | 12 | Top 15 Tradeoffs · Vertical vs Horizontal Scaling · Concurrency vs Parallelism · Long Polling vs WebSockets · Batch vs Stream Processing · Stateful vs Stateless Design · Strong vs Eventual Consistency · Read-Through vs Write-Through Cache · Push vs Pull Architecture · REST vs RPC · Synchronous vs. asynchronous communications · Latency vs Throughput |
| **합계** | **68** | 9개 카테고리 |

개념 링크의 출처를 세어 보면 **68개 중 55개(80.9%)가 작성자 플랫폼의 글**입니다 — `algomaster.io/learn/system-design/…` 32개, `blog.algomaster.io/p/…` 23개입니다. 나머지 13개만 외부 글입니다: Medium 4 · Druva 1 · Cockroach Labs 1 · Martin Kleppmann 블로그 1 · High Scalability 1 · Google Cloud 1 · Dynatrace 1 · Confluent 1 · Spiceworks 1 · AWS 1.

### 2. 답변 프레임 1개와 면접 문제 45개

개념 목록 다음에는 **“How to Answer a System Design Interview Problem”** 링크(답변 프레임, algomaster.io)가 하나 있고, 곧바로 **System Design Interview Problems**가 Easy·Medium·Hard 세 묶음으로 이어집니다. 합계 **45개**입니다.

| 난이도 | 문제 수 | AlgoMaster 글 | 유튜브 영상 | 문제 예시 |
| :--- | :---: | :---: | :---: | :--- |
| Easy | 10 | 3 | 7 | Design URL Shortener like TinyURL · Design Autocomplete for Search Engines · Design Load Balancer · Design Content Delivery Network (CDN) · Design Parking Garage · Design Vending Machine · Design Distributed Key-Value Store · Design Distributed Cache · Design Authentication System · Design Unified Payments Interface (UPI) |
| Medium | 23 | 5 (algomaster.io 4 + 블로그 1) | 18 | Design WhatsApp · Design Spotify · Design Instagram · Design Notification Service · Design Distributed Job Scheduler · Design Tinder · Design Facebook · Design Twitter · Design Reddit · Design Netflix · Design Youtube · Design Google Search · Design E-commerce Store like Amazon · Design TikTok · Design Shopify · Design Airbnb · Design Rate Limiter · Design Distributed Message Queue like Kafka · Design Flight Booking System · Design Online Code Editor · Design an Analytics Platform · Design Payment System · Design a Digital Wallet |
| Hard | 12 | 0 | 12 | Design Location Based Service like Yelp · Design Uber · Design Food Delivery App like Doordash · Design Google Docs · Design Google Maps · Design Zoom · Design File Sharing System like Dropbox · Design Ticket Booking System like BookMyShow · Design Distributed Web Crawler · Design Code Deployment System · Design Distributed Cloud Storage like S3 · Design Distributed Locking Service |
| **합계** | **45** | **8** | **37** | 45개 중 37개(82.2%)가 유튜브 영상 |

- **난이도별 구성**: Easy 10 · Medium 23 · Hard 12. 앞서 소개한 33편 system-design-primer의 문제 풀이 14개보다 범위가 넓고, 34편 karanpratapsingh의 실전 설계 5편보다 훨씬 촘촘합니다.
- **링크 유형**: 45개 중 37개가 유튜브 영상이고, 8개만 글로 읽습니다(algomaster.io 7 · blog.algomaster.io 1). 문제마다 답안이 저장소 안에 있는 것이 아니라 **밖으로 링크**되어 있습니다.
- **알려진 링크 오류 하나**: Easy의 “Design Autocomplete for Search Engines” 링크가 `…/design-instagram`으로 연결돼 있습니다. 2026-06-21 이슈 #56(“Bug: Fix a link in README: AutoComplete for Search Engines”)으로 제기됐고, 2026-08-05 PR #57이 고치는 PR이지만 아직 열린 채입니다.

### 3. 그 밖의 마무리 목록 — 강좌·뉴스레터·책·채널·글·논문 (27개)

| 묶음 | 개수 | 내용 |
| :--- | :---: | :--- |
| 📇 Courses | 2 | System Design Fundamentals · System Design Interviews — 둘 다 algomaster.io 강좌 |
| 📩 Newsletters | 1 | AlgoMaster Newsletter(blog.algomaster.io) |
| 📚 Books | 1 | Designing Data-Intensive Applications — 링크는 인도 아마존(`amazon.in`, ISBN 9352135245) |
| 📺 YouTube Channels | 7 | Tech Dummies Narendra L · Gaurav Sen · codeKarle · ByteByteGo · System Design Interview · sudoCODE · Success in Tech |
| 📜 Must-Read Engineering Articles | 6 | How Discord stores trillions of messages · Building In-Video Search at Netflix · How Canva scaled Media uploads from Zero to 50 Million per Day · How Airbnb avoids double payments in a Distributed Payments System · Stripe’s payments APIs - The first 10 years · Real time messaging at Slack |
| 🗞️ Must-Read Distributed Systems Papers | 10 | Paxos · MapReduce · The Google File System · Dynamo · Kafka · Spanner · Bigtable · ZooKeeper · The Log-Structured Merge-Tree (LSM-Tree) · The Chubby lock service |
| **합계** | **27** | 개념 68 + 답변 프레임 1 + 문제 45 + 이 27 = 141, 여기에 README 상단 안내 링크 2개(뉴스레터 bit.ly, 30 Concepts 블로그)를 더하면 143 |

논문 10편 중 4편(Google File System·Spanner·Bigtable·Chubby)은 `static.googleusercontent.com`의 PDF이고, 나머지 6편은 `lamport.azurewebsites.net`(Paxos) · `research.google.com`(MapReduce) · `allthingsdistributed.com`(Dynamo) · `notes.stephenholiday.com`(Kafka) · `usenix.org`(ZooKeeper) · `cs.umb.edu`(LSM-Tree)로 각기 다른 사이트에 흗어져 있습니다. README의 마크다운 링크 143개 중 `http://`는 **1개**(개념 링크 Gossip Protocol · highscalability.com)뿐입니다.

### 4. 구현 코드 22파일 833줄 — Java 11 + Python 11

`implementations/`에는 같은 3개 주제를 Java와 Python 두 언어로 각각 구현한 파일이 **22개** 있습니다. README가 이 폴더를 언급하지 않으니, 존재를 모르면 지나치기 쉽습니다.

| 주제 | Java (파일·줄) | Python (파일·줄) | 구현된 것 |
| :--- | :---: | :---: | :--- |
| Consistent hashing | 1 · 86 | 1 · 80 | `ConsistentHashing.java` · `consistent-hashing.py` — MD5 링크 순환 맵(TreeMap/정렬 리스트) + 가상 노드 replication |
| Load balancing algorithms | 5 · 189 | 5 · 122 | IP hash · least connections · least response time · round robin · weighted round robin |
| Rate limiting | 5 · 186 | 5 · 170 | fixed window counter · leaky bucket · sliding window counter · sliding window log · token bucket |
| **합계** | **11 · 461** | **11 · 372** | **22파일 · 833줄 · 30,156 bytes** |

- **줄 수 기준**: 파일 내용을 줄 단위로 센 값입니다. Python 파일 11개 전부와 `TokenBucket.java`는 마지막 줄에 개행이 없어 `wc -l`로는 Java 460줄·Python 361줄로 1줄씩 적게 나옵니다.
- **Java 클래스 구조**: 11개 모두 `public class`. 그중 6개(`ConsistentHashing`·로드밸런싱 5개)는 `main`이 있어 그대로 실행되고, rate limiting 5개는 `allowRequest()` 메서드만 있는 **라이브러리 클래스**입니다.
- **패키지 선언 혼재**: 6개(`consistent_hashing` 1 + `rate_limiting` 5)는 `package implementations.java.…` 선언이 있고, `load_balancing_algorithms` 5개는 패키지 선언 없이 기본 패키지에 있습니다. 그래도 한 폴더에서 `javac`로 함께 컴파일됩니다.
- **Python 파일명 특이점**: `round_robin.py.py`(확장자 두 번)가 그대로 들어 있습니다. 실행은 되지만(`python3 round_robin.py.py`) `import round_robin`은 찾지 못합니다.

### 5. 직접 컴파일·실행해 봤다 — 전부 통과, 그리고 몇 가지 특이점

Java는 **Temurin JDK 21.0.13.1**을 받아 11개 파일을 모두 컴파일했고, `main`이 있는 6개를 실행했습니다. Python은 3.12 환경에서 11개 파일 모두 `py_compile`을 통과했고, 예제 코드를 직접 실행했습니다.

```bash
# Java — 한 번에 컴파일 (JDK 21)
javac -d out $(find implementations/java -name '*.java')          # 11개 모두 성공

# main이 있는 6개 실행
java -cp out RoundRobin                                             # Server1 Server2 Server3 반복
java -cp out IPHash                                                 # 192.168.0.1 → Server1 …
java -cp out WeightedRoundRobin                                     # Server1 ×5 → Server2 → Server3
java -cp out LeastConnections
java -cp out LeastResponseTime                                      # Request 1 -> Server1, 0.61s …
java -cp out implementations.java.consistent_hashing.ConsistentHashing   # UserA → S2 → S6

# Python — 11개 컴파일 확인과 예제 실행
python3 -m py_compile implementations/python/*/*.py                 # 11개 모두 성공
python3 implementations/python/rate_limiting/token_bucket.py        # True ×10 → False ×5 → (5초 뒤) True
python3 implementations/python/load_balancing_algorithms/round_robin.py.py   # Server1~Server3 순환
python3 implementations/python/consistent_hashing/consistent-hashing.py      # S2 S5 S6 S5
```

- **rate limiter 5개는 `main`이 없어** 테스트 하네스를 하나 써서 `allowRequest()`만 호출했습니다. 고정 창 2초·3회(`FixedWindowCounter(2, 3)`), 슬라이딩 카운터·슬라이딩 로그(`(2, 3)`), 토큰 버킷·누수 버킷(`(3, 1)`) 모두 첫 3번은 True, 나머지 2번은 False(`TTTFF`)로 기대대로 동작했습니다.
- **Python은 `if __name__ == "__main__":` 가드 없이** 파일 아래에 사용 예제가 바로 붙어 있습니다. 그래서 실행하면 예제가 재생되지만, `import`해도 데모가 함께 돌아갑니다.
- **테스트·CI 없음**: `.github` 폴더도, 테스트 파일도 없습니다. 위 컴파일·실행 검증은 이 글이 직접 한 것입니다(저장소에 검증 코드는 없음).
- **이슈 #20(2024-08-25, 열림, 댓글 2)**: `SlidingWindowLog` 구현이 작성자의 블로그 글 설명과 다르다는 지적입니다 — “the request is added to the queue even if the request isn't allowed. But in the implementation you check if the queue size is less than capacity before adding.” 같은 글에서 `LeakyBucket`과 거의 같은 구조라는 점도 짚습니다. 두 파일을 실제로 열어 보면 둘 다 `Queue`를 쓰고 크기로 허용 여부를 정하는 구조가 닮아 있습니다.

## 시스템 설계·면접 5부작 한눈에 비교

오늘 이 글로 2026-12-30 하루 동안 이어 온 **시스템 설계·면접 저장소 5편**이 완결됩니다. 다섯 저장소를 한 표에 놓으면 역할이 뚜렷하게 갈립니다.

| 항목 | 32편 [ByteByteGoHq/system-design-101](/bytebytego-system-design-101-visual-guides/) | 33편 [donnemartin/system-design-primer](/system-design-primer-interview-guide/) | 34편 [karanpratapsingh/system-design](/karanpratapsingh-system-design-course/) | 35편 [yangshun/tech-interview-handbook](/tech-interview-handbook-guide/) | 36편 ashishps1/awesome-system-design-resources (이 글) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 한 줄 역할 | 시스템 설계 **도식 카탈로그** | 시스템 설계 **교과서 + 문제집** | 시스템 설계 **챕터형 코스** | **면접 전 과정 핸드북**(이력서→코딩→행동→협상) | **무료 링크 허브 + 구현 코드** |
| 다루는 범위 | 15개 카테고리 · 가이드 400편 | 주제 15개 + 문제 풀이 14개 + 부록 | 챕터 5개 · 토픽 56개 + 실전 설계 5편 | 8개 챕터 46개 가이드(시스템 설계는 1편뿐) | 개념 9카테고리 **68링크** + 면접 문제 **45개** + 참고자료 27 |
| 분량 | 본문 76,307단어(편당 중앙값 184단어) | README 1,839줄·12,029단어 + 풀이 8편 2,855줄 | README 5,761줄·44,732단어 | 가이드 46편 5,657줄·52,958단어 | README **197줄·767단어** + 코드 **833줄** |
| 코드 | TypeScript 1개 | Python 14모듈 1,062줄 + 노트북 6개 | 0 | TypeScript Docusaurus 사이트 | **Java 11 + Python 11 = 22파일 833줄** |
| 연습·암기 | 없음 | **Anki 56장** | 없음 | 워크북 과제 135개 · Grind 75 · 연습 링크 132 | **면접 문제 45개(난이도별)** · 논문 10 · 엔지니어링 글 6 |
| 라이선스 | CC BY-NC-ND 4.0 | CC BY 4.0 | CC BY-NC-ND 4.0 | MIT | **GPL-3.0** |
| 최신 커밋 | 2026-12-27 `8b7c285` | 2026-03-20 `ae9bbd7` | 2026-12-14 `1d4295e` | 2026-12-29 `4c5bbfa` | 2026-12-05 `a2b0517` |
| 별 · 포크 | ★ 91,990 · 포크 10,240 | ★ 382,082 · 포크 59,672 | ★ 47,640 · 포크 6,202 | ★ 144,194 · 포크 16,916 | ★ **44,214** · 포크 **9,043** |
| 기여자 · 커밋 | 16명 · 26커밋 | 121명 · 343커밋 | 14명 · 40커밋 | 177명 · 1,354커밋 | **4명 · 156커밋** |

*(32~35편의 수치는 각 글을 발행한 2026-12-30 06:26·06:45·07:10·07:26 KST에 조회한 값이고, 36편은 07:49 KST 조회 값입니다.)*

### 다섯 편의 역할 분담 — 어디가 겹치고 어디가 다른가

- **32편 system-design-101 — 눈으로 잡는 지도**: 도식 400장이 시스템 구성 요소 하나하나를 그림으로 보여 줍니다. 코드도 연습 문제도 없어, '큰 그림 잡기'에 최적입니다.
- **33편 system-design-primer — 깊이와 연습**: 주제 15개를 교과서처럼 읽고 문제 풀이 14개로 확인합니다. Anki 56장과 Python 예제 1,062줄이 유일하게 붙어 있는 '연습 도구'입니다.
- **34편 karanpratapsingh/system-design — 순서대로 읽는 코스**: 5개 챕터 56개 토픽과 실전 설계 5편을 한 README(5,761줄)로 정독합니다.
- **35편 tech-interview-handbook — 면접 전형 전체**: 시스템 설계는 1편뿐이고, 이력서·코딩 면접·알고리즘 18토픽·행동 면접·오퍼 협상까지 다룹니다.
- **36편 awesome-system-design-resources — 링크와 코드**: ① 개념 68개를 9개 카테고리로 나눠 **최신 글·영상·논문까지 밖으로 연결**하고 ② 면접 문제를 45개 난이도별로 모으고 ③ rate limiting·load balancing·consistent hashing 세 주제는 **Java·Python 두 언어 코드**로 보여 줍니다. 앞의 32~34편이 다루는 개념과 겹치지만, '직접 쓴 교재'가 아니라 '모아 둔 목록'이며, 유일하게 **코드 구현이 들어 있는** 저장소입니다.

### 학습 로드맵 추천 — 다섯 편을 어떤 순서로 쓸까

**① 4주 정독 코스 — 면접이 한 달 이상 남았다면**

| 주차 | 함께 볼 자료 | 할 일 |
| :--- | :--- | :--- |
| 1주차 | 32편 system-design-101 + 34편 karan 코스 1~2챕터 | 도식으로 전체 지도를 잡고 개념 용어를 정리합니다. 36편 Core Concepts 9개 링크로 모르는 용어를 보충합니다. |
| 2주차 | 33편 system-design-primer 주제 15개 + 36편 개념 링크 68개 | 교과서를 읽고, 약한 주제는 36편 링크(특히 Tradeoffs 12개)로 파고듭니다. |
| 3주차 | 33편 문제 풀이 14개 + 36편 면접 문제 45개 중 12개 | 난이도 Medium부터 화이트보드에 그리며 소리 내어 풉니다. |
| 4주차 | 36편 구현 코드 22파일 + 35편 tech-interview-handbook | rate limiter 5종·load balancer 5종·consistent hashing을 직접 다시 짜 보고, 35편으로 행동 면접·이력서·전형 순서를 점검합니다. |

**② 3일 속성 — 면접이 코앞이라면**

1. **1일차**: 32편 system-design-101 도식 400장 훑기 → 34편 실전 설계 5편(작은 설계 예시 5개)을 읽습니다.
2. **2일차**: 36편 면접 문제 Medium 23개 제목을 보며 각각 3분씩 구조만 말해 보고 → 33편 문제 풀이 14개로 답안을 확인합니다.
3. **3일차**: 36편의 Tradeoffs 12개 링크(강한 일관성 vs 결과적 일관성, REST vs RPC 등)를 외우고 → 35편 행동 면접 질문·치트시트와 이력서 가이드를 봅니다.

**③ 사내 스터디 — 팀으로 쓴다면**

주 1토픽으로 34편 karan 코스를 교재 삼고, 같은 주제의 36편 링크를 '더 읽을거리'로 붙입니다. 36편의 구현 코드는 토론 재료로 좋습니다 — 예를 들어 `TokenBucket.java`(36줄)를 각자 다른 언어로 다시 짜서 비교하면 토큰 버킷과 누수 버킷의 차이(이슈 #20에서 지적된 `SlidingWindowLog`와 `LeakyBucket`의 유사성 포함)가 손에 잡힙니다. 스터디 자료를 복제·배포할 때는 라이선스를 먼저 확인하세요 — 35편이 MIT로 가장 자유롭고, 33편은 CC BY 4.0, 32·34편은 NC-ND, 36편은 GPL-3.0입니다.

**④ 상황별 '먼저 볼 편'**

| 지금 상황 | 먼저 볼 편 |
| :--- | :--- |
| 시스템 설계가 처음 | 32편(도식) → 34편(코스) → 36편 개념 링크 |
| 개념은 알지만 말로 못 한다 | 33편 문제 풀이 14개 + 36편 면접 문제 45개 |
| 코드로 확인하고 싶다 | 36편 `implementations/` 22파일 → 33편 Python 예제 1,062줄 |
| 면접 전형 전체가 처음 | 35편 tech-interview-handbook |
| 가볍게 훑고 싶다 | 32편 system-design-101 도식 |

## 라이선스 · 활용 시 꼭 챙길 주의사항

### 1. GPL-3.0 — 문서 저장소에 드문 '강한 카피레프트' 라이선스

`LICENSE` 파일은 **674줄·35,149 bytes**의 GNU General Public License v3.0 전문입니다. 첫 줄 “GNU GENERAL PUBLIC LICENSE, Version 3, 29 June 2007”이고, 프로젝트명이나 “Copyright (C) … Ashish Pratap Singh” 같은 저작권자 표기 한 줄 없이 GPL 표준 문구(적용 방법 안내 포함)만 들어 있습니다. GitHub API의 `license`는 `GPL-3.0`으로 인식합니다. **README에는 라이선스 언급이 한 줄도 없습니다** — 라이선스는 `LICENSE` 파일에만 있습니다.

GPL-3.0은 소프트웨어에 쓰는 대표적인 **강한 카피레프트(strong copyleft)** 라이선스입니다. 문서·링크 목록 저장소에 쓰이는 경우는 드뭅니다.

| GPL-3.0이 뜻하는 것 | 실무 해석 |
| :--- | :--- |
| 복사·수정·배포는 허용된다 | 코드를 받아 읽고, 고치고, 다시 배포할 수 있습니다. 사내 내부 사용·개인 학습은 자유입니다. |
| **배포하면 같은 라이선스가 전염된다** | 이 저장소의 코드를 내 제품·배포물에 넣어 **배포**하면, 그 전체(또는 결합 저작물)를 GPL-3.0으로 공개하고 소스 코드를 제공해야 합니다. |
| 저작권 고지·라이선스 사본을 포함해야 한다 | “저작권 고지와 라이선스 사본을 함께 제공”해야 합니다. |
| 보증 없음 | “AS IS”, 품질·적합성 보증이 없습니다. |

32편·34편은 CC BY-NC-ND 4.0(비영리·변형 금지), 33편은 CC BY 4.0(출처 표시), 35편은 MIT(출처 표시 후 자유 이용)였습니다. 이 저장소만 **GPL-3.0**이라, 다른 네 편처럼 요약하거나 사내 위키에 옮겨 적는 일이 자유롭지 않습니다. 안전한 활용은 **링크로 연결하고 짧은 인용·출처 표시**까지이며, README 본문을 통째로 번역·복제해 배포하는 것은 피하는 편이 좋습니다. 코드를 가져다 쓸 때는 GPL-3.0 의무(배포 시 소스 공개·동일 라이선스)를 감안하세요. 법률 자문이 아니므로 상업적 이용 전에는 원문과 전문가 확인이 필요합니다.

### 2. '무료 자료'라고 하지만 링크의 절반 가까이는 작성자 플랫폼 — 무료와 Premium의 경계

저장소 소개는 “free resources”이지만, 마크다운 링크 143개의 출처를 세어 보면 **69개(48.3%)가 작성자의 AlgoMaster 플랫폼**입니다.

| 출처 | 개수 | 비중 | 비고 |
| :--- | :---: | :---: | :--- |
| algomaster.io | 42 | 29.4% | 개념 글 32 · 문제 7 · 강좌 2 · 답변 프레임 1 |
| blog.algomaster.io | 26 | 18.2% | 개념 글 23 · 문제 1 · 뉴스레터 1 · 상단 30 Concepts 글 1 |
| bit.ly (AlgoMaster Newsletter 구독 링크) | 1 | 0.7% | `https://bit.ly/amghsd` → `blog.algomaster.io/?utm_source=gh…` |
| **AlgoMaster 자체 채널 소계** | **69** | **48.3%** | HTML 앵커(`algomaster.io/learn/system-design/`) 1개는 별도 |
| www.youtube.com | 44 | 30.8% | 면접 문제 영상 37 + 유튜브 채널 7 |
| 그 외 제3자 | 30 | 21.0% | Medium 5 · Google 논문 PDF 4 · 기타 21개 사이트 |
| **합계** | **143** | **100%** | 28개 도메인 · 그중 `http://` 1개 |

무료와 유료의 경계는 이렇습니다.

- **개념 글·문제 글은 로그인 없이 열립니다.** 실제로 `algomaster.io/learn/system-design/scalability` 페이지를 로그인 없이 열어 보면 본문(9분 분량, Updated December 20, 2026)이 전체 표시됩니다. 다만 페이지 위에 “Premium” 표시와 “Unlock Audio” 버튼이 붙어 있습니다.
- **강좌는 부분 무료입니다.** 홈페이지 코스 카드에 “Free” 표시가 눈에 보이는 것은 Data Structures and Algorithms 하나뿐이고, System Design Fundamentals·System Design Interviews·AI Engineering·Low-Level Design·Concurrency Interview에는 없습니다(페이지 메타데이터에는 6개 모두 “Freemium”으로 적혀 있습니다). 강좌 소개 페이지는 “I've made a meaningful portion of this course available for free to support the wider developer community. If you find the course valuable and want to go deeper, you can upgrade to Premium to unlock all premium concepts, videos, animations, exercises, listen mode, and AI features.”라고 적습니다(강좌에는 “150+ Videos with Animations”).
- **AlgoMaster Premium 가격(2026-12-30 07:40 KST 조회)**: Monthly **$39**(1개월) · Annual **$69**(정가 $129, Year-End Sale) · Lifetime **$159**(정가 $329, Year-End Sale). 모두 일회성 결제(자동 갱신 없음)이고, FAQ에는 “We do not offer refunds for our premium content”라고 적혀 있습니다.
- **뉴스레터**: README 상단의 “AlgoMaster Newsletter”는 `bit.ly` 단축 링크로, `blog.algomaster.io` 구독 페이지(`utm_source=gh&utm_medium=sd&utm_campaign=gh`)로 이동합니다. “get a FREE System Design Interview Handbook in your inbox”는 이메일 주소를 받는 대가로 주는 무료 핸드북입니다.
- **책 링크**: Books 1개는 미국 아마존이 아니라 **인도 아마존**(`amazon.in/dp/9352135245`)으로 연결됩니다. 국내 독자에게는 통화·배송이 다른 링크입니다.

정리하면 **내용은 무료로 읽되, 링크의 절반은 작성자 강좌·뉴스레터로 가는 통로**입니다. “무료 자료 모음”이라기보다 “무료로 읽히는 부분을 미끼로 Premium·구독으로 이어지는 퍼널”로 보는 편이 정확합니다.

### 3. 링크 상태 — 오류 1건과 반년째 열린 수정 PR, 유튜브 의존

- **링크 오류 1건(아직 안 고쳐짐)**: Easy의 “Design Autocomplete for Search Engines”가 `…/design-instagram`으로 연결됩니다. 이슈 **#56**(2026-06-21)이 고치기를 요청했고 PR **#57**(2026-08-05, “fix: correct broken link for Design Autocomplete for Search Engines”)까지 올라왔지만 2026-12-30 현재 열린 채입니다.
- **유튜브 의존도 82%**: 면접 문제 45개 중 37개가 유튜브 영상입니다. 저장소가 병합한 PR 3개 중 2개(#28·#37, 2025년)가 바로 **“fix: remove unavailable video”** — 영상 링크가 사라지는 문제를 관리자가 직접 고친 기록입니다.
- **깨지기 쉬운 외부 링크**: `http://` 링크 1개(Gossip Protocol · highscalability.com)가 있고, 나머지 142개는 `https://`입니다. 개념·문제 링크 대부분이 작성자 사이트라 사이트 개편이 있으면 경로가 함께 바뀔 수 있습니다.

### 4. 구현 코드의 한계 — 3개 주제 833줄, 테스트·CI 없음, README에 안내도 없음

- **주제가 3개뿐**: consistent hashing · load balancing · rate limiting입니다. README가 다루는 Database Sharding·Replication, Caching, Message Queue, Consensus 같은 주제에는 코드가 없습니다.
- **분량이 작다**: 22파일 833줄(언어별로 461줄·372줄). 학생이 하루 이틀이면 직접 다시 짜 볼 수 있는 크기입니다.
- **테스트·CI 없음**: `.github` 폴더, 테스트 파일, 의존성 파일(`pom.xml`·`requirements.txt` 등) 모두 없습니다. 이 글이 직접 컴파일·실행해 본 결과 22개 모두 정상 동작했지만, 저장소 차원의 자동 검증은 없습니다.
- **문서화 없음**: `implementations/` 안에 README가 없고, 본문 README에도 이 폴더를 소개하는 문장이 없습니다. 각 파일의 주석과 `main`·예제 출력이 사실상 유일한 설명입니다.
- **알려진 구현 이슈**: 이슈 #20(2024-08-25)이 `SlidingWindowLog`가 블로그 글 설명과 다르다는 점과 `LeakyBucket`과의 구조적 유사성을 지적했고, 아직 열려 있습니다.

### 5. 유지보수 — 2024년에 몰린 커밋, 2026년은 9개

- **연도별 커밋**: 2023년 13 · **2024년 107** · 2025년 27 · 2026년 9. 2024년에 목록 대부분이 만들어졌고, 이후는 링크 교체·도식 수정 같은 가벼운 갱신 위주입니다.
- **2026년**: Reliability 개념 추가(1-06), REST vs GraphQL 추가(1-09), System Design Fundamentals 링크 갱신(1-11), 링크 정리·폐기 주제 삭제(2-08), 도식 교체·경로·크기 수정(2-16~17, 3커밋), Database 자료 갱신(11-01), “Master System Design” 링크 추가(12-05) — 9커밋입니다.
- **릴리스·태그 없음**: 릴리스 0 · 태그 0. 브랜치 2개(`main`, `patch-1`)이고, API의 브랜치 목록에도 `patch-1`이 남아 있습니다.
- **PR 처리**: 누적 PR 33개 중 병합 3개(9.1%), 닫힘 11개, 열린 19개. 2026년에 올라온 PR #53·#52·#48·#56·#57 등도 열린 상태입니다. 제안 이슈 #76(2026-12-27, SSL/TLS 인증서 디코더 자료 제안)도 아직 열려 있습니다.

### 6. 숫자 읽는 법

- `open_issues_count` 28 = **이슈 9 + PR 19**입니다. GitHub은 PR을 이슈로 합쳐 세므로, 이슈만 세려면 검색 API에서 `is:issue`·`is:pr`로 나눠야 합니다.
- 별·포크·이슈·구독자 숫자는 **2026-12-30 07:49 KST** GitHub API 스냅샷입니다(06:08 44,205 → 07:39 44,212 → 07:49 44,214).
- `wc -w` 기준 767단어에는 마크다운 기호와 링크 URL이 한 단어씩 포함됩니다. 링크 143개 대부분이 제목 1~5단어짜리 짧은 항목이라 '읽는 분량'은 문서라기보다 목차에 가깝습니다.
- 줄 수는 파일 내용 기준(마지막 개행 없는 12개 파일 포함) 833줄이며, `wc -l`로 세면 821줄입니다.

## 오늘의 실무 포인트 (인사이트)

- **'링크 모음'의 가치는 목록이 아니라 순서다.** 68개 개념을 Core Concepts → Networking → API → Database → Caching → Async → Distributed → Architectural Patterns → Tradeoffs 순으로 배열하고, 그 뒤에 답변 프레임 1개 → 문제 45개 → 강좌·채널·논문을 놓았습니다. 이 순서를 그대로 학습 순서로 쓰면 됩니다. 자료를 고를 때도 '무엇이 있나'보다 '어떤 순서로 배열했나'가 큐레이션의 실력입니다.
- **개념을 코드로 바꾸는 다리 역할이 이 저장소의 진짜 차별점이다.** 32~34편은 개념을 말로·그림으로·글로 설명하지만, 코드로 보여 주는 것은 이 저장소뿐입니다. rate limiter 5종(고정 창·누수 버킷·슬라이딩 카운터·슬라이딩 로그·토큰 버킷)과 로드밸런서 5종(IP 해시·최소 연결·최소 응답시간·라운드 로빈·가중 라운드 로빈), consistent hashing 1종이 권당 36~86줄로 작게 들어 있습니다. **코드를 지우고 직접 다시 짜 보는 것**이 가장 빠른 활용법이고, Java와 Python 두 판본을 비교하면 같은 알고리즘의 언어별 표현 차이도 보입니다.
- **라이선스는 5부작의 숨은 변별점이다.** 같은 '시스템 설계' 주제라도 32·34편은 CC BY-NC-ND 4.0(비영리·변형 금지), 33편은 CC BY 4.0(출처 표시), 35편은 MIT(자유 이용), 36편은 GPL-3.0(강한 카피레프트)입니다. 사내 스터디·위키에 요약을 올리려면 35편 MIT가 가장 편하고, 33편은 출처만 밝히면 됩니다. 36편의 코드를 제품에 넣어 배포할 계획이라면 GPL-3.0의 소스 공개 의무를 먼저 따져 보세요.
- **'무료'라는 소개와 링크의 목적지를 나눠 봐야 한다.** 링크 143개 중 69개(48%)가 AlgoMaster 자체 채널이고, 개념 링크로 좁히면 68개 중 55개(81%)입니다. 무료 글은 로그인 없이 읽히지만 강좌·영상·애니메이션·연습·AI 기능은 Premium(월 $39·연 $69 세일·평생 $159)이고, 별도 System Design Interviews 코스는 또 다른 유료 상품입니다. 무료 사이트의 '무료'가 어디까지인지 확인하는 습관이 필요합니다.
- **PR 33개 중 병합 3개(9%) — 커뮤니티 기여가 막혀 있다.** 오타 하나 고치는 PR(#57)이 5개월 가까이 열려 있고, 이슈 #56도 6개월째입니다. 기여를 목적으로 하지 말고 **fork해서 내 목록으로** 쓰는 편이 현실적입니다. 반대로 내가 쓰는 링크 목록의 출처와 신선도를 직접 관리하려면 fork가 가장 좋은 방법입니다.
- **영상 링크 의존(45문제 중 37개)은 링크 허브의 구조적 약점이다.** 병합된 PR 2개가 모두 '사라진 영상 제거'였을 만큼 유튜브 링크는 잘 깨집니다. 문제를 공부할 때는 영상 제목·채널을 메모해 두거나, 같은 문제를 33편 primer·34편 실전 설계로 교차 확인하는 편이 좋습니다.
- **README에 연결되지 않은 답변 템플릿이 남아 있다.** `diagrams/interview-template.png`(2048×1432)에는 **7단계 시스템 설계 답변 템플릿**이 담겨 있습니다 — ① Clarify Requirements ② Capacity Estimation ③ High-Level Design ④ Database Design ⑤ API Design ⑥ Dive into Key Components ⑦ Address Key Issues(Scalability, Reliability). README에서 링크하지 않아 모르면 지나치는 파일이지만, 면접 답변 순서를 잡는 데 그대로 쓸 수 있습니다.
- **같은 표본을 직접 세어 보라.** README 첫인상은 "무료 링크 모음"이지만, 링크 143개·코드 833줄·커밋 156개·기여자 4명을 직접 세면 '교재'가 아니라 '1인이 운영하는 포털형 목록'이라는 성격이 보입니다. 숫자 하나로 요약할 때보다 항목별로 나눠 세면 저장소의 쓰임새가 정확해집니다.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요?

저장소의 README와 `implementations/` 코드, 링크된 글 143개는 **로그인 없이 무료로 열립니다**. 다만 링크 143개 중 69개(48.3%)가 작성자 플랫폼(algomaster.io 42 · blog.algomaster.io 26 · bit.ly 뉴스레터 1)이고, AlgoMaster 강좌는 **부분 무료**입니다. 강좌 페이지는 “I've made a meaningful portion of this course available for free”라고 밝히며 Premium으로 “all premium concepts, videos, animations, exercises, listen mode, and AI features”를 연다고 안내합니다. Premium은 2026-12-30 기준 월 $39·연 $69(세일)·평생 $159이고, 별도 [System Design Interviews](https://algomaster.io/learn/system-design-interviews/introduction) 코스도 유료입니다. 뉴스레터(bit.ly → blog.algomaster.io)는 무료 구독 대신 이메일을 받는 구조입니다.

### Q. 라이선스는 무엇이고, 상업적으로 써도 되나요?

**GPL-3.0**(GNU General Public License v3.0)입니다. `LICENSE` 674줄·35,149 bytes이고 README에는 라이선스 문구가 없습니다. GPL-3.0은 소스 코드를 **배포**할 때 같은 라이선스로 소스 공개·라이선스 사본 포함을 요구하는 강한 카피레프트입니다. 사내에서 읽고 직접 구현하는 것은 자유롭지만, 저장소의 코드를 내 제품에 넣어 배포하면 전체를 GPL-3.0으로 공개해야 합니다. 다른 네 편(32·34편 CC BY-NC-ND 4.0, 33편 CC BY 4.0, 35편 MIT)과 달리 요약·번역·재배포가 자유롭지 않으므로, **링크와 짧은 인용** 위주로 쓰는 것이 안전합니다. 법률 자문이 아니므로 상업적 이용 전 원문 확인이 필요합니다.

### Q. 지난 4편과 무엇이 다른가요?

앞의 네 편은 저자가 직접 쓴 **교재**(32편 도식, 33편 교과서, 34편 코스, 35편 면접 핸드북)였고, 이 저장소는 **큐레이션 허브**입니다. 개념 9카테고리 68개 링크, 답변 프레임 1개, 면접 문제 45개, 강좌·채널·논문 27개 링크를 모았고, `implementations/`에 **Java·Python 구현 코드 22파일 833줄**이 있습니다. 다섯 편 비교표와 학습 로드맵은 위 ‘시스템 설계·면접 5부작 한눈에 비교’ 절에 정리했습니다.

### Q. 구현 코드는 직접 실행해 볼 수 있나요?

네. 이 글이 **Temurin JDK 21로 Java 11개 파일을 모두 컴파일**했고, `main`이 있는 6개를 실행해 정상 출력을 확인했습니다. rate limiting 5개는 `main`이 없어 테스트 하네스로 호출했고 모두 기대대로(TTTFF) 동작했습니다. **Python 11개 파일도 `py_compile`을 통과**했고 예제를 실행해 결과를 확인했습니다. 다만 저장소에는 테스트·CI가 없고, Python은 `__main__` 가드 없이 파일 아래에 예제가 붙어 있어 `import`해도 데모가 실행됩니다. 실행 명령은 위 ‘직접 컴파일·실행해 봤다’ 절을 참고하세요.

### Q. 한국어 번역이 있나요?

공식 한국어 번역은 없습니다. 저장소에는 번역 폴더·i18n 설정이 없고 README는 영어뿐입니다. GPL-3.0은 번역·복제 배포에도 라이선스 조건(소스 제공·동일 라이선스 등)이 따르므로, 개인 학습용으로는 브라우저 번역을 쓰고, 사내에 공유할 요약이 필요하면 직접 한국어로 정리해 링크를 거는 편이 무난합니다.

### Q. 입문자·비전공자도 볼 수 있나요?

README 첫머리가 “If you are new to System Design, start here: System Design was HARD until I Learned these 30 Concepts”라며 입문자용 블로그 글을 안내합니다. Core Concepts 9개(확장성·가용성·신뢰성·SPOF·CAP 정리 등)부터 시작해 9개 카테고리 68개로 기본기를 훑고, 문제는 Easy 10개부터 풀면 됩니다. 다만 글 대부분이 algomaster.io 블로그로 나가고, 문제 45개 중 37개가 영상이라 **영어 듣기·읽기**가 전제됩니다. 입문자라면 32편 system-design-101(도식) → 34편 karan 코스 → 이 저장소 순서가 더 편합니다.

### Q. 시간이 없을 때 가장 먼저 볼 곳은 어디인가요?

README 맨 위의 “System Design was HARD until I Learned these 30 Concepts” 글로 큰 그림을 잡고 → Core Concepts 9개 링크 → 면접 문제 Medium 23개 제목을 훑으며 → 36편 Tradeoffs 12개(강한 일관성 vs 결과적 일관성, REST vs RPC 등)만 읽어도 단기 면접에 효과가 큽니다. 코드가 궁금하면 `implementations/java/rate_limiting/TokenBucket.java`(36줄)부터 보세요.

### Q. 기여하려면?

PR 누적 33개 중 병합 3개(9.1%)·열린 19개, 이슈 누적 36개 중 열린 9개입니다. 2026년에 올라온 링크 수정 PR #57도 열린 상태이고, 제안 이슈 #52·#53·#76도 열려 있습니다. 반영 주기가 느리므로, 기여보다는 **fork해서 내 목록으로 관리**하는 편이 현실적입니다. 기여한다면 `README.md`의 같은 형식(`- [제목](URL)`)을 따르고, 2024년 이후 커밋이 가볍다는 점을 감안해 링크 검증을 함께 첨부하는 것이 좋습니다.

### Q. 최신 내용인가요?

최신 커밋은 **2026-12-05 22:08 KST**(`a2b0517`, “Update README with Master System Design link”)입니다. 2026년 커밋은 9개(1월 3 · 2월 4 · 11월 1 · 12월 1)이고, 커밋의 68.6%(107개)는 2024년에 몰려 있습니다. 릴리스·태그는 없습니다. 링크가 오래됐을 수 있으니 외부 글·영상의 최신성은 직접 확인하세요.

### Q. 아쉬운 점이나 한계는 무엇인가요?

- **코드가 3개 주제 833줄뿐**: consistent hashing·load balancing·rate limiting 외의 주제(샤딩, 캐시, 메시지 큐 등)에는 코드가 없습니다.
- **README에 구현 코드 안내가 없음**: `implementations/` 폴더의 존재를 README가 언급하지 않고, 테스트·CI도 없습니다.
- **링크의 절반(48%)이 작성자 플랫폼**: 무료 글은 읽히지만 강좌·영상 등은 Premium(월 $39·연 $69·평생 $159) 경계입니다.
- **유튜브 의존(45문제 중 37개)**: 영상이 사라지면 링크가 깨집니다(병합 PR 2건 모두 '사라진 영상 제거').
- **알려진 링크 오류**: “Design Autocomplete for Search Engines”가 design-instagram으로 연결(이슈 #56, 2026-06-21 열림 · PR #57 대기).
- **GPL-3.0**: 문서 저장소에 과한 강한 카피레프트라 요약·번역 재배포에 부담이 있습니다.
- **구현 이슈 #20**: `SlidingWindowLog`가 글 설명과 다르고 `LeakyBucket`과 구조가 비슷하다는 지적이 2024년부터 열려 있습니다.

## 원문 및 관련 링크

- GitHub 저장소: [ashishps1/awesome-system-design-resources](https://github.com/ashishps1/awesome-system-design-resources) · [README.md](https://github.com/ashishps1/awesome-system-design-resources/blob/main/README.md) · [LICENSE](https://github.com/ashishps1/awesome-system-design-resources/blob/main/LICENSE) · [implementations (Java)](https://github.com/ashishps1/awesome-system-design-resources/tree/main/implementations/java) · [implementations (Python)](https://github.com/ashishps1/awesome-system-design-resources/tree/main/implementations/python) · [diagrams](https://github.com/ashishps1/awesome-system-design-resources/tree/main/diagrams) · [diagrams/interview-template.png](https://github.com/ashishps1/awesome-system-design-resources/blob/main/diagrams/interview-template.png)
- 작성자·플랫폼: [Ashish Pratap Singh (@ashishps1)](https://github.com/ashishps1) · [AlgoMaster.io](https://algomaster.io/) · [System Design 강좌](https://algomaster.io/learn/system-design) · [System Design Interviews 강좌](https://algomaster.io/learn/system-design-interviews/introduction) · [AlgoMaster Premium](https://algomaster.io/premium) · [AlgoMaster 블로그](https://blog.algomaster.io/) · [System Design was HARD until I Learned these 30 Concepts](https://blog.algomaster.io/p/30-system-design-concepts) · [X @ashishps_1](https://x.com/ashishps_1)
- README의 답변 프레임·대표 예시: [How to Answer a System Design Interview Problem](https://algomaster.io/learn/system-design-interviews/answering-framework) · [Scalability](https://algomaster.io/learn/system-design/scalability) · [Design Distributed Job Scheduler](https://blog.algomaster.io/p/design-a-distributed-job-scheduler) · [Rate limiting — algorithms explained with code](https://blog.algomaster.io/p/rate-limiting-algorithms-explained-with-code) · [Load Balancing — algorithms explained with code](https://blog.algomaster.io/p/load-balancing-algorithms-explained-with-code)
- 이슈·PR: [이슈 #56 (Autocomplete 링크 오류)](https://github.com/ashishps1/awesome-system-design-resources/issues/56) · [PR #57 (Autocomplete 링크 수정)](https://github.com/ashishps1/awesome-system-design-resources/pull/57) · [이슈 #20 (SlidingWindowLog 구현)](https://github.com/ashishps1/awesome-system-design-resources/issues/20) · [이슈 #53 (Observability 섹션 제안)](https://github.com/ashishps1/awesome-system-design-resources/issues/53) · [이슈 #52 (개념 글 추가 제안)](https://github.com/ashishps1/awesome-system-design-resources/issues/52) · [이슈 #76 (SSL/TLS 디코더 자료 제안)](https://github.com/ashishps1/awesome-system-design-resources/issues/76) · [PR #77 (2026-12-29)](https://github.com/ashishps1/awesome-system-design-resources/pull/77)
- 이 블로그의 시스템 설계·면접 시리즈: [32편 ByteByteGoHq/system-design-101](/bytebytego-system-design-101-visual-guides/) · [33편 donnemartin/system-design-primer](/system-design-primer-interview-guide/) · [34편 karanpratapsingh/system-design](/karanpratapsingh-system-design-course/) · [35편 yangshun/tech-interview-handbook](/tech-interview-handbook-guide/)
