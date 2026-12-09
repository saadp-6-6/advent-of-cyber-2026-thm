# Advent of Cyber 2026, Day 6: hLLM Alone 

**Category:** AI / LLMs for security
**Difficulty:** Easy
**Platform:** THM (Advent of Cyber 2026, Day 6, hLLM Alone)

---

## Alert

McSkidy is sure a human did not write the phishing email that emptied Wareville. The personalisation was too precise and the volume too fast. She wants to understand the machine behind it, a large language model (LLM), and then use one herself for analysis and research.

## Evidence

**How an LLM generates text**
- Like phone autocomplete at a huge scale: trained on billions of sentences, it learns which words tend to follow which.
- It does not think or understand. It predicts.
- Next-token prediction: a token is roughly a word (short common words may share a token, long words may split). The model reads everything so far, picks the single most probable next token, adds it, reads again, and repeats until the text is done. One token at a time.
- Transformer: the architecture under modern chatbots. It reads the whole input at once and relates every word to every other word, which keeps a long email coherent (name, role, manager consistent).
- Hallucination: because the model predicts probable text instead of looking up facts, it can produce a fake phone number, a policy that was never written, or a statistic from nowhere. It is a side effect of how the technology works. Fluent and confident does not mean accurate.

**ELF (Everyday Language Friend):** asked for a short out-of-office message, then "How does next-token prediction work?". ELF ends its explanation with a specific phrase.

**AIDE (AI Investigation and Detection Engine):** McSkidy's SOC assistant.

Phishing email analysed:

| Field | Value |
|---|---|
| From | townhall@warevile.thm (note the missing "l") |
| To | sarah@wareville.thm |
| Subject | You've Earned It: A Fully Paid December Off! |
| Link | https://tbfc-holiday-2026.thm/confirm |
| Pressure | click before this Friday, free gift, paid month off |

Prompt used: "I will send you an email. Analyse whether it is phishing and explain why." Then pasted the whole email.

AIDE verdict: phishing. Sender domain "warevile.thm" imitates "wareville.thm" (typosquatting), urgency and a reward push a quick click, and the link goes to an unfamiliar domain. Advice: do not click, go to the official site or call HR on a known number.

**Security research with AIDE (multi-stage prompting):**
1. What is Wareville Harbour? Booking website, cargo tracking database, old lighthouse sensor (DHT-058M).
2. What services are most critical to protect? Lighthouse sensor first, then cargo tracking, booking site last.
3. How can attackers exploit each of these? Misconfigure the sensor, steal or redirect cargo data, abuse the staff login page.
4. How should one secure the lighthouse sensor? AIDE asked which model (DHT-058M) and whether a programmer console PQ-08 was available, then gave the steps: connect the sensor to the console, run "config security", set the values, enable a password.

## Analysis

- LLMs make personalised phishing cheap: feed in name, role and manager, get a convincing email per person in seconds.
- The same technology helps defenders: fast email triage, summaries, research on an unfamiliar area.
- Multi-stage prompting (understand the system, then what matters, then how it breaks, then how to fix it) gives better answers than jumping to the last question, and helps you spot hallucinations.
- Do not trust AI blindly on a topic you do not know.
- LLMs get current or internal knowledge from web search or from connected apps (Drive, Gmail, Teams), shown as Apps/Plugins in ChatGPT and Connectors in Claude.
- In the AIDE chat the agent asked follow-up questions before giving the config steps, and one of the lines it gave was a flag. In a real setup, a value like that inside instructions would be a red flag.

## MITRE ATT&CK mapping

| Observation | Technique |
|---|---|
| Phishing email with a link | T1566.002 Phishing: Spearphishing Link (assumption) |
| Lookalike sender domain | T1583.001 Acquire Infrastructure: Domains (assumption) |
| LLM-generated personalised text | T1588.007 Obtain Capabilities: Artificial Intelligence (assumption, if present in your ATT&CK version) |

## Verdict

**Cause: an LLM-written, personalised, typosquatted phishing campaign.** The mechanism is next-token prediction, which is why it sounded real and why it scaled.

Action taken: asked ELF a simple question, analysed the phishing email with AIDE, then researched the harbour step by step down to securing the lighthouse sensor. As a defender I would: check sender domains character by character, never click links in unexpected mail, verify offers through a known channel, and treat LLM output as a draft to verify.

## Solution

Room answers:
- What does an LLM predict at each step to generate its output? next-token
- What do we call it when an LLM produces something that sounds correct but is actually wrong? hallucination
- Ask ELF "How does next-token prediction work?". ELF ends with a specific phrase. What is it? one token at a time
- What suspicious URL did AIDE highlight in the email? https://tbfc-holiday-2026.thm/confirm
- What attack made the sender look trusted? Typosquatting
- What flag did you get after learning how to secure the lighthouse sensor? THM{lighthouse_secured!}
- Last question (AI Security learning path): no answer needed

How I did it: switched to ELF and ran the two prompts, opened AIDE, sent the analysis prompt, pasted the email, then asked the three harbour questions, followed up on securing the sensor, answered AIDE's two questions (model DHT-058M: yes, console PQ-08: yes) and got the flag.

## What I learned

- An LLM predicts the next token, one at a time. It does not understand.
- Hallucination is built in, so verify anything important.
- Typosquatting: always read the sender domain closely.
- Ask in stages: understand first, then dig into risks and fixes.
- LLMs speed up email triage and research, but they need a human who knows enough to check them.
