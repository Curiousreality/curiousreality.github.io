# CR-S420 — Claim ledger

| Claim | Classification | Boundary |
|---|---|---|
| It checks the packet’s destination address. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| Then it consults its own forwarding table. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| That table points to an outgoing interface or next hop. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| The next router makes its own decision. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| This continues until the packet reaches its destination network. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| The internet is therefore a hop-by-hop system. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| Different routers can have different views of the network. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| Packet passes through five routers, local FIB lookup at every hop. | INTERPRETATION | Concise mechanism summary assembled from cited source(s). |
