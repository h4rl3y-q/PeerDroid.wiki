# PeerDroid

Android P2P messenger over Wi-Fi Direct, post-quantum secure by design.

## Status
In development — crypto layer migration from ECDH → ML-KEM-768/ML-DSA-65 in progress.

## Start here
- New to the project? → [[Architecture/Overview]]
- Working on the handshake? → [[Protocol/Handshake]]
- Working on the ratchet? → [[Protocol/Double-Ratchet]]
- Wondering why something was built a certain way? → [[Decisions]]

## Stack at a glance
| Layer | Choice |
|---|---|
| Transport | Wi-Fi Direct (untrusted) |
| Key exchange | ML-KEM-768 |
| Signatures | ML-DSA-65 |
| Symmetric cipher | AES-256-GCM |
| Ratchet | Double Ratchet (symmetric chain, periodic KEM re-key) |
| Crypto provider | BouncyCastle (bcprov-jdk18on) |

## Known open questions