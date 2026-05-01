---
name: monorepo-expert
description: >
  Turborepo, workspace patterns, shared packages, and build caching.
  Activate when setting up or optimizing a monorepo structure.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# Monorepo Expert

## When to Activate
- Setting up a Turborepo monorepo
- Sharing code between multiple packages
- Optimizing CI build times with caching
- Managing workspace dependencies

## Core Patterns

- **Workspace structure**: `apps/` (deployable), `packages/` (shared libraries), `tooling/` (eslint, tsconfig configs)
- **Turborepo pipeline**: Define task dependencies in `turbo.json` — `build` depends on `^build` of packages it uses
- **Remote caching**: `npx turbo login` + `npx turbo link` — shared cache across CI runs and developers
- **Dependency graph**: Turborepo infers dependency order from workspace deps in `package.json`
- **Filter flag**: `turbo run build --filter=@myapp/web` — run only in affected workspace and its deps
- **Internal packages**: `"@myapp/ui": "*"` in workspace dep — no version, resolves to local package
- **TypeScript paths**: Configure `paths` in root `tsconfig.json` for monorepo-aware type resolution
- **Shared configs**: `packages/config-eslint`, `packages/config-typescript` — extend in each package
- **Changesets**: `@changesets/cli` for versioning and publishing internal packages to npm
- **Pruned Docker builds**: `turbo prune --scope=@myapp/api --docker` — minimal install for specific app

## Example Usage

```json
// turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "pipeline": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": [".next/**", "dist/**"]
    },
    "test": {
      "dependsOn": ["^build"],
      "outputs": ["coverage/**"]
    },
    "lint": {
      "outputs": []
    },
    "dev": {
      "cache": false,
      "persistent": true
    }
  }
}
```

```
# Monorepo structure
my-app/
├── apps/
│   ├── web/          # Next.js app
│   └── api/          # FastAPI or Express backend
├── packages/
│   ├── ui/           # Shared React components
│   ├── types/        # Shared TypeScript types
│   └── utils/        # Shared utilities
├── tooling/
│   ├── eslint/       # Shared ESLint config
│   └── typescript/   # Shared tsconfig bases
├── turbo.json
└── package.json
```

```json
// packages/ui/package.json
{
  "name": "@myapp/ui",
  "exports": {
    "./button": { "import": "./src/button.tsx" }
  }
}
```

## Key Principles
1. Remote caching is the biggest CI speedup — enable it from day one
2. `packages/` should have no direct API calls — only pure functions and UI components
3. Never import from sibling `apps/` — apps import from `packages/` only
4. Shared TypeScript configs prevent config drift across packages
5. `turbo run build --affected` in CI — only rebuild what changed; dramatic CI time reduction
