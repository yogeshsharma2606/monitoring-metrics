# Dashboard Design

## Short Interview Answer

A good dashboard answers a specific operational question quickly. It should show user impact first, then service health, then dependency and infrastructure details for diagnosis.

Dashboards are not art boards. They are decision-support tools during normal operations and incidents.

## Dashboard Types

### Executive Dashboard

Audience: engineering leadership, product, business stakeholders.

Focus:

- Availability
- SLO status
- User journey health
- Incident count
- Error budget
- Business KPIs

Avoid low-level infrastructure noise.

### Service Dashboard

Audience: service owners and on-call engineers.

Focus:

- Request rate
- Error rate
- Latency percentiles
- Saturation
- Dependency health
- Recent deployments

This is the most common operational dashboard.

### Infrastructure Dashboard

Audience: platform, SRE, DevOps, infrastructure teams.

Focus:

- CPU, memory, disk, network
- Node health
- Kubernetes cluster health
- Storage and database resources
- Capacity and saturation

### Incident Dashboard

Audience: incident responders.

Focus:

- Current impact
- Timeline
- Alerts
- Recent deploys
- Dependencies
- Regional comparison
- Rollback and mitigation links

## Dashboard Hierarchy

```mermaid
flowchart TD
  Overview[Global_Overview] --> Product[Product_or_Journey_Dashboard]
  Product --> Service[Service_Dashboard]
  Service --> Dependency[Dependency_Dashboard]
  Service --> Infrastructure[Infrastructure_Dashboard]
  Service --> Logs[Log_Explorer]
  Service --> Traces[Trace_Explorer]
```

Good dashboard systems allow drill-down from user impact to root cause.

## Service Dashboard Layout

Recommended top-to-bottom layout:

1. Service identity and ownership.
2. Current SLO status and error budget.
3. Traffic, errors, latency, saturation.
4. Endpoint-level breakdown.
5. Dependency health.
6. Infrastructure and runtime metrics.
7. Logs and trace links.
8. Deployment and incident annotations.

## Key Panels For APIs

Include:

- RPS by endpoint.
- 2xx, 4xx, 5xx rate.
- Error percentage.
- P50, P95, P99 latency.
- Timeout rate.
- Dependency latency.
- Database query latency.
- Cache hit ratio.
- Queue depth if async work exists.
- CPU and memory.
- Instance count and restarts.

## Key Panels For Background Workers

Include:

- Jobs processed per second.
- Job success and failure rate.
- Queue depth.
- Oldest message age.
- Retry count.
- Dead-letter queue count.
- Processing latency.
- Worker saturation.
- External dependency health.

## Key Panels For Databases

Include:

- Query rate.
- Slow queries.
- Connection count.
- Connection pool saturation.
- Lock waits.
- Replication lag.
- Disk I/O.
- CPU and memory.
- Cache hit ratio.
- Storage usage.

## Key Panels For Caches

Include:

- Hit ratio.
- Miss rate.
- Evictions.
- Memory usage.
- Command latency.
- Connection count.
- Hot keys if available.
- Backend database load after cache miss.

## Visualization Choices

- Time series: trends over time.
- Stat panel: current important value.
- Heatmap: latency distribution.
- Table: top endpoints, errors, or tenants.
- Bar gauge: capacity usage.
- Logs panel: recent error examples.
- Trace links: representative slow traces.

Avoid pie charts for operational incident dashboards unless the distribution is very simple.

## Dashboard Time Windows

Useful windows:

- Last 15 minutes: active incident.
- Last 1 hour: recent trend.
- Last 6 hours: deployment or traffic pattern.
- Last 24 hours: daily seasonality.
- Last 7 days: weekly comparison.
- Last 30 days: SLO and capacity planning.

During incidents, compare current behavior with the same time yesterday or last week if traffic is seasonal.

## Annotations

Add annotations for:

- Deployments
- Feature flag changes
- Configuration changes
- Incidents
- Maintenance windows
- Scaling events

Annotations help answer: "What changed?"

## Dashboard Ownership

Each dashboard should have:

- Owner team
- Purpose
- Linked service
- Linked runbook
- Review date
- Alert links if relevant

Dashboards without owners become stale.

## Anti-Patterns

- One huge dashboard for everything.
- No clear owner.
- Too many panels with no question.
- Only infrastructure metrics, no user impact.
- Average latency only.
- No deployment annotations.
- Panels with unclear units.
- Dashboards that cannot be used during incidents.
- Duplicate dashboards with conflicting numbers.

## Senior-Level Dashboard Answer

> I design dashboards around operational decisions. At the top I show user impact and SLO status. Then I show RED metrics for the service, dependency health, saturation, and recent changes. I keep dashboards owned and reviewed, and I link them to runbooks so on-call engineers can act quickly.

## Interview Questions

### What should be on a service dashboard?

Traffic, error rate, latency percentiles, saturation, SLO status, dependency health, deployment annotations, and links to logs, traces, and runbooks.

### Why not show only CPU and memory?

CPU and memory are internal signals. They may help diagnosis, but they do not always represent user impact. User-facing latency, errors, and availability should come first.

### How do you prevent dashboards from becoming useless?

Give dashboards clear ownership, define their purpose, remove unused panels, review them after incidents, and connect them to runbooks and alerts.
