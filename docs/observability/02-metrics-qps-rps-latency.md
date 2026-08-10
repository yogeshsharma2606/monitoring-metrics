# Metrics, QPS, RPS, and Latency

## Why This Matters

Interviewers ask about QPS, RPS, latency, and throughput because these concepts reveal whether you understand production behavior, scaling limits, and capacity planning.

A strong answer connects the metric to user experience and system design.

## QPS, RPS, TPS, and Throughput

### QPS

Queries per second. Often used for databases, search systems, cache lookups, or API query operations.

Example:

> A search service receives 2,000 QPS during peak traffic.

### RPS

Requests per second. Commonly used for HTTP APIs, services, gateways, and load balancers.

Example:

> The checkout API handles 500 RPS at peak.

### TPS

Transactions per second. Usually means business transactions or database transactions. The exact meaning depends on context.

Example:

> The payment platform processes 80 successful payment transactions per second.

### Throughput

Throughput is the amount of work completed per unit of time.

Examples:

- Requests per second
- Messages processed per second
- MB/s written to storage
- Jobs completed per minute

Interview tip: clarify the unit. "Throughput" without units can be ambiguous.

## QPS vs RPS

QPS and RPS are sometimes used interchangeably, but they can differ:

- One HTTP request may trigger many database queries.
- One user action may trigger multiple service requests.
- One API request may call multiple downstream services.

Example:

If an endpoint receives 1,000 RPS and each request makes 4 database queries, database load is roughly 4,000 QPS before cache hits, batching, or retries.

## Concurrency

Concurrency is the number of in-flight operations at the same time.

Useful approximation:

```text
Concurrency = Arrival Rate * Average Latency
```

Example:

- Traffic: 1,000 RPS
- Average latency: 200 ms, or 0.2 seconds
- Approximate concurrency: 1,000 * 0.2 = 200 in-flight requests

This is a simplified form of Little's Law.

## Latency

Latency is the time taken to complete an operation.

Common measurements:

- Client-side latency: what the user or client sees.
- Server-side latency: time spent inside the service.
- Network latency: time spent in transit.
- Queueing latency: time waiting before processing.
- Downstream latency: time spent waiting for another service.

## Percentiles

Averages hide user pain. Percentiles show tail behavior.

- P50: median request.
- P90: 90% of requests are faster than this value.
- P95: 95% of requests are faster than this value.
- P99: 99% of requests are faster than this value.
- P99.9: extreme tail, often important for high-scale systems.

Example:

If P99 latency is 2 seconds, then 1% of users are experiencing 2 seconds or worse. At 10,000 RPS, that is 100 slow requests every second.

## Error Rate

Error rate measures failed work.

```text
Error Rate = Failed Requests / Total Requests
```

Common API examples:

- 5xx error rate for server failures.
- 4xx rate for client or validation failures.
- Timeout rate for downstream dependency failures.
- Retry exhaustion rate for queues or background jobs.

Senior-level point: not all errors are equal. A failed login due to wrong password is different from a payment authorization timeout.

## Saturation

Saturation means a resource is near or beyond its useful capacity.

Examples:

- CPU run queue is growing.
- Database connection pool is exhausted.
- Message queue depth is increasing.
- Thread pool is full.
- Disk I/O wait is high.
- Cache eviction rate is high.

Saturation often appears before full outage. It is one of the best early-warning signals.

## Availability

Availability measures successful service over time or successful requests over total requests.

```text
Availability = Successful Requests / Total Requests
```

Approximate downtime per year:

- 99%: about 3.65 days
- 99.9%: about 8.76 hours
- 99.99%: about 52.6 minutes
- 99.999%: about 5.26 minutes

## Apdex

Apdex is an application performance score based on user satisfaction.

Requests are grouped as:

- Satisfied: completed within target threshold T.
- Tolerating: completed between T and 4T.
- Frustrated: slower than 4T or failed.

Formula:

```text
Apdex = (Satisfied Count + Tolerating Count / 2) / Total Samples
```

Use Apdex when you want one simple user-experience score, but do not rely on it alone for debugging.

## Cardinality

Cardinality is the number of unique combinations of metric labels.

Example labels:

```text
http_requests_total{service="checkout", method="POST", status="500"}
```

Safe labels:

- service
- endpoint template
- method
- status code
- region
- environment

Dangerous high-cardinality labels:

- user_id
- email
- request_id
- trace_id
- order_id
- session_id

High cardinality increases memory, storage, query cost, and alert instability.

## Load, Capacity, and Headroom

Capacity planning connects traffic with resource usage.

Example:

If one instance handles 250 RPS at 70% CPU and peak traffic is 1,000 RPS, you need at least 4 instances for current load. For safe production headroom, you may run 6 to 8 instances depending on failure tolerance, autoscaling speed, and traffic spikes.

Important considerations:

- Peak traffic, not only average traffic.
- Regional failover.
- Retry storms.
- Batch jobs.
- Deployments and rolling restarts.
- Dependency limits.

## Common Interview Calculations

### Requests Per Day To RPS

```text
Average RPS = Requests Per Day / 86,400
```

Example:

```text
86.4 million requests/day = 1,000 average RPS
```

Peak traffic is usually higher than average. A common rough estimate is peak = 2x to 10x average depending on business pattern.

### Data Volume

```text
Daily Data = Events Per Second * Average Event Size * 86,400
```

Example:

```text
1,000 logs/sec * 1 KB * 86,400 = about 86.4 GB/day
```

### Error Budget

```text
Allowed Failed Requests = Total Requests * Allowed Error Rate
```

Example:

For 99.9% success over 100 million requests:

```text
Allowed failures = 100,000,000 * 0.001 = 100,000
```

## What To Say In Interviews

Good answer:

> I look at RPS, latency percentiles, error rate, and saturation together. RPS tells me demand, latency tells me user experience, error rate tells me correctness, and saturation tells me how close we are to capacity. I avoid relying on averages because tail latency is often where customers feel pain.

Better senior answer:

> I also separate user-visible symptoms from internal causes. For paging alerts, I prefer SLO burn rate, high 5xx, timeout rate, or failed critical journeys. CPU, memory, queue depth, and connection pool saturation are important diagnostic signals, but I usually avoid paging only on raw resource usage unless it predicts impact reliably.

## Common Mistakes

- Confusing average latency with P95 or P99 latency.
- Ignoring retries when calculating downstream QPS.
- Measuring server latency but not client experience.
- Using user IDs or request IDs as metric labels.
- Alerting on traffic drops without considering expected business patterns.
- Forgetting that cache misses multiply database QPS.
- Treating 4xx and 5xx errors the same.
