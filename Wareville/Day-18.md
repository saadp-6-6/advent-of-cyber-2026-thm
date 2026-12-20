# Advent of Cyber 2026 - Day 18: Homemade

## The alert

The SOC hall is running on generator power and an EDR alert has fired for unusual outbound network activity from WAREVILLE-DSKTP-007, a control-room technician's workstation. No antivirus alert came before it. That pair of facts is the case: something talked out of that machine, and nothing on the endpoint objected.

The room's answer is that nothing malicious was ever installed. Every tool in the chain already lived on the machine, signed by Microsoft, and used by IT every day for legitimate work. This is living off the land, and it is why a week of antivirus alerts across the fleet held zero hits right up to the blackout.

The investigation is log work, one stage at a time: how the command came to be run, what it fetched, where the fetched file landed, and what was registered so that it comes back after a reboot.

## Evidence

- LOLBAS is the catalogue of Windows binaries with documented abuse potential; GTFOBins is its Unix counterpart. The room's advice is the right one: nobody memorises it, you learn the shape of the abuse instead.

- Delivery was a town-wide "Winter Paid Leave Program" email, personalised for Marge Reeves with a link to a claim portal that asked her to verify she was human before she could see her payout confirmation.

- The CAPTCHA is the attack. The checkbox runs JavaScript that silently copies a PowerShell command to her clipboard, then swaps the page to "additional verification required" instructions. This is ClickFix: a fake human check that gets the visitor to paste and run the attacker's command herself, through the Run dialog, in her own user context.

- She was working as the local Administrator account, so the pasted command inherited administrative rights with no prompt and no elevation event to notice.

- Sysmon Event ID 1 showed powershell.exe with explorer.exe as its parent. That relationship is the fingerprint of a command pasted into the Run dialog rather than a script launched by a program. The arguments carried an encoded command, a hidden window and a no-profile switch.

- The encoded argument decoded from Base64 to UTF-16LE text: a DownloadString call wrapped in Invoke-Expression, or IEX. That fetches a script and runs it straight from memory, so the first stage never becomes a file for a scanner to read. Sysmon Event ID 3 confirmed the connection to the attacker's address.

- The second stage used certutil.exe, a certificate utility, with -urlcache -split -f to download the file. Sysmon showed the full picture across three events: the process created (ID 1), the connection made (ID 3), and the file written to C:\Windows\stage2.exe (ID 11).

- The room lists the other signed binaries that do the same job: bitsadmin.exe for background transfers, curl.exe for ordinary downloads, and mshta.exe, which can fetch and run content from a URL.

- Persistence was schtasks.exe registering a scheduled task with a name close to a legitimate Windows update process, triggered every time a user logs on, running as SYSTEM.

## Analysis

The whole room turns on one reframing. Signature-based antivirus answers the question "is this file known-bad", and every file in this chain is good. So the question has to become "is this trusted tool being used in a way it never is in this environment", which is a question about behaviour, context and sequence rather than about a hash.

The line the room draws most clearly is that a process name is not evidence. certutil.exe is genuinely used by sysadmins, and so are the three alternatives it names. What made this malicious was the combination: a signed certificate tool, given a web address, writing an executable into a Windows system directory, seconds after a hidden encoded PowerShell command reached the same host. Any one of those facts alone is noise. The triple is the finding.

ClickFix is worth dwelling on because it moves execution to the person. There is no exploit, no attachment and nothing malicious on the wire for a mail gateway to inspect, because the page only ever hands over text. The clipboard is the delivery mechanism and the Run dialog is the loader. Defensively that is partly a control problem, since technical staff do not need a script host, and partly a training problem, because "paste this and press enter" is now an attack shape rather than a support instruction.

The encoding is a delay, not protection. Base64 in a log is unreadable to a person scanning rows and opaque to naive string matching, which is exactly its job. It costs nothing to reverse, so the useful engineering move is to decode encoded arguments automatically and put the readable result in front of the analyst instead of leaving it as a manual step in a writeup.

The chain splits neatly into a memory-only first stage and a disk-based second. The first leaves nothing but log lines; the second lands a file, which is the one artefact a file scanner could have caught had it known what to look for. Buying that second stage through a signed downloader is what kept the whole thing quiet, and it is also the moment the attacker had to touch disk.

Persistence is a separate finding from execution and needs to be treated that way. A task named to look like a Windows update, running as SYSTEM at logon, survives a reboot and survives deleting the dropped file. Cleaning up the executable without removing the task leaves the machine compromised, waiting for the next logon.

What the room does not do is the incident response around it. There is no scoping of other hosts for the same task name or the same destination, no look at what stage2.exe actually does, and no containment step. Those are the next three questions in a real case, and the log chain is what makes them askable.

## MITRE ATT&CK mapping

| Technique | What it covers here |
| --- | --- |
| T1566.002 Phishing: Spearphishing Link | The personalised paid-leave email carrying the link to the fake claim portal. |
| T1204.004 User Execution: Malicious Copy and Paste | The fake CAPTCHA that puts a command on the clipboard and asks the visitor to run it. |
| T1059.001 Command and Scripting Interpreter: PowerShell | The encoded command, run from the Run dialog in the user's own context. |
| T1027.010 Obfuscated Files or Information: Command Obfuscation | Base64 to UTF-16LE, so the argument reads as noise in a log line or a string match. |
| T1105 Ingress Tool Transfer | The second stage pulled down from the attacker's host by a signed Windows utility. |
| T1218 System Binary Proxy Execution | Signed binaries doing the work: the scripting host for stage one, the certificate utility for stage two. |
| T1053.005 Scheduled Task/Job: Scheduled Task | Persistence registered at logon, running as SYSTEM. |
| T1036.005 Masquerading: Match Legitimate Name or Location | A task name built to pass as a Windows update, and a payload sitting in a system directory. |

My mapping, not a table the room gives.

## Verdict

The chain was invisible to the control that was watching, because nothing in it was a bad file. A clipboard, a signed scripting host, a signed certificate utility and the task scheduler took a workstation from a click to persistent access with no malware and no exploit.

Three of those four stages are activity somebody in that organisation performs legitimately every week, which is the point. Detection here depends on the sequence and the context, not on recognising a tool as forbidden.

The consolation is that the chain is loud in logs once you know its shape: a browser or explorer spawning a hidden, encoded PowerShell process; a certificate tool making an HTTP request; a file landing in a system directory; a task registered at logon running as SYSTEM. Each of those is a rule somebody can write.

## Solution

Answers as the room graded them. There is no flag question in this room.

1. What is the name of the project that catalogs known Windows LOLBins and their documented abuse techniques?
   - LOLBAS
2. Which process is the parent of powershell.exe in the Sysmon log?
   - explorer.exe
3. After decoding the Base64 command, what URL does the script attempt to download from?
   - http://179.197.236.7/update.ps1
4. Which PowerShell command did the attacker use to run the downloaded script directly in memory?
   - IEX
5. What certutil flag combination is being abused here to download a file instead of caching a certificate?
   - -urlcache -split -f
6. Where is the file written to disk as a result of the command?
   - C:\Windows\stage2.exe
7. What native Windows utility is used to establish persistence in this stage?
   - schtasks.exe
8. What user context does the scheduled task run as?
   - SYSTEM

## What I learned

- Signature antivirus answers "is this file known-bad". It cannot answer "is this tool being used normally", and this room lives entirely in that gap.

- A process name is not evidence. Parent, arguments and destination together are, and that triple is what a detection rule should be built from.

- Base64 is a delay rather than a disguise. Anything that reaches a log can be decoded, so decoding belongs in the pipeline and not in a manual review step.

- The user can be the loader. A fake verification page that asks you to paste and run is cheap, needs no exploit, and never sends a malicious file for a gateway to catch.

- Persistence is its own finding. Remove the dropped file and leave the task, and the machine is compromised again at the next logon.

- LOLBAS is the reading list I should work through slowly: not to memorise every binary, but to recognise the argument shapes that turn a signed tool into a weapon.

## Appendix: the tool sequence

- Event ID 1 (process creation) - powershell.exe, parent explorer.exe, arguments carrying an encoded command, a hidden window and a no-profile switch.
- CyberChef: From Base64, then Decode Text with UTF-16LE (1200) - the decoded argument is a DownloadString call wrapped in IEX.
- Event ID 3 (network connection) from the same process - confirms the script was actually fetched.
- Event ID 1 for certutil.exe with -urlcache -split -f and a URL - a certificate utility used as a downloader.
- Event ID 3 from certutil - the request out to the attacker host.
- Event ID 11 (file created) - C:\Windows\stage2.exe, matching the file on the attacker server.
- Event ID 1 filtered in the task log - schtasks.exe registering a task named close to a Windows update, triggered at logon, running as SYSTEM.
- The alternatives the room names for the download step: bitsadmin.exe, curl.exe, mshta.exe.
