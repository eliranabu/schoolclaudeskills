---
name: cursor-magic
description: >
  Custom cursor with lag-follower, radial spotlight, and color trail effects.
  Activate when building custom cursor experiences or interactive pointer effects.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Cursor Magic

## When to Activate
- Building premium landing pages with custom cursors
- Creating interactive art or portfolio sites
- Adding radial spotlight or magnetic cursor effects
- Implementing cursor-reactive backgrounds

## Core Patterns

- **Lag follower**: Main cursor moves instantly; follower uses `lerp` (linear interpolation) at 0.1-0.15 factor
- **CSS custom cursor**: `cursor: none` on body + absolutely positioned DOM element following mouse via `transform`
- **Radial spotlight**: `radial-gradient` centered at `--cx/--cy` CSS vars; dark overlay except near cursor
- **Magnetic snap**: On hover of target, lerp cursor toward element center; spring back on leave
- **Color trail**: Array of past positions rendered as fading circles or SVG path
- **Cursor states**: Default dot → hover ring → drag crosshair — communicate interaction affordance
- **GPU optimization**: `transform: translate3d(x,y,0)` — forces GPU compositing; avoids `left/top`
- **Scale on hover**: `transform: scale(2.5)` follower on hover — elegant hover expansion
- **Blend mode cursor**: `mix-blend-mode: difference` on white cursor — inverts colors underneath
- **Pointer events**: Cursor element must have `pointer-events: none` — never block clicks

## Example Usage

```javascript
// Laggy cursor follower
const cursor = document.querySelector('.cursor');
const follower = document.querySelector('.cursor-follower');
let mx = 0, my = 0;
let fx = 0, fy = 0;

document.addEventListener('mousemove', (e) => {
  mx = e.clientX; my = e.clientY;
  cursor.style.transform = `translate3d(${mx}px, ${my}px, 0)`;
});

function animate() {
  fx += (mx - fx) * 0.12;
  fy += (my - fy) * 0.12;
  follower.style.transform = `translate3d(${fx}px, ${fy}px, 0)`;
  requestAnimationFrame(animate);
}
animate();
```

```css
/* Base cursor setup */
body { cursor: none; }

.cursor {
  width: 8px; height: 8px;
  background: white;
  border-radius: 50%;
  position: fixed;
  top: -4px; left: -4px;
  pointer-events: none;
  z-index: 9999;
  mix-blend-mode: difference;
}

.cursor-follower {
  width: 40px; height: 40px;
  border: 1.5px solid rgba(255,255,255,0.5);
  border-radius: 50%;
  position: fixed;
  top: -20px; left: -20px;
  pointer-events: none;
  z-index: 9998;
  transition: transform 0.1s ease, width 0.3s ease, height 0.3s ease;
}

/* Spotlight overlay */
.spotlight {
  position: fixed;
  inset: 0;
  pointer-events: none;
  background: radial-gradient(
    circle 200px at var(--cx) var(--cy),
    transparent 0%,
    rgba(0,0,0,0.6) 100%
  );
}
```

## Key Principles
1. Custom cursors are enhancement not replacement — always test keyboard nav too
2. Lag factor 0.1-0.15 feels natural; lower = too sluggish; higher = too rigid
3. Hide cursor on mobile/touch — `@media (pointer: coarse)` — touch has no cursor
4. Keep cursor element lightweight — no heavy DOM inside it
5. Test across browsers — Firefox sometimes stutters on cursor followers
