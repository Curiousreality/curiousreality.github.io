# CR-S425 — Research dossier

**Question:** What Happens When a Network Link Fails?
**Cycle:** 020
**Relationship:** STANDALONE
**Anchor connection:** Standalone; distinct question and viewer payoff.

## Core mechanism / explanation
Cable break, route withdrawal propagating, alternate path activation.

## Evidence notes
- Routers detect that a link or route is unavailable.
- A routing protocol can withdraw or change reachability information.
- Other available routes may become preferable.
- BGP updates spread between neighbouring Autonomous Systems.
- Routers revise route selection and forwarding state.
- Traffic can move to another path if one exists.
- The process takes time and capacity may be limited.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- IETF RFC 4271, A Border Gateway Protocol 4 (BGP-4), January 2006 (current errata/updates listed by RFC Editor). BGP exchanges network-layer reachability between Autonomous Systems; routes include destination prefixes and path attributes, including AS_PATH, next hop and policy-relevant attributes. https://www.rfc-editor.org/rfc/rfc4271.html
- IETF RFC 1812, Requirements for IP Version 4 Routers. Specifies router forwarding behavior, forwarding information base concepts, longest-match route choice, hop-by-hop forwarding and TTL decrement. https://www.rfc-editor.org/rfc/rfc1812.html
