<div align="center">

# 🌐 Network Traffic Analysis Using Wireshark

### Packet Analysis | Network Troubleshooting | Security Investigation

**Capture. Analyze. Investigate. Understand.**

A hands-on network traffic analysis project focused on examining captured network packets, understanding communication protocols, investigating network behavior, and identifying potential anomalies using Wireshark.

<br>

![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![TCP/IP](https://img.shields.io/badge/TCP%2FIP-Networking-blue?style=for-the-badge)
![DNS](https://img.shields.io/badge/DNS-Analysis-orange?style=for-the-badge)
![HTTP](https://img.shields.io/badge/HTTP%2FHTTPS-Analysis-green?style=for-the-badge)
![UDP](https://img.shields.io/badge/UDP-Protocol-purple?style=for-the-badge)

</div>

---

## 📌 Overview

**Network Traffic Analysis Using Wireshark** is a practical cybersecurity and networking project involving the examination of captured network traffic to understand communication patterns, analyze protocols, and investigate potential network anomalies.

Using Wireshark and TShark, I analyzed **2,435 network packets** across multiple protocols, including TCP, UDP, DNS, HTTP/HTTPS, TLS, QUIC, and ICMP.

The investigation focused on understanding network communication, examining TCP connections, analyzing DNS resolution, inspecting TLS sessions, and identifying indicators such as TCP retransmissions and connection resets.

The project also includes a packet-level incident-analysis report documenting the methodology, observations, findings, and supporting evidence.

## 📊 Project Highlights

| Metric | Analyzed Result |
|:---|---:|
| Total packets analyzed | **2,435** |
| TCP packets | **1,783** |
| UDP packets | **632** |
| DNS packets | **164** |
| HTTP packets | **41** |
| QUIC packets | **468** |
| TCP retransmissions | **16** |
| TCP resets | **8** |

## 🎯 Project Objectives

- Understand real-world network communication through packet-level analysis.
- Analyze TCP/IP communication and transport-layer protocols.
- Investigate DNS queries and responses.
- Examine TCP three-way handshakes and connection termination.
- Understand TLS sessions and encrypted communication.
- Identify retransmissions, TCP resets, and other network indicators.
- Document network observations through an incident-analysis report.

## 🔍 Key Analysis & Investigation

### 01 — Protocol Analysis

- Analyzed TCP and UDP communication.
- Identified DNS and HTTP traffic.
- Examined TLS and QUIC sessions.
- Investigated ICMP and ICMPv6 traffic.
- Studied protocol distribution and packet statistics.

### 02 — TCP/IP Investigation

- Examined TCP three-way handshakes.
- Investigated connection establishment and termination.
- Analyzed TCP retransmissions.
- Identified TCP reset (RST) packets.
- Studied source and destination IP addresses and port numbers.

### 03 — DNS Analysis

- Investigated DNS queries and responses.
- Examined domain resolution activity.
- Observed DNS communication patterns.
- Identified potentially unusual DNS activity for further investigation.

### 04 — Network Anomaly Investigation

- Identified TCP retransmissions and connection resets.
- Examined unusual communication patterns.
- Investigated potential TCP port-scanning indicators.
- Reviewed DNS activity for possible anomalies.

> **Note:** These observations are investigation indicators, not confirmation of malicious activity. Additional context and validation are necessary before classifying traffic as suspicious.

## 🛠️ Tools & Technologies

| Tool / Technology | Purpose |
|:---|:---|
| Wireshark | Packet capture analysis and protocol inspection |
| TShark | Command-line packet analysis and field extraction |
| TCP/IP | Network communication analysis |
| DNS | Domain resolution investigation |
| HTTP/HTTPS | Web traffic analysis |
| TLS | Encrypted session analysis |
| UDP | Connectionless communication analysis |
| ICMP | Network diagnostic traffic analysis |

## ⚙️ Analysis Workflow

The project follows a structured packet-analysis workflow:

```text
       PCAPNG Capture
              |
              ▼
      Wireshark Inspection
              |
              ▼
       Protocol Analysis
              |
              ▼
       TCP/IP Investigation
              |
       ┌──────┼──────┐
       ▼      ▼      ▼
      DNS    TLS   TCP/UDP
    Analysis Analysis Analysis
       |      |      |
       └──────┼──────┘
              ▼
      Anomaly Investigation
              |
              ▼
      Evidence Documentation
              |
              ▼
     Incident Analysis Report
```

## 📸 Analysis Screenshots

<details>
<summary><b>View Wireshark & TShark Analysis</b></summary>

### Protocol Hierarchy

![TShark Protocol Hierarchy](screenshots/20_tshark_protocol_hierarchy_public.png)

### Packet Field Extraction

![Packet Field Extraction](screenshots/21_tshark_packet_field_extraction_public.png)

</details>

<details>
<summary><b>View Protocol & Network Statistics</b></summary>

### Protocol Statistics

![Protocol Statistics](screenshots/22_cpp_protocol_statistics_public.png)

### Port Statistics

![Port Statistics](screenshots/24_cpp_port_statistics_public.png)

</details>

<details>
<summary><b>View Security Investigation</b></summary>

### Security Analysis

![Security Analysis](screenshots/25_security_analysis_final_public.png)

### TCP Port Scan Analysis

![TCP Port Scan](screenshots/26_TCP_Port_Scan_Analysis_public.png)

### DNS Anomaly Analysis

![DNS Anomaly](screenshots/27_dns_anomaly_analysis_public.png)

</details>

## 📄 Project Documentation

A detailed packet-level incident-analysis report is included in the repository.

**Report:** `Network_Traffic_Incident_Analysis.docx`

The report covers:

- Network traffic overview.
- Protocol statistics.
- Packet-level investigation methodology.
- DNS resolution analysis.
- TCP handshake and connection investigation.
- TLS session observations.
- TCP retransmission and reset analysis.
- Network anomaly findings.
- Supporting evidence and conclusions.

## 📁 Repository Structure

```text
Network-Traffic-Analysis-Wireshark/
│
├── screenshots/
│   ├── 20_tshark_protocol_hierarchy_public.png
│   ├── 21_tshark_packet_field_extraction_public.png
│   ├── 22_cpp_protocol_statistics_public.png
│   ├── 24_cpp_port_statistics_public.png
│   ├── 25_security_analysis_final_public.png
│   ├── 26_TCP_Port_Scan_Analysis_public.png
│   └── 27_dns_anomaly_analysis_public.png
│
├── Network_Traffic_Incident_Analysis.docx
│
└── README.md
```

## 🚀 Project Scope

This project focuses on **offline network traffic analysis** using previously captured PCAPNG data.

It demonstrates practical understanding of network protocols, packet inspection, traffic investigation, and basic security anomaly identification.

It is intended for learning, network troubleshooting, and initial security investigation rather than real-time intrusion detection.

Raw packet captures containing identifiable network information have been excluded from the public repository.

## 🔮 Future Enhancements

- Advanced Wireshark filtering and protocol analysis.
- Investigation of additional network attack patterns.
- More detailed DNS and TLS traffic investigations.
- Integration with SIEM platforms.
- Automated network anomaly detection.
- Real-time network traffic monitoring.

---

<div align="center">

### 👩‍💻 Developed By

**Khushi Kumari**

B.Tech — Information Technology

*Exploring Network Security | Cybersecurity | SOC Analysis*

</div>
