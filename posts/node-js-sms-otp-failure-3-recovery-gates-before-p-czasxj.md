# Node.js SMS OTP Failure — 3 Recovery Gates Before Property Report Attachments

A property manager needs a generated report delivered as an email attachment. The least complex backup for a failed SMS login is an already verified email address, provided the account's authentication policy permits email recovery. TL;DR: keep recovery inside the existing login flow, require explicit channel selection, and measure successful verification before releasing the report. Email recovery must not silently weaken a required second factor.

Consider a proposed page: property-report access is missing its completion objective. On-call sees pending report requests and SMS submissions marked accepted, but no evidence that the requesting users completed authentication. This is a diagnostic scenario, not a reported incident. The useful question is where progress stopped; another submission counter cannot answer it.

Page on impact.

For a Node.js application serving US and EU users, the design below treats recovery as an observable state transition, with a Go instrumentation example at the service boundary. The editorial focus is incident diagnosis: distinguish an inaccessible login from a delayed report attachment before deciding which channel needs attention.

## What should have warned on-call before report access stalled?

Start with the user journey: a user requests access, completes authentication, receives authorization for a particular property report, and then triggers attachment delivery. Those are separate outcomes. A successful login does not establish that the attachment arrived, and a queued email does not establish that its recipient can open the report. Collapsing both into a single success counter makes an attractive dashboard and a poor incident investigation.

Define an authentication-completion SLI over eligible login attempts, with a time window agreed by the service owner. Track report generation and attachment dispatch separately. State what the system can actually observe: dispatch acceptance can support a dispatch SLO, while receipt requires additional evidence. Do not label acceptance as delivery. Exclude synthetic probes from user counts, and document how abandoned attempts enter the denominator; otherwise, a change in user behavior can look like a transport outage.

The earlier warning should be stalled authentication progress: attempts that have not reached verification by the chosen deadline, separated by their current stage. Keep the report-request timestamp so the investigation can connect the authentication delay to the downstream job. An email attachment backlog with normal verification progress belongs to a different response path.

This distinction is the first capacity-planning check. For a hypothetical burst of 600 report-access attempts in 60 seconds, the entry rate is 10 attempts per second. If every attempt selects recovery once, the recovery queue must accommodate another 600 messages over that interval. These are planning inputs, not measured throughput or a promise about either channel. Retry amplification and report generation consume additional capacity, so test those workloads separately before sharing their worker budget.

## How should you choose a backup channel after SMS OTP failure?

The first gate is eligibility. Offer email recovery only to an address already bound to the account through a verification process and only under a policy that permits that recovery method. A newly supplied address must not become the destination for a login code or a sensitive property report merely because SMS was unsuccessful. OWASP's recovery guidance calls for a separate communication channel, consistent responses, and controls against excessive requests; it also warns against changing account state before a valid recovery token has been presented. Applying recovery guidance to login still requires an explicit authentication-policy decision.

The second gate is challenge control. Generate challenges with a cryptographically secure generator, bind them to the account and purpose, store them securely, expire them, accept them once, and limit guessing and repeated requests. These controls follow OWASP's token and PIN guidance. A local design should additionally specify which challenge remains valid after a replacement or channel switch, with an atomic verification operation so concurrent requests cannot consume the same challenge twice. Make the user action explicit. A delayed SMS should not create an unexplained second path into the account. Consider a test case in which the user selects email while an SMS remains in flight: the test must establish whether that action invalidates the earlier challenge, then attempt both verifications concurrently and check that the resulting state matches the documented policy. The pitfall is allowing each transport handler to decide validity independently, because each can look correct in isolation while their combined behavior violates the account's recovery rules. Centralizing challenge consumption adds a shared state dependency, but it gives the application one place to enforce the rule and one record to inspect when the user reports a failure.

Expiry needs ownership.

The third gate is authorization for the report itself. Successful recovery should return the user to the normal authorization check for the requested property and report version; the attachment job should receive an authorized report reference, not treat possession of any login code as permission to export property data. Keep recovery messages separate from report messages so requesting another code does not accidentally regenerate or dispatch another attachment. This is a proposed application boundary, not a claim that a messaging service enforces property-level access.

For US and EU operation, collect enough regional context to test the journey in each supported market, while avoiding a claim that geography determines a universal timeout or compliance rule. CTIA's interoperability material is relevant to the US messaging context; it does not establish EU requirements or guarantee that an individual OTP reaches a handset. Validate applicable messaging obligations separately from the recovery-state design.

## Instrument transitions before adding another transport

Record entry into a stage, its deadline, and its terminal outcome. Keep the login flow's detailed audit record access-controlled; export aggregate metrics with bounded labels. Never put OTP values, email addresses, phone numbers, property names, or report contents into metric labels. A report identifier may be useful in a restricted audit trail, but it is a poor dimension for an aggregate alert.

The following Go example illustrates a collector boundary for a Node.js login service. It classifies a pending observation once its policy-supplied deadline passes. It does not implement challenge verification or delivery. The owning collector must deduplicate observations by attempt in restricted storage, emit each terminal outcome once, and expose queue age separately; repeatedly counting the same overdue attempt would manufacture an outage.

```go
package recovery

import "time"

type Stage uint8

const (
    SMSPending Stage = iota
    EmailPending
    Verified
    Expired
)

type Observation struct {
    Stage    Stage
    Deadline time.Time
}

type Counter interface {
    Add(stage, outcome string, count int64)
}

func Observe(now time.Time, o Observation, c Counter) {
    switch o.Stage {
    case Verified:
        c.Add("authentication", "verified", 1)
    case Expired:
        c.Add("authentication", "expired", 1)
    case SMSPending, EmailPending:
        if o.Deadline.IsZero() || now.Before(o.Deadline) {
            return
        }
        stage := "sms"
        if o.Stage == EmailPending {
            stage = "email"
        }
        c.Add(stage, "overdue", 1)
    }
}
```

The instrumentation change is deliberately small: record verification progress alongside submission results, then connect that progress to report access in the investigation view. Do not infer an email failure from an overdue SMS stage, or retry both channels because an aggregate graph dipped. A stage can be overdue because of user abandonment, an expired challenge, or delayed processing; the audit trail and queue metrics are what distinguish those explanations.

An overdue counter cannot identify the cause by itself. That's a limit of the signal, and the runbook should say so before an operator automates a response.

Test the boundaries before deployment. Exercise an SMS that arrives after email recovery succeeds, a replacement challenge requested concurrently with verification, an expired code, duplicate event delivery to the collector, and successful authentication followed by denied report access. In each case, specify the expected terminal state and whether an attachment job may exist. Deploy the instrumentation before enabling channel switching, so an operational change has an observable baseline. No fabricated delivery test can substitute for a user completing verification.

## Buy versus build changes who receives the page

The relevant comparison is responsibility. A managed transport can reduce transport operations, while the application still owns recovery eligibility, challenge lifecycle, report authorization, and its definition of success. Self-hosting adds queue maintenance and delivery operations to that workload. Neither choice eliminates incident diagnosis.

| Boundary | Buy a managed component | Build or operate it internally |
| --- | --- | --- |
| Transport and queueing | Establish which acceptance and outcome signals the contract exposes | Own queue capacity, retries, and operational coverage |
| Recovery state | Confirm that exported events fit the application's state model | Own atomic consumption, expiry, and replacement semantics |
| Diagnosis | Test event export, retention, and reconciliation before commitment | Budget storage, dashboards, and collector maintenance |
| Future migration | Keep application states independent of external event names | Maintain adapter contracts and repeat transition tests |

The central trade-off is operational ownership. Managed delivery has a limitation: the application can investigate only the signals it receives. Internal operation requires enough capacity and staffing to maintain the queue and diagnose its failures. Budget on-call load and the ability to investigate a stuck login, alongside engineering time and recurring service costs. An additional transport is justified only if its evidence and operating burden improve the recovery path. An adapter with opaque outcomes can increase the number of places to look without making the report any more accessible.

Close the loop on the page. Use the agreed completion SLO to choose the alert window, then replay representative traffic and review abandoned attempts before enabling paging. An illustrative threshold of 5 overdue attempts has very different meaning in a window containing 10 attempts than one containing 10,000; neither threshold is a production recommendation. Combine volume, duration, and user impact, and route a report-generation delay to its own owner.

The cost of a threshold set too low is repeated investigation of abandoned logins and transient queues, followed by pressure to automate unnecessary fallback sends. Set it too high and property managers wait for reports while the submission dashboard stays green. Keep the simplest permitted email recovery path, but make verification and report progress the evidence that decides whether on-call should wake up.

## References

The recovery-security controls above draw on OWASP's token and PIN guidance. CTIA supplies US messaging interoperability context. The staged SLI, sample workload, collector, and alert policy are proposed engineering designs; the sources do not prescribe their thresholds.

## Further reading

- OWASP Forgot Password Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html
- CTIA Messaging Interoperability: https://www.ctia.org/the-wireless-industry/industry-commitments/messaging-interoperability-sms-mms
