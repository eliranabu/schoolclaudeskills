---
name: observability-pro
description: >
  OpenTelemetry, distributed tracing, metrics, and Grafana dashboards.
  Activate when setting up observability infrastructure or debugging distributed systems.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Observability Pro

## When to Activate
- Setting up OpenTelemetry for distributed tracing
- Building Grafana dashboards
- Adding metrics to a service
- Debugging production issues with traces

## Core Patterns

- **Three pillars**: Logs (what happened), Metrics (how much/how fast), Traces (where time was spent)
- **OpenTelemetry SDK**: Instrument once; export to any backend (Jaeger, Tempo, Zipkin, Datadog)
- **Auto-instrumentation**: Zero-code tracing for HTTP, DB, queues — `@opentelemetry/auto-instrumentations-node`
- **Trace context**: W3C Trace Context header (`traceparent`) propagated between services automatically
- **Span attributes**: Add business context — `user.id`, `order.id`, `feature.flag` — invaluable for debugging
- **Custom metrics**: Counter (events), Gauge (current value), Histogram (distribution) — OpenTelemetry Metrics API
- **USE Method**: Utilization, Saturation, Errors — the right signals for resources
- **RED Method**: Rate, Errors, Duration — the right signals for services
- **SLO/SLI/SLA**: Define SLIs first, set SLOs (99th percentile latency < 300ms), track error budget
- **Grafana dashboards**: USE dashboard for infra, RED for services, custom for business metrics

## Example Usage

```typescript
// OpenTelemetry Node.js setup
import { NodeSDK } from '@opentelemetry/sdk-node';
import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-http';
import { Resource } from '@opentelemetry/resources';

const sdk = new NodeSDK({
  resource: new Resource({
    'service.name': 'api-service',
    'service.version': process.env.APP_VERSION,
    'deployment.environment': process.env.NODE_ENV
  }),
  traceExporter: new OTLPTraceExporter({ url: process.env.OTEL_EXPORTER_OTLP_ENDPOINT }),
  instrumentations: [getNodeAutoInstrumentations()]
});

sdk.start();

// Custom span with attributes
import { trace } from '@opentelemetry/api';
const tracer = trace.getTracer('my-service', '1.0.0');

async function processOrder(orderId: string) {
  const span = tracer.startSpan('process-order');
  span.setAttribute('order.id', orderId);
  span.setAttribute('user.id', getUserId());

  try {
    const result = await doWork(orderId);
    span.setStatus({ code: SpanStatusCode.OK });
    return result;
  } catch (err) {
    span.recordException(err);
    span.setStatus({ code: SpanStatusCode.ERROR, message: err.message });
    throw err;
  } finally {
    span.end();
  }
}
```

## Key Principles
1. Instrument business operations, not just HTTP calls — traces need context about WHAT not just HOW
2. Sampling at 100% in production is expensive — use tail-based sampling to keep interesting traces
3. SLO error budgets drive engineering priorities — if budget is full, focus on reliability
4. Correlation IDs must flow through all logs, metrics, and traces — without them cross-system debugging is blind
5. Dashboards for asking questions, not just displaying metrics — design for incident investigation workflows
