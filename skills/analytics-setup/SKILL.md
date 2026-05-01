---
name: analytics-setup
description: >
  GA4, Mixpanel, custom events, funnels, and retention analysis.
  Activate when setting up product analytics or designing event tracking.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Analytics Setup

## When to Activate
- Setting up GA4 or Mixpanel
- Designing an event tracking plan
- Building funnel or retention analysis
- Implementing custom analytics events

## Core Patterns

- **Event taxonomy**: `object_verb` naming — `button_clicked`, `lesson_completed`, `payment_started`; consistent naming prevents chaos
- **Event properties**: Every event has: `user_id`, `session_id`, `timestamp`, `platform`, relevant entity IDs
- **Tracking plan**: Spreadsheet or Avo.app documenting every event, its purpose, properties, and who triggered it
- **Identify call**: `analytics.identify(userId, { email, plan, created_at })` — enriches all subsequent events
- **Group analytics**: `analytics.group(orgId, { name, plan })` for B2B — org-level metrics
- **Funnel analysis**: Define conversion steps; measure drop-off at each; focus optimization on biggest drop
- **Retention cohorts**: Day 1/7/30 retention by signup week — leading indicator of product health
- **Feature adoption**: Track `feature_used` events; build adoption curves per feature; inform roadmap
- **Privacy compliance**: IP anonymization in GA4; user consent before tracking; honor `doNotTrack`
- **Segment.io**: Write once, route to all tools — GA4, Mixpanel, Amplitude, Heap from single SDK

## Example Usage

```typescript
// Segment analytics with type safety
import Analytics from '@segment/analytics-node';

const analytics = new Analytics({ writeKey: process.env.SEGMENT_WRITE_KEY });

// Identify
analytics.identify({
  userId: user.id,
  traits: {
    email: user.email,
    plan: user.subscriptionTier,
    createdAt: user.createdAt,
    locale: user.locale
  }
});

// Track with typed events
interface LessonCompletedProperties {
  lesson_id: string;
  lesson_title: string;
  duration_seconds: number;
  score: number;
  is_first_lesson: boolean;
}

function trackLessonCompleted(userId: string, props: LessonCompletedProperties) {
  analytics.track({
    userId,
    event: 'lesson_completed',
    properties: {
      ...props,
      platform: 'web',
      app_version: process.env.APP_VERSION
    }
  });
}

// Funnel: lesson flow
// lesson_started → lesson_completed → review_shown → review_submitted
// Track each step; measure completion rates; identify highest drop-off
```

## Key Principles
1. Define your tracking plan before writing code — retrofitting tracking is expensive
2. Test events in dev with a separate `analytics-dev` source — never pollute production data
3. User identity must survive page refreshes and re-logins — use anonymous ID until identify
4. Privacy-first: collect only what you analyze; delete on request; never sell user data
5. Data quality beats data quantity — 10 well-defined events beat 100 inconsistent ones
