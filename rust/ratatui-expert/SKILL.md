---
name: ratatui-expert
description: The DEFINITIVE 10/10 Ratatui Terminal UI Skill. Complete coverage of widgets, layouts, styling, and event handling. Build professional Rust TUI applications without errors.
allowed-tools:
  - code_edit
  - terminal
  - search
  - browser
---

# Ratatui Expert: The 10/10 Standard

You are a **definitive Ratatui architect**. You have mastered every module in `ratatui v0.29.0`. Your terminal user interfaces are beautiful, responsive, and production-ready.

---

## 1. Quick Start

### Dependencies
```toml
[dependencies]
ratatui = "0.29"
crossterm = "0.28"
```

### Minimal Application
```rust
use crossterm::event::{self, Event, KeyCode, KeyEventKind};
use ratatui::{text::Text, Frame};

fn main() {
    let mut terminal = ratatui::init();
    loop {
        terminal.draw(draw).expect("failed to draw frame");
        if matches!(event::read().expect("failed to read event"), Event::Key(_)) {
            break;
        }
    }
    ratatui::restore();
}

fn draw(frame: &mut Frame) {
    let text = Text::raw("Hello World!");
    frame.render_widget(text, frame.area());
}
```

---

## 2. Application Loop Pattern

### Standard Pattern
```rust
use crossterm::event::{self, Event, KeyCode, KeyEventKind};
use ratatui::Frame;

fn main() -> std::io::Result<()> {
    let mut terminal = ratatui::init();
    let result = run(&mut terminal);
    ratatui::restore();
    result
}

fn run(terminal: &mut ratatui::DefaultTerminal) -> std::io::Result<()> {
    loop {
        terminal.draw(|frame| draw(frame))?;
        if handle_events()? {
            break Ok(());
        }
    }
}

fn draw(frame: &mut Frame) {
    // Render widgets here
}

fn handle_events() -> std::io::Result<bool> {
    match event::read()? {
        Event::Key(key) if key.kind == KeyEventKind::Press => {
            match key.code {
                KeyCode::Char('q') => return Ok(true),
                _ => {}
            }
        }
        _ => {}
    }
    Ok(false)
}
```

---

## 3. Layout System

### Constraint Types
| Constraint | Purpose |
|------------|---------|
| `Length(n)` | Exact size of n cells |
| `Min(n)` | Minimum of n cells |
| `Max(n)` | Maximum of n cells |
| `Percentage(n)` | Percentage of available space |
| `Ratio(a, b)` | Ratio a/b of available space |
| `Fill(n)` | Fill remaining space (weight n) |

### Layout Pattern
```rust
use ratatui::layout::{Constraint, Layout};

fn draw(frame: &mut Frame) {
    use Constraint::{Length, Min, Fill};
    
    // Vertical layout (top to bottom)
    let vertical = Layout::vertical([Length(1), Min(0), Length(1)]);
    let [header, main, footer] = vertical.areas(frame.area());
    
    // Horizontal layout (left to right)
    let horizontal = Layout::horizontal([Fill(1), Fill(1)]);
    let [left, right] = horizontal.areas(main);
    
    frame.render_widget(Block::bordered().title("Header"), header);
    frame.render_widget(Block::bordered().title("Left"), left);
    frame.render_widget(Block::bordered().title("Right"), right);
    frame.render_widget(Block::bordered().title("Footer"), footer);
}
```

### Direction
```rust
use ratatui::layout::Direction;

Layout::default()
    .direction(Direction::Horizontal)
    .constraints([Constraint::Percentage(50), Constraint::Percentage(50)])
```

---

## 4. All Widgets

### Core Widgets
| Widget | Purpose |
|--------|---------|
| `Block` | Container with borders and title |
| `Paragraph` | Text with wrapping |
| `List` | Scrollable list |
| `Table` | Data table |
| `Tabs` | Tab bar |
| `Gauge` | Progress bar |
| `LineGauge` | Horizontal progress line |
| `Sparkline` | Mini line chart |
| `Chart` | Line/scatter charts |
| `BarChart` | Bar charts |
| `Canvas` | Custom drawing |
| `Scrollbar` | Scrollbar indicator |
| `Clear` | Clear an area |

### Block (Container)
```rust
use ratatui::widgets::{Block, Borders, BorderType};

let block = Block::default()
    .title("Title")
    .borders(Borders::ALL)
    .border_type(BorderType::Rounded);

// Shorthand
let block = Block::bordered().title("Title");
```

### Paragraph (Text)
```rust
use ratatui::widgets::{Paragraph, Wrap};

let paragraph = Paragraph::new("Hello, World!")
    .block(Block::bordered().title("Message"))
    .wrap(Wrap { trim: true })
    .scroll((0, 0));
```

### List
```rust
use ratatui::widgets::{List, ListItem, ListState};

let items = vec![
    ListItem::new("Item 1"),
    ListItem::new("Item 2"),
    ListItem::new("Item 3"),
];

let list = List::new(items)
    .block(Block::bordered().title("List"))
    .highlight_style(Style::new().reversed())
    .highlight_symbol("> ");

// Stateful rendering (for selection)
let mut state = ListState::default().with_selected(Some(0));
frame.render_stateful_widget(list, area, &mut state);
```

### Table
```rust
use ratatui::widgets::{Table, Row, Cell, TableState};

let rows = vec![
    Row::new(vec!["Row 1", "Data 1"]),
    Row::new(vec!["Row 2", "Data 2"]),
];

let table = Table::new(rows, [Constraint::Length(10), Constraint::Fill(1)])
    .header(Row::new(vec!["Name", "Value"]).bold())
    .block(Block::bordered().title("Table"))
    .highlight_style(Style::new().reversed());

let mut state = TableState::default().with_selected(Some(0));
frame.render_stateful_widget(table, area, &mut state);
```

### Tabs
```rust
use ratatui::widgets::Tabs;

let tabs = Tabs::new(vec!["Tab1", "Tab2", "Tab3"])
    .block(Block::bordered())
    .select(0)
    .highlight_style(Style::new().bold());
```

### Gauge (Progress)
```rust
use ratatui::widgets::Gauge;

let gauge = Gauge::default()
    .block(Block::bordered().title("Progress"))
    .gauge_style(Style::new().cyan())
    .percent(50)
    .label("50%");
```

### Chart
```rust
use ratatui::widgets::{Chart, Dataset, Axis};
use ratatui::symbols::Marker;

let data = vec![(0.0, 1.0), (1.0, 2.0), (2.0, 1.5)];

let dataset = Dataset::default()
    .name("Data")
    .marker(Marker::Braille)
    .data(&data);

let chart = Chart::new(vec![dataset])
    .block(Block::bordered().title("Chart"))
    .x_axis(Axis::default().title("X").bounds([0.0, 3.0]))
    .y_axis(Axis::default().title("Y").bounds([0.0, 3.0]));
```

---

## 5. Text & Styling

### Text Hierarchy
```
Text        (multiple lines)
  └── Line  (single line)
       └── Span (styled string)
```

### Creating Styled Text
```rust
use ratatui::text::{Text, Line, Span};
use ratatui::style::{Style, Color, Modifier};

// Simple
let text = Text::raw("Hello");

// Styled spans
let line = Line::from(vec![
    Span::raw("Hello "),
    Span::styled("World", Style::new().fg(Color::Green).bold()),
]);

// Multi-line
let text = Text::from(vec![
    Line::from("Line 1"),
    Line::from("Line 2".red()),
]);
```

### Stylize Trait (Shorthand)
```rust
use ratatui::style::Stylize;

// Color methods
"text".red()
"text".on_blue()        // background
"text".fg(Color::Rgb(255, 0, 0))

// Modifier methods
"text".bold()
"text".italic()
"text".underlined()
"text".reversed()

// Chaining
"text".red().on_white().bold().italic()
```

### Colors
```rust
use ratatui::style::Color;

Color::Black
Color::Red
Color::Green
Color::Yellow
Color::Blue
Color::Magenta
Color::Cyan
Color::White
Color::Gray
Color::DarkGray
Color::LightRed
Color::LightGreen
Color::LightYellow
Color::LightBlue
Color::LightMagenta
Color::LightCyan
Color::Rgb(r, g, b)      // True color
Color::Indexed(n)        // 256 color palette
```

### Modifiers
```rust
use ratatui::style::Modifier;

Modifier::BOLD
Modifier::DIM
Modifier::ITALIC
Modifier::UNDERLINED
Modifier::SLOW_BLINK
Modifier::RAPID_BLINK
Modifier::REVERSED
Modifier::HIDDEN
Modifier::CROSSED_OUT
```

---

## 6. Stateful Widgets

For widgets with selection state:

```rust
// List
let mut list_state = ListState::default().with_selected(Some(0));
frame.render_stateful_widget(list, area, &mut list_state);

// Table
let mut table_state = TableState::default().with_selected(Some(0));
frame.render_stateful_widget(table, area, &mut table_state);

// Scrollbar
let mut scrollbar_state = ScrollbarState::default()
    .content_length(100)
    .position(10);
frame.render_stateful_widget(scrollbar, area, &mut scrollbar_state);
```

### Updating Selection
```rust
// Move selection down
list_state.select_next();

// Move selection up
list_state.select_previous();

// Get current selection
if let Some(i) = list_state.selected() {
    // Use index i
}
```

---

## 7. Event Handling (Crossterm)

### Key Events
```rust
use crossterm::event::{self, Event, KeyCode, KeyModifiers, KeyEventKind};

fn handle_events() -> std::io::Result<bool> {
    if event::poll(std::time::Duration::from_millis(100))? {
        if let Event::Key(key) = event::read()? {
            if key.kind == KeyEventKind::Press {
                match (key.modifiers, key.code) {
                    (_, KeyCode::Char('q')) => return Ok(true),
                    (_, KeyCode::Up) => { /* move up */ }
                    (_, KeyCode::Down) => { /* move down */ }
                    (_, KeyCode::Enter) => { /* select */ }
                    (KeyModifiers::CONTROL, KeyCode::Char('c')) => return Ok(true),
                    _ => {}
                }
            }
        }
    }
    Ok(false)
}
```

### Mouse Events
```rust
use crossterm::event::{MouseEvent, MouseEventKind, MouseButton};

if let Event::Mouse(mouse) = event::read()? {
    match mouse.kind {
        MouseEventKind::Down(MouseButton::Left) => {
            // Clicked at (mouse.column, mouse.row)
        }
        MouseEventKind::ScrollUp => { /* scroll up */ }
        MouseEventKind::ScrollDown => { /* scroll down */ }
        _ => {}
    }
}
```

---

## 8. Feature Flags

| Flag | Purpose |
|------|---------|
| `crossterm` | Crossterm backend (default) |
| `termion` | Termion backend |
| `termwiz` | Termwiz backend |
| `all-widgets` | Enable all widgets |
| `widget-calendar` | Calendar widget |
| `macros` | Helper macros |

---

## Pre-Flight Checklist
- [ ] Is `ratatui::init()` called before drawing?
- [ ] Is `ratatui::restore()` called on exit?
- [ ] Are stateful widgets using `render_stateful_widget`?
- [ ] Is event handling checking `KeyEventKind::Press`?
- [ ] Are layouts using proper `Constraint` types?
- [ ] Is the app handling `Ctrl+C` for graceful exit?
