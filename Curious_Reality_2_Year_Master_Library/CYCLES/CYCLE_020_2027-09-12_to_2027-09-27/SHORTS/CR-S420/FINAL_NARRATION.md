# CR-S420 — Final narration

**Title:** Why Does a Router Only Choose the Next Hop?
**Target runtime:** 60 seconds; ten six-second beats.

A router usually does not need the whole journey plan.

It checks the packet’s destination address.

Then it consults its own forwarding table.

That table points to an outgoing interface or next hop.

The next router makes its own decision.

This continues until the packet reaches its destination network.

The internet is therefore a hop-by-hop system.

Different routers can have different views of the network.

No central machine must compute every packet’s complete path.

Each router solves only the next part of the journey.
