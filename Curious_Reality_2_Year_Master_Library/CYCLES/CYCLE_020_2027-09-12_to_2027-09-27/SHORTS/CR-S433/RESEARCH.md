# CR-S433 — Research dossier

**Question:** What Does Traceroute Actually Show?
**Cycle:** 020
**Relationship:** STANDALONE
**Anchor connection:** Standalone; distinct question and viewer payoff.

## Core mechanism / explanation
Traceroute TTL 1,2,3 sequence with responding nodes and blank hops caveat.

## Evidence notes
- It sends probes with a small hop limit first.
- The first router reduces that limit to zero.
- The probe expires and may trigger a time-exceeded message.
- The next probe starts with a larger limit.
- Each response reveals a hop that answered.
- Some routers do not answer or are hidden by tunnels.
- Load balancing can show different paths.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- IETF RFC 1812, Requirements for IP Version 4 Routers. Specifies router forwarding behavior, forwarding information base concepts, longest-match route choice, hop-by-hop forwarding and TTL decrement. https://www.rfc-editor.org/rfc/rfc1812.html
- IETF RFC 791, Internet Protocol. Defines IPv4 datagrams and the Time to Live field, historically described in time units but operationally used as a hop-limiting mechanism by routers. https://www.rfc-editor.org/rfc/rfc791.html
