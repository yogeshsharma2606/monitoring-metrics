# Interview Questions

Use this file for active recall. Read the question, answer out loud, then compare with the suggested answer.

## Foundations

### What is observability?

Observability is the ability to understand a system's internal state from external signals such as metrics, logs, traces, events, and profiles. It helps engineers debug both known and unknown failure modes.

### Monitoring vs observability?

Monitoring checks predefined health conditions and known failures. Observability provides rich telemetry so engineers can explore why a system behaves unexpectedly.

### What are the main telemetry signals?

Metrics, logs, traces, events, and profiles. Metrics are numeric time-series data, logs are event records, traces show request flow, events show meaningful changes, and profiles show code-level resource usage.

### What are the golden signals?

Latency, traffic, errors, and saturation. They are useful because they cover user experience, demand, correctness, and capacity.

### What is RED?

Rate, errors, and duration. It is commonly used for request-driven services.

### What is USE?

Utilization, saturation, and errors. It is commonly used for infrastructure resources.

## QPS, RPS, Latency, and Capacity

### What is QPS?

Queries per second. It usually refers to query operations, often for databases, search systems, or APIs.

### What is RPS?

Requests per second. It usually refers to HTTP, RPC, gateway, or service requests.

### QPS vs RPS?

One request can generate multiple queries. If an API receives 500 RPS and each request makes 6 database queries, the database may see about 3,000 QPS before cache hits, retries, or batching.

### What is throughput?

Throughput is completed work per unit of time, such as requests per second, messages per second, or MB per second.

### What is latency?

Latency is the time taken to complete an operation. In distributed systems, break it into client latency, server processing time, queueing time, network time, and dependency time.

### Why are percentiles better than averages?

Averages hide tail behavior. P95 and P99 show what slower users experience, which is critical at scale.

### Explain Little's Law simply.

Approximate concurrency equals arrival rate multiplied by average latency.

```text
Concurrency = RPS * Average Latency
```

If traffic is 1,000 RPS and average latency is 200 ms, about 200 requests are in flight.

### What is saturation?

Saturation means a resource is near capacity and work starts queueing. Examples include full database connection pools, growing queue depth, CPU run queue, or high disk I/O wait.

## SLIs, SLOs, SLAs

### What is an SLI?

A Service Level Indicator is a measured reliability metric, such as request success rate or percentage of requests below 300 ms.

### What is an SLO?

A Service Level Objective is the target for an SLI, such as 99.9% checkout availability over 30 days.

### What is an SLA?

A Service Level Agreement is a contractual commitment, often with customer credits or penalties.

### What is an error budget?

An error budget is the amount of unreliability allowed by the SLO. If the SLO is 99.9%, the error budget is 0.1%.

### Why use SLO-based alerting?

It aligns alerts with user impact and reliability targets. It reduces noise compared with raw infrastructure thresholds.

## Prometheus and Grafana

### What is Prometheus?

Prometheus is an open-source metrics system that scrapes targets, stores time-series data, provides PromQL, and evaluates alert rules.

### What is Grafana?

Grafana is a dashboarding and visualization platform that can query Prometheus, Loki, Tempo, Elasticsearch, CloudWatch, and many other data sources.

### What is an exporter?

An exporter exposes metrics from a system in Prometheus format. Examples include Node Exporter, MySQL Exporter, Redis Exporter, and Kafka Exporter.

### Why does Prometheus use pull?

The pull model lets Prometheus control scrape intervals, track target health, and integrate with service discovery. It also keeps application-side metrics publishing simple.

### When is Pushgateway used?

Pushgateway is used for short-lived batch jobs that may finish before Prometheus can scrape them. It should not be used as the default path for long-running services.

### What is PromQL?

PromQL is Prometheus's query language for time-series metrics.

### How do you calculate error rate in PromQL?

```promql
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
```

### How do you calculate P95 latency from histograms?

```promql
histogram_quantile(
  0.95,
  sum(rate(http_request_duration_seconds_bucket[5m])) by (le)
)
```

### What is high cardinality?

High cardinality means too many unique metric label combinations. Labels like user ID, request ID, session ID, and order ID can make metrics expensive or unstable.

## Logs

### What is Graylog?

Graylog is a centralized log management platform for collecting, parsing, routing, searching, dashboarding, and alerting on logs.

### What is ELK?

ELK usually means Elasticsearch, Logstash, and Kibana. It is used for log ingestion, indexing, search, and visualization. OpenSearch is a common open-source alternative.

### What is Loki?

Loki is a log aggregation system from the Grafana ecosystem. It indexes labels instead of indexing all log content, which can reduce cost.

### What is structured logging?

Structured logging emits logs as fields, often JSON, instead of plain strings. This makes filtering, alerting, and correlation easier.

### What should you never log?

Passwords, tokens, API keys, credit card numbers, sensitive personal data, and unrestricted request or response bodies.

## APM and Tracing

### What is APM?

APM monitors application performance, errors, dependencies, traces, and user impact. It helps detect and diagnose production issues.

### What is distributed tracing?

Distributed tracing follows a request across services using trace and span IDs. It shows where time is spent and where failures occur.

### What is a span?

A span is one operation within a trace, such as an HTTP request, database query, cache lookup, or message publish.

### What is OpenTelemetry?

OpenTelemetry is a vendor-neutral standard for collecting metrics, logs, and traces through APIs, SDKs, instrumentation libraries, semantic conventions, and a Collector.

### Why is OpenTelemetry popular?

It reduces vendor lock-in and standardizes instrumentation. The same telemetry can be routed to Datadog, New Relic, Grafana, Jaeger, Tempo, or other backends.

### What is sampling?

Sampling reduces trace volume by keeping only selected traces. Strategies include probabilistic sampling, head-based sampling, tail-based sampling, and rules-based sampling.

## Commercial Tools

### What is Datadog good for?

Datadog is strong as a managed all-in-one observability platform with broad integrations across infrastructure, APM, logs, Kubernetes, cloud, security, RUM, synthetics, and alerting.

### What is New Relic good for?

New Relic is strong for application-centric observability, APM, traces, logs, infrastructure monitoring, browser/mobile monitoring, and developer troubleshooting.

### What is Dynatrace good for?

Dynatrace is strong for enterprise-scale observability, automatic discovery, topology mapping, AI-assisted root cause analysis, and complex environments.

### What is Sentry good for?

Sentry is strong for error tracking, stack traces, release regression detection, and frontend/backend/mobile exception visibility.

### How do you choose between SaaS and open source?

SaaS gives faster setup, managed reliability, and integrated features. Open source gives control and lower license cost but requires operational ownership. The choice depends on team maturity, scale, compliance, budget, and time-to-value.

## Alerting and Incidents

### What is PagerDuty?

PagerDuty is an incident management and on-call platform for alert routing, schedules, escalation policies, notifications, deduplication, and response workflows.

### What makes a good alert?

A good alert is actionable, urgent, owned, routed correctly, tied to user impact or a reliable leading indicator, and linked to a runbook.

### What is alert fatigue?

Alert fatigue happens when engineers receive too many noisy, non-actionable, or self-resolving alerts. It causes people to ignore pages and miss real incidents.

### How do you reduce alert noise?

Remove non-actionable alerts, use SLO burn-rate alerts, tune thresholds and windows, group related alerts, add inhibition rules, and route alerts to the correct owner.

### What is a runbook?

A runbook is a guide for responding to a known alert or incident. It should explain meaning, impact, dashboards, log queries, mitigation, escalation, rollback, and verification.

### What is a blameless postmortem?

A postmortem that focuses on system learning and improvement rather than blaming individuals. It includes impact, timeline, contributing factors, and corrective actions.

## Scenario Questions

### P99 latency suddenly increased. What do you do?

Check if users are impacted through SLOs, error rate, traffic, and latency dashboards. Compare current traffic with normal baseline. Look at recent deployments, dependency latency, database metrics, cache hit ratio, queue depth, CPU, memory, connection pools, and traces. Mitigate by rollback, scaling, load shedding, disabling non-critical work, or fixing the bottleneck.

### Error rate increased after deployment. What do you do?

Confirm the error is real and user-impacting. Check release annotations, error grouping, logs, traces, and affected endpoints. If correlated with deployment and impact is significant, roll back or disable the feature flag. After recovery, identify the missing test or guardrail.

### Database CPU is high. What do you check?

Check query rate, slow queries, lock waits, connection pool usage, cache hit ratio, recent releases, traffic increase, missing indexes, batch jobs, replication lag, and top queries. Avoid blindly increasing app concurrency because that may overload the database further.

### Queue depth is growing. What do you check?

Check incoming rate, processing rate, oldest message age, worker errors, retry rate, dead-letter queue, downstream dependency latency, worker saturation, and recent deployments. Scale workers only if the downstream system can handle the extra load.

### A third-party API is slow. How do you protect your system?

Use timeouts, circuit breakers, retries with backoff and jitter, caching, fallback responses, bulkheads, rate limits, and clear degraded-mode behavior.

### Logs are too expensive. What do you do?

Review log volume by service, level, and field. Reduce noisy INFO logs, sample debug logs, shorten retention, move older logs to cheaper storage, redact sensitive data, and prefer metrics for high-volume counters.

### Metrics backend is overloaded. What do you check?

Check high-cardinality labels, scrape intervals, number of targets, recording rules, expensive queries, retention, remote write volume, and dashboard query patterns.

## Principal Engineer Questions

### How would you design observability for a new payment platform?

Define critical journeys first: payment authorization, capture, refund, reconciliation, and settlement. Create SLIs for success rate, latency, idempotency failures, provider errors, and reconciliation freshness. Use OpenTelemetry for traces, Prometheus or SaaS metrics for SLOs, structured logs with trace IDs, dashboards by journey and service, PagerDuty escalation for payment-impacting alerts, and strict sensitive-data redaction.

### How do you balance observability cost and debugging depth?

Keep high-value signals hot and searchable, sample low-value high-volume data, use retention tiers, avoid high-cardinality metric labels, preserve traces for errors and slow requests, and review telemetry cost by team and service.

### How do you improve a noisy production alerting system?

Inventory alerts, group by owner and impact, remove non-actionable alerts, convert diagnostic alerts to dashboards or tickets, define SLOs for critical journeys, implement burn-rate alerts, add runbooks, and review alerts after every incident.

### How do you prove observability is improving?

Track mean time to detect, mean time to acknowledge, mean time to mitigate, alert noise, incidents detected by users vs systems, runbook usage, SLO compliance, and postmortem action completion.
