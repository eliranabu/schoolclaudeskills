---
name: python-async-expert
description: >
  asyncio, aiohttp, async/await patterns, and concurrent task management.
  Activate when building async Python applications or optimizing concurrent operations.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# Python Async Expert

## When to Activate
- Building async Python web scrapers or API clients
- Managing concurrent tasks with asyncio
- Optimizing I/O-bound Python applications
- Debugging async/await issues

## Core Patterns

- **Event loop**: Single thread; non-blocking I/O multiplexed — never block with `time.sleep()` in async code
- **async/await**: `async def` defines coroutine; `await` suspends without blocking thread; always `await` coroutines
- **asyncio.gather**: Run multiple coroutines concurrently — `await asyncio.gather(a(), b(), c())`
- **asyncio.TaskGroup**: Python 3.11+ structured concurrency — auto-cancels sibling tasks on error
- **Semaphore**: Rate-limit concurrent requests — `async with asyncio.Semaphore(10): await fetch(url)`
- **aiohttp**: Async HTTP client/server; `ClientSession` should be reused (one per application)
- **asyncio.Queue**: Producer-consumer pattern; bounded queue for backpressure
- **Timeouts**: `asyncio.wait_for(coro, timeout=5.0)` — always set timeouts on external calls
- **Sync code in thread**: `await asyncio.to_thread(blocking_func, arg)` — run sync code without blocking loop
- **Exception groups**: `asyncio.TaskGroup` raises `ExceptionGroup` — handle with `except*` syntax (Python 3.11+)

## Example Usage

```python
import asyncio
import aiohttp

# Concurrent API calls with rate limiting
async def fetch_all(urls: list[str], max_concurrent: int = 10) -> list[dict]:
    semaphore = asyncio.Semaphore(max_concurrent)

    async def fetch_one(session: aiohttp.ClientSession, url: str) -> dict:
        async with semaphore:
            async with session.get(url, timeout=aiohttp.ClientTimeout(total=10)) as resp:
                resp.raise_for_status()
                return await resp.json()

    async with aiohttp.ClientSession() as session:
        tasks = [fetch_one(session, url) for url in urls]
        results = await asyncio.gather(*tasks, return_exceptions=True)

    return [r for r in results if not isinstance(r, Exception)]

# Producer-consumer with Queue
async def pipeline():
    queue = asyncio.Queue(maxsize=100)

    async def producer():
        for item in data_source:
            await queue.put(item)
        await queue.put(None)  # Sentinel

    async def consumer():
        while True:
            item = await queue.get()
            if item is None: break
            await process(item)
            queue.task_done()

    await asyncio.gather(producer(), consumer())

# TaskGroup (Python 3.11+)
async def parallel_tasks():
    async with asyncio.TaskGroup() as tg:
        t1 = tg.create_task(task_a())
        t2 = tg.create_task(task_b())
    # Both tasks complete here; any exception propagates
    return t1.result(), t2.result()
```

## Key Principles
1. Never use `time.sleep()` in async code — use `await asyncio.sleep()` to yield control
2. Reuse `ClientSession` — creating one per request wastes connections; one per app is correct
3. Always set timeouts on network calls — async code hangs silently without them
4. `asyncio.gather` continues on error by default — use `return_exceptions=True` consciously
5. CPU-bound work blocks the event loop — use `ProcessPoolExecutor` or `asyncio.to_thread`
