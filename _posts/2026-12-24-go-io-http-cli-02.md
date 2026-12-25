---
layout: post
title: "[Go 실전 #2] 파일 I/O·JSON·HTTP 서버/클라이언트로 미니 API 만들기"
description: "[Go 실전 #2] Go 표준 라이브러리만으로 파일 I/O, JSON 직렬화, net/http 서버·클라이언트를 익히고 Todo REST API 미니 프로젝트를 완성합니다. 타임아웃 있는 HTTP 클라이언트와 httptest 자동 테스트까지 실행 결과와 함께 다룹니다."
date: 2026-12-24 21:21:00 +0900
categories: ["Go"]
tags: ["Go", "파일IO", "JSON", "net/http", "REST", "API"]
image:
  path: /images/go-io-http-02.png
---

> **Go 실전 시리즈 #2** — 문법 기초는 [[Go 기초 #0] 완전 초보를 위한 기본 문법·예제 가이드](/go-basics-syntax-00/), 동시성은 [[Go 입문 #1] 고루틴(Goroutine)·채널(Channel)·select로 동시성 한 번에 감 잡기](/go-goroutine-channel-01/)에서 먼저 다졌습니다.

1편에서 고루틴과 채널을 봤다면, 이제 실제 서비스가 늘 하는 네 가지를 해 볼 차례입니다. **파일을 읽고 쓰고**, **JSON으로 주고받고**, **HTTP 서버와 클라이언트를 만들고**, **그 셋을 합쳐 Todo REST API**로 마무리합니다. Go는 이 네 가지가 모두 **표준 라이브러리**에 들어 있어서 외부 모듈 없이도 바로 동작하는 API 서버를 만들 수 있습니다.

이 글의 모든 코드는 `go1.27.5`에서 실제로 실행해 확인한 결과를 그대로 실었습니다. 예제에서는 흐름을 짧게 보이려고 오류를 `panic`으로 처리한 부분이 있는데, 실제 코드에서는 `err`를 호출자에게 `return`하거나 `log.Fatal`로 처리하세요.

## 1. 파일 읽기·쓰기 — `os.WriteFile`, `os.ReadFile`, `bufio.Scanner`

Go에는 예외(exception)가 없습니다. 파일 열기·읽기·쓰기 함수는 모두 결과와 함께 `error`를 돌려주고, `if err != nil`로 바로 확인합니다. 자주 쓰는 네 가지를 표로 정리하면 다음과 같습니다.

<div class="table-wrap" markdown="1">

| 하고 싶은 일 | 함수 | 비고 |
| --- | --- | --- |
| 파일 전체 쓰기 | `os.WriteFile(name, data, 0644)` | 없으면 생성, 있으면 덮어쓰기 |
| 파일 전체 읽기 | `os.ReadFile(name)` | `[]byte`와 `error` 반환 |
| 한 줄씩 읽기 | `bufio.NewScanner(file)` | 기본 최대 토큰 64KB |
| 이어 쓰기 | `os.OpenFile`에 `os.O_APPEND`와 `os.O_WRONLY` 옵션 | `fmt.Fprintln`로 한 줄 추가 |

</div>

```go
package main

import (
	"bufio"
	"fmt"
	"os"
)

func main() {
	// 1) 한 번에 쓰기 (권한 0644: 소유자 읽기·쓰기, 그 외 읽기)
	err := os.WriteFile("notes.txt", []byte("첫 줄: Go 파일 I/O\n두 번째 줄: bufio.Scanner\n세 번째 줄: os.ReadFile\n"), 0644)
	if err != nil {
		panic(err)
	}

	// 2) 한 번에 읽기
	data, err := os.ReadFile("notes.txt")
	if err != nil {
		panic(err)
	}
	fmt.Printf("전체 바이트: %d, 글자 수: %d\n", len(data), len([]rune(string(data))))

	// 3) 한 줄씩 읽기
	f, err := os.Open("notes.txt")
	if err != nil {
		panic(err)
	}
	defer f.Close()

	sc := bufio.NewScanner(f)
	line := 1
	for sc.Scan() {
		fmt.Printf("%d: %s\n", line, sc.Text())
		line++
	}
	if err := sc.Err(); err != nil {
		panic(err)
	}

	// 4) 이어 쓰기
	af, err := os.OpenFile("notes.txt", os.O_APPEND|os.O_WRONLY, 0644)
	if err != nil {
		panic(err)
	}
	defer af.Close()
	fmt.Fprintln(af, "네 번째 줄: 추가됨")

	// 5) 없는 파일
	if _, err := os.ReadFile("missing.txt"); err != nil {
		fmt.Println("없는 파일:", err)
	}

	// 6) Scanner 기본 최대 토큰(64KB)보다 긴 줄
	long := make([]byte, 70_000)
	for i := range long {
		long[i] = 'a'
	}
	if err := os.WriteFile("long.txt", long, 0644); err != nil {
		panic(err)
	}
	lf, _ := os.Open("long.txt")
	defer lf.Close()
	sc2 := bufio.NewScanner(lf)
	fmt.Println("긴 줄 읽기 성공?", sc2.Scan())
	if err := sc2.Err(); err != nil {
		fmt.Println("긴 줄 오류:", err)
	}
}
```

실행 결과입니다.

```text
전체 바이트: 81, 글자 수: 57
1: 첫 줄: Go 파일 I/O
2: 두 번째 줄: bufio.Scanner
3: 세 번째 줄: os.ReadFile
없는 파일: open missing.txt: no such file or directory
긴 줄 읽기 성공? false
긴 줄 오류: bufio.Scanner: token too long
```

`notes.txt`에는 이어 쓰기로 넣은 네 번째 줄까지 남습니다.

```text
첫 줄: Go 파일 I/O
두 번째 줄: bufio.Scanner
세 번째 줄: os.ReadFile
네 번째 줄: 추가됨
```

여기서 기억할 점:

- `os.WriteFile`의 세 번째 인자 `0644`는 **파일을 새로 만들 때만** 적용되고, 기존 파일의 권한은 바꾸지 않습니다. 실제 권한은 프로세스의 umask가 한 번 더 걸립니다.
- `len(data)`는 바이트 수, `len([]rune(string(data)))`는 글자 수입니다. 한글은 UTF-8에서 글자당 3바이트라 둘이 다릅니다.
- `bufio.Scanner`는 줄을 하나씩 꺼내 메모리를 아낍니다. 대신 **기본 최대 토큰 크기가 64KB**라서 그보다 긴 줄을 만나면 `Scan()`이 `false`를 돌려주고 `sc.Err()`에 `bufio.Scanner: token too long`이 들어옵니다. 큰 줄을 읽어야 하면 `sc.Buffer(make([]byte, 0, 64*1024), 1<<20)`처럼 버퍼를 키우세요.
- `defer f.Close()`는 함수가 끝날 때 파일을 닫아 줍니다. `os.Open` 바로 다음 줄에 두는 습관이 좋습니다.
- 없는 파일인지 분기하고 싶으면 `errors.Is(err, os.ErrNotExist)`를 씁니다. 읽기만 하고 통째로 쓰지 않는 파일은 `os.ReadFile` 하나면 충분합니다.

## 2. JSON 다루기 — `encoding/json`만으로 구조체 ↔ JSON

Go는 표준 라이브러리의 `encoding/json`만으로 구조체를 JSON으로 바꾸고 다시 구조체로 되돌릴 수 있습니다. 구조체 필드의 **태그**로 JSON 키 이름과 옵션을 정합니다.

```go
package main

import (
	"encoding/json"
	"fmt"
	"os"
)

type Book struct {
	Title    string   `json:"title"`
	Author   string   `json:"author"`
	Pages    int      `json:"pages"`
	Tags     []string `json:"tags"`
	Finished bool     `json:"finished,omitempty"`
}

func main() {
	books := []Book{
		{Title: "The Rust Programming Language", Author: "Steve Klabnik", Pages: 560, Tags: []string{"rust", "book"}, Finished: true},
		{Title: "Programming Go", Author: "Alan Donovan", Pages: 380, Tags: []string{"go"}},
	}

	// 쓰기: 구조체 → JSON(들여쓰기) → 파일
	data, err := json.MarshalIndent(books, "", "  ")
	if err != nil {
		panic(err)
	}
	if err := os.WriteFile("books.json", data, 0644); err != nil {
		panic(err)
	}
	fmt.Println(string(data))

	// 읽기: 파일 → JSON 문자열 → []Book
	raw, err := os.ReadFile("books.json")
	if err != nil {
		panic(err)
	}
	var loaded []Book
	if err := json.Unmarshal(raw, &loaded); err != nil {
		panic(err)
	}
	for _, b := range loaded {
		fmt.Printf("%s / %s / %d쪽 / 완료=%v\n", b.Title, b.Author, b.Pages, b.Finished)
	}

	// 없는 필드는 제로값으로 채워진다
	var partial Book
	if err := json.Unmarshal([]byte(`{"title":"JSON 입문","pages":120}`), &partial); err != nil {
		panic(err)
	}
	fmt.Printf("partial: %+v\n", partial)

	// map[string]any로 유연하게 읽기 — 숫자는 float64로 들어온다
	var m map[string]any
	if err := json.Unmarshal([]byte(`{"title":"JSON","pages":42}`), &m); err != nil {
		panic(err)
	}
	fmt.Printf("title=%v pages=%v (%T)\n", m["title"], m["pages"], m["pages"])

	// 타입이 틀리면 오류 메시지에 필드와 위치가 나온다
	var wrong Book
	err = json.Unmarshal([]byte(`{"title":"x","pages":"많이"}`), &wrong)
	fmt.Println("타입 오류:", err)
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
    ]
  }
]
The Rust Programming Language / Steve Klabnik / 560쪽 / 완료=true
Programming Go / Alan Donovan / 380쪽 / 완료=false
partial: {Title:JSON 입문 Author: Pages:120 Tags:[] Finished:false}
title=JSON pages=42 (float64)
타입 오류: json: cannot unmarshal string into Go struct field Book.pages of type int
```

여기서 기억할 점:

- 구조체 태그 `json:"title"`은 JSON 키 이름을 정합니다. `json:"finished,omitempty"`의 `omitempty`는 필드가 제로값(`false`, `0`, `""`, `nil`)일 때 키 자체를 생략합니다. 위 출력에서 두 번째 책에 `"finished"`가 없는 이유입니다.
- `encoding/json`은 **내보내는 필드(대문자로 시작)**만 다룹니다. 소문자로 시작하는 필드는 조용히 무시되니 주의하세요.
- `json.Marshal`은 한 줄짜리 압축 JSON을, `json.MarshalIndent(v, "", "  ")`는 사람이 읽기 좋은 JSON을 만듭니다. 반대 방향은 `json.Unmarshal(data, &v)`입니다.
- JSON에 없는 필드는 오류가 아니라 제로값으로 채워집니다. 반대로 JSON에 모르는 키가 있어도 기본은 무시됩니다. 엄격하게 검사하고 싶으면 `dec := json.NewDecoder(r); dec.DisallowUnknownFields()`를 씁니다.
- `map[string]any`로 받으면 JSON 숫자가 모두 `float64`로 들어옵니다. 큰 정수는 정밀도가 떨어질 수 있으니 정확한 타입이 필요하면 구조체나 `json.Number`를 쓰세요.
- 타입이 틀리면 마지막 출력처럼 어느 필드가 왜 틀렸는지 알려 줍니다.
- HTTP에서 요청 본문을 읽을 때는 `json.NewDecoder(r.Body).Decode(&v)`, 응답을 쓸 때는 `json.NewEncoder(w).Encode(v)`가 편합니다. 메모리에 다 올리지 않고 스트림으로 바로 처리하기 때문입니다.

## 3. HTTP 클라이언트 & 서버 — `net/http`

`net/http` 하나로 서버와 클라이언트를 모두 만들 수 있습니다. 먼저 연습용 모듈과 폴더를 만듭니다.

```bash
mkdir http-demo && cd http-demo
go mod init http-demo
mkdir server client
```

### 3.1 최소 HTTP 서버 — GET은 JSON, POST는 에코

Go 1.22부터 `ServeMux`의 패턴에 **메서드와 경로**를 함께 쓸 수 있습니다(`"GET /hello"`). 핸들러 함수는 항상 `func(w http.ResponseWriter, r *http.Request)` 시그니처를 가집니다.

```go
package main

import (
	"encoding/json"
	"log"
	"net/http"
)

func main() {
	mux := http.NewServeMux()

	// Go 1.22+ 부터 메서드와 경로 패턴을 한 줄로 쓸 수 있다
	mux.HandleFunc("GET /hello", func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("Content-Type", "application/json; charset=utf-8")
		json.NewEncoder(w).Encode(map[string]string{"message": "hello, go"})
	})

	mux.HandleFunc("POST /echo", func(w http.ResponseWriter, r *http.Request) {
		var in struct {
			Name string `json:"name"`
			Role string `json:"role"`
		}
		if err := json.NewDecoder(r.Body).Decode(&in); err != nil {
			http.Error(w, "invalid JSON", http.StatusBadRequest)
			return
		}
		w.Header().Set("Content-Type", "application/json; charset=utf-8")
		w.WriteHeader(http.StatusCreated)
		json.NewEncoder(w).Encode(in)
	})

	log.Println("listening on :8080")
	log.Fatal(http.ListenAndServe(":8080", mux))
}
```

실행합니다.

```bash
go run ./server
```

```text
2026/12/24 21:44:15 listening on :8080
```

다른 터미널에서 `curl`로 확인한 결과입니다.

```bash
curl -s http://127.0.0.1:8080/hello
curl -s -X POST http://127.0.0.1:8080/echo -H 'Content-Type: application/json' -d '{"name":"yongjin","role":"admin"}'
```

```text
{"message":"hello, go"}
{"name":"yongjin","role":"admin"}
```

### 3.2 Go HTTP 클라이언트 — GET과 POST JSON

이번에는 Go 코드로 같은 서버를 호출합니다.

```go
package main

import (
	"bytes"
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"time"
)

func main() {
	client := &http.Client{Timeout: 5 * time.Second}

	// GET
	resp, err := client.Get("http://127.0.0.1:8080/hello")
	if err != nil {
		panic(err)
	}
	defer resp.Body.Close()
	body, _ := io.ReadAll(resp.Body)
	fmt.Printf("GET /hello -> %d %s", resp.StatusCode, body)

	// POST JSON
	payload, _ := json.Marshal(map[string]string{"name": "yongjin", "role": "admin"})
	resp2, err := client.Post("http://127.0.0.1:8080/echo", "application/json", bytes.NewReader(payload))
	if err != nil {
		panic(err)
	}
	defer resp2.Body.Close()
	body2, _ := io.ReadAll(resp2.Body)
	fmt.Printf("POST /echo -> %d %s", resp2.StatusCode, body2)
}
```

실행 결과입니다(서버는 켜 둔 상태).

```bash
go run ./client
```

```text
GET /hello -> 200 {"message":"hello, go"}
POST /echo -> 201 {"name":"yongjin","role":"admin"}
```

클라이언트에서 꼭 지켜야 할 것:

- **타임아웃이 있는 `http.Client`를 만드세요.** `http.Get` 같은 패키지 함수나 `http.DefaultClient`는 타임아웃이 없어서, 상대 서버가 응답하지 않으면 요청이 끝없이 매달릴 수 있습니다. 위처럼 `&http.Client{Timeout: 5 * time.Second}`를 만들어 쓰는 습관이 좋습니다.
- **`resp.Body.Close()`는 `defer`로 항상 닫습니다.** 닫지 않으면 연결이 재사용되지 않고 누수가 납니다. 본문은 `io.ReadAll(resp.Body)`로 읽은 뒤 닫습니다.
- **상태 코드를 확인하세요.** `client.Get`은 404·500도 `err == nil`로 돌려줍니다. `resp.StatusCode`를 보고 성공(2xx)이 아니면 오류로 처리해야 합니다.
- `client.Post(url, contentType, body)`는 `Content-Type` 헤더를 같이 넣어 주는 편의 함수입니다. 헤더를 더 세밀하게 다루려면 `http.NewRequest`로 요청을 만든 뒤 `client.Do(req)`를 씁니다. PUT·DELETE도 같은 방식이고, `bytes.NewReader(payload)` 대신 `strings.NewReader(...)`나 `json.NewEncoder`로 요청 본문을 만들 수 있습니다.
- 서버 쪽에서 `w.WriteHeader(http.StatusCreated)`를 부르기 전에 `Content-Type` 헤더를 설정해야 한다는 점도 기억하세요. 헤더는 `WriteHeader` 이후에는 바뀌지 않습니다.

## 4. 미니 프로젝트 — 표준 라이브러리만으로 Todo REST API

이제 파일 저장 + JSON + `net/http`를 합쳐 봅니다. 외부 모듈 없이 표준 라이브러리만 쓰는 Todo REST API입니다. `todos.json`에 데이터를 저장하고, 서버를 껐다 켜도 목록이 남습니다.

```bash
mkdir todo-api && cd todo-api
go mod init todo-api
```

API는 세 가지입니다.

<div class="table-wrap" markdown="1">

| 메서드 · 경로 | 요청 본문 | 응답 |
| --- | --- | --- |
| `GET /todos` | 없음 | `200`, Todo 배열(JSON) |
| `POST /todos` | `{"title":"할 일"}` | `201`, 생성된 Todo / `400` 오류 |
| `POST /todos/{id}/done` | 없음 | `200`, 완료된 Todo / `404` 오류 |

</div>

`main.go` 전체 코드입니다.

```go
package main

import (
	"encoding/json"
	"errors"
	"fmt"
	"log"
	"net/http"
	"os"
	"strconv"
	"sync"
)

type Todo struct {
	ID    int    `json:"id"`
	Title string `json:"title"`
	Done  bool   `json:"done"`
}

type Store struct {
	mu    sync.Mutex
	path  string
	items []Todo
	next  int
}

func NewStore(path string) (*Store, error) {
	s := &Store{path: path, next: 1}
	data, err := os.ReadFile(path)
	if errors.Is(err, os.ErrNotExist) {
		return s, nil // 첫 실행: 빈 목록으로 시작
	}
	if err != nil {
		return nil, err
	}
	if err := json.Unmarshal(data, &s.items); err != nil {
		return nil, err
	}
	for _, t := range s.items {
		if t.ID >= s.next {
			s.next = t.ID + 1
		}
	}
	return s, nil
}

func (s *Store) save() error {
	data, err := json.MarshalIndent(s.items, "", "  ")
	if err != nil {
		return err
	}
	return os.WriteFile(s.path, data, 0644)
}

func (s *Store) List() []Todo {
	s.mu.Lock()
	defer s.mu.Unlock()
	out := make([]Todo, len(s.items))
	copy(out, s.items)
	return out
}

func (s *Store) Add(title string) (Todo, error) {
	s.mu.Lock()
	defer s.mu.Unlock()
	if title == "" {
		return Todo{}, errors.New("title is required")
	}
	t := Todo{ID: s.next, Title: title}
	s.next++
	s.items = append(s.items, t)
	return t, s.save()
}

func (s *Store) Done(id int) (Todo, error) {
	s.mu.Lock()
	defer s.mu.Unlock()
	for i := range s.items {
		if s.items[i].ID == id {
			s.items[i].Done = true
			return s.items[i], s.save()
		}
	}
	return Todo{}, fmt.Errorf("todo %d not found", id)
}

func writeJSON(w http.ResponseWriter, status int, v any) {
	w.Header().Set("Content-Type", "application/json; charset=utf-8")
	w.WriteHeader(status)
	json.NewEncoder(w).Encode(v)
}

func newMux(store *Store) *http.ServeMux {
	mux := http.NewServeMux()

	mux.HandleFunc("GET /todos", func(w http.ResponseWriter, r *http.Request) {
		writeJSON(w, http.StatusOK, store.List())
	})

	mux.HandleFunc("POST /todos", func(w http.ResponseWriter, r *http.Request) {
		var in struct {
			Title string `json:"title"`
		}
		body := http.MaxBytesReader(w, r.Body, 1<<20) // 본문 최대 1MB
		if err := json.NewDecoder(body).Decode(&in); err != nil {
			writeJSON(w, http.StatusBadRequest, map[string]string{"error": "invalid JSON"})
			return
		}
		t, err := store.Add(in.Title)
		if err != nil {
			writeJSON(w, http.StatusBadRequest, map[string]string{"error": err.Error()})
			return
		}
		writeJSON(w, http.StatusCreated, t)
	})

	mux.HandleFunc("POST /todos/{id}/done", func(w http.ResponseWriter, r *http.Request) {
		id, err := strconv.Atoi(r.PathValue("id"))
		if err != nil {
			writeJSON(w, http.StatusBadRequest, map[string]string{"error": "invalid id"})
			return
		}
		t, err := store.Done(id)
		if err != nil {
			writeJSON(w, http.StatusNotFound, map[string]string{"error": err.Error()})
			return
		}
		writeJSON(w, http.StatusOK, t)
	})

	return mux
}

func main() {
	store, err := NewStore("todos.json")
	if err != nil {
		log.Fatal(err)
	}
	log.Println("Todo API listening on :8080")
	log.Fatal(http.ListenAndServe(":8080", newMux(store)))
}
```

실행합니다.

```bash
go run .
```

```text
2026/12/24 21:44:29 Todo API listening on :8080
```

다른 터미널에서 순서대로 요청을 보내 봅니다.

```bash
curl -s http://127.0.0.1:8080/todos
curl -s -X POST http://127.0.0.1:8080/todos -H 'Content-Type: application/json' -d '{"title":"우유 사기"}'
curl -s -X POST http://127.0.0.1:8080/todos -H 'Content-Type: application/json' -d '{"title":"Rust 복습"}'
curl -s http://127.0.0.1:8080/todos
curl -s -X POST http://127.0.0.1:8080/todos/1/done
curl -s http://127.0.0.1:8080/todos
```

```text
[]
{"id":1,"title":"우유 사기","done":false}
{"id":2,"title":"Rust 복습","done":false}
[{"id":1,"title":"우유 사기","done":false},{"id":2,"title":"Rust 복습","done":false}]
{"id":1,"title":"우유 사기","done":true}
[{"id":1,"title":"우유 사기","done":true},{"id":2,"title":"Rust 복습","done":false}]
```

잘못된 요청은 상태 코드와 함께 `{"error":"..."}` JSON을 돌려줍니다. `-w` 옵션으로 상태 코드를 같이 찍어 봤습니다.

```bash
curl -s -w ' [%{http_code}]\n' -X POST http://127.0.0.1:8080/todos -H 'Content-Type: application/json' -d '{"title":""}'
curl -s -w ' [%{http_code}]\n' -X POST http://127.0.0.1:8080/todos -H 'Content-Type: application/json' -d '{bad'
curl -s -w ' [%{http_code}]\n' -X POST http://127.0.0.1:8080/todos/99/done
```

```text
{"error":"title is required"} [400]
{"error":"invalid JSON"} [400]
{"error":"todo 99 not found"} [404]
```

서버가 저장한 `todos.json`은 다음과 같습니다.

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
  }
]
```

서버를 껐다가 다시 켜고 `GET /todos`를 부르면 위 목록이 그대로 돌아오고, 새 할 일은 `#3`으로 이어집니다. `NewStore`가 시작할 때 파일을 읽고 `next`를 `최대 ID + 1`로 맞춰 두기 때문입니다.

### 코드에서 짚어 둘 다섯 가지

1. **저장소를 구조체로 분리** — `Store`가 데이터(`items`)와 다음 번호(`next`), 파일 경로(`path`)를 들고 있습니다. `os.ReadFile`이 `os.ErrNotExist`면 첫 실행으로 보고 빈 목록으로 시작합니다. `errors.Is`로 감싸진 오류도 판별할 수 있습니다.
2. **동시 요청 대비** — `net/http`는 요청마다 고루틴을 하나씩 띄웁니다(1편의 고루틴이 여기서 쓰입니다). 그래서 `Store`의 메서드는 `sync.Mutex`로 잠그고, 목록을 돌려줄 때는 복사본을 만들어 잠금 밖에서 안전하게 쓰도록 했습니다. `go run -race .`로 실행해 동시 요청을 보내도 레이스 경고가 나지 않습니다.
3. **저장은 읽기 쉬운 JSON으로** — `save()`가 `json.MarshalIndent`로 `todos.json`을 씁니다. 데이터가 많아지면 매 요청마다 전체 파일을 쓰는 방식은 느려지므로, 그때는 SQLite 같은 저장소로 바꾸는 게 좋습니다.
4. **테스트하기 좋은 구조** — 라우팅을 `newMux(store)`로 빼 두면 `main` 없이도 테스트에서 서버를 띄울 수 있습니다. 아래 `httptest` 예제가 그 방법입니다.
5. **입력 보호와 라우팅** — `http.MaxBytesReader(w, r.Body, 1<<20)`으로 요청 본문을 1MB로 제한하고, `POST /todos/{id}/done`의 `{id}`는 `r.PathValue("id")`로 꺼냅니다. `strconv.Atoi`가 실패하면 400, 없는 번호면 404를 돌려줍니다.

### `httptest`로 자동 테스트 — 같은 패키지에 `main_test.go`

`net/http/httptest`의 `NewServer`는 실제 포트를 열지 않고 임시 포트로 테스트 서버를 띄웁니다. `t.TempDir()`는 테스트가 끝나면 자동으로 지워지는 임시 폴더를 줍니다.

```go
package main

import (
	"encoding/json"
	"io"
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"
)

func TestTodoAPI(t *testing.T) {
	store, err := NewStore(t.TempDir() + "/todos.json")
	if err != nil {
		t.Fatal(err)
	}
	srv := httptest.NewServer(newMux(store)) // 실제 포트 없이 테스트 서버를 띄운다
	defer srv.Close()

	// POST /todos
	resp, err := http.Post(srv.URL+"/todos", "application/json", strings.NewReader(`{"title":"테스트 할 일"}`))
	if err != nil {
		t.Fatal(err)
	}
	defer resp.Body.Close()
	if resp.StatusCode != http.StatusCreated {
		t.Fatalf("POST status = %d, want %d", resp.StatusCode, http.StatusCreated)
	}

	// GET /todos
	resp2, err := http.Get(srv.URL + "/todos")
	if err != nil {
		t.Fatal(err)
	}
	defer resp2.Body.Close()
	body, _ := io.ReadAll(resp2.Body)
	var got []Todo
	if err := json.Unmarshal(body, &got); err != nil {
		t.Fatal(err)
	}
	if len(got) != 1 || got[0].Title != "테스트 할 일" || got[0].ID != 1 {
		t.Fatalf("GET body = %s", body)
	}
}
```

실행 결과입니다.

```bash
go test -v ./...
```

```text
=== RUN   TestTodoAPI
--- PASS: TestTodoAPI (0.00s)
PASS
ok  	todo-api	0.005s
```

## 5. 오늘의 핵심 체크리스트 4줄

1. **파일 I/O** — `os.WriteFile` / `os.ReadFile`은 파일 전체를 한 번에, `bufio.Scanner`는 한 줄씩 읽는다. `sc.Err()`를 꼭 확인하고, 64KB를 넘는 줄은 `sc.Buffer`로 늘린다. 이어 쓰기는 `os.OpenFile`에 `os.O_APPEND` 옵션.
2. **JSON** — `encoding/json`의 구조체 태그 `json:"..."`로 키를 정하고 `MarshalIndent` / `Unmarshal`로 변환한다. 빠진 필드는 제로값, `map[string]any`의 숫자는 `float64`라는 점을 기억하자.
3. **HTTP** — `net/http`의 `ServeMux`는 Go 1.22+ 메서드·경로 패턴(`"GET /todos"`, `"POST /todos/{id}/done"`)과 `r.PathValue`를 쓴다. 클라이언트는 타임아웃이 있는 `http.Client`로 만들고 `defer resp.Body.Close()`와 상태 코드 확인을 빠뜨리지 않는다.
4. **REST API** — JSON 파일 저장은 `sync.Mutex`로 보호하고 읽고 쓰는 함수를 분리한다. 라우팅을 `newMux(store)`로 빼면 `httptest.NewServer`와 `t.TempDir()`로 포트 충돌 없이 테스트할 수 있다.

## 공식 문서 링크

- [Effective Go](https://go.dev/doc/effective_go) — Go 공식 스타일 안내
- [Go by Example — Reading Files](https://gobyexample.com/reading-files), [Writing Files](https://gobyexample.com/writing-files), [Line Filters](https://gobyexample.com/line-filters) — 파일 I/O 예제
- [Go by Example — JSON](https://gobyexample.com/json) — `MarshalIndent`, `Unmarshal`, 구조체 태그
- [Go by Example — HTTP Client](https://gobyexample.com/http-client), [HTTP Server](https://gobyexample.com/http-server) — `net/http` 예제
- [Package os](https://pkg.go.dev/os) — `WriteFile`, `ReadFile`, `OpenFile`, `ErrNotExist`
- [Package bufio — Scanner](https://pkg.go.dev/bufio#Scanner) — `Buffer`, `Err`, 최대 토큰 크기
- [Package encoding/json](https://pkg.go.dev/encoding/json) — `MarshalIndent`, `Unmarshal`, `Decoder`, `DisallowUnknownFields`
- [Package net/http](https://pkg.go.dev/net/http) — `ServeMux`, `Client`, `Request`, `MaxBytesReader`
- [Package net/http/httptest](https://pkg.go.dev/net/http/httptest) — `NewServer`, `NewRecorder`
- [Go Blog — Routing Enhancements for Go 1.22](https://go.dev/blog/routing-enhancements) — 메서드·경로 패턴과 `{id}` 와일드카드

다음 편에서는 이 Todo API 서버에 로깅·인증 미들웨어, `context` 타임아웃, 우아한 종료(graceful shutdown)를 얹어 실전 서버로 다듬어 보겠습니다.
