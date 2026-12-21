# C. Network and infrastructure security

The CS161 network chapters cover the basics. Weeks 4–6 go past the core course with standards, papers and SEED labs. Zeek and Suricata are the tools. Zero Trust Networks (paid, 2024) covers modern network design.

| Week | Topic | Study | Practice |
|---|---|---|---|
| 1 | Networking basics, packet capture | [CS161 ch. 25](https://textbook.cs161.org/network/intro.html) · [Practical Packet Analysis, 3rd ed.](https://www.oreilly.com/library/view/practical-packet-analysis/9781492020356/) (paid, 2017) | Capture and read your own traffic in [Wireshark](https://www.wireshark.org/docs/) |
| 2 | Local attacks: ARP, DHCP | [CS161 ch. 26 ARP](https://textbook.cs161.org/network/arp.html), [ch. 27 DHCP](https://textbook.cs161.org/network/dhcp.html) | ARP spoofing between two lab VMs |
| 3 | DNS, DNSSEC | [CS161 ch. 32](https://textbook.cs161.org/network/dns.html), [ch. 33](https://textbook.cs161.org/network/dnssec.html) | Trace a DNS lookup with `dig +trace` |
| 4 | BGP and routing | [RIPE’s YouTube hijack case study](https://www.ripe.net/about-us/news/youtube-hijacking-a-ripe-ncc-ris-case-study/) · [RPKI docs](https://rpki.readthedocs.io/en/latest/) (signed routes) · [NIST SP 800-189](https://csrc.nist.gov/pubs/sp/800/189/final) · Recap: [CS161 ch. 29](https://textbook.cs161.org/network/bgp.html) | [SEED BGP lab](https://seedsecuritylabs.org/Labs_20.04/Networking/BGP/BGP_Exploration_Attack/): hijack a route in an emulated internet |
| 5 | TLS in depth | [The Illustrated TLS 1.3 Connection](https://tls13.xargs.org/) · [RFC 9846](https://www.rfc-editor.org/info/rfc9846/), the TLS 1.3 standard (2026, replaces RFC 8446): sections 2, 4 and 7 · Recap: [CS161 ch. 31](https://textbook.cs161.org/network/tls.html) | Decrypt a TLS session in Wireshark using a [key log file](https://wiki.wireshark.org/TLS), and match each message to the RFC |
| 6 | Firewalls, VPNs, DoS | [WireGuard paper](https://www.wireguard.com/papers/wireguard.pdf) (VPN design) · [NIST SP 800-41r1](https://csrc.nist.gov/pubs/sp/800/41/r1/final) (firewall policy, 2009) · Recap: [CS161 ch. 35 Firewalls](https://textbook.cs161.org/network/firewalls.html), [ch. 34 DoS](https://textbook.cs161.org/network/dos.html) | SEED [firewall lab](https://seedsecuritylabs.org/Labs_20.04/Networking/Firewall/) and [VPN lab](https://seedsecuritylabs.org/Labs_20.04/Networking/VPN_Tunnel/) |
| 7 | Zero trust | [Zero Trust Networks, 2nd ed.](https://www.oreilly.com/library/view/zero-trust-networks/9781492096580/) (paid, 2024) | — |
| 8 | Intrusion detection with Zeek | [CS161 ch. 36](https://textbook.cs161.org/network/intrusion-detection.html) · [Zeek docs](https://docs.zeek.org) · [Zeek videos](https://www.youtube.com/@zeekurity) | Run Zeek on a packet capture |
| 9 | Suricata rules, evading detection | [CS161 ch. 37](https://textbook.cs161.org/network/abusing-intrusion-detection.html) · [Suricata docs](https://docs.suricata.io) · [Suricata videos](https://www.youtube.com/@OISFSuricata) | Write 3 Suricata rules |
| 10 | Final project | — | Find the attacks in a [Malware-Traffic-Analysis exercise](https://www.malware-traffic-analysis.net/training-exercises.html) capture |
