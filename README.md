# [Jurgita Szpunar] - SOHO Network Defense Blueprint 
![Ontario PHIPA](https://img.shields.io/badge/Privacy-Ontario_PHIPA_%26_PIPEDA-102C57?style=for-the-badge)
![NIST 800-171](https://img.shields.io/badge/Governance-NIST_SP_800--171_%2F_CMMC-0096A9?style=for-the-badge)
![Windows Event Forensics](https://img.shields.io/badge/Blue_Team-Event_ID_4625_%26_SIEM-D98324?style=for-the-badge)
![Post-Quantum Ready](https://img.shields.io/badge/Crypto--Agility-NIST_FIPS_203_%2F_204-9F1239?style=for-the-badge)

📍 Greater Toronto Area, Ontario, Canada | 🔗 [(https://www.linkedin.com/in/jurgitaszpunar/)] | 📧 [szpunarjurgita@gmail.com]
> **Target Roles:**  Network Support Analyst (NOC 22220), Junior SOC Analyst, Systems Administrator.
---
Executive Summary

True North Legal Partners is a 25-person law firm in Toronto that protects sensitive client files, so a cyberattack or outage would seriously hurt both clients and the business. To keep the firm safe, I designed a practical security plan that splits the network into four separate zones—staff, servers, IT, and guests—and uses strict firewall rules to block everything except necessary traffic. I also created security settings for the firm's Windows 11 computers, set up backups that can restore key systems within four hours, and wrote clear plans for watching for threats, handling ransomware, and tackling the biggest risks first. Finally, I built and tested the network in Cisco Packet Tracer to prove that staff can access the servers, guests can only use the internet, and staff cannot get into IT systems.

About The Company

True North Legal Partners LLP is a 25-person law firm in Toronto, Ontario that protects sensitive client case files, contracts, billing records, and emails. Because the firm must follow Canada's PIPEDA privacy law and the Law Society's strict confidentiality rules, its main security goals are to keep client data private, keep daily operations running, stop attacks from spreading, and recover quickly if something goes wrong. To achieve this, the firm focuses on defending against its biggest everyday risks, including phishing emails, ransomware, lost laptops, simple staff mistakes, and unsecured guest Wi-Fi.

Network Structure 


To keep the network secure, I divided it into four separate groups called VLANs—each with its own address range—so that if a hacker gets into one area, they cannot easily reach the others: 

Staff (VLAN 10, 10.20.10.0/24 for 23 computers), 

Servers (VLAN 20, 10.20.20.0/24 for three case management, file, and backup servers), 

IT (VLAN 30, 10.20.30.0/24 for two admin computers),  


Guests (VLAN 40, 10.20.40.0/24 for visitor devices). 

One main router connects to the internet and a central core switch, which branches out to smaller switches for Staff, Servers, and IT, while Guest Wi-Fi stays isolated with internet-only access. Servers and IT computers use fixed IP addresses, staff and guests receive theirs automatically through DHCP, unused switch ports are turned off, and only IT can manage the network equipment. The router uses each group's default gateway to pass traffic between VLANs, enforces firewall rules through access control lists (ACLs), and lowers every packet's Time to Live (TTL) by one to prevent endless loops—all of which I verified step-by-step in Cisco Packet Tracer's Simulation Mode.


TO BE DELIVERED!!!!

Network Design

I split the network into four separate groups (called VLANs) so everything stays organized and safe. If a hacker gets into one group, they cannot easily get into the others.

VLAN 10 (Staff): 10.20.10.0/24 for 23 staff computers

VLAN 20 (Servers): 10.20.20.0/24 for 3 servers (case files, documents, and backups)

VLAN 30 (IT): 10.20.30.0/24 for 2 IT computers

VLAN 40 (Guests): 10.20.40.0/24 for visitor phones and laptops

How It Works
One main router connects to the internet and to a main switch. That switch connects to smaller switches for Staff, Servers, and IT. Guest Wi-Fi is kept completely separate so visitors can only use the internet and cannot reach company files.

The router moves data between the groups and checks rules (ACLs) to block traffic that should not be allowed. Servers and IT computers keep the same address all the time, while Staff and Guests get theirs automatically. Unused ports on the switches are turned off, and only IT can change switch and router settings. Every group also uses the router as its main exit door (default gateway) so devices can reach outside their own group.

Packet Tracer Testing
In Packet Tracer, I watched a single piece of data move step by step from the computer, through the router and rule check, and out to its destination. Each time data passes through a router, its timer (TTL) drops by 1 so it cannot loop around the network forever.


<img width="1122" height="713" alt="Cisco PT" src="https://github.com/user-attachments/assets/a56cf740-2a07-4e68-8f98-a62514641fa0" />

<img width="1349" height="706" alt="Screenshot Router 2 " src="https://github.com/user-attachments/assets/a7df19f6-67fe-480e-8f70-a1c53ba5d8fd" />

<img width="691" height="717" alt="PC0 Screenshots " src="https://github.com/user-attachments/assets/cb7b749f-1c1b-4007-b92e-b64f1ba833fe" />

Firewall Rules

The main rule of the firewall is simple: block everything unless a rule specifically lets it through. This is called a "default-deny" setup.

Staff: Can reach the servers to open case files, but cannot reach the IT computers.

IT: Can reach every group on the network so they can fix problems.

Guests: Can only use the internet and are blocked from reaching any internal company devices.

Servers: Cannot start new connections to staff computers on their own.

Internet Traffic: Anything coming in from the internet that nobody asked for is blocked, while replies to requests our computers sent out are allowed.

Everything Else: Blocked by default.

What I Tested
A staff computer could reach the case-management server (worked).

A staff computer could not reach an IT computer (blocked).

A guest device could not reach any internal group (blocked).

A guest device could still use the internet (worked).

<img width="747" height="718" alt="PC2 - Guest screenshot" src="https://github.com/user-attachments/assets/5bdef540-ce62-4c85-b04c-b0fa550f94dc" />


Windows 11 and Linux Security


Every Windows 11 computer has basic protections turned on to block malware, protect data if a device is lost or stolen, and stop unauthorized changes.

Built-in protection: Windows Defender Firewall and antivirus stay turned on, drive encryption (BitLocker) and memory integrity are enabled, and automatic updates run with IT checking for patches every week.

Login and account rules: Passwords must be at least 14 characters long, accounts lock for 30 minutes after 5 failed login tries, and multi-factor authentication (MFA) is required for email and remote access.

Limited access: Staff use regular accounts while only IT has admin rights, prompts always ask before making big changes (UAC), Remote Registry is turned off, screens lock after 10 minutes, and only approved USB drives are allowed.

Staff training: Everyone completes phishing training once a year to spot fake emails and links.

On any Linux server, only the file owner can read or write client files (chmod 600), wide-open permissions like chmod 777 are not allowed, and people use normal accounts rather than the full admin (root) account for everyday work.

<img width="652" height="410" alt="Command Prompt - password and lockout settings" src="https://github.com/user-attachments/assets/9030e35b-6ab8-4c0f-94d2-87bfd3ebc238" />


Backups and Recovery


To make sure the company never loses important work or stays down for long after a crash or cyberattack, backups run on a regular schedule.

What gets backed up: The case-management server, client files, email, and billing data.

Backup schedule: A small backup runs every day to save new changes, and a full backup runs once a week.

The 3-2-1 rule: Keep 3 total copies of the data, saved on 2 different types of storage, with 1 copy stored offsite or in the cloud.

Ransomware protection: All backups are encrypted, and at least one copy is kept completely offline so ransomware cannot lock or delete it.

Recovery goals: Get the most critical systems back up and running within 4 hours, and make sure we never lose more than 24 hours' worth of work.

Testing and restore order: Test restoring files every 3 months to confirm the backups actually work. If a major outage happens, systems are brought back in this order:

Case-management server

Email

File shares

Billing

Guest Wi-Fi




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
