---
layout: post
title: "[Rust 기초 #0] 완전 초보를 위한 기본 문법·예제 가이드"
description: "[Rust 기초 #0] Rust 입문자를 위한 기본 문법 가이드. 설치와 Hello World부터 let·mut·타입·조건문·반복문·함수·배열·벡터·구조체·impl·Option/Result까지 11개 절의 예제와 실행 결과로 정리하고 장바구니 할인 계산기로 마무리합니다."
date: 2026-12-24 19:50:00 +0900
categories: ["Rust"]
tags: ["Rust", "기초문법", "문법", "입문", "예제"]
image:
  path: /images/rust-basics-00.png
---

Rust를 처음 배우기 시작하면 `let`, `mut`, `->`, `&self` 같은 낯선 표시가 한꺼번에 쏟아져 부담스럽습니다. 이 글은 프로그래밍이 완전 처음이거나 다른 언어를 잠깐 맛본 분을 위해, **Rust에서 먼저 알아 두면 좋은 기본 문법**을 11개 절의 짧은 예제와 바로 아래 실행 결과로만 정리했습니다.

모든 예제는 `rustc 1.100.1` · `cargo 1.100.1`(2026년 12월 기준 안정판, edition 2024)에서 실제로 컴파일·실행해 확인한 결과를 그대로 실었습니다. 읽기만 하지 말고 `cargo new`로 만든 프로젝트의 `src/main.rs`에 하나씩 붙여 넣어 직접 돌려 보길 권합니다.

## 1. 설치·실행 3줄 & Hello, World!

Rust는 [rustup.rs](https://rustup.rs/)에서 운영체제에 맞는 설치 안내를 따라 설치합니다. 설치는 한 번만 하면 되고, 설치가 끝나면 터미널에서 버전을 확인합니다.

```bash
rustc --version
cargo --version
```

```text
rustc 1.100.1 (20ddd0171 2026-11-25)
cargo 1.100.1 (3acc79c0c 2026-11-05)
```

가장 먼저 할 일은 화면에 한 줄을 찍는 것입니다. `main.rs` 파일을 만들고 아래처럼 씁니다.

```rust
fn main() {
    println!("Hello, World!");
}
```

`fn main()`은 프로그램이 시작하는 함수이고, `println!`은 한 줄을 출력하는 매크로입니다(이름 끝의 `!`는 매크로라는 표시). 이 파일을 아래처럼 컴파일하고 실행합니다.

```bash
rustc main.rs
./main
```

```text
Hello, World!
```

Windows에서는 `main.exe`라는 파일이 생기므로 `main.exe`를 실행합니다. 실무에서는 `cargo`라는 도구로 프로젝트를 관리합니다. 폴더와 기본 파일을 만들고 바로 실행하는 명령은 3줄이면 됩니다.

```bash
cargo new hello_rust
cd hello_rust
cargo run
```

```text
    Creating binary (application) `hello_rust` package
note: see more `Cargo.toml` keys and their definitions at https://doc.rust-lang.org/cargo/reference/manifest.html
   Compiling hello_rust v0.1.0 (/home/user/hello_rust)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 1.98s
     Running `target/debug/hello_rust`
Hello, world!
```

경로와 빌드 시간은 각자 환경에 맞게 표시됩니다. `cargo new`가 만든 `src/main.rs`에는 `println!("Hello, world!");` 한 줄이 들어 있고, 이제 이 파일을 고쳐 가며 예제를 따라 치면 됩니다.

## 2. 변수와 상수 (`let`, `let mut`, `const`)

Rust에서 변수는 `let`으로 만듭니다. 기본이 **바꿀 수 없는(불변, immutable)** 값이고, 값을 바꾸려면 `mut`를 붙여야 합니다. 상수는 `const`로 만들며 항상 타입을 적습니다.

```rust
fn main() {
    let x = 10;          // 타입 추론: i32
    let mut count = 0;   // mut: 값을 바꿀 수 있다
    count = count + 1;
    count += 2;

    const MAX_SCORE: i32 = 100; // 상수: 항상 타입을 적는다

    let price: i32 = 3_000;     // 타입 표기
    let rate: f64 = 0.1;

    println!("x = {x}");
    println!("count = {count}");
    println!("MAX_SCORE = {MAX_SCORE}");
    println!("price = {price}, rate = {rate}");
}
```

```text
x = 10
count = 3
MAX_SCORE = 100
price = 3000, rate = 0.1
```

바꿀 수 없는 변수에 값을 다시 넣으면 컴파일러가 바로 알려 줍니다.

```rust
fn main() {
    let x = 10;
    x = 20;
    println!("{x}");
}
```

```text
error[E0384]: cannot assign twice to immutable variable `x`
 --> main.rs:3:5
  |
2 |     let x = 10;
  |         - first assignment to `x`
3 |     x = 20;
  |     ^^^^^^ cannot assign twice to immutable variable
  |
help: consider making this binding mutable
  |
2 |     let mut x = 10;
  |         +++
```

에러 메시지가 "`let mut x = 10;`처럼 고치라"고 위치까지 알려 줍니다.

- `let x = 10;` — 기본은 불변. 한 번 정한 값을 실수로 바꾸지 않게 해 준다.
- `let mut x = 10;` — 값을 바꿔야 할 때만 `mut`를 붙인다.
- `const MAX_SCORE: i32 = 100;` — 상수. 항상 타입을 적고, 관례상 대문자와 밑줄로 쓴다.
- `3_000`처럼 숫자 사이의 `_`는 읽기 편하라고 넣는 구분자다. 값은 `3000`과 같다.

## 3. 자주 쓰는 기본 타입 (`i32`, `f64`, `bool`, `char`, `&str` vs `String`)

```rust
fn main() {
    let a: i32 = -42;
    let b: u8 = 255;
    let c: f64 = 3.14;
    let d: bool = true;
    let e: char = 'R';
    let f: &str = "안녕";                // 문자열 슬라이스 (빌린 문자열)
    let g: String = String::from("Rust"); // 소유한 문자열

    println!("a={a} b={b} c={c} d={d} e={e}");
    println!("f={f} g={g}");

    // 타입을 적지 않으면 정수는 i32, 실수는 f64로 추론된다
    let n = 7;
    let m = 7.0;
    println!("n: {}", std::any::type_name_of_val(&n));
    println!("m: {}", std::any::type_name_of_val(&m));

    // 크기(바이트)
    println!("i32 = {}바이트, f64 = {}바이트, bool = {}바이트, char = {}바이트",
        std::mem::size_of::<i32>(),
        std::mem::size_of::<f64>(),
        std::mem::size_of::<bool>(),
        std::mem::size_of::<char>());
}
```

```text
a=-42 b=255 c=3.14 d=true e=R
f=안녕 g=Rust
n: i32
m: f64
i32 = 4바이트, f64 = 8바이트, bool = 1바이트, char = 4바이트
```

<div class="table-wrap" markdown="1">

| 타입 | 의미 | 예 |
| --- | --- | --- |
| `i32` | 32비트 정수 (정수 기본값) | `-42`, `3_000` |
| `u32` | 음수가 없는 32비트 정수 | `30` |
| `u8` | 0~255 | `255` |
| `f64` | 64비트 실수 (실수 기본값) | `3.14` |
| `bool` | 참 / 거짓 | `true`, `false` |
| `char` | 문자 하나 (작은따옴표) | `'R'`, `'가'` |
| `&str` | 빌린 문자열 (리터럴) | `"안녕"` |
| `String` | 소유한 문자열 (늘리거나 바꿀 수 있음) | `String::from("Rust")` |

</div>

`&str`과 `String`의 차이는 처음에 이렇게 기억하면 됩니다. 큰따옴표로 바로 쓰는 `"안녕"`은 `&str`이고, 내용을 바꾸거나 이어 붙일 문자열은 `String::from("Rust")`나 `.to_string()`으로 만듭니다. 함수가 문자열을 읽기만 한다면 `&str`로 받아서 둘 다 넘길 수 있게 하는 편이 편합니다.

```rust
fn main() {
    let a: &str = "안녕";
    let b: String = String::from("Rust");

    println!("{}", greet(a));
    println!("{}", greet(&b));
    println!("{}", b + "!");
}

fn greet(name: &str) -> String {
    format!("반가워요, {name}!")
}
```

```text
반가워요, 안녕!
반가워요, Rust!
Rust!
```

## 4. 문자열 포맷팅 & 출력 (`println!`, `{}` / `{:?}`)

```rust
fn main() {
    let name = "지민";
    let age = 30;
    let pi = 3.14159;
    let items = vec![1, 2, 3];
    let maybe: Option<i32> = Some(5);

    println!("이름: {}", name);      // {} 기본 표시
    println!("이름: {name}");        // 변수명을 바로 넣기
    println!("나이: {age}살");
    println!("파이: {:.2}", pi);     // 소수점 둘째 자리까지
    println!("{items:?}");           // [1, 2, 3]  ← Debug 표시
    println!("{maybe:?}");           // Some(5)   ← Debug 표시
    println!("{0} / {1} / {0}", "Rust", "Go"); // 순서 지정

    // format!은 화면에 찍지 않고 문자열을 만들어 준다
    let line = format!("{name}: {age}살");
    println!("{line}");
}
```

```text
이름: 지민
이름: 지민
나이: 30살
파이: 3.14
[1, 2, 3]
Some(5)
Rust / Go / Rust
지민: 30살
```

- `{}`는 사람이 읽는 기본 형태로 출력합니다.
- `{:?}`는 디버그 표시로, 벡터나 `Option`처럼 안에 값이 든 타입을 한눈에 보여 줍니다.
- `{:.2}`는 소수점 둘째 자리까지, `{name}`은 변수 이름을 그대로 넣어 출력합니다.
- `format!`은 화면에 찍지 않고 문자열만 만들어 돌려줍니다. 로그 한 줄을 조립할 때 자주 씁니다.

## 5. 조건문 (`if / else if / else`, `if`를 값처럼 쓰기)

```rust
fn main() {
    let score = 85;

    if score >= 90 {
        println!("학점 A");
    } else if score >= 80 {
        println!("학점 B");
    } else {
        println!("학점 C");
    }

    // if는 값처럼 쓸 수 있다 (삼항 연산자 대신)
    let grade = if score >= 90 { "A" } else { "B" };
    println!("grade = {grade}");

    // 조건은 반드시 bool이어야 한다
    let is_pass = score >= 60;
    println!("합격? {is_pass}");
}
```

```text
학점 B
grade = B
합격? true
```

`if` 뒤의 조건에는 괄호가 필요 없고, 조건은 반드시 `bool`이어야 합니다. 숫자를 그대로 조건에 쓰면 오류가 납니다.

```rust
fn main() {
    let score = 85;
    if score {
        println!("통과");
    }
}
```

```text
error[E0308]: mismatched types
 --> main.rs:3:8
  |
3 |     if score {
  |        ^^^^^ expected `bool`, found integer
```

또 `if`는 표현식이어서 `let grade = if score >= 90 { "A" } else { "B" };`처럼 값을 바로 고를 수 있습니다. 이때 두 갈래의 타입은 같아야 합니다.

## 6. 반복문 (`loop`, `while`, `for i in 1..=5`)

```rust
fn main() {
    // loop: break로 빠져나갈 때까지 반복
    let mut n = 0;
    loop {
        n += 1;
        if n == 3 {
            break;
        }
    }
    println!("loop 결과: {n}");

    // while: 조건이 참인 동안 반복
    let mut countdown = 3;
    while countdown > 0 {
        println!("카운트다운 {countdown}");
        countdown -= 1;
    }

    // for: 1..=5는 1부터 5까지 (양 끝 포함)
    for i in 1..=5 {
        print!("{i} ");
    }
    println!();

    // for: 1..5는 1부터 4까지 (끝 제외)
    for i in 1..5 {
        print!("{i} ");
    }
    println!();

    // 1부터 100까지 합계
    let mut total = 0;
    for i in 1..=100 {
        total += i;
    }
    println!("1~100 합계: {total}");
}
```

```text
loop 결과: 3
카운트다운 3
카운트다운 2
카운트다운 1
1 2 3 4 5 
1 2 3 4 
1~100 합계: 5050
```

- `loop`는 무한 반복이고, 안에서 `break`를 만나면 빠져나옵니다.
- `while`은 조건이 참인 동안 반복합니다.
- `for i in 1..=5`는 1부터 5까지(양 끝 포함), `1..5`는 1부터 4까지(끝 제외)입니다. `=`가 있으면 끝 값을 포함한다고 기억하면 됩니다.
- 개수가 정해진 반복에는 `for`가 `while`보다 안전합니다. 조건을 잘못 적어 한 번 더 도는 실수를 줄여 줍니다.

## 7. 함수 (`fn`, 매개변수, 반환값 `->`, 마지막 줄 리턴)

```rust
fn main() {
    say_hello();

    let sum = add(3, 5);
    println!("3 + 5 = {sum}");

    let area = rectangle_area(4.0, 2.5);
    println!("넓이 = {area}");

    let max = larger(10, 7);
    println!("더 큰 값 = {max}");
}

// 반환값이 없으면 반환 타입을 생략한다
fn say_hello() {
    println!("안녕! 함수야");
}

fn add(a: i32, b: i32) -> i32 {
    a + b // 마지막 줄에 세미콜론 없이 쓰면 반환값이 된다
}

fn rectangle_area(width: f64, height: f64) -> f64 {
    return width * height; // return을 명시해도 된다
}

fn larger(a: i32, b: i32) -> i32 {
    if a > b { a } else { b }
}
```

```text
안녕! 함수야
3 + 5 = 8
넓이 = 10
더 큰 값 = 10
```

- 매개변수에는 항상 타입을 적습니다(`a: i32`).
- 반환값이 있으면 `-> 타입`을 적습니다. 없으면 생략합니다.
- 마지막 줄에 **세미콜론 없이** 식을 쓰면 그 값이 반환됩니다. `return`을 써도 됩니다.

마지막 줄에 세미콜론을 붙이면 반환값이 사라져 타입 오류가 납니다. 컴파일러가 세미콜론을 지우라고 알려 줍니다.

```rust
fn add(a: i32, b: i32) -> i32 {
    a + b;
}

fn main() {
    println!("{}", add(1, 2));
}
```

```text
error[E0308]: mismatched types
 --> main.rs:1:27
  |
1 | fn add(a: i32, b: i32) -> i32 {
  |    ---                    ^^^ expected `i32`, found `()`
  |    |
  |    implicitly returns `()` as its body has no tail or `return` expression
2 |     a + b;
  |          - help: remove this semicolon to return this value
```

## 8. 배열과 벡터 (`[i32; 3]`, `Vec<i32>`, `push`, 반복)

```rust
fn main() {
    // 배열: 크기가 고정
    let numbers: [i32; 3] = [10, 20, 30];
    println!("첫 값: {}", numbers[0]);
    println!("길이: {}", numbers.len());

    // 벡터: 크기가 바뀔 수 있음
    let mut fruits = vec!["사과", "바나나"];
    fruits.push("포도");
    println!("fruits = {fruits:?}");
    println!("개수: {}", fruits.len());

    // 반복
    for fruit in &fruits {
        println!("과일: {fruit}");
    }

    // 인덱스로 꺼내기
    println!("2번째: {}", fruits[1]);

    // 안전하게 꺼내기: 값이 없으면 None
    println!("get(10) = {:?}", fruits.get(10));

    // 합계
    let mut total = 0;
    for n in numbers {
        total += n;
    }
    println!("합계: {total}");
}
```

```text
첫 값: 10
길이: 3
fruits = ["사과", "바나나", "포도"]
개수: 3
과일: 사과
과일: 바나나
과일: 포도
2번째: 바나나
get(10) = None
합계: 60
```

- 배열 `[i32; 3]`은 크기가 처음부터 정해져 있고 바꿀 수 없습니다.
- 벡터 `Vec<i32>`는 `vec![]`로 만들고 `push`로 늘립니다.
- `for fruit in &fruits`처럼 `&`를 붙이면 벡터를 통째로 넘기지 않고 빌려서 하나씩 읽습니다.
- `fruits[10]`처럼 범위를 벗어난 인덱스를 쓰면 컴파일은 되지만 실행 중에 멈춥니다(`index out of bounds: the len is 3 but the index is 10`). 값이 없는 것이 정상일 수 있는 자리라면 `get()`을 쓰세요. `Some`/`None`으로 안전하게 돌려줍니다.

## 9. 구조체와 `impl` 메서드

```rust
struct User {
    name: String,
    age: u32,
}

impl User {
    // 생성자처럼 쓰는 함수 (관례상 이름은 new)
    fn new(name: &str, age: u32) -> User {
        User {
            name: String::from(name),
            age,
        }
    }

    // &self: 자기 자신을 빌려서 읽기만 한다
    fn introduce(&self) -> String {
        format!("{} ({}세)", self.name, self.age)
    }

    // &mut self: 자기 자신의 값을 바꾼다
    fn birthday(&mut self) {
        self.age += 1;
    }
}

fn main() {
    let mut user = User::new("지민", 30);
    println!("{}", user.introduce());

    user.birthday();
    println!("{}", user.introduce());
    println!("이름: {}, 나이: {}", user.name, user.age);
}
```

```text
지민 (30세)
지민 (31세)
이름: 지민, 나이: 31
```

- `struct`는 관련 있는 값을 한 묶음으로 만듭니다. `User { name: ..., age: ... }`처럼 필드 이름을 적어 만듭니다.
- `impl User { ... }` 안의 함수가 메서드이고, 첫 번째 매개변수로 `&self`(읽기) 또는 `&mut self`(수정)를 받습니다.
- `&self`가 없는 `new`는 `User::new(...)`처럼 타입 이름으로 부릅니다.

## 10. `Option` / `Result` 맛보기 (에러 대신 안전하게 꺼내기 — `match` 최소 예제)

```rust
fn main() {
    let scores = vec![90, 85];

    // Option: 값이 있을 수도(Some), 없을 수도(None)
    let first = scores.first();
    match first {
        Some(v) => println!("첫 점수: {v}"),
        None => println!("점수가 없습니다"),
    }

    let tenth = scores.get(9);
    match tenth {
        Some(v) => println!("10번째 점수: {v}"),
        None => println!("10번째 점수가 없습니다"),
    }

    // if let: Some일 때만 꺼내기
    if let Some(v) = scores.get(1) {
        println!("두 번째 점수: {v}");
    }

    // Result: 성공(Ok) 또는 실패(Err)
    match parse_age("27") {
        Ok(age) => println!("나이: {age}"),
        Err(msg) => println!("오류: {msg}"),
    }

    match parse_age("스물일곱") {
        Ok(age) => println!("나이: {age}"),
        Err(msg) => println!("오류: {msg}"),
    }

    match parse_age("-3") {
        Ok(age) => println!("나이: {age}"),
        Err(msg) => println!("오류: {msg}"),
    }
}

fn parse_age(text: &str) -> Result<i32, String> {
    match text.parse::<i32>() {
        Ok(age) if age >= 0 => Ok(age),
        Ok(_) => Err(String::from("나이는 0 이상이어야 합니다")),
        Err(_) => Err(format!("숫자가 아닙니다: {text}")),
    }
}
```

```text
첫 점수: 90
10번째 점수가 없습니다
두 번째 점수: 85
나이: 27
오류: 숫자가 아닙니다: 스물일곱
오류: 나이는 0 이상이어야 합니다
```

- `Option<T>`는 "값이 있을 수도 있고 없을 수도 있다"를 타입으로 표현합니다. `Some(값)` 또는 `None`입니다. `vec.get(i)`가 `Option`을 돌려줍니다.
- `Result<T, E>`는 "성공하면 `Ok(값)`, 실패하면 `Err(이유)`"를 표현합니다. `"27".parse::<i32>()`처럼 실패할 수 있는 작업이 `Result`를 돌려줍니다.
- `match`로 두 경우를 모두 적으면 "값이 없는 경우를 까먹는" 실수를 막아 줍니다. `if let Some(v) = ...`는 한쪽만 처리하면 될 때 짧게 씁니다.
- `unwrap()`은 값이 없거나 실패하면 프로그램을 멈추게 합니다(panic). 연습에는 편하지만 실제 코드에서는 `match`로 처리하는 습관을 들이세요.

## 11. 한 번에 따라 치는 미니 예제 — 장바구니 할인 계산기

앞에서 배운 구조체, `impl`, `Vec`, `for`, `if`, 함수, 포맷팅을 한 파일에 모았습니다. `src/main.rs`에 통째로 붙여 넣고 `cargo run`으로 실행해 보세요.

```rust
struct Item {
    name: String,
    price: u32,
    qty: u32,
}

impl Item {
    fn new(name: &str, price: u32, qty: u32) -> Item {
        Item {
            name: String::from(name),
            price,
            qty,
        }
    }

    fn total(&self) -> u32 {
        self.price * self.qty
    }
}

// 5만 원 이상이면 10%, 회원이면 5%를 더 깎아 준다
fn discount_percent(amount: u32, is_member: bool) -> u32 {
    let base = if amount >= 50_000 { 10 } else { 0 };
    if is_member { base + 5 } else { base }
}

fn main() {
    let cart = vec![
        Item::new("Rust 입문서", 28_000, 1),
        Item::new("Go 입문서", 24_000, 1),
        Item::new("키보드", 89_000, 1),
    ];

    let mut subtotal = 0;
    for item in &cart {
        println!("{} x{} = {}원", item.name, item.qty, item.total());
        subtotal += item.total();
    }

    let is_member = true;
    let percent = discount_percent(subtotal, is_member);
    let discount = subtotal * percent / 100;
    let final_price = subtotal - discount;

    println!("----------------");
    println!("합계: {subtotal}원");
    println!("할인율: {percent}% (회원: {is_member})");
    println!("할인 금액: {discount}원");
    println!("결제 금액: {final_price}원");
}
```

```text
Rust 입문서 x1 = 28000원
Go 입문서 x1 = 24000원
키보드 x1 = 89000원
----------------
합계: 141000원
할인율: 15% (회원: true)
할인 금액: 21150원
결제 금액: 119850원
```

할인 계산은 소수점 오차 없이 정수(원)로만 합니다. `subtotal * percent / 100`처럼 정수끼리 계산하면 원 아래를 버린 깔끔한 금액이 나옵니다. 회원 여부를 `false`로 바꾸거나 상품 가격을 바꿔 가며 결과가 어떻게 달라지는지 직접 확인해 보세요.

## 12. 다음 단계 안내

여기까지 왔다면 Rust 문법의 뼈대는 다 만져 본 것입니다. Rust의 진짜 특징은 다음 편에서 이어지는 **소유권(Ownership) · 빌림(Borrowing) · 라이프타임(Lifetime)** 입니다. 이 글의 미니 예제에서 `Item`을 `&cart`로 빌려 돌고 `&self`로 읽었던 것도, 컴파일러가 메모리를 안전하게 관리해 주는 규칙 위에서 돌아갔습니다.

다음 글도 같은 예제와 실행 결과 위주로 이어집니다.

→ [Rust 입문 #1 소유권(Ownership) · 빌림(Borrowing) · 라이프타임 한 번에 감 잡기](/rust-ownership-borrowing-01/)

### 오늘의 체크리스트

1. 변수는 `let`(불변), 바꾸려면 `let mut`, 상수는 `const`(타입 필수).
2. 함수 매개변수와 반환 타입은 꼭 적고, 마지막 줄에는 세미콜론 없이 반환값을 둔다.
3. 개수가 정해진 반복은 `for i in 1..=5`처럼 범위로 쓰면 실수가 줄어든다.
4. `Vec`는 `push`로 늘리고, 값이 없을 수 있는 자리는 `get()`으로 안전하게 꺼낸다.
5. `Option` / `Result`는 `match`로 두 경우를 모두 처리한다.

### 공식 문서 링크

- [The Rust Programming Language (The Book)](https://doc.rust-lang.org/book/) — Rust 공식 입문서
- [1.1 Installation](https://doc.rust-lang.org/book/ch01-01-installation.html) — rustup 설치
- [1.2 Hello, World!](https://doc.rust-lang.org/book/ch01-02-hello-world.html) / [1.3 Hello, Cargo!](https://doc.rust-lang.org/book/ch01-03-hello-cargo.html) — 첫 프로그램과 `cargo`
- [3.1 Variables and Mutability](https://doc.rust-lang.org/book/ch03-01-variables-and-mutability.html) — `let`, `mut`, `const`
- [3.2 Data Types](https://doc.rust-lang.org/book/ch03-02-data-types.html) — 기본 타입
- [3.3 Functions](https://doc.rust-lang.org/book/ch03-03-how-functions-work.html) — 함수와 반환값
- [3.5 Control Flow](https://doc.rust-lang.org/book/ch03-05-control-flow.html) — `if`, `loop`, `while`, `for`
- [Rust by Example](https://doc.rust-lang.org/stable/rust-by-example/) — 예제로 익히는 Rust
- [Vec](https://doc.rust-lang.org/std/vec/struct.Vec.html) / [Option](https://doc.rust-lang.org/std/option/enum.Option.html) / [Result](https://doc.rust-lang.org/std/result/enum.Result.html) — 표준 라이브러리 문서
- [rustup.rs](https://rustup.rs/) — Rust 툴체인 설치 안내
