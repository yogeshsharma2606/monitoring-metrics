# Observability Study Roadmap

This folder is organized for repeat revision. Each page can be read independently, but the recommended path is foundations first, tools second, interview practice last.

## Topic Map

- [01 - Observability Foundations](01-observability-foundations.md): monitoring vs observability, signals, SLIs, SLOs, SLAs, golden signals, RED, USE.
- [02 - Metrics, QPS, RPS, Latency](02-metrics-qps-rps-latency.md): traffic, throughput, latency percentiles, saturation, error rates, Apdex, cardinality.
- [03 - Prometheus and Grafana](03-prometheus-grafana.md): scrape model, exporters, PromQL, Alertmanager, Grafana dashboards.
- [04 - Logs, Graylog, ELK, Loki](04-logs-graylog-elk-loki.md): log collection, structured logs, indexing, retention, search, and cost tradeoffs.
- [05 - APM, Tracing, OpenTelemetry](05-apm-tracing-opentelemetry.md): APM, distributed tracing, spans, OpenTelemetry, sampling, trace-log correlation.
- [06 - Commercial Tools](06-commercial-tools.md): Datadog, New Relic, Dynatrace, AppDynamics, Splunk Observability, Elastic APM, Honeycomb, Sentry, cloud tools.
- [07 - Alerting and Incident Management](07-alerting-incident-management.md): alerts, PagerDuty, escalation, runbooks, postmortems, on-call hygiene.
- [08 - Dashboard Design](08-dashboard-design.md): dashboard levels, service dashboards, executive dashboards, anti-patterns.
- [09 - Scaling, Capacity, Reliability](09-scaling-capacity-reliability.md): capacity planning, autoscaling, queues, load shedding, availability math.
- [10 - Interview Questions](10-interview-questions.md): senior/principal style Q&A and scenarios.
- [11 - Cheatsheets](11-cheatsheets.md): formulas, definitions, PromQL snippets, and tool comparison notes.

## Mental Model

Observability is the ability to understand a system's internal state from external signals. In production systems, the main signals are metrics, logs, traces, events, and increasingly continuous profiles.

```mermaid
flowchart LR
  App[Application] --> Metrics[Metrics]
  App --> Logs[Logs]
  App --> Traces[Traces]
  App --> Profiles[Profiles]
  Metrics --> MetricsBackend[Prometheus_or_SaaS]
  Logs --> LogBackend[Graylog_ELK_Loki]
  Traces --> TraceBackend[Jaeger_Tempo_APM]
  Profiles --> ProfileBackend[Pyroscope_Parca]
  MetricsBackend --> Dashboards[Dashboards]
  LogBackend --> Dashboards
  TraceBackend --> Dashboards
  Dashboards --> Alerts[Alerts]
  Alerts --> IncidentTool[PagerDuty_or_IncidentTool]
```

## Interview Preparation Strategy

For each tool, prepare three levels of answer:

- What it does.
- How it works internally at a high level.
- When you would choose it, avoid it, or combine it with another tool.

For each concept, prepare:

- A short definition.
- A production example.
- A failure mode.
- A senior-level tradeoff.

## Current Market Direction

The modern observability market is moving toward OpenTelemetry for instrumentation, vendor-neutral telemetry pipelines, managed SaaS backends for speed, and stronger cost controls around high-cardinality data. Prometheus and Grafana remain core open-source knowledge, while Datadog, New Relic, Dynatrace, Splunk Observability, Elastic, Honeycomb, and cloud-native tools are common in enterprise environments.
