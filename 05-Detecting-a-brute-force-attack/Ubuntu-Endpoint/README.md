# Detecting a Brute-Force Attack - Ubuntu Endpoint

Simulating an SSH brute-force attack from Kali Linux (`192.168.200.57`) against an Ubuntu 22.04 endpoint (`192.168.200.58` | `agent.id: 015`) and detecting it in Wazuh.

## 1. Configure SSH on Ubuntu Endpoint
Install OpenSSH server, enable password authentication, and verify that the SSH service is running on port `22`::
```bash
sudo apt update && sudo apt install -y openssh-server
echo "PasswordAuthentication yes" | sudo tee /etc/ssh/sshd_config.d/00-poc-password-auth.conf
sudo systemctl restart ssh
sudo systemctl status ssh --no-pager
```
![Configure Ubuntu SSH](images/1-step-go-to-ubuntu-agent.png)

## 2. Verify Connectivity & Open Ports (Kali Attacker)
From the Kali Linux machine, ping the Ubuntu endpoint and scan port `22` using Nmap:
```bash
ping -c 2 192.168.200.58
nmap -p 22 192.168.200.58
```
![Kali Reconnaissance](images/2-step-go-to-kali_attacker.png)

## 3. Launch SSH Brute-Force Attack with Hydra
Run Hydra using username and password wordlists to crack the SSH credentials (`waleed` / `U1B2N3`):
```bash
hydra -L user.txt -P password.txt ssh://192.168.200.58 -t 4 -V
```
![Hydra Brute Force Attack](images/3-do-brute-force-attack.png)

## 4. Test Unauthorized SSH Access
Use the discovered credentials to log into the Ubuntu endpoint via SSH:
```bash
ssh waleed@192.168.200.58
```
![Verify SSH Access](images/4-test-access-to-ubuntu-endpoint.png)

## 5. Detect Alerts in Wazuh Dashboard
1. Open **Threat Hunting > Dashboard** for agent `ubuntu-vm (015)` to view the spike in authentication failures (`145`) and level 12+ alerts:
![Wazuh Threat Hunting Dashboard](images/5-go-to-dashboard.png)

2. Switch to the **Events** tab to inspect the full attack sequence:
   - **Rule `5760` (`sshd: authentication failed.`)** — Multiple failed login attempts from Hydra.
   - **Rule `40112` (`Multiple authentication failures followed by a success.`)** — Level 12 correlation alert confirming the brute-force breach.
   - **Rule `5715` (`sshd: authentication success.`)** — Successful SSH login by the attacker.
![Wazuh Events Table](images/6-enspect-event.png)
