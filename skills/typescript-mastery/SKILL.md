---
name: typescript-mastery
description: >
  Advanced generics, utility types, conditional types, and Zod runtime validation.
  Activate when working with advanced TypeScript type patterns or runtime type safety.
origin: SchoolClaude
tools: Read, Write, Edit
---

# TypeScript Mastery

## When to Activate
- Building advanced generic type utilities
- Runtime type validation with Zod
- Type narrowing and discriminated unions
- Inferring types from schema definitions

## Core Patterns

- **Discriminated unions**: `type Shape = { kind: 'circle'; radius: number } | { kind: 'square'; side: number }`
- **Generic constraints**: `function first<T extends readonly unknown[]>(arr: T): T[0]`
- **Conditional types**: `type IsArray<T> = T extends any[] ? true : false`
- **Infer keyword**: `type ReturnType<T> = T extends (...args: any[]) => infer R ? R : never`
- **Template literal types**: `type EventName = \`on${Capitalize<string>}\``
- **Mapped types**: `type Partial<T> = { [K in keyof T]?: T[K] }`
- **Zod schemas**: Define once, infer TypeScript type — `const schema = z.object({...}); type T = z.infer<typeof schema>`
- **Satisfies operator**: `const config = { port: 3000 } satisfies Config` — checks without widening
- **const assertion**: `const config = { env: 'production' } as const` — narrows to literal type
- **NoInfer utility**: `function set<T>(value: NoInfer<T>)` — prevents inference from that parameter

## Example Usage

```typescript
// Discriminated union with exhaustive check
type ApiResponse<T> =
  | { status: 'success'; data: T }
  | { status: 'error'; error: string }
  | { status: 'loading' };

function handleResponse<T>(response: ApiResponse<T>) {
  switch (response.status) {
    case 'success': return response.data;
    case 'error': throw new Error(response.error);
    case 'loading': return null;
    default: response satisfies never; // TypeScript error if not exhaustive
  }
}

// Zod schema with inferred types
import { z } from 'zod';

const UserSchema = z.object({
  id: z.string().uuid(),
  email: z.string().email(),
  role: z.enum(['admin', 'user', 'moderator']),
  createdAt: z.coerce.date(),
});

type User = z.infer<typeof UserSchema>;

function parseUser(data: unknown): User {
  return UserSchema.parse(data); // Throws ZodError with detailed message
}

// Advanced generic — typed event emitter
type EventMap = Record<string, unknown>;

class Emitter<Events extends EventMap> {
  #handlers = new Map<keyof Events, Set<Function>>();

  on<K extends keyof Events>(event: K, handler: (data: Events[K]) => void) {
    if (!this.#handlers.has(event)) this.#handlers.set(event, new Set());
    this.#handlers.get(event)!.add(handler);
  }

  emit<K extends keyof Events>(event: K, data: Events[K]) {
    this.#handlers.get(event)?.forEach(h => h(data));
  }
}
```

## Key Principles
1. Type assertions (`as`) are escape hatches — prefer type guards for safety
2. Zod is the gold standard for runtime validation — use it at API boundaries
3. Discriminated unions with `never` exhaustiveness checks prevent silent bugs
4. `satisfies` operator validates without widening — use on config objects
5. Enable `strict: true` in tsconfig — soft TypeScript has the worst of both worlds
