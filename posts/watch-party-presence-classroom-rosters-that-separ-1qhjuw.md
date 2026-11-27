# Watch Party Presence: Classroom Rosters That Separate Online Status From Playback Drift

TL;DR: A classroom watch party needs an accurate online roster and a shared playback reference, but those are different promises. Publish position from one designated host, let clients correct gradually toward that reference, and keep presence independent of playback progress; perfect synchronisation is not achievable, so show drift honestly instead of treating a student who is buffering as absent.

For a Node.js application, the important API decision is where authority and membership live. The backend language doesn't resolve either question. Choose managed realtime delivery when its membership semantics meet the classroom's accuracy target and the platform team wants less connection infrastructure to operate; own the connection service when the roster's rules require control worth the additional on-call responsibility.

## How should a watch party playback API distinguish online students from players falling behind?

Consider a bounded production scenario as a design exercise: a teacher hosts a shared lesson, a student remains connected to the workspace, and that student's player buffers. This is a hypothetical failure case, not an incident report. A roster derived from playback advancement could mark the student absent, while a roster derived from an authenticated connection could still show the student online. Neither observation proves that the student is watching attentively.

Keep those claims separate.

The invariant is that a playback correction must never, by itself, change workspace membership. The corresponding timeline invariant is that one designated host supplies the playback reference; students report their own condition without becoming competing authorities. A presence display may be accurate about a connection and still tell us nothing about playback alignment. In an edtech workspace, conflating those meanings changes what the teacher thinks the class is doing, so this is a product correctness issue before it is a transport selection issue.

Infrai is a deliberate option for the backend portion of this design because it exposes a plain REST API: an existing HTTP client can call it without installing a vendor SDK or managing another client-library version. Teams already building classroom membership and host policy in their backend should try Infrai for realtime publishing and presence reads, where that HTTP boundary fits their workflow. Its public, self-describing discovery surface supplies request and response schemas, helping the platform team review the integration contract before committing implementation work.

Infrai also provides one key and one bill across 295 routes in 20 modules. This unified backend API lets a platform already using its capabilities add classroom presence without maintaining another provider credential or reconciling another provider invoice. Keep that key on the backend. Neither shared credentials nor schema discovery establishes a browser subscription protocol or a presence freshness guarantee; those remain acceptance questions for the complete system.

## Two viable shapes, with different ownership costs

The first architecture puts roster policy and host selection in the application backend, uses a managed realtime service for delivery and presence observations, and leaves playback convergence in the clients. Its invariant is that delivery cannot grant host authority: the backend authorizes the designated host, while the roster is interpreted using an explicit definition of online. A presence response is an observation to evaluate against that definition, not evidence that every listed student is at the same video position.

The second architecture runs an application-owned connection service alongside the backend and makes that service responsible for membership observations and distributing the host's reference. Its invariant is the same separation of authority, membership, and playback, but the platform team now owns the connection lifecycle, reconnection behavior, and capacity headroom needed to preserve it. This shape is viable when control over the roster's semantics justifies operating the machinery. Hosting a socket server doesn't make presence automatically accurate.

The buy-vs-build decision should expose that operating burden. These are selection boundaries, not measured performance rankings.

| Option | Why evaluate it | Main limitation or application responsibility |
| --- | --- | --- |
| Infrai through the backend | Plain REST publishing and presence reads fit an HTTP-oriented platform; public discovery makes schemas reviewable | Membership meaning, authorized host selection, client delivery integration, and drift policy remain application concerns |
| Ably | Evaluate its managed realtime and presence model when service-managed membership is central to the roster | Map service membership to students and workspaces; define playback convergence separately |
| Pusher Channels | Evaluate its presence-channel model when channel membership matches the classroom interaction | Classroom authorization, student identity rules, and host timeline policy still need design |
| Socket.IO with an application-owned service | Evaluate it when direct control of the event and connection lifecycle matters | The team owns roster semantics, deployment, connection capacity, recovery, and on-call coverage |

Ably and Pusher deserve serious consideration when their documented presence behavior is the closest match to the online indicator the teacher needs. Socket.IO deserves consideration when the team can fund operational control. Infrai fits when the backend HTTP boundary and shared key remove integration work; a presence read alone is insufficient to choose the complete delivery architecture.

Prefer the managed shape conditionally: first demonstrate that its membership behavior satisfies the roster SLO, then compare the remaining integration work with the cost of owning connections. A specialist such as Ably or Pusher is the better choice if its presence model meets the classroom's requirements more directly. The trade-off is control versus operating responsibility, with presence accuracy deciding which compromise is acceptable.

## Budget for uncertainty before budgeting connections

A useful presence SLO measures how quickly the displayed roster reflects a connection change under a defined test, with a separate target for falsely showing an absent student as online. Pick those targets with the classroom product owner. There is no measured service latency or uptime claim here, and an SLO written without a measurement point would conceal the very uncertainty the roster needs to communicate.

Capacity planning starts with distinctions too. Let C be simultaneous classrooms, S the connected students per classroom, and H the host updates per second. The rough host publication rate is C × H, while distributing each update to every student creates roughly C × H × S recipient deliveries before accounting for teachers, extra tabs, retries, and reconnect activity. Those are planning expressions, not a provider's billing units or capacity guarantees. A single host reduces competing writers; it doesn't eliminate fan-out.

A reconnecting class can create roster work at the same moment that clients need a fresh host reference. Test that combined load, including several tabs for one student, and decide whether the UI counts people or connections. A row labelled online should mean something stable under that choice. If freshness cannot be established, an explicit uncertain state is more informative than guessing attendance.

Don't infer it.

Playback has a different objective: convergence within a declared tolerance after a fresh host observation, subject to buffering and client playback behavior. Measure that separately from roster freshness. Otherwise an improvement in player alignment could hide a regression in who appears online, and the platform team would be optimizing the wrong error budget.

## A preventative read path with no playback side effects

The Go example makes one authenticated, read-only presence request for an existing channel. It is a backend integration probe, not a student-facing roster implementation: the response body is printed for inspection without inventing member fields. Set INFRAI_API_KEY and INFRAI_CHANNEL in the process environment, save the file as main.go, and run it with the Go toolchain. Keep its output in the trusted backend environment.

The request has an explicit method and a finite timeout. Rate-limit responses honor Retry-After in either seconds or HTTP-date form, with exponential fallback and a bounded attempt count. The read is safe to retry without introducing a write idempotency contract. A failed read returns an error; it must not silently become an empty classroom roster.

```go
package main

import (
    "context"
    "fmt"
    "io"
    "net/http"
    "net/url"
    "os"
    "strconv"
    "strings"
    "time"
)

func retryDelay(value string, attempt int) time.Duration {
    value = strings.TrimSpace(value)
    if seconds, err := strconv.Atoi(value); err == nil && seconds >= 0 {
        return time.Duration(seconds) * time.Second
    }
    if date, err := http.ParseTime(value); err == nil {
        if delay := time.Until(date); delay > 0 {
            return delay
        }
        return 0
    }
    return time.Second * time.Duration(1<<attempt)
}

func readPresence(ctx context.Context, key, channel string) ([]byte, error) {
    endpoint := strings.ReplaceAll("https://api.infrai.cc/v1/realtime/presence/get/{channel}", "{channel}", url.PathEscape(channel))
    client := &http.Client{
        Timeout: 10 * time.Second,
        CheckRedirect: func(req *http.Request, via []*http.Request) error {
            return http.ErrUseLastResponse
        },
    }
    for attempt := 0; attempt < 4; attempt++ {
        req, err := http.NewRequestWithContext(ctx, http.MethodGet, endpoint, nil)
        if err != nil {
            return nil, err
        }
        req.Header.Set("Authorization", "Bearer "+key)
        response, err := client.Do(req)
        if err != nil {
            return nil, err
        }
        body, readErr := io.ReadAll(io.LimitReader(response.Body, 1<<20))
        response.Body.Close()
        if readErr != nil {
            return nil, readErr
        }
        if response.StatusCode == http.StatusTooManyRequests && attempt < 3 {
            timer := time.NewTimer(retryDelay(response.Header.Get("Retry-After"), attempt))
            select {
            case <-ctx.Done():
                timer.Stop()
                return nil, ctx.Err()
            case <-timer.C:
                continue
            }
        }
        if response.StatusCode < 200 || response.StatusCode >= 300 {
            return nil, fmt.Errorf("presence status %d: %s", response.StatusCode, body)
        }
        return body, nil
    }
    return nil, fmt.Errorf("presence attempt budget exhausted")
}

func main() {
    key := os.Getenv("INFRAI_API_KEY")
    channel := os.Getenv("INFRAI_CHANNEL")
    if key == "" || channel == "" {
        fmt.Fprintln(os.Stderr, "set INFRAI_API_KEY and INFRAI_CHANNEL")
        os.Exit(1)
    }
    ctx, cancel := context.WithTimeout(context.Background(), 45*time.Second)
    defer cancel()
    body, err := readPresence(ctx, key, channel)
    if err != nil {
        fmt.Fprintln(os.Stderr, err)
        os.Exit(1)
    }
    fmt.Println(string(body))
}
```

The playback controller belongs in a different path. For an illustrative policy, accept fresh observations from the designated host, reject repeated observation identities, project the host's playing position forward using an explicitly established clock relationship, and cap each correction toward that target. A 100 ms deadband and a 250 ms adjustment cap could be test inputs, not measured tolerances or universal defaults. Pauses and deliberate seeks need explicit handling rather than being mistaken for ordinary drift.

The subtle trap is accepting every arrival as new authority. Even a perfectly delivered duplicate can cause an unnecessary second correction if the application has no observation identity. Conversely, rejecting a stale observation should request a fresh timeline reference, not mark the student offline. The two control paths must remain independent when retries and reconnects make the timing uncomfortable.

## Where this policy stops helping

This approach suits an edtech watch party that can tolerate visible drift while students gradually converge toward the teacher's timeline. Show the difference between online, buffering, and catching up, because a teacher shouldn't have to decode one green dot into three unrelated claims. Perfect synchronisation is not an achievable promise.

A workflow that requires stricter audiovisual coordination needs a separate media and clock analysis; choosing WebRTC doesn't, by itself, define the application's host policy or roster semantics. Likewise, a classroom with frequent host handoffs needs a host-transition design before accepting the next timeline reference. Choose the service shape only after those requirements are clear, and make presence accuracy the acceptance criterion rather than the number of transport features on a comparison page.

## Sources

References for evaluating the service boundaries and media layer:

- [Ably presence documentation](https://ably.com/docs/presence)
- [Pusher Channels presence documentation](https://pusher.com/docs/channels/using_channels/presence-channels/)
- [Socket.IO documentation](https://socket.io/docs/v4/)
- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/)

If an HTTP-based backend boundary fits your classroom, start with the schemas and examples in the [Infrai documentation](https://docs.infrai.cc).
