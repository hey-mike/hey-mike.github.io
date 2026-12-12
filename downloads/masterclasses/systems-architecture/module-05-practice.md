# Systems Architecture — Module 5 capacity workbook

## How to use this workbook

Attempt the prompt before opening its answer section. Write four lines for each estimate: **decision, working with units, check, consequence**. Arithmetic is untimed. Explain the boundary rather than memorising digits. All workloads and capacities are teaching assumptions; they are not product benchmarks.

The source IDs below preserve the accepted handbook/companion map. H means the user-supplied Systems Architecture Handbook; C means its Practice Companion. Questions are adapted for this course, with qualifications where the source answer depends on an unstated condition. The eighteen original estimation IDs remain A1–A5, B1–B5, C1–C3 and D1–D5. D3 prepares the failure strategy in Module 7.2.

### N0 contract card

N0 accepts authenticated one-recipient mobile-push intents and status queries. Email, SMS, campaigns and proof of device display are excluded. It receives 20 M logical creates/day, with an assumed 5× short peak, 1 kB logical payload and 90-day operational retention. It targets 99.9% durable acceptance of valid, authorised, in-policy creates over a rolling 30 days, separately p 95 acceptance below 200 ms. For accepted eligible notifications, 99% should reach PROVIDER_ACCEPTED within 120 seconds; provider outages count. Acknowledged intents survive a zone failure only under the specified replicated-commit and recovery protocol.

Identity is unique `(tenant_id, idempotency_key)` plus request hash and stable notification ID. States are ACCEPTED, RETRY_WAIT, UNKNOWN, PROVIDER_ACCEPTED and FAILED. UNKNOWN is not evidence that the provider failed. Ninety-day operational retention does not by itself set the replay horizon. N2 changes provider capacity and burst demand; N4 is a distinct multi-channel studio. Do not import those assumptions into N0 silently.

## Part 1 — All eighteen estimation prompts

### Set A: rates — C p. 23, answers p. 26; lessons 5.1/5.6

Use a 100,000-second day for a labelled first pass. Verify with 86,400 seconds where the design conclusion might change.

| ID | Attempt |
| --- | --- |
| A1 | A service receives 1 M operations/day. Estimate its average rate and state the shortcut's direction of error. |
| A2 | Demand is 50 M requests/day with a 10× event peak. Give average and peak rates; what conversion is needed near a hard limit? |
| A3 | Twenty million registered users; 10% daily activity; five actions per active user/day. Convert people to daily actions, then to average actions/s. |
| A4 | Twenty million operations/day,90% reads,10% writes,5× peak for each. Separate average and peak rates by operation type. |
| A5 | Mean 300 requests/s; busiest hour 3×; bursts inside it 2×. Cache serves 80% of reads. Find peak, then origin rate **first assuming every request is an eligible read**, then with 90% reads/10% uncached writes. What happens if factors are added? |

### Set B: storage — C p. 24, answers p. 27; lesson 5.2

Use decimal bytes. Keep a total separate from a rate.

| ID | Attempt |
| --- | --- |
| B1 | Five million new records/day,2 kB each. Find daily logical growth. |
| B2 | Keep B1 for 30 days. Find logical retained bytes, then three full copies. Ignore other overhead only for this exercise. |
| B3 | Extend B1 retention from 30 to 60 days. Which of retained total, incoming operations/s and daily growth changes? |
| B4 | One million writes/day,2 kB each,365 days. Find logical total and decide whether a short peak multiplier belongs. |
| B5 | Two PB of logical immutable image bytes. Compare three full copies and 6+3 erasure coding; identify lost-copy/fragment tolerance, placement assumptions, available-write caveat and which service data should remain transactionally replicated. |

### Set C: bandwidth — C pp. 24–25, answers pp. 27–28; lesson 5.3

| ID | Attempt |
| --- | --- |
| C1 | Two thousand responses/s,3 kB each. Give MB/s. Convert to bits only if comparing a link. |
| C2 | One hundred thousand image responses/s averaging 0.5 MB; 90% effective byte-hit ratio. Calculate client and origin egress. What would change if 90% described requests instead? |
| C3 | Miss fraction rises from 5% to 40%, with unchanged total demand and relevant object-size mix. Find the origin traffic factor. Name a condition that invalidates it. |

### Set D: limits and recovery — C p. 25, answers pp. 28–29; lessons 5.1/5.4/5.8 and 7.2

Predict the direction before dividing.

| ID | Attempt |
| --- | --- |
| D1 | Arrival 500 jobs/s, useful completion 250/s for 20 minutes. Find extra backlog. Processing then reaches 750/s while arrivals remain 500/s. Find time to clear. |
| D2 | At 1,000 requests/s, mean time rises from 100 ms to 3 s. Give average in-flight work at both proposed stable operating points and state the boundary requirement. |
| D3 | Three equal-capacity zones run at 70% each. One fails; all work moves to the other two. What utilisation is required? Is this the same as proving quorum availability? |
| D4 | E1: 100 M events/day,5× peak. A first pass gives 5 k/s against tested safe capacity 5,500/s. Verify and decide. |
| D5 | Arrivals 980/s, useful completion capacity 1,000/s. Find net drain and explain why rounding both to 1 k before subtracting loses the decision. |

## Part 2 — Failure and mechanism prompts

### F04 — A larger queue cannot fix the promise

Source C p. 40, answer pp. 46–47; H pp. 82–86; lesson 5.8.

N2 admits 1,000 jobs/s for one hour while the provider accepts 500/s. Then demand returns to 20 M/day. Ignore retries and use FIFO. The target is 99% of accepted eligible jobs reaching provider acceptance within 120 seconds. Queue storage is durable and large enough.

Produce backlog at burst end, approximate wait near its tail, and drain time after the return to average. Name a capacity response and a product/admission response. Preserve already accepted work. **Variation:** add 100 workers without changing provider capacity. Which calculation changes?

### F07 — Two devices and the last 200 MB

Source C pp. 42–43, answers 47–48; H pp. 206–212; lesson 5.9 and studioS07.

Limit 100 GB; used 99.8 GB. Phone and laptop each start a 200 MB upload. The proposed implementation reads free space, transfers bytes and increments usage at completion. Show the violating interleaving. Replace it with an enforceable grant-time invariant and retry identity. Move the crash to after publication but before the client sees its response. Then move it before publication while expiry cleanup races.

**Restore variation:** one account starts 20,000 uploads in ten minutes. Decide what evidence you need before splitting the ledger. **Downgrade variation:** the account now stores 80 GB and its plan changes to 50 GB. Define permitted operations and the customer-visible state without deleting data to satisfy a numerical limit.

### Cache race — late fill and lost floor

Source H pp. 37–40,115–117; lessons 5.5–5.6.

Reader starts a v 7 load. Writer commits v 8 and invalidates the cache. Reader fills v 7. First repair the late-fill race with an atomic minimum-version check. Then restart the cache, losing the floor but not an old in-flight reader. Explain why your first repair alone is incomplete. Finally ask for a read immediately after v 8 committed but before invalidation arrived: what path can honestly guarantee read-your-writes?

### M03/M04 — slow requests and required fan-out

Source C p. 30; H pp. 18–20,81; lesson 5.4.

M03: a stable service receives 2,000 requests/s at mean 0.2 s. Mean rises to 2 s, and its pool has 1,000 slots. Derive the pressure and the policy that prevents an unbounded waiting population. M04: each of 20 required independent calls meets a threshold 99% of the time. Calculate parent success under that simplified model; state what correlation and optional results would change. Explain the cost of hedging.

### R03/D01 — a warm cache with a celebrity expiry

Source C p. 21; lessons 5.6–5.7.

The dashboard reports 97% request hits. One key suddenly receives 100 k reads/s and expires. The origin safely handles 10 k/s under its measured workload. Design coalescing, bounded fills, freshness, per-tenant admission and recovery after cache restart. Then change the key from an immutable image to a current permission decision. Which fallback becomes invalid?

## Part 3 — Pattern recall prompts

Source C pp. 34,50–51. These are adapted variants preserving the two questions for each mapped pattern. A duplicate question is retrieval practice, not another mastery measurement.

| Pattern / question | Attempt |
| --- | --- |
| 07 / Q13 | Derive the minimum cache hit rate from peak eligible reads and safe origin work. What is absent from that calculation? |
| 07 / Q14 | Which reads cannot simply use any lagging replica? Can a token-aware replica ever satisfy them? |
| 09 / Q17 | Which operations can be merged across sub-shards? Give a counterexample to blindly merging local Top K. |
| 09 / Q18 | How do you use max-to-average load without treating a ratio as a universal safety threshold? |
| 10 / Q19 | Why can oldest pending age reveal a promise violation better than queue depth? |
| 10 / Q20 | How can adding workers increase overload rather than useful completions? |
| 11 / Q21 | Three regions each hold 100 unreported tokens. Bound exposure under an approximate policy; contrast disjoint pre-reserved rights. |
| 11 / Q22 | Why does requests/s fail to replace a concurrency limit when latency rises? |

## Part 4 — Transfer without the original story

### T03 — one budget across a family

Source C pp. 58–59; lesson 5.9/S07. Design storage allowance shared by products, people and devices. Grants must not exceed the effective allowance and upgrades must be visible to the buyer immediately. Use a reservation identity, entitlement version, file version and cleanup claim. Include 20,000 restores in ten minutes, loss of an allowance holder and an over-quota downgrade.

Write your answer first, then classify it against the calibration in the answer section. “Transaction” without its condition and records is incomplete.

### T05 — sustained demand exceeds the provider

Source C pp. 59–60; lessons 5.1/5.8. A service receives 100 M events/day,2 kB/event, with a 5× campaign peak lasting 20 minutes. A provider processes 1,000 events/s. Calculate only what decides feasibility. Show approximate and verified rates separately. Do not use “add a queue” as the conclusion.

### New domain — export service

An export service starts 40 jobs/s. Each holds a worker for a mean 30 seconds in the proposed stable model; the provider permits 900 simultaneous jobs. Explain admission, service capacity and user expectations. Then change the provider allowance to 1,800 slots. Does that establish production readiness? Name the next decisive measurements and a changed failure to test.

### New domain — shared credit allowance

A company grants 1,000 API credits across three regions. Each operation may consume 1–20 credits. The contract permits no over-spend. Explain how regional autonomy can consume exclusive pre-reserved rights, how a request retry consumes once, and why silence cannot justify reissuing unused-looking rights. Compare availability when a region has no remaining allowance with the cost of synchronous global admission.

## Stop here before checking models

Record the date, task ID, what you explained without notes and the exact boundary you could not explain. Score invariant/limit, durable facts, enforcement mechanism and failure/trade-off 0–2 each. The companion's study anchors are 0–3 reconstruct,4–5 explain the missing boundary,6–7 move the failure,8 transfer. These are study anchors, not an employer rubric or a promise of hiring success.

---

## Model answers — estimation

### A1–A5

**A1.** Decision: establish rough average demand. Working: 1 M/100,000 ≈10 operations/s; check 86,400 gives 11.57/s. Consequence: useful scale estimate, rounded down; not a capacity test.

**A2.** 50 M/day ≈500 requests/s; 10× peak ≈5,000/s. Exact verification is 578.7/s average and 5,787/s peak. Use verification near a hard limit; retain the fact that 10× is assumed, not measured.

**A3.** 20 M×10%=2 M active users;×5=10 M actions/day; first pass 100 actions/s, verified 115.7/s. Registered users are not the workload until activity and actions are specified.

**A4.** 18 M reads/day and 2 M writes/day. First pass average 180/20 per second; peaks 900/100. Exact values are 208.3/23.15 average and 1,041.7/115.7 peak. Identify separate peak assumptions rather than asserting every path peaks together.

**A5.** 300×3×2=1,800/s. All-read model: 1,800×20%=360 origin operations/s. With 90% reads,324 read misses +180 writes=504 origin operations/s. Adding factors gives 1,500/s,16.7% below 1,800; applying misses to the mean gives 60/s under the all-read model, six times too low. Neither result models cold misses, query count or per-query cost.

### B1–B5

**B1.** 5 M×2 kB=10 GB/day logical. **B2.** 10 GB/day×30 days=300 GB logical;×3=900 GB replicated payload, a total. The exercise excludes indexes/logs/backups explicitly.

**B3.** Sixty days gives 600 GB logical at steady retention; daily 10 GB and arrival rate stay unchanged. The transition takes time as the additional history accumulates. **B4.** 1 M×2 kB=2 GB/day;×365=730 GB logical. A short peak multiplier does not increase the stated daily volume.

**B5.** Three copies: 2 PB×3=6 PB. 6+3: 2 PB×9/6=3 PB. Complete surviving replicas allow reconstruction after two lost copies; the stated code needs six of nine fragments, tolerating three missing fragments. Independent placement must match the intended correlated failure; a zone containing four fragments defeats one-zone reconstruction. A quorum write service can be unavailable despite a surviving complete copy. Small mutable metadata, quota and index records need their own replicated transaction protocol. Coding trades stored bytes for fragment overhead and degraded-read/repair work.

### C1–C3

**C1.** 2 k/s×3 kB=6 MB/s payload; if a link requires the comparison,×8=48 Mb/s. Add measured protocol overhead and usable-capacity limits separately.

**C2.** 100 k/s×0.5 MB=50 GB/s client egress. At 90% effective byte hits, origin is 5 GB/s. User bytes remain 50 GB/s. A request-hit ratio requires the miss payload distribution; large misses can dominate bytes.

**C3.** 40%/5%=8× origin traffic when volume and relevant sizes are unchanged. A rise in large-object misses, uncacheable traffic or total demand invalidates the simple ratio; recompute at the actual boundary.

### D1–D5

**D1.** Backlog grows: (500−250)×1,200=300 k jobs. New net drain 750−500=250/s. 300 k/250=1,200 seconds, or 20 minutes. Dividing by 750 ignores new arrivals. At 500 useful completions/s, old backlog never drains.

**D2.** 100 ms=0.1 s. 1,000×0.1=100 average in flight; 1,000×3=3,000. Use mean duration and compatible admitted throughput at the same stable boundary. Include queue time only if the population includes queued work; do not substitute a percentile.

**D3.** 70%×3/2=105% per survivor. Equal-capacity survivors cannot serve the complete load. Admission, safe degradation, spare capacity or reduced demand is required. A surviving voting quorum does not create compute headroom, and compute headroom does not prove a valid write quorum/history.

**D4.** 100 M/86,400×5≈5,787/s exceeds 5,500/s. The rounded first pass incorrectly appears to fit. The estimate rules out that capacity under those assumptions; it does not prove that one extra node solves skew or a serial key.

**D5.** 1,000−980=20/s net drain. Rounding both to 1 k gives zero and erases the useful difference. Preserve precision near equality and then divide backlog by 20/s if arrivals and useful capacity can sustain it.

## Model answers — failures and mechanisms

### F04 model and variation

Invariant/limit: accepted work stays durable, but 500/s provider capacity cannot serve 1,000/s sustained arrivals within the 120-second promise. Durable facts: retained intent, stable identity, attempts and progress, including UNKNOWN outcomes. Working: 1.8 M extra jobs after one hour; approximately one hour FIFO tail wait; after return to 231.48/s average,268.52/s net drain yields 6,703 seconds,111.72 minutes.

Mechanism: enforce a verified provider rate and concurrency budget, retain accepted work, expose its age, and admit future work only under an honest contract. A capacity response is verified extra provider capacity or a safe eligible alternate. A product response is bounded pre-acceptance admission, reserved critical capacity or an explicitly revised delivery expectation. Track rejections so the in-policy denominator does not conceal demand. Adding 100 workers changes none of the arithmetic while the provider remains the bottleneck. Retries or priorities would require a different per-class model.

### F07 model and variations

Both devices read used 99.8 GB and reserved 0. Both pass a non-atomic 200 MB check; each later adds 0.2 GB, reaching 100.2 GB. The repaired grant condition is `used + active_reserved + n <= effective_limit`, atomically evaluated with insertion of a unique account/session reservation. One wins. A matching retry returns its reservation; mismatched content is rejected.

Finalisation verifies immutable bytes and binds one reservation to one charged file version. Convert reserved bytes to used exactly once within the supported ledger/metadata protocol. If there are separate services, retain rights while the versioned idempotent finalisation result is unresolved; do not assume asynchronous delivery is atomic. A lost response after commit returns the existing result. Cleanup cannot legitimately win an abandonment claim after finalisation has committed.

Before publication, cleanup and finalisation compete on eligible reservation state. Finalisation wins and cleanup skips, or cleanup claims expiry and finalisation is rejected. A late uploader cannot publish against rights already released and re-granted. Record cleanup work and reconcile orphans. Actual bytes above the reservation need more rights; fewer bytes release the difference safely.

The restore storm is 20,000/600≈33.3 starts/s for one account. Measure contention and transaction duration first. If needed, reserve a bounded device-session allowance from the account; subdivide only those rights with durable idempotent sub-grants. Independent counters each reading the full remaining allowance are unsafe. Loss of a holder does not by itself prove unused rights cannot still be consumed.

After a downgrade below existing usage, mark the account over quota. Preserve customer bytes, allow reads/downloads and deletion under policy, refuse new growth and notify the customer. Keep entitlement version and outstanding reservation policy explicit. This transition changes the effective limit; do not falsely claim existing usage is suddenly below it. Grants under the new limit must not increase the overage.

### Cache model

Deleting the cache does not cancel R's old source read. Store a version floor and atomically compare-and-fill so v 7 cannot follow an installed floor 8. Retain the floor even when the value is removed, and restore authoritative floor evidence or bypass on restart. A slow old read can otherwise recreate v 7 after the floor is lost. The floor only orders mutations relative to installed versions. For a read immediately after commit but before floor installation, use a current-authority or verified commit-token path; the asynchronous cache alone cannot promise it.

### M03/M04 model

M03 gives 400 then 4,000 average in flight. A1,000-slot pool cannot sustain the second operating point; at two seconds occupancy even ideal throughput is about 500/s. Bound admitted work, propagate deadlines and isolate the dependency. Queued work needs a bounded product contract. A timeout does not cancel an unknown external effect.

M04: 0.99²⁰≈0.8179. About 18.2% of parents see at least one subcall beyond the threshold in the independent all-required model. Shared overload can correlate tails; partial results, quorum completion or fewer required calls change the calculation. Hedging can lower some tails but spends capacity and must have safe effect semantics, cancellation and a budget.

### R03/D01 model

A global warm average does not describe the burst miss at one key. Coalesce loads within a stated scope; 100 process-local owners may still make 100 concurrent fetches. Bound fills at origin, spread expirations, refresh within budget and allow stale service only under a defined maximum-age contract. Reserve origin capacity for essential writes and current decisions. Cold recovery uses the same admission barrier; preloading is not allowed to overwhelm it. An immutable public image can often use an old cached version safely; an authorisation decision cannot grant access from revoked permissions merely because origin is busy.

## Model answers — pattern recall

| ID | Answer and condition |
| --- | --- |
| Q13 | Minimum hit rate is 1−safe origin rate/peak eligible reads. 100 k/s and 10 k/s yields 90%. Query cost, skew, writes, cold cache and safety headroom are absent. |
| Q14 | Reads enforcing current invariants or immediate read-your-writes cannot use an arbitrary lagging copy. A verified replica reaching the required token may satisfy the declared guarantee; authority-sensitive reads need the current-authority protocol. |
| Q17 | Disjoint deduplicated counts/sums and defined set merges can distribute. Strict allocations and sequences cannot simply split. With split per-item scores, local Top K can omit a global winner; use sufficient candidate evidence or an appropriate mergeable summary. |
| Q18 | Compare busiest absolute load and latency with measured safe capacity, then use max/average to locate skew. No universal ratio makes a saturated owner safe. A perfectly balanced fleet can be overloaded everywhere. |
| Q19 | Age expresses how long eligible work has waited against freshness. Depth depends on job size, service rate and partition distribution; inspect both, with oldest age by class. |
| Q20 | More workers may exhaust dependency concurrency, cause lock contention or increase retries without raising useful completions. Scale within downstream budgets and observe the useful completion slope. |
| Q21 | Approximate unreported-grant exposure can include 300 outstanding tokens plus unaccounted in-flight cost under stated bounds. Pre-reserving exclusive rights prevents double allocation but requires safe consumption, revocation/reconciliation and availability policy when rights run out. |
| Q22 | Rate bounds starts over time; concurrency bounds occupied resources. At unchanged starts/s, a tenfold mean duration needs tenfold mean occupancy in the stable model. Use both when both limits matter. |

## Model answers — transfer calibration

### T03

**Weak:** check free bytes, then update usage after upload. This races and does not reserve anything. **Incomplete:** put the completion increment in a transaction. This serialises charging but still lets two uploads acquire permission to spend the same remaining allowance unless completion is allowed to reject provisional work and that product contract is explicit. **Strong for this contract:** reserve at start with an atomic account/session grant, retain rights through uncertain completion, charge the verified file version once, exclude late publication before cleanup releases rights and reconcile from authoritative metadata with version-aware updates.

For immediate upgrades, apply an entitlement version and ensure the buyer's next grant sees at least that version. For restoration, measure the single account before subdividing already-reserved allowances. Never invent free bytes by splitting counters. For downgrade, preserve data and expose over-quota state. A strong answer names the enforcement point and its availability cost.

### T05

First pass: about 1,000/s average,5,000/s peak; burst backlog≈(5,000−1,000)×1,200=4.8 M events. Verification is decisive: 100 M/86,400≈1,157.4/s average; 5×≈5,787.0/s peak. If that verified peak holds for the stated 20 minutes, extra backlog≈5.744 M. On return to the exact average, backlog still grows by 157.4/s. The two burst figures use different labelled approximations; neither is a recovery plan.

No finite queue stabilises sustained demand above the provider's useful capacity. Increase verified capacity, reduce intake or change the workload/product contract. The 2 kB payload matters only if queue bytes or network capacity then changes the choice. Multiplying every available input is not necessary to reach the primary conclusion.

### Export model

L=40×30=1,200 average in flight, above 900 slots. At ideal full occupancy 900/30=30 completions/s, leaving a 10/s sustained deficit. Reject/defer admission under an explicit contract, reduce job duration through measured work or increase the provider budget. A finite queue can absorb a finite burst but cannot absorb that permanent deficit. At 1,800 slots, the arithmetic no longer rules out 1,200 mean occupancy, but tails, memory, bytes, per-tenant skew, retries, warm-up and failure survivor capacity still require measurement. Move the failure to a doubled mean duration and re-evaluate.

### Shared credits model

The global ledger reserves disjoint rights for regional holders, with grant identity, owner/epoch and cost unit. Each local operation atomically consumes its cost under an idempotency identity; retries return the existing consumption result. The sum of committed consumption and outstanding spendable rights cannot exceed the global allowance. Reissue only after proving revocation/fencing or completing reconciliation; a paused holder may resume. When a region exhausts rights and cannot obtain more safely, it rejects or waits under the product contract. Larger leases improve autonomy but strand more budget and enlarge reconciliation work; synchronous global admission reduces stranded rights but adds latency and a shared availability dependency.

## Delayed review and evidence log

Tomorrow, reconstruct one failed trace from memory. Several days later, change its domain or move the crash. Adjust the gap if recall is weak; no schedule guarantees permanent memory. Keep examples demanding enough to reveal a missing assumption without grinding arithmetic that no longer affects the decision.

| Date | Prompt ID and changed condition | Explained unaided | Missing boundary | Next retest |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

Completion evidence is an independently explained ordinary case plus a changed case. A total score, elapsed time or checked box alone does not establish retained skill.
