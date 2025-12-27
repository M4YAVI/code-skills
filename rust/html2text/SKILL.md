---
name: html2text-rust
description: Expert html2text Rust crate skill. Use when converting HTML to plain text, terminal-formatted text, or custom annotated text. Covers all decorators, Config API, and custom TextDecorator implementations.
---

# html2text Rust Crate Expert Skill (10/10)

The `html2text` crate converts HTML to formatted plain text, with support for word wrapping, tables, lists, and rich annotations for terminal output.

---

## 1. Installation

```toml
# Cargo.toml
[dependencies]
html2text = "0.16"
```

---

## 2. Quick Start Functions

### Basic HTML to Plain Text
```rust
use html2text::from_read;

fn main() {
    let html = b"<h1>Hello</h1><p>World</p>";
    
    // Convert to plain text, wrapped at 80 columns
    let text = from_read(&html[..], 80).unwrap();
    println!("{}", text);
    // Output:
    // # Hello
    //
    // World
}
```

### From String/Bytes
```rust
use html2text::from_read;

let html = "<ul><li>Item one</li><li>Item two</li></ul>";
let text = from_read(html.as_bytes(), 40).unwrap();
println!("{}", text);
// Output:
// * Item one
// * Item two
```

### Rich Output (with Annotations)
```rust
use html2text::from_read_rich;

let html = b"<p><b>Bold</b> and <i>italic</i></p>";
let lines = from_read_rich(&html[..], 80).unwrap();

for line in lines {
    for element in line.iter() {
        // Each element has text + annotations (Bold, Italic, Link, etc.)
        println!("{:?}", element);
    }
}
```

### Coloured Terminal Output
```rust
use html2text::from_read_coloured;
use std::io::Write;

let html = b"<p><b>Bold</b> and <a href='#'>link</a></p>";
let coloured = from_read_coloured(&html[..], 80).unwrap();

// `coloured` contains ANSI escape codes for terminal colors
std::io::stdout().write_all(coloured.as_bytes()).unwrap();
```

---

## 3. Config Builder API (Recommended)

The `Config` API provides fine-grained control over rendering:

### Basic Config Usage
```rust
use html2text::config;

let html = b"<h1>Title</h1><p>Content here</p>";

// Plain text config
let text = config::plain()
    .string_from_read(&html[..], 80)
    .unwrap();

// Rich annotations config
let lines = config::rich()
    .lines_from_read(&html[..], 80)
    .unwrap();
```

### Config Factory Functions
```rust
use html2text::config;

// Plain text with markdown-like decorations (*bold*, /italic/)
let cfg = config::plain();

// Plain text without decorations (just raw text)
let cfg = config::plain_no_decorate();

// Rich decorator for terminal colors/annotations
let cfg = config::rich();

// Custom decorator
let cfg = config::with_decorator(MyCustomDecorator::new());
```

### Config Methods (Builder Pattern)

```rust
use html2text::config;

let text = config::plain()
    // Pad lines to full width
    .pad_block_width()
    
    // Limit wrapping width (paragraphs won't exceed this)
    .max_wrap_width(60)
    
    // Minimum text block width (default: 3)
    .min_wrap_width(5)
    
    // Allow output wider than specified width (prevents TooNarrow error)
    .allow_width_overflow()
    
    // Remove table borders
    .no_table_borders()
    
    // Raw mode: tables as single column, no borders
    .raw_mode(true)
    
    // Don't wrap links
    .no_link_wrapping()
    
    // Add markdown-style decorations (*bold*, etc.)
    .do_decorate()
    
    // Add footnotes for hyperlinks [1] with URLs at bottom
    .link_footnotes(true)
    
    // Use Unicode combining characters for strikeout
    .unicode_strikeout(true)
    
    // Convert HTML and render
    .string_from_read(&html[..], 80)
    .unwrap();
```

### Config Core Methods
```rust
use html2text::config;

let cfg = config::plain();

// Parse HTML into DOM
let dom = cfg.parse_html(&html[..])?;

// Convert DOM to render tree
let render_tree = cfg.dom_to_render_tree(&dom)?;

// Render to string
let text = cfg.render_to_string(render_tree.clone(), 80)?;

// Render to annotated lines
let lines = cfg.render_to_lines(render_tree, 80)?;

// All-in-one: HTML bytes → String
let text = cfg.string_from_read(&html[..], 80)?;

// All-in-one: HTML bytes → Vec<TaggedLine>
let lines = cfg.lines_from_read(&html[..], 80)?;
```

---

## 4. Built-in Decorators

### PlainDecorator
Markdown-style text decorations:
- Headers: `# H1`, `## H2`, etc.
- Bold: `**text**` or `*text*`
- Lists: `* item` or `1. item`
- Blockquotes: `> text`
- Links: `[text](url)` or footnotes

```rust
use html2text::config;
let text = config::plain().string_from_read(html, 80)?;
```

### RichDecorator
Returns `RichAnnotation` enum for each text span:
```rust
use html2text::render::RichAnnotation;

// Annotation variants:
// - RichAnnotation::Link(url)
// - RichAnnotation::Image(src)
// - RichAnnotation::Emphasis
// - RichAnnotation::Strong
// - RichAnnotation::Strikeout
// - RichAnnotation::Code
// - RichAnnotation::Preformat(is_first_line)
// - RichAnnotation::Header(level)
// - RichAnnotation::BlockQuote
```

### TrivialDecorator
Minimal decorator with no visual formatting—just extracts text.

---

## 5. Custom TextDecorator

Implement `TextDecorator` trait for complete control:

```rust
use html2text::render::TextDecorator;

#[derive(Clone)]
struct MarkdownDecorator;

impl TextDecorator for MarkdownDecorator {
    type Annotation = ();  // Or custom enum
    
    fn decorate_link_start(&mut self, url: &str) -> (String, Self::Annotation) {
        ("[".to_string(), ())
    }
    
    fn decorate_link_end(&mut self) -> String {
        "]".to_string()
    }
    
    fn decorate_em_start(&self) -> (String, Self::Annotation) {
        ("*".to_string(), ())
    }
    
    fn decorate_em_end(&self) -> String {
        "*".to_string()
    }
    
    fn decorate_strong_start(&self) -> (String, Self::Annotation) {
        ("**".to_string(), ())
    }
    
    fn decorate_strong_end(&self) -> String {
        "**".to_string()
    }
    
    fn decorate_strikeout_start(&self) -> (String, Self::Annotation) {
        ("~~".to_string(), ())
    }
    
    fn decorate_strikeout_end(&self) -> String {
        "~~".to_string()
    }
    
    fn decorate_code_start(&self) -> (String, Self::Annotation) {
        ("`".to_string(), ())
    }
    
    fn decorate_code_end(&self) -> String {
        "`".to_string()
    }
    
    fn decorate_preformat_first(&self) -> Self::Annotation {
        ()
    }
    
    fn decorate_preformat_cont(&self) -> Self::Annotation {
        ()
    }
    
    fn decorate_image(&mut self, src: &str, title: &str) -> (String, Self::Annotation) {
        (format!("[Image: {}]", title), ())
    }
    
    fn header_prefix(&self, level: usize) -> String {
        "#".repeat(level) + " "
    }
    
    fn quote_prefix(&self) -> String {
        "> ".to_string()
    }
    
    fn unordered_item_prefix(&self) -> String {
        "* ".to_string()
    }
    
    fn ordered_item_prefix(&self, i: i64) -> String {
        format!("{}. ", i)
    }
    
    fn make_subblock_decorator(&self) -> Self {
        self.clone()
    }
}

// Usage
use html2text::config;
let text = config::with_decorator(MarkdownDecorator)
    .string_from_read(html, 80)?;
```

---

## 6. Working with Annotated Lines

```rust
use html2text::config;
use html2text::render::{TaggedLine, TaggedLineElement, RichAnnotation};

let html = b"<p><b>Bold</b> text</p>";
let lines = config::rich().lines_from_read(&html[..], 80)?;

for line in lines {
    for element in line.iter() {
        match element {
            TaggedLineElement::Str(tagged_string) => {
                let text = &tagged_string.s;
                let annotations: &Vec<RichAnnotation> = &tagged_string.tag;
                
                // Check for specific annotations
                for ann in annotations {
                    match ann {
                        RichAnnotation::Strong => print!("\x1b[1m"),  // Bold ANSI
                        RichAnnotation::Emphasis => print!("\x1b[3m"), // Italic ANSI
                        RichAnnotation::Link(url) => print!("\x1b[4m"), // Underline
                        _ => {}
                    }
                }
                print!("{}", text);
                print!("\x1b[0m");  // Reset
            }
            TaggedLineElement::FragmentEnd => {}
        }
    }
    println!();
}
```

---

## 7. Handling Tables

```rust
use html2text::config;

let html = b"
<table>
  <tr><th>Name</th><th>Age</th></tr>
  <tr><td>Alice</td><td>30</td></tr>
  <tr><td>Bob</td><td>25</td></tr>
</table>";

// With borders (default)
let text = config::plain()
    .string_from_read(&html[..], 40)?;
// ┌───────┬─────┐
// │ Name  │ Age │
// ├───────┼─────┤
// │ Alice │ 30  │
// │ Bob   │ 25  │
// └───────┴─────┘

// Without borders
let text = config::plain()
    .no_table_borders()
    .string_from_read(&html[..], 40)?;
// Name   Age
// Alice  30
// Bob    25

// Raw mode (single column, for data extraction)
let text = config::plain()
    .raw_mode(true)
    .string_from_read(&html[..], 40)?;
```

---

## 8. Error Handling

```rust
use html2text::{config, Error};

let result = config::plain().string_from_read(&html[..], 10);

match result {
    Ok(text) => println!("{}", text),
    Err(Error::TooNarrow) => {
        // Width too small to render content
        // Use allow_width_overflow() to prevent this
        eprintln!("Output too narrow");
    }
    Err(e) => eprintln!("Error: {:?}", e),
}

// Prevent TooNarrow errors
let text = config::plain()
    .allow_width_overflow()
    .string_from_read(&html[..], 10)?;
```

---

## 9. Image Handling

```rust
use html2text::config::{self, ImageRenderMode};

let html = b"<img src='photo.jpg' alt='My Photo'>";

// Default: show alt text or nothing
let text = config::plain().string_from_read(&html[..], 80)?;
// Output: [My Photo]

// Configure empty alt behavior
let text = config::plain()
    .empty_img_mode(ImageRenderMode::Ignore)    // Hide images without alt
    .string_from_read(&html[..], 80)?;

// ImageRenderMode options:
// - Ignore: Don't show images without alt text
// - ShowAlt: Show alt text (default)
```

---

## 10. Common Patterns

### Extract Plain Text from HTML
```rust
use html2text::config;

fn extract_text(html: &str, width: usize) -> String {
    config::plain_no_decorate()
        .raw_mode(true)
        .no_table_borders()
        .string_from_read(html.as_bytes(), width)
        .unwrap_or_default()
}
```

### Terminal-Friendly Output
```rust
use html2text::config;

fn html_to_terminal(html: &[u8], width: usize) -> String {
    config::plain()
        .do_decorate()
        .link_footnotes(true)
        .string_from_read(html, width)
        .unwrap_or_default()
}
```

### Markdown-ish Conversion
```rust
use html2text::config;

fn html_to_markdown_like(html: &[u8]) -> String {
    config::plain()
        .do_decorate()
        .no_table_borders()
        .string_from_read(html, 80)
        .unwrap_or_default()
}
```

### Reading from File
```rust
use html2text::config;
use std::fs::File;

fn convert_file(path: &str, width: usize) -> Result<String, Box<dyn std::error::Error>> {
    let file = File::open(path)?;
    let text = config::plain().string_from_read(file, width)?;
    Ok(text)
}
```

---

## 11. Quick Reference

| Task | Code |
|------|------|
| Basic conversion | `from_read(&html[..], 80)` |
| With config | `config::plain().string_from_read(&html[..], 80)` |
| No decorations | `config::plain_no_decorate()` |
| Rich annotations | `config::rich().lines_from_read(...)` |
| Coloured output | `from_read_coloured(&html[..], 80)` |
| No table borders | `.no_table_borders()` |
| Raw text extraction | `.raw_mode(true)` |
| Link footnotes | `.link_footnotes(true)` |
| Limit wrap width | `.max_wrap_width(60)` |
| Pad to full width | `.pad_block_width()` |
| Allow overflow | `.allow_width_overflow()` |
| Custom decorator | `config::with_decorator(MyDec)` |

---

## Rules for This Skill

1. **Use Config API** for all non-trivial conversions
2. **Handle `Error::TooNarrow`** or use `.allow_width_overflow()`
3. **Use `raw_mode(true)`** for pure text extraction
4. **Use `from_read_rich`** when you need semantic annotations
5. **Use `from_read_coloured`** for direct terminal output
6. **Implement `TextDecorator`** for custom formatting needs
7. **Always specify width** - no default, must be explicit
