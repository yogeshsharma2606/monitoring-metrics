# Prometheus and Grafana

## Short Interview Answer

Prometheus is an open-source metrics collection, storage, and query system. Grafana is a visualization and dashboarding platform that can read from Prometheus and many other data sources.

Prometheus is strong for time-series metrics and alert rules. Grafana is strong for dashboards, exploration, and cross-source visualization.

## Prometheus Architecture

```mermaid
flowchart LR
  Service[Instrumented_Service] --> MetricsEndpoint[Metrics_Endpoint]
  Exporter[Exporter] --> MetricsEndpoint
  Prometheus[Prometheus_Server] -->|"Scrape Pull"| MetricsEndpoint
  Prometheus --> TSDB[Local_TSDB]
  Prometheus --> Rules[Recording_and_Alert_Rules]
  Rules --> Alertmanager[Alertmanager]
  Prometheus --> Grafana[Grafana]
  Alertmanager --> Pager[PagerDuty_or_Slack]
```

Core components:

- Prometheus server: scrapes targets, stores time-series data, evaluates rules.
- Targets: applications or exporters exposing metrics.
- Exporters: adapters that expose metrics for systems like Node, MySQL, Redis, Kafka, Nginx.
- TSDB: local time-series database.
- PromQL: query language.
- Alertmanager: handles alert grouping, routing, silencing, and deduplication.
- Pushgateway: supports short-lived batch jobs, but should not be used as a default path for services.

## Pull vs Push Model

Prometheus normally pulls metrics by scraping HTTP endpoints.

Advantages:

- Prometheus controls scrape interval.
- Target health is visible.
- Easier service discovery integration.
- Less application-side complexity.

Limitations:

- Network access from Prometheus to targets is required.
- Short-lived jobs need special handling.
- Cross-network or edge environments may need remote write, agents, or gateways.

Interview answer:

> Prometheus uses pull-based scraping for regular services. For short-lived jobs, I would consider Pushgateway carefully, but I would avoid using it as a general event pipeline.

## Metrics Format

Example:

```text
http_requests_total{service="checkout", method="POST", status="200"} 12345
http_request_duration_seconds_bucket{service="checkout", le="0.5"} 9500
```

Metric naming tips:

- Use base units such as seconds and bytes.
- Use `_total` for counters.
- Keep labels low-cardinality.
- Prefer endpoint templates such as `/orders/{id}` instead of raw URLs.

## PromQL Basics

### Request Rate

```promql
rate(http_requests_total[5m])
```

### Error Rate

```promql
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
```

### P95 Latency

```promql
histogram_quantile(
  0.95,
  sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service)
)
```

### CPU Usage Example

```promql
100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

### Queue Growth

```promql
rate(queue_depth[5m])
```

## Recording Rules

Recording rules precompute expensive or frequently used queries.

Use them for:

- Common service-level metrics.
- SLO calculations.
- Expensive aggregations.
- Dashboard performance.

Example naming:

```text
job:http_requests:rate5m
service:http_error_ratio:rate5m
```

## Alerting Rules

Good alert rules should be actionable and tied to user impact.

Poor alert:

```text
CPU > 80%
```

Better alert:

```text
Checkout API 5xx rate > 2% for 10 minutes
```

Strong SLO alert:

```text
Checkout availability error budget burn rate is high over 5 minutes and 1 hour
```

## Alertmanager

Alertmanager handles:

- Grouping related alerts.
- Deduplicating repeated alerts.
- Routing alerts to teams.
- Silencing alerts during maintenance.
- Inhibiting lower-priority alerts when a higher-level alert is firing.

Example:

If a whole region is down, inhibit hundreds of service-level alerts and page the regional incident owner.

## Grafana

Grafana visualizes data from many sources:

- Prometheus
- Loki
- Tempo
- Elasticsearch/OpenSearch
- Graphite
- InfluxDB
- CloudWatch
- Azure Monitor
- Google Cloud Monitoring
- Datadog and other plugins

Grafana is commonly used for:

- Service dashboards
- Infrastructure dashboards
- Business KPIs
- Incident views
- SLO dashboards
- Explore mode for debugging

## Dashboard Best Practices

- Put user-impact panels at the top.
- Show rate, errors, duration, and saturation together.
- Use percentiles, not only averages.
- Include dependency panels.
- Include deployment and incident annotations.
- Link from high-level dashboards to drill-down dashboards.
- Avoid dashboards with hundreds of panels nobody can read.

## Scaling Prometheus

Single Prometheus works well for many teams, but large environments may need:

- Federation for hierarchical scraping.
- Remote write for long-term storage.
- Thanos, Mimir, Cortex, or VictoriaMetrics for horizontal scale and retention.
- Sharding by team, region, or environment.
- Dedicated high-cardinality controls.

Senior-level point:

> Prometheus is excellent for metrics, but long-term retention and global querying usually require another backend or architecture around it.

## Prometheus Strengths

- Open-source and widely adopted.
- Excellent Kubernetes ecosystem.
- Powerful query language.
- Strong service discovery.
- Huge exporter ecosystem.
- Works well with Grafana and Alertmanager.

## Prometheus Limitations

- Local storage by default.
- High-cardinality data can become expensive or unstable.
- No native logs or traces.
- Query complexity can grow.
- Long-term global view needs extra components.

## Grafana Strengths

- Supports many data sources.
- Flexible dashboards.
- Strong ecosystem.
- Useful for both engineering and business dashboards.
- Integrates with alerting and incident workflows.

## Grafana Limitations

- Dashboards can become messy without ownership.
- It is not a telemetry backend by itself.
- Alerting can be fragmented if teams also use Prometheus Alertmanager or vendor alerting.

## Interview Questions

### Why use Prometheus?

Use Prometheus when you need open-source time-series metrics, strong Kubernetes integration, PromQL, and alerting based on service or infrastructure metrics.

### Why use Grafana?

Use Grafana to visualize metrics, logs, traces, and business signals across multiple sources with dashboards and exploration.

### What is an exporter?

An exporter exposes metrics for systems that do not natively expose Prometheus metrics. For example, Node Exporter exposes host metrics and MySQL Exporter exposes database metrics.

### What is high cardinality in Prometheus?

High cardinality means too many unique label combinations. It increases memory, disk, and query cost. Never put values like user ID, order ID, or request ID in metric labels.

### How do you design a production alert?

Start with user impact, define the SLI, choose a threshold and window, add routing and runbook context, and test whether the alert is actionable.
