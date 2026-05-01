---
name: 3d-transforms-advanced
description: >
  CSS 3D scenes, card flips, rotating cubes, and perspective effects.
  Activate when building CSS 3D transforms, flip cards, or 3D navigation elements.
origin: SchoolClaude
tools: Read, Write, Edit
---

# 3D Transforms Advanced

## When to Activate
- Building flip card components
- Creating 3D rotating cube/carousel
- Implementing CSS 3D scene navigation
- Pricing card or feature card flip effects

## Core Patterns

- **3D stack**: `perspective` on container → `transform-style: preserve-3d` on 3D element
- **Backface**: `backface-visibility: hidden` on front/back faces — hide reversed face
- **Flip card**: Front face `rotateY(0)`, back face `rotateY(180deg)`, wrapper transitions `rotateY(180deg)` on hover
- **Perspective value**: 600-1200px for cards; 400px for dramatic; 2000px+ for subtle
- **3D cube**: 6 faces with `translateZ(halfSize)` and `rotateX/Y` of 0/90/180/270 degrees
- **Transform origin**: 3D animations use `transform-origin: center center -50px` for face pivoting
- **Camera movement**: Animate `perspective-origin` to shift viewpoint — subtle camera pan effect
- **Z-fighting**: Elements at same Z cause flicker — use `translateZ(0.1px)` offset to resolve
- **Hardware acceleration**: `will-change: transform` on animated 3D elements before animation starts
- **Nested 3D**: Each `transform-style: preserve-3d` creates new 3D context — be careful with nesting

## Example Usage

```css
/* Flip card */
.flip-wrapper {
  perspective: 800px;
}
.flip-card {
  position: relative;
  transform-style: preserve-3d;
  transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1);
}
.flip-card:hover { transform: rotateY(180deg); }

.flip-front, .flip-back {
  position: absolute;
  inset: 0;
  backface-visibility: hidden;
  -webkit-backface-visibility: hidden;
}
.flip-back { transform: rotateY(180deg); }

/* 3D Cube */
.cube {
  transform-style: preserve-3d;
  animation: spin 8s linear infinite;
}
.face {
  position: absolute;
  width: 100%; height: 100%;
  backface-visibility: hidden;
}
.face-front  { transform: translateZ(100px); }
.face-back   { transform: rotateY(180deg) translateZ(100px); }
.face-left   { transform: rotateY(-90deg) translateZ(100px); }
.face-right  { transform: rotateY(90deg) translateZ(100px); }
.face-top    { transform: rotateX(90deg) translateZ(100px); }
.face-bottom { transform: rotateX(-90deg) translateZ(100px); }

@keyframes spin { to { transform: rotateX(360deg) rotateY(360deg); } }
```

## Key Principles
1. `preserve-3d` must be on direct parent of 3D children — doesn't cascade
2. Test 3D on Safari — webkit prefix still needed for `backface-visibility`
3. 3D transforms break `overflow: hidden` — use clip-path instead
4. Too much perspective drama on content cards distracts from content
5. 3D cube performance degrades with complex content inside faces — keep faces simple
