# Asmit Patil

**Cybersecurity Engineering | Security Operations | Digital Forensics | Cloud Security**

B.E. Computer Engineering · D. Y. Patil College of Engineering, Pune · Class of 2027

[LinkedIn](https://www.linkedin.com/in/asmit-patil-544612249/) · [Medium](https://medium.com/@asmitupatil2005) · [Email](mailto:asmitupatil2005@gmail.com) · [GitHub repositories](https://github.com/asmit2704?tab=repositories)

*Practical security engineering, investigation, and research.*

---

## About

I'm Asmit, a Computer Engineering undergraduate at D. Y. Patil College of Engineering, Pune, India. My work and technical interests are centred on cybersecurity, security operations, threat detection, incident response, digital forensics, and cloud security.

I learn by building and investigating. My public work includes a Python SIEM prototype, a Windows forensic triage utility, a developing Splunk home lab, and practical investigations involving Windows event logs, email headers, and network traffic. I am interested in how system activity becomes observable evidence, how defenders can detect suspicious behaviour, and how investigation workflows can be made repeatable.

I value clear problem definitions, careful technical implementation, reproducible results, and honest documentation of limitations.

## Profile overview

| Area | Details |
|---|---|
| Education | B.E. Computer Engineering |
| Institution | D. Y. Patil College of Engineering, Pune |
| Expected graduation | 2027 |
| Primary focus | Cybersecurity, SOC operations, DFIR |
| Technical interests | Cloud security, systems security, threat detection |
| Main implementation language | Python |
| Research interests | Confidential computing, systems security, secure AI, digital investigations |

## Research and publications

My research interests sit at the intersection of systems security, cloud infrastructure, digital investigations, and secure AI systems.

### AegisConf

**Attestation-Bound Runtime Isolation for Multi-Tenant Confidential LLM Serving in Untrusted Clouds**

| Attribute | Detail |
|---|---|
| Conference | ESIC 2027, UCSI University, Malaysia |
| Status | Accepted for oral/full-paper presentation |
| Scheduled presentation | 14-16 May 2027 |
| Research focus | Confidential computing, remote attestation, runtime isolation, multi-tenant LLM serving |
| Technical context | Intel TDX, AMD SEV-SNP, eBPF, Kubernetes, vLLM |

The conference recommended the paper for possible inclusion in IEEE Xplore proceedings. Final proceedings publication and indexing are not represented as confirmed.

### Published research

Two papers associated with ICTIS 2026 were published in Springer Lecture Notes in Networks and Systems (LNNS). Publisher pages, exact titles, and DOI links can be added here to make each publication independently verifiable.

One associated research topic is:

**An Adversarial Evaluation of Stealthy Insider Attacks and UEBA-Based Defensive Detection in Enterprise Environments**

Research areas include insider threat behaviour, adversarial evaluation, user and entity behaviour analytics, and defensive detection.

### Research work in progress

| Project | Research focus |
|---|---|
| ForensiGraph | Attack investigation graphs for live endpoint response and evidence correlation. |
| SwarmForensics | Multi-agent approaches to cloud forensic reconstruction. |
| GreenSec-DBO | Dung Beetle Optimization, post-quantum cryptography, and carbon-aware scheduling. |
| SecureLLM | Secure AI system design and security-oriented LLM applications. |

These projects are at different stages of development. They are not all completed or published systems.

## Selected engineering projects

The project descriptions below distinguish implemented functionality from developing lab scenarios.

### 1. Mini SIEM Detection and Alerting Platform

[Repository](https://github.com/asmit2704/mini-siem-python) · [Screenshots and output evidence](https://github.com/asmit2704/mini-siem-python/tree/main/screenshots)

A Python prototype that reads sample authentication and Windows security logs, evaluates detection rules, classifies alerts, maps selected detections to MITRE ATT&CK, and writes an incident report.

**Implemented areas**

- SSH brute-force detection based on repeated failed-password events from a source IP.
- Windows user-creation and privileged-login detection rules.
- Severity-labelled alert output.
- MITRE ATT&CK references for selected detections.
- Text-based incident report generation.

**Technical areas:** Python, log parsing, regular expressions, detection logic, MITRE ATT&CK.

**Detection flow**

```mermaid
flowchart TD
    A[Authentication logs] --> C[Log parser]
    B[Windows security logs] --> C
    C --> D[Detection rules]
    D --> E[Severity classification]
    E --> F[MITRE ATT&CK mapping]
    F --> G[Incident report]
```

### 2. Automated Forensic Triage Collector

[Repository](https://github.com/asmit2704/automated-forensic-triage-collector)

A Windows-focused DFIR utility for collecting selected host artefacts during authorised investigations and packaging the results into a timestamped archive.

**Collection scope**

- System and user information
- Running processes
- Network configuration and active connections
- Windows event logs
- Registry information
- Timestamped compressed collection output

**Technical areas:** Python, Windows, system inspection, digital forensics, incident response.

**Collection flow**

```mermaid
flowchart TD
    A[Start triage collection] --> B[System and user information]
    A --> C[Process information]
    A --> D[Network information]
    A --> E[Windows event logs]
    A --> F[Registry information]
    B --> G[Collection output]
    C --> G
    D --> G
    E --> G
    F --> G
    G --> H[Timestamped archive]
```

### 3. SOC Detection Engineering Lab

[Repository](https://github.com/asmit2704/SOC-Detection-Engineering-Lab)

A developing home lab for controlled attack simulation, Linux log collection, Splunk ingestion, detection development, and incident investigation.

| Component | Role |
|---|---|
| Kali Linux | Controlled security testing |
| Ubuntu Server | Log-generating system |
| Splunk Enterprise | SIEM, log ingestion, search, and investigation |
| VirtualBox | Lab virtualisation |

**Documented scenarios**

- SSH brute-force activity
- Port scanning
- Password spraying
- Reverse-shell activity
- Log investigation and detection development

The repository currently documents the lab architecture and setup. Individual detection rules and Splunk searches are still being expanded.

### 4. Windows Event Log Analysis

[Repository](https://github.com/asmit2704/windows-event-log-analysis) · [Investigation report](https://github.com/asmit2704/windows-event-log-analysis/blob/main/investigation-report.md) · [Evidence folder](https://github.com/asmit2704/windows-event-log-analysis/tree/main/screenshots)

A practical investigation of Windows Security logs, focused on authentication activity, privileged access, and security event interpretation.

| Event ID | Event |
|---|---|
| `4624` | Successful logon |
| `4625` | Failed logon |
| `4634` | Logoff |
| `4672` | Special privileges assigned |

**Technical areas:** Windows 11, Event Viewer, Windows Security logs, investigation reporting.

### 5. Phishing Email Header Analysis

[Repository](https://github.com/asmit2704/phishing-email-header-analysis) · [Investigation report](https://github.com/asmit2704/phishing-email-header-analysis/blob/main/investigation-report.md) · [Evidence folder](https://github.com/asmit2704/phishing-email-header-analysis/tree/main/screenshots)

An email investigation exercise covering header inspection, sender authentication, sender-IP reputation, URL review, and written findings. The current report documents a legitimate baseline message and a simulated phishing-themed test message.

**Investigation areas**

- SPF, DKIM, and DMARC validation
- Sender IP and domain inspection
- AbuseIPDB and VirusTotal reputation checks
- URL review and investigation notes

**Technical areas:** Email security, authentication records, threat intelligence, IOC review.

### 6. Wireshark Basic Traffic Analysis

[Repository](https://github.com/asmit2704/wireshark-basic-traffic-analysis) · [Investigation report](https://github.com/asmit2704/wireshark-basic-traffic-analysis/blob/main/investigation-report.md) · [Evidence folder](https://github.com/asmit2704/wireshark-basic-traffic-analysis/tree/main/screenshots)

A packet-analysis exercise examining common protocols and their observable behaviour during network communication.

| Protocol | Investigation focus |
|---|---|
| DNS | Domain name resolution |
| HTTP | Web communication and visible request data |
| HTTPS / TLS | Encrypted web sessions |
| ICMP | Connectivity testing |

**Technical areas:** Wireshark, packet capture, protocol analysis, Windows networking.

---

## Experience and leadership

### Preskilet - Cybersecurity Intern

- Completed a one-month cybersecurity internship.
- Worked on a security assessment of Preskilet.com.
- Gained practical exposure to website security assessment and vulnerability evaluation.

### Technical and community involvement

| Organisation | Role | Period |
|---|---|---|
| ACES | Management Coordinator | August 2024 - August 2025 |
| ACM | Student Volunteer | Student involvement |
| GirlScript Summer of Code | Contributor | May 2025 - August 2025 |
| Internshala | Student Partner | Student engagement |

## Complete repository index

This index covers the other public repositories on my GitHub profile, excluding the profile repository, SaralSeva, ImageForensics, and VideoForensics.

### Cybersecurity and security engineering

| Repository | Description |
|---|---|
| [mini-siem-python](https://github.com/asmit2704/mini-siem-python) | Python SIEM prototype, authentication log analysis, Windows detection rules, and incident reporting. |
| [automated-forensic-triage-collector](https://github.com/asmit2704/automated-forensic-triage-collector) | Windows forensic triage and timestamped artefact collection. |
| [SOC-Detection-Engineering-Lab](https://github.com/asmit2704/SOC-Detection-Engineering-Lab) | Developing Splunk SOC lab and documented detection scenarios. |
| [windows-event-log-analysis](https://github.com/asmit2704/windows-event-log-analysis) | Windows Security event investigation and authentication monitoring. |
| [phishing-email-header-analysis](https://github.com/asmit2704/phishing-email-header-analysis) | Email-header investigation, sender authentication, and IP reputation. |
| [wireshark-basic-traffic-analysis](https://github.com/asmit2704/wireshark-basic-traffic-analysis) | DNS, HTTP, HTTPS, and ICMP traffic analysis. |
| [securepass-analyzer](https://github.com/asmit2704/securepass-analyzer) | Password-strength evaluation, entropy estimation, and improvement suggestions. |
| [python-keylogger](https://github.com/asmit2704/python-keylogger) | Educational keyboard-event capture and key-frequency analysis, for authorised testing on my own machine only. |
| [Cybersecurity-Consulting](https://github.com/asmit2704/Cybersecurity-Consulting) | Early-stage repository workspace. |

### Algorithms and academic programming

| Repository | Description |
|---|---|
| [LP3](https://github.com/asmit2704/LP3) | DAA implementations, knapsack algorithms, Huffman encoding, N-Queens, and machine-learning practicals. |
| [Codes](https://github.com/asmit2704/Codes) | DFS, BFS, A*, selection sort, Prim's MST, Dijkstra, job scheduling, and N-Queens implementations. |
| [LP2](https://github.com/asmit2704/LP2) | Small academic practice repository. |

### Open-source reference

[ZAP repository fork](https://github.com/asmit2704/zaproxy) is a fork of the upstream [zaproxy/zaproxy](https://github.com/zaproxy/zaproxy) project. It is listed transparently as a fork, not as an original implementation or independent contribution.

## Technical capabilities

The technologies below are represented in my projects, coursework, or current learning. Listing a tool does not imply certification or professional-level proficiency.

| Domain | Technologies |
|---|---|
| Security monitoring | Splunk, Windows Event Viewer |
| Network investigation | Wireshark, networking fundamentals |
| Threat intelligence | VirusTotal, AbuseIPDB |
| Security frameworks | MITRE ATT&CK |
| Programming | Python, Java, C++ |
| Scripting | Bash, PowerShell, JavaScript |
| Operating systems | Linux, Windows, Kali Linux, Ubuntu |
| Web technologies | HTML, CSS, React, Node.js |
| Frameworks | Flask, Django |
| Databases | MongoDB, MySQL, Microsoft SQL Server |
| Data tools | NumPy |
| Developer tools | Git, GitHub, LaTeX, Notion |

## Current technical interests

- Python for security automation
- Windows internals and forensic investigation
- Splunk and detection engineering
- Network protocol analysis
- Linux system administration
- Cloud infrastructure and workload security
- Identity and access management
- Container and runtime security
- Secure systems architecture

## Engineering approach

```text
01. Define the security problem
          |
02. Understand the system and threat model
          |
03. Identify relevant telemetry and evidence
          |
04. Design a testable implementation
          |
05. Validate with controlled experiments
          |
06. Document results and limitations
          |
07. Improve based on findings
```

I aim to document projects with clear objectives, environment requirements, setup instructions, architecture, test evidence, limitations, and reproducible execution steps.

## GitHub dashboard

A native GitHub dashboard using repository and activity links. No embedded images, banners, visitor counters, or third-party statistics services are used.

| Dashboard | Link |
|---|---|
| Profile overview | [Open profile](https://github.com/asmit2704) |
| All public repositories | [Repository portfolio](https://github.com/asmit2704?tab=repositories) |
| Contribution calendar | [Contribution activity](https://github.com/asmit2704?tab=overview) |
| Starred projects | [Public stars](https://github.com/asmit2704?tab=stars) |

## Collaboration

I am interested in meaningful collaboration involving:

- Open-source cybersecurity engineering
- Security monitoring and detection tooling
- Threat hunting and incident response
- Digital forensics and investigation automation
- Cloud security and secure infrastructure
- Applied cybersecurity research

## Contact

- LinkedIn: [linkedin.com/in/asmit-patil-544612249](https://www.linkedin.com/in/asmit-patil-544612249/)
- Medium: [medium.com/@asmitupatil2005](https://medium.com/@asmitupatil2005)
- Email: [asmitupatil2005@gmail.com](mailto:asmitupatil2005@gmail.com)
- GitHub: [github.com/asmit2704](https://github.com/asmit2704)

---

*Profile reviewed: December 2026.*
