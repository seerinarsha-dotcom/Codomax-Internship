# Day 08 – Wireshark Packet Analysis

## Objective
To understand network packet analysis, capture live network traffic, analyse different network protocols, and use Wireshark display filters to investigate network communication.

## Lab Environment
- **Operating System:** Kali Linux
- **Target Machine:** Metasploitable 2
- **Virtualization:** Oracle VirtualBox
- **Network Tool:** Wireshark

## Network Configuration

| Machine | IP Address |
|---|---|
| Kali Linux | 192.168.56.102 |
| Metasploitable 2 | 192.168.56.101 |

## Tasks Performed

### 1. Opened Wireshark and Started Packet Capture

- Opened Wireshark in Kali Linux.
- Identified available network interfaces.
- Selected `eth0` for Host-only lab traffic.
- Started capturing network packets.

### 2. ICMP Packet Analysis

Command:
```bash
ping -c 4 192.168.56.101
```

Display Filter:
```text
icmp
```

**Observation:**
- Captured ICMP Echo Request and Echo Reply packets.
- Identified source and destination IP addresses.
- Examined packet details using the Wireshark packet details panel.

### 3. DNS Packet Analysis

Command:
```bash
nslookup google.com
```

Display Filter:
```text
dns
```

**Observation:**
- Captured DNS query and response packets on the NAT interface (`eth1`).
- Observed domain name resolution.
- Understood how DNS helps translate domain names into IP addresses.

### 4. TCP Packet Analysis

Command:
```bash
curl http://example.com
```

Display Filter:
```text
tcp
```

**Observation:**

Identified the TCP three-way handshake:

1. SYN – Client requests a connection.
2. SYN-ACK – Server acknowledges the request.
3. ACK – Client confirms the connection.

### 5. HTTP Traffic Analysis

Command:
```bash
curl http://neverssl.com
```

Display Filter:
```text
http
```

**Observation:**
- Identified HTTP GET requests.
- Examined HTTP request details.
- Observed request methods, host information and response details where available.

**Security Note:** Plain HTTP traffic is not encrypted, so information transmitted through it may be visible to someone capturing the traffic.

## Wireshark Display Filters Practised

| Filter | Purpose |
|---|---|
| `icmp` | Display ICMP packets |
| `dns` | Display DNS packets |
| `tcp` | Display TCP packets |
| `http` | Display HTTP packets |

## Key Learnings

- Understood the fundamentals of packet analysis.
- Learned how to capture live network traffic.
- Analysed ICMP, DNS, TCP and HTTP protocols.
- Understood TCP three-way handshake.
- Practised Wireshark display filters.
- Identified source and destination IP addresses.
- Understood how network traffic can help security professionals investigate suspicious activity.

## Tools Used
- Kali Linux
- Wireshark
- VirtualBox
- Metasploitable 2

## Conclusion

Successfully performed practical network packet analysis using Wireshark. Captured and examined ICMP, DNS, TCP and HTTP traffic, practised display filters, and understood the importance of packet analysis in network security monitoring and troubleshooting.

**Lab Note:** All practical activities were performed in my own virtual lab environment.
