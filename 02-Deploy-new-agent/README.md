# 🛡️ SIEM-Wazuh-labs

Hands-on SIEM & Blue Team labs covering **Wazuh** deployment, log analysis, threat detection, and secure network tunneling.

---

## 📂 Lab 02: Deploy New Wazuh Agent (Windows 10)

### 1. Lab Overview
* **Objective:** Create an agent group, deploy the Wazuh Agent on a Windows 10 endpoint, register its authentication key, and verify active telemetry over the WireGuard tunnel.
* **Wazuh Manager:** Ubuntu 22.04 LTS (`10.10.10.1`)
* **Target Endpoint:** Windows 10 VM (`10.10.10.10` | Agent ID: `014`)
* **Status:** Completed (`Active`)
* **Summary:** Configured a custom `vmware` agent group in the Wazuh Dashboard, deployed the Windows MSI agent via PowerShell, manually extracted and imported the Base64 authentication key using `manage_agents`, and verified the endpoint status changed to **Active**.

---

### 2. Implementation & Evidence Timeline

**Step 1: Create Agent Group & Configure Deployment Parameters**
![Add Agent Group](images/1-add-group.png)
![Install Agent OS & Server IP](images/2-install-agent.png)
![Install Agent Optional Settings](images/3-install-agent.png)

**Step 2: Generate & Import Agent Authentication Key**
![Extract Agent Key from Server](images/4-add-key-auth_to-client.png)
![Import Key & Start Windows Agent](images/5-add_key-from-server.png)

**Step 3: Verify Active Endpoint Connection in Wazuh Dashboard**
![Agent Active in Dashboard](images/6-finaly-active-client.png)

---

### 3. Deployment & Key Registration Commands

**1. Install & Start Wazuh Agent (Windows PowerShell - Administrator):**
```powershell
Invoke-WebRequest -Uri https://wazuh.com -OutFile \$env:tmp\wazuh-agent.msi
msiexec.exe /i \$env:tmp\wazuh-agent.msi /q WAZUH_MANAGER="10.10.10.1" WAZUH_AGENT_GROUP="vmware" WAZUH_AGENT_NAME="windows-10"
Start-Service WazuhSvc
```

**2. Register Agent & Extract Base64 Key (Ubuntu Wazuh Manager):**
```bash
sudo /var/ossec/bin/manage_agents
# Select (A) to add agent: windows-10 (IP: 10.10.10.10)
# Select (E) to extract key for ID 014
sudo systemctl restart wazuh-manager
```

---

### 4. Verification & Lab Closure
Imported the extracted Base64 authentication key into the Windows Wazuh Agent Manager (`win32ui.exe`), restarted the service, and confirmed **`windows-10 (ID: 014)`** is **Active** and reporting to the Wazuh Manager.
