# Day 12 – Discover and Enumerate Metasploitable 2

## Objective
Discover the Metasploitable 2 virtual machine and enumerate its network information, open ports, and running services using Kali Linux.

## 1. Lab Environment

Tools used:
- Kali Linux
- Metasploitable 2
- Oracle VirtualBox
- Nmap

Network configuration:
- Kali Linux: Host-only network
- Metasploitable 2: Host-only network

The isolated lab environment allows security testing without exposing the vulnerable target to an external network.

## 2. Understanding Network Discovery

Network discovery is the process of identifying active devices on a network.

It helps security testers understand which systems are available for further security assessment.

## 3. Checking IP Configuration

Command:

```bash
ip addr
```

Purpose:
- Displays network interfaces.
- Identifies assigned IP addresses.
- Helps identify the Host-only network interface.

## 4. Checking Target Connectivity

Command:

```bash
ping -c 4 192.168.56.101
```

Purpose:
- Tests connectivity between Kali Linux and Metasploitable 2.
- Checks whether the target responds to ICMP requests.

## 5. Host Discovery Using Nmap

Command:

```bash
nmap -sn 192.168.56.0/24
```

Purpose:
- Performs host discovery on the Host-only subnet.
- Identifies responding devices.

## 6. Port Scanning

Command:

```bash
nmap 192.168.56.101
```

Purpose:
- Identifies open TCP ports.
- Helps determine which services may be running on the target.

## 7. Service Version Detection

Command:

```bash
nmap -sV 192.168.56.101
```

Purpose:
- Identifies service names.
- Attempts to determine service versions.
- Helps identify potentially outdated software.

## 8. Observed Open Services

Example services commonly found on Metasploitable 2:

| Port | Service | Purpose |
|---|---|---|
| 21 | FTP | File transfer |
| 22 | SSH | Secure remote access |
| 23 | Telnet | Remote terminal access |
| 25 | SMTP | Email transfer |
| 53 | DNS | Domain name resolution |
| 80 | HTTP | Web server |
| 139 | NetBIOS | Network file sharing |
| 445 | SMB | File and printer sharing |

Actual scan results should be recorded from the lab environment.

## 9. Security Importance

Network discovery and enumeration help identify:
- Exposed network services.
- Unnecessary open ports.
- Outdated service versions.
- Potential attack surfaces.
- Services requiring additional security assessment.

## Conclusion

This exercise introduces network discovery and enumeration using Nmap. Identifying active hosts, open ports, and service versions provides the foundation for further security analysis.

