---
name: graphql-expert
description: >
  GraphQL schema design, resolvers, DataLoader, N+1 prevention, and subscriptions.
  Activate when building or optimizing GraphQL APIs.
origin: SchoolClaude
tools: Read, Write, Edit
---

# GraphQL Expert

## When to Activate
- Designing GraphQL schemas
- Fixing N+1 query problems with DataLoader
- Adding GraphQL subscriptions
- Implementing authentication and authorization in resolvers

## Core Patterns

- **Schema-first design**: Define types before implementation — SDL drives the API contract
- **DataLoader**: Batch and cache DB calls per request — essential for preventing N+1
- **Connections spec**: Use Relay cursor pagination (`edges`, `node`, `pageInfo`) for lists
- **Nullability**: Be conservative — only mark fields non-null if they truly can never be null
- **Resolver chain**: Root → parent → field resolvers — each gets `(parent, args, context, info)`
- **Auth in context**: Resolve user from token in context factory; check `ctx.user` in resolvers
- **Field-level authorization**: `@auth` directive or explicit checks per resolver — not just route-level
- **Subscription transport**: GraphQL over WebSocket (graphql-ws library); use for real-time features
- **Error handling**: `GraphQLError` with extensions `{ code, field }` — structured errors not thrown strings
- **Persisted queries**: Client sends hash → server returns cached query — reduces payload + prevents abuse

## Example Usage

```typescript
// DataLoader to prevent N+1
const userLoader = new DataLoader(async (ids: readonly string[]) => {
  const users = await db.user.findMany({ where: { id: { in: ids as string[] } } });
  return ids.map(id => users.find(u => u.id === id) ?? null);
});

// Resolver with DataLoader
const resolvers = {
  Post: {
    author: (post, _args, ctx) => ctx.loaders.user.load(post.authorId)
  },
  Query: {
    posts: (_parent, { first, after }, ctx) => {
      ctx.user ?? throw new GraphQLError('Not authenticated', { extensions: { code: 'UNAUTHENTICATED' } });
      return getPosts({ first, after });
    }
  }
};

// Subscription resolver
const subscriptions = {
  messageAdded: {
    subscribe: withFilter(
      () => pubsub.asyncIterator('MESSAGE_ADDED'),
      (payload, args) => payload.messageAdded.roomId === args.roomId
    )
  }
};
```

## Key Principles
1. DataLoader is not optional — every list resolver MUST batch or you have N+1
2. Never expose internal DB errors to clients — catch and rethrow with GraphQLError
3. Depth limiting + complexity analysis prevents DoS via deeply nested queries
4. Nullable fields let clients handle partial data gracefully — prefer nullable over crashing
5. Test queries with `graphql-inspector` to detect breaking schema changes before deploy
