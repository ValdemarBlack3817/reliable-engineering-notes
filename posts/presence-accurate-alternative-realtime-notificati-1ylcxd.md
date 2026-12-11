# Presence Accurate Alternative Realtime Notification APIs Without Operating Socket Servers

Game chat changes the selection criterion: a delivered notification is useful, but a false online indicator changes who players invite, whisper to, or wait for. Choose a managed realtime API only after proving that the application can reconstruct presence across reconnects without treating a transport connection as a player session.

**TL;DR:** keep durable membership and notification state in application storage, model presence as a short lease with a monotonically increasing session epoch, and make every resumed delivery idempotent. Let a provider carry transient events; do not let its connection list become the source of truth. Compare services by the evidence they expose for recovery, authorization, backpressure, and observability, then capacity-plan against peak concurrent sessions and reconnect bursts rather than a headline unit price.

## What Does a Reconnect Actually Prove?

Consider a bounded production scenario: a player backgrounds a mobile game for 47 seconds while moving between Wi-Fi and cellular service. The old connection may remain visible until a timeout while the new connection authenticates, so two live transports can represent one person. Reverse the timing and neither transport may appear live for a short interval even though the player is actively returning. Neither observation proves that the player joined or left the room.

This is the incident lesson worth preserving even without a named incident: **connection presence and game presence answer different questions**. A connection registry describes what the delivery plane can currently see. Game presence describes an application claim with an owner, a room, a session generation, and an expiry policy. Conflating them produces phantom occupants, duplicate join messages, and unread counts that move backward after replay.

I would set a presence SLO before opening a vendor comparison page. One useful shape is: 99.9% of authenticated room members see an online/offline state no more than 10 seconds stale during ordinary operation, measured from the authoritative lease transition. Those numbers are examples, not universal targets; a turn-based lobby and a competitive squad room have different tolerance. The important part is that the numerator counts correct state, rather than successful publishes.

WebRTC does not remove this requirement. Its specification defines peer connections and data channels, while application signaling is outside its scope. A browser-to-browser data path can carry chat, but the application still needs an authenticated authority for room membership, reconnect reconciliation, and presence expiry.

Transport is insufficient.

## Make Presence a Lease, Not a Socket

The server should issue a session epoch after authentication. Each heartbeat renews a lease only when its epoch matches the player's current epoch; a reconnect advances the epoch, making delayed heartbeats and disconnect callbacks from the older connection harmless. Store the durable room membership separately, because “allowed in this room” and “currently reachable” have different lifetimes.

A minimal state transition needs four values: player ID, room ID, session epoch, and lease expiry. The client may also send its last applied event sequence when reconnecting. The server answers with a snapshot plus events after that sequence, or a fresh snapshot when the retained event window no longer covers the gap.

Order matters.

The preventative path below shows the application-side invariant. The repository implementation can use a transaction, a compare-and-swap primitive, or a conditional write, but the acceptance condition must remain atomic.

```go
package presence

import (
	"context"
	"errors"
	"time"
)

var ErrStaleSession = errors.New("stale session epoch")

type Lease struct {
	PlayerID string
	RoomID   string
	Epoch    uint64
	Expires  time.Time
}

type Store interface {
	Current(ctx context.Context, playerID, roomID string) (Lease, error)
	CompareAndRenew(ctx context.Context, previous, next Lease) error
}

func Renew(ctx context.Context, store Store, playerID, roomID string, epoch uint64, now time.Time, ttl time.Duration) error {
	current, err := store.Current(ctx, playerID, roomID)
	if err != nil {
		return err
	}
	if current.Epoch != epoch {
		return ErrStaleSession
	}

	next := current
	next.Expires = now.Add(ttl)
	return store.CompareAndRenew(ctx, current, next)
}
```

The same epoch check belongs on disconnect handling. A late close from epoch 18 must not mark epoch 19 offline. Publish presence changes through an outbox tied to the authoritative write, assign each change a stable event ID, and have consumers retain the highest applied sequence per room. “At least once” delivery then becomes duplicate work rather than corrupt state.

This model does not apply unchanged to anonymous spectators who never need an authoritative roster. For a high-volume public stream, approximate viewer counts can be sampled or aggregated because a single false positive has little product impact. It also does not make sense to force every typing indicator through durable storage; typing is transient, expires quickly, and can be dropped under pressure.

## How Should an Alternative Realtime Notification API Handle Reconnects?

The original shortlist may contain Pusher, Ably, and Knock, but their names do not settle the architecture. Evaluate each candidate with the same black-box harness and its current contract documentation. The useful result is a record of observed behavior under your workload, not a feature-grid winner.

Start with a client that joins a room, receives numbered messages, loses connectivity, and reconnects after several controlled gaps. Test a gap shorter than the recovery window, one longer than it, a token expiry during the gap, and two simultaneous reconnects for the same player. Then inject delayed disconnects. Record whether the client receives a replay, a snapshot signal, a detectable gap, duplicates, or silent loss; reject any design that cannot distinguish “nothing happened” from “history is unavailable.” Keep the test outside every provider SDK where possible so a passing result means the application contract survived, rather than one callback happened to fire. Save the ordered event IDs and lease transitions as artifacts. A screenshot of a green dashboard cannot explain a roster error three hours later.

Presence accuracy also depends on authorization timing. A player removed from a guild while offline must not recover guild messages merely because an earlier connection held a valid subscription. Reauthorize on resume, scope credentials to the room and player, and make revocation latency an explicit test result. Do not infer access from possession of an old channel name.

For observability, require enough identifiers to connect an application publish to a client receipt without logging message bodies: event ID, room ID, session epoch, publish timestamp, connection or attempt ID, and outcome. Track recovery-gap rate, duplicate-application rate, lease-expiry lag, authorization denials, and reconnect latency. A global publish-success chart can stay green while one room repeatedly loses its roster.

The harsh test is a reconnect wave. Size it from daily peak concurrent sessions, expected devices per player, heartbeat interval, lease duration, and the largest plausible simultaneous recovery cohort. If 80,000 clients reconnect over 20 seconds, the control plane sees roughly 4,000 connection attempts per second before retries, authentication, room subscriptions, snapshot reads, and replay traffic. That arithmetic is not a benchmark or a promise; it is the minimum load shape the evaluation must represent.

Burst math wins.

## The Buy Versus Build Boundary

“No socket server” should mean the team does not operate connection fleets, not that it has outsourced application correctness. Managed transport can remove load balancing, connection lifecycle work, and some regional delivery operations. The team still owns identity, membership, durable notification state, reconciliation rules, and user-visible SLOs.

The limitation is operational dependency: a managed transport is not suitable when policy requires complete control of the connection plane, when the service cannot meet a required deployment boundary, or when its tested recovery contract cannot satisfy the presence SLO. Self-hosting is the corresponding trade-off, not a free escape; it transfers fleet capacity, upgrades, regional failover, abuse controls, and overnight paging to the platform team. A transient-only design is appropriate for typing indicators and approximate spectator counts, but not for authoritative membership or durable in-app notifications.

| Boundary | Managed transport | Self-hosted transport |
| --- | --- | --- |
| Connection capacity | Contract and quota to verify | Fleet and headroom to provision |
| Presence truth | Keep in application storage | Keep in application storage |
| Reconnect behavior | Test provider recovery semantics | Implement and test recovery semantics |
| On-call load | Provider dependency plus integration | Network, fleet, and integration ownership |
| Lock-in pressure | Protocol and recovery API coupling | Operational tooling and custom code |
| Cost model | Connections, messages, bandwidth, and retained history | Compute, bandwidth, storage, engineering, and on-call |

My capacity-planning reflex is to translate both columns into the same demand model. Use peak connected clients, fan-out per room, payload bytes, heartbeat traffic, retained history, regional egress, and reconnect amplification. Apply published quotas and contract terms at evaluation time because they can change. A cheap steady-state message can be irrelevant when authentication calls, presence updates, or replay traffic dominate a launch-day reconnect wave.

The decision should include an exit test. Keep provider-specific connection and recovery code behind a narrow adapter, while application events retain provider-neutral IDs and sequences. Export enough state to rebuild a room snapshot without querying a transient connection registry. Once per release, run the recovery harness against the adapter contract. This costs engineering time now, but it turns lock-in from a vague objection into a measured migration boundary.

## A Release Gate for Accurate Game Chat

Ship only when the implementation can demonstrate four properties under fault injection: a stale session cannot renew or clear a newer lease; every missed range is recovered or replaced by an explicit snapshot; room authorization is reevaluated after reconnect; and duplicate delivery cannot duplicate application state. Measure these at expected peak plus a documented headroom factor, including the reconnect cohort.

Then make the service decision from evidence. Weight presence correctness and recovery visibility first, operational burden second, portability third, and forecast cost against the same capacity model. The final choice may differ by team because on-call coverage and migration tolerance differ, but the invariant does not: **the authoritative roster must survive transport churn without guessing**.

## Sources

- https://www.w3.org/TR/webrtc/
