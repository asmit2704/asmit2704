<!--
  ASMIT PATIL | GitHub Profile README
  Repository: https://github.com/asmit2704/asmit2704
  Design: Text-only / Graphite / Emerald / Violet
  No embedded images, image badges, external banners, or third-party stat cards.
-->

<div align="center">

# ASMIT PATIL

### Cybersecurity · Security Operations · Digital Forensics · Cloud Security

**Computer Engineering Undergraduate | Security Researcher in Progress | India**

[LinkedIn](https://www.linkedin.com/in/asmit-patil-544612249/) · [Medium](https://medium.com/@asmitupatil2005) · [Email](mailto:asmitupatil2005@gmail.com) · [GitHub Repositories](https://github.com/asmit2704?tab=repositories)

*Investigate rigorously. Engineer responsibly. Keep learning.*

</div>

---

## Professional Profile

I'm **Asmit Patil**, a B.E. Computer Engineering undergraduate at **D. Y. Patil College of Engineering, Pune, India**, graduating in 2027. My technical interests focus on **cybersecurity, security operations, threat detection, incident response, digital forensics, and cloud security**.

I learn by building and documenting practical systems: Python-based detection prototypes, Windows event investigations, network traffic analysis, forensic collection utilities, and security labs. I am particularly interested in how system activity becomes observable evidence, how defenders can detect suspicious behaviour, and how investigation workflows can be made more repeatable.

My longer-term direction is cloud and systems security, with an emphasis on secure infrastructure, applied research, and engineering solutions that can be tested, explained, and independently reproduced.

## Portfolio Dashboard

| Portfolio dimension | Current evidence |
|---|---|
| Primary focus | SOC operations, threat detection, DFIR, and cloud security |
| Security engineering | Mini SIEM, forensic triage collector, SOC lab, log and packet investigations |
| Research | Two Springer papers published; additional research in progress |
| Conference | AegisConf accepted for oral/full-paper presentation at ESIC 2027 |
| Core implementation language | Python |
| Investigation environment | Splunk, Wireshark, Windows Event Viewer, VirusTotal, AbuseIPDB |
| Academic direction | Graduate study in cybersecurity / computer security, target Fall 2028 |
| Current development priority | Reproducible projects, stronger testing, research documentation, and cloud-security depth |

> This is a qualitative portfolio dashboard, not a claim of certifications, production deployment, or independently verified performance metrics.

## Research & Publications

### AegisConf: Attestation-Bound Runtime Isolation for Multi-Tenant Confidential LLM Serving in Untrusted Clouds

- **Conference:** ESIC 2027, UCSI University, Malaysia.
- **Status:** Accepted for oral/full-paper presentation, scheduled for May 14-16, 2027.
- **Research themes:** Confidential computing, trusted execution environments, remote attestation, runtime isolation, and multi-tenant LLM serving.
- **Technical context:** Intel TDX, AMD SEV-SNP, eBPF, Kubernetes, and vLLM serving workflows.
- **Publication note:** The paper was recommended for possible proceedings submission to IEEE Xplore. Proceedings publication and IEEE Xplore indexing are not claimed as confirmed.

**Publication record:** Two Springer papers published. Additional research work is in progress. I will add the exact publication titles, DOI links, and publisher pages here as the final public records are consolidated.

### Research interests

- Cloud and systems security.
- Confidential computing and trusted execution environments.
- Runtime and workload isolation.
- Digital forensics and incident response.
- Security automation and AI-assisted investigation.

## Featured Security Projects

The descriptions below reflect the current public repository documentation and implementation. Lab plans and unfinished components are identified as such.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>01 · Mini SIEM Detection & Alerting Platform</h3>
      <a href="https://github.com/asmit2704/mini-siem-python">View repository</a>
      <p>A Python SIEM prototype that parses sample security logs, evaluates detection rules, classifies alert severity, maps detections to MITRE ATT&CK, and generates incident reports.</p>
      <ul>
        <li>SSH brute-force detection from authentication logs.</li>
        <li>Windows user-creation and privileged-login detections.</li>
        <li>Severity-labelled alerts and MITRE technique references.</li>
        <li>Text-based incident report generation.</li>
      </ul>
      <p><sub>Python · Log Analysis · Detection Engineering · MITRE ATT&CK</sub></p>
    </td>
    <td width="50%" valign="top">
      <h3>02 · Automated Forensic Triage Collector</h3>
      <a href="https://github.com/asmit2704/automated-forensic-triage-collector">View repository</a>
      <p>A Windows-focused DFIR utility for collecting useful host artifacts during authorized investigations and packaging the results into a timestamped archive.</p>
      <ul>
        <li>System, user, and running-process information.</li>
        <li>Network configuration and active connections.</li>
        <li>Windows event logs and registry information.</li>
        <li>Compressed, timestamped collection output.</li>
      </ul>
      <p><sub>Python · Windows · Digital Forensics · Incident Response</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>03 · SOC Detection Engineering Lab</h3>
      <a href="https://github.com/asmit2704/SOC-Detection-Engineering-Lab">View repository</a>
      <p>A developing home-lab environment for controlled attack simulation, Linux log collection, Splunk ingestion, detection development, and incident investigation.</p>
      <ul>
        <li>Kali Linux as the controlled testing machine.</li>
        <li>Ubuntu Server as the log-generating system.</li>
        <li>Splunk Enterprise for search and investigation workflows.</li>
        <li>Documented scenarios for SSH brute force, scanning, password spraying, and reverse-shell activity.</li>
      </ul>
      <p><sub>Kali Linux · Ubuntu · Splunk · Detection Engineering</sub></p>
    </td>
    <td width="50%" valign="top">
      <h3>04 · Windows Event Log Analysis</h3>
      <a href="https://github.com/asmit2704/windows-event-log-analysis">View repository</a>
      <p>A practical investigation of Windows Security logs, focusing on authentication activity and interpretation of important security events.</p>
      <ul>
        <li><code>4624</code> - Successful logon.</li>
        <li><code>4625</code> - Failed logon.</li>
        <li><code>4634</code> - Logoff.</li>
        <li><code>4672</code> - Special privileges assigned.</li>
      </ul>
      <p><sub>Windows 11 · Event Viewer · Log Analysis · Security Triage</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>05 · Phishing Email Header Analysis</h3>
      <a href="https://github.com/asmit2704/phishing-email-header-analysis">View repository</a>
      <p>An email investigation exercise covering header inspection, sender authentication, reputation checks, URL review, and evidence-based reporting.</p>
      <ul>
        <li>SPF, DKIM, and DMARC validation.</li>
        <li>Sender IP and domain inspection.</li>
        <li>AbuseIPDB and VirusTotal reputation checks.</li>
        <li>URL review and investigation notes.</li>
      </ul>
      <p><sub>Email Security · Threat Intelligence · IOC Validation</sub></p>
    </td>
    <td width="50%" valign="top">
      <h3>06 · Wireshark Basic Traffic Analysis</h3>
      <a href="https://github.com/asmit2704/wireshark-basic-traffic-analysis">View repository</a>
      <p>A hands-on packet analysis exercise examining common protocols and their observable behaviour during network communication.</p>
      <ul>
        <li>DNS - Domain name resolution.</li>
        <li>HTTP - Web communication.</li>
        <li>HTTPS/TLS - Encrypted web sessions.</li>
        <li>ICMP - Connectivity testing.</li>
      </ul>
      <p><sub>Wireshark · Packet Analysis · Network Protocols</sub></p>
    </td>
  </tr>
</table>

### Mini SIEM - Detection Pipeline

```mermaid
flowchart LR
    A[Sample Security Logs] --> B[Log Parsing]
    B --> C[Detection Rules]
    C --> D[Severity Classification]
    D --> E[MITRE ATT&CK Reference]
    E --> F[Incident Report]
    classDef source fill:#17231C,stroke:#22C55E,color:#F0FDF4
    classDef process fill:#202027,stroke:#A78BFA,color:#F5F3FF
    class A source
    class B,C,D,E,F process
```

### Investigation Evidence & Documentation

The repositories include supporting investigation material. To keep this profile fully text-based, evidence is linked as repository folders and written reports rather than embedded as images.

| Project | Documentation |
|---|---|
| Mini SIEM | [Screenshots and implementation evidence](https://github.com/asmit2704/mini-siem-python/tree/main/screenshots) · [Project README](https://github.com/asmit2704/mini-siem-python#readme) |
| Windows Event Log Analysis | [Investigation report](https://github.com/asmit2704/windows-event-log-analysis/blob/main/investigation-report.md) · [Evidence folder](https://github.com/asmit2704/windows-event-log-analysis/tree/main/screenshots) |
| Wireshark Traffic Analysis | [Investigation report](https://github.com/asmit2704/wireshark-basic-traffic-analysis/blob/main/investigation-report.md) · [Evidence folder](https://github.com/asmit2704/wireshark-basic-traffic-analysis/tree/main/screenshots) |
| Phishing Email Analysis | [Investigation report](https://github.com/asmit2704/phishing-email-header-analysis/blob/main/investigation-report.md) · [Evidence folder](https://github.com/asmit2704/phishing-email-header-analysis/tree/main/screenshots) |

## Additional Repositories

These repositories show additional programming practice, coursework, and security learning beyond the featured security projects.

| Repository | Focus / current scope |
|---|---|
| [SecurePass Analyzer](https://github.com/asmit2704/securepass-analyzer) | CLI password-strength analysis, character-class checks, entropy estimation, improvement suggestions, and a SHA-256 concept demonstration. |
| [Python Keylogger](https://github.com/asmit2704/python-keylogger) | Educational keyboard-event capture and key-frequency analysis. Intended only for controlled, explicitly authorized use on my own machine. |
| [LP3](https://github.com/asmit2704/LP3) | Academic implementations: 0/1 and fractional knapsack, Huffman encoding, N-Queens, and machine-learning practicals involving churn and email-classification datasets. |
| [Codes](https://github.com/asmit2704/Codes) | Python practice implementations including DFS, BFS, A*, selection sort, Prim's MST, Dijkstra, job scheduling, and N-Queens. |
| [LP2](https://github.com/asmit2704/LP2) | Small academic practice repository; current public contents are minimal. |
| [Cybersecurity-Consulting](https://github.com/asmit2704/Cybersecurity-Consulting) | Early-stage repository workspace; not presented as a completed project. |
| [ZAP repository fork](https://github.com/asmit2704/zaproxy) | Fork of the upstream [zaproxy/zaproxy](https://github.com/zaproxy/zaproxy) project. Listed transparently as an upstream fork, not as original software or an independent contribution. |

## Technical Toolkit

The technologies below are represented in my projects, coursework, or current learning. Listing a tool does not imply certification or professional-level proficiency.

| Category | Tools and technologies |
|---|---|
| Security monitoring & investigation | Splunk, Wireshark, Windows Event Viewer, MITRE ATT&CK, VirusTotal, AbuseIPDB |
| Programming & scripting | Python, Java, C++, JavaScript, Bash, PowerShell |
| Operating systems | Linux, Windows, Kali Linux, Ubuntu |
| Development | React, Node.js, Flask, Django |
| Data & databases | MongoDB, MySQL, Microsoft SQL Server, NumPy |
| Developer tools | Git, GitHub, LaTeX, Notion |

## Research Interests & Graduate Study Direction

**Target: Fall 2028 · United States**

I am preparing for graduate study in cybersecurity / computer security, with particular interest in programs and research groups working on:

- Systems and cloud security.
- Digital forensics and incident response.
- Security monitoring and detection engineering.
- Confidential computing and trusted execution environments.
- Applied AI for security operations and investigations.

I want my portfolio to demonstrate more than tool familiarity: the ability to formulate a problem, implement a solution, validate it with evidence, understand its limitations, and communicate results clearly.

## Development Roadmap

| Period | Portfolio priorities |
|---|---|
| 2026 | Strengthen Linux, networking, Python, log analysis, SIEM fundamentals, and Windows investigation workflows. |
| 2027 | Complete undergraduate studies, expand research outputs, improve cloud-security foundations, and publish reproducible project documentation. |
| 2028 | Consolidate technical and research evidence, prepare graduate applications, and pursue advanced study in cybersecurity and systems security. |

## GitHub Engineering Dashboard

This dashboard uses GitHub-native links and Markdown tables. It intentionally avoids third-party image cards, remote banners, visitor counters, and externally hosted statistics graphics.

| Dashboard view | Open |
|---|---|
| Profile overview and contribution calendar | [GitHub profile](https://github.com/asmit2704) |
| All public repositories | [Repository portfolio](https://github.com/asmit2704?tab=repositories) |
| Contribution activity | [Contribution graph](https://github.com/asmit2704?tab=overview) |
| Commit and code history | [Contribution activity](https://github.com/asmit2704?tab=overview) |
| Public stars and interests | [Starred repositories](https://github.com/asmit2704?tab=stars) |

### How I Approach Technical Work

```text
Define the problem
       |
       v
Understand the system and threat model
       |
       v
Build a small, testable implementation
       |
       v
Validate behaviour with logs and evidence
       |
       v
Document findings, limitations, and next steps
```

For security projects, I aim to make the objective, environment, assumptions, evidence, and limitations clear enough that another person can understand and reproduce the work.

## Connect

I welcome thoughtful conversations with security engineers, researchers, faculty members, graduate students, and open-source contributors. I'm especially interested in collaboration around defensive security, DFIR, cloud security, and applied security research.

<div align="center">

[LinkedIn](https://www.linkedin.com/in/asmit-patil-544612249/) · [Medium](https://medium.com/@asmitupatil2005) · [Email](mailto:asmitupatil2005@gmail.com)

**Investigate rigorously. Engineer responsibly. Keep learning.**

</div>
