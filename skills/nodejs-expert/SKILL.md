---
name: nodejs-expert
description: >
  Node.js architecture, Express, streams, middleware, and graceful shutdown.
  Activate when building or optimizing Node.js backend services.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# Node.js Expert

## When to Activate
- Building Express or Fastify APIs
- Handling large file processing with streams
- Setting up graceful shutdown
- Optimizing Node.js performance

## Core Patterns

- **Event loop awareness**: Never block the event loop — CPU-intensive tasks go to worker_threads
- **Cluster mode**: `cluster.fork()` for each CPU core — or use PM2 cluster mode for zero-config
- **Graceful shutdown**: Handle SIGTERM — drain connections, close DB pool, stop server; 10s timeout
- **Middleware order**: Parse body → auth → rate limit → route → error handler — order is critical
- **Stream processing**: Use streams for large files — avoid loading entire file to memory
- **Worker threads**: CPU-bound tasks (image processing, compression) off main thread
- **Error propagation**: Async express middleware needs `next(err)` or async error boundary wrapper
- **Health endpoints**: `/health` (liveness) and `/ready` (readiness) — Kubernetes uses these
- **Rate limiting**: Per-IP with sliding window; per-user-token with token bucket
- **Structured startup**: Load config → connect DB → register middleware → start server; in that order

## Example Usage

```typescript
// Graceful shutdown
const server = app.listen(PORT);

process.on('SIGTERM', async () => {
  console.log('SIGTERM received, starting graceful shutdown');

  server.close(async () => {
    await db.$disconnect();
    console.log('Server closed');
    process.exit(0);
  });

  // Force exit after 10s
  setTimeout(() => {
    console.error('Forced shutdown after timeout');
    process.exit(1);
  }, 10_000);
});

// Async error handler wrapper
const asyncHandler = (fn: RequestHandler) =>
  (req: Request, res: Response, next: NextFunction) =>
    Promise.resolve(fn(req, res, next)).catch(next);

app.get('/users/:id', asyncHandler(async (req, res) => {
  const user = await db.user.findUniqueOrThrow({ where: { id: req.params.id } });
  res.json(user);
}));

// Stream-based file processing
app.post('/upload', (req, res) => {
  const writeStream = createWriteStream('/tmp/upload');
  req.pipe(writeStream);
  writeStream.on('finish', () => res.json({ ok: true }));
});
```

## Key Principles
1. The event loop is single-threaded — any sync operation > 10ms should be in worker_threads
2. Unhandled promise rejections crash Node — always handle or attach `process.on('unhandledRejection')`
3. Never use `req.body` without body-parser middleware — it will be undefined silently
4. Health checks must be fast and have no external dependencies — liveness probe must always pass
5. Environment variables must be validated at startup — fail fast rather than weird runtime errors
