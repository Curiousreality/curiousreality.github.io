# CR-L020 — Claim ledger

| Claim | Classification | Boundary / source |
|---|---|---|
| DNS usually resolves a domain name to an IP address; DNS is not the packet-forwarding protocol. | FACT | Cloudflare DNS learning source; distinguish name resolution from routing. |
| A router forwards an IP packet using local forwarding information and a next-hop decision. | FACT | RFC 1812 describes router forwarding and next-hop selection. |
| IPv4 routers use longest matching prefix when selecting among matching routes. | FACT | RFC 1812 section 5.2.4 and RFC 4632; use IPv4 scope in statement. |
| BGP exchanges reachability information between Autonomous Systems. | FACT | RFC 4271; BGP is inter-AS routing protocol. |
| BGP route information can include AS_PATH and other path attributes. | FACT | RFC 4271; paths reflect AS sequence and attributes. |
| Internet route selection is affected by network policy and is not simply geographic shortest-distance selection. | FACT / INTERPRETATION | RFC 4271 allows policy decisions; avoid reducing all selection to one attribute. |
| IPv4 TTL is decremented by routers and limits packet lifetime/hops. | FACT | RFC 791 and RFC 1812; operationally acts as hop limit. |
| Traceroute infers responding hops from probes but may not reveal every link or router. | FACT | Derived from TTL expiry mechanism; return messages can be filtered or rate-limited. |
| Forward and return traffic can take different paths. | FACT | Distributed, policy-driven routing; asymmetry depends on network conditions. |
| A nearby CDN edge may serve content without every request traversing the same origin path. | FACT | Cloudflare CDN overview; deployment varies. |
