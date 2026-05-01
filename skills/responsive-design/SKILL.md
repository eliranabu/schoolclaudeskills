---
name: responsive-design
description: >
  Mobile-first responsive design with breakpoints and container queries.
  Activate when building layouts that must work across screen sizes.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Responsive Design

## When to Activate
- Building layouts for mobile + desktop
- Fixing overflow or clipping issues on small screens
- Implementing adaptive typography
- Using container queries for component-level responsiveness

## Core Patterns

- **Mobile-first**: Write base CSS for mobile, add complexity via `min-width` media queries
- **Breakpoint tokens**: Define in one place — `--bp-sm: 640px`, `--bp-md: 768px`, `--bp-lg: 1024px`, `--bp-xl: 1280px`
- **Fluid typography**: `font-size: clamp(1rem, 2.5vw, 1.5rem)` — scales smoothly without breakpoints
- **Fluid spacing**: `padding: clamp(1rem, 5vw, 3rem)` — gutters that grow with viewport
- **Container queries**: `@container (min-width: 400px)` — respond to parent size, not viewport
- **CSS Grid auto-fit**: `grid-template-columns: repeat(auto-fit, minmax(280px, 1fr))` — no JS needed
- **Viewport units**: `svh/dvh/lvh` for mobile-safe viewport heights (avoids address bar issues)
- **Image optimization**: `srcset` + `sizes` for resolution switching; `<picture>` for art direction
- **Touch targets**: Minimum 44×44px for all interactive elements (WCAG)
- **No fixed widths**: Prefer `max-width` over `width`; use `min()` and `max()` CSS functions

## Example Usage

```css
/* Fluid type scale */
:root {
  --text-sm: clamp(0.875rem, 1.5vw, 1rem);
  --text-base: clamp(1rem, 2vw, 1.125rem);
  --text-lg: clamp(1.125rem, 2.5vw, 1.5rem);
  --text-xl: clamp(1.5rem, 4vw, 2.5rem);
  --text-hero: clamp(2rem, 6vw, 5rem);
}

/* Container query card */
.card-wrapper { container-type: inline-size; }

.card { display: block; }

@container (min-width: 400px) {
  .card {
    display: grid;
    grid-template-columns: 120px 1fr;
  }
}

/* Mobile-first breakpoints */
.sidebar { display: none; }

@media (min-width: 1024px) {
  .layout { display: grid; grid-template-columns: 260px 1fr; }
  .sidebar { display: block; }
}
```

## Key Principles
1. Test on real devices, not just browser DevTools resize
2. Performance IS responsive design — large assets break mobile experience
3. Content determines breakpoints, not device sizes
4. Container queries > media queries for reusable components
5. Never hide mobile content with `display:none` if it's important — restructure instead
