# Observability Foundations

## Short Interview Answer

Monitoring tells you whether known failure conditions are happening. Observability helps you understand unknown failure conditions by exposing enough telemetry to ask new questions without deploying new code.

In mature systems, monitoring and observability work together:

- Monitoring checks known symptoms such as high error rate, low disk space, or failed jobs.
- Observability provides metrics, logs, traces, events, and profiles to debug why the symptom happened.
- Reliability practices convert telemetry into SLIs, SLOs, alerts, runbooks, and postmortems.

## Monitoring vs Observability

| Area | Monitoring | Observability |
| --- | --- | --- |
| Main question | Is the system healthy? | Why is the system behaving this way? |
| Best for | Known failure modes | Unknown and complex failure modes |
| Data usage | Predefined dashboards and alerts | Exploratory analysis and correlation |
| Examples | CPU alert, error-rate alert, uptime check | Trace analysis, log correlation, dependency latency analysis |

Interview framing: monitoring is necessary, but not enough for distributed systems. A senior engineer should design for debuggability before incidents happen.

## Core Telemetry Signals

### Metrics

Metrics are numeric measurements over time. They are cheap to store and query, ideal for dashboards, alerts, and trend analysis.

Examples:

- Request rate
- Error rate
- P95 latency
- CPU usage
- Queue depth
- Cache hit ratio

Common metric types:

- Counter: value only increases, such as total requests.
- Gauge: value can go up or down, such as memory usage.
- Histogram: samples observations into buckets, useful for latency.
- Summary: calculates quantiles client-side in some systems.

### Logs

Logs are timestamped records of events. They explain what happened at a specific point in time.

Good logs are structured and searchable:

```json
{
  "timestamp": "2026-08-10T09:00:00Z",
  "level": "error",
  "service": "payment-api",
  "trace_id": "abc123",
  "order_id": "ord-456",
  "message": "Payment authorization failed"
}
```

Senior-level point: logs are useful but expensive at scale. Use levels, sampling, retention policies, and structured fields carefully.

### Traces

Traces show the path of a request across services. A trace contains spans, and each span represents one unit of work.

Traces are powerful for:

- Finding slow dependencies
- Understanding request flow
- Debugging microservice latency
- Correlating logs and metrics with a user request

### Events

Events represent meaningful state changes, such as deployments, configuration changes, feature flag changes, failovers, or incident declarations.

Events help answer: "What changed before the graph changed?"

### Profiles

Continuous profiling captures CPU, memory, lock contention, allocation, and runtime behavior in production. It is useful when metrics show high resource usage but not the exact code path causing it.

## Golden Signals

The four golden signals are widely used for service health:

- Latency: how long requests take.
- Traffic: how much demand the service receives.
- Errors: how many requests fail.
- Saturation: how full or overloaded the service is.

Example for an API:

- Latency: P95 request duration.
- Traffic: requests per second.
- Errors: 5xx percentage.
- Saturation: CPU, connection pool usage, queue depth, thread pool utilization.

## RED Method

RED is commonly used for request-driven services:

- Rate: requests per second.
- Errors: failed requests per second or percentage.
- Duration: request latency.

Use RED for APIs, microservices, and RPC systems.

## USE Method

USE is commonly used for infrastructure resources:

- Utilization: percentage of resource in use.
- Saturation: queued work waiting for the resource.
- Errors: resource-level errors.

Use USE for CPU, memory, disk, network, thread pools, database connections, and queues.

## SLIs, SLOs, and SLAs

### SLI

A Service Level Indicator is a measured reliability signal.

Examples:

- Availability: successful requests / total requests.
- Latency: percentage of requests under 300 ms.
- Freshness: data updated within 5 minutes.
- Durability: successful writes not lost.

### SLO

A Service Level Objective is the target for an SLI.

Example:

> 99.9% of checkout requests should complete successfully within 500 ms over a rolling 30-day window.

### SLA

A Service Level Agreement is a contractual promise, often with business penalties.

Interview answer:

> SLIs measure reality, SLOs define engineering targets, and SLAs define external commitments.

## Error Budget

An error budget is the allowed unreliability within an SLO period.

If the SLO is 99.9% availability, the error budget is 0.1% failure.

Senior-level use:

- If the error budget is healthy, teams can ship faster.
- If the error budget is burning quickly, teams slow feature work and prioritize reliability.
- Alerts should often be based on fast and slow error-budget burn rates.

## White-Box vs Black-Box Monitoring

White-box monitoring uses internal system signals such as metrics, logs, traces, and health checks.

Black-box monitoring tests the system from the outside, like a user or external client.

Examples:

- White-box: database connection pool saturation.
- Black-box: synthetic login test from another region.

Strong systems use both. White-box tells you what is happening inside; black-box tells you what users experience.

## Common Anti-Patterns

- Alerting on CPU alone without customer impact.
- Creating dashboards that nobody uses during incidents.
- Logging unstructured strings without useful fields.
- Missing trace IDs across service boundaries.
- Collecting high-cardinality metrics without cost controls.
- Treating observability as a tool purchase instead of an engineering practice.
- Alerting on symptoms that self-heal in seconds.
- Measuring averages instead of percentiles.

## Principal Engineer Perspective

A principal engineer should connect observability to business and system outcomes:

- Which user journeys matter most?
- What failure modes can hurt revenue, trust, or compliance?
- What SLOs reflect customer experience?
- Which signals detect incidents before support tickets arrive?
- How will telemetry scale with traffic, teams, and cost?
- Can engineers debug production without direct database or host access?

## Example Architecture

```mermaid
flowchart LR
  Service[Service] --> Metrics[Metrics]
  Service --> Logs[Structured_Logs]
  Service --> Traces[Distributed_Traces]
  Service --> Events[Deploy_Events]
  Metrics --> Alerting[Alerting]
  Metrics --> Dashboards[Dashboards]
  Logs --> Investigation[Investigation]
  Traces --> Investigation
  Events --> Investigation
  Alerting --> OnCall[On_Call]
  OnCall --> Runbook[Runbook]
  Runbook --> Fix[Mitigation]
  Fix --> Postmortem[Postmortem]
```

## Interview Sound Bites

- "I prefer alerting on user-visible symptoms and using internal metrics for diagnosis."
- "Dashboards should answer operational questions, not just display every metric."
- "High-cardinality labels are useful for debugging but dangerous for metrics cost."
- "OpenTelemetry reduces vendor lock-in by separating instrumentation from the backend."
- "SLOs help decide when reliability work should take priority over feature delivery."
