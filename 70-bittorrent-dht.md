# BitTorrent and the Kademlia DHT: how strangers share a file with no server

Source read: `arvidn/libtorrent` branch `RC_2_1` at `b960e0d` (2026-11-03, "make i2p destination
validation stricter ..."), version **2.1.2** per `include/libtorrent/version.hpp`. Files read:
`src/bt_peer_connection.cpp`, `src/peer_connection.cpp`, `src/request_blocks.cpp`,
`src/piece_picker.cpp` and `include/libtorrent/aux_/piece_picker.hpp`, `src/choker.cpp`,
`src/session_impl.cpp` (unchoke rounds), `src/settings_pack.cpp` (defaults), `src/torrent.cpp`
(`set_metadata`, `piece_failed`), `src/create_torrent.cpp`, `src/merkle_tree.cpp`,
`src/utp_stream.cpp`, `src/ut_metadata.cpp`, `src/ut_pex.cpp`, `src/http_tracker_connection.cpp`,
`src/udp_tracker_connection.cpp`, `src/random.cpp`, and in `src/kademlia/`: `node.cpp`,
`node_id.cpp`, `routing_table.cpp`, `traversal_algorithm.cpp`, `find_data.cpp`, `get_peers.cpp`.
Specs: BEP 3 (the protocol), BEP 5 (DHT), BEP 9 (metadata exchange), BEP 10 (extension
protocol), BEP 11 (PEX), BEP 15 (UDP tracker), BEP 29 (uTP), BEP 52 (v2), all from
bittorrent.org. I re-read BEP 5, 15, 29 and 52 for this note. For BEP 3, 9, 10 and 11 I rely on
memory of the spec text, checked against the libtorrent code that implements them. Paper:
P. Maymounkov and D. Mazières, *Kademlia: A Peer-to-peer Information System Based on the XOR
Metric*, IPTPS 2002. Experiments: Debian's **python3-libtorrent 2.0.8** (the bindings report
`2.0.8.0`). That is older than the 2.1.2 source I read. The parts I measured (picker, choker,
uTP, wire format) look the same in both, but I did not diff them. Also: Python 3.11, my own
bencode parser, HTTP tracker, KRPC client, pcap decoder and Kademlia simulator (all
standard-library Python), `tcpdump` 4.99, Linux network namespaces and a user-space TUN router.
I did not download any third-party torrent content. All payloads are random bytes I generated,
and every swarm ran on this machine. The only internet traffic was fewer than 100 read-only
KRPC `ping`/`find_node` packets to the public DHT, sent over 4 short runs. I did not read
anacrolix/torrent (the Go client). The test machine is a VM: 1 vCPU, 2 GB RAM, shared with
other workloads. One batch of swarm runs overlapped a load spike (load average 23, 77 MB
free) and was disturbed. I mark which runs those are and do not use them for conclusions. Names like
`scripts/swarm.py` refer to my scratch scripts, which were deleted afterwards. The
important parts are quoted or described where they are used.

## What it is

BitTorrent spreads one file to many people without a big server. The file is cut into
**pieces** (here 128 KiB each). Everyone who is downloading also uploads the pieces they
already have to the others. A group of peers sharing one torrent is a **swarm**. A peer that
has the whole file is a **seed**. A peer that is still downloading is a **leecher**. Each new
peer adds download demand and upload capacity at the same time, so the swarm scales.

Four questions have to be answered, and each one has its own mechanism:

1. **What is the file, and how do I know a piece is genuine?** The `.torrent` file (the
   *metainfo*) lists a hash for every piece. The hash of its `info` section, the **infohash**,
   names the torrent everywhere: in tracker queries, in the handshake and in the DHT. It is
   content addressing, the same idea as git object ids ([03-git.md](03-git.md)).
2. **Who else has it?** A **tracker** (an HTTP or UDP server that returns a list of peers),
   the **DHT** (a distributed hash table spread over millions of clients, keyed by infohash),
   or **PEX** (connected peers gossip the addresses of other peers).
3. **How do two peers trade?** The **peer wire protocol**: a 68-byte handshake, then
   length-prefixed messages (`bitfield`, `have`, `interested`, `request`, `piece`, `choke` ...)
   over TCP, or over **uTP**, a UDP transport that gets out of the way of other traffic.
4. **Who gets my upload bandwidth?** The **choker**. Each peer uploads to the few peers that
   upload the most to it (tit-for-tat). Every 30 s it also gives one random peer a free try
   (optimistic unchoke).

Analogy: a library where every reader photocopies chapters for the other readers. The
library's catalogue card (the infohash) lets you check that every copy is genuine. Then it
does not matter who made the copy.

```mermaid
flowchart TD
    src["magnet link or .torrent file"] --> ih["infohash<br/>SHA-1 or SHA-256 of the bencoded info dict"]
    src -- "magnet only" --> meta["BEP 9: fetch the info dict<br/>from peers, check its hash"]
    meta --> ih
    ih --> trk["Tracker<br/>HTTP GET or UDP announce"]
    ih --> dht["Mainline DHT<br/>Kademlia get_peers"]
    trk --> peers["peer list<br/>6 bytes per IPv4 peer"]
    dht --> peers
    pex["PEX: peers tell each other<br/>about more peers"] --> peers
    peers --> wire["peer wire protocol over TCP or uTP<br/>handshake, bitfield, interested,<br/>unchoke, request, piece"]
    wire --> pick["piece picker<br/>random first, rarest first, endgame"]
    wire --> choke["choker<br/>tit-for-tat every 15 s<br/>optimistic unchoke every 30 s"]
    pick --> verify["hash check of each piece<br/>bad piece: discard, distrust sender"]
    verify -- "have message to all peers" --> wire
```

Size of the libtorrent parts read (`wc -l`):

| File | Lines | Role |
|---|---|---|
| `src/torrent.cpp` | 13,058 | one torrent: peers, pieces, hash checks, metadata |
| `src/peer_connection.cpp` | 6,959 | protocol-independent connection logic |
| `src/bt_peer_connection.cpp` | 3,871 | the BitTorrent wire format |
| `src/piece_picker.cpp` | 3,992 | which block to request next |
| `src/utp_stream.cpp` | 3,587 | uTP transport with LEDBAT congestion control |
| `src/choker.cpp` | 281 | ranking peers for upload slots |
| `src/kademlia/node.cpp` | 1,246 | DHT node: handles queries, tokens |
| `src/kademlia/routing_table.cpp` | 1,213 | k-buckets |
| `src/kademlia/traversal_algorithm.cpp` | 748 | iterative lookups |
| `src/merkle_tree.cpp` | 1,193 | v2 per-file SHA-256 trees |

## 1. The metainfo file: bencoding, the info dict and the infohash

**Bencoding** is BitTorrent's serialization format. It has four types: integers `i42e`, byte
strings `4:spam`, lists `l...e` and dictionaries `d...e`, whose keys must be sorted. There is
exactly one encoding for any value. That property matters because the torrent's identity is a
hash of bytes. My whole decoder is 20 lines of Python:

```python
def bdecode(b, i=0):
    c = b[i:i+1]
    if c == b'i': j = b.index(b'e', i); return int(b[i+1:j]), j + 1
    if c == b'l': ...                     # values until 'e'
    if c == b'd': ...                     # key, value pairs until 'e'; remember each value's byte span
    j = b.index(b':', i); n = int(b[i:j]); return b[j+1:j+1+n], j + 1 + n   # "<len>:<bytes>"
```

A v1 torrent (BEP 3) is a dictionary with `announce` (tracker URL) and `info`. The `info`
dictionary holds `name`, `length` (or a `files` list), `piece length` and `pieces`. `pieces`
is one long string of 20-byte SHA-1 hashes, one per piece. The **infohash** is SHA-1 over the
exact bytes of the bencoded `info` value. BEP 52 says to hash the substring as found in the
file and not to re-encode it. My parser records the byte span of each value and hashes
`raw[s:e]`.

BEP 52 (v2) changes the hashing in three ways:

- Each file gets its own **Merkle tree** (a tree in which each parent node is the hash of its
  two children) over 16 KiB blocks, using SHA-256. Only the root goes into the `info` dict,
  as `pieces root` in a nested `file tree`.
- The hashes of the layer whose nodes each cover one piece go into **`piece layers`**. That
  key sits *outside* `info`, so it is not part of the infohash. The root commits to it anyway.
- The infohash is SHA-256 (32 bytes). It is truncated to 20 bytes wherever the old 20-byte
  slots remain (tracker, handshake, DHT).

A **hybrid** torrent carries both `pieces` and `file tree`. It has two infohashes and joins
two swarms. In a multi-file hybrid, every file must start on a piece boundary, so v1 needs
**padding files** (BEP 47).

```mermaid
flowchart BT
    b0["block 0<br/>16 KiB"] --> h0["SHA-256"]
    b1["block 1"] --> h1["SHA-256"]
    b7["block 7"] --> h7["SHA-256"]
    bz["past end of file"] --> hz["32 zero bytes"]
    h0 --> p0["piece-layer hash 0<br/>covers 8 blocks = one 128 KiB piece"]
    h1 --> p0
    h7 --> p0
    p0 --> root["pieces root<br/>stored in info, so it is part of the infohash"]
    p1["piece-layer hashes 1..399<br/>stored in piece layers, outside info"] --> root
    hz --> pad["zero padding up to 512 pieces<br/>not stored anywhere"]
    pad --> root
```

**Experiment: one 50 MB file, three formats.** I made `random50.bin` with
`head -c 52428800 /dev/urandom` and created torrents with
`lt.create_torrent(fs, 0, flags=v1_only | v2_only | 0)`. Piece size 0 lets libtorrent choose,
and it chose 128 KiB. Then I parsed each file with my decoder and checked every hash against
the data (`scripts/parse.py`):

| | v1 | v2 | hybrid |
|---|---|---|---|
| `.torrent` size | 8,177 B | 13,123 B | 21,154 B |
| `info` dict size (what the infohash covers) | 8,077 B | **165 B** | 8,196 B |
| piece hashes | 400 x 20 B SHA-1 in `pieces` | 400 x 32 B in `piece layers` (12,800 B) | both |
| infohash (my parser = libtorrent's `info_hashes()`) | v1 `330d65f5ab29...` | v2 `70a5c1b1dcd5...` | v1 `420a7136...`, v2 `0cec7050...` |
| my check | 400/400 SHA-1 pieces match | 3,200 leaves give the stored `pieces root`; the 400 piece-layer hashes match and also give the root | all of these |
| hashing CPU (Python `hashlib`, SHA-NI) | SHA-1 of 50 MB: 0.030 s | 3,200 SHA-256 leaves + tree: 0.034-0.040 s | |

Things this shows:

- **A v2 `info` dict is tiny.** It is 165 bytes for a 50 MB file, against 8 KB for v1. The bulk
  of the hashes can be fetched later and checked against the root. This makes magnet
  start-up (section 8) cheaper, and peers can fetch hashes with `hash request` (message 21).
- **The same file gives a different infohash in each format.** The hybrid's v1 hash differs
  from the pure v1 hash, because the hybrid's `info` dict also contains `file tree` and
  `meta version`.
- **Identical files have identical `pieces root`.** BEP 52 says so, and it lets clients find
  the same file inside different torrents.

The two-file case (100,000 B and 300,000 B files, 16 KiB pieces) shows the alignment rule:

| | pieces | file list my parser sees |
|---|---|---|
| v1 | 25 | `a.bin` 100,000, `b.bin` 300,000 (piece 6 straddles both files) |
| v2 | 26 | each file starts its own piece (7 + 19) |
| hybrid | 26 | `a.bin`, **`.pad/14688`**, `b.bin`, **`.pad/11296`**: zero-filled padding files make v1 piece boundaries match v2 |

In libtorrent: `create_torrent.cpp:977` writes `file tree`, `:1129` writes `meta version`
2, `:1186` writes `piece layers`. When metadata arrives from a peer, `torrent::set_metadata`
(`torrent.cpp:8313`) hashes the buffer with SHA-1 and compares it to the v1 infohash. If that
fails, it checks whether the v1 hash is a *truncated SHA-256*: in v2-only torrents the 20-byte
id is the cut-down v2 hash. `merkle_tree::load_piece_layer` (`merkle_tree.cpp:228`) and
`merkle_tree::set_block` (`:585`) verify v2 data block by block. With v2, a corrupt 16 KiB
block can be pinned to one block, not just to its piece.

## 2. Finding peers: trackers

A tracker is a rendezvous server. It stores no data, only who is in which swarm. The client
sends an HTTP GET with `info_hash` and `peer_id` (both 20 raw bytes, URL-escaped), plus `port`,
`uploaded`, `downloaded`, `left` and `event=started|completed|stopped`. The reply is a
bencoded dict with `interval` (seconds until the next announce) and `peers`. With `compact=1`
(BEP 23), `peers` is a string of 6-byte entries: 4 bytes of IPv4 address and 2 bytes of port.
libtorrent always asks for compact (`http_tracker_connection.cpp:128`). It reads `interval`
(default 1800) and `min interval` (default 30) at `:546-547`, and checks that the peers
string length is a multiple of 6 (`:620`).

My tracker is 34 lines of Python (`scripts/tracker.py`, `http.server` plus a 6-line bencoder).
A log excerpt from a swarm run:

```
1793798257.405 announce ih=330d65f5 pid=b'-S__000-' port=7000 left=0 event=started -> 0 peers
1793798257.925 announce ih=330d65f5 pid=b'-L1_000-' port=7001 left=52428800 event=started -> 1 peers
1793798257.944 announce ih=330d65f5 pid=b'-L2_000-' port=7002 left=52428800 event=started -> 2 peers
...
1793798319.917 announce ih=330d65f5 pid=b'-L2_000-' port=7002 left=0 event=completed -> 9 peers
```

**UDP trackers** (BEP 15) cut this to 4 small packets and no TCP connection. Because UDP
source addresses can be spoofed, the client first sends a `connect` packet: the 64-bit magic
`0x41727101980` (written as two 32-bit halves at `udp_tracker_connection.cpp:472-473`), action
0 and a random transaction id. The tracker returns a `connection_id`, valid for about a minute
(a SYN-cookie-like proof that the client can receive at its claimed address). Only then may
the client send `announce`. Retries back off as 15·2ⁿ s.

| packet | bytes | fields |
|---|---|---|
| connect request | 16 | magic `0x41727101980`, action 0, transaction id |
| connect response | 16 | action 0, transaction id, connection_id |
| announce request | 98 | connection_id, action 1, transaction id, info_hash, peer_id, downloaded, left, uploaded, event, IP, key, num_want, port |
| announce response | 20 + 6n | action 1, transaction id, interval, leechers, seeders, then 6 bytes per peer |

The tracker is a single point of failure, and it can be shut down. That is why the DHT
(section 7) exists.

## 3. The peer wire protocol

After TCP connects, each side sends a **68-byte handshake**: byte 19, the string
`BitTorrent protocol`, 8 reserved bytes (feature flags), the 20-byte infohash and a 20-byte
peer id. Everything after that is `<4-byte big-endian length><1-byte id><payload>`. A length of
0 is a keep-alive. The ids:

| id | message | payload | meaning |
|---|---|---|---|
| 0 / 1 | choke / unchoke | none | "I will not / will serve your requests" |
| 2 / 3 | interested / not interested | none | "you have something I want" |
| 4 | have | piece index | "I just finished and verified this piece" |
| 5 | bitfield | 1 bit per piece | sent once, right after the handshake |
| 6 | request | index, begin, length | ask for one **block**, normally 16 KiB |
| 7 | piece | index, begin, data | the block |
| 8 | cancel | index, begin, length | used in endgame |
| 9 | port | UDP port | "my DHT node listens here" (BEP 5) |
| 13-17 | suggest, have_all, have_none, reject, allowed_fast | | Fast extension (BEP 6) |
| 20 | extended | ext id + bencoded dict | BEP 10: `ut_metadata`, `ut_pex`, ... |
| 21-23 | hash request, hashes, hash reject | | v2 Merkle proofs (BEP 52) |

The enum is in `include/libtorrent/aux_/bt_peer_connection.hpp:110-133`, and
`bt_peer_connection::write_handshake` is at `bt_peer_connection.cpp:702`. It sets reserved-byte
bits: `ptr[7] |= 0x01` (DHT), `ptr[5] |= 0x10` (extension protocol), `ptr[7] |= 0x04` (Fast
extension), and `ptr[7] |= 0x10` for "v1 peer in a hybrid torrent, can upgrade to v2". The
default block size is `default_block_size = 0x4000` (`disk_interface.hpp:90`). BEP 52 notes
that all current clients use 16 KiB and close connections that request more.

**Experiment: capture and decode.** One seed and one leecher, each a libtorrent session, on
127.0.0.1:7100/7101. The torrent was a 4 MiB random file with 256 KiB pieces (16 pieces x
16 blocks). Encryption was turned off (`out_enc_policy=in_enc_policy=disabled`). By default
libtorrent may obfuscate the stream with MSE/PE (message stream encryption), and then the
bytes would be unreadable. The capture was
`tcpdump -i lo -w tcp.pcap 'tcp port 7100'`, and my decoder (`scripts/wire.py`, 75
lines) reassembles each direction and walks the messages. The first 68 bytes from the
leecher:

```
13426974 546f7272 656e7420 70726f74 6f636f6c   \x13 "BitTorrent protocol"
00000000 00100005                              reserved: ext (0x10 in byte 5), fast 0x04 + dht 0x01 in byte 7
fc8b4ca0 55b360d7 57b379b7 4fdd90b1 b209b805   info_hash
2d504149 52312d42 61467678 3245586f 654f6a4f   peer_id "-PAIR1-B..." (my fingerprint + random)
```

Decoded conversation (the first two of each repeated message are shown):

```
leecher->seed HANDSHAKE reserved=0000000000100005 (ext fast dht)
leecher->seed len=204   id=20 extended  ext_id=0 {'m': {'ut_pex': 1, 'ut_metadata': 2, 'upload_only': 3,
              'ut_holepunch': 4, 'lt_donthave': 7, 'share_mode': 8}, 'metadata_size': 393, 'p': 7101,
              'reqq': 2000, 'v': 'libtorrent/2.0.8.0'}
leecher->seed len=1     id=15 have_none
leecher->seed len=1     id=2  interested
leecher->seed len=13    id=6  request   index=8 begin=0 length=16384
leecher->seed len=13    id=6  request   index=8 begin=16384 length=16384
leecher->seed len=5     id=4  have      index=8
seed->leecher HANDSHAKE, extended (same m dict, no 'p')
seed->leecher len=1     id=14 have_all
seed->leecher len=3     id=9  port      dht udp port=7100
seed->leecher len=1     id=1  unchoke
seed->leecher len=5     id=17 allowed_fast   (x5)
seed->leecher len=16393 id=7  piece     index=8 begin=0 block=16384 bytes
totals leecher->seed: extended 1, have_none 1, interested 1, request 256, have 15
totals seed->leecher: extended 1, have_all 1, port 1, unchoke 2, allowed_fast 5, piece 256
```

What this shows:

- **256 requests for 256 blocks.** Each 256 KiB piece is fetched as 16 separate 16 KiB
  blocks. The first piece requested was index 8, not 0. That is the random first-piece rule
  (section 4).
- **The Fast extension replaces the bitfield.** A seed sends the 1-byte `have_all` instead of
  a bitfield. A new peer sends `have_none`. `allowed_fast` lists pieces that a *choked* peer
  may still request, so a newcomer can get started.
- **The BEP 10 extension handshake** is a bencoded dict. In `m`, each side maps extension
  names to the message ids it wants to receive. `metadata_size: 393` is the size of the info
  dict, which a magnet-link client needs (section 8). `reqq: 2000` is how many outstanding
  requests this side will accept (`bt_peer_connection.cpp:2485`). The leecher does not send
  all 256 requests at once. Its queue target is about `request_queue_time` = 3 s worth of
  its current download rate (`peer_connection.cpp:4843`, default in `settings_pack.cpp:235`),
  so the timestamps show requests leaving in small batches of 2 to 12 as pieces arrive. At the start, a slow-start phase
  grows the queue each time a block arrives (`peer_connection.cpp:4841-4845`).

```mermaid
sequenceDiagram
    participant L as leecher
    participant S as seed
    L->>S: handshake (68 B): pstr, reserved bits, info_hash, peer_id
    S->>L: handshake (68 B)
    L->>S: extended handshake (BEP 10, m dict, metadata_size)
    S->>L: extended handshake
    S->>L: have_all (or bitfield)
    L->>S: have_none, then interested
    S->>L: unchoke
    loop pipelined, up to reqq outstanding
        L->>S: request(index, begin, 16384)
        S->>L: piece(index, begin, 16 KiB)
    end
    Note over L: all blocks of a piece arrived, SHA-1 or Merkle check passes
    L->>S: have(index), also sent to every other connected peer
```

The same transfer over **uTP** (`enable_*_tcp=False`, capture on `udp port 7100`) carries
the identical byte stream inside UDP. My decoder found 1 `ST_SYN`, 3,392 `ST_DATA`, 1,359
`ST_STATE` (acks) and 2 `ST_FIN`. The average payload was about 1,237 bytes per data
packet. uTP runs its own path-MTU search (`utp_stream.cpp:250-265`) and stayed near
Ethernet-sized packets even on loopback, whose MTU is 65,536. TCP moved the same data in 457
captured packets. I did not check why uTP did not probe higher. The first data header
decoded as `type_ver=0x01` (type 0 = DATA, version 1), `wnd=1048576` and `ts_diff_us=10`, the one-way delay sample that drives LEDBAT (section 6).

## 4. Piece selection: random first, rarest first, endgame

Which block to ask for next decides whether a swarm works. If everyone fetched pieces in
order, all leechers would hold the same early pieces. They would have nothing to trade, and
the seed would have to serve every piece to everyone. BitTorrent's rules (from BEP 3 and
Cohen's 2003 paper, as implemented by libtorrent):

- **Strict priority:** finish the pieces you have started first. Only whole, verified pieces
  can be advertised with `have`.
- **Random first piece:** a peer with nothing should get *something* complete quickly, so it
  has something to trade. Rarity does not matter yet.
- **Rarest first:** after that, request the piece that the fewest connected peers have. Rare
  pieces get copied before their only holder leaves, and each peer ends up holding pieces
  others want.
- **Endgame:** near the end, the last few blocks are requested from *several* peers, and
  `cancel` is sent when one copy arrives. This way one slow peer cannot hold up the finish.

libtorrent's version, in `peer_connection::picker_options` (`peer_connection.cpp:901-951`):

```cpp
if (t->is_sequential_download())          ret |= piece_picker::sequential;
else if (t->num_have() < initial_picker_threshold)   // default 4 (settings_pack.cpp:252)
    ret |= piece_picker::prioritize_partials;        // "don't pick rare pieces, just pick random ones"
else {
    ret |= piece_picker::rarest_first;
    if (m_snubbed) ret |= piece_picker::reverse;     // snubbed peers pick COMMON pieces
}
```

Rarity is folded into a single priority number per piece (`piece_picker.hpp:723-751`):

```cpp
int availability = int(peer_count) + 1;
return availability * int(priority_levels - piece_priority) * prio_factor + adjustment;
// adjustment: -3 for pieces already being downloaded, -2 for open pieces
```

Pieces live in one array sorted by this number, with buckets of equal priority shuffled
(`piece_picker.cpp:1568`, `aux::random_shuffle`). Picking "rarest first" just walks the
array from the front. When a `have` arrives, the piece moves by one bucket. In
`request_blocks.cpp:185-263`, if the picker returns only blocks that are already requested
from other peers (*busy* blocks), the connection sets `endgame` and may request one busy
block. With `strict_end_game_mode` (default true), it does so only when fewer blocks remain
than it wants in its queue.

```mermaid
stateDiagram-v2
    [*] --> RandomFirst: torrent starts, no pieces
    RandomFirst --> RarestFirst: have 4 or more pieces
    RarestFirst --> Endgame: all remaining blocks requested
    Endgame --> Done: last block verified, cancel duplicates
    RarestFirst --> Reverse: this peer snubbed us
    Reverse --> RarestFirst: data flows again
    Done --> [*]
```

**Experiment: a private swarm.** One seed `S` plus leechers `L1`-`L4` and `F`, each a
separate `lt.session` on 127.0.0.1:7000-7005, using the tracker above (`scripts/swarm.py`).
The settings:

- Every peer's upload is capped at 800 kB/s.
- `unchoke_slots_limit=3`, so each peer has 2 regular upload slots and 1 optimistic one.
- TCP only. DHT, LSD (local peer discovery) and UPnP are off.
- `allow_multiple_connections_per_ip` and `rate_limit_ip_overhead=False` are set.
- An `ip_filter` puts loopback into the *global* peer class. By default libtorrent puts
  local-network peers in an unlimited class, and the caps would not apply.

The 50 MB file has 400 pieces. Alerts (`piece_finished_alert`, `block_finished_alert` with
the sender's peer id, `picker_log_alert`) and a once-per-second `get_peer_info()` sample were
logged. In "sequential" mode the leechers had `torrent_flags.sequential_download` set.

Each mode ran 2-3 times, alternating with the other. "F" is the freeloader of section 5. In
runs A and B it had a 1 kB/s upload cap. In runs C and D it never unchokes anyone. The
leechers' completion times:

| run | leechers L1-L4 done | seed uploaded | duplicate (endgame) bytes |
|---|---|---|---|
| rarest-first A | 90.4-91.5 s | 75.3 MB = 1.44 copies | 0.67% of all downloaded |
| rarest-first B | 79.0-79.5 s | 88.1 MB = 1.68 copies | 0.32% |
| rarest-first C | 85.9-88.3 s | 68.9 MB = 1.31 copies | 0.96% |
| rarest-first D | 89.9-91.6 s | 71.2 MB = 1.36 copies | 0.56% |
| rarest-first, F uploads normally | 85.3-86.5 s | 66.6 MB = 1.27 copies | 0.55% |
| **sequential** A | 142.4-144.9 s | 113.9 MB = **2.17 copies** | 0.58% |
| **sequential** B | 142.9-143.6 s | 117.8 MB = **2.25 copies** | 1.38% |
| **sequential** C | 157.4-158.6 s | 124.3 MB = **2.37 copies** | 2.96% |

Two more runs (rarest 83-84 s, sequential 283 s) overlapped the load spike mentioned at the
top. In them, the sampling loop saw no connected peers at all for 80+ s, so I left them out.

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#1f77b4, #d62728"}}}}%%
xychart-beta
    title "L1 progress, % of 400 pieces"
    x-axis "seconds" [0, 10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 110, 120, 130, 140, 150, 160]
    y-axis "% complete" 0 --> 100
    line [0, 7, 19, 34, 49, 62, 76, 87, 94, 100, 100, 100, 100, 100, 100, 100, 100]
    line [0, 4, 9, 16, 22, 28, 36, 43, 50, 57, 64, 72, 79, 86, 91, 96, 100]
```

Blue is rarest-first (run C) and red is sequential (run C). Findings:

- **Rarest-first finished 1.6-1.8x sooner and needed about 40% less from the seed.** With
  sequential download every leecher wants the same next piece, so leechers rarely have
  something new for each other. I counted ordered pairs of leechers in which A holds a piece
  that B lacks (so B is *interested* in A). At t = 60 s, rarest-first had **19 of 20** such
  pairs and sequential had **7 of 20**. The seed has to fill the gap.
- **The "random" first piece was not random across peers.** All 5 leechers finished the same
  first pieces: rarest run C `[385, 100, 316, 90, 153, ...]`, sequential run C
  `[0, 1, 2, 3, 4, 100, 195, 220, 316 ...]`. Two causes show in the logs. First, pieces flow
  down a chain: in run A, L1 got piece 352 from the seed at 1.877 s, L2 got it from L1 at
  1.929 s, and L3 from L2 at 1.98 s (block alerts carry the sender's peer id). A new peer can
  only fetch what its unchokers have. Second, pieces 100, 195, 220, 316 and 318 appear early
  for *every* leecher, even in sequential mode. My reading is that this is the seed's
  **allowed-fast set** (BEP 6). libtorrent computes it by hashing the peer's IP address
  bytes together with the infohash (`peer_connection.cpp:646-700`). All my peers are
  127.0.0.1, so they all got the same 5 pieces. The code supports this reading, but it is
  still an inference: I did not log the allowed_fast messages in the swarm runs.
- **Picker paths, from `picker_log_alert`** (L1, run C): `rarest_first` 134 picks,
  `prefer_contiguous` 190 (`whole_pieces_threshold`: a fast peer gets whole pieces,
  `request_blocks.cpp:93-118`), `random_pieces` 6, `prioritize_partials` 12, and
  `end_game` 98. libtorrent's endgame flag is *per connection*. It is set whenever *this peer*
  has nothing un-requested to offer, which in a 6-peer swarm happens from the 3rd second on.
  The real cost of endgame is duplicate downloads: libtorrent's `total_redundant_bytes` came
  to 0.3-1% of all bytes with rarest-first and up to 3% with sequential.

**Sequential download has real uses.** Streaming video needs it, and libtorrent offers it as
a flag. But every peer that uses it pushes more load back onto the seeds.

## 5. Choking: tit-for-tat and the optimistic unchoke

A peer has limited upload bandwidth, and splitting it across 50 connections makes every one
slow. So it **unchokes** only a few peers and **chokes** the rest. Which ones? BitTorrent's
answer is reciprocity: unchoke the peers that gave *you* the most data recently. This is
tit-for-tat, from the iterated prisoner's dilemma. If you do not upload, others stop serving
you. But tit-for-tat alone has a bootstrap problem: a newcomer has nothing to give, and a
better partner might exist that you never tried. So one slot is the **optimistic unchoke**.
It goes to a peer chosen regardless of what it uploads, and it rotates every 30 seconds.

In libtorrent the choker runs per session every `unchoke_interval` = 15 s
(`settings_pack.cpp:249`). `session_impl::recalculate_unchoke_slots`
(`session_impl.cpp:4639`) collects the interested peers and calls `unchoke_sort`
(`choker.cpp:186`). The ranking is `compare_peers` (`choker.cpp:28`):

```cpp
int const prio1 = lhs->get_priority(peer_connection::upload_channel);   // torrent priority first
...
std::int64_t const c1 = lhs->downloaded_in_last_round();                // then: who sent US the most
std::int64_t const c2 = rhs->downloaded_in_last_round();
if (c1 != c2) return c1 > c2 ? 1 : -1;
```

Ties, which are what a seed sees because it downloads nothing, are broken by the
`seed_choking_algorithm`. The default is `round_robin` (`:261`). It rotates slots once a peer
has received `seeding_piece_quota` (default 20) pieces and has been unchoked for over a minute
(`choker.cpp:44-115`). The alternatives are `fastest_upload`, and `anti_leech`, which
prefers peers that just started or are nearly done (`choker.cpp:120`; the comment credits
Chow et al., "Improving BitTorrent: A Simple Approach"). With `rate_based_choker`, the number
of slots grows while each extra slot still gets at least `initial threshold + 2 kB/s x n`
(`choker.cpp:213-238`).

The optimistic slot is computed separately every `optimistic_unchoke_interval` = 30 s
(`settings_pack.cpp:250`) in `recalculate_optimistic_unchoke_slots`
(`session_impl.cpp:4370`). The number of optimistic slots is `max(1, slots/5)`. Candidates
are choked, interested peers, sorted by *how long since they were last optimistically
unchoked*. The regular set then gets `allowed_upload_slots - num_opt_unchoke`
(`session_impl.cpp:4734`). With the default `unchoke_slots_limit` of 8 (`:313`), that is 7
regular slots and 1 optimistic slot.

```mermaid
flowchart TD
    tick["every 15 s: recalculate_unchoke_slots"] --> col["collect interested peers"]
    col --> sort["unchoke_sort: rank by bytes they sent us<br/>in the last round (tit-for-tat)"]
    sort --> seedq{"we are seeding<br/>or a tie?"}
    seedq -- "yes" --> rr["round robin: rotate after<br/>a quota of pieces and 1 min"]
    seedq -- "no" --> top["top slots minus optimistic get unchoke"]
    rr --> top
    top --> rest["everyone else gets choke"]
    opt["every 30 s: recalculate_optimistic_unchoke_slots"] --> cand["choked + interested peers"]
    cand --> oldest["pick the one waiting longest<br/>since its last optimistic unchoke"]
    oldest --> ou["unchoke it regardless of its upload"]
```

**Experiment: a freeloader.** Peer F downloads but tries to give nothing back. My first
attempt gave F a 1 kB/s upload cap (0 means "unlimited" in libtorrent). That produced long
stalls. F was unchoked by L1 and L2 for 40 s and still received 0 pieces. My reading is
head-of-line blocking. F's REQUEST messages share one TCP send queue with the occasional
16 KiB PIECE that F uploads to an optimistic unchoker. At 1 kB/s each such block holds the
queue for 16 s, so F cannot even *ask*. That fits the numbers: F uploaded 21-115 kB per run
in total. I did not trace individual messages to prove it. So a very low upload cap hurts the
capped peer's own download far more than tit-for-tat does. The clean freeloader I used next
has `unchoke_slots_limit=0` and `allowed_fast_set_size=0`: it never unchokes anyone and sends
0 payload bytes.

In the 6-peer swarm (seed and all leechers at 800 kB/s), the clean freeloader was **not
punished**. It finished at 85.9 s and 91.4 s, inside the leechers' range (runs C and D above;
the run where F uploaded normally finished at 85.3-86.5 s). The reason is in the numbers: the
swarm was **seed-bound**. The seed uploaded at its cap the whole time, and every leecher waited
for the seed's next new piece, so spare leecher upload was enough to serve F. In
`compare_peers`, F's "bytes sent to me in the last round" is 0. But so is the figure for most
other leechers in most 15 s rounds, because each leecher gets most of its data from the seed
and one or two others. Ties go to the round-robin rules, which favour peers that are *already*
unchoked: the status-quo comment at `choker.cpp:57-58`, and the rule at `:88-95` that a
currently unchoked peer ranks by the bytes *we* sent it. So once an optimistic unchoke let
F in, F could keep the slot. That last part is my reading of the code, consistent with the sampled unchoke states.

To make leecher upload the scarce resource, I ran 8 leechers + F with a fast seed
(1,600 kB/s) and slow leechers (200 kB/s each), once with F freeloading and once with F
uploading normally (`NL=8 UP=200 SUP=1600 scripts/swarm3.py`):

| | F freeloads | F uploads (control) |
|---|---|---|
| F finished | **159.1 s, last of 9** | 147.5 s, 8th of 9 |
| leechers L1-L8 finished | 61.5-156.7 s (mean 115 s) | 62.4-151.4 s (mean 113 s) |
| share of samples in which an interested leecher had F unchoked (first 60 s) | **0.13** | 0.37 |
| same share for L1-L6 | 0.42-0.58 | 0.36-0.50 |
| F's data that came from the seed | **40%** (1,292 of 3,200 blocks) | 28% (887 blocks) |
| F uploaded | 0 B | 29.3 MB |

Finish times, freeloader run / control run, in seconds: L1 64.5 / 64.0, L2 133.2 / 62.4,
L3 61.5 / 131.1, L4 102.0 / 105.8, L5 132.8 / 124.9, L6 118.5 / 118.2, L7 156.7 / 144.9,
L8 149.7 / 151.4, **F 159.1 / 147.5**.

Readings:

- **Tit-for-tat does see the freeloader.** Leechers had F unchoked a third as often (13% vs
  37%). F's finish slipped from 147.5 s to 159.1 s, about 8%. That is a small penalty, from
  one run each.
- **The seed carries freeloaders.** A seed has no download to reciprocate, so its round-robin
  choker serves everyone in turn, and 40% of F's data came from it.
- **Luck and start order matter as much as upload.** In both runs L1 and one of L2/L3 were
  done by about 65 s, while L7 and L8 finished near the end. L8 uploaded little in both runs
  (16 MB and 8 MB; its unchoke share was 0.02). I did not find out why L8 was disadvantaged.
  The spread among honest leechers (61-157 s) is much larger than F's penalty.
- This agrees with the literature as I remember it: Locher et al., "Free Riding in
  BitTorrent is Cheap" (HotNets 2006), and Piatek et al., "Do incentives build robustness in
  BitTorrent?" (BitTyrant, NSDI 2007). libtorrent once shipped a `bittyrant_choker`. Its enum
  value 3 is still exposed by the 2.0.8 bindings, but `settings_pack.hpp:2254` marks it
  deprecated, and `choker.cpp` in 2.1.2 implements only the fixed-slot and rate-based
  chokers.

## 6. uTP and LEDBAT: a transport that yields

Home connections often have a large buffer in the modem. One TCP upload fills that buffer,
and every other packet then waits behind it. Web pages and games feel slow, and ISPs got
angry at BitTorrent. uTP (BEP 29) is BitTorrent over UDP with its own congestion control,
**LEDBAT** (Low Extra Delay Background Transport, later RFC 6817). Instead of pushing until
packets are lost, as TCP does (see [41-tcp.md](41-tcp.md) for CUBIC), it measures **one-way
queuing delay** and slows down once that delay exceeds a target of 100 ms. It is a
*scavenger*: it uses spare capacity and backs off as soon as a loss-based flow shows up.

The 20-byte header (`aux_/utp_stream.hpp:120`) has `type_ver`, `extension`,
`connection_id`, `timestamp_microseconds`, `timestamp_difference_microseconds`, `wnd_size`,
`seq_nr` and `ack_nr`. Every packet carries the sender's clock, and every reply echoes "your
timestamp minus my clock on arrival". That difference includes an unknown clock offset. But
its *minimum* over the last two minutes (`base_delay`) cancels the offset, and
`current - base` is the queuing delay. The controller is `utp_socket_impl::do_ledbat`
(`utp_stream.cpp:3216`):

```cpp
const int target_delay = std::max(1, m_sm.target_delay());          // utp_target_delay = 100 ms
const std::int64_t window_factor = (acked_bytes << 16) / in_flight;
const std::int64_t delay_factor  = ((target_delay - delay) << 16) / target_delay;  // negative above target
std::int64_t const linear_gain = ((window_factor * delay_factor) >> 16) * gain_factor;   // utp_gain_factor = 3000
// slow start: grow by acked_bytes until delay >= target or cwnd > ssthresh
```

Below the target the window grows by up to about 3,000 bytes per RTT. Above it the window
shrinks in proportion to how far over the target the delay is. Losses still halve the
window, as in TCP (BEP 29 changed the loss factor from 0.78 to 0.5 in 2012).

**Experiment: one bottleneck, three tenants.** This kernel has no `tbf` or `netem` qdiscs
(only `pfifo` loads; `modprobe` finds no modules). So I wrote the bottleneck in user space.
`scripts/router.py` (about 35 lines) opens two TUN devices, moves them into network
namespaces `btA` and `btB`, and forwards packets. The A→B direction is a 10 Mbit/s FIFO with
tail drop above 400 ms of queue and +10 ms delay. B→A gets +10 ms only. That is a
"bufferbloated" uplink. The seed is in A, the leecher and a TCP sink in B, and `ping` runs
A→B through the same queue. TCP is the kernel's CUBIC.

| Phase (each 20-40 s) | Throughput through the 10 Mbit/s link | Ping RTT median / max |
|---|---|---|
| idle | none | 21 / 25 ms |
| TCP CUBIC alone | 1,206 kB/s (9.65 Mbit/s) | **351 / 420 ms** (buffer kept full) |
| uTP alone (libtorrent 2.0.8) | 1,209 kB/s | **159 / 247 ms** |
| uTP running, TCP joins | TCP rises 265 → 1,200 kB/s; uTP falls 1,209 → 4 kB/s in ~12 s | 318 / 421 ms |
| TCP leaves | uTP back to 1,182-1,209 kB/s within 2 s | 97 / 111 ms |

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#1f77b4, #d62728"}}}}%%
xychart-beta
    title "uTP yields to TCP (kB/s)"
    x-axis "seconds" [0, 2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 22, 24, 26, 28, 30, 32, 34, 36, 38]
    y-axis "kB/s" 0 --> 1500
    line [524, 1208, 1209, 1208, 1209, 913, 701, 520, 340, 168, 46, 4, 4, 4, 4, 338, 1196, 1209, 1208, 1209]
    line [0, 0, 0, 0, 0, 342, 552, 704, 890, 868, 1416, 1202, 1206, 1202, 1202, 0, 0, 0, 0, 0]
```

Blue is uTP and red is TCP, averaged over 2 s bins. TCP starts at t≈10 s and stops at
t≈30 s. Readings:

- **uTP alone fills the link and keeps the queue much shorter than TCP.** Median queuing
  delay was about 138 ms (159 − 21), against about 330 ms for TCP. That is near the 100 ms
  target but above it. My guess is that the 1-second rate samples hide oscillation around the
  target, and that ping RTT includes the B→A leg and Python router jitter. I did not measure
  uTP's own delay estimate.
- **When TCP arrives, uTP gives up the link** and drops to 4 kB/s (a keep-alive trickle)
  within 12-14 s. TCP then fills the queue, so RTT goes back to ~320 ms. LEDBAT cannot
  lower latency for others once a loss-based flow is present. It only avoids adding to it.
- **It comes back immediately** once TCP stops.

The router is Python, so it adds some jitter. TCP throughput showed one 776/1,691 kB/s pair
of samples, which looks like a router stall. One run per phase.

## 7. The Mainline DHT: Kademlia over UDP

Trackers can disappear. The DHT turns every client into a small piece of one global tracker.
It is **Kademlia** (Maymounkov and Mazières, 2002), specialised by BEP 5:

- Every node has a random 160-bit **node id**, in the same space as infohashes.
- The **distance** between two ids is their **XOR**, read as an integer. XOR is symmetric
  (d(a,b) = d(b,a)) and has the *unidirectional* property: for any point and distance there
  is exactly one id at that distance. So all lookups for the same key converge along the same
  paths.
- The peers of torrent X are stored on the ~8 nodes whose ids are closest to X.
- Each node knows many nodes near itself and only a few far away. The routing table is split
  into **k-buckets**: bucket *i* holds up to k = 8 nodes at distance 2^i to 2^(i+1). Seen from
  any node, half the network sits in the farthest bucket, a quarter in the next, and so on. A
  table of about k·log₂N entries reaches anywhere in about log₂N steps, each of which halves
  the distance. In practice each step gains several bits, as the simulation below shows.
- Lookups are **iterative**. The searcher itself asks the closest nodes it knows ("who is
  closer to X?"), keeps the closest answers, and asks again. It stops when the k closest
  nodes it has seen have all answered.

KRPC is bencoded dicts over UDP: `{"t": txid, "y": "q", "q": "find_node", "a": {"id": ...,
"target": ...}}`. There are four queries:

| query | answer | use |
|---|---|---|
| `ping` | `id` | liveness |
| `find_node(target)` | `nodes`: k closest, 26 bytes each (20-byte id + 6-byte address) | routing |
| `get_peers(info_hash)` | `values` (peers, 6 bytes each) or `nodes`, plus a **`token`** | finding a swarm |
| `announce_peer(info_hash, port, token)` | `id` | "I am in this swarm"; the token must come from a recent `get_peers` from the same IP |

The token stops a node from signing up *someone else's* IP for a torrent. Without it, an
attacker could flood a victim with BitTorrent connections. libtorrent's token is the first 4
bytes (`write_token_size = 4`, `node.cpp:62`) of SHA-1(source IP ‖ secret ‖ info_hash)
(`node::generate_token`, `node.cpp:183`). The secret rotates every 5 minutes
(`dht_tracker.cpp:45` → `node::new_write_key`, `node.cpp:238`), and `verify_token`
(`node.cpp:150`) accepts the current and the previous secret. So a token lives 5-10 minutes,
as BEP 5 suggests. If the node's storage is full, it withholds the token (`node.cpp:872`).

libtorrent's choices on top of the paper:

- **k = 8** (`m_table(..., 8, ...)`, `node.cpp:105`). The paper suggests k = 20.
- **Larger far buckets.** With `dht_extended_routing_table` (default on), the four farthest
  buckets hold 16x, 8x, 4x and 2x k, that is 128, 64, 32 and 16 nodes
  (`routing_table::bucket_limit`, `routing_table.cpp:252`). Every lookup's first hop lands
  there, so a richer far bucket shortens lookups.
- **Bucket splitting** as BEP 5 describes. Only the bucket that covers our own id can split
  (`routing_table.cpp:530-560`). A sanity check stops at 50 buckets, with the comment "In
  the wild, we shouldn't see routing tables deeper than 26 or 27".
- **Lookups keep `dht_search_branching` = 5 requests in flight** (`settings_pack.cpp:368`).
  The paper's α is 3. In `traversal_algorithm::add_requests` (`traversal_algorithm.cpp:480`),
  with `dht_aggressive_lookups` (default on), the 5 outstanding requests are kept at the *top*
  of the result list. A node that is slow to answer (a "short timeout") lets one more request go
  out, without being written off yet.
- **BEP 42 node-id restriction.** A node's id must start with 21 bits derived from
  `crc32c(masked IP)`, which makes it harder to pick an id next to a target torrent
  (`verify_id`, `node_id.cpp:165`). The setting `dht_enforce_node_id` (default off,
  `settings_pack.cpp:211`) decides whether
  non-compliant nodes are kept out of the table.
- `distance_exp` (`node_id.cpp:42`) is `159 - count_leading_zeroes(a ^ b)`, the bucket index.

```mermaid
sequenceDiagram
    participant Me as searcher
    participant A as nodes ~2^159 away
    participant B as nodes ~2^150 away
    participant C as closest, ~2^136 away
    Me->>A: get_peers(X) to 3-5 closest known nodes
    A-->>Me: nodes: 8 contacts each, closer to X
    Me->>B: get_peers(X) to the closest unqueried contacts
    B-->>Me: nodes, closer still
    Me->>C: get_peers(X)
    C-->>Me: values: peers of X, plus token
    Note over Me: stop when the 8 closest seen have all answered
    Me->>C: announce_peer(X, port, token) (I did NOT do this step)
```

**Experiment: a simulated Kademlia.** `scripts/kad.py` (88 lines) gives every node a
random 160-bit id. Its table is the *steady state* of BEP 5: for each bucket *b*, up to k
random nodes from the id range at XOR distance 2^b to 2^(b+1) (one contiguous range in
sorted id order, found with `bisect`). Each experiment does 200 random lookups. "Greedy hops"
always follows the single closest contact (α = 1). "Rounds" is the iterative lookup with
α = 3, which stops when the 8 closest have all been queried.

| N | log₂N | greedy hops | rounds (α=3) | RPCs (α=3) | found true closest | contacts per node | non-empty buckets |
|---|---|---|---|---|---|---|---|
| 1,000 | 9.97 | 2.37 | 3.98 | 10.8 | 100% | 62.5 | 10.3 |
| 2,000 | 10.97 | 2.54 | 4.23 | 11.5 | 100% | 70.6 | 11.3 |
| 5,000 | 12.29 | 2.88 | 4.46 | 12.3 | 100% | 81.1 | 12.6 |
| 10,000 | 13.29 | 3.08 | 4.63 | 12.8 | 100% | 89.2 | 13.6 |

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#1f77b4, #d62728, #2ca02c"}}}}%%
xychart-beta
    title "Kademlia lookup cost vs log2 N"
    x-axis "log2 N" [9.97, 10.97, 12.29, 13.29]
    y-axis "count" 0 --> 14
    line [2.37, 2.54, 2.88, 3.08]
    line [3.98, 4.23, 4.46, 4.63]
    line [10.8, 11.5, 12.3, 12.8]
```

Blue is greedy hops, red is rounds with α=3, and green is RPCs with α=3. Findings:

- **Cost grows with log N, slowly.** 10x more nodes added 0.7 greedy hops and 2 RPCs. Greedy
  hops come to about log₂N / 4.3. Each hop gains about 4 bits, not 1, because the next hop
  is the best of 8 random nodes in the right bucket, and the best of 8 is about 3 bits better
  than a random one. That is my reading of the numbers, not a proof.
- **Table size is about k·log₂N.** 89 contacts and 13.6 non-empty buckets at N = 10,000.
  Bucket structure as seen from one node (N = 10,000):

| bucket b (distance 2^b...2^(b+1)) | 159 | 158 | 157 | ... | 151 | 150 | 149 | 148 | 147 |
|---|---|---|---|---|---|---|---|---|---|
| nodes in that range (expected N/2^(160-b)) | 5,000 | 2,500 | 1,250 | ... | 19.5 | 9.8 | 4.9 | 2.4 | 1.2 |
| contacts kept (k=8) | 8 | 8 | 8 | 8 | 8 | 8 | 4 | 0 | 1 |

The node knows 8 out of 5,000 nodes in the far half of the network, and every node there is
in its own neighbourhood of the id space. Coverage is sparse far away and complete nearby.
This is the "routing table becomes more detailed as IDs get closer" of BEP 5.

**Churn.** Next, a fraction of the nodes die and nobody repairs the tables. Dead entries stay
and time out when queried (N = 5,000, 200 lookups from live nodes):

| k | dead | found the true closest live node | RPCs | timeouts | rounds |
|---|---|---|---|---|---|
| 8 | 0% | 100% | 12.4 | 0 | 4.54 |
| 8 | 25% | 100% | 15.6 | 4.0 | 5.80 |
| 8 | 50% | 99.0% | 22.1 | 10.9 | 8.58 |
| 8 | 75% | 84.0% | 38.2 | 28.8 | 14.65 |
| 2 | 25% | 91.5% | 9.1 | 2.2 | 5.04 |
| 2 | 50% | 38.0% | 7.0 | 3.5 | 3.77 |
| 2 | 75% | 6.0% | 4.0 | 2.9 | 2.08 |

The k redundancy is what absorbs churn. With k = 8, even half the network dying silently
costs only extra RPCs and timeouts. With k = 2, lookups quickly end in dead ends. In the real
DHT many nodes are behind NAT or leave within minutes. This is why BEP 5 pings questionable
nodes, keeps replacement lists (libtorrent: `replacements`, `fill_from_replacements`,
`routing_table.cpp:490`), and why the paper prefers old nodes over new ones. Its data shows
that a node that has been up longer is more likely to stay up.

**Experiment: the real Mainline DHT, read-only.** `scripts/krpc.py` (about 80 lines) picks a
random id, pings the well-known bootstrap nodes, then runs an iterative `find_node` (α = 3)
toward a random target. It sent at most 60 queries, never `get_peers` for real content and
never `announce_peer`. Two runs, about 22-23 queries each:

| bootstrap | result |
|---|---|
| `router.bittorrent.com:6881` | timeout (both runs) |
| `router.utorrent.com:6881` | timeout |
| `dht.transmissionbt.com:6881` | answered in 139-222 ms once (`v="JB"`, a Transmission build), timed out once |
| `dht.libtorrent.org:25401` | answered in 158-161 ms, `v="LT\x01\x02"` (libtorrent 1.2), and echoed our public IP in an `ip` field (BEP 42), which I omit here |

Lookup progress in run 2 (the log₂ distance to the target, so smaller is closer):

| round | best distance known | responders this round (client version) |
|---|---|---|
| 0 (bootstrap) | 158 | |
| 1 | 152 | 1 of 3 answered (`LT`) |
| 2 | 148 | 1 of 3 (`UT`) |
| 3 | 142 | 3 of 3 (`LT`, `lt`, `LT`) |
| 4 | 139 | 1 of 3 (`LT`) |
| 5 | 136 | 1 of 3 (`Az`) |
| 6-7 | 136 | 1 of 6, no closer nodes |

- **About 4 bits per round, as in the simulation.** Convergence took 5 rounds.
- **The closest node found was at distance about 2^136,** that is 24 shared prefix bits. If
  N random ids are spread over 2^160, the closest one is about 2^160/N away, so N is about
  2^24, roughly 17 million nodes. That is my estimate from one sample, not a measurement. It
  agrees with libtorrent's comment that real routing tables are 26-27 buckets deep.
- **Most contacts did not answer.** 13 of the 21 `find_node` queries in run 2 timed out (2 s
  timeout), typical of nodes behind NAT or already gone.
- **BEP 42:** 9 of 13 responders in run 1 and 5 of 8 in run 2 had ids that match their IP
  under BEP 42. Compliance is partial, so clients cannot drop non-compliant nodes outright.
- In run 1, the last two rounds returned several *different* ids that shared the same 40-bit
  prefix (`a5f3877293...`) with each other, but only 27 bits with the target (distance
  2^133). A cluster that tight is
  very unlikely by chance (it would need about 2^40 nodes). It looks like one operator
  running many ids, a Sybil setup of the kind DHT crawlers use. That is an inference, and I
  did not investigate further. See [46-bitcoin-ethereum.md](46-bitcoin-ethereum.md) for how
  Bitcoin and Ethereum peer networks deal with Sybil and eclipse attacks. Kademlia's
  defences are weaker: BEP 42 and the preference for long-lived nodes.

Compared with gossip protocols ([66-gossip-swim.md](66-gossip-swim.md)): SWIM and gossip
spread *the same* membership state to every node in O(log N) rounds. Kademlia does the
opposite. No node knows the whole membership. Each node keeps O(log N) contacts arranged so
that any key can be reached in O(log N) steps.

## 8. Magnet links, metadata exchange (BEP 9) and PEX (BEP 11)

A **magnet link** carries only the infohash:
`magnet:?xt=urn:btih:<40 hex>&dn=<name>&tr=<tracker>`. For v2 it is
`xt=urn:btmh:1220<64 hex>` (multihash: 0x12 means SHA-256, 0x20 means 32 bytes). The client
finds peers through the DHT or the `tr` trackers, but it does not yet have the `info` dict.
It gets it from the peers with **`ut_metadata`** (BEP 9), an extension message negotiated in
the BEP 10 handshake. The peer reports `metadata_size` (393 bytes in the capture above). The
client requests the info dict in 16 KiB pieces with `{msg_type: 0, piece: i}`. Answers are
`{msg_type: 1, piece: i, total_size: n}` followed by the raw bytes, or `msg_type: 2` (reject).
libtorrent: `ut_metadata.cpp:215-235` builds these messages. The size check is
`total_size > max_metadata_size` (30 MiB by default; `:513`), and the client sizes its request bitmap as
`ceil(size / 16384)` (`:123`, `:524`). When the buffer is complete, `torrent::set_metadata`
hashes it and compares the result with the infohash from the magnet. A peer cannot hand over
a fake info dict, for the same reason it cannot hand over a fake piece.

**Experiment: start from a magnet link.** The same seed/leecher pair as in section 3, but the
leecher starts from `lt.make_magnet_uri(ti)` and nothing else. The torrent is the 50 MB file
with 16 KiB pieces, so the v1 info dict is 64,077 bytes (3,200 SHA-1 hashes). Decoded
capture (`scripts/wire.py`):

```
magnet:?xt=urn:btih:df8006314ddd1e2aac792e36a61961071d5237b3&dn=random50.bin
seed->leecher   extended ext_id=0 {'m': {... 'ut_metadata': 2 ...}, 'metadata_size': 64077, ...}
leecher->seed   extended ext_id=2 {'msg_type': 0, 'piece': 0}      (x4: pieces 0..3)
seed->leecher   extended ext_id=2 {'msg_type': 1, 'piece': 0, 'total_size': 64077} +16384 raw bytes
seed->leecher   ...piece 3 ... +14925 raw bytes                     (3 x 16384 + 14925 = 64077)
leecher: has_metadata after 0.011 s, whole 50 MB after 0.58 s (loopback)
```

The **hybrid** version (`xt=urn:btih:9f7f...&xt=urn:btmh:1220a06a...`, two infohashes in one
link) shows the v2 path. The metadata (64,196 bytes) carries the v1 `pieces` string and the v2
`pieces root`, but not `piece layers`. So the leecher fetched the 3,200 leaf hashes with BEP 52
`hash request` messages, 512 at a time. Each reply carries Merkle *proof* (uncle) hashes up
to the root it already trusts:

```
leecher->seed HANDSHAKE reserved=...0015 (v2-upgrade bit set) info_hash=9f7fb070... (v1)
seed->leecher HANDSHAKE                                      info_hash=a06a4ca5... (truncated v2: upgraded)
leecher->seed hash_request root=33c3c915.. base_layer=0 index=0    length=512 proof_layers=11
seed->leecher hashes       root=33c3c915.. base_layer=0 index=0    length=512 + 515 hashes (512 + 3 uncles)
leecher->seed hash_request root=33c3c915.. base_layer=0 index=512  length=512 proof_layers=9
seed->leecher hashes       ...                                       + 513 hashes (512 + 1 uncle)
... 7 requests in total, the last one index=3072 length=128
```

Note that the seed answered the v1 handshake with the **truncated v2 infohash**: the
connection was upgraded to v2 on the spot, as the reserved bit `0x10` in byte 7 had offered.
The tree has 4,096 leaf slots (3,200 rounded up to a power of 2), so 12 levels above the
leaves. The first
512-hash slice needs 3 uncles to reach the root. Later slices need only 1, because the
leecher already holds the rest of the path. Hash traffic was 7 messages of about 16.4 kB, 102 kB
of SHA-256 leaf hashes in total. The v1 `pieces` string for the same file is 64 kB. The v2
hashes are fetched on demand, and each slice is checked against the root as it arrives.

**PEX** (`ut_pex`, BEP 11) is gossip about peers. Once a minute, each connection sends the
peers that were added and dropped since the last message, in compact form (`added`,
`added.f` flags, `added6`, `dropped`). libtorrent rate-limits this to one message per 60 s
(`ut_pex.cpp:92`) and at most `max_peer_entries = 100` added peers per message (`:39`). It
lets a swarm keep itself connected after the tracker is gone.

## Things that make BitTorrent special

- **Identity is a hash of the content description.** Peers, trackers and DHT nodes are all
  untrusted. Correctness rests on the infohash and the piece hashes alone, which is the git
  idea ([03-git.md](03-git.md)) applied to a network. v2 makes it per file and per 16 KiB
  block.
- **Downloaders are uploaders.** Rarest-first makes peers hold *different* pieces, and
  tit-for-tat makes them share. In my swarms the seed uploaded only 1.3-1.7 copies of the
  file while 5 peers each got a full copy (2.2-2.4 copies with sequential download).
- **Simple message format, many extensions.** The base protocol has 10 message types. Fast
  (BEP 6), extension negotiation (BEP 10), metadata, PEX, holepunch and v2 hashes were all
  added through 8 reserved bits and one "extended" message id.
- **A congestion controller designed to lose.** LEDBAT/uTP keeps queues near 100 ms and
  gives the link to TCP within seconds. It was BitTorrent's answer to ISPs throttling it, and
  the idea was later standardised as RFC 6817.
- **A DHT of millions of nodes** (my rough estimate from one lookup: about 17 million), in
  use since about 2005 (from memory), with 8-entry buckets and a 4-byte token as its main
  defences. It works because k-redundancy and
  iterative lookups tolerate the heavy churn measured above.

## Where to start reading

1. BEP 3 (`bittorrent.org/beps/bep_0003.html`): the whole original protocol in one page. Then
   BEP 52 for v2, and BEP 5 for the DHT.
2. `src/bt_peer_connection.cpp`: `write_handshake` (`:702`), the `on_*` message handlers
   (`:824-1016`), `write_extensions` (`:2445`).
3. `src/peer_connection.cpp:901` (`picker_options`), then `src/request_blocks.cpp` (the whole
   file is about 300 lines), then `include/libtorrent/aux_/piece_picker.hpp:723` (the
   priority formula) and `src/piece_picker.cpp:1963` (`pick_pieces`).
4. `src/choker.cpp` (281 lines, complete), then `src/session_impl.cpp:4370-4760` for the
   15 s and 30 s rounds.
5. `src/kademlia/node_id.cpp` (XOR, BEP 42), `routing_table.cpp` (`bucket_limit`,
   `add_node_impl`, `split_bucket`), `traversal_algorithm.cpp:480` (`add_requests`),
   `node.cpp:786` (`incoming_request`: ping, find_node, get_peers, announce_peer), and
   `get_peers.cpp`.
6. `src/utp_stream.cpp:3216` (`do_ledbat`), with BEP 29 open next to it.
7. `src/ut_metadata.cpp` and `src/ut_pex.cpp`: complete small extensions, a good template.
8. Maymounkov and Mazières, *Kademlia* (IPTPS 2002), 6 pages. Read section 2 for XOR and
   k-buckets, and the remark on node uptime.
9. To reproduce: `apt install python3-libtorrent`, then
   `lt.create_torrent(fs, 0, flags=lt.create_torrent.v2_only)`, sessions with
   `listen_interfaces='127.0.0.1:70xx'`, a 40-line `http.server` tracker, and
   `tcpdump -i lo` with `out_enc_policy=2` so the stream is readable.

---

[← 69. Tor](69-tor.md) · [Index](README.md) · [71. Passwords and identity →](71-passwords-identity.md)
