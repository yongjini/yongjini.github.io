---
layout: post
title: "[보안 가이드] 웹서버·무료 WAS EOS 및 최신 보안 패치·업그레이드 총정리 (2026년 12월)"
description: "[보안 가이드] 2026년 12월 기준 Apache httpd 2.4.72, Nginx 1.30.9·1.31.11, Tomcat 11.0.30 등 웹서버·무료 WAS의 EOS 현황과 보안 패치 명령·롤백 절차, Java4Shell(CVE-2026-114938) JDK 대응을 정리했습니다."
date: 2026-12-24 23:30:00 +0900
categories: ["보안 동향"]
tags: ["보안", "EOS", "패치가이드", "Apache", "Nginx", "Tomcat", "WAS"]
image:
  path: /images/middleware-eos-patch-2026-12.png
---

2026년 12월 둘째 주는 웹 인프라 담당자에게 유독 무거운 한 주였습니다. **Apache HTTP Server 2.4.72**가 `mod_http2` 원격 코드 실행(Critical)을 포함한 14건을 고쳤고, **nginx 1.30.9·1.31.11**이 6건의 CVE를 일괄 수정했으며, **Apache Tomcat 11.0.30·10.1.63·9.0.125**는 클러스터 TLS-PSK 인증 우회(Critical)와 AJP 요청 밀수 등 18건(11.0.30 기준)을 닫았습니다. 여기에 11월 17일 공개된 Java Base64 디코더 원격 코드 실행, 일명 **Java4Shell(CVE-2026-114938)**까지 겹치면서 "WAS만 올리면 끝"이 아니라 **JDK·OpenSSL·컨테이너 이미지까지 함께 봐야 하는** 상황이 됐습니다.

이 글은 각 벤더의 **공식 릴리즈 노트·보안 권고·EOL 공지**만 확인해 2026년 12월 24일 기준으로 정리한 실무 가이드입니다. 버전 표, CVE, EOS 날짜는 모두 공식 페이지에서 확인한 값이며, 실제 패치 명령과 롤백 절차까지 함께 담았습니다.

> **확인 기준일: 2026-12-24 (KST)** · 출처: httpd.apache.org, nginx.org, tomcat.apache.org, jetty.org, wildfly.org, openliberty.io, payara.org, Oracle/OpenJDK 보안 권고

## 1. 한눈에 보는 요약 (2026년 12월 24일 기준)

| 제품 | EOS·지원 종료 버전 | 2026년 12월 권장 최신 버전 | 핵심 보안 포인트 / CVE |
| --- | --- | --- | --- |
| **Apache HTTP Server** | 2.2 (2017년 12월 EOL, 최종 2.2.34) — 2.4만 지원 | **2.4.72** (2026-12-09) | **CVE-2026-137827 (Critical)** mod_http2 RCE 포함 14건 (Critical 1·Important 4·Moderate 4·Low 5) |
| **Nginx** | 구 브랜치 EOS — 1.30(stable)·1.31(mainline)만 보안 수정 | **stable 1.30.9 / mainline 1.31.11** (2026-12-09) | 6건 일괄 수정 — **CVE-2026-141138** mp4 모듈 버퍼 오버플로, **CVE-2026-141132** `underscores_in_headers` 버퍼 오버플로 등 |
| **Apache Tomcat** | 8.5 (2024-03-31), 10.0 (2022-10-31), 8.0 (2018-06-30), 7.0 (2021-03-31) EOL · **9.0.x는 2027-03-31 EOS 예정** (이후 9.1.x 연장) | **11.0.30 / 10.1.63 / 9.0.125** | **CVE-2026-133325 (Critical)** 클러스터 TLS-PSK 인증 우회, **CVE-2026-135329** AJP 요청 밀수 등 18건 |
| **Eclipse Jetty** | 9.4·10.0·11.0 EOL (11.0.26 / 10.0.26 / 9.4.58 최종) — 12.x만 지원 | **12.1.16** (2026-12-04), 12.0.42 | **CVE-2026-95533 (High)** ≤12.1.13·≤12.0.39 영향 → 12.1.14·12.0.40에서 수정 |
| **WildFly** | 새 메이저가 나오면 이전 계열 유지보수 종료 (41 이하 미지원) | **42.0.1.Final** (2026-12-03), 43 Beta (2026-12-17) | **Java4Shell(CVE-2026-114938)** 대응 패치 JDK 포함 컨테이너 이미지(2026-11-23~) |
| **Open Liberty** | 월 단위 GA — 구 버전은 최신 GA로 | **26.0.0.11** (2026-11-03), 26.0.0.12-beta (2026-11-30) | 최신 GA 반영, Java SE 8~27 지원 |
| **Payara Community** | Community 6·5·4 지원 종료(다운로드만 가능) | **7.2026.12** (2026-12-09) | HTTP/2 DoS 2건·HTTP/1.1 요청 밀수·경로 탐색 2건 등 5건 |
| **JDK (참고)** | 벤더 지원 종료 라인은 패치 없음 | **17.0.21.1 / 21.0.13.1 / 25.0.5.1 / 27.0.1.1** | **CVE-2026-114938 (Java4Shell)** — AVX-512 VBMI x86-64에서 Base64 디코더 힙 오버플로 |

핵심은 세 가지입니다. 첫째, **이번 달 보안 수정은 전부 "최신 마이너 버전"에서만 받을 수 있습니다**(Apache httpd는 2.4.72, nginx는 1.30.9/1.31.11, Tomcat은 11.0.30·10.1.63·9.0.125, Jetty는 12.1.14 이상). 둘째, **EOL 브랜치에는 이번 수정이 전혀 반영되지 않습니다**(httpd 2.2, Tomcat 8.5/10.0, Jetty 9.4/10/11, Payara 5/6, WildFly 41 이하). 셋째, **Java4Shell은 WAS가 아니라 JDK의 문제**라서 Tomcat·WildFly·JBoss·Payara를 쓰는 서버는 JDK 빌드까지 같이 확인해야 합니다.

## 2. Apache HTTP Server (httpd) — 2.4.72 (2026-12-09)

### 2.1 현황: 2.4가 유일한 지원 라인, 2.2는 2017년 EOL

Apache HTTP Server 프로젝트는 2.4.x를 현재 유일한 GA 라인으로 유지합니다. 공식 다운로드 페이지는 **2.4.72(2026-12-09 릴리스)**를 "이전 모든 릴리스보다 권장"이라고 안내합니다. 반면 **2.2 계열은 2017년 12월 End-of-Life**가 선언됐고(최종 릴리스 2.2.34, 2017-07-11), 공식 취약점 페이지도 "2.2는 EOL이므로 사용하면 안 되며, 이후 이슈는 조사·기재되지 않는다"고 못 박습니다. 2.2가 아직 남아 있다면 2.2의 마지막 패치를 찾는 대신 **2.4.72로 올리는 것**이 유일한 정답입니다.

### 2.2 2.4.72가 수정한 주요 CVE

2.4.72에는 총 **14건(Critical 1, Important 4, Moderate 4, Low 5)**의 CVE가 포함됐습니다. 실무에서 먼저 볼 항목은 다음과 같습니다.

| CVE | 등급 | 영향 범위 | 내용 |
| --- | --- | --- | --- |
| **CVE-2026-137827** | **Critical** | 2.4.17 ~ 2.4.71 | `mod_http2` 동기화 누락으로 힙 메모리 손상·자식 프로세스 크래시, **원격 코드 실행 가능**. HTTP/2가 켜져 있고 클라이언트 주소의 역방향 DNS 조회를 수행하는 설정(`Require host`, `HostnameLookups On` 등)에서 동시 HTTP/2 요청으로 트리거됩니다. GitHub의 모든 `mod_http2` 릴리스도 영향 |
| **CVE-2026-121991** | Important | 2.4.26 ~ 2.4.71 | `mod_ssl`의 use-after-free(`ssl_callback_SSLVerify`, 디렉터리별 `SSLVerifyClient`). 자식 프로세스 크래시 또는 **검증되지 않은 클라이언트 인증서가 수락되어 인증서 기반 접근 제어 우회** 가능 |
| **CVE-2026-130807** | Important | 2.4.17 ~ 2.4.71 | HTTP/2 연결 종료 시 `mod_ssl` use-after-free. 미인증 클라이언트가 TLS 프로토콜 오류로 자식 프로세스 크래시 또는 임의 코드 실행 가능 |
| **CVE-2026-138782** | Important | 2.4.47 ~ 2.4.71 | `mod_http2`의 `:method` 의사 헤더 NULL 포인터 역참조 — 서비스 거부(DoS) |
| **CVE-2026-141404** | Important | 2.4.55 ~ 2.4.71 | `mod_http2` 스트림 설정 중 assertion 도달 — 서비스 거부(DoS) |
| **CVE-2026-128881** | Moderate | 2.4.0 ~ 2.4.71 | `mod_authn_socache` 경쟁 조건 — 워커 크래시 및 확률적 Basic/Digest 인증 우회 |
| **CVE-2026-136280** | Moderate | 2.4.28 ~ 2.4.71 | event MPM `defer_linger_chain` use-after-free — keep-alive 연결로 자식 프로세스 크래시 |

이번 릴리스의 특징은 **HTTP/2(`mod_http2`)와 `mod_ssl`에 심각도 높은 항목이 몰렸다**는 점입니다. HTTP/2를 끄고 `mod_ssl` 클라이언트 인증서 검증을 쓰지 않는 서버라도, `mod_http2`는 최근 몇 년간 DoS·메모리 손상 이슈가 반복되고 있어 **2.4.72 이상으로 올려두는 것이 가장 안전**합니다. 참고로 `mod_http2`를 GitHub에서 별도로 빌드해 쓰는 경우에도 별도 패치가 필요합니다.

### 2.3 버전 확인과 패치 전 점검

```bash
# 1) 버전 확인 (Debian/Ubuntu는 apache2, RHEL 계열은 httpd)
httpd -v
# Server version: Apache/2.4.71 (Unix)  ← 2.4.72 이상인지 확인

# 2) 빌드 옵션·MPM·라이브러리 확인
httpd -V | grep -Ei 'version|mpm'

# 3) 로드된 모듈 확인 (http2, ssl 등)
apachectl -M | grep -Ei 'http2|ssl|authn_socache'

# 4) 설정 문법 검사 — "Syntax OK" 확인
apachectl configtest

# 5) 패키지 버전 확인
rpm -q httpd                        # RHEL / Rocky / AlmaLinux
dpkg -l | grep apache2              # Debian / Ubuntu
```

> **실무 주의**: RHEL·Ubuntu 등 배포판 패키지는 업스트림 버전 숫자는 오래됐지만 보안 패치를 백포트(backport)해 넣습니다. 예를 들어 `httpd -v`가 2.4.57로 보여도 벤더 어드바이저리에서 CVE-2026-137827이 백포트됐는지 확인해야 합니다. **"숫자가 낮다 = 무조건 취약"도, "숫자가 높다 = 무조건 안전"도 아닙니다.** 배포판은 `dnf updateinfo list --security` / `apt changelog apache2`·USN으로, 소스 빌드는 업스트림 버전으로 판단하세요.

### 2.4 패치 방법 — RHEL / Rocky / AlmaLinux (dnf)

```bash
# 보안 업데이트 확인
sudo dnf check-update httpd mod_ssl
# 또는 보안 어드바이저리 포함 확인
sudo dnf updateinfo list --security | grep -i httpd

# 업데이트 적용 (보안 업데이트만: dnf upgrade --security)
sudo dnf update -y httpd mod_ssl

# 설정 문법 검사 후 반영
sudo apachectl configtest
sudo systemctl reload httpd        # 설정 재적용(그레이스풀, SIGUSR1)
```

**바이너리까지 교체한 뒤에는 `reload`로 부족합니다.** `apachectl graceful`(SIGUSR1)은 부모 프로세스가 설정 파일을 다시 읽고 자식(워커) 세대만 교체하는 방식이라, 패키지 업그레이드로 바뀐 새 `httpd` 바이너리를 확실히 물게 하려면 **짧은 순단을 허용하는 `restart` 또는 `graceful-stop` → `start`**를 써야 합니다.

```bash
# 무중단에 가깝게 바이너리 교체: 진행 중 요청은 끝까지 처리하고 새 연결만 잠깐 대기
sudo apachectl -k graceful-stop
sudo apachectl -k start
# 또는 트래픽이 적은 시간에
sudo systemctl restart httpd
```

### 2.5 패치 방법 — Ubuntu / Debian (apt)

```bash
sudo apt update
apt list --upgradable 2>/dev/null | grep -E '^apache2'
sudo apt install --only-upgrade -y apache2

sudo apachectl configtest
sudo systemctl reload apache2      # 설정만 바뀐 경우
sudo systemctl restart apache2     # 바이너리 업그레이드 반영
```

업그레이드 후에는 `apache2 -v`로 실제 버전을 다시 확인하고, `systemctl status apache2`·`tail -n 50 /var/log/apache2/error.log`로 기동 오류가 없는지 봅니다.

### 2.6 소스 빌드 시 체크포인트와 롤백

소스(또는 커스텀 prefix)로 운영 중이면 패키지 관리자의 도움을 받을 수 없으므로 **빌드 옵션·모듈 백업·롤백본**을 먼저 확보해야 합니다.

```bash
# 1) 현재 빌드 옵션과 버전을 기록
httpd -V > /root/httpd-V-before.txt

# 2) 바이너리·모듈·설정 백업 (prefix가 /usr/local/apache2인 경우)
tar czf /root/httpd-backup-$(date +%F).tgz \
  /usr/local/apache2/bin /usr/local/apache2/modules /usr/local/apache2/conf

# 3) 새 소스 빌드 — 기존 configure 옵션을 그대로 재사용
tar xzf httpd-2.4.72.tar.gz && cd httpd-2.4.72
./configure --prefix=/usr/local/apache2 --enable-so --enable-ssl --enable-http2 --with-mpm=event
make -j"$(nproc)"
sudo make install

# 4) 문법 검사 후 재기동 (graceful-stop → start)
sudo apachectl configtest
sudo apachectl -k graceful-stop && sudo apachectl -k start
```

- **서드파티 DSO 모듈**(mod_jk, 상용 WAF 커넥터 등)은 새 httpd에 맞춰 재빌드하거나 벤더 패키지로 교체해야 합니다. `httpd -M`으로 로드된 모듈 목록을 미리 저장해 두고, 업그레이드 후 빠진 모듈이 없는지 비교하세요.
- **롤백**: 백업 tar을 되돌리거나, `--prefix=/usr/local/apache2-2.4.71`처럼 이전 버전 디렉터리를 남겨 두고 `/usr/local/apache2` 심볼릭 링크만 바꿔 되돌립니다.
- **패키지 롤백**: RHEL 계열은 `sudo dnf history list httpd` → `sudo dnf history undo <ID>` 또는 `sudo dnf downgrade httpd-<이전버전>`, Debian/Ubuntu는 `apt-cache policy apache2`로 남아 있는 이전 버전을 확인한 뒤 `sudo apt install apache2=<이전버전>`으로 되돌립니다(저장소에 구버전이 없으면 별도 보관이 필요합니다).

### 2.7 버전 헤더 숨기기

```apache
# httpd.conf (또는 /etc/apache2/conf-available/security.conf)
ServerTokens Prod
ServerSignature Off
```

`Server:` 헤더가 `Apache/2.4.72`가 아닌 `Apache`만 나오게 됩니다. 다만 **버전 헤더 숨김은 정보 노출을 줄이는 보조 조치일 뿐 패치 대체가 아닙니다.** 취약점 스캐너는 헤더 없이도 동작을 보고 판별합니다.

## 3. Nginx — stable 1.30.9 / mainline 1.31.11 (2026-12-09)

### 3.1 stable과 mainline, 어느 쪽이든 이번에는 1.30.9 / 1.31.11 이상

nginx는 짝수 마이너를 **stable**(1.30.x), 홀수 마이너를 **mainline**(1.31.x)으로 운영합니다. stable은 기능 변화를 억제하고 보안·버그 수정을 백포트하는 안정 라인이고, mainline은 새 기능과 개선이 먼저 들어가는 개발 라인입니다. **2026-12-09에 stable 1.30.9와 mainline 1.31.11이 같은 날 나란히 릴리스**됐고, 두 버전 모두 동일한 6건의 보안 이슈를 수정합니다. stable을 쓰든 mainline을 쓰든 **최소 안전 버전은 1.30.9 / 1.31.11**입니다.

nginx.org 공식 저장소는 `nginx-stable`(기본 활성)과 `nginx-mainline`(기본 비활성) 두 개를 제공합니다. **둘을 섞어 쓰지 말고** 한 트랙으로 고정하세요.

### 3.2 1.30.9 / 1.31.11이 수정한 6건의 CVE

| CVE | 내용 | 영향 버전 |
| --- | --- | --- |
| **CVE-2026-137663** | 요청 본문을 버리는 중 서브리퀘스트가 생성되면 use-after-free | 0.8.21 ~ 1.31.10 |
| **CVE-2026-141128** | TLS 1.3 연결이 쓰기 대기 중 keepalive로 전환될 때 세그멘테이션 폴트 | 1.13.0 ~ 1.31.10 |
| **CVE-2026-141132** | `underscores_in_headers` 사용 시 FastCGI/SCGI/uwsgi 백엔드로 프록시하는 과정의 **버퍼 오버플로** | 1.23.0 ~ 1.31.10 |
| **CVE-2026-141133** | `$document_root` 변수로 워커의 초기화되지 않은 메모리 노출 | 0.7.44 ~ 1.31.10 |
| **CVE-2026-141135** | HTTP/3 + OCSP 스테이플링/`ssl_ocsp` 사용 시 use-after-free | 1.25.0 ~ 1.31.10 |
| **CVE-2026-141138** | `ngx_http_mp4_module`의 조작된 mp4 처리 시 **버퍼 오버플로** | 1.21.4 ~ 1.31.10 |

추가로 직전 보안 라운드(2026-11-18, 1.31.9 / 1.30.7)에서는 HTTP/2 흐름 제어 메모리 손상(**CVE-2026-123007**)과 `alias`+`try_files` 버퍼 오버플로(**CVE-2026-125283**) 등 10건이 수정됐습니다. 11월 패치를 건너뛴 서버도 이번 12월 버전으로 한 번에 올리면 함께 해결됩니다.

### 3.3 버전 확인

```bash
nginx -v          # nginx version: nginx/1.30.9
nginx -V          # configure arguments, 동적 모듈 목록 확인
nginx -T | grep -E 'pid |server_tokens|underscores_in_headers'   # 설정 경로·주요 지시어
```

### 3.4 공식 저장소 기준 패치 — RHEL / Rocky / AlmaLinux

nginx.org 공식 문서의 RHEL 계열 저장소는 `/etc/yum.repos.d/nginx.repo`에 `nginx-stable`(enabled=1)과 `nginx-mainline`(enabled=0)을 함께 정의합니다.

```ini
[nginx-stable]
name=nginx stable repo
baseurl=https://nginx.org/packages/centos/$releasever/$basearch/
gpgcheck=1
enabled=1
gpgkey=https://nginx.org/keys/nginx_signing.key
module_hotfixes=true

[nginx-mainline]
name=nginx mainline repo
baseurl=https://nginx.org/packages/mainline/centos/$releasever/$basearch/
gpgcheck=1
enabled=0
gpgkey=https://nginx.org/keys/nginx_signing.key
module_hotfixes=true
```

```bash
sudo dnf update nginx                       # stable 기준
# mainline으로 전환하려면: sudo yum-config-manager --enable nginx-mainline
sudo nginx -t                               # 문법 검사
sudo systemctl reload nginx                 # 설정 반영
# 바이너리 교체 반영: 아래 3.6의 USR2 또는 systemctl restart
```

### 3.5 공식 저장소 기준 패치 — Ubuntu / Debian

```bash
# nginx.org 공식 키·저장소 (이미 설정돼 있다면 생략)
curl https://nginx.org/keys/nginx_signing.key | gpg --dearmor \
  | sudo tee /usr/share/keyrings/nginx-archive-keyring.gpg >/dev/null
echo "deb [signed-by=/usr/share/keyrings/nginx-archive-keyring.gpg] \
https://nginx.org/packages/ubuntu `lsb_release -cs` nginx" \
  | sudo tee /etc/apt/sources.list.d/nginx.list
# mainline은 위 URL에 /mainline/을 넣습니다.
printf "Package: *\nPin: origin nginx.org\nPin: release o=nginx\nPin-Priority: 900\n" \
  | sudo tee /etc/apt/preferences.d/99nginx

sudo apt update
sudo apt install --only-upgrade -y nginx
sudo nginx -t
```

Ubuntu 기본 저장소의 `nginx`를 쓰는 경우 버전 체계가 nginx.org와 다르고(예: `1.24.0-2ubuntu7.x`), 보안 수정은 USN으로 백포트됩니다. `apt changelog nginx`로 CVE 수정 여부를 확인하세요.

### 3.6 패치 후 검증과 무중단 반영

```bash
sudo nginx -t                 # "syntax is ok / test is successful"
sudo systemctl reload nginx   # HUP: 설정 재적용 + 새 워커 교체 (프로세스는 유지)
```

`nginx -s reload`(HUP)는 **설정 파일만** 다시 읽어 새 워커를 띄우는 신호입니다. 패키지 업그레이드로 바이너리가 바뀐 경우에는 `systemctl restart nginx`(짧은 순단) 또는 **바이너리 온더플라이 업그레이드(USR2)**를 사용합니다. 공식 문서의 절차는 다음과 같습니다.

```bash
# 1) 새 바이너리(패키지 업그레이드로 이미 교체됨)로 새 마스터 시작
sudo kill -USR2 "$(cat /run/nginx.pid)"
sleep 1
ps -ef | grep nginx | grep -E 'master|worker'    # 마스터 2개·워커 2세대 확인

# 2) 구 마스터의 워커를 그레이스풀하게 종료
sudo kill -WINCH "$(cat /run/nginx.pid.oldbin)"

# 3) 정상 동작 확인 후 구 마스터 종료
sudo kill -QUIT "$(cat /run/nginx.pid.oldbin)"

# 4) 최종 확인
nginx -v
```

- **USR2 직후 롤백**(2·3단계 전): `sudo kill -HUP "$(cat /run/nginx.pid.oldbin)"`로 구 마스터의 워커를 되살리고, `sudo kill -QUIT "$(cat /run/nginx.pid)"`로 새 마스터를 내립니다.
- **패키지 롤백**: `sudo dnf history undo <ID>` / `sudo apt install nginx=<이전버전>`.
- **버전 헤더 숨김**: `nginx.conf`의 `http {}` 블록에 `server_tokens off;`를 둡니다.

## 4. Apache Tomcat — 11.0.30 / 10.1.63 / 9.0.125

### 4.1 지원 브랜치와 EOS — 9.0은 2027-03-31이 마감

Tomcat 공식 "Which Version" 페이지 기준 2026-12-24 현재 지원 상태는 다음과 같습니다.

| 브랜치 | 구현 스펙 | 최신 버전 | 최소 Java | 지원 종료(EOS) |
| --- | --- | --- | --- | --- |
| **11.0.x** | Servlet 6.1, JSP 4.0, EL 6.0 등 (Jakarta EE 11) | **11.0.30** | Java 17 이상 | 공지 없음 |
| **10.1.x** | Servlet 6.0, JSP 3.1, EL 5.0 등 (Jakarta EE 10) | **10.1.63** | Java 11 이상 | 공지 없음 |
| **9.0.x** | Servlet 4.0, JSP 2.3, EL 3.0 등 (Java EE 8) | **9.0.125** | Java 8 이상 | **2027-03-31** |

지원이 끝난(EOL/Unsupported) 브랜치는 다음과 같습니다.

| 브랜치 | 최종 버전 | 지원 종료 |
| --- | --- | --- |
| 10.0.x | 10.0.27 | 2022-10-31 |
| 8.5.x | 8.5.100 | 2024-03-31 |
| 8.0.x | 8.0.53 | 2018-06-30 |
| 7.0.x | 7.0.109 | 2021-03-31 |

**9.0.x는 2027년 3월 31일 EOS**가 공식 공지됐고, 그 뒤에는 **9.1.x 연장 지원 브랜치**가 이어집니다(단, APR/Native Connector는 9.1.x에서 빠지고, 9.1.x의 EOS는 미정·최소 12개월 전 공지). 9.0.x를 아직 쓰는 조직은 **2027년 3월 전에 10.1/11.0으로 넘어가거나 9.1.x로 연장**하는 계획을 지금 세워야 합니다. EOL 브랜치는 이번 12월 보안 수정은커녕 앞으로 나오는 CVE도 검증·수정 대상에서 빠집니다.

### 4.2 2026년 12월 보안 수정 — 11.0.30 / 10.1.63 / 9.0.125

2026-12-08~09에 나온 세 릴리스(보안 공개는 12-15)는 세 브랜치에 동일한 결함들을 반영했습니다. **11.0.30에는 18건(Critical 1, Important 9, Moderate 2, Low 6)**의 CVE가 포함됐습니다. 핵심은 다음과 같습니다.

| CVE | 등급 | 내용 |
| --- | --- | --- |
| **CVE-2026-133325** | **Critical** | 클러스터가 **TLS 1.3 + TLS-PSK**로 보호될 때 피어 검증이 빠져 **미인증 노드가 클러스터에 가입**할 수 있음. 11.0.28~11.0.29, 10.1.62, 9.0.124가 영향. 수정 전에는 **TLS 1.2로 전환**을 권고했고, 이번 릴리스에서 수정 |
| **CVE-2026-140028** | Important | TLS 모드 클러스터가 UDP로 온 암호화되지 않은 채널 메시지를 처리(무결성 검증 미흡) |
| **CVE-2026-135329** | Important | **AJP 커넥터 요청 밀수(request smuggling)** |
| **CVE-2026-135281** | Important | AJP 응답 믹스업 — 논블로킹 대용량 쓰기가 다음 요청 응답 사이로 본문을 쪼개 데이터가 섞일 수 있음 |
| **CVE-2026-137918** | Important | 실행 대기 중 리셋된 HTTP/2 스트림이 큐에서 빠지지 않아 메모리 누수 |
| **CVE-2026-136989** | Important | 비동기 처리 중 HTTP/2 스트림이 닫히면 **요청/응답 믹스업**으로 다른 사용자 데이터가 섞일 수 있음 |
| **CVE-2026-137115** | Important | `AsyncContext.dispatch()` 처리 중 연결 누수 |
| **CVE-2026-135103** | Important | h2c 연결 preface를 기다리는 데 타임아웃이 없어 DoS |
| **CVE-2026-133868** | Important | 비동기 처리 중 HTTP/2 스트림 오류 시 `StreamProcessor` 누수로 DoS |
| **CVE-2026-132614** | Important | HTTP/2 sendfile 쓰기 타임아웃 후 연결이 열린 채 남아 연결 고갈 DoS |
| **CVE-2026-136767** | Low | 홑 개행(bare LF) 처리로 인한 HTTP 요청 밀수 |
| **CVE-2026-94232** | Moderate | 엄격 SNI 검증을 절대 도메인(FQDN)으로 우회 |

이번 묶음의 공통점은 **HTTP/2·AJP·클러스터(TLS-PSK/TLS 모드) 쪽 결함이 많다**는 것입니다. AJP를 쓰지 않더라도 HTTP/2 업그레이드 프로토콜을 켜 둔 서버가 적지 않으므로(`grep -i 'UpgradeProtocol\|Http2' $CATALINA_HOME/conf/server.xml`로 확인), 관련 수정이 있는 11.0.30 / 10.1.63 / 9.0.125로 올려야 합니다. 단, **10.0.x·8.5.x·7.0.x는 이번 수정이 제공되지 않습니다.**

### 4.3 버전 확인

```bash
# Linux
$CATALINA_HOME/bin/version.sh
# 예: Server version: Apache Tomcat/10.1.62 , JVM Version: 21.0.13

# Windows
%CATALINA_HOME%\bin\version.bat

# 패키지 설치형
rpm -q tomcat        # RHEL 계열
dpkg -l | grep tomcat # Debian/Ubuntu
```

`version.sh` 출력에서 **Server version·JVM Version**을 함께 확인하는 습관이 좋습니다(5.6의 Java4Shell처럼 WAS 버전은 최신인데 JDK만 구버전인 경우가 있습니다).

### 4.4 마이너 패치 절차 — 백업 → 교체 → 설정 검증 → 기동 확인

Tomcat은 **개별 취약점에 대한 바이너리 패치를 제공하지 않고**, 수정이 포함된 버전으로 올리라고 공식 안내합니다. `10.1.62 → 10.1.63` 같은 마이너 패치는 아래 순서로 진행합니다.

```bash
# 1) 백업 (홈 디렉터리 전체 또는 conf·webapps·bin·lib)
export CATALINA_HOME=/opt/apache-tomcat-10.1.62
sudo tar czf /backup/apache-tomcat-10.1.62-$(date +%F).tgz -C /opt apache-tomcat-10.1.62

# 2) 새 버전 전개 (다운로드: dlcdn.apache.org/tomcat/tomcat-10/v10.1.63/... 에서 GPG·SHA-512 검증 후 압축 해제)
sudo tar xzf apache-tomcat-10.1.63.tar.gz -C /opt
sudo chown -R tomcat:tomcat /opt/apache-tomcat-10.1.63

# 3) 기존 설정·배포물 복사 (새 기본 conf와 diff로 비교 권장)
sudo cp -a /opt/apache-tomcat-10.1.62/conf/. /opt/apache-tomcat-10.1.63/conf/
sudo cp -a /opt/apache-tomcat-10.1.62/webapps/. /opt/apache-tomcat-10.1.63/webapps/
#    lib/에 직접 넣었던 JDBC 드라이버·커스텀 JAR만 골라 복사
#    (새 버전의 catalina.jar·tomcat-*.jar를 옛 파일로 덮어쓰지 않도록 이름이 없는 것만)
for j in /opt/apache-tomcat-10.1.62/lib/*.jar; do
  [ -e "/opt/apache-tomcat-10.1.63/lib/$(basename "$j")" ] || sudo cp -a "$j" /opt/apache-tomcat-10.1.63/lib/
done
sudo diff -ru /opt/apache-tomcat-10.1.62/conf /opt/apache-tomcat-10.1.63/conf | less

# 4) 설정 검증 (server.xml 파싱)
/opt/apache-tomcat-10.1.63/bin/catalina.sh configtest

# 5) 심볼릭 링크 스위칭으로 전환 (CATALINA_HOME=/opt/tomcat 구조에서)
sudo ln -sfn /opt/apache-tomcat-10.1.63 /opt/tomcat
sudo systemctl restart tomcat

# 6) 기동 확인
/opt/tomcat/bin/version.sh
sudo tail -n 100 /opt/tomcat/logs/catalina.out
curl -sI https://your-app.example.com/ | head -1
```

- **방법 A(추천): 새 홈 디렉터리 + 심볼릭 링크 스위칭** — 이전 디렉터리를 그대로 남겨 두므로 롤백이 `ln -sfn /opt/apache-tomcat-10.1.62 /opt/tomcat` + 재기동으로 끝납니다.
- **방법 B: `bin/`·`lib/`만 교체** — 디스크·배포 자동화가 단순한 대신, 롤백용으로 `bin.bak`·`lib.bak`를 먼저 만들어야 하고 기존 `lib/`에 추가한 JAR이 누락되지 않도록 주의합니다.
- **주의**: 실행 중인 JVM은 이미 로드한 클래스를 계속 쓰므로 **반드시 재기동**해야 새 JAR이 반영됩니다. 클러스터(다중 인스턴스)라면 L4/L7에서 노드를 빼고 → 패치 → 기동 확인 → 다시 투입하는 **롤링** 순서로 진행합니다.
- **롤백**: 심볼릭 링크를 이전 버전으로 되돌리거나 백업 tar을 복원한 뒤 재기동합니다.

### 4.5 메이저 업그레이드 주의 — 9.0 → 10.1/11.0은 `javax` → `jakarta`

9.0.x에서 10.1.x·11.0.x로 넘어가는 것은 단순 버전 숫자 변경이 아니라 **패키지 이름 공간 변경**입니다. Tomcat 10부터 Jakarta EE로 전환되면서 애플리케이션 코드·라이브러리·JSP 태그가 모두 `javax.*` → `jakarta.*`로 바뀝니다.

| 항목 | 9.0.x | 10.1.x | 11.0.x |
| --- | --- | --- | --- |
| 서블릿 스펙 | Servlet 4.0 | Servlet 6.0 | Servlet 6.1 |
| 네임스페이스 | `javax.*` | `jakarta.*` | `jakarta.*` |
| 최소 Java | Java 8 | Java 11 | Java 17 |

- **코드**: `import javax.servlet.*` → `import jakarta.servlet.*`, `javax.servlet.jsp.*`, `javax.websocket.*` 등 전부 치환.
- **설정**: `web.xml`의 스키마 버전(예: 4.0 → 6.0)과 JSP 태그라이브러리 URI 확인.
- **의존성**: Spring 6+, Hibernate 6+, Jackson 등 Jakarta 네임스페이스를 지원하는 버전으로 함께 올려야 합니다.
- Apache는 **Jakarta EE 마이그레이션 도구**(`apache/tomcat-jakartaee-migration`)를 제공합니다. 바이트코드·WAR를 일괄 변환할 수 있지만, 변환 후 반드시 스테이징에서 통합 테스트를 해야 합니다.
- 9.0.x를 2027-03-31 전에 정리할 계획이라면, 마이그레이션 리드타임(수개월)을 고려해 **지금 10.1.x 또는 11.0.x로의 전환 프로젝트를 시작**하는 편이 안전합니다.

### 4.6 버전 정보 노출 줄이기 (`server.xml`)

```xml
<Host name="localhost" appBase="webapps" unpackWARs="true" autoDeploy="true">
  <Valve className="org.apache.catalina.valves.ErrorReportValve"
         showReport="false" showServerInfo="false" />
</Host>
```

기본 에러 페이지의 `Server version`·스택 정보 노출을 끕니다. 함께 점검할 기본 보안 설정은 다음과 같습니다.

- 기본 웹앱(`manager`, `host-manager`, `docs`, `examples`)은 운영 서버에서 제거하거나 접근 제한.
- AJP 커넥터는 쓰지 않으면 비활성(최신 Tomcat은 기본 비활성), 쓰더라도 `secretRequired`·`address` 제한.
- Tomcat은 root로 실행하지 말고 전용 계정으로 구동.
- `server.xml`의 `Server` 셧다운 포트(`8005`)는 접근 제한 또는 비활성.

## 5. 무료/오픈소스 WAS 4종 — Jetty · WildFly · Open Liberty · Payara Community

### 5.1 한눈에 보는 비교 (2026-12-24 기준)

| 제품 | 최신 버전 | 지원/EOS 현황 | 버전 확인 | 패치 핵심 포인트 |
| --- | --- | --- | --- | --- |
| **Eclipse Jetty** | **12.1.16** (2026-12-04) / 12.0.42 | 12.x만 커뮤니티 지원. **9.4·10.0·11.0은 EOL** (11.0.26 / 10.0.26 / 9.4.58.v20250814 최종) | `java -jar $JETTY_HOME/start.jar --version` | 최신 12.1.x(≥12.1.14)로 교체. CVE-2026-95533(High, 12-01)은 12.1.14·12.0.40에서 수정 |
| **WildFly** | **42.0.1.Final** (2026-12-03), 43 Beta (2026-12-17) | 3~4개월마다 메이저, 각 메이저에 마이크로 1회. **새 메이저 공개 후 이전 계열은 버그픽스 종료** → 41 이하 미지원 | `$JBOSS_HOME/bin/standalone.sh --version`, `jboss-cli.sh -c ":product-info"` | 새 zip 전개 후 `standalone/configuration`·`deployments` 유지. Java4Shell 대응 패치 JDK 포함 이미지 적용 |
| **Open Liberty** | **26.0.0.11** (2026-11-03), 26.0.0.12-beta (2026-11-30) | 월 단위 GA 릴리스. 최신 GA가 곧 보안 기준 | `$WLP_HOME/bin/productInfo version` | 월간 GA로 올리기. zero-migration 설계라 설정은 그대로 사용. Java SE 8~27 지원 |
| **Payara Community** | **7.2026.12** (2026-12-09) | 월 단위 릴리스(7.2026.x). **Community 6·5·4는 지원 종료**(다운로드만 가능) | `payara7/bin/asadmin version --verbose` | 월간 릴리스 7.2026.12로 올리기. Java 21/25, Jakarta EE 11, MicroProfile 7.1 |

### 5.2 Eclipse Jetty — 12.1.16, 9.4/10/11은 EOL

Jetty 공식 다운로드 페이지는 **12.1.16(2026-12-04)**과 **12.0.42**를 최신으로 안내하고, 11.0.26·10.0.26·9.4.58.v20250814는 **(EOL)** 표시를 붙여 둡니다. Jetty 12가 커뮤니티 지원 버전이며, 9.4/10/11은 유료 지원(Webtide Professional Services) 없이는 보안 수정을 받지 못합니다.

**2026년 Jetty 보안 권고 중 최근 항목:**

| 공개일 | CVE | 등급 | 영향 버전 | 수정 버전 |
| --- | --- | --- | --- | --- |
| 2026-12-01 | **CVE-2026-95533** | High | ≤9.4.65, ≤10.0.33, ≤11.0.33, ≤12.0.39, ≤12.1.13 | 12.0.40, 12.1.14 (9.4.66/10.0.34/11.0.34는 별도 확인) |
| 2026-10-15 | **CVE-2026-19863** | Critical | ≤12.1.12 | 12.1.13 |
| 2026-10-15 | CVE-2026-77711, CVE-2026-76184, CVE-2026-18660, CVE-2026-18661 | High | ≤12.1.11~12 | 12.1.12~13 |
| 2026-09-08 | CVE-2026-12611, CVE-2026-19203, CVE-2026-19204 | High | ≤12.1.11 | 12.1.11~12 |

CVE-2026-95533는 Jetty의 JSON 파싱 유틸리티(`jetty-util-ajax`)에서 깊이 중첩된 입력으로 `StackOverflowError`를 일으키는 결함으로 설명됩니다. **12.1.14 이상(또는 12.0.40 이상)으로 올리면 10월 Critical과 12월 High가 함께 해결**됩니다. Jetty는 `$JETTY_HOME`(배포본)과 `$JETTY_BASE`(설정·웹앱)가 분리돼 있으므로, 새 `jetty-home` 압축을 풀고 `start.jar` 경로만 교체하거나 `$JETTY_HOME`을 새 버전으로 바꾼 뒤 재기동하면 됩니다.

### 5.3 WildFly — 42.0.1.Final, "이전 메이저는 곧 미지원"

WildFly 프로젝트는 3~4개월마다 메이저/마이너를 내고, 각 메이저에 대해 **마이크로 버그픽스 릴리스를 1회만** 제공합니다. 새 메이저가 나오면 이전 계열의 버그픽스는 중단됩니다. 2026-12-03 **WildFly 42.0.1.Final**이 나왔고, 2026-12-17에는 **WildFly 43 Beta**가 공개됐습니다. 즉 현재 유지되는 계열은 42이고, 41 이하는 원칙적으로 미지원입니다.

이번 달의 특별 이슈는 **Java4Shell(CVE-2026-114938)**입니다. WildFly는 일부 요청 처리에서 Java SE의 Base64 디코더를 사용하기 때문에, JDK가 패치되지 않은 서버는 영향을 받습니다. WildFly 팀은 2026-11-23 **패치된 Java SE(Temurin)를 포함한 컨테이너 이미지**를 공개했습니다(41.0.1과 42.0.0의 `-1-jdk25`/`-1-jdk21` 태그, 42.0.1 이미지도 패치 JDK 포함 예정). WildFly 공지의 위험 조건은 다음과 같습니다.

- JDK 17.0.6 이후의 **패치되지 않은 Java SE**(21·25 포함)를 사용 중
- 호스트/VM이 x86-64에서 **AVX-512 VBMI**를 Java에 노출
- Base64 intrinsic이 켜져 있고 `-XX:UseAVX=2`로 AVX2 제한을 하지 않음

CPU 조건은 다음 명령으로 확인합니다.

```bash
grep -m1 '^flags' /proc/cpuinfo | grep -qw avx512vbmi && echo 'AVX-512 VBMI available'
```

패치 전 임시 완화책은 WildFly 측이 Red Hat 권장으로 소개한 **`-XX:-UseBASE64Intrinsics`** 플래그입니다.

```bash
# 베어메탈/VM: JDK_JAVA_OPTIONS로 일괄 적용
export JDK_JAVA_OPTIONS="-XX:-UseBASE64Intrinsics"
$JBOSS_HOME/bin/standalone.sh

# 컨테이너: Dockerfile 또는 실행 시 환경변수
# FROM quay.io/wildfly/wildfly
# ENV JDK_JAVA_OPTIONS="-XX:-UseBASE64Intrinsics"
```

다만 이는 **JDK를 패치할 때까지의 임시 조치**이므로, 각 벤더의 Java SE 패치 빌드(5.6의 JDK 정리 참고)를 적용하는 것이 근본 해결입니다.

### 5.4 Open Liberty — 26.0.0.11, 월 단위 GA

Open Liberty는 매월 GA 릴리스를 내는 월간 릴리스 모델입니다. 2026-11-03 **26.0.0.11**이 최신 GA이고, 11-30에는 다음 달 프리뷰인 **26.0.0.12-beta**가 공개됐습니다(2026-12-24 시점에는 26.0.0.12 GA 미공개). 26.0.0.11에서는 서버의 정지(quiesce) 타임아웃 설정과 로그인 오류 페이지의 외부 호스트 리다이렉트 차단 강화가 들어갔고, 26.0.0.10에서 Java 27 지원이 추가됐습니다. Open Liberty는 "zero migration"을 설계 목표로 하므로 **런타임(`wlp`)만 새 버전으로 교체하면 서버 설정(`server.xml`)을 그대로 쓸 수 있습니다.**

```bash
# 버전 확인
$WLP_HOME/bin/productInfo version
# 패치: 새 openliberty-26.0.0.11.zip 전개 → 기존 usr/ (서버 설정·앱) 유지 → 재기동
```

### 5.5 Payara Community — 7.2026.12, 6·5·4는 지원 종료

Payara Community는 **날짜 기반 버전(7.2026.12 = 2026년 12월)**으로 매월 릴리스합니다. 2026-12-09 **7.2026.12**가 공개됐고, Java 21과 Java 25에서 동작하며 Jakarta EE 11 플랫폼·Web Profile, MicroProfile 7.1을 구현합니다. **Community 6·5·4는 더 이상 지원·업데이트되지 않고**(Maven 저장소에서 다운로드만 가능), 현재는 7 라인만 보안 패치를 받습니다. 참고로 Payara Community는 Azul Payara Community라는 이름으로 **payara.org**에 새 보금자리를 옮겼습니다.

7.2026.12에 포함된 보안 수정 5건은 다음과 같습니다.

| 이슈 | 내용 |
| --- | --- |
| FISH-14151 | Admin REST 로그 조회 엔드포인트 **경로 탐색(Path Traversal)** |
| FISH-14853 | 관리자 페이로드 업로드 **경로 탐색(Path Traversal)** |
| FISH-14432 | Transfer-Encoding 비준수로 인한 **HTTP/1.1 요청 밀수** |
| FISH-14433 | **HTTP/2 제어 프레임 플러드** 서비스 거부 |
| FISH-14434 | **HTTP/2 Rapid Reset** 서비스 거부 |

추가로 SSH 노드 비밀번호가 로그에 평문으로 찍히는 문제(FISH-15002), HTTP/2 스트림 누수(FISH-15084), `restart-deployment-group` 후 인스턴스가 죽는 문제(FISH-14179)도 수정됐습니다. 패치는 새 배포본을 풀고 기존 도메인(`domains/<도메인>`) 설정을 유지한 채 재기동하거나, 컨테이너 이미지 태그를 `payara/server-full:7.2026.12-jdk25`처럼 **버전 고정**해 배포합니다(`latest`는 매달 움직이므로 운영에서 비권장).

### 5.6 참고 — JDK/JRE 보안 패치 주기와 Java4Shell

WAS·웹서버만큼 중요한 것이 **JDK**입니다. Oracle Java SE는 매년 1·4·7·10월 분기 **CPU(Critical Patch Update)**를 내고, 필요하면 분기 사이에 **CSPU**를 추가로 배포합니다. 2026년 11월 17일에도 CSPU가 나왔는데, 여기에 **Java4Shell(CVE-2026-114938)** 수정이 포함됐습니다.

- **결함**: JVM의 AVX-512 하드웨어 가속 Base64 디코더가 `=` 패딩을 잘못 처리해 출력 버퍼 바깥으로 메모리를 덮어쓰는 힙 버퍼 오버플로. 원격·미인증 공격자가 조작된 Base64 입력으로 **메모리 노출 또는 원격 코드 실행**이 가능합니다.
- **조건**: x86-64 CPU 중 **AVX-512 VBMI** 지원(Intel Sapphire Rapids·Emerald Rapids·Granite Rapids·Ice Lake 계열, AMD Zen 4 이상). ARM64는 영향 없음. OpenJDK 취약점 그룹은 **Java 17.0.6 이상**과 21·25·27 라인을 영향 버전으로 명시했습니다(Java 8 표준 빌드·11은 OpenJDK 어드바이저리 영향 목록에 없음).
- **수정 빌드(Oracle/OpenJDK·Temurin)**: **17.0.21.1, 21.0.13.1, 25.0.5.1, 27.0.1.1**(Oracle Java SE 8 Enterprise Performance Pack은 8u513-perf). 배포판별 빌드 번호는 벤더 어드바이저리를 확인해야 합니다(예: Amazon Corretto 17.0.21.1.2 등, Red Hat은 RHSB-2026-018로 추적).
- **임시 완화**: JDK 패치가 즉시 불가능하면 `-XX:-UseBASE64Intrinsics`(Red Hat 선호) 또는 `-XX:UseAVX=2`. **완화책은 패치가 아닙니다.**

> **금융권·기업 실무 관점**: WAS·웹서버·JDK 세 축을 각각 따로 관리하면 이번처럼 "Tomcat은 11.0.30인데 JDK가 21.0.13.0.3이라 Java4Shell에 노출" 같은 구멍이 생깁니다. 자산 대장에 **제품 버전, JDK 빌드, EOS 날짜, 다음 패치 예정일**을 함께 들고 다니는 것이 기본입니다.

## 6. 운영 서버 패치 전·후 실무 체크리스트

### 6.1 패치 전 (사전 준비)

| 단계 | 할 일 | 확인 명령 / 예시 |
| --- | --- | --- |
| 1. 자산 파악 | 웹서버·WAS·JDK·OpenSSL 버전과 EOS 여부 전수 조사 | `httpd -v`, `nginx -v`, `version.sh`, `productInfo version`, `asadmin version`, `openssl version` |
| 2. 권고문 확인 | 이번 CVE가 **내 설정·기능을 쓰는지** 판단(예: HTTP/2, AJP, Authn/Socache, `underscores_in_headers`) | 벤더 보안 페이지·NVD·CVSS |
| 3. 백업 | 설정·바이너리·모듈·배포물·인증서·DB(해당 시) 백업 | `tar czf /backup/…-$(date +%F).tgz …` |
| 4. 스테이징 검증 | 동일 구성에서 업그레이드·회귀 테스트 | 테스트 케이스·헬스체크 |
| 5. 의존성 확인 | **JDK 빌드**, OpenSSL/APR/NSS, 서드파티 DSO·JAR, 컨테이너 베이스 이미지 | `java -version`, `openssl version`, `httpd -M`, `nginx -V` |
| 6. 롤백 계획 | 이전 버전 보관·복원 절차·판단 기준(에러율/지연) 문서화 | 이전 패키지·디렉터리·이미지 태그 보관 |
| 7. 창구 확보 | 유지보수 시간·트래픽이 적은 시간대·이중화 노드 드레인(제거) | 롤링: L4/L7에서 노드 제외 |
| 8. 모니터링 | 에러율·지연·연결 수·로그 알림 임계치 준비 | 대시보드·알림 |

### 6.2 패치 중·후 (실행과 검증)

- [ ] 패키지/아카이브 **서명·체크섬**(GPG, SHA-512) 검증 후 설치
- [ ] 적용 전 **`apachectl configtest` / `nginx -t` / `catalina.sh configtest`**로 설정 문법 검사
- [ ] 재기동은 **무중단 우선**(httpd `graceful-stop→start`, nginx `USR2→WINCH→QUIT`, Tomcat 클러스터 롤링)
- [ ] 바이너리 버전이 실제로 바뀌었는지 확인(`httpd -v`, `nginx -v`, `version.sh`, `java -version`)
- [ ] 서비스 상태·로그(`error_log`, `error.log`, `catalina.out`)에서 오류·스택트레이스 확인
- [ ] 주요 URL **HTTP 200·헬스체크**, 응답 시간·에러율 정상 범위 확인
- [ ] **버전 헤더 숨김** 유지(httpd `ServerTokens Prod`, nginx `server_tokens off`, Tomcat `ErrorReportValve`)
- [ ] 이전 버전·롤백본 보관, 작업 이력 기록(티켓·변경관리)

```bash
# httpd
apachectl configtest && systemctl restart httpd && httpd -v
# nginx
nginx -t && systemctl restart nginx && nginx -v
# Tomcat
$CATALINA_HOME/bin/catalina.sh configtest && systemctl restart tomcat && $CATALINA_HOME/bin/version.sh
# 스모크 테스트
curl -sI https://www.example.com/ | head -3
curl -s -o /dev/null -w '%{http_code} %{time_total}s\n' https://www.example.com/
```

### 6.3 놓치기 쉬운 포인트

1. **"업그레이드 = 끝"이 아니다** — WAS 버전을 올려도 JDK가 구버전이면 Java4Shell 같은 JVM 취약점은 그대로입니다. 패키지 업그레이드 후 **`java -version`까지 반드시 확인**합니다.
2. **OpenSSL·APR 같은 네이티브 의존성** — TLS 관련 CVE는 `mod_ssl`·nginx TLS 스택(OpenSSL) 어느 쪽에서도 나옵니다. `openssl version`과 배포판 보안 업데이트를 함께 챙기세요.
3. **EOS·EOL 자산은 "돌아가지만 수정이 안 오는" 상태** — Tomcat 9.0(2027-03-31), Jetty 9.4/10/11, Payara 5/6, WildFly 41 이하, httpd 2.2는 정상 동작해도 보안 수정 대상에서 빠져 있습니다. **EOS 임박 자산은 버전 업그레이드 프로젝트로 별도 등록**해야 합니다.
4. **설정에 따라 노출이 달라진다** — 이번 Apache CVE-2026-137827은 HTTP/2 + 역방향 DNS 조회 설정에서, nginx CVE-2026-141132는 `underscores_in_headers` 사용 시, Tomcat CVE-2026-133325는 TLS-PSK 클러스터에서만 트리거됩니다. **자산별 설정을 확인해 실제 위험도를 판단**하고, 가능한 기능은 줄여 쓰세요.
5. **컨테이너 이미지 태그를 고정**하세요 — `:latest`는 매달 바뀝니다. `payara/server-full:7.2026.12-jdk25`, `quay.io/wildfly/wildfly:42.0.1.Final-1-jdk25`처럼 **버전·JDK를 함께 명시**하면 재현성과 감사 대응이 쉬워집니다.

## 7. 오늘의 실무 포인트 (인사이트)

이번 달은 Apache httpd `mod_http2` RCE(Critical), Tomcat 클러스터 TLS-PSK 인증 우회(Critical), nginx 6건, Java4Shell(Critical)이 한꺼번에 겹친 "패치 캘린더의 고점"이었습니다. 보안 사고의 상당수는 제로데이보다 **EOS 브랜치(2.2, Tomcat 8.5/10.0, Jetty 9.4/10/11, Payara 5/6, WildFly 41 이하)와 구버전 JDK**에서 먼저 터지기 때문에, 자산 대장에 제품 버전과 EOS 날짜를 필수 필드로 두고 분기 CPU 일정에 맞춰 정기 패치 창구를 고정하는 것이 금융권·기업 실무의 기본기입니다. 버전 헤더 숨김은 보조 조치일 뿐 패치 대체가 아니라는 점도 잊지 마세요.

## 8. 공식 릴리즈·보안 권고 링크 모음

**Apache HTTP Server**
- 다운로드·최신 릴리스: [https://httpd.apache.org/download.cgi](https://httpd.apache.org/download.cgi)
- 2.4 취약점 목록(2.4.72 수정 내역): [https://httpd.apache.org/security/vulnerabilities_24.html](https://httpd.apache.org/security/vulnerabilities_24.html)
- 2.2 취약점 목록(2017-12 EOL 공지): [https://httpd.apache.org/security/vulnerabilities_22.html](https://httpd.apache.org/security/vulnerabilities_22.html)
- 중지·재시작(그레이스풀 절차): [https://httpd.apache.org/docs/2.4/stopping.html](https://httpd.apache.org/docs/2.4/stopping.html)

**Nginx**
- 다운로드: [https://nginx.org/en/download.html](https://nginx.org/en/download.html)
- 보안 권고: [https://nginx.org/en/security_advisories.html](https://nginx.org/en/security_advisories.html)
- CHANGES(1.31.11/1.30.9 수정 내역): [https://nginx.org/en/CHANGES](https://nginx.org/en/CHANGES)
- 공식 Linux 패키지: [https://nginx.org/en/linux_packages.html](https://nginx.org/en/linux_packages.html)
- 제어·업그레이드(USR2): [https://nginx.org/en/docs/control.html](https://nginx.org/en/docs/control.html)

**Apache Tomcat**
- 지원 버전·EOS 일정: [https://tomcat.apache.org/whichversion.html](https://tomcat.apache.org/whichversion.html)
- 보안 권고 포털: [https://tomcat.apache.org/security.html](https://tomcat.apache.org/security.html)
- 11.x 취약점: [https://tomcat.apache.org/security-11.html](https://tomcat.apache.org/security-11.html)
- 10.x 취약점: [https://tomcat.apache.org/security-10.html](https://tomcat.apache.org/security-10.html)
- 9.x 취약점: [https://tomcat.apache.org/security-9.html](https://tomcat.apache.org/security-9.html)
- 11.0 다운로드: [https://tomcat.apache.org/download-11.cgi](https://tomcat.apache.org/download-11.cgi)
- 9.0 EOS 안내: [https://tomcat.apache.org/tomcat-9.0.x-eos.html](https://tomcat.apache.org/tomcat-9.0.x-eos.html)
- 10.0 EOL 안내: [https://tomcat.apache.org/tomcat-10.0-eol.html](https://tomcat.apache.org/tomcat-10.0-eol.html)
- 8.5 EOL 안내: [https://tomcat.apache.org/tomcat-85-eol.html](https://tomcat.apache.org/tomcat-85-eol.html)
- Jakarta EE 마이그레이션 도구: [https://github.com/apache/tomcat-jakartaee-migration](https://github.com/apache/tomcat-jakartaee-migration)

**Eclipse Jetty**
- 다운로드·버전 상태: [https://jetty.org/download.html](https://jetty.org/download.html)
- 보안 권고: [https://jetty.org/security.html](https://jetty.org/security.html)

**WildFly**
- 공식 사이트: [https://www.wildfly.org/](https://www.wildfly.org/)
- WildFly 42.0.1.Final 릴리스: [https://www.wildfly.org/news/2026/12/03/WildFly-42-0-1-is-released/](https://www.wildfly.org/news/2026/12/03/WildFly-42-0-1-is-released/)
- WildFly와 Java4Shell(CVE-2026-114938): [https://www.wildfly.org/news/2026/11/20/WildFly-and-Java4Shell/](https://www.wildfly.org/news/2026/11/20/WildFly-and-Java4Shell/)
- 지원 정책: [https://www.wildfly.org/about/](https://www.wildfly.org/about/)

**Open Liberty**
- 블로그·릴리스 노트: [https://openliberty.io/blog/](https://openliberty.io/blog/)
- 26.0.0.11 릴리스: [https://openliberty.io/blog/2026/11/03/26.0.0.11.html](https://openliberty.io/blog/2026/11/03/26.0.0.11.html)
- GitHub 릴리스: [https://github.com/OpenLiberty/open-liberty/releases](https://github.com/OpenLiberty/open-liberty/releases)

**Payara Community**
- 다운로드: [https://payara.org/downloads/](https://payara.org/downloads/)
- 7.2026.12 릴리스 노트: [https://github.com/payara/Payara/releases/tag/payara-server-7.2026.12](https://github.com/payara/Payara/releases/tag/payara-server-7.2026.12)
- Azul Payara Community: [https://www.azul.com/downloads/azul-payara-community-edition/](https://www.azul.com/downloads/azul-payara-community-edition/)

**JDK / Java4Shell (CVE-2026-114938)**
- Canadian Centre for Cyber Security 권고(AL26-029): [https://www.cyber.gc.ca/en/alerts-advisories/al26-029-critical-vulnerability-impacting-oracle-java-cve-2026-114938](https://www.cyber.gc.ca/en/alerts-advisories/al26-029-critical-vulnerability-impacting-oracle-java-cve-2026-114938)
- Dynatrace 분석·수정 빌드 정리: [https://www.dynatrace.com/news/blog/java4shell-cve-2026-114938-which-java-runtimes-are-affected-and-how-to-fix-them/](https://www.dynatrace.com/news/blog/java4shell-cve-2026-114938-which-java-runtimes-are-affected-and-how-to-fix-them/)

> 버전·CVE·EOS 정보는 2026-12-24 기준 각 공식 페이지에서 확인한 내용입니다. 이후 릴리스로 수치가 바뀔 수 있으므로 실제 패치 전에는 반드시 각 벤더의 최신 권고를 다시 확인하세요.

#보안 #EOS #패치 #Apache #Nginx #Tomcat #Jetty #WildFly #OpenLiberty #Payara #Java4Shell #CVE #웹서버 #WAS
