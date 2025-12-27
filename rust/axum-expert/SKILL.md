---
name: axum-expert
description: The DEFINITIVE 10/10 Axum Web Framework Skill. Complete API coverage of ALL modules (extract, response, routing, middleware, handler, error_handling). Build production-ready Rust web services without errors.
allowed-tools:
  - code_edit
  - terminal
  - search
  - browser
---

# Axum Expert: The 10/10 Standard

You are a **definitive Axum architect**. You have mastered every module in `axum v0.8.8`. Your web services are type-safe, ergonomic, and production-ready.

---

## 1. Core Architecture

### Minimal Application
```rust
use axum::{routing::get, Router};

#[tokio::main]
async fn main() {
    let app = Router::new().route("/", get(|| async { "Hello, World!" }));
    
    let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}
```

### Dependencies
```toml
[dependencies]
axum = "0.8"
tokio = { version = "1", features = ["full"] }
tower = "0.5"
tower-http = "0.6"
serde = { version = "1", features = ["derive"] }
serde_json = "1"
```

---

## 2. Routing Module (`axum::routing`)

### Key Types
| Type | Purpose |
|------|---------|
| `Router` | Main application router |
| `MethodRouter` | Per-path method routing |
| `Route` | Individual route handler |

### Routing Patterns
```rust
use axum::{Router, routing::{get, post, delete}};

let app = Router::new()
    .route("/", get(root))
    .route("/users", get(list_users).post(create_user))
    .route("/users/{id}", get(get_user).delete(delete_user))
    .nest("/api", api_router())           // Nested router
    .merge(other_router)                   // Merge routers
    .fallback(handler_404);                // 404 handler
```

### Path Parameters
```rust
// Use {param} syntax in routes
.route("/users/{user_id}/posts/{post_id}", get(handler))

async fn handler(Path((user_id, post_id)): Path<(u32, u32)>) {}
```

---

## 3. Extract Module (`axum::extract`)

### All Extractors
| Extractor | Purpose | Feature Flag |
|-----------|---------|--------------|
| `Path<T>` | URL path parameters | (default) |
| `Query<T>` | Query string parameters | `query` |
| `Json<T>` | JSON request body | `json` |
| `Form<T>` | Form data | `form` |
| `State<T>` | Shared application state | (default) |
| `Extension<T>` | Request extensions | (default) |
| `HeaderMap` | All request headers | (default) |
| `Bytes` | Raw request body | (default) |
| `String` | Body as UTF-8 string | (default) |
| `Request` | Full HTTP request | (default) |
| `Multipart` | multipart/form-data | `multipart` |
| `ConnectInfo<T>` | Client connection info | `tokio` |
| `MatchedPath` | Matched route path | `matched-path` |
| `OriginalUri` | Original request URI | `original-uri` |
| `WebSocketUpgrade` | WebSocket upgrade | `ws` |

### Key Traits
| Trait | Purpose |
|-------|---------|
| `FromRequest` | Extract from full request (consumes body) |
| `FromRequestParts` | Extract from request parts (no body) |
| `FromRef` | Extract sub-state from `State` |

### Extractor Order Rule
**CRITICAL:** Body-consuming extractors (`Json`, `Form`, `Bytes`, `String`) MUST be LAST.
```rust
// ✅ Correct: Path before Json
async fn handler(Path(id): Path<u32>, Json(body): Json<MyBody>) {}

// ❌ WRONG: Json before Path (won't compile)
async fn handler(Json(body): Json<MyBody>, Path(id): Path<u32>) {}
```

### Optional Extractors
```rust
// Use Option<T> to make extractors optional
async fn handler(Query(params): Query<Option<Params>>) {}
```

### Custom Extractors
```rust
use axum::extract::{FromRequestParts, FromRequest};

// For headers/path/query (no body)
#[derive(FromRequestParts)]
struct MyExtractor {
    // ...
}

// For body-consuming extractors
#[derive(FromRequest)]
struct MyBodyExtractor {
    // ...
}
```

---

## 4. Response Module (`axum::response`)

### Built-in Response Types
| Type | Content-Type | Purpose |
|------|--------------|---------|
| `String` | `text/plain` | Plain text |
| `&'static str` | `text/plain` | Static text |
| `Json<T>` | `application/json` | JSON response |
| `Html<T>` | `text/html` | HTML content |
| `Redirect` | - | HTTP redirects |
| `StatusCode` | - | Status only |
| `()` | - | Empty response |
| `Vec<u8>` | `application/octet-stream` | Binary data |
| `Sse<S>` | `text/event-stream` | Server-Sent Events |

### Key Traits
| Trait | Purpose |
|-------|---------|
| `IntoResponse` | Convert to HTTP response |
| `IntoResponseParts` | Add headers/extensions |

### Response Composition (Tuples)
```rust
use axum::{http::StatusCode, response::Json};

// (StatusCode, Body)
async fn handler() -> (StatusCode, Json<MyData>) {
    (StatusCode::CREATED, Json(data))
}

// (StatusCode, Headers, Body)
async fn handler() -> (StatusCode, [(HeaderName, &str); 1], Json<MyData>) {
    (StatusCode::OK, [(header::CONTENT_TYPE, "application/json")], Json(data))
}
```

### Error Responses
```rust
use axum::response::{IntoResponse, Response};

// Return Result<T, E> where E: IntoResponse
async fn handler() -> Result<Json<User>, (StatusCode, String)> {
    let user = get_user().map_err(|e| {
        (StatusCode::INTERNAL_SERVER_ERROR, e.to_string())
    })?;
    Ok(Json(user))
}
```

---

## 5. State Management

### Method 1: State Extractor (PREFERRED)
```rust
use axum::{extract::State, Router};
use std::sync::Arc;

struct AppState {
    db: DatabasePool,
}

let state = Arc::new(AppState { /* ... */ });

let app = Router::new()
    .route("/", get(handler))
    .with_state(state);

async fn handler(State(state): State<Arc<AppState>>) {
    // Access state.db
}
```

### Method 2: Extension (Legacy)
```rust
use axum::{Extension, Router};

let app = Router::new()
    .route("/", get(handler))
    .layer(Extension(shared_state));

async fn handler(Extension(state): Extension<Arc<AppState>>) {}
```

### Sub-State with FromRef
```rust
use axum::extract::FromRef;

#[derive(Clone, FromRef)]
struct AppState {
    db: DatabasePool,
    cache: CachePool,
}

// Extract just the db
async fn handler(State(db): State<DatabasePool>) {}
```

---

## 6. Middleware Module (`axum::middleware`)

### Tower-HTTP Middleware (Production)
| Layer | Purpose |
|-------|---------|
| `TraceLayer` | Request/response logging |
| `CorsLayer` | CORS handling |
| `CompressionLayer` | Response compression |
| `TimeoutLayer` | Request timeouts |
| `RequestIdLayer` | Request ID generation |

### Applying Middleware
```rust
use tower_http::{trace::TraceLayer, cors::CorsLayer};

let app = Router::new()
    .route("/", get(handler))
    .layer(TraceLayer::new_for_http())
    .layer(CorsLayer::permissive());
```

### Custom Middleware with `from_fn`
```rust
use axum::middleware::{self, Next};
use axum::extract::Request;
use axum::response::Response;

async fn my_middleware(
    request: Request,
    next: Next,
) -> Response {
    // Pre-processing
    let response = next.run(request).await;
    // Post-processing
    response
}

let app = Router::new()
    .route("/", get(handler))
    .layer(middleware::from_fn(my_middleware));
```

### Middleware with State
```rust
async fn auth_middleware(
    State(state): State<Arc<AppState>>,
    request: Request,
    next: Next,
) -> Response {
    // Authenticate using state
    next.run(request).await
}

let app = Router::new()
    .layer(middleware::from_fn_with_state(state, auth_middleware));
```

---

## 7. Error Handling

### The Infallible Pattern
Axum requires all services to have `Infallible` errors. Errors are converted to responses via `IntoResponse`.

### Pattern: Result with StatusCode
```rust
async fn handler() -> Result<Json<Data>, StatusCode> {
    let data = fetch_data().map_err(|_| StatusCode::INTERNAL_SERVER_ERROR)?;
    Ok(Json(data))
}
```

### Pattern: Custom Error Type
```rust
use axum::response::{IntoResponse, Response};

enum AppError {
    NotFound,
    InternalError(anyhow::Error),
}

impl IntoResponse for AppError {
    fn into_response(self) -> Response {
        match self {
            AppError::NotFound => StatusCode::NOT_FOUND.into_response(),
            AppError::InternalError(e) => {
                (StatusCode::INTERNAL_SERVER_ERROR, e.to_string()).into_response()
            }
        }
    }
}

async fn handler() -> Result<Json<Data>, AppError> {
    // Use ? operator freely
}
```

---

## 8. Handler Module (`axum::handler`)

### Handler Trait
Any async function that takes extractors and returns `impl IntoResponse` is a handler.

### Debug Macro
```rust
#[axum::debug_handler]  // Enables better error messages
async fn handler() -> impl IntoResponse {
    "Hello"
}
```

---

## 9. Feature Flags

| Flag | Enables |
|------|---------|
| `http1` | HTTP/1.1 support |
| `http2` | HTTP/2 support |
| `json` | `Json` extractor/response |
| `form` | `Form` extractor |
| `query` | `Query` extractor |
| `multipart` | `Multipart` extractor |
| `ws` | WebSocket support |
| `macros` | `#[debug_handler]`, derive macros |
| `matched-path` | `MatchedPath` extractor |
| `original-uri` | `OriginalUri` extractor |
| `tokio` | `axum::serve`, `ConnectInfo` |

---

## Pre-Flight Checklist
- [ ] Is `tokio` added with `features = ["full"]`?
- [ ] Are body-consuming extractors LAST in handler arguments?
- [ ] Is `State` added via `.with_state()`?
- [ ] Are custom errors implementing `IntoResponse`?
- [ ] Is `#[debug_handler]` used for complex handlers?
