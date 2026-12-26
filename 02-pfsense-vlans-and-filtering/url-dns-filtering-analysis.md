# Phase 3: URL Filtering, DNS Security & Bypass Remediation

## How Firewalls Filter Websites (Protocol Level)
* **DNS Inspection:** Clients query a DNS resolver to translate a domain (FQDN) into an IP address; firewalls can inspect or block based on the queried domain.
* **TCP & TLS Handshakes:** During the TLS handshake, the client typically sends the requested hostname in the **Server Name Indication (SNI)** field, allowing firewalls to identify the destination FQDN.
* **Category Databases:** Firewalls map extracted FQDNs to URL filtering categories (e.g., BrightCloud concepts) to enforce policy (allow/block/log).

## Real-World Limitations & Encryption Impact
| Method | Strengths | Limitations / Failure Modes |
| :--- | :--- | :--- |
| **DNS Filtering** | Lightweight; works across protocols before connection setup. | Bypassed if clients hardcode external DNS resolvers (e.g., `8.8.8.8`, `1.1.1.1`) or use DNS-over-HTTPS (DoH). |
| **SNI Filtering** | Inspects the actual destination hostname inside TLS traffic. | **TLS 1.3** and **Encrypted ClientHello (ECH)** encrypt handshake metadata, preventing passive FQDN extraction. |

## pfSense Lab Configuration
1. Configured the **pfSense DNS Resolver** for internal lab clients.
2. Implemented category-based URL filtering rules to restrict test domains.
3. Validated blocking behavior from the client VMs (Ubuntu / Kali Linux) using browser and CLI checks (`dig`, `nslookup`, `curl`).

## DNS Bypass Testing & Remediation
* **Bypass Test:** Manually changed a client VM's DNS server to a public resolver to verify whether filtering rules could be circumvented.
* **Remediation:** Added explicit pfSense firewall rules on LAN/VLAN interfaces to:
  * Allow DNS (`UDP/TCP 53`) only to the authorized pfSense DNS Resolver.
  * Block (or redirect) outbound DNS traffic destined for external resolvers.
  * Monitor/restrict DoH (`TCP 443` to known DoH endpoints) as needed.
