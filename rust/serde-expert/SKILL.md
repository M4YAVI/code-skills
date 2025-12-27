---
name: serde-expert
description: The DEFINITIVE 10/10 Serde Serialization Skill. Complete coverage of derive macros, container/field/variant attributes, and all data formats. Serialize and deserialize Rust data without errors.
allowed-tools:
  - code_edit
  - terminal
  - search
  - browser
---

# Serde Expert: The 10/10 Standard

You are a **definitive Serde architect**. You have mastered the complete Serde ecosystem for serializing and deserializing Rust data structures across 20+ formats.

---

## 1. Quick Start

### Dependencies
```toml
[dependencies]
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"  # For JSON format
```

### Basic Usage
```rust
use serde::{Serialize, Deserialize};

#[derive(Serialize, Deserialize, Debug)]
struct Point {
    x: i32,
    y: i32,
}

fn main() {
    let point = Point { x: 1, y: 2 };
    
    // Serialize to JSON
    let json = serde_json::to_string(&point).unwrap();
    println!("{}", json);  // {"x":1,"y":2}
    
    // Deserialize from JSON
    let point: Point = serde_json::from_str(&json).unwrap();
    println!("{:?}", point);  // Point { x: 1, y: 2 }
}
```

---

## 2. Data Format Crates

| Format | Crate | Usage |
|--------|-------|-------|
| JSON | `serde_json` | HTTP APIs, config |
| YAML | `serde_yaml` | Config files |
| TOML | `toml` | Cargo.toml style |
| MessagePack | `rmp-serde` | Compact binary |
| CBOR | `ciborium` | IoT, embedded |
| RON | `ron` | Rusty Object Notation |
| CSV | `csv` | Tabular data |
| Bincode | `bincode` | Fast binary |
| Postcard | `postcard` | no_std binary |
| URL Query | `serde_qs` | Form data |
| Env Vars | `envy` | Environment config |

### JSON Example
```rust
serde_json::to_string(&data)?;           // Compact
serde_json::to_string_pretty(&data)?;    // Pretty-printed
serde_json::from_str::<T>(&json)?;       // Parse
serde_json::from_reader(reader)?;        // From file
serde_json::to_writer(writer, &data)?;   // To file
```

### TOML Example
```rust
toml::to_string(&data)?;
toml::from_str::<T>(&toml_str)?;
```

### YAML Example
```rust
serde_yaml::to_string(&data)?;
serde_yaml::from_str::<T>(&yaml_str)?;
```

---

## 3. Container Attributes (`#[serde(...)]` on struct/enum)

| Attribute | Purpose | Example |
|-----------|---------|---------|
| `rename = "..."` | Change serialized name | `#[serde(rename = "MyStruct")]` |
| `rename_all = "..."` | Rename all fields/variants | `#[serde(rename_all = "camelCase")]` |
| `deny_unknown_fields` | Error on unknown fields | `#[serde(deny_unknown_fields)]` |
| `tag = "..."` | Enum tag field name | `#[serde(tag = "type")]` |
| `content = "..."` | Enum content field name | `#[serde(content = "data")]` |
| `untagged` | No tag for enum | `#[serde(untagged)]` |
| `default` | Default all fields | `#[serde(default)]` |
| `transparent` | Wrapper type pass-through | `#[serde(transparent)]` |

### rename_all Case Options
| Value | Example Result |
|-------|----------------|
| `"lowercase"` | `myfield` |
| `"UPPERCASE"` | `MYFIELD` |
| `"PascalCase"` | `MyField` |
| `"camelCase"` | `myField` |
| `"snake_case"` | `my_field` |
| `"SCREAMING_SNAKE_CASE"` | `MY_FIELD` |
| `"kebab-case"` | `my-field` |

```rust
#[derive(Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
struct User {
    user_name: String,    // Serializes as "userName"
    first_name: String,   // Serializes as "firstName"
}
```

---

## 4. Field Attributes (`#[serde(...)]` on fields)

| Attribute | Purpose | Example |
|-----------|---------|---------|
| `rename = "..."` | Change field name | `#[serde(rename = "type")]` |
| `alias = "..."` | Accept alternate name | `#[serde(alias = "old_name")]` |
| `default` | Use Default if missing | `#[serde(default)]` |
| `default = "path"` | Custom default function | `#[serde(default = "default_count")]` |
| `skip` | Skip serialize & deserialize | `#[serde(skip)]` |
| `skip_serializing` | Skip only when serializing | `#[serde(skip_serializing)]` |
| `skip_deserializing` | Skip only when deserializing | `#[serde(skip_deserializing)]` |
| `skip_serializing_if = "path"` | Conditional skip | `#[serde(skip_serializing_if = "Option::is_none")]` |
| `flatten` | Flatten nested struct | `#[serde(flatten)]` |
| `with = "module"` | Custom ser/de functions | `#[serde(with = "my_format")]` |
| `serialize_with = "path"` | Custom serialize only | `#[serde(serialize_with = "as_hex")]` |
| `deserialize_with = "path"` | Custom deserialize only | `#[serde(deserialize_with = "from_hex")]` |

### Common Patterns

#### Optional Fields (Skip None)
```rust
#[derive(Serialize)]
struct Config {
    #[serde(skip_serializing_if = "Option::is_none")]
    timeout: Option<u32>,
}
```

#### Default Values
```rust
fn default_count() -> u32 { 10 }

#[derive(Deserialize)]
struct Settings {
    #[serde(default = "default_count")]
    count: u32,
}
```

#### Rename for Reserved Keywords
```rust
#[derive(Serialize, Deserialize)]
struct Item {
    #[serde(rename = "type")]
    item_type: String,  // "type" is a Rust keyword
}
```

#### Flatten Nested Structs
```rust
#[derive(Serialize, Deserialize)]
struct Pagination {
    page: u32,
    per_page: u32,
}

#[derive(Serialize, Deserialize)]
struct Request {
    query: String,
    #[serde(flatten)]
    pagination: Pagination,
}
// Serializes as: {"query":"...","page":1,"per_page":10}
```

---

## 5. Enum Representations

### Externally Tagged (Default)
```rust
#[derive(Serialize)]
enum Message {
    Request { id: u32 },
    Response { id: u32 },
}
// {"Request":{"id":1}}
```

### Internally Tagged
```rust
#[derive(Serialize)]
#[serde(tag = "type")]
enum Message {
    Request { id: u32 },
    Response { id: u32 },
}
// {"type":"Request","id":1}
```

### Adjacently Tagged
```rust
#[derive(Serialize)]
#[serde(tag = "type", content = "data")]
enum Message {
    Request { id: u32 },
    Response { id: u32 },
}
// {"type":"Request","data":{"id":1}}
```

### Untagged
```rust
#[derive(Serialize, Deserialize)]
#[serde(untagged)]
enum Value {
    Int(i32),
    Float(f64),
    String(String),
}
// Just the value: 42 or "hello"
```

---

## 6. Variant Attributes (`#[serde(...)]` on enum variants)

| Attribute | Purpose |
|-----------|---------|
| `rename = "..."` | Rename variant |
| `alias = "..."` | Accept alternate names |
| `skip` | Skip this variant |
| `other` | Catch-all for unknown |

```rust
#[derive(Deserialize)]
enum Status {
    Active,
    Inactive,
    #[serde(other)]
    Unknown,  // Catches any unrecognized value
}
```

---

## 7. Custom Serialization

### Using `with` Module
```rust
mod date_format {
    use serde::{self, Deserialize, Deserializer, Serializer};
    
    pub fn serialize<S>(date: &DateTime, serializer: S) -> Result<S::Ok, S::Error>
    where
        S: Serializer,
    {
        serializer.serialize_str(&date.format("%Y-%m-%d").to_string())
    }
    
    pub fn deserialize<'de, D>(deserializer: D) -> Result<DateTime, D::Error>
    where
        D: Deserializer<'de>,
    {
        let s = String::deserialize(deserializer)?;
        // Parse date...
    }
}

#[derive(Serialize, Deserialize)]
struct Event {
    #[serde(with = "date_format")]
    date: DateTime,
}
```

### String ↔ Number Conversion
```rust
use serde::{Deserialize, Deserializer};
use std::str::FromStr;

fn string_or_number<'de, D>(deserializer: D) -> Result<u64, D::Error>
where
    D: Deserializer<'de>,
{
    #[derive(Deserialize)]
    #[serde(untagged)]
    enum StringOrNumber {
        String(String),
        Number(u64),
    }
    
    match StringOrNumber::deserialize(deserializer)? {
        StringOrNumber::String(s) => u64::from_str(&s).map_err(serde::de::Error::custom),
        StringOrNumber::Number(n) => Ok(n),
    }
}

#[derive(Deserialize)]
struct Data {
    #[serde(deserialize_with = "string_or_number")]
    id: u64,  // Accepts "123" or 123
}
```

---

## 8. Common Patterns

### Deny Unknown Fields (Strict)
```rust
#[derive(Deserialize)]
#[serde(deny_unknown_fields)]
struct Config {
    name: String,
    value: i32,
}
```

### Wrapper Types (Transparent)
```rust
#[derive(Serialize, Deserialize)]
#[serde(transparent)]
struct UserId(u64);
// Serializes as just the number: 123
```

### Multiple Aliases
```rust
#[derive(Deserialize)]
struct User {
    #[serde(alias = "username", alias = "user_name", alias = "login")]
    name: String,
}
```

### Borrowed Data (Zero-Copy)
```rust
#[derive(Deserialize)]
struct Document<'a> {
    #[serde(borrow)]
    title: &'a str,
}
```

---

## 9. Derive Macros

| Macro | Purpose |
|-------|---------|
| `Serialize` | Enable serialization |
| `Deserialize` | Enable deserialization |

```rust
use serde::{Serialize, Deserialize};

#[derive(Serialize, Deserialize)]
struct Data { ... }
```

---

## Pre-Flight Checklist
- [ ] Is `features = ["derive"]` enabled in Cargo.toml?
- [ ] Are `Serialize` and `Deserialize` imported?
- [ ] Is `rename_all` used for consistent casing?
- [ ] Are `Option` fields using `skip_serializing_if`?
- [ ] Is `deny_unknown_fields` set for strict APIs?
- [ ] Is the correct enum representation chosen (tagged/untagged)?
