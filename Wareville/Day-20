# Advent of Cyber 2026 - Day 20: Casing the Joint

## The alert

Wareville is dark and the town's power grid control server is in Techo's hands. McSkidy and Echo have stopped defending and started taking the grid back, but before they can touch anything they need to know what they are up against: which doors on that server are open, what is listening behind each one, and where the Bandits' control channel is hidden.

The room is reconnaissance, the first phase of any engagement. Nothing is exploited and nothing is forced. Every step is a question put to the target, and every answer decides the next question.

It walks the method in the order a real scan goes: a quick sweep of the common ports, a full sweep of every port, reading what the target's own web pages give away, asking each service to identify its software and version, connecting raw to read a banner, sweeping UDP where the hint pointed, and finally getting past a firewall rule that opens only for someone who knocks in the right order.

## Evidence

- A port is a numbered door into a machine, and a scanner knocks on each one and interprets the reply. Three answers matter: open, meaning something is listening; closed, meaning nothing is there and the host said so; and filtered, meaning something in between dropped the packet so the scanner cannot tell. Filtered is the interesting one.

- The default sweep covers the 1,000 most commonly used TCP ports, on the reasoning that most services live in well-known ranges. It returned four open ports: a remote shell service on 22, a web server on 80, a service on 3000 and a management interface on 8080. The service names beside them are guesses from the well-known port assignments, not facts about the software.

- Scanning all 65,535 TCP ports is slower and is the only way to catch a service hiding on an unusual port. The full sweep added one line the default scan could not see: 1225/tcp filtered. A filtered port is not a closed port. Something exists there and is deliberately not answering, which is exactly what a hidden control channel looks like.

- Reading the web interface on port 80 was the pivot. The dashboard is the grid's own status page, tampered with by the Bandits, and a notice in the page source read that the grid relay was still broadcasting on UDP 40311 and should be killed later. That one line is why the rest of the room goes where it goes.

- Version detection asks each port to identify its software: the management interface on 8080 answered GridManager 1.6.1. A version string is the input to vulnerability research, because it turns a port into a search for a known CVE, and for a defender it turns the same port into a patch item.

- Banner grabbing is the raw version of the same idea. Version detection sends standardised probes; netcat simply connects and reads whatever the service says unprompted. Services that talk before anyone authenticates are handing over free intelligence, and this one did: a crew-only comms daemon calling itself Techo-Relay v3.1, announcing that credentials had been dumped from the comms relay, and carrying a flag in its greeting.

- UDP is connectionless, so there is no handshake to prove a port is alive. A probe that gets no reply cannot be told apart from a port that is not there, which makes UDP scanning slower and its results less conclusive. The scan still worked on the one port the dashboard named: 40311/udp open, with the beacon's own banner.

- The beacon announced the Wareville power-grid relay frequency and said the control channel was locked down. It also broadcast the way past that lock: a sequence of three ports, 24, 12 and 2026.

- Port knocking is a firewall trick. A daemon watches for connection attempts to closed ports in a set order and, when the pattern arrives, opens a gated port for the source address that sent it. The three scans have to run strictly in sequence, which is what the shell's && is for: if they arrive out of order the pattern fails and the gated port stays shut.

- Two flags made the knock reliable. Skipping host discovery and skipping DNS resolution meant each scan finished almost instantly, and the knock daemon only holds its window open for a short time; a slow lookup between attempts can run the sequence out of time.

- After the knock, 1225/tcp was open for that address. Connecting to it returned Techo's relay unlocked and the proof-of-access flag. The channel the Bandits were using to hold the grid was a port that answered nobody until it was asked in the right order.

## Analysis

The whole room is one idea repeated: a scan does not find a vulnerability, it finds a question worth asking next. Each answer here named the next target. Four open ports named four services to identify. A version string named software to look up. A comment in a web page named a UDP port. A beacon named a knock sequence. A knock opened a channel. Nothing was guessed and nothing was exploited; the path was assembled entirely from what the target said about itself.

The distinction that carries the case is filtered against closed. A closed port is an answer: nothing is there. A filtered port is a refusal, and a refusal is information. Something is deciding to drop that traffic, which means a firewall rule exists, which means someone wanted that port to be invisible. The default scan could not see it at all; only the full sweep did, and that is the argument for scanning every port on a target that matters rather than trusting a shortlist.

The version string is the pivot from reconnaissance to exploitation, and it is worth being explicit about why. A port number tells you a service exists. A version tells you which software, which release, and therefore which published flaws apply. GridManager 1.6.1 is the kind of line a penetration tester copies straight into a vulnerability database. It is also, read from the other side, the line a defender should be turning into a ticket.

The banners are the part the target gave away for free. A service that volunteers its name, its version and a description of what it is before anyone has authenticated has made itself easy to find and easy to research. That is a design choice with a cost, and the comms daemon's banner went further and leaked its own flag and its own operational detail. Chatty services are a habit to build against, and a habit to design out of anything facing a network.

Port knocking is the one real control in the room, and it is weaker than it looks. It hides a door rather than locking it: the gated port is protected only by the secrecy of the sequence, and the sequence here was broadcast in plaintext by another service on the same host. Anyone who can read the beacon has the key. Its value is that it removes a service from the view of casual scanning, and its limit is that it does nothing against an observer who is already watching traffic. Single-packet authorisation, which authenticates the attempt cryptographically, is the version of this that actually holds.

What the room does not cover is what follows. It ends at the door with a proof-of-access banner: no exploitation of the management interface, no use of the shell left open on port 22, no attempt at the version on 8080. A real engagement would take that version string to a vulnerability database next, and would need written authorisation before any of it, because every step here is indistinguishable from an attacker's first ten minutes.

## MITRE ATT&CK mapping

| Technique | What it covers here |
| --- | --- |
| T1046 Network Service Discovery | The full sweep: enumerating which services are listening on the host before choosing a way in. |
| T1592 Gather Victim Host Information | The version string on the management interface, the fact an attacker needs to pick a known flaw that applies. |
| T1205.001 Traffic Signaling: Port Knocking | The Bandits' own trick: a gated control channel that only answers a sequence, read here from the defender's side. |
| T1571 Non-Standard Port | The control channel and the comms daemon both sitting on ports no ordinary service uses, which keeps them out of a shortlist. |
| T1133 External Remote Services | The hidden channel as the way back into the grid from outside the network. |
| T1021.004 Remote Services: SSH | The shell service left open on the host, one of the four doors a plain scan found. |

My mapping, not a table the room gives.

## Verdict

The server was not well hidden, it was well camouflaged. A plain sweep found four doors; a full sweep found the fifth, and the fifth was the only one that mattered. Every fact needed to open it was published by the target itself, in a web page comment, a version string and two banners.

The knock was the only real obstacle, and it fell because its own key was on the same host in plain sight. A control channel hidden behind a secret broadcast in the clear is not hidden; it is only out of the way.

The defender's version of this room is short: know every port that is open on your own estate before someone else does, keep management interfaces off the network or behind real authentication, and stop services that announce themselves. Any one of those would have cost the Bandits the whole chain.

## Solution

Answers as the room graded them.

1. How many TCP ports were open on the initial nmap scan?
   - 4
2. What version string does the service on port 8080 report?
   - 1.6.1
3. What flag does the Techo-relay service on port 3000 reveal in its banner?
   - THM{b4nd1t_c0mms_l3ak3d}
4. What is the port-knock sequence broadcast by the Techo-relay on UDP 40311?
   - 24,12,2026
5. Which TCP port opens after a successful knock?
   - 1225
6. What is the final flag from the uncovered service?
   - THM{f0und_th3_w4y_1n}

## What I learned

- A scan narrows a question rather than settling it: open, closed or filtered, and the filtered answer is the one worth chasing.

- Scan everything on a target that matters. The shortlist of common ports is a convenience, and a service that hides is hiding precisely outside it.

- Anything that talks before you authenticate is telling you what it is. Version strings and banners are free intelligence, which is also why they are worth removing.

- A version number is a patch list. The same line that starts a search for an exploit starts a defender's ticket, and that symmetry is the point of asset inventory.

- Port knocking is obscurity with a real cost. It hides a door from casual scanning but protects nothing against anyone who can read the traffic that carries the sequence.

- I want to run this on my own Kali box against a VM I control, and write the sweep down as a checklist: default scan, full scan, read the web pages, version detection, banners, then UDP where the target points.

## Appendix: the tool sequence

- `nmap <target> - the default sweep of the 1,000 most common TCP ports; four answered.`
- `nmap -p- <target> - all 65,535 TCP ports; this is what showed the filtered control channel.`
- `curl http://<target> - the dashboard, read in the page source for the notice about the UDP beacon.`
- `nmap -sV -p 8080 <target> - service and version detection on the management interface.`
- `nc <target> 3000 - raw connection to read the comms daemon's banner.`
- `sudo nmap -sUVC -p 40311 <target> - UDP scan with version detection and default scripts; U for UDP, V for version, C for scripts.`
- `nmap -Pn -n -p 24 <target> && nmap -Pn -n -p 12 <target> && nmap -Pn -n -p 2026 <target> - the knock, strictly in order; -Pn skips host discovery and -n skips DNS so the sequence lands inside the window.`
- `nmap -p 1225 <target> - confirming the gated port opened for this address.`
- `nc <target> 1225 - the control channel, and the proof-of-access flag.`
