# Advent of Cyber 2026, Day 2: Password Security 

**Category:** Password security / OSINT / MFA
**Difficulty:** Easy
**Platform:** THM (Advent of Cyber 2026, Day 2, PassSec game by Elf Robin)

---

## Alert

McSkidy's SOC dashboard lit up: unauthorised access confirmed on SleighTrack, the gift-tracking system. Several elf accounts were taken over and shipment routes for three regions were changed. Every compromised account had a terrible password (snowflake123, santa, wareville1). The task: understand why those passwords failed and what makes one strong.

## Evidence

**Story 1, The Break-In:** 20 passwords shown, each to be rated easy or hard to crack.

**Story 2, The Stalker's Notebook:** three public profiles, 5 attempts per account.

| Elf | Clues in posts | Password |
|---|---|---|
| Jake T. (@jaket) | Car named Bessie, "Class of 2015" | bessie2015 |
| Priya K. (@priya.k) | Cat named Milo, "7 years married, 2019" | milo2019 |
| Tom R. (@tomr) | Own name on profile, state champs 2011 | tom2011 |

**Story 3, The Spare Key:** leaked from a breached pizza site: sam.rivera@example.com : Sunshine2015 (Elf Sam).

| Service | Result |
|---|---|
| Email | Logged in (reused password) |
| Snapgram | Logged in (reused password) |
| Bank app | Failed (different password) |
| ShopMart | Failed (different password) |
| CloudDrive (hidden 5th) | Password worked, blocked by 6-digit MFA code |

## Analysis

- **Story 1:** easy passwords are short, use common words or names, and follow predictable patterns. Hard ones are long and unpredictable.
- **Story 2:** all three followed name + year. Jake and Priya were direct clues from two posts. Tom was harder: his own name plus the one year in his posts. Public posts hand attackers the ingredients.
- **Story 3:** this is credential stuffing, taking one leaked login and trying it everywhere. Email falling is the worst result, since it can reset the other accounts. The bank and shop survived by luck, not protection.
  - CloudDrive accepted the password but the code went to Sam's own phone, so the stolen password alone was not enough.

## MITRE ATT&CK mapping

| Observation | Technique |
|---|---|
| Guessing passwords from public posts | T1589.001 Gather Victim Identity Information: Credentials (assumption) / T1110.001 Password Guessing |
| Leaked login tried on other sites | T1110.004 Credential Stuffing |
| Reused password worked on email and social | T1078 Valid Accounts |
| CloudDrive blocked by MFA | Mitigation M1032 Multi-factor Authentication |

## Verdict

**Cause: weak, guessable and reused passwords.** One breach at a pizza site led to email and social accounts. MFA was the only control that held.

Action taken: created a new unique master password and changed the breached sites' passwords. In a real incident I would also force resets for exposed accounts, block known-breached passwords, require MFA on email, admin and cloud accounts, and alert on many failed logins across accounts from one source.

## Solution

Flags:
- Story 1, The Break-In: THM{Ch3ckl1st_B34ts_H4ck3rs}
- Story 2, The Stalker's Notebook: THM{Y0ur_P0st5_4r3_Clu35}
- Story 3, The Spare Key: THM{MFA_St0ps_Br34ch3s}

Room answers: bessie2015, milo2019, tom2011, credential stuffing (2 of 4 sites, plus CloudDrive stopped by MFA).

## What I learned

- Name + year is the classic weak password, and social posts give both away.
- Reusing one password means one small breach opens everything. Your email is the key to the rest.
- MFA matters because the code goes to the real owner's device. Use unique passwords, a password manager and MFA everywhere.
