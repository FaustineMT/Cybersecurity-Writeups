# Mini-Lab Cyber: Network Detection & Forensic Analysis with Wireshark

- **Category:** Personal Project (Network Security / Blue Team)
- **Environment:** Isolated virtual lab (Host-Only network, no internet access)
- **Objective:** Build a self-contained attacker/victim lab from scratch (VirtualBox, Kali Linux, Metasploitable2) to simulate common network attacks and learn to detect them using Wireshark.

## 1. Lab Architecture
A fully isolated Host-Only network (no NAT, no internet) was deployed to safely simulate real attacks:
- **Attacker:** Kali Linux — `192.168.56.100`
- **Target:** Metasploitable2 — `192.168.56.101`
- **Listening probe:** Wireshark in promiscuous mode on the virtual switch (`vboxnet0`)

## 2. Scenario 1 — Port Scan Detection (Nmap)
A SYN scan was launched against the target to identify open services, then analyzed on the wire.
- **CLI Command:**
  ```bash
  sudo nmap -n -sS -p 1-1000 192.168.56.101
  ```
- **Findings:** 12 open ports identified, including FTP (21), SSH (22), Telnet (23), SMTP (25), DNS (53), HTTP (80) and RPC (111).
- **Wireshark Filter:**
