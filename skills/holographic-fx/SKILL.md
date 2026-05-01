---
name: holographic-fx
description: >
  Rainbow shimmer, chrome, aurora, and foil holographic effects in CSS.
  Activate when building premium card effects, trading card aesthetics, or iridescent UI.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Holographic FX

## When to Activate
- Building premium card or NFT display components
- Creating holographic badge or foil effects
- Implementing mouse-reactive rainbow shimmer
- Trading card or collector item aesthetics

## Core Patterns

- **Hue rotation animation**: `@keyframes` rotating `hue-rotate(0deg)` to `hue-rotate(360deg)` on a gradient
- **Conic gradient foil**: `conic-gradient(from var(--angle), red, orange, yellow, green, blue, violet, red)` creates rainbow sweep
- **CSS custom properties + JS**: Track `--mouse-x` and `--mouse-y` as percentages; use in gradient center
- **Mix-blend-mode**: Apply holographic layer with `mix-blend-mode: color-dodge` or `screen` over card
- **Shine timing**: `background-position: 200% 0` animated over 3s creates slow shimmer
- **Specular spike**: At certain mouse angles, spike brightness with a sharp radial gradient
- **Chrome text**: `background: linear-gradient(180deg, #fff 0%, #888 50%, #fff 100%)` + `background-clip: text`
- **Aurora gradient**: Multi-stop conic gradient with soft transitions — `conic-gradient(at 30% 50%, cyan, purple, pink, orange, cyan)`
- **CSS @property**: Register `--holo-angle` as `<angle>` type to enable smooth animated transitions on it
- **Layering order**: Base card → texture → holographic gradient → glare spot → border

## Example Usage

```css
/* Holographic foil card */
.holo-card {
  position: relative;
  overflow: hidden;
}

.holo-card::before {
  content: '';
  position: absolute;
  inset: 0;
  background: conic-gradient(
    from calc(var(--mouse-x, 50%) * 3.6deg),
    hsl(0 100% 60% / 0.4),
    hsl(60 100% 60% / 0.4),
    hsl(120 100% 60% / 0.4),
    hsl(180 100% 60% / 0.4),
    hsl(240 100% 60% / 0.4),
    hsl(300 100% 60% / 0.4),
    hsl(360 100% 60% / 0.4)
  );
  mix-blend-mode: color-dodge;
  transition: background 0.1s;
}

/* JS mouse tracking */
card.addEventListener('mousemove', (e) => {
  const rect = card.getBoundingClientRect();
  const x = ((e.clientX - rect.left) / rect.width) * 100;
  const y = ((e.clientY - rect.top) / rect.height) * 100;
  card.style.setProperty('--mouse-x', x);
  card.style.setProperty('--mouse-y', y);
});
```

```css
/* Animated aurora text */
@property --holo-angle { syntax: '<angle>'; inherits: false; initial-value: 0deg; }

.aurora-text {
  background: conic-gradient(from var(--holo-angle) at 50% 50%, cyan, magenta, yellow, cyan);
  background-clip: text;
  -webkit-background-clip: text;
  color: transparent;
  animation: rotate-holo 4s linear infinite;
}

@keyframes rotate-holo { to { --holo-angle: 360deg; } }
```

## Key Principles
1. Holographic effects need a dark or neutral base to pop — avoid on white backgrounds
2. Keep animation speed subtle — fast shimmer causes eye fatigue
3. Mouse-reactive feels premium; auto-animate feels cheap — prefer interaction-driven
4. `mix-blend-mode` behaves differently on different OS display profiles — test on actual hardware
5. Reduce motion: respect `prefers-reduced-motion` and disable non-essential holo animations
