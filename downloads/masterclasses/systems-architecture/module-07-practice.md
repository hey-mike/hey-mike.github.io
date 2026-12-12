# Module 7 — Reliability, security and safe evolution workbook

First attempt the incident sequence, then uncover its model checks. The guided sequence is estimated at 40 minutes; the additional recall and changed-domain drills are later work. These are author estimates. This workbook teaches an operational proof, not a product checklist or a guarantee of interview success.

H denotes the supplied Systems Architecture Handbook; C denotes its Practice Companion. Original IDs remain traceable: F06, estimation D3, Q43–Q50, R05, adversarial D05/D06/D07 and M07–M10. Estimation **D3** and adversarial **D03** are different source inventories; this workbook's zone calculation is estimation D3. The source's failure-study score is preserved, without turning it into a hiring verdict.

## Fixed examples and boundaries

N0: authenticated producers create one-recipient mobile-push intents and query status. 20M logical creates/day, assumed 5x short peak, 1 kB logical payload, 90-day operational retention. No email, SMS, campaigns or device-display guarantee. Durable acceptance is 99.9% of valid authorised in-policy creates over rolling 30 days; p95 acknowledgement below 200 ms is separate. Provider acceptance within 120 seconds applies to 99% of accepted eligible notifications, with provider outages counted. UNKNOWN is not known failure. Replay identity retention is its own contract. One-zone durability requires the chosen commit/recovery protocol.

The room-reservation system, 100k-tenant/20-cell system and 20k-writes/s replication example are separate illustrative cases. Do not silently import their scope or numbers into N0.

## Guided incident prompts — 40-minute first attempt

### 1. Page on the user promise — 5 minutes

H pp.52–54. N0 has 2% eligible-create errors over both the last hour and five minutes. Use its 99.9% acceptance objective. Calculate burn and, under constant eligible traffic, the fraction of the 30-day budget consumed by one hour at that rate. Apply the illustrative 14.4x threshold to both windows.

The last five minutes then fall to 0.05% errors while the hour remains at 2%. Should this fast-burn rule still page? Separately, 8% of accepted, eligible notifications in the measured cohort missed provider acceptance within 120 seconds. Describe the continuing incident and the evidence needed to clear it. Explain why neither timed-out requests nor overload rejections may disappear from the population merely to improve the chart.

### 2. Estimation D3 — Lose an equal-capacity zone — 5 minutes

C pp.25/28; H pp.84–85. Three equal zones operate at 70% each. One fails; assume transferable work and proportional utilisation. Calculate the required survivor utilisation and say what decision it forces.

Now use a chosen safe survivor ceiling of 70%. Derive the normal operating ceiling under the same toy assumptions. State why actual tests still need skew, warm-up, pool/connection limits and useful throughput. Independently assess a three-voter shard with one voter per zone. Does its remaining majority solve the capacity problem?

### 3. F06 — The new region lacks a confirmation — 12 minutes

C pp.41–42/47; H pp.161–164, 189–192. Region A confirmed room R. When A becomes unreachable, B's candidate authoritative reservation history is missing this acknowledged confirmation. B's asynchronous search copy is also stale and shows the room free, but search staleness alone does not establish missing authoritative history. B's processes are healthy.

1. Can B confirm the same room/interval after DNS or the ownership directory is changed?
2. Draw complete-history evidence separately from exclusive-authority/fencing evidence.
3. Define what happens to confirmation availability while either gate remains unproved.
4. State what search may still return and how a client retries the original request.
5. A returns with its old epoch. How does the protected resource treat it?
6. Variation: the business now explicitly accepts losing recent confirmations after disaster. Which invariant changes, and what customer-facing repair obligations follow?

Add an operator decision: who declares promotion safe, what durable phase/evidence is recorded, what overrides are allowed under the contract, and what user-facing pass conditions prove RTO?

### 4. D06 / Q47–Q48 — Repair one tenant — 8 minutes

C pp.21, 35/53; H pp.168–170. An index silently dropped updates for tenant t-8 for three days. Reconciliation finds source D=v12 and index D=v10. A normal consumer writes v13 before the repair applies v12.

Sketch a repair job containing scope, source boundary, version/identity, dry run, checkpoint, rate/concurrency control, pause condition and audit. Predict the v12 write's outcome. Explain how to distinguish a missing index record, an older version, an extra/orphaned record and an unknown provider effect. How do you prevent a search rebuild from resending an already-completed notification?

### 5. R05 / M09 — Bridge snapshot and live writes — 10 minutes

C pp.21, 30; H pp.54–57. A new index is built from a consistent snapshot at checkpoint P=500. It contains D=v7. D commits v8 at 501 while copying continues; the old snapshot row may arrive after the v8 event.

Draw the source-supported snapshot/checkpoint bridge, retained changes, version-aware target mutation and durable progress. Move the crash after the target write but before checkpoint persistence. Move another failure to expiry of the needed retained log. Explain both outcomes and recovery options. Then add a delete and show how a late snapshot row is prevented from resurrecting it.

## Additional prompts — later independent attempts

### M07 — Permission through a stale derived view

C p.30; H pp.50–52, 134–136. A user loses access at 10:00. At 10:01 the index still contains a title/snippet and cached allow flag. The user's JWT remains cryptographically valid. Decide what may be returned and what evidence must be checked before disclosure. Define the boundary for requests already in flight at revocation. Explain why mutual TLS, a tenant-qualified key and a signed URL are different controls.

### D05 / Q49–Q50 — A hot tenant and a global configuration outage

C pp.21, 35/53–54; H pp.171–173. 100,000 tenants occupy 20 cells equally by tenant count. One cell hosts 40% of requests. A customer in it saturates a shared queue; then the global control plane becomes unavailable.

Calculate count impact and request impact separately. Identify controls for per-tenant rate, concurrency, queued work and hard storage budget. Which shared dependencies could turn a cell failure into a global outage? State which existing operations can continue under cached configuration, which changes stop, and what happens when authority/permission validity expires. Describe a safe large-tenant move and a canary rollout whose global feature flags cannot bypass staging.

### M08 / D07 — Old code meets new meaning

C pp.21, 30; H pp.54–57. New writers repurpose a field, remove the old representation and change the entity's event ordering key. Old consumers and retained events still exist. An incident triggers binary rollback.

Explain why rollback can fail even if deployment tooling works. Replace the plan with expand, compatibility period, captured backfill, validation/canary, cutover and eventual contract. Include old-writer behaviour, historical message defaults, meaning changes and order across old/new partitions. Name the point where old-code rollback becomes invalid and a possible forward recovery.

### M10 — What makes a restore rehearsal pass?

C p.31; H p.57. A base backup exists, one required log segment is missing, decryption keys are unavailable to the restore role, and a restored worker immediately begins sending notifications. The database process starts in ten minutes. The stated RTO is fifteen minutes for useful service.

List the missing recovery prerequisites, isolate external effects and define pass conditions for state, permission/deletion evidence, operation identity, user journeys and useful capacity. Which measurement establishes RPO exposure? Which proves RTO? Why are equal row counts and process uptime insufficient?

### Original pattern recall pairs

C p.35 questions; pp.53–54 model checks.

| ID | Pattern | Prompt |
| --- | --- | --- |
| Q43 | 22 Regions | Who may write during a region-to-region partition? |
| Q44 | 22 Regions | Which exact accepted user data may be lost under the replication choice? |
| Q45 | 23 Dependencies | Which dependency failures may fail open? |
| Q46 | 23 Dependencies | Why are retries at every layer dangerous? |
| Q47 | 24 Recovery | How can one tenant be replayed without disrupting everyone else? |
| Q48 | 24 Recovery | What prevents repair overwriting a newer target record? |
| Q49 | 25 Tenancy | What percentage of tenants can one cell failure affect? |
| Q50 | 25 Tenancy | How can a global control outage avoid becoming a global serving outage? |

For each answer, change one condition: the old region is isolated but alive, a provider key expired, a permission source is unavailable, a cell's lease expires, or a rollout changes stored meaning irreversibly. A claim must survive the changed boundary, not only the original wording.

## Stop before the answers

For F06, score invariant, durable facts, mechanism and failure/trade-off at 0–2 each. Zero is missing/incorrect, one partial, two a concrete correct trace. Source study anchors: 0–3 reconstruct, 4–5 close the gap, 6–7 test another failure, 8 transfer. Other exercises can use the same evidence questions without claiming a universal scoring instrument.

## Model checks

### 1. Burn and continuing delivery failure

The allowed failure fraction is 0.1%. At 2%, burn is 20x; with constant eligible traffic one hour spends `20/720 ≈ 2.78%` of a 30-day budget. Both 1 h and 5 min exceed 14.4x, so the illustrative fast rule pages. At 0.05%, the short window falls to 0.5x, so that rule stops firing even while the hour remains elevated. Other slower or correctness rules may still apply.

Eight percent late exceeds N0's 1% allowed late fraction. Provider freshness remains broken after acceptance recovery. Compare arrivals, useful completions, retries, provider limits and oldest eligible age; recover with bounded replay, preserved identities and honest UNKNOWN handling. Clear the incident through the same completion/freshness evidence, not 202 responses alone. Keep denominator and timeout treatment predeclared; an overload rejection of otherwise eligible work is not retroactively invalid traffic. Varying request counts require actual count-based budget accounting, not the constant-traffic shortcut.

### 2. D3 and the independent quorum question

Survivors require `70%×3/2 = 105%` each, beyond the assumed capacity. Reserve usable headroom, reduce admitted pressure or raise verified survivor capacity. For a chosen 70% safe survivor ceiling, normal load is at most `70%×2/3 ≈ 46.7%` under the toy model, before skew/warm-up margins. The equation is not a substitute for a representative failure test.

One voter per zone leaves two of three after one-zone loss, potentially enough for the protocol. Correct durable history, communication and eligible leadership remain required. This quorum fact does not create missing compute/I/O capacity. Spare compute likewise cannot repair missing votes or histories. A 10x burst or cold-cache refill can exceed both the normal and recovery budget; admission must bound the work actually accepted.

### 3. F06: two gates, no routing shortcut

B may not confirm the same interval under the original strict contract. The missing confirmation makes its candidate authoritative history incomplete; the separate stale search result is not the proof of that gap. Changing DNS also does not stop A from writing if it is merely isolated. Prove both complete accepted history through the required boundary, including request/result identity, and exclusive current authority enforced where writes commit. A fresh directory epoch that the resource has not installed is not a fence.

The promotion controller persists phase and evidence. It recovers/catches up and validates history, establishes old-owner exclusion and new authority, verifies useful readiness, then activates routing. While either gate is unproved, strict confirmations remain unavailable or pending. Search can remain explicitly advisory/stale, with current permission filtering; it does not grant a booking. A client retries with its original identity and finds the same accepted result after authoritative recovery. Old A is rejected under its obsolete epoch and rejoins only after reconciliation; failback is another controlled transfer.

If the business accepts losing confirmations, the no-loss accepted-booking invariant has changed. Define loss exposure/RPO, detection, notification, refunds/rebooking, competing claims and reconciliation. RTO states restoration of correct permitted user operations at a specified useful load, including capacity and dependencies. The operator's identity/override reason is audited, and any override changing the safety promise requires the explicit changed product contract rather than a hidden force-promotion assumption.

Sharper phrasing: “A healthy standby is not yet an eligible writer. I need complete confirmed history and exclusive installed authority. Until both are proved, search can degrade but confirmation stops.”

### 4. Conditional one-tenant repair

Persist t-8, selected keys/time range, source snapshot/log boundary, transform version, original identities, checkpoint, rate/concurrency limit, operator and audit. Dry-run classifications first. Use dedicated/bulkheaded low-priority recovery capacity and pause when user-facing latency/error/freshness or dependency saturation crosses the chosen guard. A paused/restarted job repeats idempotently within the same scope.

At application time, an atomic target version condition finds v13 and refuses to replace it with v12. Reload or investigate; a prior v10 observation was not a lock. Missing/older derived records can be regenerated from the valid source. Extra records require deletion/tombstone and snapshot evidence; an inconsistent scan can mistake a new record for an orphan. Compare versions within one entity/history. Unknown provider outcomes require supported lookup, original operation identity and policy, not an invented failure.

A search rebuild should have external effects disabled. Replaying a notification as new business work can send twice; retain original effect identity and known outcome, and respect provider key scope/expiry. A seven-day replay is not protected by a 24-hour provider key. Reconciliation may need manual/product resolution when neither idempotent retry nor reliable outcome evidence exists.

### 5. Snapshot/stream bridge and race

Use the source protocol to obtain a consistent snapshot and change position P with a defined no-gap relation. Retain all required subsequent committed changes while copying. Snapshot D=v7 at P=500 and event D=v8 at 501 are both covered. Conditional source-version application ensures v8 wins even if the old snapshot row arrives last. A versioned deletion/tombstone rejects resurrection by that old row.

After target apply but before progress commit, restart can repeat the event. Target identity/version and progress semantics make that repetition safe. If required log retention expires before catch-up, the saved checkpoint cannot recreate missing input: obtain a new consistent snapshot/bridge or another complete retained source. Monitor source disk/retention pressure throughout. An offset chosen only after an uncoordinated scan leaves a window of lost updates, even if final counts happen to match.

### M07: authorisation before disclosure

The service must withhold revoked titles/snippets unless current permission evidence authorises disclosure under the declared boundary. A valid JWT establishes intended protected claims, not perpetual access to D. Check issuer/audience/time/type/cryptography and bind identity to tenant/resource/action. Mutual TLS protects/authenticates the channel, while tenant-qualified keys express data scope; neither replaces permission.

Define concurrent revocation precisely: for example, decisions beginning after revocation commit observe it, while previously authorised in-flight responses follow a separately stated policy. A periodic cached allow is not immediate-revocation evidence. Repair stale index state afterwards, but do not let eventual repair be the disclosure guard. A previously issued signed URL has its own effective-expiry/revocation rules and may remain reusable; stronger revocation needs a supported mechanism, shorter capability life or an authorising gateway.

### D05 / Q49–Q50: tenant and control isolation

Each cell holds `100,000/20 = 5,000` tenants, 5% of count; the stated hot cell holds 40% of requests. Shared routing/auth/storage/configuration/key services can produce wider impact than either cell-local figure. Use scoped admission for rate and concurrent work, bounded per-tenant queues/fair scheduling and an authoritative hard-budget mechanism. An asynchronous usage dashboard cannot allocate the final strict budget safely.

Cells use validated local versioned configuration for routine existing work only while the relevant authority/security/policy contract remains valid. Control changes, provisioning or new grants requiring fresh authority pause. Expired leases and permission decisions without required freshness fail closed. A cached map never grants indefinite ownership. Reconcile returned configuration and reject stale owners; tenant movement transfers complete history and installs a new authority boundary before routing changes become valid.

Canary representative cells and stage configuration/flags as well as code. A global flag applied everywhere can bypass the cell containment promise. Dedicated placement isolates an extreme tenant but costs capacity efficiency and operational effort; it does not remove that tenant's own strict-key limit.

### M08 / D07: compatibility and ordering

The old binary can misinterpret new persisted meaning or require a deleted field. Deployment rollback did not revert data/events. Expand first, deploy readers/writers with explicit old/new behaviour, choose one authority/derivation rule during mixed operation, capture concurrent changes while backfilling, validate meaning and versions, canary, cut over, and contract only after supported consumers, retained events and rollback windows permit removal.

Optional event fields need defaults; renamed/repurposed meaning needs a new representation/version; removal waits for all relevant message/read obligations. Moving an entity to another ordering partition does not preserve one total order automatically. Use a transition barrier or explicit source sequence/epoch and duplicate/gap handling across old/new paths. A feature flag does not repair incompatible stored semantics. Once old interpretation is no longer valid, use a tested forward fix/reconciliation or a separately proven data migration, not an unsafe old binary.

### M10: restore evidence

The process starting is not sufficient. The chosen recovery point requires a compatible base backup, complete required log/WAL chain and valid timeline, decryption keys, appropriate software/schema/configuration, identity/permission data and usable capacity. Restore in isolation; disable outbound effects and production credentials/routes that could repeat notifications or charges.

Verify known acknowledged records and operations, constraints, source versions, deletion/permission state, deduplication outcomes and representative read/write journeys. Counts/checksums help, but equal counts can hide wrong records and cannot alone prove business invariants. Measure actual recovered point/exposure against RPO and time until useful permitted service/capacity against RTO. Missing required logs or keys means the proposed recovery path cannot yet satisfy its target. Rehearse repair/failback and record evidence, not just backup creation timestamps.

### Q43–Q50 answer anchors

| ID | Complete answer |
| --- | --- |
| Q43 | Only current authorised owners/quorum may perform the protected writes. If true multi-writer operation is allowed, conflict semantics are part of the product; strict reservations cannot silently become last-write-wins. |
| Q44 | Identify accepted records after the last safely recoverable position and the specified failure exposure. Observed lag is evidence, not the RPO objective. Synchronous acknowledgement changes latency/availability and must actually cover the regional failure. |
| Q45 | Optional degradation can fail open only when skipping it preserves the accepted invariant and risk budget. Current permission and strict financial/reservation checks require their evidence or explicit refusal. |
| Q46 | Nested retries multiply attempts, consume deadlines and worsen dependency overload. Use deliberate retry ownership, bounded attempts/shared budget, backoff/jitter and safe operation identity. |
| Q47 | Tenant/key/time scope, dry run, original identities, checkpoint, bounded dedicated capacity, pause guards and audit; the target mutation remains conditional. |
| Q48 | Atomic comparison and mutation based on comparable authoritative versions/epochs. A prior read, count match or timestamp alone is insufficient. |
| Q49 | Count assigned tenants relative to total, then separately measure traffic/critical-journey impact and shared dependencies. Equal tenant counts do not imply equal risk. |
| Q50 | Valid local versioned configuration and independent serving paths avoid a synchronous global lookup. Continue only within authority/permission validity, stop unsafe changes and reconcile on recovery. |

## Changed-domain transfer

1. **Reservation → storage quota.** New region has all visible files but lacks active reservations. It must not grant the last shared bytes. Recover committed usage, reservations, entitlements and original results, and establish exclusive allocation authority. File completeness alone is insufficient.
2. **Search repair → billing projection.** Rebuild in a mode that cannot charge a customer. Preserve event identity and authoritative amount/version. Investigate conflicting or missing source evidence before mutation; a successful projection write is not permission to execute a payment.
3. **Cells → job pools.** One tenant's long jobs must not consume every slot. Bound concurrency and queue pressure, schedule fairly and preserve durable job/epoch/result state. A separate queue without separate bottleneck budgets may still share the outage.
4. **Schema migration → entitlement change.** Mixed consumers must interpret old/new limits consistently. A downgrade does not authorise deleting accepted user data blindly; define admission, reservation/finalisation and repair semantics under a versioned entitlement.

## Manual review log

Next session: reconstruct the weakest boundary. About a week later: use a changed domain without notes. Several weeks later: combine it with an unfamiliar capacity or geography constraint. These are suggested manual intervals, not automatic scheduling or permanent-retention claims.

| Date / prompt | Read | Explained unaided | Applied to changed case | Recalled later | Missing boundary / retest |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

End with a 90-second operational recap: affected user promise, detection, refused unsafe action, allowed degradation, restoration evidence and one remaining trade-off.
