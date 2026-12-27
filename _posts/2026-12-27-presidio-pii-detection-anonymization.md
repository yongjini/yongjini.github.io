---
layout: post
title: "[오픈소스 추천] Presidio — 텍스트·이미지·정형 데이터에서 개인정보(PII)를 탐지·비식별화하는 오픈소스 프레임워크 (Microsoft → Data Privacy Stack · 2.2.366)"
description: "텍스트·이미지·정형 데이터에서 개인정보(PII)를 탐지·마스킹·비식별화하는 오픈소스 프레임워크. Analyzer·Anonymizer·Image Redactor·Structured 모듈, Python·Docker 사용법, 한국어 인식기 한계와 보안 주의점."
date: 2026-12-27 22:49:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "Presidio", "개인정보보호", "PII", "비식별화", "AI보안"]
image:
  path: /images/presidio-og.png
  alt: "data-privacy-stack/presidio GitHub 저장소 카드 — 'An open-source framework for detecting, redacting, masking, and anonymizing sensitive data (PII) across text, images, and structured data' 설명과 Contributors 236, Issues 156, Discussions 156, Stars 13k, Forks 2k 지표"
permalink: /presidio-pii-detection-anonymization/
---

AI 챗봇·RAG·외부 SaaS로 데이터를 넘기기 전에 "이 안에 주민등록번호·휴대전화번호·계좌번호가 있는가"를 먼저 걸러야 하는 일이 실무의 기본이 됐습니다. [data-privacy-stack/presidio](https://github.com/data-privacy-stack/presidio)는 **텍스트·이미지·정형 데이터에서 개인정보(PII)와 의료 민감정보(PHI, Protected Health Information)를 찾아내고, 가리고(redact), 마스킹하고, 비식별화·익명화하는 오픈소스 프레임워크**입니다. 이름은 라틴어 *praesidium*(보호, 수비대)에서 왔고, **2018년 Microsoft에서 시작해 2026년 지금은 커뮤니티 거버넌스 조직 Data Privacy Stack으로 완전히 이관된 MIT 라이선스 프로젝트**입니다.

저장소 설명은 **"An open-source framework for detecting, redacting, masking, and anonymizing sensitive data (PII) across text, images, and structured data. Supports NLP, pattern matching, and customizable pipelines"** 입니다. 신용카드 번호, 이름, 위치, 주민번호, 비트코인 지갑 주소, 전화번호 같은 항목을 **정규식·체크섬·문맥어(context words)·개체명 인식(NER) 모델·LLM**을 섞어 찾아내고, 찾은 구간을 바꿔치기·삭제·해시·마스킹·암호화하는 SDK입니다. 단일 제품이 아니라 `presidio-analyzer`(탐지), `presidio-anonymizer`(익명화), `presidio-image-redactor`(이미지), `presidio-structured`(정형 데이터), 그리고 별도 패키지 `presidio-cli`로 나뉜 **라이브러리 묶음**입니다.

2026-12-27 22:50 KST 기준 GitHub 별 **12,835**개·포크 **1,609**개·기여자 225명(익명 포함 235명), 저장소가 만들어진 지 **8년 7개월**이 지난 프로젝트입니다. 최신 릴리스는 **`2.2.366`(2026-10-27)** 이고, 조회 당일에도 커밋이 올라왔습니다.

> **이미지 안내**: 맨 위 대표 이미지는 GitHub 저장소 미리보기 카드(1200×600)로, Contributors 236 · Issues 156 · Discussions 156 · Stars 13k · Forks 2k가 표시됩니다. 블로그 카드 비율(40:21 ≈ 1.905:1)을 맞추다 좌우가 약 2.4%씩 잘리지만 글자와 로고가 모두 안쪽에 있어 잘리는 부분이 없습니다. 아래에는 같은 저장소의 공식 문서 그림 두 장(`docs/assets/analyze-anonymize.png`, `docs/assets/before-after.png`)을 원본 그대로 넣었습니다.

## 3줄 핵심 요약

- **개인정보 탐지 + 익명화 파이프라인을 코드·REST API·Docker 어디서든 돌릴 수 있는 MIT 오픈소스 SDK입니다**: `presidio-analyzer`가 정규식·체크섬·문맥어·NER(spaCy·Transformers·Stanza·GLiNER)·LLM(LangExtract)으로 PII를 찾고, `presidio-anonymizer`가 replace·redact·mask·hash(sha256/sha512)·encrypt(AES)·decrypt·custom 등 연산자로 바꿉니다. 이미지는 Tesseract OCR + 가림, 정형 데이터는 Pandas DataFrame·CSV·JSON 컬럼 단위로 처리합니다.
- **원래 Microsoft 프로젝트였지만 지금은 커뮤니티(Data Privacy Stack)가 운영하는 독립 프로젝트입니다**: 2018-05-04 생성, ★ 12,835 · 포크 1,609 · 열린 이슈 156 · 열린 PR 310 · 릴리스 `2.2.366`(2026-10-27), Python 3.11~3.14, MIT. Docker 이미지는 레거시 `mcr.microsoft.com/presidio-*`가 아니라 **`ghcr.io/data-privacy-stack/presidio-*`** 를 써야 합니다(2.2.366부터 distroless 변형도 제공).
- **한국어는 "켜기만 하면 끝"이 아닙니다**: `KR_RRN`·`KR_FRN`·`KR_DRIVER_LICENSE`·`KR_PASSPORT`·`KR_BRN` 인식기는 이미 있지만 **기본 설정에서 모두 비활성(`enabled: false`)이고 `ko` 언어 설정이 필요**합니다. 한국 계좌번호 인식기는 없고, `PhoneRecognizer` 기본 지역에 한국이 없으며, 이름(`PERSON`)은 spaCy 한국어 모델을 따로 붙여야 합니다. 자동 탐지는 100%를 보장하지 않으므로 **커스텀 Recognizer와 테스트 세트로 직접 검증**해야 합니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [data-privacy-stack/presidio](https://github.com/data-privacy-stack/presidio) (기본 브랜치 `main` · 2018-05-04 생성 · 저장소 크기 약 336MB · GitHub 주제 태그 20개) |
| 별 · 포크 · 이슈/PR | ★ **12,835** · 포크 **1,609** · 열린 이슈 **156** · 열린 PR **310** (닫힌 이슈 532 · 닫힌 PR 1,540) · 구독자 97 · Discussions 156 · 기여자 API **225명**(익명 포함 235명, GitHub 카드 표시 236 Contributors) — 2026-12-27 22:50 KST GitHub API 조회 기준 |
| 최신 버전 | 릴리스 **`2.2.366`** (2026-10-27 18:26 KST) · 직전 `2.2.365`(2026-10-25) · `2.2.364`(2026-07-22) · PyPI: `presidio-analyzer`/`presidio-anonymizer` 2.2.366, `presidio-image-redactor` 0.0.62, `presidio-structured` 0.0.10, `presidio-cli` 0.0.8 |
| 최근 푸시 | `pushed_at` 2026-12-27 13:27 KST(`2026-12-27T04:27:47Z`) · 최신 커밋 `a4ed728` "ci: fix code-scanning tool errors and scan GitHub Actions workflows (#2685)" |
| 언어 · 라이선스 | **Python** · **MIT** (Copyright (c) Presidio Contributors) · OpenSSF Best Practices 배지(project 6076) |
| 요구 사양 | **Python 3.11~3.14** (`>=3.11,<3.15`; 2.2.366에서 Python 3.10 지원 종료) · NLP 엔진 spaCy(기본)/Transformers/Stanza/GLiNER · 이미지 OCR은 Tesseract(v5.2.0로 테스트) 별도 설치 |
| 배포 · 연동 | pip 패키지 5종 · Docker `ghcr.io/data-privacy-stack/presidio-{analyzer,anonymizer,image-redactor}` · `docker-compose.yml`(Ollama 포함) · Kubernetes Helm·Azure Data Factory 샘플 · LiteLLM·AISIX 게이트웨이 가드레일 · LLM 인식기(Ollama/Azure OpenAI, LangExtract) |
| 공식 사이트 | [presidio.dataprivacystack.org](https://presidio.dataprivacystack.org) · [문서](https://data-privacy-stack.github.io/presidio/) · [Hugging Face 데모](https://huggingface.co/spaces/presidio/presidio_demo) |
| 만든 곳 | Microsoft에서 시작 → **Data Privacy Stack**(커뮤니티 거버넌스)으로 이관 완료. 상업 회사 소유가 아니고 보증·SLA가 없으며, 커뮤니티 기여자·자원봉사자가 유지보수 |

> **숫자 이야기**: GitHub API의 `open_issues_count`는 **466**인데, 검색 API로 나눠 보면 **열린 이슈 156 + 열린 PR 310 = 466**입니다. 즉 466은 "이슈 466개"가 아니라 이슈와 PR을 합친 값이고, 저장소 카드의 "Issues 156"이 실제 열린 이슈 수입니다. 닫힌 PR은 1,540개로 열린 PR(310개)의 5배입니다. 최신 `main` CI는 커밋 `a4ed728`의 [CI 실행 52056763432](https://github.com/data-privacy-stack/presidio/actions/runs/52056763432)(2026-12-27 13:27 KST)가 success이고 CodeQL·Code Quality·Microsoft Defender for DevOps도 success입니다. 반면 2026-12-27 현재 열려 있는 CJK 정규화 PR [#2454](https://github.com/data-privacy-stack/presidio/pull/2454)의 CI는 failure입니다. 아직 병합되지 않은 변경이므로 운영에 반영하기 전에는 직접 확인하세요.

## 프로젝트 소개: 탐지(Analyzer)와 익명화(Anonymizer)의 두 축

Presidio의 공식 FAQ는 스스로를 이렇게 정의합니다. **"Presidio는 서비스가 아니라 라이브러리 또는 SDK이며, 사용자나 조직의 요구에 맞게 커스터마이즈하도록 만들어졌습니다."** 하나의 모델로 끝내는 블랙박스 탐지기가 아니라, 조직 데이터에 맞춰 인식기(Recognizer)와 익명화 연산자(Operator)를 조립하는 틀입니다.

### 동작 흐름 — 텍스트 한 줄이 지나가는 길

1. **텍스트 입력** → 2. **Presidio Analyzer**가 여러 인식기(내장, 커스텀 패턴, 커스텀 모델)를 돌려 `entity_type`·`start`·`end`·`score`를 가진 결과를 냅니다. 인식기는 **정규식(Regex)·체크섬(Checksum)·개체명 인식(NER)·문맥어(Context)** 를 조합합니다.
2. **탐지된 PII 구간**(예: `Person (10, 14)`) → 3. **Presidio Anonymizer**가 연산자(내장·커스텀)를 적용해 **익명화된 텍스트**(예: `My name is <PERSON>`) 또는 암호문을 만듭니다.

![Presidio Analyzer(탐지)와 Anonymizer(익명화)의 흐름도 — 왼쪽 녹색 상자가 Built-in·Custom patterns·Custom models 인식기를 거쳐 Regex·Checksum·NER·Context로 PII를 찾고, 오른쪽 파란 상자가 Redact·Hash·Replace 연산자로 바꾸는 구조](/images/presidio-flow.png)

> 위 그림은 저장소 `docs/assets/analyze-anonymize.png`입니다. Analyzer의 세 갈래(내장 인식기, 커스텀 패턴, 커스텀 모델)가 모두 "Recognizers" 상자 안에 있고, Anonymizer 쪽도 내장 연산자와 커스텀 익명화를 같은 인터페이스로 조립한다는 점이 핵심입니다.

![Presidio 전후 비교 예시 — 입력 문장의 날짜·이름·신용카드 번호·이메일·지역이 각각 DATE_TIME·PERSON·CREDIT_CARD·EMAIL_ADDRESS·LOCATION 자리표시자로 바뀐 결과](/images/presidio-before-after.png)

> 위 두 번째 그림은 같은 저장소 `docs/assets/before-after.png`의 예시입니다. 기본 연산자 `replace`는 탐지된 구간을 엔티티 이름(`<DATE_TIME>`, `<PERSON>`, `<CREDIT_CARD>`, `<EMAIL_ADDRESS>`, `<LOCATION>`)으로 바꿉니다.

### 모듈 4종(+CLI) 구성

| 모듈 | PyPI 패키지 · 현재 버전 | 무엇을 하나 | 성숙도 표기 |
| :--- | :--- | :--- | :--- |
| **Presidio Analyzer** | `presidio-analyzer` 2.2.366 | 텍스트에서 PII를 찾는 핵심 엔진. `AnalyzerEngine`, `RecognizerRegistry`, `NlpEngine`, 문맥 보강(`LemmaContextAwareEnhancer`)으로 구성 | 정식 |
| **Presidio Anonymizer** | `presidio-anonymizer` 2.2.366 | 탐지 결과를 replace·redact·mask·hash·encrypt·custom·keep 등으로 변환하고, `DeanonymizeEngine`으로 복원(decrypt) | 정식 |
| **Presidio Image Redactor** | `presidio-image-redactor` 0.0.62 | OCR(Tesseract)로 이미지 속 글자를 읽어 PII를 찾고 색으로 덮어 가림. 의료 영상은 `DicomImageRedactorEngine`으로 DICOM 픽셀 글자도 가림 | **beta(문서에 "production ready 아님" 명시)** |
| **Presidio Structured** | `presidio-structured` 0.0.10 | Pandas DataFrame·CSV·JSON 같은 표·반정형 데이터의 컬럼/키 단위로 PII를 찾아 컬럼 전체를 익명화 | **alpha(문서에 "early stages" 명시)** |
| **Presidio CLI** | `presidio-cli` 0.0.8 | 파일·폴더를 훑어 PII를 찾는 명령줄 도구. `.presidiocli` 설정 파일, threshold, GitHub Actions용 `-f github` 출력 | 별도 패키지 |

#### Analyzer의 인식기 종류

README와 문서 기준으로 Presidio Analyzer는 다음을 모두 인식기로 쓸 수 있습니다.

- **미리 정의된 인식기**: 전 세계 공통(신용카드, 이메일, IBAN, IP, MAC, URL, UUID, 전화번호, 날짜, 좌표 등) + 국가별(미국 SSN·은행·의료 식별자, 영국 NHS·NINO, 스페인 NIF, 이탈리아 세금코드, 폴란드 PESEL, 싱가포르 NRIC, 호주 ABN, 인도 PAN·Aadhaar, 핀란드 개인코드, **한국 5종**, 남아프리카 10종, 필리핀, 캐나다 SIN·우편번호, 스웨덴 등)
- **패턴/규칙 기반**: 정규식 `Pattern`, 금지 목록(`deny_list`), 체크섬 검증(Luhn, IBAN mod-97 등)
- **NER 모델 기반**: spaCy(기본 `en_core_web_lg`), Transformers(Hugging Face 모델), Stanza, **GLiNER**, Hugging Face NER, 의료용 NER
- **커스텀 인식기**: `PatternRecognizer` 한 줄로 만드는 패턴·금지목록 인식기, `EntityRecognizer`/`LocalRecognizer` 상속 클래스, 원격 인식기(`RemoteRecognizer`)
- **LLM 기반 인식기**: Google LangExtract를 쓰는 `BasicLangExtractRecognizer`(Ollama 로컬 모델)와 `AzureOpenAILangExtractRecognizer`(Azure OpenAI). `pip install "presidio-analyzer[langextract]"`가 필요하고, 기본 설정은 Ollama의 `qwen2.5:1.5b`를 `http://localhost:11434`에서 호출합니다.
- **정규화기(text normalizer)**: 2.2.x에서 `FullWidthAndInvisibleCharsNormalizer`(전각 문자·제로폭 공백을 ASCII로 접는 선택 기능)와 커스텀 `TextNormalizer`를 지원합니다. 기본으로는 텍스트를 정규화하지 않습니다.

#### Anonymizer의 내장 연산자

| 연산자 | 하는 일 | 메모 |
| :--- | :--- | :--- |
| `replace` | 지정한 `new_value`로 바꿈. 값이 없으면 `<PHONE_NUMBER>` 같은 엔티티 이름 | 기본 연산자 |
| `redact` | PII를 아예 삭제 | |
| `mask` | `chars_to_mask`·`masking_char`·`from_end`로 일부를 `*` 같은 문자로 가림 | 예: `212-555-5555` → `212-555-****` |
| `hash` | `sha256` 또는 `sha512` 해시 | `md5`는 2.2.358에서 deprecated |
| `encrypt` / `decrypt` | AES(Rijndael) 암호화 및 `DeanonymizeEngine`으로 복호화 | 키 길이 128/192/256비트. **복호화 가능하므로 가명화에 가깝습니다** |
| `custom` | 람다 함수 결과로 치환(예: Faker로 가짜 이메일 생성) | 문서에 가명화 샘플 별도 제공 |
| `keep` | 탐지된 항목을 남겨 둠 | |
| `surrogate` | Azure Health Data Services(HDS) 비식별화 서비스로 의료 문맥에 맞는 가짜 값 생성 | `pip install presidio-anonymizer[ahds]` 필요 |

겹치는 엔티티는 점수가 높은 쪽을 고르고, 한쪽이 다른 쪽에 포함되면 더 긴 텍스트를 씁니다. 2.2.365에서는 겹침 해결 정렬 버그(#2331)와 대용량 결과 처리 성능(#2371)이 수정됐습니다.

### Microsoft → Data Privacy Stack: 프로젝트가 이사 간 이야기

저장소 `docs/project_transition.md`와 README 첫 줄은 이렇게 시작합니다. **"Presidio has moved to a new home!"** Document에 따르면 프로젝트는 Microsoft 소유에서 **GitHub 조직 Data Privacy Stack 산하의 독립적·커뮤니티 거버넌스 오픈소스 프로젝트**로 이관을 마쳤고, Microsoft는 이관을 지원했습니다.

- MIT 라이선스 유지, 기존 기능·API·문서는 그대로 쓸 수 있습니다. 기존 GitHub URL과 문서 링크는 새 위치로 리디렉션됩니다.
- 프로젝트는 상업 회사가 소유·운영하지 않으며, 기여자와 자원봉사자가 유지보수합니다. Technical Steering Committee(TSC)에는 커뮤니티 유지보수자와 기여자가 참여합니다.
- **Docker 이미지가 옮겨졌습니다.** 새 이미지는 [GitHub Container Registry](https://github.com/orgs/data-privacy-stack/packages)의 `ghcr.io/data-privacy-stack/presidio-*`로 올라오고, 기존 `mcr.microsoft.com/presidio-*`는 옛 태그만 남고 더 이상 업데이트되지 않습니다.
- FAQ는 **"어떤 회사의 공식 제품도 아니고 보증·SLA가 없다"**, "Presidio는 라이브러리이지 서비스가 아니다"라고 명시합니다.

이관 완료는 2026-10-25 릴리스 `2.2.365` 변경 기록의 "README와 project transition 문서를 완료 상태로 갱신(#2274)"에서 확인됩니다. 이름은 여전히 "Microsoft Presidio"로 검색되지만, 2026년 12월 현재 정본은 `data-privacy-stack/presidio`입니다.

### LLM 가드레일·RAG 전처리에서의 위치

Presidio가 2026년에 다시 주목받는 이유는 **LLM으로 데이터가 나가기 전의 마스킹 계층**으로 쓰이기 때문입니다. 저장소에는 그 용도의 공식 샘플이 들어 있습니다.

- **LiteLLM(OpenAI 프록시) 가드레일**: `litellm_settings.callbacks = ["presidio"]`로 요청이 LLM 제공자에 도착하기 전에 입력을 마스킹하고, `output_parse_pii: true`로 응답에 남은 `<PERSON>` 같은 자리표시자를 원래 값으로 되돌립니다. Anthropic·Gemini·Bedrock 등 호출에도 같은 방식을 씁니다(`docs/samples/docker/litellm.md`).
- **AISIX AI Gateway 샘플**: 자체 호스팅 Presidio Analyzer·Anonymizer를 입력 가드레일로 붙여 이메일은 자리표시자로 바꾸고, 미국 SSN은 LLM 제공자 호출 전에 **차단**하는 구성을 보여 줍니다. 이 샘플도 서비스 인증이 없으니 `127.0.0.1`과 사설 네트워크에만 바인딩하라고 적습니다.
- **OpenAI 익명화·복호화 모범 사례 배포 샘플**: Redis 상태 저장소·API·클라이언트 앱까지 포함한 Kubernetes 예제(`docs/samples/deployments/openai-anonymaztion-and-deanonymaztion-best-practices/`)가 있습니다.
- **RAG 문서 적재 전처리**: 문서·CSV·JSON을 임베딩·검색 저장소에 넣기 전에 `presidio-structured`나 Analyzer+Anonymizer로 PII를 제거하는 용도. 다만 Structured는 alpha이고 "일부 민감 정보는 자동으로 탐지되지 않을 수 있다"고 문서가 경고합니다.

반대로 **Presidio에 LLM을 붙여 탐지기로 쓰는 길**도 열렸습니다. LangExtract 기반 인식기는 LLM에게 PII·PHI 추출을 맡기고, Ollama(로컬) 또는 Azure OpenAI(클라우드)를 제공자로 선택할 수 있습니다. `docker-compose.yml`에도 `ollama` 서비스가 분석기와 함께 들어가 있습니다.

## 어디에 쓰면 좋을까? (주요 활용처)

- **사내 AI 챗봇·LLM 게이트웨이 입력 마스킹**: 고객 상담 요약, 메일 초안, 코드 리뷰 보조에 들어가는 프롬프트에서 이름·전화번호·계좌번호·이메일을 자리표시자로 바꾼 뒤 모델에 보냅니다. LiteLLM 프록시나 사내 API 게이트웨이 한 지점에 붙이면 개별 앱을 고치지 않아도 됩니다.
- **RAG 파이프라인 문서 전처리**: 사내 위키·매뉴얼·CSV를 벡터 DB에 넣기 전에 인명·연락처·식별번호를 제거합니다. 표 형식은 `presidio-structured`로 컬럼 단위로 처리할 수 있습니다.
- **고객 응대 메일·첨부파일 비식별화**: 상담 로그, 문의 메일 본문, CSV 첨부를 분석·품질관리용 데이터로 만들 때 개인정보를 먼저 걷어냅니다. 이미지 영수증·신분증 사본은 `presidio-image-redactor`로 글자 부분을 색으로 덮습니다.
- **테스트·개발 데이터 마스킹**: 운영 DB 덤프를 개발·스테이징으로 옮길 때 이름·이메일을 같은 규칙으로 가명화합니다. `custom` 연산자로 Faker 같은 가짜 데이터를 넣을 수 있습니다.
- **한국 식별번호 중심의 내부 점검**: 주민등록번호·외국인등록번호·운전면허·여권·사업자등록번호 같은 이미 있는 한국 인식기를 켜고, 사내 계좌번호·사번·고객번호 형식을 커스텀 Recognizer로 추가합니다.
- **로그·모니터링 데이터**: 장애 로그·APM 트레이스에 섞인 이메일·IP·전화번호를 배치로 마스킹합니다. Python 배치(`batch_processing` 샘플)·PySpark·Docker·Kubernetes로 돌릴 수 있습니다.
- **의료·바이오 데이터**: DICOM 이미지의 픽셀 속 글자를 가리고(픽셀만, 메타데이터는 별도), AHDS surrogate 연산자로 의료 문맥에 맞는 가짜 값으로 바꿀 수 있습니다. 국내 도입 시에는 별도 규제 검토가 필요합니다.
- **AI 보안·프라이버시 교육**: 작은 Ollama 모델(`qwen2.5:1.5b`)로 LangExtract 인식기를 돌려 보며 규칙 기반 탐지와 LLM 탐지의 차이를 비교하는 실습에 쓸 수 있습니다.

## 어떻게 쓰는지 (Python pip 설치 · Analyzer/Anonymizer 예제 · Docker)

### 1) pip 설치 — Python 3.11~3.14

가상환경(venv/conda)을 권장합니다. 텍스트 비식별화에는 Analyzer와 Anonymizer, 그리고 **NLP 엔진(spaCy가 기본)** 과 spaCy 모델이 필요합니다.

```bash
# spaCy(기본) 방식
pip install presidio_analyzer
pip install presidio_anonymizer
python -m spacy download en_core_web_lg

# Transformers 방식 (spaCy는 토큰·표제어 처리용으로 소형 모델 필요)
pip install "presidio_analyzer[transformers]"
pip install presidio_anonymizer
python -m spacy download en_core_web_sm

# Stanza 방식
pip install "presidio_analyzer[stanza]"
pip install presidio_anonymizer
```

추가 선택지입니다.

```bash
pip install presidio_image_redactor      # 이미지 가림 (+ Tesseract OCR 별도 설치)
pip install presidio_structured          # Pandas·CSV·JSON 정형 데이터
pip install "presidio_analyzer[langextract]"   # LLM 기반 인식기(Ollama / Azure OpenAI)
```

- 2.2.366부터 **Python 3.10 이하 지원이 빠졌습니다**. `>=3.11,<3.15` 조건이므로 3.10 환경에서는 이전 릴리스로 해석됩니다.
- GPU 가속은 선택 사항입니다. Linux NVIDIA는 `pip install "spacy[cuda12x]"`, macOS Apple Silicon에서는 MPS를 자동 감지하지만 문서에 따르면 PyTorch 연산은 CPU를 씁니다.

### 2) Analyzer + Anonymizer 예제 — 공식 문서 코드

```python
from presidio_analyzer import AnalyzerEngine
from presidio_anonymizer import AnonymizerEngine
from presidio_anonymizer.entities import OperatorConfig

text = "My phone number is 212-555-5555"

analyzer = AnalyzerEngine()   # 기본 spaCy(en_core_web_lg)와 내장 인식기 로드
results = analyzer.analyze(text=text, entities=["PHONE_NUMBER"], language="en")
print(results)
# [type: PHONE_NUMBER, start: 19, end: 31, score: ...] 형태의 결과

anonymizer = AnonymizerEngine()
anonymized = anonymizer.anonymize(text=text, analyzer_results=results)
print(anonymized.text)
# 기본 연산자(replace)라 엔티티 이름으로 바뀜: My phone number is <PHONE_NUMBER>

# 연산자를 지정해 마스킹: 뒤 4자리만 *로
masked = anonymizer.anonymize(
    text=text,
    analyzer_results=results,
    operators={
        "PHONE_NUMBER": OperatorConfig(
            "mask", {"chars_to_mask": 4, "masking_char": "*", "from_end": True}
        )
    },
)
print(masked.text)  # 예: My phone number is 212-555-****
```

- `language`는 Analyzer 생성 시 지원 언어 목록에 있어야 합니다. 기본은 `en`이라 `language="ko"`를 넘기려면 한국어 모델과 언어 설정이 함께 필요합니다.
- `results`에는 엔티티 이름·구간(`start`/`end`)·점수(`score`)가 있고, `score_threshold` 이하 결과는 걸러집니다. 오탐이 많으면 임계값을 올리거나 불필요한 인식기를 빼라는 것이 FAQ의 권고입니다.

### 3) 커스텀 Recognizer — 규칙은 한 줄부터

패턴·금지목록 기반 인식기는 `PatternRecognizer`로 바로 만들 수 있습니다.

```python
from presidio_analyzer import AnalyzerEngine, PatternRecognizer

titles_recognizer = PatternRecognizer(
    supported_entity="TITLE", deny_list=["Mr.", "Mrs.", "Miss"]
)

analyzer = AnalyzerEngine()
analyzer.registry.add_recognizer(titles_recognizer)

results = analyzer.analyze(text="His name is Mr. Jones", language="en")
print(results)
```

더 복잡한 사내 번호(계좌번호·사번·고객번호)는 `PatternRecognizer`에 정규식 `Pattern(name, regex, score)`와 `context`(문맥어), `validate_result()` 체크섬 로직을 붙여 만듭니다. 여러 인식기를 YAML로 관리하려면 `RecognizerRegistryProvider(conf_file=...)`와 `AnalyzerEngineProvider(analyzer_engine_conf_file=...)`를 쓰면 코드 없이 `enabled`, `supported_languages`, `score_thresholds`를 조정할 수 있습니다.

### 4) 이미지 가림(Image Redactor)과 정형 데이터(Structured)

```python
# 이미지: 분홍색(255, 192, 203)으로 PII 글자 부분을 덮는다. Tesseract OCR 필요
from PIL import Image
from presidio_image_redactor import ImageRedactorEngine

image = Image.open("./receipt.png")
engine = ImageRedactorEngine()
redacted_image = engine.redact(image, (255, 192, 203))
redacted_image.save("receipt_redacted.png")
```

```python
# 정형 데이터: DataFrame 컬럼별 PII를 찾아 연산자로 바꾼다 (alpha)
import pandas as pd
from presidio_structured import StructuredEngine, PandasAnalysisBuilder
from presidio_anonymizer.entities import OperatorConfig
from faker import Faker

pandas_engine = StructuredEngine()
sample_df = pd.DataFrame({
    "name": ["John Doe", "Jane Smith"],
    "email": ["john.doe@example.com", "jane.smith@example.com"],
})
tabular_analysis = PandasAnalysisBuilder().generate_analysis(sample_df)

fake = Faker()
operators = {
    "PERSON": OperatorConfig("replace", {"new_value": "REDACTED"}),
    "EMAIL_ADDRESS": OperatorConfig("custom", {"lambda": lambda x: fake.safe_email()}),
}
anonymized_df = pandas_engine.anonymize(sample_df, tabular_analysis, operators=operators)
print(anonymized_df)
```

DICOM 의료 영상은 `DicomImageRedactorEngine()`의 `redact`, `redact_from_file`, `redact_from_directory`로 픽셀 글자를 가립니다. 문서는 **"픽셀 데이터만 가리고 DICOM 메타데이터의 글자 PII는 지우지 않으니, 메타데이터 정리 전에 이미지부터 가리라"** 고 안내합니다.

### 5) Docker — REST API로 띄우기

```bash
# 텍스트 탐지·익명화
docker pull ghcr.io/data-privacy-stack/presidio-analyzer
docker pull ghcr.io/data-privacy-stack/presidio-anonymizer
docker run -d -p 5002:3000 ghcr.io/data-privacy-stack/presidio-analyzer:latest
docker run -d -p 5001:3000 ghcr.io/data-privacy-stack/presidio-anonymizer:latest

# 이미지 가림
docker pull ghcr.io/data-privacy-stack/presidio-image-redactor
docker run -d -p 5003:3000 ghcr.io/data-privacy-stack/presidio-image-redactor:latest

# Analyzer 호출 예시 (공식 문서)
curl -X POST http://localhost:5002/analyze -H "Content-type: application/json" \
  --data '{ "text": "John Smith drivers license is AC432223", "language" : "en"}'
```

- 공식 설치 문서의 `docker run`은 컨테이너 3000번 포트를 호스트 5002/5001/5003에 매핑합니다. 반면 저장소의 `docker-compose.yml`은 분석기 5002:5001, 익명화 5001:5001, 이미지 5003:5001, Ollama `127.0.0.1:11434:11434`로 구성돼 있으니 둘을 섞지 말고 한쪽 기준으로 통일하세요.
- 운영에서는 `:latest` 대신 **명시적 릴리스 태그**(예: `2.2.366`)를 고정하는 것이 문서의 권고입니다.
- 2.2.366에는 **distroless 변형**(`<version>-distroless`, `latest-distroless`)이 추가됐습니다. 셸·패키지 관리자·pip·uv가 없고 Python 3.12를 UID 65532로 실행하며, 3000번 포트에서 듣고 `GUNICORN_CMD_ARGS` 환경변수로 설정을 받습니다. 같은 릴리스에서 기본 이미지의 Trivy 취약점도 analyzer 345→113, distroless 변형은 각각 1건·6건으로 줄었다고 변경 기록에 적혀 있습니다.
- Kubernetes Helm 차트(`docs/samples/deployments/k8s`), Azure Data Factory 템플릿, App Service 배포 샘플도 저장소 안에 있습니다.

### 6) 한국어 PII — 추가 설정 체크리스트

Presidio의 기본 언어는 `en`이고, `default_recognizers.yaml`의 `supported_languages`도 `en`입니다. 한국어 인식기는 **코드에 있지만 기본으로 꺼져 있는 상태**입니다. 2026-12-27 `main` 소스에서 확인한 내용입니다.

| 항목 | 기본 상태 | 추가로 할 일 |
| :--- | :--- | :--- |
| 주민등록번호 `KR_RRN` | `KrRrnRecognizer` 존재, **`enabled: false`**, `supported_language: ko`, 정규식 점수 0.5, 성별 자리 **1~4**만, 2020-10 이전 번호만 체크섬·지역코드(0~95)로 검증(실패해도 탈락시키지 않음). **문맥어(CONTEXT)가 영문뿐**("Korean RRN", "RRN" 등) | 인식기 활성화, 분석 언어 `ko` 설정, `context`에 "주민등록번호" 등 한국어 문맥어 추가 |
| 외국인등록번호 `KR_FRN` | 존재, `enabled: false`, 성별 자리 5~8, 한국어 문맥어("외국인등록번호" 등) 포함 | 동일 |
| 운전면허 `KR_DRIVER_LICENSE` | 존재, `enabled: false`, 패턴 이름이 "very weak", 한국어 문맥어("운전면허" 등) 포함 | 동일. 점수 임계값을 올려 오탐 조정 |
| 여권 `KR_PASSPORT` | 존재, `enabled: false`, 한국어 문맥어("여권") 포함 | 동일 |
| 사업자등록번호 `KR_BRN` | 존재, `enabled: false`, `###-##-#####`(weak)·10자리(very weak) 패턴, 한국어 문맥어 포함 | 동일 |
| 휴대전화 `PHONE_NUMBER` | `PhoneRecognizer`는 `python-phonenumbers` 기반이지만 기본 `supported_regions`가 **US·GB·DE·FR·IL·IN·CA·BR**로 한국(KR)이 없음 | `PhoneRecognizer(supported_regions=["KR"])`로 교체·추가, 한국어 문맥어("휴대폰", "연락처" 등) 추가 |
| 계좌번호 | **한국 전용 사전 인식기 없음**(미국 `US_BANK_NUMBER`, `IBAN_CODE`만 있음) | 은행별 형식·체크섬으로 `PatternRecognizer`/커스텀 Recognizer 직접 작성 |
| 성명 `PERSON` | spaCy NER 기반, 기본 모델 `en_core_web_lg`(영어) | spaCy `ko_core_news_lg`(또는 `ko_core_news_sm`/`md`)를 `nlp_configuration`에 `lang_code: ko`로 지정하거나 Stanza·Transformers 한국어 모델 사용 |
| 전각·숨은문자 | 기본 정규화 안 함 | `AnalyzerEngine(text_normalizer=FullWidthAndInvisibleCharsNormalizer())` 지정 |
| 한글에 붙은 숫자 | `CjkSpacingNormalizer`는 PR [#2454](https://github.com/data-privacy-stack/presidio/pull/2454)로 **아직 열려 있음**(미병합, CI failure) | "주민번호900101-1234567"처럼 한글에 바로 붙은 값은 직접 공백·정규화 전처리 |

예를 들어 `KR_RRN`의 정규식 `(?<!\d)\d{2}(0[1-9]|1[0-2])(0[1-9]|[12]\d|3[01])(-?)[1-4]\d{6}(?!\d)`은 `제 주민등록번호는 900101-1234567 입니다`나 하이픈 없는 `9001011234567`은 잡지만, 외국인등록번호 형식(`900101-5234567`)과 휴대전화(`010-1234-5678`)는 잡지 못합니다. 언어 설정을 `ko`로 두고 인식기를 켠 뒤, 실제 업무 문서로 오탐·미탐을 측정하는 일이 필수입니다.

## 보안 · 운영 시 꼭 챙길 주의사항

- **"100% 탐지"를 보장하지 않습니다.** README는 경고 상자에서 "Presidio는 자동 탐지 메커니즘을 쓰므로 모든 민감 정보를 찾는다는 보장이 없고, 따라서 추가 시스템과 보호를 함께 써야 한다"고 명시합니다. FAQ도 미탐(false negative)과 오탐(false positive)의 트레이드오프를 인정하며, 임계값 조정·불필요 인식기 제거·인식기 교체로 보완하라고 안내합니다. **개인정보보호법·GDPR 같은 법령 준수를 자동으로 보증하는 도구가 아닙니다.** 법적 판단(익명화인지 가명처리인지, 가명정보 결합·반출 규정 등)은 조직의 법무·개인정보 조직이 별도로 검토해야 합니다.
- **한국어 기본 인식기는 꺼져 있고 범위가 좁습니다.** 위 체크리스트처럼 `KR_RRN`·`KR_FRN`·`KR_DRIVER_LICENSE`·`KR_PASSPORT`·`KR_BRN`은 `enabled: false`이고 `ko` 언어 설정이 필요합니다. 한국 계좌번호 인식기는 없고, `PhoneRecognizer` 기본 지역에 KR이 없으며, `PERSON`은 영어 spaCy 모델이라 한국 이름을 기대하기 어렵습니다. `KR_RRN`의 문맥어도 영문뿐입니다. **커스텀 Recognizer·한국어 NLP 모델·자체 테스트 세트가 필수**입니다.
- **평가 도구가 따로 있습니다.** 저장소와 별도로 [data-privacy-stack/presidio-research](https://github.com/data-privacy-stack/presidio-research)가 모델·인식기 평가와 가짜 PII 데이터 생성을 제공합니다. 도입 전에 우리 데이터로 미탐·오탐을 측정하는 데 쓰라는 것이 FAQ의 권고입니다.
- **REST API에는 인증이 없습니다.** FAQ의 "Authentication and Authorization" 경고는 "Presidio API 엔드포인트는 설계상 내장 인증이 없다. 컨테이너를 가볍게 유지하려는 의도이므로 API 게이트웨이·리버스 프록시·서비스 메시 같은 별도 계층에서 인증·인가를 붙이고, 인증 계층 없이 신뢰할 수 없는 네트워크에 직접 노출하지 말라"고 강조합니다. AISIX 샘플도 `127.0.0.1`과 사설 네트워크에만 바인딩합니다. 사내망에서도 최소한 게이트웨이 뒤에 두고, 로그·메트릭에 원문 PII가 남지 않게 하세요.
- **이미지 모듈은 beta, 정형 모듈은 alpha입니다.** Image Redactor 문서 첫 줄은 **"이 패키지는 아직 beta이며 production ready가 아니다"** 라고 적습니다. OCR은 Tesseract v5.2.0로 테스트됐지만 기울어진 글씨·저해상도·손글씨·표 안의 작은 글자에서 인식률이 떨어지고, OCR이 놓친 글자는 가려지지 않습니다. DICOM은 **픽셀 글자만** 가리고 메타데이터 PII는 지우지 않습니다. Structured는 alpha라 기능이 바뀔 수 있고 "일부 민감 정보는 자동 탐지되지 않을 수 있다"고 경고합니다. 이미지·표 데이터는 **사람 검수 + 이중 도구**를 두세요.
- **LLM 인식기는 데이터가 LLM으로 갑니다.** LangExtract 기반 `BasicLangExtractRecognizer`는 기본 설정이 Ollama 로컬 모델(`qwen2.5:1.5b`, `http://localhost:11434`)이지만, `AzureOpenAILangExtractRecognizer`는 텍스트를 Azure OpenAI로 보냅니다. 초기화 시 연결을 검증하지 않고 첫 `analyze()` 때 오류가 납니다. 클라우드 LLM 인식기를 쓸 때는 "PII를 지우려고 PII를 외부로 보내는" 역설이 생기지 않는지 데이터 처리 동의·국외 이전 정책을 먼저 확인하세요. `docker-compose.yml`의 Ollama 구성은 로컬 검증용으로 보고, 운영에서는 모델·프롬프트·타임아웃을 YAML로 고정하세요.
- **이미지·텍스트를 외부 AI로 보내기 전 로컬 비식별화부터.** Presidio는 로컬에서 돌아가는 SDK라 데이터가 밖으로 나가기 전에 마스킹하는 용도에 맞습니다. 다만 위처럼 100% 탐지를 보장하지 않으므로, 외부 전송 전에는 ① Presidio로 마스킹, ② 탐지 잔여물 점검(수동·2차 규칙), ③ 전송 로그에 원문이 남지 않는지 확인의 다층 구조를 권합니다.
- **암호화·복호화는 가명화입니다.** `encrypt`/`decrypt`는 키가 있으면 원문으로 되돌릴 수 있고, `custom` 람다로 만든 대체 값도 매핑을 보관하면 재식별이 가능합니다. AES 키는 코드·이미지에 넣지 말고 별도 비밀 저장소에 두세요. 반대로 `replace`·`redact`·`hash`(솔트 없음)는 되돌리기 어렵지만, 해시는 원래 값의 공간이 좁으면 대입 공격으로 추측될 수 있습니다.
- **버전·이미지 출처를 고정하세요.** 레거시 `mcr.microsoft.com/presidio-*`는 더 이상 업데이트되지 않습니다. 반드시 `ghcr.io/data-privacy-stack/presidio-*`를 쓰고, `:latest` 대신 릴리스 태그(예: `2.2.366`)를 고정하세요. 2.2.366은 Python 3.10 지원을 끝냈고 기본 이미지의 취약점을 대폭 줄였으며, 2.2.365는 `KrPassportRecognizer` 등 한국 인식기의 `TypeError`(#2170)를 고쳤습니다. 한국어 인식기를 쓴다면 2.2.365 이상이 필요합니다.
- **커뮤니티 거버넌스 프로젝트의 한계를 알고 도입하세요.** 상업 회사 소유가 아니고 보증·SLA가 없으며 유지보수는 자원봉사 기반입니다. 조회 시점에 열린 이슈 156·열린 PR 310(합계 `open_issues_count` 466)이고, 최신 `main` CI는 성공했지만 열린 PR 일부(예: #2454)는 CI가 실패 상태입니다. 운영 고객 데이터 경로에 넣을 때는 버전 고정, 자체 회귀 테스트, 업데이트 구독(`CHANGELOG.md`)이 필요합니다. FAQ도 "전용 ML 모델을 쓰는 SaaS(PII 탐지 서비스)가 엔티티 범위·정확도에서 더 나을 수 있고, Presidio는 병행해서 쓰는 것이 최적일 수 있다"고 솔직하게 적습니다.
- **취약점은 비공개로 신고합니다.** `SECURITY.md`는 공개 이슈 대신 GitHub Private Vulnerability Reporting([신고 링크](https://github.com/data-privacy-stack/presidio/security/advisories/new))을 쓰라고 안내하며, 접수 후 48시간 안에 확인 응답, 수정 후 보안 권고문 공개 절차를 밝힙니다.

## 오늘의 실무 포인트 (인사이트)

**첫째, Presidio는 "AI 도입의 마지막 잠금장치"가 아니라 "데이터가 밖으로 나가기 전의 검문소"입니다.** 이 블로그에서 소개한 오픈소스들을 나란히 놓으면 역할이 분명해집니다. [open-appsec](/openappsec-ml-waf-api-security/)은 요청을 ML로 판정하는 WAF, [Dynamic Immunity](/dynamic-immunity-ai-runtime-defense/)는 AI 런타임 방어 엔진, [Stop-Artex-Against](/stop-artex-against-agentic-defense/)는 AI 공격 에이전트에 맞선 방어 템플릿, [NVIDIA garak](/nvidia-garak-llm-vulnerability-scanner/)은 LLM 자체를 공격해 약점을 찾는 스캐너, [AnythingLLM](/anything-llm-local-ai-rag-agent/)은 문서 RAG 에이전트입니다. Presidio는 그 사이에서 **프롬프트와 문서가 모델·RAG 저장소·외부 SaaS로 넘어가기 전에 개인정보를 걷어내는 SDK**입니다. LiteLLM 가드레일 콜백 하나, 게이트웨이 한 지점에 붙일 수 있다는 점이 실무적 강점입니다.

**둘째, 금융권 실무에서는 "한국어 설정과 커스텀 인식기"가 도입의 진짜 공수입니다.** 기본 설정은 영문 `en_core_web_lg`이고 한국 인식기 5종은 꺼져 있으며, 계좌번호 인식기는 아예 없고, `PhoneRecognizer`도 `supported_regions=["KR"]`를 넣어야 합니다. `KR_RRN`조차 문맥어가 영문이라 "주민등록번호"라는 단어 옆에 있어도 점수 보강을 못 받고, 2020년 10월 이후 발급된 무작위 뒷자리 번호는 체크섬 검증이 적용되지 않습니다. 그래서 실제 도입 순서는 ① `default_recognizers.yaml`에서 KR 인식기 5종 활성화 + `ko_core_news_lg` 지정, ② `PhoneRecognizer(supported_regions=["KR"])`로 교체, ③ 계좌번호·사번·고객번호용 `PatternRecognizer` 작성, ④ `presidio-research`로 우리 문서 100~200건의 미탐·오탐 측정, ⑤ 임계값 조정과 2차 검수의 순서가 맞습니다. 이 작업을 "설정 몇 줄"로 보면 미탐이 고객 데이터 유출로 이어집니다.

**셋째, Microsoft가 넘긴 8년차 커뮤니티 프로젝트라는 점은 양날의 검입니다.** ★ 12,835·기여자 225명·릴리스 `2.2.366`·distroless 이미지·취약점 정리(Trivy 345→113)처럼 유지보수는 활발하고, `main` CI도 성공 상태입니다. 반면 보증·SLA가 없고, 열린 이슈·PR이 466개이며, 이미지 모듈은 beta·정형 모듈은 alpha입니다. 도입한다면 ① 릴리스 태그 고정 + GHCR 이미지, ② 자체 평가 세트와 회귀 테스트, ③ 필요하면 Azure AI Language 같은 상용 PII 서비스와 병행(FAQ 권고), ④ API는 사내 게이트웨이 뒤에 두는 구조가 현실적인 답입니다. "무료 오픈소스니까 그냥 쓰자"가 아니라, **우리 데이터에 맞게 튜닝하고 검증하는 비용까지 포함해 판단**해야 하는 도구입니다.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요? 회사에서 상업적으로 써도 되나요?

네. **MIT 라이선스**이고 저작권자는 "Presidio Contributors"입니다. 상업적 사용·수정·재배포가 가능하며, 별도 라이선스 키나 유료 플랜이 없습니다. 다만 상업 회사가 소유한 제품이 아니라서 **보증·SLA가 없고**, 어떤 회사의 공식 제품도 아닙니다. SaaS로 감싸서 판매하는 경우에도 MIT 저작권 고지를 유지해야 합니다.

### Q. 예전에 "Microsoft Presidio"로 쓰던 프로젝트인데, 지금 저장소가 맞나요?

맞습니다. 원래 Microsoft에서 만든 프로젝트였고, 지금은 GitHub 조직 **Data Privacy Stack**의 독립적·커뮤니티 거버넌스 프로젝트로 이관됐습니다. 기존 GitHub URL·문서 링크는 새 위치로 리디렉션되고, MIT 라이선스·기존 API·문서는 그대로 유지됩니다. 다만 **Docker 이미지는 `mcr.microsoft.com/presidio-*`가 아니라 `ghcr.io/data-privacy-stack/presidio-*`** 를 써야 하며, 레거시 MCR 이미지는 더 이상 업데이트되지 않습니다. 이관 완료는 2.2.365(2026-10-25) 릴리스 노트에 반영됐습니다.

### Q. 한국어 주민등록번호·휴대전화·계좌번호·성명도 탐지하나요?

**부분적으로 됩니다.** ① 주민등록번호(`KR_RRN`)·외국인등록번호(`KR_FRN`)·운전면허(`KR_DRIVER_LICENSE`)·여권(`KR_PASSPORT`)·사업자등록번호(`KR_BRN`)는 인식기가 이미 있지만 **기본 설정에서 `enabled: false`이고 `ko` 언어 설정이 필요**합니다. `KR_RRN`은 성별 자리 1~4만 잡고 문맥어가 영문뿐이며, 2020년 10월 이후 번호는 체크섬 검증 대상이 아닙니다. ② 휴대전화는 `PhoneRecognizer`에 `supported_regions=["KR"]`를 넣어야 합니다(기본 지역 US·GB·DE·FR·IL·IN·CA·BR). ③ **한국 계좌번호 인식기는 없어** `PatternRecognizer`로 직접 만들어야 합니다. ④ 성명(`PERSON`)은 spaCy NER 기반이라 `ko_core_news_lg` 같은 한국어 모델을 NLP 엔진에 지정해야 한국 이름을 기대할 수 있습니다. ⑤ 한글에 바로 붙은 숫자(`주민번호900101-...`)를 다루는 CJK 정규화는 아직 PR #2454로 열려 있습니다. 결국 **커스텀 Recognizer + 한국어 NLP 모델 + 자체 테스트 세트**가 사실상 필수입니다.

### Q. Azure AI Language, Amazon Comprehend 같은 상용 PII 탐지 서비스와 뭐가 다른가요?

공식 FAQ의 답은 이렇습니다. **Presidio는 커스터마이즈하도록 만든 라이브러리**이고, 상용 SaaS는 전용 ML 모델과 로직을 써서 엔티티 범위·정확도가 더 나을 수 있습니다. Presidio의 강점은 다른 서비스가 지원하지 않는 엔티티·값(예: 사내 계좌번호, 특정 양식)을 커스텀 인식기로 추가할 수 있다는 점이고, FAQ는 **상용 PII 탐지 서비스와 Presidio를 병행**할 때 최적의 결과가 나온다고 소개합니다. 비용·데이터 외부 전송 규제가 있는 금융·공공 환경에서는 **로컬에서 먼저 마스킹하는 Presidio + 필요 시 상용 서비스 교차 검증** 조합이 현실적입니다.

### Q. Docker로 띄워 REST API로 쓰려는데 인증은 어떻게 붙이나요?

Presidio 컨테이너에는 **인증·인가 기능이 의도적으로 없습니다**. FAQ는 컨테이너를 가볍게 유지하기 위한 설계라며, **API 게이트웨이·리버스 프록시·서비스 메시 같은 별도 인프라 계층에서 인증을 붙이고, 인증 없이 신뢰할 수 없는 네트워크에 직접 노출하지 말라**고 권고합니다. 실무적으로는 `127.0.0.1` 또는 사설 네트워크에 바인딩하고, 사내 게이트웨이에서 OIDC·mTLS·API 키를 검증한 뒤 라우팅하며, `:latest` 대신 `2.2.366`처럼 릴리스 태그를 고정하세요. 2.2.366에는 셸·패키지 관리자가 없는 distroless 이미지(`-distroless` 태그)도 있습니다.

### Q. Presidio가 개인정보를 100% 찾아 주고, 법 준수도 보장해 주나요?

아니요. README와 FAQ는 **자동 탐지의 한계상 모든 민감 정보를 찾는다는 보장이 없고, 추가 시스템과 보호가 필요하다**고 명시합니다. 오탐·미탐은 트레이드오프이며 임계값 조정·불필요 인식기 제거·커스텀 인식기·평가(`presidio-research`)로 줄일 수 있지만 0으로 만들 수는 없습니다. 또한 `encrypt`/`decrypt`처럼 복원 가능한 연산은 익명화가 아니라 가명화에 가깝고, 법적 익명처리·가명정보 결합·국외 이전 판단은 별도 법무·개인정보 검토가 필요합니다. Presidio는 그 검토를 **돕는 기술적 수단**이지, 준수를 자동으로 보증하는 인증 도구가 아닙니다. 이미지 모듈은 beta, 정형 모듈은 alpha라는 성숙도 차이도 함께 고려하세요.

## 공식 링크 모음

- GitHub 저장소: [https://github.com/data-privacy-stack/presidio](https://github.com/data-privacy-stack/presidio) · [조직 Data Privacy Stack](https://github.com/data-privacy-stack) · [Discussions](https://github.com/data-privacy-stack/presidio/discussions) · [Issues](https://github.com/data-privacy-stack/presidio/issues) · [Pull requests](https://github.com/data-privacy-stack/presidio/pulls) · [Releases](https://github.com/data-privacy-stack/presidio/releases)
- 공식 사이트·문서: [presidio.dataprivacystack.org](https://presidio.dataprivacystack.org) · [문서(GitHub Pages)](https://data-privacy-stack.github.io/presidio/) · [설치](https://presidio.dataprivacystack.org/installation/) · [지원 엔티티 목록](https://presidio.dataprivacystack.org/supported_entities/) · [FAQ](https://presidio.dataprivacystack.org/faq/) · [프로젝트 이관 안내](https://presidio.dataprivacystack.org/project_transition/) · [Hugging Face 데모](https://huggingface.co/spaces/presidio/presidio_demo)
- 모듈 문서: [Analyzer](https://presidio.dataprivacystack.org/analyzer/) · [Anonymizer](https://presidio.dataprivacystack.org/anonymizer/) · [Image Redactor](https://presidio.dataprivacystack.org/image-redactor/) · [Structured](https://presidio.dataprivacystack.org/structured/) · [인식기 추가](https://presidio.dataprivacystack.org/analyzer/adding_recognizers/) · [언어 추가](https://presidio.dataprivacystack.org/analyzer/languages/) · [NLP 모델 커스터마이즈](https://presidio.dataprivacystack.org/analyzer/customizing_nlp_models/) · [전각·숨은문자 정규화](https://presidio.dataprivacystack.org/analyzer/text_normalization/) · [샘플](https://presidio.dataprivacystack.org/samples/) · [Docker 사용](https://presidio.dataprivacystack.org/samples/docker/) · [LLM(LangExtract) 인식기 가이드](https://presidio.dataprivacystack.org/samples/python/langextract/)
- PyPI: [presidio-analyzer](https://pypi.org/project/presidio-analyzer/) · [presidio-anonymizer](https://pypi.org/project/presidio-anonymizer/) · [presidio-image-redactor](https://pypi.org/project/presidio-image-redactor/) · [presidio-structured](https://pypi.org/project/presidio-structured/) · [presidio-cli](https://pypi.org/project/presidio-cli/)
- 컨테이너·릴리스: [GitHub Container Registry 패키지](https://github.com/orgs/data-privacy-stack/packages) · [릴리스 2.2.366](https://github.com/data-privacy-stack/presidio/releases/tag/2.2.366) · [CHANGELOG](https://github.com/data-privacy-stack/presidio/blob/main/CHANGELOG.md) · [최신 main CI 실행 52056763432](https://github.com/data-privacy-stack/presidio/actions/runs/52056763432) · [열린 PR #2454 (CjkSpacingNormalizer)](https://github.com/data-privacy-stack/presidio/pull/2454) · [보안 취약점 신고](https://github.com/data-privacy-stack/presidio/security/advisories/new) · [OpenSSF Best Practices](https://www.bestpractices.dev/projects/6076)
- 한국어 설정 참고: [default_recognizers.yaml (KR 인식기 5종 enabled:false)](https://github.com/data-privacy-stack/presidio/blob/main/presidio-analyzer/presidio_analyzer/conf/default_recognizers.yaml) · [KrRrnRecognizer 소스](https://github.com/data-privacy-stack/presidio/blob/main/presidio-analyzer/presidio_analyzer/predefined_recognizers/country_specific/korea/kr_rrn_recognizer.py) · [PhoneRecognizer 소스](https://github.com/data-privacy-stack/presidio/blob/main/presidio-analyzer/presidio_analyzer/predefined_recognizers/generic/phone_recognizer.py) · [언어 설정 예시](https://github.com/data-privacy-stack/presidio/blob/main/docs/analyzer/languages-config.yml) · [Analyzer README(LangExtract·Ollama)](https://github.com/data-privacy-stack/presidio/blob/main/presidio-analyzer/README.md) · [docker-compose.yml](https://github.com/data-privacy-stack/presidio/blob/main/docker-compose.yml)
- 연동 샘플: [LiteLLM 가드레일](https://github.com/data-privacy-stack/presidio/blob/main/docs/samples/docker/litellm.md) · [LiteLLM PII masking 문서](https://docs.litellm.ai/docs/proxy/guardrails/pii_masking_v2) · [AISIX AI Gateway 샘플](https://github.com/data-privacy-stack/presidio/blob/main/docs/samples/docker/aisix.md) · [AISIX 저장소](https://github.com/api7/aisix) · [평가 도구 presidio-research](https://github.com/data-privacy-stack/presidio-research)

> 기준: 저장소 메타데이터(별 **12,835** · 포크 **1,609** · 열린 이슈 **156** · 열린 PR **310** · 닫힌 이슈 532 · 닫힌 PR 1,540 · `open_issues_count` 466 · 구독자 97 · 기여자 API 225명(익명 포함 235명) · 생성 2018-05-04 20:08 KST · `pushed_at` 2026-12-27 13:27 KST · 최신 커밋 `a4ed728` · 최신 릴리스 `2.2.366` 2026-10-27 18:26 KST · MIT · 주제 태그 20개 · 저장소 크기 약 336MB)는 **2026-12-27 22:50 KST GitHub API** 조회 값입니다. 기능·명령·제약·수치는 같은 날 저장소의 `README.MD`, `docs/project_transition.md`, `docs/faq.md`, `docs/installation.md`, `docs/supported_entities.md`, `docs/text_anonymization.md`, `docs/analyzer/index.md`, `docs/anonymizer/index.md`, `docs/image-redactor/index.md`, `docs/structured/index.md`, `docs/getting_started/*`, `docs/samples/docker/{index,litellm,aisix}.md`, `docs/analyzer/{adding_recognizers,languages,recognizer_registry_provider,analyzer_engine_provider,text_normalization}.md`, `CHANGELOG.md`, `SECURITY.md`, `docker-compose.yml`, `presidio-analyzer/README.md`, `presidio-analyzer/presidio_analyzer/conf/{default_recognizers.yaml,langextract_config_basic.yaml}`와 한국어 인식기 5종 소스를 확인해 정리했습니다. 수치와 기능은 이후 바뀔 수 있습니다.
