# SaaS KPI Accounting: 3 Cost Boundaries for Self-Hosted Charts vs Managed Metrics API

A customer support dashboard has to explain which notification workload incurred the reporting cost, even when retries make the delivery graph look busy. TL;DR: compare self-hosted charts with a managed metrics API against the same tenant-scoped delivery ledger, the same freshness target, and the same allocation rule. Preserve 3 boundaries: notification outcomes versus send attempts, tenant consumption versus shared capacity, and reporting freshness versus delivery success. Otherwise, the apparent cheapest way to embed SaaS KPIs can be an accounting mistake.

## The incident lesson starts with a denominator

Consider a hypothetical production review, not a report of an observed incident. I would bring a deliberately small reconciliation fixture: 100 customer support notifications whose delivery deadlines have elapsed, 92 delivered within the deadline, 8 failed, and 120 send attempts across those notifications. Assume these are complete, deduplicated records and that every attempt belongs to this cohort. The example contains 20 additional attempts, but those attempts do not create 20 additional customer obligations.

The delivery SLI is 92 / 100, or 92%, under that explicitly chosen definition. Dividing 92 by 120 produces roughly 76.7%, a different measure with a different denominator. A dashboard that labels both calculations as delivery success makes retries look like additional dissatisfied customers; a cost report that discards the extra attempts hides work that still needs attribution. Neither error requires a charting bug. Both follow from asking one counter to answer two questions.

Count obligations once.

The invariant is that a customer outcome and the work spent pursuing it need separate records, joined through a stable notification identifier. For this scenario, define delivery precisely before implementation: acceptance by a downstream service and confirmation that a customer received a message are different possible contracts. If the available evidence only supports acceptance, label that measure as acceptance. Do not quietly promote it to delivery.

This is also where the SLO belongs. Specify the eligible population, the deadline, and what counts as success; keep notifications with unresolved evidence visible instead of dropping them from the denominator. The fixture assumes the evidence is complete. An actual reporting pipeline needs a policy for late evidence and corrections, or the graph can improve merely because difficult records disappeared.

## How should self-hosted charts or a managed metrics API show SaaS KPIs in-app?

The practical question behind self-hosted charts versus a managed metrics API is how to show SaaS KPIs inside an application without losing control of operating effort or attribution. For a support lead, the first useful view is failed notifications by reporting window and customer account, with enough detail to distinguish an exhausted delivery obligation from repeated work on the same obligation. For the platform lead, it is the cost of producing and serving that view, including capacity reserved for refreshes and the labor required to keep the reporting path available.

Those views share evidence. They need different aggregations.

A proposed ledger would retain an immutable notification ID, a tenant ID assigned by the application, the relevant deadline, a terminal outcome, and separately deduplicated attempt IDs. A reporting projection can then expose aggregate outcomes and attempt counts without sending customer message bodies to the browser. Treat this as a design requirement, not a claim that any particular dashboard product provides it automatically. Tenant scope must come from authenticated server context; a filter supplied by a browser is insufficient evidence of authorization.

Freshness needs its own field.

A reporting snapshot from before the latest delivery deadline can be internally consistent and still be unsuitable for an incident decision. Display the snapshot time and define when to flag stale data. An unavailable reporting view should be reported as an unavailable view, rather than converted into zero notification failures.

An embedded dashboard also spends the user's time. The Core Web Vitals guidance evaluates loading, responsiveness, and visual stability using LCP, INP, and CLS, with assessment at the 75th percentile. That is a reason to measure the application page containing the chart, not a reason to equate page performance with notification reliability. A fast chart with stale counts remains stale. A correct count behind an unusable page still fails the support workflow.

## Buy versus build begins with a capacity worksheet

For this decision, I would require the same reconciliation fixture and reporting contract from each candidate approach before comparing resource bills. Self-hosting does not remove the refresh scheduler, database load, upgrades, or recovery work; buying a service does not remove the application's responsibility to define its denominator and authorize access. These are responsibilities to budget and verify, not universal claims about the capabilities of unnamed products.

| Approach | Work to budget or verify | Cost attribution rule to test | Trade-off that changes the decision |
| --- | --- | --- | --- |
| Self-hosted analytical charts | Query capacity, refresh scheduling, patching, and restore exercises | Attribute measured tenant work; allocate shared reserved capacity separately | Analyst flexibility is useful when a team can own the query and operating envelope |
| Managed metrics API with application charts | Ingestion contract, retention, query behavior, and the embedding code | Reconcile service usage with the same tenant ledger and preserve any unattributed remainder | Delegating service operation is useful only if the reporting contract and usage evidence remain inspectable |
| Application-owned aggregate endpoint | Projection updates, authorization, caching, and correction handling | Attribute aggregate production and reads, then allocate common infrastructure by a declared rule | A small fixed KPI set can justify a narrow implementation, while exploratory analysis expands its maintenance scope |

The capacity worksheet should start with workload assumptions rather than a screenshot. In a hypothetical planning case, 200 active dashboard sessions refreshing once per minute imply 200 refresh requests per minute before caching or request sharing. That is an arrival-rate estimate, not a database query count: one refresh might trigger several queries, and several refreshes might share a cached result. Measure the translation between those quantities before sizing the reporting database. Then test a concentrated refresh burst. Average traffic will not tell you how much concurrency the system needs.

There isn't a defensible cheapest option without that workload and the team's operating costs.

Logging can have its own accounting dimensions: the cited pricing page distinguishes log ingestion from indexing, which is enough to show why a single undifferentiated log-volume number may fail to explain a reporting bill. It does not establish a winner for this architecture. No transient unit price is needed to make that distinction.

For internal chargeback, choose an allocation policy explicitly. A fixed shared-capacity pool might be divided by measured query work, while dedicated tenant resources can be assigned directly. Whatever the policy, keep an unattributed bucket and reconcile the allocation against the total pool. Do not erase idle capacity by spreading only the busy portion across customers and calling the result total cost.

## Reject inconsistent snapshots before drawing the chart

The preventative code path should enforce the accounting invariant at the reporting boundary. This Go example validates a completed cohort before producing the two ratios used in the review fixture. Its input contract requires deduplication, authorization, and reconciliation upstream; arithmetic cannot infer whether two rows describe the same notification. The code rejects incomplete snapshots because silently treating missing outcomes as successes would invalidate this particular report.

```go
package reporting

import (
    "errors"
    "math"
)

type Snapshot struct {
    Eligible  int64
    Delivered int64
    Failed    int64
    Attempts  int64
}

type Ratios struct {
    DeliverySuccess         float64
    AttemptsPerNotification float64
    AttributedUnits         float64
    UnattributedUnits       float64
}

// Units describe one declared cost pool and one reporting window.
func Reconcile(s Snapshot, totalUnits, tenantUnits float64) (Ratios, error) {
    if s.Eligible <= 0 || s.Delivered < 0 || s.Failed < 0 || s.Attempts < 0 {
        return Ratios{}, errors.New("invalid cohort counts")
    }
    // Subtract only after bounding Delivered to avoid integer overflow.
    if s.Delivered > s.Eligible || s.Failed != s.Eligible-s.Delivered {
        return Ratios{}, errors.New("cohort outcomes do not reconcile")
    }
    if s.Attempts < s.Delivered {
        return Ratios{}, errors.New("delivered count exceeds send attempts")
    }
    if math.IsNaN(totalUnits) || math.IsInf(totalUnits, 0) ||
        math.IsNaN(tenantUnits) || math.IsInf(tenantUnits, 0) ||
        totalUnits < 0 || tenantUnits < 0 || tenantUnits > totalUnits {
        return Ratios{}, errors.New("invalid cost allocation")
    }
    return Ratios{
        DeliverySuccess:         float64(s.Delivered) / float64(s.Eligible),
        AttemptsPerNotification: float64(s.Attempts) / float64(s.Eligible),
        AttributedUnits:         tenantUnits,
        UnattributedUnits:       totalUnits - tenantUnits,
    }, nil
}
```

Here, `tenantUnits` means the sum allocated to tenants within one pool, not the allocation for a single tenant. The remainder stays visible. All cost inputs must use the same unit and reporting window; mixing storage bytes with query time would produce a number that passes arithmetic checks and has no accounting meaning. Keep distinct pools separate until a declared conversion or allocation policy makes them comparable.

The example deliberately accepts a failed notification with no send attempt, since local validation could reject it before sending. It assumes every delivered notification requires at least one recorded attempt. If that assumption does not match the delivery contract, change the contract and validation together.

For deployment, first run the new projection beside the existing report against the same frozen cohort and investigate disagreement before switching reads. Exercise duplicate attempts, late outcomes, a missing tenant assignment, an empty cohort, and a stale snapshot. An empty cohort should display no eligible notifications; this function returns an error so its caller must make that state explicit instead of displaying a fabricated percentage. A rollback should preserve ledger evidence and restore the previous reader, with the snapshot version visible during comparison.

## Where this accounting boundary stops being useful

This design is intentionally narrow. It fits an in-app support dashboard whose primary job is explaining notification outcomes and their reporting costs. If the actual requirement is unrestricted exploration across many datasets, the cost of building a query interface can dominate the small aggregate endpoint. If the requirement is financial settlement, these reporting checks alone do not provide an audited billing system.

Likewise, if all reporting capacity is shared and no tenant work can be measured, a per-tenant number is a policy allocation, not a discovered physical cost. Label it accordingly.

More decimal places won't supply the missing evidence.

The decision rule is to select the operating model that can demonstrate the agreed delivery denominator, keep reporting freshness visible, and reconcile tenant allocations plus the remainder to the same cost pool within the team's capacity budget. Compare operational ownership after that demonstration. The chart is the presentation layer; the evidence beneath it determines whether a support lead can act on it.

## Sources

References for the external performance and pricing-model claims; the workload figures and cohort above are explicitly hypothetical design fixtures.

- https://web.dev/articles/vitals
- https://www.datadoghq.com/pricing/
