# CR-S423 — Research dossier

**Question:** What Does BGP Tell Internet Providers?
**Cycle:** 020
**Relationship:** LONG_RELATED
**Anchor connection:** How Does the Internet Find a Route for Your Data?

## Core mechanism / explanation
BGP UPDATE route advertisement with prefix, AS_PATH and next hop.

## Evidence notes
- One network advertises which IP prefixes it can reach.
- The advertisement carries attributes about the route.
- AS_PATH shows the AS sequence associated with the route.
- NEXT_HOP identifies a next-hop router address.
- Other attributes support policy and selection.
- BGP does not carry every packet itself.
- It helps build the routes used by forwarding equipment.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- IETF RFC 4271, A Border Gateway Protocol 4 (BGP-4), January 2006 (current errata/updates listed by RFC Editor). BGP exchanges network-layer reachability between Autonomous Systems; routes include destination prefixes and path attributes, including AS_PATH, next hop and policy-relevant attributes. https://www.rfc-editor.org/rfc/rfc4271.html
