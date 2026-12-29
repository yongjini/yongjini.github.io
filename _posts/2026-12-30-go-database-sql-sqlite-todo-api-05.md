---
layout: post
title: "[Go 실전 #5] database/sql + SQLite로 Todo API 업그레이드 — 커넥션 풀·마이그레이션·트랜잭션"
description: "[Go 실전 #5] database/sql과 SQLite로 Todo API를 업그레이드합니다. DSN PRAGMA, user_version 마이그레이션, QueryRow와 sql.ErrNoRows, 트랜잭션 롤백, httptest를 실제 실행 결과로 정리합니다."
date: 2026-12-30 08:13:00 +0900
categories: ["Go"]
tags: ["Go", "database/sql", "SQLite", "트랜잭션", "마이그레이션", "REST API"]
image:
  path: /images/go-ep05.png
  alt: "SQLite 데이터베이스 원통과 API 파이프라인을 표현한 네이비·스카이 시안 3D 추상 이미지"
permalink: /go-database-sql-sqlite-todo-api-05/
---

> **Go 실전 시리즈 #5** — 직전 편 [[Go 실전 #4] errgroup·워커 풀·레이트 리미터·Graceful Shutdown으로 동시성 파이프라인 완성](https://blog.hoduri.com/go-errgroup-worker-pool-04/)에서 context 전파와 우아한 종료를 다졌고, JSON 파일 기반 Todo REST API는 [[Go 실전 #2] 파일 I/O·JSON·HTTP 서버/클라이언트로 미니 API 만들기](https://blog.hoduri.com/go-io-http-cli-02/), 에러 래핑·테스트는 [[Go 실전 #3] 에러 래핑(%w·errors.Is)과 테이블 기반 테스트·벤치마크](https://blog.hoduri.com/go-error-testing-03/)에서 먼저 다졌습니다.

#2에서 만든 Todo API는 `todos.json` 파일 전체를 메모리에 올리고, 요청이 올 때마다 파일 전체를 다시 쓰는 방식이었습니다. 서버가 여러 고루틴으로 요청을 처리하고 데이터가 늘어나면 파일 전체를 다시 쓰는 비용이 커지고, `sync.Mutex` 하나로 모든 요청을 직렬화해야 했습니다. 이번 편에서는 저장소를 **SQLite**로 바꾸면서 Go 표준 라이브러리 **`database/sql`** 로 커넥션 풀·쿼리·트랜잭션을 다루는 방법을 익힙니다. #4에서 익힌 `context` 전달과 에러 전파를 DB 쿼리에도 그대로 이어 갑니다.

이 글의 모든 코드는 `go1.27.5`(linux/amd64)에서 실제로 실행한 결과를 그대로 실었습니다. 외부 모듈은 순수 Go로 구현된 SQLite 드라이버 **`modernc.org/sqlite v1.64.0`** 하나입니다(C 컴파일러·cgo 불필요, SQLite 3.54.1 내장).

## 3줄 핵심 요약

- Go에는 DB 드라이버가 빠진 **`database/sql`** 인터페이스만 있고, `sql.Open("sqlite", dsn)`으로 쓰려면 드라이버 패키지를 import해 등록해야 합니다. 이 글은 cgo 없이 빌드되는 `modernc.org/sqlite`를 씁니다.
- 연결마다 적용할 설정은 DSN의 `_pragma=...`로 넘기고(`journal_mode(WAL)`, `busy_timeout(5000)`, `foreign_keys(1)`), 스키마 버전은 **`PRAGMA user_version`** 으로 관리해 이미 적용한 마이그레이션을 건너뜁니다.
- `QueryRowContext(...).Scan(...)`로 `INSERT ... RETURNING` 결과를 받고, `sql.ErrNoRows`는 404, `RowsAffected() == 0`은 404, UNIQUE 제약은 409로 매핑합니다. 트랜잭션은 `BeginTx` → `defer tx.Rollback()` → `Commit` 패턴입니다.

## 1. 드라이버 선택 — `database/sql`과 `modernc.org/sqlite`

`database/sql`은 표준 라이브러리에 들어 있는 **드라이버 독립적인 DB 인터페이스**입니다. `sql.Open("드라이버이름", "연결문자열")`로 열고, 실제 구현은 드라이버가 맡습니다. 그래서 SQLite를 쓰려면 먼저 드라이버를 정해야 합니다.

<div class="table-wrap" markdown="1">

| 드라이버 | 구현 | cgo | 특징 |
| --- | --- | --- | --- |
| `modernc.org/sqlite` | 순수 Go로 옮긴 SQLite | 불필요 | `CGO_ENABLED=0` 크로스 컴파일, 정적 바이너리, 이 글에서 사용 |
| `github.com/mattn/go-sqlite3` | C SQLite를 cgo로 래핑 | 필요 | 오래 쓰인 사실상의 표준, GCC 필요 |

</div>

이 글은 C 컴파일러 없이 `go build`만으로 어디서나 같은 바이너리가 나오도록 `modernc.org/sqlite`를 씁니다. 드라이버 이름은 `"sqlite"`입니다.

```bash
mkdir todo-api && cd todo-api
go mod init todo-api
go get modernc.org/sqlite@latest
```

`go.mod`는 다음과 같습니다.

```text
module todo-api

go 1.27.5

require modernc.org/sqlite v1.64.0

require (
	github.com/dustin/go-humanize v1.1.0 // indirect
	github.com/google/uuid v1.6.0 // indirect
	github.com/mattn/go-isatty v0.0.24 // indirect
	github.com/ncruces/go-strftime v1.1.0 // indirect
	github.com/remyoudompheng/bigfft v0.0.0-20230129092748-24d4a6f8daec // indirect
	golang.org/x/sys v0.49.0 // indirect
	modernc.org/libc v1.80.1 // indirect
	modernc.org/mathutil v1.7.1 // indirect
	modernc.org/memory v1.12.1 // indirect
)
```

프로젝트는 저장소 로직을 `store` 패키지로 분리하고, HTTP 서버와 단계별 예제가 그것을 가져다 씁니다.

```text
todo-api/
├── go.mod
├── main.go                  HTTP 서버 + 핸들러 + writeError
├── main_test.go             httptest로 API 테스트
├── store/
│   ├── store.go             Open·Migrate·Add·List·Stats·Complete·Delete·CompleteWithEvent
│   └── store_test.go        :memory: DB로 저장소 테스트
└── cmd/
    ├── dbcheck/main.go      드라이버·PRAGMA·user_version 확인
    ├── sqlbasics/main.go    INSERT/UPDATE/DELETE·제약 오류 코드
    └── txdemo/main.go       트랜잭션 커밋·롤백
```

```go
import (
	"database/sql"

	"modernc.org/sqlite" // init()에서 "sqlite" 드라이버를 sql.Register로 등록한다
)
```

- **빈 import가 아니라 일반 import** — `modernc.org/sqlite`는 드라이버 등록 외에 `*sqlite.Error` 타입(뒤에서 `errors.As`로 꺼내 씁니다)도 제공하므로 이름을 붙여 import합니다.
- **드라이버 이름** — `sql.Open("sqlite", ...)`. `"sqlite3"`는 `mattn/go-sqlite3`의 이름입니다. 둘을 섞으면 `unknown driver` 오류가 납니다.

## 2. 연결과 DSN — `_pragma`로 연결마다 설정하기

SQLite의 설정(저널 모드, 외래키, busy timeout)은 대부분 **연결 단위**로 적용됩니다. `database/sql`의 커넥션 풀은 연결을 여러 개 만들고 재사용하므로, 풀을 열 때 만드는 모든 연결에 같은 설정이 들어가야 합니다. `modernc.org/sqlite`는 DSN의 `_pragma=이름(값)` 파라미터를 **연결을 열 때마다** 실행해 줍니다.

```go
// dsn은 파일 경로를 SQLite 연결 문자열로 만든다.
// _pragma로 연결마다 적용할 PRAGMA를, _txlock=immediate로 쓰기 트랜잭션의 BEGIN 방식을 정한다.
func dsn(path string) string {
	return "file:" + path +
		"?_pragma=busy_timeout(5000)" +
		"&_pragma=journal_mode(WAL)" +
		"&_pragma=synchronous(NORMAL)" +
		"&_pragma=foreign_keys(1)" +
		"&_txlock=immediate"
}

// Open은 SQLite 파일을 열고 스키마를 최신 버전으로 맞춘다.
func Open(path string) (*Store, error) {
	db, err := sql.Open("sqlite", dsn(path))
	if err != nil {
		return nil, err
	}
	s := newStore(db)
	if err := s.Migrate(context.Background()); err != nil {
		db.Close()
		return nil, err
	}
	return s, nil
}

func newStore(db *sql.DB) *Store {
	// SQLite는 한 번에 한 쓰기 트랜잭션만 허용한다. 커넥션을 1개로 묶으면
	// "database is locked"를 피하고 :memory: DB도 커넥션이 바뀌며 사라지지 않는다.
	db.SetMaxOpenConns(1)
	db.SetMaxIdleConns(1)
	db.SetConnMaxLifetime(0)
	return &Store{db: db}
}
```

`cmd/dbcheck`로 연결에 실제로 적용된 값을 확인해 봅니다.

```bash
go run ./cmd/dbcheck
```

```text
sqlite_version = 3.54.1
journal_mode  = wal
foreign_keys  = 1
busy_timeout  = 5000
synchronous   = 1
user_version  = 1
tables        = [todo_events todos]
reopen user_version = 1
```

- **`sql.Open`은 연결하지 않는다** — `sql.Open`은 풀 설정만 만들고 실제 연결은 첫 쿼리(또는 `PingContext`) 때 엽니다. 파일 경로·권한 오류를 시작 시점에 잡으려면 `db.PingContext(ctx)`를 한 번 불러 보세요. 이 예제는 바로 뒤 `Migrate`가 쿼리를 실행하므로 첫 연결 오류가 거기서 드러납니다.
- **`_pragma=journal_mode(WAL)`** — WAL 모드에서는 읽기와 쓰기가 서로를 막지 않습니다. 파일 DB에서 동시 읽기가 좋아지고, 파일 옆에 `todo.db-wal`·`todo.db-shm` 파일이 생깁니다.
- **`_pragma=busy_timeout(5000)`** — 다른 연결이 쓰기 잠금을 쥐고 있으면 최대 5000ms까지 기다립니다. 바로 `SQLITE_BUSY`로 실패하지 않게 하는 첫 번째 방어입니다.
- **`_pragma=foreign_keys(1)`** — SQLite의 외래키 제약은 연결마다 기본 꺼짐입니다. `REFERENCES todos(id) ON DELETE CASCADE`를 쓰려면 연결마다 켜야 합니다.
- **`_pragma=synchronous(NORMAL)`** — WAL의 권장 동기화 수준입니다. 출력의 `synchronous = 1`이 NORMAL(0=OFF, 1=NORMAL, 2=FULL)입니다.
- **`_txlock=immediate`** — 트랜잭션을 시작할 때 기본 `BEGIN`(deferred) 대신 `BEGIN IMMEDIATE`를 실행해, 쓰기 잠금을 트랜잭션 시작 시점에 잡습니다. "읽다가 쓰기로 바꾸는 순간 잠금 승격에 실패해 `SQLITE_BUSY`가 나는" 상황을 줄여 줍니다.
- **`SetMaxOpenConns(1)`** — SQLite는 한 번에 하나의 쓰기 트랜잭션만 허용합니다. 커넥션을 하나로 묶으면 쓰기 요청이 풀 안에서 자연스럽게 줄을 서고, `:memory:` DB가 테스트 중에 사라지지 않습니다. 풀에 커넥션이 하나뿐이라 읽기 요청도 같은 커넥션을 기다리지만, 요청당 쿼리가 짧으면 대부분 문제없이 처리됩니다. 읽기 동시성이 꼭 필요하면 WAL을 유지한 채 읽기 전용 풀(`mode=ro` 등)을 따로 두는 방법을 고려하세요.

## 3. 스키마와 마이그레이션 — `PRAGMA user_version`

Go 생태계는 마이그레이션 도구가 많지만(goose, golang-migrate 등), 작은 앱에서는 표준 라이브러리만으로 충분합니다. SQLite는 파일마다 `PRAGMA user_version`이라는 정수 하나를 남겨 둘 수 있어서, 이것을 스키마 버전으로 씁니다.

```go
const schemaVersion = 1

// migrationV1은 스키마 v1을 만드는 문장들이다.
var migrationV1 = []string{
	`CREATE TABLE IF NOT EXISTS todos (
		id         INTEGER PRIMARY KEY AUTOINCREMENT,
		title      TEXT    NOT NULL UNIQUE CHECK (length(trim(title)) > 0),
		done       INTEGER NOT NULL DEFAULT 0 CHECK (done IN (0, 1)),
		created_at TEXT    NOT NULL DEFAULT (datetime('now')),
		done_at    TEXT
	)`,
	`CREATE INDEX IF NOT EXISTS idx_todos_done ON todos (done)`,
	`CREATE TABLE IF NOT EXISTS todo_events (
		id      INTEGER PRIMARY KEY AUTOINCREMENT,
		todo_id INTEGER NOT NULL REFERENCES todos (id) ON DELETE CASCADE,
		action  TEXT    NOT NULL CHECK (action IN ('add', 'complete', 'delete')),
		at      TEXT    NOT NULL DEFAULT (datetime('now'))
	)`,
}

// Migrate는 PRAGMA user_version을 기준으로 아직 적용하지 않은 스키마를 적용한다.
func (s *Store) Migrate(ctx context.Context) error {
	var version int
	if err := s.db.QueryRowContext(ctx, "PRAGMA user_version").Scan(&version); err != nil {
		return err
	}
	if version >= schemaVersion {
		return nil
	}

	tx, err := s.db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer tx.Rollback()

	for _, stmt := range migrationV1 {
		if _, err := tx.ExecContext(ctx, stmt); err != nil {
			return err
		}
	}
	if _, err := tx.ExecContext(ctx, fmt.Sprintf("PRAGMA user_version = %d", schemaVersion)); err != nil {
		return err
	}
	return tx.Commit()
}
```

`dbcheck` 실행 결과의 뒷부분입니다.

```text
user_version  = 1
tables        = [todo_events todos]
reopen user_version = 1
```

- **`PRAGMA user_version` 읽기/쓰기** — 값을 읽을 때는 `QueryRowContext(...).Scan(&version)`, 쓸 때는 `ExecContext(ctx, "PRAGMA user_version = 1")`입니다. 바인딩 파라미터는 쓸 수 없어서 `fmt.Sprintf`로 정수를 끼워 넣습니다(정수 상수만 넣습니다).
- **마이그레이션도 트랜잭션으로** — 테이블 생성과 버전 갱신을 한 트랜잭션에 묶으면 중간에 실패했을 때 버전만 올라가는 어긋남이 없습니다. DDL도 SQLite에서는 트랜잭션 안에서 롤백됩니다.
- **두 번째 `Open`은 아무것도 하지 않는다** — `dbcheck`는 같은 파일을 두 번 열어 `reopen user_version = 1`을 확인합니다. `version >= schemaVersion`이면 바로 반환하므로, 시작 때마다 `Open`을 불러도 안전합니다.
- **스키마를 바꿀 때** — `schemaVersion`을 2로 올리고 `migrationV2` 문장을 새로 추가한 뒤, `if version < 2 { ... }` 분기를 만드는 식으로 버전별 단계를 이어 갑니다. 이미 배포된 버전의 문장은 고치지 않습니다.
- **스키마 설계** — `title`에 `UNIQUE`(중복 제목 금지)와 `CHECK (length(trim(title)) > 0)`(공백만 있는 제목 금지), `done`에 `CHECK (done IN (0, 1))`(불리언을 0/1로 강제)을 걸었습니다. DB 제약은 애플리케이션 검증이 빠져나간 경로까지 막아 주는 마지막 방어선입니다.

## 4. INSERT와 `RETURNING` — `QueryRowContext(...).Scan(...)`

`database/sql`에는 ORM처럼 구조체를 자동 매핑해 주는 기능이 없습니다. `Scan`에 필드 포인터를 순서대로 넘겨 직접 채웁니다. SQLite 3.35부터 `INSERT`·`UPDATE`에도 `RETURNING`을 붙일 수 있어서, 저장한 행을 한 번에 돌려받을 수 있습니다.

```go
// Todo는 todos 테이블 한 행이다. done_at은 NULL일 수 있어 *string으로 받는다.
type Todo struct {
	ID        int64   `json:"id"`
	Title     string  `json:"title"`
	Done      bool    `json:"done"`
	CreatedAt string  `json:"created_at"`
	DoneAt    *string `json:"done_at,omitempty"`
}

// todoColumns는 모든 조회에서 쓰는 컬럼 목록이다.
const todoColumns = `id, title, done, created_at, done_at`

type rowScanner interface {
	Scan(dest ...any) error
}

func scanTodo(row rowScanner) (Todo, error) {
	var t Todo
	err := row.Scan(&t.ID, &t.Title, &t.Done, &t.CreatedAt, &t.DoneAt)
	return t, err
}

// Add는 할 일을 추가하고 INSERT ... RETURNING으로 저장된 행을 돌려준다.
func (s *Store) Add(ctx context.Context, title string) (Todo, error) {
	title = strings.TrimSpace(title)
	if title == "" {
		return Todo{}, ErrEmptyTitle
	}
	row := s.db.QueryRowContext(ctx,
		`INSERT INTO todos (title) VALUES (?) RETURNING `+todoColumns, title)
	t, err := scanTodo(row)
	if isUniqueViolation(err) {
		return Todo{}, fmt.Errorf("%w: %s", ErrDuplicate, title)
	}
	if err != nil {
		return Todo{}, err
	}
	return t, nil
}
```

`cmd/sqlbasics`의 앞부분 실행 결과입니다.

```bash
go run ./cmd/sqlbasics
```

```text
1) Add — QueryRowContext로 INSERT ... RETURNING
   id=1 title="우유 사기" done=false created_at="2026-12-29 23:26:26" done_at=<nil>
   id=2 title="Rust 복습" done=false created_at="2026-12-29 23:26:26" done_at=<nil>
   id=3 title="Go 복습" done=false created_at="2026-12-29 23:26:26" done_at=<nil>

2) 제약 위반 — errors.As로 *sqlite.Error를 꺼내 코드 확인
   UNIQUE 위반: isUniqueCode=true code=2067
   CHECK 위반:  isCheckCode=true code=275 msg="constraint failed: CHECK constraint failed: length(trim(title)) > 0 (275)"

3) 도메인 오류로 변환된 결과
   Add 중복: errors.Is(err, store.ErrDuplicate)=true err="duplicate title: 우유 사기"
   Add 빈 제목: errors.Is(err, store.ErrEmptyTitle)=true err="title is required"
```

- **`QueryRowContext`** 는 결과가 최대 한 행일 때 씁니다. `Scan`이 그 한 행을 필드에 채우고, 행이 없으면 `sql.ErrNoRows`를 돌려줍니다. `INSERT ... RETURNING`은 항상 한 행을 돌려주므로 `QueryRowContext`가 맞습니다.
- **`done` 컬럼을 `bool`로** — SQLite에는 불리언 타입이 없고 `INTEGER` 0/1로 저장됩니다. `database/sql`이 `int64`를 `bool`로 변환해 주므로 `&t.Done`으로 바로 받을 수 있습니다.
- **NULL 가능 컬럼은 `*string`** — `done_at`은 완료 전에는 NULL입니다. `&t.DoneAt`(타입 `**string`)을 `Scan`에 넘기면 NULL일 때 `nil`, 값이 있으면 문자열 포인터가 됩니다. JSON 태그는 `omitempty`라서 완료 전에는 필드가 아예 빠집니다.
- **`rowScanner` 인터페이스** — `*sql.Row`와 `*sql.Rows` 모두 `Scan(dest ...any) error`를 가지므로, 작은 인터페이스로 묶어 두면 한 행(`scanTodo(row)`)과 여러 행(`scanTodo(rows)`)이 같은 함수를 씁니다.
- **`fmt.Errorf("%w: %s", ErrDuplicate, title)`** — #3에서 배운 `%w` 래핑입니다. 호출자는 `errors.Is(err, store.ErrDuplicate)`로 판별하고, 로그에는 맥락(`duplicate title: 우유 사기`)이 남습니다.

## 5. 조회와 집계 — `QueryContext`·`rows.Next()`·`rows.Err()`

여러 행을 읽을 때는 `QueryContext` → `rows.Next()` 반복 → `rows.Close()` → `rows.Err()` 순서를 지킵니다. `defer rows.Close()`를 빼먹으면 커넥션이 반납되지 않아 요청이 쌓이다 멈출 수 있습니다.

```go
// List는 필터에 맞는 할 일을 id 순으로 돌려준다.
func (s *Store) List(ctx context.Context, f Filter) ([]Todo, error) {
	q := `SELECT ` + todoColumns + ` FROM todos`
	switch f {
	case FilterOpen:
		q += ` WHERE done = 0`
	case FilterDone:
		q += ` WHERE done = 1`
	}
	q += ` ORDER BY id`

	rows, err := s.db.QueryContext(ctx, q)
	if err != nil {
		return nil, err
	}
	defer rows.Close()

	todos := []Todo{} // nil 슬라이스 대신 빈 배열: JSON에서 null이 아니라 []로 나간다
	for rows.Next() {
		t, err := scanTodo(rows)
		if err != nil {
			return nil, err
		}
		todos = append(todos, t)
	}
	return todos, rows.Err() // 반복이 끝난 뒤 에러를 반드시 확인한다
}

// Stats는 전체·진행·완료 개수를 한 번의 집계 쿼리로 센다.
func (s *Store) Stats(ctx context.Context) (Stats, error) {
	var st Stats
	err := s.db.QueryRowContext(ctx,
		`SELECT COUNT(*), COALESCE(SUM(done), 0) FROM todos`).Scan(&st.Total, &st.Done)
	st.Open = st.Total - st.Done
	return st, err
}
```

`cmd/sqlbasics` 실행 결과의 목록·집계 부분입니다. (앞에서 #2를 완료 처리한 뒤입니다.)

```text
5) List — rows.Next() / rows.Err(), 필터별 결과
   all  → ["우유 사기" "Rust 복습" "Go 복습"]
   open → ["우유 사기" "Go 복습"]
   done → ["Rust 복습"]

6) Stats — COUNT(*)와 SUM(done)
   {Total:3 Open:2 Done:1}
```

- **`rows.Err()`를 꼭 확인** — `rows.Next()`가 `false`로 끝났을 때 "정상 종료"인지 "반복 도중 오류"인지 구분하는 유일한 방법이 `rows.Err()`입니다. 반복문이 끝난 뒤 `return todos, rows.Err()`로 함께 돌려줍니다.
- **빈 결과는 `[]Todo{}`** — `var todos []Todo`(nil 슬라이스)로 두면 `json.Marshal`이 `null`을 내보내서, API 클라이언트가 `[]`를 기대하면 깨집니다. `make`나 `[]Todo{}`로 시작하면 빈 배열 `[]`가 나갑니다.
- **`QueryRowContext`로 튜플 받기** — 집계처럼 결과가 한 행이면 `Scan(&st.Total, &st.Done)`처럼 두 값을 한 번에 받습니다. `SUM(done)`은 행이 없을 때 NULL이라 `COALESCE(..., 0)`으로 0을 보정합니다.
- **필터별 SQL을 고정** — `WHERE done = 0` / `WHERE done = 1` 문자열을 나눠 두면 인덱스(`idx_todos_done`)를 타는지 `EXPLAIN QUERY PLAN`으로 확인하기 쉽고, 바인딩 실수도 줄어듭니다. 조건이 여러 개로 늘면 `WHERE 1=1` 같은 트릭 대신 조건 목록과 인자 목록을 따로 모아 `strings.Join`으로 붙이는 방식을 씁니다.
- **`context` 전달** — 모든 함수가 첫 인자로 `ctx`를 받고 `QueryContext`·`ExecContext`·`QueryRowContext`에 그대로 넘깁니다. HTTP 핸들러에서는 `r.Context()`를 넘기므로 클라이언트가 연결을 끊으면 실행 중인 쿼리도 함께 취소됩니다(#4의 context 전파가 여기서 빛을 봅니다).

## 6. UPDATE와 DELETE — `sql.ErrNoRows`와 `RowsAffected`

완료 처리도 `UPDATE ... RETURNING`으로 바뀐 행을 받습니다. 없는 id면 `Scan`이 `sql.ErrNoRows`를 돌려주므로 `errors.Is`로 판별해 도메인 오류(`ErrNotFound`)로 바꿉니다. 삭제는 `ExecContext`가 돌려주는 `sql.Result`의 `RowsAffected()`로 "정말 지워진 행이 있었는지"를 봅니다.

```go
// Complete는 id의 할 일을 완료 처리한다. 없으면 ErrNotFound.
func (s *Store) Complete(ctx context.Context, id int64) (Todo, error) {
	row := s.db.QueryRowContext(ctx,
		`UPDATE todos SET done = 1, done_at = datetime('now') WHERE id = ? RETURNING `+todoColumns, id)
	t, err := scanTodo(row)
	if errors.Is(err, sql.ErrNoRows) {
		return Todo{}, ErrNotFound
	}
	if err != nil {
		return Todo{}, err
	}
	return t, nil
}

// Delete는 id의 할 일을 지운다. 실제로 지운 행이 없으면(0행) ErrNotFound.
func (s *Store) Delete(ctx context.Context, id int64) error {
	res, err := s.db.ExecContext(ctx, `DELETE FROM todos WHERE id = ?`, id)
	if err != nil {
		return err
	}
	n, err := res.RowsAffected()
	if err != nil {
		return err
	}
	if n == 0 {
		return ErrNotFound
	}
	return nil
}
```

`cmd/sqlbasics` 실행 결과의 해당 부분입니다.

```text
4) Complete — UPDATE ... RETURNING, 없는 id는 sql.ErrNoRows
   Complete(2): id=2 title="Rust 복습" done=true done_at=2026-12-29 23:26:26
   Complete(99): errors.Is(err, store.ErrNotFound)=true err="todo not found"

7) Delete — ExecContext의 RowsAffected
   Delete(1): 삭제 성공 (RowsAffected = 1)
   Delete(1) 다시: err="todo not found" (errors.Is ErrNotFound=true)
```

- **`sql.ErrNoRows`는 감싸지 말고 `errors.Is`로** — `QueryRowContext.Scan`이 돌려주는 오류는 정확히 `sql.ErrNoRows`입니다. `err == sql.ErrNoRows`보다 `errors.Is(err, sql.ErrNoRows)`가 안전합니다(드라이버가 감쌀 수 있음).
- **`RowsAffected()`는 `(int64, error)`** — 두 번째 반환값도 확인해야 합니다. 일부 드라이버는 지원하지 않을 수 있어 오류를 돌려줍니다.
- **`datetime('now')`은 UTC** — SQLite의 `datetime('now')`은 UTC 기준 `YYYY-MM-DD HH:MM:SS` 문자열입니다. 출력의 `2026-12-29 23:26:26`이 UTC 값이고, 한국 시간(다음 날 08:26)과는 9시간 차이가 납니다. 로컬 시간이 필요하면 `datetime('now', 'localtime')`을 쓰거나 Go에서 `time.Now().UTC().Format("2006-01-02 15:04:05")`으로 만들어 바인딩하는 편이 시간대를 명시적으로 만들 수 있습니다.
- **완료된 항목을 다시 완료하면** — `WHERE id = ?`만 걸었으므로 `done_at`이 현재 시각으로 덮입니다. "이미 완료면 그대로 두기"는 `SET done = 1, done_at = COALESCE(done_at, datetime('now'))`처럼 조건부 갱신으로 바꾸면 됩니다.

## 7. 트랜잭션 — `BeginTx`와 `defer tx.Rollback()`

"할 일을 완료 처리하면서 이벤트 로그에 한 줄 남긴다"처럼 두 문장이 모두 성공하거나 모두 실패해야 하는 작업은 트랜잭션으로 묶습니다. `database/sql`의 정석 패턴은 **`BeginTx` 직후 `defer tx.Rollback()`을 걸어 두고, 마지막에 `Commit`** 하는 것입니다. 이미 커밋된 트랜잭션에 `Rollback`을 부르면 `sql.ErrTxDone`만 돌려주고 아무 일도 하지 않으므로 안전합니다.

```go
// CompleteWithEvent는 완료 처리와 이벤트 기록을 한 트랜잭션으로 묶는다.
// 두 번째 INSERT가 실패하면 defer tx.Rollback()이 앞의 UPDATE까지 되돌린다.
func (s *Store) CompleteWithEvent(ctx context.Context, id int64, action string) (Todo, error) {
	tx, err := s.db.BeginTx(ctx, nil)
	if err != nil {
		return Todo{}, err
	}
	defer tx.Rollback() // Commit이 끝난 뒤 부르면 sql.ErrTxDone이라 아무 일도 하지 않는다

	row := tx.QueryRowContext(ctx,
		`UPDATE todos SET done = 1, done_at = datetime('now') WHERE id = ? RETURNING `+todoColumns, id)
	t, err := scanTodo(row)
	if errors.Is(err, sql.ErrNoRows) {
		return Todo{}, ErrNotFound
	}
	if err != nil {
		return Todo{}, err
	}

	// action이 'add'·'complete'·'delete'가 아니면 CHECK 제약에 걸려 에러가 난다.
	if _, err := tx.ExecContext(ctx,
		`INSERT INTO todo_events (todo_id, action) VALUES (?, ?)`, id, action); err != nil {
		return Todo{}, err
	}

	if err := tx.Commit(); err != nil {
		return Todo{}, err
	}
	return t, nil
}
```

`cmd/txdemo`를 실행한 결과입니다.

```bash
go run ./cmd/txdemo
```

```text
시작: 할 일 2개 (#1, #2), 이벤트 0건

1) CompleteWithEvent(#1, "bogus") — 두 번째 INSERT가 실패
   오류: constraint failed: CHECK constraint failed: action IN ('add', 'complete', 'delete') (275)
   진행 중: ["우유 사기" "Rust 복습"]
   완료:   []
   이벤트: 0건 → UPDATE까지 롤백됐다

2) CompleteWithEvent(#1, "complete") — 정상 커밋
   완료: #1 우유 사기 (done=true)
   완료 목록: ["우유 사기"]
   이벤트: 1건

3) 직접 BeginTx → UPDATE → Rollback
   Rollback 뒤 제목: "Rust 복습"

4) todo_events
   id=1 todo_id=1 action="complete"
```

- **`defer tx.Rollback()`이 핵심** — 중간의 어떤 `return`·`err != nil` 경로에서도 `Rollback`이 불립니다. 1번에서 이벤트 INSERT가 CHECK 제약으로 실패하자 `UPDATE`까지 되돌아가 진행 중 목록에 #1이 그대로 있고, 이벤트는 0건입니다.
- **명시적 `Rollback()`** — 실패가 아니라 "의도적으로 취소"할 때는 3번처럼 `tx.Rollback()`을 직접 부르고 반환값을 확인합니다. 롤백 뒤 제목이 `Rust 복습`으로 남아 있는 것을 확인했습니다.
- **`tx`의 메서드** — 트랜잭션 안에서는 `s.db`가 아니라 `tx.QueryRowContext`·`tx.ExecContext`를 써야 합니다. `s.db`를 그대로 쓰면 트랜잭션 밖(다른 커넥션)에서 실행되어 롤백되지 않습니다.
- **`_txlock=immediate`** — DSN에 걸어 둔 덕분에 `BeginTx`가 `BEGIN IMMEDIATE`로 시작해 쓰기 잠금을 먼저 잡습니다. 2절에서 설명한 잠금 승격 교착을 줄이는 설정이 트랜잭션 코드에 그대로 적용됩니다.
- **트랜잭션은 짧게** — SQLite는 쓰기 잠금을 한 번에 하나만 허용합니다. 트랜잭션 안에서 HTTP 호출이나 오래 걸리는 계산을 하지 말고, "읽기 → 계산 → 쓰기"는 계산을 끝낸 뒤 트랜잭션을 여세요.
- **격리 수준** — `BeginTx(ctx, nil)`은 드라이버 기본값을 씁니다. SQLite는 트랜잭션 단위로 직렬화되므로 별도 격리 수준 옵션을 줄 일이 거의 없습니다.

## 8. 제약 오류 판별과 HTTP 상태 코드 매핑

`database/sql`의 오류는 `error` 인터페이스뿐이라 제약 종류를 알려면 드라이버가 돌려주는 구체 타입을 꺼내야 합니다. `modernc.org/sqlite`는 `*sqlite.Error`를 돌려주고, `Code()`가 SQLite 결과 코드를 줍니다. `errors.As`로 꺼내 UNIQUE(`2067`)·CHECK(`275`) 같은 코드를 확인할 수 있습니다.

```go
// isUniqueViolation은 UNIQUE 제약 위반인지 SQLite 결과 코드로 판별한다.
func isUniqueViolation(err error) bool {
	var se *sqlite.Error
	return errors.As(err, &se) && se.Code() == sqlite3.SQLITE_CONSTRAINT_UNIQUE
}
```

`cmd/sqlbasics`에서 원시 오류를 직접 들여다본 결과입니다.

```text
2) 제약 위반 — errors.As로 *sqlite.Error를 꺼내 코드 확인
   UNIQUE 위반: isUniqueCode=true code=2067
   CHECK 위반:  isCheckCode=true code=275 msg="constraint failed: CHECK constraint failed: length(trim(title)) > 0 (275)"

3) 도메인 오류로 변환된 결과
   Add 중복: errors.Is(err, store.ErrDuplicate)=true err="duplicate title: 우유 사기"
   Add 빈 제목: errors.Is(err, store.ErrEmptyTitle)=true err="title is required"
```

- **`*sqlite.Error`와 코드 상수** — `modernc.org/sqlite`의 `Error.Code()`가 결과 코드이고, 상수는 `modernc.org/sqlite/lib` 패키지(`import sqlite3 "modernc.org/sqlite/lib"`)에 `SQLITE_CONSTRAINT_UNIQUE`(2067), `SQLITE_CONSTRAINT_CHECK`(275) 같은 이름으로 있습니다. 숫자를 코드에 직접 쓰지 말고 상수 이름으로 비교하세요.
- **`errors.As`의 대상은 포인터의 포인터** — `var se *sqlite.Error; errors.As(err, &se)` 형태입니다. `err`이 어디선가 `%w`로 감싸져 있어도 안쪽의 `*sqlite.Error`를 찾아냅니다.
- **드라이버를 바꾸면 이 함수만 바꾼다** — `mattn/go-sqlite3`는 `sqlite3.Error`에 `ExtendedCode`가 있습니다. 제약 판별을 `isUniqueViolation` 한 함수에 가둬 두면 나머지 코드는 드라이버에 독립적으로 남습니다.
- **도메인 오류 → HTTP 상태 코드** — 핸들러는 `writeError` 한 곳에서 매핑합니다.

```go
// writeError는 도메인 오류를 HTTP 상태 코드로 옮긴다.
func writeError(w http.ResponseWriter, err error) {
	status := http.StatusInternalServerError
	switch {
	case errors.Is(err, store.ErrEmptyTitle):
		status = http.StatusBadRequest
	case errors.Is(err, store.ErrDuplicate):
		status = http.StatusConflict
	case errors.Is(err, store.ErrNotFound):
		status = http.StatusNotFound
	}
	writeJSON(w, status, map[string]string{"error": err.Error()})
}
```

<div class="table-wrap" markdown="1">

| 오류 | 원인 | HTTP 상태 |
| --- | --- | --- |
| `store.ErrEmptyTitle` | 제목이 비었거나 공백만 있음 | `400 Bad Request` |
| `store.ErrDuplicate` | UNIQUE 제약(`title`) 위반 | `409 Conflict` |
| `store.ErrNotFound` | 없는 id 완료·삭제(`sql.ErrNoRows`·0행) | `404 Not Found` |
| 그 외 `error` | DB 손상·잠금 시간 초과 등 | `500 Internal Server Error` |

</div>

`TodoError` 같은 변환 계층 없이도 `%w` 래핑과 `errors.Is`만으로 상태 코드를 결정할 수 있습니다. 원시 DB 오류는 500으로만 나가고, 응답 본문에는 `err.Error()`가 그대로 들어가니 운영에서는 500 응답에 내부 오류 원문을 그대로 노출하지 않도록 로그에만 남기는 것이 좋습니다.

## 9. HTTP API 업그레이드 — 핸들러와 전체 동작

#2의 세 경로에 필터 목록, 삭제, 통계를 더했습니다. 핸들러는 얇게 유지하고 모든 DB 작업을 `store`에 맡깁니다. 요청마다 `r.Context()`를 그대로 넘기는 점이 #2와 달라진 부분입니다.

<div class="table-wrap" markdown="1">

| 메서드 · 경로 | 요청 본문 | 응답 |
| --- | --- | --- |
| `GET /todos?status=open\|done` | 없음 | `200`, Todo 배열(기본 전체) |
| `POST /todos` | `{"title":"할 일"}` | `201`, 생성된 Todo / `400`·`409` 오류 |
| `POST /todos/{id}/done` | 없음 | `200`, 완료된 Todo / `404` 오류 |
| `DELETE /todos/{id}` | 없음 | `204`, 본문 없음 / `404` 오류 |
| `GET /stats` | 없음 | `200`, `{"total":..,"open":..,"done":..}` |

</div>

`main.go`의 라우팅 부분입니다.

```go
func newMux(st *store.Store) *http.ServeMux {
	mux := http.NewServeMux()

	// GET /todos?status=open|done
	mux.HandleFunc("GET /todos", func(w http.ResponseWriter, r *http.Request) {
		filter := store.Filter(r.URL.Query().Get("status"))
		switch filter {
		case store.FilterOpen, store.FilterDone:
		default:
			filter = store.FilterAll
		}
		todos, err := st.List(r.Context(), filter)
		if err != nil {
			writeError(w, err)
			return
		}
		writeJSON(w, http.StatusOK, todos)
	})

	// POST /todos  {"title":"할 일"}
	mux.HandleFunc("POST /todos", func(w http.ResponseWriter, r *http.Request) {
		var in struct {
			Title string `json:"title"`
		}
		body := http.MaxBytesReader(w, r.Body, 1<<20) // 본문 최대 1MB
		if err := json.NewDecoder(body).Decode(&in); err != nil {
			writeJSON(w, http.StatusBadRequest, map[string]string{"error": "invalid JSON"})
			return
		}
		t, err := st.Add(r.Context(), in.Title)
		if err != nil {
			writeError(w, err)
			return
		}
		writeJSON(w, http.StatusCreated, t)
	})

	// POST /todos/{id}/done
	mux.HandleFunc("POST /todos/{id}/done", func(w http.ResponseWriter, r *http.Request) {
		id, err := strconv.ParseInt(r.PathValue("id"), 10, 64)
		if err != nil {
			writeJSON(w, http.StatusBadRequest, map[string]string{"error": "invalid id"})
			return
		}
		t, err := st.Complete(r.Context(), id)
		if err != nil {
			writeError(w, err)
			return
		}
		writeJSON(w, http.StatusOK, t)
	})

	// DELETE /todos/{id}
	mux.HandleFunc("DELETE /todos/{id}", func(w http.ResponseWriter, r *http.Request) {
		id, err := strconv.ParseInt(r.PathValue("id"), 10, 64)
		if err != nil {
			writeJSON(w, http.StatusBadRequest, map[string]string{"error": "invalid id"})
			return
		}
		if err := st.Delete(r.Context(), id); err != nil {
			writeError(w, err)
			return
		}
		w.WriteHeader(http.StatusNoContent)
	})

	// GET /stats
	mux.HandleFunc("GET /stats", func(w http.ResponseWriter, r *http.Request) {
		s, err := st.Stats(r.Context())
		if err != nil {
			writeError(w, err)
			return
		}
		writeJSON(w, http.StatusOK, s)
	})

	return mux
}

func main() {
	dbPath := os.Getenv("TODO_DB")
	if dbPath == "" {
		dbPath = "todo.db"
	}
	addr := os.Getenv("ADDR")
	if addr == "" {
		addr = ":8080"
	}

	st, err := store.Open(dbPath)
	if err != nil {
		log.Fatal(err)
	}
	defer st.Close()

	log.Printf("Todo API (SQLite %s) listening on %s", dbPath, addr)
	if err := http.ListenAndServe(addr, newMux(st)); err != nil {
		log.Fatal(err)
	}
}
```

서버를 띄우고 요청을 보내 봅니다.

```bash
TODO_DB=demo.db ADDR=127.0.0.1:8080 go run .
```

```text
2026/12/30 08:33:53 Todo API (SQLite demo.db) listening on 127.0.0.1:8080
```

다른 터미널에서 순서대로 요청을 보냈습니다.

```bash
B=http://127.0.0.1:8080
curl -s $B/todos
curl -s -X POST $B/todos -H 'Content-Type: application/json' -d '{"title":"우유 사기"}'
curl -s -X POST $B/todos -H 'Content-Type: application/json' -d '{"title":"Rust 복습"}'
curl -s -X POST $B/todos -H 'Content-Type: application/json' -d '{"title":"Go 복습"}'
curl -s $B/todos
curl -s -X POST $B/todos/1/done
curl -s "$B/todos?status=open"
curl -s $B/stats
```

```text
[]
{"id":1,"title":"우유 사기","done":false,"created_at":"2026-12-29 23:33:53"}
{"id":2,"title":"Rust 복습","done":false,"created_at":"2026-12-29 23:33:53"}
{"id":3,"title":"Go 복습","done":false,"created_at":"2026-12-29 23:33:53"}
[{"id":1,"title":"우유 사기","done":false,"created_at":"2026-12-29 23:33:53"},{"id":2,"title":"Rust 복습","done":false,"created_at":"2026-12-29 23:33:53"},{"id":3,"title":"Go 복습","done":false,"created_at":"2026-12-29 23:33:53"}]
{"id":1,"title":"우유 사기","done":true,"created_at":"2026-12-29 23:33:53","done_at":"2026-12-29 23:33:53"}
[{"id":2,"title":"Rust 복습","done":false,"created_at":"2026-12-29 23:33:53"},{"id":3,"title":"Go 복습","done":false,"created_at":"2026-12-29 23:33:53"}]
{"total":3,"open":2,"done":1}
```

잘못된 요청은 상태 코드와 함께 `{"error":"..."}` JSON을 돌려줍니다.

```bash
curl -s -w ' [%{http_code}]\n' -X POST $B/todos -H 'Content-Type: application/json' -d '{"title":"우유 사기"}'
curl -s -w ' [%{http_code}]\n' -X POST $B/todos -H 'Content-Type: application/json' -d '{"title":""}'
curl -s -w ' [%{http_code}]\n' -X POST $B/todos -H 'Content-Type: application/json' -d '{bad'
curl -s -w ' [%{http_code}]\n' -X POST $B/todos/99/done
curl -s -w '[%{http_code}]\n' -X DELETE $B/todos/2
curl -s -w ' [%{http_code}]\n' -X DELETE $B/todos/2
```

```text
{"error":"duplicate title: 우유 사기"} [409]
{"error":"title is required"} [400]
{"error":"invalid JSON"} [400]
{"error":"todo not found"} [404]
[204]
{"error":"todo not found"} [404]
```

서버를 껐다가 같은 DB 파일로 다시 띄워 봅니다. 목록이 그대로 남아 있고, 새 할 일은 `#4`로 이어집니다.

```bash
# 서버 종료 후 같은 TODO_DB로 다시 시작
curl -s $B/todos
curl -s -X POST $B/todos -H 'Content-Type: application/json' -d '{"title":"DB 연동 확인"}'
curl -s $B/stats
```

```text
[{"id":1,"title":"우유 사기","done":true,"created_at":"2026-12-29 23:33:53","done_at":"2026-12-29 23:33:53"},{"id":3,"title":"Go 복습","done":false,"created_at":"2026-12-29 23:33:53"}]
{"id":4,"title":"DB 연동 확인","done":false,"created_at":"2026-12-29 23:33:54"}
{"total":3,"open":2,"done":1}
```

- **`r.Context()`를 그대로 넘긴다** — 모든 핸들러가 `st.List(r.Context(), ...)`처럼 요청 context를 넘깁니다. 클라이언트가 요청을 취소하면 실행 중인 SQLite 쿼리도 `context.Canceled`로 끝납니다.
- **`filter` 기본값** — `status` 쿼리 파라미터가 없거나 `open`·`done`이 아니면 전체(`all`)로 처리합니다. `store.Filter`는 `string` 기반 타입이라 비교가 간단합니다.
- **`strconv.ParseInt(..., 10, 64)`** — id는 `int64`입니다. `Atoi`는 `int`(플랫폼 폭)라 32비트에서 넘칠 수 있어 `ParseInt`로 64비트를 명시했습니다.
- **`DELETE`는 `204 No Content`** — 본문 없이 상태 코드만 돌려줍니다. `writeJSON`을 부르지 않고 `w.WriteHeader(http.StatusNoContent)`로 끝냅니다.
- **`sync.Mutex`가 사라졌다** — #2의 `Store`에 있던 뮤텍스는 이제 필요 없습니다. SQLite가 트랜잭션·잠금으로 직렬화를 해 주고, `SetMaxOpenConns(1)`로 한 커넥션에 요청을 줄 세우기 때문입니다.
- **DB 파일 옆 파일들** — WAL 모드라서 `todo.db-wal`·`todo.db-shm` 파일이 함께 생깁니다. 이 파일들을 지우면 커밋되지 않은 내용이 사라질 수 있으니, 백업은 서버를 멈추거나 SQLite의 `VACUUM INTO`·`.backup` 명령을 쓰세요.

## 10. 테스트 — `:memory:` DB와 `httptest`

테스트는 실제 파일을 쓰지 않고 `file::memory:` DSN으로 메모리 DB를 엽니다. `OpenMemory()`가 `Open`과 같은 `Migrate`를 부르므로 스키마도 동일합니다.

```go
// OpenMemory는 테스트용 메모리 DB로 연다.
func OpenMemory() (*Store, error) {
	db, err := sql.Open("sqlite", "file::memory:?_pragma=foreign_keys(1)")
	if err != nil {
		return nil, err
	}
	s := newStore(db)
	if err := s.Migrate(context.Background()); err != nil {
		db.Close()
		return nil, err
	}
	return s, nil
}
```

저장소 테스트(`store/store_test.go`) 중 롤백 테스트입니다.

```go
func TestCompleteWithEventRollback(t *testing.T) {
	ctx := context.Background()
	st := newTestStore(t)

	todo, err := st.Add(ctx, "우유 사기")
	if err != nil {
		t.Fatal(err)
	}

	// 'bogus'는 CHECK (action IN (...)) 제약에 걸린다 → INSERT 실패 → tx.Rollback → UPDATE도 취소
	if _, err := st.CompleteWithEvent(ctx, todo.ID, "bogus"); err == nil {
		t.Fatal("want CHECK constraint error, got nil")
	}
	open, _ := st.List(ctx, FilterOpen)
	done, _ := st.List(ctx, FilterDone)
	n, _ := st.EventCount(ctx)
	if len(open) != 1 || len(done) != 0 || n != 0 {
		t.Fatalf("rollback failed: open=%d done=%d events=%d", len(open), len(done), n)
	}

	// 올바른 action이면 둘 다 반영되고 커밋된다
	if _, err := st.CompleteWithEvent(ctx, todo.ID, "complete"); err != nil {
		t.Fatal(err)
	}
	done, _ = st.List(ctx, FilterDone)
	n, _ = st.EventCount(ctx)
	if len(done) != 1 || n != 1 {
		t.Fatalf("commit failed: done=%d events=%d", len(done), n)
	}
}
```

HTTP 테스트(`main_test.go`)는 #2처럼 `httptest.NewServer(newMux(st))`로 테스트 서버를 띄웁니다.

```go
func newTestServer(t *testing.T) *httptest.Server {
	t.Helper()
	st, err := store.OpenMemory()
	if err != nil {
		t.Fatal(err)
	}
	t.Cleanup(func() { st.Close() })
	srv := httptest.NewServer(newMux(st))
	t.Cleanup(srv.Close)
	return srv
}

func TestTodoAPI(t *testing.T) {
	srv := newTestServer(t)

	// 빈 목록은 null이 아니라 []
	resp, body := do(t, http.MethodGet, srv.URL+"/todos", "")
	if resp.StatusCode != http.StatusOK || body != "[]" {
		t.Fatalf("empty list: %d %s", resp.StatusCode, body)
	}

	// 생성 201
	resp, body = do(t, http.MethodPost, srv.URL+"/todos", `{"title":"우유 사기"}`)
	if resp.StatusCode != http.StatusCreated {
		t.Fatalf("create: %d %s", resp.StatusCode, body)
	}
	do(t, http.MethodPost, srv.URL+"/todos", `{"title":"Rust 복습"}`)

	// 중복 제목은 UNIQUE 제약 → 409
	resp, body = do(t, http.MethodPost, srv.URL+"/todos", `{"title":"우유 사기"}`)
	if resp.StatusCode != http.StatusConflict || !strings.Contains(body, "duplicate title") {
		t.Fatalf("duplicate: %d %s", resp.StatusCode, body)
	}
	// (이어서 빈 제목 400, 잘못된 JSON 400, 완료 200/404, 필터 목록, 통계, 삭제 204/404를 검사합니다)
}
```

```bash
go vet ./...
go test -v ./...
```

```text
=== RUN   TestTodoAPI
--- PASS: TestTodoAPI (0.00s)
PASS
ok  	todo-api	0.010s
?   	todo-api/cmd/dbcheck	[no test files]
?   	todo-api/cmd/sqlbasics	[no test files]
?   	todo-api/cmd/txdemo	[no test files]
=== RUN   TestAddListCompleteDelete
--- PASS: TestAddListCompleteDelete (0.00s)
=== RUN   TestDuplicateAndEmptyTitle
--- PASS: TestDuplicateAndEmptyTitle (0.00s)
=== RUN   TestNotFound
--- PASS: TestNotFound (0.00s)
=== RUN   TestCompleteWithEventRollback
--- PASS: TestCompleteWithEventRollback (0.00s)
=== RUN   TestMigrateIsIdempotent
--- PASS: TestMigrateIsIdempotent (0.00s)
PASS
ok  	todo-api/store	0.009s
```

- **`go vet ./...`** — 아무 출력 없이 통과했습니다. 포맷 문자열 불일치나 잠금 복사처럼 런타임 전에 잡을 수 있는 정적 실수를 점검하는 습관은 그대로 유지합니다.
- **`t.Cleanup`** — `OpenMemory()`와 `httptest.NewServer`가 만든 리소스를 테스트가 끝나면 자동으로 닫습니다. `defer`와 달리 헬퍼 함수 안에서 등록해도 테스트 종료 시점에 실행됩니다.
- **`newMux(st)`를 테스트에서 재사용** — `main` 없이 핸들러만 검사하므로 실제 포트를 열지 않고 주입한 저장소의 끝까지 확인할 수 있습니다. 테스트마다 새 메모리 DB를 열어 상태가 섞이지 않습니다.
- **`OpenMemory()`는 `SetMaxOpenConns(1)`이 필수** — `:memory:` DB는 커넥션마다 따로 만들어지므로, 풀에 커넥션이 여러 개면 다른 커넥션에서 빈 DB를 보게 됩니다. `newStore`가 커넥션을 1개로 묶어 주는 덕분에 테스트가 안정적으로 동작합니다.

## 11. 공식 문서 링크

- [database/sql — pkg.go.dev](https://pkg.go.dev/database/sql) — `Open`, `DB.SetMaxOpenConns`, `QueryContext`, `QueryRowContext`, `ExecContext`, `Result.RowsAffected`
- [database/sql — Managing connections](https://go.dev/doc/database/manage-connections) — 커넥션 풀 설정과 `SetConnMaxLifetime` 등
- [database/sql — Querying for data](https://go.dev/doc/database/querying) — `rows.Next`·`rows.Err`·`rows.Close` 패턴
- [database/sql — Executing transactions](https://go.dev/doc/database/execute-transactions) — `BeginTx`·`Commit`·`Rollback` 패턴
- [modernc.org/sqlite — pkg.go.dev](https://pkg.go.dev/modernc.org/sqlite) — DSN의 `_pragma`·`_txlock` 옵션, `*sqlite.Error`
- [modernc.org/sqlite/lib — pkg.go.dev](https://pkg.go.dev/modernc.org/sqlite/lib) — `SQLITE_CONSTRAINT_UNIQUE`(2067) 같은 결과 코드 상수
- [SQLite — PRAGMA](https://www.sqlite.org/pragma.html) — `user_version`, `journal_mode`, `foreign_keys`, `busy_timeout`, `synchronous`
- [SQLite — RETURNING](https://www.sqlite.org/lang_returning.html) — `INSERT`·`UPDATE`·`DELETE`의 `RETURNING` 절(3.35+)
- [SQLite — Write-Ahead Logging](https://www.sqlite.org/wal.html) — WAL 모드의 동시성 특성
- [net/http — httptest](https://pkg.go.dev/net/http/httptest) — `httptest.NewServer`로 핸들러 테스트

다음 편(#6)에서도 이 SQLite 저장소를 바탕으로 한 단계 더 나아간 주제를 이어 갑니다.

## 오늘의 실무 포인트 (인사이트)

1. **연결 설정은 DSN의 `_pragma`에** — SQLite의 `foreign_keys`·`journal_mode`·`busy_timeout`은 연결마다 적용됩니다. 풀을 열 때 DSN에 한 번 적어 두면 새로 열리는 모든 커넥션에 그대로 적용됩니다.
2. **`SetMaxOpenConns(1)`로 쓰기를 직렬화** — SQLite는 한 번에 한 쓰기만 허용합니다. 커넥션 하나로 묶으면 `database is locked`를 줄이고 `:memory:` 테스트도 안전해집니다. 읽기 동시성이 꼭 필요하면 읽기 전용 풀을 따로 둡니다.
3. **스키마 버전은 `PRAGMA user_version`** — 마이그레이션 문장과 버전 갱신을 한 트랜잭션에 묶고, `version >= schemaVersion`이면 바로 반환하는 `Migrate`를 `Open`에서 부릅니다.
4. **`rows.Err()`와 `rows.Close()`를 빠뜨리지 않는다** — 반복이 끝나면 `rows.Err()`로 오류를 확인하고, 빈 목록은 `[]Todo{}`로 시작해 JSON `[]`를 보장합니다.
5. **제약 위반은 `errors.As`로 `*sqlite.Error`의 코드를 보고 도메인 오류(`%w`)로 바꾼다** — UNIQUE는 409, 없는 id(`sql.ErrNoRows`·`RowsAffected()==0`)는 404로 매핑합니다.
6. **트랜잭션은 `BeginTx` → `defer tx.Rollback()` → `Commit`** — 모든 실패 경로에서 자동 롤백되고, 커밋 뒤의 `Rollback`은 아무 일도 하지 않습니다. 트랜잭션 안에서는 반드시 `tx`로 쿼리합니다.

## 자주 묻는 질문 (FAQ)

### Q. `sql.Open`이 성공했는데 존재하지 않는 경로였습니다. 오류가 나지 않는 이유는 무엇인가요?

`sql.Open`은 드라이버 등록과 풀 설정만 확인하고 **실제로 연결하지는 않습니다**. 연결은 첫 쿼리나 `db.PingContext(ctx)`를 호출할 때 열립니다. SQLite는 파일이 없으면 기본으로 새로 만들어 버리므로 경로 오타를 바로 알아채기 어렵습니다. 시작 시점에 `PingContext`로 연결을 확인하거나, 파일이 미리 있어야 한다면 `sqlite`의 `mode=rw` 같은 DSN 옵션으로 "없으면 만들지 않음"을 명시하세요. 이 예제는 `Open` 안에서 `Migrate`가 첫 쿼리를 실행하므로 그 시점에 오류가 납니다.

### Q. `SetMaxOpenConns(1)`로 두면 동시 요청이 느려지지 않나요?

SQLite는 쓰기 트랜잭션을 한 번에 하나만 허용하므로 어차피 쓰기는 직렬화됩니다. 커넥션을 하나로 묶으면 그 대기가 `database/sql`의 풀 안에서 일어날 뿐, 잠금 오류(`SQLITE_BUSY`)로 요청이 실패하는 것보다 낫습니다. WAL 모드에서는 읽기가 쓰기와 병렬로 진행되므로, 읽기가 아주 많은 서비스라면 `SetMaxOpenConns(1)`인 쓰기용 풀과 읽기 전용 풀(예: `mode=ro` DSN)을 나누는 방법을 고려하세요. 쿼리 하나가 오래 걸리면 그 시간만큼 다른 요청이 줄을 서므로, 쿼리와 트랜잭션을 짧게 유지하는 것이 무엇보다 중요합니다.

### Q. "database is locked"(`SQLITE_BUSY`) 오류가 납니다. 어떻게 해야 하나요?

먼저 DSN에 `_pragma=busy_timeout(5000)`과 `_pragma=journal_mode(WAL)`이 들어 있는지 확인하세요. 그래도 난다면 트랜잭션 안에서 오래 걸리는 작업(HTTP 호출, 긴 계산, 큰 파일 쓰기)을 하지 않고 **트랜잭션을 짧게** 유지해야 합니다. `_txlock=immediate`를 쓰면 `BeginTx` 시점에 쓰기 잠금을 먼저 잡아, 읽다가 쓰기로 바꾸는 순간의 잠금 승격 실패를 줄일 수 있습니다. 마지막으로 같은 파일에 두 프로세스(서버 두 개)가 쓰고 있다면 한 곳으로 모으거나, 각 프로세스가 모두 `busy_timeout`을 가지고 있는지 확인하세요.
