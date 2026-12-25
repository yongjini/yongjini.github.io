---
layout: post
title: "[Rust 입문 #1] 소유권(Ownership)·빌림(Borrowing)·라이프타임 한 번에 감 잡기"
description: "[Rust 입문 #1] GC 없이도 메모리 안전성을 지키는 Rust의 소유권(Ownership)·빌림(Borrowing)·라이프타임(Lifetime)을 정리합니다. 빌림 규칙 2가지와 E0382·E0499·E0502 에러 읽는 법, 라이프타임 'a를 최소 예제로 설명합니다."
date: 2026-12-24 20:00:00 +0900
categories: ["Rust"]
tags: ["Rust", "Ownership", "Borrowing", "Lifetime", "메모리안전성"]
image:
  path: /images/rust-study-01.png
---

> 문법이 처음이라면 먼저 [[Rust 기초 #0] 완전 초보를 위한 기본 문법·예제 가이드](/rust-basics-syntax-00/)를 보고 오세요!

C나 C++ 프로젝트를 보면 메모리 관련 결함이 취약점의 큰 몫을 차지합니다. 버퍼 오버플로, 해제한 메모리를 다시 쓰는 use-after-free, 같은 메모리를 두 번 해제하는 double free 같은 것들입니다. 마이크로소프트 보안대응센터(MSRC)도 2019년 글에서 마이크로소프트 제품에 할당되는 CVE의 약 70%가 메모리 안전성 문제라고 짚었습니다.

Rust는 이 문제를 **런타임 가비지 컬렉터(GC) 없이, 컴파일 단계에서** 해결하려는 언어입니다. 그 중심에 있는 규칙이 이 글의 주제인 **소유권(Ownership)**, **빌림(Borrowing)**, **라이프타임(Lifetime)** 입니다. 처음에는 컴파일러가 유난히 깐깐하다고 느껴지지만, 규칙 세 가지를 이해하고 나면 "아, 컴파일러가 대신 버그를 잡아 주고 있구나"라는 감이 옵니다.

이 글은 C · Python · Go를 조금은 다뤄 본 개발자와 보안 실무자를 위한 첫 편입니다. 모든 코드는 `rustc 1.100.1`(2026년 12월 기준 안정판)에서 컴파일·실행을 확인했습니다.

## 1. GC 없이도 안전하다는 말의 뜻 — 스택, 힙, Move vs Copy

### 스택과 힙, 그리고 "주인"이라는 개념

Rust의 소유권을 이해하려면 먼저 값이 어디에 사는지 알아야 합니다.

<div class="table-wrap" markdown="1">

| 구분 | 스택(Stack) | 힙(Heap) |
| --- | --- | --- |
| 저장 대상 | 크기가 컴파일 시점에 정해진 값 (`i32`, `bool`, 고정 배열 등) | 크기가 런타임에 정해지거나 커질 수 있는 데이터 (`String`, `Vec<T>` 등) |
| 할당·해제 | 함수 호출 시 자동 push, 종료 시 자동 pop | 할당자(allocator)가 빈 공간을 찾아 주고, 해제 시 반납 |
| 접근 속도 | 빠름 | 스택에 있는 포인터를 따라가야 해서 상대적으로 느림 |

</div>

`String::from("hello")`를 만들면 스택에는 포인터 · 길이 · 용량 세 값이, 힙에는 실제 글자 데이터가 저장됩니다. 문제는 이 조합을 복사할 때 생깁니다. 포인터만 그대로 복사하면 두 변수가 같은 힙 메모리를 가리키게 되어, 둘 다 스코프를 벗어날 때 같은 메모리를 두 번 해제하는 double free가 납니다.

그래서 Rust는 대입할 때 포인터를 복사하는 대신 **소유권을 통째로 넘깁니다(move)**. 원래 변수는 더 이상 쓸 수 없게 됩니다.

<div class="table-wrap" markdown="1">

| 타입 성격 | 대입(`let b = a;`) 시 동작 | 대표 예 |
| --- | --- | --- |
| **Copy** | 값이 복사되고 원본도 계속 사용 가능 | `i32`, `u64`, `f64`, `bool`, `char`, `&T`(불변 참조), Copy 타입으로만 이뤄진 튜플 |
| **Move** | 소유권이 이동하고 원본은 사용 불가 | `String`, `Vec<T>`, `Box<T>`, 대부분의 사용자 정의 `struct` |

</div>

### 직접 확인: Copy vs Move

```rust
fn main() {
    // Copy 타입: 대입해도 원본이 그대로 살아 있다
    let x = 5;
    let y = x;
    println!("x = {x}, y = {y}");

    // Copy가 아닌 String: 소유권이 s1에서 s2로 이동한다
    let s1 = String::from("rust");
    let s2 = s1;
    println!("s2 = {s2}");
    // println!("s1 = {s1}"); // 주석을 풀면 error[E0382]

    // 소유권을 넘기지 않고 빌려 쓰기
    let s3 = &s2;
    println!("s3 = {s3}, s2 = {s2}");
}
```

실행 결과는 다음과 같습니다.

```text
x = 5, y = 5
s2 = rust
s3 = rust, s2 = rust
```

### GC 없이 어떻게 정리되나

Rust에서는 값이 스코프를 벗어나는 순간 `drop` 함수가 자동 호출됩니다. 소유자가 하나뿐이고 스코프 종료 지점은 컴파일 시점에 정해지므로, **언제 메모리를 반환할지가 결정적으로 정해집니다.** 백그라운드에서 힙을 훑는 GC가 필요 없고, stop-the-world 같은 멈춤 현상도 없습니다.

여러 곳에서 같은 데이터를 소유해야 한다면 `Rc<T>`(단일 스레드)나 `Arc<T>`(멀티스레드)로 참조 카운팅을 쓰고, 값을 공유하면서 바꿔야 한다면 `RefCell<T>`나 `Mutex<T>`를 함께 씁니다. 이것들은 GC가 아니라 명시적인 참조 카운트 · 잠금입니다.

### 보안 관점에서 왜 중요한가

- use-after-free와 double free는 **컴파일이 거부**됩니다. 이미 소유권이 넘어간 변수를 쓰려 하면 컴파일러가 먼저 막습니다.
- 슬라이스나 `Vec<T>`의 인덱스 접근은 경계를 검사합니다. 잘못된 인덱스는 메모리를 덮어쓰는 대신 런타임 panic으로 멈춥니다.
- 단, `unsafe` 블록과 C 라이브러리를 부르는 FFI 경계에서는 개발자가 직접 안전성을 보장해야 합니다. Rust가 안전하다는 말은 "안전한 Rust 코드(safe Rust)"의 이야기입니다.

## 2. 빌림 규칙 2가지: &T 여러 개 또는 &mut T 하나

소유권을 매번 넘기면 불편합니다. 함수에 값을 잠깐 보여 주기만 하고 싶을 때마다 소유권을 넘겼다가 돌려받아야 하니까요. 이때 쓰는 것이 **빌림(Borrowing)**, 즉 참조입니다.

> **빌림 규칙**
> 1. 불변 참조 `&T`는 **동시에 여러 개**를 만들 수 있다. (읽기 전용)
> 2. 가변 참조 `&mut T`는 **한 번에 딱 하나**만 만들 수 있다. (읽기 + 쓰기, 독점)
> 3. 같은 값에 대해 불변 참조와 가변 참조를 **동시에** 가질 수 없다.

이 규칙을 한 줄로 줄이면 **"별칭(aliasing) 또는 가변성(mutability), 둘 중 하나만"(aliasing XOR mutability)** 입니다. 여러 곳에서 같은 메모리를 동시에 읽는 건 안전하지만, 누군가 읽는 동안 다른 곳에서 그 메모리를 바꾸면 데이터 레이스나 반복자 무효화 같은 문제가 생깁니다. Rust는 이 조합을 컴파일 단계에서 금지합니다.

### 읽기와 쓰기 빌림 연습

```rust
fn length(s: &str) -> usize {
    s.len()
}

fn append_tag(s: &mut String) {
    s.push_str(" [checked]");
}

fn main() {
    let mut log = String::from("login failed");
    append_tag(&mut log);
    println!("{log} ({} bytes)", length(&log));

    // 가변 빌림이 끝난 뒤에는 불변 빌림을 여러 개 만들 수 있다
    let a = &log;
    let b = &log;
    println!("{a} / {b}");
}
```

```text
login failed [checked] (22 bytes)
login failed [checked] / login failed [checked]
```

여기서 눈여겨볼 점이 두 가지 있습니다.

- `append_tag(&mut log)`처럼 내용을 바꾸는 함수에는 `&mut String`을, `length(&log)`처럼 읽기만 하는 함수에는 `&str`을 받습니다. `&String`을 넘겨도 `&str`로 자동 변환(deref coercion)되기 때문에, 함수 매개변수는 `&str`로 열어 두는 편이 문자열 리터럴과 `String`을 모두 받을 수 있어 유연합니다.
- 메서드의 `&self` / `&mut self`도 같은 규칙입니다. 읽기만 하면 `&self`, 상태를 바꾸면 `&mut self`, 소유권을 소비하면 `self`입니다.

### 빌림은 "마지막으로 쓰는 곳"까지다

처음에는 "참조는 스코프가 끝날 때까지 유지된다"고 오해하기 쉽습니다. 하지만 현대 Rust(2018 에디션 이후)의 빌림 검사기는 **참조가 마지막으로 사용되는 지점**까지만 빌림을 유지합니다. 이를 NLL(Non-Lexical Lifetimes)이라고 합니다.

```rust
fn main() {
    let mut s = String::from("hello");
    let r1 = &s;
    println!("{r1}"); // r1의 마지막 사용 지점
    let r2 = &mut s;  // 이제 가변 참조를 빌려도 된다
    r2.push_str(", world");
    println!("{r2}");
}
```

```text
hello
hello, world
```

`r1`을 마지막으로 쓴 뒤에는 불변 빌림이 끝난 것으로 보기 때문에 `r2 = &mut s`가 허용됩니다. 덕분에 실무 코드에서 빌림 범위를 억지로 좁히느라 블록을 중첩할 일이 줄어듭니다.

### 어떤 빌림이 필요할지 빠르게 고르기

<div class="table-wrap" markdown="1">

| 하고 싶은 일 | 함수 매개변수 · 변수 형태 | 비고 |
| --- | --- | --- |
| 읽기만 하기 | `&T`, `&str` | 여러 개 동시에 가능 |
| 내용 바꾸기 | `&mut T`, `&mut String` | 원본 변수도 `mut`여야 함, 동시에 하나만 |
| 소유권을 넘겨받아 보관 · 반환 | `T` | 호출 후 원본은 사용 불가 |
| 새 값 만들어 돌려주기 | `-> T` | 호출자가 소유권을 받음 |

</div>

## 3. 컴파일러 에러는 선생님 — 실제 메시지 읽는 법

Rust 입문자가 가장 많이 만나는 에러 두 가지를 실제 컴파일러 출력 그대로 보겠습니다. 메시지의 각 줄이 무엇을 말하는지 읽을 줄 알면 고치는 속도가 확 달라집니다.

### 에러 ①: `borrow of moved value` (E0382)

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1;
    println!("s1 = {s1}, s2 = {s2}");
}
```

```text
error[E0382]: borrow of moved value: `s1`
 --> src/main.rs:4:21
  |
2 |     let s1 = String::from("hello");
  |         -- move occurs because `s1` has type `String`, which does not implement the `Copy` trait
3 |     let s2 = s1;
  |              -- value moved here
4 |     println!("s1 = {s1}, s2 = {s2}");
  |                     ^^ value borrowed here after move
  |
help: consider cloning the value if the performance cost is acceptable
  |
3 |     let s2 = s1.clone();
  |                ++++++++
```

읽는 순서는 이렇습니다.

- 첫 줄 `error[E0382]`는 에러 종류와 코드입니다. `rustc --explain E0382`를 실행하거나 [에러 코드 문서](https://doc.rust-lang.org/error_codes/E0382.html)를 보면 상세 설명이 나옵니다.
- `--> src/main.rs:4:21`은 문제가 난 파일 · 줄 · 칸입니다. 4번째 줄 21번째 칸, 즉 `{s1}`을 가리킵니다.
- `-- value moved here`는 3번째 줄에서 소유권이 이미 넘어갔다는 표시이고, `^^ value borrowed here after move`는 이동한 뒤에 빌려 쓰려 했다는 표시입니다.
- `help:`는 컴파일러가 제안하는 수정안입니다.

**고치는 법은 의도에 따라 다릅니다.**

1. 복사본이 정말 필요 없다면 **빌리기**: `let s2 = &s1;` — 이제 `s1`과 `s2` 모두 쓸 수 있습니다.
2. 독립된 소유 값이 필요하면 **복사(깊은 복사)**: `let s2 = s1.clone();` — 힙 데이터를 새로 복제하므로 비용이 듭니다. 컴파일러가 제안하는 `clone()`이 항상 정답은 아니라는 점을 기억하세요.
3. 순서 바꾸기: `s1`을 다 쓴 뒤에 이동하면 됩니다.
4. 함수에 넘겨서 이동이 일어났다면, 함수가 소유권을 가질 필요가 없는지 확인하고 `&str`/`&T`를 받도록 시그니처를 바꿉니다.

### 에러 ②: `cannot borrow as mutable more than once` (E0499)

```rust
fn main() {
    let mut s = String::from("hello");
    let r1 = &mut s;
    let r2 = &mut s;
    println!("{r1} {r2}");
}
```

```text
error[E0499]: cannot borrow `s` as mutable more than once at a time
 --> src/main.rs:4:14
  |
3 |     let r1 = &mut s;
  |              ------ first mutable borrow occurs here
4 |     let r2 = &mut s;
  |              ^^^^^^ second mutable borrow occurs here
5 |     println!("{r1} {r2}");
  |                -- first borrow later used here
```

"가변 참조가 이미 있는데 두 번째 가변 참조를 만들었다"는 뜻입니다. 마지막 줄 `first borrow later used here`가 중요한데, `r1`을 그 뒤에 다시 쓰기 때문에 첫 번째 빌림이 아직 살아 있다고 판단한 것입니다.

고치는 방법은 **가변 빌림 두 개가 겹치지 않게 순서를 나누는 것**입니다.

```rust
fn main() {
    let mut s = String::from("hello");
    let r1 = &mut s;
    r1.push_str(", world");
    println!("{r1}"); // r1의 마지막 사용
    let r2 = &mut s;  // 이제 새 가변 참조를 빌려도 된다
    r2.push_str("!");
    println!("{r2}");
}
```

```text
hello, world
hello, world!
```

### 에러 ③: 불변 빌림이 있는데 가변 빌림 시도 (E0502)

```rust
fn main() {
    let mut s = String::from("hello");
    let r1 = &s;
    let r2 = &mut s;
    println!("{r1} {r2}");
}
```

```text
error[E0502]: cannot borrow `s` as mutable because it is also borrowed as immutable
 --> src/main.rs:4:14
  |
3 |     let r1 = &s;
  |              -- immutable borrow occurs here
4 |     let r2 = &mut s;
  |              ^^^^^^ mutable borrow occurs here
5 |     println!("{r1} {r2}");
  |                -- immutable borrow later used here
```

이것도 같은 원리입니다. `r1`을 마지막으로 쓰는 지점 이후에 `&mut s`를 만들거나, `r1`이 필요 없다면 먼저 출력한 뒤 `r2`를 만들면 됩니다.

### 에러를 읽는 팁

- `cargo check`는 실행 파일을 만들지 않고 타입 검사만 하므로 `cargo build`보다 빠릅니다. 빌림 에러를 고치는 동안에는 `cargo check`를 애용하세요.
- 메시지의 `help:`가 제안하는 코드를 그대로 적용하기 전에, 내가 정말 소유권을 넘길 의도였는지 먼저 생각해 보세요. 빌림으로 충분한데 `clone()`을 넣으면 불필요한 복사가 생깁니다.
- 에러 코드는 [Rust 에러 코드 인덱스](https://doc.rust-lang.org/error_codes/)에서 검색할 수 있습니다.

## 4. 라이프타임 `'a`를 처음 만날 때 보는 법

라이프타임은 입문자가 가장 겁을 먹는 주제입니다. 하지만 처음 이해할 때 필요한 핵심은 하나입니다.

> **라이프타임 표기 `'a`는 값의 수명을 늘리거나 줄이는 주문이 아니라, 여러 참조 사이의 "수명 관계"를 컴파일러에 알려 주는 이름표입니다.**

### 라이프타임이 왜 필요한가: 둘 중 어느 쪽을 돌려줄지 모를 때

```rust
fn longest(a: &str, b: &str) -> &str {
    if a.len() >= b.len() { a } else { b }
}

fn main() {
    println!("{}", longest("rust", "go"));
}
```

```text
error[E0106]: missing lifetime specifier
 --> src/main.rs:1:33
  |
1 | fn longest(a: &str, b: &str) -> &str {
  |               ----     ----     ^ expected named lifetime parameter
  |
  = help: this function's return type contains a borrowed value, but the signature does not say whether it is borrowed from `a` or `b`
help: consider introducing a named lifetime parameter
  |
1 | fn longest<'a>(a: &'a str, b: &'a str) -> &'a str {
  |           ++++     ++          ++          ++
```

`longest`는 두 참조 중 하나를 그대로 돌려줍니다. 그런데 컴파일러는 반환된 참조가 `a`에서 온 것인지 `b`에서 온 것인지 알 수 없습니다. 둘의 수명이 다를 수 있으니, 결과를 언제까지 써도 안전한지 판단할 근거가 없는 것입니다. 그래서 이름표를 붙이라고 요구합니다.

### 최소 예제로 고쳐 보기

```rust
fn longest<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() >= b.len() { a } else { b }
}

fn main() {
    let a = String::from("ownership");
    let b = String::from("borrow");
    let result = longest(&a, &b);
    println!("longer = {result}");
}
```

```text
longer = ownership
```

의미를 풀어 보면 이렇습니다.

- `a: &'a str`, `b: &'a str`: 두 입력 참조는 모두 `'a`라는 수명 구간 동안 유효해야 합니다.
- `-> &'a str`: 반환되는 참조도 `'a`보다 오래 살 수 없습니다.
- 호출할 때 컴파일러는 `a`와 `b` 중 **더 짧게 사는 쪽**을 기준으로 `'a`를 정합니다. 즉 `longest`의 결과는 두 입력 중 하나라도 사라지면 더 이상 쓸 수 없습니다.

`'a`는 "몇 초", "몇 줄" 같은 실제 시간이 아니라 컴파일러가 관계를 따지는 **구간 이름**입니다. 그리고 대부분의 경우 Rust는 규칙에 따라 라이프타임을 자동으로 생략(elision)해 주기 때문에, 위 `longest`처럼 입력이 둘 이상이고 그중 하나를 반환할 때만 직접 적으면 됩니다.

### 라이프타임이 막아 주는 것: 댕글링 참조

```rust
fn longest<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() >= b.len() { a } else { b }
}

fn main() {
    let a = String::from("hello");
    let r;
    {
        let b = String::from("hi");
        r = longest(&a, &b);
    }
    println!("longest = {r}");
}
```

```text
error[E0597]: `b` does not live long enough
  --> src/main.rs:10:25
   |
 9 |         let b = String::from("hi");
   |             - binding `b` declared here
10 |         r = longest(&a, &b);
   |                         ^^ borrowed value does not live long enough
11 |     }
   |     - `b` dropped here while still borrowed
12 |     println!("longest = {r}");
   |                          - borrow later used here
```

`b`가 블록을 벗어나 해제된 뒤에도 `r`이 `b`를 가리킬 수 있으니 컴파일러가 막은 것입니다. C++라면 댕글링 참조가 되어 실행 중에 이상한 값을 읽었을 상황입니다.

고치는 방법은 두 가지입니다.

- `b`를 더 오래 살게 블록 밖으로 옮긴다.
- 반환값이 참조일 필요가 없다면 **소유권이 있는 `String`을 반환**한다. 예: `fn longest_owned(a: &str, b: &str) -> String { if a.len() >= b.len() { a.to_string() } else { b.to_string() } }`

### 구조체가 참조를 들고 있을 때

라이프타임 표기는 함수뿐 아니라 구조체에서도 만납니다. 구조체의 필드가 다른 데이터를 빌려 저장하면, 그 데이터보다 구조체가 오래 살 수 없다는 것을 표시해야 합니다.

```rust
struct Parser<'a> {
    input: &'a str,
}

impl<'a> Parser<'a> {
    fn new(input: &'a str) -> Self {
        Self { input }
    }

    fn first_word(&self) -> &str {
        self.input.split_whitespace().next().unwrap_or("")
    }
}

fn main() {
    let p = Parser::new("rust borrow checker");
    println!("첫 단어: {}", p.first_word());
}
```

```text
첫 단어: rust
```

`Parser<'a>`는 "`'a`만큼 사는 `&str`을 빌려 둔다"는 뜻입니다. `first_word(&self) -> &str`에서 반환 참조가 `self`의 수명을 따른다는 것은 생략 규칙으로 자동 처리됩니다.

> `'static`은 프로그램 전체 동안 유효한 수명입니다. 문자열 리터럴 `"hello"`의 타입이 `&'static str`인 이유입니다. 모든 것을 `'static`으로 만들면 빌림 검사를 피할 수 있지만, 그만큼 값이 오래 붙잡혀 메모리를 해제하지 못하므로 남용하지 않습니다.

## 5. 그대로 돌려 보는 미니 실습 (cargo run)

이제 지금까지의 내용을 한 파일에 모아 실행해 봅시다. 이벤트를 큐에 넣고 꺼내 처리하는 아주 작은 예제입니다. 소유권 이동, 불변 · 가변 빌림, 라이프타임, `&str` 매개변수가 모두 들어 있습니다.

먼저 Rust가 없다면 [rustup.rs](https://rustup.rs/) 안내대로 설치하고 확인합니다.

```bash
cargo new rust-events-01
cd rust-events-01
```

`src/main.rs`를 아래 코드로 바꿉니다.

```rust
use std::collections::VecDeque;

#[derive(Debug)]
struct Event {
    user: String,
    action: String,
}

struct EventQueue {
    events: VecDeque<Event>,
}

impl EventQueue {
    fn new() -> Self {
        Self { events: VecDeque::new() }
    }

    // &mut self: 큐의 내용을 바꾸므로 독점 빌림이 필요하다
    fn push(&mut self, event: Event) {
        self.events.push_back(event);
    }

    // &self: 읽기만 하므로 불변 빌림으로 충분하다
    fn front(&self) -> Option<&Event> {
        self.events.front()
    }

    fn pop(&mut self) -> Option<Event> {
        self.events.pop_front()
    }

    fn len(&self) -> usize {
        self.events.len()
    }
}

// 두 &str 중 더 긴 쪽을 돌려준다. 결과의 수명은 두 입력 중 짧은 쪽과 같다.
fn longer<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() >= b.len() { a } else { b }
}

fn count_chars(s: &str) -> usize {
    s.chars().count()
}

fn main() {
    let mut queue = EventQueue::new();

    let e1 = Event { user: String::from("kim"), action: String::from("login_failed") };
    let e2 = Event { user: String::from("lee"), action: String::from("mfa_disabled") };

    queue.push(e1); // e1은 큐로 이동 — 이후 e1은 사용할 수 없다
    queue.push(e2);
    println!("대기 중인 이벤트: {}건", queue.len());

    // 불변 빌림은 동시에 여러 개 만들어도 된다
    let first = queue.front().unwrap();
    let action = &first.action;
    println!("첫 이벤트: user={}, action={}", first.user, action);

    // 소유권이 넘어오면서 큐에서 하나씩 꺼내 처리
    while let Some(ev) = queue.pop() {
        println!("처리: {} -> {}", ev.user, ev.action);
    }
    println!("남은 이벤트: {}건", queue.len());

    // 라이프타임 최소 예제
    let a = String::from("ownership");
    let b = String::from("borrow");
    println!("더 긴 단어: {}", longer(&a, &b));

    // &String은 &str로 자동 변환(deref coercion)되어 넘어간다
    let name = String::from("kim");
    println!("{}는 {}글자", name, count_chars(&name));
}
```

실행합니다.

```bash
cargo run
```

```text
대기 중인 이벤트: 2건
첫 이벤트: user=kim, action=login_failed
처리: kim -> login_failed
처리: lee -> mfa_disabled
남은 이벤트: 0건
더 긴 단어: ownership
kim는 3글자
```

### 직접 해 보면 좋은 변형 3가지

1. `queue.push(e1);` 아래에 `println!("{e1:?}");`를 추가하면 `borrow of moved value: e1`(E0382)가 납니다. `e1`을 이동한 뒤 다시 쓰려 했기 때문입니다.
2. `fn longer<'a>`에서 `'a` 표기를 지우면 `missing lifetime specifier`(E0106)가 납니다.
3. `let first = queue.front().unwrap();` 바로 뒤에 `queue.push(...)`를 넣으면, `queue`가 불변으로 빌린 상태에서 가변 빌림을 시도했다는 E0502가 납니다. `first`와 `action`을 다 쓴 뒤에 push하도록 순서를 바꾸면 해결됩니다.

## 6. 오늘의 핵심 체크리스트 3줄

1. **소유권** — 값마다 한 시점에 소유자는 하나다. 대입과 함수 전달은 기본이 이동(move)이고, `Copy` 타입만 값이 복사된다. 소유자가 스코프를 벗어나면 값이 해제된다.
2. **빌림** — 불변 참조 `&T`는 여러 개 또는 가변 참조 `&mut T` 하나. 둘을 동시에 두지 않는다. 참조의 수명은 마지막 사용 지점까지다.
3. **라이프타임 `'a`** — 값을 오래 살게 하는 마법이 아니라 참조 사이의 수명 관계를 적는 이름표다. 입력이 둘 이상이고 그중 하나를 참조로 반환할 때만 주로 직접 적는다.

## 공식 문서 링크

- [The Rust Programming Language (The Book)](https://doc.rust-lang.org/book/) — Rust 공식 입문서
- [4.1 What Is Ownership?](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html) — 소유권, 이동, `Copy`, `drop`
- [4.2 References and Borrowing](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html) — 불변 · 가변 참조와 빌림 규칙
- [10.3 Validating References with Lifetimes](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html) — 라이프타임 문법과 생략 규칙
- [Error Codes](https://doc.rust-lang.org/error_codes/) — [E0382](https://doc.rust-lang.org/error_codes/E0382.html), [E0499](https://doc.rust-lang.org/error_codes/E0499.html), [E0502](https://doc.rust-lang.org/error_codes/E0502.html), [E0106](https://doc.rust-lang.org/error_codes/E0106.html), [E0597](https://doc.rust-lang.org/error_codes/E0597.html)
- [Microsoft MSRC — A proactive approach to more secure code (2019)](https://msrc.microsoft.com/blog/2019/07/a-proactive-approach-to-more-secure-code/) — 메모리 안전성 결함과 CVE 비중
- [rustup.rs](https://rustup.rs/) — Rust 툴체인 설치 안내

다음 편에서는 `Result<T, E>`와 에러 처리, 그리고 소유권과 함께 자주 쓰는 `Option<T>` 패턴을 다져 보겠습니다.
