# Advent of Cyber 2026, Day 9: Next Door Neighbour
**Category:** Web security / broken access control (IDOR)
**Difficulty:** Easy
**Platform:** THM (Advent of Cyber 2026, Day 9, Next Door Neighbour)

---

## Alert

The GET Bandits have been working through the Wareville Gazette's site endpoint by endpoint, and McSkidy's worry is the subscriber portal. Thousands of residents have accounts there with names, addresses and payment details. She still has her own subscriber login, so she signs in as herself and tries the first thing the bandits would have tried.

## Evidence

**Her own account first**
- Signed in with McSkidy's subscriber details: mcskidy:h0meAl0ne2026
- The account page shows her name, subscription, address and the notes the Gazette keeps on her account. All of it normal, all of it hers.

**The address bar**
- The page address ends with: http://MACHINE_IP/account.php?user_id=54
- Everything before the ? picks the page. Everything after it tells that page what to show, as name=value pairs called parameters. Here the name is user_id and the value is 54, which is McSkidy's slot number.
- The page is not showing her account because she signed in as herself. It is showing it because the address says 54.

**Changing one number**
- Typing a different number in place of 54 and pressing enter loaded somebody else's account page: their name, address and private account notes.
- No tools, no payload, nothing that would look unusual in a log.

**How far it goes**
- Every subscriber sits behind one of these numbers, and they can be walked one at a time. Accounts are created in order, so the low numbers are the oldest, usually the people who set the site up.
- user_id=1 belonged to the Gazette's own head of security. Their account notes held the flag and something they had written about what is happening in Wareville.
- Flag: THM{n3v3r_ch3ck3d_th3_t1ck3t}

**Theory: IDOR**
Insecure Direct Object Reference. Sites keep data in numbered slots and often put the number straight into the address so the page knows what to fetch. It becomes an IDOR when the site fetches whatever number is asked for without checking that it belongs to the person asking.

**Theory: enumeration**
Trying every number in turn. A person can do a few by hand; an attacker writes a short script that requests every number from 1 upwards and saves the responses. A site with fifty thousand subscribers can be emptied in a couple of minutes, which is how real breaches of millions of customer records have happened.

**Theory: authentication vs authorisation**
Two different checks, answering two different questions. Authentication asks "who are you?" and is answered by logging in. Authorisation asks "are you allowed to have this specific thing?" and the site has to answer that itself, every time. The Gazette portal does the first and skips the second.

**Why disguising the number does not fix it**
- Base64 first attempt: user_id=NTQ= instead of user_id=54. NTQ= is just 54 written in Base64. It is a disguise, not a lock, and decodes instantly with base64 -d or CyberChef. The attacker decodes it, adds one, re-encodes and carries on.
- Random identifiers are better: there is no next number to guess. This genuinely helps and is worth doing, but it is still not a fix. If an identifier leaks another way, from a shared link or a forwarded email, the site hands over that account just as happily. Guessing got harder; asking did not.
- The only real fix is the site checking, every single time, that the account being requested belongs to the person requesting it, and doing that check on the server, because anything the browser is trusted to enforce can be ignored.

## Analysis

- The missing check was there in the first request too. Account 54 was handed over without confirming it was hers; it just happened to be. Nothing gave the flaw away until she asked for something that was not hers.
- Authentication was done properly. The failure is authorisation, and it is per request, not per session.
- The attack is silent. Ordinary GET requests, no malformed input, nothing a signature would catch. What stands out is the pattern: one session walking sequential identifiers.
- Scale is the real damage. Reading one extra account is a bug; enumerating every number turns it into a full breach of the subscriber base.
- The two tempting fixes both treat the symptom. Obfuscation buys seconds. Random identifiers raise the cost of guessing but leave the door open to anyone who is handed a valid identifier.

## MITRE ATT&CK mapping

| Observation | Technique |
|---|---|
| Changing the user_id parameter to reach another account | T1190 Exploit Public-Facing Application, closest fit (assumption) |
| Walking identifiers upward to harvest accounts | T1087 Account Discovery, closest fit (assumption) |
| Signing in with a legitimate subscriber account first | T1078 Valid Accounts (assumption) |
| Reading other subscribers' personal and payment details | T1213 Data from Information Repositories, closest fit (assumption) |

## Verdict

**Cause: broken access control, specifically a missing object-level authorisation check (IDOR).** The portal confirmed who was logged in and then trusted a number in the address bar to decide whose data to return.

Action taken: signed in as McSkidy, read the address bar, changed the identifier one number at a time, walked down to the oldest account and read the head of security's notes. As a defender I would: check ownership server-side on every request, deny by default and allow explicitly, reference records through the session's own identity rather than a client-supplied identifier, return a generic not-found instead of someone else's data, rate-limit and alert on one session walking sequential identifiers, and test for this in code review and in pen tests.

## Solution

Room answers:
- What is the name of the parameter in the address bar that decides which account is displayed? user_id
- What flag is stored in the head of security's account notes? THM{n3v3r_ch3ck3d_th3_t1ck3t}
- Last task (IDOR room): no answer needed

How I did it: logged in as McSkidy, looked at the address bar instead of the page, spotted user_id=54, changed the number and watched a different account load, then tried a few more and worked down to user_id=1 to read the head of security's notes.

## What I learned

- The address bar is input. Anything in it can be changed, so the server can never trust it.
- Logging in proves who you are. It says nothing about what you are allowed to see, and that second check has to happen on every request.
- Hiding a number is not a control. Base64 is reversible in seconds, and random identifiers only make guessing harder, not asking.
- IDOR is one of the quietest bugs there is: normal requests, normal responses, no exploit code.
- Defence: server-side ownership checks, deny by default, and logging that notices one session walking through identifiers.
