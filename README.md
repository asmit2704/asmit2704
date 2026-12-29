\<!-- ASMIT PATIL GitHub Profile | Cybersecurity Engineering & Research Native GitHub Markdown | No embedded images or external widgets -->

\<div align="center">

# ASMIT PATIL

### Cybersecurity Engineering | Digital Forensics | Cloud & Systems Security

**Computer Engineering Undergraduate · Pune, India · Class of 2027**

[LinkedIn](https://www.linkedin.com/in/asmit-patil-544612249/) · [Medium](https://medium.com/@asmitupatil2005) · [Email](mailto\:asmitupatil2005@gmail.com) · [GitHub](https://github.com/asmit2704)

\</div>

---

## Navigation

[About](#about) · [Research](#research--publications) · [Projects](#selected-engineering-projects) · [Experience](#experience--leadership) · [Repositories](#complete-repository-index) · [Technical Skills](#technical-capabilities) · [Academics](#graduate-study-direction) · [Dashboard](#github-dashboard)

---

## About

I'm Asmit, a B.E. Computer Engineering student at D. Y. Patil College of Engineering, Pune, India, graduating in 2027.

My primary interests are cybersecurity, security operations, threat detection, incident response, and digital forensics. I enjoy understanding how attacks manifest across systems, how security telemetry can be used to identify suspicious activity, and how investigations can be translated into reproducible engineering workflows.

My approach to cybersecurity is implementation-driven. I build Python-based security utilities, investigate Windows and network telemetry, experiment with SIEM workflows, and explore ways to automate forensic investigation.

I'm currently developing deeper expertise in cloud and systems security, with a long-term direction towards Cloud Security Engineering and security leadership.

**Areas of focus**

- Security Operations and Detection Engineering
- Threat Hunting and Incident Response
- Digital Forensics and Incident Response (DFIR)
- Network Security and Traffic Investigation
- Cloud and Infrastructure Security
- Security Automation and Applied Research

## Professional Overview

| Profile                      | Details                                             |
| ---------------------------- | --------------------------------------------------- |
| Education                    | B.E. Computer Engineering                           |
| Institution                  | D. Y. Patil College of Engineering, Pune            |
| Graduation                   | 2027                                                |
| Location                     | India                                               |
| Primary domain               | Cybersecurity                                       |
| Specialisation interests     | SOC, DFIR, Threat Detection, Cloud Security         |
| Primary programming language | Python                                              |
| Research interests           | Systems Security, Confidential Computing, Secure AI |
| Graduate study target        | MS in Cybersecurity / Computer Security, Fall 2028  |

---

# Research & Publications

I am interested in applied cybersecurity research, especially problems involving secure infrastructure, intelligent investigation, confidential computing, and digital evidence.

## Selected Research

### 1. AegisConf

**Attestation-Bound Runtime Isolation for Multi-Tenant Confidential LLM Serving in Untrusted Clouds**

\<escape> | \</escape> ESIC 2027 · UCSI University · Malaysia

| Attribute          | Details                                                         |
| ------------------ | --------------------------------------------------------------- |
| Status             | Accepted for oral/full-paper presentation                       |
| Presentation dates | 14-16 May 2027                                                  |
| Research domain    | Confidential Computing and Secure AI Infrastructure             |
| Core themes        | Remote Attestation, Runtime Isolation, Multi-Tenant LLM Serving |
| Technical context  | Intel TDX, AMD SEV-SNP, eBPF, Kubernetes, vLLM                  |

**Research objective**

Investigate how attestation-bound security mechanisms and runtime enforcement can strengthen the isolation and trust properties of multi-tenant confidential LLM serving in untrusted cloud environments.

The paper was recommended by the conference for possible IEEE Xplore proceedings submission. Final publication and indexing are subject to official proceedings confirmation.

### 2. Insider Threat Detection and UEBA

**An Adversarial Evaluation of Stealthy Insider Attacks and UEBA-Based Defensive Detection in Enterprise Environments**

- Conference: ICTIS 2026
- Proceedings: Springer Lecture Notes in Networks and Systems (LNNS)
- Research focus: Insider threat behaviour, adversarial evaluation, user and entity behaviour analytics, defensive detection.

### 3. Additional Published Research

Two papers associated with ICTIS 2026 were published in Springer LNNS proceedings.

Publisher records, DOI links, and individual paper titles should be added alongside their official publication pages.

## Research Projects and Directions

| Research direction | Focus                                                                             |
| ------------------ | --------------------------------------------------------------------------------- |
| ForensiGraph       | Attack investigation graphs for live endpoint response and evidence correlation.  |
| SwarmForensics     | Multi-agent approaches to autonomous cloud forensic reconstruction.               |
| GreenSec-DBO       | Dung Beetle Optimization, post-quantum cryptography, and carbon-aware scheduling. |
| SecureLLM          | Secure AI system design and security-oriented LLM applications.                   |

These are research and engineering directions at different stages of development, not all completed or published systems.

## Research Interests

- Cloud and systems security
- Confidential computing and trusted execution environments
- Endpoint investigation and forensic evidence correlation
- Runtime security and workload isolation
- AI-assisted threat investigation
- Security automation and detection engineering

---

# Selected Engineering Projects

The following projects represent my practical development work. I distinguish implemented functionality from developing lab environments and academic exercises.

## 01. Mini SIEM - Detection and Alerting Platform

**Repository:** [mini-siem-python](https://github.com/asmit2704/mini-siem-python)

A Python-based SIEM prototype that processes authentication and Windows security logs, evaluates detection rules, classifies alerts, references MITRE ATT&CK techniques, and generates incident reports.

**Implemented functionality**

- SSH brute-force detection from authentication logs.
- Windows user-creation detection.
- Privileged-login detection.
- Severity-based alert classification.
- MITRE ATT&CK technique references.
- Automated text-based incident reports.

**Technology:** Python, Regular Expressions, Log Analysis, MITRE ATT&CK.

**Detection workflow**

```mermaid
flowchart TD
    A["Authentication Logs"] --> C["Log Parser"]
    B["Windows Security Logs"] --> C
    C --> D["Detection Rules"]
    D --> E["Severity Classification"]
    E --> F["MITRE ATT&CK Mapping"]
    F --> G["Incident Report"]
```

**Repository evidence:** [Implementation](https://github.com/asmit2704/mini-siem-python) · [Screenshots](https://github.com/asmit2704/mini-siem-python/tree/main/screenshots)

## 02. Automated Forensic Triage Collector

**Repository:** [automated-forensic-triage-collector](https://github.com/asmit2704/automated-forensic-triage-collector)

A Windows-focused DFIR utility designed to automate the collection of selected host artefacts during authorised investigations.

**Implemented collection areas**

- System information.
- User information.
- Running processes.
- Network configuration and active connections.
- Windows event logs.
- Registry information.
- Timestamped compressed collection archives.

**Technology:** Python, Windows, System Inspection, Digital Forensics.

**Collection workflow**

```mermaid
flowchart TD
    A["Start Triage Collection"] --> B["System Information"]
    A --> C["Process Information"]
    A --> D["Network Information"]
    A --> E["Windows Event Logs"]
    A --> F["Registry Information"]
    B --> G["Collection Output"]
    C --> G
    D --> G
    E --> G
    F --> G
    G --> H["Timestamped Archive"]
```

**Repository:** [View source code and documentation](https://github.com/asmit2704/automated-forensic-triage-collector)

## 03. SOC Detection Engineering Lab

**Repository:** [SOC-Detection-Engineering-Lab](https://github.com/asmit2704/SOC-Detection-Engineering-Lab)

A developing home SOC environment designed around controlled attack simulation, log collection, Splunk ingestion, detection engineering, and investigation workflows.

**Lab components**

| Component         | Role                                  |
| ----------------- | ------------------------------------- |
| Kali Linux        | Controlled security testing           |
| Ubuntu Server     | Log-generating victim environment     |
| Splunk Enterprise | SIEM, log ingestion and investigation |
| VirtualBox        | Lab virtualisation                    |

**Documented scenarios**

- SSH brute-force activity
- Port scanning
- Password spraying
- Reverse-shell activity
- Log investigation and detection development

The repository currently documents the architecture and setup. Individual detection rules and Splunk searches are still being developed.

**Repository:** [View SOC Lab](https://github.com/asmit2704/SOC-Detection-Engineering-Lab)

## 04. Windows Event Log Analysis

**Repository:** [windows-event-log-analysis](https://github.com/asmit2704/windows-event-log-analysis)

A practical investigation of Windows Security logs, focused on authentication activity, privileged access, and security event interpretation.

| Event ID | Event                       |
| -------- | --------------------------- |
| 4624     | Successful Logon            |
| 4625     | Failed Logon                |
| 4634     | Logoff                      |
| 4672     | Special Privileges Assigned |

**Technology:** Windows 11, Event Viewer, Windows Security Logs.

**Documentation:** [Investigation Report](https://github.com/asmit2704/windows-event-log-analysis/blob/main/investigation-report.md)

## 05. Phishing Email Header Analysis

**Repository:** [phishing-email-header-analysis](https://github.com/asmit2704/phishing-email-header-analysis)

An email investigation exercise focused on analysing sender authentication, message headers, IP reputation, and URL indicators.

**Investigation areas**

- SPF validation.
- DKIM validation.
- DMARC validation.
- Sender IP investigation.
- AbuseIPDB reputation analysis.
- VirusTotal checks.
- URL investigation and reporting.

The current report documents a legitimate baseline email and a simulated phishing-themed test email.

**Technology:** Email Security, Threat Intelligence, SPF, DKIM, DMARC.

**Documentation:** [Investigation Report](https://github.com/asmit2704/phishing-email-header-analysis/blob/main/investigation-report.md)

## 06. Wireshark Network Traffic Analysis

**Repository:** [wireshark-basic-traffic-analysis](https://github.com/asmit2704/wireshark-basic-traffic-analysis)

A practical packet analysis exercise involving common network protocols and their behaviour during communication.

| Protocol    | Investigation          |
| ----------- | ---------------------- |
| DNS         | Domain resolution      |
| HTTP        | Web communication      |
| HTTPS / TLS | Encrypted web sessions |
| ICMP        | Network connectivity   |

**Technology:** Wireshark, Packet Capture, Network Protocol Analysis.

**Documentation:** [Investigation Report](https://github.com/asmit2704/wireshark-basic-traffic-analysis/blob/main/investigation-report.md)

---

# Experience & Leadership

## Cybersecurity Internship

**Preskilet - Cybersecurity Intern**

- Completed a one-month cybersecurity internship.
- Worked on a security assessment of Preskilet.com.
- Gained practical exposure to website security assessment and vulnerability evaluation.

## Technical and Community Engagement

| Organisation              | Role                   | Period              |
| ------------------------- | ---------------------- | ------------------- |
| ACES                      | Management Coordinator | Aug 2024 - Aug 2025 |
| ACM                       | Student Volunteer      | Student involvement |
| GirlScript Summer of Code | Contributor            | May 2025 - Aug 2025 |
| Internshala               | Student Partner        | Student engagement  |

---

# Complete Repository Index

This index covers the other public repositories on my GitHub profile, excluding the profile repository and the repositories I have chosen not to showcase here.

## Cybersecurity and Security Engineering

| Repository                                                                                              | Description                                                                                                   |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| [mini-siem-python](https://github.com/asmit2704/mini-siem-python)                                       | Python SIEM prototype, authentication log analysis, Windows detection rules, and incident reporting.          |
| [automated-forensic-triage-collector](https://github.com/asmit2704/automated-forensic-triage-collector) | Windows forensic triage and timestamped artefact collection.                                                  |
| [SOC-Detection-Engineering-Lab](https://github.com/asmit2704/SOC-Detection-Engineering-Lab)             | Developing Splunk SOC lab and documented detection scenarios.                                                 |
| [windows-event-log-analysis](https://github.com/asmit2704/windows-event-log-analysis)                   | Windows Security event investigation and authentication monitoring.                                           |
| [phishing-email-header-analysis](https://github.com/asmit2704/phishing-email-header-analysis)           | Email header investigation, sender authentication, and IP reputation.                                         |
| [wireshark-basic-traffic-analysis](https://github.com/asmit2704/wireshark-basic-traffic-analysis)       | DNS, HTTP, HTTPS, and ICMP traffic analysis.                                                                  |
| [securepass-analyzer](https://github.com/asmit2704/securepass-analyzer)                                 | Password strength evaluation, entropy estimation, and improvement suggestions.                                |
| [python-keylogger](https://github.com/asmit2704/python-keylogger)                                       | Educational keyboard-event capture and key-frequency analysis, for authorised testing on my own machine only. |
| [Cybersecurity-Consulting](https://github.com/asmit2704/Cybersecurity-Consulting)                       | Early-stage repository workspace.                                                                             |

## Algorithms and Academic Programming

| Repository                                  | Description                                                                                            |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| [LP3](https://github.com/asmit2704/LP3)     | DAA implementations, knapsack algorithms, Huffman encoding, N-Queens, and machine-learning practicals. |
| [Codes](https://github.com/asmit2704/Codes) | DFS, BFS, A\*, selection sort, Prim's MST, Dijkstra, job scheduling, and N-Queens implementations.     |
| [LP2](https://github.com/asmit2704/LP2)     | Small academic practice repository.                                                                    |

## Open Source

[**ZAP by Checkmarx - Repository Fork**](https://github.com/asmit2704/zaproxy)

A fork of the upstream [zaproxy/zaproxy](https://github.com/zaproxy/zaproxy) project. It is included for transparency and exploration, not presented as an original implementation or independent contribution.

---

# Technical Capabilities

The following technologies are represented in my projects, practical work, or current learning. This is a summary of technical exposure, not a claim of certification or professional-level expertise in every listed tool.

| Domain                | Technologies                         |
| --------------------- | ------------------------------------ |
| Security Monitoring   | Splunk, Windows Event Viewer         |
| Network Investigation | Wireshark, Networking Fundamentals   |
| Threat Intelligence   | VirusTotal, AbuseIPDB                |
| Security Frameworks   | MITRE ATT&CK                         |
| Programming           | Python, Java, C++                    |
| Scripting             | Bash, PowerShell, JavaScript         |
| Operating Systems     | Linux, Windows, Kali Linux, Ubuntu   |
| Web Technologies      | HTML, CSS, React, Node.js            |
| Frameworks            | Flask, Django                        |
| Databases             | MongoDB, MySQL, Microsoft SQL Server |
| Development Tools     | Git, GitHub, LaTeX, Notion           |

## Technical Development Priorities

**Deepening existing skills**

- Python for security automation.
- Windows internals and forensic investigation.
- Splunk and detection engineering.
- Network protocol analysis.
- Linux system administration.

**Building additional expertise**

- Cloud infrastructure security.
- Identity and access management.
- Cloud-native workload protection.
- Infrastructure as Code security.
- Container and runtime security.
- Secure systems architecture.

---

# Graduate Study Direction

**Target: Fall 2028 | United States**

My objective is to pursue an MS in Cybersecurity or Computer Security, with a focus on programmes that combine strong systems foundations, research opportunities, and practical security engineering.

### Areas of academic interest

- Cloud and Systems Security
- Digital Forensics and Incident Response
- Network and Infrastructure Security
- Confidential Computing
- Threat Detection and Security Operations
- Secure AI Systems

### Portfolio development roadmap

| Period    | Primary objective                                            | Expected evidence                                                                        |
| --------- | ------------------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| 2027      | Complete undergraduate degree and strengthen technical depth | Final academic record, substantial projects, research papers, meaningful work experience |
| 2027-2028 | Develop cloud-security and systems-security expertise        | Implemented cloud security projects, technical reports, research contributions           |
| 2028      | Prepare graduate applications                                | Research portfolio, SOP, LORs, CV, academic documentation                                |

My priority is to develop substantive work that demonstrates technical reasoning, independent implementation, research ability, and professional maturity.

---

# Engineering Principles

My approach to technical projects follows a repeatable process.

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

---

# GitHub Dashboard

A native GitHub dashboard without external statistics services or embedded images.

| Dashboard               | Link                                                                  |
| ----------------------- | --------------------------------------------------------------------- |
| Profile overview        | [Open Profile](https://github.com/asmit2704)                          |
| All public repositories | [Repository Portfolio](https://github.com/asmit2704?tab=repositories) |
| Contribution calendar   | [Contribution Activity](https://github.com/asmit2704?tab=overview)    |
| Starred projects        | [Public Stars](https://github.com/asmit2704?tab=stars)                |
| Recent public activity  | [Activity Overview](https://github.com/asmit2704)                     |

## What I Am Looking to Collaborate On

- Open-source cybersecurity engineering.
- Security monitoring and detection tooling.
- Threat hunting and incident response.
- Digital forensics and investigation automation.
- Cloud security and secure infrastructure.
- Applied cybersecurity research.

---

# Contact

I welcome professional conversations with cybersecurity engineers, research collaborators, faculty members, graduate students, and open-source contributors.

**Professional profiles**

- LinkedIn: [linkedin.com/in/asmit-patil-544612249](https://www.linkedin.com/in/asmit-patil-544612249/)
- Medium: [medium.com/@asmitupatil2005](https://medium.com/@asmitupatil2005)
- Email: [asmitupatil2005@gmail.com](mailto\:asmitupatil2005@gmail.com)
- GitHub: [github.com/asmit2704](https://github.com/asmit2704)

\<div align="center">

**Build with purpose. Investigate with evidence. Engineer for security.**

\</div>

---

*Profile last reviewed: December 2026.*
