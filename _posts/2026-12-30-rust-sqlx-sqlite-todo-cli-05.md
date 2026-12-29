---
layout: post
title: "[Rust 실전 #5] sqlx + SQLite로 Todo CLI 업그레이드 — 커넥션 풀·마이그레이션·트랜잭션"
description: "[Rust 실전 #5] sqlx와 SQLite로 JSON Todo CLI를 업그레이드합니다. SqlitePool 옵션, sqlx::migrate! 마이그레이션, INSERT RETURNING과 FromRow, 트랜잭션 롤백, 메모리 DB 테스트를 실행 결과로 정리합니다."
date: 2026-12-30 08:12:00 +0900
categories: ["Rust"]
tags: ["Rust", "sqlx", "SQLite", "트랜잭션", "마이그레이션", "CLI"]
image:
  path: /images/rust-ep05.png
  alt: "SQLite 데이터베이스 원통과 트랜잭션 커밋을 표현한 차콜·오렌지 톤 3D 추상 이미지"
permalink: /rust-sqlx-sqlite-todo-cli-05/
---

> **Rust 실전 시리즈 #5** — 직전 편 [[Rust 실전 #4] tokio async/await·JoinSet·Semaphore로 동시 요청 제한과 우아한 종료까지](https://blog.hoduri.com/rust-async-tokio-semaphore-04/)에서 tokio 비동기와 Graceful Shutdown을 다졌고, JSON 파일 기반 Todo CLI는 [[Rust 실전 #2] 파일 I/O·JSON·HTTP 요청으로 미니 CLI 도구 만들기](https://blog.hoduri.com/rust-io-http-cli-02/), 에러 설계·테스트는 [[Rust 실전 #3] thiserror·anyhow 에러 설계와 단위·통합 테스트 완전 정복](https://blog.hoduri.com/rust-error-testing-03/)에서 먼저 다졌습니다.

#2에서 만든 Todo CLI는 `todos.json` 파일 전체를 읽어 메모리에 올리고, 바꿀 때마다 파일 전체를 다시 쓰는 방식이었습니다. 항목이 수천 개로 늘면 매번 파일 전체를 다시 쓰게 되고, 두 프로세스가 동시에 쓰면 마지막에 쓴 쪽이 앞의 변경을 덮어씁니다. 이번 편에서는 저장소를 **SQLite**로 바꾸면서 **`sqlx`** 로 쿼리·커넥션 풀·마이그레이션·트랜잭션을 다루는 방법을 익힙니다. #4에서 익힌 `async`/`await` 감각을 그대로 DB 쿼리에 이어 갑니다.

이 글의 모든 코드는 `rustc 1.100.1` · `cargo 1.100.1`(edition 2024)에서 실제로 컴파일·실행한 결과를 그대로 실었습니다. 사용한 크레이트는 `sqlx 0.9.1`(`runtime-tokio`, `sqlite` 기능 — SQLite 3.54.1을 번들로 함께 빌드), `tokio 1.55.1`, `serde 1.0.230`, `serde_json 1.0.157`, `thiserror 2.0.27`입니다.

## 3줄 핵심 요약

- **`sqlx`** 는 `async`/`await`로 쓰는 Rust용 SQL 툴킷입니다. `sqlite` 기능을 켜면 SQLite가 번들로 빌드되고, `SqlitePool`이 커넥션 풀과 트랜잭션(`pool.begin()`)을 제공합니다.
- **`sqlx::migrate!("./migrations")`** 는 폴더의 SQL 파일을 컴파일 시점에 품고 들어가 `_sqlx_migrations` 테이블로 이력을 남기며 적용합니다. 이미 적용한 파일은 건너뛰므로 앱 시작 때마다 불러도 안전합니다.
- **`INSERT ... RETURNING`** 과 `#[derive(FromRow)]`로 결과 행을 구조체로 바로 받고, 트랜잭션은 `pool.begin()` → `tx.commit()`, 중간에 `?`로 빠져나가면 `tx`가 drop되며 **자동 롤백**됩니다.

## 1. `sqlx` 준비 — Cargo.toml과 기능(feature)

`sqlx`는 Postgres·MySQL·SQLite를 같은 API로 다루는 비동기 SQL 툴킷입니다. SQLite를 쓸 때는 `sqlite` 기능을 켜는데, 이 기능은 기본적으로 `libsqlite3-sys`의 **bundled** 빌드를 끌어와 시스템에 SQLite를 설치하지 않아도 동작합니다(대신 C 컴파일러가 필요합니다).

```bash
cargo new todo-sqlite && cd todo-sqlite
cargo add sqlx --features runtime-tokio,sqlite
cargo add tokio --features rt-multi-thread,macros
cargo add serde --features derive
cargo add serde_json thiserror
```

`Cargo.toml`은 다음과 같습니다.

```toml
[package]
name = "todo-sqlite"
version = "0.1.0"
edition = "2024"

[dependencies]
serde = { version = "1.0.230", features = ["derive"] }
serde_json = "1.0.157"
sqlx = { version = "0.9.1", features = ["runtime-tokio", "sqlite"] }
thiserror = "2.0.27"
tokio = { version = "1.55.1", features = ["rt-multi-thread", "macros"] }
```

`sqlx`는 `default-features`에 `any`·`derive`·`json`·`macros`·`migrate`가 들어 있어서, `#[derive(FromRow)]`와 `sqlx::migrate!` 매크로를 따로 켜지 않아도 쓸 수 있습니다. `sqlx`와 동기 라이브러리인 `rusqlite`를 간단히 비교하면 다음과 같습니다.

<div class="table-wrap" markdown="1">

| 항목 | `sqlx` 0.9.1 | `rusqlite` |
| --- | --- | --- |
| 실행 모델 | `async`/`await`, tokio 등 런타임과 연동 | 동기(blocking) 전용 |
| 커넥션 풀 | `SqlitePool` 내장 | 직접 관리(`r2d2` 등) |
| SQL 검증 | `query!` 매크로로 컴파일 타임 검사(선택) | 런타임 |
| SQLite 포함 | `sqlite` 기능이 번들 빌드 | `bundled` 기능 |
| 잘 맞는 곳 | async 서버·tokio 앱 | 단순 CLI·동기 스크립트 |

</div>

시리즈 #4에서 `tokio`를 다뤘으니 이번 편은 `sqlx`로 이어 갑니다. 프로젝트는 라이브러리(`src/lib.rs`)에 저장소 함수를, `src/main.rs`에 CLI를, `examples/`에 단계별 예제를 두는 구성입니다.

```text
todo-sqlite/
├── Cargo.toml
├── migrations/
│   └── 20261230000001_init.sql   스키마 v1
├── examples/
│   ├── 01_connect.rs             연결 옵션·PRAGMA·마이그레이션 확인
│   ├── 02_crud.rs                INSERT/UPDATE/DELETE와 에러 매핑
│   └── 03_tx.rs                  트랜잭션 커밋·롤백
└── src/
    ├── lib.rs                    Todo·TodoError·저장소 함수·테스트
    └── main.rs                   Todo CLI (add/list/done/rm/stats)
```

## 2. 연결 — `SqliteConnectOptions`와 `SqlitePoolOptions`

SQLite는 서버 프로세스 없이 파일 하나로 동작하는 DB입니다. `sqlx`에서는 연결 옵션을 `SqliteConnectOptions`로 만들고, 그 옵션으로 `SqlitePool`을 엽니다. `src/lib.rs`의 연결 함수입니다.

```rust
use std::path::Path;
use std::time::Duration;
use sqlx::sqlite::{SqliteConnectOptions, SqliteJournalMode, SqlitePoolOptions, SqliteSynchronous};
use sqlx::SqlitePool;

/// 파일 기반 SQLite 풀을 연다. 없으면 새로 만들고,
/// WAL·NORMAL 동기화·외래키·5초 busy_timeout을 적용한다.
pub async fn connect(path: impl AsRef<Path>) -> Result<SqlitePool, sqlx::Error> {
    let options = SqliteConnectOptions::new()
        .filename(path)
        .create_if_missing(true)
        .journal_mode(SqliteJournalMode::Wal)
        .synchronous(SqliteSynchronous::Normal)
        .foreign_keys(true)
        .busy_timeout(Duration::from_secs(5));

    SqlitePoolOptions::new()
        .max_connections(5)
        .connect_with(options)
        .await
}
```

옵션이 실제로 SQLite에 적용됐는지는 `PRAGMA`로 직접 확인할 수 있습니다. `examples/01_connect.rs`를 실행해 봅니다.

```bash
cargo run -q --example 01_connect
```

```text
sqlite_version = 3.54.1
journal_mode   = wal
foreign_keys   = 1
busy_timeout   = 5000ms
applied migrations = 1
  v20261230000001 init success=true
tables = ["_sqlx_migrations", "todo_events", "todos"]
```

(뒤의 두 줄은 3절의 마이그레이션 결과입니다. 같은 실행에서 이어서 출력된 부분입니다.)

- **`create_if_missing(true)`** — 파일이 없으면 새로 만듭니다. 기본값은 `false`라서 처음 실행할 때 이 옵션이 없으면 오류가 납니다.
- **`journal_mode(SqliteJournalMode::Wal)`** — WAL(Write-Ahead Logging) 모드입니다. SQLite의 기본 저널 모드는 `delete`이고 `sqlx`도 옵션으로 요청했을 때만 `PRAGMA journal_mode`를 실행하므로, 연결 옵션에서 직접 지정해야 합니다. 읽기와 쓰기가 서로를 막지 않아 동시 읽기가 훨씬 수월해집니다.
- **`synchronous(SqliteSynchronous::Normal)`** — WAL 모드의 권장 설정입니다. `Full`보다 fsync 횟수가 적어 빠르고, WAL에서는 트랜잭션 커밋이 손상되지 않을 만큼의 안전성을 제공합니다. 금전 거래처럼 강한 내구성이 필요하면 `Full`을 쓰세요.
- **`foreign_keys(true)`** — SQLite의 외래키 제약은 SQLite 자체 기본값으로는 **연결마다 꺼짐**입니다(`sqlx` 0.9는 기본으로 켜 두지만, 코드에 명시해 두면 의도가 남고 옵션 기본값이 바뀌어도 안전합니다). 켜지 않으면 `REFERENCES todos(id) ON DELETE CASCADE`가 동작하지 않습니다.
- **`busy_timeout(Duration::from_secs(5))`** — 다른 연결이 쓰기 잠금을 쥐고 있으면 바로 `SQLITE_BUSY`로 실패하지 않고 최대 5초까지 기다립니다.
- **`max_connections(5)`** — `SqlitePoolOptions`의 기본값은 10입니다. SQLite는 한 번에 한 쓰기만 허용하므로 풀 크기를 억지로 키우는 건 도움이 되지 않습니다. WAL에서는 읽기는 병렬, 쓰기는 직렬이니 5 정도면 충분합니다.

`sqlx::Error`는 `Database`(DB가 돌려준 오류), `Io`(네트워크·파일 I/O), `Decode`(컬럼 타입 불일치), `Protocol`, `Configuration`, `RowNotFound`, `PoolTimedOut`, `PoolClosed` 같은 변형을 가진 열거형입니다. `connect_with(...).await?`가 실패하면 주로 `Configuration`(잘못된 옵션)이나 `Database`(파일 권한·손상)가 됩니다. `Pool::acquire().await`가 `PoolTimedOut`을 돌려주면 "풀 크기 대비 쿼리가 오래 걸리는 중"이라는 뜻입니다.

## 3. 마이그레이션 — `sqlx::migrate!`와 SQL 파일

테이블 스키마는 코드에 문자열로 박아 두기보다 **SQL 파일로 남기고 버전으로 관리**하는 것이 좋습니다. `migrations/` 폴더에 `버전_설명.sql` 이름으로 두면 `sqlx::migrate!` 매크로가 컴파일 시점에 이 파일들을 바이너리에 품고 들어가 `Migrator`를 만들어 줍니다.

`migrations/20261230000001_init.sql`입니다.

```sql
CREATE TABLE IF NOT EXISTS todos (
    id         INTEGER PRIMARY KEY AUTOINCREMENT,
    title      TEXT    NOT NULL UNIQUE CHECK (length(trim(title)) > 0),
    done       INTEGER NOT NULL DEFAULT 0 CHECK (done IN (0, 1)),
    created_at TEXT    NOT NULL DEFAULT (datetime('now')),
    done_at    TEXT
);

CREATE INDEX IF NOT EXISTS idx_todos_done ON todos (done);

CREATE TABLE IF NOT EXISTS todo_events (
    id      INTEGER PRIMARY KEY AUTOINCREMENT,
    todo_id INTEGER NOT NULL REFERENCES todos (id) ON DELETE CASCADE,
    action  TEXT    NOT NULL CHECK (action IN ('add', 'complete', 'delete')),
    at      TEXT    NOT NULL DEFAULT (datetime('now'))
);
```

`migrate()` 함수와 `example 01`의 마이그레이션 부분입니다.

```rust
/// `migrations/` 폴더의 SQL 파일을 순서대로 적용한다. 이미 적용한 파일은 건너뛴다.
pub async fn migrate(pool: &SqlitePool) -> Result<(), TodoError> {
    sqlx::migrate!("./migrations")
        .run(pool)
        .await
        .map_err(sqlx::Error::from)?;
    Ok(())
}
```

```text
applied migrations = 1
  v20261230000001 init success=true
tables = ["_sqlx_migrations", "todo_events", "todos"]
```

01 예제는 `migrate(&pool)`를 **연속으로 두 번** 부르지만, 두 번째 호출에서는 아무것도 하지 않습니다. `sqlx`가 `_sqlx_migrations` 테이블에 적용한 파일 이름·버전·체크섬을 기록해 두고, 이미 적용된 버전은 건너뛰기 때문입니다. 앱이 시작될 때마다 `migrate(&pool).await?` 한 줄을 불러 두면 됩니다.

- **파일 이름 규칙** — `{버전}_{설명}.sql`. 버전은 숫자(예: 타임스탬프 `20261230000001`)로 적고, 파일끼리 순서가 겹치지 않게 합니다. `migrate!`는 컴파일 시점에 이 폴더를 읽으므로 파일을 추가하면 다시 빌드해야 합니다.
- **이미 적용한 파일은 고치지 마세요** — `sqlx`는 적용 당시의 체크섬을 저장해 두고 다음 실행 때 비교합니다. 내용이 달라지면 `VersionMismatch` 오류로 막힙니다. 스키마를 바꿀 때는 항상 **새 파일**(예: `20261230000002_add_priority.sql`)을 추가합니다.
- **`_sqlx_migrations` 테이블** — 자동으로 생기며, 버전·설명·적용 시각·성공 여부·체크섬이 들어갑니다. 운영 DB에서 "지금 어느 버전까지 적용됐나"를 확인하는 용도로 그대로 조회해도 좋습니다.
- **`IF NOT EXISTS`의 의미** — 마이그레이션 이력이 없는 기존 DB에 처음 `migrate!`를 돌릴 때를 대비한 안전장치입니다. 보통은 이력 테이블이 진실의 원천이지만, 테이블이 이미 있을 수 있는 DB를 다룰 때는 이렇게 써 두면 막히지 않습니다.
- **오류 변환** — `Migrator::run`은 `sqlx::migrate::MigrateError`를 돌려줍니다. `?` 연산자는 한 단계 변환만 해 주므로, `TodoError`로 바로 올리려면 `map_err(sqlx::Error::from)?`처럼 `sqlx::Error`를 한 번 거쳐야 합니다(`sqlx::Error`에는 `MigrateError`에서 오는 `From` 구현이 있습니다).

## 4. INSERT와 `RETURNING` — `FromRow`로 구조체 받기

`todos` 한 행은 다음 구조체로 받습니다.

```rust
use serde::Serialize;
use sqlx::FromRow;

#[derive(Debug, Clone, PartialEq, Eq, FromRow, Serialize)]
pub struct Todo {
    pub id: i64,
    pub title: String,
    pub done: bool,
    pub created_at: String,
    pub done_at: Option<String>,
}
```

`#[derive(FromRow)]`는 컬럼 이름과 필드 이름을 **이름으로** 맞춰 매핑합니다. `done` 컬럼(INTEGER 0/1)은 `bool`로, NULL 가능한 `done_at`은 `Option<String>`으로 자연스럽게 디코딩됩니다. SQLite 3.35부터는 `INSERT`·`UPDATE`에도 `RETURNING`을 붙일 수 있어서, 저장한 행을 다시 `SELECT`하지 않고 한 번에 받을 수 있습니다.

```rust
#[derive(Debug, thiserror::Error)]
pub enum TodoError {
    #[error("할 일을 찾을 수 없습니다: id={0}")]
    NotFound(i64),
    #[error("제목이 비어 있습니다")]
    EmptyTitle,
    #[error("이미 같은 제목이 있습니다: {0}")]
    Duplicate(String),
    #[error("데이터베이스 오류: {0}")]
    Database(#[from] sqlx::Error),
}

/// 할 일을 추가하고 `INSERT ... RETURNING`으로 저장된 행을 그대로 돌려받는다.
pub async fn add(pool: &SqlitePool, title: &str) -> Result<Todo, TodoError> {
    let title = title.trim();
    if title.is_empty() {
        return Err(TodoError::EmptyTitle);
    }

    let result = sqlx::query_as::<_, Todo>(
        "INSERT INTO todos (title) VALUES (?1)
         RETURNING id, title, done, created_at, done_at",
    )
    .bind(title)
    .fetch_one(pool)
    .await;

    match result {
        Ok(todo) => Ok(todo),
        // UNIQUE 제약 위반을 도메인 오류로 바꾼다.
        Err(sqlx::Error::Database(db_err)) if db_err.is_unique_violation() => {
            Err(TodoError::Duplicate(title.to_string()))
        }
        Err(e) => Err(TodoError::Database(e)),
    }
}
```

`examples/02_crud.rs`의 앞부분을 실행한 결과입니다.

```bash
cargo run -q --example 02_crud
```

```text
1) add — INSERT ... RETURNING으로 저장된 행을 바로 받는다
   Todo { id: 1, title: "우유 사기", done: false, created_at: "2026-12-29 23:26:04", done_at: None }
   Todo { id: 2, title: "Rust 복습", done: false, created_at: "2026-12-29 23:26:04", done_at: None }
   Todo { id: 3, title: "Go 복습", done: false, created_at: "2026-12-29 23:26:04", done_at: None }

2) add 실패 — 중복 제목과 빈 제목
   중복: Duplicate("우유 사기")
   빈 제목: EmptyTitle
   원시 오류: kind=UniqueViolation code=Some("2067") constraint=None
```

(3절 이후 출력은 뒤에서 이어서 인용합니다. `created_at`은 `datetime('now')`의 UTC 기준 값입니다.)

- **`sqlx::query_as::<_, Todo>(sql)`** — 첫 번째 타입 인자는 DB(기본값 `Sqlite`), 두 번째는 `FromRow`를 구현한 결과 타입입니다. 쿼리 결과로 `Todo`를 만들어 줍니다.
- **`.bind(title)`** — SQLite에서도 PostgreSQL 스타일의 `?1`·`?2` 번호 자리표시자를 쓸 수 있습니다. 사용자 입력은 절대 문자열로 이어 붙이지 말고 항상 `bind`로 넘기세요(SQL 인젝션 방지).
- **`.fetch_one(pool)`** — 행이 정확히 하나 있으면 `Ok(Todo)`. `INSERT ... RETURNING`은 항상 한 행을 돌려주므로 `fetch_one`이 맞습니다.
- **앞뒤 공백 정리** — `title.trim()`을 먼저 해서 빈 제목을 도메인 오류(`EmptyTitle`)로 빠르게 돌려줍니다. DB의 `CHECK (length(trim(title)) > 0)` 제약은 다른 경로(예: 직접 SQL)로 들어온 빈 제목을 막는 마지막 방어선입니다.
- **`AUTOINCREMENT`와 `INTEGER PRIMARY KEY`** — SQLite에서 `INTEGER PRIMARY KEY`는 ROWID 별칭이라 자동 증가 번호가 붙습니다. id를 따로 계산할 필요가 없어져서 #2의 "목록 최댓값 + 1" 코드가 통째로 사라집니다.

## 5. 조회와 집계 — `query_as`와 `query_scalar`

목록은 필터(`All`/`Open`/`Done`)에 따라 SQL을 고르고 `fetch_all`로 `Vec<Todo>`를 받습니다. 통계는 `COUNT(*)`와 `SUM(done)`을 한 번에 받아 튜플로 구조 분해합니다.

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum Filter {
    All,
    Open,
    Done,
}

/// 목록을 조회한다. 필터별 SQL을 고정해 두면 인덱스(idx_todos_done)를 그대로 탄다.
pub async fn list(pool: &SqlitePool, filter: Filter) -> Result<Vec<Todo>, TodoError> {
    let sql = match filter {
        Filter::All => "SELECT id, title, done, created_at, done_at FROM todos ORDER BY id",
        Filter::Open => {
            "SELECT id, title, done, created_at, done_at FROM todos WHERE done = 0 ORDER BY id"
        }
        Filter::Done => {
            "SELECT id, title, done, created_at, done_at FROM todos WHERE done = 1 ORDER BY id"
        }
    };
    let todos = sqlx::query_as::<_, Todo>(sql).fetch_all(pool).await?;
    Ok(todos)
}

/// 전체·진행·완료 개수를 한 번의 집계 쿼리로 센다.
pub async fn stats(pool: &SqlitePool) -> Result<Stats, TodoError> {
    let (total, done): (i64, i64) =
        sqlx::query_as("SELECT COUNT(*), COALESCE(SUM(done), 0) FROM todos")
            .fetch_one(pool)
            .await?;
    Ok(Stats {
        total,
        open: total - done,
        done,
    })
}
```

`02_crud` 실행 결과의 목록·집계 부분입니다. (예제에서는 `complete(2)`를 먼저 했기 때문에 #2가 `[x]`입니다.)

```text
5) list(Filter::All)
   [ ] #1 우유 사기
   [x] #2 Rust 복습
   [ ] #3 Go 복습
   list(Filter::Open) = ["우유 사기", "Go 복습"]
   list(Filter::Done) = ["Rust 복습"]

6) stats — COUNT(*)와 SUM(done) 한 번에
   Stats { total: 3, open: 2, done: 1 }
```

- **`fetch_all`** 은 모든 행을 `Vec<Todo>`로 모아 돌려줍니다. 결과가 0건이면 빈 `Vec`이고 오류가 아닙니다. "한 건만 있어야 한다"면 `fetch_one`, "있으면 하나, 없으면 `None`"이면 `fetch_optional`을 씁니다.
- **필터별 SQL을 나눈 이유** — `WHERE done = ?1`에 불리언을 바인딩하는 한 가지 쿼리로도 쓸 수 있지만, 필터마다 문자열이 고정되어 있으면 `EXPLAIN QUERY PLAN`으로 확인하기 쉽고 인덱스(`idx_todos_done`) 선택도 안정적입니다. 동적인 조건이 여러 개로 늘면 `sqlx::QueryBuilder`로 `push`·`separated(", ")`를 이어 붙이는 방법을 씁니다.
- **`query_as`의 튜플** — `(i64, i64)`처럼 튜플도 `FromRow`를 구현하므로 집계 결과 한 줄을 바로 구조 분해할 수 있습니다. 값이 하나라면 `sqlx::query_scalar::<_, i64>("SELECT COUNT(*) FROM todo_events").fetch_one(pool).await?`처럼 `query_scalar`가 더 간단합니다(이 글의 `event_count` 함수가 그 예입니다).
- **`SUM(done)`의 NULL** — 행이 하나도 없으면 `SUM`은 NULL을 돌려줍니다. `i64`로 받으려면 타입 오류가 나므로 `COALESCE(..., 0)`으로 0을 보정했습니다. `COUNT(*)`는 NULL을 돌려주지 않습니다.
- **`done`을 `i64`로 더한다** — SQLite에는 불리언 타입이 없고 0/1 정수로 저장됩니다. `done = 1`이면 `SUM(done)`이 완료 개수와 같아집니다.

## 6. UPDATE와 DELETE — `fetch_optional`과 `rows_affected`

완료 처리는 `UPDATE ... RETURNING`으로 바뀐 행을 받고, 그런 id가 없으면 `fetch_optional`이 `None`을 돌려주므로 `TodoError::NotFound`로 바꿉니다. 삭제는 `execute()`가 돌려주는 `SqliteQueryResult`의 `rows_affected()`로 "정말 지워진 행이 있었는지"를 봅니다.

```rust
/// id로 한 건을 완료 처리한다. 없는 id면 `fetch_optional`이 `None`을 돌려준다.
pub async fn complete(pool: &SqlitePool, id: i64) -> Result<Todo, TodoError> {
    let todo = sqlx::query_as::<_, Todo>(
        "UPDATE todos
            SET done = 1, done_at = datetime('now')
          WHERE id = ?1
         RETURNING id, title, done, created_at, done_at",
    )
    .bind(id)
    .fetch_optional(pool)
    .await?
    .ok_or(TodoError::NotFound(id))?;
    Ok(todo)
}

/// id로 한 건을 삭제한다. `rows_affected()`가 0이면 그런 id가 없다는 뜻이다.
pub async fn remove(pool: &SqlitePool, id: i64) -> Result<(), TodoError> {
    let result = sqlx::query("DELETE FROM todos WHERE id = ?1")
        .bind(id)
        .execute(pool)
        .await?;
    if result.rows_affected() == 0 {
        return Err(TodoError::NotFound(id));
    }
    Ok(())
}
```

`02_crud` 실행 결과의 해당 부분입니다.

```text
3) complete(2) — UPDATE ... RETURNING
   완료: #2, done=true, done_at=Some("2026-12-29 23:26:04")

4) complete(99) — 없는 id
   NotFound(99)

7) remove(1) → rows_affected = 1, 다시 remove(1) → NotFound
   삭제 성공, 남은 개수 = 2
   NotFound(1)
```

- **`UPDATE ... RETURNING` + `fetch_optional`** — 완료 처리와 "없는 id" 판별을 한 번의 왕복으로 끝냅니다. `fetch_one`을 쓰면 없는 id일 때 `sqlx::Error::RowNotFound`가 나는데, 이를 도메인 오류로 바꾸려면 `match`가 한 겹 더 필요합니다. `fetch_optional().await?.ok_or(TodoError::NotFound(id))?`가 가장 짧고 읽기 좋습니다.
- **`execute()`의 반환값** — `SqliteQueryResult`에는 `rows_affected()`와 `last_insert_rowid()`가 있습니다. `DELETE`·`UPDATE`에서 `rows_affected() == 0`이면 "조건에 맞는 행이 없었다"는 뜻이라 404(NotFound)로 매핑하기 좋습니다.
- **`done_at`에 `datetime('now')`** — SQLite의 `datetime('now')`은 **UTC** 기준 `YYYY-MM-DD HH:MM:SS` 문자열을 돌려줍니다. 로컬 시간이 필요하면 `datetime('now', 'localtime')`을 쓰거나, 애플리케이션에서 시간을 만들어 `bind`하는 편이 시간대 처리를 명시적으로 만들 수 있습니다.
- **완료된 항목을 다시 완료하면** — `WHERE id = ?1`만 걸었으므로 `done_at`이 현재 시각으로 덮입니다. "이미 완료면 그대로 두기"를 원하면 `SET done = 1, done_at = COALESCE(done_at, datetime('now'))`처럼 조건부 갱신으로 바꾸면 됩니다.

## 7. 트랜잭션 — `begin()`·`commit()`·drop 롤백

"할 일을 완료 처리하면서 이벤트 로그에 한 줄 남긴다"처럼 **두 개 이상의 문장이 모두 성공하거나 모두 실패해야 하는** 작업은 트랜잭션으로 묶습니다. `pool.begin().await?`가 `Transaction<'_, Sqlite>`을 돌려주고, 이 트랜잭션 안에서 실행하려면 실행자(executor)로 `&mut *tx`를 넘깁니다.

```rust
/// 완료 처리와 이벤트 기록을 한 트랜잭션으로 묶는다.
/// 두 번째 INSERT가 실패하면 `?`로 빠져나가며 `tx`가 drop되고, 앞의 UPDATE까지 자동 롤백된다.
pub async fn complete_with_event(
    pool: &SqlitePool,
    id: i64,
    action: &str,
) -> Result<Todo, TodoError> {
    let mut tx = pool.begin().await?;

    let todo = sqlx::query_as::<_, Todo>(
        "UPDATE todos
            SET done = 1, done_at = datetime('now')
          WHERE id = ?1
         RETURNING id, title, done, created_at, done_at",
    )
    .bind(id)
    .fetch_optional(&mut *tx)
    .await?
    .ok_or(TodoError::NotFound(id))?;

    // action이 'add'·'complete'·'delete'가 아니면 CHECK 제약에 걸려 여기서 실패한다.
    sqlx::query("INSERT INTO todo_events (todo_id, action) VALUES (?1, ?2)")
        .bind(id)
        .bind(action)
        .execute(&mut *tx)
        .await?;

    tx.commit().await?;
    Ok(todo)
}
```

`examples/03_tx.rs`를 실행한 결과입니다.

```bash
cargo run -q --example 03_tx
```

```text
시작: 할 일 2개 (#1, #2), 이벤트 0건

1) complete_with_event(#1, "bogus") — 두 번째 INSERT가 실패
   오류: error returned from database: (code: 275) CHECK constraint failed: action IN ('add', 'complete', 'delete')
   kind=Some(CheckViolation)
   진행 중: ["우유 사기", "Rust 복습"]
   완료:   []
   이벤트: 0건 → UPDATE까지 롤백됐다

2) complete_with_event(#1, "complete") — 정상 커밋
   완료: #1 우유 사기 (done=true)
   완료 목록: ["우유 사기"]
   이벤트: 1건

3) 직접 begin → UPDATE → rollback
   rollback 뒤 제목: Rust 복습

4) todo_events = [(1, 1, "complete")]
```

- **`tx`가 drop되면 롤백** — `Transaction`에는 `Drop` 구현이 있어서 `commit()`을 부르지 않고 스코프를 벗어나면 `ROLLBACK`을 실행합니다. 그래서 `?`로 중간에 빠져나가는 것만으로 이미 실행한 `UPDATE`까지 깔끔하게 되돌아갑니다(1번 결과: 진행 중 목록에 #1이 그대로 있고 이벤트는 0건).
- **`&mut *tx`** — `tx`는 `DerefMut<Target = SqliteConnection>`을 구현하므로, `&mut *tx`로 연결 참조를 꺼내 `fetch_optional`·`execute` 같은 실행자 인자에 넘깁니다. `&mut tx`를 그대로 넘기는 코드도 보이는데, `sqlx` 실행자는 `&mut SqliteConnection`을 받으므로 `&mut *tx`가 정확한 형태입니다.
- **명시적 `rollback()`** — 실패가 아니라 "의도적으로 취소"하고 싶을 때는 3번처럼 `tx.rollback().await?`를 직접 부릅니다. 이 예제에서는 `UPDATE todos SET title = '바뀐 제목'`을 실행한 뒤 롤백해서, 제목이 원래 `Rust 복습`으로 남아 있는 것을 확인했습니다.
- **중첩 트랜잭션** — 트랜잭션 안에서 다시 `tx.begin().await?`를 부르면 SAVEPOINT가 생깁니다(예: 바깥 트랜잭션을 유지한 채 일부만 되돌리기). 대부분의 경우는 함수 하나가 트랜잭션 하나를 소유하는 이 패턴이면 충분합니다.
- **트랜잭션은 짧게** — SQLite는 쓰기 잠금을 한 번에 하나만 허용합니다. 트랜잭션 안에서 HTTP 호출이나 오래 걸리는 계산을 하지 말고, "읽기 → 계산 → 쓰기"가 필요하면 계산을 끝낸 뒤 트랜잭션을 여세요.
- **번들 SQLite 버전** — 이 프로젝트는 SQLite 3.54.1을 번들로 빌드합니다. `RETURNING`(3.35+)이나 `STRICT` 테이블(3.37+) 같은 최신 문법을 그대로 쓸 수 있습니다.

## 8. 에러 매핑 — thiserror와 `DatabaseError::kind()`

DB 오류는 그대로 화면에 내보내면 `error returned from database: ...`처럼 영문이 섞인다. 도메인 오류 열거형(`TodoError`)으로 감싸고, 호출자가 "없음(NotFound)"과 "중복(Duplicate)"를 구분할 수 있게 합니다. `sqlx::Error::Database` 안의 `DatabaseError` 트레이트에는 제약 종류를 알려 주는 메서드가 있습니다.

```rust
match result {
    Ok(todo) => Ok(todo),
    Err(sqlx::Error::Database(db_err)) if db_err.is_unique_violation() => {
        Err(TodoError::Duplicate(title.to_string()))
    }
    Err(e) => Err(TodoError::Database(e)),
}
```

`02_crud`에서 원시 오류를 직접 들여다본 결과입니다.

```text
2) add 실패 — 중복 제목과 빈 제목
   중복: Duplicate("우유 사기")
   빈 제목: EmptyTitle
   원시 오류: kind=UniqueViolation code=Some("2067") constraint=None
```

`03_tx`에서 CHECK 제약 위반을 `kind()`로 확인한 결과입니다.

```text
1) complete_with_event(#1, "bogus") — 두 번째 INSERT가 실패
   오류: error returned from database: (code: 275) CHECK constraint failed: action IN ('add', 'complete', 'delete')
   kind=Some(CheckViolation)
```

- **`db_err.is_unique_violation()`** — `DatabaseError`의 기본 구현이 `kind() == ErrorKind::UniqueViolation`을 확인합니다. SQLite에서는 결과 코드 `2067`(`SQLITE_CONSTRAINT_UNIQUE`)로 판별됩니다.
- **`kind()`의 값** — `ErrorKind::UniqueViolation`, `ForeignKeyViolation`, `NotNullViolation`, `CheckViolation`, `ExclusionViolation`, `Other`가 있습니다. `03_tx`의 CHECK 위반(코드 `275`)은 `CheckViolation`으로 분류되는 것을 실제 출력으로 확인했습니다.
- **`code()`와 `constraint()`** — `code()`는 SQLite 확장 결과 코드를 `Option<Cow<'_, str>>`로 돌려줍니다(`Some("2067")`). `constraint()`는 제약 **이름**을 알려 주는데, 이 스키마는 제약에 이름을 붙이지 않았기 때문에 `None`이 나옵니다. `CONSTRAINT uq_todos_title UNIQUE (title)`처럼 이름을 붙이면 `Some("uq_todos_title")`이 돌아와 어떤 제약이 걸렸는지 정확히 구분할 수 있습니다.
- **`sqlx::Error::RowNotFound`** — `fetch_one`을 썼을 때 행이 없으면 이 변형이 옵니다. 이 글은 `fetch_optional`로 바꿔 `None`을 직접 다루므로 이 변형을 쓰지 않지만, `query!`·`fetch_one`을 쓰는 코드에서는 `match err { sqlx::Error::RowNotFound => ... }`로 따로 처리해야 합니다.
- **오류 메시지를 그대로 노출하지 않기** — `TodoError::Database`의 `Display`는 원시 DB 메시지를 담습니다. 서버 응답으로 내보낼 때는 500으로 처리하고 로그에만 남기고, `NotFound`·`Duplicate`·`EmptyTitle`처럼 도메인 오류만 4xx로 내보내는 것이 안전합니다.

## 9. 테스트 — `:memory:` DB와 `#[tokio::test]`

테스트마다 실제 SQLite를 띄우면 느리고 파일 정리도 번거롭습니다. `SqliteConnectOptions::filename(":memory:")`로 메모리 DB를 열면 테스트가 끝나면 통째로 사라집니다. 다만 **`:memory:` DB는 커넥션마다 따로 생기므로** 풀의 커넥션을 1개로 묶어야 합니다. 커넥션을 2개로 두면 두 번째 커넥션은 빈 DB를 보게 됩니다.

```rust
/// 테스트용 메모리 DB. `:memory:`는 커넥션마다 DB가 따로 생기므로 커넥션을 1개로 묶는다.
pub async fn connect_in_memory() -> Result<SqlitePool, sqlx::Error> {
    let options = SqliteConnectOptions::new()
        .filename(":memory:")
        .foreign_keys(true);

    SqlitePoolOptions::new()
        .max_connections(1)
        .connect_with(options)
        .await
}
```

테스트는 `src/lib.rs` 아래 `#[cfg(test)] mod tests`에 두고, #4에서 배운 `#[tokio::test]`로 실행합니다. (아래에는 4개 중 2개만 옮겼습니다.)

```rust
#[cfg(test)]
mod tests {
    use super::*;

    async fn setup() -> SqlitePool {
        let pool = connect_in_memory().await.expect("메모리 DB 연결");
        migrate(&pool).await.expect("마이그레이션");
        pool
    }

    #[tokio::test]
    async fn duplicate_title_becomes_domain_error() {
        let pool = setup().await;
        add(&pool, "우유 사기").await.unwrap();

        let err = add(&pool, "우유 사기").await.unwrap_err();
        assert!(matches!(err, TodoError::Duplicate(t) if t == "우유 사기"));
    }

    #[tokio::test]
    async fn failed_event_rolls_back_the_update() {
        let pool = setup().await;
        let todo = add(&pool, "우유 사기").await.unwrap();

        // 'bogus'는 CHECK (action IN (...)) 제약에 걸린다 → INSERT 실패 → tx drop → 롤백
        let err = complete_with_event(&pool, todo.id, "bogus").await.unwrap_err();
        assert!(matches!(err, TodoError::Database(_)));

        let still_open = list(&pool, Filter::Open).await.unwrap();
        assert_eq!(still_open.len(), 1); // UPDATE까지 되돌아갔다
        assert_eq!(event_count(&pool).await.unwrap(), 0);

        // 올바른 action이면 둘 다 반영되고 커밋된다
        complete_with_event(&pool, todo.id, "complete").await.unwrap();
        assert_eq!(list(&pool, Filter::Done).await.unwrap().len(), 1);
        assert_eq!(event_count(&pool).await.unwrap(), 1);
    }
}
```

```bash
cargo test
```

```text
running 4 tests
test tests::missing_id_returns_not_found ... ok
test tests::duplicate_title_becomes_domain_error ... ok
test tests::add_list_complete_remove_roundtrip ... ok
test tests::failed_event_rolls_back_the_update ... ok

test result: ok. 4 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.09s
```

- **테스트마다 새 `:memory:` DB** — `setup()`이 매번 `connect_in_memory()`와 `migrate()`를 부르므로 테스트끼리 상태가 섞이지 않습니다. 테스트를 병렬로 돌려도 안전합니다.
- **`unwrap_err()` 대신 `matches!`** — `TodoError`에 `PartialEq`를 붙이지 않아도 `matches!(err, TodoError::Duplicate(t) if t == "우유 사기")`로 변형과 값을 함께 검사할 수 있습니다.
- **롤백 테스트**는 "실패했을 때 앞의 변경이 남지 않았는지"를 목록과 이벤트 개수 두 가지로 확인합니다. 트랜잭션 코드는 이런 회귀 테스트가 특히 중요합니다.

## 10. Todo CLI 완성 — `src/main.rs`

#2의 `add`·`list`·`done`에 `rm`·`stats`·`list open|done`·`--json`을 더했습니다. DB 파일은 기본 `todo.db`이고 `TODO_DB` 환경변수로 바꿀 수 있습니다. 모든 명령이 시작할 때 `connect` → `migrate`를 부르므로 처음 실행해도 스키마가 준비됩니다.

```rust
use std::process::ExitCode;

use sqlx::SqlitePool;
use todo_sqlite::{Filter, Todo, TodoError, add, complete, connect, list, migrate, remove, stats};

const DEFAULT_DB: &str = "todo.db";

#[tokio::main]
async fn main() -> ExitCode {
    let args: Vec<String> = std::env::args().skip(1).collect();
    let db_path = std::env::var("TODO_DB").unwrap_or_else(|_| DEFAULT_DB.to_string());

    let pool = match connect(&db_path).await {
        Ok(pool) => pool,
        Err(e) => {
            eprintln!("오류: DB를 열 수 없습니다: {e}");
            return ExitCode::FAILURE;
        }
    };
    if let Err(e) = migrate(&pool).await {
        eprintln!("오류: 마이그레이션 실패: {e}");
        return ExitCode::FAILURE;
    }

    let code = match run(&pool, &args).await {
        Ok(()) => ExitCode::SUCCESS,
        Err(e) => {
            eprintln!("오류: {e}");
            ExitCode::FAILURE
        }
    };
    pool.close().await;
    code
}

async fn run(pool: &SqlitePool, args: &[String]) -> Result<(), TodoError> {
    match args.first().map(String::as_str) {
        Some("add") => {
            let title = args[1..].join(" ");
            let todo = add(pool, &title).await?;
            println!("추가: #{} {}", todo.id, todo.title);
        }
        Some("list") => {
            let as_json = args.iter().any(|a| a == "--json");
            let filter = match args.iter().skip(1).map(String::as_str).find(|a| !a.starts_with("--")) {
                None | Some("all") => Filter::All,
                Some("open") => Filter::Open,
                Some("done") => Filter::Done,
                Some(other) => {
                    eprintln!("알 수 없는 필터: {other} (all | open | done)");
                    return Ok(());
                }
            };
            let todos = list(pool, filter).await?;
            if as_json {
                // Todo에 derive한 Serialize를 그대로 쓴다.
                let json = serde_json::to_string_pretty(&todos).expect("JSON 직렬화");
                println!("{json}");
                return Ok(());
            }
            if todos.is_empty() {
                println!("할 일이 없습니다.");
            }
            for t in &todos {
                print_todo(t);
            }
        }
        Some("done") => {
            let Some(id) = args.get(1).and_then(|s| s.parse::<i64>().ok()) else {
                eprintln!("사용법: todo-sqlite done <번호>");
                return Ok(());
            };
            let todo = complete(pool, id).await?;
            println!("완료: #{} {}", todo.id, todo.title);
        }
        Some("rm") => {
            let Some(id) = args.get(1).and_then(|s| s.parse::<i64>().ok()) else {
                eprintln!("사용법: todo-sqlite rm <번호>");
                return Ok(());
            };
            remove(pool, id).await?;
            println!("삭제: #{id}");
        }
        Some("stats") => {
            let s = stats(pool).await?;
            let pct = if s.total == 0 { 0 } else { s.done * 100 / s.total };
            println!("전체 {} · 진행 {} · 완료 {} ({}%)", s.total, s.open, s.done, pct);
        }
        _ => print_usage(),
    }
    Ok(())
}

fn print_todo(t: &Todo) {
    let mark = if t.done { "x" } else { " " };
    match &t.done_at {
        Some(at) => println!("[{mark}] #{} {}  (완료 {at} UTC)", t.id, t.title),
        None => println!("[{mark}] #{} {}", t.id, t.title),
    }
}

fn print_usage() {
    println!("사용법:");
    println!("  todo-sqlite add <제목>          할 일 추가");
    println!("  todo-sqlite list [all|open|done] [--json]  목록 보기");
    println!("  todo-sqlite done <번호>         완료 처리");
    println!("  todo-sqlite rm <번호>           삭제");
    println!("  todo-sqlite stats               통계");
}
```

직접 실행한 결과입니다.

```bash
cargo run -q -- add 우유 사기
cargo run -q -- add Rust 복습
cargo run -q -- add serde 정리
cargo run -q -- list
cargo run -q -- done 1
cargo run -q -- list
cargo run -q -- list open
cargo run -q -- stats
cargo run -q -- rm 3
cargo run -q -- list --json
```

```text
추가: #1 우유 사기
추가: #2 Rust 복습
추가: #3 serde 정리
[ ] #1 우유 사기
[ ] #2 Rust 복습
[ ] #3 serde 정리
완료: #1 우유 사기
[x] #1 우유 사기  (완료 2026-12-29 23:27:02 UTC)
[ ] #2 Rust 복습
[ ] #3 serde 정리
[ ] #2 Rust 복습
[ ] #3 serde 정리
전체 3 · 진행 2 · 완료 1 (33%)
삭제: #3
[
  {
    "id": 1,
    "title": "우유 사기",
    "done": true,
    "created_at": "2026-12-29 23:27:02",
    "done_at": "2026-12-29 23:27:02"
  },
  {
    "id": 2,
    "title": "Rust 복습",
    "done": false,
    "created_at": "2026-12-29 23:27:02",
    "done_at": null
  }
]
```

없는 번호를 완료하거나 중복 제목을 추가하면 오류를 stderr에 내고 종료 코드 1로 끝납니다.

```bash
cargo run -q -- add 우유 사기; echo "exit=$?"
cargo run -q -- done 99; echo "exit=$?"
```

```text
오류: 이미 같은 제목이 있습니다: 우유 사기
exit=1
오류: 할 일을 찾을 수 없습니다: id=99
exit=1
```

- **명령마다 새 프로세스, 같은 DB 파일** — `todo.db`는 명령과 명령 사이에 남아 있고, id도 `AUTOINCREMENT`로 이어집니다. #2에서 파일을 통째로 다시 쓰던 `save()`가 없어졌습니다.
- **`ExitCode` 반환** — `main`이 `ExitCode`를 반환하면 오류 상황에서 성공(0)·실패(1)를 분명히 남길 수 있습니다. `#[tokio::main]`은 `ExitCode`를 반환하는 `main`도 그대로 지원합니다.
- **`pool.close().await`** — 커넥션 풀을 닫아 WAL 파일(`todo.db-wal`)이 정리될 기회를 줍니다. 프로세스가 끝나면 OS가 정리하지만, 명시적으로 닫는 습관이 서버 코드에서도 안전합니다.
- **`--json` 출력** — `Todo`에 `Serialize`를 파생해 둔 덕분에 `serde_json::to_string_pretty(&todos)` 한 줄로 JSON 출력이 붙습니다. 스크립트·다른 도구와 연결할 때 쓸 수 있고, 필드 이름과 `done_at: null`이 그대로 드러납니다.
- **동시에 두 명령을 실행하면** — SQLite가 쓰기 잠금으로 직렬화하고, `busy_timeout(5초)`이 걸려 있어 짧은 쓰기끼리는 서로 기다렸다가 성공합니다. #2처럼 파일 전체를 덮어쓰지 않으므로 한쪽 변경이 다른 쪽을 지우는 일이 없습니다.

## 11. 공식 문서 링크

- [sqlx — GitHub (launchbadge/sqlx)](https://github.com/launchbadge/sqlx) — README, 기능 플래그(`runtime-tokio`, `sqlite`), 예제
- [sqlx::sqlite::SqliteConnectOptions — docs.rs](https://docs.rs/sqlx/latest/sqlx/sqlite/struct.SqliteConnectOptions.html) — `filename`, `create_if_missing`, `journal_mode`, `synchronous`, `foreign_keys`, `busy_timeout`
- [sqlx::sqlite::SqlitePoolOptions — docs.rs](https://docs.rs/sqlx/latest/sqlx/sqlite/type.SqlitePoolOptions.html) — `max_connections`, `connect_with`
- [sqlx::migrate! — docs.rs](https://docs.rs/sqlx/latest/sqlx/macro.migrate.html) — 마이그레이션 폴더 규칙과 `Migrator`
- [sqlx::query_as — docs.rs](https://docs.rs/sqlx/latest/sqlx/fn.query_as.html) / [sqlx::query_scalar — docs.rs](https://docs.rs/sqlx/latest/sqlx/fn.query_scalar.html) — 구조체·튜플·단일 값 조회
- [sqlx::FromRow — docs.rs](https://docs.rs/sqlx/latest/sqlx/derive.FromRow.html) — `#[derive(FromRow)]` 필드 매핑
- [sqlx::Error — docs.rs](https://docs.rs/sqlx/latest/sqlx/enum.Error.html) — `Database`, `RowNotFound`, `Decode`, `PoolTimedOut` 등
- [sqlx::error::ErrorKind — docs.rs](https://docs.rs/sqlx/latest/sqlx/error/enum.ErrorKind.html) — `UniqueViolation`, `CheckViolation` 등 제약 분류
- [SQLite — RETURNING](https://www.sqlite.org/lang_returning.html) — `INSERT`·`UPDATE`·`DELETE`의 `RETURNING` 절과 버전 요구 사항(3.35+)
- [SQLite — Write-Ahead Logging](https://www.sqlite.org/wal.html) — WAL 모드의 동시성 특성과 `synchronous` 권장값

다음 편(#6)에서도 이 SQLite 저장소를 바탕으로 한 단계 더 나아간 주제를 이어 갑니다.

## 오늘의 실무 포인트 (인사이트)

1. **연결 옵션을 코드로 남긴다** — SQLite의 `foreign_keys`·저널 모드·`busy_timeout`은 연결마다 적용돼야 하고, `sqlx`도 요청한 옵션만 PRAGMA로 실행합니다. `SqliteConnectOptions`에 한곳에 모아 두고, `PRAGMA`로 실제 값을 확인하는 예제를 테스트처럼 남겨 두면 설정 누락을 바로 잡습니다.
2. **스키마는 SQL 파일 + `sqlx::migrate!`로** — 이미 적용한 파일은 체크섬으로 지키고, 변경은 새 버전 파일로만 하는 규칙을 지킵니다. 앱 시작 때 `migrate(&pool).await?` 한 줄로 스키마가 항상 최신이라고 믿을 수 있습니다.
3. **쓰기는 반드시 `bind`로, 결과는 `RETURNING`과 `FromRow`로** — `INSERT/UPDATE ... RETURNING`은 저장한 행을 한 번에 돌려줘 왕복을 줄이고, `fetch_optional`/`rows_affected`로 "없는 id"를 한 곳에서 처리합니다.
4. **트랜잭션은 `tx`의 drop이 롤백** — `?`로 빠져나가면 자동 되돌아가는 덕분에 `commit()` 전의 어떤 실패에도 앞선 변경이 남지 않습니다. 이 성질을 회귀 테스트로 고정해 두세요.
5. **DB 오류는 `kind()`로 판별해 도메인 오류로 바꾼다** — `is_unique_violation()` 같은 메서드로 판별하고, 원시 DB 메시지는 로그로만 남깁니다. 응답에는 도메인 오류만 내보냅니다.
6. **테스트는 `:memory:` + `max_connections(1)`** — 테스트마다 새 DB를 열어 격리하고, 커넥션을 1개로 묶어야 메모리 DB가 여러 커넥션에서 사라지지 않습니다.

## 자주 묻는 질문 (FAQ)

### Q. `sqlx::query!` 매크로로 컴파일 타임 검증을 쓰지 않은 이유는 무엇인가요?

`query!` 매크로는 컴파일 시점에 실제 DB에 연결하거나(빌드 시 `DATABASE_URL` 필요) 미리 저장한 오프라인 데이터(`cargo sqlx prepare`)로 쿼리를 검증합니다. 이 글의 예제는 별도 준비 없이 `cargo build`만으로 누구나 재현할 수 있어야 해서 런타임 API(`query_as`, `query_scalar`)를 썼습니다. 타입 오류를 컴파일 단계에서 잡고 싶다면 `DATABASE_URL=sqlite://todo.db cargo sqlx prepare`를 CI에 넣고 `query!`/`query_as!`로 바꾸는 것이 다음 단계입니다. 이때도 `migrate!` 이력이 쌓여 있어야 타입 정보가 맞습니다.

### Q. 테스트에 `:memory:` DB를 쓰는데 커넥션 풀을 1개로 묶는 이유가 있나요?

SQLite의 `:memory:` DB는 **연결 하나당 하나씩** 만들어집니다. 풀에 커넥션이 여러 개면 풀이 새 커넥션을 빌려줄 때 그 커넥션에 해당하는 빈 메모리 DB가 열려서, 방금 테이블을 만든 DB가 아니라 아무 테이블도 없는 DB를 보게 됩니다. `max_connections(1)`로 묶으면 항상 같은 커넥션을 재사용해 이 문제가 사라집니다. 파일 DB에서는 커넥션마다 같은 파일을 열므로 이 제한이 필요 없습니다. 꼭 여러 커넥션을 쓰는 메모리 DB를 테스트하고 싶다면 `file:memdb1?mode=memory&cache=shared` 같은 공유 캐시 DSN을 씁니다.

### Q. 실행 중 "database is locked"(`SQLITE_BUSY`) 오류가 납니다. 어떻게 해야 하나요?

먼저 `journal_mode(Wal)`과 `busy_timeout`을 설정해 다른 연결의 쓰기가 끝나기를 기다리게 하세요. 그래도 난다면 트랜잭션 안에서 오래 걸리는 작업(네트워크 호출, 긴 계산)을 하지 않고 **트랜잭션을 짧게** 유지하는 것이 가장 중요합니다. 쓰기가 여러 프로세스(CLI 인스턴스, 웹 서버 워커)에서 일어나면 쓰기 경로를 한 곳으로 직렬화하거나, 트랜잭션을 `BEGIN IMMEDIATE`로 시작해 잠금 승격 과정의 교착을 피합니다. 읽기 전용 쿼리는 WAL 덕분에 쓰기 중에도 계속 진행됩니다.
