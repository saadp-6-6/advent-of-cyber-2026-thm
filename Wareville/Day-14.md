# Advent of Cyber 2026 - Day 14: The digital pickpocket

## The alert

It is Blackout week in Wareville. The GET Bandits, Echo and Techo, have cut the town's power, and McSkidy is working by the glow of a backup generator through the tools they left behind.

On one recovered machine she finds something small and unremarkable: a tiny program that had been sitting quietly in the background, doing nothing you could see or hear. It had been lifting the saved passwords out of people's web browsers, one machine at a time, all across town. That is how the Bandits walked into every computer in Wareville as if they owned it.

The room is awareness, not code analysis: recognise what the program is, see how it reads browser-saved passwords, and learn the habits that shut it down.

## Evidence

- Malware is software built to work against you. The successful kind stays hidden and keeps the machine working normally, so there is nothing to notice.

- The family, by behaviour: a virus hides inside a file and spreads when you run it; a worm spreads across a network by itself; a Trojan pretends to be something safe so you open it; ransomware locks your files and demands payment; spyware or an info stealer quietly watches and steals your data; adware buries you in ads and tracks what you do.

- The recovered program is the fifth kind, an info stealer: the digital pickpocket.

- How it arrives: "free" or cracked versions of paid software, fake download sites, paid ads and search results posing as download links, and email attachments or links. Every route ends the same way, with the user running something.

- Why browser-saved passwords are a jackpot: the saved passwords are encrypted, but the key that unscrambles them sits on the same computer, because the browser needs it to fill them in. A program running as you can ask for that key the same way the browser does and read every saved password in a fraction of a second. No cracking, no guessing.

- The three habits: a password manager instead of the browser, MFA or two-step verification, and careful downloads from the maker's own site or an official app store. Once the passwords are in the manager, clear the ones saved in the browser.

- The room is honest about the limits. Malware already running as you can catch a master password as it is typed, and a stolen logged-in session can sometimes get past a second factor. That is why the habits are combined rather than trusted one at a time.

- The practice tool is a safe stand-in on an isolated machine, loaded with made-up logins. It printed the practice logins in plain text in seconds. Pointed at a resident's password manager vault instead of the browser, it got nothing: the vault was locked behind a master password that lives only in her head, not on the machine.

## Analysis

The weakness is a trust boundary, not the strength of the encryption. The browser's password store is encrypted, but the key has to be usable by any process running as the same user, because autofill has to work without asking anyone. Encryption there protects against another account, or against a stolen disk. It does not protect against code running as you.

That changes what the fix has to be. The goal is not a stronger cipher, it is moving the secret behind something an attacker cannot read silently: a master password a person types, and a second factor on the account. That is the difference between a file grab and a keylogger, and between a stolen password and a stolen account.

A password manager is still a local program, so it does not remove the risk of malware running as you. It removes the silent bulk grab that emptied every browser in Wareville. The room says this plainly, and the honest version is the useful one.

The delivery routes share one property: all of them end with the user running the file. Cracked software is the highest-yield route because the user already wants the file and has already accepted bypassing a control.

So the defence has two layers. Reduce the chance the stealer runs at all, through downloads, ads and attachments. Then reduce what it gets if it does run, through a vault, MFA and session hygiene.

## MITRE ATT&CK mapping

| Technique | What it covers here |
| --- | --- |
| T1555.003 Credentials from Web Browsers | The core of the room: reading the browser's saved password store. |
| T1555 Credentials from Password Stores | The attempt on the vault, which came up empty. |
| T1204.002 User Execution: Malicious File | The cracked installer or attachment the user runs. |
| T1189 Drive-by Compromise | Fake download pages and paid ads posing as download links. |
| T1566 Phishing | Email attachments and links carrying the stealer. |
| T1539 Steal Web Session Cookie | The session-token caveat that can bypass a second factor. |

My mapping, not a table the room gives.

## Verdict

The recovered program is an info stealer. Nothing about it is clever: it asks the operating system for the browser's password store the same way the browser does, and the machine treats it as the user asking to see their own passwords.

Wareville lost every account because every browser had been allowed to remember everything. The exposure was total and silent, and the demo shows the whole attack taking seconds.

The verdict for the town is habits, not a tool: a password manager, MFA, and careful downloads.

## Solution

The paste dropped the answer strings, so these answers are worked out from the room text.

1. What two words is "malware" short for?
   - malicious software
2. Which type of malware pretends to be something safe so that you'll open it?
   - Trojan
3. Which type of malware quietly watches and steals your data? (One word)
   - spyware
4. What should you use instead of your browser to store your passwords? (Two words)
   - password manager
5. What is the security habit often called "two-step verification", requiring a second thing besides your password? (Two words, or its three-letter abbreviation)
   - multi-factor authentication, or MFA
6. The info stealer can read your scrambled browser passwords because the key that unlocks them is kept on the same [ ? ] as the passwords. (One word)
   - machine (the room's prose says "the same computer")
7. Is a cracked copy of expensive software a safe way to save money? (Yea/Nay)
   - Nay
8. When you pointed the tool at the password manager vault, what did it manage to steal? (One word)
   - nothing

Flag: THM{y0ur_br0ws3r_sp1lls_secr3ts}

## What I learned

- Anything running as me can read what I can read. "It is encrypted" means very little for a browser's password store when the key sits beside it.

- The cheapest defence here is the boring one: a password manager, MFA, and not installing cracked software.

- Malware that works is quiet. "I would know if I were infected" is exactly the belief it depends on.

- Layers beat single controls. Each habit covers what the others miss.

- I want the blue-team follow-on: how each OS actually protects its credential store, what a detection for a process reading it looks like, and how session-token theft is caught.

## Appendix: the room's commands

- `cd ~/recovered-tool`
- `ls`
- `./peek-passwords.sh`
- `./peek-passwords.sh --target vault`

No terminal output was pasted for this room, so the notes do not quote one.
