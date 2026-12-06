# Wazuh File Integrity Monitoring (FIM) - Ubuntu Endpoint

Monitoring file changes in `/home/waleed/Downloads` on Ubuntu 22.04 (`agent.id: 015`) using Wazuh FIM and `auditd` (Who-Data)

## 1. Install `auditding`
```bash
sudo apt update && sudo apt install -y auditd
sudo systemctl enable --now auditd
```
*(If dependency errors occur on Ubuntu 22.04: `sudo apt install -y --allow-downgrades auditd=1:3.0.7-1build1 libaudit1=1:3.0.7-1build1 libauparse0=1:3.0.7-1build1`)*

## 2. Configure Wazuh Agent
Edit `/var/ossec/etc/ossec.conf` and add the directory inside `<syscheck>`:
```xml
<directories check_all="yes" report_changes="yes" whodata="yes">/home/waleed/Downloads</directories>
```
![Edit Wazuh Agent](images/1-Edit-the-Wazuh%20agent.png)

Restart the agent:
```bash
sudo systemctl restart wazuh-agent
```

## 3. Test File Modification
Append text to a file using CLI (`echo >>` preserves the file `inode`, unlike GUI editors like `gedit` which replace the file and hide content diffs):
```bash
echo "hackerone_new" >> ~/Downloads/security.txt
```
![Create and Edit File](images/2-creat-and-Edit-file.png)

## 4. Check Alerts in Wazuh Dashboard
1. Select the Ubuntu agent (`015`):
![Go to Agent](images/3-go-to-agent.png)
ؤي
2. Go to **File Integrity Monitoring > Events** and find Rule `550` (`Integrity checksum changed.`):
![Latest Modification](images/4-Inquire-about%20the-latest%20modification.png)

3. Open the event details to verify `syscheck.diff` (`> hackerone_new`), user (`waleed`), and process (`/usr/bin/bash`):
![Document Details](images/5-finaly-Look-for%20the%20modification-.png)
