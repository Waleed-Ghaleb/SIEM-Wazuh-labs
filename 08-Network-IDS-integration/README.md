# Network IDS Integration (Suricata + Wazuh.)

Integrate Suricata on Ubuntu 22.04 with Wazuh to detect Nmap port scans from Kali Linux (`192.168.200.57`)..

## 1. Install Suricata & Rules (Ubuntu)
```bash
sudo add-apt-repository ppa:oisf/suricata-stable -y
sudo apt-get update && sudo apt-get install suricata -y
sudo suricata-update
sudo mkdir -p /etc/suricata/rules
sudo cp /var/lib/suricata/rules/suricata.rules /etc/suricata/rules/emerging.rules
sudo chmod 777 /etc/suricata/rules/emerging.rules
```

## 2. Configure Suricata
Edit `/etc/suricata/suricata.yaml`:
```yaml
vars:
  address-groups:
    HOME_NET: ""
    EXTERNAL_NET: "any"

default-rule-path: /etc/suricata/rules
rule-files:
  - "*.rules"

af-packet:
  - interface: ens33
```

Test and restart:
```bash
sudo suricata -T -c /etc/suricata/suricata.yaml
sudo systemctl restart suricata
```

## 3. Connect Suricata to Wazuh Agent
Add to `/var/ossec/etc/ossec.conf`:
```xml
<ossec_config>
  <localfile>
    <log_format>json</log_format>
    <location>/var/log/suricata/eve.json</location>
  </localfile>
</ossec_config>
```

Restart agent:
```bash
sudo systemctl restart wazuh-agent
```

## 4. Test Attack (Kali Linux)
Run SYN scan against Ubuntu (`192.168.200.58`):
```bash
nmap -sS 192.168.200.58
```
![Kali Nmap Scan](images/go-to-kali.png)

## 5. View Alerts
Go to **Threat Hunting > Events** on the `ubuntu-vm` agent:

![Wazuh Dashboard](images/go-to-wazuh-dashboard-.png)

Suricata scan alerts (`Rule ID: 86601`):

![Suricata Alerts](images/detect-Suspicious%20traffic.png)
