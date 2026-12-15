# Advent of Cyber 2026 - Day 15: Who turned out the lights?

## The alert

It is Blackout week in Wareville and the whole town is dark: every house, the Gazette, the harbour. Only McSkidy's SOC hall still has light, running on a generator she is trying not to think about.

Just before the town went black the SOC did one last useful thing. It recorded. Every packet that crossed the Wareville network in those final minutes is sitting in a capture file on the desk in front of her.

The room is a guided walk through that file in Wireshark: what a packet is, what a capture holds, how to cut a busy list down with a display filter, how to reassemble one conversation, and how to spot the intruder's own signature in the traffic.

## Evidence

- A packet is one envelope of data: a source address, a destination address, and a piece of the payload. Anything too big for one envelope is split across many packets and reassembled at the far end.

- IP addresses are the from and the to on the envelope. A protocol is the language the packet speaks: HTTP for web pages and web control panels, DNS to turn a name into an address, TCP as the reliable connection that carries HTTP.

- A packet capture, or PCAP, is a raw recording of every packet in the order it arrived, the closest thing a defender has to CCTV for a network. Nothing is summarised or interpreted, so the evidence is in there whether or not anyone thought to log it.

- Wireshark lays a capture out in three panes: the packet list on top with No., Time, Source, Destination, Protocol and Info columns; the packet details bottom left for the one packet selected; the raw bytes bottom right, which this room ignores.

- The display filter bar narrows the list without touching the file. Typing http and pressing Enter leaves only web traffic, and the bar turns green when the filter parses.

- Follow > HTTP Stream reassembles a whole request and response as readable text, which is how a dozen packets become one conversation.

- Every request carries a User-Agent naming the program that sent it. A browser sends a long Mozilla string; an attacker's tool often sends something shorter and more distinctive without meaning to.

- A login can travel in an Authorization header instead of a form. What sits there is base64: an encoding, not encryption, reversible with no key, and Wireshark reverses it as soon as the header is expanded.

- In the training capture the town portal rejected one staff login and accepted the next, and the accepted credentials read straight out of that header. Same technique, then pointed at the real capture.

- In the blackout capture one client is plainly not a browser. It asked for the power admin page, logged in as a grid operator, and the flag was sitting in that traffic.

- Saad's route to the flag: filter http, follow the HTTP stream on the unauthorised login, then filter on the attacker's User-Agent to collapse the capture to that one client's requests, one of which carried the flag.

## Analysis

The case is solved by the capture existing at all. Nobody had to have switched on a debug log on the control panel. The wire recorded the credentials as they went past, in plain text, because the traffic was HTTP. The evidence is a by-product of the protocol rather than of anyone's foresight.

Base64 in the Authorization header is the detail worth keeping. It looks like obfuscation and it is not: it exists so arbitrary bytes survive a text-only header, and any observer can reverse it. Over HTTP a login is public to anyone on the path. The same investigation over HTTPS would show the addresses, the timing and the certificate, and the password would stay hidden. That is the whole argument for putting admin interfaces behind TLS.

The User-Agent is a cheap pivot, not an identity. It collapsed thousands of packets to one client in a single line, and it is exactly the kind of field a defender should log and alert on. It is also written by the client and can say anything, so it supports triage and never proves who sent the traffic. The same logic holds for a browser fingerprint: good for clustering, weak for trust.

A display filter is a view, not an edit. The capture stayed untouched while the list narrowed, and that is the habit to keep: work on a copy, hash the original when it is collected, and write down which filters produced which conclusion, because someone else has to be able to reproduce it.

The attack path is ordinary. A reachable admin panel, one working credential, an action with real-world effect behind it, and no second factor in the way. The sophistication is zero and the impact is a town without power. What made it visible afterwards is that the action was an HTTP request to a named page, which an application log would have caught just as well.

The limits are worth stating. A capture sees only the segment it was taken on, it says nothing about traffic that was encrypted, and its timeline is only as good as the clock on the capturing host. It answers "what crossed this wire", not "what happened everywhere".

## MITRE ATT&CK mapping

| Technique | What it covers here |
| --- | --- |
| T1078 Valid Accounts | The accepted admin login: a real credential, not an exploit. |
| T1071.001 Application Layer Protocol: Web Protocols | Every attacker action travelled as an HTTP request. |
| T1489 Service Stop | The effect: the town's power cut from an admin page. |
| T1040 Network Sniffing | Inverted here: the SOC's own capture is the same technique, and it is what exposed the credentials. |
| T1592 Gather Victim Host Information | What a User-Agent hands a defender for free, and what an attacker can forge just as freely. |

My mapping, not a table the room gives.

## Verdict

The blackout was not clever. An outsider with one working credential sent a request to an admin page over unencrypted HTTP, and the town went dark. The capture shows the whole thing as a short series of readable requests.

What made it findable was the attacker's own convenience: a distinctive User-Agent and a plain-text login. Both were gifts to a defender, and neither had to be given.

The verdict for the town is boring and correct: TLS and a second factor on the admin interface, the panel off the open internet, and a capture or a log kept for the interfaces that can turn things off.

## Solution

Answers as the room graded them. The working below is Saad's own.

1. What do we call a single "envelope" of data sent across a network?
   - packet
2. What piece of information acts like the "from" and "to" address on that envelope?
   - IP address
3. What is the name for a saved recording of network traffic? (Four-letter term)
   - PCAP
4. Which display filter shows only web (website) traffic?
   - http
5. In the packet list, which column tells us which computer a packet was sent to?
   - Destination
6. Using Follow HTTP Stream on the training file, what single word appears in the page title?
   - welcome
7. The staff login page rejects one request and accepts the next. What credentials does the accepted request use to log in?
   - townhall:gingerbread
8. What User-Agent is the attacker using on their requests?
   - GET-Bandits/1.0
9. What page did the attacker request to cut the power?
   - /admin/blackout
10. What credentials did the attacker use to log into the Wareville Power Grid admin page?
   - gridops:black0ut
11. Following the streams, what flag did you find?
   - THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}

Flag: THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}

## What I learned

- Plain HTTP is a recording of everything, the password included. The only reason that login was readable is that nobody had put TLS in front of it.

- Filter, then follow. Narrowing first and reading one conversation second is far faster than scrolling a capture, and it keeps the reasoning reproducible.

- A client's self-declared name is a good place to start looking and a bad thing to trust. Useful for clustering, useless as proof.

- Every action an attacker takes over the network is a packet someone could have kept. Capturing is cheap; not having the capture is what makes an incident unanswerable.

- I want the follow-on: the same investigation against TLS traffic, where the work becomes certificates, server names and timing, and the detection for a non-browser client reaching an admin route.

## Appendix: the filters used

- `http`
- `http.request.uri == "/login"`
- `http.user_agent contains "GET-Bandits"`
- `Right-click a request, then Follow > HTTP Stream`

Saad's own route to the flag: filter http, follow the HTTP stream on the unauthorised login, then filter http.user_agent contains "GET-Bandits" to narrow the capture to the attacker's requests, one of which carried the flag.
