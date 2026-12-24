# IP Addressing & VLANs

[Return to project overview](../README.md) · [Network architecture](network-architecture.md)

## HQ addressing plan

| VLAN | Purpose | Network | Gateway | Selected hosts |
|---:|---|---|---|---|
| 10 | IT | 192.168.10.0/24 | .1 | IT-PC1, IT-PC2 |
| 20 | HR | 192.168.20.0/24 | .1 | HR-PC1, HR-PC2 |
| 30 | Finance | 192.168.30.0/24 | .1 | FIN-PC1/2 |
| 40 | Sales | 192.168.40.0/24 | .1 | SALES-PC1/2 |
| 60 | Server Farm | 192.168.60.0/24 | .1 | HQ-SRV1 .10 |
| 80 | Corporate Wi-Fi | 192.168.80.0/24 | .1 | CORP-LAPTOP1 .11 (observed) |
| 90 | Guest Wi-Fi | 192.168.90.0/24 | .1 | GUEST-LAPTOP1 .10 (observed) |
| 99 | Management | 192.168.99.0/24 | .1 | SW1 .11, SW2 .12, SW3 .13 |
| 100 | Edge transit | 192.168.100.0/30 | HQ .1 | EDGE-R1 .2 |

## Routed interfaces

| Device | Interface | Address |
|---|---|---|
| HQ | Gi0/0.10/.20/.30/.40/.60/.80/.90/.99 | Corresponding VLAN gateway .1/24 |
| HQ | Gi0/0.100 | 192.168.100.1/30 |
| HQ | Gi0/1 | 10.0.12.1/30 |
| HQ | Gi0/2 | 10.0.13.1/30 |
| BR1-R1 | Gi0/0 | 192.168.110.1/24 |
| BR1-R1 | Gi0/1 | 10.0.12.2/30 |
| BR1-R1 | Gi0/2 | 10.0.23.1/30 |
| BR2-R1 | Gi0/0 | 192.168.120.1/24 |
| BR2-R1 | Gi0/1 | 10.0.13.2/30 |
| BR2-R1 | Gi0/2 | 10.0.23.2/30 |
| EDGE-R1 | Gi0/0 | 192.168.100.2/30 (NAT inside) |
| EDGE-R1 | Gi0/1 | 203.0.113.2/30 (NAT outside) |
| EDGE-R1 | Gi0/2 | 192.168.70.1/24 (DMZ, NAT inside) |
| ISP-R1 | Gi0/0 | 203.0.113.1/30 |
| ISP-R1 | Gi0/1 | 198.51.100.1/24 |

Branch clients use .110.10 and .120.10; DMZ-WEB1 uses 192.168.70.10; INTERNET-PC1 uses 198.51.100.10. The two ISP-facing documentation ranges are used only in simulation.

## WAN and external summary

| Segment | Subnet | Endpoints / Gateway |
|---|---|---|
| HQ–BR1 | 10.0.12.0/30 | HQ .1 / BR1 .2 |
| HQ–BR2 | 10.0.13.0/30 | HQ .1 / BR2 .2 |
| BR1–BR2 | 10.0.23.0/30 | BR1 .1 / BR2 .2 |
| Branch 1 LAN | 192.168.110.0/24 | 192.168.110.1 |
| Branch 2 LAN | 192.168.120.0/24 | 192.168.120.1 |
| DMZ | 192.168.70.0/24 | 192.168.70.1 |
| Edge–ISP | 203.0.113.0/30 | ISP .1 / EDGE .2 |
| External LAN | 198.51.100.0/24 | 198.51.100.1 |

All public-facing addresses are reserved documentation ranges used only in the simulator.
