# Cheatsheets

## One-Line Definitions

- Monitoring: checking known health conditions.
- Observability: understanding system behavior from telemetry.
- Metric: numeric time-series measurement.
- Log: timestamped event record.
- Trace: request path across services.
- Span: one operation inside a trace.
- Event: meaningful system or business change.
- Profile: code-level resource usage over time.
- SLI: measured reliability indicator.
- SLO: target for an SLI.
- SLA: contractual reliability promise.
- Error budget: allowed unreliability.
- QPS: queries per second.
- RPS: requests per second.
- TPS: transactions per second.
- Throughput: completed work per unit time.
- Latency: time to complete an operation.
- Saturation: resource near capacity.
- Cardinality: number of unique label combinations.
- Apdex: user satisfaction score based on response time.
- APM: application performance monitoring.
- OpenTelemetry: vendor-neutral telemetry standard.
- PagerDuty: on-call and incident management platform.

## Golden Signals

```text
Latency     How long requests take
Traffic     How much demand the system receives
Errors      How many requests fail
Saturation  How full or overloaded the system is
```

## RED Method

```text
Rate      Requests per second
Errors    Failed requests
Duration  Request latency
```

Use RED for APIs, services, and RPC endpoints.

## USE Method

```text
Utilization  Resource usage percentage
Saturation   Work queued for the resource
Errors       Resource-level failures
```

Use USE for CPU, memory, disk, network, thread pools, and connection pools.

## Key Formulas

### Average RPS

```text
Average RPS = Requests Per Day / 86,400
```

### Approximate Concurrency

```text
Concurrency = Arrival Rate * Average Latency
```

### Error Rate

```text
Error Rate = Failed Requests / Total Requests
```

### Availability

```text
Availability = Successful Requests / Total Requests
```

### Error Budget

```text
Error Budget = 1 - SLO
```

### Allowed Failures

```text
Allowed Failed Requests = Total Requests * Error Budget
```

### Daily Data Volume

```text
Daily Data = Events Per Second * Average Event Size * 86,400
```

### Queue Drain Time

```text
Drain Time = Queue Depth / Processing Rate
```

### Serial Dependency Availability

```text
Combined Availability = A * B * C
```

## Availability Reference

| Availability | Approximate Downtime Per Year |
| --- | --- |
| 99% | 3.65 days |
| 99.9% | 8.76 hours |
| 99.99% | 52.6 minutes |
| 99.999% | 5.26 minutes |

## Safe Metric Labels

Usually safe:

- service
- environment
- region
- availability_zone
- method
- endpoint_template
- status_code
- instance
- version

Usually unsafe:

- user_id
- email
- session_id
- request_id
- trace_id
- order_id
- raw_url
- payload_hash

## PromQL Snippets

### Request Rate

```promql
sum(rate(http_requests_total[5m])) by (service)
```

### 5xx Error Rate

```promql
sum(rate(http_requests_total{status=~"5.."}[5m])) by (service)
/
sum(rate(http_requests_total[5m])) by (service)
```

### P95 Latency

```promql
histogram_quantile(
  0.95,
  sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service)
)
```

### CPU Usage

```promql
100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

### Memory Usage Percentage

```promql
(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100
```

### Kubernetes Pod Restarts

```promql
increase(kube_pod_container_status_restarts_total[15m])
```

## Tool Quick Comparison

| Tool | Best Known For | Notes |
| --- | --- | --- |
| Prometheus | Metrics and alert rules | Open source, pull model, PromQL |
| Grafana | Dashboards and visualization | Works with many data sources |
| Alertmanager | Prometheus alert routing | Grouping, routing, silencing |
| Graylog | Centralized log management | Streams, pipelines, search |
| ELK/OpenSearch | Log search and analytics | Powerful indexing, operational cost |
| Loki | Cost-efficient logs | Indexes labels, strong Grafana fit |
| Jaeger | Distributed tracing | Open-source trace backend |
| Tempo | Distributed tracing | Grafana ecosystem, object storage oriented |
| Datadog | Managed all-in-one observability | Broad integrations, cost governance needed |
| New Relic | APM and app observability | Strong developer workflows |
| Dynatrace | Enterprise observability | Automatic discovery and AI-assisted analysis |
| Splunk | Logs, security, observability | Strong search heritage |
| Honeycomb | High-cardinality debugging | Strong exploratory analysis |
| Sentry | Error tracking | Stack traces and release regressions |
| PagerDuty | On-call and incident response | Escalation, schedules, incidents |
| OpenTelemetry | Instrumentation standard | Reduces vendor lock-in |

## Alert Checklist

Before creating an alert, ask:

- Is this user-impacting or a reliable leading indicator?
- Who owns it?
- Is it actionable?
- Does it need to wake someone up?
- What severity is it?
- Is there a runbook?
- Does it deduplicate with related alerts?
- Is the threshold based on normal behavior?
- What happens during maintenance?

## Runbook Checklist

Include:

- What the alert means.
- User impact.
- Service owner.
- Relevant dashboards.
- Useful log queries.
- Useful trace queries.
- Common causes.
- Immediate mitigation.
- Rollback steps.
- Escalation path.
- Verification steps.

## Senior Interview Phrases

- "I separate paging alerts from diagnostic signals."
- "I prefer user-impact alerts backed by SLOs."
- "I use metrics for detection, traces and logs for diagnosis."
- "I avoid high-cardinality labels in metrics."
- "I keep trace IDs in logs for correlation."
- "I use OpenTelemetry to reduce instrumentation lock-in."
- "I review alert noise as part of operational health."
- "I design dashboards around questions and decisions."
- "I plan capacity using peak traffic, headroom, and failure scenarios."
- "I treat observability cost as an architecture concern."

## Fast Scenario Templates

### Latency Incident

1. Confirm impact with SLO, P95/P99, and error rate.
2. Check traffic change and recent deploys.
3. Compare dependency latency.
4. Check saturation: CPU, memory, connection pools, queue depth.
5. Use traces to find slow spans.
6. Mitigate with rollback, scaling, load shedding, cache, or dependency fallback.

### Error Spike

1. Confirm affected service, endpoint, region, and version.
2. Check recent deployment or config change.
3. Group errors by code and exception.
4. Inspect traces and logs.
5. Roll back or disable feature flag if needed.
6. Add test, alert, or guardrail after recovery.

### Database Bottleneck

1. Check query rate and slow queries.
2. Check connection pool saturation.
3. Check lock waits and replication lag.
4. Check cache hit ratio.
5. Identify recent query or traffic changes.
6. Mitigate with index, query optimization, caching, read replica, rate limit, or workload isolation.

### Queue Backlog

1. Check incoming rate vs processing rate.
2. Check oldest message age.
3. Check worker errors and retries.
4. Check downstream dependency health.
5. Scale workers only if dependencies can handle it.
6. Use dead-letter queue and replay strategy carefully.

## Final Revision Questions

- Can you explain monitoring vs observability in 30 seconds?
- Can you calculate average RPS from requests per day?
- Can you explain P95 and P99 latency with user impact?
- Can you describe Prometheus architecture?
- Can you explain Grafana's role?
- Can you compare Graylog, ELK/OpenSearch, and Loki?
- Can you explain APM and distributed tracing?
- Can you explain OpenTelemetry and why it matters?
- Can you describe PagerDuty and escalation policies?
- Can you design an alert from an SLO?
- Can you diagnose high latency using metrics, logs, and traces?
- Can you discuss observability cost and cardinality?
