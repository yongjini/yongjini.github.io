---
layout: post
title: "[오픈소스 추천] TecharoHQ/anubis — AI 크롤러의 '영혼의 무게'를 저울에 올리는 Go 리버스 프록시 방화벽 (★ 25,449 · MIT · v1.29.1)"
description: "AI 크롤러가 몰려오는 사이트 앞에서 요청마다 무게를 매기고 작업증명(PoW) 챌린지로 거르는 Go 리버스 프록시 방화벽 Anubis. 기본 정책·허용 크롤러·Ed25519 JWT 쿠키·데이터셋 오염(허니팟) 구조와 공식 v1.29.1 바이너리 실측, 우회 가능성·운영 주의점까지 정리합니다."
date: 2027-01-02 13:00:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "Anubis", "AI크롤러", "프루프오브워크", "WAF", "Go"]
image:
  path: /images/anubis-2027-01-02.png
  alt: "TecharoHQ/anubis 대표 이미지 — 크림색 배경의 파스텔 톤 아이소메트릭 일러스트. 브라우저 창 모양의 작은 웹사이트 입구를 짙은 갈색 털에 큰 귀를 가진 귀여운 강아지 수문장(재칼)이 빛나는 방패와 황금 저울을 들고 지키고 있습니다. 저울에는 빛나는 작은 구슬과 흰 깃털이 올려져 있고, 입구 앞에서는 회색 크롤러 로봇 무리가 분홍·라벤더빛 반투명 장벽에 튕겨 나가고, 옆의 작은 개찰구에서는 숫자 퍼즐 카드를 든 로봇 하나가 통과하고 있습니다. 성문 안쪽으로는 웃는 브라우저 창 캐릭터들과 주황색 RSS 아이콘이 초록 체크 배지와 함께 걸어 들어가고, 배경에는 파스텔 구름과 반짝임이 떠 있습니다(텍스트·로고 없음)"
permalink: /techarohq-anubis-ai-crawler-firewall/
---

AI 크롤러가 뉴스 사이트와 위키, Git 저장소를 시간당 수만 번씩 두드리는 일은 이제 특별한 사건이 아닙니다. 사람이 읽으러 오는 페이지보다 **데이터를 긁어 가는 요청이 더 많은** 사이트가 늘었고, 작은 커뮤니티가 서버비를 감당하지 못해 문을 닫는 일도 생겼습니다. [TecharoHQ/anubis](https://github.com/TecharoHQ/anubis)(이하 Anubis)는 그 문 앞에 세우는 **리버스 프록시형 웹 AI 방화벽**입니다. 저장소 한 줄 설명은 이렇습니다 — **"Weighs the soul of incoming HTTP requests to stop AI crawlers"**(들어오는 HTTP 요청의 영혼을 달아 AI 크롤러를 막는다).

이름은 고대 이집트 신화에서 심장을 깃털과 저울에 달아 판정하던 신 **아누비스**에서 왔습니다. README 첫 문장은 이렇게 정의합니다 — **"Anubis is a Web AI Firewall Utility that weighs the soul of your connection using one or more challenges in order to protect upstream resources from scraper bots."** 요약하면 **"요청마다 가중치를 매겨 수상한 클라이언트에만 계산 문제(또는 대기)를 내고, 통과한 요청만 뒤 서비스로 흘려보내는 단일 Go 바이너리"** 입니다. 어제 다룬 [colombo-77/Trapman](/colombo-77-trapman-ai-honeypot-maze/)이 **AI 공격자를 가짜 회사 미로에 가두는** 쪽이라면, Anubis는 **AI 크롤러가 아예 문을 두드리지 못하게 입구에서 거르는** 쪽입니다. 같은 날 다룬 [nolabs-ai/nono](/nolabs-ai-nono-agent-runtime-sandbox/)가 내 머신에서 도는 에이전트를 가두는 도구라면, Anubis는 내 서버로 오는 에이전트를 상대합니다.

저장소는 **2025-03-18 02:35 KST**에 만들어졌고, 이 글을 쓰는 **2027-01-02 13:05 KST** 기준 별(★) **25,449개** · 포크 **886개** · 주 언어 **Go** · 라이선스 **MIT** · 최신 안정 릴리스 **`v1.29.1`** 입니다. 이 글에서는 GitHub API로 메타데이터·이슈·PR·릴리스·기여자·보안 권고를 조회하고, 저장소를 클론(`main` `f80b059`)해 README·`docs/`(63개 문서)·정책 파일(`data/botPolicies.yaml` 295줄)·소스를 읽었으며, **공식 `anubis-1.29.1-linux-amd64.tar.gz`를 내려받아(체크섬 일치 확인) 로컬 백엔드 앞에 실제로 띄워** UA 필터링·PoW 챌린지 발급·풀이·쿠키 통과·허니팟 응답을 직접 실측한 내용을 정리합니다.

> **이미지 안내**: 맨 위 대표 이미지는 이 글을 위해 새로 만든 AI 개념 일러스트(1344×756, 텍스트·로고 없음)입니다. 실제 화면이나 저장소 로고가 아닙니다. 저장소의 실제 마스코트는 README의 `web/static/img/happy.webp`(CELPHASE 디자인)와 문서 사이트 [anubis.techaro.lol](https://anubis.techaro.lol/)에서 볼 수 있습니다.

> **검증 범위 안내**: 2027-01-02 13:03~13:08 KST에 GitHub API(`repos/TecharoHQ/anubis`, releases, tags, languages, contributors, commits, branches, security-advisories, Search API, GraphQL)를 조회했고, 저장소를 클론(`main` `f80b059`)해 소스·문서·기본 정책을 읽었습니다. 실측은 이 작업 환경(Linux 6.12.123 x86_64, Python 3.12.16, curl 8.14.1)에서 **공식 `anubis-1.29.1-linux-amd64.tar.gz`(25,036,997 B)를 내려받아 릴리스의 `DIGEST.sha256`과 SHA-256 일치를 확인한 뒤 바이너리(47,300,768 B)를 직접 실행**한 것입니다. 실제 브라우저의 JS PoW 완주·헤드리스 브라우저 우회 시도·Nginx/CDN 연동·TLS·대규모 트래픽·WASM/Soteria 챌린지·GeoIP·컨테이너/패키지 설치는 **미실측**입니다. 수치는 모두 조회 시점 스냅샷입니다.

## 3줄 핵심 요약

- **AI 크롤러 앞을 막는 Go 리버스 프록시 방화벽**: ★ **25,449** · 포크 **886** · 구독자 **97** · `open_issues_count` **445** = **열린 이슈 345 + 열린 PR 100** · 라이선스 **MIT** · 최신 **`v1.29.1`**(2026-12-21 07:34 KST) · 주 언어 **Go 약 83.2%** · 릴리스 **56개**(안정 30·프리릴리스 26) · 태그 **60개** · `main` 커밋 **992개** · 기여자 **204명** · 저장소 생성 **2025-03-18**. Nginx·Caddy 같은 리버스 프록시 뒤, 앱 앞에 **서비스마다 하나씩** 세우고, 요청마다 **가중치(weight)** 를 매겨 임계값을 넘으면 **SHA-256 작업증명(Web Worker 멀티스레드)** 이나 **Meta Refresh·Preact·WebAssembly(argon2id/hashx/sha256)** 챌린지를 냅니다. 통과하면 **Ed25519 서명 JWT 쿠키**(기본 7일, 발급 IP에 묶임)를 주고, 통과한 요청에만 `X-Anubis-Rule` 같은 판정 헤더를 붙여 뒤로 넘깁니다.
- **기본 정책만으로도 꽤 공격적이다 — 그래서 허용 목록이 생명**: 기본 `botPolicies.yaml`은 **AI/LLM 관련 UA 정규식 토큰 62개**(`ai.robots.txt` 기반 52개 + AI 클라이언트 4 + AI 검색 4 + 학습 2: `GPTBot`·`ClaudeBot`)를 `DENY`하고, `HeadlessChrome`·`HeadlessChromium`·`lightpanda`·`hyperbrowser`·UA 없음·도메인 프론팅을 막으며, 검색엔진·아카이브 **13개 크롤러**(Google·Apple·Bing·DuckDuckGo·Qwant·Internet Archive·Kagi·Marginalia·Mojeek·CommonCrawl·Wikimedia Citoid·Yandex·Arquivo.pt)는 **UA와 IP 대역을 함께 검증**해 `ALLOW`합니다. `/.well-known/*`·`favicon`·`robots.txt`·`sitemap.xml`은 통과시키지만 **RSS/피드 경로(`/feed.xml`·`.rss`·`.atom`)는 기본 면제가 아니고**, 문서도 "Anubis는 다소 핵 반응(nuclear response)이라 좋은 봇에게도 피해를 줄 수 있다"고 스스로 밝힙니다.
- **실측으로 확인한 것과 확인 못 한 것**: 공식 `v1.29.1` 바이너리를 로컬 백엔드 앞에 띄우니 ① **리버스 프록시가 `X-Real-IP`를 안 넣으면 500 "misconfigured"로 멈춘 채(fail-closed) 아무것도 통과시키지 않았고** ② `curl` UA는 backend로 그대로 통과, `Chrome` UA는 `fast` 난이도 2 챌린지(200, gzip), `GPTBot`·`ClaudeBot`·UA 없음·`HeadlessChrome`은 **HTTP 200 DENY 페이지**("Access Denied: error code 26301432c34cf028") ③ **챌린지를 Python으로 풀어(289회 해시, 0.27 ms) cookie-verification 쿠키와 함께 `pass-challenge`에 보내니 302 + 462자 EdDSA JWT 쿠키가 발급되고, 다음 요청이 백엔드까지 200으로 통과**했습니다. 같은 쿠키도 **X-Real-IP가 다르면 다시 챌린지**, UA만 바꾸면 통과했습니다. 상주 메모리는 약 **42 MB**, 통과 프록시 왕복은 루프백 평균 **1.92 ms**였습니다. 공개 보안 권고는 **6건**(최신 2026-10-07)이고 `SECURITY.md`는 **최근 두 마이너 버전만 지원**한다고 밝혀 최신 버전 유지가 중요합니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [TecharoHQ/anubis](https://github.com/TecharoHQ/anubis) · 기본 브랜치 `main` · **2025-03-18 02:35 KST**(UTC 03-17 17:35) 생성 · 조직 [TecharoHQ](https://github.com/TecharoHQ) · 홈페이지 [anubis.techaro.lol](https://anubis.techaro.lol/) · GitHub 주제 **2개**(`defense`·`security`) · 저장소 크기 **31,405 KB**(약 30.7 MiB) · Discussions **244** · Wiki 있음 |
| 별 · 포크 · 이슈 | ★ **25,449** · 포크 **886** · 구독자 **97** · `open_issues_count` **445** = **열린 이슈 345 + 열린 PR 100** · 누적 이슈 **799**(닫힘 454) · 누적 PR **1,109**(머지 810·열림 100·닫힘 미머지 199) · **공개 보안 권고 6건** — 2027-01-02 13:05 KST GitHub API·Search API·GraphQL 조회 |
| 릴리스 · 커밋 | 릴리스 **56개**(안정 **30**·프리릴리스 **26**) · 태그 **60개** · 최신 **`v1.29.1`** "Y'mhitra Rhul: Echo 1"(2026-12-21 07:34 KST, Go 1.27.5 리빌드) · 직전 `v1.29.0` 2026-12-11 · `v1.28.2` 2026-10-23 · `v1.28.1` 2026-10-09 · `v1.27.0` 2026-08-09 · `v1.26.0` 2026-07-24 · `v1.25.0` 2026-02-19 · `main` 커밋 **992개** · 브랜치 **409개** · 최신 `main` 커밋 **`f80b059`**("Update main.go (#2215)", 2027-01-02 10:11 KST) · `pushed_at` 2027-01-02 10:11 KST · 최신 릴리스 자산 **33개**(linux amd64 tar.gz 25,036,997 B · deb/rpm/sysext · FreeBSD/NetBSD/Windows · 소스 2종 · `DIGEST.b2sum`·`sha256`·`sha512` 및 `.asc` · GPG 키) |
| 기여자 | REST API 기여자 **204명**(봇 포함, 기여 수 합계 986): `Xe` **504(51.1%)** · `dependabot[bot]` 99 · `JasonLovesDoggo` 59 · `lotharsm` 12 · `Earl0fPudding` 12 · `SlyEcho` 11 · `jvoisin` 10 · `Dryusdan` 9 · `p-linnane` 7 · `dchandekstark` 7 · `dwhitemv25` 5 · `hyperdefined` 5 · `dennis1248` 4 · `tdgroot` 4 · `turtlegarden` 4 외 · 2커밋 이상 **54명**, 1커밋 **150명** |
| 언어 · 라이선스 | **Go 83.2%**(1,000,921 B) · TypeScript 4.6%(55,021 B) · Shell 4.1%(48,921 B) · JavaScript 3.5%(42,222 B) · Rust 3.0%(35,615 B, WASM PoW) · templ 1.0%(11,570 B) · CSS·Python·Dockerfile·Makefile·HTML·HCL·BitBake·Ruby·WebAssembly 소합계, 전체 약 **1.20 MB** · **MIT**(`LICENSE` 1,067 B) · `SECURITY.md`(security@techaro.lol, 최근 두 마이너 지원) · Go 모듈 `go 1.27.5` |
| 소스 규모 | `.go` **254개 파일 · 37,881줄**(그중 테스트 `*_test.go` **118개 파일**, 비테스트 136개 17,693줄 → 테스트 코드가 약 53%) · 문서 `docs/docs/` **63개** `.mdx`/`.md` · GitHub Actions 워크플로 **20개**(`go.yml`·`golangci-lint.yml`·`smoke-tests.yml`·`docker.yml`·`docs-deploy.yml`·`zizmor.yml`·`gubal.yml` 등) |
| 요구 사양 | Go 정적 바이너리 1개(**47,300,768 B**, 리눅스 amd64) · 보조 바이너리 `anubis-robots2policy`(29,462,688 B) · Docker 이미지 `ghcr.io/techarohq/anubis`(UID/GID 1000) · 문서 추정 "동시 접속이 많아도 128 MiB RAM이면 충분할 수 있다" · 루트 불필요 · **리버스 프록시가 `X-Real-IP`를 넘겨줘야 함**(또는 `USE_REMOTE_ADDRESS=true`) |
| 만든 사람 | **Xe Iaso**([@Xe](https://github.com/Xe), Techaro) · README에 Diamond 후원사 Raptor Computing Systems·Databento·Spur·Synthient, Gold 후원사 Gitea·Uvensys·Prolocation 등 **후원사 로고 18개** · 상용 언브랜드 버전 [BotStopper](https://github.com/TecharoHQ/botstopper)(GitHub Sponsors 월 $50 티어 이상 또는 sales@techaro.lol) |

> **숫자 이야기 1 — 656일 동안 별 25,449개, 하루 평균 약 38.8개**: 저장소는 2025-03-18에 만들어져 조회 시점까지 **656일**입니다. 하루 평균 별 **약 38.8개**, 포크/별 비율은 **3.5%**(886/25,449)로 별만 누르는 비율이 높은 편이고, 구독자 97명이 릴리스를 지켜봅니다. 이 프로젝트는 등장하자마자 커뮤니티 반응이 몰린 유형이라기보다, "AI 크롤러 때문에 사이트가 죽는다"는 논의가 커진 2025년 봄에 맞춰 등장해 **1년 9개월 동안 꾸준히 쓰이며 자리를 잡은** 케이스입니다. GitHub 공식 문서의 알려진 사용처 목록에는 **Codeberg·gitlab.freedesktop.org·gitlab.gnome.org·wiki.archlinux.org·gitea.com·bugs.winehq.org·hosted.weblate.org·hydra.nixos.org·openwrt.org·svnweb.freebsd.org·source.puri.sm·ebird.org** 등 79개 URL(최상위 41·하위 38)이 올라 있습니다.

> **숫자 이야기 2 — `open_issues_count` 445는 이슈 345 + PR 100이다**: GitHub은 PR도 이슈로 셉니다. 나눠 세면 **열린 이슈 345개·열린 PR 100개**이고, 누적은 이슈 **799개**(닫힘 454) · PR **1,109개**(머지 810)입니다. Discussions도 **244개** 열려 있습니다. 이슈 345·PR 100은 **활발함**이자 **검토 적체**라는 양면을 보여 줍니다. 2027-01-02 10:11 KST에도 `main`에 커밋이 들어왔고(`#2215`), 최신 릴리스 자산의 리눅스 amd64 tar.gz는 내려받기 **847회**를 기록하고 있었습니다.

> **숫자 이야기 3 — 릴리스 56개 중 안정 30개, 2026년에는 2월과 7월 사이 5개월 공백이 있었다**: 2025년에는 `v1.12.1`(3-19)부터 `v1.24.0`(12-24)까지 거의 매달 안정 릴리스를 냈습니다. 2026년은 `v1.25.0`(2-19) 이후 **7월 말까지 안정 릴리스가 없다가**, `v1.26.0`(7-24) → `v1.26.1`·`v1.26.2`(7-27) → `v1.27.0`(8-09) → `v1.28.1`(10-09) → `v1.28.2`(10-23) → `v1.29.0`(12-11) → `v1.29.1`(12-21)로 다시 이어졌습니다. 프리릴리스(`-pre1`~`-pre4`)가 **26개**로 안정판보다 많을 만큼 자주 실험하고, `v1.28.0`(10-09 KST)은 **WebAssembly PoW(argon2id·hashx·sha256)** 를 넣었지만 기본은 꺼 두었고, `v1.29.0`은 **GPG 키(`6E0A732DA389BD84A94671A950DECCC1CAFDD9B6`)로 체크섬 파일(`DIGEST.*`)을 서명**하는 방식으로 바뀌었으며, 직전 버전의 "엄격한 세션 바인딩" 패치를 문제가 많아 되돌렸습니다. 릴리스 노트를 읽지 않고 올리면 동작이 달라질 수 있는 프로젝트입니다.

> **숫자 이야기 4 — 기여자 204명, 소유자 1명이 기여의 51.1%**: `Xe`가 기여 수 986개 중 **504개(51.1%)** 를 썼고, `dependabot[bot]` 99개(10.0%), `JasonLovesDoggo` 59개(6.0%)가 뒤를 잇습니다. 2커밋 이상 남긴 사람은 54명, 1커밋만 남긴 사람은 150명입니다. **보안 권고 6건**을 시간순으로 보면 `2025-03-22` "예제 RSS 리더 규칙이 Rails 같은 프레임워크를 보호할 때 표적 우회를 허용"(v1.14.2 수정)부터 `2026-10-07` "PTR 레코드 여러 개로 `verifyFCrDNS` 정책 우회"(1.28.0-pre3 수정)까지, **자기 경계를 계속 뚫어 보며 고쳐 온 기록**이 공개돼 있습니다. 이 점은 아래 "주의사항"에서 다시 다룹니다.

> **숫자 이야기 5 — Go 코드의 53%가 테스트, 문서는 63개**: `.go` 254개 파일 37,881줄 중 테스트 파일 118개가 약 20,188줄(53%)이고, 비테스트 코드는 136개 파일 17,693줄입니다. 언어 비중은 Go 83.2%이지만, WASM PoW에 쓰는 Rust 3.0%, 챌린지 UI와 Web Worker를 담당하는 TypeScript 4.6%·JavaScript 3.5%, 배포 스크립트 Shell 4.1%가 함께 있습니다. 문서 폴더에는 설치·정책·임계값·챌린지·허니팟·Nginx/Caddy/Traefik/HAProxy/Kubernetes 환경별 설정·고장 난 브라우저 확장 목록·알려진 사용처까지 63개 문서가 있고, 정책 파일 하나(`data/botPolicies.yaml`)가 **295줄** 주석 포함 YAML로 기본 동작을 설명합니다.

## 프로젝트 소개 — "차단"보다 "무게 재기"에 가깝다

Anubis는 스스로를 **"Web AI Firewall Utility"** 라고 부릅니다. 방화벽이지만 첫 번째 도구는 IP 차단이나 캡차 이미지가 아니라 **요청마다 점수를 매겨 수상한 것에만 계산 문제를 내는 것**입니다. README의 표현을 그대로 옮기면 이렇습니다.

- **"This program is designed to help protect the small internet from the endless storm of requests that flood in from AI companies."** (AI 기업들이 몰아치는 끝없는 요청 폭풍에서 작은 인터넷을 지키려고 만들었다)
- **"Anubis is a bit of a nuclear response. This will result in your website being blocked from smaller scrapers and may inhibit 'good bots' like the Internet Archive. You can configure bot policy definitions to explicitly allowlist them..."** (다소 핵 반응이다. 작은 스크래퍼도 막히고 Internet Archive 같은 '좋은 봇'도 걸릴 수 있으니 허용 목록을 직접 설정하라)
- **"In most cases, you should not need this and can probably get by using Cloudflare to protect a given origin. However, for circumstances where you can't or won't use Cloudflare, Anubis is there for you."** (대부분은 Cloudflare로 충분하다. Cloudflare를 못 쓰거나 쓰지 않으려는 경우를 위해 있다)

즉 **"Cloudflare 같은 CDN을 쓸 수 없는 작은 사이트에서, AI 크롤러에게만 비용을 부과해 스스로 물러나게 하는"** 것이 설계 목표입니다. 실제로 프로젝트의 배포 문서는 Anubis를 **리버스 프록시(Nginx·Caddy·Traefik·HAProxy)와 백엔드 앱 사이에 넣는 필터 프록시**로 그립니다. 서비스마다 인스턴스 하나를 두는 것을 전제로 하고, HTTP `Host` 헤더는 신경 쓰지 않으므로 한 인스턴스가 여러 사이트를 맡을 수도 있습니다.

### 무엇을 막고, 무엇을 막지 않는가

문서와 기본 정책이 밝힌 범위는 이렇습니다.

**막는 것(기본 정책 기준)**

- **이름을 밝힌 AI·LLM 크롤러**: `GPTBot`·`ClaudeBot`·`OAI-SearchBot`·`Claude-SearchBot`·`PerplexityBot`·`ChatGPT-User`·`Claude-User`·`MistralAI-User`·`Perplexity-User`·`meta-webindexer`·`Amazonbot`·`Bytespider`·`GoogleOther`·`Google-CloudVertexBot`·`PetalBot` 등 **UA 정규식 토큰 62개**를 `DENY`
- **헤드리스 브라우저의 표식**: `HeadlessChrome`·`HeadlessChromium`·`lightpanda`(UA 또는 `Sec-Ch-Ua` 헤더)·`hyperbrowser`
- **규칙 위반 클라이언트**: `User-Agent`가 비어 있는 요청, `X-Tls-Sni-Name` 헤더가 `Host`와 다른 **도메인 프론팅**, Cloudflare Workers(`CF-Worker` 헤더), xAI 크롤러, 브라질의 공격적 스크래퍼, GitHub `US-Artificial-Intelligence/scraper` 등
- **브라우저처럼 보이는 일반 클라이언트**: `Mozilla|Opera`가 UA에 있으면 **가중치 +10** → 임계값 `moderate-suspicion` → **`fast` 난이도 2 PoW 챌린지**

**막지 않는 것(문서가 직접 밝힌 한계)**

- **UA를 속이는 봇**: `DENY`는 이름을 정직하게 밝히는 크롤러에게만 통합니다. UA를 바꾸면 그것은 챌린지 대상이 될 뿐입니다(실측에서 `Googlebot` UA를 사칭한 요청이 챌린지를 받았습니다). 실질적인 비용은 **작업증명 계산**에서 나옵니다.
- **PoW를 풀 수 있는 헤드리스 브라우저**: 프로젝트의 설계 문서는 PoW를 이렇게 설명합니다 — **"Ultimately, this is a hack whose real purpose is to give a 'good enough' placeholder solution so that more time can be spent on fingerprinting and identifying headless browsers"**(궁극적으로 이건 최신 브라우저를 가려내는 지문 채취가 자리 잡을 때까지 쓰는 '그럭저럭 괜찮은' 임시방편이다). `metarefresh` 문서도 **"요즘 스크래퍼 상당수는 헤드리스 구글 크롬을 쓴다"** 고 적습니다.
- **데이터셋을 이미 긁어 간 뒤의 일**: 이미 학습된 데이터나, 정상 사용자 한 명이 브라우저로 한 번 통과한 쿠키를 공유·재사용하는 경우까지 막지는 못합니다(쿠키의 IP 바인딩이 일부 방어).
- **CDN 캐시·분산 캐시**: Anubis는 오리진 앞의 필터이고, 챌린지 페이지에는 `Cache-Control: no-store`를 붙입니다(실측). CDN 설정과의 상호작용은 운영자 몫입니다.

## 어떻게 동작하나 — 가중치 → 임계값 → 챌린지 → 쿠키

Anubis의 동작은 네 단계로 요약됩니다. **① 규칙으로 요청에 무게를 매기고 → ② 무게에 따라 행동(허용·거절·챌린지)을 정하고 → ③ 챌린지를 풀면 서명 쿠키를 주고 → ④ 쿠키가 유효하면 백엔드로 넘긴다.**

### 1) 정책 파일 — 규칙과 행동 4가지

정책은 YAML 또는 JSON(`v1.17.0+`)이고 기본값은 `data/botPolicies.yaml`입니다. 규칙이 반환하는 행동은 네 가지입니다.

| 행동 | 효과 |
| :--- | :--- |
| `ALLOW` | 이후 검사를 건너뛰고 백엔드로 보냄 |
| `DENY` | 거절하되, 스크래퍼가 **성공으로 착각하도록** HTTP 200과 오류 페이지를 돌려줌 |
| `CHALLENGE` | 챌린지 페이지를 보여 주거나 챌린지 통과 여부를 검사 |
| `WEIGH` | 요청의 가중치(weight)를 더하거나 뺌 |

규칙은 **경로(`path_regex`)·User-Agent(`user_agent_regex`)·헤더(`headers_regex`)·CEL 표현식(`expression`)** 으로 매칭하고, `remote_addresses`(IP 대역), `geoip.countries`, `asns`, `load_1m` 같은 조건도 붙일 수 있습니다. 예를 들어 기본 정책은 이렇게 생겼습니다.

```yaml
bots:
  - name: cloudflare-workers
    headers_regex:
      CF-Worker: .*
    action: DENY
  - name: keep-internet-working      # /.well-known/*, favicon, robots.txt, sitemap.xml
    path_regex: ^/robots\.txt$
    action: ALLOW
  - name: generic-browser            # 브라우저처럼 보이면 +10
    user_agent_regex: >-
      Mozilla|Opera
    action: WEIGH
    weight:
      adjust: 10
```

**중요한 기본값은 "기본 허용(implicit allow)"** 입니다. 어떤 규칙에도 걸리지 않은 요청은 그대로 통과합니다. 문서 `default-allow-behavior`는 "Anubis는 기존 인프라에 최대한 끼어들지 않도록 설계됐고, `DENY`·`CHALLENGE` 규칙에 걸린 요청만 막거나 챌린지한다"고 못 박습니다. 즉 **무엇을 막을지는 운영자가 정책 파일에 적은 만큼만** 막힙니다.

백엔드로 넘어가는 요청에는 판정 결과가 헤더로 붙습니다(실측). `X-Anubis-Rule: threshold/minimal-suspicion`, `X-Anubis-Action: ALLOW`, 그리고 `X-Real-IP`(원 클라이언트 IP)입니다. 문서에는 `X-Anubis-Status`도 소개돼 있어, 뒤 서비스가 이 헤더로 위험 점수를 계산할 수 있습니다.

### 2) 가중치와 임계값 — 브라우저처럼 보이면 난이도 2

기본 정책의 임계값은 다섯 단계입니다.

| 이름 | 조건 | 행동 | 챌린지 |
| :--- | :--- | :--- | :--- |
| `minimal-suspicion` | `weight <= 0` | ALLOW | — |
| `mild-suspicion` | `0 < weight < 10` | CHALLENGE | `metarefresh`, difficulty 1(1초 대기) |
| `moderate-suspicion` | `10 <= weight < 20` | CHALLENGE | `fast`, difficulty 2 |
| `mild-proof-of-work` | `20 <= weight < 30` | CHALLENGE | `fast`, difficulty 4 |
| `extreme-suspicion` | `weight >= 30` | CHALLENGE | `fast`, difficulty 6 |

일반 브라우저 UA는 `generic-browser` 규칙으로 +10을 받아 **`fast` 난이도 2**가 됩니다. "difficulty"는 SHA-256 해시의 **앞자리 0의 개수(16진수 니블)** 입니다. 난이도 2면 평균 **256회**, 4면 **65,536회**, 6이면 **약 1,677만 회** 해시가 필요합니다. 기본값 2는 데스크톱 브라우저에서 수백 ms 이내지만, 정책으로 4나 6을 주면 체감이 확 달라집니다. 문서도 "가중치는 아직 실험적이며 5 단위로 조정하라"고 안내합니다.

기본 정책에는 GeoIP 국가(`BR`·`CN`) +10, ASN(Cloudflare·Huawei Cloud·Alibaba Cloud) +10 같은 가중치 규칙도 들어 있지만, **GeoIP 데이터베이스를 설정하지 않으면 시작할 때 경고만 내고 무시**합니다(실측 로그에서 확인).

### 3) 챌린지 6종 — JS 해시부터 WebAssembly, Meta Refresh까지

| 방식 | 원리 | 기본 사용 |
| :--- | :--- | :--- |
| `fast` | SHA-256을 **Web Worker 멀티스레드**로 계산(Chrome/Edge는 WebCrypto, Firefox는 JS 구현) | 기본 임계값의 주력. 실측 브라우저 UA에 `fast`·2 발급 |
| `slow` | 단순 단일 스레드 SHA-256 | 레거시 호환용 |
| `preact` | Preact 기반의 아주 가벼운 JS 실행 증명 | 문서는 "대부분 클라이언트의 기본 챌린지"라고 적지만, 기본 정책 임계값은 `fast`를 지정 |
| `metarefresh` | JS 없이 지정한 초만큼 기다렸다 새로고침 | 가중치 1~9에서 사용. 문서는 "아직 테스트 중이고 헤드리스 크롬 스크래퍼에 오탐이 높아 기본 활성화 안 함"이라고 밝힘 |
| `wasm` | Rust로 작성해 WASM으로 컴파일한 **argon2id**(메모리 하드)·**hashx**(ASIC/GPU 내성)·**sha256** | `v1.28.0`에서 추가, **기본 비활성**. 난이도는 비트 단위(예: `fast` 2 ≈ `sha256` 8·`hashx` 7·`argon2id` 2) |
| `soteria` | WASM **SIMD**로 합성 프로그램 4개를 동시에 계산. 모바일 UA에는 난이도를 크게 낮춰 줌 | **BotStopper(상용) 전용 실험 기능** |

`wasm` 챌린지는 브라우저가 WebAssembly를 끄면 JS 구현(`wasm2js`)으로 떨어지는데, 그 경우 JIT도 함께 꺼져 있어 더 느려진다고 문서가 경고합니다. `v1.29.0`에서는 WASM 호환용 `mvp` 티어를 추가하고, `sha256` 챌린지를 `simd128`로 4개 동시 계산해 체감 속도를 2~3배 올렸습니다.

### 4) 통과 증명 — Ed25519 JWT 쿠키, 기본 7일, IP에 묶임

챌린지 페이지에는 `anubis_challenge` JSON이 박혀 있고, 브라우저의 `main.mjs`가 Web Worker로 해시를 찾아 `/.within.website/x/cmd/anubis/api/pass-challenge`에 `id`·`response`(해시)·`nonce`·`redir`·`elapsedTime`을 보냅니다. 서버는 해시 한 번으로 검증하고 **Ed25519로 서명한 JWT 쿠키**를 줍니다. 실측에서 디코딩한 클레임은 이렇습니다.

| 클레임 | 실측 값(예) | 의미 |
| :--- | :--- | :--- |
| `action` | `CHALLENGE` | 어떤 행동을 거쳐 발급됐는지 |
| `challenge` | `01a2d492-e2c2-7809-…` | 챌린지 ID(UUIDv7) |
| `method` | `fast` | 챌린지 방식 |
| `policyRule` | `8a70f4a00fe5d250` | 매칭된 규칙 해시 |
| `restriction` | `631f0814…`(64자) | **`X-Real-IP` 값의 해시** — 다른 IP에서 쓰면 무효 |
| `iat` / `nbf` / `exp` | 발급 시각 / 1분 전 / **7일 뒤** | `COOKIE_EXPIRATION_TIME` 기본 168h |

쿠키 이름은 기본 `techaro.lol-anubis-auth-<8자 접미사>`이고, 접미사는 쿠키 설정에서 계산됩니다(`DYNAMIC_COOKIE_SUFFIX=true` 기본, `v1.27.0`에서 무한 루프를 막으려 도입). 실측 환경에서는 `-a9d36a45`가 붙었습니다. 속성은 `Path=/; Max-Age=604800; SameSite=Lax; Partitioned`(HTTPS에서는 `Secure`, 기본 `COOKIE_PARTITIONED=true`)였고, 챌린지 발급 시 함께 주는 **`techaro.lol-anubis-cookie-verification-<접미사>` 쿠키**(Max-Age 1800)가 `pass-challenge` 호출에 없으면 "쿠키가 꺼져 있다"는 오류로 거절합니다.

여기서 주의할 점은 **바인딩 범위**입니다. 기본 `JWT_RESTRICTION_HEADER`는 `X-Real-IP`라서 **IP가 바뀌면 쿠키가 무효**지만(실측), **User-Agent는 검사하지 않아** 같은 IP에서 다른 UA로 쿠키를 보내도 통과했습니다(실측).

### 5) 기본 정책 — 무엇을 허용하고, 무엇을 거절하나

기본 `botPolicies.yaml`은 조각 파일들을 `import`해서 조립합니다.

- **거절(DENY)**: `_deny-pathological.yaml`(헤드리스 4종·UA 없음·도메인 프론팅·Cloudflare Workers·xAI·브라질 스크래퍼 등), `ai-block-aggressive.yaml`(AI 토큰 62개), `xai.yaml`
- **허용(ALLOW)**: `_allow-good.yaml` — **검색엔진·아카이브 13개**(Google·Apple·Bing·DuckDuckGo·Qwant·Internet Archive·Kagi·Marginalia·Mojeek·CommonCrawl·Wikimedia Citoid·Yandex·Arquivo.pt). 대부분 **UA 정규식 + 공식 IP 대역(`remote_addresses`)** 을 함께 요구합니다
- **유지 경로(ALLOW)**: `keep-internet-working.yaml` — `^/.well-known/.*$`, `favicon.(ico|png|gif|jpg|jpeg|svg)`, `^/robots.txt$`, `^/sitemap.xml$`
- **거절·챌린지 상태 코드**: 기본 정책의 `status_codes`는 `CHALLENGE: 200`, `DENY: 200`입니다. 주석은 이유를 이렇게 적습니다 — **"가장 공격적인 스크래퍼 봇들은 HTTP 200을 정말 간절히 원하고, 200을 받으면 요청을 멈춘다"** 는 것입니다. 그래서 거절 페이지도 **HTTP 200**이고, 페이지에 `Access Denied: error code 26301432c34cf028`처럼 **규칙 해시 오류 코드**를 보여 줍니다(실측). 이 코드는 시작 로그의 `rule-error-ids`(실측 17개 규칙)와 대조할 수 있습니다.

**RSS/피드는 기본 면제가 아닙니다.** 오래된 문서에는 "`.rss`·`.xml`·`.atom`으로 끝나는 피드는 챌린지하지 않는다"는 설명이 남아 있지만, `v1.29.1` 기본 정책에는 그런 경로 규칙이 없고 **실측에서도 `Chrome` UA로 요청한 `/feed.xml`·`/index.rss`·`/feed.atom`·`/rss.xml`이 모두 챌린지 페이지를 받았습니다**(백엔드에 도달하지 않음). 피드 리더나 Gitea RSS를 살리려면 `data/apps/gitea-rss-feeds.yaml` 같은 조각을 정책에 넣거나 직접 허용 규칙을 써야 합니다.

### 6) 데이터셋 오염(허니팟) — 기본 켜짐

`v1.29.1`의 기본 정책은 `honeypot.enabled: true`(구현 `naive`)입니다. 챌린지·오류 페이지에 **브라우저는 무시하지만 스크래퍼 파서는 따라가는** 숨은 링크를 심습니다.

```html
<script type="ignore">
  <a href="/.within.website/x/cmd/anubis/api/honeypot/<uuid>/init">Don't click me</a>
</script>
```

그 링크를 따라가면 스핀택스(spintax)로 조합한 **"공허하지만 큰" 재귀 페이지 숲**이 이어집니다. 실측에서 허니팟 URL은 HTTP 200과 **9,053 B** 페이지(`This Way for Heart: Creating through Core`)를 돌려줬습니다. 문서에 따르면 같은 UA가 25회 이상, 그리고 네트워크 대역(`/24`·`/48`)이 25회 이상 이 숲에 들어오면 **가중치 +30**이 붙고, `ip_log_file`을 설정하면 IP를 파일에 모아 fail2ban과 연동할 수 있습니다. 구현 노트는 "모든 인스턴스가 같은 방법·같은 경로(`/.within.website/x/cmd/anubis/...`)를 써서 탐지·회피가 쉬울 수 있다"는 한계도 밝힙니다.

### 7) 운영을 위한 부가 기능

- **정책 조각 import**: `(data)/...` 내장 조각이나 파일 경로로 정책을 쪼개 조립
- **메트릭 서버**: 기본 `:9090`, Prometheus 지표 `anubis_challenges_issued`·`anubis_challenges_validated`·`anubis_policy_results`·`anubis_proxied_requests_total`·`anubis_time_taken`(실측 확인). `pprof` 디버그 라우트는 **기본 꺼짐**(과거 모든 바인드에 노출되던 문제를 고쳐 옵트인), Basic 인증·TLS·mTLS 지원
- **저장소 백엔드**: `memory`(기본)·`bbolt`(단일 호스트)·`s3api`·`valkey`
- **로그 싱크**: stdio·파일, 로그 레벨 `DEBUG`~`ERROR`(JSON 구조화 로그)
- **Open Graph 패스스루**: 챌린지 페이지에서도 링크 미리보기 메타 태그를 유지(기본 꺼짐)
- **보조 도구**: `anubis-robots2policy` — `robots.txt`를 정책(YAML/JSON)으로 변환
- **상용 BotStopper**: 브랜딩 교체·커스텀 CSS/이미지·타이틀, 향후 지문 기반 비공개 챌린지 예고(GitHub Sponsors 월 $50 티어 이상 또는 별도 인보이스)

## 실측 — 공식 v1.29.1 리눅스 바이너리로 직접 해 본 것

### 0) 환경과 확인 방법

- **환경**: 이 작업 환경(Linux 커널 6.12.123 x86_64, Python 3.12.16, curl 8.14.1). Docker·Node.js·브라우저는 없습니다.
- **내려받은 것**: GitHub 릴리스 `v1.29.1`의 `anubis-1.29.1-linux-amd64.tar.gz`(25,036,997 B). SHA-256은 `14ee37ef62cba426539ee8560d5a9f1bbf3a7e5b756f4ad49151982df06d29c7`로 릴리스의 clearsigned `DIGEST.sha256` 값과 **일치**했습니다.
- **구성**: 압축을 풀어 `bin/anubis`(ELF 64-bit 정적 링크, 47,300,768 B)와 `bin/anubis-robots2policy`(29,462,688 B)를 얻고, 파이썬 `http.server`로 만든 **로컬 백엔드(`127.0.0.1:3923`)** 앞에 Anubis(`BIND=127.0.0.1:8923`, `TARGET=http://127.0.0.1:3923`, `METRICS_BIND=127.0.0.1:9090`, `COOKIE_SECURE=false`, `COOKIE_SAME_SITE=Lax`)를 세웠습니다. 요청은 모두 Nginx가 해 주는 것처럼 `X-Real-IP` 헤더를 붙여 보냈습니다.
- **명령 확인**: `anubis --version` → `Anubis v1.29.1` · `anubis --help`에 50여 개 플래그 · `anubis --healthcheck` → `running healthcheck`(종료 코드 0).

### 1) 첫 관문 — 리버스 프록시가 `X-Real-IP`를 안 넣으면 500으로 멈춘다

기본 설정으로 띄우자 시작 로그에 경고가 줄줄이 나왔습니다 — GeoIP 국가·ASN 데이터베이스 없음, **ED25519 키를 무작위로 생성**("로드밸런서 뒤 여러 인스턴스면 이상 동작"), **`REDIRECT_DOMAINS` 미설정**("어느 도메인으로든 리다이렉트"), `USE_SIMPLIFIED_EXPLANATION` 폐기 예고. 그리고 `listening` 로그에 `difficulty: 4`, `target`, `rule-error-ids` 17개 규칙 해시가 찍혔습니다.

그런데 **아무 헤더 없이** `Chrome` UA로 요청하자 Anubis는 챌린지 대신 **HTTP 500 "Oh noes!"** 를 돌려줬습니다. 본문에는 *"Internal Server Error: administrator has misconfigured Anubis. Please contact the administrator and ask them to look for the logs around 'maybeReverseProxy'"* 라고 적혀 있고, 로그에는 `err: "[misconfiguration] X-Real-IP header is not set"` 이 남았습니다. `X-Real-IP`를 붙이면 정상 동작했고, `X-Forwarded-For`만 붙인 경우에는 챌린지 페이지(200)가 나왔습니다. **"리버스 프록시 설정이 빠지면 문이 아니라 벽이 되는" fail-closed** 동작이라, 처음 붙일 때 가장 먼저 부딪히는 지점입니다.

### 2) UA 필터링 — 실측 결과

같은 `X-Real-IP: 203.0.113.10`에서 User-Agent만 바꿔 가며 요청한 결과입니다.

| 요청(UA·경로) | Anubis 판정(로그·응답) | 응답 |
| :--- | :--- | :--- |
| `curl/8.14.1` · `/hello` | ALLOW `threshold/minimal-suspicion` | **200 백엔드 원문**(64 B), 백엔드가 `X-Anubis-Action: ALLOW`·`X-Real-IP` 수신 |
| Chrome 131 UA · `/page` | CHALLENGE `fast` difficulty 2(weight 10) | **200**, `Content-Encoding: gzip`, `Cache-Control: no-store`, 본문 풀면 7,135 B, `Set-Cookie: techaro.lol-anubis-cookie-verification-a9d36a45=…; Max-Age=1800; SameSite=Lax; Partitioned` |
| `GPTBot/1.2` · `/page` | DENY `bot/ai-crawlers-training` | **200** "Oh noes! Access Denied: error code 26301432c34cf028"(2,270 B) |
| `ClaudeBot/1.0` · `/page` | DENY 같은 규칙 | **200**, 2,270 B |
| UA 빈 문자열 · `/page` | DENY `bot/no-user-agent` | **200**, 2,270 B |
| `HeadlessChrome/131` · `/page` | DENY `bot/headless-chrome` | **200**, 2,270 B |
| **`Googlebot/2.1` UA 사칭**(비구글 IP) · `/page` | **CHALLENGE**(허용 아님) | 200 챌린지 페이지 — 허용 목록은 IP 대역까지 봅니다 |
| Chrome UA · `/robots.txt` · `/.well-known/security.txt` · `/favicon.ico` | ALLOW `keep-internet-working` | **200 백엔드 도달**(백엔드 로그에 기록) |
| Chrome UA · `/feed.xml` · `/index.rss` · `/feed.atom` · `/rss.xml` | **CHALLENGE**(기본 면제 없음) | 200 챌린지, 백엔드 미도달 |
| `curl/8` · `/.within.website/x/cmd/anubis/api/honeypot/<uuid>/init` | 허니팟 | **200**, 9,053 B, 제목 `This Way for Heart: Creating through Core` |
| 정적 자원 `…/static/js/main.mjs` · `…/static/js/worker/sha256.mjs` | 제공 | 200, 11,676 B · 7,670 B |
| `…/static/img/pensive.webp` · `…/xess/xess.min.css` | 제공 | 200, 28,904 B · 194,741 B |

챌린지 페이지에는 *"Sadly, you must enable JavaScript to get past this challenge. This is required because AI companies have changed the social contract around how website hosting works. A no-JS solution is a work-in-progress."* 라는 `<noscript>` 문구와, JShelter 같은 플러그인을 끄라는 안내가 들어 있었습니다.

### 3) PoW 챌린지 → 쿠키 통과 전체 흐름

1. **챌린지 받기**: `Chrome` UA로 `/page`를 요청하면 응답 HTML의 `anubis_challenge` JSON에 이렇게 담깁니다 — `rules: {algorithm: "fast", difficulty: 2}`, `challenge: {id: "01a2d492-…"(UUIDv7), method: "fast", randomData: "<128자 hex>", policyRuleHash: "8a70f4a00fe5d250", difficulty: 2, spent: false}`. 같은 응답으로 `cookie-verification` 쿠키가 내려옵니다.
2. **풀기**: 브라우저는 `SHA-256(randomData + nonce)`의 앞자리 0이 `difficulty`개가 되는 `nonce`를 찾습니다. 저는 같은 계산을 Python으로 흉내 냈고, **난이도 2에서 `nonce=288`(289회 시도)에 성공**, 해시는 `0083ed1b…`, 걸린 시간은 **0.27 ms**(단일 스레드 Python 약 1.07 MH/s)였습니다. 브라우저는 Web Worker로 멀티스레드 계산을 하니 체감은 더 짧습니다.
3. **제출**: `GET /.within.website/x/cmd/anubis/api/pass-challenge?id=…&response=<해시>&nonce=<nonce>&redir=/page&elapsedTime=12`를 **cookie-verification 쿠키와 함께** 보내면 **HTTP 302 `Location: /page`** 와 함께 `Set-Cookie: techaro.lol-anubis-auth-a9d36a45=<462자 JWT>; Path=/; Max-Age=604800; SameSite=Lax; Partitioned`가 내려옵니다. JWT 헤더는 `{"alg":"EdDSA","typ":"JWT"}`였습니다.
4. **통과 확인**: 같은 쿠키와 같은 UA·같은 `X-Real-IP`로 `/page`를 다시 요청하면 **HTTP 200과 백엔드 응답**(`BACKEND-OK path=/page … xrealip=203.0.113.10`)이 왔습니다. 로그에는 `challenge accepted`가 남았습니다.
5. **바인딩 확인**: 같은 쿠키를 **다른 `X-Real-IP`(198.51.100.77)** 로 보내면 다시 챌린지 페이지(7,136 B)가 왔지만, **UA만 Firefox로 바꿔** 같은 IP에서 보내면 200 백엔드 응답(132 B)이 왔습니다.
6. **위조·오류 시도**: verification 쿠키 없이 `pass-challenge`를 부르면 **500 "Your browser is configured to disable cookies…"**, 엉뚱한 `id`·`response`를 보내면 **500 "Oh noes!"** 와 함께 인증 쿠키를 지우는 `Set-Cookie(…=; Max-Age=0)`가 내려왔습니다.

### 4) 성능·자원 — 상주 42 MB, 프록시 왕복 약 2 ms

- **메모리**: 기동 직후 `VmRSS` **42,024 kB**(약 41 MiB), 스레드 9개, 열린 파일 핸들 7개. 70여 회 요청 뒤에도 `VmRSS` **42,092 kB**로 거의 늘지 않았습니다.
- **지연(루프백)**: `curl` UA 통과 요청 50회 **평균 1.92 ms**(최소 0.89, 최대 13.34 ms — 백엔드 포함), 챌린지 발급 20회 **평균 1.09 ms**(최대 2.74 ms), 챌린지 본문 gzip 평균 약 **3,864 B**.
- **바이너리 크기**: 47,300,768 B(문서·정적 자산·기본 정책이 임베디드). Docker 최신 이미지를 쓰는 경우 별도 볼륨 없이 이 파일 하나로 동작합니다.
- **메트릭**: 요청 뒤 `/metrics`에서 `anubis_challenges_issued{method="embedded"} 2`, `anubis_challenges_validated{method="fast"} 1`, `anubis_time_taken_bucket{method="fast",…}` 등을 확인했습니다. `anubis --healthcheck`도 통과(종료 코드 0)했습니다.

### 5) 미실측 범위 — 이 글에서 직접 확인하지 못한 것

- **실제 브라우저의 JS PoW 완주**(Web Worker·WebCrypto·`elapsedTime` 기록·리다이렉트 후 화면)와 **모바일 기기 배터리·CPU 소모**
- **헤드리스 브라우저·프록시 회전으로 우회 시도**, `wasm`(argon2id·hashx·sha256)·`metarefresh`·`preact`·`soteria` 챌린지 실제 동작
- **Nginx·Caddy·Traefik·HAProxy·Kubernetes·Docker Compose 연동**, TLS/HTTP2·HTTP3, WebSocket, CDN 캐시와의 상호작용
- **GeoIP 데이터베이스·ASN 가중치**, `bbolt`·`s3api`·`valkey` 저장소, 다중 인스턴스 키 공유(`ED25519_PRIVATE_KEY_HEX`)
- **허니팟 가중치 누적(+30)**, `ip_log_file`·fail2ban 연동, Open Graph 패스스루, 다국어 UI, BotStopper 상용판, `anubis-robots2policy` 실행
- **대규모 트래픽에서의 처리량**과 **장시간 운영 시 메모리**

## 어떻게 쓰는지 (설치부터 운영까지)

### 1) 설치

```bash
# Docker (ghcr.io/techarohq/anubis:latest / :v1.29.1 / :pre / :main)
docker run -d --name anubis -p 8923:8923 \
  -e TARGET=http://host.docker.internal:3923 \
  -e COOKIE_SECURE=true -e REDIRECT_DOMAINS=example.com \
  ghcr.io/techarohq/anubis:v1.29.1

# 공식 릴리스 바이너리 (linux amd64 tar.gz, deb, rpm, sysext, FreeBSD/NetBSD/Windows)
tar xzf anubis-1.29.1-linux-amd64.tar.gz
./anubis-1.29.1-linux-amd64/bin/anubis --version   # Anubis v1.29.1
```

Docker 이미지는 UID/GID **1000**으로 돌고, 볼륨을 붙일 때 소유권을 맞춰야 합니다. 네이티브 패키지(`.deb`·`.rpm`)는 systemd 유닛(`anubis@.service`)과 `/var/lib/anubis` 그룹 권한을 만들어 줍니다.

### 2) Nginx 뒤에 세우기 (문서 예시)

```nginx
upstream anubis {
  server unix:/run/anubis/nginx.sock;   # 또는 127.0.0.1:8923
}

# TLS 종료 → Anubis로 넘김
server {
  listen 443 ssl;
  http2 on;
  server_name example.com;
  location / {
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-TLS-SNI-Name $ssl_server_name;
    proxy_pass http://anubis;
  }
}

# 백엔드(앱)가 듣는 소켓 — Anubis의 TARGET이 이 주소를 가리킴
server {
  listen unix:/run/nginx/nginx.sock;
  set_real_ip_from unix:;
  real_ip_header X-Real-IP;
  # ... 실제 앱 설정 ...
}
```

핵심은 **`proxy_set_header X-Real-IP $remote_addr`** 를 반드시 넣는 것입니다(실측에서 없으면 500). 클라이언트가 직접 보낸 `X-Real-IP`를 그대로 신뢰하지 않도록 프록시가 덮어써야 합니다.

### 3) 정책 파일 최소 예 — 검색엔진·피드는 살리고 AI만 막기

```yaml
bots:
  - import: (data)/meta/ai-block-aggressive.yaml   # AI·LLM UA 62개 DENY
  - import: (data)/crawlers/_allow-good.yaml       # 검색엔진 13종(UA+IP 대역 검증)
  - import: (data)/common/keep-internet-working.yaml
  - import: (data)/apps/gitea-rss-feeds.yaml       # Gitea RSS/Atom 피드 허용(필요 시)
  - name: feed-readers
    user_agent_regex: (?i:feedly|inoreader|miniflux|fresh?rss|netnewswire)
    action: ALLOW
  - name: generic-browser
    user_agent_regex: Mozilla|Opera
    action: WEIGH
    weight:
      adjust: 10

thresholds:
  - name: minimal-suspicion
    expression: weight <= 0
    action: ALLOW
  - name: moderate-suspicion
    expression:
      all:
        - weight >= 10
        - weight < 30
    action: CHALLENGE
    challenge:
      algorithm: fast
      difficulty: 4          # 기본 2보다 한 단계 무겁게(평균 6.5만 회)
  - name: extreme-suspicion
    expression: weight >= 30
    action: CHALLENGE
    challenge:
      algorithm: hashx       # WASM 계열(알고리즘별 난이도 단위 다름)
      difficulty: 15
```

정책 파일은 `POLICY_FNAME=/etc/anubis/botPolicies.yaml`로 지정합니다. (`-pre` 릴리스에서 바뀐 `algorithm`·`difficulty` 값은 릴리스 노트를 확인하세요. `thresholds`의 표현식은 [CEL](https://cel.dev/)입니다.)

### 4) 자주 쓰는 환경 변수 (v1.29.1 문서 기준)

| 변수 | 기본값 | 설명 |
| :--- | :--- | :--- |
| `BIND` / `BIND_NETWORK` | `:8923` / `tcp` | 수신 주소. `unix` + 소켓 경로도 가능 |
| `TARGET` | `http://localhost:3923` | 뒤 서비스 주소(`unix:///path.sock` 가능). 빈 값이면 프록시 비활성 |
| `POLICY_FNAME` | 내장 기본 정책 | 정책 YAML/JSON 경로 |
| `DIFFICULTY` | `4` | 규칙에 난이도를 명시하지 않았을 때의 기본 난이도(기본 정책 임계값은 2·4·6을 직접 지정) |
| `COOKIE_EXPIRATION_TIME` | `168h` | 통과 쿠키 유효 기간(7일) |
| `COOKIE_SECURE` / `COOKIE_SAME_SITE` | `true` / `None` | HTTP로 시험할 때는 `false` + `Lax`(자동 다운그레이드) |
| `COOKIE_PREFIX` / `COOKIE_DOMAIN` / `COOKIE_PARTITIONED` / `COOKIE_HTTP_ONLY` | `techaro.lol-anubis` / 없음 / `true` / `false` | 쿠키 이름·도메인·CHIPS·HttpOnly |
| `ED25519_PRIVATE_KEY_HEX`(또는 `_FILE`) | 없음(무작위 생성) | **다중 인스턴스에서 같은 키를 써야 JWT가 통한다** |
| `JWT_RESTRICTION_HEADER` | `X-Real-IP` | JWT를 묶을 헤더 |
| `REDIRECT_DOMAINS` | 없음(어디로든) | 통과 후 리다이렉트 허용 도메인(쉼표 구분, 글롭 가능) |
| `USE_REMOTE_ADDRESS` | 꺼짐 | 소켓 주소를 클라이언트 IP로 사용(프록시 없이 시험할 때) |
| `METRICS_BIND` | `:9090` | Prometheus 메트릭(정책 파일 `metrics` 블록이 우선) |
| `SERVE_ROBOTS_TXT` | `false` | AI 스크래퍼를 이름으로 막는 기본 `robots.txt` 제공 |
| `SLOG_LEVEL` | `INFO` | 로그 레벨 |

### 5) 운영 체크리스트

1. `X-Real-IP`(또는 `USE_REMOTE_ADDRESS`) 설정과 **프록시에서 클라이언트 헤더 덮어쓰기**
2. `REDIRECT_DOMAINS` 명시, `COOKIE_SECURE=true` + HTTPS
3. `ED25519_PRIVATE_KEY_HEX`를 비밀 관리에 두고 인스턴스 간 공유, `bbolt`/`valkey`/`s3api` 저장소 검토
4. `/metrics`와 `--healthcheck`로 감시 — **DENY·CHALLENGE가 200으로 나가므로** 상태 코드만 보는 업타임 감시로는 잡히지 않음
5. 검색엔진·RSS·아카이브·사내 도구를 허용 목록에 넣고, `robots.txt`·`sitemap.xml`과 함께 운영
6. 버전 태그 고정 + 릴리스 노트·보안 권고 확인(최근 두 마이너만 지원)

## 기존 도구와 비교

| 도구 | 무엇을 지키나 | 방식 | 이 글 기준 |
| :--- | :--- | :--- | :--- |
| **TecharoHQ/anubis** | **내 웹사이트의 입구**(AI 크롤러) | 셀프호스트 리버스 프록시, 가중치 + PoW/WASM/Meta Refresh 챌린지, UA/IP 허용·거절, 허니팟 | ★ 25,449 · MIT · Go · `v1.29.1` |
| Cloudflare Bot Management/WAF | CDN 오리진 전체 | 관리형 CDN의 봇 점수·챌린지·JS 검증 | README도 "대부분은 Cloudflare로 충분"이라 인정. Anubis는 **CDN을 못 쓰거나 안 쓰려는 사이트**용 |
| [colombo-77/Trapman](/colombo-77-trapman-ai-honeypot-maze/) | **공격자**의 시간·토큰 | 가짜 회사 네트워크의 끝없는 허니팟 미로(tarpit) | AI **공격 에이전트**를 가둠. Anubis의 허니팟은 크롤러에게 '오염 데이터'를 먹이는 가벼운 버전 |
| [nolabs-ai/nono](/nolabs-ai-nono-agent-runtime-sandbox/) | **내 머신의 AI 에이전트** | 커널(Landlock·Seatbelt) 샌드박스 | 서버 밖 방어. 내 서버 **안으로 들어오는** 에이전트는 Anubis가 막음 |
| [openappsec/ml-waf](/openappsec-ml-waf-api-security/) | API·앱 취약점 공격 | 머신러닝 WAF(OWASP·API 공격 탐지) | 공격 페이로드 탐지 vs 봇 **빈도·비용** 제어 |
| [cloudflare/kitesurf](/cloudflare-kitesurf-workers-browser-engine/) | 에이전트용 브라우저 실행 | Workers 격리 브라우저 엔진 | 상대적 위치의 도구(에이전트가 웹을 **읽는** 쪽) |

### Trapman과의 차이 — "공격자를 가두느냐, 크롤러를 거르느냐"

Trapman은 **이미 공격하기로 마음먹은 AI 에이전트**를 가짜 인프라에 붙잡아 두는 미끼입니다. Anubis는 **정상 독자와 크롤러를 입구에서 구분**하려는 문지기입니다. 둘은 충돌하지 않고 이어 붙일 수 있습니다. Anubis의 기본 허니팟(`honeypot`)도 스크래퍼에게 "공허한 페이지 숲"을 먹이는 유사한 철학이지만, Trapman처럼 48,384개의 호스트를 계산해 내는 큰 미로 대신 **가볍게(10 ms 이내) 오염 데이터를 공급**하는 데 초점이 있습니다.

### nono와의 차이 — "문 밖의 요청을 거르느냐, 안의 프로세스를 가두느냐"

[nono](/nolabs-ai-nono-agent-runtime-sandbox/)는 내가 실행하는 에이전트의 파일·네트워크·자격증명을 커널로 좁힙니다. Anubis는 반대로 **남이 내 서버에 보내는 HTTP 요청**을 다룹니다. 구성도 다릅니다 — nono는 로컬 CLI(커널 5.13+ Landlock), Anubis는 리버스 프록시 뒤 단일 바이너리(운영체제 제한 없음, Go 정적 바이너리)입니다.

## 이 블로그의 다른 글과 연결

- **AI 공격자 쪽 방어**: [colombo-77/Trapman — AI 공격 에이전트를 가짜 화물회사의 끝없는 허니팟 미로에 가두는 Node.js 타르핏](/colombo-77-trapman-ai-honeypot-maze/) · [Stop-Artex-Against — AI 공격 에이전트에 맞선 오픈 방어 키트](/stop-artex-against-agentic-defense/) · [Dynamic Immunity — AI 런타임 방어](/dynamic-immunity-ai-runtime-defense/)
- **에이전트 런타임 보안**: [nolabs-ai/nono — AI 에이전트를 커널로 가두는 Rust 런타임 샌드박스](/nolabs-ai-nono-agent-runtime-sandbox/) · [pydantic/monty — AI가 쓴 파이썬 코드를 1ms 만에 격리하는 Rust 샌드박스](/pydantic-monty-rust-python-sandbox/) · [NVIDIA/SkillSpector — 설치 전 AI 에이전트 스킬 보안 스캐너](/nvidia-skillspector-agent-skill-scanner/)
- **웹 방화벽·브라우저 엔진**: [openappsec — ML WAF와 API 보안](/openappsec-ml-waf-api-security/) · [cloudflare/kitesurf — Workers 위 브라우저 엔진](/cloudflare-kitesurf-workers-browser-engine/)
- **Go·Rust 웹 서버 실전**: [Go chi 미들웨어·JWT #6](/go-chi-middleware-jwt-06/) · [Rust axum REST API 미들웨어 #6](/rust-axum-rest-api-middleware-06/) — Anubis의 프록시·JWT 쿠키·미들웨어 구조를 직접 만들어 보는 연재입니다.
- **카테고리**: [오픈소스 추천 전체 글](/category/github-picks/)

## 보안 · 운영 시 꼭 챙길 주의사항

### 1. README가 스스로 말하는 "핵 반응" — 좋은 봇도 막힌다

README는 **"Anubis는 다소 핵 반응이고, 작은 스크래퍼는 물론 Internet Archive 같은 좋은 봇도 막을 수 있다"** 고 경고합니다. 기본 정책은 검색엔진 13종과 `/.well-known`·`robots.txt`·`sitemap.xml`·`favicon`만 허용하므로, **RSS 리더·아카이브·모니터링 서비스·사내 봇**은 직접 허용 목록에 넣지 않으면 챌린지를 받습니다(실측에서 `/feed.xml` 등은 기본 면제가 아니었습니다). 검색 노출과 구독을 지키려면 허용 규칙을 먼저 설계하세요.

### 2. 정상 사용자 마찰 — JS가 필수다

챌린지 페이지의 `<noscript>` 문구 그대로 **JavaScript 없이는 통과할 수 없습니다**(비JS `metarefresh` 방식은 기본 비활성이고 오탐이 높다고 문서가 말합니다). 실제로 문제가 되는 경우가 있습니다.

- **JShelter** 같은 프라이버시 확장은 Web Worker를 막아 챌린지가 영원히 끝나지 않습니다(문서 `known-broken-extensions`에 해결 방법 수록)
- **`curl`로 시험**할 때는 `--compressed`가 없으면 "Please update your browser" 오류가 납니다. Anubis가 챌린지 페이지를 **gzip 레벨 1로만** 보내서, 브라우저 헤더만 흉내 내는 클라이언트가 뜻밖의 결과를 받게 하려는 의도입니다
- 사내 프록시·오래된 브라우저·텍스트 브라우저(Dillo·NetSurf·PaleMoon)는 별도 완화 규칙(`data/clients/small-internet-browsers/*.yaml`)을 문서가 안내합니다

### 3. 모바일·저사양 기기 부하 — 난이도는 곧 UX다

기본 난이도 2는 평균 256회 해시라 가볍습니다(실측 Python 단일 스레드 0.27 ms). 그러나 정책으로 4(6.5만 회)·6(1,677만 회)을 주거나 `wasm` 계열(argon2id는 메모리 하드)을 쓰면 **스마트폰에서 수 초의 CPU·배터리 소모**가 생길 수 있습니다. 모바일 기기 난이도를 낮춰 주는 기능은 **Soteria(상용 BotStopper)** 에만 있고, 오픈소스 기본 챌린지에는 없습니다. 난이도를 올릴 때는 실제 기기에서 체감을 재 보세요. (실제 브라우저에서의 소모는 이 글에서 **미실측**입니다.)

### 4. 우회 가능성 — UA 차단은 정직한 봇에게만, 진짜 비용은 PoW

- `GPTBot`·`ClaudeBot` DENY는 UA를 바꾸면 그만입니다. 그 뒤에는 챌린지가 기다리고 있고, 프로젝트도 **PoW를 "임시방편"이라고 솔직히 말합니다**.
- 헤드리스 Chrome은 PoW를 계산할 수 있습니다. 문서가 `metarefresh`의 오탐이 높은 이유로 "요즘 스크래퍼 상당수는 헤드리스 구글 크롬"을 듭니다.
- `wasm`의 `sha256` 챌린지는 **이미 푸는 도구가 알려져 있어** 문서가 argon2id나 hashx를 권합니다.
- IP를 계속 바꾸면 **IP 바인딩 쿠키가 매번 무효**가 되어 다시 풀어야 합니다 — 이것이 PoW가 부과하는 실제 비용입니다.

즉 Anubis를 "AI 크롤러를 완전히 막는 도구"가 아니라 **"대량 스크래핑의 단가를 올리는 도구"** 로 이해해야 합니다.

### 5. 쿠키는 IP에 묶인다 — 모바일·CGNAT·프록시에서 재챌린지

실측에서 같은 쿠키가 **다른 IP에서 챌린지**를 받았습니다. 모바일 네트워크 전환, 회사 NAT·CGNAT, VPN, 로드밸런서 IP 전달 오류가 있으면 같은 사용자가 계속 챌린지를 받을 수 있습니다. `JWT_RESTRICTION_HEADER`를 비우거나 다른 값으로 바꿀 수 있지만, 그만큼 쿠키 공유 위험이 커집니다. `COOKIE_SECURE`(기본 true)를 HTTP에서 켜 두면 쿠키가 전송되지 않고, `COOKIE_PARTITIONED`(기본 true)는 iframe 안에서 별도 쿠키를 씁니다.

### 6. 리버스 프록시 설정은 필수 — `X-Real-IP` 없으면 500

실측 그대로 **`X-Real-IP`가 없으면 HTTP 500 "misconfigured"로 모든 요청이 막힙니다**. `X-Forwarded-For`만으로는 챌린지가 나왔습니다. 또한 **클라이언트가 직접 보낸 `X-Real-IP` 헤더를 그대로 믿으면** IP 바인딩·허용 목록이 우회될 수 있으니, Nginx의 `proxy_set_header X-Real-IP $remote_addr`처럼 **프록시에서 덮어쓰기**를 보장해야 합니다.

### 7. 다중 인스턴스·키·저장소

- 시작할 때마다 **Ed25519 키를 새로 만듭니다**(실측 경고). 인스턴스가 2대 이상이면 `ED25519_PRIVATE_KEY_HEX`로 같은 키를 줘야 합니다. 안 그러면 A 인스턴스가 발급한 쿠키를 B 인스턴스가 거부해 **챌린지 무한 루프**가 납니다.
- 기본 저장소는 `memory`입니다. 재시작하면 진행 중인 챌린지·상태가 사라지고, 단일 호스트 고트래픽에는 `bbolt`, 분산에는 `valkey`·`s3api`가 문서에 안내됩니다.
- 챌린지·쿠키 이름에 **동적 접미사**가 붙으므로(`-a9d36a45`), 쿠키 이름을 고정해 쓰는 설정이나 프록시 규칙이 있다면 `DYNAMIC_COOKIE_SUFFIX=false`를 고려해야 합니다.

### 8. 공개 보안 권고 6건 — 최신 버전 유지가 필수

| 발표(KST) | 심각도 | 내용 | 수정 버전 |
| :--- | :--- | :--- | :--- |
| 2026-10-07 | medium | `verifyFCrDNS` 정책을 PTR 레코드 여러 개로 우회 | 1.28.0-pre3 / `v1.28.0` |
| 2026-06-26 | medium | 클라이언트 제어 `X-Original-URI` 헤더로 정책 우회(CVE-2026-62314) | 1.26.0-pre1 / `v1.26.0` |
| 2025-10-30 | low | 서브리퀘스트 인증 모드에서 `redir` 파라미터 XSS 가능(CVE-2025-64716) | `v1.23.0` |
| 2025-07-25 | medium | pass-challenge 페이지의 "Try Again" 버튼으로 악성 리다이렉트(CVE-2025-54414) | `v1.21.3` |
| 2025-04-01 | medium | 리팩터링 회귀(로직 변경)로 공격자가 임의로 접근 토큰 발급(CVE-2025-24369) | `v1.15.1` |
| 2025-03-22 | medium | 예제 RSS 리더 규칙이 Rails 등 보호 시 표적 우회 허용 | `v1.14.2` |

`SECURITY.md`는 **최근 두 마이너 버전만 지원**한다고 명시합니다(2027-01-02 기준 `v1.29.x`·`v1.28.x`). `v1.29.0`은 `golang.org/x/net`을 v0.62.0으로 올려 CVE-2026-97045·CVE-2026-78661을 반영했습니다. `REDIRECT_DOMAINS`를 비워 두면 기본으로 **어느 도메인으로든 리다이렉트**하니(실측 시작 경고), 운영에서는 반드시 지정하세요.

### 9. HTTP 200으로 나가는 DENY·CHALLENGE — 모니터링의 함정

기본 정책은 거절·챌린지 모두 **HTTP 200**입니다(의도적). 그래서 uptime 모니터·로그 집계에서 "200 = 정상"으로 보입니다. 응답 크기(챌린지 gzip 약 3.8 KB, DENY 약 2.3 KB)나 `X-Anubis-Rule`·`rule-error-ids`, `/metrics`(`anubis_policy_results` 등)로 구분해야 합니다. 챌린지 페이지에는 `Cache-Control: no-store`, `<meta name="robots" content="noindex,nofollow">`가 붙어 있고, `SERVE_ROBOTS_TXT=true`로 AI 봇 이름을 막는 `robots.txt`를 Anubis가 직접 제공할 수도 있습니다.

### 10. 데이터셋 오염(허니팟)의 양면

`honeypot`은 기본 켜짐입니다. 숨은 링크를 따라가는 클라이언트는 "사람이 쓰는 브라우저가 아니다"라고 판정됩니다. 다만 **오래된 파서나 특이한 크롤러, 일부 스크립트 브라우저**가 오탐으로 가중치 +30을 받을 수 있고, 문서도 "모든 인스턴스가 같은 경로·같은 문구를 써서 탐지·회피가 쉬울 수 있다"고 한계를 밝힙니다. `ip_log_file`에 IP를 쌓는 경우 개인정보 보존 정책을 함께 정하세요.

### 11. 빠르게 변하는 프로젝트 — 태그 고정과 릴리스 노트 확인

`v1.28.0`에서 WASM PoW를 넣고 기본은 꺼 두었으며, `v1.29.0`에서 "엄격한 세션 바인딩"을 되돌렸고, `v1.29.1`은 Go 1.27.5 리빌드입니다. 프리릴리스가 26개일 만큼 자주 바뀌므로 **`latest` 대신 태그(`v1.29.1`) 고정**, 변경 로그 확인, 스테이징에서 정책·허용 목록 검증을 전제로 도입하세요.

### 12. 이 글 실측이 말하지 않는 것

실측은 **리눅스 컨테이너 안의 루프백 환경**에서 공식 바이너리로 한 것입니다. 실제 브라우저의 JS PoW 체감 시간, 모바일 배터리, 헤드리스 우회, CDN·TLS·HTTP/2, 대규모 동시 요청, WASM 챌린지, GeoIP, 컨테이너·패키지 배포는 **미실측**입니다. "된다/안 된다"는 범위는 위 실측 표와 한계 절에 적은 그대로입니다.

## 어디에 쓰면 좋을까? (주요 활용처)

1. **Cloudflare를 쓰지 않는 위키·Git·포럼·블로그**: 실제 사용처 목록에 Codeberg, Arch Wiki, freedesktop·GNOME GitLab, Gitea, Weblate, NixOS Hydra, OpenWrt, FreeBSD SVN 웹 등이 있습니다. 리버스 프록시 한 대와 바이너리 하나로 문을 지킬 수 있습니다.
2. **검색 노출은 지키고 AI 학습 크롤러만 막기**: `ai-block-aggressive` + `_allow-good`(IP 검증) 조합. `robots.txt`는 선언일 뿐 강제가 아니므로, 실제 집행은 Anubis가 맡습니다.
3. **Gitea·Forgejo·MediaWiki·Discourse**: Git·API·RSS 경로는 허용 조각(`data/apps/*.yaml`)으로 열고, 브라우저와 AI UA만 챌린지·거절합니다.
4. **자체 호스팅 SaaS·문서 사이트**: 테넌트별로 인스턴스를 두거나 `Host`를 공유해 한 인스턴스로 처리. 뒤 서비스가 `X-Anubis-Rule`·`X-Anubis-Action` 헤더로 위험 점수를 계산할 수 있습니다.
5. **운영 중인 사이트에 단계적으로 도입**: 처음에는 `WEIGH` 규칙만 켜서 로그를 보며 허용 목록을 다듬고, 이후 `CHALLENGE`·`DENY`로 좁힙니다(Mozilla UA +10만으로 챌린지가 켜지는 기본 동작이라 `thresholds`를 보수적으로 시작하는 편이 안전합니다).
6. **보안 학습·연구**: 가중치·CEL 표현식·임계값·SHA-256 PoW(Web Worker, 난이도 환산)·WASM(argon2id·hashx)·허니팟 스핀택스·Ed25519 JWT 쿠키까지 한 저장소에서 읽고 실험할 수 있는 좋은 교재입니다.
7. **작은 인터넷 브라우저 배려**: Dillo·NetSurf·PaleMoon 사용자를 위해 `small-internet-browsers` 규칙으로 가중치를 낮춰 주는 선택지가 문서에 있습니다.

## 오늘의 실무 포인트 (인사이트)

1. **"403"이 아니라 "200으로 조용히 거절한다"** — 가장 공격적인 스크래퍼가 200을 받으면 스스로 멈춘다는 관찰이 기본값에 반영돼 있습니다. 차단 성공의 지표를 "요청 수 감소"로 두는 발상이 실무적입니다.
2. **UA 차단은 '정직한 봇'에게만, 진짜 장벽은 비대칭 계산 비용** — 서버는 해시 1회, 클라이언트는 평균 256회(기본). 이 비대칭이 PoW 설계의 핵심이며, 브라우저 지문 채취가 자리 잡기 전까지의 현실적 절충입니다.
3. **기본 허용(implicit allow)을 기억하라** — Anubis는 정책에 적은 만큼만 막습니다. "AI만 막힌다"는 기본 정책을 그대로 믿고 붙이면 RSS·아카이브·사내 도구가 함께 막힐 수 있고, 반대로 정책을 잘못 쓰면 아무것도 막지 못합니다. 실측에서 `/feed.xml`이 챌린지를 받은 것이 그 예입니다.
4. **fail-closed가 안전하지만 운영에선 장애로 보인다** — `X-Real-IP` 하나 빠지면 500. 프록시 설정·헬스체크·배포 순서(Anubis를 앱보다 먼저 띄우지 않기)를 체크리스트에 넣어야 합니다.
5. **"허용 목록"을 코드처럼 관리하라** — 검색엔진 IP 대역은 갱신됩니다. `_allow-good` 조각과 `robots2policy` 같은 도구를 버전 관리하고, 대역이 바뀌면 Googlebot마저 사칭 취급(실측: 비구글 IP의 Googlebot UA → 챌린지)을 받습니다.
6. **봇 차단을 넘어 '데이터셋 오염'까지** — Trapman이 공격자의 토큰을 태우는 것처럼, Anubis의 허니팟은 크롤러에게 "공허한 데이터"를 먹입니다. 비용을 상대에게 떠넘기는 같은 철학의 두 얼굴입니다.
7. **보안 도구의 지속성은 별이 아니라 릴리스 리듬·권고로 판단** — 2026년 2월~7월의 5개월 공백과 재개, GPG 서명 도입(2026-12), 6건의 공개 권고와 두 마이너 지원 정책. 도입 전에 **최신 권고의 영향 범위와 수정 버전**을 확인하고 태그로 고정하세요.
8. **블로그·문서 사이트 관점** — `robots.txt`·`sitemap.xml`·`llms.txt`는 "부탁"이고, 실제 차단은 리버스 프록시에서 합니다. 이 블로그처럼 GitHub Pages + Cloudflare 같은 구성을 쓰면 CDN의 봇 규칙으로 대신할 수 있지만, 자체 서버·VPS·홈서버로 옮기는 순간 Anubis가 가장 가벼운 선택지가 됩니다.
9. **디버깅은 로그 레벨과 메트릭으로** — 기본 `INFO` 로그에 규칙 이름(`bot/ai-crawlers-training`), 가중치(weight 10), `challenge accepted`가 JSON으로 남습니다(실측). `SLOG_LEVEL=DEBUG`와 `/metrics`의 `anubis_policy_results`·`anubis_time_taken`로 허용 목록을 조정하세요.

## 자주 묻는 질문 (FAQ)

### Q. 한 줄로 뭐 하는 건가요? 무료인가요?

**AI 크롤러가 몰려오는 웹사이트 앞에 서서, 요청마다 무게를 매기고 수상한 쪽에만 작업증명(PoW) 같은 챌린지를 내는 리버스 프록시 방화벽**입니다. **MIT 무료**이고 Go 정적 바이너리 하나(47 MB)로 돕니다. 상용 언브랜드 버전 **BotStopper**(GitHub Sponsors 월 $50 티어 이상)도 있습니다.

### Q. Cloudflare와 무엇이 다른가요?

**Cloudflare는 CDN 전체를 관리해 주고, Anubis는 내 서버 앞에서 혼자 도는 필터 프록시**입니다. README 스스로 "대부분은 Cloudflare로 충분하다"고 하면서, **Cloudflare를 쓸 수 없거나 쓰지 않으려는 경우**를 위해 만들었다고 밝힙니다. A·AAAA 레코드나 도메인을 CDN에 넘기지 않고, 서버에서 코드를 고칠 수 있다는 점이 차이입니다.

### Q. 설치와 요구 사항은 어떻게 되나요?

**Docker 이미지(`ghcr.io/techarohq/anubis`)·공식 바이너리(tar.gz)·`.deb`/`.rpm`·sysext·Nix 등**이 있습니다. 리버스 프록시(Nginx·Caddy·Traefik·HAProxy 등) 뒤에서 앱 앞에 세우고, **프록시가 `X-Real-IP`를 넘겨주는지** 확인하세요(없으면 500입니다). HTTP의 `Host`는 신경 쓰지 않아 한 인스턴스로 여러 사이트를 맡을 수 있습니다.

### Q. 일반 방문자는 무엇을 겪나요?

브라우저 UA면 `fast` 난이도 2 챌린지를 받고, 페이지에서 **몇백 ms 안에 SHA-256 작업증명을 풀어** 통과합니다(실측 Python 289회·0.27 ms, 브라우저는 멀티스레드). 통과하면 **7일간 쿠키**가 유지됩니다. **JavaScript가 꺼져 있으면 통과할 수 없고**, JShelter 같은 확장은 Web Worker를 막아 실패합니다. 실제 브라우저의 체감 시간은 이 글에서 **미실측**입니다.

### Q. 검색엔진·RSS·피드 리더는 어떻게 되나요?

기본 정책은 **Google·Bing·Apple·DuckDuckGo·Internet Archive 등 13개 크롤러를 UA + 공식 IP 대역으로 허용**하고, `/.well-known`·`robots.txt`·`sitemap.xml`·`favicon`은 경로 규칙으로 통과시킵니다. 반면 **RSS/피드 경로는 기본 면제가 아니어서** `Chrome` UA로 요청하면 챌린지를 받습니다(실측). 피드 리더·Gitea RSS는 허용 규칙을 직접 넣어야 합니다.

### Q. AI 크롤러를 정말 막나요? 우회되나요?

**이름을 밝힌 AI 크롤러는 기본 정책에서 200 DENY**를 받고, UA를 바꾸면 챌린지로 넘어갑니다(실측). 헤드리스 브라우저는 PoW를 풀 수 있어 완벽한 차단은 아니며, 프로젝트도 PoW를 "임시방편"이라고 표현합니다. IP를 바꾸면 쿠키가 무효라 매번 풀어야 하므로 **대량 스크래핑의 비용을 크게 올리는** 효과가 실제 방어선입니다.

### Q. 작업증명은 얼마나 걸리나요? 모바일 배터리는요?

기본 난이도 2는 평균 256회 해시로 가볍습니다. 난이도 4는 6.5만 회, 6은 약 1,677만 회로 급증합니다. WASM 계열(argon2id는 메모리 하드)은 더 무겁고, 모바일 난이도 배려는 상용 BotStopper의 Soteria에만 있습니다. 난이도를 올리면 저사양 기기·배터리를 실기기로 확인하세요(미실측).

### Q. 운영 중 실패 모드는 무엇인가요?

① **`X-Real-IP` 누락 → 500 misconfigured**(실측, fail-closed) ② 다중 인스턴스에서 Ed25519 키 불일치 → 쿠키 거부·무한 챌린지 ③ 쿠키 IP 바인딩 때문에 모바일·NAT 사용자 재챌린지 ④ `REDIRECT_DOMAINS` 미설정 시 리다이렉트 제한 없음 ⑤ DENY·CHALLENGE가 HTTP 200이라 업타임 감시가 속음 ⑥ `memory` 저장소는 재시작 시 상태 소실. 이 항목들을 체크리스트로 관리하세요.

### Q. 보안 이력과 라이선스는요?

공개 보안 권고 **6건**(medium 5·low 1, 최신 2026-10-07)이 있고, **최근 두 마이너 버전만 지원**합니다(현재 `v1.29.x`·`v1.28.x`). `v1.29.0`부터 릴리스 체크섬이 GPG로 서명됩니다. 라이선스는 **MIT**로 사내 사용·수정·재배포가 자유롭고, 저작권·허가 고지를 유지하면 됩니다.

## 원문 및 관련 링크

- GitHub 저장소: [TecharoHQ/anubis](https://github.com/TecharoHQ/anubis) · [README](https://github.com/TecharoHQ/anubis/blob/main/README.md) · [LICENSE](https://github.com/TecharoHQ/anubis/blob/main/LICENSE) · [SECURITY.md](https://github.com/TecharoHQ/anubis/blob/main/SECURITY.md) · [CHANGELOG](https://github.com/TecharoHQ/anubis/blob/main/docs/docs/CHANGELOG.md) · [기본 정책 `botPolicies.yaml`](https://github.com/TecharoHQ/anubis/blob/main/data/botPolicies.yaml) · [이슈](https://github.com/TecharoHQ/anubis/issues) · [PR](https://github.com/TecharoHQ/anubis/pulls) · [Discussions](https://github.com/TecharoHQ/anubis/discussions) · [릴리스](https://github.com/TecharoHQ/anubis/releases) · [v1.29.1](https://github.com/TecharoHQ/anubis/releases/tag/v1.29.1) · [보안 권고](https://github.com/TecharoHQ/anubis/security/advisories) · [DIGEST.sha256](https://github.com/TecharoHQ/anubis/releases/download/v1.29.1/DIGEST.sha256) · [후원](https://github.com/sponsors/Xe)
- 문서: [anubis.techaro.lol](https://anubis.techaro.lol/) · [설치](https://anubis.techaro.lol/docs/admin/installation) · [정책 정의](https://anubis.techaro.lol/docs/admin/policies) · [기본 허용 동작](https://anubis.techaro.lol/docs/admin/default-allow-behavior) · [가중치 임계값](https://anubis.techaro.lol/docs/admin/configuration/thresholds) · [챌린지 방식](https://anubis.techaro.lol/docs/admin/configuration/challenges/) · [작업증명(PoW)](https://anubis.techaro.lol/docs/admin/configuration/challenges/proof-of-work) · [WebAssembly PoW](https://anubis.techaro.lol/docs/admin/configuration/challenges/wasm) · [Meta Refresh](https://anubis.techaro.lol/docs/admin/configuration/challenges/metarefresh) · [데이터셋 오염(허니팟)](https://anubis.techaro.lol/docs/admin/honeypot/overview) · [리다이렉트 도메인](https://anubis.techaro.lol/docs/admin/configuration/redirect-domains) · [Nginx](https://anubis.techaro.lol/docs/admin/environments/nginx) · [Docker Compose](https://anubis.techaro.lol/docs/admin/environments/docker-compose) · [GeoIP](https://anubis.techaro.lol/docs/admin/geoip) · [FAQ](https://anubis.techaro.lol/docs/admin/faq) · [작동 원리](https://anubis.techaro.lol/docs/design/how-anubis-works) · [PoW를 쓰는 이유](https://anubis.techaro.lol/docs/design/why-proof-of-work) · [고장 난 확장 목록](https://anubis.techaro.lol/docs/user/known-broken-extensions) · [알려진 사용처](https://anubis.techaro.lol/docs/user/known-instances) · [BotStopper(상용)](https://anubis.techaro.lol/docs/admin/botstopper/)
- 기본 정책 조각: [`ai-block-aggressive.yaml`](https://github.com/TecharoHQ/anubis/blob/main/data/meta/ai-block-aggressive.yaml) · [`ai-catchall.yaml`](https://github.com/TecharoHQ/anubis/blob/main/data/bots/ai-catchall.yaml) · [`_allow-good.yaml`](https://github.com/TecharoHQ/anubis/blob/main/data/crawlers/_allow-good.yaml) · [`keep-internet-working.yaml`](https://github.com/TecharoHQ/anubis/blob/main/data/common/keep-internet-working.yaml) · [`gitea-rss-feeds.yaml`](https://github.com/TecharoHQ/anubis/blob/main/data/apps/gitea-rss-feeds.yaml) · [`headless-browsers.yaml`](https://github.com/TecharoHQ/anubis/blob/main/data/bots/headless-browsers.yaml)
- 컨테이너·패키지: [ghcr.io/techarohq/anubis](https://github.com/TecharoHQ/anubis/pkgs/container/anubis) · [BotStopper 저장소](https://github.com/TecharoHQ/botstopper) · [TecharoHQ](https://github.com/TecharoHQ) · [Xe(@Xe)](https://github.com/Xe)
- 관련 글: [오픈소스 추천 카테고리](/category/github-picks/) · [colombo-77/Trapman — AI 공격 에이전트를 가두는 끝없는 허니팟 미로](/colombo-77-trapman-ai-honeypot-maze/) · [nolabs-ai/nono — AI 에이전트를 커널로 가두는 Rust 런타임 샌드박스](/nolabs-ai-nono-agent-runtime-sandbox/) · [openappsec — ML WAF와 API 보안](/openappsec-ml-waf-api-security/) · [cloudflare/kitesurf — Workers 위 브라우저 엔진](/cloudflare-kitesurf-workers-browser-engine/) · [pydantic/monty — AI가 쓴 파이썬 코드를 1ms 만에 격리하는 Rust 샌드박스](/pydantic-monty-rust-python-sandbox/) · [NVIDIA/SkillSpector — 설치 전 AI 에이전트 스킬 보안 스캐너](/nvidia-skillspector-agent-skill-scanner/) · [Stop-Artex-Against — AI 공격 에이전트에 맞선 오픈 방어 키트](/stop-artex-against-agentic-defense/) · [Go chi 미들웨어·JWT #6](/go-chi-middleware-jwt-06/) · [Rust axum REST API 미들웨어 #6](/rust-axum-rest-api-middleware-06/)

> 기준: 저장소 메타데이터(★ 25,449 · 포크 886 · 구독자 97 · `open_issues_count` 445 = 열린 이슈 345 + 열린 PR 100 · 누적 이슈 799(닫힘 454) · 누적 PR 1,109(머지 810) · 공개 보안 권고 6건 · Discussions 244 · 생성 2025-03-18 02:35 KST · 기본 브랜치 `main` · 커밋 992개 · 브랜치 409개 · 태그 60개 · 릴리스 56개(안정 30·프리릴리스 26) · 최신 `main` 커밋 `f80b059` 2027-01-02 10:11 KST · `pushed_at` 2027-01-02 10:11 KST · 최신 릴리스 `v1.29.1` 2026-12-21 07:34 KST · 저장소 크기 31,405 KB · 기여자 204명 · Go 약 83.2%·TypeScript 4.6%·Shell 4.1%·JavaScript 3.5%·Rust 3.0%·templ 1.0% · MIT(`LICENSE` 1,067 B) · 주제 2개 · 2027-01-02 13:05 KST GitHub API 기준). 소스 통계는 로컬 클론(`f80b059`)에서 확인했습니다(`.go` 254개 파일 37,881줄, 테스트 118개 파일, 문서 63개, 워크플로 20개, 기본 정책 295줄, AI DENY UA 토큰 62개, 허용 크롤러 13개). 실측은 공식 `anubis-1.29.1-linux-amd64.tar.gz`(25,036,997 B, SHA-256 `14ee37ef…d29c7` = 릴리스 `DIGEST.sha256` 일치)의 `anubis 1.29.1` 정적 바이너리(47,300,768 B)로 `--version`·`--help`·`--healthcheck`, 로컬 백엔드(`127.0.0.1:3923`) 앞 리버스 프록시 기동, UA 10여 종 필터링, 챌린지 발급·Python PoW 풀이(난이도 2, 289회)·`pass-challenge` 302·Ed25519 JWT 쿠키 통과, IP/UA 바인딩 확인, 허니팟 페이지, `/metrics`, 지연·메모리 측정을 수행한 결과입니다. **실제 브라우저 JS PoW 완주, 헤드리스 우회 시도, WASM·Soteria·Meta Refresh 챌린지, Nginx/CDN/TLS 연동, 대규모 트래픽, GeoIP, `bbolt`·`s3api`·`valkey` 저장소, 다중 인스턴스 키 공유, 컨테이너·패키지 설치는 하지 않았습니다.**
