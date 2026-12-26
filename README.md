# 🌐 Enterprise Multi-Site Network Infrastructure Lab

**Designing, securing, and validating a resilient enterprise network — from headquarters to branch offices and the internet edge.**

A hands-on Cisco Packet Tracer project built to demonstrate practical skills in enterprise networking, infrastructure support, security, and systematic troubleshooting.

**Designed, implemented, tested, and documented by Eng. Mohamed Al-Hosein**  
IT Support Specialist | CCNA® Certified | SCE-Accredited Computer Engineer  
[Professional Portfolio](https://malhosein.github.io/portfolio.html) · [GitHub](https://github.com/malhosein)

`Cisco Packet Tracer` · `Cisco IOS` · `Routing & Switching` · `Network Security` · `IT Infrastructure`

**[📥 Download the Packet Tracer Project](packet-tracer/enterprise-network.pkt)** | [📚 Technical Documentation](https://malhosein.github.io/Enterprise-Multisite-Network-lab/documentation/) | [🧪 Verification Results](documentation/testing-and-verification.md)

---

## 📊 Project at a Glance

| Business Sites | Infrastructure | Network Design | Verification |
|:---:|:---:|:---:|:---:|
| **3** sites | **5** routers | **9** HQ VLANs | **30** documented test scenarios |
| HQ + 2 branches | 6 switches + 2 APs | Redundant WAN and switching | 88 original screenshots |
| 4 HQ departments | 2 dedicated servers | Corporate & guest Wi-Fi, DMZ | 11 device configuration snapshots |

**Project status:** Implemented and functionally verified in simulation, with known limitations documented.

## 🗺️ Final Network Topology

[![High-resolution logical topology redraw of the implemented enterprise network](diagrams/network-topology.png)](diagrams/network-topology.png)

*High-resolution logical redraw (3600 × 2340) of the implemented network. Click to view the full diagram. The [original final Cisco Packet Tracer screenshot](screenshots/01-network-topology/final-network-topology.png) is retained separately as implementation evidence.*

---

## 🎬 Project Demo

<p align="center">
  <a href="https://malhosein.github.io/Enterprise-Multisite-Network-lab/media/">
    <img src="media/demo-cover.png" alt="Play the Enterprise Multi-Site Network Lab demo" width="900">
  </a>
</p>

<p align="center">
  <a href="https://malhosein.github.io/Enterprise-Multisite-Network-lab/media/?lang=ar"><img src="media/watch-ar.png" alt="Watch in Arabic with English subtitles" width="245"></a>
  &nbsp;
  <a href="https://malhosein.github.io/Enterprise-Multisite-Network-lab/media/?lang=en"><img src="media/watch-en.png" alt="Watch in English with Arabic subtitles" width="245"></a>
</p>

<p align="center">
  🖼️ <a href="https://malhosein.github.io/Enterprise-Multisite-Network-lab/media/slides/"><strong>View all 18 presentation slides (4K PNG)</strong></a>
</p>

---

## 🎯 Project Overview & Purpose

As a Computer Engineer, CCNA-certified professional, and SCE-accredited engineer, I developed this project to translate networking knowledge into a complete, operational infrastructure scenario. Rather than configuring isolated protocols, I wanted to understand how multiple network technologies interact, how faults affect service availability, and how to prove that both connectivity and security controls work as intended.

The project simulates a company with a central headquarters, two remote offices, multiple departments, shared network services, internet-facing applications, and separate employee and visitor wireless networks.

### What I set out to accomplish

- **Design:** Build a coherent, structured addressing and VLAN plan with clear network boundaries.
- **Connect:** Enable communication between authorized departments, branches, and centralized services.
- **Protect:** Apply targeted traffic policies, secure device administration, and isolate guest and DMZ traffic.
- **Maintain availability:** Provide alternative routed and switched paths and observe recovery when selected links fail.
- **Operate:** Diagnose configuration problems using actual CLI outputs, correct them, and verify the results.
- **Document:** Deliver a reproducible simulation, configuration snapshots, design documents, test evidence, and a troubleshooting journal.

This is a self-directed portfolio lab focused on **IT Infrastructure, Network Support, IT Support, and Network Engineering**. It demonstrates an end-to-end engineering process rather than a collection of disconnected exercises.

## 🏢 Business Requirements & Design Decisions

| Business Requirement | Implemented Network Solution | Value |
|---|---|---|
| Separate business departments | VLANs for IT, HR, Finance, and Sales | Structured broadcast domains and controllable access |
| Connect remote offices | Triangular WAN using OSPF area 0 | Dynamic route discovery and alternative paths |
| Reduce disruption from link failures | STP, LACP EtherChannel, and redundant WAN links | Recovery through surviving paths |
| Share core services across HQ | Centralized DHCP, DNS, web services, and DHCP relay | Consistent service administration |
| Support secure administration | Management VLAN, SSHv2, and local authentication | Dedicated management addressing and encrypted sessions |
| Enforce access restrictions | Extended ACLs and switch-port hardening | Reduced unauthorized routed access |
| Provide external connectivity | Edge router, static default routing, and PAT | Shared simulated internet access |
| Host a public-facing website | Routed DMZ and static TCP port forwarding | Dedicated public-service segment |
| Serve employees and visitors | Separate corporate and guest wireless VLANs | Different access policies without sharing an internal user VLAN |

## 🏗️ Architecture & Technical Implementation

### 1. Headquarters: switching and segmentation

The HQ LAN uses three interconnected Cisco 2960 switches and a Cisco 2911 router. IEEE 802.1Q trunks carry the VLANs, while Router-on-a-Stick subinterfaces provide inter-VLAN routing and default gateways.

- Four departmental VLANs, dedicated server and management VLANs, wireless segments, and an edge-transit VLAN.
- SW1 acts as the STP root for verified Sales and management VLANs.
- SW2 and SW3 are connected using a two-member LACP EtherChannel (Po1).
- STP selects an active forwarding path and prevents Layer 2 loops.

During a deliberate EtherChannel failure, the alternative SW3 uplink became forwarding. Management connectivity recovered after STP convergence. After re-enabling Po1, both members were bundled again and the intended primary path was restored.

### 2. Branch offices and WAN routing

The HQ router and two branch routers form a **redundant WAN triangle** with three /30 point-to-point networks. OSPFv2 process 1, area 0, distributes internal routes across the sites.

| Router | OSPF Router ID |
|---|---|
| HQ (Router1) | 1.1.1.1 |
| BR1-R1 | 2.2.2.2 |
| BR2-R1 | 3.3.3.3 |

The HQ router originates its static default route into OSPF so both branches dynamically learn the route toward the enterprise edge. The direct HQ-to-Branch 2 link was intentionally interrupted to verify alternative routing through Branch 1 and subsequently restored.

See [Network Architecture](documentation/network-architecture.md) for the device inventory, interface mapping, and logical traffic flows.

### 3. Centralized network services

The internal server **HQ-SRV1 (192.168.60.10)** provides DHCP, internal DNS, HTTP, and HTTPS. DHCP relay on the HQ router allows client VLANs to obtain their configurations from a centralized server.

- DHCP pools for the four HQ departments and both wireless VLANs.
- DHCP relay with `ip helper-address`.
- Internal DNS record: `hq-server.local`.
- Internal HTTP access verified using the DNS name.

This phase also demonstrated that successful DHCP acquisition depends on both correct relay configuration and the applicable ACL policy.

### 4. Internet edge, PAT, and DMZ

The enterprise edge router connects the internal network, a dedicated DMZ, and a simulated ISP.

| Component | Role |
|---|---|
| EDGE-R1 | Internal-to-external forwarding, PAT overload, static TCP port translations, and ACL enforcement |
| ISP-R1 | Simulated external routing |
| DMZ-WEB1 | Public-facing HTTP/HTTPS server, 192.168.70.10 |
| INTERNET-PC1 | External client, 198.51.100.10 |

PAT translates internal client sources to the outside address `203.0.113.2`. Static port forwarding publishes TCP 80 and 443 to DMZ-WEB1. The DMZ ingress ACL denies initiation toward specified enterprise and WAN private networks, and the outside-facing ACL limits permitted inbound traffic.

| External HTTP access | External HTTPS access |
|:---:|:---:|
| ![Public HTTP portal from the simulated internet](screenshots/07-nat-and-dmz/public-http-portal.webp) | ![Public HTTPS portal from the simulated internet](screenshots/07-nat-and-dmz/public-https-portal.webp) |
| TCP 80 via static PAT | TCP 443 via static PAT |

*Original screenshots from the external client. The ISP is simulated; these addresses do not expose a real internet service.*

### 5. Corporate and guest wireless

Separate access points provide WPA2-PSK/AES wireless networks connected to distinct VLANs.

| SSID | VLAN | Access Design |
|---|---:|---|
| ENTERPRISE-CORP | 80 | Authorized enterprise services, branch connectivity, and simulated internet |
| ENTERPRISE-GUEST | 90 | DHCP and gateway connectivity; routed access to specified private enterprise networks denied; simulated internet permitted |

Both wireless laptops obtained IPv4 addresses from the centralized DHCP service. Corporate connectivity and guest isolation were verified separately.

## 📋 IP Addressing & VLAN Plan

### Headquarters

| VLAN | Network / Purpose | Subnet | Gateway |
|---:|---|---|---|
| 10 | IT | 192.168.10.0/24 | 192.168.10.1 |
| 20 | HR | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Finance | 192.168.30.0/24 | 192.168.30.1 |
| 40 | Sales | 192.168.40.0/24 | 192.168.40.1 |
| 60 | Server Farm | 192.168.60.0/24 | 192.168.60.1 |
| 80 | Corporate Wi-Fi | 192.168.80.0/24 | 192.168.80.1 |
| 90 | Guest Wi-Fi | 192.168.90.0/24 | 192.168.90.1 |
| 99 | Management | 192.168.99.0/24 | 192.168.99.1 |
| 100 | Edge Transit | 192.168.100.0/30 | HQ .1 / EDGE .2 |

### Branches, WAN, and external networks

| Segment | Network | Endpoints / Gateway |
|---|---|---|
| Branch 1 LAN | 192.168.110.0/24 | 192.168.110.1 |
| Branch 2 LAN | 192.168.120.0/24 | 192.168.120.1 |
| HQ ↔ BR1 | 10.0.12.0/30 | HQ .1 / BR1 .2 |
| HQ ↔ BR2 | 10.0.13.0/30 | HQ .1 / BR2 .2 |
| BR1 ↔ BR2 | 10.0.23.0/30 | BR1 .1 / BR2 .2 |
| DMZ | 192.168.70.0/24 | 192.168.70.1 |
| EDGE ↔ ISP | 203.0.113.0/30 | ISP .1 / EDGE .2 |
| Simulated external LAN | 198.51.100.0/24 | 198.51.100.1 |

The external address ranges are reserved for documentation and are used only within the simulation.

For complete addressing and routed-interface details, see [IP Addressing & VLANs](documentation/ip-addressing-and-vlans.md).

## 🔐 Network Security & Access Control

Instead of treating network segmentation as sufficient security, I applied explicit IPv4 traffic policies and tested permitted and denied communication.

| Security Control | Implemented Policy |
|---|---|
| FINANCE_SECURITY | Deny Finance → Sales; permit remaining Finance-source traffic and DHCP requests |
| SALES_SECURITY | Deny Sales → Management; permit remaining Sales-source traffic and DHCP requests |
| GUEST_SECURITY | Permit DHCP and gateway echo; deny access to the specified 192.168.0.0/16 and 10.0.0.0/8 private destinations; permit remaining guest-source traffic |
| DMZ_SECURITY | Deny DMZ-initiated traffic toward specified private networks; permit remaining DMZ-source traffic |
| INTERNET_IN | Permit published HTTP/HTTPS ports, established TCP flag matching, and ICMP echo replies to the outside IP; deny remaining inbound traffic |
| Secure switch administration | SSHv2 with local privileged authentication on HQ switches |
| Access-layer hardening | Sticky MAC port security, restrict violation mode, PortFast, BPDU Guard, and shutdown of unused switch ports |

**Important distinction:** These policies are directional, stateless IPv4 ACLs. They do not replace a production stateful firewall or a comprehensive zero-trust design.

See [Implementation & Security](documentation/implementation-and-security.md) for the configuration phases, security boundaries, and policy limitations.

## 🧪 Testing, Verification & Results

I validated the network using endpoint tests, IOS operational output, routing tables, ACL counters, NAT translation tables, and deliberate link failures. Security tests include both positive and negative results — a blocked connection is a successful test when the policy requires it.

| Test Scenario | Actual Observed Result | Status |
|---|---|:---:|
| HQ DHCP and departmental access | Clients obtain valid addresses and permitted traffic succeeds | ✅ Pass |
| Internal DNS and HTTP | Server accessed using `hq-server.local` | ✅ Pass |
| OSPF neighbor formation | Both HQ neighbors FULL; branch networks learned | ✅ Pass |
| OSPF default-route propagation | Branches learn O*E2 via HQ | ✅ Pass |
| WAN failover and recovery | Alternative route through BR1; final adjacency restored | ✅ Pass |
| LACP EtherChannel | Po1(SU); both physical members marked (P) | ✅ Pass |
| STP failover and restoration | Management ping 5/5 after convergence | ✅ Pass |
| HQ and branch PAT | Outbound ICMP succeeds and translations are observed | ✅ Pass |
| Public DMZ HTTP/HTTPS | External portal reached through static TCP translations | ✅ Pass |
| DMZ → internal HQ server | 0/4 replies after ACL implementation | ✅ Pass |
| Sales → Management | 0/4 replies, blocked as intended | ✅ Pass |
| Finance → Sales | Blocked as intended | ✅ Pass |
| Corporate Wi-Fi → branch and external client | 4/4 replies to verified destinations | ✅ Pass |
| Guest Wi-Fi → HQ, corporate, and branch networks | Internal destinations denied | ✅ Pass |
| Guest Wi-Fi → external client | 4/4 replies; PAT source confirmed | ✅ Pass |
| Guest DNS resolution | DHCP delivers internal DNS, which is blocked by guest policy | ⚠️ Not established |

The [complete verification matrix](documentation/testing-and-verification.md) contains **30 documented scenarios**: 29 recorded expected outcomes (including earlier implementation checks and intentional denies), with guest DNS explicitly recorded as not established.

### Evidence: guest isolation and permitted external access

| 🔒 Guest → Branch 1 | 🌐 Guest → Simulated Internet |
|:---:|:---:|
| ![Guest traffic to the branch network blocked](screenshots/08-wireless/guest-branch-isolation.png) | ![Guest traffic to simulated internet allowed](screenshots/08-wireless/guest-internet-access.png) |
| **0/4 replies — denied** | **4/4 replies — permitted** |

These paired tests demonstrate that the guest network is not merely connected: it follows the intended routed access policy.

### Evidence: final routing and switching state

| HQ OSPF neighbors | SW2 EtherChannel and interface status |
|:---:|:---:|
| ![HQ OSPF peers FULL](screenshots/03-routing-and-wan/final-ospf-neighbors.png) | ![Final SW2 LACP state](screenshots/04-switching-and-redundancy/final-etherchannel-peer-verification.png) |
| Both branch adjacencies FULL | Po1(SU), both members bundled |

**Targeted evidence:** [Management path failover](screenshots/04-switching-and-redundancy/management-failover-success.png) · [Single member failure](screenshots/04-switching-and-redundancy/etherchannel-member-failure.png) · [HQ ACL attachment](screenshots/06-security-and-acls/final-hq-acl-assignment.png) · [NAT statistics](screenshots/07-nat-and-dmz/final-nat-statistics.png) · [Internal DNS verification](screenshots/05-network-services/centralized-dns-resolution-verification.png).

### Representative verification commands

| Area | Cisco IOS / Client Commands |
|---|---|
| VLANs and trunks | `show vlan brief` · `show interfaces trunk` |
| Switching redundancy | `show spanning-tree vlan 99` · `show etherchannel summary` |
| Routing and interface state | `show ip interface brief` · `show ip route` · `show ip ospf neighbor` |
| Security and NAT | `show access-lists` · `show ip nat translations` · `show ip nat statistics` |
| Endpoint diagnostics | `ipconfig /all` · `ipconfig /renew` · `ping` |

Additional original captures are organized in the [complete screenshot index](screenshots/README.md).

## 🛠️ Troubleshooting & Engineering Approach

Some of the most valuable outcomes came from diagnosing problems rather than simply completing configurations. My process was to reproduce each symptom, inspect the relevant network layer, identify the cause, apply a targeted change, and then retest the original requirement.

| Actual Issue | Diagnostic Finding | Resolution & Result |
|---|---|---|
| Finance client could not renew DHCP | Inbound ACL did not permit initial DHCP discovery | Added the required DHCP exception; a valid address was assigned |
| Sales client still failed DHCP | Missing VLANs on the active EtherChannel path; DHCP exception also needed | Aligned allowed VLAN lists on both LACP endpoints; DHCP and external access recovered |
| Branch clients could not access the ISP | Branch routing table had no default route | Originated the HQ default through OSPF; ISP access and PAT succeeded |
| Management backup path was incomplete | VLAN 99 was missing from one side of a trunk | Corrected the trunk allowance and verified alternate forwarding and recovery |
| DMZ server could initially reach the internal server | No restriction on DMZ-initiated traffic yet | Applied the DMZ ACL; internal access was denied while published services remained available |

Each case reinforces a practical lesson: **a configured protocol or feature is not proof that the network works.** Effective troubleshooting requires understanding the end-to-end forwarding path and validating the impact of the correction.

Read the [Troubleshooting Journal](documentation/troubleshooting.md) for the full symptom → diagnosis → correction → verification sequence.

## 🏆 Key Achievements & Skills Demonstrated

By completing this project, I progressed from applying individual CCNA concepts to integrating them in one consistent network architecture.

| Competency | How I Demonstrated It |
|---|---|
| Enterprise network design | Translated business requirements into a three-site segmented architecture |
| Routing & switching | Configured and verified 802.1Q, Inter-VLAN Routing, OSPF, STP, and LACP |
| Network resilience | Tested alternative forwarding paths and restored failed links |
| Infrastructure services | Integrated centralized DHCP, DHCP relay, internal DNS, and web services |
| Network security | Implemented directional ACLs, secure administration, port hardening, NAT/PAT, and DMZ access policies |
| Wireless networking | Separated employee and guest access and verified routed isolation |
| IT support and troubleshooting | Diagnosed DHCP, VLAN trunk, routing, and access-control faults through actual outputs |
| Technical documentation | Organized the topology, IP plan, 11 configuration snapshots, test evidence, and operating notes |

**Final outcome:** A working, downloadable Cisco Packet Tracer simulation that demonstrates multi-site connectivity, selected link resilience, shared services, controlled external access, and differentiated wireless access within the implemented scope.

## 📌 Project Scope & Future Improvements

This project is a **functional educational simulation**, not a real corporate deployment or performance benchmark.

- WAN and switching redundancy were verified for selected link failures, after convergence; zero downtime is not claimed.
- The central HQ router, shared server, edge router, and ISP remain single points of failure.
- Guest connectivity was verified by IP. Public DNS resolution was not established, and the internal DNS server is blocked by the guest policy.
- The inbound internet ACL does not provide general UDP return handling or stateful firewall behavior.
- Guest client-to-client isolation and comprehensive bidirectional security were not validated.

Potential extensions include dedicated guest DNS, redundant gateways and shared services, centralized logging and monitoring, and a stateful firewall policy. These are **future improvements**, not features already implemented.

## 📂 Repository Structure

```text
Enterprise-Multisite-Network-lab/
├── README.md
├── COPYRIGHT.md
├── .gitignore
├── packet-tracer/
│   └── enterprise-network.pkt
├── configs/             # 11 redacted device configurations
├── diagrams/
│   └── network-topology.png
├── documentation/
│   ├── README.md          # Documentation index
│   ├── network-architecture.md
│   ├── ip-addressing-and-vlans.md
│   ├── implementation-and-security.md
│   ├── testing-and-verification.md
│   └── troubleshooting.md
├── screenshots/         # 9 topic folders, 88 original captures
└── media/               # Bilingual demo and presentation slides
    ├── index.html       # Video player
    ├── demo-ar.mp4
    ├── demo-en.mp4
    └── slides/          # 18 original 4K PNG slides and gallery
```

| Resource | What You'll Find |
|---|---|
| [Packet Tracer Project](packet-tracer/enterprise-network.pkt) | Complete simulation file |
| [Device Configurations](configs/) | Actual running configuration snapshots, with credentials and serial identifiers redacted |
| [Network Architecture](documentation/network-architecture.md) | Device inventory, logical traffic flows, and interface mapping |
| [Addressing & VLAN Plan](documentation/ip-addressing-and-vlans.md) | Detailed IP subnets, gateways, and VLAN assignments |
| [Implementation & Security](documentation/implementation-and-security.md) | Deployment sequence and security policies |
| [Testing & Verification](documentation/testing-and-verification.md) | Complete test matrix and observed outcomes |
| [Troubleshooting Journal](documentation/troubleshooting.md) | Actual faults, investigation, resolution, and retesting |
| [Screenshots](screenshots/README.md) | Original verification evidence and topology captures |
| [Project Demo](https://malhosein.github.io/Enterprise-Multisite-Network-lab/media/) | Arabic and English narrated walkthrough |
| [Presentation Slides](https://malhosein.github.io/Enterprise-Multisite-Network-lab/media/slides/) | 18 original 4K slide images with chapter timestamps |

## 🚀 How to Run the Lab

1. Install Cisco Packet Tracer 9.0.1 or a compatible later version.
2. Download the [enterprise-network.pkt](packet-tracer/enterprise-network.pkt) file or download the repository as a ZIP.
3. Open the file in Cisco Packet Tracer and select Logical Workspace.
4. Allow the routing and switching protocols to converge.
5. Follow the [Testing & Verification](documentation/testing-and-verification.md) guide to reproduce selected tests.
6. Use a separate copy before testing deliberate link failures or changing configurations.

> **Lab security notice:** The original simulator contains lab-only credentials. The text configuration snapshots redact sensitive values and are intended as documentation, not paste-ready configurations. Never reuse lab credentials in production systems.

---

## 👤 About the Author

**Eng. Mohamed Al-Hosein**  
IT Support Specialist | CCNA® Certified | SCE-Accredited Computer Engineer

A Computer Engineer and IT Support Specialist with hands-on experience in IT infrastructure, network operations, technical support, and system troubleshooting. My professional focus is on designing, implementing, securing, and maintaining reliable IT environments.

I combine engineering knowledge with practical problem-solving skills, with a strong commitment to network reliability, operational efficiency, infrastructure security, and continuous professional development.

[🌐 Professional Portfolio](https://malhosein.github.io/portfolio.html) · [GitHub Profile](https://github.com/malhosein)

*Designed, implemented, tested, and documented by Mohamed Al-Hosein.*

© 2026 Mohamed Al-Hosein · [Copyright & Attribution](COPYRIGHT.md)
