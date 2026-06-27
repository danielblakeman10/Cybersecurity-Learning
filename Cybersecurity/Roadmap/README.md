# Cybersecurity Learning Roadmap

> Comprehensive cybersecurity education path — from fundamentals to advanced specializations.

**Author:** Daniel Blakeman  
**Last Updated:** June 27, 2026  
**License:** MIT

---

## Table of Contents

- [Overview](#overview)
- [Phase 1: Foundations (Weeks 1-4)](#phase-1-foundations-weeks-14)
- [Phase 2: Core Security (Weeks 5-12)](#phase-2-core-security-weeks-512)
- [Phase 3: Specializations (Weeks 13-24)](#phase-3-specializations-weeks-1324)
- [Phase 4: Advanced & Leadership (Weeks 25-36)](#phase-4-advanced--leadership-weeks-2536)
- [Certifications](#certifications)
- [Tools & Platforms](#tools--platforms)
- [Hands-On Practice](#hands-on-practice)
- [Building Your Portfolio](#building-your-portfolio)

---

## Overview

This roadmap takes you from cybersecurity fundamentals to advanced specializations. Designed for someone with IT/sysadmin/DevOps experience who wants to break into security professionally.

**Prerequisites:** Basic networking (TCP/IP, subnetting), Linux/Windows administration, scripting (Python/Bash)

---

## Phase 1: Foundations (Weeks 1-4)

### Week 1-2: Networking & Systems

| Topic | Resources | Goal |
|---|---|---|
| TCP/IP Model | Network+ study guide, Cisco NetAcad | Understand OSI layers 1-7 |
| Subnetting & CIDR | subnetting.net, practice exercises | Master IP addressing |
| DNS, DHCP, HTTP/S | RFC documents, Wireshark captures | Understand protocols |
| Linux Fundamentals | Linux Journey, OverTheWire Bandit | Comfortable with CLI |
| Windows Administration | Microsoft Learn, Active Directory basics | User/group management, GPO |

### Week 3-4: Security Fundamentals

| Topic | Resources | Goal |
|---|---|---|
| CIA Triad & Security Principles | Cybrary, Professor Messer | Core security concepts |
| Cryptography Basics | Khan Academy, Crypto 101 | Symmetric/asymmetric, hashing |
| Authentication & Authorization | OAuth, SAML, OIDC overviews | Identity concepts |
| Risk Management | NIST RMF, ISO 27001 overview | Risk assessment methodology |
| Compliance Frameworks | GDPR, HIPAA, PCI-DSS basics | Know what they are and why |

---

## Phase 2: Core Security (Weeks 5-12)

### Week 5-6: Defensive Security (Blue Team)

| Topic | Tools | Practice |
|---|---|---|
| SIEM Concepts | Splunk Free, ELK Stack | Build a log monitoring pipeline |
| IDS/IPS | Snort, Suricata, Suricata rules | Deploy and tune signatures |
| Firewalls | pfSense, iptables/nftables, nftables | Configure network segmentation |
| Endpoint Security | Wazuh, OSSEC | Deploy EDR-like monitoring |
| Log Analysis | Kibana, Grafana | Detect attack patterns |

### Week 7-8: Vulnerability Management

| Topic | Tools | Practice |
|---|---|---|
| Vulnerability Scanning | Nessus Essentials, OpenVAS | Scan and triage findings |
| Patch Management | WSUS, Ansible, Rundeck | Automated patching workflows |
| Penetration Testing Basics | Kali Linux, nmap, Nessus | Perform authorized assessments |
| Bug Bounty Fundamentals | HackerOne, Bugcrowd | Start with passive recon on bug bounty programs |

### Week 9-10: Network Security

| Topic | Tools | Practice |
|---|---|---|
| Network Monitoring | Wireshark, Zeek, tcpdump | Deep packet analysis |
| Wireless Security | Aircrack-ng, wifite | Wi-Fi security testing |
| Network Hardening | CIS Benchmarks, Lynis | Harden Linux/Windows servers |
| DNS Security | DNSSEC, Pi-hole | Secure DNS infrastructure |
| Zero Trust Architecture | BeyondCorp concepts, OPA | Design zero-trust policies |

### Week 11-12: Application Security (AppSec)

| Topic | Tools | Practice |
|---|---|---|
| OWASP Top 10 | PortSwigger Academy, OWASP Guide | Fix vulns in OWASP Juice Shop |
| Secure Coding | SAST/DAST, SonarQube | Integrate security into CI/CD |
| API Security | Postman, OWASP API Top 10 | Test and secure REST APIs |
| Container Security | Trivy, Snyk, Clair | Secure Docker/K8s environments |
| Cloud Security | AWS Security Hub, Azure Defender | Cloud security posture management |

---

## Phase 3: Specializations (Weeks 13-24)

### Choose 2-3 Paths

#### Path A: Security Operations (SOC)

| Topic | Tools | Cert Focus |
|---|---|---|
| SOC Operations | Splunk, Sentinel, QRadar | CompTIA CySA+ |
| Threat Intelligence | MISP, VirusTotal, MITRE ATT&CK | Threat hunting methodologies |
| Incident Response | TheHive, TheHive, MISP | IR playbook development |
| Forensics | Autopsy, FTK Imager, Volatility | Memory/disk forensics |
| Threat Hunting | Elastic, Sigma rules | Proactive threat detection |

#### Path B: Cloud Security

| Topic | Tools | Cert Focus |
|---|---|---|
| AWS Security | AWS IAM, Security Hub, GuardDuty | AWS Security Specialty |
| Azure Security | Azure AD, Defender for Cloud | SC-900, SC-200, AZ-500 |
| GCP Security | Cloud IAM, Security Command Center | Professional Security Engineer |
| Infrastructure as Code Security | Terrascan, Checkov, tfsec | IaC security scanning |
| Kubernetes Security | Falco,kube-bench, OPA/Gatekeeper | CKS (Certified Kubernetes Security) |

#### Path C: GRC (Governance, Risk, Compliance)

| Topic | Tools | Cert Focus |
|---|---|---|
| Risk Management | RSA Archer, OpenGRC | CRISC, CISA |
| Compliance Auditing | AuditBoard, Vanta | ISO 27001 Lead Auditor |
| Security Policies | Policy management tools | CISM |
| Third-Party Risk | ServiceNow GRC, OneTrust | Risk assessment frameworks |
| Business Continuity | Disaster recovery planning | BCI, DRI |

#### Path D: Offensive Security (Red Team)

| Topic | Tools | Cert Focus |
|---|---|---|
| Network Penetration Testing | Metasploit, Burp Suite | eJPT, OSCP |
| Web App Testing | PortSwigger, OWASP ZAP | OSWE |
| Active Directory Attacks | BloodHound, CrackMapExec, Impacket | OSCP, CRTO |
| Social Engineering | SET, Gophish | CRTE |
| Wireless/Hardware | Flipper Zero, HackRF | eWPT |

---

## Phase 4: Advanced & Leadership (Weeks 25-36)

### Advanced Technical Skills

| Topic | Tools | Practice |
|---|---|---|
| Malware Analysis | Ghidra, IDA Free, x64dbg | Static/dynamic analysis labs |
| Reverse Engineering | Radare2, Binary Ninja | Crackme challenges |
| Exploit Development | Exploit-DB, Shellstorm | Buffer overflow, ROP chains |
| Advanced Threat Detection | Sigma, YARA, Suricata custom rules | Write detection rules |
| Security Architecture | Threat modeling (STRIDE, DREAD) | Design secure systems |

### Leadership & Management

| Topic | Focus | Cert Focus |
|---|---|---|
| Security Strategy | Align security with business goals | CISSP, CISM |
| Team Leadership | Build and manage security teams | Management best practices |
| Communication | Technical writing, executive briefings | Presentation skills |
| Budgeting | Security investment justification | ROI/ROI calculations |
| Vendor Management | Security tool selection and evaluation | RFP/RFI processes |

---

## Certifications

### Entry Level (0-2 years)

| Cert | Prerequisites | Cost | Focus |
|---|---|---|---|
| **CompTIA Security+** | Network+, basic security | $392 | Foundational security |
| **eJPT** (eLearnSecurity) | None | $299 | Hands-on pentesting |
| **CompTIA CySA+** | Security+ or equivalent | $332 | Security analytics |
| **AWS Cloud Practitioner** | None | $100 | Cloud fundamentals |

### Intermediate (2-5 years)

| Cert | Prerequisites | Cost | Focus |
|---|---|---|---|
| **OSCP** (OffSec) | eJPT recommended | $1,649 | Penetration testing |
| **Azure Security Engineer** | AZ-900 recommended | $166 | Azure security |
| **GIAC GSEC** | None | $2,799 | Security fundamentals |
| **CEH** (EC-Council) | None | $1,199 | Ethical hacking |
| **CCSP** (ISC)² | CISSP + 3 years exp | $599 | Cloud security |

### Advanced (5+ years)

| Cert | Prerequisites | Cost | Focus |
|---|---|---|---|
| **CISSP** (ISC)² | 5 years exp | $749 | Security leadership |
| **CISM** (ISACA) | 5 years exp | $760 | Information security management |
| **OSWE** (OffSec) | OSCP recommended | $1,649 | Advanced web exploitation |
| **SANS GIAC** (various) | Varies | $2,799+ | Specialized security |

---

## Tools & Platforms

### Essential Toolkit

| Category | Tools |
|---|---|
| **Linux** | Kali, Parrot OS, Ubuntu Server |
| **Virtualization** | VirtualBox, VMware, Proxmox |
| **Databases** | PostgreSQL, MySQL, MongoDB |
| **Scripting** | Python, Bash, PowerShell |
| **Containers** | Docker, Kubernetes |
| **IaC** | Terraform, Ansible, CloudFormation |
| **Monitoring** | Prometheus, Grafana, ELK Stack |
| **Cloud** | AWS, Azure, GCP |

### Practice Platforms

| Platform | Focus | Cost |
|---|---|---|
| **TryHackMe** | Guided security training | Free + Paid |
| **Hack The Box** | Penetration testing labs | Free + Paid |
| **PortSwigger Academy** | Web application security | **Free** |
| **PentesterLab** | Web security exercises | Paid |
| **OverTheWire** | Linux security challenges | **Free** |
| **RangeForce** | Corporate security training | Varies |
| **LetsDefend** | SOC/SIEM training | Free + Paid |
| **Blue Team Labs** | Defensive security | Free + Paid |

---

## Hands-On Practice

### Home Lab Setup

```
┌─────────────────────────────────────────────┐
│           Security Operations Lab            │
│                                              │
│  ┌──────────────┐  ┌──────────────────────┐  │
│  │   Kali Linux │  │   Metasploitable     │  │
│  │  (Attack)    │  │   (Target - Linux)   │  │
│  └──────────────┘  └──────────────────────┘  │
│                                              │
│  ┌──────────────┐  ┌──────────────────────┐  │
│  │  Wazuh/MGR   │  │  Windows 10/11       │  │
│  │  (SIEM/EDR)  │  │  (AD Domain Member)  │  │
│  └──────────────┘  └──────────────────────┘  │
│                                              │
│  ┌──────────────┐  ┌──────────────────────┐  │
│  │  pfSense     │  │  Burp Suite          │  │
│  │  (Firewall)  │  │  (Web Testing)       │  │
│  └──────────────┘  └──────────────────────┘  │
│                                              │
│  VirtualBox / VMware / Proxmox                │
└─────────────────────────────────────────────┘
```

### Weekly Practice Schedule

| Day | Activity | Time |
|---|---|---|
| Monday | Read security article/paper | 30 min |
| Tuesday | Hands-on lab (TryHackMe/HTB) | 60 min |
| Wednesday | Practice scripting/automation | 45 min |
| Thursday | Tool deep-dive (nmap, Wireshark, etc.) | 60 min |
| Friday | Write blog post or documentation | 30 min |
| Weekend | CTF, project, or certification study | 3-4 hrs |

---

## Building Your Portfolio

### What to Build

1. **Home Lab Documentation** — Architecture, configs, lessons learned
2. **Write-ups** — CTF solutions, HTB machines, vulnerability reports
3. **Security Tools** — Open-source contributions or custom scripts
4. **Blog/Articles** — Security analysis, tool reviews, tutorials
5. **GitHub** — Clean, documented repos with READMEs
6. **Bug Bounty Reports** — Public disclosure (if applicable)

### Pro Tips

- Quality over quantity — one well-written report > ten shallow ones
- Document everything — your process matters as much as the result
- Contribute to open-source security tools
- Network: attend BSides, DEF CON, local security meetups
- Stay current: follow security blogs, podcasts, Twitter/X infosec community

---

*Built by Daniel Blakeman — DevSecOps, Platform Engineering, AI Infrastructure.*
