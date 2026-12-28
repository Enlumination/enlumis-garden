---
{"dg-publish":true,"dg-path":"Projects/IT Projects.md","permalink":"/projects/it-projects/","noteIcon":"","updated":"2026-12-28T01:12:26.943-06:00","dg-note-properties":{}}
---

# IT Projects

Short write-ups of things I've built and fixed at home. Each one covers what happened, how I worked it out, and what I'd do next time.

## The Desktop That Froze at Login

- **Problem:** My Linux desktop kept freezing and crashing at login. Backups were piling up too.
- **What I found:** The desktop environment was only the victim. It was waiting on a network drive that never answered. The file server was up, but my desktop was sending local traffic through a VPN exit node, and the server refused connections arriving that way.
- **Fix:** Turned off the exit node and rebooted, then restored my desktop layout from a backup.
- **Lesson:** The program that crashes isn't always the one that's broken. Check the path the traffic takes.

## The Web Page That Wouldn't Connect

- **Problem:** My file server's admin page worked over HTTP, but HTTPS said "unable to connect."
- **What I found:** It wasn't a certificate warning, which was the clue. Nothing was listening on the HTTPS port at all. Every certificate had expired, so the server had quietly turned HTTPS off.
- **Fix:** Created and installed a new certificate, then confirmed the port was listening again.
- **Lesson:** Read the exact error. "Unable to connect" and "not secure" are two different problems.

## An Isolated Security Lab

- **Goal:** Practice ethical hacking for class without putting my home network at risk.
- **What I built:** A Kali Linux VM on one computer and a deliberately vulnerable VM on another, joined only by an encrypted WireGuard tunnel. A firewall passes lab traffic and drops the rest, and Kali can only reach an approved list of websites.
- **What went wrong:** On my first attempt, forwarding came on but the firewall rules hadn't loaded. I caught it, fixed it, and loaded the rules first the second time.
- **Lesson:** "Isolated" is something you test, not something you assume.

## Rescuing an Old Family PC

- **Goal:** Save the photos and documents from an old Windows 7 computer.
- **What I did:** Copied everything worth keeping with a Python script that recorded a checksum for each file, then read every copy back and compared it.
- **Result:** 82,266 files (36.4 GB) recovered with no errors.
- **Lesson:** A finished copy isn't a verified copy.

---

I used AI to help write scripts and troubleshoot some of these. There's more on how I do that on [[enlumis-garden/Resources/About Me\|About Me]].
