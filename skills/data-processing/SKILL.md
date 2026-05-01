---
name: data-processing
description: >
  pandas, polars, data pipelines, ETL, and chunked processing patterns.
  Activate when processing large datasets or building data transformation pipelines.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# Data Processing

## When to Activate
- Processing large CSV/JSON/Parquet datasets
- Building ETL pipelines
- Migrating from pandas to polars for performance
- Chunked processing of files that don't fit in memory

## Core Patterns

- **Polars over pandas**: 10-100× faster for large datasets; lazy evaluation; multi-threaded by default
- **Lazy evaluation**: `pl.scan_csv()` → chain operations → `.collect()` — optimized execution plan
- **Chunked reading**: `pd.read_csv(chunksize=10000)` for files > available RAM
- **Vectorized operations**: `df['col'] * 2` over `df.apply(lambda x: x * 2)` — 100× faster
- **Method chaining**: Chain `.filter().groupby().agg().sort()` — readable, avoids temp variables
- **Type optimization**: `int8` for 0-255 ranges; `category` for low-cardinality strings — 4-10× memory reduction
- **Parquet format**: Columnar storage; compression; faster than CSV for analytics queries
- **Delta Lake**: Versioned data lake — ACID transactions on Parquet files; time travel queries
- **DuckDB**: SQL analytics on Parquet/CSV files without loading to pandas — incredibly fast
- **Data validation**: `pandera` or `great_expectations` — validate schema and statistics at pipeline entry

## Example Usage

```python
# Polars lazy pipeline
import polars as pl

result = (
    pl.scan_csv("large_file.csv")
    .filter(pl.col("status") == "active")
    .filter(pl.col("amount") > 0)
    .with_columns([
        (pl.col("amount") * 1.2).alias("amount_with_tax"),
        pl.col("date").str.to_date().alias("date_parsed")
    ])
    .group_by("customer_id")
    .agg([
        pl.col("amount_with_tax").sum().alias("total_spend"),
        pl.col("date_parsed").max().alias("last_order")
    ])
    .sort("total_spend", descending=True)
    .collect()  # Execute here
)

# DuckDB for SQL on Parquet
import duckdb

result = duckdb.sql("""
    SELECT
        customer_id,
        SUM(amount) as total,
        COUNT(*) as orders
    FROM read_parquet('data/*.parquet')
    WHERE status = 'completed'
      AND date >= '2025-01-01'
    GROUP BY customer_id
    HAVING total > 1000
    ORDER BY total DESC
""").df()  # Returns pandas DataFrame

# Chunked pandas processing
def process_large_file(filepath: str) -> pd.DataFrame:
    chunks = []
    for chunk in pd.read_csv(filepath, chunksize=50_000):
        processed = chunk.pipe(clean_data).pipe(transform_data)
        chunks.append(processed)
    return pd.concat(chunks, ignore_index=True)
```

## Key Principles
1. Polars is the right choice for new Python data projects — pandas is legacy
2. Avoid `apply()` on large DataFrames — it's Python-speed, not C-speed; use vectorized ops
3. Save intermediates as Parquet not CSV — 5× smaller, 10× faster to read
4. Validate data at pipeline entry — garbage in = garbage out; fail early
5. Profile memory usage with `memory_profiler` before processing > 1GB files
