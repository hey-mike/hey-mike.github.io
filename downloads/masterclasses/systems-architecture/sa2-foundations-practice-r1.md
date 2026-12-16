# Systems Architecture · Foundations

## Page 1 · Systems architecture

_Practice workbook_

Foundations   /   First edition

Try a problem on paper before you turn to its clues or worked answer. Defend your decision aloud. Change one fact and start again without the drawing.

The timings are suggestions. Use a clean sheet for each unfamiliar problem. If you have seen a solution, treat the next run as rehearsal.

### Decision record to copy   /   p. 2

### Try first   /   p. 3

### Whiteboard   /   p. 4

### First attempts   /   p. 5

### Experiments on paper   /   p. 13

### The room exercise   /   p. 16

### New cases   /   p. 19

### Return visits   /   p. 22

### Changed attempts   /   p. 31

### Clues in order   /   p. 39

### Worked answers   /   p. 41

### Answers to changed attempts   /   p. 47

### Room design and changed fault   /   p. 53

### New cases and return answers   /   p. 54

### Mark your work   /   p. 60

### Glossary   /   p. 61

## Page 2 · A blank decision record

_Keep a copy_

Date, case, active minutes and prior exposure. Mark guided work separately.

_Write or draw here._

Draw the system before comparing. Show who can do what, a return path and where the decision happens.

_Write or draw here._

What must be true? What survives the change? Label units on each estimate.

_Write or draw here._

Cross out one assumption. Which expense would you decline? What would you measure?

_Write or draw here._

First answer and help used before it. Mark the first mistaken step and your correction.

_Write or draw here._

Changed case and any later help. If you saw the solution first, mark rehearsal. Next return date

_Write or draw here._

## Page 3 · Questions before reading

_Start anywhere_

Two researchers see the same instrument as free and each receives a confirmation. What would you check before declaring a double booking? Draw one safe history and one unsafe one.

_Write or draw here._

21,600 downloads a day, each 2 MB, with a short peak of 8 times the average. Can a 30 Mbit/s usable link carry that peak?

_Write or draw here._

Draw or speak. A good answer can let you skip an explanation. Check other decisions separately.

## Page 4 · An empty whiteboard

_First attempt_

A phone says “Saved”. A laptop cannot open the photo after the uploader restarts. Make five lines for need, rule, state, mechanism and cost.

_Write or draw here._

Now take the request “Let employees book a room”. For each heading write a question for the manager. Leave space for the decision each answer would change. Return to your questions in the room exercise.

Function

_Write or draw here._

Scale

_Write or draw here._

Performance

_Write or draw here._

Correctness

_Write or draw here._

Reliability

_Write or draw here._

Exclusions

_Write or draw here._

## Page 5 · Try it without notes

_Focused attempts_

### 01    Draw a receipt   ·   3 min

A phone uploads version v3 of a photo and clears it when the app replies “Saved”. Only the app restarts. Draw the smallest path that lets its owner open v3 on a laptop afterwards. Mark who stores it, who replies and the earliest honest reply.

_Write or draw here._

### 02    Decide who may read   ·   3 min

A signed-in guest supplies a real file ID and its owner’s name. Where on the path would you allow a preview? What if the permission service is down?

_Write or draw here._

Clues start on p. 39. Check 01 on p. 42    /    02 on p. 42.

## Page 6 · Try it without notes

_Focused attempts_

### 03    Find the deciding record   ·   4 min

Remove an album thumbnail after a successful upload. Restore it, then remove the only owner-to-version mapping. In each case say what you can rebuild and give one rule for publishing a photo.

_Write or draw here._

### 04    Place the loss on a timeline   ·   3 min

The app replies when location A has the only complete version. Erase A before B finishes copying. Start again. This time B finishes, the app replies and then A is erased. Count the complete versions after each loss.

_Write or draw here._

Clues start on p. 39. Check 03 on p. 42    /    04 on p. 43.

## Page 7 · Try it without notes

_Focused attempts_

### 05    Separate survival from service   ·   3 min

The original file survives. Its location service is unreachable. Separately, a thumbnail worker fills every available slot. What can users still do? Propose one way to contain the second fault.

_Write or draw here._

### 06    Reconstruct two claims   ·   5 min

Alice wants Room 4 from 10:00 to 11:00. Bob wants 10:30 to 11:30. Both see “Free”. Draw how both could get a hold. Repair it. Alice retries her hold request A1. Bob’s overlapping request is B1. What if Bob starts at 11:00 instead? Meetings exclude their end. Alice gets H11 for five minutes at second zero. Compare confirming at 299 and 300. If the confirmation at 299 succeeded but the reply was lost, how can she tell at 301?

_Write or draw here._

Clues start on p. 39. Check 05 on p. 43    /    06 on p. 43.

## Page 8 · Try it without notes

_Focused attempts_

### 07    Test a later read   ·   3 min

A screen omits a change made 31 seconds ago. No other change occurred. The promise allows 30 seconds. Decide what the service may show. Then replace the known omission with a progress report that’s 31 seconds old.

_Write or draw here._

### 08    Follow a single worker   ·   3 min

Six independent workers need 100 ms each per job. Twelve jobs arrive each second, with no initial backlog. Label service time, ideal capacity, slots and sustained useful completions.

_Write or draw here._

Clues start on p. 39. Check 07 on p. 44    /    08 on p. 44.

## Page 9 · Try it without notes

_Focused attempts_

### 09    Find a slow request   ·   2 min

Of 100 calls, 95 take 100 ms and five take 2,000 ms. Find the mean, p95 and p99 by nearest rank. What happens if one more call is slow?

_Write or draw here._

### 10    Price an upgrade   ·   4 min

Every job uses a worker and visits one store. Each worker can finish 10/s. The store tops out at 15/s. Compare two and four workers under heavy demand. What does doubling the worker bill buy?

_Write or draw here._

Clues start on p. 39. Check 09 on p. 44    /    10 on p. 45.

## Page 10 · Try it without notes

_Focused attempts_

### 11    Ask a question that matters   ·   4 min

“Let employees book instantly.” Ask one question with two plausible answers. Show the different decisions. Name a feature to leave out.

_Write or draw here._

### 12    Count eligible misses   ·   4 min

Of 9,999 eligible logical searches, five miss the deadline. The target is at least 99.95% served. Does the sample meet it? Could a fast p95 for served searches change that result?

_Write or draw here._

Clues start on p. 39. Check 11 on p. 45    /    12 on p. 45.

## Page 11 · Try it without notes

_Focused attempts_

### 13    Estimate a peak   ·   4 min

100,000 accounts, 40,000 active each day, five searches each, a short 10× peak. Calculate daily count, mean per second and peak. Would you split the database?

_Write or draw here._

### 14    Size retained data   ·   3 min

Keep 2,000 files a day, each 3 MB, for 30 days. Use two complete copies. Give the logical size and the payload on disk in decimal GB.

_Write or draw here._

Clues start on p. 39. Check 13 on p. 46    /    14 on p. 46.

## Page 12 · Try it without notes

_Focused attempts_

### 15    Size an outbound link   ·   2 min

How much outbound capacity do 20 complete 3 MB downloads each second need? Check against a 600 Mbit/s usable payload limit.

_Write or draw here._

Clues start on p. 39. Check 15 on p. 46.

## Page 13 · What would change?

_Predict before comparing_

### Run 1

Draw zones A, B and C. At the acknowledgement (ACK), only A has a complete version and locator. Repeat with A and B, then all three. In each run the number complete at ACK is also the required count for the next write in any zones. No extra copies or repair. Erase A, then try temporary loss of access instead. What survives? What can you reach? Can a new write meet the count?

_Write or draw here._

### Run 2

Each independent worker handles one job at a time with continuous demand. Try three workers at 100 ms per job, then six. Compare one at 200 ms and ten at 50 ms. Keep service time separate from completions/s.

_Write or draw here._

## Page 14 · What would change?

_Predict before comparing_

### Run 3

Sort 100 calls. Five take 2,000 ms and the rest 100 ms. Predict the mean, nearest ranks 95 and 99 and misses against 500 ms. Repeat with six slow calls, then one, none and all.

_Write or draw here._

### Run 4

10,000 eligible logical searches, ten misses and a target of at least 99.95% served. Count each search once across retries. The p95 for served searches is 150 ms against a strict 200 ms target. Find the whole allowance and consumption. Try five and six misses. At five misses, try 9,999 and 10,001 searches. Test one search at 99.9% and 100%, then an empty batch.

_Write or draw here._

## Page 15 · What would change?

_Predict before comparing_

### Run 5

40,000 active people make five searches and one change each per day. Estimate the scale in powers of ten and label the units. Find daily count, mean and 10× peak for each operation. Compare 86,400 and 100,000 seconds/day near a 22/s limit. Start again with two changes.

_Write or draw here._

## Page 16 · Help staff find and book a room

_Room exercise_

Start on a new sheet. Name the worst wrong outcome. Ask for facts before turning the page. Defend the smallest design you can. For a timed attempt, use this suggested plan.

0–4 min · Who can be hurt and how?

4–9 · Agree what belongs on the sheet and what to leave out.

9–14 · Trace the two people. Test a boundary.

14–19 · Check demand and the reported service.

19–23 · Lose a location. Remove one component.

23–25 · Defend your choice and the next measurement.

_Write or draw here._

## Page 17 · The office manager answers

_Room exercise_

### Who and where?

Australian employees using rooms their organisation allows. Agree privacy, costs and geographical limits. Leave out recurrence, calendar sync, notifications and interface design.

### What does the screen promise?

Search may lag by 30 s. A hold gives one person five exclusive minutes. Confirm from a matching live hold. Overlapping rights are forbidden.

### If a location fails?

Confirmed bookings must survive one lost zone. Keep live holds exclusive until conversion or expiry. Agree a recovery time.

### How busy?

100,000 registered. 40,000 active each day. Five searches and one change per active person per day. Assume simultaneous short 10× peaks.

### How well?

Serve at least 99.95% of eligible searches and 99.9% of eligible changes. Count each operation once across retries. Keep p95 below 200 ms for served searches and below 500 ms for created confirmations. Propose observer, deadline and window. In a sample of 10,000 eligible searches ten missed. The p95 for served searches was 150 ms.

### Which two meetings?

Room 4, same day. Alice wants 10:00–11:00. Bob wants 10:30–11:30. Decide at seconds 299 and 300 after Alice gets a hold. Alice uses A1 for the hold. If her confirmation C1 succeeds but the reply is lost, she retries it at 301.

Finish your first design using these requirements. Defend it before turning the page.

## Page 18 · Change one assumption

_Room exercise_

The manager now requires a confirmed booking to survive only a process restart with storage intact. Which cost might you avoid? What promise must you remove from the receipt?

_Write or draw here._

Mark the decision you changed and explain which parts of the original design you kept.

_Write or draw here._

## Page 19 · What would you do next?

_Another situation_

People have success receipts. After a restart some cannot retrieve their results. The manager proposes more servers. What would you do first?

_Write or draw here._

Ask a question. Which evidence would distinguish possible explanations? Change one fact on the next page.

_Write or draw here._

## Page 20 · One more fact

_After the first answer_

The exact bytes and lookup record survive. Only readers whose sharing rights have changed are refused.

What changes in your recommendation? Which fact would you verify before calling this a failure?

_Write or draw here._

### Another case

Two checkout counters scan the same single-use voucher. Both screens say “Valid”. Both shoppers get the discount. Could both screens have been right? Draw what happened and show where you would stop it.

_Write or draw here._

## Page 21 · The offer changes

_After the first answer_

Now every customer may use the voucher once. What changes if two different customers show it? What if the same person tries at both counters?

_Write or draw here._

Check both checkout decisions on p. 48.

## Page 22 · A new commission

_Return visits_

A separate attempt

A theatre has two identical coats, each with its own inventory number. Two groups want a coat for overlapping shows. The catalogue may be a minute behind. Loans belong to groups and only a current member may collect a coat. Confirmed loans must survive losing one location. Can you commit to both groups? Defend your design against a third request.

8,640 active members make five lookups each per day. Assume a 6× peak. One service handled 6 lookups/s during the fault with this mix. In a sample of 3,000 eligible lookups, four missed the two-second deadline and the rest returned correct results in time. The target is at least 99.9% served.

Keep 200 new 5 MB photographs daily for 20 days in two copies. Three full photographs leave each second over a 100 Mbit/s usable link. Which purchase would you investigate?

Defend your first decision before turning the page.

_Write or draw here._

## Page 23 · Revisit your decision

_Return visits_

### A new commission

The first group’s representative leaves the society after confirmation. The third group wants that coat. What changes immediately? What would you need to know before promising it again?

_Write or draw here._

What stays true? Which part of your first answer would you change, and why?

_Write or draw here._

Compare both answers on p. 55.

## Page 24 · Next visit

_Return visits_

About 6 min

Sketch the photo’s trip and the room decision from memory. The uploader restarts just after saying “Saved”. The room app goes quiet after you send confirmation C1 for hold H11. What can you safely tell the two people?

The photo owner can reopen the exact file. You opened it yesterday through a shared folder. The owner has since withdrawn your only grant. Your only booking receipt is for the hold, A1.

Defend your first decision before turning the page.

_Write or draw here._

## Page 25 · Revisit your decision

_Return visits_

### Next visit

At second 301 the status page opens and says “Pending”. An unconverted hold expires at 300. What identifier would you ask for, and what could the page still be missing?

_Write or draw here._

What stays true? Which part of your first answer would you change, and why?

_Write or draw here._

Compare both answers on p. 56.

## Page 26 · On a later visit

_Return visits_

About a week later · 16 min

A marina promises exclusive use of a berth for an agreed interval. Vacancies may be a minute behind. A skipper has two receipts for the same time on berth 7 after retrying a booking. Paid bookings must survive one site loss. What would distinguish a duplicate receipt from a conflicting grant? Sketch the booking decision and advise the marina on the figures below.

17,280 members each check vacancies five times a day. Expect a 5× peak. In one ten-second rush 90 new checks and 10 retries reached the service. With one site down it can finish at most 8 attempts/s. Could it keep up with that rush?

In a separate sample, the app recorded 5,000 eligible logical checks. Of these, 4,994 got a correct result on their only attempt within two seconds. For each remaining check the app retried once after 800 ms of silence. Only the retries got replies. Two correct results reached the caller at 1.8 s and four at 2.1 s from first submission. The target is at least 99.9% correct within two seconds. Does this sample meet it?

Keep 100 new 4 MB manifests daily for 25 days in two copies. There is 18 GB of usable space in total. A 100 Mbit/s usable outbound link carries two full downloads/s. Which upgrade, if any, would you fund?

Defend your first decision before turning the page.

_Write or draw here._

## Page 27 · Revisit your decision

_Return visits_

### On a later visit

Now the records show two different boats with separate paid bookings for the same berth and interval. The team offers a perfectly current vacancy display. Would that have prevented this? How would you handle the existing bookings?

_Write or draw here._

What stays true? Which part of your first answer would you change, and why?

_Write or draw here._

Compare both answers on p. 57.

## Page 28 · Come back to one assumption

_Return visits_

About a month later · 8 min

An admissions office says a document has been received. An applicant cannot see it after a restart. A reviewer has changed jobs. Only assigned reviewers may open it for assessment. What needs investigating, and what would you decline to promise?

The original and its lookup survive. A carrier accepted a message. Two workers each take 100 ms per check. There are 8 checks/s on average. Of 100 replies, 94 took 100 ms and six took 900 ms. A manager wants twice the workers to meet a p95 below 200 ms. Would you agree? The office is also deciding whether to promise recovery after losing the site containing both records.

Defend your first decision before turning the page.

_Write or draw here._

## Page 29 · Revisit your decision

_Return visits_

### Come back to one assumption

Now the trace shows that each slow check spent 800 ms waiting for the same lookup, with no queue for workers. Which part of your recommendation changes?

_Write or draw here._

What stays true? Which part of your first answer would you change, and why?

_Write or draw here._

Compare both answers on p. 58.

## Page 30 · Return to the weakest part

_More practice_

An export is accepted in 80 ms and completed in four minutes. What belongs on two separate lines? A restart needs four minutes of work but the source data must be deleted in three. What would you renegotiate?

_Write or draw here._

A shared folder is added. Ask three questions that change a decision.

_Write or draw here._

Two requests arrive with the same confirmation key C1 but different rooms. Is it a retry? Which history would you inspect before replying?

_Write or draw here._

## Page 31 · Try it again

_Change the inputs_

### After attempt 01

The claims office reserves number 81 in a register that survives a restart. The form itself is still on the phone when the handler stops. Which receipt could the office issue? When could the claimant delete the form? Could they infer payment?

_Write or draw here._

### After attempt 02

Ren’s project membership ends. An independent grant still permits Ren to preview version 2, even after leaving. An old link now opens the latest version, v3. Which of the v2 preview, the link and a v2 original download should work?

_Write or draw here._

Check 01 on p. 47    /    02 on p. 47.

## Page 32 · Try it again

_Change the inputs_

### After attempt 03

A gate loses its guest list. A trusted journal still records every ticket issued, cancelled and used, in order, for this event. What could you rebuild before reopening the gate? What if yesterday’s cancellations are missing?

_Write or draw here._

### After attempt 04

A fire destroys the one rack containing three complete copies. What if power to that rack had only been cut?

_Write or draw here._

Check 03 on p. 47    /    04 on p. 47.

## Page 33 · Try it again

_Change the inputs_

### After attempt 05

A library loses its permission service. Public opening hours come from an independent public file. Private loan histories need a current permission check. A third app server is ready. Which requests could it serve, and what would you test after recovery?

_Write or draw here._

### After attempt 06

Use the checkout problem on p. 20. Change the offer on p. 21 only after your first answer.

_Write or draw here._

Check 05 on p. 47    /    06 on p. 48.

## Page 34 · Try it again

_Change the inputs_

### After attempt 07

A document read starts at second 0. An edit takes effect at 2 and completes at 3. The read returns the old text at 5. Another read starts at 6 and returns the same old text at 8. Nothing else changes. Which reads could be linearizable? What if the promise allows 30 seconds of lag at delivery?

_Write or draw here._

### After attempt 08

Twelve parcels arrive together at four idle counters. Each counter loads one parcel in 200 ms and starts the next immediately. The van leaves at 500 ms. How many parcels miss it? What is the smallest counter count that gets all twelve aboard?

_Write or draw here._

Check 07 on p. 48    /    08 on p. 48.

## Page 35 · Try it again

_Change the inputs_

### After attempt 09

One branch records 18 calls at 40 ms and two at 900 ms. Another records 180 calls, all at 40 ms. Pool the calls and test p95 and p99 against a strict 100 ms target using nearest rank. Can the first branch still have a valid complaint?

_Write or draw here._

### After attempt 10

A lab receives 30 jobs/s. Two workers prepare 10 jobs/s each. Every job then needs two writes to a store rated at 35 writes/s. Would doubling the workers alone help? A second proposal combines both records into one write. Which proposal, or combination, is worth testing?

_Write or draw here._

Check 09 on p. 48    /    10 on p. 48.

## Page 36 · Try it again

_Change the inputs_

### After attempt 11

A school promises to accept assignments until noon. A pupil starts sending a file at 11:59. The last byte arrives at 12:01. Ask the question that decides whether this is late. For each answer, sketch the receipt and the rule for an interrupted upload.

_Write or draw here._

### After attempt 12

The caller recorded 2,000 eligible uploads. For 1,997 it can prove timely success. One missed the deadline and two lost their outcome records. Can you decide whether 99.9% were served? What single recovery could settle it? What if the next window has no uploads?

_Write or draw here._

Check 11 on p. 49    /    12 on p. 49.

## Page 37 · Try it again

_Change the inputs_

### After attempt 13

A kiosk log shows 720 distinct orders in a busy minute. A quarter of them needed one retry each in the same minute. All attempts reached the service. It can finish at most 14 attempts/s. Does the minute fit? Could you blame the database?

_Write or draw here._

### After attempt 14

Keep 500 files/day at 4 MB each for ten days in three copies. At steady state there are 70 GB of usable payload capacity in total. Assume the load is evenly spread across three equal locations. Deletion stops for two days but arrivals continue. At which file do you first run out?

_Write or draw here._

Check 13 on p. 49    /    14 on p. 49.

## Page 38 · Try it again

_Change the inputs_

### After attempt 15

A gallery sends 25 responses/s. Five are full 4 MB files. The rest are 0.25 MB previews made on demand. Would you upgrade a 600 Mbit/s usable link? Now the app replaces every preview with the full file. Which limit changes?

_Write or draw here._

Check 15 on p. 49.

## Page 39 · Clue 1

_Use one clue at a time_

01   Which part disappears when the process ends?

02   Who was actually verified?

03   Can you recreate the missing item?

04   Is the problem a process restart or permanent loss of a location?

05   What fact survived each fault?

06   Put both reads before the first change.

07   Which change do you know is absent?

08   How many jobs fit on one worker’s timeline?

09   Sort the durations.

10   Which stage does every job need?

11   Which wrong outcome would most hurt the customer?

12   At which point can you see every eligible timeout?

13   Which people act today?

14   Count the files still there at steady state.

15   Circle one arrow and one second.

Checkout · When was the first discount actually granted?

Room · Put both searches before either change. What do they prove?

## Page 40 · Clue 2

_Use one clue at a time_

01   Circle the facts a replacement must find without the phone.

02   Which record says that person may see this version now?

03   Name the independent fact you would use.

04   Count complete versions including lookup information at the instant of reply.

05   Could an authorised original download finish right now?

06   Which existing row can both writers lock? Which action is Alice repeating?

07   Separate an old observation from proof of an old result.

08   Compare the rate that could finish with the rate actually offered.

09   Number the positions from one. Which group contains position 95?

10   Price the extra useful completions through the entire path.

11   Does merely finding a result reserve anything?

12   Compare five whole misses with the exact allowance before rounding.

13   Write seconds per day on the next line. Keep the peak separate.

14   When does the second placement enter the calculation?

15   How many bits cross per byte?

Checkout · Which fact must the second counter check at that moment?

Room · Erase one location. Point to the next safe decision. Keep your units beside each number.

## Page 41 · Opening questions

_Compare after trying_

Check the instrument, times and actual booking records. Back-to-back sessions can both fit if no turnaround is needed. If the sessions overlap, both observations may have preceded either grant. Protect the current check and grant together for that instrument. A faster screen still leaves time for a competing claim.

21,600 ÷ 86,400 = 0.25 downloads/s. At the peak, 2/s × 2 MB × 8 bits/byte = 32 Mbit/s. The link is short by 2 Mbit/s. If delivery can wait, ask how long the burst lasts and how much capacity remains afterwards.

### The whiteboard

Need · What do I want to do? Open this version on my laptop.

Rule · What must be true? After “Saved”, I can retrieve v3 despite an uploader restart.

State · Which facts must remain? The bytes and an authorised way to find this version.

Mechanism · Where do we enforce it? Wait for the complete row to survive an uploader restart before replying.

Cost · What am I paying for? Storage, a longer wait and sometimes a refusal.

## Page 42 · Check the decision

_First attempts only_

### 01    Draw a receipt

The phone hands v3 to the uploader. On storage that survives this restart, keep the exact bytes and a record connecting the owner and v3 to those bytes. Only then can the app say “Saved”. A fresh process checks access and follows the record. The wait costs time and can prevent a success.

Repair · Two boxes may share one process. Erase their private memory and follow the request again.

### 02    Decide who may read

Check the server’s session to find the guest. Look up the recorded owner and any current grant for the organisation, object, version and preview action. Enforce this even on a direct link. Withhold private content if permission is uncertain.

Repair · Try signing in as yourself and supplying someone else’s name. A valid identity can still lack a right.

### 03    Find the deciding record

With the original, the recipe and a valid mapping, rebuild the thumbnail. Without any surviving link from its owner and version to the object you cannot safely retrieve that person’s photo by name. Publish only versions that resolve to verified, recoverable bytes.

Repair · A list may be the only source of a fact. Don’t call it disposable until you can point to a reconstruction path.

## Page 43 · Check the decision

_First attempts only_

### 04    Place the loss on a timeline

In the first history none survive. In the second B holds one complete version. Waiting for two independently placed copies covers one physical erasure in this model. It doesn’t select a safe writer.

Repair · Write “copying” beside an unfinished placement. Cross it out when testing the receipt.

### 05    Separate survival from service

A copy can survive while every name-based read fails. Without the lookup we can’t find the original safely. The second failure is different. If previews can occupy only six of eight worker slots, two remain for original reads. Check that previews can’t also take every storage connection. Test a permitted download and an appropriate refusal.

Repair · An intact object is necessary. Follow the other dependencies of a successful read.

### 06    Reconstruct two claims

Both searches can precede both grants. Lock Room 4 and check access on every path. For a new claim, recheck live overlaps. Save H11 and the A1 receipt together. A matching retry gets that receipt with the original expiry before any new overlap check. Refuse B1 while H11 is live. With a new key B2, an 11:00 start is adjacent. A live hold can convert at 299. At 300 a new conversion is too late. Confirm with a separate key C1. Save B101 under C1 with the change. At 301 verify access and match C1 to the same request, then return B101.

Repair · A second ordinary check can race. Locking only the matching holds locks nothing in an empty calendar.

## Page 44 · Check the decision

_First attempts only_

### 07    Test a later read

A known omission at 31 seconds breaks the limit. A 31-second-old progress report alone leaves it unproven. There may have been no changes. A newer marker only helps if all changes through it were applied. Include time on the trip back to the caller. Refresh, use a suitable source or withhold. A suggestion can’t establish a right.

Repair · Even a copy that eventually catches up may miss the deadline. Name the evidence for the bound.

### 08    Follow a single worker

One worker can finish 10/s. Six slots give 60/s ideal. At most 12/s finish in steady state at this demand. Each job still needs 100 ms of service. Waiting could increase latency.

Repair · Concurrency counts work in progress. Put “per second” only beside rates.

### 09    Find a slow request

The fast group contributes 95 × 100 = 9,500 ms and the slow group 5 × 2,000 = 10,000 ms. Divide 19,500 by 100 for a mean of 195 ms. Position 95 is 100 ms and 99 is 2,000 ms. With six slow calls only positions 1 to 94 are fast. Both percentiles are now 2,000 ms.

Repair · The mean shares out the total. A percentile selects a position under this rule.

## Page 45 · Check the decision

_First attempts only_

### 10    Price an upgrade

Two workers can prepare 2 × 10 = 20 jobs/s. Four offer 40/s upstream. In either case every job still visits a store that can save only 15/s. Doubling the worker bill buys no higher ceiling. Losing one worker leaves 10/s in the first design and a 15/s ceiling in the second. A requirement to tolerate that failure might justify the extra spend.

Repair · Extra idle resources don’t relieve a busy store. Check where work waits.

### 11    Ask a question that matters

Ask whether seeing a room reserves it. If search is advisory we can use a copy with agreed lag and protect exclusivity on a later change. If the result guarantees a slot, the search must secure a right with an owner, room, interval and expiry. A list of twenty results could block twenty rooms. Offer to hold just the one selected. Leave calendar sync outside the first brief.

Repair · A technology is a proposed answer. Ask what the user needs before naming it.

### 12    Count eligible misses

Count each eligible search once at the caller, including the time spent retrying. 9,999 × 0.0005 = 4.9995. Only four whole misses fit. Five fail even if the display rounds to 99.95%. A fast p95 among served searches can meet a separate target. Neither statistic settles a longer window.

Repair · A rounded percentage can hide the difference. Use integer counts for the comparison.

## Page 46 · Check the decision

_First attempts only_

### 13    Estimate a peak

40,000 × 5 = 200,000/day. Divide by 86,400 for about 2.315/s, then multiply by ten for about 23.15/s. Require a measured limit for the same mix, response targets and failure scope before splitting.

Repair · The peak is a short interval. Counting every second at the peak invents daily work.

### 14    Size retained data

2,000 photos/day × 30 days leaves 60,000 photos. At 3 MB each they need 180,000 MB. Divide by 1,000 for 180 GB of distinct contents. Two copies require 360 GB of payload before overhead. That level holds only while old bytes are actually removed as new ones arrive.

Repair · A short traffic peak says nothing about how many items survive for a month. Start with daily volume.

### 15    Size an outbound link

20/s × 3 MB = 60 MB/s. Multiply by eight for 480 Mbit/s. It fits this usable limit.

Repair · Retention and the number of internal copies don’t multiply this customer transfer. Recheck the side of the boundary.

## Page 47 · What changed?

_After trying the new problem_

### After attempt 01

“Number 81 reserved” is defensible if the identity and number are recorded. Deleting the only form would lose the claim. For “Submitted for review”, first make the complete claim retrievable under 81 and discoverable as pending after restart. Approval and payment need their own evidence.

### After attempt 02

Only the v2 preview. Resolve the link to its actual version and check Ren’s current grants for the requested action there. The link points to v3. The surviving grant covers neither v3 nor a download of the original. A cached project approval could wrongly allow both.

### After attempt 03

Replay the complete journal by ticket and holder. Remove cancelled and used tickets to rebuild the list of remaining entitlements. Check the presenter and protect each new admission against reuse. With a gap, a valid-looking barcode might have been cancelled. Recover the missing decisions before admitting anyone whose right is uncertain.

### After attempt 04

One physical fault can erase all three. A temporary outage can leave all three intact but unreachable. Separate their placement to cover permanent rack loss.

### After attempt 05

The independent path can still serve opening hours. Every app lacks the evidence needed for a private history, so keep those reads closed. Adding an app cannot restore that dependency. After recovery, try the borrower’s own history and a different borrower’s request for it. Only the first should succeed.

## Page 48 · What changed?

_After trying the new problem_

### After attempt 06

Both observations can precede either redemption. Protect the unused check, redemption and local discount decision together against every writer. With one global use, the voucher ID has one winner. Per customer, use the pair of voucher and verified customer. Different people can succeed, repeated claims by one person compete. This local decision proves no separate payment, refund or provider outcome.

### After attempt 07

The first read overlaps the edit. Place it at second 1 and the old text makes sense. The second begins after the edit completes, so there is no legal place for it before the edit. Both results can fit the age limit. Even from second 2 the omissions are only 3 and 6 seconds old. In a live system check that earlier edits are present too.

### After attempt 08

Four finish at 200 ms and four more at 400 ms. The last four finish at 600 ms and miss the van. Each counter has time for just two whole parcels before departure, so twelve need at least six counters. Six finish two waves by 400 ms. Quoting 20 parcels/s alone hides the deadline.

### After attempt 09

In the pool, positions 1 to 198 of 200 take 40 ms. Positions 190 and 198 give p95 and p99, so both pass. At the first branch alone, p95 is position 19 of 20, or 900 ms. A pooled target can pass while this branch misses the same target. Check whether the agreement covers each branch.

### After attempt 10

Two writes per job cap the store at 35 ÷ 2 = 17.5 jobs/s. Four workers alone leave that limit in place. One write per job alone leaves two workers capped at 20 jobs/s. Together the changes could support 30/s if the larger write still sustains 35/s and preserves both records. Measure it under load before buying.

## Page 49 · What changed?

_After trying the new problem_

### After attempt 11

Does starting or finishing count? If finishing counts, record when the complete file arrived on the school’s clock. This file is late. If starting counts, the school must have recorded the pupil, assignment, upload ID and start time before noon. A start receipt can reserve eligibility. Agree a grace period and how to resume that same upload so a fresh submission cannot borrow the old start time. Only the final receipt confirms the file arrived.

### After attempt 12

Two misses fit. The missing records put the true count between one and three. Recover proof of one more timely success and even the worst case meets the target. Proving one more miss still leaves two or three possible. Keep both unknowns in the population and report the gap. With no eligible operations there is no verdict.

### After attempt 13

The 720 user operations average 12/s. The retries add 180 attempts. That makes 900 attempts in 60 seconds, or 15/s. At most 840 can finish during the minute. At least 60 must wait or be refused. Measure waits at each stage and investigate the retries before deciding where to add capacity.

### After attempt 14

Each day adds 500 × 4 MB × 3 = 6 GB across the copies. Ten days occupy 60 GB, so the first missed cleanup takes the total to 66 GB. The second would need 72 GB. After another 333 files at 12 MB each, only 4 MB remain. File 334 on the second day cannot be fully placed, even before other overhead.

### After attempt 15

Five originals and twenty previews need 5 × 4 + 20 × 0.25 = 25 MB/s, or 200 Mbit/s. That fits. Replacing all previews with originals takes 25 × 4 × 8 = 800 Mbit/s. The link falls short by 200 Mbit/s. Restoring the preview behaviour could avoid an upgrade. The saved files have not changed.

## Page 50 · What remains?

_Check the experiments_

### The cut just after the receipt

Complete at ACK · required count   /   A erased   /   A unreachable instead   /   New write while A is down

A · 1   /   None left.   /   A survives. None reachable.   /   One placement possible in B or C.

A, B · 2   /   B remains.   /   Both survive. B reachable.   /   Two possible in B and C.

A, B, C · 3   /   B and C remain.   /   All survive. B and C reachable.   /   Three required. Only two possible.

A complete copy can survive a temporary outage and still be unreachable. For the next write, compare the required count with the zones still able to accept data. That count gives nobody authority to write. When A was the only complete copy and is erased, nothing survives. If B had finished too, B can supply the bytes once the lookup path works.

### One second with a continuous supply of work

Workers   /   Service time   /   One worker   /   All workers

1   /   100 ms   /   10/s   /   10/s

1   /   200 ms   /   5/s   /   5/s

3   /   100 ms   /   10/s   /   30/s

6   /   100 ms   /   10/s   /   60/s

10   /   50 ms   /   20/s   /   200/s

At 100 ms per job, one worker finishes 1,000 ÷ 100 = 10 jobs in a second. Three finish 30 and six finish 60. Each job still takes 100 ms.

## Page 51 · Look beyond a fast average

_Check the experiments_

### Sort 100 requests from fastest to slowest

Fast / slow   /   Mean   /   p95 / p99   /   Miss 500 ms

100 / 0   /   100 ms   /   100 / 100 ms   /   0

99 / 1   /   119 ms   /   100 / 100 ms   /   1

95 / 5   /   195 ms   /   100 / 2,000 ms   /   5

94 / 6   /   214 ms   /   2,000 / 2,000 ms   /   6

0 / 100   /   2,000 ms   /   2,000 / 2,000 ms   /   100

With five slow calls, the mean is (9,500 + 10,000) ÷ 100 = 195 ms. Nobody waited 195 ms. The sixth slow call moves position 95 into the slow group. Position 99 was already there.

### Each row is a separate batch of logical searches

Eligible searches · misses   /   Target   /   Whole misses allowed   /   Verdict · budget used

10,000 · 10   /   99.95%   /   5   /   Fails · 200%. Separately, p95 for served searches is 150 ms.

10,000 · 5   /   99.95%   /   5   /   Meets · 100%.

10,000 · 6   /   99.95%   /   5   /   Fails · 120%.

9,999 · 5   /   99.95%   /   4   /   Fails · 5 ÷ 4.9995 ≈ 100.0100%.

10,001 · 5   /   99.95%   /   5   /   Meets · 5 ÷ 5.0005 ≈ 99.9900%.

1 · 0 or 1   /   99.9%   /   0   /   Meets at zero. One miss fails and uses 100,000% of 0.001.

1 · 0 or 1   /   100%   /   0   /   Meets at zero. One fails. No consumption ratio with zero budget.

0 · 0   /   Any   /   No observations   /   No verdict, rate, allowance or percentile.

In the first batch, 9,990 ÷ 10,000 = 99.90%. Ten misses consume twice the allowance of five, even though the served searches meet the latency target. At 9,999 searches, 0.05% allows 4.9995 misses. Only four whole misses fit.

## Page 52 · Keep the units

_Check the experiments_

### Daily activity and a short 10× peak

Action per person   /   Total per day   /   Mean → peak per second · 86,400 s   /   Quick mean → peak per second · 100,000 s

5 searches   /   200,000   /   2.3148 → 23.1481   /   2 → 20

1 change   /   40,000   /   0.4630 → 4.6296   /   0.4 → 4

2 changes   /   80,000   /   0.9259 → 9.2593   /   0.8 → 8

At the 10× peak, 200,000 × 10 ÷ 86,400 gives about 23.15 searches/s, above 22/s. Using 100,000 seconds gives 20/s, 13.6% too low. Counting a hold and a confirmation doubles changes to about 9.26/s. The search rate stays the same.

### Storage · customer photos at steady state

Keep for   /   One set of contents   /   Two copies · limit 500 GB

30 days   /   2,000/day × 30 days × 3 MB = 180 GB   /   360 GB · fits

60 days   /   120,000 photos × 3 MB = 360 GB   /   720 GB · 220 GB over

### Transfer · one client-facing link

Downloads   /   Byte rate   /   Bit rate · limit 600 Mbit/s

20/s   /   20/s × 3 MB = 60 MB/s   /   480 Mbit/s · fits

40/s   /   40/s × 3 MB = 120 MB/s   /   960 Mbit/s · 360 Mbit/s over

## Page 53 · A defensible brief

_Room exercise_

For authorised employees in Australia, support suggestions up to 30 s behind, exclusive five-minute holds, confirmation and expiry. Enforce access on each request. Leave out external calendar sync, recurrence, notifications and screen design. Clarify privacy, recovery time and cost.

Draw the employee, app and calendar. Both searches can see free. Every writer locks the same existing room row, checks permission, looks for a saved outcome, then checks for live overlaps before a new grant. Save Alice’s H11 and its A1 outcome together. Bob’s interval overlaps until 11:00, so refuse B1. A fresh request starting at 11:00 can fit.

At second 299 the owner can still convert H11. Mark the same reservation booked as B101 and save the confirmation result under C1 in one transaction. At 300 a fresh conversion is too late. If the reply vanished, a verified retry of C1 at 301 returns B101 if it committed. Retrying A1 could only recover the original hold receipt.

Keep live rights exclusive and confirmed bookings recoverable through one lost zone. For full copies require at least two independent complete placements at the reply. Pause if current authority or survival is uncertain. Copies alone can’t decide who may write. The wait and extra space have a price.

Over a rolling 30 days count each valid, authorised operation within policy once at the caller. I’d propose two seconds from first submission, including retries. A hold and confirmation count separately. Count timely, correct conflicts as served and track actual bookings separately. Aim for at least 99.95% served for searches and 99.9% for changes.

The batch allows 10,000 × 0.0005 = 5 misses. Ten is too many. The p95 of 150 ms among served searches clears 200 ms and excludes those ten misses. Ask for a full window of data and check created confirmations separately against 500 ms at p95.

40,000 people making five searches and one change give 200,000 searches and 40,000 changes per day. Divide by 86,400 and multiply by ten for peaks of 23.15/s and 4.63/s. If everyone both holds and confirms, the change rate doubles to 9.26/s. Test that mix, including a missing zone. Ask how large replies are and how long bookings stay. I’d defer a cache until we can point to a slow or overloaded read path.

### After the change

One durable local record of the booking, its lookup and saved decision can survive this restart. Drop the wait for a second zone only after removing the guarantee against zone loss. Losing the sole disk would lose the booking. Keep access and overlap checks, expiry and safe recovery of a lost reply.

## Page 54 · Compare the evidence

_After both answers_

First clarify what the receipt promised. Pick one affected person and trace one result. A lost record would leave a gap between receipt and retrieval. If requests are just waiting, look for growing queues and timeouts under load. Compare a result that still opens. With the new fact, verify the intended grant at the time of reading. A refusal could be correct. Never bypass permission to improve the graph. We have no evidence yet that more servers would help.

## Page 55 · A new commission

_Compare after trying_

Give each coat its own row. Both groups can succeed if each gets a different available coat. Protect the selection and recording of a specific coat together. If two desks pick coat 1, the second must recheck after waiting and can try coat 2. With both on loan, decline the third overlapping request even if the catalogue still shows stock. Verify current group membership at collection.

Save the group, coat, interval and receipt together. Wait for that loan and its lookup to be recoverable through the loss of either location before confirming. Withhold new grants if the surviving service cannot establish who may write.

8,640 members × 5 lookups = 43,200 a day. Divide by 86,400 for 0.5/s. The peak is 6 × 0.5 = 3/s. The rate fits the test. Count each eligible lookup once from first submission, including retries. The sample allows 3,000 × 0.001 = 3 misses. Four fail. Investigate what delayed them and ask for the full measurement window.

200 photos/day × 20 days × 5 MB = 20,000 MB. That’s 20 GB of distinct photographs and 40 GB across both copies. The link needs 3 × 5 × 8 = 120 Mbit/s, above 100 Mbit/s. Test smaller previews if they meet the need. Another app server cannot remove that shortfall.

### After the change

After the change, deny collection by the former member. The group still owns the loan unless a cancellation rule applies. A different current member might collect it. Check for an actual release before reallocating the coat.

## Page 56 · Next visit

_Compare after trying_

The owner’s read shows the version and lookup survived this restart. Your own access ended with the only grant, so a refusal can be correct. Keep the permission check on the new read even if you still have the link.

A1 establishes the original hold. A lost C1 reply could hide a committed booking. Check access and the request details, then look for C1’s saved outcome before trying a fresh booking.

### After the change

An open page only proves the page responded. Ask whether it describes C1 and how current it is. Even a C1 status page can lag the booking record. A matching retry can recover a booking committed while H11 was live. If C1 never committed and the hold has expired, a new conversion must fail.

## Page 57 · On a later visit

_Compare after trying_

Compare the verified skipper, booking key, berth and interval with the committed records. A retry can return the same booking ID twice. Two printouts alone leave the number of grants unknown. Check the payment record separately before drawing conclusions about charges.

Have every booking path lock the same berth record. Once it holds the lock, check access. Return a saved outcome only if the key and details match. For a new claim, recheck live overlaps, then commit the booking and its result together if the berth is free. With full copies, wait for the booking, lookup and outcome to be recoverable at two independent sites before confirming. Pause grants if the survivor cannot establish authority.

17,280 × 5 = 86,400 checks/day, or 1/s on average. We expected 5 logical checks/s. The rush brought 90 checks and 10 retries in ten seconds, or 10 attempts/s. At 8 attempts/s only 80 can finish in that interval during the fault. At least 20 would be unfinished or refused. Replay that burst and trace retries. The backlog alone cannot tell us how many distinct checks missed their deadline.

The sample has 5,000 initial attempts plus 6 retries, or 5,006 attempts for 5,000 logical checks. The clock starts at the first submission, so the two replies at 1.8 s count and the four at 2.1 s miss. Count 4,994 + 2 = 4,996 served. That’s 4,996 ÷ 5,000 = 99.92%. At 99.9% the budget is 5,000 × 0.001 = 5 misses. Four fit. Counting all six failed first attempts as missed checks would reverse the verdict. Ask for the complete window before judging the service.

100 × 25 × 4 MB = 10 GB of distinct manifests. Two copies need 20 GB before overhead, already 2 GB beyond the space available. Fund more usable space or renegotiate retention. Two downloads each second need 2 × 4 × 8 = 64 Mbit/s. That fits the current link at this rate. Check bursts before paying for more.

### After the change

With two paid grants the rule has already been broken. Stop assigning the disputed berth, preserve both records and arrange a remedy with the marina and the skippers. Even perfectly current screens can both show free before either grant. A faster display cannot replace the protected booking decision.

## Page 58 · Come back to one assumption

_Compare after trying_

Ask whether received means recoverable for later work, immediately available to the applicant, delivered to a reviewer or seen. Trace the applicant’s own retrieval path. The reviewer’s job change need not explain that failure. Check the reviewer’s current assignment before allowing assessment. Carrier acceptance proves no display.

A worker can finish 1,000 ÷ 100 = 10 checks/s. Two offer up to 20/s for the worker step. An average of 8/s can hide bursts. The mean reply takes (94 × 100 + 6 × 900) ÷ 100 = 148 ms. Only 94 replies are fast. Position 95 is 900 ms. Trace those six waits before buying workers.

For the stronger receipt, require the original and its lookup to be recoverable at an independent site before acknowledging. Test recovery and current reviewer assignments there. Surviving records alone do not guarantee a timely read.

### After the change

The trace accounts for all 900 ms in each slow reply. The worker took 100 ms and the lookup took 800 ms. Even an idle worker would still wait for that lookup. Examine the six lookups against fast ones and repeat the measurement after fixing the delay.

## Page 59 · Further decisions

_More practice_

### An export is accepted in 80 ms and completed in four minutes. What belongs on two separate lines? A restart needs four minutes of work but the source data must be deleted in three. What would you renegotiate?

Measure time to a recoverable work receipt for eligible submissions. Separately measure accepted jobs reaching an authorised, retrievable result by a deadline. If restarting requires the original data throughout, you cannot promise the same result under that deletion rule. Obtain permission to retain the version longer or change what can be guaranteed before accepting the job.

### A shared folder is added. Ask three questions that change a decision.

Who owns files after a move? Decide whose rights apply. When does revocation take effect? Choose where to recheck. Must a listing include every completed change? Name the allowed lag.

### Two requests arrive with the same confirmation key C1 but different rooms. Is it a retry? Which history would you inspect before replying?

A matching key alone is insufficient. Compare the authorised caller and details with the stored decision. If C1 already confirmed Room 4, reject its reuse for Room 9. A genuine repeat for Room 4 can recover the original result. A new booking needs its own key and overlap check.

## Page 60 · What did your answer show?

_Mark your work_

Score each line 0, 1 or 2 using your own evidence.

### Promise

0   Wrong actor or outcome

1   Names the outcome

2   Specifies the observer, exclusions and relevant fault or period.

### Evidence

0   Invents a fact

1   Names a record or quantity

2   Locates the surviving record or computes the right population with units.

### Mechanism

0   Lists boxes without order

1   Explains the normal path

2   Locates enforcement and traces the changed condition safely.

### Judgement

0   Makes an absolute claim

1   Names a cost

2   Compares a viable alternative, its limit and the next test.

For a full design, aim for 6 of 8 or better, every row at least one and correct units. Rework any answer that allows conflicting grants, treats a suggestion as a right, loses acknowledged facts under the agreed fault, bypasses permission or judges health from fast successes alone. If a skill wasn’t tested, leave it unobserved. Score a later attempt separately.

## Page 61 · Terms in context

_First-use reference_

Authentication checks identity. Authorisation decides whether this actor may perform this action on this object now.

A trust boundary is a crossing where another party’s claims must be checked.

An invariant is a rule that must hold. An authoritative record decides a fact. A derived view can be rebuilt from its sources.

A failure domain groups things that can fail together. Redundancy adds copies. Fault isolation contains damage. Failover moves service. Verify recovery and judge reliability over time.

A request key identifies one action. Retry a hold with A1 and a confirmation with C1. Distinct claims still compete.

A logical operation is one user action. The first attempt and its retries share one deadline and contribute one outcome to the service measure. Count attempts separately for load.

Atomicity makes changes all or nothing. Isolation constrains the histories that can occur when operations overlap.

A half-open reservation includes its start and excludes its end. The time it reserves is separate from how long its hold lives.

A linearizable read must fit the real order of completed operations. Eventual convergence alone sets no deadline.

Latency · How long did this call take?

Throughput · How many useful jobs finish each second?

Availability · Which eligible operations were served as promised?

Durability · Did the saved fact survive this fault?

Read consistency · Which history could give this answer?

Freshness · How far behind can this copy be?

Scalability · What happens to capacity as we add resources?

An indicator measures service. An objective sets a target over a window. An agreement can specify consequences.

A decimal MB contains 1,000,000 bytes. An eight-bit byte makes 1 MB/s equal to 8 Mbit/s.
