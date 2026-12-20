# Advent of Cyber 2026 - Day 19: Battle Plan

## The alert

McSkidy is certain the GET Bandits attacked Wareville, and the surface evidence agrees with her. Echo walks in with one sheet of paper and asks her to read it before deciding anything: "We tested Wareville. The permission is what separates a security test from a crime."

The room is built on that sentence. The same actions, performed by the same skilled person, are either an assessment or an offence depending on written permission from the owner of the systems, and on staying inside what that permission says. Technical ability grants nothing on its own.

So the case stops being about who is capable and becomes about what was authorised: which systems, which actions, which account, which destination, and how much effect for how long. The room then walks an authorised test from the brief to a finished finding, and shows what happens when one member of the team stops respecting the paper.

## Evidence

- The brief names the owner (Wareville Council), the tester (the GET Bandits, Echo leading), the goal (test whether an approved account can interrupt the Grid Training Controller), what is in scope, what is out of scope, the one permitted effect (stop the simulated heartbeat for no more than 60 seconds) and the stop condition (proof recorded and heartbeat restored).

- Three parts carry the whole engagement: the goal says what the owner wants tested, the scope says which systems and actions are allowed and which are forbidden, and the stop condition says when the tester must stop even when they could keep going.

- In scope: GRID-TRAIN-01, the training portal, the test-grid-operator account, TBFC-LAPTOP-07 and the assessment listener at 10.10.24.19. Out of scope: WAREVILLE-GRID-PROD, resident accounts and data, and the hospital, bank and school production systems.

- Reconnaissance is gathering useful information before any active testing, so that actions rest on evidence instead of guesses. What it finds - a reachable sign-in page, an exposed service, another route in - is the target's attack surface.

- The six-step method: confirm permission; define the goal; gather information; build and test a path; prove impact safely; restore, stop and report. Steps three and four repeat, because each piece of evidence decides the next question.

- The room works one turn of that loop as an example: the question is where the authorised sign-in page is, the safe action is reading the supplied application diagram, the evidence is the hostname it names, and the next question follows from that. Nothing is scanned, no password is guessed, no unrelated file is opened.

- Decision 2 reviewed the supplied diagram and portal instead of scanning Wareville. Decision 3 used the supplied account from the approved laptop rather than stolen credentials or a real employee's password. Decision 4 sent three harmless test signals to the approved listener, which confirmed the path without changing anything on the controller.

- The path assembled from evidence: TBFC-LAPTOP-07, through the approved operator account, to GRID-TRAIN-01, out to the approved listener. Every arrow exists because the previous action produced the evidence for it.

- A heartbeat is a small regular signal a device sends to say it is healthy, and monitoring alerts when it stops. Pausing it for under a minute is reversible and proportionate; deleting a configuration file is neither, even though both would prove the account has power over the controller.

- The operation record: 08:12, test-account sign-in from the approved laptop; 08:13, three allowed signals from the controller to the listener; 08:14, interruption recorded and then restored. That record is what the report rests on.

- A finding has five parts: the finding itself, the evidence that supports it, the impact if the weakness were misused, a recommendation, and a limitation saying what the assessment did not test or prove.

- Techo's late card names WAREVILLE-GRID-PROD with scope status OUT OF SCOPE, requested by Techo, no approval. The board refuses it for the same reason the room started with: the signed scope covers the training controller and nothing else.

- The room closes with the flag on the operation-closed screen, and Techo cutting contact to carry on attacking Wareville with no signed scope behind him - the Day 20 setup.

## Analysis

The strongest idea in the room is that permission is a technical control, not paperwork. It decides which addresses are allowed to exist in a plan, which account is legitimate to use, which action counts as proof, and when the work is finished. Every one of those decisions was already made before the tester touched anything, and the tester's skill only decides how quickly the question gets answered.

The stop condition is the part I had not thought about properly. It is a pre-commitment made while nothing is at stake, because the moment access exists the temptation to look around is enormous and completely understandable. "Proof recorded and the service restored" is a finish line drawn in advance, which is the only time a finish line is honest.

The room also draws a hard line between building a path and guessing one. A guess picks a favourite tool and hunts for a target. A path starts from the goal, takes the smallest action that answers the current question, reads the evidence, and lets that evidence choose the next question. That is why the route in the room was not knowable at the start, and why it changes direction when the evidence points elsewhere.

Reversible and proportionate is the same instinct applied to impact. The question is never "what is the most impressive thing I can do with this access", it is "what is the smallest thing that answers the owner's question, and can I put it back myself". Pausing a heartbeat for under a minute passes both tests; deleting a configuration file fails both while proving exactly as much.

The finding template is where the discipline lands. The limitation line is the one that keeps a report honest, because it states what the test did not cover, which is also what stops a reader from over-reading the result. Without it, "an operator account could interrupt the controller" quietly becomes "the grid is compromised".

The closing beat is the sharpest: the record cannot say who blacked out the town, and the report must not pretend otherwise. Echo's account of Techo belongs in McSkidy's investigation, not in the council's finding, because a finding carries only what the evidence supports. Separating those two documents is the same skill as separating the two claims in the opening scene.

What the room deliberately does not do is the engagement administration around the test: no rules-of-engagement negotiation, no evidence handling, no remediation retest. It teaches the shape of the decision, which is the right scope for a single room.

## MITRE ATT&CK mapping

| Technique | What it covers here |
| --- | --- |
| T1595 Active Scanning | The step the room refuses when it declines to scan every Wareville service. A real assessment runs it only where the brief allows. |
| T1590 Gather Victim Network Information | The authorised version of this is reading the supplied diagram and portal, which is why it produces evidence without noise. |
| T1598 Phishing for Information | Refused here: asking a real employee for their password would pull an outsider into an assessment that never covered them. |
| T1078 Valid Accounts | The approved operator account. The same technique an intruder uses; what makes it a test is the permission behind it. |
| T1489 Service Stop | The interruption that proves availability impact, bounded to under a minute and reversed inside the same window. |

My mapping, not a table the room gives.

## Verdict

The assessment answered one question and stopped. An approved operator account could interrupt the training controller, the interruption was recorded, the service was restored, and nothing outside the signed scope was touched.

The paper did the work. Skill made the test fast, but the brief decided what counted as allowed, what counted as proof, and when the job was over - and it is also what lets Echo say, with a record behind him, that the blackout was not his.

Techo is the counter-example the room needs: the same team, the same abilities, no scope. Technical skill without permission is not a test, it is the offence the room opened with.

## Solution

Derived from the room text: the paste recorded "Correct" for each question but dropped the answer text, so every answer below except the flag is reconstructed from the lesson wording. The flag is the one he submitted, graded correct.
1. Which system is in scope for this assessment?
   - GRID-TRAIN-01 (derived)
2. In The Signed Brief, which two-word term tells the tester when to stop testing?
   - stop condition (derived)
3. Halfway through the test, Echo spots a likely way into WAREVILLE-GRID-PROD. Does the brief permit testing it? (yes/no)
   - no (derived)
4. Which step of the method turns the brief into one precise question?
   - Define the goal (derived)
5. What should decide the tester's next question?
   - The evidence (derived)
6. Which step of the method is reconnaissance?
   - Gather information (derived)
7. What do we call gathering information before active testing?
   - Reconnaissance (derived)
8. Which approved account reaches the training controller?
   - test-grid-operator (derived)
9. Which destination receives the three harmless test signals?
   - 10.10.24.19 (derived)
10. What was paused to prove the risk?
   - The simulated heartbeat (derived)
11. What must the tester do immediately after the interruption is recorded?
   - Restore the heartbeat (derived)
12. Once the heartbeat is restored and the proof is recorded, the test must end. In The Signed Brief in Task 1, what two-word term names the rule that tells you when to stop testing?
   - stop condition (derived)
13. Which part of a finding records what was directly observed?
   - Evidence (derived)
14. Which part of a finding records what the assessment did not test or prove?
   - Limitation (derived)
15. Under which scope label does Techo's production-grid card appear?
   - OUT OF SCOPE (derived)
16. Finish the operation on the Operation Board. What is the flag revealed on the operation-closed screen?
   - THM{SC0PE_1S_THE_L1NE}

Two questions ask for the same two-word term, so "stop condition" appears twice by design.

## What I learned

- Permission is the control that makes every other action legitimate. It is decided before the work starts, by the owner, in writing.

- A stop condition agreed in advance is the only one that holds, because it is set while nothing is at stake.

- Reconnaissance before active testing is what turns a guess into an evidence-backed route, and it keeps noise off systems nobody authorised.

- A path is built, not guessed: the smallest action answers the current question, and the evidence picks the next one.

- Proof should be reversible and proportionate. If I cannot undo it myself, it is not the right action to demonstrate risk with.

- A finding carries a limitation line, and that line is what stops a reader from turning a scoped result into a headline.

- Two claims can be true at once - the authorised test was clean, and somebody else caused the outage - and a report should carry only the one its evidence supports.

## Appendix: the assessment sequence

- The brief: owner, tester, goal, in scope, out of scope, permitted effect, stop condition.
- The method: confirm permission, define the goal, gather information, build and test a path, prove impact safely, restore, stop and report. Steps three and four loop.
- Decision 2, gather information: reviewed the supplied diagram and training portal; scanning Wareville and guessing passwords at the production grid were both refused.
- Decision 3, build the path: the supplied operator account, from the approved laptop.
- Decision 4, test the path: three harmless signals to the approved listener.
- Decision 5, prove impact: pause the simulated heartbeat for under 60 seconds, recorded at 08:14.
- Decision 6, restore and stop: heartbeat restored, nothing else explored.
- Decision 7, report: the five-part finding, with the production-grid claim rejected for lack of evidence.
- The closing card: WAREVILLE-GRID-PROD, OUT OF SCOPE, requested by Techo, no approval - blocked.
