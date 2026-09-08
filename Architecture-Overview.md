# Architecture overview — current state

Documents the encryption architecture **as it exists today**. This is the pre-migration baseline — see [[Security-Notes]] for what's wrong with it and why each piece is being replaced.

## Components

| Class | Package | Role |
| --- | --- | --- |
| `KeyExchange` | `com.h4rl3y.peerdroid.crypto` | Establishes a shared secret between two peers via Diffie-Hellman |
| `CryptoUtils` | `com.h4rl3y.peerdroid.crypto` | Encrypts/decrypts messages with AES, keyed from the shared secret |

*(see [[Security-Notes]] item 6.)*

## Session flow

```mermaid

sequenceDiagram

    participant A as Peer A

    participant B as Peer B

    A->>A: Generate DH keypair (1024-bit)

    A->>B: Send Base64 public key

    B->>B: Generate DH keypair (1024-bit)

    B->>A: Send Base64 public key

    A->>A: keyAgreement.doPhase(B pub) → shared secret

    B->>B: keyAgreement.doPhase(A pub) → shared secret

    Note over A,B: Both now hold the same raw DH shared secret

    A->>A: SHA-256(secret) → AES key

    B->>B: SHA-256(secret) → AES key

```

## What each piece actually does

**Key exchange** (`KeyExchange.java`)

- `initializeDiffieHellman()` generates a 1024-bit DH keypair and initializes a `KeyAgreement` on construction.

- `getPublicKeyString()` exposes the local public key, X.509-encoded and Base64-wrapped, for sending to the peer over Wi-Fi Direct.

- `generateSharedSecret(otherPublicKeyString)` decodes the peer's public key and runs `KeyAgreement.doPhase(..., true)` to complete the exchange, then `generateSecret()` for the raw shared secret bytes.

- No signing, no identity binding — whatever public key arrives is trusted at face value.

**Message encryption** (`CryptoUtils.java`)

- `getKeyFromString(keyString)` hashes the shared secret with SHA-256 to get a consistent 32-byte AES key.

- `encrypt` / `decrypt` use `Cipher.getInstance("AES")`, which defaults to ECB mode with no IV and no authentication tag.

- `generateKey()` / `generateKey()`-style random key generation exists as a separate path, unused by the DH flow above.

## What this architecture provides

- Confidentiality against a **passive** eavesdropper on the Wi-Fi Direct link, assuming the DH exchange itself isn't broken.

## What this architecture does not provide

- No resistance to a quantum adversary (DH is broken by Shor's algorithm).

- No resistance to an **active** MITM during the handshake (nothing authenticates the exchanged public keys).

- No message integrity (ECB mode has no authentication tag — tampering isn't detected).

- No forward secrecy (one static key for the whole session; compromise exposes everything encrypted under it).

Full breakdown of each gap → [[Security-Notes]].

## Where this fits in the app

```mermaid

flowchart TD

    UI[UI layer] --> SM[KeyExchange<br/>DH, 1024-bit]

    SM --> CU[CryptoUtils<br/>AES/ECB, no IV]

    CU --> WD[Wi-Fi Direct socket]

```

This is the shape being replaced. The target architecture (ML-KEM-768 + ML-DSA-65 + AES-256-GCM + Double Ratchet) will be documented separately once migration work starts.