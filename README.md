# [Jurgita Szpunar] - SOHO Network Defense Blueprint 
![Ontario PHIPA](https://img.shields.io/badge/Privacy-Ontario_PHIPA_%26_PIPEDA-102C57?style=for-the-badge)
![NIST 800-171](https://img.shields.io/badge/Governance-NIST_SP_800--171_%2F_CMMC-0096A9?style=for-the-badge)
![Windows Event Forensics](https://img.shields.io/badge/Blue_Team-Event_ID_4625_%26_SIEM-D98324?style=for-the-badge)
![Post-Quantum Ready](https://img.shields.io/badge/Crypto--Agility-NIST_FIPS_203_%2F_204-9F1239?style=for-the-badge)

📍 Greater Toronto Area, Ontario, Canada | 🔗 [(https://www.linkedin.com/in/jurgitaszpunar/)] | 📧 [szpunarjurgita@gmail.com]
> **Target Roles:** Junior Healthcare Privacy & Security Officer | Junior GRC Analyst | Third-Party Risk
Auditor (TPRM) | SOC Analyst Tier 1
---
1. Executive Summary
Northbridge Legal Partners LLP is a 25-person law firm in Mississauga. This project builds a segmented, secure network that blocks attacks, protects client data, and recovers quickly.

2. Target Company Profile
• 25 staff; key asset is confidential client files.

4. Network Architecture and IP Addressing
• 4 VLANs: 
• Router, core switch, and 3 access switches; guest Wi-Fi is separate (Labs 1.3, 2.1)

5. Stateful Firewall Rules
1.  Allow Staff to Servers, and IT to all VLANs
2.  Allow Guest to the internet only
3.  Deny everything else (default-deny)


5. Windows 11 Endpoint Security Baseline
• Firewall, antivirus, and BitLocker on; automatic updates
• Standard accounts for staff; MFA; lockout after 5 wrong tries (Labs 3.1, 3.2)


6. Backup and Disaster Recovery Plan
• 3-2-1 backups (3 copies, 2 media types, 1 offsite)
• Recovery in 4 hours; data loss limit 24 hours

7. Monitoring and Alerting (SOC Readiness)
• Alert on failed logins and new admin accounts 
• Central SIEM and daily firewall log review (Labs 6.1, 6.2)

8. Secure Communications and Email Defense
• HTTPS only (Lab 2.2)
• SPF, DKIM, and DMARC against fake emails (Lab 1.2)

9. Verification and Attack Surface Testing
• Nmap scan shows outsiders only filtered ports (Labs 4.1, 4.2)


10. Incident Response Plan
1.  Contain: disconnect affected computers and block attacker IPs
2.  Recover: restore from backups and reset passwords
3.  Report to the Privacy Commissioner if harm is likely (Lab 7.1)

11. Risk Assessment and Remediation Plan
• Top risk: phishing (score 20, Critical); fix with MFA and DMARC
• Next: shared admin account and lost laptops (High); fix with unique accounts and BitLocker (Lab 7.2)

12. Conclusion
• Segmentation and strict rules limit damage
• Monitoring, an incident plan, and backups restore the firm quickly

### 🔐 Live Threat Triage & Post-Quantum CBOM Audit (Lab 9.2 - Dec 2026)
- Active Vulnerability Triage: Analyzed live 2026 actively exploited CVEs (`[INSERT YOUR CVE #1]` &
`[INSERT YOUR CVE #2]`) via the CISA KEV Catalog and mapped compensating controls against agentic
exploitation speed.
- Post-Quantum Crypto-Agility (CBOM): Built a 5-asset Cryptographic Bill of Materials mapping legacy
RSA/ECC clinical & enterprise assets to NIST FIPS 203 (ML-KEM) and FIPS 204 (ML-DSA) aligned with EO
14412 and the Dec 2026 ONCD/NSA/CISA PQC advisory.

## 📰 Late-2026 Cybersecurity Insights & Continuous Learning
- Agentic AI & Non-Production Risk (Nov 2026): Following the November 2026 Bell Canada "agentic" threat
actor breach of a pre-production Maximo provisioning environment, I emphasize strict network
segmentation and equal hardening across both production and staging/pre-prod infrastructure.
- Post-Quantum Crypto-Agility (Dec 2026): Tracking NIST FIPS 203 (ML-KEM) / FIPS 204 (ML-DSA) and the
December 2026 ONCD/NSA/CISA urgent migration advisory to protect long-lived healthcare PHI and
enterprise data against "Harvest Now, Decrypt Later" attacks.
