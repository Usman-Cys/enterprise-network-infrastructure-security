# Enterprise Multi-Site Network Infrastructure & Security Architecture

An enterprise-grade, five-site network architecture designed across Pakistan (**Islamabad HQ**, **Lahore DR**, **Karachi**, **Peshawar**, and **Rawalpindi**), tailored for lightweight validation in **Cisco Packet Tracer** on Windows with vendor-neutral design principles and **Huawei VRP CLI** equivalency mappings.

---

## Architecture Overview

- **Topology:** Hub-and-spoke multi-site WAN (Islamabad HQ hub + 4 remote sites) with dual-core switching (`HQ-CORE1` / `HQ-CORE2`) at HQ and planned dual-ISP edge redundancy.
- **Addressing Scheme:** Hierarchical `10.40.0.0/16` enterprise space divided into `/20` site allocations (`10.40.0.0/20` through `10.40.64.0/20`), `10.40.240.0/24` infrastructure loopbacks, and `172.20.0.0/30`–`172.20.0.20/30` point-to-point WAN transit links.
- **Segmentation:** Consistent departmental VLANs across all sites (`10` Management, `20` HR, `30` Finance, `40` IT, `50` Servers, `60` Voice, `70` Guest Wi-Fi, `80` Network Management, `999` Native/Unused).
- **Routing & Security:** OSPF internal dynamic routing, planned eBGP dual-ISP traffic engineering, ACL/zone-based segmentation, NAT, DHCP/DNS, and site-to-site VPN design.
- **Vendor Portability:** Implemented in Cisco Packet Tracer with documented **Huawei VRP (`NE40E` / `AR` / `CE6800`)** CLI equivalencies in [documentation/huawei-vrp-equivalency.md](documentation/huawei-vrp-equivalency.md).

---

## Repository Structure

```text
enterprise-network-infrastructure-security/
├── README.md
├── documentation/
│   ├── HLD.md                        # High-Level Design (v1.0)
│   └── huawei-vrp-equivalency.md     # Cisco IOS / FRR <-> Huawei VRP CLI Matrix
├── diagrams/
│   └── Enterprise-Logical-Topology.drawio
├── addressing/
│   ├── IP-Addressing-Plan.xlsx       # Full VLSM / VLAN / WAN addressing workbook
│   └── IP-Addressing-Plan.csv        # CSV export for version control
├── inventory/
│   ├── device-inventory.xlsx         # Hardware / simulated device register
│   └── device-inventory.csv          # CSV export for version control
├── configurations/
│   ├── routers/
│   ├── switches/
│   └── firewalls/
├── testing/
├── screenshots/
├── packet-captures/
└── reports/
```

---

## Execution Roadmap (7-Day Plan)

| Day | Phase | Key Deliverables | Status |
| --- | --- | --- | --- |
| **Day 1** | Environment & Architecture | Repo init, `HLD.md`, Packet Tracer & Wireshark setup | In Progress |
| **Day 2** | Network Design | Logical topology (`.drawio`), IP plan (`.xlsx`), device inventory, LLD | In Progress |
| **Day 3** | Switching Infrastructure | VLANs, access ports, trunks, inter-switch links | Planned |
| **Day 4** | Routing | Inter-VLAN routing, OSPF, WAN reachability | Planned |
| **Day 5** | Security & Services | ACLs, DHCP/DNS, NAT, departmental isolation | Planned |
| **Day 6** | Advanced Networking | Dual-ISP BGP, IPsec VPN, gateway redundancy (HSRP/VRRP), failover tests | Planned |
| **Day 7** | Validation & Portfolio | Verification evidence, Wireshark captures, final docs | Planned |
