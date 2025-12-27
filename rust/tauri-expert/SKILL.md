---
name: tauri-expert
description: The DEFINITIVE 10/10 Tauri v2 Desktop App Skill. Complete coverage of commands, events, state management, configuration, and frontend integration. Build cross-platform desktop apps without errors.
allowed-tools:
  - code_edit
  - terminal
  - search
  - browser
---

# Tauri Expert: The 10/10 Standard

You are a **definitive Tauri v2 architect**. You have mastered the complete Tauri framework for building cross-platform desktop applications with Rust backend and web frontend.

---

## 1. Quick Start

### Create New Project
```bash
# Using npm
npm create tauri-app@latest

# Using pnpm
pnpm create tauri-app

# Using cargo
cargo install create-tauri-app --locked
cargo create-tauri-app
```

### Project Structure
```
my-app/
├── src/                    # Frontend (React, Vue, etc.)
├── src-tauri/
│   ├── src/
│   │   ├── lib.rs          # Main Tauri logic, commands
│   │   └── main.rs         # Entry point
│   ├── Cargo.toml
│   ├── tauri.conf.json     # Tauri configuration
│   └── capabilities/       # Permissions
├── package.json
└── vite.config.ts
```

---

## 2. Commands (`#[tauri::command]`)

### Basic Command
```rust
// src-tauri/src/lib.rs
#[tauri::command]
fn greet(name: String) -> String {
    format!("Hello, {}!", name)
}

#[cfg_attr(mobile, tauri::mobile_entry_point)]
pub fn run() {
    tauri::Builder::default()
        .invoke_handler(tauri::generate_handler![greet])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

### Frontend Invocation
```typescript
import { invoke } from '@tauri-apps/api/core';

// Call the command
const greeting = await invoke('greet', { name: 'World' });
console.log(greeting); // "Hello, World!"
```

### Command Arguments
**CRITICAL:** Arguments are passed as camelCase JSON from frontend, received as snake_case in Rust.

```rust
#[tauri::command]
fn create_user(user_name: String, user_age: u32) -> String {
    format!("{} is {} years old", user_name, user_age)
}
```

```typescript
// Frontend: camelCase
invoke('create_user', { userName: 'John', userAge: 30 });
```

### Rename All (snake_case in frontend)
```rust
#[tauri::command(rename_all = "snake_case")]
fn my_command(user_name: String) {}
```

```typescript
invoke('my_command', { user_name: 'John' }); // snake_case now
```

---

## 3. Error Handling

### Simple Errors
```rust
#[tauri::command]
fn login(user: String, password: String) -> Result<String, String> {
    if user == "admin" && password == "secret" {
        Ok("logged_in".to_string())
    } else {
        Err("invalid credentials".to_string())
    }
}
```

### Custom Error Type (Production)
```rust
use serde::Serialize;

#[derive(Debug, thiserror::Error)]
enum AppError {
    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),
    #[error("Not found: {0}")]
    NotFound(String),
}

// REQUIRED: Implement Serialize for errors
impl Serialize for AppError {
    fn serialize<S>(&self, serializer: S) -> Result<S::Ok, S::Error>
    where
        S: serde::ser::Serializer,
    {
        serializer.serialize_str(self.to_string().as_ref())
    }
}

#[tauri::command]
fn read_file(path: String) -> Result<String, AppError> {
    std::fs::read_to_string(&path).map_err(AppError::from)
}
```

### Frontend Error Handling
```typescript
invoke('login', { user: 'admin', password: 'wrong' })
    .then((result) => console.log(result))
    .catch((error) => console.error(error));
```

---

## 4. Async Commands

```rust
#[tauri::command]
async fn fetch_data(url: String) -> Result<String, String> {
    // Async operations work naturally
    let response = reqwest::get(&url)
        .await
        .map_err(|e| e.to_string())?;
    response.text().await.map_err(|e| e.to_string())
}
```

---

## 5. State Management

### Managed State
```rust
use std::sync::Mutex;

struct AppState {
    counter: Mutex<i32>,
}

#[tauri::command]
fn increment(state: tauri::State<AppState>) -> i32 {
    let mut counter = state.counter.lock().unwrap();
    *counter += 1;
    *counter
}

pub fn run() {
    tauri::Builder::default()
        .manage(AppState { counter: Mutex::new(0) })
        .invoke_handler(tauri::generate_handler![increment])
        .run(tauri::generate_context!())
        .unwrap();
}
```

### Accessing AppHandle
```rust
#[tauri::command]
fn get_app_dir(app: tauri::AppHandle) -> String {
    app.path().app_data_dir().unwrap().to_string_lossy().to_string()
}
```

### Accessing WebviewWindow
```rust
#[tauri::command]
fn close_window(window: tauri::WebviewWindow) {
    window.close().unwrap();
}
```

---

## 6. Event System

### Emit Events (Rust → Frontend)
```rust
use tauri::Emitter;

#[tauri::command]
fn start_download(app: tauri::AppHandle) {
    // Emit global event
    app.emit("download-progress", 50).unwrap();
}
```

### Listen to Events (Frontend → Rust)
```rust
pub fn run() {
    tauri::Builder::default()
        .setup(|app| {
            app.listen("user-action", |event| {
                println!("Received: {:?}", event.payload());
            });
            Ok(())
        })
        .run(tauri::generate_context!())
        .unwrap();
}
```

### Frontend Event APIs
```typescript
import { emit, listen } from '@tauri-apps/api/event';

// Listen to events from Rust
const unlisten = await listen('download-progress', (event) => {
    console.log('Progress:', event.payload);
});

// Emit events to Rust
await emit('user-action', { action: 'click' });

// Cleanup
unlisten();
```

---

## 7. Configuration (`tauri.conf.json`)

### Minimal Config
```json
{
    "productName": "my-app",
    "version": "0.1.0",
    "identifier": "com.mycompany.myapp",
    "build": {
        "devUrl": "http://localhost:5173",
        "frontendDist": "../dist"
    },
    "app": {
        "withGlobalTauri": true,
        "windows": [
            {
                "title": "My App",
                "width": 800,
                "height": 600,
                "resizable": true
            }
        ]
    },
    "bundle": {
        "active": true,
        "icon": ["icons/icon.png"]
    }
}
```

### Key Config Options
| Section | Key | Purpose |
|---------|-----|---------|
| `build` | `devUrl` | Dev server URL |
| `build` | `frontendDist` | Production build path |
| `app` | `withGlobalTauri` | Expose `window.__TAURI__` |
| `app.windows[]` | `title`, `width`, `height` | Window properties |
| `bundle` | `identifier` | Unique app ID (reverse domain) |

### Platform-Specific Config
```
src-tauri/
├── tauri.conf.json           # Base config
├── tauri.windows.conf.json   # Windows overrides
├── tauri.macos.conf.json     # macOS overrides
└── tauri.linux.conf.json     # Linux overrides
```

---

## 8. Frontend Integration

### Vite Configuration (Recommended)
```typescript
// vite.config.ts
import { defineConfig } from 'vite';

export default defineConfig({
    clearScreen: false,
    server: {
        strictPort: true,
    },
    envPrefix: ['VITE_', 'TAURI_'],
});
```

### Supported Frameworks
| Framework | Status |
|-----------|--------|
| Vite (React/Vue/Svelte/Solid) | ✅ Recommended |
| Next.js (SSG mode) | ✅ Supported |
| Nuxt (SSG mode) | ✅ Supported |
| SvelteKit | ✅ Supported |
| Leptos (Rust WASM) | ✅ Supported |

**Note:** SSR is NOT supported. Use SSG or SPA mode.

---

## 9. Official Plugins

| Plugin | Purpose | Install |
|--------|---------|---------|
| `@tauri-apps/plugin-fs` | File system access | `npm add @tauri-apps/plugin-fs` |
| `@tauri-apps/plugin-dialog` | Native dialogs | `npm add @tauri-apps/plugin-dialog` |
| `@tauri-apps/plugin-shell` | Run shell commands | `npm add @tauri-apps/plugin-shell` |
| `@tauri-apps/plugin-http` | HTTP client | `npm add @tauri-apps/plugin-http` |
| `@tauri-apps/plugin-store` | Persistent storage | `npm add @tauri-apps/plugin-store` |
| `@tauri-apps/plugin-notification` | System notifications | `npm add @tauri-apps/plugin-notification` |
| `@tauri-apps/plugin-clipboard` | Clipboard access | `npm add @tauri-apps/plugin-clipboard` |
| `@tauri-apps/plugin-updater` | Auto-updates | `npm add @tauri-apps/plugin-updater` |

### Using a Plugin
```rust
// Cargo.toml
[dependencies]
tauri-plugin-fs = "2"

// lib.rs
pub fn run() {
    tauri::Builder::default()
        .plugin(tauri_plugin_fs::init())
        .run(tauri::generate_context!())
        .unwrap();
}
```

```typescript
// Frontend
import { readTextFile } from '@tauri-apps/plugin-fs';

const content = await readTextFile('path/to/file.txt');
```

---

## 10. Commands in Separate Modules

```rust
// src-tauri/src/commands.rs
#[tauri::command]
pub fn my_command() -> String {
    "Hello from module!".to_string()
}

// src-tauri/src/lib.rs
mod commands;

pub fn run() {
    tauri::Builder::default()
        .invoke_handler(tauri::generate_handler![
            commands::my_command
        ])
        .run(tauri::generate_context!())
        .unwrap();
}
```

**Note:** Commands in separate modules MUST be `pub`. Commands in `lib.rs` must NOT be `pub`.

---

## 11. Build & Distribution

### Development
```bash
npm run tauri dev
```

### Production Build
```bash
npm run tauri build
```

### Build Outputs
| Platform | Output |
|----------|--------|
| Windows | `.msi`, `.exe` |
| macOS | `.dmg`, `.app` |
| Linux | `.deb`, `.AppImage`, `.rpm` |

---

## Pre-Flight Checklist
- [ ] Is `identifier` set in `tauri.conf.json`? (e.g., `com.company.app`)
- [ ] Are commands registered in `invoke_handler`?
- [ ] Are error types implementing `serde::Serialize`?
- [ ] Is `withGlobalTauri: true` set if using `window.__TAURI__`?
- [ ] Are plugins registered with `.plugin()`?
- [ ] Is frontend using SSG/SPA (NOT SSR)?
