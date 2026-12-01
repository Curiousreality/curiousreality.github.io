# CR-L020 — Research dossier

**Central question:** How Does the Internet Find a Route for Your Data?
**Editorial theme:** Distributed routing, autonomous networks and hop-by-hop packet forwarding.
**Research classification:** Source-backed engineering explainer. Claims below are bounded to the cited technical documents and standards; implementation details vary.

## Central mechanism
Internet routing is distributed and hop-by-hop. A device sends an IP packet toward a default gateway; each router looks up the destination in local forwarding state and chooses a next hop. Within networks, internal routing protocols distribute reachability. Between Autonomous Systems, BGP exchanges IP-prefix reachability and path attributes such as AS_PATH. Route selection is influenced by prefix specificity, topology and operator policy; it is not a single global calculation of the geographically shortest or fastest cable path.

## Established findings
- DNS usually resolves a domain name to an IP address; DNS is not the packet-forwarding protocol.
- A router forwards an IP packet using local forwarding information and a next-hop decision.
- IPv4 routers use longest matching prefix when selecting among matching routes.
- BGP exchanges reachability information between Autonomous Systems.
- BGP route information can include AS_PATH and other path attributes.
- Internet route selection is affected by network policy and is not simply geographic shortest-distance selection.
- IPv4 TTL is decremented by routers and limits packet lifetime/hops.
- Traceroute infers responding hops from probes but may not reveal every link or router.
- Forward and return traffic can take different paths.
- A nearby CDN edge may serve content without every request traversing the same origin path.

## Uncertainty and context
- BGP route choice depends on local policy and attributes; it cannot be reduced to a single universal path ranking.
- The path observed by traceroute may omit non-responding routers, tunnels or load-balanced paths.
- The precise physical cable path is not encoded as a complete end-to-end route in an IP packet.

## What must not be claimed
- BGP always selects the geographically shortest or fastest route.
- Every router knows the complete end-to-end path of each packet.
- DNS performs packet routing.
- Every traceroute reveals every router and physical link.
- Forward and return packet paths must be identical.

## Source register
- IETF RFC 4271, A Border Gateway Protocol 4 (BGP-4), January 2006 (current errata/updates listed by RFC Editor). BGP exchanges network-layer reachability between Autonomous Systems; routes include destination prefixes and path attributes, including AS_PATH, next hop and policy-relevant attributes. https://www.rfc-editor.org/rfc/rfc4271.html
- IETF RFC 4632, Classless Inter-domain Routing (CIDR): The Internet Address Assignment and Aggregation Plan. Describes prefix routing and longest-match forwarding, route aggregation and prefix-length significance. https://datatracker.ietf.org/doc/html/rfc4632
- IETF RFC 1812, Requirements for IP Version 4 Routers. Specifies router forwarding behavior, forwarding information base concepts, longest-match route choice, hop-by-hop forwarding and TTL decrement. https://www.rfc-editor.org/rfc/rfc1812.html
- IETF RFC 791, Internet Protocol. Defines IPv4 datagrams and the Time to Live field, historically described in time units but operationally used as a hop-limiting mechanism by routers. https://www.rfc-editor.org/rfc/rfc791.html
- Cloudflare Learning Center, What is BGP? Explains BGP as the routing protocol used to exchange reachability information between autonomous systems; route choice is shaped by network policies and attributes, not simply geographic distance. https://www.cloudflare.com/learning/security/glossary/what-is-bgp/
- Cloudflare Learning Center, What is DNS? Explains DNS as the system that translates human-readable domain names into IP addresses; DNS lookup is separate from the packet-forwarding route taken after an address is known. https://www.cloudflare.com/learning/dns/what-is-dns/
- Cloudflare Learning Center, What is a CDN? Explains content delivery networks and serving content from distributed edge locations to reduce latency and improve delivery. https://www.cloudflare.com/learning/cdn/what-is-a-cdn/

## Production representation rules
- Use a real device or real network equipment for documentary footage where possible.
- Label cross-sections, electric fields, packet flows and routing diagrams as explanatory visualization or standards-based schematic.
- Do not invent numerical scan rates, capacitance values, internet latency, route counts or provider rankings.
- Keep the visual explanation aligned to the cited source's actual scope.
