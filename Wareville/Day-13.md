# Advent of Cyber 2026, Day 13: Neighbourhood Watch 

**Category:** Blue team / SOC fundamentals, SIEM log collection and alert triage
**Platform:** THM, Advent of Cyber 2026, Day 13, Neighbourhood Watch

---

## Alert

The lights flicker, then Wareville goes dark. McSkidy's Security Operations Centre stays online on its backup generator. On her screens the bank, the hospital and the school have all stopped reporting, and the Grid Training Centre shows a single alert. She cannot walk to every computer in town, and she does not need to: every device, application and security tool keeps a record of what it does, and the SOC brings those records to one desk.

The job was to understand what a SOC does, how a SIEM collects logs and turns them into alerts, and then work one alert the way a first-line analyst does, from the first look to the hand-off.

## Evidence

**Every record has two ends**
- The source is where the activity started, the destination is where it was going.
- First record in Wareville Watch: 08:02, source SCHOOL-LAPTOP-03, destination school.wareville.local, action Allowed.
- In a sentence: at 08:02 the school laptop connected to the school website and the connection was allowed. The Action field is the decision of whatever sat in the connection's path, here a firewall checking the connection against its rules. A rule that stopped it would read Blocked.
- Knowing what normal looks like is what makes an odd record stand out later.

**Event and log**
- An event is a single thing that happened: a login, a file being opened, a connection being made.
- A log is a stored record of one or more events.
- Scattered across hundreds of devices there are far more of these than anyone could read by hand. That is the problem a SIEM is built to solve.

**Host and network sources**
- Host sources are the devices themselves, the laptops, workstations and servers. SCHOOL-LAPTOP-03 recording a sign-in, or BANK-SERVER-01 recording a file access.
- Network sources sit between devices and watch the traffic that passes: firewalls, proxies and DNS servers. TOWN-DNS-01 recording which addresses were looked up.
- Host logs say what happened on a machine, network logs say what travelled between machines.

**Collection, then detection**
- A small agent or forwarder on each device sends its logs to one central platform, the SIEM, a Security Information and Event Management system.
- The SIEM lines the records up in one common format and stores them together so they can be compared. That gathering step is log collection, or ingestion.
- It then correlates the records and runs detection rules across them: a sensitive system being accessed, sign-ins failing over and over, a device reaching a destination it should not. When a rule matches, the SIEM raises an alert.
- An alert is a signal that a rule has flagged activity for a person to check. An incident is a security problem that has been confirmed and needs handling.
- The order matters. Activity happens as events, a rule can promote selected events into an alert, and only investigation turns an alert into a confirmed incident. An alert is always a question, not a verdict.

**Alert 1: generator controller accessed, 08:05**
- Source MCSKIDY-SOC, destination HOUSE-GENERATOR, alert text "Generator controller accessed".
- The title sounds alarming. What settles it is context: the maintenance schedule shows a daily generator status check at 08:05, and the time, the source and the destination all match the planned check.
- So the event is real and the rule was right to flag it, but the activity is expected. McSkidy closes the alert and records why she closed it. Closing an alert with a stated reason is a result in its own right.

**Alert 2: grid controller heartbeat lost, 08:15, asset GRID-TRAIN-01**
- A heartbeat is a small regular message telling a monitoring system the device is still online. A missing heartbeat explains why the alert fired, not what happened to the controller.
- Timeline, earliest to latest:

| Time | Source | Destination | Result |
|---|---|---|---|
| 08:11 | GRID-TRAIN-01 | updates.wareville.local | Allowed |
| 08:12 | TBFC-LAPTOP-07 | GRID-TRAIN-01 | Test account sign-in |
| 08:13 | GRID-TRAIN-01 | 10.10.24.19 | Allowed, three connections |
| 08:14 | GRID-TRAIN-01 | soc.wareville.local | Controller stopped sending its heartbeat |

- Approved destinations for the grid controller: updates.wareville.local and soc.wareville.local.
- 08:11 is routine: the destination is on the approved list.
- 08:12 is a test account. Test accounts are for administrators running checks and rehearsals, not day-to-day work, so a sign-in around planned maintenance is expected. It is context that tells us where to look. It does not show an unapproved action and it does not tell us who was at the laptop.
- 08:13 went to 10.10.24.19, a bare IP address that is not on the approved list. A name stands for an address, but nothing in the timeline ties that address to either approved name, so it is treated as an unapproved destination.
- Three connections to the unapproved destination, then the heartbeat stops one minute later at 08:14. That sequence is what needs attention.

**Decision and hand-off**
- Closing the alert would throw away a real lead. Declaring a confirmed attack would claim more than the records show, because they show unusual activity but not who caused it or why. The measured call is to escalate for investigation.
- The hand-off keeps observation and conclusion apart. It records the affected asset, GRID-TRAIN-01, the useful observation, that it contacted an unapproved destination three times before its heartbeat stopped, and the next action, escalate for further investigation.
- It does not claim this activity caused the blackout, because that is not established here.

## Analysis

- The alert title is not evidence. "Generator controller accessed" is a sentence that could describe the most routine event of the night, and it did. The schedule, not the title, decided it.
- Each stage of the ladder is narrower than the one before, and something has to justify the step up. A rule turned an event into an alert. An analyst turned that alert into a closed case with a reason, or into an escalation. Nothing in the room justified calling either alert an incident.
- A bare IP address on a destination is the giveaway in the second alert. An approved list written in names and a connection recorded as an address only match when something resolves one to the other, and nothing here did.
- The test-account sign-in is the row that looks like the answer and is not. It is worth noting, it points at a laptop, and it proves neither an unapproved action nor who was sitting there.
- What is still unknown is the whole of the conclusion: who made the connection, how they reached the controller, what crossed it, and whether anything else was touched. Until those are answered this is a strong lead.
- Naming an attacker we cannot prove is worse than saying nothing, because it sends the next analyst chasing the wrong thing and that is hard to undo.
- The value of the shift is the narrowing: thousands of collected records in, one alert escalated out, with the reasoning written down so the next person does not repeat it.

## MITRE ATT&CK mapping

ATT&CK describes attacker behaviour and this room is the defensive side, so these are the closest fits for the observations, not claims about what happened.

| Observation | Technique |
|---|---|
| A grid controller repeatedly reaching an unapproved external address | T1071 Application Layer Protocol, closest fit (assumption) |
| A sign-in using an administrative test account | T1078 Valid Accounts (assumption) |
| Monitoring heartbeat stopping right after the outbound connections | T1489 Service Stop or T1562 Impair Defenses, closest fit (assumption) |

The defensive half of the mapping is the detection, not the technique: a rule on a lost heartbeat, plus the correlation an analyst did by hand across sources. That is the part worth building on with Sigma rules and real SIEM queries.

## Verdict

**Cause: unresolved. A grid controller contacted an unapproved destination three times and then stopped sending its heartbeat. Escalated as a lead, not confirmed as an incident.**

What I did: read the first record to learn what normal looks like, worked the generator alert against the maintenance schedule and closed it with a stated reason, then built the timeline for the grid controller, compared every destination with the approved list, pinned the repeated unapproved connection and the lost heartbeat, escalated, and wrote a hand-off that states only what the records show.

As a defender I would: keep the approved-destination lists in the same form the records use, so names and addresses cannot drift apart; keep maintenance schedules where the analyst's context can reach them, so an expected alert can be closed with a reason in seconds; alert on a device contacting a destination outside its baseline, not only on the heartbeat; treat a test-account sign-in as a lead to correlate rather than a finding; record the close reason on every closed alert; and write hand-offs that separate observation from conclusion, so the next analyst starts where the last one stopped.

## Solution

Room answers. The paste dropped the answer text after each question, so these are derived from the room text, except the flag, which came in the follow-up message.

- Which device started the normal connection? SCHOOL-LAPTOP-03
- Where was the connection going? school.wareville.local
- What is the platform that collects logs from across the network and applies detection rules to them? SIEM (Security Information and Event Management)
- Logs that come from a device itself, such as a laptop or server, are which kind of log source? Host
- What does a SIEM apply to the collected logs to decide what needs a person's attention? Detection rules
- What do we call a stored record of one or more events? A log
- Before any detection rule matches it, what do we call the single generator controller access at 08:05? An event
- Which context showed that the generator alert was expected? The maintenance schedule
- Does an alert alone confirm that an incident has happened? No
- Which destination was not approved for GRID-TRAIN-01? 10.10.24.19
- What happened immediately after the repeated connections? The controller stopped sending its heartbeat
- What should McSkidy do with the alert? Escalate for investigation
- At this point, is the grid activity a confirmed incident, or still a lead to investigate? Still a lead to investigate
- Should the hand-off name who caused the activity? No
- What is the flag revealed on the case-closed screen? THM{EV1DENCE_B4_CL41MS}

How the patrol ran: open Wareville Watch, read the 08:02 record, answer the two source and destination questions, then move to the SIEM. Work the generator alert against the maintenance schedule and mark it expected activity. Open the grid alert, pin the three connections to the unapproved address and the heartbeat stopping at 08:14, escalate, assemble the hand-off with the asset, the observation and the next action, and submit it. The case-closed screen shows the flag.

## What I learned

- An alert is a question. The rule that raised it was working correctly in both cases, and one of them was routine.
- Context is the cheapest control an analyst has. A maintenance schedule turned a frightening title into a closed alert in one look.
- The event, log, alert, incident ladder is a discipline about evidence: nothing moves up a step without something that justifies it.
- Destination allowlists only work if the records and the list speak the same language. A name on the list and an address in the log is a gap an attacker can live in.
- Rows that look like the answer, such as an administrative test account signing in at the right moment, are context until they prove something.
- A hand-off that names an attacker it cannot prove is worse than one that names nothing, because the next analyst inherits the wrong lead.
- Next: write this triage as a detection idea, a Sigma rule on an outbound connection outside a device's baseline, and run it against a real SIEM sample.
