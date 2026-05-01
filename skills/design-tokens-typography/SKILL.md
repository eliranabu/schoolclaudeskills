---
name: design-tokens-typography
description: >
  Design tokens, font scale, spacing rhythm, and variable fonts.
  Activate when establishing a design system, type scale, or token architecture.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Design Tokens & Typography

## When to Activate
- Setting up a new design system
- Creating a consistent type scale
- Implementing variable fonts
- Establishing spacing and color token systems

## Core Patterns

- **Token hierarchy**: Global tokens (`--blue-500`) → Semantic tokens (`--color-primary`) → Component tokens (`--btn-bg`)
- **Type scale**: Modular scale with ratio 1.25 (Major Third) or 1.333 (Perfect Fourth) — `clamp()` for fluid sizes
- **Spacing scale**: 4px base unit — `4, 8, 12, 16, 24, 32, 48, 64, 96, 128` — covers 95% of spacing needs
- **Variable fonts**: Single font file with `font-variation-settings: 'wght' 450, 'wdth' 85` for fine control
- **Line height tokens**: `--lh-tight: 1.2` (headings), `--lh-base: 1.6` (body), `--lh-relaxed: 1.8` (long-form)
- **Letter spacing**: Headings at `-0.02em`; small caps at `+0.08em`; body at `0` or `+0.01em`
- **Color contrast tokens**: Always include paired foreground/background combinations that pass WCAG
- **Optical sizing**: `font-optical-sizing: auto` — browsers adjust glyph forms for display vs text sizes
- **CSS layers**: Declare tokens in `@layer tokens` — lowest specificity, always overridable
- **Dark mode tokens**: Single CSS file; `:root { --bg: #fff }` and `:root[data-theme=dark] { --bg: #0f0f0f }`

## Example Usage

```css
/* Token architecture */
@layer tokens {
  :root {
    /* Primitives */
    --blue-500: #3b82f6;
    --blue-600: #2563eb;
    --gray-900: #0f172a;

    /* Semantic */
    --color-brand: var(--blue-500);
    --color-brand-hover: var(--blue-600);
    --color-surface: #ffffff;
    --color-text: var(--gray-900);

    /* Type scale (fluid) */
    --text-xs:   clamp(0.75rem, 1.2vw, 0.875rem);
    --text-sm:   clamp(0.875rem, 1.5vw, 1rem);
    --text-base: clamp(1rem, 2vw, 1.125rem);
    --text-lg:   clamp(1.125rem, 2.5vw, 1.375rem);
    --text-xl:   clamp(1.375rem, 3vw, 1.875rem);
    --text-2xl:  clamp(1.875rem, 4vw, 2.5rem);
    --text-hero: clamp(2.5rem, 7vw, 5rem);

    /* Spacing */
    --space-1: 0.25rem;  /* 4px */
    --space-2: 0.5rem;   /* 8px */
    --space-4: 1rem;     /* 16px */
    --space-6: 1.5rem;   /* 24px */
    --space-8: 2rem;     /* 32px */
    --space-12: 3rem;    /* 48px */
    --space-16: 4rem;    /* 64px */
  }
}
```

## Key Principles
1. Semantic tokens are the public API — components consume semantic, never primitives directly
2. Fluid typography eliminates most responsive type breakpoints
3. Variable fonts reduce HTTP requests and enable smooth weight transitions
4. Spacing scale + type scale together create natural visual rhythm
5. Document every token with its intended use case — tokens without docs are guesses
