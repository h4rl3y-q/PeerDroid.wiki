# AsyncPeer architecture

`com.h4rl3y.peerdroid.network.AsyncPeer`

Async, callback-driven wrapper around a raw TCP socket (`Socket`/`ServerSocket`) that handles connection setup, peer-ID exchange, key exchange, and encrypted message send/receive — all in one class. Unlike the layered target design in [[Architecture/Overview]] (UI → session manager → ratchet → CryptoUtils → transport), `AsyncPeer` currently bundles session management, crypto, and transport together as private inner classes. Worth keeping in mind for the PQC migration — see **Structural note** at the bottom.

## Responsibilities

- Accept or initiate a socket connection (`acceptConnectionAsync` / `connectToPeerAsync`)
- Exchange peer identifiers (`exchangePeerId`)
- Run key exchange and derive a symmetric key (`performKeyExchangeAsync`)
- Encrypt outgoing / decrypt incoming messages transparently
- Buffer incoming messages in a queue and dispatch them via callback
- Expose connection state and clean shutdown (`close`)

## Threading model

Three thread contexts are in play, coordinated through an `ExecutorService` (fixed pool of 4) and one dedicated daemon thread:

```mermaid
flowchart TD
    CT[Calling thread<br/>UI or app code] -->|submits work| EX[ExecutorService<br/>fixed pool, 4 threads]
    EX -->|acceptConnectionAsync<br/>connectToPeerAsync| SOCK[Socket setup]
    EX -->|performKeyExchangeAsync| KEX[Key exchange]
    KEX -->|spawns| LT[Listener thread<br/>daemon, blocking readLine]
    LT -->|decrypts, enqueues| Q[BlockingQueue&lt;String&gt;]
    LT -->|dispatches via| EX
    EX -->|onMessageReceived callback| CT
    EX -->|sendMessageAsync| SOCK
```

- **ExecutorService** handles every async entry point (`acceptConnectionAsync`, `connectToPeerAsync`, `performKeyExchangeAsync`, `sendMessageAsync`) and also dispatches received-message callbacks (`processMessageAsync`), so callback code never runs on the listener thread.
- **Listener thread** is a single dedicated daemon thread started once, after key exchange completes. It blocks on `in.readLine()` — no CPU use while idle — and exits when `running` is set false or the socket returns `null` (remote closed).
- **BlockingQueue** decouples the listener thread from consumers: `pollMessage()` lets calling code pull messages on its own schedule instead of only reacting to callbacks.

## Connection lifecycle

```mermaid
sequenceDiagram
    participant App as App code
    participant AP as AsyncPeer
    participant Sock as Socket
    participant Listener as Listener thread

    App->>AP: connectToPeerAsync(addr, port, cb)
    AP->>Sock: open socket, wrap in/out streams
    Sock-->>AP: connected
    AP-->>App: onConnected callback

    App->>AP: exchangePeerId()
    AP->>Sock: send "PEER_ID:..."
    Sock-->>AP: receive "PEER_ID:..."
    AP-->>App: returns remotePeerId

    App->>AP: performKeyExchangeAsync(onComplete)
    AP->>Sock: send DH public key
    Sock-->>AP: receive peer's DH public key
    AP->>AP: compute shared secret, SHA-256 → AES key
    AP->>Listener: startMessageListener()
    AP-->>App: onComplete callback

    loop while connected
        App->>AP: sendMessageAsync(msg)
        AP->>AP: CryptoUtils.encrypt (AES-256-GCM)
        AP->>Sock: write ciphertext
        Sock-->>Listener: incoming ciphertext
        Listener->>Listener: CryptoUtils.decrypt
        Listener->>Listener: enqueue + dispatch
        Listener-->>App: onMessageReceived callback
    end

    App->>AP: close()
    AP->>Sock: close socket
    AP->>Listener: join (up to 2s)
    AP->>AP: shutdown executor
```

## Crypto integration (as it stands today)

`AsyncPeer` embeds two private static inner classes rather than calling the standalone `CryptoUtils`/`KeyExchange` classes documented in [[Architecture/Overview]]:

| Inner class | What it does | State |
|---|---|---|
| `KeyExchange` | 1024-bit DH keypair + `KeyAgreement`, same as the standalone version | Same weaknesses as [[Security-Notes]] items 2 & 3 — no signature/authentication over the exchanged public key, not post-quantum |
| `CryptoUtils` | AES-256-GCM with a fresh 12-byte IV prepended to ciphertext | Already matches the fix in [[Security-Notes]] item 1 — this copy is **not** ECB, unlike the standalone `CryptoUtils` |

So this file is a step ahead on the symmetric side but not on key exchange — worth noting as a discrepancy: two different `CryptoUtils` implementations exist in the codebase (this GCM one, and the standalone ECB one), and they need to be reconciled into one class during migration, not left to drift independently.

## State exposed to callers

- `isConnected()` — socket open and connected
- `isEncrypted()` — key exchange has completed (`encryptionKey != null`)
- `getQueueSize()` — backlog of unread messages
- `waitForConnectionReady(timeoutMillis)` — polls until both I/O streams are live, to avoid a race between async connect and key exchange

## Structural note for the migration

Because `KeyExchange` and `CryptoUtils` live as private static inner classes here, swapping in ML-KEM-768/ML-DSA-65 and a ratchet means either:
- Rewriting these inner classes in place (keeps the monolithic shape), or
- Extracting `AsyncPeer` down to transport-only, and pulling session/crypto out into the standalone session-manager + ratchet layer from [[Architecture/Overview]] — the better long-term fit, since it removes the duplicate `CryptoUtils` problem above for free.

Candidate for a [[Decisions]] entry once you pick a direction.