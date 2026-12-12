# Module 4 — Messaging, retries and workflows: practice workbook

Revision `messaging-v1` · 11 December 2026

This is architecture practice, with no infrastructure to install. Attempt each prompt before opening its model. Keep the actual attempted explanation; a corrected answer is useful evidence of learning, but it does not turn the first attempt into an independent success. Core lessons contain the mechanisms. This workbook supplies reconstruction, changed-domain transfer and later recall.

## Contract card: N0 remains unchanged

N0 accepts authenticated, authorised, in-policy requests for **one-recipient mobile-push notifications**, with status lookup. Email, SMS, campaigns and proof of device display are outside N0. It has 20 million logical creates/day, an assumed 5× short peak, a 1 kB logical payload and 90-day operational retention. These are illustrative design inputs, not measured performance.

Acceptance availability is 99.9% of valid, authorised, in-policy creates durably acknowledged over a rolling 30-day window. Acceptance latency has a separate p95 target below 200 ms. Separately, 99% of accepted eligible notifications reach `PROVIDER_ACCEPTED` within 120 seconds; provider outages count. The database must satisfy its specified replicated commit/recovery contract before a zone-failure guarantee is claimed. Provider acceptance is not device display.

Create identity is unique `(tenant_id, idempotency_key)`, with canonical request hash and stable notification ID. A notification can be `ACCEPTED`, `RETRY_WAIT`, `UNKNOWN`, `PROVIDER_ACCEPTED` or `FAILED`. UNKNOWN is not known failure. Neither the 90-day record retention nor a local deduplication row automatically extends a provider's replay horizon. A local transaction, broker receipt and provider effect are distinct boundaries.

## 1. Guided reconstruction: four kinds of progress

Use tenant T, key K7, notification N7, event E7, provider operation R7 and attempt A1. Draw the actors and persist each fact at its owner. Fill these blanks first:

1. The create transaction binds ___, creates ___ and records ___ together.
2. The relay records publication progress only after ___, but a crash before that record can cause ___.
3. A consumer's progress can advance only after ___; a repeat is safe because ___.
4. Before the provider call the worker records ___. A lost reply leaves ___, not ___.
5. A provider outage affects the ___ objective even while create acceptance is healthy.

<details><summary>Model reconstruction</summary>

The create transaction atomically binds `(T,K7)` to N7 and its request meaning, creates N7 and records outbox E7. It commits under the chosen durable acceptance contract. The relay publishes committed E7 and saves a marker only after the intended broker's acceptance confirmation. If that marker is absent after a crash, a second E7 is legal; the stable identity makes it the same logical event.

A local consumer commits its effect and its unique processed identity in one supported transaction before acknowledging or advancing the contiguous completed offset prefix. A repeat finds that committed result. This does not include a remote provider. Before calling the provider, record R7 and unresolved A1 durably. A lost reply leaves UNKNOWN; use provider evidence or a compatible retry contract. Provider outage counts against the separate 120-second handoff objective. Acceptance can remain available while completion degrades, and the status must expose that distinction.

</details>

## 2. F02 — Concurrent identity and external uncertainty

Adapted from Companion pp.38–39, answers pp.45–46. Also covers R02, D02 and mechanism prompts M01/M02.

Two clients race with the same tenant-scoped key K. One request reaches an external provider. The local intent exists, but the provider reply was not received. Write five things: the invariant, durable records, possible histories, precise next action and guarantee boundary.

Then change one condition at a time:

1. The requests use the same K and the same body.
2. They use K with different recipient or amount fields.
3. The first database commit succeeded but its HTTP response was lost.
4. The provider acted but the worker died before any local result commit.
5. The provider's key window is 24 hours; an operator replays after **seven days**.
6. Lookup returns “not found,” but that endpoint can lag.
7. The provider offers neither a key nor reliable lookup.

<details><summary>Model answer and failure reasoning</summary>

The local invariant is one logical intent for one scoped key and request meaning. Enforce a unique `(tenant,key)` claim in the same transaction as the business record and saved result/intent. Concurrent equal requests either compete until one result is committed or receive a documented in-progress/conflict response; they must not independently create two intents. An aborted winner leaves no committed binding/effect, so a later attempt can claim it. A committed winner allows reuse.

For different bodies, compare the canonical stored request hash and reject the mismatch. Returning the old result without signalling misuse hides an error. Choosing a new key on the caller's behalf silently creates a second logical action. A lost create response does not undo the commit: repeat the original key and recover the original identity through the authoritative path.

Before making the external call, persist a stable provider operation reference and an unresolved attempt. After a worker disappears, that attempt might have never been sent, might still be executing or might already have succeeded. These histories are locally indistinguishable. Mark or interpret it as UNKNOWN and preserve the evidence. A provider-supported retry must use the same logical key within its scope, body-equivalence and retention rules. Reliable lookup must identify the original operation, not perform a fuzzy search by amount and time.

Seven days exceeds a 24-hour key guarantee. Local deduplication can stop another local intent but cannot restore the provider's expired memory. Reconcile through authoritative status, durable provider history or manual investigation before a risky call. A lagging “not found” response is not decisive: the original effect can appear later or still complete. Establish the lookup's negative-result contract before treating absence as failure.

Without compatible deduplication or reliable lookup there is no generic exactly-once external-effect proof. Explicit choices are risk of loss, risk of duplicate, or unresolved/manual review. Choose with the product owner for the effect involved; do not conceal the choice inside a retry loop. Persist the decision and audit identity so a later repair worker does not unknowingly repeat it.

</details>

## 3. Outbox interruption table

Use order O42, event E9 and invoice I8. Keep producer and billing databases separate. For each row, state what restart reads and which exact transaction or acknowledgement follows.

| Interruption | Your next safe action |
| --- | --- |
| Order transaction aborts before commit | |
| Order and E9 commit; relay has not run | |
| Broker accepts E9; relay marker is lost | |
| Billing creates I8 and processed(E9); consumer ACK is lost | |
| Billing ACKs first and then crashes before its transaction | |
| Billing stores processed(E9) separately, then crashes before I8 | |
| E9 is replayed after its processed identity expires | |

<details><summary>Model interruption table</summary>

| Interruption | Surviving facts and next action |
| --- | --- |
| Producer aborts | No committed O42 or E9. A valid repeated client request can execute the atomic producer transaction. Do not publish uncommitted changes. |
| Producer commits | O42 and pending E9 survive under the stated durability contract. Relay discovers E9 and publishes it. |
| Publication marker is lost | Broker may contain E9; outbox remains pending. Republish the same E9. Expect a duplicate. |
| Billing commit survives, ACK lost | Unique processed(E9) and I8 exist. Redelivery recognises I8, then ACKs; it creates no second invoice. |
| ACK before effect | The queue may forget E9 although no invoice exists. This is a broken protocol, requiring reconciliation and corrected commit order. More retries cannot be assumed to occur. |
| Processed marker before invoice | A duplicate can be incorrectly suppressed while the effect is missing. Marker and invoice must commit together. Repair must identify the inconsistent record before safe replay. |
| Identity expired | The earlier effect can repeat unless a lasting business uniqueness constraint or retained outcome still identifies it. Reject or reconcile an unsupported replay, or explicitly change the guarantee. |

The outbox retains a publish obligation; it does not by itself preserve arbitrary history forever. State retention, replication and recovery assumptions. Transport completion and business completion are not interchangeable metrics.

</details>

## 4. T04 — One mechanism, four systems

Adapted from Companion p.59. For **each** system, name the authoritative change, outbox record, atomic boundary, relay identity, consumer key, one crash and accepted semantics. Do the first three before the fourth.

1. Payment intent triggers fulfilment.
2. A social post creates recipient feed entries.
3. A stock decrement triggers a replenishment or reconciliation event.
4. Transfer without the payment story: a document update triggers indexing.

<details><summary>Four complete model transfers</summary>

**Payment intent.** Commit PaymentIntent P with its scoped client binding and outbox E in the payments database. E names P and the committed source version. Relay retries E after a publication-marker crash. Fulfilment commits its unique `(fulfilment,tenant,E)` processed identity with the local fulfilment job, then advances transport progress. This proves one local fulfilment intent under the identity horizon. It does not prove one external charge or one physical shipment; those need their own evidence and operation identities.

**Social feed.** Commit Post P and FanoutIntent F/E together. Fix whether the audience is membership at publication or at delivery; if fixed, retain a usable audience snapshot/version. Fan-out pages the audience with a durable checkpoint and creates each feed entry under unique `(P,recipient)` or equivalent event/recipient identity. After a crash it can revisit a page without duplicating committed entries. A source post can remain authoritative while derived feed delivery is delayed. A current-membership audience may legitimately differ on replay unless the rule is made deterministic; the outbox alone does not settle that product choice.

**Inventory.** Within the authoritative stock owner, conditionally enforce sufficient stock and commit the decrement/reservation with event E. A relay duplicate cannot cause a second stock decrement because E describes the already committed change; consumers deduplicate their own effects atomically. A replenishment consumer creates a unique local restock intent for E. If an external supplier order follows, it receives its own stable provider reference and UNKNOWN handling. Serial stock correctness remains a separate transaction invariant from publish reliability.

**Document index.** Commit document D at source version 8 and indexing intent E8 together. A relay delivers E8, possibly more than once. The indexer uses source identity and a conditional version rule to install version 8 only if it does not replace a newer version. Delete/tombstone versions must participate in that rule. A later E7 cannot resurrect old content. The index is derived and can lag; a search permission decision must still meet its authoritative ACL contract. If change-log retention expires during rebuild, a checkpoint alone is insufficient; restart from a source snapshot with a retained change bridge.

In all four, the publish-marker crash leaves committed source state and intent. The relay repeats the same logical event. What varies is the destination invariant and safe effect key, not the basic outbox boundary.

</details>

## 5. Consumer ordering and reassignment

Records at offsets 900–903 update accounts A, B, A and C. Offset 900 is slow; the others finish. The source guarantees order within this partition, but the business needs order only per account. An old worker then resumes after reassignment.

Answer before revealing:

1. Can the consumer commit next offset 904 merely because 903 finished?
2. Can it parallelise B and C while A waits?
3. What if record 900 is quarantined as poison?
4. The broker rejects the old worker's offset commit. What else must be protected?

<details><summary>Model consumer reasoning</summary>

No: a scalar next-offset checkpoint of 904 claims the entire preceding prefix is complete. If 900 remains unfinished, a restart would skip it. Track completion and advance only the contiguous safe prefix, or use a recovery representation that proves the holes are retained and retried. Parallel execution of independent B and C can be valid while A's 900/902 sequence remains ordered; arrival order alone does not ensure effect order.

Quarantine must preserve identity, evidence and ownership of repair. If 902 depends on A's 900, pausing that account is safer than silently skipping the missing transition. Other independent accounts may proceed if the progress/replay design preserves the gap. A “skip record” toggle without an invariant decision changes correctness.

The old worker can still reach an external database even when the broker rejects its checkpoint. The effect resource needs appropriate identity/version checks and, for ownership-sensitive writes, an installed assignment epoch checked in the same atomic commit. A resource-side highest-seen epoch does not learn 42 merely because a coordinator issued it. Establish the installation barrier before depending on rejection of 41.

</details>

## 6. Workflow branching: payment, stock and refund

Design order W4 with steps payment, stock reservation and shipment. Show a state table for four events: confirmed payment, unknown payment, definitive stock rejection after payment, and an unknown refund. Add stable step identities, expected-version transitions, an outbox and a sweeper.

<details><summary>Model workflow</summary>

The workflow row stores `(W4,version,state,deadline,last_error)` and durable step rows store execution identity, request hash, attempts, provider reference and resolved/unknown status. A transition and its next outbox action commit together. Payment P4 can be retried only under its own supported contract. Confirmed payment moves W4 to the stock step; unknown payment moves to reconciliation, not presumed failure. A definitive stock rejection after confirmed payment produces refund compensation R4. An unknown refund remains REFUND_UNKNOWN; a sweeper resolves or escalates it rather than asserting cancellation is complete.

Shipment starts only after the required preceding facts are confirmed. A stale or duplicate result cannot regress state because the update checks step identity and expected workflow version. Orchestrator failure pauses work but leaves state and pending intent for another instance. Compensation failures remain durable work with deadlines and an operator route.

An orchestrated saga buys inspectable progress and repair while accepting temporary partial completion. Choreography could suit a simpler event chain, but its global completion and compensation become harder to inspect. 2PC is a different option only for actual atomic participants; a prepared participant may have to wait for an unknown global decision. Neither a saga nor a transaction can undo a parcel already observed outside its boundary.

</details>

## 7. T01 / D04 — Image-job ownership calibration

Adapted from Companion pp.21 and 57. Jobs may run for 30 minutes. Worker A at epoch 41 pauses for several minutes; B receives epoch 42. Both can reach object storage. A completed job must not overwrite a newer visible result.

Draw the durable job record, the epoch installation, each staged output and the exact conditional publication. Move cancellation and cleanup to each side of publication. Choose a checkpoint interval and explain the cost/recomputation trade-off.

<details><summary>Calibration and complete model</summary>

**Weak:** a lock plus retries names tools without showing where an old process is rejected. **Partial:** a lease, durable job and deduplication improve recovery but still do not prove that A cannot overwrite B. **Strong:** an atomic protected job transition installs/checks the current epoch; each attempt writes a distinct private immutable object; a conditional result-pointer commit requires the current epoch and permitted job state. A cannot overwrite B's object key or publish its pointer after 42 is installed.

B resumes from a durable checkpoint identifying immutable input version, completed range and safe intermediate artifacts. If a crash leaves a produced chunk without a checkpoint, its identity or attempt staging makes repetition safe. A five-minute interval limits lost work since the last usable checkpoint to roughly that interval under the stated single-crash assumption; more frequent checkpoints cost extra I/O. No interval is universally optimal.

Cancellation is persisted, and the result commit checks the chosen cancellation rule atomically. If cancellation wins before publication, no new visible result is committed; if publication already won, the API reports that state and uses a separate deletion/retraction workflow if supported. Cleanup claims only abandoned, unreferenced attempts under a condition that prevents racing publication. A grace period can reduce races but is not the proof. Orphan cleanup failure consumes storage; deleting B's visible result destroys correctness.

</details>

## 8. T02 — Refund uncertainty calibration

Adapted from Companion pp.57–58. An external refund provider may succeed before timing out and sometimes lacks reliable lookup. Then remove provider idempotency entirely and impose a 30-second completion requirement.

<details><summary>Calibration and contract negotiation</summary>

**Weak:** retry three times through a queue. This increases attempts without controlling duplicate effects. **Partial:** persist a local refund key and status. This protects one intent but leaves the external boundary unproved. **Strong:** atomically retain one logical refund and its request identity, persist the provider reference and unresolved attempt before calling, and keep UNKNOWN when the response is lost. Retry only under a compatible provider key contract, or reconcile trustworthy provider/settlement evidence before another effect.

With no provider key and no reliable lookup, the hard 30-second completion promise cannot be guaranteed through an ambiguous timeout. State the incompatible requirements directly: repeating may duplicate a successful refund; withholding may leave an unexecuted refund. Negotiate a durable acceptance deadline with pending status, an explicit operational risk policy, or stronger provider capabilities. Keep the uncertain case in a durable reconciliation queue with an owner, audit evidence and escalation. A local lock does not enlist the provider in a transaction.

</details>

## 9. Schedule and catch-up exercise

A daily report is scheduled for 02:30 in a named time zone that changes its daylight-saving offset. The service is offline for two days. Two scanners later find the same due row. A scheduler crash occurs between publishing the current occurrence and saving its publication marker.

<details><summary>Model schedule design</summary>

Persist the recurrence, time-zone name, schedule version and next resolved instant. Specify a missing-local-time rule and a repeated-local-time rule before implementation. If a repeated 02:30 runs twice, the distinct resolved instants create distinct occurrence identities. Preserve past resolution so a time-zone-rule update does not reinterpret a committed occurrence.

Use an indexed due-time range or time/hash bucket to discover candidates. In one transaction conditional on expected version/due time and valid ownership, create unique `(schedule,version,intended-instant)`, add its outbox event and advance next time. The two scanners cannot both create a new logical occurrence from the same state. After commit, dispatch can repeat the same identity following a lost marker; the job system handles the repeated attempt safely.

Choose skip, coalesce or catch-up semantics for the two missed days. For reports, coalescing might be acceptable if the report explicitly covers the missed interval; billing or compliance runs might require each intended period separately. Bound catch-up and retain original intended times for delay measurement. Dispatch latency, start latency and completion duration are separate metrics. The scheduler does not execute report work while holding its short schedule claim.

</details>

## 10. Companion recall register

The prompts below adapt the source questions without changing their tested boundary. Answer aloud before the model column. Sources: Companion questions pp.33/35; answers pp.49–52.

| ID | Attempt first | Model evidence |
| --- | --- | --- |
| Q07 | How does compensation differ from transaction rollback? | It is a later business action after committed work, can be imperfect or visible, and can itself fail. |
| Q08 | A workflow step has an unknown provider result. What next? | Retain stable reference and UNKNOWN; use compatible retry or trustworthy reconciliation before an unsafe new effect. |
| Q09 | Why can a worker act after its lease expires? | A pause does not stop the process. Install/check the current epoch at the protected commit; external effects outside that fence need their own protocol. |
| Q10 | What determines checkpoint spacing? | Checkpoint cost, recoverable state and acceptable recomputation, measured against the actual workload. Repeat safety matters as much as frequency. |
| Q11 | What identifies a recurring execution? | A stable occurrence derived from schedule identity, defined edit/version semantics and resolved intended instant. |
| Q12 | Why dispatch separately from execute? | Due discovery and slow execution have different scaling, ownership and failure behaviour; a durable queue/outbox boundary prevents long jobs delaying scans. |
| Q35 | Why commit identity and effect together? | Separate writes permit duplicate winners, orphaned effects or false suppression. A unique atomic binding makes the outcome recoverable. |
| Q36 | What if a key returns with different content? | Compare canonical request meaning/hash and reject the mismatch under the declared API contract. |
| Q37 | How narrow can ordering be? | Use the smallest scope preserving the business state machine, such as account, conversation or job. Global order needs a demonstrated requirement. |
| Q38 | What if the offset is committed first? | A crash can skip an unfinished effect. Commit a repeat-safe effect before progress, or include both in a genuinely supported atomic boundary. |

## 11. Evidence log and delayed transfer

Score four dimensions from 0–2 each: invariant; durable facts; mechanism; failure/trade-off. Zero means absent or wrong; one means named with a missing boundary; two means a trace shows the condition and consequence. The original Companion anchors are 0–3 reconstruct, 4–5 explain the gap, 6–7 move the failure, 8 transfer. This is a study guide, not a hiring score.

| Attempt date | Prompt/ID | Notes used? | Missing boundary | Score /8 | Changed-domain retest | Later result |
| --- | --- | --- | --- | --- | --- | --- |
| | | | | | | |

Suggested delayed prompts: reconstruct the invoice crash tomorrow; move to document indexing a week later; defend a recurring image export several weeks later. Adjust the intervals to actual recall. Keep weak items in rotation until you can state the invariant, durable facts, atomic guard, failure route and trade-off without borrowing the previous story. The goal is useful independent reasoning, not a promise to never forget.

## Source traceability

Handbook: 4.1 pp.16/31/41–42/149–151; 4.2 pp.45–48/67–68/152–154/200–202; 4.3 pp.26/46–49/60/67–68/149–154; 4.4 pp.45–49/152–154/200–205; 4.5 pp.41–43/68/149–154/183–184; 4.6 pp.46–49/106–108; 4.7 pp.109–111/185–188; 4.8 pp.112–114/185–188. Companion F02 pp.38–39/45–46; R02 and D02/D04 pp.20–21; M01/M02 p.30; T01/T02/T04 pp.57–59; practice evidence pp.61–62. The standalone outbox pilot remains a separate package; its producer/relay/consumer lesson is fully integrated here with the additional sequence, projection and workflow boundaries.
