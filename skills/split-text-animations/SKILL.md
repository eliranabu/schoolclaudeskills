---
name: split-text-animations
description: >
  Letter-by-letter, word-by-word, typewriter, and scramble text animations.
  Activate when animating text entrances or building dynamic text effects.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Split Text Animations

## When to Activate
- Animating hero headline entrances
- Building typewriter or scramble text effects
- Word-by-word or character-by-character reveals
- Text that draws attention on page load

## Core Patterns

- **Split DOM**: Wrap each character/word in `<span>` — animate individually via CSS variables `--i`
- **Stagger via --i**: `animation-delay: calc(var(--i) * 30ms)` — sequential character entrance
- **GSAP SplitText**: Professional library for robust text splitting including line wrapping
- **Scramble effect**: Cycle through random chars before settling on correct letter — hacker aesthetic
- **Typewriter**: Set `opacity: 1` on chars one at a time on interval; add blinking cursor after last char
- **Blur entrance**: Chars enter from `filter: blur(8px)` to `blur(0)` + `opacity: 0 → 1`
- **Slide up**: Wrap each line in `overflow: hidden` parent; chars slide from `translateY(110%)` to `0`
- **Word mask**: `clip-path: inset(0 100% 0 0)` animating to `inset(0 0% 0 0)` — elegant word reveal
- **Kinetic type**: Each word moves on a different axis for energetic, chaotic title treatment
- **Accessible**: Always add `aria-label` on parent with full text; animated spans are `aria-hidden`

## Example Usage

```javascript
// Character split with stagger
function splitChars(el) {
  const text = el.textContent;
  el.innerHTML = text.split('').map((char, i) =>
    `<span style="--i:${i}" aria-hidden="true">${char === ' ' ? '&nbsp;' : char}</span>`
  ).join('');
  el.setAttribute('aria-label', text);
}

// Scramble effect
function scramble(el, finalText, duration = 1200) {
  const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZאבגדהוזחטי0123456789';
  const frames = Math.floor(duration / 16);
  let frame = 0;

  const interval = setInterval(() => {
    el.textContent = finalText.split('').map((char, i) => {
      if (i < (frame / frames) * finalText.length) return char;
      return chars[Math.floor(Math.random() * chars.length)];
    }).join('');

    if (++frame >= frames) clearInterval(interval);
  }, 16);
}
```

```css
/* Blur-in char animation */
@keyframes char-enter {
  from { opacity: 0; filter: blur(6px); transform: translateY(20px); }
  to   { opacity: 1; filter: blur(0);   transform: translateY(0); }
}

.split-char span {
  display: inline-block;
  animation: char-enter 0.5s ease forwards var(--delay, 0s);
  animation-delay: calc(var(--i) * 0.03s);
  opacity: 0;
}
```

## Key Principles
1. Always preserve accessible full text in `aria-label` on the parent element
2. Spaces must become `&nbsp;` or they collapse — splitting removes normal space
3. Animation should complete quickly — >2s for a headline loses user attention
4. Test with long text — scramble/split breaks on very long strings or wrapping lines
5. Lines wrapping mid-word during animation looks broken — split by word for wrapping headings
