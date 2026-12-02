# Day 07 – Network Enumeration & Nmap

## Objective
To understand network enumeration, identify open ports and services, detect service versions, and perform basic network scanning using Nmap in an isolated virtual lab.

## Lab Environment
- **Attacker Machine:** Kali Linux
- **Target Machine:** Metasploitable 2
- **Virtualization:** Oracle VirtualBox
- **Network Type:** Host-Only Network

## IP Address Configuration

| Machine | IP Address |
|---|---|
| Kali Linux | 192.168.56.102 |
| Metasploitable 2 | 192.168.56.101 |

## Tasks Performed

### 1. Nmap Installation Verification

Command:
```bash
nmap --version
```
Verified that Nmap was installed and working on Kali Linux.

### 2. Network Interface Identification

Command:
```bash
ip addr
```
Identified the network interfaces and IP addresses assigned to Kali Linux.

### 3. Connectivity Testing

Command:
```bash
ping -c 4 192.168.56.101
```
**Result:** Successfully received all 4 packets with 0% packet loss.

### 4. Basic Nmap Scan

Command:
```bash
nmap 192.168.56.101
```
Discovered open TCP ports and their associated services on Metasploitable 2.

Some discovered ports included:
- 21 – FTP
- 22 – SSH
- 23 – Telnet
- 25 – SMTP
- 53 – DNS
- 80 – HTTP
- 139 – NetBIOS
- 445 – SMB

### 5. Service Version Detection

Command:
```bash
nmap -sV 192.168.56.101
```

Identified software and service versions, including:
- vsftpd 2.3.4
- OpenSSH 4.7p1
- ISC BIND 9.4.2
- Apache httpd 2.2.8
- Postfix smtpd
- Samba

### 6. Saving Scan Results

Command:
```bash
nmap -sV 192.168.56.101 -oN day7-scan.txt
```

Saved the Nmap service detection results in a text file for documentation and further analysis.

## Key Learnings
- Understood the basics of network enumeration.
- Learned how to identify open and closed ports.
- Practised using Nmap for network scanning.
- Learned service version detection using `-sV`.
- Understood the importance of identifying outdated services.
- Learned how to save scan results for security documentation.

## Tools Used
- Kali Linux
- Nmap
- Metasploitable 2
- Oracle VirtualBox

## Security Observation
Identifying open ports and outdated services helps security professionals understand a system's attack surface and investigate potential vulnerabilities.

## Conclusion
Successfully performed network enumeration and Nmap scanning in an isolated virtual lab. Identified open ports, detected service versions, and saved scan results for future security analysis.

**Note:** All scanning activities were performed against my own intentionally vulnerable Metasploitable 2 lab machine.
