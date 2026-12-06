# Wazuh File Integrity Monitoring (FIM) - Windows Endpoint

Monitoring file changes in `C:\Users\boss.AzureAD\Downloads` on Windows 10 (`agent.id: 014`) in real-time using Wazuh FIM..

## 1. Open Agent Configuration
Open the Wazuh Agent GUI (`win32ui.exe`), click **View > View Config** (or edit `C:\Program Files (x86)\ossec-agent\ossec.conf` as Administrator):
![Go to Windows Agent](images/1-step-go-to-windows-agent.png)

## 2. Configure Monitored Directory
Add the target folder path inside `<syscheck>` with `report_changes="yes"` and `realtime="yes"`:
```xml
<directories check_all="yes" report_changes="yes" realtime="yes">C:\Users\boss.AzureAD\Downloads</directories>
```
![Edit Config File](images/2-edit-conig-file.png)

## 3. Enable File System Auditing & Restart Service
Run PowerShell as Administrator to enable File System auditing and restart `WazuhSvc`:
```powershell
auditpol /set /subcategory:"File System" /success:enable /failure:enable
Restart-Service -Name WazuhSvc
```
![Enable Auditpol](images/3-enable-auditpol.png)

## 4. Test File Modification
Create and modify a text file (`waleed.soc.txt`) inside the monitored `Downloads` folder (adding `"rootkit"`):
![Create File Test](images/4-creat-file-test.png)

## 5. Verify Alerts in Wazuh Dashboard
1. Open **File Integrity Monitoring > Dashboard** for agent `windows-10 (014)`:
![Go to Agent](images/5-go-to-egent.png)

2. Switch to the **Events** tab and locate the Rule `550` (`Integrity checksum changed.`) alert:
![Go to Event](images/6-go-to-event.png)

3. Inspect the alert details to verify the exact text added in `syscheck.diff` (`> "rootkit"`):
![Inspect in Event](images/7-inspect-in-event.png)
