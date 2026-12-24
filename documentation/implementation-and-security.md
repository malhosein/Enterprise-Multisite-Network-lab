# Implementation & Security

[Return to project overview](../README.md)

These policies describe the implemented lab, not a production firewall or a complete access-control model.

## Implementation sequence

1. HQ foundation: departmental VLANs, access ports, 802.1Q trunks and Router-on-a-Stick.
2. Switching redundancy: STP root selection and redundant inter-switch paths; LACP EtherChannel.
3. Shared services: HQ-SRV1, management VLAN, DHCP relay, DNS and internal web services.
4. WAN: branch routers and LANs, redundant triangle, area 0 OSPF and default-route origination.
5. Security: departmental ACLs, DHCP exceptions, SSHv2 and access-layer controls.
6. Edge and DMZ: PAT, simulated ISP, dedicated DMZ, static TCP port translations and ingress filtering.
7. Wireless: corporate and guest access VLANs, DHCP and guest restrictions.
8. Verification: positive and negative traffic tests, failover and recovery, final working configuration snapshots.

The [configuration snapshots](../configs/) preserve the implemented commands with sensitive values redacted.

## Routed traffic control

| ACL | Applied inbound on | Intent | Verification |
|---|---|---|---|
| FINANCE_SECURITY | HQ Gi0/0.30 | Deny Finance → Sales; allow remaining Finance traffic and DHCP client requests | Finance → Sales blocked; server/ISP access permitted |
| SALES_SECURITY | HQ Gi0/0.40 | Deny Sales → Management; allow remaining Sales traffic and DHCP client requests | Sales → SW1 management blocked; server/ISP permitted |
| GUEST_SECURITY | HQ Gi0/0.90 | Permit DHCP and guest gateway echo; deny 192.168.0.0/16 and 10.0.0.0/8 destinations; permit remaining guest-source traffic | Internal server, corporate and branch destinations blocked; external client reached |
| DMZ_SECURITY | EDGE Gi0/2 | Deny DMZ source toward 192.168.0.0/16 and 10.0.0.0/8; permit remaining DMZ-source traffic | DMZ → HQ server blocked |
| INTERNET_IN | EDGE Gi0/1 | Permit HTTP/HTTPS port forwarding, TCP established-flag matching and ICMP echo replies to edge outside IP; deny remaining inbound traffic | External web access verified; unsolicited inbound echo blocked; outbound ICMP replies permitted |

The named ACLs use first-match behavior with implicit deny where applicable. DHCP discovery needs a permit for client UDP port 68 to server UDP port 67 because the client may initially have source address 0.0.0.0.

## Edge translation

- Dynamic PAT: source range 192.168.0.0/16 overloads EDGE Gi0/1 (203.0.113.2).
- Static port forwarding: TCP 203.0.113.2:80 → 192.168.70.10:80.
- Static port forwarding: TCP 203.0.113.2:443 → 192.168.70.10:443.
- NAT inside: Gi0/0 and Gi0/2; NAT outside: Gi0/1.

These are port translations, not a separate one-to-one public address for the DMZ server. NAT is not a substitute for traffic filtering.

## Access-layer and management security

The HQ switches were configured for SSHv2, a local privileged administration account, sticky MAC port security on selected end-device ports (maximum one MAC, restrict violation action), PortFast and BPDU Guard on applicable access ports, and shutdown of unused interfaces. Wireless AP access ports are assigned to their respective VLANs.

## Limitations and future hardening

- The ACLs are stateless; the TCP established keyword checks TCP flags and does not maintain connection state. That rule was configured, but general outbound TCP sessions were not independently validated by it.
- General UDP response traffic is not permitted by the external ingress ACL. Public DNS was not implemented.
- Guest DHCP succeeded, but the guest client received the internal DNS address, which is unreachable by policy. Guest external access was tested by IP only. A separate reachable guest DNS design would be needed for name resolution.
- Routed guest restrictions do not establish intra-VLAN wireless-client isolation or protect against every possible incoming connection from other networks.
- Departmental policies are directional; they are not a full least-privilege matrix for every VLAN.
- The management VLAN separates addressing, but exclusive management access from a designated admin station was not established as a project-wide policy.
- A production architecture would require further hardening, monitoring, redundancy, configuration backup practices and reviewed firewall policy.

The published text configuration snapshots redact passwords, secret hashes and serial identifiers. The simulator file retains its original lab credentials and must never be used with real credentials.

## Verified evidence

| Control | Original capture |
|---|---|
| HQ policy and attachment | [Final hq security acls](../screenshots/06-security-and-acls/final-hq-security-acls.png) · [Final hq acl assignment](../screenshots/06-security-and-acls/final-hq-acl-assignment.png) |
| EDGE policy and attachment | [Final edge security acls](../screenshots/06-security-and-acls/final-edge-security-acls.png) · [Final internet acl assignment](../screenshots/06-security-and-acls/final-internet-acl-assignment.png) · [Final dmz acl assignment](../screenshots/06-security-and-acls/final-dmz-acl-assignment.png) |
| NAT configuration and activity | [Final nat rules verification](../screenshots/07-nat-and-dmz/final-nat-rules-verification.png) · [Final nat statistics](../screenshots/07-nat-and-dmz/final-nat-statistics.png) |
| Guest DHCP and isolation | [Guest dhcp release renew](../screenshots/08-wireless/guest-dhcp-release-renew.png) · [Guest internal server isolation](../screenshots/08-wireless/guest-internal-server-isolation.png) · [Guest acl counters verification](../screenshots/08-wireless/guest-acl-counters-verification.png) |
| DMZ before/after policy | [Dmz before acl](../screenshots/07-nat-and-dmz/dmz-before-acl.png) · [Dmz after acl isolation](../screenshots/07-nat-and-dmz/dmz-after-acl-isolation.png) |
| Secure remote administration (initial phase) | [Ssh remote management verification](../screenshots/06-security-and-acls/ssh-remote-management-verification.webp) |

The [complete screenshot index](../screenshots/README.md) identifies earlier snapshots separately from final policy captures. Port-security, BPDU Guard and other hardening commands are documented in the configuration snapshots; a separate port violation test is not claimed.
