<div align="center">

# Asmit Patil

**Cybersecurity | Security Operations | Digital Forensics | Cloud Security**

B.E. Computer Engineering · D. Y. Patil College of Engineering, Pune · India

[LinkedIn](https://www.linkedin.com/in/asmit-patil-544612249/) · [Medium](https://medium.com/@asmitupatil2005) · [Email](mailto:asmitupatil2005@gmail.com) · [Repositories](https://github.com/asmit2704?tab=repositories)

*Investigate rigorously. Engineer responsibly. Keep learning.*

</div>

---

## Profile

I am a Computer Engineering undergraduate focused on cybersecurity, with particular interests in security operations, threat detection, incident response, digital forensics, and cloud security.

My project work is centred on practical security engineering: analysing host and network telemetry, writing small detection utilities, collecting forensic artefacts, and documenting investigation findings. I am interested in the relationship between system behaviour, observable evidence, detection logic, and defensible incident conclusions.

I am developing deeper skills in cloud and systems security while continuing to build a foundation in Linux, networking, Python, and security monitoring. I expect to complete my undergraduate degree in 2027 and am preparing for graduate study in cybersecurity or computer security in the United States for Fall 2028.

## Portfolio at a glance

| Area | Current evidence |
|---|---|
| Education | B.E. Computer Engineering, D. Y. Patil College of Engineering, Pune; expected 2027 |
| Security focus | SOC operations, detection engineering, incident response, DFIR, network analysis |
| Engineering work | Python SIEM prototype, Windows forensic triage utility, SOC lab, host and network investigations |
| Research | Two Springer LNNS papers associated with ICTIS 2026; additional research in progress |
| Conference | AegisConf accepted for oral/full-paper presentation at ESIC 2027 |
| Current development | Cloud security, reproducible testing, stronger project documentation, research depth |
| Graduate study target | MS in Cybersecurity / Computer Security, United States, Fall 2028 |

## Research and publications

### AegisConf: Attestation-Bound Runtime Isolation for Multi-Tenant Confidential LLM Serving in Untrusted Clouds

- **Venue:** ESIC 2027, UCSI University, Malaysia.
- **Status:** Accepted for oral/full-paper presentation, scheduled for 14-16 May 2027.
- **Research areas:** Confidential computing, trusted execution environments, remote attestation, runtime isolation, and multi-tenant LLM serving.
- **Technical context:** Intel TDX, AMD SEV-SNP, eBPF, Kubernetes, and vLLM serving workflows.
- **Publication status:** The conference recommended the paper for possible IEEE Xplore proceedings. Proceedings publication and indexing are not claimed as confirmed.

### Other research

Two papers associated with ICTIS 2026 were published in the Springer Lecture Notes in Networks and Systems (LNNS) proceedings. I am continuing research in systems security, confidential computing, digital investigations, and security automation. Publication titles and DOI links should be added here once the final publisher records are consolidated.

### Research interests

- Cloud and systems security.
- Confidential computing and trusted execution environments.
- Runtime and workload isolation.
- Digital forensics and incident response.
- Security automation and AI-assisted investigation.

## Selected security projects

The project summaries below are based on the current public repositories. They distinguish implemented features from lab scenarios and work that is still being developed.

### 1. Mini SIEM Detection and Alerting Platform

[Repository](https://github.com/asmit2704/mini-siem-python)

A Python SIEM prototype that reads sample authentication and Windows security logs, evaluates detection rules, classifies alerts, references MITRE ATT&CK techniques, and writes an incident report.

**Implemented scope**
- Detects repeated SSH failed-password events from the same source IP.
- Includes Windows user-creation and privileged-login detection rules.
- Classifies alerts by severity and records relevant event details.
- Maps selected detections to MITRE ATT&CK techniques.
- Produces a text-based incident report.

**Technologies:** Python, regular expressions, log parsing, detection logic, MITRE ATT&CK.

### 2. Automated Forensic Triage Collector

[Repository](https://github.com/asmit2704/automated-forensic-triage-collector)

A Windows-focused DFIR utility that collects selected host artefacts during an authorised investigation and packages the results into a timestamped archive.

**Collection areas**
- System and user information.
- Running processes.
- Network configuration and active connections.
- Windows event logs and registry information.
- Compressed, timestamped collection output.

**Technologies:** Python, Windows, process and system inspection, file archiving.

### 3. SOC Detection Engineering Lab

[Repository](https://github.com/asmit2704/SOC-Detection-Engineering-Lab)

A developing home-lab environment for controlled attack simulation, Linux log collection, Splunk ingestion, detection development, and incident investigation.

**Documented environment and scenarios**
- Kali Linux as the controlled testing machine.
- Ubuntu Server as the log-generating system.
- Splunk Enterprise for search and investigation workflows.
- Scenario documentation covering SSH brute force, port scanning, password spraying, and reverse-shell activity.

The repository currently documents the lab architecture and workflow. Individual detection content and Splunk searches are still being expanded.

**Technologies:** Kali Linux, Ubuntu Server, Splunk, VirtualBox, Linux authentication logs.

### 4. Windows Event Log Analysis

[Repository](https://github.com/asmit2704/windows-event-log-analysis) · [Investigation report](https://github.com/asmit2704/windows-event-log-analysis/blob/main/investigation-report.md)

A practical investigation of Windows Security logs, focused on authentication activity and interpretation of key event records.

| Event ID | Activity examined |
|---|---|
| `4624` | Successful logon |
| `4625` | Failed logon |
| `4634` | Logoff |
| `4672` | Special privileges assigned |

**Technologies:** Windows 11, Event Viewer, Windows Security logs, investigation reporting.

### 5. Phishing Email Header Analysis

[Repository](https://github.com/asmit2704/phishing-email-header-analysis) · [Investigation report](https://github.com/asmit2704/phishing-email-header-analysis/blob/main/investigation-report.md)

An email investigation exercise covering header inspection, sender authentication, sender-IP reputation, URL review, and written findings. The current report documents a legitimate baseline message and a simulated phishing-themed test message.

**Investigation areas**
- SPF, DKIM, and DMARC validation.
- Sender IP and domain inspection.
- Reputation checks using AbuseIPDB and VirusTotal.
- URL review and investigation notes.

**Technologies:** Email headers, SPF, DKIM, DMARC, AbuseIPDB, VirusTotal.

### 6. Wireshark Basic Traffic Analysis

[Repository](https://github.com/asmit2704/wireshark-basic-traffic-analysis) · [Investigation report](https://github.com/asmit2704/wireshark-basic-traffic-analysis/blob/main/investigation-report.md)

A hands-on packet analysis exercise examining common protocols and their observable behaviour during network communication.

| Protocol | Investigation focus |
|---|---|
| DNS | Domain name resolution |
| HTTP | Web communication and visible request data |
| HTTPS / TLS | Encrypted web sessions |
| ICMP | Connectivity testing |

**Technologies:** Wireshark, packet capture, protocol analysis, Windows.

## Other repositories

These repositories document additional security learning, programming practice, and academic coursework. They are included for completeness rather than presented as equivalent to the featured engineering projects.

| Repository | Description |
|---|---|
| [SecurePass Analyzer](https://github.com/asmit2704/securepass-analyzer) | Command-line password-strength checks, character-class evaluation, entropy estimation, improvement suggestions, and a SHA-256 concept demonstration. |
| [Python Keylogger](https://github.com/asmit2704/python-keylogger) | Educational keyboard-event capture and key-frequency analysis. Intended only for controlled, explicitly authorised use on my own machine. |
| [LP3](https://github.com/asmit2704/LP3) | Academic implementations including 0/1 and fractional knapsack, Huffman encoding, N-Queens, and machine-learning practicals involving churn and email-classification datasets. |
| [Codes](https://github.com/asmit2704/Codes) | Python practice implementations including DFS, BFS, A*, selection sort, Prim's MST, Dijkstra, job scheduling, and N-Queens. |
| [LP2](https://github.com/asmit2704/LP2) | Small academic practice repository. Its current public contents are minimal. |
| [Cybersecurity-Consulting](https://github.com/asmit2704/Cybersecurity-Consulting) | Early-stage repository workspace. It currently contains a licence file and is not presented as a completed project. |
| [ZAP repository fork](https://github.com/asmit2704/zaproxy) | Fork of the upstream [zaproxy/zaproxy](https://github.com/zaproxy/zaproxy) project. Listed as an upstream fork, not as original software or an independent contribution. |

## Technical toolkit

Tools and languages represented in my projects, coursework, or current learning. Their inclusion indicates exposure or project use, not certification or professional-level proficiency.

| Area | Technologies |
|---|---|
| Security monitoring and investigation | Splunk, Wireshark, Windows Event Viewer, MITRE ATT&CK, VirusTotal, AbuseIPDB |
| Programming and scripting | Python, Java, C++, JavaScript, Bash, PowerShell |
| Operating systems | Linux, Windows, Kali Linux, Ubuntu |
| Development | React, Node.js, Flask, Django |
| Data and databases | MongoDB, MySQL, Microsoft SQL Server, NumPy |
| Developer tools | Git, GitHub, LaTeX, Notion |

## Graduate study direction

**Target: Fall 2028 · United States**

I am preparing for graduate study in cybersecurity or computer security. I am particularly interested in programmes and research groups working on:

- Systems and cloud security.
- Digital forensics and incident response.
- Security monitoring and detection engineering.
- Confidential computing and trusted execution environments.
- Applied AI for security operations and investigations.

The portfolio priorities are substantive project implementation, reproducible experiments, clear technical writing, research contributions, and evidence of individual engineering work.

## Development roadmap

| Period | Priorities |
|---|---|
| 2026 | Strengthen Linux, networking, Python, log analysis, SIEM fundamentals, and Windows investigation workflows. |
| 2027 | Complete undergraduate studies, expand research outputs, improve cloud-security foundations, and publish reproducible project documentation. |
| 2028 | Consolidate technical and research evidence, prepare graduate applications, and pursue advanced study in cybersecurity and systems security. |

## GitHub dashboard

A text-based dashboard using GitHub's own profile and repository pages. No third-party statistic images or visitor counters are embedded here.

| View | Link |
|---|---|
| Profile overview and contribution calendar | [Profile](https://github.com/asmit2704) |
| Public repository portfolio | [Repositories](https://github.com/asmit2704?tab=repositories) |
| Contribution activity | [Contribution overview](https://github.com/asmit2704?tab=overview) |
| Public stars | [Starred repositories](https://github.com/asmit2704?tab=stars) |
| Pinned work | [Featured repositories](https://github.com/asmit2704?tab=repositories) |

## Working approach

```text
Define the problem
      |
      v
Understand the system and threat model
      |
      v
Build a testable implementation
      |
      v
Validate with logs, experiments, and evidence
      |
      v
Document findings, limitations, and next steps
```

For security work, I aim to make the objective, environment, assumptions, evidence, and limitations clear enough for another person to understand and reproduce the work.

## Contact

I welcome conversations with security engineers, researchers, faculty members, graduate students, and open-source contributors. My main interests for collaboration are defensive security, DFIR, cloud security, and applied security research.

[LinkedIn](https://www.linkedin.com/in/asmit-patil-544612249/) · [Medium](https://medium.com/@asmitupatil2005) · [Email](mailto:asmitupatil2005@gmail.com)

---

*Last reviewed: December 2026.*
