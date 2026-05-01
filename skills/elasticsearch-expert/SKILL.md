---
name: elasticsearch-expert
description: >
  Indexing, full-text search, aggregations, mappings, and analyzers.
  Activate when building Elasticsearch-powered search or analytics.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Elasticsearch Expert

## When to Activate
- Building full-text search functionality
- Designing Elasticsearch index mappings
- Creating analytics aggregations
- Optimizing search relevance scoring

## Core Patterns

- **Index mapping**: Define field types explicitly — `text` (analyzed), `keyword` (exact), `date`, `integer`, `nested`
- **Analyzers**: Standard (default), custom (language-specific tokenizers + filters), n-gram for autocomplete
- **Multi-field**: `"name": { "type": "text", "fields": { "keyword": { "type": "keyword" } } }` — search and sort
- **Relevance tuning**: `boost` per field; `function_score` for business rules; `dis_max` for multi-field search
- **Pagination**: `search_after` for deep pagination (not `from`+`size` > 10000); PIT for consistent deep scroll
- **Aggregations**: Terms (cardinality), Range, Date histogram, Nested — analytics without separate DB
- **Index lifecycle**: ILM policies — hot (write), warm (search), cold (read-only), delete — for time-series
- **Aliases**: Index aliases enable zero-downtime reindex — point alias at new index, swap atomically
- **Bulk API**: Never index one document at a time — batch in groups of 500-5000
- **Hebrew search**: Custom analyzer with `hebrew` filter or `icu_analyzer` — proper tokenization for RTL

## Example Usage

```json
// Index mapping with custom analyzer
PUT /products
{
  "settings": {
    "analysis": {
      "analyzer": {
        "search_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase", "asciifolding", "stop"]
        },
        "autocomplete_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase", "edge_ngram_filter"]
        }
      },
      "filter": {
        "edge_ngram_filter": {
          "type": "edge_ngram",
          "min_gram": 2, "max_gram": 20
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "title": {
        "type": "text",
        "analyzer": "autocomplete_analyzer",
        "search_analyzer": "search_analyzer",
        "fields": { "keyword": { "type": "keyword" } }
      },
      "price": { "type": "float" },
      "category": { "type": "keyword" },
      "created_at": { "type": "date" }
    }
  }
}
```

```json
// Multi-field search with relevance boost
GET /products/_search
{
  "query": {
    "multi_match": {
      "query": "running shoes",
      "fields": ["title^3", "description^1", "category^2"],
      "type": "best_fields",
      "fuzziness": "AUTO"
    }
  },
  "aggs": {
    "by_category": { "terms": { "field": "category", "size": 10 } },
    "price_range": { "histogram": { "field": "price", "interval": 50 } }
  }
}
```

## Key Principles
1. Define mappings before indexing data — changing field types later requires full reindex
2. Use aliases for all production indices — zero-downtime reindex becomes trivial
3. `search_after` for pagination over 10,000 results — `from`+`size` degrades severely at depth
4. Aggregations on `keyword` fields, not `text` — text fields are analyzed and can't aggregate exactly
5. Monitor index shard sizes — aim for 20-50GB per shard; too small = overhead; too large = slow recovery
