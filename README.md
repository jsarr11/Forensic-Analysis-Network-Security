# Network Intrusion Detection & Forensic Analysis Lab

## Overview
This project demonstrates the implementation and forensic evaluation of Network Intrusion Detection (IDS) and Prevention Systems (IPS) within a virtualized environment. The lab simulates a real-world attack-defense scenario between an attacker (Kali Linux) and a victim (Ubuntu), with a signature-based detection engine (Snort) monitoring the traffic.

## Key Features
*   **Infrastructure as Code**: Automated environment setup using **Vagrant** and **VirtualBox**.
*   **Multi-Layer Detection**: Successful identification of attacks across three distinct OSI layers[cite: 1].
*   **Forensic Evidence**: Packet capture (PCAP) analysis highlighting automated vs. human behavior patterns[cite: 1].
*   **Active Mitigation**: Transition from passive detection (Snort) to active prevention using **Fail2Ban**[cite: 1].

## Tech Stack
*   **Hypervisor**: VirtualBox / Vagrant[cite: 1]
*   **IDS**: Snort[cite: 1]
*   **IPS**: Fail2Ban[cite: 1]
*   **Analysis Tools**: Wireshark, tcpdump[cite: 1]
*   **Attack Tools**: Hping3 (DoS), THC-Hydra (Brute Force), cURL (Web Traversal)[cite: 1]

## Attack Scenarios & Results

| Attack Vector | OSI Layer | Tool | Detection Method |
| :--- | :--- | :--- | :--- |
| **TCP SYN Flood** | Layer 4 | hping3 | Volumetric/Threshold Analysis[cite: 1] |
| **SSH Brute Force** | Layer 7 | Hydra | Traffic Profiling (Sawtooth Pattern)[cite: 1] |
| **Directory Traversal** | Layer 7 | cURL | Deep Packet Inspection (DPI)[cite: 1] |

## Forensic Highlights
### Automated Brute Force Detection
Through PCAP analysis, we identified a rhythmic **"sawtooth" pattern** in packet inter-arrival times, peaking at 125 packets/sec[cite: 1]. This mechanical consistency served as indisputable evidence of an automated dictionary attack via Hydra, distinguishing it from irregular human behavior[cite: 1].

### Application Layer Reconstruction
For stealthy, low-volume attacks like Directory Traversal, we utilized the **"Follow TCP Stream"** feature to reconstruct the Application Layer conversation[cite: 1]. This revealed the malicious `GET /etc/passwd` request even when the server responded with a 404 error[cite: 1].

## Mitigation Strategy
The system was hardened by deploying **Fail2Ban** to monitor `/var/log/auth.log`[cite: 1]. 
*   **Policy**: 3 failed attempts trigger a 600-second ban[cite: 1].
*   **Execution**: The system autonomously modified `iptables` to drop incoming traffic from the attacker's IP upon threat detection[cite: 1].

## Repository Structure
*   `/infrastructure`: Vagrant configuration files[cite: 1].
*   `/pcaps`: Raw packet captures of the simulated attacks[cite: 1].
*   `/report`: Full technical documentation[cite: 1].
