# CR-S421 — Research dossier

**Question:** What Does Longest-Prefix Match Mean?
**Cycle:** 020
**Relationship:** STANDALONE
**Anchor connection:** Standalone; distinct question and viewer payoff.

## Core mechanism / explanation
/8 /16 /24 prefix bars with destination matching most specific.

## Evidence notes
- A broad route covers a large address range.
- A more specific prefix covers a smaller range.
- The router compares the matching prefix lengths.
- It selects the most specific matching route.
- For example, a matching slash twenty-four beats slash sixteen.
- This is called longest-prefix match.
- It allows broad route summaries and precise exceptions.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- IETF RFC 4632, Classless Inter-domain Routing (CIDR): The Internet Address Assignment and Aggregation Plan. Describes prefix routing and longest-match forwarding, route aggregation and prefix-length significance. https://datatracker.ietf.org/doc/html/rfc4632
- IETF RFC 1812, Requirements for IP Version 4 Routers. Specifies router forwarding behavior, forwarding information base concepts, longest-match route choice, hop-by-hop forwarding and TTL decrement. https://www.rfc-editor.org/rfc/rfc1812.html
