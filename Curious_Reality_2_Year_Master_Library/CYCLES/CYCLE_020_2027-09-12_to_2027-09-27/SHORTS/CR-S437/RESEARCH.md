# CR-S437 — Research dossier

**Question:** What Is a MAC Address Compared With an IP Address?
**Cycle:** 020
**Relationship:** STANDALONE
**Anchor connection:** Standalone; distinct question and viewer payoff.

## Core mechanism / explanation
Layer 2 Ethernet frame containing IP packet; MAC changes per link.

## Evidence notes
- A MAC address is used on a local link.
- An IP address is used for network-layer delivery across networks.
- Routers forward IP packets between networks.
- Link-layer frames carry packets across one network segment.
- At each hop, link-layer addressing can change.
- The destination IP can stay the same end to end.
- These addresses operate at different layers.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- IETF RFC 1812, Requirements for IP Version 4 Routers. Specifies router forwarding behavior, forwarding information base concepts, longest-match route choice, hop-by-hop forwarding and TTL decrement. https://www.rfc-editor.org/rfc/rfc1812.html
