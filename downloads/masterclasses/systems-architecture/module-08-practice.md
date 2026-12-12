# Module 8 — Complete design studios and interview workbook

Revision `synthesis-v1` · 11 December 2026

This workbook completes the handbook's seven worked systems. Each model is a coherent architecture with a scoped contract, interfaces, records and placement, deciding estimates, four paths, a substantial deep dive, failure recovery, trade-offs and a recap. Read the prompt and contract first. Make your own attempt before opening the model. The models explain one defensible design under stated assumptions; they are not the only acceptable answers.

## How to use the studios

The default required route is **S01 File storage and device sync → S02 Multi-channel notifications → S05 Key-value store** after Modules 1–7. S03 Scheduler, S04 Reservations, S06 Event log and S07 Shared quota are complete extension studios. The two-device shared-quota failure remains required in Module 5 even if you do not attempt the full S07 studio.

Allow a separate session for each complete attempt and comparison. The Module 8 practice unit's 45 minutes covers one focused reconstruction, not all studios. After guided comparison, close the model and retest the same mechanism with a different failure point. Later run two unseen 60-minute mocks in different families. This is a practice sequence, not a measured minimum time or a promise of permanent memory or hiring success.

| Studio | Primary source | Hard boundary | Default route |
| --- | --- | --- | --- |
| N0 | H59–61; C10–16 | Durable intent versus provider effect | Guided composition |
| S01 | H176–180 | Verified bytes, metadata visibility and durable sync cursor | Core |
| S02 | H181–184 | Fan-out identity and unknown external result | Core |
| S03 | H185–188 | Deterministic occurrence and fenced job publication | Extension |
| S04 | H189–192 | No overlapping confirmation after regional failover | Extension |
| S05 | H193–199 | Replicated commit, current authority and safe resharding | Core |
| S06 | H200–205 | Retained append versus consumer effect/checkpoint | Extension |
| S07 | H206–212 | Hard shared budget, charge/release race and entitlement version | Extension; failure lab required |

All arithmetic uses the stated system's own inputs. Decimal kB/MB/GB/TB mean powers of 1,000; KiB means 1,024 bytes. The handbook often sketches a day as 100,000 seconds; use 86,400 when selecting a threshold. A brief peak is not a whole day's volume.

## Guided case N0 — Complete one-recipient push service

**Attempt.** Design durable mobile-push creation and status. Explain what success certifies and what happens if the provider accepts but its response disappears. Keep email, SMS, campaigns, billing and proof of device display out of scope.

<details><summary>Complete N0 model</summary>

### Contract and deciding pressure

The users are authenticated producers creating one-recipient mobile-push intents and authorised callers querying status. N0 has 20M logical creates/day, an assumed 5× short peak, 1 kB logical payload and 90-day operational retention. Acceptance availability is 99.9% of valid, authorised, in-policy creates over rolling 30 days; p95 acceptance below 200 ms is separate. Handoff freshness is 99% of accepted eligible notifications reaching `PROVIDER_ACCEPTED` within 120 seconds; provider outages count. Once accepted, an intent survives one zone failure under the specified database commit and recovery protocol.

The local invariant is one logical notification for one tenant-scoped request key and canonical request meaning. Provider-effect uniqueness is a different guarantee. An accepted record remains discoverable for delivery or honest terminal/pending status. Average creates are 231.48/s and assumed peak is 1,157.41/s. A single well-sized transactional group may be adequate, but benchmark the complete transaction, indexes, replication and hottest tenant. No vendor-independent throughput is inferred from those numbers. Logical payload growth is 20 GB/day and 1.8 TB for 90 days, before metadata, indexes, replicas, logs and backups. That quantity guides storage planning, not a claim of total physical footprint.

### Operations and data

`POST /notifications` receives `recipient_id`, small inline payload and `idempotency_key`; tenant comes from validated authorisation context. After the required durable commit it returns `202 {notification_id,state:ACCEPTED}`. A repeated key with the same request hash returns the original identity/result; different meaning is a conflict. Concurrent pending duplicates have a bounded wait or explicit retryable response. `GET /notifications/{id}` checks resource authorisation and returns state, updated time, last attempt and a justified outcome. States are ACCEPTED, RETRY_WAIT, UNKNOWN, PROVIDER_ACCEPTED and FAILED. The identity replay horizon must be specified separately from data retention.

| Record | Key and fields | Boundary |
| --- | --- | --- |
| Notification | `(tenant,id)`, recipient, accepted payload, state, version, timestamps | Authoritative intent and local outcome |
| Idempotency | unique `(tenant,key)`, request hash, notification ID, saved response | Same create transaction as Notification |
| Outbox | `(tenant,event_id)`, notification/version, publish progress | Same create transaction; stable event identity |
| DeliveryAttempt | `(tenant,attempt_id)`, notification, provider reference, unresolved/resolved outcome, retry time | Written before external call; evidence retained |

Start with ID lookup and indexed due retry discovery. An internal history query may need `(tenant,recipient,created_at,id)` ordering, but it is not an extra public N0 feature. Partitioning must keep the creation invariant local; introduce additional owners only after capacity and skew evidence require them.

### Four paths and the deep dive

Write: authenticate/authorise → validate → unique key arbitration → Notification + Idempotency + Outbox commit → acknowledge. Read: status lookup from the authoritative record or a copy with a disclosed freshness policy; never infer device display. Async: relay publishes committed intent; worker records/claims due work; provider quota and concurrency gate the call; the worker preserves a stable provider operation identity and commits its evidence conditionally. Repair: scan pending outbox and overdue work; reconcile UNKNOWN; quarantine malformed independent jobs; replay by tenant/time/ID at bounded rate.

The central failure is an external gap. Persist R7 and unresolved attempt A1, call the provider, and suppose it succeeds before its reply is lost. The local intent is certain, the external outcome is not. Supported same-key retry or authoritative lookup can resolve it; key scope and expiry must cover the attempt. With neither capability, expose a deliberate loss/duplicate/manual-review policy. A local transaction or queue cannot prove one external effect. A late response must still match the right operation/version before changing state.

Publication has its own gap: after broker acceptance but before `published_at`, relay restart repeats the same E7. Local effects require their unique processed identity and effect in one transaction before acknowledgement. That does not make the external provider part of the transaction. Four named boundaries remain visible in monitoring: durable acceptance, broker publication, local consumer effect and provider outcome.

### Failure, recovery and alternatives

An API crash after commit is recovered through the same key and durable outbox. A broker outage can be buffered in durable outbox storage only within a bounded capacity policy. A provider outage preserves accepted work, exposes pending age and can breach handoff freshness; do not remove it from the SLO population. A zone failure permits only an eligible history-preserving replica to take over, with current-authority enforcement. If required history/quorum is unavailable, pause acceptance rather than falsely acknowledge.

For N2, the separate one-hour overload variation at 1,000 arrivals/s and 500 useful provider completions/s builds 1.8M jobs; continuing N0 average arrivals of 231.48/s leaves 268.52/s net drain and about 6,703 seconds (111.7 minutes) to clear that backlog. A larger queue cannot preserve a 120-second freshness target for all that accepted traffic. Admission, priority and verified capacity are contract decisions; already accepted work is not silently deleted.

Choose asynchronous durable acceptance over synchronous provider coupling. Choose a task queue when only work distribution is required; choose retained log semantics when independent consumers need replay. Reject an unlimited retry loop because it can worsen the provider outage. Watch acceptance success/latency, oldest unpublished/pending age, useful completion rate, provider errors, UNKNOWN age and rejection rate. Recovery passes when accepted intent remains accounted for, the current provider backlog drains at a safe useful rate, and uncertainty is reconciled or explicitly owned.

**Recap.** N0 keeps create latency independent of provider execution by durably accepting one scoped intent and its dispatch obligation. The required replicated commit protects accepted history; stable identities and local effect transactions handle repeat attempts. Provider uncertainty remains explicit. We accept delayed completion and repair state, and measure provider capacity before promising recovery time.

</details>

## S01 — File storage and device sync

**Prompt.** Design upload/download, folders and metadata, resumable transfers, multi-device sync and offline edits. Preserve file versions and conflicts. Collaborative character editing, public-sharing graph and antivirus internals are outside scope.

**Contract to clarify.** Metadata p95 below 300 ms; a committed change reaches another online device within 30 seconds. A finalised acknowledged version and its metadata survive the stated zone failure. Strong per-file version checks, eventual cross-device propagation and no silent overwrite of concurrent offline edits. 2M active users × 5 sessions/day × 2 changes/session; 10% of changes upload a 5 MB object. These inputs belong to S01, not N0.

**Attempt evidence.** Draw a complete upload, a reconnect after gateway death and two conflicting edits from v5. State the exact finalisation/cleanup race and the cursor commit on the client before opening the model.

<details><summary>Complete S01 model</summary>

### 1. Requirements, invariant and pressure

The service accepts immutable file versions, resolves paths through metadata and propagates committed changes to devices. The central invariant is that a visible READY version points to the exact verified immutable object, and a stale edit cannot silently replace a newer version. A gateway connection is disposable. Every committed change that a device must apply is recoverable through a retained sequence or a snapshot route.

The activity assumptions give 20M metadata changes/day: 231.48/s mean and about 1,157/s at an assumed 5× peak. The source's 200/1,000 sketch is a rounded first pass. At 10% uploads, 2M objects/day × 5 MB = 10 TB/day logical ingress. A full day's average is about 115.7 MB/s of payload, before retries, replication or download traffic. The point of the estimate is to keep large byte transfer off application servers and choose object storage with direct signed transfer; it does not prove the metadata service needs sharding. Size retention separately and validate object-copy/erasure-code failure placement.

### 2. Interface and identities

`POST /upload-sessions {path,size,checksum,base_version,idempotency_key}` authenticates the user, authorises the destination and creates a stable session. It returns session ID, expected immutable target and bounded upload credentials. `POST /upload-sessions/{id}/complete {parts,checksum}` verifies the exact object then conditionally creates one FileVersion. Repeating completion returns that version. `GET /files/{id}` resolves current authorised metadata; `GET /files/{id}/versions/{v}` can obtain a short-lived signed download. The signed URL is a bearer capability until its effective expiry and may outlive a later metadata permission change; choose its lifetime accordingly.

`GET /changes?after=cursor&limit=500` returns an ordered batch and next cursor for one declared root/owner stream. `POST /mutations {device_id,mutation_id,object_id,base_version,operation,payload_ref}` names one offline operation. The mutation identity detects retries, the base version detects conflict and the cursor tracks received history. They are three different records, even if the client library carries them together.

### 3. Authority, schema and placement

| Record | Shape and invariant |
| --- | --- |
| FileMetadata | `(owner_id,file_id)`, parent/name, current_version, state; conditional version transition |
| FileVersion | `(file_id,version)`, immutable object key/version, size, verified checksum, author device |
| UploadSession | session ID, owner, destination/base version, expected bytes/checksum, object version, OPEN/FINALISED/ABORTED state, result version |
| Mutation | unique `(device_id,mutation_id)` under owner, request hash, base version, committed result or conflict |
| ChangeEvent/Outbox | source object/version, root partition, sequence or durable publish identity, tombstone |
| DeviceCursor | device/root, last applied sequence; stored atomically with the device's local batch |

Keep a file's current pointer, new version, session result and outbox in one supported metadata transaction. Parent/name uniqueness and moves may cross files; either choose a root/owner placement that supports those operations atomically or define their coordination contract. Do not claim arbitrary cross-owner folder moves are a local transaction. Objects are immutable and independently replicated; their keys are not temporary URLs. The change stream can be derived, but its retained history/snapshot bridge must satisfy device recovery.

```mermaid
flowchart TD
  D[Device] -->|Create session and complete| M[Metadata authority]
  D -->|Upload private immutable parts| O[Object storage]
  M -->|Verify exact object version| O
  M -->|Commit version and outbox| C[Change publisher]
  C -->|Retained changes| L[Change stream]
  L -->|Pull after durable cursor| D
  R[Repair worker] -->|Conditional session cleanup| M
```

### 4. Write, read, asynchronous and repair paths

Create a session before bytes move. The device uploads parts directly and can resume missing parts without replacing the logical session. An object-store complete response means assembled bytes exist under that store's contract; it does not mean the application file version is visible. Verify expected size/checksum and exact immutable version outside the short metadata transaction. A generic ETag is not assumed to be a whole-file checksum.

In the metadata transaction, check the session is eligible and its result not already finalised, compare the expected current file version, create FileVersion, advance the pointer, store the stable completion result and write the outbox. A conflict preserves both versions or returns a defined conflict-copy/merge outcome. Acknowledge only after the required metadata durability and verified object durability meet the failure contract. Download authorises metadata access and signs the exact committed version; a cache/CDN can serve immutable bytes without deciding file authority.

The outbox publishes duplicate-safe changes. A device reconnects to any gateway and asks after its own cursor. It applies a batch and advances the durable cursor atomically in its local database. If it crashes before that transaction commits, it replays the same batch safely; if after, it continues beyond it. If history expired, return an explicit gap/snapshot protocol, including the bridge from snapshot position to later changes. Never return an empty batch that disguises missing history as “up to date.”

Repair finds overdue sessions, unreferenced objects, stale derived indexes and lagging devices. A repair operation is scoped by owner/object/time and uses source versions. It must not overwrite a newer file version or delete bytes referenced by a committed version.

### 5. Deep dive: finalisation versus cleanup and offline conflict

There are two legitimate pre-commit orders. If finalisation wins its conditional session transition first, it records FINALISED and the visible version in the same metadata transaction. Cleanup's later OPEN→ABORTED claim fails and it leaves the object. If cleanup wins first by marking the still-unfinalised session ABORTED, finalisation cannot publish it; cleanup can then delete the exact provisional object. A slow “check unreferenced, then delete” without that shared guard is unsafe because finalisation can occur between the two actions. A lost finalisation response does not reopen the race: replay reads the committed session result and returns the same version.

For offline editing, devices A and B both start from v5. A commits mutation M1 producing v6. B's mutation M2 still names base v5. The server's conditional pointer change fails; it does not compare unreliable device timestamps and silently install B as newest. For an opaque file, store B's immutable content as a conflict copy with an explicit relation to its base, or ask for a user resolution. A type-specific deterministic merge can be chosen when its semantics are justified; a CRDT/OT label alone does not make arbitrary binary files mergeable. Replaying M2 returns the same conflict outcome, rather than creating endless copies.

### 6. Failure adaptation, operations and alternatives

Gateway death loses only connections; reconnect resumes from the durable cursor. A zone failure is safe only if both object and metadata stores' named durability placement/protocol cover it; otherwise the finalisation guarantee was unsupported. A READY pointer to missing bytes is a correctness incident: investigate durable versions, restore from trusted copies and avoid returning a false successful download. A provisional object with no committed version is recoverable waste, a different failure class.

A 10× viral download calls for versioned CDN serving and bounded metadata/signing traffic, with permission/URL-expiry rules intact. A hot folder's metadata rate may require better placement or admission; adding object bandwidth does not fix a serial rename invariant. Watch metadata latency/error, finalisation failures, change age versus 30 seconds, orphan bytes, checksum failures and oldest disconnected-device history risk. Recovery drills verify a finalised acknowledged version after zone loss and a device convergence trace after cursor replay.

Alternatives: proxying all bytes simplifies one entry point but wastes API bandwidth and couples failures; immutable direct upload adds finalisation/cleanup complexity but isolates byte scale. Last-writer-wins is simple but violates the no-silent-overwrite requirement for opaque concurrent edits. Full collaborative editing is excluded because its transformation/merge semantics would dominate the hour. A snapshot on every reconnect avoids retained replay but can be expensive and still needs a consistent change bridge.

**Recap.** We keep authoritative file versions in a conditionally updated metadata store while immutable bytes travel directly. Verification precedes the durable version/outbox commit, and a shared session guard orders finalisation against cleanup. Devices resume through a durable sequence and atomically apply state with their cursor. We accept eventual propagation and conflict handling to preserve committed versions and offline work.

</details>

## S02 — Multi-channel notification platform (N4)

**Prompt.** Accept push, email and SMS notifications for one recipient or a bounded audience. Support preferences, fan-out, provider calls, retry, status and scoped repair. Provider internals and a campaign-authoring interface are excluded.

**Contract to clarify.** N4 receives 50M notifications/day with an assumed 5× short peak and an illustrative mean of three recipient/channel jobs per request. Creation p95 is below 300 ms; 95% of normal-priority notifications are handed to providers within one minute. Durable acceptance must survive the named API/broker/worker/provider outages. Define the eligibility and parent-versus-job success population explicitly. N4 is separate from N0's numbers, channels and SLOs.

**Attempt evidence.** Trace a fan-out restart, an opt-out during backlog and a provider success with a lost response. Then hold SMS unavailable for two hours. Preserve accepted work and explain the user-visible SLO consequence.

<details><summary>Complete S02 model</summary>

### 1. Requirements, invariant and useful rates

One accepted notification creates a recoverable obligation, and a given logical recipient/channel job is not accidentally recreated by a restarted fan-out. The provider effect has its own separate capability-dependent guarantee. Membership, preference and opt-out timing are product choices: we choose an audience snapshot at creation for reproducible expansion, plus a current opt-out check before an actual send where policy requires it. Retain the versions/reason explaining both decisions. Do not use an old audience snapshot as permission to ignore a newer mandatory revocation.

For the parent-level one-minute objective, this model measures the time from acceptance until all required eligible recipient/channel jobs reach provider acceptance. Also publish per-job/channel timing and explicit policy skips; do not redefine the population after an outage to hide misses. If the interviewer instead wants a per-job objective, agree it before capacity/availability analysis. Creation availability and handoff latency remain separate.

Exact average accepts are 50M/86,400 = 578.70/s, with about 2,893.52/s at 5× peak. Three jobs per request yield about 8,680.56 peak jobs/s before retry amplification. The source's 500/2,500/7,500 is a first-pass sketch, not capacity headroom. Channel mix and audience tail determine actual provider budgets: a mean of three cannot justify admitting an unbounded million-recipient request. Bound or separately schedule large audiences and rate-limit fan-out creation itself.

### 2. Interfaces and authoritative records

`POST /notifications {idempotency_key,audience,channels,template_id,payload,priority,deliver_after}` validates producer authority, audience bounds and template compatibility. It returns `202 {notification_id,state:PENDING}` only after durable local acceptance. Duplicate meaning returns the original identity; a changed hash conflicts. `GET /notifications/{id}` returns parent and per-channel progress with last-update timestamps, distinguishable pending/unknown/permanent-failure/policy-skip outcomes. `POST /replays {scope,dry_run,max_rate}` is an authorised operational interface, not a public unbounded resend button.

| Record | Identity and important fields | Correctness obligation |
| --- | --- | --- |
| Notification | tenant/id, request hash, audience snapshot, payload/template version, priority, state | Accepted request and source policy evidence |
| Request binding | unique `(producer,key)` under tenant, original result | Atomic with creation/outbox; producer identity maps to authorised tenant |
| FanoutProgress | notification, audience version, next page/range, completion state | Resume without changing the chosen audience |
| RecipientJob | unique `(notification,recipient,channel)`, preference evidence, state, next attempt | Stable logical job across replay |
| DeliveryAttempt | job/attempt, provider, stable provider reference, outcome/timestamps | Persist before call; distinguish UNKNOWN |
| Outbox | event identity, source object/version, publish state | Committed intent remains discoverable |

Place creation records in one supported transaction, generally by tenant/notification ownership. Fan-out jobs can be partitioned by stable job hash once the source snapshot and deterministic key make partial expansion recoverable. Commit each page's job creation and progress atomically when supported; otherwise advance the checkpoint only after job writes are durably complete and make replay safe through uniqueness. A checkpoint that skips uncreated jobs is a correctness defect.

```mermaid
flowchart TD
  P[Producer] -->|Durable create| N[Notification authority]
  N -->|Committed intent| F[Fan-out workers]
  F -->|Deterministic jobs| Q[Channel queues]
  Q -->|Bounded claims| W[Channel workers]
  W -->|Stable reference| V[Providers]
  R[Reconciler] -->|Resolve unknown and replay safely| N
  R -->|Query supported outcome| V
```

### 3. Four paths and audience correctness

The write path authorises the producer, resolves the accepted payload/template and audience semantics, arbitrates the request key, and commits Notification plus binding plus outbox. The read path exposes operation state and aggregate/per-channel summaries; derived summaries are labelled with freshness and never used as sole evidence that a provider did or did not act.

The asynchronous path first expands the fixed audience in bounded pages. Jobs use notification/recipient/channel identity; restarting a page creates only missing jobs. It then dispatches by channel, tenant and priority with separate provider-specific concurrency and retry budgets. Preferences are checked at the promised time; a newer mandatory opt-out blocks the call and records a policy decision. The worker persists an unresolved attempt before leaving its transaction, calls the provider under a compatible reference where possible, and conditionally records returned evidence.

Repair separately handles unpublished source events, partially expanded audiences, overdue jobs, unknown provider outcomes and poisoned payloads. A replay scope retains original job/event identity and rate limits both enqueue and effects. A fan-out rebuild should not blindly use current membership if the accepted contract fixed membership at creation. A provider replay after key expiry must use reconciliation or an explicit revised risk policy.

### 4. Deep dive: local uniqueness and remote ambiguity

Suppose F creates page 10's jobs but crashes before checkpointing page 11. On restart it revisits page 10; unique recipient/channel identities suppress duplicate local jobs. If membership changed, the retained snapshot still defines the original audience. If a current opt-out applies, sending is separately suppressed at the worker. These are two policies, not contradictory definitions of one timestamp.

A worker sends job J to SMS provider with operation R. The provider accepts it; the reply disappears. J becomes UNKNOWN, not a known failed delivery. Same-provider keyed retry is safe only within documented scope/retention, and reliable lookup needs authoritative negative semantics. Failing over immediately to a second provider can duplicate the message because that provider does not share the first one's key memory. A global local key cannot force two external providers to coordinate. Use supported reconciliation or admit the explicit duplicate/loss trade-off for the channel.

The parent aggregate must reflect partial progress: push may be accepted, email retrying and SMS unknown. “Notification failed” is too imprecise if an operator might then resend all channels. Persist each channel's evidence so repair targets only the unresolved obligation.

### 5. Curveball: SMS is down for two hours

Open the SMS circuit according to error evidence, bound retries and preserve accepted jobs. Push/email have separate pools/queues and keep their safe capacity. New low-priority SMS can be visibly rejected or deferred under an agreed admission contract; already accepted work is not silently discarded. Do not claim the original one-minute objective survives a two-hour provider outage. Show the breach and status honestly, and keep admission/rejection metrics alongside accepted-work freshness.

Estimate recovery from channel-specific useful rates. If SMS arrival rate is a constant illustrative 2,000 jobs/s and capacity is zero for 7,200 seconds, 14.4M SMS jobs accumulate. With a verified post-recovery useful capacity of 3,000/s and continuing 2,000/s intake, net drain is 1,000/s and takes 14,400 seconds (four hours). These added figures are a separate curveball scenario, not inferred from the unspecified channel mix. If actual recovered capacity merely equals ongoing arrivals, the backlog never drains. Half-open probes establish health; a controlled ramp protects the provider from a recovery storm.

### 6. Operations, alternatives and recap

Monitor parent and per-channel handoff age, useful sends/s, provider error and timeout rates, retry amplification, audience expansion age, DLQ age and oldest UNKNOWN. A recovery pass includes no lost accepted jobs, no duplicated local jobs after replay, a justified provider outcome or owned uncertainty for each unresolved call, and independently healthy channels remaining useful during SMS failure.

A synchronous all-channel request couples creation to the slowest provider and is rejected for this latency contract. A single shared worker pool is simpler but lets an SMS outage consume push/email capacity. A retained log can serve independent analytics/search consumers, but does not remove per-channel work state or provider ambiguity. Always-stored fan-out speeds status and delivery recovery but costs jobs/storage; pull-time fan-out may suit very large audiences at different delivery semantics. Here the bounded accepted audience and deterministic expansion make the chosen recovery argument tractable.

**Recap.** N4 commits accepted notification intent once, expands a defined audience into stable recipient/channel jobs and executes under channel-specific budgets. Local identity prevents repeated job creation; external outcome remains governed by provider evidence. Separate pools preserve unaffected channels during SMS outage. We accept asynchronous status, retained recovery state and explicit freshness misses while protecting already accepted work.

</details>

## S03 — Distributed job scheduler

**Prompt.** Schedule immediate, delayed and recurring independent jobs with status, retry, cancellation and durable results. Workflow DAGs are outside scope. Handlers may be attempted more than once.

**Contract to clarify.** 100M executions/day, about 100 new submissions/s average and 500/s peak, millions of recurring schedules. Normally start within one minute of intended time. Mean runtime 30 seconds; some jobs take one hour. Accepted jobs/occurrences survive the named zone failure. Tenant quotas, priority and cells prevent one producer starving others.

**Attempt evidence.** Show occurrence identity, schedule advancement and outbox; then pause a worker through lease expiry and make it finish after its replacement. Add a 10× starts spike without assuming infinite downstream capacity.

<details><summary>Complete S03 model</summary>

### 1. Scope, invariant and capacity boundary

The control plane manages job submissions, schedules and policy; the data plane discovers due work, dispatches and executes it. One recurring schedule can produce many executions, so submissions/s is not the worker capacity input. The invariant is that accepted execution obligations remain discoverable, and only the current authorised owner can publish one visible terminal result for a job. At-least-once attempts remain possible and their external effects require compatible handlers.

The source's 100,000-second sketch yields 1,000 starts/s and 30,000 simultaneous jobs at 30 seconds. Refining gives 1,157.41 starts/s average and approximately 34,722 active jobs under stable mean conditions; an assumed 5× peak gives 5,787.04 starts/s. A sustained peak at the same mean duration would imply about 173,611 active jobs before headroom. These are workload consequences, not a recommendation to launch that many machines: measure task CPU/I/O, memory, multiplexing and provider limits. Slow tails and a one-hour job cannot be hidden by the mean.

### 2. Interfaces and storage

`POST /jobs {type,params_ref,idempotency_key,priority}` returns durable job identity; input parameters refer to immutable/versioned data. `POST /schedules {task_ref,recurrence,timezone,misfire_policy}` creates a versioned schedule. `PATCH /schedules/{id}` uses an expected version and states which future occurrences change. `GET /jobs/{id}` exposes queued/running/succeeded/failed/cancel-requested state and progress timestamps. `POST /jobs/{id}:cancel` requests cancellation at defined safe boundaries; it does not erase irreversible effects.

| Record | Fields | Atomic check |
| --- | --- | --- |
| Job | tenant/job ID, input version, state, priority, deadline, result reference | Conditional state/epoch transition |
| Schedule | schedule ID, rule, named zone, version, next instant, bucket/hash shard | Expected version and current due instant |
| Occurrence | schedule/version/intended instant, job ID, dispatch state | Unique deterministic occurrence |
| Shard ownership | shard, epoch, owner, expiry | Installed authority before protected mutation |
| Job ownership | job, current epoch, expiry, heartbeat | Check with checkpoint/result commit |
| Checkpoint | job/input version, stage/range, durable artifacts, cursor | Only safe completed work may advance |
| Outbox | stable event/job identity and source version | Same transaction as accepted obligation |

Schedules use time buckets plus hash shards to bound due scans. Job records and their local effect identity are partitioned by tenant/job, while cells contain independent queues and execution pools. Large tenants can have dedicated cells when their load justifies the cost. A global control-plane outage must not require every established worker to synchronously fetch policy if it can continue safely under valid cached authority/policy; new placement and invalid authority-dependent operations pause.

```mermaid
flowchart TD
  A[Jobs API] -->|Accept job or schedule| S[Durable state]
  D[Due scanners] -->|Occurrence plus next time plus outbox| S
  S -->|Committed dispatch intent| Q[Ready queues]
  Q -->|At-least-once attempts| W[Workers]
  W -->|Fenced checkpoint and result pointer| S
  R[Reaper and repair] -->|Recover expired claims and pending intent| S
```

### 3. Four paths

Immediate submission commits the Job=QUEUED record, client binding and outbox before acceptance. A due scanner reads bounded indexed candidates under valid shard authority. For each, it conditionally creates the occurrence, advances next instant and writes outbox atomically. It does not execute the job while holding a schedule claim. Publication can repeat with the same occurrence identity.

The read path queries authorised durable job state and labels derived metrics as estimates. A queue delivery lets a worker attempt a conditional job claim, increment/install its epoch and begin. Heartbeats renew that epoch only while it remains current. Checkpoints refer to immutable input and durable intermediates. Worker completion verifies output and commits one result pointer only under the current epoch and allowed job/cancellation state. A lost queue ACK causes another delivery that returns the already committed terminal result.

Repair scans unpublished occurrences, queued jobs not dispatching, expired claims, too-old checkpoints and abandoned staged outputs. A resumed claim must not restart an irreversible effect with a new logical identity. A sweeper can rebuild dispatch from durable work state; the queue is not the sole record of acceptance.

### 4. Deep dive: paused owner, staged result and cancellation

A at epoch 41 saves chunk 60 and pauses. B's reassignment installs epoch 42 at the authoritative job resource, then resumes from the durable checkpoint. Merely receiving token 42 from a coordinator is insufficient if the job store still accepts 41. B stages result V2 under its own immutable attempt path, verifies it, and conditionally commits V2 with epoch 42. When A later stages V1 and asks to publish at 41, the store rejects it. Old output is unreferenced, not an accepted result.

If A had committed a terminal result before the handoff installs 42, B must observe the terminal state and avoid a second publication. A job's lease expiry is not by itself proof that all earlier writes failed. The state machine needs one ordered arbitration point. If every write after expiry must be rejected immediately, add current-authority/expiry validation at that commit, with an appropriate clock/coordination contract.

Cancellation persists a request and defines whether it can prevent only uncommitted publication or also trigger a separate compensating deletion. The result commit checks this rule atomically. Cleanup cannot simply see “not referenced” and later delete: it claims an abandoned attempt under a guard that excludes successful publication. Long job duration does not require a one-hour lease; short renewable claims support quicker recovery, with durable checkpoints limiting lost work.

### 5. Time and recovery semantics

Store recurrence in a named time zone, resolve each intended instant and specify missing/repeated local-time policy. An occurrence identity includes the selected edit/version semantics so schedule modification cannot accidentally duplicate an old intended run. After downtime choose skip, coalesce or catch-up. Retain intended time for start-delay measurement and cap catch-up so overdue background jobs do not starve current critical work. “Normally within a minute” needs a defined eligible population and outage treatment, not a hidden exclusion after the fact.

A scheduler zone failure allows other nodes to resume due shards only under the valid ownership protocol. Deterministic occurrences suppress duplicate local creation; worker effect safety remains separate. Job execution can be repeated after lost progress, so external calls must use a stable step/provider identity or explicit uncertainty policy. A scheduler cannot promise arbitrary job code is exactly-once by replaying it.

### 6. Curveball, operations and alternatives

A 10× starts spike relative to the assumed 5× peak is about 57,870 starts/s. A sustained 30-second mean at that rate would imply about 1.74M active jobs, far beyond a casually sized pool. First identify whether due-scan writes, broker ingest, workers or a downstream provider saturates. Bound per-tenant queues and in-flight jobs, prioritise admitted work and reject/defer new work under an honest contract. Autoscaling workers helps only while the sink has safe capacity; otherwise it accelerates failure. Calculate net drain from useful completion minus continuing arrivals before promising recovery.

Watch intended-to-dispatch delay, queue-to-start delay, runtime distribution, oldest checkpoint, stale-epoch rejections, ready-queue age, per-tenant share and orphan bytes. A recovery rehearsal pauses a worker beyond expiry, lets a replacement commit, resumes the old worker and proves the visible result unchanged. Another rehearsal loses the scheduler after its transaction and proves the committed occurrence still dispatches.

An in-memory priority heap is useful for ordering a small timer set but requires durable reconstruction. Database time buckets provide queryable state and simpler operational repair, with write/scan cost. A specialised timing wheel suits high-volume bounded precision but adds complexity. A workflow engine is appropriate when durable multi-step orchestration is required; independent jobs deliberately avoid that scope here.

**Recap.** Scheduling, durable ownership and execution scale separately. Occurrence/next-time/outbox commits preserve the obligation; fenced job transitions and isolated outputs preserve one visible result despite repeated attempts. Tenant budgets and downstream concurrency protect capacity. We accept replayed computation and bounded start delay in exchange for recoverability.

</details>

## S04 — Multi-region reservation service

**Prompt.** Search availability and create, view or cancel room reservations. Payments and external calendars are excluded. No two CONFIRMED half-open intervals for one room may overlap, including after regional failover.

**Contract to clarify.** Search p95 below 300 ms and healthy confirmation below one second are illustrative targets. Survive one region unavailable only when the selected history/authority protocol permits safe promotion; otherwise confirmation pauses. Search can be stale. Workload is 20M confirmation attempts/day, 5× peak and 50 search requests per confirmation. A single popular room can receive 5,000 concurrent attempts.

**Attempt evidence.** Show a race for one room, a lost confirmation response and a regional candidate missing the latest confirmation. Explain where request-key uniqueness lives relative to room partitioning.

<details><summary>Complete S04 model</summary>

### 1. Contract and deciding estimates

The user can browse approximate availability, but CONFIRMED is a correctness decision: for one room no pair of confirmed `[check_in,check_out)` intervals overlaps. Half-open intervals permit checkout and another check-in at the same boundary, subject to an agreed turnover policy. A search result is advisory; it never reserves a room. An acknowledged confirmation cannot be discarded in failover and followed by resale under this contract.

20M attempts/day gives 231.48/s mean and 1,157.41/s at a 5× peak. A 50:1 search ratio gives about 57,870 peak search requests/s if the ratio applies to that peak window. This favours a derived availability index for read scale. The 5,000 contenders for one room identify a different limit: serial invariant enforcement and admission for a single room, which fleet-wide sharding cannot remove. The sub-one-second healthy target must be tested with the remote durability path rather than assumed from a local-database benchmark.

### 2. Interfaces, identity placement and data

`GET /availability {property_id,interval,cursor}` returns advisory results and freshness. `POST /reservations {room_id,check_in,check_out,guest,idempotency_key}` returns CONFIRMED only after the authoritative transaction and failover-safe commit. A business conflict returns sold-out/conflict; unavailable authority returns an explicit retryable unavailability, not a provisional success labelled confirmed. `GET /reservations/{id}` and `POST /reservations/{id}:cancel` authorise the caller and define version/idempotency semantics.

A customer-scoped key and room-scoped storage do not magically share a local partition. This model uses a durable request directory to bind `(tenant,customer,key)` to immutable request hash and room/shard before executing the room operation. A matching retry follows the binding; a changed room/body conflicts. The room owner also stores that operation identity with the reservation/outbox in its local transaction. The directory may remain PENDING after the room commits; recovery looks up the bound room's operation result and reconciles the directory. It never rebinds a pending identity to another room. This adds a real dependency and recovery state, rather than pretending the directory and room transaction are one atomic write. An alternative is a database supporting the required distributed transaction, with its explicit cost.

| Record | Fields and ownership |
| --- | --- |
| RequestDirectory | tenant/customer/key, request hash, immutable room/shard binding, pending/result; strongly arbitrated |
| Room | room ID, owner shard, metadata version; stable row used to serialise interval decisions |
| Reservation | reservation ID, room, protected interval, customer, state, version |
| RoomOperationResult | bound operation identity/hash, reservation ID and result; same commit as reservation |
| Outbox | reservation/version/event ID and publish state; same room transaction |
| Ownership | shard membership, authoritative term/epoch, route version; enforced at commit |
| AvailabilityIndex | derived room/date availability and source version; never confirms |

Partition by room or a range of rooms so one room's predicate is enforceable locally. Index its confirmed intervals and reservation IDs; record cancellation as a versioned transition. The request directory binding must survive the same regional failure model so a retry cannot fork into a new room operation.

```mermaid
flowchart TD
  G[Guest] -->|Search| I[Derived availability]
  G -->|Confirm with stable key| D[Request directory]
  D -->|Immutable room binding| R[Room authority]
  R -->|Durable replicated commit| Q[Replica quorum]
  R -->|Outbox change| I
  F[Failover control] -->|History and authority gates| Q
```

### 3. Write, read, asynchronous and repair paths

The write path validates time interval and permissions, resolves the stable request binding and routes to the room owner. Inside a short transaction it locks the stable room row before checking overlap, or uses a supported exclusion/predicate-serialisation mechanism. It rechecks against authoritative confirmed reservations, inserts the reservation, records the local operation result and outbox, and commits. For the row-lock recipe, use a fresh post-lock Read Committed statement snapshot for the overlap query, and make every writer capable of confirming that room acquire the same guard; an unguarded administrative API would break the invariant. An unchanged row lock does not refresh a Repeatable Read snapshot. Under snapshot-style isolation, use a real shared guard/version UPDATE conflict with whole-transaction retry, a correctly supported exclusion constraint, or serializable execution with retry. Serializable aborts retry the whole transaction with the same logical identity, never a half-completed external action.

The replication protocol is chosen for the named regional loss. One defensible configuration uses a consensus group with durable voters in three independent regions and acknowledgement only after a valid durable quorum commit and application. Only an eligible log can lead; a surviving candidate cannot accept conflicting confirmations while missing required history. This increases network latency and can reject confirmation when the safe quorum is unavailable. The short target is conditional on measured network/storage performance. Search uses regional derived copies; confirmation/status requiring current authority uses the protected path.

The outbox updates availability asynchronously with source versions. Cancellation commits on the same room authority and publishes the change; repeating its operation identity returns the same result. Repair reconciles directory PENDING records against the bound room, rebuilds derived availability from a source snapshot/change bridge and audits overlap constraints. It must not “repair” an absent search entry by deleting a confirmed reservation.

### 4. Deep dive: race and regional failover

Two clients see the room free. A obtains the room guard, finds no overlap, inserts R1 and commits. B then rechecks under the same guard and sees R1; it returns conflict. If B checked before obtaining the guard and trusted that old result, both could confirm. Even taking an unchanged row lock first is insufficient if the following overlap read remains on an old Repeatable Read snapshot. The fresh-snapshot/guard-write/serializable choice above is therefore part of the protocol, not an optional database detail. A normal snapshot of availability is not a serialisation proof. A database exclusion constraint is another concrete option only if the actual store/transaction scope implements it correctly.

Now region A becomes isolated. A healthy HTTP endpoint is not sufficient authority. The old side cannot acknowledge new protected writes without the valid replicated commit protocol. The surviving quorum elects an eligible leader with a new term; required committed history must be present and applied before conflicting confirmation resumes. The new term is enforced in the authoritative protocol/resource, not merely advertised in a router. An isolated old process might still receive requests but cannot make a valid new quorum commit. On return it reconciles its log and discards conflicting uncommitted work according to the protocol.

If the surviving candidate is asynchronously replicated and lacks an acknowledged R1, routing users to it and selling the room violates the contract even if the old owner is perfectly fenced. Fencing proves exclusivity; complete history proves what has already been promised. Both are necessary. Recover/catch up the missing history or keep confirmation unavailable. A forced lossy promotion would require a different product contract and cannot be called a transparent implementation detail.

A lost response after R1 commits leaves the caller uncertain. The durable directory and room operation result recover R1 under the same key. Retrying a search and generating a new key would be a different request. Current-authority reads must not use an isolated former leader as though its local state were fresh.

### 5. Failures, operations and alternatives

A hot room gets a bounded admission queue or immediate conflict/retry response before thousands of transactions exhaust the database pool. Use fair per-customer limits and reject abuse, but the invariant remains at the room transaction. One failed region can cause a brief safe election/catch-up pause; loss of proof about history or authority causes a longer fail-closed confirmation period. Search may stay available with explicit staleness. A directory outage can block new requests while already bound operations remain recoverable; its availability must be included in the end-to-end design.

Watch conflict/queue age by room, confirmation p95/p99, replicated commit latency, quorum/term churn, stale-authority rejections, directory pending age and confirmed-overlap audit count. A failover drill acknowledges R1, removes its original region, retries its key, and attempts an overlapping R2. The pass condition is R1 remains confirmed and R2 is refused through every permitted writer. A second drill proves a lagging candidate is not promoted into an unsafe acceptance mode.

Active-active independent confirmation with last-writer-wins is rejected: a later merge cannot undo two customers' prior confirmations without violating the promise. Synchronous remote durability costs latency/availability but preserves that promise. An asynchronous standby is cheaper/faster in the healthy path, but recovery must wait for complete history under this contract. A single room row guard is simple and auditable; it creates a deliberate serial ceiling handled with admission and measured capacity, not independent salted inventory.

**Recap.** Search is a degradable derived path; confirmation is an authoritative no-overlap transaction. Stable request binding makes retries recoverable across room placement. Regional promotion requires both complete accepted history and exclusive enforced authority. We accept remote commit cost and possible confirmation pauses to avoid selling the same room twice.

</details>

## S05 — Distributed key-value store

**Prompt.** Build a multi-zone key-value service with Put, Get, Delete, optional TTL, compare-and-set, explicit stale/strong read modes and horizontal partitions. Exclude cross-key atomic transactions, complex queries and global active-active writes.

**Contract to clarify.** Keys up to 256 bytes, values up to 1 MiB, ordinary values much smaller. Successful writes survive one zone loss under the specified commit/election protocol. 300M reads/day and 60M writes/day, each with a 5× peak; 100M live keys averaging 1 KiB. A hypothetical measured safe shard capacity is 1,000 complete writes/s. One key contributes 20% of writes.

**Attempt evidence.** Trace a write through durable replication, commit and application; isolate the old leader; retry a lost response; move a live logical partition; then increase the strict hot key by 10×.

<details><summary>Complete S05 model</summary>

### 1. Invariant and capacity decisions

Each logical key has one valid mutation order. A successful Put certifies a committed version under the declared failure model; a stale follower read is labelled rather than presented as current. Reads cannot turn arbitrary replication into linearizability. TTL deletion participates in the same versioned history so delayed messages cannot resurrect an expired/deleted value.

Reads average 3,472.22/s and peak at 17,361.11/s. Writes average 694.44/s and peak at 3,472.22/s. At the stated measured 1,000 complete writes/s per shard, four is a mathematical minimum under even distribution; an illustrative eight groups provide aggregate headroom, subject to hottest-key, failure, compaction and storage measurements. This is not a vendor benchmark.

100M keys × 1,024 bytes is 102.4 GB decimal logical value bytes, or 307.2 GB at three copies before keys, metadata, indexes, WAL, snapshots and free space. One 20% key carries about 694.44 writes/s at peak, near the hypothetical single-owner budget. A 10× increase of that key to about 6,944/s cannot be fixed by adding unrelated shards while preserving its strict serial mutation contract.

### 2. Interface and retry scope

`PUT /kv/{key}` accepts value, TTL, operation ID and optional expected version; returns committed version and outcome only after safe commit/application. `GET /kv/{key}?consistency=strong|stale&minimum_version=...` returns value/version and relevant staleness/applied information. A minimum-version token is scoped to the key/shard history and is not a generic portable timestamp. `DELETE /kv/{key}` uses operation identity and optional version, creates a versioned tombstone and returns the deletion version.

Preserve the source's tenant-wide operation identity explicitly. A durable directory first arbitrates `(tenant,operation_id)` and binds its request hash to one immutable key/shard. The key owner then records that bound operation result with the mutation in its replicated state machine. If the shard commits but the directory update is lost, a retry follows the original binding and recovers the result; it never rebinds the operation to another key. A changed key/body conflicts. This adds a dependency and a pending-result reconciliation path, as in S04. An API deliberately scoped to `(tenant,key,operation_id)` could avoid that directory, but it would be a narrower identity contract, not an invisible implementation change.

### 3. State and placement

| Record | Durable fields and use |
| --- | --- |
| ValueVersion | tenant/key, value or immutable value reference, version, TTL expiry, tombstone |
| OperationDirectory | unique tenant/operation ID, immutable request hash and key/shard binding, pending/result; recover from bound shard |
| OperationResult | bound operation identity, request hash, outcome/version; same state-machine application as mutation |
| ReplicationLog | shard, term, index, command identity, checksum; committed/applied positions |
| PartitionRoute | logical hash bucket/range, replica group, route epoch; stale maps can redirect/reject |
| MoveCheckpoint | source/target, snapshot position, caught-up position, final cutoff, migration epoch |
| Snapshot | state and operation results at a known committed/applied position, with integrity metadata |

Choose many logical hash buckets mapped to fewer replica groups. This spreads known-key operations and permits moving buckets without changing every client key, at the cost of range-scan scatter; general range queries are excluded. Large-tenant skew and a single hot key are measured separately. Each group has three durable voters in independent zones. Its consensus protocol elects the valid leader; the placement directory controls group assignment/membership operations under its own safe contract. A global router is not the sole proof of per-group leadership.

```mermaid
flowchart TD
  C[Client] -->|Key and operation identity| A[API and route cache]
  A -->|Current group or redirect| L[Shard leader]
  L -->|Replicate command| R[Zone-separated voters]
  L -->|Commit then apply| S[Value and result state]
  D[Placement directory] -->|Logical bucket assignment| A
  M[Rebalancer] -->|Snapshot plus ordered catch-up and fenced cutoff| S
```

### 4. Four paths and the write proof

The write path validates tenant/permissions, resolves the immutable operation-directory binding and routes the key with a known route epoch. The group leader checks the request identity/expected version through the ordered state machine, appends the command and replicates it. Followers persist according to the promised durability contract before acknowledgements used in the proof. The leader's protocol determines commitment, applies the committed command and returns the mutation's result/version. An operation result and its effect cannot be separately lost after a successful acknowledgement under the chosen retention/failure conditions.

In a Raft-style group, durable storage on a majority is not the whole description. Commitment uses the protocol's current-term rule and log/election restrictions. Entries from older terms become committed by the protocol's valid mechanism, not an arbitrary count of copies. A successful state-dependent CAS response requires application of the committed command so the actual outcome is known. A crash before success can leave an uncommitted entry or a committed operation with a lost reply; the client repeats the same scoped identity, not a new mutation.

A strong Get proves current authority using a safe quorum/read-index or appropriately justified lease protocol, waits for the necessary committed application position, then reads. A local read on a former isolated leader is insufficient. A stale Get may use a follower and disclose its contract. For read-your-writes, a replica must have applied the required scoped token, otherwise wait, reroute or explicitly fail the freshness request. Sticky routing without such proof does not guarantee the token was reached.

Repair installs a consistent snapshot and subsequent committed log, verifies integrity and controls rebuild bandwidth. Retain deduplication/tombstone evidence for the supported replay horizon. A TTL expiry is enforced at the authoritative state/version boundary; cache expiry alone does not create a durable deletion. Rebuild cannot replay an older live value over a newer tombstone.

### 5. Deep dive: leader loss and live handoff

A leads term 8 with committed index 400. B and C form the other voters. If A becomes isolated, it cannot acknowledge new strong writes without quorum; local append is not accepted success. B/C elect only a log-eligible candidate, increase the term and establish valid authority. An acknowledged committed operation cannot be lost by choosing a candidate missing it. A returns later, recognises the higher term and reconciles uncommitted divergent entries. A minority may serve explicitly permitted stale reads, but not claim new strong mutations or current authority.

For resharding, first copy a consistent source snapshot at P, including retry results and deletion state, while routing writes to the old group. Stream ordered committed changes after P. Before cutover, stop new source writes under a durable migration/authority guard or implement an equally proven forwarding/continuity protocol. Capture the final accepted-write position F **after** that cutoff, and verify target application through F. A previous “caught up” observation cannot cover later accepted writes.

Only then install target authority/migration epoch and make the route point to it. Stale routes are rejected or safely redirected; the old group cannot resume accepting mutations for the moved bucket. Keep source data for bounded rollback/verification but do not restore it as a writer without a new safe handoff. If the target is not caught up or authority cannot be enforced, pause rather than activate both. The cost is a bounded write interruption or a more complex continuity protocol, chosen explicitly.

### 6. Hot key, operations and alternatives

A read-hot key can use versioned cache/replica copies with origin admission and a freshness contract. Mergeable counters can use partitioned contributions if the product accepts their merge/visibility semantics. A strict key with conditional increments remains one serial authority: batch compatible commands, dedicate faster capacity, reduce admitted rate or renegotiate semantics. Salting it into independent “current” values breaks CAS and linearizable order.

Monitor per-shard and per-key useful write rate/p99, durable commit latency, commit-minus-applied lag, quorum health, term churn, stale-route/epoch rejection, compaction debt and free disk. During one-zone loss, a surviving durable quorum is necessary; surviving CPU/I/O and network capacity must also carry the load. Existing groups may continue under valid authority while placement control is unavailable, but membership changes and invalid lease-dependent work pause.

A failure drill acknowledges operation R, removes its leader zone, retries R and reads its version through a valid authority path. A handoff drill injects a write immediately before the cutoff and proves it appears on the new owner. A stale old-owner request must not produce an acknowledged conflicting mutation. Restore tests include operation results and tombstones, not merely values.

Stronger synchronous commits cost latency and can reject writes during quorum loss. Followers reduce eligible read load but do not multiply serial write throughput. Hash placement distributes known-key traffic but gives up simple global scans. Cross-key transactions are deliberately excluded so the local invariant remains tractable. A cache is a serving optimisation, never the source of accepted mutation history.

**Recap.** The store maps keys to replica groups with one valid mutation order, durable protocol commits and explicit read guarantees. Workload rates justify several owners, while one strict hot key remains a separate ceiling. Operation results make retries recoverable; current-authority reads, final-write catch-up and enforced handoff protect failover and resharding. We accept coordination latency and bounded unavailability to preserve acknowledged versions.

</details>

## S06 — Distributed event log and consumer groups

**Prompt.** Design a retained partitioned event log with durable publication, named independent consumer groups, ordered reads within partitions and authorised replay within retention. Cross-partition total order and arbitrary external-sink atomicity are excluded.

**Contract to clarify.** An acknowledged record is readable for the retention period under the named multi-zone failures. Peak ingest is 40,000 events/s, payload 2 KiB, and hypothetical measured safe capacity is 1,000 events/s per partition at the required replication/latency. Retain three days with three copies. One strict ordering key contributes 25% of events.

**Attempt evidence.** Compare producer ACK with a KV Put, then crash a billing consumer after invoice commit but before its offset. Reassign the partition while the old consumer pauses, exceed retention, and inject 400,000 events/s for ten minutes.

<details><summary>Complete S06 model</summary>

### 1. Contract and capacity

A broker publish ACK certifies a committed retained append, not downstream application. A group checkpoint certifies that group's chosen progress under its consumer contract; it deletes nothing for other groups. A KV Put in S05 instead certifies a committed mutation/version. These boundaries remain separate even if all three systems use a replicated log internally.

At the stated safe capacity, 40,000/1,000 = 40 partitions is the even-distribution mathematical minimum. Starting with 64 gives aggregate headroom only if placement, broker resources and key distribution support it. 40,000 × 2,048 = 81.92 MB/s payload, about 655.36 Mb/s before protocol overhead, replicas or consumers. Sustaining that peak all day would produce 7.077888 TB/day; three days × three copies is 63.700992 TB payload. A short peak does not justify using that as the actual daily volume. Keep replication traffic, indexes, segment overhead and repair free space separate.

The 25% strict key produces 10,000 events/s on one ordered partition, ten times its assumed capacity. More partitions cannot help unless the key's order can change, its work can merge or the single owner can be made safely faster. Moving its consumer is not new broker write capacity. Reject a design that quotes 64,000 aggregate capacity while ignoring this infeasible key.

### 2. Interface and state

`Produce(topic,key,event,producer_id,producer_epoch,sequence)` returns partition/offset after durable commit. The sequence scope is defined per producer/partition and protected against stale producer epochs. A lost response retries the same logical sequence; restarting with a new producer identity may lose deduplication unless the application supplies a stable operation ID as well. `Fetch(group,partition,offset)` reads the committed range; fetching does not checkpoint business success. `CommitOffset(group,partition,next,assignment_epoch)` advances permitted progress under current group ownership. `Seek/Replay` is authorised, limited to retained history and carries an explicit downstream-effect policy/budget.

| Record | Durable identity and purpose |
| --- | --- |
| Partition log | topic/partition/offset, key, event ID, producer identity/epoch/sequence, payload, checksum, event time |
| Replication state | group term/leader, committed high watermark, persisted/applied positions, membership |
| Producer result | producer/partition sequence and accepted offset/result; consistent with append |
| Group assignment | group, generation/epoch, partition owner, lease/progress policy |
| Group checkpoint | group/partition durable next-to-process offset |
| Quarantine/repair | original event identity and position, error, attempts, ordering and replay scope |

Partition by the required ordering key and publish the mapping contract. Changing a key's partition count/mapping is an ordering migration, not a harmless hash update. Consumers that need continuity require a handoff/sequence bridge. The broker's storage segments and retention/compaction policy are independent of group progress. A compacted log may preserve the latest state but not every intermediate event needed for a historical replay; choose the retention contract accordingly.

```mermaid
flowchart TD
  P[Producer] -->|Identity and sequence| L[Partition leader]
  L -->|Durable replication| V[Replica voters]
  L -->|Committed records| R[Retained log]
  R -->|Independent fetch| B[Billing group]
  R -->|Independent fetch| S[Search group]
  B -->|Effect plus dedup key| D[Business database]
  B -->|After safe effect| O[Group checkpoint]
```

### 3. Four paths and replication

The write path authenticates topic permissions, validates record size and admission, resolves the key partition and arbitrates the producer identity/sequence. The leader replicates the append under a specified durable protocol and responds only after valid commit. Required acknowledgements, persistence policy, failure domains and eligible-leader rules are all part of the proof. An ISR-based implementation has its own configured contract; do not replace it with the claim that every configured replica fsynced. A generic three-zone quorum protocol must likewise implement its real commitment/election rules.

Readers fetch only the committed range. Each group has independent assignment and checkpoint state. A new group can begin at a selected retained position without changing other groups; if the desired position has expired it receives an explicit gap, not fabricated continuity. Strong order of records within a partition does not guarantee effects complete in that order if a consumer launches work concurrently.

Asynchronous consumers transform records and commit their local effects. Repair restores damaged replicas from trusted committed history/snapshots, reconciles group state and bounds authorised replays. Backpressure/admission protects finite disk and useful sinks. A broker that accepts more bytes than it can safely retain cannot solve the problem by promising a longer queue.

### 4. Deep dive: invoice committed, offset missing

Billing handles E9 at partition offset 900. In one database transaction it inserts unique `(billing,tenant,E9)` plus invoice I8. That commits; the process dies before committing next offset 901. Reassignment resumes at 900, so the replacement attempts the same identity and discovers I8. It returns the existing local result and can commit 901. If the first transaction aborted, both marker and invoice are absent, and replay executes it. If the offset had been advanced first, replay would skip an invoice that never existed.

The processed key must be retained for the permitted replay horizon or supported by a lasting business uniqueness rule. A broker's exactly-once transaction feature may combine offsets and broker-produced outputs within that platform; it does not automatically include this external business database. A provider call is further outside the local effect transaction and needs its own key/lookup or UNKNOWN policy.

Suppose the old consumer at assignment epoch 7 pauses. The coordinator installs epoch 8 for a replacement and rejects old checkpoint commits. The old consumer may still reach the business database. The sink needs its own effect identity/version guard and, when ownership matters for different events, an installed assignment epoch checked with the effect. Broker leadership epoch, consumer assignment epoch and sink guard are separate enforcement locations. Deduping E9 does not authorise an old owner to apply E10 out of order.

For parallel processing, next offset advances only over the completed contiguous prefix. If one record is poison, isolate/pause its ordering key or explicitly change and record the completeness/order policy. A DLQ that silently skips a dependent debit is not a safe recovery mechanism. Independent keys can progress only with a representation that preserves the unresolved hole for recovery.

### 5. Retention and burst curveball

If a group falls behind three-day retention, its old checkpoint may refer to deleted records. Alert before that boundary using oldest lag and retained-head distance, not only a raw count. Recover through a separately retained authoritative snapshot/backfill source and a verified change-log bridge. If no such source exists, admit the missing data; replay cannot reconstruct deleted evidence. Replay policies must also account for effect deduplication and external-provider key windows.

At 400,000 events/s for 600 seconds, 64 partitions with the stated 1,000/s safe limit cannot ingest the burst. The first decision is verified ingest expansion or visible producer admission/rejection; do not assume an in-memory pre-buffer makes all requests durably accepted. If another design provisions ingest for 400,000/s but useful downstream effects stay at 40,000/s, backlog grows by 360,000 × 600 = 216M events, about 442.368 GB raw payload before copies/overhead. This is an explicitly different ingest-capable scenario.

After that burst, if arrivals return to 40,000/s and useful completion remains 40,000/s, the backlog never drains. If verified completion can sustain 64,000/s without overloading sinks, net drain is 24,000/s and 216M/24,000 = 9,000 seconds, or 2.5 hours. Check disk, retention and user deadlines across the whole interval. Adding consumer threads helps only if partition parallelism and sink capacity permit useful work.

### 6. Operations, alternatives and recap

Watch durable append latency, quorum/replica health, disk/retention headroom, hottest-to-average partition rate, useful effects/s, oldest group lag, assignment churn, poison age and stale-sink rejection. Test leader failure after ACK, consumer failure after effect, stale assignment writes, retention gaps and replay under live traffic. A recovery pass proves acknowledged records remain readable within contract and no local invoice repeats after replay; it does not claim every arbitrary external effect is exactly-once.

A task queue is simpler for work whose history need not be independently replayed, but has a different completion/retention contract. More partitions offer parallelism at a coordination, open-file and rebalance cost. Longer retention improves recovery opportunity but costs storage and still has a boundary. Stronger synchronous replication increases publish latency and can reduce availability during quorum loss. Global ordering would introduce a central ceiling and is excluded without a demonstrated requirement.

**Recap.** The log acknowledges a durable append and retains it independently of each group's progress. Consumers commit repeat-safe effects before checkpoints and protect sinks against stale owners. Partitions supply aggregate capacity, while strict hot keys and useful sink throughput remain separate limits. Retention, replay identity and honest admission make recovery bounded and explainable.

</details>

## S07 — Shared storage quota and entitlements

**Prompt.** One storage allowance is shared across products, devices and family members. Reserve at upload start, charge at finalisation, credit permanent deletion, show product breakdowns and apply upgrades/downgrades. Payment processing, plan catalogue and file-storage internals are outside scope, except where their boundaries affect quota correctness.

**Contract to clarify.** Hard limit at reservation grant; no deletion on downgrade. Strong per-account reservation/charge decisions, buyer read-your-writes after upgrade, product usage may lag. Reservation p99 below 100 ms and 99.99% availability are targets to validate. Granted reservations and committed charges survive one zone loss. Workload: 100M accounts, 25M active/day, four uploads/active account/day; busiest hour 3× and bursts 2× within it. A restore may start 20,000 uploads in ten minutes for one account.

**Attempt evidence.** Two devices each see 200 MB free and request 200 MB. Trace both through grant, delayed charge, expiration, deletion credit, upgrade and downgrade. Then make the finalisation race the expiry worker: a stale absence read must not release bytes while a new visible file is being created.

<details><summary>Complete S07 model</summary>

### 1. Invariant and deliberate downgrade qualification

At each new grant, `committed_usage + active_reservations + requested_bytes <= effective_limit` must hold at the authoritative account boundary. Each finalised file version is charged once, and each permanent deletion is credited once. A later downgrade can make existing usage/reservations exceed the new limit: the account enters OVER_QUOTA and rejects new grants rather than deleting data. Therefore the contract is a hard check when granting new space, not an impossible claim that an external plan change can never lower the limit below already stored bytes.

Family members share the same account ID for the budget, while caller/member identity remains in the audit and authorisation context. Product usage views are derived reporting; summing several stale product counters cannot decide a hard global grant. The returned reservation is a durable obligation that must survive failover before the client spends it.

### 2. Numbers that drive contention and placement

25M active accounts × four uploads = 100M reservations/day, about 1,157.41/s using 86,400 seconds. Composed 3× busiest-hour and 2× within-hour burst gives about 6,944.44 peak reservations/s, plus roughly as many charge transitions if completions have the same peak shape: about 13,888.89 ledger mutations/s before releases, credits, retries and entitlement events. The source's 1,000/6,000/12,000 sketch is not headroom. Account rows at 200 bytes × 100M total about 20 GB before indexes/history; small storage size does not imply cheap concurrent correctness.

A 20,000-file restore in 600 seconds averages 33.33 reservation requests/s for one account, plus charging/other work. Benchmark that hot row under realistic transaction and replication costs. Hashing accounts distributes fleet load, but all members of one hard allowance still share a serial decision. Splitting one account into several freely spendable counters can overspend even if their aggregate capacity looks excellent.

### 3. Interfaces and records

`POST /quota/reservations {account_id,bytes,upload_session_id,product}` authenticates membership, checks the account and returns reservation ID/expiry or `409 QUOTA_EXCEEDED` with current safe headroom. The same session and meaning return the existing result; a changed byte claim conflicts. `POST /quota/reservations/{id}:commit {final_bytes,file_version_id}` converts held bytes into used bytes idempotently. `:release` relinquishes an unused reservation under its safe closure protocol. `POST /quota/credits {file_version_id,bytes}` requires authorised permanent-deletion evidence and is idempotent per version. `GET /quota/{account}` returns limit, used, reserved, state and an `as_of` version for derived breakdowns.

`EntitlementChanged {account_id,limit_bytes,entitlement_version}` comes from a trusted entitlement authority and applies only if newer than the stored version. Buyer read-your-writes uses that version as a required token or waits until application; displaying a purchase receipt alone does not make an unapplied quota update immediate.

| Record | Identity and fields | Invariant |
| --- | --- | --- |
| QuotaLedger | account, limit/version, used, reserved, state, row version | Grant condition evaluated and changed atomically |
| Reservation | account/reservation, unique upload session, request hash, bytes, product, ACTIVE/COMMITTED/RELEASED/EXPIRED | One hold and one terminal settlement |
| ChargeRecord | account/file version, reservation, final bytes, charge/credit state | Unique finalisation effect and one deletion credit |
| Upload finalisation guard | session, reservation proof, allowed bytes, OPEN/FINALISED/ABORTED, resulting file version | Closure and metadata finalisation arbitrate at one authoritative point |
| UsageByProduct | account/product, bytes and source/as-of position | Derived, never grants space |
| Outbox/audit | stable event identity, ledger/source version, actor/reason | Replayable reporting and explainable changes |

Co-locate an account's ledger, reservations, charge records and ledger outbox in one supported transactional partition. File metadata may be a separate authority; the next section explicitly bridges that boundary. A three-zone durable quorum configuration with correct commit/election rules protects accepted grants under one zone loss, provided surviving capacity remains sufficient. Replica count alone cannot establish the 99.99% target.

```mermaid
flowchart TD
  D[Devices and products] -->|Reserve before upload| Q[Quota authority]
  Q -->|Atomic account grant| L[Ledger and reservations]
  D -->|Bounded staged bytes| O[Object storage]
  F[File finalisation guard] -->|Verified version plus charge intent| C[Charge relay]
  C -->|Idempotent settlement| L
  R[Reconciler and expiry] -->|Close session before release| F
  L -->|Versioned changes| U[Derived product usage]
```

### 4. Grant, finalise, charge and read paths

Create an upload session, then reserve declared bytes. In the account transaction, arbitrate unique session identity, evaluate the grant inequality and add an ACTIVE reservation plus reserved bytes together. Two devices requesting the last 200 MB cannot both win: one transaction commits its hold, and the other evaluates against the reduced free budget and fails. A read-then-upload-then-charge sequence has no such protection.

The upload service enforces the granted byte bound at its trusted boundary and transfers bytes directly to private object storage. The grant is not permission for an untrusted client to assert any final size. Final bytes must not exceed held bytes; if they would, obtain additional authoritative budget before finalisation or reject. After verifying immutable bytes, the metadata authority conditionally finalises the eligible session and commits FileVersion plus charge outbox. The visible file is covered by a still-counted reservation while asynchronous charge delivery is delayed.

The quota consumer atomically inserts the unique charge, changes reservation ACTIVE→COMMITTED, subtracts the entire held amount and adds actual final bytes. Unused reservation headroom becomes free in the same transition. Repeating the event finds the same charge and changes no totals. If a charge references an unexpected session, version or amount, quarantine/reconcile; do not manufacture a debit that violates the hard budget. Ledger outbox updates product breakdowns. The usage page may serve those with freshness, while reserve always uses authoritative ledger state.

### 5. Deep dive: expiration cannot race finalisation

A naïve sweeper reads “no final file yet,” releases a 200 MB hold and later deletes its evidence. Meanwhile finalisation commits a 200 MB file; another device has already spent the released bytes. Both local databases could look internally consistent while the account overspends. A version check only on the quota row does not solve this cross-authority race.

Use a shared authoritative finalisation guard at the upload/metadata session. Every finalisation transaction must transition OPEN→FINALISED and record its result/outbox at that guard. Before releasing an expired unused reservation, the sweeper atomically closes the same eligible session OPEN→ABORTED. If finalisation already won, closure sees FINALISED and triggers/awaits charge reconciliation; it does not release the budget as unused. If closure wins, every later finalisation attempt fails at the guard, so ledger release can safely complete. A crashed sweeper after closure but before ledger release strands headroom temporarily; replaying the idempotent release repairs it without permitting a new file.

All release paths, including explicit cancellation and operator repair, must use this protocol. A stale cached “not finalised” response is not permission to release. Reservation state transitions at the ledger are themselves conditional, so delayed charge and release cannot both settle the same reservation. An architectural alternative is co-locating final file metadata and quota settlement in one transaction; that simplifies the proof at a placement/coupling cost. The chosen separate-authority design pays for the guarded closure bridge.

A finalisation response lost after its commit is recovered from the stable session result. The sweeper sees FINALISED and cannot reclaim its hold as unused. A charge event delivered twice is harmless only because charge identity and ledger changes share a transaction. Deletion credits require permanent/version-aware metadata evidence; replaying a delete event cannot credit the same bytes twice or free a newer file version.

### 6. Hot accounts, bounded allowances and failure capacity

For a restore storm, issue a bounded allowance, for example 1 GB, as a reservation against the account's real limit. A trusted upload/session authority suballocates that allowance with unique child identities and ensures the total cannot exceed the held amount. The device may optimise requests locally, but an untrusted client counter cannot enforce the budget. Track child consumption durably so two devices cannot both spend the same allowance after a retry or disconnect. Return unused allowance only after closing its ability to create new children and settling finalised ones.

An allowance reduces repeated account-row grant checks but does not magically eliminate every per-file correctness write. File finalisation, charge evidence and deletion identities still need durable accounting. Batching settlement can reduce ledger writes only with an explicit deterministic batch/child deduplication protocol; do not promise “a handful of writes” if the implementation still updates the account row per file. Measure both reservation and settlement contention, use bounded batches and per-account admission, and keep the serial budget invariant intact.

If the quota authority loses safe quorum, new grants fail closed with retryable unavailability. Already granted allowances may support bounded ongoing work only under their durable suballocation/finalisation contract; cached free-space guesses do not. During one zone loss verify both history safety and useful surviving transaction capacity. A read-only stale usage page can remain available without authorising new spend.

### 7. Entitlements, downgrade and trustworthy repair

Apply only newer entitlement versions. The purchase flow waits for the ledger's application of version V, or returns an explicitly pending result and lets the next quota read/reserve require V. A token without a wait/reroute/failure check is not read-your-writes. A lost entitlement event is recovered by comparing trusted entitlement history with ledger `limit_version`; never turn an old event into a downgrade after a newer upgrade.

If a downgrade sets a limit below used plus held space, enter OVER_QUOTA and reject new reservations. Existing data remains readable and downloadable. Decide explicitly whether existing valid reservations are honoured to completion or revoked through the guarded cancellation protocol; this model honours already granted holds and counts them. Deletions safely credit bytes and can bring the account back within limit. The UI explains used versus reserved rather than claiming uploads vanished.

A reconciler must compute a consistent target. A long unversioned metadata scan plus a quota-row CAS can still install the wrong total if source changes were missed during the scan. Take a source snapshot/change position and retain a bridge of subsequent finalisation/deletion events; reconcile the ledger at a matched watermark or briefly coordinate/account-freeze the relevant mutation boundary. Preserve active reservations separately from committed usage. Apply the repair only if the expected ledger version/watermark still matches; otherwise catch up or retry. Audit scope, evidence and before/after totals, and rate-limit the job under live load.

### 8. Operations, alternatives and recap

Observe reservation p99 and error/availability, conflict/retry rate by account, oldest ACTIVE hold, finalised-but-uncharged age, charge/credit deduplication, entitlement lag, product-view lag and reconciled drift at a matched source position. A two-device drill proves one 200 MB winner. A delayed-charge drill proves bytes remain reserved. A release/finalisation race drill proves only the permitted ordering succeeds. A downgrade drill proves no data is deleted. A restore storm measures the actual account owner and allowance settlement bottleneck.

Summing files on every request is expensive and still racy without coordination. Post-upload charging allows overspend. Independently salted counters are rejected for a hard allowance unless they receive disjoint conserved budgets whose total is atomically allocated; that is bounded escrow, not approximate aggregation. An external distributed lock adds a new dependency and still needs fencing; a correct local account transaction is simpler for the initial design. Reservations temporarily reduce available headroom and the quota path becomes a critical upload dependency, accepted to enforce the product's hard grant rule.

**Recap.** The account ledger atomically grants space before upload, then converts a hold into a unique charge and credits permanent deletion once. A guarded finalisation/closure handshake prevents expiry from freeing bytes while a file becomes visible. Bounded allowances absorb restore bursts without inventing independent budgets. Entitlement versions provide buyer visibility, downgrades preserve data, and reconciliation uses matched source evidence plus conditional repair.

</details>

## Cross-case acknowledgement defence

Answer without the models, then compare:

| Operation | Success certifies | Still separate |
| --- | --- | --- |
| N0 Create | One durable notification intent, key binding and publish obligation | Provider acceptance and device display |
| S05 Put | A committed/applied key mutation with recoverable logical result under its shard contract | Freshness of an arbitrary follower/cache read |
| S06 Produce | A committed retained partition append under the broker contract | Every consumer group's effect and checkpoint |
| S06 CommitOffset | One group's declared safe progress under its current assignment | Other groups, retention deletion and arbitrary external effects |
| S01 Complete upload | A verified immutable object is referenced by a durable visible version | Other devices have not necessarily applied the change |
| S07 Reserve | A durable conserved hold was granted by the account authority | Upload finalisation and its later charge settlement |

A record being received, copied, persisted, committed, applied or observed by a user are distinct events. State which one justifies the answer you return. Repair must recover the same logical identity and the correct version/epoch, rather than create a convenient new operation.

## Companion transfer calibrations

### T01 — Image-processing owner

Ask a candidate to design a 30-minute image job whose worker can pause for several minutes. Weak evidence is a lock plus retries. Partial evidence is a durable job and lease. Strong evidence names an installed resource epoch, isolated staged output, conditional result publication, recoverable checkpoint and safe cleanup. S03 contains the full model. Move the pause to before and after epoch installation; obtaining a higher token is not enough until the resource enforces it.

### T02 — Refund provider uncertainty

Ask for an API that refunds through a provider with unreliable status lookup, then remove idempotency and impose a 30-second completion guarantee. Weak evidence is three retries plus a queue. Partial evidence is a local key/status table. Strong evidence persists the logical intent and unresolved attempt, preserves UNKNOWN, uses supported provider evidence, and explicitly identifies the incompatible guarantee when no cooperation exists. The candidate must negotiate acceptance/pending status or a deliberate loss/duplicate/manual-review policy. The local transaction cannot undo a remote effect.

### T03 — Shared allowance

Two devices each want the final 200 MB; then a restore creates 20,000 uploads in ten minutes and an upgrade must immediately benefit the buyer. Weak evidence is check free space then upload. Partial evidence is a transactional counter updated only after completion. Strong evidence atomically reserves at the account owner, settles by reservation/file identity, orders expiry against finalisation, preserves a conserved allowance with trusted suballocation and gates buyer access on an applied entitlement version. S07 gives the full model. An account-row CAS alone cannot make an inconsistent source scan safe during reconciliation.

### T04 — Outbox transfer

Without reusing the same story, identify source change, atomic intent, relay, destination effect key, crash and trade-off for payment intent, feed fan-out and stock decrement, then document indexing. Payment's external effect requires provider evidence. Feed entries need deterministic recipient identity and an audience boundary. Inventory still enforces its stock invariant locally. Document indexing needs source-version/deletion protection. A relay publication-marker crash permits another send of the same event in every case; local destination identity must commit with its effect. Module 4's workbook contains the complete four-domain exercise.

### T05 — Capacity threshold

A service receives 100M events/day at 2 kB each. Provider useful capacity is 1,000/s. A campaign peaks at 5× mean for 20 minutes. The 100,000-second shortcut gives a misleading mean of 1,000/s, but 100M/86,400 is 1,157.41/s. The exact mean already exceeds capacity. Peak is 5,787.04/s and burst backlog grows by `(5,787.04−1,000)×1,200 ≈ 5.744M` events. After the burst, growth remains about 157.41/s, so there is no finite drain time without more useful capacity or less admitted demand. The decisive answer is a contract/capacity change, not a bigger queue. This E1 exercise is neither N0 nor N4.

## Fifteen companion study routes

These are revision and cross-navigation routes from Companion pp.19–20. They do not replace the eight-module curriculum or allow skipping its introductions. Use them to choose a focused repair after an observed miss.

| Route | Theme | Lessons/studios to revisit | Evidence to produce |
| --- | --- | --- | --- |
| 1 | Invariants and contention | 3.1–3.3, 4.1 | Two-writer interleaving and atomic guard |
| 2 | Ordering and consistency | 3.4, 4.4 | Read contract plus sequence/progress proof |
| 3 | Idempotency and recovery | 4.1, 4.3–4.5, 7.6 | Stable identity through lost response and replay |
| 4 | Scaling reads | 5.5–5.6, 3.4 | Freshness rule and safe miss/origin budget |
| 5 | Scaling writes and hotspots | 2.4, 3.8, 5.7 | Hottest-owner capacity and fenced handoff |
| 6 | Overload and dependencies | 5.8–5.9, 7.2 | Useful net drain, admission and safe degraded mode |
| 7 | Coordination and fencing | 3.6–3.8 | Eligible authority, installation barrier and resource check |
| 8 | Multi-region correctness | 7.3, 3.4 | Complete history plus exclusive authority |
| 9 | Recovery and operations | 7.5–7.6 | Scoped, version-aware repair and a recovery pass condition |
| 10 | Fan-out, live delivery and sync | 6.1–6.3 | Audience boundary, durable cursor and conflict rule |
| 11 | Jobs, workflows and timers | 4.6–4.8 | Step/occurrence identity and conditional progress |
| 12 | Data-heavy patterns | 2.5, 5.9, 6.2, 6.4–6.6 | Bytes/metadata, quota, query, time and retention boundaries |
| 13 | Case composition | S01, S02 | End-to-end contract, four paths and recap |
| 14 | Deep dive under stress | S03, S04 | Paused worker or regional loss without false success |
| 15 | Unseen 60-minute mock | 8.2–8.3 | Independent full design, one curveball and evidence-led verdict |

## Default interview protocol — full 60-minute design round

This is the user's chosen practice contract. The candidate drives; the interviewer asks one generic problem and challenges unsupported claims. It is architectural design, not coding. Use a shared whiteboard. Do not supply the model while the candidate is still attempting the round.

| Elapsed minute | Candidate work | Interviewer obligation |
| --- | --- | --- |
| 0–20 | Clarify users, features in/out, scale/activity, read/write mix, latency, consistency, availability, durability, security and invariant | Keep the first third on requirements and scope. Stop premature architecture drawing. Call an unfinishable scope. |
| 20–24 | Define key operation shapes, identity, responses and retry/error semantics | Challenge ambiguous success labels and missing authorisation. |
| 24–30 | Draw major components and the write/read/async/repair paths | Ask who owns truth and what each response certifies. |
| 30–35 | Sketch records, access paths and placement; estimate only the quantities that decide a choice | Challenge atomic scope, the source of each input and any capacity threshold. This is not a standalone arithmetic deliverable. |
| 35–50 | Defend one deep dive: state, race, commit, failure, authority and repair | Push beyond labels. Inject exactly one curveball after the design is visible. At minute 45, explicitly warn that 15 minutes remain. Do not rescue a stall. |
| 50–56 | Reliability, degraded user behaviour, recovery capacity, alternatives and their costs | Challenge both history safety and useful capacity. Require concrete operational evidence. |
| 56–60 | Recap how the design meets scope, scale, correctness and reliability; name unresolved risk | Require closure. A weak/missing recap is a real miss. Stop at the time box, then evaluate. |

The allocation after minute 20 is a planning aid, not a reason to interrupt useful progress mechanically. The first-third scoping contract, 45-minute warning, one curveball and final recap are explicit rehearsal requirements. Estimation remains inline, not a separate arithmetic deliverable. Ask where a number came from and push one level deeper when its premise is unsupported. Vary how demanding the arithmetic is across sessions.

### Interviewer opening and interruptions

Pose one generic prompt, such as “Design a service for syncing files across devices” or “Design a shared rate-limiting service.” Do not reveal the architecture. If the candidate names a product, ask which property it provides and what that costs. Use prompts that require reasoning:

- “What does that success response certify, and what is still pending?”
- “Which two writes must be atomic? Show the unique key or conditional predicate.”
- “You said 10,000 requests/s. Which activity and peak assumptions produced it?”
- “The old owner resumes. At which resource is its write rejected?”
- “The response is lost. Which possible histories remain?”
- “What useful rate drains the backlog while new work continues?”
- “That is a shallow sharding/cache answer. Who owns the map, what moves, and what happens to the final accepted write?”

When the candidate stalls, let them work. An interviewer may clarify the prompt or challenge an assertion; they should not give the missing mechanism and then score the candidate as independent. After the time box, explanation and a complete model are required.

### Curveball selection

Choose one that tests the design's actual hard boundary, not a random extra product:

| Candidate's boundary | One suitable curveball | Evidence needed |
| --- | --- | --- |
| Provider effects | Reply lost after success; provider lacks key | UNKNOWN and explicit capability/contract limit |
| Quorum/state | One zone fails or leader isolates | Safe commit/history/current authority and surviving capacity |
| Partition scale | One key owns 25% of load | Separate strict serial ceiling from fleet average |
| Cache serving | Cache fleet disappears | Safe origin admission, stale policy and recovery load |
| Metadata visibility | Cleanup races finalisation | Shared conditional guard and exact object/version |
| Budget | Two devices spend final allowance | Atomic conserved allocation; no independent overspend |
| Cost | Cross-region replication budget is removed | Identify which durability/latency/availability promise must change |

A late curveball receives a bounded adaptation and an honest remaining risk. It does not justify skipping the recap or adding a second unrelated architecture.

## Companion alternative — 40 minutes of design time

The original Companion pp.8–17 assumes a longer interview includes introductions and candidate questions outside about 40 minutes of design. Its clock is preserved here as a **separate optional rehearsal format**. Do not use its 8-minute scope gate inside the default 60-minute round.

| Design minute | Focus |
| --- | --- |
| 0–8 | Requirements, exclusions, quality targets and invariant |
| 8–12 | Interfaces and success/retry semantics |
| 12–15 | Initial architecture and source of truth |
| 15–20 | Data and decision-driving estimate |
| 20–32 | Deep dive and curveball |
| 32–37 | Reliability and trade-offs |
| 37–40 | Recap |

Its gates are an architecture by 15, a real deep dive by 25, and closure from 37. Agree this alternative before starting. The source and default clocks are intentionally not combined.

## Ten-category interview evidence sheet

Use 1 = missing/wrong; 2 = named without defence; 3 = coherent but shallow; 4 = defensible with a material gap; 5 = rigorous, concise and failure-aware. Requirements/scoping carry particular weight. Record observations before deciding a verdict. Scores are practice evidence, not a calibrated hiring probability.

| Category | Evidence for a strong answer | Score /5 | Exact observation or miss |
| --- | --- | --- | --- |
| Requirements and scoping | Critical journeys/invariant and measurable NFRs; explicit exclusions; first-third scoping; achievable hour | | |
| Interface | Operation shapes, identity, authorisation, acknowledgement, error and retry contract | | |
| Architecture clarity | Another engineer can trace write/read/async/repair; authority and copies distinct | | |
| Data modelling | Entities, relationships, keys/indexes, transaction scope, placement and lifecycle fit operations | | |
| Estimation | Activity-to-rate/peak where relevant; units and threshold checked; number changes a choice | | |
| Deep-dive depth | Concrete race, commit/authority boundary, partial failure and recovery proof | | |
| Reliability | User impact, SLO population, failure capacity, detection, degradation, repair and pass condition | | |
| Trade-offs | Real alternative, consequence and trigger to revisit it | | |
| Communication | Clear reasoning under pushback; explicit uncertainty; candidate drives | | |
| Pacing | Completes a bounded design, responds to 45-minute warning and delivers scale/reliability recap | | |

### Verdict rules and post-round response

Give the plain verdict **at the bar** or **strong-but-below**. Do not average away a serious correctness defect. At the bar requires a bounded contract, a coherent complete architecture, a deep dive that survives relevant race/failure challenges and a recap tying the design to scale/reliability. A polished drawing with an unsafe failover or unsupported external guarantee remains strong-but-below. State exactly what observable improvement would move it up.

After the timer, provide these in order:

1. Brief scorecard with evidence in all ten categories.
2. Plain verdict and the precise change required to improve it.
3. A complete model design covering the agreed scope, interfaces, schema/partitioning, four paths, deciding number, deep dive, reliability and trade-off.
4. A sharper version of the candidate's weak explanation, with reusable phrasing where helpful.
5. **Single biggest weakness:** one sentence naming the missing mechanism or reasoning habit.
6. A changed-domain or moved-failure retest. Raise one dimension of difficulty after a clean round.

Do not substitute the model for the candidate's score: an answer given after feedback is guided learning. Keep it in the record as such.

### Example of sharper phrasing

Weak: “Three replicas means we won't lose data.”

Sharper: “Success follows the specified durable quorum commit and application. Replicas are placed across the failure domains we promise to survive; only a log-eligible leader can take over. An isolated old leader cannot make a new valid commit or serve a current read without proving authority. I will test an acknowledged write through zone loss, then verify the surviving group has enough useful capacity.”

Weak: “The payment timed out, so we retry it.”

Sharper: “The timeout leaves multiple possible histories. I have a durable logical operation and unresolved attempt, but not proof that the provider failed. I will use its supported key or reliable reference lookup; without that cooperation we must expose UNKNOWN and choose an explicit risk or manual-repair policy.”

Weak: “The cache reduces load.”

Sharper: “At 100,000 eligible reads/s and 10,000/s safe origin capacity, the mathematical minimum hit rate is 90%. I need margin for skew, expiry and cold recovery. On cache loss I will bound origin misses instead of forwarding the full rate, and I will state which stale answers remain safe.”

## Two held-out mock families

An interviewer chooses a prompt the candidate has not already practised or read. If a prompt below is already familiar, change its domain and hard boundary; do not call a memorised replay an unseen test. Reveal the model only after the timed attempt.

### Mock A — Searchable document catalogue

**Prompt.** Users publish documents and search permitted content. Permission revocation must prevent newly unauthorised reads, while indexing can lag. Clarify the traffic, freshness and failure contract rather than assuming a brand-name search service solves it. **One curveball:** indexing falls two hours behind during a tokenizer change.

<details><summary>Post-round model for Mock A</summary>

Scope authenticated create/update/delete, permission change, search and authorised content fetch. Exclude collaborative editing and global public-web crawling. Define search freshness separately from permission enforcement. A document becoming absent from the search index is an availability/freshness issue; exposing its contents after a current revocation is an authorisation issue. Negotiate the revocation consistency boundary and cache lifetime before drawing.

Use `POST /documents` and version-conditional updates with stable operation identity; `POST /documents/{id}/permissions` returns a committed ACL version; `GET /search?q=&cursor=` returns permitted candidates under the chosen policy; `GET /documents/{id}` performs authoritative access checks. Document ID/version, immutable content reference, ACL version and metadata are authoritative. The inverted index stores document/source version, tokenisation version and search fields, but is a derived candidate generator. Index by document identity; source permissions may be owner/tenant partitioned, with an explicit access-check path.

Commit document/permission changes and outbox together. Indexers apply only current source versions and preserve tombstones so delayed old events cannot resurrect content. Search obtains candidate IDs, checks authoritative access before exposing protected snippets/content and handles stale candidates according to policy. A current permission result cannot be replaced by an old index ACL just because it is faster. Freshly denied candidates are filtered; pagination/limits must account for filtering without falsely claiming complete ranked results.

Only estimate numbers that select the design. For an agreed hypothetical 10,000 searches/s returning 20 candidates, naive per-candidate checks imply up to 200,000 permission checks/s; batch by owner/tenant and benchmark the current-authority lookup rather than silently caching revocations beyond the promise. Payload size and document update rate separately size index ingestion. These are hypothetical assumptions to negotiate, not facts about the prompt.

The deep dive is a checkpointed rebuild: capture a consistent source snapshot/change position, build the new tokenisation index while retaining subsequent changes, catch up through a known watermark, validate coverage/ACL behaviour and switch a versioned alias. Old events are rejected by source version. If lag exceeds retained change history, take a new snapshot/bridge; a checkpoint cannot reconstruct deleted events. A two-hour tokenizer backlog can make search stale while authoritative reads and permission changes continue. Expose freshness, slow or pause cutover, reserve replay capacity and protect live source reads.

Repair is scoped by tenant/document/version, uses conditional writes and audit evidence, and tests deletion propagation. Monitor oldest indexed-change age, source-to-index version gap, denied stale candidates, search latency, rebuild progress and replay impact. A release passes only when new index coverage and permission behaviour are verified, with a safe alias rollback that accounts for schema compatibility. A stale read-only cache is acceptable only for data whose access contract permits it.

Trade off fresh complete search against ingestion cost; preserve access correctness even when it reduces results or availability. An index as the sole ACL authority is rejected for the negotiated immediate-revocation requirement. A single synchronous transaction with the search engine would require actual cross-system support and increase write coupling. Recap: authoritative document/ACL changes are durable, indexing is versioned derived work, search candidates are permission-checked and rebuild has a retained change bridge. We accept search lag while protecting the stronger access boundary.

</details>

### Mock B — Shared API rate and concurrency control

**Prompt.** Several regions serve one tenant's API traffic. Protect a scarce downstream service and implement a paid tenant allowance. Clarify whether the allowance is strict or approximate and whether it is rate, concurrency or a lifetime budget. **One curveball:** a region loses its control-plane connection while requests continue.

<details><summary>Post-round model for Mock B</summary>

Scope request admission, per-tenant policy, rate/concurrency decisions and usage visibility. Exclude payment processing and application business logic. Distinguish a token bucket's burst/rate budget from active work slots and from a hard monetary/storage budget. A 100 requests/s rate policy can still create thousands of simultaneous slow requests; concurrency protection needs its own release/expiry rule.

Use an internal `Acquire {tenant,operation_id,cost,policy_version}` returning grant/deny/retry guidance, a completion/release operation for concurrency slots, and a versioned policy update. Retrying an acquire must not spend a second quota unit when the contract treats it as the same logical request. Persist authoritative policy version and conserved global allocations where strictness demands them. Edge-local counters may be approximate only under a disclosed overshoot bound.

For a token bucket with capacity B and refill r, compute available tokens from elapsed time under a specified clock and atomically consume cost when sufficient. Region allocations can reserve disjoint bounded slices from a global authority, then enforce them locally. Conservation requires the sum of outstanding grants plus spent/committed usage within the relevant window to stay within the chosen budget. Reclaiming an expired regional slice is unsafe if an old region can still spend it; use resource-enforced epochs/leases with the required time contract or wait for a closure/settlement proof. A fresh control-plane allocation does not automatically fence the old region's data plane.

A concrete negotiated illustration: downstream safe useful rate is 2,000/s, three healthy regions normally offer 800/s each, so 2,400/s exceeds it before retry load. Allocate a total below safe capacity with margin, rather than granting each region an independent 2,000/s. If mean downstream duration becomes 0.5 seconds at 1,600 admitted/s, stable mean concurrency is about 800; choose a tested concurrency bound with memory/connection/headroom evidence, not the same integer as the rate limit. A latency percentile is not the mean in Little's Law.

The write/admission path authorises the tenant, reads/applies the required policy version, atomically grants bounded tokens/slots and forwards only allowed requests. The read path reports current policy and labelled usage. Async usage aggregation supports billing/analytics but cannot authorise strict new spend. Repair reconciles grants/completions by identity, detects leaked slots and audits policy versions without double-freeing an active request. External work must be considered unresolved if its completion acknowledgement disappears; blindly reissuing a concurrency slot may exceed the bound while it still runs.

When a region loses the control plane, it may use only a valid already allocated slice under the proven expiry/authority contract. It must not mint new global entitlement. Depending on policy, it fails closed on exhausted/expired strict grants or continues a bounded approximate rate with a published maximum overshoot. Protect existing work and return explicit throttling/unavailability. A global coordination failure can sacrifice admission availability to preserve a hard budget; that is the named trade-off.

Monitor useful accepted rate, denial rate, active concurrency, token/slice age, outstanding allocation sum, retry amplification and downstream latency/error. Test a paused old allocator resuming after reassignment, policy-version reordering and lost completion. The pass condition is the chosen strict bound or explicit overshoot limit holds through the partition. Recap: separate rate, concurrency and entitlement, conserve strict allocations at an authority boundary, enforce bounded local grants, and expose the availability/cost paid for global strictness.

</details>

## Practice evidence and readiness

Use the Companion's failure-lab dimensions separately: invariant, durable facts, mechanism and failure/trade-off, each 0–2. Its 0–3/4–5/6–7/8 anchors mean reconstruct/explain gap/move failure/transfer. This score is not interchangeable with the ten-category interview rubric.

| Date | Prompt/family | Guided or unseen? | Clock | Biggest missing boundary | Next changed condition | Delayed result |
| --- | --- | --- | --- | --- | --- | --- |
| | | | | | | |

Before the next mock, choose one weak boundary, reconstruct without notes, move the failure one step earlier/later and deliver a 90-second defence. A smoother answer that still misses the same correctness boundary remains the same weakness. After two clean unseen rounds in different families, increase one constraint at a time. This is an evidence-based practice progression in the ordinary sense of recording observed attempts; no measured retention or interview-pass guarantee is claimed.

### End-of-round recap frame

“The system serves [bounded journey] at [relevant scale] through [main path]. [Invariant] is enforced when [precise records/authority check] commit. During [important failure], users see [honest degradation], and recovery uses [retained evidence and bounded repair]. We accept [latency/cost/availability/complexity] to preserve [property]. The next threshold to validate is [specific risk].”

## Source and qualification register

The seven cases retain H176–212's distinct contracts. N0 remains H59–61. Companion routes are C19–20; mechanism/whiteboard/evidence practice C21/30–31/54/61–62; transfer T01–T05 C57–60; source alternative clock C8–17. The full 60-minute first-third-scoping contract, 45-minute warning, no-rescue behaviour and ten-category post-round assessment follow the user's practice instructions.

Material source shorthand is made explicit rather than copied as an unsafe guarantee:

- A three-replica label does not prove persistence, commit, election safety or surviving-zone capacity.
- A resource must enforce new authority; a routing update or issued token is insufficient by itself.
- Resharding catches up through the **final accepted write after cutoff**, not a stale watermark sampled earlier.
- A provider key expires within its documented scope; another provider does not share its memory.
- A source-side session guard orders quota release against metadata finalisation across separate authorities.
- A reconciliation row-version check also requires a consistent source snapshot/watermark and change bridge.
- Client-local allowance bookkeeping is not a trusted budget authority; per-file settlement writes remain until a proven batching design changes them.
- Hard quota holds at grant time; a later downgrade may create OVER_QUOTA without deleting existing data.
- A 100,000-second shortcut is refined when true demand crosses a capacity threshold.

Primary public mechanism references, checked 11 December 2026: [Raft](https://raft.github.io/raft.pdf), [PostgreSQL 18 constraints](https://www.postgresql.org/docs/18/ddl-constraints.html), [S3 multipart uploads](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html), [Kafka 4.1 design](https://kafka.apache.org/41/design/design/), [Stripe API idempotency](https://docs.stripe.com/api/idempotent_requests), and [Google SRE SLO practice](https://sre.google/workbook/implementing-slos/). The models are authored architectural reasoning using supplied course sources and stated hypothetical inputs, not production benchmarks or product endorsements.
