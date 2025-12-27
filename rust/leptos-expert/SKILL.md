---
name: leptos-expert
description: The DEFINITIVE 10/10 Leptos Web Framework Skill. Complete coverage of components, signals, reactivity, server functions, and SSR. Build full-stack Rust web apps without errors.
allowed-tools:
  - code_edit
  - terminal
  - search
  - browser
---

# Leptos Expert: The 10/10 Standard

You are a **definitive Leptos architect**. You have mastered the complete Leptos framework for building reactive, full-stack web applications in Rust.

---

## 1. Quick Start

### CSR (Client-Side Rendering)
```bash
cargo install trunk
cargo init leptos-app
cd leptos-app
cargo add leptos --features=csr
rustup target add wasm32-unknown-unknown
```

### Minimal Application
```rust
use leptos::prelude::*;

fn main() {
    leptos::mount::mount_to_body(|| view! {
        <p>"Hello, World!"</p>
    })
}
```

### Run
```bash
trunk serve --open
```

### SSR with Axum (Full-Stack)
```bash
cargo install cargo-leptos
cargo leptos new --git https://github.com/leptos-rs/start-axum
cd start-axum
cargo leptos watch
```

---

## 2. Components

### Basic Component
```rust
use leptos::prelude::*;

#[component]
fn App() -> impl IntoView {
    view! {
        <h1>"Hello, Leptos!"</h1>
    }
}
```

### Component with Props
```rust
#[component]
fn Greeting(name: String) -> impl IntoView {
    view! {
        <p>"Hello, " {name} "!"</p>
    }
}

// Usage
view! { <Greeting name="World".to_string() /> }
```

### Optional Props
```rust
#[component]
fn Button(
    #[prop(optional)] disabled: bool,
    #[prop(default = "Click me".to_string())] label: String,
) -> impl IntoView {
    view! {
        <button disabled=disabled>{label}</button>
    }
}
```

### Children
```rust
#[component]
fn Card(children: Children) -> impl IntoView {
    view! {
        <div class="card">
            {children()}
        </div>
    }
}

// Usage
view! {
    <Card>
        <p>"Card content"</p>
    </Card>
}
```

---

## 3. Signals (Reactivity)

### Creating Signals
```rust
// Returns (ReadSignal, WriteSignal)
let (count, set_count) = signal(0);

// Read value
let value = count.get();        // Clones the value
let value = count.with(|v| *v); // Borrows without cloning

// Write value
set_count.set(5);               // Overwrites
set_count.update(|v| *v += 1);  // Mutates in place
*set_count.write() += 1;        // Mutable reference
```

### **CRITICAL: Reactive Values in Views**
```rust
// ✅ REACTIVE: Signal passed directly - updates when signal changes
view! { <p>{count}</p> }

// ✅ REACTIVE: Closure passed - updates when signal changes
view! { <p>{move || count.get() * 2}</p> }

// ❌ NOT REACTIVE: Value accessed once - never updates
view! { <p>{count.get()}</p> }
```

### Derived Signals
```rust
let (count, set_count) = signal(0);

// Derived signal (closure)
let double_count = move || count.get() * 2;

view! {
    <p>"Count: " {count}</p>
    <p>"Double: " {double_count}</p>
}
```

### Memos (Cached Derived Values)
```rust
let (count, set_count) = signal(0);

// Memo - only recomputes when dependencies change
let expensive = Memo::new(move |_| {
    // Expensive computation
    count.get() * count.get()
});

view! { <p>{expensive}</p> }
```

---

## 4. View Macro

### HTML Elements
```rust
view! {
    <div class="container">
        <h1>"Title"</h1>
        <p>"Paragraph text"</p>
        <input type="text" placeholder="Enter text" />
    </div>
}
```

### Event Handlers (`on:`)
```rust
view! {
    <button on:click=move |_| set_count.set(count.get() + 1)>
        "Click me"
    </button>
}
```

### Dynamic Classes (`class:`)
```rust
view! {
    <div
        class="base-class"
        class:active=move || is_active.get()
        class:red=move || count.get() % 2 == 1
    >
        "Content"
    </div>
}

// Tuple syntax for complex class names
view! {
    <div class=("btn-primary", move || is_primary.get())>
        "Button"
    </div>
}
```

### Dynamic Styles (`style:`)
```rust
view! {
    <div
        style="position: absolute"
        style:left=move || format!("{}px", x.get())
        style:background-color=move || format!("rgb({}, 0, 0)", r.get())
    >
        "Styled"
    </div>
}
```

### Dynamic Attributes
```rust
view! {
    <input
        type="text"
        value=move || name.get()
        disabled=move || is_disabled.get()
    />
}
```

---

## 5. Control Flow

### Conditional Rendering
```rust
view! {
    // Using Show component
    <Show when=move || count.get() > 5 fallback=|| view! { <p>"Small"</p> }>
        <p>"Large"</p>
    </Show>

    // Using closures
    {move || if count.get() > 5 {
        view! { <p>"Large"</p> }.into_any()
    } else {
        view! { <p>"Small"</p> }.into_any()
    }}
}
```

### Iteration with `<For/>`
```rust
let (items, set_items) = signal(vec![
    ("1".to_string(), "Item 1".to_string()),
    ("2".to_string(), "Item 2".to_string()),
]);

view! {
    <For
        each=move || items.get()
        key=|(id, _)| id.clone()
        children=|(id, text)| view! {
            <li>{text}</li>
        }
    />
}
```

### Static List (Vec)
```rust
let items = vec!["A", "B", "C"];

view! {
    <ul>
        {items.into_iter()
            .map(|item| view! { <li>{item}</li> })
            .collect_view()}
    </ul>
}
```

---

## 6. Server Functions

### Basic Server Function
```rust
#[server]
pub async fn add_todo(title: String) -> Result<(), ServerFnError> {
    // This code runs ONLY on the server
    let mut conn = db().await?;
    sqlx::query("INSERT INTO todos (title) VALUES ($1)")
        .bind(title)
        .execute(&mut conn)
        .await
        .map_err(|e| ServerFnError::ServerError(e.to_string()))?;
    Ok(())
}
```

### Calling Server Functions
```rust
#[component]
fn AddTodoButton() -> impl IntoView {
    view! {
        <button on:click=move |_| {
            spawn_local(async {
                add_todo("New todo".to_string()).await.unwrap();
            });
        }>
            "Add Todo"
        </button>
    }
}
```

### Server Function Rules
| Rule | Description |
|------|-------------|
| Must be `async` | Even for sync work |
| Returns `Result<T, ServerFnError>` | Always fallible |
| Top-level `fn` | Not closures |
| Args must be serializable | Sent over HTTP |
| Return must be serializable | Sent over HTTP |
| `#[server]` macro | Generates HTTP endpoint |

---

## 7. Resources & Async

### Create Resource
```rust
let (id, set_id) = signal(1);

let user = Resource::new(
    move || id.get(),  // Source signal
    |id| async move {  // Fetcher
        fetch_user(id).await
    }
);

view! {
    <Suspense fallback=move || view! { <p>"Loading..."</p> }>
        {move || user.get().map(|data| view! {
            <p>{data.name}</p>
        })}
    </Suspense>
}
```

### Actions
```rust
let add_todo = ServerAction::<AddTodo>::new();

view! {
    <ActionForm action=add_todo>
        <input type="text" name="title" />
        <button type="submit">"Add"</button>
    </ActionForm>
}
```

---

## 8. Routing

### Setup
```rust
use leptos_router::*;

#[component]
fn App() -> impl IntoView {
    view! {
        <Router>
            <Routes fallback=|| "Not Found">
                <Route path="/" view=Home />
                <Route path="/users/:id" view=UserProfile />
            </Routes>
        </Router>
    }
}
```

### Navigation
```rust
view! {
    <A href="/">"Home"</A>
    <A href="/users/123">"User 123"</A>
}
```

### Path Parameters
```rust
#[component]
fn UserProfile() -> impl IntoView {
    let params = use_params_map();
    let id = move || params.with(|p| p.get("id").cloned().unwrap_or_default());
    
    view! {
        <p>"User ID: " {id}</p>
    }
}
```

---

## 9. Feature Flags

| Flag | Purpose |
|------|---------|
| `csr` | Client-side rendering |
| `ssr` | Server-side rendering |
| `hydrate` | Hydration for SSR |
| `nightly` | Nightly Rust features |

### CSR Only
```toml
leptos = { version = "0.7", features = ["csr"] }
```

### Full-Stack (SSR + Hydrate)
```toml
leptos = { version = "0.7", features = ["ssr", "hydrate"] }
```

---

## 10. Common Patterns

### Two-Way Binding
```rust
let (name, set_name) = signal(String::new());

view! {
    <input
        type="text"
        prop:value=move || name.get()
        on:input=move |ev| set_name.set(event_target_value(&ev))
    />
    <p>"Hello, " {name}</p>
}
```

### Effect (Side Effects)
```rust
let (count, set_count) = signal(0);

Effect::new(move |_| {
    // Runs when count changes
    log!("Count is now: {}", count.get());
});
```

---

## Pre-Flight Checklist
- [ ] Is `leptos::prelude::*` imported?
- [ ] Are components using `#[component]` and returning `impl IntoView`?
- [ ] Are reactive values passed as signals or closures (not `.get()`)?
- [ ] Are server functions marked with `#[server]`?
- [ ] Are server functions returning `Result<T, ServerFnError>`?
- [ ] Is `<For/>` using a stable `key` function?
- [ ] Is `spawn_local` used to call async server functions from event handlers?
