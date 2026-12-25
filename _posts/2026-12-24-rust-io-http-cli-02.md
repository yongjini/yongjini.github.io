---
layout: post
title: "[Rust 실전 #2] 파일 I/O·JSON·HTTP 요청으로 미니 CLI 도구 만들기"
description: "[Rust 실전 #2] std::fs와 BufReader로 파일을 읽고 쓰고, serde·serde_json으로 JSON을 다루며, reqwest blocking 클라이언트로 HTTP 요청을 보내는 방법을 익혀 로컬 JSON 할 일(Todo) CLI 미니 프로젝트를 완성합니다."
date: 2026-12-24 21:20:00 +0900
categories: ["Rust"]
tags: ["Rust", "파일IO", "JSON", "serde", "HTTP", "reqwest", "CLI"]
image:
  path: /images/rust-io-http-02.png
---

> **Rust 실전 시리즈 #2** — 문법 기초는 [[Rust 기초 #0] 완전 초보를 위한 기본 문법·예제 가이드](/rust-basics-syntax-00/), 소유권·빌림은 [[Rust 입문 #1] 소유권(Ownership)·빌림(Borrowing)·라이프타임 한 번에 감 잡기](/rust-ownership-borrowing-01/)에서 먼저 다졌습니다.

1편에서 소유권과 빌림을 잡았다면, 이제 실제 프로그램이 늘 하는 네 가지를 해 볼 차례입니다. **파일을 읽고 쓰고**, **JSON으로 저장하고**, **HTTP로 데이터를 받아오고**, **명령행 인자로 조종하는** 일입니다. 이 넷을 합치면 "로컬 JSON 파일에 할 일을 저장하는 미니 Todo CLI"가 그대로 나옵니다.

이 글의 모든 코드는 `rustc 1.100.1` · `cargo 1.100.1`(edition 2024)에서 실제로 컴파일·실행해 확인한 결과를 그대로 실었습니다. 외부 크레이트는 `serde 1.0.230`, `serde_json 1.0.157`, `reqwest 0.13.5`(2026년 12월 기준)를 사용했습니다.

## 1. 파일 읽기·쓰기 — `std::fs`, `BufReader`, `?` 연산자

Rust의 파일 I/O는 표준 라이브러리의 `std::fs`와 `std::io`만으로 시작할 수 있습니다. 자주 쓰는 네 가지를 먼저 표로 정리하면 다음과 같습니다.

<div class="table-wrap" markdown="1">

| 하고 싶은 일 | 함수 | 비고 |
| --- | --- | --- |
| 파일 전체를 문자열로 쓰기 | `fs::write(path, contents)` | 없으면 새로 만들고, 있으면 덮어쓴다 |
| 파일 전체를 문자열로 읽기 | `fs::read_to_string(path)` | UTF-8이 아닌 바이트가 있으면 `Err` |
| 한 줄씩 읽기 | `BufReader::new(file).lines()` | 각 줄이 `Result<String, io::Error>` |
| 파일 끝에 이어 쓰기 | `File::options().append(true).open(path)` | `writeln!`로 한 줄 추가 |

</div>

```rust
use std::error::Error;
use std::fs::{self, File};
use std::io::{BufRead, BufReader, Write};

fn main() -> Result<(), Box<dyn Error>> {
    // 1) 한 번에 쓰기 (없으면 만들고, 있으면 덮어쓴다)
    fs::write(
        "notes.txt",
        "첫 줄: Rust 파일 I/O\n두 번째 줄: BufReader\n세 번째 줄: ? 연산자\n",
    )?;

    // 2) 한 번에 읽기
    let all = fs::read_to_string("notes.txt")?;
    println!("전체 글자 수: {}", all.chars().count());

    // 3) 한 줄씩 읽기
    let reader = BufReader::new(File::open("notes.txt")?);
    for (i, line) in reader.lines().enumerate() {
        let line = line?;
        println!("{}: {}", i + 1, line);
    }

    // 4) 이어 쓰기 (append)
    let mut f = File::options().append(true).open("notes.txt")?;
    writeln!(f, "네 번째 줄: 추가됨")?;

    // 5) 없는 파일을 읽으면 Err → match로 처리
    match fs::read_to_string("missing.txt") {
        Ok(text) => println!("읽힘: {text}"),
        Err(e) => println!("없는 파일: {e}"),
    }

    Ok(())
}
```

실행 결과는 다음과 같습니다.

```text
전체 글자 수: 49
1: 첫 줄: Rust 파일 I/O
2: 두 번째 줄: BufReader
3: 세 번째 줄: ? 연산자
없는 파일: No such file or directory (os error 2)
```

`notes.txt`에는 이어 쓰기로 넣은 네 번째 줄까지 남습니다.

```text
첫 줄: Rust 파일 I/O
두 번째 줄: BufReader
세 번째 줄: ? 연산자
네 번째 줄: 추가됨
```

### `?` 연산자는 무엇을 하는가

`fs::read_to_string("missing.txt")?`처럼 `?`를 붙이면, 결과가 `Ok(v)`일 때는 `v`를 꺼내 다음 줄로 넘어가고 `Err(e)`일 때는 **그 함수에서 곧바로 `Err`를 반환**합니다. 이때 `e`는 `From` 트레이트로 함수의 반환 에러 타입에 맞게 자동 변환됩니다.

그래서 `?`를 쓰려면 함수의 반환 타입이 `Result`여야 합니다. 위 코드처럼 `fn main() -> Result<(), Box<dyn Error>>`로 두면 `std::io::Error`뿐 아니라 여러 크레이트의 에러를 `Box<dyn Error>` 하나로 받아낼 수 있어, 작은 도구를 만들 때 가장 간단합니다. `fn main()`에 `?`를 그대로 쓰면 컴파일 오류(E0277)가 나고, `main`이 `Err`를 반환하면 Rust가 `Error: ...`를 출력하고 0이 아닌 종료 코드로 끝냅니다.

몇 가지 실무 포인트를 덧붙이면:

- `fs::read_to_string`은 이름 그대로 **문자열**을 읽습니다. 이미지·압축 파일처럼 이진 데이터는 `fs::read`로 `Vec<u8>`을 읽으세요.
- `all.len()`은 **바이트 수**, `all.chars().count()`는 **글자 수**입니다. 한글은 UTF-8에서 글자당 3바이트라 둘이 다릅니다.
- `BufReader`는 파일을 통째로 메모리에 올리지 않고 버퍼 단위로 읽으므로, 큰 로그 파일을 한 줄씩 처리할 때 씁니다. `lines()`가 돌려주는 각 줄도 `Result`라서 `let line = line?;`로 받아야 합니다.
- `File::options()`로 `.write(true).create(true).truncate(true)`처럼 열기 옵션을 조합할 수도 있습니다. 덮어쓰기는 `fs::write`, 추가는 `append(true)`로 기억하면 충분합니다.

## 2. JSON 다루기 — `serde`와 `serde_json`

Rust 표준 라이브러리에는 JSON 파서가 없습니다. 대신 생태계 표준인 **serde**(직렬화 프레임워크)와 **serde_json**(JSON 형식 구현)을 씁니다. 새 프로젝트를 만들고 두 크레이트를 추가합니다.

```bash
cargo new book-json && cd book-json
cargo add serde --features derive
cargo add serde_json
```

`Cargo.toml`은 다음과 같이 됩니다.

```toml
[dependencies]
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
```

구조체에 `Serialize`, `Deserialize`를 파생(derive)시키면 구조체 ↔ JSON 변환이 한 줄로 끝납니다.

```rust
use serde::{Deserialize, Serialize};
use std::error::Error;

#[derive(Debug, Serialize, Deserialize)]
struct Book {
    title: String,
    author: String,
    pages: u32,
    tags: Vec<String>,
    #[serde(default)]
    finished: bool,
}

fn main() -> Result<(), Box<dyn Error>> {
    let books = vec![
        Book {
            title: "The Rust Programming Language".into(),
            author: "Steve Klabnik".into(),
            pages: 560,
            tags: vec!["rust".into(), "book".into()],
            finished: true,
        },
        Book {
            title: "Programming Go".into(),
            author: "Alan Donovan".into(),
            pages: 380,
            tags: vec!["go".into()],
            finished: false,
        },
    ];

    // 쓰기: 구조체 → JSON 문자열 → 파일
    let json = serde_json::to_string_pretty(&books)?;
    std::fs::write("books.json", &json)?;
    println!("{json}");

    // 읽기: 파일 → JSON 문자열 → Vec<Book>
    let raw = std::fs::read_to_string("books.json")?;
    let loaded: Vec<Book> = serde_json::from_str(&raw)?;
    for b in &loaded {
        println!("{} / {} / {}쪽 / 완료={}", b.title, b.author, b.pages, b.finished);
    }

    // finished가 없는 JSON → #[serde(default)] 덕분에 false
    let partial: Book = serde_json::from_str(
        r#"{"title":"JSON 입문","author":"홍길동","pages":120,"tags":[]}"#,
    )?;
    println!("default finished: {}", partial.finished);

    // 타입이 다른 값은 서드파티 없이도 Value로 유연하게 꺼낸다
    let v: serde_json::Value = serde_json::from_str(r#"{"title":"JSON","pages":42}"#)?;
    println!("title={} pages={}", v["title"], v["pages"]);

    // 타입이 틀리면 오류 메시지에 위치(line/column)까지 알려 준다
    let bad = serde_json::from_str::<Book>(r#"{"title":1,"author":"x","pages":10,"tags":[]}"#);
    println!("타입 오류: {}", bad.unwrap_err());

    Ok(())
}
```

실행 결과입니다.

```text
[
  {
    "title": "The Rust Programming Language",
    "author": "Steve Klabnik",
    "pages": 560,
    "tags": [
      "rust",
      "book"
    ],
    "finished": true
  },
  {
    "title": "Programming Go",
    "author": "Alan Donovan",
    "pages": 380,
    "tags": [
      "go"
    ],
    "finished": false
  }
]
The Rust Programming Language / Steve Klabnik / 560쪽 / 완료=true
Programming Go / Alan Donovan / 380쪽 / 완료=false
default finished: false
title="JSON" pages=42
타입 오류: invalid type: integer `1`, expected a string at line 1 column 10
```

여기서 기억할 점:

- `#[derive(Serialize, Deserialize)]`는 필드 이름을 JSON 키와 같게 매핑합니다. 키 이름을 바꾸고 싶으면 `#[serde(rename = "...")]`이나 `#[serde(rename_all = "camelCase")]`를 씁니다.
- `#[serde(default)]`를 붙인 필드는 JSON에 없을 때 `Default::default()` 값(`bool`이면 `false`)으로 채워집니다. 위의 `partial`이 그 예입니다.
- `to_string_pretty`는 사람이 읽기 좋게 들여쓰고, `to_string`은 한 줄짜리 압축 JSON을 만듭니다. 큰 파일을 다룰 때는 `serde_json::from_reader(File::open(...)?)` / `to_writer`로 스트림에서 바로 읽고 쓸 수도 있습니다.
- `serde_json::Value`는 JSON을 유연하게 훑을 때 편하지만, 키가 빠지면 오류 대신 `Null`이 나오고 타입 검사도 늦어집니다. 구조가 정해져 있다면 구조체로 받는 편이 안전합니다.
- 기본 설정에서는 JSON에 모르는 필드가 있어도 무시됩니다. 오타와 불필요한 필드를 막고 싶으면 구조체에 `#[serde(deny_unknown_fields)]`를 붙이세요.
- 타입이 틀리면 마지막 출력처럼 몇 번째 줄·열이 문제인지까지 알려 줍니다.

## 3. 간단한 HTTP GET 요청 — `reqwest` blocking 클라이언트

이제 네트워크로 JSON을 받아옵니다. 공식 문서의 예제로도 자주 쓰이는 `reqwest`를 쓰겠습니다. 비동기(async) 없이 동기 코드로 쓰고 싶다면 `blocking` 피처를, 응답을 구조체로 바로 파싱하고 싶다면 `json` 피처를 켭니다.

```bash
cargo add reqwest --features blocking,json
```

```toml
[dependencies]
reqwest = { version = "0.13", features = ["blocking", "json"] }
```

`reqwest 0.13`의 기본 피처에는 rustls 기반 TLS와 시스템 프록시 지원이 들어 있어 별도의 OpenSSL 설치 없이 HTTPS 요청을 보낼 수 있습니다. 아래 예제는 연습용 공개 API인 JSONPlaceholder의 `/todos/1`을 호출합니다.

```rust
use serde::Deserialize;
use std::error::Error;
use std::time::Duration;

#[derive(Debug, Deserialize)]
struct Todo {
    id: u32,
    title: String,
    completed: bool,
}

fn main() -> Result<(), Box<dyn Error>> {
    let client = reqwest::blocking::Client::builder()
        .timeout(Duration::from_secs(10))
        .user_agent("rust-io-http-cli-02/1.0")
        .build()?;

    let resp = client
        .get("https://jsonplaceholder.typicode.com/todos/1")
        .send()?;

    println!("status: {}", resp.status());
    if !resp.status().is_success() {
        return Err(format!("요청 실패: {}", resp.status()).into());
    }

    let todo: Todo = resp.json()?;
    println!(
        "id={} title={} completed={}",
        todo.id, todo.title, todo.completed
    );
    Ok(())
}
```

실행 결과입니다.

```text
status: 200 OK
id=1 title=delectus aut autem completed=false
```

초보자가 자주 걸리는 부분만 짚어 두겠습니다.

- `send()`는 **HTTP 요청 자체가 실패했을 때만** `Err`를 돌려줍니다. 404·500 응답은 성공적으로 받은 `Response`라서 `status()`를 직접 확인해야 합니다. 위 코드처럼 `is_success()`로 거르거나, `resp.error_for_status()?`로 4xx·5xx를 한 줄에 에러로 바꿀 수 있습니다.
- `.json::<Todo>()`는 응답 본문을 읽어 JSON으로 역직렬화합니다. 상태 코드를 확인하지 않고 부르면 에러 페이지 HTML을 JSON으로 읽으려다 엉뚱한 오류가 나기 쉽습니다. **상태 확인 → `.json()` 순서**를 습관으로 들이세요.
- `Client`는 연결 풀을 들고 있으므로 요청마다 새로 만들지 말고 한 번 만들어 재사용합니다. `timeout`은 blocking 클라이언트 기본값이 30초이지만, 용도에 맞게 명시하는 편이 좋습니다.
- `.user_agent(...)`는 일부 API가 요구하는 User-Agent 헤더를 한 줄로 정합니다.
- POST가 필요하면 `client.post(url).json(&payload).send()?`처럼 `RequestBuilder::json`에 `Serialize` 구조체를 넘기면 됩니다. 응답을 문자열로만 보고 싶으면 `resp.text()?`를 씁니다.
- 같은 코드의 URL을 `http://127.0.0.1:8080/todos`처럼 로컬 서버로 바꾸면 그대로 로컬 API 테스트가 됩니다. 뒤에서 Go로 만드는 서버와도 붙여 볼 수 있습니다.

## 4. 미니 프로젝트 — 로컬 JSON 할 일(Todo) CLI

이제 배운 것을 전부 합칩니다. `add`, `list`, `done` 세 명령과 `todos.json` 파일 하나로 동작하는 Todo CLI입니다.

```bash
cargo new todo-cli && cd todo-cli
cargo add serde --features derive
cargo add serde_json
```

`src/main.rs` 전체 코드입니다.

```rust
use serde::{Deserialize, Serialize};
use std::env;
use std::error::Error;
use std::fs;
use std::path::Path;

const DATA_FILE: &str = "todos.json";

#[derive(Debug, Serialize, Deserialize)]
struct Todo {
    id: u32,
    title: String,
    done: bool,
}

fn load(path: &Path) -> Result<Vec<Todo>, Box<dyn Error>> {
    if !path.exists() {
        return Ok(Vec::new()); // 첫 실행: 빈 목록으로 시작
    }
    let raw = fs::read_to_string(path)?;
    Ok(serde_json::from_str(&raw)?)
}

fn save(path: &Path, todos: &[Todo]) -> Result<(), Box<dyn Error>> {
    let json = serde_json::to_string_pretty(todos)?;
    fs::write(path, json)?;
    Ok(())
}

fn run() -> Result<(), Box<dyn Error>> {
    let args: Vec<String> = env::args().skip(1).collect();
    let path = Path::new(DATA_FILE);
    let mut todos = load(path)?;

    match args.first().map(String::as_str) {
        Some("add") => {
            let title = args[1..].join(" ");
            if title.trim().is_empty() {
                return Err("제목을 입력하세요: todo add <제목>".into());
            }
            let id = todos.iter().map(|t| t.id).max().unwrap_or(0) + 1;
            let todo = Todo { id, title: title.trim().to_string(), done: false };
            println!("추가: #{} {}", todo.id, todo.title);
            todos.push(todo);
            save(path, &todos)?;
        }
        Some("list") => {
            if todos.is_empty() {
                println!("할 일이 없습니다.");
            }
            for t in &todos {
                let mark = if t.done { "x" } else { " " };
                println!("[{mark}] #{} {}", t.id, t.title);
            }
        }
        Some("done") => {
            let id: u32 = args
                .get(1)
                .ok_or("번호를 입력하세요: todo done <번호>")?
                .parse()?;
            let todo = todos
                .iter_mut()
                .find(|t| t.id == id)
                .ok_or_else(|| format!("#{id} 할 일이 없습니다"))?;
            todo.done = true;
            println!("완료: #{} {}", todo.id, todo.title);
            save(path, &todos)?;
        }
        _ => {
            println!("사용법:");
            println!("  todo add <제목>   할 일 추가");
            println!("  todo list         목록 보기");
            println!("  todo done <번호>  완료 처리");
        }
    }
    Ok(())
}

fn main() {
    if let Err(e) = run() {
        eprintln!("오류: {e}");
        std::process::exit(1);
    }
}
```

<div class="table-wrap" markdown="1">

| 명령 | 동작 |
| --- | --- |
| `cargo run -q -- add <제목>` | 새 할 일을 추가하고 `todos.json`에 저장 |
| `cargo run -q -- list` | `[ ]`(미완료) / `[x]`(완료) 목록 출력 |
| `cargo run -q -- done <번호>` | 해당 번호를 완료 처리하고 저장 |
| `cargo run -q --` | 사용법 출력 |

</div>

직접 실행한 결과입니다.

```bash
cargo run -q -- add 우유 사기
cargo run -q -- add Rust 복습
cargo run -q -- add serde 정리
cargo run -q -- list
cargo run -q -- done 1
cargo run -q -- list
```

```text
추가: #1 우유 사기
추가: #2 Rust 복습
추가: #3 serde 정리
[ ] #1 우유 사기
[ ] #2 Rust 복습
[ ] #3 serde 정리
완료: #1 우유 사기
[x] #1 우유 사기
[ ] #2 Rust 복습
[ ] #3 serde 정리
```

없는 번호를 완료하려 하면 오류 메시지를 내고 종료 코드 1로 끝납니다.

```bash
cargo run -q -- done 99
```

```text
오류: #99 할 일이 없습니다
```

`todos.json`은 사람이 읽을 수 있는 들여쓰기 JSON으로 저장됩니다.

```json
[
  {
    "id": 1,
    "title": "우유 사기",
    "done": true
  },
  {
    "id": 2,
    "title": "Rust 복습",
    "done": false
  },
  {
    "id": 3,
    "title": "serde 정리",
    "done": false
  }
]
```

### 코드에서 짚어 둘 다섯 가지

1. **인자 파싱** — `env::args()`의 첫 번째 값은 프로그램 경로라서 `.skip(1)`로 버립니다. 나머지를 `Vec<String>`으로 모아 `args.first()`를 `match`하면 서브커맨드 분기가 깔끔합니다. `add` 뒤의 여러 단어는 `args[1..].join(" ")`로 다시 붙여 `todo add 우유 사기`처럼 따옴표 없이 쓸 수 있습니다.
2. **ID 만들기** — 따로 카운터를 저장하지 않고 지금 목록의 최댓값 + 1로 정합니다. 파일이 비어 있으면 `max()`가 `None`이라 `unwrap_or(0) + 1`로 1부터 시작합니다.
3. **`run()`과 `main()` 분리** — `main`이 `Result`를 반환하면 오류가 `Error: ...` 형식으로 영문 출력됩니다. 핵심 로직을 `run() -> Result<(), Box<dyn Error>>`에 넣고 `main`에서 받아 `오류: ...`를 stderr에 찍고 `exit(1)`하면 메시지와 종료 코드를 모두 우리 마음대로 정할 수 있습니다. `Box<dyn Error>` 덕분에 `"문자열".into()`, `ParseIntError`, `serde_json::Error`, `io::Error`가 모두 같은 반환 타입으로 들어옵니다.
4. **빌림과 수정** — `done`에서는 `todos.iter_mut().find(...)`로 가변 참조를 하나만 꺼내 `done = true`로 바꿉니다. 1편의 빌림 규칙(가변 참조는 한 번에 하나)이 그대로 적용되는 부분입니다.
5. **데이터 파일 위치** — `todos.json`은 현재 작업 디렉터리에 생깁니다. 어디서 실행하든 같은 파일을 쓰고 싶으면 `std::env::var("TODO_FILE")`로 경로를 받거나 홈 디렉터리를 구하는 크레이트를 추가하세요. 또 파일을 쓰는 도중 프로그램이 꺼지면 내용이 깨질 수 있으니, 실무에서는 임시 파일에 쓰고 `fs::rename`으로 바꿔치기하는 방법을 씁니다.

직접 해 보면 좋은 확장 3가지:

1. `remove <번호>` 명령을 추가해 `todos.retain(|t| t.id != id)`로 삭제하고 저장해 보세요.
2. `list --all`·`list --open` 같은 플래그를 받아 완료된 항목을 걸러 보세요.
3. 인자 파싱이 복잡해지면 `clap` 크레이트로 `#[derive(Parser)]` 기반 CLI로 바꾸면 `--help`가 자동으로 생깁니다.

## 5. 오늘의 핵심 체크리스트 4줄

1. **파일 I/O** — `fs::write` / `fs::read_to_string`은 파일 전체를 한 번에, `BufReader::lines()`는 한 줄씩 읽는다. 이어 쓰기는 `File::options().append(true).open()`. 실패는 `?`로 전파하고 `fn main() -> Result<(), Box<dyn Error>>`로 받는다.
2. **JSON** — `serde`의 `#[derive(Serialize, Deserialize)]` + `serde_json`. `to_string_pretty`로 파일에 쓰고 `from_str`으로 읽는다. 빠진 필드는 `#[serde(default)]`, 타입 오류는 줄·열까지 알려 준다.
3. **HTTP** — `reqwest`의 `blocking` 클라이언트. `timeout`과 `user_agent`를 명시하고, `send()`가 성공해도 상태 코드를 먼저 확인한 뒤 `.json::<T>()`로 파싱한다.
4. **CLI** — `env::args().skip(1)`로 인자를 모아 `match`로 서브커맨드를 나눈다. 핵심 로직은 `Result`를 반환하는 `run()`에 넣고, `main`은 오류 메시지와 종료 코드만 책임진다.

## 공식 문서 링크

- [The Rust Programming Language — 9. Error Handling](https://doc.rust-lang.org/book/ch09-00-error-handling.html) — `Result`, `?` 연산자, 에러 전파
- [The Rust Programming Language — 12. An I/O Project: Building a Command Line Program](https://doc.rust-lang.org/book/ch12-00-an-io-project.html) — CLI 프로젝트 구성
- [std::fs](https://doc.rust-lang.org/std/fs/) — `read_to_string`, `write`, `read` 등 파일 시스템 함수
- [std::io::BufReader](https://doc.rust-lang.org/std/io/struct.BufReader.html) — 버퍼 읽기와 `lines()`
- [std::env::args](https://doc.rust-lang.org/std/env/fn.args.html) — 명령행 인자
- [Serde — 데이터 모델과 derive](https://serde.rs/) — `Serialize`, `Deserialize`, `#[serde(...)]` 속성
- [serde_json](https://docs.rs/serde_json) — `to_string_pretty`, `from_str`, `Value`
- [reqwest — blocking module](https://docs.rs/reqwest/latest/reqwest/blocking/) — `Client`, `RequestBuilder`, `Response`
- [JSONPlaceholder](https://jsonplaceholder.typicode.com/) — 연습용 공개 REST API

다음 편에서는 `Result<T, E>`와 커스텀 에러 타입, `#[test]` 단위 테스트로 CLI를 더 단단하게 다듬고, 환경 변수·설정 파일을 함께 다뤄 보겠습니다.
