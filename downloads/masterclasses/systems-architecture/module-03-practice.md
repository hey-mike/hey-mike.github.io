# Module 3 — Concurrency, replication and ownership workbook

Use this workbook with the eight Module 3 lessons. The first guided lab is estimated at 40 minutes; transfer and delayed recall are later attempts. These are author estimates, not deadlines. Read the prompts, draw your trace and keep the model section covered until you have committed to a prediction.

Sources are the supplied Systems Architecture Handbook (H) and Practice Companion (C). F01, F03, F05, Q33–Q34, Q39–Q42, R01, R04, R06, D03, M06 and T01 retain their canonical identities below. Adaptations expose protocol conditions rather than broadening the original guarantee. Reusing a focused check here is not a second independent demonstration.

## Working contract

Name the invariant, authoritative records, operation identity and exact step granting success. Separate received, persisted, committed, applied and acknowledged. For ownership changes, prove both accepted-history continuity and exclusive authority. A local transaction cannot roll back an external provider effect.

N0 remains one-recipient mobile push: 20M logical creates/day, assumed 5x short peak, 1 kB logical payload and 90-day operational retention. Authenticated producers create and query status; email, SMS, campaigns and proof of device display are excluded. Its 99.9% eligible-create durable-acceptance objective over 30 days and separate p95 acceptance below 200 ms differ from 99% of accepted eligible notifications reaching provider acceptance within 120 seconds. Provider outages count in that delivery population. One-zone durability requires the stated commit/recovery design. UNKNOWN is not FAILED, and record retention is not automatically an idempotency replay horizon.

## Prompts — attempt before answers

### F05 / R01 — Both transactions pass their own check

C pp.20, 40–41, 47; H pp.27–30, 146–148. Allow 10 minutes.

Doctors A and B start ON; at least one must remain ON. Each transaction reads both rows in a stable snapshot and sets only its own doctor OFF.

1. Draw reads, writes and commits that leave both OFF without a direct row-write conflict.
2. Why does “the database uses MVCC” not decide whether this can commit?
3. Give two fixes and identify the shared predicate each protects.
4. A serializable transaction aborts. Which work must be retried?
5. Add an email sent before that abort. What can retry repeat outside the transaction?

Changed-domain retest: two warehouses jointly must retain at least 10 units. Both transactions read total 11 and remove one unit from different warehouse rows. Does CAS on each individual row protect the combined rule? Draw the counterexample or proof.

### F01 / D03 — Was the acknowledged write safe?

C pp.21, 38, 45; H pp.32–35, 193–197. Allow 12 minutes.

A, B and C form a fixed three-voter Raft-style group. A leads in term 8; one-node crash and disks honouring required sync are in scope. C may lag. A receives operation R at index 991, sends it to B and replies. The trace does not say whether B persisted or A committed/applied.

1. Identify every missing fact needed to justify success.
2. Redraw a safe result boundary for the current-term command.
3. A fails; B has committed 991 and C is at 990 in the same history. May C simply become leader?
4. After valid commit the response is lost. Which identity/result must survive a retry?
5. Is repeating Put harmless for every increment, append or conditional mutation?
6. A new leader finds an older-term entry on a majority. Does counting those copies alone establish commit under Raft?

D03 variation: the A→B link stalls. Compare local-only with majority-backed acknowledgement. Then isolate A from B/C while old clients still reach A. State writes and linearizable-read behaviour on each side. Keep unavailable voters in the configured denominator.

### F03 / R06 — The store has not seen the new token

C pp.21, 39–40, 46; H pp.43–45, 155–157. Allow 10 minutes.

A holds token 41 and pauses. B obtains 42 from a quorum-backed coordinator. The store still records `highest_seen = 41`.

1. A resumes and writes first. Can 41 pass a rule rejecting only lower-than-highest tokens?
2. Draw the installation and acknowledgement barrier B needs before relying on A's exclusion.
3. What is atomic and durable at the resource?
4. What stronger protocol is needed if every post-lease-expiry write must fail immediately?
5. The worker also emails through a provider that does not validate epochs. Is that effect fenced?
6. R06: distinguish the requirements for an eligible new log leader from rejecting the old process at a downstream resource.

### R04 — A lagging status replica

C p.21; H pp.35–38, 158–160. Allow 4 minutes.

A write returns `(shard 17, generation 3, position 991)`. The replica received through 992 but applied through 989; the client requires read-your-writes with 40 ms left. Explain allowed paths and failure response. Now the replica applies 991, but a different current leader has completed 995. Has the token proved linearizability? What if a cache has a global consumer watermark 995 but this object remains at 989?

### M06 — When does a short lock beat CAS?

C p.30; H pp.30–32, 146–148. Later 5-minute attempt.

A hypothetical CAS attempt needs 5 ms computation. In a deliberately independent model, conflict probability is 2% for normal keys and 80% for a hot key. Calculate expected attempts per useful success, state omissions and design a representative measurement. Sketch a short-lock account quota reservation; identify work outside its critical section.

### Pattern recall — both questions in each pair

C p.35 prompts; pp.52–53 model checks.

| ID | Pattern | Prompt |
| --- | --- | --- |
| Q33 | 17 Contention | When does optimistic concurrency become a poor choice? |
| Q34 | 17 Contention | Why should a lock not be held while calling an external payment service? |
| Q39 | 20 Coordination | Why is a lease without resource fencing insufficient? |
| Q40 | 20 Coordination | What may a minority partition safely do? |
| Q41 | 21 Consistency across copies | How can read-your-writes work without routing every read to the leader forever? |
| Q42 | 21 Consistency across copies | What makes a derived store rebuildable? |

Give each a 30-second explanation, then change one condition: a hot tenant, a 30-second provider stall, coordinator/store epoch disagreement, a stale cache entry despite a global watermark, or expired history during rebuild.

### T01 — Image scheduler transfer

C p.57. Later 10-minute attempt.

Image jobs can run for 30 minutes; workers can pause for minutes and resume. An old completed job must not overwrite a newer result. Draw workers 41/42, authoritative job/epoch, provisional object storage and result publication. What is durable before execution, and where is stale publication rejected?

Curveball: 41 uploads an object before its result update is rejected. Avoid exposing old output or leaking provisional objects indefinitely. Move the failure to after 42's metadata publication but before its response. What must retry and cleanup do?

### Ownership handoff — changed-boundary synthesis

H pp.197–199; authored transfer of F01/F03. Later 10-minute attempt.

S owns partition 17 at 41. T has a snapshot P=900 and replayed through 990. S acknowledges R at 991. The controller maps to T, then crashes without fencing S. Identify two independent defects. Replace the trace with a pause-at-cutover protocol: final accepted cutoff, applied watermark, identity/result continuity, resource barriers, stale routing and restart. T later accepts 992; explain why returning to S requires another ownership transition.

## Stop before the model checks

For F01/F03/F05, score invariant, durable facts, mechanism and failure/trade-off from 0–2 each. Zero means absent/wrong; one partial; two a concrete correct trace. Companion anchors: 0–3 reconstruct, 4–5 close the missing boundary, 6–7 test another failure, 8 transfer domains. This is study evidence, not a hiring verdict.

## Model checks — reveal after attempting

### F05 / R01

Both read A=ON/B=ON; A writes A=OFF, B writes B=OFF; a model detecting only direct row conflicts permits both commits. The rule is a predicate across rows. MVCC explains version coexistence; isolation/enforcement rules decide whether this outcome is allowed.

Serializable enforcement may abort one transaction so committed outcomes match a serial order. Restart all reads and the decision. Alternatively materialise an authoritative on-call count in a common Shift record: an eligible ON-to-OFF transition conditionally decrements the count only while count > 1, advances the shared version and updates the doctor in one transaction. Every relevant writer maintains both facts together. Competing departures now write the same invariant record; the loser observes a failed condition or a serialization conflict and retries the whole decision. A suitable supported schema constraint can also work if it expresses the rule.

An unchanged guard-row lock alone does not refresh a Repeatable Read snapshot: a waiting transaction can acquire the lock and still see both doctors ON. A lock-only alternative must specify fresh-read semantics, such as Read Committed with all writers taking the common lock and a separate authoritative predicate read after acquisition. Locking only each doctor's row remains insufficient. The shared-row update is the main fix here because its write-conflict boundary is explicit.

The email survives database abort. Defer recoverable intent until commit and use an external-effect protocol for duplicate/unknown outcomes. For warehouses, both read total 11, both distinct-row CAS operations succeed, and total becomes 9. Use a shared budget boundary, suitable serializable transaction or equivalent constraint. Independent budgets require safe prior allocation, not two copies of the same spare unit.

Sharper wording: “Both writers rely on one predicate but change different rows. I make that predicate participate in the conflict boundary and retry the whole aborted decision.”

### F01 / D03

Missing facts: required stable persistence at A and B; entry eligibility for commit; committed prefix; applied result; independent placement for the stated failure; and valid future elections preserving committed history. A memory receipt and replica count prove none of those by themselves.

For this current-term command: A persists term-8/index-991, B persists and acknowledges, A establishes the required durable majority, commits and applies, stores the operation/result in replicated state, then replies. After A fails, stale C cannot obtain B's vote in the simple history. B can form a majority and bring C forward. General eligibility compares last log term then index and relies on the full log protocol; choosing the largest file or passing a health check is different.

A lost reply creates client uncertainty, not rollback. Retain stable operation ID, hash and result. Repeating one narrow same-value overwrite may be harmless; an increment, append or CAS result can change. An older-term entry cannot be directly committed by majority counting alone under Raft; committing an eligible current-term entry establishes the preceding prefix. R+W>N is not that protocol.

When the link stalls, local-only success can lose accepted data if its sole durable copy is lost. Majority-backed acceptance waits or returns an honest timeout/failure before granting success. After partition, only the qualifying majority can commit. The minority does not redefine three voters as one, and ordinary local reads can miss newer majority writes. Explicit stale reads can continue only under a separate allowed contract.

Sharper wording: “I acknowledge after the current-term command is durably committed and its result applied. Election rules preserve that history; the same operation identity resolves a lost response.”

### F03 / R06

Before installation the described store can accept 41 because its floor is still 41. B must install authenticated 42 at every relevant resource, wait for the required durable acknowledgement and then rely on rejection of lower tokens. Comparison and mutation must be atomic; the authority floor must survive the stated failures. A caller cannot invent a high token to claim ownership.

Highest-seen fencing excludes old authority after installation, not necessarily immediately at nominal lease expiry. The stronger promise needs current-authority validation at commit or a protocol with explicit timing/validity assumptions. Reading a coordinator then writing unconditionally relocates the race. The email does not enforce the token, so requires provider-supported identity/lookup, reconciliation or an explicit loss/duplicate policy.

R06 joins separate proofs: the new log leader has every committed entry; downstream protected effects reject stale authority at their own boundary. Consensus log authority does not automatically fence everything its process can contact.

Sharper wording: “The old process can remain alive. The resource rejects 41 after installing 42, with the epoch check atomic with the protected publication.”

### R04

Applied 989 does not include dependency 991. Wait within the 40 ms deadline, select an adequate copy or use a proven authoritative path; otherwise disclose pending/unavailable. Received 992 is insufficient. Maintain shard/history scope across migration.

Applied 991 can satisfy the client's dependency yet miss later completed 995. Linearizability additionally needs current authority and adequate state. A global cache watermark does not prove successful application to this object; check its equivalent source version or bypass it.

Q41's source mentions temporary leader affinity/stickiness. The required condition is catch-up evidence, not elapsed wall time. A chosen path must prove the dependency; a fixed delay cannot guarantee a replica caught up during a partition or lag spike.

### M06

The toy `1/(1-p)` gives about 1.02 attempts at 2% and 5 at 80%: roughly 5.1 ms/25 ms computation before I/O and waiting. It excludes correlated contenders, changing load, storage saturation, scheduling and tail latency. Compare useful completions/s, retries per success, per-key conflict distribution and p99 under the same representative workload.

A short-lock reservation takes the common account lock, evaluates `used + reserved + n <= limit`, creates an upload-session-bound reservation, increments reserved bytes and commits. Upload, provider calls and user interaction remain outside. Whole-transaction retry preserves the stable session identity. A hot strict account still has a local throughput ceiling.

### Pattern-recall checks

| ID | Required reasoning |
| --- | --- |
| Q33 | Conflicts waste material capacity or make latency unpredictable; compare short locks, serial ownership and admission through useful-completion evidence. No universal percentage threshold is assumed. |
| Q34 | External delay consumes locks/connections and blocks contenders, coupling provider failure to database health. Persist intent, commit, call outside the lock and reconcile uncertainty. |
| Q39 | Expiry does not stop a paused owner. The resource atomically rejects stale authority after its required installed/current-authority barrier. |
| Q40 | Explicitly allowed non-authoritative/stale reads or safe work may continue. Conflicting authoritative writes or self-election outside the configured protocol may not. |
| Q41 | Propagate a scoped dependency; serve only applied adequate state, wait or disclose failure. Affinity and elapsed time alone are not proof. |
| Q42 | Complete source snapshot/change history, versioned transformation, checkpointed rebuild, duplicate/old-event handling, reconciliation and safe cutover. Expired history requires a new valid snapshot or other recovery source. |

Later 6.4/7.7 teach Q42's complete rebuild protocol. A derived store is not rebuildable because it is named a cache: deletion, authorisation and schema changes also must survive reconstruction.

### T01 model and calibration

Persist job identity, current epoch, eligible state, attempt identity and accepted result. Each attempt writes a provisional immutable object version. Reassignment establishes epoch 42 and the required resource barriers. Publication checks current epoch and state atomically with the exact verified version and completion result.

Worker 41 can compute/upload again but cannot publish after the guard excludes it. Its bytes remain product-invisible. Cleanup finds aged unreferenced attempts, checks authoritative references and coordinates with finalisation before deleting exact versions. A grace period is insufficient by itself.

After 42's publication but before its reply, retry returns the same durable completion/version and cleanup skips it. Before publication, either eligible finalisation wins or an authoritative abandonment claim prevents it. This transfers Module 2's object/metadata race to execution ownership.

| Calibration | Evidence |
| --- | --- |
| Weak | “Distributed lock and retry” without durable identity, protected epoch or failure trace. |
| Acceptable but incomplete | Durable jobs and lease reassignment, but no demonstration of resource-side exclusion of a paused worker. |
| Strong | Durable epoch/attempt/result; atomic publication guard; repeated execution versus one accepted result; staged bytes/cleanup; external-effect limitation. |

This compares reasoning quality for the prompt, not measured hiring outcomes.

### Ownership handoff

Defect one: catch-up was observed before the final accepted write. Defect two: the source remained able to write. A new map proves neither complete history nor authority.

Persist migration intent, snapshot P and stream later commands/results. Establish a durable source cutoff, resolve/order in-flight writes, and record final C=991. Apply and validate all accepted commands and operation results through C at T. Install 42 at all target protected boundaries. Activate T only after source exclusion and target completeness. Stale S requests reject/redirect; R replay at T returns its original result. Preserve token lineage or route dependencies through a path that proves them.

A restarted controller reads durable migration phase and verifies the next phase's evidence; copy success is not activation. After T accepts 992, returning to S requires transferring that history, excluding T and installing fresh authority at S. Keep retained source data fenced while it remains a recovery asset.

## Delayed recall and evidence log

Next session: redraw the weakest boundary unaided. About a week later: change domains and failure point. Several weeks later: combine it with capacity or regional constraints. These are suggested manual intervals, with no automatic schedule or permanent-memory claim.

| Date / prompt | Read | Explained unaided | Applied to new case | Recalled later | Missing boundary / next retest |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

Finish: “My biggest missing boundary was ___; the next trace will test it by ___.”
