# The OpenTelemetry Collector: a pipeline engine for telemetry

Source read: `open-telemetry/opentelemetry-collector` at `d8615c9` (2026-11-03), a shallow
clone. From `open-telemetry/opentelemetry-collector-contrib` at `4b5cae9` (2026-11-03), a
blobless sparse checkout of `extension/storage/filestorage` only.
Experiments: the prebuilt **otelcol 0.164.0** release (core distribution, linux-amd64) and
**otelcol-contrib 0.164.0** (for the `file_storage` extension). I sent OTLP/HTTP JSON
with a 60-line Python script (`send.py`, standard library only) and read the collector's
own metrics on `:8888` and the `zpages` extension on `:55679`. Five small configurations:
batching (A), memory limiter (B), retries and a full queue (C), persistent queue across a
restart (D), and exporter-side batching (E).

## What it is

Applications that are instrumented with OpenTelemetry send **traces, metrics, logs and
profiles**. The Collector is a separate program that sits between the applications and
the backends that store the data (Jaeger, Prometheus, a vendor's OTLP endpoint).
It receives data in many formats, changes it (adds attributes, removes fields, samples,
batches) and sends it on to one or more destinations.

You get one binary, configured with YAML, that you can run as:

- an **agent** next to each application (a sidecar or a DaemonSet), close to the source,
- a **gateway**, a central pool that every agent sends to.

Inside, there are four kinds of plug-in **components** and one kind of helper:

| Kind | Job | Examples in the core release |
|---|---|---|
| Receiver | Gets data into the collector: listens on a port or pulls from a source | `otlp`, `prometheus`, `host_metrics`, `file_log` |
| Processor | Changes the data on its way through a pipeline | `batch`, `memory_limiter`, `attributes`, `filter`, `transform` |
| Exporter | Sends the data out | `otlp_grpc`, `otlp_http`, `debug`, `prometheus_remote_write` |
| Connector | An exporter of one pipeline that is also a receiver of another | `forward` (core); `span_metrics`, `count`, `routing` (contrib) |
| Extension | Not in the data path: health checks, auth, storage, zPages, pprof | `health_check`, `zpages`, `pprof`, `file_storage` (contrib) |

(The names come from `otelcol components` on the 0.164.0 binaries. Component names in
this release are snake_case, for example `otlp_http`. Older configurations use `otlphttp`.)

Analogy: a post-sorting office. Receivers are the mail slots. Each pipeline is a conveyor
belt with a fixed order of stations (the processors). At the end of the belt, a splitter
puts copies into the outgoing vans (the exporters). Each van has its own waiting area (the
sending queue) and a driver who tries again when the road is closed (retries). A connector
is a chute from the end of one belt to the start of another.

This is the configuration of experiment A, drawn as the graph that the collector built
from it:

```mermaid
flowchart TD
    otlp["receiver otlp<br/>(one node, shared)"] --> capT["capabilities node<br/>pipeline traces<br/>MutatesData = true"]
    otlp --> capN["capabilities node<br/>pipeline traces/nobatch<br/>MutatesData = false"]
    capT --> batch["processor batch<br/>(one instance per pipeline)"]
    batch --> fanT["fanout node<br/>traces"]
    fanT --> debug["exporter debug<br/>(one node per signal)"]
    fanT --> fwd["connector forward<br/>traces → traces"]
    capN --> fanN["fanout node<br/>traces/nobatch"]
    fanN --> debug2["exporter debug/two"]
    fwd --> capF["capabilities node<br/>traces/after_forward"]
    capF --> fanF["fanout node<br/>traces/after_forward"]
    fanF --> debug
```

The `zpages` extension in that config is not part of the graph; section 1 explains why.

## 1. From YAML to a graph of components

The `service::pipelines` section of the config is a list of pipelines. Each pipeline has a
signal (`traces`, `traces/nobatch`, ...), receivers, an ordered list of processors and
exporters. `graph.Build` (`service/internal/graph/graph.go:78`) turns that list into one
directed graph (`gonum` `simple.DirectedGraph`) in three steps.

**1. `createNodes` (`graph.go:101`).** It makes one node per component *instance*. Node IDs
are 64-bit FNV-1a hashes of the attributes that make an instance unique
(`service/internal/attribute/attribute.go:27`). Which attributes are included decides
which components are shared:

| Node | ID comes from | Effect |
|---|---|---|
| Receiver | kind + signal + component ID | One `otlp` receiver instance is shared by every traces pipeline that lists it |
| Processor | kind + signal + **pipeline ID** + component ID | Each pipeline gets its own `batch` instance, even with the same config |
| Exporter | kind + signal + component ID | One `debug` exporter instance is shared by every traces pipeline that lists it |
| Connector | kind + input signal + output signal + component ID | One instance for each pair of signals it connects |

The function also checks connectors. A connector listed as an exporter in pipeline X
must be listed as a receiver in some pipeline Y, and its factory must support the
X→Y signal pair. Otherwise you get `connector "x" used as exporter in [...] pipeline but
not used in any supported receiver pipeline`.

**2. `createEdges` (`graph.go:268`).** Every pipeline gets two virtual nodes:

- a **capabilities node** after its receivers. It is the "first consumer" of the pipeline and
  reports whether anything downstream changes the data (`capabilities.go`).
- a **fanout node** in front of the exporters. "Always inserts a fanout node before any
  exporters. If there is only one exporter, the fanout node is still created and acts as a
  noop" (`graph.go:283`).

Edges go receiver → capabilities → processor 1 → ... → processor n → fanout → each exporter.

**3. `buildComponents` (`graph.go:297`).** It sorts the graph topologically and builds the
nodes in *reverse* order (`slices.Backward(nodes)`, `graph.go:303`). An exporter is created
first, so that the processor in front of it can be given the exporter as its "next
consumer", and so on back to the receiver. A cycle (for example, two connectors that
feed each other) fails here with `cycleErr`. The capabilities node is built last for each
pipeline. It ORs the `MutatesData` flag of every processor and of the fanout node
(`graph.go:317`).

**Start and stop order.** `StartAll` starts nodes in reverse topological order: exporters
first, receivers last. "Always start receivers after non-receivers, to avoid cases where a
shared receiver is started from one pipeline and starts sending to another, not yet
started pipeline" (`graph.go:413`). `ShutdownAll` stops nodes in topological order:
receivers first, so that no new data arrives while the queues drain.

**Extensions** are not in the graph. `service.Start` (`service/service.go:232`) starts them
*before* the pipelines. That way a pipeline component can look up an extension it depends
on (an authenticator, or the storage for a persistent queue) when it starts. Extensions
are ordered among themselves by a separate dependency graph (`service/extensions/graph.go:28`,
from `Dependencies()`). After the pipelines start, the service calls
`NotifyPipelineReady()` on every extension that implements `PipelineWatcher`. A
`health_check` extension uses that signal to report readiness. On shutdown the order is
reversed: `NotifyPipelineNotReady`, pipelines, then extensions (`service.go:294-304`).

**Partial reload is new.** `Graph.UpdateReceivers` (`graph.go:515`) rebuilds only the
receiver nodes whose config changed, without restarting processors or exporters
(`otelcol/collector.go:353`, design in `docs/rfcs/partial-reload.md`). I did not test it.

### Experiment: the graph from experiment A, seen through zPages

Config A has three traces pipelines: `traces` (otlp → batch → debug + forward),
`traces/nobatch` (otlp → debug/two) and `traces/after_forward` (forward → debug).
`curl localhost:55679/debug/pipelinez`, with the HTML tags removed:

```
FullName             | InputType | MutatesData | Receivers           | Processors | Exporters
traces               | traces    | true        | otlp                | → batch →  | debug forward (connector)
traces/after_forward | traces    | false       | forward (connector) | →          | debug
traces/nobatch       | traces    | false       | otlp                | →          | debug/two
```

`MutatesData` is the capabilities node's value. It is `true` only for the pipeline that
contains `batch`, because the batch processor declares `MutatesData: true`
(`processor/batchprocessor/batch_processor.go:166`).

After 657 spans went in, the metrics showed how the shared nodes behave:

```
otelcol_receiver_accepted_spans{receiver="otlp",transport="http"} 657
otelcol_exporter_sent_spans{exporter="debug"} 1314
otelcol_exporter_sent_spans{exporter="debug/two"} 657
```

The receiver counted each span once, although two pipelines got it. The `debug` exporter
got every span **twice**: once directly from `traces`, and once through `forward` →
`traces/after_forward`. It is one instance with two incoming edges, and its counter adds
up both.

## 2. pdata: a typed view over the OTLP message

All components exchange data as `pdata` (`pdata/ptrace`, `pmetric`, `plog`, `pprofile`).
`ptrace.Traces` is **not** a converted, "internal" format. It is the OTLP
`ExportTraceServiceRequest` message itself, with a small handle around it:

```go
// pdata/internal/generated_wrapper_exporttraceservicerequest.go:9
type TracesWrapper struct {
	orig  *ExportTraceServiceRequest
	state *State
}
// pdata/ptrace/generated_traces.go:21
type Traces internal.TracesWrapper
```

Every nested type follows the same pattern. `ptrace.Span` is
`struct { orig *internal.Span; state *internal.State }` (`ptrace/generated_span.go:22`).
`rs.ScopeSpans().At(0).Spans().At(3)` gives you a new 16-byte handle that points *into*
the same tree. Nothing is copied. Handles are values, but they act like references:
"This is a reference type, if passed by value and callee modifies it the caller will see
the modification" (`generated_span.go`).

**The underlying structs are no longer gogo-protobuf structs.** Older notes (and the
task's own wording) say pdata "wraps the protobuf-generated structs". That was true until
`v0.139.0`. The changelog says "`pkg/pdata`: Remove usage of gogo proto and generate the
structs with pdatagen (#14078)" (`CHANGELOG.md:959`). Today `internal/cmd/pdatagen`
generates both the Go structs and their codecs, for example:

- `type Span struct { TraceState string; Name string; Attributes []KeyValue; Events []*SpanEvent; ... }`
  (`pdata/internal/generated_proto_span.go:21`)
- `func (orig *Span) UnmarshalProto(buf []byte) error` (`:490`): a hand-shaped
  field-number `switch` over `proto.ConsumeTag`, with no reflection.
- `MarshalProto`, `SizeProto`, `MarshalJSON`, `UnmarshalJSON`, `CopySpan`, `DeleteSpan`
  next to it.

The layout is still exactly the OTLP protobuf schema. Only the code that reads and writes
it has changed. Removing gogo also removed reflection that disabled Go's dead-code
elimination (changelog entry #12747 for the OTLP receiver).

**State is shared by the whole tree.** The `*State` pointer is passed down to every child
handle, so one flag covers the whole message (`pdata/internal/state.go`):

```go
stateReadOnlyBit      = uint32(1 << 0)
statePipelineOwnedBit = uint32(1 << 1)
func (st *State) AssertMutable() {
	if st.state&stateReadOnlyBit != 0 {
		panic("invalid access to shared data")
	}
}
```

Every generated setter starts with `ms.state.AssertMutable()`. After a fanout calls
`td.MarkReadOnly()` (section 3), a processor that tries to change the data panics. It
does not change memory that another goroutine is reading.

**Optional pooling.** With the alpha feature gate `pdata.useProtoPooling` (since
v0.133.0, `pdata/metadata.yaml:15`), `NewSpan()` takes structs from a `sync.Pool`
(`generated_proto_span.go:48`). `State` also has a reference count (`Ref`/`Unref`). The
service wraps every processor, exporter and connector in a `refconsumer`
(`service/internal/graph/exporter.go:78`). It marks data "pipeline owned" when it enters,
and when the last reference is dropped it calls `DeleteExportTraceServiceRequest` to give
the structs back to the pools (`pdata/xpdata/pref/traces.go:24-31`). The exporter's memory
queue takes its own reference while a request waits (`queue/memory_queue.go`,
`mq.refCounter.Ref(el)`), so pooled memory is not reused while it is still queued.

```mermaid
flowchart TD
    h["ptrace.Traces (handle)<br/>orig + state"] --> req["internal.ExportTraceServiceRequest<br/>ResourceSpans []*ResourceSpans"]
    h --> st[("internal.State<br/>readOnly bit, pipelineOwned bit, refs")]
    req --> rs["ResourceSpans<br/>Resource, ScopeSpans []*ScopeSpans"]
    rs --> ss["ScopeSpans<br/>Scope, Spans []*Span"]
    ss --> sp["Span<br/>TraceId [16]byte, Name, Attributes []KeyValue ..."]
    sh["ptrace.Span (handle)<br/>from .At(i)"] --> sp
    sh --> st
    wire["OTLP bytes on the wire"] -- "UnmarshalProto / UnmarshalJSON<br/>(generated, no reflection)" --> req
```

## 3. Consumers, capabilities and the fanout copying rules

The connection between two components is one interface per signal
(`consumer/traces.go`):

```go
type Traces interface {
	internal.BaseConsumer // Capabilities() consumer.Capabilities
	// ConsumeTraces processes the traces. After the function returns, the traces are no longer accessible,
	// and accessing them is considered undefined behavior.
	ConsumeTraces(ctx context.Context, td ptrace.Traces) error
}
```

Three rules follow from it:

- The call is **synchronous**. The error returned is the only feedback the caller gets.
  That is how backpressure travels upstream (sections 4, 6 and 7).
- After the call returns, the caller must not touch the data. A component that keeps the
  data (a batcher or a queue) takes ownership of it.
- `Capabilities().MutatesData` is a promise: "I will change what you give me." The
  default for `consumer.NewTraces` is **not** mutating: `NewBaseImpl` sets
  `Cap: Capabilities{MutatesData: false}` (`consumer/internal/consumer.go:42`). The doc
  comment on `WithCapabilities` in `consumer/consumer.go` says the opposite ("The default
  GetCapabilities function returns mutable capabilities"), but the code wins. A
  component that changes data must say so explicitly. `processorhelper` does this for
  every processor unless it opts out (`processor/processorhelper/processor.go:69`);
  `memory_limiter`, for example, sets `MutatesData: false` (`factory.go:24`).

**Fanout** (`internal/fanoutconsumer/traces.go:19`) sends one `ptrace.Traces` to several
consumers. The receiver nodes use it (a shared receiver feeds several pipelines,
`graph/receiver.go:71`), and so do the fanout nodes in front of exporters. It sorts its
consumers into `mutable` and `readonly` and then follows these rules (`:47-74`):

1. "Don't wrap if there is only one non-mutating consumer": a single read-only consumer is
   called directly, with no wrapper.
2. Every mutable consumer except the last gets a deep copy (`td.CopyTo(clone)`).
3. The last mutable consumer gets the original, **only if** there are no read-only
   consumers and the data is not already read-only. "Never share the same data between a
   mutating and a non-mutating consumer since the non-mutating consumer may process data
   async and the mutating consumer may change the data before that."
4. If more than one read-only consumer will share the data, it is marked read-only first.
   Read-only consumers never cause a copy.

The fanout reports itself as mutating only if *all* its consumers mutate
(`len(tsc.mutable) > 0 && len(tsc.readonly) == 0`). So the cost of a copy appears exactly
where a mutating branch meets another branch.

```mermaid
flowchart TD
    in["ConsumeTraces(td)<br/>on a fanout"] --> m{"any mutating<br/>consumers?"}
    m -- "yes" --> c1["mutable[0..n-2]<br/>each gets CopyTo(clone)"]
    c1 --> last{"no read-only consumers<br/>and td not read-only?"}
    last -- "yes" --> orig["last mutable consumer<br/>gets the original td"]
    last -- "no" --> clone["last mutable consumer<br/>gets a clone"]
    m -- "no" --> ro
    orig --> ro{"more than 1<br/>read-only consumer?"}
    clone --> ro
    ro -- "yes" --> mark["td.MarkReadOnly()<br/>setters now panic"]
    ro -- "no" --> send["send td to each<br/>read-only consumer"]
    mark --> send
```

Applied to experiment A (my reading of the code; there is no metric for clones): the
`otlp` receiver feeds `traces` (capabilities node says *mutates*, because of `batch`) and
`traces/nobatch` (read-only). So every incoming request is **copied once** for `traces`,
and the original goes to `traces/nobatch` without a copy. If I removed `traces/nobatch`,
the receiver would hand the original to the batch pipeline with no copy at all. A
practical rule: putting a mutating processor in one of several pipelines that share a
receiver costs one deep copy per request.

## 4. The OTLP receiver path

The `otlp` receiver (`receiver/otlpreceiver`) listens on gRPC (`localhost:4317`) and HTTP
(`localhost:4318`), the defaults in `generated_config.go:64-66`. The HTTP server registers
`/v1/traces`, `/v1/metrics`, `/v1/logs` and a profiles path (`otlp.go:140-161`). For each
request, `handleTraces` (`otlphttp.go:30`):

1. Picks an encoder from `Content-Type`: `application/x-protobuf` or `application/json`.
2. Reads the body, then `enc.unmarshalTracesRequest(body)`: `ptraceotlp.NewExportRequest()`
   followed by the generated `UnmarshalProto` or `UnmarshalJSON` (`encoder.go:45`, `:95`).
   An error here gives HTTP 400.
3. Calls the same `trace.Receiver.Export` that the gRPC server uses
   (`internal/trace/otlp.go:33`). It counts the spans (an empty request returns
   immediately) and calls `r.nextConsumer.ConsumeTraces(ctx, td)` (`:42`).
   **The HTTP handler goroutine runs the whole pipeline synchronously**, up to the first
   component that keeps the data (a batch processor or an exporter queue).
4. Maps the returned error to a status (`internal/errors/errors.go`). An error without a
   gRPC status becomes `codes.Unavailable` ("Default to a retryable error"), or
   `codes.Internal` if it is marked permanent. `Unavailable` becomes HTTP **503** and
   `ResourceExhausted` becomes HTTP 429, so the client retries. Other codes become 400,
   401, 403, 404 or 500, which are not retried.

```mermaid
sequenceDiagram
    participant C as SDK / client
    participant H as otlpreceiver HTTP handler
    participant P as Pipeline (processors)
    participant Q as Exporter queue
    C->>H: POST /v1/traces (JSON or protobuf)
    H->>H: UnmarshalJSON / UnmarshalProto into pdata
    H->>P: ConsumeTraces(ctx, td) (same goroutine)
    alt memory_limiter refusing
        P-->>H: ErrDataRefused
        H-->>C: 503 {"code":14,"message":"data refused due to high memory usage"}
    else queue full
        P->>Q: Offer(req)
        Q-->>P: ErrQueueIsFull
        P-->>H: error
        H-->>C: 503 {"code":14,"message":"sending queue is full"}
    else accepted
        P->>Q: Offer(req) (async, returns at once)
        Q-->>P: nil
        P-->>H: nil
        H-->>C: 200 {"partialSuccess":{}}
    end
```

### Experiment: what the client sees

All three outcomes in the diagram, measured with `send.py` against the 0.164.0 binary:

| Case | Status | Body |
|---|---|---|
| Normal | 200 | `{"partialSuccess":{}}` |
| memory_limiter refusing (experiment B) | 503 | `{"code":14, "message":"data refused due to high memory usage"}` |
| Sending queue full (experiment C) | 503 | `{"code":14, "message":"sending queue is full"}` |

Code 14 is gRPC `UNAVAILABLE`. None of the 503s had a `Retry-After` header. The handler
adds one only if the error carries gRPC `RetryInfo` (`otlphttp.go:217`), and these errors
do not.

## 5. Batching: the batch processor and the newer exporter batcher

Exporters work best with large requests: they compress better and need fewer
connections. There are two ways to get large requests.

**The `batch` processor** (`processor/batchprocessor`). Defaults: `send_batch_size: 8192`,
`timeout: 200ms`, `send_batch_max_size: 0` (no upper limit) (`factory.go:19-20`). Each
shard (one, or one per `metadata_keys` value) is a goroutine with a channel of capacity
`runtime.NumCPU()` (`batch_processor.go:159`). `ConsumeTraces` just puts the data on
that channel and **returns `nil`** (`sb.single.newItem <- data`, `:291`). The loop
(`startLoop`, `:189`):

- `processItem` appends the data. Then, while the batch has at least `send_batch_size`
  items, it sends `split(send_batch_max_size)` (`:230`).
- A timer fires every `timeout` and sends whatever is there (`case <-timerCh`, `:218`).
  The timer is reset only after a size-triggered send, so it is **not** "200 ms after the
  first item": a small batch can wait anywhere from 0 to `timeout`.
- If the exporter returns an error, the processor logs `Sender failed` and the data is
  gone (`:272`).

**Exporter batching** (`exporter/exporterhelper/internal/queuebatch`). It is part of the
exporter's sending queue (section 6): `sending_queue::batch` with `flush_timeout` (200 ms),
`min_size` (8192), `max_size` and a `sizer` of `items` or `bytes`
(`queuebatch/config.go:118`). It can partition by client metadata and, with
`wait_for_result: true`, it returns the real export result to the caller. It is **not on
by default**: `NewDefaultQueueConfig` turns it on only when the alpha feature gate
`pkg.exporterhelper.queueBatchEnabled` (since v0.158.0) is set (`queue_sender.go:29`).
`docs/rfcs/batching-migration.md` lists the reasons to move off the processor: it
"Suppresses errors (always returns `nil`)", "Returns to the caller before the export has
completed", has "Single thread concurrency", "Sizes batches only by item count" and
"Interrupts trace context".

### Experiment: the batch processor (config A)

`batch: {send_batch_size: 100, send_batch_max_size: 150, timeout: 2s}`. The debug
exporter's log lines (with log sampling turned off, see below):

| Sent | Batches seen at `debug` (time) | Trigger |
|---|---|---|
| 25 requests × 10 spans, within 0.02 s | 100 (11.425), 100 (11.432), 50 (13.432) | size, size, timeout 2 s later |
| 1 request × 400 spans | 150, 150, 100 (all 14.483) | split by `send_batch_max_size`; 100 ≥ 100 so sent at once |
| 1 request × 7 spans, about 1 s later | 7 (16.484) | timeout; exactly 2.000 s after the last size send, not after the 7 spans arrived |

The processor's own counters agreed: `batch_size_trigger_send 5`, `timeout_trigger_send 2`,
`batch_send_size_sum 657`, `count 7`. Every HTTP request returned 200 within 0.00-0.02 s,
long before its spans were exported.

A trap I hit: at first only 10 `Traces` lines appeared in the log. The collector's own
logger samples by default (the first 10 messages per tick, then 1 in 100). The debug
exporter writes through it. `service::telemetry::logs::sampling::enabled: false` fixed it.

### Experiment: exporter batching with `wait_for_result` (config E)

The `debug` exporter, no processors, with
`sending_queue: {wait_for_result: true, sizer: items, batch: {flush_timeout: 2s, min_size: 100, max_size: 150}}`:

| Sent | Client latency | Batches exported |
|---|---|---|
| 1 × 7 spans | **2.00 s** | 7 (after the flush timeout) |
| 1 × 400 spans | 0.02 s | 100, 150, 150 |
| 12 × 10 spans, concurrent | 10 clients 0.03-0.10 s, 2 clients **2.08 s** | 100, then 20 after 2 s |

Here the HTTP response waits for the export result. That is correct error propagation,
but each request's latency now includes the batch wait. With the batch processor it does
not.

```mermaid
sequenceDiagram
    participant C as Client
    participant B as batch processor
    participant E as exporter
    participant Q as exporter queue+batch<br/>(wait_for_result)
    Note over C,E: batch processor (config A)
    C->>B: 7 spans
    B-->>C: 200 at once (error is lost later)
    B->>E: after timer (up to 2 s)
    Note over C,Q: exporterhelper batching (config E)
    C->>Q: 7 spans
    Q->>Q: wait for min_size or flush_timeout
    Q->>Q: export batch
    Q-->>C: 200 after 2.00 s (or the real error)
```

## 6. The exporter helper: sending queue, persistent queue, retries

Almost every exporter is built with `exporterhelper`. The exporter writes one function,
"push this request". The helper puts a chain of *senders* in front of it
(`exporter/exporterhelper/internal/base_exporter.go:90-125`). The chain is built from the
inside out:

```mermaid
flowchart TD
    cons["ConsumeTraces(td)<br/>from the fanout"] --> conv["converter: pdata → request"]
    conv --> qs["QueueSender: memory queue, or persistent queue<br/>(storage extension)<br/>optional batcher, num_consumers workers"]
    qs -- "worker goroutine" --> obs["obsReportSender<br/>otelcol_exporter_sent_spans / send_failed_spans"]
    obs --> rs["retrySender<br/>exponential backoff, drops permanent errors"]
    rs --> ts["timeoutSender<br/>per attempt, default 5s"]
    ts --> push["exporter's push function<br/>for example an HTTP POST to the backend"]
    qs -. "full and block_on_overflow false" .-> rej["ErrQueueIsFull<br/>back to the receiver → 503"]
    rs -. "MaxElapsedTime reached" .-> drop["no more retries left<br/>data dropped"]
```

**Queue defaults** (`queue_sender.go:29-43`): `sizer: requests`, `queue_size: 1000`,
`num_consumers: 10`, `block_on_overflow: false`. The memory queue's `Offer` checks
`mq.size+elSize > mq.cap` and returns `ErrQueueIsFull` ("sending queue is full") when it
should not block (`queue/memory_queue.go:131-138`). The size is given back only when a
worker is *done* with a request (`freeCapacity`), so **requests that are in flight or
retrying still count against `queue_size`**. With `wait_for_result: true`, `Offer` waits
on a `done` channel for the export result.

**Retry** (`retry_sender.go:71`). Defaults from `configretry`: `initial_interval: 5s`,
`multiplier: 1.5`, `randomization_factor: 0.5`, `max_interval: 30s`,
`max_elapsed_time: 5m`. On each failure:

- a permanent error (`consumererror.IsPermanent`) is dropped at once: "not retryable error";
- otherwise the next delay is computed. A throttle error (from a server `Retry-After`) can
  make it longer: `backoffDelay = max(backoffDelay, throttleErr.delay)` (`:113`);
- if `now + delay` is later than the `max_elapsed_time` deadline, it stops **before
  waiting**: "no more retries left" (`:117`).

The retry runs inside a queue worker, so while one request is retrying, that worker does
nothing else. Ten workers means at most ten requests retrying at the same time.

**Persistent queue.** If `sending_queue::storage` names a storage extension, the queue is
a ring of numbered keys in that storage (`queue/persistent_queue.go`). Each `Offer`
writes, in one storage `Batch` transaction, the request under key `WriteIndex` and the
metadata under `qmv0` (`:300-309`). The metadata message (`queue/meta.proto`) has
`items_size`, `bytes_size`, `read_index`, `write_index` and
`currently_dispatched_items`. A request is deleted only when a worker finishes it. If
the worker was stopped by shutdown, it is *not* marked done: "The queue is shutting down,
don't mark the item as dispatched, so it's picked up again after restart" (`:405`). On
start, `enqueueNotDispatchedReqs` puts the dispatched items back in the queue.

The contrib `file_storage` extension stores this in a **bbolt** file, one file per
component (`exporter_<type>_<name>_<signal>`). The default is `fsync: false`
(`filestorage/factory.go:52`; bbolt is opened with `NoSync: !cfg.FSync`, `client.go:54`). So
by default a host crash, as opposed to a process restart, can lose the most recent writes.
That last point is my inference from bbolt's `NoSync` semantics; I did not test it.

### Experiment: retries and a full queue (config C)

`otlp_http` exporter to `localhost:4318` with nothing listening there;
`sending_queue: {sizer: requests, queue_size: 3, num_consumers: 1}`;
`retry_on_failure: {initial_interval: 1s, randomization_factor: 0, multiplier: 1.5, max_interval: 4s, max_elapsed_time: 12s}`.
I sent 6 requests of 5 spans each:

- Requests 1-3: 200. Requests 4-6: **503 "sending queue is full"**. Only one request was
  being retried and two were waiting, so `queue_size: 3` counts the in-flight request.
- Metrics: `otelcol_exporter_queue_size 3`, `queue_capacity 3`,
  `enqueue_failed_spans 15`, `receiver_accepted_spans 15`, `receiver_refused_spans 15`.

The log of the first request:

```
17:47:31.044 Exporting failed. Will retry the request after interval. "interval": "1s"
17:47:32.044 ... "interval": "1.5s"
17:47:33.545 ... "interval": "2.25s"
17:47:35.796 ... "interval": "3.375s"
17:47:39.173 Exporting failed. Dropping data. no more retries left "dropped_items": 5
17:47:39.173 Exporting failed. Will retry the request after interval. "interval": "1s"   ← next request
```

It was dropped after **8.13 s, not 12 s**. The next delay would have been
min(3.375 × 1.5, 4) = 4 s, so the next attempt would have been at 43.17. That is after the
deadline of 31.04 + 12 = 43.04, so the sender gave up without waiting.

```mermaid
xychart-beta
    title "Measured retry delays before each attempt (s), config C"
    x-axis ["try 2", "try 3", "try 4", "try 5", "try 6 (skipped)"]
    y-axis "delay (s)" 0 --> 4.5
    bar [1, 1.5, 2.25, 3.375, 4]
```

Then I sent one more request and started collector A on `:4318` about 3.5 s later. The
retries at 1 s, 1.5 s and 2.25 s failed. The 4th attempt (17:48:14.11) succeeded,
`otelcol_exporter_sent_spans` became 5, and collector A logged the 5 spans.

### Experiment: the persistent queue across a restart (config D, otelcol-contrib)

`otlp_http` exporter to a stopped endpoint, `sending_queue: {storage: file_storage, queue_size: 100, num_consumers: 2}`.

1. Sent 6 requests × 5 spans: all 200. `otelcol_exporter_queue_size 6`. The file
   `storage/exporter_otlp_http__traces` was 32,768 bytes (bbolt pages).
2. Stopped the collector (SIGTERM). The two requests that the workers were retrying logged
   `Exporting failed. Dropping data.` with `"error": "interrupted due to shutdown: ..."`.
3. Started collector A as the destination, then started D again with the same storage:

```
Loaded queue metadata {"readIndex": 2, "writeIndex": 6, "itemsSize": 30, "bytesSize": 2058, "dispatchedItems": 2}
Fetching items left for dispatch by consumers {"numberOfItems": 2}
Moved items for dispatching back to queue {"numberOfItems": 2}
```

Collector A then counted `otelcol_receiver_accepted_spans 30`. **All 30 spans arrived**,
including the two requests that the log had called "dropped" at shutdown. The log
message in `queue_sender.go:57` is misleading in this case; the persistent queue keeps
the data.

## 7. Backpressure: the memory_limiter

Queues and batches hold data in memory. If the backend is slow or down, memory grows
until the kernel kills the process. The `memory_limiter` processor
(`internal/memorylimiter/memorylimiter.go`) prevents that. It must be the **first**
processor in the pipeline, so that it refuses data before anything else allocates.

- Every `check_interval`, `CheckMemLimits` (`:259`) reads `runtime.MemStats.Alloc` (Go heap
  in use).
- Hard limit = `limit_mib`; soft limit = `limit_mib - spike_limit_mib`
  (`ms.Alloc >= d.memAllocLimit-d.memSpikeLimit`, `:320`). If `spike_limit_mib` is not set,
  it is 20% of the limit (`:329`). There are also `limit_percentage` and
  `spike_limit_percentage`, computed from total memory (including the cgroup limit,
  `internal/memorylimiter/cgroups`).
- Above the soft limit: it sets `mustRefuse`, and every `ConsumeTraces` returns
  `ErrDataRefused` before it does any work (`memorylimiterprocessor/memorylimiter.go:52`).
- Above the hard limit: it also calls `runtime.GC()`. If a forced GC reclaims less than
  5% (`gcEffectivenessThreshold = 5`, `:29`), the interval between forced GCs doubles,
  up to 30 s by default. The code comment explains why: memory "held by live references in
  exporter queues during downstream outages" cannot be freed, and repeated GCs would only
  burn CPU.
- `ErrDataRefused` is a normal (not permanent) error. The receiver turns it into
  `Unavailable` / HTTP 503, and the SDK retries later (section 4). That is backpressure all
  the way to the application.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Accepting
    Accepting --> Refusing: above soft limit
    Refusing --> Accepting: below soft limit
    Refusing --> ForcedGC: above hard limit
    ForcedGC --> Accepting: GC freed enough
    ForcedGC --> Refusing: still above soft
    note right of ForcedGC
        less than 5% freed:
        double the GC interval
    end note
```

### Experiment: a stuck exporter fills the heap (config B)

`memory_limiter: {check_interval: 100ms, limit_mib: 60, spike_limit_mib: 20}` (soft limit
40 MiB). Then an `otlp_http` exporter to a dead port, with
`sending_queue: {sizer: items, queue_size: 10000000}` and a 30 s initial retry, so that
everything accepted stays in memory. I sent 12 rounds of 25 requests; each request had
100 spans with a 2,000-byte attribute (about 226 KB of JSON).

The memory limiter's log:

```
17:46:49.897 Memory usage is above soft limit. Refusing data.  cur_mem_mib 43
17:46:50.797 Memory usage is above hard limit. Forcing a GC.   cur_mem_mib 60
17:46:50.805 Memory usage after GC.                            cur_mem_mib 32
17:46:51.197 Memory usage is above soft limit. Refusing data.  cur_mem_mib 50
17:46:51.597 Memory usage is above hard limit. Forcing a GC.   cur_mem_mib 61
17:46:51.628 Memory usage after GC.                            cur_mem_mib 44
...
17:46:53.397 Memory usage is above hard limit. Forcing a GC.   cur_mem_mib 64
17:46:53.406 Memory usage after GC.                            cur_mem_mib 44
```

Accepted requests per round of 25 (the rest got 503):

```mermaid
xychart-beta
    title "memory_limiter: requests accepted per round of 25 (config B)"
    x-axis ["1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12"]
    y-axis "accepted (of 25)" 0 --> 25
    bar [25, 25, 25, 23, 0, 0, 25, 0, 0, 25, 0, 0]
```

Totals: `receiver_accepted_spans 14800` (all of them in `exporter_queue_size 14800`),
`processor_memory_limiter_refused_spans 15200`, equal to `receiver_refused_spans 15200`.
The pattern is a sawtooth. A forced GC frees the garbage (for example, request buffers
already parsed), the heap drops under 40 MiB, one round is accepted, and the queue (which
cannot be freed) pushes it over again. The heap after each forced GC was 32, 44, 38 and
44 MiB as the queue grew. My inference: with more traffic, the after-GC heap would stay
above the soft limit, and the limiter would refuse everything until the exporter drains
its queue.

Each forced GC took **8-31 ms** in this run (the time between the "Forcing a GC" and
"after GC" lines). Refused data never enters the pipeline. The client gets the 503 and
must keep the data and send it again.

## Things that make the Collector special

- **One data model from wire to wire.** pdata *is* the OTLP message, with generated
  zero-reflection codecs since v0.139.0. An OTLP-in, OTLP-out collector does not convert
  formats. It parses into the same structs it serializes from.
- **The graph is computed, not hand-wired.** Node identity (an FNV hash of kind, signal and
  sometimes pipeline) decides what is shared. The service inserts capabilities and fanout
  nodes, and they decide where copies happen. You can see the result on zPages
  `/debug/pipelinez`.
- **Copy only where needed.** A declared `MutatesData` and a read-only flag that panics on
  writes let the collector pass the same memory to many read-only exporters. It clones only
  for mutating branches.
- **Backpressure is an error return.** Synchronous `ConsumeX` calls let a full queue or the
  memory limiter answer the client with a retryable 503. Components that break the chain
  (the batch processor returns `nil` at once) also break backpressure. That is the main
  reason batching is moving into the exporter.
- **Delivery is the exporter's job.** Every exporterhelper-based exporter gets the same
  queue, persistent storage, retry and timeout behaviour from configuration. Measured
  details: in-flight requests count against `queue_size`, retries stop *before* the deadline
  is passed, and the persistent queue keeps data across restarts even when the log says
  "Dropping data".

## Where to start reading

1. `service/internal/graph/graph.go`: `Build`, `createNodes`, `createEdges`,
   `buildComponents`, `StartAll`. Then `receiver.go`, `processor.go`, `exporter.go`,
   `capabilities.go`, `fanout.go` in the same directory (each about 100 lines).
2. `internal/fanoutconsumer/traces.go`: about 80 lines, all the copying rules.
3. `pdata/internal/state.go`, `pdata/ptrace/generated_traces.go`,
   `pdata/internal/generated_proto_span.go`: the handle, the shared state and a generated
   codec. Generator: `internal/cmd/pdatagen`.
4. `receiver/otlpreceiver/otlphttp.go` and `internal/trace/otlp.go`; error mapping in
   `internal/errors/errors.go`.
5. `exporter/exporterhelper/internal/base_exporter.go` (the sender chain),
   `queue/memory_queue.go`, `queue/persistent_queue.go`, `retry_sender.go`,
   `queuebatch/config.go`.
6. `processor/batchprocessor/batch_processor.go` and `docs/rfcs/batching-migration.md`.
7. `internal/memorylimiter/memorylimiter.go`: `CheckMemLimits`.
8. Try it:
   - `otelcol components` (what this build contains) and `otelcol validate --config c.yaml`
   - `curl -s localhost:8888/metrics | grep -E '^otelcol_(receiver|exporter|processor)_'`
   - with the `zpages` extension: `curl localhost:55679/debug/pipelinez`
   - `curl -X POST -H 'Content-Type: application/json' -d @spans.json localhost:4318/v1/traces`
   - point an exporter at a dead port with a small `queue_size` and a 1 s
     `initial_interval`, and watch `otelcol_exporter_queue_size` and the retry log lines
   - add `service::telemetry::logs::sampling::enabled: false` before you trust the debug
     exporter's output

---

[← 11. Columnar analytics](11-columnar-analytics.md) · [Index](README.md) · [13. Compilers →](13-compilers-llvm-rust.md)
