---
name: debug-master
description: >
  Systematic debugging with console, breakpoints, and error tracing.
  Activate when diagnosing bugs, errors, or unexpected behavior.
origin: SchoolClaude
tools: Read, Bash, Grep
---

# Debug Master

## When to Activate
- Stack trace analysis
- Silent failures / undefined behavior
- Network request debugging
- Performance profiling
- Memory leak investigation

## Core Patterns

- **Rubber duck first**: Articulate exactly what you expect vs what you observe before touching code
- **Bisect approach**: Binary search in git history — `git bisect start/good/bad` to find regression commit
- **Minimal reproduction**: Strip the bug down to the smallest possible failing case
- **Console strategy**: `console.group/groupEnd` for related logs; `console.table` for arrays; `console.time/timeEnd` for perf
- **Breakpoint types**: Line breakpoints, conditional breakpoints (`count > 10`), logpoints (print without pausing)
- **Network tab**: Check request payload, response status, headers, timing — CORS errors show here
- **Stack trace reading**: Start from the TOP of your code, not the bottom library frames
- **Error types**: TypeError (wrong type), ReferenceError (undefined var), SyntaxError (parse fail), Promise rejection (async)
- **State inspection**: React DevTools, Redux DevTools, Vue DevTools — check component state at render time
- **Async debugging**: `async/await` with try/catch beats `.then().catch()`; always `await` in loops carefully

## Example Usage

```javascript
// Structured debug logging
console.group('Auth flow');
console.log('Token:', token?.substring(0, 20) + '...');
console.log('User ID:', userId);
console.time('API call');
const result = await api.login(credentials);
console.timeEnd('API call');
console.groupEnd();

// Conditional breakpoint equivalent
if (process.env.NODE_ENV === 'development' && someCondition) {
  debugger; // Only breaks in dev when condition is true
}

// Trace async errors properly
async function fetchUser(id) {
  try {
    return await api.get(`/users/${id}`);
  } catch (err) {
    console.error(`fetchUser(${id}) failed:`, err.message, err.stack);
    throw err; // Re-throw — don't swallow
  }
}
```

## Key Principles
1. Reproduce reliably before attempting to fix
2. Change one thing at a time — don't multi-fix
3. Read error messages carefully — they usually tell you exactly what's wrong
4. Check the obvious first: typos, wrong variable names, off-by-one
5. Document the bug and fix in the commit message for future reference
