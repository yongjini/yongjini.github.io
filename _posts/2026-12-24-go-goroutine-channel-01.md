---
layout: post
title: "[Go 입문 #1] 고루틴(Goroutine)·채널(Channel)·select로 동시성 한 번에 감 잡기"
description: "[Go 입문 #1] Go 동시성의 뼈대인 고루틴(Goroutine)·WaitGroup·채널(Channel)·select·context를 예제로 정리합니다. 채널 종류와 close 원칙, 타임아웃 취소, 고루틴 누수와 데이터 레이스(-race) 탐지까지 다룹니다."
date: 2026-12-24 20:01:00 +0900
categories: ["Go"]
tags: ["Go", "Goroutine", "Channel", "Concurrency", "Context"]
image:
  path: /images/go-study-01.png
---

> 문법이 처음이라면 먼저 [[Go 기초 #0] 완전 초보를 위한 기본 문법·예제 가이드](/go-basics-syntax-00/)를 보고 오세요!

Go를 배울 때 가장 먼저 눈에 들어오는 것은 `go` 키워드 한 줄로 동시 작업을 띄우는 문법입니다. 하지만 고루틴을 띄우는 것보다 중요한 것은 **"어떻게 안전하게 끝나게 할 것인가"** 입니다. Go 공식 문서 Effective Go는 이렇게 말합니다.

> Do not communicate by sharing memory; instead, share memory by communicating.
> (메모리를 공유해서 통신하지 말고, 통신해서 메모리를 공유하라.)

이 글에서는 Go 동시성의 뼈대인 **고루틴 · WaitGroup · 채널 · select · context**를 실제로 돌려 볼 수 있는 예제와 함께 정리합니다. C · Python · Java 같은 언어를 조금은 다뤄 본 개발자와, 서버 · 보안 도구를 Go로 읽거나 써야 하는 실무자를 대상으로 합니다. 이 글의 모든 코드는 `go1.27.5`에서 실행을 확인했고, 데이터 레이스 예제는 `go run -race`로 직접 탐지 결과를 확인했습니다.

## 1. OS 스레드 vs 고루틴 — 왜 수만 개를 가볍게 띄우나

### 스레드와 고루틴은 무엇이 다른가

OS 스레드는 운영체제 커널이 직접 스케줄링하는 실행 단위입니다. 스레드마다 스택을 따로 두는데, 리눅스에서 기본 스레드 스택은 보통 MB 단위(glibc 기본 8MB, 대부분 가상 메모리 예약)입니다. 스레드를 만들고 전환할 때 커널이 개입하므로 비용이 적지 않고, 수천 개만 넘어도 부담이 커집니다.

고루틴은 Go 런타임이 관리하는 **경량 실행 단위**입니다. Go 공식 FAQ는 이렇게 설명합니다.

- 새로 만든 고루틴에는 **몇 KB 크기의 스택**이 주어지고, 필요하면 런타임이 스택을 늘렸다 줄였다 합니다.
- 함수 호출당 평균 오버헤드는 아주 적은 명령어 수준입니다.
- **같은 주소 공간에 수십만 개의 고루틴을 만드는 것이 현실적**입니다.

Go 런타임은 수많은 고루틴을 적은 수의 OS 스레드에 나누어 올립니다(M:N 스케줄링). 한 고루틴이 파일 읽기 · 네트워크 요청 같은 블로킹 시스템 콜에 들어가면, 런타임이 같은 스레드에 있던 다른 고루틴들을 다른 실행 가능한 스레드로 옮겨 막히지 않게 합니다. 프로그래머는 이 과정을 몰라도 그저 `go f()`라고 쓰면 됩니다.

<div class="table-wrap" markdown="1">

| 항목 | OS 스레드 | 고루틴 |
| --- | --- | --- |
| 스택 | MB 단위로 예약 | 몇 KB로 시작해 자동으로 확장 · 축소 |
| 스케줄링 주체 | 운영체제 커널 | Go 런타임 |
| 동시 실행 개수 조절 | 직접 제한해야 함 | `GOMAXPROCS`(기본값은 사용 가능한 CPU 수) |
| 생성 비용 | 상대적으로 큼 | 매우 가벼움 |
| 현실적인 개수 | 수천 개부터 부담 | 수십만 개도 가능 |

</div>

### `go` 키워드의 기본

함수 호출 앞에 `go`를 붙이면 그 호출은 새 고루틴에서 실행됩니다.

```go
go doSomething()
```

여기서 초보자가 꼭 한 번 겪는 함정이 있습니다. **`main` 함수가 반환되면 아직 실행 중인 다른 고루틴이 있어도 프로그램이 바로 종료**된다는 점입니다. 그래서 고루틴이 끝나는 것을 기다리는 방법이 필요하고, 그때 쓰는 것이 `sync.WaitGroup`입니다.

## 2. WaitGroup으로 종료 기다리기

`sync.WaitGroup`은 "몇 개의 작업이 아직 끝나지 않았는지"를 세는 카운터입니다. `Add`로 세고, 작업이 끝날 때 `Done`으로 줄이고, 0이 될 때까지 `Wait`로 기다립니다.

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	var wg sync.WaitGroup

	for i := 1; i <= 3; i++ {
		wg.Add(1) // wg.Add는 go 문보다 먼저!
		go func(id int) {
			defer wg.Done()
			fmt.Printf("worker %d: 작업 완료\n", id)
		}(i)
	}

	wg.Wait()
	fmt.Println("모든 worker 종료")
}
```

```text
worker 3: 작업 완료
worker 1: 작업 완료
worker 2: 작업 완료
모든 worker 종료
```

고루틴은 동시에 실행되므로 앞의 세 줄 순서는 실행할 때마다 달라질 수 있습니다. 하지만 `모든 worker 종료`는 항상 마지막에 출력됩니다.

### WaitGroup을 쓸 때 지키는 규칙

- **`wg.Add(1)`은 `go` 문을 실행하기 전에** 호출합니다. 고루틴 안에서 `Add`를 하면, `Wait`가 먼저 실행되어 카운터가 0인 줄 알고 지나가 버릴 수 있습니다.
- `Done`은 `defer wg.Done()`으로 등록해 중간에 return이 일어나도 반드시 실행되게 합니다.
- `WaitGroup`은 함수에 넘길 때 포인터(`&wg`)로 넘깁니다. 한 번 사용한 `WaitGroup`을 다른 변수에 값으로 복사하면 `go vet`이 경고합니다.
- 카운터가 0보다 작아지면 `sync: negative WaitGroup counter` panic이 납니다. `Add`와 `Done`의 짝이 맞는지 확인하세요.
- Go 1.22부터 `for` 루프 변수는 반복마다 새로 만들어지지만, 위 예제처럼 `go func(id int)`로 값을 매개변수로 넘겨 주는 습관은 여전히 코드 의도를 분명하게 해 줍니다.

## 3. 채널: unbuffered vs buffered, 그리고 close 원칙

채널은 고루틴끼리 값을 주고받는 파이프입니다. `make(chan T)`로 만들고, `ch <- v`로 보내고, `v := <-ch`로 받습니다. Go by Example은 이렇게 소개합니다. "채널은 동시에 실행되는 고루틴을 연결하는 파이프다. 채널에 값을 보내고 다른 고루틴에서 그 값을 받을 수 있다."

### unbuffered와 buffered

<div class="table-wrap" markdown="1">

| 구분 | unbuffered (`make(chan T)`) | buffered (`make(chan T, n)`) |
| --- | --- | --- |
| 송신(`ch <- v`) | 받는 쪽이 준비될 때까지 **멈춘다** | 버퍼가 가득 찰 때까지는 멈추지 않는다 |
| 수신(`<-ch`) | 보내는 쪽이 준비될 때까지 **멈춘다** | 버퍼가 비어 있으면 멈춘다 |
| 성격 | 송신자와 수신자의 **동기화 지점**(직접 핸드오프) | 크기가 정해진 **큐** (생산과 소비를 어느 정도 분리) |
| `len(ch)` / `cap(ch)` | 0 / 0 | 현재 쌓인 개수 / 최대 개수 |

</div>

직접 확인해 보겠습니다.

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	// unbuffered: 받는 쪽이 준비될 때까지 보내는 쪽이 멈춘다
	unbuffered := make(chan string)
	go func() {
		unbuffered <- "hello"
	}()
	time.Sleep(100 * time.Millisecond) // 수신 전까지 송신이 기다리는 모습 확인용
	fmt.Println("unbuffered: 수신", <-unbuffered)

	// buffered: 버퍼가 가득 찰 때까지는 보내는 쪽이 기다리지 않는다
	buffered := make(chan int, 2)
	buffered <- 1
	buffered <- 2
	fmt.Println("buffered: len =", len(buffered), "cap =", cap(buffered))

	close(buffered)
	for v := range buffered {
		fmt.Println("buffered: 수신", v)
	}
	v, ok := <-buffered
	fmt.Printf("닫힌 채널 수신: v=%d ok=%v\n", v, ok)

	// default가 있으면 준비된 case가 없을 때 바로 빠져나온다(비블로킹)
	select {
	case msg := <-unbuffered:
		fmt.Println("수신:", msg)
	default:
		fmt.Println("지금은 받을 메시지가 없음")
	}
}
```

```text
unbuffered: 수신 hello
buffered: len = 2 cap = 2
buffered: 수신 1
buffered: 수신 2
닫힌 채널 수신: v=0 ok=false
지금은 받을 메시지가 없음
```

### close는 "이제 더 보낼 값이 없다"는 신호

`close(ch)`는 채널에 더 이상 값을 보내지 않겠다고 알리는 동작입니다. 핵심 규칙을 정리하면 다음과 같습니다.

- **닫힌 채널에서 받으면** 남은 값을 모두 받은 뒤에는 **제로 값**과 `ok == false`가 돌아옵니다. `for v := range ch`는 채널이 닫히면 반복을 끝냅니다.
- **닫힌 채널에 보내면 panic**이 납니다(`send on closed channel`). 이미 닫힌 채널을 또 닫아도 panic입니다(`close of closed channel`).
- **보내는 쪽(sender)만 닫습니다.** 수신자는 채널을 닫지 않습니다. 수신자가 닫으면 그 사실을 모르는 송신자가 패닉을 맞을 수 있습니다.
- **보내는 쪽이 여러 개라면** `sync.WaitGroup`으로 모두 끝나기를 기다린 뒤 닫거나, 닫기만 전담하는 고루틴 하나를 둡니다.
- 꼭 닫아야 하는 것은 아닙니다. 채널도 결국 참조가 사라지면 가비지 컬렉터가 수거합니다. 수신자에게 "끝났다"고 알려 줄 필요가 있을 때 닫습니다.
- `nil` 채널에 보내거나 받으면 **영원히 블로킹**됩니다. 이 성질을 이용해 `select`에서 특정 case를 잠시 비활성화할 수 있습니다.

또 하나, 함수 시그니처에 채널 방향을 적을 수 있습니다. `chan<- T`는 송신 전용, `<-chan T`는 수신 전용입니다. "이 함수는 보내기만 한다"를 타입으로 못 박아 두면 남의 코드가 수신자 쪽에서 실수로 `close`하는 일을 컴파일 단계에서 막을 수 있습니다.

## 4. select와 context: 타임아웃·취소 다루기

### select 한눈에 보기

`select`는 여러 채널 연산 중 **지금 준비된 것 하나**를 고르는 문장입니다.

```go
select {
case msg := <-ch1:
    fmt.Println("ch1:", msg)
case ch2 <- "ping":
    fmt.Println("ch2로 전송")
case <-ctx.Done():
    fmt.Println("취소됨")
default:
    fmt.Println("준비된 채널이 없음")
}
```

- 준비된 case가 여러 개면 그중 하나를 무작위로 고릅니다.
- `default`가 있으면 준비된 case가 없을 때 블로킹하지 않고 바로 `default`로 갑니다.
- `default`가 없으면 하나라도 준비될 때까지 기다립니다. 루프 안에서 `default`를 남발하면 CPU만 계속 쓰게 될 수 있으니 주의하세요.
- `time.After`나 `ctx.Done()` 같은 채널을 case에 두면 "기다리되, 정해진 시간이 지나면 포기한다"를 자연스럽게 표현할 수 있습니다.

### context.WithTimeout으로 시간 제한 걸기

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"time"
)

func slowWork(ctx context.Context) (string, error) {
	select {
	case <-time.After(3 * time.Second):
		return "done", nil
	case <-ctx.Done():
		return "", ctx.Err()
	}
}

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 500*time.Millisecond)
	defer cancel() // 타이머·자식 컨텍스트 자원 정리

	res, err := slowWork(ctx)
	if errors.Is(err, context.DeadlineExceeded) {
		fmt.Println("시간 초과:", err)
		return
	}
	if err != nil {
		fmt.Println("실패:", err)
		return
	}
	fmt.Println("결과:", res)
}
```

```text
시간 초과: context deadline exceeded
```

`context.WithTimeout(parent, d)`는 `d`가 지나면 자동으로 취소되는 자식 컨텍스트와 `cancel` 함수를 돌려줍니다. 기억할 점은 다음과 같습니다.

- **`defer cancel()`을 항상 붙입니다.** 타임아웃 전에 작업이 끝났다면 `cancel()`로 타이머와 자식 컨텍스트를 정리해야 합니다. 반환된 cancel 함수를 버리면 `go vet`이 `the cancel function returned by context.WithTimeout should be called, not discarded, to avoid a context leak` 경고를 냅니다.
- `ctx.Done()`은 취소 · 시간 초과 시 닫히는 채널이고, `ctx.Err()`는 `context.Canceled` 또는 `context.DeadlineExceeded`를 돌려줍니다. 오류 비교는 `errors.Is(err, context.DeadlineExceeded)`처럼 씁니다.
- `WithDeadline(ctx, t)`는 절대 시각, `WithCancel(ctx)`는 직접 취소할 때 씁니다. 한 번 타임아웃된 컨텍스트는 취소 상태가 풀리지 않으므로 재사용하지 말고 새로 만듭니다.
- `context.Context`는 함수의 첫 번째 매개변수로 넘기는 것이 관례입니다. 구조체 필드에 저장하지 않습니다.
- 실제 HTTP 요청에서는 `http.NewRequestWithContext(ctx, ...)`로 요청을 만들어야 취소 · 타임아웃이 전송 중에 반영됩니다.

## 5. 흔한 실수 3가지

### ① 고루틴 누수 — 보내는 쪽만 남아 영원히 멈춘다

```go
package main

import (
	"fmt"
	"runtime"
	"time"
)

func leak() {
	ch := make(chan int) // unbuffered
	go func() {
		ch <- 42 // 받는 goroutine이 없으면 영원히 멈춰 있다
	}()
	// 받지 않고 함수를 빠져나간다 → goroutine 누수
}

func main() {
	runtime.GC()
	before := runtime.NumGoroutine()

	for i := 0; i < 100; i++ {
		leak()
	}
	time.Sleep(200 * time.Millisecond)
	runtime.GC()
	after := runtime.NumGoroutine()
	fmt.Printf("before=%d after=%d (증가 %d)\n", before, after, after-before)
}
```

```text
before=1 after=101 (증가 100)
```

`leak()`가 100번 불렸으니 고루틴도 100개가 그대로 남았습니다. 고루틴은 어디서든 참조되지 않아 가비지 컬렉션의 대상이 되어야 할 것 같지만, **채널 송신에서 블로킹된 고루틴은 실행 대기 상태로 살아 있어** 수거되지 않습니다. 시간이 지나면 메모리와 스케줄러 자원을 계속 잡아먹습니다.

고치는 방법은 대표적으로 세 가지입니다.

- 결과가 하나뿐이라면 **버퍼 크기 1짜리 채널**을 씁니다. `ch := make(chan int, 1)`이면 받는 쪽이 없어도 송신이 버퍼에 들어가고 고루틴이 끝납니다.
- 작업이 오래 걸릴 수 있으면 `context`를 넘겨 `select { case ch <- v: case <-ctx.Done(): }`으로 취소 시 빠져나오게 합니다.
- 결과를 받을 책임이 있는 쪽이 반드시 채널을 읽도록 설계합니다.

누수를 찾을 때는 `runtime.NumGoroutine()`으로 수를 찍어 보거나, `net/http/pprof`의 goroutine 프로파일, 테스트에서는 `go.uber.org/goleak` 같은 도구를 씁니다.

### ② 데이터 레이스 — 평소에는 맞아 보여도 `-race`가 잡는다

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	counter := 0
	var wg sync.WaitGroup

	for i := 0; i < 1000; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			counter++ // 여러 goroutine이 같은 변수를 동시에 읽고 쓴다
		}()
	}
	wg.Wait()
	fmt.Println("counter =", counter)
}
```

이 프로그램을 그냥 실행하면 운 좋게 `counter = 1000`이 나올 수도 있습니다. 하지만 `go run -race .`로 실행하면 이렇게 됩니다.

```text
==================
WARNING: DATA RACE
Read at 0x00c0000180c8 by goroutine 10:
  main.main.func1()
      /home/you/race/main.go:16 +0x7b

Previous write at 0x00c0000180c8 by goroutine 9:
  main.main.func1()
      /home/you/race/main.go:16 +0x8d

Goroutine 10 (running) created at:
  main.main()
      /home/you/race/main.go:14 +0x78
==================
counter = 891
Found 2 data race(s)
exit status 66
```

(주소 · 고루틴 번호 · 파일 경로는 실행 환경마다 다릅니다.) `counter++`는 "읽기 → 더하기 → 쓰기" 세 단계인데, 여러 고루틴이 이 단계를 서로 겹쳐 실행하면서 갱신이 유실된 것입니다. Go 메모리 모델은 동기화 없이 같은 메모리에 동시에 읽고 쓰는 **데이터 레이스를 undefined behavior**로 규정합니다. 우연히 맞는 값이 나오더라도 그 코드는 틀린 코드입니다.

`-race`는 컴파일러가 메모리 접근을 계측해 실제로 레이스가 일어나는지 검사합니다. 실행 시간과 메모리가 몇 배로 늘어나므로 운영 배포용이 아니라 **개발 · 테스트 · CI에서 `go test -race ./...`** 처럼 쓰는 것이 정석입니다.

고치는 방법은 공유 변수에 대한 접근을 직렬화하는 것입니다.

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	counter := 0
	var mu sync.Mutex
	var wg sync.WaitGroup

	for i := 0; i < 1000; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			mu.Lock()
			counter++
			mu.Unlock()
		}()
	}
	wg.Wait()
	fmt.Println("counter =", counter)
}
```

이 버전은 `go run -race .`에서 `counter = 1000`이 나오고 경고가 없습니다. 용도에 따라 `sync/atomic`의 `atomic.Int64`나, 카운터 갱신을 전담하는 고루틴 + 채널로 바꿔도 됩니다.

### ③ 채널 닫기 · 송신 후 닫기의 함정

```go
func main() {
	ch := make(chan int, 1)
	close(ch)
	ch <- 1
}
```

```text
panic: send on closed channel
```

앞에서 말한 규칙이 왜 중요한지 보여 주는 예입니다. 닫힌 채널에 값을 보내는 순간 프로그램이 panic으로 멈춥니다. 다음 세 가지를 기억하세요.

- **닫기는 보내는 쪽만** 합니다. 여러 고루틴이 같은 채널에 보내고 있다면, 모두 다 보낸 뒤에 한 곳에서만 닫아야 합니다.
- `for v := range ch`로 계속 받는 구조라면 **누군가는 반드시 닫아야** 합니다. 아무도 닫지 않으면 수신자가 영원히 기다립니다.
- 동시에 여러 고루틴이 close를 호출할 수 있는 상황이라면 `sync.Once`로 한 번만 닫히게 하거나, 앞선 예제처럼 닫기 전담 고루틴 하나가 `wg.Wait()` 후 `close`하게 합니다.

덧붙여, `go vet ./...`은 `-race` 없이도 잡을 수 있는 실수(잘못된 `Printf` 서식, 복사된 잠금, WaitGroup 복사 등)를 정적으로 검사해 줍니다. 커밋 전에 한 번 돌려 두는 습관이 좋습니다.

## 6. 그대로 돌려 보는 병렬 워커 풀 + 타임아웃 미니 예제

실제 서비스에서는 "여러 URL을 병렬로 점검하되, 각각 500ms 안에 응답이 없으면 타임아웃" 같은 작업이 흔합니다. 외부 라이브러리 없이 표준 라이브러리만으로 만든 워커 풀 예제입니다. 실제 네트워크 대신 지연을 흉내 냈습니다.

```bash
mkdir pool && cd pool
go mod init example/pool
```

`main.go`를 아래처럼 작성합니다.

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"sort"
	"sync"
	"time"
)

type Job struct {
	ID    int
	URL   string
	Delay time.Duration // 실제 코드라면 서버 응답 시간. 여기서는 지연을 흉내 낸다.
}

type Result struct {
	Job    Job
	Status string
	Err    error
}

// 실제 코드에서는 이 함수를 http.NewRequestWithContext + http.DefaultClient.Do로 바꾸면 된다.
func fetch(ctx context.Context, delay time.Duration) (string, error) {
	select {
	case <-time.After(delay):
		return "200 OK", nil
	case <-ctx.Done():
		return "", ctx.Err()
	}
}

func worker(ctx context.Context, jobs <-chan Job, results chan<- Result, wg *sync.WaitGroup) {
	defer wg.Done()
	for job := range jobs { // jobCh가 닫히면 for-range가 끝난다
		// 작업마다 500ms 제한. 부모 ctx가 취소되면 함께 취소된다.
		jobCtx, cancel := context.WithTimeout(ctx, 500*time.Millisecond)
		status, err := fetch(jobCtx, job.Delay)
		cancel()

		results <- Result{Job: job, Status: status, Err: err}
	}
}

func main() {
	jobs := []Job{
		{ID: 1, URL: "https://example.com/a", Delay: 120 * time.Millisecond},
		{ID: 2, URL: "https://example.com/b", Delay: 200 * time.Millisecond},
		{ID: 3, URL: "https://slow.example.com/c", Delay: 2 * time.Second}, // 500ms 제한에 걸린다
		{ID: 4, URL: "https://example.com/d", Delay: 300 * time.Millisecond},
	}

	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()

	jobCh := make(chan Job)
	resultCh := make(chan Result)

	const workerCount = 3
	var wg sync.WaitGroup
	for i := 0; i < workerCount; i++ {
		wg.Add(1)
		go worker(ctx, jobCh, resultCh, &wg)
	}

	// 작업을 넣는 goroutine: 다 넣으면 jobCh를 닫아 worker들이 끝나게 한다
	go func() {
		defer close(jobCh)
		for _, job := range jobs {
			select {
			case jobCh <- job:
			case <-ctx.Done():
				return
			}
		}
	}()

	// 모든 worker가 끝나면 resultCh를 닫는 goroutine.
	// 메인은 resultCh를 range로 읽으면서 동시에 결과를 모은다.
	go func() {
		wg.Wait()
		close(resultCh)
	}()

	var results []Result
	for r := range resultCh {
		results = append(results, r)
	}
	sort.Slice(results, func(i, j int) bool { return results[i].Job.ID < results[j].Job.ID })

	ok := 0
	for _, r := range results {
		switch {
		case errors.Is(r.Err, context.DeadlineExceeded):
			fmt.Printf("job %d %s -> 타임아웃: %v\n", r.Job.ID, r.Job.URL, r.Err)
		case r.Err != nil:
			fmt.Printf("job %d %s -> 실패: %v\n", r.Job.ID, r.Job.URL, r.Err)
		default:
			fmt.Printf("job %d %s -> %s\n", r.Job.ID, r.Job.URL, r.Status)
			ok++
		}
	}
	fmt.Printf("완료: 성공 %d / 전체 %d\n", ok, len(results))
}
```

실행합니다.

```bash
go run .
```

```text
job 1 https://example.com/a -> 200 OK
job 2 https://example.com/b -> 200 OK
job 3 https://slow.example.com/c -> 타임아웃: context deadline exceeded
job 4 https://example.com/d -> 200 OK
완료: 성공 3 / 전체 4
```

같은 코드를 `go run -race .`로 실행해도 레이스 경고가 나오지 않았습니다. 작업을 하나씩 순서대로 처리했다면 지연 시간 합계가 2.6초가 넘고, 500ms 타임아웃을 적용한 직렬 처리라도 1.1초 이상 걸렸을 작업이 **약 0.5초**에 끝납니다. 가장 오래 걸리는 job 3이 타임아웃 500ms에 걸린 시간이 전체 실행 시간을 결정한 것입니다.

### 흐름 정리

1. `jobCh`(unbuffered)에 작업을 넣는 고루틴이 하나 있고, 세 개의 worker가 `for job := range jobs`로 작업을 나눠 받습니다.
2. 각 worker는 작업마다 `context.WithTimeout`으로 500ms 제한을 걸고, `fetch`가 `ctx.Done()`을 보면 `context.DeadlineExceeded`를 돌려줍니다. `cancel()`은 즉시 호출해 타이머를 정리합니다.
3. 결과는 `resultCh`로 보내고, `wg.Wait()` 뒤 `close(resultCh)`하는 고루틴이 있어 메인의 `range resultCh`가 깔끔하게 끝납니다.
4. 결과 순서는 고루틴 실행 순서에 따라 달라지므로, 출력하기 전에 `Job.ID` 기준으로 정렬했습니다.

실제 HTTP 요청으로 바꿀 때는 `fetch` 안에서 `http.NewRequestWithContext(ctx, http.MethodGet, url, nil)`로 요청을 만들고 `http.DefaultClient.Do(req)`를 호출하면 됩니다. 요청을 보내는 함수의 시그니처는 `func worker(ctx context.Context, jobs <-chan Job, results chan<- Result, wg *sync.WaitGroup)` 그대로 두고 `fetch` 내부만 바꾸면 됩니다. 여러 작업 중 하나라도 실패하면 나머지를 모두 취소하고 싶다면 `golang.org/x/sync/errgroup`의 `errgroup.WithContext`가 편리합니다.

## 7. 오늘의 핵심 체크리스트 3줄

1. **고루틴** — 몇 KB 스택으로 시작해 런타임이 OS 스레드에 나눠 올리는 경량 실행 단위. `main`이 끝나면 함께 끝나므로 `sync.WaitGroup`으로 종료를 기다린다.
2. **채널** — unbuffered는 송신자와 수신자의 동기화 지점, buffered는 정해진 크기의 큐. **보내는 쪽만** `close`하고, 닫힌 채널에 보내면 panic이다. 받기만 하는 쪽은 `range`로 닫힘을 기다린다.
3. **select · context** — `select`로 여러 채널과 `ctx.Done()` 중 먼저 준비된 것을 고르고, `context.WithTimeout`의 `cancel`은 항상 `defer cancel()`로 정리한다. 데이터 레이스는 `go run -race` / `go test -race`로 잡는다.

## 공식 문서 링크

- [Effective Go](https://go.dev/doc/effective_go) — Go 공식 스타일 · 동시성 안내
- [Go by Example](https://gobyexample.com/) — [Goroutines](https://gobyexample.com/goroutines), [Channels](https://gobyexample.com/channels), [Select](https://gobyexample.com/select), [WaitGroups](https://gobyexample.com/waitgroups), [Worker Pools](https://gobyexample.com/worker-pools)
- [A Tour of Go — Concurrency](https://go.dev/tour/concurrency/1) — 브라우저에서 바로 돌려 보는 동시성 튜토리얼
- [Go FAQ — Why goroutines instead of threads?](https://go.dev/doc/faq#goroutines) — 고루틴 스택과 생성 비용
- [Package context](https://pkg.go.dev/context) — `WithTimeout`, `WithCancel`, `WithDeadline`
- [The Go Memory Model](https://go.dev/ref/mem) — 데이터 레이스와 happens-before
- [Go Race Detector](https://go.dev/doc/articles/race_detector) — `-race` 사용법과 비용
- [Go Blog — Pipelines and cancellation](https://go.dev/blog/pipelines) — 채널 파이프라인과 취소 패턴
- [Go 1.22 Release Notes](https://go.dev/doc/go1.22) — 루프 변수 반복별 생성 변경
- [golang.org/x/sync/errgroup](https://pkg.go.dev/golang.org/x/sync/errgroup) — 에러 전파와 취소를 묶어 주는 확장 패키지

다음 편에서는 `net/http`로 실제 URL을 병렬 점검하는 도구를 만들면서, 타임아웃 · 재시도 · 동시성 제한을 실전 형태로 다뤄 보겠습니다.
