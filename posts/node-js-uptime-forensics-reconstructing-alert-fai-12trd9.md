# Node.js Uptime Forensics: Reconstructing Alert Failures From Minute Metrics API Polls

Polling every minute trades detection speed for a small, predictable monitoring workload; keep that cadence, but preserve the evidence behind each alert so an unavailable metrics endpoint cannot masquerade as successful notification delivery. Short answer: give the watchdog a deadline, classify missing evidence separately from delivery failures, and persist alert transitions before sending them to webhook, email, or chat destinations.

For an e-commerce notification service running on Node.js, a successful health check alone does not answer whether an order confirmation reached its destination. Reconstructing that distinction is the real job. The independent Go watchdog below illustrates the polling boundary; the delivery service supplies an explicitly defined metrics snapshot, while a durable incident record connects its observations to notification attempts.

## How should an uptime alert interpret failures from a minute metrics API poll?

Consider a hypothetical production exercise: an order confirmation has one accepted delivery attempt, the next metrics request times out, and a subsequent snapshot contains a failed attempt. These are illustrative inputs, not a reported incident. Put the responder at that point in the timeline: an uptime graph can show the monitoring gap, but it cannot establish which order was affected or whether a retry eventually succeeded. Those questions require attempt records whose identifiers survive independently of the dashboard.

Preserve the gap.

The invariant is that service health, observation health, and notification delivery are separate facts. An observation timeout says that the watchdog lacks current evidence; it doesn't establish a delivery failure, and it must not silently reuse yesterday's success. Conversely, a reachable metrics endpoint can report failed delivery attempts while the service remains healthy enough to answer requests. Treating these states as a single Boolean makes the alert easy to implement and the incident difficult to reconstruct.

Define a snapshot contract before implementing the timer. For this example, `window_end` identifies the end of a completed reporting window, and `delivery_failures` counts terminal delivery failures in that window. Each reporting window spans 60 seconds. A retry that remains pending is not terminal. These are proposed application semantics, not fields supplied by a standard metrics endpoint; expose an adapter if the existing endpoint uses a different representation. Polling the same window twice must not create two incidents, and a jump over a window must remain visible as missing coverage.

Keep notification IDs, attempt IDs, and provider response details in structured event records, with an explicit retention policy and access controls. Use bounded dimensions such as channel and outcome for metrics. The instrumentation guidance in References warns that every label set creates another time series; putting order IDs into labels would make series growth follow the order stream rather than the set of operational categories. Incident reconstruction needs those IDs, but the event store is the appropriate place to retain them.

## Build the observation boundary before the alert router

The following example reads that custom snapshot and classifies the observation. It deliberately leaves the persistent incident store and destination workers outside the HTTP function: a fetch operation should return evidence, while a state transition decides what that evidence means. The freshness bounds are illustrative policy values for a 60-second completed-window feed, and they require an agreed clock-skew allowance.

```go
package watchdog

import (
    "context"
    "encoding/json"
    "fmt"
    "io"
    "net/http"
    "time"
)

type Snapshot struct {
    WindowEnd        time.Time `json:"window_end"`
    DeliveryFailures *int64    `json:"delivery_failures"`
}

type Observation struct {
    CheckedAt time.Time
    Snapshot  Snapshot
    Err       error
}

func Observe(ctx context.Context, client *http.Client, endpoint string) Observation {
    checked := time.Now().UTC()
    fail := func(err error) Observation {
        return Observation{CheckedAt: checked, Err: err}
    }
    requestCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
    defer cancel()
    req, err := http.NewRequestWithContext(requestCtx, http.MethodGet, endpoint, nil)
    if err != nil {
        return fail(err)
    }
    resp, err := client.Do(req)
    if err != nil {
        return fail(err)
    }
    defer resp.Body.Close()
    if resp.StatusCode != http.StatusOK {
        return fail(fmt.Errorf("metrics status %d", resp.StatusCode))
    }
    const limit = 64 * 1024
    body, err := io.ReadAll(io.LimitReader(resp.Body, limit+1))
    if err != nil {
        return fail(err)
    }
    if len(body) > limit {
        return fail(fmt.Errorf("metrics body exceeds limit"))
    }
    var snapshot Snapshot
    if err := json.Unmarshal(body, &snapshot); err != nil {
        return fail(err)
    }
    if snapshot.DeliveryFailures == nil || *snapshot.DeliveryFailures < 0 {
        return fail(fmt.Errorf("missing or invalid failure count"))
    }
    age := time.Since(snapshot.WindowEnd)
    if snapshot.WindowEnd.IsZero() || age > 2*time.Minute || age < -5*time.Second {
        return fail(fmt.Errorf("snapshot outside freshness bounds"))
    }
    return Observation{CheckedAt: checked, Snapshot: snapshot}
}

func Run(ctx context.Context, client *http.Client, endpoint string,
    record func(context.Context, Observation) error) error {
    ticker := time.NewTicker(time.Minute)
    defer ticker.Stop()
    for {
        if ctx.Err() != nil {
            return ctx.Err()
        }
        observation := Observe(ctx, client, endpoint)
        if err := record(ctx, observation); err != nil {
            return fmt.Errorf("persist observation: %w", err)
        }
        select {
        case <-ctx.Done():
            return ctx.Err()
        case <-ticker.C:
        }
    }
}
```

The first check runs immediately. Later checks follow the one-minute ticker, and they run serially so a slow request cannot create overlapping fetches inside this loop. Go's ticker can drop ticks for a slow receiver; this is a cadence, not a guarantee that every reporting window gets fetched. The `record` callback must honor cancellation and have its own bounded persistence deadline, and the caller must supervise a returned error. A dead watchdog needs an external heartbeat alert.

The five-second request deadline and 64 KiB body limit are example resource budgets, not measured requirements. Configure the client to reject unexpected redirects, authenticate using the service's existing credential mechanism, and keep the endpoint in trusted configuration. The sample does not provide credential management or a deployable monitoring service. Its copyable unit is the observation boundary, including the easily missed distinction between a zero failure count and a missing failure count.

## Commit the incident before sending the message

A useful `record` implementation stores the observation, compares its window with the last accepted window, updates incident state, and inserts any resulting outbound notification into an outbox in one transaction. Persist the last accepted window and the open incident identifier. On restart, repeated evidence should be recognizable; a process-local variable cannot supply that property. Out-of-order windows belong in the audit history but should not move the current state backward.

Use distinct incident types for delivery failure and missing observations. For a proposed policy, the first valid window containing a terminal failure opens a delivery incident, the first invalid observation opens an observation incident, and two consecutive valid, complete, zero-failure windows qualify for delivery recovery. That policy is deliberately conservative about missing data: an invalid observation resets the recovery streak. Tune the failure threshold to the notification delivery SLO and its error budget; one failed marketing message and a sustained failure of order confirmations need different paging policies.

Alerting is delivery too.

Outbox workers can fan out an incident transition to a webhook receiver, an email sender, and a Slack destination without blocking metrics polling. Store a stable transition ID, destination, attempt time, retry count, and outcome for each send. Use bounded retries with backoff and a deadline, retain exhausted attempts for review, and make destination handling idempotent where its interface permits it. A network timeout after a receiver accepted the message creates an ambiguous outcome: retrying may duplicate the alert, so the incident ID must remain useful even when the transport cannot guarantee deduplication.

Provider acceptance is also weaker evidence than recipient delivery. For the underlying order notification, retain later delivery receipts when the channel supplies them and define what the SLO actually promises. For the alert itself, keep transport failures visible through an independently monitored queue or heartbeat; routing every alarm through the same failing delivery path creates a circular dependency.

## Buy or build the parts the on-call team can own

The choice is less about writing a timer than about retaining enough state to explain what happened after the timer, database, or destination stopped cooperating. Compare the operational boundary explicitly before assigning this to a platform roadmap.

| Approach | Reconstruction boundary | On-call responsibility and trade-off |
| --- | --- | --- |
| Build a watchdog and transactional outbox | The team controls window semantics, incident IDs, and evidence retention | The team owns upgrades, persistence, retry behavior, and watchdog supervision |
| Buy managed monitoring and connect application events | Verify whether observations, transitions, and exports retain the evidence the investigation needs | Less monitoring infrastructure to operate, with integration work and dependence on export and retention contracts |
| Extend an existing internal monitoring platform | Reuse its operational ownership while adding delivery evidence | Shared conventions help only if missing windows and notification attempts remain distinguishable |

Capacity planning should cover outage conditions. With one request per endpoint per minute, `N` endpoints imply a nominal average of `N / 60` requests per second; synchronized starts can still produce a burst of `N` requests, so distribute poll phases across the minute. That arithmetic describes the proposed schedule, not an observed throughput result. Size the observation store from retained windows, record size, endpoint count, and retention duration, then budget alert backlog separately because a common failure can produce transitions across many endpoints at once.

Longer retention buys reconstruction time and consumes storage. More destinations improve the chance that someone receives an alert and multiply retry work. Neither trade-off is captured by the polling frequency alone.

## Rehearse the gaps, and know when a minute is too slow

Test the transition logic with repeated windows, missing fields, an oversized response, a slow endpoint, clock skew, a restart between incident creation and sending, and a timeout after destination acceptance. Assert the incident history and outbox state, not merely whether a message was sent. During deployment, run the new observer without paging, compare window coverage with the existing evidence, and enable routing only after recovery behavior and ownership are clear.

A one-minute cadence is unsuitable when the delivery SLO demands a shorter detection interval, when sparse high-value failures require immediate event handling, or when the metrics source cannot retain windows across polling gaps. In those cases, use durable delivery events as the primary incident input and polling as a reconciliation check. Under the proposed cadence, a failure just after a poll can wait almost a minute for the next check, with window publication, request processing, and routing adding further delay.

The operational decision is whether the resulting record can explain a missed order confirmation: what the service knew, what the observer could see, which incident transition followed, and which alert attempts reached their destinations. Agree on that evidence contract before accepting an uptime graph as the notification service's incident history.

## References

The instrumentation guidance supports the label-cardinality boundary. The Go package references document the request context, bounded reads, JSON decoding, and ticker behavior used in the example.

## Sources

- https://prometheus.io/docs/practices/instrumentation/
- https://pkg.go.dev/net/http
- https://pkg.go.dev/context
- https://pkg.go.dev/encoding/json
- https://pkg.go.dev/io
- https://pkg.go.dev/time
