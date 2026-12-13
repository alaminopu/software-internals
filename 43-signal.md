# The Signal protocol: end-to-end encryption for people who are not online at the same time

Source read: `signalapp/libsignal` at `904c8dc` (2026-10-27; `rust/protocol/src`: `pqxdh.rs`,
`ratchet.rs`, `ratchet/keys.rs`, `double_ratchet.rs`, `triple_ratchet.rs`, `protocol.rs`,
`session.rs`, `session_management.rs`, `tahini.rs`, `state/session.rs`, `state/bundle.rs`,
`kem.rs`, `sealed_sender.rs`, `fingerprint.rs`, `consts.rs`, plus `rust/core/src/curve/curve25519.rs`
for XEdDSA). The post-quantum ratchet is not in libsignal itself. It is a separate crate, so I also
read `signalapp/SparsePostQuantumRatchet` at tag `v1.6.0` (`06959b4`, 2026-09-16), which is the
exact version pinned in libsignal's `Cargo.lock`. I also fetched `tests/ratchet.rs` and
`src/ratchet.rs` from libsignal tag `v0.40.0`, because the newest tree no longer has fixed X3DH test
vectors. Specs from signal.org/docs: **X3DH** (rev. 1, 2016-11-04), **PQXDH** (rev. 3, 2023-05-24,
updated 2024-01-23), **Double Ratchet** (rev. 4, 2025-11-04; it now contains the Sparse Post-Quantum
Ratchet as §5 and the Triple Ratchet as §6), **Sesame** (rev. 2, 2017-04-14) and **XEdDSA**. I cite
them as "DR §3.5", "PQXDH §3.3" and so on. The SPQR announcement is the blog post
signal.org/blog/spqr (October 2025).
Experiments: libsignal is a large Rust workspace, and pip has no prebuilt Python bindings for it
(`pip download signal-protocol` found nothing). So I wrote my own small implementation, **~200 lines
of Python 3.11** with **cryptography 50.0.2** (OpenSSL 4.0.3 inside the wheel; it has X25519, HKDF,
AES and **ML-KEM-1024**) in a venv. It copies libsignal's KDF labels, its key layout and its wire
format (protobuf header, 8-byte truncated MAC, AES-256-CBC), and it does PQXDH and the Double
Ratchet, but not SPQR. To check that it really matches libsignal, it reproduces libsignal's test
vectors (chain keys, X3DH chain keys, safety numbers) and verifies Signal's real XEdDSA-signed
server certificates. The VM has 1 CPU shared with other jobs. Timings are the best of 5 inside the
quietest of 3 runs. The other two runs were 2–4× slower. Pure-Python overhead is large, so read the
timings as ratios, not as libsignal's speed.

## What it is

You want to send Bob a message that only Bob can read. With TLS ([40-tls13.md](40-tls13.md)) or
WireGuard ([39-wireguard.md](39-wireguard.md)) both ends are online and do a handshake first. In a
messenger, Bob's phone may be switched off for a week. The server has to keep the message until Bob
comes back, and the server must not be able to read it. The Signal protocol solves this. It is used
by Signal, WhatsApp, Google Messages (RCS) and others.

There are four parts:

1. **Asynchronous key agreement: X3DH, now PQXDH.** Bob uploads a batch of public "prekeys" to the
   server ahead of time. Alice downloads one bundle and computes a shared secret from it with no
   round trip. Her first message can be encrypted right away.
2. **The Double Ratchet.** After that, every message gets a fresh key. A **symmetric ratchet**
   (a one-way hash chain) moves forward on every message. A **Diffie-Hellman ratchet** mixes a new DH
   result into the keys every time the direction of the conversation changes. Two security
   properties come out of this:
   - **Forward secrecy:** if someone steals Bob's phone today, they cannot decrypt messages Bob
     already received. The keys for those messages no longer exist anywhere.
   - **Post-compromise security** ("healing"): if someone copies Bob's whole key state today and
     then only watches the traffic, they lose access again after one round trip, because new DH
     private keys are generated that they never saw.
3. **A post-quantum layer.** PQXDH adds an ML-KEM (Kyber) key to the first handshake. Since late
   2025, the **Sparse Post-Quantum Ratchet (SPQR)** also runs next to the Double Ratchet, and the two
   keys are mixed. Signal calls this the **Triple Ratchet**.
4. **Metadata and session management.** **Sealed sender** hides who sent a message from the server.
   **Sesame** (and in libsignal now a policy layer called "Tahini") decides which session to use when
   both sides have several devices. **Safety numbers** let two people check that no one is in the
   middle.

Analogy: Bob leaves a stack of sealed, signed, single-use padlocks at the post office. Alice takes
one, locks her first letter with it, and then each letter after that is locked with a new padlock
made from the previous one and the last padlock the other side sent. Old padlock keys are burnt
after use.

```mermaid
flowchart TD
    bobup["Bob's phone, while online<br/>uploads identity key, signed prekey,<br/>one-time prekeys, signed Kyber prekeys"] --> server[("Signal server<br/>prekey store + mailboxes")]
    server -- "prekey bundle for Bob<br/>(one one-time key handed out, then deleted)" --> alice["Alice's phone"]
    alice --> pq["PQXDH<br/>3-4 X25519 DH + 1 ML-KEM encapsulation<br/>→ root key, chain key, SPQR key"]
    pq --> tr["Triple Ratchet<br/>Double Ratchet (X25519) + SPQR (ML-KEM-768)<br/>new message key per message"]
    tr --> env["Sealed sender envelope<br/>server sees recipient only"]
    env --> server
    server -- "when Bob is back online" --> bobdown["Bob's phone<br/>same PQXDH math, then ratchet"]
```

## 1. The problem and the threat model

**The idea.** The server is trusted to deliver messages, not to keep secrets. It stores prekeys and
ciphertext. It can drop, delay or reorder messages. A stronger attacker may also break into a phone
once and copy everything in memory. The protocol wants three properties:

| Property | Means | Mechanism |
|---|---|---|
| Asynchronous start | Alice can encrypt to Bob while Bob is offline | prekeys stored on the server (X3DH §3.2, PQXDH §3.2) |
| Forward secrecy (FS) | stealing today's keys does not reveal yesterday's messages | one-way KDF chains, keys deleted after use (DR §2.1 "Forward security") |
| Post-compromise security (PCS) | after a theft, security comes back once fresh randomness is used | DH ratchet mixes new DH outputs into the root key (DR §2.1 "Break-in recovery", §2.3) |
| Harvest-now-decrypt-later | recorded traffic stays safe against a future quantum computer | ML-KEM in PQXDH (PQXDH §4.7) and in SPQR (DR §8.11) |

DR §2.1 states the KDF-chain properties directly: "Forward security: Output keys from the past
appear random to an adversary who learns the KDF key at some point in time", and "Break-in recovery:
Future output keys appear random to an adversary who learns the KDF key at some point in time,
provided that future inputs have added sufficient entropy."

TLS gets forward secrecy from one ephemeral DH per connection
([40-tls13.md](40-tls13.md) section 3). WireGuard gets it by redoing a Noise handshake every 2
minutes ([39-wireguard.md](39-wireguard.md) sections 2 and 6). Signal has no "connection". A
conversation can last for years, so it re-keys **inside** the session, every message.

**What the code adds to the spec.** libsignal requires the post-quantum parts. It rejects plain
X3DH: `session.rs:142` returns `"X3DH no longer supported"` for a PreKey message of the old version
(3). The SPQR state is created with `min_version: spqr::Version::V1, // Require that all clients
speak SPQR` (`ratchet.rs:87`). The current message version is 4
(`protocol.rs:19`, `CIPHERTEXT_MESSAGE_CURRENT_VERSION: u8 = 4`).

## 2. X3DH and PQXDH: agreeing on a key with someone who is asleep

**The idea.** Bob publishes:

| Key | Lifetime | Signed by IK_B? | Purpose |
|---|---|---|---|
| IK_B, identity key (X25519) | for the life of the install | – | authentication. Also the key the user verifies via safety numbers |
| SPK_B, signed prekey (X25519) | rotated "once a week, or once a month" (X3DH §3.2) | yes, XEdDSA | forward secrecy even when one-time keys run out |
| OPK_B, one-time prekeys (X25519) | used once, server deletes it when handed out | no | stronger forward secrecy, stops replay |
| PQSPK_B / PQOPK_B, Kyber prekeys | last-resort (reused) or one-time | yes | post-quantum secrecy for the first key |

Alice fetches a bundle, checks both signatures, makes an ephemeral key EK_A, and computes
(PQXDH §3.3):

```
DH1 = DH(IK_A, SPK_B)     DH2 = DH(EK_A, IK_B)     DH3 = DH(EK_A, SPK_B)     DH4 = DH(EK_A, OPK_B)  (if present)
(CT, SS) = PQKEM-ENC(PQPK_B)
SK = KDF(DH1 || DH2 || DH3 || DH4 || SS)
```

X3DH §3.3: "DH1 and DH2 provide mutual authentication, while DH3 and DH4 provide forward
secrecy." Each identity key takes part in one DH with the other side's fresh key. So only the real
Alice and Bob can compute SK, and neither of them signed anything that proves the conversation took
place (deniability, X3DH §4.4). The KDF is HKDF with a prefix of 32 `0xFF` bytes in front of the
input ("F ensures that the first bits of the HKDF input key material are never a valid encoding of a
scalar or elliptic curve point", PQXDH §2.2), a zero salt, and an info string.

Compare WireGuard's Noise IK ([39-wireguard.md](39-wireguard.md) section 2). It also mixes several
DH results (ephemeral-static, static-static, ephemeral-ephemeral), but both peers are online and the
responder sends its own ephemeral key back. In X3DH, Bob's "ephemeral" part is a prekey he made in
advance. That is why one-time prekeys matter: without one, PQXDH §4.6 warns that "a compromise of
the private keys for IK_B, SPK_B, and PQSPK_B from that protocol run would compromise the SK that was
calculated earlier", and §4.2 says the first message can be replayed.

```mermaid
flowchart TD
    subgraph A["Alice (private keys)"]
        ika["IK_A identity"]
        eka["EK_A ephemeral, fresh"]
    end
    subgraph B["Bob's bundle (public keys)"]
        ikb["IK_B identity"]
        spkb["SPK_B signed prekey"]
        opkb["OPK_B one-time prekey"]
        pqb["Kyber-1024 prekey<br/>1568 B + type byte"]
    end
    ika -- "DH1" --> spkb
    eka -- "DH2" --> ikb
    eka -- "DH3" --> spkb
    eka -- "DH4" --> opkb
    eka -. "ML-KEM encapsulate → SS, CT" .-> pqb
    B -- "DH1..DH4 outputs and SS" --> kdf["HKDF-SHA256<br/>ikm = 0xFF×32 ‖ DH1 ‖ DH2 ‖ DH3 ‖ DH4 ‖ SS<br/>info = WhisperText_X25519_SHA-256_CRYSTALS-KYBER-1024"]
    kdf --> out["96 bytes: root key ‖ chain key ‖ SPQR auth key"]
```

**Evidence from the source.** `pqxdh.rs:194-236` is the whole initiator side:

```rust
secrets.extend_from_slice(&[0xFFu8; 32]); // discontinuity bytes
secrets.extend_from_slice(&parameters.our_identity_key_pair.private_key()
        .calculate_agreement(&parameters.their_signed_pre_key)?);             // DH1
secrets.extend_from_slice(&our_ephemeral_private_key
        .calculate_agreement(parameters.their_identity_key.public_key())?);   // DH2
secrets.extend_from_slice(&our_ephemeral_private_key.calculate_agreement(&parameters.their_signed_pre_key)?); // DH3
if let Some(their_one_time_prekey) = &parameters.their_one_time_pre_key { ... }                            // DH4
let (ss, ct) = parameters.their_kyber_pre_key.encapsulate(&mut csprng)?;
```

- The KDF output is 96 bytes, split into root key, chain key and the initial **PQR key** for SPQR
  (`pqxdh.rs:72-91`). The info string is `b"WhisperText_X25519_SHA-256_CRYSTALS-KYBER-1024"`
  (`:74`), and the salt is `None` (`:81`), which HKDF treats as 32 zero bytes. Before PQXDH the label
  was just `"WhisperText"` and the output 64 bytes (`src/ratchet.rs` at v0.40.0).
- Bob first checks that Alice's base key is canonical (`pqxdh.rs:328`), then computes the same four
  DHs from his side, and decapsulates (`:326-376`).
- A small trick that is not in the spec text: Alice uses **Bob's signed prekey as his first ratchet
  key**. In `session.rs:268-273` both `their_signed_pre_key` and `their_ratchet_key` are set to
  `their_signed_prekey`.
- Alice checks both signatures before any DH: `verify_signature(&bundle.signed_pre_key_public()?
  .serialize(), ...)` and the same for the Kyber key (`session.rs:241-253`).
- The KEM is "Kyber1024", type byte `0x08` (`kem.rs:205-217`). That is the round-3 Kyber of the
  `libcrux-ml-kem` crate's `kyber` feature. The NIST ML-KEM-1024 (`0x0A`) is behind a cargo feature
  flag (`kem.rs:206-208`), with the comment in `Cargo.toml` that it "may still change incompatibly".
  The sizes are the same (public key 1568 B, ciphertext 1568 B). My experiments use ML-KEM-1024
  from `cryptography`, so the sizes match but my bytes are not interoperable with libsignal's Kyber.
- Signatures are **XEdDSA**: an Ed25519 signature made with the X25519 identity key, so one key
  serves both DH and signing. libsignal differs from the XEdDSA paper in one detail
  (`core/src/curve/curve25519.rs:62-65`): "the sign bit is not fixed to 0, but rather passed back in
  the most significant bit of the signature ... for compatibility with ... libsignal-protocol-java".

**LIVE EXPERIMENT: does my implementation match libsignal?** `vectors.py` checks four things against
fixed data taken from the libsignal repository:

```
1) ChainKey vector (rust/protocol/src/ratchet/keys.rs test_chain_key_derivation)
  cipher key True
  mac key    True
  next chain True
2) X3DH (pre-Kyber) vectors from libsignal v0.40.0 tests/ratchet.rs
  bob pubkeys derive from privs: True True
  Bob sender chain = 9797caca53c989bbe229a40ca7727010eb2604fc14945d77958a0aeda088b44d True
  alice_base_priv matches alice_base_pub? False  alice_ik ok? True
  Alice receiver chain = ab9be50e5cb22a925446ab90ee5670545f4fd32902459ec274b6ad0ae5d6031a True
3) Safety number vector (fingerprint.rs fingerprint_test_v1, 5200 iterations of SHA-512)
   30035 44776 92869 39689 28698 76765 45825 75691 62576 84344 09180 79131 True
4) XEdDSA: verify Signal's server certificates (sealed_sender.rs KNOWN_SERVER_CERTIFICATES)
  cert id 2: signature valid=True, tampered valid=False, server key 0539450d63...
  cert id 3: signature valid=True, tampered valid=False, server key 05bc9d1d29...
  own signer -> cryptography Ed25519 verifier: True False
```

All of them pass. Line 2 also explains an old mystery in libsignal. The Alice-side test has the
comment `// This differs from the Java test and needs investigation`, and it expects a **different**
chain key (`ab9b…`) from the Bob-side test (`9797…`), although both sides should agree. The
reason: in that fixture, `alice_base_private` is **not** the private key of `alice_base_public`
(my check prints `False`). Bob's side uses the public key and Alice's side uses the unrelated
private key, so they derive different secrets. Both expected values are still exactly what the
KDF produces. Item 4 verifies the real production server certificate (id 3) against Signal's
production trust root, using only a Montgomery-to-Edwards conversion and the standard Ed25519
verifier from `cryptography`. That shows XEdDSA verification is plain Ed25519 after the
conversion.

**LIVE EXPERIMENT: one-time prekeys get used up.** Bob uploaded 3 one-time prekeys. After Alice's
handshake, `one-time prekeys left on Bob: 2`. In my code, as in the spec, Bob deletes the private
one-time key when the first message arrives (X3DH §3.4, "Bob deletes any one-time prekey private
key that was used, for forward secrecy").

## 3. The Double Ratchet: a new key for every message

**The idea.** There are three KDF chains (DR §2.2-2.4):

- the **root chain**, keyed by the root key RK. Its input is a DH output.
- a **sending chain** and a **receiving chain**. Each step turns chain key CK into the next CK and
  one **message key** MK. HMAC is one-way, so a later CK does not reveal an earlier MK.

Each message header carries the sender's current **ratchet public key**. When a message arrives
with a ratchet key not seen before, the receiver does a **DH ratchet step** (DR §3.5):

```
RK, CKr = KDF_RK(RK, DH(DHs, DHr))      # receiving chain for the other side's new key
DHs     = GENERATE_DH()                 # my new ratchet key pair
RK, CKs = KDF_RK(RK, DH(DHs, DHr))      # my new sending chain
```

So the DH ratchet turns once per change of direction, not once per message. Three messages in a row
from Alice share one sending chain. Bob's reply carries a new ratchet key, and Alice's next message
another new one.

```mermaid
flowchart TD
    rk0["Root key RK0<br/>(from PQXDH)"] -- "HKDF(salt=RK0, ikm=DH(a1, B0))<br/>info WhisperRatchet" --> rk1["RK1"]
    rk0 --> cka["Alice sending chain CK"]
    rk1 -- "HKDF(salt=RK1, ikm=DH(b1, a1))" --> rk2["RK2"]
    rk1 --> ckb["Bob sending chain CK"]
    rk2 --> cka2["Alice's next sending chain"]
    cka -- "HMAC(CK, 0x02)" --> cka_1["CK'"] -- "HMAC(CK', 0x02)" --> cka_2["CK''"]
    cka -- "HMAC(CK, 0x01) → seed" --> mk0["HKDF info WhisperMessageKeys<br/>→ AES key 32 B, MAC key 32 B, IV 16 B<br/>message 0"]
    cka_1 -- "HMAC(CK', 0x01)" --> mk1["message 1 keys"]
    cka_2 -- "HMAC(CK'', 0x01)" --> mk2["message 2 keys"]
```

**Evidence from the source.**

- KDF_RK is `RootKey::create_chain` (`ratchet/keys.rs:199-218`): HKDF-SHA256 with the old root key
  as **salt**, the DH output as input, and info `b"WhisperRatchet"`, 64 bytes out → new root key and
  new chain key with `index: 0`. This is exactly the DR §7.2 recommendation ("using rk as HKDF
  salt, dh_out as HKDF input key material").
- KDF_CK is `ChainKey` (`ratchet/keys.rs:147-183`): `MESSAGE_KEY_SEED = [0x01]`,
  `CHAIN_KEY_SEED = [0x02]`, each a single HMAC-SHA256. Again DR §7.2: "a single byte 0x01 as input
  to produce the message key, and a single byte 0x02 as input to produce the next chain key".
- The message key seed is expanded by `MessageKeys::derive_keys` (`:100-118`) with info
  `b"WhisperMessageKeys"` into 80 bytes: AES-256 key, HMAC key, and a 16-byte CBC IV. The salt
  argument there is the SPQR key (section 5).
- The DH step is `dh_ratchet_step` (`double_ratchet.rs:271-320`). It is the spec's `DHRatchet` with
  the comments `// Receiving half-step` and `// Sending half-step`.
- **The "AEAD" is AES-256-CBC plus HMAC.** `triple_ratchet.rs:105` calls
  `signal_crypto::aes_256_cbc_encrypt`, and the MAC is HMAC-SHA256 over `sender identity key ‖
  receiver identity key ‖ serialized message`, **truncated to 8 bytes** (`protocol.rs:76`
  `MAC_LENGTH: usize = 8`, `compute_mac` at `:214-236`). This is the spec's own recommendation:
  DR §7.2 describes exactly this, an 80-byte HKDF output split into "a 32-byte encryption key, a
  32-byte authentication key, and a 16-byte IV", then CBC with PKCS padding, then HMAC. The
  truncation sits right at the spec's floor: DR §8.6 says "In no case should the final HMAC be
  truncated to less than 64 bits". Putting both identity keys in the MAC is how libsignal implements
  `AD = Encode(IK_A) || Encode(IK_B)` (X3DH §3.3). `TripleRatchet::decrypt` checks the MAC before
  it decrypts (`triple_ratchet.rs:254-267`, then CBC at `:270`).

**The header.** DR §3.1: `HEADER(dh_pair, pn, n)`, meaning the ratchet public key, the length of
the previous sending chain, and the message number. The wire format is protobuf (`wire.proto:10-17`):

| Field | Content | Bytes in my runs |
|---|---|---|
| version byte | `(version << 4) \| 4` = `0x44` | 1 |
| 1 `ratchet_key` | 0x05 ‖ X25519 public key | 2 + 33 |
| 2 `counter` | n, varint | 2 (up to 127), 4 for 100,000 |
| 3 `previous_counter` | pn, varint | 2 |
| 4 `ciphertext` | AES-256-CBC with PKCS#7 | 2 + 16k |
| 5 `pq_ratchet` | SPQR message (section 5) | (absent in my runs) |
| 6 `addresses` | sender/recipient service IDs (only when given) | – |
| MAC | HMAC-SHA256, truncated | 8 |

The header is **not encrypted**. DR §4 describes a "header encryption" variant, and Signal does not
use it. Sealed sender (section 6) hides the sender's identity instead, but the ratchet key and the
counters stay visible to anyone holding the envelope.

**LIVE EXPERIMENT: watching the keys move.** `run.py ex_evolution`: Alice sends 3 messages, Bob
replies with 2, Alice sends 2 more. Each value is the first 4 bytes of SHA-256 of the key (a
fingerprint, not the key):

```
-- Alice
  pqxdh  b2b8bd88  79c90866  3d793432          (RK0, CK for Bob's SPK, RK after Alice's first DH)
  send n=0  RK=3d793432  CKs=23fceecb  MK=8e1b8dfd
  send n=1  RK=3d793432  CKs=0d74397b  MK=d3467573
  send n=2  RK=3d793432  CKs=2e5bc60a  MK=963db05f
  dh-step  c7368ec0  38cde05d  2379cf4f        (new RK, receiving CK, new sending CK)
  recv n=0  RK=c7368ec0  MK=677d15d9
  recv n=1  RK=c7368ec0  MK=3e51589b
  send n=0  RK=c7368ec0  CKs=2379cf4f  MK=88bd19d9
  send n=1  RK=c7368ec0  CKs=269836cb  MK=a7e3a84b
-- Bob
  pqxdh  b2b8bd88  79c90866
  dh-step  88655562  23fceecb  38cde05d
  recv n=0  RK=88655562  MK=8e1b8dfd
  recv n=1  RK=88655562  MK=d3467573
  recv n=2  RK=88655562  MK=963db05f
  send n=0  RK=88655562  CKs=38cde05d  MK=677d15d9
  send n=1  RK=88655562  CKs=6bb68943  MK=3e51589b
  dh-step  b6a11593  2379cf4f  ba0948c5
  recv n=0  RK=b6a11593  MK=88bd19d9
  recv n=1  RK=b6a11593  MK=a7e3a84b
```

What this shows:

- All 7 message keys are different, and each MK appears exactly twice: once at the sender and once
  at the receiver (`8e1b8dfd` … `a7e3a84b`).
- Inside one chain the chain key changes on every message (`23fceecb → 0d74397b → 2e5bc60a`) while
  the root key stays the same.
- The root key changes only at DH steps. Bob's root key after his first DH step (`88655562`)
  differs from Alice's (`3d793432`) because Bob has already done the second half-step for his new
  sending key. Alice reaches the root key `c7368ec0` after receiving Bob's reply, and Bob is
  already at `b6a11593` one step later. The two sides are always half a step apart. This is the
  "ping-pong" pattern of DR §2.3.
- Alice's first sending chain `23fceecb` is Bob's first receiving chain, and Bob's sending chain
  `38cde05d` is Alice's receiving chain after her DH step.

```mermaid
sequenceDiagram
    participant A as Alice
    participant S as Server
    participant B as Bob
    Note over A: PQXDH from bundle, RK0<br/>DH step with SPK_B, ratchet key a1
    A->>S: PreKeySignalMessage n=0 (a1, Kyber ct, base key)
    A->>S: n=1, n=2 (still a1, same chain)
    S->>B: 3 messages when Bob comes online
    Note over B: PQXDH, then DH step on a1<br/>new ratchet key b1
    B->>S: n=0, n=1 with b1
    S->>A: 2 messages
    Note over A: DH step on b1, new key a2<br/>Alice stops wrapping in PreKey messages
    A->>S: n=0, n=1 with a2
    S->>B: 2 messages
    Note over B: DH step on a2, new key b2
```

The first messages Alice sends before hearing back are wrapped in a `PreKeySignalMessage`
(`wire.proto:19-28`): the handshake data (base key, identity key, prekey ids, Kyber ciphertext)
plus the normal `SignalMessage`. Alice keeps wrapping until Bob answers, because any of those
messages might be the first one Bob sees (`session_management.rs:105`,
`unacknowledged_pre_key_message_items()`). After 30 days without an answer, the session is "soft
archived" and Alice fetches a new bundle (`consts.rs:25`, `MAX_UNACKNOWLEDGED_SESSION_AGE`).

## 4. Skipped keys and out-of-order delivery

**The idea.** Messages can arrive out of order or get lost. If message 3 arrives first, the receiver
moves the chain forward 3 steps and **stores** the message keys for 0, 1, 2 (DR §2.6, §3.5
`SkipMessageKeys`). When message 1 shows up later, its stored key is used once and then deleted.
The spec puts a cap on skipping, `MAX_SKIP`, so "a malicious sender can't trigger excessive
recipient computation" (DR §3.1). The `pn` field in the header tells the receiver how many messages
the old chain had, so it can store the old chain's missing keys before switching to the new one.

**Evidence from the source.** libsignal implements this differently from the spec in three ways:

- **Two separate limits** (`consts.rs:8-10`): `MAX_FORWARD_JUMPS = 25_000` is how far ahead a
  counter may jump in a chain (`double_ratchet.rs:226-235`, error `"message from too far into the
  future"`). `MAX_MESSAGE_KEYS = 2000` is how many skipped keys are **stored** per chain. When there
  are more, the oldest is dropped (`:357-360`: `keys.insert(0, ...)`, then `keys.pop()`). For a
  "note to self" session the jump limit is `usize::MAX` (`:93-97`).
- **Old chains are kept** instead of being pre-skipped with `pn`. The receiver keeps the last
  `MAX_RECEIVER_CHAINS = 5` receiving chains, each with its own chain key and skipped keys
  (`:304-312`). A late message for an older chain finds that chain and advances it. So libsignal
  never needs `pn`: `SignalMessage.previous_counter` is sent but marked
  `#[cfg_attr(not(test), expect(dead_code))]` (`protocol.rs:67-68`).
- What is stored is the 32-byte **seed** (HMAC(CK, 0x01)), not the expanded keys
  (`ratchet/keys.rs:13-17`, `MessageKeyGenerator::Seed`), because in a Triple Ratchet session the
  final key also needs the SPQR key, which only arrives with the message.

There is also an honest TODO about cost: `// TODO: This insert(0) is O(n), making the skip-ahead loop
O(n²)` (`double_ratchet.rs:352-356`). It is kept because changing it "changes serialized key
order, breaking bit-for-bit compatibility".

```mermaid
stateDiagram-v2
    [*] --> FindChain: message (ratchet key R, counter n)
    FindChain --> DHStep: no receiving chain for R
    DHStep --> Compare: new chain index 0<br/>(keep at most 5 chains)
    FindChain --> Compare: chain for R exists
    Compare --> Stored: n below chain index
    Compare --> Advance: n - index up to 25000
    Compare --> TooFar: jump over 25000
    Stored --> Duplicate: no stored key for n
    Stored --> Verify: found, take and delete seed
    Advance --> Verify: store seeds index..n-1<br/>(cap 2000, oldest dropped)
    Verify --> Commit: MAC ok, AES-CBC ok
    Verify --> Reject: MAC fails, state unchanged
    Duplicate --> [*]
    TooFar --> [*]
    Reject --> [*]
    Commit --> [*]
```

**LIVE EXPERIMENT: reordering, replay and the two limits.** `run.py ex_ooo`: Alice sends m0…m5,
the network delivers them as 3, 0, 5, 1, 4, 2.

```
  deliver m3 -> m3  stored skipped keys=[0, 1, 2]
  deliver m0 -> m0  stored skipped keys=[1, 2]
  deliver m5 -> m5  stored skipped keys=[1, 2, 4]
  deliver m1 -> m1  stored skipped keys=[2, 4]
  deliver m4 -> m4  stored skipped keys=[2]
  deliver m2 -> m2  stored skipped keys=[]
  replay m2 -> duplicate or expired message key (counter 2)
  counter 25002 on a fresh chain -> message from too far into the future
  after jumping to 2500: stored keys 2000 oldest 500
  m499 -> duplicate or expired message key (counter 499)
  m500 decrypts
```

Every message decrypts, and the set of stored keys grows and shrinks as expected. A replay fails
because its key was deleted, so the Double Ratchet rejects duplicates by itself. The last three lines
show libsignal's two limits working separately: a jump of 2,500 is allowed (below 25,000), but only
the newest 2,000 keys are kept. Messages 0–499 are lost for good, and libsignal reports this as
the same `DuplicatedMessage` error (`double_ratchet.rs:216-223`).

## 5. The post-quantum ratchet: SPQR and the Triple Ratchet

**The idea.** PQXDH protects only the first key. After that, every new secret comes from X25519. An
attacker who records all traffic today and has a quantum computer later could break one ratchet DH
and follow the chain from there (DR §8.11, "Harvest Now, Decrypt Later"). The obvious fix is to send
an ML-KEM public key in every message instead of an X25519 key. But an ML-KEM-768 public key is
1184 bytes and a ciphertext is 1088 bytes, against 32 for X25519. Signal does not want to add 2 KB
to every "ok 👍".

SPQR ("sparse") instead runs a separate KEM exchange, the **ML-KEM Braid**, and spreads it out over
many messages, **32 bytes per message**. When a full KEM exchange has completed (an "epoch"), the
new secret goes into SPQR's own root key (DR §5.1: "Whenever SCKASend() or SCKAReceive() return a
non-null key, we mix this with our root key"). The Triple Ratchet then asks both ratchets for a key
for each message and mixes the two (DR §6.5):

```
mk = KDF_HYBRID(ec_mk, pq_mk)        # DR §7.2: HKDF with salt = scka_mk, ikm = ec_mk
```

The cost of this: healing against a quantum attacker takes many messages, not one round trip
(DR §5: "more messages must be exchanged to attain post-compromise security").

```mermaid
flowchart TD
    subgraph EC["Double Ratchet (X25519)"]
        eck["sending chain key CK"] -- "HMAC(CK, 0x01)" --> seed["32-byte seed"]
    end
    subgraph PQ["SPQR (separate crate spqr v1.6.0)"]
        braid["ML-KEM-768 Braid state machine<br/>emits one 32-byte chunk per message"] --> epoch["new epoch secret<br/>every completed KEM exchange"]
        epoch --> pqchain["SPQR chain<br/>Signal PQ Ratchet V1 Chain Next"]
        pqchain --> pqk["pq message key"]
    end
    seed --> mix["HKDF-SHA256(salt = pq key, ikm = seed,<br/>info = WhisperMessageKeys)"]
    pqk --> mix
    mix --> keys["AES-256 key, HMAC key, IV"]
    braid --> hdr["pq_ratchet field (5) in the SignalMessage<br/>~38 bytes"]
```

**Evidence from the source.**

- `triple_ratchet.rs:85-134` is the whole send path:

    ```rust
    let spqr::Send { state: new_pqr_state, key: pqr_key, msg: pqr_msg } = spqr::send(&self.pqr_state, csprng)...;
    let message_keys = self.sender_chain_key.message_keys().generate_keys(pqr_key);
    let ctext = signal_crypto::aes_256_cbc_encrypt(plaintext, message_keys.cipher_key(), message_keys.iv())
    ```

    `generate_keys(pqr_key)` passes the SPQR key as the HKDF **salt** of `WhisperMessageKeys`
    (`ratchet/keys.rs:32-36`, `:100-110`). This matches the spec's KDF_HYBRID recommendation (salt =
    pq key, input = EC key). When SPQR has no key yet, the salt is `None`, which gives the plain
    Double Ratchet key. That is why my implementation, which leaves SPQR out, still reproduces the
    chain-key vector.

- On receive, the SPQR state is only committed after the MAC check and the AES decryption succeed:
  `// Commit SPQR state only after all verification passed` (`triple_ratchet.rs:290-291`). Forged
  messages cannot move the post-quantum state.
- The initial SPQR auth key is the third 32-byte block of the PQXDH output (`pqxdh.rs:80-90`).
  Alice's side is `Direction::A2B` and Bob's is `B2A` (`ratchet.rs:83-89`, `:146-151`). The SPQR
  chain uses the same skip limits as the EC chain (`ratchet.rs:27-38`).
- The Braid is a state machine with 11 states (`spqr src/v1/chunked/states.rs:16-29`):
  `KeysUnsampled → KeysSampled → HeaderSent → Ct1Received → EkSentCt1Received` on the side that
  generates the ML-KEM key, and `NoHeaderReceived → HeaderReceived → Ct1Sampled →
  EkReceivedCt1Sampled → Ct1Acknowledged → Ct2Sampled` on the side that encapsulates. The sides swap
  roles every epoch: for example `states.rs:364` logs `"EkSentCt1Received -> NoHeaderReceived"` when
  the key-generating side finishes an epoch and becomes the encapsulating side.
- It uses an **incremental ML-KEM-768** (`spqr src/incremental_mlkem768.rs`). The public key is
  split into a 64-byte "header" and the large encapsulation key, and the ciphertext into ct1 and a
  128-byte ct2 (the `hax_lib` annotations at `v1/unchunked/send_ct.rs:99,176`). So the encapsulating
  side can send ct1 **before** it has received the whole public key. Headers and ct2 carry a 32-byte
  MAC (`authenticator.rs:34`, `MACSIZE = 32`).
- Each piece is cut into 32-byte chunks with a **Reed-Solomon erasure code** over GF(2^16)
  (`spqr src/encoding/polynomial.rs`, `encoding.rs:25-28` `pub struct Chunk { pub index: u16, pub
  data: [u8; 32] }`). The README: "as long as any N chunks are received, the message can be
  reconstructed". Lost messages do not stall the exchange.
- One SPQR message is `[version 1 B][epoch varint][index varint][type 1 B]` plus optionally
  `[chunk index varint][32 bytes]` (`v1/chunked/states/serialize.rs:156-170`).
- The crate is machine-checked with hax/F* to be panic-free, and ships ProVerif models (README).

**How many messages per epoch?** (Inferred from the code constants plus the ML-KEM-768 sizes. I did
not run SPQR.) Header + MAC = 64 + 32 = 96 B = 3 chunks; encapsulation key 1152 B = 36 chunks; ct1
960 B = 30 chunks; ct2 + MAC = 128 + 32 = 160 B = 5 chunks. That is 74 chunks, about 2.3 KB, sent
partly in each direction and partly in parallel. So a new post-quantum secret needs on the order of
tens of messages each way. The interpolation tables in `polynomial.rs:308-313` are built for 1, 3, 5,
30, 34 and 36 points, which fits this split.

**LIVE EXPERIMENT: what SPQR adds to the wire.** I did not implement the Braid. I measured the
header cost by adding a 38-byte `pq_ratchet` field (the size of a typical chunk message by the
layout above): a 2-byte text message grows from **66 B to 106 B**. The bigger change is in the first
handshake (section 8).

## 6. Forward secrecy and healing, measured

**LIVE EXPERIMENT: forward secrecy.** `run.py ex_fs`: Alice sends 5 messages, Bob reads 4 (m0–m3),
then an attacker copies Bob's whole state.

```
  stolen state on m0: FAIL (duplicate or expired message key (counter 0))
  stolen state on m1: FAIL (duplicate or expired message key (counter 1))
  stolen state on m2: FAIL (duplicate or expired message key (counter 2))
  stolen state on m3: FAIL (duplicate or expired message key (counter 3))
  stolen state decrypts m4: b'secret 4'
  stolen state holds: root key 9ba57ae8 | chain keys ['9877790e'] | skipped keys [0]
```

The stolen state has the root key and the **current** chain key, and nothing else. The keys for
m0–m3 were derived from older chain keys, and going back would mean inverting HMAC-SHA256. m4 was
not yet received, so it is readable. That is the limit of forward secrecy: it protects what was
already **received and deleted**. It also shows why skipped keys are a weak spot: if Bob had stored
skipped keys for lost messages, the thief would get those too. DR §8.4: "The lost messages may
have been seen (and recorded) by an attacker ... The attacker can compromise the intended recipient
at a later time to retrieve the skipped message keys." The spec suggests a cap of "e.g. 1000" stored
keys and deletion after some time. libsignal caps at 2000 and also drops whole chains after 5 DH
steps (section 4).

**LIVE EXPERIMENT: post-compromise security.** `run.py ex_pcs`: Eve copies Bob's whole state right
after Bob has done a DH step. Then she only watches. She sees every ciphertext and updates her copy
whenever she can decrypt.

```
  stolen: Bob's ratchet key de508a00 RK e48ba6c7
  A1 ratchet=90c530d6: Eve reads b'A1 old chain'
  B1 ratchet=de508a00 (key Eve stole)
  A2 ratchet=620bec93: Eve reads b'A2 new Alice key'
  B2 ratchet=cde9866e (fresh key Bob made after the theft; Eve's copy made 456366ee)
  A3 ratchet=0e590e4d: Eve FAILS (MAC verification failed)
  A4: Eve FAILS (MAC verification failed)
```

Step by step:

1. A1 is in a chain Eve already has.
2. A2 uses Alice's new key **with Bob's stolen ratchet key** (`de508a00`). Eve has that private
   key, so she can do the DH step herself.
3. When Bob receives A2 he makes a fresh key `cde9866e`. Eve's copy makes its own random key
   (`456366ee`), which is useless. A3 uses DH(Alice's new key, `cde9866e`), and Eve has neither
   private key. From here on she is out.

So healing took **one round trip that starts with a ratchet key made after the theft**. Because
libsignal makes the next sending key during the DH step on receive, the key that existed at theft
time costs one extra exchange. DR §8.5 suggests deferring that key generation to the next send ("This
would slightly increase security by shortening the lifetime of ratchet keys").

```mermaid
sequenceDiagram
    participant A as Alice
    participant E as Eve (copy of Bob's state)
    participant B as Bob
    Note over B,E: theft: Eve copies RK, chain keys, ratchet private key b1
    A->>B: A1 (old chain)
    Note over E: reads A1
    B->>A: B1 (ratchet key b1)
    A->>B: A2 (new key a2, mixed with b1)
    Note over E: has b1 private, so reads A2
    Note over B: DH step on a2, fresh key b2, never seen by Eve
    B->>A: B2 (b2)
    A->>B: A3 (new key a3, mixed with b2)
    Note over E: needs a3 or b2 private, MAC fails, locked out
```

**LIVE EXPERIMENT: the limit of healing.** `run.py ex_active`: the same theft, but Eve now **sends**:

```
  Alice accepts Eve's forged message: b'forged by Eve as Bob'
  Alice on real Bob's next message: FAIL ( duplicate or expired message key (counter 0) ) - the session forks
```

An active attacker with the stolen state can impersonate Bob, because she has exactly Bob's keys.
After that the real Bob's messages collide with hers. PCS only holds against an attacker who goes
back to watching. In practice the fork shows up as decryption errors, and Sesame/Tahini (section 7)
eventually start a new session.

## 7. Many devices, many sessions: Sesame, Tahini, safety numbers

**The idea.** Bob might have a phone and two desktops, and Alice wants copies of her own messages on
her laptop. Every device has its own keys and its own prekeys. One "message to Bob" is really
encrypted separately to every device of Bob **and** every other device of Alice, each over its own
pairwise Double Ratchet session (Sesame §2.1).

Sesame's rules (Sesame §3):

- Each device stores `UserRecord → DeviceRecord → one active session + a list of inactive ones`
  (§3.1).
- When you send, you encrypt to the active session of every device you know about. If the device
  list is out of date, the **server rejects the whole send** and tells you which devices were
  added or removed. You fix your records and try again (§3.3 steps 3–8).
- When you receive, you try all sessions for that device. If an inactive one decrypts the message,
  it becomes active again (§3.4). This way both sides converge on one session even after both
  started a session at the same moment.

**Evidence from the source.**

- `SessionRecord` holds `current_session` and `previous_sessions` (`state/session.rs:639-641`), with
  at most `MAX_ARCHIVED_SESSIONS = 3` old ones (`consts.rs:11`, enforced at
  `state/session.rs:1003-1006`). Decrypt tries all of them (`try_decrypt_with_all_sessions`, called
  from `session_management.rs:521-527`).
- New in this tree: `tahini.rs` describes itself as "Tahini session management — pure state-machine
  policy". It decides "when to archive, when to break a deadlock, how to resolve tiebreakers on
  simultaneous initiation". One example: `MAX_DIR_CHANGES: u32 = 5`, the "Maximum number of Send ↔
  ReceiveInactive direction changes before the deadlock detector archives the active session and
  forces re-establishment" (`tahini.rs:47-49`). The `SessionRecord` comment says "`None` is a
  pre-Tahini (Sesame/legacy) record". I found no public Tahini spec, so this note relies on the code
  comments only.
- The multi-device fan-out and the device-list check happen in the Signal server and the apps, not
  in libsignal.

**Safety numbers.** To rule out a man in the middle (a server handing out its own identity key for
Bob), users compare a 60-digit number or scan a QR code (X3DH §4.1, Sesame §6.1). The code is
`fingerprint.rs:163-195`: for each side, `SHA-512(version 0x0000 ‖ identity key ‖ stable id ‖
identity key)`, then **5200** more rounds of `SHA-512(previous ‖ identity key)` (the iteration count
comes from the test at `:263` and the apps). The first 30 bytes become 6 groups of 5 digits
(`read5_mod_100k`, `:49-52`). The two 30-digit halves are sorted and joined (`:34-38`), so both people
see the same number. My Python port reproduced the test vector (section 2, item 3):
`30035 44776 92869 39689 28698 76765 45825 75691 62576 84344 09180 79131`. The 5200 iterations
make a brute-force search for a key with a matching number more expensive. That is my inference;
the code does not say why.

## 8. Sealed sender and what the server still sees

**The idea.** Normally the server knows who sent each message, because the sender logs in to
send. With **sealed sender** the sender connects without authenticating and wraps the message in an
envelope that only the recipient can open. Inside is a **sender certificate**, signed by the server
earlier and saying "this identity key belongs to user X, device 1, valid until T". The recipient checks
that certificate, so the server cannot see the sender, but the recipient can still be sure who it was.
Abuse is limited by "delivery tokens" derived from the recipient's profile key (blog, not in this
code).

**Evidence from the source.** Sealed sender v1 is a two-step KEM (`sealed_sender.rs:957-968` has the
pseudocode):

```
e_chain, e_cipherKey, e_macKey = HKDF(salt="UnidentifiedDelivery" || recipientIdentityPublic || e_pub, ikm=ECDH(recipientIdentityPublic, e_priv), info="")
e_ciphertext                   = AES_CTR(key=e_cipherKey, input=senderIdentityPublic)
s_cipherKey, s_macKey          = HKDF(salt=e_chain || e_ciphertext || e_mac, ikm=ECDH(recipientIdentityPublic, senderIdentityPrivate), info="")
s_ciphertext                   = AES_CTR(key=s_cipherKey, input=sender_certificate || message_ciphertext)
```

The first DH (ephemeral × recipient identity) hides the sender's identity key. The second (sender
identity × recipient identity) proves the sender holds that key. AES-CTR uses a zero nonce, which
is fine because every key is used once (`crypto.rs:30-36`), and MACs are truncated to 10 bytes
(`:63`). **Sealed sender v2** (`:1035-1038`, labels like `"Sealed Sender v2: r (2023-08)"`) is a
multi-recipient KEM: the message body is encrypted once, and each recipient device gets only a 32-byte
wrapped key plus a 16-byte authentication tag (pseudocode at `:1255-1272`). That matters for groups.
The version byte is `0x11` for v1 and `0x22`/`0x23` for v2 (`:631-635`).

**LIVE EXPERIMENT: sealing a message.** `bench.py` implements v1 from that pseudocode and seals a
real 66-byte `SignalMessage` together with libsignal's 282-byte sender certificate fixture:

```
sealed sender v1: inner message 66 B, sender certificate 282 B (libsignal test fixture), sealed blob 449 B; recipient recovers sender = True, body intact = True
  sender identity key appears in the blob in clear? False
sealed sender encrypt: 175.4 us
```

So a 2-character message goes out as 449 bytes. Most of that is the sender certificate.

**What the server still sees.** From the protocol and the code (the server is not part of libsignal,
so the last rows come from the specs and the blog):

| Visible to the server | Why |
|---|---|
| recipient account and device id | it has to deliver to a mailbox (Sesame §2.2) |
| time, size, sender's IP address | network level; sealed sender does not hide these |
| who fetched whose prekey bundle, and when | bundle requests (one-time prekeys are handed out per request) |
| the sender, for messages **not** sent sealed | normal authenticated send |
| the device list of every account | needed for the Sesame "is your device list current?" check |
| identity public keys | it distributes them, which is why safety numbers exist |
| ratchet public key, counters, message type | the `SignalMessage` header is not encrypted, but inside a sealed envelope it is hidden too |

Not visible: message contents, the sender of sealed messages, and any key that could decrypt
past or future messages.

## 9. Cost: time and bytes

**LIVE EXPERIMENT: timing** (`bench.py`, best of 5 in the quietest of 3 runs, 1 shared CPU; the
other runs were 2–4× slower):

| Operation | µs |
|---|---|
| encrypt one message, same chain (HMAC ×2, HKDF, AES-CBC, HMAC) | 21.6 |
| decrypt one message, same chain | 22.9 |
| one X25519 DH (includes building Python key objects) | 59.5 |
| one X25519 key generation | 29.7 |
| ping-pong: 2 messages, each causing a DH step (2 DH + 1 keygen each) | 429.4 |
| ML-KEM-1024 encapsulate / decapsulate / keygen | 23.0 / 35.9 / 105.6 |
| XEdDSA verify (my Python Montgomery→Edwards step + OpenSSL Ed25519) | 181.6 |
| PQXDH initiator: verify 2 signatures, 4 DH, encapsulate, HKDF, first DH step | 841.7 |
| PQXDH responder: 4 DH, decapsulate, HKDF | 316.5 |

In the chart, "PQXDH A" is the initiator (Alice) and "PQXDH B" the responder (Bob).

```mermaid
xychart-beta
    title "Cost per operation in µs (Python, best run)"
    x-axis ["enc", "dec", "DH", "KEM enc", "KEM dec", "XEdDSA", "PQXDH B", "pingpong", "PQXDH A"]
    y-axis "microseconds" 0 --> 900
    bar [21.6, 22.9, 59.5, 23.0, 35.9, 181.6, 316.5, 429.4, 841.7]
```

What to take from it: the symmetric ratchet is cheap, a few HMACs per message. The DH ratchet costs
about 3 X25519 operations per change of direction. In this setup ML-KEM-1024 encapsulation is
**cheaper** than one X25519 DH call, so the post-quantum part of the handshake costs bytes, not CPU.
The same was true for TLS ([40-tls13.md](40-tls13.md) section 7: about 2.3 KB and ~170 µs extra for
X25519MLKEM768). The absolute numbers include a lot of Python overhead. Rust libsignal will be
much faster, and I did not measure it.

**LIVE EXPERIMENT: sizes** (`bench.py`):

```
plaintext  wire  overhead   (SignalMessage = 1 version byte + protobuf + 8-byte MAC)
        0    66    66   ciphertext 16 B, header+framing 50 B
        1    66    65   ciphertext 16 B, header+framing 50 B
       15    66    51   ciphertext 16 B, header+framing 50 B
       16    82    66   ciphertext 32 B, header+framing 50 B
      100   162    62   ciphertext 112 B, header+framing 50 B
     1000  1059    59   ciphertext 1008 B, header+framing 51 B
with a 38-byte pq_ratchet field (typical SPQR chunk message, estimated): 106 B for 2 B of text
PreKeySignalMessage: X3DH-style 146 B, PQXDH 1720 B (Kyber ct 1569 B)
prekey bundle raw bytes: EC only 171 B; with Kyber-1024 prekey 1808 B (x10.6)
```

- Fixed per-message overhead: **50 bytes** of header and framing (version 1, ratchet key 35, two
  counters 4, ciphertext tag and length 2, MAC 8), plus 1–16 bytes of CBC padding. The real Signal
  app pads plaintexts to fixed buckets before encryption (an app-level detail I did not verify in
  this repo).
- The first message is 12× bigger with PQXDH (146 → 1720 B) because of the 1569-byte Kyber
  ciphertext (type byte + 1568).
- The prekey bundle grows from 171 to 1808 bytes of key material: identity key 33, signed prekey 33
  plus a 64-byte signature, one-time prekey 33, ids, and then the Kyber prekey 1569 plus another
  64-byte signature. The server API adds JSON/base64 framing, which I did not count.

In the chart: "msg" is a 2-byte message, "msg+SPQR" the same with the estimated 38-byte SPQR
field, "1st" the first (PreKey) message, and "bundle PQ" the bundle with the Kyber prekey.

```mermaid
xychart-beta
    title "Bytes: classic vs post-quantum (measured)"
    x-axis ["msg", "msg+SPQR", "1st X3DH", "1st PQXDH", "bundle EC", "bundle PQ"]
    y-axis "bytes" 0 --> 1900
    bar [66, 106, 146, 1720, 171, 1808]
```

## Things that make Signal special

- **Re-keying inside a session, every message.** A per-message hash ratchet gives forward secrecy;
  a DH step on every change of direction gives healing. In my run, all 7 message keys of a short
  chat were distinct, a thief with Bob's state could not read the 4 messages he had already read,
  and a passive thief lost access after the first round trip that used a key made after the theft.
- **Asynchronous start with no round trip.** 3–4 DH operations against keys Bob uploaded days ago,
  plus a KEM. Signatures only cover the prekeys, so the conversation itself stays deniable.
- **The spec and the code are close but not identical.** My ~200-line Python port reproduced
  libsignal's chain-key, X3DH, safety-number and XEdDSA test data. The differences I found are
  small: the MAC is cut to 8 bytes, the 64-bit floor of DR §8.6; two skip limits (25,000 jump, 2,000 stored)
  instead of one `MAX_SKIP`; old receiving chains kept instead of using `pn` (now dead code);
  the XEdDSA sign bit carried in the signature; the signed prekey reused as Bob's first ratchet key.
  The vectors also show that one old libsignal test has a mismatched key pair, which is why its two
  halves "differ from the Java test".
- **Post-quantum all the way.** PQXDH is mandatory (plain X3DH is rejected), and the Triple Ratchet
  mixes an ML-KEM-768 Braid key into every message key, spread out at 32 bytes per message with an
  erasure code. The handshake costs 10× the bytes; the CPU cost is small.
- **Metadata is treated as a separate problem.** Sealed sender hides the sender from the server using
  a two-step DH KEM and server-signed sender certificates (a 2-character message became 449 bytes).
  Recipients, timing, sizes, IPs and device lists remain visible.

## Where to start reading

1. Specs, in this order: X3DH §2–3 (short, with the DH diagram), PQXDH §2.2 (the KDF) and §3.3,
   Double Ratchet §2 (the pictures) and §3 (Python-like pseudocode for everything in section 3–4
   above), then DR §5–6 for SPQR and the Triple Ratchet, §7.2 for the KDF recipes and §8 for the
   security notes. Sesame §3 for multiple devices.
2. libsignal `rust/protocol/src`:
   - `pqxdh.rs` (`pqxdh_initiate` at `:194`, `pqxdh_accept` at `:326`) and `ratchet.rs` (session
     setup, SPQR initial state).
   - `ratchet/keys.rs` (KDF_RK, KDF_CK, message keys, with a test vector at the bottom).
   - `double_ratchet.rs` (`consume_message_key` `:203`, `dh_ratchet_step` `:271`, skipped keys).
   - `triple_ratchet.rs` (encrypt/decrypt, the commit-on-success rule).
   - `protocol.rs` (`SignalMessage::new`, `compute_mac`) and `proto/wire.proto`.
   - `session.rs` (`process_prekey_bundle` `:221`) and `session_management.rs` (`message_encrypt`
     `:71`, `message_decrypt` `:190`), then `tahini.rs`.
   - `sealed_sender.rs` (the doc comments on v1 at `:923-972` and v2 at `:1203-1310` are a small
     paper of their own) and `fingerprint.rs`.
3. `signalapp/SparsePostQuantumRatchet`: `README.md`, `src/lib.rs` (`send`/`recv`),
   `src/v1/chunked/states.rs` (the Braid states), `src/chain.rs`, `src/encoding/polynomial.rs`.
4. Related notes: [39-wireguard.md](39-wireguard.md) (Noise IK, another DH-mixing handshake but
   synchronous, with re-keying by time) and [40-tls13.md](40-tls13.md) (HKDF key schedule, forward
   secrecy from ephemeral DH, X25519MLKEM768 in practice).
5. Try it (the scratch scripts were deleted, but this is all it takes):
   ```bash
   python3 -m venv v && v/bin/pip install cryptography        # 50.x has X25519, HKDF, AES, ML-KEM
   # KDF_RK:  HKDF(SHA256, length=64, salt=root_key, info=b"WhisperRatchet").derive(dh_output)
   # KDF_CK:  hmac(ck, b"\x02") -> next chain key,  hmac(ck, b"\x01") -> message key seed
   # keys:    HKDF(SHA256, 80, salt=None, info=b"WhisperMessageKeys").derive(seed) -> aes|mac|iv
   # check against rust/protocol/src/ratchet/keys.rs test_chain_key_derivation:
   #   seed 8ab72d6f... -> cipher key bf51e9d7..., mac key c6c77d6a..., next chain 28e8f8fe...
   git clone --depth 1 https://github.com/signalapp/libsignal && cd libsignal/rust/protocol
   cargo test --test ratchet          # needs a Rust toolchain; I did not build it here
   ```

---

[← 42. DNS and BGP](42-dns-bgp.md) · [Index](README.md) · [44. Spanner and CockroachDB →](44-spanner-cockroachdb.md)
