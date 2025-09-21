# Introduction to Wireshark – Network Traffic Analysis Lab

## Overview
This project documents my hands-on experience with **Wireshark**, focusing on capturing and analyzing ICMP traffic within a simulated network topology.  
The lab was conducted inside the Cisco CyberOps Workstation VM using **Mininet**, where I built a network of hosts, a switch, and a router to observe both local and routed traffic.

The goal was to strengthen my skills in **network analysis, packet inspection, and understanding how encapsulation works across OSI layers**.

---

## Objectives
- Set up a Mininet network topology with multiple hosts and a router.  
- Capture and filter ICMP (ping) packets using Wireshark.  
- Compare packet behavior when traffic is local (within the same LAN) vs routed (across networks).  
- Analyze Ethernet II, IPv4, and ICMP headers.  
- Demonstrate professional cybersecurity workflow: capture → analyze → document findings.

---

## Tools & Environment
- **Cisco CyberOps VM** (Ubuntu-based)  
- **Mininet** (network emulator)  
- **Wireshark** (packet capture and analysis tool)  
- **Command-line utilities**: `ping`, `ip address`

---

## Lab Process
1. **Setup**
   - Launched Mininet topology (`cyberops_topo.py`) with hosts H1–H4 and router R1.
   - Verified IP and MAC addresses of H1 and H2 using `ip address`.

2. **Capturing ICMP (Local Traffic)**
   - Initiated a ping from H1 → H2.
   - Captured packets in Wireshark using interface `h1-eth0`.
   - Applied display filter: `icmp`.

3. **Analysis**
   - Observed Ethernet II headers:
     - Source MAC = H1
     - Destination MAC = H2
   - Observed IPv4 headers:
     - Source IP = H1
     - Destination IP = H2
   - Confirmed direct host-to-host communication on the same LAN.

4. **Capturing ICMP (Routed Traffic)**
   - Initiated a ping from H1 → H4 (remote host, different LAN).
   - Captured packets in Wireshark.
   - Observed Ethernet II headers:
     - Source MAC = H1
     - Destination MAC = R1 (router interface)
   - Observed IPv4 headers:
     - Source IP = H1
     - Destination IP = H4
   - Demonstrated how routers forward packets: MAC addresses change hop-by-hop, while IP addresses remain end-to-end.

5. **Cleanup**
   - Stopped Mininet and cleared environment (`sudo mn -c`).

---

## Key Findings
- ICMP traffic is encapsulated within IPv4, which is further encapsulated within Ethernet II frames.  
- On the same LAN, packets are delivered directly between host MAC addresses.  
- Across networks, the router’s MAC address becomes the next-hop destination, while IP addresses remain unchanged.  
- Wireshark filtering (`icmp`) provides clarity for targeted analysis.  

---

## Skills Demonstrated
- Practical **packet capture and analysis**.  
- Understanding of **encapsulation and network layers (Ethernet, IP, ICMP)**.  
- Ability to interpret **routing behavior** in packet traces.  
- Documenting and communicating cybersecurity workflows in a **professional, portfolio-ready format**.  

---

## Screenshots
Screenshots of packet captures and analyses are stored in the `/screenshots` folder.  

---

## Author
**Joshua Israel Babatomiwa**  
Cybersecurity Analyst | Cisco Certified CyberOps Associate  
