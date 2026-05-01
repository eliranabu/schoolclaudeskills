---
name: vercel-expert
description: >
  Vercel deployments, Edge functions, ISR, cron jobs, and environment variables.
  Activate when deploying to Vercel or configuring Vercel-specific features.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# Vercel Expert

## When to Activate
- Deploying Next.js or other frameworks to Vercel
- Setting up Edge functions and middleware
- Configuring ISR (Incremental Static Regeneration)
- Managing environment variables across environments

## Core Patterns

- **Deployment types**: Serverless Functions (Node.js, Python), Edge Functions (V8, < 1ms cold start), Static
- **Edge middleware**: `middleware.ts` at root — auth, A/B testing, redirects — runs before page renders
- **ISR with Next.js**: `revalidate` in fetch options or Route Segment config — background revalidation
- **On-Demand ISR**: `res.revalidate('/path')` via webhook — trigger from CMS on content update
- **Cron jobs**: `vercel.json` with `crons` array — up to 2 crons on free tier; auto-invokes serverless fn
- **Environment variables**: Project settings → Environment → `VERCEL_ENV` discriminates dev/preview/prod
- **Preview deployments**: Every branch gets unique URL — share with stakeholders before merging
- **Analytics**: Vercel Web Analytics — privacy-friendly; Edge Config for feature flags
- **Edge Config**: Near-zero latency global config store — feature flags, redirects, blocked IPs
- **Build cache**: Vercel caches `node_modules` and build outputs — `VERCEL_CACHE` env controls

## Example Usage

```typescript
// Next.js App Router with ISR
// app/blog/[slug]/page.tsx
export const revalidate = 3600; // Revalidate every hour

export async function generateStaticParams() {
  const posts = await getPosts();
  return posts.map(p => ({ slug: p.slug }));
}

// Edge middleware for auth
// middleware.ts
import { NextRequest, NextResponse } from 'next/server';

export function middleware(request: NextRequest) {
  const token = request.cookies.get('token')?.value;
  const isProtected = request.nextUrl.pathname.startsWith('/dashboard');

  if (isProtected && !token) {
    return NextResponse.redirect(new URL('/login', request.url));
  }

  // A/B test header
  const response = NextResponse.next();
  if (!request.cookies.has('ab-variant')) {
    const variant = Math.random() > 0.5 ? 'a' : 'b';
    response.cookies.set('ab-variant', variant);
  }
  return response;
}

export const config = { matcher: ['/dashboard/:path*', '/'] };
```

```json
// vercel.json
{
  "crons": [
    {
      "path": "/api/cron/daily-digest",
      "schedule": "0 9 * * *"
    }
  ]
}
```

## Key Principles
1. Edge functions have no Node.js API — only Web APIs available; check compatibility before migrating
2. Serverless functions have 10s timeout on hobby, 60s on pro — set explicit timeout in config
3. Always test preview deployments before merging to main — they are production-equivalent
4. Environment variables set in Vercel dashboard override those in `.env.local` in production
5. ISR revalidation runs in background — first request after TTL gets stale data; second gets fresh
