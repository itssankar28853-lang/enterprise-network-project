# 🏢 Enterprise Network Design Project
### Cisco Packet Tracer Simulation

> A fully simulated multi-branch enterprise network with HQ and 6 remote branch offices, built using Cisco Packet Tracer.

**Prepared by:** Siva Sankar  
**Date:** June 2026  
**Tool:** Cisco Packet Tracer 8.2.2

---

## 📌 Project Overview

This project documents the design, configuration, and implementation of a **multi-branch enterprise network** simulated using Cisco Packet Tracer. The network models a realistic corporate environment with a Headquarters (HQ) site and six remote branch offices, all interconnected via WAN links.

| Detail | Info |
|---|---|
| Topology | Multi-Branch Hierarchical WAN |
| Routing | OSPF + Static |
| Services | DHCP, DNS, HTTP, FTP, Email, NTP, Syslog |
| Router Model | Cisco 2911 / ISR Series |
| Switch Model | Cisco 2960 Series |
| IOS Version | 15.1 (Routers) / 15.0 (Switches) |

---

## 🎯 Objectives

- Design a scalable hierarchical network for a company with HQ and 6 branch offices
- Implement **OSPF dynamic routing** between all routers for optimal path selection
- Configure **DHCP** on branch routers to dynamically assign IPs to end devices
- Deploy enterprise-grade servers: DNS, Web (HTTP/HTTPS), Email (SMTP/POP3), FTP, File, Backup, NTP, Syslog
- Apply **VLAN segmentation** at HQ for department isolation (HR, IT, SOC, Servers, IoT, CCTV)
- Implement **Layer 2 security**: port security, DHCP snooping, Spanning Tree PortFast
- Enable **SNMP monitoring** and management VLAN for network administration

---

## 🗺️ Network Topology

### Architecture

```
Internet
   |
[ISP Router] — 200.1.1.0/30
   |
[HQ Router] ←————————————————————— Central Hub + VLANs
   |    |    |    |    |    |
  B1   B2   B3   B4   B5   B6
       |         |         |
      (B1↔B2) (B3↔B4) (B5↔B6)  ← Redundant Ring Links
```

### Site Summary

| Site | Router | LAN Network(s) | Role |
|---|---|---|---|
| HQ | HQ-Router | 192.168.10–50.0/24, 10.10.10.0/24 | Central Hub + Servers |
| Branch 1 | Branch1-Router | 192.168.11.0/24, 192.168.111.0/24 | Staff + Guest |
| Branch 2 | Branch2-Router | 192.168.12.0/24, 192.168.112.0/24 | Staff + Guest |
| Branch 3 | Branch3-Router | 192.168.13.0/24, 192.168.113.0/24 | Staff + Guest |
| Branch 4 | Branch4-Router | 192.168.14.0/24, 192.168.114.0/24 | Staff + Guest |
| Branch 5 | Branch5-Router | 192.168.15.0/24, 192.168.115.0/24 | Staff + Guest |
| Branch 6 | Branch6-Router | 192.168.16.0/24, 192.168.116.0/24 | Staff + Guest |

---

## 🔌 VLAN Design (HQ)

| VLAN | Name | Subnet | Purpose |
|---|---|---|---|
| VLAN 10 | HR | 192.168.10.0/24 | Human Resources |
| VLAN 20 | IT | 192.168.20.0/24 | IT Department |
| VLAN 30 | Servers | 192.168.30.0/24 | Server Farm |
| VLAN 40 | SOC | 192.168.40.0/24 | Security Operations Center |
| VLAN 50 | IoT | 192.168.50.0/24 | IoT Devices |
| VLAN 99 | Management | 10.10.10.0/24 | Network Management |

---

## 🖥️ Servers Deployed

| Server | Role | Location |
|---|---|---|
| SOC Server | Security monitoring (Syslog/SNMP) | HQ VLAN 40 |
| DNS Server | Domain name resolution | HQ VLAN 30 — 192.168.30.10 |
| Web Server | HTTP/HTTPS hosting | HQ VLAN 30 |
| Email Server | SMTP/POP3 mail services | HQ VLAN 30 |
| File Server | FTP file sharing | HQ VLAN 30 |
| Backup Server | Data backup | HQ VLAN 30 |
| Internet Server | Simulated internet (8.8.8.8) | ISP side |

---

## 🔒 Security Features

- **Port Security** on all access switches
- **DHCP Snooping** to prevent rogue DHCP attacks
- **Spanning Tree PortFast** on end-device ports
- **Management VLAN 99** isolated for admin access only
- **SNMP** monitoring enabled for network visibility

---

## 📁 Files in This Repository

| File | Description |
|---|---|
| `Enter_prise_last.docx` | Full project report with all configurations |
| `*.pkt` | Cisco Packet Tracer simulation file |
| `README.md` | This file |

---

## 🚀 How to Open the Simulation

1. Install **Cisco Packet Tracer** (version 8.2.2 or later)
2. Open the `.pkt` file from this repository
3. Explore the topology, click on any device to view its configuration
4. Use the simulation mode to test packet flow across the network

> **Download Cisco Packet Tracer:** [https://www.netacad.com/courses/packet-tracer](https://www.netacad.com/courses/packet-tracer) (free with Cisco NetAcad account)

---

## 👤 Author

**Siva Sankar**  
Enterprise Network Design — June 2026
