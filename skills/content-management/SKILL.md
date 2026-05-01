---
name: content-management
description: >
  Headless CMS, Sanity, Contentful, and content modeling patterns.
  Activate when setting up a headless CMS or designing content models.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Content Management

## When to Activate
- Setting up Sanity or Contentful CMS
- Designing content models for a site
- Implementing CMS-driven page building
- Connecting CMS to Next.js via ISR

## Core Patterns

- **Headless CMS**: API-driven content — CMS manages content; frontend fetches and renders
- **Content modeling**: Think in entities first — `Article`, `Author`, `Category`, `Product` — then fields
- **Portable Text (Sanity)**: Rich text as JSON — renderable in any frontend; custom components for blocks
- **GROQ (Sanity)**: `*[_type == 'article' && !(_id in path('drafts.**'))]{ title, slug, author-> }` — powerful query language
- **Content references**: Link documents with references rather than embedding — enables reuse
- **Localization**: Per-field or per-document locale strategies — `title_en`, `title_he` vs separate documents
- **Preview mode**: Draft content in Next.js via `draftMode()` — editors see unpublished content
- **Webhooks → Revalidation**: CMS triggers webhook → Next.js `/api/revalidate` → ISR cache clears
- **Image optimization**: Sanity CDN URL transformations — `?w=800&auto=format` — no `next/image` config needed
- **Content validation**: Schema-level validation in CMS — required fields, format rules, content guidelines

## Example Usage

```typescript
// Sanity schema definition
// schemas/article.ts
export default {
  name: 'article',
  title: 'Article',
  type: 'document',
  fields: [
    { name: 'title', title: 'Title', type: 'string', validation: Rule => Rule.required().min(5).max(100) },
    { name: 'slug', title: 'Slug', type: 'slug', options: { source: 'title' }, validation: Rule => Rule.required() },
    { name: 'author', title: 'Author', type: 'reference', to: [{ type: 'author' }], validation: Rule => Rule.required() },
    { name: 'body', title: 'Body', type: 'array', of: [{ type: 'block' }, { type: 'image' }] },
    { name: 'publishedAt', title: 'Published At', type: 'datetime' },
  ]
};

// GROQ query in Next.js
import { createClient } from '@sanity/client';
const client = createClient({ projectId: 'xxx', dataset: 'production', useCdn: true, apiVersion: '2025-05-01' });

export async function getArticle(slug: string) {
  return client.fetch(`
    *[_type == "article" && slug.current == $slug && !(_id in path("drafts.**"))][0]{
      title,
      "slug": slug.current,
      author->{ name, image },
      body,
      publishedAt
    }
  `, { slug });
}

// Webhook revalidation
// app/api/revalidate/route.ts
export async function POST(req: Request) {
  const { secret, slug } = await req.json();
  if (secret !== process.env.REVALIDATION_SECRET) return new Response('Unauthorized', { status: 401 });
  revalidatePath(`/articles/${slug}`);
  return Response.json({ revalidated: true });
}
```

## Key Principles
1. Model content for editors, not developers — field names and structures should be intuitive to non-technical users
2. References over embedding — reusability and single source of truth for shared content
3. ISR + webhook invalidation is the optimal Next.js + CMS pattern — fresh content, fast pages
4. Always test preview mode — broken preview kills editorial workflow
5. Start simple with content model — avoid over-engineering before you know the content patterns
