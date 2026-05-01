---
name: modern-elevation
description: >
  Shadow system, colored shadows, soft UI, and neumorphism in CSS.
  Activate when building depth-layered interfaces or shadow design systems.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Modern Elevation

## When to Activate
- Building multi-level elevation systems
- Creating neumorphic or soft UI components
- Implementing colored drop shadows
- Establishing consistent card depth hierarchy

## Core Patterns

- **Elevation scale**: 5 levels — xs (hover hint), sm (dropdown), md (card), lg (modal), xl (toast)
- **Colored shadows**: Match shadow hue to element color — `box-shadow: 0 8px 32px rgba(99,102,241,0.3)` for indigo card
- **Neumorphism recipe**: Two shadows — one light (top-left), one dark (bottom-right), same element bg as parent
- **Ambient vs key**: Combine diffuse ambient shadow (large blur, low opacity) + key shadow (tight, darker)
- **Shadow tokens**: `--shadow-sm`, `--shadow-md`, `--shadow-lg` — consistent system, single source of truth
- **Hover elevation**: On hover, increase shadow spread + translate Y up slightly — feels like lifting
- **Focus ring separation**: Focus state uses `outline` not `box-shadow` so it doesn't interfere with elevation
- **Dark mode shadows**: Light shadows don't work on dark — use `rgba(0,0,0,0.5)` deeper or colored glow instead
- **Multiple box-shadows**: CSS allows comma-separated `box-shadow` — combine ambient + directional + inset accent
- **Performance**: `box-shadow` triggers paint (not layout) — batching changes with CSS classes is preferred over JS style

## Example Usage

```css
/* Elevation token system */
:root {
  --shadow-xs:  0 1px 2px rgba(0,0,0,0.05);
  --shadow-sm:  0 1px 3px rgba(0,0,0,0.1), 0 1px 2px rgba(0,0,0,0.06);
  --shadow-md:  0 4px 6px rgba(0,0,0,0.07), 0 2px 4px rgba(0,0,0,0.06);
  --shadow-lg:  0 10px 15px rgba(0,0,0,0.1), 0 4px 6px rgba(0,0,0,0.05);
  --shadow-xl:  0 20px 25px rgba(0,0,0,0.1), 0 10px 10px rgba(0,0,0,0.04);
  --shadow-2xl: 0 25px 50px rgba(0,0,0,0.25);
}

/* Colored brand shadow */
.card-brand {
  box-shadow:
    0 4px 6px rgba(0,0,0,0.07),
    0 8px 24px rgba(99, 102, 241, 0.25);
  transition: box-shadow 0.2s ease, transform 0.2s ease;
}
.card-brand:hover {
  transform: translateY(-2px);
  box-shadow:
    0 8px 12px rgba(0,0,0,0.1),
    0 16px 40px rgba(99, 102, 241, 0.35);
}

/* Neumorphic button */
.neumorphic {
  background: #e0e5ec;
  box-shadow:
    6px 6px 12px rgba(163,177,198,0.6),
    -6px -6px 12px rgba(255,255,255,0.8);
  border-radius: 12px;
}
.neumorphic:active {
  box-shadow:
    inset 4px 4px 8px rgba(163,177,198,0.6),
    inset -4px -4px 8px rgba(255,255,255,0.8);
}
```

## Key Principles
1. Elevation communicates interactivity — highest elevation = most interactive
2. Neumorphism requires low-contrast base colors — fails on high-contrast or dark modes
3. Colored shadows create vibrancy without needing strong border colors
4. Never use more than 3 shadow levels on a single screen — creates visual chaos
5. Test elevation in both light and dark modes before finalizing
