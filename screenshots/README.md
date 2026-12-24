# Screenshot Evidence

[Return to project overview](../README.md) · [Verification matrix](../documentation/testing-and-verification.md)

This index covers **88 original Packet Tracer screenshots** in nine topic folders, including earlier diagnostic captures and final verification. The high-resolution [logical diagram](../diagrams/network-topology.png) is a separate technical redraw, not a simulator screenshot. No credentials are published in the selected screenshot set.

Expected denials, transient failures and earlier states are labeled as such. Operational CLI outputs establish specific facts at the time of capture, not continuous performance.

## 1. Final network topology

[Open folder](01-network-topology/)

| Capture | What it shows |
|---|---|
| [Final network topology](01-network-topology/final-network-topology.png) | Original final Packet Tracer logical workspace; diagram is separately redrawn. |

## 2. HQ and branch connectivity

[Open folder](02-hq-and-branches/)

| Capture | What it shows |
|---|---|
| [Branch2 isp reachability](02-hq-and-branches/branch2-isp-reachability.png) | Branch2 isp reachability |
| [Corporate to branch1 initial ping](02-hq-and-branches/corporate-to-branch1-initial-ping.png) | Initial corporate-to-Branch 1 ping: 3/4 replies before retest. |
| [Finance to hr intervlan ping](02-hq-and-branches/finance-to-hr-intervlan-ping.png) | Permitted Finance-to-HR inter-VLAN connectivity. |
| [Sales to finance intervlan ping](02-hq-and-branches/sales-to-finance-intervlan-ping.png) | Sales-to-Finance ping succeeds; ACL direction matters. |

## 3. Routing and WAN

[Open folder](03-routing-and-wan/)

| Capture | What it shows |
|---|---|
| [Edge routing table](03-routing-and-wan/edge-routing-table.png) | Edge routing table |
| [Final branch1 routing table](03-routing-and-wan/final-branch1-routing-table.png) | BR1 learned HQ/BR2 routes and O*E2 default via HQ. |
| [Final branch2 routing table](03-routing-and-wan/final-branch2-routing-table.png) | BR2 learned HQ/BR1 routes and O*E2 default via HQ. |
| [Final hq routing table](03-routing-and-wan/final-hq-routing-table.png) | HQ connected VLANs, branch routes and static default. |
| [Final ospf neighbors](03-routing-and-wan/final-ospf-neighbors.png) | HQ OSPF peers 2.2.2.2 and 3.3.3.3 FULL. |
| [Ospf default route propagation](03-routing-and-wan/ospf-default-route-propagation.png) | Branch OSPF external default-route evidence. |
| [Ospf neighbor recovery](03-routing-and-wan/ospf-neighbor-recovery.png) | OSPF adjacency recovery evidence following link restoration. |
| [Ospf wan failover connectivity](03-routing-and-wan/ospf-wan-failover-connectivity.png) | HQ server ping during WAN failover test; ping alone does not identify the routed path. |

## 4. Switching and redundancy

[Open folder](04-switching-and-redundancy/)

| Capture | What it shows |
|---|---|
| [Etherchannel link recovery](04-switching-and-redundancy/etherchannel-link-recovery.png) | Both LACP members bundled after restoration. |
| [Etherchannel member failure connectivity](04-switching-and-redundancy/etherchannel-member-failure-connectivity.png) | Endpoint connectivity during member-link test. |
| [Etherchannel member failure](04-switching-and-redundancy/etherchannel-member-failure.png) | Po1 remains in use with one member down and one bundled. |
| [Final etherchannel after link removal](04-switching-and-redundancy/final-etherchannel-after-link-removal.png) | Final SW3 Po1 LACP member status after cleanup. |
| [Final etherchannel peer verification](04-switching-and-redundancy/final-etherchannel-peer-verification.png) | SW2 LACP summary and interface status following recovery. |
| [Final stp redundant path](04-switching-and-redundancy/final-stp-redundant-path.png) | Final SW3 VLAN 40 root and alternate port roles. |
| [Final stp root bridge](04-switching-and-redundancy/final-stp-root-bridge.png) | SW1 root bridge for VLAN 40. |
| [Final sw2 etherchannel](04-switching-and-redundancy/final-sw2-etherchannel.png) | Final SW2 LACP summary; Po1(SU), both members bundled. |
| [Final sw3 etherchannel](04-switching-and-redundancy/final-sw3-etherchannel.png) | Final SW3 LACP summary; Po1(SU), both members bundled. |
| [Finance vlan30 etherchannel trunk verification](04-switching-and-redundancy/finance-vlan30-etherchannel-trunk-verification.png) | Finance VLAN trunk evidence during implementation. |
| [Initial stp failover after link failure](04-switching-and-redundancy/initial-stp-failover-after-link-failure.png) | Earlier STP link-failure state, before final topology. |
| [Initial stp failover connectivity test](04-switching-and-redundancy/initial-stp-failover-connectivity-test.png) | Earlier endpoint ping retest during STP convergence. |
| [Initial stp link recovery convergence](04-switching-and-redundancy/initial-stp-link-recovery-convergence.png) | Earlier link restoration and STP convergence. |
| [Initial stp root primary vlan10](04-switching-and-redundancy/initial-stp-root-primary-vlan10.png) | STP VLAN 10 root selection in initial implementation. |
| [Initial stp vlan10 blocking port](04-switching-and-redundancy/initial-stp-vlan10-blocking-port.png) | Initial STP VLAN 10 alternate port blocked; earlier topology. |
| [Management connectivity baseline](04-switching-and-redundancy/management-connectivity-baseline.png) | Management ping baseline, 5/5. |
| [Management failover recovery](04-switching-and-redundancy/management-failover-recovery.png) | Management connectivity following restored path. |
| [Management failover success](04-switching-and-redundancy/management-failover-success.png) | SW3 direct Gi0/1 root forwarding after Po1 shutdown; management ping 5/5 after convergence. |
| [Management stp convergence resolved](04-switching-and-redundancy/management-stp-convergence-resolved.png) | Management VLAN STP state following trunk correction and convergence. |
| [Management stp redundancy](04-switching-and-redundancy/management-stp-redundancy.png) | VLAN 99 final root/alternate path evidence. |
| [Sw3 trunk state before peer correction](04-switching-and-redundancy/sw3-trunk-state-before-peer-correction.png) | SW3 trunk state before peer correction; see SW1 mismatch capture for missing VLAN. |
| [Switching topology during recovery](04-switching-and-redundancy/switching-topology-during-recovery.webp) | Earlier topology during switching recovery, not final physical state. |
| [Trunk vlan mismatch before correction](04-switching-and-redundancy/trunk-vlan-mismatch-before-correction.png) | SW1 trunk allowed-list mismatch before correction. |

## 5. Network services

[Open folder](05-network-services/)

| Capture | What it shows |
|---|---|
| [Centralized dns resolution verification](05-network-services/centralized-dns-resolution-verification.png) | IT-PC2 resolves hq-server.local and pings the HQ server successfully. |
| [Corporate to server ping](05-network-services/corporate-to-server-ping.png) | Corporate to server ping |
| [Finance dhcp renewal](05-network-services/finance-dhcp-renewal.png) | Finance DHCP renewal succeeds after correction. |
| [Internal web service dns verification](05-network-services/internal-web-service-dns-verification.webp) | Internal web portal reached using the internal DNS name. |

## 6. Security and ACLs

[Open folder](06-security-and-acls/)

| Capture | What it shows |
|---|---|
| [Dmz acl match counters](06-security-and-acls/dmz-acl-match-counters.png) | ACL counters during DMZ isolation test. |
| [Dmz security acl](06-security-and-acls/dmz-security-acl.png) | Earlier DMZ ACL readback. |
| [Final dmz acl assignment](06-security-and-acls/final-dmz-acl-assignment.png) | DMZ_SECURITY applied inbound on EDGE Gi0/2. |
| [Final edge security acls](06-security-and-acls/final-edge-security-acls.png) | Final edge policy readback and match counters. |
| [Final hq acl assignment](06-security-and-acls/final-hq-acl-assignment.png) | HQ inbound ACL assignments on Gi0/0.30, .40 and .90. |
| [Final hq security acls](06-security-and-acls/final-hq-security-acls.png) | Final HQ Finance, Sales and Guest ACL readback with DHCP exceptions. |
| [Final internet acl assignment](06-security-and-acls/final-internet-acl-assignment.png) | INTERNET_IN applied inbound on EDGE Gi0/1. |
| [Final security acl verification](06-security-and-acls/final-security-acl-verification.png) | Edge access-list readback following security tests. |
| [Finance to sales denied](06-security-and-acls/finance-to-sales-denied.png) | Finance-to-Sales ping denied in policy test. |
| [Initial finance acl policy verification](06-security-and-acls/initial-finance-acl-policy-verification.png) | Initial Finance ACL with deny and permit counters, before DHCP exception. |
| [Initial sales acl policy verification](06-security-and-acls/initial-sales-acl-policy-verification.png) | Initial Sales ACL counters, before DHCP exception. |
| [Sales acl retest](06-security-and-acls/sales-acl-retest.png) | Sales management restriction retested after correction. |
| [Ssh remote management verification](06-security-and-acls/ssh-remote-management-verification.webp) | SSH login initially rejected, then successfully reaches SW1 privileged CLI. |

## 7. NAT and DMZ

[Open folder](07-nat-and-dmz/)

| Capture | What it shows |
|---|---|
| [Branch1 pat verification](07-nat-and-dmz/branch1-pat-verification.png) | Branch 1 client translation at the enterprise edge. |
| [Branch2 pat verification](07-nat-and-dmz/branch2-pat-verification.png) | Branch 2 client translation at the enterprise edge. |
| [Dmz after acl isolation](07-nat-and-dmz/dmz-after-acl-isolation.png) | DMZ-to-HQ server ping denied after policy (expected). |
| [Dmz before acl](07-nat-and-dmz/dmz-before-acl.png) | DMZ can reach HQ server before restriction; diagnostic baseline. |
| [Dmz gateway connectivity](07-nat-and-dmz/dmz-gateway-connectivity.png) | DMZ server reaches its local gateway. |
| [Dmz local web portal](07-nat-and-dmz/dmz-local-web-portal.webp) | Web service open from within the DMZ. |
| [Final nat rules verification](07-nat-and-dmz/final-nat-rules-verification.png) | NAT interface roles, overload and TCP 80/443 static translations. |
| [Final nat statistics](07-nat-and-dmz/final-nat-statistics.png) | NAT operational statistics showing static and dynamic translations. |
| [Finance pat verification](07-nat-and-dmz/finance-pat-verification.png) | Finance client PAT translation following DHCP correction. |
| [Inbound icmp blocked](07-nat-and-dmz/inbound-icmp-blocked.png) | External unsolicited ICMP echo to edge address denied. |
| [Initial it pat verification](07-nat-and-dmz/initial-it-pat-verification.png) | Initial IT client PAT translation. |
| [Internal pat after edge acl](07-nat-and-dmz/internal-pat-after-edge-acl.png) | Outbound PAT remains functional after outside ingress ACL. |
| [It hr pat verification](07-nat-and-dmz/it-hr-pat-verification.png) | Early IT and HR outbound ICMP PAT translations. |
| [Public http portal](07-nat-and-dmz/public-http-portal.webp) | External HTTP portal reached via published TCP 80. |
| [Public https portal](07-nat-and-dmz/public-https-portal.webp) | External HTTPS portal reached via published TCP 443. |

## 8. Wireless

[Open folder](08-wireless/)

| Capture | What it shows |
|---|---|
| [Corporate branch connectivity](08-wireless/corporate-branch-connectivity.png) | Corporate Wi-Fi to branch endpoint connectivity. |
| [Corporate dhcp pool](08-wireless/corporate-dhcp-pool.png) | HQ server corporate wireless DHCP pool settings. |
| [Corporate dhcp](08-wireless/corporate-dhcp.webp) | Corporate dhcp |
| [Corporate gateway ping](08-wireless/corporate-gateway-ping.png) | Corporate Wi-Fi local gateway reachable. |
| [Corporate internet connectivity](08-wireless/corporate-internet-connectivity.png) | Corporate Wi-Fi to simulated external endpoint connectivity. |
| [Corporate pat verification](08-wireless/corporate-pat-verification.png) | Corporate wireless client PAT translation. |
| [Guest acl counters verification](08-wireless/guest-acl-counters-verification.png) | Guest ACL counters after positive and negative traffic tests. |
| [Guest branch isolation](08-wireless/guest-branch-isolation.png) | Guest-to-Branch 1 ping denied (expected negative test). |
| [Guest corporate wifi isolation](08-wireless/guest-corporate-wifi-isolation.png) | Guest-to-corporate wireless endpoint ping denied (expected). |
| [Guest dhcp pool](08-wireless/guest-dhcp-pool.png) | Guest pool setup screenshot: DNS field is 0.0.0.0 at this stage; not proof of working DNS. |
| [Guest dhcp release renew](08-wireless/guest-dhcp-release-renew.png) | Guest DHCP release/renew and client details: 192.168.90.10, gateway .1; internal DNS shown, not accessible by guest policy. |
| [Guest gateway ping](08-wireless/guest-gateway-ping.png) | Guest-to-local gateway ping permitted. |
| [Guest internal server isolation](08-wireless/guest-internal-server-isolation.png) | Guest-to-HQ server ping denied (expected). |
| [Guest internet access](08-wireless/guest-internet-access.png) | Guest-to-simulated external client ping permitted. |
| [Guest pat verification](08-wireless/guest-pat-verification.png) | Guest source translation at edge for permitted external traffic. |
| [Guest security acl](08-wireless/guest-security-acl.png) | Guest ingress policy readback. |

## 9. Testing and troubleshooting

[Open folder](09-testing/)

| Capture | What it shows |
|---|---|
| [Branch default route resolved](09-testing/branch-default-route-resolved.png) | Branch ISP ping succeeds after OSPF default origination. |
| [Finance isp reachability](09-testing/finance-isp-reachability.png) | Finance isp reachability |
| [Initial failed isp ping](09-testing/initial-failed-isp-ping.png) | Initial unsuccessful ISP reachability test, retained for diagnosis. |
| [Sales dhcp failure and recovery](09-testing/sales-dhcp-failure-and-recovery.png) | Sales DHCP failed then succeeded after troubleshooting. |

## Evidence boundaries

Some observations are documented from the original CLI session and configuration snapshots, rather than a separate screenshot. No new screenshots were fabricated. Early STP and ACL captures reflect the state at that implementation stage; use the final verification captures for the completed topology and policy assignments. Guest DNS resolution was not established. The WAN failover ping does not by itself show the alternate route. Port-hardening settings can be inspected in the [configuration snapshots](../configs/); no independent violation-counter capture is claimed.
