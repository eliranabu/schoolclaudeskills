---
name: bubble-glass-components
description: >
  Bubble UI with real physics, specular highlights, and squish animations.
  Activate when building bubbly, playful, or liquid glass UI components.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Bubble Glass Components

## When to Activate
- Building playful, bubbly UI elements
- Creating floating pill or badge components
- Implementing physics-based button squish
- Apple-style liquid glass aesthetic

## Core Patterns

- **Specular highlight**: Use `radial-gradient` at top-left at ~20% opacity for glass highlight
- **Refraction depth**: `box-shadow` with inset and outset layers simulates glass thickness
- **Squish on press**: CSS `scale(0.92) scaleX(1.05)` on `:active` creates satisfying squish
- **Spring return**: `cubic-bezier(0.34, 1.56, 0.64, 1)` overshoot easing for elastic feel
- **Layered radials**: Stack multiple radial gradients for depth: dark base → mid-tone → light rim → specular
- **Backdrop blur**: `backdrop-filter: blur(20px) saturate(180%)` for frosted glass base
- **Rim lighting**: Thin `box-shadow: inset 0 1px 1px rgba(255,255,255,0.6)` at top
- **Bubble pop**: Scale from 0 with spring easing on mount; scale to 0 with overshoot on exit
- **Color variance**: Tint bubbles with `hsl(var(--hue) 70% 60% / 0.3)` for colorful but subtle variants
- **Performance**: Use `will-change: transform` on animated bubbles; avoid animating `border-radius` at high fps

## Example Usage

```css
.bubble {
  /* Glass base */
  background:
    radial-gradient(ellipse at 30% 25%, rgba(255,255,255,0.4) 0%, transparent 60%),
    radial-gradient(ellipse at 70% 75%, rgba(255,255,255,0.15) 0%, transparent 50%),
    rgba(255, 255, 255, 0.12);
  backdrop-filter: blur(20px) saturate(180%);

  /* Glass border */
  border: 1px solid rgba(255, 255, 255, 0.35);
  border-top-color: rgba(255, 255, 255, 0.6);
  border-radius: 50%;

  /* Depth */
  box-shadow:
    0 4px 16px rgba(0,0,0,0.12),
    0 1px 4px rgba(0,0,0,0.08),
    inset 0 1px 1px rgba(255,255,255,0.5);

  transition: transform 0.15s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.bubble:active {
  transform: scale(0.88) scaleX(1.08);
  transition-duration: 0.08s;
}
```

```javascript
// Spring entrance animation
const bubbleVariants = {
  hidden: { scale: 0, opacity: 0 },
  visible: {
    scale: 1, opacity: 1,
    transition: { type: 'spring', stiffness: 400, damping: 15 }
  }
};
```

## Key Principles
1. Real glass has thickness — use layered shadows not just flat background
2. Squish should feel satisfying but not cartoonish — keep it subtle
3. Multiple bubbles need staggered entrances for visual rhythm
4. On dark backgrounds, increase specular opacity; on light, reduce it
5. Always test on actual device screens — gradients render differently on OLED
