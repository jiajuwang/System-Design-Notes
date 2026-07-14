# Latency vs Throughput Summary

## Key Definitions

-   **Latency**: The total time for a single request from arrival to
    completion.
    -   `Latency = Queueing Time + Service Time`
-   **Throughput**: The number of requests a system completes per
    second.
-   **Arrival rate (λ)**: Requests arriving per second.
-   **Service rate (μ)**: The system's maximum processing capacity
    (requests/second).

## Queueing Theory

-   If **λ \<\< μ**:
    -   Low latency
    -   Little or no queueing
    -   Spare capacity
-   As **λ approaches μ**:
    -   Throughput approaches the system's maximum.
    -   Queue lengths increase rapidly.
    -   Latency increases dramatically.
-   If **λ \> μ**:
    -   The queue grows indefinitely.
    -   Users experience very high latency, timeouts, or request
        failures.

## Relationship Between Latency and Throughput

There is often a tradeoff under fixed resources:

-   Optimize for **low latency**:
    -   Process requests immediately.
    -   Lower resource utilization.
    -   Potentially lower throughput.
-   Optimize for **high throughput**:
    -   Batch requests or maximize utilization.
    -   More requests completed per second.
    -   Higher queueing delay and therefore higher latency.

High throughput does **not** automatically mean low latency.

## User Experience

### High Latency

Users experience: - Slow page loads - Delayed API responses - Sluggish
interactions

The system may still handle many users successfully.

### Low Throughput

Under heavy traffic, users experience: - Long queues - Timeouts -
"Server Busy" errors - Failed requests

The root cause is insufficient processing capacity.

## Common Interview Takeaways

-   Users directly experience **latency**, not throughput.
-   Throughput determines how much traffic a system can sustain.
-   Increasing throughput via batching often increases latency.
-   Modern systems use multiple workers or distributed servers, but the
    same queueing principles still apply.
