# Mini-Lab Cyber: Network Detection and Forensic Analysis with Wireshark

- **Category:** Personal Project (Network Security / Blue Team)
- **Environment:** Isolated virtual lab (Host-Only network, no internet access)
- **Objective:** Build a self-contained attacker/victim lab from scratch (VirtualBox, Kali Linux, Metasploitable2) to simulate common network attacks and learn to detect them using Wireshark.

## 1. Lab Architecture
A fully isolated Host-Only network (no NAT, no internet) was deployed to safely simulate real attacks:
- **Attacker:** Kali Linux : `192.168.56.100`
- **Target:** Metasploitable2 : `192.168.56.101`
- **Listening probe:** Wireshark in promiscuous mode on the virtual switch (`vboxnet0`)

## 2. Port Scan Detection (Nmap)
A SYN scan was launched against the target to identify open services, then analyzed on the wire.
- **CLI Command:**
  ```bash
  sudo nmap -n -sS -p 1-1000 192.168.56.101
  ```
- **Findings:** 12 open ports identified, including FTP (21), SSH (22), Telnet (23), SMTP (25), DNS (53), HTTP (80) and RPC (111).
- **Wireshark Filter:**
  ```
  tcp.flags.syn == 1 and tcp.flags.ack == 0
  ```
- **Indicator of Compromise (IoC):** 1,000 SYN packets sent from a single IP to a single target in approximately **0.18 seconds** — a timing pattern no human interaction could produce, and a clear signature of automated reconnaissance.

## 3. ARP Spoofing (Man-in-the-Middle)
ARP's lack of authentication was exploited to redirect the victim's traffic through the attacker machine.
- **CLI Command:**
  ```bash
  sudo arpspoof -i eth1 -t 192.168.56.101 192.168.56.1
  ```
- **Before attack:** victim's ARP table resolved the gateway (`192.168.56.1`) to its legitimate MAC address.
- **After attack:** victim's ARP table incorrectly resolved `192.168.56.1` to the attacker's MAC address (`08:00:27:6c:d2:c3`), confirming the poisoning was successful.
- **Wireshark Filter:**
  ```
  arp.duplicate-address-detected
  ```
- **Indicator of Compromise (IoC):** Wireshark automatically flagged conflicting ARP replies claiming the same IP address from two different MAC addresses within milliseconds of each other.

## 4. Cleartext Credential Leak (FTP)
A standard FTP login was intercepted to demonstrate the risk of unencrypted protocols.
- **Wireshark Filter:** `ftp`, followed by **Follow → TCP Stream**
- **Extracted Output:**
  ```
  220 (vsFTPd 2.3.4)
  USER msfadmin
  331 Please specify the password.
  PASS msfadmin
  230 Login successful.
  ```
- **Finding:** Both username and password were transmitted in plain, human-readable text and fully reconstructed from the captured traffic.

## 5. Key Takeaways & Remediation
- **Reconnaissance:** Learned to recognize automated port scanning through packet timing and volume rather than relying on content alone.
- **Layer 2 Attacks:** Understood why ARP's lack of authentication enables Man-in-the-Middle attacks, and how to detect them via Wireshark's built-in heuristics.
- **Protocol Security:** Directly observed why plaintext protocols (FTP, Telnet, HTTP) are considered unsafe, reinforcing the need for encrypted alternatives (SFTP/FTPS, SSH, HTTPS).
- **Remediation:** Network segmentation, ARP inspection (Dynamic ARP Inspection on managed switches), and enforcing encrypted protocols across the infrastructure.

## 6. Repository Contents
- `/captures`: `.pcapng` files generated during each scenario of this lab.

---
*This project was conducted strictly within an isolated, offline virtual lab for educational purposes. No real network or system was targeted.*
