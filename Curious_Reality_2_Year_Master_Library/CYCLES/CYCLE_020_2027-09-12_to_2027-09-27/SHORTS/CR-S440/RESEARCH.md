# CR-S440 — Research dossier

**Question:** What Is Peering Between Internet Networks?
**Cycle:** 020
**Relationship:** STANDALONE
**Anchor connection:** Standalone; distinct question and viewer payoff.

## Core mechanism / explanation
Two ASes peering at exchange point vs transit provider topology.

## Evidence notes
- That relationship is commonly called peering.
- It can happen at an internet exchange or private interconnection.
- BGP may exchange prefixes across the link.
- Peering agreements define which traffic is exchanged.
- Transit is different: one network pays another for broader reachability.
- The physical link and the commercial relationship are both important.
- A route may be preferred because of the relationship.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- IETF RFC 4271, A Border Gateway Protocol 4 (BGP-4), January 2006 (current errata/updates listed by RFC Editor). BGP exchanges network-layer reachability between Autonomous Systems; routes include destination prefixes and path attributes, including AS_PATH, next hop and policy-relevant attributes. https://www.rfc-editor.org/rfc/rfc4271.html
- Cloudflare Learning Center, What is BGP? Explains BGP as the routing protocol used to exchange reachability information between autonomous systems; route choice is shaped by network policies and attributes, not simply geographic distance. https://www.cloudflare.com/learning/security/glossary/what-is-bgp/
