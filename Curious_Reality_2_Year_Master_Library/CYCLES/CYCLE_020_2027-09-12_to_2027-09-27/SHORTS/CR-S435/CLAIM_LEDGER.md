# CR-S435 — Claim ledger

| Claim | Classification | Boundary |
|---|---|---|
| IPv4 includes a Time to Live field. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| Each router that forwards the packet decreases it. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| When it reaches zero, the router discards the packet. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| That prevents a packet from circulating indefinitely. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| The field is commonly treated as a hop limit. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| IPv6 uses a Hop Limit field with a related role. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| Traceroute uses this behavior to reveal responding hops. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| Packet TTL counter decreases 64 to 63 to 62 at routers. | INTERPRETATION | Concise mechanism summary assembled from cited source(s). |
