# Zero-knowledge proofs: from Schnorr's three messages to Groth16, PLONK and STARKs

Sources read: `arkworks-rs/groth16` at `8f0904a` (2026-08-02, "chore(ci): upgrade checkout to v5
and align crypto primitives"): `src/prover.rs`, `src/verifier.rs`, `src/r1cs_to_qap.rs`,
`src/generator.rs`, `src/data_structures.rs`. `iden3/snarkjs` at `22003fb` (2026-10-01,
version 0.7.6 in `package.json`): `src/groth16_prove.js`, `groth16_verify.js`, `plonk_prove.js`,
`plonk_setup.js`, `plonk_verify.js`, `zkey_new.js`. `iden3/circom` at `9b4b233` (2026-10-20,
"preparing release 2.2.4"): `circom/src/main.rs`, `circom/src/execution_user.rs`,
`constraint_list/src/constraint_simplification.rs`. `facebook/winterfell` at `2f78ee9`
(2025-07-19, v0.13.1): `fri/src/prover/mod.rs`, `fri/src/folding/mod.rs`, `air/src/options.rs`.
Papers, cited from my reading or memory as marked: Goldwasser, Micali, Rackoff, *The knowledge
complexity of interactive proof systems* (STOC 1985); Fiat and Shamir, *How to prove yourself*
(CRYPTO 1986); Schnorr, *Efficient identification and signatures for smart cards* (CRYPTO 1989);
Pedersen, *Non-interactive and information-theoretic secure verifiable secret sharing* (CRYPTO
1991); Kate, Zaverucha, Goldberg, *Constant-size commitments to polynomials* (ASIACRYPT 2010);
Gennaro, Gentry, Parno, Raykova, *Quadratic span programs* (EUROCRYPT 2013, the QAP paper);
Groth, *On the size of pairing-based non-interactive arguments* (EUROCRYPT 2016, ePrint 2016/260);
Ben-Sasson, Bentov, Horesh, Riabzev, *Fast Reed–Solomon IOP of proximity* (FRI, ICALP 2018) and
*Scalable, transparent, and post-quantum secure computational integrity* (STARK, ePrint 2018/046);
Gabizon, Williamson, Ciobotaru, *PLONK* (ePrint 2019/953). Explainers: Justin Thaler, *Proofs,
Arguments, and Zero-Knowledge* (2022 book, chapters on IPs, Σ-protocols, Fiat–Shamir, PCS, FRI);
Vitalik Buterin's posts *Quadratic Arithmetic Programs: from Zero to Hero* (2016, the source of the
`x³ + x + 5 = 35` example), *STARKs, Part I–III* (2017–18) and *Understanding PLONK* (2019).
Experiments: Python 3.11.6 in a venv with **py_ecc 8.0.0** (BN254 pairings, secp256k1) and
**cryptography 50.0.2** (OpenSSL Ed25519); **snarkjs 0.7.6** from npm with **circomlib 2.0.5**, Node
v26.12.1; the **circom 2.2.3** prebuilt Linux binary (the newest release; the source I read is
2.2.4-pre). I did not build winterfell: there is no Rust toolchain here, so the STARK part is a
115-line Python FRI toy, clearly marked. Machine: a test VM, 1 vCPU, 2 GB RAM shared with other
workloads. During the powers-of-tau steps the load average reached 20–30 because a neighbour ran a
tor test network (one step took 469 s of wall time for 1.7 s of CPU), so wall times are
unreliable. I report **CPU time** (user+sys) and medians. The prove/verify benchmarks ran later,
at a load near 1.

## What it is

A **proof** convinces a **verifier** that a statement is true. A **zero-knowledge proof** does it
without telling the verifier anything else. "I know the password whose hash is `h`" can be proven
without revealing the password. "This batch of 10,000 transactions moves the ledger from state
root `r1` to `r2`" can be proven so that the verifier checks a few hundred bytes instead of
re-executing 10,000 transactions.

Two separate promises hide in modern "ZK" systems, and most deployed systems want the second one:

- **Zero-knowledge**: the proof reveals nothing beyond "the statement is true".
- **Succinctness**: the proof is tiny and fast to check, whatever the size of the computation.
  A succinct non-interactive argument of knowledge is a **SNARK**. zk-rollups mostly use SNARKs
  for succinctness, not for privacy.

The idea grows in layers, and this note follows them in order:

1. **Interactive proofs** (GMR 1985): a prover and a verifier exchange messages, and the verifier
   flips coins. Three properties define them: **completeness** (an honest prover always
   convinces), **soundness** (a cheater convinces only with tiny probability), and
   **zero-knowledge** (the verifier could have made the transcript itself).
2. **Σ-protocols** like Schnorr's: commit, challenge, respond. The **Fiat–Shamir transform**
   replaces the verifier's coins with a hash, so the proof becomes one message (and a signature).
3. **Commitments**: seal a value in an envelope now and open it later. Pedersen and hash
   commitments.
4. **Arithmetization**: turn "the program ran correctly" into equations over a prime field. These
   are **arithmetic circuits**, **R1CS** (rank-1 constraint systems), or PLONK gates.
5. **Polynomials**: pack millions of equations into a few polynomials. Then one random evaluation
   checks them all (Schwartz–Zippel). A protocol of this shape is a **polynomial IOP**
   (interactive oracle proof).
6. **Polynomial commitments**: commit to a polynomial and later prove its value at a point.
   **KZG** uses elliptic-curve pairings and needs a trusted setup. **FRI** uses only hashes.
7. **Real systems**: Groth16 (R1CS + pairings, 3 group elements), PLONK (gates + permutation +
   KZG, universal setup), STARKs (AIR + FRI, transparent, post-quantum, ~100 KB proofs). They are
   used in Zcash, zk-rollups, and zkVMs like RISC Zero and SP1.

Analogy: a SNARK is a sealed exam answer sheet with a magic property. The examiner opens one
random cell, and if the cell is right, the whole sheet is right with overwhelming probability.
Polynomials provide the magic, and commitments provide the seal.

```mermaid
flowchart TD
    stmt["statement: I know w with F(x, w) = y<br/>x, y public, w secret witness"] --> circ["program or circuit<br/>circom, Rust zkVM guest"]
    circ --> arith["arithmetization<br/>R1CS (Groth16) or gates + copy constraints (PLONK)<br/>or execution trace + AIR (STARK)"]
    arith --> polys["polynomials over a prime field<br/>constraints hold iff a polynomial vanishes on a domain"]
    polys --> piop["polynomial IOP<br/>check identities at a random point (Schwartz-Zippel)"]
    piop --> pcs{"polynomial commitment"}
    pcs -- "pairings + trusted setup" --> kzg["KZG: 48-64 B commitments<br/>Groth16, PLONK"]
    pcs -- "hashes only, transparent" --> fri["FRI + Merkle trees<br/>STARKs"]
    kzg --> fs["Fiat-Shamir: challenges = hash of transcript"]
    fri --> fs
    fs --> proof["proof: 128 B (Groth16) ... 100+ KB (STARK)"]
    proof --> ver["verifier: a few pairings or a few hundred hashes"]
```

## 1. Interactive proofs and Schnorr's protocol

### The three properties

Goldwasser, Micali and Rackoff (1985) define an interactive proof as two machines that exchange
messages. The verifier is efficient and randomized. Their definitions, in plain words:

| Property | Means | Fails if |
|---|---|---|
| Completeness | honest prover with a true statement is accepted (probability 1, or close) | the protocol rejects valid provers |
| Soundness | for a false statement, any prover is accepted with probability at most ε (the *soundness error*) | a cheater can win more often |
| Zero-knowledge | a **simulator** without the secret outputs transcripts with the same distribution as real ones | a transcript leaks something about the secret |

The zero-knowledge definition is clever. It does not list what must stay secret. It says the
verifier learns nothing it couldn't have computed alone, because the simulator computes the
same view alone. For *proofs of knowledge* there is a fourth property: an **extractor** that
rewinds the prover can pull out the secret. So a prover who convinces must "know" it.

### Schnorr identification

Setting: a group of prime order `q` with generator `g` (multiplication mod a safe prime
`p = 2q+1`, or an elliptic curve). The prover's secret is `x`, and the public key is `y = g^x`.

```mermaid
sequenceDiagram
    participant P as Prover (knows x)
    participant V as Verifier (knows y = g^x)
    Note over P: pick random k
    P->>V: commitment t = g^k
    Note over V: pick random challenge c in [0, C)
    V->>P: c
    Note over P: s = k + c*x mod q
    P->>V: response s
    Note over V: accept iff g^s == t * y^c
    Note over P,V: Fiat-Shamir: P sets c = H(g, y, t, msg)<br/>then (t, s) is a signature
```

Why each property holds:

- **Completeness**: `g^s = g^(k+cx) = g^k · (g^x)^c = t · y^c`.
- **Soundness / knowledge**: if a prover can answer two different challenges `c1 ≠ c2` for the
  same `t`, then `x = (s1 − s2)/(c1 − c2) mod q`. This is *special soundness*. So a prover without
  `x` can answer at most one challenge per `t`, and it wins with probability `1/C`.
- **Honest-verifier zero-knowledge**: pick `c` and `s` at random, and set `t = g^s · y^(−c)`.
  The triple `(t, c, s)` accepts and has exactly the distribution of a real transcript, and no
  `x` was used.

### Experiment: soundness, extraction and a simulator

`schnorr.py` (128 lines) finds a 256-bit safe prime (1.18 s CPU), runs the protocol, and plays a
cheater. The cheater guesses the challenge `c0` in advance, picks `s`, and sets
`t = g^s · y^(−c0)`.

```python
c0 = secrets.randbelow(C); s = secrets.randbelow(G.q)
t = G.mul(G.exp(G.g, s), G.exp(y, -c0))   # works only if the verifier picks c == c0
```

| Challenge space C | Cheater success, 20,000 trials | Expected 1/C |
|---|---|---|
| 2 | 0.4933 | 0.5000 |
| 4 | 0.2476 | 0.2500 |
| 16 | 0.0625 | 0.0625 |
| 256 | 0.0037 | 0.0039 |
| 2 per round, 5 rounds | 0.0298 | 0.0313 |
| 2 per round, 10 rounds | 0.0011 | 0.00098 |

The honest prover with `C = 2^128` passed 1000/1000 rounds. Extraction from two responses to one
`t` (c = 5 and 9) gave back exactly `x`. Repetition works: with 1-bit challenges, 10 rounds
push the soundness error to 2^−10. With a 128-bit challenge one round is enough.

For zero-knowledge I used a tiny group (`p = 23, q = 11, C = 11`). That makes only 121 possible
transcripts, so I could compare distributions. I drew 200,000 real and 200,000 simulated
transcripts and measured the **total variation distance** (TV, half the L1 distance between the
two histograms):

| Pair compared | TV distance |
|---|---|
| real vs simulated | 0.0136 |
| real vs a second real run (pure sampling noise) | 0.0144 |
| prover with a biased nonce (k only in 0..5) vs simulated | **0.4560** |

Real and simulated transcripts differ only as much as two real runs do. Both cover all 121
transcripts, and all simulated ones verify. A prover with bad randomness, in contrast, is far
from the simulator: its transcripts leak information about `x`. This is the mechanism behind
real key-recovery attacks on biased ECDSA/Schnorr nonces. (That link is from the literature, not
measured here.)

### Fiat–Shamir: from protocol to signature

Fiat and Shamir (1986) replace the verifier's random challenge with a hash of everything the
prover has sent: `c = H(g, y, t, message)`. The prover can no longer predict `c` before fixing
`t`, because changing `t` changes `c`. The protocol becomes one message, and when the message is
hashed in, that message is a **signature**. In the random-oracle model this is sound (Pointcheval
and Stern 1996, from memory). Every SNARK below uses the same trick for all its rounds. snarkjs
has a `Keccak256Transcript` class, and winterfell has a "channel" (`fri/src/prover/channel.rs`).

The classic failure: if the hash omits something the prover controls (the "weak Fiat–Shamir"
bugs found in several SNARK implementations in 2022, from memory), the prover can pick that
thing *after* seeing the challenge.

### Experiment: Schnorr signatures on secp256k1 and Ed25519

| Implementation | Sign | Verify | Size |
|---|---|---|---|
| my Schnorr-FS, pure-Python secp256k1 (py_ecc), median of 20 | 1.3 ms | 2.7 ms | 65 B (R compressed + s) |
| OpenSSL Ed25519 via `cryptography`, median of 200 (wall) | 24.5 µs | 81.0 µs | 64 B |

Ed25519 *is* a Fiat–Shamir Schnorr signature (with a deterministic nonce). `ed25519_schnorr.py`
signs with OpenSSL, decodes `R` and `S` from the 64 bytes, and checks the bare Schnorr equation
`[S]B == R + [SHA512(R ‖ A ‖ M) mod L]A` with 40 lines of RFC 8032 point arithmetic. Result:
**True**, and False for a changed message. Two more checks: a tampered message fails
verification, and **reusing one nonce for two messages** recovered the secp256k1 key exactly,
with the same algebra as the extractor. Signal's XEdDSA ([43-signal.md](43-signal.md), section 2)
is this Ed25519 equation applied to an X25519 key. Bitcoin's Taproot BIP340 signatures
([46-bitcoin-ethereum.md](46-bitcoin-ethereum.md), section 4) are Schnorr on secp256k1.

## 2. Commitments: an envelope you can't swap

A **commitment** `C = Commit(m, r)` has two properties. **Hiding**: `C` says nothing about `m`.
**Binding**: the committer can't later open `C` to a different `m′`. You can't get both
*perfectly*. Pedersen is perfectly hiding but only computationally binding, and a hash
commitment is the reverse in spirit: computationally hiding and binding.

- **Pedersen** (1991): `C = g^m · h^r` in a prime-order group, where nobody knows `log_g h`. It is
  **additively homomorphic**: `C(m1, r1) · C(m2, r2) = C(m1+m2, r1+r2)`. Zcash Sapling note
  commitments and Bulletproofs use it (from their specs, not read here).
- **Hash**: `C = H(r ‖ m)`. Binding rests on collision resistance and hiding on the random `r`.
  Merkle trees are hash commitments to vectors. STARKs use only these.

### Experiment: hiding, binding, and the trapdoor

`commit.py` uses `p = 2039, q = 1019` so it can enumerate everything. `h` comes from hashing a
string into the group, so nobody chose its discrete log.

| Check | Result |
|---|---|
| openings `(m, r)` of one commitment C | 1019 in total, exactly **1 per message m** for all 1019 messages, so C is independent of m (perfect hiding) |
| with the trapdoor `t = log_g h = 772` (brute-forced, possible only because q is tiny) | opened the same C as m = 42 (r = 77) **and** m = 999 (r = 85): binding broken |
| `C(10,5)·C(20,7) == C(30,12)` | True (homomorphic) |

So binding rests entirely on nobody knowing `log_g h`. The same pattern returns in KZG and
Groth16 as "toxic waste". For hash commitments, binding is collision resistance. Truncating
SHA-256 to *k* bits shows the birthday bound directly:

| Output bits k | Median commitments until two messages collide (9 runs) | Expected median √(2 ln2 · 2^k) |
|---|---|---|
| 16 | 242 | 301 |
| 24 | 4,458 | 4,821 |
| 32 | 69,049 | 77,136 |

So a 256-bit hash gives 128-bit binding. STARK security levels are quoted against this same
limit.

## 3. Arithmetization: circuits, R1CS, and the QAP

Proof systems don't run programs. They check equations over a prime field `F_p`.
**Arithmetization** turns a computation into such equations.

- An **arithmetic circuit** is a DAG of `+` and `×` gates over `F_p`.
- An **R1CS** (rank-1 constraint system) is a list of constraints `⟨A_i, w⟩ · ⟨B_i, w⟩ =
  ⟨C_i, w⟩`. Here `w` is the vector of all wires (with a constant 1 first), and `A_i, B_i, C_i`
  are sparse rows. Each constraint holds exactly one multiplication, and additions are free
  (they fold into the linear combinations).
- **circom** is a language for writing R1CS. The compiler pipeline is in `circom/src/main.rs`:
  `parse_project` (`:27`), `analyse_project` type checking (`:28`), `execute_project` (`:48`)
  unrolls every template into constraints and writes the `.r1cs` file
  (`execution_user.rs:46-48`), then `compile` (`:68`) emits a WebAssembly or C++ **witness
  generator**. That program computes all wire values from the inputs. With `--O2`, the linear
  constraints are eliminated by substitution (`constraint_list/src/constraint_simplification.rs`,
  clusters of linear constraints).

The witness generator and the constraints are two different things, and this is the classic
circom bug class. `<==` both assigns and constrains, while `<--` only assigns. A signal that is
assigned but never constrained lets a malicious prover put any value there (an
"under-constrained circuit"). This is from the circom docs and audits, not tested here.

### From R1CS to polynomials (QAP)

Gennaro, Gentry, Parno and Raykova (2013) turn the `m` constraints into one polynomial
identity. Pick `m` points `ω_1..ω_m`. For each wire `j`, interpolate polynomials `A_j(X)`
with `A_j(ω_i) = A[i][j]` (same for B, C). Then `A(X) = Σ_j w_j A_j(X)` and so on, and

> all m constraints hold  ⇔  `A(X)·B(X) − C(X)` is zero at every `ω_i`  ⇔  it is divisible by
> `Z(X) = Π (X − ω_i)`, that is, `A·B − C = H·Z` for some polynomial H.

The prover's main job is computing `H`. In arkworks it is
`R1CSToQAP::witness_map_from_matrices` (`r1cs_to_qap.rs:178-241`). It evaluates every row's
linear combination (`:192-199`), appends one extra row per public input so their polynomials stay
linearly independent (`:201-205`), and interpolates with an inverse FFT over a power-of-two domain
(`:207-208`, domain size `num_constraints + num_instance_variables` rounded up, `:139-141`). Then
it re-evaluates on a **coset** `g·⟨ω⟩` (`:210-213`). On the coset, `Z(X) = X^n − 1` is a nonzero
constant, so the division is a multiply by one inverse (`:229-236`). A last coset iFFT gives H's
coefficients (`:238`). snarkjs does the same in `groth16_prove.js:64-79`, with the coset of
odd powers of a 2n-th root of unity (`inc = Fr.w[power+1]`).

```mermaid
flowchart TD
    eq["x^3 + x + 5 = 35"] --> flat["flatten to gates<br/>sym1 = x*x<br/>y = sym1*x<br/>sym2 = y + x<br/>out = sym2 + 5"]
    flat --> r1cs["R1CS: 4 rows of A, B, C<br/>over w = 1, x, out, sym1, y, sym2"]
    r1cs --> wit["witness w = 1, 3, 35, 9, 27, 30"]
    r1cs --> qap["QAP: interpolate each column<br/>through points 1..4<br/>18 polynomials of degree 3"]
    wit --> comb["A(X), B(X), C(X) = sums weighted by w"]
    qap --> comb
    comb --> div["A*B - C = H * Z<br/>Z = (X-1)(X-2)(X-3)(X-4)<br/>H has degree 2, remainder 0"]
```

## 4. Why polynomials: Schwartz–Zippel, and a toy SNARK with KZG

**Schwartz–Zippel lemma** (Schwartz 1980, Zippel 1979): two different polynomials of degree `d`
over a field `F` agree on at most `d` points. So at a random point they agree with probability
at most `d/|F|`. With `|F| ≈ 2^254` and `d = 2^20`, that is 2^−234. Checking `A·B − C = H·Z` at
**one** random point `r` checks millions of constraints at once. A protocol where the prover
sends polynomials and the verifier queries them at random points is a **polynomial IOP**.

The prover must not learn `r` before fixing the polynomials. Otherwise it can build fake ones that
agree at `r`. So the prover **commits** to the polynomials first. A **polynomial commitment
scheme** (PCS) lets the prover later prove "`p(z) = y`" for a committed `p`.

**KZG** (Kate–Zaverucha–Goldberg 2010):

- *Setup*: someone picks a secret `τ` and publishes `[τ^0]_1, [τ^1]_1, …, [τ^d]_1` and
  `[τ]_2`. `[a]_1` means `a·G1` on the first curve group, and `[a]_2` is `a·G2`. Then `τ` must be
  destroyed ("toxic waste").
- *Commit*: `C = [p(τ)]_1 = Σ p_i [τ^i]_1`, a multi-scalar multiplication (MSM). That is one
  group element whatever the degree.
- *Open at z*: `y = p(z)` and `π = [q(τ)]_1` with `q(X) = (p(X) − y)/(X − z)`. The division is
  exact only if `p(z)` really is `y`.
- *Verify* with a **pairing**, a bilinear map `e: G1 × G2 → GT` with `e([a]_1, [b]_2) = e(G1,
  G2)^(ab)`. The check `e(C − [y]_1, [1]_2) == e(π, [τ]_2 − [z]_2)` is `p(τ) − y = q(τ)(τ − z)`
  "in the exponent".

Anyone who knows `τ` can open a commitment to any value. This is the Pedersen trapdoor of
section 2 again.

```mermaid
sequenceDiagram
    participant S as Setup (once)
    participant P as Prover
    participant V as Verifier
    S->>P: SRS: tau^i * G1 for i = 0..d
    S->>V: tau * G2, then tau is deleted
    P->>V: commitments C_A, C_B, C_C, C_H (one G1 point each)
    Note over P,V: z = Hash(commitments) via Fiat-Shamir
    P->>V: values A(z), B(z), C(z), H(z) and quotient proofs pi_A .. pi_H
    Note over V: pairing check per opening<br/>e(C - y*G1, G2) == e(pi, tau*G2 - z*G2)
    Note over V: then A(z)*B(z) - C(z) == H(z)*Z(z) in the field
```

### Experiment: x³ + x + 5 = 35, end to end in Python on BN254

`toy_snark.py` (119 lines) builds the R1CS by hand, interpolates the QAP over the BN254 scalar
field, divides by `Z`, and commits and opens with KZG using py_ecc's `optimized_bn128`. Results:

| Step | Output |
|---|---|
| witness `[1, x, out, sym1, y, sym2]` | `[1, 3, 35, 9, 27, 30]`, R1CS satisfied |
| degrees | A, B, C: 3. A·B − C: 6. H: 2. remainder `[0]` |
| wrong witness (x = 4, rest unchanged) | remainder ≠ 0: not divisible |
| check at one random r | `A(r)B(r) − C(r) == H(r)Z(r)`: True |
| all 4 KZG openings verify, then the final identity at z | True, True |
| forged opening (claim y + 1) | rejected |

| Step (CPU time, py_ecc pure Python) | Time |
|---|---|
| QAP interpolation, 18 polynomials | 0.4 ms |
| `A·B − C`, divide by Z | 0.1 ms |
| KZG setup, degree 8 (9 G1 scalar multiplications + 1 G2) | 61.5 ms |
| commit to A, B, C, H (4 tiny MSMs) | 64.8 ms |
| open all 4 at z | 51.0 ms |
| verify 1 opening (2 pairings) | 499.5 ms |
| verify 4 openings (8 pairings) | 1801.2 ms |

A pure-Python pairing costs about 250 ms. snarkjs's WebAssembly pairing (section 5) is about 100x
faster, and native code is faster still. Schwartz–Zippel, measured over the small field `F_97`
with cubics:

| Pair of distinct cubics | Agree at a random point (200,000 trials) | Bound d/\|F\| |
|---|---|---|
| random pair | 0.0107 | 0.0309 |
| worst case, `f − g = (x−1)(x−2)(x−3)` | 0.0314 | 0.0309 |

The bound is tight in the worst case, and random differences do better (about 1 root on average).

This toy is **not** a SNARK. Its proof is 384 bytes, and the verifier does 8 pairings. It is not
zero-knowledge, because the openings leak evaluations of witness polynomials and nothing is
blinded. It is also not sound for R1CS as written: a cheater could commit to *any* A, B, C, H
with `A·B − C = H·Z`, unrelated to the circuit's matrices. Groth16 fixes both problems.

## 5. Groth16: three group elements and a circuit-specific setup

Groth (2016) finds the smallest known pairing-based proof for R1CS: **two G1 points and one G2
point**. On BN254 that is 2·32 + 64 = **128 bytes compressed** (256 bytes uncompressed). The
verifier checks one pairing equation:

> `e(A, B) = e([α]_1, [β]_2) · e(Σ_public x_i [IC_i]_1, [γ]_2) · e(C, [δ]_2)`

**The setup** (`generator.rs`) picks secrets `α, β, γ, δ, τ`. It bakes the *circuit* into the
proving key: for each wire it stores `[(β·A_j(τ) + α·B_j(τ) + C_j(τ))/δ]_1` (`:122`, the
`l_query`), or `/γ` for public wires (`:116`, the `gamma_abc_g1` in the verifying key). It also
stores `[Z(τ)·τ^i/δ]_1` for H (`r1cs_to_qap.rs:243-253`). Because every wire's three polynomials
are combined under one secret `α, β` pair, the prover can't use different witnesses in A, B and
C. That closes the hole of the section 4 toy. The price: the keys work for **one circuit only**.
A new circuit needs a new phase-2 ceremony.

**The prover** (`prover.rs:57-135`) picks random `r, s` (`:149-150`) for zero-knowledge, and
computes:

- `A = [α]_1 + Σ w_j [A_j(τ)]_1 + r[δ]_1` (`:93-95`, an MSM),
- `B = [β]_2 + Σ w_j [B_j(τ)]_2 + s[δ]_2` (`:114-116`, an MSM in G2, the most expensive part),
- `C = Σ_private w_j [l_j]_1 + Σ h_i [Z(τ)τ^i/δ]_1 + s·A + r·B_1 − rs[δ]_1` (`:65-79`,
  `:122-125`).

So proving is the QAP witness map (FFTs, `O(n log n)`) plus 5 MSMs of size ~n (A, B in G1, B in
G2, and the two parts of C, `h_acc` and `l_aux_acc`). Each MSM is about `n / log n` group
operations with Pippenger's bucket method. snarkjs `groth16_prove.js:85-101` is the
same list: `multiexp A`, `B1`, `B2`, `C`, `H`.

**The verifier** (`verifier.rs`) precomputes `e(α, β)` once (`:16`). It folds the public inputs
into one G1 point with an MSM of size (number of public inputs) (`prepare_inputs`, `:25-35`).
Then it does a **3-pair multi-Miller loop and one final exponentiation** (`:46-61`). Its cost is
constant in the circuit size. On Ethereum this is the BN254 pairing precompile (EIP-197, priced
by EIP-1108 at 45,000 + 34,000 gas per pair, from the EIPs, not measured), so a Groth16 check
costs roughly 200–250k gas.

`rerandomize_proof` (`prover.rs:231-258`) turns any valid proof into a different valid proof of
the same statement without the witness. So Groth16 proofs are **malleable**. Protocols must not
use the proof bytes as a unique ID (this was relevant for Zcash, from its spec).

```mermaid
flowchart TD
    subgraph ceremony["Setup = ceremony, toxic waste destroyed"]
        p1["phase 1: powers of tau<br/>universal, any circuit up to 2^k"] --> p2["phase 2: circuit-specific<br/>alpha, beta, gamma, delta baked into keys"]
    end
    r1["circuit.r1cs"] --> p2
    p2 --> pk["proving key .zkey<br/>MB-sized, one point per wire and per H coefficient"]
    p2 --> vk["verifying key<br/>alpha1, beta2, gamma2, delta2, IC per public input"]
    w["witness .wtns"] --> prv["prover<br/>FFTs for H, then MSMs for A, B (G2), C, H<br/>random r, s"]
    pk --> prv
    prv --> pf["proof = A (G1), B (G2), C (G1)<br/>128 B compressed"]
    pf --> v["verifier: 1 MSM over public inputs<br/>3-pair Miller loop + final exp"]
    vk --> v
```

### Experiment: Groth16 with snarkjs, 1,000 to 16,000 constraints

The circuit is a chain of squarings. The prover knows `a`, and the public output is
`x[N]` with `x[i+1] = x[i]² + i`. Every step is one multiplication, so it is exactly one R1CS
constraint. circom 2.2.3 reported `non-linear constraints: 1000`, `linear constraints: 0`,
`wires: 1002` for N = 1000.

```circom
template Chain(N) {
    signal input a;  signal output out;  signal x[N+1];
    x[0] <== a;
    for (var i = 0; i < N; i++) { x[i+1] <== x[i]*x[i] + i; }
    out <== x[N];
}
```

**Ceremony.** I ran a local powers of tau for 2^14 (BN254, one contribution). This is phase 1,
universal, and shared by Groth16 and PLONK:

| Step (`snarkjs powersoftau ...`) | CPU time | Peak RSS | Output |
|---|---|---|---|
| `new bn128 14` | 1.7 s | 102 MB | 6.3 MB |
| `contribute` (my one contribution) | 35.8 s | 163 MB | 6.3 MB |
| `prepare phase2` (computes Lagrange-basis points by FFTs over curve points) | **531.7 s** | 115 MB | 18.9 MB |

My first attempt at 2^15 died during `prepare phase2`. A neighbour was holding most of the RAM
at the time, so it was probably killed for memory. I did not confirm the cause. 2^14 is enough,
because snarkjs needs `nConstraints + nPubInputs + nOutputs + 1` ≤ 2^power
(`zkey_new.js:59`). Phase 2 for Groth16 (`groth16 setup`, then one `zkey contribute` and a
`zkey verify`) on the 16,000-constraint circuit took 11.9 s + 9.6 s + 14.9 s of CPU.

**Proving and verifying** (in-process timing with `process.cpuUsage()`, median of 5 runs, 3 for
the two largest; node RSS ≤ 336 MB):

| R1CS constraints | Domain | Prove (CPU) | Verify (CPU) | Proving key `.zkey` | ms per constraint |
|---|---|---|---|---|---|
| 213 (Poseidon preimage) | 256 | 165 ms | 19.7 ms | 114 KB | — |
| 1,000 | 1,024 | 462 ms | 17.5 ms | 475 KB | 0.46 |
| 2,000 | 2,048 | 777 ms | 16.2 ms | 949 KB | 0.39 |
| 4,000 | 4,096 | 1,450 ms | 17.9 ms | 1.90 MB | 0.36 |
| 8,000 | 8,192 | 2,592 ms | 20.6 ms | 3.79 MB | 0.32 |
| 16,000 | 16,384 | 4,412 ms | 20.8 ms | 7.58 MB | 0.28 |

- **Proof**: always `pi_a` (G1), `pi_b` (G2), `pi_c` (G1). That is 128 bytes compressed or 256
  uncompressed, and 723–725 bytes as snarkjs JSON with decimal strings. The verifying key is
  ~2.6 KB of JSON whatever the circuit size.
- **Verification is flat**: 16–21 ms from 213 to 16,000 constraints. snarkjs does a 4-pair
  `pairingEq` (`groth16_verify.js:72-77`), including `e(α, β)`. arkworks caches that one
  (`verifier.rs:16`) and does 3.
- **Proving is quasi-linear**, about 0.28 ms per constraint at the top end, and the proving key
  is ~474 bytes per constraint. Changing the public output by 1 made `verify` return false at
  every size.

## 6. PLONK: one universal setup, gates and copy constraints

Groth16's per-circuit ceremony is painful. **PLONK** (Gabizon, Williamson, Ciobotaru 2019)
needs only the universal powers-of-tau (KZG SRS). It is updatable and shared by every circuit
up to a size bound. It also replaces R1CS with a different arithmetization:

- **Gates**: every row `i` has three wires `a_i, b_i, c_i` and selector constants, and must
  satisfy `qL·a + qR·b + qO·c + qM·a·b + qC = 0`. Choosing selectors makes the row an addition, a
  multiplication, a constant, or a public input. `x[i+1] = x[i]² + i` is one gate with
  `a = b = x[i]`, `c = x[i+1]`, `qM = 1`, `qO = −1`, `qC = i`.
- **Copy constraints**: wires in different rows that must be equal (the output of gate 5 is the
  input of gate 9) are tied by a **permutation σ**. PLONK proves that
  "`(a, b, c)` is unchanged by σ" with a **grand product** polynomial `z(X)`. It accumulates
  `Π (w_i + β·id_i + γ)/(w_i + β·σ_i + γ)` and must return to 1. The `id` values for the three
  columns are `ω^i`, `k1·ω^i`, `k2·ω^i`, three disjoint cosets. snarkjs picks `k1, k2` in
  `plonk_setup.js:486-488`, and the products are in `computeZ`, `plonk_prove.js:381-390`.

The prover (`plonk_prove.js`) is five Fiat–Shamir rounds over a Keccak transcript (`:105`):

```mermaid
flowchart TD
    r1["Round 1: wire polys a, b, c with blinding b1..b6<br/>commit A, B, C  (:222-242)"] --> c1["transcript: vk selectors Qm Ql Qr Qo Qc S1 S2 S3, public inputs, A, B, C<br/>challenges beta, gamma (:321-346)"]
    c1 --> r2["Round 2: grand product z(X) for copy constraints<br/>commit Z (:358-390)"]
    r2 --> c2["challenge alpha (:466)"]
    c2 --> r3["Round 3: quotient t(X) = (gates + alpha*perm + alpha^2*(z(1)=1)) / Z_H<br/>degree about 3n, split into T1, T2, T3, blinded with b10, b11 (:481, :656-681)"]
    r3 --> c3["challenge xi (:696)"]
    c3 --> r4["Round 4: evaluate a, b, c, s1, s2 at xi and z at xi*omega (:702-707)"]
    r4 --> c4["challenge v (:724)"]
    c4 --> r5["Round 5: batched KZG opening proofs Wxi, Wxiw (:748-749)"]
    r5 --> out["proof: 9 G1 points + 6 field elements"]
```

The verifier (`plonk_verify.js`) recomputes the challenges (`calculatechallenges`, `:208`),
evaluates `L_1(ξ)` and the public-input polynomial (`:75-87`), and folds everything into two
G1 points `E` and `F` (`:97-107`). It finishes with **one 2-pair pairing check**
(`isValidPairing`, `:402-415`). So PLONK verifies with fewer pairings than Groth16 (2 vs 3), but
with ~18 G1 scalar multiplications instead of none. Its proof is bigger: 9 G1 + 6 Fr = 9·32 + 6·32
= 480 bytes compressed in the paper's count, or 768 bytes as snarkjs stores it uncompressed (my
inference from the field list).

### Experiment: the same circuits with PLONK

`snarkjs plonk setup` reads the same `.ptau` and needs no phase 2. It reported `Plonk
constraints: 1001` for N = 1000: 1000 gates plus one public-input row. Each `x² + i` fits one
gate. Same measurement method as for Groth16:

| Circuit | R1CS | PLONK gates | Prove (CPU) | vs Groth16 | Verify (CPU) | `.zkey` | Setup CPU |
|---|---|---|---|---|---|---|---|
| Poseidon preimage | 213 | **2,071** | 2,867 ms | 17x | 12.0 ms | 6.3 MB | 1.7 s |
| chain 1,000 | 1,000 | 1,001 | 935 ms | 2.0x | 12.4 ms | 1.55 MB | 0.8 s |
| chain 2,000 | 2,000 | 2,001 | 1,811 ms | 2.3x | 13.6 ms | 3.1 MB | 1.2 s |
| chain 4,000 | 4,000 | 4,001 | 2,947 ms | 2.0x | 11.8 ms | 6.2 MB | 1.7 s |
| chain 8,000 | 8,000 | 8,001 | 5,926 ms | 2.3x | 12.8 ms | 12.4 MB | 3.1 s |
| chain 16,000 | 16,000 | 16,001 | 11,480 ms | 2.6x | 12.6 ms | 24.8 MB | 5.4 s |

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#d62728, #1f77b4"}}}}%%
xychart-beta
    title "snarkjs prove CPU s vs constraints"
    x-axis "constraints" [1000, 2000, 4000, 8000, 16000]
    y-axis "CPU seconds" 0 --> 12
    line [0.935, 1.811, 2.947, 5.926, 11.480]
    line [0.462, 0.777, 1.450, 2.592, 4.412]
```

(Red, upper: PLONK. Blue, lower: Groth16. Same chain circuits.)

What the numbers show:

- **PLONK proves 2–2.6x slower** than Groth16 here. It makes 9 KZG commitments (A, B, C, Z,
  T1–T3, Wxi, Wxiw), each an MSM of size about n. It also evaluates the quotient on a 4n-point
  coset domain (`computeT`, loop at `plonk_prove.js:517`). Groth16 makes 5 MSMs (A, B in G1 and
  in G2, C, H; `groth16_prove.js:85-101`). The PLONK proving key is 3.3x larger (24.8 vs
  7.6 MB at 16k), because it stores the selector and permutation polynomials both as coefficients
  and as evaluations on that 4n domain (`computeT` reads them with `readToBuffer` at
  `plonk_prove.js:491-500`).
- **PLONK verifies faster in snarkjs**: 12–14 ms against 16–21 ms, because it uses one 2-pair
  pairing check (`plonk_verify.js:415-418`) where snarkjs's Groth16 uses 4 pairs.
- **The proof is bigger**: 9 G1 + 6 field elements (`A, B, C, Z, T1, T2, T3, Wxi, Wxiw` and
  `eval_a … eval_zw` in the JSON). That is 480 bytes compressed, 768 uncompressed, ~2.1 KB as
  JSON.
- **Additions are not free in PLONK.** The Poseidon circuit has 213 R1CS constraints with long
  linear combinations (the MDS matrix mixing). PLONK's 3-wire gates split those into 2,071 rows,
  and proving got 17x slower than Groth16. Production PLONKish systems (Halo 2, Plonky2/3,
  UltraPLONK) add custom gates and more wires for exactly this reason (from their docs).

## 7. STARKs and FRI: hashes instead of pairings

A **STARK** (Ben-Sasson et al. 2018) changes the bottom layer:

- **Arithmetization: AIR** (algebraic intermediate representation). The computation is an
  **execution trace**, a table with one row per step and one column per register. The rules are
  low-degree polynomial constraints between row `i` and row `i+1`. A CPU is a natural fit: one
  row per clock cycle. RISC Zero and SP1 prove RISC-V this way.
- **Commitment: Merkle trees over a Reed–Solomon encoding.** The prover evaluates each
  trace-column polynomial on a domain `blowup` times bigger than its degree (the
  **low-degree extension**, LDE), and Merkle-commits the values. No setup, no secret: the
  system is **transparent**.
- **Low-degree test: FRI** (Fast Reed–Solomon IOP of Proximity, 2018). It shows that the
  committed values are close to a polynomial of degree `< d`.

FRI folds the polynomial in half each round. Write `f(X) = f_e(X²) + X·f_o(X²)`. After a random
`α` from the transcript, the next layer is `f′(Y) = f_e(Y) + α·f_o(Y)` on the domain of squares,
which is half as big. From two values of the current layer, `f′(x²) = (f(x) + f(−x))/2 +
α·(f(x) − f(−x))/(2x)`. After `log d` rounds the polynomial is a constant. The verifier spot-checks
random positions through all layers (Merkle paths), and checks that each fold is consistent.

In winterfell: `FriProver::build_layers` (`fri/src/prover/mod.rs:179-198`) loops
`num_fri_layers` times. Each `build_layer` (`:202-222`) transposes evaluations into rows of N
(the folding factor: 2, 4, 8 or 16), hashes each row into one Merkle leaf so one path opens N
values, commits the layer to the channel, draws `alpha`, and calls `apply_drp` ("degree-respecting
projection", `fri/src/folding/mod.rs:86`). That function interpolates each row with a small FFT
and evaluates at `alpha`. The remainder polynomial is sent in the clear (`set_remainder`,
`:230-238`). Security is set by `air/src/options.rs:71-72`: "conjectured proof soundness is
bounded by `num_queries * log2(blowup_factor) + grinding_factor`" bits.

```mermaid
flowchart LR
    f0["layer 0<br/>f on 8192 points<br/>degree under 1024<br/>Merkle root 0"] -- "alpha0 = H(root0)<br/>fold pairs x, -x" --> f1["layer 1<br/>4096 points<br/>degree under 512"]
    f1 -- "alpha1" --> f2["layer 2<br/>2048 points"]
    f2 -- "..." --> fk["layer 10<br/>8 points, constant"]
    fk --> send["send the constant"]
    q["queries: 40 random positions<br/>open f(x), f(-x) in every layer<br/>check each fold"] -.-> f0
    q -.-> f1
    q -.-> f2
```

### Experiment: a toy FRI in Python (TOY, not secure, not a full STARK)

`fri_toy.py` (115 lines) uses the field `p = 3·2^30 + 1` (as in StarkWare's *STARK 101*
tutorial), a coset LDE with blowup 8, folding factor 2, SHA-256 Merkle trees, Fiat–Shamir for
`α` and the query positions, and 40 queries. It only proves "this committed vector is a
low-degree polynomial". It has no AIR, no constraint composition, no DEEP sampling, no grinding,
and no zero-knowledge.

```python
def fold(vals, xs, alpha):     # f'(x^2) = (f(x)+f(-x))/2 + alpha*(f(x)-f(-x))/(2x)
    half = len(vals)//2; inv2 = inv(2); out = []
    for i in range(half):
        a, b, x = vals[i], vals[i+half], xs[i]        # xs[i+half] = -xs[i]
        out.append(((a+b)*inv2 + alpha*(a-b)*inv2 % P * inv(x)) % P)
    return out
```

Honest prover, all verify (CPU time, one run each):

| Degree bound d | LDE size | Layers | LDE | Prove | Verify | Proof (2 paths per query per layer) | Proof (pair in one leaf) |
|---|---|---|---|---|---|---|---|
| 2^6 | 512 | 6 | 1 ms | 5 ms | 4 ms | 101.4 KiB | 52.7 KiB |
| 2^8 | 2,048 | 8 | 7 ms | 19 ms | 6 ms | 155.3 KiB | 80.3 KiB |
| 2^10 | 8,192 | 10 | 33 ms | 78 ms | 8 ms | 219.1 KiB | 112.8 KiB |
| 2^12 | 32,768 | 12 | 152 ms | 328 ms | 11 ms | 292.9 KiB | 150.4 KiB |
| 2^14 | 131,072 | 14 | 701 ms | 1,109 ms | 11 ms | 376.7 KiB | 192.9 KiB |

Proof size grows with `log² d` (layers × Merkle path length). Verify time grows with `log d`, and
the prover is quasi-linear. The "paired leaves" column is the size if `f(x)` and `f(−x)` share a
leaf, as winterfell's transposition does. Real STARKs cut this further: folding factor 8 or 16,
path deduplication, and smaller hashes. Production STARK proofs are typically 50–200 KB (RISC Zero
documents its succinct STARK receipt at "~200kB"). That is **1,000x a Groth16 proof**.

Soundness: I committed to non-low-degree vectors and ran FRI with **one** query, 400 proofs each:

| Cheater commits to | Accepted, blowup 8 (rate 1/8) | Accepted, blowup 2 (rate 1/2) |
|---|---|---|
| random values | 61/400 = 0.152 | 199/400 = 0.497 |
| a polynomial of degree 2d (too high) | 56/400 = 0.140 | 215/400 = 0.537 |

Each query passes a far-from-low-degree word with probability close to the **rate** ρ =
1/blowup. So 40 queries at blowup 8 give about 0.15^40 ≈ 2^−109. That matches winterfell's rule
"queries × log2(blowup)" = 120 bits, which is a *conjecture*. The proven bounds are weaker, and
grinding (a proof of work on the query seed) buys extra bits.

What STARKs give, and what they cost, compared with KZG systems:

- **Transparent**: no ceremony, no toxic waste. The only public parameter is a hash function.
- **Post-quantum (plausibly)**: security rests on hashes. Pairings and discrete logs fall to
  Shor's algorithm. (TLS made the same move for key exchange in [40-tls13.md](40-tls13.md),
  section 7.)
- **Fast, small fields**: STARKs work over 31- or 64-bit fields (BabyBear, Goldilocks, Mersenne-31),
  where multiplication is a machine instruction. Pairing-friendly curves need 254-bit fields.
- **Big proofs**: tens to hundreds of KB, and verification is hundreds of hashes.

## 8. Real use: Zcash, zk-rollups, zkVMs

These facts are from project docs and specs, not from code I ran.

- **Zcash** (2016) was the first large deployment. *Sprout* used BCTV14, a pre-Groth16 SNARK.
  *Sapling* (2018) moved to **Groth16 on BLS12-381** after the multi-party "Powers of Tau"
  ceremony. A shielded spend proves "I own a note in the commitment Merkle tree, here is its
  nullifier, and the values balance", without revealing which note. Note values are hidden in
  Pedersen commitments. *Orchard* (NU5, 2022) uses **Halo 2**: PLONK-style gates with a
  Bulletproofs-style inner-product commitment over the Pasta curves, so there is **no trusted
  setup**. ([46-bitcoin-ethereum.md](46-bitcoin-ethereum.md) covers the UTXO model it extends.)
- **zk-rollups** (zkSync, Scroll, Polygon zkEVM, Starknet, Linea and others) execute transactions
  off-chain and post the new state root plus a validity proof to Ethereum. A contract verifies
  the proof, so L1 doesn't re-execute anything. Here the point is **succinctness**: most rollup
  proofs are not zero-knowledge about the transactions (the data is published anyway). The EVM
  and its Merkle Patricia trie (sections 5-6 of
  [46-bitcoin-ethereum.md](46-bitcoin-ethereum.md)) are hard to arithmetize. Keccak costs about
  150k R1CS constraints per call (from circuit literature, not measured). That is why
  ZK-friendly hashes like Poseidon exist (measured below).
- **zkVMs** prove execution of an ordinary RISC-V program. **RISC Zero** proves RV32IM with a
  STARK over the BabyBear field in segments, aggregates segments with a recursion STARK (a STARK
  that verifies STARKs), and wraps the final ~200 KB STARK into a **Groth16 proof over BN254** for
  Ethereum (dev.risczero.com "Recursive Proving"). Its STARK-to-SNARK circuit is an R1CS circuit
  proven with snarkjs-compatible tooling (L2BEAT's ZK catalog says "Final wrap: Snarkjs
  (Groth16)"). **SP1** (Succinct) follows the same pattern on Plonky3, with a Groth16 or PLONK
  wrap. So a modern stack combines the systems: fast transparent STARKs for the bulk, and a tiny
  pairing SNARK at the end because L1 gas prices bytes and pairings.

```mermaid
flowchart TD
    prog["Rust program<br/>compiled to RISC-V"] --> exec["execute<br/>split trace into segments"]
    exec --> seg["segment STARKs<br/>BabyBear field, FRI"]
    seg --> rec["recursion STARK<br/>verifies STARKs, joins pairs"]
    rec --> succ["one succinct STARK<br/>about 200 KB"]
    succ --> wrap["STARK-to-SNARK<br/>R1CS circuit, Groth16 on BN254"]
    wrap --> l1["Ethereum verifier contract<br/>3 pairings, 256 B proof"]
```

### Experiment: why ZK-friendly hashes exist

Same compiler (circom 2.2.3), circomlib templates, constraints for hashing one input:

| Circuit | Non-linear constraints | Linear | Wires |
|---|---|---|---|
| `Poseidon(1)`, `--O2` | 213 | 0 | 215 |
| `Sha256(256)` (one 256-bit message), `--O1` | 29,412 | 1,852 | 31,209 |

SHA-256 is about 140x more expensive in R1CS. It works on bits, so every XOR, AND and 32-bit
addition becomes bit constraints. Poseidon is a sponge whose S-box is `x⁵` over the native field,
which is cheap in constraints. That is why Zcash Orchard, many rollups and zkVM recursion layers
hash with Poseidon/Poseidon2 inside the circuit and keep SHA-256/Keccak only where an external
protocol requires it. That last part is from project docs, not measured.

## Things that make zero-knowledge proofs special

- **"Could have made it myself" as a definition of secrecy.** Zero-knowledge is proven by a
  simulator, not by listing secrets. Measured: real and simulated Schnorr transcripts differ by
  TV 0.0136, against 0.0144 between two real runs. A biased-nonce prover sits at 0.456.
- **One hash turns a conversation into a document.** Fiat–Shamir makes Schnorr a signature
  (Ed25519 is exactly that equation, checked by hand against OpenSSL) and every SNARK
  non-interactive.
- **Polynomials amplify errors.** One wrong constraint makes a polynomial nonzero, and then it is
  nonzero almost everywhere. One random evaluation checks everything, with error `d/|F|`
  (measured 0.0314 against a bound of 0.0309 in `F_97`).
- **Trapdoors everywhere, and ceremonies to kill them.** Pedersen's `log_g h`, KZG's `τ` and
  Groth16's `α, β, γ, δ` all break binding if known. I opened one Pedersen commitment to two
  messages with the trapdoor. Multi-party ceremonies need just one honest participant.
- **Constant-size proofs.** Groth16 is 3 group elements and 3 pairings whatever the circuit size
  (measured with snarkjs: 723-byte JSON proof, 16–21 ms verify from 213 to 16,000 constraints).
- **Two families with opposite trade-offs.** Pairings give small proofs, a setup, and big fields.
  Hashes give big proofs, no setup, small fields, and plausible post-quantum security. Production
  zkVMs chain both: STARK, then recursion, then Groth16.
- **The circuit, not the cryptography, is the usual bug.** An under-constrained circom signal
  (`<--` without a matching constraint) lets a prover prove false statements with perfectly
  sound math.

## Where to start reading

1. Thaler, *Proofs, Arguments, and Zero-Knowledge*: the early chapters on interactive proofs
   and sum-check, then the chapters on Fiat–Shamir and Σ-protocols. Then Buterin's *QAP: from Zero to Hero* for the
   `x³ + x + 5` pipeline of section 3.
2. Schnorr 1989 and the Ed25519 paper / RFC 8032 section 5.1.7 (verify). Compare with
   [43-signal.md](43-signal.md) on XEdDSA.
3. arkworks `groth16/src/r1cs_to_qap.rs`: `witness_map_from_matrices` (`:178-241`), the whole QAP
   trick in 60 lines.
4. arkworks `groth16/src/prover.rs` (`create_proof_with_assignment`, `:57-135`) and
   `verifier.rs` (`:41-62`). Read them beside the construction in Groth 2016.
5. snarkjs `src/groth16_prove.js` (`:28-145`) to see the same algorithm with FFTs and multiexps
   as explicit steps, then `src/plonk_prove.js` rounds 1–5 (`:222-750`) beside the protocol section of
   the PLONK paper.
6. circom `circom/src/main.rs` (`start`, `:23-70`), then write a circuit and read its
   `.r1cs` with `snarkjs r1cs print`.
7. winterfell `fri/src/prover/mod.rs` (`build_layers`, `:179`) and `fri/src/folding/mod.rs`
   (`apply_drp`, `:86`), then `air/src/options.rs` for the security knobs. StarkWare's *STARK
   101* walks the same path in Python.
8. Try it:
   ```bash
   npm i snarkjs circomlib    # plus the circom binary from github.com/iden3/circom/releases
   snarkjs powersoftau new bn128 12 p0.ptau && snarkjs powersoftau contribute p0.ptau p1.ptau -e=x
   snarkjs powersoftau prepare phase2 p1.ptau final.ptau
   circom chain.circom --r1cs --wasm && node chain_js/generate_witness.js chain_js/chain.wasm in.json w.wtns
   snarkjs groth16 setup chain.r1cs final.ptau c.zkey && snarkjs groth16 prove c.zkey w.wtns proof.json public.json
   snarkjs plonk setup chain.r1cs final.ptau p.zkey && snarkjs plonk prove p.zkey w.wtns proofp.json pub.json
   ```

---

[← 71. Passwords and identity](71-passwords-identity.md) · [Index](README.md) · [73. Sandboxes →](73-sandboxes.md)
