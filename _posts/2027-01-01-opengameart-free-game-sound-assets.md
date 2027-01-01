---
layout: post
title: "[게임 개발] OpenGameArt.org — 무료 게임 효과음·BGM·에셋 보물창고 활용 가이드"
description: "무료 게임 효과음·BGM 사이트 OpenGameArt.org 가이드. Music 10,328건·Sound Effect 1,739건 검색 화면, 인기 에셋 4종, CC0·CC-BY·CC-BY-SA·OGA-BY·GPL 주의점, Freesound·Kenney 비교, 상업용 체크리스트"
date: 2027-01-01 09:15:00 +0900
categories: ["게임 개발"]
tags: ["게임개발", "OpenGameArt", "무료효과음", "게임BGM", "CC0", "게임에셋"]
image:
  path: /images/opengameart-cover-2027-01-01.png
  alt: "OpenGameArt.org 무료 게임 사운드를 주제로 한 파스텔 아이소메트릭 일러스트 — 민트색 3D 플랫폼 위에 스피커, 헤드폰, 게임패드, 오디오 미터가 놓여 있고 음표와 음파 리본이 떠 있다"
permalink: /opengameart-free-game-sound-assets/
---

AI와 함께 게임을 만들 때 코드는 몇 분이면 나오지만, **소리**는 여전히 막막합니다. 버튼 클릭음 하나, 점프 효과음 하나, 배경음악 한 곡을 찾으려다 라이선스 페이지를 읽다가 시간이 다 가버립니다. [OpenGameArt.org](https://opengameart.org/)(OGA)는 이 문제를 정면으로 다루는 오픈소스 게임 에셋 커뮤니티입니다. 2D·3D 아트와 텍스처는 물론 **효과음(Sound Effect)**과 **배경음악(Music)**을 한곳에 모아 두었고, 에셋마다 라이선스가 페이지에 그대로 적혀 있습니다.

이 글은 2027년 1월 1일 오전에 `https://opengameart.org/`와 [FAQ](https://opengameart.org/content/faq), Sound Effects·Music 검색 화면, 실제 인기 에셋 4종의 페이지를 직접 열어 확인한 내용을 정리한 것입니다. 비교표에 넣은 [Freesound.org](https://freesound.org/)와 [Kenney.nl](https://kenney.nl/)도 각 사이트의 안내 페이지를 직접 확인했습니다.

> **이미지 안내**: 맨 위 대표 이미지는 이 글을 위해 AI로 생성한 텍스트·로고 없는 파스텔 아이소메트릭 일러스트(16:9, 1344×756)입니다. 민트색 3D 플랫폼 위에 스피커·헤드폰·게임패드·오디오 미터를 올려 두고 음표와 음파 리본을 띄운 구성입니다. 본문에는 2027-01-01 09:21~09:22 KST에 직접 접속해 찍은 실제 사이트 스크린샷 2장을 넣었습니다.

## 3줄 핵심 요약

- **게임용 무료 아트·음악·효과음이 한곳에**: OGA의 Browse 메뉴는 2D Art, 3D Art, Concept Art, Textures, **Music**, **Sound Effects**, Documents, Featured Tutorials로 나뉩니다. 2027-01-01 오전 검색 화면 기준 **Sound Effect 1,739건**, **Music 10,328건**이었고, 로그인하지 않은 상태에서도 에셋 페이지의 파일 목록과 다운로드 링크가 그대로 표시됩니다.
- **라이선스는 에셋마다 다릅니다**: CC0는 출처 표기 없이 상업용까지 자유롭고, CC-BY 3.0/4.0은 출처 표기가 필수이며 DRM 배포를 제한합니다. CC-BY-SA는 수정본까지 같은 라이선스로 배포해야 하고, OGA-BY는 그 DRM 제한만 뺀 라이선스, GPL은 프로젝트 라이선스를 따로 따져 봐야 합니다. 여러 라이선스가 붙어 있으면 **그중 하나만** 따르면 됩니다.
- **쓰기 전에 기록이 절반**: FAQ가 권하는 표기는 `"[에셋 이름]" by [제작자] licensed [라이선스]: [에셋 URL]`입니다. 작가가 "Attribution Instructions"로 지정한 문구가 있으면 그 문구를 그대로 크레딧 화면에 넣고, 제목·제작자·라이선스·URL·받은 날짜를 프로젝트의 크레딧 파일에 남겨 두면 나중에 검증할 때 훨씬 편합니다.

## 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 이름 | **OpenGameArt.org (OGA)** — [https://opengameart.org/](https://opengameart.org/) |
| 성격 | 2D·3D 아트, 컨셉 아트, 텍스처, 문서, **음악(Music)**, **효과음(Sound Effect)**을 공유하는 오픈소스 게임 에셋 커뮤니티 |
| 상단 메뉴 | Home · Browse · Submit Art · Collect · Forums · FAQ · Leaderboards · Donate (오른쪽에 검색창) |
| Browse 분류 | 2D Art · 3D Art · Concept Art · Textures · **Music** · **Sound Effects** · Documents · Featured Tutorials |
| 검색 필터(Art Type) | 2D Art · 3D Art · Concept Art · Texture · Music · Sound Effect · Document |
| 라이선스 필터 | CC-BY 3.0 · CC-BY 4.0 · CC-BY-SA 3.0 · CC-BY-SA 4.0 · OGA-BY 3.0 · OGA-BY 4.0 · GPL 2.0 · GPL 3.0 · CC0 (9종) |
| 정렬·표시 | Sort by: Search relevance · Post date · **Favorites** / Order: Asc·Desc / 페이지당 24~144개 |
| 검색 화면 숫자 (2027-01-01 오전) | **Sound Effect 1,739건** · **Music 10,328건** (Favorites 내림차순, "Displaying 1 - 24 of N") |
| 계정 | 로그인하지 않은 상태에서도 에셋 페이지에 파일 목록·다운로드 링크·라이선스가 표시됨(작성 중 로그인 없이 확인) |
| 홈 화면 구성 | Popular This Week · Latest Art · New Art Collections · Active Forum Topics, Affiliates(FLARE · FreeGameDev · Kenney · Liberated Pixel Cup · Universal LPC Spritesheet Generator) |
| 언어 | 영어 |

![OpenGameArt.org 홈 화면에서 Browse 메뉴를 연 모습 — 2D Art, 3D Art, Concept Art, Textures, Music, Sound Effects, Documents, Featured Tutorials 항목이 드롭다운으로 보이고 아래에 Popular This Week 카드들이 깔려 있다](/images/opengameart-home-2027-01-01.png)

*▲ 2027-01-01 09:21 KST에 직접 접속해 찍은 OpenGameArt.org 홈 화면. Browse 메뉴를 펼치면 **Music**과 **Sound Effects**가 Texture·Documents와 나란히 있습니다. 아래 Popular This Week에는 오디오 에셋 카드(재생 버튼 아이콘)도 섞여 있습니다.*

## 게임 소리(BGM·SFX)는 이렇게 찾습니다 — 실제 검색 화면

### 1) Browse에서 바로 들어가기

상단 **Browse → Sound Effects**를 누르면 효과음만 모아 보여 주는 Search Art 화면으로 이동합니다. 주소는 `https://opengameart.org/art-search-advanced?keys=&field_art_type_tid%5B%5D=13&sort_by=count&sort_order=DESC`이고, **Music**은 같은 형식에서 `field_art_type_tid[]=12`로 바뀝니다(실제 메뉴 클릭으로 확인). 두 화면 모두 기본 정렬이 **Favorites 내림차순**이라, 먼저 "사람들이 많이 담아 둔" 대표 에셋부터 볼 수 있습니다.

### 2) Advanced Search(Sort Art)의 필터 조합

검색 화면 왼쪽에는 다음 필터가 있습니다.

- **Search / Title / Tags / Submitter**: Tags는 쉼표로 구분해 입력합니다(예: `sword, weapon, item` — 사이트 안내 문구).
- **Art Type**: 2D Art, 3D Art, Concept Art, Texture, **Music**, **Sound Effect**, Document.
- **License(s)**: CC-BY 3.0, OGA-BY 3.0, OGA-BY 4.0, CC-BY 4.0, GPL 3.0, GPL 2.0, **CC0**, CC-BY-SA 4.0, CC-BY-SA 3.0.
- **Sort by / Order / Items per page**: Favorites·Post date·Search relevance, 오름/내림차순, 페이지당 24~144개.

실무에서는 **Art Type에서 Sound Effect(또는 Music)만 체크 → License(s)에서 CC0나 CC-BY 4.0을 함께 체크 → Sort by는 Favorites** 조합이 가장 빠릅니다. 상업용 게임을 만든다면 CC0부터 훑고, 출처 표기를 감당할 수 있으면 CC-BY를 더해 고르면 됩니다.

![OpenGameArt.org Sound Effect 검색 화면 — 왼쪽 Advanced Search에서 Sound Effect에 체크되어 있고 License(s) 목록과 Sort by Favorites가 보이며, 오른쪽에 1,739건 중 1~24번째 카드가 파형 이미지와 함께 표시된다](/images/opengameart-audio-search-2027-01-01.png)

*▲ 2027-01-01 09:22 KST에 찍은 **Sound Effect** 검색 화면. 왼쪽 Art Type에서 Sound Effect만 체크되어 있고, License(s) 9종과 Sort by **Favorites**가 보입니다. 오른쪽 위 "Displaying 1 - 24 of **1739**"가 전체 효과음 수입니다. 맨 위 카드부터 RPG Sound Pack, 512 Sound Effects (8-bit style), GUI Sound Effects, 50 RPG sound effects, 37 hits/punches 등이 올라와 있습니다.*

### 3) Favorites 상위에 올라온 실제 에셋들

2027-01-01 오전 검색 화면에서 상위 24개 카드에 보인 제목입니다. 검색어를 고를 때 참고하면 좋습니다.

| Sound Effect (1,739건) 상위 카드 | Music (10,328건) 상위 카드 |
| :--- | :--- |
| RPG Sound Pack · 512 Sound Effects (8-bit style) · GUI Sound Effects · 50 RPG sound effects · 37 hits/punches · Level up, power up, Coin get (13 Sounds) · 51 UI sound effects (buttons, switches and clicks) · Inventory Sound Effects · 63 Digital sound effects (lasers, phasers, space etc.) · Fantasy Sound Effects Library · Voiceover Pack (40+ lines) · Different steps on wood, stone, leaves, gravel and mud · Chaingun, pistol, rifle, shotgun shots · Battle Sound Effects · 54 Casino sound effects (cards, dice, chips) · Spell Sounds Starter Pack · Dripping water loop · Zombies Sound Pack · Menu Selection Click | 5 Chiptunes (Action) · Crystal Cave (song18) · Ove's Essential Game Audio Pack Collection (160+ Files) *UPDATED · Battle Theme A · Town Theme RPG · Free Music Pack · Loading screen loop · The Field Of Dreams · NES Shooter Music (5 tracks, 3 jingles) · Menu Music · Cyberpunk Moonlight Sonata · Heroic Demise [Updated Version] · Creepy Forest (F) · Soliloquy · Mystical Theme · Cave Theme · Woodland Fantasy · 4 Chiptunes (Adventure) · Caketown - Cute/playful · Path to Lake Land · RPG Battle Theme - "The Last Encounter" · Space Boss Battle Theme |

찾고 싶은 소리가 분명하면 제목·태그 검색이 낫고, 무엇이 있을지 모르겠으면 Favorites 정렬로 훑는 것이 OGA의 기본 사용법입니다. "UI", "hit", "coin", "level up", "step", "sword", "laser", "loop" 같은 단어가 실제 상위 에셋 제목에 자주 쓰입니다.

## 실제 확인한 대표 무료 오디오 에셋 4선

| 에셋 | 종류 | 제작자 | 라이선스 | 규모·용량 | 즐겨찾기 / 다운로드 | 주소 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **512 Sound Effects (8-bit style)** | Sound Effect | SubspaceAudio | **CC0** | 레트로 효과음 512종 · zip 20.6 MB | 296 / 96,646 | [opengameart.org/content/512-sound-effects-8-bit-style](https://opengameart.org/content/512-sound-effects-8-bit-style) |
| **RPG Sound Pack** | Sound Effect | artisticdude | **CC0** | wav 95개 · zip 12.5 MB | 421 / 68,010 | [opengameart.org/content/rpg-sound-pack](https://opengameart.org/content/rpg-sound-pack) |
| **5 Chiptunes (Action)** | Music | SubspaceAudio | **CC0** | 5트랙(전곡 심리스 루프) · zip 49.6 MB | 451 / 33,150 | [opengameart.org/content/5-chiptunes-action](https://opengameart.org/content/5-chiptunes-action) |
| **Ove's Essential Game Audio Pack Collection (160+ Files) *UPDATED** | Music (스코어·효과음) | OveMelaa | **CC-BY 3.0** | 160+ 파일 · zip 35.9 MB / 35.8 MB | 299 / 1,048 · 9,795 | [opengameart.org/content/oves-essential-game-audio-pack-collection-160-files-updated](https://opengameart.org/content/oves-essential-game-audio-pack-collection-160-files-updated) |

*숫자는 2027-01-01 오전(09:22~09:25 KST) 각 에셋 페이지에 표시된 값입니다.*

### ① 512 Sound Effects (8-bit style) — SubspaceAudio · CC0

2016년 4월 7일 등록된 레트로 효과음 모음입니다. 페이지 설명은 "**512 retro video game sound effects**"를 정리한 팩이라고 적고 있고, 파일은 `The Essential Retro Video Game Sound Effects Collection [512 sounds].zip`(20.6 MB) 하나입니다. 댓글에서 제작자가 직접 "It's CC0 license so you are free to do what ever you like with these sounds."라고 답해 두었습니다. 프로토타입이나 8비트 느낌의 미니게임에 바로 얹기 좋은 규모입니다.

### ② RPG Sound Pack — artisticdude · CC0

2011년 5월 19일 등록, **wav 95개**(12.5 MB zip)짜리 RPG 효과음 모음입니다. 페이지에는 Battle Sounds(주문 2종, 무기 휘두름 3종, 검 뽑기·부딪힘 5종), Inventory Sounds(코인 던지기 3종, 병·갑옷·금속 소리 등), Interface Sounds 6종, NPC Sounds(슬라임 10종, 셰이드 15종, 자이언트 5종, 오거 5종, 야수 15종 등), World Sounds(삐걱거리는 문 1종) 목록이 적혀 있습니다. 제작자는 "RPG를 염두에 두고 만들었다"고 설명합니다.

### ③ 5 Chiptunes (Action) — SubspaceAudio · CC0

2016년 4월 17일 등록된 음악 팩으로, 설명은 "**5 tracks, all seamlessly looping!**"입니다. 파일은 `5 Action Chiptunes By Juhani Junkala.zip`(49.6 MB)이고 즐겨찾기 451으로 Music 상위 카드 1번입니다. 액션·슈팅 게임 배경음악으로 쓰기 좋은 칩튠 5곡이 이어 붙는 루프 형태입니다.

### ④ Ove's Essential Game Audio Pack Collection (160+ Files) *UPDATED — OveMelaa · CC-BY 3.0

2013년 4월 13일 등록된 음악·효과음 모음입니다. zip은 `essentialgameaudiopack.zip`(35.9 MB)과 이를 다시 묶은 `EssentialGameAudiopackFixed.zip`(35.8 MB) 두 가지이며, zip 밖에 개별 `.ogg`·`.mp3` 파일도 여러 개 올라와 있습니다("Earth Is All We Have", "Hero Within", "GOAT", "BellHell", "Gloomy", "Enterin The Skies" 등). **CC-BY 3.0이라 출처 표기가 필수**이고, 페이지에 작가가 지정한 문구가 있습니다.

> "Place this in your game or application in the about or credits screen : XXXXX (score name) written and produced by Ove Melaa (Omsofware@hotmail.com) Or Additional samples by Ove Melaa (Omsofware@hotmail.com) -2013 Ove Melaa"

CC0 팩과 달리, 이런 **"Attribution Instructions"**(설명과 파일 목록 사이)를 그대로 게임 크레딧 화면에 넣어야 합니다.

## 라이선스별 주의점 — 상업용·웹 게임에 쓰기 전에

OGA FAQ의 라이선스 설명을 정리한 것입니다. FAQ 스스로 "법률 자문이 아니며 각 라이선스 원문을 읽으라"고 안내하므로, 출시 전에는 에셋 페이지에 링크된 라이선스 원문도 함께 확인하세요.

| 라이선스 | 꼭 지킬 것 | 상업용 | 주의점 |
| :--- | :--- | :--- | :--- |
| **CC0** | 없음. 출처 표기·허락·통지 없이 복사·수정·배포·연주할 수 있음 | 가능 | 사실상 퍼블릭 도메인. 게임 잼·프로토타입·상업 게임 모두 가장 부담이 적음 |
| **CC-BY 3.0 / 4.0** | 출처 표시(제목, 제작자와 저작자 표시 당사자, 저작권 고지, 라이선스 고지, 면책 고지, 원문 링크), **변경 사실 표시**, 추가 제한 금지(→ DRM 배포 금지) | 가능 | FAQ는 Apple iOS·Xbox Live·Sony PSN이 DRM을 쓰며 Steam·Google Android는 패키징에 따라 다르다고 설명 |
| **OGA-BY 3.0 / 4.0** | CC-BY와 같은 출처 표시·변경 표시. 여기에 **DRM 금지 조항만 제거** | 가능 | DRM을 쓰는 스토어에도 배포 가능. OGA가 만든 라이선스 |
| **CC-BY-SA 3.0 / 4.0** | CC-BY 의무 전부 + **내가 만든 수정본·2차 저작물을 같은 라이선스로 배포** | 가능 | 사운드를 편집·리믹스해 새 파일로 배포하면 그 수정본도 CC-BY-SA여야 함 |
| **GPL 2.0 / 3.0** | GPL 프로젝트에는 사용 가능. 별도 표시가 없으면 출처 표기를 가정 | 프로젝트에 따라 다름 | 소스 코드용 라이선스. 비-GPL·폐쇄소스 프로젝트는 GPL이 프로젝트에 미치는 영향을 충분히 이해한 뒤 써야 함 |

그 밖에 FAQ에서 놓치기 쉬운 내용입니다.

- **여러 라이선스가 나열된 에셋**은 모든 라이선스를 다 따를 필요 없이 **그중 하나만** 따르면 됩니다. 예를 들어 `CC-BY 3.0, GPL 2.0`이 함께 붙어 있으면 CC-BY 3.0 조건만 지키면 됩니다.
- **라이선지는 받은 시점 기준으로 되돌릴 수 없습니다.** 작가가 나중에 조건을 바꿔도, 이미 받은 에셋은 받았던 라이선스로 계속 쓸 수 있습니다.
- **미리보기(preview) 이미지·오디오는 다운로드 파일과 라이선스가 다를 수 있습니다.** FAQ는 별도 표기가 없으면 미리보기를 "All rights reserved"로 보라고 안내합니다. 미리보기 클립만 떨어져 나온 구성 요소는 쓰지 말고, 반드시 다운로드 파일에서 찾으세요.
- **Apple App Store는 따로 봐야 합니다.** FAQ는 App Store 약관이 GNU GPL·LGPL, CC-BY-SA, CC-BY와 충돌하는 것으로 알려져 있다며, 이런 라이선스 작업도 작가가 허락하면 App Store에 쓸 수 있다고 적습니다. OGA는 그 허락을 대신해 줄 수 없으므로 **작가에게 직접** 문의해야 하고, 여러 작가가 섞인 파생작이면 모든 작가에게 받아야 합니다.
- **기본 크레딧 문구**: 작가가 따로 지정하지 않았다면 FAQ는 아래 형식을 게임 크레딧 파일과 크레딧 화면에 넣으라고 권합니다.

```text
"[asset name]" by [author name] licensed [license(s)]: [asset url]
```

### 게임에 쓰기 전 체크리스트

1. **기록부터**: 에셋 제목·제작자·라이선스·URL·다운로드 날짜·파일명을 `CREDITS.md` 같은 프로젝트 파일에 적습니다.
2. **Attribution Instructions 확인**: 에셋 설명과 파일 목록 사이에 작가가 지정한 크레딧 문구가 있으면 그대로 씁니다(OveMelaa 팩처럼).
3. **다운로드 파일만 사용**: 미리보기 클립·썸네일은 쓰지 않습니다.
4. **CC-BY·OGA-BY면 크레딧 화면에 표시**: 제목·제작자·라이선스·원문 링크를 넣고, 편집·루프·리샘플 등 **변경한 사실**도 적습니다.
5. **CC-BY-SA는 수정본 배포 조건 확인**: 사운드를 잘라 새 파일로 만들면 그 수정본도 같은 라이선스로 배포할 준비가 있어야 합니다.
6. **GPL은 프로젝트 라이선스를 먼저 확인**: 폐쇄소스·상업 게임이면 GPL 자산은 피하는 편이 안전합니다.
7. **모바일 스토어(특히 Apple App Store)**: CC-BY·CC-BY-SA 자산은 작가에게 직접 허락을 문의합니다.
8. **복수 라이선스는 하나만 골라 기록**: 예를 들어 CC0가 함께 있으면 CC0를 선택했다고 적어 둡니다.

## 비슷한 무료 사운드 사이트 비교 — Freesound · Kenney

| 항목 | OpenGameArt.org | Freesound.org | Kenney.nl |
| :--- | :--- | :--- | :--- |
| 성격 | 게임 에셋 커뮤니티(아트·텍스처·문서·음악·효과음) | 2005년 스페인 Universitat Pompeu Fabra의 Music Technology Group에서 시작한 **협업 오디오 데이터베이스**(오디오 조각·샘플·녹음) | 개인 제작자 Kenney의 게임 에셋 사이트. Audio 카테고리에 오디오 팩 10종 |
| 음악(BGM) | **Music 10,328건** | 주로 오디오 조각·샘플·녹음 중심 | **Music Jingles** 등 오디오 팩에 포함 |
| 라이선스 | CC0, CC-BY 3.0/4.0, CC-BY-SA 3.0/4.0, OGA-BY 3.0/4.0, GPL 2.0/3.0 (필터 9종) | 업로더가 **CC0, CC-BY 4.0, CC-BY-NC 4.0** 중 선택(과거 Sampling+ 라이선스도 잔존) | **전부 CC0(퍼블릭 도메인)** |
| 다운로드 | 로그인 없이 에셋 페이지에 파일 링크 표시 | **가입·로그인 후** 사운드 페이지의 다운로드 버튼으로 받음 | 에셋 페이지에서 팩 제공 |
| 상업용 이용 | 라이선스별로 가능 | CC-BY-NC는 수익을 내는 작업에 쓸 수 없음 | 상업 프로젝트 포함 자유롭게 가능 |
| 출처 표기 | 라이선스별(CC0는 불필요) | 원작자 표기 필요(CC0 제외). FAQ에 표기 예시 있음 | **필요 없음** |
| 형식 | 팩마다 zip·wav·ogg·mp3 등 | mp3, FLAC, Ogg Vorbis, AIFF/WAV | 오디오 팩 단위 |
| 주의점 | 에셋별 라이선스 확인, 미리보기는 All rights reserved, App Store 충돌 | YouTube Content ID가 원음 그대로 쓴 곡을 문제 삼을 수 있음, 2026년 7월 생성형 AI 학습 선호 설정 도입 | 페이지 상단의 'Kenney' 로고를 따로 쓰지 말 것 |

- **OGA vs Freesound**: Freesound는 실제 녹음·샘플을 검색하기 좋고, 다운로드에 로그인이 필요하며 CC-BY-NC가 섞여 있어 상업용 게임에는 골라내기가 필요합니다. OGA FAQ도 Freesound가 쓰는 (구) CC Sampling Plus 라이선스가 Debian 라이선스 지침과 맞지 않아 **Freesound 소재는 OGA에 다시 올리지 못한다**고 안내합니다(작가가 다른 라이선스에 동의하면 예외).
- **OGA vs Kenney**: Kenney는 한 제작자의 통일된 스타일 팩을 CC0로만 배포해 라이선스 고민이 거의 없습니다. Audio 카테고리에는 Casino Audio, Sci-fi Sounds, Interface Sounds, Impact Sounds, Voiceover Pack (Fighter), Voiceover Pack, Music Jingles, RPG Audio, Digital Audio, UI Audio 10종이 있습니다. 예를 들어 **UI Audio**는 "CC0 License · 50 assets"(2012년 10월 7일 공개)로 적혀 있고, Kenney 지원 페이지는 모든 에셋이 CC0이며 상업 프로젝트에도 쓸 수 있고 출처 표기가 필요 없다고 안내합니다. Kenney는 OGA 홈의 Affiliates 목록에도 올라 있습니다.
- **Freesound의 YouTube Content ID 주의**: Freesound FAQ는 효과음을 편집 없이 그대로 쓴 곡이 Content ID에 등록되면, 같은 효과음을 쓴 다른 영상에 저작권 주장이 들어올 수 있다고 설명합니다. 원본 업로드 날짜를 증명할 링크를 준비해 두라고 안내합니다.

## 오늘의 실무 포인트 (인사이트)

게임에서 품질 체감을 가장 빠르게 올리는 요소는 그래픽보다 **소리**입니다. OGA는 효과음 1,739건, 음악 10,328건을 Favorites 순으로 바로 보여 주고 라이선스 필터까지 붙어 있어, "무료 소리 한 팩 구하기"를 5분 안에 끝낼 수 있습니다. 특히 **Favorites + CC0 조합**이면 상업용 게임에서도 출처 표기 부담 없이 쓸 수 있는 팩(512 Sound Effects, RPG Sound Pack, 5 Chiptunes 등)을 곧바로 찾을 수 있습니다.

반대로 라이선스는 '나중에 정리'하면 안 됩니다. 같은 사이트 안에서도 CC0 팩과 CC-BY 3.0 팩이 섞여 있고, CC-BY 팩 중에는 OveMelaa처럼 **작가가 지정한 크레딧 문구**를 요구하는 경우가 있습니다. 에셋을 받는 순간 제목·제작자·라이선스·URL을 `CREDITS.md` 한 줄로 남겨 두면, 게임 크레딧 화면과 README·배포 페이지를 만들 때 그대로 복사하면 됩니다.

AI와 1인 개발로 미니게임을 만들 때도 같은 순서가 좋습니다. 에이전트에게 "OGA에서 게임 분위기에 맞는 CC0 효과음·BGM 후보를 찾아 라이선스와 URL까지 정리해 달라"고 요청한 뒤, 이 글의 체크리스트로 검증하고 크레딧 파일에 기록하세요. 시각 자료는 [OpenGame GCD](/opengame-gcd-free-3d-characters-mcp/)에서, 사운드는 OpenGameArt.org에서 채우면 1인 개발의 에셋 병목이 거의 사라집니다.

## 자주 묻는 질문 (FAQ)

### Q. OpenGameArt의 에셋을 상업용 게임에 써도 되나요?

FAQ는 "상업 프로젝트를 포함해 어떤 에셋이든 쓸 수 있다"고 답합니다. 단, 에셋마다 붙은 라이선스 조건을 따라야 합니다. CC0는 자유롭게 쓸 수 있고, CC-BY·OGA-BY·CC-BY-SA는 출처 표기가 필요하며, GPL은 프로젝트 라이선스와의 관계를 따져 봐야 합니다.

### Q. CC0, CC-BY, CC-BY-SA, OGA-BY, GPL 중 어떤 걸 골라야 하나요?

상업용 게임이라면 **CC0 → OGA-BY → CC-BY → CC-BY-SA → GPL** 순으로 부담이 적습니다. CC-BY는 출처 표기와 변경 표시, CC-BY-SA는 거기에 더해 수정본의 동일 라이선스 배포 의무가 있고, GPL은 소스 코드용 라이선스라 비-GPL 프로젝트에서는 주의가 필요합니다. 에셋에 여러 라이선스가 함께 적혀 있으면 **그중 하나만** 따르면 됩니다.

### Q. Apple App Store에 출시하는데 CC-BY 사운드를 써도 되나요?

FAQ는 "꼭 그렇지는 않다(Not necessarily)"고 답합니다. Apple App Store 약관이 GNU GPL·LGPL, CC-BY-SA, CC-BY와 충돌하는 것으로 알려져 있어, 이런 라이선스 자산은 **작가에게 직접 허락을 받아야** 합니다. OpenGameArt.org는 그 허락을 대신해 줄 수 없고, 파생작이면 관련 작가 모두에게 받아야 합니다. 반면 CC0는 이런 충돌에서 자유롭습니다.

## 관련 링크

- OpenGameArt.org: [https://opengameart.org/](https://opengameart.org/) · [FAQ(라이선스 안내)](https://opengameart.org/content/faq)
- [Sound Effect 검색](https://opengameart.org/art-search-advanced?keys=&field_art_type_tid%5B%5D=13&sort_by=count&sort_order=DESC) · [Music 검색](https://opengameart.org/art-search-advanced?keys=&field_art_type_tid%5B%5D=12&sort_by=count&sort_order=DESC)
- 대표 에셋: [512 Sound Effects (8-bit style)](https://opengameart.org/content/512-sound-effects-8-bit-style) · [RPG Sound Pack](https://opengameart.org/content/rpg-sound-pack) · [5 Chiptunes (Action)](https://opengameart.org/content/5-chiptunes-action) · [Ove's Essential Game Audio Pack Collection](https://opengameart.org/content/oves-essential-game-audio-pack-collection-160-files-updated)
- Freesound: [https://freesound.org/](https://freesound.org/) · [FAQ(라이선스·출처 표기)](https://freesound.org/help/faq/)
- Kenney: [에셋 전체](https://kenney.nl/assets) · [Audio 카테고리](https://kenney.nl/assets/category:Audio) · [지원 FAQ(CC0 안내)](https://kenney.nl/support)
- 관련 글: [게임 개발 카테고리](/category/game-dev/) · [AI와 함께 1인 미니게임 3종 만들고 개선한 과정](/ai-minigame-devlog-2026-12-29/) · [OpenGame GCD — 상업 무료 3D 캐릭터 2,375명·애니메이션 168종 + 무인증 MCP 서버](/opengame-gcd-free-3d-characters-mcp/) · [johunsang/game-agent-skills — 게임 개발 AI 에이전트 스킬 24종](/game-agent-skills-24-skills-46-tools/) · [Agent Sprite Forge — 2D 게임 아트 에이전트 스킬](/agent-sprite-forge-2d-game-art-skills/)

> 기준: 2027-01-01 09:20~09:25 KST에 `opengameart.org` 홈·FAQ·Sound Effects/Music 검색 화면과 위 대표 에셋 4종 페이지를 직접 열어 확인했습니다. 검색 건수(1,739건·10,328건), 즐겨찾기·다운로드 수, 파일 크기는 같은 시각 화면 표시 값입니다. 비교표의 Freesound·Kenney 내용은 각 사이트의 홈·FAQ·지원·오디오 카테고리 페이지에서 확인한 범위만 담았습니다.
