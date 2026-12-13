# Passwords and identity on the web: slow hashes, one-time codes, tokens, OAuth and passkeys

Sources read: `P-H-C/phc-winner-argon2` at `f57e61e` (2021-06-25, the last commit; the reference
Argon2 code): `src/core.c`, `src/argon2.c`, `src/ref.c`, `src/opt.c`, `src/blake2/blamka-round-ref.h`,
`include/argon2.h`. `besser82/libxcrypt` at `174c24d` (2025-12-10): `lib/crypt-bcrypt.c`,
`lib/crypt-yescrypt.c`, `lib/alg-yescrypt-common.c`, `lib/alg-yescrypt.h`, `lib/hashes.conf`.
`jpadilla/pyjwt` at `16231ab` (2026-10-14, `__version__ = "2.15.1"`): `jwt/api_jws.py`,
`jwt/algorithms.py`, `jwt/jwks_client.py`. `duo-labs/py_webauthn` at `c9ba2b7` (2026-10-08,
`__version__ = "3.0.1"`): `webauthn/registration/verify_registration_response.py`,
`webauthn/authentication/verify_authentication_response.py`,
`webauthn/helpers/parse_authenticator_data.py`.
Specs and docs cited: RFC 9106 (Argon2), RFC 7914 (scrypt), RFC 4226 (HOTP), RFC 6238 (TOTP),
RFC 7515 (JWS), RFC 7518 (JWA, defines `none`), RFC 7519 (JWT), RFC 7517 (JWK/JWKS), RFC 8725 (JWT
best practices), RFC 6749 (OAuth 2.0), RFC 7636 (PKCE), RFC 9700 (OAuth security BCP), RFC 6265
(cookies), OpenID Connect Core 1.0, W3C WebAuthn Level 3, the OWASP Password Storage Cheat Sheet
(read 2026-11-04). GPU numbers come from published hashcat benchmarks: Chick3nman's
"Hashcat v6.2.6 benchmark on the Nvidia RTX 4090" gist (2022) and the hashcat v7.0.0 release notes
(2025, the first hashcat with Argon2).
Experiments: Python 3.11.6 in a venv with **argon2-cffi 25.1.0** (bindings 26.1.0, which bundle the
reference C code and report Argon2 version 0x13 = 19), **pyca/bcrypt 5.0.0**, **cryptography 50.0.2**
(its wheel links OpenSSL 4.0.3), **PyJWT 2.15.1**, **webauthn (py_webauthn) 3.0.1**, Flask 3.1.3 and
cbor2. `hashlib` uses the system OpenSSL 3.0.22. The system `libcrypt.so.1` is libxcrypt 4.4.33
(Debian `libcrypt1 1:4.4.33-2`), so it is older than the libxcrypt source I read. `mkpasswd` 5.5.17
(Debian `whois` package, installed for this note). The PyJWT and py_webauthn versions I ran are the
same versions as the source I read. All accounts, keys, servers and "users" are throwaway objects
made for these runs. Nothing talked to a real identity provider.
The test machine is a VM: 1 vCPU (Xeon, Ice Lake class, 2.6 GHz, 54 MiB L3), 2 GB RAM, shared with
other workloads, no GPU. Wall-clock time was about 2x CPU time for every hash, PBKDF2 included,
because the neighbours were busy. So the tables give **CPU time** (median of 5, configurations
interleaved).

## What it is

A website has to answer one question on every request: *who is this?* There are three steps.

1. **Enrolment and login.** The user proves who they are once, with something they know (a
   password), something they have (a phone that makes one-time codes, or a passkey), or both.
   The server has to store enough to *check* the proof later, and that stored data must be
   useless to a thief.
2. **Staying logged in.** After login the server gives the browser something to send with every
   later request. That is either a **session id** (a random key into a server-side table) or a
   **token** (a signed statement such as "this is alice until 12:05", usually a JWT).
3. **Logging in with someone else.** With **OAuth 2.0** an app gets permission to call an API on
   the user's behalf. With **OpenID Connect** (OIDC) an app learns who the user is from an
   identity provider such as Google or Okta. Both run on browser redirects and short-lived codes.

Each step has a classic failure. Stolen password databases get cracked offline at billions of
guesses per second. Token verifiers believe whatever algorithm the token names. Login codes get
intercepted. Users type their password into a look-alike phishing site. The mechanisms in this
note exist to fix those failures:

- **slow, salted, memory-hard password hashes** (bcrypt, scrypt, Argon2id, yescrypt) make each
  offline guess expensive;
- **TOTP** adds a second factor that changes every 30 seconds;
- **signature checks with a pinned algorithm**, and keys published as a **JWKS**, make tokens safe
  to verify;
- **PKCE** binds an OAuth code to the app that asked for it;
- **WebAuthn passkeys** replace the shared secret with a key pair. The private key never leaves
  the device, and it only signs for the real site's name.

Analogy: a password is a word you whisper to the guard. If someone steals the guard's notebook,
the slow hash means each guess at what the notebook says takes minutes instead of nanoseconds. A
passkey is a signet ring that only fits the seal of one particular door. A fake door gets
nothing useful, because the ring does not fit its seal.

```mermaid
flowchart TD
    user["user + browser"] -- "1. password, TOTP code<br/>or passkey signature" --> login["login handler"]
    login -- "hash with salt<br/>(Argon2id, bcrypt, yescrypt)" --> db[("user table<br/>salt + parameters + hash")]
    login -- "2. cookie or JWT" --> user
    user -- "3. sent with<br/>every request" --> api["application / API<br/>session lookup or signature check"]
    app["third-party app"] -- "4. OAuth code flow + PKCE" --> idp["authorization server<br/>OIDC provider"]
    idp -- "access token + ID token (JWT)" --> app
    idp -- "JWKS: public keys by kid" --> api
```

The parts and where they are covered:

| Piece | Spec | Code I read or ran | Section |
|---|---|---|---|
| Fast hash vs slow hash, salts, cracking cost | OWASP cheat sheet | `hashlib`, measured | 1 |
| bcrypt | Provos and Mazières 1999 (from memory), OWASP | `libxcrypt/lib/crypt-bcrypt.c` | 2 |
| scrypt, Argon2id | RFC 7914, RFC 9106 | `phc-winner-argon2/src/{core,ref}.c` | 3 |
| `/etc/shadow`, `$y$`, `$6$` | `crypt(5)`, `shadow(5)` | `libxcrypt/lib/crypt-yescrypt.c` | 4 |
| HOTP/TOTP | RFC 4226, RFC 6238 | my own 10-line implementation | 5 |
| Sessions, JWT, JWKS | RFC 7515/7517/7519/8725 | `pyjwt/jwt/api_jws.py`, `algorithms.py`, `jwks_client.py` | 6 |
| OAuth 2.0 + PKCE, OIDC | RFC 6749, RFC 7636, OIDC Core | my ~110-line Flask AS + client | 7 |
| Passkeys / WebAuthn | WebAuthn L3 | `py_webauthn` + my soft authenticator | 8 |

## 1. Why fast hashes fail: salts, work factors and the price of a guess

A **hash function** such as SHA-256 maps any input to a fixed-size fingerprint. Nobody knows how
to run it backwards. But a thief with a stolen hash does not need to run it backwards. They
*guess*: hash "password1", compare, hash "letmein", compare, and so on. This is **offline
cracking**. Nothing rate-limits it, and the only cost is computation. SHA-256 and MD5 were
designed to be *fast*, so a single GPU tries billions of guesses per second.

Two fixes, and they do different jobs:

- A **salt** is a random value (16 bytes is typical) stored next to the hash and mixed into it.
  Equal passwords then get different hashes. One guess no longer tests every user at once, and a
  precomputed table ("rainbow table") of `hash(password)` is useless. A salt does **not** make any
  single guess slower.
- A **work factor** makes every guess cost real time (iterations: PBKDF2, bcrypt) or real time
  *and* memory (scrypt, Argon2, yescrypt). The legitimate server pays it once per login. The
  attacker pays it once per guess.

A **pepper** is a further secret key mixed into every hash and kept *outside* the database (in an
HSM or in config). It only helps when the database leaks and the pepper does not (OWASP).

**Experiment: one core, every hash family.** `hashbench.py` calls each function with a 28-byte
password and a 16-byte salt. It runs 5 interleaved rounds and reports the median CPU time. MD5 and
SHA-256 were also run through `openssl speed -bytes 16` to get the C speed without Python call
overhead. A separate process per configuration reads `VmHWM` (peak resident memory) from
`/proc/self/status`. (`ru_maxrss` reported 291 MiB for a bare import under gVisor, so I did not
trust it.)

```python
"pbkdf2-600k": lambda: hashlib.pbkdf2_hmac("sha256", pw, salt, 600_000),
"bcrypt-12":   lambda: bcrypt.hashpw(pw, bcrypt.gensalt(12)),
"scrypt-2^17-r8": lambda: hashlib.scrypt(pw, salt=salt, n=2**17, r=8, p=1, maxmem=200*2**20),
"argon2id-19M-t2": lambda: hash_secret_raw(pw, salt, 2, 19*1024, 1, 32, Type.ID),
```

| Configuration | Who recommends it | Median CPU ms per hash | Guesses/s on this core | Peak RSS added |
|---|---|---|---|---|
| MD5 (C, `openssl speed`) | nobody, for passwords | 0.000164 | 6.11 M | 0 |
| SHA-256 (C, SHA-NI) | nobody, for passwords | 0.000131 | 7.64 M | 0 |
| MD5 via `hashlib` (Python call overhead included) | | 0.00042 | 2.36 M | 0 |
| PBKDF2-HMAC-SHA256, 100k iterations | old OWASP value | 25.0 | 40 | 0 |
| PBKDF2-HMAC-SHA256, 600k iterations | OWASP (FIPS case) | 133.4 | 7.5 | 0 |
| bcrypt cost 10 | OWASP minimum | 56.6 | 17.7 | ~4 KiB of state (not visible) |
| bcrypt cost 12 | common default | 237.8 | 4.2 | " |
| bcrypt cost 14 | | 946.7 | 1.06 | " |
| scrypt N=2^17, r=8, p=1 | OWASP | 373.3 | 2.7 | +128 MiB |
| Argon2id m=19 MiB, t=2, p=1 | OWASP first choice | 22.6 | 44 | +19 MiB |
| Argon2id m=64 MiB, t=3, p=1 | RFC 9106 §4 "second recommended" (which uses p=4) | 151.0 | 6.6 | +64 MiB |
| Argon2id m=256 MiB, t=1, p=1 | | 299.8 | 3.3 | +254 MiB |

The RSS column matches the parameters exactly. A fresh Python process with the libraries
imported sits at 17 MiB. It peaks at 36, 81 and 271 MiB for Argon2id at 19, 64 and 256 MiB,
and at 145 MiB for scrypt with 128·r·N = 128 MiB. The memory really is allocated and touched,
not just reserved. Each bcrypt cost step doubles the time, because cost is a base-2 logarithm (section 2):
10 → 12 → 14 gave 56.6 → 237.8 → 946.7 ms, which is 4.2x and 4.0x per two steps.

```mermaid
xychart-beta
    title "CPU ms per hash, one core"
    x-axis ["PB 100k", "PB 600k", "bc 10", "bc 12", "scrypt", "A2 19M", "A2 64M", "A2 256M"]
    y-axis "ms" 0 --> 400
    bar [25.0, 133.4, 56.6, 237.8, 373.3, 22.6, 151.0, 299.8]
```

**What an attacker gets.** A GPU runs thousands of hashes side by side. The table puts my
single-core numbers next to published RTX 4090 numbers. I did not run a GPU. Where hashcat
benchmarked different parameters, I scaled linearly and mark it as an inference. Keyspaces:
8 lowercase letters = 26^8 = 2.09 × 10^11. Four words drawn at random from the EFF 7,776-word
diceware list = 7776^4 = 3.66 × 10^15 (about 51.7 bits). The time is for the *whole* space on
**one** 4090. On average an attacker finds the password in half that time. Real attackers try
dictionaries and rules first, so a human-chosen 8-letter word falls far sooner.

| Hash | This core, H/s | RTX 4090, H/s | Source of GPU number | GPU / core | 8 lowercase | 4 diceware words |
|---|---|---|---|---|---|---|
| MD5 | 6.11 M | 164.1 G | 4090 gist, mode 0 | 26,858x | **1.3 s** | 6.2 hours |
| SHA-256 | 7.64 M | 21.98 G | gist, mode 1400 | 2,876x | 9.5 s | 1.9 days |
| sha512crypt `$6$`, 5000 rounds | 667 | 1.18 M | gist, mode 1800 | 1,769x | 2.0 days | 98 years |
| PBKDF2-SHA256, 600k | 7.5 | ~14.8 k | gist mode 10900 (1k iters: 8,865.7 kH/s) ÷ 600, inference | 1,971x | 164 days | 7,800 years |
| bcrypt cost 10 | 17.7 | ~5,750 | gist mode 3200 at cost 5 (184.0 kH/s) ÷ 32, inference | 326x | 1.2 years | 20,000 years |
| bcrypt cost 12 | 4.2 | ~1,440 | same ÷ 128, inference | 342x | 4.6 years | 81,000 years |
| Argon2id 64 MiB, t=3, p=1 | 6.6 | 1,703 | hashcat 7.0.0 release notes (m=65536, t=3, p=1) | **257x** | 3.9 years | 68,000 years |
| Argon2id 19 MiB, t=2, p=1 | 44 | ~8,600 | 1,703 × (64·3)/(19·2), inference | 194x | 281 days | 13,500 years |

The column to read is **GPU / core**. For MD5 one GPU equals 27,000 of my cores. For Argon2id at
64 MiB it equals 257, and for bcrypt about 340. The hashcat 7.0.0 notes also list an Intel
i7-14700K CPU at 96 H/s for that Argon2id setting, so a whole 20-core desktop CPU is 1/18 of the
GPU. Memory-hard hashes do not stop GPUs. They take away most of the GPU's advantage, because a
GPU has ~24 GB of memory and a memory bus, not 16,000 independent memories (section 3,
[34-cpu.md](34-cpu.md) §2 on bandwidth).

Money, as an inference from one public price. An 8x RTX 4090 rental was listed at $5.806/hour
on vast.ai (hashcat forum thread 11750, January 2024), which is about $0.73 per GPU-hour. At that
price, all 8-letter lowercase passwords cost about $0.0003 to try against MD5 and about $29,000
against bcrypt cost 12. A 4-word passphrase behind MD5 costs about $4.50. Behind Argon2id at
64 MiB it costs about $430 million.

## 2. bcrypt: an expensive key schedule, a log-2 cost, and the 72-byte cliff

bcrypt (1999) is built on the Blowfish cipher. Blowfish has a slow **key schedule**: the step
that turns a key into the cipher's internal tables. bcrypt ("EksBlowfish", expensive key
schedule) runs that setup `2^cost` times, alternating the password and the salt as the key. The
internal state is four S-boxes of 256 32-bit words (4 KiB) plus an 18-word P-array, and every
round does data-dependent lookups into it. 4 KiB per guess is small next to Argon2's megabytes,
but (the usual explanation, not something I measured) it is too big for GPU registers and forces
slower shared-memory lookups. That is why bcrypt resists GPUs better than PBKDF2: 342x
vs 1,971x in the table above.

The loop in `libxcrypt/lib/crypt-bcrypt.c` `BF_crypt()` (line 720) reads almost like the paper:

```c
count = (BF_word) 1 << ((setting[4] - '0') * 10 + (setting[5] - '0'));   /* :742, "$2b$12$" -> 4096 */
BF_set_key (key, data->expanded_key, data->ctx.P, flags_by_subtype[...]);
/* first: encrypt a running block, XORing in the salt, to fill P and all four S-boxes */
do {
    for (i = 0; i < BF_N + 2; i += 2) {          /* P ^= expanded password */
        data->ctx.P[i] ^= data->expanded_key[i]; ...
    }
    ... BF_body ();                              /* re-encrypt all of P and S (521 blocks) */
    ... P ^= salt words ... BF_body ();          /* then the same with the salt as key */
} while (--count);                               /* :818 */
```

A stored bcrypt string carries everything needed to verify it:
`$2b$12$q/0FMK15A9XK5tuSYD18B.XSRYBVDVUYfsIB8SlUHVy8OYIPeYpFe` is prefix `2b`, cost `12`, then 22
characters of salt (128 bits in bcrypt's own base-64 alphabet), then 31 characters of hash
(184 bits). The prefixes exist because of history. `BF_set_key` (line 565) documents a
sign-extension bug in old implementations. `$2x$` reproduces the bug, `$2a$` adds a
collision-avoidance safety measure, and `$2b$`/`$2y$` are the correct algorithm.

**The 72-byte limit** comes from the key setup, not from a policy choice. `BF_set_key` fills
18 P-array words of 4 bytes each, so it reads 72 bytes. When the password runs out it wraps
around, including the terminating NUL (line 631):

```c
for (i = 0; i < BF_N + 2; i++) {          /* BF_N = 16, so 18 words = 72 bytes */
    for (j = 0; j < 4; j++) {
        tmp[0] <<= 8; tmp[0] |= (unsigned char) *ptr;
        if (!*ptr) ptr = key; else ptr++;  /* wrap to the start; byte 73+ is never read */
```

**Experiment: truncation.** Two 95-byte passwords that share their first 72 bytes:

```python
a = b"A" * 72 + b"-this-suffix-is-ignored"; b = b"A" * 72 + b"-completely-different"
lib.crypt(a, b"$2b$04$abcdefghijklmnopqrstuu") == lib.crypt(b, ...)   # system libxcrypt via ctypes
```

| Test | Result |
|---|---|
| libxcrypt `crypt(a) == crypt(b)` | **True**: different passwords, same hash |
| 18 × "🔑" (4 UTF-8 bytes each = 72 bytes) vs 19 × "🔑" | **True**: the 19th character is ignored |
| pyca/bcrypt 5.0.0 `hashpw(a, ...)` | `ValueError: password cannot be longer than 72 bytes, truncate manually if necessary` |
| `crypt(base64(HMAC-SHA256(pepper, a)))` vs same for `b` | False: pre-hashing restores the difference |

So the limit is in bytes, not characters. A user with a passphrase in a non-Latin script reaches
it after about 24 characters. pyca/bcrypt changed in 5.0 from silently truncating to raising
an error. The C `crypt()` still truncates silently. OWASP's advice: enforce 72 bytes, or
pre-hash as `bcrypt(base64(hmac-sha384(password, pepper)))`. Use base64 because a raw digest can
contain a NUL byte, and C bcrypt stops reading at a NUL. Use a keyed HMAC because a plain
`bcrypt(sha(pw))` lets an attacker "shuck" it: they test leaked unsalted SHA hashes from *other*
breaches against the inner layer.

**Experiment: salts.** argon2-cffi's `PasswordHasher().hash("hunter2")` three times gives three
different strings that all verify. Unsalted SHA-256 gives one value three times:

```
$argon2id$v=19$m=65536,t=3,p=4$DgSoqvr3TRQO26FZaZcZXw$eMN1YEoZ349VN55bDS6XKz4DS5HYyOAZDjYWk27xGhU
$argon2id$v=19$m=65536,t=3,p=4$E4+wYNSt2iUfqfFGpt7SOg$VS2OMvTaHWvxC0IWN+IW+tjfSEs+P89asV4Ao0siJRM
$argon2id$v=19$m=65536,t=3,p=4$wG9C0j2yzDMYYzq78y8lHw$5mzT05Iq/53/21SIkC1gFJUGiEpOCbGnIy9ckc6L7Ro
unsalted sha256 x3: {'f52fbd32b2b3b86f'}
```

The string format (the "PHC string format") stores the parameters in the hash. The library
default is m=65536 KiB, t=3, p=4, which is RFC 9106's second recommended option. Because the
parameters travel with each hash, a server can raise them later and re-hash each user at their
next successful login.

## 3. scrypt and Argon2id: making each guess need its own memory

**Memory-hard** means the function needs a large block of RAM to compute at normal speed, and
using less RAM costs a lot more time. The point is economic. On a GPU or ASIC, arithmetic units
are cheap and plentiful, but memory capacity and bandwidth are limited and shared. If every
guess needs 64 MiB, a 24 GB card can run at most ~380 guesses at once, not tens of thousands,
and they all compete for one memory bus. (This is the same bandwidth wall as in
[34-cpu.md](34-cpu.md) §1-2.)

**scrypt** (Percival 2009, RFC 7914) fills an array V of N blocks of 128·r bytes with a chain of
Salsa20/8 mixes. Then it reads V back N times, at indexes chosen by the current state.
**Argon2** (PHC winner 2015, RFC 9106) works the same way with 1 KiB blocks and a BLAKE2b-based
mixing function. It adds lanes (parallelism p), passes (t) and a choice of how to pick
addresses:

- **Argon2d**: the next block to read depends on data computed so far, so on the password.
  This is the hardest to trade memory for time. But the memory access pattern leaks
  information through cache-timing side channels.
- **Argon2i**: addresses come from a counter-driven pseudo-random generator, so they do not
  depend on the password. This is safe against side channels, but more open to
  time-memory tradeoffs.
- **Argon2id**: Argon2i for the first half of the first pass, then Argon2d. RFC 9106 §4 says
  Argon2id "MUST be supported" by implementations.

The switch is two lines in `src/ref.c:104-107` `fill_segment()`:

```c
data_independent_addressing =
    (instance->type == Argon2_i) ||
    (instance->type == Argon2_id && (position.pass == 0) &&
     (position.slice < ARGON2_SYNC_POINTS / 2));          /* ARGON2_SYNC_POINTS = 4 slices */
...
if (data_independent_addressing) {
    pseudo_rand = address_block.v[i % ARGON2_ADDRESSES_IN_BLOCK];   /* from next_addresses() */
} else {
    pseudo_rand = instance->memory[prev_offset].v[0];               /* from the data: Argon2d */
}
ref_lane  = ((pseudo_rand >> 32)) % instance->lanes;                /* :163 */
ref_index = index_alpha(instance, &position, pseudo_rand & 0xFFFFFFFF, ref_lane == position.lane);
fill_block(instance->memory + prev_offset, ref_block, curr_block, /*with_xor=*/pass != 0);
```

`index_alpha()` (`src/core.c:189`) maps the 32-bit random value onto the blocks that may be
referenced. It squares the value first (`x*x >> 32`, then `size - 1 - size*x >> 32`), which
skews the choice toward *recent* blocks (RFC 9106 §3.4.2 describes the same mapping). `fill_block()` (`src/ref.c:39`) XORs the previous block with the
reference block and runs the BLAKE2b round on 16-word columns and then on rows. The round uses a
multiplication added by the Lyra2 team (`blamka-round-ref.h:25`):
`fBlaMka(x, y) = x + y + 2 * lo32(x) * lo32(y)`. The multiply makes ASICs need a real
multiplier, not just adders. `initial_hash()` (`core.c:538`) hashes p, output length, m, t,
version, type, password, salt, secret (pepper) and associated data into the 64-byte seed `H0`.
The output is compared with `argon2_compare()` (`argon2.c:239`), a constant-time loop.

```mermaid
flowchart LR
    h0["H0 = BLAKE2b(p, len, m, t, v, type,<br/>password, salt, secret, ad)"] --> b0["blocks 0 and 1<br/>of each lane"]
    b0 --> s0["pass 0, slices 0-1<br/>addresses from counter<br/>(Argon2i part)"]
    s0 --> s1["pass 0, slices 2-3<br/>address = prev block v[0]<br/>(Argon2d part)"]
    s1 --> p1["passes 1..t-1<br/>data-dependent, XOR into old block"]
    p1 --> fin["XOR last block of every lane<br/>then BLAKE2b-long -> tag"]
    s0 -.-> cmp["each new block =<br/>G(prev block, ref block)<br/>1 KiB, BlaMka rounds"]
    s1 -.-> cmp
    p1 -.-> cmp
```

**Experiment: time vs memory, and the L3 cliff.** I swept m with p=1 and computed CPU ms per
MiB per pass. Each new block reads two 1 KiB blocks and writes one, so a rough "bytes touched"
figure is 3·m·t. That figure is an estimate, not a measured memory bandwidth.

| m | t=1 ms | t=3 ms | ms per MiB·pass (t=3) | ≈ GB/s touched (t=3) |
|---|---|---|---|---|
| 1 MiB | 0.5 | 1.3 | 0.43 | 7.2 |
| 4 MiB | 2.0 | 5.5 | 0.46 | 6.9 |
| 16 MiB | 8.2 | 25.0 | 0.52 | 6.0 |
| 64 MiB | 66.8 | 139.7 | 0.73 | 4.3 |
| 128 MiB | 147.3 | 303.8 | 0.79 | 4.0 |

```mermaid
xychart-beta
    title "Argon2id ms per MiB-pass"
    x-axis ["1 MiB", "4 MiB", "16 MiB", "64 MiB", "128 MiB"]
    y-axis "ms" 0 --> 1.2
    line [0.50, 0.51, 0.51, 1.04, 1.15]
    line [0.43, 0.46, 0.52, 0.73, 0.79]
```

(Pale upper line t=1, dark lower line t=3.) Up to 16 MiB the cost is flat at ~0.5 ms per MiB·pass, because
the whole array fits in this CPU's 54 MiB L3. At 64 and 128 MiB it rises by 1.4-2x. The working
set no longer fits, so references go to DRAM. t=1 suffers more because its single pass also pays
for the first touch of every fresh page (the page faults). This is the property the defender
wants. Past the cache size, the cost is set by the memory system, and a GPU cannot speed that up
as much as arithmetic.

Two more measurements on the same 64 MiB, t=3 hash:

| Variant | Median CPU ms |
|---|---|
| Argon2i | 122 |
| Argon2d | 123 |
| Argon2id | 121 |
| Argon2id p=1 (wall) / p=4 (wall) | 281 / 183 (CPU 127 / 123) |

The three types cost the same. Only the address source differs. On one vCPU, p=4 spends the same
CPU time. Its wall time was lower in 7 interleaved runs, but wall time here is dominated by
neighbours, so I do not draw a conclusion from it. On a real multi-core server p=4 spreads the
work over 4 cores. An attacker gets that parallelism anyway, so p is a latency knob for the
defender and not extra security. OWASP says the same: increasing p "does not multiply the total
memory".

## 4. How Linux stores passwords: `/etc/shadow` and the `$id$` crypt format

Linux keeps public account data in `/etc/passwd` (readable by all) and the hashes in
`/etc/shadow` (mode 0640, root:shadow). Each shadow line has 9 colon-separated fields. The hash
field uses the **modular crypt format** `$id$params$salt$hash`, and `crypt(3)` in libxcrypt
dispatches on the `id`. `lib/hashes.conf` lists the prefixes and the distributions that
default to each one:

| Prefix | Algorithm | Flags in `hashes.conf` (who uses it) |
|---|---|---|
| `$y$` | yescrypt | `STRONG,DEFAULT,ALT,DEBIAN,FEDORA` |
| `$gy$`, `$sm3y$` | yescrypt with GOST / SM3 pre-hashing | `STRONG,ALT` / `STRONG,EULER,KYLIN` |
| `$7$` | scrypt | `STRONG` |
| `$2b$` (`$2y$`, `$2a$`, `$2x$`) | bcrypt | `STRONG,DEFAULT,…,OPENBSD,…,SUSE` (`$2x$` is not `STRONG`) |
| `$6$` | sha512crypt (5000 rounds by default) | `STRONG,DEFAULT,GLIBC,FREEBSD,SOLARIS` |
| `$5$` | sha256crypt | `GLIBC,FREEBSD,SOLARIS` |
| `$1$` | md5crypt | `GLIBC,FREEBSD,…` (not `STRONG`) |
| none (13 chars) | descrypt, 1970s DES crypt | `GLIBC,…` (not `STRONG`) |

**Experiment: a throwaway user.** I created a user with no home directory and a test password,
read only that user's line, and deleted the user:

```bash
sudo useradd -M -s /usr/sbin/nologin pwtest71
echo 'pwtest71:hunter2-test' | sudo chpasswd
sudo getent shadow pwtest71 | python3 -I shadow.py   # parse + verify via ctypes crypt()
sudo userdel pwtest71
```

```
pwtest71:$y$j9T$Va5XUd7mLheRkUvQ7aiFA/$8EXWUQZE4vMm6dGpMbAAYavT8vvUbxa6ZCVnn5m0hH8:20761:0:99999:7:::
```

| Field | Value | Meaning |
|---|---|---|
| 1 login | `pwtest71` | |
| 2 hash | `$y$j9T$Va5X…FA/$8EXW…hH8` | yescrypt, params `j9T`, 22-char salt, 43-char hash = 32 bytes |
| 3 lastchg | `20761` | days since 1970-01-01 = 2026-11-04 |
| 4 min / 5 max / 6 warn | `0 / 99999 / 7` | password ageing: none, "never", warn 7 days |
| 7 inactive / 8 expire / 9 reserved | empty | |

The hash method came from PAM. `/etc/pam.d/common-password` has `pam_unix.so obscure yescrypt`,
and that wins over the `ENCRYPT_METHOD SHA512` line in `/etc/login.defs`. For the rest of the real
`/etc/shadow` I only counted field counts and hash prefixes. All lines have 9 fields. 17 accounts
have `*` and 21 have `!` in the hash field (no usable password), 2 have an empty field, and the
only `$y$` line was my test user.

**Decoding `j9T`.** The parameters are variable-length integers in crypt's base-64 alphabet
(`./0-9A-Za-z`). I ported `decode64_uint32()` (`alg-yescrypt-common.c:106`) to Python. The
encoder `yescrypt_encode_params_r()` (line 586) writes flavor, log2(N) and r in that order:
`j` → flavor 0x2f, `9` → N = 2^12, `T` → r = 32. The flavor 0x2f is `YESCRYPT_RW` plus
`ROUNDS_6 | GATHER_4 | SIMPLE_2 | SBOX_12K` shifted right by 2 (`alg-yescrypt.h:92-125`). Memory
is 128·r·N = 128 × 32 × 4096 = **16 MiB**. That is libxcrypt's default cost 5
(`crypt-yescrypt.c:154-164`): for cost ≥ 3 it uses r = 32 (4 KiB blocks) and N = 2^(cost+7). The
comment explains that r = 8 is for ≤ 2 MiB and r = 32 above that, matched to "typical per-core
last-level cache sizes". The digest verified with the right password and not with
`hunter3-test`.

**Experiment: what each format costs** (system libxcrypt 4.4.33 via `ctypes`, median of 5 CPU):

| Setting | Memory | CPU ms per check |
|---|---|---|
| `$1$` md5crypt | ~0 | 0.1 |
| `$6$` sha512crypt, default 5000 rounds | ~0 | 1.5 |
| `$y$j7T$` yescrypt cost 3 | 4 MiB | 3.1 |
| `$y$j9T$` yescrypt cost 5 (default) | 16 MiB | 12.9 |
| `$y$jBT$` yescrypt cost 7 | 64 MiB | 53.8 |
| `$y$jCT$` yescrypt cost 8 | 128 MiB | 115.2 |
| `$6$rounds=656000$` | ~0 | 193.6 |
| `$2b$12$` bcrypt | 4 KiB | 205.4 |

`mkpasswd -m yescrypt -R 7` had a maximum RSS of 67 MB and `-R 8` 133 MB, which matches 64 and
128 MiB. One mistake is also worth reporting: `mkpasswd -m yescrypt -R 11` asks for
128 × 32 × 2^18 = **1 GiB**, and the VM's OOM killer killed it. A cost that is too high on a
login server is a self-inflicted denial of service.

Default yescrypt (16 MiB, 13 ms) is cheaper than default bcrypt-12 here, but it needs 4,000 times
more memory. Default `$6$` at 1.5 ms is the weak spot. The 4090 gist shows sha512crypt at
1.18 MH/s, which puts an 8-letter lowercase password at 2 days.

## 5. TOTP: a shared secret, a clock, and dynamic truncation

**HOTP** (RFC 4226) turns a shared secret key K and a counter C into a short code:
`HMAC-SHA1(K, C)`, then "dynamic truncation". The low 4 bits of the last byte choose an offset,
and 31 bits read from that offset are reduced mod 10^digits. **TOTP** (RFC 6238) sets
C = floor(unix_time / 30). The secret is usually sent to the phone once, as a QR code of an
`otpauth://totp/...?secret=<base32>` URI. After that, phone and server both compute the code from
the clock, and no network is needed.

```mermaid
flowchart LR
    t["unix time"] -- "div 30" --> c["counter C<br/>8 bytes big-endian"]
    k["shared secret K<br/>(base32 in the QR code)"] --> h["HMAC-SHA1(K, C)<br/>20 bytes"]
    c --> h
    h -- "low 4 bits of byte 19 = offset" --> tr["4 bytes at offset<br/>AND 0x7FFFFFFF"]
    tr -- "mod 10^6" --> code["6-digit code"]
```

**Experiment: the whole thing, checked against the RFC vectors.**

```python
def hotp(key, counter, digits=8, algo="sha1"):
    mac = hmac.new(key, struct.pack(">Q", counter), algo).digest()
    off = mac[-1] & 0x0F                                  # RFC 4226 §5.3
    code = struct.unpack(">I", mac[off:off + 4])[0] & 0x7FFFFFFF
    return str(code % 10 ** digits).zfill(digits)
def totp(key, t, step=30, digits=8, algo="sha1"):
    return hotp(key, int(t) // step, digits, algo)
```

RFC 6238 Appendix B uses the ASCII key `12345678901234567890`, repeated to 20/32/64 bytes for
SHA-1/256/512, and 8 digits:

| Unix time | SHA-1 | SHA-256 | SHA-512 | vs RFC |
|---|---|---|---|---|
| 59 | 94287082 | 46119246 | 90693936 | OK |
| 1111111109 | 07081804 | 68084774 | 25091201 | OK |
| 1111111111 | 14050471 | 67062674 | 99943326 | OK |
| 1234567890 | 89005924 | 91819424 | 93441116 | OK |
| 2000000000 | 69279037 | 90698825 | 38618901 | OK |
| 20000000000 | 65353130 | 77737706 | 47863826 | OK |

All 18 codes match, and so do RFC 4226 Appendix D's ten 6-digit HOTP values for counters 0-9
(`755224, 287082, …, 520489`). The last row is past 2038, which is why the counter is 8 bytes.

What TOTP does and does not buy you, from the RFCs and from reasoning. The server must store K
in a recoverable form, so a database leak leaks every second factor unless K is encrypted with a
key kept elsewhere. A 6-digit code has 10^6 values, so the server must rate-limit attempts
(RFC 4226 §7.3), and it usually accepts ±1 time step for clock drift. RFC 6238 §5.2 also says to
reject a code that was already used. Most importantly, a phishing site can ask for the code and
relay it to the real site within the 30 seconds. TOTP stops credential stuffing (reusing a
password leaked elsewhere). It does not stop real-time phishing. Section 8 does.

## 6. Sessions vs tokens, JWTs, and the `alg` header that must not be trusted

After login the server can do one of two things:

- **Session id**: store `{session_id: user, expiry, ...}` on the server and give the browser
  only a random id in a cookie (`HttpOnly; Secure; SameSite=Lax`). Every request needs a lookup.
  Logout or revocation is a delete.
- **Self-contained token**: give the client a *signed* statement of the claims. Any service with
  the key can verify it without a database. But a token stays valid until it expires, unless
  you add a deny-list, and that brings back the lookup. In practice access tokens get short
  lifetimes (minutes) and are paired with a refresh token that the server can revoke.

```mermaid
stateDiagram-v2
    direction LR
    Session: Session<br/>each request looks up the row
    JWT: JWT<br/>each request checks signature and exp
    [*] --> Anonymous
    Anonymous --> Session: login, store row
    Session --> Anonymous: logout, delete row
    Anonymous --> JWT: login, sign claims
    JWT --> Refresh: exp passed
    Refresh --> JWT: refresh ok
    Refresh --> Anonymous: refresh revoked
```

**A JWT** (RFC 7519) is a JWS (RFC 7515) in compact form:
`base64url(header) . base64url(payload) . base64url(signature)`, where the signature covers the
ASCII string `header.payload`. **base64url** is base64 with `-_` instead of `+/` and no `=`
padding, so it is safe in URLs and headers. It is an *encoding*, not encryption: anyone can read
the payload. It is also the opposite of compression: 3 bytes become 4 characters (see
[62-compression.md](62-compression.md) §1 on entropy). The signature algorithms are defined in
RFC 7518 (JWA): `HS256` = HMAC-SHA256 with a shared secret, `RS256` = RSA PKCS#1 v1.5,
`ES256` = ECDSA P-256, and also `none` = "no signature".

**Experiment: make one and take it apart by hand.**

```
HS256: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ... (199 chars)
header : {"alg":"HS256","typ":"JWT"}
payload: {"sub":"alice","iss":"https://auth.local","aud":"api","iat":1793794893,"exp":1793795193}
sig    : 697f72c5…0cd823aa  32 bytes
manual HMAC-SHA256(secret, "header.payload") == sig: True
ES256: 266 chars, signature 64 bytes (raw r||s, not DER as in X.509)
tampered payload (sub=admin, old ES256 signature) -> InvalidSignatureError
```

Size and cost per operation (PyJWT, 300 iterations, CPU µs; the payload has 5 claims):

| alg | Token bytes | Sign µs | Verify µs |
|---|---|---|---|
| HS256 | 204 | 15 | 26 |
| ES256 | 247 | 40 | 87 |
| RS256 (2048-bit) | 503 | 275 | 49 |
| (session id: 32 random bytes, base64url) | 43 | — | 0.038 for an in-process dict lookup |

RSA signs slowly and verifies quickly, ECDSA is the reverse, and RS256 tokens are twice as large.
A session-id lookup in a real store (Redis, a database) costs a network round trip, not 38 ns. That
round trip is what tokens avoid. For how ECDSA and EdDSA signatures work, see
[43-signal.md](43-signal.md) §2 (XEdDSA).

**The classic attacks.** Both come from the same design choice: the header names the algorithm,
and the attacker writes the header. RFC 8725 §2.1 and §3.1 tell verifiers not to let the token
choose.

1. **`alg: none`**. The attacker sends `{"alg":"none"}`, any payload, and an empty signature. A
   verifier that dispatches on `alg` accepts it.
2. **RS256 → HS256 confusion**. The server verifies RS256 tokens with its *public* key, which
   is, as the name says, public. The attacker makes a token with `alg: HS256` and computes
   `HMAC-SHA256(key = public-key PEM bytes, header.payload)`. A verifier that calls
   `verify(token, key)` and lets the header choose HMAC will use those same PEM bytes as the HMAC
   secret, and the token checks out.

```mermaid
flowchart TD
    tok["token header says alg=?"] --> naive{"naive verifier:<br/>switch on header alg"}
    naive -- "none" --> acc1["accept, no signature checked"]
    naive -- "HS256" --> hm["HMAC with the configured key<br/>(the RSA public key PEM!)"]
    hm --> acc2["attacker computed the same HMAC<br/>from the public key: accept"]
    naive -- "RS256" --> rs["RSA verify: correct"]
    tok --> pyjwt{"PyJWT: alg in algorithms=[...]?<br/>api_jws.py:415"}
    pyjwt -- "no" --> rej1["InvalidAlgorithmError"]
    pyjwt -- "HS256 allowed but key is PEM" --> rej2["InvalidKeyError<br/>algorithms.py:346-360"]
    pyjwt -- "yes, RS256" --> ok["verify with RSA"]
```

**Experiment: a deliberately naive verifier vs PyJWT.** `naive_verify()` (about 15 lines) reads `alg`
from the header and branches on it. The same 2048-bit RSA public key PEM is passed to both
verifiers.

| Token | naive verifier | PyJWT `algorithms=["RS256"]` | PyJWT `algorithms=["RS256","HS256"]` |
|---|---|---|---|
| legit RS256, sub=alice | alice | alice | alice |
| `alg: none`, sub=admin, empty sig | **admin** | `InvalidAlgorithmError: The specified alg value is not allowed` | same |
| `alg: HS256`, HMAC keyed with the public PEM, sub=admin | **admin** | `InvalidAlgorithmError` | `InvalidKeyError: The specified key is an asymmetric key or x509 certificate and should not be used as an HMAC secret.` |
| any token, `algorithms=` omitted | | `DecodeError: It is required that you pass in a value for the "algorithms" argument` | |
| expired (`exp` 10 s ago) | | `ExpiredSignatureError` | |
| `aud` mismatch | | `InvalidAudienceError` | |

PyJWT has three layers of defence, all visible in the source:

- `api_jws.py:247`: `decode()` refuses to run without an `algorithms` allow-list when it
  verifies a signature.
- `api_jws.py:415`: `if not alg or (algorithms is not None and alg not in algorithms): raise
  InvalidAlgorithmError`. When the key is a `PyJWK` (from a JWKS), lines 417-427 also require the
  header `alg` to equal the key's own algorithm. The comment there says this check exists so the
  allow-list does not "degenerate into a string compare".
- `algorithms.py:346-360` `HMACAlgorithm.prepare_key()`: refuses PEM, SSH and DER keys, and
  (just below) JSON blobs, as HMAC secrets. It carries the comment "Defense against
  algorithm-confusion attacks". This layer is what saved the second column when I allowed both
  algorithms. `none` is a real algorithm object (`NoneAlgorithm`, line 284) that only accepts
  `key=None`, and it must be named in `algorithms` explicitly.

**Key rotation with JWKS.** A **JWK Set** (RFC 7517) is a JSON document such as
`{"keys":[{"kty":"EC","crv":"P-256","x":…,"y":…,"kid":"k1","alg":"ES256","use":"sig"}]}`,
published by the issuer at its `jwks_uri`. Each token header carries a `kid`, and verifiers look
up the key with that id. To rotate keys, publish the new key, wait until every verifier's cache
has picked it up, then start signing with it, and remove the old key once its tokens have
expired. Section 7's experiment shows what happens when the issuer skips the wait.

## 7. OAuth 2.0 authorization code flow with PKCE, and OpenID Connect ID tokens

**OAuth 2.0** (RFC 6749) lets a *client* (an app) get an *access token* for a *resource server*
(an API) from an *authorization server* (AS) after the user agrees. The user's password never
reaches the app. The **authorization code** flow (§4.1) does this through the browser:

1. The app redirects the browser to the AS `/authorize` with `client_id`, `redirect_uri`,
   `scope` and a random `state`.
2. The user logs in at the AS and consents. The AS redirects back to `redirect_uri?code=…&state=…`.
3. The app checks that `state` matches what it sent (CSRF protection, §10.12), then POSTs the
   code to the AS `/token` endpoint, back-channel, not through the browser, and gets tokens.

The weak point is step 2. The code travels in a URL, so it can leak through logs, `Referer`
headers, or, on phones, another app that registered the same custom URL scheme. Public clients
(mobile apps and SPAs) have no client secret, so whoever holds the code can redeem it.
**PKCE** (RFC 7636, "pixie") fixes this. The app invents a random **code_verifier** (43-128
characters, §4.1) and sends only `code_challenge = BASE64URL(SHA256(verifier))` in step 1 (§4.2).
In step 3 it must present the verifier itself, and the AS checks the hash (§4.6). Someone who
intercepted the code never saw the verifier. RFC 9700 (the OAuth security BCP, 2025) now
requires PKCE for public clients and recommends it for all clients.

**OpenID Connect** adds `scope=openid` and a `nonce`. The token response then also contains an
**ID token**: a JWT about the *user*, meant for the *client*. It carries `iss`, `sub` (a stable
user id), `aud` = the client_id, `exp`, `iat` and the `nonce`. The client must validate signature,
`iss`, `aud`, `exp` and `nonce` (OIDC Core §3.1.3.7). The access token is for the API, and the
client should treat it as opaque.

```mermaid
sequenceDiagram
    participant B as Browser
    participant C as Client app :8702
    participant A as Auth server :8701
    B->>C: GET /login
    C->>C: verifier = 32 random bytes, b64url<br/>challenge = b64url(sha256(verifier))<br/>state, nonce random
    C-->>B: 302 to AS /authorize?client_id, redirect_uri,<br/>state, nonce, code_challenge, S256
    B->>A: GET /authorize ...
    A->>A: check client_id + exact redirect_uri<br/>login + consent, store code with challenge
    A-->>B: 302 to client /callback?code=...&state=...
    B->>C: GET /callback?code&state
    C->>C: state matches session?
    C->>A: POST /token code, redirect_uri, client_id, code_verifier
    A->>A: pop code (single use)<br/>b64url(sha256(verifier)) == stored challenge?
    A-->>C: access_token, id_token (ES256, kid)
    C->>A: GET /jwks (cached)
    C->>C: verify id_token sig, iss, aud, exp, nonce
    C-->>B: hello alice
```

**Experiment: a tiny AS and client.** `oauth.py` (113 lines) runs two Flask apps on
127.0.0.1:8701 (AS + OIDC provider with discovery, `/jwks`, `/authorize`, `/token`) and :8702 (the
client). A `requests.Session` with `allow_redirects=False` plays the browser and prints every hop.
The AS's `/token` check is the whole of PKCE:

```python
c = CODES.pop(f.get("code"), None)                         # single use
if not c or c["exp"] < time.time() or c["client"] != f.get("client_id") or c["ruri"] != f.get("redirect_uri"):
    return jsonify(error="invalid_grant", ...), 400
if b64u(hashlib.sha256(v.encode()).digest()) != c["chal"]:   # RFC 7636 §4.6
    return jsonify(error="invalid_grant", why="PKCE verification failed"), 400
```

```
== normal login ==
  1. GET http://127.0.0.1:8702/login -> 302
  2. GET http://127.0.0.1:8701/authorize?response_type=code&client_id=demo-app&redirect_uri=http%3A%2F%2F127.0.0.1%3... -> 302
  3. GET http://127.0.0.1:8702/callback?code=yd3HJBCuZ5OcibEvfsU3H7JEU1ReJrwD&state=Nizb-0Rgkk21yaipxVfmCg -> 200
     body: hello alice (id_token kid=k1)
  verifier : 3f-d0JklzpVF3F0jN8tVkUoutzM7uDZ1YhOJFkiyNGY 43 chars
  challenge: q-8R3cDqP24WgSGrqpYFHcCra05ySdBuWa4ySX38DPY = b64url(sha256(verifier))
  id_token claims: {'iss': 'http://127.0.0.1:8701', 'sub': 'alice', 'aud': 'demo-app', 'iat': 1793794942,
                    'exp': 1793795242, 'nonce': 'IFn7kgv5EexMgxjI2_Gr5Q', 'auth_time': 1793794942}
```

Attacks against it:

| Attempt | AS response |
|---|---|
| Replay the code the client already redeemed | `400 invalid_grant` (unknown/used code) |
| Intercepted fresh code, no `code_verifier` | `400 invalid_grant: PKCE verification failed` |
| Intercepted code + a random 43-char verifier | `400 invalid_grant: PKCE verification failed` |
| Intercepted code + the *challenge* (seen in the URL) sent as verifier | `400 invalid_grant: PKCE verification failed` |

The last row is the point of S256. The challenge is public, but SHA-256 cannot be inverted to
get the verifier. (With RFC 7636's `plain` method the challenge *is* the verifier, so it only
protects against an attacker who sees the redirect but not the request. My AS accepts S256 only.)

Two things went wrong during the build, and both teach something:

- **Cookies ignore ports.** On the first run, step 3 returned `400 state mismatch (CSRF?)`.
  Both Flask apps used a cookie named `session` on host 127.0.0.1. Cookies are scoped by host,
  not by port (RFC 6265 §8.5), so the AS's cookie overwrote the client's, and the client
  lost its stored `state`. Renaming them (`as_session`, `rp_session`) fixed it. The `state` check
  did its job: it refused a callback it could not tie to a login it had started.
- **Rotation needs pre-publication.** The script then rotates the key. The AS adds `k2` to
  `/jwks` and signs the next ID token with it at once. The client's `PyJWKClient` had cached
  the set with only `k1`:

```
== key rotation: AS publishes k2, signs with it; client's cached JWKS lacks k2 ==
  JWKS kids now: ['k1', 'k2']
  3. GET .../callback?code=0VYF... -> 401
     body: PyJWKClientError: Unable to find a signing key that matches: "k2"
  ...after the 3 s refresh cooldown:
  3. GET .../callback?code=3y__... -> 200
     body: hello alice (id_token kid=k2)
```

`jwks_client.py:263-294` `get_signing_key()` re-fetches the set on an unknown `kid`, but only if
`cooldown_duration` (default **30 s**, line 45; I set 3 s) has passed since the last successful
fetch. The rate limit is there so that a flood of tokens with random `kid`s cannot make the
verifier hammer the issuer. The consequence is that an issuer which signs with a key it
published less than 30 s ago (or less than the verifiers' cache lifespan, default 300 s) breaks
logins. Publish first, sign later.

Security-relevant AS checks in the 113 lines: `redirect_uri` is matched **exactly** against the
registered list, and a bad one gets an error page, never a redirect (RFC 6749 §3.1.2.4). Otherwise
the AS would be an open redirector that delivers codes to attackers. Codes live 60 s and are
deleted on first use, including failed uses. ID tokens are ES256 with a `kid`.

## 8. Passkeys and WebAuthn: a key pair per site, and a signature the browser binds to the origin

A **passkey** is a WebAuthn **public-key credential**. When the user registers, an
**authenticator** (the phone's or laptop's secure element, a password manager, or a USB security
key) creates a new key pair *for this one site*. It gives the site the public key and keeps the
private key. To log in, the site sends a random **challenge**, and the authenticator signs it
after the user touches the device or unlocks it with a fingerprint or PIN. The site verifies the
signature with the stored public key. The site stores nothing that is secret. A database leak
gives the thief public keys, which are worth nothing to them.

What gets signed, from WebAuthn L3 §6.1 and §7.2:

- **clientDataJSON**, made by the *browser*, not by the web page:
  `{"type":"webauthn.get","challenge":"…","origin":"https://example.com","crossOrigin":false}`.
  The browser writes the real origin of the page that made the call. Page script cannot
  change it.
- **authenticatorData**, made by the authenticator: `rpIdHash` (SHA-256 of the **RP ID**, the
  site's registrable domain such as `example.com`), a flags byte (UP = user present, UV = user
  verified, BE/BS = backup eligible/backed up, AT = attested credential data follows, ED =
  extensions), and a 4-byte big-endian **signCount**.
- signature = `Sign(privateKey, authenticatorData || SHA-256(clientDataJSON))`.

The authenticator stores credentials *by RP ID*, and the browser only lets a page use an RP ID
equal to its own host or a registrable suffix of it. So a page on `examp1e.com` can neither ask
for `example.com`'s credential nor make a signature that names `example.com` as the origin. This
is why passkeys resist phishing and TOTP does not. There is no secret for the user to type into
the wrong site, and the signature carries the name of the site that asked for it.

```mermaid
sequenceDiagram
    participant RP as Server (RP) example.com
    participant BR as Browser
    participant AU as Authenticator
    Note over RP,AU: registration
    RP->>BR: options: challenge, rp.id=example.com, user, alg -7 (ES256)
    BR->>AU: makeCredential(rpId, clientDataHash)
    AU->>AU: new P-256 key pair for rpId<br/>authData = rpIdHash, flags UP+UV+AT,<br/>count 0, aaguid, credId, COSE public key
    AU-->>BR: attestationObject (fmt, attStmt, authData)
    BR-->>RP: clientDataJSON (origin written by browser) + attestationObject
    RP->>RP: check challenge, origin, rpIdHash, flags, alg, attestation<br/>store credId + public key + count
    Note over RP,AU: authentication
    RP->>BR: challenge, rpId
    BR->>BR: is rpId my host or a suffix of it?
    BR->>AU: getAssertion(rpId, sha256(clientDataJSON))
    AU-->>BR: authData (37 bytes) + signature
    BR-->>RP: clientDataJSON, authData, signature
    RP->>RP: challenge, origin, rpIdHash, UP, count went up, signature valid
```

**Attestation** is an optional statement about *which kind* of authenticator made the key. With
`fmt: "packed"` and a certificate chain, an enterprise can require a particular hardware model.
Most consumer sites ask for `attestation: "none"`. From memory, not tested here: synced
passkeys usually send `fmt: "none"`, and many authenticators then zero the AAGUID. Self attestation (`packed` with no certificate, signed
by the credential key itself) only proves that the authenticator holds the private key.

**Experiment: a software authenticator against py_webauthn.** `SoftAuthenticator` (about 30 lines,
`cryptography` ECDSA P-256 + `cbor2`) builds authenticatorData byte by byte. It encodes the public
key as a COSE key `{1: 2 (kty EC2), 3: -7 (alg ES256), -1: 1 (crv P-256), -2: x, -3: y}` and
returns either `fmt: "none"` or `fmt: "packed"` self attestation. A fake browser function writes
clientDataJSON and enforces the RP ID rule. py_webauthn's `generate_registration_options()`,
`verify_registration_response()`, `generate_authentication_options()` and
`verify_authentication_response()` do the server side.

```
clientDataJSON: {"type":"webauthn.create","challenge":"-A-qLAR_WGNU…","origin":"https://example.com","crossOrigin":false}
REGISTERED: fmt=none   cred_id=65933754a54cee78f9da49967c962f95 pubkey=77 B sign_count=0 device_type=SINGLE_DEVICE
REGISTERED: fmt=packed cred_id=6b8b682498d6fd741f23953e2c1be5c8 pubkey=77 B sign_count=0 device_type=SINGLE_DEVICE
AUTHENTICATED: new_sign_count=1 user_verified=True
verify_authentication_response median 0.12 ms CPU (n=50)
```

The authenticatorData bytes, decoded by my own `show_ad()` with the same offsets as
`parse_authenticator_data.py:10-60`:

| Bytes | Registration (148 bytes) | Assertion (37 bytes) |
|---|---|---|
| 0-31 rpIdHash | `a379a6f6eeafb9a55e378c118034e2751e682fab9f2d30ab13d2125586ce1947` = SHA-256("example.com") | same |
| 32 flags | `0x45` = UP \| UV \| AT | `0x05` = UP \| UV |
| 33-36 signCount | `00000000` = 0 | `00000001` = 1 |
| 37-52 AAGUID | 16 zero bytes | — |
| 53-54 credIdLen | `0010` = 16 | — |
| 55-70 credId | 16 random bytes | — |
| 71-147 COSE key | 77 bytes CBOR `{1: 2, 3: -7, -1: 1, -2: x(32), -3: y(32)}` | — |

**Phishing and replay attempts.** The user is lured to `https://examp1e.com` (digit one), which
relays a fresh challenge from the real site:

| Attempt | Where it fails | Message |
|---|---|---|
| Replay a captured assertion for a new login | RP, `verify_authentication_response.py:112` | `Client data challenge was not expected challenge` |
| Replay it against its original challenge | RP, signCount check `:158-166` | `Response sign count of 1 was not greater than current count of 1` |
| Phish page calls `get()` with rpId `example.com` | browser | `SecurityError: rpId 'example.com' not valid for https://examp1e.com` |
| Phish page calls `get()` with its own rpId `examp1e.com` | authenticator | `no credential for rpId 'examp1e.com'` |
| A compromised client gets a real signature but clientData says `origin: https://examp1e.com` | RP, `:115-125` | `Unexpected client data origin "https://examp1e.com", expected "https://example.com"` |
| Same, origin edited to `example.com` after signing | RP, signature check `:166-185` | `Could not verify authentication signature` |
| Genuine assertion, RP misconfigured with `expected_rp_id="examp1e.com"` | RP, `:143-148` | `Unexpected RP ID hash` |
| `https://login.example.com` with rpId `example.com`, RP allows both origins | — | ACCEPTED (subdomains share the RP ID, by design) |

The defence works at three layers: the browser refuses the RP ID, the authenticator has no key
for the look-alike name, and the server checks origin, RP ID hash and signature. Two of the
three are outside the attacker's page. The last row is a reminder that RP ID scoping covers the
whole registrable domain. A hostile subdomain of your own domain *can* use your passkeys, if you
list it as an allowed origin.

The signCount check is weaker than it looks. Synced passkeys (iCloud Keychain, Google Password
Manager) generally report 0 every time (from the WebAuthn L3 discussion of signature counters
and from memory, not measured here), and py_webauthn's check (`auth_data.sign_count > 0 or
credential_current_sign_count > 0`) only runs when a counter is in use. Clone detection only
works for single-device hardware keys. Verification costs 0.12 ms of CPU, about 1,000 times less
than one bcrypt-12 check. That is a side benefit for login servers.

## Things that make password and identity systems special

- **The defender and the attacker run the same function.** Every millisecond of hash time is
  paid by both sides. The only lever that favours the defender is a resource GPUs have less of per
  core: memory. Measured: 257x GPU/core for Argon2id at 64 MiB vs 26,858x for MD5.
- **Parameters travel with the hash.** `$argon2id$v=19$m=65536,t=3,p=4$…`, `$2b$12$…` and
  `$y$j9T$…` make old hashes verifiable and new hashes stronger without a migration day.
- **Byte-level details are security boundaries.** bcrypt's 72-byte wrap, a NUL byte in a
  pre-hash, the `alg` field in a JWT header, a cookie that ignores ports, the exact match on
  `redirect_uri`: each one caused a real failure in this note or in the source comments.
- **Most of the protocol is moving one random value around.** Salt, `state`, `nonce`,
  `code_verifier` and WebAuthn challenge are each 16-32 random bytes. They tie one step to the
  next so that nothing can be replayed or swapped in.
- **The browser is a trusted party.** PKCE, `state` and WebAuthn's origin binding all rely on the
  browser writing the true origin and keeping cookies apart. Passkeys are the first common login
  method where the *browser*, not the user, decides which site gets the proof. TLS is what makes
  "origin" mean something ([40-tls13.md](40-tls13.md)).
- **Caches decide outages.** A JWKS cache, its 30 s refresh cooldown and its 300 s lifespan turn
  key rotation into a timed, multi-step deploy.

## Where to start reading

1. OWASP Password Storage Cheat Sheet: the current parameter table, peppers, bcrypt pre-hashing.
2. RFC 9106 §3 (Argon2 algorithm) and §4 (parameter choice), then `phc-winner-argon2/src/ref.c`
   `fill_segment()` and `src/core.c` `index_alpha()`, `initial_hash()`. About 850 lines in all.
3. `libxcrypt/lib/crypt-bcrypt.c` `BF_set_key()` (the 72-byte loop and the `$2a/b/x/y$`
   comment) and `BF_crypt()`.
4. `libxcrypt/lib/crypt-yescrypt.c` `gensalt_yescrypt_rn()` and `alg-yescrypt-common.c`
   `yescrypt_encode_params_r()`, to read any `$y$` line.
5. RFC 4226 §5.3 (dynamic truncation) and RFC 6238 Appendix B (test vectors).
6. RFC 8725 (JWT BCP), then `pyjwt/jwt/api_jws.py` `_verify_signature()` and
   `jwt/algorithms.py` `HMACAlgorithm.prepare_key()`, then `jwt/jwks_client.py`
   `get_signing_key()`.
7. RFC 7636 (PKCE, 16 pages), RFC 6749 §4.1 and §10, RFC 9700, and OIDC Core §2 and §3.1.3.7
   (ID token contents and validation).
8. W3C WebAuthn Level 3 §6.1 (authenticator data) and §7.1-7.2 (the RP's verification steps),
   then `py_webauthn/webauthn/authentication/verify_authentication_response.py` (195 lines, the
   same steps in order).

---

[← 70. BitTorrent and Kademlia](70-bittorrent-dht.md) · [Index](README.md) · [72. Zero-knowledge proofs →](72-zero-knowledge-proofs.md)
