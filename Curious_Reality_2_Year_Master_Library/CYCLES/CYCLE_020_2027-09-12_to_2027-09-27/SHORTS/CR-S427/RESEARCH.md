# CR-S427 — Research dossier

**Question:** What Does HTTPS Actually Protect?
**Cycle:** 020
**Relationship:** STANDALONE
**Anchor connection:** Standalone; distinct question and viewer payoff.

## Core mechanism / explanation
Encrypted payload packet traversing routers with headers visible.

## Evidence notes
- Encryption helps keep message contents private in transit.
- The IP packet still needs source and destination addressing.
- Routers use network-layer information to forward it.
- They do not need to read the encrypted page contents.
- Encryption and routing operate at different layers.
- Metadata such as addresses can still be visible to the network.
- HTTPS does not hide every fact about a connection.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- IETF RFC 1812, Requirements for IP Version 4 Routers. Specifies router forwarding behavior, forwarding information base concepts, longest-match route choice, hop-by-hop forwarding and TTL decrement. https://www.rfc-editor.org/rfc/rfc1812.html
- Cloudflare Learning Center, What is BGP? Explains BGP as the routing protocol used to exchange reachability information between autonomous systems; route choice is shaped by network policies and attributes, not simply geographic distance. https://www.cloudflare.com/learning/security/glossary/what-is-bgp/
