# CR-S438 — Research dossier

**Question:** Why Can Internet Traffic Be Delayed Even on a Short Route?
**Cycle:** 020
**Relationship:** LONG_RELATED
**Anchor connection:** How Does the Internet Find a Route for Your Data?

## Core mechanism / explanation
Queueing delay visualization plus fiber propagation and packet loss.

## Evidence notes
- Packets can wait in queues when links are busy.
- A router may process traffic through several devices and buffers.
- Congestion increases waiting time.
- Propagation delay depends on the physical medium and distance.
- Packet loss can trigger retransmissions in reliable transports.
- A route with fewer hops can still be slower.
- Capacity and interconnection quality matter too.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- IETF RFC 4271, A Border Gateway Protocol 4 (BGP-4), January 2006 (current errata/updates listed by RFC Editor). BGP exchanges network-layer reachability between Autonomous Systems; routes include destination prefixes and path attributes, including AS_PATH, next hop and policy-relevant attributes. https://www.rfc-editor.org/rfc/rfc4271.html
- IETF RFC 1812, Requirements for IP Version 4 Routers. Specifies router forwarding behavior, forwarding information base concepts, longest-match route choice, hop-by-hop forwarding and TTL decrement. https://www.rfc-editor.org/rfc/rfc1812.html
