# DoS Attack Lab Simulation

## 1. Objective
Simulate **Denial of Service (DoS)** attacks against an Apache web server in a virtualized environment, monitor network traffic in real time, and apply mitigation measures.

---

## 2. Test Environment
|         Machine         |       Service       |   Role   |       IP       |  Network  |
|-------------------------|---------------------|----------|----------------|-----------|
| Ubuntu Server 22.04 LTS | Web Server (Apache) |  Target  | 192.168.56.103 | Host-Only |
|        Kali Linux       |        Hping3       | Attacker | 192.168.56.104 | Host-Only |

> All experiments were performed in an isolated host-only network to ensure lab security.

---

## 3. Tools and Technologies
- **Apache2** → Web server running on the target machine.  
- **Hping3** → Used to generate malicious traffic (SYN Flood).  
- **Nmap** → Used for network reconnaissance and service discovery.  
- **Netstat** → To check active connections on the server.  
- **Htop** → Real-time CPU and memory monitoring.  
- **Tcpdump** → Network traffic capture and analysis.  
- **UFW (Uncomplicated Firewall)** → Ubuntu firewall used for mitigation.
  
---

## 4. Web Server Configuration (Ubuntu)
### 4.1 Install Apache
<img width="1081" height="720" alt="image" src="https://github.com/user-attachments/assets/394f1575-329c-4eb7-b9de-19db734c52f2" />
<img width="1600" height="871" alt="image" src="https://github.com/user-attachments/assets/fef2d654-9ab1-42a7-aff0-f9b722f25703" />

### 4.2 Configure UFW to allow Apache
<img width="897" height="666" alt="image" src="https://github.com/user-attachments/assets/5d0563f1-264e-4138-9c26-417fe5b480de" />

---

## 5. Attacker Machine Configuration (Kali Linux)
### 5.1 Network Discovery with Nmap
<img width="775" height="605" alt="image" src="https://github.com/user-attachments/assets/eded7e2e-cb9a-463a-ae95-dba21231b209" />

### 5.2 Port Discovery on the Target
<img width="751" height="575" alt="image" src="https://github.com/user-attachments/assets/82a5b663-6282-42eb-8808-2ad841cf267c" />

### 5.3 Service Discovery on the Target
<img width="745" height="603" alt="image" src="https://github.com/user-attachments/assets/f2064f53-0d79-4601-8c6e-35679d3b8109" />

---

## 6. DoS Attack Execution with Hping3
<img width="1600" height="723" alt="image" src="https://github.com/user-attachments/assets/ea3bef05-9c5c-476d-bcaf-30f26b264992" />

As shown in the image above, the attack sends packets continuously at maximum speed, overwhelming the target server.

On the target server, we monitored the system performance using `htop`.  

The monitoring shows the CPU usage spiking to 100%, indicating that the server is under heavy load due to the flood of incoming requests. This demonstrates the impact of the DoS attack, which can severely degrade or completely disrupt server availability.

### Network Traffic

I also monitored the network interface to observe the incoming traffic in megabytes per second (MB/s).  

<img width="901" height="687" alt="image" src="https://github.com/user-attachments/assets/8342325c-c5c5-4a2a-9083-bff743644460" />

---

## 7. Mitigation: Blocking the Attack with UFW
To stop the Denial of Service attack, I used the Uncomplicated Firewall (UFW) on the target server to block incoming traffic from the attacker's IP address:

<img width="890" height="670" alt="image" src="https://github.com/user-attachments/assets/7c9ea7d1-239a-4d3a-8539-ef3e7530dac0" />


This command inserts a rule at the top of the firewall rules (`insert 1`) to deny all traffic coming from the attacker's IP.  

After applying the rule, the server stopped receiving malicious packets from the attacker, and the CPU usage returned to normal levels, demonstrating an effective mitigation strategy against this type of DoS attack.

<img width="887" height="669" alt="image" src="https://github.com/user-attachments/assets/653ecc86-c9e9-49a0-84b4-059d386cd27c" />

<img width="885" height="691" alt="image" src="https://github.com/user-attachments/assets/ae6cf3bd-5015-43b5-8638-68d83d0eb2b0" />

---

## 8. Conclusion

In this lab, I successfully demonstrated a Denial of Service (DoS) attack using a Kali Linux machine against an Apache server. The attack, executed via a SYN flood with `hping3`, generated a high volume of traffic that overwhelmed the target server, causing CPU usage to spike to 100% and significant network congestion.

By monitoring both the attacker and the target, we were able to observe the full impact of the attack on system performance. Finally, we mitigated the attack by blocking the attacker's IP address using UFW, which immediately stopped the malicious traffic and restored normal server operation.  

This experiment highlights the vulnerability of servers to DoS attacks and the importance of implementing proper firewall rules and network protections to maintain availability and system stability.

> This lab was a simple, controlled exercise to demonstrate the basic principles of a Denial of Service (DoS) attack and its impact on a server. In real-world scenarios, DoS attacks are much more complex, involving advanced techniques, larger-scale networks, and additional security measures. This exercise is intended purely for educational purposes and should never be used to target systems without explicit permission.

