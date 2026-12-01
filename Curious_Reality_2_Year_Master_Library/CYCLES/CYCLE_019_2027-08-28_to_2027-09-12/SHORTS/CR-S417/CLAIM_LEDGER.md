# CR-S417 — Claim ledger

| Claim | Classification | Boundary |
|---|---|---|
| It samples the electrode matrix repeatedly. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| Each scan collects changes across transmitter and receiver lines. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| Successive scans reveal whether a contact is stationary or moving. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| Faster scans can improve responsiveness but cost power and processing. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| The controller balances latency, noise and energy use. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| Filtering can smooth the position across multiple samples. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| The device then sends updated coordinates to software. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| Repeated sensor scans over time, smooth tracking trail. | INTERPRETATION | Concise mechanism summary assembled from cited source(s). |
