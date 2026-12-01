# CR-S426 — Research dossier

**Question:** What Is DNS, and Why Is It Not Routing?
**Cycle:** 020
**Relationship:** LONG_RELATED
**Anchor connection:** How Does the Internet Find a Route for Your Data?

## Core mechanism / explanation
DNS resolver lookup tree then separate packet-routing path animation.

## Evidence notes
- DNS looks up records associated with that name.
- A result may provide an IP address for a service.
- Your device then uses network protocols to send packets.
- Routers forward those packets toward the address.
- DNS does not select every router along the way.
- It is like finding a destination’s address, not driving there.
- DNS caching can avoid repeated lookups.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- Cloudflare Learning Center, What is DNS? Explains DNS as the system that translates human-readable domain names into IP addresses; DNS lookup is separate from the packet-forwarding route taken after an address is known. https://www.cloudflare.com/learning/dns/what-is-dns/
- IETF RFC 1812, Requirements for IP Version 4 Routers. Specifies router forwarding behavior, forwarding information base concepts, longest-match route choice, hop-by-hop forwarding and TTL decrement. https://www.rfc-editor.org/rfc/rfc1812.html
