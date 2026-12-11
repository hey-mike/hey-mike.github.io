# Standalone Module 4.3 pilot — Outbox recovery exercise

This is a deterministic architecture exercise accompanying one outbox lesson. It is not a completed Module 4, a coding assignment, or a production certification. Use paper or a shared whiteboard. The core attempt takes about 20 minutes; the additional traces can be used on later days.

## Objective and assumptions

Explain the safe next action from the durable facts remaining after a crash. Separate the producer transaction, broker acceptance, consumer transaction and external effect.

The fictional service accepts order `O42` for tenant `T1` using request key `K7`. One logical event, `E9`, tells billing to create invoice `I8`. Identifiers are immutable within the stated operation and tenant scope. Both databases support atomic transactions and enforce the stated unique keys. Their acknowledged commits survive the process crashes in this exercise. The queue has durable acceptance into the intended destination, explicit consumer ACKs and redelivery of unacknowledged work. Retention covers the attempted recovery. Recovery processes eventually run and dependencies eventually become available.

These assumptions do not prove safety under loss of every durable copy, a regional disaster, corrupted application logic, or indefinite unavailability. They do not promise a completion deadline. No external payment is made in the base scenario.

## The records

| Boundary | Records and rules |
|---|---|
| Producer transaction P | `RequestKey(T1, create-order, K7, request_hash, O42)`, `Order(T1, O42)`, and `Outbox(T1, E9, O42, payload, published_at)` commit together. Request identity is unique; changing content under the same key is rejected. |
| Broker boundary Q | The relay publishes stable `E9`. Broker confirmation must establish acceptance into the intended durable destination. Only afterwards may the relay record `published_at`. Those two actions are not one atomic commit. |
| Billing transaction B | `Processed(billing, T1, E9, I8)` and `Invoice(T1, I8, O42)` commit together. The processed-event identity is unique. A competing attempt waits, conflicts, or retries according to the database; it never bypasses the unique key. |
| Consumer ACK | Billing ACKs only after verifying transaction B committed, including a prior commit found during redelivery. A lost ACK permits repeated delivery. |
| External extension X | Any provider charge is outside P, Q and B. Before invoking it, durably persist the stable logical-operation/provider reference and a pending or in-flight attempt. Any attempt without a recorded outcome is uncertain after a crash, including a crash before an explicit UNKNOWN status is saved. |

## Answer format

For each trace, write four short statements:

1. **Invariant:** the forbidden outcome this path must prevent.
2. **Facts:** which records are committed, which are absent, and what is unknown to each actor.
3. **Recovery:** who acts next, with which identity, and at which atomic boundary.
4. **Cost:** what delay, repeated work, retained state, rejection or uncertainty remains.

Do not award yourself credit for a component name such as “queue” or “transaction” without identifying what it protects.

## Guided attempt — finish the missing reasoning

The order transaction committed. The queue accepted `E9`. The relay crashes before setting `published_at`.

- Committed producer state: `K7 → O42`, `O42`, and ___ .
- Missing relay progress: ___ .
- Recovery can repeat ___ using event identity ___ .
- The first successful billing attempt commits ___ and ___ together.
- A later attempt must find ___ before acknowledging; it must not ___ .

## Independent core attempt

Put the answers below out of view. Spend about three minutes on each trace, then give a 60-second explanation of the overall design.

| Case | Interruption or changed behaviour | Question |
|---|---|---|
| C1 | P commits, then the API response disappears before the client receives it. | Is the order absent? What request may the client repeat? |
| C2 | The broker accepts `E9`; the relay crashes before recording publication. | Why may a second publication occur? What prevents a second invoice? |
| C3 | B commits, then billing crashes before the queue receives its ACK. | What will a replacement worker do? |
| C4 | A developer moves the queue ACK before B; the worker crashes immediately afterwards. | What can now be lost, and what evidence would discover it? |
| C5 | Replace the local invoice action with a remote charge. The response is lost, and the provider supports neither idempotency nor reliable lookup. | What is knowable? Which promised outcome cannot be established? |

## Additional traces for later practice

| Case | Interruption or changed behaviour | Question |
|---|---|---|
| C0 | The producer process crashes before P commits. | Which records can another transaction rely on? |
| C6 | P commits, but the relay has never attempted a publication. | Where does recoverable work reside? |
| C7 | The relay times out waiting for publisher confirmation. | Is publication definitely absent? |
| C8 | Billing inserts its processed key inside B, then crashes before creating the invoice or committing B. | May a replacement consumer skip the event? |
| C9 | Two consumers concurrently process the same `E9`. | How does one become the committed winner? What if the first aborts? |
| C10 | Deduplication identities have expired, then an operator replays old events. | What guarantee has expired with them? |
| C11 | The broker is down and the outbox approaches its safe storage limit. | Which new work can be rejected, and what existing work must be preserved? |

## Model answers — read after attempting

### Guided trace

The outbox row `E9` is durable; `published_at` is still unset. The relay may publish `E9` again because it cannot use the missing local marker as proof that the broker never accepted it. The first successful B commits the processed-event identity and `I8`. A repeated attempt finds that committed identity, returns `I8`, and ACKs without another invoice mutation. Repeated delivery is compatible with one local invoice effect under the retained-identity contract.

### C1 — lost API response

The committed request mapping, order and outbox all survive. The client's observation is uncertain; the order is not thereby absent. Retrying `K7` with the same request content resolves through the producer's unique identity to `O42` and its original logical event. A different request hash under `K7` is rejected. The accepted cost is a repeated request and a status lookup, not a second order. This contract needs an explicit supported retry lifetime.

### C2 — accepted publication, missing local marker

P survives; the broker holds a delivery; the relay's publication marker does not. A recovered relay is allowed to republish stable `E9`. Multiple queue copies are not a correctness violation. Billing's unique processed-event key and invoice effect share B, so a repeated delivery cannot independently create a second committed local invoice. Repeated network traffic and processing attempts are accepted costs.

### C3 — invoice committed, ACK missing

Both `Processed(billing, T1, E9, I8)` and `I8` survive. The queue may redeliver because it has no ACK. Billing checks the same unique identity, obtains the existing committed result and then ACKs. If the outcome of B itself was uncertain, recovery must query or retry through that identity; it must not assume an absent response means rollback.

### C4 — ACK too early

The broker may retire the delivery while billing has no committed outcome. A crash can therefore remove the ordinary retry path. Discover the discrepancy by comparing accepted orders or retained event intent with durable billing outcomes; a publication marker alone cannot do this. Repair missing work through scoped, rate-limited replay using the same identity. The permanent fix is commit before ACK. If no reconstruction source remains, recovery may be impossible; do not invent a message that still exists.

### C5 — external outcome unknown

Before calling the provider, the system durably records its stable logical-operation reference and a pending/in-flight attempt. These local records establish intent, not whether the provider charged. Recovery treats an attempt without a recorded outcome as `UNKNOWN`, even if the crash prevented writing that status. The safe state remains uncertain while awaiting investigation. A blind retry risks a duplicate; never retrying risks an incomplete charge. Seek independent evidence or manual resolution, and explicitly choose a product policy for remaining loss, duplicate or delay risk. Neither the outbox nor a local processed key establishes one external charge. A demand for both guaranteed prompt completion and zero duplicates is unsupported under this provider contract.

### C0 — producer transaction did not commit

No partial producer bundle is a committed fact. Recovery rolls back incomplete work under the database contract. A later attempt may execute P using the original client identity, subject to normal uniqueness and validation. If the client merely lacks a response rather than knowing the commit did not occur, first treat the outcome as uncertain and resolve through `K7`.

### C6 — intent not yet published

The durable outbox is the recovery source. The relay reads committed unpublished rows and attempts `E9` later. The API need not hold the client connection open, because it promised order acceptance rather than invoice completion. Dispatch delay remains observable and bounded by the product's admission and retention policies.

### C7 — publisher confirmation timeout

The relay cannot distinguish non-acceptance from an accepted event whose confirmation was lost. Keep the event pending or otherwise retryable and resend `E9` under the recovery policy. Check durable destination and routing semantics; a network send alone is not the intended confirmation. Billing must handle a duplicate. This is an uncertainty boundary, not evidence of broker failure to accept.

### C8 — processed key inserted but never committed

The key and invoice are not committed. An unfinished key inside B is not evidence of a successful business effect. After rollback/recovery, another attempt may claim the unique key and create the invoice in its own B. Committing the processed key separately before the invoice would create a different, unsafe design that can suppress required work.

### C9 — concurrent consumers

Both contend on the same store-enforced unique identity inside B. If one commits, the other resolves to its existing result and does not repeat the effect. If the provisional winner aborts, another attempt can obtain the identity and commit both records. Database conflicts or transient failures may require retrying the whole transaction. An application-level absence check is insufficient.

### C10 — replay beyond identity retention

The store may no longer distinguish an old event from new work. Replaying can repeat the effect. Retain identities for the supported replay horizon, preserve a lasting business uniqueness rule where semantics permit, or use a separately designed reconciliation procedure. State the retention boundary before authorising replay; a queue's old duplicate flag is not a permanent business identity.

### C11 — finite outbox capacity

Reject or visibly defer new orders before committing acceptance once the declared capacity or delay policy is exhausted. Preserve previously accepted orders and intent. Recover the broker, verify the destination, and drain the outbox with bounded concurrency and retries matched to billing's useful capacity. Monitor oldest unpublished age, storage headroom, acceptance rejections and completed invoices. Extra relay workers alone cannot create downstream capacity.

## Transfer answer — document indexing

Commit the authoritative document revision and its indexing intent together. The relay preserves the event identity on repeats. Search applies updates using the document's source revision so revision 8 cannot overwrite revision 9; event deduplication alone does not establish order. If applying an index update cannot share the consumer's deduplication transaction, use the sink's supported conditional/idempotent update contract and a rebuild or reconciliation path. Do not draw an imaginary local transaction around an external index.

The common structure is a durable source change, retained dispatch intent, repeated delivery and a safe sink effect. The sink's actual atomic boundary determines the implementation. A different product name does not change that requirement.

## Score the evidence

Score one explanation from 0 to 2 on each dimension, for a maximum of 8. These are study anchors adapted from the companion, not a validated hiring score.

| Dimension | 0 | 1 | 2 |
|---|---|---|---|
| Invariant | No forbidden outcome | General reliability goal | Names missing accepted work or a duplicate local invoice within scope |
| Durable facts | Assumes timeout means failure | Names some records | Separates commit, publication, ACK and unknown provider state |
| Mechanism | Lists products | Names part of the mechanism | Identifies both local transactions, stable identities and safe ACK order |
| Recovery and trade-off | Blind retry or silent loss | Recognises a risk | Gives a safe next action and the remaining delay, duplication of attempts or external uncertainty |

At **0–3**, rebuild the worked trace. At **4–5**, identify the missing boundary. At **6–7**, test another interruption. At **8**, transfer the reasoning and revisit it later. Do not use the total to excuse a critical error: ACK-before-commit, a separately committed deduplication marker, or claiming a local transaction guarantees one external effect must be corrected before proceeding.

Record the date, case, unaided answer, score, misconception and next variation. A later correct answer to a different case is better evidence than immediate repetition of the model wording.

## Source map

- **Handbook pp. 41–43:** logical operation identity, atomic local effects and ambiguous external outcomes.
- **Handbook pp. 45–49 and 60:** message progress, outbox, repeated publication and safe consumer effects.
- **Handbook pp. 67–68:** queue/log decisions and the acknowledgement gap.
- **Handbook pp. 149–154:** concurrent retries, ordering scope and UNKNOWN outcomes.
- **Practice Companion pp. 37–39 and 45–46:** failure facts, evidence rubric and provider limits.
- **Practice Companion pp. 58–59:** external outcome calibration and outbox transfer across domains.

Primary documentation for the mechanisms in this exercise:

- [PostgreSQL 17 — Transactions](https://www.postgresql.org/docs/17/tutorial-transactions.html): the local commit boundary.
- [PostgreSQL 17 — Constraints](https://www.postgresql.org/docs/17/ddl-constraints.html): store-enforced identity uniqueness.
- [AWS — Transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html): atomic dispatch intent and repeated publication.
- [RabbitMQ — Acknowledgements and publisher confirms](https://www.rabbitmq.com/docs/confirms): separate publication and consumption boundaries.
- [RabbitMQ — Reliability guide](https://www.rabbitmq.com/docs/reliability): retransmission, redelivery and recovery.
- [Stripe — Idempotent requests](https://docs.stripe.com/api/idempotent_requests): one provider's scoped retry contract; other providers require their own documented guarantees.
