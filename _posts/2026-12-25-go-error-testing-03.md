---
layout: post
title: "[Go 실전 #3] 에러 래핑(%w·errors.Is)과 테이블 기반 테스트·벤치마크"
description: "[Go 실전 #3] Go의 error를 값으로 다루는 에러 설계 가이드. fmt.Errorf의 %w로 원인을 연결하고 errors.Is·errors.As로 판별하는 법, t.Run 테이블 기반 테스트, Benchmark*·b.Loop() 벤치마크를 정리했습니다."
date: 2026-12-25 08:36:00 +0900
categories: ["Go"]
tags: ["Go", "에러처리", "errors", "테스트", "테이블테스트", "벤치마크"]
image:
  path: /images/go-ep03.png
---

> **Go 실전 시리즈 #3** — 문법 기초는 [[Go 기초 #0] 완전 초보를 위한 기본 문법·예제 가이드](https://blog.hoduri.com/go-basics-syntax-00/), 동시성은 [[Go 입문 #1] 고루틴(Goroutine)·채널(Channel)·select로 동시성 한 번에 감 잡기](https://blog.hoduri.com/go-goroutine-channel-01/), 파일 I/O·JSON·HTTP API는 [[Go 실전 #2] 파일 I/O·JSON·HTTP 서버/클라이언트로 미니 API 만들기](https://blog.hoduri.com/go-io-http-cli-02/)에서 먼저 다졌습니다.

2편에서 Todo REST API를 만들었다면, 이제 그 코드를 **실패에도 흔들리지 않게** 다듬을 차례입니다. Go의 `error`는 예외가 아니라 **값**이라서, 어디서든 `if err != nil`로 확인하고 원하는 만큼 감싸서(wrap) 위로 돌려보낼 수 있습니다. 이번 편에서는 `fmt.Errorf`의 `%w`로 원인을 연결하고, `errors.Is`·`errors.As`로 원인을 판별하며, 테이블 기반 테스트와 벤치마크로 검증하는 방법을 다룹니다.

이 글의 모든 코드는 `go1.27.5`(linux/amd64)에서 실제로 실행한 결과를 그대로 실었습니다. 예제 모듈은 `inventory-demo` 하나로, 표준 라이브러리만 사용합니다.

## 1. `errors.New`와 `fmt.Errorf` — `%w`로 원인을 연결한다

Go의 `error`는 `Error() string` 메서드 하나를 가진 인터페이스입니다. 에러를 만드는 기본 도구는 두 가지입니다.

- **`errors.New("...")`** — 메시지만 있는 기본 에러를 만듭니다. 호출자가 특정 에러인지 비교해야 하면 패키지 수준 변수로 **하나만** 만들어 둡니다(센티널 에러).
- **`fmt.Errorf("...: %w", err)`** — 기존 에러에 맥락을 덧붙여 감쌉니다. **`%w`**를 쓰면 원인이 연결된 채로 남아서 `errors.Is`·`errors.As`·`errors.Unwrap`이 동작합니다. `%v`는 메시지에 문자열만 붙이고 연결을 끊습니다.

먼저 `%w`와 `%v`의 차이를 직접 확인해 봅시다. `cmd/wrap/main.go`입니다.

```go
package main

import (
	"errors"
	"fmt"
)

var ErrNotFound = errors.New("item not found")

func findUser(id int) (string, error) {
	if id != 1 {
		return "", fmt.Errorf("findUser(%d): %w", id, ErrNotFound)
	}
	return "용진", nil
}

// %v로 감싼 잘못된 예: 메시지는 같아 보이지만 원인 연결이 끊긴다.
func findUserWrongVerb(id int) error {
	return fmt.Errorf("findUser(%d): %v", id, ErrNotFound)
}

func main() {
	name, err := findUser(1)
	fmt.Printf("ok: %s, err=%v\n", name, err)

	_, err = findUser(7)
	fmt.Println("err         :", err)
	fmt.Println("Is NotFound :", errors.Is(err, ErrNotFound))
	fmt.Println("Unwrap      :", errors.Unwrap(err))

	fmt.Println()

	errV := findUserWrongVerb(7)
	fmt.Println("err(v)      :", errV)
	fmt.Println("Is NotFound :", errors.Is(errV, ErrNotFound))
	fmt.Println("Unwrap      :", errors.Unwrap(errV))
}
```

```bash
go run ./cmd/wrap
```

실행 결과입니다.

```text
ok: 용진, err=<nil>
err         : findUser(7): item not found
Is NotFound : true
Unwrap      : item not found

err(v)      : findUser(7): item not found
Is NotFound : false
Unwrap      : <nil>
```

- 두 출력의 **메시지는 똑같아 보입니다**: `findUser(7): item not found`.
- 하지만 `%w`로 감싼 에러는 `errors.Is(err, ErrNotFound)`가 `true`이고 `errors.Unwrap(err)`로 원인을 꺼낼 수 있습니다.
- `%v`로 감싼 에러는 `false`, `Unwrap`도 `<nil>`입니다. 문자열을 보고 `strings.Contains(err.Error(), "not found")`처럼 비교하는 코드가 위험한 이유입니다. 메시지 문구가 바뀌면 바로 깨집니다.
- Go 1.20부터는 `fmt.Errorf`에 `%w`를 여러 번 쓸 수 있어 여러 에러를 한꺼번에 감쌀 수 있습니다(`errors.Is`는 그중 하나라도 맞으면 `true`).

`errors.New`를 함수 안에서 매번 새로 호출하면 호출할 때마다 다른 값이 되어 `==` 비교가 실패합니다. 그래서 위처럼 `var ErrNotFound = errors.New(...)`로 **패키지 수준에 한 번만** 만들어 둡니다.

## 2. `errors.Is` / `errors.As`와 커스텀 에러 타입

에러를 감싸면 "어떤 원인인지"를 판별할 때 원래 에러와 직접 `==` 비교할 수 없습니다. 이때 쓰는 것이 `errors.Is`와 `errors.As`입니다.

- **`errors.Is(err, target)`** — 감싼 체인을 따라가며 `target`과 같은 에러가 있는지 봅니다. 센티널 에러(`ErrNotFound` 등)를 판별할 때 씁니다.
- **`errors.As(err, &target)`** — 체인 안에서 특정 **타입**의 에러를 찾아 꺼냅니다. 필드가 있는 커스텀 에러 타입을 다룰 때 씁니다.

재고 예약을 예로 든 `inventory` 패키지를 만듭니다.

```bash
mkdir inventory-demo && cd inventory-demo
go mod init inventory-demo
mkdir inventory
```

프로젝트 구조는 다음과 같습니다.

```text
inventory-demo/
├── go.mod
├── main.go               errors.Is / errors.As / errors.Join 실행 예제
├── cmd/
│   └── wrap/
│       └── main.go       %w와 %v 비교 예제
└── inventory/
    ├── inventory.go      에러 타입 + 재고 예약 로직
    └── inventory_test.go 테스트 + 벤치마크
```

`inventory/inventory.go` 전체 코드입니다.

```go
// Package inventory는 재고 예약 로직과 계층형 에러를 보여 준다.
package inventory

import (
	"errors"
	"fmt"
)

// 센티널 에러(sentinel error): errors.Is로 비교하는 용도로 패키지 수준에서 하나만 만든다.
var (
	ErrNotFound   = errors.New("item not found")
	ErrOutOfStock = errors.New("out of stock")
)

// ValidationError는 "어느 필드가 왜 틀렸는지"를 담는 커스텀 에러 타입이다.
type ValidationError struct {
	Field  string
	Reason string
}

func (e *ValidationError) Error() string {
	return fmt.Sprintf("invalid %s: %s", e.Field, e.Reason)
}

// Store는 SKU별 남은 수량을 담는다.
type Store struct {
	stock map[string]int
}

func NewStore() *Store {
	return &Store{stock: map[string]int{}}
}

func (s *Store) Set(sku string, qty int) {
	s.stock[sku] = qty
}

// Reserve는 수량을 예약하고 남은 수량을 돌려준다.
func (s *Store) Reserve(sku string, qty int) (int, error) {
	if sku == "" {
		return 0, &ValidationError{Field: "sku", Reason: "must not be empty"}
	}
	if qty <= 0 {
		return 0, &ValidationError{Field: "qty", Reason: "must be positive"}
	}

	left, ok := s.stock[sku]
	if !ok {
		return 0, fmt.Errorf("reserve %q: %w", sku, ErrNotFound)
	}
	if left < qty {
		return 0, fmt.Errorf("reserve %q (%d left, want %d): %w", sku, left, qty, ErrOutOfStock)
	}

	s.stock[sku] = left - qty
	return s.stock[sku], nil
}
```

`Reserve`는 실패 원인에 따라 세 가지를 돌려줍니다.

1. **`*ValidationError`** — 입력값 자체가 잘못된 경우(빈 SKU, 0 이하 수량). `Field`와 `Reason`에 상세 정보를 담습니다.
2. **`ErrNotFound`를 `%w`로 감싼 에러** — 없는 SKU. 메시지에는 SKU가, 원인에는 센티널 에러가 남습니다.
3. **`ErrOutOfStock`을 `%w`로 감싼 에러** — 재고 부족. 메시지에 남은 수량과 요청 수량이 함께 들어갑니다.

이제 `main.go`에서 `errors.Is`·`errors.As`·`errors.Join`으로 이 에러들을 다뤄 봅니다.

```go
package main

import (
	"errors"
	"fmt"

	"inventory-demo/inventory"
)

func main() {
	s := inventory.NewStore()
	s.Set("KB-01", 10)

	// 1) 정상 예약
	left, err := s.Reserve("KB-01", 3)
	fmt.Printf("reserve 3 -> left=%d err=%v\n", left, err)

	// 2) %w로 감싼 에러: 메시지에는 맥락이, 원인은 errors.Is로 확인
	_, err = s.Reserve("MOUSE-99", 1)
	fmt.Println("err            :", err)
	fmt.Println("Is ErrNotFound :", errors.Is(err, inventory.ErrNotFound))
	fmt.Println("Unwrap         :", errors.Unwrap(err))

	// 3) 재고 부족 — 같은 ErrOutOfStock이어도 메시지에 맥락이 남는다
	_, err = s.Reserve("KB-01", 11)
	fmt.Println("err              :", err)
	fmt.Println("Is ErrOutOfStock :", errors.Is(err, inventory.ErrOutOfStock))

	// 4) 커스텀 에러 타입 — errors.As로 꺼내 필드를 본다
	_, err = s.Reserve("KB-01", 0)
	var ve *inventory.ValidationError
	if errors.As(err, &ve) {
		fmt.Printf("ValidationError: field=%s reason=%s\n", ve.Field, ve.Reason)
	}

	// 5) 여러 에러 묶기 (Go 1.20+)
	err = errors.Join(inventory.ErrNotFound, inventory.ErrOutOfStock)
	fmt.Println("Join             :", err)
	fmt.Println("Is ErrNotFound   :", errors.Is(err, inventory.ErrNotFound))
	fmt.Println("Is ErrOutOfStock :", errors.Is(err, inventory.ErrOutOfStock))
}
```

```bash
go run .
```

```text
reserve 3 -> left=7 err=<nil>
err            : reserve "MOUSE-99": item not found
Is ErrNotFound : true
Unwrap         : item not found
err              : reserve "KB-01" (7 left, want 11): out of stock
Is ErrOutOfStock : true
ValidationError: field=qty reason=must be positive
Join             : item not found
out of stock
Is ErrNotFound   : true
Is ErrOutOfStock : true
```

- **`errors.Is(err, inventory.ErrNotFound)`** — `fmt.Errorf("reserve %q: %w", ...)`로 감쌌어도 체인을 거슬러 올라가 `ErrNotFound`를 찾아 `true`를 돌려줍니다. 호출자는 에러 메시지를 파싱하지 않고 원인별로 분기할 수 있습니다.
- **`errors.As(err, &ve)`** — err 체인 안에 `*ValidationError`가 있으면 `ve`에 꽂아 주고 `true`를 돌려줍니다. 두 번째 인자는 반드시 **에러 타입을 가리키는 포인터의 포인터**(`**ValidationError`)여야 합니다. 흔히 `var ve *ValidationError`로 선언하고 `&ve`를 넘깁니다.
- **같은 `ErrOutOfStock`이라도 에러마다 맥락이 다릅니다** — 메시지에만 `KB-01`, 남은 수량, 요청 수량이 들어가고, 원인은 하나의 센티널 에러로 유지됩니다.
- **`errors.Join`** — 여러 에러를 하나로 묶습니다. `Join`이 돌려준 에러의 메시지는 각 에러가 줄바꿈으로 이어지고, `errors.Is`/`errors.As`는 묶인 모든 에러를 검사합니다.
- 커스텀 타입이 `Is` 메서드(`Is(target error) bool`)를 구현하면 `errors.Is`가 그것을 우선 호출합니다. 특별한 비교 규칙이 필요할 때 사용하세요.

## 3. 테이블 기반 테스트 — `t.Run`과 `t.Helper()`

Go의 테스트는 `_test.go` 파일의 `func TestXxx(t *testing.T)` 함수입니다. 같은 입력에 대한 여러 경우는 **테이블(슬라이스)에 넣고 `t.Run`으로 서브테스트**로 돌리는 방식이 표준입니다. 실패한 케이스 이름이 그대로 출력되고, 케이스를 추가할 때 한 줄만 더하면 되기 때문입니다. `inventory/inventory_test.go`의 테스트 부분입니다.

```go
package inventory

import (
	"errors"
	"math"
	"testing"
)

func TestReserve(t *testing.T) {
	tests := []struct {
		name       string
		sku        string
		qty        int
		wantLeft   int
		wantErr    error  // errors.Is로 비교할 센티널 에러
		wantField  string // *ValidationError의 Field
		wantReason string
	}{
		{name: "정상 예약", sku: "KB-01", qty: 3, wantLeft: 7},
		{name: "없는 SKU", sku: "MOUSE-99", qty: 1, wantErr: ErrNotFound},
		{name: "재고 부족", sku: "KB-01", qty: 11, wantErr: ErrOutOfStock},
		{name: "수량이 0", sku: "KB-01", qty: 0, wantField: "qty", wantReason: "must be positive"},
		{name: "빈 SKU", sku: "", qty: 1, wantField: "sku", wantReason: "must not be empty"},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			s := NewStore()
			s.Set("KB-01", 10)

			left, err := s.Reserve(tt.sku, tt.qty)

			switch {
			case tt.wantErr != nil:
				checkSentinel(t, err, tt.wantErr)
				if left != 0 {
					t.Errorf("left = %d, want 0", left)
				}
			case tt.wantField != "":
				checkValidation(t, err, tt.wantField, tt.wantReason)
			case err != nil:
				t.Fatalf("unexpected error: %v", err)
			case left != tt.wantLeft:
				t.Errorf("left = %d, want %d", left, tt.wantLeft)
			}
		})
	}
}

// t.Helper()를 붙이면 실패 위치가 이 헬퍼 안이 아니라 호출한 줄로 표시된다.
func checkSentinel(t *testing.T, err, want error) {
	t.Helper()
	if !errors.Is(err, want) {
		t.Fatalf("errors.Is(err, %v) = false; err = %v", want, err)
	}
}

func checkValidation(t *testing.T, err error, field, reason string) {
	t.Helper()
	var ve *ValidationError
	if !errors.As(err, &ve) {
		t.Fatalf("err = %v, want *ValidationError", err)
	}
	if ve.Field != field || ve.Reason != reason {
		t.Fatalf("ValidationError = %+v, want field=%q reason=%q", ve, field, reason)
	}
}

func TestReserveErrorKeepsContext(t *testing.T) {
	s := NewStore()
	_, err := s.Reserve("MOUSE-99", 1)
	if err == nil {
		t.Fatal("want error, got nil")
	}
	if got, want := err.Error(), `reserve "MOUSE-99": item not found`; got != want {
		t.Errorf("err.Error() = %q, want %q", got, want)
	}
	if errors.Unwrap(err) != ErrNotFound {
		t.Errorf("errors.Unwrap(err) = %v, want ErrNotFound", errors.Unwrap(err))
	}
}
```

(파일 아래쪽에 4절의 `BenchmarkReserve`가 이어집니다. `math` 패키지 import는 벤치마크에서 `math.MaxInt`를 쓰기 위한 것입니다.)

실행합니다. `-count=1`은 테스트 캐시를 쓰지 않고 새로 실행하라는 옵션입니다.

```bash
go test -v -count=1 ./...
```

```text
?   	inventory-demo	[no test files]
?   	inventory-demo/cmd/wrap	[no test files]
=== RUN   TestReserve
=== RUN   TestReserve/정상_예약
=== RUN   TestReserve/없는_SKU
=== RUN   TestReserve/재고_부족
=== RUN   TestReserve/수량이_0
=== RUN   TestReserve/빈_SKU
--- PASS: TestReserve (0.00s)
    --- PASS: TestReserve/정상_예약 (0.00s)
    --- PASS: TestReserve/없는_SKU (0.00s)
    --- PASS: TestReserve/재고_부족 (0.00s)
    --- PASS: TestReserve/수량이_0 (0.00s)
    --- PASS: TestReserve/빈_SKU (0.00s)
=== RUN   TestReserveErrorKeepsContext
--- PASS: TestReserveErrorKeepsContext (0.00s)
PASS
ok  	inventory-demo/inventory	0.005s
```

- **테이블의 각 행이 하나의 서브테스트**가 됩니다. `t.Run(tt.name, ...)`이 이름을 붙여 주고, 출력에서 `TestReserve/정상_예약`처럼 공백이 밑줄로 바뀌어 표시됩니다. 실패하면 어느 케이스인지 이름으로 바로 알 수 있습니다.
- **케이스마다 `Store`를 새로 만듭니다.** 서브테스트가 상태를 공유하지 않도록 `t.Run` 안에서 `NewStore()`와 `Set`을 호출합니다.
- **`t.Helper()`** — 헬퍼 함수에 붙이면, `t.Fatalf`로 실패했을 때 보고되는 파일·줄 번호가 헬퍼 내부가 아니라 **호출한 테스트 줄**로 나옵니다. 실패 위치를 읽기 쉬워집니다.
- **`t.Errorf` vs `t.Fatalf`** — `Errorf`는 실패를 기록하고 계속 진행하며, `Fatalf`는 그 테스트를 즉시 중단합니다. 그 뒤 확인이 무의미하면 `Fatalf`, 독립적인 검사 여러 개면 `Errorf`를 씁니다.
- **`testdata`와 `t.TempDir()`** — 파일이 필요한 테스트는 `t.TempDir()`(테스트 종료 시 자동 삭제)이나 `testdata/` 폴더를 씁니다.
- **동시 실행** — 서브테스트에 `t.Parallel()`을 붙이면 병렬로 돌 수 있습니다. `go test -race`로 데이터 레이스를 함께 잡으세요(경쟁 상태 검사기는 cgo, 즉 C 컴파일러가 필요합니다).

커버리지도 간단히 확인해 봅시다.

```bash
go test -count=1 -cover ./...
```

```text
	inventory-demo		coverage: 0.0% of statements
	inventory-demo/cmd/wrap		coverage: 0.0% of statements
ok  	inventory-demo/inventory	0.003s	coverage: 92.9% of statements
```

`inventory` 패키지가 92.9% 커버됩니다. (`main` 패키지들은 테스트가 없어 0%로 나옵니다.)

## 4. 벤치마크 — `Benchmark*`와 `b.Loop()`

성능은 "빠르다"고 말하는 대신 숫자로 재 봅니다. `testing.B`를 받는 `BenchmarkXxx(b *testing.B)` 함수를 같은 `_test.go` 파일에 두면 `go test -bench=.`로 실행됩니다. `inventory/inventory_test.go` 아래에 붙이는 벤치마크입니다.

```go
func BenchmarkReserve(b *testing.B) {
	b.Run("success", func(b *testing.B) {
		s := NewStore()
		s.Set("KB-01", math.MaxInt)
		for b.Loop() {
			_, _ = s.Reserve("KB-01", 1)
		}
	})

	b.Run("out_of_stock", func(b *testing.B) {
		s := NewStore()
		s.Set("KB-01", 5)
		for b.Loop() {
			_, _ = s.Reserve("KB-01", 10)
		}
	})
}
```

- **이름 규칙** — 함수 이름이 `Benchmark`로 시작하고 `*testing.B` 하나를 받아야 합니다.
- **`b.Loop()`** (Go 1.24+) — 루프 본문을 벤치마크가 정한 횟수만큼 반복하고, 타이머 리셋과 최적화로 사라지는 연산 방지까지 처리합니다. 예전 방식인 `for i := 0; i < b.N; i++` + `b.ResetTimer()`를 대신합니다.
- **`b.Run`** — 하위 벤치마크를 만듭니다. `success`는 재고가 충분한 경로, `out_of_stock`은 `fmt.Errorf`로 에러를 만들어 내는 경로입니다.
- 주의할 점 하나: `success` 케이스는 루프마다 수량을 1개씩 줄이므로 재고가 바닥나면 도중에 실패 경로로 바뀝니다. 그래서 `math.MaxInt`를 넣어 두었습니다.

테스트와 커버리지, 벤치마크를 한 번에 실행합니다.

```bash
go test -v -race -bench=. -benchmem -count=1 ./...
```

```text
?   	inventory-demo	[no test files]
?   	inventory-demo/cmd/wrap	[no test files]
=== RUN   TestReserve
=== RUN   TestReserve/정상_예약
=== RUN   TestReserve/없는_SKU
=== RUN   TestReserve/재고_부족
=== RUN   TestReserve/수량이_0
=== RUN   TestReserve/빈_SKU
--- PASS: TestReserve (0.00s)
    --- PASS: TestReserve/정상_예약 (0.00s)
    --- PASS: TestReserve/없는_SKU (0.00s)
    --- PASS: TestReserve/재고_부족 (0.00s)
    --- PASS: TestReserve/수량이_0 (0.00s)
    --- PASS: TestReserve/빈_SKU (0.00s)
=== RUN   TestReserveErrorKeepsContext
--- PASS: TestReserveErrorKeepsContext (0.00s)
goos: linux
goarch: amd64
pkg: inventory-demo/inventory
cpu: AMD EPYC 9R14 96-Core Processor                
BenchmarkReserve
BenchmarkReserve/success
BenchmarkReserve/success-4         	13327033	        88.23 ns/op	       0 B/op	       0 allocs/op
BenchmarkReserve/out_of_stock
BenchmarkReserve/out_of_stock-4    	  485469	      2357 ns/op	     176 B/op	       4 allocs/op
PASS
ok  	inventory-demo/inventory	3.345s
```

- **`BenchmarkReserve/success-4`** — 약 88 ns/op, **0 B/op, 0 allocs/op**입니다. 성공 경로는 맵을 읽고 쓰기만 해서 힙 할당이 없습니다. 이름 뒤의 `-4`는 사용한 CPU(고루틴) 수입니다.
- **`BenchmarkReserve/out_of_stock-4`** — 약 2.3 µs/op, **176 B/op, 4 allocs/op**입니다. `fmt.Errorf`로 맥락이 붙은 에러를 새로 만들기 때문에 할당이 생기고, 실패 경로가 성공 경로보다 훨씬 느립니다. 에러 경로가 정말 뜨거운 코드라면 그 비용을 알고 설계해야 한다는 뜻입니다.
- **벤치마크 수치는 실행 환경마다 달라집니다.** 위 결과는 `go1.27.5 linux/amd64`, AMD EPYC에서 `-race`(경쟁 상태 검사기)를 켜고 잰 값이라 일반 실행보다 느립니다. 숫자의 절대값보다 **같은 환경에서 성공 경로와 실패 경로를 비교**하는 데 의미를 두세요.
- `-benchmem`이 할당 횟수와 바이트를 보여 주고, `-benchtime=1s`(기본값)·`-benchtime=100x`(횟수 지정)로 반복 방식을 바꿀 수 있습니다. 특정 벤치마크만 돌리려면 `-bench=BenchmarkReserve/success`처럼 패턴을 줍니다.

## 5. 오늘의 실무 포인트 (인사이트) — 핵심 체크리스트 6줄

1. **에러는 값, 재사용할 에러는 센티널** — `errors.New`로 한 번만 만들어 `var ErrNotFound = ...`로 두고 `errors.Is`로 비교한다. 메시지 문자열 비교는 금지.
2. **맥락은 `%w`로 감싼다** — `fmt.Errorf("reserve %q: %w", sku, ErrNotFound)`처럼 할 일과 값을 메시지에 남기고 원인은 `%w`로 연결한다. `%v`로 감싸면 메시지는 같아 보여도 원인 연결이 끊긴다.
3. **판별은 `errors.Is` / `errors.As`** — 센티널 에러는 `Is`, 필드를 꺼내야 하는 커스텀 타입은 `As`(`var ve *ValidationError; errors.As(err, &ve)`). 여러 에러는 `errors.Join`으로 묶는다.
4. **테이블 기반 테스트 + `t.Run`** — 케이스를 슬라이스에 나열하고 서브테스트로 돌리면 실패한 케이스 이름이 그대로 보인다. 헬퍼에는 `t.Helper()`, 상태는 케이스마다 새로 만든다.
5. **벤치마크는 `b.Loop()` + `-benchmem`** — 성공 경로와 실패 경로를 나란히 재서 할당(0 allocs vs 4 allocs)과 비용 차이를 숫자로 확인한다. `-race`는 별도로 켜서 테스트와 함께 돌린다.
6. **에러는 경계에서 한 번만 처리한다** — 안쪽 함수는 원인을 감싸서 반환하고, `main`·HTTP 핸들러 같은 바깥 경계에서 `errors.Is`/`As`로 갈라 로그를 남기거나 상태 코드(400/404/409 등)로 바꾼다. `log.Fatal`·`panic`은 초기화 실패나 테스트에서만 쓴다.

## 공식 문서 링크

- [Package errors — pkg.go.dev](https://pkg.go.dev/errors) — `New`, `Is`, `As`, `Unwrap`, `Join`
- [Package fmt — pkg.go.dev](https://pkg.go.dev/fmt) — `Errorf`와 `%w` 동사
- [errors.Is — pkg.go.dev](https://pkg.go.dev/errors#Is) — 감싼 에러 체인에서 대상 에러 찾기
- [Package testing — pkg.go.dev](https://pkg.go.dev/testing) — `T.Run`, `T.Helper`, `B.Loop`
- [testing.T.Helper — pkg.go.dev](https://pkg.go.dev/testing#T.Helper) — 헬퍼 함수의 실패 위치 바로잡기
- [testing.B.Loop — pkg.go.dev](https://pkg.go.dev/testing#B.Loop) — Go 1.24+ 벤치마크 루프
- [Go Blog — Using Subtests and Sub-benchmarks](https://go.dev/blog/subtests) — 테이블 기반 테스트와 서브벤치마크
- [Go Blog — Error Handling and Go](https://go.dev/blog/error-handling-and-go) — Go 에러 처리의 기본 철학
- [Go Tutorial — Add a Test](https://go.dev/doc/tutorial/add-a-test) — 테스트 작성 입문
- [Effective Go — Errors](https://go.dev/doc/effective_go) — Go다운 에러 작성법

다음 편에서는 `errgroup`과 워커 풀, 레이트 리미터, Graceful Shutdown으로 동시성 서버를 다뤄 보겠습니다.
