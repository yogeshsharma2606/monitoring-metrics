# Scaling, Capacity, and Reliability

## Short Interview Answer

Scaling means increasing a system's ability to handle load. Capacity planning estimates how much traffic, data, and resource usage the system must support. Reliability ensures the system continues to meet user expectations under normal failures and traffic changes.

For senior interviews, connect scaling decisions to metrics:

- RPS/QPS for demand
- Latency percentiles for user experience
- Error rate for correctness
- Saturation for capacity
- Queue depth for async backlog
- SLOs for reliability targets

## Vertical vs Horizontal Scaling

Vertical scaling means using larger machines.

Benefits:

- Simpler architecture.
- Useful for databases and stateful systems.
- Fewer distributed-systems concerns.

Limits:

- Hardware ceiling.
- Single-node failure risk.
- Can become expensive.

Horizontal scaling means adding more instances.

Benefits:

- Better fault tolerance.
- Can scale with traffic.
- Common for stateless services.

Limits:

- Requires load balancing.
- Shared state must be externalized.
- Data consistency and coordination become harder.

## Stateless vs Stateful Services

Stateless services are easier to scale horizontally because any instance can handle any request.

Stateful systems such as databases, queues, caches, and file stores need more careful scaling:

- Partitioning
- Replication
- Leader election
- Consistency choices
- Backup and restore
- Failover testing

## Capacity Planning Basics

Capacity planning starts with current measurements and expected growth.

Inputs:

- Current average and peak RPS.
- Expected growth rate.
- CPU, memory, disk, and network usage.
- Database QPS.
- Cache hit ratio.
- Queue depth and processing rate.
- Latency and error SLOs.
- Failure scenarios.

Output:

- Required instance count.
- Headroom.
- Autoscaling policy.
- Database capacity.
- Storage and retention plan.
- Alert thresholds.

## Headroom

Headroom is spare capacity above current demand.

Reasons to keep headroom:

- Traffic spikes
- Retry storms
- Node failures
- Zone or region failures
- Rolling deployments
- Batch jobs
- Slow autoscaling

Example:

If 4 instances handle peak load, running only 4 means no safety margin. A senior engineer may run 6 or more depending on failover needs and business criticality.

## Autoscaling

Autoscaling adjusts capacity automatically.

Common signals:

- CPU usage
- Memory usage
- RPS per instance
- Queue depth
- Request latency
- Custom business metrics

CPU-based autoscaling is common but not always enough. For queue workers, queue depth or oldest message age may be better.

## Queue-Based Scaling

For async systems, watch:

- Queue depth
- Oldest message age
- Processing rate
- Error rate
- Retry rate
- Dead-letter queue count

Important formula:

```text
Backlog Drain Time = Queue Depth / Processing Rate
```

Example:

If the queue has 600,000 messages and workers process 10,000 messages per minute, drain time is about 60 minutes, assuming no new messages arrive.

## Backpressure

Backpressure prevents overloaded systems from collapsing.

Examples:

- Reject requests with 429 when rate limits are exceeded.
- Stop reading from a queue temporarily.
- Reduce concurrency.
- Apply circuit breakers.
- Shed low-priority work.
- Ask clients to retry later.

Senior-level point: a controlled failure is better than total system collapse.

## Load Shedding

Load shedding intentionally drops or rejects work to protect critical paths.

Examples:

- Disable recommendations during checkout incident.
- Serve cached data instead of live expensive queries.
- Reject non-critical analytics writes.
- Rate limit abusive tenants.

Good load shedding requires business priority awareness.

## Circuit Breakers

A circuit breaker prevents repeated calls to a failing dependency.

States:

- Closed: calls pass normally.
- Open: calls fail fast.
- Half-open: limited test calls check recovery.

Benefits:

- Prevents thread exhaustion.
- Reduces retry storms.
- Gives dependencies time to recover.

## Retries and Retry Storms

Retries are useful for transient failures, but dangerous without limits.

Safe retry design:

- Timeouts.
- Exponential backoff.
- Jitter.
- Maximum attempts.
- Idempotency.
- Circuit breakers.
- Retry budgets.

Bad retry design can multiply traffic and turn a small dependency issue into a full outage.

## Timeouts

Every network call should have a timeout.

Timeouts should be:

- Shorter than upstream client deadlines.
- Based on dependency latency distribution.
- Different for connect, read, and total request time where possible.
- Combined with cancellation propagation.

## Bulkheads

Bulkheads isolate failures.

Examples:

- Separate thread pools for critical and non-critical dependencies.
- Separate queues per workload.
- Separate database pools for read and write.
- Separate tenant resource limits.

Bulkheads prevent one failing area from consuming all resources.

## Availability Math

Availability of serial dependencies decreases as dependencies are added.

If service A requires B and C:

```text
Availability = A * B * C
```

Example:

```text
0.999 * 0.999 * 0.999 = 0.997
```

Three 99.9% serial dependencies produce about 99.7% combined availability.

Senior-level point: critical paths should avoid unnecessary synchronous dependencies.

## Caching

Caching improves latency and reduces backend load.

Common cache strategies:

- Cache-aside
- Read-through
- Write-through
- Write-behind
- CDN caching
- Local in-memory cache

Watch:

- Hit ratio
- Evictions
- Stale data risk
- Cache stampede
- Hot keys
- Memory usage

## Database Scaling

Common strategies:

- Query optimization
- Indexing
- Read replicas
- Connection pooling
- Partitioning
- Sharding
- Caching
- Archival
- Denormalization

Watch:

- Query latency
- Lock waits
- Connection pool saturation
- Replication lag
- Disk I/O
- CPU
- Slow queries

## Multi-Region Reliability

Questions to ask:

- Active-active or active-passive?
- What is the RTO?
- What is the RPO?
- How is data replicated?
- What happens during network partition?
- Can one region handle failover traffic?
- Are dependencies also multi-region?

Definitions:

- RTO: Recovery Time Objective, how quickly service must recover.
- RPO: Recovery Point Objective, how much data loss is acceptable.

## Observability For Scaling

Scaling decisions should be data-driven.

Track:

- RPS per instance
- CPU per RPS
- Memory per instance
- Database QPS per API call
- Cache hit ratio
- Queue processing rate
- P95 and P99 latency under load
- Cost per request
- Saturation thresholds

## Interview Scenario Answer

Question:

> Your API latency increased after traffic doubled. What do you check?

Strong answer:

> I would first check whether user impact is real using latency percentiles, error rate, and SLO burn. Then I would compare RPS, saturation, instance count, database QPS, cache hit ratio, and dependency latency before and after the increase. I would look for bottlenecks such as connection pool exhaustion, queueing, slow queries, CPU saturation, or retry storms. Mitigation could include scaling stateless instances, reducing expensive work, increasing pool capacity carefully, enabling cache, rate limiting, or rolling back a recent change.

## Common Mistakes

- Scaling app servers while the database is the real bottleneck.
- Ignoring retries in capacity calculations.
- Using average RPS without peak factor.
- Autoscaling on CPU when queue age is the real user-impact metric.
- No headroom for deployment or failure.
- No load testing before launch.
- No clear degradation strategy.
- Treating caching as always safe without stale data analysis.
