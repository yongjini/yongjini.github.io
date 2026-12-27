---
layout: post
title: "[오픈소스 추천] baidu/Unlimited-SVG — 이미지 한 장을 편집 가능한 SVG로 다시 그리는 3B MoE 모델"
description: "이미지를 편집 가능한 SVG로 다시 그리는 바이두의 오픈소스 모델 baidu/Unlimited-SVG를 소개합니다. 1024 비전 토큰·0.5B 활성 파라미터 구조, Unlimited SVG Bench 3위, HF 데모·Transformers·vLLM 사용법과 주의점."
date: 2026-12-27 18:08:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "UnlimitedSVG", "이미지변환", "SVG", "AI모델", "DeepSeekOCR"]
image:
  path: /images/unlimited-svg-og.png
  alt: "baidu/Unlimited-SVG GitHub 저장소 미리보기 이미지 — Unlimited SVG Works: Trace On — Projection of Visual Worlds into SVG-Anything"
permalink: /baidu-unlimited-svg-image-to-svg/
---

로고·도면·포스터 이미지를 받았는데 원본 파일이 없어 **다시 벡터로 그려야** 할 때가 있습니다. 이미지 생성 모델로 비슷하게 “다시 그리게” 하면 픽셀은 나오지만 색·좌표·글자가 미묘하게 틀어지고, 확대하면 다시 흐려집니다. 그렇다고 사람이 일러스트레이터로 도형을 하나씩 따라 그리면 시간이 너무 듭니다. [baidu/Unlimited-SVG](https://github.com/baidu/Unlimited-SVG)는 이 일을 **이미지 한 장 → 구조화된 편집 가능 SVG 코드**로 바꿔 주는 오픈소스 멀티모달 모델입니다.

저장소 설명은 **"Unlimited SVG Works: Trace On — Projection of Visual Worlds into SVG-Anything"**입니다. 복잡한 이미지를 SVG로 완성하면 대개 **10,000 토큰을 넘는** 긴 출력이 필요해 큰 모델은 느리고 비싸집니다. Unlimited SVG는 **입력 쪽에서는 DeepEncoder로 2048×2048 이미지를 1,024개 비전 토큰으로 압축**하고, **출력 쪽에서는 MoE(Mixture-of-Experts) 구조로 토큰당 약 0.5B 파라미터만 활성화**해 10,000 토큰이 넘는 긴 SVG도 빠르게 그립니다. 전체 파라미터는 3B급이지만 실제로 계산에 쓰이는 건 0.5B 수준이라 “작은 모델로 로컬에서 돌리는 이미지→벡터 변환”을 노린 설계입니다.

README의 Release 기준으로 2026-12-01에 모델·데모·ModelScope 배포가 공개됐고, 2026-12-15 arXiv에 제출된 기술보고서(`arXiv:2612.24780`)와 함께 2026-12-16에는 평가 벤치마크 **Unlimited SVG Bench**가 공개됐습니다. 2026-12-27 기준 별(★) **6,208개**를 모았고, 라이선스는 **MIT**입니다.

> **이미지 안내**: 맨 위 이미지는 `baidu/Unlimited-SVG` 저장소의 미리보기 카드(1200×600)로, 저장소 이름과 설명, 그리고 **Contributors 4 · Issues 22 · Stars 6k · Forks 527**이 표시돼 있습니다. 카드 속 숫자는 이미지를 만들 때의 스냅샷이지만, 아래 표에 적은 2026-12-27 18:09 KST GitHub API 조회 값(★ 6,208 · 포크 527 · 기여자 4명 · **열린 이슈 22건**)과 일치합니다. API의 `open_issues_count` 36은 여기에 **열린 Pull Request 14건**이 합산된 값이라 따로 나눠 적었습니다. 공식 README의 사례 GIF(`assets/unlimited-svg-case-studies.gif`, 약 5.6MB)는 글 용량이 커서 싣지 않았고, 대신 [공식 사이트의 사례 갤러리](https://unlimited-svg.github.io/#case-gallery)를 링크합니다.

## 3줄 핵심 요약

- **이미지 → 편집 가능한 SVG를 그리는 3B MoE 모델**: DeepSeek-OCR을 기반으로 DeepEncoder가 2048×2048 이미지를 **1,024 비전 토큰**으로 압축하고, 토큰당 **약 0.5B 활성 파라미터**로 10,000 토큰이 넘는 SVG도 실시간에 가깝게 생성합니다. 프롬프트는 `<image> SVG:` 하나입니다.
- **자체 벤치 Unlimited SVG Bench에서 68.6/100, 8개 모델 중 3위**: GPT-6.2 Astra(77.7)와 Gemini 4 Carbon(76.4) 다음이고, Claude Opus 5.5(46.6)·Qwen4 Max(45.8)보다 높습니다. 세부 5개 시각 차원 중 **레이아웃 87.0%로 강하고 속성(attr.) 60.8%로 약합니다**. 단, 같은 팀이 만든 벤치마크입니다.
- **HF Spaces 데모로 바로 써 보고, 로컬은 x86-64 Linux + BF16 GPU에서 Transformers나 vLLM으로 실행**: 가중치는 Hugging Face `baidu/Unlimited-SVG`(BF16 약 6.67GB)에서 받고 `trust_remote_code=True`가 필요합니다. CAD·도면·차트는 온도를 낮게(0~0.3), 사진·자연 풍경은 높게(0.5~0.8) 권합니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [baidu/Unlimited-SVG](https://github.com/baidu/Unlimited-SVG) (2026-11-25 생성 · 기본 브랜치 `main`) |
| 별 · 포크 · 열린 이슈 | ★ 6,208 · 포크 527 · 열린 이슈 22(열린 PR 14, API `open_issues_count` 36) · 구독자 30 · 기여자 4명 — 2026-12-27 18:09 KST GitHub API 조회 기준 |
| 최신 릴리스 | **없음** — GitHub Releases·태그 0개, 버전 대신 README와 모델 가중치를 갱신하는 방식 |
| 최근 푸시 | 2026-12-16 15:53 KST (`pushed_at` 2026-12-16 06:53 UTC) |
| 언어 · 라이선스 | Python · **MIT** (© 2026 Baidu) |
| 모델 가중치 | [Hugging Face `baidu/Unlimited-SVG`](https://huggingface.co/baidu/Unlimited-SVG) — 전체 3.33B 파라미터(활성 ~0.5B) · BF16 · 샤드 합계 약 6.67GB · 다운로드 70,068회 · 좋아요 3,644 (2026-12-27 HF API 기준) |
| 요구 사양 | README: **x86-64 Linux · 호환 NVIDIA 드라이버 · BF16 지원 GPU · `uv`** · Transformers 예시 Python 3.12, vLLM 예시 Python 3.12 · 정확한 최소 VRAM 수치는 README에 없음 |
| 저장소 구성 | `infer_hf.py` · `infer_vllm.py` · `README.md` · `LICENSE` · `CONTRIBUTING.md` · `Unlimited_SVG.pdf`(기술보고서 PDF) · `assets/`(로고·사례 GIF) |
| 공식 사이트 | [unlimited-svg.github.io](https://unlimited-svg.github.io/) — 프로젝트 소개, 사례 갤러리, [데모](https://unlimited-svg.github.io/demo/) |
| 체험용 데모 | [공식 HF Space `baidu/Unlimited-SVG`](https://huggingface.co/spaces/baidu/Unlimited-SVG)(좋아요 348) · [커뮤니티 ZeroGPU Space `akhaliq/Unlimited-SVG-ZeroGPU`](https://huggingface.co/spaces/akhaliq/Unlimited-SVG-ZeroGPU)(좋아요 76) — 2026-12-27 기준 모두 RUNNING |
| 논문 | [arXiv:2612.24780](https://arxiv.org/abs/2612.24780) *Unlimited SVG Works: Trace On — Projection of Visual Worlds into SVG-Anything* (2026-12-15 제출, cs.CV) |
| 벤치마크 | [ernie-research/Unlimited-SVG-Bench](https://github.com/ernie-research/Unlimited-SVG-Bench) · [데이터셋(HF)](https://huggingface.co/datasets/ernie-research/Unlimited-SVG-Bench) — 500장 · 15개 카테고리 · 세부 검사 22,796개 |
| 다른 배포처 | [ModelScope `baidu/Unlimited-SVG`](https://modelscope.cn/models/baidu/Unlimited-SVG) |
| GitHub 주제 태그 | 없음(API `topics: []`) — README에는 Trendshift 배지가 붙어 있습니다 |

> **숫자 이야기**: API의 `open_issues_count` 36은 **이슈와 PR을 합친 값**입니다. GitHub Search API로 나눠 보면 **열린 이슈 22건**, **열린 PR 14건**입니다(닫힌 이슈 2건, 닫힌 PR 0건). “열린 이슈가 36개”라고 읽지 않도록 구분해서 보세요. 기여자는 4명으로, 공개 한 달이 안 된 저장소치고 이슈·PR 반응은 꽤 활발한 편입니다.

## 프로젝트 소개: “설명”이 아니라 “다시 그리기”로 이미지를 표현한다

공식 사이트는 이 프로젝트를 **"Trace On — Projection of Visual Worlds into SVG-Anything"**이라고 소개합니다. 이미지를 말로 설명하는 캡션·alt 텍스트는 사물 이름은 잘 맞히지만 정확한 모양·배치·글꼴·색·얇은 선은 결국 잃어버립니다. 반면 SVG는 **모든 도형·글자·선에 정확한 좌표와 색이 있고, 레이어로 앞뒤 관계를 표현**할 수 있으며, 렌더링 결과를 원본과 바로 대조할 수 있는 **코드**입니다. 프로젝트 페이지는 SVG를 멀티모달 모델의 **"구조화된 사고 공간(structured mental space)"**이라고 부릅니다.

### 어떻게 10,000 토큰 SVG를 감당하나 — 입력 압축 + 출력 희소화

| 구성 | 하는 일 | README 표현 |
| :--- | :--- | :--- |
| **DeepEncoder** (DeepSeek-OCR 기반) | 입력 이미지 압축 | 2048×2048 이미지를 **1,024개 비전 토큰**으로 압축하면서 작은 글자·얇은 선·정확한 좌표 같은 세부를 보존 |
| **MoE 디코더** | 출력 SVG 생성 | 토큰당 **약 0.5B 파라미터만 활성화**해 10,000 토큰이 넘는 긴 SVG도 실시간에 가까운 속도로 생성 |
| **추론 입력** | 이미지 + 짧은 프롬프트 | `<image> SVG:` — 이미지를 2048×2048 회색 캔버스에 비율 유지하며 패딩(타일링 없음) |

논문 초록은 학습 방식을 **품질 가이드 재귀 개선(quality-guided recursive improvement)** 프레임워크로 설명합니다. **렌더링 기반 검증**으로 결과를 원본과 대조하고, 정·오답 피드백 학습과 강화학습(reinforcement learning)을 결합해 **세밀한 시각 지각(fine-grained visual perception)**과 **명시적 시각 논리(explicit visual logic)** — 겹친 물체 뒤를 추론하고 레이어 순서대로 다시 쌓는 능력 — 두 가지를 길렀다고 합니다.

프로젝트 페이지의 “Looking Ahead”(앞으로)는 세 가지를 내다봅니다. ① SVG 합성은 캡션보다 훨씬 촘촘한 시각 지각을 요구하므로 **일반 VLM의 사전학습 과제**가 될 수 있고, ② 이해와 생성을 별개 목표로 나누던 기존 모델과 달리 렌더링 가능한 코드는 **보고 그리는 일을 하나로 합치며**, ③ 정확한 위치·가림 순서·부분-전체 관계를 아는 모델은 로봇 조작 등 **체화 지능(embodied intelligence)의 지각 백본**이 될 수 있다는 것입니다.

### Unlimited SVG Bench — 8개 모델 비교

벤치마크 저장소에 따르면 **500장(실사진 425장 + 생성 이미지 75장)**, **4개 그룹**, **15개 카테고리**, **세부 검사 43,136개 중 22,796개가 점수에 반영**됩니다. 사람이 아니라 **5개 모델 심사위원단(roundtable)** 이 이미지마다 판정하고, 심사위원으로 참여한 모델이 피평가 대상이면 나머지 4개가 평가합니다. 점수는 **시각 검사 50점 + LPIPS 25점 + PSNR 25점 = 100점**이고, 잘못된 SVG·렌더링 실패·미완성 결과는 0점 처리됩니다.

| 모델 | 역할 | 종합 (95% CI) | Visual P (/100) | LPIPS (/25) | PSNR (/25) | Attr. | Action | Layout | Scene | Rel. |
| :--- | :---: | :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| GPT-6.2 Astra | R | **77.7** [76.6, 78.7] | 85.0 | **19.2** | **16.0** | 79.2 | 89.0 | **93.4** | 79.8 | 85.7 |
| Gemini 4 Carbon | R | 76.4 [75.5, 77.3] | **88.0** | 18.2 | 14.2 | **84.4** | **90.1** | 92.8 | **84.2** | **89.7** |
| **Unlimited SVG** | Ours | 68.6 [67.5, 69.7] | 70.9 | 18.2 | 14.9 | 60.8 | 74.3 | 87.0 | 66.4 | 67.5 |
| Claude Opus 5.5 | R | 46.6 [45.0, 48.2] | 45.0 | 13.2 | 10.9 | 30.8 | 42.4 | 72.7 | 29.5 | 47.6 |
| Qwen4 Max | R | 45.8 [44.2, 47.4] | 44.1 | 13.5 | 10.2 | 32.9 | 42.4 | 72.2 | 26.3 | 43.1 |
| GLM-5.4 | E | 38.9 [37.3, 40.6] | 37.5 | 10.9 | 9.3 | 29.5 | 37.0 | 47.6 | 28.5 | 41.8 |
| Kimi K3.1 Pro | E | 34.5 [33.2, 35.8] | 32.5 | 9.8 | 8.5 | 25.5 | 31.9 | 41.6 | 26.2 | 36.0 |
| DeepSeek V4.1 Flash | R | 26.6 [25.7, 27.6] | 16.9 | 9.6 | 8.6 | 13.2 | 16.4 | 20.3 | 17.2 | 18.9 |

- **점수 읽기**: 종합 = 0.50 × Visual P + LPIPS + PSNR. 마지막 다섯 열은 **속성(Attr.) · 행동(Action) · 레이아웃(Layout) · 장면(Scene) · 관계(Rel.) 통과율(%)**입니다. Unlimited SVG는 **레이아웃 87.0%로 가장 높고 속성 60.8%로 가장 낮습니다**. 큰 덩어리 배치는 잘 잡지만 색·모양 같은 세부 속성 재현이 약하다는 뜻입니다.
- **역할(R/E)**: R은 심사위원단(roundtable)에 참여하는 모델, E는 외부 기준선(external baseline)입니다. 다섯 심사위원 모두가 Unlimited SVG를 평가하고, 자기 출력은 자기가 심사하지 않습니다. 95% 신뢰구간은 500장을 5,000번 복원추출한 부트스트랩으로 계산했습니다.
- **카테고리별 강점**: 15개 카테고리 중 **워드 아트(Word art) 82.67점**으로 8개 모델 중 1위( GPT 77.36 · Gemini 71.56), **문서(Documents) 89.22점**으로 2위(선두 GPT 92.53), 다이어그램 85.44 · 아이콘·로고 84.78 · 제품 80.23으로 강합니다. 약한 쪽은 건축 61.00 · 순수 미술 62.03 · 복잡한 장면 62.40 · 애니메 62.95입니다.

> **해석 주의**: Unlimited SVG Bench는 **모델을 만든 팀(바이두 ERNIE 연구진)이 직접 만든 자체 벤치마크**입니다. 심사위원단에 다른 상용 모델들이 들어가고 자기 심사만 배제했지만, 데이터·채점 기준·평가 프로토콜을 전부 개발팀이 설계했으므로 **독립 기관 검증 점수로 보면 안 됩니다**. “공개된 자료 중 자체 측정으로는 3위” 정도로 읽는 것이 안전합니다.

## 어디에 쓰면 좋을까? (주요 활용처)

- **다이어그램·차트·CAD 도면·기술 도면의 벡터화**: README의 Temperature 안내가 "정확한 세부 일치가 필요한 이미지"로 먼저 꼽는 용도입니다. 정확한 기하와 글자가 중요한 이미지는 낮은 온도(0~0.3)로 돌려 SVG 코드를 받고, 필요하면 도형을 편집합니다. 벤치마크에서도 다이어그램 85.44 · 문서 89.22 · 기술 도면 79.01점으로 강한 편입니다.
- **로고·아이콘·워드 아트의 재제작 초안**: 워드 아트는 15개 카테고리 중 Unlimited SVG가 8개 모델 중 1위를 한 유일한 분야입니다. 아이콘·로고(84.78)도 상위 권이라, 원본 벡터가 없는 로고·글자 아트의 **편집 가능한 초안**을 뽑을 때 쓸 만합니다. (권리 있는 이미지에만 쓰세요 — 아래 주의사항 참고)
- **문서·슬라이드 속 이미지의 편집 가능한 자산화**: 스캔한 도표·인포그래픽·슬라이드 이미지를 코드로 바꿔 두면 색·문구를 고치거나 다른 크기로 다시 찍어 낼 수 있습니다. 문서 카테고리 89.22점은 이 용도에 기대를 걸 만한 숫자입니다.
- **폐쇄망·로컬 환경의 이미지→벡터 파이프라인**: 활성 파라미터가 0.5B 수준인 작은 모델이라 인터넷 없이 사내 GPU에서 돌리기 좋습니다. vLLM으로 OpenAI 호환 API까지 열 수 있어 기존 배치 작업에 끼워 넣기 편합니다.
- **멀티모달 모델 연구·시각 지각 데이터셋**: 논문과 함께 데이터셋·평가 코드가 모두 공개돼 있어, SVG를 “검증 가능한 시각 표현”으로 쓰는 연구나 VLM 사전학습 실험의 베이스라인으로 참고할 수 있습니다.

## 어떻게 쓰는지 (HF Spaces 데모 · Transformers · vLLM)

### 1) 브라우저에서 바로 — HF Spaces 데모

가장 빠른 확인 경로는 Hugging Face Space입니다. 이미지를 올리면 2048×2048 캔버스에 맞춘 뒤 모델이 SVG를 만들어 줍니다.

- [공식 Space `baidu/Unlimited-SVG`](https://huggingface.co/spaces/baidu/Unlimited-SVG) — 바이두가 띄운 공식 데모(2026-12-27 기준 RUNNING)
- [커뮤니티 Space `akhaliq/Unlimited-SVG-ZeroGPU`](https://huggingface.co/spaces/akhaliq/Unlimited-SVG-ZeroGPU) — AK(@\_akhaliq)가 만든 ZeroGPU 스튜디오. SVG가 생성되는 동안 **스트리밍으로 미리 렌더링**되고, 원본 소스 보기·복사·다운로드, greedy/샘플링 선택과 최대 토큰 설정을 지원합니다. 생성은 한 번에 최대 280초까지 잡고, 끝나지 않으면 **부분 SVG를 남긴 채 이어서** 다시 생성합니다(ZeroGPU 공유 자원이라 차례를 기다릴 수 있음).
- [공식 사이트의 데모](https://unlimited-svg.github.io/demo/) · [사례 갤러리](https://unlimited-svg.github.io/#case-gallery)

> 공용 데모에 올린 이미지는 외부 서비스로 전송됩니다. 사내 문서·개인정보·계약서처럼 민감한 이미지는 올리지 말고 로컬 실행을 쓰세요.

### 2) Transformers로 로컬 실행

README의 예시는 **x86-64 Linux, 호환 NVIDIA 드라이버, BF16 지원 GPU, `uv`**를 전제로 합니다. 의존성 버전이 고정돼 있으니 별도 가상환경을 만드세요.

```bash
uv venv .venv-svg-hf --python 3.12
uv pip install --python .venv-svg-hf/bin/python \
  torch==2.6.0 torchvision==0.21.0 transformers==4.46.3 tokenizers==0.20.3 \
  safetensors==0.8.0 pillow==13.0.0 einops==0.8.2 addict==2.4.0 \
  easydict==1.14 accelerate==1.16.0 requests==2.34.2 huggingface_hub==0.36.0
```

핵심 코드는 저장소의 `infer_hf.py`에 전체가 들어 있습니다. 요약하면 다음과 같습니다.

```python
import torch
from PIL import Image, ImageOps
from transformers import AutoModel, AutoTokenizer
from huggingface_hub import snapshot_download

model_path = snapshot_download("baidu/Unlimited-SVG")
tokenizer = AutoTokenizer.from_pretrained(model_path, trust_remote_code=True)

model = AutoModel.from_pretrained(
    model_path, trust_remote_code=True, use_safetensors=True,
    torch_dtype=torch.bfloat16, attn_implementation="eager",
).eval().cuda()

# greedy 고정 설정 (README 원본 코드의 generate 래퍼)
original_generate = model.generate
def generate(*args, **kwargs):
    kwargs.pop("temperature", None)
    kwargs.update(max_new_tokens=30000, no_repeat_ngram_size=0,
                  do_sample=False, repetition_penalty=1)
    return original_generate(*args, **kwargs)
model.generate = generate

# 2048×2048 회색 캔버스에 비율 유지하며 패딩 (타일링 없음)
with Image.open("input.png") as image:
    ImageOps.pad(
        ImageOps.exif_transpose(image), (2048, 2048),
        method=Image.Resampling.BICUBIC, color=(127, 127, 127),
    ).save("prepared.png")

with torch.inference_mode():
    raw = model.infer(
        tokenizer, prompt="<image> SVG:", image_file="prepared.png",
        output_path=".", base_size=2048, image_size=2048,
        crop_mode=False, eval_mode=True,
    )
# <svg ...>...</svg> 구간만 잘라 XML 파서로 검증한 뒤 저장
```

```bash
CUDA_VISIBLE_DEVICES=0 .venv-svg-hf/bin/python infer_hf.py /path/to/image.png
```

- **투명 배경은 흰색으로 합성**: 알파 채널이 있는 이미지를 그냥 넘기면 배경이 검게 나옵니다. README 코드는 `flatten_alpha`로 투명 픽셀을 흰색 위에 합성한 뒤 캔버스에 패딩합니다.
- **긴 출력 한도**: `max_new_tokens=30000`. README 코드는 `<svg ...>...</svg>`를 정규식으로 추출해 `ElementTree`로 파싱하고, 닫는 태그가 없으면 `Incomplete SVG. See output.txt.` 오류를 냅니다.
- **첫 실행**은 Hugging Face에서 가중치(약 6.67GB)를 내려받아 로컬 캐시에 저장하고, 이후에는 캐시를 재사용합니다.

### 3) vLLM으로 OpenAI 호환 API 서버 띄우기

여러 이미지를 배치로 돌리거나 다른 앱에 붙이려면 vLLM 경로가 편합니다. **Transformers 예시와 의존성 버전이 다르니 별도 가이드(venv)를 쓰세요.**

```bash
uv venv .venv-svg-vllm --python 3.12
uv pip install --python .venv-svg-vllm/bin/python \
  vllm==0.33.0 torch==2.14.0 nvidia-cudnn-cu13==9.24.0.43 \
  openai==3.60.0 pillow==13.0.0
```

그다음 설치된 vLLM의 이미지 프로세서 설정을 **2048×2048·타일링 없음**으로 맞추라고 README가 안내합니다. 설치 패키지 안의 `vllm/transformers_utils/processors/deepseek_ocr.py`에서 `BASE_SIZE = 2048`, `IMAGE_SIZE = 2048`, `CROP_MODE = False` 세 줄을 바꿔 쓰는 방식입니다(전체 스크립트는 [README의 vLLM 절](https://github.com/baidu/Unlimited-SVG#vllm) 참고).

```bash
VLLM_CUDNN_LIB="$PWD/.venv-svg-vllm/lib/python3.12/site-packages/nvidia/cudnn/lib"
LD_LIBRARY_PATH="$VLLM_CUDNN_LIB${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}" \
  CUDA_VISIBLE_DEVICES=0 VLLM_USE_V2_MODEL_RUNNER=0 TRITON_ALLOW_NON_CONSTEXPR_GLOBALS=1 \
  .venv-svg-vllm/bin/vllm serve baidu/Unlimited-SVG \
  --served-model-name Unlimited-SVG --trust-remote-code \
  --no-enable-prefix-caching --mm-processor-cache-gb 0 \
  --limit-mm-per-prompt '{"image":1}' --max-model-len 32768 --max-num-seqs 1 \
  --gpu-memory-utilization 0.8 \
  --compilation-config '{"cudagraph_mode":"FULL_DECODE_ONLY","cudagraph_capture_sizes":[1,2,4,8]}' \
  --host 127.0.0.1 --port 10000
```

클라이언트는 OpenAI SDK로 `base_url="http://127.0.0.1:10000/v1"`, `api_key="EMPTY"`, `model="Unlimited-SVG"`을 지정하고, 이미지를 data URL(base64 PNG)로 실어 `messages`에 `{"type":"image_url"}`과 `{"type":"text","text":"<image> SVG:"}`을 함께 보냅니다. README 예시는 `temperature=0, top_p=1, max_tokens=30000, stream=True`와 `extra_body={"top_k": 0, "repetition_penalty": 1}`을 씁니다.

### Temperature·입력 전처리 팁

README는 두 예시 모두 기본값이 **greedy(Transformers `do_sample=False`, vLLM `temperature=0`)** 라고 밝히며, 이미지 종류에 맞춰 샘플링 온도를 조절하라고 권합니다.

| 이미지 유형 | 권장 temperature | 이유 |
| :--- | :---: | :--- |
| CAD · 도면 · 차트 · 정확한 세부 일치가 필요한 이미지 | **0 ~ 0.3** | 기하 구조와 글자를 정밀하게 유지 |
| 자연 풍경 · 사진 | **0.5 ~ 0.8** | 반복 루프를 피하고 획의 변화를 늘림 |

Transformers에서 샘플링하려면 greedy 고정 래퍼 대신 `do_sample=True`와 `temperature`를 넘기고, vLLM에서는 요청의 `temperature`를 바꾸면 됩니다. 입력은 **긴 변을 2048로 맞춰 비율을 유지한 뒤 2048×2048 회색(127,127,127) 캔버스 가운데에 패딩**하고, `crop_mode=False`로 타일링하지 않는 것이 공식 방식입니다.

## 보안 · 운영 시 꼭 챙길 주의사항

- **공개 한 달짜리 신규 프로젝트입니다.** 저장소가 2026-11-25에 만들어지고 2026-12-01에 모델이 나왔으며, 마지막 푸시는 2026-12-16입니다. 기여자 4명, 릴리스·태그 0개, 열린 이슈 22건·열린 PR 14건 상태라 API·코드·기본값이 바뀔 수 있습니다. 운영에 넣기 전에는 **커밋 SHA와 모델 리비전을 고정**하고, CONTRIBUTING·이슈를 확인하세요.
- **`trust_remote_code=True`는 남의 코드를 내 GPU에서 실행한다는 뜻입니다.** README 예시는 Hugging Face 저장소의 커스텀 모델 코드(`modeling_unlimitedsvg.py` 등, `AutoModel.from_pretrained(..., trust_remote_code=True)`)를 내려받아 실행합니다. vLLM도 `--trust-remote-code`를 씁니다. 내려받은 코드를 한 번 검토하고, `snapshot_download(..., revision="<커밋 해시>")`처럼 **리비전을 고정**한 뒤 격리된 환경·제한된 권한의 계정으로 돌리세요. 2026-12-27 조회 기준 HF 모델 리비전은 `63a509cb38ff64917dbc76662bf2fdf4856e47b2`입니다.
- **하드웨어·플랫폼 제약을 먼저 확인하세요.** README의 공식 실행 경로는 **x86-64 Linux + NVIDIA 드라이버 + BF16 지원 GPU + `uv`**입니다. 가중치는 3.33B 파라미터 BF16으로 약 **6.67GB**이고, README는 **정확한 최소 VRAM 수치를 밝히지 않습니다**. 대신 vLLM 예시가 `--gpu-memory-utilization 0.8`, `--max-model-len 32768`, `--max-num-seqs 1`을 쓰고 Transformers 예시가 `attn_implementation="eager"`(FlashAttention 미사용)를 씁니다. VRAM이 빠듯하면 배치 크기를 1로 두고, 실제 메모리 사용량은 자기 GPU에서 먼저 재 보세요. Apple Silicon이나 CPU 추론 경로는 README에 없습니다.
- **vLLM 예시는 설치된 패키지 소스를 직접 고칩니다.** `deepseek_ocr.py`의 `BASE_SIZE`·`IMAGE_SIZE`·`CROP_MODE`를 제자리에서 바꾸는 방식이라, **버전을 고정(`vllm==0.33.0`, `torch==2.14.0`)** 하지 않으면 업그레이드 때 깨지기 쉽습니다. Transformers 예시(`torch==2.6.0`, `transformers==4.46.3`)와 버전이 다르니 **환경을 섞지 말고** 각각 별도 venv로 관리하세요. vLLM 환경이 바뀌면 새 venv를 만들어 다시 패치하는 편이 안전합니다.
- **서버를 인터넷에 그대로 열지 마세요.** README의 vLLM 서버는 `--host 127.0.0.1 --port 10000`, 클라이언트 키는 `api_key="EMPTY"`인 **로컬 전용** 구성입니다. 사내에서 여러 사람이 쓰려면 인증·접근 제어가 있는 리버스 프록시 뒤에 두고, `0.0.0.0` 바인딩은 피하세요. 클라이언트 타임아웃이 6,000초로 길게 잡혀 있으니 작업 큐의 시간 제한도 함께 설계해야 합니다.
- **출력 SVG는 “신뢰할 수 없는 모델 출력”으로 다루세요.** 긴 출력 한도(30,000 토큰)에 걸리면 SVG가 중간에 끊기고 README 코드는 오류를 냅니다. 저장 전에 `<svg>...</svg>` 추출과 XML 파싱을 거치고, 웹 페이지에 **인라인 HTML로 그대로 삽입하지 마세요** — 모델이 만든 SVG에 스크립트·외부 참조가 들어가지 않았는지 확인하거나 `<img>` 태그·별도 파일로 렌더링하는 편이 안전합니다. 글자(특히 한글)와 숫자, 색·모양 같은 **속성 재현은 벤치마크에서도 가장 약한 축(60.8%)**이라, 사람이 원본과 대조하는 검수가 필요합니다.
- **민감한 이미지는 공용 데모에 올리지 마세요.** HF Spaces 데모는 이미지를 외부 서비스로 전송합니다. 사내 문서·개인정보·계약서·미공개 디자인은 로컬 추론으로 돌리세요. 로컬에서도 모델 가중치와 출력 SVG가 캐시·작업 폴더에 남으니 접근 권한과 보관 기간을 정하세요.
- **권리가 있는 이미지만 다시 그리세요.** MIT 라이선스는 **모델 코드·가중치**에 적용되는 것입니다. 입력 이미지의 저작권(로고·캐릭터·사진), 초상권, 상표권은 별개이며, 남의 이미지를 SVG로 바꿨다고 권리가 생기지는 않습니다.
- **벤치마크 숫자를 과신하지 마세요.** Unlimited SVG Bench는 **같은 팀이 만든 자체 벤치마크**이고 평가 데이터·심사위원·가중치를 팀이 정했습니다. 종합 68.6점은 1위 GPT-6.2 Astra(77.7)와 **9.1점**, 2위 Gemini 4 Carbon(76.4)과 **7.8점** 차이고, 5개 시각 차원 모두 3위입니다. “상용 최상위 모델 수준”이 아니라 “작은 오픈 모델 중 강한 편”으로 위치를 잡는 것이 맞습니다.

## 오늘의 실무 포인트 (인사이트)

**첫째, 이 모델의 비용 구조는 “출력 토큰”이 지배합니다.** 입력은 DeepEncoder가 2048×2048 이미지를 1,024 토큰으로 눌러 주지만, 출력은 이미지 하나에 10,000~30,000 토큰이 나오는 긴 생성입니다. 이미지당 비용·시간을 계산할 때는 이미지 해상도보다 **출력 길이와 `max_new_tokens` 한도, GPU 메모리·배치 크기(1)** 를 기준으로 잡아야 합니다. 대량 배치라면 vLLM의 OpenAI 호환 API로 큐를 만들고, 간단한 도면·문서는 출력이 짧게 끝나는지 먼저 측정해 비용을 가늠하세요.

**둘째, “다 되는 변환기”가 아니라 강점이 뚜렷한 변환기로 씁니다.** 자체 벤치 기준으로 다이어그램·문서·기술 도면·워드 아트는 강하지만 속성(색·모양 세부)과 건축·복잡한 장면·애니메는 약합니다. 그래서 실무에서는 ① 정확한 기하가 중요한 도면·차트는 낮은 온도(0~0.3)로 뽑아 편집 가능한 초안으로 쓰고, ② 사진·풍경은 높은 온도(0.5~0.8)로 반복 루프를 피하며, ③ 결과는 **원본과 렌더링을 나란히 놓고 사람이 검수**하는 3단계 흐름이 현실적입니다. 글자·숫자가 핵심인 문서는 특히 검수 비중을 높이세요.

**셋째, 도입 전 체크리스트는 “리비전 고정 · 격리 환경 · 출력 sanitize · 자체 실측” 네 가지입니다.** 모델 리비전(SHA)과 패키지 버전을 고정하고, `trust_remote_code` 코드를 검토한 뒤 별도 venv·제한 계정에서 실행합니다. vLLM 서버는 `127.0.0.1` + 인증 프록시 뒤에 두고, 출력 SVG는 XML 검증·스크립트 제거를 거쳐 저장합니다. 마지막으로 공개 벤치마크 점수는 참고만 하고, **내가 쓰는 이미지 유형 20~30장으로 직접 돌려 통과율을 재는 파일럿**을 먼저 해 보는 것이 도입 여부를 가르는 가장 빠른 길입니다.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요? 라이선스와 상업적 사용은?

**MIT 라이선스의 무료 오픈소스**입니다(© 2026 Baidu). 모델 가중치도 Hugging Face·ModelScope에서 무료로 내려받을 수 있고, MIT는 상업적 사용·수정·재배포를 허용합니다. 다만 도구 자체는 무료여도 돌리려면 **BF16 지원 NVIDIA GPU**가 필요하고, 입력 이미지의 저작권은 별개이므로 권리 있는 이미지만 사용해야 합니다.

### Q. GPU는 얼마나 필요한가요? 노트북에서 돌아가나요?

README는 **최소 VRAM 수치를 밝히지 않습니다.** 공식 예시는 x86-64 Linux + NVIDIA 드라이버 + BF16 GPU를 전제로 하고, 가중치 크기는 3.33B 파라미터 BF16으로 약 6.67GB입니다. vLLM 예시는 `--gpu-memory-utilization 0.8`, `--max-model-len 32768`, `--max-num-seqs 1`을 쓰고, Transformers 예시는 `eager` 어텐션을 씁니다. VRAM이 넉넉한 GPU가 아니면 실제 사용량을 먼저 측정해 보세요. CPU·Apple Silicon 추론 경로는 README에 없습니다. GPU가 없다면 HF Spaces 데모로 먼저 결과를 확인하는 것이 빠릅니다.

### Q. 그냥 “이 이미지를 SVG로 바꿔 줘”라고 대화하듯 써도 되나요?

아니요. Unlimited SVG는 **이미지 입력 → SVG 출력**에 특화된 모델입니다. 프롬프트는 `<image> SVG:` 형태로 이미지를 먼저 넣고 SVG를 이어 쓰게 하는 방식이고, 일반 챗봇처럼 대화하거나 편집 지시를 따르는 용도는 아닙니다. 생성된 SVG를 고치는 일은 받은 SVG 코드를 편집하거나 다시 온도를 바꿔 재생성하는 식으로 해야 합니다.

### Q. 한글 이미지·문서도 잘 변환하나요?

공식 README와 벤치마크는 **영문 중심의 문서·워드 아트 카테고리**를 다루며, 한글 텍스트 재현 성능은 공식 자료에서 별도로 검증되지 않았습니다. 게다가 벤치마크에서 Unlimited SVG가 가장 약한 축이 **속성(색·모양 등) 60.8%** 였습니다. 한글 문서·포스터를 변환하려면 **한글 문장이 든 샘플로 직접 테스트**해 글자·숫자 정확도를 확인한 뒤 쓰는 것이 안전합니다.

### Q. 벤치마크 3위면 GPT-6.2 Astra급인가요?

아니요. 종합 점수는 Unlimited SVG **68.6점**, GPT-6.2 Astra **77.7점**, Gemini 4 Carbon **76.4점**으로 1위와 9.1점 차이입니다. 다만 4위 Claude Opus 5.5(46.6) 이하를 크게 앞선 3위이고, **문서·다이어그램·워드 아트** 같은 세부 분야에서는 상위권과 겨룹니다. 무엇보다 이 벤치마크는 **개발팀이 자체 제작**한 평가라, “공개된 자체 측정 기준 3위”로 해석하세요.

### Q. HF 데모와 로컬 실행, 무엇부터 시작하는 게 좋을까요?

처음에는 **[HF Spaces 데모](https://huggingface.co/spaces/akhaliq/Unlimited-SVG-ZeroGPU)** 로 이미지 몇 장을 변환해 품질을 확인하고, 사내 데이터·대량 작업은 로컬 **Transformers** 예시로 한 장씩 검증한 뒤 **vLLM**으로 옮겨 배치화하는 순서가 좋습니다. 로컬에서는 `trust_remote_code`와 패키지 버전 고정, 출력 SVG 검증을 잊지 마세요.

## 원문 및 관련 링크

- GitHub 저장소: [https://github.com/baidu/Unlimited-SVG](https://github.com/baidu/Unlimited-SVG)
- README: [https://github.com/baidu/Unlimited-SVG/blob/main/README.md](https://github.com/baidu/Unlimited-SVG/blob/main/README.md)
- 공식 프로젝트 페이지: [https://unlimited-svg.github.io/](https://unlimited-svg.github.io/) · 사례 갤러리: [https://unlimited-svg.github.io/#case-gallery](https://unlimited-svg.github.io/#case-gallery) · 데모: [https://unlimited-svg.github.io/demo/](https://unlimited-svg.github.io/demo/)
- 논문(arXiv): [https://arxiv.org/abs/2612.24780](https://arxiv.org/abs/2612.24780) — *Unlimited SVG Works: Trace On — Projection of Visual Worlds into SVG-Anything*
- Hugging Face 모델: [https://huggingface.co/baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG)
- Hugging Face Spaces 데모: [공식 `baidu/Unlimited-SVG`](https://huggingface.co/spaces/baidu/Unlimited-SVG) · [커뮤니티 `akhaliq/Unlimited-SVG-ZeroGPU`](https://huggingface.co/spaces/akhaliq/Unlimited-SVG-ZeroGPU)
- ModelScope 모델: [https://modelscope.cn/models/baidu/Unlimited-SVG](https://modelscope.cn/models/baidu/Unlimited-SVG)
- Unlimited SVG Bench 저장소: [https://github.com/ernie-research/Unlimited-SVG-Bench](https://github.com/ernie-research/Unlimited-SVG-Bench)
- Unlimited SVG Bench 데이터셋: [https://huggingface.co/datasets/ernie-research/Unlimited-SVG-Bench](https://huggingface.co/datasets/ernie-research/Unlimited-SVG-Bench)
- 기반 모델 DeepSeek-OCR: [https://github.com/deepseek-ai/DeepSeek-OCR](https://github.com/deepseek-ai/DeepSeek-OCR) · 논문 [arXiv:2510.18234](https://arxiv.org/abs/2510.18234)
- 라이선스(MIT): [https://github.com/baidu/Unlimited-SVG/blob/main/LICENSE](https://github.com/baidu/Unlimited-SVG/blob/main/LICENSE)

> 기준: 저장소 메타데이터(별 6,208 · 포크 527 · 열린 이슈 22 · 열린 PR 14 · API `open_issues_count` 36 · 구독자 30 · 기여자 4명 · 생성일 2026-11-25 12:33 KST · `pushed_at` 2026-12-16 15:53 KST · Python · MIT · Releases 0)는 2026-12-27 18:09 KST GitHub API 조회 값이고, 모델 가중치 정보(3.33B 파라미터 · BF16 · 약 6.67GB · 다운로드 70,068 · 좋아요 3,644)는 같은 날 Hugging Face API 조회 값입니다. 구조·벤치마크 수치·추론 코드·Temperature 팁·요구 사양은 같은 날 저장소 README 전문, Unlimited SVG Bench README, arXiv 초록·프로젝트 페이지, Hugging Face 모델 카드와 Space 설정을 확인해 정리했습니다. 링크는 모두 HTTP 200 응답을 확인했으며, 프로젝트가 신규 공개라 수치와 사용법은 이후 바뀔 수 있습니다.
