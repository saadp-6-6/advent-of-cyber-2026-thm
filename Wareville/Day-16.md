# Advent of Cyber 2026 - Day 16: Footprints in the snow

## The alert

Wareville again, and this time the GET Bandits found something nobody was watching: a forgotten server still attached to the town network, with its remote login service reachable by anyone who could get to it.

The SOC saw the noise first. Hundreds of failed login attempts from one unknown machine in a short burst, the signature of a script rather than a person. Before anyone could block the address, one of those attempts stopped being a failure.

There is no exploit to analyse here. The service did exactly what it was built to do; the password on one account was guessable. The only evidence of how it happened is the server's own authentication log, which records every attempt: which account it was against, where it came from, and whether it worked.

The room builds up to that log: what SSH is and how it proves identity, why password authentication is the weak link, how automated guessing works at scale, and how to read a few thousand log lines as a timeline instead of noise.

## Evidence

- SSH gives an administrator a shell on a machine over the network. The client names an account and a host, the server asks for proof of identity, and a successful exchange opens an interactive session as good as standing at the console.

- That proof step is authentication. Password authentication proves you know a secret. Key authentication proves you hold a private key whose public half the server already has. Passwords are easy to deploy and guessable; keys cannot realistically be guessed, but the private key becomes the identity and has to be protected like one.

- A brute-force attack needs three things: a reachable service, a username, and a list of candidate passwords. Guessing by hand dies at the second attempt, so attackers automate: one tool, one username, one wordlist, thousands of tries, and a report of whichever pair worked.

- Hydra is the usual login cracker for this, and it speaks SSH as one of many services. The shape of the command is -l for a single username, -P for a password file, then ssh:// and the target. Its output names the host, the login and the password on the line that reports a valid login.

- It succeeds for boring reasons: short or common passwords, a password reused from some other breach, a username guessed from the organisation's naming convention, and automation to try all of it faster than a human can think.

- On Linux, SSH events are written to /var/log/auth.log. Each line carries a timestamp, the host, the process and its PID, then the event: "Failed password for <user> from <address> port <n> ssh2" for a rejected guess against a real account, "invalid user <name>" for a guess against an account that does not exist, and "Accepted password for <user>" for a login that worked.

- The pattern is what matters, not one line. A single failure is a typo. Hundreds from one address in seconds, cycling through usernames and ending in an Accepted line, is a machine that found the door open.

- grep turns the file into an answer: grep "Failed password" for the burst, grep "Accepted password" for the moment it worked, and a count per address or per username when you want the shape of the attack rather than the detail. The room works on auth.log.1, the rotated previous file, because the start of the attack had already rolled out of the live log.

## Analysis

The log's grammar gives away more than the attack. "Failed password for" means the account exists and the password was wrong; "invalid user" means there was nothing there to guess. Read together they hand you the list of accounts that really exist on the box, which is exactly the list an attacker was trying to build. The targeted usernames and the one that exists differ for that reason: the wordlist was a map of the organisation, and every wrong guess printed a line saying which name was not on it.

The pivot is the Accepted line after a wall of failures. Everything before it is noise, everything after it is post-compromise. The timestamp on that line is the moment the guess became a credential, and the account it names is the one to treat as burned: disable it, rotate the password and every key on it, and find out what it touched.

Password authentication is the root cause, not the SSH service. The service was not vulnerable; the account was guessable. Key-only authentication, or a second factor in front of password logins, removes this entire class of attack, which is why "turn password authentication off" is the first line of every hardening guide written about SSH.

The log is detective, never preventive. It cannot stop a guess. What it can do is tell the whole story afterwards, in order: whether this was an attack, from where, against which accounts, whether it worked, and when. That is enough to act on, and it exists by default on most Linux hosts, which is why it is the first thing an analyst opens.

The limits are worth stating. Verbosity decides what got written, the timestamps are only as good as the host clock, a source address can be a proxy, a VPN or a NAT gateway rather than the attacker, and a successful login proves access but says nothing about what happened inside the shell. That part needs command history, process accounting, file integrity and the rest of the host evidence.

## MITRE ATT&CK mapping

| Technique | What it covers here |
| --- | --- |
| T1110.001 Brute Force: Password Guessing | An automated tool trying a wordlist against one account over SSH. |
| T1110.003 Brute Force: Password Spraying | The sibling technique: a few common passwords across many usernames. It reads differently in the log (many invalid users, few tries each) and one rule has to catch both. Not what happened here. |
| T1078 Valid Accounts | The accepted login: a real account opened with a guessed password, not an exploit. |
| T1021.004 Remote Services: SSH | The remote shell the successful login handed the attacker. |

My mapping, not a table the room gives.

## Verdict

Nothing was broken. An exposed SSH service, a guessable password and a wordlist were enough, and the service that was supposed to keep people out let the right password in exactly as designed.

The log answers the incident in order and completely enough to act on: it was an attack, it came from one address, it tried a handful of plausible usernames, it succeeded on the one that exists, and it succeeded at a recordable second.

For the town the fix is unglamorous: key-only authentication, no password reuse, a delay and a temporary block after repeated failures, remote administration kept off the open internet or restricted by source, and an alert on a burst of failures or on any accepted login from an address that account has never used.

## Solution

Answers as you gave them. There is no flag question in this room.

1. What UID number do you see after running the id command on the compromised host?
   - 1002
2. Which tool do attackers regularly use for brute-force attacks?
   - hydra
3. Based on the logs, was the server actually under a brute-force attack?
   - Yes
4. What IP address was used for the attack?
   - 192.168.130.54
5. Which usernames were targeted during the attack? (alphabetical order)
   - it-admin, it-backup, it-support
6. Which of those targeted accounts actually exists on the system?
   - it-support
7. At what date and time was that account's password first cracked?
   - 2026-07-28 10:27:29

## What I learned

- The gap between "Failed password" and "invalid user" is free account enumeration. A log that tells a defender which usernames are real tells an attacker the same thing, one guess at a time.

- One Accepted line after a burst of failures is the whole incident. Find it first, then work backwards from it rather than reading the file from the top.

- Password authentication is the vulnerability, not the protocol. Turning it off is a single change that deletes this attack from the list of things that can happen.

- Logs are evidence, not protection. Rotation and retention decide whether the beginning of an attack is still on disk when someone finally looks, and shipping logs off the host is what keeps them out of an intruder's reach.

- I want the detection written next: a rule on N failures from one source in M minutes, a rule on an accepted login from an address the account has never used, and a note on the spray-shaped variant so the rule covers the behaviour rather than this one example of it.

## Appendix: the commands used

- `ssh analyst@MACHINE_IP`
- `id`
- `cat /var/log/auth.log`
- `grep "Failed password" /var/log/auth.log.1`
- `grep "Accepted password" /var/log/auth.log.1`

Your route through the investigation: open auth.log.1, pull the failed attempts and the accepted ones with grep, take the source address and the usernames out of the failures, then read the accepted line for the account that actually exists and note its timestamp.
