# Huawei VRP CLI Equivalency Matrix

This reference translates the vendor-neutral enterprise design features implemented in **Cisco Packet Tracer (IOS)** and **Linux/FRR** into native **Huawei VRP (`NE40E` / `AR` / `CE6800`)** commands for eNSP lab verification and Datacom/IP engineering interviews.

| Feature | Cisco IOS (Packet Tracer) | FRR / Linux Equivalent | Native Huawei VRP CLI Equivalent (`NE40E` / `AR` / `CE6800`) |
| --- | --- | --- | --- |
| **OSPF Backbone (Area 0)** | `router ospf 1` -> `router-id 10.40.240.1` -> `network 172.20.0.0 0.0.0.3 area 0` | `router ospf` -> `network 172.20.0.0/30 area 0` | `ospf 1 router-id 10.40.240.1` -> `area 0` -> `network 172.20.0.0 0.0.0.3` |
| **eBGP Local Preference (Outbound)** | `route-map ISP1-IN permit 10` -> `set local-preference 200` | `route-map ISP1-IN permit 10` -> `set local-preference 200` | `route-policy ISP1-IN permit node 10` -> `apply local-preference 200` |
| **eBGP AS-Path Prepend (Inbound)** | `route-map ISP2-OUT permit 10` -> `set as-path prepend 65100 65100` | `route-map ISP2-OUT permit 10` -> `set as-path prepend 65100 65100` | `route-policy ISP2-OUT permit node 10` -> `apply as-path 65100 65100 additive` |
| **Gateway Redundancy (FHRP)** | `interface Vlan10` -> `standby 10 ip 10.40.0.1` -> `standby 10 priority 110` -> `standby 10 preempt` | `vrrp 10 ip 10.40.0.1` -> `vrrp 10 priority 110` | `interface Vlanif10` -> `vrrp vrid 10 virtual-ip 10.40.0.1` -> `vrrp vrid 10 priority 110` |
| **LACP Link Aggregation** | `interface range g0/1 - 2` -> `channel-group 1 mode active` | `ip link add bond0 type bond mode 802.3ad` | `interface Eth-Trunk 1` -> `mode lacp-static` -> `trunkport GigabitEthernet 0/0/1 to 0/0/2` |
| **QoS VoIP EF Priority Queue** | `class-map match-any VOIP` -> `match ip dscp ef` -> `policy-map WAN-QOS` -> `priority percent 30` | `tc filter ... match ip tos 0xb8 0xfc flowid 1:1` | `traffic classifier VOIP` -> `if-match dscp ef` -> `traffic behavior EF` -> `queue ef bandwidth pct 30` |
| **VLAN & Trunking** | `vlan 10` -> `name MANAGEMENT` / `switchport mode trunk` -> `switchport trunk allowed vlan 10,20,30,40,50,60,70,80` | Linux VLAN subinterfaces (`eth4.10`, etc.) | `vlan batch 10 20 30 40 50 60 70 80` / `port link-type trunk` -> `port trunk allow-pass vlan 10 20 30 40 50 60 70 80` |
| **Inter-VLAN Isolation (ACL)** | `ip access-list extended HR-NO-FIN` -> `deny ip 10.40.1.0 0.0.0.255 10.40.2.0 0.0.0.255` | `nft add rule ... ip saddr 10.40.1.0/24 ip daddr 10.40.2.0/24 drop` | `acl number 3001` -> `rule 5 deny ip source 10.40.1.0 0.0.0.255 destination 10.40.2.0 0.0.0.255` |

---

## Verification Command Quick-Reference

| Check | Cisco IOS (Packet Tracer) | Huawei VRP |
| --- | --- | --- |
| **VLAN Database** | `show vlan brief` | `display vlan` |
| **Trunk Links** | `show interfaces trunk` | `display port vlan` |
| **Interface IPs** | `show ip interface brief` | `display ip interface brief` |
| **Routing Table** | `show ip route` | `display ip routing-table` |
| **OSPF Neighbors** | `show ip ospf neighbor` | `display ospf peer brief` |
| **BGP Summary** | `show ip bgp summary` | `display bgp peer` |
| **Spanning Tree** | `show spanning-tree` | `display stp brief` |
| **FHRP (HSRP / VRRP)** | `show standby brief` | `display vrrp brief` |
