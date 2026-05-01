---
name: api-design-patterns
description: >
  REST design, versioning, authentication, pagination, and OpenAPI spec patterns.
  Activate when designing or reviewing REST APIs or API documentation.
origin: SchoolClaude
tools: Read, Write, Edit
---

# API Design Patterns

## When to Activate
- Designing a new REST API
- Versioning an existing API
- Adding pagination to endpoints
- Writing OpenAPI/Swagger documentation

## Core Patterns

- **Resource naming**: Plural nouns (`/users`, `/orders`) not verbs; nested for relationships (`/users/:id/orders`)
- **HTTP methods**: GET=read, POST=create, PUT=replace, PATCH=update, DELETE=remove — use correctly
- **Status codes**: 200 OK, 201 Created, 204 No Content, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 422 Unprocessable, 429 Rate Limited, 500 Server Error
- **URL versioning**: `/api/v1/users` — simple, cacheable; header versioning (`Accept: application/vnd.api+json;version=1`) for purists
- **Cursor pagination**: `cursor` + `limit` — stable pagination for large/mutable datasets; avoid OFFSET
- **Envelope response**: `{ data: T, meta: { total, cursor }, errors: [] }` — consistent structure
- **HATEOAS links**: Include `_links` with `self`, `next`, `prev` — enables API discovery
- **Idempotency keys**: POST with `Idempotency-Key` header — safe to retry failed requests
- **Rate limiting headers**: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `Retry-After`
- **OpenAPI spec**: Document every endpoint — request/response schemas, auth, examples

## Example Usage

```yaml
# OpenAPI 3.1 endpoint definition
paths:
  /api/v1/users:
    get:
      summary: List users
      parameters:
        - name: cursor
          in: query
          schema: { type: string }
        - name: limit
          in: query
          schema: { type: integer, minimum: 1, maximum: 100, default: 20 }
      responses:
        '200':
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    type: array
                    items: { $ref: '#/components/schemas/User' }
                  meta:
                    type: object
                    properties:
                      nextCursor: { type: string, nullable: true }
                      total: { type: integer }
```

```typescript
// Consistent API response envelope
interface ApiResponse<T> {
  data: T;
  meta?: {
    total?: number;
    cursor?: string | null;
    page?: number;
  };
  errors?: Array<{ code: string; message: string; field?: string }>;
}
```

## Key Principles
1. Design for the consumer — make the common case easy, the edge case possible
2. Versioning from day one — v1 is cheaper than breaking changes
3. Cursor pagination over offset for anything that might grow or change during pagination
4. Idempotency on mutations — safe to retry on network failure
5. Error responses must be machine-parseable with stable codes, not just human messages
