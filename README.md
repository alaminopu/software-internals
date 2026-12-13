# Software Internals

Source-code deep dives and hands-on experiments covering the internals of **82 software systems** — from databases, kernels, and compilers to networking stacks, browsers, ML runtimes, and emulators.

> **Read online:** [alaminopu.github.io/software-internals](https://alaminopu.github.io/software-internals/) (searchable reader with rendered Mermaid diagrams)

### What each note includes

- **Exact source references** — pinned commit hashes, file paths, and line numbers from the real codebases.
- **Hands-on experiments** — reproducible commands, traces, and benchmarks run against real binaries (mostly on a 1-vCPU, 2 GB RAM Linux 6.1 KVM VM, so treat absolute timings as order-of-magnitude comparisons).
- **711 Mermaid diagrams and SVGs** — architecture flows, sequence diagrams, state machines, and measured charts.
- **Where to start reading** — curated entry points into each codebase if you want to explore the source yourself.

### Categories

- [Databases and Storage Engines](#databases-and-storage-engines) (14)
- [Distributed Systems, Consensus and Messaging](#distributed-systems-consensus-and-messaging) (9)
- [OS, Kernel, Containers and Hardware](#os-kernel-containers-and-hardware) (13)
- [Languages, Compilers and Runtimes](#languages-compilers-and-runtimes) (11)
- [Networking, Proxies, Telemetry and Security](#networking-proxies-telemetry-and-security) (13)
- [Developer Tools, Build Systems and Editors](#developer-tools-build-systems-and-editors) (10)
- [Browsers, Compression, Media, ML and Games](#browsers-compression-media-ml-and-games) (12)

## Databases and Storage Engines

| # | Topic | Notes |
|---|---|---|
| 2 | SQLite: a database in one library | [02-sqlite.md](02-sqlite.md) |
| 7 | Redis: event loop, encodings, expiry, fork snapshots | [07-redis.md](07-redis.md) |
| 8 | LSM trees: LevelDB and RocksDB | [08-lsm-trees.md](08-lsm-trees.md) |
| 10 | Prometheus TSDB: head, Gorilla XOR, postings | [10-prometheus-tsdb.md](10-prometheus-tsdb.md) |
| 11 | Columnar analytics: DuckDB, Parquet, Arrow, Vortex | [11-columnar-analytics.md](11-columnar-analytics.md) |
| 23 | PostgreSQL: MVCC heap, VACUUM, WAL, planner | [23-postgresql.md](23-postgresql.md) |
| 24 | FoundationDB: unbundled transactions, Flow, simulation | [24-foundationdb.md](24-foundationdb.md) |
| 25 | Copy-on-write filesystems: Btrfs, ZFS vs ext4 | [25-cow-filesystems.md](25-cow-filesystems.md) |
| 26 | Log and trace storage: Loki, Tempo, ClickHouse | [26-log-trace-storage.md](26-log-trace-storage.md) |
| 44 | Spanner and CockroachDB: TrueTime, HLC, uncertainty, parallel commits | [44-spanner-cockroachdb.md](44-spanner-cockroachdb.md) |
| 45 | Dynamo, Cassandra, ScyllaDB: rings, quorums, LWW, tombstones | [45-dynamo-cassandra-scylla.md](45-dynamo-cassandra-scylla.md) |
| 59 | Lucene and Elasticsearch: postings, segments, BM25, top-k pruning | [59-lucene-elasticsearch.md](59-lucene-elasticsearch.md) |
| 60 | Vector search: HNSW, IVF, product quantization, pgvector | [60-vector-search.md](60-vector-search.md) |
| 61 | LMDB and bbolt: one mmap, copy-on-write B+trees, two meta pages | [61-lmdb-bbolt.md](61-lmdb-bbolt.md) |

## Distributed Systems, Consensus and Messaging

| # | Topic | Notes |
|---|---|---|
| 4 | TigerBeetle: deterministic simulation testing | [04-tigerbeetle-dst.md](04-tigerbeetle-dst.md) |
| 16 | Raft and etcd: elections, log replication, MVCC, watch | [16-raft-etcd.md](16-raft-etcd.md) |
| 17 | Kafka: segments, sparse index, sendfile, KRaft | [17-kafka.md](17-kafka.md) |
| 27 | CRDTs: merging without a leader (Yjs, Automerge) | [27-crdts.md](27-crdts.md) |
| 46 | Bitcoin and Ethereum: PoW, UTXO, EVM gas, Patricia tries, Gasper | [46-bitcoin-ethereum.md](46-bitcoin-ethereum.md) |
| 63 | Flink: watermarks, barrier snapshots, exactly-once, backpressure | [63-stream-processing-flink.md](63-stream-processing-flink.md) |
| 64 | Temporal: event histories, deterministic replay, durable timers | [64-durable-execution-temporal.md](64-durable-execution-temporal.md) |
| 66 | Gossip and SWIM: probes, suspicion, Lifeguard, memberlist and Serf | [66-gossip-swim.md](66-gossip-swim.md) |
| 68 | Time sync: clocksources, vDSO, NTP and chrony, PTP, leap smears | [68-time-sync.md](68-time-sync.md) |

## OS, Kernel, Containers and Hardware

| # | Topic | Notes |
|---|---|---|
| 1 | Parca: eBPF continuous profiling | [01-parca.md](01-parca.md) |
| 6 | Linux eBPF: verifier, JIT, maps, hooks | [06-ebpf.md](06-ebpf.md) |
| 14 | Linux kernel: syscalls, scheduler, page cache, io_uring | [14-linux-kernel.md](14-linux-kernel.md) |
| 15 | Containers: namespaces, cgroups, overlayfs, runc, gVisor, Firecracker | [15-containers.md](15-containers.md) |
| 19 | Kubernetes: API server, informers, controllers, scheduler, kubelet | [19-kubernetes.md](19-kubernetes.md) |
| 34 | The CPU: caches, TLB, branch prediction, ILP, SIMD, atomics, Spectre | [34-cpu.md](34-cpu.md) |
| 35 | Memory allocators: glibc, jemalloc, mimalloc, tcmalloc | [35-allocators.md](35-allocators.md) |
| 36 | xv6: a whole Unix kernel you can read in a week | [36-xv6.md](36-xv6.md) |
| 37 | seL4: capabilities, IPC fastpath, and a proved kernel | [37-sel4.md](37-sel4.md) |
| 38 | QEMU and KVM: VM exits, EPT, virtio, TCG translation | [38-qemu-kvm.md](38-qemu-kvm.md) |
| 58 | Booting Linux: firmware, bootloaders, early kernel, initramfs, systemd | [58-boot.md](58-boot.md) |
| 73 | Sandboxes: seccomp-bpf, Landlock, bubblewrap, Chromium, systemd | [73-sandboxes.md](73-sandboxes.md) |
| 76 | GPUs: SIMT, latency hiding, coalescing, occupancy, roofline | [76-gpus.md](76-gpus.md) |

## Languages, Compilers and Runtimes

| # | Topic | Notes |
|---|---|---|
| 5 | V8: hidden classes, inline caches, JIT tiers | [05-v8.md](05-v8.md) |
| 9 | Go runtime: scheduler, stacks, GC, allocator | [09-go-runtime.md](09-go-runtime.md) |
| 13 | Compilers: LLVM optimizer, Rust borrow checker | [13-compilers-llvm-rust.md](13-compilers-llvm-rust.md) |
| 22 | Lua: a classic gem in 30,000 lines of C | [22-lua.md](22-lua.md) |
| 28 | CPython: specializing interpreter, refcounts, GC, free threading, JIT | [28-cpython.md](28-cpython.md) |
| 29 | JVM HotSpot: tiered JIT, deopt, headers, safepoints, G1/ZGC, virtual threads | [29-jvm-hotspot.md](29-jvm-hotspot.md) |
| 30 | BEAM: processes, reductions, per-process GC, hot code loading | [30-beam.md](30-beam.md) |
| 31 | WebAssembly and Wasmtime: guard pages, Cranelift vs Winch, instantiation, WASI | [31-wasmtime.md](31-wasmtime.md) |
| 32 | LuaJIT: assembly interpreter, tracing JIT, allocation sinking, FFI | [32-luajit.md](32-luajit.md) |
| 33 | Tokio: futures as state machines, work stealing, coop budget, timer wheel | [33-tokio.md](33-tokio.md) |
| 77 | GHC: Core, STG, thunks, fusion, green threads, STM, non-moving GC | [77-ghc-haskell.md](77-ghc-haskell.md) |

## Networking, Proxies, Telemetry and Security

| # | Topic | Notes |
|---|---|---|
| 12 | OpenTelemetry Collector: pipelines, pdata, batching, queues | [12-otel-collector.md](12-otel-collector.md) |
| 18 | Proxies: nginx, Envoy, QUIC/HTTP3 | [18-proxies-nginx-envoy-quic.md](18-proxies-nginx-envoy-quic.md) |
| 39 | WireGuard: Noise IK handshake, silence, crypto-key routing | [39-wireguard.md](39-wireguard.md) |
| 40 | TLS 1.3: 1-RTT handshake, key schedule, 0-RTT replay, post-quantum | [40-tls13.md](40-tls13.md) |
| 41 | Linux TCP: queues, Nagle, RTO backoff, CUBIC vs Reno (and BBR from source) | [41-tcp.md](41-tcp.md) |
| 42 | DNS and BGP: resolution, DNSSEC, best-path, hijacks and RPKI | [42-dns-bgp.md](42-dns-bgp.md) |
| 43 | Signal protocol: PQXDH, Double Ratchet, post-quantum ratchet | [43-signal.md](43-signal.md) |
| 65 | gRPC, HTTP/2, protobuf: varints, HPACK, flow control, deadlines | [65-grpc-http2-protobuf.md](65-grpc-http2-protobuf.md) |
| 67 | Load balancers: Maglev, Katran, IPVS, HAProxy algorithms, health checks | [67-load-balancers.md](67-load-balancers.md) |
| 69 | Tor: circuits, onion layers, consensus, onion services, congestion control | [69-tor.md](69-tor.md) |
| 70 | BitTorrent and Kademlia: pieces, choking, uTP, the Mainline DHT | [70-bittorrent-dht.md](70-bittorrent-dht.md) |
| 71 | Passwords and identity: Argon2, TOTP, JWT attacks, OAuth PKCE, passkeys | [71-passwords-identity.md](71-passwords-identity.md) |
| 72 | Zero-knowledge proofs: Schnorr, KZG, Groth16, PLONK, FRI | [72-zero-knowledge-proofs.md](72-zero-knowledge-proofs.md) |

## Developer Tools, Build Systems and Editors

| # | Topic | Notes |
|---|---|---|
| 3 | Git: content-addressed storage, packfiles | [03-git.md](03-git.md) |
| 20 | ripgrep and tree-sitter: fast search, incremental parsing | [20-ripgrep-tree-sitter.md](20-ripgrep-tree-sitter.md) |
| 47 | Build caching: Bazel, Nx and nx-cache-server | [47-bazel-nx.md](47-bazel-nx.md) |
| 48 | Language servers: rust-analyzer, rowan trees, salsa early cutoff | [48-rust-analyzer.md](48-rust-analyzer.md) |
| 50 | TeX: Knuth-Plass line breaking, Liang hyphenation, literate source | [50-tex.md](50-tex.md) |
| 53 | Linkers and loaders: ELF, relocations, PLT/GOT, ld.so, mold vs lld | [53-linkers-loaders.md](53-linkers-loaders.md) |
| 54 | Debuggers: ptrace, int3, debug registers, DWARF, unwinding | [54-debuggers.md](54-debuggers.md) |
| 55 | Fuzzers and sanitizers: AFL++, libFuzzer, ASan shadow memory, TSan | [55-fuzzers-sanitizers.md](55-fuzzers-sanitizers.md) |
| 56 | Terminals, ptys and shells: line discipline, job control, VT parsing | [56-terminals-ptys-shells.md](56-terminals-ptys-shells.md) |
| 57 | Text editor buffers: gap buffers, piece trees, ropes, Vim's memline | [57-text-editors.md](57-text-editors.md) |

## Browsers, Compression, Media, ML and Games

| # | Topic | Notes |
|---|---|---|
| 21 | Browser rendering: Chromium from HTML to pixels | [21-browser-rendering.md](21-browser-rendering.md) |
| 49 | Doom and Quake: BSP, visplanes, PVS, demo determinism | [49-doom-quake.md](49-doom-quake.md) |
| 51 | FFmpeg and video compression: H.264 prediction, presets, SIMD, AV1 | [51-ffmpeg-video.md](51-ffmpeg-video.md) |
| 52 | llama.cpp: LLM inference on a CPU, quantization, KV cache, GGUF | [52-llama-cpp.md](52-llama-cpp.md) |
| 62 | Compression: LZ77, Huffman vs ANS, DEFLATE, LZ4, zstd, Brotli, xz | [62-compression.md](62-compression.md) |
| 74 | Text rendering: Unicode, OpenType, HarfBuzz shaping, FreeType, SDF atlases | [74-text-rendering.md](74-text-rendering.md) |
| 75 | Image formats: JPEG DCT, PNG filters, WebP, AVIF, JPEG XL, gamma | [75-image-formats.md](75-image-formats.md) |
| 78 | React: fibers, list diffing, hooks, lanes and time slicing, the compiler | [78-react.md](78-react.md) |
| 79 | PyTorch: strides, the dispatcher, autograd, torch.compile | [79-pytorch.md](79-pytorch.md) |
| 80 | Stockfish: bitboards, alpha-beta pruning, transposition table, NNUE | [80-stockfish.md](80-stockfish.md) |
| 81 | Emulators: Game Boy and NES cores, PPU timing, dispatch, test ROMs | [81-emulators.md](81-emulators.md) |
| 82 | Map routing: Dijkstra, ALT, Contraction Hierarchies, MLD, OSRM | [82-map-routing.md](82-map-routing.md) |

## License

Licensed under the [MIT License](LICENSE).
