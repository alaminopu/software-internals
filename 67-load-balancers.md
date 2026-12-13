# Load balancers: from ECMP and Maglev tables to least-connections and tail latency

Sources read: **Katran** `facebookincubator/katran` at `98c56dc` (2026-11-03): `katran/lib/bpf/balancer.bpf.c`,
`balancer_maps.h`, `balancer_consts.h`, `pckt_encap.h`, `encap_helpers.h`, `katran/lib/MaglevBase.cpp`,
`MaglevHash.cpp`, `MaglevHashV2.cpp`, `CHHelpers.{h,cpp}`, `MurmurHash3.cpp`, `Vip.cpp`,
`tests/MaglevHashTest.cpp`. **HAProxy** `haproxy/haproxy` at `a217562` (2026-11-03, version
`3.5-dev10`): `src/backend.c`, `src/lb_chash.c`, `src/lb_fwlc.c`, `src/lb_fwrr.c`, `src/lb_map.c`,
`src/check.c`, `src/server.c`, `include/haproxy/defaults.h`. **Linux IPVS** in the kernel tree at
`6628e7d` (2026-11-01; I added `net/netfilter/ipvs` and `include/net/ip_vs.h` to the existing sparse
clone): `ip_vs_core.c`, `ip_vs_conn.c`, `ip_vs_xmit.c`, `ip_vs_mh.c`, `ip_vs_twos.c`, `ip_vs_lc.c`,
`Kconfig`.
Papers: Eisenbud et al., *Maglev: A Fast and Reliable Software Network Load Balancer* (NSDI 2016);
Karger et al., *Consistent Hashing and Random Trees* (STOC 1997); Lamping & Veach, *A Fast, Minimal
Memory, Consistent Hash Algorithm* (2014, "jump consistent hash"); Mitzenmacher, Richa & Sitaraman,
*The Power of Two Random Choices: A Survey* (2001) and Mitzenmacher's thesis/IEEE TPDS 2001 paper.
I cite the papers from memory of their content; the algorithms I state precisely are the ones I
also read in code. Rendezvous hashing (Thaler & Ravishankar 1996) is also from memory.
Experiments ran on **HAProxy 2.6.12** (Debian 12 package, so ~3 years older than the source I read;
the algorithms I tested exist in both), **wrk 4.x** (preinstalled), **nftables 1.0.6**, `ipvsadm
1.31` (installed, but it could not work, see below), clang 14 + iproute2 for XDP, CPython 3.11 for
simulations, and Katran's own Maglev C++ files compiled into a tiny harness with g++ 12.
Machine caveat: a 1-vCPU Firecracker VM, 2 GB RAM shared with other workloads. The running
kernel is `6.1.158+` and is built **without** `CONFIG_IP_VS`, `CONFIG_NET_IPIP` and
`CONFIG_BPF_JIT`. So IPVS could not run at all (I used nftables NAT as the L4 stand-in), and XDP
programs attach but run on the eBPF interpreter. All HAProxy numbers are from a closed-loop load
generator on one CPU, with the "network" being veth pairs between network namespaces: they show
relative behaviour, not capacity.

## What it is

A **load balancer (LB)** sits in front of a group of identical servers ("backends", "reals",
"destinations" — every project uses a different word) and decides, for each piece of incoming work,
which server handles it. Clients only know one address, the **VIP** (virtual IP).

The big split is by what the balancer can see:

| | L4 (transport) load balancer | L7 (application) load balancer |
|---|---|---|
| Unit of work | a **packet** belonging to a **flow** (a TCP connection or UDP association) | a **request** (HTTP request, gRPC call, SQL query) |
| Identifies work by | the **5-tuple**: protocol, src IP, src port, dst IP, dst port | URL, headers, cookies, method, body... |
| TCP termination | no: packets pass through, the backend does the TCP handshake | yes: client TCP/TLS ends at the proxy, which opens its own connections to backends |
| Decision made | once per flow (then remembered) | once per request, so one client connection can fan out |
| Typical cost | tens of ns per packet, millions of packets/s per core | µs per request (parse HTTP, maybe TLS) |
| Examples | Google Maglev, Facebook Katran (XDP), Linux IPVS, nftables DNAT, AWS NLB | HAProxy (`mode http`), Envoy, nginx (see [18-proxies-nginx-envoy-quic.md](18-proxies-nginx-envoy-quic.md)) |

Large sites stack them: routers spread packets over a tier of L4 balancers with **ECMP**; the L4
tier spreads flows over L7 proxies; the L7 proxies pick a backend per request.

```mermaid
flowchart LR
    C["Clients"] --> R["Edge router<br/>ECMP: hash 5-tuple over<br/>equal-cost next hops"]
    R --> L1["L4 LB 1<br/>Maglev / Katran"]
    R --> L2["L4 LB 2"]
    R --> L3["L4 LB 3"]
    L1 -- "encapsulated<br/>(GRE / IP-in-IP / GUE)" --> P1["L7 proxy A<br/>HAProxy / Envoy"]
    L2 -- "encapsulated" --> P2["L7 proxy B"]
    L3 -- "encapsulated" --> P1
    P1 -- "new TCP conn,<br/>per-request choice" --> S1["app server 1"]
    P1 --> S2["app server 2"]
    P2 --> S2
    P2 --> S3["app server 3"]
    P1 -. "reply goes straight<br/>to client (DSR)" .-> C
    P2 -. "DSR" .-> C
```

The rest of this note goes bottom-up: why an L4 tier needs consistent hashing *and* a connection
table (§1), how Maglev builds its lookup table and how it compares to other consistent hashes (§2),
how Katran does it in XDP with IP-in-IP (§3), what Linux IPVS offers (§4), the L7 algorithms in
HAProxy and what they do to tail latency (§5), the balls-into-bins math behind "power of two choices"
(§6), and health checking (§7).

## 1. ECMP, and why an L4 tier needs consistent hashing *and* connection tracking

**ECMP** (equal-cost multi-path) is a router feature: if several next hops are equally good for a
destination, the router hashes each packet's 5-tuple and picks a next hop from the hash. All packets
of one TCP connection have the same 5-tuple, so they all go to the same next hop. The LB machines
each announce the same VIP over BGP (see [42-dns-bgp.md](42-dns-bgp.md)), so the router treats them
as equal-cost paths. ECMP is a stateless L4 load balancer built into every router; the Maglev paper
describes exactly this setup (from memory of the paper).

Two kinds of change break the simple picture:

1. **The set of LB machines changes** (one is drained, crashes, or is added). The router's hash now
   maps some existing flows to a *different* LB machine, which has never seen them.
2. **The set of backends changes** (deploy, crash, scale-up). A naive `hash % N` moves almost every
   flow to a new backend, and the backend kills the moved TCP connections with RST because it has no
   socket for them (see [41-tcp.md](41-tcp.md)).

The fix used by both Maglev and Katran is two mechanisms on top of each other:

- **Connection tracking**: each LB machine remembers `5-tuple → backend` for flows it has seen
  (Katran: a per-CPU `BPF_MAP_TYPE_LRU_HASH`, IPVS: `ip_vs_conn` hash table). This survives backend
  changes, because an existing flow keeps its recorded backend.
- **Consistent hashing** for the first packet (or any miss): a hash that every LB machine computes
  identically and that moves few flows when the backend set changes. This covers the case where a
  flow lands on a *different* LB machine after an ECMP change: that machine has no table entry, but
  its hash gives the same backend as the old machine's, as long as the backend set didn't change at
  the same time.

Section 3 shows this decision as Katran implements it.

**Experiment: connection tracking keeps old flows put.** No IPVS here, so I used the kernel's
netfilter NAT, which is also a conntrack-based L4 balancer. In namespace `lb67-f`:

```
nft: ip daddr 10.67.100.1 tcp dport 80 dnat to numgen inc mod 3 map { 0:10.67.1.2, 1:10.67.2.2, 2:10.67.3.2 } :8080
```

A Python client opens one keep-alive connection to the VIP, sends a request, then **replaces the
rule** so everything goes to `s4`, then sends a second request on the same connection and opens a new
connection:

```
old conn before rule change: s1, after: s1; new conn after change: s4
```

The NAT rule is only consulted for the first packet of a flow; afterwards the conntrack entry
decides. `/proc/net/nf_conntrack` shows the stored mapping (original tuple, then reply tuple):

```
tcp 6 119 TIME_WAIT src=10.67.1.1 dst=10.67.100.1 sport=32908 dport=80 src=10.67.2.2 dst=10.67.1.1 sport=8080 dport=32908 [ASSURED]
```

30 sequential `curl`s with `numgen inc` gave exactly 10/10/10; with `jhash ip saddr . tcp sport mod
3`, 300 curls gave 115/96/89 (a hash of random source ports, so uneven by chance), and a given source
port always mapped to the same backend.

## 2. Maglev hashing: a permutation per backend and a lookup table

Karger et al.'s **ring consistent hashing** places each backend at one or more points on a circle of
hash values; a key goes to the next point clockwise. Removing a backend only moves the keys that
pointed at it. With one point per backend the arcs are very uneven, so you add **virtual nodes**
(many points per backend). **Rendezvous hashing** scores every backend with `hash(key, backend)` and
takes the max: perfect, but O(N) per lookup. **Jump hash** (Lamping & Veach) is a 5-line loop with
no memory, but you can only add or remove the *last* bucket, so it suits numbered shards (as in
[45-dynamo-cassandra-scylla.md](45-dynamo-cassandra-scylla.md)'s rings, which use the ring method),
not arbitrary servers.

**Maglev hashing** (Eisenbud et al. 2016) trades a little disruption for O(1) lookup and near-perfect
balance. It builds a **lookup table** of size `M` (a prime, much larger than N). Each backend `i` gets
its own permutation of `0..M-1`:

```
offset_i = h1(name_i) mod M
skip_i   = h2(name_i) mod (M-1) + 1
permutation_i[j] = (offset_i + j * skip_i) mod M        # M prime, so this visits every slot once
```

Then the backends take turns: each one walks its permutation to the next slot that is still empty
and claims it, until all `M` slots are full. A packet goes to `table[hash(5-tuple) mod M]`. Because
backends take strict turns, with equal weights every backend owns `floor(M/N)` or `ceil(M/N)` slots.
When a backend disappears, the others mostly claim the same slots as before, because each still
walks its own fixed preference order; but a few slots shift as the race between backends changes,
so slightly more than `1/N` of keys move.

Katran's version, `MaglevHash::generateHashRing` (`katran/lib/MaglevHash.cpp`), is exactly that loop;
`MaglevBase::genMaglevPermutation` (`MaglevBase.cpp`) computes `offset` and `skip` with
`MurmurHash3_x64_64(endpoint.hash, seed...)` (seeds 42/0 and 2718281828/2307), and the ring size is
`RING_SIZE 65537` (`bpf/balancer_consts.h:55`). The kernel's IPVS `mh` scheduler
(`ip_vs_mh.c:158 ip_vs_mh_populate`) is the same algorithm with SipHash, a bitmap of taken slots,
and a default table of **4093** entries (`primes[]` at `:49`, chosen by `CONFIG_IP_VS_MH_TAB_INDEX`,
default 12).

```mermaid
flowchart TD
    a["for each backend i:<br/>offset_i = h1 mod M<br/>skip_i = h2 mod (M-1) + 1<br/>next_i = 0"] --> b["round: for i = 0 .. N-1"]
    b --> c["c = (offset_i + next_i * skip_i) mod M"]
    c --> d{"table[c] already taken?"}
    d -- "yes" --> e["next_i += 1"] --> c
    d -- "no" --> f["table[c] = i<br/>next_i += 1<br/>filled += 1"]
    f --> g{"filled == M?"}
    g -- "no, next backend" --> b
    g -- "yes" --> h["done: lookup is table[hash(flow) mod M]"]
```

**Experiment: my Python port vs Katran's C++.** I wrote the population in ~25 lines of Python
(`maglev()` in `/tmp/lb-exp/ch.py`, including a port of Katran's `MurmurHash3_x64_64`) and compiled
Katran's own `CHHelpers.cpp MaglevBase.cpp MaglevHash.cpp MaglevHashV2.cpp MurmurHash3.cpp` into a
harness that prints the table. The tables are **identical** for all six cases tried:

| version | M | weights | result | slot share of backends 0..3 |
|---|---|---|---|---|
| V1 | 65537 | 1 ×5 | identical | 0.2, 0.2, 0.2, 0.2 |
| V1 | 65537 | 1 ×100 | identical | 0.01 each |
| V1 | 65537 | 2,1,1 | identical | **0.3334, 0.3333, 0.3333** |
| V2 | 65537 | 2,1,1 | identical | 0.5, 0.25, 0.25 |
| V1 | 4093 | 1 ×7 | identical | 0.1429 each |
| V2 | 65537 | 3,1,1,1 | identical | 0.5, 0.1667, 0.1667, 0.1667 |

**Surprise: Katran's V1 weights barely work.** V1 gives backend `i` `weight` picks in the *first
round only*, then sets `weight = 1` (`MaglevHash.cpp`: `endpoints[i].weight = 1;`). With weights
2:1:1 the result is 1:1:1. Even 20000:10000:10000 gives only 0.435 / 0.282 / 0.282 (measured with
the C++ harness). `MaglevHashV2` uses a cumulative-weight counter and is proportional (0.50 / 0.25 /
0.25). Katran's own test (`tests/MaglevHashTest.cpp`, "V1 yields 4 vs 3 slots" for ring size 7)
documents the V1 behaviour; `CHFactory::make` defaults to V1 (`HashFunction::Maglev`).

**Experiment: balance and disruption of five schemes.** `bal.py` hashes 100,000 keys (SplitMix64 of
0..99,999) to N backends, then removes backend #3 (jump hash: the last one) or adds one, and counts
moved keys. "Extra moves" are keys that moved although their backend was not the one removed/added:
pure disruption, ideally 0. CPU time includes Python overhead.

N = 10 (ideal moved: 10.0% on remove, 9.1% on add):

| scheme | max/mean load | min/mean | moved on remove | moved on add | extra moves (rm / add) |
|---|---|---|---|---|---|
| `hash mod N` | 1.015 | 0.979 | 90.1% | 90.8% | 80.2% / 81.7% |
| ring, 1 point each | **2.375** | 0.041 | 2.9% | 7.0% | 0 / 0 |
| ring, 100 vnodes | 1.112 | 0.910 | 10.4% | 7.6% | 0 / 0 |
| ring, 1000 vnodes | 1.062 | 0.956 | 9.6% | 8.7% | 0 / 0 |
| Maglev M=251 | 1.036 | 0.982 | 16.5% | 14.3% | 6.3% / 5.5% |
| Maglev M=4093 | 1.012 | 0.990 | 10.9% | 10.1% | 0.9% / 0.9% |
| Maglev M=65537 | **1.008** | 0.988 | 10.2% | 9.5% | 0.24% / 0.36% |
| rendezvous | 1.010 | 0.984 | 10.0% | 9.0% | 0 / 0 |
| jump | 1.014 | 0.986 | 10.0% | 9.0% | 0 / 0 |

N = 100 (ideal 1.0%):

| scheme | max/mean | moved on remove | moved on add | extra (rm / add) | CPU s |
|---|---|---|---|---|---|
| `hash mod N` | 1.077 | 99.0% | 99.0% | 98.0% / 98.0% | 0.0 |
| ring, 1 point | 4.305 | 2.0% | 1.8% | 0 / 0 | 0.1 |
| ring, 100 vnodes | 1.277 | 1.1% | 1.2% | 0 / 0 | 0.1 |
| ring, 1000 vnodes | 1.110 | 0.98% | 0.99% | 0 / 0 | 0.6 |
| Maglev M=251 | 1.277 | 3.1% | 4.7% | 1.9% / 3.9% | 0.0 |
| Maglev M=4093 | 1.105 | 4.0% | 4.6% | 3.0% / 3.6% | 0.0 |
| Maglev M=65537 | 1.101 | 1.5% | 1.6% | 0.60% / 0.63% | 0.2 |
| rendezvous | 1.076 | 0.97% | 1.0% | 0 / 0 | **11.6** |
| jump | 1.085 | 1.0% | 1.0% | 0 / 0 | 0.5 |

At N=100 with 100,000 keys each backend gets only ~1,000 keys, so the max/mean of *every* good
scheme (~1.08-1.10) is mostly sampling noise of the keys. The scheme's own imbalance is better seen
by measuring the hash space each backend owns (`share.py`; max share × N, 1.000 is perfect):

| N | ring 1 pt | ring 100 vn | ring 1000 vn | Maglev 251 | Maglev 4093 | Maglev 65537 |
|---|---|---|---|---|---|---|
| 10 | 2.385 | 1.108 | 1.058 | 1.036 | 1.002 | 1.000 |
| 100 | 4.364 | 1.305 | 1.063 | 1.195 | 1.002 | 1.001 |
| 1000 | 8.033 | 1.341 | – | – | 1.222 | 1.007 |

```mermaid
xychart-beta
    title "Keys moved, 1 of 100 removed (%)"
    x-axis ["ring-1", "ring-100", "ring-1k", "mag-251", "mag-4093", "mag-65537", "rendezv", "jump"]
    y-axis "% of keys" 0 --> 4.5
    bar [2.01, 1.10, 0.98, 3.08, 3.96, 1.52, 0.97, 1.00]
```

What this shows:

- Maglev's table balance is essentially perfect when `M ≫ N` (1.000-1.007 for M=65537), which is
  better than a ring with 1000 virtual nodes, and lookup is one array index. Rings need many
  vnodes (N × V points and a binary search) to get close.
- Maglev pays with **extra disruption**: about 0.25-0.6% of all keys move for no reason when
  M=65537, rising to several percent if `M` is only ~40× N (M=4093, N=100). The paper recommends
  `M ≫ N` for this reason (from memory: it evaluates M=65537 and 655373). In an LB the connection
  table hides most of this disruption from existing flows; only new flows and table misses see it.
- Rendezvous and jump are perfect on disruption; rendezvous costs O(N) hashes per lookup (about 20× the
  CPU of the 1000-vnode ring here), jump cannot remove an arbitrary server.

## 3. Katran: Maglev in XDP, with IP-in-IP and direct server return

**XDP** (eXpress Data Path, see [06-ebpf.md](06-ebpf.md)) runs an eBPF program in the NIC driver
before the kernel allocates an `sk_buff`. The program returns `XDP_DROP`, `XDP_PASS` (continue into
the normal stack), `XDP_TX` (send back out the same NIC) or `XDP_REDIRECT`. Katran is Facebook's L4
LB built as one XDP program, `balancer_ingress` (`katran/lib/bpf/balancer.bpf.c:1160`). User space
(`KatranLb.cpp`, `Vip.cpp`) computes Maglev tables and writes only the changed slots into maps
(`Vip::calculateHashRing` returns a "delta").

The fast path, `process_packet` (`balancer.bpf.c:715`):

```mermaid
flowchart TD
    in["balancer_ingress: parse Ethernet, IP, TCP/UDP<br/>(ICMP, IPIP/GUE decap handled here)"] --> vip{"vip_map hit?<br/>(dst IP, port, proto)"}
    vip -- "no" --> pass["XDP_PASS: normal kernel stack"]
    vip -- "yes" --> lru{"SYN?"}
    lru -- "no" --> look{"per-CPU LRU<br/>has 5-tuple?"}
    look -- "hit" --> enc
    look -- "miss" --> ch
    lru -- "yes" --> ch["get_packet_dst: jhash(src, ports) mod 65537<br/>ch_rings slot gives real id"]
    ch --> upd["store flow in LRU<br/>(skipped above 125k new conns/s)"]
    upd --> enc["encap: add outer IP header to real<br/>dst MAC = gateway"]
    enc --> tx["XDP_TX"]
```

Details from the code:

- **The hash** is `jhash_2words(src, ports, seed)` for IPv4 (`get_packet_hash`, `:25`). The
  destination is not hashed; the VIP enters through `vip_num`, which selects that VIP's 65537-entry
  slice of the flat `ch_rings` array (`BPF_MAP_TYPE_ARRAY`, `CH_RINGS_SIZE = MAX_VIPS * RING_SIZE`
  = 512 × 65537 entries × 4 B ≈ 128 MiB, my arithmetic). Flags change the tuple: `F_HASH_NO_SRC_PORT`
  zeroes the source port (all connections from one client IP stick together),
  `F_HASH_DPORT_ONLY` hashes only the port (VoIP).
- **The connection table** is `lru_mapping`, an `ARRAY_OF_MAPS` holding one `LRU_HASH` per CPU
  (`balancer_maps.h:65-78`). Per-CPU means no locking between cores; it works because the NIC's
  RSS (receive-side scaling) sends all packets of a flow to the same CPU. The default size in user
  space is `kDefaultLruSize = 8000000` (`KatranLbStructs.h:41`). SYN packets skip the lookup
  (a SYN is always a new flow) and go straight to the hash.
- **SYN-flood guard**: `is_under_flood` (`:38`) counts new connections per second in a stats
  slot. Above `MAX_CONN_RATE = 125000` it stops inserting into the LRU, so a flood cannot evict
  real flows; new flows are still routed by the consistent hash, which needs no state.
- **UDP entries expire** after `LRU_UDP_TIMEOUT` = 30 s (`balancer_consts.h:144`); TCP entries
  only leave by LRU eviction.

**Encapsulation and direct server return (DSR).** Katran does not rewrite the packet's destination
(that would be NAT, and replies would have to come back through the LB). It wraps the original
packet in a new IPv4/IPv6 header (**IP-in-IP**, protocol 4 or 41, or optionally **GUE**, UDP
encapsulation) addressed to the chosen real server, using `bpf_xdp_adjust_head` to grow the packet
(`encap_v4`, `pckt_encap.h:88`). The backend decapsulates (an `ipip` tunnel device), sees the
original packet addressed to the VIP, which it has configured on a loopback device, and **replies
directly to the client** with the VIP as source. Only the small inbound direction crosses the LB;
the large outbound direction (responses) bypasses it. The Maglev paper describes the same design
with GRE (from memory).

The outer source address is `172.16.x.y`, with `x.y` built from `sport ^ src`
(`create_encap_ipv4_src`, `encap_helpers.h:40`; `IPIP_V4_PREFIX 4268` = bytes `0xAC 0x10`). My
inference: varying the outer source per flow lets the backend NIC's RSS hash spread encapsulated
flows over its CPUs, which it could not do if every packet came from the one LB address.

```mermaid
sequenceDiagram
    participant C as Client 198.51.100.7
    participant R as Router (ECMP)
    participant K as Katran host (XDP)
    participant B as Backend (VIP on lo, ipip0)
    C->>R: SYN dst VIP:443
    R->>K: same packet (ECMP picked this LB)
    Note over K: vip_map hit, SYN so skip LRU<br/>Maglev slot gives real 10.0.0.12<br/>record flow in per-CPU LRU
    K->>R: outer IP 172.16.x.y to 10.0.0.12 proto 4<br/>inner SYN to VIP untouched
    R->>B: encapsulated packet
    Note over B: ipip0 strips outer header<br/>inner dst VIP is local, TCP accepts
    B->>C: SYN-ACK src VIP:443 (direct, not via K)
    C->>R: ACK, data
    R->>K: LRU hit, same real
    K->>B: encapsulated
```

**Experiment: can XDP run here?** I compiled a 6-line XDP program that counts packets in an array
map (`clang -O2 -target bpf`) and attached it to the veth ends:

```
$ ip -n lb67-f link set dev lb67v1 xdpgeneric obj xdp_cnt.o sec xdp   -> "xdpgeneric ... prog/xdp id 1367"
$ ip -n lb67-f link set dev lb67v2 xdp obj xdp_cnt.o sec xdp          -> "xdp ... prog/xdp id 1372"  (veth native mode)
$ ping -c3 from lb67-b2; bpftool map dump  -> value 3
$ bpftool prog show id 1372 -> "xlated 96B  not jited"
$ bpftool feature probe kernel -> CONFIG_BPF_JIT is not set
```

So both generic and veth-native XDP attach and see packets, but programs are interpreted (as
[06-ebpf.md](06-ebpf.md) found). I did not build Katran itself: it needs folly and a large CMake
build, and the backends could not decapsulate anyway because this kernel lacks `CONFIG_NET_IPIP`.
The packet flow above is from reading the source, not from a run.

## 4. Linux IPVS: an L4 balancer inside netfilter

**IPVS** ("IP Virtual Server") is the kernel's built-in L4 LB, configured with `ipvsadm` (and used
by kube-proxy's IPVS mode, see [19-kubernetes.md](19-kubernetes.md)). It hooks netfilter
(`ip_vs_in_hook`, `ip_vs_core.c:2102`). Per packet: look up the connection table
(`pp->conn_in_get` → `ip_vs_conn_in_get`, `ip_vs_conn.c:413`, a SipHash of proto, addresses and
ports, `ip_vs_conn_hashkey` at `:184`); on a miss, `ip_vs_schedule` (`ip_vs_core.c:618`) asks the
service's scheduler for a destination and creates an `ip_vs_conn`; then the connection's
`packet_xmit` function forwards it in one of three **forwarding modes**:

```mermaid
flowchart LR
    pkt["packet to VIP:port<br/>ip_vs_in_hook"] --> conn{"ip_vs_conn<br/>exists?"}
    conn -- "no" --> sch["ip_vs_schedule<br/>scheduler picks dest<br/>new ip_vs_conn"]
    conn -- "yes" --> mode
    sch --> mode{"forwarding method"}
    mode -- "NAT (-m)" --> nat["ip_vs_nat_xmit: rewrite dst IP/port<br/>replies must return via LB<br/>(LB is the default gateway)"]
    mode -- "DR (-g)" --> dr["ip_vs_dr_xmit: keep IP header,<br/>send to real's MAC on same L2<br/>real replies directly"]
    mode -- "TUN (-i)" --> tun["ip_vs_tunnel_xmit: IP-in-IP to real<br/>real can be in another subnet<br/>replies directly"]
```

- **NAT** (`ip_vs_nat_xmit`, `ip_vs_xmit.c:787`) is what my nftables experiment did. It works with
  unmodified backends but both directions pass the LB.
- **DR** ("direct routing", `ip_vs_dr_xmit`, `:1439`) is DSR at layer 2: the packet keeps the VIP as
  destination and is just sent to the real server's MAC address. The real must be on the same L2
  segment and have the VIP on a non-ARPing interface.
- **TUN** (`ip_vs_tunnel_xmit`, `:1147`) is Katran's model: IP-in-IP, any routed network, DSR.

Schedulers are modules (`ip_vs_<name>.c`). The ones the task asked about:

| scheduler | rule (from source) |
|---|---|
| `rr`, `wrr` | rotate, weighted rotate |
| `lc` | least "overhead" = `activeconns * 256 + inactconns` (`ip_vs_lc.c:33`) |
| `wlc` (default) | overhead / weight |
| `sh`, `dh` | static hash of source/dest IP into a table (not consistent) |
| `mh` | Maglev table of 4093 (default) slots, hashing source IP, plus source port with `mh-port` (`ip_vs_mh.c`); `mh-fallback` re-hashes past unavailable dests (`ip_vs_mh_get_fallback`, `:245`) |
| `twos` | power of two choices: draw two dests weighted-randomly, keep the one with lower `overhead/weight` (`ip_vs_twos.c`) |

Weights in `mh` become "turns" per round after dividing by the GCD of all weights and shifting
large weights down (`ip_vs_mh_gcd_weight`, `ip_vs_mh_shift_weight`), so unlike Katran's V1 they are
proportional.

**What failed:** `ipvsadm -Ln` → `modprobe: FATAL: Module ip_vs not found` / `Can't initialize ipvs:
Protocol not available`. The running kernel config has `# CONFIG_IP_VS is not set` and there are no
modules for `6.1.158+`, so the planned rr/wrr/lc/mh distribution test and `ipvsadm -Lnc` table could
not run. §1's nftables NAT experiment shows the same two ideas (scheduler on the first packet,
conntrack table afterwards) with the kernel's other NAT engine.

## 5. L7 balancing in HAProxy, and why the algorithm decides your tail latency

HAProxy is an event-driven proxy: each thread runs `run_poll_loop` (`src/haproxy.c:3044`), which
waits in `epoll` (`_do_poll`, `src/ev_epoll.c:178`) and runs ready tasks (`process_runnable_tasks`,
`src/task.c:714`), the same model as nginx in [18-proxies-nginx-envoy-quic.md](18-proxies-nginx-envoy-quic.md).
In `mode http` it terminates the client connection and picks a server **per request**;
`assign_server` (`src/backend.c:645`) dispatches on the algorithm's lookup structure:

| `balance` | structure (source) | how it picks |
|---|---|---|
| `roundrobin` | weighted tree, `lb_fwrr.c` (`fwrr_get_next_server`) | next server in weighted rotation; weights can change at run time |
| `static-rr` | array, `lb_map.c` (`map_get_server_rr`) | same, precomputed map |
| `leastconn` | ebtree keyed by load, `lb_fwlc.c` | key = `(inflight + 1) * SRV_EWGHT_MAX / eweight`, inflight = `served + queueslength` (`fwlc_get_key`, `:286`); take the smallest |
| `first` | `lb_fas.c` | first server (by id) with a free `maxconn` slot: packs load onto few servers |
| `random(N)` | consistent-hash tree, `lb_chash.c` | `get_server_rnd` (`backend.c:572`): N draws of `statistical_prng()` into the chash ring; keep the one with fewer `served` requests per weight; default N = 2 |
| `hash`/`source`/`uri` + `hash-type consistent` | `lb_chash.c` | ring with `weight × 16` points per server (`BE_WEIGHT_SCALE 16`, `lb_chash.c:633`); optional `hash-balance-factor` skips servers above `factor% × average` load (`chash_server_is_eligible`, `:383`) — "consistent hashing with bounded loads" |

Note that `random` does not draw servers uniformly: it draws a random **point on the consistent-hash
ring**, so each server's chance is its arc share, which with 16 points per server is uneven (see
the ring-100 row in §2). That shows up below.

**Experiment setup.** Four namespaces each run an asyncio HTTP server with **4 worker slots**
(more concurrent requests queue inside the server, like a 4-thread app server) and a 5 ms service
time. HAProxy 2.6.12 (1 thread, `mode http`, `option httpchk`) runs in a front namespace with veth
links to them. `wrk -t1 -c16 -d10s --latency` is a **closed-loop** load: 16 connections, each sends
its next request as soon as the previous answer arrives. Per-backend shares come from request
counters read before and after. Two interleaved rounds; numbers agree within ~2%, I show round 2.

**Case A: one slow server** (s4 adds 50 ms to every request):

| algorithm | req/s | p50 | p90 | p99 | share s1 / s2 / s3 / s4 |
|---|---|---|---|---|---|
| roundrobin | 289 | 6.1 ms (r1: 56 ms) | 208 ms | 221 ms | 25 / 25 / 25 / 25 % |
| random(1) | 250 | 77.7 ms | 212 ms | 224 ms | 27.7 / 17.8 / 25.5 / 29.0 % |
| random(2) | 844 | 6.1 ms | 137 ms | 191 ms | 34.0 / 25.5 / 31.9 / 8.6 % |
| leastconn | 2162 | 5.7 ms | 33.6 ms | **56.0 ms** | 32.2 / 32.3 / 32.2 / **3.3** % |
| first (maxconn 4) | 2177 | 5.7 ms | 33.5 ms | 55.7 ms | 32.5 / 32.2 / 32.0 / 3.3 % |

```mermaid
xychart-beta
    title "p99 latency, one slow backend (ms)"
    x-axis ["roundrobin", "random(1)", "random(2)", "leastconn", "first"]
    y-axis "ms" 0 --> 240
    bar [221, 224, 191, 56, 56]
```

Why: s4 can serve at most 4 slots / 55 ms ≈ **72.7 req/s**. Multiply each row's throughput by s4's
share: roundrobin 289 × 0.25 = 72.3, random(1) 250 × 0.29 = 72.5, random(2) 844 × 0.086 = 72.6. All
three are **pinned at exactly s4's capacity**. Any algorithm that gives the slow server a share that
does not depend on its load lets requests pile up in its queue; in a closed loop, connections then
spend most of their time stuck there, and the whole system runs at s4's speed (the 200+ ms p90 is
queueing at s4, not service time). leastconn sees s4's in-flight count grow and stops sending to it,
so s4 gets 3.3% and the p99 is just s4's own 55 ms. `first` with `maxconn 4` behaves the same because
excess requests wait in HAProxy's queue and go to whichever server frees a slot first.

random(2) is in between for a reason visible in `get_server_rnd`: when both draws hit the same server
(`prev == curr`) there is no comparison, so s4 is chosen whenever both draws land on it, with
probability ≈ (s4's ring share)² ≈ 0.29² ≈ 8.4%. Measured: 8.6%. With only 4 servers that floor is
high; with 100 servers it would be ~0.01%. (The arithmetic is mine; the code path is in the source.)
random(1)'s shares were identical in all runs (27.7 / 17.8-17.9 / 25.4-25.5 / 29.0), which matches
s2 owning a small arc of the 64-point ring rather than random noise.

**Case B: all four servers jittery** (each request has a 10% chance of a 100 ms stall):

| algorithm | req/s (r1, r2) | p50 | p90 | p99 |
|---|---|---|---|---|
| roundrobin | 781, 766 | 12.2 ms | 86 ms | 120-124 ms |
| random(1) | 751, 701 | 12-16 ms | 87-91 ms | 123-128 ms |
| random(2) | 909, 839 | 9.5-9.7 ms | 88 ms | 112 ms |
| leastconn | 982, 1006 | **5.9-6.0 ms** | 90 ms | **106 ms** |

The stall itself (100 ms for 10% of requests) sets p90 for everyone. What the algorithm controls is
whether *other* requests queue behind a stalled one: leastconn routes around a server whose slots
are busy with stalls, so the median request never waits (p50 = the 5 ms service time + overhead),
and throughput is ~30% higher than round robin. That is the tail-latency story of load balancing in
one line: **load-aware choice avoids queueing behind the slow server; load-blind choice does not**,
and the cost of load awareness is only the information it needs (local in-flight counts here).

The usual caveat (inference, not measured): HAProxy's leastconn is exact because one process sees
all requests. Many independent balancers each using leastconn on stale or local counts can "herd"
onto the same idle server; that is where random(2) shines, because two random draws spread the
herd. Envoy's least-request balancer uses P2C for this reason (from memory of Envoy's docs; see
[18-proxies-nginx-envoy-quic.md](18-proxies-nginx-envoy-quic.md)).

## 6. Balls into bins: why two choices are exponentially better than one

Throw `n` balls into `n` bins. With **one** random choice per ball, the fullest bin has about
`ln n / ln ln n` balls (with high probability). If each ball looks at **two** random bins and goes
into the emptier one, the maximum drops to `ln ln n / ln 2 + O(1)` (Azar et al. 1994; Mitzenmacher
2001). `d` choices give `ln ln n / ln d`: going from 1 to 2 is an exponential improvement, from 2 to
3 only a constant factor.

**Experiment** (`bib.py`, pure Python, seed 1; 5 runs per n, 3 for n=10⁶):

| n | d=1 max load | d=2 | d=3 | ln n / ln ln n | ln ln n / ln 2 |
|---|---|---|---|---|---|
| 10³ | 5, 5, 6, 6, 6 | 3 ×5 | 2, 2, 2, 2, 3 | 3.57 | 2.79 |
| 10⁴ | 6, 6, 7, 7, 8 | 3 ×5 | 3 ×5 | 4.15 | 3.20 |
| 10⁵ | 7, 7, 8, 8, 9 | 3, 4, 4, 4, 4 | 3 ×5 | 4.71 | 3.53 |
| 10⁶ | 8, 9, 10 | 4, 4, 4 | 3, 3, 3 | 5.26 | 3.79 |

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#d62728, #1f77b4, #2ca02c"}}}}%%
xychart-beta
    title "Max bin load, n balls in n bins (median)"
    x-axis ["1e3", "1e4", "1e5", "1e6"]
    y-axis "max load" 0 --> 10
    line [6, 7, 8, 9]
    line [3, 3, 4, 4]
    line [2, 3, 3, 3]
```

(Lines: red d=1, blue d=2, green d=3.) d=1 grows by about one ball per decade of `n`; d=2 grows by
one ball over three decades. The `ln n / ln ln n` formula is only the leading term, so the measured
d=1 values sit above it; the shape is what matches. For a load balancer the "balls" are requests
and the "bins" are servers' queues: P2C keeps the worst queue short with two cheap samples instead
of global knowledge.

## 7. Health checks, slow start and ejection

A balancer must stop sending to dead servers. **Active health checks** probe each server on a
timer; **passive checks / outlier ejection** watch real traffic (errors, timeouts) and eject a
server that misbehaves. HAProxy does both (`observe layer7` + `on-error` for passive); Envoy calls
the passive part "outlier detection".

In HAProxy each server has a `health` counter (`set_server_check_status`, `src/check.c:453`). A
failed check decrements it; when it drops below `rise` it snaps to 0 and the server is DOWN. A
success increments it up to `rise + fall - 1`; reaching `rise` makes the server UP (`check.c:511-527`).
Defaults: `inter 2000` ms, `fall 3`, `rise 2` (`include/haproxy/defaults.h:294-297`).

```mermaid
stateDiagram-v2
    [*] --> UP: start healthy
    UP --> DOWN: fall bad checks in a row
    DOWN --> SLOWSTART: rise good checks
    SLOWSTART --> UP: weight ramps to full over slowstart seconds
    SLOWSTART --> DOWN: fall bad checks
```

**Slow start**: a server that just came back gets a weight that grows linearly from ~0 to full over
`slowstart` seconds (`server.c:2519-2531`: `w = (wdiv * (now - last_change) + slowstart) /
slowstart`). Without it, leastconn would send a freshly started server (empty, so "least loaded") a
burst of every new request before its caches and JIT are warm. Not measured here.

**Experiment: time to eject.** Roundrobin over 4 healthy backends, `wrk -c4` running, then at t=0
either `kill` s4's process (connections get an immediate RST: "refused") or `ip link set down` its
veth (packets vanish: "blackhole"); I polled `show stat` on the admin socket every 20 ms until s4
was `DOWN`. `timeout check 1s`.

| check settings | failure | time to DOWN | client errors seen by wrk |
|---|---|---|---|
| `inter 2s fall 3` (defaults) | refused | 4.52 s | 8 non-2xx, 8 timeouts |
| `inter 2s fall 3` | blackhole | 7.51 s | 0 non-2xx, 4 read errors; req/s halved |
| `inter 500 fall 3` | refused | 1.37 s | 4 non-2xx |
| `inter 500 fall 3` | blackhole | 2.91 s | 0 non-2xx, 2 read errors |
| `inter 200 fall 2` | refused | 0.40 s | 4 non-2xx |
| `inter 200 fall 2` | blackhole | 0.80 s | 0 non-2xx, 2 read errors |

Reading it: with refused connections, detection takes between `(fall-1) × inter` and `fall × inter`,
depending on where in the check period the failure happens (4.5 s for 3 × 2 s). A blackholed server
is worse: each probe must also wait for its timeout, so detection took 1.7-2.1× longer, and meanwhile
requests sent to it sit in `connect` until `timeout connect` (1 s), which is why throughput halves
rather than errors appearing. Faster checks cost probe traffic: `inter 200` on 1,000 proxies × 100
servers is 500,000 probes/s against the fleet (my arithmetic), which is why large systems lean on
passive outlier ejection and keep active checks slow.

## Things that make load balancers special

- **Two layers of state for one decision**: a stateless consistent hash so any LB machine agrees
  on new flows, and a per-machine connection table so existing flows survive backend changes.
- **Maglev's table**: O(1) lookup and near-perfect balance (max share 1.000-1.007 × fair for
  M=65537) in exchange for ~0.3-0.6% "unnecessary" moves per change; measured, and reproduced
  bit-for-bit against Katran's C++.
- **Direct server return**: encapsulate inbound, let the response bypass the LB; this is why one
  L4 host can front far more traffic than it could proxy.
- **XDP**: Katran's whole data path is one eBPF program returning `XDP_TX`, with per-CPU LRU maps
  so cores never share a lock.
- **Tail latency is an algorithm property**: with one 50 ms server, roundrobin's p99 was 221 ms and
  leastconn's 56 ms, and every load-blind algorithm ran at exactly the slow server's capacity.
- **Two random choices** cut the worst queue from `ln n/ln ln n` to `ln ln n` (9 → 4 at n=10⁶).

## Where to start reading

1. Eisenbud et al., *Maglev* (NSDI 2016), the consistent hashing section for the table algorithm.
2. `katran/lib/MaglevBase.cpp` and `MaglevHash.cpp` / `MaglevHashV2.cpp`: the whole algorithm in
   ~100 lines, and the V1 weight quirk.
3. `katran/lib/bpf/balancer.bpf.c`: `balancer_ingress` → `process_packet` →
   `connection_table_lookup` / `get_packet_dst`, then `pckt_encap.h` `encap_v4`.
4. `linux/net/netfilter/ipvs/ip_vs_core.c` `ip_vs_in_hook`, then `ip_vs_xmit.c` for NAT/DR/TUN, then
   `ip_vs_mh.c` and `ip_vs_twos.c`.
5. `haproxy/src/backend.c` `assign_server` and `get_server_rnd`, then `lb_fwlc.c` `fwlc_get_key`
   and `lb_chash.c` `chash_get_server_hash` / `chash_server_is_eligible`.
6. `haproxy/src/check.c` `set_server_check_status` for rise/fall.
7. Mitzenmacher, Richa & Sitaraman, *The Power of Two Random Choices: A Survey of Techniques and
   Results* (2001); Lamping & Veach, *Jump Consistent Hash* (2014) for its 5-line function.

---

[← 66. Gossip and SWIM](66-gossip-swim.md) · [Index](README.md) · [68. Time sync →](68-time-sync.md)
