# One-month crash plan (10 hours a week)

This plan covers the course in 4 weeks: 20 sessions of 2 hours, about 40 hours in all. The full course takes about 400 hours, so this is a taster. You learn each idea once and do one hands-on task for it. The [full plan](../README.md) is the follow-up.

Run every vulnerable app and attack lab in a local VM or a Docker container, never against systems you don’t own.

| Session | Week | Topic | Do this (2 h) |
|---|---|---|---|
| 1 | 1. Memory bugs | Threat models | Read CS155 lecture 1. Write a one-page threat model of an app you use. |
| 2 | 1. Memory bugs | Stack overflows | RPISEC/MBE stack-overflow lecture. Solve OverTheWire Narnia levels 0–2. |
| 3 | 1. Memory bugs | Defences | MBE lecture on mitigations. Run one exploit with ASLR and stack canaries off, then on, and note what breaks. |
| 4 | 1. Memory bugs | Heap bugs | how2heap: first_fit and fastbin_dup, step through in gdb. |
| 5 | 1. Memory bugs | Fuzzing | AFL++ quick start: fuzz a small C program until it crashes. |
| 6 | 2. Web | Browser security model | Learn same-origin policy and cookies. Start Juice Shop in Docker. |
| 7 | 2. Web | Cross-site scripting (XSS) | 3 PortSwigger XSS labs, then the Juice Shop XSS challenges. |
| 8 | 2. Web | SQL injection | 3 PortSwigger SQL injection labs, then DVWA SQL injection on low and medium. |
| 9 | 2. Web | CSRF and SSRF | 2 PortSwigger labs on each. |
| 10 | 2. Web | Checkpoint | Solve 10 Juice Shop challenges rated 1 or 2 stars. |
| 11 | 3. Crypto and networks | Crypto basics | Cryptography I, week 1 videos. Encrypt and decrypt with AES-GCM using pyca/cryptography. |
| 12 | 3. Crypto and networks | TLS and certificates | Capture a TLS handshake in Wireshark. Read a site’s certificate chain. |
| 13 | 3. Crypto and networks | Login security | OWASP cheat sheets: Authentication, Password Storage, OAuth. Hash passwords with argon2. |
| 14 | 3. Crypto and networks | Network attacks | ARP and DNS spoofing between two lab VMs, watched in Wireshark. |
| 15 | 3. Crypto and networks | Checkpoint | Write one page of notes per topic from weeks 1–3, from memory, then check them. |
| 16 | 4. Electives and project | Elective taster 1 | Web (B): Content Security Policy lab on PortSwigger. Or crypto (A): Cryptopals set 1. |
| 17 | 4. Electives and project | Elective taster 2 | Defence (F): write one Sigma rule and test it with an Atomic Red Team test. Or blockchain (D): Ethernaut levels 1–3. |
| 18 | 4. Electives and project | Final project: find | Threat-model Juice Shop or your own app. Find 3 real bugs. |
| 19 | 4. Electives and project | Final project: fix | Fix the 3 bugs, or write how to fix them. Check each fix holds. |
| 20 | 4. Electives and project | Final project: report | 2-page report: threat model, bugs, fixes, what you would test next. |

**How to pass:** finish both checkpoints (sessions 10 and 15) and the final report. That stands in for the 80% bar of the full course.

- [ ] Week 1 done
- [ ] Week 2 done, checkpoint passed
- [ ] Week 3 done, checkpoint passed
- [ ] Final report written
