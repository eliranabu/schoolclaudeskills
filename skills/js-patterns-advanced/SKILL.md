---
name: js-patterns-advanced
description: >
  Design patterns, Proxy/Reflect, WeakMap, generators, and async patterns.
  Activate when building advanced JavaScript architectures or optimizing JS patterns.
origin: SchoolClaude
tools: Read, Write, Edit
---

# JS Patterns Advanced

## When to Activate
- Implementing design patterns (Observer, Factory, Proxy, etc.)
- Using WeakMap/WeakRef for memory-safe caching
- Building generator-based state machines
- Advanced async patterns beyond basic async/await

## Core Patterns

- **Proxy for validation**: `new Proxy(obj, { set(t,k,v) { validate(v); return Reflect.set(t,k,v); } })`
- **WeakMap for private data**: `const _private = new WeakMap(); class Foo { constructor() { _private.set(this, {}); } }`
- **Generator state machine**: `function* stateMachine()` with `yield` for each state transition
- **Observable pattern**: Custom `EventEmitter` with typed events; `subscribe/unsubscribe` with cleanup
- **Builder pattern**: Method chaining — `.setTitle('x').setBody('y').build()` — replaces large constructors
- **Strategy pattern**: Pass algorithm as function — replaces switch/if chains for behavior selection
- **Memoization**: `Map` keyed by stringified args; `WeakMap` keyed by object arg for GC safety
- **Async queue**: Process items one at a time with `await` inside loop; concurrency with `Promise.all` batching
- **Cancellable promises**: `AbortController` + `signal` passed to fetch; check `signal.aborted` in async code
- **Pipe/compose**: `const pipe = (...fns) => x => fns.reduce((v, f) => f(v), x)` — functional composition

## Example Usage

```javascript
// Reactive Proxy for state management
function createReactive(state, onChange) {
  return new Proxy(state, {
    set(target, key, value) {
      const old = target[key];
      const result = Reflect.set(target, key, value);
      if (old !== value) onChange(key, value, old);
      return result;
    }
  });
}

// Generator-based async task queue
async function* asyncQueue(tasks) {
  for (const task of tasks) {
    yield await task();
  }
}

// Typed EventEmitter
class TypedEmitter {
  #listeners = new Map();

  on(event, fn) {
    if (!this.#listeners.has(event)) this.#listeners.set(event, new Set());
    this.#listeners.get(event).add(fn);
    return () => this.off(event, fn); // Returns unsubscribe
  }

  emit(event, data) {
    this.#listeners.get(event)?.forEach(fn => fn(data));
  }

  off(event, fn) {
    this.#listeners.get(event)?.delete(fn);
  }
}

// Cancellable fetch
async function fetchWithCancel(url) {
  const controller = new AbortController();
  const promise = fetch(url, { signal: controller.signal });
  promise.cancel = () => controller.abort();
  return promise;
}
```

## Key Principles
1. Choose patterns based on the problem, not familiarity — don't over-engineer
2. WeakMap/WeakRef prevent memory leaks in long-running apps — prefer over Map for object keys
3. Generators make async state machines readable — use when the flow has multiple distinct states
4. Private class fields (`#field`) are now baseline — prefer over WeakMap for simple private state
5. Proxy is powerful but adds overhead — benchmark before using in hot paths
