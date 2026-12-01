# CR-S434 — Claim ledger

| Claim | Classification | Boundary |
|---|---|---|
| Each network makes its own forwarding and routing decisions. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| BGP policy is configured independently at each Autonomous System. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| The return destination may match different preferred routes. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| This creates an asymmetric path. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| It can affect latency and troubleshooting. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| Firewalls may also treat asymmetric flows differently. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| A single traceroute in one direction cannot reveal the reverse path. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| Bidirectional request and response arrows crossing distinct AS paths. | INTERPRETATION | Concise mechanism summary assembled from cited source(s). |
