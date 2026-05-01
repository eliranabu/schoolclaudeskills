---
name: auth-patterns
description: >
  OAuth2, JWT, refresh tokens, PKCE, session management, and NextAuth.
  Activate when implementing authentication or authorization systems.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Auth Patterns

## When to Activate
- Implementing authentication from scratch
- Setting up OAuth2 with Google/GitHub
- Implementing JWT refresh token rotation
- Configuring NextAuth.js / Auth.js

## Core Patterns

- **Auth flows**: Password login, OAuth2 (social), Magic Link, Passkeys (WebAuthn) — choose based on UX needs
- **OAuth2 PKCE**: `code_verifier` + `code_challenge` — required for public clients (SPA, mobile) — prevents code interception
- **JWT structure**: `header.payload.signature` — payload has `sub` (user ID), `exp`, `iat`, `jti` (token ID)
- **Token storage**: `HttpOnly` + `Secure` + `SameSite=Strict` cookies — never `localStorage`
- **Refresh token rotation**: Issue new refresh token on each use; invalidate old — limits token theft window
- **Token revocation**: Store `jti` blocklist in Redis; check on every request — for logout and security events
- **Session vs JWT**: Sessions are server-stateful (easier to revoke); JWT are stateless (scales better) — know the tradeoffs
- **NextAuth v5 (Auth.js)**: `providers`, `callbacks.jwt`, `callbacks.session`, `session.strategy` — key config options
- **Role-based access**: `session.user.role` via JWT callback; check in middleware; re-check in API handlers
- **MFA**: TOTP (Google Authenticator) via `speakeasy`; SMS via Twilio — always offer backup codes

## Example Usage

```typescript
// Auth.js (NextAuth v5) configuration
import NextAuth from 'next-auth';
import Google from 'next-auth/providers/google';
import Credentials from 'next-auth/providers/credentials';
import { PrismaAdapter } from '@auth/prisma-adapter';
import { prisma } from '@/lib/prisma';

export const { handlers, auth, signIn, signOut } = NextAuth({
  adapter: PrismaAdapter(prisma),
  providers: [
    Google({ clientId: process.env.GOOGLE_ID, clientSecret: process.env.GOOGLE_SECRET }),
    Credentials({
      credentials: { email: {}, password: {} },
      async authorize({ email, password }) {
        const user = await prisma.user.findUnique({ where: { email: String(email) } });
        if (!user || !await bcrypt.compare(String(password), user.passwordHash)) return null;
        return user;
      }
    })
  ],
  session: { strategy: 'jwt' },
  callbacks: {
    async jwt({ token, user }) {
      if (user) token.role = user.role; // Persist role in JWT
      return token;
    },
    async session({ session, token }) {
      session.user.id = token.sub!;
      session.user.role = token.role as string;
      return session;
    }
  }
});

// Middleware for route protection
// middleware.ts
import { auth } from '@/auth';

export default auth((req) => {
  if (!req.auth && req.nextUrl.pathname.startsWith('/dashboard')) {
    return Response.redirect(new URL('/login', req.url));
  }
  if (req.auth?.user.role !== 'admin' && req.nextUrl.pathname.startsWith('/admin')) {
    return Response.redirect(new URL('/unauthorized', req.url));
  }
});
```

## Key Principles
1. Never store JWTs in localStorage — XSS attacks steal tokens silently; use HttpOnly cookies
2. Short-lived access tokens (15 min) + long-lived refresh tokens (7 days) is the right balance
3. PKCE is mandatory for all public clients — OAuth2 without PKCE is insecure
4. Verify auth state server-side on every sensitive request — client-side checks are UI only
5. Log all auth events (login, logout, password change, MFA add) — required for security incident response
