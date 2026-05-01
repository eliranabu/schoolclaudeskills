---
name: python-testing
description: >
  pytest, fixtures, parametrize, mocking, coverage, and hypothesis testing.
  Activate when writing Python tests or setting up testing infrastructure.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# Python Testing

## When to Activate
- Writing pytest unit or integration tests
- Setting up test fixtures and factories
- Adding property-based testing with Hypothesis
- Measuring and improving test coverage

## Core Patterns

- **pytest fixtures**: `@pytest.fixture` with `scope=function/class/module/session`; `yield` for setup/teardown
- **conftest.py**: Shared fixtures available to entire directory — DB connections, test client, auth headers
- **parametrize**: `@pytest.mark.parametrize('input,expected', [(a,b),(c,d)])` — test multiple cases cleanly
- **Mock patterns**: `unittest.mock.MagicMock`, `AsyncMock` for async; `patch` as context manager or decorator
- **pytest-asyncio**: `@pytest.mark.asyncio` + `async def test_()` for async test functions
- **Hypothesis**: Property-based testing — `@given(st.integers())` finds edge cases automatically
- **Factory fixtures**: `factory_boy` or `polyfactory` for generating test data — avoid hardcoded test data
- **Coverage**: `pytest-cov` — `--cov=src --cov-report=html` — aim for 80%+; measure branch coverage
- **Test isolation**: Each test must leave no side effects; use transactions + rollback for DB tests
- **pytest-snapshot**: Snapshot testing for complex outputs — useful for API response structure

## Example Usage

```python
# conftest.py
import pytest
import asyncio
from httpx import AsyncClient
from sqlalchemy.ext.asyncio import AsyncSession, create_async_engine

@pytest.fixture(scope="session")
def event_loop():
    loop = asyncio.new_event_loop()
    yield loop
    loop.close()

@pytest.fixture
async def db_session():
    engine = create_async_engine("sqlite+aiosqlite:///:memory:")
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    async with AsyncSession(engine) as session:
        yield session
        await session.rollback()

@pytest.fixture
async def client(app):
    async with AsyncClient(app=app, base_url="http://test") as client:
        yield client

# Parametrized test
@pytest.mark.parametrize("email,valid", [
    ("user@example.com", True),
    ("invalid-email", False),
    ("user@", False),
    ("@domain.com", False),
])
def test_email_validation(email: str, valid: bool):
    result = validate_email(email)
    assert result == valid

# Property-based test with Hypothesis
from hypothesis import given, settings
from hypothesis import strategies as st

@given(
    name=st.text(min_size=1, max_size=100),
    age=st.integers(min_value=0, max_value=150)
)
def test_user_creation_never_crashes(name: str, age: int):
    user = User(name=name, age=age)
    assert user.name == name.strip() or True  # Just verify no exception

# Async test
@pytest.mark.asyncio
async def test_create_user(client, db_session):
    response = await client.post("/users", json={"name": "Alice", "email": "alice@test.com"})
    assert response.status_code == 201
    assert response.json()["name"] == "Alice"
```

## Key Principles
1. Fixtures > setup methods — pytest fixtures are more composable and explicit
2. `parametrize` eliminates copy-paste tests — one test, many cases
3. Hypothesis finds edge cases you didn't think of — run it on all parsing/validation functions
4. Mock at the boundary — mock external HTTP calls, never mock internal business logic
5. Fast tests enable TDD — keep unit tests under 100ms each; DB tests in a separate suite
