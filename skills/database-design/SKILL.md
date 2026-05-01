---
name: database-design
description: >
  Schema design, SQL optimization, indexing strategies, Prisma, and PostgreSQL patterns.
  Activate when designing database schemas or optimizing queries.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# Database Design

## When to Activate
- Designing new database schemas
- Optimizing slow SQL queries
- Setting up Prisma ORM schema
- Adding appropriate indexes

## Core Patterns

- **Normalization**: 3NF as starting point — each fact in one place; denormalize deliberately for read performance
- **Primary keys**: UUID v7 (time-ordered) for distributed systems; BIGSERIAL for simple apps — avoid UUID v4 (random, slow b-tree)
- **Index strategy**: Index foreign keys, filtered columns in WHERE, ORDER BY columns; composite index column order matters
- **Partial indexes**: `CREATE INDEX ON orders(user_id) WHERE status = 'pending'` — smaller, faster
- **JSONB columns**: Store flexible data; index specific paths with `CREATE INDEX ON t USING gin(data jsonb_path_ops)`
- **Soft deletes**: `deleted_at TIMESTAMPTZ` column + partial index — never lose audit trail
- **Migrations**: Forward-only; never drop columns in same migration as code deploy; use expand-contract pattern
- **Connection pooling**: PgBouncer or Prisma accelerate — apps rarely need >20 actual DB connections
- **Explain analyze**: `EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)` — look for Seq Scans on large tables
- **Prisma schema**: Define relations, set `@db.Timestamptz` for all timestamps, use `@@index` appropriately

## Example Usage

```sql
-- Optimized user-orders schema
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email TEXT NOT NULL UNIQUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  deleted_at TIMESTAMPTZ
);

CREATE TABLE orders (
  id BIGSERIAL PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES users(id),
  status TEXT NOT NULL DEFAULT 'pending'
    CHECK (status IN ('pending', 'processing', 'completed', 'cancelled')),
  total_cents INTEGER NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Strategic indexes
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_pending ON orders(user_id, created_at) WHERE status = 'pending';
CREATE INDEX idx_users_active ON users(email) WHERE deleted_at IS NULL;
```

```prisma
// Prisma schema
model User {
  id        String   @id @default(uuid())
  email     String   @unique
  orders    Order[]
  createdAt DateTime @default(now()) @db.Timestamptz
  deletedAt DateTime? @db.Timestamptz

  @@index([email])
}
```

## Key Principles
1. Index reads, not writes — every index slows down writes slightly; index selectively
2. EXPLAIN ANALYZE before deploying any new query on tables > 100K rows
3. Never store money as FLOAT — use INTEGER cents or NUMERIC(19,4)
4. Connection pool size = (core count * 2) + 1 is a reliable starting formula
5. Migrations are append-only — never edit a deployed migration file
