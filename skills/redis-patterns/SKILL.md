---
name: redis-patterns
description: >
  Caching, pub/sub, rate limiting, queues, sorted sets, and Lua scripts.
  Activate when implementing Redis-based caching or data structure patterns.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Redis Patterns

## When to Activate
- Setting up application caching layer
- Implementing rate limiting with Redis
- Building job queues
- Real-time leaderboards with sorted sets

## Core Patterns

- **Cache aside**: App checks cache → on miss, load from DB → write to cache with TTL — standard pattern
- **Write through**: Write to cache AND DB simultaneously — no stale reads; more complex
- **TTL strategy**: API responses 60-300s; user sessions 1-24h; rate limit windows 60s; never cache permanent
- **Rate limiting**: Sliding window with `ZADD` + `ZREMRANGEBYSCORE` or token bucket with `DECR`+`EXPIRE`
- **Pub/Sub**: `PUBLISH channel message` / `SUBSCRIBE channel` — no persistence; use Streams for durable
- **Redis Streams**: `XADD` + `XREADGROUP` — persistent, consumer groups, acknowledgment — better than pub/sub
- **Sorted sets**: `ZADD`, `ZRANK`, `ZRANGE` by score — leaderboards, priority queues, rate limiting
- **Lua scripts**: Atomic multi-command operations; `EVAL` executes atomically in server
- **Pipeline**: Batch multiple commands — reduces round trips from N to 1
- **Keyspace design**: `entity:id:field` naming — `user:123:profile`, `rate:ip:1.2.3.4`

## Example Usage

```typescript
import { Redis } from 'ioredis';
const redis = new Redis(process.env.REDIS_URL);

// Cache aside pattern
async function getUserCached(userId: string) {
  const cacheKey = `user:${userId}`;
  const cached = await redis.get(cacheKey);
  if (cached) return JSON.parse(cached);

  const user = await db.user.findUnique({ where: { id: userId } });
  if (user) await redis.setex(cacheKey, 300, JSON.stringify(user)); // 5 min TTL
  return user;
}

// Sliding window rate limit
async function checkRateLimit(ip: string, limit = 100, windowSecs = 60) {
  const key = `rate:${ip}`;
  const now = Date.now();
  const windowStart = now - windowSecs * 1000;

  const [, , count] = await redis
    .pipeline()
    .zremrangebyscore(key, 0, windowStart)  // Remove old entries
    .zadd(key, now, `${now}-${Math.random()}`) // Add current request
    .zcard(key)                              // Count in window
    .expire(key, windowSecs)
    .exec();

  return (count as [null, number])[1] <= limit;
}

// Leaderboard with sorted set
async function updateScore(userId: string, points: number) {
  await redis.zadd('leaderboard:global', 'INCR', points, userId);
}

async function getTopPlayers(n = 10) {
  return redis.zrevrange('leaderboard:global', 0, n - 1, 'WITHSCORES');
}
```

## Key Principles
1. Redis is a cache with persistence options — not a primary database for important data
2. Set TTL on every key — unbounded key growth will fill memory silently
3. Lua scripts for atomic multi-step operations — use instead of WATCH/MULTI/EXEC for simplicity
4. Pipelines reduce round trips — batch reads especially for cache warming
5. Redis Cluster changes key routing — use `{}` hash tags to co-locate related keys on same shard
