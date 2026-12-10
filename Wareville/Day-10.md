# Advent of Cyber 2026, Day 10: Let Myself In

**Category:** Web security / broken authentication (SQL injection login bypass)
**Difficulty:** Easy
**Platform:** THM (Advent of Cyber 2026, Day 10, Let Myself In)

---

## Alert

The GET Bandits' signature has surfaced again, this time against the Bank of Wareville Admin Portal: the same move they always open with, an authentication bypass that passes straight through the login page without a valid password. They did not just knock and leave. They got in, and they left a stash of their own files on the dashboard behind that login. McSkidy's plan is to go in after them the exact same way: no key, no password, past the front door.

## Evidence

**What the login looked like**
- A tidy admin login: one username field, one password field.
- One detail the bank's developers should never have shipped to production: a Query Preview panel that shows the exact SQL query being built, in real time, as you type.
- Typing something ordinary and watching the panel shows where the input lands inside the query and which quotes wrap it. Those quotes are the way in.

**The query behind a normal login**
- SELECT * FROM users WHERE username = 'mcskidy' AND password = 'letmein';
- The database returns a row only when both the username and the password match.

**What the input turned it into**
- Username field: ' OR 1=1 --
- Password field: '
- The built query became: SELECT * FROM users WHERE username = '' OR 1=1 -- ' AND password = '';
- Piece by piece:
  - username = '': the opening quote closes the username off early, leaving it empty.
  - OR 1=1: a tautology. 1=1 is always true, and joining it with OR makes the whole condition true whatever the username or password was.
  - -- : starts a SQL comment, so the database throws away everything after it, the password check included.
- The query now reads as "find any row where the username is empty or where 1=1", which matches every row in the table. The app sees rows come back, assumes the login succeeded, and waves the visitor through.

**What was behind the door**
- The admin dashboard, with the flag front and centre: THM{SN34K3D_P45T_TH3_FR0NT_D00R}
- The GET Bandits' Operation Files: a log of the endpoints the crew has been hitting across Wareville, from the Town Hall records to the TBFC portals. Exactly the intel McSkidy needs for her next move.

**How the bank should have built it**
- The dashboard shows the vulnerable query side by side with a safer one built using parameterised queries (also called prepared statements).
- With parameters, the input is bound as data and never becomes SQL. The payload would be stored as a very odd username, not run as a command.
- Reference: the OWASP SQL Injection Prevention Cheat Sheet.

**Theory: authentication bypass**
Any trick that gets someone through the login without valid credentials. Broken authentication earns its own place in the OWASP Top 10 because slipping past one login often lands you straight in an admin account with everything behind it laid bare. The classic families:
- Default or weak credentials: leftover accounts like admin / admin that nobody changed.
- Logic flaws: browsing straight to a page that forgets to check whether you logged in, or tampering with a value like isAdmin=false on its way to the server.
- Session and token tricks: guessing, replaying or forging the cookie or token the app uses to remember who you are.
- SQL injection: input that rewrites the query behind the form so the query approves you anyway.

**Theory: SQL injection**
Apps talk to their database in SQL. When a login takes what was typed and drops it straight into a query without sanitising it (cleaning and checking the input so it cannot be treated as code), the input can smuggle in its own SQL and change what the query does. It is one of the most common and most damaging web flaws around, capable of leaking whole databases or handing over accounts that were never yours.

**Real world**
- 2022: a flaw in F5's widely used BIG-IP gear (CVE-2022-1388) let unauthenticated attackers skip the login on its management interface entirely.
- The humble ' OR 1=1 -- login bypass has been turning up in real breaches for over two decades.

## Analysis

- The Query Preview panel turned a black box into a white box. Most of the work was reading where the input landed and what wrapped it, then changing the shape of the query instead of guessing at it.
- Two SQL features did the damage and neither is exotic. A tautology (OR 1=1) makes the WHERE clause true for every row, and a comment (--) removes the half of the check the attacker cannot satisfy.
- The app's logic is the real bug: "the database returned rows, so the login succeeded". Nothing compared the returned row to the person logging in, so the first row in the table was good enough.
- The password field was irrelevant. Once the username closed the quote and commented out the rest, anything typed in the password box was discarded before it reached the database.
- Error and debug surfaces are attack surface. A panel that shows internal query structure in production hands an attacker the map.
- The fix is structural, not a filter. Parameterised queries keep code and data apart, so the payload can never be parsed as SQL. Escaping and blocklists are patchwork that miss encodings and edge cases.

## MITRE ATT&CK mapping

| Observation | Technique |
|---|---|
| Injecting into the login form to rewrite the query behind it | T1190 Exploit Public-Facing Application (assumption) |
| Passing the login without valid credentials | T1548 Abuse Elevation Control Mechanism, closest fit (assumption) |
| Reading the operation files stored behind the login | T1213 Data from Information Repositories, closest fit (assumption) |

## Verdict

**Cause: broken authentication through SQL injection.** The login form glued input straight into the query, and the app treated "some row came back" as proof of identity.

Action taken: read the Query Preview panel to see where the input landed, broke out of the username quote, made the WHERE clause always true, commented out the password check, and landed on the admin dashboard with the flag and the Bandits' operation files. As a defender I would: use parameterised queries everywhere, validate and allow-list input on the server, give the app's database account only the permissions it needs, return generic login errors, keep query previews and debug panels out of production, add MFA to admin panels, log and alert on failed-login bursts and unusual query patterns, and put injection on the code-review and pen-test checklist.

## Solution

Room answers:
- What type of vulnerability allows an attacker to manipulate SQL queries through user input? SQL Injection
- What is the flag displayed on the admin dashboard after successfully bypassing the login? THM{SN34K3D_P45T_TH3_FR0NT_D00R}
- What type of SQL query defence treats user input as data rather than executable code? Parameterised Queries
- In SQL, what is the name for the -- sequence that tells the database to ignore the rest of a line? Comment

How I did it: opened the site view, typed a normal username and password first and watched the Query Preview to see where the input sat and which quotes wrapped it. Then put ' OR 1=1 -- in the username field and ' in the password field. The preview showed the password check commented out, and the dashboard loaded with the flag.

## What I learned

- The login form is an interpreter. Anything typed into it is a candidate piece of code until the app proves otherwise.
- A tautology and a comment are enough to defeat a check that was built by gluing strings together.
- Parameterised queries are the fix because they change the shape of the problem: the input is data by construction, not by filtering.
- Debug surfaces are attack surfaces. The preview panel was the difference between guessing and knowing.
- The whole bypass was one request made of ordinary characters. Nothing about it is loud, so detection has to come from patterns and from the code, not from signatures.
- Next: the SQL Injection Introduction room, for detection, data extraction and the other flavours of injection.
