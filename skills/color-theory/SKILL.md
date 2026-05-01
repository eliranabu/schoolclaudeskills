---
name: color-theory
description: >
  Color wheels, contrast ratios, WCAG AA/AAA, and dark mode palette design.
  Activate when choosing colors, building palettes, or ensuring accessible contrast.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Color Theory

## When to Activate
- Choosing brand color palettes
- Verifying WCAG contrast ratios
- Designing dark mode color systems
- Building accessible data visualization colors

## Core Patterns

- **Color harmonies**: Complementary (opposite), Analogous (adjacent), Triadic (120°), Split-complementary, Tetradic
- **WCAG contrast**: AA = 4.5:1 normal text, 3:1 large text; AAA = 7:1 normal text — check with browser DevTools
- **HSL for palettes**: Use HSL — `hsl(220, 90%, 55%)` — easier to reason about than hex; adjust L for shades
- **10-shade scale**: For each hue, generate 50/100/200/300/400/500/600/700/800/900 — like Tailwind
- **Dark mode palette**: Don't invert light mode — design separately; dark = lower saturation + warmer blacks
- **60-30-10 rule**: 60% dominant neutral, 30% secondary, 10% accent — prevents color chaos
- **Semantic color roles**: primary, secondary, success, warning, error, info — independent of specific hue
- **Colorblind safe**: Test with Coblis simulator; avoid red-green combinations for critical info
- **Data viz colors**: Use qualitative palettes (distinct hues) for categories; sequential (light→dark) for magnitude
- **Color temperature**: Cool colors (blue/purple) recede; warm colors (red/orange) advance — use for depth

## Example Usage

```css
/* 10-shade indigo palette via CSS custom properties */
:root {
  --indigo-50:  #eef2ff;
  --indigo-100: #e0e7ff;
  --indigo-200: #c7d2fe;
  --indigo-300: #a5b4fc;
  --indigo-400: #818cf8;
  --indigo-500: #6366f1; /* Base brand */
  --indigo-600: #4f46e5;
  --indigo-700: #4338ca;
  --indigo-800: #3730a3;
  --indigo-900: #312e81;

  /* Semantic mapping */
  --color-primary:       var(--indigo-500);
  --color-primary-hover: var(--indigo-600);
  --color-primary-text:  #ffffff; /* Text on primary bg */
}

/* Contrast check helper comment */
/* #6366f1 on #ffffff = 3.02:1 (fails AA for body text) */
/* #4338ca on #ffffff = 5.91:1 (passes AA, fails AAA) */
/* #312e81 on #ffffff = 10.2:1 (passes AAA) */
```

```javascript
// WCAG contrast ratio calculation
function contrastRatio(hex1, hex2) {
  const L1 = relativeLuminance(hex1);
  const L2 = relativeLuminance(hex2);
  const lighter = Math.max(L1, L2);
  const darker  = Math.min(L1, L2);
  return (lighter + 0.05) / (darker + 0.05);
}
```

## Key Principles
1. Contrast is non-negotiable — failing WCAG AA is an accessibility bug, not a design opinion
2. Never rely on color alone to convey meaning — always pair with shape, icon, or text
3. Test your palette on a calibrated monitor AND a mobile device — colors look different
4. Dark mode blacks should be slightly warm (#0f0f14, not #000000) — true black is harsh
5. Limit your palette — 2 brand colors + neutral scale covers 95% of UI needs
