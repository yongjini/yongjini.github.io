---
layout: post
title: "[Rust 실전 #3] thiserror·anyhow 에러 설계와 단위·통합 테스트 완전 정복"
description: "[Rust 실전 #3] Result<T, E>를 타입으로 다루는 Rust 에러 설계 가이드. 라이브러리용 thiserror와 애플리케이션용 anyhow의 .context로 원인을 추적하고, #[cfg(test)] 단위 테스트와 tests/ 통합 테스트로 검증합니다."
date: 2026-12-25 08:35:00 +0900
categories: ["Rust"]
tags: ["Rust", "에러처리", "thiserror", "anyhow", "테스트", "단위테스트", "통합테스트"]
image:
  path: /images/rust-ep03.png
---

> **Rust 실전 시리즈 #3** — 문법 기초는 [[Rust 기초 #0] 완전 초보를 위한 기본 문법·예제 가이드](https://blog.hoduri.com/rust-basics-syntax-00/), 소유권·빌림은 [[Rust 입문 #1] 소유권(Ownership)·빌림(Borrowing)·라이프타임 한 번에 감 잡기](https://blog.hoduri.com/rust-ownership-borrowing-01/), 파일 I/O·JSON·HTTP는 [[Rust 실전 #2] 파일 I/O·JSON·HTTP 요청으로 미니 CLI 도구 만들기](https://blog.hoduri.com/rust-io-http-cli-02/)에서 먼저 다졌습니다.

2편에서 파일·JSON·HTTP로 미니 CLI를 만들었다면, 이제 남은 건 **실패를 설계하는 일**입니다. 프로그램이 커질수록 "어디서 왜 실패했는지"를 얼마나 잘 설명하느냐가 유지보수 속도를 좌우합니다. Rust는 에러를 예외가 아닌 **타입(`Result<T, E>`)** 으로 다루기 때문에, 에러 종류를 enum으로 나누고 테스트로 못 박아 둘 수 있습니다.

이번 편에서는 `Result` 위에 **`thiserror`로 라이브러리용 에러 타입**을 만들고, **`anyhow`로 실행 파일에서 맥락(context)을 붙여** 원인을 추적한 뒤, `#[cfg(test)]` 단위 테스트와 `tests/` 통합 테스트로 검증하는 흐름을 다룹니다. 이 글의 모든 코드는 `rustc 1.100.1` · `cargo 1.100.1`(edition 2024)에서 실제로 컴파일·실행한 결과를 그대로 실었습니다. 외부 크레이트는 `thiserror 2.0.24`, `anyhow 1.0.105`(2026년 12월 기준)를 사용했습니다.

## 1. `Result<T, E>` 한 번 더 — 성공과 실패를 타입으로

Rust에는 예외(exception)가 없습니다. 실패할 수 있는 함수는 반환 타입에 `Result<T, E>`를 적고, 성공이면 `Ok(값)`, 실패면 `Err(에러)`를 돌려줍니다. 자주 쓰는 메서드만 정리하면 다음과 같습니다.

<div class="table-wrap" markdown="1">

| 메서드 | 동작 | 주로 쓰는 곳 |
| --- | --- | --- |
| `unwrap()` | `Ok`면 값, `Err`면 panic | 테스트, 작은 예제 |
| `expect("메시지")` | `Err`면 메시지를 붙여 panic | 테스트, "여기서 실패하면 버그"인 곳 |
| `unwrap_or(기본값)` | `Err`면 기본값 | 기본값으로 충분할 때 |
| `unwrap_or_else(클로저)` | `Err`면 클로저 결과 | 에러를 보고 기본값을 만들 때 |
| `map_err(클로저)` | `Err` 타입 변환 | 에러 타입을 맞출 때 |
| `ok()` / `err()` | `Option`으로 변환 | 에러를 잠시 무시할 때 |

</div>

직접 실행해 보면 `Result`와 `?` 연산자의 동작이 한눈에 들어옵니다. `examples/result_basics.rs` 파일을 만들고 실행합니다.

```rust
fn main() {
    // 성공과 실패 모두 Result로 돌아온다.
    let ok: Result<u8, _> = "42".parse::<u8>();
    let err: Result<u8, _> = "300".parse::<u8>();
    println!("ok  = {ok:?}");
    println!("err = {:?}", err.as_ref().unwrap_err());
    println!("err Display = {}", err.as_ref().unwrap_err());

    // 실패하면 기본값으로 대체
    let n = "42".parse::<u8>().unwrap_or(0);
    let bad = "x".parse::<u8>().unwrap_or(0);
    println!("unwrap_or = {n}, {bad}");

    // ? 연산자는 Err를 함수 밖으로 곧바로 전파한다.
    let doubled = |s: &str| -> Result<u16, std::num::ParseIntError> {
        Ok(s.parse::<u16>()? * 2)
    };
    println!("? 전파 = {:?}", doubled("21"));
    println!("? 전파 = {:?}", doubled("x21"));
}
```

```bash
cargo run -q --example result_basics
```

실행 결과입니다.

```text
ok  = Ok(42)
err = ParseIntError { kind: PosOverflow }
err Display = number too large to fit in target type
unwrap_or = 42, 0
? 전파 = Ok(42)
? 전파 = Err(ParseIntError { kind: InvalidDigit })
```

- `"300".parse::<u8>()`는 `u8`(0~255) 범위를 넘어 `PosOverflow`, `"x21"`은 숫자가 아니라 `InvalidDigit`입니다.
- `?`는 `Err(e)`를 만나면 **그 함수에서 곧바로 `Err(e.into())`를 반환**합니다. 그래서 `doubled("x21")`의 결과가 `Err(ParseIntError { kind: InvalidDigit })`로 나옵니다.
- `unwrap()`과 `expect()`는 실패하면 panic으로 프로그램을 멈춥니다. 테스트나 예제에서는 편하지만, 실서비스 코드에서는 `?`나 `match`로 호출자에게 넘기는 편이 안전합니다.

## 2. 표준 라이브러리만으로 커스텀 에러 enum 만들기

함수마다 제각각인 에러를 돌려주면 호출자는 에러를 구분할 수 없습니다. 그래서 보통 **한 모듈(또는 한 라이브러리)의 실패를 하나의 에러 enum으로 모읍니다**. 먼저 외부 크레이트 없이 표준 라이브러리만으로 만들어 보겠습니다. `examples/std_error.rs`입니다.

```rust
use std::error::Error;
use std::fmt;
use std::num::ParseIntError;

#[derive(Debug)]
enum ConfigError {
    MissingKey(String),
    InvalidPort(ParseIntError),
}

impl fmt::Display for ConfigError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            ConfigError::MissingKey(key) => write!(f, "필수 키가 없습니다: {key}"),
            ConfigError::InvalidPort(e) => write!(f, "포트 번호가 올바르지 않습니다: {e}"),
        }
    }
}

impl Error for ConfigError {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        match self {
            ConfigError::MissingKey(_) => None,
            ConfigError::InvalidPort(e) => Some(e),
        }
    }
}

impl From<ParseIntError> for ConfigError {
    fn from(e: ParseIntError) -> Self {
        ConfigError::InvalidPort(e)
    }
}

fn get_port(value: Option<&str>) -> Result<u16, ConfigError> {
    let raw = value.ok_or_else(|| ConfigError::MissingKey("port".to_string()))?;
    Ok(raw.parse::<u16>()?) // ?가 From<ParseIntError>를 불러 ConfigError가 된다
}

fn main() {
    println!("{:?}", get_port(Some("8080")));
    println!("{:?}", get_port(None));
    let err = get_port(Some("80x")).unwrap_err();
    println!("Display: {err}");
    println!("source : {}", err.source().unwrap());
}
```

```bash
cargo run -q --example std_error
```

```text
Ok(8080)
Err(MissingKey("port"))
Display: 포트 번호가 올바르지 않습니다: invalid digit found in string
source : invalid digit found in string
```

에러 타입 하나를 만들 때마다 네 가지가 필요합니다.

1. **`#[derive(Debug)]`** — `{:?}` 출력과 `unwrap()` panic 메시지에 쓰입니다.
2. **`impl fmt::Display`** — 사용자에게 보여 줄 한 줄 메시지입니다.
3. **`impl Error`** — `source()`로 원인 에러를 한 단계씩 꺼내는 체인을 만듭니다. `Display`만 구현하고 `Error`는 비워 둬도 되지만, `source()`를 구현하면 `ParseIntError` 같은 원인을 잃지 않습니다.
4. **`impl From<원인타입>`** — `?`가 에러 타입을 바꿔서 전파할 때 이 `From`을 부릅니다.

에러 변형이 다섯 개만 돼도 이 `match`와 `impl` 블록이 금방 길어집니다. 이 반복을 없애 주는 크레이트가 **`thiserror`** 입니다.

## 3. `thiserror`로 에러 타입 완성 — 라이브러리 편

새 프로젝트를 만들고 두 크레이트를 추가합니다.

```bash
cargo new error-demo && cd error-demo
cargo add thiserror anyhow
```

`Cargo.toml`은 다음과 같이 됩니다.

```toml
[package]
name = "error-demo"
version = "0.1.0"
edition = "2024"

[dependencies]
anyhow = "1.0.105"
thiserror = "2.0.24"
```

프로젝트 구조는 **라이브러리(`src/lib.rs`) + 실행 파일(`src/main.rs`) + 통합 테스트(`tests/`)** 세 갈래로 나눕니다.

```text
error-demo/
├── Cargo.toml
├── examples/
│   ├── result_basics.rs
│   └── std_error.rs
├── src/
│   ├── lib.rs        에러 타입 + 가입 검증 라이브러리 (단위 테스트 포함)
│   └── main.rs       anyhow로 맥락을 붙이는 실행 예제
└── tests/
    └── signup.rs     통합 테스트
```

`src/lib.rs`에서 사용자 가입 입력을 검증하는 에러 타입을 정의합니다. (5절에서 설명할 `#[cfg(test)] mod tests` 블록은 아래 코드에서 생략했습니다.)

```rust
//! 사용자 가입 입력 검증 라이브러리 — thiserror로 에러 타입을 정의한다.

use std::num::ParseIntError;
use thiserror::Error;

/// 가입 검증에서 나올 수 있는 모든 에러를 한 enum으로 모은다.
#[derive(Debug, Error, PartialEq)]
pub enum SignupError {
    #[error("이름은 {min}자 이상이어야 합니다 (입력: {actual}자)")]
    NameTooShort { min: usize, actual: usize },

    #[error("이메일 형식이 올바르지 않습니다: {0}")]
    InvalidEmail(String),

    #[error("나이는 {min}세 이상이어야 합니다 (입력: {age}세)")]
    Underage { age: u8, min: u8 },

    #[error("나이를 숫자로 변환할 수 없습니다")]
    InvalidAge(#[from] ParseIntError),

    #[error("형식이 올바르지 않습니다 (이름,이메일,나이): {0:?}")]
    InvalidFormat(String),
}

#[derive(Debug, PartialEq)]
pub struct User {
    pub name: String,
    pub email: String,
    pub age: u8,
}

fn is_valid_email(email: &str) -> bool {
    let Some((local, domain)) = email.split_once('@') else {
        return false;
    };
    !local.is_empty()
        && domain.contains('.')
        && !domain.starts_with('.')
        && !domain.ends_with('.')
}

pub fn validate_signup(name: &str, email: &str, age_raw: &str) -> Result<User, SignupError> {
    let name = name.trim();
    let name_len = name.chars().count();
    if name_len < 2 {
        return Err(SignupError::NameTooShort { min: 2, actual: name_len });
    }

    let email = email.trim();
    if !is_valid_email(email) {
        return Err(SignupError::InvalidEmail(email.to_string()));
    }

    // ParseIntError는 #[from] 덕분에 ? 만으로 SignupError::InvalidAge가 된다.
    let age: u8 = age_raw.trim().parse()?;
    if age < 14 {
        return Err(SignupError::Underage { age, min: 14 });
    }

    Ok(User { name: name.to_string(), email: email.to_string(), age })
}

/// "이름,이메일,나이" 한 줄을 User로 바꾼다.
pub fn parse_user_line(line: &str) -> Result<User, SignupError> {
    let fields: Vec<&str> = line.split(',').collect();
    if fields.len() != 3 {
        return Err(SignupError::InvalidFormat(line.to_string()));
    }
    validate_signup(fields[0], fields[1], fields[2])
}
```

2절의 장황했던 `Display`·`Error`·`From` 구현이 사라지고, **`#[derive(Debug, Error)]`와 속성 한 줄**로 대체됐습니다. `thiserror::Error`의 주요 속성은 다음과 같습니다.

<div class="table-wrap" markdown="1">

| 속성 | 하는 일 |
| --- | --- |
| `#[error("...")]` | `Display` 구현. 필드를 `{min}`·`{age}`(이름) 또는 `{0}`(순번)로 끼워 넣고, `{0:?}`·`{age:03}` 같은 포맷 지정도 쓸 수 있다 |
| `#[from]` | `impl From<원인타입>`을 만들고, 그 필드를 `source()`로 노출한다. `?` 전파가 저절로 된다 |
| `#[source]` | `From`은 만들지 않고 원인 필드로만 연결한다 (`std::io::Error`처럼 자동 변환이 필요 없을 때) |
| `#[error(transparent)]` | 메시지를 덧붙이지 않고 안쪽 에러의 `Display`와 `source()`를 그대로 위임한다 |
| `#[derive(Debug, Error)]` | `Debug`는 따로 derive하고, `thiserror::Error`가 `Display`와 `std::error::Error`를 구현한다 |

</div>

표준 방식과 비교하면 다음과 같습니다.

<div class="table-wrap" markdown="1">

| 항목 | 표준 방식 (직접 구현) | `thiserror` |
| --- | --- | --- |
| 작성 코드 | enum + `Display` + `Error` + `From` 블록 | enum + 속성 한 줄 |
| 에러 변형 추가 | `match` 팔과 `impl`을 함께 수정 | variant 하나 추가하면 끝 |
| 의존성 | 없음 | `thiserror` (프로시저 매크로 크레이트) |
| 적합한 곳 | 의존성을 극단적으로 줄여야 하는 라이브러리 | 에러 종류가 많고 호출자가 에러를 구분해야 하는 라이브러리 |

</div>

이렇게 만든 `SignupError`는 호출자가 `match`나 `matches!`로 변형을 구분할 수 있고, 각 변형이 필요한 값(`min`, `actual`, `age`)을 함께 들고 있어서 메시지만 보고 추측할 필요가 없습니다. 에러 메시지는 앞서 정의한 `#[error("...")]` 문자열이 그대로 나옵니다. 예를 들어 나이 12세인 입력은 `"나이는 14세 이상이어야 합니다 (입력: 12세)"`라는 `Display`가 됩니다.

## 4. 애플리케이션 레벨 에러는 `anyhow` — `.context(...)`로 원인 추적하기

라이브러리는 호출자가 분기할 수 있도록 **구체적인 에러 타입(`SignupError`)** 을 돌려주는 게 좋습니다. 반면 `main`이나 CLI 같은 실행 파일은 "무엇을 하다가 실패했는지"를 사람에게 빠르게 보여 주면 됩니다. 이때 많이 쓰는 조합이 **`anyhow::Result` + `.context(...)`** 입니다. `src/main.rs` 전체 코드입니다.

```rust
use anyhow::{Context, Result, bail, ensure};
use error_demo::parse_user_line;

/// 한 줄씩 처리하면서, 실패한 줄에 "몇 번째 줄인지"라는 맥락(context)을 붙인다.
fn register_lines(lines: &[&str]) -> Result<usize> {
    let mut count = 0;
    for (i, line) in lines.iter().enumerate() {
        let user = parse_user_line(line)
            .with_context(|| format!("{}번째 줄 처리 실패: {line:?}", i + 1))?;
        println!("등록 OK: {} <{}> ({}세)", user.name, user.email, user.age);
        count += 1;
    }
    Ok(count)
}

/// 설정 문자열을 검사한다. 조건이 거짓이면 ensure!가 오류를 만들어 바로 반환한다.
fn validate_settings(text: &str) -> Result<()> {
    ensure!(!text.trim().is_empty(), "설정이 비어 있습니다");
    ensure!(text.contains("port="), "port 항목이 없습니다");
    Ok(())
}

/// 포트 번호를 검증한다. 1024 미만이면 bail!로 바로 오류를 만든다.
fn check_port(raw: &str) -> Result<u16> {
    let port: u16 = raw
        .parse()
        .with_context(|| format!("포트 번호가 아닙니다: {raw:?}"))?;
    if port < 1024 {
        bail!("예약된 포트입니다: {port} (1024 이상만 사용할 수 있습니다)");
    }
    Ok(port)
}

fn main() -> Result<()> {
    // 1) 정상 입력 두 줄
    let ok = register_lines(&[
        "용진, yongjin@example.com, 42",
        "호호, hoho@example.com, 15",
    ])?;
    println!("정상 등록: {ok}명\n");

    // 2) 잘못된 줄 — context가 붙은 에러 체인을 출력해 본다.
    let err = register_lines(&["용진, yongjin@example.com, 12"]).unwrap_err();
    println!("[Debug]\n{err:?}\n");
    println!("[Display] {err}");
    println!("[체인]");
    for (i, cause) in err.chain().enumerate() {
        println!("  {i}: {cause}");
    }
    println!();

    // 3) anyhow의 context / ensure! / bail!와 {:#} 출력
    let io_err = std::fs::read_to_string("missing.toml")
        .with_context(|| "설정 파일을 읽을 수 없습니다: missing.toml".to_string())
        .unwrap_err();
    println!("[io context] {io_err:#}");
    println!("[ensure]     {}", validate_settings("").unwrap_err());
    println!("[ensure]     {}", validate_settings("host=localhost").unwrap_err());
    println!("[bail]       {}", check_port("80").unwrap_err());
    println!("[context]    {:#}", check_port("8o80").unwrap_err());
    println!("[정상]       port={}", check_port("8080")?);

    Ok(())
}
```

```bash
cargo run -q
```

실행 결과입니다.

```text
등록 OK: 용진 <yongjin@example.com> (42세)
등록 OK: 호호 <hoho@example.com> (15세)
정상 등록: 2명

[Debug]
1번째 줄 처리 실패: "용진, yongjin@example.com, 12"

Caused by:
    나이는 14세 이상이어야 합니다 (입력: 12세)

[Display] 1번째 줄 처리 실패: "용진, yongjin@example.com, 12"
[체인]
  0: 1번째 줄 처리 실패: "용진, yongjin@example.com, 12"
  1: 나이는 14세 이상이어야 합니다 (입력: 12세)

[io context] 설정 파일을 읽을 수 없습니다: missing.toml: No such file or directory (os error 2)
[ensure]     설정이 비어 있습니다
[ensure]     port 항목이 없습니다
[bail]       예약된 포트입니다: 80 (1024 이상만 사용할 수 있습니다)
[context]    포트 번호가 아닙니다: "8o80": invalid digit found in string
[정상]       port=8080
```

출력에서 `anyhow`의 특징이 잘 드러납니다.

- **`with_context(...)` / `.context(...)`** — 원래 에러 위에 "어떤 작업을 하다가" 실패했는지 맥락을 씌웁니다. 동적인 값(줄 번호, 입력값)을 넣을 때는 클로저를 받는 `with_context`, 고정 문자열은 `.context("...")`를 씁니다.
- **`{err}` vs `{err:?}` vs `{err:#}`** — `{err}`는 맥락 한 줄만(Display), `{err:?}`는 `Caused by:`와 함께 여러 줄 체인(Debug), `{err:#}`는 `맥락: 원인`을 한 줄로 이어 붙인 체인입니다. `err.chain()`을 돌면 모든 단계를 직접 꺼낼 수 있습니다.
- **`ensure!(조건, "메시지")`** — 조건이 거짓이면 `bail!("메시지")`처럼 즉시 `Err`를 반환합니다. `anyhow!("...")`로 오류 값을 직접 만들 수도 있습니다.
- **`fn main() -> anyhow::Result<()>`** — `main`에서 `?`를 쓸 수 있습니다. `Err`로 끝나면 `Error: ...` 형식으로 체인을 찍고 종료 코드 1로 끝납니다.
- **실제 에러 타입이 필요할 때** — `err.downcast_ref::<SignupError>()`로 체인 안의 `SignupError`를 꺼내 `match`로 분기할 수 있습니다. "라이브러리는 구체 타입, 앱은 anyhow" 원칙을 지키면 이 기능이 필요해질 때도 정보를 잃지 않습니다.

## 5. `#[cfg(test)]` 단위 테스트 — `assert_eq!`, `#[should_panic]`, `Result` 반환 테스트

Rust는 별도 테스트 프레임워크 없이 `cargo test`로 테스트를 돌립니다. **단위 테스트**는 보통 `src/lib.rs` 맨 아래에 `#[cfg(test)] mod tests`로 둡니다. `#[cfg(test)]` 덕분에 이 모듈은 테스트 빌드에만 컴파일되고 릴리스 바이너리에는 들어가지 않으며, 같은 모듈 안이므로 **비공개 함수도 테스트**할 수 있습니다. `src/lib.rs`에 추가하는 테스트 모듈입니다.

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use std::error::Error;

    #[test]
    fn accepts_valid_user() {
        let user = validate_signup("용진", "yongjin@example.com", "42").unwrap();
        assert_eq!(user.name, "용진");
        assert_eq!(user.email, "yongjin@example.com");
        assert_eq!(user.age, 42);
    }

    #[test]
    fn rejects_short_name() {
        let err = validate_signup("김", "kim@example.com", "30").unwrap_err();
        assert_eq!(err.to_string(), "이름은 2자 이상이어야 합니다 (입력: 1자)");
        assert!(matches!(err, SignupError::NameTooShort { min: 2, actual: 1 }));
    }

    #[test]
    fn rejects_invalid_email() {
        let err = parse_user_line("용진, yongjin.example.com, 42").unwrap_err();
        assert_eq!(err, SignupError::InvalidEmail("yongjin.example.com".into()));
    }

    #[test]
    fn wraps_parse_error_as_source() {
        let err = validate_signup("용진", "yongjin@example.com", "마흔").unwrap_err();
        assert!(matches!(err, SignupError::InvalidAge(_)));
        let source = err.source().expect("ParseIntError가 source로 들어 있다");
        assert_eq!(source.to_string(), "invalid digit found in string");
    }

    #[test]
    fn returns_result_from_test() -> Result<(), SignupError> {
        let user = parse_user_line("  용진 , yongjin@example.com , 25 ")?;
        assert_eq!(user.name, "용진");
        assert_eq!(user.age, 25);
        Ok(())
    }

    #[test]
    #[should_panic(expected = "14세 미만은 가입할 수 없습니다")]
    fn expect_panics_with_message() {
        let _ = validate_signup("용진", "yongjin@example.com", "12")
            .expect("14세 미만은 가입할 수 없습니다");
    }
}
```

테스트 하나하나가 보여 주는 패턴이 다릅니다.

- **`assert_eq!` / `assert!`** — `assert_eq!`는 두 값이 같은지 비교하고, 다르면 실제값·기대값을 함께 출력합니다. `PartialEq`와 `Debug`를 구현한 타입이면 쓸 수 있어서 `SignupError`에 `PartialEq`를 derive했습니다.
- **`matches!(값, 패턴)`** — enum이 특정 변형인지만 보고 싶을 때 씁니다. `InvalidAge(_)`처럼 안쪽 값은 신경 쓰지 않을 때 편합니다.
- **`unwrap_err()`** — `Ok`면 panic하므로 "실패해야 하는 입력"이 정말 `Err`인지 확인합니다.
- **`-> Result<(), SignupError>` 반환 테스트** — 테스트 함수가 `Result`를 반환하면 `?`를 그대로 쓸 수 있습니다. `Ok(())`면 통과, `Err`면 실패이며 에러 메시지를 함께 보여 줍니다. 테스트 여러 줄에 `?`가 있을 때 `unwrap()`보다 읽기 좋습니다.
- **`#[should_panic(expected = "...")]`** — 이 테스트는 panic이 나야 통과합니다. `expected`에 적은 문자열이 panic 메시지에 포함되는지도 확인합니다. 위에서는 `.expect("14세 미만은 가입할 수 없습니다")`가 만든 메시지가 안에 들어 있어 통과합니다. `unwrap()`이 만드는 panic 메시지는 “called `Result::unwrap()` on an `Err` value: ...” 형식이므로 `expected`에는 그 형식에 맞는 부분을 적어야 합니다.
- **`err.source()`** — `std::error::Error` 트레이트를 `use`해야 쓸 수 있습니다. `#[from]`이 붙은 `InvalidAge`의 원인으로 `ParseIntError`가 들어 있는지 확인하는 테스트입니다.

단위 테스트만 먼저 돌려 봅니다.

```bash
cargo test --lib -- --test-threads=1
```

```text
running 6 tests
test tests::accepts_valid_user ... ok
test tests::expect_panics_with_message - should panic ... ok
test tests::rejects_invalid_email ... ok
test tests::rejects_short_name ... ok
test tests::returns_result_from_test ... ok
test tests::wraps_parse_error_as_source ... ok

test result: ok. 6 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
```

`-- --test-threads=1`은 테스트를 한 스레드로 순서대로 돌려 출력 순서를 고정하는 옵션입니다. 보통의 `cargo test`는 기본적으로 병렬 실행이라 테스트 이름이 출력되는 순서가 달라질 수 있습니다.

## 6. `tests/` 통합 테스트 — 바깥에서 공개 API만으로 검증

**통합 테스트**는 라이브러리 바깥에서 쓰이는 방식 그대로 검증합니다. `tests/` 폴더에 `.rs` 파일을 두면 cargo가 파일마다 **별도의 크레이트**로 컴파일해서 실행합니다. 따라서 `tests/signup.rs`에서는 `use error_demo::...`로 **공개(`pub`) API만** 쓸 수 있습니다. `tests/signup.rs` 전체 코드입니다.

```rust
//! 통합 테스트 — 라이브러리 바깥에서 공개 API만으로 검증한다.

use error_demo::{SignupError, parse_user_line, validate_signup};

#[test]
fn parses_csv_line_end_to_end() {
    let user = parse_user_line("용진, yongjin@example.com, 42").unwrap();
    assert_eq!(user.name, "용진");
    assert_eq!(user.email, "yongjin@example.com");
    assert_eq!(user.age, 42);
}

#[test]
fn trims_spaces_around_fields() {
    let user = parse_user_line("  용진 , yongjin@example.com , 25 ").unwrap();
    assert_eq!(user.name, "용진");
    assert_eq!(user.age, 25);
}

#[test]
fn reports_wrong_field_count() {
    let err = parse_user_line("용진, yongjin@example.com").unwrap_err();
    assert!(matches!(err, SignupError::InvalidFormat(_)));
    assert_eq!(
        err.to_string(),
        "형식이 올바르지 않습니다 (이름,이메일,나이): \"용진, yongjin@example.com\""
    );
}

#[test]
fn rejects_underage_signup() {
    let err = parse_user_line("용진, yongjin@example.com, 12").unwrap_err();
    assert!(matches!(err, SignupError::Underage { age: 12, min: 14 }));
}

#[test]
fn empty_input_is_an_error() {
    let err = validate_signup("", "", "").unwrap_err();
    assert!(matches!(err, SignupError::NameTooShort { min: 2, actual: 0 }));
}
```

단위 테스트와 통합 테스트의 차이를 정리하면 다음과 같습니다.

<div class="table-wrap" markdown="1">

| 구분 | 단위 테스트 | 통합 테스트 |
| --- | --- | --- |
| 위치 | `src/lib.rs` 안 `#[cfg(test)] mod tests` | `tests/*.rs` |
| 접근 범위 | 같은 모듈의 비공개 함수까지 | 공개 API만 (`use error_demo::...`) |
| 크레이트 | 라이브러리 크레이트에 포함 | 파일마다 별도 크레이트 |
| 목적 | 함수·모듈 단위의 세부 동작 | 바깥에서 보이는 기능의 사용 흐름 |

</div>

이제 테스트 전체를 돌립니다. 단위 테스트 6개와 통합 테스트 5개가 모두 실행됩니다. (빌드 로그를 빼고 테스트 실행 부분만 옮겼습니다.)

```bash
cargo test -- --test-threads=1
```

```text
running 6 tests
test tests::accepts_valid_user ... ok
test tests::expect_panics_with_message - should panic ... ok
test tests::rejects_invalid_email ... ok
test tests::rejects_short_name ... ok
test tests::returns_result_from_test ... ok
test tests::wraps_parse_error_as_source ... ok

test result: ok. 6 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s


running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s


running 5 tests
test empty_input_is_an_error ... ok
test parses_csv_line_end_to_end ... ok
test rejects_underage_signup ... ok
test reports_wrong_field_count ... ok
test trims_spaces_around_fields ... ok

test result: ok. 5 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s


running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
```

`running 0 tests`는 `src/main.rs`의 바이너리 크레이트와 문서 테스트(`Doc-tests`)에서 나온 것입니다. 자주 쓰는 실행 옵션도 함께 기억해 두세요.

<div class="table-wrap" markdown="1">

| 명령 | 실행 대상 |
| --- | --- |
| `cargo test` | 단위 테스트 + 통합 테스트 + 문서 테스트 전체 |
| `cargo test --lib` | `src/lib.rs`의 단위 테스트만 |
| `cargo test --test signup` | `tests/signup.rs` 통합 테스트만 |
| `cargo test rejects` | 이름에 `rejects`가 들어간 테스트만 |
| `cargo test -- --nocapture` | 테스트가 `println!`으로 찍은 출력도 함께 보기 |

</div>

통합 테스트는 라이브러리 바깥의 사용자 입장에서 쓰는 코드라서, 리팩터링으로 내부 구조가 바뀌어도 공개 API와 동작이 그대로면 통과합니다. 그래서 **리팩터링 안전망** 역할을 합니다.

## 7. 오늘의 실무 포인트 (인사이트) — 핵심 체크리스트 6줄

1. **에러는 타입으로 설계한다** — 한 모듈의 실패를 하나의 enum으로 모으면 호출자가 `match`/`matches!`로 변형을 구분하고 필요한 값까지 꺼낼 수 있다. `Result<T, E>`와 `?`가 그 바탕이다.
2. **라이브러리는 `thiserror`, 앱은 `anyhow`** — 라이브러리는 구체적인 에러 타입(`SignupError`), 실행 파일은 `anyhow::Result` + `.context(...)`/`.with_context(...)`로 "무엇을 하다가 실패했는지"를 남긴다.
3. **`?` 전파의 열쇠는 `From`** — `#[from]`이 `From<원인타입>`을 만들어 주고 원인을 `source()`로 연결한다. `Display`·`Debug`·`{:#}`·`err.chain()` 중 상황에 맞는 형식으로 출력한다.
4. **단위 테스트는 `#[cfg(test)] mod tests`** — 같은 모듈이라 비공개 함수까지 검증한다. `assert_eq!`, `matches!`, `#[should_panic(expected = "...")]`, `Result` 반환 테스트를 용도에 맞게 쓴다.
5. **통합 테스트는 `tests/`** — 파일마다 별도 크레이트로 컴파일되어 공개 API만 쓸 수 있다. 내부 구조가 바뀌어도 견디는 리팩터링 안전망이다.
6. **`unwrap()`은 테스트·프로토타입에서** — 실서비스 코드에서는 `?`로 넘기고, 정말 panic이 맞는 자리라면 `expect("이유")`로 이유를 남긴다. `thiserror`로 에러 타입을 만들어 두면 `#[source]` 체인과 `anyhow`의 `Caused by:`가 자연스럽게 이어진다.

## 공식 문서 링크

- [The Rust Programming Language — 9. Error Handling](https://doc.rust-lang.org/book/ch09-00-error-handling.html) — `Result`, `?` 연산자, panic과 복구 가능한 에러
- [The Rust Programming Language — 11. Writing Automated Tests](https://doc.rust-lang.org/book/ch11-00-testing.html) — `#[test]`, `assert!` 매크로, 테스트 구성
- [The Rust Programming Language — 11.3 Test Organization](https://doc.rust-lang.org/book/ch11-03-test-organization.html) — 단위 테스트와 통합 테스트
- [std::error::Error](https://doc.rust-lang.org/std/error/trait.Error.html) — `source()`, 에러 체인
- [thiserror — docs.rs](https://docs.rs/thiserror/latest/thiserror/) — `#[derive(Error)]`, `#[error]`, `#[from]`, `#[source]`
- [anyhow — docs.rs](https://docs.rs/anyhow/latest/anyhow/) — `anyhow::Result`, `context`, `ensure!`, `bail!`
- [anyhow::Context](https://docs.rs/anyhow/latest/anyhow/trait.Context.html) — `.context()`, `.with_context()`
- [cargo test — The Cargo Book](https://doc.rust-lang.org/cargo/commands/cargo-test.html) — `--lib`, `--test`, `-- --test-threads=1` 옵션

다음 편에서는 `tokio`의 async/await와 `Semaphore`로 동시 요청 수를 제한하는 비동기 Rust를 다뤄 보겠습니다.
