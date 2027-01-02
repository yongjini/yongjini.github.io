---
layout: post
title: "[오픈소스 추천] nolabs-ai/nono — AI 에이전트의 파일·네트워크·자격증명을 커널(Landlock·Seatbelt)로 가두는 Rust 런타임 샌드박스 (★ 5,687 · Apache-2.0 · v0.84.0)"
description: "Sigstore 팀이 만든 AI 에이전트 런타임 보안 도구 nono. Landlock·Seatbelt 커널 샌드박스 위에 도구·자격증명·네트워크·공급망 서명·감사·롤백을 얹은 구조와 공식 v0.84.0 바이너리 실측, 한계와 주의점을 정리합니다."
date: 2027-01-02 12:50:00 +0900
categories: ["오픈소스 추천"]
tags: ["오픈소스추천", "nono", "AI에이전트", "샌드박스", "AI보안", "Rust"]
image:
  path: /images/nono-2027-01-02.png
  alt: "nolabs-ai/nono 대표 이미지 — 크림색 배경의 파스텔 톤 아이소메트릭 일러스트. 민트·라벤더 원형 받침 위에 투명한 유리 돔(샌드박스)이 놓여 있고, 그 안의 귀여운 흰 로봇이 빛나는 터미널 타일을 들고 있으며 주위에 폴더·열쇠·체크 배지·방패 타일이 떠 있습니다. 돔 왼쪽의 낮은 울타리 문 앞에는 방패를 든 작은 경비 로봇이 서 있고, 회색 폴더·명령 타일·구름 아이콘이 돔에 튕겨 나갑니다. 오른쪽에는 파이프와 작은 프록시 아치를 지나 잠긴 자격증명 상자로 열쇠가 들어가고, 화분·구름·반짝임·작은 점들이 배경을 채웁니다(텍스트·로고 없음)"
permalink: /nolabs-ai-nono-agent-runtime-sandbox/
---

AI 코딩 에이전트는 이제 코드를 읽고, 파일을 고치고, 셸 명령을 돌리고, 바깥 네트워크로 나갑니다. 문제는 그 모든 동작이 **내 계정 권한 그대로** 일어난다는 점입니다. `~/.ssh`의 개인키, `~/.aws`의 자격증명, 브라우저 쿠키, API 키가 들어 있는 셸 설정 파일을 에이전트가 "합리적인 이유"로 읽을 수 있습니다. [pydantic/monty](/pydantic-monty-rust-python-sandbox/)처럼 **에이전트가 쓴 코드 한 조각**을 따로 격리하는 도구가 있는가 하면, [nolabs-ai/nono](https://github.com/nolabs-ai/nono)(이하 nono)는 **에이전트 프로세스 자체와 그 자식 프로세스가 만질 수 있는 권한 전체**를 운영체제 커널로 좁힙니다. 저장소 한 줄 설명은 이렇습니다 — **"agent runtime security - zero trust, zero setup, zero latency agent sandboxing"**.

README 첫 문장은 더 구체적입니다. **"nono is a complete agent runtime security tool. Secure your agents, their tools, their credentials, and the skills and instructions they follow, with low latency, a minimal footprint, and zero setup. Kernel-enforced sandboxing is the foundation for a complete workflow of protection, verification, audit, and recovery."** 요약하면 **"에이전트가 쓰는 파일·도구·자격증명·네트워크를 '허용한 것만' 열어 주는, 커널 강제 기능 단위 샌드박스"** 입니다.

만든 팀은 **Sigstore**를 만든 팀입니다(README 상단: "Built by the team that brought you Sigstore"). 창립자 **[Luke Hinds](https://github.com/lukehinds)**는 Red Hat Distinguished Engineer 출신으로 Sigstore 창시자이고, 지금은 nolabs, inc의 공동 창업자·CEO입니다. 저장소는 **2026-01-31 18:25 KST**에 만들어졌고, 이 글을 쓰는 **2027-01-02 12:55 KST** 기준 별(★) **5,687개** · 포크 **385개** · 주 언어 **Rust** · 라이선스 **Apache-2.0** · 최신 안정 릴리스 **`v0.84.0`** 입니다. 이 글에서는 GitHub API로 메타데이터·이슈·PR·릴리스·기여자·보안 권고를 조회하고, 저장소를 클론해 README·`docs/`(48개 `.mdx`)·소스 구조를 읽었으며, **공식 배포 바이너리 `nono 0.84.0`을 직접 내려받아 `nono why`·프로필·레지스트리 팩·Sigstore 오프라인 서명 검증을 실측**한 내용을 정리합니다.

> **이미지 안내**: 맨 위 대표 이미지는 이 글을 위해 새로 만든 AI 개념 일러스트(1344×756, 텍스트·로고 없음)입니다. 실제 앱 화면이나 저장소 로고가 아닙니다. 저장소의 실제 그림은 README의 `assets/logo.gif`와 문서 사이트 [docs.nono.sh](https://docs.nono.sh)에서 볼 수 있습니다.

> **검증 범위 안내**: 2027-01-02 12:45~13:00 KST에 GitHub API(`repos/nolabs-ai/nono`, releases, tags, languages, contributors, commits, security-advisories, GraphQL, Search API, 이슈·PR), 공식 릴리스 에셋, `registry.nono.sh`를 조회했고, 저장소를 클론(`main` `d51bd46`)해 소스·문서를 읽었습니다. 실측은 이 작업 환경(Linux 커널 6.12.123 x86_64, Rust·Docker 없음)에서 **공식 `nono-v0.84.0-x86_64-unknown-linux-gnu.tar.gz`(15,065,041 B)를 내려받아 바이너리(37,431,896 B)를 직접 실행**한 것입니다. 다만 이 환경은 Landlock 시스템 콜이 차단되어 있어(아래 설명) **`nono run`의 실제 커널 격리 집행은 실행하지 못했고**, CLI·정책 판정(`why`)·프로필·레지스트리 서명 팩·오프라인 서명 검증만 실측했습니다. 실제 격리 집행·프록시·자격증명 주입·롤백·감사 기록·macOS Seatbelt·WSL2·컨테이너는 **미실측**입니다. 수치는 모두 조회 시점 스냅샷입니다.

## 3줄 핵심 요약

- **AI 에이전트를 위한 커널 강제 런타임 샌드박스**: ★ **5,687** · 포크 **385** · 구독자 **21** · `open_issues_count` **388** = **열린 이슈 298 + 열린 PR 90** · 라이선스 **Apache-2.0** · 최신 **`v0.84.0`**(2026-12-16 21:47 KST) · 주 언어 **Rust 약 96.6%**(11.24 MB) · 릴리스 **116개** · 태그 **118개** · `main` 커밋 **2,015개** · 기여자 **115명** · 생성 **2026-01-31**. Linux는 **Landlock LSM**, macOS는 **Seatbelt**로 파일·네트워크·프로세스 권한을 제한하고, 루트 권한 없이 도는 **단일 바이너리**입니다.
- **한 가지만 막는 도구가 아니다 — 도구·자격증명·네트워크·공급망·감사·롤백을 한 우산에**: 에이전트(Claude Code·Codex·Copilot·OpenCode·Goose·Pi 등)와 그 도구를 **명령 하나하나 별도 샌드박스**에서 돌리고(`tool-sandbox`), API 키는 **샌드박스 밖 프록시**가 대신 붙이며, 도메인·HTTP 메서드·경로로 네트워크를 좁히고, 스킬·지시문서는 **Sigstore 서명**으로 검증하며, 세션은 **Merkle 감사 원장**에 남기고 `--rollback` 스냅샷으로 되돌립니다. 정책은 에이전트가 아니라 **에이전트 바깥의 프로필(JSON)** 에 둡니다.
- **실측으로 확인한 것과 확인 못 한 것**: 공식 `0.84.0` 바이너리에서 `nono why`가 경로·민감경로(`~/.ssh` 거부)·네트워크(`--block-net` 거부·`--allow-domain` 프록시 허용) 판정을 정확히 냈고, `nono pull nolabs-ai/pi`가 **GitHub Actions·Rekor 로그 인덱스가 붙은 Sigstore 출처**로 팩을 설치했으며, `nono trust`로 만든 ECDSA P-256 서명은 **파일을 한 줄 바꾸자 검증이 실패**했습니다. 반면 이 환경의 커널은 Landlock 시스템 콜이 `ENOSYS`로 막혀 `nono run`이 **"Landlock not available"로 명령을 실행하지 않고 멈췄습니다**(fail-closed). 이 프로젝트는 **VM이 아니라 공유 커널 위의 권한 경계**이고, 공개 보안 권고가 **17건**(최신 2026-12-04, `0.83.0`에서 수정) 있어 **최신 버전 유지**가 중요합니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 저장소 | [nolabs-ai/nono](https://github.com/nolabs-ai/nono) · 기본 브랜치 `main` · **2026-01-31 18:25 KST** 생성 · 조직 [nolabs-ai](https://github.com/nolabs-ai)(nolabs, inc, United Kingdom, 2026-06-01 생성, 공개 저장소 44개) · 예전 경로 `always-further/nono`는 이 저장소로 리다이렉트 · 홈페이지 [nono.sh](https://nono.sh) · 문서 [docs.nono.sh](https://docs.nono.sh) · GitHub 주제 **14개**(`agent-runtime-security`·`agent-sandbox`·`ai-agent-sandbox`·`ai-agent-security`·`llm-security`·`mcp-security`·`supply-chain-security`·`zero-trust` 등) · 저장소 크기 **55,083 KB**(약 53.8 MiB) · Wiki 없음 · Discussions 있음(**65**개) |
| 별 · 포크 · 이슈 | ★ **5,687** · 포크 **385** · 구독자 **21** · `open_issues_count` **388** = **열린 이슈 298 + 열린 PR 90** · 누적 이슈 **1,054**(닫힘 756) · 누적 PR **1,388**(머지 1,175, 열림 90, 닫힘 미머지 123) · **공개 보안 권고 17건** — 2027-01-02 12:55 KST GitHub API·Search API 조회 |
| 릴리스 · 커밋 | 릴리스 **116개** · 태그 **118개** · 첫 릴리스 **`v0.1.0` 2026-02-02 01:39 KST** · 최신 **`v0.84.0` 2026-12-16 21:47 KST** · 직전 `v0.83.0` 2026-12-03 · `v0.82.0` 2026-11-14 · `v0.81.0` 2026-10-29 · `v0.80.0` 2026-10-13 · 릴리스 자산 10개(`.deb`·`.rpm`·tar.gz 5종·`SHA256SUMS.txt`) · `main` 커밋 **2,015개** · 브랜치 **18개** · 최신 `main` 커밋 **`d51bd46`**("chore(deps): bump the routine-rust group across 1 directory with 7 updates (#2478)", 2026-12-22 02:40 KST) · `pushed_at` 2026-12-31 22:18 KST(다른 브랜치 푸시 포함) |
| 기여자 | REST API 기여자 **115명**(봇 포함): `lukehinds` **904** · `SequeI` 278 · `dependabot[bot]` 239 · `panga` 62 · `kipz` 62 · `scp7` 46 · `andreaTP` 24 · `josephgimenez` 21 · `caiocdcs` 17 · `kurtisc` 17 · `erran` 12 · `connrg` 12 외 |
| 언어 · 라이선스 | **Rust 11,241,195 B(약 96.6%)** · Shell 307,408 B(2.6%) · Python 49,390 B(0.4%) · C 23,524 B(0.2%) · Makefile 6,533 B · Nix 4,146 B · Dockerfile 3,554 B, 합계 약 **11.64 MB** · **Apache-2.0**(`LICENSE` 11,351 B) · `SECURITY.md`(비공개 GitHub 보안 권고로 신고) · OpenSSF Best Practices 배지(프로젝트 13332) · CI(`ci.yml`·`release.yml`·`attest-release.yml`·`sign-instruction-files.yml` 등 15개 워크플로) |
| 소스 규모 | 워크스페이스 크레이트 **5개** + C 바인딩: `nono-cli` **201,229줄** · `nono-proxy` 51,469줄 · `nono`(라이브러리) 44,085줄 · `nono-host` 1,206줄 · `nono-test-support` 712줄, `crates/` 아래 `.rs` **291개 파일·298,701줄**(단위 테스트 포함) · 문서 `.mdx` **48개** · 통합 테스트 셸 스크립트 **26개** · NEP(제안서) **13개** · Rust edition 2024, 최소 Rust **1.95** |
| 요구 사양 | **Linux 커널 5.13+**(Landlock; 네트워크 필터는 **6.7+** ABI v4) · **macOS**(Seatbelt) · **Windows는 WSL2로만**(WSL2 커널 6.6, 기능 커버리지 84%로 문서화, 네이티브 Windows 미지원) · 루트 불필요 · **단일 바이너리**(v0.84.0 리눅스 x86_64 37,431,896 B) |
| 배포 방식 | `curl -fsSL https://nono.sh/install.sh \| sh` · Homebrew(`brew install nono`) · `.deb`·`.rpm`(COPR `always-further/nono`) · Nix(flake `#default`·`#prebuilt`, nixpkgs `nono`) · Arch AUR(`nono-ai-bin`) · 컨테이너 이미지 `ghcr.io/nolabs-ai/nono`(Cosign keyless 서명, non-root) · Kubernetes 매니페스트 `deploy/kubernetes/` · 팩 레지스트리 [registry.nono.sh](https://registry.nono.sh) |
| 만든 사람 | **Luke Hinds**([@lukehinds](https://github.com/lukehinds), Sigstore 창시자, nolabs, inc 공동 창업자·CEO) · 라이브러리는 Rust·Python FFI 바인딩 제공, 별도 [nono-py](https://github.com/nolabs-ai/nono-py) · 기여 안내: "AI 도구로 기여하는 것은 권장하지만 AI 생성 코드를 반드시 이해하고 검토할 것" |

> **숫자 이야기 1 — 11개월에 별 5,687개, 커밋 2,015개, 릴리스 116개**: 저장소는 2026-01-31에 만들어져 조회 시점까지 **336일**입니다. 하루 평균 별 **약 17개**, 커밋 **약 6개**, 릴리스는 **약 2.9일에 1개**(한 달 약 10.4개)꼴입니다. 포크/별 비율은 **6.8%**(385/5,687)로, 별만 누르는 사람보다 **직접 설치해 보는 사람**이 적지 않다는 뜻입니다. 최근 흐름을 보면 `v0.80.0`(10-13) → `v0.81.0`(10-29) → `v0.82.0`(11-14) → `v0.83.0`(12-03) → `v0.84.0`(12-16)로 **2~3주에 한 번** 안정 릴리스가 나오고 있고, 아직 1.0 전이라 README가 "1.0을 앞두고 API가 안정화 중"이라고 밝힙니다.

> **숫자 이야기 2 — `open_issues_count` 388은 이슈 298 + PR 90이다**: GitHub은 PR도 이슈로 셉니다. 나눠 세면 **열린 이슈 298개·열린 PR 90개**이고, 누적은 이슈 **1,054개**(닫힘 756) · PR **1,388개**(머지 1,175)입니다. 최근 열린 이슈를 보면 `#2516`(ChronoVM 원격 KVM microVM 백엔드 제안), `#2510`(Miri로 잡은 `send_fd_via_socket`의 UB), `#2508`(생성한 Seatbelt 프로필을 다시 읽는 테스트)처럼 **보안 경계 자체를 파고드는 제보**가 눈에 띕니다. 최근 열린 PR도 `SCM_RIGHTS` 제어 버퍼 정렬, 프록시 URL 세션 토큰 제거, 전역 글롭 탐색 깊이 제한처럼 **경계면의 작은 구멍을 막는 수정**이 다수입니다. 298개의 열린 이슈와 90개의 열린 PR은 **활발함**이자 **검토 적체**라는 양면을 보여 줍니다.

> **숫자 이야기 3 — 코드의 96.6%가 Rust, `crates/`만 298,701줄**: GitHub 언어 통계로 Rust가 11.24 MB(96.6%)이고, `crates/`의 `.rs` 291개 파일이 298,701줄입니다. 가장 큰 크레이트는 CLI(`nono-cli`, 201,229줄, 약 67%)이고, 네트워크 필터링·자격증명 프록시(`nono-proxy`, 51,469줄), 샌드박스 라이브러리(`nono`, 44,085줄), 게스트·호스트 분리 슈퍼바이저(`nono-host`, 1,206줄)가 뒤를 잇습니다. 문서 `.mdx` 48개, 통합 테스트 셸 스크립트 26개, 설계 제안 NEP 13개가 함께 있습니다. **CI는 `RUSTFLAGS=-Dwarnings`로 경고를 오류로 다루고** actionlint·ShellCheck·docs 검사·플랫폼별 테스트를 돌립니다.

> **숫자 이야기 4 — 기여자 115명, 소유자 1명이 커밋의 44.9%**: `lukehinds`가 2,015커밋 중 **904개**를 썼고, 2위 `SequeI` 278개, `dependabot[bot]` 239개가 뒤를 잇습니다. 사람 기여자만 추려도 100명이 넘고, Windows·macOS·Linux 경로를 나눠 다루는 PR이 꾸준히 올라옵니다. **보안 권고 17건**을 시간순으로 보면 `2026-05-17` D-Bus `systemd-run --user` 샌드박스 탈출(0.55.0 수정)부터 `2026-12-04` seccomp 통지 경합(0.83.0 수정, High)까지, **1.0 전 프로젝트가 자기 경계를 계속 뚫어 보며 고쳐 온 기록**이 그대로 남아 있습니다. 이 점은 이 글의 "주의사항"에서 다시 다룹니다.

## 프로젝트 소개 — "VM 경계"가 아니라 "권한 지갑"

nono의 문서는 스스로를 이렇게 규정합니다 — **"VM도, 마이크로VM도, 하이퍼바이저도, 별도의 게스트/호스트 격리 경계도 아니다. 호스트의 공유 커널과 사용자 컨텍스트 안에서 프로세스와 그 자손의 권한을 제한한다."** (`SECURITY.md` 원문). 즉 컨테이너나 VM이 **상자 전체를 둘러싸는** 보호라면, nono는 **상자 안의 파일·자격증명·프로세스 하나하나를 명시적 허가제로 바꾸는** 접근입니다.

문서의 핵심 원칙은 한 줄입니다 — **"Deny by default, allow explicitly."** 명령을 nono로 실행하면 **명시적으로 허가한 것만** 만질 수 있고, 나머지는 커널이 막습니다.

### nono가 지키는 6가지 (README)

| 영역 | 내용 |
| :--- | :--- |
| **도구(Tools)** | 도구마다 **별도의 임시 샌드박스**에서 실행하고, 파일·네트워크·환경변수·자격증명 권한을 명시적으로 부여. 어떤 명령이 어떤 도구를 부를 수 있는지도 정책으로 제한 |
| **자격증명(Credentials)** | API 키를 **에이전트 샌드박스 밖**에 두고, 로컬 리버스 프록시가 실시간으로 주입. 필요하면 특정 도구 하나에만 열어 주고, `phantom token`으로 승인된 도구에만 자격증명 사용을 묶음 |
| **네트워크(Network)** | 도메인 필터링과 HTTP 메서드·경로 단위 API 규칙으로 **어디에 연결해 무엇을 할 수 있는지** 제어 |
| **공급망·스킬 검증(Trust)** | 스킬·훅·지시문서의 출처와 무결성을 **Sigstore**로 검증. 신뢰하는 게시자를 정하고 서명 없는 파일·변조된 파일은 정책에 따라 거부 |
| **암호학적 감사(Audit)** | 에이전트 세션과 보안 결정을 **변조 탐지 가능한 기록**으로 남기고 무결성 검증·선택적 서명 제공 |
| **롤백·복구(Rollback)** | 에이전트가 파일을 잘못 고쳤을 때 변경을 검토하고 **검증된 스냅샷에서 되돌리기** |

README는 정책의 예로 이런 규칙을 듭니다 — **"`aws` CLI는 자격증명을 쓸 수 있지만 `curl`은 못 쓴다", "`gh`는 이슈·PR을 읽을 수 있지만 `org/foo`에만 쓸 수 있다", "`git`은 자기 정책 아래 `ssh`를 부를 수 있지만 에이전트가 직접 `ssh`를 부를 수는 없다"**. 정책이 에이전트의 손이 닿지 않는 곳(프로필 JSON)에 있으므로, 에이전트가 프롬프트로 "권한을 더 주세요"라고 설득해도 정책 자체는 바뀌지 않습니다.

### 무엇을 막고, 무엇을 막지 않는가

문서(`docs/cli/internals/overview.mdx`)가 정리한 보장과 한계는 다음과 같습니다.

**막는 것**

- **경로 탈출**: 허용 디렉터리 밖으로 `../`를 써도 커널이 거부
- **심볼릭 링크 탈출**: 허가 시점에 경로를 정규화해, 밖을 가리키는 링크를 만들어도 대상이 허용 경로 밖이면 거부
- **자격증명 탈취**: 부모 디렉터리를 허용해도 **민감 경로는 기본 차단** — `~/.ssh/` · `~/.aws/` · `~/.gnupg/` · `~/.kube/` · `~/.docker/` · `~/.npmrc` · `~/.netrc` · `~/.git-credentials` · 셸 히스토리 · 셸 설정 파일(`~/.bashrc`·`~/.zshrc`)
- **네트워크 유출**: 네트워크는 **기본 허용**이지만 `--block-net`으로 모두 끄거나 `--allow-domain`·`--credential`로 좁힘
- **권한 상승**: 샌드박스는 `exec()` **전에** 적용되고, 자식 프로세스가 모두 상속

**막지 않는 것 (문서가 직접 밝힌 한계)**

- **커널 취약점**: 커널 자체가 뚫리면 어떤 샌드박스든 탈출 가능
- **은닉 채널**: 타이밍·CPU 사용 같은 부채널은 막지 않음
- **자원 고갈**: Linux에서는 cgroup v2로 **메모리(`--memory`)·프로세스 수(`--max-processes`)** 상한을 걸 수 있지만 **CPU·디스크는 제한하지 않으며 macOS에는 해당 장치가 없음**
- **허용 경로 안의 데이터**: 디렉터리를 허용하면 그 안은 전부 만질 수 있음
- **TOCTOU 경합**: 경로 정규화와 샌드박스 적용 사이의 아주 작은 틈은 없애지 못함
- **`stat`·`access`는 가로채지 않음**: seccomp가 가로채는 시스템 콜은 `openat`/`openat2`뿐이라, 파일 존재·종류 같은 **파일시스템 구조는 훔쳐볼 수 있음**(에이전트 대상으로는 허용 가능한 트레이드오프라고 문서가 설명)

## 어떻게 동작하나 — 슈퍼바이저와 샌드박스, 그리고 정책

nono는 **감독자(supervisor)** 와 **샌드박스 자식(child)** 두 프로세스로 돕니다. `nono run`(기본)은 `fork()` 후 **자식만** 샌드박스를 적용하고, 부모는 샌드박스 밖에 남아 감사 기록·프록시·자격증명 주입·롤백 스냅샷·승인 처리를 맡습니다. `nono wrap`은 부모 없이 바로 `exec`하는 **직접 실행 모드**로 공격 표면은 작지만 감사·롤백·확장은 없습니다.

| 계층 | 하는 일 |
| :--- | :--- |
| **커널 강제** | Linux **Landlock LSM**(파일 접근, ABI v4부터 TCP bind/connect, v6부터 시그널·추상 유닉스 소켓 스코프) + **seccomp**(`openat`/`openat2`만 트랩해 승인·감사) / macOS **Seatbelt** |
| **정책** | 프로필 JSON — 파일시스템·네트워크·명령 정책·환경·자격증명·리소스 한도. 내장 프로필 9개, 정책 그룹 33개 |
| **감독자** | 감사 기록, 네트워크 프록시, 자격증명 주입, 승인, 롤백 스냅샷, (Linux) 승인된 파일 디스크립터 주입 |
| **도구 샌드박스** | 프로필이 지정한 명령은 **호출마다 새 샌드박스**에서 실행. `can_use`·`from`으로 명령 간 호출 사슬을 정책화 |
| **부가 계층** | `--isolate`(선택적 리눅스 네임스페이스), cgroup v2 리소스 한도, Sigstore 서명 검증, Merkle 감사 원장, SHA-256 콘텐츠 주소 스냅샷 |

### 1) 파일시스템 — 허가의 단위는 경로다

`--allow <DIR>`(읽기+쓰기) · `--read <DIR>`(읽기) · `--write <DIR>`(쓰기) · `--allow-file`/`--read-file`/`--write-file`(파일 하나)로 허가를 줍니다. 문서에 따르면 Landlock 규칙은 **경로가 아니라 규칙을 적용할 때 열린 아이노드에 묶입니다**. 그래서 파일 하나짜리 허가(`--read-file`)는 샌드박스 밖에서 원자적 교체(임시 파일 쓰고 `rename`)가 일어나면 새 아이노드에 규칙이 없어 `EACCES`가 납니다. `nono why`는 이 상태를 `stale_file_grant`로 알려 줍니다. **디렉터리 허가는 걸린 파일에 전부 적용**되고, 새로 만든 파일도 포함합니다.

Landlock ABI에 따라 쓸 수 있는 기능이 달라집니다 — v1(5.13+) 기본 파일 접근, v2(5.19+) `REFER`(디렉터리 간 rename·링크), v3(6.2+) `TRUNCATE`, **v4(6.7+) TCP `bind`·`connect` 필터**, v5(6.10+) `IOCTL_DEV`, v6(6.12+) 시그널·추상 유닉스 소켓 스코프. **네트워크 필터링은 커널 6.7+가 필요**하고, 그 아래 커널에서는 nono가 경고합니다.

### 2) 네트워크 — 기본은 열림, 필요하면 프록시로 좁힌다

기본값은 **네트워크 허용**입니다. 그래서 "안전하게 쓰려면" 다음 중 하나를 명시해야 합니다.

- `--block-net`: 커널 정적 필터로 **모든 아웃바운드 차단**(프록시를 띄우지 않음)
- `--allow-domain api.openai.com`: **도메인 허용 목록** — 감독자 안의 HTTP 프록시를 거치고 나머지는 차단
- `--allow-domain https://github.com/org/**`: **URL 경로 글롭**으로 특정 엔드포인트만
- `--credential openai`: 자격증명 프록시와 함께 **API 키를 대신 붙임**
- `--deny-domain`, `--allow-endpoint SERVICE:METHOD:PATH`, `--upstream-proxy`, `--listen-port`, `--open-port`, `--allow-connect-port`

프록시는 앱 안에만 존재하는 게 아니라 **`nono proxy`로 단독 실행**도 가능합니다. 컨테이너나 마이크로VM처럼 nono 바깥의 워크로드를 도메인 필터링·자격증명 주입 프록시에 붙일 수 있습니다.

### 3) 자격증명 — 샌드박스 밖에서 대신 붙여 주는 두 가지 방법

- **프록시 주입(`--credential`, 권장)**: 에이전트는 `http://127.0.0.1:<포트>/openai/v1/chat/completions` 같은 **평문 HTTP로 로컬 프록시**에 요청하고, 프록시가 서비스 접두사를 떼고 **실제 키를 헤더에 붙여 TLS로 업스트림**에 전달합니다. 키는 샌드박스 안에 **환경변수로도 들어가지 않습니다**.
- **환경변수 주입(`--env-credential`)**: 시스템 키체인(또는 1Password·Bitwarden·Apple Passwords·파일·환경변수)에서 읽어 샌드박스 적용 **전에** 환경변수로 넣습니다. 간단하지만 **프로세스 환경에 보입니다**.

프록시 자격증명은 기존 자격증명 위에 `phantom token`으로 감싸 **승인된 도구·엔드포인트에만** 쓰이게 할 수 있습니다(`--allow-endpoint`).

### 4) 도구 샌드박스와 명령 정책 — "호출 하나"가 권한 경계다

nono의 독특한 부분입니다. 에이전트 세션과 **명령 호출을 분리**해서, 프로필에 지정된 명령(`git`, `kubectl`, `curl` 등)은 **호출할 때마다 새 샌드박스**를 만들고 여기에만 그 명령용 파일시스템·네트워크·환경·자격증명·인자·출력·리소스 권한을 줍니다. 이 새 샌드박스는 세션의 `--allow`나 CWD 권한, 자격증명 경로를 **상속하지 않습니다**. 한 명령이 다른 명령을 부르면 다시 브로커(감독자)를 거쳐 별도 정책을 받습니다. 문서의 정리로는 **"빌드 도구와 배포 도구가 같은 에이전트가 불렀다는 이유만으로 같은 권한을 공유할 필요가 없다"** 는 것입니다.

### 5) 공급망·스킬 서명 — Sigstore로 지시문서를 검증한다

`trust-policy.json`에 **검증할 파일 패턴(`includes`)** 과 **신뢰하는 게시자 공개키(`publishers`)** 를 적어 두면, 샌드박스 시작 시 nono가 해당 파일을 찾아 서명을 검증하고 **서명 없거나 변조된 파일을 거부**합니다. 키는 `nono trust keygen`으로 ECDSA P-256을 만들고(시스템 키체인, 없으면 `--keyref file://`), `nono trust init` → `nono trust sign` → `nono trust verify` 순서로 씁니다. 선택적(keyless)으로 **Fulcio·Rekor**를 쓰는 Sigstore 서명도 지원합니다.

### 6) 감사·롤백 — 기록은 슈퍼바이저가, 되돌리기는 스냅샷으로

- **감사**: `nono run` 세션은 **기본으로 기록**됩니다. 슈퍼바이저가 명령·이벤트·선택적 파일시스템 변경·네트워크 이벤트를 남기고, 세션 단위로 **Merkle 무결성 구조**를 씌웁니다. `--audit-sign-key`를 주면 세션 Merkle 루트를 키 있는 DSSE/in-toto 증명으로 서명합니다. `nono audit list`·`show`·`verify`로 조회·검증합니다.
- **롤백**: `--rollback`을 주면 실행 전 기준선 스냅샷과 종료 후 스냅샷을 떠서 **변경 diff를 보여 주고** 수정·삭제된 파일을 복원합니다. 저장소는 **SHA-256 콘텐츠 주소 저장 + Merkle 트리 무결성**을 쓰고 기본 위치는 `$XDG_STATE_HOME/nono/rollbacks/`입니다.

문서는 감사의 한계도 솔직하게 적습니다 — 슈퍼바이저는 신뢰 대상이므로 감사 기록의 정직성은 슈퍼바이저에 달려 있고, 원장은 **호스트 로컬 상태**라 외부 앵커링·타임스탬프는 아직 없는 "미래 작업"입니다. 명령 인자의 비밀 마스킹도 **완전한 비밀 탐지기가 아니라 보수적 목록**입니다.

### 7) 선택적 강화 — 네임스페이스·리소스 한도·세션 관리

- `--isolate net,loopback,ipc,uts,mounts`: **기본 꺼짐**인 리눅스 네임스페이스 격리(NEP-0004). 마운트 격리는 `$XDG_RUNTIME_DIR`·D-Bus 시스템 버스·컨테이너 런타임 소켓을 가리고 비공개 `/tmp`를 줍니다.
- `--memory 512M`·`--max-processes N`: cgroup v2로 **프로세스 트리 전체**에 상한.
- `nono ps`·`attach`·`detach`·`stop`·`inspect`·`logs`·`replay`·`transcript`: PTY 기반 세션을 **detach해도 계속 돌리고** 나중에 붙거나 녹화를 재생.
- `--sandbox-policy auto|landlock|external`: Linux 강제 방식 선택. `external`은 TCP 이그레스만 iptables·systemd 등에 맡기고 파일·프로세스는 Landlock으로 계속 강제.

## 실측 — 공식 v0.84.0 바이너리로 직접 해 본 것

### 0) 환경과 확인 방법

이 환경에는 Rust(`cargo`)·Docker·Node.js가 없어 소스 빌드는 하지 않았습니다. 대신 GitHub 릴리스의 공식 에셋 **`nono-v0.84.0-x86_64-unknown-linux-gnu.tar.gz`(15,065,041 B)** 를 내려받아 압축을 풀고 **`nono` 바이너리(37,431,896 B)** 를 직접 실행했습니다. 환경은 **Linux 커널 6.12.123-guest-1.2 x86_64** 컨테이너입니다.

`./nono --version` → **`nono 0.84.0`**. `./nono --help`에는 명령이 이렇게 나옵니다 — `setup` · `run` · `shell` · `wrap` · `why` · `proxy` · `ps` · `stop` · `detach` · `attach` · `logs` · `inspect` · `replay` · `transcript` · `session` · `rollback` · `trust` · `platform` · `remote` · `audit` · `pull` · `remove` · `update` · `outdated` · `pin` · `unpin` · `search` · `list` · `profile`(`policy`는 deprecated) · `completion`.

### 1) 이 환경에서는 커널 샌드박스를 실행하지 못했다 — Landlock `ENOSYS`

먼저 `nono setup --check-only`를 돌렸습니다.

- `nono binary found` · `Version: 0.84.0` · `Platform: Linux (Landlock sandbox)` · `Kernel version: 6.12.123-guest-1.2`
- 그리고 곧바로 **`nono: Setup error: Landlock is not available: Sandbox initialization failed: No supported Landlock ABI detected (kernel ABI version query failed)`**

왜인지 확인하려고 Python `ctypes`로 Landlock의 ABI 조회 시스템 콜(`landlock_create_ruleset`, x86_64 번호 444, `LANDLOCK_CREATE_RULESET_VERSION=1`)을 직접 불러 봤습니다. 결과는 **`-1`, `errno 38 (Function not implemented)`** 였고, `/sys/kernel/security/lsm`도 없었으며, 현재 프로세스는 seccomp 모드 2였습니다. 즉 **커널은 6.12지만 이 작업 환경의 seccomp 필터가 Landlock 시스템 콜 자체를 막고 있어**, ABI를 조회할 수 없었습니다.

그래서 실제 격리 실행은 이렇게 끝났습니다.

- `nono run --block-net -- /bin/echo hello-nono`: 기능 요약에 **`net outbound blocked`**, **`+ 34 system/group paths`** 를 출력한 뒤 **`nono: Sandbox initialization failed: Landlock not available...`** 로 종료. **명령은 실행되지 않았습니다** — 문서가 말한 **fail-closed**(초기화 실패 시 비제한으로 실행하지 않고 멈춤)가 동작하는 모습입니다.
- `nono run --dry-run --block-net --read <데이터 폴더> -- /bin/echo hi`: **`r <데이터 폴더> (dir)`** · `+ 34 system/group paths` · `net outbound blocked`를 미리 보여 준 뒤 같은 Landlock 오류로 멈췄습니다.
- `nono run --dry-run --profile nolabs-ai/pi -- pi`: **`Skipping pack verification on --dry-run (1 pack(s)); a real run verifies them`** 안내와 함께 `r+w $HOME/.pi`, `r+w $NONO_CONFIG/profile-drafts`, `r $NONO_PACKAGES`, `r $NONO_CONFIG/profiles`, `+ 34 system/group paths`, `net proxy`를 보여 주고 같은 오류로 멈췄습니다.

정리하면 **"무엇을 허용할지 미리 보여 주는 기능(기능 요약·`--dry-run`)과 정책 판정(`why`)은 이 환경에서도 그대로 동작했고, 실제 커널 강제 집행은 이 환경에서 측정하지 못했습니다"** 가 됩니다.

### 2) `nono why` — 정책 판정은 그대로 동작한다

`nono why`는 "이 경로·호스트·스코프·명령이 허용될지 거부될지"를 샌드박스 없이 계산해 줍니다. 실제 출력은 이랬습니다.

| 질의 | 결과 | 근거·메시지 |
| :--- | :--- | :--- |
| `--path /etc/passwd --op read` | **DENIED** | `path_not_granted` — "Path is not covered by any capability: /etc/passwd" · 제안 `--read /etc` |
| `--allow <데이터 폴더> --path <데이터 폴더>/ok.txt --op readwrite` | **ALLOWED** | `granted_path` — Granted by `<데이터 폴더>`, Access `read+write`, Source `user` |
| `--read <데이터 폴더> --path <데이터 폴더>/ok.txt --op write` | **DENIED** | `insufficient_access` — "…grants read access from user but write was requested" · 제안 `--write-file` |
| `--profile default --path $HOME/.ssh/id_rsa --op read` | **DENIED** | `filesystem_deny` — "Path is covered by filesystem.deny rule: …/.ssh" · Policy `filesystem.deny` |
| `--block-net --host github.com` | **DENIED** | `network_blocked` — "Network access is fully blocked. Connection to github.com:443 would be denied." · 제안 `--allow-domain github.com` |
| `--allow-domain github.com --host github.com` | **ALLOWED** | `proxy_allowed` — "Connection to github.com:443 would be allowed via proxy" · Source `domain allowlist` |
| `--profile nolabs-ai/pi --host github.com` | **ALLOWED** | `network_allowed` — 직접 연결 허용(이 팩 프로필은 프록시가 아니라 직접 네트워크를 허용) |
| `--command "rm -rf /"` / `--profile nolabs-ai/pi --command rm` | **DENIED** | `command_policy_unavailable` — "Command-policy queries require a profile context. Re-run with `--profile <name>`." |

마지막 줄이 흥미롭습니다. **명령 정책 질의는 프로필 컨텍스트가 필요하다고 하면서, `--profile nolabs-ai/pi`를 줘도 같은 메시지**가 나왔습니다. 이 빌드에서 `why --command`의 명령 정책 조회는 확인하지 못했고(미실측), 명령 정책 자체는 문서(`tool-sandbox.mdx`)와 프로필 스키마로만 확인했습니다.

### 3) 프로필 — 9개 기본 프로필·33개 그룹, 만들고 검증하고 비교

- `nono profile list`: 내장 프로필 **9개** — `default`(보수적 기본), `bun-dev`, `go-dev`, `java-dev`, `linux-host-compat`, `mise-dev`, `node-dev`, `python-dev`, `rust-dev`.
- `nono profile groups`: 정책 그룹 **33개** — `deny_credentials`·`deny_keychains_linux`·`deny_browser_data_linux`·`deny_shell_history`·`deny_shell_configs`·`dangerous_commands`·`dangerous_commands_linux`·`system_read_linux_core`·`system_write_linux`·`user_tools`·`unlink_protection`·`node_runtime`·`python_runtime`·`rust_runtime`·`go_runtime`·`java_runtime`·`bun_runtime`·`nix_runtime`·`git_config`·`linux_sysfs_read`·`user_caches_linux` 등.
- `nono profile init demo-agent --extends default`: `~/.config/nono/profiles/demo-agent.json` 생성. 내용은 `extends: default`, `meta.name: demo-agent`, `groups.include: []`, `workdir.access: readwrite`, `filesystem.allow/read: []`의 최소 골격.
- `nono profile validate demo-agent`: **`[ok] JSON syntax valid`** · **`[ok] All 18 group references valid`** · **`Result: valid`**.
- `nono profile show default`: 위 그룹 중 `deny_credentials`·`deny_keychains_*`·`deny_browser_data_*`·`deny_macos_private`·`deny_shell_history`·`deny_shell_configs`·`system_read_*`·`system_write_*`·`user_tools`·`homebrew_*`·`dangerous_commands*`를 포함하고 **Signal mode: Isolated**.
- `nono profile diff default nolabs-ai/pi`: 팩 프로필이 기본 프로필에 더하는 것을 나열 — 그룹 `git_config`·`linux_sysfs_read`·`nix_runtime`·`node_runtime`·`python_runtime`·`rust_runtime`·`unlink_protection`·`user_caches_linux`, 파일시스템 `allow $HOME/.pi`·`$NONO_CONFIG/profile-drafts`, `read $HOME/.agents/skills`·`$HOME/.nvm/`·`$NONO_CONFIG/profiles`·`$NONO_PACKAGES`, `Workdir ReadWrite`, 롤백 제외 `node_modules`·`.next`·`__pycache__`·`target`·`.pi`·`*.tmp.[0-9]*.[0-9]*`, Open URLs `localhost`·`https://auth.openai.com`.

### 4) 레지스트리 검색과 서명된 팩 설치

- `nono search pi` → **`nolabs-ai/pi`**(Official Pi coding agent Package) · `nolabs-ai/omp` · `always-further/pi`. `nono search claude` → `nolabs-ai/claude`·`always-further/claude`·`nolabs-ai/claude-autoresearch`·`hackebrot/claude-hardened`. `nono search codex` → `nolabs-ai/codex`·`always-further/codex`.
- `nono pull nolabs-ai/pi`: 파일 8개를 받고 **`✓ nolabs-ai/pi 0.2.2`** 설치 완료 — `~/.config/nono/packages/nolabs-ai/pi`, 아티팩트 7개. `nono list --installed` → `nolabs-ai/pi 0.2.2 2027-01-02 12:52`(`nono list`만 쓰면 "only `nono list --installed` is currently supported" 오류).
- 설치 후 남는 **`~/.config/nono/packages/lockfile.json`** 을 열어 보니 `lockfile_version 4`, `registry https://registry.nono.sh`, 그리고 **`provenance`** 에 이렇게 적혀 있었습니다 — `signer_identity: https://github.com/nolabs-ai/nono-packs/.github/workflows/publish-pi.yml@refs/tags/pi-v0.2.2` · `repository: nolabs-ai/nono-packs` · `workflow: .github/workflows/publish-pi.yml` · `ref: refs/tags/pi-v0.2.2` · **`rekor_log_index: 2792820591`** · `signed_at: 2026-09-11T11:22:51Z`. 아티팩트마다 SHA-256 해시가 붙고, 팩 디렉터리에 `.nono-trust.bundle`이 함께 설치됐습니다. 즉 **"누가(저장소·워크플로)·어떤 태그에서·Rekor 몇 번째 항목으로 서명했는지"** 가 함께 남습니다.
- `nono profile show nolabs-ai/pi`: `extends default`, 보안 그룹 25개, `Signal mode: Isolated`, `Capability elevation: disabled`, 허용 `$HOME/.pi`·`$NONO_CONFIG/profile-drafts`, 읽기 `$HOME/.nvm/`·`$HOME/.agents/skills`·`$NONO_PACKAGES`·`$NONO_CONFIG/profiles`, `Workdir: ReadWrite`, 롤백 제외 목록, Open URLs `localhost`와 `https://auth.openai.com`. 팩의 `profiles/pi.json`에는 OpenAI·Anthropic·Gemini·GitHub·GitLab 등 제공자별 **자격증명 프록시 라우트**(`custom_credentials`)도 들어 있었습니다.

### 5) 오프라인 신뢰 서명 — 서명·검증·변조 탐지

- `nono trust keygen`(기본: 시스템 키체인)은 이 환경에 Secret Service/D-Bus가 없어 **`Failed to access system keystore: … No default store has been set`** 으로 실패했습니다. 문서가 안내하는 대로 **`--keyref file:///…/key.pem`** 을 주자 **`Signing key generated successfully`** — `Algorithm: ECDSA P-256 (SHA-256)`, `Fingerprint: a809d86176ac2d88bd0f8c9b8e5b0fb102880643de571f02512aac4fa3705072`.
- `nono trust init --force --include SKILLS.md --keyref file:///…/key.pem` → `trust-policy.json` 생성(`includes: ["SKILLS.md"]`, `publishers`에 공개키(base64 DER), `enforcement: "deny"`).
- `nono trust sign SKILLS.md --keyref file:///…/key.pem` → **`SIGNED …/SKILLS.md -> …/SKILLS.md.bundle`**(번들 960 B).
- `nono trust verify SKILLS.md` → **`VERIFIED …/SKILLS.md · Signer: file:///…/key.pem (keyed)`**. 다만 `trust-policy.json`에 `.bundle` 사이드카가 없고 사용자 수준 정책이 없다는 **경고 2줄**이 함께 나왔습니다(정책 파일 자체를 `trust sign-policy`로 서명하라는 안내).
- **변조 시험**: `SKILLS.md` 끝에 한 줄을 덧붙이고 다시 검증하자 **`FAILED … Reason: bundle digest does not match file content`** · `Verified 0, failed 1.` — 파일 한 줄 변경을 정확히 잡아냈습니다. `nono trust list`도 `FAILED`로 표시했습니다.

### 6) 세션·감사는 비어 있다

`nono audit list` → `No sessions found matching filters.`, `nono ps` → `No running or detached sessions.` — 샌드박스 세션 자체를 띄우지 못했으니 당연한 결과입니다. 감사 기록·무결성 검증(`audit verify`)·롤백·세션 녹화는 **미실측**입니다.

### 미실측 범위 — 이 글에서 직접 확인하지 못한 것

- **커널 강제 격리 집행**: `nono run`·`wrap`·`shell`의 실제 파일 접근 거부(`EACCES`), 경로 탈출·심볼릭 링크 차단, 네트워크 커널 차단. 이 환경의 seccomp가 Landlock 시스템 콜을 `ENOSYS`로 막아 초기화 단계에서 멈췄습니다(커널 6.12지만 Landlock 사용 불가).
- **프록시·자격증명 주입**: 도메인 필터링, `--credential` 프록시 주입, `nono proxy` 단독 서버, TLS 가로채기, OAuth 캡처.
- **도구 샌드박스·명령 정책**: `can_use`/`from` 사슬 실행과 `why --command` 판정(위 참고).
- **감사·롤백·세션 관리**: Merkle 원장 생성, `audit verify`, `--audit-sign-key` 서명, `--rollback` 스냅샷·복원, `ps`/`attach`/`replay`.
- **플랫폼 차이**: macOS Seatbelt, WSL2, 네임스페이스 격리(`--isolate`), cgroup v2 메모리·프로세스 한도.
- **배포 경로**: Docker 이미지(`ghcr.io/nolabs-ai/nono`)·Kubernetes 매니페스트·소스 빌드(Rust 1.95 필요, 이 환경에 `cargo` 없음).
- **시스템 키체인 키 생성**: Linux Secret Service가 없는 환경이라 파일 키(`file://`)로 대체.
- **수치는 스냅샷**: 별·포크·이슈·PR 수는 2027-01-02 12:55 KST 조회 값이며 몇 시간 뒤에도 달라집니다.

## 어떻게 쓰는지 (설치부터 운영까지)

### 1) 설치

```bash
# 원라인 스크립트 (README)
curl -fsSL https://nono.sh/install.sh | sh

# macOS / Linux (Homebrew)
brew install nono

# Debian / Ubuntu (GitHub Releases의 .deb)
sudo dpkg -i nono-cli_0.84.0_amd64.deb

# Fedora 계열 (COPR)
sudo dnf copr enable always-further/nono && sudo dnf install nono-cli

# Nix (소스 빌드 / 공식 바이너리)
nix run github:nolabs-ai/nono
nix run github:nolabs-ai/nono#prebuilt

# Arch (AUR, 공식 릴리스 추적·SHA256 검증)
yay -S nono-ai-bin
```

Windows는 **WSL2 안에서** Linux 설치 방법을 그대로 씁니다(WSL2 커널 6.6에 Landlock이 켜져 있고, 기능 커버리지는 84%로 문서화). 네이티브 Windows는 아직 지원하지 않습니다(Windows 백엔드 NEP-0005는 초안 단계).

### 2) 30초 안에 시작하기 (README의 Quickstart)

```bash
nono search pi                       # 레지스트리에서 에이전트 팩 찾기
nono pull nolabs-ai/pi               # 서명 검증 후 설치
nono run --profile nolabs-ai/pi -- pi
```

`nono run`은 샌드박스를 적용하기 전에 **정확한 파일시스템·네트워크·자격증명 접근 범위**를 보여 줍니다. 처음부터 프로필 없이 손으로 좁히고 싶다면 이렇게 씁니다.

```bash
# 현재 디렉터리만 읽고 쓰기, 네트워크는 모두 차단
nono run --allow-cwd --block-net -- my-agent

# 현재 디렉터리 허용 + OpenAI 도메인만 허용(프록시 경유)
nono run --allow-cwd --allow-domain api.openai.com -- my-agent

# OpenAI 키를 샌드박스에 넣지 않고 프록시로 주입
nono run --allow-cwd --credential openai -- my-agent

# 변경을 되돌릴 수 있게 스냅샷과 함께
nono run --rollback --profile nolabs-ai/claude -- claude
```

### 3) 내 프로필 만들기

```bash
nono profile init pi-local --extends nolabs-ai/pi   # 팩을 상속한 내 프로필 생성
nono profile validate pi-local                      # 문법·그룹 검증
nono profile show pi-local                          # 최종 해석 결과 확인
nono profile diff default pi-local                  # 기본 프로필과 비교
nono run --profile pi-local -- pi                   # 실행
```

프로필은 **합성 가능한 JSON**입니다. 파일시스템 허가, 네트워크 도메인, 자격증명 라우트, 명령 정책, 리소스 한도, 롤백 제외 패턴을 문서로 검토한 뒤 팀에 공유하거나 레지스트리에 게시할 수 있습니다. 편집기 자동완성용 스키마는 `nono profile schema`로 뽑습니다.

### 4) 주요 플래그·환경 변수 (v0.84.0 `--help` 기준)

| 구분 | 주요 항목 | 뜻 |
| :--- | :--- | :--- |
| 파일시스템 | `--allow`·`--read`·`--write` `<DIR>`, `--allow-file`·`--read-file`·`--write-file` `<FILE>`, `--allow-cwd` | 디렉터리·파일 단위 허가. `--bypass-protection <PATH>`는 기본 차단 규칙을 덮어쓸 때만 |
| 네트워크 | `--block-net`, `--allow-domain <DOMAIN_OR_URL>`, `--deny-domain`, `--network-profile`, `--listen-port`, `--open-port`, `--allow-connect-port`, `--upstream-proxy` | 기본은 허용. 차단·도메인 허용 목록·포트·상위 프록시 |
| 자격증명 | `--credential <SERVICE>`, `--allow-endpoint SERVICE:METHOD:PATH`, `--env-credential`, `--env-credential-map` | 프록시 주입(권장) 또는 환경변수 주입 |
| 정책 | `--profile <NAME_OR_PATH>`, `--extends <PROFILE>`, `--config <FILE>`, `--sandbox-policy auto\|landlock\|external` | 프로필·상속·해석된 능력 명세·Linux 강제 방식 |
| 격리 강화 | `--isolate net,loopback,ipc,uts,mounts`, `--memory <SIZE>`, `--max-processes <COUNT>`, `--allow-gpu` | 선택적 네임스페이스·cgroup 한도·GPU |
| 감사·복구 | `--rollback`, `--no-rollback`, `--rollback-exclude`, `--no-audit`, `--audit-integrity`, `--audit-sign-key`, `--record` | 스냅샷·감사 기록·서명·세션 녹화 |
| 세션 | `--detached`, `--name <NAME>`, `--host <URL>`(vsock) | 백그라운드 실행·이름·마이크로VM 호스트 감독자 |
| 기타 | `--dry-run`, `--trust-override`, `--strict-broker-path`, `--silent`, `--theme` | 미리 보기·신뢰 검사 우회·PATH 충돌 시 중단 |
| 환경 변수 | `NONO_PROFILE`, `NONO_ALLOW`, `NONO_BLOCK_NET`, `NONO_ALLOW_DOMAIN`, `NONO_NETWORK_PROFILE`, `NONO_CREDENTIAL`, `NONO_PROXY_PASS`, `NONO_THEME`, `NONO_LOG_FILE` | 플래그에 대응하는 환경 변수 |

주의: `--allow-command`·`--block-command`는 **더 이상 자식 프로세스까지 강제하지 않는 deprecated** 표면입니다(`--help`에 "not child-process enforced"라고 명시). 명령 제한은 프로필의 `command_policies`(도구 샌드박스)로 해야 합니다.

### 5) 컨테이너·쿠버네티스·CI

- 공식 이미지 **`ghcr.io/nolabs-ai/nono`**(`linux/amd64`·`linux/arm64`), non-root 사용자, 작업 디렉터리 `/work`, 릴리스 이미지는 **Cosign keyless 서명**이라 `cosign verify`로 신원을 확인할 수 있습니다.
- `deploy/kubernetes/`에 네임스페이스·시크릿·에이전트 파드·스모크 테스트 잡 매니페스트가 있습니다.
- `docker/`에 `Dockerfile`·`Dockerfile-CI`·`Dockerfile-headless`·`Dockerfile.chainguard`·musl 변형이 있습니다.
- CI에서는 `--block-net`·`--dry-run`·`--no-audit`·`--audit-sign-key` 조합으로 빌드·테스트 단계의 권한을 좁히고 결과를 서명 증명으로 남기는 식으로 씁니다. 다만 **이 글에서는 이미지 빌드·실행을 실측하지 않았습니다**.

## 기존 보안 도구와 비교

이 블로그에서 다룬 AI 에이전트 보안 도구들과 나란히 놓으면 nono의 자리가 또렷해집니다.

| 프로젝트(글) | 무엇을 하는가 | nono와의 관계 |
| :--- | :--- | :--- |
| **nolabs-ai/nono**(이 글, 53편) | AI 에이전트와 그 도구·자격증명·네트워크·스킬을 **커널(Landlock·Seatbelt)로 가두는 런타임 샌드박스** | 오픈소스 · ★ 5,687 · v0.84.0 · Rust · Apache-2.0 |
| [pydantic/monty](/pydantic-monty-rust-python-sandbox/) (49편) | AI가 쓴 **파이썬 코드 한 조각**을 인터프리터 수준에서 격리(파일·네트워크·환경변수가 아예 없음) | 같은 "에이전트를 안전하게"이지만 monty는 **언어 수준 코드 격리**, nono는 **에이전트 프로세스와 도구 전체의 OS 권한 경계**입니다. 둘을 같이 쓸 수 있습니다 |
| [colombo-77/Trapman](/colombo-77-trapman-ai-honeypot-maze/) (52편) | AI **공격 에이전트**를 가짜 기업의 끝없는 허니팟 미로에 붙잡아 두는 타르핏 | Trapman이 **공격자**의 시간·토큰을 태우는 미끼라면, nono는 **내 에이전트**의 손을 묶는 안전벨트입니다. 방향이 정반대입니다 |
| [NVIDIA/SkillSpector](/nvidia-skillspector-agent-skill-scanner/) (42편) | 설치 **전에** AI 에이전트 스킬을 정적 분석(패턴·AST·LLM)으로 검사 | SkillSpector가 "설치 전 검사"라면 nono는 **실행 중 강제** + **Sigstore 서명 검증**(trust)입니다. 겹치는 부분은 스킬·지시문서의 공급망 보안입니다 |
| [t8y2/motty](/t8y2-motty-go-ssh-mcp-client/) (51편) | MCP로 외부 에이전트에게 **서버 터미널**을 열어 주는 Go 데스크톱 클라이언트 | 터미널을 열어 주는 도구(motty) 옆에, **그 터미널이 만질 수 있는 범위를 정하는** 도구(nono)를 함께 두면 좋습니다 |
| [Stop-Artex-Against](/stop-artex-against-agentic-defense/) (12편) | AI 공격 에이전트(ARTEX 등)에 맞서는 **방어 템플릿·룰 묶음** | Stop-Artex-Against가 내 자산에 들어온 공격을 탐지·차단하는 룰이라면, nono는 **애초에 에이전트가 만질 수 있는 자산을 줄이는** 예방 계층입니다 |
| [KeygraphHQ/shannon](/keygraphhq-shannon-ai-pentester/) (50편)·[usestrix/strix](/usestrix-strix-ai-pentest/) (40편) | 소스 코드를 읽고 실제 익스플로잇으로 증명하는 자율 AI 펜테스터 | 자율 공격 에이전트를 **내가 돌릴 때** nono의 프로필·네트워크 허용 목록이 사고 범위를 좁혀 줍니다 |

### monty와의 차이 — "코드"를 격리하느냐 "프로세스"를 격리하느냐

monty는 파이썬 인터프리터가 파일·네트워크·환경변수 연산을 **아예 구현하지 않아** 호스트에 닿는 통로가 옵트인 3개뿐입니다. 코드 실행 한 번에 1ms 수준입니다. nono는 반대로 **진짜 OS 프로세스**를 띄우고, Landlock·Seatbelt로 **"이 프로세스와 자식이 만질 수 있는 경로·호스트·명령"** 을 커널이 거부하게 합니다. 셸 명령·컴파일러·git·브라우저 자동화처럼 **파이썬 인터프리터 밖의 일**을 하는 에이전트에는 nono가, 모델이 쓴 짧은 파이썬 코드를 서버에서 대량으로 돌리는 곳에는 monty가 맞습니다.

### SkillSpector와의 차이 — "검사"와 "집행"

SkillSpector는 스킬 폴더를 **실행하지 않고** 위험 패턴을 찾는 스캐너입니다. nono의 `trust`는 스캔이 아니라 **서명·변조 검증**이고, `tool-sandbox`는 **실행 시점의 권한 집행**입니다. "스킬이 위험한가"를 SkillSpector로 미리 보고, "서명된 스킬만 쓰고 실행 중 권한은 minimum으로"를 nono로 강제하는 식으로 겹쳐 쓸 수 있습니다.

## 이 블로그의 다른 글과 연결

- [pydantic/monty](/pydantic-monty-rust-python-sandbox/): AI가 쓴 파이썬 코드를 언어 수준에서 격리하는 Rust 샌드박스. "언어 격리 vs 커널 격리" 비교 상대로 먼저 읽으면 좋습니다.
- [colombo-77/Trapman](/colombo-77-trapman-ai-honeypot-maze/): AI 공격 에이전트를 가짜 기업 네트워크에 가두는 허니팟. **공격자**를 속이는 쪽과 **내 에이전트**를 묶는 쪽의 대비.
- [NVIDIA/SkillSpector](/nvidia-skillspector-agent-skill-scanner/): 설치 전 스킬 정적 검사. nono의 Sigstore 신뢰 검증과 함께 보면 "스킬 공급망 보안"의 두 축이 보입니다.
- [t8y2/motty](/t8y2-motty-go-ssh-mcp-client/): MCP로 터미널을 여는 Go 클라이언트. nono의 도구 샌드박스·MCP 관련 주제와 이어집니다.
- [Stop-Artex-Against](/stop-artex-against-agentic-defense/): 에이전틱 공격에 맞선 오픈 방어 키트. 예방(nono)과 탐지(Stop-Artex-Against)의 조합.
- [KeygraphHQ/shannon](/keygraphhq-shannon-ai-pentester/)·[usestrix/strix](/usestrix-strix-ai-pentest/): 자율 AI 공격 에이전트. 이런 에이전트를 돌릴 때의 권한 최소화에 nono를 씁니다.
- [오픈소스 추천 카테고리](/category/github-picks/): 지금까지 다룬 오픈소스 53편.

## 보안 · 운영 시 꼭 챙길 주의사항

### 1. 커널 경계이지 VM이 아니다 — "심층 방어의 한 겹"으로 읽어라

- nono 문서는 스스로 **"VM도 하이퍼바이저도 아니다. 공유 커널 위에서 프로세스와 자손의 권한을 제한한다"** 고 못 박습니다. 커널 취약점·은닉 채널·TOCTOU는 막지 못하고, `stat`·`access`는 가로채지 않아 **파일 존재·종류 같은 구조는 들여다볼 수 있습니다**(문서가 명시).
- 컨테이너·마이크로VM·별도 계정과 **겹쳐 쓰는 심층 방어**가 문서의 권장입니다. nono의 컨테이너 문서도 `--read-only`·`--cap-drop ALL`·`no-new-privileges`·비루트 사용자를 함께 권합니다.
- **자원 고갈**은 Linux에서 cgroup v2 `--memory`·`--max-processes`로만 부분적으로 막고, CPU·디스크는 막지 않습니다. macOS에는 해당 한도 장치가 없습니다.

### 2. 기본값이 넓다 — 네트워크는 기본 허용, CWD는 비대화형에서 건너뛴다

- **네트워크는 기본 허용**입니다. 격리를 원하면 `--block-net` 또는 `--allow-domain`·`--credential`을 **명시**해야 합니다.
- 이 글의 실측에서 `nono run`은 비대화형일 때 **`Skipping CWD prompt (non-interactive). Use --allow-cwd to include working directory.`** 라고 안내하고 현재 디렉터리 권한을 건너뛰었습니다. 스크립트·CI에서 돌릴 때는 `--allow-cwd`나 명시 경로를 **직접** 넣어야 하며, 반대로 대화형에서는 의도치 않게 CWD를 허용하지 않도록 안내를 읽어야 합니다.
- `nono why`로 **실행 전에** 허용·거부를 확인하는 습관이 좋습니다(이 환경에서 정확히 동작).

### 3. 프로필은 보안 코드다 — 레지스트리 팩도 검토하고 쓰라

- nono의 `security-model.mdx`는 **"프로필과 명령 정책은 신뢰하는 구성이고, 프로필은 보안에 민감한 코드"** 라고 말합니다. 명령 해석, 실행 가능 예외, 직접 실행 우회, 원시 자격증명, 넓은 파일시스템 허가, 관대한 승인 규칙이 모두 경계를 바꿉니다.
- 레지스트리 팩은 Sigstore 출처(워크플로·Rekor)로 **검증되지만**, 그 팩이 **어떤 권한을 요청하는지**(예: `nolabs-ai/pi`는 `$HOME/.pi` r+w, `$HOME/.nvm/`·`$HOME/.agents/skills` 읽기, `auth.openai.com` 열기, `Workdir ReadWrite`)를 `nono profile show`·`diff`로 **눈으로 확인**하고 쓰세요.
- `--dry-run`은 **팩 검증을 건너뜁니다**(실측 출력: "Skipping pack verification on --dry-run"). 미리 보기 결과를 실제 실행의 보증으로 오해하지 마세요.
- `--trust-override`·`--bypass-protection`은 편의 기능이지만 **경계를 넓히는 스위치**입니다. 프로필·스크립트에 남기지 말고 일회성으로만 쓰세요.

### 4. 공개 보안 권고가 17건 — 최신 버전을 쓰고, 최신 권고를 읽어라

2027-01-02 조회 기준 **공개 보안 권고 17건**이 있습니다. 눈에 띄는 것들만 보면 이렇습니다.

- `GHSA-vwvh-p2j9-535r`(**High**, 2026-12-04): **seccomp 통지 경합**으로 Linux 네트워크·유닉스 소켓 정책을 우회 — **`0.83.0`에서 수정**
- `GHSA-f5g6-w9hv-f5qm`(Low, 2026-12-03): 이름 있는 슈퍼바이저 소켓에 인증이 없어 **다른 샌드박스가 넘나들 수 있음** — **`0.83.0`에서 수정**
- `GHSA-p39g-3xw6-83jx`(High, 2026-10-29): `io_uring`으로 **AF_UNIX 경로 완화 우회**(Docker·Podman 소켓, systemd 세션 버스, tmux 소켓으로 탈출 가능) — **`v0.81.0` 릴리스 노트에 수정 PR이 올라와 있습니다**(`fix(sandbox): deny io_uring during AF_UNIX mediation`). 다만 API의 patched 필드는 `<0.81.0`으로 적혀 있어 표기만 보면 헷갈립니다
- `GHSA-p398-cgqf-c48x`(Low, 2026-10-29): TLS 프록시 충돌 시 **감사 기록 누락** — `v0.81.0` 릴리스 노트에 함께 수정
- `GHSA-6542-g6qc-gj95`(Medium, 2026-09-16): 설치 경로를 풀 수 없는 신뢰 번들 항목이 **Sigstore 검증을 조용히 건너뜀** — `0.78.0` 수정
- `GHSA-27vp-2mmc-vmh3`(Medium, 2026-05-17): D-Bus `systemd-run --user`를 통한 **리눅스 샌드박스 탈출** — `0.55.0` 수정
- `GHSA-wjv5-93q3-xm73`(High, 2026-09-16): 도구 샌드박스 shim이 브로커 환경변수가 없을 때 nono 자체 CLI로 넘어가 **실제 nono 하위 명령과 충돌** — 조회 시점 API의 patched 필드가 아직 **"unaffected version not yet released"** 로 표시되어 있습니다. 도구 샌드박스를 쓴다면 권고 원문과 최신 릴리스 노트를 꼭 확인하세요

즉 **`v0.83.0` 미만은 수정된 High 권고(seccomp 통지 경합)의 영향 범위**이고, 최신은 **`v0.84.0`** 입니다. 또 권고의 patched 필드 표기(`<0.81.0` 등)가 직관과 다르거나 미수정으로 남은 High 항목이 있으므로, **숫자만 믿지 말고 릴리스 노트·PR과 함께 읽으세요**. 도입 전 `gh api repos/nolabs-ai/nono/security-advisories`나 저장소 보안 탭에서 영향 버전을 확인하고, **버전을 고정하되 보안 권고 때 올리는 절차**를 만드세요. `SECURITY.md`는 취약점을 **공개 이슈가 아닌 GitHub 비공개 보안 권고**로 신고하라고 요구하며, **LLM이 찾은 취약점은 이해·재현·영향 검증 없이 제출하지 말라**고 명시합니다.

### 5. 감사 기록의 한계 — 슈퍼바이저를 믿는 구조다

- 감사 기록은 **슈퍼바이저가 정직하게 기록한다는 가정** 위에 있습니다. 세션 해시만으로는 이력 무결성이 충분하지 않아 완료된 세션을 **전역 감사 원장**에 넣지만, 그 원장도 **호스트 로컬 상태**입니다. 외부 앵커링·타임스탬프는 문서가 "미래 작업"이라고 밝힙니다.
- `--audit-sign-key` 서명은 **세션 종료 때 한 번**, 세션 Merkle 루트에만 붙습니다(개별 이벤트 서명 아님). 검증할 때 **공개키를 핀하지 않으면**(`nono audit verify --public-key-file`) 세션 메타데이터의 공개키를 그대로 믿는 셈이라, 세션을 다시 쓴 공격자도 자기 일관성을 만들 수 있습니다.
- 명령 인자의 비밀 마스킹은 **완전한 비밀 탐지기가 아닙니다**(보수적 목록). 감사 로그에 비밀이 남지 않는다고 가정하지 마세요.

### 6. 서명 키 관리 — 파일 키(`file://`)는 편의용

- 기본 키는 시스템 키체인(macOS Keychain/Linux Secret Service)에 저장됩니다. 이 글의 환경처럼 키체인이 없으면 `--keyref file://…/key.pem`을 쓰는데, **파일 키는 파일 권한(600)과 백업·유출 관리**를 직접 해야 합니다.
- 서명 정책(`trust-policy.json`) 자체도 `nono trust sign-policy`로 서명하고, 사용자 수준 정책(`nono trust init --user`)을 두라는 경고가 실제 `verify` 출력에 나왔습니다. 프로젝트 정책만 있고 사용자 정책이 없으면 누가 게시자인지 프로젝트 파일에만 의존하게 됩니다.
- 레지스트리 팩은 `lockfile.json`의 **provenance**(워크플로·태그·Rekor 인덱스)를 함께 남깁니다. 사내에서 쓸 때는 **신뢰하는 게시자·워크플로를 명시적으로 허용**하고, `nono pull` 후 버전·해시·provenance를 기록해 두세요.

### 7. 1.0 전 프로젝트 — API·정책 스키마가 아직 움직인다

- README는 **"1.0 릴리스를 앞두고 API가 안정화 중이며, 필요한 경우 변경이 있을 수 있지만 최소화하겠다"** 고 밝힙니다. 실제로 `--allow-command`·`--block-command`는 deprecated(자식 프로세스 강제 없음), `policy` 명령은 `profile`로 대체됐고, `nono list`는 `--installed`만 지원합니다(실측).
- `main` 최신 커밋(2026-12-22)과 `pushed_at`(2026-12-31)이 다르고, 브랜치가 18개, 열린 PR이 90개, 열린 이슈가 298개입니다. 기능이 빠르게 늘고 **경계가 계속 수정되는 단계**이므로, 사내 표준으로 쓰려면 **릴리스 태그 고정·변경 로그(`CHANGELOG.md`) 확인·보안 권고 구독**을 기본 절차로 두세요.
- 라이선스는 **Apache-2.0**입니다(`LICENSE` 11,351 B). 사내 사용·수정·재배포가 자유롭고, 전달할 때 `LICENSE`를 유지하고 변경한 파일을 밝혀야 합니다. 별도 `NOTICE` 파일은 저장소 루트에 보이지 않았습니다(없음 확인).

### 8. 이 글 실측이 말하지 않는 것

- 이 환경에서는 **Landlock 시스템 콜이 `ENOSYS`** 로 막혀 `nono run`이 `Sandbox initialization failed`로 멈췄습니다. "명령이 실행되지 않았다"는 **fail-closed 동작의 증거**는 됐지만, **실제 파일 차단·네트워크 차단이 잘 동작하는지**의 증거는 아닙니다. 그 부분은 Linux 커널 6.7+와 Landlock이 켜진 실제 호스트에서 `nono why`와 `nono run --dry-run`으로 먼저 확인한 뒤 실제 에이전트로 시험해 보세요.
- `nono why --command`는 프로필을 줘도 `command_policy_unavailable`을 냈습니다. 명령 정책 판정 API의 동작은 이 빌드·환경에서 확인하지 못했습니다.
- 별·포크·이슈 수는 스냅샷이고, 최신 릴리스도 글 작성 중에 바뀔 수 있습니다. 도입 시점에 `gh api repos/nolabs-ai/nono/releases/latest`로 다시 확인하세요.

## 어디에 쓰면 좋을까? (주요 활용처)

1. **로컬 AI 코딩 에이전트 권한 최소화**: Claude Code·Codex·Copilot·OpenCode·Goose·Pi 같은 에이전트를 `--allow-cwd` + `--allow-domain`(필요한 API만) + `--credential`(키는 프록시 주입) 조합으로 띄우면, 프롬프트 인젝션으로 에이전트가 `~/.ssh`나 `~/.aws`를 읽으려 해도 커널이 막습니다.
2. **자격증명 유출 방지**: OpenAI·Anthropic·GitHub 같은 API 키를 **샌드박스 안에 넣지 않고** 프록시로 주입합니다. `--allow-endpoint`로 "이 서비스의 이 메서드·경로만" 허용해 키 오용 범위를 좁힐 수 있습니다.
3. **에이전트 도구·MCP 서버 샌드박스**: `git`·`kubectl`·`curl` 같은 도구를 **호출마다 별도 샌드박스**에서 돌리고, 커스텀 에이전트(ADK·Mastra·Pydantic AI·LangChain)나 사내 MCP 도구를 같은 권한 모델에 태울 수 있습니다.
4. **CI/CD 파이프라인**: 빌드·테스트 잡에서 `--block-net`·`--dry-run`·`--no-audit`·`--memory` 조합으로 권한을 좁히고, `--audit-sign-key`로 세션 증명을 남깁니다. `--isolate net,ipc,uts`와 함께 쓰면 밖으로 나가는 길을 더 줄입니다.
5. **스킬·지시문서 공급망 검증**: 팀이 쓰는 `CLAUDE.md`·`SKILLS.md`·훅 스크립트를 `nono trust`로 서명하고 `trust-policy.json`에 게시자를 고정해, 변조되거나 서명 없는 파일이 에이전트에 물리지 않게 합니다(실측에서 한 줄 변조를 잡아냈습니다).
6. **사고 조사·롤백이 필요한 자동화**: `--rollback` 스냅샷으로 에이전트가 고친 파일을 diff로 검토하고 되돌리며, 감사 원장으로 "무엇이 언제 실행됐는지"를 추적합니다. 장시간 작업은 `--detached`로 띄워 두고 `ps`·`attach`·`replay`로 관리합니다.
7. **보안 학습·연구·교육**: Landlock ABI v1~v6, seccomp 통지, Merkle 감사 원장, Sigstore 출처 검증, 선언형 정책을 한 저장소에서 읽고 실험할 수 있는 큰 참고 자료입니다. `nono why`는 정책 판정을 샌드박스 없이 가르쳐 주는 교육 도구로도 유용합니다.

## 오늘의 실무 포인트 (인사이트)

1. **"에이전트에게 권한을 얼마나 줄 것인가"를 OS 권한 모델로 옮겼다** — 프롬프트로 "하지 마"라고 말하는 대신, **프로세스가 만질 수 있는 경로·호스트·명령을 커널이 거부**하게 합니다. 정책이 에이전트의 손이 닿지 않는 JSON 프로필에 있고, 자식 프로세스까지 상속된다는 점이 핵심입니다. "에이전트 안전"은 결국 **권한을 누가 쥐고 있는가**의 문제입니다.
2. **경계는 한 겹이 아니라 사슬이다** — 파일(Landlock/Seatbelt) → 네트워크(프록시·도메인·엔드포인트) → 자격증명(프록시 주입·phantom token) → 도구(호출별 샌드박스) → 공급망(Sigstore) → 감사(Merkle) → 복구(스냅샷). 한 겹이 뚫려도 다음 겹이 시간을 벌고, 어디서 무엇이 허용됐는지 기록이 남습니다.
3. **"자격증명을 샌드박스에 넣지 않는다"는 설계가 실무에서 크다** — 대부분의 사고는 **키가 에이전트에게 보이는 순간** 시작됩니다. nono는 프록시가 키를 붙이는 구조라 에이전트가 환경변수조차 볼 수 없습니다. 로컬 에이전트를 쓸 때 가장 빨리 얻을 수 있는 이득입니다.
4. **커널 강제에는 "커널이 필요하다" — 실패하면 멈춘다** — 이 글의 환경처럼 Landlock이 없으면 nono는 **비제한으로 실행하지 않고 멈춥니다**(fail-closed). 반대로 말하면 **커널 5.13+·6.7+(네트워크)** 요구 사항을 배포 전에 `nono setup --check-only`로 확인해야 합니다. "샌드박스가 초기화됐다고 믿었는데 실은 꺼져 있었다"가 가장 나쁜 실패입니다.
5. **정적 검사(SkillSpector)와 실행 강제(nono)는 경쟁이 아니라 짝이다** — 설치 전에 스킬을 스캔하고, 설치한 스킬은 서명으로 검증하고, 실행 중 권한은 프로필로 제한합니다. "검사·서명·집행·감사" 네 단계를 각각 다른 도구로 담당시키는 것이 실무적입니다.
6. **도구 호출 단위 권한 분리는 에이전트 시대의 새 패턴** — "한 에이전트가 부른 빌드 도구와 배포 도구가 같은 권한을 가질 이유가 없다"는 발상은, 사람이 쓰는 sudoers·IAM보다 **훨씬 잘게 쪼갠** 권한 모델입니다. 사내 에이전트·MCP 도구 설계에 그대로 참고할 만합니다.
7. **보안 도구일수록 보안 권고 이력을 읽어야 한다** — 11개월에 17건의 공개 권고는 "취약했다"기보다 **"경계를 계속 뚫어 보고 고쳐 왔다"** 는 신호입니다. 반대로, 이력이 없는 도구가 더 위험할 수 있습니다. 도입 판단은 별이 아니라 **수정 속도·공개 정도·권고의 심각도**로 하세요: 최신 High 권고가 `0.83.0`에서 고쳐졌고 최신은 `0.84.0`입니다.
8. **"단일 바이너리·루트 불필요"가 도입 장벽을 낮춘다** — 개발자 노트북·CI 러너·쿠버네티스 파드·마이크로VM 어디서나 같은 도구를 쓸 수 있고, 프로필이 JSON이라 코드 리뷰·버전 관리가 됩니다. 다만 1.0 전 프로젝트이므로 **태그 고정과 변경 로그 확인**을 전제로 도입하세요.

## 자주 묻는 질문 (FAQ)

### Q. 한 줄로 뭐 하는 건가요? 무료인가요?

**AI 에이전트와 그 도구·자격증명·네트워크·스킬을 OS 커널(Linux Landlock, macOS Seatbelt)로 가두는 런타임 보안 도구**입니다. **Apache-2.0 무료**이고, 루트 권한 없이 도는 단일 바이너리입니다. 서버가 아니라 **내 노트북·CI·파드에서 내가 직접 실행**하는 도구입니다.

### Q. 어떻게 다른가요? Docker 컨테이너와 무엇이 다른가요?

**컨테이너는 상자 전체를 둘러싸고, nono는 상자 안의 권한 하나하나를 허가제로 바꿉니다.** 컨테이너 안에서는 에이전트가 그 컨테이너의 파일을 전부 만질 수 있지만, nono는 **허용한 경로 밖은 커널이 거부**하고 `~/.ssh`·`~/.aws` 같은 민감 경로는 부모 디렉터리를 허용해도 기본 차단합니다. 문서는 컨테이너·마이크로VM과 **겹쳐 쓰는 심층 방어**를 권합니다. VM이 아니므로 커널 취약점·은닉 채널은 막지 못한다는 한계도 문서가 밝힙니다.

### Q. 설치가 어려운가요? 어떤 커널이 필요한가요?

**Linux 커널 5.13+**(Landlock), **네트워크 필터는 6.7+**, macOS는 Seatbelt, Windows는 **WSL2**입니다. 설치는 `curl -fsSL https://nono.sh/install.sh | sh`, `brew install nono`, `.deb`·`.rpm`, Nix, AUR 등이 있습니다. 설치 전 `nono setup --check-only`로 Landlock 사용 가능 여부를 확인하세요. 이 글의 환경(커널 6.12지만 seccomp가 Landlock 시스템 콜을 막음)에서는 이 확인에서 멈췄습니다.

### Q. 프로필(pack)은 무엇이고, 레지스트리 팩은 안전한가요?

프로필은 파일시스템·네트워크·명령 정책·자격증명·리소스 한도를 담은 JSON입니다. [registry.nono.sh](https://registry.nono.sh)의 팩은 **Sigstore 출처**(예: `nolabs-ai/pi` 0.2.2는 `nolabs-ai/nono-packs`의 `publish-pi.yml@refs/tags/pi-v0.2.2`, Rekor 인덱스 `2792820591`)로 검증되고 `lockfile.json`에 남습니다. 다만 **검증은 "누가 서명했는지"를 알려 줄 뿐 "권한이 안전한지"를 보장하지 않습니다.** `nono profile show`로 허용 범위를 확인하고 쓰세요. `--dry-run`은 팩 검증을 건너뜁니다.

### Q. API 키는 어떻게 지키나요?

**프록시 주입(`--credential`)** 이 권장입니다. 에이전트는 로컬 프록시에 요청하고, 샌드박스 밖의 프록시가 실제 키를 헤더에 붙여 업스트림으로 보냅니다. 키는 샌드박스 안에 환경변수로도 들어가지 않습니다. `--allow-endpoint`로 메서드·경로를 좁히고, `phantom token`으로 승인된 도구에만 쓰이게 할 수 있습니다. 간단한 `--env-credential`은 프로세스 환경에 비밀이 보입니다.

### Q. 도구 샌드박스는 무엇이 특별한가요?

보통 샌드박스는 에이전트 세션 하나를 통째로 가둡니다. nono는 프로필에 지정한 명령(`git`, `kubectl`, `curl` 등)을 **호출할 때마다 새 샌드박스**에서 실행하고, 그 명령이 받는 파일·네트워크·자격증명 권한을 **호출별로** 정합니다. 새 샌드박스는 세션의 `--allow`를 상속하지 않고, 다른 명령을 부르면 다시 브로커를 거쳐 별도 정책을 받습니다. 이 글에서는 문서·프로필 스키마로만 확인했고 실제 실행은 미실측입니다.

### Q. 이 글에서 실제로 확인된 것은 무엇인가요?

공식 **`nono 0.84.0`** 리눅스 바이너리로 ① `--version`·`--help`·`setup --check-only` ② `nono why`의 경로·민감경로·네트워크 판정 ③ 프로필 목록(9개)·그룹(33개)·`init`·`validate`·`show`·`diff` ④ `nono search`·`nono pull nolabs-ai/pi`(Sigstore provenance·Rekor 인덱스 확인) ⑤ `nono trust keygen`(파일 키)·`init`·`sign`·`verify`와 **변조 탐지**를 확인했습니다. **Landlock이 없는 이 환경에서는 `nono run`의 실제 커널 집행을 실행하지 못했고**(fail-closed로 중단), 프록시·자격증명 주입·롤백·감사 기록·macOS·WSL2·컨테이너는 미실측입니다.

### Q. 우리 회사에서 써도 되나요? 라이선스는요?

**Apache-2.0**이라 사내 사용·수정·내부 배포가 자유롭고, 전달할 때 `LICENSE`를 유지하고 변경 사항을 밝혀야 합니다. 사내 도입 전에는 ① `nono setup --check-only`로 커널 요구 사항 확인 ② 최신 버전·보안 권고 확인(이 글 기준 `v0.84.0`, 권고 17건) ③ 프로필·팩을 `show`·`diff`로 검토 ④ 감사 로그 보존·서명 키 관리 ⑤ 팀 표준 프로필을 버전 관리하는 것을 권합니다.

## 원문 및 관련 링크

- GitHub 저장소: [nolabs-ai/nono](https://github.com/nolabs-ai/nono) · [README](https://github.com/nolabs-ai/nono/blob/main/README.md) · [LICENSE](https://github.com/nolabs-ai/nono/blob/main/LICENSE) · [SECURITY.md](https://github.com/nolabs-ai/nono/blob/main/SECURITY.md) · [CONTRIBUTING.md](https://github.com/nolabs-ai/nono/blob/main/CONTRIBUTING.md) · [ROADMAP.md](https://github.com/nolabs-ai/nono/blob/main/ROADMAP.md) · [CHANGELOG.md](https://github.com/nolabs-ai/nono/blob/main/CHANGELOG.md) · [이슈](https://github.com/nolabs-ai/nono/issues) · [PR](https://github.com/nolabs-ai/nono/pulls) · [Discussions](https://github.com/nolabs-ai/nono/discussions) · [릴리스](https://github.com/nolabs-ai/nono/releases) · [v0.84.0](https://github.com/nolabs-ai/nono/releases/tag/v0.84.0) · [보안 권고](https://github.com/nolabs-ai/nono/security/advisories)
- 문서: [docs.nono.sh](https://docs.nono.sh) · [설치](https://docs.nono.sh/cli/getting_started/installation) · [보안 모델](https://docs.nono.sh/cli/internals/security-model) · [아키텍처 개요](https://docs.nono.sh/cli/internals/overview) · [Linux Landlock](https://docs.nono.sh/cli/internals/landlock) · [네트워킹](https://docs.nono.sh/cli/features/networking) · [자격증명 주입](https://docs.nono.sh/cli/features/credential-injection) · [도구 샌드박스](https://docs.nono.sh/cli/features/tool-sandbox) · [신뢰·증명](https://docs.nono.sh/cli/features/trust) · [감사](https://docs.nono.sh/cli/features/audit) · [롤백](https://docs.nono.sh/cli/features/atomic-rollbacks) · [실행 모드](https://docs.nono.sh/cli/features/execution-modes) · [리소스 한도](https://docs.nono.sh/cli/features/resource-limits) · [네임스페이스 격리](https://docs.nono.sh/cli/features/namespace-isolation) · [컨테이너](https://docs.nono.sh/cli/operations/containers) · [WSL2](https://docs.nono.sh/cli/internals/wsl2) · [WSL2 기능 매트릭스](https://docs.nono.sh/cli/internals/wsl2-feature-matrix)
- 소스·설계: [Cargo.toml](https://github.com/nolabs-ai/nono/blob/main/Cargo.toml) · [crates/nono-cli](https://github.com/nolabs-ai/nono/tree/main/crates/nono-cli) · [crates/nono](https://github.com/nolabs-ai/nono/tree/main/crates/nono) · [crates/nono-proxy](https://github.com/nolabs-ai/nono/tree/main/crates/nono-proxy) · [crates/nono-host](https://github.com/nolabs-ai/nono/tree/main/crates/nono-host) · [neps](https://github.com/nolabs-ai/nono/tree/main/neps) · [tests](https://github.com/nolabs-ai/nono/tree/main/tests) · [ci.yml](https://github.com/nolabs-ai/nono/blob/main/.github/workflows/ci.yml) · [Dockerfile](https://github.com/nolabs-ai/nono/blob/main/docker/Dockerfile) · [deploy/kubernetes](https://github.com/nolabs-ai/nono/tree/main/deploy/kubernetes)
- 레지스트리·패키지: [registry.nono.sh](https://registry.nono.sh) · [nono.sh](https://nono.sh) · 컨테이너 이미지 `ghcr.io/nolabs-ai/nono` · [nono-py](https://github.com/nolabs-ai/nono-py) · [COPR always-further/nono](https://copr.fedorainfracloud.org/coprs/always-further/nono/) · [AUR nono-ai-bin](https://aur.archlinux.org/packages/nono-ai-bin) · [nixpkgs nono](https://search.nixos.org/packages?channel=unstable&show=nono) · [Discord](https://discord.gg/G6qDa7cC7x) · [OpenSSF Best Practices](https://www.bestpractices.dev/projects/13332)
- 관련 글: [오픈소스 추천 카테고리](/category/github-picks/) · [pydantic/monty — AI가 쓴 파이썬 코드를 1ms 만에 격리하는 Rust 샌드박스](/pydantic-monty-rust-python-sandbox/) · [colombo-77/Trapman — AI 공격 에이전트를 가두는 끝없는 허니팟 미로](/colombo-77-trapman-ai-honeypot-maze/) · [NVIDIA/SkillSpector — 설치 전 AI 에이전트 스킬 보안 스캐너](/nvidia-skillspector-agent-skill-scanner/) · [t8y2/motty — Go 네이티브 SSH·MCP 클라이언트](/t8y2-motty-go-ssh-mcp-client/) · [Stop-Artex-Against — AI 공격 에이전트에 맞선 오픈 방어 키트](/stop-artex-against-agentic-defense/) · [KeygraphHQ/shannon — 자율 AI 펜테스터](/keygraphhq-shannon-ai-pentester/) · [usestrix/strix — 자율 AI 침투 테스트 에이전트](/usestrix-strix-ai-pentest/)

> 기준: 저장소 메타데이터(★ 5,687 · 포크 385 · 구독자 21 · `open_issues_count` 388 = 열린 이슈 298 + 열린 PR 90 · 누적 이슈 1,054 · 누적 PR 1,388(머지 1,175) · 공개 보안 권고 17건 · 생성 2026-01-31 18:25 KST · 기본 브랜치 `main` · 커밋 2,015개 · 브랜치 18개 · 태그 118개 · 릴리스 116개 · 최신 `main` 커밋 `d51bd46` 2026-12-22 02:40 KST · `pushed_at` 2026-12-31 22:18 KST · 최신 릴리스 `v0.84.0` 2026-12-16 21:47 KST · 첫 릴리스 `v0.1.0` 2026-02-02 01:39 KST · 저장소 크기 55,083 KB · 기여자 115명 · Rust 약 96.6%·Shell 2.6%·Python 0.4%·C 0.2% · Apache-2.0(`LICENSE` 11,351 B) · 주제 14개 · Discussions 65 · 2027-01-02 12:55 KST GitHub API 기준). 소스 통계는 로컬 클론(`d51bd46`)에서 확인했습니다(`crates/` `.rs` 291개 파일 298,701줄, 문서 `.mdx` 48개, 통합 테스트 셸 스크립트 26개, NEP 13개). 실측은 공식 `nono 0.84.0` 리눅스 x86_64 바이너리(37,431,896 B)로 `--version`·`--help`·`setup --check-only`·`why` 8종·`profile list/groups/init/validate/show/diff`·`search`·`pull nolabs-ai/pi`·`list --installed`·`trust keygen(file://)·init·sign·verify·list`·`audit list`·`ps`를 실행한 결과입니다. **Landlock 시스템 콜이 `ENOSYS`로 막힌 환경이라 `nono run`의 실제 커널 격리 집행, 프록시·자격증명 주입, 도구 샌드박스 실행, 감사 기록·롤백, macOS Seatbelt, WSL2, 네임스페이스 격리, 컨테이너·쿠버네티스, 소스 빌드는 하지 않았습니다.**
