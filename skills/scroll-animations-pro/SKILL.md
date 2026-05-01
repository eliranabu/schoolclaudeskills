---
name: scroll-animations-pro
description: >
  Scroll-triggered animations, parallax, and IntersectionObserver patterns.
  Activate when implementing scroll-driven reveals, parallax, or entrance animations.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Scroll Animations Pro

## When to Activate
- Building scroll-triggered entrance animations
- Implementing parallax effects
- Creating scroll-driven progress indicators
- Section-by-section reveal experiences

## Core Patterns

- **IntersectionObserver**: Trigger animations when elements enter viewport — much better than scroll events
- **CSS Scroll-driven animations**: `animation-timeline: scroll()` — zero JS scroll-linked animations
- **Threshold array**: `threshold: [0, 0.25, 0.5, 0.75, 1]` — detect how much of element is visible
- **Once flag**: Set `unobserve()` after animation triggers — don't re-animate on scroll up
- **Stagger children**: Apply `animation-delay: calc(var(--i) * 80ms)` to child elements
- **Parallax layers**: Multiple elements moving at different speeds — CSS `transform: translateY(calc(var(--sy) * 0.3))`
- **Scroll progress**: `scroll-timeline-name: --page` → `animation-range: 0% 100%` links animation to page scroll
- **Entrance presets**: fade-up, fade-in, scale-in, slide-left — pick 2-3 max per page for consistency
- **Hardware only**: Only animate `transform` and `opacity` — layout-triggering animations jank on scroll
- **Reduced motion**: Wrap all scroll animations in `@media (prefers-reduced-motion: no-preference)`

## Example Usage

```javascript
// IntersectionObserver reveal system
const observer = new IntersectionObserver(
  (entries) => {
    entries.forEach((entry, i) => {
      if (entry.isIntersecting) {
        entry.target.style.setProperty('--delay', `${i * 80}ms`);
        entry.target.classList.add('revealed');
        observer.unobserve(entry.target);
      }
    });
  },
  { threshold: 0.2, rootMargin: '0px 0px -50px 0px' }
);

document.querySelectorAll('[data-reveal]').forEach(el => observer.observe(el));
```

```css
/* CSS scroll-driven animation */
@keyframes reveal-up {
  from { opacity: 0; transform: translateY(40px); }
  to   { opacity: 1; transform: translateY(0); }
}

[data-reveal] {
  opacity: 0;
  transform: translateY(40px);
}

[data-reveal].revealed {
  animation: reveal-up 0.6s ease forwards var(--delay, 0ms);
}

/* Native scroll-driven (Chrome 115+) */
.progress-bar {
  animation: grow-width linear both;
  animation-timeline: scroll(root);
}
@keyframes grow-width { from { width: 0% } to { width: 100% } }
```

## Key Principles
1. Scroll animations should enhance, not gate — content should be readable without them
2. Keep entrance durations between 400-800ms — faster feels cheap, slower feels slow
3. Single `IntersectionObserver` instance for all animated elements — not one per element
4. Parallax depth should be subtle (5-15%) — heavy parallax causes motion sickness
5. Always disable on `prefers-reduced-motion` — required for accessibility compliance
