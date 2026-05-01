---
name: env-management
description: >
  .env files, secrets management, and 12-factor app configuration patterns.
  Activate when handling environment variables, secrets, or deployment config.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# Environment Management

## When to Activate
- Setting up .env files for a project
- Migrating hardcoded values to environment variables
- Securing secrets in CI/CD pipelines
- Validating environment configuration at startup

## Core Patterns

- **12-factor config**: All config from environment — never hardcode URLs, keys, or credentials
- **Env file hierarchy**: `.env` (local defaults) → `.env.local` (personal overrides, gitignored) → `.env.production` (CI-injected)
- **Type-safe env**: Parse and validate env vars at startup with Zod or envalid — fail fast, not silently
- **Secret rotation**: Never log secrets; rotate on suspected exposure; use short-lived tokens
- **.gitignore discipline**: `.env`, `.env.local`, `.env.*.local` MUST be in .gitignore before first commit
- **Placeholder files**: Commit `.env.example` with all keys but no values — documents what's needed
- **CI/CD injection**: Secrets go into GitHub Secrets / Vault / AWS SSM — never in code or committed files
- **Namespace prefixes**: `NEXT_PUBLIC_` (Next.js public), `VITE_` (Vite public) — know which vars are exposed to browser
- **Scope isolation**: Separate dev/staging/production secrets — never use production DB in development
- **Audit logging**: Log which env vars are present at startup (names only, not values) for debugging

## Example Usage

```typescript
// Validated env with Zod (TypeScript)
import { z } from 'zod';

const envSchema = z.object({
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
  STRIPE_KEY: z.string().startsWith('sk_'),
  NODE_ENV: z.enum(['development', 'staging', 'production']),
  PORT: z.coerce.number().default(3000),
});

export const env = envSchema.parse(process.env);
// Now env.DATABASE_URL is typed string, not string | undefined
```

```bash
# .env.example (committed to repo)
DATABASE_URL=postgresql://localhost:5432/mydb
JWT_SECRET=change-me-min-32-chars
STRIPE_KEY=sk_test_...
NODE_ENV=development
PORT=3000
```

```bash
# Check for accidentally committed secrets
git log --all --full-diff -p | grep -E "(password|secret|api_key).*=.*['\"]" 
```

## Key Principles
1. Secrets that are committed are compromised — rotate immediately
2. Validate env at startup — never let the app run with missing required config
3. Separate concerns: public config vs private secrets vs feature flags
4. Document every env var in .env.example with a comment explaining its purpose
5. Use secret managers (Vault, AWS SSM, Doppler) for production — not files
