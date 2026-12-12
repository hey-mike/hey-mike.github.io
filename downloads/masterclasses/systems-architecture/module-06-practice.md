# Systems Architecture — Module 6 serving and synchronisation workbook

## Use the prompt before the model

For each exercise, identify the invariant, durable facts, exact mechanism and a failure/trade-off. Draw the transition that changes what a retry may do. Only then compare with the model. All examples are teaching contracts, not measured production systems.

H refers to the user-supplied Systems Architecture Handbook; C refers to its Practice Companion. The workbook preserves mapped Q01–Q06 and Q25–Q32, with adapted prompts and separate answers. R05, D06, M07 and M09 retain their original practice purpose. New cases add changed-domain transfer; they do not replace the handbook coverage.

The document/file examples are separate from N0. N0 remains authenticated one-recipient mobile push plus status, 20M logical creates/day, assumed 5× short peak, 1 kB payload and 90-day operational retention. Durable acceptance and provider handoff are distinct; UNKNOWN remains uncertain, and provider acceptance does not prove display. No new feed or offline edit feature is silently added to that service.

## Part 1 — Six worked failure exercises

### Exercise 6A: the gateway disappears

H pp.96–99; lesson 6.1; Q01–Q02.

A file client has durably applied changes through cursor 121. Changes 122–125 commit while it is disconnected. Its gateway dies and reconnect routes to another instance. A proposed design stores only the latest socket sequence in gateway memory and publishes each update before its database transaction commits.

Write the minimum surviving server/client records. Explain both flaws in the proposal. Trace a crash immediately before and immediately after the local client batch commit. Show how you bridge replay into live delivery without a gap. Then change the oldest supported continuation to 160 and explain the explicit recovery response.

**Slow-client variation:** the client consumes 10 updates/s while the gateway receives 1,000/s for it. Which state may be coalesced, which events must be preserved, and what protects gateway memory? **Transport variation:** use SSE instead of WebSocket. Which correctness responsibilities remain?

### Exercise 6B: audience and checkpoint

H pp.100–102; lesson 6.2; Q03–Q04.

A source event E is addressed to followers at publication. Alice follows before E; Bob follows after it; Carol was a member but loses permission before delivery. A worker reads pages from the current follower table, advances its checkpoint, then publishes jobs to an external broker. It crashes after advancing page 10 but before publishing half that page.

Define the audience and explain Alice, Bob and Carol separately. Give each recipient/channel effect a deterministic identity. Repair the page checkpoint/broker boundary. Move the crash to after publication but before a sent marker. Explain why deterministic job identity does not automatically make a provider side effect safe.

**Capacity variation:** 100 events/s × 50,000 recipients/event. State the resulting work and one architectural implication without inventing a workers-per-server constant. **Hybrid variation:** one sender changes between write-time and read-time fan-out while old materialised entries remain. Prevent duplicate feed items.

### Exercise 6C: two pages in a moving collection

H pp.140–142; lesson 6.2; Q29–Q30.

For a small visible example, the descending first page contains `(10:05, d9)`, `(10:05, d8)` and `(10:04, d7)`. The page size is three. A new `(10:06, d10)` arrives before page two. Another row shares time 10:04. An old row's rank may later change.

Show the cursor tuple, next-page predicate and matching index/filter shape. Explain what an offset of three would do after the insert. Why is timestamp alone insufficient? Bind the cursor to scope and defend it against tampering. Then change the requirement to an exact historical export and explain what additional state must be retained.

**Deletion variation:** an item is removed after page one. **Revocation variation:** permission is revoked while an export snapshot is still alive. Which promise takes priority before returning protected content?

### Exercise 6D: two offline edits

H pp.103–105,176–180; lesson 6.3; Q05–Q06.

Devices A and B edit document D from version 5 while offline. A's mutation has identity a17; B's distinct mutation has identity b22. A becomes server version 6, but A loses the response. B reconnects later. The client also tracks an account-wide pull cursor 121.

Specify local saved versus server accepted state. Explain why a17, base version 5 and cursor 121 have separate jobs. Trace A's retry and B's conflict without silently losing either edit. Choose a conflict-copy or valid domain-merge policy, and explain when LWW would be a deliberate product trade-off instead. Show the atomic server records and atomic client apply boundary.

**Reset variation:** the pull cursor expired while two unsent local edits remain. **Old-retry variation:** the mutation arrives beyond its supported deduplication horizon. **Data-type variation:** replace document edits with two users trying to reserve the last seat; explain why convergence alone is insufficient.

### Exercise 6E: rebuild with deletion and stale permissions

H pp.134–136,52,56; lesson 6.4; Q25–Q26, R05, D06, M07, M09.

Document D is at source version 12. Index generation G1 has version 11 and still grants Alice access. Source version 13 revokes access. You build G2 using a new tokenizer while writes continue. A naive job scans rows, waits until the scan finishes, then starts consuming changes from “now.” An old snapshot copy of D races with its later deletion.

First handle Alice's query without leaking title, snippet, facet count or autocomplete text. Explain why an empty consumer queue is not proof that a document is searchable. Then design a snapshot/change-position bridge, version-safe application and deletion barrier. List concrete cutover evidence and rollback freshness requirements.

**Silent-lag variation:** the indexer responds successfully while one document is quarantined and one partition is stalled. **Permission-service variation:** the current resource check is unavailable. **Retention variation:** the retained stream expires before G2 catches up. What must the design refuse to claim?

### Exercise 6F: late counts, checkpoints and forgotten history

H pp.136–145,200–205; lessons 6.5–6.6; Q27–Q28, Q31–Q32.

An event-time dashboard uses the interval `[10:00,10:05)`. It publishes count 10 as revision 1 when its watermark reaches the end. It retains online correction state for two event-time minutes. Event e99, stamped 10:02, arrives when the watermark is 10:06. It then arrives again. The processor writes revision 2 but crashes before saving matching progress. A later computation generation G3 is published while an old G2 worker pauses and resumes.

Explain each output and the boundaries preventing double count, lost state and stale output. Distinguish a watermark from a checkpoint. Then send another old event after online correction state has been removed; state the product's repair or exclusion policy. Finally delete a customer, rebuild an index from older history and restore a backup. What evidence prevents resurrection?

**Top K variation:** shard A contains a=6, x=5; shard B contains b=6, x=5. Each returns only its local top one. Find the global winner and repair the candidate strategy.

## Part 2 — Pattern recall cards

Ask one question, answer aloud without notes, then check the model. These pairs retain their original IDs and primary teaching locations.

| Pattern / ID | Attempt |
| --- | --- |
| 01 / Q01 | What must survive when a gateway holding live connections disappears? |
| 01 / Q02 | When is push a sufficient hint, and why is it not authoritative history? |
| 02 / Q03 | How can a restarted fan-out worker know which recipients remain without skipping or duplicating an effect? |
| 02 / Q04 | Does someone added after publication receive the event? What evidence makes your answer reproducible? |
| 03 / Q05 | Why does a larger client timestamp not prove an edit observed another edit? |
| 03 / Q06 | What must commit together when a client applies a pull batch? |
| 13 / Q25 | What evidence supports “source version 12 is indexed,” and what extra question supports “searchable”? |
| 13 / Q26 | How can a new tokenizer be introduced while writes and searches continue? |
| 14 / Q27 | What changes when window membership follows event time rather than processing time? |
| 14 / Q28 | How can distributed Top K avoid a global hot owner without discarding a possible winner? |
| 15 / Q29 | Why must a pagination boundary contain a unique tie-breaker? |
| 15 / Q30 | When is snapshot pagination worth retained state and expiry complexity? |
| 16 / Q31 | Which information may need to remain after raw events expire? |
| 16 / Q32 | How do you prove a deletion reached derived copies and cannot be undone by replay? |

## Part 3 — Changed-domain transfer

### Calendar synchronisation

A team calendar permits offline edits to meeting title, location and attendees. One organiser cancels a meeting while an offline device edits its location. The device has a pending mutation and an expired pull cursor. Define the source of truth, deletion/version policy, current invitation permissions, conflict outcome and reset. Should the location edit resurrect the meeting? State a rule rather than saying “eventual consistency.”

### Inventory search and popularity

A retail search index contains stock availability and a popularity score computed from purchase events. A purchase may arrive late; a refund is a distinct business event; a duplicate purchase event may be redelivered. Search must never authorise the final purchase from a stale stock count. Design candidate search, authoritative reservation, event identity, corrections and a rebuild. Identify which numbers are advisory and which decision requires a current transaction.

### Immutable export

An audit export promises a reproducible collection across pages. The underlying records continue to change, and some data becomes inaccessible to the caller during the export. Define the snapshot/generation, cursor, expiry, continuation and permission contract. Explain why “a timestamp plus LIMIT” alone is incomplete. State what happens if the snapshot expires halfway through rather than silently changing datasets.

## Attempt log before models

Score invariant, durable facts, mechanism and failure/trade-off 0–2 each. The companion anchors are 0–3 reconstruct, 4–5 explain the missing boundary, 6–7 move the failure and 8 transfer. This is a study rubric. It is neither an employer scoring system nor evidence that a topic will never be forgotten.

| Date | Exercise and changed condition | Explained without notes | Missing boundary | Next retest |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

---

## Model answers — six exercises

### 6A model: disposable gateway, durable progress

The authority retains committed entity state and change intent; the replay store retains the event identity, source version and ordered position for the supported horizon. The client retains applied state and its corresponding cursor. The connection directory can be reconstructed. Publishing before commit permits a client to observe state that later aborts. Gateway-only progress cannot recover after that gateway dies.

A new gateway authorises the request and resumes after 121. Client application of 122–125 and cursor 125 commits in one local transaction. A pre-commit crash repeats from 121; a post-commit crash continues from 125. Deduplicate repeated events or apply source-version state conditionally. The sequence contract must define scope and filtered gaps; one partition's offset is not a global sequence.

Use a retained stream reader from the cursor, or establish a live subscription with bounded buffering and a durable high-water boundary before replay, then drain events after that boundary. The bridge must demonstrably contain every intervening change. Fetch-then-subscribe without a bridge can miss a write in between.

If continuation after 121 is no longer supported, report cursor-expired. Supply a consistent snapshot and matching change boundary; do not return 160 onward as though it included 122–159. Preserve pending edits separately. For a slow client, bound bytes and disconnect/replay or reset. Coalescing is legal for permitted latest-state semantics, not for a requirement to retain every event. SSE changes transport; it does not supply application durable state/cursor atomicity. `Last-Event-ID` is not proof the application's local transaction committed.

### 6B model: membership, jobs and effects

For publication-time membership, Alice belongs and Bob does not. Carol's historical membership does not override current revocation; the delivery policy must check permission before disclosure. Keep a snapshot or reconstructible membership version so replay does not enumerate a different audience. An alternative current-membership rule is legitimate only if stated with a defined enumeration/evaluation boundary.

Job identity is `(event_id, recipient_id, channel)` under the chosen scope. Save page jobs and progress atomically. With an external broker, commit page outbox intents and checkpoint locally, then relay. If publication succeeds but the sent marker is lost, republishing is allowed; consumers deduplicate the effect under the same stable job identity. External providers may require their own stable reference or UNKNOWN reconciliation. A job ID alone is not a transaction across the broker and provider.

Five million recipient jobs/s is the source-rate × audience calculation. It rules out waiting for all recipient writes in the source request under ordinary latency expectations and motivates paged asynchronous expansion with measured capacity. It does not determine a machine count. A hybrid feed merges materialised and source results by stable event identity with consistent ranking and visibility, avoiding duplicate delivery during a policy transition.

### 6C model: continuation versus historical view

Cursor tuple is `(10:04, d7)`, the last returned item. The descending next-page predicate is `(created_at, event_id) < (10:04, d7)` with identical filters and sort. Use an index such as `(tenant_id, recipient_id, created_at DESC, event_id DESC)` when those leading equalities match the access path. Retrieve one extra row for `has_more`, but do not use that extra row as the cursor boundary.

After d10 inserts before page one, offset three can return d7 again because positions shifted. The keyset boundary does not shift with the preceding insert. A timestamp-only boundary cannot distinguish records sharing 10:04. An item with mutable rank can still cross a keyset boundary, and a deletion can shorten the next page. Re-authorise, validate cursor signature, tenant/user, filter hash, sort version and expiry. Encoding alone is not integrity protection.

For exact historical composition, retain a source snapshot or immutable result generation and bind every page to it. A timestamp cutoff does not freeze in-place row updates. Define snapshot expiry and an explicit restart/export failure, not an unnoticed switch to current data. Current permission checks still prevent disclosure after revocation; if the product needs a privileged audit export, that authority must be separately established rather than inferred from an old cursor.

### 6D model: three identities, one explicit conflict policy

The local transaction saves the edit and pending mutation a17 before displaying device-local success. The service later validates permission and atomically stores a17's result, accepted object v6 and change intent. A's lost-response retry sends the same a17/content and returns v6. It does not generate a second edit.

B's b22 is a different edit based on v5. The server detects a changed current version and applies the chosen rule: for files, preserve a conflict copy and return both identities; for a structured record, merge only fields and combinations validated by domain rules. A server-order LWW policy can be suitable for a preference if overwriting is acceptable and communicated. Device time cannot establish causal observation. A vector can detect concurrent histories under its protocol but still does not decide which edit the user wants.

The account pull cursor 121 records progress through committed server changes, not whether b22 read object v6. Apply pulled data and new cursor together locally. Reset from a snapshot/change boundary while keeping the pending queue; rebase or surface conflicts with the original mutation IDs/base versions. Outside the supported dedupe horizon, preserve sufficient identity evidence, reject as too old or use an explicit recovery process; do not assume absence means a new operation.

For the last seat, two convergent counters or two merged “reserved” flags can still over-allocate. The service needs the authoritative conditional allocation/rights protocol. CRDT convergence is valuable for supported data types but not a universal proof of business safety. A cancelled document/meeting also needs a declared tombstone and restore rule rather than silent resurrection.

### 6E model: candidate search is not permission authority

Use index candidates to find IDs, then verify current resource/tenant permission before returning protected title, snippet, facets or autocomplete content. A stale v11 grant cannot override source v13 revocation. If current evidence is unavailable, omit the protected content or fail closed under the declared contract. An old index snapshot is not a permanent permission grant.

For indexing, atomically compare source versions at the sink; a late v11 or snapshot row cannot overwrite v12/v13. Preserve deletion markers/version barriers long enough to reject old replay. Engine-local sequence numbers and source versions are separate. A successful write may precede search refresh; an empty queue can coexist with a quarantined document or missing partition. Verify source version, search-path visibility and per-partition progress separately.

For G2, establish a supported consistent source snapshot S with replay position P. Retain changes beyond P while backfill runs, apply them safely and record progress per partition. A scan followed by consuming “now” can omit modifications between a row's scan and stream startup. A late snapshot row cannot win against a higher source version. Deletes need the same ordering protection.

Cutover requires coverage through a chosen boundary, representative counts/IDs/versions/deletes, permission behaviour, relevance examples, query latency and absence or explicitly resolved poison gaps. Swap the serving alias/pointer atomically using supported expected-target semantics and verify per-action results. Continue change processing through cutover. Keep G1 current for rollback or replay it before reuse; switching back to a stalled old generation can leak stale/deleted data. If history expires before G2 catches up, restart from a safe bridge or restore from a retained archive; do not claim missing changes were applied.

R05 and M09 are answered by the snapshot-position bridge plus source-version condition. D06 requires both pipeline and query probes, quarantine accounting, per-partition progress and version reconciliation. M07 requires current permission before any protected field, not just a later download.

### 6F model: correction, recovery and deletion

Under the stated two-minute correction policy, e99 at event time 10:02 belongs to `[10:00,10:05)` and arrives while its correction state remains. Deduplicate e99, change count 10 to 11 and publish revision 2. Repeating e99 has no additional effect within the retained dedupe horizon. After online state cleanup, apply the declared repair stream or exclusion/incompleteness policy; do not pretend watermark progress proves no late event exists.

A coherent checkpoint ties input positions to aggregate state. Output revision 2 before progress checkpoint may be replayed: use a supported coordinated sink transaction or deterministic version/generation-aware upsert, so replay neither increments again nor replaces a newer result. A resumed G2 worker cannot overwrite G3 after G3 becomes authoritative for serving. The sink must enforce the generation/owner rule; a process-local check is not enough against pauses and races. A checkpoint explains recovery, while a watermark explains event-time progress under policy.

Top K: x totals 10, beating a and b at 6. Neither local top-one list contains x. Keep complete per-item aggregation at suitable owners, sufficient candidate/contribution bounds or an appropriate mergeable sketch with a stated error contract. If each complete score belongs to exactly one shard and scoring/tie-breaking is globally comparable, local Top K can supply candidates; that is a different partitioning assumption.

Deletion records authority, resource identity, version and scope, then tracks derived-target acknowledgements. A backfill or older event cannot defeat an installed versioned deletion barrier. Restore runs isolated, reapplies required deletion/permission evidence beyond the snapshot and validates before serving. Physical backup expiry can be later than active removal only under the actual policy. Keep minimal audit evidence without retaining the deleted sensitive payload. A disconnected device's erasure cannot be proven merely by deleting server rows.

## Model answers — pattern cards

| ID | Answer and boundary |
| --- | --- |
| Q01 | Committed update/history, its defined order/version and the client's durable applied state/cursor. Rebuild connection routing; resume after the applied position. |
| Q02 | Push can be a best-effort wake-up hint when timing/ordering limits are acceptable or recovery fetch supplies correctness. It may be delayed, collapsed, repeated or lost, so durable source state and cursor remain necessary. |
| Q03 | Retain a reproducible audience boundary and progress; commit deterministic recipient jobs/intents with checkpoint. Re-enumeration is safe only with deduplicated creation and consumer effects. |
| Q04 | Publication snapshot excludes later joins; a declared later/current evaluation may include them. Record the rule and boundary, and apply current permission before delivery. |
| Q05 | Clock order is not causal ancestry and device clocks are untrusted. Base versions or a suitable vector expose observed history; the product still selects a conflict rule. |
| Q06 | The local application of the selected change batch and its resulting durable cursor. Retry before commit; continue after commit. Preserve pending edits separately. |
| Q25 | Compare retained per-document source version with authority, with sink acknowledgement evidence. If “searchable” is required, verify refresh/query-path visibility and scope; queue lag alone is insufficient. |
| Q26 | Build a new generation from a supported snapshot/stream bridge, apply versions and tombstones, validate catch-up and query/permission behaviour, then perform and verify an atomic serving-pointer switch. Keep rollback freshness explicit. |
| Q27 | Membership follows occurrence time rather than arrival/processor clock. Watermarks, allowed lateness, duplicates and correction policy become explicit, with state and replay costs. |
| Q28 | Partition partial work, but preserve enough score evidence. Complete per-item score ownership can make local Top K candidates sufficient; split counts may require more candidates or aggregation. Approximate sketches need declared error. |
| Q29 | Equal timestamps or ranks otherwise share an ambiguous boundary. Include a unique tie-breaker, matching query order and strict continuation predicate. |
| Q30 | Reproducible exports or historical views can justify snapshot retention, cursor lifetime and reset costs. Ordinary moving feeds may prefer current keyset traversal with explicit update semantics. |
| Q31 | Required aggregates and lineage, unresolved outcomes, identity/replay evidence, tombstones, recovery checkpoints and policy/audit information may outlive raw detail. Retention depends on each promise, not one universal TTL. |
| Q32 | Track a durable versioned deletion workflow across target generations, retry and reconcile, and prevent older rebuild/replay from recreating it. Include restore and backup-expiry policy before claiming the relevant completion scope. |

## Model answers — transfers

### Calendar

Meeting authority records cancellation as a new version/tombstone. An offline location edit from an older base cannot silently resurrect it. Return a conflict or an explicit permitted restore workflow; preserving the user's unsent edit does not grant permission to publish it. Mutation ID recognises retry, base version exposes cancellation conflict and pull cursor locates other server changes. A cursor-expired reset installs a snapshot/change boundary while retaining local pending operations. Recheck organiser/attendee permissions before showing current protected information; an old invitation copy is not an eternal grant.

If title and location edits can merge, state which combinations remain valid and how the new version is produced. Cancellation versus edit needs its own rule even if ordinary disjoint-field edits merge. Trace the crash before and after both server acceptance and client apply. That is the same mechanism in a changed product, not a request to reuse the file story verbatim.

### Inventory

Search stock and popularity are advisory projections with measured freshness. Final purchase performs an authoritative conditional reservation against current stock/rights. A delayed or stale search hit never authorises overselling. Purchase event identity prevents duplicate contribution; a refund is a distinct event with its own business meaning and correction relationship. Event time and lateness determine which window changes, while versioned output makes recomputation safe. Rebuild source-derived stock/search from a snapshot/change bridge and popularity from retained raw events or an explicitly sufficient summary. State which repair is impossible once its evidence expires.

### Export

Create or select a retained snapshot/result generation with an identified source boundary and deterministic order. The signed cursor binds generation, scope, filters, sort tuple, version and expiry. Each next page uses that same generation, avoiding changes caused by concurrent source updates. Re-authorise protected fields under the current access contract. If revoked access makes the original export impossible for this caller, return the declared denial/partial-export outcome rather than exposing it through the old snapshot. If the snapshot expires, fail explicitly or require a new export identity; do not splice current rows into the old result.

## Delayed reconstruction

Tomorrow, draw the weakest boundary without notes. Several days later, change the domain and move the crash. Adjust timing to actual recall; these intervals are practical suggestions, not measured optimal spacing. Reconstruct the mechanism rather than repeatedly rereading its name.

| Marker | Question it answers | Not interchangeable with |
| --- | --- | --- |
| Event/mutation ID | Is this the same logical operation or contribution? | Position or permission |
| Object version | Which source state does this value describe? | Account-wide progress |
| Ownership epoch | Which authority generation may mutate this resource? | Automatically installed fencing |
| Pull cursor | Which server changes are durably applied locally? | Base version for an edit |
| Stream checkpoint | Which state and input progress can recover together? | Event-time completeness |
| Watermark | How far has event time advanced under the policy? | Proof no late event exists |
| Result generation | Which computation or snapshot defines this view? | Current permission |

For every marker, name the actor that checks it and the atomic boundary that makes the check effective. That final step distinguishes a diagram label from a defended architecture.
