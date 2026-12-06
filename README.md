# Network Traffic Analysis with Wireshark

## Project Overview

This hands-on cybersecurity lab focuses on real-world network traffic analysis using Wireshark, with an emphasis on network protocols, packet inspection, TCP anomalies and Security Operations Center (SOC) fundamentals.

## Objectives

- Capture and analyze real network traffic.
- Understand network protocol behavior.
- Analyze TCP connection establishment and termination.
- Investigate TCP anomalies.
- Identify encrypted communication and network metadata.
- Develop foundational SOC investigation skills.

## Tools and Environment

| Component | Description |
|---|---|
| Operating System | Windows 11 |
| Packet Analyzer | Wireshark |
| Capture Driver | Npcap |
| Network Interface | Wi-Fi |
| Command-Line Tools | ipconfig, ping, nslookup |
| Environment | Authorized personal network |

## Network Protocol Analysis

### 1. ARP Analysis

- Identified ARP broadcast requests.
- Examined IP-to-MAC address resolution.
- Analyzed gateway discovery within the local network.

Display filter:

```text
arp
```

### 2. ICMP Analysis

- Generated ICMP traffic using the ping command.
- Identified Echo Request and Echo Reply packets.
- Analyzed TTL values and network connectivity.
- Observed four successful gateway replies.

Display filter:

```text
icmp
```

### 3. DNS Analysis

- Generated DNS queries using nslookup.
- Analyzed DNS queries and responses.
- Identified IPv4 (A) and IPv6 (AAAA) records.
- Observed DNS communication over IPv6.

Display filter:

```text
dns
```

### 4. TCP Three-Way Handshake

Identified the three stages of TCP connection establishment:

1. SYN
2. SYN/ACK
3. ACK

Analyzed source and destination ports, TCP flags and connection establishment.

Display filter:

```text
tcp.flags.syn == 1
```

### 5. HTTPS and TLS Analysis

- Identified HTTPS communication over TCP port 443.
- Analyzed TLS 1.3 Client Hello and Server Hello messages.
- Identified Server Name Indication (SNI).
- Examined encrypted application data.
- Recognized the limitations of encrypted traffic inspection.

Display filters:

```text
tls
tcp.port == 443
```

### 6. TCP Connection Termination

- Identified FIN and ACK flags.
- Examined TCP connection termination.
- Analyzed connection-closing retransmissions.

## TCP Anomaly Analysis

The following TCP analysis indicators were observed during packet inspection:

| Indicator | Possible Interpretation |
|---|---|
| TCP Retransmission | Retransmitted TCP segments |
| TCP Duplicate ACK | Missing or out-of-order segments |
| TCP ZeroWindow | Receiver buffer or flow-control limitations |
| TCP Spurious Retransmission | Potentially unnecessary retransmission |
| Previous Segment Not Captured | Missing segment in the capture |

Display filter:

```text
tcp.analysis.flags
```

These indicators may reflect network conditions, flow-control behavior or capture limitations. They do not independently confirm malicious activity.

## Network Traffic Statistics

A capture containing 503 frames was examined using Wireshark statistical tools.

| Protocol | Frames | Percentage |
|---|---:|---:|
| IPv6 | 421 | 83.7% |
| IPv4 | 72 | 14.3% |
| ARP | 10 | 2.0% |
| TCP | 457 | 90.9% |
| TLS | 185 | 36.8% |

Protocol percentages overlap because protocols operate at different network layers.

### Wireshark Features Explored

- Protocol Hierarchy
- Endpoints
- Conversations
- Follow TCP Stream
- Display Filters
- Packet Details

## SOC Investigation Concepts

The following security scenarios were studied theoretically:

| Threat | Potential Network Indicator |
|---|---|
| Port Scanning | Multiple connection attempts across different ports |
| C2 Beaconing | Repeated periodic external connections |
| DNS Tunneling | Unusual DNS query patterns |
| ARP Spoofing | Unexpected IP-to-MAC address associations |
| Man-in-the-Middle | Potential unauthorized traffic interception |

These scenarios were theoretical exercises. No actual attack was confirmed during this laboratory.

## Evidence and Screenshots

The following screenshots document the practical network traffic analysis performed during this laboratory.

### 1. TCP Anomaly Analysis

![TCP Anomalies](evidence/06-tcp-anomalies.png)

### 2. Protocol Hierarchy

![Protocol Hierarchy](evidence/07-protocol-hierarchy.png)

### 3. Network Endpoints

![Network Endpoints](evidence/08-endpoints.png)

### 4. TCP Conversations

![TCP Conversations](evidence/09-tcp-conversations.png)

### 5. TCP FIN Analysis

![TCP FIN](evidence/11-tcp-fin.png)

### 6. TCP Connection Termination

![TCP Termination](evidence/12-tcp-termination.png)

All published screenshots have been sanitized to protect sensitive network information. Raw packet captures are not publicly shared.

## Skills Developed

- Network Traffic Analysis
- Packet Inspection
- Wireshark Display Filters
- TCP/IP Protocol Analysis
- DNS and ARP Analysis
- TLS Traffic Analysis
- Network Troubleshooting
- Security Monitoring Fundamentals
- SOC Alert Triage Fundamentals
- Technical Documentation

## Conclusion

This laboratory strengthened my understanding of network communication, packet-level analysis and cybersecurity investigation fundamentals.

The project demonstrates the importance of evidence-based analysis and distinguishing network anomalies from confirmed security incidents.

## Project Status

- [x] Network traffic capture
- [x] Network protocol analysis
- [x] TCP handshake analysis
- [x] TLS traffic inspection
- [x] TCP anomaly analysis
- [x] Network statistics analysis
- [x] SOC theoretical assessment
- [x] Evidence and screenshot documentation

## Author

**Gabriel Basoli**

Cybersecurity Student | SOC & Blue Team | Networking
