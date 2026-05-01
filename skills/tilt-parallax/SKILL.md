---
name: tilt-parallax
description: >
  3D tilt cards with depth layers and gyroscope animation.
  Activate when building premium interactive cards with depth or gyroscope-reactive UI.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Tilt Parallax

## When to Activate
- Building interactive 3D tilt cards
- Creating depth-layered hover effects
- Using device gyroscope for mobile tilt
- Product cards with parallax layers

## Core Patterns

- **3D container**: `perspective: 1000px` on parent; `transform-style: preserve-3d` on tilt card
- **Tilt calculation**: `rotateX = (y - centerY) / height * maxDeg`; `rotateY = (x - centerX) / width * maxDeg`
- **Max degree**: 10-15° feels premium; >20° feels unstable and nauseous
- **Smooth transition**: Set `transition: transform 0.15s ease` during movement; remove on mouseleave for snappy reset
- **Reset spring**: On mouseleave, add spring transition and reset to `rotateX(0) rotateY(0)`
- **Layer depth**: Child elements with `translateZ(px)` values pop out of card — shine layer, label, image
- **Glare effect**: A `::after` pseudo at `linear-gradient(105deg, rgba(255,255,255,0) 40%, rgba(255,255,255,0.2) 60%, rgba(255,255,255,0) 70%)` tracks mouse position
- **Gyroscope mobile**: `DeviceOrientationEvent` — `gamma` = left/right tilt; `beta` = forward/backward
- **VanillaTilt.js**: Production-ready library for tilt with all edge cases handled
- **Reduce motion**: Disable tilt entirely for `prefers-reduced-motion: reduce` users

## Example Usage

```javascript
// Tilt card implementation
function initTilt(card) {
  const MAX = 12;

  card.addEventListener('mousemove', (e) => {
    const rect = card.getBoundingClientRect();
    const x = e.clientX - rect.left;
    const y = e.clientY - rect.top;
    const rotX = ((y / rect.height) - 0.5) * -MAX;
    const rotY = ((x / rect.width) - 0.5) * MAX;

    card.style.transform = `perspective(1000px) rotateX(${rotX}deg) rotateY(${rotY}deg)`;

    // Move glare
    const glare = card.querySelector('.glare');
    if (glare) {
      glare.style.background = `radial-gradient(circle at ${x}px ${y}px, rgba(255,255,255,0.15) 0%, transparent 60%)`;
    }
  });

  card.addEventListener('mouseleave', () => {
    card.style.transition = 'transform 0.5s cubic-bezier(0.34, 1.56, 0.64, 1)';
    card.style.transform = 'perspective(1000px) rotateX(0) rotateY(0)';
    setTimeout(() => card.style.transition = '', 500);
  });
}
```

```css
.tilt-card {
  transform-style: preserve-3d;
  will-change: transform;
}
.tilt-layer-front { transform: translateZ(30px); }
.tilt-layer-mid   { transform: translateZ(15px); }
```

## Key Principles
1. `perspective` value controls depth intensity — lower = more dramatic; higher = more subtle
2. Always reset smoothly on mouse leave — abrupt snap feels like a bug
3. Gyroscope on mobile requires `requestPermission()` on iOS 13+ — always handle the permission flow
4. Content inside tilt cards must remain readable at all tilt angles
5. Test on iPad — large screen with gyroscope is a common tilt use case
