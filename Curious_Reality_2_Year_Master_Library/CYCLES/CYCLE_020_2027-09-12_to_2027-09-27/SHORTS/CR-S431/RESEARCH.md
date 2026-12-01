# CR-S431 — Research dossier

**Question:** What Is IPv6 and Why Was It Created?
**Cycle:** 020
**Relationship:** STANDALONE
**Anchor connection:** Standalone; distinct question and viewer payoff.

## Core mechanism / explanation
IPv4 32-bit and IPv6 128-bit address blocks; dual stack.

## Evidence notes
- IPv6 uses a much larger address space.
- Its addresses are 128 bits long.
- Routers still forward packets using destination prefixes.
- The protocol has its own header and hop-limit field.
- IPv6 does not make routing disappear.
- It changes addressing and parts of packet handling.
- Networks can operate IPv4 and IPv6 during transition.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- IETF RFC 1812, Requirements for IP Version 4 Routers. Specifies router forwarding behavior, forwarding information base concepts, longest-match route choice, hop-by-hop forwarding and TTL decrement. https://www.rfc-editor.org/rfc/rfc1812.html
- IETF RFC 4271, A Border Gateway Protocol 4 (BGP-4), January 2006 (current errata/updates listed by RFC Editor). BGP exchanges network-layer reachability between Autonomous Systems; routes include destination prefixes and path attributes, including AS_PATH, next hop and policy-relevant attributes. https://www.rfc-editor.org/rfc/rfc4271.html
