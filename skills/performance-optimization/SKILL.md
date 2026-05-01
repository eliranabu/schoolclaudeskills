---
name: performance-optimization
description: >
  Core Web Vitals, LCP, FID, CLS, code splitting, and bundle optimization.
  Activate when optimizing web performance metrics or reducing bundle size.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# Performance Optimization

## When to Activate
- Improving Core Web Vitals scores
- Reducing JavaScript bundle size
- Eliminating layout shift (CLS)
- Optimizing image loading and LCP

## Core Patterns

- **LCP target**: Largest Contentful Paint < 2.5s — hero image/text; preload with `<link rel="preload">`
- **FID/INP target**: Interaction to Next Paint < 200ms — break up long tasks; use `scheduler.yield()`
- **CLS target**: Cumulative Layout Shift < 0.1 — always set `width/height` on images; reserve skeleton space
- **Bundle analysis**: `npx vite-bundle-visualizer` or `webpack-bundle-analyzer` — find large deps
- **Tree shaking**: Named imports only — `import { debounce } from 'lodash-es'` not `import _ from 'lodash'`
- **Code splitting**: Route-level with `lazy()`; component-level for heavy third-party widgets
- **Image optimization**: WebP/AVIF formats; `srcset` for responsive; `loading="lazy"` for below-fold
- **Font optimization**: `font-display: swap`; subset with `unicode-range`; preload critical fonts
- **Critical CSS**: Inline above-fold CSS; defer non-critical stylesheets
- **Resource hints**: `<link rel="preconnect">` for third-party origins; `dns-prefetch` as fallback

## Example Usage

```html
<!-- Preload LCP image -->
<link rel="preload" as="image" href="/hero.webp" fetchpriority="high">

<!-- Responsive optimized image -->
<img
  src="/hero-800.webp"
  srcset="/hero-400.webp 400w, /hero-800.webp 800w, /hero-1600.webp 1600w"
  sizes="(max-width: 600px) 100vw, 50vw"
  width="800" height="450"
  alt="Hero"
  fetchpriority="high"
>

<!-- Preconnect to API -->
<link rel="preconnect" href="https://api.example.com">
```

```javascript
// Break up long task
async function processLargeList(items) {
  const BATCH = 50;
  for (let i = 0; i < items.length; i += BATCH) {
    processBatch(items.slice(i, i + BATCH));
    if (i + BATCH < items.length) {
      await scheduler.yield(); // Yield to browser between batches
    }
  }
}

// Dynamic import for heavy component
const HeavyChart = lazy(() =>
  import('./HeavyChart').then(m => ({ default: m.HeavyChart }))
);
```

## Key Principles
1. Measure before optimizing — PageSpeed Insights and WebPageTest give real data
2. LCP is usually an image — preload it and serve in modern format (WebP/AVIF)
3. Layout shift is a content problem — designers must specify dimensions upfront
4. Every KB of JS costs parse + execute time on mobile — be ruthless about deps
5. Real user monitoring (RUM) with Core Web Vitals API catches field issues lab tools miss
