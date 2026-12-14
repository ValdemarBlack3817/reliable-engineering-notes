# Recording Video Sessions in 2026 With Reconnect Checkpoints (For Commerce Editors)

Keep the video recording behind a durable recording API, and give reconnecting editor clients separate recovery paths for the recording and collaborative cursors. The deciding constraint is that returning to a commerce editing session must not confuse a fresh cursor position with proof that the call was captured and retained.

Short answer: for a Node.js application hosting video calls alongside a collaborative product editor, use the application API to authorize recording jobs, expose their status, and control access to retained artifacts; make media capture an explicit component with its own completion evidence. Recover current cursors from a snapshot, while backfilling durable recording transitions from a checkpoint. Treat this as a proposed operating contract, with acceptance tests before deployment, rather than an assumption about what a media connection provides.

## How should a recording API keep a video session recoverable?

Consider an e-commerce team reviewing a product description in an editor while speaking over a video call. A participant loses connectivity, returns to the same document, and expects both the other editors' cursors and the recording status to be correct. Those expectations require different evidence. The current cursor is useful now; an old cursor trail is usually irrelevant to getting back to work. A recording transition, however, can explain whether capture started, stopped, or reached an artifact that the application can keep.

W3C WebRTC 1.0 specifies peer connections, media tracks, and connection state. Its connection state is not an application retention receipt. That boundary matters to a Node.js backend: receiving a request to record, or observing a healthy call connection, does not itself establish the application's recording lifecycle. The API contract needs to say what constitutes completion and which component supplies the evidence.

Separate the clocks.

In this design, cursor messages carry a document identifier, a participant connection generation, and a monotonically increasing sequence within that generation. A recording job has its own identifier and a durable transition sequence. These are proposed application fields, not fields promised by WebRTC. Keeping them distinct lets a reconnect discard stale cursor traffic without discarding the recording history needed to explain the session. It also avoids a subtle trap: using a single last-seen counter for both channels can make an unrelated cursor update appear to acknowledge a recording transition.

## Define the receipt before implementing capture

The useful implementation question is who owns the evidence for each transition.

Start with requested, capturing, finalizing, available, and failed as proposed job states. A successful request creates or returns the same job for the same scoped idempotency key. The capture component supplies capture evidence. Finalization verifies the retained artifact against the job's expected recording generation; only then may the application expose available. A retry must not create a second recording simply because the caller lost the first response.

For the commerce editor, bind the job to the workspace, document, and call identifiers, but authorize access independently of cursor membership. A participant appearing in an editor does not, by itself, satisfy the proposed playback authorization policy. The application should evaluate that policy when issuing access to the retained recording, including after the call has ended.

Here is a small Go policy example for the finalization boundary. The Node.js service can implement the same contract; this function deliberately covers only the decision to accept a verified receipt. It does not capture media, inspect a file, persist a transition, or authorize a caller. Those operations belong to their respective components.

```go
package recording

import "errors"

type Job struct {
    ID         string
    Generation uint64
    State      string
}

type Receipt struct {
    JobID            string
    Generation       uint64
    ArtifactID       string
    VerifiedReadable bool
}

func AcceptReceipt(job Job, receipt Receipt) error {
    if job.State != "finalizing" {
        return errors.New("job is not finalizing")
    }
    if receipt.JobID != job.ID || receipt.Generation != job.Generation {
        return errors.New("receipt belongs to another recording attempt")
    }
    if receipt.ArtifactID == "" || !receipt.VerifiedReadable {
        return errors.New("artifact verification is incomplete")
    }
    return nil
}
```

A boolean named VerifiedReadable is a trust boundary, not a verification algorithm. Accept this receipt only from the authorized finalizer, after checking the artifact in the intended storage location. Commit the available state conditionally against the same job generation so that a stale finalizer cannot win a race with a replacement attempt. Store the transition before acknowledging it. If that commit fails, leave the job recoverable and retry the operation against its current state.

Retention needs an equally explicit owner. Define the retention deadline and deletion behavior as application policy, keep artifact identifiers in durable metadata, and require reconciliation between metadata and storage. A status response can then distinguish an available recording from one whose retention period has ended. Do not silently reuse available to describe both conditions.

## Backfill recording transitions and replace stale cursors

On reconnect, request the current cursor snapshot and a recording snapshot with an associated durable sequence. Apply recording transitions strictly after that sequence. The service must establish a consistent boundary between snapshot and subsequent delivery; otherwise, an event published between the two requests can disappear from the client's view even though both requests succeeded. Choose a transactional snapshot boundary or subscribe first and buffer transitions while obtaining the snapshot, then discard buffered transitions already represented there.

Bound the recovery.

If a checkpoint is outside the retained transition history, return an explicit reset instruction and obtain a fresh snapshot. Avoid promising unlimited replay merely because the normal reconnect path works. For cursors, accept the latest position from the current connection generation and expire positions according to a documented freshness policy. Replaying the old participant's entire movement history is an optional product feature, not a prerequisite for recovering current presence.

Make the replay test concrete: in a synthetic session, let the recording snapshot include transition 40, buffer transitions 41 and 42 while the client installs that snapshot, and then deliver 41 again. The expected result is one application of 41 followed by 42, with a reconnect checkpoint of 42. Now let the participant reconnect using a new cursor generation while a delayed position from the previous generation is still in flight. That position must not overwrite the current snapshot. Finally, repeat the recording request with its original idempotency key after simulating a lost response, and assert that the same job identifier comes back. This is a proposed test fixture, not an observed incident. It checks three independent boundaries in one user journey: duplicate transitions, obsolete cursor ownership, and ambiguous request completion. A green connection indicator would prove none of them.

As an illustrative capacity exercise, suppose a review has 12 editors, each sending 5 cursor updates per second. That gives 60 incoming updates per second; forwarding every update to the other 11 participants creates 660 recipient deliveries per second before reconnect traffic. These are planning inputs, not measured performance. Coalescing positions can reduce the delivery workload, but dropping intermediate recording transitions changes the recovery contract. Budget those paths separately.

The reconnect surge deserves its own load case. A room's steady update rate says little about the work generated when all 12 editors request snapshots and transition backfill together, especially if recording finalization is also consuming resources. Reserve capacity for recovery, cap replay work per request, and expose a reset path that the client actually exercises in tests. A queue without an age limit merely hides an SLO violation.

## Assign operational ownership before choosing buy or build

A managed capture component and a self-hosted one can both fit this contract. The useful comparison is which team owns capture recovery, finalization, storage reconciliation, and the evidence needed during an incident. Price cannot answer that question.

| Responsibility | Buy the capture component | Build and operate capture |
| --- | --- | --- |
| Completion evidence | Require a documented completion signal and verify its mapping to the application receipt | Define the receipt and operate its producer |
| Recovery boundary | Evaluate retry semantics and observable job state before adoption | Implement retries, generation checks, and reconciliation |
| Capacity planning | Verify concurrency limits and behavior during reconnect surges | Provision capture workers and measure recovery headroom |
| On-call ownership | Keep a named owner for integration failures and artifact access | Assign owners for capture, finalization, and storage failures |

The main trade-off is operational control versus on-call load.

Self-hosted capture is not suitable for a team that cannot staff capture and finalization recovery; evaluate a managed component against the same receipt contract instead. A managed component has a limitation too: if it cannot expose completion evidence and bounded recovery semantics, it cannot satisfy this design. That is a reason to reject the integration, regardless of how easy its starting-recording demonstration looks.

Don't outsource the acceptance criteria.

The platform roadmap should include time for the operational contract, because delegating capture does not establish the application's retention policy or prove its reconnect behavior.

## Verify recovery, then rehearse rollback

Define separate SLOs for recovering current cursors, observing recording transitions, and reaching a verified available artifact after capture stops. Set targets from the product's tolerance and measured workload rather than borrowing a latency number from an unrelated system. Track recovery latency, checkpoint resets, oldest pending finalization age, and jobs that claim availability without a matching verified artifact; the last condition should fail the release check.

Test the ambiguous boundaries first: disconnect after the request is committed but before its response arrives; deliver a finalization receipt twice; deliver a receipt from an older generation; reconnect with an expired checkpoint; and reconnect while capture is still finalizing. For each case, specify the expected durable state and the client-visible recovery result. Also test authorization after workspace access changes. A recording that remains in storage should not bypass the application's current access decision.

For rollout, introduce the new receipt checks in observation mode, compare their decisions with current job outcomes, and investigate mismatches before making them authoritative. Then enable the recovery path for a bounded set of sessions. Keep protocol versions explicit so an older client cannot interpret a reset instruction as an empty, successful backfill.

Rollback must preserve evidence.

Disable admission of new jobs through the new path while allowing already accepted jobs to finalize under their recorded protocol version; keep the durable transition log and artifact metadata readable throughout the rollback. Verify that reconnecting clients can still obtain a truthful snapshot. The release is ready when an interrupted commerce review can recover current cursors and explain the retained recording's state without treating one as evidence for the other.

## References

- W3C WebRTC 1.0: Real-Time Communication Between Browsers — peer connections, media tracks, and connection state: https://www.w3.org/TR/webrtc/
