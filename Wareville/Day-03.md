# Advent of Cyber 2026, Day 3: Gone Phishing 

**Category:** Phishing / social engineering
**Difficulty:** Easy
**Platform:** THM (Advent of Cyber 2026, Day 3, Gone Phishing)

---

## Alert

McSkidy woke up on December 1st and Wareville was empty. No cars, no neighbours, no lights. Her SOC hall showed one alert on every monitor: malicious traffic hitting the town's systems (TBFC, wareville.thm). The day before, every resident got a personalised email offering the whole of December off, fully paid. Everyone believed it and left town. McSkidy was the only one who did not act on it.

## Evidence

**The lure:** an email personalised to each resident: "In recognition of everything the team has achieved this year, Wareville is giving you the entire December off, fully paid!" No firewall was broken and no password cracked. The whole town acted on one message.

| Case | What happened |
|---|---|
| Google and Facebook, 2013 to 2015 | Wired over 120 million dollars to a man in Lithuania who registered a company in Latvia under the name of a real supplier. He reached the staff who paid invoices, not the security team. |
| US campaign staffer, March 2016 | Got a fake Google security alert. The help desk replied it was legitimate (meant to type "illegitimate"). The button was clicked, a password went into a lookalike login page, and the Gmail messages were later published. The link was a shortened bit.ly address, which a real Google alert would never use. |

**The five red flags from the room:**

| # | Red flag | Example |
|---|---|---|
| 1 | Display name vs real sender address | Name says TBFC HR, address is something else |
| 2 | Lookalike domain | wareviIle.thm (capital I), wareville-hr.thm, warevile.thm |
| 3 | Masked link | Button text hides the real destination |
| 4 | Urgency and pressure | Act now or lose the offer |
| 5 | Generic greeting | No name, no detail |

## Analysis

- Phishing is social engineering: it targets people, not machines, like a con artist in a maintenance uniform getting a door held open.
- The Wareville email pulled three levers: authority (claimed to be the employer), a tempting offer (paid December off) and urgency.
- AI removed the old giveaway of sameness. Thousands of unique personalised variants can be generated, so scale is no longer a clue.
- Phishing lifecycle: pick a target, craft the lure, send at scale, exploit the click, cash out.
- Spam filters and email checks catch a lot but not everything, so the reader is the last line of defence.
- Good grammar no longer proves an email is safe. Tone is not a verdict either: a real email can be scary and urgent, and a polished one can be fake. Judge the sender and the destination.
- Some phishing comes from a real address because the mailbox was stolen first, so an unexpected request still needs a second channel.
- Checking a link: hover on desktop, long-press on mobile to preview the true destination without clicking.
- Habit order: verify the source, verify the destination, verify the request. If anything fails, do not click, report it, and confirm through a second channel you already trust.

The practical was a simulated Wareville inbox of about 10 to 15 emails. Each one had to be judged phishing or legitimate. I had 2 lives, and a wrong call cost one.

## MITRE ATT&CK mapping

| Observation | Technique |
|---|---|
| Personalised lure sent by email | T1566 Phishing (initial access) |
| Lure contained a link | T1566.002 Spearphishing Link |
| Pretending to be the employer | T1656 Impersonation (assumption, not given by the room) |

## Verdict

**Cause: phishing, delivered as a personalised mass email using authority, a tempting offer and urgency.** The harm came from people trusting the message, not from a technical break-in.

Action taken: judged every email in the simulated inbox. All correct, both lives kept. In a real incident I would report the message, confirm through a second channel, check who received it and who clicked, reset credentials and review sign-ins for anyone who interacted, and block the sender and domain.

## Solution

Flag:
- Wareville inbox: THM{wareville_mcskidy_last_line_of_defense}

Room answers:
- Phishing is what general category of attack? social engineering
- Which persuasion lever does the time pressure create? urgency
- Phishing targets ______ rather than machines? people
- Which action previews a link's true destination without clicking on desktop? hover
- TBFC HR display name with a real address at wareviIle.thm (capital I): what kind of deceptive domain? lookalike domain
- Unexpected urgent request from your employer: confirm it through a separate, known-good route called? second channel

## What I learned

- Phishing attacks people. The lever is trust, not a software flaw.
- Authority, a tempting offer and urgency together are hard to resist, even for careful people.
- Check the sender address, then the domain, then the link, before judging the story.
- Real emails can look alarming and fake ones can look perfect, so mood and grammar are weak signals.
- Anything unexpected gets confirmed through a second channel, and suspicious mail gets reported, not just deleted.
