# C. Network and infrastructure security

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
