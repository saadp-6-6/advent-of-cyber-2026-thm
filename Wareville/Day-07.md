# Advent of Cyber 2026, Day 7: Home (Page) Alone 

**Category:** Web fundamentals / HTTP
**Difficulty:** Easy
**Platform:** THM (Advent of Cyber 2026, Day 7, Home (Page) Alone)

---

## Alert

Wareville is empty and McSkidy is on her own. Day 6 used an LLM to read the phishing email; today she goes after the link inside it, https://tbfc-holiday-2026.thm/confirm. The attackers have already taken the site down, but a copy was saved in the TBFC office, so the page can be taken apart offline. Who is behind the email, the site and the whole operation?

## Evidence

**The saved page, three tabs**
1. The page as the email recipients saw it.
2. The code the browser reads and builds the page from.
3. The request (used in the second task).

**HTML (structure)**
Tags label each piece of content: h1, p, img. The whole page sits inside the html tag, which holds head (styles and JavaScript) and body (what you actually see). The example page is a doctype, an html lang, a head with a title, and a body with an image, an h2 and a paragraph.

**CSS (style)**
Rules instead of tags: h1 { color: red; } makes every heading red. Rules go inside a style tag in the head. The example added a light-blue background, centred text, Comic Sans, a max width of 600px and a 40px auto margin. Colours can be written in hex, like #f0f4f8.

**JavaScript (behaviour)**
Animations, pop-ups, sounds, notifications and interactivity. Without it a site is static. A simple phishing page does not need it; a complex app like TryHackMe cannot work without it.

**What the page was for**
Once a visitor clicked Confirm, everything they entered went to the site's owners: which tools employees use, which security software is installed, and their roles. Reconnaissance, gathered while the town was undefended.

**Meet the GET Bandits**
A duo, green Echo and red Techo, who specialise in web applications and web attacks. McSkidy has spoken to Echo before.

**Locating the site (DNS)**
DNS translates human-readable names like tbfc-holiday-2026.thm into IP addresses like 10.10.87.42. Machines only understand IP addresses, so this happens on every page load.

**Request and response (HTTP)**

| Step | What happens |
|---|---|
| 1 | You open the URL, for example the /confirm path |
| 2 | The browser resolves the domain name to an IP address |
| 3 | The browser connects to that IP address |
| 4 | The browser asks for the path in the URL |
| 5 | The browser sends the request using HTTP |
| 6 | The server responds with the page content |

**HTTP methods**

| Method | Used when |
|---|---|
| GET | you simply open the page in a browser |
| POST | you log in, send a form, add a comment |
| DELETE | you delete a comment or a user |

**Headers and status codes**
The browser also sends headers, lines that clarify the request. User-Agent describes the browser and the operating system. The response carries the data, the server's own headers and a status code: 200 means OK, 404 means Not Found. Status codes tell you whether a login worked, and later in the series they feed attack monitoring.

## Analysis

- This page made two requests: a GET for the page itself, and a POST when the visitor clicked "Claim My Gift". Same server, different method, different intent.
- The form that POSTs to the attacker's server is the actual theft. The page is only the wrapper around it.
- The page collected exactly the reconnaissance needed before a bigger hit: tooling, security software, roles.
- The saved copy is the evidence. The live site is gone, but the HTML, CSS, JavaScript and the recorded request still show what it did.
- The request record shows what the browser disclosed just by opening the page, and the 200 response shows why nothing looked broken to the visitor.

## MITRE ATT&CK mapping

| Observation | Technique |
|---|---|
| Phishing link that leads to a fake page | T1566.002 Phishing: Spearphishing Link (assumption) |
| Page collects what the visitor types and sends it to the attacker | T1056.003 Input Capture: Web Portal Capture (assumption) |
| Browser and operating system disclosed in the request | T1592 Gather Victim Host Information, closest fit (assumption) |
| Site profiling the organisation's tools and software | T1591 Gather Victim Org Information (assumption) |

## Verdict

**Cause: an information-harvesting web page behind a phishing link.** The email delivered it; the page is where the data actually left. Nothing exotic: HTML for structure, CSS to look plausible, a POST to carry the answers away, and a normal 200 response so it all looked fine.

Action taken: read the saved page in all three tabs, learned the three languages, followed the URL through DNS to the server and read the request and the response. As a defender I would: treat any link in unexpected mail as hostile until checked, look at where a form posts before typing anything, watch for POST requests to newly seen domains, and remember that a 200 response only means the server answered, not that the site is honest.

## Solution

Room answers:
- What language defines the structure of web pages and uses tags like p? HTML
- In the demo site, what is the hex value of the page background? #fdf6e3
- What language can be used for web page animation and interactivity? JavaScript
- What is the IP address of the malicious tbfc-holiday-2026.thm domain? 10.10.87.42
- What User-Agent header did the browser provide? Mozilla/5.0
- And what status code did the web server return? 200

No flag came through in your message for this room. If the third tab gave one, paste it here.

How I did it: opened View Site, compared the rendered tab with the code tab to read the background hex, answered the three language questions, then opened the third tab (The Request) to read the resolved IP, the User-Agent line and the status code.

## What I learned

- HTML structures, CSS styles, JavaScript adds behaviour. Three separate jobs.
- Every page load starts with DNS: a name resolved to an IP address.
- GET asks for a page. POST sends data, so a login or a form is a POST.
- Headers describe the request, and User-Agent alone tells a server your browser and operating system.
- Status codes are the server's answer in one number: 200 OK, 404 Not Found.
- A convincing page costs almost nothing to build, and a normal 200 response proves nothing about intent.
