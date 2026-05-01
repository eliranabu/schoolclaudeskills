---
name: cloudflare-worker
description: >
  Cloudflare Workers, KV, D1, R2, Durable Objects, and Pages.
  Activate when building on the Cloudflare developer platform.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# Cloudflare Worker

## When to Activate
- Building Cloudflare Workers applications
- Setting up KV storage or D1 databases
- Implementing Durable Objects for coordination
- Deploying to Cloudflare Pages

## Core Patterns

- **Worker runtime**: V8 isolates at edge — no Node.js APIs; use Web standard APIs only
- **KV storage**: Eventually consistent key-value — good for config, sessions, rate limits; not for transactions
- **D1 database**: SQLite at the edge — ACID transactions; Drizzle ORM works natively with D1
- **R2 storage**: S3-compatible object storage — zero egress fees; perfect for user uploads
- **Durable Objects**: Single-instance stateful objects — coordination, real-time, game state
- **Queues**: Background job processing — decouple slow operations from request handling
- **Wrangler**: `wrangler dev` for local development; `wrangler deploy` to push to edge
- **Environment bindings**: `env.KV`, `env.DB`, `env.R2` — access in handler; type with `Env` interface
- **Scheduled workers**: `cron: '0 * * * *'` in wrangler.toml — runs on schedule at edge
- **Workers AI**: Run inference at edge — `env.AI.run('@cf/meta/llama-3-8b-instruct', {...})`

## Example Usage

```typescript
// Worker with KV, D1, and R2
export interface Env {
  KV: KVNamespace;
  DB: D1Database;
  STORAGE: R2Bucket;
}

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const url = new URL(request.url);

    // KV for session
    if (url.pathname === '/session') {
      const sessionId = crypto.randomUUID();
      await env.KV.put(`session:${sessionId}`, JSON.stringify({ userId: '123' }), {
        expirationTtl: 3600
      });
      return Response.json({ sessionId });
    }

    // D1 query
    if (url.pathname === '/users') {
      const { results } = await env.DB.prepare(
        'SELECT id, name FROM users WHERE active = 1 LIMIT 20'
      ).all();
      return Response.json(results);
    }

    // R2 upload
    if (request.method === 'PUT' && url.pathname.startsWith('/upload/')) {
      const key = url.pathname.slice(8);
      await env.STORAGE.put(key, request.body, {
        httpMetadata: { contentType: request.headers.get('content-type') ?? 'application/octet-stream' }
      });
      return Response.json({ key, url: `https://cdn.example.com/${key}` });
    }

    return new Response('Not found', { status: 404 });
  }
} satisfies ExportedHandler<Env>;
```

## Key Principles
1. Workers run in V8 isolates — no `fs`, `os`, or Node.js built-ins; use only Web APIs
2. KV is eventually consistent — don't use for critical data that needs immediate consistency
3. Durable Objects for anything requiring coordination across requests (counters, presence, locks)
4. R2 zero egress fees make it dramatically cheaper than S3 for public assets
5. `wrangler dev --remote` tests against real edge infrastructure — more accurate than local simulation
