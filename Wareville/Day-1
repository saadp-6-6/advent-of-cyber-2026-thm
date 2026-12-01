# Advent of Cyber 2026, Day 1: Who stayed back in Wareville?

**Category:** Forensics / Windows account auditing
**Difficulty:** Easy
**Platform:** THM (Advent of Cyber 2026, Day 1)

---

## Alert

Everyone in Wareville left for the holidays except McSkidy, who is the only one left in the SOC. User and admin accounts are still active on her workstation (MCSKIDY-PC). The question: did a townsperson stay back, or is someone using the empty town to get into the systems?

## Evidence

**1. Administrators group (Local Users and Groups)**
Members: Administrator, betti_user, McSkidy_Admin, vihari.

**2. Account creations (Event Viewer, Security log, Event ID 4720)**

| Time | Created by | New account |
|---|---|---|
| 18/11/2026 11:20:14 | vihari | holly |
| 29/11/2026 23:47:36 | Administrator | betti_user |
| 30/11/2026 10:05:22 | vihari | buzz |

**3. Logons between 30/11/2026 18:00 and 01/12/2026 08:00 (Event ID 4624)**
12 events after filtering. Three matter:

| Time | Account | Logon type |
|---|---|---|
| 30/11/2026 22:15:31 | vihari | 10 (Remote) |
| 01/12/2026 02:00:03 | svc_backup | 5 (Service) |
| 01/12/2026 03:12:47 | betti_user | 10 (Remote) |

**4. Context from the workstation**
- Mail from TBFC HR: Employee of the Month is Vihari, IT Lead, who will log in remotely over the holidays to keep an eye on the systems.
- Notice board: welcome to new intern Buzz (first week). Backups run every night at 2am and the workstation should stay on (IT). The built-in Administrator account is for emergencies only and nobody should use it (Vihari). Holly is off until 2 Jan.

## Analysis

- **vihari:** the remote logon at 22:15 matches the HR mail about working remotely. She created buzz, which matches the intern notice, and holly on 18/11. Expected.
- **svc_backup:** a service logon (type 5) at 02:00:03 matches the nightly 2am backup. Expected.
- **buzz and holly:** both created by vihari and both explained by the notice board. Neither is in the Administrators group.
- **betti_user:** this is the one that does not fit.
  - It was created by the built-in Administrator account on 29/11 at 23:47, and the notice says nobody should use that account.
  - Nothing in the mail or on the notice board mentions a Betti.
  - It has admin rights.
  - It logged in remotely (type 10) at 03:12 on 01/12, in the middle of the night and separate from Vihari's logon.

## MITRE ATT&CK mapping

| Observation | Technique |
|---|---|
| betti_user created by the Administrator account | T1136.001 Create Account: Local Account |
| Built-in Administrator used to do it | T1078.001 Valid Accounts: Default Accounts |
| betti_user logon type 10 at 03:12 | T1021.001 Remote Services: Remote Desktop Protocol |
| betti_user in Administrators | T1078.003 Valid Accounts: Local Accounts |

## Verdict

**Suspicious, escalate: betti_user.** A new local admin account, made through an account meant for emergencies only, with no business reason found and a remote logon at 3am. Everyone else is accounted for. McSkidy is not alone.

Action taken: I disabled betti_user. I did not delete it, so it stays as evidence. In a real incident I would also check what the Administrator session did around 23:47 on 29/11, look at what betti_user did after 03:12, and ask Vihari whether she knows about the account.

## Solution

Flag: THM{b3tt1_d4ngs_l0ck3d_0ut}

Room answers: Administrators, Event Viewer, 4624, Vihari (Employee of the Month), Buzz (new intern).

## What I learned

- Event ID 4720 shows who created an account and 4624 shows successful logons. The logon type tells you how they got in: 10 is remote, 5 is a service.
- An account on its own is not suspicious. It becomes suspicious when the who, when and how do not match anything the business said (HR mail, notice board).
