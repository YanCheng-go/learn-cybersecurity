# F. Defence and incident response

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
