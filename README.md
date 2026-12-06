# 🏠 Homelab Journey

Hands-on IT support and cybersecurity lab, documented from day one: 36 journal entries covering Active Directory, endpoint security, SIEM monitoring, patch management, and automation, including the troubleshooting, not just the parts that worked first time.

## About Me
I'm **Sodeeq Kareem**, a CompTIA Security+ certified IT support professional based in Ontario, Canada, bilingual in English and French. I'm building practical experience toward roles in **IT Support / Service Desk** and **Cybersecurity**, without a traditional IT degree.

## Why This Repo
Certifications prove knowledge. This repo proves I can do the work. Every entry records what I built, what broke, how I diagnosed it, and how I verified the fix.

## Highlights
| Area | What I did |
| --- | --- |
| Active Directory | Built a Windows Server 2022 domain controller on Azure: OUs, groups, Group Policy, password and lockout policies, AD Recycle Bin recovery |
| Help desk automation | PowerShell scripts for bulk onboarding, offboarding, and monthly account audits under a least-privilege service account |
| Endpoint security | Onboarded the DC to Microsoft Defender for Endpoint, investigated an alert's process tree, and closed it with a documented classification |
| Patch management | Brought the server from 2,292 vulnerabilities to 23, traced the rest to an unused app, and verified the fix with KQL in Advanced hunting |
| SIEM & detection | Monitored with Wazuh, Splunk, and ELK; investigated brute-force and lockouts; wrote a custom Wazuh detection rule |
| Network security | Restricted internet-exposed RDP and proved it with Azure IP flow verify; analyzed attack traffic in Wireshark |
| GRC & incident response | NIST SP 800-61 incident report and a NIST CSF 2.0 security policy suite |

## Lab Environment
- **Local:** MacBook (Apple Silicon) running UTM with an Ubuntu Server 26.04 VM
- **Cloud:** Microsoft Azure: Windows Server 2022 domain controller (`homelab.local`) and Microsoft Entra ID
- **Security tools:** Microsoft Defender for Endpoint and Defender for Cloud, Wazuh, Splunk, ELK Stack, fail2ban, nmap, Wireshark

## Repository Contents
- [Journal](./journal.md): chronological log of every entry
- [scripts/](./scripts): PowerShell help desk automation
- [reports/](./reports): incident response report, security policy suite, AD structure reference
- [reports/detections/](./reports/detections): custom Wazuh detection rule
- [screenshots/](./screenshots): evidence for every entry

## Featured Screenshots
![Defender after patching](./screenshots/entry35-14-defender-after-medium-23.png)
*Patching cut Defender-discovered vulnerabilities from 2,292 to 23*

![Process tree investigation](./screenshots/entry34-11-process-tree.png)
*Investigating a Defender for Endpoint alert through its process tree*

![Custom detection rule](./screenshots/entry31-05-custom-rule-100100-fired.png)
*Custom Wazuh rule I wrote, firing on a deleted scheduled task*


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
