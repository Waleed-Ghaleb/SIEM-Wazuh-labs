## 🏗️ Lab Architecture & Infrastructure

The lab environment simulates a hybrid enterprise network connecting a cloud-hosted SIEM server on **Oracle Cloud Infrastructure (OCI)** with monitored endpoints, while an isolated attacker machine emulates external and internal threats:

| Role | System / OS | Hosting / Network Connection | Key Functions & Tools |
| :--- | :--- | :--- | :--- |
| **SIEM Server** | Ubuntu Server (`ubuntu`) | **Oracle Cloud Infrastructure (OCI)** | Wazuh Manager, Wazuh Indexer, Wazuh Dashboard |
| **Victim Endpoint (Windows-endpoint-10)** | Windows 10 Pro (`windows-10`) | Local Endpoint via **VPN (`10.10.10.10`)** | Wazuh Agent, FIM, Active Response (`remove-threat.exe`), Syscollector |
| **Victim Endpoint (Ubuntu-endpoint-22.04)** | Ubuntu 22.04 LTS (`ubuntu-vm`) | Local VM via **Direct Encrypted Agent Channel (`192.168.200.58`)** | Wazuh Agent, Apache2, Suricata IDS, Linux Auditd |
| **Attacker Machine** | (`kali-Attacker-2026`) Kali Linux | Isolated Local VM (`192.168.200.57`) | Attack Emulation (`Hydra`, `SQLMap`, `Nmap`, `Netcat`, `cURL`) |
| **Cloud Integration** | AWS CloudTrail | Amazon Web Services (AWS S3) | Cloud Audit Logging & IAM/Console Activity Monitoring |

```text
                      +-------------------------+

                      |  AWS CloudTrail (S3)    |
                      +------------+------------+
                                   |
                                   | (Log Ingestion)
                                   v
+---------------------------------------------------------------------+

|                 Oracle Cloud Infrastructure (OCI)                   |
|        +---------------------------------------------------+        |
|        |  Wazuh Server (Manager + Indexer + Dashboard)     |        |
|        +---------+-------------------------------+---------+        |
+------------------|-------------------------------|------------------+

                   |                               |
     (Encrypted VPN Tunnel)              (Wazuh Agent TLS)

                   |                               |
                   v                               v
       +-----------------------+       +-----------------------+

       |    Windows 10 Pro     |       |    Ubuntu Client      |
       |     (10.10.10.10)     |       |   (192.168.200.58)    |
       +-----------^-----------+       +-----------^-----------+

                   |                               |
                   +---------------+---------------+
                                   |
                            (Simulated Attacks)
                                   |
                       +-----------+-----------+

                       |      Kali Linux       |
                       |   (192.168.200.57)    |
                       |  [Isolated Attacker]  |
                       +-----------------------+
```
