![Tangled glowing orange threads converging in dark space, illustrating concurrent process collisions in a Go payment outage.](https://cdn.thenewstack.io/media/2026/08/e0c2173e-a-c-zipspnjlecq-unsplash-1024x577.jpg)

We used AI to help write code that lets our software resume processing payments after an interruption. During an outage, dozens of processes tried to reclaim their work at the same time. They kept retrying on the same schedule, and it overwhelmed the services that assign the work. Here are 9 lessons from our postmortem on how the outage unfolded and what we changed.

## 1. Recovery was supposed to make us more resilient

Workers own logical shards to process our payment events, coordinating ownership through etcd leases. A worker can process a shard only while holding its lease, which it must keep alive as it works. When ownership lapses, the old worker must stop acting as owner, and an eligible replacement can resume processing only after acquiring the lease.

This architecture turns a temporary interruption into an availability problem with a defined recovery path. A shard stalls while ownership is contested—the longer it stays unavailable, the longer events wait and the deeper the backlog grows. Automated recovery shortens that interval without forcing an operator to intervene every time a worker drops.

We used AI assistance to build this recovery feature so workers could automatically reacquire shard ownership after an interruption. The scope seemed bounded: a worker tries to obtain a lease; if it fails, it tries again; once it gains ownership, processing resumes. Because the visible operation happens locally on a single worker, the requirement looked local, too.

However, a lease is not a private resource. Multiple workers can become eligible to recover during the same disturbance and hit the same coordination layer simultaneously. Their behavior forms a single distributed recovery process. A retry loop that looks reasonable for one worker creates a completely different load pattern when dozens of workers execute it together.

That distinction matters across the system. The current owner needs to renew its lease, a replacement worker needs to acquire one, and the database must reject writes from any process that lost ownership. These three distinct responsibilities all converge on the same shard. We built the feature to accelerate recovery, without asking whether its own behavior could make a shared failure harder to survive.

## 2. AI built the recovery loop

The feature’s contract was straightforward: attempt to acquire the shard lease, retry on transient failures, stop when the context cancels, and resume processing only when the coordinator grants ownership. A worker must never infer ownership merely because it started retrying, nor continue processing because a past attempt succeeded.

The generated loop expressed this sequence in a few lines of Go:

```

Go
ticker := time.NewTicker(500 * time.Millisecond)
defer ticker.Stop()
for {
    err := n.tryAcquireLease(ctx, shardID)
    if err == nil {
        return nil
    }
    select {
    case <-ctx.Done():
        return ctx.Err()
    case <-ticker.C:
    }
}


```

It is easy to see why the code [passed review](https://thenewstack.io/review-decisions-not-diffs/). It attempts acquisition before waiting, exits on success, handles context cancellation explicitly, and loops back on failure. As a literal implementation of “keep trying until the lease is available or canceled,” the control flow is clean and legible.

> “In a system where many owners share one coordination service, retry scheduling is a fleet-level property. Code can fulfill its local contract while generating an unsafe traffic pattern when multiplied across workers.”

The consequential flaw hides in the schedule. When many loops enter recovery together, a fixed-period ticker keeps their attempts correlated. While Go’s ticker does not guarantee an exact half-second sleep after every failed call—it adjusts intervals or drops ticks for slow receivers—the generated policy lacks randomized spacing and an expanding retry window.

In a system where many owners share one coordination service, retry scheduling is a fleet-level property. Code can fulfill its local contract while generating an unsafe traffic pattern when multiplied across workers. Our outage made that distinction operational, not theoretical.

## 3. The outage revealed what the tests missed

During a subsequent outage, coordinated recovery devolved into a retry storm. An initial disturbance forced multiple workers to recover ownership at the same time. As they entered the AI-generated acquisition path, their repeated attempts hammered the coordination service while it was already struggling to restore ownership. The retry traffic amplified the outage: work stalled waiting for leases because the component coordinating recovery was buried under duplicate requests.

In our postmortem, we had to separate the trigger from the amplifier. The initial disturbance forced workers into recovery, while the fixed-period retry design dictated what they did next. The outage wasn’t caused simply by having a retry loop; it was aggravated by how many instances of that loop behaved together under a shared failure.

This causal distinction changes what tests must prove. A single-worker unit test asks whether the function eventually returns. The incident asked a different question: when many workers need ownership at once, does the retry policy spread requests out enough for the coordination service to make progress? A test checking only for eventual success passes even while the system generates damaging bursts along the way.

The retry storm also showed why “it retries every half second” is an inadequate operational description. A ticker is a scheduling primitive, not a fleet-level traffic-control policy. Actual request timing depends on when each loop starts, how long acquisition calls take, whether ticker events are pending when a call returns, and how worker schedules align. A fixed cadence preserves correlation; it doesn’t prove every worker hits `etcd` at the same millisecond, which is why we needed to measure aggregate behavior rather than assume it.

> “The immediate lesson wasn’t ‘add more retries’ or ‘lengthen the interval.’ We needed a policy that broke correlation under shared failure—which meant treating retry scheduling as a core part of the ownership protocol.”

The immediate lesson wasn’t “add more retries” or “lengthen the interval.” We needed a policy that broke correlation under shared failure—which meant treating retry scheduling as a core part of the ownership protocol.

## 4. Follow the ownership lifecycle

A worker trying to become an owner and a worker that already owns a shard operate in different states. Reacquisition determines how fast a replacement becomes eligible to process; renewal determines whether the current owner keeps its lease. Retry scheduling governs only the first path, but a resilient design must protect both.

The AI-generated fixed schedule had replaced a much safer pattern: capped exponential backoff with full jitter. Under exponential backoff, the delay window expands after repeated failures. With full jitter, each worker picks a random delay within that window. Two workers failing simultaneously won’t retry on the same cadence, and the delay window grows if the coordinator stays unhealthy.

For distributed failures, randomness isn’t cosmetic—it reshapes the aggregate arrival pattern. Best practices for preventing cascading failures call for [randomized exponential backoff](https://thenewstack.io/when-do-retry-backoff-and-jitter-work/), bounded retries, server-wide retry budgets, and clear separation between retryable and permanent errors. Engineers must also avoid stacking retries across multiple layers, which multiplies request volume.

A simplified helper makes this scheduling rule explicit:

```

Go
// Inputs are validated: base > 0, cap >= base, cap < math.MaxInt64.
func fullJitter(attempt uint, base, cap time.Duration, rng *rand.Rand) time.Duration {
    window := base
    for i := uint(0); i < attempt && window < cap; i++ {
        if window > cap/2 {
            window = cap
            break
        }
        window *= 2
    }
    if window > cap {
        window = cap
    }
    if window == math.MaxInt64 {
        return time.Duration(rng.Int63n(int64(window)))
    }
    return time.Duration(rng.Int63n(int64(window) + 1))
}


```

This snippet calculates the delay; it is not a complete lease-acquisition loop. A production supervisor must still wait on the returned duration or context cancellation, enforce a strict deadline on each acquisition RPC, separate transient errors from permanent ones, and apply a retry budget at the proper scope. Even if a supervisor must wait indefinitely for ownership, individual RPCs and aggregate request rates must remain bounded. (Note: `rand.Rand` and its underlying source are not safe for concurrent use without synchronization—give each worker its own source or guard shared access.)

To test this properly, we measured request distribution rather than eventual success. We spun up a controlled group of workers after a simulated loss of ownership and recorded every acquisition attempt and response. We ran both the fixed schedule and the jittered policy under identical coordinator latency and failure conditions, varying worker counts and request durations while comparing peak attempts per window, total attempts, acquisition latency, and time to restore ownership. Using a deterministic fake clock—such as Go’s `testing/synctest` package (introduced experimentally in Go 1.24 and stabilized in Go 1.25) or, on earlier toolchains, an injected clock—made these concurrent tests reproducible.

Backoff [prevents retries from compounding a disturbance](https://thenewstack.io/scaling-ai-code-verification/), but it doesn’t prove lease renewals run on time, former owners stop writing, or replayed financial events stay safe. To address those risks, our investigation had to follow the second half of ownership: the heartbeat.

## 5. The other side of the problem

A shard remains safely owned only while the worker renews its lease, and the renewal path has strict timing requirements. A slow database operation must never hold a general-purpose registry lock long enough to starve the heartbeat.

Originally, ProcessShard acquired a read lock to look up the worker in the shard registry, then released it before calling `SyncLedgerWithDB`. In the AI-generated version, that lookup became an exclusive mutex held across the entire database call:

```

Go
n.mu.Lock()
defer n.mu.Unlock()

worker, exists := n.shards[shardID]
if !exists {
    return ErrShardNotOwned
}
return worker.SyncLedgerWithDB(ctx, n.db)


```

That deferred unlock creates a major bottleneck. Instead of protecting just the map lookup, the lock stays held until `SyncLedgerWithDB` returns. A slow database query stretches the critical section, and the heartbeat path competes for the same mutex before calling `KeepAliveOnce` on `etcd`:

```

Go
n.mu.Lock()
defer n.mu.Unlock()
return n.lease.KeepAliveOnce(ctx, n.leaseID)


```

Two unrelated operations end up contending for one in-process lock. Processing needs database I/O time, while renewal needs predictable scheduling time to keep the lease alive. When processing holds the mutex, the heartbeat blocks until the database call finishes; if that wait consumes the remaining lease margin, the worker misses its renewal window, and etcd deletes the keys attached to the expired lease.

While the mutex flaw and the retry storm both live in the ownership lifecycle, they are independent defects. Retries amplify load during reacquisition; the shared lock starves renewal while a worker still holds ownership. One disrupts takeover, while the other undermines continued authority.

A final boundary exists after lease expiry: losing a lease does not terminate a paused Go process. A worker can stall long enough to lose its lease, then wake up after a replacement has already claimed the shard. Context cancellation helps, but it cannot guarantee that a former owner won’t commit stale writes. The database itself must enforce ownership at the moment protected state changes.

That is the job of a fencing epoch. Each ownership handover generates a monotonically increasing token, which the new owner registers with the database before processing events. Every ledger write verifies the current token inside the same transaction or serialization boundary. If the new owner holds epoch 18, a resumed process carrying epoch 17 gets rejected.

> “The real question wasn’t whether one function worked, but whether the feature preserved coordination across goroutines, processes, leases, and financial state.”

An `etcd` lease ID is not automatically a valid fencing token—what matters is monotonic ordering enforced by the storage engine accepting the write. While the exact PostgreSQL schema and isolation protocol depend on our data model, the invariant is non-negotiable: an expired owner must never commit after a new owner takes control.

Tracing ownership from acquisition through renewal to database writes shifted our review boundary. The real question wasn’t whether one function worked, but whether the feature preserved coordination across goroutines, processes, leases, and financial state.

## 6. The wider audit

This incident shows why our unit of code review must expand. A feature prompt may describe a single function, yet recovery risks span function boundaries and runtime states. We needed a repeatable audit process for [future AI-assisted changes](https://thenewstack.io/go-language-ai-agents/), not a one-off patch inspection.

We established a six-stage audit workflow where each step produces evidence for the next:

1. **Freeze the repository:** Record the exact commit SHA, Go toolchain version, module layout, dependency files, build tags, target platforms, generated-code boundaries, build/test commands, scanner versions, and configuration hashes. Log the exact packages and files each tool analyzes—a root-level `go vet` in a multi-module repo might miss submodules, and a green CodeQL workflow doesn’t prove all build variants were captured.
2. **Run complementary static analysis:** Combine CodeQL’s `security-and-quality` suite with `go vet` and `Staticcheck` to catch suspicious constructs, concurrency bugs, and performance flaws. Use `govulncheck` to verify reachable vulnerabilities (keeping in mind its limits around reflection and `unsafe`), `gosec` for security patterns, `depguard` to enforce import boundaries, and a clone detector to spot duplicated logic. Remember that static analysis cannot prove fleet-level recovery safety—that requires architectural review and behavioral testing.
3. **Review system invariants:** For every modified goroutine, document its creator, resource ownership, cancellation path, and join point. Trace context propagation through blocking RPCs and downstream calls, since a caller deadline fails if a callee drops the context or blocks uninterruptibly. Map the shutdown call graph and check for self-wait cycles.
4. **Exercise failure conditions:** Inject database outages, lease losses, mid-flight cancellations, and repeated shutdowns. Verify that a slow worker cannot starve heartbeats or shard reassignments. Tests must prove that operations finish within strict time bounds and preserve ownership invariants—a nil error return is insufficient. Use synchronization barriers to force lock contention, fake clocks (`testing/synctest`) for retry schedules, and fault injection for ownership transitions.
5. **Adjudicate findings:** Consolidate tool outputs into a single register with stable IDs, rule names, commits, locations, affected packages, evidence, impact, confidence, reachability, owners, dispositions, and exception expiration dates. Preserve raw reports (including SARIF files), and classify every item as confirmed, duplicate, false positive, accepted exception, fixed, blocked, or under investigation. Prioritize by operational blast radius and reachability, not line count. When a defect appears in generated code, trace it back to the prompt, generator, or template so the next generation run doesn’t reintroduce it.
6. **Establish and repeat the baseline:** Capture these findings as a baseline before and after remediation to verify that fixes hold without regressions.

## 7. Refactoring for safe ownership

Remediation must follow the invariants uncovered during the audit. Engineers should apply fixes in bounded steps, documenting the observable behavior that must remain unchanged before each refactor. Rewriting retry logic, worker lifetimes, lease renewal, and ledger semantics all at once makes it impossible to isolate what fixed a bug or introduced a new one.

* **Reacquisition:** Restore capped exponential backoff with jitter, enforce per-RPC deadlines, retry only transient errors, surface permanent failures immediately, and apply a process-level retry budget. Keep the outer supervisor alive while a shard is unavailable, but bound individual requests and aggregate traffic. Log attempts by shard, worker, and error class so operators can distinguish coordinator degradation from permanent configuration errors.
* **Renewal:** Decouple heartbeats from the registry mutex. Run the lease supervisor on its own execution path using a long-lived `KeepAlive` stream rather than periodic `KeepAliveOnce` calls. The supervisor must treat an unexpected channel closure or a zero-TTL response as a potential loss of authority—distinguishing those events from intentional context cancellation during shutdown—and immediately halt new work and stale-epoch writes.
* **Registry locking and worker lifetime:** Narrow the registry mutex so it covers only map access, never database calls. Once that critical section shrinks, protect worker lifetimes by acquiring an in-flight handle under the map lock and releasing it when processing finishes:

```

Go
worker, release, err := n.acquireWorker(shardID)
if err != nil {
    return err
}
defer release()
return worker.SyncLedgerWithDB(ctx, n.db)


```

`acquireWorker` must reject new work once shutdown begins, and shard removal must wait for active handles to drain before closing resources. Map protection and worker lifetime are separate invariants; solving one cannot break the other.

* **Ownership transfer:** Enforce a monotonically increasing fencing epoch at the database write boundary. Handovers and ledger writes must serialize against the same authority state or use an atomic compare-and-set protocol. An expired process must fail to commit because PostgreSQL rejects its stale token, not merely because another goroutine sent a stop signal.
* **Replay and ordering:** Guarantee idempotent ledger updates using stable event identities so a crash between database commit and queue acknowledgment doesn’t duplicate financial effects. Wrap inbox records, ledger updates, and payout-outbox instructions inside a single database transaction, while applying provider-specific deduplication and reconciliation to external payout rails. Finally, enforce merchant-level ordering barriers so a quarantined event blocks subsequent events for that merchant until repaired. (Because our message broker varies, this design avoids relying on Kafka-specific offset semantics.)

A refactor is complete only when every changed invariant has a matching test or runtime signal. A new retry helper does not prove bursts are bounded; a separate heartbeat goroutine does not prove it stays schedulable under database load; a fencing column does not prove every write checks it atomically. Proof belongs at the exact boundary where each guarantee must hold.

## 8. Guardrails and the quality baseline

A one-off fix won’t stop the next AI-generated feature from reintroducing the same failure modes. Our engineering workflow must enforce review requirements and capture enough evidence to prove those controls work.

* **Preventive controls:** Classify incoming changes by the invariants they touch: retries, locks, leases, goroutine lifetimes, shutdowns, replay, ordering, or ledger writes. Record feature requirements alongside AI-generation provenance, require a subsystem-aware reviewer to map diffs to invariants, run targeted static checks, and enforce architectural boundaries. Match verification rigor to risk—a formatting tweak doesn’t need a distributed fault test.
* **Verification controls:** Bind automated tests directly to modified invariants. Retry changes require deterministic multi-worker attempt-distribution tests. Renewal changes must prove heartbeats keep running while database calls stall. Fencing changes must verify that PostgreSQL rejects writes from former owners. Shutdown changes must complete within strict deadlines even when in-flight operations hang or ignore cancellation. Acceptance criteria must specify what *must not happen*, not just that the happy path eventually succeeds.
* **Runtime containment:** Roll out changes gradually while monitoring lease acquisition rates and latency, retries by error class, lease TTL margins, ownership transitions, mutex wait times, shard lag, event age, and payout queue depth. Trigger automated rollbacks using thresholds derived from SLOs and real workload metrics—never an AI’s guess.
* **Governance:** Assign human owners to high-consequence decisions. Every static-analysis exception must log its rationale, affected invariant, supporting evidence, owner, and expiration date. Treat `//nolint` directives and security suppressions as production code. Humans remain accountable for residual risk in shared abstractions, public interfaces, cancellation paths, data ownership, and irreversible financial operations.

To make these controls measurable, we compare two snapshots: **Baseline A** (captured before remediation) and **Baseline B** (captured afterward). Both freeze the repository revision, tool versions, rule sets, build modes, module coverage, test suites, and runtime conditions across five layers: static analysis, architecture review, behavioral testing, runtime telemetry, and release governance.

Comparing Baseline A to Baseline B tracks resolved, unresolved, and newly introduced findings by stable ID and severity, alongside test outcomes, retry distributions, acquisition latency, lease margins, lock contention, and recovery duration. Keeping scanner versions, rule sets, and module scopes identical ensures an apples-to-apples measurement.

Never collapse these dimensions into a single vanity score—fewer code clones cannot offset a stale-owner database write. If you track defect density, use a stable denominator such as confirmed findings per 1,000 non-generated lines of Go, and keep legacy issues visible and assigned. Any newly introduced critical finding must block the release unless a named owner approves a time-bound exception, and diff-level scans must be paired with scheduled whole-repository audits.

*Without a frozen Baseline A, completed refactor, and post-change production telemetry, these metrics remain release gates to collect rather than claims of completed performance gains.*

Ultimately, a recovery feature must fail acceptance if it proves only that a single worker eventually regains its shard. It must prove that fleet-wide disturbances don’t trigger retry storms, database latency doesn’t starve renewals, and former owners cannot commit after handover.

## 9. What we learned

Look back at that original recovery loop. It attempts acquisition, exits on success, and respects context cancellation. Every line looks sensible, yet none guarantees the service can recover safely from a shared disturbance.

The outage showed why retry schedules matter far beyond the single worker executing them. Our ownership review showed why lease renewal cannot wait behind unrelated database I/O. Fencing proved why a process that loses its lease must also lose its ability to write to storage. Replay and ordering controls demonstrated that resuming work is unsafe unless financial side effects remain idempotent and properly sequenced.

> “AI assistance made it fast to write the recovery feature, but it couldn’t make a local function contract production-ready.”

These are system-level guarantees, and they require layered evidence: static checks for risky patterns, architectural review for system boundaries, deterministic fault tests for concurrency, runtime telemetry for production behavior, and release records naming the human owner accountable for residual risk.

AI assistance made it fast to write the recovery feature, but it couldn’t make a local function contract production-ready. Engineering teams must account for how generated code affects neighboring workers, coordination services, and databases when ownership becomes contested.

The production standard isn’t “does this worker try again?” It is whether the service can restore ownership without amplifying the failure—and whether the database guarantees that only the current owner can commit. A local loop can answer the first question; only system-level evidence can answer the second.

The post [A few lines of Go made a payment outage worse. The clue was in the timing.](https://thenewstack.io/ai-go-payment-outage/) appeared first on [The New Stack](https://thenewstack.io).