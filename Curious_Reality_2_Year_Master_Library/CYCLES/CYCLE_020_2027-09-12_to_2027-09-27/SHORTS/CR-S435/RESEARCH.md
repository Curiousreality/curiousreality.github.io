# CR-S435 — Research dossier

**Question:** Why Does a Router Decrease the TTL?
**Cycle:** 020
**Relationship:** LONG_RELATED
**Anchor connection:** How Does the Internet Find a Route for Your Data?

## Core mechanism / explanation
Packet TTL counter decreases 64 to 63 to 62 at routers.

## Evidence notes
- IPv4 includes a Time to Live field.
- Each router that forwards the packet decreases it.
- When it reaches zero, the router discards the packet.
- That prevents a packet from circulating indefinitely.
- The field is commonly treated as a hop limit.
- IPv6 uses a Hop Limit field with a related role.
- Traceroute uses this behavior to reveal responding hops.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- IETF RFC 791, Internet Protocol. Defines IPv4 datagrams and the Time to Live field, historically described in time units but operationally used as a hop-limiting mechanism by routers. https://www.rfc-editor.org/rfc/rfc791.html
- IETF RFC 1812, Requirements for IP Version 4 Routers. Specifies router forwarding behavior, forwarding information base concepts, longest-match route choice, hop-by-hop forwarding and TTL decrement. https://www.rfc-editor.org/rfc/rfc1812.html
