# Self-study cybersecurity certificate

## Overview

Finish 3 courses in 9 to 12 months: the core course plus 2 electives. Each course runs 10 weeks at 10 to 15 hours a week, and you pass it at 80% or higher.

The structure copies [Stanford’s Cybersecurity Graduate Certificate](https://online.stanford.edu/programs/cybersecurity-graduate-certificate): one required course (CS155, Computer and Network Security) plus two security electives, each passed with a B or better. This summary is from memory and not checked against the live page.

**Before you start:** be comfortable in C and Python, and know basic operating systems (processes, memory), basic networking (TCP/IP, HTTP) and basic probability.

| Part of each course | Weight |
|---|---|
| Weekly problem sets | 40% |
| Hands-on labs | 40% |
| Final project | 20% |

## Core course: Computer and Network Security

Everyone takes this course first. It covers how software, the web and networks get attacked, and how each defence works. Material: [Stanford CS155](https://cs155.stanford.edu), [pwn.college](https://pwn.college) and [OverTheWire](https://overthewire.org/wargames/).

| Week | Topic | Study: CS155 Spring 2026 slides and CS161 textbook | Lab or project |
|---|---|---|---|
| 1 | Threat models, attack surface | [CS155 L1 Course overview](https://cs155.stanford.edu/lectures/01-intro.pdf) · [CS161 ch. 1 Security principles](https://textbook.cs161.org/principles/principles.html) | — |
| 2 | Memory bugs: buffer overflows, return-oriented programming (ROP), heap attacks | [CS155 L2 Control hijacking attacks](https://cs155.stanford.edu/lectures/02-ctrl-hijacking.pdf) · [CS161 ch. 2 x86 and the call stack](https://textbook.cs161.org/memory-safety/x86.html) · [ch. 3 Memory-safety vulnerabilities](https://textbook.cs161.org/memory-safety/vulnerabilities.html) | Lab 1: write a buffer-overflow exploit ([how2heap](https://github.com/shellphish/how2heap), [RPISEC MBE](https://github.com/RPISEC/MBE)) |
| 3 | Defences: random memory layout (ASLR), stack canaries, sandboxing, least privilege | [CS155 L3 Control hijacking defences](https://cs155.stanford.edu/lectures/02a-ctrl-hijacking.pdf) · [L5 Security principles and OS security](https://cs155.stanford.edu/lectures/04-principles_os_sec.pdf) · [L6 Isolation and sandboxing](https://cs155.stanford.edu/lectures/05-isolation.pdf) · [CS161 ch. 4 Mitigations](https://textbook.cs161.org/memory-safety/mitigations.html) | — |
| 4 | Finding bugs: fuzzing, static analysis | [CS155 L4 slides (guest lecture)](https://cs155.stanford.edu/lectures/brandon.pdf) · [AFL++ docs](https://github.com/AFLplusplus/AFLplusplus) | Fuzz a small C program |
| 5 | Web attacks: same-origin policy, cross-site scripting (XSS), cross-site request forgery (CSRF), SQL injection | [CS155 L8 Web security model](https://cs155.stanford.edu/lectures/08-web.pdf) · [L9 Web attacks](https://cs155.stanford.edu/lectures/09-web-attacks.pdf) · [L10 Web defences](https://cs155.stanford.edu/lectures/19-web-defenses.pdf) · CS161 [ch. 19 Same-origin policy](https://textbook.cs161.org/web/sop.html), [ch. 22 XSS](https://textbook.cs161.org/web/xss.html), [ch. 21 CSRF](https://textbook.cs161.org/web/csrf.html), [ch. 17 SQL injection](https://textbook.cs161.org/web/sqli.html) | Lab 2: attack a vulnerable web app ([PortSwigger](https://portswigger.net/web-security), [Juice Shop](https://github.com/juice-shop/juice-shop)) |
| 6 | Crypto basics, TLS, certificates | [CS155 L11 Cryptography overview](https://cs155.stanford.edu/lectures/07-crypto.pdf) · [L12 HTTPS: goals and pitfalls](https://cs155.stanford.edu/lectures/12-https.pdf) · CS161 [ch. 5 Intro to crypto](https://textbook.cs161.org/crypto/intro.html), [ch. 13 Certificates](https://textbook.cs161.org/crypto/certificates.html), [ch. 31 TLS](https://textbook.cs161.org/network/tls.html) | — |
| 7 | Login security: passwords, multi-factor authentication (MFA), OAuth and OIDC | [CS161 ch. 14 Passwords](https://textbook.cs161.org/crypto/passwords.html) · [OWASP Cheat Sheets](https://cheatsheetseries.owasp.org): Authentication, Password Storage, OAuth 2.0. CS155 has no lecture on this topic. | — |
| 8 | Network attacks: DNS, BGP, denial of service, firewalls | [CS155 L14 Internet protocols](https://cs155.stanford.edu/lectures/13-internet-protocols.pdf) · [L15 Internet security](https://cs155.stanford.edu/lectures/14-dos-more-ip.pdf) · [L16 DoS and network defences](https://cs155.stanford.edu/lectures/15-dos-defense.pdf) · CS161 [ch. 26 ARP](https://textbook.cs161.org/network/arp.html), [ch. 29 BGP](https://textbook.cs161.org/network/bgp.html), [ch. 32 DNS](https://textbook.cs161.org/network/dns.html), [ch. 34 DoS](https://textbook.cs161.org/network/dos.html), [ch. 35 Firewalls](https://textbook.cs161.org/network/firewalls.html) | Lab 3: sniff and spoof traffic |
| 9 | Malware, phone security, side channels | [CS155 L7 Hardware and microarchitecture security](https://cs155.stanford.edu/lectures/06-processor.pdf) · [CS161 ch. 38 Malware](https://textbook.cs161.org/network/malware.html) | — |
| 10 | Privacy, secure design review | [CS155 L17 Privacy, anonymity and censorship](https://cs155.stanford.edu/lectures/18-privacy.pdf) · [L18 Security of AI systems](https://cs155.stanford.edu/lectures/20-AI-security.pdf) · [CS161 ch. 39 Anonymity and Tor](https://textbook.cs161.org/network/tor.html) · [OWASP Threat Modeling cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html) | Final project: threat model and fixes for a real app |

## Electives (pick 2)

For building products, pick A and B. For a defence or operations role, pick C and F. Elective F is an extra I added; it is not modelled on a Stanford course.

| Elective | What it covers | Final project | Free course material |
|---|---|---|---|
| A. Applied cryptography | Ciphers, message integrity (MACs), public-key crypto, signatures, key exchange | Break a weak protocol, then fix it | Dan Boneh’s [Cryptography I](https://www.coursera.org/learn/crypto) (Coursera) |
| B. Web security | Browser security model, Content Security Policy, sessions, server-side request forgery (SSRF), supply-chain attacks | Security audit of an open-source web app | [Stanford CS253](https://web.stanford.edu/class/cs253/), [PortSwigger Web Security Academy](https://portswigger.net/web-security) |
| C. Network and infrastructure security | TLS in depth, VPNs, zero trust, intrusion detection | Find the attacks in a packet capture | Zeek and Suricata docs, Wireshark labs |
| D. Blockchain security | Consensus, smart-contract bugs, wallets | Exploit a vulnerable smart contract | Ethernaut, Damn Vulnerable DeFi |
| E. Secure software | Code review, threat modelling, software bill of materials (SBOM), secure build pipelines | Add security checks to a build pipeline | OWASP ASVS, SLSA |
| F. Defence and incident response | Logging, detection rules, incident handling, cloud access control (IAM) | Run a mock incident from first alert to report | MITRE ATT&CK, Sigma rules |

## Learning materials by course

Each course has lectures to watch, a book to read alongside, and a place to practise. Every link opened on 2026-12-21, and all of them are free except where the table says paid.

| Course | Kind | Material |
|---|---|---|
| Core | Lectures | [Stanford CS155 slides and projects](https://cs155.stanford.edu) |
| Core | Lectures | [MIT 6.5660 Computer Systems Security, 2026](https://css.csail.mit.edu/6.5660/2026/) (papers and labs) |
| Core | Book | [Berkeley CS161 textbook](https://textbook.cs161.org), short and covers the whole core |
| Core | Book | [Security Engineering, Ross Anderson](https://www.cl.cam.ac.uk/~rja14/book.html), for depth |
| Core | Practice | [pwn.college](https://pwn.college), [OverTheWire](https://overthewire.org/wargames/) |
| A. Cryptography | Lectures | [Cryptography I, Dan Boneh](https://www.coursera.org/learn/crypto) (Coursera, free to audit) |
| A. Cryptography | Book | [A Graduate Course in Applied Cryptography, Boneh and Shoup](https://toc.cryptobook.us) |
| A. Cryptography | Practice | [Cryptopals](https://cryptopals.com), [CryptoHack](https://cryptohack.org) |
| B. Web security | Lectures | [Stanford CS253](https://web.stanford.edu/class/cs253/), last run Fall 2021: the basics hold, so use PortSwigger for newer attacks |
| B. Web security | Reference | [OWASP Top 10](https://owasp.org/Top10/), [MDN Web security](https://developer.mozilla.org/en-US/docs/Web/Security) |
| B. Web security | Book | The Tangled Web, Michal Zalewski (paid) |
| B. Web security | Practice | [PortSwigger Web Security Academy](https://portswigger.net/web-security) |
| C. Network security | Book | Berkeley CS161 textbook, network chapters (link above) |
| C. Network security | Reference | [Wireshark docs](https://www.wireshark.org/docs/), [Zeek docs](https://docs.zeek.org), [Suricata docs](https://docs.suricata.io) |
| C. Network security | Practice | [Malware-Traffic-Analysis exercises](https://www.malware-traffic-analysis.net/training-exercises.html) |
| D. Blockchain | Lectures | [Stanford CS251](https://cs251.stanford.edu) |
| D. Blockchain | Reference | [Solidity security considerations](https://docs.soliditylang.org/en/latest/security-considerations.html) |
| D. Blockchain | Practice | [Ethernaut](https://ethernaut.openzeppelin.com), [Damn Vulnerable DeFi](https://www.damnvulnerabledefi.xyz) |
| E. Secure software | Book | [Building Secure and Reliable Systems, Google](https://sre.google/books/) |
| E. Secure software | Reference | [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/), [OWASP Cheat Sheets](https://cheatsheetseries.owasp.org), [Threat Modeling cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html), [SLSA](https://slsa.dev) |
| E. Secure software | Book | Threat Modeling: Designing for Security, Adam Shostack (paid) |
| F. Defence | Reference | [MITRE ATT&CK](https://attack.mitre.org), [Sigma docs](https://sigmahq.io/docs/) |
| F. Defence | Guide | [NIST SP 800-61r3, incident response](https://csrc.nist.gov/pubs/sp/800/61/r3/final) |
| F. Defence | Practice | [CyberDefenders](https://cyberdefenders.org) blue-team labs |

## YouTube videos

Picked by title, channel and description, not watched end to end. Every link was live on 2026-12-21.

| Course | Videos |
|---|---|
| Core, all weeks | [MIT 6.858 Computer Systems Security, Fall 2014](https://www.youtube.com/playlist?list=PLUl4u3cNGP62K2DjQLRxDNRi0z2IRWnNh) (MIT OpenCourseWare, full course) |
| Core, week 1 | [Lectures 1-2: Security Principles, x86 Assembly](https://www.youtube.com/watch?v=2IluqgnUdI4) (Berkeley CS161, Fall 2025)<br>[Introduction, Threat Models](https://www.youtube.com/watch?v=GqmQg-cszw4) (MIT 6.858) |
| Core, week 2 | [Lectures 3-4: Memory Safety Vulnerabilities](https://www.youtube.com/watch?v=CqAOqTA54IA) (Berkeley CS161, Fall 2025)<br>[Smashing the Stack](https://www.youtube.com/watch?v=PVx1hUlMxtQ) (pwn.college)<br>[Binary Exploitation / Memory Corruption](https://www.youtube.com/playlist?list=PLhixgUqwRTjxglIswKp9mpkfPNfHkzyeN) (LiveOverflow, playlist) |
| Core, week 3 | [Lecture 5: Mitigating Memory Safety Vulnerabilities](https://www.youtube.com/watch?v=Xw-CXkkOFHU) (Berkeley CS161, Fall 2025)<br>[Stack Canaries](https://www.youtube.com/watch?v=55zWlEFflgE) (pwn.college)<br>[ASLR](https://www.youtube.com/watch?v=SBqERAbDdAk) (pwn.college) |
| Core, week 4 | [How to install and use AFLplusplus to fuzz a simple C program](https://www.youtube.com/watch?v=9wRVo0kYSlc) (Fuzzing_in - Hardik Shah) |
| Core, week 5 | [XSS, UI Attacks, SQL Injection, and CAPTCHAs](https://www.youtube.com/watch?v=kpDO9QrZRoo) (Berkeley CS161, Fall 2025)<br>[Lecture 04: Cross-Site Request Forgery, Same Origin Policy](https://www.youtube.com/watch?v=0-q69vAYSwo) (Stanford CS253) |
| Core, week 6 | [Lecture 6: Intro to Cryptography](https://www.youtube.com/watch?v=PRkCpVt34ig) (Berkeley CS161, Fall 2025)<br>[TLS Handshake Explained](https://www.youtube.com/watch?v=86cQJ0MMses) (Computerphile) |
| Core, week 7 | [OAuth 2.0 and OpenID Connect (in plain English)](https://www.youtube.com/watch?v=996OiexHze0) (OktaDev, 2018, so some details are dated) |
| Core, week 8 | [BGP, TCP, UDP, and TLS](https://www.youtube.com/watch?v=GEzJo3yGw6E) (Berkeley CS161, Fall 2025)<br>[DNS and DNSSEC](https://www.youtube.com/watch?v=tCwZtUR1gww) (Berkeley CS161, Fall 2025)<br>[How ARP Poisoning Works](https://www.youtube.com/watch?v=cVTUeEoJgEg) (Chris Greer, for Lab 3) |
| Core, week 9 | [Spectre & Meltdown](https://www.youtube.com/watch?v=I5mRwzVvFGE) (Computerphile, side channels) |
| Core, week 10 | [Threat Modeling and The Four Question Framework](https://www.youtube.com/watch?v=-OBgxD_Zhdw) (Adam Shostack) |
| A. Cryptography | [Introduction to Cryptography, lecture 1](https://www.youtube.com/watch?v=2aHkqB2-46k) (Christof Paar; the rest are on the same channel) |
| B. Web security | [CS 253 Web Security](https://www.youtube.com/playlist?list=PL1y1iaEtjSYiiSGVlL1cHsXN_kvJOOhu-) (Stanford, full course) |
| C. Network security | [Practical TLS](https://www.youtube.com/playlist?list=PLIFyRwBY_4bTwRX__Zn4-letrtpSj1mzY) (Practical Networking, playlist)<br>[Catch a MiTM ARP Poison Attack with Wireshark](https://www.youtube.com/watch?v=Evb1x3FJjEo) (Chris Greer) |
| D. Blockchain | [Smart Contract Audits, Security, and DeFi FULL Course](https://www.youtube.com/watch?v=pUWmJ86X_do) (Patrick Collins) |
| F. Defence | [Atomic Red Team Tutorial: Executing Atomic Test w/ Invoke-Atomic](https://www.youtube.com/watch?v=7guUoRQEEiE) (Red Canary, a Zscaler company)<br>[Detection Engineering with SIGMA Rule](https://www.youtube.com/watch?v=vnlF4nZ2AL4) (Arda Büyükkaya) |

## GitHub repos by course

Every repo below was checked on GitHub on 2026-12-21: each one exists and none is archived. Star counts are rounded. Only use the deliberately vulnerable apps on your own machine or in a lab VM.

| Course | Repo | Stars | Use it for |
|---|---|---|---|
| Core | [RPISEC/MBE](https://github.com/RPISEC/MBE) | 6.1k | Full binary-exploitation course with labs (last updated 2021, still sound) |
| Core | [shellphish/how2heap](https://github.com/shellphish/how2heap) | 9.0k | Heap exploitation techniques, week 2 |
| Core | [pwncollege/dojo](https://github.com/pwncollege/dojo) | 0.5k | Code behind pwn.college; host your own practice challenges |
| Core | [AFLplusplus/AFLplusplus](https://github.com/AFLplusplus/AFLplusplus) | 7.0k | Fuzzer for the week 4 lab |
| Core | [google/oss-fuzz](https://github.com/google/oss-fuzz) | 13.0k | Real fuzzing setups to learn from |
| Core, B | [juice-shop/juice-shop](https://github.com/juice-shop/juice-shop) | 14.8k | Modern vulnerable web app, Lab 2 |
| Core, B | [digininja/DVWA](https://github.com/digininja/DVWA) | 14.2k | Classic vulnerable web app with difficulty levels |
| B | [WebGoat/WebGoat](https://github.com/WebGoat/WebGoat) | 9.5k | Guided web-security lessons |
| B | [OWASP/wstg](https://github.com/OWASP/wstg) | 10.7k | Web Security Testing Guide, the audit checklist for the project |
| B | [swisskyrepo/PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) | 83.7k | Payload reference for each attack class |
| B | [Hacker0x01/hacker101](https://github.com/Hacker0x01/hacker101) | 14.7k | Free web-security video course |
| A | [sobolevn/awesome-cryptography](https://github.com/sobolevn/awesome-cryptography) | 7.2k | Curated crypto reading and tools |
| A | [pyca/cryptography](https://github.com/pyca/cryptography) | 7.9k | Python crypto library for hands-on exercises |
| C | [zeek/zeek](https://github.com/zeek/zeek) | 8.4k | Network traffic analysis |
| C | [OISF/suricata](https://github.com/OISF/suricata) | 7.1k | Intrusion detection engine |
| D | [OpenZeppelin/ethernaut](https://github.com/OpenZeppelin/ethernaut) | 2.4k | Smart-contract hacking wargame |
| D | [theredguild/damn-vulnerable-defi](https://github.com/theredguild/damn-vulnerable-defi) | 1.4k | DeFi exploit challenges |
| D | [crytic/building-secure-contracts](https://github.com/crytic/building-secure-contracts) | 2.5k | Guidelines for secure smart contracts |
| E | [OWASP/ASVS](https://github.com/OWASP/ASVS) | 3.9k | App security requirements checklist |
| E | [OWASP/CheatSheetSeries](https://github.com/OWASP/CheatSheetSeries) | 34.6k | Short how-tos for each defence |
| E | [slsa-framework/slsa](https://github.com/slsa-framework/slsa) | 2.0k | Supply-chain security levels |
| E | [ossf/scorecard](https://github.com/ossf/scorecard) | 6.0k | Automated security score for a repo |
| F | [SigmaHQ/sigma](https://github.com/SigmaHQ/sigma) | 11.8k | Detection rules |
| F | [redcanaryco/atomic-red-team](https://github.com/redcanaryco/atomic-red-team) | 13.0k | Small attack simulations to test detections |
| F | [mitre-attack/attack-navigator](https://github.com/mitre-attack/attack-navigator) | 2.5k | Map your detection coverage on ATT&CK |
| All | [ctf-wiki/ctf-wiki](https://github.com/ctf-wiki/ctf-wiki) | 9.8k | Wiki of CTF (capture-the-flag) techniques |
| All | [sbilly/awesome-security](https://github.com/sbilly/awesome-security) | 15.3k | General security resource list |

## Progress checklist

- [ ] Prerequisites checked
- [ ] Core: Lab 1, buffer-overflow exploit
- [ ] Core: Lab 2, web attacks
- [ ] Core: Lab 3, network sniffing and spoofing
- [ ] Core: final project, score 80% or higher
- [ ] First elective picked
- [ ] First elective: final project, score 80% or higher
- [ ] Second elective picked
- [ ] Second elective: final project, score 80% or higher

## One-month crash plan (10 hours a week)

This plan covers the course in 4 weeks: 20 sessions of 2 hours, about 40 hours in all. The full course takes about 400 hours, so this is a taster. You learn each idea once and do one hands-on task for it. The full plan above is the follow-up.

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
