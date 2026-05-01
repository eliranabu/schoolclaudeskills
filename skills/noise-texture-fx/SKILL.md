---
name: noise-texture-fx
description: >
  Grain, film grain, noise overlay, and tactile depth in CSS.
  Activate when adding texture, graininess, or paper-like depth to designs.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Noise Texture FX

## When to Activate
- Adding film grain or paper texture to designs
- Creating organic, tactile UI surfaces
- Building gradient backgrounds that avoid banding
- Retro or analog aesthetic implementation

## Core Patterns

- **SVG noise filter**: `<feTurbulence>` + `<feColorMatrix>` — generates procedural noise without image files
- **Grain overlay**: Fixed `::before` pseudo with noise SVG at 3-8% opacity, `pointer-events: none`
- **Animated grain**: Different `baseFrequency` per frame via CSS animation — authentic film grain feel
- **Noise eliminates banding**: A 2-4% noise layer over gradients removes visible color bands on screens
- **Paper texture**: `feTurbulence type="fractalNoise"` at low frequency — looks like paper grain
- **Canvas noise**: Generate Perlin noise on offscreen canvas, use as `background-image` URL
- **Mix-blend**: `mix-blend-mode: overlay` on noise layer — respects underlying color better than multiply
- **Opacity scaling**: Light backgrounds need less grain (2-4%); dark backgrounds benefit from more (4-8%)
- **Performance trick**: `background-attachment: fixed` on grain layer with large sprite — avoids repaints on scroll
- **Color noise**: Use colored noise `rgba(r,g,b,0.03)` tinted to match UI mood — not just grey

## Example Usage

```css
/* SVG noise via data URI */
.grain-bg {
  position: relative;
}

.grain-bg::after {
  content: '';
  position: absolute;
  inset: 0;
  pointer-events: none;
  opacity: 0.06;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='300' height='300'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.75' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='300' height='300' filter='url(%23n)'/%3E%3C/svg%3E");
  background-repeat: repeat;
}

/* Animated film grain */
@keyframes grain {
  0%, 100% { background-position: 0% 0%; }
  10%       { background-position: -5% -5%; }
  30%       { background-position: 3% 8%; }
  50%       { background-position: -10% 5%; }
  70%       { background-position: 7% -7%; }
  90%       { background-position: -3% 3%; }
}

.film-grain::after {
  animation: grain 0.5s steps(2) infinite;
}
```

## Key Principles
1. Noise should be felt, not seen — keep opacity below 10%
2. Animated grain must be fast (< 0.5s loop) or it looks like a bug
3. Use `pointer-events: none` on overlays — never block interaction
4. Noise improves gradients dramatically — always add a hint to gradient backgrounds
5. Test on mobile displays — screens with low PPI show grain more prominently
