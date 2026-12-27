# Changelog

All notable changes to the OC Lock protocol and reference SDK.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed — 2026-12-27

- **§4.5 and §4.6 (OC Chat).** They name what they describe. OC Chat adds three kinds: `chat-channel` ships with v1 channels, and `chat` and `chat-seal` are the upgrade target for direct messages. An OC Chat v0 direct message is an `"identity"` envelope with base addressing whose seal timelocks to a drand round inside the ciphertext, so it re-wraps nothing. The no-"trustless" rule covers both seals. No wire change.
- **PROTOCOL Flow 4; SECURITY's guarantees and compliance list; WHY principle 2.** The companion files say what the spec says: a self-vault has one `recipients[]` entry per live device (§3.6); the id leaves out `sig.value`, and a chat envelope's id leaves out `recipients[]` too (§4.5, §5); a client MAY skip sender verification only for its own envelopes (§4.3 step 2); the sender's wallet signs each envelope (§4.2 step 6); the checklist is §10. Non-normative.
- **LIFECYCLE §1.2 (replacement) and §2 (compliance summary).** The notes say what §3.5, §4.5 and §5 say: the `id` empties `id` and `sig.value`, and for the chat kinds `recipients[]`, so a chat envelope can be re-wrapped under its id, and only what the id covers cannot be replaced; a revocation is dated no earlier than the revoker's clock and the binds it holds; a sender must not seal to a bind that is not live yet, which allows the skew §3.5 rule 4 names; reading a device's records again before reporting it revoked is a SHOULD. No envelope, id, signature or vector change.

### Changed — 2026-12-18

- **§3.5, the key holder's read floor**: a reader that checks key holders reads `A`'s key-holder records to the read floor of OC Attest `KEY-HOLDER.md` §7, no longer the device records' floor. Key records carry a write quorum of their own, three (`KEY-HOLDER.md` 1.1.0 §9), so that floor is three of five. Device records, binds and revocations keep §3.3's write quorum of 2 and §3.5's floor of four of five. §4.3 step 2 and §4.4's relay sign-in apply §3.5's key-holder step, so they read to the new floor too. No canonical-byte, id, signature or vector change.

### Changed — 2026-12-11

- **§8, what the vectors fix**: the byte-for-byte MUST names what its next sentence calls canonicalization determinism: the same canonical bytes (§5), and so the same `id` and `envelope_id_draft`, from the same envelope fields. Sealing draws random values (§4.2) that no vector fixes, so no vector reproduces a seal; §8 and `test-vectors/README.md` now say a sealer is tested by opening what it seals and recomputing its `id`. No vector changes. Clarification; nothing a client MUST do changes.
- **§8, test vectors**: names this repository's `test-vectors/` directory, what its envelope and device-binding files hold, and its README as the statement of what each file checks. Non-normative; nothing a client MUST do changes.

### Changed — 2026-12-09

- **Reference relay set** (§3.3): names `nostr-01.yakihonne.com` in place of `nostr.oxtr.dev`, as `@orangecheck/nostr-core` 0.8.4 and 0.9.1's default set does and the reference app now uses. Non-normative; nothing a client MUST do changes.

## [2.7.0] — 2026-12-02 — the key holder

**Minor release. No envelope, statement or canonicalization change.** A reader that does not check key holders gives the same result as 2.6.0.

### Added — 2026-11-30

- **§3.5, §4.3 step 2, §4.4 step 1, the key holder (optional).** A reader
  MAY judge an address's binds under OC Attest `KEY-HOLDER.md` 1.0 §8, reading
  the address's key-holder records from the relays it
  queries for its device records, to the same read floor. A bind carries no
  evidence of when it was signed, so every bind of the address gets one
  verdict. Refused: no bind is live and a sender reports the new
  `E_KEY_HOLDER_REFUSED`. Unread: no bind is live yet and a sender reports
  the new `E_KEY_HOLDER_UNREAD`, never a refusal. A revocation is not
  judged: it only ends what its signer granted. The same judgement of an
  envelope's sender leaves the envelope readable and its sender
  unauthenticated, and a payment relay accepts no sign-in it refuses or
  leaves unread. A reader that skips the step MUST NOT report a key holder
  as checked, and it becomes a MUST at this spec's next major. Additive: no
  result a reader gave before changes. §3.3, §6, §7.2, §10 and SECURITY say
  the same. Vectors `device-binding/k01-key-holder.json` and
  `v05-sender-key-holder.json`.

## [2.6.0] — 2026-11-23 — a record carries the bytes its binding_sig covers

**Minor release. No envelope, statement or canonicalization change.**

- **§3.2, §3.3, §3.5 signed text** (2026-11-22). Some wallets trim the text
  before they sign it, which drops the statement's final LF. A publisher
  writes as `event.content` exactly the bytes its `binding_sig` covers, so
  such a record's content has no final LF, and a reader MUST NOT refuse a
  record for that. A reader accepts a `binding_sig` over `event.content` or,
  when it ends in exactly one LF, over it without that LF, and over no other
  text, and still reads every field from `event.content`. OC Attest 2.2.0
  SPEC §4.1 states the same reading rule for attestations and bonds. SECURITY
  and the §10 checklist say the same. Vector
  `device-binding/s01-signed-without-final-lf.json` holds the `b01` bind and
  the `r01` revocation signed without the final LF under content that keeps
  it, and five records signed over other texts. Vector
  `device-binding/s02-content-without-final-lf.json` holds the same bind and
  revocation written as the bytes they sign, two records whose signature
  covers a final LF their content lacks, and the `b01` bind under content
  with a second LF. `test-vectors/generate-s01.mjs` and `generate-s02.mjs`
  rebuild them byte for byte. Reference implementation:
  `@orangecheck/lock-device` 0.9.0. A 2.5 reader that verifies
  `event.content` as written, as `@orangecheck/lock-device` 0.8.0 does,
  reads records written the new way. A reader that requires the final LF
  must update before it honours such a revocation.
- **§3.3 signature schemes** (2026-11-22). A reader checks a `binding_sig`
  as OC Attest 2.2.0 SPEC §4 checks a signature: exactly 65 bytes is a
  legacy BIP-137 signature, which verifies when the key it recovers derives
  the address, whatever its header's address-type flag says, and anything
  else is BIP-322 simple. The verifiers the reference clients pass to
  `@orangecheck/lock-device` already read a signature this way. SECURITY and
  the §10 checklist say the same. Vector
  `device-binding/s03-bip137-binding-sig.json` holds the `b01` bind and the
  `r01` revocation signed that way, a bind whose BIP-137 signature has a
  high S, which a reader accepts because BIP-137 is not held to a low S, and
  three signatures that do not verify: BIP-137 by another key, BIP-137 with
  header 43, and the `b01` bind's BIP-322 simple signature with a high S,
  which OC Attest 2.2.0 SPEC §4 refuses; `test-vectors/generate-s03.mjs`
  rebuilds it byte for byte.

## [2.5.0] — 2026-11-21 — a revocation's absence needs complete relay reads

**Minor release. No envelope, statement or canonicalization change.**

The first two items are errata: they align §4 and §5 with vectors v01–v04 and the reference lock-core. The earlier wording that removed `sig` (§4.1, step 5) computed a different id than the vectors do, so an implementation written from it should check its ids against v01–v04.

- **§4.2, §4.3, §5 AAD form** (2026-11-11). The content AAD is the raw
  32-byte `envelope_id_draft` digest, never its hex, and the key-wrap AAD is
  the UTF-8 bytes of `device_id`, as lock-core passes them. §5 says `id` is a
  different hash, written as hex, that never feeds the AEAD. v01–v04 open that
  way and not with the hex.
- **§4.1, §4.2, §4.5, §5 id and AAD bytes** (2026-11-11). They name the fields
  the reference lock-core and vectors v01–v04 set to `""`: `id` and
  `sig.value` for the id; those plus `ciphertext` and each
  `recipients[*].wrapped_key` for the AAD, with `sig.alg` `"bip322"` and
  `sig.pubkey` the sender's address. The earlier wording removed `sig` (§4.1,
  step 5), excluded fields (step 3) or set `sig={}` (§5), and none of those
  matches a vector. Step 3 says it runs after step 4, whose recipient entries
  the AAD covers. §4.5's chat bullets match OC Chat SPEC §3. §5 says both
  hashes include the final LF. `test-vectors/README.md` shows the fields
  v01–v04 carry and the checks they support.
- **§2, SECURITY** (2026-11-11). §2 names P2SH-P2WPKH among identity
  addresses, as the BIP-322 verifier takes it. SECURITY's BIP-322 row names
  the same four types and says `@orangecheck/bip322` checks P2TR on the key
  path and not P2WSH.
- **Reference relay set** (§3.3): names `nostr.mom` in place of `relay.damus.io`, as `@orangecheck/nostr-core` 0.8.2's default set does and the reference app now uses. Non-normative; nothing a client MUST do changes.
- **`PROTOCOL.md` Flow 2.** The release request carries
  `{ envelope_id, unlock_address, tx_proof }`, as SPEC §4.4 has it, not
  `{ envelope_id, tx_id }`.
- **`SPEC.md` §11.** OC Chat claims kinds 30110–30115, not 30110–30112:
  30114 is its directory, and 30113 and 30115 are reserved. The line now
  names OC Chat's §14 as the source for those kinds and the public family
  registry in place of a workspace file readers cannot open.
- **`SPEC.md` §7.5.** A verifier of an envelope sealed by an OC Agent under a
  `lock:seal` or `lock:chat` delegation takes each recipient from the
  envelope's `recipients[]`, never from the agent action's `scope_exercised`;
  a recipient checks `mime` and the byte limits against the plaintext.
- **`SPEC.md` §3.5.** A cut-off read is not an answer. A reader pages each
  relay's answer for an address's device records with `until` until a page
  comes back short; a relay whose read stopped at a full page, or that stopped
  answering, does not count toward the answers it requires before a
  revocation's absence counts. A sender left without enough complete answers
  reports `E_RELAY_UNREACHABLE` (§6).
- **`SPEC.md` §3.5.** A reader verifies each event under NIP-01 before it
  merges or deduplicates what relays returned for an address, and drops one
  that fails, so a relay serving junk under another record's event id cannot
  displace that record. The check is on the Nostr wrapper, never on which key
  carries a record.
- **`SPEC.md` §3.3, §3.5.** A client keeps publishing a device record until at
  least two of the relays readers ask, each asked alone, serve back a copy
  that verifies (every one, when they ask fewer than two), and reports the
  device as set up or revoked only then. The answers §3.5 requires before a
  revocation's absence counts are now a number: the read floor, the number of
  relays queried, less 2, plus 1, and never fewer than one (four of five),
  with none of them cut off; a cut-off relay leaves the result unchecked,
  never "no revocation".
- **`SPEC.md` §6, `SECURITY.md`.** `E_RELAY_UNREACHABLE` also covers a relay
  cut off. The denial-of-service item names the cost this accepts: anyone who
  floods one relay with events under an address's device-record tag, valid
  records or not, can stop every sender to that address.

## [2.4.0] — 2026-10-24 — a revocation is read from its signed statement

**Minor release. No envelope, statement or canonicalization change; publishers are unchanged.**

### Changed
- **`SPEC.md` §3.3, §3.5.** A reader takes a revocation's address and `device_id` from its signed statement. It MUST NOT reject a revocation whose `binding_sig` verifies because its `addr`, `device_id` or `device_pk` tag is missing or says something else, or because of its `d` tag. The §3.3 tag rules apply to binds, whose fields a reader uses. Publishers still write every §3.3 tag, with `["device_pk", "revoked"]`.
- **`SPEC.md` §3.5.** A revocation that verifies but signs no readable `revoked_at` retires every bind of its device, whatever that bind's `created_at`. A revocation signs no `created_at`, and `event.created_at` does not stand in, since whoever republishes the event sets it. A revoker MUST still sign `revoked_at`.
- **`SPEC.md` §10** says the same.

### Added
- **Test vector `device-binding/r03-revocation-read-from-statement.json`**: the `r01` revocation under two sets of odd tags (only `d` and `binding_sig`; another address's `d`, `addr` and `device_id` and a live-looking `device_pk`), and a revocation of the `b01` device that signs no `revoked_at`, with the binds left live in five combinations.

Reference implementation: `@orangecheck/lock-device` 0.7.0 (`parseDeviceEvent`, `liveDevices`).

## [2.3.0] — 2026-10-23 — v2 records stop naming an inbox

**Minor release. No envelope, statement or canonicalization change; sealing and decryption are unchanged.**

### Changed
- **`SPEC.md` §3.4.** From 2027-01-21T00:00:00Z by the verifier's clock, a v2 device record authorizes no Nostr key; only a v3 record's signed `nostr_pk` is a device's inbox. Before that instant the 2.2 rule applies. A v2 bind stays live for sealing to its `device_pk`, so a device whose binds are all v2 still receives envelopes, by link rather than at a Nostr inbox.
- **`SPEC.md` §3.4, re-binding.** A client holding a live v2 device's secret SHOULD publish a v3 statement for the same address, `device_id` and `device_pk`, under the key derived from the device secret. The re-bind MUST carry the v2 statement's `created_at`, so a revocation of the device retires it too. It replaces the v2 record at relays that hold both. A client SHOULD offer it for its own v2 devices and say when v2 stops naming an inbox.
- **`SPEC.md` §10** gains the inbox and re-bind row.

### Added
- **Test vector `device-binding/a01-v2-sunset.json`**: a v2 bind of a device, the same record carried by another key, the device's v3 re-bind, and a revocation of the device with a re-bind that keeps `created_at` and one that does not, with the live and authorized records in seven combinations at reader times just before and at the sunset.

### Fixed
- **`PROTOCOL.md`** Flow 1 shows the v3 binding statement, with its `nostr_pk` line, that SPEC §3.2 requires publishers to emit, and says the device record is signed by that key.

Reference implementation: `@orangecheck/lock-device` 0.6.0 (`authorizedDevices(records, { now })`, `V2_INBOX_SUNSET`).

## [2.2.1] — 2026-10-22 — which key carries a revocation

**Errata. Wording only: no envelope, statement, reader rule or test vector change.**

### Changed
- **`SPEC.md` §3.5.** A revocation MUST use the §3.3 `d` tag. A device revoking itself SHOULD carry it under its own Nostr key, so that every relay that accepts it stops serving that device's bind, and MAY use a fresh key. A revocation of another device SHOULD be carried by a fresh key. A key that carries another live bind of the address MUST NOT carry a revocation, because relays replace a record by `(pubkey, kind, d)`. Readers accept a revocation under any key, as before.
- **`SPEC.md` §3.6.** New records SHOULD use the §3.3 `d` form: each device publishes under its own key, so the address form already holds one record per device. The per-device form remains valid for readers, but a `#d` query for the address does not return it.
- **`LIFECYCLE.md`** §1.1 and the §2 compliance rows, the **§10** checklist, and **`PROTOCOL.md`** Flow 3 follow.

lock.ochk.io and chat.ochk.io already publish this way.

## [2.2.0] — 2026-10-22 — the reader's clock, and dating a revocation

**Minor release. No envelope, binding-statement or canonicalization change.**

### Changed
- **`SPEC.md` §3.5 rule 4.** A bind whose signed `created_at` is later than the reader's clock plus a skew allowance (10 minutes RECOMMENDED) is not live yet. A reader SHOULD still list it, so that it can be revoked.
- **`SPEC.md` §3.5, dating a revocation.** A revoker signs `revoked_at` no earlier than its own clock and no earlier than the latest signed `created_at` among the binds of that device it holds. A client SHOULD read the device's records again before it reports the device as revoked.
- **`LIFECYCLE.md` §1.1** edge case 1 and the §2 MUST rows, and the **§10** checklist, follow. Edge case 2 states that a revocation dated in the future blocks its `device_id` until that date, and that the remedy is a new `device_id`.

### Added
- **Test vector `device-binding/r02-bind-ahead.json`**: a bind of the `b01` device dated 2099-01-01, a revocation of it dated at that bind's own date, and one dated 2026-10-21, with the live and pending binds at six reader times. The bind with the first revocation ends with nothing live; with the second it is pending until 2099 and live after.

Reference implementation: `@orangecheck/lock-device` 0.5.0 (`liveDevices` with the reader's clock, `pendingDevices`, `revokedAtFor`).

## [2.1.0] — 2026-10-21 — a revocation signed by the address

**Minor release. No envelope, binding-statement or canonicalization change.** It also releases the changes listed below it, made between 2.0.0 and this date.

**The 2.0 text could not deliver what Flow 3 promised.** Flow 3 says that when Bob's laptop is stolen, he revokes it from another device and senders stop sealing to it. §3.5 and LIFECYCLE §1.1 made a revocation work by NIP-33 replacement: the newest record at the same coordinate wins. NIP-33 keys that coordinate by `(pubkey, kind, d)`, and each device publishes under its own Nostr key (§3.4). So a revocation from Bob's phone sat beside the laptop's record and replaced nothing. Only the laptop's own key could have replaced it, and Bob no longer had the laptop. A relay that never received a revocation also kept serving the bind. Rotation had the same gap: the new record did not replace the old one. And §3.5 never gave the revocation statement's bytes.

### Changed
- **`SPEC.md` §3.5** gives the revocation statement byte for byte (`oc-lock:device-revoke:v2` with `address`, `device_id` and `revoked_at`) and the rule for which binds are live. A revocation whose `binding_sig` verifies for its address retires every bind of its `(address, device_id)` whose signed `created_at` is not later than its signed `revoked_at`. That holds whichever Nostr key carried either record and whichever relay served it. A bind signed later stays live; a bind signed at the same instant is retired. A revocation without a valid signature retires nothing. Rotation is a new device plus a revocation of the old one.
- **`LIFECYCLE.md` §1.1** states the same rule. Edge cases 1, 2 and 4 order records by signed time instead of NIP-33 replacement, and the §2 MUST rows say so.
- **`PROTOCOL.md` Flow 3**: Bob revokes the stolen laptop with his wallet, from any client, without the laptop's key. Rotation revokes the old device.
- **`SPEC.md` §3.6, §6 `E_REVOKED`, §10** and **`SECURITY.md`** item 5 refer to live binds.

### Added
- **Test vector `device-binding/r01-revoke-k2.json`**: the `b01` device revoked by its address under another Nostr key. The revocation retires the `b01` bind, which it cannot replace at any relay. A bind of the same `device_id` signed after it is live, and the same revocation with a signature over other bytes retires nothing. Under the 2.0 rule, the first case left `b01` live.

Reference implementation: `@orangecheck/lock-device` 0.4.0 `liveDevices`, which lock.ochk.io and chat.ochk.io use.

## Between 2.0.0 and 2.1.0 — 2026-09

### Fixed — 2026-10-21

- **Reference relay set** (§3.3): names the relays the reference app now uses. `relay.snort.social` and `offchain.pub` left it on 2026-10-21: snort kept none of the family events it accepted, and offchain refused events signed by fresh keys. `relay.damus.io` and `nostr.oxtr.dev` joined. Non-normative; nothing a client MUST do changes.

### Added — 2026-10-20

- **Test vector `device-binding/b01-bind-v3.json`**: a v3 bind statement, its derived Nostr key, its BIP-322 signature and its kind-30078 event id, with the rule that the same record under another `event.pubkey` is rejected. Implementations had no fixed bytes to check a binding against.

### Fixed — 2026-10-08

- **Reference relay set** (§3.3): names the five relays the reference app actually uses. It listed `relay.damus.io`, which the shared default set has never included. Non-normative; nothing a client MUST do changes.

### Clarified
- **§4.3 step 2**: `sig.pubkey` MUST equal `from.address`. §7.1 states authenticity in terms of `from.address` while verification runs against `sig.pubkey`; the two are now required to be the same address. An envelope opened without sender verification (including any with an empty `sig.value`) MUST NOT present `from.address` as authenticated. Reference implementation: `@orangecheck/lock-core` 1.2.0 (`UnsealResult.authenticated`).
- **§3.3**: a device record is used only for the address its binding statement signs, and only under that address's `d` tag (or the §3.6 per-device form). Reference implementation: `@orangecheck/lock-device` 0.2.2.

### Added
- **§3.2 v3 bind statement** (`oc-lock:device-bind:v3`) adds a `nostr_pk:` line so a device record commits to the Nostr pubkey that publishes it. Verifiers reject a v3 record whose `event.pubkey` differs from the signed `nostr_pk`. Publishers MUST emit v3; v2 records remain valid for sealing.
- **§3.4 Authorizing a Nostr pubkey** — the rule for deriving signing-key authorization from a device record: v3 authorizes its signed `nostr_pk`; a v2 record authorizes its `event.pubkey` only while it is the sole pubkey carrying that `(address, device_id)` and no v3 record exists for it. Reference implementation: `@orangecheck/lock-device` 0.3.0 `authorizedDevices`.

## Between 2.0.0 and 2.1.0 — 2026-06

### Added
- **§4.5 Chat and re-wrap mode** and **§4.6 Seal mode** — OC Chat is a mode of OC Lock. Two new envelope `kind` values (`"chat"`, `"chat-seal"`) and the normative **recipient-exclusion rule**: for chat kinds, `recipients[]` is excluded from both the AEAD AAD and the signed `id`, making an envelope re-keyable (a payment relay or seal beacon can re-wrap for a new recipient without breaking the `id`, the BIP-322 signature, or the ciphertext tag). The `"chat-seal"` `seal` object carries a block-height timelock released by a **named** beacon — beacon-enforced policy, not consensus; the `cltv` anchor is the reserved consensus-enforced upgrade path. Full detail in [`oc-chat-protocol`](https://github.com/orangecheck/oc-chat-protocol).
- §6 error codes `E_BLOCK_UNMET`, `E_BEACON_UNAVAILABLE`, `E_NO_POSTAGE`, `E_BAD_POSTAGE`, `E_THREAD_GAP`.
- §11 IANA: OC Chat claims Nostr kinds **30110–30112** (`oc-lock-chat-*` d-tags); DMs transport over NIP-59 gift-wrap.

## Between 2.0.0 and 2.1.0 — 2026-04

### Added
- **`LIFECYCLE.md`** — normative companion document specifying device-record rotation and revocation (extending `SPEC.md` §3.5) and the non-revocability of sealed envelopes (bounded only by `expires_at`). Clarifies four edge cases for `device_pk == "revoked"`: rotation/revocation race ordering, recovery via fresh `device_id`, the impossibility of unsealing already-delivered envelopes by revoking their device record, and per-device scoping. Reaffirms that dashboard-local hide flags and NIP-09 deletion-request events have no protocol force. No protocol changes; clarification only.
- `SECURITY.md` with threat model, trust assumptions, and report channel.
- §12 "Acknowledgements" in SPEC crediting Bram Kanstein for the "Bitcoin as identity, not access oracle" reframing that shaped v2.

### Clarified (non-breaking)
- §3 "Device keys": strengthened the compliance language to make explicit that implementations MUST verify `binding_sig` before using a device record for encryption. This was already implicit in the previous text; it is now a hard normative requirement with a specific security rationale documented in `SECURITY.md`.

## [2.0.0] — 2026-04

Complete protocol rewrite. **Not compatible with v1.x.**

### Added
- X25519 device-key model with BIP-322 binding (§3)
- Self-contained `.lock` envelope format (§4)
- Nostr kind-30078 device directory (§3.3)
- Identity mode (no on-chain TX required)
- Payment mode with named relay (§4.4)
- RFC 8785 canonicalization with `recipients[]` ordering (§5)
- Compliance checklist (§10)
- Reference SDK in TypeScript, published from [`orangecheck/oc-packages`](https://github.com/orangecheck/oc-packages) as `@orangecheck/lock-crypto`, `@orangecheck/lock-core`, `@orangecheck/lock-device`. This repo is now spec-only; code lives with the rest of the OrangeCheck SDK.

### Removed
- Adaptor signatures
- Proof-of-Access (PoA) validation engine
- Binding transactions
- Client-tracked unlock counters
- `.seal` binary format
- `rebinding` protocol

### Rationale
See [`WHY.md`](./WHY.md) for the full postmortem.

## [1.1.0] — 2025-05 (archived)

Proof-of-Access pivot. Adaptor signatures removed; replaced with on-chain transaction predicates. Never shipped a usable web client.

## [1.0.0] — 2024 (archived)

Adaptor signature model. Specification only; no working browser implementation.
