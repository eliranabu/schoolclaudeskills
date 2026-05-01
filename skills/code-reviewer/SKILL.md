---
name: code-reviewer
description: >
  Automatic code review detecting duplicates, performance issues, and anti-patterns.
  Activate when asked to review, audit, or check code quality.
origin: SchoolClaude
tools: Read, Grep, Glob, Bash
---

# Code Reviewer

## When to Activate
- User asks to "review", "audit", or "check" code
- Pull request review is needed
- Code quality assessment before merge
- Refactoring candidates identification

## Core Patterns

- **Duplication detection**: Use Grep to find repeated logic blocks (>5 lines) across files
- **Complexity scoring**: Flag functions >20 lines or >3 nesting levels as refactor candidates
- **Naming conventions**: Check camelCase (JS), snake_case (Python), PascalCase (classes)
- **Dead code**: Find exported symbols never imported; find commented-out blocks >3 lines
- **Performance anti-patterns**: `Array.find` inside loops → O(n²); prefer Map/Set lookups
- **Error handling gaps**: Async functions without try/catch; Promises without `.catch()`
- **Magic numbers**: Numeric literals not assigned to named constants
- **God objects**: Classes with >10 methods or >500 lines — suggest splitting
- **Premature optimization**: YAGNI violations — code that solves problems not yet present
- **Security smells**: `eval()`, `innerHTML =`, unparameterized SQL strings, `console.log` with sensitive data

## Example Usage

```bash
# Review a specific file
grep -n "console\.log\|eval\|innerHTML" src/components/Login.tsx

# Find duplicated blocks
grep -rn "fetch\|axios" src/ | sort | uniq -d
```

**Review checklist output format:**
```
[CRITICAL] Login.tsx:45 — eval() usage, XSS risk
[WARN]     utils.js:120 — Array.find inside map loop (O(n²))
[INFO]     api.ts:88 — Magic number 3600 — extract as TOKEN_TTL_SECONDS
[DUPE]     auth.ts:12 ↔ session.ts:34 — identical token refresh logic
```

## Key Principles
1. Prioritize by severity: CRITICAL → WARN → INFO → DUPE
2. Always suggest the fix, not just the problem
3. Respect existing style — don't enforce a different style than the project uses
4. Focus on logical correctness before style
5. Check tests exist for every changed business logic path
