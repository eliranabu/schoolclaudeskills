---
name: neon-glow-system
description: >
  Neon lights, cyberpunk aesthetic, LED borders, and pulse animations in CSS.
  Activate when building dark, glowing, cyberpunk, or synthwave UI.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Neon Glow System

## When to Activate
- Building cyberpunk or synthwave interfaces
- Creating glowing border or text effects
- Implementing LED-style indicator lights
- Dark mode designs with electric color accents

## Core Patterns

- **Text neon**: `text-shadow` with multiple layers — inner white core, mid-color glow, outer diffuse
- **Box neon**: `box-shadow` same layering — `0 0 2px #fff, 0 0 10px color, 0 0 40px color, 0 0 80px color`
- **Flicker animation**: Random `opacity` keyframes at 92%, 98%, 97%, 100% — simulate real neon tube
- **Neon palette**: Cyan `#00ffff`, hot pink `#ff2d78`, electric blue `#0080ff`, acid green `#39ff14`
- **Scan lines**: Repeating-linear-gradient overlay at 2px intervals with 3% opacity
- **Grid floor**: CSS perspective + vanishing point gradient for retrowave floor effect
- **Pulse ring**: `@keyframes` animating `box-shadow` spread radius from 0 to 30px and back
- **LED dot**: 8px circle with `box-shadow: 0 0 0 2px color, 0 0 8px color` — perfect status indicator
- **CRT curve**: `border-radius: 50% / 8%` on screen wrapper for old monitor shape
- **Dark background**: Neon REQUIRES near-black bg (#0a0a0f or #060610) — never use on light backgrounds

## Example Usage

```css
/* Neon text system */
.neon-cyan {
  color: #fff;
  text-shadow:
    0 0 2px #fff,
    0 0 10px #0ff,
    0 0 30px #0ff,
    0 0 80px #0ff,
    0 0 100px #0ff;
}

/* Neon border box */
.neon-box {
  border: 2px solid #ff2d78;
  box-shadow:
    0 0 4px #ff2d78,
    0 0 15px #ff2d78,
    inset 0 0 4px #ff2d78,
    inset 0 0 15px rgba(255, 45, 120, 0.2);
}

/* Flicker keyframes */
@keyframes neon-flicker {
  0%, 19%, 21%, 23%, 25%, 54%, 56%, 100% { opacity: 1; }
  20%, 24%, 55% { opacity: 0.4; }
}

.neon-sign {
  animation: neon-flicker 6s infinite;
}

/* Pulse ring */
@keyframes pulse-ring {
  0%   { box-shadow: 0 0 0 0 rgba(0, 255, 255, 0.6); }
  70%  { box-shadow: 0 0 0 20px rgba(0, 255, 255, 0); }
  100% { box-shadow: 0 0 0 0 rgba(0, 255, 255, 0); }
}
```

## Key Principles
1. Less is more — three neon accents max per screen or it becomes overwhelming
2. Neon glows need shadows in multiple layers to look authentic
3. Flicker should be rare and brief — constant flicker causes eye strain
4. Use neon for interactive state changes (hover, active) not static decoration
5. Performance: `text-shadow` is cheaper than `filter: drop-shadow()` for text
