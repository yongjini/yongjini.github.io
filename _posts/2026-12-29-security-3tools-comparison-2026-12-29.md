---
layout: post
title: "[비교 가이드] Dynamic Immunity vs open-appsec vs Presidio — AI·웹·개인정보 방어 오픈소스 3종 선택 기준"
description: "웹·API 입구는 open-appsec, AI 에이전트·서버 런타임은 Dynamic Immunity, LLM 입출력 개인정보 마스킹은 Presidio. 방어 계층·라이선스·성숙도·한국어 지원을 비교하고 상황별 선택 기준과 다층 방어 조합, 도입 체크리스트를 정리했습니다."
date: 2026-12-29 09:20:00 +0900
categories: ["보안 동향"]
tags: ["보안", "오픈소스", "WAF", "개인정보보호", "런타임방어", "비교가이드"]
image:
  path: /images/security-3tools-comparison-2026-12-29.png
  alt: "어두운 네이비 배경에 시안·에메랄드 빛으로 겹겹이 둘러싼 세 겹의 방패 레이어 — 바깥 네트워크 입구 방패, 가운데 서버 런타임 방패, 안쪽 개인정보 보호 핵을 상징하는 추상 일러스트"
---

최근 "AI 시대의 보안"이라는 이름으로 소개되는 오픈소스는 많지만, 실제로 어디를 지키는 도구인지 나눠 보면 역할이 꽤 다릅니다. [Dynamic Immunity](/dynamic-immunity-ai-runtime-defense/)는 AI 에이전트와 서버 런타임 앞에서 요청·도구 호출을 실행 전에 검사하는 **런타임 방어 엔진**이고, [open-appsec](/openappsec-ml-waf-api-security/)은 NGINX·Kong·Kubernetes 앞단에서 머신러닝으로 공격 요청을 걸러내는 **웹·API 보안 엔진(WAF)**이며, [Presidio](/presidio-pii-detection-anonymization/)는 LLM·RAG·데이터 파이프라인으로 넘어가는 문장과 문서에서 **개인정보(PII)를 탐지·비식별화하는 SDK**입니다.

이 글은 세 프로젝트의 기존 심층 리뷰를 2026-12-29 기준으로 다시 묶어, **어떤 경계를 지키는 도구인지, 무엇이 되고 무엇이 아직 안 되는지, 어떤 상황에서 무엇을 골라야 하는지**를 한 장으로 비교합니다. 수치는 각 리뷰 작성 시점(2026-12-27 GitHub API 조회)의 값이며, 버전과 별 수는 이후 달라질 수 있습니다.

## 3줄 핵심 요약

- **세 도구는 경쟁 관계가 아니라 서로 다른 층을 맡습니다**: open-appsec은 웹·API **입구**(NGINX·Kong·APISIX·Envoy·K8s)에서, Dynamic Immunity는 **런타임과 AI 에이전트·DB 경로**에서, Presidio는 **데이터가 LLM·외부 SaaS로 나가기 전** 문장·문서·이미지 안의 개인정보를 다룹니다.
- **성숙도 차이가 가장 큰 선택 기준입니다**: open-appsec은 Check Point가 2022년 공개한 정식 릴리스 40개의 C++ 엔진(★ 1,785), Presidio는 Microsoft에서 시작해 Data Privacy Stack으로 이관된 8년차 MIT SDK(★ 12,835, 2.2.366), Dynamic Immunity는 2026-12-11 공개 후 18일 된 **pre-release**(v0.2.0, ★ 94, 기여자 1명)입니다.
- **셋 다 "기본값 그대로 운영"은 금물입니다**: open-appsec은 `detect-learn` 관찰에서 학습 수준을 본 뒤 Critical → High 순으로 Prevent로, Dynamic Immunity는 새 설치 기본 `enforce`라 별도 홈에서 `observe` → `keep` 목록 → 일부 차단으로, Presidio는 한국어 인식기 5종이 모두 `enabled: false`라 켜고 `ko` 언어 설정과 커스텀 인식기를 갖춘 뒤 써야 합니다.

## 3종 핵심 비교 표

| 비교 항목 | Dynamic Immunity | open-appsec | Presidio |
| :--- | :--- | :--- | :--- |
| **방어 계층** | 런타임 — Python·Rust 리버스 프록시, nginx 인가, ASGI·WSGI, Claude Code 훅·stdio MCP 프록시, DB·캐시, Git·Jenkins·K8s·Envoy, 원격 접속 | 웹·API 입구 — NGINX·Kong·APISIX·Envoy 애드온, Kubernetes Ingress NGINX·Kong·APISIX·Istio Ingress Gateway, NGINX Proxy Manager·NPMplus | 데이터 — 텍스트·이미지·정형 데이터(DataFrame·CSV·JSON)의 PII·PHI. LiteLLM 가드레일·AISIX 게이트웨이·RAG 전처리 샘플 제공 |
| **주요 목적** | 결정론적 로컬 규칙으로 위험 요청·도구 호출을 실행 전에 차단, AI Defender는 요청 경로 밖에서 미탐·오탐을 분석해 새 규칙(antibody)을 제안·검증 | 시그니처 없이 2단계 ML(지도 모델 + 환경 적응 비지도 모델)로 OWASP Top 10·제로데이를 선제 차단. ML WAF·API 보안·IP 기준 Rate Limit | 정규식·체크섬·문맥어·NER·LLM 인식기로 개인정보를 찾고 replace·redact·mask·hash·encrypt·custom 연산자로 마스킹·비식별화 |
| **라이선스** | **Apache-2.0** (선택형 Linux 드라이버는 GPL-2.0-only) | **Apache-2.0** (엔진·basic ML 모델) · advanced ML 모델은 포털 tar 안의 별도 라이선스 · IPS·안티봇·파일 보안·API 스키마 강제 등은 Check Point WAF(엔터프라이즈) 전용 | **MIT** (Copyright Presidio Contributors). 상업적 사용·수정·재배포 가능하나 보증·SLA 없음 |
| **성숙도·릴리스** | 2026-12-11 공개 · ★ 94 · 포크 19 · 기여자 1명 · 커밋 326 · 릴리스 3개(v0.0.3 → v0.1.0 → **v0.2.0**) **모두 pre-release** · v0.2.0은 Coraza 3.8.1 + OWASP CRS 4.31.0 번들 | 2022-10-27 공개(Check Point 주도) · ★ 1,785 · 포크 146 · 기여자 20명 · 커밋 531 · 릴리스 40개 · 최신 **1.1.38**(2026-12-08) · 열린 이슈 47·열린 PR 4 | 2018-05-04 시작(Microsoft → **Data Privacy Stack** 커뮤니티 거버넌스) · ★ 12,835 · 포크 1,609 · 기여자 225명 · 최신 **2.2.366**(2026-10-27) · Image Redactor **beta**, Structured **alpha** |
| **한국어 지원·주의점** | **한국어 문서 풍부** — `README.ko.md`, `docs/*.ko.md`, `docs/waf.ko.md`, `docs/threat-model.md` 등. 단 새 설치 기본 `enforce`, `proxy --listen` 기본 `0.0.0.0:8080`, 과부하 기본 통과(`overload: allow`) | 공식 문서·SaaS UI는 영어 중심(한국어 문서·UI는 확인되지 않음). advanced 모델은 `my.openappsec.io` 계정으로 `.tgz`를 받아 재배포, 갱신 시 이메일 안내. **fail-open 기본**, 지원 NGINX 버전 목록 제한, SELinux Enforced 미지원 | `KR_RRN`·`KR_FRN`·`KR_DRIVER_LICENSE`·`KR_PASSPORT`·`KR_BRN` 인식기 존재하나 **기본 `enabled: false` + `ko` 언어 설정 필요**. `PhoneRecognizer` 기본 지역에 KR 없음, 한국 계좌번호 인식기 없음, `PERSON`은 한국어 spaCy 모델 별도. REST API 내장 인증 없음 |
| **적합 환경** | AI 코딩 에이전트·MCP 도구 호출, DB·CI/CD 등 여러 보호 지점을 한 정책으로 관찰·차단하려는 파일럿. 기존 WAF가 있으면 비교군으로 병존 | 이미 NGINX·Kong·APISIX·Envoy·Kubernetes 위에 웹·API 서비스를 운영하며, 외부 LLM 호출·API 키·모델 비용 없이 로컬 ML WAF를 얻고 싶은 환경 | LLM 게이트웨이·RAG 적재·상담 로그·개발 데이터 마스킹처럼 데이터가 밖으로 나가기 전 PII를 걷어내야 하는 Python 기반 서비스 |

## 각 도구 핵심 특징과 한계

### 1. Dynamic Immunity — AI가 규칙을 제안하는 런타임 방어 엔진

전체 스펙과 설치법은 [Dynamic Immunity 심층 리뷰](/dynamic-immunity-ai-runtime-defense/)에 정리해 두었습니다.

- **판정과 학습을 분리했습니다**: 요청 경로의 판정은 로컬 결정론적 규칙이 하고, AI Defender는 사건 기록을 분석해 새 방어 규칙(antibody)을 **제안**만 합니다. 모델에는 승인·해제·규칙 폐기 권한이 없고, 새 규칙은 재현·관찰(기본 24시간)·만료를 거칩니다. 모델이 없거나 실패해도 엔진은 계속 차단합니다.
- **한 엔진으로 여러 경로를 묶습니다**: 웹 리버스 프록시(Python·Rust Edge), nginx `authz` 인가, ASGI·WSGI, Claude Code 훅, stdio MCP 프록시, PostgreSQL·MySQL·Redis 등 DB 명령 검사, Git·Jenkins·Kubernetes·Envoy, Guacamole·QEMU까지 연결합니다. 웹판 v0.2.0에는 Coraza 3.8.1 + OWASP CRS 4.31.0이 번들되어 **관찰 → 검증 → 담당자 승인 → 재시작** 후에만 WAF 차단이 켜집니다. Slack·Discord·Telegram 승인 흐름도 있습니다.
- **한계**: 모든 릴리스가 pre-release이고 실제 서비스·제3자 재현은 미검증입니다. 범용 HTTP 탐지는 문서 스스로 "더 개선해야 한다"고 평가하고, 커널 수준 가시성·대용량 DDoS·보호 지점을 거치지 않는 공격·모델 탈옥 저항은 범위 밖입니다. WAF는 요청 단계만 검사(응답 본문 X)이며 외부 인가·ASGI·WSGI·MCP·DB 경로에는 적용되지 않습니다. `server.overload` 기본값이 `allow`라 과부하 시 통과할 수 있고(`not_judged` 확인 필요), 홈 디렉터리에 정상 요청 표본과 이벤트가 쌓입니다. 운영 핵심 경로가 아니라 **관찰 모드 파일럿**부터 시작해야 합니다.

### 2. open-appsec — ML 2단계 탐지로 OWASP Top 10·제로데이를 겨냥하는 웹·API 보안 엔진

전체 스펙과 정책 설정은 [open-appsec 심층 리뷰](/openappsec-ml-waf-api-security/)에 정리해 두었습니다.

- **시그니처 업데이트 없이 2단계 ML로 판정합니다**: 오프라인으로 학습한 **지도 모델**이 먼저 공격 지표를 점수화해 정상 요청 95~97%를 통과시키고, 의심스러운 3~5%만 보호 환경의 트래픽으로 실시간 학습하는 **비지도 모델**이 URL·사용자 맥락까지 넣어 최종 신뢰 점수를 냅니다. 외부 LLM 호출·API 키·별도 모델 비용 없이 로컬에서 돕니다.
- **이미 쓰는 프록시·게이트웨이에 애드온으로 붙습니다**: Linux 설치 스크립트(NGINX·Kong·APISIX), Docker(attachment 포함 컨테이너·NGINX unified 이미지), Kubernetes Helm(Ingress NGINX·Kong·APISIX·Istio Ingress Gateway), NGINX Proxy Manager·NPMplus. 정책은 선언형 `local_policy.yaml`, K8s CRD·어노테이션, SaaS Web UI(`my.openappsec.io`) 중에서 고릅니다. 기본 모드 `detect-learn`에서 2~3일 학습 후 **Graduate** 수준에서 Critical → High 순으로 `prevent-learn`으로 전환합니다.
- **한계**: **basic 모델은 Monitor-Only·테스트용**이고 운영에는 advanced 모델이 권장됩니다. advanced 모델은 포털 계정으로 받아 배포·갱신해야 하고 별도 라이선스가 붙습니다. IPS(2,800+ CVE 시그니처)·안티봇·파일 보안·API 스키마 강제·JWT/쿠키/헤더 기반 Rate Limit은 Check Point WAF(엔터프라이즈) 전용입니다. **fail-open이 기본값**(판정 대기 최대 3,000ms, 연속 실패 시 1·5·10분 투명 모드, CPU 30초 85% 초과 시 fail-open)이라 가용성 우선 설계이며, 오래된 커뮤니티 PR 4건과 열린 이슈 47건(Istio 1.32 인젝터 500, 오탐 사례, 설정 소실 등)이 남아 있습니다. WAF 효능 비교는 제조사 자체 자료이고 문서별 데이터셋 수치도 다릅니다.

### 3. Presidio — 텍스트·이미지·정형 데이터의 개인정보 탐지·비식별화 SDK

전체 스펙과 한국어 설정 체크리스트는 [Presidio 심층 리뷰](/presidio-pii-detection-anonymization/)에 정리해 두었습니다.

- **탐지(Analyzer)와 익명화(Anonymizer)를 조립하는 라이브러리입니다**: `presidio-analyzer`가 정규식·체크섬·문맥어·NER(spaCy·Transformers·Stanza·GLiNER)·LLM(LangExtract) 인식기로 PII를 찾고, `presidio-anonymizer`가 replace·redact·mask·hash(sha256/sha512)·encrypt/decrypt(AES)·custom·keep 연산자로 바꿉니다. `presidio-image-redactor`(Tesseract OCR + DICOM 픽셀 가림)와 `presidio-structured`(DataFrame·CSV·JSON), `presidio-cli`가 별도 패키지로 있습니다.
- **LLM 가드레일로 바로 붙습니다**: LiteLLM 콜백(`litellm_settings.callbacks = ["presidio"]`)으로 요청을 마스킹하고 응답의 자리표시자를 복원하며, AISIX AI Gateway 샘플은 이메일은 자리표시자로·미국 SSN은 차단하는 구성을 보여 줍니다. Python 3.11~3.14, Docker는 레거시 `mcr.microsoft.com/presidio-*`가 아니라 **`ghcr.io/data-privacy-stack/presidio-*`** 를 씁니다(2.2.366에 distroless 변형 추가).
- **한계**: 한국어는 "켜기만 하면 끝"이 아닙니다. 한국 인식기 5종이 `enabled: false`이고 `ko` 언어 설정이 필요하며, `KR_RRN`은 성별 자리 1~4·2020년 10월 이전 번호만 체크섬 검증하고 문맥어도 영문뿐입니다. 한국 계좌번호 인식기는 없고 `PhoneRecognizer`에 `supported_regions=["KR"]`를 넣어야 하며, `PERSON`은 `ko_core_news_lg` 같은 한국어 모델이 필요합니다. REST API에는 **내장 인증이 없고**, 자동 탐지는 100%를 보장하지 않으며, `encrypt`/`decrypt`와 매핑을 보관하는 `custom` 연산은 익명화가 아니라 **가명화**에 가깝습니다. Image Redactor는 beta, Structured는 alpha이고, 커뮤니티 거버넌스라 보증·SLA가 없습니다.

## 상황별 선택 시나리오

### 1. 웹·API 입구 방어 — open-appsec을 먼저 검토

트래픽이 NGINX·Kong·APISIX·Envoy나 Kubernetes Ingress를 통과한다면 **open-appsec**이 가장 자연스럽습니다. 새 프록시를 세우지 않고 기존 데이터 플레인에 attachment로 붙고, 정책 파일과 K8s CRD로 GitOps 관리가 되며, `detect-learn` 관찰 모드에서 학습 수준을 확인한 뒤 제한적으로 차단을 켤 수 있습니다. 시그니처 갱신 체계 없이 로컬 ML로 OWASP Top 10과 변형 페이로드를 보고 싶은 소규모·중규모 서비스에 맞습니다.

- 로그인 사용자·토큰이 명확한 구간이 유리합니다. 문서가 JWT 키를 권장하고 Trusted Sources 최소 사용자 수 기본값을 3명으로 두는 이유입니다. 비인증 API·봇 트래픽이 많은 구간은 Source Identity를 먼저 설계해야 합니다.
- IPS 시그니처·안티봇·파일 보안·스키마 강제가 요구사항이라면 community 에디션 범위를 벗어나므로 **Check Point WAF(엔터프라이즈)** 예산과 함께 비교해야 합니다.
- 기존 ModSecurity·상용 WAF가 이미 있다면 교체보다 **관찰 비교군**으로 붙이는 편이 안전합니다.

### 2. AI·LLM 입출력 개인정보 마스킹 — Presidio

프롬프트, RAG에 넣을 문서, 상담 로그, CSV 첨부, 영수증 이미지가 모델·저장소·외부 SaaS로 넘어가기 전에 개인정보를 걷어내야 한다면 **Presidio**입니다. LiteLLM 프록시나 사내 AI 게이트웨이 한 지점에 붙이면 개별 앱을 고치지 않아도 입력 마스킹과 응답 복원을 할 수 있고, Python 코드·REST API·Docker 어디서든 같은 Analyzer/Anonymizer를 쓸 수 있습니다.

- 도입 순서는 ① `default_recognizers.yaml`에서 KR 인식기 5종 활성화 + `ko_core_news_lg` 지정, ② `PhoneRecognizer(supported_regions=["KR"])` 교체, ③ 계좌번호·사번·고객번호용 `PatternRecognizer` 작성, ④ `presidio-research`로 자체 문서 100~200건 미탐·오탐 측정, ⑤ 임계값 조정과 2차 검수의 순서가 현실적입니다.
- 컨테이너는 `127.0.0.1`이나 사설 네트워크에만 바인딩하고 사내 게이트웨이에서 인증을 붙이세요. 이미지·표 데이터는 beta·alpha 모듈이므로 사람 검수를 함께 둡니다.
- 법적 익명처리·가명정보 결합·국외 이전 판단은 Presidio가 자동으로 보증하지 않습니다. 법무·개인정보 조직의 검토가 별도로 필요합니다.

### 3. 서버 런타임·AI 에이전트의 이상 행위 차단 — Dynamic Immunity

요청·도구 호출이 **실행되기 전에** 위험한 동작을 막아야 하는 상황, 특히 Claude Code 같은 코딩 에이전트의 파일·자격 증명 접근, MCP 도구 호출, DB 쓰기 명령, CI/CD·원격 접속 작업까지 한 정책으로 보고 싶다면 **Dynamic Immunity**가 후보입니다. 웹 입구만 보는 WAF와 달리 에이전트·DB·인프라 경로를 같은 엔진으로 묶고, `deny`/`ask`만 더하는 보수적 기본값과 도구 정의 변경 검토(`immunity mcp pins`)를 제공합니다.

- 단, **pre-release**입니다. 운영 핵심 경로에 바로 넣지 말고 별도 홈에서 `immunity --home ... init --mode observe --no-ai`로 관찰하며 정상 요청을 `keep`에 등록하고 `immunity check-normal`로 오탐을 확인한 뒤 차단으로 전환하세요.
- AI Defender를 연결하면 모델·전송 범위(`local`/`routed`)·역할(2 vs 5)·예산을 먼저 정하고 `immunity ai usage --days 7`으로 비용을 봅니다. 저장 표본에 `pin`·`otp`처럼 이름이 자격 증명 같지 않은 값이 그대로 남을 수 있으니 홈 디렉터리 권한을 제한하세요.
- 커널 수준 이상 행위(Falco·Tetragon·EDR)나 대용량 DDoS는 이 도구의 범위가 아닙니다. "서버 전체의 런타임 보안"을 기대하고 넣으면 안 되고, **보호 지점을 지나는 요청·도구 호출·명령의 실행 전 검사**로 이해해야 합니다.

### 4. 3종 조합 다층 방어 아키텍처

세 도구는 서로 다른 층을 맡으므로 아래처럼 얹을 수 있습니다. 핵심은 **각 층이 지키는 대상이 겹치지 않게 나누는 것**입니다.

| 계층 | 위치 | 담당 도구 | 무엇을 막나 | 먼저 확인할 것 |
| :--- | :--- | :--- | :--- | :--- |
| **1층 — 입구** | NGINX·Kong·APISIX·Ingress | open-appsec | 웹·API 공격 요청, 제로데이 페이로드, IP 기준 Rate Limit | Source Identity·Trusted Sources, advanced 모델 라이선스, fail-open 정책 |
| **2층 — 런타임·에이전트** | 리버스 프록시·Claude Code 훅·MCP 프록시·DB·CI/CD | Dynamic Immunity | 위험한 요청·도구 호출·DB 쓰기·배포 작업의 실행 전 차단 | `observe` → `keep` → 일부 `enforce`, AI 비용·데이터 범위, 과부하 한도 |
| **3층 — 데이터** | LLM 게이트웨이(LiteLLM·AISIX)·RAG 적재·배치·첨부파일 | Presidio | 프롬프트·문서·이미지·정형 데이터의 PII·PHI 마스킹 | KR 인식기 활성화, `ko` NLP 모델, 커스텀 계좌번호 인식기, API 인증 계층 |

- **요청 흐름 예시**: 사용자 요청 → open-appsec(입구에서 공격 요청 차단) → 애플리케이션·AI 에이전트(도구 호출·DB 접근은 Dynamic Immunity가 검사) → LLM·RAG로 보내기 직전 Presidio로 개인정보 마스킹 → 응답에 남은 자리표시자 복원.
- **겹쳐 켜는 차단은 합집합입니다**: open-appsec prevent와 Dynamic Immunity enforce를 동시에 켜면 어느 한쪽의 오차단도 사용자 장애로 들어옵니다. 한쪽만 집행하고 다른 쪽은 관찰 비교군으로 두는 방식이 먼저입니다.
- **장애 시 동작을 층별로 약속하세요**: open-appsec은 fail-open 기본, Dynamic Immunity는 `overload: allow` 기본으로 둘 다 **가용성 우선**입니다. 금융처럼 차단이 꼭 필요한 구간은 이 기본값과 규제 요구가 충돌하지 않는지 먼저 결정해야 합니다.
- **Presidio는 입구 방어가 아닙니다**: 요청을 막는 WAF가 아니라 데이터를 가리는 SDK/Sidecar 성격이므로, open-appsec이나 Dynamic Immunity를 대체하지 않습니다.

## 도입 전 꼭 체크할 실무 포인트

- **성숙도를 먼저 나눠 보세요**: Dynamic Immunity는 모든 릴리스가 pre-release, 기여자 1명, 2026-12-11 공개 신생 저장소입니다. 운영 반영은 파일럿·사이드카·비핵심 경로부터. open-appsec은 정식 릴리스 40개의 성숙한 엔진이지만 advanced 모델·엔터프라이즈 경계를 확인해야 하고, Presidio는 핵심 모듈은 정식이어도 Image Redactor beta·Structured alpha이고 보증·SLA가 없습니다.
- **한국어 개인정보는 설정이 아니라 프로젝트입니다**: Presidio의 `KR_RRN`·`KR_FRN`·`KR_DRIVER_LICENSE`·`KR_PASSPORT`·`KR_BRN`은 기본 비활성(`enabled: false`)이고 `ko` 언어 설정이 필요합니다. `KR_RRN` 문맥어는 영문뿐, 휴대전화 기본 지역에 KR 없음, 계좌번호 인식기 없음, 한글에 붙은 숫자 정규화(PR #2454)는 미병합 상태입니다. `presidio-research`로 자체 문서 미탐·오탐을 측정하는 공수를 잡으세요.
- **운영 오버헤드를 계산하세요**: open-appsec은 NGINX·K8s 버전 호환성 목록 확인, advanced 모델 `.tgz` 재배포, SaaS 연결 시 토큰·데이터 범위 관리가 필요하고, Dynamic Immunity는 홈 디렉터리 권한·백업·표본 저장 범위·AI 예산·과부하 한도를 운영자가 계속 봐야 합니다. Presidio는 REST API 인증을 게이트웨이에서 붙이고 버전 태그를 고정(`:latest` 금지)해야 합니다.
- **데이터가 어디로 가는지 확인하세요**: Dynamic Immunity의 AI Defender는 사건의 정규화된 요청 줄·엔진 결정·집계를 모델 제공자로 보냅니다. open-appsec SaaS Web UI를 쓰면 이벤트·로그·정책이 클라우드로 올라가며, advanced 모델 파일은 별도 라이선스를 먼저 읽어야 합니다. Presidio의 `AzureOpenAILangExtractRecognizer`는 텍스트를 Azure OpenAI로 보내므로 "PII를 지우려고 PII를 밖으로 보내는" 역설을 피해야 합니다.
- **벤치마크는 우리 데이터로 다시 재세요**: open-appsec의 WAF 비교는 제조사 자체 자료이고 데이터셋 수치도 문서마다 다르며, Dynamic Immunity의 학습 효과·지연 수치는 생성된 실험과 루프백 단일 측정입니다. `waf validate`·`waf compare` 또는 WAF Comparison Project로 우리 서비스 표본을, Presidio는 `presidio-research`로 우리 문서 표본을 먼저 측정하세요.
- **도입 체크리스트 요약**: ① 지키려는 경계가 입구·런타임·데이터 중 어디인지 정한다 → ② 해당 도구를 **관찰 모드**로 띄워 2~3일 이상 로그를 본다 → ③ 한국어·자격 증명·데이터 범위·라이선스를 점검한다 → ④ 우리 표본으로 오탐·미탐을 측정한다 → ⑤ 일부 트래픽·일부 기능부터 차단을 켜고 롤백 절차를 준비한다.

## 오늘의 실무 포인트 (인사이트)

**첫째, "어디에 두는 도구인가"가 이름보다 중요합니다.** 세 프로젝트 모두 AI·보안 키워드를 달고 있지만, open-appsec은 입구에서 공격 요청을 막는 WAF, Dynamic Immunity는 실행 전에 도구 호출과 명령을 검사하는 런타임 방어, Presidio는 데이터가 나가기 전에 개인정보를 가리는 SDK입니다. 조직에 이미 있는 통제(프록시, API 게이트웨이, LLM 게이트웨이) 옆에 **빈틈이 어느 층인지** 먼저 그려 보고 도구를 고르면, 세 도구를 다 도입할 필요도 없고 잘못된 층에 기대는 실수도 줄어듭니다.

**둘째, 세 도구 모두 "관찰 → 제한적 차단"을 기본 절차로 두지만, 그 이유는 다릅니다.** open-appsec은 학습 수준이 Graduate에 도달하기 전 오탐을 피하려는 것이고, Dynamic Immunity는 신생 pre-release라 위험을 줄이려는 것이며, Presidio는 한국어 인식기가 꺼져 있어 탐지율을 먼저 측정해야 하기 때문입니다. 특히 금융권 실무에서는 Presidio의 한국어 설정과 커스텀 계좌번호 인식기, open-appsec의 Source Identity·fail-open 정책, Dynamic Immunity의 `observe` 홈과 `keep` 목록을 **도입 전 공수**로 미리 잡아야 일정이 흔들리지 않습니다.

**셋째, 조합은 "층 분리"가 원칙입니다.** 입구는 open-appsec, 에이전트·런타임은 Dynamic Immunity, 데이터는 Presidio처럼 역할이 겹치지 않게 두면 각 층의 오차단을 따로 측정·롤백할 수 있습니다. 반대로 같은 요청을 두 제품이 동시에 차단하게 켜면 합집합으로 오차단이 늘어납니다. 오늘 바로 할 수 있는 일은 세 도구 중 하나를 production에 넣는 것이 아니라, **우리 환경의 정상 요청·문서 표본으로 관찰 모드 파일럿을 하나 띄워 보는 것**입니다.

## 자주 묻는 질문 (FAQ)

### Q. 세 도구 중 하나만 골라야 한다면 기준이 뭔가요?

지키려는 **경계**가 기준입니다. NGINX·Kong·Kubernetes 앞단의 웹·API 공격 요청이 문제라면 open-appsec, AI 에이전트·DB·CI/CD 같은 런타임 경로에서 실행 전 차단이 필요하고 파일럿을 감당할 수 있다면 Dynamic Immunity, LLM·RAG·첨부파일로 개인정보가 흘러가는 것이 문제라면 Presidio입니다. 셋은 대체 관계가 아니어서, 실제로는 "입구는 open-appsec, 데이터는 Presidio"처럼 두 층을 먼저 채우고 런타임 층을 파일럿으로 검토하는 순서가 무리가 없습니다.

### Q. 세 도구를 함께 쓸 때 요청 처리 순서는 어떻게 되나요?

사용자 요청이 먼저 **open-appsec**(NGINX·Kong 등 입구)을 지나 공격 요청이 걸러지고, 애플리케이션 안에서 에이전트·DB·CI/CD 작업이 일어나는 지점은 **Dynamic Immunity**가 실행 전에 검사합니다. LLM·RAG·외부 SaaS로 데이터를 넘기기 직전에는 **Presidio**가 프롬프트·문서·이미지의 개인정보를 마스킹합니다. 각 층은 관찰 모드로 먼저 띄워 로그를 비교하고, 차단은 한 층씩 켜며 오차단을 따로 측정하세요.

### Q. 한국어 개인정보(주민등록번호·휴대전화·계좌번호)를 제대로 잡으려면 무엇을 준비해야 하나요?

Presidio에서 `default_recognizers.yaml`의 KR 인식기 5종을 활성화하고 분석 언어를 `ko`로 두며 `ko_core_news_lg` 같은 한국어 NLP 모델을 지정합니다. `PhoneRecognizer`는 `supported_regions=["KR"]`로 교체하고, 한국 계좌번호·사번·고객번호는 `PatternRecognizer`나 커스텀 Recognizer로 직접 만듭니다. `KR_RRN`의 영문 문맥어에 "주민등록번호" 같은 한국어 문맥어를 추가하고, `presidio-research`로 자체 문서의 미탐·오탐을 측정한 뒤 임계값을 조정하세요. 그래도 100% 탐지는 보장되지 않으므로 외부 전송 전 2차 점검과 로그 확인을 함께 두어야 합니다.

## 참고 기준

- 심층 리뷰: [Dynamic Immunity](/dynamic-immunity-ai-runtime-defense/) · [open-appsec](/openappsec-ml-waf-api-security/) · [Presidio](/presidio-pii-detection-anonymization/)
- 공식 저장소: [dkssudgo112/dynamic-immunity](https://github.com/dkssudgo112/dynamic-immunity) · [openappsec/openappsec](https://github.com/openappsec/openappsec) · [data-privacy-stack/presidio](https://github.com/data-privacy-stack/presidio)
- 확인 기준일: 2026-12-29 (KST). 별·포크·이슈·커밋 수와 최신 버전은 각 심층 리뷰의 2026-12-27 GitHub API 조회 값이며, 이후 바뀔 수 있습니다. 기능·제약·라이선스는 각 저장소의 문서와 릴리스 노트를 기준으로 정리했습니다.
