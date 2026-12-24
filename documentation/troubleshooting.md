# Troubleshooting Journal

[Return to project overview](../README.md)

## Method

1. Reproduce the reported symptom.
2. Identify the affected source, destination and traffic type.
3. Inspect the relevant Layer 2, Layer 3, service or policy state.
4. Make the smallest targeted correction.
5. Retest the original symptom and confirm that existing controls still work.

## Case 1 — Finance DHCP failure

**Symptom:** FIN-PC client DHCP renewal returned “DHCP request failed.”

**Investigation:** The inbound FINANCE_SECURITY ACL permitted traffic sourced from the Finance subnet but did not explicitly permit a DHCP discover from an unassigned client.

**Correction:** Added the UDP client-to-server DHCP permit without removing Finance-to-Sales denial.

**Result:** DHCP renewal returned 192.168.30.11/24, gateway 192.168.30.1 and DNS 192.168.60.10. PAT translations from the client were observed.

**Lesson:** A valid VLAN and relay configuration do not guarantee DHCP success if the ingress ACL blocks initial acquisition.

## Case 2 — Sales DHCP failure and active switching path

**Symptom:** Sales DHCP still failed after adding the DHCP permit.

**Investigation:** Confirmed the HQ subinterface had the correct gateway, DHCP helper and inbound ACL. SW3 ports Fa0/1 and Fa0/2 were in VLAN 40. STP showed Po1 as the active root path and Gi0/1 as the alternate blocking path, but Po1 permitted only VLANs 1, 10 and 20.

**Correction:** Aligned both EtherChannel endpoints to permit 1,10,20,30,40,99. Confirmed Po1 and both LACP members were in use.

**Result:** Sales obtained 192.168.40.11/24 via DHCP and reached the ISP interface with four successful replies. PAT entries confirmed translation. Access to SW1's management address remained blocked.

**Lesson:** Check the active forwarding path rather than only the presence of a VLAN or physical link.

## Case 3 — Branch cannot reach the ISP

**Symptom:** BR1-PC1 received destination-host-unreachable replies when pinging 203.0.113.1.

**Investigation:** BR1's routing table contained internal OSPF routes, but no gateway of last resort.

**Correction:** Configured HQ OSPF to originate its existing default route using default-information originate.

**Result:** BR1 learned O*E2 0.0.0.0/0 through 10.0.12.1. The ping subsequently succeeded 4/4, and NAT translations showed inside-local 192.168.110.10. BR2 also learned a default route and demonstrated PAT.

**Lesson:** Internal routing success does not establish an external forwarding path; inspect route selection before modifying NAT.

## Case 4 — Management VLAN redundancy

**Symptom:** VLAN 99 was not included in the SW1 Fa0/24 trunk's original allowed list, although SW3's side permitted it.

**Investigation:** Compared trunk and STP outputs, then aligned the permitted VLANs. An initial STP output did not include that interface for VLAN 99; the exact reason for the initial state was not established.

**Correction:** Refreshed the interface, allowed STP to converge, and checked root and alternate roles.

**Result:** SW3 reached SW1 management with 5/5 replies. Shutting Po1 caused the direct Gi0/1 path to become root forwarding. Ping returned to 5/5 after convergence. Re-enabling Po1 restored both aggregated members and the intended root/alternate roles with a successful management ping.

**Lesson:** Redundant cables are insufficient unless VLAN membership, trunk policy and spanning-tree state are correct on both ends.

## Case 5 — DMZ traffic reaches the internal network

**Symptom:** Before applying DMZ policy, DMZ-WEB1 could ping HQ-SRV1 (three successful replies in the initial four-packet test).

**Correction:** Applied DMZ_SECURITY inbound on EDGE Gi0/2 to deny access from the DMZ to the specified internal private and WAN ranges.

**Result:** DMZ-to-HQ ping returned 0/4 replies, while published public web services remained accessible from the simulated outside client.

**Lesson:** A separate subnet and NAT are not security isolation by themselves; define and test an explicit traffic policy.

## Case 6 — WAN failover and recovery

**Test:** The direct BR2-to-HQ link was deliberately disabled during OSPF verification. The routing table selected the path through BR1.

**Recovery:** The final check confirmed BR2 Gi0/1 and Gi0/2 both up/up; OSPF neighbors FULL on both links. HQ showed both branches FULL and the expected internal/branch routes.

**Lesson:** Always restore deliberately disabled test interfaces, verify convergence and save the resulting working configuration.

## Final operational practice

Configuration changes were saved on the relevant infrastructure devices. The working Packet Tracer project was then retained locally. Redacted running-configuration snapshots are included; sensitive values are excluded from the text snapshots.

## Evidence by troubleshooting case

| Case | Supporting captures |
|---|---|
| 1 — Finance DHCP | [Finance dhcp renewal](../screenshots/05-network-services/finance-dhcp-renewal.png) · [Finance pat verification](../screenshots/07-nat-and-dmz/finance-pat-verification.png) · [Initial finance acl policy verification](../screenshots/06-security-and-acls/initial-finance-acl-policy-verification.png) |
| 2 — Sales DHCP | [Sales dhcp failure and recovery](../screenshots/09-testing/sales-dhcp-failure-and-recovery.png) · [Trunk vlan mismatch before correction](../screenshots/04-switching-and-redundancy/trunk-vlan-mismatch-before-correction.png) · [Final sw2 etherchannel](../screenshots/04-switching-and-redundancy/final-sw2-etherchannel.png) · [Sales acl retest](../screenshots/06-security-and-acls/sales-acl-retest.png) |
| 3 — Branch default route | [Initial failed isp ping](../screenshots/09-testing/initial-failed-isp-ping.png) · [Ospf default route propagation](../screenshots/03-routing-and-wan/ospf-default-route-propagation.png) · [Branch default route resolved](../screenshots/09-testing/branch-default-route-resolved.png) · [Branch1 pat verification](../screenshots/07-nat-and-dmz/branch1-pat-verification.png) |
| 4 — Management path | [Sw3 trunk state before peer correction](../screenshots/04-switching-and-redundancy/sw3-trunk-state-before-peer-correction.png) · [Management stp redundancy](../screenshots/04-switching-and-redundancy/management-stp-redundancy.png) · [Management failover success](../screenshots/04-switching-and-redundancy/management-failover-success.png) · [Management failover recovery](../screenshots/04-switching-and-redundancy/management-failover-recovery.png) |
| 5 — DMZ restriction | [Dmz before acl](../screenshots/07-nat-and-dmz/dmz-before-acl.png) · [Dmz after acl isolation](../screenshots/07-nat-and-dmz/dmz-after-acl-isolation.png) · [Final dmz acl assignment](../screenshots/06-security-and-acls/final-dmz-acl-assignment.png) · [Public http portal](../screenshots/07-nat-and-dmz/public-http-portal.webp) · [Public https portal](../screenshots/07-nat-and-dmz/public-https-portal.webp) |
| 6 — WAN failover | [Ospf wan failover connectivity](../screenshots/03-routing-and-wan/ospf-wan-failover-connectivity.png) · [Ospf neighbor recovery](../screenshots/03-routing-and-wan/ospf-neighbor-recovery.png) · [Final ospf neighbors](../screenshots/03-routing-and-wan/final-ospf-neighbors.png) |

The failover ping supports reachability, while next-hop selection was recorded from CLI during the test. See the [complete evidence index](../screenshots/README.md).
