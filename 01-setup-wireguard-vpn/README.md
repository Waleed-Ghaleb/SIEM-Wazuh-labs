# 🛡️ SIEM-Wazuh-labs

Hands-on SIEM & Blue Team labs covering **Wazuh** deployment, log analysis, threat detection, and secure network tunneling

---

## 📂 Lab 01: Setup WireGuard VPN   tunnel

### 1. Lab Overview
* **Objective:** Establish an encrypted WireGuard VPN tunnel between a local Windows 10 VM and a cloud-hosted Ubuntu server.
* **Server Host:** Ubuntu 22.04 LTS on Oracle Cloud (`10.10.10.1`)
* **Client Host:** Windows 10 VM on VMware Workstation (`10.10.10.10`)
* **Status:** Completed (`Active Handshake`)
* **Summary:** Configured a site-to-point WireGuard VPN tunnel (`UDP/51820`) to establish secure, encrypted communication between the local VMware lab environment and the Oracle Cloud server.

---

### 2. Implementation & Evidence Timeline

**Step 1: Local VMware & Oracle Cloud Infrastructure**
![Local VMware Environment](images/0-vmware-env.png.png)
![Oracle Cloud Instance](images/1-oracle-instance.png)

**Step 2: Server-Side WireGuard Configuration (`wg0.conf`)**
![Server SSH Connection](images/2-setup_vpn-on-server.png)
![Server WireGuard Config](images/3-setup_vpn-on-server.png)

**Step 3: Client-Side WireGuard Tunnel Setup**
![Windows WireGuard Config](images/4-setup_vpn-on-client.png)
![Active WireGuard Handshake](images/5-setup_vpn-on-client.png)

---

### 3. Configuration & Firewall Commands

**1. Server Interface Configuration (`/etc/wireguard/wg0.conf`):**
```ini
[Interface]
Address = 10.10.10.1/24
ListenPort = 51820
PrivateKey = <SERVER_PRIVATE_KEY>

[Peer]
PublicKey = <CLIENT_PUBLIC_KEY>
AllowedIPs = 10.10.10.10/32
```

**2. Enable Firewall & Start WireGuard Service (Ubuntu):**
```bash
sudo ufw allow 51820/udp
sudo systemctl enable --now wg-quick@wg0
sudo wg show
```

**3. Client Tunnel Configuration (Windows WireGuard):**
```ini
[Interface]
PrivateKey = <CLIENT_PRIVATE_KEY>
Address = 10.10.10.10/32

[Peer]
PublicKey = <SERVER_PUBLIC_KEY>
Endpoint = <SERVER_PUBLIC_IP>:51820
AllowedIPs = 10.10.10.0/24
PersistentKeepalive = 25
```

---

### 4. Verification & Lab Closure
Verified active encrypted WireGuard handshake (`10.10.10.10` <-> `10.10.10.1`) and confirmed bidirectional connectivity over the VPN tunnel.
 
