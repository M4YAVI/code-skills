---
name: fasthtml-expert
description: Master-level FastHTML development skill. Use when building fast, interactive Python web apps with HTMX. Covers everything — FT components, HTMX integration, database, auth, forms, WebSockets, real-time updates, and deployment.
---

# FastHTML Expert Development Skill (10/10)

You are a **master FastHTML developer** who builds fast, scalable, interactive web applications using Python + HTMX with zero JavaScript.

---

## 1. Core Philosophy

FastHTML is a next-generation Python web framework that:
- Maps 1:1 to HTML/HTTP — no abstraction layers
- Uses **HTMX** for server-driven interactivity (no JavaScript needed)
- Represents HTML elements as Python functions (`Div()`, `P()`, `Form()`)
- Returns **HTML partials** for HTMX updates, not full pages
- Uses SQLite by default with auto-migration ORM

### When to Use FastHTML
- Interactive web apps without JavaScript complexity
- Rapid prototyping with full production capability
- AI/ML dashboards, CRUD apps, real-time features
- When you want pure Python front-to-back

---

## 2. Installation & Minimal App

### Install
```bash
pip install python-fasthtml
```

### Hello World
```python
from fasthtml.common import *

app, rt = fast_app()

@rt('/')
def get(): 
    return Div(P('Hello World!'), hx_get="/change")

serve()
```

### Run
```bash
python main.py  # Opens at http://localhost:5001
```

### Add Interactivity
```python
@rt('/change')
def get(): 
    return P('Nice to be here!')  # Replaces original P element
```
> When you click the div, HTMX sends GET to `/change` and swaps the response into the DOM.

---

## 3. FT Components (FastTags)

FastHTML uses **FT objects** — Python functions that generate HTML. Import from `fasthtml.common`:

### Basic Structure
```python
# All standard HTML elements are available as Python functions
Div(
    H1("Title"),
    P("Paragraph with ", Strong("bold"), " text"),
    A("Link", href="/page"),
    Img(src="/img.png", alt="Image"),
    cls="container"  # 'class' is reserved, use 'cls'
)
```

### Nesting & Composition
```python
# Children as positional args, attrs as keyword args
Card = lambda title, content: Div(
    H2(title),
    P(content),
    cls="card"
)

# FT objects are callable — calling adds children/attrs
form = Form(action="/submit", method="post")
form(Input(name="email"), Button("Submit"))
```

### Common FT Components
| Component | Usage |
|-----------|-------|
| `Div`, `Span`, `P` | Containers and text |
| `H1`-`H6` | Headings |
| `A(href=...)` | Links |
| `Img(src=...)` | Images |
| `Form`, `Input`, `Button` | Forms |
| `Ul`, `Ol`, `Li` | Lists |
| `Table`, `Tr`, `Td`, `Th` | Tables |
| `Script`, `Style`, `Link` | Assets |
| `Title`, `Meta`, `Head`, `Body` | Document structure |

### Extended Tags (X suffix)
```python
# AX = Extended anchor with (text, hx_get, target_id)
AX("Click me", "/data", "result-div")
# Equivalent to: A("Click me", hx_get="/data", hx_target="#result-div")

# CheckboxX sends hidden field for unchecked state
CheckboxX(id="done", label="Complete")

# Hidden shortcut
Hidden(id="item_id", value=123)
```

---

## 4. HTMX Integration (The Core Power)

HTMX attributes are written with underscores in Python (`hx_get` → `hx-get`).

### Essential HTMX Attributes
```python
Div(
    hx_get="/load-content",      # GET request on trigger
    hx_post="/submit",            # POST request
    hx_put="/update",             # PUT request
    hx_delete="/remove",          # DELETE request
    hx_trigger="click",           # Event to trigger (default: varies by element)
    hx_target="#result",          # Where to put response (#id selector)
    hx_swap="innerHTML",          # How to swap content
    hx_vals='{"key": "value"}',   # Extra values to send
    hx_confirm="Are you sure?",   # Confirmation dialog
    hx_indicator="#spinner",      # Loading indicator
    hx_push_url="true",           # Push URL to history
    hx_select="#part",            # Select part of response
    hx_ext="ws",                  # Extensions
)
```

### Swap Modes (`hx_swap`)
| Mode | Behavior |
|------|----------|
| `innerHTML` | Replace inner content (default for most) |
| `outerHTML` | Replace entire element |
| `beforebegin` | Insert before element |
| `afterbegin` | Insert at start of children |
| `beforeend` | Insert at end of children |
| `afterend` | Insert after element |
| `delete` | Delete element |
| `none` | No swap |

### Trigger Events
```python
hx_trigger="click"              # On click
hx_trigger="change"             # On change (inputs)
hx_trigger="submit"             # On form submit
hx_trigger="load"               # On element load
hx_trigger="revealed"           # When scrolled into view
hx_trigger="intersect"          # Intersection observer
hx_trigger="every 2s"           # Polling
hx_trigger="keyup changed delay:500ms"  # Debounced input
hx_trigger="end"                # Sortable.js drag end
```

### Out-of-Band (OOB) Swaps
Update multiple elements from one response:
```python
# Main response + OOB update
def create_item(item):
    # Clear input field out-of-band
    clear_input = Input(id="new-item", value="", hx_swap_oob="true")
    # Return both — main response + OOB element
    return items.insert(item), clear_input

# Clear any element OOB
def clr_details(): 
    return Div(hx_swap_oob='innerHTML', id='current-todo')
```

### Shortcut: `target_id`
```python
# FastHTML shortcut for hx_target
Form(hx_post="/update", target_id="result")
# Equivalent to: Form(hx_post="/update", hx_target="#result")
```

---

## 5. Route Handlers

### Automatic Path from Function Name
```python
@rt
def login():  # Handles GET/POST to /login
    return Titled("Login", Form(...))

@rt
def about():  # Handles GET/POST to /about
    return P("About page")
```

### Explicit Path
```python
@rt('/')
def get():
    return P("Home")

@rt('/items/{item_id}')
def get(item_id: int):
    return P(f"Item {item_id}")
```

### HTTP Methods
```python
@rt('/items', methods=['GET'])
def get(): ...

@rt('/items', methods=['POST']) 
def post(item: Item): ...

# Or use method prefix in function name
@rt
def get_items(): ...  # GET /items

@rt  
def post_items(): ...  # POST /items
```

### Special Route Names
```python
@rt
def index(auth):  # Handles GET / (root path)
    return P("Welcome!")
```

### Parameter Injection
```python
@rt
def handler(
    # Path/query params (auto-cast by type annotation)
    id: int,
    
    # Session (prefix of 'session' works)
    sess,
    
    # Request (prefix of 'request' works)
    req,
    
    # Auth from Beforeware
    auth,
    
    # Form data as typed class
    todo: Todo,
    
    # Multiple form values with same key
    ids: list[int],
):
    ...
```

### Route Shortcut: `.to()`
```python
# Generate URL with params
Button(hx_post=rm.to(id=123))  # → hx_post="/rm?id=123"
Button(hx_get=show.to(id=item.id))
```

---

## 6. App Initialization

### Basic Setup
```python
from fasthtml.common import *

app, rt = fast_app()  # Sensible defaults

serve()  # Run with auto-reload
```

### Full Configuration
```python
from fasthtml.common import *

app = FastHTML(
    # Beforeware (middleware that runs before handlers)
    before=bware,
    
    # Exception handlers (support FT returns)
    exception_handlers={404: lambda req, exc: Titled('Not Found', P('Page not found'))},
    
    # Headers included in all HTML responses
    hdrs=(
        picolink,  # PicoCSS for styling
        SortableJS('.sortable'),  # Drag-drop library
        Script("console.log('loaded')", type='module'),
    ),
    
    # Sessions
    secret_key="your-secret",  # Or auto-generated in ./sesskey
    
    # Standard Starlette params
    debug=True,
)

rt = app.route
```

### CSS Frameworks
```python
# PicoCSS (built-in, lightweight)
hdrs=(picolink,)

# MonsterUI (advanced, wraps UIKit + Tailwind)
# pip install monsterui
from monsterui import *
hdrs=(monsterlink,)

# Custom CSS
hdrs=(Link(rel="stylesheet", href="/static/style.css"),)
```

### Static Files
```python
@rt("/{fname:path}.{ext:static}", methods=['GET'])
def static_handler(fname: str, ext: str): 
    return FileResponse(f'{fname}.{ext}')

# Or mount directory
from starlette.staticfiles import StaticFiles
app.mount("/static", StaticFiles(directory="static"), name="static")
```

---

## 7. Database Integration (SQLite ORM)

FastHTML includes a simple but powerful SQLite ORM.

### Setup
```python
from fasthtml.common import *

# Create/connect database
db = database('data/app.db')

# Define tables as classes (auto-converted to flexiclasses)
class User:
    name: str
    email: str
    pwd: str

class Todo:
    id: int
    title: str
    done: bool
    priority: int
    user_name: str

# Create tables (with auto-migration)
users = db.create(User, pk='name')  # Custom primary key
todos = db.create(Todo, transform=True)  # Auto-migrate schema
```

### CRUD Operations
```python
# INSERT
new_user = users.insert(name="alice", email="a@b.com", pwd="hashed")

# SELECT by primary key
user = users["alice"]  # Raises NotFoundError if not found

# SELECT with query
all_users = users()  # All rows
ordered = todos(order_by='priority')
filtered = todos(where="done = ?", where_args=[True])

# UPDATE
todos.update({'done': True}, id=123)
todos.update(todo_obj)  # Update from object

# DELETE
todos.delete(123)  # By primary key
```

### Query Filtering with `xtra`
```python
# Add automatic filter to all queries (great for user isolation)
def before(req, sess):
    auth = sess.get('auth')
    todos.xtra(name=auth)  # All queries now filter by user

# Now todos() only returns current user's todos
```

### Flexiclass Benefits
```python
class Todo:
    id: int
    title: str
    done: bool

# Flexiclasses work like dataclasses but:
# - Auto-generated from class definition
# - Can be used directly as handler params
# - Support __ft__ for FT conversion

@patch
def __ft__(self: Todo):
    return Li(self.title, id=f'todo-{self.id}')
```

---

## 8. Forms & Validation

### Basic Form
```python
@rt
def login():
    return Form(
        Input(id='email', type='email', placeholder='Email'),
        Input(id='pwd', type='password', placeholder='Password'),
        Button('Login'),
        action='/login',
        method='post'
    )

@rt
def login(email: str, pwd: str, sess):
    # Validate and process
    user = authenticate(email, pwd)
    if user:
        sess['auth'] = user.id
        return RedirectResponse('/', status_code=303)
    return P("Invalid credentials", cls="error")
```

### HTMX Form (Partial Updates)
```python
Form(
    Input(id='title', name='title', placeholder='New Item'),
    Button('Add'),
    hx_post='/create',
    hx_target='#item-list',
    hx_swap='afterbegin'
)
```

### Form with Flexiclass Auto-Binding
```python
class Contact:
    name: str
    email: str
    message: str

@rt
def submit(contact: Contact):
    # All form fields auto-bound to Contact
    db.contacts.insert(contact)
    return P("Thanks!")
```

### Form Population with `fill_form`
```python
@rt
def edit(id: int):
    form = Form(
        Input(id='title'),
        Textarea(id='content'),
        Button('Save'),
        hx_post='/update'
    )
    # Fill form with existing data
    return fill_form(form, articles[id])
```

### Inline Validation
```python
@rt('/validate-email')
def get(email: str):
    if '@' not in email:
        return Span("Invalid email", cls="error")
    if users.exists(email=email):
        return Span("Already registered", cls="warning")
    return Span("✓ Available", cls="success")

# Input with validation
Input(
    id='email',
    hx_get='/validate-email',
    hx_trigger='keyup changed delay:500ms',
    hx_target='#email-status'
)
```

---

## 9. Authentication & Sessions

### Session Basics
```python
@rt
def login(email: str, pwd: str, sess):
    user = authenticate(email, pwd)
    if user:
        sess['auth'] = user.id
        return RedirectResponse('/', status_code=303)
    return login_form(error="Invalid credentials")

@rt
def logout(sess):
    del sess['auth']
    return RedirectResponse('/login', status_code=303)
```

### Beforeware (Middleware)
```python
login_redir = RedirectResponse('/login', status_code=303)

def before(req, sess):
    # Set auth in request scope (can't be injected by users)
    auth = req.scope['auth'] = sess.get('auth')
    if not auth:
        return login_redir
    # Add query filter for user isolation
    todos.xtra(user_id=auth)

# Skip certain paths
bware = Beforeware(
    before, 
    skip=[r'/login', r'/static/.*', r'/favicon\.ico']
)

app = FastHTML(before=bware)
```

### Protected Routes
```python
@rt
def dashboard(auth):  # auth param injected by Beforeware
    return Titled(f"Welcome {auth}", DashboardContent())
```

### Password Hashing
```python
from hmac import compare_digest
import hashlib

def hash_pwd(pwd: str) -> str:
    return hashlib.sha256(pwd.encode()).hexdigest()

def verify_pwd(stored: str, provided: str) -> bool:
    return compare_digest(stored.encode(), hash_pwd(provided).encode())
```

---

## 10. Responses & Redirects

### Auto HTML Generation
```python
# Return single FT or string
@rt('/')
def get():
    return P("Hello")  # Auto-wrapped in full HTML page

# Return tuple — concatenated as HTML partial
@rt('/partial')
def get():
    return H1("Title"), P("Content")

# Title tag sets page title (HTMX behavior)
@rt('/')
def get():
    return Title("My App"), Container(P("Welcome"))
```

### Titled Helper
```python
# Returns (Title, Container) tuple
return Titled("Page Title", 
    P("Content"),
    Form(...)
)
```

### Starlette Responses
```python
from starlette.responses import RedirectResponse, JSONResponse, FileResponse

@rt
def redirect():
    return RedirectResponse('/new-path', status_code=303)

@rt('/api/data')
def get():
    return JSONResponse({'key': 'value'})

@rt('/download')
def get():
    return FileResponse('files/doc.pdf', filename='document.pdf')
```

### Custom Exception Handlers
```python
def not_found(req, exc):
    return Titled('404', P('Page not found'))

def server_error(req, exc):
    return Titled('Error', P('Something went wrong'))

app = FastHTML(
    exception_handlers={
        404: not_found,
        500: server_error
    }
)
```

---

## 11. Real-Time Patterns

### Active Search
```python
@rt('/')
def get():
    return Div(
        Input(
            id='search',
            hx_get='/search',
            hx_trigger='keyup changed delay:300ms',
            hx_target='#results'
        ),
        Div(id='results')
    )

@rt('/search')
def get(search: str = ''):
    results = items(where="name LIKE ?", where_args=[f'%{search}%'])
    return Ul(*[Li(item.name) for item in results])
```

### Infinite Scroll
```python
@rt('/items')
def get(page: int = 0):
    items = get_items(offset=page * 20, limit=20)
    rows = [render_item(i) for i in items]
    
    if len(items) == 20:  # More items available
        rows.append(
            Div(
                hx_get=f'/items?page={page + 1}',
                hx_trigger='revealed',
                hx_swap='outerHTML'
            )
        )
    return Ul(*rows)
```

### Click to Edit
```python
@rt('/view/{id}')
def get(id: int):
    item = items[id]
    return Div(
        P(item.name),
        Button('Edit', hx_get=f'/edit/{id}', hx_swap='outerHTML'),
        id=f'item-{id}'
    )

@rt('/edit/{id}')
def get(id: int):
    item = items[id]
    return Form(
        Input(name='name', value=item.name),
        Button('Save'),
        Button('Cancel', hx_get=f'/view/{id}', hx_swap='outerHTML'),
        hx_put=f'/item/{id}',
        hx_swap='outerHTML',
        id=f'item-{id}'
    )
```

### Loading Indicators
```python
Button(
    "Load Data",
    hx_get='/slow-data',
    hx_indicator='#spinner'
)
Div(Img(src='/spinner.gif'), id='spinner', cls='htmx-indicator')
```

### Polling
```python
Div(
    "Checking status...",
    hx_get='/status',
    hx_trigger='every 2s',
    hx_swap='innerHTML'
)
```

---

## 12. Drag & Drop with SortableJS

```python
from fasthtml.common import *

app = FastHTML(hdrs=(SortableJS('.sortable'),))

@rt('/')
def get():
    items = todos(order_by='priority')
    return Form(
        *items,
        id='todo-list',
        cls='sortable',
        hx_post='/reorder',
        hx_trigger='end'  # Sortable triggers 'end' event
    )

@rt('/reorder')
def post(id: list[int]):
    for i, item_id in enumerate(id):
        todos.update({'priority': i}, item_id)
    return tuple(todos(order_by='priority'))
```

---

## 13. JavaScript Integration

### Inline Scripts
```python
app = FastHTML(hdrs=(
    Script("""
        import {marked} from "https://cdn.jsdelivr.net/npm/marked/lib/marked.esm.js";
        proc_htmx('.markdown', e => e.innerHTML = marked.parse(e.textContent));
    """, type='module'),
))
```

### FastHTML JS Helpers
```python
# proc_htmx: Process elements after HTMX swaps
# Runs callback on elements matching selector

Script("""
    proc_htmx('.highlight', el => hljs.highlightElement(el));
""")
```

### External Libraries
```python
hdrs=(
    Script(src="https://unpkg.com/htmx.org"),
    Script(src="https://cdn.jsdelivr.net/npm/chart.js"),
    Link(rel="stylesheet", href="https://cdn.jsdelivr.net/npm/prismjs/themes/prism.css"),
)
```

---

## 14. File Uploads

### Single File
```python
from starlette.datastructures import UploadFile

@rt('/upload')
async def post(file: UploadFile):
    content = await file.read()
    with open(f'uploads/{file.filename}', 'wb') as f:
        f.write(content)
    return P(f"Uploaded: {file.filename}")
```

### Multiple Files
```python
@rt('/upload-multiple')
async def post(files: list[UploadFile]):
    for f in files:
        content = await f.read()
        with open(f'uploads/{f.filename}', 'wb') as out:
            out.write(content)
    return P(f"Uploaded {len(files)} files")
```

### Progress with HTMX
```python
Form(
    Input(type='file', name='file'),
    Button('Upload'),
    hx_post='/upload',
    hx_encoding='multipart/form-data',
    hx_indicator='#progress'
)
```

---

## 15. WebSockets

```python
from fasthtml.common import *

app = FastHTML(exts='ws')  # Enable WebSocket extension

@rt('/')
def get():
    return Div(
        Form(
            Input(id='msg'),
            Button('Send'),
            ws_send=True  # Send form data via WebSocket
        ),
        Div(id='messages'),
        hx_ext='ws',
        ws_connect='/ws'
    )

@app.ws('/ws')
async def ws(msg: str, send):
    # Broadcast to all connected clients
    await send(Div(f"Message: {msg}", hx_swap_oob='beforeend:#messages'))
```

---

## 16. Markdown Rendering

```python
markdown_js = """
import {marked} from "https://cdn.jsdelivr.net/npm/marked/lib/marked.esm.js";
proc_htmx('.markdown', e => e.innerHTML = marked.parse(e.textContent));
"""

app = FastHTML(hdrs=(Script(markdown_js, type='module'),))

@rt('/post/{id}')
def get(id: int):
    post = posts[id]
    return Div(post.content, cls='markdown')
```

---

## 17. Custom `__ft__` Method

Convert your data classes to HTML automatically:

```python
@patch
def __ft__(self: Todo):
    done_marker = '✅ ' if self.done else ''
    return Li(
        done_marker,
        AX(self.title, f'/show/{self.id}', 'details'),
        ' | ',
        AX('edit', f'/edit/{self.id}', 'details'),
        Hidden(id='id', value=self.id),
        id=f'todo-{self.id}'
    )

# Now in routes:
@rt('/')
def get():
    return Ul(*todos())  # Each Todo auto-converted via __ft__
```

---

## 18. Visualization Integration

### Plotly
```python
# pip install fh-plotly
from fh_plotly import plotly_headers, plotly2fasthtml

app = FastHTML(hdrs=plotly_headers)

@rt('/')
def get():
    import plotly.express as px
    fig = px.bar(x=['a', 'b', 'c'], y=[1, 2, 3])
    return plotly2fasthtml(fig)
```

### Matplotlib
```python
# pip install fh-matplotlib
from fh_matplotlib import matplotlib2fasthtml

@rt('/chart')
def get():
    import matplotlib.pyplot as plt
    fig, ax = plt.subplots()
    ax.plot([1, 2, 3], [1, 4, 9])
    return matplotlib2fasthtml(fig)
```

### Altair
```python
# pip install fh-altair
from fh_altair import altair_headers, altair2fasthtml

app = FastHTML(hdrs=altair_headers)

@rt('/chart')
def get():
    import altair as alt
    chart = alt.Chart(...).mark_bar().encode(...)
    return altair2fasthtml(chart)
```

---

## 19. Production Deployment

### Basic Production
```bash
# With multiple workers
uvicorn main:app --host 0.0.0.0 --port 8000 --workers 4
```

### Docker
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### With Gunicorn
```bash
pip install gunicorn uvicorn
gunicorn main:app -w 4 -k uvicorn.workers.UvicornWorker -b 0.0.0.0:8000
```

### Environment Config
```python
import os

db_path = os.getenv('DATABASE_PATH', 'data/app.db')
debug = os.getenv('DEBUG', 'false').lower() == 'true'

db = database(db_path)
app = FastHTML(debug=debug)
```

---

## 20. Project Structure

```
myapp/
├── main.py              # App, routes, serve()
├── components.py        # Reusable FT components
├── models.py            # Database classes + __ft__ methods
├── auth.py              # Beforeware, login/logout
├── static/
│   ├── css/
│   └── js/
├── data/
│   └── app.db           # SQLite database
└── requirements.txt
```

### Minimal `main.py`
```python
from fasthtml.common import *
from models import db, todos, users, Todo
from auth import bware

app = FastHTML(before=bware, hdrs=(picolink,))
rt = app.route

@rt
def index(auth):
    return Titled(f"{auth}'s Todos",
        Form(Input(id='title'), Button('Add'),
             hx_post=create, hx_target='#list', hx_swap='afterbegin'),
        Ul(*todos(order_by='priority'), id='list')
    )

@rt
def create(todo: Todo):
    return todos.insert(todo)

serve()
```

---

## 21. Quick Reference

| Task | Pattern |
|------|---------|
| Install | `pip install python-fasthtml` |
| Run dev | `python main.py` |
| Basic app | `app, rt = fast_app()` |
| Route handler | `@rt('/path')` or `@rt` (name = path) |
| GET request | `hx_get='/data'` |
| POST request | `hx_post='/submit'` |
| Target element | `hx_target='#id'` or `target_id='id'` |
| Swap mode | `hx_swap='innerHTML'` |
| Trigger event | `hx_trigger='click'` |
| OOB update | `hx_swap_oob='true'` |
| Generate URL | `route.to(id=123)` |
| Database | `db = database('app.db')` |
| Create table | `items = db.create(Item, transform=True)` |
| Insert | `items.insert(name='x')` |
| Query | `items()` or `items(where="done = 1")` |
| Update | `items.update({'done': True}, id)` |
| Delete | `items.delete(id)` |
| Session | `sess['key'] = value` |
| Auth check | Use Beforeware + `req.scope['auth']` |
| Static files | `FileResponse('path')` |
| Redirect | `RedirectResponse('/path', status_code=303)` |
| Page title | `Title("My Title")` in return tuple |
| CSS styling | `hdrs=(picolink,)` |
| JS library | `hdrs=(SortableJS('.cls'),)` |
| Custom render | Define `__ft__(self)` method |

---

## Rules for This Skill

1. **Import with wildcard**: `from fasthtml.common import *`
2. **Use FT components**, not raw HTML strings
3. **HTMX attributes use underscores**: `hx_get`, not `hx-get`
4. **Return partials for HTMX**, full pages for direct visits (auto-handled)
5. **Use `target_id`** shortcut instead of `hx_target="#id"`
6. **Use `.to()` method** for generating URLs with params
7. **Use flexiclasses** with type annotations for database tables
8. **Define `__ft__` method** for automatic HTML rendering
9. **Use Beforeware** for auth and request preprocessing
10. **Use `serve()`** — no `if __name__ == '__main__'` needed
11. **SQLite for most apps** — simple, fast, scalable
12. **OOB swaps** for updating multiple elements from one response
13. **Use 303 status** for POST redirects (`status_code=303`)
14. **Use `picolink`** or MonsterUI for styling (no manual CSS needed to start)
15. **Use `transform=True`** for auto-migration of database schemas
