# WireGuard: a VPN tunnel small enough to read in an afternoon

Source read: the Linux kernel driver `drivers/net/wireguard/` in `torvalds/linux` at `6628e7d`
("Linux 7.4-rc1", 2026-11-01; sparse checkout), `WireGuard/wireguard-go` at `b3bc704`
(2026-10-25, `version.go` says `0.0.20250522`; read `device/`, `conn/`, `tun/`), and the
whitepaper, J. A. Donenfeld, *WireGuard: Next Generation Kernel Network Tunnel*
(wireguard.com/papers/wireguard.pdf, cited as "paper §N").
Experiments: the VM kernel **6.1.158** has WireGuard built in (`CONFIG_WIREGUARD=y`,
`/sys/module/wireguard/version` = `1.0.0`, `CONFIG_HZ=250`), so most experiments use the real
kernel driver, between two network namespaces joined by a veth pair. I also built **wireguard-go**
from the clone with **Go 1.27.3** (official tarball, sha256 checked; the build took 23 s) and ran it
on TUN devices in the same setup. Tools: **wireguard-tools v1.0.20210914** (`wg`), **iperf 3.12**,
**tcpdump 4.99.3**, **perf 6.1.190** (all Debian apt), and Python 3.11 with **cryptography 50.0.2**
(pip, in a venv) for re-doing the handshake math. The VM has 1 CPU shared with other jobs, so
throughput numbers are noisy. I report 2–3 runs each.
The running kernel (6.1) is older than the source I read (7.4-rc1). The protocol and the constants
are the same. Some internals (workqueue flags, NAPI setup) differ, and I say so where it matters.

## What it is

WireGuard is a **VPN tunnel**. It gives you a network interface, `wg0`. IP packets you send into
`wg0` come out encrypted inside UDP datagrams, travel over the normal network to a peer, and pop
out of the peer's `wg0` as the original IP packets. It runs on layer 3 (IP packets), not layer 2
(Ethernet frames).

The configuration is short. Each side has one **private key** (32 bytes, Curve25519). For each
**peer** you write down its **public key**, its UDP **endpoint** (IP and port), and its
**allowed IPs**, the addresses that peer may use inside the tunnel:

```
[Interface]
PrivateKey = <A's private key, base64>
ListenPort = 51820

[Peer]
PublicKey  = <B's public key, base64>
Endpoint   = 10.0.0.2:51820
AllowedIPs = 10.9.0.2/32
```

There are no certificates, no cipher negotiation and no "connect" step. You bring up the interface,
and the first packet you send to `10.9.0.2` triggers a one-round-trip key exchange.

Analogy: the SSH `authorized_keys` model applied to a network card. You trust public keys you
listed, and each key comes with a list of IP addresses it is allowed to speak for. The paper
calls this **cryptokey routing** (paper §2).

```mermaid
flowchart LR
    subgraph SA["Host A sends"]
        direction TB
        a1["app: ping 10.9.0.2<br/>packet enters wg0, wg_xmit"] --> a2["allowed-IPs lookup by DESTINATION<br/>10.9.0.2 belongs to peer B"]
        a2 --> a3["encrypt with B's session key<br/>ChaCha20-Poly1305, nonce = counter"]
        a3 --> a4["UDP send from port 51820<br/>to B's endpoint 10.0.0.2:51820"]
    end
    subgraph SB["Host B receives"]
        direction TB
        b1["UDP socket gets datagram<br/>find session by receiver index"] --> b2["decrypt, check tag and replay window<br/>authentic: remember sender address (roaming)"]
        b2 --> b3["allowed-IPs lookup by SOURCE<br/>10.9.0.1 must belong to peer A, else drop"]
        b3 --> b4["inner IP packet comes out of B's wg0"]
    end
    SA -- "UDP over veth or the Internet" --> SB
```

## 1. Design goals: small, no choices, routed by key

**The idea.** The paper sets three goals:

- **Small.** "WireGuard is implemented in *less than 4,000 lines of code* (excluding
  cryptographic primitives)" (paper §7). Small code can be audited.
- **No cipher agility.** "It intentionally lacks cipher and protocol agility. If holes are found in
  the underlying primitives, all endpoints will be required to update." (paper §1). There is one
  fixed suite: Curve25519 for Diffie-Hellman, ChaCha20-Poly1305 for encryption, BLAKE2s for hashing,
  HKDF for key derivation. There is nothing to negotiate, and no downgrade attack. Compare TLS,
  where the handshake has to agree on a cipher suite and a group first
  ([40-tls13.md](40-tls13.md)).
- **Cryptokey routing.** A peer is its public key. Each peer owns a set of IP prefixes. On send,
  the destination IP picks the peer (and so the key). On receive, the key that decrypted the packet
  must own the packet's source IP. The routing table and the firewall are the same table.

The protocol name in the code says the whole suite in one string:

```c
static const u8 handshake_name[37] __nonstring = "Noise_IKpsk2_25519_ChaChaPoly_BLAKE2s";   // noise.c:28
```

Everything is a fixed-size message. `messages.h:56` defines exactly four types:

| Type | Message | Size (UDP payload) | Layout (`messages.h`) |
|---|---|---|---|
| 1 | handshake initiation | **148** | type 4, sender index 4, ephemeral 32, encrypted static 32+16, encrypted timestamp 12+16, mac1 16, mac2 16 (`:80`) |
| 2 | handshake response | **92** | type 4, sender 4, receiver 4, ephemeral 32, encrypted empty 0+16, mac1 16, mac2 16 (`:89`) |
| 3 | cookie reply | **64** | type 4, receiver 4, nonce 24, encrypted cookie 16+16 (`:98`) |
| 4 | transport data | **32 + padded payload** | type 4, receiver index 4, counter 8, encrypted payload + 16-byte tag (`:105`) |

The "type" field is one byte plus three zero bytes, read as a little-endian `u32`, "it makes
checking faster" (`messages.h:64–73`). The receiver only accepts a handshake packet if its length
is *exactly* right (`validate_header_len`, `receive.c:28–45`).

**Size check.** `wc -l drivers/net/wireguard/*.[ch]` gives **6,069** physical lines in 7.4-rc1. A
rough filter that drops blank and comment-only lines leaves about **4,650**. The biggest files are
`noise.c` (860), `netlink.c` (607), `receive.c` (586) and `device.c` (475). The crypto primitives
live elsewhere (`lib/crypto/`), so the "under 4,000" claim from 2017 has grown a bit, but it is
still one evening of reading. The Go port is larger: about 13,300 lines of non-test Go in
`device/ conn/ tun/ replay/ ratelimiter/ tai64n/ ipc/`, because it carries its own UDP batching,
TUN offload code and platform variants.

**Experiment: is it in this kernel?**

```
$ cat /sys/module/wireguard/version
1.0.0
$ sudo ip link add wgtest type wireguard && ip -d link show wgtest
6: wgtest: <POINTOPOINT,NOARP> mtu 1420 qdisc noop state DOWN ...
    wireguard addrgenmode eui64 numtxqueues 1 ...
```

The default MTU is 1420: 1500 minus 80 bytes of worst-case overhead (40 IPv6 header + 8 UDP +
16 WireGuard header + 16 tag). The interface is `POINTOPOINT,NOARP` with `link/none`: no MAC
address, because there is no layer 2.

## 2. The Noise IK handshake: one round trip

**The idea.** WireGuard uses the Noise framework's **IK** pattern ("I" = the initiator sends its
static key Immediately, encrypted; "K" = the initiator already Knows the responder's static key).
`noise.c:20–26`:

```c
/* This implements Noise_IKpsk2:
 * <- s
 * ******
 * -> e, es, s, ss, {t}
 * <- e, ee, se, psk, {}
 */
```

Read it as a list of steps. `<- s` means the initiator knows the responder's static public key in
advance (from the config). Then:

- **Message 1 (initiator → responder):** `e` send a fresh ephemeral public key in clear; `es` mix
  DH(ephemeral, responder static) into the state; `s` send our static public key, *encrypted*;
  `ss` mix DH(static, static); `{t}` send an encrypted timestamp.
- **Message 2 (responder → initiator):** `e` its own ephemeral; `ee` DH(eph, eph); `se`
  DH(eph, initiator static); `psk` mix the optional pre-shared key; `{}` an encrypted empty
  payload, which is just a 16-byte auth tag proving the responder got the same keys.

After message 2 both sides derive two transport keys. One round trip, and the initiator can send
data right away. The responder must wait for the first data packet before it uses the new keys
(key confirmation, below).

Two running values carry the handshake state (paper §5.4):

- **H**, the *hash*: a BLAKE2s hash over everything sent so far (a transcript). Every encryption
  uses H as its associated data, so tampering with any earlier byte breaks a later tag.
- **C**, the *chaining key*: the secret. Each DH result is fed through HKDF together with C,
  producing a new C and, when needed, an encryption key k.

The helpers are short. `mix_hash` (`noise.c:432`) is `H = BLAKE2s(H || data)`. `kdf` (`:344`) is
HKDF with HMAC-BLAKE2s: extract `secret = HMAC(C, input)`, then expand
`T1 = HMAC(secret, 0x1)`, `T2 = HMAC(secret, T1 || 0x2)`, `T3 = HMAC(secret, T2 || 0x3)`.
`mix_dh` (`:404`) does `C, k = KDF(C, DH(priv, pub))`. `message_encrypt` (`:463`) encrypts with
ChaCha20-Poly1305 under k with **nonce 0** ("Always zero for Noise_IK", safe because every k is
used once) and AD = H, then mixes the ciphertext into H.

```mermaid
flowchart TD
    subgraph CK["chaining key C, secret"]
        c0["C = HASH(protocol name)"] --> c1["e: C = KDF1(C, eph_pub)"]
        c1 --> c2["es: C, k1 = KDF2(C,<br/>DH(eph_priv, resp_static_pub))"]
        c2 --> c3["ss: C, k2 = KDF2(C,<br/>DH(init_static, resp_static))<br/>DH precomputed per peer"]
    end
    subgraph HH["transcript hash H, public"]
        h0["H = HASH(HASH(C, identifier),<br/>resp_static_pub)"] --> h1["H = HASH(H, eph_pub)"]
        h1 --> h2["H = HASH(H, enc_static)"]
        h2 --> h3["H = HASH(H, enc_timestamp)<br/>H is the AD of the next message"]
    end
    c2 -- "key k1" --> s1["enc_static = AEAD(k1, nonce 0,<br/>init_static_pub, AD = H)<br/>32 + 16 bytes"]
    h1 -- "AD" --> s1
    s1 --> h2
    c3 -- "key k2" --> t1["enc_timestamp = AEAD(k2, nonce 0,<br/>TAI64N now, AD = H)<br/>12 + 16 bytes"]
    h2 -- "AD" --> t1
    t1 --> h3
```

Line by line in `wg_noise_handshake_create_initiation` (`noise.c:516–581`): `handshake_init`
(`:537`), `/* e */` generate and `message_ephemeral` (`:541–547`), `/* es */` `mix_dh` (`:550`),
`/* s */` `message_encrypt` of our static public key (`:555`), `/* ss */` `mix_precomputed_dh`
(`:560`), `/* {t} */` `tai64n_now` and `message_encrypt` (`:565–567`), then a random 32-bit
`sender_index` from the index hash table (`:569`, `peerlookup.c:132` `get_random_u32()`).

Details that matter:

- **The static-static DH is cached.** `wg_noise_precompute_static_static` (`noise.c:47`) computes
  DH(our static, peer static) when the config is set. So creating message 1 costs one key
  generation and one DH, and consuming it costs one DH before the responder even knows who is
  talking (`es`, `:608`), and one table lookup by the decrypted public key (`:617`).
- **The timestamp stops replays of message 1.** The responder keeps the newest timestamp per
  peer and drops any initiation that is not strictly newer:
  `replay_attack = memcmp(t, handshake->latest_timestamp, NOISE_TIMESTAMP_LEN) <= 0;`
  (`:633`). TAI64N is big-endian so `memcmp` orders it. It also refuses more than one initiation
  per peer per 20 ms (`flood_attack`, `:635`, `INITIATIONS_PER_SECOND = 50`). The nanoseconds are
  rounded down to a power of two so the timestamp does not leak a precise clock (`:503–509`).
- **Identity hiding.** The initiator's public key travels encrypted. A passive observer sees two
  random-looking ephemeral keys.
- **Three key slots per peer:** `previous`, `current`, `next` (`add_new_keypair`, `noise.c:198`).
  The initiator moves the new keys straight to `current`, because receiving message 2 proved the
  responder has them. The responder puts them in `next` and only promotes them when the first data
  packet arrives under them (`wg_noise_received_with_keypair`, `:253`). That first data packet is
  the key confirmation. If the initiator has nothing to send, it sends an empty keepalive right
  after the handshake (`receive.c:186`).

```mermaid
sequenceDiagram
    participant A as A initiator 10.0.0.1
    participant B as B responder 10.0.0.2
    Note over A: ping 10.9.0.2 has no session yet<br/>packet waits in staged queue
    A->>B: type 1 initiation, 148 bytes, sender_index=9075d907
    Note over B: mac1 ok, DH es, decrypt static,<br/>find peer A, DH ss, timestamp newer
    B->>A: type 2 response, 92 bytes, receiver=9075d907
    Note over A: DH ee and se, tag ok, keys go to current
    A->>B: type 4 data, 128 bytes, counter 0 (the queued ping)
    Note over B: first data under next keys,<br/>promote next to current
    B->>A: type 4 data, 128 bytes, counter 0 (echo reply)
    A->>B: type 4 data, counter 1
    B->>A: type 4 data, counter 1
    Note over A: received data, sent nothing for 10 s
    A->>B: type 4 keepalive, 32 bytes, counter 2, at t=10.547 s
```

**Experiment: capture the handshake.** Two namespaces `wgA` (10.0.0.1) and `wgB` (10.0.0.2) on a
veth pair (the same setup as in [15-containers.md](15-containers.md)), a kernel `wg0` in each with
tunnel addresses 10.9.0.1 and 10.9.0.2, `tcpdump -i vA` on A, then `ping -c 2 10.9.0.2`. I decoded
the pcap with a 40-line Python script that reads the WireGuard header:

```
   0.000 10.0.0.1:51820 > 10.0.0.2:51820 len=148 type=1 (handshake initiation) sender_index=9075d907
   0.000 10.0.0.2:51820 > 10.0.0.1:51820 len=92 type=2 (handshake response) sender=2164917a receiver=9075d907
   0.000 10.0.0.1:51820 > 10.0.0.2:51820 len=128 type=4 (transport data) receiver=2164917a counter=0 inner+pad+tag=112
   0.000 10.0.0.2:51820 > 10.0.0.1:51820 len=128 type=4 (transport data) receiver=9075d907 counter=0 inner+pad+tag=112
   0.501 10.0.0.1:51820 > 10.0.0.2:51820 len=128 type=4 (transport data) receiver=2164917a counter=1 inner+pad+tag=112
   0.501 10.0.0.2:51820 > 10.0.0.1:51820 len=128 type=4 (transport data) receiver=9075d907 counter=1 inner+pad+tag=112
  10.547 10.0.0.1:51820 > 10.0.0.2:51820 len=32 type=4 (transport data) receiver=2164917a counter=2 inner+pad+tag=16
```

The sizes are exactly 148, 92, and 32 + payload. The ping is an 84-byte IP packet. It is padded to
96 (a multiple of 16), plus 16 header bytes and a 16-byte tag = 128. The keepalive is a data
message with an empty payload: 16 + 0 + 16 = 32. Each side addresses the other by the random index
the other chose (`receiver=2164917a` is B's `sender`). In the IP header, `tcpdump -v` showed
`tos 0x88` on the two handshake packets and `tos 0x0` on data. That is
`HANDSHAKE_DSCP = 0x88 /* AF41 */` (`messages.h:126`). The first ping took 0.312 ms, including
the handshake, and the next ones took 0.074–0.079 ms.

**Experiment: redo message 1's math in Python.** Given B's private key and the captured 148 bytes,
a 90-line script with `hashlib.blake2s` and `cryptography`'s X25519 and ChaCha20Poly1305 does what
`wg_noise_handshake_consume_initiation` (`noise.c:583`) does:

```
mac1 in packet    f2e89f5611e7e0f5626051c4c8d3d252
mac1 recomputed   f2e89f5611e7e0f5626051c4c8d3d252 -> True
mac2 in packet    00000000000000000000000000000000 (all zero = no cookie)
C0 = 60e26daef327efc0 ... H0 = b7fbe9d0a7883b96 ...
decrypted initiator static key: WgzfgFNcnGyO/7IrAMQawxoQd9BHcaM3NETi40Gecx4= matches peer config: True
decrypted TAI64N timestamp: seconds=4611686020221130570 (unix 1793742656) nanos=33554432
sender_index 9075d907  final H after msg1 = 28c0a02d43630bce...
```

The decrypted static key is A's public key from `wg show`. The ChaCha20-Poly1305 tags verified
with H as associated data, so my hash chain matches the kernel's byte for byte. The unix time
equals the `latest handshake` that `wg show` printed. The nanoseconds are 33,554,432 = 2 × 2²⁴.
That is the rounding from `noise.c:508`: 1 s / 50 = 20 ms, rounded down to a power of two
= 2²⁴ ns ≈ 16.8 ms.

## 3. Staying silent: MAC1, cookies and rate limits

**The idea.** "One design goal of WireGuard is to avoid storing any state prior to authentication
and to not send any responses to unauthenticated packets" (paper §5.1, "Silence is a Virtue"). A
port scanner sees nothing. But a handshake costs Curve25519 math, so someone who floods
initiations could burn the CPU. WireGuard defends in layers. Each layer is cheaper than the one
behind it:

1. **Exact sizes.** Any length other than 148/92/64/≥32 is dropped before anything else
   (`receive.c:28–45`).
2. **mac1** (always required): a keyed BLAKE2s over the message, keyed by
   `HASH("mac1----" || responder's public key)` (`cookie.c:29`, `:75–81`). Only someone who knows
   the responder's public key can make a valid mac1. Checking it costs one hash, no DH.
3. **Under load only: mac2 and cookies.** The device counts queued handshake packets.
   `under_load = atomic_read(&wg->handshake_queue_len) >= MAX_QUEUED_INCOMING_HANDSHAKES / 8;`
   (`receive.c:112`), so 512 queued, and it stays "under load" for 1 s after
   (`:116–119`). Under load, a message with a valid mac1 but no valid mac2 does not get processed.
   The sender gets a **cookie reply** (type 3) instead (`receive.c:139–142`).
4. The **cookie** is `MAC(secret, source IP || source port)`, with a random secret rotated every
   2 minutes (`make_cookie`, `cookie.c:91–117`). It is sent encrypted with XChaCha20-Poly1305,
   with the initiator's mac1 as associated data (`cookie.c:193`). So only the real initiator can
   read it, and a forged cookie reply cannot be injected. The initiator stores it, and its *next*
   retry (on the normal 5 s timer, not at once) carries `mac2 = MAC(cookie, message)`. A valid
   mac2 proves the sender can receive packets at that IP. Then a per-IP **token bucket** applies:
   20 handshakes per second, burst 5 (`ratelimiter.c:35–38`).
5. Handshakes are processed on a separate workqueue (`wg-kex-*`, `device.c:335`), not in the
   packet receive path.

The cookie reply is 64 bytes, smaller than the 148-byte message that caused it, so it cannot be
used to amplify traffic (paper §5.4.7).

```mermaid
flowchart TD
    in["UDP datagram on port 51820"] --> len{"size and type exact?<br/>148 / 92 / 64 / 32 or more"}
    len -- "no" --> drop1["drop silently"]
    len -- "type 4 data" --> data["look up receiver index<br/>unknown index: drop silently"]
    len -- "type 1 or 2" --> q["handshake queue, wg-kex worker"]
    q --> m1{"mac1 valid?<br/>one BLAKE2s, no DH"}
    m1 -- "no" --> drop2["drop silently"]
    m1 -- "yes" --> load{"under load?<br/>512 or more queued, or was in last 1 s"}
    load -- "no" --> dh["do the DH work<br/>consume initiation or response"]
    load -- "yes" --> m2{"mac2 valid for my cookie<br/>for this source IP and port?"}
    m2 -- "no" --> ck["send 64-byte cookie reply, type 3<br/>XChaCha20-Poly1305, AD = their mac1"]
    m2 -- "yes" --> rl{"token bucket for source IP<br/>20 per s, burst 5"}
    rl -- "empty" --> drop3["drop"]
    rl -- "ok" --> dh
    dh -- "decrypt fails, unknown key,<br/>old timestamp" --> drop4["drop silently"]
    dh -- "valid" --> resp["send response, update endpoint"]
```

**Experiment: send garbage.** From namespace A, five UDP datagrams to B's port 51820, then the same
five to a closed port 51999 for contrast. Each socket was `connect()`ed, so an ICMP error would
show up as `ECONNREFUSED`:

```
port 51820  17 bytes of text                              -> no reply (1 s timeout)
port 51820  148 bytes, type=1, random body (bad MAC1)     -> no reply (1 s timeout)
port 51820  92 bytes, type=2, random body                 -> no reply (1 s timeout)
port 51820  64 bytes, type=3, random body                 -> no reply (1 s timeout)
port 51820  48 bytes, type=4, random index/counter        -> no reply (1 s timeout)
port 51999  17 bytes of text                              -> ICMP port unreachable (ECONNREFUSED)
port 51999  148 bytes, type=1, random body (bad MAC1)     -> ICMP port unreachable (ECONNREFUSED)
```

`tcpdump` on B's veth showed the five datagrams to 51820 arriving and nothing at all going back.
The closed port answered every datagram with `ICMP ... udp port 51999 unreachable`. So a scanner
cannot tell a WireGuard port from a port that drops everything. The UDP socket exists, so the
kernel itself sends no ICMP either. With wireguard-go in verbose mode the same test logged only
`Received packet with invalid mac1` twice (for the type 1 and type 2 junk). The other three were
dropped without a log line.

**Experiment: make it "under load".** Because I know B's public key, I can compute a *valid* mac1
on random junk. Then every packet passes layer 2 and costs B a DH. A Python loop sent such
initiations as fast as it could:

```
kernel, 100 initiations:       sent 100 in 0.00s;               replies: {}
kernel, 20000 initiations:     sent 20000 in 0.19s (106961/s);  replies by (type, size): {(3, 64): 18270}
kernel, 60000 initiations:     sent 60000 in 0.45s (133837/s);  replies by (type, size): {(3, 64): 59223}
wireguard-go, 20000:           sent 20000 in 0.29s (70174/s);   replies by (type, size): {(3, 64): 15315}
```

At 100 packets the queue never reached the threshold. B did the DH work for each one, found
nothing valid, and stayed silent. At 20,000 it switched to cookie mode, and almost every initiation
got a 64-byte type-3 reply instead of a DH. The wireguard-go log for that run counts
**16,051** `Sending cookie response for denied handshake message` lines and only **109**
`Received invalid initiation message` (initiations that got the full DH treatment before the
queue filled). The other ~3,800 were dropped when the queue was full. After the floods, a normal
ping through the tunnel worked (2/2 replies), because the existing session needs no handshake.

## 4. Transport data: counters, the replay window, and roaming

**The idea.** After the handshake each direction has its own 256-bit key. A data packet is
`type=4 | receiver index | 64-bit counter | ChaCha20-Poly1305(key, nonce=counter, IP packet + zero
padding)`. The counter is the nonce. It must never repeat under one key, and it also lets the
receiver reject replays.

- **Sending** assigns counters in order, under the peer's staged queue
  (`PACKET_CB(skb)->nonce = atomic64_inc_return(&keypair->sending_counter) - 1;`, `send.c:379`),
  and pads the plaintext to a multiple of 16 without going over the MTU (`calculate_skb_padding`,
  `send.c:141`). Padding hides exact packet sizes a little.
- **The header is exactly 16 bytes**, so decryption can run in place and stay aligned (paper
  §5.4.6). Receive looks up the session by `receiver index` in a hash table (`receive.c:516`). No
  key is tried by trial and error.
- **Replay window.** UDP can reorder packets, and parallel decryption reorders them too. So the
  receiver keeps a bitmap of recently seen counters (RFC 6479). `counter_validate`
  (`receive.c:295–331`) uses `COUNTER_BITS_TOTAL = 8192` bits, minus one machine word of slack,
  so the window is 8,128 packets on 64-bit (`messages.h:35–38`). The check runs **after** the
  Poly1305 tag is verified (`wg_packet_rx_poll`, `receive.c:461`), so an attacker cannot move the
  window with forged counters.
- **Hard limits.** A key is refused after `REJECT_AFTER_MESSAGES = U64_MAX - COUNTER_WINDOW_SIZE - 1`
  packets or `REJECT_AFTER_TIME = 180` seconds (`messages.h:42,46`; `decrypt_packet`,
  `receive.c:252–257`). The Go port uses `(1 << 64) - (1 << 13) - 1` (`constants.go`), a
  64-packet difference that never matters in practice.

**Roaming.** WireGuard does not keep a connection to an address. It keeps the last address that
sent an *authenticated* packet. After a packet decrypts and passes the counter check,
`wg_packet_consume_data_done` starts with `wg_socket_set_peer_endpoint(peer, endpoint);`
(`receive.c:343`). Handshake messages do the same after they verify (`receive.c:150`, `:172`). If
your laptop moves from Wi-Fi to LTE, its next packet updates the server's idea of where you are,
with no new handshake. The paper compares this to Mosh (§2.1). Unauthenticated packets never change
the endpoint.

**Experiment: roaming.** On A, I replaced the veth address 10.0.0.1 with 10.0.0.11 and pinged,
then changed A's listen port to 40000 and pinged again. I did not touch B:

```
B: wg show wg0 endpoints     ->  ...ecx4=  10.0.0.1:51820     (before)
A: ip addr add 10.0.0.11/24 dev vA ; ping           2 received
B: wg show wg0 endpoints     ->  ...ecx4=  10.0.0.11:51820
A: wg set wg0 listen-port 40000 ; ping               1 received
B: wg show wg0 endpoints     ->  ...ecx4=  10.0.0.11:40000
captured counters on B's veth: 13, 14 (from :51820), 15 (from :40000), same receiver index
```

The counter kept rising (13 → 14 → 15) under the same receiver index, so it was the same session,
just a new outer address. Five garbage datagrams sent from other ports afterwards left the endpoint
at `10.0.0.11:40000`.

**Experiment: withheld packets, replayed.** This one tests the replay window and roaming together.
I moved B's listen port away for a moment, so four pings from A (counters 5–8) were captured on
B's veth but never processed. Then I restored the port and re-sent those four captured datagrams
from a Python socket on a *new* port, in *reverse* order. Then I sent them a second time:

```
--- first replay (reverse order), from port 45678
sent captured packet counter=8 len=128 -> got 128-byte type-4 reply, counter=3
sent captured packet counter=7 len=128 -> got 128-byte type-4 reply, counter=4
sent captured packet counter=6 len=128 -> got 128-byte type-4 reply, counter=5
sent captured packet counter=5 len=128 -> got 128-byte type-4 reply, counter=6
B endpoint: 10.0.0.1:45678
--- the same four again, from port 45680
sent captured packet counter=8..5 -> no reply (x4)
B endpoint: 10.0.0.1:51820 (unchanged),  B transfer counters: unchanged
```

1. Out-of-order packets inside the window are accepted (8 first, then 7, 6, 5).
2. Each one carried an echo request, and B's echo replies went to **the Python socket**. These are
   genuine packets from A, so they authenticate, and B's endpoint for A moved to port 45678. An
   attacker in the path who holds back packets and re-sends them later from another address can
   redirect the tunnel this way. The paper accepts this: such an attacker "would not be able to
   decrypt or modify any payload, which merely amounts to a denial-of-service attack" that it could
   already do by dropping packets (§2.1). In my run A's own 15-second "no reply" timer (section 6)
   then sent a new handshake, and that moved the endpoint back to `:51820`.
3. The same packets a second time are rejected by `counter_validate`: no reply, no byte counted,
   and the endpoint did not move.

## 5. Allowed IPs: the routing table is the firewall

**The idea.** One table serves both directions:

- **Send:** `wg_xmit` calls `wg_allowedips_lookup_dst` on the packet's destination
  (`device.c:153`). No match means the packet is dropped with ICMP "host unreachable" and
  `-ENOKEY` (`device.c:154–163`, `:225–229`).
- **Receive:** after decryption, `wg_allowedips_lookup_src` on the inner *source* address must
  return the same peer whose key decrypted the packet (`receive.c:404–409`):

```c
	routed_peer = wg_allowedips_lookup_src(&peer->device->peer_allowedips, skb);
	wg_peer_put(routed_peer); /* We don't need the extra reference. */
	if (unlikely(routed_peer != peer))
		goto dishonest_packet_peer;
```

`dishonest_packet_peer` increments `rx_errors` and `rx_frame_errors` and frees the packet
(`receive.c:415–421`). So any packet that comes out of `wg0` has a source IP that a specific
public key owns. A firewall rule like "allow 10.9.0.2" on `wg0` really means "allow peer B's key".

**The data structure** (`allowedips.c`) is a binary radix trie with path compression, one for
IPv4 (32-bit keys) and one for IPv6 (128-bit). The paper says the authors also tried an allotment
table and an LC-trie, but "the simplicity of the venerable radix trie was preferred" with lock-free
RCU lookups (§7). Each node (`allowedips.h:15`) stores a prefix (`bits[16]`, `cidr`), two child
pointers and an optional peer pointer. Two details:

- Nodes are only created at prefixes that were inserted and at branch points. Long runs of
  one-child nodes are not stored.
- Keys are byte-swapped to host order once per lookup (`swap_endian`, `:13`). Then
  "how many leading bits match" is one XOR and one `fls` (find last set bit) per node
  (`common_bits`, `:82–92`). `find_node` (`:106–119`) walks down and remembers the last node that
  had a peer. That is longest-prefix match.

Lookups run under `rcu_read_lock_bh()` with no lock (`:132`). Writers (netlink config changes)
take a mutex and publish with `rcu_assign_pointer`. The same pattern as the page cache xarray in
[14-linux-kernel.md](14-linux-kernel.md). In the perf profile below, both trie lookups together
took 0.06% of CPU.

An illustration (not measured) of one interface with three peers. Lookups for 10.9.0.2 and
10.9.7.7 walk from the root and stop at the deepest matching node that has a peer:

```mermaid
flowchart TD
    r["root node 0.0.0.0/0<br/>peer C (default route)"] --> n1["10.9.0.0/16<br/>peer X (a whole site)"]
    r --> n3["192.168.0.0/16<br/>no peer, branch point only"]
    n1 --> n2["10.9.0.2/32<br/>peer B"]
    n3 --> n4["192.168.1.0/24<br/>peer D"]
    n3 --> n5["192.168.200.0/24<br/>peer E"]
    q1["lookup 10.9.0.2"] -.-> n2
    q2["lookup 10.9.7.7"] -.-> n1
    q3["lookup 8.8.8.8"] -.-> r
```

**Experiment: a forbidden source inside the tunnel.** B allows only `10.9.0.1/32` for peer A. I
added a second address 10.9.0.77 to A's `wg0` and pinged B *from* it. A encrypts the
packet, because the destination 10.9.0.2 is fine. B decrypts it, then sees the source:

```
B: ip -s -s link show wg0   before: RX errors 0, frame 0      peer A rx bytes 5632523988
A: ping -c 5 -I 10.9.0.77 10.9.0.2                ->  5 transmitted, 0 received, 100% loss
B: ip -s -s link show wg0   after:  RX errors 5, frame 5      peer A rx bytes 5632523988 (unchanged)
A: ping -c 1 -I 10.9.0.1 10.9.0.2                 ->  1 received
```

Five packets, five `rx_frame_errors`, and the per-peer receive counter did not move, because the
drop happens before `update_rx_stats` (`receive.c:412`). The kernel's message
`Packet has unallowed src IP` is a `net_dbg` line, and this kernel has no dynamic debug. With
wireguard-go, the same test printed the equivalent check (`device/receive.go:483`) in its log:

```
DEBUG: (wgb) 2026/11/03 22:00:43 IPv4 packet with disallowed source address from peer(Wgzf…ecx4)
DEBUG: (wgb) 2026/11/03 22:00:43 IPv4 packet with disallowed source address from peer(Wgzf…ecx4)
DEBUG: (wgb) 2026/11/03 22:00:43 IPv4 packet with disallowed source address from peer(Wgzf…ecx4)
```

## 6. Timers: rekey, keepalives, and silence by default

**The idea.** There is no "connected" state for the user to manage. A handful of per-peer timers
creates, refreshes and expires sessions in the background (paper §6). The constants
(`messages.h:41–53`):

| Constant | Value | Meaning |
|---|---|---|
| `REKEY_AFTER_TIME` | 120 s | initiator starts a new handshake when it sends on a key this old |
| `REKEY_AFTER_MESSAGES` | 2⁶⁰ | or after this many packets on one key |
| `REJECT_AFTER_TIME` | 180 s | a key is unusable after this |
| `REKEY_TIMEOUT` | 5 s | retry an unanswered initiation after 5 s + up to 333 ms jitter |
| `KEEPALIVE_TIMEOUT` | 10 s | received data but sent nothing for 10 s: send a 32-byte keepalive |
| `MAX_TIMER_HANDSHAKES` | 90 / 5 = 18 | retry for about 90 s, then give up and drop queued packets (`timers.c:46–62`) |
| key zeroing | 3 × 180 s | no new session for 9 minutes: wipe all keys (`timers.c:107–136`) |

The five timers are in `timers.c:12–28` and `wg_timers_init` (`:222`):

- **Rekey on send.** `keep_key_fresh` (`send.c:124–139`) runs after each send. The time-based
  rule only applies to the session's *initiator*. The paper says this avoids both sides rekeying
  at once (§6). The receive side has a last-minute rule: at 180 − 10 − 5 = 165 s it rekeys even
  if it only receives (`receive.c:220–240`).
- **Passive keepalive.** Received data starts `timer_send_keepalive` (10 s, `timers.c:157`). Sending
  anything authenticated cancels it (`:171`). So every data packet gets *some* answer within about
  10 s, real traffic or a keepalive.
- **Dead peer detection.** Sending data starts `timer_new_handshake` at 10 + 5 s + jitter
  (`timers.c:148`). Receiving anything authenticated cancels it (`:179`). If it fires, the peer
  went quiet, so start a new handshake (`:92`).
- **Silent when idle.** When nobody sends data, no timer sends anything. An idle tunnel puts zero
  packets on the wire, unless you set `persistent-keepalive` for NAT (`timers.c:138–145`).

```mermaid
flowchart LR
    ns(["No session"]) -- "first packet queued,<br/>send type 1" --> hs(["Handshaking"])
    hs -- "type 2 received,<br/>keys derived" --> es(["Established"])
    hs -.- rt["retransmit timer<br/>no reply in 5 s plus jitter: new type 1,<br/>new ephemeral key. After 18 tries<br/>give up and drop queued packets"]
    es -- "rekey: sending on a 120 s old key,<br/>or 15 s of silence after sending" --> hs
    es -.- ka["keepalive timer<br/>received data, sent nothing<br/>for 10 s: send 32-byte keepalive"]
    es -- "540 s without new keys:<br/>zero all key material" --> ns
```

**Experiment: four timers on the wire.**

1. *Keepalive:* in the first capture (section 2) A received the last echo reply at 0.501 s, sent
   nothing more, and sent a 32-byte keepalive at **10.547 s**.
2. *Rekey after 120 s:* `ping -i 1` for 250 s, while reading `wg show latest-handshakes`:
   handshakes at unix times **1793742778, 1793742899, 1793743019**, which is **121 s and 120 s**
   apart. The capture of the first two pairs showed type 1 + type 2 at 0.000 s and **120.829 s**.
   (tcpdump missed the third pair: I had not used `-U`, and the capture ended before its buffer was
   written.) The ping saw no gaps, because the old key keeps working while the new one is set up.
3. *Dead peer:* I took B's `wg0` down and kept pinging from A at 1/s. The data packets at
   0, 1, 2 … s went unanswered. Then A sent initiations at **15.271 s**, **20.647**, **26.023**
   and **31.399 s**, each with a new `sender_index` (a new ephemeral key each time). The first one
   came 15 s + jitter after the first unanswered packet. The retries were 5.376 s apart, every
   time. The code adds a random 0–333 ms. My guess is that the identical spacing comes from the
   kernel timer wheel: at HZ=250, a 5 s timer lands in a wheel level with 64-jiffy (256 ms)
   granularity, so the expiry gets rounded. This is an inference, not something I traced.
4. *Persistent keepalive:* `wg set wg0 peer B persistent-keepalive 2` produced 32-byte type-4
   packets at **0.000, 2.016 and 4.032 s** with counters 5, 6, 7 and no other traffic.

## 7. The data path: parallel crypto, per-peer order

**The idea.** Encryption is the expensive part, so it should use every core. But packets of one
flow must leave in order, or TCP sees reordering and slows down. The paper's first version used the
kernel's `padata` helper for this (paper §7.2). The current driver has its own simpler design with
two queues per packet:

1. A **device-wide ring** (`ptr_ring`) that any per-CPU crypto worker may take from, in any order.
2. A **per-peer queue** (`struct prev_queue`, a lock-free multi-producer, single-consumer list in
   `queueing.c:66–106`) that keeps the original order.

`wg_queue_enqueue_per_device_and_peer` (`queueing.h:154–175`) marks the packet
`PACKET_STATE_UNCRYPTED`, puts it on the peer queue first, then on the device ring, and kicks the
next online CPU's worker (round robin, `wg_cpumask_next_online`, `:122`). A worker
(`wg_packet_encrypt_worker`, `send.c:287`) encrypts, then sets the state to `CRYPTED` with a
release store and schedules the peer's TX work (`queueing.h:177–188`). The per-peer consumer
(`wg_packet_tx_worker`, `send.c:262–285`) only **peeks** at the head of the peer queue. It stops
as soon as the head is still `UNCRYPTED`, even if packets behind it are done:

```c
	while ((first = wg_prev_queue_peek(&peer->tx_queue)) != NULL &&
	       (state = atomic_read_acquire(&PACKET_CB(first)->state)) !=
		       PACKET_STATE_UNCRYPTED) {
```

Receive is the mirror image: `wg_packet_decrypt_worker` (`receive.c:493`) in parallel, then
`wg_packet_rx_poll` (`receive.c:438`), the per-peer **NAPI** poll function, delivers in order and
runs the replay check and the allowed-IPs check. The workqueues are named `wg-crypt-<dev>` and
`wg-kex-<dev>` (`device.c:335–350`).

Send also does work in batches. `wg_xmit` splits a big GSO packet into MTU-sized segments
(`skb_gso_segment`, `device.c:179`), and the whole list goes through one counter assignment and one
ring slot (`send.c:374–388`). At most 128 packets wait per peer while there is no session
(`MAX_STAGED_PACKETS`, `device.c:211`). Older ones get dropped first.

**wireguard-go does the same thing with goroutines and mutexes** (`device/send.go:23–45`: "The
order of packets (per peer) must be maintained, but encryption of packets happen out-of-order").
Each batch container is created **locked** and pushed to *both* `peer.queue.outbound` and
`device.queue.encryption` (`send.go:371`, `:385–386`). One encryption goroutine per CPU seals the
packets and calls `Unlock()` (`send.go:439–475`). The per-peer `RoutineSequentialSender` reads
containers from its channel in order and calls `Lock()` on each (`send.go:499`), so it blocks until
that one is encrypted. A Go channel plays the role of the ordered queue, and the mutex plays the
role of the state flag. See [09-go-runtime.md](09-go-runtime.md) for how those goroutines are
scheduled.

```mermaid
flowchart TD
    x["wg_xmit: lookup peer by dst<br/>GSO split into MTU-size skbs"] --> st["peer staged queue, at most 128<br/>assign counters 0,1,2,3 in order"]
    st --> both["wg_queue_enqueue_per_device_and_peer<br/>state = UNCRYPTED"]
    both --> pq["per-peer prev_queue, keeps order<br/>p0, p1, p2, p3"]
    both --> ring["device ptr_ring, any order"]
    ring --> w0["wg-crypt worker CPU 0<br/>encrypts p0, p2"]
    ring --> w1["wg-crypt worker CPU 1<br/>encrypts p1, p3"]
    w0 --> flag["set state = CRYPTED<br/>release store, queue peer TX work"]
    w1 --> flag
    flag --> tx["wg_packet_tx_worker<br/>peek head of prev_queue"]
    pq --> tx
    tx --> chk{"head still UNCRYPTED?"}
    chk -- "yes" --> wait["stop, a later worker will requeue us"]
    chk -- "no" --> send["UDP send in order<br/>then timers and keep_key_fresh"]
```

**Experiment: throughput and CPU cost.** `iperf3 -t 6` from namespace A to B, either straight over
the veth (10.0.0.2) or through the tunnel (10.9.0.2). During each run I sampled `/proc/stat` and
divided the busy CPU-seconds by the gigabytes received. Runs (each line is one run):

```
veth      42.52 / 53.85 / 53.67 Gbit/s     0.19 / 0.15 / 0.15 CPU-s/GB
veth, TSO+GSO+GRO off   14.05 / 12.61      0.57 / 0.64
kernel wg  2.42 /  2.00 /  2.64 Gbit/s     3.32 / 4.02 / 3.04 CPU-s/GB    (TCP retransmits 4 / 59 / 77)
wg-go      1.81 /  1.74 /  1.89 Gbit/s     4.44 / 4.61 / 4.23 CPU-s/GB    (retransmits 0 / 2 / 0)
```

What "CPU-s per GB" means here: the VM has **one** CPU, and both namespaces, iperf3's client and
server, TCP on both ends, encryption, decryption and the workers all share it. The CPU was 100%
busy in every run (idle 0.00 s), so throughput is just 1 / cost. The number is the *whole* cost of
moving one gigabyte one way: both ends together. On two real machines each side would pay roughly
half. That is my estimate, since encryption and decryption cost about the same. Also, on one CPU
the "parallel" workers cannot run in parallel. They all run on CPU 0 and take turns, which costs
context switches.

```mermaid
xychart-beta
    title "iperf3 throughput, median of runs, Gbit/s (1 CPU)"
    x-axis ["veth", "veth no offload", "kernel WireGuard", "wireguard-go"]
    y-axis "Gbit/s" 0 --> 60
    bar [53.67, 13.33, 2.42, 1.81]
```

```mermaid
xychart-beta
    title "CPU-seconds per GB moved, both ends on 1 CPU (lower is better)"
    x-axis ["veth", "veth no offload", "kernel WireGuard", "wireguard-go"]
    y-axis "CPU-s per GB" 0 --> 5
    bar [0.15, 0.61, 3.32, 4.44]
```

Kernel WireGuard costs about **22×** the CPU of a plain veth with offloads (3.3 vs 0.15
CPU-s/GB). Plain veth with offloads is mostly memory copies of 64 KB segments. Turning off
TSO/GSO/GRO on the veth (so it, too, handles 1,500-byte packets) costs 4× more. So a good part of
WireGuard's cost is per-packet work, not just crypto. wireguard-go cost about 34% more than the kernel by median (4.44 vs 3.32), though
the run-to-run ranges touch (4.23–4.61 vs 3.04–4.02), and its ping RTT was 0.27 ms versus 0.075–0.08 ms for the kernel. Each
wireguard-go process had about 170–290 MB RSS (packet buffer pools) after the benchmark.

**Where the CPU goes.** `perf record -a -g` for 4 s in the middle of a kernel-WireGuard iperf run
(16,040 samples):

```
    12.04%  [k] chacha_8block_xor_avx512vl      <- ChaCha20, AVX-512, 8 blocks at a time
    10.46%  [k] finish_task_switch.isra.0       <- switching between iperf3, napi and kworkers
     7.02%  [k] poly1305_blocks_avx512
     5.06%  [k] chacha_permute
     2.89%  [k] _raw_spin_unlock_irqrestore
     2.51%  [k] __napi_schedule
     2.44%  [k] copy_user_enhanced_fast_string
     ...
by thread:  napi/wg0-0 21.4%   iperf3 19.5%   six kworker/0:N threads (the wg-crypt workers) ~55%
```

All ChaCha20 and Poly1305 symbols together are about **28%** of samples. Every other `wg_*`
function is under 1% each. The `wg_allowedips_lookup_*` functions are 0.06%, and the handshake
code does not show up at all. The rest is the normal network stack, copies, and switching between
threads on the one CPU. The `napi/wg0-0` thread is the per-peer receive poll running in threaded
NAPI mode (`netif_threaded_enable(dev)` in the 7.4 source, `device.c:371`).

## Things that make WireGuard special

- **Silence by default.** Junk to the port gets no reply of any kind: no ICMP, no error, no
  cookie, not even for a 148-byte "initiation" with a bad mac1. A closed port at least sends ICMP
  unreachable. Even under a flood, the only reply is a 64-byte cookie, and only to senders who
  know the server's public key.
- **No negotiation.** One cipher suite, four fixed-size message types (148, 92, 64, 32+n bytes),
  and a handshake you can re-implement in ~90 lines of Python. My script reproduced the kernel's
  hash chain from a real capture and decrypted the initiator's identity.
- **The key is the identity, the route and the firewall.** The allowed-IPs trie picks the key on
  send and checks the source on receive. 5 forged-source pings became 5 `rx_frame_errors` and
  zero delivered packets.
- **Sessions you never see.** Timers create, refresh (every 120 s in my run: 121 s, 120 s) and
  retry (15.3 s, then every ~5.4 s) sessions. An idle tunnel sends nothing. Roaming is one line
  in the receive path: after a packet authenticates, its outer source becomes the endpoint.
- **Parallel but ordered, with almost no locks.** A device-wide ring for the crypto workers, a
  lock-free per-peer queue, and a state flag per packet. In the Go port: a channel and a locked
  mutex per batch. Crypto is ~28% of the profile. The rest is ordinary networking.
- **Compared with QUIC and TLS 1.3:** QUIC also uses connection IDs instead of IP/port, so it
  survives address changes, and it also has a 1-RTT handshake
  ([18-proxies-nginx-envoy-quic.md](18-proxies-nginx-envoy-quic.md)). But QUIC carries TLS 1.3 with
  certificates, negotiated cipher suites and 0-RTT ([40-tls13.md](40-tls13.md)). WireGuard's
  handshake knows the peer's key in advance, so it needs no certificates, no negotiation, and no
  replayable 0-RTT data. It always responds to the *first* message with a full 1-RTT answer.

## Where to start reading

1. `drivers/net/wireguard/messages.h` (128 lines): every constant and every wire format on one
   screen.
2. `noise.c`: the comment at `:20`, then `wg_noise_handshake_create_initiation` (`:516`) and
   `wg_noise_handshake_consume_initiation` (`:583`) side by side, with `kdf` (`:344`) and
   `mix_dh` (`:404`). Then `add_new_keypair` (`:198`) for the three key slots.
3. `receive.c`: `wg_packet_receive` (`:542`) → `wg_receive_handshake_packet` (`:92`, the
   under-load logic) or `wg_packet_consume_data` (`:509`) → `wg_packet_decrypt_worker` (`:493`) →
   `wg_packet_rx_poll` (`:438`, replay check) → `wg_packet_consume_data_done` (`:335`, roaming and
   the allowed-IPs source check).
4. `send.c` + `queueing.h`/`queueing.c`: `wg_packet_send_staged_packets` (`send.c:342`),
   `wg_queue_enqueue_per_device_and_peer` (`queueing.h:154`), `wg_packet_tx_worker`
   (`send.c:262`), and the 40-line MPSC queue in `queueing.c:66–106`.
5. `cookie.c` (236 lines), `timers.c` (246 lines, read the comment at the top), `allowedips.c`
   (`find_node`, `:106`), `ratelimiter.c` (`:35–38`).
6. wireguard-go: `device/send.go` (the comment at `:23`), `device/receive.go`
   (`RoutineHandshake`, `:271`, and `RoutineSequentialReceiver`, `:429`), `device/noise-protocol.go`
   for the handshake in Go, `tun/offload_linux.go` for how it gets GSO/GRO on a TUN device.
7. The whitepaper: §2 (cryptokey routing), §5.3 (cookies), §5.4 (exact message formulas), §6
   (timers), §7 (kernel implementation).
8. Try it (no config files needed):
   ```bash
   sudo apt install wireguard-tools iperf3 tcpdump
   sudo ip netns add wgA; sudo ip netns add wgB
   sudo ip link add vA netns wgA type veth peer name vB netns wgB
   sudo ip -n wgA addr add 10.0.0.1/24 dev vA; sudo ip -n wgB addr add 10.0.0.2/24 dev vB
   sudo ip -n wgA link set vA up; sudo ip -n wgB link set vB up
   wg genkey | tee privA | wg pubkey > pubA; wg genkey | tee privB | wg pubkey > pubB
   sudo ip -n wgA link add wg0 type wireguard; sudo ip -n wgB link add wg0 type wireguard
   sudo ip netns exec wgA wg set wg0 listen-port 51820 private-key privA \
        peer $(cat pubB) allowed-ips 10.9.0.2/32 endpoint 10.0.0.2:51820
   sudo ip netns exec wgB wg set wg0 listen-port 51820 private-key privB \
        peer $(cat pubA) allowed-ips 10.9.0.1/32 endpoint 10.0.0.1:51820
   sudo ip -n wgA addr add 10.9.0.1/24 dev wg0; sudo ip -n wgB addr add 10.9.0.2/24 dev wg0
   sudo ip -n wgA link set wg0 up; sudo ip -n wgB link set wg0 up
   sudo ip netns exec wgA tcpdump -U -n -i vA udp port 51820 &
   sudo ip netns exec wgA ping -c 2 10.9.0.2          # 148, 92, then 128-byte data packets
   sudo ip netns exec wgB wg show                      # endpoint, latest handshake, transfer
   sudo ip netns exec wgB ip -s -s link show wg0       # rx frame errors = allowed-IPs drops
   sudo ip netns del wgA; sudo ip netns del wgB
   ```

---

[← 38. QEMU and KVM](38-qemu-kvm.md) · [Index](README.md) · [40. TLS 1.3 →](40-tls13.md)
