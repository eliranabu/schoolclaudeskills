---
name: error-tracking
description: >
  Sentry integration, error boundaries, source maps, and alerting rules.
  Activate when setting up error tracking or debugging production errors.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Error Tracking

## When to Activate
- Setting up Sentry for a new project
- Debugging production errors
- Adding React error boundaries
- Configuring alert routing

## Core Patterns

- **Sentry init**: Initialize before any other code; set `dsn`, `environment`, `release`, `tracesSampleRate`
- **Release tracking**: Tag errors with `release: process.env.VERCEL_GIT_COMMIT_SHA` — correlate errors to deploys
- **Source maps**: Upload source maps in CI — without them, stack traces show minified code
- **User context**: `Sentry.setUser({ id, email })` after login — identify who experienced each error
- **Custom tags/context**: `Sentry.setTag('feature', 'checkout')` — filter errors by business context
- **React Error Boundary**: `Sentry.ErrorBoundary` component — catches render errors; shows fallback UI
- **Performance monitoring**: `tracesSampleRate: 0.1` (10%) — captures transactions for performance issues
- **Breadcrumbs**: Automatically captured (XHR, clicks, console) — shows path to error
- **Alerts**: Route by severity × volume; silence noisy alerts; page on critical × high volume
- **Issue grouping**: Fingerprinting — group related errors; separate unrelated ones with custom fingerprints

## Example Usage

```typescript
// Sentry initialization (Next.js App Router)
// sentry.client.config.ts
import * as Sentry from "@sentry/nextjs";

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  environment: process.env.NODE_ENV,
  release: process.env.VERCEL_GIT_COMMIT_SHA,
  tracesSampleRate: process.env.NODE_ENV === 'production' ? 0.1 : 1.0,
  replaysSessionSampleRate: 0.01, // 1% session replay
  replaysOnErrorSampleRate: 1.0,  // 100% replay on error

  beforeSend(event) {
    // Scrub PII
    if (event.user?.email) {
      event.user.email = '[redacted]';
    }
    return event;
  }
});
```

```tsx
// React error boundary
import * as Sentry from '@sentry/react';

function App() {
  return (
    <Sentry.ErrorBoundary
      fallback={({ error, resetError }) => (
        <div>
          <h2>Something went wrong</h2>
          <button onClick={resetError}>Try again</button>
        </div>
      )}
      onError={(error) => {
        // Additional reporting
        analytics.track('Error Shown to User', { message: error.message });
      }}
    >
      <MainApp />
    </Sentry.ErrorBoundary>
  );
}

// Manual error capture with context
async function processPayment(orderId: string) {
  try {
    return await stripe.charge(orderId);
  } catch (err) {
    Sentry.withScope(scope => {
      scope.setTag('payment.provider', 'stripe');
      scope.setContext('order', { orderId });
      Sentry.captureException(err);
    });
    throw err;
  }
}
```

## Key Principles
1. Initialize Sentry before any other code or errors at startup are missed
2. Source maps are required — minified stack traces are undebuggable in production
3. Set user context immediately after authentication — otherwise errors are anonymous
4. Alert fatigue kills monitoring effectiveness — tune thresholds; silence noisy rules
5. Never log PII in errors — scrub emails, IPs, tokens in `beforeSend` hook
