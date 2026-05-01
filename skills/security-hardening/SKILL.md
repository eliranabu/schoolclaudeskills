---
name: security-hardening
description: >
  OWASP Top 10, XSS, CSRF, SQL injection prevention, security headers, and JWT.
  Activate when hardening application security or reviewing for vulnerabilities.
origin: SchoolClaude
tools: Read, Write, Edit, Grep
---

# Security Hardening

## When to Activate
- Security audit of a web application
- Adding security headers
- Implementing JWT authentication securely
- Preventing injection attacks

## Core Patterns

- **Content Security Policy**: `Content-Security-Policy: default-src 'self'` — prevents XSS by restricting script sources
- **SQL injection**: Parameterized queries always — never string-interpolate user input into SQL
- **XSS prevention**: `innerText` not `innerHTML`; DOMPurify for user-generated HTML; CSP as defense-in-depth
- **CSRF**: SameSite=Strict cookies; CSRF tokens for state-changing forms; Origin header validation
- **JWT storage**: HttpOnly cookies (not localStorage) — prevents XSS from stealing tokens
- **JWT signing**: RS256 for multi-service; HS256 for single-service; always verify signature and expiry
- **Rate limiting**: Auth endpoints — 5 attempts per 15min per IP; account lockout after 10 failures
- **Secrets rotation**: Short-lived tokens (15min access / 7 day refresh); rotate on suspected compromise
- **Dependency scanning**: `npm audit` in CI; Dependabot for automated PRs; block critical vulnerabilities
- **Security headers**: HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy

## Example Usage

```typescript
// Helmet.js security headers (Node.js)
import helmet from 'helmet';
app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: ["'self'", "'strict-dynamic'"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      imgSrc: ["'self'", 'data:', 'https:'],
      upgradeInsecureRequests: [],
    }
  },
  hsts: { maxAge: 31536000, includeSubDomains: true, preload: true }
}));

// Parameterized SQL (Prisma — auto-parameterized)
const user = await prisma.user.findFirst({ where: { email: userInput } });

// Raw SQL parameterized
const result = await db.query('SELECT * FROM users WHERE email = $1', [userInput]);

// Secure JWT cookie
res.cookie('token', jwt, {
  httpOnly: true,
  secure: true,
  sameSite: 'strict',
  maxAge: 15 * 60 * 1000 // 15 minutes
});
```

## Key Principles
1. Defense in depth — no single security control is sufficient; layer multiple controls
2. Least privilege — users, services, and DB connections get minimum necessary permissions
3. Validate and sanitize all input, even from your own internal services
4. Never log tokens, passwords, or PII — log user IDs not credentials
5. Security is a process not a state — schedule quarterly security reviews and dependency updates
