---
name: rtl-expert
description: >
  Hebrew and Arabic RTL layout, bidirectional text, and CSS logical properties.
  Activate when building RTL-compatible layouts or Hebrew/Arabic interfaces.
origin: SchoolClaude
tools: Read, Write, Edit
---

# RTL Expert

## When to Activate
- Building Hebrew or Arabic interfaces
- Adding RTL support to an existing LTR app
- Fixing bidirectional text issues
- Using CSS logical properties

## Core Patterns

- **html dir**: `<html lang="he" dir="rtl">` — sets base directionality for entire page
- **CSS logical properties**: `margin-inline-start` instead of `margin-left`; `padding-block-end` instead of `padding-bottom` — automatically flips in RTL
- **Flexbox auto-RTL**: Flexbox respects `dir` attribute — no `flex-direction: row-reverse` needed
- **text-align: start**: Instead of `left` — resolves to left in LTR, right in RTL automatically
- **Bidirectional isolation**: `unicode-bidi: isolate` on elements mixing Hebrew and English — prevents overflow
- **Mirrored icons**: Navigation arrows, back buttons — must flip in RTL; use `transform: scaleX(-1)` or separate icons
- **bidi-override**: `unicode-bidi: bidi-override; direction: rtl` for Hebrew-only text blocks
- **Number direction**: Phone numbers, prices, dates stay LTR even in RTL context — wrap in `dir="ltr"` span
- **CSS writing-mode**: `writing-mode: horizontal-tb` for Hebrew — RTL is horizontal, not vertical
- **Fonts**: Hebrew needs fonts with Hebrew glyphs — `Heebo`, `Assistant`, `Rubik` are popular choices

## Example Usage

```css
/* Logical properties — RTL-safe from the start */
.card {
  margin-inline: auto;        /* Left + right margins */
  padding-block: 1rem;        /* Top + bottom padding */
  padding-inline: 1.5rem;     /* Left + right padding */
  border-inline-start: 3px solid var(--color-primary); /* Left border in LTR, right in RTL */
  text-align: start;          /* Left in LTR, right in RTL */
}

/* Navigation arrow that flips */
.back-arrow {
  transform: scaleX(1);
}
[dir="rtl"] .back-arrow {
  transform: scaleX(-1);
}

/* Mixed content — Hebrew with numbers */
.product-price {
  direction: rtl;
}
.product-price .amount {
  direction: ltr;  /* Price number stays LTR */
  unicode-bidi: embed;
}
```

```html
<!-- Hebrew page setup -->
<html lang="he" dir="rtl">
<head>
  <style>
    body {
      font-family: 'Heebo', 'Arial', sans-serif;
      direction: rtl;
    }
  </style>
</head>
<body>
  <p>שלום עולם — <span dir="ltr">Hello World</span></p>
  <p>מחיר: <span dir="ltr">₪99.90</span></p>
</body>
```

```typescript
// Dynamic RTL toggle in React
function App() {
  const { i18n } = useTranslation();
  const isRTL = i18n.dir() === 'rtl';

  return (
    <div dir={isRTL ? 'rtl' : 'ltr'} lang={i18n.language}>
      <App />
    </div>
  );
}
```

## Key Principles
1. Logical properties (`margin-inline-start`) are the future — use them from day one on all new code
2. Test Hebrew with real Hebrew content — placeholder Hebrew text reveals different issues than Latin
3. Phone numbers, URLs, and prices always stay LTR — wrap them explicitly
4. Hebrew fonts are critical — latin fonts look ugly for Hebrew glyphs; always specify a Hebrew font
5. Icons that indicate direction (arrows, play buttons) must be mirrored in RTL contexts
