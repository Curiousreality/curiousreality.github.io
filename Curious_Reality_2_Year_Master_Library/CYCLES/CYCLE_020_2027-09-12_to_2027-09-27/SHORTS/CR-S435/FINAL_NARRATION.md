# CR-S435 — Final narration

**Title:** Why Does a Router Decrease the TTL?
**Target runtime:** 60 seconds; ten six-second beats.

Packets need a limit so a routing loop cannot keep them forever.

IPv4 includes a Time to Live field.

Each router that forwards the packet decreases it.

When it reaches zero, the router discards the packet.

That prevents a packet from circulating indefinitely.

The field is commonly treated as a hop limit.

IPv6 uses a Hop Limit field with a related role.

Traceroute uses this behavior to reveal responding hops.

A small header field protects the network from loops.

TTL helps keep forwarding failures from becoming endless traffic.
