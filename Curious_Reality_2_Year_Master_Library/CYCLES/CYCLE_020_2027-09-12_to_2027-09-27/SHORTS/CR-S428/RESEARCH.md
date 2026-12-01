# CR-S428 — Research dossier

**Question:** Why Does a Website Use TCP or UDP?
**Cycle:** 020
**Relationship:** STANDALONE
**Anchor connection:** Standalone; distinct question and viewer payoff.

## Core mechanism / explanation
TCP sequence/retransmission vs UDP datagrams over same network route.

## Evidence notes
- TCP provides a reliable ordered byte stream.
- It can retransmit data that does not arrive.
- UDP sends datagrams with less transport machinery.
- UDP itself does not promise delivery or order.
- Applications choose based on what they need.
- A web page may use TCP or QUIC over UDP.
- The IP layer still forwards packets toward the server.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- IETF RFC 1812, Requirements for IP Version 4 Routers. Specifies router forwarding behavior, forwarding information base concepts, longest-match route choice, hop-by-hop forwarding and TTL decrement. https://www.rfc-editor.org/rfc/rfc1812.html
- IETF RFC 791, Internet Protocol. Defines IPv4 datagrams and the Time to Live field, historically described in time units but operationally used as a hop-limiting mechanism by routers. https://www.rfc-editor.org/rfc/rfc791.html
