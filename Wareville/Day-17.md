# Advent of Cyber 2026 - Day 17: Unwrap the evidence

## The alert

Wareville is still dark and McSkidy's SOC hall is running on a backup generator with a fuel gauge she would rather not look at. In the dark she recovered one file the bandits left behind on a machine at the power grid, and it is damaged: nothing will open it.

That file is the only lead. Somewhere inside it is what the SOC needs to switch the town's power back on, and the bandits were counting on nobody getting past the damage.

The room is file forensics with no exploit and no code: how a computer decides what a file actually is, why a file can be broken on purpose, how to repair it byte by byte, what it quietly remembers about itself, and what can be hidden inside it.

## Evidence

- A filename and its extension are labels anyone can change. Tools that need to know what a file really is read the first bytes instead, a signature called the magic bytes. The file command reports the type from those bytes, so a damaged signature makes it answer data, which is the system saying it has no idea.

- Signatures worth knowing by sight: JPEG begins FF D8 FF, PNG begins 89 50 4E 47 0D 0A 1A 0A, PDF begins 25 50 44 46, a Zip archive begins 50 4B 03 04. When one byte is missing, the readable text beside the hex is usually enough to work out what should be there.

- xxd prints a file as hex on the left and printable text on the right, which is how damage becomes visible. In the room's training file the first byte had been zeroed to 00 while the rest of the PDF signature survived, so the missing byte had to be 25.

- A hex editor writes bytes back in place. In hexedit the cursor starts on byte zero, typing a value overwrites the byte under it, Ctrl+X exits and Y saves. Nothing else in the file has to be touched.

- The real evidence was a JPEG whose signature had been wiped, which is why it reported itself as data. Restoring FF D8 FF was enough to make it open.

- exiftool reads the metadata a camera or phone writes into every picture, the EXIF block: Date/Time Original is the moment of capture, GPS Position is the place. The default output is in degrees, minutes and seconds, which maps reject, so -c "%.6f" gives decimal degrees, with south and west written as negative numbers.

- Once it opened, the file gave up its first clues: an operation name, OPERATION-BLACKOUT, a capture time of 2026:12:15 03:47:22, and a GPS position that resolves to London.

- strings pulls readable runs of text out of a binary. That is how the note inside the file surfaced, and the note named the control server 10.10.13.37.

- binwalk scans a file for the signatures of other files buried in it. It reported a Zip archive inside the image. The TIFF line above it is not a hidden file: that is the photo's own metadata, and telling the two apart is the actual skill.

- unzip extracts the embedded archive. The warning about extra bytes at the beginning is normal, it is the image data sitting in front of the archive. A locked archive needs the password supplied with -P.

- This archive was locked, and the password, bl4ck0ut, was hidden in the file's own readable text, which is why the room says to read that text carefully. With it, the note came out and named what has to be disabled before the town's power can come back: the grid lockout.

## Analysis

The whole case rests on one property: a file's identity lives in its bytes, not in its name. That cuts both ways. Three altered bytes can make a file refuse to open, and the same three bytes put back make it readable again. Nothing was encrypted and nothing was deleted. The file was made to look like junk, which is the cheapest concealment there is and the easiest to reverse once you stop believing the error message.

Repairing the signature is the least interesting step and the most instructive one. Every byte of the file was still there. A file that will not open is not a file that is gone, and the reflex to write an unopenable file off as lost evidence is exactly what the trick depends on. The forensic habit is to look at the bytes before drawing any conclusion from the failure.

Metadata is the part that should worry whoever hid the file. A camera writes the time, the device and often the location into the picture automatically, and nobody removes it by accident. Here it handed over the operation's name, when the file was made and a city. That is an operational-security failure rather than a technical one: the same file re-saved without EXIF would have left the investigation with a filename and nothing else.

Hiding a file inside a file works because most software stops reading at the end of the structure it understands. A JPEG decoder reads the image, finds the end marker and ignores everything after it. binwalk's job is to refuse that convention and scan for signatures instead, which is also why its output needs reading rather than trusting: the TIFF entry was the photo's own metadata, and only the Zip line was a concealed file.

The password sitting in the file's own text is the same mistake as the metadata, one layer down. Locking an archive is worth nothing if the key travels in the same envelope, and the room makes that point without stating it. An encrypted container is only as strong as where its key is kept, and a key beside the lock is no protection at all.

The limits are worth stating. This is forensics on one recovered file, not an investigation of a host. It says what the file contained and where the photo was taken. It says nothing about how the bandits reached the grid machine, what else they touched, or when. A real case would pair it with the host's logs and with the network capture from Day 15, because each answers a question the other cannot.

## MITRE ATT&CK mapping

| Technique | What it covers here |
| --- | --- |
| T1027 Obfuscated Files or Information | The damaged signature: the file was made unreadable on purpose rather than encrypted or destroyed. |
| T1027.009 Embedded Payloads | The Zip archive carried inside a JPEG, invisible to anything that reads the image and stops at its end. |
| T1560.001 Archive via Utility | A standard zip tool used to pack and lock the material they wanted to keep out of sight. |
| T1552.001 Unsecured Credentials: Credentials In Files | The archive password stored in the file's own readable text. The same technique, read in reverse by the defender. |
| T1489 Service Stop | The effect behind the evidence: the grid lockout that has to be disabled before the power can come back. |

My mapping, not a table the room gives.

## Verdict

The file was broken on purpose, and it was broken badly. Three damaged bytes kept nobody out for long, and everything the bandits wanted out of sight was still inside: a name, a time, a place, a server address, and the step needed to undo the blackout.

Each layer of concealment arrived with its own key attached. The camera wrote the time and the location. The note sat in the file as plain text. The password to the locked archive was in the same file as the archive. None of that had to be given away, and all of it was.

The lesson for the town runs the other way from the attack. An unopenable file is a reason to look closer, not a reason to give up, and every tool needed to look closer is standard, free and already installed on the SOC's machines.

## Solution

Answers as the room graded them.

1. What does the file command report for the damaged evidence?
   - data
2. What is the file's actual type, once you know what to look for?
   - jpeg
3. What magic byte signature did you restore to repair it?
   - ff d8 ff
4. What operation name did the file give up?
   - OPERATION-BLACKOUT
5. What original date and time does the file record?
   - 2026:12:15 03:47:22
6. Reading the GPS position, which city was the photo taken in?
   - london
7. What type of hidden file does binwalk report inside the image?
   - zip
8. What is the password that unlocks the hidden archive?
   - bl4ck0ut
9. What control server does the note inside the file name?
   - 10.10.13.37
10. What has to be disabled before the town's power can be restored?
   - grid lockout

## What I learned

- A file is its bytes, not its name. Trusting the header and not the extension is the correct default, and it is also why a deliberately broken file still gives itself away.

- An unopenable file is evidence, not a dead end. Once the damage is visible in hex, repairing a header is a two-minute job.

- Metadata is written by default and forgotten by default. Time, device and location travel with a photo unless someone deliberately strips them, and attackers forget to.

- Hiding one file in another exploits a reader's assumption that a file ends where its structure ends. Scanning for signatures beats trusting a reader's silence.

- A locked archive whose password sits in the same file is not locked. Where the key lives matters more than how strong the lock is.

- I want the follow-on: the same examination against a file with its metadata stripped, and doing the whole workflow from the command line on my own box so the method is mine rather than the room's click path.

## Appendix: the tool sequence

- `file <evidence> reported data, which meant the signature matched nothing.`
- `xxd <evidence> | head -2 printed the first bytes as hex and text, which is where the damage showed.`
- `hexedit <evidence> wrote the missing signature bytes back in place, then Ctrl+X and Y to save.`
- `exiftool <photo>, then exiftool -c "%.6f" -GPSPosition <photo> for decimal coordinates a map accepts.`
- `strings <photo> pulled the readable text out of the binary, and the note was in it.`
- `binwalk <photo> reported the embedded Zip archive.`
- `unzip <photo>, then unzip -P <password> <photo> once the archive turned out to be locked.`
