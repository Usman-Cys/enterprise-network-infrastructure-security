# Enterprise Multi-Site Network Infrastructure & Security Architecture

A vendor-neutral, five-site enterprise network architecture designed across Pakistan (**Islamabad HQ**, **Lahore DR**, **Karachi**, **Peshawar**, and **Rawalpindi**), structured for lightweight simulation and protocol validation in **Cisco Packet Tracer**, packet inspection in **Wireshark**, architectural modeling in **Draw.io**, and cross-platform CLI portability to **Huawei VRP** (`NE40E` / `AR` / `CE6800`).

---

## 1. Executive Summary

Modern multi-site enterprises require deterministic IP routing, strict departmental isolation, high availability at the core and WAN edge, and clean route summarization for future growth. This repository documents the complete architectural blueprint, VLSM addressing plan, device register, logical topology, and multi-vendor CLI translation for a five-site enterprise WAN/LAN environment.

### Key Engineering Goals
- **Scalable Multi-Site WAN:** Hub-and-spoke topology centered on Islamabad HQ with dedicated point-to-point `/30` WAN transit links to Disaster Recovery (Lahore) and three regional branches.
- **Summarizable IPv4 Hierarchy:** Contiguous `/20` site allocations carved out of `10.40.0.0/16` (4,094 usable addresses and 16 `/24` subnets per site) for clean OSPF summarization.
- **Core & Gateway Redundancy:** Dual Layer-3 multilayer core switches (`HQ-CORE1` / `HQ-CORE2`) at HQ using LACP link aggregation and FHRP (HSRP/VRRP) virtual gateways.
- **Defense-in-Depth Segmentation:** Consistent departmental VLANs (`10`–`80`, `999`) paired with ACL/zone-based policies isolating HR, Finance, Guest Wi-Fi, Servers, and Network Management.
- **Dual-ISP Traffic Engineering (Target Design):** Planned active/backup eBGP edge using Local Preference (`200` vs `100`) for outbound control and AS-Path prepending (`65100 65100`) for inbound preference.

---

## 2. Logical Architecture Overview

> Interactive source diagram: [diagrams/Enterprise-Logical-Topology.drawio](diagrams/Enterprise-Logical-Topology.drawio)

```text
                    [Internet / External ISPs (Planned Phase 6)]
                   ISP-1 (172.20.0.16/30)    ISP-2 (172.20.0.20/30)
                   Doc: 198.51.100.0/30      Doc: 203.0.113.0/30
                                  \          /
                                   \        /  (eBGP / NAT / Edge Security Zone)
                              [HQ-R1 (Cisco 2911)]
                       Islamabad HQ Hub — Lo0: 10.40.240.1/32
                       /        |          |          |        \
    172.20.0.0/30     /    (LAN Core)      |          |         \  172.20.0.12/30
                     /      /      \       |          |          \
            [DR-R1]        /        \   172.20.0.4/30 | 172.20.0.8/30  [RWP-R1]
         Lahore DR    [HQ-CORE1]===[HQ-CORE2]   [KHI-R1]   [PEW-R1]   Rawalpindi
       (10.40.16/20)    (LACP + HSRP/VRRP)      Karachi    Peshawar   (10.40.64/20)
           |             /            \        (10.40.32/20)(10.40.48/20)  |
       [DR-SW1]   [HQ-ACCESS1]   [HQ-SERVER-SW]   |          |        [RWP-SW1]
           |          |                |       [KHI-SW1]  [PEW-SW1]       |
       [DR-SRV1]  [VLANs 10-80]   [HQ-SRV1]       |          |        [RWP-PC1]
                                              [KHI-PC1]  [PEW-PC1]
```

### Layer Responsibilities
| Layer | Devices | Primary Function |
| --- | --- | --- |
| **WAN & Internet Edge** | `HQ-R1`, `DR-R1`, `KHI-R1`, `PEW-R1`, `RWP-R1`, `ISP-1`, `ISP-2` | Point-to-point `/30` WAN termination, OSPF routing, NAT, edge ACLs, IPsec VPN design, planned dual-ISP eBGP |
| **Core Switching (HQ)** | `HQ-CORE1`, `HQ-CORE2` (`Cisco 3560`) | Wire-speed inter-VLAN routing (SVIs), LACP inter-switch link, FHRP (`.1` VIP) gateway redundancy |
| **Access Switching** | `HQ-ACCESS1`, `HQ-SERVER-SW`, `DR-SW1`, `KHI-SW1`, `PEW-SW1`, `RWP-SW1` (`Cisco 2960`) | Layer-2 VLAN port segmentation, 802.1Q trunking, fault isolation between user ports and server farm |
| **Servers & Endpoints** | `HQ-SRV1`, `DR-SRV1`, representative `PC-PT` hosts | Centralized DNS/DHCP/App hosting at HQ, DR replication target in Lahore, departmental validation clients |

---

## 3. Hierarchical IPv4 Addressing Plan

Full subnet tables are maintained in [addressing/IP-Addressing-Plan.xlsx](addressing/IP-Addressing-Plan.xlsx) and [addressing/IP-Addressing-Plan.csv](addressing/IP-Addressing-Plan.csv).

### Site Allocations (`10.40.0.0/16` Supernet)
| Location | Role | Allocated Block | Subnet Range | WAN Link to HQ (`HQ-R1`) |
| --- | --- | --- | --- | --- |
| **Islamabad** | Headquarters (HQ) | `10.40.0.0/20` | `10.40.0.0` – `10.40.15.255` | Hub |
| **Lahore** | Disaster Recovery (DR) | `10.40.16.0/20` | `10.40.16.0` – `10.40.31.255` | `172.20.0.0/30` |
| **Karachi** | Branch Office 1 | `10.40.32.0/20` | `10.40.32.0` – `10.40.47.255` | `172.20.0.4/30` |
| **Peshawar** | Branch Office 2 | `10.40.48.0/20` | `10.40.48.0` – `10.40.63.255` | `172.20.0.8/30` |
| **Rawalpindi** | Branch Office 3 | `10.40.64.0/20` | `10.40.64.0` – `10.40.79.255` | `172.20.0.12/30` |
| **All Sites** | Infrastructure Loopbacks | `10.40.240.0/24` | `10.40.240.1/32` – `.7/32` | OSPF / BGP Router-IDs |

### Simulated & Documentation ISP Transit Links
| Link | Internal Simulated Subnet | Documentation Public Example (RFC 5737) | Role |
| --- | --- | --- | --- |
| **HQ – ISP 1** | `172.20.0.16/30` | `198.51.100.0/30` | Primary Internet transit (eBGP LP `200`) |
| **HQ – ISP 2** | `172.20.0.20/30` | `203.0.113.0/30` | Backup Internet transit (eBGP LP `100` + AS-Prepend) |

### Host Offset Convention (Every `/24` VLAN Subnet)
| Host Offset | Assignment |
| --- | --- |
| `.1` | Virtual default gateway VIP (HSRP / VRRP) |
| `.2` | `HQ-CORE1` physical SVI (FHRP Active, priority `110`, preempt) |
| `.3` | `HQ-CORE2` physical SVI (FHRP Standby, priority `100`) |
| `.10` – `.49` | Static infrastructure (servers, printers, access points) |
| `.50` – `.254` | Dynamic client workstations & DHCP pools |

---

## 4. VLAN Segmentation & Security Policy

Every site mirrors the same VLAN ID and 3rd-octet offset pattern for operational consistency:

| VLAN ID | Department / Role | 3rd-Octet Offset | HQ Example (`10.40.0.0/20`) | Security & QoS Policy |
| --- | --- | --- | --- | --- |
| **10** | Management | `+0` | `10.40.0.0/24` | Executive & business management endpoints |
| **20** | HR | `+1` | `10.40.1.0/24` | ACL-isolated from Finance (`VLAN 30`) |
| **30** | Finance | `+2` | `10.40.2.0/24` | ACL-isolated from HR (`VLAN 20`) |
| **40** | IT | `+3` | `10.40.3.0/24` | Authorized admin source for `VLAN 80` management |
| **50** | Servers | `+4` | `10.40.4.0/24` | Application, DNS, DHCP, and Lahore DR server farm |
| **60** | Voice | `+5` | `10.40.5.0/24` | VoIP phones & signaling (DSCP `EF` priority queuing design) |
| **70** | Guest Wi-Fi | `+6` | `10.40.6.0/24` | Blocked from all internal RFC1918 subnets; Internet egress only |
| **80** | Network Management | `+7` | `10.40.7.0/24` | Switch/router SSH & management plane (IT `VLAN 40` only) |
| **999** | Unused / Native VLAN | — | No IP | Blackholed unused access ports & non-default 802.1Q native trunk hygiene |

---

## 5. Multi-Vendor CLI Portability (Cisco IOS & Huawei VRP)

Although the lab environment uses Cisco Packet Tracer (`2911` / `3560` / `2960`) for lightweight simulation on Windows, the architecture is vendor-neutral. All core routing, switching, redundancy, security, and QoS constructs are mapped directly to **Huawei VRP (`NE40E` / `AR` / `CE6800`)** commands in [documentation/huawei-vrp-equivalency.md](documentation/huawei-vrp-equivalency.md), covering:
- **OSPF Area 0** (`network` wildcard masks and Router-IDs)
- **eBGP Policies** (`route-policy` Local Preference and `apply as-path ... additive`)
- **Gateway Redundancy** (`HSRP` <-> `VRRP` on `Vlanif`)
- **Link Aggregation** (`EtherChannel` <-> `Eth-Trunk` LACP-static)
- **VoIP QoS** (`DSCP EF` traffic classifier & priority queue behavior)
- **Inter-VLAN ACLs & Verification Commands** (`show` <-> `display`)

---

## 6. Device Inventory & Tooling

The full 23-device register (21 core/branch/server/endpoint devices + 2 planned Phase 6 ISP routers) is tracked in [inventory/device-inventory.xlsx](inventory/device-inventory.xlsx) and [inventory/device-inventory.csv](inventory/device-inventory.csv).

| Category | Model | Quantity | Notes |
| --- | --- | --- | --- |
| **Enterprise WAN Routers** | Cisco 2911 | 5 | `HQ-R1`, `DR-R1`, `KHI-R1`, `PEW-R1`, `RWP-R1` |
| **ISP Routers (Planned)** | Cisco 2911 | 2 | `ISP-1`, `ISP-2` (dual-ISP eBGP & failover phase) |
| **Core Multilayer Switches** | Cisco 3560-24PS | 2 | `HQ-CORE1`, `HQ-CORE2` (HQ L3 core + FHRP) |
| **Access Switches** | Cisco 2960-24TT | 6 | 2 at HQ (User + Server) + 1 per remote site |
| **Servers** | Server-PT | 2 | `HQ-SRV1` (App/DNS/DHCP), `DR-SRV1` (DR App/DB) |
| **Representative Endpoints** | PC-PT | 6 | 3 at HQ (`VLAN 20/30/40`) + 1 per branch |

### Toolchain & Simulator Scope
- **Simulation:** Cisco Packet Tracer (Windows 64-bit)
- **Packet Analysis:** Wireshark + Npcap
- **Diagrams:** Draw.io / diagrams.net
- **Version Control:** Git + GitHub
- *Note:* Packet Tracer is a protocol simulator rather than a full carrier-grade hardware emulator; advanced NGFW zone policies, hardware QoS queues, and carrier VRP features are documented alongside their vendor equivalents rather than overstated as production hardware deployments.

---

## 7. Repository Structure

```text
enterprise-network-infrastructure-security/
├── README.md
├── .gitattributes
├── .gitignore
├── documentation/
│   ├── HLD.md                        # High-Level Design (v1.0)
│   └── huawei-vrp-equivalency.md     # Cisco IOS / FRR <-> Huawei VRP CLI Matrix
├── diagrams/
│   └── Enterprise-Logical-Topology.drawio
├── addressing/
│   ├── IP-Addressing-Plan.xlsx       # Styled multi-sheet VLSM / WAN / Loopback workbook
│   └── IP-Addressing-Plan.csv        # Git-friendly CSV export
├── inventory/
│   ├── device-inventory.xlsx         # Full device register
│   └── device-inventory.csv          # Git-friendly CSV export
├── configurations/
│   ├── routers/                      # Exported router configs (upcoming phases)
│   ├── switches/                     # Exported switch configs (upcoming phases)
│   └── firewalls/                    # ACL / security policy configs (upcoming phases)
├── testing/                          # Connectivity & failover test evidence
├── screenshots/                      # Topology & CLI verification captures
├── packet-captures/                  # Wireshark .pcapng traces
└── reports/                          # Validation & troubleshooting reports
```

---

## 8. Documentation Index & Current Status

- **Current Baseline:** Phase 1 architecture, HLD, logical topology diagram, VLSM addressing plan, device inventory, and Huawei VRP CLI equivalency matrix are complete.
- **Primary Documents:**
  - [High-Level Design (HLD.md)](documentation/HLD.md)
  - [Huawei VRP CLI Equivalency Matrix](documentation/huawei-vrp-equivalency.md)
  - [IP Addressing Plan (.xlsx)](addressing/IP-Addressing-Plan.xlsx) | [(.csv)](addressing/IP-Addressing-Plan.csv)
  - [Device Inventory (.xlsx)](inventory/device-inventory.xlsx) | [(.csv)](inventory/device-inventory.csv)
  - [Logical Topology Diagram (.drawio)](diagrams/Enterprise-Logical-Topology.drawio)
