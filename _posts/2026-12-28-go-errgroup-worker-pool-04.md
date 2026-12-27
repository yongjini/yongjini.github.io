---
layout: post
title: "[Go 실전 #4] errgroup·워커 풀·레이트 리미터·Graceful Shutdown으로 동시성 파이프라인 완성"
description: "[Go 실전 #4] errgroup으로 에러와 취소를 모으고, 채널 기반 워커 풀과 x/time/rate 레이트 리미터로 속도를 제어하며, signal.NotifyContext와 http.Server.Shutdown으로 우아한 종료를 구현합니다."
date: 2026-12-28 08:16:00 +0900
categories: ["Go"]
tags: ["Go", "errgroup", "워커풀", "레이트리미터", "GracefulShutdown", "동시성"]
image:
  path: /images/go-ep04.png
  alt: "Go 동시성 파이프라인과 토큰 버킷 레이트 리미터를 표현한 스카이 시안빛 3D 이미지"
permalink: /go-errgroup-worker-pool-04/
---

> **Go 실전 시리즈 #4** — 직전 편 [[Go 실전 #3] 에러 래핑(%w·errors.Is)과 테이블 기반 테스트·벤치마크](https://blog.hoduri.com/go-error-testing-03/)에서 에러와 테스트를 다졌고, 문법 기초는 [[Go 기초 #0] 완전 초보를 위한 기본 문법·예제 가이드](https://blog.hoduri.com/go-basics-syntax-00/), 동시성 기본은 [[Go 입문 #1] 고루틴(Goroutine)·채널(Channel)·select로 동시성 한 번에 감 잡기](https://blog.hoduri.com/go-goroutine-channel-01/), 파일 I/O·JSON·HTTP API는 [[Go 실전 #2] 파일 I/O·JSON·HTTP 서버/클라이언트로 미니 API 만들기](https://blog.hoduri.com/go-io-http-cli-02/)에서 먼저 다졌습니다.

Go 입문 편(#1)에서 고루틴·채널·select로 동시성의 감을 잡았다면, 이번 편은 **실무에서 바로 쓰는 동시성 패턴**입니다. 여러 고루틴의 에러를 한곳으로 모으는 `errgroup`, 작업을 나눠 처리하는 **워커 풀**, 초당 요청 수를 조절하는 **레이트 리미터**, 그리고 SIGTERM을 받았을 때 진행 중인 요청을 마무리하고 종료하는 **Graceful Shutdown**을 차례대로 구현합니다.

이 글의 모든 코드는 `go1.27.5`(linux/amd64)에서 실제로 실행한 결과를 그대로 실었습니다. 외부 모듈은 `golang.org/x/sync v0.25.0`(`errgroup`)과 `golang.org/x/time v0.16.0`(`rate`) 두 개입니다.

## 3줄 핵심 요약

- `errgroup.WithContext`는 여러 고루틴의 에러 중 **첫 에러를 `Wait()`로 돌려주고**, 에러가 나면 파생 `context`를 취소해 형제 고루틴까지 정리합니다. `SetLimit(n)`으로 동시 실행 수를 간단히 제한할 수 있습니다.
- 채널 기반 **워커 풀**은 고정된 N개의 워커가 `jobs` 채널을 나눠 처리하는 구조이고, `x/time/rate`의 **토큰 버킷**은 버스트를 허용하면서 초당 요청 수를 정확히 제어합니다.
- `signal.NotifyContext`로 SIGINT/SIGTERM을 context 취소로 바꾸고 `http.Server.Shutdown`으로 새 연결은 거부하되 진행 중인 요청은 끝까지 기다리게 하면 **우아한 종료**가 완성됩니다.

## 1. `errgroup` — WaitGroup에 에러 전파와 context 취소를 더하기

`sync.WaitGroup`은 "다 기다렸다"는 사실만 알려 줄 뿐, 고루틴에서 에러가 났는지, 났다면 무엇인지는 직접 채널이나 뮤텍스로 모아야 합니다. **`golang.org/x/sync/errgroup`** 은 이 반복을 없애 줍니다. `g.Go(func() error {...})`로 띄우고 `g.Wait()`가 **첫 번째 에러**를 돌려줍니다.

프로젝트를 만들고 두 모듈을 추가합니다.

```bash
mkdir async-demo && cd async-demo
go mod init async-demo
go get golang.org/x/sync@latest golang.org/x/time@latest
```

`go.mod`는 다음과 같습니다.

```text
module async-demo

go 1.27.5

require (
	golang.org/x/sync v0.25.0
	golang.org/x/time v0.16.0
)
```

예제는 `cmd/` 아래에 두고 `go run ./cmd/이름`으로 실행합니다.

```text
async-demo/
├── go.mod
└── cmd/
    ├── errgroup/main.go    errgroup.WithContext, SetLimit
    ├── workerpool/main.go  채널 기반 워커 풀
    ├── ratelimit/main.go   time.Ticker, x/time/rate 토큰 버킷
    └── graceful/main.go    signal.NotifyContext + http.Server.Shutdown
```

먼저 `errgroup.WithContext`로 "4개를 동시에 호출하다 하나가 실패하면 나머지도 정리"되는 흐름을 봅니다. `cmd/errgroup/main.go`입니다.

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"sync/atomic"
	"time"

	"golang.org/x/sync/errgroup"
)

// fetch는 ms만큼 걸리는 가짜 외부 API 호출이다.
func fetch(ctx context.Context, id string, ms int) (string, error) {
	select {
	case <-time.After(time.Duration(ms) * time.Millisecond):
		if id == "user-3" {
			return "", fmt.Errorf("fetch %s: 404 not found", id)
		}
		return fmt.Sprintf("%s OK (%dms)", id, ms), nil
	case <-ctx.Done():
		return "", fmt.Errorf("fetch %s: %w", id, ctx.Err())
	}
}

func main() {
	// 1) errgroup.WithContext — 첫 에러가 나면 ctx가 취소되어 형제 고루틴도 정리된다.
	ids := []string{"user-1", "user-2", "user-3", "user-4"}
	delays := map[string]int{"user-1": 120, "user-2": 60, "user-3": 30, "user-4": 200}
	g, ctx := errgroup.WithContext(context.Background())
	outcomes := make([]string, len(ids))

	for i, id := range ids {
		g.Go(func() error {
			msg, err := fetch(ctx, id, delays[id])
			if err != nil {
				outcomes[i] = "에러: " + err.Error()
				return err
			}
			outcomes[i] = msg
			return nil
		})
	}

	err := g.Wait()
	fmt.Println("1) errgroup.WithContext — user-3이 30ms에 실패")
	for i, id := range ids {
		fmt.Printf("   %s → %s\n", id, outcomes[i])
	}
	fmt.Println("   Wait() 반환 에러:", err)
	fmt.Println("   errors.Is(err, context.Canceled):", errors.Is(err, context.Canceled))
	fmt.Println("   ctx.Err():", ctx.Err())
	fmt.Println()

	// 2) SetLimit — 동시에 실행되는 고루틴 수를 제한한다.
	fmt.Println("2) SetLimit(2) — 작업 6개 (100ms씩)")
	var g2 errgroup.Group
	g2.SetLimit(2)
	var active, maxActive atomic.Int32
	results := make([]int, 6)
	start := time.Now()
	for i := range results {
		g2.Go(func() error {
			n := active.Add(1)
			for {
				m := maxActive.Load()
				if n <= m || maxActive.CompareAndSwap(m, n) {
					break
				}
			}
			time.Sleep(100 * time.Millisecond)
			results[i] = (i + 1) * 10
			active.Add(-1)
			return nil
		})
	}
	if err := g2.Wait(); err != nil {
		fmt.Println("   에러:", err)
	}
	fmt.Println("   결과:", results)
	fmt.Println("   최대 동시 실행 수:", maxActive.Load())
	fmt.Printf("   작업 6개 소요: %dms\n", time.Since(start).Milliseconds())
}
```

```bash
go run ./cmd/errgroup
```

실행 결과입니다. (밀리초 숫자는 실행 환경에 따라 ±수 ms 차이가 납니다.)

```text
1) errgroup.WithContext — user-3이 30ms에 실패
   user-1 → 에러: fetch user-1: context canceled
   user-2 → 에러: fetch user-2: context canceled
   user-3 → 에러: fetch user-3: 404 not found
   user-4 → 에러: fetch user-4: context canceled
   Wait() 반환 에러: fetch user-3: 404 not found
   errors.Is(err, context.Canceled): false
   ctx.Err(): context canceled

2) SetLimit(2) — 작업 6개 (100ms씩)
   결과: [10 20 30 40 50 60]
   최대 동시 실행 수: 2
   작업 6개 소요: 301ms
```

- `user-3`이 30ms에 `404 not found`로 실패하고, 그 순간 `errgroup.WithContext`가 돌려준 파생 `ctx`가 취소됩니다. 아직 `time.After`를 기다리던 `user-1`(120ms)·`user-2`(60ms)·`user-4`(200ms)는 `ctx.Done()` 분기로 깨어나 `context canceled`를 반환합니다. 요청 4개 latency 합계 410ms가 아니라 **30ms에 전체가 정리**된 셈입니다.
- `Wait()`가 돌려주는 에러는 **가장 먼저 실패한 `user-3`의 에러** 하나뿐입니다. 나머지 고루틴의 에러(`context canceled`)는 버려집니다. `errors.Is(err, context.Canceled)`가 `false`인 이유도 반환된 에러가 `context.Canceled`가 아니라 404 에러이기 때문입니다. 에러를 모두 모으고 싶다면 `errors.Join`이나 별도 슬라이스를 함께 씁니다.
- 2번 `SetLimit(2)`은 `errgroup.Group`(context 없는 버전)에 동시 실행 고루틴 수를 2로 제한했습니다. 작업 6개 × 100ms가 **2개씩 3파도**로 약 301ms 만에 끝나고 `최대 동시 실행 수: 2`가 찍힙니다. `SetLimit`을 걸면 `g.Go`가 한도에 도달했을 때 빈자리가 날 때까지 **블로킹**합니다.
- `SetLimit(n)`은 n이 음수면 무제한, 0이면 새 고루틴을 추가하지 않습니다. 고루틴이 활성인 동안에는 한도를 바꾸면 안 됩니다. 기다리지 않고 "자리가 있으면 띄우고 없으면 false"를 받으려면 `g.TryGo(f)`를 씁니다.
- `errgroup`은 panic을 복구해 주지 않습니다. 고루틴 안에서 panic이 나면 프로그램이 종료되므로, 필요하면 각 `Go` 함수 안에서 `defer recover()`를 직접 넣어야 합니다.

세 가지 도구의 차이를 정리하면 다음과 같습니다.

<div class="table-wrap" markdown="1">

| 도구 | 에러 수집 | 첫 에러 시 형제 취소 | 동시 실행 수 제한 |
| --- | --- | --- | --- |
| `sync.WaitGroup` | 직접 채널·뮤텍스로 모아야 함 | 없음 | 직접 구현 |
| `errgroup.Group` | `Wait()`가 첫 에러 반환 | 없음 | `SetLimit(n)` |
| `errgroup.WithContext` | `Wait()`가 첫 에러 반환 | 있음(파생 `ctx` 취소) | `SetLimit(n)` |

</div>

## 2. 워커 풀 — 고정된 N개 워커가 `jobs` 채널을 나눠 처리

작업이 채널로 계속 흘러 들어오거나, 워커마다 DB 커넥션·클라이언트 같은 상태를 들고 있어야 한다면 **채널 기반 워커 풀**이 잘 맞습니다. `jobs` 채널 하나를 여러 워커가 나눠 읽고, 결과는 `out` 채널로 보내는 구조입니다. 워커 N개를 `errgroup`으로 묶으면 첫 에러가 났을 때 `ctx`가 취소되어 **다른 워커도 빠져나옵니다**.

`cmd/workerpool/main.go`입니다.

```go
package main

import (
	"context"
	"fmt"
	"sort"
	"sync/atomic"
	"time"

	"golang.org/x/sync/errgroup"
)

type job struct {
	id  int
	ms  int
	bad bool
}

type result struct {
	id  int
	val int
}

// worker는 jobs 채널에서 작업을 꺼내 처리하고 결과를 out으로 보낸다.
func worker(ctx context.Context, jobs <-chan job, out chan<- result, active, maxActive *atomic.Int32) error {
	for {
		select {
		case <-ctx.Done():
			return ctx.Err()
		case j, ok := <-jobs:
			if !ok {
				return nil // jobs가 닫히면 할 일이 끝난 것
			}
			n := active.Add(1)
			for {
				m := maxActive.Load()
				if n <= m || maxActive.CompareAndSwap(m, n) {
					break
				}
			}
			time.Sleep(time.Duration(j.ms) * time.Millisecond) // 실제 작업 대신
			active.Add(-1)
			if j.bad {
				return fmt.Errorf("job %d 처리 실패", j.id)
			}
			select {
			case out <- result{id: j.id, val: j.id * j.id}:
			case <-ctx.Done():
				return ctx.Err()
			}
		}
	}
}

func run(ctx context.Context, workers int, input []job) (results []result, waitErr, ctxErr error) {
	jobs := make(chan job, len(input))
	for _, j := range input {
		jobs <- j
	}
	close(jobs)

	out := make(chan result, len(input))
	var active, maxActive atomic.Int32
	g, ctx := errgroup.WithContext(ctx)
	for range workers {
		g.Go(func() error {
			return worker(ctx, jobs, out, &active, &maxActive)
		})
	}
	waitErr = g.Wait()
	ctxErr = ctx.Err()
	close(out)
	for r := range out {
		results = append(results, r)
	}
	sort.Slice(results, func(i, j int) bool { return results[i].id < results[j].id })
	fmt.Printf("   최대 동시 처리: %d\n", maxActive.Load())
	return results, waitErr, ctxErr
}

func main() {
	// 1) 모두 성공하는 경우: 워커 3개로 작업 8개 처리
	input := make([]job, 8)
	for i := range input {
		input[i] = job{id: i + 1, ms: 50}
	}
	start := time.Now()
	fmt.Println("1) 워커 3개 · 작업 8개 (각 50ms)")
	results, err, _ := run(context.Background(), 3, input)
	ids := make([]int, len(results))
	for i, r := range results {
		ids[i] = r.id
	}
	fmt.Println("   완료된 작업 ID:", ids)
	fmt.Printf("   결과 %d건, 에러: %v, 소요: %dms\n", len(results), err, time.Since(start).Milliseconds())
	fmt.Println()

	// 2) 작업 하나가 실패하는 경우: ctx가 취소되어 다른 워커도 멈춘다
	input2 := make([]job, 8)
	for i := range input2 {
		input2[i] = job{id: i + 1, ms: 50, bad: i == 3}
	}
	fmt.Println("2) 작업 4가 실패하면")
	_, err, ctxErr := run(context.Background(), 3, input2)
	fmt.Println("   반환된 첫 에러:", err)
	fmt.Println("   ctx.Err():", ctxErr)
}
```

```bash
go run ./cmd/workerpool
```

실행 결과입니다.

```text
1) 워커 3개 · 작업 8개 (각 50ms)
   최대 동시 처리: 3
   완료된 작업 ID: [1 2 3 4 5 6 7 8]
   결과 8건, 에러: <nil>, 소요: 150ms

2) 작업 4가 실패하면
   최대 동시 처리: 3
   반환된 첫 에러: job 4 처리 실패
   ctx.Err(): context canceled
```

- 작업 8개(각 50ms)를 워커 3개가 나눠 처리해 **150ms**(3파도: 3+3+2)에 끝나고 `최대 동시 처리: 3`을 확인했습니다. `maxActive`는 `atomic.Int32`의 `CompareAndSwap`으로 최댓값을 기록한 결과입니다.
- `jobs` 채널을 다 채운 뒤 `close(jobs)`합니다. 워커는 `j, ok := <-jobs`에서 `ok == false`를 받으면 `return nil`로 정상 종료합니다. **채널을 닫는 것은 보내는 쪽(producer) 한 곳**이어야 합니다.
- 워커는 맨 위에서 `case <-ctx.Done(): return ctx.Err()`와 작업 수신을 `select`로 함께 기다립니다. 2번에서 `job 4`가 실패하면 `errgroup.WithContext`의 `ctx`가 취소되어 다른 워커도 다음 `select`에서 `context canceled`로 빠져나옵니다. `Wait()`가 돌려주는 첫 에러는 `job 4 처리 실패`입니다.
- `out` 채널은 `make(chan result, len(input))`처럼 **버퍼를 넉넉히** 잡아 두었습니다. 버퍼가 없으면 `g.Wait()` 전에 결과를 꺼내지 않으므로 워커가 블로킹되어 deadlock이 납니다. `g.Wait()`가 끝난 뒤 `close(out)`하고 range로 수거합니다.
- 결과 순서는 워커 스케줄링에 따라 달라지므로, 출력 비교를 쉽게 하려고 `sort.Slice`로 작업 ID 순 정렬했습니다.
- 예제의 `time.Sleep`은 `ctx`를 무시합니다. 실무에서는 `http.NewRequestWithContext(ctx, ...)`나 `select { case <-ctx.Done(): ... case <-time.After(...): }`처럼 **작업 도중에도 ctx를 확인**해 빨리 빠져나오게 하세요.

`errgroup.SetLimit(3)`도 고루틴 수를 제한하지만, 작업이 이미 슬라이스로 정해져 있고 각 작업이 독립적일 때 가장 간단합니다. 작업이 채널로 흐르거나 파이프라인 단계(생성 → 변환 → 저장)로 나뉜다면 워커 풀이 낫습니다.

<div class="table-wrap" markdown="1">

| 방식 | 구조 | 잘 맞는 상황 |
| --- | --- | --- |
| `errgroup.SetLimit(n)` | 작업마다 `g.Go` 호출, 한도 초과 시 블로킹 | 작업 목록이 슬라이스로 정해진 일괄 처리 |
| 채널 기반 워커 풀 | 고정 워커 N개가 `jobs` 채널 소비 | 스트리밍 작업, 단계별 파이프라인, 워커별 상태 |

</div>

## 3. 레이트 리미터 — `time.Ticker`와 `x/time/rate` 토큰 버킷

동시 요청 수를 N개로 제한해도, N개가 쉬지 않고 요청하면 1초에 수백 번을 호출하게 됩니다. 외부 API의 쿼터(예: 초당 10회)를 지키려면 **초당 요청 수**를 제어하는 레이트 리미터가 필요합니다. 가장 간단한 도구는 `time.Ticker`이고, 버스트와 동시 사용을 고려한 표준 도구는 `golang.org/x/time/rate`입니다. `cmd/ratelimit/main.go`입니다.

```go
package main

import (
	"context"
	"fmt"
	"time"

	"golang.org/x/time/rate"
)

func main() {
	// 1) time.Ticker — 일정 간격으로 하나씩 보낸다 (간단한 레이트 리미터)
	fmt.Println("1) time.NewTicker(100ms) — 5건")
	ticker := time.NewTicker(100 * time.Millisecond)
	defer ticker.Stop()
	start := time.Now()
	for i := 1; i <= 5; i++ {
		<-ticker.C
		fmt.Printf("   요청 %d 전송 (%3dms)\n", i, time.Since(start).Milliseconds())
	}
	fmt.Println()

	// 2) x/time/rate 토큰 버킷 — 초당 10개(100ms마다 1개), 버스트 2개
	fmt.Println("2) rate.NewLimiter(10, 2) — 6건")
	limiter := rate.NewLimiter(rate.Limit(10), 2)
	ctx := context.Background()
	start = time.Now()
	for i := 1; i <= 6; i++ {
		if err := limiter.Wait(ctx); err != nil {
			fmt.Println("   중단:", err)
			break
		}
		fmt.Printf("   요청 %d 전송 (%3dms, 남은 토큰 %.1f)\n", i, time.Since(start).Milliseconds(), limiter.Tokens())
	}
	fmt.Println()

	// 3) Allow() — 기다리지 않고 지금 보낼 수 있는지 즉시 확인
	fmt.Println("3) Allow() — 200ms마다 1개, 버스트 1개")
	limiter = rate.NewLimiter(rate.Every(200*time.Millisecond), 1)
	for i := 1; i <= 3; i++ {
		fmt.Printf("   즉시 전송 #%d: Allow()=%v\n", i, limiter.Allow())
	}
	time.Sleep(250 * time.Millisecond)
	fmt.Println("   250ms 뒤 Allow():", limiter.Allow())
}
```

```bash
go run ./cmd/ratelimit
```

실행 결과입니다. (밀리초 숫자는 실행 환경에 따라 ±수 ms 차이가 납니다.)

```text
1) time.NewTicker(100ms) — 5건
   요청 1 전송 (100ms)
   요청 2 전송 (200ms)
   요청 3 전송 (300ms)
   요청 4 전송 (401ms)
   요청 5 전송 (500ms)

2) rate.NewLimiter(10, 2) — 6건
   요청 1 전송 (  0ms, 남은 토큰 1.0)
   요청 2 전송 (  0ms, 남은 토큰 0.0)
   요청 3 전송 (100ms, 남은 토큰 0.0)
   요청 4 전송 (200ms, 남은 토큰 0.0)
   요청 5 전송 (300ms, 남은 토큰 0.0)
   요청 6 전송 (400ms, 남은 토큰 0.0)

3) Allow() — 200ms마다 1개, 버스트 1개
   즉시 전송 #1: Allow()=true
   즉시 전송 #2: Allow()=false
   즉시 전송 #3: Allow()=false
   250ms 뒤 Allow(): true
```

- **`time.NewTicker(100ms)`** 는 100ms마다 채널에 신호를 하나 보냅니다. `<-ticker.C`를 받은 뒤 보내면 100ms·200ms·300ms…로 정확히 일정 간격이 됩니다. 첫 틱은 간격이 지난 뒤(100ms) 옵니다. 받는 쪽이 느려 틱이 밀리면 ticker가 틱을 버릴 수 있고, 다 쓴 뒤 `ticker.Stop()`으로 리소스를 해제해야 합니다. `time.Tick(d)`은 멈출 수 없어 누수가 생길 수 있으니 반복문 밖에서는 쓰지 마세요.
- **`rate.NewLimiter(10, 2)`** 는 **초당 10개(100ms마다 1개)** 속도에 **버스트 2개**를 허용하는 토큰 버킷입니다. 처음에 토큰이 2개 있으므로 요청 1·2는 0ms에 바로 나가고, 3번째부터 100ms·200ms·300ms·400ms에 하나씩 나갑니다. 출력의 `남은 토큰`이 이를 그대로 보여 줍니다.
- **`limiter.Wait(ctx)`** 는 토큰이 생길 때까지 대기하며, `ctx`가 취소되거나 마감 시간을 넘기면 에러를 돌려줍니다. `WaitN(ctx, n)`으로 n개 토큰을 한 번에 요구할 수도 있습니다. **`Allow()`** 는 기다리지 않고 지금 보낼 수 있는지 `bool`로 즉시 답합니다(안 되면 요청을 건너뛰거나 다른 응답을 줄 때). **`Reserve()`** 는 예약 결과로 `Delay()`(얼마나 기다려야 하는지)를 주고 필요 없으면 `Cancel()`로 돌려줄 수 있습니다.
- `rate.Limiter`는 `sync.Mutex`로 보호되어 **여러 고루틴에서 동시에 써도 안전**합니다. `SetLimit`·`SetBurst`로 런타임 중 속도를 바꿀 수도 있습니다.
- `rate.Every(200 * time.Millisecond)`는 "200ms에 1개"를 `rate.Limit`(초당 5개)로 바꿔 주는 도우미입니다.
- 워커 풀과 함께 쓸 때는 워커가 요청을 보내기 직전에 `if err := limiter.Wait(ctx); err != nil { return err }` 한 줄만 넣으면 "동시 3개 + 초당 10개" 같은 조합이 됩니다.

<div class="table-wrap" markdown="1">

| 방식 | 특징 | 적합한 곳 |
| --- | --- | --- |
| `time.NewTicker(d)` | d마다 1개, 버스트 없음, 직접 `Stop()` | 단순 순차 호출의 간격 조절 |
| `rate.NewLimiter(r, b)` | 초당 r개 + 버스트 b, `Wait(ctx)`·`Allow()`·동시성 안전 | 외부 API 쿼터, HTTP 클라이언트 |
| `rate.Every(d)` | d 간격을 `Limit`으로 변환 | "N초에 1개"를 표현할 때 |

</div>

## 4. Graceful Shutdown — `signal.NotifyContext` + `http.Server.Shutdown`

서버가 SIGTERM을 받았을 때 하던 일을 뚝 끊으면, 진행 중이던 요청은 실패하고 응답을 다 보내지 못합니다. **우아한 종료**의 순서는 다음과 같습니다.

1. `signal.NotifyContext`로 SIGINT·SIGTERM을 받으면 취소되는 `ctx`를 만듭니다.
2. `ctx.Done()`이 닫히면 `srv.Shutdown(타임아웃 ctx)`을 호출합니다 — 새 연결은 거부하고, 유휴 연결은 닫고, **진행 중인 요청이 끝나기를 기다립니다**.
3. `Shutdown`이 돌려주기 전에 `Serve`는 이미 `http.ErrServerClosed`로 반환합니다.
4. 마감 시간이 지나면 `Shutdown`이 `context.DeadlineExceeded`를 돌려주므로, 그때 `srv.Close()`로 강제 종료합니다.

`cmd/graceful/main.go`입니다. 실제 로컬 HTTP 서버를 띄우고 `/slow` 요청이 처리 중일 때 자기 프로세스에 SIGTERM을 보내, 그 요청이 정상 응답을 받고 끝나는지 확인합니다.

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"io"
	"net"
	"net/http"
	"os"
	"os/signal"
	"strings"
	"syscall"
	"time"
)

func main() {
	// 1) signal.NotifyContext — SIGINT/SIGTERM이 오면 ctx가 취소된다.
	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer stop()

	// 2) 진행 중인 요청을 흉내 내는 /slow 핸들러와 즉시 응답하는 /fast 핸들러
	started := make(chan struct{}, 1)
	mux := http.NewServeMux()
	mux.HandleFunc("/slow", func(w http.ResponseWriter, r *http.Request) {
		select {
		case started <- struct{}{}:
		default:
		}
		time.Sleep(300 * time.Millisecond) // 진행 중인 요청
		fmt.Fprintln(w, "slow response done")
	})
	mux.HandleFunc("/fast", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintln(w, "fast response done")
	})

	ln, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		panic(err)
	}
	srv := &http.Server{Handler: mux}
	go func() {
		if err := srv.Serve(ln); err != nil && !errors.Is(err, http.ErrServerClosed) {
			panic(err)
		}
	}()
	base := "http://" + ln.Addr().String()
	fmt.Println("server listening:", base)

	// 3) 클라이언트가 /slow 요청을 보내고, 핸들러가 시작되면 SIGTERM을 보낸다.
	reqDone := make(chan string, 1)
	go func() {
		resp, err := http.Get(base + "/slow")
		if err != nil {
			reqDone <- "요청 실패: " + err.Error()
			return
		}
		defer resp.Body.Close()
		body, _ := io.ReadAll(resp.Body)
		reqDone <- fmt.Sprintf("응답 %d: %s", resp.StatusCode, strings.TrimSpace(string(body)))
	}()
	go func() {
		<-started
		fmt.Println("in-flight 요청 도착 → SIGTERM 전송")
		syscall.Kill(os.Getpid(), syscall.SIGTERM)
	}()

	// 4) 신호를 기다렸다가 Shutdown: 새 연결은 거부하고 진행 중인 요청은 끝까지 기다린다.
	<-ctx.Done()
	stop() // 두 번째 신호부터는 기본 동작(즉시 종료)으로 되돌린다
	fmt.Println("SIGTERM 수신 → Shutdown 시작")

	shutdownCtx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
	defer cancel()
	if err := srv.Shutdown(shutdownCtx); err != nil {
		fmt.Println("Shutdown 오류:", err)
	}
	fmt.Println("in-flight:", <-reqDone)

	if _, err := http.Get(base + "/fast"); err != nil {
		fmt.Println("종료 후 새 요청 차단됨:", err != nil)
	}
	fmt.Println("Shutdown 완료 → 정상 종료")
}
```

```bash
go run ./cmd/graceful
```

실행 결과입니다. (포트 번호는 실행할 때마다 달라집니다.)

```text
server listening: http://127.0.0.1:34405
in-flight 요청 도착 → SIGTERM 전송
SIGTERM 수신 → Shutdown 시작
in-flight: 응답 200: slow response done
종료 후 새 요청 차단됨: true
Shutdown 완료 → 정상 종료
```

- `signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)`는 SIGINT(Ctrl+C)와 SIGTERM이 오면 `ctx`를 취소합니다. 예제에서는 `syscall.Kill(os.Getpid(), syscall.SIGTERM)`으로 배포 환경에서 오는 신호를 재현했습니다.
- `<-ctx.Done()` 뒤 `stop()`을 부르면 시그널 처리가 해제되어, 두 번째 신호부터는 기본 동작(즉시 종료)이 됩니다. `defer stop()`도 반드시 붙여 리소스를 해제합니다.
- `srv.Shutdown(shutdownCtx)`는 `context.WithTimeout(..., 2초)`로 마감 시간을 걸었습니다. 호출 시점에 `/slow` 핸들러가 300ms sleep 중이었는데도 **`응답 200: slow response done`** 이 그대로 돌아왔습니다 — 진행 중인 요청을 끊지 않았다는 뜻입니다.
- `Shutdown`이 끝난 뒤 `/fast`로 새 요청을 보내면 `종료 후 새 요청 차단됨: true`처럼 연결이 거부됩니다. 리스너를 이미 닫았기 때문입니다.
- `Shutdown`은 진행 중인 요청의 context를 자동으로 취소하지 않습니다. 아주 긴 핸들러(스트리밍, 긴 쿼리)가 있다면 `srv.RegisterOnShutdown`에 취소 함수를 등록하거나 핸들러가 별도 종료 신호를 함께 확인하게 설계하세요. WebSocket처럼 **하이재킹(hijacked)된 연결**은 `Shutdown`이 기다리지도 닫지도 않으므로 `RegisterOnShutdown`으로 따로 알려야 합니다.
- 워커 풀에도 같은 패턴을 씁니다. `NotifyContext`의 `ctx`를 워커에 넘기면 `ctx.Done()`으로 모두 빠져나오고, producer는 `ctx.Done()`을 보고 더 이상 작업을 보내지 않은 뒤 `close(jobs)` → `g.Wait()`로 수거합니다.

## 5. `go vet`과 `-race`로 동시성 코드 검증하기

동시성 코드는 컴파일이 돼도 레이스(데이터 경합)가 숨어 있기 쉽습니다. `go vet ./...`은 의심스러운 패턴을 정적으로 잡아 주고, **`-race`** 는 실행 중에 메모리 접근을 추적해 레이스를 보고합니다. 로컬 C 컴파일러가 필요하며, 첫 실행은 race 런타임 빌드 때문에 느립니다.

```bash
go vet ./...
go run -race ./cmd/workerpool
```

실행 결과입니다. (`go vet`은 아무 출력 없이 통과했고, 아래는 `-race` 실행 결과입니다.)

```text
1) 워커 3개 · 작업 8개 (각 50ms)
   최대 동시 처리: 3
   완료된 작업 ID: [1 2 3 4 5 6 7 8]
   결과 8건, 에러: <nil>, 소요: 151ms

2) 작업 4가 실패하면
   최대 동시 처리: 3
   반환된 첫 에러: job 4 처리 실패
   ctx.Err(): context canceled
```

- `-race`는 공유 변수에 대한 동시 읽기/쓰기를 감시합니다. 예제의 `active`·`maxActive`는 `atomic.Int32`로, `results[i]`는 고루틴마다 서로 다른 인덱스로만 써서 레이스 경고 없이 통과했습니다.
- 반대로 뮤텍스 없이 일반 `int`를 여러 고루틴에서 `++`하면 `WARNING: DATA RACE`가 찍힙니다. 테스트에도 `go test -race ./...`를 붙여 두면 회귀를 빨리 잡을 수 있습니다.
- `-race`는 동작을 조금 느리게 만들지만, `time.Sleep` 기반 대기는 그대로 지켜지므로 위 결과도 151ms로 거의 같습니다.

## 6. 공식 문서 링크

- [errgroup — pkg.go.dev](https://pkg.go.dev/golang.org/x/sync/errgroup) — `WithContext`, `Group.Go`, `SetLimit`, `TryGo`, `Wait`
- [sync — pkg.go.dev](https://pkg.go.dev/sync) — `WaitGroup`, `Mutex`, `atomic`
- [time.Ticker — pkg.go.dev](https://pkg.go.dev/time#Ticker) — `NewTicker`, `Stop`, 틱 버리기 동작
- [rate — pkg.go.dev](https://pkg.go.dev/golang.org/x/time/rate) — `NewLimiter`, `Wait`, `WaitN`, `Allow`, `Reserve`, `Every`
- [os/signal.NotifyContext — pkg.go.dev](https://pkg.go.dev/os/signal#NotifyContext) — 시그널을 context 취소로 변환
- [net/http.Server.Shutdown — pkg.go.dev](https://pkg.go.dev/net/http#Server.Shutdown) — 유휴 연결 닫기, 진행 중 요청 대기, `RegisterOnShutdown`
- [Data Race Detector — The Go Programming Language](https://go.dev/doc/articles/race_detector) — `-race` 사용법과 해석

다음 편(#5 DB·영속화)에서는 `database/sql`과 SQLite로 Todo API를 업그레이드하며, 이번에 만든 `ctx` 전달·에러 전파·우아한 종료 패턴을 DB 쿼리와 커넥션 풀에 그대로 이어 갑니다.

## 오늘의 실무 포인트

1. **에러가 나면 형제 고루틴도 멈춰야 한다면 `errgroup.WithContext`** — `Wait()`는 첫 에러만 돌려주므로, 모든 에러가 필요하면 `errors.Join`이나 별도 슬라이스를 함께 쓴다.
2. **동시 실행 수는 `SetLimit` 또는 워커 풀로** — 작업이 슬라이스면 `SetLimit(n)`, 작업이 채널로 흐르거나 워커별 상태가 있으면 채널 기반 워커 풀을 쓴다.
3. **채널 닫기는 producer 한 곳에서** — `close(jobs)` 뒤 워커는 `j, ok := <-jobs`로 `ok == false`를 확인해 정상 종료한다. 결과 채널은 버퍼를 두거나 별도 goroutine으로 수거해 deadlock을 막는다.
4. **레이트 리미터는 `x/time/rate`** — `rate.NewLimiter(초당수, 버스트)`의 `Wait(ctx)`로 대기하고, 즉시 판단이 필요하면 `Allow()`를 쓴다. `Limiter`는 동시 사용에 안전하다.
5. **종료는 `NotifyContext` → `Shutdown` → 타임아웃 → `Close`** — `Shutdown(ctx)`에 반드시 타임아웃을 걸고, 만료 시 `srv.Close()`로 강제 종료한다. `stop()`·`defer cancel()`로 리소스도 정리한다.
6. **동시성 코드는 `go vet`과 `-race`로** — 공유 상태는 `atomic`이나 채널로만 만지고, 테스트·실행을 `-race`로 한 번은 통과시킨다.

## 자주 묻는 질문 (FAQ)

### Q. `errgroup`과 워커 풀 중 무엇을 써야 하나요?

작업 목록이 이미 슬라이스로 정해져 있고 각 작업을 독립적으로 실행해도 된다면 `errgroup.SetLimit(n)`이 가장 간단합니다. 작업이 채널로 계속 들어오거나, 백프레셔·파이프라인 단계·워커별 상태(커넥션 등)가 필요하면 채널 기반 워커 풀이 적합합니다.

### Q. `rate.Limiter`의 `Wait(ctx)`가 에러를 돌려주는 경우는 언제인가요?

요청한 토큰 수가 버스트 크기를 넘거나, `ctx`가 취소되거나, 기다려야 할 시간이 `ctx`의 마감 시간을 넘으면 에러를 반환합니다. 기다리지 않고 보낼 수 있는지만 확인하려면 `Allow()`를, 예약 후 취소하려면 `Reserve()`를 쓰면 됩니다.

### Q. `http.Server.Shutdown`이 끝나지 않고 계속 걸려 있으면 어떻게 하나요?

`Shutdown(ctx)`에 넘긴 context에 타임아웃(`context.WithTimeout`)을 걸고, 그 ctx가 만료되어 `Shutdown`이 에러를 반환하면 `srv.Close()`로 남은 연결을 강제로 닫습니다. `Shutdown`은 진행 중인 핸들러의 `r.Context()`를 자동으로 취소하지 않으므로, 아주 긴 요청은 `RegisterOnShutdown`으로 별도 종료 신호를 받아 빨리 정리하게 설계하세요.
