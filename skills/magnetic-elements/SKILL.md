---
name: magnetic-elements
description: >
  Magnetic hover, elastic buttons, spring physics, and rubber band effects.
  Activate when building premium interactive buttons or magnetic UI elements.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Magnetic Elements

## When to Activate
- Building premium CTA buttons with magnetic pull
- Creating elastic/rubber band hover states
- Implementing spring physics on interactive elements
- Portfolio or landing page premium interactions

## Core Patterns

- **Magnetic pull**: Track mouse position relative to element center; apply `translate(dx * strength, dy * strength)`
- **Strength factor**: 0.3-0.5 = subtle; 0.6-0.8 = strong; >1.0 = unsettling — keep under 0.6
- **Activation radius**: Only apply magnetic effect when cursor is within 80-120px of element boundary
- **Spring return**: On mouse leave, GSAP `to({ x:0, y:0, duration:0.5, ease:'elastic.out(1, 0.5)' })`
- **Inner content separation**: Move button container AND inner text/icon at different strengths for parallax depth
- **Scale on approach**: Slightly scale up (1.05-1.1) as cursor enters magnetic zone — feels alive
- **Rotation**: Add subtle `rotateX/rotateY` based on mouse position for tilt feel
- **CSS Spring via custom timing**: `cubic-bezier(0.34, 1.56, 0.64, 1)` — CSS-only spring overshoot
- **Touch fallback**: Magnetic effects for pointer devices only — `@media (pointer: fine)`
- **Performance**: `transform` and `will-change: transform` — never animate `left/top/margin`

## Example Usage

```javascript
// Magnetic button implementation
function initMagnetic(el) {
  const strength = 0.4;
  const range = 100; // px from border

  el.addEventListener('mousemove', (e) => {
    const rect = el.getBoundingClientRect();
    const cx = rect.left + rect.width / 2;
    const cy = rect.top + rect.height / 2;
    const dx = e.clientX - cx;
    const dy = e.clientY - cy;

    const dist = Math.sqrt(dx * dx + dy * dy);
    const maxDist = Math.max(rect.width, rect.height) / 2 + range;

    if (dist < maxDist) {
      const factor = (1 - dist / maxDist) * strength;
      el.style.transform = `translate(${dx * factor}px, ${dy * factor}px)`;
    }
  });

  el.addEventListener('mouseleave', () => {
    el.style.transition = 'transform 0.5s cubic-bezier(0.34, 1.56, 0.64, 1)';
    el.style.transform = 'translate(0, 0)';
    setTimeout(() => el.style.transition = '', 500);
  });
}
```

```css
/* Magnetic button base */
.magnetic {
  display: inline-block;
  will-change: transform;
  cursor: pointer;
}

.magnetic-inner {
  pointer-events: none;
  transition: transform 0.1s ease;
}
```

## Key Principles
1. Magnetic effects must feel natural — overly aggressive strength feels broken
2. Always provide a clean snap-back on mouse leave with spring easing
3. Inner content parallax (different speeds) multiplies the premium feel
4. Test on trackpads — fast movements should still feel smooth
5. Disable on mobile and touch — magnetic cursor is pointer-device-only UX
