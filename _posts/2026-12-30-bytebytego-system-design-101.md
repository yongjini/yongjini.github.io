---
layout: post
title: "[오픈소스 추천] ByteByteGoHq/system-design-101 — 도식 400장·15개 카테고리로 복잡한 시스템을 설명하는 면접·입문용 시각 가이드 (★ 91,990 · CC BY-NC-ND 4.0)"
description: "도식 400장으로 복잡한 시스템을 설명하는 ByteByteGo의 시각 가이드 저장소. 15개 카테고리 구성, 무료로 읽는 곳, CC BY-NC-ND 4.0 라이선스 주의점과 활용법을 정리합니다."
date: 2026-12-30 06:22:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "ByteByteGo", "시스템설계", "SystemDesign", "면접준비", "다이어그램"]
image:
  path: /images/system-design-101-og.png
  alt: "ByteByteGoHq/system-design-101 저장소 배너 — Byte-sized System Design Concepts 제목 아래 시스템 설계 다이어그램 카드들이 가로로 늘어선 이미지, 오른쪽 아래 ByteByteGo 로고"
permalink: /bytebytego-system-design-101-visual-guides/
---

시스템 설계 면접을 준비하다 보면 가장 먼저 부딪히는 벽은 “무엇부터 봐야 하는지”입니다. 로드 밸런서, 캐시, 메시지 큐, 일관성, 샤딩…… 용어는 쏟아지는데 어디서부터 어떤 순서로 쌓아야 할지 감이 오지 않습니다. 그럴 때 목차만큼 유용한 것이 없습니다. [ByteByteGoHq/system-design-101](https://github.com/ByteByteGoHq/system-design-101)은 그 목차를 **도식 400장**으로 만들어 둔 저장소입니다.

저장소의 한 줄 소개는 **“Explain complex systems using visuals and simple terms. Help you prepare for system design interviews.”** — 복잡한 시스템을 그림과 쉬운 말로 설명해 시스템 설계 면접을 준비하도록 돕는다는 뜻입니다. README 첫머리에는 조금 더 길게, **“Whether you're preparing for a System Design Interview or you simply want to understand how systems work beneath the surface, we hope this repository will help you achieve that.”**라고 적혀 있습니다.

저장소는 **2023년 9월 19일**에 만들어졌고, 이 글을 쓰는 **2026년 12월 30일 06:26 KST** 기준 별 **91,990**개 · 포크 **10,240**개 · 구독자 **1,079**명입니다. GitHub가 감지하는 주 언어는 없습니다(마크다운 문서 저장소).

다만 지금의 저장소는 2023년에 처음 유행했을 때와 모습이 다릅니다. 2025년 4월 개편 이후 README는 **400개 가이드의 목차**이고, 각 가이드의 본문과 다이어그램은 `data/guides/`(마크다운 400개)와 `assets.bytebytego.com` CDN, 그리고 웹 열람 페이지(`bytebytego.com/guides`)로 나뉘어 있습니다. 이 글에서는 달라진 구조와 무료·유료 경계, **CC BY-NC-ND 4.0**이라는 라이선스의 의미를 먼저 정리하고 활용법까지 이어 가겠습니다.

> **이미지 안내**: 맨 위 대표 이미지는 저장소의 공식 배너(`.github/banner.jpg`, 1920×1080)를 Chirpy 대표 박스 비율(40:21)에 맞춰 1920×1008로 잘라 만든 것입니다. 제목 **“Byte-sized System Design Concepts”**와 오른쪽 아래 ByteByteGo 로고가 온전히 보이도록 위 50px·아래 22px을 잘랐습니다. 배너는 ByteByteGo의 저작물이며 라이선스는 CC BY-NC-ND 4.0입니다(출처: ByteByteGoHq/system-design-101). 가이드에 딸린 다이어그램 490장은 라이선스 조건을 고려해 이 글에 싣지 않고 원문 링크로만 안내합니다.

## 3줄 핵심 요약

- **시스템 설계 주제 400개를 도식 한 장 + 짧은 해설로 정리한 시각 가이드 인덱스**: 15개 카테고리, README 목차 404줄(고유 가이드 400편 — 4편은 두 카테고리에 중복), 다이어그램 이미지 802회 참조(고유 490장), 본문 약 76,307단어(가이드당 중앙값 184단어). ★ **91,990** · 포크 **10,240** · 기여자 **16명** · 커밋 **26개** · 릴리스·태그 **0개** · Markdown(언어 감지 없음).
- **저장소는 목차와 원문, 그림은 별도**: `data/guides/`의 마크다운 400개(제목·설명·이미지 URL·카테고리·태그 front matter)를 `scripts/readme.ts`가 읽어 README 목차를 자동 생성합니다. 실제 열람은 **bytebytego.com/guides**에서 로그인 없이 무료로 가능하고, 2023년 10월 README에 도식을 직접 넣던 형태(이미지 71개·약 59.5 MB)에서 2025년 4월 카탈로그 구조로 바뀌었습니다.
- **라이선스는 CC BY-NC-ND 4.0 — ‘오픈소스’라도 자유 이용이 아니다**: GitHub API에는 라이선스가 `NOASSERTION`(Other)으로 표시되지만 `LICENSE.md` 원문은 CC BY-NC-ND 4.0(출처 표시·비영리·변형 금지)입니다. 개인 학습은 자유이지만 다이어그램·본문을 블로그·광고 수익화 페이지·유료 자료에 복사하거나 번역·개작해 배포하면 안 됩니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [ByteByteGoHq/system-design-101](https://github.com/ByteByteGoHq/system-design-101) · 기본 브랜치 `main` · **2023-09-19 05:52 KST** 생성 · 저장소 크기 **46,794 KB** · 작업 트리 **424개 파일·약 1.74 MB** · GitHub 주제 10개(`aws`, `cloud-computing`, `coding-interviews`, `computer-science`, `interview-questions`, `software-architecture`, `software-development`, `software-engineering`, `system-design`, `system-design-interview`) · Discussions 없음 · 홈페이지 [https://bytebytego.com/guides](https://bytebytego.com/guides) |
| 별 · 포크 · 이슈 | ★ **91,990** · 포크 **10,240** · 구독자 **1,079** · `open_issues_count` **71** = **열린 이슈 47 + 열린 PR 24** · 이슈 누적 67개(열린 47 + 닫힌 20) · PR 누적 58개(열린 24 + 닫힌 34) · 기여자 REST API **16명**(`slam` 8커밋, `ByteByteGoHq`·`LombardiDaniel`·`nilbuild` 각 2커밋, 나머지 12명 1커밋) — 2026-12-30 06:26 KST GitHub API 조회 |
| 커밋 · 릴리스 | 누적 커밋 **26개** · 브랜치 **1개**(`main`) · 릴리스 **0개** · 태그 **0개** · 시작 커밋 `57625a2`(2023-10-16 10:49 KST, “first commit”) · 최신 커밋 `8b7c285`(2026-12-27 08:50 KST, “Fix wrong image URLs in three guides (#143)”) · 최근 푸시 2026-12-27 08:50 KST · 2025-04-05 ~ 2026-12-27 사이 내용 커밋 없음 |
| 언어 · 라이선스 | GitHub 언어 감지 **없음**(마크다운 400개 + TypeScript 스크립트 1개) · **CC BY-NC-ND 4.0**(`LICENSE.md`, README 하단) → GitHub API `license: Other` / SPDX **`NOASSERTION`** · `package.json`에는 `"license": "cc-by-nc-sd-4.0"`(오타) |
| 내용 규모 | 카테고리 **15개** · 가이드 **400편**(README 목차 404줄) · 다이어그램 이미지 **802회 참조 · 고유 490장**(`assets.bytebytego.com/diagrams/…`) · 본문 **약 76,307단어**(가이드당 중앙값 184단어 · 최소 8단어 · 최대 486단어) · front matter `createdAt` 2024-01-25 ~ 2024-03-16 |
| 읽는 곳 | [bytebytego.com/guides](https://bytebytego.com/guides) — 400편 무료·로그인 불필요, 페이지마다 Share·Download·Subscribe·Edit on GitHub 버튼과 Related Guides · GitHub [README 목차](https://github.com/ByteByteGoHq/system-design-101#table-of-contents) |
| 만든 곳 | **ByteByteGo**(설립자 [Alex Xu](https://bytebytego.com/our-team) — 『System Design Interview – An Insider’s Guide』 저자, 전 Twitter·Apple·Zynga / Sahn Lam — Discord·Zynga·NetApp) · CONTRIBUTING.md: AI 생성 콘텐츠 금지, 다이어그램 오류는 이미지 직접 수정 대신 이슈로, 번역 계획 없음 |

> **숫자 이야기**: 사이트는 “View 400 Guides”라고 안내하고, README 목차에는 404줄이 있습니다. 차이 4줄은 한 가이드가 두 카테고리에 들어간 경우입니다 — `explaining-9-types-of-api-testing`(API and Web Development + Software Development), `netflix-tech-stack-cicd-pipeline`(Real World Case Studies + DevOps and CI/CD), `payment-system`(Payment and Fintech + How it Works?), `linux-boot-process-explained`(Software Architecture + Software Development). 아래 카테고리별 개수도 이 중복을 포함한 README 목차 기준입니다.
>
> **커밋 26개와 별 9만 개**: 이 저장소는 2023년 10~12월에 커밋 23개가 몰렸고, 2025년 4월 개편 커밋 2개, 2026년 12월 이미지 수정 1개가 전부입니다. 기여자 16명 중 12명이 1커밋입니다. 별 수와 별개로 갱신은 뜸한 저장소라는 점을 감안하고 읽어야 합니다.
>
> **front matter의 날짜**: 가이드 400편의 `createdAt`은 2024-01-25 ~ 2024-03-16으로 몰려 있습니다. 가이드가 처음 쓰인 날이 아니라 2024년 초에 저장소로 가져온 날짜로 보입니다(추정).

## 프로젝트 소개: 도식으로 말하는 시스템 설계 101

### 만든 곳 — ByteByteGo

ByteByteGo는 Alex Xu가 세운 시스템 설계 면접 준비 브랜드입니다. [팀 페이지](https://bytebytego.com/our-team)에 따르면 Alex Xu는 ByteByteGo의 CEO·설립자이자 아마존 베스트셀러 『System Design Interview – An Insider’s Guide』(6개 언어 번역) 저자이고 Twitter·Apple·Zynga에서 일했습니다. Sahn Lam은 Discord·Zynga·NetApp 같은 고성장 기업에서 확장형 시스템을 만들어 온 소프트웨어 엔지니어입니다. 이 저장소의 커밋 상위 기여자도 `slam`(Sahn Lam)과 `ByteByteGoHq`입니다.

ByteByteGo의 무료 콘텐츠는 이 저장소 말고도 뉴스레터([blog.bytebytego.com](https://blog.bytebytego.com/), Substack), [유튜브 채널](https://www.youtube.com/channel/UCZgt6AzoyjslHTC9dz0UoTw), [비주얼 가이드](https://bytebytego.com/guides)가 있고, 유료로는 코스와 책 시리즈가 있습니다. README 맨 위에도 유튜브·뉴스레터 링크와 Trendshift 배지가 걸려 있습니다.

### 세 번의 변신: 도식 README → 가이드 카탈로그

이 저장소의 이력을 알면 “왜 README에 그림이 없지?”라는 의문이 풀립니다.

- **2023-10-16 첫 커밋** (`57625a2`, “first commit”): README 하나에 시스템 설계 도식을 순서대로 실은 문서였습니다. 저장소의 `images/` 폴더에 도식 이미지 **71개·약 59.5 MB**가 들어 있었고, README는 1,739줄이었습니다. “그림으로 설명하는 system-design-101”로 알려진 모습이 이때입니다.
- **2025-04-01 개편** (`ee4b730`, #106 “Adds ByteByteGo guides and links”, Kamran Ahmed): README가 1,739줄에서 450여 줄로 줄고, `images/` 폴더가 사라졌습니다. 대신 `data/guides/`에 가이드 마크다운 400개, `data/categories/`에 카테고리 15개, `scripts/readme.ts`가 추가됐습니다. README 목차는 이제 사람이 손으로 쓰지 않고 front matter에서 자동 생성됩니다. 다이어그램은 `assets.bytebytego.com` CDN으로 옮겨졌습니다.
- **2025-04-05** (`b28380a`, #107): 첫 기여자에게 인사하는 GitHub Actions `welcome.yml`과 CONTRIBUTING 보강.
- **2026-12-27** (`8b7c285`, #143 “Fix wrong image URLs in three guides”, Sahn Lam): 가이드 3편의 이미지 URL 오류 수정 — NAT 가이드가 HTTP 헤더 도식을 쓰던 것, Load Balancer Realistic Use Cases 가이드가 HTTP 상태 코드 도식을 쓰던 것, Session 기반 인증 vs JWT 가이드 본문 이미지 URL의 밑줄(`_`) 오타로 404가 나던 것을 고쳤습니다. PR 본문에는 공동 작성자(Co-authored-by)로 `Amp`가 적혀 있습니다. 이 커밋이 2025년 4월 이후 약 20개월 만의 내용 변경입니다.

즉 지금 저장소는 **가이드의 메타데이터와 원문 텍스트를 모아 둔 인덱스**이고, 그림을 보며 읽는 화면은 `bytebytego.com/guides`입니다. 가이드 페이지의 “Edit on GitHub” 링크가 `data/guides/<슬러그>.md`로 연결됩니다.

### 구조 — 마크다운 1개가 가이드 1편

가이드 파일 하나는 YAML front matter + 본문으로 이뤄집니다. 실제 파일(`how-does-chatgpt-work.md`)은 이렇게 생겼습니다.

```yaml
---
title: "How does ChatGPT work?"
description: "This article explains how ChatGPT works in detail."
image: "https://assets.bytebytego.com/diagrams/0135-chat-gpt.jpeg"
createdAt: "2024-03-15"
draft: false
categories:
  - ai-machine-learning
tags:
  - ChatGPT
  - Machine Learning
---
```

본문 첫 줄은 다이어그램 이미지(`![](https://assets.bytebytego.com/diagrams/0135-chat-gpt.jpeg)`)이고, 그 아래에 설명이 짧게 이어집니다. 글자 수가 적은 가이드도 있습니다. `twitter-architecture-2022-vs-2012.md`는 본문이 “What’s changed over the past 10 years?!” 한 줄(8단어), `types-of-vpns.md`는 13단어이고 사실상 도식 한 장이 본문입니다. 반대로 가장 긴 `money-movement.md`는 486단어입니다. 400편 본문을 모두 합치면 약 76,307단어입니다.

README 목차는 `scripts/readme.ts`가 만듭니다. 하는 일은 단순합니다.

1. `data/categories/*.md` 15개의 front matter에서 `title`·`sort`를 읽어 카테고리 골격을 만듭니다.
2. `data/guides/*.md` 400개의 `createdAt`·`categories`를 읽어 해당 카테고리 아래에 날짜순으로 배치합니다.
3. `README.md`의 `<!-- TOC -->`와 `<!-- /TOC -->` 사이를 새 목차로 갈아 끼웁니다. 실행 명령은 `npm run update-readme`(`tsx scripts/readme.ts`)입니다.

목차를 손으로 고치지 않고 데이터에서 생성하는 구조라, 가이드를 추가하면 README도 자동으로 맞춰집니다.

## 무엇이 들어 있나 — 15개 카테고리·400개 가이드

README 목차와 사이트 분류는 같습니다. 아래는 README 목차 기준 카테고리별 가이드 수와 대표 주제입니다.

| 카테고리 | 가이드 | 대표 주제 |
| :--- | ---: | :--- |
| API and Web Development | 50 | Short/long polling·SSE·WebSocket, gRPC, HTTP 헤더, 브라우저 렌더링, API 게이트웨이, REST vs GraphQL |
| Real World Case Studies | 32 | Figma Postgres 100배 확장, Pinterest 클론 시간 99% 단축, Netflix·Uber·Airbnb·Twitter 아키텍처, Stack Overflow 설계 |
| AI and Machine Learning | 8 | How does ChatGPT work?, What is an AI Agent?, DeepSeek 1-Pager, The Open Source AI Stack, Data Pipelines Overview |
| Database and Storage | 47 | Read Replica 패턴, 낙관적·비관적 잠금, Kafka 101, 격리 수준, S3 대용량 업로드, Avro 데이터 마이그레이션 |
| Technical Interviews | 5 | How to Ace System Design Interviews, 추천 면접 자료, SQL Joins, “google.com”을 입력하면 벌어지는 일 |
| Caching & Performance | 29 | Redis 101, CDN, 캐싱 전략, 레이턴시 줄이기 5가지, ELK 스택, Redis 빅키와 영속성 |
| Payment and Fintech | 20 | 결제 시스템, SWIFT, QR 결제 4가지 방식, 정산(Reconciliation), 핫스팟 계좌, 스탑로스 주문 |
| Software Architecture | 24 | 마이크로서비스 베스트 프랙티스, 오케스트레이션 vs 코레오그래피, UML 클래스 다이어그램, 디자인 패턴 |
| DevTools & Productivity | 20 | Git 명령 치트시트, Git vs GitHub, Git Merge vs Rebase, Diagram as Code, CPU 100% 원인 9가지 |
| Software Development | 28 | 가비지 컬렉션, 풀스택 로드맵, 멀티스레딩 패턴, Java 컬렉션, 브라우저에서 C·C++·Rust 실행 |
| Cloud & Distributed Systems | 49 | AWS Lambda 내부, 확장성 전략 8가지, System Design Cheat Sheet, 멱등성, 시스템 설계 트레이드오프 5가지 |
| How it Works? | 18 | AirTags, 이메일 전달 경로, Gmail 설계, 지도에서 번호판 흐리게 처리, 채팅 앱 설계, 국제화(i18n) 시스템 |
| DevOps and CI/CD | 27 | Kubernetes 디자인 패턴 10가지, CI/CD 파이프라인, K8s 서비스 타입 4가지, Cloud Native 안티패턴 |
| Security | 35 | 비밀번호 저장, 인증 vs 인가, 권한 시스템 설계, 패스키, OAuth 2.0, JWT, VPN 종류, SSH 동작 |
| Computer Fundamentals | 12 | Paging vs Segmentation, IPv4 vs IPv6, DNS 조회, TCP vs UDP, 교착 상태, OSI 모델, SQL 쿼리 시각화 |
| **합계** | **404줄**(고유 400편) | 한 가이드가 두 카테고리에 들어간 4편 포함 |

분포는 고르지 않습니다. API and Web Development(50) · Cloud & Distributed Systems(49) · Database and Storage(47) · Security(35) · Real World Case Studies(32)가 두껍고, AI and Machine Learning(8) · Technical Interviews(5)은 얇습니다. 면접에 직결되는 주제도 Technical Interviews 카테고리에만 모여 있지 않고 곳곳에 흩어져 있습니다. 예를 들어 `a-cheat-sheet-for-system-designs`(Cloud & Distributed Systems), `8-common-system-design-problems-and-solutions`, `10-system-design-tradeoffs-you-cannot-ignore`, `algorithms-you-should-know-before-taking-system-design-interviews` 같은 가이드가 각각 다른 카테고리에 있습니다.

가이드 front matter의 `tags`도 잘 붙어 있습니다. 가장 흔한 태그는 `System Design` 24편, `Architecture` 20편, `Networking` 18편, `Microservices` 15편, `Security` 14편, `Databases` 13편, `DevOps` 13편, `Cloud Computing` 12편, `Scalability`·`API` 각 11편, `Authentication` 10편 순입니다. 관련 주제로 이어 읽는 실마리로 쓰기 좋습니다.

## 어떻게 활용하면 좋을까?

### 1. 면접 전 ‘범위 점검표’로 쓰기

400개 가이드 제목이 곧 체크리스트입니다. “What Happens When You Type a URL Into Your Browser?”, “Design a Chat Application”, “Design a System for Internationalization”처럼 제목만 보고 “설명할 수 있는가?”를 스스로 물어보고, 막히는 항목만 클릭해 도식을 봅니다. 면접 직전에는 Technical Interviews 5편과 Real World Case Studies 32편(실제 기업 아키텍처)을 훑는 것만으로도 답변에 쓸 사례가 생깁니다.

### 2. 도식 1장 → 설명 → 다른 자료로 딥다이브

이 가이드들의 강점은 **한 주제를 도식 한 장에 압축**한 것입니다. 400편 본문 중간값이 184단어라 5분 안에 한 편을 읽을 수 있습니다. 반대로 말하면 깊이 있는 이론·증명·수치·코드는 거의 없으므로, 이 저장소는 **입문·복습용 지도**로 쓰고 깊이 들어가는 자료(교재·엔지니어링 블로그·공식 문서)와 병행하는 것이 맞습니다. “처음 보는 주제는 도식으로 감을 잡고, 면접 답변은 다른 자료로 다져 놓는” 식입니다.

### 3. 실무 설계 리뷰와 케이스 스터디 소스로

Real World Case Studies 32편은 설계 리뷰·기술 세미나 소재로 그대로 쓸 수 있습니다. Figma의 Postgres 확장, Pinterest의 클론 시간 단축, Netflix·Uber·Airbnb의 아키텍처 진화, McDonald’s의 이벤트 기반 아키텍처, Slack 메시지의 여정, Discord의 메시지 저장, Shopify의 결제 시스템 원칙처럼 실제 회사 사례가 도식으로 정리돼 있습니다. 다만 게시 시점이 오래된 내용이 많으니 발표 전 최신 사례를 대조하세요.

### 4. 내 컴퓨터에서 검색 가능한 지식 베이스로

저장소를 클론하면 400개 가이드를 로컬에서 검색할 수 있습니다. 실제로 실행해 확인한 명령은 이렇습니다.

```bash
git clone --depth 1 https://github.com/ByteByteGoHq/system-design-101.git
cd system-design-101

# 본문에서 키워드 찾기 (예: "rate limit" — 14개 가이드에서 매칭)
grep -ril "rate limit" data/guides/

# 전체 제목 목록 훑기
grep -h "^title:" data/guides/*.md | sed 's/^title: //' | sort | head -40

# 전체 텍스트 분량 (front matter 포함)
wc -w data/guides/*.md | tail -1
```

`grep -ril "rate limit" data/guides/`는 2026-12-30 클론 기준 14개 파일(`what-does-api-gateway-do.md`, `the-ultimate-redis-101.md`, `design-stock-exchange.md` 등)을 찾아냈습니다. `wc -w`는 front matter를 포함해 89,893단어로 나오고, front matter를 빼고 본문만 세면 약 76,307단어입니다.

### 5. 사내 위키·학습 노트의 ‘원천 → 목차’ 패턴 참고

이 저장소의 구조 자체가 좋은 본보기입니다. `data/guides/*.md`의 front matter가 원천 데이터이고, README 목차는 스크립트가 만들어 내는 파생물입니다. 사내 문서·스터디 노트·위키도 “주제별 메타데이터를 가진 문서 조각 → 목차 자동 생성”으로 구성하면 목록이 낡지 않습니다. `scripts/readme.ts`는 40여 줄짜리 TypeScript 하나로 이 일을 합니다.

### 6. 이 블로그의 오픈소스 추천 시리즈와 함께

이 글은 [오픈소스 추천](/category/github-picks/) 카테고리에서 **시스템 설계·면접 주제 시리즈의 첫 글**입니다. 이 저장소는 그중 **도식·시각화 중심의 입문과 복습용 카탈로그**에 해당합니다. 이론을 깊게 파는 저장소, 코드로 직접 구현해 보는 저장소, 면접 질문·해설 위주 저장소는 이 카테고리에서 차례로 소개할 예정입니다. 하나만 골라 읽기보다, 도식 지도(이 글) → 깊이 있는 자료 → 실습 순으로 겹쳐 쓰는 편이 효과적입니다.

## 라이선스 · 이용 시 꼭 챙길 주의사항

### 1. CC BY-NC-ND 4.0 — 출처 표시 · 비영리 · 변형 금지

저장소의 `LICENSE.md`와 README 하단에는 **CC BY-NC-ND 4.0**(Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International)이라고 명시돼 있습니다. 조항을 풀어 쓰면 이렇습니다(법률 자문이 아니므로, 이용 전 원문 확인이 필요합니다).

| 요소 | 뜻 | 이 저장소에 적용하면 |
| :--- | :--- | :--- |
| **BY** (Attribution) | 저작자 표시, 라이선스 링크, 변경 여부 표시 | “ByteByteGo / system-design-101, CC BY-NC-ND 4.0”을 출처로 밝혀야 함 |
| **NC** (NonCommercial) | 비영리 목적만 허용 | 유료 강의·광고 수익을 붙인 페이지·상업적 교육 자료에 쓰면 라이선스 밖 |
| **ND** (NoDerivatives) | 변형물을 공유·배포할 수 없음 | 번역, 요약 재편집, 도식을 고쳐 다시 올리는 것 등은 변형물 배포에 해당 |

정리하면 **개인 학습, 비영리 스터디에서 원문 링크로 읽는 것은 자유롭지만, 다이어그램·본문을 복사해 다른 곳에 올리거나 번역·개작해 배포하는 것은 허용되지 않습니다.** 상업적 사용이 필요하면 원 권리자(ByteByteGo, hi@bytebytego.com)에게 별도 허락을 받아야 합니다.

### 2. 다이어그램·본문 재배포는 라이선스 밖 — 블로그·광고 페이지·유료 자료 주의

- 이 블로그처럼 **광고(애드센스)를 붙일 수 있는 페이지**는 상업적 이용으로 해석될 여지가 있습니다. 다이어그램 490장과 가이드 본문을 복사해 싣지 않고, 짧은 인용·설명과 원문 링크만 걸었습니다.
- **유료 강의·사내 상업 교육·뉴스레터·유튜브 영상**에 도식을 그대로 넣는 것도 피해야 합니다. 꼭 필요하면 ByteByteGo에 문의하세요.
- 대표 이미지는 저장소 공식 배너(`.github/banner.jpg`)를 40:21 비율로 잘라 쓴 것으로, 이미지 안내에 출처와 라이선스를 밝혔습니다.
- 다이어그램 이미지에는 `ByteByteGo.com` 로고가 박혀 있어 원본 출처가 분명하지만, 로고가 있다고 자유 이용이 되는 것은 아닙니다.

### 3. GitHub에 NOASSERTION으로 보이는 이유와 package.json 오타

GitHub API의 `license` 필드는 `Other` / SPDX **`NOASSERTION`**으로 나옵니다. GitHub의 라이선스 자동 판별이 Creative Commons의 NC·ND 변형을 표준 SPDX 식별자로 인식하지 못해 “기타”로 분류하기 때문입니다. 라이선스가 없다는 뜻이 아닙니다. 실제 조건은 `LICENSE.md`의 CC BY-NC-ND 4.0입니다.

또 하나, `package.json`에는 `"license": "cc-by-nc-sd-4.0"`이라고 적혀 있습니다. ND가 SD로 잘못 적힌 오타이고 유효한 SPDX 식별자도 아닙니다. 도구가 읽는 라이선스 메타데이터와 실제 라이선스가 어긋나 있으니, **판단은 항상 `LICENSE.md` 원문을 기준으로** 해야 합니다.

### 4. 기여·수정 규칙 — AI 생성 금지, 다이어그램은 이슈로

`CONTRIBUTING.md`가 정한 규칙은 이렇습니다.

- PR 하나당 주제 하나, 제목을 명확히. 여러 주제를 한 PR에 섞지 않는다.
- **다이어그램의 오타·오류는 이미지를 직접 고치지 말고 별도 이슈로** 연다. ByteByteGo가 원본 이미지를 고쳐 다시 배포한다.
- **AI 도구로 콘텐츠를 생성하지 않는다.**(“Please do not use AI tools to generate the content.”)
- 번역은 “We are not planning to translate the guides into other languages at this time.”라고 못 박아 두었습니다.

이 규칙은 이슈 트래커에도 드러납니다. 열린 이슈 47개·열린 PR 24개 중에는 잘못된 이미지(#140 Load Balancer 가이드, #139 10 Good Coding Principles 이미지 오타), 용어 오류(#137 Data Lake·Data Mart 정의 뒤바뀜, #125 GraphQL 이미지 설명 오타), 중복 이미지(#132 REST API 가이드) 같은 콘텐츠 QA 이슈가 섞여 있습니다. 번역 PR(#78 한국어, #57 스페인어, #62 중국어, #71 브라질 포르투갈어 등)은 2023~2024년에 올라온 뒤 계속 열린 상태이고, 가장 오래된 열린 PR(#29, 2023-10-22)은 도식 오타 수정 PR입니다. 읽기 전에 열린 이슈를 훑으면 알려진 오류를 피할 수 있습니다.

### 5. 콘텐츠 신선도 — 기준이 2024년인 내용이 많다

별·구독자 수와 달리 갱신은 뜸합니다. 2025년 4월 개편 이후 내용 변경은 2026년 12월 이미지 URL 수정 1건뿐이고, 가이드의 `createdAt`은 2024년 1~3월에 몰려 있습니다. AI·클라우드처럼 빨리 변하는 주제 — `chatgpt-timeline`, `deepseek-1-pager`, `30-useful-ai-apps-that-can-help-you-in-2025`, AWS·Azure·GCP 서비스 계열 가이드 — 는 최신 공식 문서와 대조하고 읽는 것이 안전합니다. 반면 CAP 정리, DNS, TCP·UDP, 인증·암호화 기초처럼 잘 변하지 않는 주제는 시간이 지나도 유효합니다.

### 6. 보안·프라이버시 관점

- 저장소에는 실행 코드가 없습니다. 마크다운 400개, 카테고리 마크다운 15개, TypeScript 스크립트 `scripts/readme.ts` 1개, devDependencies 3개(`gray-matter`, `tsx`, `@types/node`)가 전부입니다. 클론해도 스크립트를 직접 실행하지 않는 한 코드 실행은 없습니다.
- 저장소의 GitHub Actions는 새 기여자에게 인사하는 `welcome.yml`(`actions/first-interaction`) 하나뿐입니다.
- `bytebytego.com/guides` 페이지는 로그인 없이 읽히지만, 뉴스레터 구독 iframe(Substack), Google Tag Manager, 쿠키 동의 스크립트(CookieYes)가 실려 있습니다. 페이지 열람 시 해당 요청이 발생한다는 점을 알고 접속하세요.
- 다이어그램은 외부 CDN(`assets.bytebytego.com`)에서 불러오므로, 오프라인 보관이나 인용에는 원본 URL이 바뀌면 깨질 수 있습니다(실제로 #143에서 URL 오류 3건이 수정됐습니다).

### 7. 상표·사이트 약관

저장소 라이선스와 별개로 `bytebytego.com` 푸터에는 “Copyright ©2022-2026 ByteByteGo Inc. All rights reserved.”라고 적혀 있습니다. 웹사이트 화면, 뉴스레터 본문, 다이어그램 이미지는 ByteByteGo의 자산이고 사이트 이용약관(Terms of Service)이 따로 적용됩니다. 저장소 라이선스가 사이트 전체 이용 권한을 주는 것은 아니므로, 웹 화면을 캡처해 재배포하는 등의 용도는 별도로 확인해야 합니다.

### 8. 숫자 읽는 법

- README 목차 404줄과 고유 가이드 400편은 다릅니다(4편 중복). 카테고리 표와 사이트 숫자는 서로 맞지만, 인용할 때 “목차 404줄, 고유 400편”처럼 구분해 적는 편이 정확합니다.
- 별·포크·이슈 수는 조회 시점 스냅샷입니다. 이 글의 수치는 2026-12-30 06:26 KST 기준입니다.

## 오늘의 실무 포인트 (인사이트)

- **지식의 ‘원천’과 ‘목차’를 분리하라.** 이 저장소는 README 목차를 스크립트(`scripts/readme.ts`)로 생성합니다. 원천은 `data/guides/*.md`의 front matter(제목·설명·이미지·카테고리·태그)이고 README는 파생물입니다. 사내 위키·학습 노트도 같은 구조로 만들면 목록이 낡지 않고, 카테고리·태그별 재구성이 자동으로 됩니다.
- **‘도식 1장 + 200단어’는 복습에 강한 포맷이다.** 400개 주제가 한 목록으로 들어오고, 각 항목은 도식 → 설명 → 관련 가이드로 이어집니다. 처음 배울 때는 깊이 있는 교재와 병행하고, 면접 전 범위 점검·용어 복습에는 이 카탈로그를 쓰는 분업이 효과적입니다.
- **라이선스를 먼저 보는 습관을 들이자.** 별 9만 개가 넘는 인기 저장소라도 라이선스는 **CC BY-NC-ND 4.0**입니다. ‘오픈소스’라는 말이 곧 ‘자유 이용’이 아니고, “GitHub API에 NOASSERTION이니 라이선스가 없다”도 아닙니다. 사내 교육 자료·광고 붙은 블로그·유료 콘텐츠에 도식이나 본문을 싣기 전에 `LICENSE.md` 원문과 BY·NC·ND 세 조항을 확인하고, 인용은 짧게·출처 링크와 함께 하세요.
- **별·포크가 유지보수를 보장하지 않는다.** 기여자 16명, 누적 커밋 26개, 2025년 4월 이후 내용 변경은 사실상 1건입니다. 학습 자료로 쓸 때는 “언제 기준의 내용인지”(가이드 `createdAt` 2024년 1~3월)를 확인하고, 빠르게 변하는 분야는 공식 문서로 보완해야 합니다.
- **이슈 트래커는 콘텐츠 QA 목록으로도 읽힌다.** 잘못된 이미지·용어 오류가 이슈로 남아 있으니(예: Load Balancer 가이드 이미지, Data Lake·Data Mart 정의), 읽기 전에 열린 이슈를 훑으면 알려진 오류를 미리 피할 수 있습니다.
- **저장소를 ‘인덱스’로 쓰면 검색이 쉬워진다.** 400개 가이드가 전부 마크다운 텍스트로 들어 있어 `grep` 한 줄로 “rate limit” 같은 키워드가 나온 가이드 14편을 찾을 수 있습니다. 문서를 마크다운으로 두는 것 자체가 검색·인용·자동화의 바탕이 됩니다.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요? 어디가 유료인가요?

GitHub 저장소와 `bytebytego.com/guides`의 가이드 400편은 **로그인 없이 무료로** 읽을 수 있습니다. 뉴스레터([blog.bytebytego.com](https://blog.bytebytego.com/), Substack)는 무료 구독(매주 토요일 1회)과 유료 프리미엄(수요일 심화 글 추가, 주제 제안 등)으로 나뉩니다. 유료 코스([bytebytego.com](https://bytebytego.com/)의 “Explore All Courses”)와 『System Design Interview』 책 시리즈는 별도 판매입니다. 무료 가이드만으로도 400편을 다 읽을 수 있습니다.

### Q. 라이선스가 NOASSERTION으로 나오는데, 실제로는 무슨 라이선스인가요?

`LICENSE.md` 원문은 **CC BY-NC-ND 4.0**입니다. GitHub의 라이선스 자동 판별이 Creative Commons의 NC·ND 변형을 인식하지 못해 API에 `Other` / `NOASSERTION`으로 표시될 뿐입니다. `package.json`의 `"license": "cc-by-nc-sd-4.0"`은 ND를 SD로 잘못 적은 오타이니, `LICENSE.md`를 기준으로 판단하세요.

### Q. 다이어그램 이미지를 블로그·사내 자료에 써도 되나요?

CC BY-NC-ND 4.0은 **비영리 + 출처 표시 + 변형 금지**입니다. 개인 학습이나 비영리 스터디에서 원문 링크로 보는 것은 자유롭지만, 이미지·본문을 복사해 다른 곳에 올리거나 번역·수정하는 것은 변형·재배포에 해당합니다. 광고 수익을 붙인 페이지나 유료·상업 자료라면 상업적 이용 문제까지 겹치므로 쓰지 말고 **링크와 짧은 인용·비평**만 하세요. 상업적 사용이 필요하면 ByteByteGo(hi@bytebytego.com)에 문의하는 것이 먼저입니다.

### Q. 어디에서 읽는 것이 가장 좋나요?

[bytebytego.com/guides](https://bytebytego.com/guides)의 가이드 페이지가 다이어그램과 본문, Share·Download·Subscribe 버튼, Edit on GitHub 링크, Related Guides를 한 화면에 보여 줍니다. GitHub README 목차에서 주제를 고른 뒤 링크로 넘어가면 됩니다. 저장소의 `data/guides/*.md`는 본문 텍스트와 이미지 URL 원문을 그대로 담고 있어 검색·백업·일괄 처리에 좋습니다.

### Q. 한국어 번역이 있나요?

없습니다. `CONTRIBUTING.md`는 “We are not planning to translate the guides into other languages at this time.”라고 명시하고, 2024년 2월에 올라온 한국어 번역 PR(#78)도 계속 열린 상태입니다. 한국어로 보려면 브라우저 번역을 쓰거나 원문의 영어 라벨을 그대로 두고 용어만 정리하는 방식을 권합니다. 번역본을 공개 배포하는 것은 ND 조항과 충돌하므로 피해야 합니다.

### Q. 개발 실습 코드나 예제가 들어 있나요?

없습니다. 400편 모두 다이어그램 + 설명 글(본문 중앙값 184단어)입니다. 저장소의 유일한 코드는 README 목차를 만드는 TypeScript 스크립트 `scripts/readme.ts`입니다. 구현 실습은 다른 자료와 병행해야 합니다.

### Q. 기여하거나 오류를 고치려면?

`CONTRIBUTING.md` 규칙을 따릅니다. PR 하나당 주제 하나, 제목을 명확히, 다이어그램 오류는 이미지 직접 수정 대신 이슈로, AI 도구로 콘텐츠를 생성하지 않기, 번역 PR은 받지 않음. README 목차는 `scripts/readme.ts`가 생성하므로 손으로 고치지 말고 `data/guides/*.md`의 front matter를 고친 뒤 `npm run update-readme`로 다시 만들어야 합니다.

### Q. 이 저장소는 면접 준비에서 어떤 위치인가요?

**도식·시각화 중심의 입문·복습용 카탈로그**입니다. 400개 주제의 지도를 한눈에 보고 빠르게 훑는 데 강하지만, 깊이 있는 이론, 구현 실습, 모의 면접 질문까지 대신하지는 못합니다. 이 카테고리에서는 시스템 설계·면접 주제의 다른 저장소들도 차례로 소개할 예정이니, 이론·실습·질문 유형별 자료와 함께 쓰는 것을 권합니다.

### Q. 아쉬운 점이나 한계는 무엇인가요?

- **README에 그림이 없다**: 2025년 4월 개편 이후 GitHub만 보면 링크 목록만 보입니다. 그림은 bytebytego.com/guides에서 봐야 합니다.
- **카테고리 편중**: AI and Machine Learning 8편, Technical Interviews 5편에 비해 API and Web Development 50편, Cloud & Distributed Systems 49편으로 쏠려 있습니다.
- **갱신이 뜸하다**: 마지막 내용 변경이 2026년 12월의 이미지 URL 수정이고, 가이드 `createdAt`은 2024년 1~3월입니다. AI·클라우드 최신 동향은 오래됐을 수 있습니다.
- **이슈·PR 적체**: 열린 이슈 47개·열린 PR 24개, 오래된 번역 PR은 2년 넘게 열린 상태입니다.
- **영어 전용·NC-ND 라이선스**: 한국어 번역이 없고 상업 이용·번역·개작이 제한됩니다.

## 원문 및 관련 링크

- GitHub 저장소: [https://github.com/ByteByteGoHq/system-design-101](https://github.com/ByteByteGoHq/system-design-101) · [README.md](https://github.com/ByteByteGoHq/system-design-101/blob/main/README.md) · [LICENSE.md](https://github.com/ByteByteGoHq/system-design-101/blob/main/LICENSE.md) · [CONTRIBUTING.md](https://github.com/ByteByteGoHq/system-design-101/blob/main/CONTRIBUTING.md) · [package.json](https://github.com/ByteByteGoHq/system-design-101/blob/main/package.json) · [scripts/readme.ts](https://github.com/ByteByteGoHq/system-design-101/blob/main/scripts/readme.ts) · [welcome.yml](https://github.com/ByteByteGoHq/system-design-101/blob/main/.github/workflows/welcome.yml)
- 데이터: [data/guides](https://github.com/ByteByteGoHq/system-design-101/tree/main/data/guides) · [data/categories](https://github.com/ByteByteGoHq/system-design-101/tree/main/data/categories) · [sample guide — how-does-chatgpt-work.md](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/how-does-chatgpt-work.md)
- 웹 열람: [Visual Guides (400편)](https://bytebytego.com/guides) · [How does ChatGPT work?](https://bytebytego.com/guides/how-does-chatgpt-work) · [A cheat sheet for system designs](https://bytebytego.com/guides/a-cheat-sheet-for-system-designs) · [How to Ace System Design Interviews](https://bytebytego.com/guides/how-to-ace-system-design-interviews-like-a-boss) · [Our Team](https://bytebytego.com/our-team) · [ByteByteGo Newsletter](https://blog.bytebytego.com/) · [YouTube](https://www.youtube.com/channel/UCZgt6AzoyjslHTC9dz0UoTw)
- 라이선스: [CC BY-NC-ND 4.0 원문](https://creativecommons.org/licenses/by-nc-nd/4.0/) · [PR #143(이미지 URL 수정)](https://github.com/ByteByteGoHq/system-design-101/pull/143) · [PR #78(한국어 번역)](https://github.com/ByteByteGoHq/system-design-101/pull/78) · [이슈 #141(번역 문의)](https://github.com/ByteByteGoHq/system-design-101/issues/141)
- 관련 글: [오픈소스 추천 카테고리](/category/github-picks/)

> 기준: 저장소 메타데이터(별 91,990 · 포크 10,240 · 구독자 1,079 · `open_issues_count` 71 = 열린 이슈 47 + 열린 PR 24 · 이슈 누적 67(열린 47 + 닫힌 20) · PR 누적 58(열린 24 + 닫힌 34) · 기여자 REST API 16명 · 생성 2023-09-19 05:52 KST · 최근 푸시 2026-12-27 08:50 KST · 기본 브랜치 `main` · 누적 커밋 26개 · 최신 커밋 `8b7c285` 2026-12-27 08:50 KST · 브랜치 1개 · 릴리스 0개·태그 0개 · 저장소 크기 46,794 KB · 작업 트리 424개 파일·약 1.74 MB · GitHub 언어 감지 없음 · CC BY-NC-ND 4.0 · 주제 10개 · Discussions 없음 · 조회 2026-12-30 06:26 KST GitHub API 기준). 내용 규모는 같은 날 클론한 `main`(커밋 `8b7c285`)의 `README.md`·`data/guides`·`data/categories`를 직접 집계한 값입니다(카테고리 15 · README 목차 404줄·고유 가이드 400편 · 다이어그램 이미지 참조 802회·고유 490장 · 본문 76,307단어·front matter 포함 `wc -w` 89,893 · `createdAt` 2024-01-25 ~ 2024-03-16). 대표 이미지는 저장소 배너(`.github/banner.jpg`, 1920×1080)를 1920×1008로 잘라 만든 것이며, 출처는 ByteByteGoHq/system-design-101, 라이선스는 CC BY-NC-ND 4.0입니다.
