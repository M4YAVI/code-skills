---
name: spider-rust
description: Master-level spider web crawler skill for Rust. Use when building web scrapers, crawlers, or any application that needs to collect links and content from websites at scale. Covers Website, Page, Configuration, feature flags, Chrome headless, and event subscriptions.
---

# Spider Web Crawler Rust Skill (10/10)

`spider` is a high-performance, multi-threaded Rust web crawler that can crawl millions of pages in seconds. It supports headless Chrome, proxies, caching, and real-time event subscriptions.

---

## 1. Installation

```toml
# Cargo.toml
[dependencies]
spider = "2.38"  # Latest version

# With common features
# spider = { version = "2.38", features = ["sync", "serde", "chrome"] }
```

---

## 2. Basic Crawling

### Simple Crawl (Collect Links)
```rust
use spider::tokio;
use spider::website::Website;

#[tokio::main]
async fn main() {
    let mut website = Website::new("https://example.com");
    
    // Crawl the entire website
    website.crawl().await;
    
    // Get all discovered links
    let links = website.get_links();
    for link in links {
        println!("{}", link.as_ref());
    }
    
    println!("Total pages: {}", website.size().await);
}
```

### Scrape (Collect HTML Content)
```rust
use spider::tokio;
use spider::website::Website;

#[tokio::main]
async fn main() {
    let mut website = Website::new("https://example.com");
    
    // Scrape saves HTML content for each page
    website.scrape().await;
    
    // Access scraped pages with their HTML
    let pages = website.get_pages();
    if let Some(pages) = pages {
        for page in pages.iter() {
            println!("URL: {}", page.get_url());
            println!("HTML length: {}", page.get_html().len());
        }
    }
}
```

---

## 3. Event Subscriptions (Real-time Processing)

```rust
use spider::tokio;
use spider::website::Website;
use tokio::io::AsyncWriteExt;

#[tokio::main]
async fn main() {
    let mut website = Website::new("https://example.com");
    
    // Subscribe to crawl events (buffer size: 16)
    let mut rx = website.subscribe(16).unwrap();
    
    // Spawn task to handle pages as they arrive
    tokio::spawn(async move {
        while let Ok(page) = rx.recv().await {
            println!("Crawled: {}", page.get_url());
            println!("Status: {}", page.status_code);
            
            // Access HTML content
            let html = page.get_html();
            println!("HTML size: {} bytes", html.len());
        }
    });
    
    // Start crawling (blocks until complete)
    website.crawl().await;
}
```

---

## 4. Configuration

### Basic Configuration
```rust
use spider::website::Website;
use std::time::Duration;

let mut website = Website::new("https://example.com");

// Access configuration
website.configuration.respect_robots_txt = true;
website.configuration.subdomains = true;  // Crawl subdomains
website.configuration.tld = false;         // Don't crawl other TLDs

// Set delays
website.configuration.delay = 100;  // 100ms between requests (polite crawling)
website.configuration.request_timeout = Some(Duration::from_secs(30));
website.configuration.crawl_timeout = Some(Duration::from_secs(3600));  // 1 hour max

// Set user agent
website.configuration.user_agent = Some(Box::new("MyBot/1.0".into()));
```

### Using Builder Pattern
```rust
use spider::website::Website;
use spider::configuration::Configuration;

let mut config = Configuration::new();
config.respect_robots_txt = true;
config.subdomains = true;
config.delay = 50;

let mut website = Website::new("https://example.com");
website.configuration = Box::new(config);
```

### Blacklist/Whitelist URLs
```rust
use spider::website::Website;

let mut website = Website::new("https://example.com");

// Blacklist: URLs to skip (supports regex with `regex` feature)
website.configuration.blacklist_url = Some(vec![
    "/admin".into(),
    "/login".into(),
    "/api/*".into(),
]);

// Whitelist: Only crawl these patterns
website.configuration.whitelist_url = Some(vec![
    "/blog/*".into(),
    "/products/*".into(),
]);
```

---

## 5. Callbacks (Custom Filtering)

### On Link Found Callback
```rust
use spider::website::Website;
use spider::page::Page;

let mut website = Website::new("https://example.com");

// Filter links as they're discovered
website.on_link_find_callback = Some(|url, html| {
    // Return None to skip, Some(url) to keep
    if url.contains("skip-this") {
        None
    } else {
        Some(url)
    }
});
```

### Should Crawl Callback
```rust
use spider::website::Website;
use spider::page::Page;

let mut website = Website::new("https://example.com");

// Decide whether to follow links from a page
website.on_should_crawl_callback = Some(|page: &Page| {
    // Return false to stop crawling links from this page
    page.status_code.is_success()
});
```

---

## 6. Page Struct (Crawl Results)

```rust
use spider::page::Page;

// Page fields available after crawling:
// page.get_url()          - The page URL
// page.get_html()         - Raw HTML content  
// page.status_code        - HTTP status code
// page.headers            - Optional response headers (with `headers` feature)
// page.cookies            - Optional cookies
// page.error_status       - Error message if request failed
// page.page_links         - Links found on this page
// page.final_redirect_destination - Final URL after redirects
// page.should_retry       - Whether to retry the request
// page.waf_check          - WAF detected on page
```

---

## 7. Feature Flags

Enable features in `Cargo.toml`:

```toml
[dependencies]
spider = { version = "2.38", features = ["chrome", "sync", "serde"] }
```

### Core Features
| Feature | Description |
|---------|-------------|
| `sync` | Subscribe to page events async |
| `serde` | Serialize/deserialize support |
| `fs` | Store resources to disk (default: enabled) |
| `sitemap` | Include sitemap pages in results |
| `time` | Track duration per page |
| `headers` | Extract response headers |
| `cookies` | Store and send cookies |
| `encoding` | Handle different encodings (Shift_JIS, etc.) |

### Chrome/Browser Features
| Feature | Description |
|---------|-------------|
| `chrome` | Chrome headless rendering (set `CHROME_URL` env var) |
| `chrome_headed` | Chrome with visible window |
| `chrome_stealth` | Harder to detect as bot |
| `chrome_screenshot` | Save screenshots (to `./storage/` or `SCREENSHOT_DIRECTORY`) |
| `chrome_intercept` | Intercept network requests |
| `real_browser` | Bypass protected pages |
| `smart` | HTTP first, then JS rendering if needed |

### Performance Features
| Feature | Description |
|---------|-------------|
| `disk` | SQLite hybrid storage (balance memory) |
| `balance` | CPU/memory auto-scaling |
| `cache` | HTTP response caching to disk |
| `cache_mem` | HTTP caching in memory |
| `decentralized` | Distributed crawling with `spider_worker` |

### Other Features
| Feature | Description |
|---------|-------------|
| `ua_generator` | Random real User-Agent generation |
| `regex` | Regex pattern matching for blacklist/whitelist |
| `firewall` | Block known bad websites |
| `glob` | URL glob pattern support |
| `socks` | SOCKS5 proxy support |
| `openai` | AI-generated browser scripts |
| `cron` | Scheduled crawling jobs |
| `spoof` | Spoof HTTP headers |
| `control` | Pause/resume/shutdown crawls |

---

## 8. Chrome Headless Crawling

```toml
# Cargo.toml
spider = { version = "2.38", features = ["chrome"] }
```

```rust
use spider::tokio;
use spider::website::Website;

#[tokio::main]
async fn main() {
    // Set Chrome URL (or it uses local Chrome)
    std::env::set_var("CHROME_URL", "ws://localhost:9222");
    
    let mut website = Website::new("https://spa-app.com");
    
    // Chrome features are automatically used when enabled
    website.crawl().await;
    
    // Pages now contain JavaScript-rendered HTML
    let pages = website.get_pages();
}
```

### Smart Mode (HTTP + Chrome Fallback)
```toml
spider = { version = "2.38", features = ["smart", "chrome"] }
```

```rust
// Smart mode automatically uses HTTP first
// Falls back to Chrome only when JavaScript is needed
// This saves resources by not rendering every page
```

---

## 9. Proxies

```rust
use spider::website::Website;
use spider::Client;

let mut website = Website::new("https://example.com");

// Set proxy in configuration
website.configuration.proxies = Some(vec![
    "http://proxy1.example.com:8080".into(),
    "http://proxy2.example.com:8080".into(),
]);
```

### SOCKS5 Proxy
```toml
spider = { version = "2.38", features = ["socks"] }
```

```rust
website.configuration.proxies = Some(vec![
    "socks5://127.0.0.1:1080".into(),
]);
```

---

## 10. Crawl Control (Pause/Resume/Stop)

```toml
spider = { version = "2.38", features = ["control"] }
```

```rust
use spider::tokio;
use spider::website::Website;

#[tokio::main]
async fn main() {
    let mut website = Website::new("https://example.com");
    let crawl_id = website.crawl_id.clone();
    
    // Spawn crawl in background
    let handle = tokio::spawn(async move {
        website.crawl().await;
    });
    
    // Control from another task
    tokio::time::sleep(Duration::from_secs(5)).await;
    
    // Pause crawl
    Website::pause(&crawl_id);
    
    // Resume crawl
    Website::resume(&crawl_id);
    
    // Stop crawl
    Website::shutdown(&crawl_id);
}
```

---

## 11. Disk Storage (Memory Optimization)

```toml
spider = { version = "2.38", features = ["disk"] }
```

```rust
use spider::website::Website;

let mut website = Website::new("https://example.com");

// Enable SQLite storage to reduce memory usage
website.setup_disk();

// Optionally persist between runs
website.set_disk_persistance(true);

website.crawl().await;
```

---

## 12. HTTP Caching

```toml
spider = { version = "2.38", features = ["cache"] }
```

```rust
// Caching is automatic when the feature is enabled
// Subsequent requests to the same URL use cached responses
```

---

## 13. Complete Example

```rust
use spider::tokio;
use spider::website::Website;
use std::time::Duration;

#[tokio::main]
async fn main() {
    let mut website = Website::new("https://example.com");
    
    // Configure
    website.configuration.respect_robots_txt = true;
    website.configuration.subdomains = true;
    website.configuration.delay = 100;
    website.configuration.request_timeout = Some(Duration::from_secs(30));
    website.configuration.user_agent = Some(Box::new("MyBot/1.0".into()));
    website.configuration.blacklist_url = Some(vec![
        "/admin".into(),
        "/private".into(),
    ]);
    
    // Subscribe to events
    let mut rx = website.subscribe(16).unwrap();
    
    tokio::spawn(async move {
        while let Ok(page) = rx.recv().await {
            if page.status_code.is_success() {
                println!("✓ {}", page.get_url());
            } else {
                println!("✗ {} ({})", page.get_url(), page.status_code);
            }
        }
    });
    
    // Crawl
    website.crawl().await;
    
    // Results
    println!("\nCrawl complete!");
    println!("Total pages: {}", website.size().await);
    
    let links = website.get_links();
    println!("Unique links: {}", links.len());
}
```

---

## 14. Quick Reference

| Task | Code |
|------|------|
| Create crawler | `Website::new("https://example.com")` |
| Crawl (links only) | `website.crawl().await` |
| Scrape (with HTML) | `website.scrape().await` |
| Get links | `website.get_links()` |
| Get pages | `website.get_pages()` |
| Page count | `website.size().await` |
| Subscribe to events | `website.subscribe(16)` |
| Respect robots.txt | `website.configuration.respect_robots_txt = true` |
| Crawl subdomains | `website.configuration.subdomains = true` |
| Set delay | `website.configuration.delay = 100` |
| Set user agent | `website.configuration.user_agent = Some(...)` |
| Blacklist URLs | `website.configuration.blacklist_url = Some(vec![...])` |
| Whitelist URLs | `website.configuration.whitelist_url = Some(vec![...])` |
| Set timeout | `website.configuration.request_timeout = Some(Duration::...)` |
| Enable disk storage | `website.setup_disk()` |

---

## 15. Environment Variables

| Variable | Description |
|----------|-------------|
| `CHROME_URL` | WebSocket URL for remote Chrome |
| `SCREENSHOT_DIRECTORY` | Where to save screenshots (default: `./storage/`) |
| `OPENAI_API_KEY` | For AI-powered scripts (`openai` feature) |

---

## Rules for This Skill

1. **Always use `tokio`** — spider is async-first
2. **Use `subscribe()` for real-time processing** — don't wait for crawl to finish
3. **Configure `delay` for polite crawling** — respect server resources
4. **Enable `respect_robots_txt`** — follow web standards
5. **Use `blacklist_url`/`whitelist_url`** — scope your crawl
6. **Choose features wisely** — only enable what you need
7. **Use `disk` feature for large crawls** — prevents memory exhaustion
8. **Use `smart` + `chrome`** — efficient JS-heavy site crawling
9. **Handle `page.status_code`** — not all pages succeed
10. **Set reasonable timeouts** — prevent hanging on slow servers
