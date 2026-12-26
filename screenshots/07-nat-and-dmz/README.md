# NAT and DMZ

[← All screenshot evidence](https://malhosein.github.io/Enterprise-Multisite-Network-lab/screenshots/) · [Project overview](https://malhosein.github.io/Enterprise-Multisite-Network-lab/) · [Verification results](https://malhosein.github.io/Enterprise-Multisite-Network-lab/documentation/testing-and-verification.html)

15 original captures. Open a capture to view its original image.

| Capture | What it shows |
|---|---|
| [Branch1 pat verification](branch1-pat-verification.png) | Branch 1 client translation at the enterprise edge. |
| [Branch2 pat verification](branch2-pat-verification.png) | Branch 2 client translation at the enterprise edge. |
| [Dmz after acl isolation](dmz-after-acl-isolation.png) | DMZ-to-HQ server ping denied after policy (expected). |
| [Dmz before acl](dmz-before-acl.png) | DMZ can reach HQ server before restriction; diagnostic baseline. |
| [Dmz gateway connectivity](dmz-gateway-connectivity.png) | DMZ server reaches its local gateway. |
| [Dmz local web portal](dmz-local-web-portal.webp) | Web service open from within the DMZ. |
| [Final nat rules verification](final-nat-rules-verification.png) | NAT interface roles, overload and TCP 80/443 static translations. |
| [Final nat statistics](final-nat-statistics.png) | NAT operational statistics showing static and dynamic translations. |
| [Finance pat verification](finance-pat-verification.png) | Finance client PAT translation following DHCP correction. |
| [Inbound icmp blocked](inbound-icmp-blocked.png) | External unsolicited ICMP echo to edge address denied. |
| [Initial it pat verification](initial-it-pat-verification.png) | Initial IT client PAT translation. |
| [Internal pat after edge acl](internal-pat-after-edge-acl.png) | Outbound PAT remains functional after outside ingress ACL. |
| [It hr pat verification](it-hr-pat-verification.png) | Early IT and HR outbound ICMP PAT translations. |
| [Public http portal](public-http-portal.webp) | External HTTP portal reached via published TCP 80. |
| [Public https portal](public-https-portal.webp) | External HTTPS portal reached via published TCP 443. |
