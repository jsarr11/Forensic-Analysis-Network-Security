# Network Intrusion Detection & Forensic Analysis Lab

## Overview
This project demonstrates the implementation and forensic evaluation of Network Intrusion Detection (IDS) and Prevention Systems (IPS) within a virtualized environment. The lab simulates a real-world attack-defense scenario between an attacker (Kali Linux) and a victim (Ubuntu), with a signature-based detection engine (Snort) monitoring the traffic.

## Key Features
*   **Infrastructure as Code**: Automated environment setup using **Vagrant** and **VirtualBox**.
*   **Multi-Layer Detection**: Successful identification of attacks across three distinct OSI layers.
*   **Forensic Evidence**: Packet capture (PCAP) analysis highlighting automated vs. human behavior patterns.
*   **Active Mitigation**: Transition from passive detection (Snort) to active prevention using **Fail2Ban**.

## Tech Stack
*   **Hypervisor**: VirtualBox / Vagrant
*   **IDS**: Snort
*   **IPS**: Fail2Ban
*   **Analysis Tools**: Wireshark, tcpdump
*   **Attack Tools**: Hping3 (DoS), THC-Hydra (Brute Force), cURL (Web Traversal)

## Attack Scenarios & Results

| Attack Vector | OSI Layer | Tool | Detection Method |
| :--- | :--- | :--- | :--- |
| **TCP SYN Flood** | Layer 4 | hping3 | Volumetric/Threshold Analysis |
| **SSH Brute Force** | Layer 7 | Hydra | Traffic Profiling (Sawtooth Pattern) |
| **Directory Traversal** | Layer 7 | cURL | Deep Packet Inspection (DPI) |

## Forensic Highlights
### Automated Brute Force Detection
Through PCAP analysis, we identified a rhythmic **"sawtooth" pattern** in packet inter-arrival times, peaking at 125 packets/sec. This mechanical consistency served as indisputable evidence of an automated dictionary attack via Hydra, distinguishing it from irregular human behavior.

### Application Layer Reconstruction
For stealthy, low-volume attacks like Directory Traversal, we utilized the **"Follow TCP Stream"** feature to reconstruct the Application Layer conversation. This revealed the malicious `GET /etc/passwd` request even when the server responded with a 404 error.

## Mitigation Strategy
The system was hardened by deploying **Fail2Ban** to monitor `/var/log/auth.log`. 
*   **Policy**: 3 failed attempts trigger a 600-second ban.
*   **Execution**: The system autonomously modified `iptables` to drop incoming traffic from the attacker's IP upon threat detection.

## Repository Structure
*   `/infrastructure`: Vagrant configuration files.
*   `/pcaps`: Raw packet captures of the simulated attacks.
*   `/report`: Full technical documentation.
