# Switching and redundancy

[← All screenshot evidence](https://malhosein.github.io/Enterprise-Multisite-Network-lab/screenshots/) · [Project overview](https://malhosein.github.io/Enterprise-Multisite-Network-lab/) · [Verification results](https://malhosein.github.io/Enterprise-Multisite-Network-lab/documentation/testing-and-verification.html)

23 original captures. Open a capture to view its original image.

| Capture | What it shows |
|---|---|
| [Etherchannel link recovery](etherchannel-link-recovery.png) | Both LACP members bundled after restoration. |
| [Etherchannel member failure connectivity](etherchannel-member-failure-connectivity.png) | Endpoint connectivity during member-link test. |
| [Etherchannel member failure](etherchannel-member-failure.png) | Po1 remains in use with one member down and one bundled. |
| [Final etherchannel after link removal](final-etherchannel-after-link-removal.png) | Final SW3 Po1 LACP member status after cleanup. |
| [Final etherchannel peer verification](final-etherchannel-peer-verification.png) | SW2 LACP summary and interface status following recovery. |
| [Final stp redundant path](final-stp-redundant-path.png) | Final SW3 VLAN 40 root and alternate port roles. |
| [Final stp root bridge](final-stp-root-bridge.png) | SW1 root bridge for VLAN 40. |
| [Final sw2 etherchannel](final-sw2-etherchannel.png) | Final SW2 LACP summary; Po1(SU), both members bundled. |
| [Final sw3 etherchannel](final-sw3-etherchannel.png) | Final SW3 LACP summary; Po1(SU), both members bundled. |
| [Finance vlan30 etherchannel trunk verification](finance-vlan30-etherchannel-trunk-verification.png) | Finance VLAN trunk evidence during implementation. |
| [Initial stp failover after link failure](initial-stp-failover-after-link-failure.png) | Earlier STP link-failure state, before final topology. |
| [Initial stp failover connectivity test](initial-stp-failover-connectivity-test.png) | Earlier endpoint ping retest during STP convergence. |
| [Initial stp link recovery convergence](initial-stp-link-recovery-convergence.png) | Earlier link restoration and STP convergence. |
| [Initial stp root primary vlan10](initial-stp-root-primary-vlan10.png) | STP VLAN 10 root selection in initial implementation. |
| [Initial stp vlan10 blocking port](initial-stp-vlan10-blocking-port.png) | Initial STP VLAN 10 alternate port blocked; earlier topology. |
| [Management connectivity baseline](management-connectivity-baseline.png) | Management ping baseline, 5/5. |
| [Management failover recovery](management-failover-recovery.png) | Management connectivity following restored path. |
| [Management failover success](management-failover-success.png) | SW3 direct Gi0/1 root forwarding after Po1 shutdown; management ping 5/5 after convergence. |
| [Management stp convergence resolved](management-stp-convergence-resolved.png) | Management VLAN STP state following trunk correction and convergence. |
| [Management stp redundancy](management-stp-redundancy.png) | VLAN 99 final root/alternate path evidence. |
| [Sw3 trunk state before peer correction](sw3-trunk-state-before-peer-correction.png) | SW3 trunk state before peer correction; see SW1 mismatch capture for missing VLAN. |
| [Switching topology during recovery](switching-topology-during-recovery.webp) | Earlier topology during switching recovery, not final physical state. |
| [Trunk vlan mismatch before correction](trunk-vlan-mismatch-before-correction.png) | SW1 trunk allowed-list mismatch before correction. |
