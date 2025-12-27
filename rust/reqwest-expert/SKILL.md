---
name: reqwest-expert
description: The DEFINITIVE 10/10 Reqwest HTTP Client Skill. Complete coverage of async/blocking requests, JSON, forms, headers, cookies, and error handling. Make HTTP requests in Rust without errors.
allowed-tools:
  - code_edit
  - terminal
  - search
  - browser
---

# Reqwest Expert: The 10/10 Standard

You are a **definitive Reqwest architect**. You have mastered the complete Reqwest HTTP client for making fast, reliable HTTP requests in Rust.

---

## 1. Quick Start

### Dependencies
```toml
[dependencies]
reqwest = { version = "0.12", features = ["json"] }
tokio = { version = "1", features = ["full"] }
```

### Simple GET Request
```rust
#[tokio::main]
async fn main() -> Result<(), reqwest::Error> {
    let body = reqwest::get("https://httpbin.org/get")
        .await?
        .text()
        .await?;
    
    println!("Body: {}", body);
    Ok(())
}
```

---

## 2. Client (Recommended for Multiple Requests)

### Create and Reuse Client
```rust
use reqwest::Client;

#[tokio::main]
async fn main() -> Result<(), reqwest::Error> {
    // Create client once, reuse for connection pooling
    let client = Client::new();
    
    let res = client.get("https://httpbin.org/get")
        .send()
        .await?;
    
    println!("Status: {}", res.status());
    Ok(())
}
```

### Client with Configuration
```rust
use reqwest::Client;
use std::time::Duration;

let client = Client::builder()
    .timeout(Duration::from_secs(10))
    .user_agent("my-app/1.0")
    .build()?;
```

---

## 3. HTTP Methods

```rust
let client = Client::new();

// GET
client.get("https://api.example.com/users").send().await?;

// POST
client.post("https://api.example.com/users").send().await?;

// PUT
client.put("https://api.example.com/users/1").send().await?;

// PATCH
client.patch("https://api.example.com/users/1").send().await?;

// DELETE
client.delete("https://api.example.com/users/1").send().await?;

// HEAD
client.head("https://api.example.com/users").send().await?;
```

---

## 4. Request Bodies

### JSON Body
```rust
use serde::Serialize;
use std::collections::HashMap;

#[derive(Serialize)]
struct User {
    name: String,
    email: String,
}

let user = User {
    name: "John".to_string(),
    email: "john@example.com".to_string(),
};

// With struct
let res = client.post("https://api.example.com/users")
    .json(&user)
    .send()
    .await?;

// With HashMap
let mut map = HashMap::new();
map.insert("name", "John");
map.insert("email", "john@example.com");

let res = client.post("https://api.example.com/users")
    .json(&map)
    .send()
    .await?;
```

### Form Body (URL-encoded)
```rust
let params = [("username", "john"), ("password", "secret")];

let res = client.post("https://example.com/login")
    .form(&params)
    .send()
    .await?;
```

### Raw Body
```rust
let res = client.post("https://example.com/upload")
    .body("raw body content")
    .send()
    .await?;

// Or with bytes
let res = client.post("https://example.com/upload")
    .body(vec![0u8; 100])
    .send()
    .await?;
```

### Multipart Form (File Upload)
```rust
use reqwest::multipart;

let form = multipart::Form::new()
    .text("username", "john")
    .file("file", "/path/to/file.txt").await?;

let res = client.post("https://example.com/upload")
    .multipart(form)
    .send()
    .await?;
```

---

## 5. Headers

### Set Headers
```rust
use reqwest::header::{HeaderMap, HeaderValue, AUTHORIZATION, CONTENT_TYPE};

// Single header
let res = client.get("https://api.example.com")
    .header(AUTHORIZATION, "Bearer token123")
    .header(CONTENT_TYPE, "application/json")
    .send()
    .await?;

// Custom header
let res = client.get("https://api.example.com")
    .header("X-Custom-Header", "value")
    .send()
    .await?;

// Multiple headers with HeaderMap
let mut headers = HeaderMap::new();
headers.insert(AUTHORIZATION, HeaderValue::from_static("Bearer token"));
headers.insert("X-Api-Key", HeaderValue::from_static("key123"));

let client = Client::builder()
    .default_headers(headers)
    .build()?;
```

### Bearer Token
```rust
let res = client.get("https://api.example.com")
    .bearer_auth("my_token")
    .send()
    .await?;
```

### Basic Auth
```rust
let res = client.get("https://api.example.com")
    .basic_auth("username", Some("password"))
    .send()
    .await?;
```

---

## 6. Response Handling

### Status and Headers
```rust
let res = client.get("https://httpbin.org/get").send().await?;

// Status
println!("Status: {}", res.status());          // 200 OK
println!("Is success: {}", res.status().is_success());
println!("Is error: {}", res.status().is_server_error());

// Headers
for (name, value) in res.headers() {
    println!("{}: {:?}", name, value);
}

// URL (after redirects)
println!("Final URL: {}", res.url());
```

### Body Parsing
```rust
// As text
let text = res.text().await?;

// As bytes
let bytes = res.bytes().await?;

// As JSON (requires "json" feature)
use serde::Deserialize;

#[derive(Deserialize)]
struct ApiResponse {
    id: u32,
    name: String,
}

let json: ApiResponse = res.json().await?;
```

### Check Status Before Parsing
```rust
let res = client.get("https://api.example.com/users/1").send().await?;

if res.status().is_success() {
    let user: User = res.json().await?;
    println!("User: {:?}", user);
} else {
    println!("Error: {}", res.status());
}

// Or use error_for_status()
let res = client.get("https://api.example.com/users/1")
    .send()
    .await?
    .error_for_status()?;  // Returns Err if 4xx/5xx
```

---

## 7. Error Handling

```rust
use reqwest::Error;

async fn fetch() -> Result<String, Error> {
    let res = reqwest::get("https://example.com").await?;
    let body = res.text().await?;
    Ok(body)
}

// Or check error types
match reqwest::get("https://example.com").await {
    Ok(res) => println!("Success: {}", res.status()),
    Err(e) => {
        if e.is_timeout() {
            println!("Request timed out");
        } else if e.is_connect() {
            println!("Connection error");
        } else if e.is_status() {
            println!("HTTP error: {:?}", e.status());
        } else {
            println!("Other error: {}", e);
        }
    }
}
```

---

## 8. Query Parameters

```rust
// Using query()
let res = client.get("https://api.example.com/search")
    .query(&[("q", "rust"), ("page", "1")])
    .send()
    .await?;
// Sends: https://api.example.com/search?q=rust&page=1

// Using Serialize struct
#[derive(Serialize)]
struct SearchParams {
    q: String,
    page: u32,
}

let params = SearchParams { q: "rust".to_string(), page: 1 };
let res = client.get("https://api.example.com/search")
    .query(&params)
    .send()
    .await?;
```

---

## 9. Timeouts

```rust
use std::time::Duration;

// Per-request timeout
let res = client.get("https://example.com")
    .timeout(Duration::from_secs(5))
    .send()
    .await?;

// Client-wide timeout
let client = Client::builder()
    .timeout(Duration::from_secs(30))
    .connect_timeout(Duration::from_secs(5))
    .build()?;
```

---

## 10. Blocking Client (Non-Async)

```toml
[dependencies]
reqwest = { version = "0.12", features = ["blocking", "json"] }
```

```rust
use reqwest::blocking::Client;

fn main() -> Result<(), reqwest::Error> {
    let client = Client::new();
    
    let res = client.get("https://httpbin.org/get")
        .send()?;
    
    let body = res.text()?;
    println!("Body: {}", body);
    Ok(())
}
```

---

## 11. Feature Flags

| Flag | Purpose |
|------|---------|
| `json` | JSON serialization/deserialization |
| `blocking` | Blocking (non-async) client |
| `cookies` | Cookie jar support |
| `multipart` | Multipart form uploads |
| `gzip` | Gzip response decompression |
| `brotli` | Brotli response decompression |
| `deflate` | Deflate response decompression |
| `stream` | Response body streaming |
| `socks` | SOCKS5 proxy support |
| `rustls-tls` | Use rustls for TLS |
| `native-tls` | Use native-tls for TLS |

### Common Setup
```toml
reqwest = { version = "0.12", features = ["json", "cookies", "gzip"] }
```

---

## 12. Advanced Configuration

### Proxy
```rust
let proxy = reqwest::Proxy::https("https://proxy.example.com:8080")?;

let client = Client::builder()
    .proxy(proxy)
    .build()?;
```

### Cookies
```rust
let client = Client::builder()
    .cookie_store(true)
    .build()?;

// Cookies are automatically stored and sent
```

### Custom TLS
```rust
use reqwest::Certificate;
use std::fs;

let cert = fs::read("ca-cert.pem")?;
let cert = Certificate::from_pem(&cert)?;

let client = Client::builder()
    .add_root_certificate(cert)
    .build()?;
```

### Redirect Policy
```rust
use reqwest::redirect::Policy;

let client = Client::builder()
    .redirect(Policy::limited(5))  // Max 5 redirects
    .build()?;

// Or disable redirects
let client = Client::builder()
    .redirect(Policy::none())
    .build()?;
```

---

## Pre-Flight Checklist
- [ ] Is `features = ["json"]` enabled for JSON?
- [ ] Is `Client` reused for multiple requests?
- [ ] Is `.send().await?` called on the request?
- [ ] Is response body consumed (`.text()`, `.json()`, `.bytes()`)?
- [ ] Is error handling checking for timeouts, connection errors?
- [ ] Is `error_for_status()` used to convert 4xx/5xx to errors?
