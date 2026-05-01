---
name: refactoring-pro
description: >
  Systematic refactoring, strangler fig pattern, and safe DB migrations.
  Activate when refactoring legacy code or migrating database schemas safely.
origin: SchoolClaude
tools: Read, Write, Edit, Grep
---

# Refactoring Pro

## When to Activate
- Refactoring large legacy codebases
- Migrating to new architecture without downtime
- Safe database schema migrations
- Extract method, class, service refactoring

## Core Patterns

- **Strangler Fig**: Build new system alongside old; route traffic gradually; decommission old when complete
- **Extract Method**: Pull logic into named function — improves readability AND enables reuse
- **Extract Class**: When class has >2 responsibilities, split into focused classes
- **Parallel change**: Add new param to function; update callers; remove old param — safe for breaking changes
- **Feature flags**: Ship refactored code behind flag; enable for % of users; rollback via flag if issues
- **Tests before refactor**: Add tests for current behavior BEFORE changing anything — refactoring safety net
- **Expand-contract migrations**: Add new column → populate → migrate readers → remove old column — 3 deploys
- **Move semantics**: Move function to class where it truly belongs — reduces coupling
- **Inline variable**: Replace obvious temp variable with its expression — reduces visual noise
- **Replace conditional with polymorphism**: Strategy pattern over `if/switch` on type discriminator

## Example Usage

```typescript
// Expand-Contract DB Migration (zero-downtime)
// PHASE 1: EXPAND — deploy adds new column
await db.query('ALTER TABLE users ADD COLUMN full_name TEXT');

// PHASE 2: DUAL WRITE — code writes both old and new columns
await db.query('UPDATE users SET full_name = first_name || ' ' || last_name');
// Application writes to BOTH columns simultaneously

// PHASE 3: MIGRATE READERS — switch reads to new column, run for 1 deployment
// All reads now use full_name; first_name/last_name still written

// PHASE 4: CONTRACT — remove old columns (next deployment)
await db.query('ALTER TABLE users DROP COLUMN first_name, DROP COLUMN last_name');

// Strangler Fig pattern
// router.ts
function getHandler(path: string, legacyApp: App, newApp: App) {
  const migratedRoutes = new Set(['/api/v2/users', '/api/v2/posts']);

  if (migratedRoutes.has(path) || featureFlag.isEnabled('new-api')) {
    return newApp;
  }
  return legacyApp;
}
```

```bash
# Safe refactoring workflow
1. Measure test coverage: nyc report
2. Add tests for code to refactor (character tests)
3. Make refactoring changes
4. Run tests: all must pass
5. Run linting/type checking
6. Measure coverage again: must be >= before
7. Code review before merge
```

## Key Principles
1. Never refactor and add features in the same commit — separate concerns, separate commits
2. Tests are your safety net — add them for current behavior before changing anything
3. Expand-contract is the only safe approach for DB column rename/remove in production
4. Strangler Fig lets you run old and new code in parallel — de-risks big architecture changes
5. Small, frequent refactors beat large rewrites — accumulate improvements over time
