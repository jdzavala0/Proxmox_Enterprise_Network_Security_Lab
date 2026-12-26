# Proxmox Enterprise Network Security & Troubleshooting Lab

## Overview
A multi-phase, virtualized enterprise network security lab built on a **Dell OptiPlex mini PC (32GB RAM)** running **Proxmox VE**. This repository documents the complete environment—from bare-metal hypervisor setup, VLAN segmentation, and pfSense URL/DNS filtering to a nested **EVE-NG** Service Provider topology with automated fault injection and break-fix troubleshooting.

---

## Phase 1: Proxmox VE Foundation & Linux Onboarding
* **Hypervisor Deployment:** Installed and configured Proxmox VE on local hardware, resolving display/GRUB (`Input Signal Out of Range`) and repository/licensing prompts to establish a stable lab platform.
* **Base Compute:** Onboarded and configured an **Ubuntu Server** VM as the foundational endpoint for management, testing, and automation scripts.

## Phase 2: Virtual Networking, VLANs & pfSense Perimeter
* **Bridge & Interface Architecture:** Evaluated **Open vSwitch (OVS) vs. Linux Bridges**, provisioned dedicated virtual network interfaces/bridges inside Proxmox, and migrated VMs across isolated segments.
* **Virtual Machines:** Deployed **pfSense** (firewall/router) and **Kali Linux** alongside Ubuntu.
* **VLANs, DHCP & Access Rules:** Added VLANs and DHCP services inside Proxmox, configured pfSense LAN/WAN firewall rules (including controlled inbound WAN management access for the GUI), and moved VMs into their target VLANs.

## Phase 3: URL Filtering, DNS Security & Bypass Remediation
* **Protocol-Level Analysis:** Studied and tested how firewalls inspect and categorize web traffic using **DNS queries**, **TCP/TLS handshakes**, **TLS SNI**, and category databases (e.g., BrightCloud concepts).
* **Modern Encryption Challenges:** Examined real-world failure modes of DNS/SNI filtering, including the impact of **TLS 1.3** and **Encrypted ClientHello (ECH)** on FQDN visibility.
* **pfSense Filtering & Hardening:** Configured DNS Resolver settings and category-based URL filtering rules in pfSense.
* **Bypass Testing & Remediation:** Tested client-side bypass techniques (such as manually changing DNS servers) and implemented firewall rules to prevent unauthorized DNS bypassing.

## Phase 4: Enterprise WAN Topology in EVE-NG
Deployed **EVE-NG** as a nested VM inside Proxmox with the EVE client pack, Cisco IOL/IOU images, and pfSense appliances to simulate an end-to-end enterprise path:

```text
 [ VPC1 ]   [ Linux ]
    |          |
 (e0/3)     (e0/2)
+------------------+
|     Switch1      |  VLAN 10 (Users) | VLAN 666 (Blackhole)
|  DHCP Snooping   |  Unused Port (e0/1): Shutdown / VLAN 666
+------------------+
        | (e0/0)
        |
+------------------+        +------------------------------------+        +------------------+
|  Branch pfSense1 |        |      Service Provider Core         |        |   App pfSense2   |
|  (FW / Filtering)|        |                                    |        |   (FW / Rules)   |
+------------------+        |  [SP-Router1] <=====> [SP-Router2] |        +------------------+
        | (e0 WAN)          |   1.1.1.1/30  2.2.2.0/30  3.3.3.1/30|                | (e0 WAN)
        +----(e0/1)---------+      |   (GRE Tunnel0: 10.10.0.0/30)+-----(e0/1)-----+
                            |      +--- OSPF Area 0 (MD5 Auth) ---+
                            +------------------------------------+
