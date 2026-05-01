---
name: microservices-patterns
description: >
  Service mesh, API gateway, circuit breakers, and the Saga pattern.
  Activate when designing microservices architecture or solving distributed system problems.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Microservices Patterns

## When to Activate
- Designing microservice boundaries
- Implementing circuit breakers
- Handling distributed transactions with Saga
- Setting up API gateway patterns

## Core Patterns

- **Service boundaries**: Bounded contexts from DDD — services own their data; no shared databases
- **API gateway**: Single entry point — auth, rate limiting, routing, SSL termination — Kong, AWS API GW, NGINX
- **Circuit breaker**: Detect downstream failures; open circuit after threshold; half-open to probe recovery
- **Saga pattern**: Distributed transaction via choreography (events) or orchestration (coordinator)
- **Compensating transactions**: Each step has a compensating action for rollback — must be idempotent
- **Event sourcing**: Store events not state; replay to rebuild; audit trail built in
- **Service discovery**: Consul, AWS Service Discovery, Kubernetes DNS — services find each other dynamically
- **Health checks**: `/health` (liveness) + `/ready` (readiness) on every service — required for orchestrators
- **Bulkhead**: Separate thread pools per downstream — one slow service doesn't drain all resources
- **Idempotency**: Every operation safe to retry — use idempotency keys; check-then-act patterns

## Example Usage

```typescript
// Circuit breaker with opossum
import CircuitBreaker from 'opossum';

const paymentCircuit = new CircuitBreaker(callPaymentService, {
  timeout: 5000,           // 5s timeout
  errorThresholdPercentage: 50,  // Open after 50% failure rate
  resetTimeout: 30000,     // Try again after 30s
  volumeThreshold: 10      // Min 10 requests before opening
});

paymentCircuit.fallback(() => ({ success: false, reason: 'Payment service unavailable' }));
paymentCircuit.on('open', () => logger.warn('Payment circuit breaker opened'));
paymentCircuit.on('halfOpen', () => logger.info('Payment circuit breaker probing'));

// Saga with orchestration (coordinator)
class OrderSaga {
  async execute(orderId: string) {
    const steps = [
      { execute: () => this.reserveInventory(orderId), compensate: () => this.releaseInventory(orderId) },
      { execute: () => this.chargePayment(orderId),    compensate: () => this.refundPayment(orderId) },
      { execute: () => this.scheduleShipment(orderId), compensate: () => this.cancelShipment(orderId) }
    ];

    const completed: number[] = [];
    for (let i = 0; i < steps.length; i++) {
      try {
        await steps[i].execute();
        completed.push(i);
      } catch (err) {
        // Compensate in reverse
        for (const j of [...completed].reverse()) {
          await steps[j].compensate().catch(e => logger.error('Compensation failed', e));
        }
        throw err;
      }
    }
  }
}
```

## Key Principles
1. Start with a monolith — only extract services when you feel the pain of coupling
2. Shared databases between services create hidden coupling — violates service autonomy
3. Sagas are complex — prefer simple 2-phase commit if your DB supports it
4. Circuit breakers are table stakes for any microservice calling another
5. Distributed tracing is required — without it, debugging cross-service issues is impossible
