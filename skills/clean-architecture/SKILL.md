---
name: clean-architecture
description: >
  Hexagonal architecture, onion architecture, DDD aggregates, ports and adapters.
  Activate when designing or refactoring towards clean architecture principles.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Clean Architecture

## When to Activate
- Designing domain-driven application architecture
- Implementing hexagonal/onion architecture
- Decoupling business logic from infrastructure
- Applying DDD concepts to complex domains

## Core Patterns

- **Dependency Rule**: Inner layers know nothing about outer layers — domain knows nothing about HTTP/DB
- **Hexagonal ports**: `UserRepository` interface (port) implemented by `PrismaUserRepository` (adapter)
- **Use cases**: Application services orchestrate domain objects; one use case = one business operation
- **Entities**: Business objects with identity and invariants — enforce business rules in entity methods
- **Value objects**: Immutable, equality by value — `Money`, `Email`, `Address` — no identity
- **Aggregate roots**: Transaction boundary; enforce consistency within aggregate; one repo per aggregate root
- **Domain events**: Raised inside domain; published after transaction — `OrderPlaced`, `UserRegistered`
- **DDD ubiquitous language**: Code uses same terms as domain experts — no translation between business and dev
- **Anti-corruption layer**: Translates between your domain model and third-party models — prevents coupling
- **Repository interface**: `findById(id: UserId): Promise<User | null>` — no SQL in domain layer

## Example Usage

```typescript
// Clean Architecture folder structure
// src/
//   domain/          <- Enterprise business rules (no dependencies)
//     entities/
//     value-objects/
//     repositories/  <- Interfaces only
//     services/
//   application/     <- Application business rules (depends on domain)
//     use-cases/
//     dtos/
//   infrastructure/  <- Frameworks and drivers (depends on application)
//     repositories/  <- Concrete implementations
//     database/
//     http/
//   interface/       <- Delivery mechanisms (HTTP, CLI, etc.)
//     controllers/
//     presenters/

// Domain entity
class Order {
  private items: OrderItem[] = [];
  private status: OrderStatus = 'pending';

  addItem(product: Product, quantity: number): void {
    if (this.status !== 'pending') throw new Error('Cannot modify a submitted order');
    this.items.push(new OrderItem(product, quantity));
  }

  submit(): OrderSubmitted {
    if (this.items.length === 0) throw new Error('Order must have items');
    this.status = 'submitted';
    return new OrderSubmitted(this.id, this.items, this.total());
  }
}

// Port (interface in domain layer)
interface OrderRepository {
  findById(id: OrderId): Promise<Order | null>;
  save(order: Order): Promise<void>;
}

// Use case (application layer)
class PlaceOrderUseCase {
  constructor(
    private orderRepo: OrderRepository,  // Injected — decoupled
    private eventBus: EventBus
  ) {}

  async execute(command: PlaceOrderCommand): Promise<void> {
    const order = new Order(OrderId.generate());
    for (const item of command.items) {
      order.addItem(item.product, item.quantity);
    }
    const event = order.submit();
    await this.orderRepo.save(order);
    await this.eventBus.publish(event);
  }
}
```

## Key Principles
1. The domain layer is the most important layer — keep it pure, framework-free, easily testable
2. Dependencies point inward only — violating this is what makes code hard to test and change
3. Use cases are the application's public API — one use case per business operation
4. Test domain logic in isolation — no DB, no HTTP, no mocks needed for pure domain tests
5. DDD aggregate boundaries are transaction boundaries — be deliberate about aggregate size
