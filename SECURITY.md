# Security Policy

## Reporting a vulnerability

Email **security@ochk.io** with:

- A clear description of the issue and the affected component.
- Reproduction steps (proof-of-concept preferred; minimal test vector is fine).
- Your assessment of impact: what can an attacker do, under what assumptions?
- Whether you want credit when we publish the fix.

We aim to reply to every report within 30 days. We can't promise a time to a fix yet. Do not file public GitHub issues for suspected vulnerabilities.

## Scope

This document covers the **OC Lock v2 protocol specification** in this repository. The reference implementation lives in [`orangecheck/oc-packages`](https://github.com/orangecheck/oc-packages); report issues in it to `security@ochk.io` too. The hosted reference web client at [lock.ochk.io](https://lock.ochk.io) is closed-source; report web-client security issues via `security@ochk.io`.

## Threat model

### What OC Lock protects

- **Confidentiality of the payload** against anyone who isn't the addressed recipient. Only holders of a `device_sk` listed in `recipients[]` can derive the content key.
- **Authenticity of the sender** against forgery. The BIP-322 signature in `sig.value` binds the envelope id to the sender's Bitcoin address. A forged envelope would require the sender's private key.
- **Binding between device pubkey and Bitcoin identity.** The `binding_sig` inside each device record proves the device_pk is authorized by the holder of the Bitcoin address. Implementations MUST verify this signature before encrypting (see §3.3 of [SPEC.md](./SPEC.md) and the compliance checklist in §10).
- **Tamper-evidence of envelope contents.** The envelope `id` commits to the canonical bytes with `id` and `sig.value` emptied (SPEC §5), and the sender signature commits to the id, so changing any field the id covers fails the id check or, with the id recomputed, the signature. A chat envelope's id also leaves out `recipients[]`, so a holder MAY re-wrap it and the id, signature and ciphertext stay valid (SPEC §4.5).

### What OC Lock does not protect

- **Metadata privacy on the wire.** `from.address`, `recipients[*].address`, `hint`, `payment.address`, `created_at`, and `expires_at` are all plaintext. If the envelope leaves your device, observers learn who sent it, to whom, when, and any hint you chose to include. For metadata privacy, redact the addresses and use out-of-band delivery to known recipients.
- **Forward secrecy (per message).** Compromise of a device secret lets the attacker decrypt every past envelope addressed to that device. Device-key rotation gives *coarse* forward secrecy, but no per-message ratchet.
- **Post-quantum confidentiality.** X25519 and secp256k1 both break under a sufficiently large quantum computer. There is no PQ layer in v2.
- **Denial of service on Nostr.** A hostile relay set can refuse to publish or return your device record. You can self-host or publish to a wider relay set to mitigate. And since a sender seals only when no relay it queried was cut off (SPEC §3.5), anyone, not only a hostile relay set, can make every sender to an address fail with `E_RELAY_UNREACHABLE` by flooding one relay with events under that address's device-record tag, valid records or not, until the read is cut off. This cost is accepted: a sender that cannot tell whether a device was revoked does not seal to it.
- **Sender anonymity.** `from.address` is plaintext. If you want anonymity, sign from a fresh address — but you lose the identity binding.
- **Relay trust in payment mode.** Payment-gated vaults hand the content key to a named relay until a Bitcoin transaction is observed. A malicious relay can refuse to release, leak the wrapped key, or collude with the sender. Payment mode is opt-in and the relay URL is always visible.

### Assumptions the protocol makes

- **Bitcoin's security model holds.** ECDSA / Schnorr over secp256k1 remains unforgeable at current parameter sizes.
- **BIP-322 is implemented correctly** by both signing and verifying clients. Implementations should pin a verifier to a version known to handle each address type in SPEC §2 (P2WPKH, P2SH-P2WPKH, P2TR, P2PKH). `@orangecheck/bip322`, the verifier the reference packages use, checks a P2TR signature on the key path only and does not check P2WSH.
- **The recipient's browser (or runtime) isn't compromised.** Device secret keys live in untrusted territory by design; if the recipient's device is hostile, all bets are off.
- **Randomness is strong.** `crypto.getRandomValues` / CSPRNG is used for every nonce and ephemeral keypair. Weak randomness on a sender breaks confidentiality against passive observers.

## Normative compliance requirements

These are cryptographic correctness conditions that conforming implementations MUST satisfy:

1. **Verify `binding_sig` before using a device record.** Implementations MUST verify `binding_sig`, BIP-322 simple or legacy BIP-137 by its bytes (SPEC §3.3), over the `binding_statement` as `event.content` holds it, or over that text without its final LF when it ends in exactly one, and no other text (SPEC §3.3), against the claimed `address` and refuse to encrypt when verification fails. Failure to do this lets a hostile relay substitute an attacker's `device_pk` for the real one.
2. **Verify `sig.value` before trusting envelope contents.** A client MAY skip it only when the sender is itself (SPEC §4.3 step 2), and a client that skips it MUST NOT present `from.address` as the authenticated sender, nor treat a `from.address` equal to its own as proof that it sent the envelope.
3. **Never reuse AEAD nonces with the same key.** `content_key` is fresh per envelope and `nonce_ct` is fresh random 12 bytes. Per-recipient `nonce_kek` is also fresh random.
4. **Zeroize intermediate key material.** `content_key`, `shared`, and `kek` MUST be wiped after use. (JS implementations are best-effort; V8 may retain copies.)
5. **Seal only to live binds.** Apply every revocation whose `binding_sig` verifies for its address, from any relay and carried by any Nostr key, by signed timestamps ([SPEC §3.5](./SPEC.md#35-rotation-and-revocation)). A revocation that does not verify retires nothing. A relay's answer that stopped at a full page is not an answer, so page each relay's answer to the end before a revocation's absence counts. A sender that checks key holders seals to no bind of an address OC Attest KEY-HOLDER.md §8 refuses or could not read (SPEC §3.5).
6. **Enforce `expires_at`** on the receiving side.
7. **Use the canonical form** per [SPEC §5](./SPEC.md#5-canonicalization) for id computation and signature domains. Recipients MUST be sorted by `device_id` ascending.

## Known cryptographic caveats

- **Signature malleability.** BIP-322 signatures for Schnorr-based addresses are non-malleable. ECDSA signatures (legacy P2PKH) are technically malleable but the envelope id is bound into the signed message, so malleated re-issues would still need the sender's private key.
- **Nonce randomness relies on the platform.** Browsers and Node expose `crypto.getRandomValues` backed by the OS CSPRNG. If a sender's runtime is broken (e.g., a buggy embedded browser), ciphertexts may be predictable.
- **No side-channel guarantees.** JavaScript crypto libraries (including `@noble/*`) make best-effort constant-time operations, but a hostile host can time them anyway.

## Dependency posture

The reference implementation intentionally depends on a narrow set of audited libraries:

| Package | Purpose |
|---|---|
| `@noble/curves` | X25519, secp256k1 Schnorr |
| `@noble/hashes` | SHA-256, HKDF, PBKDF2 |
| `@noble/ciphers` | AES-256-GCM |

BIP-322 *verification* in the web client uses the `bip322-js` package, which transitively depends on the `elliptic` library. `elliptic` has known low-severity timing channels in ECDSA (npm advisory 1112030). Our use is verification-only and signatures are bound to BIP-322 message domain, so the risk is limited to signature-check timing; we accept this in the v2 baseline and plan to migrate to a `@noble`-based BIP-322 verifier when one is available.

## Report a protocol-level concern

If you believe a clause of the specification itself is unsound (as opposed to a bug in an implementation), email security@ochk.io with subject line prefix `[protocol]`. Protocol-level concerns may trigger a spec revision; we version the spec strictly (§9).
