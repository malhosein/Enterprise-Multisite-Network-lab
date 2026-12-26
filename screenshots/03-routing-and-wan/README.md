# Routing and WAN

[← All screenshot evidence](https://malhosein.github.io/Enterprise-Multisite-Network-lab/screenshots/) · [Project overview](https://malhosein.github.io/Enterprise-Multisite-Network-lab/) · [Verification results](https://malhosein.github.io/Enterprise-Multisite-Network-lab/documentation/testing-and-verification.html)

8 original captures. Open a capture to view its original image.

| Capture | What it shows |
|---|---|
| [Edge routing table](edge-routing-table.png) | Edge routing table |
| [Final branch1 routing table](final-branch1-routing-table.png) | BR1 learned HQ/BR2 routes and O*E2 default via HQ. |
| [Final branch2 routing table](final-branch2-routing-table.png) | BR2 learned HQ/BR1 routes and O*E2 default via HQ. |
| [Final hq routing table](final-hq-routing-table.png) | HQ connected VLANs, branch routes and static default. |
| [Final ospf neighbors](final-ospf-neighbors.png) | HQ OSPF peers 2.2.2.2 and 3.3.3.3 FULL. |
| [Ospf default route propagation](ospf-default-route-propagation.png) | Branch OSPF external default-route evidence. |
| [Ospf neighbor recovery](ospf-neighbor-recovery.png) | OSPF adjacency recovery evidence following link restoration. |
| [Ospf wan failover connectivity](ospf-wan-failover-connectivity.png) | HQ server ping during WAN failover test; ping alone does not identify the routed path. |
