# AsyncPeer (facade) — design doc

`com.h4rl3y.peerdroid.network.AsyncPeer`

The public entry point callers use — unchanged API from before the split. Internally it's now almost pure wiring: constructs the three collaborators, owns the shared `ExecutorService`, and forwards calls.

## Responsibilities

- Own the single shared `ExecutorService` (fixed pool of 4) used by every async operation across all three collaborators
- Construct and hold one `PeerConnection`, one `SessionManager`, one `MessageListener`
- Hold the four public callback fields (`onConnected`, `onMessageReceived`, `onError`, `onSendComplete`)
- Translate each public method call into the right collaborator call
- Own `sendMessageAsync` end-to-end, since it's the one operation that needs both `SessionManager` (for the key) and `PeerConnection` (to write) in the same step

## Public API — unchanged from the pre-split class

`acceptConnectionAsync`, `connectToPeerAsync`, `exchangePeerId`, `performKeyExchangeAsync`, `onMessageReceived`/`onError`/`onSendComplete` setters, `sendMessageAsync`, `pollMessage` (both overloads), `isConnected`, `isEncrypted`, `waitForConnectionReady`, `close`, `getPeerId`/`getRemotePeerId`/`getPort`/`getQueueSize`.

## What's left inside AsyncPeer itself

```mermaid
flowchart TD
    subgraph AsyncPeer[AsyncPeer — owns]
        EX[ExecutorService, shared]
        CB[Callback fields:<br/>onConnected, onMessageReceived,<br/>onError, onSendComplete]
        SEND[sendMessageAsync logic]
    end
    AsyncPeer --> PC[PeerConnection]
    AsyncPeer --> SM[SessionManager]
    AsyncPeer --> ML[MessageListener]
    SEND -.reads key from.-> SM
    SEND -.writes via.-> PC
```

`sendMessageAsync` is the only method with real logic left in this class, because encrypting-then-sending genuinely needs both collaborators in one atomic-looking step from the caller's point of view.

## Full call sequence

See [[Architecture/AsyncPeer]] for the end-to-end sequence diagram across all four classes — this page focuses on `AsyncPeer`'s own role as coordinator rather than repeating that diagram.

## Notable leftover: `onSendComplete`

The field exists and has a public setter, but nothing in `sendMessageAsync` invokes it — that was true in the original monolithic class too, carried forward unchanged rather than silently fixed, since removing or wiring it up is a behavior change outside the scope of this split. Worth a [[Decisions]] entry or a quick fix on its own, separate from the PQC work.

## Why this class is safe to leave alone during migration

It has no knowledge of DH, ML-KEM, AES, or GCM by name — it only ever calls `session.getEncryptionKey()` and `session.isEncrypted()`, both of which keep their exact contract regardless of what algorithm sits behind `SessionManager`. The entire PQC migration should be able to land without a single line of this file changing.