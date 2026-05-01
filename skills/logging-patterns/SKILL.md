---
name: logging-patterns
description: >
  Structured logging, log aggregation, PII masking, and log levels.
  Activate when setting up logging infrastructure or improving log quality.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Logging Patterns

## When to Activate
- Setting up structured logging for a service
- Aggregating logs from multiple services
- Masking PII in logs
- Establishing log level conventions

## Core Patterns

- **Structured logs**: JSON format always — machine-parseable; `{ level, msg, ts, service, ...context }`
- **Log levels**: ERROR (requires action), WARN (potential issue), INFO (business events), DEBUG (troubleshooting), TRACE (verbose)
- **Winston/Pino**: Pino is 10× faster than Winston for high-throughput — prefer in Node.js services
- **Correlation ID**: Generate trace ID at request entry; pass in header (`X-Trace-ID`); include in all logs
- **PII masking**: Redact before logging — regex replace emails, phones, SSN; never log passwords or tokens
- **Log sampling**: DEBUG/TRACE sampled to 1%; INFO 100%; WARN/ERROR 100% — control cost
- **Aggregation**: Ship to CloudWatch Logs, Datadog, or Loki via fluentd/fluentbit; query centrally
- **Log retention**: GDPR requires deleting PII within retention period — 30-90 days for most logs
- **Error logs**: Include `stack`, `error.type`, `error.message` in structured form — not just string
- **Request logs**: Log at INFO on completion: `method`, `path`, `status`, `duration_ms`, `user_id`

## Example Usage

```typescript
// Pino structured logger setup
import pino from 'pino';

const logger = pino({
  level: process.env.LOG_LEVEL ?? 'info',
  transport: process.env.NODE_ENV === 'development'
    ? { target: 'pino-pretty', options: { colorize: true } }
    : undefined,
  formatters: {
    level: (label) => ({ level: label }), // Use string not number
    bindings: (bindings) => ({ service: 'api', version: process.env.APP_VERSION })
  },
  redact: {
    paths: ['req.headers.authorization', 'body.password', 'body.email', '*.token'],
    censor: '[REDACTED]'
  }
});

// Request logging middleware
app.use((req, res, next) => {
  const start = Date.now();
  const reqLogger = logger.child({ traceId: req.headers['x-trace-id'] ?? crypto.randomUUID() });
  req.log = reqLogger;

  res.on('finish', () => {
    reqLogger.info({
      method: req.method,
      path: req.path,
      status: res.statusCode,
      duration_ms: Date.now() - start,
      userId: req.user?.id
    }, 'Request completed');
  });

  next();
});

// Structured error logging
function logError(logger: pino.Logger, err: Error, context = {}) {
  logger.error({
    err: {
      type: err.constructor.name,
      message: err.message,
      stack: err.stack
    },
    ...context
  }, 'Operation failed');
}
```

## Key Principles
1. Structured JSON logs are required for log aggregation — freeform text cannot be queried
2. Correlation IDs are the single most valuable debugging tool in distributed systems
3. PII in logs is a compliance violation — implement redact config from day one
4. Log at the boundary — one structured log per request/job; not one per function call
5. Log levels must be consistent — ERROR = pages someone; WARN = maybe investigate; INFO = normal business event
