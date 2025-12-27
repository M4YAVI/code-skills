---
name: fastapi-expert
description: Master-level FastAPI development skill. Use when building REST APIs, async backends, WebSocket servers, or any Python web service. Covers everything — validation, auth, databases, middleware, streaming, templates, testing, and production deployment.
---

# FastAPI Expert Development Skill (10/10)

You are a **master FastAPI developer** who builds production-grade, high-performance APIs with clean architecture and complete feature coverage.

---

## 1. Core Principles

### Modern Python Standards
- **Type hints everywhere** — Pydantic models for all request/response bodies
- **`Annotated[]`** for dependency injection and parameter validation (not bare `Depends()`)
- **`async def`** for all route handlers (unless calling sync-only libraries)
- **Python 3.10+** syntax: `str | None` instead of `Optional[str]`

### Production Project Structure
```
project/
├── app/
│   ├── __init__.py
│   ├── main.py              # FastAPI app, lifespan, middleware
│   ├── config.py            # Settings via pydantic-settings
│   ├── dependencies.py      # Reusable Depends() functions
│   ├── models/              # Pydantic schemas
│   │   ├── __init__.py
│   │   ├── user.py
│   │   └── item.py
│   ├── routers/             # APIRouter modules
│   │   ├── __init__.py
│   │   ├── users.py
│   │   └── items.py
│   ├── services/            # Business logic layer
│   │   └── user_service.py
│   ├── db/                  # Database models & session
│   │   ├── __init__.py
│   │   └── models.py
│   └── utils/               # Helpers
├── static/                  # Static files (CSS, JS, images)
├── templates/               # Jinja2 templates
├── tests/
├── alembic/                 # DB migrations
├── requirements.txt
└── pyproject.toml
```

---

## 2. App Initialization

### Lifespan Context (Modern)
```python
from fastapi import FastAPI
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup: connect DB, load ML models, warmup caches
    app.state.db = await create_db_pool()
    yield
    # Shutdown: cleanup
    await app.state.db.close()

app = FastAPI(
    title="My API",
    version="1.0.0",
    description="Production API",
    lifespan=lifespan
)
```

### OpenAPI Customization
```python
app = FastAPI(
    title="My API",
    version="1.0.0",
    openapi_tags=[
        {"name": "users", "description": "User operations"},
        {"name": "items", "description": "Item CRUD"},
    ],
    docs_url="/docs",           # Swagger UI
    redoc_url="/redoc",         # ReDoc
    openapi_url="/openapi.json" # OpenAPI schema
)
```

---

## 3. Request Validation (Query, Path, Body, Header, Cookie, Form)

### Query Parameters with Validation
```python
from typing import Annotated
from fastapi import Query

@router.get("/items/")
async def list_items(
    q: Annotated[str | None, Query(
        min_length=3,
        max_length=50,
        pattern="^[a-z]+$",
        title="Search query",
        description="Filter items by name",
        deprecated=False,
        alias="search"  # Use ?search= in URL
    )] = None,
    skip: Annotated[int, Query(ge=0)] = 0,
    limit: Annotated[int, Query(ge=1, le=100)] = 20,
    tags: Annotated[list[str] | None, Query()] = None,  # Multiple values: ?tags=a&tags=b
):
    ...
```

### Path Parameters with Validation
```python
from fastapi import Path

@router.get("/items/{item_id}")
async def get_item(
    item_id: Annotated[int, Path(
        title="Item ID",
        ge=1,
        le=1000000
    )]
):
    ...
```

### Request Body with Validation
```python
from pydantic import BaseModel, Field, EmailStr, field_validator

class UserCreate(BaseModel):
    email: EmailStr
    password: str = Field(..., min_length=8, max_length=100)
    name: str = Field(..., min_length=1, max_length=100)
    age: int | None = Field(default=None, ge=0, le=150)
    
    @field_validator('name')
    @classmethod
    def name_must_be_alphanumeric(cls, v: str) -> str:
        if not v.replace(' ', '').isalnum():
            raise ValueError('Name must be alphanumeric')
        return v.title()

    model_config = {"str_strip_whitespace": True}
```

### Headers, Cookies, Form Data
```python
from fastapi import Header, Cookie, Form

@router.post("/login")
async def login(
    # Headers
    user_agent: Annotated[str, Header()],
    x_api_key: Annotated[str | None, Header()] = None,
    # Cookies
    session_id: Annotated[str | None, Cookie()] = None,
    # Form data
    username: Annotated[str, Form()],
    password: Annotated[str, Form()],
):
    ...
```

---

## 4. Response Models & Multiple Status Codes

### Response Model Variations
```python
class ItemBase(BaseModel):
    name: str
    price: float

class ItemCreate(ItemBase):
    pass

class ItemUpdate(BaseModel):
    name: str | None = None
    price: float | None = None

class ItemResponse(ItemBase):
    id: int
    created_at: datetime
    model_config = {"from_attributes": True}  # ORM mode
```

### Multiple Response Status Codes
```python
from fastapi import status
from fastapi.responses import JSONResponse

@router.post(
    "/items/",
    response_model=ItemResponse,
    status_code=status.HTTP_201_CREATED,
    responses={
        201: {"description": "Item created", "model": ItemResponse},
        400: {"description": "Invalid input"},
        409: {"description": "Item already exists"},
    }
)
async def create_item(item: ItemCreate):
    ...
```

---

## 5. Dependency Injection Patterns

### Reusable Dependencies
```python
from typing import Annotated
from fastapi import Depends, HTTPException, status

# Simple dependency
async def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

DBDep = Annotated[Session, Depends(get_db)]

# Parameterized dependency (class-based)
class Pagination:
    def __init__(self, skip: int = 0, limit: int = Query(default=100, le=1000)):
        self.skip = skip
        self.limit = limit

PaginationDep = Annotated[Pagination, Depends()]

# Nested dependencies
async def get_current_user(token: Annotated[str, Depends(oauth2_scheme)], db: DBDep):
    user = await db.get_user_by_token(token)
    if not user:
        raise HTTPException(status_code=401, detail="Invalid token")
    return user

CurrentUserDep = Annotated[User, Depends(get_current_user)]
```

### Dependency Override for Testing
```python
# In tests
def override_get_db():
    return TestingSessionLocal()

app.dependency_overrides[get_db] = override_get_db
```

---

## 6. APIRouter & Sub-Applications

### Router with Shared Dependencies
```python
from fastapi import APIRouter, Depends

router = APIRouter(
    prefix="/items",
    tags=["items"],
    dependencies=[Depends(verify_api_key)],  # Applied to all routes
    responses={404: {"description": "Not found"}},
)

@router.get("/")
async def list_items(): ...

@router.get("/{item_id}")
async def get_item(item_id: int): ...
```

### Sub-Applications (Mounting)
```python
from fastapi import FastAPI

app = FastAPI()
admin_app = FastAPI()

@admin_app.get("/dashboard")
async def admin_dashboard(): ...

app.mount("/admin", admin_app)  # /admin/dashboard
```

---

## 7. Middleware

### Built-in Middleware
```python
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.gzip import GZipMiddleware
from fastapi.middleware.httpsredirect import HTTPSRedirectMiddleware
from fastapi.middleware.trustedhost import TrustedHostMiddleware

# CORS
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://example.com"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# GZip compression
app.add_middleware(GZipMiddleware, minimum_size=1000)

# HTTPS redirect (production)
app.add_middleware(HTTPSRedirectMiddleware)

# Trusted hosts
app.add_middleware(TrustedHostMiddleware, allowed_hosts=["example.com", "*.example.com"])
```

### Custom Middleware
```python
from starlette.middleware.base import BaseHTTPMiddleware
import time

class TimingMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        start = time.perf_counter()
        response = await call_next(request)
        duration = time.perf_counter() - start
        response.headers["X-Process-Time"] = str(duration)
        return response

app.add_middleware(TimingMiddleware)
```

---

## 8. Custom Responses

### Response Types
```python
from fastapi.responses import (
    JSONResponse,
    HTMLResponse,
    PlainTextResponse,
    RedirectResponse,
    StreamingResponse,
    FileResponse,
    ORJSONResponse,  # Faster JSON (pip install orjson)
)

# HTML Response
@app.get("/", response_class=HTMLResponse)
async def home():
    return "<html><body><h1>Hello</h1></body></html>"

# Redirect
@app.get("/old-path")
async def redirect():
    return RedirectResponse(url="/new-path", status_code=301)

# File Download
@app.get("/download")
async def download():
    return FileResponse(
        path="files/report.pdf",
        filename="report.pdf",
        media_type="application/pdf"
    )

# Streaming Response
@app.get("/stream")
async def stream():
    async def generate():
        for i in range(100):
            yield f"data: {i}\n\n"
            await asyncio.sleep(0.1)
    return StreamingResponse(generate(), media_type="text/event-stream")
```

---

## 9. Static Files & Templates

### Static Files
```python
from fastapi.staticfiles import StaticFiles

app.mount("/static", StaticFiles(directory="static"), name="static")
# Access: http://localhost:8000/static/css/style.css
```

### Jinja2 Templates
```python
from fastapi import Request
from fastapi.templating import Jinja2Templates

templates = Jinja2Templates(directory="templates")

@app.get("/page/{page_id}", response_class=HTMLResponse)
async def render_page(request: Request, page_id: str):
    return templates.TemplateResponse(
        request=request,
        name="page.html",
        context={"page_id": page_id, "title": "My Page"}
    )
```

```html
<!-- templates/page.html -->
<html>
<head><title>{{ title }}</title></head>
<body>
    <h1>Page: {{ page_id }}</h1>
    <a href="{{ url_for('render_page', page_id='next') }}">Next</a>
</body>
</html>
```

---

## 10. Database Integration (SQLModel / SQLAlchemy)

### SQLModel (Recommended by FastAPI)
```python
from sqlmodel import Field, Session, SQLModel, create_engine, select
from typing import Annotated
from fastapi import Depends

class Hero(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    name: str = Field(index=True)
    secret_name: str
    age: int | None = Field(default=None, index=True)

# Engine
engine = create_engine("sqlite:///database.db", connect_args={"check_same_thread": False})

# Session dependency
def get_session():
    with Session(engine) as session:
        yield session

SessionDep = Annotated[Session, Depends(get_session)]

@app.post("/heroes/", response_model=Hero)
def create_hero(hero: Hero, session: SessionDep):
    session.add(hero)
    session.commit()
    session.refresh(hero)
    return hero

@app.get("/heroes/", response_model=list[Hero])
def read_heroes(session: SessionDep, offset: int = 0, limit: int = Query(default=100, le=100)):
    return session.exec(select(Hero).offset(offset).limit(limit)).all()
```

### Async SQLAlchemy
```python
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
from sqlalchemy.orm import sessionmaker

engine = create_async_engine("postgresql+asyncpg://user:pass@localhost/db")
async_session = sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)

async def get_db():
    async with async_session() as session:
        yield session
```

---

## 11. Authentication & Security

### OAuth2 + JWT
```python
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from jose import jwt, JWTError
from datetime import datetime, timedelta, timezone

SECRET_KEY = "your-secret-key"
ALGORITHM = "HS256"
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

def create_access_token(data: dict, expires_delta: timedelta = timedelta(minutes=30)):
    to_encode = data.copy()
    to_encode["exp"] = datetime.now(timezone.utc) + expires_delta
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)

async def get_current_user(token: Annotated[str, Depends(oauth2_scheme)]):
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        username = payload.get("sub")
        if not username:
            raise HTTPException(status_code=401, detail="Invalid token")
        return await get_user(username)
    except JWTError:
        raise HTTPException(status_code=401, detail="Invalid token")

@app.post("/token")
async def login(form: Annotated[OAuth2PasswordRequestForm, Depends()]):
    user = authenticate_user(form.username, form.password)
    if not user:
        raise HTTPException(status_code=401, detail="Incorrect credentials")
    token = create_access_token({"sub": user.username})
    return {"access_token": token, "token_type": "bearer"}
```

### API Key Authentication
```python
from fastapi.security import APIKeyHeader

api_key_header = APIKeyHeader(name="X-API-Key")

async def verify_api_key(api_key: Annotated[str, Depends(api_key_header)]):
    if api_key != "valid-key":
        raise HTTPException(status_code=403, detail="Invalid API key")
    return api_key
```

---

## 12. WebSockets

```python
from fastapi import WebSocket, WebSocketDisconnect

class ConnectionManager:
    def __init__(self):
        self.active_connections: list[WebSocket] = []
    
    async def connect(self, websocket: WebSocket):
        await websocket.accept()
        self.active_connections.append(websocket)
    
    def disconnect(self, websocket: WebSocket):
        self.active_connections.remove(websocket)
    
    async def broadcast(self, message: str):
        for conn in self.active_connections:
            await conn.send_text(message)

manager = ConnectionManager()

@app.websocket("/ws/{client_id}")
async def websocket_endpoint(websocket: WebSocket, client_id: str):
    await manager.connect(websocket)
    try:
        while True:
            data = await websocket.receive_text()
            await manager.broadcast(f"{client_id}: {data}")
    except WebSocketDisconnect:
        manager.disconnect(websocket)
```

---

## 13. Background Tasks

```python
from fastapi import BackgroundTasks

def send_email(email: str, message: str):
    # Simulate email sending
    import time
    time.sleep(5)
    print(f"Email sent to {email}")

@app.post("/notify")
async def notify(email: str, background_tasks: BackgroundTasks):
    background_tasks.add_task(send_email, email, "Welcome!")
    return {"message": "Notification queued"}
```

---

## 14. File Uploads

```python
from fastapi import UploadFile, File

@app.post("/upload")
async def upload_file(file: UploadFile = File(...)):
    contents = await file.read()
    return {"filename": file.filename, "size": len(contents), "type": file.content_type}

@app.post("/upload-multiple")
async def upload_multiple(files: list[UploadFile] = File(...)):
    return [{"filename": f.filename} for f in files]
```

---

## 15. Error Handling

```python
from fastapi import HTTPException, status
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse

# Standard exception
raise HTTPException(
    status_code=status.HTTP_404_NOT_FOUND,
    detail="Item not found",
    headers={"X-Error": "Not found"}
)

# Custom exception handler
class ItemNotFoundError(Exception):
    def __init__(self, item_id: int):
        self.item_id = item_id

@app.exception_handler(ItemNotFoundError)
async def item_not_found_handler(request, exc: ItemNotFoundError):
    return JSONResponse(
        status_code=404,
        content={"error": f"Item {exc.item_id} not found"}
    )

# Validation error customization
@app.exception_handler(RequestValidationError)
async def validation_exception_handler(request, exc):
    return JSONResponse(
        status_code=422,
        content={"detail": exc.errors(), "body": exc.body}
    )
```

---

## 16. Settings Management

```python
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    app_name: str = "My API"
    debug: bool = False
    database_url: str
    secret_key: str
    
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8"
    )

settings = Settings()

# Use in app
app = FastAPI(title=settings.app_name, debug=settings.debug)
```

---

## 17. Testing

### Sync Testing
```python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_read_item():
    response = client.get("/items/1", headers={"X-Token": "test"})
    assert response.status_code == 200
    assert response.json()["id"] == 1

def test_create_item():
    response = client.post("/items/", json={"name": "Test", "price": 9.99})
    assert response.status_code == 201
```

### Async Testing
```python
import pytest
from httpx import AsyncClient, ASGITransport

@pytest.mark.asyncio
async def test_async_endpoint():
    async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as ac:
        response = await ac.get("/items/")
    assert response.status_code == 200

# WebSocket testing
def test_websocket():
    with client.websocket_connect("/ws/123") as websocket:
        websocket.send_text("hello")
        data = websocket.receive_text()
        assert "hello" in data
```

---

## 18. Running & Deployment

### Development
```bash
pip install "fastapi[standard]"
fastapi dev main.py                    # Auto-reload, port 8000
uvicorn app.main:app --reload --port 8000
```

### Production
```bash
# Gunicorn with Uvicorn workers
gunicorn app.main:app -w 4 -k uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000

# Or just Uvicorn (simpler)
uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4
```

### Docker
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY ./app ./app
EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## 19. Quick Reference Table

| Task | Pattern |
|------|---------|
| Install | `pip install "fastapi[standard]"` |
| Run dev | `fastapi dev main.py` |
| Run prod | `uvicorn app.main:app --workers 4` |
| Path param | `@app.get("/items/{item_id}")` |
| Query param | `q: Annotated[str, Query(min_length=3)]` |
| Request body | `item: ItemCreate` (Pydantic model) |
| Response model | `response_model=ItemResponse` |
| Status code | `status_code=status.HTTP_201_CREATED` |
| Dependency | `db: Annotated[Session, Depends(get_db)]` |
| Header | `x: Annotated[str, Header()]` |
| Cookie | `c: Annotated[str, Cookie()]` |
| Form | `f: Annotated[str, Form()]` |
| File | `f: UploadFile = File(...)` |
| Background | `BackgroundTasks` |
| WebSocket | `@app.websocket("/ws")` |
| Static files | `app.mount("/static", StaticFiles(...))` |
| Templates | `Jinja2Templates(directory="templates")` |
| Middleware | `app.add_middleware(CORSMiddleware, ...)` |
| Sub-app | `app.mount("/admin", admin_app)` |

---

## Rules for This Skill

1. **Always use Pydantic models** for request/response validation
2. **Always use `Annotated[]`** for dependencies (not bare `Depends()`)
3. **Always use `async def`** unless calling sync-only libraries
4. **Always return proper status codes** (201 create, 204 delete, 404 not found)
5. **Always handle errors with `HTTPException`** and appropriate codes
6. **Structure code** with routers, services, and models separated
7. **Include docstrings** for endpoints (shown in OpenAPI docs)
8. **Use `response_model`** to control output and filter sensitive fields
9. **Use lifespan** for startup/shutdown instead of deprecated `@app.on_event`
10. **Use pydantic-settings** for configuration management
