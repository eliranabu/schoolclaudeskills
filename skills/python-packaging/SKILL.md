---
name: python-packaging
description: >
  Poetry, pip, pyproject.toml, virtual environments, and package publishing.
  Activate when setting up Python projects or publishing packages.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# Python Packaging

## When to Activate
- Setting up a new Python project with Poetry
- Publishing a package to PyPI
- Managing virtual environments
- Configuring pyproject.toml

## Core Patterns

- **Poetry workflow**: `poetry new project` → develop → `poetry add dep` → `poetry publish` — complete lifecycle
- **pyproject.toml**: Single config file replaces setup.py, setup.cfg, requirements.txt, tox.ini
- **Lock file**: `poetry.lock` pins exact versions — commit to repo for apps; don't commit for libraries
- **Dependency groups**: `[tool.poetry.group.dev.dependencies]` — separate dev from production
- **Virtual envs**: `python -m venv .venv` for simple; Poetry manages automatically; `VIRTUAL_ENV` in CI
- **uv**: Ultra-fast Python package manager (Rust-based) — `uv pip install`, `uv venv` — 10-100× faster than pip
- **Semantic versioning**: `MAJOR.MINOR.PATCH` — breaking change bumps MAJOR; new feature MINOR; fix PATCH
- **PyPI publishing**: `poetry build` → `poetry publish` — requires PyPI token in `POETRY_PYPI_TOKEN_PYPI`
- **Trusted publishing**: GitHub Actions OIDC publishing — no stored token needed; more secure
- **Optional dependencies**: `[project.optional-dependencies]` or `poetry add dep --optional` — extras syntax

## Example Usage

```toml
# pyproject.toml
[tool.poetry]
name = "my-package"
version = "0.1.0"
description = "A great package"
authors = ["Your Name <you@example.com>"]
readme = "README.md"
packages = [{include = "my_package", from = "src"}]

[tool.poetry.dependencies]
python = "^3.11"
httpx = "^0.27"
pydantic = "^2.0"

[tool.poetry.group.dev.dependencies]
pytest = "^8.0"
pytest-asyncio = "^0.24"
black = "^24.0"
ruff = "^0.4"
mypy = "^1.10"

[tool.ruff]
line-length = 88
target-version = "py311"

[tool.mypy]
strict = true
python_version = "3.11"

[tool.pytest.ini_options]
asyncio_mode = "auto"
testpaths = ["tests"]
```

```yaml
# GitHub Actions trusted publishing
- name: Publish to PyPI
  uses: pypa/gh-action-pypi-publish@release/v1
  # No token needed with trusted publishing via OIDC
```

## Key Principles
1. Use `uv` for new projects — it's dramatically faster than pip and handles venvs
2. Commit `poetry.lock` for applications; add it to `.gitignore` for libraries
3. `src/` layout prevents accidentally importing from project root — always use it
4. Bump version in pyproject.toml before publishing — never publish without version bump
5. Type-check with mypy in CI — published packages should have stubs or inline types
