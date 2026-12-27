---
layout: post
title: "[오픈소스 추천] KnifeLemon/Filee — 끌어서 놓으면 300+ 포맷으로 변환되는 무료 오픈소스 파일 변환기 (HWP·HWPX 지원)"
description: "드래그 앤 드롭 도넛으로 300개 넘는 포맷을 오프라인 변환하는 무료 오픈소스 Filee(KnifeLemon/Filee)를 소개합니다. HWP/HWPX·PDF·DOCX 변환, 선택 엔진, CLI·감시 폴더, macOS 미공증·Windows CET·GPO 주의점까지 정리."
date: 2026-12-27 18:59:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "Filee", "파일변환기", "HWPX", "오프라인툴", "생산성"]
image:
  path: /images/filee-banner-en.jpg
  alt: "Filee 대표 배너 — 'Drag. Drop. Converted.' 문구와 JPG · PDF · DOCX · HWPX 배지, 커서 옆에 열린 도넛 메뉴(PNG·WEBP·PDF·JPG·ICO·BMP·TIFF·AVIF)"
permalink: /knifelemon-filee-offline-file-converter/
---

웹에서 쓸 수 있는 파일 변환 사이트는 대부분 파일을 외부 서버에 올립니다. 계약서·급여명세서·고객 자료처럼 **PC 밖으로 나가면 안 되는 문서**는 그런 사이트에 올릴 수 없고, 한컴오피스가 없는 PC에서는 HWP 파일을 여는 것부터 막힙니다. [KnifeLemon/Filee](https://github.com/KnifeLemon/Filee)는 이 두 가지를 한 번에 해결하는 **무료 오픈소스 파일 변환기**입니다. 키를 누른 채 파일을 끌어 커서 옆에 뜬 도넛 위에 놓으면, 파일이 PC 밖으로 나가지 않은 채 원본 옆에 변환 결과가 생깁니다.

저장소 설명은 **"Free, open-source file converter. Convert 300+ formats offline by drag & drop — images, PDF, Word, Excel, PowerPoint, HWP/HWPX, video, audio, e-books and archives. No upload, no Office needed.."** 입니다. C#(.NET 10 SDK·Avalonia UI)로 만든 Windows·Linux·macOS 데스크톱 앱으로, 2026-09-30에 공개돼 석 달이 안 되는 사이 GitHub 별 **39,853개**를 모았습니다. 한국어 UI를 기본으로 지원하고, 한컴오피스가 있어도 그것을 쓰지 않고 **HWP·HWPX를 기본 내장 엔진**으로 변환합니다. 라이선스는 **MIT**, 개발·배포는 Myeonggu Kim([KnifeLemon](https://github.com/KnifeLemon))입니다.

> **이미지 안내**: 맨 위 이미지는 Filee 저장소와 공식 사이트가 쓰는 대표 배너(`docs/media/banner-en.jpg`, 1280×640)입니다. 왼쪽에는 "Drag. Drop. Converted." 문구와 `JPG · PDF · DOCX · HWPX` 배지, 오른쪽에는 커서 옆에 열린 도넛 메뉴(PNG·WEBP·PDF·JPG 70%·ICO·BMP·TIFF·AVIF 칸, 가운데 "1 JPG / Esc to close")가 보입니다. GitHub OpenGraph 카드에는 Contributors 115 · Issues 158 · Discussions 44 · Stars 40k · Forks 2k가 찍혀 있는데, 이는 이미지 생성 시점의 스냅샷입니다. 2026-12-27 19:00 KST API 조회 값은 기여자 106명(contributors 목록 기준) · 열린 이슈 158 · Discussions 44 · 별 39,853(40k 반올림) · 포크 2,251(2k 반올림)로, 별·포크·이슈·토론은 현재 값과 맞고 기여자 수만 다릅니다.

## 3줄 핵심 요약

- **커서 옆 도넛 하나로 변환 끝**: Ctrl(Windows/Linux) 또는 Option(macOS)을 누른 채 파일을 끌면 지금 커서 자리에 그 파일에 맞는 형식만 도넛으로 열리고, 원하는 형식 칸에 놓으면 원본 옆에 저장됩니다. 앱 창을 열 필요가 없고, Tab·마우스 휠로 도넛을 뒤집으면 자르기·회전·PDF 병합 같은 도구도 나옵니다.
- **한컴오피스·MS 오피스·LibreOffice 없이 270가지 형식, 선택 엔진을 더하면 300+**: HWP↔HWPX·DOCX·PDF·Markdown·HTML, DOCX/XLSX/PPTX→PDF, PDF→DOCX·XLSX·HWPX·PPTX가 기본 내장으로 동작합니다. 동영상·오래된 형식은 FFmpeg·LibreOffice·calibre 같은 선택 엔진을 필요할 때만 내려받습니다.
- **아무것도 업로드하지 않고, 무료(MIT)**: 변환과 Clean의 글자 읽기(OCR)가 모두 내 PC에서 실행되고 텔레메트리가 없습니다. Windows 10/11(x64·ARM64) · Linux x64/ARM64(Ubuntu 22.04+) · macOS 13+ 미리보기(공증 전)를 지원하고, 한국어를 포함한 24개 언어가 들어 있습니다. 회사에서는 GPO(레지스트리)로 AI 기능 3종(Whisper·Upscayl·번역)을 끌 수 있습니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [KnifeLemon/Filee](https://github.com/KnifeLemon/Filee) (2026-09-30 05:05 KST 생성 · 기본 브랜치 `main` · 커밋 4,061개) |
| 별 · 포크 · 이슈 | ★ 39,853 · 포크 2,251 · 열린 이슈 158(열린 PR 28, API `open_issues_count` 186) · Discussions 44 · 구독자 82 · 기여자 106명 — 2026-12-27 19:00 KST GitHub API 조회 기준 |
| 최신 릴리스 | **v2.8.0** — 2026-12-24 03:20 KST 게시(`published_at` 2026-12-23 18:20 UTC) · 릴리스 누적 37개 |
| 최근 푸시 | 2026-12-25 22:59 KST (`pushed_at` 2026-12-25 13:59 UTC) |
| 언어 · 라이선스 | C# (.NET 10 SDK · Avalonia UI) · **MIT** (© 2026 Myeonggu Kim (KnifeLemon) 및 Filee 기여자) |
| 지원 OS | Windows 10/11 (x64·ARM64 — Setup·Portable·WinGet·Microsoft Store) · Linux x64/ARM64 (Ubuntu 22.04+) · macOS 13+ (**미리보기**, 공증 전) |
| 다운로드 | v2.8.0 설치 파일 10종 합계 **79,421회**(가장 많은 `Filee-2.8.0-win-Setup.exe` 62,531회 · `osx-arm64.dmg` 4,611회 · `linux-x64.tar.gz` 2,639회) · 전체 37개 릴리스 설치 패키지 누적 1,353,982회 · 공식 사이트 표기 "127.3만+" |
| 저장소 구성 | `src/` · `tests/` · `docs/`(ENGINES·FOR-IT-ADMINS·PORTABLE·ARCHITECTURE·GNOME-WAYLAND 등) · `installer/` · `build/` · `skills/filee/SKILL.md`(AI 코딩 에이전트용 스킬) · `CHANGELOG.md` · `SECURITY.md` · `THIRD-PARTY-NOTICES.md` |
| 공식 사이트 | [filee.sh](https://filee.sh/) · [한국어 페이지](https://filee.sh/ko/) · [명령줄 문서](https://filee.sh/ko/cli/) · [프리셋 갤러리](https://filee.sh/presets) |
| GitHub 주제 태그 | 20개 — `file-converter`, `hwp`, `hwpx`, `pdf-converter`, `image-converter`, `document-converter`, `video-converter`, `audio-converter`, `heic-converter`, `batch-conversion`, `drag-and-drop`, `avalonia`, `dotnet`, `csharp`, `windows`, `linux`, `macos` 등 |

> **숫자 이야기**: GitHub API의 `open_issues_count` 186은 이슈와 PR을 합친 값입니다. Search API로 나눠 보면 **열린 이슈 158건 · 열린 PR 28건**이고, 닫힌 이슈 1,220건 · 닫힌 PR 1,136건이 쌓였습니다. 기여자는 REST contributors 목록 기준 **106명**(OG 카드의 115는 이미지 생성 시점 스냅샷)입니다. 저장소가 열린 지 석 달이 안 됐고(2026-09-30 생성), 최근 두 달 남짓 사이에 v2.4.0(11-09) → v2.8.0(12-23)까지 **6개 릴리스**가 나왔을 만큼 개발 속도가 빠릅니다. 별·포크는 사이트·카드에서 "3.8만+", "40k·2k"로 반올림해 표기합니다.

## 프로젝트 소개: "끌어서 놓으면, 변환 끝"

공식 슬로건은 **"Drag. Drop. Converted."**, 한국어로는 **"끌어서 놓으면, 변환 끝."**입니다. Filee는 변환할 파일을 열어 두고 메뉴를 고르는 방식이 아니라, **파일을 이미 쓰고 있는 자리에서 그대로** 변환하는 방식을 택했습니다.

### 도넛 하나가 곧 메뉴다

1. 탐색기·바탕화면·다른 앱에서 파일을 고르고 **Ctrl(Windows/Linux) 또는 Option(macOS)을 누른 채 끕니다**. 수정키·마우스 버튼·길게 누르기·단축키 중 원하는 방식을 설정할 수 있습니다.
2. 커서 위치에 **도넛**이 열립니다. 방금 끄는 파일에 맞는 형식만 보입니다 — 예를 들어 JPG를 끌면 PNG·WEBP·PDF·JPG 품질·ICO·BMP·TIFF·AVIF처럼 그 파일이 갈 수 있는 형식만 나옵니다.
3. 원하는 칸 위에서 손을 떼면 진행률 링이 차오르고 **원본 바로 옆에** 결과 파일이 생깁니다. 도넛이 열려 있을 때 **Tab이나 마우스 휠**로 뒤집으면 덜 쓰는 형식과 도구가 나옵니다.

그 밖에 탐색기 우클릭 메뉴(`Filee 변환`), 보내기 메뉴, 단축키, 메인 창의 드롭 영역, 명령줄 `filee`가 모두 같은 엔진과 프리셋을 씁니다. 도넛이 열려 있을 때 묶음 칸 위에 머무르면 바깥에 고리가 하나 더 펼쳐지는 식으로 프리셋 여러 개를 한 칸에 묶어 둘 수도 있습니다.

### 한글 문서(HWP·HWPX)를 한컴오피스 없이 바꾼다

Filee가 한국 사용자에게 특히 눈에 띄는 이유는 **한글 파일 지원을 기본 내장**했다는 점입니다. 변환 엔진 문서(`docs/ENGINES.md`)를 보면 설치본에 번들로 들어가는 `rhwp`가 **HWP/HWPX → PDF, HWP → HWPX, HWPX → HWP**를 맡고, 내장 HWPX 작성기·DOCX 작성기가 여기에 **DOCX·TXT·Markdown·HTML·PNG** 변환을 더합니다. README가 밝히는 한글 관련 변환 경로는 이렇습니다.

| 원본 | 변환 대상 |
| :--- | :--- |
| HWP, HWPX | PDF, PNG, DOCX, HWPX ↔ HWP, TXT, Markdown, HTML |

여기에 더해 **DOCX·XLSX·PPTX → PDF**도 MS 오피스나 LibreOffice 없이 됩니다. 내장 리더가 파일을 읽어 HWPX로 쓰고, 그걸 다시 `rhwp`가 렌더링하는 식입니다. PDF 표 → XLSX, DOCX/HTML 표 → XLSX, PDF → 편집 가능한 PPTX(글자는 텍스트 상자, 그림은 따로)도 내장 기능입니다. 이 덕분에 한컴오피스도 MS 오피스도 설치하지 않은 결재·배포 서버나 업무 PC에서 결재 문서를 PDF로 바꾸는 일이 가능해졌습니다.

> 다만 `rhwp`는 아랍어·히브리어·인도계 문자처럼 글자 모양을 조합해야 하는 복잡 문자(Complex Scripts)를 제대로 그리지 못합니다. `docs/ENGINES.md`에 따르면 그런 문자가 든 문서는 LibreOffice가 있으면 LibreOffice로 처리하고, 없으면 "This script needs LibreOffice to convert correctly" 오류로 끝납니다. 한글·중국어·일본어·영어·프랑스어·독일어·스페인어 문서는 내장 경로를 유지한다고 명시돼 있습니다.

### 개인정보 가리기(Clean) · PDF 서명 · PDF 정리

- **Clean**: 사진 속 **이메일 주소·전화번호·카드 번호**를 가리고 사진의 메타데이터까지 지웁니다. 글자 인식(OCR)은 PC 안에서 합니다(Windows는 내장 OCR, 그 밖에는 Tesseract 또는 macOS Apple Vision). 고객센터 캡처·영수증을 공유하기 전에 쓰기 좋습니다. 다만 OCR이 놓친 글자는 가려지지 않을 수 있으니 **공유 전 눈으로 한 번 더 확인**하세요.
- **Sign PDF**: 그린 서명·입력한 이름·사진 속 서명을 PDF의 **사본**에 얹습니다. 원본 PDF는 그대로 남습니다. v2.8.0에서 서명 창 확대와 사진 속 서명의 색 보존이 더해졌습니다. **이것은 그림 서명이지 인증서가 붙는 전자서명이 아닙니다** — 법적 효력이 필요한 전자서명에는 별도 인증 도구를 쓰세요.
- **Clean up PDF / Rasterize PDF**: v2.8.0에서 생긴 PDF 프리셋입니다. `Clean up PDF`는 작성자·메모·첨부 파일·스크립트를 지우고, `PDF 이미지화(Rasterize PDF)`는 쪽을 그림으로 바꿔 글자를 복사·선택할 수 없게 합니다. 대신 파일 크기는 보통 커지고 OCR로는 여전히 읽힐 수 있습니다.
- **카메라 RAW 현상 · 원형 자르기 · 사진 날짜 바로잡기(Shift dates)**: RAW 파일을 전후 비교하며 화이트 밸런스·노출·그림자를 조정하고, 자르기에서 원형 프레임을 고르고, 시계가 틀린 카메라로 찍은 사진들의 날짜를 한 번에 옮깁니다. 사진 날짜 이동과 메타데이터 편집은 선택 엔진 ExifTool이 필요합니다.

### 브라우저에서 바로 끌어 놓기

Chrome·Edge·Firefox·Safari에서 **그림, 파일 링크, 다운로드 항목**을 Filee 도넛 위로 그대로 끌어 놓을 수 있습니다. Filee가 다운로드 폴더에 저장하면서(변환된 파일만 남기는 것도 가능) 변환합니다. 링크는 **브라우저의 로그인 정보 없이** 내려받으므로, 로그인이 필요한 사내 링크는 브라우저에서 받은 파일을 끌어 놓는 편이 확실합니다.

### 프리셋 갤러리와 자잘한 편의 기능

- **파일 종류마다 툴바**를 드래그로 배치하고 품질·크기·DPI·PDF 페이지·압축·동영상/오디오·저장 위치·파일 이름을 프리셋으로 저장합니다.
- **프리셋 갤러리**: `설정 → 프리셋 → 프리셋 갤러리`에서 다른 사람이 [filee.sh/presets](https://filee.sh/presets)에 공유한 프리셋을 설치하고, `갤러리용으로 내보내기…`로 내 프리셋을 검사해 공유합니다.
- **여러 파일 병렬 변환**, 여러 단계가 필요한 경로(HWP → HWPX → DOCX) 자동 탐색, **감시 폴더(자동 변환 폴더)**, 최근 변환 기록·썸네일, 홈 화면 드롭 영역·파일 목록.
- **변환 전에 자르기**(비율·원형), 회전·뒤집기·흑백·배경 제거·PDF 병합·ZIP 하나로 묶기, 사진 주석 달기, 동영상 자동 크롭.
- **자수 파일 변환(2.8.0)**: Tajima DST·Janome JEF·Brother PES를 서로 바꾸고, 실의 광택과 금색 스팽글까지 그려 미리보기를 만듭니다.
- **Filee Connect**: 저장소 문서(`docs/FILEE-CONNECT.md`)에 따르면 PC와 휴대폰(iPhone·iPad·Android)을 같은 Wi-Fi에서 QR 코드·6자리 PIN으로 페어링해 메모·텍스트·파일을 주고받는 로컬 네트워크 기능도 있습니다(외부 서버·계정·인터넷 불필요).
- 밝은/어두운 테마, 강조색, 도넛 불투명도, **한국어를 포함한 24개 언어**.

## 지원 포맷 핵심 정리

README·공식 사이트의 형식표를 실무에서 자주 쓰는 분류로 묶은 것입니다. 표시가 없는 형식은 **기본 내장**으로 오피스·한컴오피스·LibreOffice 없이 동작합니다. 위첨자 번호가 붙은 형식은 **선택 엔진**이 필요합니다: ① Ghostscript ② LibreOffice ③ Pandoc ④ calibre ⑤ FFmpeg.

| 분류 | 대표적인 입력 → 출력 | 비고 |
| :--- | :--- | :--- |
| **이미지** | JPG·PNG·WEBP·AVIF·TIFF·BMP·GIF·APNG·ICO·ICNS·HEIC·PSD/PSB·TGA·QOI·DDS, 카메라 RAW(CR2·CR3·NEF·ARW·DNG), DICOM·OpenEXR·HDR·FITS → 같은 형식끼리, PDF, SVG(벡터화), 크기 조정, 흑백 | HEIC로 저장⁵(FFmpeg) · Live Photo(LIVP)는 읽기, 라이브/모션 포토 ↔ 동영상⁵은 실험 기능 |
| **벡터** | SVG·SVGZ·EMF·WMF·AI → PDF(벡터)·이미지, SVG↔SVGZ, SVG→DXF/DWG | EPS/PS¹(Ghostscript) · CDR·VSD·ODG²(LibreOffice) |
| **PDF** | → DOCX·XLSX(표)·HWPX·TXT·PNG·JPG·TIFF·CBZ·PPTX(편집 가능 슬라이드 또는 페이지 그림) | 합치기·나누기·페이지 범위·평탄화·서명·압축·Clean up PDF·Rasterize PDF · SVG²·PDF/A-2b¹·흑백¹ |
| **문서** | DOCX·DOCM·DOTX·EML·MSG·PST·XPS → PDF·DOCX·HWPX·EPUB·TXT·HTML, MSG→EML, PST→ZIP(EML 묶음) | DOC(구형)·RTF·ODT·Pages 등²(LibreOffice) |
| **한글** | HWP·HWPX → PDF·PNG·DOCX·HWPX↔HWP·TXT·Markdown·HTML | 기본 내장(`rhwp`·HWPX/DOCX 작성기) |
| **스프레드시트·프레젠테이션** | XLSX·XLS·XLSB·ODS·CSV·TSV → PDF·XLSX·ODS·CSV·JSON·HWPX·HTML, PPTX·PPT·ODP → PDF·PNG·JPG·DOCX·HWPX | Numbers·ET·OTP 등²(LibreOffice) |
| **텍스트** | TXT·LOG·Markdown·HTML·reStructuredText·LaTeX·Org·AsciiDoc·Typst·Jupyter 등 → UTF-8 TXT·PDF·DOCX·HWPX·EPUB, 서로 변환 | 마크업 형식은 Pandoc 영역³ · 스크립트 소스(PY·BAT·PS1 등)는 **실행하지 않고 텍스트로만** 읽음 |
| **전자책** | EPUB·KEPUB·MOBI·AZW3·FB2·CBZ·CBR → PDF·EPUB·DOCX·TXT·HTML·HWPX | LIT·LRF·CHM·PDB 등⁴(calibre) |
| **동영상·오디오**⁵ | MP4·MOV·MKV·WEBM·AVI·WMV·TS·M2TS·VOB, DVD ISO/IFO → MP4(H.264·HEVC·AV1)·WEBM·MOV·MKV·GIF·MP3·M4A·720p 등 · MP3·FLAC·WAV·OGG·OPUS·DSD·AC3 등 → MP3·FLAC·WAV·OGG·M4A 등 | 모두 FFmpeg · DVD 타이틀·자막 트랙 선택, 오디오 추출 포함 |
| **자막** | SRT·ASS/SSA·WebVTT·SAMI·LRC·TTML·MicroDVD·SCC → 서로, UTF-8로 저장(**CP949 한글 자막**도 안 깨짐) | Blu-ray SUP·DVD 자막을 글자로(SRT 등)⁵ — OCR은 Tesseract 또는 macOS Apple Vision |
| **압축** | ZIP·7Z·RAR·TAR·GZ·BZ2·XZ·ISO·CAB·DMG·ALZ·EGG 등 풀기, ZIP·7Z·TAR로 묶기, 여러 파일 → ZIP 하나 | 7-Zip 번들 + 내장 리더 · 비밀번호 ZIP·7Z·RAR 해제는 비밀번호를 물어보고 변환이 끝나면 잊음 |
| **CAD·3D** | DWG↔DXF, DWG/DXF→PDF·SVG·PNG, GLB·glTF·STL·OBJ·3MF·PLY ↔ 서로·PNG 미리보기, FBX 읽기 | STEP(.step/.stp)→GLB는 선택 엔진 Mayo |
| **데이터·글꼴·지리** | JSON·JSON Lines·YAML·TOML·XML·CSV ↔ 서로, vCard·iCalendar ↔ CSV, TTF·OTF·WOFF·WOFF2·EOT ↔, Shapefile·GeoJSON·KML·KMZ·GPX ↔ CSV/XLSX/JSON | 사이트 기준 18개 분야 · 전체 목록은 [filee.sh/ko/formats](https://filee.sh/ko/formats/) |

### 선택 엔진 — 필요할 때만 내려받는 5가지 (+ 추가)

설치 파일에는 작은 엔진만 들어 있고, 큰 엔진은 **처음 실행할 때 무엇을 받을지 고르거나** 나중에 `설정 → 엔진`에서 설치·삭제합니다. 다운로드 주소·SHA-256·크기는 저장소 `engines.json`에 고정돼 있고, 받은 파일의 SHA-256이 맞지 않으면 설치하지 않습니다.

| 선택 엔진 | 받는 용도 | 크기(다운로드 / 디스크) |
| :--- | :--- | :--- |
| **① Ghostscript** | EPS/PS → PDF, PDF → EPS/PS, PDF/A-2b·흑백 PDF, 작은 PDF 압축 | 약 20MB / 31MB |
| **② LibreOffice** (+ H2Orestart·Java) | DOC·XLS·PPT·RTF·OpenDocument 등 오래된·드문 형식, 복잡 문자 문서 | 약 420MB / 1.3GB |
| **③ Pandoc** | reStructuredText·LaTeX·Org·AsciiDoc·Typst·Jupyter 등 마크업 ↔ Markdown/HTML/DOCX | 약 42MB / 240MB |
| **④ calibre** | LIT·LRF·CHM·PDB 등 드문 전자책 형식, EPUB → MOBI·AZW3 | 약 297MB(Windows) / 660MB |
| **⑤ FFmpeg** | 모든 동영상·오디오·GIF, HEIC 저장, 라이브/모션 포토 | 약 100MB / 272MB |

추가로 **Tesseract**(OCR, 약 50MB/160MB + 언어별 0.4~10MB), **ExifTool**(메타데이터·'날짜 이동', 약 11MB), **Whisper**(음성 → 자막, Windows 약 157MB), **Upscayl**(이미지 업스케일), **Mayo**(STEP→GLB, 약 46MB), **WeasyPrint**(Windows 전용 HTML→PDF, 약 32MB) 등이 있습니다. IT 관리자 문서 기준 **모든 엔진을 합치면 다운로드만 1GB가 넘습니다**. 오프라인 PC용 엔진 설치는 아래 "어떻게 쓰는지"에 정리했습니다.

## 어디에 쓰면 좋을까? (주요 활용처)

- **한컴오피스 없는 PC에서 HWP·HWPX를 PDF·DOCX로**: 결재·배포용 한글 문서를 HWP→PDF, HWP↔HWPX, HWPX→DOCX로 바꿀 때. 서버·가상 데스크톱·리눅스 PC처럼 한컴오피스 라이선스가 없는 곳에서 유용합니다.
- **민감 문서를 외부 업로드 없이 변환**: 온라인 변환 사이트에 올릴 수 없는 계약서·급여명세서·고객·심사 자료를 PC 안에서만 바꿉니다. "아무것도 업로드하지 않는다"가 이 프로젝트의 핵심 설계입니다.
- **반복 변환 자동화**: 다운로드·스캔 폴더로 들어오는 파일을 **자동 변환 폴더(감시 폴더)**에 맡기면 알아서 변환되고, `filee convert --json`으로 스크립트·배치 작업에 끼워 넣을 수 있습니다.
- **스크린샷·영수증 공유 전 개인정보 가리기**: Clean으로 이메일·전화번호·카드 번호를 가리고 메타데이터를 지운 뒤 사내 공유·제출합니다.
- **PDF 손질**: 병합·분할·페이지 범위·압축·서명(그림)·작성자/메모/첨부/스크립트 제거·페이지 이미지화처럼 작은 PDF 작업을 별도 도구 없이 한 번에 처리합니다.
- **웹에서 받은 이미지 바로 변환**: 브라우저의 그림·링크·다운로드 항목을 끌어 도넛에 놓으면 저장과 동시에 WEBP·PNG·PDF 등으로 변환합니다.
- **가정·소규모 사무실**: 사진(HEIC→JPG, RAW 현상, 크기 조정), 영수증 PDF 합치기, 동영상 압축·MP3 추출, ZIP 해제까지 한 앱으로 처리합니다.

## 어떻게 쓰는지 (OS별 설치 · CLI · 감시 폴더)

### Windows 10/11 (x64·ARM64)

- **Setup**: [릴리스 페이지](https://github.com/KnifeLemon/Filee/releases/latest)에서 `Filee-<버전>-win-Setup.exe`를 실행합니다(2.8.0 기준 약 143MB). 설치 화면에서 **탐색기 메뉴, 로그인 시 자동 실행, `filee` 명령, 추가 엔진**을 고를 수 있습니다.
- **포터블**: `win-Portable.zip`을 풀고 `Filee.exe`를 실행합니다. ARM PC(설정 → 시스템 → 정보에 "ARM 기반 프로세서")는 `win-arm64-Setup.exe`·`win-arm64-Portable.zip`을 받습니다.
- **WinGet**: `winget install KnifeLemon.Filee`
- **Microsoft Store**: [Filee — Microsoft Store](https://apps.microsoft.com/detail/XPDCN05L89WS0C)
- **무인 설치**: Inno Setup 스위치를 그대로 씁니다 — `Filee-2.8.0-win-Setup.exe /VERYSILENT /SUPPRESSMSGBOXES`
- **진짜 포터블 모드**: 실행 파일 옆에 빈 `filee.portable` 파일을 두면 설정·엔진·로그가 옆의 `data` 폴더에 모입니다. 로그인 시작·파일 관리자 연동은 꺼집니다(`docs/PORTABLE.md`).

### macOS 13+ (미리보기)

- `osx-arm64.dmg` 또는 `osx-x64.dmg`를 열어 Filee를 응용 프로그램 폴더로 끌어 놓거나, `osx-arm64.tar.gz` 패키지를 풀고 `./install.sh`를 실행합니다(`filee` 명령은 `install.sh`로만 추가).
- 아직 **공증되지 않았고(ad-hoc 서명)** 처음 실행 시 차단됩니다. **시스템 설정 → 개인정보 보호 및 보안 → "그래도 열기(Open Anyway)"** 로 허용하세요.

### Linux x64·ARM64 (Ubuntu 22.04 이상)

- 패키지를 풀고 `./install.sh`를 실행합니다(**root 불필요, Python 3 필요**).
- 드래그 제스처는 **X11**에서만 됩니다. Wayland에서는 **드롭 영역과 파일 관리자 우클릭 메뉴**를 쓰고, GNOME Wayland라면 `install.sh`가 GNOME Shell 확장 `Filee donut at the cursor`를 설치합니다(실험적 지원, `docs/GNOME-WAYLAND.md`). `sudo`로는 실행하지 마세요.

### 명령줄 `filee` — 앱과 같은 엔진·프리셋

Setup이나 `install.sh`가 `filee` 명령을 PATH에 추가합니다(포터블은 폴더 안의 `filee-cli.exe`를 직접 실행하거나 `cli` 폴더를 PATH에 추가). 앱이 실행 중일 필요는 없습니다.

```powershell
# 사진 한 장을 JPG로
filee convert photo.heic --to jpg

# 모든 PNG를 품질 80 WebP로, 한 폴더에
filee convert *.png --to webp --quality 80 -o converted

# 하위 폴더까지 프리셋으로
filee convert D:\Scans --recursive --preset to-pdf

# 받은편지함 폴더: 들어오는 파일마다 PDF로 (원본은 originals로 이동)
filee watch D:\Inbox --to pdf --move-originals

# 형식 질문·프리셋 목록
filee formats heic
filee presets
filee help
```

| 자주 쓰는 옵션 | 하는 일 |
| :--- | :--- |
| `-t, --to <형식>` · `-p, --preset <프리셋>` | 대상 형식(jpg, png, webp, pdf, docx, hwpx, mp4, mp3…) 또는 앱 프리셋(ID·이름) |
| `-o, --output <폴더>` · `-r, --recursive` | 저장 폴더 지정(기본은 원본 옆) · 하위 폴더 포함 |
| `-q, --quality <1-100>` · `--pages <범위>` | 손실 압축 이미지 품질 · PDF 페이지(`13-55`, `1-3,8,12-15`) |
| `--password <값>` 또는 `--password -` | 비밀번호 ZIP·7Z·RAR 해제. `-`는 입력에서 받아 **명령줄 기록에 남기지 않음** |
| `--overwrite` · `--skip` · `--keep-dates` | 덮어쓰기(기본은 새 이름에 번호) · 건너뛰기 · 원본 날짜 유지 |
| `--json` · `--quiet` | 스크립트용 JSON 출력 · 오류만 출력 |

- **종료 코드**: `0` 실패 없음 · `1` 일부 실패/취소 · `2` 잘못된 인자·모르는 형식·없는 파일 · `3` 변환할 파일 없음.
- 예: `$r = filee convert D:\Exports\*.png --to webp --json | ConvertFrom-Json` 뒤 `$r.files | Where-Object state -eq 'failed'`로 실패 파일만 뽑을 수 있습니다.

### 감시 폴더(자동 변환 폴더)

- **앱에서**: 자동 변환 폴더 화면에서 폴더를 추가하고 폴더마다 프리셋을 고르면, Filee가 트레이에서 실행되는 동안 들어오는 파일을 변환합니다.
- **CLI에서**: `filee watch <폴더> --to <형식>` / `--preset <프리셋>`. 결과는 기본으로 `<폴더>\converted`에 저장되고, `--move-originals`를 주면 원본을 `<폴더>\originals`로 옮겨 받은편지함처럼 동작합니다(시작할 때 이미 있던 파일도 변환).
- **안전장치**: 파일 크기가 더 이상 바뀌지 않고 다른 프로그램이 열고 있지 않을 때까지 기다린 뒤(기본 2초, `--settle`) 변환합니다. `.crdownload`·`.part`·`.tmp`·`~$` 같은 임시·숨김 파일과 Filee가 모르는 형식은 무시합니다. `-r`을 쓰면 하위 폴더 구조를 그대로 따라 저장합니다.

### 선택 엔진 설치(인터넷 되는 PC / 안 되는 PC)

- 인터넷이 되면 `설정 → 엔진`에서 상태·우선순위를 보고 설치하면 끝입니다. `filee engines install <id>` 명령도 있습니다.
- **오프라인 PC**는 인터넷 되는 **같은 버전**의 Filee에서 엔진을 저장한 뒤 폴더째 복사해 설치합니다(`docs/FOR-IT-ADMINS.md`).

```powershell
# 1) 인터넷 되는 PC에서 모든 엔진 내려받기
$cli = "$env:ProgramFiles\Filee\filee-cli.exe"
(& $cli engines --json | ConvertFrom-Json).engines | Where-Object downloadable |
  ForEach-Object { & $cli engines download $_.id -o "D:\filee-engines\$($_.id)" }

# 2) 인터넷 안 되는 PC에서 (사용자 계정으로) 설치
Get-ChildItem "D:\filee-engines" -Directory |
  ForEach-Object { & $cli engines install $_.Name --from $_.FullName }
```

- 엔진은 사용자 폴더 `%LocalAppData%\Filee\engines`에 설치돼 앱을 업데이트해도 유지되고, Filee를 제거하면 함께 사라집니다. **Filee를 업데이트한 뒤에는 엔진을 다시 저장**하세요 — 새 버전이 더 새로운 엔진 버전을 요구할 수 있고, 파일마다 이 버전이 기대하는 SHA-256과 맞지 않으면 설치하지 않습니다.
- 사내 프록시는 `설정 → 일반 → 네트워크`에 따로 지정할 수 있습니다(http·https·socks4/4a/5). 로컬·사내 주소는 이 프록시를 타지 않습니다.

## 보안 · 운영 시 꼭 챙길 주의사항

- **"오프라인 로컬 처리"가 기본이지만, 인터넷을 전혀 안 쓰는 앱은 아닙니다.** Filee는 파일을 업로드하지 않고 사용 기록·텔레메트리도 보내지 않습니다. 다만 README의 개인정보 정책이 밝히는 연결은 ① 새 버전 확인(`api.github.com`, 시작 직후와 몇 시간마다 — `설정 → 정보`에서 끌 수 있음) ② 업데이트를 누를 때 GitHub(Windows에서 GitHub가 응답하지 않으면 `dl.filee.sh`) ③ 선택 엔진·OCR 언어 다운로드(`engines.json`·`ocr-languages.json`에 고정된 공식 위치) ④ 프리셋 갤러리 창을 열 때 `filee.sh`(안 되면 GitHub) ⑤ 브라우저에서 끌어온 링크 다운로드 ⑥ 클릭한 링크를 기본 브라우저로 열기입니다. **고객 정보가 오가는 PC라면** 업데이트 자동 확인을 끄고, 엔진은 오프라인 설치 파일로 옮기고, 방화벽·프록시에서 허용 목적지를 `github.com`·`api.github.com`·`dl.filee.sh`·`filee.sh`와 엔진 배포처(현재 `engines.json` 기준 `conda.anaconda.org`, `download.calibre-ebook.com`, `downloadarchive.documentfoundation.org`, `sourceforge.net`, `github.com`, `huggingface.co`)로 통제하세요.
- **macOS는 아직 미리보기이고 공증되지 않았습니다.** macOS 패키지는 ad-hoc 서명만 되어 있어 Gatekeeper가 막습니다 → `시스템 설정 → 개인정보 보호 및 보안 → 그래도 열기`. macOS 13 이상만 지원합니다. 설치 전에 릴리스의 `osx-*-SHA256SUMS.txt`(ECDSA P-256 `.sig` 서명 동반)로 받은 파일의 SHA-256을 확인하세요. (v2.8.0에서 앱 안 업데이트가 다시 바로 설치되고 ⌘W로 창을 닫을 수 있게 됐습니다.)
- **Windows CET 이슈: 오래 업데이트하지 않은 Windows 10에서는 Filee가 창도 오류도 없이 바로 종료될 수 있습니다.** 하드웨어 적용 스택 보호(CET)를 지원하는 CPU에서, Windows가 보호 기능을 켰는데 .NET이 필요로 하는 부분이 빠져 생기는 문제입니다. **권장 해법은 Windows 누적 업데이트 설치**이고, 업데이트할 수 없다면 관리자 PowerShell에서 Filee에만 보호를 끕니다. 되돌리려면 Windows 보안 → 앱 및 브라우저 컨트롤 → Exploit Protection 설정 → 프로그램 설정에서 해당 항목을 지웁니다.

```powershell
Set-ProcessMitigation -Name Filee.exe -Disable UserShadowStack
Set-ProcessMitigation -Name filee-cli.exe -Disable UserShadowStack
```

- **코드 서명과 SmartScreen**: Windows 릴리스는 제작자(Myeonggu Kim) 명의의 **Certum 오픈소스 코드 서명 인증서**로 서명됩니다. 2.0.0까지의 릴리스는 서명되지 않았고, 새 서명 릴리스도 다운로드 수가 쌓이기 전에는 SmartScreen 경고가 뜰 수 있습니다("추가 정보" → "실행"). 서명·업데이트 검증은 ① GitHub Releases의 `SHA256SUMS`와 그 옆의 ECDSA P-256 `.sig` ② Windows Authenticode(인증서가 Filee의 것인지 확인) ③ 파일 SHA-256의 3중 확인입니다. **최신 릴리스만 보안 수정을 받습니다**(`SECURITY.md`). 취약점은 공개 이슈가 아니라 저장소 Security 탭의 비공개 신고(Report a vulnerability)로 보내고, 보안 수정 릴리스는 `required`로 표시돼 업데이트할 때까지 시작할 때마다 알려 줍니다.
- **선택 엔진은 설치 파일에 없고 따로 내려받습니다.** 큰 엔진은 설치본에 들어 있지 않아 처음 실행 시 선택하거나 나중에 `설정 → 엔진`에서 받습니다. 모든 엔진을 합치면 다운로드만 1GB가 넘고(LibreOffice 하나만 설치 후 약 1.3GB), 엔진은 `%LocalAppData%\Filee\engines`에 들어갑니다. 엔진 설치는 관리자 권한 없이 되고(MSI는 `msiexec /a` 행정 설치), 다운로드마다 SHA-256을 검사하며 미러(평문 HTTP 포함)로 리다이렉트되더라도 해시가 판단합니다. 오프라인 PC는 위의 `filee engines download`/`install --from` 흐름을 쓰고, **Filee를 업데이트하면 엔진을 다시 저장해야 합니다.**
- **PDF 서명은 "그림 서명"입니다.** `Sign PDF`는 그리거나 입력하거나 사진에서 가져온 서명을 PDF **사본**에 이미지로 얹는 기능입니다. 인증서 기반 전자서명이 아니므로 법적 전자서명이 필요한 계약·신고에는 쓰면 안 되고, 내부 결재·확인 용도로만 쓰세요. 또 `Rasterize PDF`로 글자를 이미지로 만든 PDF도 OCR로는 다시 읽힐 수 있어, "글자 추출을 막는 보안 조치"로 기대하지 마세요.
- **IT 관리자: GPO(레지스트리)로 AI 기능 3종을 전부 끄세요.** 선택 AI 기능은 **Whisper**(음성을 자막으로), **Upscayl**(이미지 업스케일), **번역**(Ollama 또는 OpenAI 호환 서버) 세 가지입니다. 기본 설치되지 않고 정책이 없으면 사용자가 원할 때 받습니다. 정책 하나로 셋 다 꺼지고 사용자가 되돌릴 수 없습니다(**Windows 전용** — macOS·Linux에는 적용되지 않음).
  - 레지스트리: `HKLM\SOFTWARE\Policies\Filee` → `DisableAiFeatures`(DWORD) `1` (한 사용자만: `HKCU\SOFTWARE\Policies\Filee`; 둘 다 있으면 HKLM이 이김)
  - 그룹 정책 템플릿: 저장소 `installer/windows/policy`의 `Filee.admx`/`Filee.adml` → 컴퓨터 구성(또는 사용자 구성) → 관리 템플릿 → Filee → "Turn off Filee's AI features"
  - 정책을 켜면 내려받기·실행·해당 프리셋·`설정 → 엔진` 페이지가 모두 막힙니다. **Tesseract OCR은 AI 기능이 아니라서 그대로 켜져 있습니다.** 이미 설치된 엔진은 디스크에 남지만 실행되지 않습니다(지우려면 `%LocalAppData%\Filee\engines`에서 폴더 삭제). 정책은 시작 시 읽으므로 **Filee 재시작**이 필요합니다.
  - 참고: **번역은 설정한 Ollama 또는 OpenAI 호환 서버로 문서·자막 텍스트를 보냅니다**(공식 사이트는 "로컬 서버"를 안내). 사내 데이터가 밖으로 나가면 안 되면 번역 서버를 로컬 Ollama(127.0.0.1)로 지정하거나 정책으로 AI 기능을 끄세요.
- **변환 엔진 버그는 Filee 책임 범위 밖입니다.** `SECURITY.md`는 FFmpeg·LibreOffice·Ghostscript·Pandoc·rhwp·7-Zip 등 엔진의 버그를 각 프로젝트에 보고하라고 안내합니다. Filee가 다루는 범위는 "Filee 자체(앱·CLI·Setup·우클릭 메뉴·감시 폴더)"와 "파일이 Filee를 시켜 출력 폴더 바깥에 쓰거나 코드를 실행하는 등의 악용", "업데이트·엔진 다운로드 검증"입니다. **출처를 모르는 파일**은 가능하면 격리된 PC·제한된 계정·VM에서 변환하고, Filee가 고정한 엔진 버전을 최신 상태로 유지하세요.
- **라이선스는 MIT지만 번들 구성요소는 각자의 라이선스입니다.** 저장소의 `THIRD-PARTY-NOTICES.md`에 정리돼 있으니 기업 배포 전에 확인하세요. Filee는 "회사를 포함해 모두에게 무료"이고 선택적 후원으로 운영됩니다. Clean·OCR 결과는 자동 판단을 믿지 말고 사람이 검수하세요.

## 오늘의 실무 포인트 (인사이트)

**첫째, "온라인 변환 사이트 대신 로컬 변환기"를 보안 통제의 한 줄로 적을 수 있습니다.** HWP·PDF·DOCX를 바꾸려고 웹 변환 사이트에 고객·계약 문서를 올리는 일은 데이터 유출(DL) 관점에서 위험합니다. Filee는 업로드·계정·텔레메트리가 없고 변환이 전부 PC 안에서 일어나며, 엔진·업데이트를 SHA-256과 서명으로 확인합니다. 다만 위에서 본 것처럼 업데이트 확인과 엔진 다운로드에 인터넷을 쓰므로, **"에어갭에 가까운 도구"로 배포할 때는 자동 업데이트 확인 끄기, 엔진 오프라인 번들(`filee engines download` → `install --from`), 방화벽 허용 목록, GPO의 AI 기능 차단**을 세트로 잡으세요. macOS는 아직 공증 전 미리보기라 전사 표준 배포 대상에서는 제외하는 편이 안전합니다.

**둘째, "270가지 vs 300+"를 구분하면 도입 비용이 보입니다.** 설치본 기본 기능만으로 이미지·PDF·오피스·한글·전자책·압축의 일반 변환이 대부분 해결됩니다(한컴·MS 오피스·LibreOffice 불필요). 동영상·오디오(FFmpeg), 구형 Office/OpenDocument·복잡 문자(LibreOffice)처럼 **선택 엔진을 부르는 변환**만 용량·설치 절차를 따로 계산하면 됩니다. LibreOffice 하나가 설치 후 1.3GB이므로, 사내 PC의 "필요한 형식"을 먼저 정하고 엔진 설치 목록을 그 형식에 맞춰 최소화하는 게 정석입니다. 오래된 Windows 10의 CET 문제와 OS별 드래그 지원 차이(Windows는 창 없이 도넛, Linux Wayland는 드롭 영역·우클릭 메뉴, GNOME은 실험적 확장)도 배포 전 확인 목록에 넣으세요.

**셋째, 사람이 쓰는 진입점과 기계가 쓰는 진입점이 같은 엔진을 씁니다.** 비개발 직원은 **도넛·우클릭 메뉴·브라우저 드래그**로, 반복 업무는 **`filee convert --json`과 종료 코드, `filee watch`·자동 변환 폴더**로 같은 프리셋을 재사용할 수 있습니다. 예를 들어 스캔 폴더 → `filee watch D:\Scans --to pdf --move-originals` → 문서 서버 업로드 같은 파이프라인을 짧게 만들 수 있고, 실패 파일만 `--json`의 `state: failed`로 추려 재처리하면 됩니다. 빠르게 바뀌는 프로젝트(최근 약 7주 사이 6개 릴리스)이므로, 사내 표준은 **버전 고정 + 릴리스 노트 확인(`CHANGELOG.md`) + 해시 검증**으로 잡아 두는 것이 좋습니다.

## 자주 묻는 질문 (FAQ)

### Q. 무료인가요? 회사에서 상업적으로 써도 되나요?

네. **MIT 라이선스의 무료 오픈소스**이고, IT 관리자 문서는 "Filee는 회사를 포함해 모두에게 무료"라고 못 박고 있습니다. 광고·가입·유료 등급도 없고 선택적 후원으로 운영됩니다. 다만 번들 서드파티 구성요소는 각자의 라이선스를 따르므로(`THIRD-PARTY-NOTICES.md`) 기업 배포 전에는 그 목록을 확인하세요. **최신 릴리스만 보안 수정을 받습니다.**

### Q. 한컴오피스 없이 HWP·HWPX를 바꿀 수 있나요?

네. **기본 내장 엔진 `rhwp`**가 HWP/HWPX → PDF, HWP↔HWPX, HWPX → DOCX·TXT·Markdown·HTML·PNG를 처리합니다. 한컴오피스가 설치돼 있어도 Filee는 그것을 쓰지 않습니다. 다만 아랍어·히브리어·인도계 문자처럼 복잡한 문자 조합이 필요한 문서는 내장 렌더러가 제대로 그리지 못해 LibreOffice가 필요하고, 없으면 오류로 끝납니다(한글·중국어·일본어·영어 등은 내장 경로 유지). 중요한 한글 문서는 변환 후 표·각주·이미지를 원본과 대조하세요.

### Q. "270가지 형식"과 "300+" 중 어느 게 맞나요?

둘 다 맞습니다. README의 **"270가지 형식, 다른 프로그램 없이"**는 **기본 내장·번들만으로 오피스 없이 가능한 형식 수**이고, 저장소 설명과 공식 사이트의 **"300+가지 형식"**은 FFmpeg·LibreOffice·calibre 같은 **선택 엔진을 더한 전체 지원 형식 수**입니다. 동영상·오디오(FFmpeg)나 구형 Office 형식(LibreOffice)을 쓰려면 해당 엔진을 한 번 내려받아야 합니다.

### Q. 정말 오프라인인가요? 인터넷은 언제 쓰나요?

변환·OCR·화면 표시는 PC 안에서만 합니다. 파일 업로드, 계정, 사용 기록·텔레메트리는 없습니다. 인터넷은 ① 새 버전 확인(끌 수 있음) ② 업데이트 다운로드 ③ 선택 엔진·OCR 언어 다운로드 ④ 프리셋 갤러리 창 ⑤ 브라우저에서 끌어온 링크 다운로드에만 씁니다. 엔진을 미리 오프라인으로 옮겨 설치하고 자동 업데이트 확인을 끄면 인터넷 없이도 계속 쓸 수 있습니다. 반대로 말하면, 브라우저에서 링크를 끌어오는 순간에는 그 주소로 Filee가 직접 요청을 보냅니다.

### Q. 설치했는데 실행이 안 되거나 경고가 뜹니다.

- **Windows에서 창도 오류도 없이 종료**: 오래 업데이트하지 않은 Windows 10 + CET 지원 CPU에서 생기는 알려진 문제입니다. **최신 누적 업데이트**를 설치하고, 안 되면 관리자 PowerShell에서 `Set-ProcessMitigation -Name Filee.exe -Disable UserShadowStack`·`filee-cli.exe` 명령을 실행하세요.
- **Windows SmartScreen 경고**: 새 서명 릴리스는 다운로드 수가 쌓일 때까지 경고가 뜰 수 있습니다. "추가 정보 → 실행"을 누르되, 받은 파일의 SHA-256을 릴리스의 `SHA256SUMS.txt`와 대조하세요.
- **macOS에서 "확인되지 않은 개발자"**: 아직 공증 전(ad-hoc 서명)이라 정상입니다. 시스템 설정 → 개인정보 보호 및 보안 → **그래도 열기**.

### Q. 회사 PC 여러 대에 배포하고 AI 기능을 끄려면?

- 설치: Windows는 `Filee-<버전>-win-Setup.exe /VERYSILENT /SUPPRESSMSGBOXES`(또는 `winget install KnifeLemon.Filee`). 엔진은 오프라인 엔진 폴더를 배포해 `filee engines install <id> --from <폴더>`로 깝니다(로그온 스크립트에서 사용자 권한으로).
- AI 기능 끄기: `HKLM\SOFTWARE\Policies\Filee`에 `DisableAiFeatures`(DWORD) `1`을 넣거나, 저장소 `installer/windows/policy`의 ADMX 템플릿을 정책 정의에 복사해 "Turn off Filee's AI features"를 켭니다(Windows 전용). Tesseract OCR은 계속 동작합니다. 변경 후 Filee를 재시작하세요.

## 공식 링크 모음

- GitHub 저장소: [https://github.com/KnifeLemon/Filee](https://github.com/KnifeLemon/Filee)
- 한국어 README: [https://github.com/KnifeLemon/Filee/blob/main/docs/readme/README.ko.md](https://github.com/KnifeLemon/Filee/blob/main/docs/readme/README.ko.md) · English README: [https://github.com/KnifeLemon/Filee/blob/main/README.md](https://github.com/KnifeLemon/Filee/blob/main/README.md)
- 공식 사이트: [https://filee.sh/](https://filee.sh/) · 한국어: [https://filee.sh/ko/](https://filee.sh/ko/) · 전체 형식 목록: [https://filee.sh/ko/formats/](https://filee.sh/ko/formats/)
- 다운로드: [https://github.com/KnifeLemon/Filee/releases/latest](https://github.com/KnifeLemon/Filee/releases/latest) · v2.8.0 릴리스 노트: [https://github.com/KnifeLemon/Filee/releases/tag/v2.8.0](https://github.com/KnifeLemon/Filee/releases/tag/v2.8.0) · Microsoft Store: [https://apps.microsoft.com/detail/XPDCN05L89WS0C](https://apps.microsoft.com/detail/XPDCN05L89WS0C)
- 명령줄 문서: [https://filee.sh/ko/cli/](https://filee.sh/ko/cli/) · 프리셋 갤러리: [https://filee.sh/presets](https://filee.sh/presets)
- HWP → PDF 변환 안내: [https://filee.sh/ko/convert/hwp-to-pdf/](https://filee.sh/ko/convert/hwp-to-pdf/)
- 엔진 문서: [docs/ENGINES.md](https://github.com/KnifeLemon/Filee/blob/main/docs/ENGINES.md) · IT 관리자 문서: [docs/FOR-IT-ADMINS.md](https://github.com/KnifeLemon/Filee/blob/main/docs/FOR-IT-ADMINS.md) · 포터블 모드: [docs/PORTABLE.md](https://github.com/KnifeLemon/Filee/blob/main/docs/PORTABLE.md) · GNOME Wayland: [docs/GNOME-WAYLAND.md](https://github.com/KnifeLemon/Filee/blob/main/docs/GNOME-WAYLAND.md) · 구조: [docs/ARCHITECTURE.md](https://github.com/KnifeLemon/Filee/blob/main/docs/ARCHITECTURE.md)
- 보안 정책: [SECURITY.md](https://github.com/KnifeLemon/Filee/blob/main/SECURITY.md) · 변경 이력: [CHANGELOG.md](https://github.com/KnifeLemon/Filee/blob/main/CHANGELOG.md) · 서드파티 고지: [THIRD-PARTY-NOTICES.md](https://github.com/KnifeLemon/Filee/blob/main/THIRD-PARTY-NOTICES.md) · 기여 안내: [CONTRIBUTING.md](https://github.com/KnifeLemon/Filee/blob/main/CONTRIBUTING.md) · 라이선스(MIT): [LICENSE](https://github.com/KnifeLemon/Filee/blob/main/LICENSE)
- GitHub 토론: [https://github.com/KnifeLemon/Filee/discussions](https://github.com/KnifeLemon/Filee/discussions) · 이슈: [https://github.com/KnifeLemon/Filee/issues](https://github.com/KnifeLemon/Filee/issues) · 후원: [https://github.com/sponsors/KnifeLemon](https://github.com/sponsors/KnifeLemon) · Fairy(국내 카드·간편결제): [https://fairy.hada.io/@filee](https://fairy.hada.io/@filee)
- 소개: Trendshift [https://trendshift.io/repositories/276987](https://trendshift.io/repositories/276987) · HelloGitHub [https://hellogithub.com/repository/KnifeLemon/Filee](https://hellogithub.com/repository/KnifeLemon/Filee) · 공식 YouTube [https://www.youtube.com/@filee-sh](https://www.youtube.com/@filee-sh)
- AI 코딩 에이전트용 스킬: [skills/filee/SKILL.md](https://github.com/KnifeLemon/Filee/blob/main/skills/filee/SKILL.md) · 커뮤니티 VS Code 확장 Remold: [https://github.com/lBRAHIM8323/Remold](https://github.com/lBRAHIM8323/Remold)

> 기준: 저장소 메타데이터(별 39,853 · 포크 2,251 · 열린 이슈 158 · 열린 PR 28 · API `open_issues_count` 186 · Discussions 44 · 구독자 82 · 기여자 106명 · 커밋 4,061개 · 생성일 2026-09-30 05:05 KST · `pushed_at` 2026-12-25 22:59 KST · C# · MIT · 릴리스 37개 · 최신 v2.8.0 게시 2026-12-24 03:20 KST)는 2026-12-27 19:00 KST GitHub API·GraphQL 조회 값이고, 다운로드 수(v2.8.0 설치 파일 10종 79,421회, 전체 릴리스 설치 패키지 누적 1,353,982회)는 같은 날 Releases API의 자산별 `download_count`를 합산한 값입니다. 기능·형식표·선택 엔진 크기·설치 절차·보안 정책·GPO 설정은 같은 날 저장소의 한국어·영어 README와 `docs/ENGINES.md`, `docs/FOR-IT-ADMINS.md`, `docs/PORTABLE.md`, `docs/GNOME-WAYLAND.md`, `SECURITY.md` 및 공식 사이트(filee.sh/ko, filee.sh/ko/cli)를 확인해 정리했습니다. 링크는 모두 HTTP 200 응답을 확인했으며(인스타그램 링크는 봇 요청 제한 429로 본문 링크에서 제외), 수치와 기능은 이후 바뀔 수 있습니다.
