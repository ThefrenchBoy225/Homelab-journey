# 🏠 Homelab Journey

Documenting my hands-on journey building a home lab to develop practical IT and cybersecurity skills — as I work toward breaking into the field without a traditional IT degree.

## About Me
I hold a **CompTIA Security+** certification and am actively building practical, hands-on experience through a self-built home lab, targeting entry-level roles in **IT Support / Help Desk** and **Cybersecurity**.

## Why This Repo
Certifications prove knowledge — this repo proves I can actually *do* the work. Every entry documents something I built, broke, and fixed, including the real troubleshooting (not just the parts that worked perfectly the first time).

## Lab Environment
- **Hardware:** MacBook (Apple Silicon)
- **Hypervisor:** UTM
- **VMs so far:**
  - Ubuntu 26.04 LTS (base Linux practice)

## What's Documented Here
- [Journal](./journal.md) — chronological log of what I built, issues I hit, and how I solved them
- More sections (network diagrams, write-ups, scripts) will be added as the lab grows

## Screenshots
![Ubuntu Login](./screenshots/Ubuntu-login.webp)
*Ubuntu 26.04 LTS running as a VM in UTM on Apple Silicon*

![Terminal Practice](./screenshots/terminal-Commands.webp)
*Practicing basic Linux CLI commands: mkdir, cd, touch, ls*

## Roadmap
## Roadmap

### Completed
- [x] Set up hypervisor (UTM) and Ubuntu Server VM
- [x] Set up SSH key-based access
- [x] Simulate an SSH brute-force attack (Hydra) and analyze it in Wireshark
- [x] Defend with fail2ban and automated email alerting
- [x] SIEM monitoring with Wazuh, Splunk, and a self-hosted ELK Stack
- [x] Vulnerability scanning with nmap and remediation of real findings
- [x] Incident response report (NIST SP 800-61) and security policy suite (NIST CSF 2.0)
- [x] Azure cloud security: Entra ID users, groups, and least-privilege RBAC
- [x] Build Active Directory lab (Windows Server 2022 domain controller on Azure)
- [x] OUs, security groups, Group Policy, password and lockout policies
- [x] PowerShell automation for onboarding, offboarding, and account audits
- [x] Forward domain controller logs to a SIEM and write a custom detection rule
- [x] AD Recycle Bin recovery and directory audit logging
- [x] Harden internet-exposed RDP and verify with Azure IP flow verify
- [x] Microsoft Defender for Endpoint onboarding and alert triage
- [x] Patch management: 2,292 vulnerabilities down to 23, verified with KQL

### Next
- [ ] Microsoft Sentinel SIEM with KQL analytics rules
- [ ] Microsoft Intune endpoint management
- [ ] Backup and disaster recovery (Windows Server Backup / Azure Backup)
- [ ] Network segmentation (pfSense/OPNsense)
- [ ] Penetration testing against intentionally vulnerable VMs, with a written report

### Attempted
- Kali Linux VM in UTM: blocked by an unresolved display/boot issue on Apple Silicon (documented in the journal)

## Connect
Feel free to reach out or follow along — [LinkedIn](https://www.linkedin.com/in/kareem-sodeeq-917483250/)
