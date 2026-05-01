---
name: technical-writing
description: >
  API docs, tutorials, runbooks, changelogs, and OpenAPI documentation.
  Activate when writing technical documentation or API reference materials.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Technical Writing

## When to Activate
- Writing API reference documentation
- Creating developer tutorials
- Writing operational runbooks
- Documenting changelogs

## Core Patterns

- **Audience first**: Internal (knows the system), Developer (knows programming), User (knows the domain) — write for one
- **Documentation types**: Tutorial (learning), How-to (goal), Reference (information), Explanation (understanding)
- **Code examples**: Every concept needs a runnable example; examples must work on first copy-paste
- **Progressive disclosure**: Introduction → Quick Start → Full Reference — don't dump all info upfront
- **Active voice**: "The API returns" not "The response is returned" — direct and clear
- **OpenAPI spec**: Auto-generate docs from spec; Swagger UI or Redoc for rendering; examples in spec
- **Runbook structure**: Problem → Prerequisites → Steps (numbered) → Verification → Rollback — exactly this order
- **Changelog format**: `## [1.2.3] - 2025-05-01` with Added/Changed/Fixed/Removed/Security sections
- **API error docs**: Document every error code with: cause, what it means, how to fix
- **Screenshots/diagrams**: Architecture diagrams with Mermaid; sequence diagrams for complex flows

## Example Usage

```markdown
# API Reference: Create User

Creates a new user account and sends a verification email.

**POST** `/api/v1/users`

## Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `email` | string | Yes | Valid email address. Must be unique. |
| `name` | string | Yes | Display name. 2-100 characters. |
| `role` | string | No | `user` (default) or `admin` |

## Example Request

```bash
curl -X POST https://api.example.com/v1/users \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"email": "user@example.com", "name": "Jane Doe"}'
```

## Response

**201 Created**
```json
{
  "id": "user_01HKWZ...",
  "email": "user@example.com",
  "name": "Jane Doe",
  "createdAt": "2025-05-01T12:00:00Z"
}
```

## Errors

| Code | Meaning | Fix |
|------|---------|-----|
| `400` | Invalid request body | Check field types and required fields |
| `409` | Email already exists | Use a different email address |
| `422` | Validation failed | Check `errors` array in response for field details |
```

```markdown
# Runbook: Database Connection Pool Exhausted

**Symptoms**: API returns 503, logs show "Connection pool exhausted"

**Prerequisites**: kubectl access, DB monitoring access

**Steps**:
1. Check current connection count: `SELECT count(*) FROM pg_stat_activity`
2. Identify long-running queries: `SELECT pid, now()-query_start, query FROM pg_stat_activity WHERE state='active' ORDER BY 2 DESC LIMIT 10`
3. Kill offending queries: `SELECT pg_terminate_backend(pid) WHERE pid = <pid>`
4. Verify pool config: `kubectl get configmap api-config -o yaml | grep DB_POOL`

**Verification**: Connection count drops below limit in monitoring

**Rollback**: N/A — this is remediation, not deployment
```

## Key Principles
1. Good documentation is a feature — it reduces support burden and increases adoption
2. Test your own instructions in a clean environment before publishing
3. Keep code examples current — outdated examples damage trust more than no examples
4. Document errors as thoroughly as success paths — developers need help most when things fail
5. Version your documentation alongside your API — `/v1/` docs for `/v1/` API
