---
layout: post
title: "[Rust 실전 #6] axum REST API 실전 — 미들웨어·입력 검증·통일된 오류 응답"
description: "[Rust 실전 #6] axum 0.8로 Todo REST API를 만들며 라우팅·State·validator 입력 검증·ValidatedJson 추출기·Bearer 인증·요청 ID·타임아웃·CORS 미들웨어·통일된 오류 응답·oneshot 테스트를 실행 결과로 정리합니다."
date: 2027-01-01 08:10:00 +0900
categories: ["Rust"]
tags: ["Rust", "axum", "REST API", "미들웨어", "입력 검증", "tower"]
image:
  path: /images/rust-ep06.png
  alt: "미들웨어 링을 지나 라우트가 갈라지는 axum 웹 서버 게이트웨이를 표현한 차콜·오렌지 톤 3D 추상 이미지"
permalink: /rust-axum-rest-api-middleware-06/
---

> **Rust 실전 시리즈 #6** — 직전 편 [[Rust 실전 #5] sqlx + SQLite로 Todo CLI 업그레이드 — 커넥션 풀·마이그레이션·트랜잭션](https://blog.hoduri.com/rust-sqlx-sqlite-todo-cli-05/)에서 SQLite 저장소를 다졌고, async/await·우아한 종료는 [[Rust 실전 #4] tokio async/await·JoinSet·Semaphore로 동시 요청 제한과 우아한 종료까지](https://blog.hoduri.com/rust-async-tokio-semaphore-04/), 에러 설계는 [[Rust 실전 #3] thiserror·anyhow 에러 설계와 단위·통합 테스트 완전 정복](https://blog.hoduri.com/rust-error-testing-03/)에서 먼저 다졌습니다.

지금까지 만든 Todo 도구는 터미널에서 쓰는 CLI였습니다. 이번 편에서는 같은 Todo를 **HTTP REST API**로 꺼내면서 Rust 웹 서버의 표준 조합인 **`axum`** 을 다룹니다. 라우팅·상태 공유·입력 검증에 더해, 실제 서비스에서 빠질 수 없는 **미들웨어**(요청 ID, 구조화 로그, 타임아웃, CORS, Bearer 인증)와 **통일된 JSON 오류 응답**을 얹고, `tower::ServiceExt::oneshot`으로 서버를 띄우지 않고 라우터를 직접 호출하는 테스트까지 작성합니다.

이 글의 모든 코드는 `rustc 1.100.1` · `cargo 1.100.1`(edition 2024)에서 실제로 컴파일·실행한 결과를 그대로 실었습니다. 사용한 크레이트는 `axum 0.8.9`, `tokio 1.55.1`, `tower 0.5.3`, `tower-http 0.7.1`, `validator 0.21.0`, `serde 1.0.230`, `serde_json 1.0.158`, `chrono 0.4.46`, `tracing 0.1.45`, `tracing-subscriber 0.3.24`입니다.

## 3줄 핵심 요약

- **`axum` 0.8** 은 `Router::new()`에 `route`·`nest`로 경로를 붙이고 `with_state`로 공유 상태를 넘깁니다. 핸들러는 `State`, `Path`, `Query`, `Json` 같은 **추출기(extractor)** 인자를 받아 결과를 `IntoResponse` 타입으로 돌려줍니다.
- **입력 검증**은 `validator`의 `#[derive(Validate)]`로 규칙을 선언하고, `Json<T>` 대신 `ValidatedJson<T>`라는 커스텀 추출기를 써서 검증 실패를 **422 JSON**(`details`에 필드별 메시지)으로 바꿉니다.
- **미들웨어**는 `tower::ServiceBuilder`로 요청 ID → 로그 → 타임아웃 → CORS 순서를 정하고, 경로별 인증은 `route_layer(middleware::from_fn_with_state(...))`로 `/api/v1` 아래에만 붙입니다. 모든 오류는 `ApiError` 하나가 `{"code","message","details"}` JSON으로 변환합니다.

## 1. 프로젝트 구성 — `Cargo.toml`과 폴더

`axum`은 tokio 위에서 도는 웹 프레임워크이고, 미들웨어는 **tower** 생태계의 `Layer`를 그대로 씁니다. 그래서 이미 잘 만들어진 `tower-http` 레이어(요청 ID, 트레이싱, CORS)를 조립하면 되고, 부족한 부분만 `axum::middleware::from_fn`으로 직접 씁니다.

```bash
cargo new todo-axum && cd todo-axum
cargo add axum
cargo add tokio --features rt-multi-thread,macros,net,signal,time
cargo add tower --features util
cargo add tower-http --features trace,request-id,cors
cargo add validator --features derive
cargo add serde --features derive
cargo add serde_json tracing tracing-subscriber --features env-filter
cargo add chrono --no-default-features --features clock,std
```

`Cargo.toml`은 다음과 같습니다.

```toml
[package]
name = "todo-axum"
version = "0.1.0"
edition = "2024"

[dependencies]
axum = "0.8.9"
chrono = { version = "0.4.46", default-features = false, features = ["clock", "std"] }
serde = { version = "1.0.230", features = ["derive"] }
serde_json = "1.0.158"
tokio = { version = "1.55.1", features = ["rt-multi-thread", "macros", "net", "signal", "time"] }
tower = { version = "0.5.3", features = ["util"] }
tower-http = { version = "0.7.1", features = ["trace", "request-id", "cors"] }
tracing = "0.1.45"
tracing-subscriber = { version = "0.3.24", features = ["env-filter"] }
validator = { version = "0.21.0", features = ["derive"] }
```

`tower`의 `util` 기능은 테스트에서 쓰는 `ServiceExt::oneshot` 때문이고, `tokio`의 `signal`은 종료 신호를 받는 데 씁니다. `tracing-subscriber`의 `env-filter`는 `RUST_LOG` 환경변수로 로그 수준을 바꾸기 위해 켰습니다.

<div class="table-wrap" markdown="1">

| 항목 | `axum 0.8` (이 글) | `actix-web` |
| --- | --- | --- |
| 기반 런타임 | tokio (직접 고름) | actix-rt |
| 미들웨어 | tower `Layer`·`from_fn` | `wrap` / `Transform` |
| 핸들러 인자 | 추출기 타입으로 선언 | 추출기(`web::Json` 등) |
| 생태계 | `tower-http` 그대로 사용 | actix 전용 미들웨어 |
| 잘 맞는 곳 | tokio 기반 서비스, 라이브러리 조립 | 독립적인 웹 앱 |

</div>

프로젝트는 라이브러리(`src/lib.rs`)에 라우터 조립·미들웨어를, `src/main.rs`에 서버 기동만 두고, 나머지를 모듈로 나눴습니다.

```text
todo-axum/
├── Cargo.toml
├── src/
│   ├── lib.rs          AppState·require_auth·timeout·build_router
│   ├── main.rs         tracing 초기화·TcpListener·graceful shutdown
│   ├── handlers.rs     핸들러 + CreateTodo/UpdateTodo 검증 구조체
│   ├── validation.rs   ValidatedJson 추출기
│   ├── error.rs        ApiError와 IntoResponse 구현
│   └── store.rs        메모리 저장소(Store·Todo·Stats)
└── tests/
    └── api.rs          oneshot 통합 테스트 5개
```

## 2. 상태 공유와 라우터 — `AppState`·`nest`·`route_layer`

axum 핸들러는 여러 요청이 동시에 실행되므로 공유 상태는 `Clone` 가능한 핸들(보통 `Arc`)으로 넘깁니다. `AppState`에는 Todo 저장소 `Arc<Store>`와 API 토큰 `Arc<str>`을 담았습니다.

```rust
#[derive(Clone)]
pub struct AppState {
    pub store: Arc<Store>,
    pub api_token: Arc<str>,
}

impl AppState {
    pub fn new(api_token: impl Into<Arc<str>>) -> Self {
        Self {
            store: Arc::new(Store::new()),
            api_token: api_token.into(),
        }
    }
}
```

라우터는 공개 경로(`/health`)와 인증이 필요한 `/api/v1` 묶음으로 나눕니다. 핵심은 인증 미들웨어를 `route_layer`로 `/api/v1` 라우터에만 붙이는 것입니다. `layer`와 달리 `route_layer`는 **매칭된 경로가 있는 요청에만** 실행되어, 없는 경로(404)에 401이 먼저 나오는 일을 막습니다.

```rust
pub fn build_router(state: AppState) -> Router {
    let protected = Router::new()
        .route(
            "/todos",
            get(handlers::list_todos).post(handlers::create_todo),
        )
        .route(
            "/todos/{id}",
            get(handlers::get_todo)
                .patch(handlers::update_todo)
                .delete(handlers::delete_todo),
        )
        .route("/stats", get(handlers::stats))
        // route_layer는 이 라우터에 매칭된 요청에만 붙는다(404에는 붙지 않는다).
        .route_layer(middleware::from_fn_with_state(
            state.clone(),
            require_auth,
        ));

    // ... 미들웨어 조립은 5절에서 ...

    Router::new()
        .route("/health", get(handlers::health))
        .nest("/api/v1", protected)
        .layer(middleware)
        .with_state(state)
}
```

<div class="table-wrap" markdown="1">

| 메서드 · 경로 | 인증 | 요청 본문 | 응답 |
| --- | --- | --- | --- |
| `GET /health` | 없음 | 없음 | `200` `{"status":"ok",...}` |
| `GET /api/v1/todos?done=true\|false` | Bearer | 없음 | `200` Todo 배열 |
| `POST /api/v1/todos` | Bearer | `{"title":"..."}` | `201` Todo / `409`·`422` 오류 |
| `GET /api/v1/todos/{id}` | Bearer | 없음 | `200` Todo / `404` |
| `PATCH /api/v1/todos/{id}` | Bearer | `{"title":"..."}` 또는 `{"done":true}` | `200` Todo / `400`·`404`·`409`·`422` |
| `DELETE /api/v1/todos/{id}` | Bearer | 없음 | `204` / `404` |
| `GET /api/v1/stats` | Bearer | 없음 | `200` `{"total":..,"open":..,"done":..}` |

</div>

path 파라미터 문법은 axum 0.8에서 `{id}`입니다(0.7 이전의 `:id`는 0.8에서 오류가 납니다). 저장소는 #5의 SQLite 스키마와 같은 필드를 가진 메모리 구조체로 두고, `RwLock`으로 읽기는 병렬·쓰기는 직렬화했습니다. 나중에 #5의 `sqlx` 저장소를 같은 `AppState`에 꽂으면 핸들러는 그대로 둔 채 영속화만 바꿀 수 있습니다.

## 3. 핸들러 — 추출기와 `IntoResponse`

핸들러는 `State<AppState>`로 저장소를 꺼내고, `Path<u64>`·`Query<ListQuery>`로 경로·쿼리를 받고, 생성·수정은 4절의 `ValidatedJson<T>`로 검증된 본문을 받습니다. 반환형은 `Result<..., ApiError>` 또는 `Json<...>`입니다.

```rust
pub async fn list_todos(
    State(state): State<AppState>,
    Query(query): Query<ListQuery>,
) -> Json<Vec<Todo>> {
    Json(state.store.list(query.done))
}

pub async fn create_todo(
    State(state): State<AppState>,
    ValidatedJson(input): ValidatedJson<CreateTodo>,
) -> Result<(StatusCode, Json<Todo>), ApiError> {
    let todo = state.store.create(input.title.trim().to_string())?;
    Ok((StatusCode::CREATED, Json(todo)))
}

pub async fn update_todo(
    State(state): State<AppState>,
    Path(id): Path<u64>,
    ValidatedJson(input): ValidatedJson<UpdateTodo>,
) -> Result<Json<Todo>, ApiError> {
    if input.title.is_none() && input.done.is_none() {
        return Err(ApiError::BadRequest(
            "title 또는 done 중 하나는 필요합니다".into(),
        ));
    }
    let title = input.title.map(|t| t.trim().to_string());
    Ok(Json(state.store.update(id, title, input.done)?))
}

pub async fn delete_todo(
    State(state): State<AppState>,
    Path(id): Path<u64>,
) -> Result<StatusCode, ApiError> {
    state.store.delete(id)?;
    Ok(StatusCode::NO_CONTENT)
}
```

- **`Json<T>`와 `(StatusCode, Json<T>)`** — 둘 다 `IntoResponse`를 구현하므로 그대로 반환형으로 쓸 수 있습니다. `Json`은 `content-type: application/json`을 붙이고, 상태 코드를 바꾸려면 튜플로 감쌉니다.
- **`Path<u64>`** — `"/todos/{id}"`의 `{id}`를 파싱해 넣습니다. `abc`처럼 정수가 아니면 axum 기본 거부 응답(400 텍스트)이 나갑니다. JSON 오류로 통일하고 싶다면 `Path<String>`으로 받아 직접 파싱하거나 `Result<Path<u64>, PathRejection>`을 인자로 받습니다.
- **`StoreError` → `ApiError`** — `impl From<StoreError> for ApiError`가 있으므로 `state.store.get(id)?`처럼 `?`만 붙이면 `NotFound`는 404, `Duplicate`는 409로 바뀝니다.
- **DB 오류는 내보내지 않는다** — `StoreError::Duplicate`의 메시지는 도메인 문장만 담고, 내부 오류는 `ApiError::Internal`로 500에 넣되 원시 원인은 로그에만 남기는 것이 안전합니다.

## 4. 입력 검증 — `validator` + `ValidatedJson<T>`

검증 규칙은 요청 구조체에 붙입니다. `validator`는 `Option<T>` 필드가 `Some`일 때만 규칙을 실행하므로, 부분 수정(`PATCH`) 구조체에서도 그대로 쓸 수 있습니다.

```rust
/// 제목 검증: 앞뒤 공백을 뺀 값이 비어 있지 않고 100자 이하여야 한다.
pub fn validate_title(title: &str) -> Result<(), ValidationError> {
    let trimmed = title.trim();
    if trimmed.is_empty() {
        return Err(ValidationError::new("empty_title")
            .with_message("제목은 비어 있을 수 없습니다".into()));
    }
    if trimmed.chars().count() > 100 {
        return Err(ValidationError::new("too_long")
            .with_message("제목은 100자 이하여야 합니다".into()));
    }
    Ok(())
}

#[derive(Debug, Deserialize, Validate)]
pub struct CreateTodo {
    #[validate(custom(function = "validate_title"))]
    pub title: String,
}

#[derive(Debug, Deserialize, Validate)]
pub struct UpdateTodo {
    #[validate(custom(function = "validate_title"))]
    pub title: Option<String>,
    pub done: Option<bool>,
}
```

문제는 기본 `Json<T>` 추출기가 **역직렬화까지만** 하고 `validate()`는 불러 주지 않는다는 점입니다. 그래서 `Json<T>`를 감싸 검증까지 수행하는 추출기를 직접 만듭니다. `FromRequest`만 구현하면 어떤 핸들러 인자로도 쓸 수 있습니다.

```rust
/// JSON 본문을 역직렬화한 뒤 `validator::Validate`를 실행하는 추출기.
/// `Json<T>`와 똑같이 핸들러 인자에 쓰지만, 검증 실패가 422 JSON 응답으로 나간다.
pub struct ValidatedJson<T>(pub T);

impl<T, S> FromRequest<S> for ValidatedJson<T>
where
    T: DeserializeOwned + Validate,
    S: Send + Sync,
{
    type Rejection = ApiError;

    async fn from_request(req: Request, state: &S) -> Result<Self, Self::Rejection> {
        // JsonRejection의 상태 코드를 그대로 살린다:
        // 문법 오류 400, 필드 누락·타입 불일치 422, Content-Type 누락 415.
        let Json(value) = Json::<T>::from_request(req, state)
            .await
            .map_err(|rejection| ApiError::InvalidBody {
                status: rejection.status(),
                message: rejection.body_text(),
            })?;

        value.validate().map_err(ApiError::validation)?;
        Ok(ValidatedJson(value))
    }
}
```

`JsonRejection`의 `status()`에는 이미 구분이 들어 있습니다. 문법 오류(`JsonSyntaxError`)는 400, 필드 누락·타입 불일치(`JsonDataError`)는 422, `Content-Type` 누락은 415입니다. 서버를 띄우고 실제로 보내 봅니다.

```bash
B=http://127.0.0.1:8081
T='Authorization: Bearer demo-secret'
# 빈 제목(공백만)
curl -s -w ' [%{http_code}]\n' -X POST -H "$T" -H 'Content-Type: application/json' -d '{"title":"   "}' $B/api/v1/todos
# 101자 제목
curl -s -w ' [%{http_code}]\n' -X POST -H "$T" -H 'Content-Type: application/json' -d "{\"title\":\"$(python3 -c 'print("가"*101)')\"}" $B/api/v1/todos
# 필드 누락 / 깨진 JSON / Content-Type 누락
curl -s -w ' [%{http_code}]\n' -X POST -H "$T" -H 'Content-Type: application/json' -d '{}' $B/api/v1/todos
curl -s -w ' [%{http_code}]\n' -X POST -H "$T" -H 'Content-Type: application/json' -d '{bad' $B/api/v1/todos
curl -s -w ' [%{http_code}]\n' -X POST -H "$T" -d '{"title":"x"}' $B/api/v1/todos
```

```text
{"code":"validation_failed","message":"입력값을 확인하세요","details":[{"field":"title","message":"제목은 비어 있을 수 없습니다"}]} [422]
{"code":"validation_failed","message":"입력값을 확인하세요","details":[{"field":"title","message":"제목은 100자 이하여야 합니다"}]} [422]
{"code":"invalid_body","message":"Failed to deserialize the JSON body into the target type: missing field `title` at line 1 column 2"} [422]
{"code":"invalid_body","message":"Failed to parse the request body as JSON: key must be a string at line 1 column 2"} [400]
{"code":"invalid_body","message":"Expected request with `Content-Type: application/json`"} [415]
```

- **직접 만든 검증 함수** — `length(min = 1, max = 100)`는 `trim()` 전 문자열을 그대로 보기 때문에 공백만 있는 `"   "`도 3자로 통과합니다. 앞뒤 공백을 뺀 값이 비어 있지 않은지, 글자 수(`chars().count()`)가 100 이하인지를 함께 보려고 `custom` 함수를 썼습니다(validator 0.21의 `String` 길이는 바이트가 아니라 글자 수를 셉니다).
- **`ValidationErrors::field_errors()`** — 필드 이름 → `ValidationError` 목록 맵을 줍니다. `ApiError::validation`이 이를 `{"field","message"}` 배열로 펼쳐 `details`에 담습니다. `message`가 없으면 `code`를 그대로 씁니다.
- **`#[validate(custom(function = "..."))]`의 인자** — 필드 타입 `String`이면 `&str`을 받는 함수가, `Option<String>`이면 `Some` 안의 `&String`이 전달됩니다. 그래서 `validate_title(&str)` 하나로 두 구조체가 같은 규칙을 씁니다.
- **`trim()`은 핸들러에서** — 검증은 앞뒤 공백을 뺀 값으로 판단하지만, 저장할 때도 `input.title.trim()`을 다시 적용해 `"  우유 사기  "`가 `"우유 사기"`로 저장됩니다(아래 실행 결과 참고).
- **모르는 필드는 통과** — `serde` 기본 설정은 알 수 없는 JSON 필드를 무시합니다. 엄격하게 거부하려면 `#[serde(deny_unknown_fields)]`를 붙입니다.

## 5. 미들웨어 — `ServiceBuilder`로 순서 정하기

미들웨어는 `tower::ServiceBuilder`로 한 번에 조립합니다. `ServiceBuilder`는 **위에서 위쪽이 가장 바깥**이고, 요청은 위→아래로, 응답은 아래→위로 지나갑니다. 이 순서를 코드에 그대로 적어 두면 나중에 읽기도 쉽습니다.

```rust
// ServiceBuilder는 위에서 아래 순서로 요청이 지나간다(맨 위가 가장 바깥).
let middleware = ServiceBuilder::new()
    .layer(SetRequestIdLayer::x_request_id(MakeRequestUuid))
    .layer(PropagateRequestIdLayer::x_request_id())
    .layer(
        TraceLayer::new_for_http()
            .make_span_with(DefaultMakeSpan::new().level(Level::INFO))
            .on_response(DefaultOnResponse::new().level(Level::INFO)),
    )
    .layer(middleware::from_fn(timeout))
    // CorsLayer는 안쪽 응답 본문이 Default를 구현해야 해서(0.7) 가장 안쪽에 둔다.
    .layer(
        CorsLayer::new()
            .allow_origin(Any)
            .allow_methods([Method::GET, Method::POST, Method::PATCH, Method::DELETE])
            .allow_headers([header::AUTHORIZATION, header::CONTENT_TYPE]),
    );
```

각 레이어의 역할은 다음과 같습니다.

- **`SetRequestIdLayer` + `PropagateRequestIdLayer`** — 요청에 `x-request-id`가 없으면 UUID v4를 만들고, `PropagateRequestIdLayer`가 그 값을 응답 헤더에 복사합니다. 클라이언트가 보낸 ID가 있으면 그대로 이어 줍니다.
- **`TraceLayer`** — 요청마다 `method`·`uri`가 붙은 span을 만들고 응답 시 `latency`·`status`를 로그로 남깁니다. 기본 수준은 DEBUG라서 `Level::INFO`로 올렸습니다.
- **`from_fn(timeout)`** — 10초 안에 응답하지 않으면 408 JSON 오류로 끝냅니다. `tower-http 0.7`의 `TimeoutLayer`는 오류 대신 빈 408 응답을 직접 돌려주므로, 본문 있는 JSON 오류를 원해 `tokio::time::timeout`을 감싼 작은 미들웨어를 썼습니다.
- **`CorsLayer`** — 브라우저의 다른 출처 요청을 허용합니다. `tower-http 0.7`의 `CorsLayer`는 안쪽 서비스의 응답 본문이 `Default`를 구현해야 해서(0.6과 달라진 점) `TraceLayer` 바깥에 두면 컴파일이 안 됩니다. 그래서 가장 안쪽에 두었고, CORS 헤더는 응답이 빠져나오며 그대로 붙습니다.

타임아웃 미들웨어와 인증 미들웨어는 `axum::middleware::from_fn` 계열로 직접 씁니다. `from_fn_with_state`를 쓰면 `AppState`를 그대로 꺼내 쓸 수 있습니다.

```rust
/// 10초 안에 응답을 끝내지 못하면 408 JSON 오류로 마무리하는 타임아웃 미들웨어.
pub async fn timeout(req: Request, next: Next) -> Result<Response, ApiError> {
    match tokio::time::timeout(Duration::from_secs(10), next.run(req)).await {
        Ok(response) => Ok(response),
        Err(_) => Err(ApiError::RequestTimeout),
    }
}

/// `/api/v1` 아래 모든 경로에 붙는 Bearer 토큰 인증 미들웨어.
pub async fn require_auth(
    State(state): State<AppState>,
    mut req: Request,
    next: Next,
) -> Result<Response, ApiError> {
    let token = req
        .headers()
        .get(header::AUTHORIZATION)
        .and_then(|v| v.to_str().ok())
        .and_then(|v| v.strip_prefix("Bearer "))
        .map(str::trim)
        .filter(|t| !t.is_empty());

    match token {
        Some(token) if constant_time_eq(token.as_bytes(), state.api_token.as_bytes()) => {
            req.extensions_mut().insert(AuthUser);
            Ok(next.run(req).await)
        }
        Some(_) => Err(ApiError::Unauthorized(
            "Bearer 토큰이 올바르지 않습니다".into(),
        )),
        None => Err(ApiError::Unauthorized(
            "Authorization: Bearer <토큰> 헤더가 필요합니다".into(),
        )),
    }
}
```

`constant_time_eq`는 두 바이트열의 모든 바이트를 XOR로 훑어 비교하는 작은 함수입니다. `==`는 앞에서부터 다르면 바로 멈춰서 비교 시간이 토큰 내용에 따라 달라질 수 있어, 토큰 비교에는 상수 시간 비교를 씁니다. 인증을 통과한 요청에는 `req.extensions_mut().insert(AuthUser)`로 표식을 남겨, 뒤에 붙는 핸들러가 `Extension<AuthUser>`로 "인증된 요청"임을 확인할 수 있게 했습니다.

서버를 띄우고 토큰 없이·틀린 토큰으로 불러 보면 다음과 같습니다.

```bash
curl -s -i http://127.0.0.1:8081/api/v1/todos
curl -s -w ' [%{http_code}]\n' -H 'Authorization: Bearer nope' http://127.0.0.1:8081/api/v1/todos
```

```text
HTTP/1.1 401 Unauthorized
content-type: application/json
www-authenticate: Bearer
access-control-allow-origin: *
x-request-id: 9222d3a5-9340-41e6-a6bc-0ba6012bcf90
content-length: 92

{"code":"unauthorized","message":"Authorization: Bearer <토큰> 헤더가 필요합니다"}
{"code":"unauthorized","message":"Bearer 토큰이 올바르지 않습니다"} [401]
```

같은 요청들의 서버 로그(`TraceLayer` + `tracing-subscriber`)입니다. 요청마다 한 줄씩, 메서드·경로·상태 코드·처리 시간이 남습니다.

```text
2026-12-31T23:19:11.206935Z  INFO todo_axum: todo-axum listening on http://127.0.0.1:8081
2026-12-31T23:19:11.211620Z  INFO request{method=GET uri=/health version=HTTP/1.1}: tower_http::trace::on_response: finished processing request latency=0 ms status=200
2026-12-31T23:19:11.225045Z  INFO request{method=GET uri=/api/v1/todos version=HTTP/1.1}: tower_http::trace::on_response: finished processing request latency=0 ms status=401
2026-12-31T23:19:11.242365Z  INFO request{method=POST uri=/api/v1/todos version=HTTP/1.1}: tower_http::trace::on_response: finished processing request latency=0 ms status=201
2026-12-31T23:19:11.260095Z  INFO request{method=POST uri=/api/v1/todos version=HTTP/1.1}: tower_http::trace::on_response: finished processing request latency=0 ms status=409
```

`x-request-id`는 응답 헤더에 그대로 돌아오고, 클라이언트가 보낸 값이 있으면 그것을 유지합니다.

```bash
curl -s -i -H 'x-request-id: req-1234' http://127.0.0.1:8081/health | grep -i x-request-id
```

```text
x-request-id: req-1234
```

CORS 사전 요청(`OPTIONS`)도 보내 봤습니다. `CorsLayer`가 허용 메서드·헤더를 붙여 `200`으로 답합니다.

```bash
curl -s -i -X OPTIONS http://127.0.0.1:8081/api/v1/todos \
  -H 'Origin: https://example.com' -H 'Access-Control-Request-Method: POST'
```

```text
HTTP/1.1 200 OK
access-control-allow-methods: GET,POST,PATCH,DELETE
access-control-allow-headers: authorization,content-type
access-control-allow-origin: *
x-request-id: 3fceb5b8-914c-495d-a6cb-7a4ea21d7369
allow: GET,HEAD,POST
content-length: 0
```

(`allow: GET,HEAD,POST`는 안쪽 라우터가 OPTIONS에 대해 만든 405 응답 헤더가 그대로 실려 나온 것입니다. CORS 헤더가 정상적으로 붙은 것을 확인하는 데는 문제없습니다.)

## 6. 통일된 오류 응답 — `ApiError`와 `IntoResponse`

핸들러·추출기·미들웨어가 서로 다른 형태로 오류를 내보내면 클라이언트가 처리하기 어렵습니다. 그래서 모든 오류를 `ApiError` 하나로 모으고, `IntoResponse` 한 곳에서 `{"code","message","details"}` JSON으로 바꿉니다.

```rust
/// 핸들러·미들웨어·추출기가 공통으로 돌려주는 API 오류.
#[derive(Debug)]
pub enum ApiError {
    BadRequest(String),
    InvalidBody { status: StatusCode, message: String },
    Unauthorized(String),
    NotFound(String),
    Conflict(String),
    Validation(Vec<FieldError>),
    RequestTimeout,
    Internal(String),
}

impl IntoResponse for ApiError {
    fn into_response(self) -> Response {
        let (status, code, message, details) = match self {
            ApiError::BadRequest(message) => (StatusCode::BAD_REQUEST, "bad_request", message, vec![]),
            ApiError::InvalidBody { status, message } => (status, "invalid_body", message, vec![]),
            ApiError::Unauthorized(message) => {
                (StatusCode::UNAUTHORIZED, "unauthorized", message, vec![])
            }
            ApiError::NotFound(message) => (StatusCode::NOT_FOUND, "not_found", message, vec![]),
            ApiError::Conflict(message) => (StatusCode::CONFLICT, "conflict", message, vec![]),
            ApiError::Validation(details) => (
                StatusCode::UNPROCESSABLE_ENTITY,
                "validation_failed",
                "입력값을 확인하세요".to_string(),
                details,
            ),
            ApiError::RequestTimeout => (
                StatusCode::REQUEST_TIMEOUT,
                "timeout",
                "요청 처리 시간이 초과되었습니다".to_string(),
                vec![],
            ),
            ApiError::Internal(message) => (
                StatusCode::INTERNAL_SERVER_ERROR,
                "internal_error",
                message,
                vec![],
            ),
        };

        let body = ErrorBody { code, message, details };
        let mut response = (status, Json(body)).into_response();
        if status == StatusCode::UNAUTHORIZED {
            response
                .headers_mut()
                .insert(header::WWW_AUTHENTICATE, HeaderValue::from_static("Bearer"));
        }
        response
    }
}
```

`ApiError`를 핸들러 반환형의 오류 타입(`Result<T, ApiError>`)으로 쓰면 `IntoResponse`가 자동으로 적용됩니다. `from_fn` 미들웨어도 `Result<Response, ApiError>`를 반환할 수 있어, 인증 실패·타임아웃도 같은 본문 형식으로 나갑니다. 401에는 `WWW-Authenticate: Bearer` 헤더를 함께 붙였습니다.

<div class="table-wrap" markdown="1">

| 상황 | 상태 코드 | `code` |
| --- | --- | --- |
| 제목 검증 실패(빈 값·100자 초과) | `422 Unprocessable Entity` | `validation_failed` |
| JSON 문법 오류 · 필드 누락 · Content-Type 누락 | `400` · `422` · `415` | `invalid_body` |
| 인증 헤더 없음 · 틀린 토큰 | `401 Unauthorized` | `unauthorized` |
| 없는 id 조회·수정·삭제 | `404 Not Found` | `not_found` |
| 같은 제목으로 생성·수정 | `409 Conflict` | `conflict` |
| 빈 PATCH(`{}`) | `400 Bad Request` | `bad_request` |
| 10초 타임아웃 | `408 Request Timeout` | `timeout` |

</div>

## 7. 전체 동작 — 서버 실행과 curl 세션

`src/main.rs`는 `tracing_subscriber`를 초기화하고, `API_TOKEN`·`ADDR` 환경변수를 읽어 `TcpListener`로 서버를 띄운 뒤 `ctrl_c`가 오면 graceful shutdown 합니다.

```rust
#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    tracing_subscriber::fmt()
        .with_env_filter(
            EnvFilter::try_from_default_env()
                .unwrap_or_else(|_| EnvFilter::new("todo_axum=info,tower_http=info")),
        )
        .init();

    let token = std::env::var("API_TOKEN").unwrap_or_else(|_| "dev-secret-token".to_string());
    let addr: SocketAddr = std::env::var("ADDR")
        .unwrap_or_else(|_| "127.0.0.1:8080".to_string())
        .parse()?;

    let app = build_router(AppState::new(token));
    let listener = TcpListener::bind(addr).await?;
    tracing::info!("todo-axum listening on http://{addr}");
    axum::serve(listener, app)
        .with_graceful_shutdown(shutdown_signal())
        .await?;
    Ok(())
}
```

```bash
API_TOKEN=demo-secret ADDR=127.0.0.1:8081 cargo run -q
```

다른 터미널에서 생성 → 중복 → 완료 → 조회 → 통계 → 삭제 순서로 요청했습니다.

```bash
B=http://127.0.0.1:8081
T='Authorization: Bearer demo-secret'
curl -s -H "$T" $B/api/v1/todos
curl -s -w ' [%{http_code}]\n' -X POST -H "$T" -H 'Content-Type: application/json' -d '{"title":"  우유 사기  "}' $B/api/v1/todos
curl -s -w ' [%{http_code}]\n' -X POST -H "$T" -H 'Content-Type: application/json' -d '{"title":"Rust 복습"}' $B/api/v1/todos
curl -s -w ' [%{http_code}]\n' -X POST -H "$T" -H 'Content-Type: application/json' -d '{"title":"Go 복습"}' $B/api/v1/todos
curl -s -w ' [%{http_code}]\n' -X POST -H "$T" -H 'Content-Type: application/json' -d '{"title":"우유 사기"}' $B/api/v1/todos
curl -s -w ' [%{http_code}]\n' -X PATCH -H "$T" -H 'Content-Type: application/json' -d '{"done":true}' $B/api/v1/todos/1
curl -s -H "$T" "$B/api/v1/todos?done=true"
curl -s -H "$T" $B/api/v1/stats
curl -s -w ' [%{http_code}]\n' -H "$T" $B/api/v1/todos/99
curl -s -w '[%{http_code}]\n' -X DELETE -H "$T" $B/api/v1/todos/3
curl -s -H "$T" $B/api/v1/stats
```

```text
[]
{"id":1,"title":"우유 사기","done":false,"created_at":"2026-12-31T23:19:11Z","done_at":null} [201]
{"id":2,"title":"Rust 복습","done":false,"created_at":"2026-12-31T23:19:11Z","done_at":null} [201]
{"id":3,"title":"Go 복습","done":false,"created_at":"2026-12-31T23:19:11Z","done_at":null} [201]
{"code":"conflict","message":"이미 같은 제목이 있습니다: 우유 사기"} [409]
{"id":1,"title":"우유 사기","done":true,"created_at":"2026-12-31T23:19:11Z","done_at":"2026-12-31T23:19:11Z"} [200]
[{"id":1,"title":"우유 사기","done":true,"created_at":"2026-12-31T23:19:11Z","done_at":"2026-12-31T23:19:11Z"}]
{"total":3,"open":2,"done":1}
{"code":"not_found","message":"할 일을 찾을 수 없습니다: id=99"} [404]
[204]
{"total":2,"open":1,"done":1}
```

- **앞뒤 공백 정리** — `{"title":"  우유 사기  "}`가 `"우유 사기"`로 저장됐습니다. 검증과 저장 모두 `trim()`을 거칩니다.
- **시각 형식** — `chrono::Utc::now().to_rfc3339_opts(SecondsFormat::Secs, true)`로 `2026-12-31T23:19:11Z` 같은 UTC RFC 3339 문자열을 만듭니다.
- **`done_at`** — 완료 전에는 `null`, `done: true`로 바꾸면 그 시각이 채워지고, `done: false`로 되돌리면 다시 `null`이 됩니다.
- **`?done=true`** — `Query<ListQuery>`의 `done: Option<bool>`로 받아 `true`/`false`면 거르고 없으면 전체를 돌려줍니다. `done=abc`는 axum 기본 쿼리 거부 응답(400)이 나갑니다.

## 8. 테스트 — `oneshot`으로 서버 없이 라우터 호출

통합 테스트(`tests/api.rs`)는 포트를 열지 않고 `tower::ServiceExt::oneshot`으로 `Router`를 직접 호출합니다. 요청 하나를 보내고 응답 본문을 `axum::body::to_bytes`로 읽는 작은 헬퍼 두 개면 끝입니다.

```rust
use axum::Router;
use axum::body::{Body, to_bytes};
use axum::http::{Request, StatusCode, header};
use serde_json::Value;
use tower::ServiceExt;
use todo_axum::{AppState, build_router};

const TOKEN: &str = "test-token";

fn app() -> Router {
    build_router(AppState::new(TOKEN))
}

fn request(method: &str, uri: &str, token: Option<&str>, body: Option<&str>) -> Request<Body> {
    let mut builder = Request::builder().method(method).uri(uri);
    if let Some(token) = token {
        builder = builder.header(header::AUTHORIZATION, format!("Bearer {token}"));
    }
    match body {
        Some(json) => builder
            .header(header::CONTENT_TYPE, "application/json")
            .body(Body::from(json.to_string()))
            .unwrap(),
        None => builder.body(Body::empty()).unwrap(),
    }
}

async fn send(app: &Router, req: Request<Body>) -> (StatusCode, axum::http::HeaderMap, Value) {
    let response = app.clone().oneshot(req).await.unwrap();
    let status = response.status();
    let headers = response.headers().clone();
    let bytes = to_bytes(response.into_body(), usize::MAX).await.unwrap();
    let json = if bytes.is_empty() {
        Value::Null
    } else {
        serde_json::from_slice(&bytes)
            .unwrap_or(Value::String(String::from_utf8_lossy(&bytes).to_string()))
    };
    (status, headers, json)
}
```

테스트 5개는 헬스체크, 인증, 요청 ID, 생성·검증, 수정·삭제·404를 다룹니다.

{% raw %}
```rust
#[tokio::test]
async fn create_list_and_validation() {
    let app = app();

    // 정상 생성 → 201, 앞뒤 공백은 잘라 저장
    let (status, _, created) = send(
        &app,
        request("POST", "/api/v1/todos", Some(TOKEN), Some(r#"{"title":"  우유 사기  "}"#)),
    )
    .await;
    assert_eq!(status, StatusCode::CREATED);
    assert_eq!(created["id"], 1);
    assert_eq!(created["title"], "우유 사기");
    assert_eq!(created["done"], false);

    // 같은 제목 → 409
    let (status, _, body) = send(
        &app,
        request("POST", "/api/v1/todos", Some(TOKEN), Some(r#"{"title":"우유 사기"}"#)),
    )
    .await;
    assert_eq!(status, StatusCode::CONFLICT);
    assert_eq!(body["code"], "conflict");

    // 빈 제목(공백만) → 422 + details
    let (status, _, body) = send(
        &app,
        request("POST", "/api/v1/todos", Some(TOKEN), Some(r#"{"title":"   "}"#)),
    )
    .await;
    assert_eq!(status, StatusCode::UNPROCESSABLE_ENTITY);
    assert_eq!(body["code"], "validation_failed");
    assert_eq!(body["details"][0]["field"], "title");

    // 101자 → 422
    let long = format!(r#"{{"title":"{}"}}"#, "가".repeat(101));
    let (status, _, body) = send(
        &app,
        request("POST", "/api/v1/todos", Some(TOKEN), Some(&long)),
    )
    .await;
    assert_eq!(status, StatusCode::UNPROCESSABLE_ENTITY);
    assert_eq!(body["details"][0]["message"], "제목은 100자 이하여야 합니다");

    // 필드 누락 → 422(invalid_body), 문법 오류 → 400
    let (status, _, body) = send(
        &app,
        request("POST", "/api/v1/todos", Some(TOKEN), Some(r#"{}"#)),
    )
    .await;
    assert_eq!(status, StatusCode::UNPROCESSABLE_ENTITY);
    assert_eq!(body["code"], "invalid_body");

    let (status, _, body) = send(
        &app,
        request("POST", "/api/v1/todos", Some(TOKEN), Some("{bad")),
    )
    .await;
    assert_eq!(status, StatusCode::BAD_REQUEST);
    assert_eq!(body["code"], "invalid_body");

    // 목록 조회
    let (status, _, list) = send(
        &app,
        request("GET", "/api/v1/todos", Some(TOKEN), None),
    )
    .await;
    assert_eq!(status, StatusCode::OK);
    assert_eq!(list.as_array().unwrap().len(), 1);
}
```
{% endraw %}

```bash
cargo test
```

```text
running 5 tests
test health_is_public_and_has_request_id ... ok
test protected_route_requires_bearer_token ... ok
test patch_delete_and_not_found ... ok
test request_id_header_is_propagated ... ok
test create_list_and_validation ... ok

test result: ok. 5 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.03s
```

- **`app.clone().oneshot(req)`** — `Router`는 `Clone`이므로 테스트마다 `app()`로 새로 만들거나 clone해서 씁니다. 실제 소켓을 열지 않아 빠르고(5개 0.03초), 포트 충돌이 없습니다.
- **`to_bytes(response.into_body(), usize::MAX)`** — 응답 본문을 `Bytes`로 모읍니다. 상한을 두려면 `usize::MAX` 대신 바이트 수를 넘깁니다.
- **헤더 검사** — `x-request-id`가 비어 있지 않은지, 요청에 넣은 `req-1234`가 응답에 그대로 오는지, 401 응답에 `WWW-Authenticate: Bearer`가 붙는지를 헤더 맵에서 확인합니다.
- **`#[tokio::test]`** — #4에서 쓴 것처럼 tokio 런타임 위에서 `async` 테스트를 실행합니다. `tokio`의 `macros`·`rt-multi-thread` 기능이 dev에서도 필요합니다.

## 9. 공식 문서 링크

- [axum — 공식 문서](https://docs.rs/axum/latest/axum/) — `Router`, `serve`, 추출기, `middleware::from_fn`
- [axum::Router — docs.rs](https://docs.rs/axum/latest/axum/struct.Router.html) — `route`, `nest`, `route_layer`, `layer`, `with_state`
- [axum::extract::FromRequest — docs.rs](https://docs.rs/axum/latest/axum/extract/trait.FromRequest.html) — 커스텀 추출기 구현
- [axum::middleware — docs.rs](https://docs.rs/axum/latest/axum/middleware/index.html) — `from_fn`, `from_fn_with_state`와 미들웨어 순서
- [axum::response::IntoResponse — docs.rs](https://docs.rs/axum/latest/axum/response/trait.IntoResponse.html) — 오류 타입을 응답으로 바꾸기
- [axum::body::to_bytes — docs.rs](https://docs.rs/axum/latest/axum/body/fn.to_bytes.html) — 테스트에서 응답 본문 읽기
- [tower::ServiceBuilder — docs.rs](https://docs.rs/tower/latest/tower/struct.ServiceBuilder.html) — 레이어 합성과 순서
- [tower-http::trace::TraceLayer — docs.rs](https://docs.rs/tower-http/latest/tower_http/trace/struct.TraceLayer.html) — 요청 span·응답 로그
- [tower-http::request_id — docs.rs](https://docs.rs/tower-http/latest/tower_http/request_id/index.html) — `SetRequestIdLayer`, `PropagateRequestIdLayer`, `MakeRequestUuid`
- [tower-http::cors::CorsLayer — docs.rs](https://docs.rs/tower-http/latest/tower_http/cors/struct.CorsLayer.html) — 허용 출처·메서드·헤더
- [validator — GitHub (Keats/validator)](https://github.com/Keats/validator) — `#[derive(Validate)]`, `custom` 함수, `ValidationErrors`
- [tokio::time::timeout — docs.rs](https://docs.rs/tokio/latest/tokio/time/fn.timeout.html) — 타임아웃 미들웨어의 기반

다음 편(#7)은 이 API를 운영 도구로 넓혀 대용량 로그 분석 CLI를 다룹니다.

## 오늘의 실무 포인트 (인사이트)

1. **검증은 추출기에서 끝낸다** — 핸들러마다 `if title.is_empty()`를 반복하지 말고 `ValidatedJson<T>` 같은 추출기로 검증을 끌어올리면, 검증을 빠뜨린 핸들러가 생길 수 없고 오류 응답 형식도 한 곳에서 정해집니다. `custom` 검증 함수는 `trim()`과 글자 수(`chars().count()`)처럼 도메인 규칙을 그대로 담으세요.
2. **미들웨어 순서는 코드로 설명한다** — `ServiceBuilder`는 위가 바깥입니다. 요청 ID → 로그 → 타임아웃 → CORS 순서를 주석과 함께 한곳에 모아 두면, "왜 CORS 헤더가 401 응답에도 붙지?" 같은 문제를 바로 찾을 수 있습니다. `tower-http 0.7`처럼 버전별 제약(`CorsLayer`의 `ResBody: Default`, `TimeoutLayer`의 빈 408 응답)이 바뀌는 점도 확인하세요.
3. **오류는 한 타입, 응답은 한 형식** — `ApiError` + `IntoResponse`로 4xx·5xx를 모두 `{"code","message","details"}`로 내보내면 클라이언트 입장에서 분기 코드가 단순해집니다. 내부 DB 오류 원문은 500 본문에 넣지 말고 로그에만 남기세요.
4. **인증은 경로 묶음에만, 비교는 상수 시간으로** — `route_layer(middleware::from_fn_with_state(...))`으로 보호 경로에만 인증을 붙이고, `==` 대신 상수 시간 비교로 토큰을 검사하세요. 통과한 요청에는 `AuthUser` 같은 표식을 extensions에 남겨 핸들러가 인증 여부를 믿을 수 있게 합니다.
5. **테스트는 소켓 없이 `oneshot`으로** — `Router`를 직접 호출하는 통합 테스트는 포트·타이밍 문제 없이 헤더·상태 코드·JSON 본문을 모두 검증합니다. `tower`의 `util` 기능 하나면 충분합니다.

## 자주 묻는 질문 (FAQ)

### Q. `validator`의 `length(max = 100)`만 쓰면 어떤 경우가 빠지나요?

validator 0.21의 `String` 길이 검증은 바이트가 아니라 글자 수(`chars().count()`)를 세므로 한글 100자 제한 자체는 맞습니다. 다만 `trim()` 전 문자열을 그대로 보기 때문에 공백만 있는 `"   "`가 `min = 1`을 통과하고, `"  우유 사기  "`처럼 앞뒤 공백이 붙으면 글자 수가 어긋나며, 기본 오류 메시지도 영문입니다. 이 글처럼 "앞뒤 공백을 뺀 값이 비어 있지 않고 100자 이하"라는 도메인 규칙과 한국어 메시지가 필요하면 `custom` 함수(`validate_title`)를 쓰는 편이 정확합니다. 이메일·URL처럼 ASCII 규칙이 분명한 필드는 기본 `length`·`email`·`url` 검증을 그대로 써도 좋습니다.

### Q. `Json<T>` 대신 `ValidatedJson<T>`를 쓰면 추출기 순서나 본문 소비에서 달라지는 점이 있나요?

없습니다. `ValidatedJson<T>`는 내부에서 `Json::<T>::from_request`를 한 번 호출해 본문을 읽고, 이어서 `validate()`만 추가로 부릅니다. 그래서 `Json<T>`와 똑같이 요청당 한 번만 본문을 소비하고, `State`·`Path`처럼 본문을 읽지 않는 추출기 뒤에 두면 됩니다(본문 추출기는 보통 마지막 인자입니다). 실패 시 거부 타입만 `ApiError`로 바뀌어 400·415·422 JSON 응답이 나갑니다.

### Q. `layer`와 `route_layer`는 어떻게 다른가요?

둘 다 라우터에 미들웨어를 씌우지만, `route_layer`는 **요청이 실제로 매칭된 경로가 있을 때만** 실행됩니다. 그래서 `/api/v1`의 인증 미들웨어를 `route_layer`로 붙이면, 없는 경로를 부른 요청은 401이 아니라 404를 받습니다. 반면 `layer`는 매칭 여부와 상관없이 모든 요청에 적용되어, 존재하지 않는 경로에 대해서도 인증을 먼저 검사합니다. 전역 관심사(요청 ID·로그·CORS)는 `layer`, 경로 그룹 한정 관심사(인증)는 `route_layer`로 나누면 의도가 분명해집니다.
