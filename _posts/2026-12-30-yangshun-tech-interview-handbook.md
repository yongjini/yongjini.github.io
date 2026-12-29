---
layout: post
title: "[오픈소스 추천] yangshun/tech-interview-handbook — 이력서·알고리즘(Blind 75)·행동 면접·오퍼 협상까지 46개 가이드로 다루는 개발자 면접 전 과정 핸드북 (★ 144,194 · MIT)"
description: "이력서부터 코딩 테스트·알고리즘 18토픽·행동 면접·연봉 협상까지 46개 가이드에 담은 개발자 면접 핸드북. Blind 75·Grind 75·워크북 135과제 실측 수와 MIT 라이선스, 제휴 링크 경계를 정리합니다."
date: 2026-12-30 07:21:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "면접준비", "코딩테스트", "알고리즘", "Blind75", "이력서"]
image:
  path: /images/tech-interview-handbook-2026-12-30.png
  alt: "yangshun/tech-interview-handbook 대표 이미지 — 이력서 문서와 연필, 코드가 띄워진 노트북, 배열·트리·그래프 노드 블록, 대화 말풍선, 악수와 계약서·동전이 놓인 다섯 단계 플랫폼이 파스텔 리본으로 이어진 개발자 면접 여정 개념 일러스트(텍스트 없음)"
permalink: /tech-interview-handbook-guide/
---

지난 세 편에서 시스템 설계 인터뷰를 준비하는 세 저장소 — 도식 400장의 [ByteByteGoHq/system-design-101](/bytebytego-system-design-101-visual-guides/), 교과서형 [donnemartin/system-design-primer](/system-design-primer-interview-guide/), 한 코스로 읽는 [karanpratapsingh/system-design](/karanpratapsingh-system-design-course/) — 을 차례로 소개했습니다. 세 저장소는 모두 '시스템 설계'라는 한 과목에 집중합니다. 그런데 실제 개발자 면접은 그 과목 하나로 끝나지 않습니다. 이력서가 먼저 걸러지고, 코딩 테스트와 알고리즘이 이어지고, 행동 면접과 연봉 협상이 그 뒤를 받칩니다. 그 전 과정을 한 저장소에 담은 것이 이번 글의 주인공 — [yangshun/tech-interview-handbook](https://github.com/yangshun/tech-interview-handbook)입니다.

저장소의 한 줄 소개는 **“Curated coding interview preparation materials for busy software engineers”** — 바쁜 소프트웨어 엔지니어를 위한 큐레이션된 코딩 인터뷰 준비 자료라는 뜻입니다. README는 이렇게 시작합니다. “Not everyone has the time to do a few hundred LeetCode questions. Here are free and curated technical interview preparation materials for busy engineers, brought to you by me, the author of Blind 75.” 그리고 이어지는 문장: “Over 1,000,000 people have benefitted from this handbook!”

저장소는 **2016년 7월 5일 14:00 KST**에 만들어졌고(현재 이력의 첫 커밋 `2182a70` “Squash commit”은 2017-09-20 16:27 KST), 이 글을 쓰는 **2026년 12월 30일 07:26 KST** 기준 별 **144,194**개 · 포크 **16,916**개 · 구독자 **2,226**명입니다. GitHub가 감지한 주 언어는 **TypeScript** — 저장소 절반 이상이 Docusaurus 3.10.2로 만든 웹사이트이기 때문입니다. 라이선스는 **MIT**입니다.

이 글에서는 저장소를 직접 클론해 센 숫자로 8개 챕터 46개 가이드가 무엇을 담고 있는지 정리하고, 지난 3편의 시스템 설계 3대장과 역할이 어떻게 다른지 비교한 뒤, MIT 라이선스와 제휴 링크의 경계, 실무 인사이트까지 이어 가겠습니다.

> **이미지 안내**: 맨 위 대표 이미지는 이 글을 위해 새로 만든 AI 개념 일러스트(1344×756, 텍스트·로고 없음)입니다. 저장소의 스크린샷·삽화는 싣지 않았고, 본문에 인용한 문장은 모두 짧은 인용과 출처 표시로만 사용했습니다.

## 3줄 핵심 요약

- **2017년 공개된 '면접 전 과정' 핸드북, Blind 75·Grind 75의 저자 Yangshun Tay의 저장소**: ★ **144,194** · 포크 **16,916** · 기여자 **177명**(익명 포함 188명) · 커밋 **1,354개** · TypeScript(Docusaurus 3.10.2 사이트) · **MIT** · 최신 커밋 `4c5bbfa`(2026-12-29 17:39 KST). 사이드바 기준 **8개 챕터 46개 가이드**(5,657줄·52,958단어)에 알고리즘 토픽 **18개**(46시간 추정), 행동 면접 질문 **116개**, 연습 문제 링크 **132개**, 블로그 13편이 들어 있습니다.
- **이력서 → 코딩 면접 → 알고리즘 → 행동 면접 → 오퍼 협상의 순서**: README가 밝히는 범위는 “from applying for a job to passing the interviews to offer negotiation”입니다. 알고리즘 문제집이 아니라 코딩 면접 7편, 행동 면접 6편, 연봉 협상 4편, 경력·면접관 시트까지 8개 챕터로 이어집니다. 2026-12-17 “일러스트 워크북” 개편으로 가이드 45개에 과제 **135개**(가이드당 3개)와 프롬프트·힌트·해설 45세트가 붙었고, Blind 75를 잇는 무료 도구 **Grind 75**(75문항)도 같은 사이트의 `/grind75/`에서 무료로 운영합니다.
- **라이선스는 MIT — 시스템 설계 3대장과 달리 번역·재배포가 열려 있다**: 32편 system-design-101과 34편 karanpratapsingh/system-design은 CC BY-NC-ND 4.0(비영리·변형 금지), 33편 system-design-primer는 CC BY 4.0이었습니다. 이 저장소는 저작권·허가 고지만 넣으면 복사·수정·재배포·판매까지 허용하는 **MIT**입니다. 다만 가이드 46편에 제휴 링크 **62개**(8개 도메인)와 인터뷰 준비 파트너(Loopstride) 박스가 24곳에 들어 있어, 무료 본문과 제휴 콘텐츠를 구분해서 읽어야 합니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [yangshun/tech-interview-handbook](https://github.com/yangshun/tech-interview-handbook) · 기본 브랜치 `main` · **2016-07-05 14:00 KST** 생성 · 첫 커밋 `2182a70`(2017-09-20 16:27 KST, “Squash commit”) · 저장소 크기 **49,429 KB** · 작업 트리 **737개 파일·약 26 MB**(Markdown 73개·TSX 186개·TS 107개·PNG 78개) · GitHub 주제 10개(`algorithm`, `algorithm-interview`, `algorithm-interview-questions`, `algorithms`, `behavioral-interviews`, `coding-interviews`, `interview-practice`, `interview-preparation`, `interview-questions`, `system-design`) · Discussions 있음 · 홈페이지 `https://www.techinterviewhandbook.org` |
| 별 · 포크 · 이슈 | ★ **144,194** · 포크 **16,916** · 구독자 **2,226** · `open_issues_count` **40** = **열린 이슈 40 + 열린 PR 0** · 이슈 누적 **135**(열린 40 + 닫힌 95) · PR 누적 **592**(병합 497 + 닫힘 95 + 열린 0) · 기여자 REST API **177명**(익명 포함 188명, `yangshun` 655커밋 · `keanecjy` 88 · `BryannYeap` 69 · `s7u4rt99` 56 · `jeffsieu` 46 · `ziqing26` 43) — 2026-12-30 07:26 KST GitHub API 조회 |
| 커밋 · 릴리스 | 누적 커밋 **1,354개** · 브랜치 **8개**(`main` + 작업 브랜치 7개) · 릴리스 **0개** · 태그 **1개**(`legacy`) · 최신 커밋 `4c5bbfa`(**2026-12-29 17:39 KST**, “[website] add our interview prep partner's boxes to the guides (#790)”) · `pushed_at` 2026-12-29 17:39 KST · 연도별 커밋: 2017년 129 · 2018년 31 · 2019년 79 · 2020년 37 · 2021년 140 · **2022년 819** · 2023년 42 · 2024년 23 · 2025년 19 · 2026년 35 |
| 언어 · 라이선스 | GitHub 언어 **TypeScript** 1,048,393 bytes(79.6%) + JavaScript 171,940(13.0%) + CSS 72,784(5.5%) + Python 20,569(1.6%) + HTML 3,847(0.3%) — Docusaurus 3.10.2 웹사이트와 Next.js portal 앱을 담은 Vite+ 모노레포(Node 25.8.1, pnpm 10.32.1) · **MIT**(`LICENSE` 21줄·1,077 bytes, “Copyright (c) 2017-Present Yangshun Tay”) · API `license: MIT` |
| 내용 규모 | 가이드 문서 **46편**(8개 챕터, 5,657줄·52,958단어) · `contents` 마크다운 50개 5,850줄·54,254단어 · 알고리즘 토픽 **18개**(46시간) · 행동 면접 질문 **116개** · 연습 문제 링크 **132개** · study plan 75문항(Week 5~12 · Grind 75 목록) · 워크북 과제 **135개** · 블로그 글 13편 · 외부 링크 551개(제휴 62개) |
| 읽는 곳 | 웹사이트 [techinterviewhandbook.org](https://www.techinterviewhandbook.org/)(무료·로그인 없음) · [Grind 75](https://www.techinterviewhandbook.org/grind75/) · [GitHub 저장소](https://github.com/yangshun/tech-interview-handbook) · 자매 사이트 [Front End Interview Handbook](https://www.frontendinterviewhandbook.com)(★ 43,997 · MIT) |
| 만든 곳 | **Yangshun Tay**([@yangshun](https://github.com/yangshun), 팔로워 13,608) — GitHub 소개 “Building @greatfrontend. Ex-@meta, @docusaurus, Flux” · 사이트 소개 “a former staff engineer at Meta… I created Blind 75 and Grind 75” · Blind 75는 2018-12-30 Blind에 올린 “New Year Gift” 글에서 이름이 붙었고, 저자가 best-practice-questions 가이드에서 직접 썼다고 밝힘 · GreatFrontEnd CEO |

> **숫자 이야기**: `open_issues_count` 40은 이슈 40개와 PR 0개의 합입니다(GitHub은 PR도 이슈로 셉니다). 오늘 조회 시점에는 **열린 PR이 하나도 없고** 열린 이슈만 40개입니다. 이슈 누적 135개(열린 40·닫힌 95), PR 누적 592개(병합 497·닫힘 95)입니다.
>
> **커밋 1,354개와 별 14만 개**: 커밋의 60.5%(819개)가 2022년에 몰려 있습니다. Docusaurus 2 마이그레이션과 콘텐츠 재구성, portal 앱 작업이 그해에 집중됐습니다. 2026년 커밋은 35개로, 12월에 “일러스트 워크북” 개편(12-17)과 Docusaurus 3.10.2 업그레이드(12-21), 파트너 박스·제휴 링크 표시(12-28~29)가 이어졌습니다.
>
> **기여자 177명, 그중 절반은 저자**: 커밋 1,354개 중 655개(48.4%)를 `yangshun`이 직접 올렸습니다. 그다음이 `keanecjy` 88, `BryannYeap` 69, `s7u4rt99` 56, `jeffsieu` 46입니다.
>
> **별 수는 분 단위로도 움직입니다**: 06:07 KST 144,188 → 07:20 KST 144,193 → 07:26 KST 144,194였습니다. 이 글의 모든 수치는 2026-12-30 07:26 KST 스냅샷입니다.

## 프로젝트 소개: “지원부터 오퍼 협상까지, 면접 전 과정 한 저장소”

### 만든 사람과 배경 — Yangshun Tay, Blind 75의 저자

저장소는 2016년 7월 5일(UTC 기준 05:00) Yangshun Tay가 개인 프로젝트로 시작했습니다. GitHub 프로필은 **“Building @greatfrontend. Ex-@meta, @docusaurus, Flux”**이고, 웹사이트 소개는 **“Hi, I'm Yangshun Tay, a former staff engineer at Meta. I created Blind 75 and Grind 75 to help you choose which coding problems to practice.”**입니다. 그는 “I started the Tech Interview Handbook in 2017 because most guides focused on algorithms. I wanted to help you prepare for the rest of the interview process, from talking through a disagreement with a teammate to negotiating an offer.”라고 이 핸드북을 만들게 된 이유를 밝힙니다.

**Blind 75**는 이 저장소의 부속물이 아니라 이 저장소의 출발점입니다. best-practice-questions 가이드는 그 경위를 이렇게 적습니다. “I shared this list on Blind by extracting the questions from my freeCodeCamp article to save peoples' time when revising and someone reposted this list on the LeetCode forum. It somehow blew up and became super famous in the coding interview scene, people even gave it a name — **Blind 75**.” 원문 글은 2018-12-30 Blind에 올라온 “New Year Gift - Curated List of Top 75 LeetCode Questions to Save Your Time”입니다. 같은 가이드는 이어서 “Years later, I further distilled the list down into only 50 questions and spread them across a 5-week schedule.”라고 적으며, 2022년 4월에는 **Grind 75**(“a modern version of Blind 75 that you can customize”)를 공개했다고 밝힙니다.

지금은 같은 작성자가 이끄는 **GreatFrontEnd**(프런트엔드 면접 연습 플랫폼)가 사이트 상단 공지 배너와 몇몇 예제 링크에 걸려 있고, 프런트엔드 콘텐츠는 자매 사이트 [Front End Interview Handbook](https://www.frontendinterviewhandbook.com)(★ 43,997 · MIT)으로 옮겨졌습니다. 관련 저장소로 JavaScript/TypeScript 자료구조 라이브러리 [yangshun/lago](https://github.com/yangshun/lago)(★ 2,866)도 있습니다.

### 어떻게 준비하도록 설계됐나 — 8개 챕터의 순서

README는 이 저장소가 “covers all phases of a technical interview, from applying for a job to passing the interviews to offer negotiation”라고 설명하며, “The information in this repository is condensed… I tell you the minimum you need to know on how to go about navigating the interview process, you go and practice and land your dream job.”라고 덧붙입니다. 사이트 사이드바의 순서가 곧 준비 순서입니다.

1. **Introduction** — 시작 가이드 1편. “Software Engineer interviews: Everything you need to prepare”. 면접 종류·전형 단계·전체 흐름.
2. **Getting an interview** — 이력서 1편. “Practical guide to writing FAANG-ready software engineer resumes”. ATS 통과, 성과 중심 서술, 커버레터.
3. **Coding interviews** — 7편. 준비법, 사용할 프로그래밍 언어 고르기, 3개월 스터디 플랜, 치트시트, 문제 풀이 기법, 모의 면접 플랫폼, 평가 루브릭.
4. **System design** — 1편. 시스템 설계 면접 가이드와 무료·유료 자료 목록.
5. **Behavioral interviews** — 6편. STAR(R) 답변법, 평가 루브릭, 질문 116개, 시니어 지원자편, 자기소개, “면접관에게 물어볼 질문”.
6. **Negotiating an offer** — 4편. 보상 구조 이해, 협상, 협상 10계명, 회사 선택.
7. **Algorithms** — 19편. 학습 치트시트 1편 + 18개 토픽 치트시트(각 토픽: 학습 자료 → 용어 → 시간 복잡도 → 함정 → 코너 케이스 → 기법 → 필수 문제 → 추천 문제 → 추천 강의).
8. **Beyond the interview** — 7편. 기업별 면접 형식, 업계 지형, 엔지니어 레벨, 경력 성장, 면접관 치트시트, 강의 목록, 모범 연습 문제 50선.

### 저장소 구조 — 파일 지도

| 경로 | 들어 있는 것 | 실측 |
| :--- | :--- | :--- |
| `apps/website/contents/` | 사이트 본문 마크다운 — 사이드바 가이드 46편 + `algorithms/oop.md` + `resume-old.md`(id `resume-overview`) + `algorithms/__template__.md` + `_courses/AlgorithmCourses.md` | 53개 파일(그중 마크다운 50개) · 5,850줄·54,254단어·377,921 bytes |
| `apps/website/sidebars.js` | 8개 챕터와 가이드 순서 | 46개 문서 ID |
| `apps/website/src/data/workbook.js` | 워크북 과제·프롬프트·힌트·해설 | 45가이드 × 과제 3개 = 135개 · 프롬프트 45세트(33 KB) |
| `apps/website/src/data/algorithmTopics.js` | 알고리즘 18토픽의 우선순위(High/Mid/Low)·추정 시간 | High 6 · Mid 8 · Low 4, 합계 **46시간** |
| `apps/website/contents/_components/QuestionGroups.json` | study plan Week 5~12의 75문항(Grind 75 도구가 생성한 목록, 난이도·주제·예상 시간) | 75문항 · 15개 주제 · 1,935분 |
| `apps/website/contents/_components/` | `QuestionList.js`, `InDocAd.js` | 3개 파일 |
| `apps/website/static/` | 이미지 78 · 소셜 카드 62 · 연습 영상 6(`autocomplete`·`debounce`·`flatten`, mp4·webp) · `CNAME` · `ads.txt` | 149개 파일 |
| `apps/website/blog/` | 블로그 글 13편 + `authors.json` | 14개 파일 |
| `apps/portal/` | Next.js 14 + tRPC + Prisma(T3 스택) portal 앱 — 질문·이력서 리뷰·오퍼·할 일 화면 | 391개 파일, 사이트 메뉴에는 링크 없음 |
| `packages/` · `.github/workflows/` | `tailwind-config` · `tsconfig` 공용 패키지 / PR 검사(Check) · 빌드(Build) 워크플로 | 6개 / 2개 |

전체 작업 트리는 **737개 파일·약 26 MB**이고, GitHub Actions 워크플로 2개(`lint.yml` “Check”, `tsc.yml` “Build”)가 PR마다 돕니다. 코드는 TypeScript(186개 `.tsx`·107개 `.ts`)가 대부분입니다.

### 어디에 쓰면 좋을까 — 세 가지 활용처

- **① 내 면접 준비 로드맵**: “Start reading”으로 고른 [Software Engineer interviews: Everything you need to prepare](https://www.techinterviewhandbook.org/software-engineering-interview-guide/)에서 시작해 이력서 → 코딩 면접 → 3개월 스터디 플랜 → 알고리즘 18토픽 → 행동 면접 → 협상 순서로 밟습니다. 시간이 정해져 있다면 study plan 가이드의 12주 플랜이 기준점이 됩니다.
- **② 스터디 모임 커리큘럼**: 8개 챕터 46개 가이드가 이미 주차 순서를 갖고 있고, 2026-12월 개편된 워크북이 가이드마다 과제 3개와 연습 프롬프트·힌트·해설을 붙여 두었습니다. 가이드 제목이 곧 세션 제목이 됩니다.
- **③ 사내 면접관 교육·채용 자료**: `interviewer-cheatsheet`, `coding-interview-rubrics`, `behavioral-interview-rubrics`는 지원자용이 아니라 **면접관 관점**으로 채점 기준(4개 차원)과 밴드(Strong hire/Hire/No hire/Strong no hire)를 설명합니다. 라이선스가 MIT라 사내 위키에 출처를 밝히고 옮겨 적을 수 있습니다.

### 어떻게 읽나 — 웹사이트에서 바로, 또는 로컬에서 빌드

웹사이트 [techinterviewhandbook.org](https://www.techinterviewhandbook.org/)는 별도 가입이나 로그인 없이 48개 가이드 전부를 무료로 읽습니다(홈 “Free to read 100%”). [Grind 75 도구](https://www.techinterviewhandbook.org/grind75/)도 같은 도메인 아래 무료로 열립니다 — 사이트 안의 `functions/grind75/[[catchall]].js`(Cloudflare Pages Function)가 `https://grind75.pages.dev`로 요청을 넘기기 때문입니다.

저장소를 직접 받아 빌드해 보려면 Node 25.8.1과 pnpm 10.32.1, Vite+(`vp`)가 필요합니다. 2026년에 Vite+ 모노레포로 정리돼 명령이 `vp`로 통일돼 있습니다.

```bash
git clone --depth 1 https://github.com/yangshun/tech-interview-handbook.git
cd tech-interview-handbook

vp install                             # 의존성 설치
vp run dev                             # 로컬 개발 서버(Docusaurus)
vp run --filter @tih/website build     # 정적 사이트 빌드
vp check && vp test                    # PR 검사(Check)와 같은 검증
```

## 무엇이 들어 있나 — 가이드 46편·알고리즘 18토픽·연습 문제 132개·워크북 과제 135개

### 1. 8개 챕터 46개 가이드 — 실측 분량

`sidebars.js`를 기준으로 가이드 46편의 줄·단어·bytes를 직접 셌습니다.

| 챕터 | 가이드 수 | 줄 | 단어 | 담는 내용 |
| :--- | ---: | ---: | ---: | :--- |
| Introduction | 1 | 233 | 3,133 | 면접 종류·전형·시작 가이드 |
| Getting an interview | 1 | 415 | 3,702 | FAANG-ready 이력서·ATS·커버레터 |
| Coding interviews | 7 | 1,017 | 11,635 | 준비법·언어 선택·12주 플랜·치트시트·기법·모의 면접·루브릭 |
| System design | 1 | 82 | 1,182 | 시스템 설계 면접 가이드 + 자료 목록 |
| Behavioral interviews | 6 | 816 | 9,364 | STAR(R)·루브릭·질문 116개·시니어편·자기소개·마지막 질문 |
| Negotiating an offer | 4 | 384 | 5,362 | 보상 이해·협상·10계명·회사 선택 |
| Algorithms | 19 | 2,013 | 12,627 | 학습 치트시트 1 + 토픽 18 |
| Beyond the interview | 7 | 697 | 5,953 | 기업별 형식·업계·레벨·경력·면접관 시트·강의·모범 문제 |
| **합계** | **46** | **5,657** | **52,958** | 369,449 bytes |

**챕터별 전체 가이드 목록**

- **Introduction(1)**: Software Engineer interviews: Everything you need to prepare
- **Getting an interview(1)**: Practical guide to writing FAANG-ready software engineer resumes
- **Coding interviews(7)**: Coding interviews: Everything you need to prepare · Which programming language to use for coding interviews · Coding interview study plan · Coding interview cheatsheet · Top techniques to approach and solve coding interview questions · Best mock coding interview platforms · How candidates are evaluated in coding interviews
- **System design(1)**: System design interview guide for Software Engineers
- **Behavioral interviews(6)**: Behavioral interviews for Software Engineers: How to prepare · How candidates are evaluated in behavioral interviews · The 30 most common behavioral interview questions · Behavioral interviews for senior candidates · Crafting the perfect self introduction · Best end of interview questions to ask
- **Negotiating an offer(4)**: Understanding compensation · Negotiation · Ten rules of negotiation · Choosing between companies
- **Algorithms(19)**: Data structures and algorithms study cheatsheets(1) + Array · String · Hash Table · Recursion · Sorting and searching · Matrix · Linked List · Queue · Stack · Interval · Tree · Graph · Heap · Trie · Dynamic programming · Binary · Math · Geometry(18)
- **Beyond the interview(7)**: Interview format at top companies · Landscape · Engineering levels · Career growth · Cheatsheet (Interviewer) · Best coding interview courses · Best practice questions

> **48과 46의 차이**: 웹사이트 홈페이지 통계에는 “Interactive guides **48**”이 찍힙니다. 빌드 스크립트(`docusaurus.config.js`의 `readingMinutes()`)가 `contents/` 아래 밑줄로 시작하지 않는 마크다운 파일을 모두 세기 때문인데, 이 인원에는 사이드바에 없는 `algorithms/oop.md`(Object-oriented programming, 20줄)와 옛 이력서 개요 `resume-old.md`(id `resume-overview`, 40줄)가 포함됩니다. 사이드바에서 실제로 읽히는 가이드는 **46편**이고 이 둘은 사이트맵에서 제외(`/algorithms/oop/`, `/resume-overview/`)돼 있습니다.

### 2. 알고리즘 — 18개 토픽(46시간)과 연습 문제 132개

Algorithms 챕터는 18개 토픽에 우선순위와 예상 학습 시간을 붙여 두었습니다. 이 표는 홈페이지 “Study algorithms” 목록에도 그대로 나옵니다.

| 우선순위 | 토픽(시간) | 합계 |
| :--- | :--- | ---: |
| High(6개) | Array 2h · String 3h · Sorting and searching 3h · Matrix 1h · Tree 4h · Graph 4h | 17시간 |
| Mid(8개) | Hash Table 3h · Recursion 3h · Linked List 3h · Queue 2h · Stack 2h · Heap 3h · Trie 3h · Interval 2h | 21시간 |
| Low(4개) | Dynamic programming 4h · Binary 2h · Math 1h · Geometry 1h | 8시간 |
| **합계** | **18개 토픽** | **46시간** |

토픽 치트시트 18편은 모두 같은 틀을 씁니다 — Introduction → Learning resources(읽을 자료·영상) → Common terms → Time complexity → Things to look out for during interviews → Corner cases → Techniques → Essential questions → Recommended practice questions → Recommended courses. 예를 들어 `array.md`에는 기법으로 Sliding window, Two pointers, Traversing from the right, Sorting the array, Precomputation, Index as a hash key, Traversing the array more than once 7가지가 붙어 있습니다.

문제는 **Essential questions 41개 + Recommended practice questions 91개 = 132개**의 LeetCode 등 풀이 링크입니다. 두 목록을 합쳐 가장 많은 토픽은 Tree(3+12=15), Graph(3+11=14), Stack(2+9=11), Dynamic programming(4+8=12)입니다. 빌드 때 `src/remark/practice.js`가 이 링크들을 난이도·유료 여부(LeetCode Premium)가 표시된 `PracticeProblem` 컴포넌트로 바꿔 줍니다.

### 3. 코딩 면접 — 3개월(12주) 플랜과 Blind 75·Grind 75

Coding interviews 챕터의 7편이 이 저장소의 심장입니다.

- **Coding interview study plan**: “Generally, 3 months (if you can dedicate 11 hours a week) is the recommended period of time for a more holistic preparation.” Week 1~4는 주제별 학습+연습(Topical study + practice), Week 5~12는 심화 연습(In-depth practice)으로 12주를 짭니다. 각 주차에 볼 토픽과 풀 문제 목록이 붙습니다.
- **Best practice questions**: 2018년 Blind 75를 “further distilled … into only 50 questions”로 줄여 **5주**에 나눠 놓은 표입니다. 필수 **50문제**(Week 1 10 · Week 2 11 · Week 3 9 · Week 4 10 · Week 5 10) + 선택 **11문제**(2·0·4·5·0) = **61문제**. 각 문제에 난이도와 LeetCode 링크가 있고, 유료 문제는 “(Premium)”으로 표시합니다.
- **Grind 75 문항 75개**(study plan Week 5~12): 저장소의 `QuestionGroups.json`은 Grind 75 도구가 생성한 **75문항**을 담고 있고, 사이트의 study plan은 이를 Week 5~12(8개 구간) “In-depth practice” 목록(`QuestionList`)으로 보여 줍니다. 난이도는 **Easy 23 · Medium 43 · Hard 9**, 주제는 15개(Array 11 · Graph 10 · Binary tree 9 · String 8 · Stack 7 · Linked List 5 · Binary search 5 · Dynamic programming 5 · Heap 4 · Binary search tree 3 · Recursion 3 · Trie 2 · Hash table 1 · Binary 1 · Matrix 1), 예상 시간 합계는 **1,935분(약 32.3시간)**입니다. 8개 구간은 12·12·10·8·8·9·8·8문항으로 배분돼 있습니다.
- **Coding interview cheatsheet**: 면접 전(가상·전화·화이트보드), 면접 중 6단계(자기소개 → 질문 명확화 → 접근법 최적화 → 말하면서 코딩 → 테스트 케이스 → 마무리 인상), 면접 후 할 일.
- **Coding interview techniques**: “around 10 techniques” — 그림으로 시각화, 손으로 풀어 보기, 예시 더 만들기, 작은 부분으로 쪼개기, 익숙한 자료구조·알고리즘 적용으로 해법을 찾고, 이어서 시간·공간 복잡도를 최적화하는 법.
- **Coding interview rubrics**: FAANG·MANGA 기업이 보는 **4개 차원 — Communication · Problem Solving · Technical Competency · Testing**, 채점 방식 2가지(차원별 점수 합산/종합 점수), 밴드(Strong hire · Hire · No hire · Strong no hire).
- **Mock coding interviews**: interviewing.io 등 모의 면접 플랫폼 소개.
- **Which programming language**: 면접에서 어떤 언어를 쓸지 고르는 기준.

### 4. 행동 면접 — 질문 116개와 평가 가치 8가지

- **Behavioral interview questions** 문서는 제목이 “The 30 most common Software Engineer behavioral interview questions”지만, 실제 번호 목록은 **29개**입니다(이슈 #628이 2024-01-09에 이 누락을 지적했고 지금도 열려 있습니다). 여기에 기업별 질문 **11개 기업 87개**(Airbnb 24 · Amazon 8 · ByteDance 7 · Dropbox 3 · Hired 10 · Lyft 2 · Palantir 15 · Slack 9 · Stack Overflow 5 · Stripe 3 · Twitter 1)가 붙어 저장소 전체의 행동 면접 질문은 **116개**입니다.
- **Behavioral interview rubrics**: 평가 기준은 회사 가치(values)입니다. Motivation · Ability to be Proactive · Ability to work in an unstructured environment · Perseverance · Conflict Resolution · Empathy · Growth · Communication 8가지 가치를 절 7개 제목으로 풀고, 가치마다 예시 질문과 답변, 시니어리티 판단 기준을 붙입니다.
- **Behavioral interviews**: 답변은 **STAR**(Situation·Task·Action·Result) 형식, 시니어리티를 보이려면 **STAR(R)**처럼 Reflection을 덧붙이라고 권합니다.
- **Senior candidates**·**Self introduction**·**Final questions**: 시니어 지원자의 차이, “Tell me about yourself” 답변 4단계, 면접 끝에 물어볼 질문 5묶음.

### 5. 이력서·오퍼 협상·그 너머

- **Resume(415줄·3,702단어)**: FAANG·ATS 통과용 이력서. 성과를 숫자로 쓰는 법, 섹션별 예시, ATS 가독성 테스트, 커버레터, 그리고 유료 이력서 리뷰 서비스·무료 ATS 도구 목록. 옛 개요 문서 `resume-old.md`도 저장소에 남아 있습니다.
- **Negotiating an offer(4편)**: Understanding compensation(기본급·보너스·주식·사이닝 보너스, Google·Meta 예시), Negotiation, **Ten rules of negotiation**(모든 것을 서면으로, 항상 문을 열어 두기, 정보가 힘, 협상자를 혼자 두지 않기, 대안 확보 등 10계명), Choosing between companies.
- **Beyond the interview(7편)**: Interview format at top companies(9개 기업: Airbnb·Asana·Dropbox·Google·Indeed·Lyft·Meta·Palantir·WhatsApp), Landscape, Engineering levels(Junior → Distinguished 7단계), Career growth, Cheatsheet (Interviewer), Best coding interview courses, Best practice questions.
- **블로그 13편**: 2019~2023년 글(커리어 조언, 면접 경험, 이력서 사례 등)이 `apps/website/blog/`에 있습니다.

### 6. 워크북 — 2026년 12월 “일러스트 워크북” 개편

2026-12-17 커밋 `165825c`(“[website] redesign the handbook as an illustrated workbook”)부터 사이트가 “그림이 있는 문제집(workbook)” 형태로 바뀌었습니다. `src/data/workbook.js`(33 KB)에 **45개 가이드**의 과제·프롬프트·힌트·해설이 들어 있습니다.

- 가이드마다 **과제 3개**(`trace`, `bounds`, `practice`처럼 그 가이드에 맞춘 이름) — 합계 **135개**.
- 가이드마다 생각해 볼 **프롬프트·힌트·정답 해설 1세트** — **45세트**.
- 진행 상태는 브라우저 `localStorage`의 `tih:workbook:v1` 키에만 저장됩니다. 계정도 서버도 없고, 사이트를 지우면 기록도 사라집니다.
- 읽는 시간은 빌드 때 200단어/분으로 계산합니다(`estimateMinutes`). 18개 알고리즘 토픽에는 SVG 삽화(`static/img/algorithms/*.svg` 18개)가, 연습 화면에는 짧은 영상 3종(`autocomplete`, `debounce`, `flatten`)이 붙습니다.

### 7. 직접 클론해 센 값 — 재현 명령

```bash
git clone --depth 1 https://github.com/yangshun/tech-interview-handbook.git
cd tech-interview-handbook

find . -path ./.git -prune -o -type f -print | wc -l                  # 737 개 파일
find apps/website/contents -name '*.md' | wc -l                      # 50 개 마크다운
cat apps/website/contents/*.md apps/website/contents/algorithms/*.md | wc -l -w   # 5789 줄 54027 단어
cat apps/website/contents/*.md apps/website/contents/algorithms/*.md | grep -c '^```'   # 38 → 코드 블록 19개
grep -o "id: '[^']*'" apps/website/src/data/algorithmTopics.js | wc -l          # 18 토픽
grep -oE "^  '[^']+': \{" apps/website/src/data/workbook.js | wc -l             # 45 가이드
```

46개 사이드바 가이드만 따로 세면 **5,657줄·52,958단어·369,449 bytes**입니다(알고리즘 `oop.md`·옛 `resume-old.md`·`__template__.md`·`_courses` 제외). 50개 마크다운 전체는 **5,850줄·54,254단어·377,921 bytes**입니다.

## 시스템 설계 3대장과 뭐가 다를까?

지난 세 편의 시스템 설계 저장소와 나란히 놓으면 역할이 뚜렷하게 갈립니다.

| 항목 | ByteByteGoHq/system-design-101 (32편) | donnemartin/system-design-primer (33편) | karanpratapsingh/system-design (34편) | yangshun/tech-interview-handbook (이 글, 35편) |
| :--- | :--- | :--- | :--- | :--- |
| 한 줄 역할 | 시스템 설계 도식 카탈로그 | 시스템 설계 교과서 + 문제집 | 시스템 설계 코스 | 면접 전 과정 핸드북(이력서→코딩→행동→협상) |
| 다루는 범위 | 시스템 설계 15개 카테고리·가이드 400편 | 시스템 설계 주제 15개 + 문제 풀이 14개 + 부록 | 시스템 설계 챕터 5개·토픽 56개 + 실전 설계 5편 | 8개 챕터 46개 가이드. **시스템 설계는 1편뿐** |
| 분량 | 본문 76,307단어(편당 중앙값 184단어) | README 1,839줄·12,029단어 + 풀이 8편 2,855줄 | README 5,761줄·44,732단어 | 가이드 46편 5,657줄·52,958단어(시스템 설계 82줄·1,182단어) |
| 알고리즘 | 없음 | 부록 수준 | 없음 | **토픽 18개(46시간) · 연습 링크 132개 · Blind 75/50선 · Grind 75 75문항** |
| 면접 전 과정 | 시스템 설계만 | 시스템 설계만 | 시스템 설계만 | **이력서·코딩 면접 7편·행동 면접 6편·오퍼 협상 4편** |
| 연습·암기 | 없음 | Anki 56장 | 없음 | **워크북 과제 135개 + 프롬프트 45세트 · Grind 75 도구** |
| 코드 | TypeScript 1개 | Python 14모듈 1,062줄 + 노트북 6개 | 0 | TypeScript Docusaurus 사이트 + Next.js portal 앱(모노레포) |
| 라이선스 | CC BY-NC-ND 4.0 | CC BY 4.0 | CC BY-NC-ND 4.0 | **MIT** |
| 최신 커밋 | 2026-12-27 `8b7c285` | 2026-03-20 `ae9bbd7` | 2026-12-14 `1d4295e` | 2026-12-29 `4c5bbfa` |
| 별 · 포크 | ★ 91,990 · 포크 10,240 | ★ 382,082 · 포크 59,672 | ★ 47,640 · 포크 6,202 | ★ 144,194 · 포크 16,916 |

*(101·primer·karanpratapsingh의 수치는 각 글을 발행한 2026-12-30 06:26·06:45·07:10 KST에 조회한 값입니다.)*

핵심 차이는 **시스템 설계가 이 핸드북의 가장 얇은 구간**이라는 점입니다. 시스템 설계 관련 문서는 `system-design.md` 1편(82줄·1,182단어)뿐이고, README의 “Looking for System Design content?” 절은 이렇게 적습니다. “We're still working on System Design content. In the meanwhile, check out ByteByteGo's System Design Interview course or Design Gurus' Grokking the System Design Interview course”. 그 1편의 “Free resources” 첫 번째 항목도 33편으로 소개한 **System Design Primer**입니다 — “Most comprehensive resource on system design out there.”

그래서 넷은 경쟁 관계가 아니라 **역할 분담**입니다.

- **tech-interview-handbook은 여정의 지도**: “지원 → 이력서 → 코딩 테스트 → 행동 면접 → 오퍼 협상”이라는 시간 순서를 안내합니다. 시스템 설계 면접이 없는 회사·직군이라면 이 한 권으로 전체 일정을 짤 수 있습니다.
- **시스템 설계 3대장은 한 과목의 깊이**: 시스템 설계 면접이 예정돼 있으면 101로 지도를 보고 → karanpratapsingh로 코스를 정독하고 → primer의 문제 풀이·Anki로 연습합니다.

실용적인 조합은 이렇습니다. **핸드북의 study plan으로 12주 일정을 잡고(알고리즘은 18토픽·Grind 75), 시스템 설계 라운드가 있으면 3대장 중 하나를 병행**합니다. 라이선스로 보면 이 핸드북만 MIT라 사내 스터디 자료에 요약·번역을 옮기기 가장 쉽고, 101·karanpratapsingh는 NC-ND(비영리·변형 금지)라 링크와 짧은 인용만, primer는 CC BY 4.0(출처 표시)라 재사용이 열려 있습니다.

## 라이선스 · 활용 시 꼭 챙길 주의사항

### 1. MIT — 출처 고지만 지키면 복사·수정·재배포·상업적 이용까지 된다

`LICENSE` 파일은 21줄·1,077 bytes이고 첫 줄이 “MIT License”, 둘째 줄이 **“Copyright (c) 2017-Present Yangshun Tay”**입니다. GitHub API의 `license`도 `MIT`로 정확히 인식합니다(32·34편의 CC 라이선스 저장소들은 `NOASSERTION`으로 나왔던 것과 대조적입니다).

| MIT가 허용하는 것 | 조건 |
| :--- | :--- |
| 사용·복사·수정·병합·게시·배포·재허락·판매(상업적 이용 포함) | 저작권 고지와 허가 고지(“위 저작권 고지와 이 허가 고지는 소프트웨어의 모든 복사본 또는 상당 부분에 포함되어야 한다”)를 넣을 것 |
| — | 소프트웨어는 “있는 그대로(AS IS)” 제공, 보증 없음 |

README 마지막 Disclaimer는 라이선스의 범위를 분명히 합니다. “I am providing code in the repository to you under an open source license. Because this is my personal repository, the license you receive to my code is from me and not my employer (Meta).” 즉 **Meta·전 고용주의 라이선스가 아니라 저자 개인의 MIT 라이선스**입니다.

주의할 점 하나 — MIT는 **이 저장소의 저작물**(웹사이트 코드와 `contents/`의 가이드 문서)에만 적용됩니다. 저장소 안에는 다른 권리가 섞여 있습니다.

- 기업 이름과 기업별 행동 면접 질문(Airbnb·Amazon·Palantir 등), 기업별 면접 형식(9개 기업)은 지원자 후기·공개 자료를 바탕으로 정리한 것입니다.
- `static/img/`에는 인용한 트윗 스크린샷(`tweets/` 10장), 이력서 예시 이미지, 연습 문제·기법 삽화 등이 있습니다.
- LeetCode 문제는 저장소에 지문을 싣지 않고 **링크만** 걸어 두었습니다.
- 외부 링크 551개의 도착 페이지(블로그·논문·강의)는 각자의 이용약관을 따릅니다.

번역이나 재배포를 할 때도 **출처(“Yangshun Tay, tech-interview-handbook, MIT”)와 라이선스 링크**를 남기고, 트윗 스크린샷·기업 로고 같은 제3자 자료는 빼고 옮기는 편이 안전합니다.

### 2. 무료 오픈소스와 제휴·유료의 경계 — 어디까지가 무료인가

사이트 홈 통계는 “**Free to read 100%**”입니다. 48개 가이드 전부가 로그인 없이 무료로 열리고, GitHub 저장소에는 전부 MIT로 공개돼 있습니다. 이 저장소의 수익은 **본문이 아니라 링크**에서 나옵니다.

- **제휴(어필리에이트) 링크 62개, 8개 도메인**: 46개 가이드의 외부 링크 551개 중 62개가 제휴 링크입니다. 도메인별로는 `designgurus.io` 15 · `tryexponent.com` 12 · `shareasale.com`(AlgoMonster) 9 · `educative.io` 7 · `greatfrontend.com` 6 · `levels.fyi` 6 · `bytebytego.com` 4 · `faangtechleads.com` 3입니다. 2026-12-28 PR #786(“mark affiliate links as sponsored”)부터 제휴 링크에 `rel="sponsored noopener noreferrer"`가 붙어 검색엔진에 유료·제휴 링크로 표시됩니다(`src/data/affiliateLinks.js`에 도메인 7곳과 마커 파라미터 `aff`·`fpr`·`ref`·`m` 정의).
- **작성자 본인 회사 링크**: 상단 공지 배너(“We built a front end interview prep platform with engineers from Google and Amazon… Check out GreatFrontEnd today”)와 Front end system design 예제 5개가 작성자가 CEO로 있는 **GreatFrontEnd**로 가고, 링크에 `fpr=yangshun`이 붙습니다. 프런트엔드 콘텐츠는 자매 사이트 Front End Interview Handbook으로 분리돼 있습니다.
- **인터뷰 준비 파트너 Loopstride 박스**: 2026-12-28~29 PR #787~#790으로 README·홈·가이드 24곳에 **Loopstride**(“our interview prep partner”) 대기자 명단 박스가 들어갔습니다. 링크는 `utm_source=techinterviewhandbook&utm_medium=partner&utm_campaign=2026-12_waitlist`를 달고 가이드에서는 `rel="noopener sponsored"`, 홈에서는 `noopener`이고, GA4에 `loopstride_*_view`·`click` 이벤트를 보냅니다(`src/components/PartnerBox/index.js`). `boxes.js`의 `PARTNER_BOXES_ARE_LIVE = true` 한 줄로 켜고 끕니다.
- **실제로 값을 내는 것은**: 대부분의 길 안내(이력서·알고리즘·행동 면접·협상)는 본문만으로 끝까지 읽을 수 있고, 유료 코스·모의 면접·이력서 리뷰·연봉 데이터는 “더 필요할 때 고르는 선택지”로 링크돼 있습니다. 예를 들어 저자 본인도 dynamic programming에 대해 “practically speaking the return of investment (ROI) on studying and practicing for DP questions is very low”라고 적어 두고, Week 5 마지막에는 유료 DP 강의 링크를 하나 걸어 둡니다.

정리하면 **본문(무료·MIT)과 링크(제휴·광고)를 나눠 보면 됩니다.** 광고가 본문 가독성을 크게 해치지는 않지만, “추천 코스” 절의 링크는 거의 모두 제휴 링크라는 점을 알고 클릭하는 편이 좋습니다.

### 3. 번역 — 공식 번역은 없다

저장소에는 i18n·번역 폴더가 없고 `docusaurus.config.js`에도 i18n 설정이 없습니다. 이슈 #148(“Any plan on providing other language version?”, 2019-11-03, 댓글 9개)이 중국어 번역을 제안하며 열려 있지만 공식 번역은 없습니다. 대신 **MIT라서 번역·재배포 자체는 허용**됩니다 — 저작권 고지와 허가 고지를 함께 넣고 출처를 밝히면 한국어 번역·요약도 배포할 수 있습니다.

### 4. 이슈·PR 상태 — 열린 PR 0개, 열린 이슈 40개

- 이슈 누적 **135개**(열린 40·닫힌 95), PR 누적 **592개**(병합 497·닫힘 95·열린 0)입니다.
- 댓글이 많은 이슈: #275 “Grind 75 Feature Requests”(2022-05-16, 댓글 17) · #683 “Dark Mode for Grind 75”(2025-01-10, 댓글 11) · #148 언어 버전(2019-11-03, 댓글 9) · #304 커뮤니티 질문 은행 RFC(2022-10-03) · #301 이력서 리뷰 포털 RFC(2022-09-29).
- 최근 이슈: #778 “Add the AI assisted coding round to the interview formats”(2026-10-25) · #783 행동 면접 체크리스트 정리(2026-12-02) · #785 모의 면접 페이지에 무료 문제 은행 추가(2026-12-21) · #776 프로모션 배너 레이아웃 시프트(2026-08-29) · #644 GreatFrontEnd 배너가 모바일 사이드바를 가림(2024-05-05).
- **알려진 사실 오류**: #628(2024-01-09) “30 most common behavioral questions인데 29개뿐” — 2026-12-30 현재도 열려 있고, 실제 목록도 29개입니다. 이 글도 29개로 셌습니다.
- 2026년 12월 마지막 주의 커밋 5개(#786~#790)는 모두 Gina Ng가 올린 **제휴 링크 표시·파트너 박스·README 파트너 문구**입니다. 최근 활동의 중심이 콘텐츠 수정보다 사이트 개편과 수익화에 있다는 점을 감안해서 보면 됩니다.
- PR은 대부분 작은 오타·링크 수정 1~2커밋이고, PR마다 GitHub Actions “Check”(`vp check` + `vp test`)와 “Build”(website·portal 빌드)가 돕니다.

### 5. portal 앱 — 계정 기능은 기대하지 말 것

저장소에는 `apps/portal`에 Next.js 14 + tRPC + Prisma(T3 스택, GitHub OAuth 로그인) 기반 앱이 들어 있습니다. 화면을 보면 질문(questions)·이력서 리뷰(resumes)·오퍼(offers)·할 일(todos) 기능이 있지만, **공개 웹사이트의 메뉴에는 이 portal로 가는 링크를 찾지 못했습니다**. 관련 오픈 이슈도 있습니다 — #727 “Unable to login or signup to the website”(2026-01-13), #765 “Unable sign in/sign up”(2026-05-31), #701 “Resume Upload Fails with 405 Error”(2025-06-30). 읽기·연습은 정적 웹사이트(가이드·워크북·Grind 75)만으로 충분하고, 워크북 진행은 계정이 아니라 브라우저 `localStorage`에 저장됩니다.

### 6. 실행·개인정보·광고 설정

- **읽기는 완전한 정적 사이트**라 설치가 필요 없습니다. Docusaurus가 만든 HTML을 보고, 상호작용(워크북 체크, Grind 75)은 브라우저에서 돕니다.
- 직접 빌드·기여하려면 **Node 25.8.1 · pnpm 10.32.1 · Vite+(`vp`)**가 필요합니다. `AGENTS.md`가 이 저장소의 Vite+ 사용 규칙(`vp install`·`vp check`·`vp test` 등)을 적어 두었습니다.
- **추적·광고**: `docusaurus.config.js`에 GA4(`G-9F86L298EX`)와 구 UA 속성(`UA-44622716-2`, `anonymizeIP: true`)이 설정돼 있고, 파트너 박스 노출·클릭 이벤트를 GA4로 보냅니다. `static/ads.txt`에는 Google AdSense 게시자 ID(`pub-4984084888641317`)가 적혀 있습니다.
- **외부 링크 551개(93개 도메인), 그중 5개가 `http://`**: 오래된 강의·블로그 링크가 섞여 있습니다. 제휴 링크를 누르면 쿠키 기반 추적과 함께 타사 사이트로 이동합니다.
- **저장소 전문**은 737개 파일·약 26 MB로 가볍고, 클론해도 실행되는 코드는 없습니다(사이트 빌드 전).

### 7. 숫자 읽는 법

- `open_issues_count` 40 = **이슈 40 + PR 0**입니다. GitHub은 PR을 이슈로 합쳐 세므로, 이슈만 세려면 검색 API에서 `is:issue`·`is:pr`로 나눠야 합니다.
- 별·포크·이슈·구독자 숫자는 **2026-12-30 07:26 KST** GitHub API 스냅샷입니다(06:07 KST 144,188 → 07:26 KST 144,194).
- `wc -w` 기준 52,958단어에는 마크다운 기호·링크 URL도 포함됩니다. 영어 기준 분당 200단어로 약 **4.4시간** 분량입니다.
- 기여자 177명은 REST API 기준(익명 커밋 이메일 포함 시 188명)이고, 커밋 1,354개 중 655개(48.4%)는 저자 `yangshun`이 직접 올렸습니다.

## 오늘의 실무 포인트 (인사이트)

- **면접은 '과목'이 아니라 '순서'다.** 이 핸드북이 3대장과 다른 점은 같은 내용의 깊이가 아니라 범위입니다. “from applying for a job to passing the interviews to offer negotiation”라는 README 문장을 일정표로 바꾸면, 이력서(1편) → 코딩 면접 7편 → 12주 스터디 플랜 → 알고리즘 18토픽 → 행동 면접 6편 → 협상 4편이 됩니다. 준비를 시작할 때 무엇부터 볼지 막막하다면 이 순서를 그대로 쓰면 됩니다.
- **시간 예산을 숫자로 잡아라.** study plan은 “3 months (if you can dedicate 11 hours a week)”를 권합니다. 알고리즘 18토픽의 추정 시간 합계는 **46시간**(High 17·Mid 21·Low 8)이고, study plan Week 5~12의 Grind 75 75문항은 **1,935분(약 32.3시간)**입니다. 일주일에 11시간이면 4주쯤에 18토픽을 한 바퀴 돌고 남는 시간에 나머지 챕터를 채우는 계산이 나옵니다.
- **Blind 75는 '완주'가 아니라 '가지치기'다.** 저자는 Blind 75를 “further distilled … into only 50 questions”로 줄여 5주에 배치했고, DP에 대해서는 “practically speaking the return of investment (ROI) on studying and practicing for DP questions is very low”라고 씁니다. 우선순위가 낮은 Low 토픽 4개(DP·Binary·Math·Geometry)는 시간이 남을 때 보충하고, High 6토픽(Array·String·Sorting and searching·Matrix·Tree·Graph)부터 채우는 편이 효율적입니다.
- **채점은 4개 차원의 '신호'다.** coding rubrics는 Communication·Problem Solving·Technical Competency·Testing 4차원, 밴드는 Strong hire·Hire·No hire·Strong no hire입니다. 즉 정답 하나가 아니라 “질문을 명확히 하고(Clarify) → 접근을 설명하고 → 말하면서 코딩하고 → 코너 케이스로 스스로 테스트하는” 과정이 점수가 됩니다. 연습할 때도 코드만 맞히지 말고 이 4차원을 체크리스트로 삼으세요.
- **행동 면접은 회사 가치(values)에 맞춰 답한다.** rubrics는 Motivation·Proactive·Unstructured environment·Perseverance·Conflict Resolution·Empathy·Growth·Communication 8가치를 평가한다고 말합니다. 답은 **STAR(R)**(Situation·Task·Action·Result + Reflection)로 구조화하고, 각 프로젝트마다 이야기 하나를 미리 만들어 두면 116개 질문 대부분을 재사용할 수 있습니다.
- **면접관 쪽 자료도 반이다.** interviewer-cheatsheet, coding-interview-rubrics, behavioral-interview-rubrics는 사내 면접관 교육과 피드백 템플릿으로 그대로 쓸 수 있습니다. 라이선스가 MIT라 사내 위키에 출처를 밝히고 요약해 두기 가장 쉬운 자료입니다.
- **무료 본문과 유료 링크를 구분해서 읽어라.** 가이드 46편의 외부 링크 551개 중 62개가 제휴 링크(8개 도메인)이고, 가이드 24곳에 파트너(Loopstride) 박스가, 상단에 작성자 회사(GreatFrontEnd) 배너가 붙어 있습니다. 본문만으로도 충분히 쓸 수 있으니, “추천 코스” 절의 링크는 필요할 때만 눌러 보세요.
- **요약·번역을 사내에 공유하려면 이 핸드북이 가장 편하다.** 32·34편은 NC-ND(비영리·변형 금지), 33편은 CC BY 4.0, 이 핸드북은 MIT입니다. 출처와 라이선스 고지만 남기면 요약·번역·재배포가 가능합니다(단, 트윗 스크린샷·기업별 질문처럼 제3자 자료는 빼고).

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요?

네. 웹사이트 [techinterviewhandbook.org](https://www.techinterviewhandbook.org/)에서 48개 가이드를 로그인 없이 모두 읽을 수 있고(“Free to read 100%”), GitHub 저장소의 문서와 코드는 MIT로 공개돼 있습니다. [Grind 75 도구](https://www.techinterviewhandbook.org/grind75/)도 무료입니다. 다만 본문 곳곳의 강의·모의 면접·이력서 리뷰 링크는 제휴 링크(유료)이고, 가이드 24곳에 파트너(Loopstride) 대기자 박스가 붙어 있습니다.

### Q. 라이선스는 무엇이고, 상업적으로 써도 되나요?

**MIT**입니다(`LICENSE` 21줄, “Copyright (c) 2017-Present Yangshun Tay”). 저작권 고지와 허가 고지를 포함하면 복사·수정·재배포·상업적 이용·판매까지 허용됩니다. 32·34편의 CC BY-NC-ND 4.0(비영리·변형 금지)과 달리 번역·요약 배포도 가능합니다. 단, 저장소 안의 트윗 스크린샷·이력서 예시 이미지·기업별 질문 등 제3자 자료는 각 권리자의 것이니 함께 재배포하지 않는 편이 안전합니다. 법률 자문이 아니므로 상업적 이용 전에는 원문 확인이 필요합니다.

### Q. Blind 75와 무슨 관계인가요? Grind 75는 뭔가요?

저자 Yangshun Tay가 **Blind 75의 원작자**입니다. 2018-12-30 Blind에 올린 “New Year Gift” 글이 이름을 얻었고, best-practice-questions 가이드가 그 경위를 설명합니다. 이 저장소에는 ① Blind 75를 줄인 **50문제 5주 표**(선택 11문제 포함 61문제)와 ② Blind 75를 개량한 무료 도구 **Grind 75** 문항 75개(Easy 23·Medium 43·Hard 9, 15개 주제, 1,935분)의 데이터가 들어 있습니다.

### Q. 시스템 설계는 안 다루나요?

**거의 다루지 않습니다.** 시스템 설계 문서는 `system-design.md` 1편(82줄·1,182단어)뿐이고, README도 “We're still working on System Design content”라며 무료 자료로 [System Design Primer](https://github.com/donnemartin/system-design-primer)를, 유료 강의로 ByteByteGo·Design Gurus를 안내합니다. 시스템 설계 면접이 있다면 이 블로그의 [system-design-101](/bytebytego-system-design-101-visual-guides/), [system-design-primer](/system-design-primer-interview-guide/), [karanpratapsingh/system-design](/karanpratapsingh-system-design-course/) 세 편을 함께 보세요.

### Q. 한국어 번역이 있나요?

공식 한국어 번역은 없습니다. 저장소에 i18n·번역 폴더가 없고, 2019년 이슈 #148(다른 언어 버전 제안)도 열린 채입니다. 다만 MIT라서 저작권·허가 고지와 출처를 남기면 누구나 한국어로 번역해 배포할 수 있습니다. 브라우저 번역으로 읽는 것도 방법입니다.

### Q. 입문자·비전공자도 볼 수 있나요?

README는 대상 독자를 “new to technical interviews”인 사람, 다시 면접을 준비하는 숙련 엔지니어, 면접을 더 잘하고 싶은 누구나로 밝힙니다. 18개 알고리즘 토픽이 기초 자료구조부터 시작하고, 코딩 면접 준비·3개월 스터디 플랜·행동 면접·이력서까지 순서대로 안내하므로 **처음 준비하는 개발자**에게 특히 맞습니다. 다만 문제 풀이 자체는 LeetCode로 넘어가므로 별도 연습이 필요합니다.

### Q. 시간이 없을 때 가장 먼저 볼 곳은 어디인가요?

[Software Engineer interviews: Everything you need to prepare](https://www.techinterviewhandbook.org/software-engineering-interview-guide/)로 전체 그림을 잡고, [Coding interview study plan](https://www.techinterviewhandbook.org/coding-interview-study-plan/)에서 남은 기간에 맞는 주차를 고른 뒤 [Algorithms study cheatsheet](https://www.techinterviewhandbook.org/algorithms/study-cheatsheet/)의 High 6토픽부터 봅니다. 면접이 얼마 안 남았다면 **Coding interview cheatsheet**와 **행동 면접 질문 29개**가 가장 빨리 효과가 납니다.

### Q. 코드를 실행해 볼 수 있나요? 로컬에서 돌리려면?

저장소는 Docusaurus 사이트라 `vp install` → `vp run dev`로 로컬에서 열 수 있습니다(Node 25.8.1, pnpm 10.32.1, Vite+ `vp`). 연습 문제는 LeetCode 등 외부 링크로만 연결돼 있어 저장소 안에 풀이 코드가 있지는 않습니다. 웹사이트의 Grind 75 도구는 Cloudflare Pages Function(`functions/grind75/[[catchall]].js`)이 `grind75.pages.dev`로 프록시합니다.

### Q. 워크북 진행 상황은 저장되나요?

가이드 45개에 과제 135개·프롬프트 45세트가 있고, 체크한 진행 상황은 브라우저 `localStorage`(`tih:workbook:v1`)에만 저장됩니다. 계정·서버가 없어 기기를 바꾸면 기록이 따라가지 않습니다.

### Q. 기여하려면?

`CONTRIBUTING.md`는 “non-trivial change는 먼저 이슈로 논의하고, 기존 마크다운·코드 형식을 따르라”고 안내합니다. PR을 올리면 GitHub Actions의 Check(`vp check` + `vp test`)와 Build(website·portal)가 돌고, 리뷰 후 `main`에 병합됩니다. 2026년 12월처럼 사이트 개편·파트너 영역 PR은 관리자가 직접 병합하는 경우가 많습니다.

### Q. 아쉬운 점이나 한계는 무엇인가요?

- **시스템 설계·LLM·AI 면접 주제가 얇다**: 시스템 설계는 1편뿐이고, AI 지원 코딩 라운드 추가 요청(#778, 2026-10-25)은 아직 열려 있습니다.
- **문서 제목과 실제 개수가 어긋난 곳**: “30 most common behavioral questions”인데 목록은 29개(#628, 2024-01-09부터 열림).
- **고전적 링크·구 콘텐츠**: 외부 링크 551개 중 5개가 `http://`, 예전 문서 `resume-old.md`·`oop.md`가 저장소에 남아 있고 사이트맵에서 빠져 있습니다.
- **portal 앱의 로그인·업로드 문제**: #727·#765·#701이 열려 있어 계정 기능은 사실상 쓰지 않는 상태입니다.
- **제휴·광고 비중 증가**: 최근 12월 커밋 다수가 제휴 링크 표시·파트너 박스 도입이라, “추천” 절의 링크는 광고로 봐야 합니다.

## 원문 및 관련 링크

- GitHub 저장소: [yangshun/tech-interview-handbook](https://github.com/yangshun/tech-interview-handbook) · [README.md](https://github.com/yangshun/tech-interview-handbook/blob/main/README.md) · [LICENSE](https://github.com/yangshun/tech-interview-handbook/blob/main/LICENSE) · [CONTRIBUTING.md](https://github.com/yangshun/tech-interview-handbook/blob/main/CONTRIBUTING.md) · [sidebars.js](https://github.com/yangshun/tech-interview-handbook/blob/main/apps/website/sidebars.js) · [workbook.js](https://github.com/yangshun/tech-interview-handbook/blob/main/apps/website/src/data/workbook.js) · [algorithmTopics.js](https://github.com/yangshun/tech-interview-handbook/blob/main/apps/website/src/data/algorithmTopics.js) · [QuestionGroups.json](https://github.com/yangshun/tech-interview-handbook/blob/main/apps/website/contents/_components/QuestionGroups.json) · [affiliateLinks.js](https://github.com/yangshun/tech-interview-handbook/blob/main/apps/website/src/data/affiliateLinks.js)
- 웹사이트: [Tech Interview Handbook](https://www.techinterviewhandbook.org/) · [Software Engineer interviews: Everything you need to prepare](https://www.techinterviewhandbook.org/software-engineering-interview-guide/) · [Coding interview study plan](https://www.techinterviewhandbook.org/coding-interview-study-plan/) · [Algorithms study cheatsheet](https://www.techinterviewhandbook.org/algorithms/study-cheatsheet/) · [Best practice questions](https://www.techinterviewhandbook.org/best-practice-questions/) · [Grind 75](https://www.techinterviewhandbook.org/grind75/) · [Resume](https://www.techinterviewhandbook.org/resume/) · [Behavioral interview questions](https://www.techinterviewhandbook.org/behavioral-interview-questions/) · [System design](https://www.techinterviewhandbook.org/system-design/) · [Understanding compensation](https://www.techinterviewhandbook.org/understanding-compensation/)
- Blind 75 원문: [New Year Gift - Curated List of Top 75 LeetCode Questions to Save Your Time (Blind, 2018-12-30)](https://www.teamblind.com/post/New-Year-Gift---Curated-List-of-Top-75-LeetCode-Questions-to-Save-Your-Time-OaM1orEU)
- 자매·관련 저장소: [Front End Interview Handbook](https://www.frontendinterviewhandbook.com) · [yangshun/front-end-interview-handbook](https://github.com/yangshun/front-end-interview-handbook) · [yangshun/lago](https://github.com/yangshun/lago) · [GreatFrontEnd](https://www.greatfrontend.com/)
- 이슈·PR: [이슈 #628 (행동 면접 질문 29개)](https://github.com/yangshun/tech-interview-handbook/issues/628) · [이슈 #148 (다른 언어 버전)](https://github.com/yangshun/tech-interview-handbook/issues/148) · [이슈 #275 (Grind 75 기능 요청)](https://github.com/yangshun/tech-interview-handbook/issues/275) · [이슈 #683 (Grind 75 다크 모드)](https://github.com/yangshun/tech-interview-handbook/issues/683) · [이슈 #727 (로그인 불가)](https://github.com/yangshun/tech-interview-handbook/issues/727) · [이슈 #765 (가입 불가)](https://github.com/yangshun/tech-interview-handbook/issues/765) · [PR #786 (제휴 링크 sponsored 표시)](https://github.com/yangshun/tech-interview-handbook/pull/786) · [PR #790 (파트너 박스)](https://github.com/yangshun/tech-interview-handbook/pull/790)
- 관련 글: [ByteByteGoHq/system-design-101 — 도식 400장·15개 카테고리로 복잡한 시스템을 설명하는 면접·입문용 시각 가이드](/bytebytego-system-design-101-visual-guides/) · [donnemartin/system-design-primer — 시스템 설계 주제 15개·문제 풀이 14개·Anki 56장을 담은 교과서형 면접 가이드](/system-design-primer-interview-guide/) · [karanpratapsingh/system-design — 5개 챕터·56개 토픽·실전 설계 5편으로 정독하는 시스템 설계 코스](/karanpratapsingh-system-design-course/) · [오픈소스 추천 카테고리](/category/github-picks/)

> 기준: 저장소 메타데이터(별 144,194 · 포크 16,916 · 구독자 2,226 · `open_issues_count` 40 = 열린 이슈 40 + 열린 PR 0 · 이슈 누적 135(열린 40·닫힌 95) · PR 누적 592(병합 497·닫힘 95·열린 0) · 기여자 REST API 177명(익명 포함 188명) · 커밋 1,354개 · 생성 2016-07-05 14:00 KST · 최신 커밋 `4c5bbfa` 2026-12-29 17:39 KST · `pushed_at` 2026-12-29 17:39 KST · 기본 브랜치 `main` · 브랜치 8개 · 릴리스 0개 · 태그 1개(`legacy`) · 저장소 크기 49,429 KB · 작업 트리 737개 파일·약 26 MB · 언어 TypeScript 1,048,393 bytes·JavaScript 171,940·CSS 72,784·Python 20,569·HTML 3,847 · MIT · 주제 10개 · Discussions 있음 · 조회 2026-12-30 07:26 KST GitHub API 기준). 내용 규모는 같은 날 클론한 `main`(커밋 `4c5bbfa`)을 직접 집계한 값입니다(가이드 46편 5,657줄·52,958단어·369,449 bytes · `contents` 마크다운 50개 5,850줄·54,254단어·377,921 bytes · 챕터 8개 · 알고리즘 토픽 18개(46시간, High 6·Mid 8·Low 4) · Essential 41·Recommended 91 = 연습 링크 132개 · 최다 연습 링크 Tree 15·Graph 14·Dynamic programming 12·Stack 11 · 모범 문제 61개(필수 50·선택 11) · Grind 75 75문항(Easy 23·Medium 43·Hard 9·15개 주제·1,935분) · 행동 면접 질문 116개(공통 29 + 기업 11곳 87) · 워크북 45가이드·과제 135개·프롬프트 45세트 · 외부 링크 551개(제휴 62개·8개 도메인·`http://` 5개) · 코드 블록 19개 · 블로그 13편 · 연도별 커밋 2017년 129·2018년 31·2019년 79·2020년 37·2021년 140·2022년 819·2023년 42·2024년 23·2025년 19·2026년 35). 대표 이미지는 이 글을 위해 새로 생성한 AI 개념 일러스트(1344×756, 텍스트·로고 없음)입니다.
