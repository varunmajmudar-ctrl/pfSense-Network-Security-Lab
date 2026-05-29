# 🔥 pfSense Firewall Home Lab

> A hands-on cybersecurity home lab built around **pfSense Community Edition** — covering firewall configuration, network segmentation, real-world attack simulation using Kali Linux, and defensive rule implementation. All work performed in a fully virtualized, isolated environment.

---

## 📌 Table of Contents

- [Overview](#overview)
- [Lab Architecture](#lab-architecture)
- [Tools & Technologies](#tools--technologies)
- [Lab Setup](#lab-setup)
- [Firewall Configuration](#firewall-configuration)
- [Attack Simulation](#attack-simulation)
- [Results](#results)
- [Key Takeaways](#key-takeaways)
- [Project Files](#project-files)
- [Disclaimer](#disclaimer)

---

## Overview

This project demonstrates the deployment and hardening of a **pfSense firewall** in a virtualized home lab. The goal was to gain practical, enterprise-relevant experience in:

- Perimeter firewall setup and interface configuration
- Custom firewall rule creation and traffic policy enforcement
- Network segmentation (WAN / LAN zones)
- Real-world attack simulation from an external attacker machine
- Log analysis and attack detection through pfSense's built-in tools

The lab replicates a simplified enterprise network — a firewall sitting between an untrusted external network (WAN) and a protected internal network (LAN) — using entirely free, open-source software.

---

## Lab Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        HOME LAB                             │
│                                                             │
│   ┌──────────────┐       ┌─────────────┐      ┌──────────┐ │
│   │  Kali Linux  │──WAN──│   pfSense   │──LAN──│  Victim  │ │
│   │  (Attacker)  │       │  Firewall   │       │  Machine │ │
│   │ 192.168.1.x  │       │  Gateway    │       │192.168.  │ │
│   └──────────────┘       └─────────────┘       │  10.x    │ │
│                                                 └──────────┘ │
└─────────────────────────────────────────────────────────────┘
```

| Component | Role | IP Address |
|---|---|---|
| pfSense CE | Firewall / Gateway | WAN: DHCP \| LAN: 192.168.10.1 |
| Kali Linux | Attacker (WAN-side) | 192.168.1.x |
| Windows 10 / Ubuntu | Victim (LAN-side) | 192.168.10.x (DHCP) |

> **Screenshot — Network Topology**
> `screenshots/Topology.png`

---

## Tools & Technologies

| Tool | Purpose |
|---|---|
| pfSense CE | Open-source firewall and router platform |
| VirtualBox / VMware | Hypervisor for all virtual machines |
| Kali Linux | Attacker machine — reconnaissance and attack simulation |
| Nmap | Port scanning, OS detection, service enumeration |
| hping3 | TCP/IP packet crafting — SYN flood simulation |
| pfSense Web GUI | Firewall rule management, logging, monitoring |

---

## Lab Setup

### 1. pfSense Installation

- Downloaded pfSense CE ISO from [netgate.com](https://www.netgate.com/pfsense-plus-software/how-to-buy#pfsense-ce)
- Created a VM with 2 network adapters:
  - **Adapter 1 (em0)** → WAN (NAT / Bridged)
  - **Adapter 2 (em1)** → LAN (Internal Network)
- Completed the console-based installation and interface assignment
- Accessed the Web GUI at `http://192.168.X.X` from the LAN machine
- Ran the setup wizard: hostname, DNS (8.8.8.8 / 1.1.1.1), time zone, admin credentials

> **Screenshot — pfSense Installation / Console**
> `screenshots/02_pfsense_install.png`

> **Screenshot — pfSense Web GUI Dashboard**
> `screenshots/03_pfsense_dashboard.png`

### 2. Interface Configuration

| Interface | Type | Address |
|---|---|---|
| WAN (em0) | DHCP | Assigned by hypervisor NAT |
| LAN (em1) | Static | 192.168.X.X / 24 |
| DHCP Server | Enabled on LAN | Range: 192.168.10.100 – .200 |

---

## Firewall Configuration

### Rules Created

| # | Action | Protocol | Source / Destination | Description |
|---|---|---|---|---|
| 1 | ❌ Block | Any | Kali Linux IP (Alias) | Block all traffic from attacker |
| 2 | ❌ Block | TCP | WAN → Port 22 | Block SSH from external |
| 3 | ❌ Block | TCP | WAN → Port 23 | Block Telnet (insecure) |
| 4 | ❌ Block | ICMP | WAN → LAN | Block ping / ICMP requests |
| 5 | ✅ Allow | TCP | LAN → Port 80/443 | Allow HTTP/HTTPS outbound |
| 6 | ✅ Pass | Any | LAN → Any | Default LAN outbound rule |

### Aliases Used

- `Attacker_IPs` — contains Kali Linux WAN IP for easy rule referencing
- `Blocked_Ports` — groups ports 22, 23, 135 for block rules

> **Screenshot — Firewall Rules Page**
> `screenshots/pfsense_rules`


---

## Attack Simulation

All attacks were launched from the **Kali Linux machine (WAN side)** targeting the LAN network through the pfSense firewall.

---

### 💥 1. SYN Flood (DoS Simulation)

```bash
hping3 -S --flood -V -p 80 192.168.10.1
```

Simulated a SYN flood attack against port 80. pfSense firewall logs showed a high volume of blocked SYN packets from the attacker IP — confirming the block rule was working.

> **Screenshot — hping3 Output and pfSense Log During SYN Flood**
> `screenshots/synflood_attack.png`

---

### 📋 6. Firewall Log Analysis

After all rules were applied, attacks were re-run to verify complete blocking. pfSense logs showed each blocked connection with source IP, destination port, protocol, and timestamp.

---

## Results

| Attack / Test | Before Rule | After Rule | Logged |
|---|---|---|---|
| Nmap port scan | Open ports visible | All ports filtered | ✅ Yes |
| ICMP / Ping | Replies received | 100% packet loss | ✅ Yes |
| SSH connection attempt | Connection possible | Blocked | ✅ Yes |
| SYN flood (hping3) | Partial impact | Dropped at WAN | ✅ Yes |
| Telnet access | Port 23 reachable | Blocked by rule | ✅ Yes |

---

## Key Takeaways

- **Deny-by-default** on the WAN interface is the foundational security posture — everything not explicitly allowed is dropped
- **Rule ordering matters** — pfSense processes rules top-to-bottom; a block rule must sit above the default allow rule to be effective
- **Aliases** make firewall policy scalable and easier to maintain, mirroring enterprise object-group practices
- **Log analysis** was essential for validating rule effectiveness and identifying attack patterns (e.g., sequential port scan traffic signatures)
- **Real-time enforcement** — pfSense applied and enforced rule changes instantly with no restart required

---

## Future Enhancements

- [ ] Integrate **Suricata IDS/IPS** package for deep packet inspection
- [ ] Forward pfSense logs to a **SIEM (Splunk / Graylog)** for centralized analysis
- [ ] Add a **DMZ segment** hosting a vulnerable web app (DVWA / OWASP WebGoat)
- [ ] Configure **pfSense OpenVPN** for remote access simulation
- [ ] Implement **pfBlockerNG** for DNS-level threat and ad blocking

---

## Project Files

```
pfsense-home-lab/
├── README.md
├── docs/
│   └── pfSense_Home_Lab_Project.docx
├── screenshots/
│   ├── 01_Topology.png
│   ├── 02_pfsense_install.png
│   ├── 03_pfsense_dashboard.png
│   ├── 04_pfsense_rules.png
│   ├── 05_Wireshark_capture.png
```

---

## Disclaimer

> This project was conducted entirely in a **controlled, isolated virtual lab environment** for **educational purposes only**.
> All attacks were performed on virtual machines owned and operated by the author.
> No real-world networks, systems, or devices were targeted or affected.
> This project is intended to demonstrate knowledge of network security concepts and defensive techniques.

---

*Built as part of a personal cybersecurity learning journey. Inspired by home lab tutorials and the open-source security community.*
