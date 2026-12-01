# CR-S439 — Claim ledger

| Claim | Classification | Boundary |
|---|---|---|
| That is route aggregation. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| It reduces the number of individual routes another network must store. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| The aggregate represents a block of destination addresses. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| A more specific route can still be advertised for an exception. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| Longest-prefix match lets that specific route take priority. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| Aggregation depends on address allocation and topology. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| Incorrect aggregation can blackhole traffic if destinations are not reachable. | FACT / SOURCE-BOUNDED | Use only within the stated hardware/protocol scope. |
| Multiple subprefixes collapse into aggregate, with one specific exception route. | INTERPRETATION | Concise mechanism summary assembled from cited source(s). |
