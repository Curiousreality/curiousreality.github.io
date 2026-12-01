# CR-S433 — Claim ledger

| Claim | Classification | Boundary |
|---|---|---|
| It sends probes with a small hop limit first. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| The first router reduces that limit to zero. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| The probe expires and may trigger a time-exceeded message. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| The next probe starts with a larger limit. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| Each response reveals a hop that answered. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| Some routers do not answer or are hidden by tunnels. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| Load balancing can show different paths. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| Traceroute TTL 1,2,3 sequence with responding nodes and blank hops caveat. | INTERPRETATION | Concise mechanism summary assembled from cited source(s). |
