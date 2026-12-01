# CR-S424 — Research dossier

**Question:** Why Is the Internet Route Not Always the Shortest Distance?
**Cycle:** 020
**Relationship:** STANDALONE
**Anchor connection:** Standalone; distinct question and viewer payoff.

## Core mechanism / explanation
Geographic straight line vs AS interconnection graph, policies highlighted.

## Evidence notes
- Networks choose routes using policy and available connectivity.
- Commercial agreements can influence which paths are preferred.
- Reliability, capacity and routing attributes also matter.
- BGP exchanges reachability, not a global speed score.
- A physically longer path may be the permitted or preferred route.
- A nearby network may not have a direct connection.
- The route reflects how operators connect and manage networks.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- IETF RFC 4271, A Border Gateway Protocol 4 (BGP-4), January 2006 (current errata/updates listed by RFC Editor). BGP exchanges network-layer reachability between Autonomous Systems; routes include destination prefixes and path attributes, including AS_PATH, next hop and policy-relevant attributes. https://www.rfc-editor.org/rfc/rfc4271.html
- Cloudflare Learning Center, What is BGP? Explains BGP as the routing protocol used to exchange reachability information between autonomous systems; route choice is shaped by network policies and attributes, not simply geographic distance. https://www.cloudflare.com/learning/security/glossary/what-is-bgp/
