# Systems Architecture — Module 1 practice workbook

Use this alongside **Requirements, contracts and interfaces**. Keep the introductory explanations in your first pass. Attempt the prompts before opening the lesson's model answers.

## Your learning record

Mark evidence, not confidence alone. A correct explanation today is different from recalling it next week.

| Lesson | Read and attempted checks | Explained without notes | Applied to another problem | Recalled at a later session |
| --- | --- | --- | --- | --- |
| 1.1 Promise → mechanism | | | | |
| 1.2 Design-changing questions | | | | |
| 1.3 Success and uncertainty | | | | |
| 1.4 Testable service promises | | | | |
| 1.5 Interface contract | | | | |
| 1.6 Bounded design brief | | | | |
| 1.7 Request, execution and repair paths | | | | |

Write the date and a short piece of evidence in each completed cell. For example: “11 Dec — explained why a lost response does not prove the write failed.” Leave a cell empty when you used the answer to finish.

## After each lesson: two minutes without notes

1. What user promise was the lesson protecting?
2. Which state or evidence decides whether the promise was kept?
3. What decision or mechanism makes it hold?
4. Where does that guarantee stop?
5. What happens when the next step fails?

Use your own words. Then reopen the lesson and correct one missing link. Do not rewrite the entire lesson.

## Seven reconstruction cards

### 1.1 — Promise to mechanism

A reservation product says, “A confirmed place remains yours.” Write the state, one invariant, the actor allowed to change that state, the condition for reporting success and one failure that would expose a weak design. Do not start with a database brand.

My answer:

My correction after comparing with the lesson:

### 1.2 — Questions that change the design

The prompt is, “Design a file sharing service.” Ask five questions that would change the architecture. For each, state two possible answers and what would change in the design. Include one question about the meaning of success and one about who may access the data.

My questions and consequences:

The question I would ask first, and why:

### 1.3 — Success and uncertainty

A client sends an upload-finalisation request and receives no response. Give two different histories compatible with that observation. State what the client knows, what it does not know, and what identity or lookup would help it recover safely.

Possible history A:

Possible history B:

Safe next action and required contract:

A second case: two editors read document version 12. Explain why one conditional update can create version 13 while the other must fail its stale condition. Distinguish the expected version from an idempotency key.

My version check and conflict explanation:

### 1.4 — Testable promises

Replace “fast and highly available” for a document-status API with an operation, eligible population, measurement boundary, target and time window. Add a separate durability promise and explain why it cannot be inferred from the latency target.

Latency promise:

Availability promise:

Durability promise and failure model:

One assumption that needs measurement:

### 1.5 — Interface contract

Sketch a create operation and status lookup for a background export. Include stable identity, required input, accepted response, terminal outcomes, a payload conflict and the behaviour after a timeout. State the application's promise when it returns HTTP 202. The status code alone is not the complete application contract.

Create:

Status lookup:

Retry and conflict behaviour:

Compatibility change: you add a new status and request field while an older client remains supported. Describe the safe default and unknown-value behaviour, and one compatibility test.

My rollout contract:

### 1.6 — Bounded design brief

Turn “design a messaging system” into a scope you could defend in one hour. List two core journeys, three exclusions, one invariant, the acknowledgement meaning, workload assumptions and the deepest unresolved risk. State the next design decision you are ready to make.

My brief:

What I removed to keep the scope achievable:

### 1.7 — Trace the smallest useful request path

From memory, draw N0's acceptance, status-read, asynchronous provider and repair paths. For each, label the authoritative record and the evidence required before advancing state. Show where the caller stops waiting. DNS resolves the endpoint when needed; it is not a new application hop on every request.

My four paths:

The durable boundary before acceptance:

The record that lets another worker find unfinished work:

The evidence needed to resolve an UNKNOWN provider outcome:

One boundary I reject until an ownership, capacity or isolation requirement justifies it:

Failure variation: the API process disappears after commit but before the acceptance response. Explain what the producer repeats, what a replacement reads and why adding API replicas alone does not establish durability.

My failure trace:

## Twenty-minute scoping exercise

**Fresh prompt:** Design a service that accepts requests to export a user's account activity and lets the user retrieve the result later.

Work through requirements before drawing components. Ask and answer the questions below. Treat the answers as proposed assumptions that an interviewer or stakeholder could change.

| Time | Output |
| --- | --- |
| 0–5 min | Users, two core journeys, permissions and exclusions |
| 5–10 min | State, invariant, acceptance/completion meanings and timeout uncertainty |
| 10–15 min | Workload, read/write behaviour, latency/freshness, availability and durability boundaries |
| 15–20 min | Required operations, unresolved trade-off and a spoken scope recap |

### One-page design brief

User and goal:

In scope:

Out of scope:

Required operations:

State and authoritative record:

Invariant:

When success is safe to report:

Workload assumptions and their source:

Latency and freshness targets:

Availability target and measured population:

Durability and failure model:

Consistency requirement:

Tenant and authorisation boundary:

Most important unresolved question:

Accepted compromise:

Sixty-second scope recap:

### Check your evidence

- Can another engineer tell what is included and excluded?
- Does every target identify what is measured?
- Is acceptance separate from finished export generation?
- Does a timeout preserve the possibility that work was accepted?
- Is retry behaviour defined for the same logical request?
- Does each major assumption have a source or an explicit “to validate” label?
- Can you name an answer that would force a different design?

If one answer is weak, revisit that lesson and redo that part with a different example.

## Five-minute architecture handover

Do this after the twenty-minute scoping exercise. Guided learning permits pauses; this is not a full timed interview.

1. Draw export acceptance and status lookup from the agreed brief.
2. Add generation and repair paths. Point to the accepted record and work-discovery mechanism.
3. Show the authorised result-download path; do not treat possession of a guessed ID as permission.
4. Kill a process after acceptance but before generation. Explain how the work becomes discoverable again.
5. Reject one unnecessary service split and state what evidence would change your decision.

### Compare after your attempt

A defensible drawing retains accepted export work and its operation identity outside the API process before acknowledging it. Generation runs later from discoverable work; progress and the result reference remain attached to the original export. The result becomes downloadable only after the promised bytes and metadata conditions are established, and the request still checks permission. A reset after commit leads to a same-identity retry, not an invented new export. Storage and recovery details still need proof in later modules. Separating a worker from a request process can support slow work without requiring a separate microservice for every box.

## Return after a gap

Use the next study session, roughly a week later and a few weeks later as starting review points. Move a review earlier when reconstruction is weak. These are suggested intervals, not a guarantee of permanent retention.

At each return, choose a different domain: reservations, document processing, photo uploads or asynchronous reports. Rebuild a brief without looking at the template for the first five minutes. Then compare it with the template and record the most consequential omission. On one return, redraw the four paths and explain a lost response at a different boundary.

| Review date | New problem | What I reconstructed | Missing decision | Corrective exercise | Next review |
| --- | --- | --- | --- | --- | --- |
| | | | | | |
| | | | | | |
| | | | | | |

## When to move into Interview mode

This module prepares the scoping and contract portion of a design round. It does not establish readiness for the full interview. Use guided lessons and open-book practice while learning the mechanisms. After practising the wider curriculum, rehearse without help under the course's 60-minute clock, then review the evidence and weakest dimension.

The course's interview format reserves the first 20 minutes for clarification, warns at 45 minutes and ends with a recap. Resource estimates are required when they change a design decision. A full mock also tests data, deep-dive depth, reliability, trade-offs and communication.
