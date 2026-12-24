# Enterprise Multi-Site Network Infrastructure Lab

**A simulated enterprise network designed, implemented, secured, and validated in Cisco Packet Tracer.**

**Author:** Eng. Mohamed Al-Hosein · IT Support Specialist | CCNA® Certified | SCE Accredited  
[Professional portfolio](https://malhosein.github.io/portfolio/) · [GitHub profile](https://github.com/malhosein)

`Cisco Packet Tracer` · `CCNA` · `Routing & Switching` · `Network Security` · `IT Infrastructure`

---

## Project at a glance

| Scope | Implementation |
|---|---|
| Business locations | Headquarters and two branch offices |
| Infrastructure | 5 routers, 6 switches, 2 wireless access points |
| Network services | Centralized DHCP, DHCP relay, DNS, HTTP and HTTPS |
| Resilience | Redundant WAN triangle, OSPF, STP and LACP EtherChannel |
| Security | VLAN segmentation, extended ACLs, SSH, switch port security and isolated guest access |
| Edge connectivity | PAT, static port forwarding, dedicated DMZ and simulated ISP |
| Validation | Connectivity, routing, security policy, wireless and failover testing |

## 1. Project overview

This hands-on project models the infrastructure of a company operating a central headquarters and two geographically separate branches. The network provides departmental segmentation, shared services, resilient inter-site connectivity, controlled external access and separate corporate and guest wireless networks.

The goal was not simply to establish connectivity. It was to build a coherent network that reflects common business requirements, verify that its controls behave as intended, diagnose failures systematically, and document the resulting architecture.

The project demonstrates practical skills relevant to **IT Support, Network Support, IT Infrastructure and Network Engineering**, including reading routing tables, diagnosing DHCP failures, reconciling trunk configurations, verifying access policies and recovering from link failures.

## 2. Business requirements

| Requirement | Design response |
|---|---|
| Separate departmental traffic | VLANs for IT, HR, Finance and Sales |
| Centralize administrative services | Dedicated server and management networks; centralized DHCP and DNS |
| Connect remote offices | Three routed WAN links and single-area OSPF |
| Maintain service after a link failure | Alternative WAN and switching paths; LACP and STP |
| Reduce unauthorized access | Departmental ACLs, secure switch management, port security and guest isolation |
| Provide external connectivity | Centralized edge router and PAT |
| Publish a corporate website | Dedicated DMZ with HTTP/HTTPS static port forwarding |
| Support wireless clients and visitors | Distinct corporate and guest SSIDs and VLANs |
| Enable maintainable operations | Addressing plan, verification matrix and troubleshooting documentation |

## 3. Network topology

![Implemented enterprise network topology in Cisco Packet Tracer](diagrams/network-topology.png)

*Final implemented topology showing the HQ switching infrastructure, redundant WAN, two branches, edge/ISP segment, DMZ and both wireless networks.*

### Architecture

- **Headquarters (HQ):** Router-on-a-Stick inter-VLAN routing, three interconnected switches, four departments, centralized server and two wireless access points.
- **Branch offices:** Each branch uses a dedicated router, access switch and client subnet.
- **WAN:** A triangular Layer 3 topology lets OSPF select an alternative path during a WAN link failure.
- **Enterprise edge:** An edge router separates the internal network, ISP-facing interface and DMZ.
- **Simulated internet:** An external client connected to the ISP router verifies outbound connectivity and inbound website access.

See [Network Architecture](documentation/network-architecture.md) for interfaces, addressing, logical flows and switching design.

## 4. IP addressing and VLAN segmentation

### Headquarters

| VLAN | Function | Subnet | Default gateway |
|---:|---|---|---|
| 10 | IT | 192.168.10.0/24 | 192.168.10.1 |
| 20 | HR | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Finance | 192.168.30.0/24 | 192.168.30.1 |
| 40 | Sales | 192.168.40.0/24 | 192.168.40.1 |
| 60 | Server Farm | 192.168.60.0/24 | 192.168.60.1 |
| 80 | Corporate Wi-Fi | 192.168.80.0/24 | 192.168.80.1 |
| 90 | Guest Wi-Fi | 192.168.90.0/24 | 192.168.90.1 |
| 99 | Management | 192.168.99.0/24 | 192.168.99.1 |
| 100 | Edge Transit | 192.168.100.0/30 | HQ .1 / Edge .2 |

### Remote sites and external segments

| Segment | Subnet | Router / next hop |
|---|---|---|
| Branch 1 LAN | 192.168.110.0/24 | 192.168.110.1 |
| Branch 2 LAN | 192.168.120.0/24 | 192.168.120.1 |
| DMZ | 192.168.70.0/24 | 192.168.70.1 |
| Edge–ISP transit | 203.0.113.0/30 | ISP .1 / Edge .2 |
| Simulated internet | 198.51.100.0/24 | 198.51.100.1 |

### WAN addressing

| Link | Network | Endpoint addresses |
|---|---|---|
| HQ — BR1 | 10.0.12.0/30 | HQ .1 / BR1 .2 |
| HQ — BR2 | 10.0.13.0/30 | HQ .1 / BR2 .2 |
| BR1 — BR2 | 10.0.23.0/30 | BR1 .1 / BR2 .2 |

The ISP-facing and external segments use documentation-only address ranges inside the simulator; they are not real public internet services.

## 5. Implementation

### 5.1 Switching and inter-VLAN routing

IEEE 802.1Q trunks transport departmental VLANs between the HQ router and switches. Router-on-a-Stick subinterfaces provide each VLAN with its default gateway.

The switching topology incorporates redundant paths. SW1 is the STP root for the verified management and Sales VLANs. SW2 and SW3 use a two-member LACP EtherChannel (Port-channel 1), providing a logical aggregated link. STP prevents loops while allowing an alternative path to become active after a failure.

A deliberate shutdown of the EtherChannel demonstrated STP reconvergence, restoration of management connectivity and recovery after the channel was re-enabled.

### 5.2 Multi-site routing and resilience

OSPFv2 process 1, area 0, exchanges routes across the three WAN links.

| Router | OSPF router ID |
|---|---|
| HQ router (Router1) | 1.1.1.1 |
| BR1-R1 | 2.2.2.2 |
| BR2-R1 | 3.3.3.3 |

HQ originates its default route into OSPF, allowing both branches to reach the central edge without individual static default routes. Branch LAN routes are learned dynamically. WAN link failure and recovery were verified, and the final HQ-to-branch adjacencies returned to FULL.

### 5.3 Centralized network services

HQ-SRV1 (192.168.60.10) provides:

- DHCP for HQ user VLANs and the two wireless VLANs.
- DHCP relay using `ip helper-address` on the HQ router's client subinterfaces.
- Internal DNS, including `hq-server.local`.
- Internal HTTP and HTTPS services.

The internal web service was accessed using its DNS name. DHCP troubleshooting also demonstrated the relationship between broadcast discovery, relay and inbound ACL rules.

### 5.4 Enterprise edge, NAT/PAT and DMZ

The edge router translates internal IPv4 clients to its outside address (203.0.113.2) using PAT overload. A static default route toward the ISP provides simulated external connectivity; the edge has a return route toward internal enterprise networks.

A dedicated routed DMZ hosts the public-facing web server at 192.168.70.10. Static TCP port translations expose HTTP (80) and HTTPS (443) through the edge's outside address rather than exposing the server's private address.

Inbound internet ACLs restrict the permitted traffic, while a DMZ ingress ACL blocks traffic initiated from the DMZ toward the specified private enterprise and WAN networks.

![Public web portal accessed from the simulated external client](screenshots/07-nat-and-dmz/public-http-portal.webp)

*Actual external HTTP access to the corporate portal through static port forwarding.*

### 5.5 Corporate and guest wireless

Two wireless access points provide separate WPA2-PSK/AES networks:

| SSID | VLAN | Intended access |
|---|---:|---|
| ENTERPRISE-CORP | 80 | Corporate network services, branch connectivity and simulated internet |
| ENTERPRISE-GUEST | 90 | Simulated internet, with routed access to enterprise private networks denied |

Corporate and guest laptops obtained addresses from the centralized DHCP server. Guest access was checked using both negative tests (internal destinations) and positive tests (simulated internet access).

## 6. Network security

| Control | Implemented behavior |
|---|---|
| Finance ACL | Blocks Finance traffic destined for Sales; allows other permitted traffic and DHCP |
| Sales ACL | Blocks Sales traffic destined for Management; allows other permitted traffic and DHCP |
| Guest ACL | Permits DHCP and gateway echo testing; blocks specified private networks; permits remaining guest-source traffic |
| DMZ ACL | Blocks DMZ-initiated traffic toward the specified internal and WAN address ranges |
| Internet ingress ACL | Permits published web ports, TCP packets with established flag matching and ICMP echo replies; denies other traffic |
| Secure management | SSHv2 and local privileged administration on the HQ switches |
| Access-layer hardening | Sticky MAC port security, restrict violation mode, PortFast, BPDU Guard and shutdown of unused ports |

These controls represent the implemented IPv4 ACL-based policy, not a claim of a stateful firewall or comprehensive production security. See [Implementation & Security](documentation/implementation-and-security.md) for scope and limitations.

## 7. Testing and verification

The implementation was validated using end-device tests, Cisco IOS operational commands, NAT translations, ACL counters and deliberate link failures.

| Test scenario | Observed result |
|---|---|
| HQ departmental connectivity and DHCP | Successful under the configured policies |
| Internal DNS and HTTP access | Successful by hostname |
| OSPF adjacency and branch routes | FULL adjacencies; branch networks learned |
| HQ / branch access to simulated ISP | Successful; PAT translations observed |
| OSPF WAN failover and recovery | Alternative path demonstrated; final adjacency restored |
| LACP EtherChannel | Po1 in use; both members bundled |
| Switching failover and recovery | Management ping successful after STP convergence |
| Public DMZ HTTP/HTTPS | Static TCP translations and web access verified |
| DMZ → internal server | Blocked after ACL implementation |
| Finance → Sales | Blocked as designed |
| Sales → Management | Blocked as designed |
| Corporate Wi-Fi → branch and external client | Successful |
| Guest Wi-Fi → HQ, corporate and branch networks | Blocked as designed |
| Guest Wi-Fi → simulated external client | Successful; PAT translation confirmed |

### Wireless policy evidence

| Guest → branch network (denied) | Guest → simulated internet (allowed) |
|---|---|
| ![Guest ping to branch blocked](screenshots/08-wireless/guest-branch-isolation.png) | ![Guest ping to external client succeeds](screenshots/08-wireless/guest-internet-access.png) |
| 0/4 replies | 4/4 replies |

The paired tests demonstrate the intended routed guest-access policy rather than just connectivity.

See the [Testing & Verification](documentation/testing-and-verification.md) for individual destinations, test conditions and observed outcomes.

## 8. Troubleshooting scenarios

Several configuration issues were identified during implementation and corrected through targeted diagnostics.

| Problem | Root cause / finding | Resolution |
|---|---|---|
| Finance DHCP renewal failed | Inbound ACL did not permit initial DHCP discovery traffic | Added the required DHCP permit; client obtained an address |
| Sales DHCP renewal failed | DHCP ACL issue and restricted VLANs on the active EtherChannel path | Allowed DHCP and aligned VLAN lists on both channel endpoints |
| Branch clients could not reach the ISP | No default route learned at the branch | Originated the HQ default route through OSPF |
| Management traffic lacked the direct backup path | VLAN 99 was missing from one side's trunk allowance | Aligned the trunk and verified STP failover and recovery |
| DMZ could initially reach the internal server | DMZ-initiated traffic was not yet restricted | Applied the DMZ ACL and verified blocking |

See [Troubleshooting Journal](documentation/troubleshooting.md) for the diagnostic method, corrections and retests.

## 9. Results and professional value

The lab demonstrates that a segmented multi-site architecture can support centralized services, resilient routing and switching, controlled external access and independent wireless policy domains within the implemented simulation.

It also demonstrates operational skills beyond configuration: interpreting CLI output, identifying Layer 2 versus Layer 3 issues, validating ACL intent, preserving working configurations and retesting after changes.

These capabilities are directly relevant to day-to-day infrastructure support, incident investigation, network changes and technical documentation.

## 10. Scope and limitations

- This is a **Cisco Packet Tracer simulation**, not a live enterprise deployment or a performance benchmark.
- Redundancy covers selected WAN and switching links. The HQ router, central server, edge router and ISP are not independently redundant.
- Failover was checked after protocol convergence; uninterrupted service and measured recovery-time guarantees are not claimed.
- Guest access was verified by IP address. Public DNS resolution was not established; the DHCP-assigned internal DNS address is blocked by the guest policy.
- The internet ingress ACL is intentionally limited. General-purpose UDP return traffic and stateful firewall behavior were not implemented or validated.
- Guest segmentation is enforced for routed traffic; wireless client-to-client isolation and comprehensive bidirectional security were not validated.
- The configuration text snapshots are extracted from the project with credentials and serial identifiers redacted. The original simulator file retains lab-only credentials; never reuse these in a real environment.

## 11. Repository guide

| File or folder | Purpose |
|---|---|
| [README.md](README.md) | Main project case study |
| [packet-tracer/enterprise-network.pkt](packet-tracer/enterprise-network.pkt) | Complete, working Packet Tracer simulation |
| [configs/](configs/) | Eleven actual device configuration snapshots with sensitive values redacted |
| [diagrams/](diagrams/) | PNG capture of the final implemented topology |
| [documentation/network-architecture.md](documentation/network-architecture.md) | Architecture, device inventory, interface mapping and logical flows |
| [documentation/ip-addressing-and-vlans.md](documentation/ip-addressing-and-vlans.md) | Detailed IP addressing and VLAN plan |
| [documentation/implementation-and-security.md](documentation/implementation-and-security.md) | Implementation phases and security policy |
| [documentation/testing-and-verification.md](documentation/testing-and-verification.md) | Test scenarios, evidence and observed results |
| [documentation/troubleshooting.md](documentation/troubleshooting.md) | Diagnostic scenarios and resolutions |
| [screenshots/](screenshots/) | Original selected lab screenshots organized by project phase |
| [COPYRIGHT.md](COPYRIGHT.md) | Project attribution and usage notice |

## 12. How to open the lab

1. Install Cisco Packet Tracer 9.0.1 or a compatible later version.
2. Download [enterprise-network.pkt](packet-tracer/enterprise-network.pkt) using the file download option or download the repository ZIP.
3. Open the file in Cisco Packet Tracer and select Logical Workspace.
4. Allow the simulator's interfaces and routing/switching protocols to converge.
5. Follow the [Testing & Verification](documentation/testing-and-verification.md) document to reproduce selected checks.
6. Keep a separate working copy if you intentionally shut down links or change configurations.

The supplied project is the previously organized, operational simulation, with the internal settings preserved. It is provided for educational review. The plain-text configuration snapshots have redacted values and are not intended to be pasted as complete executable configurations.

**Security note:** the simulation retains original lab-only credentials. Do not use them in real systems or attach production data to the lab.

---

**Designed, implemented, tested and documented by Mohamed Al-Hosein.**  
© 2026 Mohamed Al-Hosein.
