# Security and ACLs

[← All screenshot evidence](https://malhosein.github.io/Enterprise-Multisite-Network-lab/screenshots/) · [Project overview](https://malhosein.github.io/Enterprise-Multisite-Network-lab/) · [Verification results](https://malhosein.github.io/Enterprise-Multisite-Network-lab/documentation/testing-and-verification.html)

13 original captures. Open a capture to view its original image.

| Capture | What it shows |
|---|---|
| [Dmz acl match counters](dmz-acl-match-counters.png) | ACL counters during DMZ isolation test. |
| [Dmz security acl](dmz-security-acl.png) | Earlier DMZ ACL readback. |
| [Final dmz acl assignment](final-dmz-acl-assignment.png) | DMZ_SECURITY applied inbound on EDGE Gi0/2. |
| [Final edge security acls](final-edge-security-acls.png) | Final edge policy readback and match counters. |
| [Final hq acl assignment](final-hq-acl-assignment.png) | HQ inbound ACL assignments on Gi0/0.30, .40 and .90. |
| [Final hq security acls](final-hq-security-acls.png) | Final HQ Finance, Sales and Guest ACL readback with DHCP exceptions. |
| [Final internet acl assignment](final-internet-acl-assignment.png) | INTERNET_IN applied inbound on EDGE Gi0/1. |
| [Final security acl verification](final-security-acl-verification.png) | Edge access-list readback following security tests. |
| [Finance to sales denied](finance-to-sales-denied.png) | Finance-to-Sales ping denied in policy test. |
| [Initial finance acl policy verification](initial-finance-acl-policy-verification.png) | Initial Finance ACL with deny and permit counters, before DHCP exception. |
| [Initial sales acl policy verification](initial-sales-acl-policy-verification.png) | Initial Sales ACL counters, before DHCP exception. |
| [Sales acl retest](sales-acl-retest.png) | Sales management restriction retested after correction. |
| [Ssh remote management verification](ssh-remote-management-verification.webp) | SSH login initially rejected, then successfully reaches SW1 privileged CLI. |
