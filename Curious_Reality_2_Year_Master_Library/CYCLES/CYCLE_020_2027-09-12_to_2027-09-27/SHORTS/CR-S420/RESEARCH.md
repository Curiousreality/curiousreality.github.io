# CR-S420 — Research dossier

**Question:** Why Does a Router Only Choose the Next Hop?
**Cycle:** 020
**Relationship:** LONG_RELATED
**Anchor connection:** How Does the Internet Find a Route for Your Data?

## Core mechanism / explanation
Packet passes through five routers, local FIB lookup at every hop.

## Evidence notes
- It checks the packet’s destination address.
- Then it consults its own forwarding table.
- That table points to an outgoing interface or next hop.
- The next router makes its own decision.
- This continues until the packet reaches its destination network.
- The internet is therefore a hop-by-hop system.
- Different routers can have different views of the network.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- IETF RFC 1812, Requirements for IP Version 4 Routers. Specifies router forwarding behavior, forwarding information base concepts, longest-match route choice, hop-by-hop forwarding and TTL decrement. https://www.rfc-editor.org/rfc/rfc1812.html
- IETF RFC 4271, A Border Gateway Protocol 4 (BGP-4), January 2006 (current errata/updates listed by RFC Editor). BGP exchanges network-layer reachability between Autonomous Systems; routes include destination prefixes and path attributes, including AS_PATH, next hop and policy-relevant attributes. https://www.rfc-editor.org/rfc/rfc4271.html
