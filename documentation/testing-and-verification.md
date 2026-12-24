# Testing & Verification

[Return to project overview](../README.md)

The following results were recorded during implementation and final verification. They reflect specific simulator tests, not continuous availability or a production SLA.

| ID | Scenario | Method / target | Expected | Observed |
|---|---|---|---|---|
| V01 | Departmental gateway and DHCP | Client DHCP renewal and connectivity tests | Valid departmental address | Pass |
| V02 | Centralized services | Internal browser to hq-server.local | Internal HTTP page | Pass |
| V03 | HQ OSPF peers | HQ show ip ospf neighbor | BR1 and BR2 FULL | Pass |
| V04 | Branch route learning | HQ / BR1 / BR2 show ip route | HQ and branch networks learned | Pass |
| V05 | Default propagation | BR1 and BR2 show ip route | O*E2 via HQ | Pass |
| V06 | WAN resiliency | BR2 direct HQ link shutdown, alternative branch path | HQ reachable through BR1 | Pass after routing convergence |
| V07 | WAN recovery | BR2 Gi0/1 status and OSPF neighbors | Up/up and FULL | Pass |
| V08 | LACP aggregation | SW2 and SW3 show etherchannel summary | Po1(SU), both Fa0/21 and Fa0/22 (P) | Pass |
| V09 | STP baseline | SW1 / SW3 show spanning-tree vlan 99 | SW1 root, SW3 Po1 forwarding, alternate direct path | Pass |
| V10 | Switching failover | Shut SW3 Po1; ping SW1 192.168.99.11 | Backup path forwards | Pass, 5/5 after convergence |
| V11 | Switching restoration | Re-enable Po1; verify STP and management ping | Po1 active; alternate blocked | Pass, 5/5 after convergence |
| V12 | HQ outbound PAT | Departmental clients → 203.0.113.1; inspect translations | Successful ICMP and translated private sources | Pass |
| V13 | Branch outbound PAT | BR1 and BR2 clients → 203.0.113.1 | Successful ICMP and PAT entries for .110.10/.120.10 | Pass |
| V14 | DMZ gateway | DMZ-WEB1 → 192.168.70.1 | Reachable | Pass, 4/4 |
| V15 | Public HTTP and HTTPS | External client to 203.0.113.2 on TCP 80/443 | Portal reachable via static PAT | Pass |
| V16 | DMZ isolation | DMZ-WEB1 → 192.168.60.10 | Denied | Pass, 0/4 after DMZ ACL |
| V17 | Internet ingress filtering | External client → 203.0.113.2 ICMP echo | Denied | Pass, 0/4 |
| V18 | Outbound return traffic | Internal client → 198.51.100.10 | ICMP replies permitted | Pass, 4/4 |
| V19 | Sales restriction | Sales client → 192.168.99.11 | Denied | Pass, 0/4 |
| V20 | Finance restriction | Finance → Sales network | Denied | Pass |
| V21 | Corporate wireless DHCP | CORP-LAPTOP1 Wireless0 | Address in VLAN 80 | Pass, 192.168.80.11 observed |
| V22 | Corporate wireless routing | Corporate laptop → 192.168.80.1, 192.168.110.10 and 198.51.100.10 | Reachable | Pass, 4/4 per listed destination |
| V23 | Guest DHCP | Guest ipconfig /release and /renew | Address in VLAN 90 and gateway .1 | Pass, 192.168.90.10 observed |
| V24 | Guest gateway | Guest → 192.168.90.1 | Reachable | Pass, 4/4 |
| V25 | Guest → internal HQ server | Guest → 192.168.60.10 | Denied | Pass, 0/4 |
| V26 | Guest → corporate wireless | Guest → 192.168.80.11 | Denied | Pass, 0/4 |
| V27 | Guest → branch LAN | Guest → 192.168.110.10 | Denied | Pass, 0/4 |
| V28 | Guest → simulated external client | Guest → 198.51.100.10 | Reachable via PAT | Pass, 4/4 |
| V29 | Guest DNS resolution | Guest DHCP information and policy | External name resolution available | Not established; internal DNS blocked |
| V30 | HQ switch secure management | SSH access verification during initial build | SSH remote management | Pass (initial phase) |

## Evidence map

These links connect the documented test scenarios to representative original captures. Earlier implementation captures remain clearly labeled.

| Tests | Supporting captures |
|---|---|
| V01–V02: DHCP, DNS, services | [Finance dhcp renewal](../screenshots/05-network-services/finance-dhcp-renewal.png) · [Sales dhcp failure and recovery](../screenshots/09-testing/sales-dhcp-failure-and-recovery.png) · [Centralized dns resolution verification](../screenshots/05-network-services/centralized-dns-resolution-verification.png) · [Internal web service dns verification](../screenshots/05-network-services/internal-web-service-dns-verification.webp) |
| V03–V05: routing and default route | [Final ospf neighbors](../screenshots/03-routing-and-wan/final-ospf-neighbors.png) · [Final hq routing table](../screenshots/03-routing-and-wan/final-hq-routing-table.png) · [Final branch1 routing table](../screenshots/03-routing-and-wan/final-branch1-routing-table.png) · [Final branch2 routing table](../screenshots/03-routing-and-wan/final-branch2-routing-table.png) |
| V06–V07: WAN failover/recovery | [Ospf wan failover connectivity](../screenshots/03-routing-and-wan/ospf-wan-failover-connectivity.png) · [Ospf neighbor recovery](../screenshots/03-routing-and-wan/ospf-neighbor-recovery.png) |
| V08–V11: LACP and STP | [Final sw2 etherchannel](../screenshots/04-switching-and-redundancy/final-sw2-etherchannel.png) · [Final sw3 etherchannel](../screenshots/04-switching-and-redundancy/final-sw3-etherchannel.png) · [Etherchannel member failure](../screenshots/04-switching-and-redundancy/etherchannel-member-failure.png) · [Etherchannel link recovery](../screenshots/04-switching-and-redundancy/etherchannel-link-recovery.png) · [Management failover success](../screenshots/04-switching-and-redundancy/management-failover-success.png) · [Management failover recovery](../screenshots/04-switching-and-redundancy/management-failover-recovery.png) |
| V12–V13: outbound NAT | [It hr pat verification](../screenshots/07-nat-and-dmz/it-hr-pat-verification.png) · [Finance pat verification](../screenshots/07-nat-and-dmz/finance-pat-verification.png) · [Branch1 pat verification](../screenshots/07-nat-and-dmz/branch1-pat-verification.png) · [Branch2 pat verification](../screenshots/07-nat-and-dmz/branch2-pat-verification.png) · [Final nat statistics](../screenshots/07-nat-and-dmz/final-nat-statistics.png) |
| V14–V18: DMZ and inbound filtering | [Dmz gateway connectivity](../screenshots/07-nat-and-dmz/dmz-gateway-connectivity.png) · [Public http portal](../screenshots/07-nat-and-dmz/public-http-portal.webp) · [Public https portal](../screenshots/07-nat-and-dmz/public-https-portal.webp) · [Dmz before acl](../screenshots/07-nat-and-dmz/dmz-before-acl.png) · [Dmz after acl isolation](../screenshots/07-nat-and-dmz/dmz-after-acl-isolation.png) · [Inbound icmp blocked](../screenshots/07-nat-and-dmz/inbound-icmp-blocked.png) · [Internal pat after edge acl](../screenshots/07-nat-and-dmz/internal-pat-after-edge-acl.png) |
| V19–V20: department policies | [Sales acl retest](../screenshots/06-security-and-acls/sales-acl-retest.png) · [Finance to sales denied](../screenshots/06-security-and-acls/finance-to-sales-denied.png) · [Final hq security acls](../screenshots/06-security-and-acls/final-hq-security-acls.png) · [Final hq acl assignment](../screenshots/06-security-and-acls/final-hq-acl-assignment.png) · [Sales to finance intervlan ping](../screenshots/02-hq-and-branches/sales-to-finance-intervlan-ping.png) |
| V21–V22: corporate Wi-Fi | [Corporate dhcp](../screenshots/08-wireless/corporate-dhcp.webp) · [Corporate gateway ping](../screenshots/08-wireless/corporate-gateway-ping.png) · [Corporate branch connectivity](../screenshots/08-wireless/corporate-branch-connectivity.png) · [Corporate internet connectivity](../screenshots/08-wireless/corporate-internet-connectivity.png) |
| V23–V28: guest Wi-Fi | [Guest dhcp release renew](../screenshots/08-wireless/guest-dhcp-release-renew.png) · [Guest gateway ping](../screenshots/08-wireless/guest-gateway-ping.png) · [Guest internal server isolation](../screenshots/08-wireless/guest-internal-server-isolation.png) · [Guest corporate wifi isolation](../screenshots/08-wireless/guest-corporate-wifi-isolation.png) · [Guest branch isolation](../screenshots/08-wireless/guest-branch-isolation.png) · [Guest internet access](../screenshots/08-wireless/guest-internet-access.png) · [Guest pat verification](../screenshots/08-wireless/guest-pat-verification.png) |
| V29: DNS limitation | [Guest dhcp release renew](../screenshots/08-wireless/guest-dhcp-release-renew.png) · [Guest dhcp pool](../screenshots/08-wireless/guest-dhcp-pool.png) |
| V30: SSH (initial phase) | [Ssh remote management verification](../screenshots/06-security-and-acls/ssh-remote-management-verification.webp) |

See the [full screenshot index](../screenshots/README.md) for all captures. The failover ping demonstrates connectivity, not the exact next hop. The guest DHCP pool and client captures reflect distinct observations; public DNS resolution remains unverified.

## Selected original screenshot evidence

### Public web portal
![Public web portal on INTERNET-PC1](../screenshots/07-nat-and-dmz/public-http-portal.webp)

### Corporate wireless IP configuration
![Corporate wireless IPv4 configuration](../screenshots/08-wireless/corporate-dhcp.webp)

### Guest security: blocked branch access
![Guest branch access denied](../screenshots/08-wireless/guest-branch-isolation.png)

### Guest security: permitted external access
![Guest external access allowed](../screenshots/08-wireless/guest-internet-access.png)

## Representative CLI verification commands

These are operational checks, not full configuration files.

| Area | Commands |
|---|---|
| VLAN and trunks | show vlan brief; show interfaces trunk |
| LACP | show etherchannel summary |
| STP | show spanning-tree vlan 40; show spanning-tree vlan 99 |
| Routing | show ip interface brief; show ip route; show ip ospf neighbor |
| NAT | show ip nat translations; show ip nat statistics |
| Security | show access-lists; show ip interface |
| Client diagnostics | ipconfig /all; ipconfig /renew; ping |

## Selected final observations

- HQ OSPF neighbors: 2.2.2.2 and 3.3.3.3, FULL.
- BR1 / BR2 received O*E2 0.0.0.0/0 via their direct HQ peer.
- Both LACP member ports bundled on SW2 and SW3.
- Management connectivity after EtherChannel restoration: 5/5.
- Guest deny counter for the 192.168.0.0/16 destination range: 12 matches after three negative ping tests.
- Guest PAT translation: inside local 192.168.90.10 → inside global 203.0.113.2, outside 198.51.100.10.
- Static web translations: TCP 80 and 443 mapped to the DMZ server.

The screenshots in this repository are selected original captures. Other results are documented from observed command outputs in the lab session; not every row has a separate image.
