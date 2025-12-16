# Multi-Area-Dynamic-Routing-and-Access-Control-Project

This repository contains the solution and documentation for the Computer Networks (CL-3001) Final Project, Fall 2025. The project involves the design, configuration, and implementation of a highly complex enterprise-level network topology using Cisco Packet Tracer.

## 🛠️ Project Goals and Objectives

The primary objective of this project was to configure a functional, robust, and secure network incorporating multiple dynamic routing protocols, comprehensive subnetting, and network services.

**Key areas covered include:**

* **Network Design & Subnetting:** Implementation of **Variable Length Subnet Masking (VLSM)** to efficiently allocate IP addresses based on specific host requirements.
* **Dynamic Routing:** Configuration and integration of **OSPF (Area 1 & Area 2)**, **EIGRP (AS 11)**, and **RIP v2**.
* **Route Redistribution:** Establishing seamless communication across all routing protocol domains (OSPF <-> EIGRP <-> RIP) using mutual redistribution.
* **Network Services:** Deployment of **Dynamic Host Configuration Protocol (DHCP)** from centralized servers to two separate client blocks.
* **Network Address Translation (NAT):** Implementation of **Static NAT** for a specific private network (Network G) to allow external access or services.
* **Security and Access Control:** Implementation of **Standard and Extended Access Control Lists (ACLs)** to enforce specific traffic policies (e.g., blocking access to specific servers). 

## 🗂️ Repository Contents

| File Name | Description |
| :--- | :--- |
| `cl3001-network-topology.pkt` | The complete network simulation file configured in **Cisco Packet Tracer (v8.2.2 or above)**. |
| `VLSM_Tree_Documentation.pdf` | Scanned copy of the mandatory **handwritten VLSM chart**, detailing the subnet calculation, network addresses, subnet masks, and host ranges for every network in the topology. |
| `project_instructions.txt` | A copy of the original project brief (for reference). |
| `Configuration_Summary.txt` | Text file containing consolidated configuration summaries (e.g., `show running-config` excerpts) from key redistribution routers (R1, R2, R3, R4) and the NAT router (R10). |

## 🌐 Network Topology Overview

The network is logically divided into three main blocks/rows, utilizing four core redistribution routers (R1-R4) to stitch together different routing domains and OSPF areas.

### Routing Domains:

| Block/Row | Routing Protocol | Area/AS |
| :--- | :--- | :--- |
| **First Block (Top Row, Left)** | **OSPF** | **Area 1** |
| **Second Block (Top Row, Middle)** | **EIGRP** | **AS 11** |
| **Third Block (Top Row, Right)** | **RIP** | **v2** |
| **First Block (Bottom Row, Left)** | **RIP** | **v2** |
| **Second Block (Bottom Row, Right)** | **OSPF** | **Area 2** |

### Redistribution Summary:

Mutual redistribution was configured on the following routers to ensure full network connectivity:

* **Router 1 (R1):** OSPF Area 1 <-> EIGRP AS 11
* **Router 2 (R2):** EIGRP AS 11 <-> RIP v2
* **Router 3 (R3):** RIP v2 <-> OSPF Area 2
* **Router 4 (R4):** OSPF Area 1 <-> OSPF Area 2 (Area Border Router - ABR)

### Service Configuration:

* **DHCP 2:** Services IP addresses to all hosts in the top row (OSPF Area 1, EIGRP, and RIP).
* **DHCP 1:** Services IP addresses to all hosts in the bottom row (RIP and OSPF Area 2).

## 🔒 Security and NAT Implementation

### Access Control Lists (ACLs)

ACLs were implemented to meet the following security requirements:

* **Network A -> TFTP Server:** Blocked.
* **PC from Network L -> Web Server:** Blocked.
* **PC from Network E -> Data Server:** Blocked.

### Network Address Translation (NAT)

* **Static NAT** was configured on **Router 10** to translate the private IP address **[Your Private IP Address Here]** of a host in Network G to a public IP address **[Your Public IP Address Here]**.

## 💻 How to Run the Project

1.  Download and install **Cisco Packet Tracer Student Version 8.2.2 or higher** (latest is 9.0.0) from the official Cisco Networking Academy website.
2.  Clone this repository.
3.  Open the `cl3001-network-topology.pkt` file.
4.  Allow all devices (Routers, Switches, PCs, Servers) to boot up and for routing protocols to converge.
5.  Verify connectivity using **Ping** tests between devices across different routing domains and check routing tables (`show ip route`) on key routers.
