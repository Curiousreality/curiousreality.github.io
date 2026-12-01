# CR-S439 — Research dossier

**Question:** How Does Route Aggregation Keep Routing Tables Manageable?
**Cycle:** 020
**Relationship:** STANDALONE
**Anchor connection:** Standalone; distinct question and viewer payoff.

## Core mechanism / explanation
Multiple subprefixes collapse into aggregate, with one specific exception route.

## Evidence notes
- That is route aggregation.
- It reduces the number of individual routes another network must store.
- The aggregate represents a block of destination addresses.
- A more specific route can still be advertised for an exception.
- Longest-prefix match lets that specific route take priority.
- Aggregation depends on address allocation and topology.
- Incorrect aggregation can blackhole traffic if destinations are not reachable.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- IETF RFC 4632, Classless Inter-domain Routing (CIDR): The Internet Address Assignment and Aggregation Plan. Describes prefix routing and longest-match forwarding, route aggregation and prefix-length significance. https://datatracker.ietf.org/doc/html/rfc4632
- IETF RFC 1812, Requirements for IP Version 4 Routers. Specifies router forwarding behavior, forwarding information base concepts, longest-match route choice, hop-by-hop forwarding and TTL decrement. https://www.rfc-editor.org/rfc/rfc1812.html
