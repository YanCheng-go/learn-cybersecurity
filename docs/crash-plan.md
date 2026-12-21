# One-month crash plan (10 hours a week)

This plan covers the course in 4 weeks: 20 sessions of 2 hours, about 40 hours in all. The full course takes about 400 hours, so this is a taster. You learn each idea once and do one hands-on task for it. The [full plan](../README.md) is the follow-up.

Do the [lab setup](setup.md) before session 1. It lists what to install and what to do on an Apple Silicon Mac.

Run every vulnerable app and attack lab in a local VM or a Docker container, never against systems you don’t own.

| Session | Week | Topic | Do this (2 h) |
|---|---|---|---|
| 1 | 1. Memory bugs | Threat models | Read [CS155 lecture 1](https://cs155.stanford.edu/lectures/01-intro.pdf). Write a one-page threat model of an app you use. |
| 2 | 1. Memory bugs | Stack overflows | [RPISEC/MBE](https://github.com/RPISEC/MBE#lecture-breakdown) lecture 4. Solve [OverTheWire Narnia](https://overthewire.org/wargames/narnia/) levels 0–2. |
| 3 | 1. Memory bugs | Defences | MBE lectures 9 (ASLR) and 11 (stack canaries). On [pwn.college Program Security](https://pwn.college/program-security/program-security/), solve one overflow without a canary, then try one with a canary. Note what breaks. |
| 4 | 1. Memory bugs | Heap bugs | [how2heap](https://github.com/shellphish/how2heap): read first_fit, then step through fastbin_dup with its “Debug Technique In Browser” link. |
| 5 | 1. Memory bugs | Fuzzing | [AFL++ tutorials](https://aflplus.plus/docs/tutorials/): fuzz a small C program until it crashes. |
| 6 | 2. Web | Browser security model | Read CS161 on [same-origin policy](https://textbook.cs161.org/web/sop.html) and [cookies](https://textbook.cs161.org/web/cookies.html). Start [Juice Shop](https://github.com/juice-shop/juice-shop) in Docker. |
| 7 | 2. Web | Cross-site scripting (XSS) | 3 [PortSwigger XSS labs](https://portswigger.net/web-security/cross-site-scripting), then the Juice Shop XSS challenges. |
| 8 | 2. Web | SQL injection | 3 [PortSwigger SQL injection labs](https://portswigger.net/web-security/sql-injection), then [DVWA](https://github.com/digininja/DVWA) SQL injection on low and medium. |
| 9 | 2. Web | CSRF and SSRF | 2 PortSwigger labs on each: [CSRF](https://portswigger.net/web-security/csrf), [SSRF](https://portswigger.net/web-security/ssrf). |
| 10 | 2. Web | Checkpoint | Solve 10 Juice Shop challenges rated 1 or 2 stars. |
| 11 | 3. Crypto and networks | Crypto basics | [Cryptography I](https://www.coursera.org/learn/crypto), week 1 videos. Encrypt and decrypt with AES-GCM using [pyca/cryptography](https://cryptography.io/en/latest/hazmat/primitives/aead/). |
| 12 | 3. Crypto and networks | TLS and certificates | Capture a TLS handshake in [Wireshark](https://www.wireshark.org/docs/) and follow it with [The Illustrated TLS 1.3 Connection](https://tls13.xargs.org/). Read a site’s certificate chain. |
| 13 | 3. Crypto and networks | Login security | [OWASP cheat sheets](https://cheatsheetseries.owasp.org): Authentication, Password Storage, OAuth 2.0. Hash passwords with [argon2](https://argon2-cffi.readthedocs.io/en/stable/). |
| 14 | 3. Crypto and networks | Network attacks | SEED [ARP lab](https://seedsecuritylabs.org/Labs_20.04/Networking/ARP_Attack/), then the [local DNS lab](https://seedsecuritylabs.org/Labs_20.04/Networking/DNS/DNS_Local/) if time allows. Watch the traffic in Wireshark. |
| 15 | 3. Crypto and networks | Checkpoint | Write one page of notes per topic from weeks 1–3, from memory, then check them. |
| 16 | 4. Electives and project | Elective taster 1 | Web (B): [Content Security Policy](https://portswigger.net/web-security/cross-site-scripting/content-security-policy) lab on PortSwigger. Or crypto (A): [Cryptopals set 1](https://cryptopals.com/sets/1). |
| 17 | 4. Electives and project | Elective taster 2 | Defence (F): write one [Sigma rule](https://sigmahq.io/docs/) and test it with an [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) test. Or blockchain (D): [Ethernaut](https://ethernaut.openzeppelin.com) levels 1–3. |
| 18 | 4. Electives and project | Final project: find | Threat-model Juice Shop or your own app. Find 3 real bugs. |
| 19 | 4. Electives and project | Final project: fix | Fix the 3 bugs, or write how to fix them. Check each fix holds. |
| 20 | 4. Electives and project | Final project: report | 2-page report: threat model, bugs, fixes, what you would test next. |

**How to pass:** finish both checkpoints (sessions 10 and 15) and the final report. That stands in for the 80% bar of the full course.

- [ ] Week 1 done
- [ ] Week 2 done, checkpoint passed
- [ ] Week 3 done, checkpoint passed
- [ ] Final report written
