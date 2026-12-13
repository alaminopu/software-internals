# Tor: onion routing, cell by cell

Sources read: `tpo/core/tor` at `ad1f42a` (2026-11-03, "Merge branch 'maint-0.4.9'"), a blobless
sparse clone of `src/`. Files read: `src/core/or/{circuitbuild.c, relay.c, command.c, sendme.c,
congestion_control_common.c, congestion_control_vegas.c, congestion_control_flow.c, or.h,
extendinfo.c, versions.c}`, `src/core/crypto/{relay_crypto.c, relay_crypto_tor1.c,
relay_crypto_cgo.c, onion_ntor.c, onion_ntor_v3.c, onion_crypto.c}`,
`src/feature/dirauth/{dirvote.c, voteflags.c}`, `src/feature/client/entrynodes.{c,h}`,
`src/feature/nodelist/{node_select.c, nodelist.c}`, `src/feature/hs/{hs_common.{c,h},
hs_client.c, hs_circuit.c, hs_descriptor.h}`, plus `ReleaseNotes`. Specs: `tpo/core/torspec` at
`5ae6ee9` (2026-11-03): tor-spec (`cell-packet-format.md`, `relay-cells.md`,
`create-created-cells.md` §ntor and §ntor-v3, `flow-control.md`), dir-spec
(`computing-consensus.md` §bandwidth-weights, `assigning-flags-vote.md`), guard-spec, rend-spec
(`protocol-overview.md`, `keyblinding-scheme.md`, `hsdesc-outer.md`), and proposals 289
(authenticated SENDMEs), 324 (RTT congestion control), 329 (conflux), 332 (ntor v3) and 359
(Counter Galois Onion). Paper background, from memory and not re-read: Dingledine, Mathewson and
Syverson, *Tor: The Second-Generation Onion Router* (USENIX Security 2004). The attack papers
in section 8 are also cited from memory. Arti: I only listed the crates of `tpo/core/arti` at
`f47956dd` (2026-11-04, `crates/arti` version 2.8.0) through the GitLab API.
Experiments: Debian's **tor 0.4.9.11** (OpenSSL 3.0.22, libevent 2.1.12), **chutney** `dbc640b`
(2026-11-02) for a private network on loopback, **stem 1.8.2** in a venv for the control port,
`tcpdump`/`tshark 4.0.17`, `openssl speed`, and Python 3.11 with `cryptography` for a toy model
of the onion layers. I also ran one **client-only** tor against the real network (no ORPort, no
relaying) for about 13 minutes. The source I read (main, 2026-11-03) is newer than the binary
(0.4.9.11, 2026-06-25). For everything I quote, the 0.4.9 branch and main agree as far as I
checked (the `ReleaseNotes` and the protocol lines the binary advertises), but I did not diff
them. Machine: a test VM, 1 vCPU, 2 GB RAM shared with other workloads. The load average reached 23
during the runs, and around 12:40 the memory cgroup OOM-killed processes, including my three
private-network authorities. Treat every latency here as "on a busy single core".

## What it is

When you open a website, the network sees your IP address talk to the site's IP address. Even
with TLS (see [40-tls13.md](40-tls13.md)), anyone on the path, and the site itself, learns
*who* talks to *whom*. **Tor** hides that by sending your traffic through three volunteer
servers (**relays**) in a row. Each relay knows only the one before it and the one after it:

- the **guard** (first hop) sees your IP address, but only encrypted data for the next relay;
- the **middle** sees two relays and nothing about you or your destination;
- the **exit** sees the destination and the plain request, but not who you are.

So the threat model is: **no single relay knows both ends**. Tor does *not* protect against an
adversary who can watch both ends at once (your link to the guard and the exit's link to the
site). Such an adversary can match timing and volume. Section 8 is about that.

The mechanism is **onion routing**. The client agrees on a separate key with each relay. It
then wraps each message in three layers of encryption, outermost for the guard. Each relay
removes one layer, like peeling an onion, and passes on what is left. Everything travels in
fixed-size 514-byte **cells**, so a relay cannot tell a keystroke from a video by size alone.

Analogy: you put a letter in three nested envelopes. Each one carries only the next address.
Each courier opens one envelope and hands on the rest. Only the last courier sees the
letter, and it has no idea who wrote it.

```mermaid
flowchart TD
    da["Directory authorities, about 9<br/>vote hourly on a consensus"] -. "signed list of ~9,400 relays<br/>flags, weights, keys" .-> c
    c["Client (Tor Browser)<br/>knows: everything"] -- "TLS link, 3 layers of cell crypto" --> g["Guard<br/>knows: client IP, middle"]
    g -- "TLS link, 2 layers" --> m["Middle<br/>knows: guard, exit"]
    m -- "TLS link, 1 layer" --> e["Exit<br/>knows: middle, destination, request"]
    e -- "ordinary TCP, TLS if https" --> s["Website<br/>knows: exit IP only"]
```

Other pieces this note covers: the **directory authorities** that publish the list of relays
(section 4), **guards** and path selection (section 5), **onion services**, servers that hide
their own location too (section 6), and flow and congestion control (section 7).

The C implementation (`tor`, called "little-t tor") is being rewritten in Rust as **Arti**
(`tpo/core/arti`). Its `crates/` directory has 79 crates, and their names follow the subsystems
of this note: `tor-cell`, `tor-proto` (channels, circuits, streams), `tor-relay-crypto`,
`tor-chanmgr`, `tor-circmgr`, `tor-guardmgr`, `tor-netdir`/`tor-dirmgr` (consensus),
`tor-relay-selection`, `tor-hsclient`/`tor-hsservice`/`tor-hscrypto`, `tor-llcrypto`, and the
newer `arti-relay`, `tor-dirserver` and `tor-dirauth`. I did not run Arti.

Size of the C files I read (`wc -l`):

| File | Lines | Role |
|---|---|---|
| `src/feature/dirauth/dirvote.c` | 5,015 | votes, consensus computation, bandwidth weights |
| `src/feature/hs/hs_service.c` | 4,754 | onion service side |
| `src/feature/client/entrynodes.c` | 4,349 | guard selection |
| `src/core/or/relay.c` | 3,658 | relay cells: receive, package, dispatch |
| `src/feature/hs/hs_client.c` | 2,834 | onion service client side |
| `src/core/or/circuitbuild.c` | 2,848 | path choice, CREATE2 and EXTEND2 |
| `src/feature/nodelist/node_select.c` | 1,207 | bandwidth-weighted relay choice |
| `src/core/crypto/onion_ntor_v3.c` | 760 | ntor v3 handshake |
| `src/core/or/sendme.c` | 768 | SENDME windows |
| `src/core/or/congestion_control_vegas.c` | 618 | Tor-Vegas |
| `src/core/crypto/relay_crypto_cgo.c` | 583 | new CGO cell encryption |
| `src/core/crypto/relay_crypto_tor1.c` | 313 | classic AES-CTR + SHA-1 cell encryption |

## 1. Cells and channels: 514 bytes inside TLS

Between two relays (or a client and its guard), Tor keeps one long-lived TLS connection, called
a **channel** (`channeltls.c`). Many circuits share one channel. The link handshake runs inside
TLS: both sides send `VERSIONS`, the responder sends `CERTS` and `AUTH_CHALLENGE`, and both
send `NETINFO` (tor-spec `negotiating-channels.md`). TLS here is only a pipe. Tor
authenticates relays with its own certificates, not with the web PKI.

Inside the pipe everything is a **cell**. With link protocol 4 or later, a fixed-size cell is
4 bytes of circuit ID, 1 byte of command, and a 509-byte body (`CELL_PAYLOAD_SIZE 509`,
`CELL_MAX_NETWORK_SIZE 514` in `or.h:529-532`). The circuit ID is local to one channel. Each
relay maps (incoming channel, circuit ID) to (outgoing channel, circuit ID). The commands
that matter are `CREATE2`/`CREATED2` (build a hop), `RELAY`/`RELAY_EARLY` (carry encrypted relay
cells along a circuit) and `DESTROY`. `command.c` dispatches them:
`command_process_create_cell` (`:227`), `command_process_created_cell` (`:415`) and
`command_process_relay_cell` (`:490`).

**Experiment: cells on the wire.** I captured loopback traffic of the private network
(section 2 has the setup) during six small HTTP fetches through a circuit, then counted TLS
record sizes on the relays' OR ports:

```
sudo tcpdump -i lo -s 200 -w cap1.pcap 'tcp portrange 5100-5107 or tcp port 18080 or tcp port 9006'
tshark -r cap1.pcap -d tcp.port==5100-5105,tls -Y tls.record -T fields -e tls.record.length | sort | uniq -c
```

| TLS record length | Count | Cells inside |
|---|---|---|
| 531 | 88 | 1 × 514 + 17 |
| 1,045 | 15 | 2 × 514 + 17 |
| 1,559 | 2 | 3 × 514 + 17 |

Every record is a whole number of 514-byte cells plus 17 bytes. 17 bytes is exactly the TLS 1.3
per-record overhead inside the length field: 1 byte of inner content type plus a 16-byte AEAD tag
(TLS 1.2 with AES-GCM would add 24). So the links ran TLS 1.3. That is an inference from sizes,
because I did not capture a handshake. With the 5-byte record header, one cell costs 536 bytes
in a TCP segment, which is the most common `length 536` in `tcpdump`. Section 5 of
[40-tls13.md](40-tls13.md) explains the record layer.

**Experiment: a 40 ms stall that comes from TCP, not from Tor.** Time to first byte through a
3-hop circuit on loopback was bimodal (15 interleaved fetches of a 6-byte file each, `curl
--socks5-hostname`, same circuit):

| Path | Median TTFB | Min | Max |
|---|---|---|---|
| direct to `127.0.0.1:18080` | 1.1 ms | 0.7 | 6.7 |
| 3 hops, same circuit | 41.9 ms | 4.2 | 49.7 |
| 3 hops, new SOCKS isolation (new circuit) | 29.6 ms | 9.6 | 69.8 |

6 of the 15 same-circuit fetches took 4-15 ms and 9 took 41-50 ms, with nothing in between. The
packet capture shows why:

```mermaid
sequenceDiagram
    participant M as middle relay, return leg
    participant X as exit relay
    participant W as web server
    X->>M: 12:21:47.064787 one 536-byte segment, one cell toward the client
    Note over M: nothing to send back, so the ACK is delayed
    W->>X: 12:21:47.068777 response body arrives at the exit
    Note over X: Nagle: earlier small segment unacked, hold the new one
    M->>X: 12:21:47.107116 delayed ACK, 42.3 ms after the segment
    X->>M: 12:21:47.107128 1,586 bytes (3 cells) leave 12 microseconds later
```

The exit had the response 38.4 ms before it sent it. It sent the cells 12 µs after the
ACK arrived. The request went client → `test002a` (port 5102) → `test005r` (5105) → `test004r`
(5104). The answer left the exit on a *different* TCP connection and reached the client through
`test000a` (5100). My reading is that the reply used the second leg of a conflux set
(section 7): the client had `CONFLUX_LINKED` circuits with both guards.

The stall itself is Nagle's algorithm meeting delayed ACK (both explained in section 2 of
[41-tcp.md](41-tcp.md)): a small segment waits while earlier small data is
unacknowledged, and Linux delays a lone ACK by about 40 ms. `rg NODELAY` over all of `src/`
finds nothing, so tor never sets `TCP_NODELAY` on its sockets. On the real network, RTTs are
larger than 40 ms and links are busy, so the effect matters less there. On loopback it hit 9
of my 15 requests.

## 2. Telescoping circuits and the ntor handshake

The client builds a circuit one hop at a time, which is called **telescoping**. It sends
`CREATE2` to the guard and gets `CREATED2`. Now it shares keys with the guard. Then it sends an
`EXTEND2` relay cell, encrypted for the guard, which says "extend to the middle, and here is my
handshake for it". The guard sends a `CREATE2` to the middle and wraps the answer in
`EXTENDED2`. The client repeats this through the guard and middle to reach the exit
(`circuit_send_first_onion_skin` `circuitbuild.c:1024`, `circuit_send_intermediate_onion_skin`
`:1172`, `circuit_finish_handshake` `:1325`). The guard never sees the client's key exchange
with the middle, so it cannot learn the middle's keys.

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Guard
    participant M as Middle
    participant E as Exit
    C->>G: CREATE2 (ntor v3 onion skin for G)
    G-->>C: CREATED2 (Y, AUTH) - keys for hop 1
    C->>G: RELAY_EARLY EXTEND2(M, onion skin for M), 1 layer
    G->>M: CREATE2 (skin copied from EXTEND2)
    M-->>G: CREATED2
    G-->>C: EXTENDED2 - keys for hop 2
    C->>G: RELAY_EARLY EXTEND2(E, skin for E), 2 layers
    G->>M: RELAY_EARLY, 1 layer left
    M->>E: CREATE2
    E-->>M: CREATED2
    M-->>G: EXTENDED2
    G-->>C: EXTENDED2 - keys for hop 3, circuit built
```

The key exchange is **ntor** (tor-spec `create-created-cells.md` §ntor). The relay has a
long-term curve25519 "onion key" `B`, published in the directory. The client makes an ephemeral
`x, X`. The relay makes `y, Y` and computes:

```
secret_input = EXP(X,y) | EXP(X,b) | ID | B | X | Y | "ntor-curve25519-sha256-1"
KEY_SEED     = HMAC-SHA256(secret_input, t_key)
AUTH         = HMAC-SHA256(verify | ID | B | Y | X | PROTOID | "Server", t_mac)
```

`EXP(X,y)` gives forward secrecy (ephemeral-ephemeral). `EXP(X,b)` proves that whoever answers
holds the onion key of the relay the client chose. Only the relay authenticates. The client stays
anonymous, which is the opposite of WireGuard's mutual Noise IK
([39-wireguard.md](39-wireguard.md), section 2). Signal's X3DH
([43-signal.md](43-signal.md), section 2) mixes several DH results in the same way, but between
two known identities.

Current clients use **ntor v3** (proposal 332, `onion_ntor_v3.c`, `PROTOID
"ntor3-curve25519-sha3_256-1"`). It has the same DH structure, with SHA3/SHAKE instead of HMAC.
It also carries an encrypted, authenticated extension message in each direction. The spec says:
"modern Tor clients _always_ have extensions to send ... so clients will always use ntor-v3".
In code, `circuit_pick_create_handshake` (`circuitbuild.c:908`) picks
`ONION_HANDSHAKE_TYPE_NTOR_V3` when congestion control or CGO is in use. The extensions
negotiate those two features (sections 3 and 7).

**Experiment: a private Tor network.** I used chutney with my own small template: 3 directory
authorities, 3 exit relays, 1 client and 1 onion service, all on 127.0.0.1:

```
./chutney --data-dir /tmp/tor-exp/net init --net-from-script-path networks/notes-tor
./chutney --data-dir /tmp/tor-exp/net configure
./chutney --data-dir /tmp/tor-exp/net start --launch-phase 1   # then 2, then 3
```

Each tor process started at about 47 MB RSS. The exits grew to 103-113 MB after the bulk
downloads in section 7. The client reached `Bootstrapped 100%` 40 s after the authorities
started. Through stem I asked tor to build 30 fresh circuits (`EXTENDCIRCUIT 0`, which lets tor
pick the path) and timed `LAUNCHED` → `BUILT`:

```python
cid = c.extend_circuit("0", await_build=False)   # then wait for the CIRC BUILT event
```

| Network | Circuits | Median build | Min | Max | Per-hop (EXTENDED events) |
|---|---|---|---|---|---|
| private, loopback | 30 of 30 built | 15.3 ms | 14.2 | 42.8 | one circuit's info log: under 1 ms, +7, +9 ms |
| real Tor network, client only | 8 of 15 built | 664 ms | 581 | 7,059 | about 135, +157, +270 ms |

On the real network each hop adds one more round trip through the hops already built, so the
three deltas grow: guard RTT, then guard+middle, then all three. 7 of my 15 real attempts
failed (5 with `DESTROYED`, 2 never finished within 70 s), and 2 of the built ones spent 4.6-4.9 s
on the first hop. I did not find out why. Candidates are the overloaded VM and tor's own
circuit-build timeout, so treat the failure rate as unexplained. Bootstrapping against the
real network took **61 s** (12:33:04 → 12:34:05). 47 s of that was spent downloading
microdescriptors (the 50% → 75% steps). On the loopback network the per-hop gaps (7-9 ms)
are mostly queueing on one CPU shared by 8 tor processes, not crypto:

**Experiment: per-hop crypto cost** (`openssl speed -seconds 2 -bytes 509 -evp ...`, same
OpenSSL 3.0.22 that tor links; tor uses its own curve25519 code, so the X25519 row is only an
estimate):

| Operation | Throughput | Per 509-byte cell or per op |
|---|---|---|
| AES-128-CTR | 6.94 GB/s | 73 ns |
| SHA-1 | 1.34 GB/s | 381 ns |
| SHA3-256 | 434 MB/s | 1.17 µs |
| X25519 | 38,439 op/s | 26 µs (ntor: about 3 per side, so about 80 µs) |

A circuit handshake costs tens of microseconds of CPU, and a cell costs well under a
microsecond per layer. On the real network, latency is all round trips. The real-network
TTFB to `https://check.torproject.org/api/ip` (5 interleaved runs on an already built circuit)
was **455-471 ms direct** and **1,316-1,500 ms through Tor**. The API answered `"IsTor":true`.

```mermaid
xychart-beta
    title "Time to first byte, median ms"
    x-axis ["direct lo", "3 hops lo", "onion warm", "onion cold", "real direct", "real 3 hops"]
    y-axis "ms" 0 --> 1500
    bar [1.1, 41.9, 28, 233, 466, 1488]
```

## 3. Onion layers: relay cells, the recognized field and the running digest

Inside a `RELAY` cell's 509-byte body sits a **relay cell** (tor-spec `relay-cells.md`). The
classic format is:

| Field | Size | Purpose |
|---|---|---|
| relay command | 1 | `BEGIN`, `DATA`, `END`, `CONNECTED`, `SENDME`, `EXTEND2`, ... |
| recognized | 2 | zero when the cell is fully decrypted |
| stream ID | 2 | which TCP stream on this circuit (0 for control commands) |
| digest | 4 | first 4 bytes of a running SHA-1 |
| length | 2 | bytes of data used |
| data + padding | 498 | `RELAY_PAYLOAD_SIZE = 509 - 11` |

The classic cell cipher is now called **tor1** (`relay_crypto_tor1.c`). Each hop has, per
direction, an AES-128-CTR stream and a SHA-1 state, both seeded from the handshake's KDF output
(20 + 20 bytes of digest seeds, 16 + 16 of key: `tor1_crypt_init`, `:222`). To send to hop
*d*, the client:

1. puts zeros in `recognized` and `digest`, adds the whole body to hop *d*'s forward SHA-1, and
   writes the first 4 bytes of the result into `digest` (`tor1_set_digest_v0`, `:31`);
2. encrypts with hop *d*'s key, then hop *d−1*'s, ..., then the guard's
   (`relay_encrypt_cell_outbound`, `relay_crypto.c:245`).

Each relay decrypts one layer and checks `recognized == 0`. If it is zero, the relay also checks
the digest, on a checkpointed copy of its running SHA-1 so it can roll back
(`tor1_relay_digest_matches_v0`, `:49`). If both match, the cell is for this relay. Otherwise
the relay forwards it. Going back toward the client, each relay *adds* a layer, and the client
tries hop 1, hop 2, hop 3 until one recognizes the cell (`relay_decrypt_cell`,
`relay_crypto.c:152`, the `do ... while` loop over `cpath`). That loop is also how the client
knows which hop sent a cell. CTR mode means encryption and decryption are the same operation
(`tor1_crypt_one_payload`). Because the digest *runs* over every cell on the circuit, it also
detects dropped or reordered cells.

```mermaid
flowchart TD
    p["plaintext relay cell<br/>DATA, stream 7, digest = SHA1 run of exit"] --> e3["AES-CTR with exit key"]
    e3 --> e2["AES-CTR with middle key"]
    e2 --> e1["AES-CTR with guard key"]
    e1 -- "RELAY cell on TLS link" --> g["guard: decrypt 1 layer<br/>recognized != 0, forward"]
    g --> m["middle: decrypt 1 layer<br/>recognized != 0, forward"]
    m --> x["exit: decrypt last layer<br/>recognized == 0 and digest matches"]
    x --> act["act on it: write 18 bytes to stream 7"]
```

**Experiment: the layers in Python.** `onion_layers.py` (about 100 lines, `cryptography` for
AES) models three hops with tor1. It sends a `DATA` cell to the exit and prints what each hop sees:

```
on the wire (client->guard): first 16 bytes 00526c1edcfc6b6d5bd780c55fb0b302
guard  peels layer: first 16 bytes c2a790d53da8e0bacfbf804ea789a631  recognized=0xa790  for_me=False
middle peels layer: first 16 bytes fa82a36c5e2902cfa2561a6e27c5cd45  recognized=0x82a3  for_me=False
exit   peels layer: first 16 bytes 0200000007d0ec0c3b0012474554202f  recognized=0x0000  for_me=True
       -> command=2 stream_id=7 length=18 data=b'GET / HTTP/1.0\r\n\r\n'
cell for middle: guard  for_me=False
cell for middle: middle for_me=True
tagging attack: exit removed tag, cell still authenticates = True
random 'recognized'==0 rate: 3 / 200000 (expected 2^-16 = 3.1)
```

The exit's view, `02 0000 0007 d0ec0c3b 0012 4745...`, is the table above: command 2 (`DATA`),
recognized 0, stream 7, digest `d0ec0c3b`, length 18, then `GET`. A cell for the middle (like
`EXTEND2`) gets only two layers. A cell that is not for a hop shows `recognized == 0` by
chance about once per 65,536 cells. That is why the digest check exists.

**Why tor1 is being replaced.** The tagging line in the output shows the weakness. AES-CTR is
malleable: XOR a pattern into the ciphertext and the same pattern appears in the plaintext. A
malicious guard can XOR a mark into a cell, and a colluding exit can XOR it out again before
the digest check. The cell authenticates, and the two relays now know they are on the same
circuit. This is a **tagging attack**, a cheap way to confirm a traffic correlation. The only
integrity check is a 4-byte digest at the last hop.

Tor 0.4.9 (stable since 2026-02-12, per `ReleaseNotes`) adds **Counter Galois Onion (CGO)**,
proposal 359, in `relay_crypto_cgo.c`. Each hop applies a wide-block, tweakable construction
called UIV+ to the whole 509 bytes. The cell starts with a 16-byte tag that chains from cell to
cell, so changing any bit garbles this cell and every later cell on the circuit. The proposal
lists the gains: non-malleable (tagging resistant), keys updated after each cell (forward
security), 128-bit authentication instead of a 16-bit "recognized" plus 32-bit digest, and no
SHA-1. The new cell body format (prop 359 §Relay cell format) is `tag[16] | command[1] |
length[2] | stream_id[2, only for stream commands] | data`. Clients negotiate CGO in the ntor v3
extension when the relay advertises `Relay=6` (`versions.c:498`, `extendinfo.c:69`,
`build_cgo_subproto_request` `circuitbuild.c:2725`). In the real consensus I fetched, 9,432 of
9,433 relays advertised `Relay=...6`. My private 0.4.9.11 network therefore very likely ran CGO,
not tor1. I could not confirm that from logs, and my Python model implements tor1 only.

## 4. The directory: authorities, votes and one signed consensus

A client must learn which relays exist, their keys, and how much bandwidth they have, without
trusting any single server. Tor uses a small set of **directory authorities** whose keys are
compiled into tor. Each relay uploads a signed descriptor to them. Once per hour, each
authority publishes a **vote** (its view of every relay and the flags it would assign). The
authorities exchange votes, each one computes the same **consensus** from them by a
deterministic algorithm, and they exchange signatures. Clients accept a consensus signed by
more than half of the authorities.

```mermaid
sequenceDiagram
    participant R as Relays
    participant A1 as Authority 1
    participant A2 as Authority 2..n
    participant C as Clients and caches
    R->>A1: signed server descriptor (keys, bandwidth, policy)
    R->>A2: same descriptor
    Note over A1,A2: T - VoteDelay - DistDelay - publish votes
    A1->>A2: vote (flags, measured bw)
    A2->>A1: votes
    Note over A1,A2: T - DistDelay - each computes it
    A1->>A2: detached signature
    A2->>A1: detached signatures
    Note over A1,A2: T = valid-after - publish
    A1->>C: consensus with more than n/2 signatures
```

In `dirvote.c`, `networkstatus_compute_consensus` (`:1528`) includes a relay only if more than
half of the authorities list it (`if (n_listing <= total_authorities/2) continue;`, `:2036`). It
gives a flag when more than half of the authorities *that vote on that flag* set it
(`flag_counts[...] > n_flag_voters[...]/2`, around `:2115`). The flags drive everything else:
`Guard`, `Exit`, `Fast`, `Stable`, `HSDir` (may store onion service descriptors), `BadExit`, and
`Sybil`. The `Sybil` flag replaces `Running` and `Valid` when too many relays share one IP
(`dir-spec assigning-flags-vote.md`, `get_sybil_list_by_ip_version` `dirvote.c:4473`).

**Experiment: the consensus of the private network.** The chutney authorities vote every 20 s
(`V3AuthVotingInterval 20 seconds`, versus 1 hour on the real network). Lightly cut:

```
network-status-version 3
vote-status consensus
consensus-method 35
valid-after 2026-11-04 12:19:20
fresh-until 2026-11-04 12:19:40
valid-until 2026-11-04 12:20:00
known-flags Authority Exit Fast Guard HSDir NoEdConsensus Running Stable StaleDesc Sybil V2Dir Valid
params AuthDirMaxServersPerAddr=0 cc_alg=2
r test005r NjUx7+pRXjMPhg7OGYslp4J0Kys c597vcKpfVhBB3/cYXgGazEmSKM 2026-11-04 12:18:57 127.0.0.1 5105 0
s Exit Fast Guard HSDir Running Stable V2Dir Valid
v Tor 0.4.9.11
pr Conflux=1 Cons=1-2 Desc=1-4 DirCache=2 FlowCtrl=1-2 HSDir=2 HSIntro=4-5 HSRend=1-2 Link=3-5 ...
w Bandwidth=4096
p accept 1-65535
...
bandwidth-weights Wbd=3349 Wbe=0 Wbg=0 Wbm=10000 Wdb=10000 Web=10000 Wed=3349 Wee=10000 Weg=3349 ...
directory-signature 6D2E8AB08A212D7175400FD20E2B3D4E49412971 137996516996862A5CA7D8AC3008EE618E7290D6
```

The file was 5,167 bytes for 6 relays and carried 3 signatures. Chutney forces `Guard`, `HSDir`
and `Exit` with `TestingDirAuthVote*` options, because a tiny network would not earn them.

**Experiment: the real consensus** (the microdescriptor consensus my client-only tor fetched):

| Item | Value |
|---|---|
| size | 3,359,467 bytes (microdescriptors: another 2,369,716) |
| relays (`r` lines) | 9,433 |
| `dir-source` entries / signatures | 8 / 7 (9 relays carry the `Authority` flag) |
| valid-after / fresh-until / valid-until | 11:00 / 12:00 / 14:00, `voting-delay 300 300` |
| flags | Valid 9,433, Running 9,433, Fast 9,067, Stable 8,080, HSDir 4,330, Guard 4,105, Exit 2,685, BadExit 41, MiddleOnly 36, Sybil 0 |
| versions | 9,386 on 0.4.9, 47 on 0.5.0 |
| some params | `cc_alg=2 cc_cwnd_inc_rate=31 cc_cwnd_min=124 cc_vegas_alpha_exit=186 cc_vegas_delta_exit=310 guard-n-primary-guards-to-use=2 hsdir_spread_store=4 AuthDirMaxServersPerAddr=8` |

**Bandwidth weights.** Clients choose relays at random, weighted by bandwidth, but a relay with
both Guard and Exit flags could fill any position. If clients used exits as middles, the scarce
exit bandwidth would run out. So the consensus carries weights `W<position><class>` in units of
1/10,000 (dir-spec `computing-consensus.md` §bandwidth-weights,
`networkstatus_compute_bw_weights_v10` `dirvote.c:1108`). For example, `Wmg` is the weight of
a Guard-flagged relay when picked as a middle. I summed the `w Bandwidth=` values by class:

| Class | Share of bandwidth | Weights in the real consensus |
|---|---|---|
| Guard only (G) | 47.7% | `Wgg=7269` as guard, `Wmg=2731` as middle |
| Exit only (E) | 21.8% | `Wee=10000` as exit, `Wme=0` never a middle |
| Guard+Exit (D) | 8.9% | `Wed=10000` as exit, `Wgd=0`, `Wmd=0` |
| neither (M) | 21.6% | `Wmm=10000` |

Exit bandwidth (E + D = 30.7%) is below a third of the total, so this is the "one class
scarce" case of the spec. Every byte of exit capacity is reserved for the exit position, and
guards give 27% of their weight to middles. `compute_weighted_bandwidths`
(`node_select.c:604`) multiplies each candidate's bandwidth by the weight for its class and
the position being chosen (`WEIGHT_FOR_GUARD`, `WEIGHT_FOR_MID`, `WEIGHT_FOR_EXIT`). Path rules
on top: no two relays on one circuit from the same IPv4 /16 or IPv6 /32
(`router_addrs_in_same_network`, `nodelist.c:2107`) or the same declared family
(`nodes_in_same_family`, `:2241`). Tor 0.4.9 also adds "happy families" for declaring families
(per `ReleaseNotes`).

## 5. Guards: why the first hop is fixed for months

If a client picked a fresh random first hop for every circuit, an adversary running a fraction
*f* of guard and exit capacity would sooner or later sit at both ends of one of the client's
circuits. A **guard** is a first hop the client keeps for months. Then either the client is
unlucky once (probability about *f*) or it is safe for a long time. This is a computed example,
not a measurement:

| Adversary share *f* of guard and exit bw | P(both ends) per circuit | P(at least once in 1,000 circuits), random entry | P(ever exposed), fixed guard |
|---|---|---|---|
| 1% | 0.0001 | 9.5% | 1% |
| 5% | 0.0025 | 91.8% | 5% |
| 10% | 0.01 | 99.996% | 10% |

Guards also stop an attacker from forcing a client onto attacker-run first hops by making
circuits fail. The guard algorithm (guard-spec, `entrynodes.c`) keeps several nested sets:

```mermaid
flowchart TD
    cons["Guard-flagged relays in the consensus<br/>4,105 on the real network"] --> samp["SAMPLED set<br/>bandwidth-weighted random sample, persisted<br/>max 60 or 20% of guard bw"]
    samp --> filt["FILTERED: allowed by config and path rules<br/>USABLE: also not known to be down"]
    filt --> conf["CONFIRMED: a circuit through it was used<br/>kept 60 days minimum"]
    conf --> prim["PRIMARY: first 3 of confirmed, then filtered<br/>circuits use these in order"]
    prim --> circ["circuit's first hop"]
```

The defaults in `entrynodes.h:431-467`: `DFLT_MAX_SAMPLE_SIZE 60`, `DFLT_GUARD_LIFETIME_DAYS 120`,
`DFLT_GUARD_CONFIRMED_MIN_LIFETIME_DAYS 60`, `DFLT_N_PRIMARY_GUARDS 3`,
`DFLT_N_PRIMARY_GUARDS_TO_USE 1`. The live consensus overrides the last one with
`guard-n-primary-guards-to-use=2`. I did not trace why the network uses two (proposal 291
discusses two guards). When my client-only tor exited after 13 minutes, its `state` file held
21 sampled guards, 4 of them confirmed. In the private network the client logged
`select_primary_guard_for_circuit(): Selected primary guard test002a ... from a list size of 1`
for each circuit, and `pathbias_count_build_success` counted 59 of 61 builds as successful
through that guard. **Path bias** (path-spec `detecting-route-manipulation.md`) watches for a
guard whose circuits fail too often, which can be a sign that it kills circuits it cannot
correlate.

Onion services add **vanguards** (layer-2 and layer-3 guards). In my experiments, the service's
circuits all went through `test001a` first and then through a small set of second hops, and
`HS_VANGUARDS` was a circuit purpose on both sides (`guard-hs-l2-number`, `entrynodes.c:4137`).

## 6. Onion services (v3): blinded keys, the HSDir ring, intro and rendezvous

An **onion service** hides the server too. Its address *is* its public key: 56 base32
characters encode `pubkey[32] | checksum[2] | version[1]` (rend-spec
`encoding-onion-addresses.md`, `hs_build_address` `hs_common.c:909`). I decoded the chutney
service's address:

```
7uldeb6akw44lmg3uldzwsspt46wlo2k4tgunxx3nhattwzjdzubr6ad -> 35 bytes, version 3,
checksum in address 18f8 = SHA3-256(".onion checksum" | pubkey | 0x03)[:2] = 18f8
```

Every day (one **time period**, `HS_TIME_PERIOD_LENGTH_DEFAULT 1440` minutes), the service
derives a **blinded key** from its identity key: `h = SHA3-256("Derive temporary signing key\0" |
pubkey | basepoint | "key-blind" | period_num | period_length)` (`build_blinded_key_param`
`hs_common.c:439`, rend-spec `keyblinding-scheme.md`), then `A' = h·A`. Anyone who knows the
address can compute `A'`, but from `A'` alone nobody can find the address. So the directories
that store the descriptor do not learn which service it belongs to, and descriptors from
different days cannot be linked.

**Where descriptors live: the HSDir hash ring.** Each relay with the `HSDir` flag gets a
position `SHA3-256("node-idx" | ed25519_id | shared_random_value | period_num | period_length)`.
Each descriptor replica gets `SHA3-256("store-at-idx" | blinded_key | replica | period_length |
period_num)` (`hs_build_hsdir_index` `:1086`, `hs_build_hs_index` `:1045`). The service uploads
each of `hsdir_n_replicas = 2` replicas to the next `hsdir_spread_store = 4` relays on the ring.
The client fetches from one of the next `hsdir_spread_fetch = 3` (`hs_common.h:112-116`,
`hs_get_responsible_hsdirs` `hs_common.c:1232`). The **shared random value** is a fresh random
number the authorities agree on every day by commit-and-reveal (srv-spec). It prevents an
attacker from placing a relay at the right ring position in advance.

The descriptor I read from the service's control port (`GETINFO hs/service/desc/id/<addr>`) was
14,107 bytes. Its outer layer is only `hs-descriptor 3`, `descriptor-lifetime 180`, a signing
key certificate, `revision-counter 6793391`, a `superencrypted` blob and a `signature`. The
**introduction points** are inside the two encrypted layers, and only someone who knows the
address can derive the keys for them. The service logged uploads to all 6 HSDirs, because 2 × 4
ring slots cover a 6-relay ring.

**The connection.** The client fetches the descriptor, picks a **rendezvous point** (RP), and
sends `ESTABLISH_RENDEZVOUS` with a random cookie. It then sends `INTRODUCE1` through one of the
service's introduction points. This cell carries the RP and the cookie, plus the client's half
of an hs-ntor handshake, encrypted to the service. The service builds its own circuit to the RP
and sends `RENDEZVOUS1` with the cookie and its handshake half. The RP joins the two circuits
(`hs_circ_send_introduce1` `hs_circuit.c:1445`, `hs_circ_handle_introduce2` `:1311`,
`hs_circuit_setup_e2e_rend_circ` `:1414`). The end-to-end keys form a virtual hop that the RP
cannot read (`RELAY_CRYPTO_ALG_TOR1_HSC`/`_HSS` in `relay_crypto.h`).

```mermaid
sequenceDiagram
    participant C as Client
    participant D as HSDir
    participant RP as Rendezvous point
    participant I as Intro point
    participant S as Onion service
    S->>I: ESTABLISH_INTRO (earlier, over 4-hop circuit)
    S->>D: upload descriptor (blinded key, encrypted intro points)
    C->>D: fetch descriptor (4-hop circuit)
    C->>RP: ESTABLISH_RENDEZVOUS(cookie), 3-hop circuit
    C->>I: INTRODUCE1(RP, cookie, hs-ntor half), 4-hop circuit
    I->>S: INTRODUCE2
    S->>RP: RENDEZVOUS1(cookie, hs-ntor reply), 4-hop circuit
    RP->>C: RENDEZVOUS2 - circuits joined
    C->>S: BEGIN and DATA, end-to-end encrypted through 6 relays
```

**Experiment: connecting to the onion service.** For each round I sent `SIGNAL NEWNYM`, which
calls `hs_client_purge_state()` (`mainloop.c:1369`) and drops cached descriptors and circuits.
Then I fetched `http://7uld...onion:5858/small.txt` once cold and five times warm, and recorded
`CIRC` and `HS_DESC` events from the client's and the service's control ports. Round 0,
relative to the curl start:

| t (ms) | Who | Event | Hops |
|---|---|---|---|
| 59 | client | `HS_DESC REQUESTED` | |
| 70 | client | `HS_CLIENT_HSDIR` circuit built (prebuilt 3-hop, extended to the HSDir) | 4 |
| 121 | client | `HS_DESC RECEIVED` | |
| 121 | client | `HS_CLIENT_REND` circuit built, `HSCR_CONNECTING` | 3 |
| 140 | client | `HS_CLIENT_INTRO` circuit built | 4 |
| 188 | service | `HS_SERVICE_REND` circuit built | 4 |
| 225 | client | first byte | |

| Round | Cold TTFB | Warm TTFB (5 fetches) |
|---|---|---|
| 0 | 225 ms | 34, 36, 25, 34, 27 |
| 1 | 262 ms | 30, 26, 27, 29, 28 |
| 2 | 219 ms | 27, 33, 27, 27, 29 |
| 3 | 241 ms | 29, 27, 28, 25, 42 |

The cold connection (median 233 ms) costs about 8× a warm one (median 28 ms), because it
needs the descriptor fetch, the introduction and the service's new circuit. Afterwards the
joined circuits were client `[test002a, test001a, test004r]`, where `test004r` is the RP, and
service `[test001a, test000a, test005r, test004r]`. Both circuits end at the RP, so data
crosses **6 relay hops**: 002a, 001a, the RP 004r, then 005r, 000a and 001a toward the
service. In a 6-relay test network, `test001a` appears on both sides. The service side also
had 20 open `HS_SERVICE_HSDIR` upload circuits and 6 `HS_SERVICE_INTRO` circuits. The 6 are
probably 3 intro points (`NUM_INTRO_POINTS_DEFAULT 3`) for each of the current and the next
descriptor (inference). The testing network makes a new consensus every 20 s, which probably
triggers re-uploads far more often than the real network would (inference).

## 7. Flow control and congestion control: from SENDME windows to Tor-Vegas

A relay must not accept data faster than it can forward it, or its queues grow without limit.
Tor's original answer is a **SENDME window** (tor-spec `flow-control.md`). The sender may have
`CIRCWINDOW_START 1000` cells in flight per circuit and `STREAMWINDOW_START 500` per stream. The
receiver sends a circuit-level `SENDME` cell every `CIRCWINDOW_INCREMENT 100` cells and a
stream-level one every `STREAMWINDOW_INCREMENT 50` (`or.h:446-456`, `sendme.c:417-500`). A fixed
window of 1,000 cells × 498 bytes is about 500 KB. On a 500 ms RTT that caps one circuit near
1 MB/s however fast the path is, and on a slow path it fills relay queues. Since proposal 289,
a SENDME is **authenticated**: it echoes the digest of the cell that triggered it
(`build_cell_payload_v1`, `sendme.c:291`). So a client cannot send SENDMEs for data it never
received, which used to let a client make an exit send unlimited data.

**Proposal 324 congestion control** replaces the fixed circuit window with a congestion window
(`cwnd`) driven by RTT, like TCP Vegas (compare [41-tcp.md](41-tcp.md), sections 5-6). Its
inputs:

- SENDMEs come every `cc_sendme_inc = 31` cells (`TLS_RECORD_MAX_CELLS = 16384/514 = 31`,
  `congestion_control_common.h:18`). The sender timestamps the cell that will trigger each SENDME
  and measures RTT when the SENDME arrives (`congestion_control_update_circuit_rtt`, `:792`).
- It estimates the bandwidth-delay product as `cwnd × min_rtt / ewma_rtt`, and **queue use** as
  `cwnd − BDP`. That is the number of cells sitting in queues somewhere on the path.
- In slow start, cwnd grows (RFC 3742 limited slow start) until queue use exceeds `gamma`. Then
  it sets `cwnd = BDP + gamma` and leaves slow start. After that it updates every
  `CWND_UPDATE_RATE` SENDMEs, which is `(cwnd + 480) / 961` rounded down
  (`congestion_control_st.h:194`). At the window sizes below, that is every SENDME. Above
  `delta`, drop to `BDP + delta − 1`. Above `beta`, decrease by 1. Below `alpha`, increase by 1
  (`congestion_control_vegas_process_sendme`). For exit circuits `OUTBUF_CELLS = 62`, so
  `alpha = 186`, `beta = 248`, `gamma = 186`, `delta = 310` (`congestion_control_vegas.c:28-44`).
  The real consensus sets the same values.
- Stream-level windows are replaced by `XON`/`XOFF` cells (relay commands 43 and 44) that the
  receiving edge sends when its local buffer fills or drains (`congestion_control_flow.c`).

The protocol line `FlowCtrl=2` advertises this. ntor v3 negotiates it per circuit, and **Conflux**
(proposal 329) builds on it. My client's `circuit-status` showed pairs of `CONFLUX_LINKED`
circuits with one `CONFLUX_ID` each. The two legs of a pair had different guards and middles
but the same exit, for example `[test002a, test004r, test003r]` and `[test000a, test005r,
test003r]`. The exit can then split one stream's traffic over both legs.

**Experiment: SENDME spacing.** I subscribed to the client's `DEBUG` log events through the
control port (the `Sandbox 1` that chutney sets forbids changing log files at runtime) and
downloaded a 5 MB file three times:

```
sendme_circuit_data_received(): Circuit deliver_window now 1000.
...
sendme_circuit_data_received(): Circuit deliver_window now 969.
sendme_circuit_consider_sending(): Queuing circuit sendme.
send_circuit_level_sendme(): Emitting SENDME version 1 cell.
sendme_circuit_data_received(): Circuit deliver_window now 999.
```

| Run | Relay cells seen in DEBUG | Circuit SENDMEs | Cells per SENDME | Stream SENDMEs | XON / XOFF | Throughput |
|---|---|---|---|---|---|---|
| `cc_alg=2` (Vegas) | 16,607 | 535 | 31.0 | 0 | 0 / 0 | 7.3-8.5 MB/s |
| consensus set to `cc_alg=0` | 15,764 | 508 | 31.0 | 0 | 0 / 0 | 6.5-7.7 MB/s |

The DEBUG stream dropped about half of the ~30,000 cells (15 MB / 498 bytes), but the ratio is
clean. The window starts at 1,000 and a SENDME goes out every 31 cells, not every 100. No stream
SENDMEs appear, because streams on cc circuits use XON/XOFF, and none were needed since curl read
fast enough. **I could not show the old 1000/100 and 500/50 behaviour.** I rewrote the
authorities' `ConsensusParams cc_alg=0`, sent SIGHUP, and waited until every relay and the
client had a consensus with `cc_alg=0`. Nothing changed, because the parameter is clamped:
`networkstatus_get_param(NULL, "cc_alg", CC_ALG_DFLT, CC_ALG_MIN, CC_ALG_MAX)` with
`#define CC_ALG_MIN 2` (`congestion_control_common.c:209-215`). Vegas is mandatory in this
version. The 1000/500 constants remain only for peers that do not negotiate congestion
control.

**Experiment: Vegas on a 20 MB download.** The sending side is the exit, and its info log
prints one `TOR_VEGAS` line per update (`congestion_control_vegas_log`). The 20 MB download
took 2.37 s (8.45 MB/s). The exit (`test003r`) logged 1,336 `SENDME RTT` lines for this
circuit, close to 20,000,000 / 498 / 31 = 1,295. That fits one line per SENDME, since the line
is printed on each congestion update (my reading of the code above, not checked further). In
the first 63 ms (slow start), cwnd went from 124 to 587 cells. min RTT was 12-14 ms and EWMA
RTT had a median of 23 ms. Both are loopback on a busy single core. After slow start, cwnd
stayed between 340 and 628 (median 454) and queue use sat just under `delta = 310`. Sampled
every 100 ms:

```mermaid
xychart-beta
    title "Exit cwnd during 20 MB, cells"
    x-axis "time since first Vegas update, x0.1 s" [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23]
    y-axis "cells" 0 --> 700
    line [587, 584, 615, 553, 506, 481, 444, 444, 462, 487, 482, 493, 422, 432, 446, 386, 396, 429, 425, 430, 435, 434, 420, 347]
```

The `CIRC_BW` events on the *client* reported `SS=1 CWND=124 RTT=0` throughout. That is the
client's own sending direction, which carried almost nothing (only SENDMEs), so its cwnd never
left the initial value. `RTT` is printed in whole milliseconds (`/1000` in
`congestion_control_get_control_port_fields`, `:1258`).

## 8. Known attacks: what the design does not stop

These are from the literature and from memory, not from experiments:

- **End-to-end traffic correlation.** An adversary who sees the client-to-guard link and the
  exit-to-site link can match packet timing and volume. Tor's low latency is what makes it
  usable, and it is also what makes correlation possible. Fixed-size cells and three hops do
  not help against it. Guards (section 5) limit how often a client is exposed. They cannot
  help once the guard, or the network path to it, is watched.
- **Network-level (AS) adversaries.** The two ends do not need to be relays. An autonomous
  system or IXP on both paths can correlate. BGP hijacks or interceptions can also *move* a
  path through the attacker (Sun et al., "RAPTOR", USENIX Security 2015). See
  [42-dns-bgp.md](42-dns-bgp.md), section 7, for how hijacks work and what RPKI ROV fixes.
- **Website fingerprinting.** A local observer (your ISP, Wi-Fi) sees only encrypted cells to
  the guard. Cell counts, directions and timing still form a signature for each website. Deep
  learning classifiers (Sirinam et al., "Deep Fingerprinting", CCS 2018) reported high accuracy
  in closed-world lab settings. Real open-world accuracy is lower and disputed. Tor's circuit
  padding machines (`padding-spec`) are a partial defence. The 536-byte records in section 1 are
  exactly what such an observer counts.
- **Sybil attacks.** Anyone can run relays, so an attacker can add many and try to become guard
  and exit. The defences are bandwidth-weighted selection (attackers must provide real
  bandwidth), the `Sybil` flag (`AuthDirMaxServersPerAddr=8` on the real network), families and
  the /16 rule, `Stable`/`Guard` thresholds that take days to earn, and authority operators who
  remove bad relays by hand. Known incidents (from memory): in 2014 a relay group combined
  Sybil HSDirs with a `RELAY_EARLY` tagging signal to deanonymize onion service users, and
  "KAX17" in 2021 ran a large share of middle and guard capacity.
- **Tagging and malleability.** Section 3 shows it on tor1. CGO in 0.4.9 is the fix.
- **Denial of service.** Circuit-creation floods use the CPU-heavy part, the handshakes in the
  cpuworker threads. The consensus `DoS*` parameters (rate limits per client IP) and
  proof-of-work for onion service introductions (`hspow-spec`) target this.

## Things that make Tor special

- **The threat model is spread across three operators.** No relay knows both ends, and the
  client's path choice (guards, weights, families, /16) is what keeps it that way. The weak spot
  is an observer at both ends, and Tor says so openly.
- **Everything is a 514-byte cell.** One fixed unit makes relays simple and hides message sizes.
  On the wire it shows up as 531-byte TLS 1.3 records.
- **Telescoping with one-way-authenticated DH.** ntor and ntor v3 authenticate the relay, never
  the client. Handshakes cost microseconds of CPU, and circuit building costs round trips.
- **A running digest, and now CGO.** tor1 used AES-CTR with a 16-bit "recognized" field and a
  4-byte running SHA-1. That was cheap but malleable, so 0.4.9 negotiates Counter Galois Onion,
  which is non-malleable and updates its keys after every cell.
- **Trust is a vote.** Nine authorities vote every hour. One deterministic algorithm turns the
  votes into a single signed document, which also carries the tuning parameters (`cc_*`,
  `guard-*`, `hsdir_*`) for the whole network.
- **Onion services make the address a key.** Key blinding, a daily shared random value and a
  hash ring keep directories from learning which service they serve. A rendezvous joins two
  anonymous halves.
- **Congestion control over an anonymity network.** It is Vegas on SENDME RTTs, with queue
  targets sized in TLS records, and it is now mandatory: `cc_alg` cannot be set below 2.
- **A rewrite in progress.** Arti splits the same subsystems into 79 Rust crates and now has
  relay and directory-authority crates too.

## Where to start reading

1. torspec `spec/tor-spec/cell-packet-format.md` and `relay-cells.md`: the cell formats in a few pages.
2. `src/core/or/or.h` around lines 440-590: all the size constants (509, 514, 498, windows).
3. `src/core/crypto/relay_crypto.c` (`relay_decrypt_cell`, `relay_encrypt_cell_outbound`), then
   `relay_crypto_tor1.c`. It is only 313 lines and is the whole classic onion layer.
4. torspec `spec/tor-spec/create-created-cells.md` §ntor and §ntor-v3, then
   `src/core/crypto/onion_ntor.c` (341 lines).
5. `src/core/or/circuitbuild.c`: `onion_extend_cpath`, `circuit_send_next_onion_skin`,
   `circuit_finish_handshake`.
6. `src/core/or/relay.c`: `circuit_receive_relay_cell` (`:236`) and
   `connection_edge_process_relay_cell` (`:2076`).
7. torspec `proposals/324-rtt-congestion-control.txt`, then `congestion_control_vegas.c`.
8. torspec `spec/dir-spec/computing-consensus.md`, then `dirvote.c` from
   `networkstatus_compute_consensus` (`:1528`).
9. torspec `spec/guard-spec/` and `src/feature/client/entrynodes.c` (its header comment, lines 1-140).
10. torspec `spec/rend-spec/protocol-overview.md`, then `src/feature/hs/hs_common.c` (blinding,
    ring indexes) and `hs_circuit.c`.
11. torspec `proposals/359-cgo-redux.md` and `src/core/crypto/relay_crypto_cgo.c`.
12. For Arti: `crates/tor-proto` and `crates/tor-circmgr` in `tpo/core/arti`.

---

[← 68. Time sync](68-time-sync.md) · [Index](README.md) · [70. BitTorrent and Kademlia →](70-bittorrent-dht.md)
