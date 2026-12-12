# Systems Architecture — complete pattern recall bank

This bank preserves all 50 canonical recall questions from the supplied *Systems Architecture Practice Companion*, pp. 33–35. Answer checks follow the entire question set. Use it for mixed retrieval after the corresponding lessons; it is not 50 additional lessons and reading the key is not an independent successful attempt.

For each answer, name the invariant, authoritative facts, enforcing boundary, failure/recovery path and accepted trade-off. Allow 30–90 seconds before drawing a trace. Mark read, explained, applied and recalled-later separately. Retest a missed boundary in a different domain after a delay.

## Prompts — keep the answer section covered

### Q01 · What state must survive when a WebSocket gateway disappears?

Pattern 01: Real-time Updates · Primary lesson 6.1 · Companion prompt p. 33.

### Q02 · When is platform push sufficient, and why is it not the source of truth?

Pattern 01: Real-time Updates · Primary lesson 6.1 · Companion prompt p. 33.

### Q03 · How does a restarted worker know which recipients remain?

Pattern 02: Fan-out and Broadcast · Primary lesson 6.2 · Companion prompt p. 33.

### Q04 · Would recipients added after publication receive the event?

Pattern 02: Fan-out and Broadcast · Primary lesson 6.2 · Companion prompt p. 33.

### Q05 · Why is a client timestamp insufficient for conflict resolution?

Pattern 03: Offline Sync and Conflict Resolution · Primary lesson 6.3 · Companion prompt p. 33.

### Q06 · What must be atomic on the client when applying a change batch?

Pattern 03: Offline Sync and Conflict Resolution · Primary lesson 6.3 · Companion prompt p. 33.

### Q07 · What is the difference between compensation and rollback?

Pattern 04: Multi-step Processes · Primary lesson 4.6 · Companion prompt p. 33.

### Q08 · How do you handle a downstream call whose outcome is unknown?

Pattern 04: Multi-step Processes · Primary lesson 4.6 · Companion prompt p. 33.

### Q09 · Why do leases alone not prevent a paused old worker from writing?

Pattern 05: Long-running Tasks · Primary lesson 4.7 · Companion prompt p. 33.

### Q10 · What determines checkpoint frequency?

Pattern 05: Long-running Tasks · Primary lesson 4.7 · Companion prompt p. 33.

### Q11 · What is the identity of one recurring execution?

Pattern 06: Scheduling and Delayed Execution · Primary lesson 4.8 · Companion prompt p. 33.

### Q12 · Why should the scheduler enqueue work instead of executing it directly?

Pattern 06: Scheduling and Delayed Execution · Primary lesson 4.8 · Companion prompt p. 33.

### Q13 · How do you calculate the minimum cache hit rate required?

Pattern 07: Scaling Reads · Primary lesson 5.6 · Companion prompt p. 34.

### Q14 · Which reads must bypass replicas?

Pattern 07: Scaling Reads · Primary lesson 5.6 · Companion prompt p. 34.

### Q15 · Why does read replication not solve write throughput?

Pattern 08: Scaling Writes · Primary lesson 2.4 · Companion prompt p. 34.

### Q16 · How does an old shard owner know it must reject writes after cutover?

Pattern 08: Scaling Writes · Primary lesson 2.4 · Companion prompt p. 34.

### Q17 · Which operations can be merged from sub-shards?

Pattern 09: Hot Keys and Skew · Primary lesson 5.7 · Companion prompt p. 34.

### Q18 · What is the max-to-average partition load you would monitor?

Pattern 09: Hot Keys and Skew · Primary lesson 5.7 · Companion prompt p. 34.

### Q19 · Why is oldest-message age often more useful than queue depth?

Pattern 10: Bursts, Overload and Backpressure · Primary lesson 5.8 · Companion prompt p. 34.

### Q20 · How can autoscaling make overload worse?

Pattern 10: Bursts, Overload and Backpressure · Primary lesson 5.8 · Companion prompt p. 34.

### Q21 · What is the maximum overshoot if three regions each hold a lease?

Pattern 11: Rate Limits, Quotas and Fairness · Primary lesson 5.9 · Companion prompt p. 34.

### Q22 · Why is a concurrency limit different from requests per second?

Pattern 11: Rate Limits, Quotas and Fairness · Primary lesson 5.9 · Companion prompt p. 34.

### Q23 · What exactly makes an upload acknowledged and durable?

Pattern 12: Handling Large Blobs · Primary lesson 2.5 · Companion prompt p. 34.

### Q24 · Why should the metadata database not store the object URL as the only source of truth?

Pattern 12: Handling Large Blobs · Primary lesson 2.5 · Companion prompt p. 34.

### Q25 · How can you prove a document version is indexed?

Pattern 13: Search, Indexing and Ranking · Primary lesson 6.4 · Companion prompt p. 34.

### Q26 · How do you change tokenisation without downtime?

Pattern 13: Search, Indexing and Ranking · Primary lesson 6.4 · Companion prompt p. 34.

### Q27 · What changes when you use event time instead of processing time?

Pattern 14: Streaming, Aggregation and Time Windows · Primary lesson 6.5 · Companion prompt p. 34.

### Q28 · How can a Top K system avoid one global hot key?

Pattern 14: Streaming, Aggregation and Time Windows · Primary lesson 6.5 · Companion prompt p. 34.

### Q29 · Why must the sort key include a unique tiebreaker?

Pattern 15: Large Collections, Feeds and Pagination · Primary lesson 6.2 · Companion prompt p. 34.

### Q30 · When would a snapshot cursor be worth the extra cost?

Pattern 15: Large Collections, Feeds and Pagination · Primary lesson 6.2 · Companion prompt p. 34.

### Q31 · What data must remain after raw events expire?

Pattern 16: Data Lifecycle, Retention and Tiering · Primary lesson 6.6 · Companion prompt p. 34.

### Q32 · How do you prove a user deletion reached all derived copies?

Pattern 16: Data Lifecycle, Retention and Tiering · Primary lesson 6.6 · Companion prompt p. 34.

### Q33 · When does optimistic concurrency become the wrong choice?

Pattern 17: Dealing with Contention · Primary lesson 3.3 · Companion prompt p. 35.

### Q34 · Why should a lock not be held while calling an external payment service?

Pattern 17: Dealing with Contention · Primary lesson 3.3 · Companion prompt p. 35.

### Q35 · Why must the idempotency record and business operation be created atomically?

Pattern 18: Retries, Duplicates and Idempotency · Primary lesson 4.1 · Companion prompt p. 35.

### Q36 · What happens if the same key is sent with a different request body?

Pattern 18: Retries, Duplicates and Idempotency · Primary lesson 4.1 · Companion prompt p. 35.

### Q37 · What is the smallest ordering scope the product really needs?

Pattern 19: Ordering and Delivery Semantics · Primary lesson 4.4 · Companion prompt p. 35.

### Q38 · What goes wrong if a consumer commits its offset before the database write?

Pattern 19: Ordering and Delivery Semantics · Primary lesson 4.4 · Companion prompt p. 35.

### Q39 · Why is a lease without fencing insufficient?

Pattern 20: Distributed Coordination and Ownership · Primary lesson 3.7 · Companion prompt p. 35.

### Q40 · What can a minority partition safely do?

Pattern 20: Distributed Coordination and Ownership · Primary lesson 3.7 · Companion prompt p. 35.

### Q41 · How would you provide read-your-writes without sending every read to the leader forever?

Pattern 21: Consistency Across Copies · Primary lesson 3.4 · Companion prompt p. 35.

### Q42 · What makes a derived store rebuildable?

Pattern 21: Consistency Across Copies · Primary lesson 3.4 · Companion prompt p. 35.

### Q43 · Who may write during a region-to-region network partition?

Pattern 22: Multi-region and Global Traffic · Primary lesson 7.3 · Companion prompt p. 35.

### Q44 · What exact user data can be lost under your replication choice?

Pattern 22: Multi-region and Global Traffic · Primary lesson 7.3 · Companion prompt p. 35.

### Q45 · Which dependency failures may fail open?

Pattern 23: Dependency Failure and Graceful Degradation · Primary lesson 7.2 · Companion prompt p. 35.

### Q46 · Why can retries at every service layer be dangerous?

Pattern 23: Dependency Failure and Graceful Degradation · Primary lesson 7.2 · Companion prompt p. 35.

### Q47 · How do you replay one tenant without affecting everyone else?

Pattern 24: Recovery, Replay and Reconciliation · Primary lesson 7.6 · Companion prompt p. 35.

### Q48 · What prevents reconciliation from overwriting a newer target record?

Pattern 24: Recovery, Replay and Reconciliation · Primary lesson 7.6 · Companion prompt p. 35.

### Q49 · What percentage of tenants can one cell failure affect?

Pattern 25: Multi-tenancy and Blast-radius Isolation · Primary lesson 7.5 · Companion prompt p. 35.

### Q50 · How do you prevent a global control-plane outage from taking down all cells?

Pattern 25: Multi-tenancy and Blast-radius Isolation · Primary lesson 7.5 · Companion prompt p. 35.

## Stop before the answer checks

Commit to a prediction before continuing. A plausible answer with no durable fact or enforcement step is incomplete. A repeated question in a module workbook and in this bank counts as repeated practice, not two separate demonstrations of mastery.

## Model checks — compare after attempting

### Q01 model · What state must survive when a WebSocket gateway disappears?

The committed change, its scoped sequence/history position and the client’s durable applied cursor must survive; connection-to-gateway registrations may be rebuilt. Reconnect through any eligible gateway and request history after that cursor. If retention no longer covers it, return a deliberate gap response and a snapshot/resume protocol rather than silently skipping the missing interval.

*Adapted from companion answer p. 49; use the named lesson for the full worked mechanism.*

### Q02 model · When is platform push sufficient, and why is it not the source of truth?

Platform push can be sufficient as a wake-up hint when exact timing and delivery order are not required. It can be delayed, duplicated, collapsed or dropped. The application fetches authorised authoritative state and uses durable history/cursors if the product promises recovery. A provider accepting the push is not evidence of device display.

*Adapted from companion answer p. 49; use the named lesson for the full worked mechanism.*

### Q03 model · How does a restarted worker know which recipients remain?

Resume from a durable checkpoint in a defined audience enumeration. Commit the corresponding recipient jobs before advancing it; repeated pages must be safe through a unique job identity such as event, recipient and channel. Preserve the chosen audience snapshot or membership rule so a restart does not accidentally enumerate a different population.

*Adapted from companion answer p. 49; use the named lesson for the full worked mechanism.*

### Q04 model · Would recipients added after publication receive the event?

That is a product decision, not a technical one. If the audience must be fixed, take a snapshot of it at publication. If current members should receive it, look the audience up at delivery time. Either way, record which rule was used.

*Adapted from companion answer p. 49; use the named lesson for the full worked mechanism.*

### Q05 model · Why is a client timestamp insufficient for conflict resolution?

A later device timestamp neither proves a trustworthy clock nor proves that the edit observed another edit. Carry a base version to identify the state edited; use a protocol with causal information, such as a version vector, where concurrency must be distinguished. A server sequence orders accepted operations but does not by itself reconstruct what an offline author had seen. Select conflict/merge semantics from the data type.

*Adapted from companion answer p. 49; use the named lesson for the full worked mechanism.*

### Q06 model · What must be atomic on the client when applying a change batch?

Commit the received local state changes and the durable cursor together. Advancing the cursor first can permanently skip unapplied changes. Applying changes first and crashing before cursor persistence causes replay; if the platform cannot make the pair atomic, the alternative must explicitly make replay safe and prevent premature progress. Treat a cursor as received-history progress, not an edit’s base version.

*Adapted from companion answer p. 49; use the named lesson for the full worked mechanism.*

### Q07 model · What is the difference between compensation and rollback?

Rollback restores uncommitted state inside one transaction. Compensation is a new business action after earlier local transactions already committed; it may be imperfect, delayed, or externally visible.

*Adapted from companion answer p. 49; use the named lesson for the full worked mechanism.*

### Q08 model · How do you handle a downstream call whose outcome is unknown?

Persist the attempt, stable operation reference and UNKNOWN outcome. Recover using a provider-supported same-identity retry within its actual scope/lifetime, an authoritative lookup, or reconciliation. A timeout is not evidence of failure; a lagging “not found” result may also be inconclusive. Without cooperation, the design must expose a deliberate duplicate/loss/pending policy instead of claiming exactly-once external effects.

*Adapted from companion answer p. 50; use the named lesson for the full worked mechanism.*

### Q09 model · Why do leases alone not prevent a paused old worker from writing?

The old worker may pause through expiry and resume without observing reassignment. A resource-side atomic authority check rejects stale publication after the new generation is durably installed. Merely issuing a larger token elsewhere is insufficient. Stage attempt-specific output and conditionally publish the current result; computation and uploads may still repeat.

*Adapted from companion answer p. 50; use the named lesson for the full worked mechanism.*

### Q10 model · What determines checkpoint frequency?

Weigh the cost of each checkpoint against how much work you can afford to redo after a crash. Checkpoint only at points where repeating the work is safe; checkpoint more often in expensive stages, and less often when the state is large or cheap to recompute.

*Adapted from companion answer p. 50; use the named lesson for the full worked mechanism.*

### Q11 model · What is the identity of one recurring execution?

A deterministic occurrence ID such as schedule_id  + scheduled_for  instant (normalised with timezone rules). It remains stable across scheduler retries and failover.

*Adapted from companion answer p. 50; use the named lesson for the full worked mechanism.*

### Q12 model · Why should the scheduler enqueue work instead of executing it directly?

Finding due work and doing the work fail and scale differently. With a queue between them, scheduler leases stay short, slow jobs don’t delay other timers, and retries and backpressure are handled where the work runs.

*Adapted from companion answer p. 50; use the named lesson for the full worked mechanism.*

### Q13 model · How do you calculate the minimum cache hit rate required?

For a stated all-cache-eligible read stream, required hit ratio is at least 1 minus safe origin rate divided by peak eligible read rate. At 100k reads/s and 10k safe origin reads/s, the ideal boundary is 90%. Reserve capacity for uncached writes and other origin work before applying the formula, keep operation costs compatible, and target headroom beyond equality. The aggregate calculation does not protect one hot key, a cold cache or a miss stampede; those need separate admission and fill controls.

*Adapted from companion answer p. 50; use the named lesson for the full worked mechanism.*

### Q14 model · Which reads must bypass replicas?

Any read whose required visibility or current-authority condition a candidate replica cannot prove must wait, reroute or fail explicitly. For read-your-writes, a scoped commit token and applied-through proof can make a replica sufficient. General linearizability needs the protocol’s current-authority proof as well. Reads deciding a strict invariant normally belong in the authoritative transaction. “Leader” and “replica” names alone prove no guarantee.

*Adapted from companion answer p. 50; use the named lesson for the full worked mechanism.*

### Q15 model · Why does read replication not solve write throughput?

The leader still validates, persists, and replicates every write. Followers remove read work but do not remove leader write coordination or log bandwidth.

*Adapted from companion answer p. 50; use the named lesson for the full worked mechanism.*

### Q16 model · How does an old shard owner know it must reject writes after cutover?

An old process may never observe the routing update. Install a durable exclusion/ownership transition at the boundary where it could commit, and require an atomic current-epoch guard on protected writes. The new owner must also have complete accepted history. Updating routing or issuing a new token without installing the guard cannot stop stale requests already in flight.

*Adapted from companion answer p. 50; use the named lesson for the full worked mechanism.*

### Q17 model · Which operations can be merged from sub-shards?

A merge must preserve the operation’s semantics and identity. Counts, sums and set unions can be combined when the partitioning, duplicate policy and merge operation make that valid. Strict sequential debits or a shared unique allocation need their invariant enforced. Partial Top K lists alone are generally insufficient: shard A has A=10,X=6; shard B has B=10,X=6. Both local top-1 lists omit X, but globally X=12 is the winner. Merge sufficient counts/candidates or a proven summary with a stated accuracy bound.

*Adapted from companion answer p. 50; use the named lesson for the full worked mechanism.*

### Q18 model · What is the max-to-average partition load you would monitor?

Monitor both maximum-to-average skew and the hottest owner’s absolute rate, queue age and saturation against measured safe capacity. There is no universal safe ratio. The source’s approximate 2–3 investigation cue is illustrative; a balanced fleet can still be overloaded, and a high ratio can be harmless at low absolute demand. Define headroom for the failure/recovery workload as well as normal traffic.

*Adapted from companion answer p. 51; use the named lesson for the full worked mechanism.*

### Q19 model · Why is oldest-message age often more useful than queue depth?

Depth depends on job size and partition count. Oldest age directly shows user freshness delay and whether the backlog is draining fast enough to meet the SLO.

*Adapted from companion answer p. 51; use the named lesson for the full worked mechanism.*

### Q20 model · How can autoscaling make overload worse?

More workers can overwhelm the database/provider, increase lock contention, or amplify retries. Scale only within downstream concurrency and rate budgets.

*Adapted from companion answer p. 51; use the named lesson for the full worked mechanism.*

### Q21 model · What is the maximum overshoot if three regions each hold a lease?

The bound depends on the allocation protocol. For an approximate reporting policy with exactly three outstanding local grants of 100 tokens, delayed enforcement can expose up to 300 unreported tokens, plus any permitted in-flight work outside those grants. Repeated untracked grants or unbounded reporting delay invalidate that bound. If all 300 rights were already atomically reserved from a strict global budget, consuming them is not overspend of that budget; reclaiming/reissuing rights must prove a stale holder can no longer spend them.

*Adapted from companion answer p. 51; use the named lesson for the full worked mechanism.*

### Q22 model · Why is a concurrency limit different from requests per second?

A requests-per-second limit caps how fast work arrives. A concurrency limit caps how much work runs at once, so it still protects you when requests get slower. Ten slow requests can use more capacity than a hundred fast ones.

*Adapted from companion answer p. 51; use the named lesson for the full worked mechanism.*

### Q23 model · What exactly makes an upload acknowledged and durable?

State which acknowledgement is meant. Transfer completion means the intended immutable object/version and required parts passed the stated size/integrity checks. Product publication additionally commits an authorised metadata version, identity and any required publication intent. A durability promise also requires the object and metadata persistence, replication and recovery protocols to cover the named failures. Verified bytes plus an unspecified local transaction do not by themselves prove one-zone survival. Cleanup must be excluded from deleting a committed version.

*Adapted from companion answer p. 51; use the named lesson for the full worked mechanism.*

### Q24 model · Why should the metadata database not store the object URL as the only source of truth?

URLs may expire, change host, or encode access credentials. Store a stable object key/version and generate authorised URLs at access time.

*Adapted from companion answer p. 51; use the named lesson for the full worked mechanism.*

### Q25 model · How can you prove a document version is indexed?

Store source identity and version with the indexed document and compare the actual record against the authoritative expected version. A global consumer watermark does not prove that this document was indexed successfully. A later legitimate version or deletion needs its own expected-state rule. Freshness and reconciliation can detect gaps; current authoritative permission checks must still protect titles, snippets and results.

*Adapted from companion answer p. 51; use the named lesson for the full worked mechanism.*

### Q26 model · How do you change tokenisation without downtime?

Build a separate index from a consistent snapshot linked to a retained source-log position. Replay every subsequent committed change with version-aware writes, catch up, validate query results and permission handling, then switch the read alias atomically under the serving contract. Keep the old index until rollback is safe; it must also receive or replay intervening writes before it can serve current state. Concurrent old/new workers cannot overwrite newer versions.

*Adapted from companion answer p. 51; use the named lesson for the full worked mechanism.*

### Q27 model · What changes when you use event time instead of processing time?

Event-time windows assign events by when they occurred; processing-time windows use when the processor sees them. Out-of-order input therefore needs a watermark assumption and an explicit lateness, correction or rejection policy. A watermark is progress under a model, not proof that no older event will ever arrive. State what “final” means for your retained state and downstream consumers, and how duplicate events are counted.

*Adapted from companion answer p. 51; use the named lesson for the full worked mechanism.*

### Q28 model · How can a Top K system avoid one global hot key?

Distribute counting by item/key and window, then combine sufficient candidate evidence or use a proven mergeable summary with an explicit error bound. Arbitrary local top-K truncation can drop the global winner: A=10,X=6 on one shard and B=10,X=6 on another omit X from both local top-1 lists even though X totals 12. A hierarchical merge reduces the aggregation bottleneck only when its information is sufficient for the promised accuracy; exact ranking may require more counts or a second candidate query.

*Adapted from companion answer p. 51; use the named lesson for the full worked mechanism.*

### Q29 model · Why must the sort key include a unique tiebreaker?

Many rows can share the same timestamp/score. Without a unique second key, the next-page boundary is ambiguous and causes duplicates or omissions.

*Adapted from companion answer p. 52; use the named lesson for the full worked mechanism.*

### Q30 model · When would a snapshot cursor be worth the extra cost?

When users require a stable historical view across pages despite concurrent updates, such as financial statements or export. Casual feeds usually prefer fresh cursor pagination.

*Adapted from companion answer p. 52; use the named lesson for the full worked mechanism.*

### Q31 model · What data must remain after raw events expire?

Retain whatever the stated product, audit and recovery contracts still require: aggregates with provenance, relevant source versions, unresolved-operation evidence, deduplication identities, tombstones and deletion records can have distinct lifetimes. Do not infer any of these from raw-payload retention. If a promised replay or offline cursor outlives the retained history, provide a snapshot/reset path or change that promise explicitly.

*Adapted from companion answer p. 52; use the named lesson for the full worked mechanism.*

### Q32 model · How do you prove a user deletion reached all derived copies?

Use a durable deletion workflow listing the relevant primary, replica, search, cache, analytics and object paths. Each destination records versioned deletion evidence; retries preserve identity, and reconciliation detects missed work. Include backups and restore procedures in the policy so old data cannot be silently resurrected. Keep minimal permitted evidence of completion without retaining the deleted personal payload. A success from the primary store alone is not proof across copies.

*Adapted from companion answer p. 52; use the named lesson for the full worked mechanism.*

### Q33 model · When does optimistic concurrency become the wrong choice?

When conflicts are common enough that retries waste capacity or user latency becomes unpredictable. Then serialize by key, use short locks/constraints, or apply admission control.

*Adapted from companion answer p. 52; use the named lesson for the full worked mechanism.*

### Q34 model · Why should a lock not be held while calling an external payment service?

A slow or uncertain external call can hold database locks and connections far longer than the intended critical section, causing waiting, deadlocks and resource exhaustion. A timeout bounds the local wait but does not prove the remote action failed or stopped. Commit local state and recoverable intent, release the transaction, then call the provider under an explicit idempotency/lookup/UNKNOWN protocol. Retrying a database transaction must not blindly repeat the external effect.

*Adapted from companion answer p. 52; use the named lesson for the full worked mechanism.*

### Q35 model · Why must the idempotency record and business operation be created atomically?

The identity binding and local business effect must share one supported transaction, and a unique or conditional tenant-scoped key must arbitrate concurrent claims. A transaction around a non-enforcing check-then-write is not enough under every isolation level. If the effect commits without the binding, a retry can repeat it; if the binding commits without the effect, a retry may incorrectly skip it. Persist the result meaning and request hash as part of the recovery contract.

*Adapted from companion answer p. 52; use the named lesson for the full worked mechanism.*

### Q36 model · What happens if the same key is sent with a different request body?

After authentication and tenant/resource authorisation, compare the canonical request meaning against the hash bound to that scoped key. Reject incompatible reuse with the documented conflict/validation outcome; do not silently return the old result or create a new operation. Define canonicalisation so irrelevant encoding differences do not create false conflicts and omitted business fields cannot hide a different request.

*Adapted from companion answer p. 52; use the named lesson for the full worked mechanism.*

### Q37 model · What is the smallest ordering scope the product really needs?

Usually per conversation, account, user, job, or entity—not global. Choose the narrowest scope that preserves the business state machine and partition by it.

*Adapted from companion answer p. 52; use the named lesson for the full worked mechanism.*

### Q38 model · What goes wrong if a consumer commits its offset before the database write?

A crash between the two moves the stream past an event that never reached the database: silent data loss. Commit the offset after the (idempotent) database write, or store both together.

*Adapted from companion answer p. 52; use the named lesson for the full worked mechanism.*

### Q39 model · Why is a lease without fencing insufficient?

Lease expiry cannot stop a paused or partitioned former owner. The protected resource must atomically compare authority and mutation, persist its authority state, and reject obsolete generations after a new one is installed. If revocation must take effect before installation, a stronger current-authority protocol is required. A separate provider that does not validate the token remains outside that fence.

*Adapted from companion answer p. 52; use the named lesson for the full worked mechanism.*

### Q40 model · What can a minority partition safely do?

Within a fixed majority-backed group, a minority cannot form a valid new majority leader or commit conflicting authoritative mutations. It may serve explicitly permitted stale/read-only operations under a separate contract; ordinary local reads do not establish linearizability. Unreachable voters stay in the configured denominator. Do not generalise this answer to a different protocol, separately owned resource or safely preallocated disjoint rights without naming those assumptions.

*Adapted from companion answer p. 53; use the named lesson for the full worked mechanism.*

### Q41 model · How would you provide read-your-writes without sending every read to the leader forever?

Return a scoped commit token and require the serving copy to have applied the relevant dependency before responding. Wait within the deadline, route to a valid authority, or return an honest unavailable/pending result. Sticky routing or waiting a fixed number of seconds is not proof that arbitrary replicas caught up. Preserve the session’s relevant dependency and monotonic-read requirements as routing changes; a stronger linearizable read additionally needs current authority.

*Adapted from companion answer p. 53; use the named lesson for the full worked mechanism.*

### Q42 model · What makes a derived store rebuildable?

A complete source of truth or retained log; a transformation that gives the same output every time; handling for schema versions; a checkpointed backfill; and a safe way to cut over and reconcile.

*Adapted from companion answer p. 53; use the named lesson for the full worked mechanism.*

### Q43 model · Who may write during a region-to-region network partition?

Only the actor whose authority remains valid under the declared quorum/ownership protocol may perform protected writes, and promotion must also preserve the promised accepted history. The disconnected side stops those operations when it cannot establish the proof. Multi-writer operation is a different contract requiring safe partitioned ownership or conflict/invariant handling; rerouting traffic alone does not create either. Read-only degradation may have a weaker, explicitly allowed guarantee.

*Adapted from companion answer p. 53; use the named lesson for the full worked mechanism.*

### Q44 model · What exact user data can be lost under your replication choice?

Name the acknowledged prefix covered by the chosen replication and recovery protocol. With asynchronous replication, forced promotion can omit acknowledged writes after the target’s durable frontier; quantify that exposure from evidence and compare it with the agreed RPO. Synchronous coordination protects the stated failures only when commit, placement and recovery rules hold, and may increase latency or refuse writes during a partition. An RPO objective is not proof of the actual recovered data.

*Adapted from companion answer p. 53; use the named lesson for the full worked mechanism.*

### Q45 model · Which dependency failures may fail open?

Fail open only when the fallback preserves the operation’s security, correctness and product contract. Omitting optional recommendations can be safe. Treating an unavailable permission or strict reservation check as approval violates its invariant. Some systems use previously verified bounded-validity evidence; that is an explicit policy with revocation and expiry limits, not a blanket claim that every cached decision is safe.

*Adapted from companion answer p. 53; use the named lesson for the full worked mechanism.*

### Q46 model · Why can retries at every service layer be dangerous?

Retries multiply geometrically, consume the remaining deadline, and add load to the failing dependency. Use one bounded retry policy with jitter and a shared budget.

*Adapted from companion answer p. 53; use the named lesson for the full worked mechanism.*

### Q47 model · How do you replay one tenant without affecting everyone else?

Specify tenant, key and time scope; preview intended mutations; use duplicate-safe/version-aware effects and separate bounded repair capacity. Checkpoint progress, audit results and pause when live-service objectives degrade. Preserve original effect identities and respect retention/provider horizons. A filter alone does not isolate shared database, broker or provider capacity.

*Adapted from companion answer p. 53; use the named lesson for the full worked mechanism.*

### Q48 model · What prevents reconciliation from overwriting a newer target record?

Use a conditional mutation against the authoritative source version and the target’s current version/epoch, with the comparison and change atomic. A repair prepared from v7 must not overwrite v8 that arrives before the repair commits. Deletion/tombstone versions participate too. A target that is newer or on an incompatible history needs investigation or a defined conflict rule rather than a blind overwrite.

*Adapted from companion answer p. 53; use the named lesson for the full worked mechanism.*

### Q49 model · What percentage of tenants can one cell failure affect?

For an even illustrative placement of 100,000 tenants across 20 independent cells, one cell contains 5,000 tenants, or 5%. Actual exposure follows placement, large-tenant isolation and shared dependencies; equal tenant counts do not imply equal request volume or business impact. A globally shared dependency can defeat the cell boundary. State and measure the particular blast-radius target.

*Adapted from companion answer p. 53; use the named lesson for the full worked mechanism.*

### Q50 model · How do you prevent a global control-plane outage from taking down all cells?

Cells serve from locally available, versioned routing/configuration with a defined validity and failure policy; ordinary requests avoid a synchronous dependency on the global control plane. Configuration changes and unsafe reassignment stop when authority cannot be established. Cached operation must still honour expiry, tenant permissions and revocation requirements. Test the control-plane outage and its recovery, including stale configurations and conflicting ownership.

*Adapted from companion answer p. 54; use the named lesson for the full worked mechanism.*

## Corrections and source boundaries

The source’s shorthand is made conditional here. Q14/Q41 distinguish token-aware reads from current-authority reads and reject a fixed stickiness delay as a general proof. Q17/Q28 include a counterexample to blindly merging local Top K lists. Q21 distinguishes approximate delayed reporting from strictly pre-reserved rights. Q23 states object and metadata durability assumptions. Q27 treats finality as a policy, not a promise that no late input exists. Q09/Q16/Q39 require installation and atomic enforcement of a fence. These qualifications preserve the handbook’s engineering invariants rather than widening a guarantee.

Sources: *Systems Architecture Practice Companion*, first edition, pp. 33–35 and 49–54; SHA-256 `5761b170e94f25c0336b64439bc069757ac9584708d2e70a662a20d47e95ffed`. Pattern definitions: *Systems Architecture Handbook*, pp. 96–173. Primary protocol and implementation references are linked in the corresponding module lessons.
