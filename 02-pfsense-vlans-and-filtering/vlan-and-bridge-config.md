# Phase 2: Virtual Networking, VLANs & pfSense Perimeter

## Bridge Architecture: OVS vs. Linux Bridge
* Evaluated **Open vSwitch (OVS)** vs. **Linux Bridge** in Proxmox VE for virtual switching and VLAN tagging.
* Created dedicated internal network interfaces/bridges inside Proxmox to separate WAN, LAN, and isolated lab segments.

## VM Deployment & Adapter Assignment
| VM | Role | Network Interfaces |
| :--- | :--- | :--- |
| **pfSense** | Perimeter Firewall / Router | `WAN` (External/Management Bridge), `LAN` (Internal/VLAN Bridge) |
| **Kali Linux** | Security Testing / Red Team | Connected to internal LAN/VLAN bridge |
| **Ubuntu Server** | Target / Management Host | Moved between isolated bridges and VLANs for testing |

## pfSense Initial Setup & Access Rules
1. **WAN Inbound Management:** Added an explicit firewall rule on the pfSense WAN interface to allow controlled inbound GUI management access during lab buildout.
2. **LAN GUI Configuration:** Accessed and configured the pfSense web configurator from the internal LAN segment.
3. **VLANs & DHCP:**
   * Created VLAN interfaces in Proxmox and pfSense to segment lab traffic.
   * Configured DHCP server scopes inside Proxmox/pfSense to assign addresses per segment.
   * Applied Proxmox firewall rules and migrated VMs into their target VLANs.

## Verification Checklist
- [ ] VMs receive expected IP leases from their assigned VLAN DHCP scope.
- [ ] pfSense web GUI is reachable from authorized management interfaces.
- [ ] Inter-VLAN / outbound traffic is governed by explicit firewall rules.
