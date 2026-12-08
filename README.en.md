# homelab-cyber: building an SMB security program, from infrastructure to governance

[🇫🇷 Français](README.md)  ·  🇬🇧 English

Personal lab built during my Master's in Cybersecurity. My program is generalist and covers every area of the field; I am especially interested in **Identity and Access Management (IAM), governance and compliance**, where I aim to specialize. Lab after lab, I build the complete security program of a fictional but realistic company, using open-source tools and recognized frameworks (NIST CSF 2.0, ISO/IEC 27001:2022, SOC 2, Quebec's Law 25).

> **Nordel Conseil inc.** (fictional): a 45-employee Quebec SMB that publishes **PaieNord**, a cloud payroll application hosted on AWS (ca-central-1). It processes the payroll data of about 38,000 people for 620 clients, including Banque Boréale, which is subject to OSFI Guideline B-10. All data in this repository is fictional.

## What this repository demonstrates

- **Designing** a segmented architecture and a firewall policy justified rule by rule.
- **Validating** instead of assuming: every control is tested, including what must fail, and the gaps found are documented like an audit log.
- **Linking technical work to compliance**: each deliverable maps to NIST CSF 2.0, CIS Controls, SOC 2 or Law 25 requirements.
- **Communicating**: clear write-ups in French and English, for technical readers and executives alike.

## Architecture

Three trust zones separated by an OPNsense firewall, default deny. Details and diagram: [`docs/architecture.md`](docs/architecture.md) (in French).

![Lab architecture: three zones behind the OPNsense firewall](schemas/lab00-architecture.png)

| Zone | Network | Contents |
|---|---|---|
| LAN | 10.10.10.0/24 | Employee workstations, admin workstation |
| SERVERS | 10.10.20.0/24 | `srv-services` (Ubuntu Server 24.04 LTS, Docker): SSO, SIEM, GRC… |
| LAB | 10.10.99.0/24 | Attack machines and vulnerable targets, isolated |

**Environment:** VMware Workstation Pro on a Windows 11 laptop (Intel Core Ultra 7, 16 GB RAM). Memory is managed as a budget: the core (firewall and server) plus one other VM at a time.

## Roadmap

| Lab | Topic | Domain | Status |
|---|---|---|---|
| 00 | [Lab infrastructure: segmentation, firewall, key-based SSH](docs/lab-00/README.md) | Network, hardening | ✅ Done |
| 01 | Governance: program charter, roles (RACI), first policies | Governance | ⏳ In progress |
| 02 | Risk assessment and treatment | Risk | ⬜ Planned |
| 03 | SSO, MFA and RBAC with Keycloak | **IAM** | ⬜ |
| 04 | Active Directory: deploy, harden, audit | **IAM** | ⬜ |
| 05 | Identity governance and access reviews (midPoint) | **IAM / IGA** | ⬜ |
| 06 | Privileged access and secrets management | **IAM / PAM** | ⬜ |
| 07 | Applied cryptography and PKI | Cryptography | ⬜ |
| 08 | Law 25: privacy incident, register, privacy impact assessment | Privacy | ⬜ |
| 09 | Hardening and technical compliance (CIS) | Hardening | ⬜ |
| 10 | Centralized logging and SIEM (Wazuh) | Detection | ⬜ |
| 11 | Vulnerability management | Vulnerabilities | ⬜ |
| 12 | Network security and intrusion detection | Network | ⬜ |
| 13 | Application security and DevSecOps | Applications | ⬜ |
| 14 | Incident response: plan, tooling, crisis management | Incidents | ⬜ |
| 15 | Digital forensics | Forensics | ⬜ |
| 16 | Ransomware: detection and tabletop exercise | Incidents | ⬜ |
| 17 | Business continuity and immutable backups | Resilience | ⬜ |
| 18 | Third-party risk management | Third parties | ⬜ |
| 19 | Cloud and container security (Kubernetes) | Cloud | ⬜ |
| 20 | NIST CSF 2.0 gap analysis and roadmap | Compliance | ⬜ |
| 21 | Preparing for and going through a SOC 2 audit | Audit | ⬜ |
| 22 | Security awareness and phishing simulation | Human factor | ⬜ |
| 23 | Adversary emulation and detection engineering | Detection | ⬜ |
| 24 | Capstone project | Synthesis | ⬜ |

## Highlights

**Lab 00: three gaps found by testing my own configuration and reviewing my evidence**
- A firewall policy that was **silently overridden** by default allow rules left active above it. I caught it because a test that should have failed succeeded, and confirmed it using the reply's TTL.
- A legitimate block fixed with a **narrow exception** instead of broadening an existing rule, which would have let a compromised server map the internal network.
- An NTP rule set to TCP instead of UDP, caught while reviewing my screenshots: the server was not syncing its clock, which would have skewed log timestamps.

→ [Evidence: 14 annotated screenshots](preuves/lab-00/README.md) (in French)

→ [Findings and fixes](docs/lab-00/constats-et-corrections.md) (in French)

### Main difficulty, and what I learned

Installing the machines was straightforward. The real learning curve was **firewall rule logic**: understanding that rule direction (`in` / `out`) is judged from the firewall's point of view, that the first matching rule wins, that a stateful firewall lets replies back automatically, and that hosts in the same subnet talk directly without ever reaching the firewall.

## Repository layout

```text
homelab-cyber/
├── README.md / README.en.md   overview (French / English)
├── docs/                      architecture and per-lab write-ups
├── configs/                   SSH hardening, OPNsense aliases
├── preuves/                   evidence screenshots (naming convention)
└── schemas/                   draw.io diagrams (PDF and PNG)
```

## Repository security rules

- **No secrets**: no passwords, private keys, tokens or raw configuration exports (see [`.gitignore`](.gitignore)).
- **Fictional data** only.
- **Screenshots reviewed** before publishing.

## Tools

**Already used (Lab 00):** VMware Workstation Pro · OPNsense · Ubuntu Server 24.04 LTS · Docker and Docker Compose · OpenSSH · draw.io

**Planned for the upcoming labs:**

| Area | Tools | Labs |
|---|---|---|
| Lab platforms | Windows Server 2022 · Windows 11 · Kali Linux · PostgreSQL · KeePassXC | 04 to 24 |
| Risk management and governance | NIST SP 800-30 · ISO/IEC 27005 · CISO Assistant | 02, 20 |
| SSO, MFA and RBAC | Keycloak · oauth2-proxy · Grafana | 03 |
| Active Directory | PowerShell · PingCastle · BloodHound CE | 04 |
| Identity governance (IGA) | midPoint | 05 |
| Privileged access and secrets (PAM) | Teleport · OpenBao | 06 |
| Cryptography and PKI | OpenSSL · Nginx | 07 |
| Hardening and technical compliance | Lynis · Ubuntu Security Guide (USG) · OpenSCAP · HardeningKitty · Ansible | 09 |
| Logging and SIEM | Wazuh · Sysmon | 10, 23 |
| Vulnerability management | Greenbone (OpenVAS) · Trivy · EPSS · CISA KEV catalog | 11, 13, 19 |
| Network security and intrusion detection | Suricata · Zeek · Wireshark · tcpdump · Nmap | 12 |
| Application security and DevSecOps | OWASP Juice Shop · OWASP ZAP · Semgrep · Gitleaks · GitHub Actions | 13 |
| Incident response | DFIR-IRIS | 14 |
| Digital forensics | Volatility 3 · Hayabusa · Chainsaw · Velociraptor · ExifTool | 15 |
| Backup and recovery | restic · rest-server | 17 |
| Cloud and containers | kind (Kubernetes) · kubectl · kube-bench · Falco | 19 |
| Phishing simulation | GoPhish · Mailpit | 22 |
| Adversary emulation and detection engineering | Atomic Red Team · Sigma rules · MITRE ATT&CK Navigator | 23 |

## Author

**Rick Lionel ONANA** · Master's student in Cybersecurity (Quebec, Canada) · Strong interest in IAM, governance and compliance
[LinkedIn](https://www.linkedin.com/in/rlo/)
