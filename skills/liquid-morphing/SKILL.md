---
name: liquid-morphing
description: >
  Liquid animation, blob morphing, SVG path morphing, and lava lamp effects.
  Activate when building organic, fluid, or blob-based visual components.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Liquid Morphing

## When to Activate
- Creating blob or organic shape animations
- Building lava lamp background effects
- SVG path morphing transitions
- Liquid button or hover effects

## Core Patterns

- **border-radius morphing**: Animate `border-radius` with 8 values (two per corner) for organic blob shapes
- **CSS blob keyframes**: Alternate between 4-6 different `border-radius` configurations at 6-10s duration
- **SVG path morphing**: GSAP MorphSVG or Flubber.js for complex path transitions between shapes
- **Lava lamp orbs**: Multiple blobs with `mix-blend-mode: multiply/screen` layered on colored bg
- **Filter goo effect**: Parent `filter: url('#goo')` + children `filter: blur(10px)` creates viscous merge effect
- **SVG feMerge goo**: `<feGaussianBlur>` + `<feColorMatrix>` with high alpha contrast — merges nearby blobs
- **Spring blob physics**: React Spring or GSAP with `elastic` easing for rubber-like deformation
- **Squircle morphing**: Animate from circle to squircle (super-ellipse) for playful state changes
- **Gradient blob**: Radial gradient masked by blob shape — colored organic patches
- **3D blob**: Three.js sphere with vertex displacement via noise function — fully 3D liquid

## Example Usage

```css
/* CSS blob animation */
@keyframes blob {
  0%, 100% { border-radius: 60% 40% 30% 70% / 60% 30% 70% 40%; }
  25%       { border-radius: 30% 60% 70% 40% / 50% 60% 30% 60%; }
  50%       { border-radius: 50% 60% 30% 60% / 30% 70% 50% 40%; }
  75%       { border-radius: 40% 70% 50% 30% / 70% 30% 60% 50%; }
}

.blob {
  border-radius: 60% 40% 30% 70% / 60% 30% 70% 40%;
  animation: blob 8s ease-in-out infinite;
}
```

```html
<!-- SVG Goo filter -->
<svg style="display:none">
  <defs>
    <filter id="goo">
      <feGaussianBlur in="SourceGraphic" stdDeviation="10" result="blur"/>
      <feColorMatrix in="blur" mode="matrix"
        values="1 0 0 0 0  0 1 0 0 0  0 0 1 0 0  0 0 0 20 -8" result="goo"/>
      <feComposite in="SourceGraphic" in2="goo" operator="atop"/>
    </filter>
  </defs>
</svg>

<div style="filter: url('#goo')">
  <div class="blob blob-1"></div>
  <div class="blob blob-2"></div>
</div>
```

## Key Principles
1. Blob animation loops must be seamless — start and end states must match
2. Goo filter stdDeviation controls "stickiness" — higher = more viscous merge
3. Multiple blobs should animate at different speeds for organic variety
4. Performance: `will-change: border-radius` on blobs; avoid blob count > 5
5. Test morphing on mobile — complex SVG morphing can drop frames on low-end devices
