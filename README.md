# Networking-Basics-for-Cyber-Security
# Task 3: Networking Basics for Cyber Security

## 📌 Overview
This module explores the "language of the internet." By capturing and analyzing live network traffic, this task demonstrates how data moves across a network, how protocols function, and how to distinguish between secure and insecure communication.

## 🛠️ Tools Used
* **Primary Tool:** [Wireshark](https://www.wireshark.org/) (Network Protocol Analyzer)
* **Alternative Tools:** `tcpdump`, Microsoft Network Monitor
* **Concepts:** OSI Model, TCP/IP Suite, Encapsulation

---

## 🔍 Core Learning Objectives

### 1. Fundamental Concepts
Understanding the identity and routing of data:
* **IP Address:** Logical addressing for routing between networks.
* **MAC Address:** Physical addressing for local hardware identification.
* **DNS:** The "phonebook" of the internet, translating domain names to IPs.

### 2. The TCP Three-Way Handshake
Observing how reliable connections are established. I captured and analyzed the classic connection sequence:
1.  **SYN** (Synchronize)
2.  **SYN-ACK** (Synchronize-Acknowledge)
3.  **ACK** (Acknowledge)



### 3. Traffic Analysis & Filtering
Using Wireshark display filters to isolate specific traffic:
* `http`: Identifying unencrypted web traffic.
* `dns`: Analyzing name resolution queries and responses.
* `tcp.flags.syn == 1`: Identifying connection requests.

### 4. Plain-Text vs. Encryption
Comparing the security of different protocols:
* **HTTP/Telnet/FTP:** Observed how credentials and data are visible in plain text.
* **HTTPS (TLS):** Observed how data is obscured through encryption, protecting user privacy.



---

## 🛠️ Methodology & Observation
1.  **Capture:** Started a live capture on the active Network Interface Card (NIC).
2.  **Filter:** Applied protocol-specific filters to reduce noise.
3.  **Inspect:** Deep-dived into the Packet Details pane to see Ethernet, IP, and TCP headers.
4.  **Analyze:** Followed TCP streams to reconstruct conversations between the client and server.

---

## 📂 Deliverables
| File | Description |
| :--- | :--- |
| `network_analysis.pcapng` | The saved packet capture file showing DNS and TCP handshakes. |
| `Analysis_Report.pdf` | A detailed report explaining the observed traffic and security implications. |
