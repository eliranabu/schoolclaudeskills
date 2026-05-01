---
name: testing-mastery
description: >
  Unit tests, E2E, TDD, mocking, Vitest, Jest, and Playwright patterns.
  Activate when writing tests or setting up testing infrastructure.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# Testing Mastery

## When to Activate
- Writing unit or integration tests
- Setting up Playwright E2E tests
- Implementing TDD workflow
- Mocking external services

## Core Patterns

- **Testing pyramid**: Many unit tests → fewer integration → few E2E — inverted pyramid is expensive and slow
- **Arrange-Act-Assert**: Structure every test in 3 clear phases; add blank lines between them
- **Test names**: `it('should [behavior] when [condition]')` — describes expected behavior, not implementation
- **Vitest**: Same config as Vite; faster than Jest; `expect`, `vi.mock`, `vi.fn`, `beforeEach`
- **MSW for mocking**: Mock Service Worker intercepts network — realistic mocks without coupling to implementation
- **Test doubles**: Fake > Mock > Stub for in-process dependencies; MSW for HTTP; testcontainers for DB
- **Snapshot tests**: Only for stable, intentional outputs (JSX snapshots break on unrelated changes)
- **Playwright selectors**: Prefer `getByRole`, `getByLabel`, `getByText` — resilient to UI changes
- **Coverage targets**: 80% line coverage minimum; 100% on critical paths (auth, payment)
- **Test isolation**: Each test fully independent; `beforeEach` resets state; no shared mutable state

## Example Usage

```typescript
// Vitest unit test with AAA pattern
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { UserService } from './userService';
import { UserRepository } from './userRepository';

describe('UserService', () => {
  let repo: ReturnType<typeof vi.fn>;
  let service: UserService;

  beforeEach(() => {
    repo = { findById: vi.fn(), save: vi.fn() };
    service = new UserService(repo as unknown as UserRepository);
  });

  it('should throw when user not found', async () => {
    // Arrange
    repo.findById.mockResolvedValue(null);

    // Act & Assert
    await expect(service.getUser('nonexistent')).rejects.toThrow('User not found');
    expect(repo.findById).toHaveBeenCalledWith('nonexistent');
  });
});
```

```typescript
// Playwright E2E test
import { test, expect } from '@playwright/test';

test('user can login and see dashboard', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Email').fill('test@example.com');
  await page.getByLabel('Password').fill('password123');
  await page.getByRole('button', { name: 'Log in' }).click();

  await expect(page).toHaveURL('/dashboard');
  await expect(page.getByRole('heading', { name: 'Welcome' })).toBeVisible();
});
```

## Key Principles
1. Tests must be deterministic — flaky tests are worse than no tests (erode trust)
2. Mock only external dependencies — don't mock your own code under test
3. TDD = write failing test → write minimal code to pass → refactor; repeat
4. E2E tests should cover user journeys, not every edge case — that's unit test territory
5. CI must run all tests — never ship code with skipped or commented-out tests
