# Lab 06: Detecting Unauthorized Processes (Netcat)

## Overview
Configure **Wazuh Command Monitoring** on Ubuntu 22.04 to periodically scan running processes and alert when an unauthorized **Netcat** listener (`nc -l`) is detected.

---

## Step 1: Ubuntu Endpoint Configuration
Add process monitoring to `/var/ossec/etc/ossec.conf`:
```xml
<ossec_config>
  <localfile>
    <log_format>full_command</log_format>
    <alias>process list</alias>
    <command>ps -e -o pid,uname,command</command>
    <frequency>30</frequency>
  </localfile>
</ossec_config>
```
Restart the agent and install Netcat:
```bash
sudo systemctl restart wazuh-agent
sudo apt update && sudo apt install netcat-openbsd -y
```
![Agent Config](images/1-step-go-to-agent.png)

---

## Step 2: Wazuh Server Custom Rules
Go to **Server management > Rules** (`local_rules.xml`):

![Navigate to Rules](images/2-step-go-to-rules-server.png)

Add rules `100050` (silent capture) and `100051` (Netcat alert), then **Save** and **Reload**:
```xml
<group name="ossec,">
  <rule id="100050" level="0">
    <if_sid>530</if_sid>
    <match>^ossec: output: 'process list'</match>
    <description>List of running processes.</description>
    <group>process_monitor,</group>
  </rule>

  <rule id="100051" level="7" ignore="900">
    <if_sid>100050</if_sid>
    <match>nc -l</match>
    <description>netcat listening for incoming connections.</description>
    <group>process_monitor,</group>
  </rule>
</group>
```
![Add Rules](images/3-step-add-rule-server.png)

---

## Step 3: Attack Emulation
Run Netcat on the Ubuntu endpoint for 30+ seconds:
```bash
nc -l 8000
```
![Netcat Session](images/4-step-open%20session-on-agent-.png)

---

## Step 4: Alert Verification
Filter by `rule.id:(100051)` in **Threat Hunting > Events** to confirm the detection (`Level 7`).

![Detect Netcat](images/5-step-detect-netcat-session.png)
