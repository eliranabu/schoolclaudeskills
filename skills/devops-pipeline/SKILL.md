---
name: devops-pipeline
description: >
  CI/CD, Docker, Docker Compose, GitHub Actions, and production deployment patterns.
  Activate when setting up deployment pipelines or containerizing applications.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# DevOps Pipeline

## When to Activate
- Setting up GitHub Actions CI/CD
- Dockerizing a Node.js or Python app
- Configuring Docker Compose for local dev
- Setting up automated deployments

## Core Patterns

- **Multi-stage Docker**: Build stage compiles; production stage is minimal (`node:alpine`); never ship dev deps
- **Layer caching**: Copy `package.json` first, then `npm ci`, then copy source — maximize cache hits
- **Non-root user**: Create `appuser` in Dockerfile; run as non-root — security best practice
- **Health check**: `HEALTHCHECK CMD curl -f http://localhost:3000/health || exit 1`
- **GitHub Actions matrix**: Test across multiple Node/Python versions in parallel
- **Secret management**: GitHub Secrets for CI; never log or echo secrets in actions
- **Deployment gates**: Require passing tests + code review before deploy to production
- **Rollback**: Keep previous image tag; single command to roll back if health check fails
- **Docker Compose profiles**: `--profile prod` includes production services; dev profile has hot reload
- **Environment parity**: Dev, staging, prod use same Docker image — only env vars differ

## Example Usage

```dockerfile
# Multi-stage Node.js Dockerfile
FROM node:20-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine AS runner
RUN addgroup -g 1001 -S nodejs && adduser -S nextjs -u 1001
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/package.json .
USER nextjs
EXPOSE 3000
HEALTHCHECK CMD wget -qO- http://localhost:3000/health || exit 1
CMD ["node", "dist/server.js"]
```

```yaml
# GitHub Actions CI/CD
name: CI/CD
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20', cache: 'npm' }
      - run: npm ci
      - run: npm test
      - run: npm run build

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to production
        run: |
          docker build -t myapp:${{ github.sha }} .
          docker push myapp:${{ github.sha }}
```

## Key Principles
1. Immutable images — same Docker image from build through production; never rebuild per environment
2. Fail fast in CI — run fastest checks first (lint, type-check) before slow tests
3. Production deployments need approval step or at minimum a passing health check
4. Never put secrets in Dockerfile or docker-compose.yml — use build args and runtime env
5. Monitor deployments — health check endpoint polled for 2 minutes post-deploy before marking success
