# CR-S439 — Final narration

**Title:** How Does Route Aggregation Keep Routing Tables Manageable?
**Target runtime:** 60 seconds; ten six-second beats.

A network can sometimes advertise one larger prefix for many smaller networks.

That is route aggregation.

It reduces the number of individual routes another network must store.

The aggregate represents a block of destination addresses.

A more specific route can still be advertised for an exception.

Longest-prefix match lets that specific route take priority.

Aggregation depends on address allocation and topology.

Incorrect aggregation can blackhole traffic if destinations are not reachable.

CIDR made flexible prefix lengths central to modern routing.

Route summaries help the global routing system scale.
