# Lab 10: Detecting an SQL Injection Attack (Defense-in-Depth)

## 📌 Overview
This lab demonstrates how to detect an automated **SQL Injection (SQLi)** attack launched from a **Kali Linux** attacker machine against an **Ubuntu** web server running **Apache2**. 

By combining **Host-based Log Analysis (Wazuh)** with **Network-based Intrusion Detection (Suricata)**, this setup achieves a **Defense-in-Depth** monitoring approach—capturing both the malicious network traffic payloads and the resulting web server responses in the Wazuh SIEM dashboard.

---

## 🛠️ Lab Environment
* **SIEM Server:** Wazuh Manager & Dashboard (`ubuntu`)
* **Target / Victim Endpoint:** Ubuntu 22.04 LTS (`ubuntu-vm` - `192.168.200.58`) running Apache2, Wazuh Agent, and Suricata IDS
* **Attacker Machine:** Kali Linux (`kali-Attacker-2026`) using `sqlmap`

---

## 🚀 Step-by-Step Implementation

### Step 1: Resolve Port Conflict & Start Apache2
Initially, port `80` was occupied by `nginx`. We stopped and disabled `nginx` so that **Apache2** could bind to port `80` and run properly:
```bash
sudo ss -tulpn | grep :80
sudo systemctl stop nginx
sudo systemctl disable nginx
sudo systemctl start apache2
sudo systemctl status apache2
```
![Run Apache2](images/1-step-run-apache2.png)

---

### Step 2: Verify Web Server Availability
Accessed `http://192.168.200.58` via browser to confirm the Apache2 default page is active and reachable over the network.

![Apache2 Default Page](images/2-done-apache2.png)

---

### Step 3: Configure Wazuh Agent to Monitor Apache Logs
Edited the Wazuh agent configuration file (`/var/ossec/etc/ossec.conf`) on the Ubuntu endpoint to forward Apache2 access logs to the Wazuh server alongside the existing Suricata `eve.json` integration:
```xml
<localfile>
  <log_format>apache</log_format>
  <location>/var/log/apache2/access.log</location>
</localfile>
```
Restarted the agent to apply changes:
```bash
sudo systemctl restart wazuh-agent
```
![Edit Config File](images/3-step-edit-config-file.png)

---

### Step 4: Simulate SQL Injection Attack from Kali Linux
From the Kali Linux attacker machine, verified connectivity via `ping` and launched an automated SQL injection scan using `sqlmap` against the target web server:
```bash
sqlmap -u "http://192.168.200.58" --batch --dbs
```
![Do Attack](images/4-step-do-attack.png)

---

### Step 5: Threat Hunting & Alert Analysis in Wazuh
Navigated to **Wazuh Dashboard > Threat Hunting > Events** to inspect the triggered alerts from `ubuntu-vm`. The SIEM successfully correlated alerts from two distinct detection layers:

1. **Network-Based Detection (Suricata IDS - Rule ID `86601`):**
   * `ET SCAN Sqlmap SQL Injection Scan` (Detected automated `sqlmap` user-agent/probing behavior).
   * `ET WEB_SERVER Possible SQL Injection Attempt UNION SELECT in HTTP URI`.
   * `ET WEB_SERVER Possible MySQL SQLi Attempt Information Schema Access`.
   * `ET WEB_SERVER /etc/passwd Detected in URI` & `xp_cmdshell` probing attempts.

2. **Host-Based Log Detection (Wazuh Web Rules - Rule ID `31106`):**
   * `A web attack returned code 200 (success)` — Confirmed via `/var/log/apache2/access.log` that the web server processed the malicious request and returned an HTTP `200 OK` status.

![Wazuh Alerts](images/5-step-go-to-wazuh-server.png)

---

## 🛡️ MITRE ATT&CK Mapping
* **Tactic:** Initial Access (`TA0001`)
* **Technique:** Exploit Public-Facing Application (`T1190`)
