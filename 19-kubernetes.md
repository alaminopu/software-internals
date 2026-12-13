# Kubernetes control plane: the API server, informers, controllers, the scheduler and the kubelet

Source read: `kubernetes/kubernetes` at `b930fd2` (2026-11-03, `main`, a blobless sparse checkout of
`staging/src/k8s.io/client-go/{tools/cache,util/workqueue,util/consistency,features}`,
`staging/src/k8s.io/apiserver/pkg/{storage,registry/generic/registry,endpoints/handlers,server}`,
`staging/src/k8s.io/cri-api`, `pkg/controller/{replicaset,deployment}`, `pkg/scheduler`, `pkg/kubelet`
and `pkg/features`). One function from `etcd-io/etcd` at `4b0b745` (the client side of the
optimistic write). controller-runtime was optional and I skipped it.
Experiments: **k3s v1.37.1+k3s1** (the prebuilt single binary from GitHub releases, sha256 checked;
Kubernetes v1.37.1, containerd 2.3.4-k3s1, embedded etcd via `--cluster-init`), with traefik,
servicelb, metrics-server, local-storage, coredns, network policy, the helm controller and the
cloud controller disabled. Docker has no daemon in this VM, so kind was not an option. The VM's
only interface has a link-local address (169.254.0.21), which kube-apiserver refuses ("may not be
in the link-local range"), so I ran k3s inside its own network namespace with `slirp4netns`
(apt, 1.2.0) giving it `10.0.2.100`. One node, 1 vCPU, about 2 GB RAM shared with other workloads;
`k3s-server` used 361 MB RSS plus 61 MB for containerd. The workload was `registry.k8s.io/pause:3.10`
pods. The release is older than `main`, so log line numbers (for example
`schedule_one.go:483`) differ from the source line numbers I quote. Every timing is one run on a
noisy shared machine.

## What it is

**Kubernetes** runs containers on a fleet of machines. You don't tell it *"start three containers on
node 7"*. You write down **what you want** ("a Deployment called web with 3 replicas of this
image") and store it in the cluster. A set of independent programs then keeps working until the
world matches that record, and keeps fixing it when the world drifts (a node dies, someone deletes a
pod).

That gives two kinds of state for every object:

| Field | Who writes it | Meaning |
|---|---|---|
| `spec` | you (or a higher-level controller) | the **desired state** |
| `status` | the controller or kubelet responsible | the **observed state** |

The programs that close the gap are called **controllers**. Each one watches some kinds of
objects and runs a **reconcile loop**: read desired state, read actual state, take one step to
make them closer, repeat.

Analogy: a thermostat. You set 21 °C (spec). The thermostat reads the room (status) and turns the
heating on or off. It doesn't care *how* the room got cold (open window, night, a broken radiator):
it only compares the target with the current reading. That is called **level-triggered** (react to
the current level) as opposed to **edge-triggered** (react to each change event). It is the single
most important idea in this note.

The parts of the control plane:

| Component | Job | Section |
|---|---|---|
| **kube-apiserver** | the only program that talks to etcd; validates, versions and serves every object over REST + watch | 2, 3 |
| **etcd** | the key-value store underneath (see [`16-raft-etcd.md`](16-raft-etcd.md) for Raft, revisions and watch) | 2 |
| **client-go informers** | a local, always-updated cache of objects in each client, fed by List + Watch | 4 |
| **kube-controller-manager** | many controllers in one process (Deployment, ReplicaSet, Node, Job, ...) | 5 |
| **kube-scheduler** | picks a node for each pod that has none | 6 |
| **kubelet** | one per node; makes the pods assigned to its node real, through the CRI | 7 |

None of these talk to each other directly. **They all talk only to the API server**, and they
coordinate by writing objects and watching objects. The scheduler doesn't call the kubelet; it
sets `pod.spec.nodeName`, and the kubelet notices.

```mermaid
flowchart TD
    you["kubectl apply<br/>(you)"] -->|"HTTPS: POST / PATCH"| api["kube-apiserver<br/>authn, authz, admission,<br/>validation, watch cache"]
    api <-->|"gRPC: Txn, Range, Watch<br/>(the only etcd client)"| etcd[("etcd<br/>/registry/...")]
    subgraph cp["control-plane processes (clients of the API server)"]
        cm["kube-controller-manager<br/>Deployment, ReplicaSet,<br/>Node, Job ... controllers"]
        sched["kube-scheduler"]
    end
    subgraph node["every node"]
        kubelet["kubelet"] -->|"CRI gRPC"| cri["containerd / CRI-O"]
        cri --> runc["runc: namespaces,<br/>cgroups (15-containers.md)"]
    end
    cm <-->|"List + Watch,<br/>create / update"| api
    sched <-->|"watch pods without a node,<br/>POST pods/binding"| api
    kubelet <-->|"watch pods for my node,<br/>PATCH pods/status"| api
```

In k3s all of the control-plane boxes (and the kubelet, and containerd) run inside **one** process,
`k3s-server`, which is why it fits in 361 MB. Upstream Kubernetes runs them as separate binaries.
The architecture and the API traffic between them are the same.

## 1. The declarative model and level-triggered reconcile

Every controller in `pkg/controller` has the same shape. Event handlers don't do the work: they
only put the object's **key** (`namespace/name`) on a queue. A worker pops the key, reads the
*current* object from the local cache and reconciles it from scratch. The ReplicaSet controller's
worker (`pkg/controller/replicaset/replica_set.go:631-645`):

```go
func (rsc *ReplicaSetController) processNextWorkItem(ctx context.Context) bool {
	key, quit := rsc.queue.Get()
	...
	defer rsc.queue.Done(key)
	err := rsc.syncHandler(ctx, key)
	if err == nil {
		rsc.queue.Forget(key)
		return true
	}
	utilruntime.HandleError(fmt.Errorf("sync %q failed with %v", key, err))
	rsc.queue.AddRateLimited(key)
```

The queue only holds keys, not events. Ten changes to the same ReplicaSet while it waits collapse
into one entry. When `syncHandler` runs, it doesn't know *which* event happened. It looks at the
world as it is now: how many pods match my selector, and how many do I want? That is why controllers
survive missed events, restarts and crashes: the next sync computes the right answer from current
state anyway.

What makes it work:

- **Idempotent steps.** Creating "the missing 2 pods" is safe to retry, because the next pass
  recounts.
- **Ownership by labels and `ownerReferences`.** A ReplicaSet owns the pods that match its selector
  *and* point back at it. It **adopts** a matching orphan and **releases** a pod whose labels no
  longer match (`claimPods`, `replica_set.go:863`).
- **Status is a report, not an input.** The controller recomputes `status.replicas` from the pods
  each time and writes it back (`calculateStatus` + `updateReplicaSetStatus`, `:836-838`).

### Experiment: steal a pod from its ReplicaSet

With a Deployment `web` at 2 replicas, I changed one pod's label from `app=web` to `app=orphan`.
Nothing "deleted" a pod. The ReplicaSet just saw 1 matching pod where it wants 2:

```
$ kubectl label pod web-84b4444cf7-gbjsv app=orphan --overwrite
replacement Running after 2.120585239 s        # a new pod, web-84b4444cf7-h7t..., created and started
```

Then I put the label back, so 3 pods matched a ReplicaSet that wants 2. The controller log
(k3s at `-v=4`) shows the orphan being re-adopted and the extra one deleted:

```
18:42:04.285802 replica_set.go:572] "Orphan Pod objectMeta updated." pod="default/web-84b4444cf7-gbjsv"
18:42:04.309031 replica_set.go:704] "Too many replicas" replicaSet="default/web-84b4444cf7" need=2 deleting=1
18:42:04.322069 replica_set.go:615] "Pod deleted" delete_by="...(*ReplicaSetController).updatePod"
18:42:04.440404 replica_set.go:640] "Unhandled Error" err="sync \"default/web-84b4444cf7\" failed with
                 read version: 1655 is not as new as written version: 1662 for group resource replicasets.apps"
18:42:04.444660 replica_set_utils.go:68] "Updating status for : default/web-84b4444cf7, replicas 3->2 (need 2) ..."
```

Afterwards `gbjsv` had `ownerReferences[0].name = web-84b4444cf7` again and the newest pod was the
one deleted. The "Unhandled Error" line is not a bug: it is a new safety check, explained in
section 4, followed by a rate-limited retry that succeeded 4 ms later.

## 2. The API server: the only writer to etcd, and `resourceVersion`

Only kube-apiserver has etcd credentials. Every other component (controllers, scheduler,
kubelets, `kubectl`) goes through its REST API. That one choke point lets it do things etcd can't:
authentication, authorization, admission (policy and defaulting webhooks), schema validation, API
version conversion and a watch cache.

A request goes through a chain of HTTP filters built in `DefaultBuildHandlerChain`
(`staging/src/k8s.io/apiserver/pkg/server/config.go`). The code builds it inside out, so in the
order a request meets them: CORS, **authentication** (`:1127`), tracing, audit (`:1116`),
impersonation, **priority and fairness** (API rate limiting, `:1100`), **authorization**
(`:1086`). Then the REST handler (`endpoints/handlers/create.go:53`) runs **mutating admission**
(`:202-203`), decodes and validates, runs **validating admission**, and calls the storage layer.

### `resourceVersion` is the etcd revision

etcd keeps one global **revision** counter that increases with every write in the cluster
([`16-raft-etcd.md`](16-raft-etcd.md), section 7). The API server turns an object's etcd `mod_revision` into its
`metadata.resourceVersion` string: the decoder is called with `getResp.KV.ModRevision`
(`storage/etcd3/store.go:282`), and `APIObjectVersioner.UpdateObject` writes it as a decimal string
(`storage/api_object_versioner.go:33`). For a list, the list's `resourceVersion` is the etcd
revision at the time of the read. Clients must treat it as an **opaque** string: the docs say so,
and other storage backends (k3s's kine on SQLite, for example) need not use etcd numbers.

### Optimistic concurrency: compare-and-swap on `mod_revision`

Kubernetes has no locks. An update says "here is the new object; I based it on version N". Two
places enforce that:

1. In the generic registry: if the client sent a `resourceVersion` and it is not the stored one,
   fail early. `registry/generic/registry/store.go:880-881`:

   ```go
   if newResourceVersion != existingResourceVersion {
       return nil, nil, apierrors.NewConflict(qualifiedResource, name, fmt.Errorf(OptimisticLockErrorMsg))
   ```
2. In the etcd write itself, so a race between two API servers is still caught.
   `GuaranteedUpdate` (`storage/etcd3/store.go:437`) calls `OptimisticPut(..., origState.Rev, ...)`
   (`:545`), which is an etcd transaction (`etcd/client/v3/kubernetes/client.go:83-88`):

   ```go
   txn := k.KV.Txn(ctx).If(
       clientv3.Compare(clientv3.ModRevision(key), "=", expectedRevision),
   ).Then(
       clientv3.OpPut(key, string(value), clientv3.WithLease(opts.LeaseID)),
   )
   ```
   If the compare fails, `GuaranteedUpdate` re-reads the object and runs the update function again
   (`store.go:556-565`). For a PATCH without a version that usually just works. For a PUT that
   carries an old `resourceVersion`, the re-run hits the registry check above and the client gets 409.

So a client that read version N and writes back gets exactly one of two outcomes: its write lands
on top of N, or it gets **409 Conflict** and must re-read. Controllers handle 409 by returning an
error and letting the workqueue retry (section 4); after a fresh read the next attempt usually
succeeds.

```mermaid
sequenceDiagram
    participant A as client A
    participant B as client B
    participant API as kube-apiserver
    participant E as etcd
    A->>API: GET configmap demo
    API-->>A: data a=4, resourceVersion 475
    B->>API: PATCH data a=5
    API->>E: Txn If mod_rev(demo)==475 Then Put
    E-->>API: ok, revision 477
    API-->>B: 200, resourceVersion 477
    A->>API: PUT a=from-stale-copy, resourceVersion 475
    API-->>A: 409 Conflict: the object has been modified
    Note over A: re-read (rv 477), re-apply the change, PUT again
```

### Experiment: resourceVersion grows, and a stale write is refused

```
$ kubectl create configmap demo --from-literal=a=1 -o jsonpath='{.metadata.resourceVersion}'
472
$ kubectl patch configmap demo -p '{"data":{"a":"2"}}'   →  473
$ kubectl patch configmap demo -p '{"data":{"a":"3"}}'   →  474
$ kubectl patch configmap demo -p '{"data":{"a":"4"}}'   →  475
$ kubectl create configmap other --from-literal=x=1      →  476   # a different object, same counter
```

The counter is **cluster-wide**, not per object: `other` got 476, right after `demo`'s 475. A list
reports the revision of the whole store at read time, larger than any item in it:

```
$ kubectl get --raw /api/v1/namespaces/default/configmaps | jq ...
{"kind":"ConfigMapList","rv":"515","items":[{"n":"demo","rv":"477"},{"n":"kube-root-ca.crt","rv":"363"},{"n":"other","rv":"476"}]}
```

(The jump from 477 to 515 is other writers: node heartbeat leases, events and so on.)

The stale update: I saved `demo` at version 475, patched it to `a=5` (version 477), then sent a
`replace` (an HTTP PUT) of the saved copy:

```
$ kubectl get configmap demo -o yaml > stale.yaml        # resourceVersion: "475"
$ kubectl patch configmap demo -p '{"data":{"a":"5"}}'    →  477
$ kubectl replace -f stale.yaml
Error from server (Conflict): error when replacing "stale.yaml": Operation cannot be fulfilled on
configmaps "demo": the object has been modified; please apply your changes to the latest version and try again
$ kubectl replace -f stale.yaml -v=6
... "Response" verb="PUT" url="https://127.0.0.1:6443/api/v1/namespaces/default/configmaps/demo?..." status="409 Conflict"
```

Controllers hit this too. Shortly after the k3s restart the Deployment controller logged one:
`"Error syncing deployment" deployment="default/web" err="Operation cannot be fulfilled on
deployments.apps \"web\": the object has been modified ..."`, then retried. It was the only
conflict in the 2 MB log of the `-v=4` run.

## 3. List + Watch and the API server's watch cache

A client that wants to keep up with a resource does two calls:

1. **LIST** `GET /api/v1/pods` → every object, plus the list's `resourceVersion` R.
2. **WATCH** `GET /api/v1/pods?watch=1&resourceVersion=R` → a never-ending stream of
   `ADDED` / `MODIFIED` / `DELETED` events for every change *after* R, each carrying the full
   object with its new `resourceVersion`. Periodic `BOOKMARK` events carry only a newer
   resourceVersion, so an idle client still knows how far it has got.

Because R comes from the same counter as every event, there is no gap and no overlap between the
list and the watch. If the watch breaks, the client resumes at the last version it saw.

### The watch cache (the "cacher")

If thousands of kubelets and controllers each opened an etcd watch, etcd would collapse. So the API
server opens **one** etcd watch per resource type and keeps the results in memory:
`Cacher` "is responsible for serving WATCH and LIST requests for a given resource from its
internal cache and updating its cache in the background based on the underlying storage contents"
(`storage/cacher/cacher.go:262-264`). It holds:

- the current state of every object of that type (a store indexed like an informer's), and
- a **history window** of recent events, so a watch can start a little in the past. The window is
  sized by time, `DefaultEventFreshDuration = defaultBookmarkFrequency + 15*time.Second`, with
  `defaultBookmarkFrequency = time.Minute` (`cacher.go:69`, `:79`), so 75 s by default, with a
  capacity between 100 and 100×1024 events (`watch_cache_history.go:34-37`).

A watch that asks for a version older than the window gets **410 Gone**
(`watch_cache_history.go:229`):

```go
return nil, errors.NewResourceExpired(fmt.Sprintf("too old resource version: %d (%d)", resourceVersion, oldest-1))
```

and a client then re-LISTs. LIST requests are routed by `ShouldDelegateList`
(`storage/cacher/delegator/interface.go:38-62`): `resourceVersion=0` ("anything recent is fine")
and `""` (a consistent, up-to-date read) are both served **from the cache**. For the consistent
case the cache first asks etcd for the current revision and waits until it has caught up to it,
falling back to etcd (or answering 429) if it doesn't catch up in time
(`cacher/delegator.go:133-186`). An exact old version with a page limit, or a continue token from
etcd pagination, goes to etcd.

### Experiment: watch events, and 410 Gone

Watching a pod list while scaling (`kubectl get pods -w --output-watch-events -o json`, piped
through `jq`; full timeline in the next sections):

```
18:38:38.321 {"t":"ADDED","k":"Pod","n":"web-84b4444cf7-rprzn","rv":"939","ph":"Pending"}
18:38:38.354 {"t":"MODIFIED","k":"Pod","n":"web-84b4444cf7-rprzn","rv":"941","node":"e2b.local","ph":"Pending"}
18:38:38.441 {"t":"MODIFIED","k":"Pod","n":"web-84b4444cf7-rprzn","rv":"952","node":"e2b.local","ph":"Pending","cs":"waiting"}
18:38:39.931 {"t":"MODIFIED","k":"Pod","n":"web-84b4444cf7-rprzn","rv":"987",...,"cs":"waiting"}
18:38:40.094 {"t":"MODIFIED","k":"Pod","n":"web-84b4444cf7-rprzn","rv":"996","node":"e2b.local","ph":"Running","cs":"running"}
```

One pod, five versions: created by the ReplicaSet controller (939), bound by the scheduler (941,
`nodeName` appears), then three status writes by the kubelet.

A raw watch from an old version, after k3s had been restarted at about 18:40:

```
$ kubectl get --raw '/api/v1/namespaces/default/configmaps?watch=1&resourceVersion=2'
{"type":"ERROR","object":{"kind":"Status","status":"Failure","message":"too old resource version: 2 (1231)","reason":"Expired","code":410}}
$ kubectl get --raw '/api/v1/namespaces/default/configmaps?watch=1&resourceVersion=476'
{"type":"ERROR","object":{... "message":"too old resource version: 476 (1231)","reason":"Expired","code":410}}
```

The number in parentheses is the oldest version the cache can replay from. 476 was a real version
of `other` and etcd still had it (nothing had compacted it that I know of), but the cache had been
rebuilt at the restart and starts at 1231. **So "410 Gone" here comes from the API server's
watch-cache window, not from etcd compaction** (my reading of the message and the code above).
A watch from inside the window (`resourceVersion=1480`) replayed the history straight away:
`ADDED gbjsv rv 1484`, `ADDED xnpws rv 1486`, `MODIFIED gbjsv rv 1487`, ... A watch from a
version *ahead* of the store (current + 100000) just hung with no events until my 3 s timeout.

## 4. Informers, the shared cache, and workqueues

Each controller could do its own List + Watch, but the controller-manager runs many controllers
and several of them care about pods. **client-go's informer** machinery does it once per type per process and
shares the result.

| Piece | File | What it does |
|---|---|---|
| **Reflector** | `tools/cache/reflector.go` | runs List then Watch (`ListAndWatchWithContext`, `:472`); remembers the last resourceVersion; re-lists on 410 |
| **Queue (RealFIFO / DeltaFIFO)** | `the_real_fifo.go`, `delta_fifo.go` | buffers changes between the reflector and the consumer |
| **Indexer** | `thread_safe_store.go`, `index.go` | the local cache: a map key → object plus secondary indexes (by namespace, by owner UID, ...) |
| **sharedIndexInformer** | `shared_informer.go:753` | pops the queue, updates the indexer, then fans out to every registered handler |
| **processorListener** | `shared_informer.go:1411` | one per handler, with an unbounded ring buffer (starting at `initialBufferSize = 1024`, `:506`) so a slow handler can't block the others |
| **workqueue** | `util/workqueue/queue.go` | a de-duplicating queue of keys; the controller's workers pull from it |

Details worth knowing:

- **The first LIST is served from the cache.** `relistResourceVersion` returns `"0"` when there is
  no previous version, "For performance reasons, initial list performed by reflector uses "0" as
  resource version to allow it to be served from the watch cache" (`reflector.go:1128-1132`).
  After a 410 it lists with `""`, a consistent read.
- **WatchList.** With the `WatchListClient` gate (Beta, on by default since 1.35,
  `client-go/features/known_features.go:163-165`) the reflector skips the LIST and asks the server
  to stream the initial state as synthetic `ADDED` events on the watch itself, ending with a
  bookmark. That avoids building one huge list response in memory.
- **Back-off.** A failing reflector retries starting at 800 ms, doubling, capped at 30 s, and
  resets after 2 minutes of health (`reflector.go:58-67`). Watches time out after a random 5 to
  10 minutes "to spread the load on apiserver" (`:55-57`).
- **DeltaFIFO has been replaced by default.** `newQueueFIFO` (`controller.go:1088`) uses
  `RealFIFO` when `InOrderInformers` is enabled, and that gate is GA and locked on since 1.36
  (`known_features.go:146-148`). DeltaFIFO kept one accumulator per key ("You want to process every
  object change (delta) at most once", `delta_fifo.go:87-88`). RealFIFO is "a Queue in which every
  notification from the Reflector is passed in order", delivering "multiple notifications per item
  instead of simply the most recent value" (`the_real_fifo.go:88-92`). The consumer is the same
  `processDeltas` (`controller.go:827`): for `Added`/`Updated`/`Sync`/`Replaced` it updates the
  indexer and calls `OnAdd`/`OnUpdate`, for `Deleted` it removes and calls `OnDelete`.

```mermaid
flowchart TD
    api["kube-apiserver"] -->|"LIST rv=0, then WATCH rv=R"| refl["Reflector<br/>(remembers last rv)"]
    refl -->|"Added / Updated / Deleted,<br/>in order"| fifo["RealFIFO"]
    fifo -->|"Pop"| hd["sharedIndexInformer.handleDeltas"]
    hd -->|"1. update"| idx[("Indexer: thread-safe map<br/>+ indexes (namespace, owner UID)")]
    hd -->|"2. notify"| l1["processorListener<br/>(ReplicaSet controller)"]
    hd -->|"2. notify"| l2["processorListener<br/>(Deployment controller)"]
    l1 -->|"OnAdd / OnUpdate / OnDelete:<br/>enqueue owner key"| wq["workqueue<br/>keys only, de-duplicated"]
    wq -->|"Get"| worker["worker: syncHandler(key)"]
    worker -->|"read through Lister"| idx
    worker -->|"writes"| api
    worker -->|"error: AddRateLimited<br/>ok: Forget"| wq
```

### The workqueue: dirty, processing, and rate-limited retries

`queue.go` keeps three things: an ordered `queue`, a `dirty` set (needs processing) and a
`processing` set (a worker has it now) (`queue.go:210-221`). `Add` of a key that is already
dirty does nothing. `Add` while the key is being processed only marks it dirty; `Done` then puts it
back in the queue (`:309-319`). So **one key is never processed by two workers at once**, and a
burst of events produces at most one extra pass.

```mermaid
stateDiagram-v2
    [*] --> Queued: Add(key)
    Queued --> Queued: Add again (no-op, already dirty)
    Queued --> Processing: Get() by a worker
    Processing --> ProcessingDirty: Add(key) during sync
    Processing --> [*]: Done(key), not dirty
    ProcessingDirty --> Queued: Done(key) re-queues it
    Processing --> Waiting: sync failed, AddRateLimited
    Waiting --> Queued: after 5 ms x 2^failures (max 1000 s)
```

Retries use `DefaultTypedControllerRateLimiter` (`default_rate_limiters.go:50-55`): the larger of
a **per-item exponential** delay starting at 5 ms and capped at 1000 s, and an **overall token
bucket** of 10 retries/s with a burst of 100. A key that keeps failing waits 5, 10, 20, 40 ms, ...
(`When` uses `5 ms × 2^failures`, `:116-124`) and reaches the 1000 s cap on its 19th retry
(5 ms × 2^18 = 1311 s, my arithmetic). `Forget(key)` on success
resets its failure count.

### The new consistency check: don't act on a stale cache

The "read version: 1655 is not as new as written version: 1662" error in section 1 comes from
`client-go/util/consistency`, used by the ReplicaSet controller behind the
`StaleControllerConsistencyReplicaSet` gate (Beta, on by default since 1.36,
`pkg/features/kube_features.go:1978-1979`). After the controller writes a ReplicaSet it records the
returned resourceVersion (`consistencyStore.WroteAt(...)`, `replica_set.go:837`). Before the next
sync of that key, `EnsureReady` (`:771`) checks that the informer's cache has seen at least that
version. If not, the sync is skipped with an error and retried by the rate limiter. This stops a
known class of bugs where a controller reads its own cache, doesn't yet see the pods it just
created, and creates them again. (Section 5 shows the older defence, "expectations".) The store
needs the informer to report its last synced version, which the `AtomicFIFO` path provides
(`consistency.go:84-90`).

## 5. How the ReplicaSet controller reconciles

`syncReplicaSet` (`pkg/controller/replicaset/replica_set.go:759`) in order:

1. `EnsureReady`: is my cache at least as new as my last write? (section 4)
2. Get the ReplicaSet from the lister. If it is gone, drop expectations and stop.
3. `SatisfiedExpectations(key)` (`:793`): have the creates/deletes I asked for last time
   all shown up in the cache? If not, don't create or delete anything this pass.
4. List candidate pods from the pod informer's **owner-UID index** (`FilterPodsByOwner`), keep the
   active ones, and `claimPods`: adopt matching orphans, release non-matching ones.
5. `manageReplicas` (`:653`): `diff := len(activePods) - int(*(rs.Spec.Replicas))`.
   - Too few: create `min(-diff, BurstReplicas=500)` pods (`:74`), in **slow-start batches**
     of 1, 2, 4, 8 ... (`slowStartBatch`, `:891`; `SlowStartInitialBatchSize = 1`,
     `controller_utils.go:87`). If a batch has a failure, stop. So a quota error costs one failed
     call, not 500.
   - Too many: rank the pods (`getPodsToDelete`, `:945`, using `ActivePodsWithRanks.Less` in
     `controller_utils.go:851-890`: unassigned before assigned, pending before running, not ready
     before ready, lower `pod-deletion-cost` first, pods doubled up on a node first, ready for less
     time first, more restarts first, newer first) and delete the first `diff`.
6. Compute and write `status` (replicas, ready, available), every time.

**Expectations** (`controller_utils.go:157-240`) are the classic fix for the "stale cache" problem:
before creating 3 pods the controller records "expect 3 adds" for that key. Each pod `ADDED`
event decrements it ("Lowered expectations" in the log). Until it reaches 0 (or a 5-minute
timeout, `ExpectationsTimeout`, `controller_utils.go:72`), step 3 skips `manageReplicas`, so a re-sync in between cannot create 3 more.

```mermaid
flowchart TD
    start["syncReplicaSet(ns/name)"] --> ready{"cache has seen<br/>my last write?"}
    ready -- "no" --> retry["return error:<br/>AddRateLimited"]
    ready -- "yes" --> get["rs from lister"]
    get --> claim["pods by owner index,<br/>claimPods: adopt / release"]
    claim --> exp{"expectations<br/>satisfied?"}
    exp -- "no" --> status
    exp -- "yes" --> diff{"diff = active pods<br/>minus spec.replicas"}
    diff -- "less than 0" --> create["ExpectCreations(n)<br/>slowStartBatch 1, 2, 4 ...<br/>POST pods"]
    diff -- "greater than 0" --> del["rank pods, ExpectDeletions<br/>DELETE the worst n"]
    diff -- "0" --> status
    create --> status["calculateStatus,<br/>PUT replicasets/status"]
    del --> status
    status --> done["return nil: Forget(key)"]
```

**Deployment → ReplicaSet.** The Deployment controller doesn't touch pods. It hashes the pod
template (`controller.ComputeHash`, `pkg/controller/deployment/sync.go:198`), adds that hash as
the `pod-template-hash` label, and makes sure a ReplicaSet named `<deployment>-<hash>` exists
with the right replica count (`getNewReplicaSet`, `:146-216`). A rolling update means a new
template, so a new hash and a new ReplicaSet; the controller scales the new one up and the old
one down step by step (`rolloutRolling`). That is why the pods are called
`web-84b4444cf7-xxxxx`: Deployment name, template hash, random suffix.

### Experiment: the controllers' log for one scale-up

k3s restarted with `-v=4`, Deployment at 0 replicas, then `kubectl scale deploy/web --replicas=2`
at 18:41:16.860:

```
16.964273 deployment_controller.go:583] "Started syncing deployment" deployment="default/web"
16.971223 replica_set.go:424] "replicaSet updated. Desired pod count change." oldReplicas=0 newReplicas=2
16.971272 controller_utils.go:232] "Setting expectations"
16.971312 replica_set.go:668] "Too few replicas" replicaSet="default/web-84b4444cf7" need=2 creating=2
16.999896 replica_set.go:483] "Pod created" pod="default/web-84b4444cf7-gbjsv"
17.004513 controller_utils.go:249] "Lowered expectations"
17.021069 controller_utils.go:613] "Controller created pod" pod="default/web-84b4444cf7-xnpws"
17.053315 replica_set.go:759] "Finished syncing" kind="ReplicaSet" key="default/web-84b4444cf7" duration="82.07379ms"
17.053381 replica_set_utils.go:68] "Updating status for : default/web-84b4444cf7, replicas 0->2 (need 2) ..."
```

The Deployment controller saw the scale about 100 ms after I launched `kubectl` (most of it is
`kubectl` start-up), wrote the new count into the ReplicaSet, and the ReplicaSet controller had
both pods created 28 ms and 50 ms later. One full RS sync took 82 ms. Note that the second pod was
created by the second slow-start batch, after the first succeeded.

## 6. The scheduler: queue → filter → score → bind

The scheduler watches pods with an empty `spec.nodeName` and nodes. For each pending pod it picks
a node and writes a **Binding**. That is all it does: it doesn't start anything.

**The queue** (`pkg/scheduler/backend/queue/scheduling_queue.go:15-25`) has three parts:
`activeQ` (a heap sorted by the `PrioritySort` plugin: pod priority, then age), `backoffQ` (pods
that failed recently, waiting 1 s doubling to 10 s, `:75-82`), and `unschedulableEntities` (pods
that fit nowhere; they move back when a relevant cluster event happens, such as a node added or a
pod deleted, or after at most 5 minutes, `:65`).

**One cycle** (`schedule_one.go:92-142`) takes one pod and runs the **scheduling cycle**
synchronously:

1. `UpdateSnapshot`: take a consistent snapshot of the scheduler's node cache (`:176`).
2. **PreFilter / Filter** (`findNodesThatFitPod`, `algorithm.go:327`): every Filter plugin must
   pass for a node to be *feasible*. To save time on big clusters it stops after enough feasible
   nodes: `numFeasibleNodesToFind` (`algorithm.go:552-575`) returns all nodes below 100, otherwise
   `max(50 - nodes/125, 5)` percent with a floor of 100 nodes. At 5000 nodes that is 10%, 500 nodes.
3. **PreScore / Score** (`prioritizeNodes`, `schedule_one.go:570`): each Score plugin gives each
   feasible node 0-100, multiplied by the plugin's weight, summed. **If exactly one node is
   feasible, scoring is skipped** (`algorithm.go:167-178`).
4. Pick the highest score, then **Reserve** and **assume**: write the decision into the scheduler's
   own cache as if the pod were already bound, so the next pod sees that node's resources as used.
5. **Permit** (plugins may approve, reject, or make the pod wait, for gang scheduling).

Then `go sched.runBindingCycle(...)` (`:142`): **PreBind** (for example, attach volumes) and
**Bind** run in a goroutine, so the next pod's scheduling cycle starts without waiting for API
writes. The `DefaultBinder` does `POST /api/v1/namespaces/<ns>/pods/<name>/binding`
(`framework/plugins/defaultbinder/default_binder.go:70-71`). If binding fails, the assumed pod is
removed from the cache and the pod goes back to the queue.

The default plugins and score weights (`apis/config/v1/default_plugins.go:36-59`):

| Plugin | Filter? | Score weight | What it checks |
|---|---|---|---|
| `NodeName`, `NodeUnschedulable`, `NodePorts` | yes | – | `spec.nodeName` pin, cordoned node, host port clash |
| `TaintToleration` | yes | 3 | taints the pod doesn't tolerate; prefers fewer `PreferNoSchedule` taints |
| `NodeAffinity` | yes | 2 | required and preferred node affinity |
| `NodeResourcesFit` | yes | 1 | requested CPU/memory/... fit in allocatable; scores by strategy (least allocated by default) |
| `NodeResourcesBalancedAllocation` | – | 1 | prefers nodes whose CPU and memory use stay balanced |
| `PodTopologySpread` | yes | 2 | `maxSkew` across zones/nodes |
| `InterPodAffinity` | yes | 2 | pod (anti-)affinity |
| `ImageLocality` | – | 1 | prefers nodes that already have the image |
| `VolumeBinding`, `VolumeZone`, `VolumeRestrictions`, `NodeVolumeLimits` | yes | – | PVC binding, zone, per-node volume limits |
| `DynamicResources` | yes | 2 | DRA devices (GPUs and such) |
| `DefaultPreemption` | PostFilter | – | if nothing fits, find lower-priority pods to evict |
| `DefaultBinder` | Bind | – | the `pods/binding` POST |

```mermaid
flowchart TD
    w["pod watch: nodeName is empty"] --> aq["activeQ<br/>(heap: priority, then age)"]
    bq["backoffQ<br/>1 s .. 10 s"] --> aq
    uq["unschedulable<br/>(until a cluster event<br/>or 5 min)"] --> bq
    aq -->|"pop one pod"| snap["UpdateSnapshot"]
    snap --> filt["PreFilter + Filter<br/>(stop after enough feasible nodes)"]
    filt -->|"0 feasible"| post["PostFilter: preemption"] --> uq
    filt -->|"1 feasible"| res
    filt -->|"2 or more"| score["PreScore + Score<br/>weights x 0..100, sum"] --> res["pick best,<br/>Reserve + assume in cache"]
    res --> perm["Permit"]
    perm -->|"goroutine"| bind["PreBind, Bind:<br/>POST pods/binding"]
    perm -->|"next pod right away"| aq
    bind -->|"error"| bq
```

### Experiment: the scheduler's log for two pods

From the same `-v=4` run:

```
16.998711 eventhandlers.go:242] "Add event for unscheduled pod" pod="default/web-84b4444cf7-gbjsv"
16.998933 schedule_one.go:101] "About to try and schedule pod" pod="default/web-84b4444cf7-gbjsv"
16.998974 schedule_one.go:117] "Attempting to schedule pod" pod="default/web-84b4444cf7-gbjsv"
16.999275 default_binder.go:70] "Attempting to bind pod to node" pod="default/web-84b4444cf7-gbjsv" node="e2b.local"
17.021275 schedule_one.go:483] "Successfully bound pod to node" pod="default/web-84b4444cf7-gbjsv" node="e2b.local" evaluatedNodes=1 feasibleNodes=1
17.023883 eventhandlers.go:406] "Add event for scheduled pod" pod="default/web-84b4444cf7-gbjsv"
17.023912 eventhandlers.go:364] "Delete event for unscheduled pod" pod="default/web-84b4444cf7-gbjsv"
```

The scheduling cycle (filter, no score because `feasibleNodes=1`, reserve, permit) took
**0.3 ms**: 16.998974 to 16.999275. The bind POST and its log took 22 ms. Then the scheduler's
own informer saw the pod with a `nodeName` and moved it from its "unscheduled" to its "scheduled"
handlers. The `Scheduled` event, read with
`kubectl get events.events.k8s.io --field-selector reason=Scheduled`, reads
`default-scheduler  Successfully assigned default/web-84b4444cf7-rprzn to e2b.local`.

## 7. The kubelet: syncLoop, pod workers, PLEG and the CRI

The kubelet is a controller too, for one node. Its desired state is "the pods bound to me"
(it watches pods with `fieldSelector spec.nodeName=<me>`, plus static pod files). Its actual state
is whatever the container runtime reports.

**syncLoop.** `syncLoopIteration` (`pkg/kubelet/kubelet.go:2768`) is one big `select` over:

| Channel | Example | Leads to |
|---|---|---|
| `configCh` | `SyncLoop ADD` / `UPDATE` / `REMOVE` / `RECONCILE` from the API watch | `HandlePodAdditions`, ... |
| `plegCh` | `ContainerStarted`, `ContainerDied` from PLEG | `HandlePodSyncs` for that pod |
| `syncCh` | every second, pods whose periodic resync is due | `HandlePodSyncs` |
| probe managers | liveness / readiness / startup result changes | status update or restart |
| `housekeepingCh` | every 2 s (`housekeepingPeriod`, `:183`) | clean up orphaned pods and volumes |

**Pod workers.** Each pod gets its own goroutine (`podWorkerLoop`, `pod_workers.go:1256`), fed
through `UpdatePod` (`:772`), so one slow pod (a big image pull) doesn't block the others. The
worker calls `Kubelet.SyncPod` (`kubelet.go:2065`), which computes the API status, creates cgroups,
waits for volumes, then calls the runtime manager's `SyncPod`.

**`kubeGenericRuntimeManager.SyncPod`** (`kuberuntime/kuberuntime_manager.go:1613-1624`) is again
level-triggered, comment quoted:

```
//  1. Compute sandbox and container changes.
//  2. Kill pod sandbox if necessary.
//  3. Kill any containers that should not be running.
//  4. Create sandbox if necessary.
//  5. Invoke OnPodSandboxReady to notify Kubelet to update pod status.
//  6. Resize pod & running containers
//  7. Create ephemeral containers.
//  8. Create init containers.
//  9. Create normal containers.
```

`computePodActions` (`:1320`) compares the pod spec with the runtime status and returns what to
do. Creating a container is `startContainer` (`kuberuntime_container.go:212`): "Step 1: pull the
image" (`EnsureImageExists`), "Step 2: create the container" (`runtimeService.CreateContainer`),
"Step 3: start the container" (`StartContainer`), "Step 4: execute the post start hook".

**The CRI** (Container Runtime Interface) is the gRPC API between the kubelet and the runtime,
defined in `staging/src/k8s.io/cri-api/pkg/apis/runtime/v1/api.proto`: `service RuntimeService`
with 37 RPCs and `service ImageService` with 9 (I counted the `rpc` lines). The core ones:
`RunPodSandbox` (create the pod's shared namespaces and the `pause` container, and run the CNI
plugin to give it an IP), `CreateContainer`, `StartContainer`, `StopContainer`, `ListContainers`,
`ContainerStatus`, `PullImage`. Under it, containerd uses runc to make the namespaces and cgroups
from [`15-containers.md`](15-containers.md).

**PLEG, the Pod Lifecycle Event Generator.** The kubelet needs to know when a container exits.
`GenericPLEG` **relists** every second (`genericPlegRelistPeriod = time.Second * 1`,
`kubelet.go:215`): it lists all containers from the runtime, compares with the previous list, and
turns differences into events (`generateEvents`, `pleg/generic.go:249`; old state
`non-existent` → `running` = `ContainerStarted`, `running` → `exited` = `ContainerDied`). If a
relist hasn't completed for 3 minutes (`genericPlegRelistThreshold`, `:216`) the node reports
"PLEG is not healthy" and goes NotReady. With the `EventedPLEG` gate, a CRI event stream
(`GetContainerEvents`) *also* triggers immediate relists; GenericPLEG "remains responsible for
cache updates and lifecycle events" (`kubelet.go:907-911`, `pleg/evented.go:40-42`).

```mermaid
flowchart TD
    api["API watch:<br/>pods with nodeName = me"] -->|"configCh: ADD/UPDATE"| loop["syncLoopIteration<br/>(select)"]
    pleg["GenericPLEG<br/>relist every 1 s"] -->|"plegCh: ContainerStarted,<br/>ContainerDied"| loop
    tick["syncCh 1 s,<br/>probes, housekeeping 2 s"] --> loop
    loop --> pw["pod worker goroutine<br/>(one per pod)"]
    pw --> ks["Kubelet.SyncPod:<br/>status, cgroups, wait for volumes"]
    ks --> rs["runtime SyncPod:<br/>computePodActions"]
    rs -->|"CRI RunPodSandbox<br/>(pause + CNI IP)"| cri["containerd"]
    rs -->|"CRI PullImage, CreateContainer,<br/>StartContainer"| cri
    cri --> runc["runc"]
    pleg -->|"CRI ListPodSandbox,<br/>ListContainers"| cri
    ks -->|"status manager:<br/>PATCH pods/status"| apiw["kube-apiserver"]
```

### Experiment: one pod, from `SyncLoop ADD` to `Running`

Same run, pod `gbjsv` (timestamps 18:41:xx):

```
17.016134 kubelet.go:2760] "SyncLoop ADD" source="api" pods=["default/web-84b4444cf7-gbjsv"]
17.018876 pod_workers.go:796] "Pod is being synced for the first time" ... updateType="create"
17.019257 kubelet.go:2062] "SyncPod enter" pod="default/web-84b4444cf7-gbjsv"
17.020920 volume_manager.go:434] "Waiting for volumes to attach and mount for pod"
17.210976 operation_generator.go:620] "MountVolume.SetUp succeeded for volume \"kube-api-access-4xkvv\" ..."
17.321125 volume_manager.go:495] "All volumes are attached and mounted for pod"
17.322009 kuberuntime_manager.go:1587] "computePodActions got for pod" podActions="KillPod: true, CreateSandbox: true, ...
17.322046 kuberuntime_manager.go:1684] "Creating PodSandbox for pod"
17.622487 kuberuntime_manager.go:1755] "Created PodSandbox for pod" podSandboxID="753954056d80..."
17.623339 kuberuntime_manager.go:1778] "Determined the ip for pod after sandbox changed" IPs=["10.42.0.17"]
17.623388 kuberuntime_manager.go:1829] "Creating container in pod" containerType="container" container="c"
17.639053 event.go:395] ... reason="Created" message="Container created"
17.692406 kubelet.go:2788] "SyncLoop (PLEG): event for pod" event={... "Type":"ContainerStarted","Data":"753954056d80..."}
17.736007 event.go:395] ... reason="Started" message="Container started"
17.749292 kubelet.go:2788] "SyncLoop (PLEG): event for pod" event={... "Type":"ContainerStarted","Data":"2c811b4d2753..."}
17.749410 kubelet_pods.go:1922] "Got phase for pod" oldPhase="Pending" phase="Running"
17.749633 kuberuntime_manager.go:1587] "computePodActions got for pod" podActions="KillPod: false, CreateSandbox: false, ...
17.778880 status_manager.go:1286] "Status for pod updated successfully" statusVersion=3 status={... "phase":"Running" ...}
```

- **Volumes came first, 300 ms.** Even this pod has one volume: the projected service-account
  token `kube-api-access-*`, which every pod gets. Its mount was done at +190 ms, and the "all
  mounted" check passed at +300 ms (I didn't trace why the second 110 ms; my guess is the volume
  manager's polling).
- **`RunPodSandbox` took 300 ms** (17.322 → 17.622): the pause container, network namespace, and
  the flannel CNI call that handed out `10.42.0.17`.
- `CreateContainer` + `StartContainer` for the `pause:3.10` image (already on the node) took about
  110 ms.
- PLEG reported the sandbox's container (ID `7539...`) and then the app container (`2c81...`) as
  `ContainerStarted`. The second event re-ran `SyncPod`, which computed **no actions** (`KillPod:
  false, CreateSandbox: false`) and the phase `Running`. That is the level-triggered loop again:
  the kubelet re-derives what to do from scratch on every event.
- The kubelet also killed and recreated pods after I killed their containerd shims during the
  restart. PLEG logged `"Generic (PLEG): container finished" ... exitCode=255` for them.

## Putting it together: `kubectl apply` of a Deployment to running containers

What happens, in order. Steps 1-2 are from the kubectl docs and my knowledge of it, not code I read
(`k8s.io/kubectl` was not in my checkout); the rest is from the logs above.

1. `kubectl apply -f dep.yaml` reads the file. **Client-side apply** (the default) looks for the
   object; it doesn't exist, so kubectl POSTs it, storing the applied config in the
   `kubectl.kubernetes.io/last-applied-configuration` annotation. Next time it computes a
   three-way merge patch (last applied, live, new). With `--server-side`, kubectl sends an
   `apply` PATCH and the API server does the merge using `managedFields`.
2. kube-apiserver: authenticate, authorize, mutating admission (defaults such as
   `strategy: RollingUpdate`), validation, then an etcd `Txn` creates `/registry/deployments/default/web`
   at a new revision.
3. The **Deployment controller**'s informer gets `ADDED`, the key goes on its workqueue, and the
   sync creates ReplicaSet `web-<hash>` with `replicas: N`.
4. The **ReplicaSet controller** sees the new ReplicaSet, records expectations, and POSTs N pods in
   slow-start batches. Each pod has an `ownerReference` to the ReplicaSet and no `nodeName`.
5. The **scheduler** sees N pending pods, filters and scores nodes, and POSTs a binding per pod.
6. The **kubelet** on that node sees the pod (its watch filters on `spec.nodeName`), and its pod
   worker runs `SyncPod`: volumes, `RunPodSandbox` (and CNI), `PullImage`, `CreateContainer`,
   `StartContainer`, through the CRI to containerd and runc.
7. PLEG notices the started containers, the kubelet PATCHes pod status (`Running`, then `Ready` once
   readiness probes pass).
8. The ReplicaSet controller, watching pods, updates `status.readyReplicas`; the Deployment
   controller copies it up to the Deployment and sets the `Available` condition. `kubectl rollout
   status` or `kubectl wait --for=condition=Available` watch for that.

My first `kubectl apply` of a 1-replica Deployment returned and `kubectl wait --for=condition=Available`
finished 3.05 s later (18:36:57.756 → 18:37:00.803). It was the first pod on a fresh node, so this
probably included pulling images; I didn't check.

```mermaid
sequenceDiagram
    participant K as kubectl
    participant A as kube-apiserver + etcd
    participant D as Deployment ctrl
    participant R as ReplicaSet ctrl
    participant S as scheduler
    participant L as kubelet
    participant C as containerd (CRI)
    K->>A: PATCH deployment web replicas=2 (scale)
    A-->>D: watch MODIFIED deployment (+104 ms)
    D->>A: PUT replicaset web-84b4444cf7 replicas=2
    A-->>R: watch MODIFIED replicaset (+111 ms)
    R->>A: POST pod gbjsv, then pod xnpws
    A-->>S: watch ADDED pod, no nodeName (+139 ms)
    S->>A: POST pods/gbjsv/binding (cycle 0.3 ms)
    A-->>L: watch pod with nodeName e2b.local (+156 ms)
    L->>L: mount volumes (until +461 ms)
    L->>C: RunPodSandbox (+462 to +762 ms)
    L->>C: CreateContainer, StartContainer (+779 ms)
    C-->>L: PLEG relist: ContainerStarted (+889 ms)
    L->>A: PATCH pods/gbjsv/status phase Running (+918 ms)
    A-->>R: watch MODIFIED pod: readyReplicas++
```

(All times are milliseconds after I launched `kubectl scale` at 18:41:16.860, from the `-v=4` log.)

### Experiment: scaling to 5, measured from outside

Three runs, timed with a 100 ms polling loop on
`kubectl get pods -l app=web --field-selector=status.phase=Running`:

| Change | All pods Running after | All Ready after |
|---|---|---|
| 1 → 5 replicas (k3s at default log level) | 2.13 s | 2.74 s |
| 0 → 5 replicas (default log level) | 2.21 s | – |
| 0 → 2 replicas (k3s at `-v=4`) | 1.03 s | – |

The 0 → 5 run with JSON watches on pods, ReplicaSets and Deployments gave a per-pod timeline
(milliseconds after `kubectl scale` started at 18:38:38.154):

| Pod | ADDED (created) | `nodeName` set (bound) | Running |
|---|---|---|---|
| rprzn | 167 | 200 | 1940 |
| mprvf | 191 | 227 | 1588 |
| vvd5f | 204 | 242 | 1867 |
| b4752 | 215 | 279 | 2000 |
| s6lmd | 256 | 267 | 1966 |

```mermaid
xychart-beta
    title "Scale 0 to 5: ms after kubectl scale (bars: Running, line: bound)"
    x-axis ["rprzn", "mprvf", "vvd5f", "b4752", "s6lmd"]
    y-axis "milliseconds" 0 --> 2200
    bar [1940, 1588, 1867, 2000, 1966]
    line [200, 227, 242, 279, 267]
```

All five pods were created and bound within 280 ms. The control plane (controllers + scheduler) is
fast; **almost all of the time is on the node**: volumes, sandboxes with CNI, containers, on one
shared vCPU running five pod workers at once. The code sends the creates in slow-start
batches of 1, 2 and 2; the timestamps are too close together to see the batches. The whole scale-up moved the cluster's
revision from 934 (the Deployment write) to 1005 (the Deployment's final status): about 70 etcd
writes for 5 pods, counting events and status updates. My watches saw 42 of them; the rest were
other resource types (events, leases).

## Things that make the Kubernetes control plane special

- **Everything is a reconcile loop over a shared database.** The API server is a validating,
  versioned front end to etcd; controllers, the scheduler and kubelets never call each other. You
  can add a controller (an operator) without changing any other component.
- **Level-triggered, not edge-triggered.** Handlers only enqueue keys; workers recompute from
  current state. Relabelling a pod got it replaced in 2.12 s, and relabelling it back got the
  extra one deleted, with no special code path for either.
- **Optimistic concurrency everywhere.** `resourceVersion` is the etcd `mod_revision`, and every
  update is an etcd `Txn` comparing it. The stale `kubectl replace` got a 409; one conflict
  showed up among the controllers during the restart, retried by the workqueue.
- **Caches at every layer.** etcd → one watch per type into the API server's watch cache (75 s
  of history; older watches get 410, as at version 476 after a restart) → one informer per type
  per client process → listers. Controllers almost never read from the API server directly.
- **Guarding against stale caches** went from "expectations" (count your own creates) to a general
  `ConsistencyStore` (wait until the cache has seen your own write's resourceVersion), on by
  default for ReplicaSets in 1.36. I hit it once in the log.
- **The scheduler only writes one field.** The scheduling cycle took 0.3 ms for a one-node
  cluster; binding is asynchronous. The node side is where the time goes: 300 ms for volumes and
  300 ms for `RunPodSandbox` out of 918 ms.

## Where to start reading

1. `staging/src/k8s.io/client-go/tools/cache/reflector.go`: `ListAndWatchWithContext` (`:472`),
   `relistResourceVersion` (`:1118`), the 410 handling (`:649`).
2. `tools/cache/shared_informer.go`: `RunWithContext` (`:897`), `processorListener` (`:1411`);
   `controller.go`: `processDeltas` (`:827`), `newQueueFIFO` (`:1088`); `the_real_fifo.go`.
3. `client-go/util/workqueue/queue.go` (`Add`/`Get`/`Done`, `:246-319`) and
   `default_rate_limiters.go` (`:50`).
4. `apiserver/pkg/storage/etcd3/store.go`: `GuaranteedUpdate` (`:437`) and the `OptimisticPut`
   call (`:545`); `registry/generic/registry/store.go:880` for the 409.
5. `apiserver/pkg/storage/cacher/`: `cacher.go`, `watch_cache.go`, `watch_cache_history.go`,
   `delegator.go`.
6. `pkg/controller/replicaset/replica_set.go`: `syncReplicaSet` (`:759`), `manageReplicas`
   (`:653`), `slowStartBatch` (`:891`); `pkg/controller/controller_utils.go` for expectations;
   `pkg/controller/deployment/sync.go:146` for the template hash.
7. `pkg/scheduler/schedule_one.go` (`scheduleOnePod`, `:92`), `algorithm.go` (`SchedulePod`,
   `:144`; `numFeasibleNodesToFind`, `:552`), `framework/plugins/`, `apis/config/v1/default_plugins.go`.
8. `pkg/kubelet/kubelet.go`: `syncLoopIteration` (`:2768`), `SyncPod` (`:2065`);
   `pod_workers.go`; `pleg/generic.go`; `kuberuntime/kuberuntime_manager.go` (`SyncPod`, `:1624`);
   `cri-api/pkg/apis/runtime/v1/api.proto`.
9. Try it (k3s single binary; in a VM with a link-local IP, run it in a network namespace with
   `slirp4netns`):
   - `kubectl create configmap x ...; kubectl patch ... -o jsonpath='{.metadata.resourceVersion}'`
   - save `-o yaml`, change the object, then `kubectl replace -f` the old copy → 409
   - `kubectl get pods -w --output-watch-events -o json | jq -c ...` while scaling
   - `kubectl get --raw '/api/v1/pods?watch=1&resourceVersion=1'` → 410 Gone
   - start k3s with `-v=4` and grep for `replica_set.go`, `schedule_one.go`, `SyncLoop`,
     `PLEG`, `PodSandbox`
   - `kubectl label pod <p> app=other --overwrite` and watch the ReplicaSet replace it

---

[← 18. Proxies](18-proxies-nginx-envoy-quic.md) · [Index](README.md) · [20. ripgrep and tree-sitter →](20-ripgrep-tree-sitter.md)
