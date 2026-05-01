---
name: glassmorphism-3d-ui
description: >
  Frosted glass cards, backdrop-filter, and Apple Vision Pro style UI.
  Activate when building modern glass-effect interfaces or depth-layered designs.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Glassmorphism 3D UI

## When to Activate
- Building frosted glass cards or modals
- Creating Apple Vision Pro / visionOS inspired interfaces
- Implementing depth and layering in UI
- Building dashboards with floating panels

## Core Patterns

- **Core recipe**: `backdrop-filter: blur(16px) saturate(180%) brightness(1.05)` + semi-transparent background
- **Tint strategy**: Warm glass `rgba(255,250,245,0.12)` vs cool glass `rgba(240,248,255,0.12)` — match ambient light
- **Border gradient**: Use `border-image` or pseudo-element gradient border for iridescent rim
- **Depth stack**: Layer cards at z-index 10/20/30 with slight scale decrease per layer
- **Noise texture**: Add 2-5% SVG noise on glass for realistic imperfection
- **Specular rim**: `box-shadow: inset 0 1px 0 rgba(255,255,255,0.5), 0 2px 0 rgba(255,255,255,0.1)`
- **Background contrast**: Glass only works on colorful, blurred backgrounds — needs something to blur
- **Focus glow**: Focused glass elements get `box-shadow: 0 0 0 2px rgba(255,255,255,0.6)` — white not color
- **Hover lift**: `transform: translateY(-2px) scale(1.01)` with `0.2s ease` for glass card interaction
- **Dark glass**: `background: rgba(15,15,25,0.6)` with `border: 1px solid rgba(255,255,255,0.08)` for dark mode

## Example Usage

```css
/* Core glassmorphism card */
.glass-card {
  background: rgba(255, 255, 255, 0.12);
  backdrop-filter: blur(20px) saturate(180%);
  -webkit-backdrop-filter: blur(20px) saturate(180%);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 20px;
  box-shadow:
    0 8px 32px rgba(0, 0, 0, 0.12),
    inset 0 1px 0 rgba(255, 255, 255, 0.4),
    inset 0 -1px 0 rgba(0, 0, 0, 0.05);
}

/* Vision Pro floating panel */
.visionos-panel {
  background: rgba(30, 30, 30, 0.55);
  backdrop-filter: blur(40px) saturate(200%) brightness(1.1);
  border: 0.5px solid rgba(255, 255, 255, 0.15);
  border-radius: 28px;
  box-shadow: 0 20px 80px rgba(0, 0, 0, 0.4);
}

/* Gradient border trick */
.glass-border-gradient::before {
  content: '';
  position: absolute;
  inset: -1px;
  border-radius: inherit;
  background: linear-gradient(135deg, rgba(255,255,255,0.4), transparent 40%, rgba(255,255,255,0.1));
  -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  mask-composite: exclude;
  padding: 1px;
}
```

## Key Principles
1. backdrop-filter requires hardware acceleration — test on lower-end devices
2. Fallback gracefully: if no backdrop-filter, use solid semi-transparent color
3. Too much blur makes content unreadable — keep panels focused on one task
4. Contrast matters: glass labels need sufficient contrast against blurred bg
5. Layer strategically — max 3-4 glass layers before depth becomes confusing
