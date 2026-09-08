# 0001: Symmetric ratchet with periodic ML-KEM re-key

**Status**: Accepted
**Context**: ML-KEM encapsulation isn't commutative like X25519, so we can't
run a classic DH ratchet every message.
**Decision**: Chain-key-only ratchet per message; full ML-KEM re-exchange
every N messages or on reconnect.
**Consequence**: Slightly weaker post-compromise security between re-key
points, but avoids per-message KEM overhead.