---
name: sql-mastery
description: >
  Complex CTEs, window functions, query optimization, indexes, and EXPLAIN analysis.
  Activate when writing complex SQL queries or optimizing database performance.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# SQL Mastery

## When to Activate
- Writing complex analytical queries
- Optimizing slow SQL queries
- Understanding EXPLAIN ANALYZE output
- Using window functions and CTEs

## Core Patterns

- **CTEs**: `WITH cte AS (...)` — readable decomposition of complex queries; recursive CTEs for hierarchy
- **Window functions**: `RANK() OVER (PARTITION BY ... ORDER BY ...)` — analytics without GROUP BY collapsing
- **EXPLAIN ANALYZE**: Look for Seq Scans on large tables, high row estimates mismatch, nested loop on large sets
- **Index types**: B-tree (default, equality+range), GIN (array, JSONB, full-text), GiST (geometric, range types), BRIN (append-only time-series)
- **Partial indexes**: `WHERE condition` clause — smaller index for filtered queries
- **VACUUM ANALYZE**: Update statistics for query planner — run after bulk load
- **Lateral joins**: `CROSS JOIN LATERAL` — correlated subquery as a join; great for "top N per group"
- **FILTER clause**: `COUNT(*) FILTER (WHERE condition)` — conditional aggregation without CASE
- **Materialized CTE**: `WITH cte AS MATERIALIZED (...)` — force CTE evaluation once; PostgreSQL 12+
- **COPY for bulk**: `COPY table FROM '/file.csv' CSV` — 10-100× faster than INSERT for bulk load

## Example Usage

```sql
-- Window functions for ranking
SELECT
  user_id,
  order_date,
  total,
  ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY order_date DESC) AS rn,
  SUM(total) OVER (PARTITION BY user_id ORDER BY order_date) AS running_total,
  LAG(total) OVER (PARTITION BY user_id ORDER BY order_date) AS prev_order_total
FROM orders;

-- Top 3 products per category
SELECT * FROM (
  SELECT
    category,
    product_name,
    revenue,
    RANK() OVER (PARTITION BY category ORDER BY revenue DESC) AS category_rank
  FROM products
) ranked
WHERE category_rank <= 3;

-- Recursive CTE for org hierarchy
WITH RECURSIVE org AS (
  -- Base case: top-level managers
  SELECT id, name, manager_id, 1 AS depth
  FROM employees WHERE manager_id IS NULL

  UNION ALL

  -- Recursive: employees with their manager already in org
  SELECT e.id, e.name, e.manager_id, o.depth + 1
  FROM employees e
  JOIN org o ON e.manager_id = o.id
)
SELECT * FROM org ORDER BY depth, name;

-- Conditional aggregation with FILTER
SELECT
  date_trunc('month', order_date) AS month,
  COUNT(*) AS total_orders,
  COUNT(*) FILTER (WHERE status = 'completed') AS completed,
  SUM(total) FILTER (WHERE status = 'completed') AS revenue
FROM orders
GROUP BY 1 ORDER BY 1;
```

## Key Principles
1. CTEs are for readability; they don't always perform better — check with EXPLAIN if performance matters
2. Window functions are the right tool for running totals, ranks, and lead/lag analysis
3. `Seq Scan` on a small table is fine; on a million-row table without a predicate is a bug
4. ANALYZE after bulk loads — stale statistics cause query planner to choose wrong strategy
5. JOINs on unindexed columns are O(n×m) — always index foreign keys and join columns
