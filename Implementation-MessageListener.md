# MessageListener — design doc

`com.h4rl3y.peerdroid.network.MessageListener`

The daemon receive thread and message queue. Deliberately the least "smart" of the four classes — it knows how to read lines, decrypt them, and hand them off, and nothing more.

## Responsibilities

- Run a single daemon thread that blocks on `reader.readLine()`
- Decrypt each incoming line with a `SecretKey` supplied at `start()`
- Buffer decrypted messages in a `BlockingQueue`
- Dispatch each message to `onMessageReceived` via the shared executor (never on the listener thread itself)
- Detect clean remote disconnect (`readLine()` returns `null`) and report it as an error

## Public API

| Method | Purpose |
|---|---|
| `start(label, reader, key, dispatchExecutor, onMessageReceived, onError)` | Starts the daemon thread; no-op if already running |
| `stop()` | Signals shutdown, joins the thread (up to 2s) |
| `pollMessage()` / `pollMessage(timeout, unit)` | Pull a buffered message |
| `getQueueSize()` | Current backlog |

## Receive-loop flow

```mermaid
flowchart TD
    Start([reader.readLine blocks]) --> Line{Line received?}
    Line -->|null - remote closed| Closed[running=false<br/>onError CONNECTION_CLOSED]
    Line -->|line arrives| Decrypt{key present?}
    Decrypt -->|yes| Try[CryptoUtils.decrypt]
    Decrypt -->|no| Plain[use line as-is]
    Try -->|success| Queue
    Try -->|exception| ErrCb[onError callback] --> Start
    Plain --> Queue[messageQueue.put]
    Queue --> Dispatch[dispatchExecutor.execute]
    Dispatch --> Cb[onMessageReceived callback]
    Cb --> Start
```

## Why decryption failures don't stop the loop

A single bad/corrupt line calls `onError` and `continue`s back to the top of the loop rather than terminating the thread — one malformed or tampered message shouldn't take down the whole receive path. This is also why AES-GCM's authentication tag matters here specifically: a tampered ciphertext throws during `doFinal()` and gets caught right here, rather than silently producing garbage plaintext (which is what the ECB-mode `CryptoUtils` elsewhere in the codebase would do instead — see [[Security-Notes]] item 1).

## Threading

- **Listener thread**: one per `MessageListener`, daemon, named `"<peerId>-listener"`. Only does blocking I/O and decryption — no callback execution happens on it.
- **Dispatch**: every `onMessageReceived` invocation goes through the caller-supplied executor, so a slow or misbehaving callback can't stall the next `readLine()`.

## Dependency direction

`MessageListener` depends only on `java.io` and `crypto.CryptoUtils` — it has no reference to `PeerConnection` or `SessionManager` as types, only to the `BufferedReader` and `SecretKey` values it's handed. This is what makes it immune to the PQC migration: whatever `SessionManager` ends up deriving a key with, this class is unaffected.