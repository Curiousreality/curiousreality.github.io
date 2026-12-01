# CR-S428 — Final narration

**Title:** Why Does a Website Use TCP or UDP?
**Target runtime:** 60 seconds; ten six-second beats.

IP moves packets, but applications also need transport behavior.

TCP provides a reliable ordered byte stream.

It can retransmit data that does not arrive.

UDP sends datagrams with less transport machinery.

UDP itself does not promise delivery or order.

Applications choose based on what they need.

A web page may use TCP or QUIC over UDP.

The IP layer still forwards packets toward the server.

Transport rules and routing rules solve different problems.

One moves packets; the other shapes the conversation.
