# CR-S432 — Research dossier

**Question:** What Is NAT in a Home Router?
**Cycle:** 020
**Relationship:** LONG_RELATED
**Anchor connection:** How Does the Internet Find a Route for Your Data?

## Core mechanism / explanation
Home LAN private IPs mapped through NAT to public address.

## Evidence notes
- Network Address Translation rewrites address information at a gateway.
- The router keeps state so replies can return to the right device.
- Private addresses are used inside the local network.
- The public internet sees the translated source address.
- NAT is not the same thing as BGP routing.
- It changes packet headers at a network boundary.
- The router still needs routes for forwarding traffic.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- IETF RFC 1812, Requirements for IP Version 4 Routers. Specifies router forwarding behavior, forwarding information base concepts, longest-match route choice, hop-by-hop forwarding and TTL decrement. https://www.rfc-editor.org/rfc/rfc1812.html
- IETF RFC 791, Internet Protocol. Defines IPv4 datagrams and the Time to Live field, historically described in time units but operationally used as a hop-limiting mechanism by routers. https://www.rfc-editor.org/rfc/rfc791.html
