# Day 13 – Service and Network Traffic Analysis

## Objective
Analyze running network services and inspect network traffic to understand communication between systems and identify potential security weaknesses.

## 1. Tools Used

- Kali Linux
- Metasploitable 2
- Nmap
- Wireshark
- Terminal

## 2. Understanding Network Services

A network service provides functionality to other devices over a network.

Examples:

| Service | Port | Purpose |
|---|---|---|
| FTP | 21 | File transfer |
| SSH | 22 | Secure remote access |
| Telnet | 23 | Remote terminal communication |
| SMTP | 25 | Email transmission |
| DNS | 53 | Domain name resolution |
| HTTP | 80 | Web communication |
| SMB | 445 | File sharing |

## 3. Service Enumeration

Command:

```bash
nmap -sV 192.168.56.101
```

Purpose:
- Identifies running services.
- Detects service versions.
- Helps identify potentially outdated software.

## 4. Understanding Network Traffic

Network traffic refers to data exchanged between devices over a network.

Traffic analysis helps security professionals understand:
- Communication between clients and servers.
- Protocol usage.
- Source and destination addresses.
- Suspicious or unexpected communication.

## 5. Packet Analysis Using Wireshark

Basic workflow:

1. Open Wireshark in Kali Linux.
2. Select the Host-only network interface.
3. Start packet capture.
4. Generate traffic by communicating with Metasploitable 2.
5. Stop the capture.
6. Apply suitable display filters.
7. Inspect packet details.

## 6. Useful Wireshark Filters

| Filter | Purpose |
|---|---|
| `icmp` | Displays ICMP traffic |
| `tcp` | Displays TCP traffic |
| `udp` | Displays UDP traffic |
| `dns` | Displays DNS traffic |
| `http` | Displays HTTP traffic |
| `ip.addr == 192.168.56.101` | Filters traffic involving the target IP |
| `tcp.port == 80` | Displays TCP traffic using port 80 |

## 7. Understanding TCP Communication

TCP establishes a connection using a three-way handshake.

```text
Client                  Server
  |                        |
  |------ SYN ------------>|
  |                        |
  |<----- SYN-ACK ----------|
  |                        |
  |------ ACK ------------>|
  |                        |
  |   Connection Ready     |
```

The three steps are:

1. SYN – Client requests a connection.
2. SYN-ACK – Server acknowledges and responds.
3. ACK – Client confirms the connection.

## 8. Security Observations

During network analysis, security testers should look for:
- Unencrypted communication.
- Unexpected network connections.
- Unnecessary exposed services.
- Unusual traffic patterns.
- Sensitive information transmitted without adequate protection.

## 9. Security Importance

Service and traffic analysis helps identify possible security weaknesses and understand how systems communicate.

It also provides useful evidence for vulnerability assessment and incident investigation.

## Conclusion

This exercise focuses on analyzing network services and inspecting packets using Nmap and Wireshark. Understanding network communication is an important skill in cybersecurity and network security assessment.
