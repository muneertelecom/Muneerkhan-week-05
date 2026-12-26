# ITSimplera Solutions – Enterprise Multi-Branch Network

<p align="center">

**15-Router Enterprise Network Architecture**

*Design • Configuration • Routing • Security • Network Services*

</p>

---

## 📌 Project Overview

This project demonstrates the design and implementation of a **15-router Enterprise Multi-Branch Network** for ITSimplera Solutions.

The network connects Headquarters (HQ) with five regional branches:

- Lahore
- Karachi
- Islamabad
- Peshawar
- Multan

It provides centralized network services, secure WAN connectivity, dynamic routing, Internet access, network segmentation, and WAN redundancy.

The project is developed using **Cisco Packet Tracer and GNS3** as part of the ITSimplera Solutions Network Administration Internship Assignment.

## 🏗️ Network Architecture

**Architecture:** Hub-and-Spoke Topology

**Total Routers:** 15

**Network Sites:** 6 (1 Headquarters + 5 Branches)

**Main Components:**
- Dual HQ WAN routers (HQ-CORE1 and HQ-CORE2)
- HQ LAN and Edge routers
- Two routers at each regional branch
- Centralized servers and network services
- ISP connectivity

## 🌐 Network Technologies

| Category | Technologies |
|---|---|
| Routing | OSPF, Static Routing |
| WAN | PPP, CHAP |
| Tunneling | GRE Tunnels |
| Redundancy | Primary/Backup WAN, Floating Static Routes |
| Switching | VLANs, Trunking, Inter-VLAN Routing |
| DHCP | DHCP Server, DHCP Relay |
| Internet | NAT/PAT Overload |
| Security | SSH, Standard ACL |
| Network Management | NTP, Syslog, SNMP |
| Services | DNS, HTTP/HTTPS, FTP, TFTP |

## 🖥️ VLAN Configuration

| VLAN | Department | HQ Subnet |
|---|---|---|
| 10 | Admin | 10.1.10.0/24 |
| 20 | HR | 10.1.20.0/24 |
| 30 | IT | 10.1.30.0/24 |
| 99 | Servers / Management | 10.1.99.0/24 |

Each branch has its own LAN subnet and gateway.

## 📡 IP Addressing

- HQ LAN: `10.1.0.0/16` address space
- Branch LANs: `10.2.10.0/24` to `10.6.10.0/24`
- WAN Primary Links: `172.16.x.0/30`
- WAN Backup Links: `172.17.x.0/30`
- Primary GRE: `10.250.x.0/30`
- Backup GRE: `10.251.x.0/30`
- Router Loopbacks: `10.255.0.1/32` to `10.255.0.15/32`

## ⚙️ Key Implementations

1. Configured PPP with CHAP authentication for WAN connectivity.
2. Implemented dual GRE tunnels for primary and backup connectivity.
3. Configured OSPF Area 0 for dynamic routing.
4. Assigned Loopback0 addresses as stable OSPF Router IDs.
5. Implemented VLAN segmentation at Headquarters.
6. Configured DHCP and DHCP Relay for automatic IP allocation.
7. Implemented NAT/PAT for Internet access.
8. Configured floating static routes for backup connectivity.
9. Applied SSH-only remote management with ACL restrictions.
10. Planned centralized network monitoring and server services.

## 🗂️ Repository Structure

```text
ITSimplera-Enterprise-Network/
│
├── Muneer_Khan_Report.pdf
│
├── configs/
│   ├── HQ/
│   ├── Lahore/
│   ├── Karachi/
│   ├── Islamabad/
│   ├── Peshawar/
│   └── Multan/
│
├── evidence/
│   ├── Packet_Tracer/
│   └── GNS3/
│
└── README.md
```

*Note: Optional folders should be included only when their files are available.*

## 🧪 Verification & Testing

The project includes network verification activities such as:

- Router-to-router connectivity testing
- Branch-to-HQ connectivity testing
- OSPF neighbor verification
- GRE tunnel status verification
- Routing table inspection
- VLAN and inter-VLAN connectivity
- DHCP address allocation
- NAT/PAT verification
- SSH access and ACL testing
- WAN failover testing

**Important:** Only verified and successfully completed tests should be marked as completed. Some service and failover evidence remains pending.

## 🛠️ Tools Used

- Cisco Packet Tracer
- GNS3
- Cisco IOS CLI
- Windows PC
- Microsoft Word / PDF Documentation

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Enterprise network architecture and design
- Cisco router and switch configuration
- WAN technologies and GRE tunneling
- Dynamic routing using OSPF
- Network security and remote management
- VLAN segmentation and IP addressing
- Network troubleshooting and verification
- Network documentation

## 👨‍💻 Author

**Muneer Khan**

BS Telecommunications Engineering  
Hazara University, Pakistan

**Project:** Enterprise Multi-Branch Network  
**Organization:** ITSimplera Solutions  
**Submitted To:** Jawad Qayum – Senior Network Administrator  
**Submission Date:** 25 December 2026

---

<p align="center">

**Learning • Building • Configuring • Troubleshooting**

*Enterprise Networking Project – 2026*

</p>
