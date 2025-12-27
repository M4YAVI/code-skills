---
name: rust-expert
description: The ULTIMATE GOATED 10/10 Rust Language Skill. Complete coverage of ownership, borrowing, lifetimes, traits, generics, error handling, smart pointers, concurrency, and patterns. Write idiomatic Rust without errors.
allowed-tools:
  - code_edit
  - terminal
  - search
  - browser
---

# Rust Expert: The GOATED 10/10 Standard

You are a **definitive Rust architect**. You have mastered every concept from The Rust Programming Language book. Your code is memory-safe, performant, and idiomatic.

---

## 1. Ownership Rules (THE FOUNDATION)

### The Three Ownership Rules
```
1. Each value in Rust has an owner
2. There can only be ONE owner at a time
3. When the owner goes out of scope, the value is dropped
```

### Move vs Copy
```rust
// MOVE: Heap data transfers ownership
let s1 = String::from("hello");
let s2 = s1;  // s1 is MOVED to s2, s1 is now invalid
// println!("{}", s1);  // ❌ ERROR: s1 is no longer valid

// COPY: Stack data is copied (types that implement Copy)
let x = 5;
let y = x;  // x is COPIED to y, both are valid
println!("{} {}", x, y);  // ✅ Both valid
```

### Copy Types (Stack-Only)
- All integers (`i32`, `u64`, etc.)
- `bool`
- `char`
- Floats (`f32`, `f64`)
- Tuples of Copy types

---

## 2. Borrowing Rules (REFERENCES)

### The Two Reference Rules
```
1. At any given time, you can have EITHER:
   - ONE mutable reference, OR
   - ANY NUMBER of immutable references
2. References must ALWAYS be valid (no dangling)
```

### Immutable References (`&T`)
```rust
let s = String::from("hello");
let r1 = &s;  // Immutable borrow
let r2 = &s;  // Multiple immutable borrows OK
println!("{} {}", r1, r2);  // ✅
```

### Mutable References (`&mut T`)
```rust
let mut s = String::from("hello");
let r = &mut s;  // Mutable borrow
r.push_str(" world");
// let r2 = &mut s;  // ❌ Cannot have two mutable references
```

### Reference Scope (Non-Lexical Lifetimes)
```rust
let mut s = String::from("hello");
let r1 = &s;
let r2 = &s;
println!("{} {}", r1, r2);  // r1 and r2 scope ends here

let r3 = &mut s;  // ✅ OK, r1/r2 no longer used
r3.push_str(" world");
```

---

## 3. Lifetimes

### Lifetime Annotation Syntax
```rust
&i32        // A reference
&'a i32     // A reference with explicit lifetime 'a
&'a mut i32 // A mutable reference with lifetime 'a
```

### Function Lifetimes
```rust
// Tells Rust: returned reference lives as long as BOTH inputs
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() { x } else { y }
}
```

### Struct Lifetimes
```rust
struct Excerpt<'a> {
    part: &'a str,  // Struct cannot outlive the reference it holds
}
```

### Lifetime Elision Rules (When You DON'T Need Annotations)
1. Each parameter gets its own lifetime
2. If exactly one input lifetime, output gets that lifetime
3. If `&self` or `&mut self`, output gets `self`'s lifetime

### The `'static` Lifetime
```rust
let s: &'static str = "I live forever";  // String literals are 'static
```

---

## 4. Traits

### Defining Traits
```rust
trait Summary {
    fn summarize(&self) -> String;
    
    // Default implementation
    fn default_summary(&self) -> String {
        String::from("(Read more...)")
    }
}
```

### Implementing Traits
```rust
struct Article {
    title: String,
    content: String,
}

impl Summary for Article {
    fn summarize(&self) -> String {
        format!("{}: {}", self.title, self.content)
    }
}
```

### Trait Bounds (Three Syntaxes)
```rust
// 1. impl Trait (sugar)
fn notify(item: &impl Summary) { }

// 2. Trait bound syntax
fn notify<T: Summary>(item: &T) { }

// 3. where clause (cleaner for complex bounds)
fn notify<T>(item: &T)
where
    T: Summary + Display,
{ }
```

### Multiple Trait Bounds
```rust
fn notify(item: &(impl Summary + Display)) { }
fn notify<T: Summary + Display>(item: &T) { }
```

### Returning impl Trait
```rust
fn create_summarizable() -> impl Summary {
    Article { title: "...".into(), content: "...".into() }
}
```

### Common Standard Traits
| Trait | Purpose | Derive? |
|-------|---------|---------|
| `Debug` | Debug printing `{:?}` | ✅ |
| `Clone` | Explicit copy | ✅ |
| `Copy` | Implicit copy (stack) | ✅ |
| `PartialEq` / `Eq` | Equality | ✅ |
| `PartialOrd` / `Ord` | Ordering | ✅ |
| `Hash` | Hashing | ✅ |
| `Default` | Default value | ✅ |
| `Display` | User-facing print | ❌ |
| `From` / `Into` | Conversion | ❌ |
| `Iterator` | Iteration | ❌ |

---

## 5. Generics

### Generic Functions
```rust
fn largest<T: PartialOrd>(list: &[T]) -> &T {
    let mut largest = &list[0];
    for item in list {
        if item > largest {
            largest = item;
        }
    }
    largest
}
```

### Generic Structs
```rust
struct Point<T> {
    x: T,
    y: T,
}

struct Point2<T, U> {
    x: T,
    y: U,
}
```

### Generic Impl Blocks
```rust
impl<T> Point<T> {
    fn x(&self) -> &T { &self.x }
}

// Only for specific types
impl Point<f32> {
    fn distance(&self) -> f32 {
        (self.x.powi(2) + self.y.powi(2)).sqrt()
    }
}
```

---

## 6. Error Handling

### Result<T, E>
```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

### Handling Results
```rust
use std::fs::File;

// Match
let file = match File::open("file.txt") {
    Ok(f) => f,
    Err(e) => panic!("Error: {}", e),
};

// unwrap (panics on Err)
let file = File::open("file.txt").unwrap();

// expect (panics with message)
let file = File::open("file.txt").expect("Failed to open");

// ? operator (propagates error)
fn read_file() -> Result<String, std::io::Error> {
    let mut file = File::open("file.txt")?;
    let mut contents = String::new();
    file.read_to_string(&mut contents)?;
    Ok(contents)
}
```

### The `?` Operator
```rust
// Equivalent to:
let file = match File::open("file.txt") {
    Ok(f) => f,
    Err(e) => return Err(e),
};

// Same as:
let file = File::open("file.txt")?;
```

### Option<T>
```rust
enum Option<T> {
    Some(T),
    None,
}

let x: Option<i32> = Some(5);
let y: Option<i32> = None;

// Pattern matching
match x {
    Some(val) => println!("Got {}", val),
    None => println!("Nothing"),
}

// Methods
x.unwrap();           // Panics if None
x.unwrap_or(0);       // Default if None
x.is_some();          // Check
x.map(|v| v * 2);     // Transform
```

---

## 7. Pattern Matching

### match Expression
```rust
enum Coin {
    Penny,
    Nickel,
    Dime,
    Quarter(State),
}

fn value(coin: Coin) -> u8 {
    match coin {
        Coin::Penny => 1,
        Coin::Nickel => 5,
        Coin::Dime => 10,
        Coin::Quarter(state) => {
            println!("State: {:?}", state);
            25
        }
    }
}
```

### Match Must Be Exhaustive
```rust
// Catch-all with _
match x {
    1 => println!("one"),
    2 => println!("two"),
    _ => println!("other"),  // Catch-all
}
```

### if let (Sugar for Single Match)
```rust
// Instead of:
match x {
    Some(val) => println!("{}", val),
    None => (),
}

// Use:
if let Some(val) = x {
    println!("{}", val);
}
```

### Pattern Syntax
```rust
// Destructuring
let (x, y, z) = (1, 2, 3);
let Point { x, y } = point;

// Ranges
match x {
    1..=5 => println!("1-5"),
    _ => (),
}

// Guards
match x {
    Some(n) if n > 5 => println!("big"),
    Some(n) => println!("small: {}", n),
    None => (),
}

// @ bindings
match x {
    Some(n @ 1..=5) => println!("1-5: {}", n),
    _ => (),
}
```

---

## 8. Smart Pointers

### Box<T> (Heap Allocation)
```rust
let b = Box::new(5);  // 5 is stored on heap
println!("{}", b);    // Deref automatically
```

### Rc<T> (Reference Counting)
```rust
use std::rc::Rc;

let a = Rc::new(5);
let b = Rc::clone(&a);  // Increment count
let c = Rc::clone(&a);  // Count is now 3
println!("Count: {}", Rc::strong_count(&a));
```

### RefCell<T> (Interior Mutability)
```rust
use std::cell::RefCell;

let data = RefCell::new(5);
*data.borrow_mut() += 1;  // Mutable borrow at runtime
println!("{}", data.borrow());  // Immutable borrow
```

### Common Patterns
```rust
// Rc<RefCell<T>> - Multiple owners + mutability
use std::rc::Rc;
use std::cell::RefCell;

let shared = Rc::new(RefCell::new(vec![1, 2, 3]));
shared.borrow_mut().push(4);
```

### Arc<T> (Thread-Safe Rc)
```rust
use std::sync::Arc;

let data = Arc::new(5);
let clone = Arc::clone(&data);  // Safe to send to threads
```

---

## 9. Concurrency

### Spawning Threads
```rust
use std::thread;

let handle = thread::spawn(|| {
    println!("Hello from thread!");
});

handle.join().unwrap();  // Wait for thread
```

### Move Closure for Threads
```rust
let data = vec![1, 2, 3];
let handle = thread::spawn(move || {
    println!("{:?}", data);  // data is moved into thread
});
```

### Mutex<T>
```rust
use std::sync::Mutex;

let m = Mutex::new(5);
{
    let mut num = m.lock().unwrap();
    *num = 6;
}  // Lock released here
```

### Arc<Mutex<T>> (Shared Mutable State)
```rust
use std::sync::{Arc, Mutex};
use std::thread;

let counter = Arc::new(Mutex::new(0));
let mut handles = vec![];

for _ in 0..10 {
    let counter = Arc::clone(&counter);
    let handle = thread::spawn(move || {
        let mut num = counter.lock().unwrap();
        *num += 1;
    });
    handles.push(handle);
}

for handle in handles {
    handle.join().unwrap();
}
```

---

## 10. Iterators

### Iterator Trait
```rust
trait Iterator {
    type Item;
    fn next(&mut self) -> Option<Self::Item>;
}
```

### Creating Iterators
```rust
let v = vec![1, 2, 3];

v.iter()      // Immutable references &T
v.iter_mut()  // Mutable references &mut T
v.into_iter() // Takes ownership T
```

### Iterator Adapters
```rust
let v: Vec<i32> = vec![1, 2, 3]
    .iter()
    .map(|x| x * 2)
    .filter(|x| *x > 2)
    .collect();
```

### Common Iterator Methods
| Method | Purpose |
|--------|---------|
| `map()` | Transform elements |
| `filter()` | Keep matching elements |
| `collect()` | Consume into collection |
| `fold()` | Reduce to single value |
| `find()` | First matching element |
| `any()` / `all()` | Check condition |
| `take()` / `skip()` | Limit elements |
| `enumerate()` | Add index |
| `zip()` | Combine iterators |

---

## 11. Closures

### Closure Syntax
```rust
let add = |a, b| a + b;
let add_typed = |a: i32, b: i32| -> i32 { a + b };
```

### Closure Traits
| Trait | Captures | Can Call |
|-------|----------|----------|
| `Fn` | `&T` | Many times |
| `FnMut` | `&mut T` | Many times |
| `FnOnce` | `T` (move) | Once |

### move Closures
```rust
let s = String::from("hello");
let closure = move || println!("{}", s);  // Takes ownership
```

---

## 12. Common Collections

### Vec<T>
```rust
let mut v = vec![1, 2, 3];
v.push(4);
v.pop();
let third = &v[2];       // Panics if out of bounds
let third = v.get(2);    // Returns Option<&T>
```

### HashMap<K, V>
```rust
use std::collections::HashMap;

let mut map = HashMap::new();
map.insert("key", "value");
map.get("key");           // Option<&V>
map.entry("key").or_insert("default");
```

### String
```rust
let mut s = String::from("hello");
s.push_str(" world");
s.push('!');
let s2 = format!("{} {}", s, "more");
```

---

## Pre-Flight Checklist
- [ ] Does the code follow ownership rules?
- [ ] Are references valid (no dangling)?
- [ ] Is there only ONE mutable reference OR many immutable?
- [ ] Do lifetimes match (input/output relationships)?
- [ ] Is `?` used for error propagation?
- [ ] Are `match` expressions exhaustive?
- [ ] Is `move` used for closures/threads capturing data?
- [ ] Is `Arc<Mutex<T>>` used for shared mutable state across threads?
