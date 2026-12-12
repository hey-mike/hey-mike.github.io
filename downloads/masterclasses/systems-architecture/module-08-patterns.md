# Systems Architecture — 25-pattern recognition reference

Use this reference to choose which mechanism deserves a deep dive. It preserves the handbook's 25 canonical pattern identities and maps each to its teaching location and original companion recall-question IDs. The complete recall bank contains the original Q01–Q50 prompts and separate adapted answer checks; the short prompts in this recognition reference are additional condensed practice. A pattern is a response to a particular pressure. Naming it does not prove that its assumptions hold.

For each entry, recognise the pressure, state the invariant, trace the mechanism, break one step, recover, and defend the accepted cost. The full lessons and module workbooks contain worked traces and answers. The questions below are prompts to attempt before returning to those answers; they are not extra prerequisites to memorise.

Source: *Systems Architecture Handbook* (H), first edition, pp. 92–173, and *Systems Architecture Practice Companion* (C), pp. 33–35 and 49–54. Page references use PDF page numbers. Recognition notes are adapted for this course; illustrative designs are choices to defend, not mandatory components.

## 01 · Real-time Updates

**Learn:** 6.1 · **Source:** H pp. 96–99 · **Recall:** C Q01–Q02.

**Recognise:** A user needs changes quickly, but connections may disappear or move to another gateway. **Protect:** A reconnecting authorised client can recover the required history without treating a transient connection as the record of truth.

**Mechanism:** Commit the change and durable sequence first; deliver a hint or event over polling, server-sent events or WebSocket. The client resumes from a scoped cursor. If retained history no longer covers it, return a deliberate gap response and rebuild a snapshot with a safe history boundary.

**Alternative and cost:** Polling is simpler when the freshness target permits it; persistent connections reduce repeated polling but consume connection capacity and require slow-client handling. A transport choice alone buys no replay guarantee.

**Failure and repair:** Kill a gateway after commit but before delivery; another gateway resumes from durable progress. Bound per-client buffers and disconnect slow clients with a resumable protocol. **Operate:** Observe delivery age, reconnect rate, cursor gaps and slow-client backlog.

**Recall:** What survives a gateway crash? Why is a mobile push notification only a hint rather than proof of current state?

## 02 · Fan-out and Broadcast

**Learn:** 6.2 · **Source:** H pp. 100–102 · **Recall:** C Q03–Q04.

**Recognise:** One event creates many recipient or channel jobs. **Protect:** Every recipient selected by the declared audience rule has a recoverable, identifiable job; replay does not create a new logical delivery.

**Mechanism:** Choose membership at event time or delivery time explicitly. Record the event and audience version or enumeration boundary. Derive job identity from event, recipient and channel; checkpoint enumeration only after the corresponding jobs are durable.

**Alternative and cost:** Push precomputes read work but amplifies writes and celebrity bursts. Pull computes at read time with more read work. Hybrid fan-out needs an explicit rule for combining both paths without duplicates.

**Failure and repair:** Restart enumeration after a page was written but progress was lost; uniqueness makes the repeated page safe. Recheck current permissions when required even if membership was captured earlier. **Operate:** Measure recipients per event, oldest unfinished audience page and useful job creation rate.

**Recall:** What identifies one recipient's logical job? What happens when group membership changes while enumeration runs?

## 03 · Offline Sync and Conflict Resolution

**Learn:** 6.3 · **Source:** H pp. 103–105 · **Recall:** C Q05–Q06.

**Recognise:** Devices mutate shared data while disconnected. **Protect:** Retries do not repeat one mutation, and concurrent intent is resolved by a stated rule rather than silently mistaken for a sequential edit.

**Mechanism:** Give each mutation a stable ID and base version. The server validates, applies or records a conflict, and preserves a durable result for replay. A sync cursor tracks received history, not the version against which an edit was made. Apply a received batch and its progress atomically on the client.

**Alternative and cost:** Last-write-wins is cheap but discards intent; conflict copies preserve it for a person; a suitable CRDT or operational transformation needs domain-specific merge semantics. Convergence alone does not enforce a quota or reservation invariant.

**Failure and repair:** Crash between applying a remote change and saving a cursor; replay must be harmless or the two updates must share a transaction. Expired history requires snapshot recovery. **Operate:** Track conflicts, replay gaps, mutation age and rejected base versions.

**Recall:** Why are mutation ID, base version and cursor different? Which merge rule preserves the particular user's intent?

## 04 · Multi-step Processes

**Learn:** 4.6 · **Source:** H pp. 106–108 · **Recall:** C Q07–Q08.

**Recognise:** A business operation crosses independently committed services. **Protect:** Every completed or uncertain step remains discoverable, and the workflow reaches a stated success, compensation or repair outcome.

**Mechanism:** Persist workflow state and each step's identity before dispatch. Record known results, retry safely and resolve unknown outcomes before choosing compensation. An orchestrator centralises decisions; choreography distributes reactions but still needs a recoverable business state model.

**Alternative and cost:** A local transaction is simpler when all required state can share it. Two-phase commit buys atomic commit across compatible participants with availability and blocking costs. A saga exposes intermediate states and compensations to the business.

**Failure and repair:** Payment may succeed while its reply is lost; cancelling an order does not prove a refund happened. Record and reconcile the compensation as another operation. **Operate:** Monitor age by workflow state, unknown steps and failed compensations.

**Recall:** Why is compensation different from rollback? What evidence permits the next step after an uncertain payment?

## 05 · Long-running Tasks

**Learn:** 4.7 · **Source:** H pp. 109–111 · **Recall:** C Q09–Q10.

**Recognise:** Work outlives a request or worker process. **Protect:** Progress and publication survive a restart, while a stale worker cannot replace the current result.

**Mechanism:** Persist a job, claim it with a generation, checkpoint completed work and stage output under an attempt-specific identity. The authoritative publication operation atomically checks the installed generation and job state. Cancellation competes through that same state boundary.

**Alternative and cost:** Restarting from the beginning is simpler for cheap jobs; frequent checkpoints reduce repeated work but consume storage and coordination. A lease improves reassignment; it does not independently fence result publication.

**Failure and repair:** Pause worker A, reassign to B, then resume A. Reject A's publication after the new generation is installed; reclaim only output that cannot still become authoritative. **Operate:** Track oldest runnable job, checkpoint age, reassignments and orphan bytes.

**Recall:** Which operation must check the fencing token? How do checkpoint frequency and repeated work trade off?

## 06 · Scheduling and Delayed Execution

**Learn:** 4.8 · **Source:** H pp. 112–114 · **Recall:** C Q11–Q12.

**Recognise:** Work becomes eligible at a future time or recurs. **Protect:** Advancing a schedule cannot silently lose the corresponding occurrence, and repeated dispatch keeps the same occurrence identity.

**Mechanism:** Use a due-time index or time buckets, a deterministic occurrence ID, and an atomic boundary between recording dispatch intent and advancing the schedule. Define timezone, daylight-saving and missed-run rules. Execution claims and effect safety remain separate from discovering due work.

**Alternative and cost:** Coarse periodic scans are simple when lateness tolerates them; finer buckets reduce scanning at greater coordination cost. Catching up every missed run may overwhelm the service; skipping or coalescing changes the product promise.

**Failure and repair:** Crash after schedule advancement but before enqueue in an unsafe design. The repaired design commits an outbox intent with advancement and retries delivery. **Operate:** Measure due-to-dispatch age, missed occurrences and catch-up pressure.

**Recall:** What names one occurrence? Which misfire policy applies after an hour of scheduler downtime?

## 07 · Scaling Reads

**Learn:** 5.6, with 3.4 and 5.5 · **Source:** H pp. 115–117 · **Recall:** C Q13–Q14.

**Recognise:** Reads exhaust the authority's safe capacity. **Protect:** Returned data meets the chosen freshness/permission contract, and cache misses cannot overwhelm the origin.

**Mechanism:** Choose a cache, replica, CDN or materialised view by the query and freshness required. Derive the minimum hit rate from eligible demand and measured origin capacity. Coalesce concurrent fills, stagger refreshes and enforce origin admission even when every cache is cold.

**Alternative and cost:** Direct authoritative reads are simpler and stronger when capacity permits. Derived serving paths buy lower latency or origin work in exchange for freshness, invalidation and rebuild obligations.

**Failure and repair:** A hot key expires or the cache fleet disappears. Bound fills and either serve explicitly safe stale data, shed load or wait within a deadline. **Operate:** Track origin misses and saturation, per-key fill concurrency and stale-age distribution, not hit rate alone.

**Recall:** What hit rate protects the origin? Why can 97% hits still coexist with an outage?

## 08 · Scaling Writes

**Learn:** 2.4, with 3.8 and 5.7 · **Source:** H pp. 118–120 · **Recall:** C Q15–Q16.

**Recognise:** The write owner exceeds sustainable capacity. **Protect:** The required transaction and ordering scope remains intact as independent work moves to other owners.

**Mechanism:** Measure the complete committed write path, including indexes, logs, replication and asynchronous work. Choose a partition key from access and invariant boundaries; assign logical partitions to owners and move them with a safe handoff protocol.

**Alternative and cost:** A larger single owner or fewer indexes can postpone partitioning. Partitioning buys parallel independent writes but adds routing, cross-partition queries, movement and recovery work. Read replicas do not automatically increase authoritative write capacity.

**Failure and repair:** A split occurs while the old owner accepts another write. Catch up through the final accepted frontier, install the new authority and fence the old one before declaring handoff complete. **Operate:** Measure useful writes per owner, replication delay and movement debt.

**Recall:** Which transaction boundary constrains the partition key? Why is adding read replicas insufficient?

## 09 · Hot Keys and Skew

**Learn:** 5.7 · **Source:** H pp. 121–123 · **Recall:** C Q17–Q18.

**Recognise:** One tenant, object or key dominates an otherwise quiet fleet. **Protect:** The hottest required owner remains within its safe capacity without weakening an invariant accidentally.

**Mechanism:** Compare maximum owner load with measured owner capacity and headroom. Cache hot reads, isolate large tenants, split genuinely independent work, or aggregate mergeable counters. A strict single-key budget or order may retain a serial boundary.

**Alternative and cost:** Dedicated larger placement can preserve semantics at higher cost. Splitting one strict key may require coordination or a changed product contract; more idle shards do not solve that key's bottleneck.

**Failure and repair:** A celebrity event fills one partition. Bound admission and contain downstream fan-out while recovering lag. **Operate:** Observe per-key and per-tenant maxima, max-to-average skew, queue age and absolute saturation.

**Recall:** Does the hottest key split safely? Which measurements would expose a fleet-average illusion?

## 10 · Bursts, Overload and Backpressure

**Learn:** 5.8 · **Source:** H pp. 124–126 · **Recall:** C Q19–Q20.

**Recognise:** Arrivals exceed useful completions and waiting work grows. **Protect:** Accepted work keeps a defensible freshness or completion promise; rejected demand is reported honestly.

**Mechanism:** Distinguish logical arrivals, attempts and successful completions. Backlog grows at arrivals minus useful completions. Recovery drains at capacity minus continuing arrivals only when that difference is positive. Bound queues, propagate backpressure and reject work before accepting an impossible promise.

**Alternative and cost:** Buffering is appropriate for a finite burst with a feasible recovery rate. Admission sacrifices immediate acceptance to protect existing work. Autoscaling helps only if the constrained dependency can also sustain the extra traffic.

**Failure and repair:** Retrying a failing provider multiplies attempts while useful throughput falls. Bound retry budgets and recover against provider capacity. **Operate:** Page on oldest age and net useful drain, alongside capacity and rejected demand.

**Recall:** When can the backlog drain? Why does a larger queue not repair a missed delivery deadline?

## 11 · Rate Limits, Quotas and Fairness

**Learn:** 5.9 · **Source:** H pp. 127–129 · **Recall:** C Q21–Q22.

**Recognise:** Demand needs bounded bursts, simultaneous work, shared budgets or fair access. **Protect:** Name which promise applies: approximate rate, hard concurrency, or a strict conserved budget.

**Mechanism:** Token buckets bound bursts over time; concurrency permits bound in-flight work. Strict quota allocation atomically reserves budget before starting work and later finalises or releases it. Hierarchical allocations must count outstanding grants so independent regions cannot each spend the full global allowance.

**Alternative and cost:** Approximate distributed counters are available and inexpensive when bounded overshoot is acceptable. A strict shared ledger or conservative allocation reduces flexibility and can reject work during partitions.

**Failure and repair:** Two devices both see the last 200 MB. An authoritative reservation admits only safe aggregate demand. Reconcile abandoned holds without freeing capacity still usable by a stale actor. **Operate:** Track reserved plus used budget, grant age, rejections and fairness by tenant.

**Recall:** Which control limits simultaneous work? Where is the account-wide budget enforced atomically?

## 12 · Handling Large Blobs

**Learn:** 2.5 · **Source:** H pp. 130–133 · **Recall:** C Q23–Q24.

**Recognise:** Large immutable bytes should move independently of small transactional metadata. **Protect:** A visible file version refers to verified bytes, and abandoned uploads are reclaimable without deleting a legitimate version.

**Mechanism:** Issue a scoped upload session, transfer resumable parts, verify completion and integrity, then conditionally commit metadata plus publication intent. Name immutable object identity and version separately from a temporary signed URL.

**Alternative and cost:** Inline data simplifies small payloads. Object storage and direct upload reduce application bandwidth but introduce verification, orphan cleanup, revocation limits and separate durability assumptions. Coding versus replication depends on access and failure placement.

**Failure and repair:** Race finalisation against cleanup through a session-state claim; after committed publication, cleanup cannot delete the live version. **Operate:** Monitor incomplete sessions, verification failures, orphan age and repair bandwidth.

**Recall:** What exactly makes a file visible? Why is a signed URL neither permanent identity nor immediate revocation?

## 13 · Search, Indexing and Ranking

**Learn:** 6.4 · **Source:** H pp. 134–136 · **Recall:** C Q25–Q26.

**Recognise:** Text retrieval, ranking or autocomplete needs a derived access path. **Protect:** Search cannot leak data that current authoritative permissions deny, and old updates cannot overwrite a newer indexed version.

**Mechanism:** Tokenise source content into an inverted index, preserve source identity/version and process changes through a checkpointed path. Filter candidate resources with current access policy before returning titles, snippets or other protected fields. Rebuild with a snapshot/history bridge before switching the read alias.

**Alternative and cost:** Database queries are simpler for bounded structured access. A search index buys retrieval/ranking capability at freshness, duplication and rebuild cost. Ranking relevance is not permission or truth.

**Failure and repair:** A permission revocation precedes index catch-up; authorisation prevents exposure. A late v7 event cannot replace v8. **Operate:** Monitor source-to-index age, rejected stale updates, authorisation outcomes and rebuild checkpoints.

**Recall:** Where must access be checked? What closes the gap between the historical scan and live updates?

## 14 · Streaming, Aggregation and Time Windows

**Learn:** 6.5 · **Source:** H pp. 137–139 · **Recall:** C Q27–Q28.

**Recognise:** Results aggregate events arriving continuously and out of order. **Protect:** Duplicate and late events follow an explicit counting/correction policy, with enough retained state to implement it.

**Mechanism:** Distinguish event time from processing time; assign tumbling or sliding windows, maintain progress watermarks and define allowed lateness. Commit processing state and checkpoints consistently. Emit versioned corrections when accepted late input changes a result.

**Alternative and cost:** Periodic batch aggregation may be simpler when freshness permits. Short lateness bounds reduce retained state but exclude more delayed evidence. Exact distributed Top K needs sufficient candidate evidence or a correct mergeable summary, not merely each partition's local K.

**Failure and repair:** A delayed popular item was absent from every local top list; recover with the full required counts/candidates or report approximate accuracy honestly. **Operate:** Track late/drop ratios, watermark lag, correction volume and state size.

**Recall:** Does a watermark prove that no earlier event can arrive? When is merging local Top K insufficient?

## 15 · Large Collections, Feeds and Pagination

**Learn:** 6.2 · **Source:** H pp. 140–142 · **Recall:** C Q29–Q30.

**Recognise:** A changing collection must be served in bounded pages. **Protect:** The client receives the declared traversal semantics, including tie handling, rather than an accidental mixture of positions.

**Mechanism:** Order by a stable key with a unique tie-breaker and carry both in a scoped cursor. Apply a strict next-page boundary. If the promise requires a frozen collection, bind the traversal to a retained snapshot/version and handle expiry explicitly.

**Alternative and cost:** Offset pagination is straightforward for small stable lists or random page numbers, but concurrent inserts/deletes shift positions and large offsets can cost work. Keyset pagination improves continuation; it alone does not freeze mutable records or ranking.

**Failure and repair:** Insert a record between pages or change a ranking key. Explain whether it is intentionally included, missed, repeated or isolated by a snapshot. **Operate:** Observe page-query work, cursor expiry and duplicate/gap reports.

**Recall:** What fields must the cursor carry? Which extra mechanism would establish snapshot semantics?

## 16 · Data Lifecycle, Retention and Tiering

**Learn:** 6.6 · **Source:** H pp. 143–145 · **Recall:** C Q31–Q32.

**Recognise:** Storage growth, deletion obligations and recovery windows conflict. **Protect:** Data remains available for promised recovery while deletion reaches every relevant copy under a stated policy.

**Mechanism:** Define separate lifetimes for primary records, logs, deduplication identities, tombstones, backups and derived views. Tier by access needs. Preserve deletion evidence long enough to prevent old replicas or offline clients resurrecting state; restore workflows reapply required deletion policy.

**Alternative and cost:** Longer retention supports replay and investigations at storage and privacy cost. Shorter retention demands snapshot/reset protocols for old cursors. A business record's retention does not automatically define safe retry duration.

**Failure and repair:** Restore a backup that predates deletion or reconnect an expired cursor. Reconcile against deletion evidence, or require an explicit resynchronisation path. **Operate:** Track oldest unprocessed history, expiry lag, deletion completion and restore compliance.

**Recall:** Which retention horizon limits replay? What evidence proves deletion across copies and recovery paths?

## 17 · Dealing with Contention

**Learn:** 3.3 · **Source:** H pp. 146–148 · **Recall:** C Q33–Q34.

**Recognise:** Concurrent writers repeatedly touch the same constrained state. **Protect:** The invariant is checked and changed within an enforceable boundary even as retries or waits increase.

**Mechanism:** Compare optimistic version validation, short pessimistic locks and a serial owner. Include failed attempts and waiting time in measured cost. Make the shared predicate participate in a supported constraint or shared-row update conflict; a lock-only guard also needs a genuinely fresh protected read. Locking an unchanged row does not refresh an old snapshot. Retry the whole transaction after an abort.

**Alternative and cost:** Optimistic work avoids waiting under low conflict but repeats work under contention. Locks serialize protected work and can deadlock; consistent lock order and bounded transactions reduce that risk. A serial owner creates a local capacity ceiling.

**Failure and repair:** Holding a database lock across a provider call couples local contention to remote uncertainty. Commit intent locally, then call externally under its own recovery protocol. **Operate:** Track conflict rate, aborts, lock waits and oldest blocked transaction.

**Recall:** When can a short lock be cheaper than CAS retries? Why must a provider call stay outside the local lock?

## 18 · Retries, Duplicates and Idempotency

**Learn:** 4.1, with 4.3–4.5 · **Source:** H pp. 149–151 · **Recall:** C Q35–Q36.

**Recognise:** A caller cannot distinguish a lost reply from unperformed work. **Protect:** Repeating one logical operation does not create a second intended effect within the stated identity scope and retention window.

**Mechanism:** Bind tenant and operation key to a canonical request hash and durable result through the same authoritative boundary as the local effect. Concurrent attempts compete on that binding; mismatched content is rejected. Keep an explicit policy for expiry and in-progress operations.

**Alternative and cost:** A conditional version update prevents stale overwrites but is not a replacement for logical operation identity. Provider-side idempotency can protect an external effect only within the provider's actual scope, lifetime and semantics.

**Failure and repair:** Commit locally, lose the reply, then retry the same key. Return the committed outcome. If the external outcome is unknown after provider protection expires, reconcile or expose a deliberate loss/duplicate trade-off. **Operate:** Track duplicate rate, hash mismatches, expired retries and unknown age.

**Recall:** What must share the atomic boundary? What happens when a key is reused for different content?

## 19 · Ordering and Delivery Semantics

**Learn:** 4.4 · **Source:** H pp. 152–154 · **Recall:** C Q37–Q38.

**Recognise:** Delivery may repeat or race while downstream state must follow an order. **Protect:** Progress never skips a required uncommitted effect, and repeated transport does not repeat a protected local effect.

**Mechanism:** Choose the smallest required ordering key. Commit effect plus deduplication record atomically, then advance the source checkpoint. Fence stale assignments where effects require it. Define gaps, poison records and retries without silently changing order.

**Alternative and cost:** At-most-once processing can lose work; at-least-once delivery requires duplicate-safe effects. Transactional processing can establish exactly-once effects only inside its named transaction boundary. A remote provider remains outside unless its protocol participates.

**Failure and repair:** Crash after creating an invoice but before committing the offset. Replay finds the existing identity and advances progress without a second invoice. **Operate:** Track lag age, duplicate suppression, sequence gaps and dead-letter ownership.

**Recall:** Why commit effects before progress? What order survives concurrent consumers and retries?

## 20 · Distributed Coordination and Ownership

**Learn:** 3.7, with 3.6 and 3.8 · **Source:** H pp. 155–157 · **Recall:** C Q39–Q40.

**Recognise:** A resource should have one effective owner despite pauses and partitions. **Protect:** Once a new ownership generation is installed at the protected resource, obsolete generations cannot perform protected mutations.

**Mechanism:** Use an authority protocol to issue generations, install the new fence with a defined barrier, and compare token plus mutation atomically at the resource. Lease renewal/expiry controls reassignment; a stronger current-authority check is needed if revocation must take effect before resource installation.

**Alternative and cost:** A single durable serial owner may be adequate at small scale. Leases improve availability but need clock/pause assumptions and fencing. A fencing token cannot stop an arbitrary external service that never checks it.

**Failure and repair:** Token 41 resumes before and after installing 42. The two cases differ; merely issuing 42 elsewhere does not change the resource. **Operate:** Observe stale-write rejection, installation lag, lease churn and ownership uncertainty.

**Recall:** Where is the fence installed and checked? What can the old owner still do before that barrier?

## 21 · Consistency Across Copies

**Learn:** 3.4, with 6.4 and 7.6 · **Source:** H pp. 158–160 · **Recall:** C Q41–Q42.

**Recognise:** Replicas, caches or derived views lag behind authoritative changes. **Protect:** A read satisfies its declared visibility and permission contract, or explicitly fails to meet it.

**Mechanism:** Choose linearizable, session, causal, bounded-stale or eventual behaviour per operation. For read-your-writes, carry a correctly scoped commit token and require the serving copy to reach it; otherwise wait, route to a valid authority or return a stated error.

**Alternative and cost:** Stronger coordination can increase latency or reduce availability during a partition. Eventual convergence is useful when stale results are safe but provides no finite staleness bound by itself. R+W>N overlap alone is not a full read-correctness proof.

**Failure and repair:** An apparently healthy replica has received but not applied the token's write. It cannot yet serve a result claiming that visibility. **Operate:** Distinguish received/persisted/applied lag and measure token-wait failures.

**Recall:** What must a replica do before satisfying a commit token? Which derived data can be rebuilt from the authority?

## 22 · Multi-region and Global Traffic

**Learn:** 7.3 · **Source:** H pp. 161–164 · **Recall:** C Q43–Q44.

**Recognise:** Geographic latency or regional failures require serving across regions. **Protect:** Promotion preserves the promised accepted history and exclusive authority; routing does not substitute for either proof.

**Mechanism:** State RPO and RTO, assign write ownership and define promotion gates: sufficient committed history, rejection of the previous authority, configuration installation and safe serving readiness. Reads and writes may degrade differently while proof is unavailable.

**Alternative and cost:** Single-region multi-zone operation is simpler; asynchronous cross-region recovery accepts stated data-loss exposure; synchronous coordination adds latency and partition sensitivity. Multi-writer operation needs a conflict/invariant strategy per record.

**Failure and repair:** The target region lacks a confirmed reservation while the old region is unreachable. Fail closed for strict confirmation unless complete history and exclusive authority can be established; do not invent a safe zero-loss promotion. **Operate:** Measure replication frontier, promotion readiness and rehearsed recovery times.

**Recall:** What proves complete history? What independently prevents the old region from continuing to accept writes?

## 23 · Dependency Failure and Graceful Degradation

**Learn:** 7.2 · **Source:** H pp. 165–167 · **Recall:** C Q45–Q46.

**Recognise:** A downstream service slows or fails and threatens unrelated work. **Protect:** Resource use is bounded and degraded responses preserve the important correctness and security promises.

**Mechanism:** Propagate remaining deadlines, bound retries and simultaneous calls, separate resource pools, open a circuit on defined evidence and probe recovery conservatively. Choose fallback by the operation's invariant. Zone survival also needs sufficient remaining capacity, independently of quorum safety.

**Alternative and cost:** Serving safe stale recommendations may preserve availability. Failing open on authorisation or a strict reservation can violate the promise; failing closed sacrifices availability deliberately. Retries consume scarce capacity even when they improve transient success.

**Failure and repair:** A provider outage fills shared worker pools. Isolate affected traffic, retain accepted work durably and recover within bounded provider capacity. **Operate:** Observe timeout rate, in-flight work, breaker state, age and useful completions.

**Recall:** Which fallback is safe for this operation? What evidence permits the circuit to close without a retry storm?

## 24 · Recovery, Replay and Reconciliation

**Learn:** 7.6 · **Source:** H pp. 168–170 · **Recall:** C Q47–Q48.

**Recognise:** Derived state is missing, effects are uncertain, or storage must be restored. **Protect:** Repair restores the correct authoritative version without duplicating protected effects or damaging healthy work.

**Mechanism:** Select a source of authority and bounded tenant/key/time scope. Check versions, use duplicate-safe effects, checkpoint progress and rate-limit repair separately from live traffic. Restore backups plus required logs into an isolated environment and validate user-visible invariants and recovery objectives.

**Alternative and cost:** Rebuilding a disposable projection can be simpler than patching it. Replaying everything is dangerous when external effects or old schemas remain; narrow reconciliation costs more investigation but reduces collateral work.

**Failure and repair:** A v7 repair races a live v8 update. Conditional writes preserve v8. A backup that opens successfully still needs correctness and usable-service checks. **Operate:** Track mismatch count, oldest unresolved outcome, repair rate and restore rehearsal results.

**Recall:** Which evidence wins a disagreement? What is the user-visible pass condition for a restore rehearsal?

## 25 · Multi-tenancy and Blast-radius Isolation

**Learn:** 7.5 · **Source:** H pp. 171–173 · **Recall:** C Q49–Q50.

**Recognise:** One tenant, rollout or shared dependency can damage many customers. **Protect:** Permission, capacity and failure isolation are explicit, and essential data-plane service can survive the agreed control-plane outage.

**Mechanism:** Place bounded tenant sets into cells with local serving resources, scoped budgets, routing/configuration versions and staged rollouts. Cache the last valid operational configuration with a defined expiry/failure policy. Size for skew, survivor capacity and shared dependencies outside the cells.

**Alternative and cost:** One shared pool is cheaper and simpler but widens resource contention and failure impact. More cells reduce exposure while adding spare capacity, deployment and movement cost. Tenant count alone does not describe affected traffic or business value.

**Failure and repair:** A large tenant floods one cell or a global configuration service fails. Contain local load and continue only the operations whose cached authority remains valid; repair routing without creating dual owners. **Operate:** Track per-cell/tenant saturation, rejected demand, configuration age and dependency blast radius.

**Recall:** What remains available if the control plane disappears? Which shared dependency can still break every cell?

## Independent selection drill

Choose an unfamiliar product. Write its user promise and invariant before naming a pattern. Select three patterns from this reference, then reject one plausible alternative for each. Draw the protected state transition, move a failure across its commit boundary, and name the metric that would make you revisit the choice. Repeat on a different domain after a delay.

Pairwise distinctions to preserve: connection versus history; fan-out versus pagination; transaction isolation versus replica visibility; operation identity versus expected version; lease versus installed fence; queue delivery versus external effect; request rate versus concurrency; approximate rate policy versus strict conserved quota; rerouting versus safe promotion; backup existence versus proven restore. These distinctions are tested in the module lessons and seven design studios.
