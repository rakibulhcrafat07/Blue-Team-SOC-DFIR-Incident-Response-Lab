# Code-Blue
### Hands-On Blue Team Lab: SOC, SIEM, Digital Forensics, Incident Response & Cybercrime Investigation

A project-based blue team portfolio covering the full defender lifecycle: **build the lab → harden → collect telemetry → detect → triage → investigate → respond → report.**

Every project is a self-contained investigation or build with its own scenario, evidence, findings, troubleshooting log and report. No copied commands, no empty templates: every project contains its own screenshots, hashes, queries and findings.

**Progress:** ✅ 30 of 30 projects complete across six tracks (Foundation, SOC & SIEM, DFIR, Cybercrime, Incident Response, Defensive Engineering).

> Some projects combine real lab evidence with clearly labelled simulated walkthroughs. Anything simulated is marked *(sim)* inside the project, so real and illustrative results are never mixed up.

---

## Lab Architecture

| Component | Role | Tooling |
|---|---|---|
| Hypervisor | Hosts all VMs | VirtualBox / VMware Workstation / Proxmox |
| Domain | Realistic victim environment | Windows Server (AD DS), 2× Windows 10/11 endpoints |
| Linux servers | Web & mail targets | Ubuntu Server (Apache/Nginx), mail server |
| Attacker | Adversary simulation | Kali Linux, manual ATT&CK technique simulation |
| SIEM | Central detection | Wazuh, Splunk |
| Network sensor | Traffic visibility | Security Onion / Zeek + Suricata |
| Threat intel | IOC enrichment | VirusTotal, whois, public block explorers |
| DFIR workstation | Forensics | Windows (FLARE VM, KAPE, EZ Tools, FTK Imager, Autopsy), Linux (SIFT / REMnux) |
| Live response | Endpoint collection at scale | Velociraptor |
| Vulnerability & compliance | Scanning and hardening baselines | Nessus Essentials, OpenVAS, CIS-CAT Lite, Lynis |
| Perimeter & deception | Prevention and early warning | pfSense + Suricata IPS, ModSecurity WAF, T-Pot, Canarytokens |

Minimum host: 16 GB RAM (run one project's VMs at a time). Recommended: 32 GB+.

---

## Project Catalog

**Legend:** ✅ Complete

### Track 0 — Lab Foundation & Evidence Handling

| # | Project | Scenario / Goal | Key Tools | Status |
|---|---|---|---|---|
| 01 | [Evidence Acquisition & Integrity](./00-lab-foundation/project-01-evidence-acquisition-integrity/) | Image a disk, verify hashes, prove read-only vs read-write mount effects, maintain chain of custody | FTK Imager, dc3dd, ewfacquire, sha256sum | ✅ |

### Track A — SOC & SIEM

| # | Project | Scenario / Goal | Key Tools | Status |
|---|---|---|---|---|
| 02 | [Wazuh SIEM Deployment](./A-soc-siem/project-02-wazuh-deployment/) | Deploy Wazuh 4.14.9, enroll a Linux agent, test FIM, SCA and vulnerability detection, simulate T1110 and T1136, tune with a custom rule | Wazuh | ✅ |

### Track B — Digital Forensics & Incident Response

| # | Project | Scenario / Goal | Key Tools | Status |
|---|---|---|---|---|
| 03 | [Windows Disk Forensics](./B-dfir/project-03-windows-disk-forensics/) | Reconstruct user activity: MFT, registry, LNK, Jump Lists, Prefetch, ShellBags | KAPE, EZ Tools, Autopsy | ✅ |
| 04 | [Windows Memory Forensics](./B-dfir/project-04-windows-memory-forensics/) | Find injected code, malicious processes and network connections in RAM | Volatility 3, WinPmem | ✅ |
| 05 | [Windows Event Log Investigation](./B-dfir/project-05-event-log-investigation/) | Trace brute force → logon → persistence → lateral movement | Hayabusa, Chainsaw, EvtxECmd | ✅ |
| 06 | [Linux Intrusion Investigation](./B-dfir/project-06-linux-intrusion/) | Compromised web server: web logs, auth logs, cron, SSH keys, web shells | auditd, journalctl, UAC | ✅ |
| 07 | [Network Forensics](./B-dfir/project-07-network-forensics/) | Reconstruct C2, exfiltration and file transfers from PCAP | Wireshark, Zeek, Suricata, NetworkMiner | ✅ |
| 08 | [Super Timeline Analysis](./B-dfir/project-08-super-timeline/) | Merge disk, log and memory artifacts into one timeline | Plaso, Timesketch | ✅ |
| 09 | [Live Response at Scale](./B-dfir/project-09-velociraptor-live-response/) | Hunt and collect across all endpoints without imaging | Velociraptor | ✅ |
| 10 | [Malware Triage](./B-dfir/project-10-malware-triage/) | Static and dynamic analysis of a known sample; extract IOCs; write YARA | FLARE VM, REMnux, YARA, Ghidra (intro) | ✅ |

### Track C — Cybercrime Investigation

| # | Project | Scenario / Goal | Key Tools | Status |
|---|---|---|---|---|
| 11 | [Email Forensics & Phishing](./C-cybercrime/project-11-email-phishing-forensics/) | Header analysis, SPF/DKIM/DMARC validation, spoofing detection, attachment triage | MXToolbox, eml parsers, Thunderbird | ✅ |
| 12 | [Business Email Compromise](./C-cybercrime/project-12-business-email-compromise/) | Mailbox takeover: forwarding rules, suspicious logins, fraudulent invoice trail | Mail server logs, SIEM | ✅ |
| 13 | [Browser & Messaging Artifacts](./C-cybercrime/project-13-browser-messaging-artifacts/) | History, downloads, cookies, cached sessions as evidence of user intent | Hindsight, BrowsingHistoryView, DB Browser for SQLite | ✅ |
| 14 | [Mobile Forensics](./C-cybercrime/project-14-mobile-forensics/) | Acquire an Android test device over ADB; map artifact locations; app, media and lock-config analysis | Genymotion, ADB, ALEAPP, Autopsy | ✅ |
| 15 | [Image & Document Forensics](./C-cybercrime/project-15-image-document-forensics/) | Metadata, edits, tampering and authenticity of photos and documents | ExifTool, FotoForensics, oletools, pdfid | ✅ |
| 16 | [OSINT Investigation](./C-cybercrime/project-16-osint-investigation/) | Attribute an online entity using only open sources (infrastructure, pivots, archives); documented legally and ethically | WhatsMyName, whois, Wayback Machine, Maltego CE | ✅ |
| 17 | [Cryptocurrency Fraud Tracing](./C-cybercrime/project-17-crypto-fraud-tracing/) | Follow funds from a publicly reported scam wallet through the blockchain | Block explorers, Breadcrumbs | ✅ |
| 18 | [Insider Data Theft / USB Forensics](./C-cybercrime/project-18-insider-data-theft/) | USB/removable-media evidence analysis and device-to-user attribution (USBSTOR, LNK, ShellBags) | USB registry artifacts, EZ Tools, Autopsy | ✅ |

### Track D — Incident Response Operations

| # | Project | Scenario / Goal | Key Tools | Status |
|---|---|---|---|---|
| 19 | [IR Plan & Playbooks](./D-incident-response/project-19-ir-playbooks/) | NIST 800-61 aligned IR plan plus playbooks for phishing, ransomware, BEC, insider, compromised account | Markdown, draw.io | ✅ |
| 20 | [Ransomware Incident Response](./D-incident-response/project-20-ransomware-ir/) | Detect, contain, scope and recover from a simulated ransomware outbreak | SIEM, Velociraptor, EDR telemetry | ✅ |
| 21 | [Cloud Incident Response (AWS)](./D-incident-response/project-21-aws-cloud-ir/) | Leaked access key → privilege escalation → S3 exfiltration | CloudTrail, GuardDuty, Athena | ✅ |
| 22 | [DFIR Automation with Python](./D-incident-response/project-22-dfir-python-automation/) | Build triage, hashing, log-parsing and IOC-enrichment scripts used in earlier projects | Python | ✅ |

### Track E — Defensive Engineering & Hardening

| # | Project | Scenario / Goal | Key Tools | Status |
|---|---|---|---|---|
| 23 | [Vulnerability Management](./E-defensive-engineering/project-23-vulnerability-management/) | Discover, prioritize (CVSS + EPSS + KEV), remediate and verify; SLAs and risk acceptance | Nessus Essentials, OpenVAS, Wazuh | ✅ |
| 24 | [System Hardening (CIS)](./E-defensive-engineering/project-24-system-hardening/) | Bring Windows and Linux to CIS Level 1, prove improvement with before/after scores, monitor drift | CIS-CAT Lite, Lynis, Wazuh SCA, LAPS | ✅ |
| 25 | [Active Directory Security](./E-defensive-engineering/project-25-active-directory-security/) | Audit AD, break attack paths, detect Kerberoasting, AS-REP roasting, DCSync and spraying | PingCastle, Purple Knight, BloodHound | ✅ |
| 26 | [Network Defense: IDS/IPS & Firewall](./E-defensive-engineering/project-26-network-defense-ids-ips/) | Segmentation, egress filtering and inline IPS with tuned rules | pfSense, Suricata, ET Open | ✅ |
| 27 | [EDR & Automated Containment](./E-defensive-engineering/project-27-edr-automated-containment/) | Auto-block, kill process, disable account and isolate host with safe rollback | Wazuh Active Response, Velociraptor | ✅ |
| 28 | [Splunk SOC](./E-defensive-engineering/project-28-splunk-soc/) | Onboard logs, CIM normalization, SPL detections, correlation searches and dashboards | Splunk Enterprise, Universal Forwarder | ✅ |
| 29 | [Deception & Honeypots](./E-defensive-engineering/project-29-deception-honeypots/) | High-fidelity early warning with decoy accounts, files, tokens and honeypots | T-Pot, Canarytokens | ✅ |
| 30 | [Web Application Firewall](./E-defensive-engineering/project-30-waf-modsecurity/) | Protect a vulnerable app, tune CRS, analyze blocked vs bypassed attacks | ModSecurity, OWASP CRS | ✅ |

---

## Standard Project Structure

```
project-XX-name/
├── README.md        # Scenario, environment, steps, findings, ATT&CK, lessons
├── evidence/        # Hashes, logs, sanitized exports (no raw images)
├── queries/         # KQL / Lucene / SPL / Sigma / YARA
├── scripts/         # Automation used in the project
└── images/          # Numbered screenshots: 01-..., 02-...
```

The README is the investigation report for each project.

Every project README covers: **Objective · Scenario · Environment & tool versions · Evidence & hashes · Investigation steps · Problems encountered & fixes · Findings (observation, location, interpretation, confidence) · ATT&CK mapping · IOCs · Key learnings.**

---

## Skills Matrix

| Skill area | Projects |
|---|---|
| SIEM engineering & log onboarding (Wazuh, Splunk) | 02, 28 |
| Detection engineering (Sigma, SPL, Wazuh rules, YARA) | 02, 05, 06, 10, 20, 25, 28, 29 |
| Alert analysis & tuning | 02, 07, 28 |
| Vulnerability management | 02, 23 |
| Hardening & compliance | 02, 24, 25 |
| Active Directory security | 05, 25 |
| Network defense (firewall, IDS/IPS, WAF) | 26, 30 |
| Endpoint response (EDR) | 09, 27 |
| Deception | 29 |
| Windows forensics | 03, 04, 05, 08 |
| Linux forensics | 06 |
| Network forensics | 07 |
| Malware analysis | 10 |
| Cybercrime & fraud investigation | 11–18 |
| Incident response | 19, 20, 21 |
| Cloud security | 21 |
| Automation | 22, 27 |
| Report writing | Every project |

---

## Evidence & Ethics Rules

- Only lab-generated evidence, public forensic datasets or sanitized material.
- Never commit raw disk/memory images, real credentials, customer data, private IPs or personal data. `*.E01`, `*.dd`, `*.raw`, `*.mem`, `*.vmem` are git-ignored (see [`.gitignore`](.gitignore)).
- OSINT and cybercrime projects use fictional subjects, public figures with only public data, or publicly reported cases only.
- Malware samples are referenced by hash and source, never committed.

---

## Public Datasets Used

- NIST CFReDS
- Digital Corpora
- DFIR Madness / The Stolen Szechuan Sauce
- Malware Traffic Analysis (PCAPs)
- Josh Hickman's mobile reference images

---

## Author

**Rakibul Hoque Chowdhury** — SC-200 · SC-100 · AWS SAA-C03
[GitHub](https://github.com/rakibulhcrafat07)
