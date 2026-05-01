---
name: svg-animation-pro
description: >
  SVG paths, SMIL, CSS SVG animations, morphing, and stroke-dasharray tricks.
  Activate when creating SVG-based animations or interactive graphics.
origin: SchoolClaude
tools: Read, Write, Edit
---

# SVG Animation Pro

## When to Activate
- Animating SVG paths and shapes
- Building stroke-draw animations
- Creating SVG icon animations
- Morphing between SVG shapes

## Core Patterns

- **Stroke-dasharray trick**: Set `stroke-dasharray = pathLength`; `stroke-dashoffset = pathLength → 0` for draw-on animation
- **pathLength attribute**: Set `pathLength="1"` on path; use `stroke-dashoffset` values as 0-1 — normalized trick
- **CSS SVG properties**: `fill`, `stroke`, `stroke-width`, `opacity` all animatable via CSS transitions/keyframes
- **Transform origin SVG**: `transform-box: fill-box; transform-origin: center` for rotating around shape center
- **SMIL (limited)**: `<animateTransform>` and `<animate>` — native SVG animation; avoid in production (deprecated in Chrome, reverted)
- **GSAP MorphSVG**: Professional path morphing between SVG shapes — handles different point counts
- **ViewBox animation**: Animate `viewBox` attribute to pan/zoom within SVG
- **SVG filters**: `<feGaussianBlur>`, `<feDropShadow>` — GPU-accelerated SVG filter effects
- **Clip path**: `<clipPath>` with animated rect — reveals SVG content progressively
- **Responsive SVG**: `viewBox="0 0 100 100"` + `width: 100%; height: auto` — scales perfectly

## Example Usage

```html
<!-- SVG path draw animation -->
<svg viewBox="0 0 100 50" width="200">
  <path
    id="check"
    d="M 10 25 L 40 45 L 90 5"
    stroke="#6366f1"
    stroke-width="4"
    fill="none"
    stroke-linecap="round"
    pathLength="1"
    class="draw-animation"
  />
</svg>
```

```css
/* Draw-on animation */
.draw-animation {
  stroke-dasharray: 1;
  stroke-dashoffset: 1;
  animation: draw 0.6s ease forwards;
}

@keyframes draw {
  to { stroke-dashoffset: 0; }
}

/* SVG icon spin */
.icon-spin {
  transform-box: fill-box;
  transform-origin: center;
  animation: spin 1s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }

/* Reveal animation via clip */
@keyframes reveal-left {
  from { clip-path: inset(0 100% 0 0); }
  to   { clip-path: inset(0 0% 0 0); }
}
.svg-reveal { animation: reveal-left 0.8s ease forwards; }
```

```javascript
// GSAP path morphing
import gsap from 'gsap';
import MorphSVGPlugin from 'gsap/MorphSVGPlugin';
gsap.registerPlugin(MorphSVGPlugin);

// Morph from circle to star
gsap.to('#shape', {
  morphSVG: '#star',
  duration: 0.8,
  ease: 'power2.inOut'
});

// Staggered path draw
gsap.from('.path', {
  drawSVG: 0,         // Draws from 0% to 100%
  duration: 1,
  stagger: 0.1,
  ease: 'power2.out'
});
```

## Key Principles
1. `pathLength="1"` trick simplifies stroke-dash calculations to 0-1 range — always use it
2. `transform-box: fill-box` is required for correct SVG transform-origin in CSS
3. SVG filters are GPU-accelerated — `feGaussianBlur` is faster than CSS `filter: blur()`
4. Test SVG animations in Safari — transform handling has historically differed from Chrome
5. SMIL is unreliable across browsers — prefer CSS animations or GSAP for production
