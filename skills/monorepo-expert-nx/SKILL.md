---
name: monorepo-expert-nx
description: >
  Nx generators, executors, affected commands, and distributed task caching.
  Activate when using Nx for monorepo management or migrating to Nx.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# Monorepo Expert — Nx

## When to Activate
- Setting up an Nx monorepo
- Creating custom Nx generators
- Optimizing CI with affected commands and caching
- Managing an existing Nx workspace

## Core Patterns

- **Nx workspace**: `apps/` (deployable), `libs/` (shared) — libs are feature, data-access, ui, util categorized
- **Project graph**: Nx computes dependency graph automatically from imports; visualize with `nx graph`
- **Affected commands**: `nx affected --target=build` — only runs for changed projects and their dependents
- **Task cache**: Local `.nx/cache` + Nx Cloud remote cache — identical inputs = cached output, instant
- **Executors**: Built-in (`@nx/webpack:webpack`) or custom TypeScript executors — replace npm scripts
- **Generators**: `nx generate @nx/react:app my-app` — scaffold; create custom generators for team conventions
- **Module boundaries**: `@nrwl/nx/enforce-module-boundaries` ESLint rule — enforces dependency constraints
- **Tags**: `nx.json` `tags` on projects; `depConstraints` in ESLint rule — `scope:shared` can't import `scope:app`
- **Nx Console**: VS Code extension for visual task running and generator exploration
- **Distributed execution**: Nx Cloud splits tasks across CI agents — parallelize across machines

## Example Usage

```json
// project.json (app or lib configuration)
{
  "name": "web-app",
  "projectType": "application",
  "tags": ["scope:web", "type:app"],
  "targets": {
    "build": {
      "executor": "@nx/next:build",
      "outputs": ["{options.outputPath}"],
      "options": { "outputPath": "dist/apps/web-app" }
    },
    "test": {
      "executor": "@nx/jest:jest",
      "inputs": ["default", "^production"],
      "options": { "jestConfig": "apps/web-app/jest.config.ts" }
    }
  }
}
```

```json
// .eslintrc.json — module boundary enforcement
{
  "rules": {
    "@nrwl/nx/enforce-module-boundaries": ["error", {
      "depConstraints": [
        {
          "sourceTag": "scope:web",
          "onlyDependOnLibsWithTags": ["scope:web", "scope:shared"]
        },
        {
          "sourceTag": "type:app",
          "onlyDependOnLibsWithTags": ["type:feature", "type:ui", "type:util"]
        }
      ]
    }]
  }
}
```

```bash
# Common Nx commands
nx graph                           # Visualize project graph
nx affected --target=build         # Build only affected projects
nx run-many --target=test --all    # Run tests in all projects
nx generate @nx/react:lib shared-ui --tags="scope:shared,type:ui"
nx show project web-app --web      # Inspect project config
```

## Key Principles
1. `nx affected` is the key CI optimization — never run all tasks in large monorepos
2. Module boundary enforcement prevents circular dependencies and scope leakage
3. Custom generators enforce team conventions — encode your standards into scaffolding code
4. Tag every project — tags enable granular CI filtering and boundary enforcement
5. Nx Cloud remote cache pays for itself in CI time at ~10+ developers
