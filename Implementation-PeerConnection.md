# PeerConnection — design doc

`com.h4rl3y.peerdroid.network.PeerConnection`

Owns the raw TCP socket and text streams. Has zero awareness of encryption or message semantics beyond the peer-ID handshake line — pure transport.

## Responsibilities

- Accept or initiate a socket connection
- Wrap the socket in `PrintWriter`/`BufferedReader`
- Exchange peer identifiers before any crypto happens
- Expose the reader/writer to collaborators without exposing the socket itself
- Report connection readiness and handle teardown

## Public API

| Method | Purpose |
|---|---|
| `acceptConnectionAsync(executor, onConnected, onError)` | Listen and accept, off the calling thread |
| `connectToPeerAsync(executor, address, port, onConnected, onError)` | Initiate a connection, off the calling thread |
| `exchangePeerId()` | Blocking — send local ID, read remote ID |
| `sendLine(String)` | Write one line (handshake or ciphertext) |
| `getReader()` | Expose the `BufferedReader` for `SessionManager`/`MessageListener` |
| `isConnected()` | Socket open and connected |
| `waitForReady(timeoutMillis)` | Poll until streams are live |
| `close()` | Close socket + streams |

## State diagram

```mermaid
stateDiagram-v2
    [*] --> Created: constructor (binds ServerSocket)
    Created --> Connecting: connectToPeerAsync()
    Created --> Listening: acceptConnectionAsync()
    Connecting --> Connected: socket opens
    Listening --> Connected: socket accepted
    Connected --> IdExchanged: exchangePeerId()
    IdExchanged --> Closed: close()
    Connected --> Closed: close()
    Connecting --> Closed: onError
    Listening --> Closed: onError
    Closed --> [*]
```

## Threading

Both async entry points submit their blocking call (`serverSocket.accept()` or `new Socket(...)`) to the caller-supplied `ExecutorService` — `PeerConnection` doesn't own or create threads itself, which is why the same executor can be shared across `PeerConnection`, `SessionManager`, and message dispatch without contention surprises.

## Who depends on this

- `SessionManager` — calls `sendLine()` and `getReader()` during the handshake
- `MessageListener` — reads from `getReader()` in its receive loop
- `AsyncPeer` — calls everything else (lifecycle, peer ID, close)

## What would need to change for a second transport

Nothing outside this class. A hypothetical `BluetoothConnection` implementing the same shape would slot in without `SessionManager` or `MessageListener` noticing, since neither holds a reference to the socket — only to the reader/writer contract.