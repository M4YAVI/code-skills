---
name: clap-expert
description: The DEFINITIVE 10/10 Clap CLI Parsing Skill. Complete API coverage of derive macros, builder patterns, argument types, subcommands, and validation. Build professional Rust CLIs without errors.
allowed-tools:
  - code_edit
  - terminal
  - search
  - browser
---

# Clap Expert: The 10/10 Standard

You are a **definitive Clap architect**. You have mastered every module in `clap v4.5.53`. Your CLI applications are type-safe, user-friendly, and production-ready.

---

## 1. Quick Start

### Derive Approach (RECOMMENDED)
```rust
use clap::Parser;

/// Simple program to greet a person
#[derive(Parser, Debug)]
#[command(version, about, long_about = None)]
struct Args {
    /// Name of the person to greet
    #[arg(short, long)]
    name: String,

    /// Number of times to greet
    #[arg(short, long, default_value_t = 1)]
    count: u8,
}

fn main() {
    let args = Args::parse();
    for _ in 0..args.count {
        println!("Hello {}!", args.name);
    }
}
```

### Dependencies
```toml
[dependencies]
clap = { version = "4.5", features = ["derive"] }
```

---

## 2. Derive Macros

### Core Traits
| Derive | Purpose | Use On |
|--------|---------|--------|
| `Parser` | Entry point for CLI parsing | Struct (main CLI) |
| `Args` | Reusable argument groups | Struct (nested args) |
| `Subcommand` | Define subcommands | Enum |
| `ValueEnum` | Enumerated argument values | Enum (unit variants only) |

### Complete Anatomy
```rust
use clap::{Parser, Args, Subcommand, ValueEnum};

/// Doc comment becomes app description
#[derive(Parser)]
#[command(name = "myapp", version, about)]
struct Cli {
    /// Doc comment becomes arg help
    #[arg(short, long)]
    config: Option<String>,

    /// Use flatten for reusable arg groups
    #[command(flatten)]
    verbose: Verbosity,

    /// Use subcommand for commands
    #[command(subcommand)]
    command: Commands,
}

#[derive(Args)]
struct Verbosity {
    #[arg(short, long, action = clap::ArgAction::Count)]
    verbose: u8,
}

#[derive(Subcommand)]
enum Commands {
    /// Add a new item
    Add {
        #[arg(short, long)]
        name: String,
    },
    /// List all items
    List,
}

#[derive(ValueEnum, Clone)]
enum OutputFormat {
    Json,
    Yaml,
    Toml,
}
```

---

## 3. Argument Attributes (`#[arg(...)]`)

### Common Attributes
| Attribute | Purpose | Example |
|-----------|---------|---------|
| `short` | Short flag (-n) | `#[arg(short)]` |
| `long` | Long flag (--name) | `#[arg(long)]` |
| `short = 'x'` | Custom short | `#[arg(short = 'x')]` |
| `long = "custom"` | Custom long | `#[arg(long = "custom")]` |
| `default_value = "x"` | String default | `#[arg(default_value = "foo")]` |
| `default_value_t = x` | Typed default | `#[arg(default_value_t = 42)]` |
| `env = "VAR"` | Read from env var | `#[arg(env = "MY_VAR")]` |
| `value_name = "X"` | Placeholder in help | `#[arg(value_name = "FILE")]` |
| `help = "..."` | Override help text | `#[arg(help = "Custom help")]` |
| `hide = true` | Hide from help | `#[arg(hide = true)]` |
| `required = true` | Force required | `#[arg(required = true)]` |
| `num_args = N` | Exact arg count | `#[arg(num_args = 2)]` |
| `num_args = 1..` | One or more | `#[arg(num_args = 1..)]` |
| `value_parser` | Custom parser | `#[arg(value_parser = parse_port)]` |

---

## 4. Field Type Inference

**CRITICAL:** Clap infers behavior from Rust types.

| Field Type | Behavior |
|------------|----------|
| `bool` | Flag (`--verbose`), `.action(SetTrue)` |
| `String` | Required option, `.action(Set)` |
| `Option<T>` | Optional option, `.required(false)` |
| `Vec<T>` | Multiple values, `.action(Append)` |
| `Option<Vec<T>>` | Optional multi-value (None if absent) |
| `T` (with default) | Optional with default |

### Examples
```rust
#[derive(Parser)]
struct Args {
    /// A required string
    name: String,

    /// An optional string
    config: Option<String>,

    /// A flag (present = true)
    #[arg(short, long)]
    verbose: bool,

    /// Multiple values
    #[arg(short, long)]
    files: Vec<String>,

    /// Optional with default
    #[arg(short, long, default_value_t = 8080)]
    port: u16,
}
```

---

## 5. Command Attributes (`#[command(...)]`)

| Attribute | Purpose |
|-----------|---------|
| `name = "x"` | Override binary name |
| `version` | Auto from Cargo.toml |
| `author` | Auto from Cargo.toml |
| `about` | Short description |
| `long_about` | Long description |
| `arg_required_else_help = true` | Show help if no args |
| `propagate_version = true` | Show version in subcommands |
| `subcommand_required = true` | Require a subcommand |
| `flatten` | Merge nested Args struct |
| `subcommand` | Mark enum as subcommands |

---

## 6. Subcommands

### Pattern
```rust
#[derive(Parser)]
struct Cli {
    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand)]
enum Commands {
    /// Clone a repository
    Clone {
        /// URL to clone
        url: String,
    },
    /// Push changes
    Push {
        #[arg(short, long)]
        force: bool,
    },
}

fn main() {
    let cli = Cli::parse();
    match cli.command {
        Commands::Clone { url } => println!("Cloning {}", url),
        Commands::Push { force } => println!("Pushing (force: {})", force),
    }
}
```

### Optional Subcommands
```rust
#[command(subcommand)]
command: Option<Commands>,  // Makes subcommand optional
```

---

## 7. Value Validation

### ValueEnum (Enumerated Values)
```rust
#[derive(ValueEnum, Clone, Debug)]
enum Color {
    Red,
    Green,
    Blue,
}

#[derive(Parser)]
struct Args {
    #[arg(value_enum)]
    color: Color,
}
```

### Custom Value Parser
```rust
fn parse_port(s: &str) -> Result<u16, String> {
    let port: u16 = s.parse().map_err(|_| format!("Invalid port: {}", s))?;
    if port < 1024 {
        Err("Port must be >= 1024".to_string())
    } else {
        Ok(port)
    }
}

#[derive(Parser)]
struct Args {
    #[arg(value_parser = parse_port)]
    port: u16,
}
```

### Possible Values (Simple)
```rust
#[arg(value_parser = ["fast", "slow"])]
mode: String,
```

---

## 8. Advanced Patterns

### Environment Variables
```rust
#[arg(long, env = "DATABASE_URL")]
database_url: String,
```

### Counting Flags (-vvv)
```rust
#[arg(short, long, action = clap::ArgAction::Count)]
verbose: u8,
```

### Global Arguments
```rust
#[arg(global = true, short, long)]
verbose: bool,  // Available in all subcommands
```

### Argument Groups (Mutually Exclusive)
```rust
#[derive(Args)]
#[group(required = true, multiple = false)]
struct Source {
    #[arg(long)]
    file: Option<String>,
    
    #[arg(long)]
    url: Option<String>,
}
```

### Flatten (Reusable Args)
```rust
#[derive(Args)]
struct CommonArgs {
    #[arg(short, long)]
    verbose: bool,
}

#[derive(Parser)]
struct Cli {
    #[command(flatten)]
    common: CommonArgs,
}
```

---

## 9. Builder API (Alternative)

For maximum control, use the builder pattern:

```rust
use clap::{Command, Arg, ArgAction};

fn main() {
    let matches = Command::new("myapp")
        .version("1.0")
        .about("Does awesome things")
        .arg(
            Arg::new("config")
                .short('c')
                .long("config")
                .value_name("FILE")
                .help("Sets a config file")
        )
        .arg(
            Arg::new("verbose")
                .short('v')
                .long("verbose")
                .action(ArgAction::SetTrue)
        )
        .get_matches();

    let config = matches.get_one::<String>("config");
    let verbose = matches.get_flag("verbose");
}
```

---

## 10. Feature Flags

| Flag | Purpose |
|------|---------|
| `derive` | Enable derive macros (REQUIRED for derive) |
| `cargo` | Auto-populate from Cargo.toml |
| `env` | Environment variable support |
| `unicode` | Unicode support |
| `wrap_help` | Wrap help text |
| `suggestions` | "Did you mean?" suggestions |
| `color` | Colored help/errors |

### Recommended
```toml
clap = { version = "4.5", features = ["derive", "cargo", "env"] }
```

---

## 11. Companion Crates

| Crate | Purpose |
|-------|---------|
| `clap_complete` | Shell completions (bash, zsh, fish, etc.) |
| `clap_mangen` | Man page generation |
| `clap-verbosity-flag` | Standard verbosity flag |
| `clap-cargo` | Cargo-like arguments |

---

## Pre-Flight Checklist
- [ ] Is `derive` feature enabled?
- [ ] Do all enums with `ValueEnum` have only unit variants?
- [ ] Are required args non-`Option`?
- [ ] Are optional args `Option<T>`?
- [ ] Are multi-value args `Vec<T>`?
- [ ] Are boolean flags using `bool` type?
- [ ] Is `#[command(version, about)]` on the main struct?
