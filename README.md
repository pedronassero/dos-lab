# DoS Attack Lab Simulation

## Objective
Simulate **Denial of Service (DoS)** attacks against an Apache web server in a virtualized environment, monitor network traffic in real time, and apply mitigation measures.

---

## Test Environment
|         Machine         |       Service       |   Role   |       IP       |  Network  |
|-------------------------|---------------------|----------|----------------|-----------|
| Ubuntu Server 22.04 LTS | Web Server (Apache) |  Target  | 192.168.56.103 | Host-Only |
|        Kali Linux       |        Hping3       | Attacker | 192.168.56.102 | Host-Only |

> All experiments were performed in an isolated host-only network to ensure lab security.

---

## Web Server Configuration (Ubuntu)
### 3.1 Install Apache
<img width="1081" height="720" alt="image" src="https://github.com/user-attachments/assets/394f1575-329c-4eb7-b9de-19db734c52f2" />
<img width="1600" height="871" alt="image" src="https://github.com/user-attachments/assets/fef2d654-9ab1-42a7-aff0-f9b722f25703" />
