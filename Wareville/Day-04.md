# Advent of Cyber 2026, Day 4: /home Alone 

**Category:** Linux basics / system enumeration
**Difficulty:** Easy
**Platform:** THM (Advent of Cyber 2026, Day 4, Home Alone)

---

## Alert

With Wareville deserted, McSkidy is alone in the SOC and has to defend the town. She is doing an asset inventory of the Wareville Data Centre, one machine at a time, to know what is plugged in, what is running and what could be abused. In the back corner she finds an old, dusty test machine that she still has a login for. Its hostname, ECTO1-WEB, looks familiar.

## Evidence

**Where am I:**

| Command | Result |
|---|---|
| pwd | /home/mcskidy |
| ls | one file, notes.txt |
| whoami | mcskidy |
| hostname | ECTO1-WEB |
| uptime -p | up 397 days, 16 hours, 51 minutes (unattended for over a year) |

**notes.txt:** dated development notes from Nov 2025. It started as a messy project built with branching and regex, got named ECTO1, and the last entry says it was left running before the holidays with a TODO to add guardrails. A grocery list was mixed in. McSkidy realised it was her own forgotten project.

**System health check:**

| Check | Finding |
|---|---|
| lsb_release -a | Ubuntu 24.04.4 LTS (noble) |
| free -h | about 435 MiB RAM, 282 MiB used, no swap |
| df -h | root disk 20 GB, 88% used, 2.5 GB free (log rotation never automated) |
| systemctl status | state degraded, 421 units, 1 failed |
| systemctl status apache2 | active (running), enabled, up for 376 days |

**Web root:** /var/www has ecto1 and html. Inside ecto1: call-ecto1.sh, index.html, quotes.txt. call-ecto1.sh is a script (dual CLI/CGI), not a web page. It is only keyword pattern matching, no real AI, and it had a secret hardcoded inside.

## Analysis

- Basic enumeration order on an unknown Linux box: where am I (pwd), what is here (ls), who am I (whoami), what is this machine (hostname), how long has it been up (uptime -p).
- Read any note or readme left in the home directory first, since it can explain the machine's purpose and history.
- Health check: OS version (lsb_release -a), memory (free -h), disk (df -h), services (systemctl status).
- An old unpatched machine that has been running for over a year is a risk: no updates, a full disk, a failed unit, and a forgotten web server still exposed.
- The Apache web server was still running and serving a script from the web root. Scripts in a web directory can run as CGI and be reached from outside.
- Hardcoded secrets in scripts and web roots are a common finding. Reading the file showed it, and grep found the string starting with THM.
- Forgotten assets are the problem: nobody patches or monitors what nobody remembers, so the inventory itself is a security control.

## MITRE ATT&CK mapping

| Observation | Technique |
|---|---|
| Listing files, hostname, OS and uptime | T1082 System Information Discovery (assumption, the room is about defender inventory) |
| Browsing directories and listing the web root | T1083 File and Directory Discovery (assumption) |
| Secret stored in a script | T1552.001 Credentials In Files (assumption) |
| Forgotten, unpatched web server | Exposure risk, no single technique (my note) |

## Verdict

**Cause: an unmanaged legacy machine, left running for over a year, with a forgotten web server, a nearly full disk and a secret hardcoded in a script.** Nothing was exploited. This was a defender's inventory pass, and it found the risk.

Action taken: logged in, enumerated the host, read the note, checked health and services, found the web root script and used grep to find the string starting with THM. In a real incident I would record the host in the asset inventory, decide whether to patch, isolate or decommission it, rotate any secret found in the script, set up log rotation, review the failed unit, and move any needed service to something managed.

## Solution

Flag:
- Secret in the script file: THM{m3rry_chr1stm4s_mcsk1dy}

Room question:
- What is the secret revealed in the script file? THM{m3rry_chr1stm4s_mcsk1dy} (found by using grep to search for the string starting with THM)

## What I learned

- Start every unknown Linux machine with pwd, ls, whoami and hostname before anything else.
- uptime, df -h, free -h and systemctl status give a fast health check and show neglect.
- A forgotten machine is a risk by itself: old software, full disks and running services nobody watches.
- Never leave secrets in scripts or web directories. Search for them (grep) and rotate them.
- Asset inventory is a defensive job. You can only protect what you know exists.
