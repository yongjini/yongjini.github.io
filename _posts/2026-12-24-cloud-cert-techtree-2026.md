---
layout: post
title: "[자격증 위키] 2026 클라우드 자격증 테크트리 (AWS · Azure · GCP · 쿠버네티스)"
description: "[자격증 위키] 2026년 12월 공식 안내 기준으로 AWS·Azure·GCP·쿠버네티스(CNCF) 클라우드 자격증을 입문→실무→전문가→보안 4단계 테크트리로 정리하고, 바뀐 시험 코드(AI-200·SC-500·SOA-C03)와 응시료·한국어 응시 여부·갱신 비용을 비교합니다."
date: 2026-12-24 17:30:00 +0900
categories: ["자격증"]
tags: ["자격증", "클라우드", "AWS", "Azure", "GCP", "Kubernetes"]
image:
  path: /images/cert-cloud-2026.png
---

클라우드 자격증은 크게 **AWS · Microsoft Azure · Google Cloud(GCP)** 세 진영과, 벤더 중립인 **쿠버네티스(CNCF · Linux Foundation)** 트랙으로 나뉩니다. 같은 "Associate"라도 응시료, 한국어 응시 가능 여부, 유효기간과 갱신 방식이 제각각이고, 2026년에는 AWS와 Azure 모두 시험 코드가 교체된 자격증이 나왔습니다.

이 글은 **2026년 12월 각 제공사 공식 안내 기준**으로 클라우드 자격증을 `입문 → 실무 → 전문가 → 보안·특화` 4단계 테크트리로 정리하고, 시험별 스펙과 역할별 추천 순서를 한곳에 모은 공개 위키입니다. 전체 인덱스는 [자격증 위키 전체 로드맵](https://blog.hoduri.com/cert-wiki-roadmap-2026/)에서 보실 수 있습니다.

<a id="techtree"></a>
## 클라우드 자격증 테크트리 한눈에 보기

<div class="cloud-tree-wrap">
  <div class="cloud-tree">
    <section class="cloud-tree-col stage-1">
      <div class="cloud-tree-head">
        <span class="cloud-tree-step">STEP 1</span>
        <strong>입문 · Foundational</strong>
        <em>클라우드 용어와 기본 개념을 증명</em>
      </div>
      <ul class="cloud-tree-items">
        <li><span class="cloud-prov prov-aws">AWS</span><b>Cloud Practitioner (CLF-C02)</b><small>클라우드 기초 · 한국어 · 3년</small></li>
        <li><span class="cloud-prov prov-aws">AWS</span><b>AI Practitioner (AIF-C01)</b><small>AI/ML 기초 · 한국어 · 3년</small></li>
        <li><span class="cloud-prov prov-azure">Azure</span><b>Fundamentals (AZ-900)</b><small>클라우드 기초 · 한국어 · 만료 없음</small></li>
        <li><span class="cloud-prov prov-azure">Azure</span><b>SC-900 보안·컴플라이언스 기초</b><small>보안 입문 · 한국어 · 만료 없음</small></li>
        <li><span class="cloud-prov prov-gcp">GCP</span><b>Cloud Digital Leader (CDL)</b><small>비즈니스 리더용 · 한국어 미지원</small></li>
        <li><span class="cloud-prov prov-k8s">K8s</span><b>KCNA</b><small>클라우드 네이티브 입문 · 객관식</small></li>
      </ul>
    </section>
    <section class="cloud-tree-col stage-2">
      <div class="cloud-tree-head">
        <span class="cloud-tree-step">STEP 2</span>
        <strong>실무 · Associate</strong>
        <em>설계 · 개발 · 운영을 직접 수행</em>
      </div>
      <ul class="cloud-tree-items">
        <li><span class="cloud-prov prov-aws">AWS</span><b>Solutions Architect – Associate (SAA-C03)</b><small>설계 실무 · 한국어 · 3년</small></li>
        <li><span class="cloud-prov prov-aws">AWS</span><b>Developer – Associate (DVA-C03)</b><small>개발 실무 · 2026-12 개정 · 한국어</small></li>
        <li><span class="cloud-prov prov-aws">AWS</span><b>CloudOps Engineer – Associate (SOA-C03)</b><small>운영 실무 · 한국어 종료(영어·일본어)</small></li>
        <li><span class="cloud-prov prov-azure">Azure</span><b>Administrator Associate (AZ-104)</b><small>Azure 운영 실무 · 한국어 · 1년 갱신</small></li>
        <li><span class="cloud-prov prov-azure">Azure</span><b>AI Cloud Developer Associate (AI-200)</b><small>구 AZ-204 대체 · 한국어 · 1년 갱신</small></li>
        <li><span class="cloud-prov prov-gcp">GCP</span><b>Associate Cloud Engineer (ACE)</b><small>배포·운영 실무 · 한국어 미지원</small></li>
        <li><span class="cloud-prov prov-k8s">K8s</span><b>CKA</b><small>관리자 실기 2시간 · 선행 없음</small></li>
        <li><span class="cloud-prov prov-k8s">K8s</span><b>CKAD</b><small>애플리케이션 개발자 실기 2시간</small></li>
      </ul>
    </section>
    <section class="cloud-tree-col stage-3">
      <div class="cloud-tree-head">
        <span class="cloud-tree-step">STEP 3</span>
        <strong>전문가 · Professional / Expert</strong>
        <em>아키텍처 설계와 조직 단위 의사결정</em>
      </div>
      <ul class="cloud-tree-items">
        <li><span class="cloud-prov prov-aws">AWS</span><b>Solutions Architect – Professional (SAP-C03)</b><small>2026-11 개정 · 한국어 · 3년</small></li>
        <li><span class="cloud-prov prov-azure">Azure</span><b>Solutions Architect Expert (AZ-305)</b><small>AZ-104 선행 필수 · 한국어 · 1년 갱신</small></li>
        <li><span class="cloud-prov prov-gcp">GCP</span><b>Professional Cloud Architect (PCA)</b><small>케이스 스터디 포함 · 영어·일본어 · 2년</small></li>
      </ul>
    </section>
    <section class="cloud-tree-col stage-4">
      <div class="cloud-tree-head">
        <span class="cloud-tree-step">STEP 4</span>
        <strong>보안 · 특화 (Specialty / CKS)</strong>
        <em>실무 경력 위에 얹는 차별화 트랙</em>
      </div>
      <ul class="cloud-tree-items">
        <li><span class="cloud-prov prov-aws">AWS</span><b>Security – Specialty (SCS-C03)</b><small>한국어 · 3년 · $300</small></li>
        <li><span class="cloud-prov prov-azure">Azure</span><b>Cloud and AI Security Engineer Associate (SC-500)</b><small>구 AZ-500 대체 · 한국어 · 1년 갱신</small></li>
        <li><span class="cloud-prov prov-azure">Azure</span><b>Security Operations Analyst Associate (SC-200)</b><small>Sentinel·Defender 운영 · 한국어</small></li>
        <li><span class="cloud-prov prov-gcp">GCP</span><b>Professional Cloud Security Engineer (PCSE)</b><small>영어·일본어 · 2년</small></li>
        <li><span class="cloud-prov prov-k8s">K8s</span><b>CKS</b><small>CKA 합격 선행 필수 · 실기 2시간</small></li>
      </ul>
    </section>
  </div>
</div>

<p class="cloud-tree-caption">화살표는 권장 학습 순서이며, 공식 필수 선행 조건은 <strong>AZ-305의 AZ-104 취득</strong>과 <strong>CKS의 CKA 합격 이력</strong> 두 가지입니다. 나머지 자격은 선행 자격 없이 바로 응시할 수 있습니다. 좁은 화면에서는 STEP 1부터 4까지 세로로 이어서 볼 수 있습니다.</p>

<a id="changes"></a>
## 2026년에 코드가 바뀐 시험 — 응시 전 꼭 확인

2026년은 클라우드 자격증 코드 교체가 많았던 해입니다. 검색 결과나 오래된 교재의 코드를 그대로 준비하지 않도록 아래 변경 사항을 먼저 확인하세요.

- **AWS SysOps → CloudOps Engineer (SOA-C03)**: 2025년 9월 30일부터 종료된 SysOps Administrator – Associate(SOA-C02)를 대신하는 이름입니다. 내용에 컨테이너와 멀티 계정·멀티 리전, IaC가 추가됐고, **한국어·중국어(간체) 시험은 2026년 11월 19일 이후 종료**되어 지금은 영어·일본어만 제공됩니다.
- **AWS Developer Associate DVA-C02 → DVA-C03**: 2026년 12월 1일부터 DVA-C03으로 교체됐습니다. 문항 수·시간·응시료($150)는 같고, AI 지원 개발 도구와 AI 서비스 보안 영역이 더해졌습니다.
- **AWS Solutions Architect Professional SAP-C02 → SAP-C03**: 2026년 11월 17일부터 SAP-C03으로 교체됐습니다. 생성형 AI·에이전틱 아키텍처, 포스트 양자 암호화, DevSecOps 자동화가 범위에 들어왔고 한국어 시험도 제공됩니다.
- **AWS Security Specialty SCS-C02 → SCS-C03**: SCS-C03이 현행이며 한국어 시험은 계속 유지됩니다. 다만 중국어(간체)·스페인어(라틴아메리카)·포르투갈어(브라질) 버전은 2026년 12월 31일 이후 종료됩니다.
- **Azure AZ-204 → AI-200**: AZ-204(Azure Developer Associate)는 2026년 7월 31일 종료됐고, 후속 시험은 **AI-200 (Azure AI Cloud Developer Associate)** 입니다. Python, 컨테이너, 벡터 데이터베이스, RAG 중심으로 바뀌었습니다.
- **Azure AZ-500 → SC-500**: AZ-500(Azure Security Engineer Associate)은 2026년 8월 31일 종료됐고, 후속 시험은 **SC-500 (Cloud and AI Security Engineer Associate)** 입니다. 기존 Azure 보안에 AI 워크로드 보호(Entra Agent ID, API Management AI Gateway, Defender for Cloud의 AI 보호)가 더해졌습니다. AZ-400(DevOps Engineer Expert)은 2027년 2월 1일 종료 예정입니다.
- **유효기간 체계가 다릅니다**: AWS는 모든 자격이 3년, Azure는 Fundamentals가 만료 없음이고 역할 기반 자격은 1년(무료 온라인 갱신), GCP는 Foundational·Associate 3년 / Professional 2년, CNCF는 2년입니다.

<a id="compare"></a>
## 시험별 비교표 — AWS · Azure · GCP

<div class="table-wrap" markdown="1">

| 자격증 (시험 코드) | 난이도 | 응시료 (USD) | 방식 · 시간 | 유효기간 · 갱신 | 한국어 응시 |
| --- | --- | --- | --- | --- | --- |
| **AWS** Cloud Practitioner (CLF-C02) | ★☆☆ 입문 | $100 (₩131,525) | 객관식 65문항 · 90분 | 3년 · 재시험 또는 상위 자격 | 가능 |
| **AWS** AI Practitioner (AIF-C01) | ★☆☆ 입문 | $100 (₩131,525) | 객관식 65문항 · 90분 | 3년 · 재시험 또는 ML Engineer Associate | 가능 |
| **AWS** Solutions Architect – Associate (SAA-C03) | ★★☆ 실무 | $150 (₩197,287) | 객관식 65문항 · 130분 | 3년 · 재시험 또는 SAP 합격 시 자동 갱신 | 가능 |
| **AWS** Developer – Associate (DVA-C03) | ★★☆ 실무 | $150 (₩197,287) | 객관식 65문항 · 130분 | 3년 · 재시험 또는 DevOps Professional | 가능 |
| **AWS** CloudOps Engineer – Associate (SOA-C03) | ★★★ 실무 | $150 (₩197,287) | 객관식 65문항 · 130분 | 3년 · 재시험 또는 DevOps Professional | 불가 (영어·일본어) |
| **AWS** Solutions Architect – Professional (SAP-C03) | ★★★★ 전문가 | $300 (₩394,575) | 객관식 75문항 · 180분 | 3년 · 재시험 | 가능 |
| **AWS** Security – Specialty (SCS-C03) | ★★★★ 특화 | $300 (₩394,575) | 객관식 65문항 · 170분 | 3년 · 재시험 | 가능 |
| **Azure** Fundamentals (AZ-900) | ★☆☆ 입문 | $99 | 객관식(40~60문항) · 45분 | 만료 없음 | 가능 |
| **Azure** Security, Compliance & Identity Fundamentals (SC-900) | ★☆☆ 입문 | $99 | 객관식 · 45분 | 만료 없음 | 가능 |
| **Azure** Administrator Associate (AZ-104) | ★★☆ 실무 | $165 | 100분 | 1년 · 무료 온라인 갱신 | 가능 |
| **Azure** AI Cloud Developer Associate (AI-200) | ★★★ 실무 | $165 | 120분 | 1년 · 무료 온라인 갱신 | 가능 |
| **Azure** Solutions Architect Expert (AZ-305) | ★★★★ 전문가 | $165 | 100분 | 1년 · 무료 온라인 갱신 · AZ-104 필수 | 가능 |
| **Azure** Cloud and AI Security Engineer Associate (SC-500) | ★★★ 보안 | $165 | 120분 | 1년 · 무료 온라인 갱신 | 가능 |
| **Azure** Security Operations Analyst Associate (SC-200) | ★★★ 보안 | $165 | 100분 내외 | 1년 · 무료 온라인 갱신 | 가능 |
| **GCP** Cloud Digital Leader (CDL) | ★☆☆ 입문 | $99 | 객관식 50~60문항 · 90분 | 3년 · 갱신 시험 $60 또는 Google Skills | 불가 (5개 언어) |
| **GCP** Associate Cloud Engineer (ACE) | ★★☆ 실무 | $125 | 객관식 50~60문항 · 120분 | 3년 · 갱신 시험 $75 | 불가 (4개 언어) |
| **GCP** Professional Cloud Architect (PCA) | ★★★★ 전문가 | $200 | 객관식 50~60문항 · 120분 (케이스 20~30%) | 2년 · 갱신 시험 $100 또는 Google Skills | 불가 (영어·일본어) |
| **GCP** Professional Cloud Security Engineer (PCSE) | ★★★★ 보안 | $200 | 객관식 50~60문항 · 120분 | 2년 · 재응시(갱신 할인 코드) 또는 Google Skills | 불가 (영어·일본어) |

</div>

## 시험별 비교표 — 쿠버네티스 (CNCF · Linux Foundation)

<div class="table-wrap" markdown="1">

| 자격증 (시험 코드) | 난이도 | 응시료 (USD) | 방식 · 시간 | 유효기간 · 갱신 | 한국어 응시 |
| --- | --- | --- | --- | --- | --- |
| **CNCF** KCNA (Kubernetes and Cloud Native Associate) | ★☆☆ 입문 | $250 (재시험 1회 포함) | 객관식 60문항 · 90분 · 75% | 2년 · 재시험 또는 CKA/CKAD 합격 시 자동 갱신 | 불가 (영어·일본어·중국어) |
| **CNCF** KCSA (Kubernetes and Cloud Native Security Associate) | ★☆☆ 입문 | $250 (재시험 1회 포함) | 객관식 60문항 · 90분 · 75% | 2년 · 재시험 또는 CKS 합격 시 자동 갱신 | 불가 (영어) |
| **CNCF** CKA (Certified Kubernetes Administrator) | ★★★ 실무 | $445 (재시험 1회 포함) | 실기 2시간 (CLI, Kubernetes v1.37) | 2년 · 재시험 | 불가 (영어·일본어·중국어) |
| **CNCF** CKAD (Certified Kubernetes Application Developer) | ★★★ 실무 | $445 (재시험 1회 포함) | 실기 2시간 (CLI) | 2년 · 재시험 | 불가 (영어·일본어·중국어) |
| **CNCF** CKS (Certified Kubernetes Security Specialist) | ★★★★ 특화 | $445 (재시험 1회 포함) | 실기 2시간 (CLI) · CKA 합격 선행 | 2년 · 재시험 · CKA 자동 연장 | 불가 (영어·일본어·중국어) |

</div>

<div class="wiki-note" markdown="1">
**응시료 읽는 법**: AWS는 2026년 5월 환율 기준 원화 금액(세금 별도)이며, 자격증을 1개 취득하면 **다음 시험 50% 할인**이 적용됩니다. Azure는 미국 기준가로 국가·지역마다 달라지고(예: 독일·프랑스 €126), Fundamentals는 $99·역할 기반은 $165입니다. GCP는 등록 수수료에 세금이 별도이며, 시험 일정을 취소·변경하면 수수료가 붙을 수 있습니다. Linux Foundation 시험은 응시료에 **재시험 1회와 12개월 응시 기한**이 포함되고, 연중 할인 행사가 자주 있으므로 결제 직전 가격을 확인하세요.
</div>

<div class="wiki-note" markdown="1">
**난이도 ★ 표기**: 공식 등급이 아니라 학습량과 실무 경험 요구 수준을 기준으로 이 위키에서 붙인 상대 지표입니다. AWS Specialty(SCS-C03)는 IT 보안 경력 5년, AWS 보안 실무 2년 이상을, GCP Professional은 업계 경력 3년 이상과 Google Cloud 설계·관리 1년 이상을 권장합니다. 권장 경험이지 응시 자격 제한은 아닙니다.
</div>

<a id="roles"></a>
## 역할별 추천 테크트리

### ① 클라우드 입문 · 기획 / 영업 (비개발 직군)

IT 전공이 아니거나 영업·기획·관리 직무에서 클라우드 용어를 맞춰야 한다면, **비용이 가장 낮고 한국어로 볼 수 있는 입문 자격**부터 시작하는 것이 효율적입니다.

1. **첫 자격**: Azure Fundamentals(AZ-900, $99·한국어·만료 없음) 또는 AWS Cloud Practitioner(CLF-C02, $100·한국어·3년). 두 시험 모두 개념 위주이며 코딩은 요구하지 않습니다.
2. **AI 기초를 얹고 싶다면**: AWS AI Practitioner(AIF-C01, $100·한국어) 또는 Microsoft AI-901(한국어). AI 자격증이 처음이라면 [무료 수료증 · 정식 AI 자격증 총정리](https://blog.hoduri.com/ai-certs-free-badges-2026/)에서 무료 배지부터 훑고 오는 방법도 있습니다.
3. **선택 확장**: Google Cloud Digital Leader(CDL, $99)는 비즈니스 의사결정자용이지만 **한국어 시험이 없어** 영어 또는 일본어로 응시해야 합니다. 영어 부담이 크면 AZ-900 + CLF-C02 조합이 무난합니다.
4. **보안 용어까지**: Azure SC-900($99·한국어·만료 없음)은 보안·컴플라이언스·ID 기초를 다뤄, 금융권·공공기관 프로젝트에서 대화를 맞추는 데 유용합니다.

### ② 인프라 · 운영 · 아키텍트

가장 수요가 큰 트랙입니다. 한 클라우드를 깊게 파고, 쿠버네티스를 병행하는 조합이 국내 채용 공고에서도 많이 보입니다.

**AWS 루트**
- CLF-C02(선택, 1~2주) → **SAA-C03(6~8주)** → CloudOps Engineer(SOA-C03, 6~8주) 또는 Developer(DVA-C03, 6~8주) → **SAP-C03(10~12주)**
- SAA-C03은 한국어로 응시할 수 있고 채용·이직에서 인지도가 높아 첫 실무 자격으로 가장 많이 선택됩니다. SAP-C03을 합격하면 SAA-C03은 자동 갱신됩니다.

**Azure 루트**
- AZ-900(선택) → **AZ-104(6~8주)** → **AZ-305(8~10주)**. AZ-305는 AZ-104(Azure Administrator Associate) 취득이 **필수 선행 조건**이고, 두 자격 모두 매년 무료 온라인 평가로 따로 갱신해야 합니다.
- Azure 개발 직무라면 AZ-104 대신 AI-200(Azure AI Cloud Developer Associate)을 선택합니다.

**GCP 루트**
- CDL(선택) → **ACE(6~8주)** → **PCA(10~12주)**. Professional은 2년 유효이며 케이스 스터디가 점수의 20~30%를 차지합니다. 시험은 영어·일본어만 제공됩니다.

**쿠버네티스 병행**
- **KCNA(객관식, 3~4주)** → **CKA(실기, 8~10주)** → CKAD(실기, 6~8주) 또는 CKS(실기, CKA 합격 후). CKA/CKAD/CKS는 kubernetes.io 공식 문서를 시험 중 참고할 수 있는 실기 시험이라 손으로 익히지 않으면 통과가 어렵습니다.

### ③ 클라우드 보안 (DevSecOps)

보안 트랙은 "클라우드 기본 구조 + 보안 통제"를 함께 증명합니다. 클라우드 자격 1개로 기본을 만든 뒤 보안 특화 시험으로 넘어가는 순서가 좋습니다.

1. **기반**: SAA-C03 또는 AZ-104 중 하나로 네트워크·IAM·암호화 구조를 먼저 익힙니다.
2. **AWS 보안**: **Security – Specialty(SCS-C03, $300·한국어)**. IT 보안 경력 5년·AWS 보안 실무 2년 이상을 권장합니다.
3. **Azure 보안**: SC-900(입문) → SC-200(Sentinel·Defender 운영, 선택) → **SC-500(Cloud and AI Security Engineer Associate, $165·한국어)**. 종료된 AZ-500 대신 SC-500이 현행입니다.
4. **GCP 보안**: **Professional Cloud Security Engineer(PCSE, $200)**. 영어·일본어만 제공됩니다.
5. **쿠버네티스 보안**: CKA 합격 후 **CKS(실기 2시간, $445)**. CKS를 취득하면 CKA 유효기간이 CKS 만료일에 맞춰 자동 연장됩니다(2026년 6월 18일 이후 취득·갱신분부터).
6. **거버넌스 확장**: 클라우드 보안 위에 AI 규제·리스크 통제를 얹으려면 [AI 보안 · 거버넌스 자격증 가이드](https://blog.hoduri.com/ai-security-governance-certs-2026/)의 IAPP AIGP, ISO/IEC 42001, 국내 정보보안기사·CPPG와 함께 로드맵을 짜는 것이 좋습니다.

<a id="tips"></a>
## 실무 활용 포인트

- **한국어 응시 가능 여부를 먼저 확인하세요.** AWS는 CloudOps Engineer(SOA-C03)를 뺀 주요 시험이 한국어로 제공되고, Azure는 AZ-900·SC-900·AZ-104·AI-200·AZ-305·SC-500·SC-200 모두 한국어를 지원합니다. 반면 **GCP는 전 시험 한국어 미지원**(영어·일본어 중심, CDL·ACE는 스페인어·포르투갈어 추가, CDL은 프랑스어도), **CNCF도 한국어 미지원**(CKA·CKAD·CKS·KCNA는 영어·일본어·중국어, KCSA는 영어 전용)입니다.
- **갱신 비용까지 보고 고르세요.** AWS·GCP는 3년(Professional은 2년)마다 재시험이나 상위 자격으로 갱신하고, Azure 역할 기반 자격은 매년 무료 온라인 평가로 갱신합니다. 갱신 평가는 만료 6개월 전부터 열리고, 만료 후에는 재응시가 불가능해 시험을 다시 봐야 합니다.
- **AWS 50% 할인 활용**: AWS 자격증을 하나라도 취득하면 다음 AWS 시험을 50% 할인받을 수 있습니다. 첫 자격을 CLF-C02나 SAA-C03으로 취득한 뒤 SAP-C03·SCS-C03 응시료를 아끼는 식이 실용적입니다.
- **Azure 시험은 공식 문서 검색이 허용됩니다.** AZ-104·AZ-305 등 역할 기반 시험은 시험 중 Microsoft Learn 문서 검색이 가능하므로, 외우기보다 서비스 선택 기준과 설계 트레이드오프를 익히는 것이 중요합니다.
- **시험 직전 코드를 확인하세요.** 2026년에도 SOA-C03 한국어 종료, DVA-C03·SAP-C03 교체, AZ-204·AZ-500 종료처럼 코드가 바뀌었습니다. 응시 예약 화면에 표시된 코드와 언어가 준비한 교재와 같은지 확인하세요.
- **커리어 표기**: 자격증은 취득일과 만료일을 함께 적고, 클라우드 벤더 자격은 "AWS Certified Solutions Architect – Associate (SAA-C03, ~2029.12)"처럼 코드와 유효기간을 병기하면 신뢰도가 높아집니다.

## 공식 참고 링크

- [자격증 카테고리 허브](https://blog.hoduri.com/category/certifications/)
- [자격증 위키 전체 로드맵](https://blog.hoduri.com/cert-wiki-roadmap-2026/)
- [AI 자격증 · 무료 수료증 총정리](https://blog.hoduri.com/ai-certs-free-badges-2026/)
- [AI 보안 · 거버넌스 자격증 가이드](https://blog.hoduri.com/ai-security-governance-certs-2026/)
- [AWS Certified Cloud Practitioner](https://aws.amazon.com/certification/certified-cloud-practitioner/)
- [AWS Certified AI Practitioner](https://aws.amazon.com/certification/certified-ai-practitioner/)
- [AWS Certified Solutions Architect – Associate](https://aws.amazon.com/certification/certified-solutions-architect-associate/)
- [AWS Certified Developer – Associate](https://aws.amazon.com/certification/certified-developer-associate/)
- [AWS Certified CloudOps Engineer – Associate](https://aws.amazon.com/certification/certified-cloudops-engineer-associate/)
- [AWS Certified Solutions Architect – Professional](https://aws.amazon.com/certification/certified-solutions-architect-professional/)
- [AWS Certified Security – Specialty](https://aws.amazon.com/certification/certified-security-specialty/)
- [AWS 시험 응시료 및 정책 (ko)](https://aws.amazon.com/ko/certification/policies/before-testing/)
- [Microsoft Azure Fundamentals (AZ-900)](https://learn.microsoft.com/ko-kr/credentials/certifications/azure-fundamentals/)
- [Microsoft Azure Administrator Associate (AZ-104)](https://learn.microsoft.com/ko-kr/credentials/certifications/azure-administrator/)
- [Microsoft Azure AI Cloud Developer Associate (AI-200)](https://learn.microsoft.com/en-us/credentials/certifications/azure-ai-cloud-developer-associate/)
- [Microsoft Azure Solutions Architect Expert (AZ-305)](https://learn.microsoft.com/en-us/credentials/certifications/exams/az-305/)
- [Microsoft Cloud and AI Security Engineer Associate (SC-500)](https://learn.microsoft.com/en-us/credentials/certifications/cloud-and-ai-security-engineer-associate/)
- [Microsoft 인증 시험 폐지 목록 (ko)](https://learn.microsoft.com/ko-kr/credentials/support/retired-certification-exams)
- [Microsoft 인증 갱신 FAQ (ko)](https://learn.microsoft.com/ko-kr/credentials/certifications/renew-your-microsoft-certification-faq)
- [Google Cloud Cloud Digital Leader](https://cloud.google.com/learn/certification/cloud-digital-leader)
- [Google Cloud Associate Cloud Engineer](https://cloud.google.com/learn/certification/cloud-engineer)
- [Google Cloud Professional Cloud Architect](https://cloud.google.com/learn/certification/cloud-architect)
- [Google Cloud Professional Cloud Security Engineer](https://cloud.google.com/learn/certification/cloud-security-engineer)
- [Google Cloud Certification FAQs](https://support.google.com/cloud-certification/answer/9438208)
- [CNCF KCNA](https://www.cncf.io/training/certification/kcna/)
- [CNCF CKA (Linux Foundation)](https://training.linuxfoundation.org/certification/certified-Kubernetes-administrator-cka/)
- [CNCF CKAD](https://www.cncf.io/training/certification/ckad/)
- [CNCF CKS](https://www.cncf.io/training/certification/cks/)
- [Linux Foundation CKA·CKAD·CKS FAQ](https://docs.linuxfoundation.org/tc-docs/certification/faq-cka-ckad-cks)
- [Linux Foundation 시험 언어 안내](https://docs.linuxfoundation.org/tc-docs/certification/lf-handbook2/language)

## 기준일 및 유의사항

- 이 위키는 **2026년 12월 기준** 각 제공사의 공식 공개 안내를 바탕으로 자체 재구성한 학습 · 비교 자료입니다.
- 응시료, 시험 코드, 응시 언어, 유효기간과 갱신 정책은 수시로 바뀔 수 있으므로 **접수 시점에 반드시 공식 사이트를 확인**하세요. 특히 원화 환산 응시료와 언어별 종료 일정은 공지 없이 바뀔 수 있습니다.
- 공식 표준 원문이나 기출문제를 포함하지 않으며, 특정 교육기관과의 제휴 · 광고 관계는 없습니다.
