# Advent of Cyber 2026, Day 5: Open House 

**Category:** OSINT / reconnaissance
**Difficulty:** Easy
**Platform:** THM (Advent of Cyber 2026, Day 5, Open House)

---

## Alert

Every person in Wareville got a different, personal phishing email. The baker's named her bakery, the harbourmaster's knew his boat. McSkidy suspects the attackers broke into nothing and simply read what the town had published. She looks at the Wareville Gazette website the way an attacker would.

## Evidence

**Public site (Gazette):** front page, Our Team, Harbour, Town Council, Notices. Our Team lists six staff with name, role and work email. The email format is firstname.lastname@gazette.thm, so anyone can be reached or impersonated.

**robots.txt:**

| Line | Meaning |
|---|---|
| User-agent: * | applies to all crawlers |
| Allow: / | everything allowed |
| Disallow: /archive/ | path the site owner asked search engines to skip, and it is not linked anywhere |

**/archive (Contributor Archive):** "not linked from the public site". Lists byline handles with a short bio for each of four staff, plus a filed documents section with the Annual Report 2025 PDF.

**Metadata (exiftool on the PDF):**

| Field | Value |
|---|---|
| Author | jfrostwood |
| Creator / Producer | Microsoft Word |
| Create / Modify Date | 2025:11:14 09:42:17 |
| Title | The Wareville Gazette - Annual Report 2025 |
| Subject | Circulation and readership review |
| File size / pages | 2.4 kB, 1 page |

The Author field is a login-style username, not a real name.

## Analysis

- Attackers start with OSINT: read what is public before touching anything.
- A staff page gives names, roles and the email format. That is a target list.
- robots.txt tells crawlers what to skip, but it is public and also tells a human where the unlinked pages are. Not linked does not mean protected.
- The /archive page was reachable by anyone who typed the path.
- Documents leak metadata. exiftool on the PDF showed the author's computer username.
- The username matched a byline handle on the archive page, next to a real name, job title and personal bio. Name, role, email and personal detail are what a convincing phishing email needs.
- Nothing was hacked. The town handed it over one page at a time.

## MITRE ATT&CK mapping

| Observation | Technique |
|---|---|
| Reading the staff page and bios | T1591 Gather Victim Org Information (assumption) |
| Reading email format and staff emails | T1589.002 Gather Victim Identity Information: Email Addresses (assumption) |
| Finding the unlinked archive via robots.txt | T1595.003 Wordlist Scanning is the closest fit, though no scanning was done (assumption) |
| Metadata and username from the PDF | T1592 Gather Victim Host Information, closest fit (assumption) |

## Verdict

**Cause: too much public information, and files published with their metadata.** This is why the phishing emails felt personal. No system was broken into.

Action taken: browsed the Gazette site, read Our Team, checked robots.txt, opened the unlinked archive path, downloaded the report, ran exiftool and matched the Author username to the staff member on the archive page. As a defender I would: remove or reduce staff detail on public pages, put the archive behind login instead of hiding it, strip metadata from documents before publishing, use generic role mailboxes, and train staff that personal detail in an email does not prove it is real.

## Solution

Room answers:
- What is the name of the file that tells search engines which pages to skip? robots.txt
- Which username is stored in the report's metadata? jfrostwood
- Which member of Gazette staff does that username belong to? Jamie Frostwood

How I did it: opened the site, checked /robots.txt and read the Disallow line, opened that path, downloaded the PDF, ran exiftool in ~/Downloads, read the Author line, then matched it on the archive page.

## What I learned

- OSINT is where attacks usually start, and it needs no hacking.
- robots.txt is public. Never use it or unlinked pages as security.
- Strip metadata from files before publishing them.
- Staff pages, bios and email formats feed targeted phishing.
- Defenders can run the same recon on their own organisation to see what an attacker sees.
