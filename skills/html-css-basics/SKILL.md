---
name: html-css-basics
description: >
  Semantic HTML, Flexbox, Grid, Box Model patterns for beginners.
  Activate when building HTML structure or CSS layouts from scratch.
origin: SchoolClaude
tools: Read, Write, Edit
---

# HTML & CSS Basics

## When to Activate
- Building page structure from scratch
- Explaining semantic HTML to beginners
- Fixing CSS layout bugs
- Teaching Flexbox or Grid concepts

## Core Patterns

- **Semantic HTML**: Use `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<aside>`, `<footer>` — never `<div>` for everything
- **Box Model**: `content → padding → border → margin`; use `box-sizing: border-box` universally
- **Flexbox axis**: `flex-direction` sets main axis; `justify-content` = main axis alignment; `align-items` = cross axis
- **Grid areas**: Name grid areas with `grid-template-areas` for readable 2D layouts
- **Specificity order**: inline > id > class > element; avoid `!important` except for utilities
- **Reset/normalize**: Always start with a CSS reset to remove browser inconsistencies
- **Custom properties**: `--color-primary: #3b82f6;` — define all design tokens as CSS variables at `:root`
- **Responsive images**: `max-width: 100%; height: auto;` on all `<img>` elements
- **Accessibility**: Every `<img>` needs `alt`; `<label>` must link to form inputs; heading hierarchy must be logical
- **Pseudo-elements**: `::before` and `::after` for decorative content — keep them out of HTML

## Example Usage

```html
<!-- Semantic page skeleton -->
<header>
  <nav aria-label="Main navigation">
    <ul role="list">
      <li><a href="/">Home</a></li>
    </ul>
  </nav>
</header>
<main>
  <article>
    <h1>Page Title</h1>
    <p>Content here.</p>
  </article>
</main>
<footer>...</footer>
```

```css
/* Modern CSS reset baseline */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

/* Centered hero with flexbox */
.hero {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}

/* Responsive card grid */
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.5rem;
}
```

## Key Principles
1. HTML describes meaning; CSS describes appearance — never mix them
2. Write for accessibility first — it improves SEO too
3. Use Grid for 2D layouts, Flexbox for 1D alignment
4. Custom properties over hardcoded values everywhere
5. Mobile-first CSS: base styles are mobile, media queries add complexity
