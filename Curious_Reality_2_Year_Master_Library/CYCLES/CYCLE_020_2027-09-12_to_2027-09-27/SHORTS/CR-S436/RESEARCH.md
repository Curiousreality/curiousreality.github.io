# CR-S436 — Research dossier

**Question:** What Is the Difference Between Wi-Fi and the Internet?
**Cycle:** 020
**Relationship:** STANDALONE
**Anchor connection:** Standalone; distinct question and viewer payoff.

## Core mechanism / explanation
Phone-to-WiFi AP-to-router-to-ISP layered network diagram.

## Evidence notes
- The access point may connect to a home router.
- The router then forwards traffic toward an internet provider.
- A Wi-Fi connection can work even when internet service is down.
- The local wireless link and the global network are different layers.
- Your device can talk to a printer over Wi-Fi without internet.
- The router needs an upstream connection for outside access.
- A Wi-Fi icon does not prove the internet is reachable.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- IETF RFC 1812, Requirements for IP Version 4 Routers. Specifies router forwarding behavior, forwarding information base concepts, longest-match route choice, hop-by-hop forwarding and TTL decrement. https://www.rfc-editor.org/rfc/rfc1812.html
- Cloudflare Learning Center, What is BGP? Explains BGP as the routing protocol used to exchange reachability information between autonomous systems; route choice is shaped by network policies and attributes, not simply geographic distance. https://www.cloudflare.com/learning/security/glossary/what-is-bgp/
