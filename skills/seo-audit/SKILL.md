---
name: seo-audit
description: >
  Meta tags, structured data, sitemap, robots.txt, and canonical URL patterns.
  Activate when auditing SEO or implementing technical SEO for web applications.
origin: SchoolClaude
tools: Read, Write, Edit, Grep
---

# SEO Audit

## When to Activate
- Auditing existing site for SEO issues
- Adding structured data (Schema.org)
- Setting up sitemaps and robots.txt
- Fixing canonical URL issues

## Core Patterns

- **Title tags**: 50-60 chars; unique per page; primary keyword near front; brand at end
- **Meta description**: 150-160 chars; include CTA; each page unique — not ranking factor but CTR driver
- **Open Graph**: `og:title`, `og:description`, `og:image` (1200×630px), `og:url` — required for social sharing
- **Twitter Cards**: `twitter:card: summary_large_image`, `twitter:title`, `twitter:image`
- **Canonical URL**: `<link rel="canonical">` on every page — prevents duplicate content penalties
- **Structured data**: JSON-LD preferred; `Organization`, `Product`, `Article`, `BreadcrumbList`, `FAQPage`
- **Heading hierarchy**: Single `<h1>` per page matching title; logical H2→H3 hierarchy
- **XML Sitemap**: Include all indexable URLs; exclude noindex pages; submit to Search Console
- **robots.txt**: Block `/api/`, `/admin/`, `/_next/`; allow Googlebot; reference sitemap location
- **Core Web Vitals**: Google uses LCP, INP, CLS as ranking signals — performance IS SEO

## Example Usage

```html
<!-- Complete meta tag set -->
<title>Product Name — Brand | Primary Keyword</title>
<meta name="description" content="150-char description with CTA. Learn more about X.">
<link rel="canonical" href="https://example.com/page">

<!-- Open Graph -->
<meta property="og:type" content="website">
<meta property="og:title" content="Page Title">
<meta property="og:description" content="Description">
<meta property="og:image" content="https://example.com/og-image.jpg">
<meta property="og:url" content="https://example.com/page">

<!-- Structured data -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Product Name",
  "description": "Product description",
  "offers": {
    "@type": "Offer",
    "price": "29.99",
    "priceCurrency": "USD",
    "availability": "https://schema.org/InStock"
  }
}
</script>
```

```
# robots.txt
User-agent: *
Disallow: /api/
Disallow: /admin/
Allow: /

Sitemap: https://example.com/sitemap.xml
```

## Key Principles
1. Technical SEO creates the floor — content quality determines the ceiling
2. One canonical URL per piece of content — eliminate duplicate content proactively
3. Structured data helps Google understand content — implement for every content type
4. Mobile-first indexing: Google crawls mobile version — test on mobile viewport
5. Page speed affects rankings — LCP and INP improvements are SEO investments
