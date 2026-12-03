# RDP Brute-Force Detection (Windows 10)

Testing Wazuh's ability to detect an RDP brute-force attack coming from Kali Linux against my Windows 10 lab machine (`agent.id: 014`).

## 1. Check Open Ports
First, I scanned the Windows machine (`192.168.100.46`) to make sure port `3389` (RDP) is open and reachable:
```bash
nmap -p3389 192.168.100.46
```
![Scanning](images/1-step-scanning.png)

## 2. Run the Attack
Next, I launched `hydra` from Kali using two small wordlists for usernames and passwords:
```bash
hydra -L user.txt -P password.txt rdp://192.168.100.46 -t 1 -W 1
```
![Brute Force Attack](images/2-step-do-brute-force-attack.png)

## 3. Check Wazuh Dashboard
Looking at the **Threat Hunting** tab for `windows-10 (014)`, authentication failures jumped to `272` right after running the tool:
![Threat Hunting Dashboard](images/3-step-go-to-Threat%20Hunting-dashboard-.png)

## 4. Review the Events
In the **Events** list, Wazuh logged each failed attempt (`60122` / Windows Event `4625`) and grouped them under rule `60204` (*Multiple Windows Logon Failures*):
![Inspect Events](images/4-inspect-in-the--event.png)

## 5. Alert Details & MITRE ATT&CK
Opening rule `60204` shows the exact attack details and links it directly to MITRE ATT&CK (`T1110` - Brute Force):
![Detect Brute Force](images/5-detect-brute-force.png)

## 6. How to Fix / Mitigate
To stop this kind of attack in a real environment (based on MITRE `T1110`):
- **Account Lockout (`M1036`):** Lock the account temporarily after 5 failed attempts.
- **Enable MFA (`M1032`):** Don't rely on passwords alone for RDP access.
- **Strong Passwords (`M1027`):** Enforce complex passwords so simple wordlists fail.
- **Limit RDP Access (`M1018`):** Only allow specific admin accounts to connect via RDP.

![Mitigations](images/6-the-Mitigations.png)
