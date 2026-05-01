---
name: micro-interactions
description: >
  Hover states, loading spinners, button feedback, and form animations.
  Activate when polishing interactive elements with satisfying micro-interactions.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Micro-Interactions

## When to Activate
- Polishing button hover/active states
- Building loading and skeleton states
- Form field focus/error animations
- Success and error feedback patterns

## Core Patterns

- **Button feedback loop**: Trigger → Rule → Feedback → Return cycle — every button needs all four
- **Loading states**: Skeleton screens > spinners for content loading; spinners ok for actions
- **Optimistic UI**: Update UI immediately on action; revert on error — faster perceived performance
- **Ripple effect**: CSS `:after` pseudo positioned at click point, expanding from 0 to 200%
- **Shake error**: `@keyframes shake` with `translateX(-8px, 8px, -4px, 4px, 0)` — form validation error
- **Success checkmark**: SVG path animation — stroke-dashoffset from total to 0 — satisfying completion
- **Toggle switch**: `transform: translateX()` on thumb; background color transition on container
- **Hover underline**: `width: 0%` → `width: 100%` on `::after` pseudo — elegant link hover
- **Input focus lift**: `transform: translateY(-2px)` + shadow increase on `:focus` — focus feels like lifting
- **Progress morphing**: Bar width transition + color change green on complete — clear status communication

## Example Usage

```css
/* Button with ripple effect */
.btn {
  position: relative;
  overflow: hidden;
  transition: transform 0.1s ease, box-shadow 0.15s ease;
}
.btn:active { transform: scale(0.96); }

.btn .ripple {
  position: absolute;
  border-radius: 50%;
  width: 20px; height: 20px;
  background: rgba(255,255,255,0.4);
  transform: scale(0);
  animation: ripple 0.5s ease-out;
}
@keyframes ripple {
  to { transform: scale(20); opacity: 0; }
}

/* Shake error animation */
@keyframes shake {
  0%, 100% { transform: translateX(0); }
  20%       { transform: translateX(-8px); }
  40%       { transform: translateX(8px); }
  60%       { transform: translateX(-4px); }
  80%       { transform: translateX(4px); }
}
.field-error { animation: shake 0.4s ease; }

/* Success checkmark SVG */
.checkmark-path {
  stroke-dasharray: 100;
  stroke-dashoffset: 100;
  transition: stroke-dashoffset 0.4s ease 0.1s;
}
.success .checkmark-path { stroke-dashoffset: 0; }

/* Animated underline */
.link::after {
  content: '';
  display: block;
  height: 2px;
  background: currentColor;
  width: 0%;
  transition: width 0.3s ease;
}
.link:hover::after { width: 100%; }
```

## Key Principles
1. Micro-interactions must be instant to feel responsive — < 150ms for direct manipulation
2. Every destructive action needs a confirmation micro-interaction — pause before proceeding
3. Loading states must appear within 100ms or users think the app is frozen
4. Animations should mirror real physics — things that go up should come down
5. Test on slow devices — micro-interactions can feel laggy when queued up
