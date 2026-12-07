# Lab 12: Monitoring Execution of Malicious Commands (Auditd & CDB Lists)

## Overview
This lab demonstrates how to monitor command-line execution in real time on an **Ubuntu** endpoint (`ubuntu-vm`) using **Linux Auditd**, **Wazuh CDB Lists**, and custom detection rules to flag high-risk utilities (such as `nc` / Netcat) immediately upon execution.

---

## Lab Environment
* **SIEM Server:** Wazuh Manager & Dashboard (`ubuntu`)
* **Target Endpoint:** Ubuntu 22.04 LTS (`ubuntu-vm` - `192.168.200.58`)

---

## Step-by-Step Implementation

### Step 1: Install & Configure Auditd on Ubuntu Endpoint
Installed `auditd` and added syscall auditing rules to log all `execve` command executions:
```bash
sudo apt update && sudo apt install -y auditd
sudo systemctl enable --now auditd

sudo bash -c 'cat << "EOF" >> /etc/audit/audit.rules
-a always,exit -F arch=b32 -S execve -k audit-wazuh-c
-a always,exit -F arch=b64 -S execve -k audit-wazuh-c
EOF'

sudo auditctl -R /etc/audit/audit.rules
```

Configured `/var/ossec/etc/ossec.conf` on the Ubuntu agent to forward Auditd logs to Wazuh, then restarted the agent:
```xml
<localfile>
  <log_format>audit</log_format>
  <location>/var/log/audit/audit.log</location>
</localfile>
```
```bash
sudo systemctl restart wazuh-agent
```

---

### Step 2: Create CDB Blacklist & Detection Rule (Wazuh Server)
1. Created `/var/ossec/etc/lists/suspicious-programs` with severity classifications (`key:value`):
```text
ncat:yellow
nc:red
tcpdump:orange
```
```bash
sudo chown wazuh:wazuh /var/ossec/etc/lists/suspicious-programs
```

2. Added `<list>etc/lists/suspicious-programs</list>` under the `<ruleset>` section in `/var/ossec/etc/ossec.conf`.

3. Added custom rule `100210` (Level 12) in `/var/ossec/etc/rules/local_rules.xml` to trigger whenever a command tagged as `red` is executed, then restarted `wazuh-manager`:
```xml
<group name="audit">
  <rule id="100210" level="12">
    <if_sid>80792</if_sid>
    <list field="audit.command" lookup="match_key_value" check_value="red">etc/lists/suspicious-programs</list>
    <description>Audit: Highly Suspicious Command executed: \$(audit.exe)</description>
    <group>audit_command,</group>
  </rule>
</group>
```
```bash
sudo systemctl restart wazuh-manager
```

---

### Step 3: Attack Emulation & SIEM Alert Verification
Executed `nc -V` on `ubuntu-vm` (`waleed`), which immediately triggered **Rule `100210` (Level 12)** in **Wazuh Threat Hunting**:
* **Command / Binary:** `nc` (`/usr/bin/nc.openbsd`)
* **Arguments (`execve`):** `nc -V`
* **User & Working Directory:** `waleed` (`uid: 1000`) inside `/home/waleed`

![Wazuh Auditd Detection](images/1-auditd-command-detection.png)
