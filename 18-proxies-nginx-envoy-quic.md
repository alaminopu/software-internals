# Proxies and modern transport: nginx, Envoy, QUIC/HTTP3

Source read: `nginx/nginx` at `67290bf` (2026-10-28, version 1.31.9 in `src/core/nginx.h`),
`envoyproxy/envoy` at `70f8a44` (2026-11-03, sparse: `source/server`, `source/common/{event,http,
thread_local,upstream,router,listener_manager,network}`, `docs/root/intro/arch_overview`), and the
RFC texts 9000 (QUIC transport), 9001 (QUIC + TLS), 9114 (HTTP/3) from rfc-editor.org.
Experiments: **nginx 1.22.1** from Debian apt (`nginx-light`, built `--with-debug`), on ports
18080/18082; **Envoy 1.40.2** prebuilt release binary (`envoy-1.40.2-linux-x86_64` from GitHub
releases, sha256 checked against `checksums.txt.asc`); load from **wrk 4.1.0** and **ab 2.3**;
`strace 6.1`; a tiny Python 3.11 `http.server` backend; **aioquic 1.7.2** (pip, in a venv) as an
HTTP/3 client against `cloudflare-quic.com`. The VM has 1 CPU shared with other jobs, so
requests/second numbers are noisy. CPU-per-request numbers are much steadier, and I lean on those.
The apt nginx is older than the source, and some defaults changed in between. I say where.

## What it is

A **reverse proxy** sits between clients and your application servers. Clients connect to the
proxy. The proxy picks a backend, forwards the request, and copies the response back. On the way
it can terminate TLS, serve static files, balance load, retry, rate-limit, add headers, and
collect metrics. nginx and Envoy are the two most common open-source ones.

Analogy: a hotel front desk. Guests (clients) never walk into the kitchen (backends). The desk
takes the order, sends it to a free cook, and brings the plate back. A good desk keeps a few
phone lines to the kitchen open all the time instead of dialing again for each order. That is
**upstream keepalive**, and it comes up again and again below.

Both proxies are built the same way at the bottom: **a small fixed number of threads or processes,
each running a non-blocking event loop over `epoll`**. One loop can hold tens of thousands of idle
connections because an idle connection costs only memory, not a thread. They differ above that:

- **nginx** (2004) uses **processes**: one master and N worker processes. A request walks through
  a fixed list of **phases**, and modules hook into them. Configuration is a file. To change it you
  reload, and the master starts new workers.
- **Envoy** (2016) uses **threads** in one process: one main thread and N workers. A connection
  passes through a **filter chain**, and HTTP is one filter (the HTTP connection manager) with its
  own chain of HTTP filters inside. Configuration can be streamed live from a control plane
  (**xDS**), and the binary itself can be replaced without dropping traffic (**hot restart**).
- **QUIC** is the transport under **HTTP/3**. It moves the TCP jobs (reliability, ordering, flow
  control) into user space on top of UDP. It runs many independent streams in one connection, so
  one lost packet does not stall the other streams. It merges the transport handshake with TLS 1.3
  (1 round trip, or 0 on resumption), and it names connections by **connection IDs** instead of
  by IP and port.

```mermaid
flowchart TD
    c["Clients<br/>HTTP/1.1, HTTP/2 over TCP+TLS<br/>HTTP/3 over QUIC/UDP"] --> lst["Proxy listener<br/>accept4 or recvmsg"]
    lst --> loop["Worker event loop<br/>epoll_wait, one per process or thread"]
    loop --> logic["Request logic<br/>nginx: phases and modules<br/>Envoy: network filters, HCM, HTTP filters"]
    logic --> lb["Pick a backend<br/>upstream block or cluster plus load balancer"]
    lb --> pool["Connection pool to that backend<br/>reuse an idle keepalive connection"]
    pool --> be[("Backends")]
    cfg["Config<br/>nginx: file plus reload signal<br/>Envoy: file or xDS stream"] -.-> logic
    cfg -.-> lb
```

## 1. nginx: one master, N workers, one epoll loop each

**The idea.** The master process reads the config, opens the listening sockets, and then
`fork()`s the worker processes. After that the master does no network work. It sits in
`sigsuspend()` and reacts to signals: `HUP` means reload, `QUIT` means graceful stop, and
`SIGCHLD` means a worker died and needs restarting. Each worker inherits the listen sockets and
runs a loop forever. One iteration of that loop is `ngx_process_events_and_timers()`.

Evidence from the source:

- The master loop: `ngx_master_process_cycle` (`src/os/unix/ngx_process_cycle.c:74`) calls
  `ngx_start_worker_processes` (`:130`) and then waits in `sigsuspend(&set);` (`:163`). On
  reload (`if (ngx_reconfigure)`, `:233`) it starts a fresh set of workers (`:237`) and tells
  the old ones to quit.
- The worker loop: `ngx_worker_process_cycle` (`:729`) is `for ( ;; ) { ...
  ngx_process_events_and_timers(cycle); ... }` (`:751`).
- One iteration (`src/event/ngx_event.c:195`):
    1. find the nearest timer (`ngx_event_find_timer`) and use it as the `epoll_wait` timeout;
    2. if the accept mutex is in use, try to take it (`:219`–`:240`);
    3. `ngx_process_events(cycle, timer, flags)` (`:248`), which on Linux is
       `ngx_epoll_process_events` → `epoll_wait(ep, event_list, (int) nevents, timer)`
       (`src/event/modules/ngx_epoll_module.c:800`), and then calls `rev->handler(rev)` for each
       ready socket (`:901`);
    4. run posted accept events, release the mutex, expire timers (`ngx_event_expire_timers`,
       `:261`), and run the other posted events (`:263`).
- Sockets are added as **edge-triggered**:
  `ee.events = EPOLLIN|EPOLLOUT|EPOLLET|EPOLLRDHUP;` (`ngx_epoll_module.c:705`). So a handler
  must read until `EAGAIN`, because epoll will not report the same data twice.
- **Who accepts?** In current nginx `accept_mutex` is off by default
  (`ngx_conf_init_value(ecf->accept_mutex, 0);`, `ngx_event.c:1339`). With more than one worker
  on epoll, the listen socket is registered with `EPOLLEXCLUSIVE` (`ngx_event.c:891`–`:898`).
  The kernel then wakes only one waiting worker per new connection, which avoids the
  "thundering herd". With `listen ... reuseport` each worker gets its own socket and the kernel
  hashes connections between them (`:877`).
- A stale-event guard: if a handler closes fd 7 and accepts a new fd 7 in the same batch, a
  later event in the batch might be for the old connection. nginx keeps an `instance` bit in
  the pointer stored in `epoll_event.data` and skips the event when the bit does not match
  ("the stale event from a file descriptor that was just closed in this iteration",
  `ngx_epoll_module.c:844`).

```mermaid
flowchart TD
    m["master process<br/>reads config, binds 127.0.0.1:18080<br/>then waits in sigsuspend"] -- "fork" --> w1["worker 1"]
    m -- "fork" --> w2["worker 2"]
    sig["nginx -s reload = SIGHUP"] --> m
    m -. "reload: start new workers,<br/>send QUIT to old ones" .-> w2
    w1 --> it["ngx_process_events_and_timers"]
    it --> ew["epoll_wait, timeout = nearest timer"]
    ew --> h["for each ready fd:<br/>listen fd: ngx_event_accept, then accept4<br/>client fd: read, HTTP state machine, write"]
    h --> tm["expire timers<br/>client_header_timeout, keepalive_timeout"]
    tm --> it
```

**Experiment: processes and reload.** With `worker_processes 1` the process list was:

```
  46141       1 nginx: master process /usr/sbin/nginx -c /tmp/proxies-exp/n1.conf ...
  46143   46141 nginx: worker process
```

After changing the config to 2 workers and sending `nginx -s reload`, the master kept PID 46141.
The old worker 46143 was gone, and two new workers appeared (49256, 49257). That is the reload
model: workers are disposable, and the master survives.

**Experiment: strace one worker.** I ran `strace -tt -p <worker>` and sent two requests: a 1 MiB
file over a fresh connection, then a 138-byte file with `Connection: close`. Trimmed output:

```
18:05:42.965510 epoll_wait(11, [{events=EPOLLIN, ...}], 512, -1) = 1          # listen fd ready
18:05:43.664814 accept4(4, {... sin_port=htons(42142) ...}, SOCK_NONBLOCK) = 3
18:05:43.665987 epoll_ctl(11, EPOLL_CTL_ADD, 3, {events=EPOLLIN|EPOLLRDHUP|EPOLLET, ...}) = 0
18:05:43.666012 epoll_wait(11, [...], 512, 60000) = 1                          # client_header_timeout 60s
18:05:43.666027 recvfrom(3, "GET /1m.bin HTTP/1.1\r\nHost: 127."..., 1024, 0, NULL, NULL) = 85
18:05:43.666120 openat(AT_FDCWD, "/tmp/proxies-exp/www/1m.bin", O_RDONLY|O_NONBLOCK) = 6
18:05:43.666409 writev(3, [{iov_base="HTTP/1.1 200 OK\r\nServer: nginx/1"..., iov_len=246}], 1) = 246
18:05:43.666442 sendfile(3, 6, [0] => [1048576], 1048576) = 1048576            # body: kernel copies file to socket
18:05:43.669423 close(6) = 0
18:05:43.669449 setsockopt(3, SOL_TCP, TCP_NODELAY, [1], 4) = 0                # entering keepalive state
18:05:43.669463 epoll_wait(11, [{events=EPOLLIN|EPOLLRDHUP, ...}], 512, 75000) = 1   # keepalive_timeout 75s
18:05:43.669600 recvfrom(3, "", 1024, 0, NULL, NULL) = 0                       # client closed
18:05:43.669619 close(3) = 0
```

Each `epoll_wait` timeout is the nearest timer. It is `-1` (forever) when nothing is pending,
`60000` while waiting for request headers, and `75000` while a keepalive connection is idle.
Those match the defaults in `ngx_http_core_module.c`: `client_header_timeout` 60000 (`:3627`)
and `keepalive_timeout` 75000 (`:3989`). The headers go out with one `writev`, and the body goes
with `sendfile`. The file bytes never enter nginx's memory.

**Experiment: keepalive and worker count.** `wrk -t1 -c50 -d3s` against a 138-byte static file,
alternating keepalive (the default) with `-H 'Connection: close'`, 6 rounds, on two nginx
instances: 1 worker (port 18080) and 2 workers (port 18082). Requests/second varied a lot
between rounds (the 1-worker keepalive runs went from 10,757 to 65,159), because other jobs were
using the CPU. The medians were:

| | keepalive | Connection: close |
|---|---|---|
| 1 worker | 36,656 req/s | 16,012 req/s |
| 2 workers | 36,473 req/s | 13,339 req/s |

A steadier measure is **worker CPU time per request**. I read `utime+stime` from
`/proc/<worker>/stat` before and after `ab -n 20000 -c 50` (with and without `-k`), 3 rounds.
The results were very stable: 7–8 µs with keepalive and 13–14 µs with close, in every round,
for both worker counts. The close case spends most of its extra time in the kernel (sys
160–200 ms against 80–110 ms per 20k requests): accept, TCP setup and teardown, and the
`epoll_ctl` add and remove for every connection.

```mermaid
xychart-beta
    title "nginx worker CPU per request, 138 B file (median of 3 ab runs)"
    x-axis ["1 worker keepalive", "1 worker close", "2 workers keepalive", "2 workers close"]
    y-axis "microseconds per request" 0 --> 16
    bar [7, 13, 7, 13]
```

So **keepalive roughly halves the proxy's CPU cost per small request**, and requests/second
showed about 2.3–2.7× more throughput. A second worker did nothing for throughput on 1 CPU,
which is expected: there is no second core to run it on. The kernel did split the work evenly,
though. During one `ab` run against the 2-worker instance, the workers used 14 and 15 CPU ticks.
On a multi-core machine this even split is what makes `worker_processes auto` scale (inferred,
not measured here).

## 2. nginx: the phase engine

**The idea.** nginx does not run one big handler per request. At startup it builds a flat array
of **phase handlers**, and every request walks that array with an index (`r->phase_handler`).
Modules register in one of 11 phases (`src/http/ngx_http_core_module.h:111`–`:128`):

| phase | what happens there | modules that register (file:line) |
|---|---|---|
| POST_READ | right after headers are read | realip (`modules/ngx_http_realip_module.c:526`) |
| SERVER_REWRITE | `rewrite` at server level | rewrite |
| FIND_CONFIG | pick the `location` (core only) | `ngx_http_core_find_config_phase` |
| REWRITE | `rewrite` in the location | rewrite (`modules/ngx_http_rewrite_module.c:286`) |
| POST_REWRITE | if the URI changed, jump back to FIND_CONFIG | core |
| PREACCESS | limits | limit_req (`:1094`), limit_conn (`:766`) |
| ACCESS | allow/deny, auth | access (`:455`), auth_basic (`:398`), auth_request (`:351`) |
| POST_ACCESS | apply `satisfy any/all` | core |
| PRECONTENT | `try_files`, `mirror` | try_files (`:411`), mirror (`:256`) |
| CONTENT | produce the response | index, autoindex, static (`:289`), or the location's handler |
| LOG | write the access log | log (`modules/ngx_http_log_module.c:2016`) |

Each array entry has a **checker** (a core function that knows the phase rules) and a **handler**
(the module function). The whole engine is 10 lines
(`src/http/ngx_http_core_module.c:894`):

```c
while (ph[r->phase_handler].checker) {
    rc = ph[r->phase_handler].checker(r, &ph[r->phase_handler]);
    if (rc == NGX_OK) {
        return;
    }
}
```

A checker returns `NGX_OK` to say "stop for now". That happens when the request has to wait for
something (a client body, a subrequest, an upstream response). The engine then simply returns to
the event loop, and later an event calls `ngx_http_core_run_phases` again with the same index.
This is how a single-threaded worker can have thousands of half-finished requests.

The CONTENT phase has a shortcut. If the location has its own handler (`proxy_pass` sets
`clcf->handler = ngx_http_proxy_handler`, `modules/ngx_http_proxy_module.c:4397`), the checker
calls `r->content_handler` directly and skips the list (`ngx_http_core_module.c:1309`).

```mermaid
flowchart LR
    subgraph A ["Pick the location"]
        direction TB
        req["request headers parsed"] --> pr["0 POST_READ<br/>realip"]
        pr --> sr["1 SERVER_REWRITE"]
        sr --> fc["2 FIND_CONFIG<br/>choose location"]
        fc --> rw["3 REWRITE"]
        rw --> prw{"4 POST_REWRITE<br/>URI changed?"}
        prw -- "yes" --> fc
    end
    subgraph B ["Check the request"]
        direction TB
        pa["5-7 PREACCESS<br/>limit_req, limit_conn"] --> ac["8-10 ACCESS<br/>allow/deny, auth_basic"]
        ac --> pac["11 POST_ACCESS<br/>satisfy any/all"]
        pac --> pc["12-13 PRECONTENT<br/>try_files, mirror"]
    end
    subgraph C ["Produce the response"]
        direction TB
        ct{"CONTENT"} -- "location handler<br/>e.g. proxy_pass" --> up["ngx_http_proxy_handler<br/>then the upstream module"]
        ct -- "no handler" --> st["14-19: index, autoindex,<br/>..., static: sendfile"]
        up --> lg["LOG"]
        st --> lg
    end
    A -- "URI settled" --> B
    B --> C
```

**Experiment: watch the phases.** The Debian binary is built `--with-debug`, so
`error_log ... debug;` prints every checker call. One static request and one proxied request on a
keepalive connection (trimmed):

```
http request line: "GET /small.txt HTTP/1.1"
generic phase: 0
rewrite phase: 1
rewrite phase: 3
post rewrite phase: 4
generic phase: 5 ... generic phase: 7
access phase: 8 ... access phase: 10
post access phase: 11
generic phase: 12
generic phase: 13
content phase: 14 ... content phase: 19
sendfile: @0 138
http finalize request: 0, "/small.txt?" a:1, c:1
set http keepalive handler
http request line: "GET /proxy/hi HTTP/1.1"
generic phase: 0 ... generic phase: 13            (same walk)
get keepalive peer
connect to 127.0.0.1:9101, fd:9 #3
http upstream request: "/proxy/hi?"
free keepalive peer: saving connection 00007FC907BC22E0
```

Index 2 (FIND_CONFIG) logs "using configuration" instead of "phase: 2". For the static file, six
content handlers ran in turn (14–19), and the last one was the static module, which called
`sendfile`. For `/proxy/` there are no "content phase" lines at all: the shortcut sent the
request straight to the proxy handler.

## 3. nginx: the upstream module and the keepalive pool

**The idea.** `ngx_http_upstream.c` is a generic state machine: "connect to a peer, send a
request, read a response header, then stream the body back". Protocol modules plug in callbacks.
`proxy` builds an HTTP request, and `fastcgi`, `uwsgi`, `scgi` and `grpc` build their own
formats. The proxy handler sets `u->create_request = ngx_http_proxy_create_request`
(`modules/ngx_http_proxy_module.c:931`), reads the client body, and then calls
`ngx_http_upstream_init` (`:970`). The main steps in `src/http/ngx_http_upstream.c`:
`ngx_http_upstream_init_request` (`:593`), `ngx_http_upstream_connect` (`:1579`, which calls
`ngx_event_connect_peer`, `:1606`), `ngx_http_upstream_send_request` (`:2170`),
`ngx_http_upstream_process_header` (`:2467`), `ngx_http_upstream_send_response` (`:3289`), and,
on failure, `ngx_http_upstream_next` (`:4613`), which tries the next server.

The upstream socket is just another fd in the same worker's epoll set. While a backend thinks,
the worker serves other clients.

**Keepalive pool.** The `keepalive N` directive in an `upstream {}` block wraps the load balancer
(`src/http/modules/ngx_http_upstream_keepalive_module.c`):

- `ngx_http_upstream_get_keepalive_peer` (`:205`) first asks the real balancer (round robin,
  hash, ...) for a peer. Then it searches the **cache queue** for an idle connection to the same
  `sockaddr`. On a hit it moves the item to the free queue and reuses the connection, with no
  `connect()`.
- `ngx_http_upstream_free_keepalive_peer` (`:278`) runs when a response is done. It decides
  whether to keep the connection, and gives up (`goto invalid`) if the request failed, the
  connection hit EOF or an error, `c->requests >= kp->conf->requests` (default 1000), it is older
  than `keepalive_time` (1 h), or the response was not complete. If the cache is full, the
  **least recently used** idle connection is closed (`ngx_queue_last(&kp->conf->cache)`, `:337`).
  Then the connection goes to the head of the cache, and a read handler is attached so that a
  backend-side close is noticed (`ngx_http_upstream_keepalive_close_handler`, `:396`).
- The pool is **per worker**. It lives in the worker's memory, so N workers × `keepalive 16`
  can hold up to 16N idle connections.

```mermaid
sequenceDiagram
    participant C as Client
    participant W as nginx worker
    participant K as keepalive cache (per worker)
    participant B as Backend :9101
    C->>W: GET /proxy/x
    W->>K: get_keepalive_peer(sockaddr)
    alt idle connection cached
        K-->>W: reuse fd (no connect)
    else cache empty
        W->>B: connect() + TCP handshake
    end
    W->>B: GET /x HTTP/1.1 (Connection header removed)
    B-->>W: 200, Content-Length: 19
    W-->>C: 200
    W->>K: free_keepalive_peer: response complete,<br/>under 1000 requests, under 1 h old
    K->>K: insert at head, LRU-evict if full
```

**Experiment: count backend connections.** The backend is a 15-line Python `ThreadingMixIn`
`http.server` that counts accepted connections. Load was `ab -n 2000 -c 10 -k` through
`/proxy/`. I waited 60 s between runs so that old TIME-WAIT sockets were gone, then counted with
`ss -tan state time-wait '( sport = :9101 or dport = :9101 )'`:

| nginx 1.22 config | backend connections accepted | TIME-WAIT after | req/s |
|---|---|---|---|
| default (no `keepalive`) | **2000** | 2008 | 818 |
| `keepalive 16` + `proxy_http_version 1.1` + `proxy_set_header Connection ""` | **10** | 1 | 1982 |

With the pool, 10 client connections mapped to 10 backend connections, which carried all 2000
requests (`ss` showed 20 ESTABLISHED entries, one per side of each connection). Without the pool,
every request cost a TCP handshake to the backend and left a TIME-WAIT socket behind. At high
rates that can run out of ephemeral ports. The throughput gap here (2.4×) is mostly the slow
Python backend accepting connections.

What nginx 1.22 sends by default, captured with a raw socket on the backend side:

```
'GET /hello HTTP/1.0\r\nHost: 127.0.0.1:9102\r\nConnection: close\r\nUser-Agent: curl/7.88.1\r\n...'
```

**This changed recently.** In the source, the proxy's default is now
`ngx_conf_merge_uint_value(conf->http_version, prev->http_version, NGX_HTTP_VERSION_11);`
(`modules/ngx_http_proxy_module.c:4071`), and the `Connection` header now defaults to `""`
(`:763`). `docs/xml/nginx/changes.xml` lists both under **1.29.7 (2026-03-24)**: "now the
'keepalive' directive in the 'upstream' block is enabled by default", "the default value for
'proxy_http_version' is '1.1'", and "the 'Connection' proxy header is not sent by default
anymore". The implicit default is `max_cached = 32` with `local = 1`
(`ngx_http_upstream_keepalive_module.c:552`–`:555`). So the three lines of config above, which
everyone used to copy from blog posts, are no longer needed on nginx ≥ 1.29.7. I did not run a
1.29+ binary to confirm this.

A pitfall I hit: with upstream keepalive, my first Python backend gave only **227 req/s**. It
wrote the headers and the body with two separate `send()` calls, so on a kept-alive connection
the second small write waited for Nagle's algorithm and a delayed ACK (about 40 ms each time;
the 40 ms figure is my inference from the rate, not measured). Setting
`disable_nagle_algorithm = True` in the handler raised it to 1982 req/s. Connection reuse makes
small-write latency bugs visible that per-request connections hide.

## 4. Envoy: main thread, workers, and thread-local storage

**The idea.** Envoy is one process. The **main thread** owns everything that changes: config
(xDS), the cluster manager's master copy, stats flushing, and the admin server. **Worker
threads** (`--concurrency`, default = number of hardware threads) each run their own event loop,
accept connections, and keep each connection for its whole life. Workers never share mutable
state with each other. The main thread pushes read-only snapshots to them through
**thread-local storage (TLS)**: "Envoy relies heavily on Thread Local Storage (TLS) to avoid
locking contention" (`docs/root/intro/arch_overview/intro/threading_model.rst`).

Evidence from the source:

- `WorkerImpl::start` names the thread `absl::StrCat("wrk:", dispatcher_->name())`
  (`source/server/worker_impl.cc:127`). `threadRoutine` (`:192`) ends in
  `dispatcher_->run(Event::Dispatcher::RunType::Block);` (`:203`).
- The dispatcher is a wrapper around libevent: `LibeventScheduler::run` calls
  `event_base_loop(libevent_.get(), flag)` (`source/common/event/libevent_scheduler.cc:89`), which
  uses epoll on Linux.
- Cross-thread work is a **posted closure**. `DispatcherImpl::post` (`dispatcher_impl.cc:281`)
  takes a short lock, appends to `post_callbacks_`, and wakes the target loop. That lock is
  the only one on this path, and nothing on the request path takes it.
- TLS slots (`source/common/thread_local/thread_local_impl.cc`): every thread has a C++
  `thread_local` vector, `std::vector<ThreadLocalObjectSharedPtr> data_` (`thread_local_impl.h:62`).
  A slot is an index into it. `SlotImpl::set` (`:114`) posts `setThreadLocal(index, cb(dispatcher))`
  to every registered worker and runs it on the main thread too. `get()` is just
  `thread_local_data_.data_[index]` (`:90`–`:95`). `runOnAllThreads` (`:183`) posts a closure
  to every worker, and that is how config updates fan out.
- The cluster manager uses this. Each worker has a `ThreadLocalClusterManagerImpl` with its own
  copy of each cluster's host set, load balancer and **connection pools**
  (`source/common/upstream/cluster_manager_impl.cc:1958`). Updates arrive through
  `tls_.runOnAllThreads(...)` (for example `:1176`, `:1316`).

```mermaid
flowchart TD
    cp["Control plane<br/>xDS over gRPC, or files"] --> mt["main thread dispatcher<br/>xDS, admin :19901, stats flush,<br/>cluster manager master copy"]
    mt -- "post closure:<br/>runOnAllThreads" --> w0
    mt -- "post closure:<br/>runOnAllThreads" --> w1
    subgraph w0 ["wrk:worker_0"]
        d0["libevent loop<br/>own listen socket via SO_REUSEPORT"] --> t0["TLS slot data:<br/>cluster snapshot, LB, conn pools"]
    end
    subgraph w1 ["wrk:worker_1"]
        d1["libevent loop<br/>own listen socket via SO_REUSEPORT"] --> t1["TLS slot data:<br/>cluster snapshot, LB, conn pools"]
    end
    gd["guard dog threads<br/>watchdog on every loop"] -.-> mt
    gd -.-> w0
```

**Experiment: threads and sockets.** Running the 1.40.2 binary with `--concurrency 2` and a static
config (listener 18090 → router → cluster at the Python backend), `/proc/<pid>/task/*/comm` showed:

```
envoy-1.40.2-li      (main thread)
wrk:worker_0
wrk:worker_1
dog:main_thread      dog:workers_gua      (watchdogs, name cut at 15 chars)
AccessLogFlush       grpc_global_tim      GrpcGoogClient x3
```

`ss -ltnp` showed **two** LISTEN sockets on `127.0.0.1:18090` (fd 24 and 25), one per worker.
Linux `reuse_port` is on by default, as `docs/.../operations/hot_restart.rst` says, so the kernel
balances new connections between the workers' sockets. Through Envoy, `wrk -c10` gave
`listener.127.0.0.1_18090.worker_0.downstream_cx_total: 4` and `worker_1: 7`. In a run with 1,113
short connections the split was 558 and 555.

`strace -p <wrk:worker_0 tid>` during 4 `curl`s: worker 0 received 3 of the 4 connections. Each one
was `accept4` → `epoll_ctl(ADD, EPOLLIN|EPOLLOUT|EPOLLET)` → `readv` of the request → `sendto` on
**the same upstream fd 35 every time** (the worker's pool) → `readv` of the response → `sendto`
to the client. Between requests the loop slept in `epoll_wait(15, [], 32, 100)`.

## 5. Envoy: listener → filter chain → HCM → HTTP filters → router → cluster

**The idea.** Envoy is a stack of filters at two levels.

1. A **listener** accepts a socket (`TcpListenerImpl` → `ActiveTcpListener::onAccept`,
   `source/common/listener_manager/active_tcp_listener.cc:81`). Listener filters (TLS inspector,
   proxy protocol) may peek first.
2. `ActiveStreamListenerBase::newConnection` picks a **filter chain** by SNI, ALPN, port or
   source IP (`findFilterChain`, `active_stream_listener_base.cc:30`), and then instantiates its
   **network filters** (`createNetworkFilterChain`, `:59`).
3. Network (L4) filters see raw bytes. `ConnectionImpl::onReadReady` → `transport_socket_->doRead`
   (TLS decrypts here) → `filter_manager_.onRead()` (`source/common/network/connection_impl.cc:758`,
   `:793`, `:471`) → each filter's `onData` (`filter_manager_impl.cc:92`). `tcp_proxy`,
   `redis_proxy` and `mongo_proxy` are network filters.
4. The **HTTP connection manager (HCM)** is the network filter that speaks HTTP.
   `ConnectionManagerImpl::onData` (`source/common/http/conn_manager_impl.cc:638`) creates a codec
   (HTTP/1, HTTP/2 or HTTP/3) and calls `codec_->dispatch(data)` (`:669`). The codec calls
   `newStream` (`:506`) once per request. HTTP/2 and HTTP/3 have many streams on one connection.
5. Each stream (`ActiveStream`) resolves its **route** (`refreshCachedRoute`, `:1795`), and then
   runs the **HTTP filter chain**: `filter_manager_.decodeHeaders(...)` (`:1842`). The loop in
   `FilterManager::decodeHeaders` (`filter_manager.cc:627`) calls each filter. A filter returns
   `Continue` or `StopIteration`. Stopping (for example, ext_authz waiting for an auth server)
   parks the stream until the filter calls `continueDecoding()` (`:518`). This is the same
   pause-and-resume trick as nginx's phase checkers.
6. The **router** is the last HTTP filter. `Filter::decodeHeaders`
   (`source/common/router/router.cc:493`) looks up the **thread-local cluster**
   (`config_->cm_.getThreadLocalCluster(route_entry_->clusterName())`, `:582`), asks the cluster's
   **load balancer** for a host (`cluster->chooseHost(this)`, `:746`; `lb_->chooseHost(context)`
   at `cluster_manager_impl.cc:2334`), and gets a **connection pool** for that host
   (`ClusterEntry::httpConnPool`, `:1117`: "Select a host and create a connection pool for it if
   it does not already exist"). Retries, timeouts and shadowing live in the router too.
7. Responses go back through the **encoder** filters in reverse order.

```mermaid
flowchart LR
    subgraph L4 ["1. Connection level, L4"]
        direction TB
        sock["TCP connection accepted<br/>by wrk:worker_N"] --> lf["listener filters<br/>tls_inspector, proxy_protocol"]
        lf --> fcm["filter chain match<br/>SNI, ALPN, port, source IP"]
        fcm --> ts["transport socket<br/>raw or TLS"]
        ts --> nf["network filters<br/>rbac, ratelimit, ..."]
    end
    subgraph L7 ["2. HTTP level, inside the HCM"]
        direction TB
        hcm["HTTP connection manager<br/>codec: HTTP/1, 2 or 3<br/>one ActiveStream per request"] --> rt["route table lookup<br/>virtual host, then route"]
        rt --> hf["HTTP decoder filters<br/>cors, jwt, ext_authz, ...<br/>Continue or StopIteration"]
        hf --> router["router filter<br/>terminal filter"]
    end
    subgraph UP ["3. Upstream, per worker"]
        direction TB
        cl["thread-local cluster"] --> lb["load balancer<br/>chooseHost"]
        lb --> pool["conn pool for that host"]
        pool --> up[("upstream host")]
    end
    L4 -- "bytes to the HCM" --> L7
    L7 -- "route picked a cluster" --> UP
```

**Experiment: admin endpoints.** The static config was one listener, one HCM with
`envoy.filters.http.router`, and one `STATIC` cluster. After `wrk -t1 -c10 -d4s` (29,738
requests, 7,410 req/s through Envoy to the Python backend), `/stats` showed:

```
http.ingress_http.downstream_cx_total: 11
http.ingress_http.downstream_rq_total: 29747
http.ingress_http.downstream_rq_2xx: 29746
cluster.py_backend.upstream_rq_total: 29747
cluster.py_backend.upstream_cx_total: 12
cluster.py_backend.upstream_cx_destroy: 3
listener.127.0.0.1_18090.worker_0.downstream_cx_total: 4
listener.127.0.0.1_18090.worker_1.downstream_cx_total: 7
```

That is **12 upstream connections for 29,747 requests**. Upstream connection pooling is on by
default in Envoy; nothing in the config asks for it. The backend's own counter saw 10 new
connections during the wrk run. I did not track down the other 2 that Envoy counted.
In an earlier run, `upstream_cx_destroy_local_with_active_rq: 7` appeared. That counter is wrk
closing client connections mid-request at the end of the run: Envoy then resets the matching
upstream request, and the Python backend logged `ConnectionResetError` tracebacks for the reset connections. `/stats` had 397
lines for this tiny config.

`/config_dump` (110 KB of JSON) has one section per resource type:
`BootstrapConfigDump, ClustersConfigDump, ListenersConfigDump, ScopedRoutesConfigDump,
RoutesConfigDump, SecretsConfigDump`. Those are the same resource types that xDS serves, next
section. `lb_policy` showed as `null` for my `ROUND_ROBIN` cluster: ROUND_ROBIN is enum value 0,
the proto3 default, and the JSON output leaves default values out.

Envoy also refused `ab`. `ab` speaks HTTP/1.0, and Envoy answered `426 Upgrade Required`
(`curl --http1.0` confirmed 426). HTTP/1.0 is off by default in the HCM, and `ab -k` just hung.

## 6. Envoy: xDS and hot restart

**xDS** (from `operations/dynamic_configuration.rst`, so this part is from docs): each resource
type has a discovery service. **LDS** serves listeners, **RDS** route tables, **CDS** clusters,
**EDS** endpoints (the hosts in a cluster), and **SDS** secrets. Each can be delivered over a gRPC
stream (one stream for all types is ADS), over REST polling, or from a **file** that Envoy watches.
The main thread receives an update, validates it, builds new immutable objects, and posts them to
workers through TLS (section 4). In-flight requests keep the old snapshot. The doc points out a
cost: when a cluster definition changes through CDS, "all existing connection pools will be
drained and reconnected", while EDS host changes leave the other hosts alone.

**Experiment: file-based CDS, no control plane.** I moved the cluster out of `static_resources`
into `xds/cds.yaml` and pointed `dynamic_resources.cds_config.path_config_source` at it. The route
needed `validate_clusters: false`, because at load time the cluster does not exist yet. Envoy
first refused to start with `route: unknown cluster 'py_backend'`. I started two backends that
print their port, and then replaced the file atomically (`mv`) with one that points at port 9103:

```
$ curl localhost:18090/                  -> backend on port 9101
cluster_manager.cds.update_success: 1
(mv cds.tmp cds.yaml with port_value: 9103)
$ curl localhost:18090/                  -> backend on port 9103
cluster_manager.cds.update_attempt: 2
cluster_manager.cds.update_success: 2
cluster_manager.cluster_modified: 1
log: [95148][info][upstream] cds: added/updated 1 cluster(s) (skipped 0 unmodified cluster(s))
```

Thread `95148` in the log is the process PID, so the main thread applied the update. This is
consistent with the threading doc.

**Hot restart** (code in `source/server/hot_restart*.cc`) replaces the Envoy binary or a static
config without closing the listening sockets:

- The old and new processes find each other by `--base-id`, through a shared-memory region named
  `"/envoy_shared_memory_{}"` (`hot_restart_impl.cc:31`; with `--base-id 7` it appeared as
  `/dev/shm/envoy_shared_memory_70`, so the id is scaled internally). It holds the cross-process log locks and
  flags. The two processes also talk over `AF_UNIX` datagram sockets (`hot_restarting_base.cc:56`).
- The new process (epoch N+1) initializes completely and then asks the parent for each listen
  socket **by address and worker index** (`HotRestartingChild::duplicateParentListenSocket`,
  `hot_restarting_child.cc:141`). The parent sends the fds with `SCM_RIGHTS` ancillary data
  (`hot_restarting_base.cc:156`). Because it is the same kernel socket, the accept queue is not
  lost.
- The child tells the parent to **drain** (`drainParentListeners`, `:259`): the parent stops
  accepting and closes existing connections gracefully for `--drain-time-s`. After
  `--parent-shutdown-time-s` the child tells the parent to exit. Counters are copied from the
  parent so that stats continue (`getParentStats`, `:237`). Existing connections are **not**
  moved; they finish or are cut ("existing connections are not transferred", `hot_restart.rst`).

```mermaid
sequenceDiagram
    participant P as Envoy epoch 0 (PID 89275)
    participant K as Kernel listen socket :18090
    participant N as Envoy epoch 1 (PID 91755)
    Note over P,K: P accepts traffic
    N->>N: start with --restart-epoch 1, same --base-id<br/>load config, init clusters
    N->>P: unix socket: pass listen socket for addr, worker i
    P-->>N: fd via SCM_RIGHTS (same kernel socket)
    N->>K: start accepting on the duplicated fd
    N->>P: drain listeners, shut down admin
    Note over P: draining for --drain-time-s 3<br/>old connections finish
    N->>P: after --parent-shutdown-time-s 6: terminate
    P->>P: exit at 18:15:06.823
    Note over N,K: N alone, server.hot_restart_epoch = 1
```

**Experiment: hot restart.** Epoch 0 ran with `--drain-time-s 3 --parent-shutdown-time-s 6`. I
then started epoch 1 with the same `--base-id 7`, and probed once per second:

```
t=1 89275 91755  epoch=server.hot_restart_epoch: 0 proxy=200
t=2 89275 91755  epoch=server.hot_restart_epoch: 1 proxy=200
...
t=6 89275 91755  epoch=server.hot_restart_epoch: 1 proxy=200
t=7 91755        epoch=server.hot_restart_epoch: 1 proxy=200
```

The parent log: `18:15:00.810 shutting down admin due to child startup`, `closing and draining
listeners`, then `18:15:06.823 shutting down due to child request` and `exiting`, 6.0 s after the
child started (`18:15:00.789 initializing epoch 1`). Every probe got a 200, and the port never
went unbound. nginx gets the same effect differently: the master keeps the sockets, and reload
starts new workers. For a binary upgrade nginx uses `USR2`, which execs a new master that inherits
the fds through the `NGINX` environment variable (`src/core/nginx.c:488`). I did not test the `USR2` path here.

## 7. QUIC and HTTP/3: streams over UDP, 1-RTT/0-RTT, connection IDs

**Why.** HTTP/2 multiplexes many requests on one TCP connection. But TCP delivers one ordered
byte stream, so when **one** packet is lost, the kernel holds back all bytes after it, for
**every** HTTP/2 stream, until the retransmission arrives. That is transport-level head-of-line
(HOL) blocking. Also, TCP + TLS 1.3 needs 2 round trips before the first request byte (TCP
handshake, then TLS), and a TCP connection is named by (src IP, src port, dst IP, dst port), so it
dies when a phone moves from Wi-Fi to LTE.

**QUIC's answers** (RFC 9000 unless noted):

- **Streams are a transport concept.** "Stream multiplexing is achieved by interleaving STREAM
  frames from multiple streams into one or more QUIC packets". Loss recovery and ordering are per
  stream: "When a packet loss occurs, only streams with data in that packet are blocked waiting for
  a retransmission to be received, while other streams can continue making progress" (§13). The
  RFC adds an honest caveat: if one packet carries frames of several streams, its loss blocks all
  of them.
- **Stream IDs** are 62-bit integers whose two low bits give the type (§2.1, Table 1): `0x0`
  client bidirectional, `0x1` server bidirectional, `0x2` client unidirectional, `0x3` server
  unidirectional. HTTP/3 (RFC 9114 §6) puts each request and response on a client bidi stream
  (IDs 0, 4, 8, ...). The control stream and the two QPACK header-compression streams are
  unidirectional.
- **Handshake merged with TLS 1.3** (RFC 9001 §1). TLS messages ride in CRYPTO frames inside
  Initial and Handshake packets. "A full 1-RTT handshake, in which the client is able to send
  application data after one round trip". "A 0-RTT handshake, in which the client uses
  information it has previously learned about the server to send application data immediately.
  This application data can be replayed by an attacker, so 0-RTT is not suitable for carrying
  instructions that might initiate any action that could cause unwanted effects if replayed."
- **Anti-amplification.** A client's Initial must be at least 1200 bytes ("Clients MUST ensure
  that UDP datagrams containing Initial packets have UDP payloads of at least 1200 bytes", §8.1),
  and before the client's address is validated, a server may send at most "three times the amount
  of data received from that address". This stops QUIC servers from being used as DDoS reflectors.
- **Connection IDs** (§5.1): "The primary function of a connection ID is to ensure that changes in
  addressing at lower protocol layers (UDP, IP) do not cause packets for a QUIC connection to be
  delivered to the wrong endpoint." Each side picks the IDs that the **peer** puts in packets
  addressed to it, and new ones are handed out with NEW_CONNECTION_ID frames, so a migrating client
  can switch IDs and cannot be tracked across networks (§9.5).

Connection IDs are also how a **proxy** routes QUIC. A UDP 4-tuple can change, so the kernel's
`SO_REUSEPORT` hash could send a migrated connection's packets to the wrong worker. nginx (whose
QUIC code lives in `src/event/quic/`) solves this with an **eBPF program** attached through
`SO_ATTACH_REUSEPORT_EBPF` (`src/event/quic/ngx_event_quic_bpf.c:542`). The program
`ngx_quic_select_socket_by_dcid` (`bpf/ngx_quic_reuseport_helper.c:70`) reads the destination
connection ID from each packet and looks up the owning worker's socket in a `SOCKHASH` map.
Server IDs are 20 random bytes (`RAND_bytes(id, NGX_QUIC_SERVER_CID_LEN)`,
`ngx_event_quic_connid.c:29`) with a socket key attached. Envoy does a similar job in user space
(its QUIC listener and `quic` code were outside my sparse checkout, so I did not read them).

```mermaid
sequenceDiagram
    participant C as Client (aioquic)
    participant S as cloudflare-quic.com
    Note over C,S: First visit: 1-RTT
    C->>S: Initial [CRYPTO: ClientHello]
    S-->>C: Initial [ACK, CRYPTO: ServerHello]<br/>Handshake [CRYPTO: cert chain, ~2.9 KB]
    C->>S: Handshake [CRYPTO: Finished]<br/>1-RTT [STREAM 0: GET /] + control streams
    S-->>C: 1-RTT [HANDSHAKE_DONE, NEW_CONNECTION_ID,<br/>NewSessionTicket]
    S-->>C: 1-RTT [STREAM 0: headers + 126 KB body]
    Note over C,S: Second visit: 0-RTT with the ticket
    C->>S: Initial [CRYPTO: ClientHello + PSK]<br/>0-RTT [STREAM 0: GET /] in the same flight
    S-->>C: Initial + Handshake (214 B, no cert)<br/>1-RTT [STREAM 0: response]
```

**Experiment.** The VM's curl (7.88.1) has no HTTP/3 (`--http3: the installed libcurl version
doesn't support this`), so I wrote a small HTTP/3 client on **aioquic 1.7.2**, about 90 lines.
Connection 1 does a full handshake and saves the session ticket. Connection 2 resumes with the
ticket and sends the GET as 0-RTT before the handshake finishes. I resolved DNS once before timing.
The client logged its packets with aioquic's qlog-style logger. Results of 5 pairs (smoothed RTT
7.7–10.1 ms):

| | handshake complete | request sent at | response (126 KB) done | early data accepted |
|---|---|---|---|---|
| conn 1, 1-RTT (median) | 22.3 ms | 22.9 ms | 58.9 ms | no |
| conn 2, 0-RTT (median) | 11.0 ms | **1.8 ms** | **36.3 ms** | **yes, 5 of 5** |

Packet log of one 1-RTT connection (time from start, direction, packet type, logged length,
frames):

```
   3.0ms -> initial      534 [crypto]
  11.6ms <- initial      155 [ack,crypto]          ~1 RTT later: ServerHello
  12.3ms <- handshake   1200 [crypto]              certificate chain ...
  12.9ms <- handshake   1200 [crypto]
  13.1ms <- handshake    518 [crypto]
  20.4ms -> handshake    117 [ack,crypto]          client Finished (7 ms of Python crypto + cert check)
  20.4ms -> 1RTT          96 [new_connection_id,stream]   GET on stream 0
  27.7ms <- 1RTT         552 [ack,crypto,handshake_done,new_connection_id]
  28.3ms <- 1RTT          60 [ack,stream]           ... then a burst of 1200-byte STREAM packets
```

and of a resumed connection:

```
   1.8ms -> initial      809 [crypto]               ClientHello with PSK
   1.8ms -> 0RTT          82 [stream]               the GET, before any reply
  10.0ms <- initial      161 [ack,crypto]
  10.4ms <- handshake    214 [crypto]               no certificate on resumption
  10.7ms <- 1RTT         825 [ack,crypto,new_connection_id,padding]
  11.2ms <- 1RTT          55 [stream]               response data, 1 RTT after the request left
```

What this shows:

- **0-RTT saves one round trip and the certificate.** The request left at 1.8 ms instead of
  about 20 ms, and the first response bytes came back about 9 ms (1 RTT) later. The resumed
  handshake flight was 214 bytes instead of about 2.9 KB.
- The 1-RTT handshake took about 2 RTTs of wall time here, not 1. The packet log shows why: 7 ms
  between the last server Handshake packet (13.1 ms) and the client's Finished (20.4 ms). That is
  local work (pure-Python TLS and certificate verification on a busy CPU), not network.
- **Connection IDs are visible and asymmetric.** In one run the client chose an 8-byte ID for
  itself (`dfd89184742e0ca7`), and Cloudflare chose a 20-byte ID
  (`013d080c87bab6c26a3f170d94bb75c26a1825fd`). Every connection got fresh ones. Both sides sent
  NEW_CONNECTION_ID frames early, ready for migration. QUIC version was `0x00000001` (RFC 9000).
- The logged client Initial was 534 or 809 bytes. aioquic reports packet length, and RFC 9000
  §14.1 requires the whole UDP **datagram** to be at least 1200 bytes. I did not check the
  datagram size on the wire.

**What I could not measure, and why.** I did not compare QUIC against TCP+TLS. `curl --http2`
reported `time_connect` = 0.33–0.45 ms to Cloudflare, while QUIC's measured RTT was 8–10 ms. So
TCP connections from this VM must be answered by a local network layer (my inference), which makes
a TCP-vs-QUIC timing comparison meaningless here. I also did not show HOL blocking live: that
needs controlled packet loss (`tc netem`), which would change system settings. The HOL claims above
are from RFC 9000 §13.

## Things that make these proxies special

- **The event loop is the architecture.** nginx workers and Envoy workers both use one `epoll`
  loop per core and edge-triggered sockets, and neither blocks a thread for a request. strace of
  both shows the same pattern: `epoll_wait` → `accept4` → read → write, with the timer deadline
  as the `epoll_wait` timeout.
- **Share nothing between workers.** nginx gets isolation from separate processes. Envoy gets it
  from threads with immutable thread-local snapshots that the main thread swaps by posting
  closures. Either way the request path takes no locks, and the kernel balances connections
  (`EPOLLEXCLUSIVE` or `SO_REUSEPORT`). In my runs the per-worker split was 14:15 CPU ticks
  (nginx) and 558:555 connections (Envoy).
- **Pause and resume instead of threads.** nginx phase checkers return `NGX_OK` to suspend a
  request, and Envoy filters return `StopIteration`. Both proxies resume later from the event
  loop at the same position.
- **Connection reuse is most of the performance.** Client keepalive halved nginx CPU per request
  (13 → 7 µs). Upstream keepalive took 2000 backend connections down to 10 (nginx) and gave 12
  connections for 29,747 requests (Envoy, on by default). nginx made upstream keepalive the default
  only in 1.29.7 (March 2026).
- **Config changes without downtime, two ways.** nginx re-forks workers from a master that keeps
  the sockets. Envoy streams config over xDS into a running process (a CDS file swap switched
  backends live), and for binary upgrades it hands its listen sockets to a new process over a
  unix socket (6 s overlap, zero failed probes).
- **QUIC moves transport into user space.** Stream-level loss recovery, a handshake merged with
  TLS (0-RTT sent the request at 1.8 ms), and connection IDs that survive address changes. The
  costs: UDP routing needs extra machinery (nginx's eBPF reuseport program), and 0-RTT data can
  be replayed.

## Where to start reading

1. nginx event core: `src/event/ngx_event.c` → `ngx_process_events_and_timers` (`:195`), then
   `src/event/modules/ngx_epoll_module.c` → `ngx_epoll_process_events` (`:784`), and
   `src/event/ngx_event_accept.c` (`accept4`, `:63`).
2. nginx processes: `src/os/unix/ngx_process_cycle.c` → `ngx_master_process_cycle` (`:74`),
   `ngx_worker_process_cycle` (`:729`).
3. nginx HTTP: `src/http/ngx_http.c` → `ngx_http_init_phase_handlers` (`:455`), then
   `src/http/ngx_http_core_module.c` → `ngx_http_core_run_phases` (`:894`) and the checkers after it.
4. nginx upstream: `src/http/modules/ngx_http_proxy_module.c` (`ngx_http_proxy_handler`, `:876`),
   `src/http/ngx_http_upstream.c` (`ngx_http_upstream_init_request`, `:593`), and the 600-line
   `src/http/modules/ngx_http_upstream_keepalive_module.c`.
5. Envoy threading: `docs/root/intro/arch_overview/intro/threading_model.rst`, then
   `source/server/worker_impl.cc`, `source/common/event/dispatcher_impl.cc`,
   `source/common/thread_local/thread_local_impl.cc`.
6. Envoy request path: `source/common/listener_manager/active_tcp_listener.cc` →
   `source/common/http/conn_manager_impl.cc` (`onData`, `:638`) → `source/common/http/filter_manager.cc`
   (`decodeHeaders`, `:612`) → `source/common/router/router.cc` (`decodeHeaders`, `:493`) →
   `source/common/upstream/cluster_manager_impl.cc`.
7. Envoy operations: `docs/.../operations/hot_restart.rst`, `dynamic_configuration.rst`, then
   `source/server/hot_restarting_child.cc` and `hot_restarting_parent.cc`.
8. QUIC: RFC 9000 §2 (streams), §5 (connection IDs), §7–8 (handshake, address validation),
   §13 (HOL); RFC 9001 §4.6 (0-RTT) and §9.2 (replay); RFC 9114 §6 (HTTP/3 streams). For an
   implementation, nginx's `src/event/quic/` is compact C, and `aioquic` is readable Python.
9. Try it:
   ```bash
   sudo apt install nginx-light wrk apache2-utils strace
   nginx -c /tmp/x/n.conf -p /tmp/x          # worker_processes 1; listen 127.0.0.1:18080;
   wrk -t1 -c50 -d3s http://127.0.0.1:18080/f.txt
   wrk -t1 -c50 -d3s -H 'Connection: close' http://127.0.0.1:18080/f.txt
   strace -tt -p $(pgrep -f 'nginx: worker' | head -1)
   ss -tan state time-wait '( sport = :9101 or dport = :9101 )' | wc -l
   gh release download v1.40.2 -R envoyproxy/envoy -p 'envoy-1.40.2-linux-x86_64'
   ./envoy-1.40.2-linux-x86_64 -c envoy.yaml --concurrency 2 --base-id 7
   curl -s localhost:19901/stats | grep -E 'upstream_cx_total|worker_.\.downstream_cx_total'
   curl -s localhost:19901/config_dump | jq -r '.configs[]["@type"]'
   pip install aioquic   # then an HTTP/3 client with session_ticket + wait_connected=False for 0-RTT
   ```

---

[← 17. Kafka](17-kafka.md) · [Index](README.md) · [19. Kubernetes →](19-kubernetes.md)
