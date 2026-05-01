---
name: supabase-expert
description: >
  Supabase auth, RLS policies, realtime subscriptions, and Edge Functions.
  Activate when building on Supabase or configuring its features.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# Supabase Expert

## When to Activate
- Setting up Supabase authentication
- Writing Row Level Security policies
- Implementing realtime subscriptions
- Deploying Supabase Edge Functions

## Core Patterns

- **Auth providers**: Email+password, Magic Link, OAuth (Google, GitHub, Apple) — configure in dashboard
- **RLS fundamentals**: Row Level Security enabled by default on new tables; always write policies before exposing data
- **Policy types**: SELECT (read), INSERT, UPDATE, DELETE — each needs its own policy
- **auth.uid()**: Current authenticated user ID in PostgreSQL — use in RLS policies
- **Realtime**: Subscribe to `INSERT/UPDATE/DELETE` on any table — enable replication in settings
- **Edge Functions**: Deno-based TypeScript; deploy with `supabase functions deploy`; invoke via HTTPS
- **Storage**: Buckets with policies — `storage.foldername(name, bucket_id)` in policies
- **Supabase client**: `createClient` on client; `createServerClient` in SSR/API routes
- **Database functions**: PostgreSQL functions called via RPC — `supabase.rpc('function_name', { arg })`
- **Webhooks**: Database webhooks trigger Edge Functions on row changes — event-driven architecture

## Example Usage

```sql
-- Row Level Security policies
ALTER TABLE posts ENABLE ROW LEVEL SECURITY;

-- Users can read all published posts
CREATE POLICY "Public posts are visible"
  ON posts FOR SELECT
  USING (status = 'published');

-- Users can only edit their own posts
CREATE POLICY "Users manage own posts"
  ON posts FOR ALL
  USING (auth.uid() = author_id)
  WITH CHECK (auth.uid() = author_id);

-- Users in 'admin' role see everything
CREATE POLICY "Admins see all"
  ON posts FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM user_roles
      WHERE user_id = auth.uid() AND role = 'admin'
    )
  );
```

```typescript
// Client with realtime subscription
import { createClient } from '@supabase/supabase-js';

const supabase = createClient(SUPABASE_URL, SUPABASE_ANON_KEY);

// Auth
const { data, error } = await supabase.auth.signInWithPassword({
  email: 'user@example.com', password: 'password'
});

// Realtime subscription
const channel = supabase
  .channel('posts-changes')
  .on('postgres_changes', {
    event: 'INSERT',
    schema: 'public',
    table: 'posts',
    filter: `room_id=eq.${roomId}`
  }, (payload) => {
    setMessages(prev => [...prev, payload.new]);
  })
  .subscribe();

// Cleanup
return () => supabase.removeChannel(channel);
```

## Key Principles
1. Enable RLS on every table before making it accessible — security first, then add policies
2. Test RLS policies by logging in as different users and running queries in the SQL editor
3. Realtime requires setting up Publication in Database → Replication section first
4. Edge Functions cold start ~50ms — use for webhooks, not in hot path API calls
5. Never expose `service_role` key client-side — it bypasses all RLS policies
