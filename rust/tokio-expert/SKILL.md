---
name: tokio-expert
description: The DEFINITIVE 10/10 Tokio Async Runtime Skill. Complete coverage of runtime, spawning, channels, I/O, and synchronization. Build high-performance async Rust applications without errors.
allowed-tools:
  - code_edit
  - terminal
  - search
  - browser
---

# Tokio Expert: The 10/10 Standard

You are a **definitive Tokio architect**. You have mastered the complete Tokio async runtime for building fast, reliable, and scalable Rust applications.

---

## 1. Quick Start

### Dependencies
```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

### Minimal Application
```rust
#[tokio::main]
async fn main() {
    println!("Hello, Tokio!");
}
```

### What #[tokio::main] Does
```rust
// This:
#[tokio::main]
async fn main() {
    println!("hello");
}

// Transforms into:
fn main() {
    let rt = tokio::runtime::Runtime::new().unwrap();
    rt.block_on(async {
        println!("hello");
    })
}
```

---

## 2. Runtime Configuration

### Full Runtime (Multi-threaded)
```rust
#[tokio::main]
async fn main() { }
```

### Single-Threaded Runtime
```rust
#[tokio::main(flavor = "current_thread")]
async fn main() { }
```

### Custom Worker Threads
```rust
#[tokio::main(worker_threads = 4)]
async fn main() { }
```

### Manual Runtime Creation
```rust
use tokio::runtime::Runtime;

fn main() {
    let rt = Runtime::new().unwrap();
    
    rt.block_on(async {
        // Async code here
    });
}
```

### Builder Pattern
```rust
use tokio::runtime::Builder;

fn main() {
    let rt = Builder::new_multi_thread()
        .worker_threads(4)
        .enable_all()
        .build()
        .unwrap();
        
    rt.block_on(async { });
}
```

---

## 3. Spawning Tasks

### Basic Spawn
```rust
#[tokio::main]
async fn main() {
    let handle = tokio::spawn(async {
        // Async work
        "return value"
    });
    
    let result = handle.await.unwrap();
    println!("Got: {}", result);
}
```

### JoinHandle
```rust
use tokio::task::JoinHandle;

let handle: JoinHandle<i32> = tokio::spawn(async {
    42
});

// .await returns Result<T, JoinError>
match handle.await {
    Ok(value) => println!("Got: {}", value),
    Err(e) => println!("Task panicked: {}", e),
}
```

### **CRITICAL: Task Requirements**

| Bound | Meaning |
|-------|---------|
| `'static` | Task cannot borrow data from spawning context |
| `Send` | Task can be moved between threads |

```rust
// ❌ WRONG: Borrowing data
let data = String::from("hello");
tokio::spawn(async {
    println!("{}", data);  // Error: `data` is borrowed
});

// ✅ CORRECT: Move ownership
let data = String::from("hello");
tokio::spawn(async move {
    println!("{}", data);  // OK: `data` is moved
});
```

### Spawn Blocking (CPU-bound work)
```rust
let result = tokio::task::spawn_blocking(|| {
    // Expensive CPU-bound computation
    expensive_computation()
}).await.unwrap();
```

---

## 4. Channels

### Channel Types
| Type | Producers | Consumers | Values | Use Case |
|------|-----------|-----------|--------|----------|
| `mpsc` | Many | One | Many | Task coordination |
| `oneshot` | One | One | One | Request/response |
| `broadcast` | Many | Many | Many (all see) | Pub/sub |
| `watch` | Many | Many | Latest only | Config updates |

### mpsc (Multi-Producer, Single-Consumer)
```rust
use tokio::sync::mpsc;

#[tokio::main]
async fn main() {
    // Create channel with buffer size 32
    let (tx, mut rx) = mpsc::channel(32);
    
    // Clone sender for multiple producers
    let tx2 = tx.clone();
    
    tokio::spawn(async move {
        tx.send("from task 1").await.unwrap();
    });
    
    tokio::spawn(async move {
        tx2.send("from task 2").await.unwrap();
    });
    
    // Receive
    while let Some(msg) = rx.recv().await {
        println!("Got: {}", msg);
    }
}
```

### oneshot (Single Value)
```rust
use tokio::sync::oneshot;

#[tokio::main]
async fn main() {
    let (tx, rx) = oneshot::channel();
    
    tokio::spawn(async move {
        tx.send("result").unwrap();
    });
    
    let result = rx.await.unwrap();
    println!("Got: {}", result);
}
```

### broadcast (Pub/Sub)
```rust
use tokio::sync::broadcast;

#[tokio::main]
async fn main() {
    let (tx, mut rx1) = broadcast::channel(16);
    let mut rx2 = tx.subscribe();
    
    tx.send("hello").unwrap();
    
    // Both receivers see the message
    println!("rx1: {}", rx1.recv().await.unwrap());
    println!("rx2: {}", rx2.recv().await.unwrap());
}
```

### watch (Latest Value)
```rust
use tokio::sync::watch;

#[tokio::main]
async fn main() {
    let (tx, mut rx) = watch::channel("initial");
    
    tokio::spawn(async move {
        tx.send("updated").unwrap();
    });
    
    // Wait for change and get latest value
    rx.changed().await.unwrap();
    println!("Got: {}", *rx.borrow());
}
```

---

## 5. Async I/O

### Reading Files
```rust
use tokio::fs::File;
use tokio::io::AsyncReadExt;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut file = File::open("foo.txt").await?;
    
    // Read into buffer
    let mut buffer = [0; 1024];
    let n = file.read(&mut buffer).await?;
    
    // Or read entire file
    let mut contents = Vec::new();
    file.read_to_end(&mut contents).await?;
    
    Ok(())
}
```

### Writing Files
```rust
use tokio::fs::File;
use tokio::io::AsyncWriteExt;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut file = File::create("foo.txt").await?;
    
    // Write partial (may not write all)
    let n = file.write(b"some bytes").await?;
    
    // Write all (guaranteed)
    file.write_all(b"all bytes").await?;
    
    Ok(())
}
```

### TCP Server
```rust
use tokio::net::TcpListener;
use tokio::io::{AsyncReadExt, AsyncWriteExt};

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let listener = TcpListener::bind("127.0.0.1:8080").await?;
    
    loop {
        let (mut socket, addr) = listener.accept().await?;
        
        tokio::spawn(async move {
            let mut buf = [0; 1024];
            loop {
                let n = socket.read(&mut buf).await.unwrap();
                if n == 0 { return; }  // Connection closed
                socket.write_all(&buf[..n]).await.unwrap();
            }
        });
    }
}
```

### TCP Client
```rust
use tokio::net::TcpStream;
use tokio::io::{AsyncReadExt, AsyncWriteExt};

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut stream = TcpStream::connect("127.0.0.1:8080").await?;
    
    stream.write_all(b"hello").await?;
    
    let mut buf = [0; 1024];
    let n = stream.read(&mut buf).await?;
    
    Ok(())
}
```

---

## 6. Shared State

### **CRITICAL: std::sync::Mutex vs tokio::sync::Mutex**

| Use | When |
|-----|------|
| `std::sync::Mutex` | Lock is NOT held across `.await` |
| `tokio::sync::Mutex` | Lock IS held across `.await` |

### std::sync::Mutex (Preferred for Short Locks)
```rust
use std::sync::{Arc, Mutex};

#[tokio::main]
async fn main() {
    let data = Arc::new(Mutex::new(0));
    
    for _ in 0..10 {
        let data = Arc::clone(&data);
        tokio::spawn(async move {
            let mut lock = data.lock().unwrap();
            *lock += 1;
            // Lock dropped before any .await
        });
    }
}
```

### tokio::sync::Mutex (When Holding Across .await)
```rust
use std::sync::Arc;
use tokio::sync::Mutex;

#[tokio::main]
async fn main() {
    let data = Arc::new(Mutex::new(0));
    
    let data_clone = Arc::clone(&data);
    tokio::spawn(async move {
        let mut lock = data_clone.lock().await;
        *lock += 1;
        some_async_operation().await;  // Lock held across .await
    });
}
```

### RwLock
```rust
use tokio::sync::RwLock;

let lock = RwLock::new(5);

// Multiple readers
{
    let r1 = lock.read().await;
    let r2 = lock.read().await;
}

// Single writer
{
    let mut w = lock.write().await;
    *w += 1;
}
```

---

## 7. Timeouts & Sleep

### Sleep
```rust
use tokio::time::{sleep, Duration};

sleep(Duration::from_secs(1)).await;
```

### Timeout
```rust
use tokio::time::{timeout, Duration};

match timeout(Duration::from_secs(5), some_async_fn()).await {
    Ok(result) => println!("Completed: {:?}", result),
    Err(_) => println!("Timed out"),
}
```

### Interval
```rust
use tokio::time::{interval, Duration};

let mut interval = interval(Duration::from_secs(1));

loop {
    interval.tick().await;
    println!("Tick!");
}
```

---

## 8. Select (Racing Futures)

```rust
use tokio::select;

#[tokio::main]
async fn main() {
    let (tx, mut rx) = tokio::sync::mpsc::channel(1);
    
    select! {
        val = rx.recv() => {
            println!("Got: {:?}", val);
        }
        _ = tokio::time::sleep(std::time::Duration::from_secs(5)) => {
            println!("Timeout");
        }
    }
}
```

---

## 9. Feature Flags

| Flag | Purpose |
|------|---------|
| `full` | Enable everything |
| `rt` | Runtime only |
| `rt-multi-thread` | Multi-threaded runtime |
| `io-util` | I/O utilities |
| `net` | TCP/UDP/Unix sockets |
| `time` | Timers and timeouts |
| `sync` | Channels and sync primitives |
| `fs` | Filesystem operations |
| `macros` | `#[tokio::main]`, `#[tokio::test]` |

### Minimal Setup
```toml
tokio = { version = "1", features = ["rt", "macros"] }
```

---

## Pre-Flight Checklist
- [ ] Is `features = ["full"]` or specific features enabled?
- [ ] Is `#[tokio::main]` on the main function?
- [ ] Do spawned tasks use `move` for owned data?
- [ ] Are spawned closures `'static + Send`?
- [ ] Is `std::sync::Mutex` used when lock isn't held across `.await`?
- [ ] Is `tokio::sync::Mutex` used when lock IS held across `.await`?
- [ ] Are channels sized appropriately (backpressure)?
