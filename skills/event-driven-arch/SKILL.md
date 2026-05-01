---
name: event-driven-arch
description: >
  Event sourcing, CQRS, outbox pattern, and eventual consistency.
  Activate when designing event-driven systems or implementing CQRS.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Event-Driven Architecture

## When to Activate
- Implementing event sourcing
- Setting up CQRS (Command Query Responsibility Segregation)
- Solving the dual-write problem with the outbox pattern
- Designing for eventual consistency

## Core Patterns

- **Events vs Commands**: Commands = intent (PlaceOrder); Events = fact (OrderPlaced) — immutable past tense
- **Event store**: Append-only table of events; never update or delete; replay to rebuild any state
- **CQRS split**: Write model = command handlers + domain; Read model = optimized projections for queries
- **Outbox pattern**: Write event to same DB transaction as state change; separate process publishes to bus
- **Idempotency**: Event handlers must be idempotent — event may be delivered more than once
- **Event versioning**: Add `version` field; handle multiple versions in handlers; event upcasting for old events
- **Projections**: Build read models by replaying events — rebuild from scratch if projection changes
- **Aggregate root**: Raises domain events internally; publish after transaction commits; not before
- **Eventual consistency**: Reads may lag behind writes — communicate to users; use `version` for optimistic concurrency
- **Snapshots**: Periodically snapshot aggregate state — don't replay 10,000 events for every request

## Example Usage

```typescript
// Event store schema
interface DomainEvent {
  id: string;
  aggregateId: string;
  aggregateType: string;
  eventType: string;
  eventVersion: number;
  payload: Record<string, unknown>;
  metadata: { userId: string; timestamp: string; correlationId: string };
}

// Outbox pattern
async function placeOrder(command: PlaceOrderCommand, db: DB) {
  await db.transaction(async (tx) => {
    // 1. Update aggregate state
    const order = await createOrder(command);
    await tx.insert('orders', order);

    // 2. Write event to outbox (same transaction!)
    await tx.insert('outbox', {
      id: crypto.randomUUID(),
      topic: 'orders',
      payload: JSON.stringify({ type: 'OrderPlaced', orderId: order.id }),
      createdAt: new Date()
    });
    // If transaction fails, BOTH rollback — no dual-write problem
  });
}

// Outbox publisher (background process)
async function publishOutbox(db: DB, eventBus: EventBus) {
  const pending = await db.query('SELECT * FROM outbox WHERE published_at IS NULL LIMIT 100');
  for (const record of pending) {
    await eventBus.publish(record.topic, record.payload);
    await db.update('outbox', { published_at: new Date() }, { id: record.id });
  }
}
```

## Key Principles
1. Events are facts — they happened; never delete or modify them; only append
2. The outbox pattern is the production solution to dual-write — use it for critical events
3. CQRS adds complexity — only use when read and write models truly diverge significantly
4. Rebuild projections freely — the event log is the source of truth, not the projection
5. Version your events from day one — schema evolution without versioning is painful
