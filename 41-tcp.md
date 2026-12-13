# The Linux TCP stack and congestion control: CUBIC vs BBR

Source read: `torvalds/linux` at `6628e7d` (2026-11-01, `Makefile` says 7.4-rc1), sparse:
`net/ipv4` (`tcp_input.c`, `tcp_output.c`, `tcp_timer.c`, `tcp_recovery.c`, `tcp_cong.c`,
`tcp_cubic.c`, `tcp_bbr.c`, `tcp.c`, `tcp_ipv4.c`, `tcp_minisocks.c`, `inet_connection_sock.c`,
`syncookies.c`), `include/net`, and `net/sched` (`sch_fq.c`, `sch_netem.c`). For one comparison I
also fetched `net/ipv4/tcp_input.c` at tag `v6.1`.
Experiments: the VM's own kernel, **Linux 6.1.158** (`CONFIG_HZ=250`), with network namespaces,
**iperf3 3.12**, **tcpdump**, **ss**/**nstat** (iproute2), iptables, and Python 3.11 for small
clients. The kernel was built without most of what the task needed. It has **no `tcp_bbr`**
(`tcp_available_congestion_control` is `reno cubic`, `# CONFIG_TCP_CONG_BBR is not set`, no
`modprobe`, no `/lib/modules`). It also has **no netem, tbf, htb, fq or fq_codel qdisc** (only
`CONFIG_NET_SCH_FIFO`, ingress, `cls_bpf`, `mirred`). So I emulated the link with a
100-line C program between two TUN devices (see "The test link" below). BBR is covered from
the source only. I compared CUBIC with Reno, the other algorithm the kernel has. The VM has 1
CPU shared with other jobs.

## What it is

TCP turns an unreliable packet network into a reliable, ordered byte stream between two
programs. The application calls `write()` and `read()` on a socket. The kernel does the rest: it
cuts the bytes into segments, numbers them, sends them, retransmits lost ones, reorders
out-of-order ones, and slows down when the network or the receiver can't keep up.

The last part is the hard one. There are two separate limits:

- **Flow control** protects the *receiver*. The receiver advertises a **receive window**, the
  number of bytes it has room for.
- **Congestion control** protects the *network*. The sender keeps a **congestion window**
  (`cwnd`), its own guess of how many packets can be in flight without overflowing some router
  queue on the path. Nobody tells the sender this number. It has to infer it from ACKs, losses
  and delay.

Analogy: a highway on-ramp with a traffic light. The receive window is the size of the parking
lot at the destination. The cwnd is the light's timing. Loss-based algorithms (Reno, **CUBIC**,
the Linux default since 2.6.19) speed up the light until cars start crashing (packets are
dropped), then back off. **BBR** (Google, 2016) watches how fast cars actually arrive at the
destination and how long the trip takes when the road is empty, and sends exactly at that rate.
The two models behave very differently when the road has a huge waiting area (a "bloated"
router buffer) or when cars sometimes vanish for reasons unrelated to traffic (random loss).

```mermaid
flowchart TD
    app["Application<br/>write() / send()"] --> sm["tcp_sendmsg_locked<br/>copy into skbs on sk_write_queue<br/>(socket send buffer)"]
    sm --> wx["tcp_write_xmit<br/>pacing? cwnd? receive window?<br/>Nagle? TSO defer? small queues?"]
    wx --> tx["tcp_transmit_skb → ip_queue_xmit"]
    tx --> qd["qdisc (pfifo_fast, fq, netem...)<br/>fq honours skb->tstamp for pacing"]
    qd --> nic["NIC / veth / tun<br/>TSO/GSO splits 64 KB skbs into MSS packets"]
    nic --> net(("network"))
    net --> rx["tcp_v4_rcv → tcp_rcv_established<br/>data into receive queue, send ACK now or delay it"]
    rx --> rapp["Application read() / recv()<br/>tcp_recvmsg, tcp_rcv_space_adjust grows the window"]
    rx -. "ACKs and SACKs" .-> ack["sender: tcp_ack<br/>clean retransmit queue, RTT sample,<br/>loss detection (RACK), cwnd update (CUBIC or BBR)"]
    ack --> wx
    tmr["tcp_timer.c<br/>RTO, TLP probe, delayed ACK, keepalive"] -.-> wx
```

### The test link: netem was missing, so I wrote a tiny one

On a normal kernel you would write `tc qdisc add dev X root netem delay 20ms loss 1% rate
30mbit`. In `sch_netem.c` that is a time-sorted FIFO (`tfifo_enqueue`, `:401`) where each
packet's departure time is `now + latency + jitter`. With `rate`, the delay also gets
`len * NSEC_PER_SEC / q->rate` of serialization time (`:379`). This kernel has no netem, so I wrote
the same model in C (`linkemu.c`, about 100 lines). It opens two TUN devices, moves one into
namespace `tcp-s` (sender, 10.77.1.1) and one into `tcp-r` (receiver, 10.77.2.1), and copies
packets between them. In the data direction it applies a tail-drop FIFO of N bytes, 30 Mbit/s
serialization, random loss and 20 ms of one-way delay. The ACK direction gets only the 20 ms
delay. The namespace and moving-a-device-into-it mechanics are the ones from
[15-containers.md](15-containers.md) (there with a veth pair, here with TUN). Idle ping across it:

```
64 bytes from 10.77.2.1: icmp_seq=1 ttl=127 time=40.3 ms
rtt min/avg/max/mdev = 40.334/40.379/40.414/0.031 ms
```

So the test link is **30 Mbit/s, 40 ms RTT**. Its BDP (bandwidth-delay product, the bytes
"in the pipe") is 30e6 × 0.040 / 8 = **150 KB ≈ 103 full-size packets**. TUN has no
segmentation offload, so TCP sends real 1448-byte segments over it, as on a WAN.

## 1. Connection lifecycle: states, two queues, syncookies, TIME-WAIT

**The idea.** A TCP socket moves through a fixed set of states (`include/net/tcp_states.h`).
The client sends SYN (`SYN_SENT`), the server answers SYN-ACK, and the client's ACK completes the
**three-way handshake**. Closing takes four segments (FIN/ACK each way). The side that sends
the first FIN ends in **TIME-WAIT** and stays there for 60 s
(`#define TCP_TIMEWAIT_LEN (60*HZ)`, `include/net/tcp.h:140`). That way a delayed
packet from the old connection cannot be mistaken for data on a new connection with the same
4-tuple.

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> LISTEN: listen()
    CLOSED --> SYN_SENT: connect() sends SYN
    LISTEN --> SYN_RECV: SYN in, SYN-ACK out<br/>(request_sock, TCP_NEW_SYN_RECV)
    SYN_SENT --> ESTABLISHED: SYN-ACK in, ACK out
    SYN_RECV --> ESTABLISHED: ACK in, child socket<br/>goes to accept queue
    ESTABLISHED --> FIN_WAIT1: close() sends FIN
    ESTABLISHED --> CLOSE_WAIT: FIN in
    FIN_WAIT1 --> FIN_WAIT2: ACK of FIN
    FIN_WAIT2 --> TIME_WAIT: peer FIN in
    CLOSE_WAIT --> LAST_ACK: close() sends FIN
    LAST_ACK --> CLOSED: ACK of FIN
    TIME_WAIT --> CLOSED: 60 s timer
```

**Two queues per listening socket.** A half-open connection (SYN received, SYN-ACK sent) is not
a full socket. It is a small `request_sock` in the state `TCP_NEW_SYN_RECV`, hashed into the
established table. Its count is the **SYN queue** length (`inet_csk_reqsk_queue_len`). When the
final ACK arrives, `tcp_check_req` (`tcp_minisocks.c:687`) creates the real child socket and
puts it on the **accept queue**. There it waits until the application calls `accept()`
(`inet_csk_accept`, `inet_connection_sock.c:651`, takes it off with `reqsk_queue_remove`, `:681`).

Both queues are limited by the `backlog` argument to `listen()` (capped by `somaxconn`). Both
checks use `>`, so the real limit is backlog + 1:

```c
// include/net/inet_connection_sock.h:291
return inet_csk_reqsk_queue_len(sk) > READ_ONCE(sk->sk_max_ack_backlog);
// include/net/sock.h:1104
return READ_ONCE(sk->sk_ack_backlog) > READ_ONCE(sk->sk_max_ack_backlog);
```

`tcp_conn_request` (`tcp_input.c:7671`) runs for every SYN on a listener and checks both:

```c
if (syncookies == 2 || inet_csk_reqsk_queue_is_full(sk)) {
        want_cookie = tcp_syn_flood_action(sk, rsk_ops->slab_name);
        if (!want_cookie)
                goto drop;
}
...
if (sk_acceptq_is_full(sk)) {
        NET_INC_STATS(sock_net(sk), LINUX_MIB_LISTENOVERFLOWS);
        goto drop;
}
```

**Syncookies.** When the SYN queue is full and `net.ipv4.tcp_syncookies=1` (the default),
the server stops storing state. It encodes the connection's key facts (a hash of the 4-tuple and
a secret, a time counter in the top bits, and an MSS index) into the **initial sequence number** of
its SYN-ACK (`syncookies.c`, `COOKIEBITS 24`, `cookie_hash` at `:46`). If the client's ACK comes
back carrying cookie+1, `cookie_v4_check` (`tcp_ipv4.c:1805`) rebuilds the connection from it.
This defeats SYN floods. The costs: most TCP options can't be stored (timestamps can carry a few
bits), and the server cannot retransmit a SYN-ACK it never remembered.

```mermaid
flowchart TD
    syn["SYN arrives at listener<br/>tcp_v4_conn_request → tcp_conn_request"] --> q1{"SYN queue length<br/>> backlog?"}
    q1 -- "no" --> q2{"accept queue<br/>> backlog?"}
    q1 -- "yes" --> ck{"tcp_syncookies?"}
    ck -- "0" --> d1["drop SYN<br/>TCPReqQFullDrop++"]
    ck -- "1 or 2: want_cookie" --> q2
    q2 -- "yes" --> d2["drop SYN<br/>ListenOverflows++ ListenDrops++"]
    q2 -- "no, normal" --> req["request_sock kept in SYN queue<br/>SYN-ACK, retransmitted on a timer"]
    q2 -- "no, want_cookie" --> cookie["SYN-ACK with cookie ISN<br/>request_sock freed, no state<br/>TCPReqQFullDoCookies++"]
    req --> ack["final ACK: tcp_check_req<br/>creates child socket"]
    cookie --> cack["final ACK: cookie_v4_check<br/>rebuilds the connection"]
    ack --> acc["accept queue → accept() returns it"]
    cack --> acc
```

**Experiment: overflowing each queue.** `syn.py` listens on 127.0.0.1:9000 in a fresh
namespace and **never calls `accept()`**. It makes N non-blocking `connect()`s, waits 1.5 s, and
prints `ss` and the `nstat` deltas. In runs B and C an iptables rule drops pure ACKs to port 9000,
so handshakes never complete and the request socks stay in the SYN queue:

```
== A: accept queue overflow, backlog 4, 20 connects, nobody accepts
LISTEN 5      4          127.0.0.1:9000      0.0.0.0:*          # Recv-Q 5 = accept queue, Send-Q 4 = backlog
states: {'LISTEN': 1, 'SYN-SENT': 15, 'ESTAB': 10}
TcpPassiveOpens                 5
TcpExtListenOverflows           30
TcpExtListenDrops               30
== B: handshake ACKs dropped (SYN queue fills), backlog 8, 30 connects, syncookies=1
states: {'LISTEN': 1, 'ESTAB': 30, 'SYN-RECV': 9}
TcpExtSyncookiesSent            21
TcpExtTCPReqQFullDoCookies      21
== C: same, syncookies=0
states: {'LISTEN': 1, 'ESTAB': 9, 'SYN-SENT': 21, 'SYN-RECV': 9}
TcpExtListenDrops               42
TcpExtTCPReqQFullDrop           42
```

- **A:** the accept queue holds **5 = backlog + 1** connections (the `>` check). The other 15
  clients stay in `SYN-SENT`. Their SYNs were dropped, and each was retransmitted once at about
  1 s (initial RTO `TCP_TIMEOUT_INIT = 1*HZ`), so 15 × 2 = **30 ListenOverflows**. ESTAB 10 is
  the 5 client ends plus the 5 queued server children.
- **B:** the SYN queue holds **9 = backlog + 1** request socks (`SYN-RECV`). The remaining **21**
  got cookies, and their clients consider themselves established. With cookies the server
  could serve every client without holding any state for them.
- **C:** the same 21 SYNs are simply dropped (21 originals + 21 retransmits = 42), and those
  clients would keep retransmitting SYNs with exponential backoff (at about 1, 3, 7, 15 s after
  the first one).

**Experiment: TIME-WAIT.** 200 short connections where the server closes first:

```
200 TIME-WAIT sockets
0      0          127.0.0.1:9100    127.0.0.1:35340 timer:(timewait,59sec,0)
TcpExtTW                        200
```

The **server** side (port 9100) holds all 200 TIME-WAITs, because it sent the first FIN. TIME-WAIT
entries are small `inet_timewait_sock`s, not full sockets (`tcp_time_wait`,
`tcp_minisocks.c:326`). They still use up 4-tuples. That is why proxies prefer keepalive
connections to backends ([18-proxies-nginx-envoy-quic.md](18-proxies-nginx-envoy-quic.md) §3
counted 2000 backend connections without upstream keepalive versus 10 with it).

## 2. The send path: send buffer, Nagle, delayed ACK, TSO, pacing

**The idea.** `send()` enters `tcp_sendmsg_locked` (`tcp.c:1119`). It copies user bytes into
`sk_buff`s on the socket's write queue, up to the send buffer limit (`tcp_wmem`, autotuned). If
the buffer is full it sleeps in `sk_stream_wait_memory` (`:1415`), which is where a blocking
`write()` blocks. Then `tcp_push` → `tcp_write_xmit` (`tcp_output.c:3028`) decides what may
leave **now**. For each skb at the head of the queue it checks, in order:

| check | line | what stops sending |
|---|---|---|
| `tcp_pacing_check` | `:3070` | internal pacing: the next departure time `tcp_wstamp_ns` is in the future (only if the CC asked for pacing and there is no fq) |
| `tcp_cwnd_test` | `:3073` | packets in flight ≥ cwnd |
| `tcp_snd_wnd_test` | `:3088` | segment would exceed the peer's receive window |
| `tcp_nagle_test` | `:3094` | a small segment while earlier small data is unacked (Nagle) |
| `tcp_tso_should_defer` | `:3100` | wait a bit to build a bigger TSO packet |
| `tcp_small_queue_check` | `:3115` | "TCP Small Queues": already ~1 ms of data (`pacing_rate >> 10`) sitting in qdisc/NIC |
| `tcp_transmit_skb` | `:3126` | builds the header, hands to IP |

**Nagle's algorithm** (1984) avoids sending many tiny segments. In the kernel it is one
expression:

```c
// tcp_output.c:2290
static bool tcp_nagle_check(bool partial, const struct tcp_sock *tp, int nonagle)
{
        return partial &&
                ((nonagle & TCP_NAGLE_CORK) ||
                 (!nonagle && tp->packets_out && tcp_minshall_check(tp)));
}
```

"Hold a partial (sub-MSS) segment if a previously sent small segment is still unacknowledged"
(Minshall's variant: `snd_sml`, the end of the last small segment, is after `snd_una`).
`TCP_NODELAY` sets `nonagle` and turns the check off.

**Delayed ACK** is on the receive side. Instead of ACKing every segment, the receiver waits up
to `TCP_DELACK_MIN = HZ/25` = 40 ms (`include/net/tcp.h:154`, with `TCP_DELACK_MAX = HZ/5` =
200 ms) hoping to piggyback the ACK on a response. `__tcp_ack_snd_check` (`tcp_input.c:6165`)
ACKs at once only if more than one full frame arrived, in **quickack mode** (the start of a
connection), or when the protocol requires it. Otherwise it calls `tcp_send_delayed_ack`.

Together they deadlock for 40 ms. The client writes a small header, then a small body. The
header goes out. The body is held by Nagle until the header is ACKed. The server will not answer
until it has the body, so it has nothing to piggyback the ACK on, and waits for its delayed-ACK
timer.

**Experiment: write-write-read.** `nagle.py`: one kept-alive loopback connection, 20 requests,
each `send(100 B)`, `send(100 B)`, then `recv` of a 100-byte reply. The server replies once it
has 200 bytes.

```
TCP_NODELAY=0  per-request ms: 0.0 43.8 44.0 43.6 44.4 43.8 44.2 44.0 43.3 44.7 44.1 ...
median 43.98 ms  max 44.72 ms  total 835 ms for 20 requests
TCP_NODELAY=1  per-request ms: 2.0 0.0 0.0 0.0 0.0 0.0 0.0 ...
median 0.01 ms  max 2.02 ms  total 2 ms for 20 requests
```

**4400× slower** per request with Nagle on. The first request is fast because the server is
still in quickack mode. The 44 ms (not 40) is jiffy rounding: with HZ=250 one jiffy is 4 ms,
and the timer fires on a tick (my inference). The tcpdump of request 2 shows the stall:

```
  +0.76 ms  127.0.0.1.40274 > .44167: Flags [P.], seq 201:301      # header goes out
 +44.58 ms  127.0.0.1.44167 > .40274: Flags [.], ack 301           # server's delayed ACK fires
 +44.58 ms  127.0.0.1.40274 > .44167: Flags [P.], seq 301:401      # Nagle releases the body
 +44.63 ms  127.0.0.1.44167 > .40274: Flags [P.], seq 101:201      # response
```

```mermaid
sequenceDiagram
    participant C as Client (Nagle on)
    participant S as Server (delayed ACK)
    C->>S: send header, 100 B (t=0.76 ms)
    Note over C: send body, 100 B<br/>Nagle holds it: small segment unacked
    Note over S: has 100 of 200 bytes, no reply yet<br/>delayed-ACK timer, 40 ms plus a tick
    S->>C: ACK 301 (t=44.58 ms)
    C->>S: body 301 to 401 (t=44.58 ms)
    S->>C: response 100 B (t=44.63 ms)
```

This is the same pitfall as the Python backend behind nginx in
[18-proxies-nginx-envoy-quic.md](18-proxies-nginx-envoy-quic.md) §3. That backend got 227 req/s
over upstream keepalive until Nagle was disabled. There the 40 ms was inferred from the rate.
Here it is measured: 43.98 ms median. nginx itself calls `setsockopt(TCP_NODELAY)` when a
connection enters keepalive (the strace in 18 §1). The other fixes are to coalesce writes
(`writev`, `MSG_MORE`, or `TCP_CORK`, then uncork) so the request leaves as one segment.

**TSO/GSO and autosizing.** The stack builds skbs much larger than one MSS and lets the NIC
(TSO) or the last software layer (GSO) cut them up. `tcp_tso_autosize` (`tcp_output.c:2316`) picks
the size from the pacing rate: about 1 ms of data (`sk_pacing_rate >> sk_pacing_shift`, `:2326`.
The shift defaults to 10, `net/core/sock.c:3881`) plus an allowance that halves for every
512 µs of min RTT. So close peers get 64 KB bursts and distant ones get small ones. **Experiment:** iperf3 over a veth pair (as in
[15-containers.md](15-containers.md)), with tcpdump on the sender's veth:

```
[  5]   0.00-2.00   sec  12.2 GBytes  52.5 Gbits/sec    0             sender
 197058 65160        # count, length: 45 x 1448-byte segments in one skb
  36540 1448
   7831 752
   1920 33632
```

Most packets that tcpdump saw were **65,160-byte** GSO super-packets (45 × MSS). Over the TUN link
every packet was ≤1448 bytes, because TUN offers no segmentation offload unless asked.

**Pacing.** Instead of sending a whole cwnd back-to-back, the sender can spread packets over
the RTT. Since Linux 4.20 TCP uses "earliest departure time": `tcp_update_skb_after_send`
(`tcp_output.c:1502`) advances `tp->tcp_wstamp_ns` by `skb->len * NSEC_PER_SEC / rate` and stamps
the skb. The **fq** qdisc then holds each packet until its `time_to_send`
(`sch_fq.c:343`, `fq_skb_cb(skb)->time_to_send > now + offload_horizon`). Without fq, TCP paces
itself with a per-socket hrtimer, but only if the congestion control asked for it (BBR does:
`cmpxchg(&sk->sk_pacing_status, SK_PACING_NONE, SK_PACING_NEEDED)`, `tcp_bbr.c:1086`). For CUBIC
the kernel still computes a rate (`tcp_update_pacing_rate`, `tcp_input.c:1182`): **200 %** of
cwnd × MSS / srtt in slow start and **120 %** in congestion avoidance. fq uses that rate, and so
do autosizing and TSQ. My `ss` samples match the 120 % rule: cwnd 946, srtt 377.5 ms →
946 × 1448 × 8 / 0.3775 = 29.0 Mbit/s × 1.2 = **34.8 Mbit/s**, and ss printed `pacing_rate 34.8`.
This VM has no fq, so the CUBIC flows below were **not paced**. The slow-start trace shows ten
segments leaving in the same microsecond.

## 3. The receive path: window and autotuning

**The idea.** The receiver advertises `rcv_wnd`, scaled by the window-scale option
(`wscale:7,7` in `ss`, ×128). The window has to be at least the BDP or the sender stalls on
`tcp_snd_wnd_test` no matter what cwnd is. A fixed large buffer per socket wastes memory, so
Linux **autotunes** it ("dynamic right-sizing"). Each time the application reads, `tcp_recvmsg`
calls `tcp_rcv_space_adjust` (`tcp_input.c:987`). Once per measured receiver-side RTT it counts
how many bytes the application consumed during that RTT. If that is more than last time,
`tcp_rcvbuf_grow` (`:938`) sets the window target to twice that (`rcvwin = newval << 1`,
`:954`) and grows `sk_rcvbuf` up to `tcp_rmem[2]`. On this VM `tcp_rmem` is
`4096 131072 6291456` and `tcp_moderate_rcvbuf` is 1.

**Experiment.** Receiver-side `ss -tim` every 0.4 s during a 6 s iperf3 on the 30 Mbit/40 ms
link (times are approximate):

| t | bytes_received | rcv_space (bytes per RTT) | rcv_ssthresh | `skmem rb` (rcvbuf) |
|---|---|---|---|---|
| 0.4 s | 288,189 | 118,736 | 512,524 | 1,718,784 |
| 0.8 s | 1,783,973 | 251,952 | 941,792 | 1,885,888 |
| 1.2 s | 3,276,861 | 405,440 | 1,145,664 | 2,864,640 |
| 2.0–5.6 s | grows 1.5 MB per 0.4 s | 405,440 | 1,431,168–1,432,320 | 2,864,640 |

The buffer grew from the 131,072 default to **2.86 MB in about one second**, then stopped. Once
the sender is cwnd-limited (the 150 KB BDP plus the queue), the bytes per RTT stop growing. The
iperf3 control connection on the same server stayed at `rb131072 rcv_space:14480` all along.
Autotuning is per socket and driven by demand.

## 4. Loss detection: dupacks, SACK, RACK-TLP, and RTO backoff

**The idea.** Every ACK goes through `tcp_ack` (`tcp_input.c:4303`). It processes SACK blocks
(`tcp_sacktag_write_queue`, `:2247`), frees acknowledged skbs (`tcp_clean_rtx_queue`, `:4427`),
takes an RTT sample (`tcp_ack_update_rtt`), then calls `tcp_fastretrans_alert` (`:4451`) for loss
handling and `tcp_cong_control` (`:4467`) for the cwnd. TCP has three ways to find a lost
segment:

1. **Duplicate ACKs (classic fast retransmit).** The receiver re-ACKs the last in-order byte for
   every out-of-order segment. Three duplicates means "lost", so retransmit without waiting for
   a timer. **SACK** (RFC 2018) adds blocks that say which later ranges did arrive, so the
   sender knows exactly which holes to fill.
2. **RACK** (RFC 8985, `tcp_recovery.c`). It works by time, not by count. "A packet is lost if
   some packet sent *later* has been (s)acked" and more than one RTT plus a small reordering
   window has passed since it was sent:

    ```c
    // tcp_recovery.c: the comment above tcp_rack_detect_loss
     * dupthresh: 3 OOO packets delivered (packet count)
     * FACK: sequence delta to highest sacked sequence (sequence space)
     * RACK: sent time delta to the latest delivered packet (time domain)
    ...
    return tp->rack.rtt_us + reo_wnd -
           tcp_stamp_us_delta(tp->tcp_mstamp, tcp_skb_timestamp_us(skb));
    ```

    The reordering window is `min_rtt/4` and grows when DSACKs show spurious retransmits
    (`tcp_rack_reo_wnd`). It is 0 in recovery or when SACKed packets already exceed
    `tp->reordering`. RACK also works for **retransmitted** packets, which dupack counting cannot
    do.
3. **TLP and RTO.** If the *last* packets of a burst are lost there are no later packets to
   produce dupacks or SACKs. The **tail loss probe** (`tcp_schedule_loss_probe`,
   `tcp_output.c:3163`) fires after a probe timeout PTO = 2·srtt (`srtt_us >> 2`, since srtt is
   stored ×8), plus `rto_min` if only one packet is out, capped at the RTO. It resends
   one segment (new data if there is any) to provoke a SACK. If that fails too, the
   **retransmission timeout** fires (`tcp_retransmit_timer`, `tcp_timer.c:536`). The RTO is
   srtt + 4·rttvar, at least 200 ms (`TCP_RTO_MIN = HZ/5`). After each timeout it doubles:

    ```c
    // tcp_timer.c:682
    icsk->icsk_backoff++;
    icsk->icsk_rto = min(icsk->icsk_rto << 1, tcp_rto_max(sk));   // TCP_RTO_MAX = 120 s
    ```

    An RTO also sets cwnd to 1 (`tcp_enter_loss`, `tcp_input.c:2581`) and restarts slow start.
    After `tcp_retries2` (15) timeouts the connection is aborted (`tcp_write_timeout`).

**Version note.** In 7.4-rc1 the decision to enter recovery is RACK-only:

```c
// tcp_input.c:2744 (7.4-rc1)
static bool tcp_time_to_recover(const struct tcp_sock *tp)
{
        /* Has loss detection marked at least one packet lost? */
        return tp->lost_out != 0;
}
```

In v6.1 (the kernel I ran) the same function still had the classic rule as a fallback when RACK
is disabled: `if (!tcp_is_rack(sk) && tcp_dupack_heuristics(tp) > tp->reordering) return true;`.
RACK is the default in both (`tcp_recovery=1`), so the behaviour in my runs is the same. The
dupthresh path has since been removed. Non-SACK (Reno-style) connections use
`tcp_newreno_mark_lost` (`tcp_identify_packet_loss`, `tcp_input.c:3324`).

**Experiment: RTO backoff in a black hole.** A client sends 100 bytes every 100 ms over the
40 ms link. After 2 s, `iptables -I INPUT -p tcp --dport 7000 -j DROP` in the receiver's
namespace silently eats everything. tcpdump on the sender's interface:

```
1793742961.148523 10.77.1.1.60280 > 10.77.2.1.7000: Flags [P.], seq 2001:2101   # first lost segment
1793742961.394887 ... seq 2101:2301      # +0.246 s  TLP: probe with new data (two coalesced writes)
1793742961.642913 ... seq 2001:2301      # +0.248 s  RTO #1
1793742962.146830 ... seq 2001:2301      # +0.504 s  RTO #2
1793742963.138840 ... seq 2001:2301      # +0.992 s
1793742965.123610 ... seq 2001:2301      # +1.985 s
1793742969.187790 ... seq 2001:2301      # +4.064 s
1793742977.123575 ... seq 2001:2301      # +7.936 s
1793742992.994832 ... seq 2001:2301      # +15.871 s
```

and `ss -tin` every 2 s showed `rto:976 backoff:2` → `rto:1952 backoff:3` → `rto:3904
backoff:4` → `rto:7808 backoff:5` → `rto:15616 backoff:6` → `rto:31232 backoff:7`. The base RTO
was 244 ms (`rto:244` in earlier samples: 40 ms srtt plus the 200 ms floor). The gaps double
cleanly: 0.25, 0.50, 0.99, 1.99, 4.06, 7.94, 15.87 s. My reading of the first gap: the TLP fired
at 246 ms, which is the PTO (2 × 40 + 200 = 280 ms) capped at the RTO. After seven timeouts the
connection has been dead for 31 s. With the default `tcp_retries2 = 15` the kernel docs give a
"hypothetical timeout of 924.6 seconds" (`Documentation/networking/ip-sysctl.rst`), so a dead peer
without keepalive can leave a sender retrying for about 15 minutes. Every RTO retransmission
carries `2001:2301`. The lost segment and the probe were merged into one skb
(`tcp_retrans_try_collapse`, `tcp_output.c:3573`). The newer writes waiting behind them are held
back (cwnd is 1 after an RTO, and Nagle applies too).

## 5. Slow start and CUBIC

**Slow start.** A new connection starts with `TCP_INIT_CWND = 10` (`include/net/tcp.h:269`). For
every ACKed packet, cwnd grows by one, so it **doubles every RTT**:

```c
// tcp_cong.c:456
__bpf_kfunc u32 tcp_slow_start(struct tcp_sock *tp, u32 acked)
{
        u32 cwnd = min(tcp_snd_cwnd(tp) + acked, tp->snd_ssthresh);
```

until it reaches `ssthresh`, a loss happens, or (CUBIC) **HyStart** decides the pipe is full.

**Experiment: slow start in tcpdump.** A fresh iperf3 data connection on the 30 Mbit/40 ms link,
counting data packets per 40 ms bin from the SYN:

```
packets per 40ms bin: [1, 10, 20, 40, 80, 111, 82, 104, 107, 105, 103, 105]
```

and at the packet level each returning ACK releases two new segments:

```
  +92.2 ms  10.77.1.1.37930 > 10.77.2.1.5201: Flags [.],  seq 38:1486      # 10 segments, same µs
  ...                                                       seq 13070:14518
 +133.9 ms  10.77.2.1.5201 > 10.77.1.1.37930: Flags [.], ack 1486           # one RTT later
 +133.9 ms  10.77.1.1.37930 > 10.77.2.1.5201: Flags [.],  seq 14518:15966   # 1 ACKed → 2 sent
 +133.9 ms  10.77.1.1.37930 > 10.77.2.1.5201: Flags [P.], seq 15966:17414
```

```mermaid
xychart-beta
    title "Data packets per 40 ms bin, fresh CUBIC flow"
    x-axis ["0-40", "40-80", "80-120", "120-160", "160-200", "200-240", "240-280", "280-320", "320-360"]
    y-axis "packets" 0 --> 120
    bar [1, 10, 20, 40, 80, 111, 82, 104, 107]
```

10 → 20 → 40 → 80, then the link's ceiling (30 Mbit/s × 40 ms / 1500 B ≈ 100 packets per bin).
`nstat` in another run: `TcpExtTCPHystartTrainDetect 1`, `TcpExtTCPHystartTrainCwnd 133`. CUBIC's
HyStart left slow start at **cwnd 133**, close to the 103-packet BDP. It saw a train of closely
spaced ACKs (each ≤ `hystart_ack_delta_us` = 2 ms apart) lasting longer than a threshold based on
min RTT (`tcp_cubic.c:396`). Its other detector fires when the RTT rises more than
`clamp(min_rtt/8, 4 ms, 16 ms)` (`:436`). So HyStart reacts to queueing **before** a loss.

**CUBIC's window function.** After a loss, Reno halves cwnd and adds one packet per RTT, so on
long fat paths it takes thousands of RTTs to refill. CUBIC (Ha, Rhee, Xu 2008, RFC 9438) grows
cwnd as a cubic function of **wall-clock time since the last loss**, independent of RTT:

W(t) = C·(t − K)³ + W_max,   K = ∛(W_max·(1 − β)/C),   C = 0.4, β = 0.7

In the code: `beta = 717` (/1024 = 0.7, `tcp_cubic.c:50`), `bic_scale = 41` and
`cube_rtt_scale = bic_scale * 10` (410/1024 = 0.4, `:524`). The growth happens in
`bictcp_update` (`:211`):

```c
t = (s32)(tcp_jiffies32 - ca->epoch_start);
t += usecs_to_jiffies(ca->delay_min);
...
delta = (cube_rtt_scale * offs * offs * offs) >> (10+3*BICTCP_HZ);   /* c/rtt * (t-K)^3 */
if (t < ca->bic_K) bic_target = ca->bic_origin_point - delta;      /* below origin */
else               bic_target = ca->bic_origin_point + delta;      /* above origin */
if (bic_target > cwnd) ca->cnt = cwnd / (bic_target - cwnd);        /* acks per +1 cwnd */
```

On loss, `cubictcp_recalc_ssthresh` (`:338`) records W_max and returns cwnd × 0.7. **Fast
convergence**: if this loss came at a lower cwnd than the previous one, another flow is probably
taking bandwidth, so W_max is set to cwnd × (1 + β)/2 = cwnd × 0.85, below the loss point. The
curve is concave below W_max: fast at first, then flat near the old maximum, where losses
happened last time. Above W_max it turns convex and probes upward faster and faster. CUBIC also
runs a Reno estimate alongside ("TCP friendliness") and never grows slower than Reno would.

**Experiment: cwnd over time.** `ss -tin` sampled every 0.27 s during 25 s iperf3 runs on the
30 Mbit/40 ms link with a **1.5 MB** bottleneck queue (10× BDP). One sample per second:

```mermaid
xychart-beta
    title "cwnd vs time (s), 1.5 MB queue: pale = CUBIC, dark = Reno"
    x-axis [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24]
    y-axis "cwnd (packets)" 0 --> 1700
    line [220, 320, 455, 593, 693, 827, 961, 1095, 874, 855, 944, 999, 1056, 1094, 824, 802, 850, 897, 920, 933, 941, 945, 945, 945]
    line [1592, 1100, 552, 556, 561, 565, 569, 573, 577, 581, 586, 590, 594, 599, 602, 607, 611, 614, 619, 623, 628, 631, 635, 639]
```

What happened, from the `ssthresh` field:

- **Reno** has no HyStart. Its slow start overshot to **cwnd 1910** (finer sample at 1.28 s).
  The pipe plus queue holds about 103 + 1000 packets, so the queue overflowed and dropped
  **1073 packets** in that run. Then Reno halved twice (ssthresh 1100, then 550) and added
  about one packet per RTT: +87 packets in 21 s at RTT ≈ 0.24 s.
- **CUBIC** exited slow start at 133 (HyStart). Then it grew linearly, about 134 packets/s.
  That is the start-up cap `if (ca->last_max_cwnd == 0 && ca->cnt > 20) ca->cnt = 20; /* increase
  cwnd 5% per RTT */`. On a bloated link the RTT grows in proportion to cwnd, so "5 % per RTT"
  becomes a constant rate: 0.05 × 30 Mbit/s / 12,000 bit ≈ 125 packets/s (my derivation).
- First loss: ssthresh became **808**, so cwnd at the loss was 808 / 0.7 = **1154** = W_max.
  Second loss at a *lower* cwnd: ssthresh **778** → cwnd 1111 < 1154, so fast convergence set
  W_max = 1111 × 1741/2048 = **944**. The flat top at the end of the run is the cubic plateau
  around W_max: **945, 945, 945**.

The measured epoch after the first loss lies within 1–3 % of the formula. W_max = 1154,
start = 808, K = ∛(346/0.4) = 9.53 s, epoch start taken at the first post-recovery sample (9.48 s):

```mermaid
xychart-beta
    title "CUBIC epoch 1: pale = measured cwnd, dark = W(t)"
    x-axis "seconds since start of run" [9.77, 10.30, 10.84, 11.38, 11.91, 12.45, 12.99, 13.60, 14.26]
    y-axis "cwnd (packets)" 800 --> 1160
    line [832, 878, 923, 963, 999, 1030, 1056, 1083, 1105]
    line [843, 893, 939, 979, 1013, 1043, 1069, 1092, 1112]
```

## 6. BBR: a model of the path instead of a reaction to loss

I could not run BBR: it is not built into the VM's kernel (`# CONFIG_TCP_CONG_BBR is not set`),
and there is no module directory. Everything in this section comes from `tcp_bbr.c` (the mainline
code is BBR v1. v2/v3 live in Google's out-of-tree branch, which I did not read) and the
paper cited in its header.

**The idea**, from the comment at the top of the file:

```
 *   On each ACK, update our model of the network path:
 *      bottleneck_bandwidth = windowed_max(delivered / elapsed, 10 round trips)
 *      min_rtt = windowed_min(rtt, 10 seconds)
 *   pacing_rate = pacing_gain * bottleneck_bandwidth
 *   cwnd = max(cwnd_gain * bottleneck_bandwidth * min_rtt, 4)
 *
 * The core algorithm does not react directly to packet losses or delays,
```

- **Bandwidth**: every ACK yields a delivery-rate sample. `tcp_rate_skb_sent` in `tcp_output.c`
  snapshots `delivered` and a timestamp in each skb, and `tcp_rate_gen` (`tcp_input.c:1751`)
  turns the ACKed ones into a `rate_sample`. Older kernels have this in `tcp_rate.c`. In this
  tree it was folded into those two files. `bbr_update_bw` (`:769`) computes
  `bw = rs->delivered * BW_UNIT / rs->interval_us` and feeds it into a running max over
  `bbr_bw_rtts = CYCLE_LEN + 2 = 10` round trips (`minmax_running_max`). App-limited samples are
  ignored unless they are higher than the current max.
- **Min RTT**: `bbr_update_min_rtt` (`:949`) keeps the lowest RTT seen in `bbr_min_rtt_win_sec =
  10` s. If it has not been refreshed for 10 s, BBR enters **PROBE_RTT** and cuts inflight to 4
  packets for at least `bbr_probe_rtt_mode_ms = 200` ms so the queue drains and the true
  propagation delay shows.
- **Output**: `bbr_main` (`:1035`) calls `bbr_update_model`, then `bbr_set_pacing_rate` and
  `bbr_set_cwnd`. The pacing rate is the main control. cwnd is only a cap at
  `bbr_cwnd_gain = 2` × BDP (`bbr_bdp`, `:368`), to tolerate delayed and stretched ACKs.

```mermaid
stateDiagram-v2
    state "PROBE_BW: 8-phase gain cycle<br/>1.25, 0.75, then 1.0 six times" as PROBE_BW
    state "PROBE_RTT: cwnd 4 packets<br/>for at least 200 ms" as PROBE_RTT
    [*] --> STARTUP
    STARTUP --> DRAIN: bw grew less than 25 percent<br/>for 3 rounds
    DRAIN --> PROBE_BW: inflight at or below 1 BDP
    PROBE_BW --> PROBE_RTT: min_rtt not refreshed in 10 s
    STARTUP --> PROBE_RTT: min_rtt not refreshed
    PROBE_RTT --> PROBE_BW: pipe was full
    PROBE_RTT --> STARTUP: pipe not full yet
```

The gains (`tcp_bbr.c:155`–`:171`):

| state | pacing_gain | cwnd_gain | purpose |
|---|---|---|---|
| STARTUP | `2885/1000 + 1` ≈ 2.89 (2/ln 2) | 2.89 | double the sending rate each RTT, like slow start but paced |
| DRAIN | 1/2.89 ≈ 0.35 | 2.89 | empty the queue STARTUP built, in about one round |
| PROBE_BW | cycle `5/4, 3/4, 1, 1, 1, 1, 1, 1` | 2 | one RTT at 1.25× to look for more bandwidth, one at 0.75× to drain what that added, six at 1.0× |
| PROBE_RTT | 1 | cwnd = 4 packets | measure the empty-queue RTT |

STARTUP ends when the bandwidth estimate fails to grow by `bbr_full_bw_thresh = 5/4` for
`bbr_full_bw_cnt = 3` rounds (`:180`–`:182`, `bbr_check_full_bw_reached`, `:881`). The start of
the PROBE_BW cycle is randomized (`get_random_u32_below(bbr_cycle_rand)`, `:630`) so competing
flows do not probe in lockstep. Loss affects BBR in only two places. Recovery limits the cwnd
for one round (packet conservation). And the "long-term" policer detector (`bbr_lt_bw_sampling`,
`:696`) only engages when the loss rate exceeds `bbr_lt_loss_thresh = 50` / 256 ≈ **20 %**
(`:188`, `:750`).

## 7. Under loss and bufferbloat: why the models behave differently

**Experiment: throughput vs random loss.** iperf3, 20 s per run, one run each, 30 Mbit/s,
40 ms, 150 KB (1 BDP) queue, loss applied to data packets only:

| loss | CUBIC Mbit/s (retrans) | Reno Mbit/s (retrans) | Mathis bound 1.22·MSS/(RTT·√p) |
|---|---|---|---|
| 0 % | **28.65** (51) | **28.64** (209) | — (goodput ceiling ≈ 30 × 1448/1500 = 28.96) |
| 0.1 % | **14.98** (19) | **14.00** (224) | 11.2 |
| 1 % | **3.29** (58) | **3.40** (62) | 3.5 |

A loss rate of 1 in 1000 halves a loss-based TCP, and 1 in 100 leaves about 11 %. At 1 % both
algorithms land on the Mathis et al. 1997 formula for Reno (3.5 Mbit/s with a 1448-byte MSS and
40 ms). CUBIC gains little here. With a 103-packet BDP and frequent losses it spends its time in
the "TCP-friendly" region, where it behaves like Reno with β = 0.7 (my reading of
`tcp_friendliness`, `:296`–`:313`, not instrumented). Reno at 0.1 % also lost 206 packets to
queue overflow from its slow-start overshoot.

What BBR would do (inference from the code, **not measured here**): random loss does not enter
its model. A 1 % loss rate costs the 1 % of retransmitted bytes, and the pacing rate stays at the
measured bottleneck bandwidth, because loss stays below the 20 % policer threshold. Google's
paper reports this robustness to random loss as a main motivation. The flip side is that BBR v1
keeps sending into a shallow buffer that is overflowing, which is unfair to competing CUBIC flows
and is what BBRv2/v3 changed (from the published BBR discussions, not from this code).

**Experiment: bufferbloat.** The same link with a ping every 200 ms from the sender's namespace
during a 25 s iperf3 upload, at three bottleneck queue sizes. Idle RTT was 40.3–40.5 ms in every
run.

| queue | CC | throughput | retrans | ping under load: median / p90 / max |
|---|---|---|---|---|
| 1.5 MB (10 BDP) | CUBIC | 28.79 Mbit/s | 68 | **357.5** / 423.0 / 469.0 ms |
| 1.5 MB | Reno | 28.79 Mbit/s | 1073 | **238.5** / 256.0 / 440.0 ms |
| 150 KB (1 BDP) | CUBIC | 28.75 Mbit/s | 41 | **71.4** / 78.8 / 91.6 ms |
| 150 KB | Reno | 28.68 Mbit/s | 209 | **61.4** / 76.7 / 96.2 ms |
| 30 KB (0.2 BDP) | CUBIC | 22.04 Mbit/s | 332 | **40.6** / 44.4 / 49.6 ms |

```mermaid
xychart-beta
    title "Median ping RTT (ms) during a bulk upload, 40 ms base"
    x-axis ["CUBIC 1.5 MB", "Reno 1.5 MB", "CUBIC 150 KB", "Reno 150 KB", "CUBIC 30 KB", "idle"]
    y-axis "ms" 0 --> 400
    bar [357.5, 238.5, 71.4, 61.4, 40.6, 40.4]
```

A loss-based algorithm only stops growing when the queue overflows, so **it keeps the bottleneck
buffer full**. With 1.5 MB of buffer, every other packet sharing that link (the ping, a DNS
lookup, a video call) waits about 320 ms behind it. The throughput is the same as with a 150 KB
queue. The extra buffer bought nothing except delay. That is bufferbloat. CUBIC did *worse* than
Reno here, because its plateau is designed to sit near W_max, the cwnd where the queue last
overflowed. At cwnd 945, about 840 packets are queued: 840 × 1500 B / 3.75 MB/s = 336 ms, and ss
reported `rtt:377.5` (336 + 40, close). Reno halves and then creeps back, so it spends more time
with a partly empty queue. Shrinking the buffer to 0.2 BDP fixes latency (40.6 ms) but costs
throughput (22 Mbit/s): a loss-based flow needs about 1 BDP of buffer to keep the link busy
after halving.

BBR's answer (inference from the code, not measured): it targets inflight ≈ 1 BDP (pacing at
1.0× bw with min_rtt as the RTT), with a hard cap of 2 BDP (`bbr_cwnd_gain`). So on the 1.5 MB
link it would queue at most about 150 KB, which is roughly 40 ms extra, whatever the buffer
size. It drains that queue in DRAIN and in every 0.75× phase, and PROBE_RTT empties it every
10 s. The other answer is a smarter queue (fq_codel or CAKE on the router), which this kernel
also lacks.

## Things that make the Linux TCP stack special

- **Congestion control is a plug-in.** `struct tcp_congestion_ops` (`ssthresh`, `cong_avoid`,
  `cong_control`, `pkts_acked`...) is a vtable, chosen per socket with
  `setsockopt(TCP_CONGESTION)`, per namespace, or globally. CUBIC fills in `cong_avoid`, and BBR
  replaces the whole `cong_control`. The `__bpf_kfunc` markers in `tcp_cubic.c` and `tcp_bbr.c`
  exist because the same ops can be written in BPF via `struct_ops`
  ([06-ebpf.md](06-ebpf.md)). This VM has `/sys/kernel/btf/vmlinux`, so that route would work
  here even without the module.
- **Time-based loss detection.** RACK-TLP replaced "three dupacks" with "sent earlier than
  something already delivered, by more than an RTT plus slack". In 7.4-rc1 the dupack threshold
  is gone from `tcp_time_to_recover`.
- **Measured numbers from this VM.** The accept queue and the SYN queue each hold backlog + 1.
  Syncookies took over the 21 connections the SYN queue couldn't hold. Nagle plus delayed ACK
  cost 44 ms per request. RTO backoff doubled from 0.25 s to 15.9 s. Slow start went 10, 20, 40,
  80 packets per RTT. HyStart left at cwnd 133 where Reno overshot to 1910. CUBIC's plateau
  landed on the fast-convergence W_max (944) to within one packet.
- **Pacing moved into TCP.** Earliest-departure-time stamps (`tcp_wstamp_ns`) plus fq or the
  internal hrtimer replace bursts of a whole cwnd. TSO autosizing and TCP Small Queues use the
  same `sk_pacing_rate` to keep about 1 ms of data below the socket. QUIC
  ([18-proxies-nginx-envoy-quic.md](18-proxies-nginx-envoy-quic.md) §7) moves all of this,
  including loss recovery and congestion control, into user space over UDP. TLS 1.3 on top of
  TCP ([40-tls13.md](40-tls13.md)) adds its own round trip that QUIC merges into the transport
  handshake.
- **Loss-based CC keeps the buffer full.** Here that meant 357 ms of queueing at the same
  throughput as 71 ms. That one measurement is the case for BBR, and for AQM like fq_codel.

## Where to start reading

1. `net/ipv4/tcp_output.c` → `tcp_write_xmit` (`:3028`): every reason TCP does not send. Then
   `tcp_nagle_check` (`:2290`), `tcp_tso_autosize` (`:2326`), `tcp_small_queue_check` (`:2921`),
   `tcp_schedule_loss_probe` (`:3163`).
2. `net/ipv4/tcp_input.c` → `tcp_ack` (`:4303`), `tcp_fastretrans_alert` (`:3355`),
   `tcp_rcv_space_adjust` (`:987`), `__tcp_ack_snd_check` (`:6165`), `tcp_conn_request`
   (`:7671`). Then `tcp_recovery.c` (162 lines, all of RACK).
3. `net/ipv4/tcp_timer.c` → `tcp_retransmit_timer` (`:536`) and `tcp_write_timeout` (`:243`).
4. `net/ipv4/tcp_cubic.c` (562 lines): `bictcp_update` (`:211`), `hystart_update` (`:383`).
   Then `net/ipv4/tcp_bbr.c`. Its 60-line header comment is the best short description of BBR.
5. `net/sched/sch_fq.c` (`time_to_send`, flow throttling) and `net/sched/sch_netem.c`
   (`netem_enqueue`, `:459`) for the qdisc side.
6. Try it (on a kernel with netem and fq; here I used a TUN emulator instead):
   ```bash
   cat /proc/sys/net/ipv4/tcp_available_congestion_control
   sudo ip netns add a; sudo ip netns add b
   sudo ip link add va netns a type veth peer name vb netns b
   sudo ip -n a addr add 10.9.0.1/24 dev va; sudo ip -n b addr add 10.9.0.2/24 dev vb
   sudo ip -n a link set va up; sudo ip -n b link set vb up
   sudo ip netns exec a tc qdisc add dev va root netem delay 40ms rate 30mbit limit 1000 loss 0.1%
   sudo ip netns exec b iperf3 -s -D; sudo ip netns exec a iperf3 -c 10.9.0.2 -C bbr -t 20
   sudo ip netns exec a ss -tin dst 10.9.0.2          # cwnd, rtt, pacing_rate, delivery_rate, bbr:(...)
   sudo ip netns exec a nstat | grep -iE 'hystart|retrans|listen|cookie'
   sudo ip netns del a; sudo ip netns del b
   ```

---

[← 40. TLS 1.3](40-tls13.md) · [Index](README.md) · [42. DNS and BGP →](42-dns-bgp.md)
