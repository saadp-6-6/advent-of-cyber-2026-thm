# Advent of Cyber 2026, Day 12: Last Cookie Standing 

**Category:** Web application security / race condition (concurrent requests)
**Platform:** THM, Advent of Cyber 2026, Day 12, Last Cookie Standing

---

## Alert

The lights flicker twice and Wareville goes dark. The SOC stays up on McSkidy's backup generator, the bank, hospital and school have stopped reporting, and the GET Bandits are working through the town's web applications endpoint by endpoint. One of those applications is the Wareville Incident Review Portal: an AI-assisted reviewer classifies each suspicious activity report and recommends whether a temporary investigation token should be issued. Under normal conditions one report gets one token. The portal records show a single report with several valid tokens. The checks were not bypassed. The backend issued tokens faster than it recorded that it had already issued one.

## Evidence

**The sequence in the backend**
1. Check whether the report already has an investigation token.
2. Generate the investigation token.
3. Mark the report as processed.

Between step 1 and step 3 there is a gap. Requests that arrive close together can all pass step 1 before any of them has finished step 3, so several of them go on to generate a token. The room's cookie example says the same thing: two elves check the last cookie, both are told yes, both are told they claimed it.

**Normal behaviour, one click at a time**
- Report in the portal: Risk level High, Recommendation: Issue investigation token, Reason: multiple failed login attempts from an unknown IP were detected during the Christmas outage.
- The recommendation is advisory. The backend decides whether a token can be created.
- First click: Token issued goes from No to Yes, the report is marked processed and a temporary token is generated.
- Second click: rejected, because the report already has a token.
- Reset Lab restores the report and removes the token, which is the starting point for the concurrent test.

**The sensitive request**
- Request: POST /api/reports/12/issue-token
- POST because it performs an action that may change application data.
- /api/reports/12/issue-token names the token-generation endpoint, and 12 is the ID of the report being processed.
- The response carries the newly generated investigation token.
- Before the request the report has no token. After it, the report should have exactly one token and be marked processed.

**The proof of concept**
- A short Python script on the AttackBox: concurrent.futures.ThreadPoolExecutor with max_workers=10, each worker calling requests.post on the same URL, results printed as JSON.
- Ten concurrent requests, one report.
- Every response came back status success, ai_risk High, message Investigation token issued, each with its own token: INV-12-U5DPZ7, INV-12-0EZPJM, INV-12-RVG9LB, INV-12-6BI04T, INV-12-Q5694T, INV-12-GRP4BR, INV-12-HBEXJM, INV-12-RDK50I, INV-12-R6PSXM, INV-12-SKOM9P.
- The portal's Token History table then showed ten valid tokens against report 12.
- The case-closed screen read: race condition confirmed, and gave the flag THM{one_token_too_many}.

**Why the AI classifier is not the cause**
- The classifier analyses the report text and recommends a token. It never issues one.
- Its recommendation for this report, High risk, issue a token, was correct for the report.
- The rule it was supposed to support, one token per report, is enforced by the backend, and the backend did not enforce it under concurrency.

**The fixes the room lists**
- Atomic operations: validation and the state change happen as one indivisible step.
- Database locking: coordinate concurrent access so two requests cannot process the same report at once.
- Transactions and uniqueness constraints: the database itself refuses a second token for the same report.
- Idempotency controls: a repeated request for the same logical operation returns the first result instead of creating another.

## Analysis

- This is a race condition: CWE-362, concurrent execution using a shared resource with improper synchronisation. The exact shape here is a time-of-check to time-of-use gap, CWE-367: the check and the use are separate steps, and the state can change in between.
- The application is correct when requests are serialised. A tester who only clicks the button once, twice, slowly, never sees it. Concurrency is the input that breaks it, which is why the finding needs a burst of requests rather than a clever payload.
- The impact is amplification of an operation the application meant to allow once. Ten valid tokens from one report means ten usable artefacts from a single decision, and any control that assumes one token per report, or counts tokens to estimate how many reports were reviewed, is now wrong.
- The uniqueness constraint is the fix that holds even if the code path is later refactored, because the rule lives in the data. A conditional update that only succeeds while the token column is null gives the same guarantee atomically. A row lock inside a transaction does it too, at the cost of serialising requests on that row.
- Idempotency is the other half: two identical requests should end with the same token, not two tokens. That is what makes a retry safe rather than a way to mint tokens.
- From a SOC desk, the detectable signal is not the single request, it is the shape: several requests to the same state-changing endpoint from one source inside a second, and more than one artefact where the business rule allows one. The token rows themselves carry timestamps that sit in the same second, which is exactly what makes it hard to spot one at a time.
- The room's framing is worth keeping: the classifier was a red herring placed next to the real flaw. AI-assisted components get attention, and the boring check-then-act in the backend is where the bug was.

## MITRE ATT&CK and CWE mapping

| Observation | Mapping |
|---|---|
| Racing the token endpoint to make one allowed action happen several times | T1190 Exploit Public-Facing Application, closest fit (assumption) |
| Collecting several valid tokens for one report | T1078 Valid Accounts, loose fit only (assumption) |
| Reading the report records to confirm duplicate tokens | T1213 Data from Information Repositories (assumption) |

ATT&CK has no technique for race conditions, so the honest references are CWE-362 (race condition) and CWE-367 (time-of-check to time-of-use). The ATT&CK rows above are the nearest neighbours, not a match.

## Verdict

**Cause: a non-atomic check-then-act in the backend's token generation, reachable with concurrent requests.** The application checked whether the report had a token, then generated one, then recorded it. Ten requests arriving together all passed the check before any of them had recorded the token, so all ten succeeded.

What I did: issued a token once and confirmed the second click was rejected, which shows the rule is enforced when requests are serialised. Reset the lab, found the request the button sends, then sent ten concurrent copies of it with a short Python script and read the Token History table. Ten tokens, one report, flag on the case-closed screen.

As a defender I would: put the one-token rule in the database as a uniqueness constraint on the active token per report, and make the write a single conditional statement or a transaction with a row lock so the check and the write cannot be separated; accept an idempotency key on the endpoint and return the existing token for a repeat instead of minting a new one; alert when a report ends up with more than one active token and when one source sends a burst of the same state-changing request; and test state-changing endpoints with concurrent requests before release, because sequential testing will never find this.

## Solution

Room answers. The answer strings came through blank in what was pasted, so these are worked out from the room text; the flag is the one your terminal output showed on the case-closed screen.

- What type of vulnerability can happen when multiple requests interact with the same resource at nearly the same time? Race condition
- What makes a race condition possible when several requests reach the same resource before the backend updates its state? The check and the state change are not atomic: every request passes the initial check before any request has marked the report processed.
- How many investigation tokens should one report generate? One
- What HTTP method is used to issue the token? POST
- Is the AI classifier the root cause of this vulnerability (yea/nay)? nay
- What flag is revealed after you generate multiple investigation tokens for the same report? THM{one_token_too_many}

How I did it: opened the portal, clicked Issue Investigation Token once and saw the status change, clicked again and saw the backend reject it, reset the lab, read the request in the browser tools, ran the concurrent script from the AttackBox, refreshed the report, and read ten tokens in the Token History table.

## What I learned

- A rule that is checked in code is only as strong as the gap between the check and the write. The same rule expressed as a database constraint has no gap.
- Concurrency is a test input. If I only ever test one request at a time, an entire class of bug is invisible, and the room's two-step click test is the demonstration: correct sequentially, broken in parallel.
- The state that matters here is small, one flag per report, which is exactly the kind of field a race can slip past. The bigger the side effect of the write, the more it is worth a burst test.
- Duplicate artefacts are a detection opportunity: two tokens for one report, two refunds for one order, two signups for one email. Counting artefacts against the business rule is a cheap alert.
- Idempotency keys turn a retry into a safe action. Without one, every retry is another chance to duplicate.
- AI-assisted components are easy to blame and easy to distract with. Read what the component actually does before assigning the cause.

## Appendix: terminal output as pasted

    root@ip-10-48-175-63 :~ # nano poc.py
    root@ip-10-48-175-63 :~ # python3 poc.py
    {'ai_risk': 'High', 'message': 'Investigation token issued.', 'status': 'success', 'token': 'INV-12-U5DPZ7'}
    {'ai_risk': 'High', 'message': 'Investigation token issued.', 'status': 'success', 'token': 'INV-12-0EZPJM'}
    {'ai_risk': 'High', 'message': 'Investigation token issued.', 'status': 'success', 'token': 'INV-12-RVG9LB'}
    {'ai_risk': 'High', 'message': 'Investigation token issued.', 'status': 'success', 'token': 'INV-12-6BI04T'}
    {'ai_risk': 'High', 'message': 'Investigation token issued.', 'status': 'success', 'token': 'INV-12-Q5694T'}
    {'ai_risk': 'High', 'message': 'Investigation token issued.', 'status': 'success', 'token': 'INV-12-GRP4BR'}
    {'ai_risk': 'High', 'message': 'Investigation token issued.', 'status': 'success', 'token': 'INV-12-HBEXJM'}
    {'ai_risk': 'High', 'message': 'Investigation token issued.', 'status': 'success', 'token': 'INV-12-RDK50I'}
    {'ai_risk': 'High', 'message': 'Investigation token issued.', 'status': 'success', 'token': 'INV-12-R6PSXM'}
    {'ai_risk': 'High', 'message': 'Investigation token issued.', 'status': 'success', 'token': 'INV-12-SKOM9P'}
    root@ip-10-48-175-63 :~ #

Then the portal: Investigation Complete, race condition confirmed, FLAG THM{one_token_too_many}.

A few quote characters were mangled by terminal line wrapping in the paste; the token IDs and the flag are as shown.
