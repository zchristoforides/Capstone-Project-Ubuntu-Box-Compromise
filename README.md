# Capstone Project | Ubuntu Box Compromise
## Sanitization Notice
⚠️ *This write‑up intentionally omits exploit commands, credentials, and sensitive technical details to preserve the integrity of the original lab environment. The focus is on methodology, analysis, and lessons learned.*

---

## Environment Overview

### System Table
| Component   | Details                  |
|------------|--------------------------|
| Attacker   | Kali Linux (**[REDACTED: Attacker IP]**)   |
| Victim     | Ubuntu Server 16.04      |
| IP         | **[REDACTED: Target IP]**                 |
| Kernel     | 4.15.0‑142‑generic       |
| Hostname   | **[REDACTED: Hostname]**                  |
| Web User   | www‑data                 |
| Local User | **[REDACTED: Local Username]**            |

### Service Enumeration Table
| Port  | Service | Version  | Notes                               |
|-------|---------|----------|-------------------------------------|
| 80/tcp| Apache  | 2.4.18   | Hosts WordPress under **[REDACTED: Directory Name]**     |
| 22/tcp| SSH     | OpenSSH  | Allows login with recovered credentials     |
| 21/tcp| FTP     | vsftpd   | Not used in final attack chain      |

---

## Network Diagram 

```text
                +-----------------------+
                |     Kali Attacker     |
                |[REDACTED: Attacker IP]|
                +-----------+-----------+
                            |
                            | Reverse Shell / SSH
                            |
                +-----------v-----------+
                |     Target Server     |
                | [REDACTED: Target IP] |
                |  Apache / WordPress   |
                |  SSH / FTP            |
                +-----------+-----------+
                            |
                            | WordPress Admin
                            |
                +-----------v----------------+
                |[REDACTED: Hidden Directory]|
                |   Editable plugin          |
                +----------------------------+
```
---
## Attack Path Summary
| Stage | Technique | Result |
| --- | --- | --- |
| 1. Network & Service Enumeration | Active network scanning and service fingerprinting | Found ports 21, 22, 80; **[REDACTED: Hidden Directory]** |
| 2. WordPress Enumeration & Exploitation | Credential brute‑force and plugin vulnerability enumeration | Found weak **[REDACTED: User]** credentials **[REDACTED: User + Password]** |
| 3. Reverse Shell via Plugin Abuse | Remote code execution through malicious plugin injection | Reverse shell executed as **www-data** |
| 4. Credential Theft & Offline Cracking | Privilege escalation via **[REDACTED: File Name]** extraction and hash cracking | Cracked local user hash **[REDACTED: Local User]** |
| 5. SSH Access & Privilege Escalation | Post‑exploitation through SSH access and unrestricted sudo | Logged in as **[REDACTED: Local User]** → Full root access |

---
## 1. Network & Service Enumeration
| Step | Tool | Language | Command | Findings |
| --- | --- | --- | --- | --- |
| Nmap Scan | Nmap | bash | <pre>nmap -v -sV **[REDACTED: Network Range]**</pre> | Host discovered at **[REDACTED: Target IP]**; Ports **21, 22, 80** open |
| Nikto Scan | Nikto | bash | <pre>nikto -h **[REDACTED: Hostname]**</pre> | Outdated Apache 2.4.18; **[REDACTED: Hidden Directory]**; WordPress detected |

## 2. WordPress Enumeration & Exploitation
WPScan Results
| Step | Tool | Language | Command | Result |
| --- | --- | --- | --- | --- |
| Credential Discovery | WPScan | bash | <pre>wpscan --url **[REDACTED: Target URL, User, Password, Wordlist]**<pre> | **[REDACTED: Username]** <br>**[REDACTED: Password]** <br>Full WordPress **[REDACTED: User]** access |

## 3. Reverse Shell via Plugin Abuse
Reverse Shell Execution
| Step | Action | Language | Command | Result |
| --- | --- | --- | --- | --- |
| Inject Reverse Shell | PHP payload added to plugin | php | <pre>**[REDACTED: Exploit Code]**</pre> | Reverse shell executed as **www‑data** |
| Repair Plugin Header | Restore plugin metadata | php | <pre>/* Plugin Name: **[REDACTED: Plugin Name]** */</pre> | Plugin loads correctly |
| Listener | Netcat listener | bash | <pre>nc -lvnp **[REDACTED: Port]**</pre> | Shell received |

## 4. Password Hash Extraction & Offline Cracking
Credential Compromise
| Step | Tool | Language | Command | Result |
| --- | --- | --- | --- | --- |
| Extract **Shadow File** | Shell access | bash | <pre>cat ``/etc/shadow``</pre> | Misconfiguration allowed **www‑data** to read <pre>``/etc/shadow``</pre> |
| Crack Password | John the Ripper | bash | <pre>john --single **[REDACTED: Wordlist]**</pre> | Password recovered: **[REDACTED: Password]** |

## 5. SSH Access & Privilege Escalation
Privilege Escalation Path
| Step | Tool | Language | Command | Result |
| --- | --- | --- | --- | --- |
| SSH Login | SSH | bash | <pre>ssh **[REDACTED: Username]**@**[REDACTED: Hostname]**</pre> | Logged in as **[REDACTED: Username]** |
| Check Sudo Rights | sudo | bash | <pre>sudo -l</pre> | Output: **(ALL : ALL) ALL** |
| Gain Root | sudo | bash | <pre>sudo su</pre> | Full root access |

---
## Key Vulnerabilities
| Vulnerability | Impact |
| --- | --- |
| Weak credentials | Immediate admin access |
| Editable plugin code | Arbitrary PHP execution |
| ``www‑data`` can read ``/etc/shadow`` | Credential theft |
| Unrestricted sudo | Instant root access |
| Outdated Apache | Increased attack surface |
| Missing security headers | Easier exploitation |
---

## Impact
| Impact Area | Description |
| --- | --- |
| WordPress Compromise | Full admin control |
| Remote Code Execution | Reverse shell obtained |
| Credential Theft | Local user password cracked |
| SSH Compromise | Successfully logged in as **[REDACTED: Local User]** |
| Root Access | Complete system takeover |
---

## Remediation Recommendations
| Recommendation | Purpose |
| --- | --- |
| Enforce strong passwords | Prevent credential brute‑forcing |
| Patch Apache | Reduce attack surface |
| Restrict sudo privileges | Enforce least privilege |
| Fix ``/etc/shadow`` permissions | Prevent credential theft |
| Disable plugin editing | Block arbitrary PHP execution |
| Add security headers | Harden web server |
| Implement MFA | Protect admin accounts |
---

## Lessons Learned
| Lesson | Explanation |
| --- | --- |
| Misconfigurations matter more than exploits | Simple mistakes led to full compromise |
| Weak/Default credentials are dangerous | **[REDACTED: User/Password]** gave instant access |
| Plugin editing is high‑risk | Allowed direct RCE |
| File permission mistakes are critical | ``/etc/shadow`` exposure enabled cracking |
| Privilege escalation is trivial after foothold | Unrestricted sudo = instant root |

## Author
**Zachary Christoforides**  
Entry‑Level Cybersecurity Candidate 
