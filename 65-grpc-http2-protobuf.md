# gRPC, HTTP/2 and Protocol Buffers: from varints to streams on one TCP connection

Sources read: `grpc/grpc-go` at `fefae74` (2026-11-04), sparse: `internal/transport/{http2_client.go,
http2_server.go, flowcontrol.go, controlbuf.go, bdp_estimator.go, defaults.go, http_util.go,
client_stream.go}`, `stream.go`, `rpc_util.go`, `clientconn.go`, `dialoptions.go`,
`keepalive/keepalive.go`, `balancer/pickfirst/pickfirst.go`, `balancer/roundrobin/roundrobin.go`,
`internal/resolver/dns/dns_resolver.go`, `internal/grpcutil/encode_duration.go`.
`protocolbuffers/protobuf-go` at `37e5701` (2026-10-28): `encoding/protowire/wire.go`,
`internal/impl/{decode.go, codec_gen.go}`. `golang.org/x/net` at `3de643d` (2026-10-27):
`http2/hpack/{hpack.go, encode.go, tables.go, static_table.go}`. `grpc/grpc` at `e15392c`
(2026-11-04): `doc/PROTOCOL-HTTP2.md`, `doc/keepalive.md`. Specs: **RFC 9113** (HTTP/2; I read
it for this note) and **RFC 7541** (HPACK; cited from memory and checked against the
`x/net/http2/hpack` source). The protobuf encoding guide (protobuf.dev, "Encoding") is cited
from memory, and every encoding claim below is checked against real bytes.
Experiments: **Go 1.27.3** with the released **grpc-go v1.85.0** module and **protobuf-go v1.36.12**. The grpc-go source I
read is master, a few weeks newer than v1.85.0. Line numbers are from master. The behaviour I
measured matched the code I read in every case I checked. Python 3.11 venv with **protobuf
7.36.2** (upb C backend), **grpcio-tools 1.85.1** (only for `protoc`), **hpack 4.2.0**, **h2
4.4.1**. Packet captures used **tcpdump** and **tshark 4.0.17** plus my own 50-line HTTP/2 frame
parser on top of `hpack`. The kernel is the VM's Linux 6.1.158 with network namespaces,
iptables 1.8.9 and a TUN-based link emulator in Python (the same idea as
[41-tcp.md](41-tcp.md); this kernel has no netem). The test machine is a VM: 1 vCPU, 2 GB RAM,
shared with other workloads. Timings are noisy; I give several interleaved runs.

## What it is

**gRPC** is a way to call a function on another machine. You write the interface in a
`.proto` file (`rpc GetUser(UserRequest) returns (User)`), a code generator makes a client
stub and a server skeleton, and the call looks local. Three layers do the work:

1. **Protocol Buffers** ("protobuf") turn a typed message into compact bytes. There are no
   field names in the bytes, only field *numbers*, so the format is small and old and new
   programs can still read each other's messages.
2. **HTTP/2** carries the bytes. It is a binary version of HTTP that cuts each request and
   response into **frames** and interleaves many requests (**streams**) on one TCP
   connection. It compresses headers with **HPACK** and has its own **flow control**, so a
   slow reader on one stream does not starve the others.
3. **gRPC** itself is a thin convention on top: the URL path names the method
   (`/package.Service/Method`), each message gets a 5-byte length prefix, and the result
   (`grpc-status`) is sent in HTTP **trailers**, headers that come *after* the body. Deadlines,
   cancellation, keepalive pings, load balancing and retries are built from these pieces.

Analogy: protobuf is the shorthand used to write the letter, HTTP/2 is a post office that
puts letters for many conversations into the same truck and numbers each one, and gRPC is the
rule for what goes on the envelope.

```mermaid
flowchart TD
    app["Application code<br/>stub.GetUser(ctx, req)"] --> pb["protobuf Marshal<br/>tags + varints, no field names"]
    pb --> lpm["gRPC framing<br/>1-byte compressed flag + 4-byte length + message"]
    lpm --> h2s["HTTP/2 stream (odd id per call)<br/>HEADERS :path=/pkg.Svc/Method, grpc-timeout<br/>DATA frames, then trailers grpc-status"]
    h2s --> hp["HPACK<br/>static table + per-connection dynamic table"]
    h2s --> fc["flow control<br/>per stream and per connection windows"]
    hp --> conn["one HTTP/2 connection<br/>frames from all streams interleaved"]
    fc --> conn
    conn --> tls["TLS 1.3 with ALPN h2 (or plaintext h2c)"]
    tls --> tcp["one TCP byte stream<br/>a lost segment stalls every stream"]
    res["name resolver (dns:///host)"] --> lb["load balancer<br/>pick_first or round_robin"]
    lb -- "chooses a connection per call" --> conn
```

How the layers map to code in grpc-go:

| Layer | Where | Size (`wc -l`) |
|---|---|---|
| protobuf wire primitives | `protobuf-go/encoding/protowire/wire.go` | 571 |
| HPACK | `x/net/http2/hpack/{hpack,encode,tables}.go` | ~1,100 |
| HTTP/2 client transport | `grpc-go/internal/transport/http2_client.go` | 1,945 |
| HTTP/2 server transport | `grpc-go/internal/transport/http2_server.go` | 1,531 |
| writer goroutine ("loopy") and control queue | `internal/transport/controlbuf.go` | 1,186 |
| call state, retries | `grpc-go/stream.go` | 2,047 |

## 1. Protobuf on the wire: tags, wire types, varints and zigzag

A protobuf message is a list of **fields**. Each field is a **tag**, then a value. The tag
is a varint holding `field_number << 3 | wire_type` (`EncodeTag`, `protowire/wire.go:534`).
Only six wire types exist (`wire.go:40-45`):

| Wire type | Id | Used for | Value layout |
|---|---|---|---|
| VARINT | 0 | int32, int64, uint*, sint*, bool, enum | varint |
| I64 (fixed64) | 1 | fixed64, sfixed64, double | 8 bytes little-endian |
| LEN (bytes) | 2 | string, bytes, sub-messages, packed repeated | varint length + bytes |
| SGROUP / EGROUP | 3 / 4 | proto2 groups (deprecated) | start/end markers |
| I32 (fixed32) | 5 | fixed32, sfixed32, float | 4 bytes little-endian |

The wire type tells a reader how to **skip** a field it does not know, without the schema.
That one property is what makes schema evolution work (section 2).

A **varint** stores 7 bits per byte, low bits first. The top bit of each byte means "more
bytes follow". `AppendVarint` (`wire.go:185`) is unrolled into one `case` per length (1 to 10
bytes). `SizeVarint` (`wire.go:371`) computes `1 + (bits.Len64(v)-1)/7` without a division:
`(log2value*9 + 73) / 64`, with a comment that this shape matches C++ protobuf and compiles to
`LZCNT`. Field numbers run from 1 to 2^29-1, and 19000-19999 are reserved (`wire.go:24-27`).

A negative `int32` is the trap. It is sign-extended to 64 bits before encoding, so -1 becomes
`0xFFFF_FFFF_FFFF_FFFF`, which needs ten varint bytes. **sint32/sint64** first apply
**zigzag** encoding, `uint64(x<<1) ^ uint64(x>>63)` (`EncodeZigZag`, `wire.go:550`). It maps
0, -1, 1, -2, 2 ... to 0, 1, 2, 3, 4 ..., so small magnitudes stay small whatever their sign.

**Experiment: hand encoding vs `SerializeToString`.** A 20-line Python encoder (`varint`,
`tag`, `zz` as above, `struct.pack('<I')` for fixed types) against protobuf 7.36.2 for one
`.proto`:

```proto
message Scalars { int32 a = 1; sint32 s = 2; int64 big = 3; string name = 4; fixed32 f = 5; double d = 6; }
message Packed  { repeated int32 v = 1; }
message Unpacked { repeated int32 v = 1 [packed = false]; }
message Inner { int32 x = 1; }
message Outer { Inner in = 3; string tag = 15; int32 hi = 16; }
```

| Message | protobuf bytes | Len | Hand-encoded equal |
|---|---|---|---|
| a=1 | `08 01` | 2 | yes |
| a=150 | `08 96 01` | 3 | yes |
| a=-1 (int32) | `08 ff ff ff ff ff ff ff ff ff 01` | 11 | yes |
| s=-1 (sint32) | `10 01` | 2 | yes |
| s=-64 (sint32) | `10 7f` | 2 | yes |
| s=63 (sint32) | `10 7e` | 2 | yes |
| s=64 (sint32) | `10 80 01` | 3 | yes |
| `big=2**40` | `18 80 80 80 80 80 20` | 7 | yes |
| name="hi" | `22 02 68 69` | 4 | yes |
| f=1 (fixed32) | `2d 01 00 00 00` | 5 | yes |
| d=1.5 | `31 00 00 00 00 00 00 f8 3f` | 9 | yes |
| a=0 (default) | (empty) | 0 | yes |
| Outer{in{x=150}} | `1a 03 08 96 01` | 5 | yes |
| tag (field 15) = "x" | `7a 01 78` | 3 | yes |
| hi (field 16) = 1 | `80 01 01` | 3 | yes |

How to read them: `08` = field 1, type 0. `96 01` = `0x16 + (0x01 << 7)` = 150. In proto3, a
field equal to its default (0, "", false) is not written at all, so `a=0` is zero bytes. A
nested message is just a LEN field whose bytes are another message (`1a 03 ...`). Fields 1-15
fit the tag in one byte. Field 16 needs two (`80 01`), which is why the style guides say to
give frequent fields numbers below 16.

The zigzag gain at scale: 1,000 random values in -1000..0 as `repeated int32` (packed) take
**9,994 bytes** (10 per value), and as `repeated sint32` take **1,941 bytes**.

## 2. Packed repeated fields, unknown fields and schema evolution

**Packed repeated.** In proto3, `repeated int32` is written as one LEN field holding all the
varints back to back. It is not written as one tag per element. `appendInt32PackedSlice`
(`internal/impl/codec_gen.go:823`) first sums `SizeVarint` over the slice to write the length,
then appends the values. The decoder `consumeInt32Slice` (`codec_gen.go:741`) accepts *both*
forms: wire type 2 means packed, wire type 0 means one element. It also counts bytes `< 0x80`
first to pre-size the slice (each varint ends with exactly one such byte).

| Encoding of `[1, 2, 3, 270, 86942]` | Bytes | Len |
|---|---|---|
| packed | `0a 08 01 02 03 8e 02 9e a7 05` | 10 |
| unpacked | `08 01 08 02 08 03 08 8e 02 08 9e a7 05` | 13 |

Cross-parsing works: `Unpacked.FromString(packed)` and `Packed.FromString(unpacked)` both give
`[1, 2, 3, 270, 86942]`. So switching between packed and unpacked is a compatible change.
For 1,000 random values in 0..1000: packed **1,878 B**, unpacked **2,875 B**.

**Unknown fields.** When the decoder meets a field number its schema does not have,
`unmarshalPointer` in `internal/impl/decode.go:219-229` calls
`protowire.ConsumeFieldValue(num, wtyp, b)` to find the field's end using only the wire type,
then appends the tag and raw bytes to the message's unknown-field buffer
(`mi.mutableUnknownBytes`). It does this unless `DiscardUnknown` is set. On marshal those bytes
are written back out. A field is placed there either when the number is unknown or when the
wire type does not match what the schema expects (`consumeInt32` returns `errUnknown` for a
non-varint wire type).

**Experiment: v2 → v1 → v2 round trip.** v1 is `User { int32 id = 1; string name = 2; }`, and v2
adds `string email = 3; repeated int32 roles = 4;`.

```text
v2 bytes: 08 07 12 03 61 64 61 1a 09 61 64 61 40 78 2e 6f 72 67 22 02 01 02   (23 B)
v1 sees: id=7 name=ada  unknown fields: [(3, 2, b'ada@x.org'), (4, 2, b'\x01\x02')]
v1 sets name="Ada L." and re-serializes (26 B)
v2 reads back: id=7 name='Ada L.' email='ada@x.org' roles=[1, 2]
after DiscardUnknownFields: email is gone
v1 to JSON: { "id": 7, "name": "ada" }      <- JSON has no way to carry the unknown fields
```

```mermaid
sequenceDiagram
    participant N as New service (schema v2)
    participant O as Old proxy (schema v1)
    participant N2 as New consumer (schema v2)
    N->>O: id=7, name, email (field 3), roles (field 4)
    Note over O: fields 3 and 4 are unknown<br/>skipped by wire type, kept as raw bytes
    O->>O: edit name, re-serialize
    O->>N2: id=7, new name, field 3 and field 4 bytes unchanged
    Note over N2: email and roles survive the old hop
    Note over O: converting to JSON or calling<br/>DiscardUnknownFields loses them
```

The rules that follow (from the encoding guide, and consistent with the code above): never
reuse a field number, mark removed ones `reserved`, and change types only between types with
the same wire type whose values decode safely (int32/int64/uint32/bool share VARINT, but
int32 ↔ sint32 does *not*: same wire type, different meaning).

**Experiment: protobuf vs JSON for a realistic message.** An `Order` with an id, customer,
timestamp, currency, `paid`, 3 tags and 20 line items (sku, qty, price). Same data both ways.
JSON is `json.dumps` of the dict that `json_format.MessageToDict` produces. CPU time is the
best of 5 runs of 20,000 calls (2,000 for `json_format`), and two rounds were interleaved.

| | Bytes | gzip bytes |
|---|---|---|
| protobuf | 472 | 338 |
| JSON (compact) | 1,196 | 404 |

| Operation (Python, per message) | µs |
|---|---|
| protobuf `SerializeToString` (upb, C) | **0.64** |
| protobuf `FromString` | **1.02** |
| `json.dumps(dict)` (C accelerated) | 13.33 |
| `json.loads` | 9.92 |
| `json_format.MessageToJson` (proto → JSON) | 99.2 |
| `json_format.Parse` (JSON → proto) | 141.4 |

Protobuf is 2.5x smaller raw. After gzip the gap shrinks to 1.2x, because gzip removes most
of JSON's repeated key names (see [62-compression.md](62-compression.md)). The speed gap in
Python is mostly about where the code runs: upb does the whole message in C. The last two
rows are what a gRPC-JSON gateway pays in Python, 100-150x the binary path.

```mermaid
xychart-beta
    title "Order message size (bytes)"
    x-axis ["protobuf", "JSON", "protobuf gz", "JSON gz"]
    y-axis "bytes" 0 --> 1300
    bar [472, 1196, 338, 404]
```

## 3. HTTP/2: binary frames, streams and the connection preface

Every HTTP/2 frame has a 9-byte header: 24-bit length, 8-bit type, 8-bit flags, 1 reserved
bit and a 31-bit stream id (RFC 9113 §4.1). Stream 0 is the connection itself. Client-started
streams use odd ids, and ids are never reused (§5.1.1). The frame types gRPC uses:
DATA (0), HEADERS (1), RST_STREAM (3), SETTINGS (4), PING (6), GOAWAY (7) and WINDOW_UPDATE (8).
PRIORITY (2) is deprecated in RFC 9113. PUSH_PROMISE is unused by gRPC.

A connection starts with the client's 24-byte **preface** `PRI * HTTP/2.0\r\n\r\nSM\r\n\r\n`
and a SETTINGS frame. The server's preface is a SETTINGS frame (§3.4). **SETTINGS** "are not
negotiated; they describe characteristics of the sending peer" (§6.5): each side says what it
can receive. Over TLS the protocol is chosen with ALPN `h2` (§3.2, see
[40-tls13.md](40-tls13.md)). My experiments use cleartext "prior knowledge" (§3.3), which is
what `insecure.NewCredentials()` does. In grpc-go the client writes the preface and then its
SETTINGS in `newHTTP2Client` (`http2_client.go:445-470`). It sends only settings that differ
from the defaults (initial window, max header list size), and sends a connection
WINDOW_UPDATE if the connection window is larger than 65,535.

**Experiment: decode a real gRPC exchange.** A Go server with a hand-written `ServiceDesc`
(method `/demo.Svc/Unary`, `BytesValue` in and out) on 127.0.0.1:7000. The client makes
100 sequential unary calls on one connection, each with metadata `authorization: Bearer
...` and a unique `x-request-id`. Captured with `tcpdump -i lo`, and the TCP payload was
reassembled per direction and parsed by my frame parser with `hpack.Decoder`. First call:

| Dir | Frame | Flags | Stream | Len | Content |
|---|---|---|---|---|---|
| C→S | preface | | | 24 | `50 52 49 20 2a 20 48 54 54 50 2f 32 2e 30 ...` |
| S→C | SETTINGS | 0 | 0 | 6 | id 5 (MAX_FRAME_SIZE) = 16384 |
| C→S | SETTINGS | 0 | 0 | 0 | empty: client is happy with all defaults |
| S→C, C→S | SETTINGS | ACK | 0 | 0 | |
| C→S | HEADERS | END_HEADERS | 1 | 122 | `:method=POST :scheme=http :path=/demo.Svc/Unary :authority=127.0.0.1:7000 content-type=application/grpc user-agent=grpc-go/1.85.0 te=trailers authorization=... x-request-id=req-000000` |
| C→S | DATA | END_STREAM | 1 | 12 | `00 00000007` + `0a 05 68 65 6c 6c 6f` |
| S→C | HEADERS | END_HEADERS | 1 | 14 | `:status=200 content-type=application/grpc` |
| S→C | DATA | 0 | 1 | 12 | `00 00000007` + `0a 05 68 65 6c 6c 6f` |
| S→C | HEADERS | END_HEADERS, END_STREAM | 1 | 24 | `grpc-status=0 grpc-message=` (the trailers) |
| both | PING, PING ACK, WINDOW_UPDATE(0, +12) | | 0 | 8 / 4 | BDP probe, see section 6 |

The 12-byte DATA payload is the gRPC length prefix (section 5) and then the protobuf
`BytesValue{value: "hello"}`: field 1, LEN, 5 bytes. tshark's own dissector agrees and labels
the payload "GRPC Message: /demo.Svc/Unary, Request".

```mermaid
sequenceDiagram
    participant C as Client (grpc-go)
    participant S as Server (grpc-go)
    C->>S: TCP SYN, SYN-ACK, ACK
    S->>C: SETTINGS max_frame_size=16384
    C->>S: preface PRI * HTTP/2.0 + empty SETTINGS
    S->>C: SETTINGS ACK
    C->>S: SETTINGS ACK
    C->>S: HEADERS stream 1 (122 B, HPACK)
    C->>S: DATA stream 1, END_STREAM, 5-byte prefix + protobuf
    S->>C: WINDOW_UPDATE 0 and PING (BDP probe)
    S->>C: HEADERS stream 1 :status 200
    S->>C: DATA stream 1, 5-byte prefix + protobuf
    S->>C: HEADERS stream 1, END_STREAM, grpc-status 0 (trailers)
    C->>S: next call opens stream 3 (HEADERS only 17 B)
```

## 4. HPACK: a static table, a dynamic table and Huffman strings

HPACK (RFC 7541) removes repeated header bytes in three ways:

- A **static table** of 61 common header pairs (`:method: POST` is index 3, `:scheme: http`
  is 6). It is fixed by the spec, and `static_table.go` has 61 entries.
- A **dynamic table**, one per direction per connection, 4,096 bytes by default
  (`initialHeaderTableSize`, `encode.go:13`). It is a FIFO: new entries go in front, and the
  oldest are evicted when the size passes the limit (`evictOldest`, `tables.go:82`). An
  entry's size is `len(name) + len(value) + 32` (`HeaderField.Size`, `hpack.go:61-74`). The
  32 is the RFC's estimate of per-entry overhead.
- **Huffman coding** of literal strings, with a fixed code tuned for header text. The encoder
  uses it only when it is shorter (`appendHpackString`, `encode.go:217`).

The encoder `WriteField` (`encode.go:49`) searches both tables. On a full name+value match it
writes a 1-byte index (`0x80 | index` for indices below 127). Otherwise it writes a literal
and, if `shouldIndex` (`encode.go:139`: not marked sensitive and not bigger than the table),
adds it to the dynamic table. The decoder must mirror every insert and eviction exactly. This
is why HPACK state is per connection and why header frames must be decoded in order, even for
streams that were reset.

**Experiment: header bytes per request on one connection** (same capture as section 3; the
dynamic table state is read from my decoder after each HEADERS block):

| Request | HEADERS payload | Dynamic entries | Table bytes | Note |
|---|---|---|---|---|
| #1 | 122 B | 7 | 414 | everything as literal-with-indexing, Huffman |
| #2 | 17 B | 8 | 468 | `83 86 c4 c3 c2 c1 c0 bf` + new `x-request-id` literal |
| #10 | 17 B | 16 | 900 | |
| #50 | 17 B | 56 | 3,060 | |
| #61-#70 | 18 → 23 B | 67-75 | ~3,650-4,090 | indices pass 63, so each needs 2 bytes (`ff 00`) |
| #71 | **113 B** | 75 | 4,086 | table full: the shared headers were evicted |
| #72-#100 | 17 B | 75 | 4,086 | |

Response side: the response HEADERS shrink from 14 B to **2 B** (`88 c0`), and the trailers
from 24 B to **2 B** (`bf be`).

Request #2 decodes as: `83` `:method POST` (static 3), `86` `:scheme http` (static 6), then
`c4 c3 c2 c1 c0 bf` = dynamic indices 68..63, i.e. `:path`, `:authority`, `content-type`,
`user-agent`, `te`, `authorization`. The last 9 bytes are `7e` (literal with indexing, name =
dynamic entry) plus a Huffman-coded `req-000001`. The unique `x-request-id` is the pathology.
Each value is inserted (54 bytes per entry) and never reused. It pushes the useful entries
toward the old end of the FIFO, and at request #71 they fall out, so the whole set is sent
again as literals. This is inference from the table counts, but the pattern repeats exactly
when the table refills. HPACK has a "literal without indexing" form for this case, and
grpc-go's encoder does not use it for arbitrary metadata.

```mermaid
xychart-beta
    title "Request HEADERS bytes, one connection"
    x-axis "request number" ["1", "2", "10", "30", "60", "61", "63", "65", "66", "70", "71", "72", "100"]
    y-axis "bytes" 0 --> 130
    bar [122, 17, 17, 17, 17, 18, 20, 22, 23, 23, 113, 17, 17]
```

## 5. gRPC on HTTP/2: paths, 5-byte prefixes, trailers, deadlines and cancellation

The whole gRPC wire protocol fits on one page of `doc/PROTOCOL-HTTP2.md`:

- **Request** = Request-Headers, \*Length-Prefixed-Message, EOS. Headers are `:method POST`,
  `:path /Service/Method`, `content-type application/grpc[+proto]`, `te trailers` ("Used to
  detect incompatible proxies"), and optionally `grpc-timeout`, `grpc-encoding` and custom
  metadata. grpc-go builds them in `createHeaderFields` (`http2_client.go:556`; `te` at `:612`,
  `grpc-timeout` at `:640`).
- **Length-Prefixed-Message** = Compressed-Flag (1 byte) + Message-Length (4 bytes, big
  endian) + Message. grpc-go writes it in `msgHeader` (`rpc_util.go:877`) and reads it in
  `parser.recvMsg` (`rpc_util.go:783`). That function rejects lengths above the receive limit
  (4 MiB by default) with `ResourceExhausted` *before* allocating. The doc stresses: "DATA frame
  boundaries have no relation to Length-Prefixed-Message boundaries". With
  `grpc-encoding: gzip`, the flag is 1 and each message is compressed separately ("Compression
  contexts are NOT maintained over message boundaries"), so small messages compress poorly
  (section 2's 472 → 338 B shows the scale).
- **Response** = (Response-Headers, \*Length-Prefixed-Message, Trailers) or
  **Trailers-Only**. "Status must be sent in Trailers even if the status code is OK." The
  status lives in trailers because a streaming server only knows the outcome at the end, after
  the body has been sent. The HTTP `:status` is 200 even for errors. On the server,
  `writeStatus` (`http2_server.go:1098`) puts `grpc-status` and `grpc-message` in a HEADERS
  frame with END_STREAM. If no response headers were sent yet, the server merges everything
  into one Trailers-Only frame.
- **RST_STREAM** ends one call without touching the others. `http_util.go:55-68` maps
  HTTP/2 error codes to gRPC codes: CANCEL → `Canceled`, REFUSED_STREAM → `Unavailable`
  (safe to retry, the server never saw it), ENHANCE_YOUR_CALM → `ResourceExhausted`.

**Deadlines.** A client deadline is sent as a relative **`grpc-timeout`** header, "positive
integer as ASCII string of at most 8 digits" plus a unit `H M S m u n`. `EncodeDuration`
(`internal/grpcutil/encode_duration.go:41`) picks the finest unit whose value fits in
`maxTimeoutValue = 99,999,999`, so 100 ms is sent as about `99993691n` nanoseconds (the time
already spent is subtracted). The server parses it in `operateHeaders`
(`http2_server.go:452`), makes the handler's context with `context.WithTimeout`
(`http2_server.go:536`), and arms a timer (`:606-608`). When the timer fires, the server
closes the stream with **RST_STREAM CANCEL** itself. The client enforces its own deadline in
parallel. A relative timeout avoids depending on synchronized clocks, and each hop subtracts
its own elapsed time when it propagates the context.

**Cancellation.** If the client's context is cancelled, `ClientStream.Close(err)` resets the
stream with `ErrCodeCancel` (`internal/transport/client_stream.go:107`). The server's
`handleRSTStream` cancels the handler's context. Nothing else on the connection is affected.

**Experiment: 100 ms deadline on a 300 ms handler, then an explicit cancel at 50 ms.** The
handler selects on `time.After(300ms)` vs `ctx.Done()` and logs what it sees.

```text
client: after 101ms: code=DeadlineExceeded msg="stream terminated by RST_STREAM with error code: CANCEL"
client: cancel after 50ms: code=Canceled
server: handler start, has deadline=true remaining=100ms md=[]     <- grpc-timeout is consumed by the transport, not shown as metadata
server: ctx.Done after 100.5ms: context canceled
server: handler start, has deadline=false remaining=0s md=[]
server: ctx.Done after 50.4ms: context canceled
```

The frames (tshark, time relative to capture start):

| t (ms) | Dir | Frame | Stream | Detail |
|---|---|---|---|---|
| 0.61 | C→S | HEADERS | 3 | `... te=trailers grpc-timeout=99993691n` |
| 0.61 | C→S | DATA | 3 | `00 0000000b` + `0a 09 "sleep:300"` |
| **101.14** | **S→C** | **RST_STREAM** | 3 | error 8 (CANCEL), sent by the **server's** deadline timer |
| 101.28 | C→S | HEADERS | 5 | next call, no `grpc-timeout` |
| **151.67** | **C→S** | **RST_STREAM** | 5 | error 8 (CANCEL), client `cancel()` 50 ms later |

The handler never sent a status in either case. The work stopped at the deadline on both sides
of the wire.

```mermaid
sequenceDiagram
    participant A as Client app
    participant CT as Client transport
    participant ST as Server transport
    participant H as Handler
    A->>CT: Invoke with ctx deadline 100 ms
    CT->>ST: HEADERS grpc-timeout 99993691n, DATA
    ST->>H: ctx = WithTimeout(99.99 ms)
    Note over H: sleeping 300 ms
    ST-->>ST: timer fires at about 100 ms
    ST->>CT: RST_STREAM CANCEL
    ST->>H: ctx.Done, context canceled
    CT->>A: DEADLINE_EXCEEDED after 101 ms
```

## 6. Flow control: two windows, WINDOW_UPDATE, and the BDP estimator

HTTP/2 flow control is credit based and **hop by hop** (RFC 9113 §6.9). The receiver
grants bytes, and the sender may only send DATA up to the credit. There are two windows, one
per stream and one for the whole connection, both 65,535 bytes at start (§6.9.2).
SETTINGS_INITIAL_WINDOW_SIZE changes the per-stream starting window (even for open streams,
which can go negative). Only WINDOW_UPDATE on stream 0 grows the connection window. The RFC
deliberately does not say *when* to send updates (§5.2.1 item 7). That is implementation
policy, and grpc-go's policy is:

- **Sender** (`loopyWriter`, `controlbuf.go:656`): one goroutine owns the socket. It
  round-robins over `activeStreams`, and `processData` (`:1081`) writes at most
  `min(16 KiB, stream quota, connection quota)` per turn. A stream that runs out of stream
  quota is parked as `waitingOnStreamQuota` until a WINDOW_UPDATE for it arrives
  (`incomingWindowUpdateHandler`, `:790`). The writer batches small writes until it has 1,000
  bytes or nothing is left (`minBatchSize`, `:706`).
- **Receiver, connection level** (`trInFlow.onData`, `flowcontrol.go:90`): the window is
  credited back as soon as data *arrives*, after `limit/4` unacked bytes. The comment in
  `handleData` (`http2_client.go:1233`) explains why: "Decoupling the connection flow control
  will prevent other active(fast) streams from starving in presence of slow or inactive
  streams."
- **Receiver, stream level** (`inFlow.onRead`, `flowcontrol.go:185`): credit is returned only
  when the *application reads*, also in `limit/4` chunks. A slow reader therefore throttles
  exactly its own stream.
- **BDP estimator** (`bdp_estimator.go`). A fixed 64 KiB window caps throughput at
  64 KiB per RTT. So when the first DATA of a measurement cycle arrives, `add` returns true
  and the receiver sends a PING with the magic payload `02 04 10 10 09 0e 07 07`. When the ACK
  comes back, `calculate` has the RTT and the bytes received in it. If the sample is at least
  `beta = 0.66` of the current estimate and bandwidth is at a new maximum, the window becomes
  `gamma = 2 ×` sample, up to `bdpLimit = 16 MiB`. `updateFlowControl` (`http2_client.go:1201`)
  then sends a connection WINDOW_UPDATE and a SETTINGS with the new initial window. Setting
  `WithInitialWindowSize` disables all of this (`StaticWindowSize`).

**Experiment: one server stream, fast vs slow reader.** The server sends 64 KiB messages as
fast as `SendMsg` allows. The fast reader takes 400 of them; the slow reader takes 40 and
sleeps 50 ms after each one. I captured the control frames.

| | Fast reader | Slow reader (50 ms/msg) |
|---|---|---|
| received | 26,214,400 B in **190 ms** (~138 MB/s) | 2,621,440 B in 2,031 ms |
| client SETTINGS with new INITIAL_WINDOW_SIZE | 6 | 1 (131,070) |
| client WINDOW_UPDATE frames seen | ≥229 | ≥160 |
| client PING frames (BDP probes + acks) | ≥114 | ≥42 |

(The capture used `-s 128`, so a frame header deep inside a large segment can be cut off.
The counts are lower bounds. The window sequence below is exact.)

The fast reader's window grows at each BDP sample, each time ≈ 2 × the bytes seen in one
ping round trip:

| t (ms) | 2.7 | 6.3 | 8.9 | 13.5 | 20.0 | 41.3 |
|---|---|---|---|---|---|---|
| SETTINGS_INITIAL_WINDOW_SIZE | 131,070 | 229,412 | 393,310 | 655,450 | 1,015,952 | 1,573,080 |

The first value is exactly 2 × 65,535: the first sample was one full default window. After
41 ms the estimate stopped growing at 1.5 MiB. I infer that loopback bandwidth samples
stopped setting a new `bwMax`, which the update requires. For the slow reader, the pattern
repeats every ~50.5 ms. Each read returns credit on **stream 1** as two updates of about 32 KiB
(32,773 + 32,777, the `limit/4` threshold of a 128 KiB window), and the connection-level
updates follow. The stream never gets more than ~128 KiB ahead of the reader, so the server's
`SendMsg` blocks. Memory stays bounded however slow the consumer is.

```mermaid
xychart-beta
    title "BDP estimator: stream window (KiB)"
    x-axis "ms after stream start" ["2.7", "6.3", "8.9", "13.5", "20.0", "41.3"]
    y-axis "KiB" 0 --> 1600
    line [128, 224, 384, 640, 992, 1536]
```

A side effect shows up in section 3's capture of tiny unary calls. Every call starts a new
BDP cycle, so every call also carries PING + PING ACK + a 12-byte WINDOW_UPDATE in each
direction. Per call on the wire (frame headers included), the client sent 47 B of
HEADERS+DATA and **47 B of PING/WINDOW_UPDATE**; the server sent 43 B of
HEADERS+DATA+trailers and 47 B of control frames. On a LAN this costs nothing. It also
explains why proxies that rate-limit PINGs needed the comment at `http2_client.go:1244` ("Avoid
excessive ping detection (e.g. in an L7 proxy) by sending a window update prior to the BDP
ping").

## 7. Multiplexing: one connection vs many, and TCP head-of-line blocking

**Experiment: small unary RPCs, one shared connection vs a new connection per RPC.** 16-byte
payload, localhost, Go client and server (v1.85.0). Four interleaved rounds:

| Mode | Concurrency | RPC/s (4 runs) | p50 latency | p99 latency |
|---|---|---|---|---|
| one connection | 1 | 15,462 / 18,504 / 22,593 / 25,622 | 28-45 µs | 115-529 µs |
| one connection | 64 | 42,036 / 40,657 / 48,059 / 52,723 | 1.06-1.39 ms | 2.8-5.5 ms |
| connection per RPC | 1 | 2,368 / 2,123 / 2,613 | 307-359 µs | 1.1-1.6 ms |
| connection per RPC | 64 | 3,026 / 2,967 / 3,337 / 3,368 | 18-21 ms | 34-37 ms |

CPU per RPC (client user+sys from `/usr/bin/time` plus server ticks from `/proc/pid/stat`):
shared connection at c=64, 20,000 RPCs in 0.17 s + 0.19 s = **18 µs/RPC**. Connection per RPC
at c=64, 4,096 RPCs in 0.68 s + 0.46 s = **278 µs/RPC**, 15x more. The connection cost is
the TCP handshake, the HTTP/2 preface and SETTINGS exchange, a cold HPACK table (122-byte
headers instead of 17), goroutines and buffers, all on one vCPU. With 64 callers on one
connection, the RPCs share one writer goroutine. Its batching (`minBatchSize`) turns many
frames into one `write()`, which is why c=64 gets 2-3x the throughput of c=1. p50 grows
because on one CPU the 64 callers wait for each other.

**Head-of-line blocking.** Multiplexing has a cost on a lossy path. HTTP/2 streams are
independent at the frame level, but they all share one TCP byte stream. When a segment is
lost, the kernel holds back every later byte until the retransmission arrives
([41-tcp.md](41-tcp.md) section 4), and that includes frames of streams that lost nothing.
QUIC/HTTP/3 fixes this by making streams a transport concept
([18-proxies-nginx-envoy-quic.md](18-proxies-nginx-envoy-quic.md) section 7).

**Experiment: 8 server streams on a lossy link.** First attempt: loopback in a namespace
with `iptables -A OUTPUT -o lo -p tcp ! --syn -m statistic --mode random --probability 0.03
-j DROP`. iptables dropped 306 packets, but loopback RTT is tens of µs and recovery took at
most 6 ms (max message latency 6 ms on one connection, 12 ms on eight). Nothing was visible,
so I switched to a link with a real RTT. Two namespaces are joined by two TUN devices and a
Python relay that adds **20 ms one-way delay** and drops **2%** of non-SYN TCP segments in
both directions. Ping gives `rtt avg 40.37 ms`. Each of 8 server-streaming calls gets 600
messages of 64 B, one every 5 ms, each stamped with its send time. Both namespaces share the
same clock, so one-way latency is exact. "One" puts the 8 streams on one connection; "many"
uses 8 connections.

| Run | Mode | p50 | p90 | p99 | max | 20-ms windows where **all 8** streams were > 30 ms | Streams stalled together (mean) |
|---|---|---|---|---|---|---|---|
| 1 | one connection | 39.0 | 95.9 | 142.8 | 157 | **76 of 108** | **7.97** |
| 1 | 8 connections | 22.4 | 52.8 | 87.5 | 138 | 0 of 166 | 1.48 |
| 2 | one connection | 29.0 | 55.4 | 86.2 | 98 | **62 of 119** | **7.95** |
| 2 | 8 connections | 23.2 | 54.1 | 88.7 | 132 | 0 of 163 | 1.50 |

(latency in ms; the floor is the 20 ms one-way delay)

Per-stream maximum latency in consecutive 20 ms windows (run 1, windows 10-21; 0 = nothing
arrived in that window):

```text
one conn   s0: 23 23  0  0 69 30  0  0  0 82 36 46
           s1: 23 23  0  0 69 30  0  0  0 82 36 40      <- identical: every loss stalls all 8
many conns s0: 20 20 20 20 20 20 20 20 20 20 20 20
           s1: 20 20 20 20 20 20 20  0  0 72 20 23      <- each stream stalls on its own losses
```

On one connection, a stall is almost always shared by all 8 streams (7.97 of 8 on average).
With separate connections a loss stalls only the stream that owns the segment, and the median
stays near the 20 ms floor. There is a second cost too. One connection takes the losses of
all 8 flows, so its congestion window keeps getting cut and it spends more time in recovery.
I infer this is why run 1's p50 is 39 ms rather than ~22 ms; I did not trace cwnd here. The
tails (p99) are similar, because the stream that owns a lost segment waits for the
retransmission either way.

```mermaid
xychart-beta
    title "Message latency, 2% loss, 40 ms RTT (run 1)"
    x-axis ["one p50", "many p50", "one p90", "many p90", "one p99", "many p99"]
    y-axis "ms" 0 --> 160
    bar [39.0, 22.4, 95.9, 52.8, 142.8, 87.5]
```

## 8. Long-lived connections: keepalive, GOAWAY, name resolution, balancing, retries

gRPC connections live for hours, so the library has to detect dead peers, shed old
connections, and spread calls across backends.

**Keepalive.** The client sends an HTTP/2 PING after `Time` without reads and closes the
connection if no ACK arrives within `Timeout` (`http2_client.go:1812`). It is off by default
(`defaultClientKeepaliveTime = infinity`, `defaults.go`). The minimum allowed `Time` is 10 s
(`dialoptions.go:577`). It also sets `TCP_USER_TIMEOUT` to the same timeout
(`http2_client.go:287`). The server polices clients (`handlePing`, `http2_server.go:885`).
A ping that comes sooner than `EnforcementPolicy.MinTime` (default **5 min**,
`defaultKeepalivePolicyMinTime`) after the previous one is a "strike". More than
`maxPingStrikes = 2` strikes (`:881`) gets a **GOAWAY ENHANCE_YOUR_CALM "too_many_pings"**.
Any data or header frame the server writes resets the strikes (`setResetPingStrikes`,
`:279`, `:1185`). A busy stream is therefore never punished.

**GOAWAY and graceful drain.** `MaxConnectionAge` (±10% jitter, `getJitter`, `:1508`) makes
the server call `Drain("max_age")`. `outgoingGoAwayHandler` (`:1407`) first sends GOAWAY with
last-stream-id 2^31-1 and a PING with payload `01 06 01 08 00 03 03 09`. Once the ACK
returns (so any stream the client started in flight has arrived), it sends a second GOAWAY
with the real last stream id. The client stops using the connection and opens a new one for
new calls (`handleGoAway`, `http2_client.go:1399`). Calls already running continue until
`MaxConnectionAgeGrace`. This is how a fleet re-balances after scale-out: long-lived
connections otherwise pin clients to old backends.

**Experiment: keepalive and max-age, from tcpdump.** Client keepalive `Time=10s,
Timeout=5s` against a default server. The server stream sends a message every 25 s, then in
a second run every 50 s. A third server has `MaxConnectionAge=2s, Grace=5s` and a stream
with a message every 5 s.

| Case | What happened on the wire | Client result |
|---|---|---|
| keepalive, data every 25 s | PINGs at 10.0, 20.0, 35.0, 45.0, 60.0, 70.0 s, all ACKed | stream ended normally at 75.0 s (EOF) |
| keepalive, data every 50 s | PINGs at 10.0, 20.0, 30.0 s, then at **30.01 s** server sends GOAWAY code 11 (ENHANCE_YOUR_CALM) `"too_many_pings"` | `Unavailable` after 31.0 s; grpc-go logs the ERROR from `handleGoAway` |
| MaxConnectionAge 2 s | **1.845 s**: GOAWAY(last=2147483647, NO_ERROR) + PING `0106010800030309`; client ACKs; GOAWAY(last=1) | the running stream was cut at **7.845 s**: `Unavailable ... received prior goaway: code: NO_ERROR, debug data: "max_age"` |

The strikes count matches the code. The client's BDP ping at connection start was the
"first" ping. The pings at 10, 20 and 30 s each came less than 5 min after the previous one,
and no server write happened in between, so they were strikes 1, 2 and 3, and 3 > 2. In the
max-age run the force-close came 6.0 s after the first GOAWAY, not 5 s. I did not find where
the extra second comes from.

**Name resolution and load balancing.** A target such as `dns:///svc.example:443` is
handed to a **resolver**. The DNS one (`internal/resolver/dns/dns_resolver.go`) looks up A/AAAA
records and can read a service config from a TXT record `_grpc_config.<host>` (`:79`). It
re-resolves at most every 30 s (`MinResolutionInterval`, `:52`), and only when asked
(`ResolveNow`, e.g. after a connection drops). It does not follow DNS TTLs. The address
list goes to a **balancer**, which creates **SubConns** (one HTTP/2 connection per backend)
and publishes a **picker** that is called for every RPC:

- **pick_first** (the default; `balancer/pickfirst/pickfirst.go`) connects to the addresses
  in order. It interleaves IPv6 and IPv4 (`interleaveAddresses`, `:413`), starts the next
  attempt after 250 ms if the current one has not finished ("happy eyeballs",
  `connectionDelayInterval`, `:65`), and keeps only the winner. All calls share that one
  connection, which is why one client can pin to one backend.
- **round_robin** (`balancer/roundrobin/roundrobin.go:50-54`) is now built from
  `endpointsharding` with a pick_first child per endpoint, and its picker rotates over the
  READY ones. This is per-call (L7) balancing over long-lived connections. An L4 load balancer
  in front cannot do it, since it sees one TCP connection. Envoy can do it as a gRPC-aware proxy
  ([18-proxies-nginx-envoy-quic.md](18-proxies-nginx-envoy-quic.md) section 5).

```mermaid
flowchart TD
    tgt["target dns:///svc:443"] --> rsv["DNS resolver<br/>A/AAAA + optional TXT _grpc_config<br/>re-resolve at most<br/>every 30 s"]
    rsv -- "address list + service config" --> bal["balancer<br/>pick_first or round_robin"]
    bal --> sc1["SubConn 1<br/>HTTP/2 conn to 10.0.0.1"]
    bal --> sc2["SubConn 2<br/>HTTP/2 conn to 10.0.0.2"]
    bal -- "publishes" --> pk["picker"]
    call["each RPC"] --> pk
    pk -- "READY SubConn" --> sc1
    pk -- "or" --> sc2
    sc1 -. "GOAWAY or broken" .-> rsv
```

**Retries and hedging.** Retries are opt-in through the service config
(`retryPolicy`: `maxAttempts`, `initialBackoff`, `maxBackoff`, `backoffMultiplier`,
`retryableStatusCodes`). `csAttempt.shouldRetry` (`stream.go:813`) refuses once the call is
**committed**, i.e. once response headers or data have reached the application, since a
retry could then duplicate visible output. It retries *transparently*, without a policy and
without counting, when the first attempt never reached the server (`Unprocessed`, for example
a stream refused by GOAWAY). It honours the server's `grpc-retry-pushback-ms` trailer.
Otherwise it waits `min(initial × multiplier^n, max) × uniform(0.8, 1.2)` (`:886-893`). A
channel-wide token bucket (`retryThrottler.throttle`, `clientconn.go:1777`) stops retries
when the recent failure ratio is high, so retries cannot multiply load during an outage.
**Hedging** (send a second attempt *before* the first fails, gRFC A6) is part of the
service-config format, but grpc-go does not implement it yet: `stream.go:718` says "TODO(hedging):
hedging will have multiple attempts simultaneously". I did not run a retry experiment; this
paragraph is from source only.

## Things that make gRPC / HTTP/2 / protobuf special

- **The schema is not in the bytes.** Field numbers and six wire types are enough to skip
  anything unknown, so a v1 proxy carries v2 fields through unchanged (23 → 26 B round trip
  with `email` and `roles` intact). Converting to JSON drops them.
- **Small numbers are cheap, negative int32 is not.** 1-byte tags for fields 1-15, 1-byte
  varints below 128, 10 bytes for any negative `int32`, and zigzag (`sint32`) brings 1,000
  negatives from 9,994 to 1,941 bytes.
- **Headers become indices.** After the first call, a 9-header request costs 17 bytes and a
  response's headers and trailers 2 bytes each. One unique-per-call header slowly flushes the
  4 KiB table and forces a 113-byte re-send every ~70 calls.
- **Status in trailers.** `grpc-status` arrives after the body, so streaming RPCs can fail
  late, and any proxy in the path must support HTTP trailers (hence `te: trailers`).
- **Deadlines cross the wire.** `grpc-timeout` is relative, the server enforces it with its own
  timer and RST_STREAM, and the handler's context is cancelled within ~0.5 ms of the client's
  100 ms deadline.
- **Two flow-control windows plus a BDP probe.** Stream credit follows application reads, and
  connection credit follows arrival. grpc-go grows the window from 64 KiB to 1.5 MiB in 41 ms
  using PING round trips as a bandwidth probe.
- **One connection is fast but shares fate.** It is 15x cheaper in CPU per RPC than a connection per
  call, but on a 2%-loss, 40 ms path all 8 multiplexed streams stalled together in 62-76 of
  ~110 windows, against 0 with separate connections.

## Where to start reading

1. `grpc/grpc` `doc/PROTOCOL-HTTP2.md`: the whole gRPC wire protocol in ~250 lines.
2. `protobuf-go/encoding/protowire/wire.go`: tags, varints, zigzag and `ConsumeFieldValue`.
3. `protobuf-go/internal/impl/decode.go` (`unmarshalPointer`) and `codec_gen.go` (packed
   slices): how unknown fields and packed repeated fields are handled.
4. RFC 9113 §4-6: frame header, streams, flow control, SETTINGS, PING, GOAWAY.
5. `x/net/http2/hpack/encode.go` (`WriteField`) and `tables.go`, read alongside RFC 7541.
6. `grpc-go/internal/transport/http2_client.go`: `newHTTP2Client`, `createHeaderFields`,
   `handleData`, `operateHeaders`, `handleGoAway`, `keepalive`.
7. `grpc-go/internal/transport/controlbuf.go` (`loopyWriter.processData`) and `flowcontrol.go`,
   then `bdp_estimator.go`.
8. `grpc-go/internal/transport/http2_server.go`: `operateHeaders` (deadline), `handlePing`
   (strikes), `keepalive` and `outgoingGoAwayHandler` (two-phase drain).
9. `grpc-go/balancer/pickfirst/pickfirst.go`, `balancer/roundrobin/roundrobin.go`, and
   `stream.go` (`shouldRetry`).
10. For OTLP, which is a gRPC service on port 4317, see [12-otel-collector.md](12-otel-collector.md)
    section 4.

---

[← 64. Temporal](64-durable-execution-temporal.md) · [Index](README.md) · [66. Gossip and SWIM →](66-gossip-swim.md)
