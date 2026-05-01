---
name: css-architecture
description: >
  Design tokens, CSS layers, container queries, BEM, and dark mode architecture.
  Activate when setting up scalable CSS architecture or refactoring messy styles.
origin: SchoolClaude
tools: Read, Write, Edit, Grep
---

# CSS Architecture

## When to Activate
- Setting up CSS architecture for large projects
- Migrating from BEM to modern CSS layers
- Establishing dark mode system
- Fixing CSS specificity conflicts

## Core Patterns

- **CSS Layers order**: `@layer reset, tokens, base, components, utilities, overrides`
- **Layer specificity**: Higher-declared layers win regardless of selector specificity — revolutionary for scalability
- **BEM naming**: `.block__element--modifier` — Block = component, Element = child, Modifier = variant
- **Utility classes**: Single-purpose, immutable — `mt-4`, `text-center`, `flex` — Tailwind-style or custom
- **Container queries**: `.card { container-type: inline-size }` + `@container (min-width: 400px)` for responsive components
- **Scope**: `@scope (.card)` — limits CSS scope to subtree — prevents cascade pollution
- **Dark mode**: Prefer `color-scheme` property + CSS custom properties over class-based dark mode
- **Logical properties**: `margin-inline-start` instead of `margin-left` — RTL-compatible layout
- **CSS nesting**: `&:hover { }` inside parent selector — now baseline in all modern browsers
- **Critical CSS**: Inline above-fold styles; lazy-load below-fold stylesheet

## Example Usage

```css
/* Layer declaration order */
@layer reset, tokens, base, layout, components, utilities;

@layer tokens {
  :root { --color-primary: #6366f1; --space-4: 1rem; }
}

@layer components {
  .card {
    container-type: inline-size;
    background: var(--color-surface);
    padding: var(--space-4);

    &:hover { box-shadow: var(--shadow-md); }

    .card__title { font-size: var(--text-lg); }
  }
}

@container (min-width: 400px) {
  .card { display: grid; grid-template-columns: 120px 1fr; }
}

/* Dark mode via color-scheme */
:root {
  color-scheme: light dark;
  --color-bg: light-dark(#ffffff, #0f0f1a);
  --color-text: light-dark(#0f172a, #f1f5f9);
}
```

## Key Principles
1. CSS layers eliminate specificity wars — use them in every new project
2. BEM becomes verbose for utility patterns — combine BEM for components, utilities for layout
3. Container queries replace component-level media query hacks
4. Logical properties are non-negotiable for RTL/i18n support
5. Document your layer order at the top of the main CSS file
