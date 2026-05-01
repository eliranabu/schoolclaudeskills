---
name: vector-databases
description: >
  Pinecone, pgvector, Weaviate, semantic search, and embedding strategies.
  Activate when building semantic search, RAG, or recommendation systems.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# Vector Databases

## When to Activate
- Building semantic search systems
- Setting up RAG vector retrieval
- Choosing between vector DB options
- Optimizing embedding and retrieval performance

## Core Patterns

- **Embedding models**: `text-embedding-3-small` (OpenAI) or `BAAI/bge-small-en-v1.5` (free) — match embed model at index and query time
- **Dimensions**: Higher dimensions = better accuracy, slower search; 1536 (OpenAI) or 384 (BGE-small) are common
- **pgvector**: Best for existing PostgreSQL users; `vector(1536)` column; `ivfflat` or `hnsw` index
- **Pinecone**: Fully managed; serverless tier free; pods for high-volume production
- **Weaviate**: Schema-defined; hybrid search (vector + BM25); GraphQL API; strong metadata filtering
- **HNSW index**: Approximate nearest neighbor; fast; `ef_construction=200, m=16` are good defaults
- **Metadata filtering**: Always store original doc ID, source, date — enables pre/post-filter on results
- **Hybrid search**: Vector (semantic) + BM25 (keyword) combined with RRF — better than either alone
- **Batch upsert**: Never insert vectors one-at-a-time; batch of 100-500 per request
- **Cosine similarity**: Standard for text embeddings; L2 for image embeddings

## Example Usage

```python
# pgvector setup and query
import psycopg2
from pgvector.psycopg2 import register_vector

conn = psycopg2.connect(DATABASE_URL)
register_vector(conn)

# Create table
conn.execute("""
  CREATE TABLE documents (
    id BIGSERIAL PRIMARY KEY,
    content TEXT,
    metadata JSONB,
    embedding vector(1536)
  )
""")
conn.execute("CREATE INDEX ON documents USING hnsw (embedding vector_cosine_ops)")

# Query similar documents
def semantic_search(query_embedding, k=5):
    results = conn.execute("""
        SELECT id, content, metadata,
               1 - (embedding <=> %s::vector) AS similarity
        FROM documents
        WHERE metadata->>'source' = 'docs'
        ORDER BY embedding <=> %s::vector
        LIMIT %s
    """, (query_embedding, query_embedding, k))
    return results.fetchall()
```

```typescript
// Pinecone client
import { Pinecone } from '@pinecone-database/pinecone';

const pinecone = new Pinecone({ apiKey: process.env.PINECONE_API_KEY });
const index = pinecone.index('my-index');

// Upsert
await index.upsert([
  { id: 'doc-1', values: embedding, metadata: { text: 'content', source: 'docs' } }
]);

// Query
const results = await index.query({
  vector: queryEmbedding,
  topK: 5,
  filter: { source: 'docs' },
  includeMetadata: true
});
```

## Key Principles
1. Never mix embedding models in the same index — dimension mismatch or incompatible semantic space
2. Store source text in metadata — you need it to build context for LLM
3. HNSW is faster at query time; IVFFlat is faster to build — use HNSW for production
4. Re-embed content when switching models — can't compare across embedding model versions
5. pgvector is sufficient for < 1M vectors; use dedicated vector DB at larger scale
