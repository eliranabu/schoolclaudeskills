---
name: clean-code-patterns
description: >
  SOLID principles, DRY, naming conventions, refactoring, and code smell detection.
  Activate when reviewing code quality or refactoring towards clean architecture.
origin: SchoolClaude
tools: Read, Write, Edit, Grep
---

# Clean Code Patterns

## When to Activate
- Code quality review
- Identifying and fixing code smells
- Refactoring legacy code
- Teaching clean code principles

## Core Patterns

- **SOLID-S**: Single Responsibility — each class/function does one thing; extract when adding a second concern
- **SOLID-O**: Open/Closed — extend via polymorphism; don't modify working code to add behavior
- **SOLID-L**: Liskov Substitution — subclasses must be usable where parent is expected without surprise
- **SOLID-I**: Interface Segregation — small focused interfaces; don't force implementing unused methods
- **SOLID-D**: Dependency Inversion — depend on abstractions; inject dependencies; enables testing
- **DRY**: Three strikes — duplicate once is OK; twice is a sign; three times → extract
- **Naming**: Variables = nouns (`userCount`); Functions = verb-noun (`getUser`, `sendEmail`); Booleans = `is/has/can` prefix
- **Function length**: > 20 lines = extraction candidate; > 50 lines = God function — split urgently
- **Magic numbers**: `const MAX_RETRIES = 3` not `if (retries > 3)` — extract ALL literal values
- **Guard clauses**: Early return for invalid state — eliminates deep nesting; inverts condition, returns early

## Example Usage

```typescript
// BEFORE: deep nesting, magic numbers, unclear naming
function p(u: any) {
  if (u) {
    if (u.email) {
      if (u.age > 18) {
        if (u.subscription === 'premium') {
          return true;
        }
      }
    }
  }
  return false;
}

// AFTER: guard clauses, named constants, clear naming
const MINIMUM_AGE = 18;

function canAccessPremiumContent(user: User | null): boolean {
  if (!user) return false;
  if (!user.email) return false;
  if (user.age < MINIMUM_AGE) return false;
  return user.subscription === 'premium';
}

// SOLID-D: Dependency Inversion
interface Logger {
  log(message: string): void;
}

class UserService {
  constructor(
    private repo: UserRepository, // Interface, not concrete class
    private logger: Logger        // Interface, not console.log
  ) {}

  async createUser(data: CreateUserInput) {
    const user = await this.repo.create(data);
    this.logger.log(`User created: ${user.id}`);
    return user;
  }
}
```

## Key Principles
1. Code is read far more often than written — optimize for readability
2. Comments explain WHY, not WHAT — if you need WHAT comments, extract a named function
3. Complexity is debt — simple, boring code is preferable to clever, complex code
4. Consistent style within a team beats any particular style choice
5. Refactor incrementally — the Boy Scout Rule: leave code cleaner than you found it
