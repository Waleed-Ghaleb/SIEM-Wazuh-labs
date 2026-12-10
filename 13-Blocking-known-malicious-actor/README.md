# Lab: Blocking a Known Malicious Actor (CDB Lists & Active Response)

## 📌 Overview
This lab demonstrates how to automatically block malicious IP addresses from accessing web resources using **Wazuh CDB Lists** and the **Active Response** module. 

By integrating the **AlienVault IP Reputation** database into Wazuh and configuring a custom detection rule, Wazuh automatically triggers a `firewall-drop` active response on the Ubuntu web server—blocking the Kali Linux attacker for **60 seconds** after the initial connection attempt.

---

## 🛠️ Lab Environments
* **SIEM Server:** Wazuh Manager & Dashboard (`ubuntu`)
* **Target / Victim Endpoint:** Ubuntu 22.04 LTS (`ubuntu-vm` - `192.168.200.58`) running Apache2 and Wazuh Agent
* **Attacker Machine:** Kali Linux (`kali-Attacker-2026` - `192.168.200.57`)

---

## 🚀 Step-by-Step Implementation

### Step 1: Prepare the Threat Intelligence CDB List (Wazuh Server)
Downloaded the AlienVault IP reputation database, appended the Kali Linux attacker IP (`192.168.200.57`), and converted the list into Wazuh's `.cdb` format:

```bash
sudo wget https://firehol.org -O /var/ossec/etc/lists/alienvault_reputation.ipset
echo "192.168.200.57" | sudo tee -a /var/ossec/etc/lists/alienvault_reputation.ipset

sudo wget https://wazuh.com -O /tmp/iplist-to-cdblist.py
sudo /var/ossec/framework/python/bin/python3 /tmp/iplist-to-cdblist.py /var/ossec/etc/lists/alienvault_reputation.ipset /var/ossec/etc/lists/blacklist-alienvault

sudo chown wazuh:wazuh /var/ossec/etc/lists/blacklist-alienvault
sudo rm -rf /var/ossec/etc/lists/alienvault_reputation.ipset /tmp/iplist-to-cdblist.py
```

---

### Step 2: Create a Custom Detection Rule
Navigated to **Server management > Rules** in the Wazuh Dashboard to edit `/var/ossec/etc/rules/local_rules.xml`:

![Open Rules](images/1-open-rules.png)

Added custom rule `100100` (Level 10) to trigger whenever a web event originates from an IP address listed in `blacklist-alienvault`:

```xml
<group name="attack,">
  <rule id="100100" level="10">
    <if_group>web|attack|attacks</if_group>
    <list field="srcip" lookup="address_match_key">etc/lists/blacklist-alienvault</list>
    <description>IP address found in AlienVault reputation database.</description>
  </rule>
</group>
```
![Add Custom Rule](images/2-add-custom-rule.png)

---

### Step 3: Configure CDB List & Active Response in `ossec.conf`
Edited `/var/ossec/etc/ossec.conf` on the Wazuh server to include the `blacklist-alienvault` CDB list inside the `<ruleset>` block:

```xml
<list>etc/lists/blacklist-alienvault</list>
```
![Add CDB List](images/3-add-cdb-list-config.png)

Configured the **Active Response** module to execute `firewall-drop` locally on the agent for **60 seconds** whenever rule `100100` fires, then restarted `wazuh-manager`:

```xml
<ossec_config>
  <active-response>
    <disabled>no</disabled>
    <command>firewall-drop</command>
    <location>local</location>
    <rules_id>100100</rules_id>
    <timeout>60</timeout>
  </active-response>
</ossec_config>
```
![Configure Active Response](images/4-configure-active-response.png)

---

### Step 4: Attack Emulation & Automated Blocking (Kali Linux)
1. **First Connection Attempt (Allowed & Logged):** Sent an initial HTTP request using `curl` from Kali Linux to the Ubuntu Apache server (`192.168.200.58`), which succeeded and generated an access log entry:
   ```bash
   curl http://192.168.200.58
   ```
   ![First Request Success](images/5-attacker-first-request-success.png)

2. **Second Connection Attempt (Blocked):** Immediately repeated the `curl` request; the connection hung and timed out because Wazuh dynamically added a firewall drop rule blocking `192.168.200.57` for 60 seconds:
   ![Second Request Blocked](images/6-attacker-second-request-blocked.png)

---

### Step 5: Alert Verification in Wazuh Dashboard
Checked **Threat Hunting > Events** for `ubuntu-vm` and verified the complete automated response lifecycle:
* **Rule `100100` (Level 10):** `IP address found in AlienVault reputation database.`
* **Rule `651`:** `Host Blocked by firewall-drop Active Response` (Immediate automated containment).
* **Rule `652`:** `Host Unblocked by firewall-drop Active Response` (Automatic unblocking after the 60-second timeout expired).

![Wazuh Active Response Alerts](images/7-wazuh-active-response-alerts.png)
