---
layout: post
title: "[오픈소스 추천] open-appsec — 머신러닝 2단계 탐지로 OWASP Top 10·제로데이를 선제 차단하는 오픈소스 웹·API 보안 엔진 (WAF · NGINX · Kong · APISIX · Envoy · Kubernetes)"
description: "머신러닝 2단계 탐지로 OWASP Top 10과 제로데이를 선제 차단하는 오픈소스 웹·API 보안 엔진(WAF). NGINX·Kong·APISIX·Envoy·Kubernetes 연동, basic·advanced 모델, detect→prevent 전환과 보안 주의점."
date: 2026-12-27 22:24:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "openappsec", "WAF", "API보안", "머신러닝보안", "Kubernetes"]
image:
  path: /images/openappsec-arch.png
  alt: "open-appsec 2단계 ML 탐지 아키텍처 — HTTP/S 요청의 IP·User-Agent·XFF·URL·JWT 식별자에서 공격 지표를 탐지하고, 정상 95~97%는 통과, 의심 3~5%는 User Behavior·Crowd Behavior·Trusted users·Application Content 분석 엔진을 거쳐 Risk Score로 허용 또는 차단"
permalink: /openappsec-ml-waf-api-security/
---

정적 시그니처(공격 문자열 목록)를 계속 갱신해서 막는 방식의 전통적인 웹 방화벽(WAF)은, 변형된 페이로드나 아직 알려지지 않은 제로데이 앞에서 늘 한 발 늦습니다. [openappsec/openappsec](https://github.com/openappsec/openappsec)은 그 전제를 바꾼 **머신러닝 기반 오픈소스 웹·API 보안 엔진**입니다. NGINX·Kong·APISIX·Envoy 같은 프록시나 API 게이트웨이, 그리고 Kubernetes의 Ingress·Istio에 애드온으로 붙어 트래픽을 검사합니다. 시그니처 업데이트 없이 OWASP Top 10과 제로데이 공격을 선제적으로 막는 것이 목표이고, 저장소 설명도 **"open-appsec is a machine learning security engine that preemptively and automatically prevents threats against Web Application & APIs. This repo include the main code and logic."** 입니다.

Check Point가 주도해 2022년에 공개한 이 프로젝트는 2026-12-27 기준 GitHub 별 **1,785개**·포크 **146개**·기여자 **20명**·커밋 **531개**, 최신 릴리스 **1.1.38**(2026-12-08 00:27 KST 게시)입니다. 저장소 주 언어는 **C++**, 라이선스는 **Apache-2.0**이고, 같은 핵심 기술 위에 기업용 **Check Point WAF**가 얹혀 있습니다. 이 글에서는 2단계 ML 탐지 구조가 실제로 어떻게 동작하는지, 어디에 붙여 쓰는지, 설치·운영 때 무엇을 조심해야 하는지 정리합니다.

> **이미지 안내**: 맨 위 대표 이미지는 저장소 README에 실린 open-appsec 아키텍처 다이어그램(원본 2198×958)입니다. 블로그 대표 이미지 칸(40:21 ≈ 1.90:1)에서 좌우가 잘리지 않도록 원본 위아래에 흰 여백을 98px씩 더해 2198×1154(40:21)로 맞췄고, 그림 내용은 원본 그대로입니다. 왼쪽 위 HTTP/S 요청에서 IP Addresses·User Agents·X-Forward-For Header·URLs and Parameters within queries·Identifiers within HTTP Request(In Header, or Cookies or JWT)를 뽑아 **Attack Indicators Detection**을 하고, 정상 요청 95~97%는 그대로 통과(Valid request), 의심 요청 3~5%만 **Advanced Analysis Engines**(User Behavior · Crowd Behavior · Trusted users · Application Content)로 보내 **Risk Score**를 계산합니다. Low Risk는 허용(초록 체크), High Risk는 차단(Prevent, 빨간 마이너스)으로 갈립니다. 왼쪽 아래에는 매칭된 공격 표본(`/avatar/?d=1.bp.blogspot.com/me.jpg/../../ssrfcanary.com`)과 지표별 점수(Indicator 1: 1.3, 2: 1.2, 3: 1.5, 4: 2.2)가 예시로 그려져 있습니다. 95~97%·3~5%는 README가 든 설명용 수치입니다.

## 3줄 핵심 요약

- **시그니처 없이 2단계 ML로 판정합니다**: 오프라인으로 수백만 요청(악성·정상)을 학습한 **지도 모델(supervised)**이 공격 지표를 보고, 의심스러우면 보호 환경의 실제 트래픽으로 실시간 학습되는 **비지도 모델(unsupervised)**이 URL·사용자 맥락까지 넣어 최종 신뢰 점수를 냅니다. 기본 제공 **basic 모델**은 Monitor-Only·테스트용, 더 정확한 **advanced 모델**은 포털 `my.openappsec.io`에서 내려받아 운영 환경에 권장합니다.
- **프록시·게이트웨이·K8s에 애드온으로 붙습니다**: Linux 설치 스크립트(nginx·Kong·APISIX), Docker 컨테이너(nginx·Kong·APISIX·Envoy·NGINX Proxy Manager·NPMplus), Kubernetes Helm 차트(Ingress NGINX·Kong·APISIX·Istio Ingress Gateway)를 지원합니다. 관리는 선언형 `local_policy.yaml`, K8s Helm/CRD/어노테이션, SaaS Web UI(`my.openappsec.io`) 중에서 고릅니다.
- **도입은 "관찰(detect-learn) → 학습 수준 확인 → 차단(prevent-learn)" 순서로**: 기본 정책이 `detect-learn`이고, 트래픽이 충분하면 2~3일 안에 학습이 자리 잡아 **Graduate** 수준에서 Critical·High 신뢰도부터 Prevent 전환을 권장합니다. 실패 시 통과시키는 **fail-open이 기본값**이고, IPS·안티봇·파일 보안·API 스키마 강제 등은 문서상 Check Point WAF(엔터프라이즈) 전용이라 community 에디션 범위를 먼저 확인해야 합니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [openappsec/openappsec](https://github.com/openappsec/openappsec) (기본 브랜치 `main` · 2022-10-27 01:15 KST 생성 · 커밋 531개 · 저장소 크기 약 97MB) |
| 별 · 포크 · 이슈/PR | ★ **1,785** · 포크 **146** · 열린 이슈 **47** · 열린 PR **4** (API `open_issues_count` 51) · 닫힌 이슈 253 · 닫힌 PR 105(병합 95) · 구독자 22 · 기여자 20명 — 2026-12-27 22:27 KST GitHub API 조회 기준 |
| 최신 버전 | **1.1.38** — 2026-12-08 00:27 KST 게시(생성 12-03 00:21 KST) · GitHub Releases 40개 · 태그 40개 · 최신 릴리스는 `prerelease: false` |
| 최근 푸시 | 2026-12-08 00:27 KST (`pushed_at` 2026-12-07T15:27:58Z · 기본 브랜치 최신 커밋 `c737e25` 2026-12-03 00:21 KST) |
| 언어 · 라이선스 | **C++**(주 언어, 약 6.65MB) · Shell · Mustache · C · CMake · Python · **Apache-2.0** (basic ML 모델 Apache-2.0, advanced ML 모델은 tar 안의 별도 ML Model License) |
| 배포·연동 | Linux 설치 스크립트 · Docker(에이전트·통합·NGINX·Kong·APISIX·Envoy 컨테이너) · Kubernetes Helm(Ingress NGINX·Kong·APISIX·Istio) · NGINX Proxy Manager·NPMplus |
| 관리 방식 | 선언형 `local_policy.yaml` · Kubernetes Helm 차트·CRD·어노테이션 · SaaS Web UI(`my.openappsec.io`) · 문서에 GraphQL API·Terraform 소개 |
| 공식 사이트·문서 | [openappsec.io](https://openappsec.io) · [docs.openappsec.io](https://docs.openappsec.io/) · [Playground 가상 랩](https://www.openappsec.io/playground) · [동영상 튜토리얼](https://www.openappsec.io/tutorials) |
| GitHub 주제 태그 | 15개 — `api-security`, `application-security`, `appsec`, `devsecops`, `kong`, `kubernetes`, `nginx`, `nginx-proxy-manager`, `owasp`, `owasp-top-ten`, `rate-limiting`, `security-tools`, `threat-prevention`, `waf`, `web-application-firewall` |

> **숫자 이야기**: GitHub API의 `open_issues_count` 51은 이슈와 PR을 합친 값입니다. 나눠 보면 **열린 이슈 47건 · 열린 PR 4건**이고, 닫힌 쪽은 **이슈 253건 · PR 105건(이 중 병합 95건)**입니다. 열린 PR 4건은 #447 "Reduce mainloop CPU usage while idle"(2026-07), #428 "error disclosure fix"(2026-05), #339 오타 수정(2025-08), #264 `geo_config.h` 수정(2025-03)으로, 오래된 커뮤니티 PR이 그대로 열려 있습니다. 열린 이슈 중 가장 최근은 #487(2026-12-22) "Istio 1.32: injector webhook returns 500, and no Envoy filter build above 1.36"이고, #485(오탐: JSON 값 안의 `audio/ogg; codecs=opus` MIME 파라미터를 RCE로 점수화), #484(몇 시간 뒤 설정 소실), #482(nginx -t가 stdin 로그 때문에 멈춤) 등이 최근 목록에 보입니다. 기여자는 REST contributors 기준 **20명**으로 상위는 `Pippin-Took1` 220커밋 · `WrightNed` 187커밋 · `Daniel-Eisenberg` 26커밋 · `bilbogh` 19커밋 · `roybarda` 15커밋 순입니다. 저장소를 만든 조직 [openappsec](https://github.com/openappsec)은 2022-06-12 생성된 공개 저장소 8개의 GitHub 조직입니다.

## 프로젝트 소개: "사용법을 배운 뒤, 정상 밖의 요청을 골라냅니다"

README는 open-appsec의 동작을 이렇게 요약합니다. **"open-appsec 엔진은 사용자가 웹 애플리케이션과 보통 어떻게 상호작용하는지 학습합니다. 그 정보로 정상 범위를 벗어난 요청을 자동으로 탐지하고, 추가 분석을 거쳐 악성인지 판단합니다."** 요청이 들어오면 먼저 HTTP 요청의 모든 부분(헤더·본문)을 디코딩하고 JSON·XML 구간을 뽑아내며 IP 기반 접근 제어를 적용합니다. 그다음 두 단계로 판정합니다.

### 2단계 ML 탐지 — 지도 모델 다음에 비지도 모델

1. **1단계(지도 모델, supervised)**: HTTP 요청에서 직접 뽑거나 페이로드에서 디코딩한 여러 변수 — 공격 지표(attack indicators), IP 주소, User-Agent, 핑거프린트 등 — 를 오프라인으로 학습된 모델에 넣어 전 세계에서 관측된 공격 패턴과 비교합니다. 여기서 정상이고 합법적인 요청으로 판단되면 그대로 애플리케이션으로 보냅니다.
2. **2단계(비지도 모델, unsupervised)**: 의심스럽거나 고위험으로 판단된 요청만, **보호 중인 환경의 트래픽으로 실시간 학습 중인 모델**이 다시 봅니다. 이 모델은 URL과 관련 사용자 같은 정보로 최종 신뢰 점수(confidence score)를 만들어 허용할지 차단할지 결정합니다.

문서는 이 구조를 **맥락 기반 머신러닝(Contextual Machine Learning, 문서 표현으로 "Patented")**이라 부르며 3단계로 설명합니다.

| 단계 | 하는 일 | 예시 |
| :--- | :--- | :--- |
| **1. 페이로드 디코딩** | URL·HTTP 헤더·JSON/XML 추출, base64 등 페이로드 정규화 | Log4Shell 공격 중 일부는 base64·이스케이프 인코딩으로 공백 문자를 넘겼음 |
| **2. 공격 지표 판정** | 오프라인 지도 학습으로 점수가 매겨진 공격 패턴(지표)과 패턴 조합의 점수 계산 | Log4Shell·Spring4Shell은 Command Injection·RCE·Probing 계열 지표 여러 개가 동시에 높게 나옴 |
| **3. 맥락 평가** | 지표만으로 끝내지 않고 **평판(reputation) · 애플리케이션 인지 · 사용자 입력 형식 학습 · 오탐 보정 계수**를 가중합해 최종 신뢰 점수를 만들고, 임계값을 넘으면 요청을 버림 | 관리자가 페이로드를 분류해 주는 선택형 지도 학습 모듈로 학습 가속 |

- **Source Identity(요청 주체 식별)**: ML 정확도는 "누가 보낸 요청인지" 구분할수록 올라갑니다. 자산별로 Source IP·X-Forwarded-For 헤더·헤더 키·**JWT 키(권장)**·쿠키(예: `oauth2_proxy`) 중에서 고릅니다.
- **Trusted Sources(신뢰 소스)**: 신뢰하는 IP·사용자 식별자를 등록하면 학습이 빨라집니다. 단, 문서는 "제외(exclusion) 수단이 아니라 학습을 돕는 수단"이라고 못박고, **최소 신뢰 사용자 수 기본값 3명**을 두어 한 소스가 "악성의 기준"이 되는 것을 막습니다.

### basic 모델 vs advanced 모델

| 구분 | basic 모델 | advanced 모델 |
| :--- | :--- | :--- |
| 받는 곳 | 저장소와 기본 설치에 포함 | 포털 [my.openappsec.io](https://my.openappsec.io) → **User Menu → Download Advanced ML Model** (`.tgz`) |
| 권장 환경 | **Monitor-Only·테스트** 환경 | **운영(Production)** — 더 정확 |
| 업데이트 | 설치본·저장소와 함께 | 포털에서 수시 갱신, 새 모델이 나오면 **이메일 안내** → 새 파일 받아 재배포 |
| 라이선스 | Apache-2.0 | tar 파일 안에 포함된 별도 **Machine Learning Model License** |

배포 방법은 환경마다 조금씩 다릅니다. Docker Compose는 `./open-appsec-advanced-model/open-appsec-advanced-model.tgz:/advanced-model/open-appsec-advanced-model.tgz:rw` 볼륨을 에이전트 컨테이너에 마운트합니다. Kubernetes는 `kubectl create configmap advanced-model-config --from-file open-appsec-advanced-model.tgz -n <namespace>` 뒤 에이전트 파드를 롤링 재시작합니다. Linux 내장(Linux-embedded) 에이전트는 `/advanced-model/open-appsec-advanced-model.tgz`에 복사한 뒤 `openappsec-ctl --stop-agent` → `tar -xzf /advanced-model/open-appsec-advanced-model.tgz -C /etc/cp/conf/waap` → `openappsec-ctl --start-agent` 순서입니다. 적용 여부는 `openappsec-ctl --status`나 Web UI **Agents** 탭에서 모델 종류·버전으로 확인합니다.

### 저장소 4개로 나뉜 구조

| 저장소 | 언어 | 역할 (README 설명) | 2026-12-27 조회 |
| :--- | :--- | :--- | :--- |
| [openappsec/openappsec](https://github.com/openappsec/openappsec) | **C++** | open-appsec의 본체 코드와 로직 | ★ 1,785 · 최근 푸시 12-08 |
| [openappsec/attachment](https://github.com/openappsec/attachment) | **C** | NGINX처럼 HTTP 데이터를 제공하는 프로세스와 에이전트 보안 로직을 연결 | ★ 31 · 최근 푸시 2026-08-26 |
| [openappsec/smartsync](https://github.com/openappsec/smartsync) | **Go** | 여러 에이전트 인스턴스의 학습 데이터를 상관 분석해 자산별 통합 학습 모델을 전달 | ★ 18 · 최근 푸시 2026-03-17 |
| [openappsec/smartsync-shared-files](https://github.com/openappsec/smartsync-shared-files) | **Go** | smartsync가 학습 데이터를 저장할 때 쓰는 물리 스토리지 인터페이스 | ★ 14 · 최근 푸시 2026-11-02 |

조직에는 이 밖에 WAF 성능 비교 도구 [waf-comparison-project](https://github.com/openappsec/waf-comparison-project)(★ 218, Python, Apache-2.0), NGINX Proxy Manager용 [open-appsec-npm](https://github.com/openappsec/open-appsec-npm)(★ 111, JavaScript, MIT), 공격 페이로드 모음 [mgm-web-attack-payloads](https://github.com/openappsec/mgm-web-attack-payloads)(★ 16, GPL-3.0), 로그 분석으로 지도 학습을 조정하는 [smartsync-tuning](https://github.com/openappsec/smartsync-tuning)(★ 2, Go)이 있습니다.

### 오픈소스 Community Edition과 Check Point WAF(엔터프라이즈)

공식 문서는 오픈소스 **open-appsec "Community Edition"**과, 같은 핵심 기술을 크게 확장한 엔터프라이즈 WAF **Check Point WAF**를 나눠 설명합니다. 문서상 커뮤니티 에디션에서 쓸 수 있는 대표 범위는 ML 기반 웹 공격 방어(WAF), ML 기반 API 보안, 소스 IP·X-Forwarded-For 기준 **Rate Limit**, 인증서를 직접 넣는 HTTPS 트래픽 검사, 선언형/K8s/로컬 관리 등입니다. 반면 **IPS(2,800+ 웹 CVE 시그니처) · 안티봇 · 파일 보안 · API 스키마 강제 · JWT/쿠키/헤더 키 기반 Rate Limit** 등은 각 기능 문서에 **"Check Point WAF 또는 (폐지된) open-appsec Premium Edition 전용"**이라고 표시돼 있습니다. 도입 전에 [무엇이 무료인지](https://docs.openappsec.io/what-is-open-appsec)부터 확인하세요.

### 같은 카테고리 글의 Dynamic Immunity와 무엇이 다른가

어제 소개한 [Dynamic Immunity](/dynamic-immunity-ai-runtime-defense/)도 오픈소스 WAF를 내세우지만 방향이 다릅니다. Dynamic Immunity는 **요청 판정은 결정론적 규칙**이 하고 **LLM(Claude 등)이 미탐·오탐을 보고 새 규칙을 제안**하는 2026-12 공개 pre-release(★ 94)입니다. open-appsec은 **요청마다 로컬 ML 모델이 직접 점수를 내는** 2022년 공개 C++ 엔진(★ 1,785, v1.1.38)이라, 외부 LLM 호출·API 키·별도 모델 비용 없이 동작한다는 점이 가장 큰 차이입니다.

## 어디에 쓰면 좋을까? (주요 활용처)

- **NGINX·Kong·APISIX 뒤의 웹 서비스·API**: 이미 쓰는 리버스 프록시나 API 게이트웨이에 attachment로 붙습니다. 리버스 프록시 없이 같은 서버에서 앱을 직접 서빙한다면, 문서는 앱 포트를 높은 포트로 옮기고 노출 포트에서 그 높은 포트로 가는 프록시 규칙을 추가하라고 안내합니다(open-appsec은 프록시가 중계하는 트래픽에 붙기 때문).
- **Kubernetes Ingress·서비스 메시**: Ingress NGINX는 Helm 차트 하나로 Ingress Controller와 에이전트를 함께 배포하고, Kong은 네이티브 Lua 플러그인을 웹훅 인젝터 차트로, APISIX는 확장 Helm 차트로, Istio Ingress Gateway는 K8s 웹훅으로 에이전트 컨테이너와 Envoy attachment 필터를 자동 주입합니다.
- **Docker·홈랩·소규모 서비스**: NGINX·Kong·APISIX·Envoy용 attachment 포함 컨테이너와 NGINX 하나로 합친 **unified 컨테이너**가 있고, NGINX Proxy Manager(NPM)·NPMplus와의 통합도 있습니다. 이미 노출한 NPM 관리 화면에서 함께 관리할 수 있습니다.
- **GitOps·Infra-as-Code**: Linux·Docker는 `local_policy.yaml` 한 파일로 선언형 관리가 가능하고, Kubernetes는 Helm 차트의 CRD·어노테이션으로 관리합니다. 문서는 GraphQL API·Terraform 활용도 소개합니다.
- **여러 클러스터·자산의 중앙 가시성**: SaaS Web UI(`my.openappsec.io`)로 자산·정책 관리, 클라우드 로깅, 대시보드, 이벤트 분석, 다중 배포 관리를 합니다. 정책은 선언형으로 두고 SaaS는 가시성·이벤트 분석에만 쓰는 조합도 가능합니다.
- **도입 전 검증·학습**: [Playground 가상 랩](https://www.openappsec.io/playground)에서 실습할 수 있고, 조직의 [WAF Comparison Project](https://github.com/openappsec/waf-comparison-project)로 우리 환경·다른 WAF와 같은 데이터셋으로 비교 측정할 수 있습니다.
- **간단한 요청 폭주 제한**: 커뮤니티 에디션에서도 URI별 Rate Limit을 소스 IP·X-Forwarded-For 기준으로 걸 수 있습니다(Detect/Learn·Prevent·Inactive 모드).

## 어떻게 쓰는지 (Linux · Docker · Kubernetes/Helm · 관리 방식)

### 1) Linux — 설치 스크립트 한 줄

사전 요구 사항은 **root 권한**, `wget`, `/tmp` 실행 권한, 그리고 **지원 OS에 맞는 NGINX·Kong·APISIX가 이미 설치돼 있을 것**입니다.

```bash
wget https://downloads.openappsec.io/open-appsec-install && chmod +x open-appsec-install
./open-appsec-install --auto
```

- `--auto`는 기존 NGINX/Kong/APISIX 설정에 attachment를 추가·활성화하고, 기본 **로컬 선언형 설정**(`/etc/cp/conf/local_policy.yaml`)으로 에이전트를 설치합니다. `./open-appsec-install -h`로 옵션을 볼 수 있습니다.
- SaaS Web UI와 바로 연결하려면 `--token <token>`(포털에서 만든 배포 프로필 토큰), `--email <email>`, `registered_server` 옵션을 붙입니다.
- Kong은 **Lua 기반 attachment 플러그인(베타)** 이 새 방식입니다. `luarocks`로 플러그인을 먼저 설치하고 설치 스크립트에 `--kong-plugin`을 붙이며, Kong 설정(`kong.conf`)에 `plugins = bundled,open-appsec-waf-kong-plugin`을 추가합니다. 기존 전통 attachment 플러그인은 향후 대체된다고 안내합니다.
- 직접 빌드한 패키지를 쓸 때는 README의 세 스크립트를 씁니다: `install-cp-nano-agent.sh --install --hybrid_mode`, `install-cp-nano-service-http-transaction-handler.sh --install`, `install-cp-nano-attachment-registration-manager.sh --install`.
- **지원 NGINX 버전을 먼저 확인하세요.** [호환성 목록](https://downloads.openappsec.io/packages/supported-nginx.txt)은 OS 릴리스별로 미리 컴파일된 attachment를 나열합니다. 1.1.38 기준으로는 Debian 12(bookworm) 53개(1.22.1-9+deb12u12 ~ 1.31.9-1-bookworm), Debian 13(trixie) 33개(~ 1.31.9-1-trixie), Ubuntu 24.04(noble) 48개(1.24.0-2ubuntu7.21 ~ 1.31.9-1-noble), Ubuntu 22.04(jammy) 62개, RHEL 9 84개(~ 1.31.9-1.el9.ngx), RHEL 8 83개, CentOS 7 43개(~ 1.27.0-2.el7.ngx) 등이며, 목록에 없는 버전은 attachment를 소스에서 직접 빌드해야 합니다.

### 2) Docker — 에이전트 컨테이너 + attachment 컨테이너

공식 이미지는 NGINX·Kong·APISIX·Envoy용 attachment 포함 컨테이너와, NGINX·attachment·에이전트를 한 컨테이너에 넣은 **unified 이미지**(1.1.38은 NGINX 1.30.8 포함)를 제공합니다. 분리 배포에서는 에이전트 컨테이너를 아래처럼 띄웁니다.

```bash
docker run -d --name=agent-container --ipc=host \
  -v=/home/admin/agent/conf:/etc/cp/conf \
  -v=/home/admin/agent/data:/etc/cp/data \
  -v=/home/admin/agent/logs:/var/log/nano_agent \
  -e registered_server='nginx' -it agent-docker /cp-nano-agent --standalone
```

- **`--ipc=host`는 필수**입니다. 에이전트가 보호 대상 attachment(NGINX 등)와 공유 메모리로 통신하기 때문입니다.
- `registered_server`는 `nginx`·`Kong`·`KongLua`·`APISIX`·`Envoy` 중 고릅니다. 정책을 로컬에서 관리하면 `--standalone`, SaaS 포털 토큰으로 관리하면 `--token <token>`을 씁니다.
- `conf`·`data`·`logs` 볼륨은 재시작·업그레이드·크래시 후 상태를 유지하려면 붙입니다. Docker Compose 예시와 advanced 모델 마운트 방법은 [Docker 시작 문서](https://docs.openappsec.io/getting-started/start-with-docker)에 있습니다.

### 3) Kubernetes / Helm

| 대상 | 배포 방법 |
| :--- | :--- |
| **Ingress NGINX** | Ingress Controller와 open-appsec 에이전트를 함께 넣은 확장 Helm 차트(신규 흐름 beta) 또는 기존 차트에 주입하는 웹훅 방식 |
| **Kong API Gateway** | 권장 방식은 **네이티브 Lua 기반 attachment 플러그인 + 인젝터 Helm 차트**(K8s 웹훅으로 Kong 파드에 에이전트 컨테이너 주입). 확장 Helm 차트(1세대 NGINX attachment)도 있으나 곧 폐지 예정 |
| **APISIX API Gateway** | 공식 APISIX Helm 차트를 확장해 게이트웨이 컨테이너에 attachment, 같은 파드 사이드카로 에이전트를 넣는 Helm 차트 |
| **Istio Ingress Gateway** | K8s 웹훅으로 Istio Ingress Gateway 파드에 에이전트 컨테이너를 자동 주입하고, Envoy 기반 `istio-proxy`에 attachment 필터 추가 |

- 로컬·선언형 관리를 위해 **CRD 배포** 옵션을 따로 제공하며, Kubernetes 어노테이션으로 정책을 지정할 수 있습니다. Helm 차트의 자세한 옵션은 [Kubernetes 시작 문서](https://docs.openappsec.io/getting-started/start-with-kubernetes)에 있습니다.
- 1세대 Helm 차트는 "곧 폐지 예정"으로 표시돼 있으니 신규 설치는 새 차트·웹훅 방식으로 시작하세요.

### 4) 관리 방식 — 정책 파일, 모드, 학습 수준

Linux·Docker의 기본 선언형 정책 파일은 `/etc/cp/conf/local_policy.yaml`이고, 설치 직후 기본값은 모든 웹 자원에 대해 **`policies.default.mode: detect-learn`**(탐지·학습)입니다. 자산(특정 hostname·hostname-path·path)별 **specific rule**을 만들어 `detect-learn`으로 시작하고, 로그에서 신뢰가 쌓이면 `prevent-learn`(차단·학습)으로 바꾸는 것이 권장 흐름입니다. 정책을 고친 뒤에는 `open-appsec-ctl`로 적용합니다.

- **모드**: `detect-learn`(Learn/Detect, Monitor-Only)은 **로그만** 남기고, `prevent-learn`(Prevent)은 차단합니다. 설정은 상위 practice의 `override-mode`가 `as-top-level`일 때 상속됩니다.
- **학습 수준(Learning Level)**: Web UI **Learn** 탭에서 최근 7일 학습 통계, 경과 시간, 학습 수준, 권장 조치를 봅니다. 트래픽이 충분하면 보통 **2~3일** 안에 학습이 자리 잡고, 수준이 **Graduate**가 되면 **Critical 신뢰도 이벤트 먼저, 그다음 High 이상**에 대해 Prevent 전환을 권장합니다. Master·PhD 수준은 **Trusted Sources 구성이 필요**합니다.
- **튜닝 제안(Tuning Suggestions)**: 엔진이 "이 이벤트가 악성인지 정상인지 봐 달라"고 제안하면 관리자가 분류해 줄 수 있습니다. 필수는 아니지만 학습 정확도를 더 빨리 올립니다.
- **SaaS Web UI**: 아래 화면은 README에 실린 Web UI(자산 편집 화면)로, 자산 이름 `New Asset`·URL `http://example.com`의 예시 화면입니다.

![open-appsec SaaS Web UI 자산 편집 화면 — General, Web Attacks, API Protection, Anti Bot, Rate Limit, Custom Rules And Exceptions, Events, Learn 탭과 Practices(Web Attacks·IPS·File Security·Snort·Schema Validation·Rate Limit), Source Identity, Trusted Sources(최소 3개) 설정](/images/openappsec-ui.png)

- **Playground**: [openappsec.io/playground](https://www.openappsec.io/playground)의 가상 랩에서 설치 전에 직접 만져 볼 수 있습니다.

## 보안 · 운영 시 꼭 챙길 주의사항

- **관찰(detect-learn)에서 시작하세요.** 기본 정책은 `detect-learn`이지만, 설치 직후 바로 `prevent-learn`으로 바꾸면 학습 전 오탐으로 정상 업무가 막힐 수 있습니다. 자산별로 detect-learn 로그로 정상 요청을 확인하고, Learn 탭의 학습 수준이 **Graduate**에 도달했을 때 Critical → High 이상 순서로 Prevent를 켜세요. 학습 기간은 트래픽 양과 다양성에 따라 달라지며, 문서 기준 "충분한 트래픽이 있는 앱이라면 2~3일"입니다.
- **운영 환경에는 advanced ML 모델을 쓰고, 계정·업데이트 절차를 준비하세요.** advanced 모델은 기본 설치에 없어서 **포털(`my.openappsec.io`) 계정 → User Menu → Download Advanced ML Model**로 내려받아야 합니다. 모델이 갱신되면 이메일이 오고, 새 `.tgz`를 받아 Docker 볼륨·K8s ConfigMap·Linux `/etc/cp/conf/waap`에 다시 배포해야 합니다. 모델 파일은 tar 안의 **별도 ML Model License**를 먼저 읽어 보세요(basic 모델은 Apache-2.0).
- **SaaS Web UI 연결 시 토큰과 데이터 범위를 확인하세요.** 연결에는 포털에서 만든 프로필 토큰(`--token`)을 쓰고, 이벤트·로그·정책이 클라우드로 올라갑니다. 정책 관리만 로컬 선언형으로 두고 SaaS는 가시성·이벤트 분석에만 쓰는 조합도 가능하니, 사내 데이터 분류 기준에 맞게 고르세요. `--email`·`registered_server` 등 설치 옵션에 실제로 쓰는 이메일·서버 종류를 정확히 넣어야 프로필과 자산이 맞게 묶입니다.
- **fail-open이 기본값입니다.** attachment는 요청·응답마다 전체 **3,000ms**(헤더·URL 등 구간별 최대 150ms)까지 판정을 기다리고, 판정이 오지 않으면 요청을 그대로 통과시킵니다. 20초 안에 5번 연속 실패하면 **투명 모드(transparency mode)** 로 단계별 1분 → 5분 → 10분간 통과시키고, 에이전트 CPU가 5초 샘플 **6회 연속(30초) 85% 초과**면 fail-open에 들어가 **6회 연속 60% 미만**이 될 때까지 유지합니다. 내부 오류 때도 기본은 허용입니다. 가용성 우선 설계라는 뜻이므로, 금융처럼 차단이 꼭 필요한 구간이라면 이 동작을 업무·규제 관점에서 검토하고 알림(Notifications)을 모니터링하세요.
- **지원 OS·NGINX 버전을 맞추세요.** 같은 1.1.38도 NGINX 1.30.8 지원은 Debian·RHEL·Ubuntu의 지원 릴리스에 한하고, [호환성 목록](https://downloads.openappsec.io/packages/supported-nginx.txt)에 없는 버전은 attachment를 따로 빌드해야 합니다. NGINX를 올릴 때 attachment 호환성부터 확인하세요. 문서상 **SELinux Enforced 모드는 미지원**(설치 등록 실패 가능), **Fedora는 임시 미지원**(Docker 배포 권장), 컨테이너 에이전트 1.1.9 이하는 1.1.21+로 바로 업그레이드할 수 없습니다. Linux 설치는 root·wget·`/tmp` 실행 권한이 필요하고, Docker 에이전트는 `--ipc=host` 공유 메모리를 씁니다.
- **Source Identity·Trusted Sources를 신뢰 경계에 맞게 설계하세요.** X-Forwarded-For를 쓰면 앞단 프록시·ALB 홉 주소를 정확히 넣어야 하고, 헤더·쿠키·JWT 키는 신뢰하는 프록시에서만 주입되도록 해야 합니다. Source Identity가 설정과 맞지 않으면 요청은 **소스 IP로 대체**되어(Rate Limit 문서 기준) 같은 IP 뒤 사용자들이 한 명으로 취급될 수 있습니다. Trusted Sources "최소 사용자 수" 기본값 3은 유지하는 편이 안전합니다.
- **문서에 적힌 제약을 알아 두세요.** 선언형 모드 예외는 `=` 연산자만 지원하고 자산당 예외 1개, 로그 트리거의 "Response body"를 켜면 트래픽에 영향을 줄 수 있으며, 와일드카드 자산에서는 튜닝 제안의 "View Logs"가 이벤트 데이터를 보여 주지 않습니다. 커뮤니티 에디션의 Rate Limit 소스 식별자는 IP·X-Forwarded-For만 지원하고, IPS·안티봇·파일 보안·API 스키마 강제 등은 Check Point WAF(또는 폐지 예정 Premium) 전용입니다.
- **커뮤니티 PR 처리와 열린 이슈를 보세요.** 오픈소스 커뮤니티 PR 중 #264(2025-03)·#339(2025-08)·#428(2026-05)·#447(2026-07)가 그대로 열려 있고, 최근 이슈에는 Istio 1.32 인젝터 웹훅 500(#487), 오탐 사례(#485), 설정 소실(#484), NPM 통합 메모리 누수(#470, 1.1.36) 등이 있습니다. 운영 반영 전에 [이슈 목록](https://github.com/openappsec/openappsec/issues)과 최신 릴리스 노트를 훑고, 우리 조합(Istio 버전·NGINX 버전·NPM 등)에서 재현되는지 확인하세요.
- **벤치마크는 제조사 자체 비교입니다.** 문서·블로그의 WAF 비교는 제조사(open-appsec/Check Point)가 공개한 연례 비교이고, 공개 데이터셋 수도 저장소 README(정상 1,040,242건·실제 웹사이트 185개·12개 카테고리, 악성 73,924건)와 문서/블로그(실제 웹사이트 692개·14개 카테고리, 악성 74,284건)가 서로 다릅니다. 수치를 인용할 때 출처와 시점을 밝히고, 가능하면 [WAF Comparison Project](https://github.com/openappsec/waf-comparison-project) 도구로 우리 서비스 표본을 직접 테스트하세요.
- **보안 신고·감사·라이선스**: 취약점은 공개 이슈가 아니라 **security-alert@checkpoint.com**으로 보내고, 24시간 안에 접수 확인 메일을 준다고 SECURITY.md에 적혀 있습니다. 저장소에는 2022년 9~10월 독립 제3자(LEXFO) 감사 보고서 PDF가 있지만 3년 넘은 자료이니 현재 버전의 보증으로 보지 마세요. 라이선스는 Apache-2.0(엔진·basic 모델), advanced 모델은 별도 라이선스, 엔터프라이즈 기능은 [Check Point WAF](https://www.openappsec.io/pricing) 계약 영역입니다.

## 오늘의 실무 포인트 (인사이트)

**첫째, "시그니처 없는 WAF"의 성패는 모델보다 학습 환경 설계에 있습니다.** open-appsec은 요청마다 공격 지표 점수와 맥락 점수를 계산해 정상 요청 95~97%를 바로 통과시키고 의심스러운 3~5%만 깊게 봅니다. 이 구조가 잘 돌아가려면 요청 주체를 정확히 식별해야 합니다. 문서가 JWT 키를 권장하고 Trusted Sources 최소 사용자 수를 기본 3명으로 둔 이유가 여기 있습니다. 금융 서비스처럼 로그인 사용자·토큰이 명확한 구간은 유리하지만, 비인증 API·봇 트래픽 구간은 "누가 보냈는지"가 흐릿해 오탐·미탐이 커질 수 있으니 **자산을 사용자 식별이 가능한 경계 단위로 나누고, Source Identity를 먼저 검증**하는 것이 도입의 첫 단추입니다.

**둘째, 도입 절차를 "관찰 → 학습 수준 → 제한적 Prevent"로 못 박아 두면 운영 부담이 줄어듭니다.** 기본이 `detect-learn`이고, 2~3일 이상 트래픽을 본 뒤 Graduate 수준에서 Critical → High 이상 순서로 켜게 돼 있습니다. 여기에 advanced 모델(포털 계정·이메일 등록·갱신 시 재배포)과 fail-open 기본값(3초 대기, 연속 실패 시 1·5·10분 투명 모드, CPU 85%/30초 시 fail-open)을 더하면, 이 제품은 **가용성을 우선하는 보안 레이어**라는 성격이 분명합니다. 차단 강도를 높이고 싶다면 먼저 advanced 모델과 신뢰 소스·식별자 구성을 끝내고, 커뮤니티 에디션과 Check Point WAF의 경계(IPS·안티봇·파일 보안·스키마 강제)를 예산·요구사항과 맞춰 보세요.

**셋째, 실무 관점에서 숫자는 출처를 붙여 검증하세요.** 최신 1.1.38(2026-12-08 KST)은 NGINX 1.30.8 지원, 설정이 없는 요청에서의 엔진 크래시 수정, 학습 엔진 키 수 상한(메모리 증가 방지)처럼 운영에서 바로 의미 있는 수정이 들어간 버전입니다. 반면 저장소는 최근 3주간 기본 브랜치 커밋이 없고, 열린 이슈 47건과 오래된 커뮤니티 PR 4건이 남아 있으며, WAF 효능 비교는 제조사 자체 자료이고 데이터셋 수치도 문서마다 다릅니다. 도입 검토라면 ① 우리 NGINX·K8s 버전이 호환성 목록·최근 이슈에 걸리는지 확인, ② Playground 또는 detect-learn 파일럿으로 2~3일 학습 후 오탐·성능 측정, ③ advanced 모델 라이선스와 SaaS 데이터 범위 검토, ④ WAF Comparison Project로 우리 표본 비교 — 네 가지를 먼저 끝내는 것이 좋습니다.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요? 회사에서 상업적으로 써도 되나요?

네. 엔진과 **basic ML 모델**은 **Apache-2.0**이라 상업적 사용·수정·재배포가 가능합니다. 다만 **advanced ML 모델**은 포털에서 내려받는 tar 안에 **별도의 Machine Learning Model License**가 붙어 있고, IPS(2,800+ 웹 CVE)·안티봇·파일 보안·API 스키마 강제·JWT/쿠키/헤더 기반 Rate Limit 등은 문서상 **Check Point WAF(엔터프라이즈) 또는 폐지 예정인 Premium Edition 전용**입니다. [요금 페이지](https://www.openappsec.io/pricing)와 각 기능 문서의 "available exclusively with a Check Point WAF" 표기를 확인하세요.

### Q. 시그니처 업데이트 없이 어떻게 제로데이를 막나요?

요청마다 **지도 모델**이 오프라인으로 학습한 공격 지표 점수를 내고, 의심스러우면 해당 환경의 트래픽으로 실시간 학습된 **비지도 모델**이 URL·사용자 맥락을 더해 최종 점수를 냅니다. 문서는 Log4Shell·Spring4Shell 같은 제로데이를 시그니처 업데이트 없이 막았다고 설명합니다. 다만 완전한 무지도 학습은 아니고, 1단계는 정적 시그니처 대신 "지도 학습된 공격 지표"에 의존하므로 지표 학습에 포함되지 않은 새로운 유형은 비지도 모델과 맥락 점수가 판단해야 합니다. Basic 모델은 Monitor-Only·테스트용, **운영에는 advanced 모델**이 권장됩니다.

### Q. Detect(관찰)에서 Prevent(차단)로 언제, 어떻게 옮기나요?

새 자산은 **detect-learn**으로 먼저 운영합니다. 충분한 트래픽이 있으면 보통 **2~3일** 안에 학습 수준이 올라가고, Web UI **Learn** 탭의 학습 수준·권장 조치·튜닝 제안을 확인해 **Graduate** 수준에 이르면 **Critical 신뢰도 → High 이상** 순서로 `prevent-learn`으로 바꿉니다. Declarative `/etc/cp/conf/local_policy.yaml`에서는 해당 자산 specific rule의 `mode`를 바꾸고 `open-appsec-ctl`로 적용합니다. Master·PhD 수준은 Trusted Sources를 구성해야 도달합니다. 학습 수준은 고정된 시간이 아니라 트래픽 양·다양성·신뢰 소스 수 등에 따라 달라집니다.

### Q. 어떤 환경에 설치할 수 있나요?

**Linux**는 root·`wget`·`/tmp` 실행 권한이 있고 지원 OS에 NGINX·Kong·APISIX가 설치된 상태에서 `open-appsec-install --auto`로 설치합니다. **Docker**는 NGINX·Kong·APISIX·Envoy용 attachment 포함 이미지와 NGINX unified 컨테이너, NGINX Proxy Manager·NPMplus 연동을 제공합니다. **Kubernetes**는 Ingress NGINX·Kong(Lua 플러그인+인젝터)·APISIX·Istio Ingress Gateway용 Helm 차트를 제공합니다. NGINX는 [호환성 목록](https://downloads.openappsec.io/packages/supported-nginx.txt)에 있는 OS·버전만 미리 컴파일된 attachment를 쓰고, 없으면 소스 빌드가 필요합니다. SELinux Enforced는 미지원, Fedora는 임시 미지원(Docker 권장)입니다.

### Q. basic 모델과 advanced 모델의 차이가 뭔가요? 어떻게 바꾸나요?

basic 모델은 저장소·기본 설치에 포함되며 Monitor-Only·테스트용으로 권장됩니다. advanced 모델은 더 정확해 **운영 환경 권장**이고, `my.openappsec.io` → **User Menu → Download Advanced ML Model**에서 받습니다. 갱신되면 이메일이 오고, Docker는 볼륨 마운트, Kubernetes는 `advanced-model-config` ConfigMap 생성 후 파드 재시작, Linux 내장 에이전트는 `/etc/cp/conf/waap`에 압축을 풀고 에이전트를 재시작합니다. 적용 여부는 `openappsec-ctl --status` 또는 Web UI Agents 탭에서 모델 종류·버전으로 확인합니다.

### Q. 운영 중 장애가 나면 트래픽이 막히나요?

기본은 **fail-open**입니다. attachment는 요청·응답마다 총 3,000ms(구간별 최대 150ms)까지 판정을 기다리고, 오지 않으면 통과시킵니다. 20초에 5번 연속 실패하면 1분 → 5분 → 10분의 투명 모드로 들어가고, 에이전트 CPU가 30초(5초 샘플 6회 연속) 85%를 넘으면 60% 미만이 6회 연속 될 때까지 fail-open을 유지합니다. 내부 오류도 기본 허용입니다. 이 동작은 프로필(Agents Profile)의 **Behavior Upon Failure**에서 조정·확인하고, 알림 로그를 모니터링하세요. 반대로 "장애 시 차단(fail-close)"이 필요하다는 규제·정책이 있다면 이 기본값과 충돌하므로 도입 전에 결정해야 합니다.

## 공식 링크 모음

- GitHub 저장소: [https://github.com/openappsec/openappsec](https://github.com/openappsec/openappsec) · [조직 openappsec](https://github.com/openappsec)
- 릴리스: [1.1.38](https://github.com/openappsec/openappsec/releases/tag/1.1.38) · [1.1.36에서 1.1.38까지 변경 비교](https://github.com/openappsec/openappsec/compare/1.1.36...c737e255c5f0c520cee99ab6b6df51c5f4e355a2) · [NGINX attachment 호환성 목록](https://downloads.openappsec.io/packages/supported-nginx.txt) · [Linux 설치 스크립트](https://downloads.openappsec.io/open-appsec-install) · [agent 컨테이너](https://github.com/orgs/openappsec/packages/container/package/agent) · [agent-unified(NGINX 1.30.8) 컨테이너](https://github.com/orgs/openappsec/packages/container/package/agent-unified)
- 관련 저장소: [attachment](https://github.com/openappsec/attachment) · [smartsync](https://github.com/openappsec/smartsync) · [smartsync-shared-files](https://github.com/openappsec/smartsync-shared-files) · [waf-comparison-project](https://github.com/openappsec/waf-comparison-project) · [open-appsec-npm](https://github.com/openappsec/open-appsec-npm) · [mgm-web-attack-payloads](https://github.com/openappsec/mgm-web-attack-payloads) · [smartsync-tuning](https://github.com/openappsec/smartsync-tuning)
- 공식 사이트·문서: [openappsec.io](https://openappsec.io) · [docs.openappsec.io](https://docs.openappsec.io/) · [What is open-appsec?](https://docs.openappsec.io/what-is-open-appsec) · [Contextual Machine Learning](https://docs.openappsec.io/concepts/contextual-machine-learning) · [Playground](https://www.openappsec.io/playground) · [튜토리얼](https://www.openappsec.io/tutorials) · [요금](https://www.openappsec.io/pricing) · [SaaS 포털 my.openappsec.io](https://my.openappsec.io)
- 설치·관리 문서: [Getting Started](https://docs.openappsec.io/getting-started/getting-started) · [Start With Linux](https://docs.openappsec.io/getting-started/start-with-linux) · [Linux 설치](https://docs.openappsec.io/getting-started/start-with-linux/install-open-appsec-for-linux) · [로컬 정책 파일(Linux)](https://docs.openappsec.io/getting-started/start-with-linux/configuration-using-local-policy-file-linux) · [Start With Docker](https://docs.openappsec.io/getting-started/start-with-docker) · [Start With Kubernetes](https://docs.openappsec.io/getting-started/start-with-kubernetes) · [SaaS Web UI](https://docs.openappsec.io/getting-started/using-the-web-ui-saas) · [NGINX Proxy Manager](https://docs.openappsec.io/integrations/nginx-proxy-manager) · [NPMplus](https://docs.openappsec.io/integrations/npmplus) · [Release Notes](https://docs.openappsec.io/release-notes)
- ML·운영 문서: [Advanced ML 모델 사용](https://docs.openappsec.io/getting-started/using-the-advanced-machine-learning-model) · [학습 추적과 Detect→Prevent 전환](https://docs.openappsec.io/how-to/configuration-and-learning/track-learning-and-move-from-learn-detect-to-prevent) · [정확도를 위한 Contextual ML 설정](https://docs.openappsec.io/how-to/configuration-and-learning/configure-contextual-machine-learning-for-best-accuracy) · [실패 시 동작(Fail-Open)](https://docs.openappsec.io/setup-instructions/setup-behavior-upon-failure) · [Rate Limit](https://docs.openappsec.io/additional-security-engines/rate-limit) · [IPS(Check Point WAF 전용)](https://docs.openappsec.io/additional-security-engines/intrusion-prevention-system-ips) · [WAF Comparison Project 문서](https://docs.openappsec.io/references/waf-comparison-project) · [2026 WAF 비교 블로그(제조사)](https://www.openappsec.io/post/best-waf-solutions-in-2026-real-world-comparison)
- 보안·라이선스·기여: [SECURITY.md](https://github.com/openappsec/openappsec/blob/main/SECURITY.md) · [LEXFO 코드 감사 보고서(2022)](https://github.com/openappsec/openappsec/blob/main/LEXFO-CHP20221014-Report-Code_audit-OPEN-APPSEC-v1.2.pdf) · [LICENSE](https://github.com/openappsec/openappsec/blob/main/LICENSE) · [CONTRIBUTING.md](https://github.com/openappsec/openappsec/blob/main/CONTRIBUTING.md) · [CII Best Practices](https://bestpractices.coreinfrastructure.org/projects/6629) · [이슈](https://github.com/openappsec/openappsec/issues) · [PR](https://github.com/openappsec/openappsec/pulls)

> 기준: 저장소 메타데이터(별 1,785 · 포크 146 · 열린 이슈 47 · 열린 PR 4 · API `open_issues_count` 51 · 닫힌 이슈 253 · 닫힌 PR 105 중 병합 95 · 구독자 22 · 기여자 20명 · 커밋 531개 · 생성 2022-10-27 01:15 KST · `pushed_at` 2026-12-08 00:27 KST · 최신 커밋 `c737e25` 2026-12-03 00:21 KST · 릴리스 40개 · 최신 1.1.38 게시 2026-12-08 00:27 KST · Apache-2.0 · 주제 태그 15개)는 2026-12-27 22:27 KST GitHub API 조회 값입니다. 기능·명령·제약·보안 내용은 같은 날 저장소의 `README.md`, `SECURITY.md`, 1.1.38 릴리스 노트, `supported-nginx.txt`, 공식 문서([docs.openappsec.io](https://docs.openappsec.io/)), [waf-comparison-project](https://github.com/openappsec/waf-comparison-project) README와 2026 WAF 비교 글을 확인해 정리했습니다. 수치와 기능은 이후 바뀔 수 있습니다.
