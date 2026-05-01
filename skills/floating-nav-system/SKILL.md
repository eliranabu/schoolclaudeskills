---
name: floating-nav-system
description: >
  Floating navbars, island nav, pill navigation, and macOS dock effects.
  Activate when building modern navigation systems with floating or pill aesthetics.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Floating Nav System

## When to Activate
- Building floating island navigation bars
- Creating macOS dock-style navigation
- Implementing pill or capsule navigation
- Scroll-reactive navigation that changes on scroll

## Core Patterns

- **Island nav**: `position: fixed` with small `border-radius` and glass effect — floating in space
- **Scroll detection**: Add `.scrolled` class after 50px scroll — changes nav from transparent to glass
- **Dock magnification**: CSS `scale()` on hovered item + neighbors via sibling CSS or JS
- **Active pill**: Sliding indicator under/behind active item via `transform: translateX()` on a bg element
- **Bottom mobile nav**: Fixed bottom bar with safe-area-inset padding for notch devices
- **Hide on scroll down**: Track scroll direction; `translateY(-100%)` when scrolling down, 0 when up
- **Backdrop change**: `backdrop-filter: blur(0)` → `blur(20px)` after scroll — lazy reveal
- **Underline nav**: Growing underline indicator that slides between nav items on hover/active
- **Breadcrumb**: `aria-label="breadcrumb"` + `<nav>` with `aria-current="page"` on last item
- **Keyboard nav**: All nav items reachable via Tab; arrow keys navigate within nav for accessibility

## Example Usage

```css
/* Island navigation */
.island-nav {
  position: fixed;
  top: 1rem;
  left: 50%;
  transform: translateX(-50%);
  background: rgba(255,255,255,0.08);
  backdrop-filter: blur(20px);
  border: 1px solid rgba(255,255,255,0.15);
  border-radius: 9999px;
  padding: 0.4rem;
  z-index: 100;
  transition: background 0.3s ease, box-shadow 0.3s ease;
}
.island-nav.scrolled {
  background: rgba(255,255,255,0.15);
  box-shadow: 0 8px 32px rgba(0,0,0,0.15);
}

/* Sliding active indicator */
.nav-indicator {
  position: absolute;
  background: rgba(255,255,255,0.15);
  border-radius: 9999px;
  transition: left 0.3s cubic-bezier(0.4, 0, 0.2, 1), width 0.3s ease;
}
```

```javascript
// Hide on scroll down
let lastY = 0;
window.addEventListener('scroll', () => {
  const currentY = window.scrollY;
  const nav = document.querySelector('.nav');
  nav.classList.toggle('hidden', currentY > lastY && currentY > 80);
  nav.classList.toggle('scrolled', currentY > 50);
  lastY = currentY;
});
```

## Key Principles
1. Floating navs must not overlap critical content — check on smallest viewport
2. Safe area insets are required for bottom nav on iOS — `padding-bottom: env(safe-area-inset-bottom)`
3. Active state must be immediately obvious — don't rely solely on color
4. Mobile nav items need 48px+ touch target even if visually smaller
5. Test nav accessibility with keyboard-only navigation before shipping
