# Advent of Cyber 2026, Day 8: Behind Every Door 

**Category:** Web enumeration / directory brute-forcing
**Difficulty:** Easy
**Platform:** THM (Advent of Cyber 2026, Day 8, Behind Every Door)

---

## Alert

The GET Bandits (Echo and Techo) look set to target the Wareville Gazette, the town's newspaper site. Every target so far had a website, and the bandits find the one door nobody locked. McSkidy checks the Gazette first, before they do. The homepage shows articles and a search bar, with no link to any login or admin page.

## Evidence

**Hidden pages**
A website is folders and files on a web server. Not everything is labelled for visitors: admin logins, backup folders and forgotten settings files can exist with no link anywhere. The address still works if you type it directly, like a staff closet with no sign that still opens.

**Directory brute-forcing**
A tool tries thousands of common folder and file names automatically and reports the ones that exist.

**Dictionary attack vs pure brute-force**
- Dictionary attack: tries likely guesses from a wordlist first. Fast, works often enough. This is what Gobuster does by default.
- Pure brute-force: tries every possible combination in order (like 0000 to 9999 on a bike lock). Slow, but guaranteed eventually. Use it when the dictionary comes up empty.

**Gobuster needs two things:** a target website and a wordlist (a text file with one name guess per line).

**Commands**
- Folders: gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt
- Folders and files: add -x env, which also tries every name with .env on the end.
- dir = search for hidden folders and files; -u = target; -w = wordlist; -x = extra extension.

**Status codes**

| Code | Meaning |
|---|---|
| 200 | Found, open, a real page |
| 301 | Found, redirects somewhere else, worth a look |
| 403 | Found but locked |

**Scan results**
- First scan: /admin came back as 301, plus index.html as 200, and 403 on .hta, .htpasswd, .htaccess and server-status.
- Second scan with -x env: one new line, config.env as 200. A file, not a folder, so the first scan could never have found it.

**The leaked file**
Opening config.env in a browser showed the raw contents in plain text with no login. It held the CMS username and password for the admin panel. .env files store database logins and admin passwords for the site's own code and are never meant to be public.

## Analysis

- Nothing was broken into. The admin page and the config file were both just sitting at guessable addresses.
- Two separate mistakes stacked: an unlinked admin page that relied on being hidden, and a leftover config file in a public folder holding the key.
- Finding the door is only half the job. The login still needed credentials, and the exposed file supplied them.
- The 403 results (.htpasswd, .htaccess, server-status) are the server doing its job: present but protected. The 200 on config.env is the one that should have been a 403 or not exist at all.
- A scan like this is noisy: thousands of rapid requests from one source, mostly 404s. That is exactly what a defender can spot in logs.

## MITRE ATT&CK mapping

| Observation | Technique |
|---|---|
| Gobuster guessing folder and file names | T1595.003 Active Scanning: Wordlist Scanning (assumption) |
| Reading config.env from the public web root | T1552.001 Unsecured Credentials: Credentials In Files (assumption) |
| Logging into the admin panel with the leaked login | T1078 Valid Accounts (assumption) |
| Admin panel reachable from the internet | T1190 Exploit Public-Facing Application, closest fit (assumption) |

## Verdict

**Cause: security through obscurity plus a leaked config file.** The admin panel was protected only by nobody knowing where it was, and the file that held its password was readable by anyone.

Action taken: scanned the Gazette with Gobuster, found the hidden admin path, rescanned with the env extension to find the exposed config file, read the credentials from it and logged into the admin panel. As a defender I would: never rely on a page being hidden, put a real login (and MFA) in front of anything sensitive, delete leftover config and backup files from public folders, keep secrets out of the web root, and alert on bursts of requests that mostly return 404.

## Solution

Room answers:
- What do we call it when a tool automatically tries thousands of possible folder or file names to find ones the developer didn't link publicly? directory brute-forcing
- What is the path of the hidden admin panel that Gobuster discovered? /admin
- What is the admin password disclosed in the config.env file? Gazette2026!
- What is the flag value after logging in to the admin panel's dashboard? THM{WEBSITE_HACKED001}
- Last task (enumeration and brute force room): no answer needed

How I did it: opened the Gazette homepage and found nothing, ran gobuster dir with the dirb common wordlist and spotted /admin (301), reran with -x env and spotted config.env (200), opened config.env in the browser, took the username and password, and logged in at /admin to reach the dashboard with the flag.

## What I learned

- Hidden is not the same as protected. If a page exists, someone will find it.
- Gobuster is a dictionary attack: a wordlist plus a target. The -x flag adds file extensions, which is how the .env file showed up.
- 200 is open, 301 is a redirect worth following, 403 is locked.
- A forgotten .env file in a public folder can hand over the admin login.
- Defence: real logins on sensitive pages, clean up leftover files, keep secrets out of the web root, and watch for rapid request bursts.
