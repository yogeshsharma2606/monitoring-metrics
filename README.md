# Observability Interview Study Pack

This repository is a study pack for senior developer and principal engineer interviews focused on monitoring, observability, APM, incident management, and scaling concepts.

Use it as a quick reference before interviews and as a deeper revision guide when preparing system design, production debugging, or reliability conversations.

## Study Order

1. [Observability foundations](docs/observability/01-observability-foundations.md)
2. [Metrics, QPS, RPS, and latency](docs/observability/02-metrics-qps-rps-latency.md)
3. [Prometheus and Grafana](docs/observability/03-prometheus-grafana.md)
4. [Logs, Graylog, ELK, and Loki](docs/observability/04-logs-graylog-elk-loki.md)
5. [APM, tracing, and OpenTelemetry](docs/observability/05-apm-tracing-opentelemetry.md)
6. [Commercial observability tools](docs/observability/06-commercial-tools.md)
7. [Alerting and incident management](docs/observability/07-alerting-incident-management.md)
8. [Dashboard design](docs/observability/08-dashboard-design.md)
9. [Scaling, capacity, and reliability](docs/observability/09-scaling-capacity-reliability.md)
10. [Interview questions](docs/observability/10-interview-questions.md)
11. [Cheatsheets](docs/observability/11-cheatsheets.md)

## What To Focus On For Senior Interviews

Senior and principal interviews rarely stop at tool names. Be ready to explain:

- Why a system is observable, not just monitored.
- Which signals you collect and why.
- How you detect customer impact before customers complain.
- How you choose between Prometheus/Grafana, Datadog, New Relic, Dynatrace, Graylog, ELK, Loki, and PagerDuty.
- How QPS, RPS, latency, saturation, and error rate influence capacity planning.
- How alert quality, SLOs, and incident response reduce operational noise.
- How telemetry cost, high cardinality, sampling, and retention affect architecture.

## Quick Navigation

Start from the [observability index](docs/observability/README.md) for a topic-by-topic roadmap.
