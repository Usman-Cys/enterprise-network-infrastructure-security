# Enterprise Multi-Site Network Infrastructure & Security Architecture

**Document Type:** High-Level Design (HLD)  
**Project Type:** Enterprise Network Infrastructure Design and Simulation  
**Version:** 1.0  
**Status:** Phase 1 — Approved Baseline Draft  

---

## 1. Executive Summary

This project focuses on designing and implementing a scalable, secure, and resilient multi-site enterprise network infrastructure spanning five geographical locations.

The proposed infrastructure connects headquarters, a disaster recovery centre, and three regional branches through a centralized enterprise WAN architecture, providing secure communication, controlled access to resources, departmental segmentation, high availability, and centralized network management.

---

## 2. Business & Technical Requirements

- Connect five geographical sites with deterministic, summarizable IPv4 routing.
- Provide secure communication between all branches and headquarters/DR services.
- Support centralized applications and services (DNS, DHCP, App/DB).
- Separate departments through consistent VLAN and firewall/ACL segmentation.
- Provide redundant network infrastructure at the HQ core and planned dual-ISP edge.
- Support future IPv4 and IPv6 expansion via hierarchical `/20` site allocations.
- Implement centralized network monitoring and out-of-band/dedicated network management (`VLAN 80`).

---

## 3. Network Locations & Address Blocks

The enterprise private IPv4 allocation is **`10.40.0.0/16`**, partitioned into contiguous `/20` blocks (4,094 usable hosts per site, 16 `/24` subnets per site) plus a dedicated loopback pool:

| Location | Role | Allocated Block | WAN Link to HQ |
| --- | --- | --- | --- |
| **Islamabad** | Headquarters (HQ) | `10.40.0.0/20` | Hub |
| **Lahore** | Disaster Recovery (DR) Centre | `10.40.16.0/20` | `172.20.0.0/30` |
| **Karachi** | Branch Office 1 | `10.40.32.0/20` | `172.20.0.4/30` |
| **Peshawar** | Branch Office 2 | `10.40.48.0/20` | `172.20.0.8/30` |
| **Rawalpindi** | Branch Office 3 | `10.40.64.0/20` | `172.20.0.12/30` |
| **All Sites** | Infrastructure Loopbacks | `10.40.240.0/24` | — |

---

## 4. Proposed Architecture

The proposed network follows a hierarchical enterprise design consisting of:

1. **WAN and Internet Edge:** `HQ-R1` (with planned dual-ISP routers `ISP-1` and `ISP-2` in Phase 6 using `172.20.0.16/30` and `172.20.0.20/30`; documentation public ranges `198.51.100.0/30` and `203.0.113.0/30`).
2. **Enterprise Routing Layer:** Hub-and-spoke WAN connecting `HQ-R1` to `DR-R1`, `KHI-R1`, `PEW-R1`, and `RWP-R1`.
3. **Core Switching Layer:** Dual multilayer switches (`HQ-CORE1` and `HQ-CORE2`) at Islamabad HQ providing inter-VLAN routing and core redundancy.
4. **Access Switching Layer:** Dedicated employee (`HQ-ACCESS1`) and server (`HQ-SERVER-SW`) access switches at HQ, plus one access switch (`DR-SW1`, `KHI-SW1`, `PEW-SW1`, `RWP-SW1`) at each remote site.
5. **Data Centre Network:** Centralized HQ servers (`HQ-SRV1` — Application, DNS, DHCP) and Lahore DR server farm (`DR-SRV1` in `10.40.20.0/24`).
6. **Network Security and Management:** Security zone boundaries, ACL enforcement, NAT, and dedicated `VLAN 80` management plane.

---

## 5. Routing Architecture

The proposed routing architecture includes:

- **OSPF** for internal dynamic routing (backbone Area 0 at HQ/WAN core, with branch/site segmentation designed cleanly around the `/20` site boundaries).
- **eBGP** for external dual-ISP routing (Phase 6): primary preference via Local Preference (`200` vs `100`) for outbound traffic and AS-Path prepending (`65100 65100`) on the backup path for inbound traffic engineering.
- **Static routing** where appropriate (e.g., default/edge or stub boundaries during phased bring-up).
- **Point-to-point `/30` WAN connectivity** (`172.20.0.0/30`–`172.20.0.20/30`).

---

## 6. Security Architecture

The network will implement:

- **Department-based VLAN segmentation** across all five sites:
  - `VLAN 10` — Management
  - `VLAN 20` — HR
  - `VLAN 30` — Finance
  - `VLAN 40` — IT
  - `VLAN 50` — Servers
  - `VLAN 60` — Voice
  - `VLAN 70` — Guest Wi-Fi
  - `VLAN 80` — Network Management
  - `VLAN 999` — Unused / Native VLAN (blackholed, no IP address)
- **Access Control Lists (ACLs):**
  - Isolate Guest Wi-Fi (`VLAN 70`) from all internal `10.40.0.0/16` and `172.20.0.0/16` networks while permitting Internet egress.
  - Isolate HR (`VLAN 20`) from Finance (`VLAN 30`).
  - Restrict Network Management (`VLAN 80`) access exclusively to authorized IT Admin subnets (`VLAN 40`).
- **Firewall security zones:** `UNTRUST` (ISP/WAN perimeter), `TRUST` (Corporate LAN/DR), `GUEST` (Internet-only), and `MGMT` (device administration).
- **Secure administrative access** (SSHv2, management VLAN restriction).
- **Site-to-site VPN connectivity** (IPsec over WAN links where supported in simulation, documented in full for production routers).

---

## 7. High Availability & Gateway Convention

The design incorporates:

- **Redundant core switching:** Dual core switches (`HQ-CORE1`, `HQ-CORE2`) at Islamabad HQ.
- **First-hop gateway redundancy (HSRP / VRRP):** Consistent host-offset convention across every `/24` VLAN subnet:
  - `.1` — Virtual gateway VIP (Master `priority 110` with preempt on `HQ-CORE1`; Backup `priority 100` on `HQ-CORE2`)
  - `.2` — `HQ-CORE1` physical SVI
  - `.3` — `HQ-CORE2` physical SVI
  - `.10–.49` — Static infrastructure (servers, printers, APs)
  - `.50–.254` — Client workstations & DHCP pools
- **Link aggregation:** LACP (`EtherChannel` / `Eth-Trunk`) between core switches.
- **Alternative WAN / Dual-ISP connectivity:** Planned in Phase 6 (`ISP-1` + `ISP-2`).
- **Dynamic routing convergence:** OSPF fast convergence and BGP failover.

---

## 8. Implementation Platform & Limitations Note

**Cisco Packet Tracer** (running natively on Windows) is used for the initial network simulation and protocol validation, alongside **Wireshark** for packet inspection and **Draw.io** for architectural diagrams.

Where Packet Tracer device images lack advanced carrier/enterprise features (such as full zone-based stateful `nftables`/NGFW policies, multi-band DSCP EF hardware queuing, or full VRRP/BGP policy knobs), those behaviors are documented cleanly alongside their **Huawei VRP** (`NE40E` / `AR` / `CE6800`) CLI equivalents in [huawei-vrp-equivalency.md](huawei-vrp-equivalency.md).

---

## 9. Expected Deliverables

1. Enterprise network topology (`diagrams/Enterprise-Logical-Topology.drawio` & `.pkt` file).
2. IP addressing and subnetting plan (`addressing/IP-Addressing-Plan.xlsx` & `.csv`).
3. Device inventory (`inventory/device-inventory.xlsx` & `.csv`).
4. Low-Level Design (LLD) and interface cabling matrix (Phase 2).
5. Switching, routing, security, and HA configurations (`configurations/`).
6. Network validation, packet captures, and troubleshooting report (`testing/`, `packet-captures/`, `reports/`).
