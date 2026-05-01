---
name: particle-systems
description: >
  Particles, confetti, fireworks, and sparks — high-performance canvas systems.
  Activate when building particle effects, confetti celebrations, or ambient particles.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Particle Systems

## When to Activate
- Building confetti celebration effects
- Creating ambient floating particle backgrounds
- Implementing fireworks or sparkle effects
- Canvas-based interactive particle systems

## Core Patterns

- **Object pooling**: Pre-allocate particle array; reuse dead particles — avoid GC pressure
- **Canvas 2D**: Use offscreen canvas for heavy particle work; composite to main canvas
- **RAF loop**: Single `requestAnimationFrame` loop; clear + draw each frame
- **Gravity/wind**: `vy += gravity; vx += wind` per frame — simple but convincing physics
- **Fade out**: Reduce `alpha` each frame; remove when alpha ≤ 0 — smooth disappear
- **Burst origin**: Click/trigger sets burst position; particles spread in arc with randomized velocity
- **Color variation**: HSL with randomized hue per particle; fixed saturation/lightness for cohesion
- **Particle shapes**: Circle (fast), square (rotate-able), triangle, custom emoji via canvas `fillText`
- **Respawn boundary**: Wrap particles at viewport edge for infinite ambient systems
- **Performance target**: 200 particles at 60fps is typical safe limit; profile before going above

## Example Usage

```javascript
// High-performance confetti system
class ConfettiSystem {
  constructor(canvas) {
    this.ctx = canvas.getContext('2d');
    this.particles = [];
    this.canvas = canvas;
  }

  burst(x, y, count = 80) {
    for (let i = 0; i < count; i++) {
      const angle = (Math.PI * 2 * i) / count + Math.random() * 0.5;
      const speed = 3 + Math.random() * 5;
      this.particles.push({
        x, y,
        vx: Math.cos(angle) * speed,
        vy: Math.sin(angle) * speed - 5,
        color: `hsl(${Math.random() * 360} 90% 60%)`,
        alpha: 1,
        size: 4 + Math.random() * 6,
        rot: Math.random() * Math.PI * 2,
        rotV: (Math.random() - 0.5) * 0.2
      });
    }
  }

  update() {
    const { ctx, canvas } = this;
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    this.particles = this.particles.filter(p => p.alpha > 0.01);

    for (const p of this.particles) {
      p.x += p.vx;
      p.y += p.vy;
      p.vy += 0.2; // gravity
      p.vx *= 0.99; // air resistance
      p.alpha -= 0.012;
      p.rot += p.rotV;

      ctx.save();
      ctx.globalAlpha = p.alpha;
      ctx.fillStyle = p.color;
      ctx.translate(p.x, p.y);
      ctx.rotate(p.rot);
      ctx.fillRect(-p.size/2, -p.size/2, p.size, p.size);
      ctx.restore();
    }

    requestAnimationFrame(() => this.update());
  }
}
```

## Key Principles
1. Object pooling prevents garbage collection stutters at scale
2. Batch state changes: set `fillStyle` once per color group if possible
3. Use `requestAnimationFrame` timing (delta time) for consistent speed at different frame rates
4. Offscreen canvas for heavy computation; composite to visible canvas
5. Always cap particle count — unbounded systems cause device overheating
