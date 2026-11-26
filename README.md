# Multi-Subnet Network Topology Based on VLSM and OSPF Dynamic Routing

## 📌 Project Description
This networking project focuses on designing and simulating a Wide Area Network (WAN) topology using Cisco Packet Tracer. The project implements the **VLSM (Variable Length Subnet Mask)** technique to allocate IP addresses efficiently based on the specific host requirements of each department, preventing IP wastage.

To connect all subnets dynamically, the **OSPF (Open Shortest Path First)** routing protocol is configured in Area 0. This allows routers to automatically discover routes and perform failover, ensuring robust communication across all subnets, including the Web Server and DNS.

## 🛠️ Technologies & Devices Used
- **Simulator:** Cisco Packet Tracer
- **Routing Protocol:** OSPF (Open Shortest Path First)
- **Addressing Method:** VLSM (Variable Length Subnet Mask)
- **Devices:** 3x Cisco 2911 Routers, 5x Cisco 2960 Switches, 12x PC Clients, 3x Web Server.

## 🌐 Subnet Allocation (VLSM)
- **Marketing (60 Hosts):** 192.168.1.0/26
- **Finance (30 Hosts):** 192.168.1.64/27
- **Warehouse (14 Hosts):** 192.168.1.96/28
- **HR Staff (14 Hosts):** 192.168.1.112/28
- **Server Farm (6 Hosts):** 192.168.1.128/29
- **WAN Links (2 Hosts):** 192.168.1.136/30 & 192.168.1.140/30

## 👥 Project Team (Group 14)
- Samuel Manalu
- Devin Edwin Frederico Siahaan
- **Grace Yesica Simanjuntak**

## 📷 Documentation
*(Upload your topology screenshots, configuration screenshots, and the .pkt file here)*
