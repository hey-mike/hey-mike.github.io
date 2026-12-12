# Systems Architecture — glossary and traps

All 135 glossary headings from the *Systems Architecture Handbook* (first edition, pp. 213–222), retained as a lookup reference with their first teaching location. Definitions and cautions are adapted and reflowed from that supplied source. Consult a term when it blocks a design decision; memorising this list is not a prerequisite.

A module number names the primary explanation. The worked lesson, its reasoning check and its failure trace establish the useful meaning; an expanded acronym alone does not. “Watch” names a common misuse.

## 2PC

**First taught:** Lesson 4.6 · **Handbook source:** p. 213.

**Expansion:** Two-Phase Commit.

An atomic-commit protocol with a prepare phase followed by commit/abort for participating resources.

**Watch:** Classic forms can block while the decision is uncertain; it is not synonymous with Raft or saga.

## ACID

**First taught:** Lesson 3.1 · **Handbook source:** p. 213.

**Expansion:** Atomicity, Consistency, Isolation, Durability.

Four transaction properties: all-or-nothing changes, preserved rules, controlled concurrent execution and persistence under the stated failure model.

**Watch:** ACID consistency concerns data rules; it is not the same question as replica-read consistency.

## Acknowledgement / ACK

**First taught:** Lesson 1.3 · **Handbook source:** p. 213.

**Expansion:** Acknowledgement.

A response confirming a specified stage: received, persisted, committed or processed. The interface must name which stage.

**Watch:** A broker ACK does not mean the consumer completed an external side effect.

## Admission control

**First taught:** Lesson 5.8 · **Handbook source:** p. 213.

Deciding whether to accept new work while capacity, quotas or deadlines can still be respected. Rejected work should not be described as durably accepted.

**Watch:** It protects capacity; report rejection so success metrics do not hide demand.

## API

**First taught:** Lesson 1.5 · **Handbook source:** p. 213.

**Expansion:** Application Programming Interface.

A contract describing operations, inputs, outputs, errors and their meaning. An endpoint is one address or operation within that contract.

**Watch:** An API shape alone does not define acknowledgement, retry or consistency semantics.

## Asynchronous processing

**First taught:** Lesson 1.7 · **Handbook source:** p. 213.

Accepted work completes later, separately from the initiating request. Durable handoff and a queryable state make that separation recoverable.

**Watch:** Returning quickly does not prove that accepted work survives a crash.

## At-most-once / at-least-once

**First taught:** Lesson 4.2 · **Handbook source:** p. 213.

At-most-once delivery permits loss while avoiding repeated delivery within its stated protocol boundary. At-least-once delivery retries unfinished delivery under persistence, retention and eventual recovery assumptions, so repeats are possible.

**Watch:** Delivery count and number of externally visible effects are different questions.

## Atomicity

**First taught:** Lesson 1.1 · **Handbook source:** p. 213.

The changes inside a defined boundary take effect together, or none do. For example, commit the request key and business record in one database transaction.

**Watch:** The boundary does not automatically include a remote service.

## Authentication

**First taught:** Lesson 7.4 · **Handbook source:** p. 213.

Establishing who the caller is, such as validating a service identity or user credential.

**Watch:** Knowing identity does not establish permission to access a particular tenant or record.

## Authorisation / ACL

**First taught:** Lesson 7.4 · **Handbook source:** p. 213.

**Expansion:** Access Control List (ACL).

Authorisation decides what the identified caller may do. An ACL records allowed actions for identities or groups on a resource.

**Watch:** Check resource and tenant permissions; stale cached permissions can remain unsafe.

## Authoritative source / source of truth

**First taught:** Lesson 1.1 · **Handbook source:** p. 213.

The record, log or owner whose state decides the valid value for a specified entity. Derived copies can be checked or rebuilt against it.

**Watch:** Name the authority per entity or field; not every store can independently decide truth.

## Availability

**First taught:** Lesson 1.3 · **Handbook source:** p. 214.

The ability to serve eligible operations successfully under a defined measurement and failure model.

**Watch:** A running process is not proof that the user journey is available.

## B-tree

**First taught:** Lesson 2.2 · **Handbook source:** p. 214.

A balanced, ordered search-tree family used for indexes and stores. It supports locating a key and scanning adjacent keys.

**Watch:** This data structure does not determine transaction isolation or replication guarantees.

## Backfill

**First taught:** Lesson 7.7 · **Handbook source:** p. 214.

Populate missing or newly required historical data, usually in bounded batches with progress checkpoints.

**Watch:** Bridge historical copying and live updates so there is no gap at cutover.

## Backoff and jitter

**First taught:** Lesson 4.1 · **Handbook source:** p. 214.

Backoff delays retries, often with increasing waits. Jitter randomises those waits so many callers do not retry simultaneously.

**Watch:** Neither creates downstream capacity or makes a non-idempotent retry safe.

## Backpressure

**First taught:** Lesson 5.8 · **Handbook source:** p. 214.

A signal or control that reduces upstream production or intake when downstream work cannot keep up.

**Watch:** An unbounded queue merely stores an ever-growing mismatch.

## BASE

**First taught:** Lesson 3.4 · **Handbook source:** p. 214.

**Expansion:** Basically Available, Soft state, Eventually consistent.

A broad design shorthand favouring availability and convergence over immediate agreement in some paths. Soft state may change as replicas converge.

**Watch:** It is not a precise database guarantee or a replacement for an invariant.

## Blast radius

**First taught:** Lesson 7.5 · **Handbook source:** p. 214.

The scope of damage from a failure: one key, tenant, shard, cell, zone, region or the entire service.

**Watch:** Counting isolated tenants does not necessarily measure the fraction of affected traffic.

## Bloom filter

**First taught:** Lesson 2.3 · **Handbook source:** p. 214.

A compact membership test that can say definitely absent or possibly present for the set it represents.

**Watch:** A positive result needs verification; this probabilistic structure is not the source of truth.

## Bounded staleness

**First taught:** Lesson 3.4 · **Handbook source:** p. 214.

A contract limiting how old a returned copy may be, expressed as time or versions with a defined enforcement method.

**Watch:** Eventually consistent alone does not promise a maximum delay.

## Broker

**First taught:** Lesson 4.2 · **Handbook source:** p. 214.

The server or service that stores/routes messages between producers and consumers according to a queue or log contract.

**Watch:** Its acknowledgement contract and persistence settings must be stated.

## Bulkhead

**First taught:** Lesson 7.2 · **Handbook source:** p. 214.

A separate resource pool, queue or concurrency budget that prevents one dependency or tenant exhausting all shared capacity.

**Watch:** Isolation must extend to the underlying bottleneck, not only the service name.

## Burn rate

**First taught:** Lesson 7.1 · **Handbook source:** p. 214.

Observed bad-event ratio divided by the error ratio allowed by an SLO. A 1% failure ratio against a 99.9% SLO is 10 times the allowed ratio.

**Watch:** Specify the measurement window; instantaneous burn alone is not a paging policy.

## Bytes, bits, decimal and binary units

**First taught:** Lesson 5.2 · **Handbook source:** p. 214.

A byte contains eight bits. Decimal kB/MB/GB use powers of 1,000; binary KiB/MiB/GiB use powers of 1,024. Rates include “per second”.

**Watch:** Use one stated convention and do not confuse a data volume with bandwidth.

## Cache-aside

**First taught:** Lesson 5.5 · **Handbook source:** p. 214.

The application checks the cache, loads from the authoritative store on a miss, then populates the cache.

**Watch:** A cache miss or stale fill needs origin protection and a freshness policy.

## Canary release

**First taught:** Lesson 7.7 · **Handbook source:** p. 214.

Expose a new version to a limited slice of traffic, check outcomes, then expand or stop rollout.

**Watch:** A canary cannot protect data if the first write already makes rollback incompatible.

## CAP

**First taught:** Lesson 3.4 · **Handbook source:** p. 214.

**Expansion:** Consistency, Availability, Partition tolerance.

Under a network partition, the classic result prevents guaranteeing both linearizable responses and a response from every non-failing node for every request.

**Watch:** Not a universal “choose any two” shopping rule; define the operation and failure.

## CAS

**First taught:** Lesson 3.1 · **Handbook source:** p. 215.

**Expansion:** Compare-and-swap / compare-and-set.

An atomic operation updates a value only if its expected value or version still matches. A version mismatch rejects the stale attempt.

**Watch:** A separate read followed by an unconditional write is not CAS.

## Causal consistency

**First taught:** Lesson 3.4 · **Handbook source:** p. 215.

Reads preserve cause-before-effect relationships between operations; concurrent operations can remain unordered.

**Watch:** Causality is not a universal total order or an automatic conflict resolver.

## CDC

**First taught:** Lesson 4.3 · **Handbook source:** p. 215.

**Expansion:** Change Data Capture.

Expose committed source-database changes to consumers, often from a transaction log.

**Watch:** CDC carries changes; it does not itself define the desired business event schema.

## CDN

**First taught:** Lesson 5.6 · **Handbook source:** p. 215.

**Expansion:** Content Delivery Network.

Distributed serving/cache locations place eligible content closer to clients and reduce origin work.

**Watch:** Access control, cache keys and invalidation still matter; origin and client egress differ.

## Checkpoint

**First taught:** Lesson 4.4 · **Handbook source:** p. 215.

A durable record of progress used to resume work after interruption: an offset, cursor, stage or snapshot position.

**Watch:** Its relationship to effects must be safe; progress recorded too early can skip work.

## Circuit breaker

**First taught:** Lesson 7.2 · **Handbook source:** p. 215.

Temporarily stop calls to a failing dependency, then probe for recovery before resuming normal traffic.

**Watch:** Different from a timeout, which bounds an individual wait.

## Commit / commit token

**First taught:** Lesson 3.5 · **Handbook source:** p. 215.

Commit makes a transaction or replicated-log decision final under its protocol. A commit token identifies the resulting version or log position for a later read.

**Watch:** Received, committed and applied are distinct stages.

## Compaction

**First taught:** Lesson 2.3 · **Handbook source:** p. 215.

Reorganise stored records or segments to merge runs, reclaim obsolete versions or retain the required history.

**Watch:** Deletion is safe only after the retention, replica and recovery conditions permit it.

## Composite index / key

**First taught:** Lesson 2.2 · **Handbook source:** p. 215.

An index or key formed from multiple fields, such as (user_id, created_at, id). Field ordering determines useful lookups and scans.

**Watch:** A composite index is not automatically the partition key.

## Concurrency

**First taught:** Lesson 5.4 · **Handbook source:** p. 215.

The amount of work in progress at the same time, including whatever queued or executing work your boundary counts.

**Watch:** It is not throughput. Slow requests can increase concurrency at unchanged arrival rate.

## Consensus

**First taught:** Lesson 3.6 · **Handbook source:** p. 215.

A protocol for participants to agree on a decision or sequence despite specified failures. Replicated logs use it to maintain one committed history.

**Watch:** Majority counting is one ingredient, not the whole protocol.

## Consistency (read/replica)

**First taught:** Lesson 3.4 · **Handbook source:** p. 215.

The contract for which writes a read must observe and how observations relate across clients or copies.

**Watch:** Do not substitute it for transaction isolation, durability or duplicate-effect control.

## Consistent hashing

**First taught:** Lesson 2.4 · **Handbook source:** p. 215.

A partition-placement technique that limits how many keys move when membership changes.

**Watch:** The word consistent refers to placement stability, not strong read consistency.

## Consumer group

**First taught:** Lesson 4.2 · **Handbook source:** p. 215.

A named set of consumers coordinating progress over a retained log; different groups maintain independent checkpoints.

**Watch:** Partition ownership and committed offsets do not automatically fence external effects.

## Control plane / data plane

**First taught:** Lesson 1.7 · **Handbook source:** p. 215.

The control plane decides placement, ownership or policy. The data plane handles the actual reads, writes or deliveries using those decisions.

**Watch:** Changing a directory does not by itself stop a stale writer at storage.

## CPU / I/O

**First taught:** Lesson 5.4 · **Handbook source:** p. 215.

**Expansion:** Central Processing Unit / Input–Output.

CPU work is computation; I/O moves data to or from storage, networks or devices. Different operations stress different resources.

**Watch:** Requests per second alone does not reveal the limiting resource.

## CQRS

**First taught:** Lesson 1.7 · **Handbook source:** p. 216.

**Expansion:** Command Query Responsibility Segregation.

Separate the model used for commands (changes) from models used for queries (reads). They may initially share one database.

**Watch:** CQRS does not require event sourcing or separate services.

## CRDT

**First taught:** Lesson 6.3 · **Handbook source:** p. 216.

**Expansion:** Conflict-free Replicated Data Type.

A replicated data type with mathematically constrained update/merge rules so replicas converge after receiving the same updates.

**Watch:** Convergence does not automatically preserve arbitrary business constraints.

## CRUD

**First taught:** Lesson 1.5 · **Handbook source:** p. 216.

**Expansion:** Create, Read, Update, Delete.

The four basic categories of operations on stored resources.

**Watch:** A business operation may need a richer state machine than generic CRUD.

## Cursor / keyset pagination

**First taught:** Lesson 6.1 · **Handbook source:** p. 216.

A continuation token or last-seen ordered key used to fetch the next part of a collection.

**Watch:** Use a stable order and tie-breaker; a cursor alone does not create a snapshot.

## DB / SQL

**First taught:** Lesson 2.1 · **Handbook source:** p. 216.

**Expansion:** Database / Structured Query Language.

A database stores and manages data. SQL is a language for defining and querying relational data and issuing changes.

**Watch:** A language label does not state the engine’s isolation or deployment model.

## Deadline / timeout

**First taught:** Lesson 5.4 · **Handbook source:** p. 216.

A deadline is the latest acceptable completion time; a timeout limits a particular wait. Propagate remaining budget through downstream work.

**Watch:** Stopping the local wait does not prove the remote action stopped.

## Deadlock

**First taught:** Lesson 3.3 · **Handbook source:** p. 216.

A cycle of waiting: transaction A holds a lock B needs, while B holds one A needs.

**Watch:** A database may abort one participant; the caller needs a safe full-transaction retry.

## Deduplication

**First taught:** Lesson 4.1 · **Handbook source:** p. 216.

Recognise repeated identities and suppress repeated processing or effects within a defined scope and retention window.

**Watch:** A non-atomic “already seen?” check can race.

## Derived state / materialised view

**First taught:** Lesson 2.1 · **Handbook source:** p. 216.

Data computed or copied from an authoritative source for a particular read path. A materialised view stores a precomputed query result.

**Watch:** Define freshness, source version and a rebuild path.

## DLQ

**First taught:** Lesson 4.2 · **Handbook source:** p. 216.

**Expansion:** Dead-Letter Queue.

A separate holding area for work that cannot be processed normally, with diagnostics and an owner for repair or replay.

**Watch:** Skipping a poison message may violate required ordering.

## Durability

**First taught:** Lesson 1.1 · **Handbook source:** p. 216.

The promise that acknowledged state survives specified failures under a persistence and recovery protocol.

**Watch:** “Written to memory” and “replicated” do not identify the actual failure guarantee.

## Epoch / term

**First taught:** Lesson 3.7 · **Handbook source:** p. 216.

A generation number distinguishing successive owners or configurations. Raft uses terms to distinguish election periods.

**Watch:** Comparisons are meaningful only within the same generation/ownership scheme.

## Erasure coding

**First taught:** Lesson 2.5 · **Handbook source:** p. 216.

For a code with the any-k reconstruction property, encode an object into k data and m parity fragments; any k valid fragments reconstruct it. Place fragments across the failure domains the design must survive. The raw coding overhead is (k + m) / k, so 6 + 3 gives 1.5 times the logical bytes.

**Watch:** The any-k property depends on the code; placement determines which domain failures leave k fragments. A conventional full reconstruction may need k surviving fragments, but repair bandwidth depends on the coding scheme. Coding overhead alone does not establish write availability, repair time or a cost advantage over replication.

## Error budget

**First taught:** Lesson 7.1 · **Handbook source:** p. 216.

The amount of eligible failure allowed by an SLO during its measurement window.

**Watch:** Request-based failure budgets and time-based downtime budgets are not interchangeable without assumptions.

## Event log / stream

**First taught:** Lesson 4.2 · **Handbook source:** p. 216.

A retained ordered history with positions, usually ordered per partition. Consumers track progress separately.

**Watch:** A consumer acknowledgement need not delete the record for other consumers.

## Event sourcing

**First taught:** Lesson 1.7 · **Handbook source:** p. 216.

Store an authoritative sequence of domain changes and derive current state from that history.

**Watch:** Publishing events from a database does not necessarily make the application event-sourced.

## Event time / processing time

**First taught:** Lesson 6.5 · **Handbook source:** p. 217.

Event time is when an event occurred according to its timestamp. Processing time is when an operator handles it.

**Watch:** Late arrival can put an event into an earlier event-time window.

## Eventual consistency

**First taught:** Lesson 3.4 · **Handbook source:** p. 217.

If updates stop and communication/reconciliation continues under the model, replicas eventually converge.

**Watch:** It does not by itself specify a time bound or preserve every business invariant.

## Exactly-once / effectively-once

**First taught:** Lesson 4.4 · **Handbook source:** p. 217.

State the boundary: a transactional processing system may commit an effect once despite repeated attempts. “Effectively-once” describes one logical visible result achieved through idempotency.

**Watch:** Neither phrase extends automatically to an external provider.

## Expand–contract

**First taught:** Lesson 7.7 · **Handbook source:** p. 217.

Evolve a live schema by first adding compatible structures, migrating readers/data, then removing obsolete structures after validation.

**Watch:** Rollback requires old code to understand the persisted data that now exists.

## Failover

**First taught:** Lesson 3.6 · **Handbook source:** p. 217.

Transfer serving or write authority after an owner becomes unavailable.

**Watch:** Safe promotion requires current history and fencing, not only rerouting traffic.

## Fan-out

**First taught:** Lesson 6.2 · **Handbook source:** p. 217.

One accepted action creates work for multiple recipients, partitions or downstream services.

**Watch:** Count multiplied work, not only incoming API requests.

## Fencing token

**First taught:** Lesson 3.7 · **Handbook source:** p. 217.

A monotonically increasing authority token checked at the protected operation. After a store installs a newer token, stale-token writes are rejected.

**Watch:** Issuing a token elsewhere does not instantly update the protected resource.

## FIFO

**First taught:** Lesson 4.2 · **Handbook source:** p. 217.

**Expansion:** First In, First Out.

A queue ordering policy that serves earlier-enqueued items before later ones within its defined scope.

**Watch:** Retries, multiple consumers or priority lanes can change completion order.

## Headroom / saturation

**First taught:** Lesson 5.7 · **Handbook source:** p. 217.

Headroom is usable capacity beyond current demand. Saturation means a constrained resource is full or near its safe limit.

**Watch:** A fleet average can hide one saturated key, shard or dependency.

## Hot key / skew

**First taught:** Lesson 5.7 · **Handbook source:** p. 217.

A key, tenant or shard receives disproportionate work. Skew is the uneven distribution itself.

**Watch:** Adding ordinary partitions does not split an indivisible strict-ordering key.

## HTTP

**First taught:** Lesson 1.5 · **Handbook source:** p. 217.

**Expansion:** Hypertext Transfer Protocol.

An application protocol defining request methods, response statuses and representation semantics.

**Watch:** A 202 Accepted response does not mean the requested processing has finished.

## Idempotency / idempotency key

**First taught:** Lesson 1.5 · **Handbook source:** p. 217.

Repeating the same logical operation has no additional intended effect. A stable key binds retries to one operation and its result.

**Watch:** The key and local effect must share enforcement; external effects need their own contract.

## Invariant

**First taught:** Lesson 1.1 · **Handbook source:** p. 217.

A rule that must remain true across concurrent actions, retries and failure: for example, confirmed bookings must not overlap.

**Watch:** “Use a database” is not the invariant; identify the rule and where it is enforced.

## Isolation

**First taught:** Lesson 3.1 · **Handbook source:** p. 217.

The permitted interactions between concurrent transactions: what each may read and which combinations may commit.

**Watch:** Being inside a transaction does not automatically mean serializable isolation.

## ISR

**First taught:** Lesson 4.2 · **Handbook source:** p. 217.

**Expansion:** In-Sync Replicas.

Kafka’s tracked replica set eligible under its catch-up rules. Producer acknowledgement and minimum-ISR settings interact with availability and durability.

**Watch:** “In sync” is a protocol condition, not a promise that every replica always has identical bytes.

## JSON

**First taught:** Lesson 1.5 · **Handbook source:** p. 218.

**Expansion:** JavaScript Object Notation.

A text format representing objects, arrays and values; often used for API payloads and JWT claims.

**Watch:** A data format is not authentication, validation or an API contract.

## JWT

**First taught:** Lesson 7.4 · **Handbook source:** p. 218.

**Expansion:** JSON Web Token.

A format for carrying claims. Claims may be signed/integrity-protected and can also be encrypted in an appropriate representation.

**Watch:** Decoding is not validation; a signed token is not automatically confidential or currently authorised.

## Leader / follower

**First taught:** Lesson 3.5 · **Handbook source:** p. 218.

A leader accepts or orders writes for a replica group; followers receive replicated history.

**Watch:** Leader election must not promote a node that would discard required committed history.

## Lease

**First taught:** Lesson 3.7 · **Handbook source:** p. 218.

A time-limited right to own work or a resource, subject to a renewal and expiry protocol.

**Watch:** A paused process may resume after expiry; protected actions need the required authority check.

## Linearizability

**First taught:** Lesson 3.4 · **Handbook source:** p. 218.

Each operation appears to take effect at one instant between invocation and response, respecting real-time order of non-overlapping operations.

**Watch:** A later read must reflect a completed earlier write or a later one; serializability alone is different.

## Lost update / write skew

**First taught:** Lesson 3.2 · **Handbook source:** p. 218.

Lost update: one change overwrites another without preserving its intent. Write skew: separate writes based on a shared old view jointly break a rule.

**Watch:** Different updated rows can still violate one cross-row invariant.

## LSM-tree

**First taught:** Lesson 2.3 · **Handbook source:** p. 218.

**Expansion:** Log-Structured Merge-tree.

A storage-engine family that buffers writes and merges sorted stored runs over time.

**Watch:** It trades read/write/space costs; it does not imply eventual consistency.

## LSN

**First taught:** Lesson 7.7 · **Handbook source:** p. 218.

**Expansion:** Log Sequence Number.

A position in a database’s write-ahead log, usable to track replication or recovery progress within that log.

**Watch:** Do not compare positions from unrelated histories or logs without a defined mapping.

## LWW

**First taught:** Lesson 6.3 · **Handbook source:** p. 218.

**Expansion:** Last-Write-Wins.

Resolve concurrent versions by a chosen ordering marker, commonly a timestamp plus a tie-breaker.

**Watch:** Clock skew and discarded concurrent intent make this unsafe for some data types.

## Memtable / SSTable

**First taught:** Lesson 2.3 · **Handbook source:** p. 218.

**Expansion:** Sorted String Table (SSTable).

A memtable holds recent updates in memory. An SSTable is a sorted persistent table/file produced by flushing and later merged by compaction.

**Watch:** A memtable alone is not durable; recovery needs the configured log/persistence path.

## Misfire policy / occurrence

**First taught:** Lesson 4.8 · **Handbook source:** p. 218.

An occurrence identifies one scheduled execution. A misfire policy decides whether missed runs are skipped, collapsed to one run or caught up.

**Watch:** Repeated dispatch still needs stable occurrence identity and safe effects.

## MVCC

**First taught:** Lesson 3.2 · **Handbook source:** p. 218.

**Expansion:** Multiversion Concurrency Control.

Maintain multiple versions so a read can select data visible to its snapshot while other transactions change rows.

**Watch:** MVCC is a mechanism, not an isolation level; lock conflicts and write skew can still matter.

## Network partition / split brain

**First taught:** Lesson 3.6 · **Handbook source:** p. 218.

A network partition prevents groups of nodes communicating. Split brain occurs when multiple nodes act as exclusive authority at once.

**Watch:** Unreachability does not prove a node has stopped executing.

## Offset / consumer lag

**First taught:** Lesson 4.2 · **Handbook source:** p. 218.

An offset is a position within a log partition. Consumer lag measures how far processing or its checkpoint trails an explicitly chosen frontier.

**Watch:** Offsets from different partitions are not a global timestamp.

## Optimistic / pessimistic concurrency

**First taught:** Lesson 3.3 · **Handbook source:** p. 219.

Optimistic control validates that assumed versions still hold before committing. Pessimistic control acquires locks before performing protected work.

**Watch:** Contention, retry cost and lock duration determine the tradeoff.

## OT

**First taught:** Lesson 6.3 · **Handbook source:** p. 219.

**Expansion:** Operational Transformation.

Transform concurrent editing operations relative to other operations so replicas preserve a defined editing interpretation.

**Watch:** Specialised collaboration rules are needed; this is not a generic database conflict switch.

## p95 / p99 / tail latency

**First taught:** Lesson 5.4 · **Handbook source:** p. 219.

A percentile is a threshold at or below which the stated percentage of observed latencies falls. Tail latency describes slow-end behaviour.

**Watch:** A p99 value is not a maximum and must not replace the mean in Little’s Law.

## PACELC

**First taught:** Lesson 3.4 · **Handbook source:** p. 219.

**Expansion:** If Partition: Availability or Consistency; Else: Latency or Consistency.

A framework extending the partition discussion to coordination-related latency during healthy operation.

**Watch:** It frames trade-offs, not exact latency or a full database guarantee.

## Partition / shard

**First taught:** Lesson 2.4 · **Handbook source:** p. 219.

A subdivision of a dataset or ordered log used to distribute ownership and work. Logical partitions can be assigned to physical storage groups.

**Watch:** A data partition is different from a network partition.

## Partition key

**First taught:** Lesson 2.4 · **Handbook source:** p. 219.

The field or combination used to place related data/work in a partition, such as tenant ID plus a bucket.

**Watch:** High cardinality helps distribution but does not eliminate hot keys or cross-partition work.

## Peak factor (diurnal × burst)

**First taught:** Lesson 5.1 · **Handbook source:** p. 219.

The ratio of a peak rate to the daily average. A diurnal factor covers the busiest hour; a burst factor covers spikes inside it.

**Watch:** The two multiply; adding them understates the peak.

## Primary key / secondary index

**First taught:** Lesson 2.1 · **Handbook source:** p. 219.

**Expansion:** Primary Key (PK).

A primary key identifies a row uniquely. A secondary index supplies another access path, such as lookup by owner and creation time.

**Watch:** Every extra index has maintenance/storage costs; it need not be the data-placement key.

## Publish/subscribe

**First taught:** Lesson 4.2 · **Handbook source:** p. 219.

Producers publish events and interested independent consumers receive or discover them.

**Watch:** Fan-out is the relationship; durability, retention and ordering depend on the underlying system.

## Quorum

**First taught:** Lesson 3.5 · **Handbook source:** p. 219.

The required participant set for an operation under a protocol. A majority quorum has more than half of configured voters.

**Watch:** Quorum size alone does not establish durable commit, correct elections or valid reads.

## R, W, N / quorum overlap

**First taught:** Lesson 3.5 · **Handbook source:** p. 219.

N is the replica count; W is the required write acknowledgements; R is the read responses consulted. With a fixed set, R+W>N forces those sets to overlap.

**Watch:** Overlap alone is not a linearizability proof; versions, partial writes and failure rules still matter.

## Raft

**First taught:** Lesson 3.6 · **Handbook source:** p. 219.

A named consensus algorithm for a replicated log, with leader election, log replication and safety rules. Raft is a name, not an acronym.

**Watch:** The majority must follow the protocol, including log eligibility and commit conditions.

## Rate limit / token bucket

**First taught:** Lesson 5.9 · **Handbook source:** p. 219.

A rate limit restricts allowed demand by policy. A token bucket refills tokens over time and admits work while tokens remain, allowing a bounded burst.

**Watch:** Independent local buckets do not automatically enforce a strict global budget.

## Read / write amplification

**First taught:** Lesson 2.3 · **Handbook source:** p. 219.

The extra physical reads or writes needed per logical operation, caused by indexes, merging, replication or lookups.

**Watch:** Do not size storage traffic from user payload alone.

## Read Committed

**First taught:** Lesson 3.2 · **Handbook source:** p. 219.

An isolation level that excludes dirty reads of other transactions. In PostgreSQL, an ordinary SELECT takes a fresh committed snapshot for each statement and can also see its own transaction’s prior changes.

**Watch:** Two statements in one transaction can observe different committed states.

## Read-your-writes / monotonic reads

**First taught:** Lesson 3.4 · **Handbook source:** p. 220.

Read-your-writes lets a client observe its own committed update. Monotonic reads prevent that client moving backwards to an older version.

**Watch:** Neither alone guarantees that all clients observe the latest state.

## Reconciliation

**First taught:** Lesson 7.6 · **Handbook source:** p. 220.

Compare authoritative or independently reported state to find and resolve mismatches after missed changes or uncertain outcomes.

**Watch:** A repair policy must decide which evidence wins; blind retries are not reconciliation.

## Replay / retention

**First taught:** Lesson 6.6 · **Handbook source:** p. 220.

Replay reprocesses retained history. Retention defines how long or how much history remains available.

**Watch:** Replay needs safe effects and sufficient retained data; an expired log cannot repair an old cursor.

## Replica / replication lag

**First taught:** Lesson 3.5 · **Handbook source:** p. 220.

A replica holds a copy of a data subset. Replication lag measures how far its received, persisted or applied state trails a chosen source.

**Watch:** Name the lag stage; receipt is not the same as visibility to reads.

## Request hash

**First taught:** Lesson 1.5 · **Handbook source:** p. 220.

A digest of canonical request fields stored with an idempotency key to detect reuse for different intended operations.

**Watch:** It is not the operation identity or an automatic authorisation check.

## Reservation (quota)

**First taught:** Lesson 5.9 · **Handbook source:** p. 220.

A durable hold on part of a budget, granted atomically before work starts and later committed or released.

**Watch:** Expiry triggers a recovery decision, not permission to re-grant rights blindly. Close or fence any still-possible use before releasing a hold; reconcile abandoned reservations so usable capacity does not leak.

## REST

**First taught:** Lesson 1.7 · **Handbook source:** p. 220.

**Expansion:** Representational State Transfer.

An architectural style for resource-oriented interactions through a uniform interface; HTTP APIs often use it.

**Watch:** REST is not merely “JSON over HTTP”, nor an automatic consistency guarantee.

## RF

**First taught:** Lesson 3.5 · **Handbook source:** p. 220.

**Expansion:** Replication Factor.

The intended number of copies of a partition or record under a particular replication design.

**Watch:** Three copies do not state their failure-domain placement or acknowledgement rule.

## RPC / gRPC

**First taught:** Lesson 1.7 · **Handbook source:** p. 220.

**Expansion:** Remote Procedure Call (RPC).

RPC exposes a remote operation through a call-like interface. gRPC is a framework with typed service contracts and streaming support.

**Watch:** A remote call can time out after the remote effect; it is not a local function call.

## RPO / RTO

**First taught:** Lesson 7.3 · **Handbook source:** p. 220.

**Expansion:** Recovery Point Objective / Recovery Time Objective.

RPO sets acceptable recovery data-loss exposure, usually as time. RTO sets the target time to restore the specified service.

**Watch:** These are objectives, not measured replication lag or automatic failover guarantees.

## Saga / compensation

**First taught:** Lesson 4.6 · **Handbook source:** p. 220.

A workflow of local steps with durable progress and compensating business actions when later steps fail.

**Watch:** A refund or release is another operation; it is not a global database rollback.

## Serializable / strict serializability

**First taught:** Lesson 3.2 · **Handbook source:** p. 220.

Serializable transactions have outcomes equivalent to some serial order. Strict serializability additionally respects real-time order of non-overlapping transactions.

**Watch:** Serial execution equivalence does not by itself establish the extra real-time condition.

## Single-flight / cache stampede

**First taught:** Lesson 5.6 · **Handbook source:** p. 220.

Single-flight coalesces concurrent loads for the same key. A stampede occurs when many misses trigger duplicate origin work together.

**Watch:** Coalescing does not solve invalidation races or all-cache-loss capacity.

## SLI / SLO / SLA

**First taught:** Lesson 1.4 · **Handbook source:** p. 220.

**Expansion:** Service-Level Indicator / Objective / Agreement.

An SLI measures a user-visible property; an SLO is its target over a window; an SLA is an agreement that may specify consequences for missing commitments.

**Watch:** Define eligible events and successful outcomes before choosing a percentage.

## Snapshot / snapshot isolation

**First taught:** Lesson 3.2 · **Handbook source:** p. 220.

A snapshot defines a visible database view. Snapshot isolation commonly gives a transaction one stable view and detects direct write conflicts.

**Watch:** A snapshot is not necessarily a full copied database; write skew can remain.

## SRE

**First taught:** Lesson 7.1 · **Handbook source:** p. 221.

**Expansion:** Site Reliability Engineering.

Engineering practices for meeting service reliability goals through measurement, automation, capacity planning and recovery.

**Watch:** It is not simply collecting dashboards or aiming for unqualified 100% uptime.

## SSE / WebSocket

**First taught:** Lesson 6.1 · **Handbook source:** p. 221.

**Expansion:** Server-Sent Events (SSE).

SSE carries server-to-client events over a long-lived HTTP response. WebSocket supports bidirectional messages over an established connection.

**Watch:** Transport continuity does not replace durable cursors and reconnect recovery.

## State machine / state transition

**First taught:** Lesson 1.3 · **Handbook source:** p. 221.

Represent an operation with named states and permitted changes, for example ACCEPTED → RUNNING → SUCCEEDED.

**Watch:** Persist the transition rules and progress; a diagram alone cannot prevent invalid concurrent updates.

## Stateless service

**First taught:** Lesson 1.7 · **Handbook source:** p. 221.

A replaceable request-serving instance does not solely own durable user/session state needed for correctness.

**Watch:** It can still have disposable caches and open connections; the whole system is not stateless.

## Synchronous / asynchronous replication

**First taught:** Lesson 3.5 · **Handbook source:** p. 221.

Synchronous acknowledgement waits for specified replica progress. Asynchronous acknowledgement may precede remote persistence.

**Watch:** State exactly which progress is required and which failures acknowledged data survives.

## Tenant / cell

**First taught:** Lesson 7.5 · **Handbook source:** p. 221.

A tenant is a customer or isolation group. A cell is a bounded serving unit containing the resources for a subset of tenants or workload.

**Watch:** Physical separation, authorisation and capacity isolation are distinct checks.

## Throughput / QPS / RPS

**First taught:** Lesson 5.1 · **Handbook source:** p. 221.

**Expansion:** Queries Per Second / Requests Per Second.

Throughput is completed work per unit time. QPS and RPS count a specified query/request boundary. Arrival rate counts offered work instead.

**Watch:** One API request may generate several backend queries or delivery attempts.

## TLS / mutual TLS

**First taught:** Lesson 7.4 · **Handbook source:** p. 221.

**Expansion:** Transport Layer Security; mutual Transport Layer Security.

TLS protects a communication channel. Mutual TLS additionally authenticates both peers, commonly using certificates.

**Watch:** Transport identity and encryption do not grant application-resource permission.

## Tombstone

**First taught:** Lesson 2.3 · **Handbook source:** p. 221.

A stored deletion marker allowing replicas or offline consumers to learn that a record was removed.

**Watch:** Deleting the marker before all required histories can catch up may resurrect old state.

## TPS

**First taught:** Lesson 5.1 · **Handbook source:** p. 221.

**Expansion:** Transactions Per Second.

A rate of completed transactions at a named boundary. One transaction can include multiple statements or writes.

**Watch:** Do not equate TPS, SQL query rate and API request rate without a workload mapping.

## Transaction

**First taught:** Lesson 3.1 · **Handbook source:** p. 221.

A defined group of reads/writes committed or aborted as one unit with stated isolation and durability.

**Watch:** Identify the exact rows and invariant; an external provider is usually outside that unit.

## Transactional outbox

**First taught:** Lesson 4.3 · **Handbook source:** p. 221.

An event-intent record committed in the same local transaction as the business change, then published by a relay.

**Watch:** The relay may publish twice; consumers still need an idempotency boundary.

## TTL

**First taught:** Lesson 5.5 · **Handbook source:** p. 221.

**Expansion:** Time To Live.

A configured lifetime for a cache entry, lease, token or retained object, depending on context.

**Watch:** TTL is not one universal guarantee: cache expiry does not establish linearizable reads.

## UI / URL

**First taught:** Lesson 1.5 · **Handbook source:** p. 221.

**Expansion:** User Interface / Uniform Resource Locator.

UI is the user-facing interaction surface. A URL identifies a resource address used by clients, commonly on the web.

**Watch:** A visible success screen does not itself prove durable backend completion.

## Version / version vector

**First taught:** Lesson 6.3 · **Handbook source:** p. 222.

A version identifies an update or progress point. A version vector tracks progress per participant to distinguish causal ancestry from concurrent updates.

**Watch:** A wallclock timestamp is not by itself proof that one edit observed another.

## WAL

**First taught:** Lesson 2.3 · **Handbook source:** p. 222.

**Expansion:** Write-Ahead Log / Write-Ahead Logging.

Record recovery information durably before the corresponding data-page changes reach persistent storage. Recovery can redo required changes.

**Watch:** A local recovery log is not automatically a consumer event stream or backup.

## Watermark / time window

**First taught:** Lesson 6.5 · **Handbook source:** p. 222.

An event-time watermark represents progress used to decide when windows can produce results. A window groups events over a time range.

**Watch:** Late events can still arrive; configure correction, retention or rejection policy.

## Using the reference in practice

Close this reference and explain the term through one state transition: who acts, what is durable, what may fail, and what evidence permits recovery. If you can only repeat the definition, return to the named lesson and move the failure point in its example. Record read, explained, applied and recalled-later separately; a lookup is useful support, not evidence of independent recall.

## Provenance and qualifications

Source: *Systems Architecture Handbook*, first edition (2026), pp. 213–222; SHA-256 `23d4cc4f57eb08962267560e55448b9abd3a039eca84b842ec80bc4a71b49c01`. The 135 unique headings and teaching placements match the accepted course coverage register. The erasure-coding entry explicitly qualifies the code and repair model; at-least-once delivery explicitly requires eventual recovery. Product-specific details belong to the primary sources linked in the corresponding lessons.
