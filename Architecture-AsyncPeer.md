# AsyncPeer architecture — package overview

`com.h4rl3y.peerdroid.network` — previously one monolithic `AsyncPeer` class, now split into four collaborators. Each has its own design doc with full diagrams:

- [[Implementation/PeerConnection]] — raw socket lifecycle
- [[Implementation/SessionManager]] — handshake + key derivation
- [[Implementation/MessageListener]] — receive thread + message queue
- [[Implementation/AsyncPeer]] — facade wiring the above together

This page is the map between them.

## Composition

```mermaid
classDiagram
    class AsyncPeer {
        -PeerConnection connection
        -SessionManager session
        -MessageListener listener
        -ExecutorService executorService
        +acceptConnectionAsync()
        +connectToPeerAsync()
        +performKeyExchangeAsync()
        +sendMessageAsync()
        +pollMessage()
        +close()
    }
    class PeerConnection {
        +acceptConnectionAsync()
        +connectToPeerAsync()
        +exchangePeerId()
        +sendLine()
        +getReader()
        +close()
    }
    class SessionManager {
        -KeyExchange keyExchange
        -SecretKey encryptionKey
        +performKeyExchangeAsync()
        +getEncryptionKey()
        +isEncrypted()
    }
    class MessageListener {
        -BlockingQueue~String~ messageQueue
        -Thread listenerThread
        +start()
        +stop()
        +pollMessage()
    }
    class CryptoUtils {
        <<crypto package>>
        +encrypt()
        +decrypt()
        +getKeyFromString()
    }
    class KeyExchange {
        <<crypto package>>
        +getPublicKeyString()
        +getSharedSecretString()
    }

    AsyncPeer *-- PeerConnection
    AsyncPeer *-- SessionManager
    AsyncPeer *-- MessageListener
    AsyncPeer ..> CryptoUtils : encrypt (send)
    SessionManager ..> KeyExchange : handshake
    SessionManager ..> CryptoUtils : getKeyFromString
    MessageListener ..> CryptoUtils : decrypt
```

Only `SessionManager` and `KeyExchange` know anything about the shape of the handshake — that's the isolation the split was for. `PeerConnection` and `MessageListener` have no crypto-algorithm awareness at all.

## Who calls whom, over the connection's lifetime

```mermaid
sequenceDiagram
    participant App as App code
    participant AP as AsyncPeer
    participant PC as PeerConnection
    participant SM as SessionManager
    participant ML as MessageListener

    App->>AP: connectToPeerAsync / acceptConnectionAsync
    AP->>PC: connectToPeerAsync / acceptConnectionAsync
    PC-->>AP: onConnected
    AP-->>App: onConnected

    App->>AP: exchangePeerId()
    AP->>PC: exchangePeerId()

    App->>AP: performKeyExchangeAsync(onComplete)
    AP->>SM: performKeyExchangeAsync(executor, connection, ...)
    SM->>PC: sendLine(publicKey), getReader()
    SM->>SM: derive encryptionKey
    SM-->>AP: onComplete
    AP->>ML: start(reader, encryptionKey, ...)
    AP-->>App: onComplete

    loop messages
        App->>AP: sendMessageAsync(msg)
        AP->>SM: getEncryptionKey()
        AP->>PC: sendLine(ciphertext)
        PC-->>ML: incoming line (via reader)
        ML-->>App: onMessageReceived
    end

    App->>AP: close()
    AP->>ML: stop()
    AP->>PC: close()
```

## Why this shape

- `PeerConnection` never imports anything from `com.h4rl3y.peerdroid.crypto` — it can be reused for a future transport variant without dragging crypto assumptions along.
- `SessionManager` is the only class that changes when DH becomes ML-KEM-768 — everything downstream just asks it for a `SecretKey`, doesn't care how it got one.
- `MessageListener` doesn't care who derived the key or how — it just decrypts with whatever `SecretKey` it's handed at `start()`.
- `AsyncPeer` itself has almost no logic left — it's wiring, which is exactly what makes it safe to leave alone during the crypto migration.