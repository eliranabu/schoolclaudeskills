---
name: reactive-gradients
description: >
  Animated mesh gradients, mouse-reactive color, and living gradients.
  Activate when building dynamic, animated gradient backgrounds or UI elements.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Reactive Gradients

## When to Activate
- Building animated gradient hero sections
- Creating mouse-reactive color backgrounds
- Implementing mesh gradient effects
- Living background systems for landing pages

## Core Patterns

- **Mesh gradient**: Multiple radial gradients with `background-blend-mode: screen` and animated positions
- **CSS custom props + JS**: Track `--mx` and `--my` (0-100 range), use as gradient center in CSS
- **Slow morph**: Animate gradient positions with 8-15s duration at `ease-in-out` — imperceptible but living
- **Color temperature shift**: Warm→cool transition following scroll position creates emotional depth
- **Canvas mesh**: Bezier-curve colored patches on canvas — more control than pure CSS
- **SVG gradient morph**: Animate SVG `<radialGradient>` `cx/cy` attributes directly
- **Conical sweep**: `conic-gradient` with CSS `@property` registered angle for smooth 360° rotation
- **Orb system**: Multiple blurred colored circles (`filter: blur(80px)`) with staggered float animations
- **Saturation shift on hover**: `filter: saturate(1)` → `filter: saturate(1.5)` — subtle color punch
- **GPU-only properties**: Animate only `transform` and `opacity` for 60fps guarantee

## Example Usage

```css
/* Animated mesh gradient background */
.mesh-bg {
  background:
    radial-gradient(ellipse at var(--orb1-x, 20%) var(--orb1-y, 30%), #6366f1 0%, transparent 60%),
    radial-gradient(ellipse at var(--orb2-x, 80%) var(--orb2-y, 70%), #ec4899 0%, transparent 60%),
    radial-gradient(ellipse at 50% 50%, #0ea5e9 0%, transparent 60%),
    #0f0f1a;
  animation: mesh-drift 15s ease-in-out infinite;
}

@keyframes mesh-drift {
  0%, 100% { --orb1-x: 20%; --orb1-y: 30%; --orb2-x: 80%; --orb2-y: 70%; }
  33%       { --orb1-x: 60%; --orb1-y: 70%; --orb2-x: 30%; --orb2-y: 20%; }
  66%       { --orb1-x: 80%; --orb1-y: 20%; --orb2-x: 50%; --orb2-y: 80%; }
}

/* Mouse-reactive gradient */
document.addEventListener('mousemove', (e) => {
  const x = (e.clientX / window.innerWidth) * 100;
  const y = (e.clientY / window.innerHeight) * 100;
  document.documentElement.style.setProperty('--mx', x);
  document.documentElement.style.setProperty('--my', y);
});
```

```css
.interactive-bg {
  background: radial-gradient(
    circle at calc(var(--mx, 50%) * 1%) calc(var(--my, 50%) * 1%),
    #6366f1 0%,
    transparent 50%
  ), #0f0f1a;
  transition: background 0.1s;
}
```

## Key Principles
1. Animate gradient POSITIONS not colors — color animation has worse performance
2. Keep orb count to 3-4 max for performance
3. Heavy blur (`filter: blur(80px)`) creates smooth gradients from sharp circles
4. Reactive gradients should be subtle — they should feel alive, not distracting
5. Use `prefers-reduced-motion` to disable animations for accessibility
