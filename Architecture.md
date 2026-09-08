# Architecture

How PeerDroid is put together — as it exists today, and where it's headed.

## Pages in this section

- [[Architecture/Encryption]] — current-state architecture: components, session flow, what it does and doesn't provide
- [[Architecture/AsyncPeer]] — the `AsyncPeer` class: threading model, connection lifecycle, crypto integration
- Target design (PQC) — not yet written up as a page; see [[Home]] status line and [[Security-Notes]] for the direction until it lands

## Related

- [[Security-Notes]] — what's wrong with the current architecture and why
- [[Decisions]] — non-obvious calls made along the way, including the structural note on `AsyncPeer` vs. the layered target design