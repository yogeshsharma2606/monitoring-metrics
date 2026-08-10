# APM, Distributed Tracing, and OpenTelemetry

## Short Interview Answer

APM stands for Application Performance Monitoring or Application Performance Management. It helps teams understand application performance, errors, dependencies, and user impact.

Modern APM usually includes:

- Service metrics
- Distributed tracing
- Error tracking
- Dependency maps
- Runtime metrics
- Profiling
- Logs and trace correlation
- User experience monitoring

OpenTelemetry is the current standard for vendor-neutral instrumentation across metrics, logs, and traces.

## What APM Solves

APM helps answer:

- Which endpoint is slow?
- Which dependency caused the latency?
- Which release introduced errors?
- Which customers are affected?
- Is the issue in application code, database, cache, network, or third-party API?
- Are errors correlated with a region, version, host, or tenant?

## APM vs Metrics vs Logs

APM combines multiple observability signals into application-focused views.

- Metrics show trends and alert conditions.
- Logs show detailed events.
- Traces show request flow.
- APM connects those signals around services, endpoints, dependencies, and releases.

## Distributed Tracing

A trace represents one request or workflow across services.

A span represents one operation inside a trace.

Example:

```text
Trace: Checkout request
  Span: API gateway
  Span: checkout-service validate cart
  Span: inventory-service reserve items
  Span: payment-service authorize payment
  Span: order-service create order
```

Useful span attributes:

- service.name
- operation name
- duration
- status
- error
- http.method
- http.route
- db.system
- db.statement, sanitized
- messaging.system
- peer.service

## Trace Context

Trace context propagates identifiers across service boundaries.

Important IDs:

- trace_id: identifies the full request path.
- span_id: identifies one operation.
- parent_span_id: links a span to its parent.

Without propagation, each service appears isolated and distributed tracing loses value.

## Sampling

Tracing every request can be expensive at high traffic.

Common sampling types:

- Head-based sampling: decide at the start of a request.
- Tail-based sampling: decide after seeing the full trace.
- Probabilistic sampling: sample a percentage.
- Rules-based sampling: keep traces for errors, slow requests, or important customers.

Senior-level point:

> Tail-based sampling is more useful for keeping rare errors and slow traces, but it requires more infrastructure because the decision happens after the trace completes.

## OpenTelemetry

OpenTelemetry, often called OTel, provides vendor-neutral APIs, SDKs, semantic conventions, and collectors for telemetry.

Main pieces:

- API: interfaces used by application code.
- SDK: implementation that records telemetry.
- Instrumentation libraries: automatic or manual instrumentation.
- Collector: receives, processes, and exports telemetry.
- OTLP: OpenTelemetry Protocol used to send telemetry.
- Semantic conventions: standard attribute names.

## OTel Collector

The Collector can receive, process, and export telemetry.

```mermaid
flowchart LR
  App[Application] -->|"OTLP"| AgentCollector[Collector_Agent]
  AgentCollector --> GatewayCollector[Collector_Gateway]
  GatewayCollector --> Prometheus[Prometheus_or_Mimir]
  GatewayCollector --> TraceBackend[Tempo_Jaeger_APM]
  GatewayCollector --> LogBackend[Loki_OpenSearch_SaaS]
```

Common processors:

- batch
- memory_limiter
- resource
- attributes
- filter
- tail_sampling

Common exporters:

- OTLP
- Prometheus Remote Write
- Jaeger
- Zipkin
- Datadog
- New Relic
- Kafka
- logging or debug exporter

## Auto-Instrumentation vs Manual Instrumentation

Auto-instrumentation:

- Fast to adopt.
- Captures common frameworks and libraries.
- Good for HTTP, database, messaging, and runtime metrics.
- May miss business context.

Manual instrumentation:

- Adds domain-specific spans and attributes.
- Useful for critical workflows.
- Requires engineering discipline.
- Can create noise if overused.

Best approach: start with auto-instrumentation, then manually instrument critical business operations.

## Tracing Best Practices

- Use stable operation names.
- Avoid raw URLs with IDs in span names.
- Propagate trace context across HTTP, messaging, and async boundaries.
- Add business attributes carefully.
- Record errors with meaningful status.
- Link logs with trace_id and span_id.
- Sample intelligently.
- Avoid sensitive data in span attributes.

## APM Tool Features

Common APM features:

- Service map
- Endpoint latency breakdown
- Error analytics
- Slow trace examples
- Database query analysis
- External dependency tracking
- Deployment tracking
- Runtime metrics
- Profiling
- Real user monitoring
- Synthetic monitoring
- Alerting and anomaly detection

## OpenTelemetry and Vendor Lock-In

Traditional APM agents often couple instrumentation to a vendor. OpenTelemetry reduces this coupling.

With OTel:

- Application code emits standard telemetry.
- Collector routes telemetry to one or more backends.
- Vendors compete on storage, analytics, dashboards, alerting, AI assistance, and workflow.
- Migration between vendors becomes easier, though not free.

## Traces, Logs, and Metrics Together

Strong debugging flow:

1. Alert fires on SLO or error-rate metric.
2. Dashboard shows affected service and endpoint.
3. Trace reveals slow dependency or failing downstream call.
4. Logs filtered by trace_id show the exact error details.
5. Deployment event reveals whether a release caused the issue.

## Common Anti-Patterns

- Instrumenting everything without sampling strategy.
- Missing trace context in async queues.
- Using high-cardinality span names.
- Putting secrets or raw payloads in spans.
- Treating traces as a replacement for metrics.
- Choosing a vendor agent without considering OpenTelemetry.
- Ignoring mobile, browser, or edge client latency.

## Interview Questions

### What is APM?

APM monitors application performance, errors, dependencies, traces, and user impact. It helps engineers detect, diagnose, and resolve production issues.

### What is distributed tracing?

Distributed tracing follows a request across services using trace and span IDs. It helps identify where latency or failure occurs in a distributed system.

### What is OpenTelemetry?

OpenTelemetry is a vendor-neutral standard for collecting metrics, logs, and traces. It provides APIs, SDKs, instrumentation libraries, semantic conventions, and a Collector.

### Why is OpenTelemetry important?

It reduces vendor lock-in and standardizes telemetry collection. Teams can send the same telemetry to Datadog, New Relic, Grafana, Jaeger, Tempo, or other backends.

### How do you control tracing cost?

Use sampling, filtering, retention policies, and careful attribute design. Keep error traces, slow traces, and business-critical traces while reducing low-value telemetry.
