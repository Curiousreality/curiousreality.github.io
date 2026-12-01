# CR-S419 — Research dossier

**Question:** What Is an IP Address Actually Used For?
**Cycle:** 020
**Relationship:** STANDALONE
**Anchor connection:** Standalone; distinct question and viewer payoff.

## Core mechanism / explanation
IP header with source/destination addresses; DNS-to-IP transition.

## Evidence notes
- Your app may start with a human-readable domain name.
- DNS can resolve that name to an IP address.
- The packet then carries source and destination IP information.
- Routers examine the destination address to choose a next hop.
- The address does not specify every cable on the journey.
- It tells the network what destination prefix to reach.
- Routing tables map prefixes to forwarding choices.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- IETF RFC 1812, Requirements for IP Version 4 Routers. Specifies router forwarding behavior, forwarding information base concepts, longest-match route choice, hop-by-hop forwarding and TTL decrement. https://www.rfc-editor.org/rfc/rfc1812.html
- Cloudflare Learning Center, What is DNS? Explains DNS as the system that translates human-readable domain names into IP addresses; DNS lookup is separate from the packet-forwarding route taken after an address is known. https://www.cloudflare.com/learning/dns/what-is-dns/
