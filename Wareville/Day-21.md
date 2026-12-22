# Advent of Cyber 2026 - Day 21: Top of the stairs

## The alert

The SOC hall goes quiet for a second. Echo admits the whole December of phishing, break-ins and the GET Bandits working Wareville endpoint by endpoint was one authorised penetration test, signed off one sleepless night and then forgotten over the holiday. Every intrusion had been authorised. Then a monitor flares: TECHO: ROGUE. Her own partner, having seen how open the town really was, has swapped sides, and the attack this time is real.

A second name lights up: techo-relay, the same grid relay box the GET Bandits held during the town-wide blackout. It was never decommissioned, and Techo has quietly reclaimed root on it. He has not pulled the trigger. Wareville survived one blackout; nobody wants to learn what a second one, aimed on purpose, looks like.

Echo has already done the hard part and left us a foothold: a working login for a low-privilege account on the relay box. That is a start, not a win. The grid override he is holding as leverage, and the files that show where he went next, sit behind admin-only permissions we do not have. The room is the climb from that foothold to full administrative control: what privilege escalation is, how trusted privileged components become the way in, how to enumerate a machine and confirm a weakness before using it, and how to verify the win and defend against it.

## Evidence

- A foothold is not ownership. A foothold lets you run commands as one ordinary user. Ownership lets you read, change or destroy anything on the system. Privilege escalation is the bridge between the two, made by abusing a flaw or a leftover misconfiguration, and local privilege escalation means doing it on a machine you are already on.

- The climb has two directions. Vertical privilege escalation moves straight up, from an ordinary account to the admin account on the same machine. Horizontal moves sideways into a different account at the same permission level, to reach files or systems only that account can see. Techo holds root, not a peer account, so this room is the vertical kind.

- At the top sits root, the all-powerful Linux account, user ID 0. Root can read, write or run anything with no restrictions, and a shell as root is the whole game.

- The SUID bit is the mechanism worth understanding first. Normally a program runs with the privileges of whoever launched it. When the set user ID bit is set, the program runs with the privileges of the file's owner instead. In a listing it shows as an s where an x would normally be: -rwsr-xr-x 1 root root /usr/bin/passwd. A lowercase s means SUID is set and the file is executable. A capital S in the same position means SUID is set but the file is not executable, so it cannot actually run.

- /usr/bin/passwd is SUID root on purpose: any user needs to be able to update their own password entry. It becomes dangerous when a SUID program can be tricked into running arbitrary commands, because then anyone who runs it becomes root. sudo is itself a SUID-root binary, which is exactly why a flaw in sudo's own logic can hand out root.

- Two precedents frame the room. PwnKit (CVE-2021-4034) was a bug in pkexec, part of polkit, which ships by default on every major Linux distribution and runs with full administrator power. Disclosed in 2022, it had been sitting in default installs since 2009, and any ordinary user could turn it into complete control of the machine. Baron Samedit (CVE-2021-3156), disclosed in 2021, abused sudo itself: a flaw in how it parsed arguments let almost any local user, even one with no special rights, become root without a password. In both cases the route to root was not an exotic kernel exploit but a trusted, everyday tool with a hidden flaw.

- Enumeration comes before exploitation, and it is the transferable part. First question: who am I? id returned uid=1001(bandit-hunter) gid=1001(bandit-hunter) groups=1001(bandit-hunter), an ordinary account with no special groups and, critically, no sudo group membership.

- Second question: which sudo is this? sudo --version returned 1.9.15p5 on the first line, which sits inside the vulnerable range for CVE-2025-32463, the flaw affecting sudo releases 1.9.14 through 1.9.17. The room notes the CVE is scored 9.3 critical by the CVE assigner and 7.8 high by NVD, because NVD judges that an attacker needs a local account first, which is exactly the position we are in.

- Third question: what am I allowed to run as root? sudo -l answered "Sorry, user bandit-hunter may not run sudo on techo-relay." On an ordinary box that line is a dead end. Here it is irrelevant, and understanding why is the heart of the vulnerability.

- CVE-2025-32463 is an ordering mistake, not a policy mistake. The abused option is --chroot, short form -R, which normally tells sudo to treat a named directory as the fake root of the filesystem. The flaw is that sudo resolves paths inside that user-controlled fake root before it checks the sudoers policy that should authorise the request. The guard reads your paperwork before confirming you were allowed through the door.

- The exploit chain follows from that ordering. Build a fake root directory, plant a malicious nsswitch.conf inside it. That file normally lives in /etc and tells the system where to look up users, groups and hosts; the rogue copy points those lookups at an attacker-supplied shared object. When sudo resolves paths against the fake root, it loads that library as root and runs the attacker's code. No sudoers entry is needed, which is why the sudo -l refusal does not matter.

- The room ships two files in the home directory instead of a dozen hand-typed commands. library.c holds one function marked as a constructor, so it runs automatically the moment the library is loaded: it calls setreuid(0,0) and setregid(0,0) to become root, then launches /bin/bash. exploit.sh stages the trap around it: create a scratch directory and a fake root inside it, copy /etc/group in so group lookups still resolve, plant the malicious nsswitch.conf, compile library.c into a rogue shared object named to match that lookup, then fire sudo -R woot woot at the fake root.

- Running ./exploit.sh changed the prompt from $ to # with root in front of it. The prompt is cosmetic, so the confirmation was the same enumeration command as before: id now returned uid=0(root) gid=0(root) groups=0(root),1001(bandit-hunter), with the old group trailing along as a supplementary group. cat /root/flag.txt then produced the proof McSkidy and Echo needed.

- The fix is a version bump: the sudo maintainers patched CVE-2025-32463 in release 1.9.17p1, so upgrading past the vulnerable range closes the flaw outright. The standing defence beside patching is least privilege: keep accounts and options trimmed to only what is genuinely needed, so a single logic bug has less to grab.

## Analysis

The interesting thing about this room is what did not happen. Nothing was broken in the kernel. No memory corruption was triggered. The box was not attacked from outside. A trusted, everyday tool with the SUID bit set had a logic flaw in the order it did two things, and that order was the entire distance between an ordinary login and root. That is the lesson the two precedents carry: the danger was already on the box, and nobody had to break in, they only had to know it was there.

Reading the enumeration output is the skill being tested, and the room plants a trap in it. sudo -l says the account may not run sudo at all. The reflex is to conclude the account is a dead end for sudo abuse and move on to something else. That reflex is wrong here for a specific, checkable reason: the flaw executes before the policy check that sudo -l reports on, so the denial describes a decision sudo never reaches in the exploit path. Knowing which question an output answers is what stops a correct-looking conclusion from being the wrong one.

The order of the three commands matters more than any single one. id says what you are; the version says whether the tool is in a known-bad state; the policy says what the tool would normally permit. Each answer narrows the space of what to try, and together they turn "run an exploit and hope" into one confirmed weakness. A version number is load-bearing evidence in that chain, not trivia: one patch level is the difference between a hardened box and a wide-open one.

The exploit is worth reading rather than running. A constructor runs when the library loads, so nothing has to call it; setreuid and setregid put the process at UID 0 and GID 0 before the shell starts; copying /etc/group into the fake root is a small piece of care that keeps group lookups from breaking during the run. None of that is clever, and all of it depends on sudo resolving our nsswitch.conf as root. The pivot is a library-loading path, not a shell trick.

Success was confirmed rather than assumed. A prompt that changes from $ to # is a string printed by a shell, and a script can print anything. id is the evidence: the process is UID 0, and the old group surviving as supplementary is the fingerprint of a process that started as bandit-hunter and climbed. That habit, verify the state and not the presentation, is the same one that applies to a phishing page and to a log line.

The limits are worth stating. This is local privilege escalation on one box after a foothold already existed. It says nothing about how the foothold was obtained, what else the account can reach, or whether the box stays owned: a real case would check for other SUID binaries, for persistence, and for whether the patch actually landed. It also assumes the target is unpatched, which is the whole reason patch cadence is a security control rather than admin housekeeping.

## MITRE ATT&CK mapping

| Technique | What it covers here |
| --- | --- |
| T1068 Exploitation for Privilege Escalation | The vulnerable sudo build turned into a root shell from an ordinary account. |
| T1548.003 Abuse Elevation Control Mechanism: Sudo and Sudo Caching | The trusted sudo binary used as the elevation path, with no sudoers entry involved. |
| T1548.001 Abuse Elevation Control Mechanism: Setuid and Setgid | sudo being SUID root is why a flaw in its logic yields root rather than an error. |
| T1078 Valid Accounts | The foothold itself: a working low-privilege login on the relay box. |
| T1082 System Information Discovery | id, the sudo version and the sudo policy read before anything was exploited. |

My mapping, not a table the room gives.

## Verdict

One unpatched version number on a tool that every install ships was the whole gap between a foothold and full control of the box. The exploit needed no password, no sudoers entry and no kernel bug, only a directory we were allowed to create and an ordering mistake in code that runs as root.

The room is honest about how ordinary this is. PwnKit sat in default installs for over a decade. Baron Samedit hid in the command people trust to be careful. This one is a 2025 flaw in a specific range of releases, and the fix is a version bump that most administrators would apply without ever knowing a room was written about it.

The defensive reading is short. Patch the trusted things, because they are the ones with root. Keep accounts at least privilege, because that is what decides how much a foothold is worth. And read a permission denial for what it actually says, since a control that reports "no" is not proof that the code below it never runs.

## Solution

The paste dropped the graded answers, so these are derived from the room text.

1. What is the name of the all-powerful Linux account with user ID 0?
   - root
2. The Baron Samedit flaw abused the command people trust to run things as an administrator. What is that command?
   - sudo
3. When the SUID bit is set, a program runs with the privileges of the file's ___ (one word).
   - owner
4. Moving straight up to the admin account rather than sideways is ___ privilege escalation (one word).
   - vertical
5. What sudo version is installed on Techo's box?
   - 1.9.15p5
6. Which sudo command-line option does CVE-2025-32463 abuse?
   - --chroot (short form -R)
7. What is the filename of the malicious configuration file planted in the fake root?
   - nsswitch.conf
8. Which sudo release fixed CVE-2025-32463?
   - 1.9.17p1
9. What is the flag from /root/flag.txt?
   - THM{Priv_escing_to_the_grid}

## What I learned

- A foothold is a starting position, not a result. The useful question after landing one is what that account can reach, not whether it is root yet.

- The most dangerous code on a box is the code that already runs as root. sudo, passwd and the polkit helpers are worth more attention than any service banner.

- A version number is evidence. Reading it against a known-bad range is a two-second check that decides whether a whole exploit family applies.

- A permission denial only answers the question it was asked. sudo -l says nothing about a flaw that executes before the policy check.

- Confirm state, not presentation. A prompt character is a string; id is the process.

- I want the follow-on: enumerate SUID binaries on my own lab VM, keep a patch-level habit for the tools that run as root, and write the detection for a process that becomes UID 0 without a login.

## Appendix: the tool sequence

- ssh bandit-hunter@<relay box> - the foothold login the room provides.
- id - uid=1001, no special groups, no sudo group membership.
- sudo --version - 1.9.15p5, inside the vulnerable range for CVE-2025-32463.
- sudo -l - refused: the account may not run sudo, which the flaw routes around.
- sudo --help - confirms -R maps to --chroot, the option the CVE abuses.
- nano library.c, nano exploit.sh - read the constructor and the staging steps before running them.
- ./exploit.sh - builds the fake root, plants nsswitch.conf, compiles the rogue library, runs sudo -R woot woot.
- id - confirms uid=0(root) with bandit-hunter left as a supplementary group.
- cat /root/flag.txt - the proof of root.
