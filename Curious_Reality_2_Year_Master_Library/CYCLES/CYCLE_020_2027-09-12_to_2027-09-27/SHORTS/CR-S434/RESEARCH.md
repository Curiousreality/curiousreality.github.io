# CR-S434 — Research dossier

**Question:** Why Can the Return Packet Take a Different Route?
**Cycle:** 020
**Relationship:** STANDALONE
**Anchor connection:** Standalone; distinct question and viewer payoff.

## Core mechanism / explanation
Bidirectional request and response arrows crossing distinct AS paths.

## Evidence notes
- Each network makes its own forwarding and routing decisions.
- BGP policy is configured independently at each Autonomous System.
- The return destination may match different preferred routes.
- This creates an asymmetric path.
- It can affect latency and troubleshooting.
- Firewalls may also treat asymmetric flows differently.
- A single traceroute in one direction cannot reveal the reverse path.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- IETF RFC 4271, A Border Gateway Protocol 4 (BGP-4), January 2006 (current errata/updates listed by RFC Editor). BGP exchanges network-layer reachability between Autonomous Systems; routes include destination prefixes and path attributes, including AS_PATH, next hop and policy-relevant attributes. https://www.rfc-editor.org/rfc/rfc4271.html
- IETF RFC 1812, Requirements for IP Version 4 Routers. Specifies router forwarding behavior, forwarding information base concepts, longest-match route choice, hop-by-hop forwarding and TTL decrement. https://www.rfc-editor.org/rfc/rfc1812.html
