# Network Architecture

[Return to project overview](../README.md)

## Design objective

Support the business requirements of a headquarters and two remote offices through a centralized service model, Layer 2 and Layer 3 path redundancy, department/guest segmentation and a controlled internet edge.

![High-resolution logical topology redraw](../diagrams/network-topology.png)

*Logical redraw of the implemented network, with the original device relationships and VLAN/WAN labels preserved. See the [actual final Packet Tracer screenshot](../screenshots/01-network-topology/final-network-topology.png).*

## Logical architecture

```mermaid
flowchart LR
    BR1["Branch 1 • LAN 110"] --- HQ["HQ Router • OSPF"]
    BR2["Branch 2 • LAN 120"] --- HQ
    BR1 --- BR2
    HQ ---|"802.1Q"| SW1["SW1 • HQ"]
    SW1 --- SW2["SW2 • Finance"]
    SW1 --- SW3["SW3 • Sales"]
    SW2 ===|"LACP Po1"| SW3
    SW1 --- IT["IT / HR"]
    SW1 --- SRV["HQ-SRV1 • VLAN 60"]
    SW1 --- CORP["Corporate • VLAN 80"]
    SW1 --- GUEST["Guest • VLAN 90"]
    SW1 ---|"VLAN 100"| EDGE["EDGE-R1 • PAT / ACL"]
    EDGE --- DMZ["DMZ-SW1 / DMZ-WEB1"]
    EDGE --- ISP["ISP-R1"]
    ISP --- WEB["Simulated internet client"]
```

## Device inventory

| Role | Devices |
|---|---|
| Routing | Router1 (HQ; CLI hostname Router), BR1-R1, BR2-R1, EDGE-R1, ISP-R1; Cisco 2911 |
| Switching | SW1, SW2, SW3, BR1-SW1, BR2-SW1, DMZ-SW1; Cisco 2960 |
| Wireless | CORP-AP1, GUEST-AP1; two laptops |
| Shared services | HQ-SRV1; DMZ-WEB1 |
| Clients | Two clients per HQ department; one per branch; one simulated internet client |

## Addressing reference

See [IP Addressing & VLANs](ip-addressing-and-vlans.md) for the full subnet, gateway and routed interface tables.

## HQ physical and Layer 2 interfaces

| SW1 port | Connected device / purpose | Mode |
|---|---|---|
| Fa0/1, Fa0/3 | HR workstations | Access 20 |
| Fa0/2, Fa0/4 | IT workstations | Access 10 |
| Fa0/5 | HQ-SRV1 | Access 60 |
| Fa0/6 | CORP-AP1 | Access 80 |
| Fa0/7 | GUEST-AP1 | Access 90 |
| Fa0/23 | EDGE-R1 Gi0/0 | Access 100 |
| Fa0/24 | SW3 Gi0/1 | Trunk |
| Gi0/1 | HQ Gi0/0 | Trunk |
| Gi0/2 | SW2 Gi0/1 | Trunk |

SW2 and SW3 use Fa0/1–2 for their respective departments (Finance VLAN 30; Sales VLAN 40). Their Fa0/21 and Fa0/22 form Layer 2 LACP Po1. The final allowed VLAN list on Po1 and the SW1–SW3 trunk includes 1,10,20,30,40,99.

Observed final spanning-tree state for VLAN 99: SW1 root; SW3 Po1 root forwarding (cost 16); SW3 Gi0/1 alternate blocking. When Po1 was shut, Gi0/1 became root forwarding (cost 19). Management reachability returned after convergence, and Po1 was restored and verified.

## Routing design

- OSPFv2 process 1 in area 0 runs on HQ, BR1 and BR2. Router IDs are 1.1.1.1, 2.2.2.2 and 3.3.3.3, respectively.
- HQ learns branch LANs dynamically. Both branches learn the internal HQ networks and a default external type 2 route (O*E2).
- Corporate Wi-Fi is advertised as a passive OSPF interface. Guest VLAN 90 is locally connected and was not specifically advertised into OSPF; this is not itself a security boundary.
- HQ default next hop: 192.168.100.2.
- EDGE return route: 192.168.0.0/16 via 192.168.100.1. The directly connected DMZ /24 is more specific.
- EDGE default next hop: 203.0.113.1.

**Outbound flow:** client → local gateway → HQ (if remote) → edge PAT → ISP → external client.

**Inbound published service:** external client → ISP → 203.0.113.2:80/443 → ingress ACL and static port translation → DMZ-WEB1.

## Services

HQ-SRV1 (192.168.60.10/24) centrally supplies DHCP for HQ departments and wireless clients, internal DNS and web services. HQ client subinterfaces relay DHCP requests to it. The internal A record maps hq-server.local to the server IP. The DMZ web service is hosted separately.

The two APs use distinct SSIDs and WPA2-PSK/AES, with each attached to its own access VLAN. No wireless key or administrative credential is published.

## Supporting evidence

- [Final sw2 etherchannel](../screenshots/04-switching-and-redundancy/final-sw2-etherchannel.png) and [Final sw3 etherchannel](../screenshots/04-switching-and-redundancy/final-sw3-etherchannel.png).
- [Final stp root bridge](../screenshots/04-switching-and-redundancy/final-stp-root-bridge.png) and [Final stp redundant path](../screenshots/04-switching-and-redundancy/final-stp-redundant-path.png); [Management stp redundancy](../screenshots/04-switching-and-redundancy/management-stp-redundancy.png).
- [Final ospf neighbors](../screenshots/03-routing-and-wan/final-ospf-neighbors.png); [Final hq routing table](../screenshots/03-routing-and-wan/final-hq-routing-table.png).
- [All screenshot evidence](../screenshots/README.md).
