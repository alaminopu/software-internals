# The internet's two directories: DNS and BGP

Source read: `NLnetLabs/unbound` at `2e6cab0` (2026-11-03, version 1.26.3 in `configure.ac`),
`CZ-NIC/bird` (from `gitlab.nic.cz/labs/bird`) at `4bee51c` (2026-10-27, `NEWS` top entry 2.20.0),
and the RFC texts 1034/1035 (DNS), 2308 (negative caching), 6891 (EDNS0), 4033–4035 (DNSSEC),
7766 (DNS over TCP), 7858 (DoT), 8484 (DoH), 4271 (BGP-4) and 6811 (RPKI origin validation)
from rfc-editor.org.
Experiments: the VM has IPv4 internet but no IPv6 (every IPv6 root server gave "network
unreachable"). DNS: **dig/delv 9.18.49** (Debian `bind9-dnsutils`), **unbound 1.17.1** from
Debian apt running as my own process on `127.0.0.1:5399`, **tcpdump 4.99.3**, and two small
Python 3.11 scripts (a DNS wire parser and a transport timer). BGP: **BIRD 2.0.12** from Debian apt
(`bird2`) in 4 network namespaces joined by veth pairs, plus RIPEstat's public API for real routes.
The apt binaries are older than the source I read: unbound 1.17.1 against 1.26.3, and BIRD 2.0.12
against 2.20.0. The functions I quote exist in both, but line numbers are from the newer source.
The VM is a VM in Google Cloud (`ipinfo.io` says AS396982, The Dalles, Oregon). Its network
stack ends outgoing TCP handshakes locally (a SYN-ACK from `ns1.google.com` came back in 0.3 ms), so
TCP connect times below are not real round trips. I say where that matters.

## What it is

The internet has two directories, and almost every connection uses both.

- **DNS** maps **names to addresses**: `www.ietf.org` → `104.16.44.99`. It is a distributed
  database. Nobody holds the whole thing. The root knows who runs `.org`, `.org` knows who runs
  `ietf.org`, and `ietf.org`'s servers know the answer. A **recursive resolver** (your ISP's,
  `8.8.8.8`, or a local unbound) walks that chain for you and caches what it learns.
- **BGP** maps **addresses to paths**: "to reach `104.16.0.0/13`, send packets to this
  neighbor, and the networks on the way are AS 13335 ← AS 3356 ← ...". Every network that
  runs its own routing policy is an **autonomous system (AS)**. Their border routers hold
  long-lived TCP sessions with neighbor ASes and tell each other which address blocks they can
  reach. Nobody holds a map. Each router only knows what its neighbors told it.

Analogy: DNS is the phone book (name → number). BGP is the postal network's routing knowledge:
each sorting office only knows "letters for that region go out through that door", and it
learned that from the offices next door.

Both were designed in the 1980s for a trusting network, and both later added cryptographic
signatures: **DNSSEC** signs DNS data, and **RPKI** signs "who may originate which prefix".
Neither one is fully deployed.

```mermaid
flowchart TD
    app["Application<br/>wants https://www.ietf.org"] --> stub["Stub resolver in libc<br/>reads /etc/resolv.conf"]
    stub -- "UDP 53, or DoT 853, or DoH 443" --> rec["Recursive resolver<br/>unbound, 8.8.8.8, 1.1.1.1<br/>cache plus DNSSEC validator"]
    rec -- "1 . NS? or org?" --> root[("13 root letters<br/>anycast, many sites each")]
    rec -- "2 ietf.org?" --> tld[(".org TLD servers")]
    rec -- "3 www.ietf.org A?" --> auth[("ietf.org authoritative<br/>Cloudflare")]
    rec -- "answer 104.16.44.99" --> stub
    app -- "TCP or QUIC to 104.16.44.99" --> fib["Kernel FIB on every router<br/>longest-prefix match"]
    bgp["BGP speakers in each AS<br/>TCP 179 sessions with neighbors"] -- "best path per prefix" --> fib
```

TCP itself is covered in [41-tcp.md](41-tcp.md), the TLS handshake under DoT and DoH in
[40-tls13.md](40-tls13.md), and QUIC (the transport of HTTP/3, also used for DNS over QUIC) in
[18-proxies-nginx-envoy-quic.md](18-proxies-nginx-envoy-quic.md).

## 1. The DNS message: a 12-byte header, four sections, and compressed names

**The idea.** A query and a response use the same format (RFC 1035 §4.1). A 12-byte header
holds a 16-bit ID, a flags word, and four counts. Then come four sections: **question**,
**answer**, **authority** (who is responsible: NS records for a referral, or the SOA record for a
negative answer) and **additional** (useful extras, such as the addresses of the NS names:
"glue"). Each resource record (RR) is: owner name, type, class, TTL (32-bit), RDLENGTH, RDATA.

The flag bits that matter:

| bit | name | meaning |
|---|---|---|
| QR | query/response | 0 = query, 1 = response |
| AA | authoritative answer | set by the zone's own server, not by caches or referrals |
| TC | truncated | the answer did not fit in this UDP datagram, retry over TCP |
| RD | recursion desired | the client asks the server to do the full walk |
| RA | recursion available | the server is willing to do that |
| AD | authentic data | the resolver validated this with DNSSEC |
| CD | checking disabled | the client says "don't validate, give me the raw data" |
| RCODE | 4 bits | 0 NOERROR, 2 SERVFAIL, 3 NXDOMAIN, ... |

**Names** are sequences of length-prefixed labels ending in a zero byte:
`04 69 65 74 66 03 6f 72 67 00` is `ietf.org.`. To save space, a name can end with a
**compression pointer**: two bytes whose top two bits are `11`, and whose other 14 bits are an
offset from the start of the message where the rest of the name continues (RFC 1035 §4.1.4).

Evidence from the source: unbound treats a label-length byte with the top bits set as a pointer,
`#define LABEL_IS_PTR(x) ( ((x)&0xc0) == 0xc0 )` (`util/data/msgparse.h:233`). Every loop that
follows pointers counts them and gives up after `MAX_COMPRESS_PTRS 256`
(`util/data/dname.h:51`, used e.g. at `util/data/dname.c:165`). Without that limit, a
malicious packet with a pointer that points to itself would make the parser loop forever.

**Experiment: hand-decode one query and response.** I wrote a 90-line Python parser
(`build_query`, `read_name` that follows pointers and logs each one, and `parse`). I sent
`ietf.org NS` with RD=0 straight to Cloudflare's authoritative server `172.64.32.122`:

```
query (26 bytes):
0000  88 86 00 00 00 01 00 00 00 00 00 00 04 69 65 74   .............iet
0016  66 03 6f 72 67 00 00 02 00 01                     f.org.....

response (80 bytes):
0000  88 86 84 00 00 01 00 02 00 00 00 00 04 69 65 74   .............iet
0016  66 03 6f 72 67 00 00 02 00 01 c0 0c 00 02 00 01   f.org...........
0032  00 01 51 80 00 18 04 6a 69 6c 6c 02 6e 73 0a 63   ..Q....jill.ns.c
0048  6c 6f 75 64 66 6c 61 72 65 03 63 6f 6d 00 c0 0c   loudflare.com...
0064  00 02 00 01 00 01 51 80 00 06 03 6b 65 6e c0 2b   ......Q....ken.+

header: id=0x8886 flags=0x8400 opcode=0 rcode=0 QR AA  QD=1 AN=2 NS=0 AR=0
question @12: ietf.org. type=NS class=1
answer RR @26: ietf.org. type=NS ttl=86400 rdlen=24 -> jill.ns.cloudflare.com.
     pointer at 26 (bytes c0 0c) -> offset 12
answer RR @62: ietf.org. type=NS ttl=86400 rdlen=6 -> ken.ns.cloudflare.com.
     pointer at 62 (bytes c0 0c) -> offset 12
     pointer at 78 (bytes c0 2b) -> offset 43
```

Reading it byte by byte:

- `88 86` is the ID, copied from the query. The client matches responses to queries by ID
  (and by source port, which is also random).
- Flags `00 00` in the query (RD=0, because I asked an authoritative server). Flags `84 00` in
  the response: `1000 0100 0000 0000` = QR=1 and AA=1, RCODE 0.
- Counts: 1 question, 2 answers.
- Each answer's owner name is just `c0 0c`: "the name at offset 12", which is the question's
  `ietf.org.`. That turns 10 bytes into 2.
- `00 01 51 80` is TTL 86,400 s. `00 18` is RDLENGTH 24, the full `jill.ns.cloudflare.com.`.
- The second NS RDATA is only 6 bytes: `03 6b 65 6e` ("ken") and then `c0 2b`, pointer to
  offset 43, where `02 6e 73 0a 63 6c 6f 75 64 ...` (`ns.cloudflare.com.`) sits inside the
  first answer's RDATA. Pointers can point into earlier RDATA, not only into the question.

Without compression the response would be 113 bytes instead of 80 (10 → 2 bytes for each owner
name, 23 → 6 for the second RDATA). This matters most for referrals with many NS and glue records.

A side note from the same response: the child zone says TTL 86,400 s for its NS set, but the
parent `.org` servers hand out the same delegation with TTL 3,600 s (next section). The parent
and child copies of NS records are separate data and do not have to match.

## 2. The hierarchy, and how a resolver walks it

**The idea.** The namespace is a tree. The root zone delegates `org.` to some name servers.
`org.` delegates `ietf.org.` to others. A **delegation** is a set of NS records in the parent,
returned as a **referral**: a response with no answer, AA=0, the child's NS records in the
authority section, and their addresses in the additional section. Those addresses are **glue**.
Glue is required when the NS name is inside the zone being delegated (to find the address of
`b0.org.afilias-nst.org` you would have to ask `.org`, which is the thing you are trying to
reach).

A **recursive** resolver accepts a query with RD=1 and returns the final answer. It gets there by
sending **iterative** queries (RD=0) to authoritative servers, starting at the root, and following
referrals down. Stub resolvers (libc) only talk to recursive resolvers.

**Root servers and anycast.** There are 13 root server *names* (`a`–`m.root-servers.net`), a
limit from the old 512-byte UDP response size. Each name is an IP address announced over BGP
from many places at once (**anycast**). Your packets go to whichever instance BGP considers
closest. `hostname.bind`/`id.server` CHAOS-class TXT queries return the instance's own name.

**Experiment: `dig -4 +trace +nodnssec www.ietf.org`.** The VM's recursive resolver is
`8.8.8.8`, which dig uses only for the initial root NS list. After that, dig itself walks:

```
.   87203 IN NS  e.root-servers.net. ... (13 names)
;; Received 239 bytes from 8.8.8.8#53(8.8.8.8) in 0 ms
org. 172800 IN NS a0.org.afilias-nst.info. ... (6 names)
;; Received 443 bytes from 199.7.91.13#53(d.root-servers.net) in 8 ms
ietf.org. 3600 IN NS jill.ns.cloudflare.com.
ietf.org. 3600 IN NS ken.ns.cloudflare.com.
;; Received 95 bytes from 199.19.57.1#53(d0.org.afilias-nst.org) in 92 ms
www.ietf.org. 300 IN A 104.16.44.99
www.ietf.org. 300 IN A 104.16.45.99
;; Received 73 bytes from 172.64.33.127#53(ken.ns.cloudflare.com) in 8 ms
```

Annotated:

1. Root (d-root, 8 ms): referral to `org.`, TTL 172,800 s (2 days).
2. `.org` (d0, 92 ms, the slowest hop): referral to `ietf.org.`, TTL 3,600 s.
3. Cloudflare (8 ms): the answer, TTL 300 s.

The root's referral, asked directly with `+norec`, shows the glue and the missing AA bit:

```
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 6, ADDITIONAL: 13
;; AUTHORITY SECTION:
org.            172800 IN NS b0.org.afilias-nst.org.  ...
;; ADDITIONAL SECTION:
b0.org.afilias-nst.org. 172800 IN A    199.19.54.1
b0.org.afilias-nst.org. 172800 IN AAAA 2001:500:c::1   ... (12 glue records + OPT)
```

**Experiment: root anycast from Oregon.** `dig CH TXT hostname.bind @X.root-servers.net`:

| root | instance that answered | RTT (`. SOA`, ms) |
|---|---|---|
| a | `nnn1-ussea-4b` (Seattle) | 8 |
| b | `b2-iad` (Washington, D.C. area) | 56 |
| d | `sewa2.droot.maxgigapop.net` | 8 |
| e | `c01.SEA.eroot` | 8 |
| f | `SEA.cf.f.root-servers.org` | 12 |
| k | `ns1.ca-van.k.ripe.net` (Vancouver) | 8 |
| l | `us-lax-aa` (and `us-anc-aa` for `id.server`, a second query hit another instance) | 44 |
| m | `M-SJC-1` (San Jose) | 24 |
| g | (no hostname.bind) | 68 |

Same IP addresses as everywhere in the world, but most answered from Seattle or Vancouver, 8 ms
away. b and g were 56–68 ms away (my guess: they have fewer sites, I did not check their site lists). A resolver measures this and
prefers the fast ones (unbound keeps per-server RTT in its **infra cache**,
`services/cache/infra.c`).

**Evidence from the source: unbound's iterator is a state machine.** A query's iterator state
moves through `enum iter_state` (`iterator/iterator.h:206`): `INIT_REQUEST_STATE`,
`INIT_REQUEST_2_STATE`, `INIT_REQUEST_3_STATE`, `QUERYTARGETS_STATE`, `QUERY_RESP_STATE`,
`PRIME_RESP_STATE`, `COLLECT_CLASS_STATE`, `DSNS_FIND_STATE`, `FINISHED_STATE`. The driver is a
plain loop, `iter_handle` (`iterator/iterator.c:4353`):
`while(cont) { switch(iq->state) { case INIT_REQUEST_STATE: cont = processInitRequest(...); ...`.
A handler returns 0 when it has sent a packet and must wait. The answer event later re-enters
the loop in `QUERY_RESP_STATE`.

- `processInitRequest` (`:1397`) first tries the cache (`dns_cache_lookup`, `:1522`). On a miss
  it looks for the **closest cached delegation**: `dns_cache_find_delegation` (`:1664`) is called
  with the query name, then with one label removed, and so on. If even the root is unknown, it
  starts **root priming** (`prime_root`, `:1714`): a `. NS` query to an address from the
  root-hints file.
- `processQueryTargets` (`:2466`) picks a server with `iter_server_selection` (`:2941`), which
  uses the RTT and lameness data from the infra cache, and sends the query.
- `processQueryResponse` (`:3165`) classifies the reply (`response_type_from_server`, `:3189`)
  as ANSWER, REFERRAL, CNAME, LAME and so on. On REFERRAL (`:3456`) it caches the referral,
  builds the new delegation point with `iq->dp = delegpt_from_message(iq->response, ...)`, and
  goes back to `QUERYTARGETS_STATE`. On CNAME it restarts the whole walk for the new name.

```mermaid
stateDiagram-v2
    [*] --> INIT_REQUEST
    INIT_REQUEST --> FINISHED: cache hit
    INIT_REQUEST --> PRIME: no delegation cached
    PRIME --> INIT_REQUEST_2: root NS learned
    INIT_REQUEST --> INIT_REQUEST_2: closest cached delegation found
    INIT_REQUEST_2 --> INIT_REQUEST_3
    INIT_REQUEST_3 --> QUERYTARGETS
    QUERYTARGETS --> QUERY_RESP: send to fastest server, wait
    QUERY_RESP --> QUERYTARGETS: REFERRAL descend, or LAME retry
    QUERY_RESP --> INIT_REQUEST: CNAME, restart with new name
    QUERY_RESP --> FINISHED: ANSWER or NXDOMAIN
    FINISHED --> VALIDATOR: hand to validator module
    VALIDATOR --> [*]
```

**Experiment: one cold lookup in unbound's log.** I started a fresh unbound with
`verbosity: 4` and asked for `www.wikipedia.org`. Answer: CNAME `dyna.wikimedia.org.` → A
`198.35.26.224`, **528 ms** from a cold start. The log shows the state names from the enum, and
12 upstream queries in this order:

```
. NS                       <- root priming
org. A                     <- QNAME minimisation: only one more label than the known zone
net. A, root-servers.net. A, m.root-servers.net. A   <- a side query: resolve an NS name
wikipedia.org. A
www.wikipedia.org. A       <- response was CNAME
wikimedia.org. A, dyna.wikimedia.org. A
. DNSKEY, _ta-4f66-9728. A, org. DNSKEY   <- the validator starts fetching keys
```

Two things are visible here that `dig +trace` hides:

- **QNAME minimisation** (RFC 9156). unbound asks the root about `org.`, not
  `www.wikipedia.org.`, so the root never sees the full name. It is on by default
  (`cfg->qname_minimisation = 1;`, `util/config_file.c:365`). After each minimised query the
  log says `query response was REFERRAL`, which is `processQueryResponse` taking the referral branch.
- `_ta-4f66-9728.` is a **trust anchor signal** (RFC 8145): `0x4f66` = 20326 and `0x9728` =
  38696, the key tags of the two root KSKs unbound trusts. Root operators count these queries to
  see how many resolvers are ready for a key rollover.

```mermaid
sequenceDiagram
    participant S as stub (dig)
    participant U as unbound 127.0.0.1:5399
    participant R as root (anycast)
    participant O as .org servers
    participant W as wikipedia.org servers
    S->>U: www.wikipedia.org A? RD=1
    U->>R: . NS? (priming)
    R-->>U: 13 root NS plus addresses
    U->>R: org. A? (minimised)
    R-->>U: REFERRAL to org. with glue
    U->>O: wikipedia.org. A?
    O-->>U: REFERRAL to wikipedia.org.
    U->>W: www.wikipedia.org. A?
    W-->>U: CNAME dyna.wikimedia.org.
    Note over U: restart at INIT_REQUEST for the CNAME target
    U->>O: wikimedia.org. A?
    O-->>U: REFERRAL
    U->>W: dyna.wikimedia.org. A?
    W-->>U: A 198.35.26.224
    U-->>S: CNAME plus A, 528 ms total, then cached
```

## 3. Caching: TTLs that count down, and caching "no"

**The idea.** Every RR carries a TTL, which is how long any cache may keep it. A resolver stores
each record with an absolute expiry time and, when it answers from cache, sends the *remaining*
TTL. So downstream caches never keep data longer than the owner allowed.

**Negative caching** (RFC 2308): "this name does not exist" (NXDOMAIN) and "this name exists
but has no record of this type" (NODATA) are cached too. The response carries the zone's SOA
record in the authority section, and the negative TTL is the smaller of the SOA record's own TTL
and its MINIMUM field (RFC 2308 §5: "taken from the minimum of the SOA.MINIMUM field and SOA's
TTL").

Evidence from the source:

- unbound converts TTLs to absolute times when it stores a reply: `reply_info_set_ttls`
  (`util/data/msgreply.c:630`) does `rep->ttl += timenow;` and `data->rr_ttl[j] += timenow;`.
- The negative TTL rule is in `rdata_copy`: for an SOA in the authority section,
  `if(ttl > soa_find_minttl(rr)) ttl = soa_find_minttl(rr);` (`msgreply.c:262`), and
  `soa_find_minttl` reads "the last 32bit value in the rdata of the record" (`:234`). Then
  `cache-max-negative-ttl` caps it (`MAX_NEG_TTL`, `:273`).
- The cache has two layers (`services/cache/dns.c`): an **RRset cache** (each record set once,
  shared) and a **message cache** (a whole reply as a list of pointers into the RRset cache).
  `dns_cache_store` (`:1127`) fills both, `dns_cache_lookup` (`:959`) reads them.

**Experiment: cold vs cached through a local unbound.** Fresh unbound (empty cache), each name
asked 3 times with dig. The cached answers took 0–4 ms (dig only reports whole milliseconds):

| name | cold (ms) | 2nd (ms) | 3rd (ms) |
|---|---|---|---|
| www.ietf.org (first query, includes root priming and root DNSKEY) | 300 | 0 | 0 |
| www.isc.org | 228 | 0 | 0 |
| en.wikipedia.org | 140 | 0 | 0 |
| www.bbc.co.uk | 640 | 0 | 0 |
| github.com | 120 | 4 | 0 |
| www.nic.cz | 336 | 0 | 0 |
| example.com | 56 | 0 | 0 |
| www.rust-lang.org | 312 | 0 | 0 |

```mermaid
xychart-beta
    title "unbound lookup time in ms: cold cache (bars) vs 2nd query from cache (line)"
    x-axis ["ietf", "isc", "wikipedia", "bbc.co.uk", "github", "nic.cz", "example", "rust-lang"]
    y-axis "milliseconds" 0 --> 700
    bar [300, 228, 140, 640, 120, 336, 56, 312]
    line [0, 0, 0, 0, 4, 0, 0, 0]
```

Cold times depend on how many zones are new to the cache. `example.com` came after 6 other
lookups had already cached the root and several TLDs, so it needed only 2 round trips.
`www.bbc.co.uk` needed a new TLD (`uk.`), a second level (`co.uk.`), and a CNAME chain.
`unbound-control stats_noreset` after these runs: `total.num.queries=31`,
`total.num.cachehits=22`, `total.num.cachemiss=9`.

**The TTL counting down**, querying every 3 s:

```
21:48:26.392  www.ietf.org. 290 IN A 104.16.44.99
21:48:29.425  www.ietf.org. 287 IN A 104.16.44.99
21:48:32.453  www.ietf.org. 284 IN A 104.16.45.99
21:48:35.482  www.ietf.org. 281 IN A 104.16.45.99
```

The authoritative TTL was 300. Each answer is `stored expiry − now`. The order of the two A
records also changes between answers, because unbound shuffles the RRset (`rrset-roundrobin`).

**Negative caching, and a surprise.** I asked for `nosuchname-mmd42.ietf.org` three times:

```
status: NOERROR      ietf.org. 1800 IN SOA jill.ns.cloudflare.com. dns.cloudflare.com. 2419203557 10000 2400 604800 1800   12 ms
status: NOERROR      ietf.org. 1797 IN SOA ...   0 ms
status: NOERROR      ietf.org. 1794 IN SOA ...   0 ms
```

The negative answer is cached (0 ms, TTL counting down from 1800 = min(SOA TTL 1800, MINIMUM
1800)). But the status is **NOERROR**, not NXDOMAIN. Asking Cloudflare's server directly with
`+dnssec` explains why:

```
nosuchname-mmd42.ietf.org. 1800 IN NSEC \000.nosuchname-mmd42.ietf.org. RRSIG NSEC TYPE128
```

Cloudflare signs answers on the fly (its documented design, not something I measured) and uses "compact denial of existence": it pretends the name
exists with no data (NODATA) and synthesizes an NSEC record that lists only `RRSIG NSEC TYPE128`
(TYPE128 is the NXNAME marker type). This avoids a second signature, but it means clients
see NOERROR for names that don't exist. Two classically signed zones give real NXDOMAIN:
`isc.org` (SOA TTL 3600, MINIMUM 3600 → negative TTL 3600) and `nic.cz` (SOA TTL 1800, MINIMUM
7200 → negative TTL 1800: the smaller value wins, as RFC 2308 and `msgreply.c:262` say).

## 4. Big answers: EDNS0, the TC bit, TCP fallback, and encrypted DNS

**The idea.** Original DNS over UDP was limited to 512 bytes (RFC 1035 §2.3.4: "UDP messages
512 octets or less"). If an answer did not fit, the server set **TC=1** and the client retried
over TCP, where each message is prefixed with a 2-byte length (RFC 1035 §4.2.2). **EDNS0**
(RFC 6891) added an OPT pseudo-record in the additional section. Its CLASS field carries the
sender's UDP payload size, and its TTL field carries extra flags, including **DO** ("DNSSEC
OK, send me signatures"). Since "DNS Flag Day 2020" the common size is 1232 bytes, which fits
in one IPv6 packet on a 1280-byte MTU without fragmentation. Fragmented UDP was an attack
surface (fragment injection) and often got dropped by middleboxes. RFC 7766 made TCP support
mandatory ("implementations MUST support both UDP and TCP transport").

Evidence from the source:

- `cfg->edns_buffer_size = 1232; /* from DNS flagday recommendation */`
  (`util/config_file.c:176`).
- unbound tracks each upstream query in a small state machine: `serviced_query_UDP_EDNS`,
  `_UDP`, `_TCP_EDNS`, `_TCP`, `_UDP_EDNS_fallback`, `_TCP_EDNS_fallback`, `_UDP_EDNS_FRAG`
  (`services/outside_network.h:526`). In `serviced_udp_callback`
  (`services/outside_network.c:3396`): a FORMERR or NOTIMPL reply to an EDNS query means "this
  server doesn't understand EDNS", so it retries without (`:3458`–`:3469`) and remembers that per
  server in the infra cache. A TC reply means: "fallback to TCP ... this discards partial UDP
  contents" (`:3525`–`:3535`).

**Experiment: TC and TCP retry.** Google's `ns1.google.com` for `google.com TXT` without EDNS
(512-byte limit):

```
dig +norec +noedns +ignore TXT google.com @ns1.google.com
;; flags: qr aa tc; QUERY: 1, ANSWER: 8, AUTHORITY: 0, ADDITIONAL: 0
;; MSG SIZE  rcvd: 502
dig +norec +noedns TXT google.com @ns1.google.com      (without +ignore, dig follows TC)
;; Truncated, retrying in TCP mode.
;; flags: qr aa; QUERY: 1, ANSWER: 17
;; SERVER: 216.239.32.10#53(ns1.google.com) (TCP)
;; MSG SIZE  rcvd: 1176
```

Google returned a partial answer (8 of 17 TXT records) with TC set. Other servers return an
empty answer with TC. `.org`'s `a2` server did that for `DNSKEY org` with DO set and a 512-byte
buffer: `flags: qr aa tc; ANSWER: 0`, 32 bytes. With `+bufsize=4096` the full answer was 1319
bytes. That is more than the 1232 bytes the server is willing to send over UDP, so dig still had
to retry over TCP (`SERVER: 199.249.112.1#53 ... (TCP)`).

tcpdump of the Google case:

```
.462247 Out 169.254.0.21.47799 > 216.239.32.10.53: 36070 TXT? google.com. (28)
.479771 In  216.239.32.10.53 > ...: 36070*-| 6/0/0 TXT ... (464)           <- "|" = TC bit
.479963 Out ... > 216.239.32.10.53: Flags [S]
.480246 In  ... Flags [S.]                                                  <- 0.3 ms: VM's local TCP proxy
.480401 Out ... Flags [P.], length 30 37788 TXT? google.com. (28)           <- 28 + 2-byte length
.514770 In  ... Flags [P.], length 1178 37788*- 17/0/0 TXT ... (1176)      <- 1176 + 2-byte length
.515047 Out ... Flags [F.]
```

UDP: 17.5 ms. The TCP retry added another 34.8 ms. The 2-byte length prefix is visible as
`length 30` for a 28-byte DNS message.

**Encrypted transports.** Plain DNS is readable and spoofable by anyone on the path.
**DoT** (RFC 7858) is the same 2-byte-length-prefixed TCP framing inside TLS on port 853.
**DoH** (RFC 8484) sends the binary DNS message as an HTTP request body
(`content-type: application/dns-message`) to an HTTPS URL on port 443. It looks like any other
web traffic, and it can share a connection with other requests via HTTP/2 or HTTP/3. The TLS
handshake is covered in [40-tls13.md](40-tls13.md).

**Experiment: one `example.com A` query to `1.1.1.1` over each transport.** My script opens a
fresh connection for each query (7 runs each, median, two separate runs):

| transport | median total (run 1 / run 2) | breakdown |
|---|---|---|
| UDP/53 | 8.3 / 7.9 ms | one datagram each way |
| TCP/53 | 15.3 / 16.7 ms | connect 0.3 ms (local proxy), then query 15 ms |
| DoT/853 | 83.8 / 87.9 ms | TLS handshake 34–38 ms, then query 50 ms |
| DoH/443 (new connection) | 61.5 / 57.5 ms | connect+TLS 48–52 ms, query 10–11 ms |
| DoH, 2nd query on the same connection | 9.5 / 10.6 ms | |

```mermaid
xychart-beta
    title "example.com A at 1.1.1.1, median ms (new connection except the last bar)"
    x-axis ["UDP", "TCP", "DoT", "DoH new conn", "DoH reused conn"]
    y-axis "milliseconds" 0 --> 100
    bar [8.3, 15.3, 83.8, 61.5, 9.5]
```

What this shows: **encryption costs the handshake, not the query.** On a reused DoH
connection a query costs about the same as UDP (9.5–10.6 ms against 8 ms). Resolvers and
browsers keep DoT/DoH connections open for that reason. Caveats: the VM's local TCP proxy hides
the real TCP handshake RTT, so the "connect" parts are not real round trips. The 50 ms DoT query
step after the TLS handshake is longer than I expected, and I did not find out why. I report it
as measured.

## 5. DNSSEC: a chain of signatures from the root key down

**The idea** (RFC 4033–4035). Each signed zone publishes its public keys as **DNSKEY** records
and signs every RRset with an **RRSIG** record. Usually there are two kinds of keys: a **KSK**
(key signing key, flags 257) that signs only the DNSKEY set, and a **ZSK** (zone signing key,
flags 256) that signs everything else. The parent zone publishes a **DS** record, a hash of the
child's KSK, and signs that DS with the parent's own ZSK. So trust flows:
root KSK (hard-coded trust anchor) → root DNSKEY set → root ZSK signs `org. DS` → `org.` KSK
matches that DS → `org.` DNSKEY set → `org.` ZSK signs `isc.org. DS` → ... → `isc.org.` ZSK signs
the A record. **Proof of non-existence**: **NSEC** records chain the names of a zone in sorted
order ("next name after `isc.org.` is `_acme-challenge.isc.org.`"), so a signed NSEC that covers
the gap proves that a name doesn't exist. **NSEC3** does the same over hashed names, so the zone
cannot be listed by walking it.

Evidence from the source (validator module):

- States: `VAL_INIT_STATE`, `VAL_FINDKEY_STATE`, `VAL_VALIDATE_STATE`, `VAL_FINISHED_STATE`
  (`validator/validator.h:134`). `processFindKey` (`validator/validator.c:2128`) "calculates the
  next name to query and either issues a DS or a DNSKEY query", walking down from the trust
  anchor one label at a time.
- The DS check: `ds_create_dnskey_digest` (`validator/val_sigcrypt.c:296`) builds
  `digest = digest_algorithm( DNSKEY owner name | DNSKEY RDATA)` (the comment in the code), with
  the owner name lowercased, and `ds_digest_match_dnskey` (`:323`) compares it to the DS.
- NSEC3 proof of NXDOMAIN: `nsec3_do_prove_nameerror` (`validator/val_nsec3.c:1193`) first
  proves the **closest encloser** (the longest existing ancestor), then that the next-closer name
  and the wildcard are both covered by hash gaps.

**Experiment: walk the chain for `www.isc.org` with `delv +vtrace`.** The trust anchor is
Debian's `/usr/share/dns/root.key` (two root KSK DS records: key tags 20326 and 38696). Trimmed
output, in the order things completed:

```
;; validating ./DNSKEY: verify rdataset (keyid=38696): success
;; validating ./DNSKEY: marking as secure (DS)
;; validating org/DS: verify rdataset (keyid=8763): success
;; validating org/DNSKEY: verify rdataset (keyid=26974): success
;; validating isc.org/DS: verify rdataset (keyid=25488): success
;; validating isc.org/DNSKEY: verify rdataset (keyid=7250): success
;; validating www.isc.org/A: verify rdataset (keyid=27566): success
; fully validated
www.isc.org.  225 IN A 151.101.3.42  (and 3 more)
www.isc.org.  225 IN RRSIG A 13 3 300 20261112071422 20261029064926 27566 isc.org. qBJSUx...
```

And the keys themselves (`dig DNSKEY` with `+multi` to print key tags, `dig DS`):

| zone | DNSKEYs (flags, algorithm, key tag) | DS in parent | DNSKEY set signed by |
|---|---|---|---|
| `.` | KSK 257 RSASHA256 **20326**, KSK 257 **38696**, ZSK 256 **8763** | trust anchor (root.key) | 38696 |
| `org.` | KSK **26974**, KSK 725, ZSK **25488**, ZSK 11859, ZSK 24060 (all RSASHA256) | `26974 8 2 4FEDE294...` | 26974 |
| `isc.org.` | KSK **7250**, ZSK **27566** (ECDSAP256SHA256, alg 13) | `7250 13 2 A30B3F78...` | 7250 |

```mermaid
flowchart TD
    subgraph R["root zone, RSASHA256"]
        direction LR
        ta["trust anchor root.key<br/>DS 20326, DS 38696"] --> rk["DNSKEY set<br/>signed by KSK 38696"] --> rz["ZSK 8763 signs<br/>the DS for org."]
    end
    subgraph O["org., RSASHA256"]
        direction LR
        od["DS 26974 from root"] --> ok["KSK 26974 matches DS<br/>signs DNSKEY set"] --> oz["ZSK 25488 signs<br/>the DS for isc.org."]
    end
    subgraph I["isc.org., ECDSA P-256"]
        direction LR
        idd["DS 7250 from org."] --> ik["KSK 7250 matches DS<br/>signs DNSKEY set"] --> iz["ZSK 27566 signs<br/>www.isc.org. A"]
    end
    R -- "hash of child KSK, signed by parent ZSK" --> O
    O -- "same step one level down" --> I
    I --> ans["A 151.101.3.42 and 3 more<br/>unbound sets AD=1"]
```

Notes on the table: the root currently has **two KSKs**. 20326 has been the root KSK since 2018,
and 38696 is the new KSK of the 2024–2026 rollover. Today's DNSKEY set is signed by 38696
(delv: "keyid=38696: success"). `.org` has two KSKs and three ZSKs, which looks like a key
rollover in progress (inferred from the key count, I did not check `.org`'s schedule).
`isc.org` uses ECDSA P-256 (algorithm 13). Its RRSIGs are 64 bytes instead of 256 bytes for
RSA-2048, which is why ECDSA zones rarely hit the 1232-byte limit.

Through my unbound, `dig +dnssec www.isc.org` returned `flags: qr rd ra ad`. The `ad` bit
means unbound validated it. Negative proofs from section 3: `isc.org` returned **NSEC**
(`netserv.isc.org. NSEC ns-ext.isc.org.`, so no name sorts between them) and `nic.cz` returned
**NSEC3** with 3 hashed records (closest encloser, next closer, wildcard), with parameters
`1 0 0 -`: SHA-1, no opt-out, 0 extra iterations, no salt (the current best practice, RFC 9276).

**Experiment: a deliberately broken zone.** `www.dnssec-failed.org` (Comcast's test zone with
a mismatched DS) → `status: SERVFAIL` through unbound, and unbound logged:
`validation failure <www.dnssec-failed.org. A IN>: no keys have a DS with algorithm
ECDSAP256SHA256 from 68.87.76.228 for key dnssec-failed.org. while building chain of trust`.
With `+cd` (checking disabled) the same resolver returned the two A records. A validating
resolver refuses to return data it cannot prove, even if that data is probably harmless.

## 6. BGP: sessions over TCP 179, and four message types

**The idea** (RFC 4271). Two BGP routers ("speakers") open a TCP connection to port 179 and
keep it open for weeks. Over it they exchange:

| type | message | what it does |
|---|---|---|
| 1 | OPEN | version 4, my AS, hold time, router ID, capabilities (4-byte AS, address families, ...) |
| 2 | UPDATE | withdrawn prefixes, then path attributes, then the prefixes (NLRI) those attributes apply to |
| 3 | NOTIFICATION | fatal error, with code and subcode, then close |
| 4 | KEEPALIVE | "I'm alive": just the 19-byte header |

Every message starts with a 16-byte marker of all `ff`, a 2-byte length (19–4096), and a type
byte. The session is a state machine: Idle → Connect/Active → OpenSent → OpenConfirm →
Established. If no message arrives within the **hold time**, the session is declared dead and
every route learned from it is withdrawn. RFC 4271 §10 suggests 90 s hold time and keepalives
every 1/3 of that.

**eBGP vs iBGP.** eBGP runs between different ASes, usually over a direct link: each router
**prepends its own AS** to AS_PATH when it sends, and sets NEXT_HOP to itself. iBGP runs inside
one AS: AS_PATH and NEXT_HOP are passed on unchanged, LOCAL_PREF is carried, and by default an
iBGP-learned route is not passed to another iBGP peer (so a full mesh or route reflectors are
needed).

Evidence from the source (BIRD):

- Session states `BS_IDLE 0` ... `BS_ESTABLISHED 5`, `BS_CLOSE 6` (`proto/bgp/bgp.h:831`–`:837`).
  Message types `PKT_OPEN 0x01` ... `PKT_KEEPALIVE 0x04`, `PKT_ROUTE_REFRESH 0x05`
  (`:789`–`:793`). `BGP_HEADER_LENGTH 19`, `BGP_MAX_MESSAGE_LENGTH 4096` (`:566`, `:568`).
- Every outgoing message gets its header in `bgp_send` (`proto/bgp/packets.c:3580`):
  `memset(buf, 0xff, BGP_HDR_MARKER_LENGTH); put_u16(buf+16, len); buf[18] = type;`.
- `bgp_rx_update` (`packets.c:3288`) reads withdrawn length, then `s.attr_len = get_u16(pkt +
  pos)` (`:3347`), decodes attributes with `bgp_decode_attrs` (`attrs.c:1475`), and then the NLRI.
  Loop prevention is in the attribute decoder: "Reject routes with our ASN in AS_PATH attribute",
  `if (bgp_as_path_loopy(p, attrs, p->local_as)) goto loop;` (`attrs.c:1543`). That is the
  whole of BGP's loop prevention between ASes.
- eBGP export: "Regular EBGP -> prepend ASN as regular sequence",
  `as_path_prepend2(pool, ad, AS_PATH_SEQUENCE, p->public_as)` (`attrs.c:2015`). LOCAL_PREF is
  removed towards eBGP peers: `if (!s->proto->is_interior && !s->proto->cf->allow_local_pref)
  UNSET(a);` (`attrs.c:577`).
- Single-hop eBGP sets the socket TTL to 1: `hops = p->cf->multihop ?: 1;` (`bgp.c:1999`).
- BIRD's defaults differ from the RFC's suggestions: `hold_time = 240` (`config.Y:62`),
  keepalive = hold/3 (`bgp.c:2964`), `connect_delay_time = 5` (`config.Y:66`).

**The lab.** 4 network namespaces `r1`–`r4`, AS 65001–65004, 4 veth links (`/30` each), one
BIRD per namespace with `hold time 9; keepalive time 3;` so failures show up quickly. `r4`
originates `198.51.100.0/24` (a documentation prefix) from a dummy interface. The topology is
built so that `r1` has a short path and a long path:

```mermaid
flowchart TD
    r4["r4 AS65004<br/>originates 198.51.100.0/24"] -- "10.0.24.0/30" --- r2["r2 AS65002"]
    r2 -- "10.0.12.0/30" --- r1["r1 AS65001"]
    r2 -- "10.0.32.0/30" --- r3["r3 AS65003"]
    r3 -- "10.0.13.0/30" --- r1
    r1 --> rib["r1 table for 198.51.100.0/24<br/>best via r2: AS_PATH 65002 65004, length 2<br/>backup via r3: 65003 65002 65004, length 3"]
```

**Experiment: capture the session coming up and decode the UPDATE.** tcpdump on `r1-r2` from
the moment the daemons started (decoded with tcpdump `-v`, trimmed):

```
21:53:24.803996 10.0.12.1.34833 > 10.0.12.2.179: Flags [S]                      (ttl 1)
21:53:24.804041 ... Open Message, my AS 65001, Holdtime 9s, ID 10.255.0.1
                 Capabilities: Multiprotocol IPv4 Unicast, Route Refresh, Graceful Restart 120s,
                 32-Bit AS 65001, Enhanced Route Refresh, Long-lived Graceful Restart
21:53:24.804086 ... Open Message, my AS 65002, Holdtime 9s, ID 10.255.0.2
21:53:24.804103 ... Keepalive Message (4), length: 19     <- both sides: OpenConfirm -> Established
21:53:24.942282 ... Update Message (2), length: 23        <- End-of-RIB marker (empty UPDATE)
21:53:27.112859 ... Update Message (2), length: 51
                    Origin IGP, AS Path 65002 65004, Next Hop 10.0.12.2, Updated routes: 198.51.100.0/24
```

From SYN to the last KEEPALIVE took 0.13 ms (TCP handshake plus 4 BGP messages). I then decoded that 51-byte UPDATE
with my own Python script (pcap reader plus RFC 4271 §4.3 layout):

```
  000  ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff     marker
  016  00 33 02 00 00 00 18 40 01 01 00 40 02 0a 02 02     len=51 type=2 | withdrawn len=0 | attr len=24
  032  00 00 fd ea 00 00 fd ec 40 03 04 0a 00 0c 02 18
  048  c6 33 64
  attr bytes 40 01 01 00
     flags=0x40 (transitive) type=1 ORIGIN len=1 -> IGP
  attr bytes 40 02 0a 02 02 00 00 fd ea 00 00 fd ec
     flags=0x40 (transitive) type=2 AS_PATH len=10 -> SEQUENCE [65002, 65004] (4-byte ASNs)
  attr bytes 40 03 04 0a 00 0c 02
     flags=0x40 (transitive) type=3 NEXT_HOP len=4 -> 10.0.12.2
  NLRI bytes 18 c6 33 64 -> 198.51.100.0/24
```

- Attribute header: flags byte (`0x40` = well-known transitive), type code, length.
- AS_PATH: segment type `02` (AS_SEQUENCE), `02` ASNs, each 4 bytes (`00 00 fd ea` = 65002)
  because both sides advertised the 32-bit AS capability in OPEN.
- NLRI is packed: a prefix length byte `0x18` = 24 and then only the bytes needed
  (`c6 33 64` = 198.51.100). A /25 would take 4 bytes.
- A withdrawal is even smaller. When `r4` stopped announcing the prefix, `r2` sent a 27-byte
  UPDATE: `... 00 1b 02 | 00 04 18 c6 33 64 | 00 00`, with withdrawn length 4 and no attributes.
  When I disabled the session in `r1`, it sent `Notification Message (3), length: 21, Cease (6),
  subcode Administrative Shutdown (2)`.
- After the update, KEEPALIVEs went both ways every 2.3–2.9 s (keepalive time 3 s with jitter).

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Connect: start, connect delay 5 s in BIRD
    Connect --> OpenSent: TCP to port 179 up, send OPEN
    Connect --> Active: connect failed, wait retry timer
    Active --> Connect: retry timer
    OpenSent --> OpenConfirm: got valid OPEN, send KEEPALIVE
    OpenConfirm --> Established: got KEEPALIVE
    Established --> Established: UPDATE or KEEPALIVE resets hold timer
    Established --> Idle: hold timer expired or NOTIFICATION or TCP closed
    OpenSent --> Idle: bad OPEN, send NOTIFICATION
```

## 7. Choosing, spreading, and stealing routes: best path, convergence, hijacks, ROV

### Path attributes and the decision process

Each route carries attributes. The important ones:

| attribute | scope | meaning | who sets it |
|---|---|---|---|
| AS_PATH | all | list of ASes the route passed through, newest first | each eBGP sender prepends its AS |
| NEXT_HOP | all | IP to forward packets to | eBGP sender sets itself |
| LOCAL_PREF | inside one AS (iBGP) | "how much we like this exit", higher wins | local import policy |
| MED | between two neighbor ASes | "which of my links to enter by", lower wins | the neighbor |
| ORIGIN | all | IGP < EGP < INCOMPLETE | originator |

BGP is policy routing, not shortest-path routing. LOCAL_PREF comes **before** path length,
so an operator can prefer a cheap customer link over a short, expensive transit link.

Evidence from the source: BIRD first compares the protocol-level preference (`rte_better`,
`nest/rt-table.c:709`), and for two BGP routes it calls `bgp_rte_better`
(`proto/bgp/attrs.c:2184`). That function is the RFC 4271 §9.1.2 order, written as a chain of
`if (n > o) return 1; if (n < o) return 0;` steps. The first step that differs decides:

| step | prefer | source comment / note |
|---|---|---|
| 1 | next hop resolvable | "RFC 4271 9.1.2.1. Route resolvability test" |
| 2 | not stale | "LLGR 9494 - depreference stale routes" |
| 3 | **highest LOCAL_PREF** | default 100 (`config.Y:78`) |
| 4 | lowest AIGP metric | "RFC 7311 4.1" |
| 5 | **shortest AS_PATH** | "9.1.2.2. a)", can be switched off (`compare_path_lengths`) |
| 6 | lowest ORIGIN | IGP < EGP < INCOMPLETE |
| 7 | lowest MED | only between routes from the same neighbor AS, unless `med metric` |
| 8 | eBGP over iBGP | "Prefer external peers" |
| 9 | lowest IGP metric to the next hop | "hot potato": leave your own network as soon as possible |
| 10 | lowest router ID (or ORIGINATOR_ID) | optionally "prefer older routes" (RFC 5004) first |
| 11 | shortest CLUSTER_LIST, then lowest peer IP | final tiebreaks |

BIRD's comment on MED is honest about a known problem: "Proper RFC 4271 path selection cannot
be interpreted as finding the best path in some ordering ... the behavior is just an
approximation, which in specific situations may lead to persistent routing loops"
(`attrs.c:2257`). The fix is the `deterministic med` option, handled in `bgp_rte_recalculate`.

**Experiment: shorter AS_PATH, then LOCAL_PREF override.** On `r1` after startup
(`birdc show route all 198.51.100.0/24`):

```
198.51.100.0/24  unicast [to_r2 21:53:27.112] * (100) [AS65004i]
    via 10.0.12.2 on r1-r2   BGP.as_path: 65002 65004         BGP.local_pref: 100
                 unicast [to_r3 21:53:27.113] (100) [AS65004i]
    via 10.0.13.2 on r1-r3   BGP.as_path: 65003 65002 65004   BGP.local_pref: 100
```

`*` marks the best: equal LOCAL_PREF, so the 2-AS path beats the 3-AS path. Then I set
`bgp_local_pref = 200` in `r1`'s import filter for routes from `r3` and ran `birdc reload in
to_r3`:

```
198.51.100.0/24  unicast [to_r3 21:54:49.798] * (100) [AS65004i]
    BGP.as_path: 65003 65002 65004   BGP.local_pref: 200
                 unicast [to_r2 21:53:27.112] (100) [AS65004i]
    BGP.as_path: 65002 65004         BGP.local_pref: 100
$ ip netns exec r1 ip route get 198.51.100.1
198.51.100.1 via 10.0.13.2 dev r1-r3 ...
```

The longer path won, and BIRD's kernel protocol moved the Linux FIB entry. (Changing only a
`define` in the config and running `configure` did *not* re-filter routes already learned. A
`reload in` was needed.)

A tiebreak seen later in the hijack test: `r2` had two 1-AS paths for the same /24 (`65003` and
`65004`), equal in everything up to step 9. It picked `65003` because `r3`'s router ID
`10.255.0.3` is lower than `r4`'s `10.255.0.4` (step 10).

### Propagation and convergence

**Experiment: four failure types, timed.** `ip -ts monitor route` in `r1` (and `r3`) recorded
FIB changes with microsecond timestamps. BIRD logged with millisecond timestamps
(`debug all all`).

| event (at T0) | what r1's FIB did | time from T0 |
|---|---|---|
| r1–r2 link down (`ip link set r2-r1 down`) | switched to the r3 path | **10.3 ms** |
| r4 withdraws the prefix | whole network: route deleted at r1 and r3 | **~10 ms** (all at `21:56:50.191`) |
| r1–r2 link up again | back to the r2 path | **4.69 s** |
| silent failure: iptables DROP between r1 and r2 | switched to the r3 path | **9.59 s** |

What each number is made of:

- **Link down**: the veth peer goes down, the kernel tells BIRD that the interface is gone,
  and BIRD closes the session at once (in a first, untimed run the log said "BGP session
  closed" 5 ms after the `ip link` command, and in the timed run at `.792`, 10 ms). It drops
  the routes and installs the backup it already had in its table. There is no waiting for timers.
- **Silent failure**: nothing tells BIRD. The last KEEPALIVE had arrived about 1.7 s before
  T0, and `Error: Hold timer expired` came at T0+7.28 s, which is 9 s after that KEEPALIVE. The
  FIB changed 2.3 s later. In real networks the hold time is often 90–240 s. That is why BFD
  (a sub-second hello protocol) is run next to BGP (from docs, not tested here).
- **Link up again**: the TCP session needs the `Connect delayed by 5 seconds` from BIRD's
  `connect_delay_time` (`config.Y:66`), and the session came up 4.47 s after the link.
- I saw an extra 0.2–2.3 s in several places: in the first UPDATE after a session came up, and
  between "Hold timer expired" and the FIB change. The r2 log shows UPDATEs queued at
  `09.660` but sent at `10.946`, right after an unrelated `Got KEEPALIVE` woke the event loop.
  BIRD's main loop sleeps in `poll()` for up to 3000 ms when it thinks no work is pending
  (`poll_tout = (events ? 0 : 3000);`, `sysdep/unix/io.c:2496`). All the delays I saw were under
  3 s. So my guess is that some work in 2.0.12 waited for the next wake-up, but I did not
  confirm the exact code path. Timer-driven events were not affected.

**Path hunting, caught in the act.** When `r4` withdrew, `r3`'s FIB briefly switched to the
stale path through `r1`:

```
[21:56:50.191684] 198.51.100.0/24 via 10.0.13.1 dev r3-r1     <- r2's withdraw arrived, use r1's 65001 65002 65004
[21:56:50.191838] Deleted 198.51.100.0/24 via 10.0.13.1        <- r1's withdraw arrived 154 µs later
```

That is BGP's distance-vector nature. After a withdrawal, each router tries its next-best path,
which may itself be dead and withdrawn a moment later. On the internet these waves can take
minutes. RFC 4271 §10 suggests rate-limiting updates per prefix with
MinRouteAdvertisementIntervalTimer, 30 s for eBGP ("The suggested default value for the
MinRouteAdvertisementIntervalTimer on EBGP connections is 30 seconds"). A grep of BIRD's
`proto/bgp/` found no MRAI timer at all, which is why my lab converged in milliseconds.

### Hijacks, leaks, and RPKI route origin validation

A **hijack**: some AS announces a prefix it does not own. Two forms:

- **Same prefix**: it competes on the normal decision process, so it wins wherever its AS_PATH
  is shorter (it has lost nothing: the path is just its own AS).
- **More specific**: forwarding uses longest-prefix match, so a /25 beats a /24
  **everywhere it is accepted**, whatever the path length. (Pakistan Telecom's 2008 YouTube
  hijack was of this kind, from public reports.)

A **route leak** (RFC 7908) is different: valid routes passed somewhere policy forbids, for
example a customer re-announcing one provider's routes to another provider and becoming transit
for both. ROV does not catch leaks, because the origin AS is still correct. Fixes for leaks are
AS_PATH-based (ASPA, and the RFC 9234 "Only to Customer" attribute, which BIRD's 2.20 NEWS
mentions: "BGP: Allow ignoring OTC").

**RPKI ROV** (RFC 6811): address holders sign **ROAs** ("prefix P, max length M, may be
originated by AS A") in the RPKI. Validators download them, check the signatures, and give
routers a flat table of "VRPs". A route is checked against it with only its prefix and the
**last AS in AS_PATH** (the origin):

- **NotFound**: "No VRP Covers the Route Prefix."
- **Valid**: "At least one VRP Matches the Route Prefix" (same origin AS, and prefix length ≤ max length).
- **Invalid**: "At least one VRP Covers the Route Prefix, but no VRP Matches it."

Evidence from the source: `net_roa_check` (`nest/rt-table.c:295`) walks from the route's prefix
towards shorter prefixes in the ROA table (`TRIE_WALK_TO_ROOT_IP`). For each covering ROA it sets
`anything = 1` and returns `ROA_VALID` if `(roa->asn == asn) && (roa->max_pxlen >=
nu->ip##ipv.pxlen)`. Otherwise it returns `anything ? ROA_INVALID : ROA_UNKNOWN`. That is
RFC 6811 in about 10 lines. The filter language exposes it as `roa_check(table, net, asn)`.

**Experiment: hijack, then ROV.** I made `r3` (AS65003) the hijacker with a dummy interface
holding `198.51.100.1`. To see who answered a ping, I used `ping -R` (IP record route):

1. **Same-prefix hijack** (`r3` announces `198.51.100.0/24`): `r1` chose `[to_r3] AS_PATH 65003`
   over `65002 65003`. `r1` no longer even saw the real origin, because `r2` had itself chosen
   the hijack (the router-ID tiebreak above) and only passes on its best route.
2. **More-specific hijack** (`r3` announces `198.51.100.0/25` instead): `r1` kept the real /24
   `65002 65004` in its table, but `show route for 198.51.100.1` gave the /25 from `65003`.
   Record route `10.0.13.1 → 198.51.100.1`: straight to the hijacker.
3. **ROV only at r1.** The ROA table in every BIRD was one static entry,
   `route 198.51.100.0/24 max 24 as 65004;` in a `roa4` table. The import filter was:
   `if roa_check(roa_t, net, bgp_path.last) = ROA_INVALID then reject;`. `r1` logged
   `ROV reject 198.51.100.0/25 (path 65003)` and `(path 65002 65003)`, and now routed via the
   /24 to `r2`. But the record route was `10.0.12.1 → 10.0.32.2 → 198.51.100.1`: `r2`, which
   does not do ROV, forwarded the packet to `r3` by its own /25. **The traffic was still
   hijacked**, one hop later.
4. **ROV at r1 and r2.** `r2` also logged `ROV reject 198.51.100.0/25 (path 65003)`. Record
   route `10.0.12.1 → 10.0.24.1 → 198.51.100.1` reached the real `r4` (ping reply TTL 126,
   two hops, against 127 from the hijacker one hop away: this VM's default TTL is 127).

```mermaid
flowchart TD
    h["r3 AS65003 announces 198.51.100.0/25"] --> q1{"r1 does ROV?"}
    q1 -- "no" --> x1["r1 uses /25 via r3<br/>record route: r1, hijacker"]
    q1 -- "yes, ROA says /24 max 24 AS65004<br/>so INVALID, reject" --> q2{"r2 does ROV?"}
    q2 -- "no" --> x2["r1 sends to r2 via /24<br/>r2 still forwards via /25 to r3<br/>still hijacked"]
    q2 -- "yes" --> ok["r2 rejects too<br/>record route: r1, r2, r4"]
```

The lesson from step 3 is about partial deployment: ROV protects you only if the routers your
packets pass through also filter. The max-length field matters too. A ROA with `max 24` makes
every /25 Invalid, so a more-specific hijack is caught. A loose `max 32` would make a forged /25
"Valid" if the attacker also forges the origin AS (`... 65004` at the end of the path), which
ROV cannot detect.

**Experiment: a real prefix.** RIPEstat's looking glass for `193.0.0.0/21` (RIPE NCC, AS3333):
347 peers at 23 route collectors (RRC00 Amsterdam ... RRC26 Dubai). AS_PATH lengths:

| AS_PATH length | 1 | 2 | 3 | 4 | 5 | 6 | 8 |
|---|---|---|---|---|---|---|---|
| peers | 1 | 99 | 101 | 67 | 68 | 10 | 1 |

Examples from RRC00: `59919 9002 3333`, `7018 1299 1273 3333` (AT&T → Arelion → Vodafone →
RIPE). Some paths contain **prepending**, `206499 34549 20562 1103 1103 3333`: AS1103 repeats
itself to make this path look longer, so that fewer networks choose it. RIPEstat's RPKI check:
`AS3333, 193.0.0.0/21` → `valid` (ROA max length 21). `AS3333, 193.0.0.0/24` → `invalid_length`.
`AS13335, 193.0.0.0/21` → `invalid_asn`.

## Things that make DNS and BGP special

- **Neither has a center.** DNS spreads authority down a tree, and each zone answers only for
  itself. BGP has no tree at all: each AS knows what its neighbors told it. Both still work at
  internet scale because they **cache** (DNS TTLs: 2 days for TLD delegations, 300 s for
  `www.ietf.org`) or **keep state** (BGP keeps full tables and sends only changes over sessions
  that last for weeks).
- **Small binary formats from the 1980s.** A DNS answer with two NS records is 80 bytes
  thanks to 2-byte compression pointers. A BGP UPDATE for one prefix is 51 bytes. Both formats
  were stretched later with optional fields instead of being replaced: the EDNS0 OPT record and
  BGP capabilities and attribute flags (4-byte ASNs, add-path, graceful restart).
- **UDP first, TCP when needed.** DNS runs a whole lookup in one 8 ms datagram exchange. Big
  answers set TC and move to TCP (+35 ms in my capture). Encryption (DoT/DoH) costs a handshake
  (50–85 ms new), but on a reused connection a query cost about the same as UDP (10 ms against 8 ms).
- **Policy beats distance in BGP.** LOCAL_PREF comes before AS_PATH length. In my lab one filter
  line made `r1` take a 3-AS path over a 2-AS path. The decision process is an ordered list of
  tie-breakers, down to "lowest router ID".
- **Failure detection decides convergence time.** A link that goes down was rerouted in 10 ms.
  A silently dead neighbor took 9.6 s with a 9 s hold timer, and BIRD's default hold time is
  240 s. A withdrawal spread through 4 ASes in 10 ms, with a brief detour through a stale path
  (path hunting).
- **Trust was added later and is only partly deployed.** DNSSEC builds a signature chain from
  one root key (`38696 → 26974 → 7250 → 27566` for `www.isc.org`) and turns a broken chain into
  SERVFAIL. RPKI ROV checks only the origin AS. In my lab it stopped a more-specific hijack only
  after every router on the path filtered.

## Where to start reading

1. DNS wire format: RFC 1035 §4.1 (header, sections, compression §4.1.4) and §4.2 (UDP 512 bytes,
   TCP length prefix). Then unbound's parser: `util/data/msgparse.c` and `util/data/dname.c`
   (`MAX_COMPRESS_PTRS`). For a smaller library, `miekg/dns` `msg.go` (Go; I did not read it here).
2. Resolution: unbound `iterator/iterator.c` → `iter_handle` (`:4353`), then
   `processInitRequest` (`:1397`), `processQueryTargets` (`:2466`), `processQueryResponse`
   (`:3165`). Server choice: `iterator/iter_utils.c` (`iter_server_selection`) and
   `services/cache/infra.c`.
3. Caching: `services/cache/dns.c` (`dns_cache_store` `:1127`, `dns_cache_lookup` `:959`,
   `dns_cache_find_delegation` `:556`), `util/data/msgreply.c` (`rdata_copy`, negative TTL `:262`,
   `reply_info_set_ttls` `:630`). RFC 2308 §5.
4. Transport: `services/outside_network.c` → `serviced_udp_callback` (`:3396`, EDNS fallback and
   the TC → TCP switch at `:3525`). RFCs 6891, 7766, 7858, 8484.
5. DNSSEC: RFC 4033 (overview), 4035 §5 (validation). unbound `validator/validator.c`
   (`processFindKey` `:2128`, `processValidate` `:2305`), `val_sigcrypt.c` (DS digest `:296`),
   `val_nsec.c`, `val_nsec3.c` (`nsec3_do_prove_nameerror` `:1193`).
6. BGP: RFC 4271 §4 (messages), §5 (attributes), §8 (FSM), §9.1 (decision process), §10 (timers).
   BIRD: `proto/bgp/bgp.c` (session, timers, `bgp_connect` `:1813`), `proto/bgp/packets.c`
   (`bgp_rx_update` `:3288`, `bgp_send` `:3580`), `proto/bgp/attrs.c` (`bgp_decode_attrs` `:1475`,
   `bgp_update_attrs` `:1978`, `bgp_rte_better` `:2184`), `nest/rt-table.c` (`rte_better` `:709`,
   `net_roa_check` `:295`). RFC 6811 for ROV.
7. Try it:
   ```bash
   dig -4 +trace +nodnssec www.ietf.org
   dig -4 CH TXT hostname.bind @k.root-servers.net
   dig +norec +noedns TXT google.com @ns1.google.com        # TC, then TCP retry
   delv +vtrace www.isc.org                                  # chain of trust, key by key
   dig @1.1.1.1 +https example.com                           # DoH from dig 9.18
   sudo apt install unbound bird2 tcpdump
   unbound -c ./unbound.conf   # interface 127.0.0.1@5399, verbosity 4 to see iterator states
   unbound-control -c ./unbound.conf stats_noreset | grep cache
   ip netns add r1; ip link add r1-r2 netns r1 type veth peer name r2-r1 netns r2
   ip netns exec r1 bird -c r1.conf -s r1.ctl; birdc -s r1.ctl show route all
   birdc -s r1.ctl reload in to_r3          # re-run import filters after a policy change
   ip netns exec r1 ip -ts monitor route    # timestamped FIB changes
   ip netns exec r1 ping -R 198.51.100.1    # record route: who really answered
   curl -s 'https://stat.ripe.net/data/looking-glass/data.json?resource=193.0.0.0/21'
   curl -s 'https://stat.ripe.net/data/rpki-validation/data.json?resource=AS3333&prefix=193.0.0.0/21'
   ```

---

[← 41. Linux TCP](41-tcp.md) · [Index](README.md) · [43. Signal protocol →](43-signal.md)
