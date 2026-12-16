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


<img width="1348" height="689" alt="CISCO" src="https://github.com/user-attachments/assets/1b459b4c-2f5a-4eb5-8388-665ad021fb71" />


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





Watching for Attacks


To catch hackers early, the network watches for strange activity and sends warnings right away.

Fast warnings: IT gets an alert right away if someone fails to log in 10 or more times on one account in 5 minutes, if a new admin account is made, if antivirus finds a virus that is not cleaned up within an hour, or if a backup fails.

Daily checks: Someone checks the blocked firewall logs every day to spot weird traffic.

All logs in one place: Logs from computers, servers, and the firewall go into one main tool (like Wazuh). If one address has lots of failed logins and then gets in, the tool sends a high alert and blocks that address.

Updates and saved logs: Updates are checked against the NIST list, and the biggest dangers on the CISA list get fixed first. All security logs are saved for at least 90 days.

Watching for secret crypto miners: Checking CISA for cudominer.exe and reading CISA's advice on hidden crypto mining showed why we must watch for unknown programs. Secret miners steal computer power, slow devices down, and raise power or cloud bills, so keeping antivirus on, updating software, limiting admin powers, and watching logs helps catch them early.

https://www.cisa.gov/staying-secure-large-scale-events

Windows Event Numbers to Watch

4625 (Failed login): Lots of these mean someone might be guessing passwords.

4624 (Good login): Checked right after failed logins to see if the hacker got in.

4720 (New account): Someone made a new user account, which could be a secret way back in.

4672 (Admin powers): Someone was given full admin control.

1102 or 104 (Logs deleted): Someone erased the logs to hide what they did.

TryHackMe.com https://tryhackme.com/room/introtosiem?utm_campaign=social_share&utm_medium=social&utm_content=share-completed-room&utm_source=copy&share_date=2026-12-15&sharerId=6ad159e13b65d2c21c39bc41 


<img width="1332" height="674" alt="Try Hack ME - SIEM cudominder exe " src="https://github.com/user-attachments/assets/016c3950-d231-4d24-8bd4-f4f8b99a8c7f" />
<img width="1365" height="682" alt="Try Hack ME - SIEM cudominder exe  png I" src="https://github.com/user-attachments/assets/9a599111-089a-45ff-a92a-57d6b37b469b" />

<img width="554" height="504" alt="Watch for Attackers screen 1 " src="https://github.com/user-attachments/assets/ee0d8c3b-0371-4f25-8725-c098f12b5b53" />

<img width="1358" height="691" alt="Watch for Attacks screen " src="https://github.com/user-attachments/assets/3fd3e947-5865-4664-8805-21265ebbe0ff" />


Safe Web and Email


To keep websites, emails, and saved files safe from snooping and fakes, the company uses strong locks and checks.

Safe web browsing only (Lab 2.2): In the lab, logging in on plain HTTP showed the username and password in plain sight. To stop this, the company uses HTTPS everywhere, sends regular web traffic (port 80) straight to HTTPS, and turns on HSTS so browsers always use a locked connection.

Stopping fake emails (Lab 1.2): The company sets up SPF, DKIM, and DMARC so outsiders cannot pretend to be the company. Staff also check the From, Return-Path, and Reply-To email addresses—if they do not match, it is likely a scam email.

Fast action on scam emails: If a phishing email gets through, IT blocks the sender, deletes the message from every inbox, and resets passwords right away if anyone clicked the link.


<img width="1043" height="697" alt="Skillsfor change developer tools and certificate " src="https://github.com/user-attachments/assets/3d8f704f-615d-4d48-94ae-735011f0473e" />


<img width="1291" height="711" alt="Skillsfor change developer tools and certificate  I" src="https://github.com/user-attachments/assets/67fbbca7-e1a2-4a9d-afe7-cba058907974" />

<img width="1303" height="682" alt="AP address " src="https://github.com/user-attachments/assets/32d16683-344e-46fe-988a-623c86577a7a" />

<img width="1283" height="680" alt="IP Address 1" src="https://github.com/user-attachments/assets/c21e97ea-8492-49b5-9d93-b37a4ebfe5e0" />


Protecting saved data. Backups are checked with SHA-256 digital fingerprints to make sure no one changed them. Saved files are scrambled with encryption, passwords are stored as scrambled hashes instead of plain words, and website security certificates come from a trusted provider.

<img width="1341" height="645" alt="Github - SHA2 " src="https://github.com/user-attachments/assets/9621122c-6963-4d86-8dcd-b3ae52ba5ee8" />

<img width="1354" height="644" alt="Github - SHA2  I" src="https://github.com/user-attachments/assets/74a007bb-a402-4e18-9489-204e28a4f8e3" />

<img width="1359" height="641" alt="Github - SHA2  II " src="https://github.com/user-attachments/assets/7de13024-f998-470f-bce5-306955baf845" />

Testing the Defenses

Checking open doors with Nmap: I use Nmap to check which network doors (ports) are open and what software is running behind them.   Guest access stays blocked: From the guest network, ports should show as filtered (blocked by a firewall) so guests cannot reach internal computers.   Staff access stays limited: From the staff network, only needed services should stay open, while risky old services like Telnet (port 23) and FTP (port 21) stay closed.   Checking for old software risks: I look up the software versions found during scans in the NIST database (NVD) to spot known weaknesses and outdated versions.   Checking public exposure safely: I check what information is publicly visible online using Google searches, URLScan.io, and VirusTotal instead of probing private systems.   Staying within legal limits: Because this company is fictional, I only test against the allowed practice site scanme.nmap.org and my own lab machine—scanning random or unauthorized networks without permission can break the law in Canada.   

Screenshots shows how an analyst checks what an organization exposes publicly without touching its servers directly. 

<img width="1279" height="667" alt="Testing and Defense - screen I" src="https://github.com/user-attachments/assets/c0313f38-15d5-4ace-ba3f-5a56329af316" />

<img width="1200" height="632" alt="Testing and Defense - screen II" src="https://github.com/user-attachments/assets/997352a2-46b0-4c4a-87a7-29927380d723" />

<img width="1153" height="648" alt="Testing and defense III" src="https://github.com/user-attachments/assets/8ca21947-b869-4989-b4be-f439b0d50415" />


Below screenshots show how to check open ports safely and see if a software version has known security issues.

<img width="1249" height="672" alt="NIST I " src="https://github.com/user-attachments/assets/ee534363-ca17-40df-8cd9-fe14a7ed8ae1" />

<img width="1282" height="619" alt="Hackertarget I" src="https://github.com/user-attachments/assets/c3e19713-ddaa-41e4-80e4-a59798dac7e9" />


If Ransomware Hits


Prepare: Decide ahead of time who handles what (such as who leads the response, handles technical fixes, manages privacy rules, and talks to people). Keep clean offline backups and an up-to-date contact list.

Detect: Treat a security alert or a ransom note as a top-priority emergency right away.

Contain: Disconnect affected computers from the network to stop spreading, but leave them powered on so clues in active memory (RAM) are not wiped out. Block the attacker's addresses, and avoid signing into main servers with accounts that might already be stolen.

Recover: Rebuild infected computers from clean copies, restore clean backups, reset passwords, and turn on multi-factor authentication (MFA).

Report: Under PIPEDA, notify the Privacy Commissioner and affected people if there is a real risk of serious harm, and keep breach records for 24 months (for healthcare data under Ontario PHIPA, notify the privacy commissioner without delay when health information is exposed or stolen).

Learn: Review what happened after the dust settles and practice the response plan at least once a year.

Do not pay the ransom: Paying does not guarantee you will get your files back or stop further demands, and it does not erase your legal duty to report the breach.

*This exercise lets you practice making calm, step-by-step decisions during a simulated ransomware attack without needing any software.

If Ransomware Hits Law Firm 

Group jobs: IT unplugs infected computers and blocks bad addresses; Servers stays on at first to save clues, then gets wiped and restored; Staff reports alerts, stops using infected PCs, and resets passwords with two-step sign-in (MFA); Clients gets clear updates if their info was affected.

Stop the spread: Unplug infected machines from the network right away, leave power on so memory clues stay, and don't use admin logins that might be stolen. 

Report and don't pay: Under PIPEDA, notify the Privacy Commissioner and affected people if there's a real risk of serious harm, and keep records for 24 months (under PHIPA, report health data breaches right away). Never pay the ransom. 

Rebuild and practice: Rebuild from clean copies, restore clean backups, reset passwords with MFA, and practice once a year. 


Biggest Risks

Risk score: Likelihood (1–5) × impact (1–5). 20+ = critical, 12–19 = high, 6–11 = medium.

Phishing steals passwords (20 – Critical): Add two-step sign-in (MFA), email checks (DMARC), and staff training in 14 days.

Shared admin accounts (16 – High): Give each admin their own account in 14 days.

Ransomware spreads to servers (15 – High): Separate network zones, tighten access rules, and keep safe backups in 30 days.

Lost or stolen laptop (15 – High): Turn on BitLocker encryption and remote wipe in 7 days.

Guest Wi-Fi reaches internal network (8 – Medium): Test guest blocks in 7 days.

Recovery plan never tested (8 – Medium): Run a yearly drill and test restores every 3 months in 60 days.

Ownership: Every risk has someone in charge and a clear deadline.

See table for the reference  Attach Biggest Risk screenshot

<img width="800" height="404" alt="Biggest Risk - table " src="https://github.com/user-attachments/assets/e9f67b8e-050d-4541-9a2e-e44e1c81899d" />


Conclusion

This plan protects a small law firm with layers of safety. Splitting the network stops a hacker from reaching everything, while strict firewall rules and locked-down computers make breaking in much harder. Watching logs, having a response plan, and testing backups also help the firm get back on its feet fast. Through this project, I practiced splitting networks, setting firewall rules, locking down Windows and Linux computers, checking logs, planning responses, and scoring risks—and next steps could add a stronger firewall, tighter network checks, and a full monitoring system.


Labs Used in This Project



Lab 1.2: Phishing emails

Lab 1.3: Packet Tracer

Lab 2.1: Routing and traceroute

Lab 2.2: HTTP and HTTPS

Lab 3.1: Windows hardening

Lab 3.2: Linux permissions

Lab 4.1: OSINT

Lab 4.2: Nmap

Lab 5.2: Hashing and certificates

Lab 6.1: Windows event logs

Lab 6.2: SIEM and vulnerabilities

Lab 7.1: Ransomware tabletop

Lab 7.2: Risk matrix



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
