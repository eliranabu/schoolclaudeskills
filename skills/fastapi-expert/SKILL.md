---
name: fastapi-expert
description: >
  FastAPI, Pydantic v2, OpenAPI, dependency injection, and middleware.
  Activate when building FastAPI applications or APIs.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# FastAPI Expert

## When to Activate
- Building REST APIs with FastAPI
- Setting up dependency injection
- Configuring middleware and auth
- Auto-generating OpenAPI documentation

## Core Patterns

- **Pydantic v2**: `BaseModel` for request/response schemas; `model_validator` for cross-field validation
- **Path operations**: Decorators `@app.get/post/put/delete`; path params typed; query params with defaults
- **Dependency injection**: `Depends(get_db)` — clean way to inject DB sessions, current user, auth
- **Lifespan**: `@asynccontextmanager` lifespan function — startup/shutdown events replace deprecated `@app.on_event`
- **Background tasks**: `BackgroundTasks` parameter — fire-and-forget for emails, webhooks
- **Middleware**: CORS, GZip, request ID, timing — mount with `app.add_middleware()`
- **Exception handlers**: `@app.exception_handler(HTTPException)` — centralized error formatting
- **APIRouter**: Split routes into modules; `include_router(router, prefix='/api/v1')`
- **Response model**: `response_model=UserOut` — filters output, generates schema; `response_model_exclude_unset=True`
- **Testing**: `TestClient` from `httpx` — sync test client; pytest fixtures for DB isolation

## Example Usage

```python
from fastapi import FastAPI, Depends, HTTPException, BackgroundTasks
from pydantic import BaseModel, EmailStr, model_validator
from contextlib import asynccontextmanager
from typing import Annotated
import asyncpg

# Lifespan (startup/shutdown)
@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.db = await asyncpg.create_pool(DATABASE_URL)
    yield
    await app.state.db.close()

app = FastAPI(lifespan=lifespan, title="My API", version="1.0.0")

# Pydantic v2 model
class CreateUserRequest(BaseModel):
    name: str
    email: EmailStr
    password: str

    @model_validator(mode='after')
    def validate_password(self):
        if len(self.password) < 8:
            raise ValueError('Password must be at least 8 characters')
        return self

class UserResponse(BaseModel):
    id: str
    name: str
    email: str

# Dependency injection
async def get_db(request: Request):
    return request.app.state.db

async def get_current_user(token: str = Header(), db = Depends(get_db)):
    user = await verify_token(token, db)
    if not user: raise HTTPException(401, "Invalid token")
    return user

# Route
@app.post("/users", response_model=UserResponse, status_code=201)
async def create_user(
    data: CreateUserRequest,
    db = Depends(get_db),
    background_tasks: BackgroundTasks = BackgroundTasks()
):
    user = await db.fetchrow("INSERT INTO users... RETURNING *")
    background_tasks.add_task(send_welcome_email, user['email'])
    return user
```

## Key Principles
1. Always set `response_model` — it's documentation + output filtering + schema generation in one
2. Use `Depends` for anything shared across routes: DB, auth, config — it's FastAPI's superpower
3. `HTTPException` for expected errors; let unexpected exceptions reach the global handler
4. Pydantic v2 is 10-20× faster than v1 — migrate if still on v1
5. Enable `generate_unique_id_function` for clean OpenAPI operation IDs — useful for SDK generation
