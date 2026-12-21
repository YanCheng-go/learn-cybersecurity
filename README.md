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

## Elective study plans

Each elective runs 10 weeks, like the core course. Paid books are marked; everything else is free.

### A. Applied cryptography

Cryptography I covers weeks 1–7, and the CS161 chapters back it up. Serious Cryptography (paid) covers the newer topics, TLS 1.3 and post-quantum crypto.

| Week | Topic | Study | Practice |
|---|---|---|---|
| 1 | One-time pad, stream ciphers | [Cryptography I](https://www.coursera.org/learn/crypto) week 1 · [CS161 ch. 5 Intro to crypto](https://textbook.cs161.org/crypto/intro.html) · [Paar lectures](https://www.youtube.com/playlist?list=PL-K1x3gwG7WICDmZHHHMX401AqOUBjpRz) 1–3 | [Cryptopals](https://cryptopals.com) set 1 |
| 2 | Block ciphers, AES, modes | Cryptography I week 2 · [CS161 ch. 6 Symmetric-key crypto](https://textbook.cs161.org/crypto/symmetric.html) | Cryptopals set 2 |
| 3 | Hashes, MACs | Cryptography I week 3 · [CS161 ch. 7 Hashes](https://textbook.cs161.org/crypto/hashes.html), [ch. 8 MACs](https://textbook.cs161.org/crypto/macs.html) | [CryptoHack](https://cryptohack.org) hash challenges |
| 4 | Authenticated encryption, padding oracles | Cryptography I week 4 | Cryptopals set 3 |
| 5 | Randomness, key derivation | [CS161 ch. 9 Random number generators](https://textbook.cs161.org/crypto/prng.html) | Encrypt with AES-GCM and derive keys with HKDF in [pyca/cryptography](https://github.com/pyca/cryptography) |
| 6 | Diffie-Hellman key exchange | Cryptography I week 5 · [CS161 ch. 10](https://textbook.cs161.org/crypto/key-exchange.html) | CryptoHack Diffie-Hellman challenges |
| 7 | Public-key encryption, RSA | Cryptography I week 6 · [CS161 ch. 11](https://textbook.cs161.org/crypto/public-key.html) | CryptoHack RSA challenges |
| 8 | Signatures, certificates | [CS161 ch. 12 Signatures](https://textbook.cs161.org/crypto/signatures.html), [ch. 13 Certificates](https://textbook.cs161.org/crypto/certificates.html) | Read a site’s certificate chain with `openssl s_client` |
| 9 | TLS 1.3, post-quantum crypto | [Serious Cryptography, 2nd ed.](https://www.oreilly.com/library/view/serious-cryptography-2nd/9781098182472/) (paid, 2024) · [Real-World Cryptography](https://www.oreilly.com/library/view/real-world-cryptography/9781617296710/) (paid) | — |
| 10 | Final project | [CS161 ch. 15 Case studies](https://textbook.cs161.org/crypto/case-studies.html) · [Boneh–Shoup book](https://toc.cryptobook.us) for depth | Break a weak protocol, then fix it |

### B. Web security

PortSwigger’s free labs carry this elective. CS253 last ran in 2021, so Hoffman’s 2024 book (paid) covers what came after, such as APIs and GraphQL.

| Week | Topic | Study | Practice |
|---|---|---|---|
| 1 | HTTP and the browser security model | [CS161 ch. 18 Intro to the web](https://textbook.cs161.org/web/intro.html) · [CS253](https://web.stanford.edu/class/cs253/) early lectures | Start [Juice Shop](https://github.com/juice-shop/juice-shop) in Docker |
| 2 | Same-origin policy, CORS | [CS161 ch. 19](https://textbook.cs161.org/web/sop.html) · [MDN Web security](https://developer.mozilla.org/en-US/docs/Web/Security) | PortSwigger CORS labs |
| 3 | Cookies, sessions, authentication | [CS161 ch. 20](https://textbook.cs161.org/web/cookies.html) | PortSwigger authentication labs |
| 4 | XSS, Content Security Policy | [CS161 ch. 22](https://textbook.cs161.org/web/xss.html) | PortSwigger XSS labs |
| 5 | CSRF, clickjacking | [CS161 ch. 21 CSRF](https://textbook.cs161.org/web/csrf.html), [ch. 23 UI attacks](https://textbook.cs161.org/web/ui-attacks.html) | PortSwigger CSRF and clickjacking labs |
| 6 | Injection: SQL, command, template | [CS161 ch. 17](https://textbook.cs161.org/web/sqli.html) | PortSwigger SQL injection labs · [DVWA](https://github.com/digininja/DVWA) |
| 7 | SSRF, broken access control | [Bug Bounty Bootcamp](https://www.oreilly.com/library/view/bug-bounty-bootcamp/9781098129088/) (paid) | PortSwigger SSRF and access-control labs |
| 8 | APIs, GraphQL, JWT | [Web Application Security, 2nd ed.](https://www.oreilly.com/library/view/web-application-security/9781098143923/) (paid, 2024) | PortSwigger API and JWT labs |
| 9 | OWASP Top 10 review, supply chain | [OWASP Top 10](https://owasp.org/Top10/) · [PortSwigger videos](https://www.youtube.com/@PortSwiggerTV) | Solve 15 Juice Shop challenges |
| 10 | Final project | [OWASP WSTG](https://github.com/OWASP/wstg) as the checklist | Security audit of an open-source web app |

### C. Network and infrastructure security

The CS161 network chapters cover the theory, and Zeek and Suricata are the tools. Zero Trust Networks (paid, 2024) covers modern network design.

| Week | Topic | Study | Practice |
|---|---|---|---|
| 1 | Networking basics, packet capture | [CS161 ch. 25](https://textbook.cs161.org/network/intro.html) · [Practical Packet Analysis, 3rd ed.](https://www.oreilly.com/library/view/practical-packet-analysis/9781492020356/) (paid, 2017) | Capture and read your own traffic in [Wireshark](https://www.wireshark.org/docs/) |
| 2 | Local attacks: ARP, DHCP | [CS161 ch. 26 ARP](https://textbook.cs161.org/network/arp.html), [ch. 27 DHCP](https://textbook.cs161.org/network/dhcp.html) | ARP spoofing between two lab VMs |
| 3 | DNS, DNSSEC | [CS161 ch. 32](https://textbook.cs161.org/network/dns.html), [ch. 33](https://textbook.cs161.org/network/dnssec.html) | Trace a DNS lookup with `dig +trace` |
| 4 | BGP and routing | [CS161 ch. 29](https://textbook.cs161.org/network/bgp.html) | — |
| 5 | TLS in depth | [CS161 ch. 31](https://textbook.cs161.org/network/tls.html) | Decrypt a TLS session in Wireshark using a key log file |
| 6 | Firewalls, VPNs, DoS | [CS161 ch. 35 Firewalls](https://textbook.cs161.org/network/firewalls.html), [ch. 34 DoS](https://textbook.cs161.org/network/dos.html) | Write firewall rules for a lab VM |
| 7 | Zero trust | [Zero Trust Networks, 2nd ed.](https://www.oreilly.com/library/view/zero-trust-networks/9781492096580/) (paid, 2024) | — |
| 8 | Intrusion detection with Zeek | [CS161 ch. 36](https://textbook.cs161.org/network/intrusion-detection.html) · [Zeek docs](https://docs.zeek.org) · [Zeek videos](https://www.youtube.com/@zeekurity) | Run Zeek on a packet capture |
| 9 | Suricata rules, evading detection | [CS161 ch. 37](https://textbook.cs161.org/network/abusing-intrusion-detection.html) · [Suricata docs](https://docs.suricata.io) · [Suricata videos](https://www.youtube.com/@OISFSuricata) | Write 3 Suricata rules |
| 10 | Final project | — | Find the attacks in a [Malware-Traffic-Analysis exercise](https://www.malware-traffic-analysis.net/training-exercises.html) capture |

### D. Blockchain security

CS251 (Fall 2026) and MIT’s new MAS.S62 course (Fall 2025) cover the theory. Cyfrin’s free course and the two practice games cover the attacks.

| Week | Topic | Study | Practice |
|---|---|---|---|
| 1 | Bitcoin: hashes, signatures, transactions | [CS161 ch. 16 Bitcoin](https://textbook.cs161.org/crypto/bitcoin.html) · [CS251](https://cs251.stanford.edu) | — |
| 2 | Consensus | [MIT MAS.S62](https://ocw.mit.edu/courses/mas-s62-cryptocurrency-design-and-engineering-fall-2025/) · CS251 | — |
| 3 | Ethereum and the EVM | [Mastering Ethereum](https://github.com/ethereumbook/ethereumbook) (free on GitHub; 2nd ed. 2025 [on O’Reilly](https://www.oreilly.com/library/view/mastering-ethereum-2nd/9781098168414/)) | — |
| 4 | Solidity basics | [Cyfrin Updraft](https://www.youtube.com/@CyfrinUpdraft) | [Ethernaut](https://ethernaut.openzeppelin.com) levels 0–3 |
| 5 | Bug classes: reentrancy, access control | [Solidity security considerations](https://docs.soliditylang.org/en/latest/security-considerations.html) · [Cyfrin security course](https://www.youtube.com/watch?v=pUWmJ86X_do) | More Ethernaut levels |
| 6 | DeFi attacks: oracles, flash loans | Cyfrin security course | [Damn Vulnerable DeFi](https://www.damnvulnerabledefi.xyz) |
| 7 | Security tooling | [building-secure-contracts](https://github.com/crytic/building-secure-contracts) | Run its tools on an Ethernaut contract |
| 8 | Wallets and key management | Mastering Ethereum, the chapters on keys and wallets | — |
| 9 | How an audit works | Cyfrin security course, audit section | More Damn Vulnerable DeFi |
| 10 | Final project | — | Exploit a vulnerable contract, then write an audit report |

### E. Secure software

The OWASP material and OpenSSF projects are free. Two 2024–2025 books (paid) cover secure coding and the supply chain.

| Week | Topic | Study | Practice |
|---|---|---|---|
| 1 | Secure design principles | [CS161 ch. 1](https://textbook.cs161.org/principles/principles.html) · [Building Secure and Reliable Systems](https://google.github.io/building-secure-and-reliable-systems/raw/toc.html) (free, 2020) | — |
| 2 | Threat modelling | [OWASP Threat Modeling cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html) · Shostack, Threat Modeling (paid) | Threat-model an app you work on |
| 3 | Secure coding: input validation, output encoding | [Alice and Bob Learn Secure Coding](https://www.oreilly.com/library/view/alice-and-bob/9781394171705/) (paid, 2025) · [OWASP Cheat Sheets](https://cheatsheetseries.owasp.org) | — |
| 4 | Security requirements | [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) | Check one app against ASVS level 1 |
| 5 | Code review, static analysis | OWASP Cheat Sheets | Review 3 open-source pull requests for security bugs |
| 6 | Dependencies, SBOM | [Software Supply Chain Security](https://www.oreilly.com/library/view/software-supply-chain/9781098133696/) (paid, 2024) · [Fundamentals of Secure Software](https://www.coursera.org/learn/packt-fundamentals-of-secure-software-dqsu3) (Coursera) | Generate an SBOM for a project |
| 7 | Build integrity, signing | [SLSA](https://slsa.dev) · [OpenSSF videos](https://www.youtube.com/@OpenSSF) | — |
| 8 | Secure CI/CD, secrets | [DevSecOps specialization](https://www.coursera.org/specializations/devsecops-secure-ci-cd-cloud-security) (Coursera) | Add secret scanning to a pipeline |
| 9 | Repository health | [OpenSSF Scorecard](https://github.com/ossf/scorecard) | Run Scorecard on a repo you own |
| 10 | Final project | — | Add security checks to a build pipeline |

### F. Defence and incident response

NIST and MITRE give the framework, and Sigma and Atomic Red Team are the practice tools. Three 2023 books (paid) go deeper.

| Week | Topic | Study | Practice |
|---|---|---|---|
| 1 | The incident-response lifecycle | [NIST SP 800-61r3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) · [Intelligence-Driven Incident Response, 2nd ed.](https://www.oreilly.com/library/view/intelligence-driven-incident-response/9781098120672/) (paid, 2023) | — |
| 2 | MITRE ATT&CK | [ATT&CK](https://attack.mitre.org) | Map one public incident report in [ATT&CK Navigator](https://github.com/mitre-attack/attack-navigator) |
| 3 | Logging and alerts | [Sound the Alarm: Detection and Response](https://www.coursera.org/learn/detection-and-response) (Coursera) | — |
| 4 | Detection engineering | [Practical Threat Detection Engineering](https://www.oreilly.com/library/view/practical-threat-detection/9781801076715/) (paid, 2023) | Set up a small detection lab |
| 5 | Sigma rules | [Sigma docs](https://sigmahq.io/docs/) | Write 3 rules, using [SigmaHQ/sigma](https://github.com/SigmaHQ/sigma) as examples |
| 6 | Testing detections | [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) | Run 3 atomic tests and check your rules fire |
| 7 | Network detection | [Suricata docs](https://docs.suricata.io) | Alert on a known-bad packet capture |
| 8 | Windows forensics | [13Cubed](https://www.youtube.com/@13Cubed) · [SANS DFIR](https://www.youtube.com/@SANSForensics) | One [CyberDefenders](https://cyberdefenders.org) lab |
| 9 | Cloud access control (IAM) and cloud logs | [Practical Cloud Security, 2nd ed.](https://www.oreilly.com/library/view/practical-cloud-security/9781098148164/) (paid, 2023) | Review the IAM policies in a test cloud account |
| 10 | Final project | — | Run a mock incident from first alert to written report |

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

## Resources

Where to study for each course: lectures and books, then videos and courses, then GitHub repos.

### Learning materials by course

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

### Videos, Coursera courses and books

Most of this material dates from 2023 or later; older items are kept only when nothing newer replaces them. Checked 2026-12-21. YouTube dates are each channel’s newest upload. Coursera shows a course’s launch date, not when it was last updated. O’Reilly blocks automated checks, so its editions come from O’Reilly’s own pages in search results. Stanford posts no CS155 lecture videos.

| Course | Kind | Title | Newest date or edition |
|---|---|---|---|
| Core | YouTube | [pwn.college lectures](https://www.youtube.com/@pwncollege/playlists) | 2026-11 |
| Core | YouTube | [LiveOverflow](https://www.youtube.com/@LiveOverflow): exploitation, fuzzing | 2026-12 |
| Core | YouTube | [Computerphile](https://www.youtube.com/@Computerphile): short explainers | 2026-12 |
| Core | YouTube | [Low Level](https://www.youtube.com/@LowLevelTV): memory bugs, C | 2026-12 |
| Core | YouTube | [IppSec](https://www.youtube.com/@ippsec): Hack The Box walkthroughs, for the labs | 2026-12 |
| Core | YouTube | [Professor Messer](https://www.youtube.com/@professormesser): Security+ prep, for the prerequisites | 2026-12 |
| Core | YouTube | [MIT 6.858 lectures](https://www.youtube.com/playlist?list=PLUl4u3cNGP62K2DjQLRxDNRi0z2IRWnNh) | Fall 2014, old but closest to CS155 |
| Core | Coursera | [Google Cybersecurity certificate](https://www.coursera.org/professional-certificates/google-cybersecurity): beginner level | Marked “recently updated” |
| Core | Book | [Security Engineering, 3rd ed.](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/), Anderson | 2020, newest edition; [free chapters](https://www.cl.cam.ac.uk/~rja14/book.html) |
| Core | Free book | [The Fuzzing Book](https://www.fuzzingbook.org/) | Date not checked |
| A | YouTube | [Christof Paar, Intro to Cryptography](https://www.youtube.com/playlist?list=PL-K1x3gwG7WICDmZHHHMX401AqOUBjpRz) | Recorded 2010, still the best lectures |
| A | Coursera | [Cryptography I](https://www.coursera.org/learn/crypto), Boneh | Still free to audit; Cryptography II no longer exists |
| A | Book | [Serious Cryptography, 2nd ed.](https://www.oreilly.com/library/view/serious-cryptography-2nd/9781098182472/), Aumasson | 2024 |
| A | Book | [Real-World Cryptography](https://www.oreilly.com/library/view/real-world-cryptography/9781617296710/), Wong | 2021 |
| B | YouTube | [PortSwigger](https://www.youtube.com/@PortSwiggerTV) | 2026-12 |
| B | YouTube | [NahamSec](https://www.youtube.com/@NahamSec): bug bounties | 2026-12 |
| B | Coursera | [OWASP Web Application Security](https://www.coursera.org/learn/owasp-web-application-security), Edureka | 2026 |
| B | Book | [Web Application Security, 2nd ed.](https://www.oreilly.com/library/view/web-application-security/9781098143923/), Hoffman | 2024 |
| B | Book | [Bug Bounty Bootcamp](https://www.oreilly.com/library/view/bug-bounty-bootcamp/9781098129088/), Vickie Li | 2021 |
| C | YouTube | [Zeek](https://www.youtube.com/@zeekurity), [Suricata](https://www.youtube.com/@OISFSuricata), [Black Hat](https://www.youtube.com/@BlackHatOfficialYT) | 2026-12 |
| C | YouTube | [David Bombal](https://www.youtube.com/@davidbombal): networking, hacking demos | 2026-12 |
| C | Coursera | [Networks and Network Security](https://www.coursera.org/learn/networks-and-network-security), Google | 2023 |
| C | Book | [Zero Trust Networks, 2nd ed.](https://www.oreilly.com/library/view/zero-trust-networks/9781492096580/) | 2024 |
| C | Book | [Practical Packet Analysis, 3rd ed.](https://www.oreilly.com/library/view/practical-packet-analysis/9781492020356/), Sanders | 2017, older Wireshark but still standard |
| D | YouTube | [MIT MAS.S62 Cryptocurrency Design](https://ocw.mit.edu/courses/mas-s62-cryptocurrency-design-and-engineering-fall-2025/) | Fall 2025 |
| D | YouTube | [Cyfrin smart-contract security course](https://www.youtube.com/watch?v=pUWmJ86X_do) | 2023 |
| D | Coursera | [Blockchain Security](https://www.coursera.org/learn/blockchain-security), Infosec | 2023 |
| D | Book | [Mastering Ethereum, 2nd ed.](https://www.oreilly.com/library/view/mastering-ethereum-2nd/9781098168414/) | 2025; [free on GitHub](https://github.com/ethereumbook/ethereumbook) |
| E | YouTube | [OpenSSF](https://www.youtube.com/@OpenSSF): SLSA, Scorecard, Sigstore | 2026-12 |
| E | Coursera | [Fundamentals of Secure Software](https://www.coursera.org/learn/packt-fundamentals-of-secure-software-dqsu3), Packt | 2024 |
| E | Coursera | [DevSecOps: Secure CI/CD](https://www.coursera.org/specializations/devsecops-secure-ci-cd-cloud-security), Edureka | 2026 |
| E | Book | [Software Supply Chain Security](https://www.oreilly.com/library/view/software-supply-chain/9781098133696/), Crossley | 2024 |
| E | Book | [Alice and Bob Learn Secure Coding](https://www.oreilly.com/library/view/alice-and-bob/9781394171705/), Janca | 2025 |
| F | YouTube | [SANS DFIR](https://www.youtube.com/@SANSForensics), [13Cubed](https://www.youtube.com/@13Cubed), [John Hammond](https://www.youtube.com/@_JohnHammond) | 2026-12 |
| F | Coursera | [Sound the Alarm: Detection and Response](https://www.coursera.org/learn/detection-and-response), Google | 2023 |
| F | Coursera | [Incident Response for Windows](https://www.coursera.org/learn/packt-incident-response-for-windows), Packt | 2025 |
| F | Book | [Practical Threat Detection Engineering](https://www.oreilly.com/library/view/practical-threat-detection/9781801076715/) | 2023 |
| F | Book | [Intelligence-Driven Incident Response, 2nd ed.](https://www.oreilly.com/library/view/intelligence-driven-incident-response/9781098120672/) | 2023 |
| F | Book | [Practical Cloud Security, 2nd ed.](https://www.oreilly.com/library/view/practical-cloud-security/9781098148164/), Dotson | 2023 |

### Videos by week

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

### GitHub repos by course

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
