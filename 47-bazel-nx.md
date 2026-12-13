# Build caching: Bazel and Nx (plus nx-cache-server)

Source read: `bazelbuild/bazel` at `e50ebd4` (2026-11-03, blobless sparse clone:
`src/main/java/com/google/devtools/build/{skyframe,lib/skyframe,lib/actions,lib/remote,lib/sandbox,lib/exec}`,
`src/main/protobuf`), `bazelbuild/remote-apis` at `c2c07e3` (2026-10-20,
`build/bazel/remote/execution/v2/remote_execution.proto`), `nrwl/nx` at `5400fd2` (2026-11-03,
sparse: `packages/nx/src/{hasher,native,tasks-runner,project-graph,utils}`), and
[`nxcite/nx-cache-server`](https://github.com/nxcite/nx-cache-server) (Rust S3-backed Nx remote cache server).
Experiments: **Bazel 9.3.1** (the prebuilt `bazel-9.3.1-linux-x86_64` release binary with its
embedded JDK, `--host_jvm_args=-Xmx256m`, `--jobs=1`) on a 3-target C project with `rules_cc`
0.2.14 plus some genrules; **bazel-remote 2.6.4** (release binary) as an HTTP remote cache;
**Nx 24.0.4** from npm in a hand-made 3-project npm workspace; the **nx-cache-server** binary
`nx-cache-aws` (amd64 build). It ran against a ~60-line Python S3
stub that stores objects in a directory (MinIO no longer publishes binaries: `dl.min.io` answered
`410`). Node 26.12.1. The VM has 1 CPU shared with other jobs, so wall-clock times are rough.
Version gaps: the Bazel and Nx sources are `main` from 2026-11-03, newer than the 9.3.1 and 24.0.4
binaries I ran. I did not see a behaviour difference in anything I tested.

## What it is

A build takes source files and runs many small programs on them (compilers, linkers, bundlers,
test runners). Big builds are slow for three reasons:

1. **Repeated work.** Most of the code didn't change since the last build, but a naive build
   runs the tools again anyway, on every laptop and every CI machine.
2. **Not knowing what changed.** To skip work safely, the tool has to know exactly which inputs
   each step reads. `make` guesses from file timestamps. That breaks when a clock is wrong, a
   branch is switched, or a step reads a file nobody declared.
3. **One machine.** Even perfect incremental builds are limited by the cores on your laptop.

Bazel and Nx both answer with two ideas:

- **Don't redo work (caching).** Describe each step by a *fingerprint* of everything it reads.
  If a step with the same fingerprint already ran (here, or on someone else's machine), take its
  outputs from a cache instead of running it.
- **Do the work elsewhere (remote execution).** Once a step is fully described by its inputs,
  any machine can run it. Send it to a farm of workers. Only Bazel does this. Nx distributes
  whole tasks through Nx Cloud agents, which I did not look at.

Analogy: a restaurant that keeps every dish it has ever cooked, labelled by the exact recipe
*and* the exact ingredients. When an order arrives it computes the label first. If that label
is already on a shelf, the dish comes from the shelf. The whole scheme is only as good as the
label: if the cook secretly adds salt that isn't in the recipe, the shelf hands out the wrong
dish. That is **hermeticity**, and it comes back in every section below.

The two tools sit at different levels:

| | Bazel | Nx |
|---|---|---|
| Unit of caching | an **action**: one command line (one `gcc -c`, one link) | a **task**: one target of one project (`app:build`), usually a whole npm script |
| Who declares inputs | rules. Each action lists its exact input files | you, with globs (`{projectRoot}/**/*`), named inputs, env vars, runtime commands |
| Isolation while running | a sandbox where only declared inputs are visible | none: the task runs in your real workspace |
| Key | SHA-256 of a protobuf `Action` (command + input Merkle tree) | xxh3 64-bit hash of a sorted list of input hashes |
| Remote protocol | REAPI (gRPC) or a simple HTTP `/ac/` + `/cas/` | `GET`/`PUT /v1/cache/{hash}` with a tar.gz body |
| Remote execution | yes (REAPI `Execute`) | no (only distributing whole tasks to CI agents) |

```mermaid
flowchart TD
    step["A build step:<br/>command + input files + env + tool versions"] --> fp["Fingerprint all of it<br/>Bazel: SHA-256 of Action proto<br/>Nx: xxh3 of input hashes"]
    fp --> look{"Key already in a cache?<br/>local, then disk, then remote"}
    look -- "hit" --> replay["Take outputs from the cache<br/>Nx also replays the terminal output"]
    look -- "miss" --> where{"Run where?"}
    where -- "here" --> run["Run it, Bazel: inside a sandbox"]
    where -- "remote execution<br/>(Bazel only)" --> farm["Worker farm runs it,<br/>outputs stay in remote CAS"]
    run --> store["Store outputs under the key"]
    farm --> store
    store --> done["Outputs on disk<br/>(Bazel may not download them at all)"]
    replay --> done
```

Content addressing (naming data by the hash of its bytes) and Merkle trees (a directory named
by the hash of its children's hashes) are the same ideas Git uses for its object store, see
[03-git.md](03-git.md). Bazel's Skyframe is an incremental computation engine, like salsa in
rust-analyzer, see [48-rust-analyzer.md](48-rust-analyzer.md).

## 1. Bazel: BUILD files, three phases, and the action graph

You describe the build in `BUILD` files written in **Starlark**, a small deterministic dialect
of Python (no clock, no random, no file I/O from rule code). My test project:

```python
# app/BUILD
load("@rules_cc//cc:defs.bzl", "cc_binary")
cc_binary(name = "app", srcs = ["main.c"], deps = ["//greet", "//mathx"])

# stamp/BUILD (genrule = "run this shell command")
genrule(name = "upper", srcs = ["msg.txt"], outs = ["upper.txt"], cmd = "tr a-z A-Z < $< > $@")
genrule(name = "stamp", outs = ["stamp.txt"], cmd = "date +%H:%M:%S.%N > $@")   # not hermetic!
```

Bazel works in three phases:

1. **Loading**: read `BUILD` files and the `.bzl` files they `load()`, and produce *targets*
   (`//app:app`, `//greet:greet`).
2. **Analysis**: run each rule's Starlark implementation for a configuration (CPU, `-c
   fastbuild`, flags). A rule doesn't run tools. It *declares actions*: "to make
   `greet.pic.o`, run this command line on these exact input files". The result is the
   **action graph**.
3. **Execution**: walk the action graph from the requested outputs down, and run (or fetch from a
   cache) only the actions whose outputs are needed and out of date.

All three phases run on one engine, **Skyframe** (section 2). Every phase is a kind of node in
it: `PACKAGE` nodes for loading, `CONFIGURED_TARGET` nodes for analysis, and `ACTION_EXECUTION`
nodes for execution (`lib/skyframe/SkyFunctions.java:56`, `:95`, `:120`).

**Experiment: the action graph.** `bazel aquery` prints the actions analysis produced. For
`deps(//app)` it found `19 total actions`: `CppCompile: 3`, `CppLink: 3`, `CppArchive: 2`,
`SolibSymlink: 2`, `TranslateBuildInfo: 2`, and one each of `CcStrip`, `SymlinkTree`,
`Symlink`, `SourceSymlinkManifest`, `RepoMappingManifest`, `FileWrite`, `RunfilesTree`. One
action, trimmed:

```
action 'Compiling greet/greet.c'
  Mnemonic: CppCompile
  ActionKey: cf22aa54460c24667c7cc64c580c5a9b084705d85c6ab877583817aeba71db2b
  Inputs: [external/rules_cc++cc_configure_extension+local_config_cc/builtin_include_directory_paths, ...
  Outputs: [bazel-out/k8-fastbuild/bin/greet/_objs/greet/greet.pic.d, bazel-out/k8-fastbuild/bin/greet/_objs/greet/greet.pic.o]

action 'Executing genrule //stamp:upper'
  Mnemonic: Genrule
  ActionKey: 8264f482cfec360ce217af38ad1a5af12e794a8714824bf8f6fb6da35e1c8ec2
  Inputs: [external/bazel_tools/tools/genrule/genrule-setup.sh, stamp/msg.txt]
  Command Line: (exec /bin/bash -c 'source external/bazel_tools/tools/genrule/genrule-setup.sh;
                 tr a-z A-Z < stamp/msg.txt > bazel-out/k8-fastbuild/bin/stamp/upper.txt')
```

The C toolchain itself (`cc_wrapper.sh`, the include-path list) is an input of every compile. So
a compiler upgrade changes every key.

The first build, with a cold JVM and `rules_cc` fetched from the Bazel Central Registry, took
`Elapsed time: 19.883s` but only `Critical Path: 0.20s`: `Analyzed 3 targets (91 packages loaded,
476 targets configured)` and `11 processes: 5 internal, 6 linux-sandbox`. Almost all of the time
went to starting the server and loading/analysing the toolchain, not to compiling. The Bazel
server JVM had an RSS of 246 MB with `-Xmx256m`.

```mermaid
flowchart TD
    b["BUILD + .bzl files<br/>(Starlark)"] --> l["Loading phase<br/>PACKAGE, BZL_LOAD nodes<br/>my build: 91 packages, 569 .bzl loads"]
    l --> a["Analysis phase<br/>rule implementations run per configuration<br/>CONFIGURED_TARGET nodes: 507"]
    a --> g["Action graph<br/>19 actions for //app<br/>each: argv, env, declared inputs, outputs"]
    g --> e["Execution phase<br/>ACTION_EXECUTION nodes: 9 actually needed"]
    e --> c{"action cache, disk cache,<br/>remote cache"}
    c -- "hit" --> o["outputs (or just their digests)"]
    c -- "miss" --> s["spawn in linux-sandbox<br/>or remote worker"]
    s --> o
```

## 2. Skyframe: an incremental evaluation graph

Skyframe is a general memoizing graph evaluator. A **SkyKey** names a value ("the package
`//greet`", "the file state of `greet/greet.c`", "the result of action #4"). A **SkyFunction**
computes it. A function asks for its dependencies *while it runs*, and Skyframe records each
request as an edge. The interface comment, `skyframe/SkyFunction.java:36-43`:

> The implementation can request arbitrary values using `Environment#getValue`. If the values
> are not ready, the call will return `null`; in that case the implementation should just return
> `null`, in which case the missing dependencies will be computed and the `compute` method will be
> started again.

So a function doesn't block on a missing dependency. It returns `null`, Skyframe schedules the
dependency on its thread pool, and later reruns the function (a "Skyframe restart").

**Experiment: the size of the graph.** After building `//app`, `bazel dump --skyframe=summary`
printed `Node count: 5567` and `Edge count: 19174`. By kind (`--skyframe=count`): `FILE 1527`,
`FILE_STATE 1213`, `BZL_LOAD 569`, `CONFIGURED_TARGET 507`, `PACKAGE_LOOKUP 331`, `PACKAGE 91`,
`ARTIFACT 13`, `ACTION_EXECUTION 9`. A 3-file C program sits on a graph of 5,567 nodes, mostly
the toolchain and module machinery. This graph lives in the server's heap between commands.
That is why Bazel runs as a long-lived server.

**Incremental rebuilds.** Between commands Bazel finds changed files (by stat'ing known files or
with a file-system watcher) and marks their `FILE_STATE` nodes changed. Then dirtiness spreads
*upwards* along reverse edges. Skyframe has two kinds of dirtiness (`skyframe/NodeEntry.java:94-119`):

- `DIRTY`: "a dependency that was marked dirty". The node is re-evaluated only if some direct
  dependency's value actually changed. Otherwise it is *marked clean* without running.
- `CHANGE`: "its value from a previous evaluation is no longer valid, even if none of its
  dependencies change". This is for non-hermetic functions that read state outside the graph,
  like the file system (`FunctionHermeticity.NONHERMETIC`, `skyframe/FunctionHermeticity.java:50`).

The node lifecycle (`NodeEntry.java:59-91`) is `NOT_YET_EVALUATING → CHECK_DEPENDENCIES →
VERIFIED_CLEAN` or `→ NEEDS_REBUILDING → REBUILDING → DONE`.

**Change pruning** is the other half. When a dirty node is rebuilt and produces a value *equal*
to its old one, Skyframe keeps the old value and its old "last changed" version, so the parents
see "unchanged" (`skyframe/IncrementalInMemoryNodeEntry.java:172-187`):

```java
    if (dirtyBuildingState.unchangedFromLastBuild(value)) {
      // If the value is the same as before, prefer the old value. ...
      Version lastChanged = version.lastChanged();
      version = NodeVersionGetter.get(lastChanged, graphVersion);
```

```mermaid
stateDiagram-v2
    [*] --> Done: first build
    Done --> Dirty: a dep was dirtied<br/>(DirtyType.DIRTY)
    Done --> Changed: outside state changed<br/>(DirtyType.CHANGE, e.g. a file)
    Dirty --> CheckDeps: node is requested
    CheckDeps --> VerifiedClean: deps unchanged
    CheckDeps --> Rebuilding: a dep changed
    Changed --> Rebuilding
    Rebuilding --> SameValue: compute() returns equal value
    Rebuilding --> NewValue: compute() returns new value
    SameValue --> Done: keep old version<br/>parents see unchanged (change pruning)
    NewValue --> Done: new version<br/>parents must check
    VerifiedClean --> Done
```

**Experiment: no-op, comment edit, real edit.**

| Change | `Elapsed time` | What ran |
|---|---|---|
| nothing (3 runs) | 0.880 s, 0.469 s, 0.424 s | nothing |
| add a comment to `mathx/mathx.c` | 0.760 s | `2 processes: 1 action cache hit, 1 internal, 1 linux-sandbox`: only `CppCompile //mathx:mathx` ran |
| change the string in `greet/greet.c` | 0.488 s | `CppCompile //greet:greet` (0.050 s) and `CppLink //app:app` (0.060 s) |

The comment edit shows change pruning at the action level. The compile *had* to rerun, because
its input changed. But it produced a byte-identical `mathx.pic.o` (the execution log shows the
digest `9fcf705b…`, 1,104 bytes, same as before). So the link action's inputs were unchanged, and
the link was an action-cache hit. `make` would have relinked. The real edit reran exactly the
dependents: greet's compile and the link, nothing in `mathx`. `--explain` printed the reason:
`Executing action 'Compiling greet/greet.c': action changed since cached execution.`

## 3. Hermetic actions: the sandbox and the action key

Caching by fingerprint is only correct if the fingerprint covers *everything* the action reads.
Bazel enforces that by running each action in a **sandbox** where only the declared inputs exist.
On Linux that is `linux-sandbox`: a fresh directory tree of symlinks (or hardlinks) to the
declared inputs, in new mount and PID namespaces, optionally a network namespace, and a fake
hostname (`lib/sandbox/LinuxSandboxedSpawnRunner.java:309-321`, `:351`, `:366`).

**Experiment: what an action sees.** A genrule that lists its working directory:

```
PWD=/tmp/bazel-nx-exp/outroot/01791e09.../sandbox/linux-sandbox/1/execroot/_main
./bazel-out/k8-fastbuild/bin/stamp
./external/bazel_tools/tools/genrule
./stamp
./stamp/msg.txt
```

Only `msg.txt` (declared in `srcs`) and the genrule helper exist. The rest of my source tree is
not there. The sandbox is not a full jail, though: `ls ~` still worked, and `getent hosts
github.com` resolved. With `--sandbox_default_allow_network=false` the same genrule printed
`no-network`.

**Experiment: an undeclared input.** A genrule `sneaky` with `cmd = "cat stamp/msg.txt > $@"`
but no `srcs`:

```
$ bazel build //stamp:sneaky
cat: stamp/msg.txt: No such file or directory
ERROR: Build did NOT complete successfully

$ bazel build //stamp:sneaky --spawn_strategy=local     # no sandbox: works
content addressed
$ echo "changed text" > stamp/msg.txt
$ bazel build //stamp:sneaky //stamp:upper --spawn_strategy=local
INFO: 2 processes: 1 internal, 1 local.
$ cat bazel-bin/stamp/sneaky.txt bazel-bin/stamp/upper.txt
content addressed          <- stale: the file it secretly read changed, its key did not
CHANGED TEXT               <- correct: msg.txt is a declared input of upper
```

The sandbox turns the silent stale output into a loud error.

**The action key.** Bazel computes a string key per action
(`lib/actions/ActionKeyComputer.java:37-56`): each action type adds its own fields (command line,
environment, …) to a `Fingerprint`, then the execution platform, the exec properties and an
`ACTION_KEY_UNIQUIFIER` are added. The key does not include input *contents*. The **local
action cache** handles those. It is a persistent map from an output's exec path to an entry
(`ActionCacheUtils.java:39-45`). When Bazel checks whether an action must run
(`ActionCacheChecker.mustExecute`, `:557-614`), it rebuilds an entry from the action key, the
digests of all inputs and outputs, the effective environment and output permissions, and
compares the result with the stored digest:

```java
    return Arrays.equals(entry.getDigest(), builder.build().getDigest());   // ActionCacheChecker.java:256
```

A mismatch is counted as `MissReason.DIGEST_MISMATCH`. A missing entry is `NOT_CACHED`.
`bazel dump --action_cache` shows the entries:

```
  2 -> bazel-out/k8-fastbuild/bin/stamp/upper.txt
  packed_len = 35
  timestamp = 2026-11-03T22:55:00Z
  digest = ac71d47c787aad6af9cf5aab51f986c9b76b70892b1298191622870a9f2fba0b
```

**Experiment: the execution log.** `--execution_log_json_file` records every spawn with its
inputs and outputs by digest. For the `mathx` compile after the comment edit (trimmed):

```json
{ "mnemonic": "CppCompile", "runner": "linux-sandbox", "cacheHit": false, "remotable": true,
  "env": [ {"name": "PATH", "value": "/bin:/usr/bin:/usr/local/bin"}, {"name": "PWD", "value": "/proc/self/cwd"} ],
  "inputs": [ {"path": "mathx/mathx.c", "digest": {"hash": "4198203d…", "sizeBytes": "72", "hashFunctionName": "SHA-256"}},
              {"path": "mathx/mathx.h", "digest": {"hash": "967d8279…", "sizeBytes": "19"}} ],
  "actualOutputs": [ {"path": "bazel-out/.../mathx.pic.o", "digest": {"hash": "9fcf705b…", "sizeBytes": "1104"}} ],
  "metrics": {"totalTime": "0.067s"} }
```

Note the environment: Bazel gives actions a fixed `PATH` and `PWD=/proc/self/cwd` instead of
your shell's environment, so two machines produce the same key. Inputs are named by SHA-256 and
size. That is exactly the shape of the remote protocol in the next section.

## 4. Three caches: local action cache, disk cache, remote cache (REAPI)

Bazel has three layers of caching:

| Layer | Where | Key | Holds | Survives `bazel clean`? |
|---|---|---|---|---|
| Skyframe graph | server heap | SkyKey | everything, including analysis | no (lost when the server stops) |
| Local action cache | `<output_base>/action_cache/` | output path → digest of key + input/output metadata | only "is the output on disk still right?" | no |
| Disk cache | `--disk_cache=DIR` | REAPI action digest | `ac/` results + `cas/` blobs | yes, and it is shared by all workspaces on the machine |
| Remote cache | `--remote_cache=grpc://…` or `http://…` | REAPI action digest | AC + CAS on a server | yes, shared by everyone |

The disk and remote caches speak the **Remote Execution API** (REAPI), from
`bazelbuild/remote-apis`. Its central messages (`remote_execution.proto`):

- `Digest` (`:1177`) = `hash` (lowercase hex) + `size_bytes`. The size is in the digest so that
  servers know how big a blob is before they fetch it (`:1153-1162`). A proto is digested in its
  canonical binary encoding ("Fields are serialized in tag order", `:1168`).
- `Command` (`:749`): `arguments` (`:775`), `environment_variables` (`:785`), `output_paths`
  (`:871`).
- `Directory` (`:1048`): `files` (name + digest + is_executable) and `directories` (name +
  digest of a child `Directory`). A tree of these is a **Merkle tree** of the input root, like a
  Git tree object.
- `Action` (`:674`): `command_digest = 1`, `input_root_digest = 2`, `timeout = 6`,
  `do_not_cache = 7`, `salt = 9`. **The action's cache key is the digest of this message.** The
  timeout is in the key on purpose: a run with a shorter timeout must not hit a result from a
  longer one (`:700-714`). `salt` exists to "disown an entire set of ActionResults that might
  have been poisoned by buggy software" (`:722-729`).
- `ActionResult` (`:1250`): `output_files` (`:1264`, path + digest), `exit_code` (`:1387`),
  `stdout_digest` (`:1400`), …

Two storage services go with them: **ContentAddressableStorage** (`:350`; `FindMissingBlobs`,
`BatchUpdateBlobs`, `BatchReadBlobs`, plus ByteStream for big blobs) maps digest → bytes, and
**ActionCache** (`:157`; `GetActionResult`, `UpdateActionResult`) maps action digest →
`ActionResult`. The CAS is safe to share, because a client can verify a blob against its own
name. The AC is the part that needs trust, because nothing in it can be checked. Bazel's HTTP
cache is the same model as plain URLs: `GET/PUT /ac/<sha256>` and `GET/PUT /cas/<sha256>`
(`lib/remote/http/HttpCacheClient.java:132-133`).

On the Bazel side, `RemoteExecutionService.buildRemoteAction` (`:525`) builds the input Merkle
tree, a `Command` and the `Action`, then `ActionKey actionKey =
digestUtil.computeActionKey(action);` (`:586`). `RemoteSpawnCache.lookup`
(`lib/remote/RemoteSpawnCache.java:84`) calls `lookupCache(action)` (`:154`). It accepts the
result only if `result.getExitCode() == 0` and no mandatory output is missing, and then calls
`downloadOutputs` (`:167`). After a local run, `uploadOutputs` (`:287`) writes the blobs and the
AC entry.

```mermaid
flowchart TD
    act["Action  (its digest = the cache key)<br/>command_digest, input_root_digest,<br/>timeout, do_not_cache, salt"] --> cmd["Command<br/>arguments, env vars, output paths"]
    act --> root["Directory (input root)<br/>files + subdirectories by digest"]
    root --> d1["Directory stamp/<br/>msg.txt -> sha256 + size"]
    root --> d2["Directory external/...<br/>genrule-setup.sh -> sha256 + size"]
    ac["ActionCache entry<br/>key: action digest"] --> res["ActionResult<br/>exit_code 0<br/>output_files: upper.txt -> 76c47ba0...<br/>stdout_digest -> e3b0c442... (empty)"]
    res --> blob["CAS blob 76c47ba0...<br/>bytes: CHANGED TEXT"]
    act -. "sha256 of its<br/>serialized bytes" .-> ac
```

**Experiment: the disk cache survives `bazel clean`.**

```
$ bazel build //app //stamp:stamp //stamp:upper --disk_cache=/tmp/bazel-nx-exp/dc
INFO: 11 processes: 5 internal, 6 linux-sandbox.
$ bazel clean && bazel build ... --disk_cache=/tmp/bazel-nx-exp/dc
INFO: Elapsed time: 4.754s, Critical Path: 0.05s
INFO: 11 processes: 6 disk cache hit, 5 internal.
$ bazel clean && bazel build ...                    # same, no disk cache
INFO: Elapsed time: 4.420s, Critical Path: 0.20s
INFO: 11 processes: 5 internal, 6 linux-sandbox.
```

All 6 real actions came from the disk cache, and the critical path dropped from 0.20 s to
0.05 s. The total time did not improve. On a project this small, re-analysis after `clean`
(about 4 s) dominates, and compiling three tiny files costs nothing. The point of the
experiment is the hit count, not the time.

The directory has the REAPI shape: `ac/` (6 files) and `cas/` (21 files), 214 KB, both sharded
by the first two hex digits. The CAS file name is the SHA-256 of its content:

```
$ sha256sum bazel-bin/stamp/upper.txt
76c47ba0179cdce3124be28432f6516882bf0d447f3828c41797c63b7d8c3d13
$ cat dc/cas/76/76c47ba0179cdce3124be28432f6516882bf0d447f3828c41797c63b7d8c3d13
CHANGED TEXT
$ xxd dc/ac/10/1065c177... | head -3          # an ActionResult protobuf
00000000: 1274 0a2a 6261 7a65 6c2d 6f75 742f 6b38  .t.*bazel-out/k8      <- field 2 output_files, path
00000030: 0a40 3736 6334 3762 6130 3137 3963 6463  .@76c47ba0179cdc      <- its digest.hash
00000070: 3133 100d 2001 3242 0a40 6533 6230 6334  13.. .2B.@e3b0c4      <- size 13, is_executable, field 6 stdout = sha256("")
```

Note that the AC key (`1065c177…`) is different from the `aquery` ActionKey (`8264f482…`) for
the same genrule. They are two different hashes: the first is Bazel's internal fingerprint, the
second the digest of the REAPI `Action` proto.

## 5. Remote cache, Build without the Bytes, and remote execution

**Experiment: a shared remote cache.** I ran `bazel-remote --dir … --http_address
127.0.0.1:9090 --access_log_level all` (Go, 23 MB RSS) and built with
`--remote_cache=http://127.0.0.1:9090`. The first build missed and uploaded: 6 `GET /ac/… 404`,
then 27 `PUT`s (21 to `/cas/`, 6 to `/ac/`). The CAS uploads include the outputs, the `Action`
proto itself (`PUT /cas/d2f8fc2c…` is the same hash as `/ac/d2f8fc2c…`) and the `Command`. The
AC entry goes last. That matches REAPI's rule that the client "MUST first upload the Action …
along with its Command" (`remote_execution.proto:176-180`).

Then I shut down Bazel, copied the source tree to a second directory (a second "machine": a new
output base, an empty local action cache, no `bazel-out`), and built there:

```
INFO: Elapsed time: 13.399s, Critical Path: 0.59s
INFO: 11 processes: 6 remote cache hit, 5 internal.
$ bazel-bin/app/app
hi again, bazel ... (correct output)
```

The 13.4 s is server start, extraction and analysis in a fresh output base. The server log for
that build had 6 `GET /ac/… 200` but only **6** `GET /cas/` downloads for 6 actions, and before
each AC hit bazel-remote checked over gRPC that the referenced blobs exist (`GRPC CAS HEAD …
OK`). That is **Build without the Bytes**. The default `--remote_download_outputs=toplevel`
(`lib/remote/options/RemoteOptions.java:627-629`) downloads only the outputs of the targets on
the command line, plus "stdout, stderr and .d and .jdeps files" (`RemoteOutputsMode.java:23-34`),
which Bazel needs for include checking. In the second checkout:

```
$ ls bazel-out/k8-fastbuild/bin/mathx/_objs/mathx/
                                  <- empty: mathx.pic.o was never downloaded
$ ls -la bazel-out/k8-fastbuild/bin/app/app
-r-xr-xr-x 1 user user 7960 ... app      <- the top-level binary was
```

The six downloaded blobs were the three `.d` files, `stamp.txt`, `upper.txt` and `app`. The
intermediate `.o` files exist only as digests in Bazel's in-memory file system. If a later
action needs one locally, Bazel fetches it then. With remote *execution* it may never be needed
locally at all.

```mermaid
sequenceDiagram
    participant A as Bazel, checkout 1
    participant R as bazel-remote (HTTP)
    participant B as Bazel, checkout 2
    A->>R: GET /ac/d2f8fc2c... (compile mathx)
    R-->>A: 404
    Note over A: runs gcc in linux-sandbox
    A->>R: PUT /cas/9fcf705b... (mathx.pic.o)
    A->>R: PUT /cas/fa44c6d5... (mathx.pic.d)
    A->>R: PUT /cas/d2f8fc2c... (the Action proto)
    A->>R: PUT /ac/d2f8fc2c... (ActionResult, last)
    B->>R: GET /ac/d2f8fc2c...
    Note over R: checks that the CAS blobs exist
    R-->>B: 200 ActionResult
    B->>R: GET /cas/fa44c6d5... (.d file only)
    Note over B: mathx.pic.o stays remote,<br/>only its digest is known
```

**Remote execution** uses the same messages. The client uploads the missing inputs
(`FindMissingBlobs` first, so unchanged files are never sent twice), uploads the `Command` and
the `Action`, and calls `Execution.Execute` with the action digest (`remote_execution.proto:44-118`).
A worker builds the input tree from the CAS, runs the command, writes the outputs to the CAS and
the result to the AC, and returns the `ActionResult`. In Bazel this is `RemoteSpawnRunner` and
`GrpcRemoteExecutor`, enabled with `--remote_executor=grpc://…`. Because every action is already
hermetic and described by digests, "run it on another machine" needs no new concepts. Running a
REAPI server (Buildbarn, BuildBuddy, NativeLink) did not fit this VM, so this part is from the
proto and the code only.

## 6. Nx: project graph, task graph, and how a task hash is computed

Nx works one level up. It doesn't know what `tsc` or `vite` read. It knows **projects** (folders
with a `package.json` or `project.json`) and **targets** (named commands such as `build` and
`test`). My workspace:

```
nx.json                      namedInputs + targetDefaults (below)
build.js                     fake 1.5 s "compiler", writes dist/out.txt
packages/liba/               package.json  { "scripts": { "build": "node ../../build.js liba" } }
packages/libb/               depends on "liba": "*"
packages/app/                depends on "libb": "*"
```

```json
{ "namedInputs": { "default": ["{projectRoot}/**/*"],
                   "production": ["default", "!{projectRoot}/**/*.spec.js"] },
  "targetDefaults": { "build": { "dependsOn": ["^build"],
      "inputs": ["production", "^production", { "env": "GREETING" }, { "runtime": "node --version" }],
      "outputs": ["{projectRoot}/dist"], "cache": true } } }
```

- **Project graph.** Plugins find projects (`createNodes`) and edges (`createDependencies`,
  `project-graph/build-project-graph.ts:312-379`). Here the JS plugin read the `package.json`
  dependencies: `nx graph --file` gave `libb → liba` and `app → libb`, both `"type": "static"`.
- **Task graph.** `nx run app:build` turns into tasks. `dependsOn: ["^build"]` means "first build
  my dependencies", so `ProcessTasks.processTasks` (`tasks-runner/create-task-graph.ts:55`)
  produced `liba:build → libb:build → app:build`.
- **Inputs.** `production` is a *named input*, a reusable list of globs. `^production` means "the
  production files of every project I depend on, transitively". `{env: …}` hashes an env var
  value. `{runtime: …}` runs a command and hashes its output. With no `inputs` at all, Nx uses
  `{projectRoot}/**/*` plus `^default` (`native/tasks/inputs.rs:155-172`).

The hasher is Rust (`packages/nx/src/native/tasks/`). The planner turns a task's inputs into
`HashInstruction`s (`types.rs:215-242`): `WorkspaceFileSet`, `ProjectFileSet(project, globs)`,
`Runtime`, `Environment`, `ProjectConfiguration`, `TsConfiguration`, `TaskOutput` (outputs of
dependencies, for the `dependentTasksOutputFiles` input), `External` (npm package versions),
`AllExternalDependencies`, `JsonFileSet`, and more. Every task also gets the
`ALWAYS_ON_WORKSPACE_FILES` `nx.json`, `.gitignore` and `.nxignore` (`types.rs:245-249`), and the
env var `NX_CLOUD_ENCRYPTION_KEY` (`hash_planner.rs:411-414`). Each instruction is hashed, the
results are sorted by their label, and they are fed into one xxh3 hasher
(`task_hasher.rs:238-258`):

```rust
    let mut hasher = xxhash_rust::xxh3::Xxh3::new();
    for (id, value) in &entries {
        trace!("Adding {} ({}) to hash", value, keys[*id as usize]);
        hasher.update(value.as_bytes());
    }
```

File contents are hashed with `xxh3::xxh3_64` too (`native/hasher.rs:6-8`). That is a fast 64-bit
non-cryptographic hash, printed as a decimal string. Bazel uses SHA-256.

**Experiment: print the hash inputs.** `nx show target inputs app:build --json` resolves the
globs:

```json
{ "files": [".gitignore", "nx.json", "packages/app/package.json", "packages/app/src/index.js",
            "packages/liba/package.json", "packages/liba/src/index.js",
            "packages/libb/package.json", "packages/libb/src/index.js"],
  "runtime": ["node --version"], "environment": ["GREETING", "NX_CLOUD_ENCRYPTION_KEY"],
  "external": ["AllExternalDependencies"] }
```

and `--check packages/app/src/index.spec.js` answered `✗ These arguments were not inputs`. The
trace line from the code above gives each component's hash. With
`NX_NATIVE_LOGGING='nx::native::tasks::task_hasher=trace'`, for `app:build`:

```
18424378698203953009 (AllExternalDependencies)
12118222535780978418 (app:ProjectConfiguration)
 1389868326933519382 (app:TsConfig)
 5189819920344575922 (app:packages/app/**/*,!packages/app/**/*.spec.js)
 3036271380559195802 (env:GREETING)
 3244421341483603138 (env:NX_CLOUD_ENCRYPTION_KEY)
14868235022970829222 (liba:ProjectConfiguration)
 1707837994091734498 (liba:packages/liba/**/*,!packages/liba/**/*.spec.js)
 5573905466316319030 (libb:ProjectConfiguration)
13395847100863038379 (libb:packages/libb/**/*,!packages/libb/**/*.spec.js)
16000815937800379794 (runtime:node --version)
12022861375158458250 (workspace:[{workspaceRoot}/nx.json,{workspaceRoot}/.gitignore,{workspaceRoot}/.nxignore])
```

(plus `liba:TsConfig` and `libb:TsConfig`). So a dependency enters `app`'s hash through its
*source files*, not through its task hash or its build output. This is the opposite of Bazel,
where the link action's key contains the digests of the `.o` files it consumes.

```mermaid
flowchart TD
    files["Files (production fileset)<br/>app, plus libb and liba via ^production"] --> fh["sorted list of component hashes<br/>14 entries, each labelled"]
    cfg["Project configs and tsconfig<br/>of app, libb, liba"] --> fh
    envs["env:GREETING<br/>env:NX_CLOUD_ENCRYPTION_KEY<br/>runtime: node --version"] --> fh
    ws["Always on: nx.json, .gitignore, .nxignore<br/>AllExternalDependencies (lockfile)"] --> fh
    fh --> h["xxh3 over the values in label order<br/>app:build = 7027650814323042564"]
```

**Experiment: which hashes change.** I ran `nx run app:build` after each change and read the
hashes from the run record:

| Change | liba | libb | app | Wall time |
|---|---|---|---|---|
| baseline | `232038…` hit | `182998…` hit | `702765…` hit | 1.1 s |
| `GREETING=hello` | `975011…` MISS | `101912…` MISS | `145828…` MISS | 6.8 s |
| back to `GREETING=hi` | `232038…` hit | `182998…` hit | `702765…` hit | 1.3 s |
| edit `liba/src/index.spec.js` | `232038…` hit | `182998…` hit | `702765…` hit | 1.7 s |
| edit `libb/src/index.js` | `232038…` hit | `170172…` MISS | `143377…` MISS | 5.7 s |
| then edit `app/src/index.js` | `232038…` hit | `170172…` hit | `774621…` MISS | 3.5 s |
| `git checkout packages` (revert all) | `232038…` hit | `182998…` hit | `702765…` hit | 2.2 s |

The env var is in every task's hash because it came from `targetDefaults`. The spec file is
excluded by `production`. A change in `libb` invalidates `libb` and its dependents, but not
`liba`. Reverting brings the old hashes back, and the old cache entries are still there.

**Affected.** `nx affected` does the same at project level. It turns the git diff into
"touched" projects and walks the *reversed* project graph to collect their dependents
(`project-graph/affected/affected-project-graph.ts:40-62`). After editing `liba/src/index.js`,
`nx show projects --affected --base=HEAD` printed `liba libb app`. After editing only `app`, it
printed `app`, and `nx affected -t build` ran app's build, while the `^build` dependencies came
from the cache (`Cache: 2/3 hit`). Affected is a coarse filter ("which projects might
change?"), and the hash cache gives the precise answer.

## 7. Nx: the local cache, replayed output, and the remote cache protocol

**Experiment: cache hit and replay.** The first `nx run app:build`: `Run duration: 6.2s`,
`Cache: 0/3 hit (0%)`, 7.39 s wall. The second: `Run duration: 36ms`, `Cache: 3/3 hit (100%)`,
2.05 s wall (most of it Node start-up and the project graph), and:

```
✔  nx run libb:build  [local cache]
> nx run app:build  [local cache]
(node:313772) Warning: The 'NO_COLOR' env is ignored due to the 'FORCE_COLOR' env being set.
> node ../../build.js app
[app] compiled 2 files, GREETING=hi
Nx read the output from the cache instead of running the command for 3 out of 3 tasks.
```

The `node:313772` is the PID of the *first* run. Nx stored the terminal output as text and
printed it again, so a cache hit looks like a real run in the CI log. Then I deleted every
`dist/` and ran again: 3/3 hits, and `packages/app/dist/out.txt` came back with its original
content, `app v1 built at 2026-11-03T23:01:15.587Z`, two minutes earlier than the run that
restored it.

**Where the cache lives.** In Nx 24 this was not `.nx/cache` in the workspace but
`~/.nx/de39aefd47bf467f/cache/`:

```
cache/2320388643988051221/packages/liba/dist/out.txt     <- outputs, copied in at their workspace paths
cache/terminalOutputs/2320388643988051221                <- the replayed text
cache/run.json                                           <- last run: per-task hash and cacheStatus
databases/167e3e3b71e146308ef1e31dc081fa36-v6.db         <- SQLite: cache_outputs, task_details, task_history, ...
```

`utils/cache-directory.ts` explains the move. The directory name is a SHA-256 prefix of a
*workspace id* (`:225-230`), "derived from the git remote (or the first commit)", so "every
checkout of the workspace resolves to the same one -- worktrees … separate clones because they
share a remote" (`:251-260`). So all clones on one machine share one local cache. I read this in
the code but did not test it: in my two-checkout test below I set `NX_CACHE_DIRECTORY`
per checkout, which turns sharing off (`:315-319`). The SQLite `cache_outputs` table has
`hash, code, size, is_cache_entry, created_at, accessed_at`
(`native/cache/cache.rs:244-262`). `Cache::put` (`:409`) deletes and recreates
`<cache>/<hash>/`, writes the terminal output, and copies each declared output in. Outputs not
listed in `outputs` are not cached. A hit restores the build *exit code* as well as the files.

**The remote cache.** `DbCache.get` (`tasks-runner/cache.ts:134-164`) tries the local cache,
then `this.remoteCache.retrieve(hash, cacheDirectory)`. If `NX_SELF_HOSTED_REMOTE_CACHE_SERVER`
is set, the remote is `HttpRemoteCache` (`cache.ts:388-403`), implemented in Rust in
`native/cache/http_remote_cache.rs`:

- `GET {server}/v1/cache/{hash}` (`:77`) with `Authorization: Bearer
  $NX_SELF_HOSTED_REMOTE_CACHE_ACCESS_TOKEN` (`:28-32`). `200` means a tarball follows, `404` a miss
  (`:89-96`). Extraction uses `unpack_in` "so a malicious cache server can't escape" the cache
  directory (`:204`).
- `PUT {server}/v1/cache/{hash}` (`:165`) with a gzipped tar of the outputs directory plus two
  extra entries, `terminalOutput` and `code` (4 bytes, big-endian) (`:121-152`). `200` = stored,
  `409 CONFLICT` = "Cache entry already exists, silently do not store new data", `403 FORBIDDEN`
  = "server does not allow cache storage for whatever reason (e.g. read-only token.)", and
  anything else is an error (`:178-186`).

The [OpenAPI spec on nx.dev](https://nx.dev/docs/guides/tasks--caching/self-hosted-caching) says
the same: two operations on `/v1/cache/{hash}`, bearer auth, `application/octet-stream` bodies, a
required `Content-Length` on PUT, and the responses `200/401/403/409` (PUT) and `200/403/404`
(GET). The format inside the tarball is Nx's business: "the underlying data format may change in
future Nx versions". A server only stores opaque blobs by key, so a key is all it has to trust.

```mermaid
sequenceDiagram
    participant N as nx run app:build
    participant L as local cache ~/.nx/.../cache
    participant S as remote cache server
    N->>N: hash task: 7027650814323042564
    N->>L: lookup in SQLite cache_outputs
    L-->>N: not found
    N->>S: GET /v1/cache/7027650814323042564
    S-->>N: 404
    Note over N: run the npm script,<br/>capture terminal output
    N->>L: copy outputs, save terminalOutput, code
    N->>S: PUT /v1/cache/7027650814323042564<br/>tar.gz of dist/, terminalOutput, code
    S-->>N: 200 (or 409 if it already exists)
    Note over N: another checkout, same hash
    N->>S: GET /v1/cache/7027650814323042564
    S-->>N: 200 tar.gz
    N->>L: unpack, restore dist/, replay terminal output
```

## 8. nx-cache-server: the Nx HTTP API on top of S3

[`nx-cache-server`](https://github.com/nxcite/nx-cache-server) is a small Rust (Axum +
Tokio) implementation of that OpenAPI spec. About 1,300
lines of Rust in `src/`, and one binary, `nx-cache-aws` (`src/bin/aws.rs`). It keeps no state of
its own: every artifact is an S3 object whose key is the Nx hash.

**Endpoints** (`src/server/mod.rs:35-49`):

| Route | Auth | Handler |
|---|---|---|
| `GET /health` | none | returns `OK` |
| `GET /v1/cache/{hash}` | bearer, read-only or read-write token | `retrieve_artifact`: S3 `GetObject`, streamed back as `application/octet-stream` (`handlers.rs:39-53`) |
| `PUT /v1/cache/{hash}` | bearer, read-write token only | `store_artifact`: spool to a temp file, then S3 `PutObject` (`handlers.rs:12-37`) |

**Storage.** A `StorageProvider` trait with two methods: `store(hash, path, length)` and
`retrieve(hash)` (`src/domain/storage.rs`). The only real implementation is `S3Storage`
(`src/infra/aws.rs`). It works with AWS or any S3-compatible endpoint (`S3_ENDPOINT_URL`, with
`force_path_style(true)`, `:201`). The upload is **write-once**: `put_object()…if_none_match("*")`
(`:238`), and S3's `412` turns into `StorageError::AlreadyExists` (`:253`), which the server
returns as `409 "Cannot override an existing record"` (`server/error.rs:40`). A missing key
(`NoSuchKey`, `:284`) becomes `404`. Uploads are streamed into a `NamedTempFile`
(`handlers.rs:18`) and refused above `MAX_UPLOAD_BYTES`, 256 MiB by default (`:28`), so a big
artifact never has to fit in memory. The hash must be 1–128 characters of `[A-Za-z0-9_-]`
(`server/validation.rs:10-15`), so it can't be used to escape the bucket path.

**Auth** (`server/middleware.rs:15-66`). It reads `Authorization: Bearer <token>` (`:28`) and
compares it in constant time (`subtle::ConstantTimeEq`) with *both* `SERVICE_ACCESS_TOKEN` and
the optional `READ_ONLY_ACCESS_TOKEN`, so timing doesn't reveal which one matched (`:35-46`).
If only the read-only token matched and the method isn't `GET`, it first drains the upload and
then answers `403` (`:55-63`). The comment explains why: if the server answers before reading
the body, the client gets a broken connection instead of the 403, "and Nx fails the task even
though it treats a 403 itself as 'not stored, carry on'". A 401 carries a
`WWW-Authenticate: Bearer` challenge (`error.rs:57`, `:66`). Optional OTLP tracing
(`src/telemetry.rs`) makes a server span per request and a child span per S3 call.

**Experiment: the API by hand.** `nx-cache-aws` (the 9.2 MB binary from the image, needing
only glibc and libgcc), bound to `127.0.0.1:3000`, with the S3 stub on port 9000:

```
health:            200 OK
GET no token:      401 Unauthorized
GET wrong token:   401 Unauthorized
GET miss:          404 The record was not found
PUT rw:            200
PUT rw again:      409 Cannot override an existing record
PUT ro:            403 Forbidden
GET ro hit:        200 first          <- the first PUT's body, not the second
GET bad hash:      400 Bad request    <- /v1/cache/..%2Fetc
```

The S3 stub logged what the server sent: `PUT /nxcache/abc123?x-id=PutObject If-None-Match=*
encoding=aws-chunked`. The AWS SDK streams the body in `aws-chunked` encoding, so my stub had to
decode that. The `403` request never reached S3.

**Experiment: Nx → nx-cache-server → S3, then a clean checkout.** Checkout 1 (read-write token,
empty `NX_CACHE_DIRECTORY`):

```
S3 GET /nxcache/2320388643988051221 exists=False
S3 PUT /nxcache/2320388643988051221 If-None-Match=* bytes=433
S3 GET /nxcache/1829984087329520410 exists=False
S3 PUT /nxcache/1829984087329520410 If-None-Match=* bytes=430
S3 GET /nxcache/7027650814323042564 exists=False
S3 PUT /nxcache/7027650814323042564 If-None-Match=* bytes=430
```

The stored object for `app` is a gzipped tar:

```
packages/app/dist/out.txt   41 bytes
terminalOutput             247 bytes
code                         4 bytes   00 00 00 00
```

Checkout 2 (`git clone` of the workspace, its own empty cache directory, the **read-only**
token):

```
✔  nx run liba:build  [remote cache]
✔  nx run libb:build  [remote cache]
> nx run app:build  [remote cache]
  Run duration:      110ms
  Cache:             3/3 hit (100%)            (1.74 s wall)
$ cat packages/app/dist/out.txt
app v1 built at 2026-11-03T23:04:16.703Z      <- built by checkout 1
```

Then, still in checkout 2 with the read-only token, I edited `app/src/index.js`. The build ran
(`Cache: 2/3 hit`), S3 saw `GET /nxcache/5804328442097391231 exists=False` and **no PUT**, and
the task still succeeded. The 403 was treated as "not stored, carry on", as both comments
promise.

```mermaid
flowchart TD
    nx["Nx CLI<br/>NX_SELF_HOSTED_REMOTE_CACHE_SERVER<br/>NX_SELF_HOSTED_REMOTE_CACHE_ACCESS_TOKEN"] --> ax["nx-cache-aws (Axum)<br/>GET/PUT /v1/cache/{hash}, GET /health"]
    ax --> auth{"auth_middleware<br/>constant-time compare with<br/>RW and RO tokens"}
    auth -- "no or unknown token" --> e401["401 + WWW-Authenticate"]
    auth -- "RO token, PUT" --> e403["drain body, then 403"]
    auth -- "OK" --> val{"hash: 1-128 chars<br/>of A-Z a-z 0-9 - _"}
    val -- "bad" --> e400["400"]
    val -- "GET" --> get["S3 GetObject<br/>NoSuchKey: 404<br/>else stream body"]
    val -- "PUT" --> spool["stream to temp file<br/>over MAX_UPLOAD_BYTES: 413"]
    spool --> put["S3 PutObject<br/>If-None-Match: *"]
    put -- "412 from S3" --> e409["409 Cannot override"]
    put -- "ok" --> ok["200"]
```

## 9. Cache poisoning, and why hermeticity matters

A cache answers "what did this key produce last time?". If the stored answer is wrong, every
later hit repeats the wrong answer, quietly and quickly. I saw three ways it goes wrong.

**1. A non-hermetic step: the cache hides it.** The `stamp` genrule writes the current time.
After `bazel clean` with the disk cache, `stamp.txt` still said `22:55:00.556721794` at
`22:55:06`. On the second checkout with the remote cache, it said `22:55:40.475151167` (checkout
1's build) at `22:55:54`. Without a cache, the same genrule gives a different file each time.
With a cache, the first machine's answer wins, and nobody notices that the step is not
reproducible. Nx does the same by design: the restored `out.txt` carried the old build time. The
`sneaky` genrule (section 3) is the worse case. With the sandbox off, it read an undeclared
file, and its cached output stayed stale after the file changed.

**2. A forged result in a shared Bazel cache.** The HTTP cache accepts a `PUT /ac/<key>` from
anyone who can reach it. I downloaded the real `ActionResult` for `//stamp:upper` (key
`1065c177…`), uploaded `POISONED!!!!\n` (13 bytes, same length as `CHANGED TEXT\n`) to the CAS,
swapped its digest into the `ActionResult` bytes, and `PUT` that back to `/ac/1065c177…`. Then,
in the second checkout:

```
$ bazel clean; bazel build //stamp:upper --remote_cache=http://127.0.0.1:9090
INFO: 2 processes: 1 remote cache hit, 1 internal.
$ cat stamp/msg.txt bazel-bin/stamp/upper.txt
changed text
POISONED!!!!
```

bazel-remote's "HTTP AC validation" only checks that the referenced blobs *exist*. The CAS blob
was honest about its own bytes. The lie was in the AC entry, and nothing can verify that except
running the action again. Even `--remote_accept_cached=false` kept the poisoned file
(`1 process: 1 internal`), because the *local* action cache now recorded it as the correct
output. Only `bazel clean` plus `--remote_accept_cached=false` reran the action. The rerun
printed `CHANGED TEXT` and uploaded a fresh `PUT /ac/1065c177…`, overwriting the forged entry.

**3. CREEP in Nx (CVE-2025-36852).** Same idea, with the Nx API. A PR job with a read-write
token can upload an artifact for a hash that `main` will compute later. Write-once doesn't help:
the attacker writes *first*. I built a tarball with `out.txt = "POISONED by a PR build"` and a
plausible `terminalOutput`, and uploaded it under the hash that the edited `app` would get
(`5804328442097391231`):

```
PUT with ro token: 403
PUT with rw token: 200
$ (fresh cache dir) npx nx run app:build
> nx run app:build  [remote cache]
[app] compiled 2 files (looks legit)
$ cat packages/app/dist/out.txt
POISONED by a PR build
```

Nx trusted it, and even printed the fake log. The nx-cache-server README describes this attack
and recommends the defence it implements: give untrusted pipelines the `READ_ONLY_ACCESS_TOKEN`,
and give the read-write token only to trusted branches.

```mermaid
flowchart TD
    pr["Untrusted job (PR build)<br/>can compute the hash main will compute"] --> w{"Has a write token?"}
    w -- "yes" --> up["PUT /v1/cache/HASH<br/>or PUT /ac/KEY<br/>with forged outputs"]
    up --> first["Entry exists before main builds<br/>write-once does not help"]
    first --> main["main / release build<br/>computes the same key"]
    main --> hit["Cache hit: forged outputs and log replayed<br/>no step can check them"]
    w -- "no: read-only token" --> ro["Reads OK, writes get 403<br/>(nx-cache-server READ_ONLY_ACCESS_TOKEN)"]
    ro --> safe["Only trusted builds populate the cache"]
```

Why hermeticity matters, summed up:

- **Correctness.** A cache key is a claim: "these inputs determine these outputs". Each
  undeclared input (a file read behind the build tool's back, the clock, the network, an env
  var, `node --version`) makes the claim false for someone. Bazel enforces the claim with
  declared inputs, a sandbox, a fixed `PATH`, and a toolchain that is itself an input. Nx asks you
  to *write* the claim (`inputs`, `env`, `runtime`) and doesn't check it. A task that reads a
  file outside its globs still runs, and gets cached under a key that is too small.
- **Trust.** The AC (or the Nx `/v1/cache`) is the one part of the system that cannot be checked
  against its own name, so only builders you trust should be able to write to it. REAPI has
  `salt` and `do_not_cache` as escape hatches for bad entries. Nx changes its hash when its
  tarball format changes (`http_remote_cache.rs:115-119`).
- **Reproducibility makes caches better.** If an action is bit-for-bit deterministic, re-runs
  produce identical outputs. Then change pruning works (my comment-only edit skipped the link),
  and a poisoned entry would at least be detectable by a second builder comparing digests.

## Things that make Bazel and Nx special

- **Bazel describes every step by hashes.** An action is a `Command` plus a Merkle tree of input
  digests. Its key is the SHA-256 of that proto. Caching, sharing between machines, remote
  execution and "don't download intermediates" all follow from that one representation, the same
  trick Git uses for history ([03-git.md](03-git.md)).
- **Skyframe is a general incremental engine.** Loading, analysis and execution are all nodes in
  one graph (5,567 nodes and 19,174 edges for 3 C files). Dirty marking with change pruning gave
  a 0.42 s no-op, and a comment-only edit recompiled one file and skipped the link. Salsa in
  rust-analyzer does the same for a compiler ([48-rust-analyzer.md](48-rust-analyzer.md)).
- **Hermeticity is enforced in Bazel.** The sandbox hid my undeclared input and turned a stale
  output into a build error. Bazel also cleans the environment and treats the toolchain as an
  input.
- **Build without the Bytes.** A remote-cache build of a new checkout downloaded 6 blobs (`.d`
  files and top-level outputs). The `.o` files stayed remote as digests.
- **Nx caches whole tasks with almost no configuration.** It reads the dependency graph from
  `package.json`. Inputs are globs and named inputs, and a dependency's *sources* go into a
  dependent's hash. A hit restores the files and replays the original terminal output, down to
  the old PID.
- **The Nx remote protocol is two HTTP verbs.** `GET`/`PUT /v1/cache/{hash}` with a tar.gz. That
  is small enough for a 1,300-line server such as nx-cache-server: S3 behind it,
  write-once with `If-None-Match: *`, constant-time bearer tokens, and a read-only token against
  CREEP.
- **Neither tool can protect a cache from its writers.** I poisoned both: a forged `ActionResult`
  in bazel-remote and a forged tarball in nx-cache-server. The defence is about who can write,
  not about the hash.

## Where to start reading

1. REAPI: `build/bazel/remote/execution/v2/remote_execution.proto` in `bazelbuild/remote-apis`.
   Read `Action` (`:674`), `Command` (`:749`), `Directory` (`:1048`), `Digest` and its
   serialization rules (`:1140-1184`), `ActionResult` (`:1250`), then the services `Execution`
   (`:44`), `ActionCache` (`:157`) and `ContentAddressableStorage` (`:350`).
2. Skyframe: `src/main/java/com/google/devtools/build/skyframe/SkyFunction.java` (top comment),
   `NodeEntry.java` (`LifecycleState` `:59`, `DirtyType` `:94`),
   `IncrementalInMemoryNodeEntry.java` (`setValue`, `:162`), `FunctionHermeticity.java`,
   `AbstractParallelEvaluator.java`.
3. Bazel actions: `lib/actions/ActionKeyComputer.java` (`getKey`, `:37`),
   `lib/actions/ActionCacheChecker.java` (`mustExecute` `:557`, `isUpToDate` `:197`),
   `lib/actions/cache/CompactPersistentActionCache.java`.
4. Bazel remote: `lib/remote/RemoteSpawnCache.java` (`lookup`, `:84`),
   `lib/remote/RemoteExecutionService.java` (`buildRemoteAction`, `:525`),
   `lib/remote/http/HttpCacheClient.java`, `lib/remote/options/RemoteOutputsMode.java`.
   Sandbox: `lib/sandbox/LinuxSandboxedSpawnRunner.java`.
5. Nx hashing: `packages/nx/src/native/tasks/types.rs` (`HashInstruction`, `:215`),
   `inputs.rs` (default inputs, `:155`), `hash_planner.rs` (`get_plans_internal`, `:331`),
   `task_hasher.rs` (`assemble_ranked_hash`, `:238`), `hashers/*.rs`.
6. Nx caching: `packages/nx/src/tasks-runner/cache.ts` (`DbCache.get` `:134`, `getHttpCache`
   `:387`), `native/cache/cache.rs` (`put`, `:409`), `native/cache/http_remote_cache.rs`,
   `utils/cache-directory.ts`.
7. nx-cache-server: `src/server/mod.rs` → `middleware.rs` → `handlers.rs` → `infra/aws.rs`. The
   whole thing reads in about 20 minutes. The tests at the bottom of `server/mod.rs` show the
   API cases one by one.
8. Try it:
   ```bash
   curl -LO https://github.com/bazelbuild/bazel/releases/download/9.3.1/bazel-9.3.1-linux-x86_64
   # .bazelrc: startup --host_jvm_args=-Xmx256m / build --jobs=1
   bazel aquery //app                                    # actions and ActionKeys
   bazel build //app --execution_log_json_file=log.json  # every spawn with digests
   bazel build //app --explain=why.txt --verbose_explanations
   bazel dump --skyframe=summary
   bazel build //app --disk_cache=/tmp/dc && bazel clean && bazel build //app --disk_cache=/tmp/dc

   npm i -D nx
   npx nx show target inputs app:build --json
   NX_NATIVE_LOGGING='nx::native::tasks::task_hasher=trace' npx nx run app:build 2>&1 | grep Adding
   npx nx show projects --affected --base=HEAD
   NX_SELF_HOSTED_REMOTE_CACHE_SERVER=http://localhost:3000 \
   NX_SELF_HOSTED_REMOTE_CACHE_ACCESS_TOKEN=... npx nx run app:build
   ```

---

[← 46. Bitcoin and Ethereum](46-bitcoin-ethereum.md) · [Index](README.md) · [48. Language servers →](48-rust-analyzer.md)
