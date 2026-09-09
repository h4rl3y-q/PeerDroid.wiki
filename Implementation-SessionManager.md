# SessionManager — design doc

`com.h4rl3y.peerdroid.network.SessionManager`

Runs the handshake over an already-connected `PeerConnection` and produces the symmetric key everything else encrypts with. This is the single point of contact with the key-exchange algorithm — the class the PQC migration actually touches.

## Responsibilities

- Hold the local `KeyExchange` instance (currently DH, planned ML-KEM-768)
- Send the local public key, read the peer's
- Derive the shared secret and turn it into an AES key
- Expose the resulting `SecretKey` to `AsyncPeer` and `MessageListener`

## Public API

| Method | Purpose |
|---|---|
| `performKeyExchangeAsync(executor, connection, onComplete, onError)` | Runs the full handshake off the calling thread |
| `getEncryptionKey()` | Returns the derived key, or `null` before handshake completes |
| `isEncrypted()` | Whether a key has been derived yet |

## Handshake sequence

```mermaid
sequenceDiagram
    participant SM as SessionManager
    participant PC as PeerConnection
    participant KE as KeyExchange
    participant CU as CryptoUtils

    SM->>KE: getPublicKeyString()
    KE-->>SM: local public key
    SM->>PC: sendLine(local public key)
    PC-->>SM: getReader().readLine() → peer public key
    SM->>KE: getSharedSecretString(peer public key)
    KE-->>SM: shared secret (Base64)
    SM->>CU: getKeyFromString(shared secret)
    CU-->>SM: SecretKey (AES)
    SM->>SM: store as encryptionKey
```

Note the asymmetry already flagged in [[Security-Notes]]: nothing here signs the exchanged public key, so an active attacker can substitute their own key transparently. That gap doesn't move when DH becomes ML-KEM — an ML-DSA-65 signature step needs to be added into this same sequence, not assumed to come along for free with the algorithm swap.

## Dependency direction

```mermaid
flowchart LR
    SM[SessionManager] --> PC[PeerConnection]
    SM --> KE[crypto.KeyExchange]
    SM --> CU[crypto.CryptoUtils]
    ML[MessageListener] -.reads.-> SM
    AP[AsyncPeer] -.reads.-> SM
```

`SessionManager` depends outward on `PeerConnection` and the crypto package; nothing depends inward on its internals except through `getEncryptionKey()`/`isEncrypted()`.

## What changes for the PQC migration

- Swap the `KeyExchange` field's type/implementation to wrap ML-KEM-768 encapsulation/decapsulation.
- Add an ML-DSA-65 identity keypair and a signing step around the public-key exchange (new logic in this class, not a drop-in replacement — the current sequence has no signature step to swap out).
- `getEncryptionKey()`/`isEncrypted()` contracts stay identical, so `PeerConnection` and `MessageListener` need zero changes.