---
layout: post
title: "[Rust 실전 #4] tokio async/await·JoinSet·Semaphore로 동시 요청 제한과 우아한 종료까지"
description: "[Rust 실전 #4] tokio의 async/await로 비동기를 시작해 JoinSet으로 태스크를 모으고, Semaphore로 동시 요청을 제한하며, timeout·CancellationToken·SIGTERM으로 우아한 종료까지 구현합니다."
date: 2026-12-28 08:15:00 +0900
categories: ["Rust"]
tags: ["Rust", "tokio", "async", "Semaphore", "비동기", "동시성"]
image:
  path: /images/rust-ep04.png
  alt: "Rust tokio 비동기 흐름과 Semaphore 동시 요청 제한을 표현한 오렌지빛 추상 3D 이미지"
permalink: /rust-async-tokio-semaphore-04/
---

> **Rust 실전 시리즈 #4** — 직전 편 [[Rust 실전 #3] thiserror·anyhow 에러 설계와 단위·통합 테스트 완전 정복](https://blog.hoduri.com/rust-error-testing-03/)에서 에러 처리와 테스트를 다졌고, 문법 기초는 [[Rust 기초 #0] 완전 초보를 위한 기본 문법·예제 가이드](https://blog.hoduri.com/rust-basics-syntax-00/), 소유권·빌림은 [[Rust 입문 #1] 소유권(Ownership)·빌림(Borrowing)·라이프타임 한 번에 감 잡기](https://blog.hoduri.com/rust-ownership-borrowing-01/), 파일 I/O·JSON·HTTP는 [[Rust 실전 #2] 파일 I/O·JSON·HTTP 요청으로 미니 CLI 도구 만들기](https://blog.hoduri.com/rust-io-http-cli-02/)에서 먼저 다졌습니다.

지금까지는 한 번에 하나씩 순서대로 실행되는 동기 코드였습니다. 이번 편에서는 **여러 일을 동시에 진행**하는 비동기 Rust를 다룹니다. `tokio` 런타임 위에서 `async`/`await`로 시작해, `JoinSet`으로 여러 태스크를 모으고, `Semaphore`로 외부 API를 두드리는 동시 요청 수를 제한한 뒤, `timeout`·`CancellationToken`·시그널 처리로 **우아하게 종료하는(Graceful Shutdown)** 패턴까지 만들어 봅니다.

이 글의 모든 코드는 `rustc 1.100.1` · `cargo 1.100.1`(edition 2024)에서 실제로 컴파일·실행한 결과를 그대로 실었습니다. 사용한 크레이트는 `tokio 1.55.1`(`full`, `test-util` 기능), `tokio-util 0.7.20`(`rt` 기능), `libc 0.2.192`입니다.

## 3줄 핵심 요약

- Rust의 `async fn`은 호출만으로는 실행되지 않는 **Future**를 돌려주며, `tokio` 런타임 위에서 `.await`해야 진행됩니다. `tokio::join!`은 한 태스크 안에서, `tokio::spawn`·`JoinSet`은 별도 태스크로 동시에 실행합니다.
- `tokio::sync::Semaphore`의 permit을 얻을 때까지 기다리게 하면 **동시에 실행 중인 요청 수를 정확히 N개**로 제한할 수 있습니다. permit은 drop되는 순간 자동으로 반납됩니다.
- `tokio::time::timeout`과 `CancellationToken`으로 느린 요청을 끊고 여러 태스크에 종료 신호를 전파하며, `JoinSet` 정리 대기 + drain 타임아웃 + `abort_all()` 조합으로 **Graceful Shutdown**을 완성합니다.

## 1. `async fn`과 `.await` — 지연 실행되는 Future, 그리고 `tokio::join!`

Rust에는 언어 차원의 async 문법(`async fn`, `.await`)은 있지만 내장 런타임은 없습니다. 그래서 `tokio` 같은 **비동기 런타임**을 추가해야 `async` 함수가 실제로 실행됩니다. 먼저 프로젝트를 만들고 의존성을 추가합니다.

```bash
cargo new async-demo
cd async-demo
cargo add tokio --features full,test-util
cargo add --dev tokio-util --features rt
cargo add --dev libc
```

`Cargo.toml`은 다음과 같습니다.

```toml
[package]
name = "async-demo"
version = "0.1.0"
edition = "2024"

[dependencies]
tokio = { version = "1.55.1", features = ["full", "test-util"] }

[dev-dependencies]
tokio-util = { version = "0.7.20", features = ["rt"] }
libc = "0.2.192"
```

예제들은 `examples/` 폴더에 두고 `cargo run --example 이름`으로 실행합니다. `tokio-util`과 `libc`는 `examples/`와 라이브러리 테스트에서만 쓰므로 `dev-dependencies`에 넣었습니다.

```text
async-demo/
├── Cargo.toml
├── examples/
│   ├── seq_vs_join.rs        async/await와 join! 비교
│   ├── spawn_joinset.rs      tokio::spawn과 JoinSet
│   ├── semaphore_limit.rs    Semaphore로 동시 요청 제한
│   ├── timeout_cancel.rs     timeout·select!·CancellationToken·abort()
│   └── graceful_shutdown.rs  SIGTERM → drain → 강제 abort
└── src/
    └── lib.rs                timeout 재시도 헬퍼 + #[tokio::test]
```

먼저 `async fn`의 기본을 실행해 봅니다. `examples/seq_vs_join.rs`입니다.

```rust
use std::time::{Duration, Instant};
use tokio::time::sleep;

async fn fetch(name: &str, ms: u64) -> String {
    sleep(Duration::from_millis(ms)).await;
    format!("{name} ({ms}ms)")
}

#[tokio::main]
async fn main() {
    // 1) 순차 실행: 앞 요청이 끝나야 다음 요청을 시작한다.
    let start = Instant::now();
    let a = fetch("users", 200).await;
    let b = fetch("posts", 200).await;
    let c = fetch("comments", 200).await;
    println!("순차 실행      : {:?} → {}ms", [&a, &b, &c], start.elapsed().as_millis());

    // 2) join! — 세 Future를 같은 태스크 안에서 동시에 진행시킨다.
    let start = Instant::now();
    let (a, b, c) = tokio::join!(
        fetch("users", 200),
        fetch("posts", 200),
        fetch("comments", 200),
    );
    println!("join! 동시 실행: {:?} → {}ms", [&a, &b, &c], start.elapsed().as_millis());

    // 3) Future는 만들기만 해서는 실행되지 않는다(lazy).
    let lazy = fetch("lazy", 100);
    println!("Future를 변수에 담기만 함 — 아직 실행 전");
    println!("await 후         : {}", lazy.await);
}
```

```bash
cargo run -q --example seq_vs_join
```

실행 결과입니다. (밀리초 숫자는 실행 환경에 따라 ±수 ms 차이가 납니다.)

```text
순차 실행      : ["users (200ms)", "posts (200ms)", "comments (200ms)"] → 603ms
join! 동시 실행: ["users (200ms)", "posts (200ms)", "comments (200ms)"] → 201ms
Future를 변수에 담기만 함 — 아직 실행 전
await 후         : lazy (100ms)
```

- `fetch(...).await`를 세 번 이어 붙인 **순차 실행**은 200ms × 3 ≈ 600ms가 걸렸습니다.
- `tokio::join!(a, b, c)`는 세 Future를 **같은 태스크 안에서 동시에** 진행시켜 약 200ms에 끝납니다. `?`용 버전은 `tokio::try_join!`입니다.
- `fetch("lazy", 100)`은 호출 시점에 아무것도 실행하지 않습니다. Future는 **`poll`이 와야 진행되는 지연(lazy) 값**이고, `.await`가 그 트리거입니다. 그래서 `.await`를 빼먹으면 컴파일러가 `unused_must_use` 경고로 알려 줍니다.
- `#[tokio::main]`은 `main`을 `async fn`으로 바꿔 주는 매크로입니다. 내부적으로는 멀티 스레드 `Runtime`을 만들고 `block_on(async { ... })`을 호출합니다. `#[tokio::main(flavor = "current_thread")]`로 한 스레드 런타임을, `#[tokio::test]`로 async 테스트를 쓸 수 있습니다.

동시 실행 도구 세 가지의 차이는 다음과 같습니다.

<div class="table-wrap" markdown="1">

| 도구 | 실행 위치 | 조건 | 결과 수집 | 주로 쓰는 곳 |
| --- | --- | --- | --- | --- |
| `tokio::join!` | 같은 태스크 안 | Future이면 됨 | 튜플로 전부 | 고정된 2~3개 Future를 함께 기다릴 때 |
| `tokio::spawn` | 별도 태스크 | `Send + 'static` | `JoinHandle` 하나씩 | 독립 작업을 하나씩 띄울 때 |
| `JoinSet` | 별도 태스크 여러 개 | `Send + 'static` | **끝나는 대로** `join_next()` | 개수가 동적인 여러 작업 |

</div>

## 2. `tokio::spawn`과 `JoinSet` — 태스크를 띄우고 끝나는 대로 받기

`tokio::spawn`은 Future를 새 태스크로 띄우고 `JoinHandle<T>`를 돌려줍니다. `handle.await`는 `Result<T, JoinError>`를 돌려주므로, 태스크가 반환한 값과 태스크 자체의 실패(panic·cancel)를 구분할 수 있습니다. `examples/spawn_joinset.rs`입니다.

```rust
use std::time::Duration;
use tokio::task::JoinSet;
use tokio::time::sleep;

async fn job(id: u32) -> Result<String, String> {
    let ms = match id {
        1 => 150,
        2 => 50,
        3 => 100,
        _ => 30,
    };
    sleep(Duration::from_millis(ms)).await;
    if id == 4 {
        return Err(format!("job-{id} 실패: 404"));
    }
    Ok(format!("job-{id} 완료 ({ms}ms)"))
}

#[tokio::main]
async fn main() {
    // 1) tokio::spawn — 태스크 하나를 띄우고 JoinHandle로 결과를 받는다.
    let handle = tokio::spawn(job(1));
    println!("spawn 직후: 메인은 기다리지 않고 계속 실행");
    let result = handle.await.expect("태스크 오류");
    println!("handle.await = {result:?}");

    // 2) 태스크 안에서 panic이 나도 런타임은 죽지 않고 JoinError로 돌아온다.
    let panicking = tokio::spawn(async {
        panic!("의도적 panic");
    });
    match panicking.await {
        Ok(v) => println!("예상 밖 성공: {v}"),
        Err(e) => println!("JoinError: is_panic={} / {e}", e.is_panic()),
    }

    // 3) JoinSet — 여러 태스크를 한곳에 모으고 끝나는 순서대로 받는다.
    let mut set = JoinSet::new();
    for id in 1..=4 {
        set.spawn(job(id));
    }
    while let Some(res) = set.join_next().await {
        match res {
            Ok(Ok(msg)) => println!("완료: {msg}"),
            Ok(Err(e)) => println!("실패: {e}"),
            Err(join_err) => println!("태스크 오류: {join_err}"),
        }
    }
    println!("남은 태스크: {}개", set.len());
}
```

```bash
cargo run -q --example spawn_joinset
```

실행 결과입니다. (panic 메시지의 스레드 번호와 `task 6`의 번호는 실행 환경에 따라 달라질 수 있습니다.)

```text
spawn 직후: 메인은 기다리지 않고 계속 실행
handle.await = Ok("job-1 완료 (150ms)")

thread 'tokio-rt-worker' (471) panicked at examples/spawn_joinset.rs:29:9:
의도적 panic
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
JoinError: is_panic=true / task 6 panicked with message "의도적 panic"
실패: job-4 실패: 404
완료: job-2 완료 (50ms)
완료: job-3 완료 (100ms)
완료: job-1 완료 (150ms)
남은 태스크: 0개
```

- 1번에서 `tokio::spawn(job(1))` 뒤에 메인은 **기다리지 않고** 다음 줄을 출력합니다. `handle.await`에서 결과가 `Ok("job-1 완료 (150ms)")`로 돌아옵니다.
- 2번처럼 태스크 안에 panic이 나도 프로세스 전체가 죽지 않습니다. 런타임이 panic을 잡아 `JoinError`로 돌려주고 `e.is_panic()`이 `true`가 됩니다. 반대로 `JoinHandle`을 그냥 버리면(drop) 태스크는 분리되어 백그라운드에서 계속 실행될 뿐, 결과나 실패를 받을 수 없습니다.
- 3번 `JoinSet`은 `set.spawn(...)`으로 4개 태스크를 모아 두고 `join_next().await`로 **끝나는 순서대로** 받습니다. 30ms에 끝난 `job-4` 실패가 먼저, 50ms `job-2`, 100ms `job-3`, 150ms `job-1` 순으로 나옵니다. 결과는 `Result<Result<T, E>, JoinError>` 이중 구조라서 `Ok(Ok(msg))`(성공), `Ok(Err(e))`(작업 실패), `Err(join_err)`(태스크 오류)로 나눠 매칭합니다.
- `JoinSet`을 drop하면 아직 끝나지 않은 태스크는 **모두 abort**됩니다. 직접 중단하려면 `set.abort_all()`을 부릅니다.

`tokio::spawn`에 넘기는 Future는 `Send + 'static`이어야 합니다. `&str` 같은 빌린 참조를 그대로 쓰려면 `String`으로 소유하거나 `move`로 값을 넘깁니다. `JoinSet`의 주요 메서드는 다음과 같습니다.

<div class="table-wrap" markdown="1">

| 메서드 | 하는 일 |
| --- | --- |
| `spawn(fut)` | 태스크를 추가하고 `AbortHandle`을 돌려준다 |
| `join_next().await` | 끝난 태스크를 하나 꺼낸다(`Option<Result<T, JoinError>>`). 비면 `None` |
| `join_all().await` | 남은 태스크를 모두 기다려 `Vec<T>`로(끝난 순서). 태스크가 panic·cancel되면 panic하고 남은 태스크를 취소한다 |
| `abort_all()` | 모든 태스크에 취소 신호를 보낸다 |
| `shutdown().await` | `abort_all()` 후 남은 태스크를 수거해 `JoinSet`을 비운다 |
| `detach_all()` | 태스크를 `JoinSet` 관리에서 떼어 낸다 |
| `len()` / `is_empty()` | 남은 태스크 수 |

</div>

## 3. `Semaphore`로 동시 요청 제한 — "동시에 3개까지만"

동시에 100개 요청을 쏘면 외부 API의 레이트 리밋(429 Too Many Requests)에 걸리거나 DB 커넥션·메모리가 바닥납니다. 이때 "동시에 실행 중인 작업 수"를 N개로 제한하는 도구가 **`tokio::sync::Semaphore`** 입니다. 내부에 permit(허가증)이 N개 있고, 작업은 permit을 얻어야 진행됩니다. permit을 명시적으로 반납하는 코드는 없고 **drop되는 순간 자동으로 반납**되는 것이 핵심입니다.

`examples/semaphore_limit.rs`입니다. 요청 9개를 150ms짜리 가짜 API로 보내며, 제한 없이 한 번, `Semaphore(3)`으로 한 번 실행해 최대 동시 요청 수를 비교합니다. 로그 순서를 고정하려고 이 예제만 `#[tokio::main(flavor = "current_thread")]`(한 스레드 런타임)를 썼습니다. 실무 기본값인 멀티 스레드 런타임에서도 동작은 같고 로그 순서만 달라집니다.

```rust
use std::sync::Arc;
use std::sync::atomic::{AtomicUsize, Ordering};
use std::time::{Duration, Instant};
use tokio::sync::Semaphore;
use tokio::task::JoinSet;
use tokio::time::sleep;

const REQUESTS: u32 = 9;
const LATENCY_MS: u64 = 150;

async fn call_api(
    id: u32,
    in_flight: Arc<AtomicUsize>,
    max_seen: Arc<AtomicUsize>,
    log: bool,
) -> u32 {
    let now = in_flight.fetch_add(1, Ordering::SeqCst) + 1;
    max_seen.fetch_max(now, Ordering::SeqCst);
    if log {
        println!("  요청 {id:02} 시작 (현재 동시 {now})");
    }
    sleep(Duration::from_millis(LATENCY_MS)).await;
    let left = in_flight.fetch_sub(1, Ordering::SeqCst) - 1;
    if log {
        println!("  요청 {id:02} 종료 (현재 동시 {left})");
    }
    id * 10
}

/// limit이 None이면 무제한, Some(n)이면 동시에 n개만 실행한다.
async fn run(limit: Option<usize>, log: bool) -> (u32, usize, u128) {
    let sem = limit.map(|n| Arc::new(Semaphore::new(n)));
    let in_flight = Arc::new(AtomicUsize::new(0));
    let max_seen = Arc::new(AtomicUsize::new(0));
    let start = Instant::now();

    let mut set = JoinSet::new();
    for id in 1..=REQUESTS {
        let sem = sem.clone();
        let in_flight = Arc::clone(&in_flight);
        let max_seen = Arc::clone(&max_seen);
        set.spawn(async move {
            // permit을 얻을 때까지 여기서 기다린다.
            // _permit이 이 블록을 벗어나 drop되면 permit이 세마포어에 반납된다.
            let _permit = match sem {
                Some(s) => Some(s.acquire_owned().await.expect("세마포어가 닫혔습니다")),
                None => None,
            };
            call_api(id, in_flight, max_seen, log).await
        });
    }

    let mut total = 0;
    while let Some(res) = set.join_next().await {
        total += res.expect("태스크 오류");
    }
    if log {
        if let Some(s) = &sem {
            println!("  모든 요청 종료 후 남은 permit: {}", s.available_permits());
        }
    }
    (total, max_seen.load(Ordering::SeqCst), start.elapsed().as_millis())
}

#[tokio::main(flavor = "current_thread")]
async fn main() {
    let (total, max, ms) = run(None, false).await;
    println!("[제한 없음]    요청 {REQUESTS}개 → 최대 동시 {max}, 총합 {total}, 소요 {ms}ms\n");

    println!("[Semaphore(3)] 상세 로그");
    let (total, max, ms) = run(Some(3), true).await;
    println!("[Semaphore(3)] 요청 {REQUESTS}개 → 최대 동시 {max}, 총합 {total}, 소요 {ms}ms");
}
```

```bash
cargo run -q --example semaphore_limit
```

실행 결과입니다.

```text
[제한 없음]    요청 9개 → 최대 동시 9, 총합 450, 소요 151ms

[Semaphore(3)] 상세 로그
  요청 01 시작 (현재 동시 1)
  요청 02 시작 (현재 동시 2)
  요청 03 시작 (현재 동시 3)
  요청 01 종료 (현재 동시 2)
  요청 02 종료 (현재 동시 1)
  요청 03 종료 (현재 동시 0)
  요청 04 시작 (현재 동시 1)
  요청 05 시작 (현재 동시 2)
  요청 06 시작 (현재 동시 3)
  요청 04 종료 (현재 동시 2)
  요청 05 종료 (현재 동시 1)
  요청 06 종료 (현재 동시 0)
  요청 07 시작 (현재 동시 1)
  요청 08 시작 (현재 동시 2)
  요청 09 시작 (현재 동시 3)
  요청 07 종료 (현재 동시 2)
  요청 08 종료 (현재 동시 1)
  요청 09 종료 (현재 동시 0)
  모든 요청 종료 후 남은 permit: 3
[Semaphore(3)] 요청 9개 → 최대 동시 3, 총합 450, 소요 454ms
```

- 제한 없이 보내면 9개가 모두 동시에 시작해 `최대 동시 9`, 약 151ms에 끝납니다.
- `Semaphore::new(3)`을 쓰면 01~03이 시작 → 셋이 끝나야 04~06 → 다시 07~09 순으로, **정확히 3개씩 3파도**로 나뉘어 약 454ms가 걸립니다. `최대 동시 3`은 `AtomicUsize`로 실제 측정한 값입니다.
- permit을 얻는 코드는 `s.acquire_owned().await`입니다. `acquire_owned()`는 `Arc<Semaphore>`를 넘겨받아 `'static`인 `OwnedSemaphorePermit`을 돌려주므로 `tokio::spawn` 안에서 쓰기 편합니다. `&Semaphore`를 빌려 쓰는 `acquire().await`도 있습니다.
- `_permit` 변수가 있는 동안만 permit를 쥐고 있고, 스코프가 끝나 drop되면 남은 permit가 3으로 돌아옵니다. 마지막 줄의 `남은 permit: 3`이 그 증거입니다. permit를 먼저 drop하고 오래 걸리는 작업을 계속하면 제한이 풀리니 **작업을 모두 마친 뒤 drop**되도록 스코프를 잡아야 합니다.
- `Semaphore`의 대기열은 **공정(FIFO)** 이라 먼저 기다린 작업이 먼저 permit을 받습니다. `try_acquire()`는 기다리지 않고 즉시 성공/실패를 돌려주고, `close()`는 이후 `acquire`를 `AcquireError`로 실패하게 만들며, `add_permits(n)`로 허가 수를 늘릴 수도 있습니다.

<div class="table-wrap" markdown="1">

| 메서드 | 반환 | 특징 |
| --- | --- | --- |
| `new(n)` | `Semaphore` | 초기 permit `n`개 |
| `acquire().await` | `Result<SemaphorePermit<'_>, AcquireError>` | `&self` 차용, drop 시 반납 |
| `acquire_owned().await` | `Result<OwnedSemaphorePermit, AcquireError>` | `Arc<Self>` 소비, `'static`이라 spawn에 적합 |
| `try_acquire()` | `Result<SemaphorePermit, TryAcquireError>` | 기다리지 않고 즉시 확인 |
| `available_permits()` | `usize` | 지금 남은 permit 수 |
| `close()` | `()` | 대기 중·이후 acquire를 모두 실패시킴 |

</div>

`Semaphore`가 제한하는 것은 "동시에 몇 개"입니다. "초당 몇 개"(속도 제한)가 목표라면 `tokio::time::interval`이나 `governor` 같은 레이트 리미터 크레이트를 씁니다. 이 시리즈의 Go 편(#4)에서는 `x/time/rate` 토큰 버킷으로 초당 요청 수를 제한하는 방법을 다룹니다.

## 4. `timeout`·`select!`·`CancellationToken`·`abort()` — 취소를 설계하기

비동기 코드에서 빠질 수 없는 것이 **시간 제한과 취소**입니다. 느린 API 하나가 전체를 붙잡지 않도록 `tokio::time::timeout`을 걸고, 종료 신호가 오면 여러 태스크에 한꺼번에 알려야 합니다. `examples/timeout_cancel.rs`입니다.

```rust
use std::time::Duration;
use tokio::time::{sleep, timeout};
use tokio_util::sync::CancellationToken;

async fn fake_api(name: &'static str, ms: u64) -> &'static str {
    sleep(Duration::from_millis(ms)).await;
    name
}

#[tokio::main]
async fn main() {
    // 1) timeout — 제한 시간 안에 끝나면 Ok, 넘기면 Err(Elapsed)
    match timeout(Duration::from_millis(100), fake_api("빠른 API", 40)).await {
        Ok(name) => println!("[성공] {name}"),
        Err(elapsed) => println!("[타임아웃] {elapsed}"),
    }
    match timeout(Duration::from_millis(100), fake_api("느린 API", 500)).await {
        Ok(name) => println!("[성공] {name}"),
        Err(elapsed) => println!("[타임아웃] {elapsed}"),
    }

    // 2) CancellationToken — 하나의 취소 신호를 복제해 여러 태스크에 전파한다.
    let token = CancellationToken::new();
    let worker = {
        let token = token.clone();
        tokio::spawn(async move {
            let mut processed = 0;
            loop {
                tokio::select! {
                    _ = token.cancelled() => {
                        println!("[워커] 취소 신호 수신 → 정리 후 종료 (처리 {processed}건)");
                        break;
                    }
                    _ = sleep(Duration::from_millis(80)) => {
                        processed += 1;
                        println!("[워커] 작업 {processed} 처리");
                    }
                }
            }
            processed
        })
    };

    sleep(Duration::from_millis(200)).await;
    token.cancel();
    let processed = worker.await.expect("워커 오류");
    println!("[메인] 워커 종료 확인: {processed}건 처리");

    // 3) abort() — 기다리지 않고 태스크를 즉시 취소한다.
    let long_task = tokio::spawn(async {
        sleep(Duration::from_secs(60)).await;
        "끝까지 실행되면 안 되는 작업"
    });
    sleep(Duration::from_millis(50)).await;
    long_task.abort();
    match long_task.await {
        Ok(v) => println!("[abort] 예상 밖 완료: {v}"),
        Err(e) => println!("[abort] JoinError: is_cancelled={}", e.is_cancelled()),
    }
}
```

```bash
cargo run -q --example timeout_cancel
```

실행 결과입니다.

```text
[성공] 빠른 API
[타임아웃] deadline has elapsed
[워커] 작업 1 처리
[워커] 작업 2 처리
[워커] 취소 신호 수신 → 정리 후 종료 (처리 2건)
[메인] 워커 종료 확인: 2건 처리
[abort] JoinError: is_cancelled=true
```

- **`timeout(Duration, fut)`** 은 제한 시간 안에 끝나면 `Ok(값)`, 넘기면 `Err(Elapsed)`를 돌려줍니다. 안쪽 Future가 `Result`를 반환하면 `Result<Result<T, E>, Elapsed>`가 됩니다. 마감 시각이 정해져 있으면 `timeout_at(Instant, fut)`을 씁니다.
- **취소는 Future를 drop하는 방식**입니다. `timeout`이 만료되면 안쪽 Future가 그 자리에서 drop되어 더 이상 `.await` 지점이 진행되지 않습니다. 그래서 `.await` 없이 도는 무거운 CPU 연산이나 `std::thread::sleep` 같은 블로킹 코드는 timeout으로 끊을 수 없습니다. 이런 작업은 `tokio::task::spawn_blocking`으로 떼어 내야 합니다.
- **`tokio::select!`** 는 여러 `async` 표현 중 **먼저 준비된 하나**의 분기를 실행합니다. 워커 루프에서 `token.cancelled()`(취소)와 `sleep(...)`(다음 작업)을 경쟁시키면, 취소가 오는 즉시 종료 분기로 빠져나옵니다. 기본적으로 여러 분기가 동시에 준비되면 무작위로 고르고(공정성), `biased;`를 맨 앞에 쓰면 위쪽 분기부터 우선 확인합니다. `select!`에 넣는 Future는 **취소 안전(cancel-safe)** 해야 합니다. 중간에 drop돼도 데이터를 잃지 않는 `cancelled()`·`sleep()`·`recv()`는 안전하고, `read_exact()`처럼 일부만 읽은 상태를 잃으면 안 되는 작업은 주의합니다.
- **`CancellationToken`**(`tokio-util`)은 하나의 취소 신호를 여러 태스크에 복제해 전파합니다. `clone()`한 토큰은 같은 상태를 공유하므로 아무 데서나 `cancel()`을 부르면 `cancelled().await`로 기다리던 모든 태스크가 깨어납니다. 부모-자식 관계가 필요하면 `child_token()`을 씁니다. `cancelled()`는 취소된 뒤에도 계속 즉시 완료되므로 여러 곳에서 재확인해도 안전합니다.
- **`JoinHandle::abort()`** 는 신호를 기다리지 않고 태스크를 바로 중단합니다. `handle.await`는 `Err(JoinError)`가 되고 `is_cancelled()`가 `true`입니다. 우아한 취소(`CancellationToken`)를 쓰면 정리 코드를 실행할 수 있지만, `abort()`는 다음 `.await` 지점에서 즉시 멈추므로 마무리 작업 없이 강제로 끊을 때만 씁니다.

<div class="table-wrap" markdown="1">

| 도구 | 무엇을 끊나 | 정리 기회 | 용도 |
| --- | --- | --- | --- |
| `timeout(d, fut)` | 안쪽 Future 하나 | 없음(drop) | 요청 하나의 제한 시간 |
| `select!` | 진 쪽 Future | 없음(drop) | 취소 신호와 작업 경쟁 |
| `CancellationToken` | 토큰을 쓰는 모든 태스크 | 있음(분기에서 정리) | 서버 종료 신호 전파 |
| `JoinHandle::abort()` | 태스크 하나 | 없음 | drain 타임아웃 후 강제 종료 |
| `JoinSet::abort_all()` | 세트의 모든 태스크 | 없음 | 남은 연결 일괄 강제 종료 |

</div>

## 5. `timeout` 응용 — 재시도 헬퍼와 `#[tokio::test(start_paused = true)]`

타임아웃을 실무에 쓰는 대표적인 형태가 **"제한 시간을 걸고 몇 번 재시도"** 하는 헬퍼입니다. 라이브러리(`src/lib.rs`)에 두고 async 테스트로 검증합니다.

```rust
//! 비동기 유틸리티 — 각 시도에 타임아웃을 걸어 재시도하는 함수.

use std::future::Future;
use std::time::Duration;
use tokio::time::timeout;

/// `make_future(시도번호)`를 최대 `attempts`번 호출하고,
/// 각 시도에 `per_try` 타임아웃을 건다. 모두 실패하면 마지막 오류를 돌려준다.
pub async fn retry_with_timeout<T, E, F, Fut>(
    attempts: u32,
    per_try: Duration,
    mut make_future: F,
) -> Result<T, String>
where
    F: FnMut(u32) -> Fut,
    Fut: Future<Output = Result<T, E>>,
    E: std::fmt::Display,
{
    let mut last_err = String::new();
    for attempt in 1..=attempts {
        match timeout(per_try, make_future(attempt)).await {
            Ok(Ok(value)) => return Ok(value),
            Ok(Err(e)) => last_err = format!("{attempt}번째 시도 실패: {e}"),
            Err(_) => last_err = format!("{attempt}번째 시도 시간 초과"),
        }
    }
    Err(last_err)
}

#[cfg(test)]
mod tests {
    use super::*;
    use tokio::time::{Instant, sleep};

    #[tokio::test(start_paused = true)]
    async fn succeeds_on_third_attempt() {
        let start = Instant::now();
        let result: Result<u32, String> = retry_with_timeout(
            3,
            Duration::from_millis(100),
            |attempt| async move {
                sleep(Duration::from_millis(20)).await;
                if attempt < 3 { Err("503") } else { Ok(200) }
            },
        )
        .await;
        assert_eq!(result, Ok(200));
        assert_eq!(start.elapsed(), Duration::from_millis(60));
    }

    #[tokio::test(start_paused = true)]
    async fn gives_up_after_timeout() {
        let result: Result<u32, String> = retry_with_timeout(
            2,
            Duration::from_millis(100),
            |_| async {
                sleep(Duration::from_millis(500)).await;
                Ok::<u32, &str>(1)
            },
        )
        .await;
        assert_eq!(result, Err("2번째 시도 시간 초과".to_string()));
    }

    #[tokio::test(start_paused = true)]
    async fn returns_first_success() {
        let result: Result<&str, String> = retry_with_timeout(
            5,
            Duration::from_millis(100),
            |attempt| async move {
                if attempt == 1 { Err("연결 거부") } else { Ok("OK") }
            },
        )
        .await;
        assert_eq!(result, Ok("OK"));
    }
}
```

```bash
cargo test
```

실행 결과입니다. (빌드 로그를 빼고 테스트 실행 부분만 옮겼습니다.)

```text
running 3 tests
test tests::returns_first_success ... ok
test tests::gives_up_after_timeout ... ok
test tests::succeeds_on_third_attempt ... ok

test result: ok. 3 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.01s
```

- **`#[tokio::test]`** 는 async 함수를 테스트로 실행합니다. `#[tokio::main]`처럼 테스트마다 런타임을 만들어 줍니다.
- **`#[tokio::test(start_paused = true)]`** 는 시간을 멈춘 가짜 시계로 시작합니다(`test-util` 기능 필요). 테스트가 `sleep`만 기다리고 다른 할 일이 없으면 tokio가 **시간을 자동으로 앞으로 점프**시켜 줍니다. 첫 번째 테스트는 `20ms × 3회 = 60ms`를 기다렸다고 `assert_eq!(start.elapsed(), 60ms)`까지 확인하지만, 실제 테스트는 0.01초 만에 끝났습니다.
- 재시도 함수는 `F: FnMut(u32) -> Fut`로 **시도 번호를 받아 Future를 만드는 클로저**를 받습니다. 실패하면 다음 시도 번호로 다시 호출하고, 모든 시도가 실패하면 마지막 오류 메시지를 돌려줍니다. `timeout` 만료(`Err(_)`)와 작업 실패(`Ok(Err(e))`)를 한 `match`에서 구분하는 점이 포인트입니다.

## 6. Graceful Shutdown — SIGTERM을 받으면 새 연결을 멈추고, 들어온 연결은 마무리

이제 지금까지의 부품을 합쳐 서버 종료 패턴을 만듭니다. 우아한 종료의 흐름은 다음과 같습니다.

1. **시그널을 기다린다** — `tokio::signal::ctrl_c()`(SIGINT)나 `SignalKind::terminate()`(SIGTERM)을 `select!`로 기다리다가 `CancellationToken`을 취소합니다.
2. **새 작업을 막는다** — 서버라면 연결 수락 루프를 멈추고, 워커 풀이라면 새 작업을 꺼내지 않습니다.
3. **진행 중인 작업을 기다린다(drain)** — 이미 들어온 연결·요청은 각자 마무리(flush, 트랜잭션 커밋)를 끝내고 빠져나갑니다. 여기에는 **마감 시간(`timeout`)** 을 걸어 무한정 기다리지 않습니다.
4. **마감까지 남으면 강제로 끊는다** — `JoinSet::abort_all()`로 남은 태스크를 취소하고 `join_next()`로 수거합니다.

`examples/graceful_shutdown.rs`입니다. 시나리오 1은 실제 SIGTERM으로 우아하게 끝나는 경우, 시나리오 2는 종료 신호를 무시하는 연결이 있어 마감 시간 초과로 강제 abort하는 경우입니다.

```rust
use std::time::Duration;
use tokio::signal::unix::{SignalKind, signal};
use tokio::sync::oneshot;
use tokio::task::{JoinHandle, JoinSet};
use tokio::time::{sleep, timeout};
use tokio_util::sync::CancellationToken;

/// 연결 하나를 처리한다. 종료 신호를 받으면 새 작업은 멈추되,
/// 마무리(flush·트랜잭션 커밋) 시간은 보장받는다.
async fn handle_conn(id: u32, token: CancellationToken) {
    let mut processed = 0u32;
    loop {
        tokio::select! {
            _ = token.cancelled() => break,
            _ = sleep(Duration::from_millis(200)) => processed += 1,
        }
    }
    println!("  [conn-{id}] 종료 신호 확인 → 마무리 시작 (처리 {processed}건)");
    sleep(Duration::from_millis(180)).await; // flush, 트랜잭션 커밋 등
    println!("  [conn-{id}] 마무리 완료");
}

/// 실제 OS 시그널(SIGINT/SIGTERM)을 받아 토큰을 취소하는 핸들러.
/// 핸들러 등록이 끝나면 oneshot으로 알려 준다.
async fn os_signal_handler(token: CancellationToken, ready: oneshot::Sender<()>) {
    let mut sigterm = signal(SignalKind::terminate()).expect("SIGTERM 핸들러 등록 실패");
    let _ = ready.send(());
    tokio::select! {
        _ = tokio::signal::ctrl_c() => println!("[signal] SIGINT 수신 → 종료 절차 시작"),
        _ = sigterm.recv() => println!("[signal] SIGTERM 수신 → 종료 절차 시작"),
    }
    token.cancel();
}

/// 종료 신호를 무시하고 계속 붙잡고 있는(행이 걸린) 연결.
async fn stuck_conn(id: u32) {
    println!("  [conn-{id}] 응답 없는 요청 처리 중 (종료 신호 무시)");
    sleep(Duration::from_secs(60)).await;
}

async fn drain(conns: &mut JoinSet<()>, limit: Duration) -> bool {
    let wait_all = async {
        while let Some(res) = conns.join_next().await {
            if let Err(e) = res {
                println!("[server] 연결 종료: {e}");
            }
        }
    };
    if timeout(limit, wait_all).await.is_ok() {
        return true;
    }
    println!("[server] 정리 시간 초과 → 남은 {}개 연결 강제 중단", conns.len());
    conns.abort_all();
    while let Some(res) = conns.join_next().await {
        if let Err(e) = res {
            println!("[server] abort 수거: cancelled={} ({e})", e.is_cancelled());
        }
    }
    false
}

#[tokio::main]
async fn main() {
    println!("== 시나리오 1: SIGTERM을 받으면 새 연결을 멈추고, 들어온 연결은 마무리까지 ==");
    let token = CancellationToken::new();
    let (ready_tx, ready_rx) = oneshot::channel();
    let handler: JoinHandle<()> = tokio::spawn(os_signal_handler(token.clone(), ready_tx));
    ready_rx.await.expect("시그널 핸들러 등록 실패");

    let mut conns = JoinSet::new();
    for id in 1..=3 {
        conns.spawn(handle_conn(id, token.clone()));
        sleep(Duration::from_millis(60)).await;
    }

    // 600ms 뒤에 자기 자신에게 SIGTERM을 보내 운영 환경의 종료 신호를 재현한다.
    tokio::spawn(async {
        sleep(Duration::from_millis(600)).await;
        unsafe { libc::kill(libc::getpid(), libc::SIGTERM) };
    });

    token.cancelled().await; // 실제 서버라면 accept 루프가 여기서 멈춘다
    handler.await.expect("시그널 핸들러 오류");
    println!("[server] 새 연결 수락 중단, 남은 연결 {}개 정리 대기", conns.len());

    if drain(&mut conns, Duration::from_secs(1)).await {
        println!("[server] 모든 연결 정리 완료 — 정상 종료");
    }

    println!("\n== 시나리오 2: 정리 시간 초과 → 강제 abort ==");
    let token = CancellationToken::new();
    let mut conns = JoinSet::new();
    conns.spawn(stuck_conn(1));
    sleep(Duration::from_millis(100)).await;
    println!("[signal] 종료 신호 도착 (시뮬레이션) → 종료 절차 시작");
    token.cancel();

    if drain(&mut conns, Duration::from_millis(300)).await {
        println!("[server] 모든 연결 정리 완료 — 정상 종료");
    } else {
        println!("[server] 모든 연결 정리 완료 — 강제 종료");
    }
}
```

```bash
cargo run -q --example graceful_shutdown
```

실행 결과입니다. (연결별 출력 순서는 실행마다 조금씩 달라질 수 있습니다.)

```text
== 시나리오 1: SIGTERM을 받으면 새 연결을 멈추고, 들어온 연결은 마무리까지 ==
[signal] SIGTERM 수신 → 종료 절차 시작
  [conn-3] 종료 신호 확인 → 마무리 시작 (처리 3건)
  [conn-1] 종료 신호 확인 → 마무리 시작 (처리 3건)
[server] 새 연결 수락 중단, 남은 연결 3개 정리 대기
  [conn-2] 종료 신호 확인 → 마무리 시작 (처리 3건)
  [conn-2] 마무리 완료
  [conn-1] 마무리 완료
  [conn-3] 마무리 완료
[server] 모든 연결 정리 완료 — 정상 종료

== 시나리오 2: 정리 시간 초과 → 강제 abort ==
  [conn-1] 응답 없는 요청 처리 중 (종료 신호 무시)
[signal] 종료 신호 도착 (시뮬레이션) → 종료 절차 시작
[server] 정리 시간 초과 → 남은 1개 연결 강제 중단
[server] abort 수거: cancelled=true (task 10 was cancelled)
[server] 모든 연결 정리 완료 — 강제 종료
```

- **실제 OS 시그널**을 받습니다. `signal(SignalKind::terminate())`로 SIGTERM 스트림을 만들고 `tokio::signal::ctrl_c()`와 `select!`로 기다립니다. 예제에서는 대화형 Ctrl+C를 누를 수 없으므로 600ms 뒤에 `libc::kill(getpid(), SIGTERM)`로 자기 프로세스에 신호를 보냈습니다. 운영 환경에서는 systemd·Kubernetes·Docker가 프로세스에 SIGTERM을 보냅니다.
- 시그널 핸들러 등록이 끝난 뒤에 신호를 보내야 놓치지 않으므로 `oneshot` 채널로 "등록 완료"를 기다렸습니다. `ctrl_c()`나 `signal()`은 호출 시점에 핸들러를 등록하므로 이 순서가 중요합니다.
- 신호를 받으면 `token.cancel()`이 불리고, `handle_conn`의 `select!`가 `token.cancelled()` 분기로 빠져 루프를 멈춥니다. 그 뒤 **마무리 180ms는 취소하지 않고 끝까지 기다린 뒤** 종료합니다. 이 부분이 "우아한" 이유입니다.
- 메인은 `token.cancelled().await`로 신호를 기다렸다가 새 연결 수락을 멈추고, `drain()`에서 남은 연결 3개가 모두 끝나기를 `timeout(1초)`로 기다립니다. 3개 모두 180ms 안에 마무리해 정상 종료합니다.
- 시나리오 2의 `stuck_conn`은 종료 신호를 보지 않는 연결입니다. 300ms 안에 끝나지 않으면 `timeout`이 반환되고, `conns.abort_all()`로 강제 중단한 뒤 `join_next()`로 `cancelled=true`인 `JoinError`를 수거합니다. 이렇게 하면 **"정상 종료 → 시간 초과 → 강제 종료"** 세 단계가 모두 보장됩니다.
- `drain()`의 `wait_all`은 `&mut JoinSet`을 빌려 쓰는 async 블록입니다. `timeout(limit, wait_all)`이 만료되면 `wait_all`이 drop되면서 빌림이 풀려, 이어서 `conns.len()`·`conns.abort_all()`을 호출할 수 있습니다.

## 7. 공식 문서 링크

- [tokio — Tutorial](https://tokio.rs/tokio/tutorial) — `#[tokio::main]`, `spawn`, `select!`, 채널 등 tokio 입문 공식 튜토리얼
- [tokio::task::JoinSet — docs.rs](https://docs.rs/tokio/latest/tokio/task/struct.JoinSet.html) — `spawn`, `join_next`, `abort_all`, drop 시 abort 동작
- [tokio::sync::Semaphore — docs.rs](https://docs.rs/tokio/latest/tokio/sync/struct.Semaphore.html) — `acquire`, `acquire_owned`, `try_acquire`, 공정 대기열
- [tokio::time::timeout — docs.rs](https://docs.rs/tokio/latest/tokio/time/fn.timeout.html) — `timeout`, `timeout_at`, `Elapsed`
- [tokio::select! — docs.rs](https://docs.rs/tokio/latest/tokio/macro.select.html) — 분기 공정성, `biased;`, 취소 안전
- [tokio_util::sync::CancellationToken — docs.rs](https://docs.rs/tokio-util/latest/tokio_util/sync/struct.CancellationToken.html) — `cancel`, `cancelled`, `child_token`
- [tokio::signal — docs.rs](https://docs.rs/tokio/latest/tokio/signal/index.html) — `ctrl_c`, Unix `SignalKind::terminate`
- [tokio::test — docs.rs](https://docs.rs/tokio/latest/tokio/attr.test.html) — `#[tokio::test]`, `start_paused`, `test-util` 기능

다음 편(#5 DB·영속화)에서는 `sqlx`와 SQLite로 Todo CLI를 업그레이드하며, 이번에 만든 async/await 감각을 DB 쿼리에 그대로 이어 갑니다.

## 오늘의 실무 포인트

1. **Future는 만들기만 하면 실행되지 않는다** — `.await`하거나 `spawn`해야 진행된다. `async fn` 안에서 `.await`를 빼먹으면 Future가 만들어졌다 바로 버려진 채 아무 일도 일어나지 않는다.
2. **`join!`·`spawn`·`JoinSet`을 상황에 맞게** — 고정된 2~3개는 `join!`, 개별 결과만 필요하면 `spawn`+`JoinHandle`, 개수가 동적이고 끝나는 대로 처리하려면 `JoinSet`을 쓴다.
3. **동시성 제한은 `Semaphore`로** — permit을 얻은 뒤 작업하고 drop되면 자동 반납된다. permit이 작업보다 먼저 drop되지 않게 스코프를 지키고, 대기 중인 작업이 많다면 permit을 먼저 얻은 뒤 `spawn`하는 패턴으로 대기열을 조절한다.
4. **취소는 협력적(cooperative)이다** — `timeout`·`abort`·`select!`는 Future를 drop하는 방식이라 `.await` 지점에서만 반영된다. 블로킹 코드는 `spawn_blocking`으로 옮기고, `select!` 분기에 넣는 Future는 취소 안전성을 확인한다.
5. **종료는 `CancellationToken`으로 전파한다** — 시그널 핸들러 하나가 토큰을 취소하고, 각 태스크는 `token.cancelled()`를 `select!`로 지켜보다 정리 코드를 실행한다. `JoinSet`의 drain에는 반드시 `timeout`을 걸고, 초과 시 `abort_all()`로 강제 정리한다.
6. **async 코드도 테스트한다** — `#[tokio::test(start_paused = true)]`로 시간을 점프시키면 `sleep` 기반 테스트도 밀리초 안에 결정적으로 끝난다. `test-util` 기능을 `tokio`의 features에 추가하면 된다.

## 자주 묻는 질문 (FAQ)

### Q. `tokio::spawn`한 태스크를 await하지 않고 `JoinHandle`을 버리면 어떻게 되나요?

`JoinHandle`을 drop하면 태스크는 **분리(detach)** 되어 백그라운드에서 계속 실행됩니다. 결과나 panic을 받을 수 없고 종료를 기다릴 수도 없으므로, 결과나 완료 보장이 필요하면 `JoinHandle.await` 또는 `JoinSet`으로 관리하세요. 반대로 **`JoinSet`을 drop하면** 안에 있던 태스크가 전부 abort된다는 차이가 있습니다.

### Q. `Semaphore`를 쓰면 대기 중인 태스크가 많아져도 괜찮나요?

`Semaphore`는 동시에 실행 중인 작업 수만 제한하고, permit을 기다리는 태스크는 그대로 메모리에 남습니다. 작업이 수만 개로 많다면 `let permit = sem.clone().acquire_owned().await.unwrap(); tokio::spawn(async move { /* 작업 */ drop(permit); });`처럼 **permit을 먼저 얻은 뒤** 그 안에서 `spawn`해 대기열 크기를 조절하세요. 참고로 `Semaphore`는 초당 요청 수 같은 속도 제한이 아니라 동시 실행 수 제한입니다.

### Q. `timeout`을 걸었는데 느린 작업이 멈추지 않습니다. 왜인가요?

Rust의 취소는 Future를 drop하는 방식이라 **`.await` 지점에서만** 반영됩니다. `std::thread::sleep`, 무거운 CPU 연산, 블로킹 I/O가 `.await` 없이 실행되면 그동안 런타임 스레드를 붙잡고 있어 `timeout`이 동작하지 못합니다. 이런 작업은 `tokio::task::spawn_blocking`으로 분리하고, 비동기 대기는 반드시 `tokio::time::sleep`이나 async HTTP 클라이언트처럼 `.await` 가능한 API를 쓰세요.
