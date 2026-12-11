# Module 2 — Storage practice workbook

**Revision:** `storage-v1` · **Prepared:** 11 December 2026

Allow about 30 minutes for a first attempt and 12 minutes for review. Pause, draw and revise freely. This is a guided architectural exercise, not a coding task or a timed mock interview. Write your own response before reading the model answers below.

## The two scenarios

**N0 notifications:** authenticated producers submit one-recipient mobile-push intents and query status. Email, SMS, campaigns, cancellation and proof of device display are outside the initial scope. Use 20 million logical creates/day, an assumed 5x short peak, 1 kB logical payload and 90 days of operational retention. Acceptance is 99.9% of valid, authorised, in-policy creates over a rolling 30-day window, with a separate p95 acceptance latency target below 200 ms. Provider acceptance is 99% of accepted eligible notifications within 120 seconds; provider outages count. An acknowledged intent must survive one zone failure under the specified replicated-commit and recovery protocol.

Keep one notification identity per `(tenant_id, idempotency_key)`; the same key with different content is a conflict. Preserve `ACCEPTED`, `RETRY_WAIT`, `UNKNOWN`, `PROVIDER_ACCEPTED` and `FAILED` as distinct notification states. Unknown provider outcome is not proof of failure.

For this exercise only, add an **internal authorised recipient-history query**. This is an operational access pattern, not a new end-user API or a broadcast feature. The exact client retry horizon remains a decision; 90-day operational retention does not determine it automatically.

**F1 file upload:** a separate user uploads a 4 GB video over an unreliable connection. Transfers can resume. Bytes stay private and provisional until a verified immutable version becomes durably visible through authorised metadata. This is not a change to N0's payload or scope.

## Blank evidence sheet

| Question | Your evidence |
| --- | --- |
| What is one logical operation? | |
| Which four N0 records must survive? | |
| What are their primary identities and relationships? | |
| Which creation changes belong in one supported transaction? | |
| What does the transaction still not prove about a zone failure? | |
| What are the status, history and due-retry access paths? | |
| What ordering does the history cursor retain? | |
| Which proposed index did you reject, and what work does that avoid? | |
| Which store property matters more than its brand? | |
| What is the hottest owner's workload? | |
| Which invariant limits sub-partitioning? | |
| What does the F1 finalisation transaction commit? | |
| What happens after its response is lost? | |
| What prevents cleanup racing finalisation? | |
| What would your first operator alert detect? | |

### A. Model the operation and query paths

Sketch Notification, Idempotency, Outbox and DeliveryAttempt. Include tenant ownership, stable IDs and enough attempt evidence to distinguish a known refusal from a lost provider response. Mark which record is the authority for each decision.

Write three queries in ordinary language: direct status lookup, recent recipient history and due retry discovery. Give each query its equality prefix and ordering. State the cost of the index and what remains outside its guarantee. Explain why a search result cannot decide whether an unresolved provider operation is safe to repeat.

### B. Test the partition decision

First derive N0's average and peak logical create rate. Then use this explicitly hypothetical evidence: a representative owner safely performs 500 complete N0 create transactions/s, with the intended indexes and replication enabled; one tenant contributes 60% of the peak. Four owners exist.

Compare fleet average with that tenant's load. Would adding four more owners solve tenant-only placement? If you split the tenant's independent notifications, explain how the request's idempotency key still routes to one atomic creation boundary. Name the read or transaction that becomes harder.

### C. Move the failure

For F1, first assume the exact immutable bytes have passed verification and the metadata transaction has committed, but its response is lost. A completion retry and cleanup inspect the same old session. Explain the correct outcome for both.

Now move the crash before metadata commit. Draw two orders: the finaliser wins first; or the cleaner conditionally claims the expired unfinalised session first. Label the surviving records, the user-visible state and what the losing actor must do. Move a cleaner crash between its abandonment claim and object deletion, and show how cleanup resumes.

Close with a 90-second explanation of source of truth, an access choice, the busiest owner, the publication boundary and an accepted cost.

## Model answers — compare after your attempt

The following is one defensible response, not a mandatory schema or a universal database choice. Alternative designs must preserve the same stated promises and make their costs inspectable.

### A1. Authoritative data and the creation boundary

| Record | Identity and illustrative fields | Why it exists |
| --- | --- | --- |
| Notification | PK `(tenant_id, notification_id)`; recipient, immutable accepted payload, state, version, timestamps | One accepted logical intent and its justified progress |
| Idempotency | Unique `(tenant_id, key)`; request hash, notification ID, stored logical result, retention policy | A repeated create can find the same identity and detect changed content |
| Outbox | PK `(tenant_id, event_id)`; notification ID, source version, publish state | Recoverable dispatch intent committed with creation |
| DeliveryAttempt | PK `(tenant_id, attempt_id)`; notification ID, stable provider reference, state/outcome, retry time, timestamps | Multiple attempts can belong to one notification; uncertainty remains observable |

In this illustrative schema, attempt IDs are also unique across the service. References include tenant and notification ID so their relationship cannot accidentally cross tenants. The service still authorises every operation; a tenant column is not an access-control implementation. Where the chosen store supports foreign keys, define the relationship as an enforced constraint; otherwise state how integrity is enforced and reconciled.

The intended local creation transaction binds the unique tenant/key and hash to `n-104`, inserts its Notification and inserts its Outbox event. An application-level “check whether K exists, then insert” outside an atomic constraint can race with another request. The exact constraint/isolation and concurrent-retry proof belongs to Module 3. The schema identifies that obligation; it does not discharge it.

A database commit must also meet N0's specified replication/recovery contract before acceptance is acknowledged. Local durable logging, a nominal transaction or three named replicas is not enough evidence by itself. For this module, name the unproved boundary rather than pretending a table design handles a zone failure.

Before calling a provider, persist the attempt's stable identity and recoverable state. If the call times out, keep `UNKNOWN` until supported lookup, same-identity retry or reconciliation resolves it. A stale search copy that says `FAILED` cannot prove absence of the effect. A local duplicate-create rule does not establish exactly-once phone display.

### A2. Access paths and store choice

| Query | Candidate path | Qualification |
| --- | --- | --- |
| Status for authorised tenant and ID | Primary key `(tenant_id, notification_id)` | Use authoritative state or an explicitly contracted freshness path |
| Recipient history, newest first | `(tenant_id, recipient_id, created_at DESC, notification_id DESC)` | Equality on tenant/recipient narrows the slice; the ID breaks timestamp ties |
| Due retryable attempts | `(state, next_retry_at, attempt_id)` or a scoped ready-work structure | Restrict to scheduled retryable state; a bucketed design adds its bucket to the prefix |

The history cursor retains both timestamp and notification ID and applies the corresponding descending boundary. That avoids ambiguous ties. It does not supply a snapshot across concurrent changes. The due-work index discovers candidates but does not assign exclusive execution; claims, attempts and duplicate-safe effects remain separate mechanisms.

I would initially evaluate a relational serving database because the related creation records, unique binding and ordered queries fit its supported transaction/index model. I would verify actual isolation, constraint scope, replication settings and measured peak behaviour. A document or key-value design is also possible if it supports the required atomic group and access paths with an acceptable maintenance cost.

I would not add a full-text index to payloads without a search requirement. That avoids an unnecessary write/copy path. If operational search is later added, I would treat it as a derived serving copy with source versions, rebuild and current authorisation checks. Broad historical aggregates would be considered separately so they do not overwhelm the transactional path.

### B. Average capacity is insufficient evidence

Average logical creates: `20,000,000 / 86,400 ≈ 231/s`. Assumed peak: `231 × 5 ≈ 1,157/s`.

Four owners average `1,157 / 4 ≈ 289/s`. Under tenant-only placement, the busiest tenant alone needs `1,157 × 0.60 ≈ 694/s`. This exceeds the supplied hypothetical safe 500/s per owner even before adding other tenants to that owner. The workload and capacity units match: complete logical create transactions, including their storage maintenance in the benchmark. A raw row-write benchmark would require conversion first.

Eight owners would lower the average to about 145/s but leave this tenant near 694/s. Options include a larger measured owner, dedicated placement, bounded admission, or splitting independent entities while preserving correctness. Their acceptability depends on cost and the acceptance contract; rejected valid work must not be hidden from its measurement.

For entity sub-partitioning, one candidate derives a stable placement identity from tenant plus operation key and assigns the notification that same destination. The identity binding, notification and outbox then remain inside one supported local transaction. Validate key distribution and keep routing stable through retries. Recipient history may now require a separate derived serving index or fan-out across partitions, with explicit freshness and cost. This is a design candidate, not a claim that hashing automatically supplies the transaction or routing protocol.

A hot strict quota record cannot simply be salted this way: separate owners could each approve the same remaining budget. It needs a correct allocation/serialisation protocol or bounded throughput at one authority. Read hotspots and mergeable counters have different options. Safe handoff also needs final accepted history and resource-side fencing; a new directory entry alone does not revoke old writers.

### C1. Metadata committed, response lost

The immutable object version exists and was verified. The metadata transaction committed the FileVersion, current pointer, eligible session's completion result and outbox event. The lost response changes what the client knows; it does not undo the commit.

On a same-session completion retry, authorise the caller and return the recorded published version. Do not create a second version or overwrite newer state. Cleanup reads current authoritative state and references and skips this completed session/version. It cannot legitimately win an abandonment claim after publication already committed. An old timestamp does not change the result.

### C2. Crash before metadata commit

The verified object is provisional and not visible as an `AVAILABLE` file. Verification binds the exact immutable object key/version; it occurs outside the metadata transaction, and write restrictions prevent later mutation of that verified identity.

| Order | Conditional winner | What the other actor must do |
| --- | --- | --- |
| Eligible finalisation commits first | Transaction checks session and expected base version, then publishes version/pointer/result/outbox | Cleaner cannot claim the completed session; it skips the referenced object |
| Cleaner claims expired unfinalised session first | Durable transition to `ABANDONED` establishes the cleanup claim, with no winning publication | Finaliser fails its required eligible-state check and cannot publish the claimed bytes |

The cleaner waits for the defined safe window, checks current references and deletes only the exact unreferenced version. Persist cleanup progress so a crash after the claim can be retried. Repeated deletion must tolerate an already absent provisional object. Incomplete multipart transfers need abort/reconciliation as distinct work; an application expiry does not necessarily stop parts already in flight.

The two actors need atomic state checks in the metadata authority. “Both check the session before acting” is insufficient if the check and decision race. A grace period reduces premature work but is not the exclusion mechanism. If the product allows reusing bytes across versions or deduplication, extend the reference/claim protocol to protect all references before deleting; this exercise assumes one provisional version belongs to one upload session.

If a published pointer refers to missing bytes, report unavailable rather than a successful download, alert on integrity failures and attempt repair from a verified surviving copy under the failure model. That is a violated guarantee or exceeded failure model, not ordinary incomplete-upload cleanup.

### A sharper recap

“The operations determine four authoritative records. I keep the tenant/key binding, notification and outbox in one supported creation boundary, then use explicit attempt evidence for provider uncertainty. A tenant/recipient/time/ID index serves history, and due work has a separate bounded path. At the stated peak, a 60% tenant exceeds the illustrative owner capacity even when fleet average is low, so I must address that owner without breaking duplicate protection. For files, clients upload private immutable bytes directly; verification precedes conditional metadata publication. Lost replies return the durable result, while cleanup competes through the same session authority. I accept extra indexes, routing and reconciliation work where those mechanisms buy the required query or recovery property.”

## Transfer and delayed recall

At the next study session, hide the model and answer the question you found hardest. About a week later, change the failure or query. Several weeks later, apply the same boundary to a new domain. These are review suggestions, not a measured optimum.

1. **Report export:** bytes exist but the job is not `READY`. What authorises publication and cleanup? Model direction: immutable output identity, current job/attempt ownership, conditional result publication, durable retry result and coordinated orphan cleanup.
2. **Reservation history:** many reservations share a start time. What belongs in the cursor? Model direction: the full contracted sort boundary, including a unique tie-breaker; decide separately whether a snapshot is required.
3. **Telemetry ingest:** an LSM benchmark slows only after deletes and compaction accumulate. What evidence changes the engine choice? Model direction: sustained compaction/read/write amplification, headroom and recovery, not the product label.
4. **Tenant growth:** one tenant owns 40% of bytes but 1% of requests. What differs from the traffic hotspot? Model direction: measure storage, cache fit, compaction, backup and migration time; a request-rate remedy does not follow from byte share alone.

Record the precise missed boundary, your corrected explanation, the changed prompt and the date of a later independent attempt. A completed reading unit or a familiar answer does not establish retained mastery or interview success.

## Source provenance

Adapted from the supplied *Systems Architecture Handbook*: pp.9, 20–25, 36, 59, 64–66, 79–80, 118–123, 130–133, 176–180 and 194–196; *Systems Architecture Practice Companion*: mechanism prompt M05 on p.30, pattern questions Q15–18 and Q23–24 on pp.34 and 50–51, and transfer/evidence guidance on pp.56–62. The combined exercise, schema IDs, 500/s capacity assumption, 60% tenant scenario and conditional cleanup elaboration are authored teaching material. Public technical references are linked in the module's source section.
