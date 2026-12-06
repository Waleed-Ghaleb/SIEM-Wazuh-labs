# 🛡️ Wazuh Agent Deployment on Ubuntu

**Ubuntu 22.04 LTS** to a **Wazuh Manager** for security monitoring.

## 🛠️03 Lab Environment
* **SIEM/XDR:** Wazuh `v4.14.6`
* **Endpoint OS:** Ubuntu 22.04.5 LTS (`amd64`) on VMware Workstation
* **Agent Name / Group:** `ubuntu-vm` / `vmware`

## 🚀 Deployment Steps

**1. Download and install the Wazuh Agent package:**
```bash
wget https://wazuh.com && sudo WAZUH_MANAGER='<WAZUH_MANAGER_IP>' WAZUH_AGENT_GROUP='vmware' WAZUH_AGENT_NAME='ubuntu-vm' dpkg -i ./wazuh-agent_4.14.6-1_amd64.deb
```

**2. Enable and start the agent service:**
```bash
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

## ✅ Verification
The **`ubuntu-vm`** agent successfully registered with the Wazuh Manager and appeared as **`Active`** in the Wazuh dashboard.
