# PeerDroid

Android P2P messenger over Wi-Fi Direct. **Not yet post-quantum secure** — that's the plan, not the current state.

## Status

Currently running classical Diffie-Hellman (1024-bit) key exchange with AES in ECB mode. Both are being replaced — see [[Security-Notes]] for the full list of why. Post-quantum migration (ML-KEM-768 + ML-DSA-65 + AES-256-GCM + Double Ratchet) is planned but not started in code yet.

## Start here

- New to the project? → [[Architecture/Overview]] (current, as-built architecture)
- Want to know exactly what's insecure right now and why? → [[Security-Notes]]
- Curious what this becomes? → target design discussed in chat, not yet written up as a page
- Wondering why something was built a certain way? → [[Decisions]]

## Stack at a glance — current, not target

| Layer | Choice today |
|---|---|
| Transport | Wi-Fi Direct (untrusted) |
| Key exchange | Diffie-Hellman, 1024-bit — no signature/authentication step |
| Signatures | None |
| Symmetric cipher | AES, ECB mode (default `Cipher.getInstance("AES")`) — no IV, no auth tag |
| Ratchet | None — single static key per session |
| Crypto provider | Default JCA |

None of this is post-quantum, and several pieces (ECB mode, unauthenticated DH) are weak even against a classical attacker today. Don't treat this table as the security model — treat [[Security-Notes]] as the security model.

## Known open questions

See [[Security-Notes]] — kept current, not aspirational. Everything listed there is unresolved right now, in the code as it exists.

## Package layout

```
com.h4rl3y.peerdroid.crypto
└── KeyExchange.java     — Diffie-Hellman, 1024-bit

com.h4rl3y.peerdroid.crypto
└── CryptoUtils.java     — AES/ECB encrypt/decrypt
```

Package naming is inconsistent between the two classes — tracked in [[Security-Notes]], not yet resolved.

## Contributing / working on this repo

- This wiki documents what's actually in the codebase, not the roadmap — if a page says something is fixed, it should be fixed.
- New non-obvious design call? Add a page under [[Decisions]] before merging, not after.
- GitHub: [[fl4nk3r-h](https://github.com/fl4nk3r-h)]