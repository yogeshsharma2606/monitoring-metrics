# Logs, Graylog, ELK, OpenSearch, and Loki

## Short Interview Answer

Logs are detailed event records used to understand what happened in a system. Logging platforms collect, parse, index, search, retain, and alert on logs.

Graylog, ELK/OpenSearch, and Loki solve similar problems with different tradeoffs:

- Graylog is strong for centralized log management, search, streams, and operational workflows.
- ELK/OpenSearch is strong for full-text search, analytics, and flexible indexing.
- Loki is strong for cost-efficient log storage, especially when paired with Grafana and Kubernetes labels.

## Why Logs Matter

Metrics tell you that something is wrong. Logs often tell you what happened. Traces tell you where time went across services.

Good logs help answer:

- Which user, tenant, request, job, or dependency was involved?
- What input or state caused the failure?
- Was this a known error path or unexpected exception?
- Did the issue start after a deployment or configuration change?
- Is the problem isolated to one region, node, service, or customer?

## Structured Logging

Prefer structured logs over free-text logs.

Example:

```json
{
  "level": "error",
  "service": "order-api",
  "environment": "prod",
  "trace_id": "6f123",
  "span_id": "9a456",
  "order_id": "ord-1001",
  "error_code": "PAYMENT_TIMEOUT",
  "message": "Payment provider request timed out"
}
```

Benefits:

- Easier filtering.
- More reliable dashboards.
- Better alert conditions.
- Easier trace-log correlation.
- Better support for automation and incident analysis.

## Log Levels

Common levels:

- DEBUG: detailed diagnostic information, usually disabled in production or sampled.
- INFO: normal business or lifecycle event.
- WARN: unexpected but recoverable condition.
- ERROR: failed operation requiring investigation.
- FATAL: process cannot continue.

Senior-level point: excessive INFO logs can become expensive and hide useful signals. Logging strategy should include sampling, retention, and sensitive-data controls.

## Log Pipeline

```mermaid
flowchart LR
  App[Application] --> Stdout[Stdout_or_File]
  Stdout --> Agent[Fluent_Bit_Vector_Filebeat]
  Agent --> Parser[Parse_and_Enrich]
  Parser --> Backend[Graylog_ELK_OpenSearch_Loki]
  Backend --> Search[Search_and_Dashboards]
  Backend --> Alerts[Log_Based_Alerts]
```

Typical pipeline stages:

- Collect logs from files, stdout, journald, containers, or cloud services.
- Parse and normalize fields.
- Enrich with service, host, pod, namespace, region, and environment.
- Filter or sample noisy logs.
- Store and index logs.
- Search, visualize, alert, and retain.

## Graylog

Graylog is a centralized log management platform.

Common components:

- Inputs: receive logs through GELF, syslog, Beats, HTTP, Kafka, and other sources.
- Streams: route logs by rules.
- Pipelines: parse, enrich, modify, or drop messages.
- Search: query logs.
- Dashboards: visualize log-based metrics.
- Alerts: trigger notifications based on log events.
- Storage backend: commonly Elasticsearch or OpenSearch depending on version and deployment.

Graylog is useful when:

- Teams need centralized log search and operational workflows.
- You want streams and pipelines for routing and enrichment.
- Security or audit teams need searchable event records.
- You need log alerts without building custom pipelines.

Potential limitations:

- Search and storage cost still depend on indexing volume.
- Cluster management requires operational knowledge.
- Very high scale needs careful retention, index, and shard planning.

## ELK and OpenSearch

ELK traditionally means:

- Elasticsearch: search and analytics engine.
- Logstash: processing pipeline.
- Kibana: visualization.

OpenSearch is an open-source search and analytics suite derived from Elasticsearch/Kibana origins.

Common ingestion tools:

- Logstash
- Filebeat
- Fluent Bit
- Fluentd
- Vector
- Kafka

Strengths:

- Powerful search.
- Flexible indexing.
- Rich ecosystem.
- Good for logs, security analytics, and ad hoc investigation.

Tradeoffs:

- Indexing everything can be expensive.
- Shard sizing and retention require expertise.
- High-cardinality fields and large message bodies increase cost.
- Query performance depends heavily on index design.

## Loki

Loki is a log aggregation system from the Grafana ecosystem. It indexes labels, not the full log content by default.

Strengths:

- Lower storage and indexing cost than full-text indexing systems.
- Natural fit with Kubernetes labels.
- Strong Grafana integration.
- Good for service logs linked with metrics and traces.

Tradeoffs:

- Full-text search experience is different from Elasticsearch/OpenSearch.
- Label design is critical.
- High-cardinality labels can still cause problems.
- It may not replace full security analytics use cases.

## Log Correlation

Logs become much more valuable when correlated with traces and metrics.

Useful fields:

- trace_id
- span_id
- request_id
- user_id or tenant_id, with privacy controls
- service
- version
- region
- environment
- endpoint
- error_code

Important distinction:

- Trace IDs are excellent in logs.
- Trace IDs are dangerous as metric labels because they create high cardinality.

## Sensitive Data

Never log secrets or sensitive data without controls.

Avoid logging:

- Passwords
- Tokens
- API keys
- Credit card numbers
- Personal identifiers beyond policy
- Full request/response bodies for sensitive endpoints

Use:

- Redaction
- Allowlisted fields
- Tokenization
- Role-based access
- Shorter retention for sensitive logs
- Audit trails

## Retention Strategy

Different logs need different retention.

Examples:

- Debug logs: hours or days.
- Application operational logs: days or weeks.
- Audit logs: months or years depending on compliance.
- Security logs: depends on regulatory and threat detection requirements.

Senior-level point: retention is a business, compliance, and cost decision, not only an engineering default.

## Log-Based Alerts

Log alerts are useful for rare but important events:

- Payment provider rejected all requests.
- Authentication failures spike.
- Critical batch job failed.
- Security policy violation.
- Data export failed.

Avoid log alerts for noisy repeated errors if metrics can represent the same signal more cheaply and reliably.

## Common Anti-Patterns

- Logging only unstructured messages.
- Logging too much at INFO level.
- Logging sensitive data.
- Missing trace IDs.
- Using log search as the only way to detect incidents.
- Keeping all logs forever in expensive hot storage.
- Creating alerts for every exception without actionability.
- Using raw URLs or IDs as Loki labels.

## Interview Questions

### What is Graylog used for?

Graylog is used for centralized log collection, parsing, search, streams, dashboards, and alerts. It helps teams investigate operational issues and manage logs across applications and infrastructure.

### ELK vs Graylog?

ELK/OpenSearch is often chosen for powerful search and analytics flexibility. Graylog is often chosen for centralized log management workflows with streams, pipelines, and operational usability. Both require storage and indexing planning.

### Loki vs Elasticsearch?

Loki indexes labels and stores log content cheaply, which can reduce cost. Elasticsearch/OpenSearch indexes log fields and content more deeply, which can provide stronger search but usually costs more at scale.

### What makes a log useful?

A useful log has context, structure, stable fields, error codes, correlation IDs, and no sensitive data leakage.
