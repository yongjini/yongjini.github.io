---
layout: post
title: "[Go 실전 #6] chi REST API 실전 — 미들웨어·JWT 인증·입력 검증"
description: "[Go 실전 #6] chi v5 라우터와 미들웨어로 Todo REST API를 만들고 HS256 JWT 발급·검증·인증 미들웨어·context claims·입력 검증·httptest와 -race 테스트까지 실제 실행 결과로 정리합니다."
date: 2027-01-01 08:11:00 +0900
categories: ["Go"]
tags: ["Go", "chi", "JWT", "미들웨어", "REST API", "인증"]
image:
  path: /images/go-ep06.png
  alt: "미들웨어 방패 레이어와 열쇠 토큰이 있는 Go 웹 서버를 표현한 네이비·스카이 시안 3D 추상 이미지"
permalink: /go-chi-middleware-jwt-06/
---

> **Go 실전 시리즈 #6** — 직전 편 [[Go 실전 #5] database/sql + SQLite로 Todo API 업그레이드 — 커넥션 풀·마이그레이션·트랜잭션](https://blog.hoduri.com/go-database-sql-sqlite-todo-api-05/)에서 SQLite 저장소와 `httptest`를 다졌고, `context` 전파·우아한 종료는 [[Go 실전 #4] errgroup·워커 풀·레이트 리미터·Graceful Shutdown으로 동시성 파이프라인 완성](https://blog.hoduri.com/go-errgroup-worker-pool-04/), 에러 래핑은 [[Go 실전 #3] 에러 래핑(%w·errors.Is)과 테이블 기반 테스트·벤치마크](https://blog.hoduri.com/go-error-testing-03/)에서 먼저 다졌습니다.

#5까지의 Todo API는 표준 `net/http`의 `ServeMux`에 라우트 몇 개를 얹은 수준이었습니다. 요청 ID도, 구조화 로그도, 인증도 없었습니다. 이번 편에서는 Go 생태계에서 널리 쓰는 경량 라우터 **`chi` v5** 로 라우팅·미들웨어를 정리하고, **HS256 JWT** 발급·검증과 인증 미들웨어로 Todo API를 보호합니다. 로그인한 사용자 정보는 `context`에 실어 핸들러까지 전달하고, 입력 검증과 `httptest`·`-race` 테스트까지 실제 실행 결과로 확인합니다.

이 글의 모든 코드는 `go1.27.5`(linux/amd64)에서 실제로 실행한 결과를 그대로 실었습니다. 외부 모듈은 `github.com/go-chi/chi/v5 v5.5.0`과 `github.com/golang-jwt/jwt/v5 v5.4.0` 두 개뿐이고, 나머지는 표준 라이브러리(`net/http`, `encoding/json`, `crypto/subtle`)만 씁니다.

## 3줄 핵심 요약

- **`chi`** 는 표준 `http.Handler`와 100% 호환되는 라우터입니다. `r.Use()`로 전역 미들웨어를, `r.Group()`+`r.Use()`로 특정 경로 묶음에만 인증 미들웨어를 붙이고, `middleware.RequestID`·`Logger`·`Recoverer`·`Timeout`을 그대로 조립합니다.
- **JWT** 는 `golang-jwt/jwt/v5`로 HS256 토큰을 발급(`Issue`)하고, `jwt.WithValidMethods`·`WithIssuer`·`WithExpirationRequired`로 검증 조건을 명시합니다. 인증 미들웨어가 통과시킨 `Claims`는 `context.WithValue`로 핸들러에 전달합니다.
- **입력 검증**은 `http.MaxBytesReader` + `DisallowUnknownFields`로 본문을 제한해 디코딩한 뒤 도메인 규칙(`trim` 후 1~100자)을 검사해 **422 JSON**으로 돌려주고, `errors.Is`로 도메인 오류를 404·409로 매핑합니다.

## 1. 프로젝트 구성 — `go.mod`와 폴더

`chi`는 `net/http`의 `ServeMux`를 대체하는 라우터이고, 미들웨어는 표준 시그니처 `func(http.Handler) http.Handler`를 그대로 씁니다. 그래서 표준 `net/http` 위에서 동작하는 어떤 미들웨어·핸들러와도 섞어 쓸 수 있습니다.

```bash
mkdir todo-chi && cd todo-chi
go mod init todo-chi
go get github.com/go-chi/chi/v5@latest
go get github.com/golang-jwt/jwt/v5@latest
```

`go.mod`는 다음과 같습니다.

```text
module todo-chi

go 1.27.5

require (
	github.com/go-chi/chi/v5 v5.5.0
	github.com/golang-jwt/jwt/v5 v5.4.0
)
```

프로젝트는 패키지 하나(`package main`)를 파일 몇 개로 나눴습니다. 함수가 어느 파일에 있는지만 알아 두면 글을 따라오기 쉽습니다.

```text
todo-chi/
├── go.mod
├── main.go         newRouter·전역 미들웨어·main
├── auth.go         Claims·TokenService(Issue/Parse)·인증 미들웨어·ClaimsFromContext
├── handlers.go     로그인·Todo 핸들러·writeJSON/writeError·decodeJSON·검증
├── store.go        메모리 저장소(Store·Todo·Stats)·도메인 오류
└── main_test.go    httptest 통합 테스트 4개
```

<div class="table-wrap" markdown="1">

| 항목 | `chi v5` (이 글) | 표준 `net/http` `ServeMux` |
| --- | --- | --- |
| 라우팅 | 메서드+경로+파라미터(`/todos/{id}`) | Go 1.22+ 패턴 라우팅(`GET /todos/{id}`) |
| 미들웨어 | `Use`·`Group`·`With` | 직접 감싸기(`func(next http.Handler)`) |
| 내장 미들웨어 | RequestID·Logger·Recoverer·Timeout 등 | 없음(직접 작성) |
| 호환성 | `http.Handler` 그대로 | 표준 |

</div>

## 2. chi 라우터 — 전역 미들웨어와 그룹 인증

전역 미들웨어는 `r.Use`로 등록한 순서대로 요청이 지나갑니다. `RequestID`가 요청 ID를 만들면(요청에 `X-Request-Id`가 있으면 그 값을 씀) 그다음 미들웨어와 핸들러가 `middleware.GetReqID(r.Context())`로 꺼낼 수 있습니다. 여기에 작은 커스텀 미들웨어 하나를 더 붙여, 그 ID를 응답 헤더에도 남깁니다.

```go
func newRouter(st *Store, tokens *TokenService, username, password string) http.Handler {
	r := chi.NewRouter()

	// 전역 미들웨어는 등록한 순서대로 요청이 지나간다.
	r.Use(middleware.RequestID) // X-Request-Id가 없으면 새로 만들고 context에 넣는다
	r.Use(middleware.RealIP)    // X-Forwarded-For 등에서 실제 클라이언트 IP를 꺼낸다
	r.Use(middleware.Logger)    // 요청 한 줄 로그
	r.Use(middleware.Recoverer) // 핸들러 panic을 500으로 바꾼다
	r.Use(middleware.Timeout(10 * time.Second))
	r.Use(requestIDHeader) // RequestID가 만든 ID를 응답 헤더에도 남긴다

	h := &handler{store: st, tokens: tokens, username: username, password: password}

	r.Get("/health", h.health)

	r.Route("/api/v1", func(r chi.Router) {
		r.Post("/auth/login", h.login)

		// Group 안의 경로에만 JWT 인증 미들웨어를 붙인다.
		r.Group(func(r chi.Router) {
			r.Use(tokens.Middleware)
			r.Get("/me", h.me)
			r.Get("/todos", h.listTodos)
			r.Post("/todos", h.createTodo)
			r.Get("/todos/{id}", h.getTodo)
			r.Patch("/todos/{id}", h.updateTodo)
			r.Delete("/todos/{id}", h.deleteTodo)
			r.Get("/stats", h.stats)
		})
	})

	return r
}

// requestIDHeader는 chi RequestID 미들웨어가 만든(또는 요청에서 받은) ID를 응답 헤더에도 남긴다.
func requestIDHeader(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		if id := middleware.GetReqID(r.Context()); id != "" {
			w.Header().Set("X-Request-Id", id)
		}
		next.ServeHTTP(w, r)
	})
}
```

`/health`와 `/api/v1/auth/login`은 인증 없이 열려 있고, `r.Group` 안의 경로만 JWT 인증 미들웨어를 거칩니다. `chi`의 `Group`은 새 인라인 라우터를 만들어 그 안에서 등록한 미들웨어를 그 그룹의 경로에만 적용합니다.

<div class="table-wrap" markdown="1">

| 메서드 · 경로 | 인증 | 요청 본문 | 응답 |
| --- | --- | --- | --- |
| `GET /health` | 없음 | 없음 | `200` `{"service":"todo-chi","status":"ok",...}` |
| `POST /api/v1/auth/login` | 없음 | `{"username":"...","password":"..."}` | `200` `{"token","token_type","expires_in","expires_at"}` / `401`·`422` |
| `GET /api/v1/me` | Bearer | 없음 | `200` JWT의 `username`·`subject`·`issuer`·`expires_at` |
| `GET /api/v1/todos?done=true\|false` | Bearer | 없음 | `200` Todo 배열 |
| `POST /api/v1/todos` | Bearer | `{"title":"..."}` | `201` Todo / `409`·`422` |
| `GET /api/v1/todos/{id}` | Bearer | 없음 | `200` Todo / `404` |
| `PATCH /api/v1/todos/{id}` | Bearer | `{"title":"..."}` 또는 `{"done":true}` | `200` Todo / `400`·`404`·`409`·`422` |
| `DELETE /api/v1/todos/{id}` | Bearer | 없음 | `204` / `404` |
| `GET /api/v1/stats` | Bearer | 없음 | `200` `{"total":..,"open":..,"done":..}` |

</div>

## 3. 메모리 저장소와 도메인 오류

저장소는 `sync.RWMutex`로 보호되는 맵입니다. 핸들러는 여러 고루틴에서 동시에 불리므로, 읽기는 `RLock`, 쓰기는 `Lock`으로 직접 잠급니다. `net/http` 서버가 요청마다 고루틴을 띄우기 때문에 이런 잠금이 없으면 `go test -race`가 바로 데이터 레이스를 잡아냅니다.

```go
// Todo는 할 일 한 건. #5의 SQLite todos 테이블과 같은 필드를 메모리에 담는다.
type Todo struct {
	ID        int64   `json:"id"`
	Title     string  `json:"title"`
	Done      bool    `json:"done"`
	CreatedAt string  `json:"created_at"`
	DoneAt    *string `json:"done_at"`
}

// Store는 sync.RWMutex로 보호되는 메모리 저장소다.
type Store struct {
	mu     sync.RWMutex
	nextID int64
	todos  map[int64]Todo
}

func (s *Store) Get(id int64) (Todo, error) {
	s.mu.RLock()
	defer s.mu.RUnlock()
	t, ok := s.todos[id]
	if !ok {
		return Todo{}, &NotFoundError{ID: id}
	}
	return t, nil
}

func (s *Store) Create(title string) (Todo, error) {
	s.mu.Lock()
	defer s.mu.Unlock()
	for _, t := range s.todos {
		if t.Title == title {
			return Todo{}, &DuplicateError{Title: title}
		}
	}
	s.nextID++
	todo := Todo{ID: s.nextID, Title: title, CreatedAt: nowRFC3339()}
	s.todos[todo.ID] = todo
	return todo, nil
}
```

오류는 #3·#5에서처럼 **감싼 도메인 오류**로 돌려줍니다. `Unwrap()`이 감싼 `ErrNotFound`·`ErrDuplicate`를 가리키므로, 핸들러는 `errors.Is(err, ErrNotFound)`로 분류하면서도 `err.Error()`로 "id=99" 같은 맥락을 그대로 응답에 담을 수 있습니다.

```go
var (
	ErrNotFound  = errors.New("todo not found")
	ErrDuplicate = errors.New("duplicate title")
)

// NotFoundError는 errors.Is(err, ErrNotFound)로 판별할 수 있도록 ErrNotFound를 감싼다.
type NotFoundError struct{ ID int64 }

func (e *NotFoundError) Error() string { return fmt.Sprintf("할 일을 찾을 수 없습니다: id=%d", e.ID) }
func (e *NotFoundError) Unwrap() error { return ErrNotFound }

// DuplicateError는 UNIQUE 제약 위반에 해당하는 도메인 오류다.
type DuplicateError struct{ Title string }

func (e *DuplicateError) Error() string { return fmt.Sprintf("이미 같은 제목이 있습니다: %s", e.Title) }
func (e *DuplicateError) Unwrap() error { return ErrDuplicate }
```

- **`List`의 빈 결과** — `make([]Todo, 0, len(ids))`로 시작해 `nil` 슬라이스가 아니라 빈 배열로 직렬화되게 했습니다. JSON에서 `[]`가 나가야 클라이언트가 `null`을 따로 처리하지 않습니다.
- **`DoneAt *string`** — JSON 태그에 `omitempty`를 붙이지 않아 완료 전에는 `"done_at":null`로 나갑니다. `done: true`로 바뀔 때만 현재 시각을 채우고, `done: false`로 되돌리면 `nil`로 지웁니다.
- **id 순서** — 맵은 순서가 없으므로 `List`에서 키를 모아 `sort.Slice`로 정렬한 뒤 순회합니다.

## 4. JWT 발급과 검증 — `TokenService`

JWT는 `github.com/golang-jwt/jwt/v5`로 다룹니다. `Claims` 구조체에 `jwt.RegisteredClaims`를 넣어 표준 클레임(`sub`·`iss`·`iat`·`exp`)을 그대로 쓰고, `username`을 하나 더 담았습니다. 테스트에서 만료를 재현할 수 있도록 시계(`now func() time.Time`)를 주입 가능하게 둔 것도 눈여겨볼 부분입니다.

```go
// Claims는 JWT 본문에 담는 값이다. RegisteredClaims(sub·iss·iat·exp)에 username을 더한다.
type Claims struct {
	Username string `json:"username"`
	jwt.RegisteredClaims
}

// TokenService는 HS256 JWT를 발급하고 검증한다.
type TokenService struct {
	secret []byte
	ttl    time.Duration
	now    func() time.Time // 테스트에서 만료를 재현하려고 시계를 주입할 수 있게 둔다
}

func NewTokenService(secret string, ttl time.Duration) *TokenService {
	return &TokenService{secret: []byte(secret), ttl: ttl, now: time.Now}
}

// Issue는 username의 HS256 토큰과 만료 시각을 돌려준다.
func (ts *TokenService) Issue(username string) (string, time.Time, error) {
	issuedAt := ts.now()
	expiresAt := issuedAt.Add(ts.ttl)
	claims := Claims{
		Username: username,
		RegisteredClaims: jwt.RegisteredClaims{
			Subject:   username,
			Issuer:    tokenIssuer,
			IssuedAt:  jwt.NewNumericDate(issuedAt),
			ExpiresAt: jwt.NewNumericDate(expiresAt),
		},
	}
	signed, err := jwt.NewWithClaims(jwt.SigningMethodHS256, claims).SignedString(ts.secret)
	if err != nil {
		return "", time.Time{}, err
	}
	return signed, expiresAt, nil
}

// Parse는 서명 알고리즘·서명·만료·발급자를 모두 검증한다.
func (ts *TokenService) Parse(tokenString string) (*Claims, error) {
	claims := &Claims{}
	_, err := jwt.ParseWithClaims(tokenString, claims, func(t *jwt.Token) (any, error) {
		// alg를 HS256 하나로 고정한다. 이 검사가 없으면 다른 HMAC 알고리즘이나
		// alg=none으로 서명한 토큰을 받아들이는 혼동 공격에 흔들릴 수 있다.
		if t.Method != jwt.SigningMethodHS256 {
			return nil, fmt.Errorf("unexpected signing method: %s", t.Method.Alg())
		}
		return ts.secret, nil
	},
		jwt.WithValidMethods([]string{jwt.SigningMethodHS256.Alg()}),
		jwt.WithIssuer(tokenIssuer),
		jwt.WithExpirationRequired(),
		jwt.WithTimeFunc(ts.now),
	)
	if err != nil {
		return nil, err
	}
	return claims, nil
}
```

- **`alg` 고정이 핵심** — 키 함수에서 `t.Method`가 `HS256`인지 확인하고, `WithValidMethods`로 한 번 더 막습니다. 이 두 겹이 없으면 같은 비밀키로 서명한 HS512 토큰이나 `alg=none` 토큰을 받아들이는 사고가 날 수 있습니다(테스트에서 HS512 토큰이 401로 막히는 것을 확인합니다).
- **`WithIssuer`·`WithExpirationRequired`** — `iss`가 `todo-chi`인지, `exp`가 반드시 있는지까지 검사합니다. `exp`가 없는 토큰은 기본 설정에서 통과할 수 있으므로 명시했습니다.
- **`WithTimeFunc(ts.now)`** — 만료 판정에 주입한 시계를 씁니다. 테스트에서 ttl이 음수인 서비스로 이미 만료된 토큰을 만들면 그대로 검증됩니다.
- **비밀키는 환경변수로** — `main`은 `JWT_SECRET`을 읽고, 없으면 개발용 기본값을 씁니다. 운영에서는 반드시 긴 무작위 값으로 바꾸세요.

로그인 핸들러는 아이디·비밀번호를 상수 시간(`subtle.ConstantTimeCompare`)으로 비교하고 토큰을 돌려줍니다. `Cache-Control: no-store`를 붙여 토큰이 캐시에 남지 않게 했습니다.

```go
func (h *handler) login(w http.ResponseWriter, r *http.Request) {
	var req loginRequest
	if !decodeOrWriteError(w, r, &req) {
		return
	}
	if errs := req.validate(); len(errs) > 0 {
		writeError(w, http.StatusUnprocessableEntity, "validation_failed", "입력값을 확인하세요", errs)
		return
	}

	// 길이가 달라도 비교 시간이 드러나지 않도록 상수 시간 비교를 쓴다.
	userOK := subtle.ConstantTimeCompare([]byte(req.Username), []byte(h.username)) == 1
	passOK := subtle.ConstantTimeCompare([]byte(req.Password), []byte(h.password)) == 1
	if !(userOK && passOK) {
		writeError(w, http.StatusUnauthorized, "invalid_credentials",
			"아이디 또는 비밀번호가 올바르지 않습니다", nil)
		return
	}

	token, expiresAt, err := h.tokens.Issue(req.Username)
	if err != nil {
		writeError(w, http.StatusInternalServerError, "internal_error", "토큰 발급에 실패했습니다", nil)
		return
	}
	w.Header().Set("Cache-Control", "no-store")
	writeJSON(w, http.StatusOK, map[string]any{
		"token":      token,
		"token_type": "Bearer",
		"expires_in": int(h.tokens.ttl.Seconds()),
		"expires_at": expiresAt.UTC().Format(time.RFC3339),
	})
}
```

서버를 띄우고 토큰 없이 불러 보면 401과 `WWW-Authenticate: Bearer` 헤더가 돌아옵니다.

```bash
curl -s -i http://127.0.0.1:8082/api/v1/todos
```

```text
HTTP/1.1 401 Unauthorized
Content-Type: application/json; charset=utf-8
Www-Authenticate: Bearer
X-Request-Id: workspace/uUpudNFdI0-000003
Content-Length: 93

{"code":"unauthorized","message":"Authorization: Bearer <토큰> 헤더가 필요합니다"}
```

로그인해 봅니다(토큰 문자열은 길어서 가운데를 생략했습니다).

```bash
B=http://127.0.0.1:8082
curl -s -w ' [%{http_code}]\n' -X POST $B/api/v1/auth/login -H 'Content-Type: application/json' -d '{"username":"admin","password":"wrong"}'
curl -s -X POST $B/api/v1/auth/login -H 'Content-Type: application/json' -d '{"username":"admin","password":"secret123"}'
```

```text
{"code":"invalid_credentials","message":"아이디 또는 비밀번호가 올바르지 않습니다"} [401]
{"expires_at":"2027-01-01T00:23:55Z","expires_in":3600,"token":"<JWT 생략>","token_type":"Bearer"}
```

## 5. JWT 인증 미들웨어와 `context` 전달

인증 미들웨어는 chi 미들웨어 시그니처 `func(next http.Handler) http.Handler`를 그대로 따릅니다. `Authorization: Bearer <토큰>` 헤더를 꺼내 `Parse`로 검증하고, 통과하면 `Claims`를 `context`에 넣어 다음 핸들러로 넘깁니다. 실패하면 401 JSON을 쓰고 `next`를 부르지 않습니다(요청을 거기서 끊습니다).

```go
// Middleware는 Authorization: Bearer <JWT> 헤더를 검증하는 chi 미들웨어다.
func (ts *TokenService) Middleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		token, ok := bearerToken(r)
		if !ok {
			w.Header().Set("WWW-Authenticate", "Bearer")
			writeError(w, http.StatusUnauthorized, "unauthorized",
				"Authorization: Bearer <토큰> 헤더가 필요합니다", nil)
			return
		}
		claims, err := ts.Parse(token)
		if err != nil {
			w.Header().Set("WWW-Authenticate", `Bearer error="invalid_token"`)
			if errors.Is(err, jwt.ErrTokenExpired) {
				writeError(w, http.StatusUnauthorized, "token_expired",
					"토큰이 만료되었습니다. 다시 로그인하세요", nil)
				return
			}
			writeError(w, http.StatusUnauthorized, "invalid_token",
				"토큰이 올바르지 않습니다", nil)
			return
		}
		next.ServeHTTP(w, r.WithContext(withClaims(r.Context(), claims)))
	})
}

type claimsKey struct{}

func withClaims(ctx context.Context, c *Claims) context.Context {
	return context.WithValue(ctx, claimsKey{}, c)
}

// ClaimsFromContext는 인증 미들웨어가 넣어 둔 Claims를 꺼낸다.
func ClaimsFromContext(ctx context.Context) (*Claims, bool) {
	c, ok := ctx.Value(claimsKey{}).(*Claims)
	return c, ok
}
```

- **`context.WithValue`의 키** — 문자열 대신 비어 있는 구조체 타입 `claimsKey{}`를 키로 씁니다. 다른 패키지가 같은 문자열 키로 값을 덮어쓰는 충돌을 막고, 타입이 달라 `go vet`도 경고하지 않습니다.
- **`r.WithContext(...)`** — 원래 `r`을 고치지 않고 context만 바뀐 요청 사본을 다음 핸들러에 넘깁니다. 핸들러는 `ClaimsFromContext(r.Context())`로 꺼냅니다.
- **`jwt.ErrTokenExpired`** — `Parse`가 돌려주는 오류는 `errors.Is`로 만료 여부를 구분할 수 있습니다. 만료(`token_expired`)와 위조·형식 오류(`invalid_token`)를 나눠 주면 클라이언트가 "다시 로그인"과 "토큰 재전송"을 구분할 수 있습니다.
- **`WWW-Authenticate`** — 401 응답에는 헤더를 함께 붙입니다. 헤더가 없으면 `Bearer`(토큰 필요), 잘못된 토큰이면 `Bearer error="invalid_token"`입니다.
- **인증된 사용자 노출** — `me` 핸들러가 context의 `Claims`를 그대로 돌려줍니다.

```bash
curl -s -H "Authorization: Bearer $TOKEN" $B/api/v1/me
curl -s -w ' [%{http_code}]\n' -H 'Authorization: Bearer not.a.token' $B/api/v1/todos
```

```text
{"expires_at":"2027-01-01T00:23:55Z","issuer":"todo-chi","subject":"admin","username":"admin"}
{"code":"invalid_token","message":"토큰이 올바르지 않습니다"} [401]
```

## 6. 입력 검증 — 본문 제한과 도메인 규칙

Go에는 구조체 태그로 검증하는 표준 방법이 없으므로, 규칙을 작은 함수로 두고 핸들러가 직접 부릅니다. 디코딩은 다음 세 가지를 함께 겁니다.

- `http.MaxBytesReader(w, r.Body, 1<<20)` — 본문을 1MB로 제한합니다. 넘으면 읽는 순간 오류가 납니다.
- `dec.DisallowUnknownFields()` — 모르는 필드가 있으면 오류로 거부합니다. 오타(`{"titel":"..."}`)를 조용히 무시하지 않게 됩니다.
- 한 번 더 `Decode(&struct{}{})` — JSON 값이 하나만 있는지 확인합니다. `{}{}`처럼 두 개가 이어지면 오류로 막습니다.

```go
var errUnsupportedContentType = errors.New("Content-Type은 application/json이어야 합니다")

// decodeJSON은 본문을 1MB로 제한하고, Content-Type을 확인하고,
// 알 수 없는 필드를 거부하며, JSON 값 하나만 허용한다.
func decodeJSON(w http.ResponseWriter, r *http.Request, dst any) error {
	if ct := r.Header.Get("Content-Type"); !strings.HasPrefix(ct, "application/json") {
		return errUnsupportedContentType
	}
	body := http.MaxBytesReader(w, r.Body, maxBodyBytes)
	dec := json.NewDecoder(body)
	dec.DisallowUnknownFields()
	if err := dec.Decode(dst); err != nil {
		return err
	}
	if err := dec.Decode(&struct{}{}); !errors.Is(err, io.EOF) {
		return errors.New("JSON 본문 뒤에 추가 데이터가 있습니다")
	}
	return nil
}

// validateTitle은 앞뒤 공백을 뺀 제목이 1~100자인지 검사한다.
func validateTitle(title string) *fieldError {
	trimmed := strings.TrimSpace(title)
	switch {
	case trimmed == "":
		return &fieldError{"title", "제목은 비어 있을 수 없습니다"}
	case utf8.RuneCountInString(trimmed) > 100:
		return &fieldError{"title", "제목은 100자 이하여야 합니다"}
	}
	return nil
}
```

`utf8.RuneCountInString`은 `len(string)`(바이트 수)과 달리 글자 수를 셉니다. 한글 34자는 102바이트이므로 바이트로 세면 제한이 어긋납니다. 핸들러는 검증을 통과한 값을 `strings.TrimSpace`로 다듬어 저장하고, 실패하면 `details`에 `{"field","message"}` 배열을 담아 422로 응답합니다.

```bash
# 빈 제목(공백만) / 101자 제목 / 모르는 필드 / 깨진 JSON / Content-Type 누락
curl -s -w ' [%{http_code}]\n' -X POST -H "$T" -H 'Content-Type: application/json' -d '{"title":"   "}' $B/api/v1/todos
curl -s -w ' [%{http_code}]\n' -X POST -H "$T" -H 'Content-Type: application/json' -d "{\"title\":\"$(python3 -c 'print("가"*101)')\"}" $B/api/v1/todos
curl -s -w ' [%{http_code}]\n' -X POST -H "$T" -H 'Content-Type: application/json' -d '{"title":"x","extra":1}' $B/api/v1/todos
curl -s -w ' [%{http_code}]\n' -X POST -H "$T" -H 'Content-Type: application/json' -d '{bad' $B/api/v1/todos
curl -s -w ' [%{http_code}]\n' -X POST -H "$T" -d '{"title":"x"}' $B/api/v1/todos
```

```text
{"code":"validation_failed","message":"입력값을 확인하세요","details":[{"field":"title","message":"제목은 비어 있을 수 없습니다"}]} [422]
{"code":"validation_failed","message":"입력값을 확인하세요","details":[{"field":"title","message":"제목은 100자 이하여야 합니다"}]} [422]
{"code":"invalid_body","message":"json: unknown field \"extra\""} [400]
{"code":"invalid_body","message":"invalid character 'b' looking for beginning of object key string"} [400]
{"code":"invalid_body","message":"Content-Type은 application/json이어야 합니다"} [415]
```

- **422와 400의 구분** — 문법·형식 문제(깨진 JSON, 모르는 필드)는 `400 Bad Request`(`invalid_body`), 형식은 맞지만 도메인 규칙을 어긴 값은 `422 Unprocessable Entity`(`validation_failed`)입니다. Content-Type이 JSON이 아니면 `415 Unsupported Media Type`입니다.
- **`fieldError`는 필드 순서대로** — 로그인은 `username`→`password`, Todo는 `title` 하나뿐이라 슬라이스에 담은 순서가 곧 필드 순서입니다. 필드가 많아지면 구조체 필드를 돌며 모으는 헬퍼로 바꾸면 됩니다.
- **PATCH의 `Option` 흉내** — `updateTodoRequest`는 `Title *string`, `Done *bool`을 씁니다. JSON에 없으면 `nil`이라 "보내지 않은 필드"와 "빈 값"을 구분할 수 있습니다. 둘 다 `nil`이면 `400 bad_request`로 거부합니다.

## 7. 통일된 오류 응답과 상태 코드 매핑

모든 응답은 `writeJSON` 한 곳으로 나갑니다. 여기서 `Content-Type`을 정하고 상태 코드를 먼저 쓰고 본문을 인코딩합니다. `json.Encoder`는 기본으로 `<`·`>`·`&`를 `\u003c`처럼 이스케이프하므로, 안내 문구의 `<토큰>`이 그대로 보이도록 `SetEscapeHTML(false)`로 껐습니다.

```go
type errorResponse struct {
	Code    string       `json:"code"`
	Message string       `json:"message"`
	Details []fieldError `json:"details,omitempty"`
}

func writeJSON(w http.ResponseWriter, status int, v any) {
	w.Header().Set("Content-Type", "application/json; charset=utf-8")
	w.WriteHeader(status)
	if v == nil {
		return
	}
	// Encoder는 기본으로 <, >, &를 \u003c처럼 이스케이프하므로 API 응답에서는 끈다.
	enc := json.NewEncoder(w)
	enc.SetEscapeHTML(false)
	if err := enc.Encode(v); err != nil {
		log.Printf("encode response: %v", err)
	}
}

func writeError(w http.ResponseWriter, status int, code, message string, details []fieldError) {
	writeJSON(w, status, errorResponse{Code: code, Message: message, Details: details})
}

// writeStoreError는 도메인 오류를 HTTP 상태 코드로 옮긴다.
// 모르는 오류는 로그에만 남기고 500으로 응답한다.
func (h *handler) writeStoreError(w http.ResponseWriter, err error) {
	switch {
	case errors.Is(err, ErrNotFound):
		writeError(w, http.StatusNotFound, "not_found", err.Error(), nil)
	case errors.Is(err, ErrDuplicate):
		writeError(w, http.StatusConflict, "conflict", err.Error(), nil)
	default:
		log.Printf("internal error: %v", err)
		writeError(w, http.StatusInternalServerError, "internal_error", "서버 내부 오류", nil)
	}
}
```

<div class="table-wrap" markdown="1">

| 상황 | 상태 코드 | `code` |
| --- | --- | --- |
| 제목 검증 실패(빈 값·100자 초과) | `422 Unprocessable Entity` | `validation_failed` |
| 깨진 JSON·모르는 필드·추가 데이터 | `400 Bad Request` | `invalid_body` |
| Content-Type이 JSON이 아님 | `415 Unsupported Media Type` | `invalid_body` |
| 잘못된 id(`/todos/abc`) | `400 Bad Request` | `invalid_id` |
| 인증 헤더 없음 | `401 Unauthorized` | `unauthorized` |
| 만료된 토큰 | `401 Unauthorized` | `token_expired` |
| 위조·형식 오류·다른 alg 토큰 | `401 Unauthorized` | `invalid_token` |
| 로그인 실패 | `401 Unauthorized` | `invalid_credentials` |
| 없는 id 조회·수정·삭제 | `404 Not Found` | `not_found` |
| 같은 제목으로 생성·수정 | `409 Conflict` | `conflict` |
| 빈 PATCH(`{}`) | `400 Bad Request` | `bad_request` |

</div>

`main.go`는 `http.Server`에 `ReadHeaderTimeout`을 걸고 `ListenAndServe`로 시작합니다. 환경변수 `ADDR`·`JWT_SECRET`·`DEMO_USER`·`DEMO_PASSWORD`로 설정을 바꿀 수 있습니다.

```go
func main() {
	addr := envOr("ADDR", "127.0.0.1:8080")
	tokens := NewTokenService(envOr("JWT_SECRET", "dev-secret-change-me"), time.Hour)
	router := newRouter(
		NewStore(),
		tokens,
		envOr("DEMO_USER", "admin"),
		envOr("DEMO_PASSWORD", "secret123"),
	)

	srv := &http.Server{
		Addr:              addr,
		Handler:           router,
		ReadHeaderTimeout: 5 * time.Second,
	}
	log.Printf("todo-chi listening on http://%s", addr)
	if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
		log.Fatal(err)
	}
}
```

## 8. 전체 동작 — 서버 실행과 curl 세션

```bash
JWT_SECRET=demo-secret DEMO_USER=admin DEMO_PASSWORD=secret123 ADDR=127.0.0.1:8082 go run .
```

로그인으로 받은 토큰을 `Authorization` 헤더에 넣고 생성 → 중복 → 완료 → 조회 → 통계 → 삭제 순서로 요청했습니다.

```bash
B=http://127.0.0.1:8082
TOKEN=$(curl -s -X POST $B/api/v1/auth/login -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"secret123"}' | python3 -c 'import sys,json; print(json.load(sys.stdin)["token"])')
T="Authorization: Bearer $TOKEN"

curl -s -H "$T" $B/api/v1/todos
curl -s -w ' [%{http_code}]\n' -X POST -H "$T" -H 'Content-Type: application/json' -d '{"title":"  우유 사기  "}' $B/api/v1/todos
curl -s -w ' [%{http_code}]\n' -X POST -H "$T" -H 'Content-Type: application/json' -d '{"title":"Rust 복습"}' $B/api/v1/todos
curl -s -w ' [%{http_code}]\n' -X POST -H "$T" -H 'Content-Type: application/json' -d '{"title":"Go 복습"}' $B/api/v1/todos
curl -s -w ' [%{http_code}]\n' -X POST -H "$T" -H 'Content-Type: application/json' -d '{"title":"우유 사기"}' $B/api/v1/todos
curl -s -w ' [%{http_code}]\n' -X PATCH -H "$T" -H 'Content-Type: application/json' -d '{"done":true}' $B/api/v1/todos/1
curl -s -H "$T" "$B/api/v1/todos?done=true"
curl -s -H "$T" $B/api/v1/stats
curl -s -w ' [%{http_code}]\n' -H "$T" $B/api/v1/todos/99
curl -s -w ' [%{http_code}]\n' -H "$T" $B/api/v1/todos/abc
curl -s -w '[%{http_code}]\n' -X DELETE -H "$T" $B/api/v1/todos/3
curl -s -H "$T" $B/api/v1/stats
```

```text
[]
{"id":1,"title":"우유 사기","done":false,"created_at":"2026-12-31T23:23:55Z","done_at":null}
 [201]
{"id":2,"title":"Rust 복습","done":false,"created_at":"2026-12-31T23:23:55Z","done_at":null}
 [201]
{"id":3,"title":"Go 복습","done":false,"created_at":"2026-12-31T23:23:55Z","done_at":null}
 [201]
{"code":"conflict","message":"이미 같은 제목이 있습니다: 우유 사기"}
 [409]
{"id":1,"title":"우유 사기","done":true,"created_at":"2026-12-31T23:23:55Z","done_at":"2026-12-31T23:23:55Z"}
 [200]
[{"id":1,"title":"우유 사기","done":true,"created_at":"2026-12-31T23:23:55Z","done_at":"2026-12-31T23:23:55Z"}]

{"total":3,"open":2,"done":1}

{"code":"not_found","message":"할 일을 찾을 수 없습니다: id=99"}
 [404]
{"code":"invalid_id","message":"id는 양의 정수여야 합니다"}
 [400]
[204]
{"total":2,"open":1,"done":1}
```

(`writeJSON`이 `Encoder.Encode`로 마지막에 줄바꿈을 붙이기 때문에 응답 본문 뒤에 줄이 바뀌어 보입니다.)

- **`Location` 헤더** — 생성 응답에는 `Location: /api/v1/todos/1`을 붙입니다(위 curl 출력에는 헤더를 숨겨서 표시하지 않았습니다).
- **시각 형식** — `time.Now().UTC().Format(time.RFC3339)`로 `2026-12-31T23:23:55Z` 같은 UTC RFC 3339 문자열을 만듭니다. 토큰 응답의 `expires_at`도 같은 형식입니다.
- **`?done=true`** — `strconv.ParseBool`로 읽어 `true`/`false`면 거르고, 값이 없으면 전체를 돌려줍니다. `done=abc`면 `400 bad_request`입니다.

서버 로그(`middleware.Logger`)에는 요청 ID가 대괄호 안에 함께 찍힙니다.

```text
2027/01/01 08:23:55 todo-chi listening on http://127.0.0.1:8082
2027/01/01 08:23:55 [workspace/uUpudNFdI0-000001] "GET http://127.0.0.1:8082/health HTTP/1.1" from 127.0.0.1:56442 - 200 55B in 1.038779ms
2027/01/01 08:23:55 [workspace/uUpudNFdI0-000003] "GET http://127.0.0.1:8082/api/v1/todos HTTP/1.1" from 127.0.0.1:56462 - 401 93B in 859.389µs
2027/01/01 08:23:55 [workspace/uUpudNFdI0-000005] "POST http://127.0.0.1:8082/api/v1/auth/login HTTP/1.1" from 127.0.0.1:56490 - 200 284B in 144.99µs
2027/01/01 08:23:56 [req-1234] "GET http://127.0.0.1:8082/health HTTP/1.1" from 127.0.0.1:56670 - 200 55B in 22.86µs
```

`X-Request-Id` 응답 헤더는 요청에 없으면 chi가 만든 값을, 요청에 있으면 보낸 값을 그대로 돌려줍니다.

```bash
curl -s -i -H 'X-Request-Id: req-1234' $B/health | grep -i x-request-id
```

```text
X-Request-Id: req-1234
```

## 9. 테스트 — `httptest`와 `-race`

테스트(`main_test.go`)는 `httptest.NewServer(newRouter(...))`로 실제 서버를 띄우고 `http.DefaultClient`로 호출합니다. 테스트마다 새 `Store`와 새 서버를 만들고 `t.Cleanup(srv.Close)`로 닫습니다.

```go
type testEnv struct {
	srv    *httptest.Server
	tokens *TokenService
}

func newTestEnv(t *testing.T) *testEnv {
	t.Helper()
	tokens := NewTokenService(testSecret, time.Hour)
	srv := httptest.NewServer(newRouter(NewStore(), tokens, testUser, testPassword))
	t.Cleanup(srv.Close)
	return &testEnv{srv: srv, tokens: tokens}
}

func (e *testEnv) do(t *testing.T, method, path, token, body string) (*http.Response, string) {
	t.Helper()
	var rdr io.Reader
	if body != "" {
		rdr = strings.NewReader(body)
	}
	req, err := http.NewRequest(method, e.srv.URL+path, rdr)
	if err != nil {
		t.Fatal(err)
	}
	if body != "" {
		req.Header.Set("Content-Type", "application/json")
	}
	if token != "" {
		req.Header.Set("Authorization", "Bearer "+token)
	}
	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		t.Fatal(err)
	}
	defer resp.Body.Close()
	b, _ := io.ReadAll(resp.Body)
	return resp, string(b)
}
```

JWT 테스트는 토큰 없음, 위조, **다른 알고리즘(HS512)**, 만료를 모두 확인합니다.

```go
func TestProtectedRoutesRequireValidJWT(t *testing.T) {
	env := newTestEnv(t)

	// 토큰 없음 → 401 + WWW-Authenticate
	resp, body := env.do(t, http.MethodGet, "/api/v1/todos", "", "")
	if resp.StatusCode != http.StatusUnauthorized || !strings.Contains(body, `"unauthorized"`) {
		t.Fatalf("no token: %d %s", resp.StatusCode, body)
	}

	// HS512로 서명한 토큰(같은 비밀) → 알고리즘 고정 덕분에 401
	otherAlg := jwt.NewWithClaims(jwt.SigningMethodHS512, Claims{
		Username: testUser,
		RegisteredClaims: jwt.RegisteredClaims{
			Subject:   testUser,
			Issuer:    tokenIssuer,
			ExpiresAt: jwt.NewNumericDate(time.Now().Add(time.Hour)),
		},
	})
	hs512, err := otherAlg.SignedString([]byte(testSecret))
	if err != nil {
		t.Fatal(err)
	}
	resp, body = env.do(t, http.MethodGet, "/api/v1/todos", hs512, "")
	if resp.StatusCode != http.StatusUnauthorized || !strings.Contains(body, "invalid_token") {
		t.Fatalf("hs512 token: %d %s", resp.StatusCode, body)
	}

	// 만료된 토큰(ttl 음수) → 401 token_expired
	expired := NewTokenService(testSecret, -time.Minute)
	expiredToken, _, err := expired.Issue(testUser)
	if err != nil {
		t.Fatal(err)
	}
	resp, body = env.do(t, http.MethodGet, "/api/v1/todos", expiredToken, "")
	if resp.StatusCode != http.StatusUnauthorized || !strings.Contains(body, "token_expired") {
		t.Fatalf("expired token: %d %s", resp.StatusCode, body)
	}

	// 정상 토큰 → /me가 claims를 돌려준다
	valid := env.login(t)
	resp, body = env.do(t, http.MethodGet, "/api/v1/me", valid, "")
	if resp.StatusCode != http.StatusOK || !strings.Contains(body, `"username":"admin"`) {
		t.Fatalf("me: %d %s", resp.StatusCode, body)
	}
}
```

```bash
go vet ./...
go test -v ./...
CGO_ENABLED=1 go test -race -v ./...
```

```text
=== RUN   TestHealthAndRequestID
--- PASS: TestHealthAndRequestID (0.00s)
=== RUN   TestLogin
--- PASS: TestLogin (0.00s)
=== RUN   TestProtectedRoutesRequireValidJWT
--- PASS: TestProtectedRoutesRequireValidJWT (0.00s)
=== RUN   TestTodoCRUDWithJWT
--- PASS: TestTodoCRUDWithJWT (0.00s)
PASS
ok  	todo-chi	0.008s
```

`-race`로도 4개 모두 통과했습니다(`ok todo-chi 1.028s`). `go vet ./...`은 아무 출력 없이 통과했습니다. 이 환경에서는 `-race`가 cgo를 요구해 `CGO_ENABLED=1`을 켰습니다. 일반적인 환경에서는 `go test -race ./...`만으로 동작합니다.

- **`t.Helper()`** — 헬퍼 함수가 실패했을 때 호출한 테스트 줄을 오류 위치로 보여 줍니다.
- **`t.Cleanup`** — `httptest.Server`를 테스트가 끝날 때 자동으로 닫습니다. 헬퍼 안에서 등록해도 테스트 종료 시 실행됩니다.
- **테스트가 실제 라우터를 그대로 쓴다** — `newRouter`를 테스트에서 재사용하므로 미들웨어 순서(요청 ID, Logger, Timeout, 인증 그룹)까지 실제와 같게 검증됩니다.
- **`strings.Contains`로 본문 확인** — 응답 JSON에서 상태 코드와 핵심 필드(`"code":"validation_failed"`, `"field":"title"` 등)를 검사합니다. 필드 순서까지 고정하고 싶다면 `map[string]any`로 언마샬해 비교하세요.

## 10. 공식 문서 링크

- [go-chi/chi — GitHub](https://github.com/go-chi/chi) — 라우터·`Group`·`Route`·미들웨어 목록
- [chi — pkg.go.dev](https://pkg.go.dev/github.com/go-chi/chi/v5) — `Router` 인터페이스(`Use`, `Group`, `Route`, `With`)
- [chi middleware — pkg.go.dev](https://pkg.go.dev/github.com/go-chi/chi/v5/middleware) — `RequestID`, `RealIP`, `Logger`, `Recoverer`, `Timeout`, `GetReqID`
- [golang-jwt/jwt v5 — pkg.go.dev](https://pkg.go.dev/github.com/golang-jwt/jwt/v5) — `NewWithClaims`, `ParseWithClaims`, `RegisteredClaims`
- [jwt v5 — ParseOption](https://pkg.go.dev/github.com/golang-jwt/jwt/v5#ParseOption) — `WithValidMethods`, `WithIssuer`, `WithExpirationRequired`, `WithTimeFunc`
- [net/http — pkg.go.dev](https://pkg.go.dev/net/http) — `MaxBytesReader`, `Server.ReadHeaderTimeout`, `Handler`
- [net/http/httptest — pkg.go.dev](https://pkg.go.dev/net/http/httptest) — `NewServer`
- [encoding/json — pkg.go.dev](https://pkg.go.dev/encoding/json#Decoder) — `DisallowUnknownFields`, `Encoder.SetEscapeHTML`
- [crypto/subtle — pkg.go.dev](https://pkg.go.dev/crypto/subtle#ConstantTimeCompare) — 상수 시간 바이트 비교
- [context — pkg.go.dev](https://pkg.go.dev/context#WithValue) — 요청 스코프 값 전달
- [UTF-8과 Go 문자열 — Go 블로그](https://go.dev/blog/strings) — 바이트 길이와 `utf8.RuneCountInString`
- [Go race detector — Go 문서](https://go.dev/doc/articles/race_detector) — `go test -race` 사용법과 cgo 요구 사항

다음 편(#7)은 TLS 인증서 만료·헬스체크 알림기로 운영 도구를 다룹니다.

## 오늘의 실무 포인트 (인사이트)

1. **`chi.Group`으로 인증 범위를 좁힌다** — 전역 `Use`는 요청 ID·로그·복구·타임아웃처럼 모든 경로에 필요한 것만 두고, JWT 인증처럼 경로 그룹에만 필요한 미들웨어는 `Group` 안의 `Use`로 붙이세요. `NewRouter`를 테스트에서 그대로 재사용하면 미들웨어 순서까지 회귀 테스트로 고정됩니다.
2. **JWT 검증은 "서명 확인"이 아니라 "허용 목록 확인"이다** — `WithValidMethods([]string{"HS256"})`와 키 함수의 알고리즘 검사 두 겹으로 다른 alg·`none` 토큰을 막고, `WithIssuer`·`WithExpirationRequired`로 클레임 조건을 명시하세요. 만료(`token_expired`)와 위조(`invalid_token`)를 나눠 응답하면 클라이언트가 다시 로그인할지 토큰을 다시 보낼지 결정할 수 있습니다.
3. **본문은 읽기 전에 제한한다** — `MaxBytesReader`·`DisallowUnknownFields`·단일 JSON 값 검사를 기본으로 걸고, 도메인 규칙(`trim` 후 1~100자, `utf8.RuneCountInString`)은 별도 함수로 두세요. 문법 오류 400과 규칙 위반 422를 구분하면 API 사용자가 원인을 바로 찾습니다.
4. **오류는 감싸고 `errors.Is`로 분기한다** — 도메인 오류(`NotFoundError`·`DuplicateError`)에 `Unwrap`을 붙이면 상태 코드 매핑은 `errors.Is`로, 응답 메시지는 `err.Error()`로 맥락까지 얻습니다. 모르는 오류는 로그에만 남기고 500으로 응답하세요.
5. **`-race`는 선택이 아니다** — 공유 맵을 `sync.RWMutex`로 지키고 `go test -race`를 한 번 돌리면 데이터 레이스가 있는 코드를 배포 전에 걸러냅니다. `SetEscapeHTML(false)`처럼 응답 문구가 `\u003c`로 깨지는 작은 문제도 `httptest` 본문 검사로 바로 잡힙니다.

## 자주 묻는 질문 (FAQ)

### Q. 표준 `net/http`에는 `ServeMux`가 있는데 `chi`를 왜 따로 쓰나요?

Go 1.22부터 `ServeMux`도 `GET /todos/{id}` 같은 메서드·파라미터 패턴을 지원해서 간단한 API는 표준만으로 충분합니다. `chi`를 쓰는 이유는 **미들웨어 생태계**입니다. `RequestID`·`Logger`·`Recoverer`·`Timeout`이 바로 있고, `Group`·`With`로 미들웨어를 경로 묶음 단위로 조합하기 쉬우며, 모든 핸들러가 표준 `http.Handler`라 나중에 다른 라이브러리와 섞어도 됩니다. 또한 `chi`는 표준 라이브러리 외에 의존성이 없어 `go.mod`를 거의 늘리지 않습니다.

### Q. JWT의 `sub`과 `username`을 따로 둔 이유는 무엇인가요?

`sub`(subject)은 RFC 7519 표준 클레임이라 토큰 라이브러리·게이트웨이가 기본으로 이해합니다. `username`을 따로 둔 것은 API 응답에서 읽기 쉬운 이름을 그대로 쓰기 위해서입니다. 실제 서비스에서는 사용자 id(불변)를 `sub`에, 표시용 이름을 `username`에 두고, 이름이 바뀌어도 기존 토큰이 가리키는 사용자를 잃지 않게 하는 방식을 권합니다. 인증 미들웨어는 이 클레임을 `context`에 넣어 핸들러가 꺼내 쓰므로, 핸들러는 JWT 형식을 전혀 몰라도 됩니다.

### Q. 토큰을 갱신(refresh)하려면 어떻게 해야 하나요?

이 글은 액세스 토큰 하나만 발급하고 `expires_in: 3600`(1시간) 뒤 만료됩니다. 만료되면 `token_expired` 401이 나오므로 다시 로그인해 새 토큰을 받습니다. 실서비스에서 로그인 유지가 필요하면 만료가 더 긴 **리프레시 토큰**을 내려 HttpOnly·Secure·SameSite 쿠키에 넣고, `POST /api/v1/auth/refresh`에서 검증 후 새 액세스 토큰을 발급하세요. 리프레시 토큰은 DB·저장소에 세션 id(`jti`)와 함께 저장해 폐기(로그아웃)를 지원하고, 비밀번호 변경 시 모두 무효화하는 것이 안전합니다.
