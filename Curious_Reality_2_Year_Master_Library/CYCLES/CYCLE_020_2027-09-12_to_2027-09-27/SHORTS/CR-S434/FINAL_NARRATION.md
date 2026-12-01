# CR-S434 — Final narration

**Title:** Why Can the Return Packet Take a Different Route?
**Target runtime:** 60 seconds; ten six-second beats.

A request and its reply do not have to use the same path.

Each network makes its own forwarding and routing decisions.

BGP policy is configured independently at each Autonomous System.

The return destination may match different preferred routes.

This creates an asymmetric path.

It can affect latency and troubleshooting.

Firewalls may also treat asymmetric flows differently.

A single traceroute in one direction cannot reveal the reverse path.

The internet is distributed, not a single two-way road.

Packets can travel out and back through different networks.
