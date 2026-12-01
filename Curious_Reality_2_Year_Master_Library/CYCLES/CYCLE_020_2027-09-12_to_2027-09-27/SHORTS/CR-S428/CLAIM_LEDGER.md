# CR-S428 — Claim ledger

| Claim | Classification | Boundary |
|---|---|---|
| TCP provides a reliable ordered byte stream. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| It can retransmit data that does not arrive. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| UDP sends datagrams with less transport machinery. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| UDP itself does not promise delivery or order. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| Applications choose based on what they need. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| A web page may use TCP or QUIC over UDP. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| The IP layer still forwards packets toward the server. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| TCP sequence/retransmission vs UDP datagrams over same network route. | INTERPRETATION | Concise mechanism summary assembled from cited source(s). |
