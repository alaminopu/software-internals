# PyTorch: tensors, the dispatcher, autograd, and torch.compile

Source read: `pytorch/pytorch` at `fc16a61` (2026-11-04, "[dynamo] Support Class.mro() on
user-defined classes"). It is a blobless sparse clone. Files read: `c10/core/{TensorImpl.h,
TensorImpl.cpp, StorageImpl.h, DispatchKey.h, DispatchKeySet.h, alignment.h, AllocatorConfig.h,
impl/alloc_cpu.cpp, CPUAllocator.cpp}`,
`aten/src/ATen/core/dispatch/{Dispatcher.h, Dispatcher.cpp, OperatorEntry.h, OperatorEntry.cpp,
DispatchKeyExtractor.h}`, `aten/src/ATen/core/boxing/{KernelFunction.h, BoxedKernel.h}`,
`aten/src/ATen/native/native_functions.yaml` (the `add`, `sin`, `transpose`, `expand`, `narrow`
entries), `torch/csrc/autograd/{engine.h, engine.cpp, node.h, function.h, graph_task.h,
saved_variable.cpp, VariableTypeManual.cpp}`, `c10/cuda/CUDACachingAllocator.cpp` (read only, since
there is no GPU here), `torch/csrc/dynamo/{eval_frame.c, eval_frame_cpp.cpp}`,
`torch/_dynamo/{eval_frame.py, convert_frame.py, symbolic_convert.py, output_graph.py}`, and an
outline of `torch/_inductor/{graph.py, compile_fx.py, codegen/cpp.py}`.
Papers: Paszke et al., *PyTorch: An Imperative Style, High-Performance Deep Learning Library*
(NeurIPS 2019), and Ansel et al., *PyTorch 2: Faster Machine Learning Through Dynamic Python
Bytecode Transformation and Graph Compilation* (ASPLOS 2024). Edward Yang's blog post
[*PyTorch internals*](http://blog.ezyang.com/2019/05/pytorch-internals/) (2019) is the classic
tour. Parts of it are out of date: "Type" objects and TH were replaced by the dispatcher.
Experiments: the **torch 2.15.0+cpu** wheel from `download.pytorch.org/whl/cpu`, with numpy 2.4.6
and CPython 3.11.6 in a venv. Its build reports MKL 2024.2, oneDNN v3.13.3 and an OpenMP backend
with 1 thread. The wheel was built from an earlier commit than the source I read. Line numbers
refer to the source, and measured behaviour comes from the wheel. For Inductor, the system gcc
12.2 compiled the generated C++. The test machine is a VM: 1 vCPU (Xeon, Ice Lake class,
AVX-512), 2 GB RAM shared with other workloads, no GPU, and no hardware performance counters.
Timings are best (or median) of 5–9 interleaved runs, and they still move by 2x when a neighbour
is busy. Memory was the tight constraint: a Python process with Dynamo and Inductor imported
already holds about 350–420 MB. Section 7 describes how I kept the C++ compiler from running at
the same time as that process.

## What it is

PyTorch is a library for computing with **tensors**: n-dimensional arrays of numbers that can
live in CPU or GPU memory. On top of the arrays, it can compute **derivatives automatically**
(autograd), which is what training a neural network needs. Its defining choice, from the 2019
paper, is to be **imperative**. Each line of Python runs the operation immediately, on real data,
like numpy. TensorFlow 1 instead had you build a graph first and run it later. Because the
program is ordinary Python, you can debug it with `print` and `pdb` and use `if` and `for`
freely. The cost is that the library never sees "the whole program" and so cannot optimize it as
one unit. PyTorch 2 recovers that view with `torch.compile`.

Analogy: eager PyTorch is a calculator where every key press is computed at once, and it also
keeps a receipt of every step (the autograd tape). `torch.compile` watches you type, writes down
the sequence of key presses, and builds a special-purpose calculator for that sequence.

Every operation passes through a few layers:

1. The **Python binding** parses arguments (`torch.add(a, b)` or `a + b`) and calls C++.
2. The **dispatcher** decides which implementation (a **kernel**) to run. The decision depends on
   the tensors' device and layout, on whether autograd must record the call, on autocast, on
   Python subclasses, and so on. Each of these concerns is a **dispatch key**.
3. The **autograd** kernel records a node in the backward graph, then **redispatches** to the
   next key.
4. The **backend kernel** (for example the CPU kernel, written with `TensorIterator` and
   vectorized loops) allocates the output through the device's **allocator** and computes.

`torch.compile` sits in front of all this. It intercepts the Python frame before CPython runs
it, records the tensor operations into a graph, and hands the graph to a compiler (Inductor).
Inductor generates fused C++/OpenMP loops for the CPU or Triton kernels for GPUs.

```mermaid
flowchart TB
  user["Python code: y = (x * w).sin()"] --> pep523{"torch.compile active?"}
  pep523 -- no --> bind["Python binding: parse args"]
  pep523 -- yes --> dyn["TorchDynamo: PEP 523 frame hook,<br/>symbolic bytecode execution"]
  dyn --> fx["FX graph of aten ops"]
  fx --> aot["AOTAutograd: functionalize,<br/>trace joint fwd+bwd, partition"]
  aot --> ind["Inductor: fuse loops,<br/>emit C++/OpenMP or Triton"]
  ind --> so["compiled kernel .so<br/>plus a Python wrapper"]
  bind --> disp["Dispatcher: keyset of the args,<br/>table lookup"]
  disp --> ag["AutogradCPU kernel:<br/>make MulBackward0 node, save inputs"]
  ag --> redisp["redispatch below autograd"]
  redisp --> cpu["CPU kernel: TensorIterator loop"]
  cpu --> alloc["CPU allocator: posix_memalign, 64 B"]
  so --> alloc
  ag -. records .-> tape["autograd graph:<br/>grad_fn, next_functions"]
  tape -. "loss.backward()" .-> eng["autograd engine:<br/>dependency counts, ready queue"]
```

Related notes: [52-llama-cpp.md](52-llama-cpp.md) runs a model with no framework at all: a
static ggml graph, hand-written kernels, and no autograd. [76-gpus.md](76-gpus.md) covers CUDA
and Triton, the GPU targets that Inductor generates code for. [28-cpython.md](28-cpython.md)
covers the frame evaluator and reference counts that Dynamo and tensor lifetimes depend on.
[34-cpu.md](34-cpu.md) explains the caches and SIMD behind the stride timings.
[11-columnar-analytics.md](11-columnar-analytics.md) covers Arrow, which describes memory in a
similar way (buffers plus offsets), and [35-allocators.md](35-allocators.md) covers the glibc
malloc that PyTorch's CPU allocator sits on.

## 1. A tensor is a view: storage, sizes, strides, offset

A tensor has two parts. The **storage** is a flat block of bytes: a pointer, a byte count, and
the allocator that freed it. The **tensor** object describes how to read that block as an
n-dimensional array:

- **sizes**: the length of each dimension;
- **strides**: for each dimension, how many *elements* to skip to move one step along it;
- **storage offset**: where element `[0, 0, ...]` sits in the storage;
- **dtype** (element type) and **device**.

Element `[i, j]` lives at `storage[offset + i*stride[0] + j*stride[1]]`. Many tensors can share
one storage. A transpose, slice or broadcast creates a new tensor header and copies no data.
These new tensors are called **views**. Arrow arrays work the same way: a buffer plus offset and
length, see [11-columnar-analytics.md](11-columnar-analytics.md). So do ggml's byte strides `nb[]`
in [52-llama-cpp.md](52-llama-cpp.md). One difference: PyTorch strides count elements, and numpy
and ggml strides count bytes.

In the source, `TensorImpl` (`c10/core/TensorImpl.h`) holds these fields directly:

```cpp
// c10/core/TensorImpl.h:3021-3067 (abridged), plus key_set_ at :3178
  Storage storage_;                                          // intrusive_ptr<StorageImpl>
  std::unique_ptr<c10::AutogradMetaInterface> autograd_meta_ = nullptr; // grad, grad_fn...
  std::unique_ptr<c10::ExtraMeta> extra_meta_ = nullptr;     // symbolic shapes, fake tensors
  c10::VariableVersion version_counter_;                     // shared by all views
  impl::PyObjectSlot pyobj_slot_;                            // back-pointer to the Python object
  c10::impl::SizesAndStrides sizes_and_strides_;             // small-vector, inline up to 5 dims
  int64_t storage_offset_ = 0;
  int64_t numel_ = 1;
  caffe2::TypeMeta data_type_;                               // dtype
  std::optional<c10::Device> device_opt_;
  DispatchKeySet key_set_;                                   // see section 2
```

`StorageImpl` (`c10/core/StorageImpl.h:416-434`) holds `DataPtr data_ptr_` (a pointer plus a
deleter context), `SymInt size_bytes_`, `bool resizable_` and `Allocator* allocator_`.
`autograd_meta_` is null for tensors that do not require grad, which saves memory.
`version_counter_` belongs to the tensor but is **shared between a base and all its views**.
Section 4 uses this.

```mermaid
flowchart TB
  T1["x<br/>sizes (3, 4), strides (4, 1)<br/>offset 0"]
  T2["x.t()<br/>sizes (4, 3), strides (1, 4)<br/>offset 0"]
  T3["x[:, 1]<br/>sizes (3), strides (4)<br/>offset 1"]
  T4["x[0].expand(5, 4)<br/>sizes (5, 4), strides (0, 1)<br/>offset 0"]
  S["one StorageImpl: 48 bytes = 12 floats<br/>DataPtr + allocator"]
  V["one VariableVersion counter,<br/>shared by base and views"]
  T1 --> S
  T2 --> S
  T3 --> S
  T4 --> S
  S ~~~ V
  T1 -.- V
```

`native_functions.yaml` declares which operators return views. The `(a)` alias annotation in
`transpose.int(Tensor(a) self, int dim0, int dim1) -> Tensor(a)` (line 6112) says the output
aliases the input. `expand` (line 2601) has the same annotation. Both are registered as
`CompositeExplicitAutograd`: one implementation for every backend, because they only change
metadata.

**Experiment: views.** `x = torch.arange(12.).reshape(3,4)`, then I printed metadata and
`data_ptr()` differences (`/tmp/pytorch-exp/s/e1.py`):

| expr | sizes | strides | offset | contiguous | same storage | data_ptr − x.data_ptr (bytes) |
|---|---|---|---|---|---|---|
| `x` | (3, 4) | (4, 1) | 0 | True | True | 0 |
| `x.t()` | (4, 3) | (1, 4) | 0 | False | True | 0 |
| `x[1]` | (4,) | (1,) | 4 | True | True | 16 |
| `x[:,1]` | (3,) | (4,) | 1 | False | True | 4 |
| `x[1:,::2]` | (2, 2) | (4, 2) | 4 | False | True | 16 |
| `x[0].expand(5,4)` | (5, 4) | **(0, 1)** | 0 | False | True | 0 |
| `x.view(4,3)` | (4, 3) | (3, 1) | 0 | True | True | 0 |
| `x.as_strided((2,2),(1,1),5)` | (2, 2) | (1, 1) | 5 | False | True | 20 |
| `x.t().contiguous()` | (4, 3) | (3, 1) | 0 | True | **False** | (new block) |

More results from the same run:

- `expand` uses **stride 0**, so all 5 rows read the same 4 floats. Writing in place to it fails:
  `unsupported operation: more than one element of the written-to tensor refers to a single
  memory location`.
- `as_strided` is the raw "set the header yourself" operation.
  `torch.arange(10.).as_strided((8,3),(1,1))` gives all 8 sliding windows of length 3,
  `[[0,1,2],[1,2,3],[2,3,4],...]`, over 40 bytes of storage. Convolution's unfold trick is
  built this way.
- `x.t().view(12)` fails with `view size is not compatible with input tensor's size and stride`.
  `reshape` then falls back to a copy (`x.t().reshape(12).data_ptr() != x.data_ptr()`).
- Writing through a view changes the base: after `x[:,1].fill_(-1)`, `x[0]` is
  `[0, -1, 2, 3]` and `x._version` is 1. The view and the base share the version counter.

**Experiment: does layout cost time?** A 4096×4096 float32 tensor (64 MiB), with reductions over
the contiguous layout and over the transposed view (`e1b.py`, best of 7, quiet run):

| operation | best ms | median ms | GB/s read (best) |
|---|---|---|---|
| `x.sum(dim=1)`: rows, unit stride | 2.7 | 2.7 | 23.5 |
| `x.t().sum(dim=1)`: columns of x, stride 4096 | 4.4 | 4.5 | 14.3 |
| `x.sum(dim=0)`: same access as above | 4.5 | 4.6 | 14.0 |
| `x.sum()`: everything | 2.7 | 2.7 | 23.4 |
| `x.t().sum()`: everything, transposed view | 2.7 | 2.8 | 23.2 |
| `x.t().contiguous()`: transpose copy | 31.6 | 33.3 | 2.0 |
| `x.clone()`: straight copy | 18.2 | 19.3 | 3.4 |
| numpy `xn.sum(axis=1)` | 3.9 | 4.1 | 15.9 |
| numpy `xn.T.sum(axis=1)` | 2.9 | 2.9 | 21.8 |

The transposed view costs 1.6x for a per-row reduction. The full `sum()` costs the same either
way: `TensorIterator` sorts dimensions by stride before it loops, so it walks memory in order
whatever the logical layout (I did not read `TensorIterator.cpp`; this is the known design, and
the equal timings agree with it). Making the transpose contiguous costs about 12x more than
reducing it in place. Part of that cost is not copying at all: section 5 shows that a fresh 64
MiB buffer page-faults on every allocation. numpy's order is reversed (its row sum is slower),
because numpy picks a different inner loop for that case. The cache and prefetcher reasons for
the strided penalty are in [34-cpu.md](34-cpu.md).

## 2. The dispatcher: one table per operator, one bit per concern

Every operator (`aten::add.Tensor`, `aten::sin`, ...) has a schema in `native_functions.yaml`.
Code generation turns the schema into C++ and Python bindings and registers kernels. A sample
entry:

```yaml
# aten/src/ATen/native/native_functions.yaml:540
- func: add.Tensor(Tensor self, Tensor other, *, Scalar alpha=1) -> Tensor
  device_check: NoCheck   # TensorIterator
  structured_delegate: add.out
  variants: function, method
  dispatch:
    SparseCPU, SparseCUDA, SparseMPS, SparseMeta, SparseXPU: add_sparse
    MkldnnCPU: mkldnn_add
    ZeroTensor: add_zerotensor
    ...
  tags: [core, pointwise]
```

`structured_delegate: add.out` means the dense CPU/CUDA kernels come from the `out=` variant.
That variant (line 565) is `structured: True` with `structured_inherits: TensorIteratorBase`: a
shared "meta" function computes the output shape and dtype once, and each backend supplies only
the loop.

The **dispatcher** (`aten/src/ATen/core/dispatch/Dispatcher.h`) is a registry from operator
name to an `OperatorEntry`. Each entry holds a fixed array of kernels with one slot per
"runtime" dispatch key: `std::array<KernelFunction, c10::num_runtime_entries> dispatchTable_`
(`OperatorEntry.h:237`). A **dispatch key** names one concern: a backend (`CPU`, `CUDA`,
`Meta`), a layout (`SparseCPU`), or a cross-cutting feature (`AutogradCPU`, `ADInplaceOrView`,
`AutocastCPU`, `Python`, `Functionalize`, `Conjugate`, `FuncTorchBatched` for vmap, ...).
`DispatchKey.h` lists them in priority order, from `Dense` (line 170) up through `Python` (229),
`Functionalize` (240), `ADInplaceOrView` (289), `AutogradFunctionality` (318), `AutocastCPU`
(334), to `PythonDispatcher` (406).

A **`DispatchKeySet`** is a 64-bit bitset. It has two kinds of bits: ~16 **backend bits**
(`BackendComponent`: CPUBit, CUDABit, ...) and **functionality bits** (Dense, Sparse,
AutogradFunctionality, Python, ...). A runtime key such as `AutogradCPU` is the pair
(AutogradFunctionality, CPUBit). The comment in `DispatchKeySet.h` gives the reason: one bit per
(backend × functionality) pair "grows quadratically". Every tensor carries a key set
(`TensorImpl::key_set_`). The hot path in `Dispatcher::call` (`Dispatcher.h:785-798`) is:

```cpp
auto dispatchKeySet = op.operatorDef_->op.dispatchKeyExtractor()
        .template getDispatchKeySetUnboxed<Args...>(args...);   // OR of every tensor arg's key_set
const KernelFunction& kernel = op.operatorDef_->op.lookup(dispatchKeySet);
...
return kernel.template call<Return, Args...>(op, dispatchKeySet, std::forward<Args>(args)...);
```

`computeDispatchKeySet` (`DispatchKeyExtractor.h:24-49`) folds in thread-local state:
`((ks | local.included_) - local.excluded_) & key_mask`. That is how `no_grad`, autocast and
"I am already below Autograd" work without changing any tensor. `lookup`
(`OperatorEntry.h:180-197`) takes the highest-priority functionality bit and the backend index,
turns them into one table index (`getDispatchTableIndexForDispatchKeySet`, `DispatchKeySet.h:404`),
and returns that slot.

A kernel that handles one concern then **redispatches** with its own key masked out. The
autograd kernel records the graph node and calls the same op again "below autograd". The
`ADInplaceOrView` kernel bumps version counters for in-place ops. Its `copy_`
(`VariableTypeManual.cpp:388-399`) runs
`at::redispatch::copy_(ks & c10::after_ADInplaceOrView_keyset, ...)` and then
`increment_version(self)`.

```mermaid
sequenceDiagram
  participant Py as Python a+b
  participant D as Dispatcher
  participant AG as AutogradCPU kernel
  participant IV as ADInplaceOrView
  participant CPU as CPU kernel
  Py->>D: aten::add.Tensor(a, b)
  Note over D: keyset = a.keys OR b.keys,<br/>plus TLS include, minus exclude
  D->>AG: highest key: AutogradCPU
  Note over AG: any input requires grad?<br/>make AddBackward0, set next edges
  AG->>D: redispatch, mask below Autograd
  D->>IV: ADInplaceOrView is a fallthrough<br/>for a functional op, so it is skipped
  D->>CPU: CPU slot
  CPU-->>AG: result tensor
  Note over AG: attach grad_fn to result
  AG-->>Py: result
```

Table slots are filled when kernels are registered (`Dispatcher::registerImpl`,
`Dispatcher.cpp:359`; `registerFallback`, `:441`). For each runtime key,
`OperatorEntry::computeDispatchTableEntryWithDebug` (`OperatorEntry.cpp:362`) picks, in order: a
kernel registered directly for that key; an alias-key kernel
(`CompositeExplicitAutogradNonFunctional` > `CompositeExplicitAutograd` >
`CompositeImplicitAutograd` > `Autograd`); otherwise the key's backend **fallback**.
`CompositeImplicitAutograd` kernels are written in terms of other ops (`narrow` →
`narrow_symint`). Autograd then needs no formula for them, because it sees the inner ops.

**Boxed vs unboxed.** A `KernelFunction` holds up to three entry points:
`boxed_kernel_func_`, `unboxed_kernel_func_` and `sym_unboxed_kernel_func_`
(`KernelFunction.h:291-293`). An **unboxed** kernel is an ordinary C++ function with typed
arguments (`Tensor add(const Tensor&, const Tensor&, const Scalar&)`), which is fast. A **boxed**
kernel has the signature `void(const OperatorHandle&, Stack*)` (`BoxedKernel.h:112`): its
arguments arrive as a vector of `IValue`, a tagged union. Boxed kernels are slower but generic.
One boxed function can serve *every* operator, which is what fallbacks need. The Python key
fallback (`PythonFallbackKernel.cpp`) packs the arguments and calls `__torch_dispatch__` in
Python. The Functionalize fallback, the Conjugate fallback (materialize the conjugate and run the
plain op) and the TorchScript interpreter all work the same way. `lookup` checks
`isValidUnboxed()` first because ordinary C++ calls almost always find an unboxed kernel.

**Experiment: key sets and the table** (`e2.py`):

| tensor | `torch._C._dispatch_keys(t)` |
|---|---|
| `torch.ones(3)` | CPU, ADInplaceOrView, AutogradCPU, AutocastCPU |
| `torch.ones(3, requires_grad=True)` | the same |
| created under `torch.inference_mode()` | CPU, AutocastCPU |
| `torch.eye(3).to_sparse()` | SparseCPU, ADInplaceOrView, AutogradCPU, AutocastCPU |
| complex `.conj()` view | CPU, **Conjugate**, ADInplaceOrView, AutogradCPU, AutocastCPU |
| `torch.empty(3, device="meta")` | Meta, ADInplaceOrView, AutogradMeta |

`requires_grad` does **not** change the key set. Every normal tensor carries the autograd keys,
and the autograd kernel checks `requires_grad` at runtime. The source agrees:
`TensorImpl.cpp:162-166` reads "TODO: Ideally we only add AutogradBackend key when the tensor
requires grad" and then adds the keys unconditionally. The comment at `TensorImpl.h:3175` still
says key_set_ "does NOT include Autograd", which is stale. Inference tensors drop
ADInplaceOrView and Autograd entirely, which is why they are cheaper (section 3). Thread-local
state at the prompt was `included = {BackendSelect, ADInplaceOrView}` and
`excluded = {all Autocast keys}`. Autocast is off by default through TLS exclusion, not through
missing bits.

`torch._C._dispatch_dump_table("aten::add.Tensor")` prints one row per runtime key (95 rows).
An excerpt, with build paths shortened:

```
CPU:             registered at build/aten/src/ATen/RegisterCPU_0.cpp:1309 [kernel]
CUDA:            registered at .../RegisterCompositeExplicitAutogradNonFunctional_0.cpp:1354 [default backend kernel]
Meta:            registered at torch/_meta_registrations.py:53 [kernel]
Python:          registered at aten/src/ATen/core/PythonFallbackKernel.cpp:192 [backend fallback]
Functionalize:   registered at aten/src/ATen/FunctionalizeFallbackKernel.cpp:411 [backend fallback]
ADInplaceOrView: fallthrough registered at aten/src/ATen/core/VariableFallbackKernel.cpp:103 [backend fallback]
AutogradCPU:     registered at torch/csrc/autograd/generated/VariableType_2.cpp:11000 [autograd kernel]
AutocastCPU:     fallthrough registered at aten/src/ATen/autocast_mode.cpp:333 [backend fallback]
FuncTorchBatched: registered at aten/src/ATen/functorch/BatchRulesBinaryOps.cpp:472 [kernel]
```

The CUDA slot here holds the *composite* kernel, because this is a CPU-only wheel with no CUDA
kernels registered. The Meta kernel is registered from Python. **Meta** tensors have shapes but
no data. They are the basis of the "fake tensors" that `torch.compile` traces with.
`_dispatch_dump` also marks every registration `[ boxed unboxed ]`, except the Python-registered
Meta kernel, which is `[ boxed ]` only.

## 3. Eager mode overhead: microseconds per op

Each eager operation pays a fixed cost before any arithmetic: Python argument parsing, key-set
computation, possibly an autograd node, output allocation, `TensorIterator` setup, and creating
the Python wrapper object. For big tensors this cost is invisible. For small ones it is
everything.

**Experiment: per-call cost of adding two 1-element tensors** (`e3b.py`, 20,000 calls per
sample, 9 interleaved rounds):

| call | best µs | median µs |
|---|---|---|
| Python `float + float` | 0.02 | 0.03 |
| numpy `a + b` (1 element) | 0.23 | 0.60 |
| torch `a + b` | 1.05 | 1.36 |
| torch `a.add_(b)` (in place, no allocation) | 0.89 | 1.12 |
| torch `torch.add(a, b, out=out)` | 1.14 | 1.38 |
| `a + b` where `a.requires_grad` | 2.05 | 2.39 |
| the same under `torch.no_grad()` | 1.45 | 1.51 |
| `a + b` on inference-mode tensors | 1.11 | 1.22 |
| `torch.ops.aten.add.Tensor(a, b)` | 2.81 | 3.11 |
| `a + b` inside a no-op `TorchDispatchMode` | 6.79 | 6.94 |

```mermaid
xychart-beta
  title "Cost of one 1-element add (µs)"
  x-axis ["py float", "numpy", "torch", "add_", "req_grad", "no_grad", "aten op", "Py mode"]
  y-axis "µs per call" 0 --> 7
  bar [0.02, 0.23, 1.05, 0.89, 2.05, 1.45, 2.81, 6.79]
```

Torch costs about 4.5x numpy and 50x a Python float add. Recording autograd adds about 1 µs:
one `AddBackward0` node allocation, saved inputs, and edges. `torch.ops.aten.add.Tensor` is
slower than `a + b` even though both reach the same kernel. My inference, not measured: the
`OpOverload` path goes through the generic schema-driven Python-to-`IValue` conversion and a
boxed call, while `a + b` uses generated, typed bindings. A `TorchDispatchMode` that does nothing
costs about 6x more. The dispatcher hits the `Python` key, the boxed fallback calls back into
Python, and the Python handler calls the op again, which redispatches below the Python key.

**Experiment: when does the overhead stop mattering?** `A + B` for float32 vectors of n
elements (best of 7):

| n | torch µs | numpy µs | torch G elem/s | numpy G elem/s |
|---|---|---|---|---|
| 1 | 1.34 | 0.43 | 0.00 | 0.00 |
| 100 | 0.98 | 0.25 | 0.10 | 0.40 |
| 1,000 | 0.75 | 0.34 | 1.34 | 2.91 |
| 10,000 | 1.90 | 2.37 | 5.26 | 4.23 |
| 100,000 | 14.3 | 21.7 | 7.01 | 4.61 |
| 1,000,000 | 936 | 779 | 1.07 | 1.28 |

The crossover is near 10⁴ elements. Below it, the fixed cost of about 1 µs dominates. The 10⁶
row falls off a cliff for both libraries. The 12 MB of operands and output are far larger than
the 1.3 MiB L2, so the loop runs at L3 or DRAM speed. I did not measure which (no hardware
counters). This fixed cost is the eager-mode tax
that the PyTorch 2 paper's TorchDynamo/Inductor work removes for whole graphs. It is also why
CUDA users hide it with asynchronous kernel launches: the CPU queues work ahead of the GPU.

**Experiment: what does a model actually run?** A `TorchDispatchMode` that logs each `func`
seen at the Python key, around `Linear(4,8) → ReLU → Linear(8,2) → softmax → sum` (`e3.py`):

```
forward : t, addmm, relu, detach, t, addmm, _softmax, detach, sum
backward: ones_like, expand, detach, _softmax_backward_data, t, mm, t, mm, t, sum.dim_IntList,
          view, detach, t, detach, detach, threshold_backward, t, mm, t, sum.dim_IntList, view,
          detach, t, detach
```

`nn.Linear` is `aten::linear`, a `CompositeImplicitAutograd` op, so the mode sees its parts
(`t` + `addmm`). The `detach` calls come from saving outputs for backward. The backward has
about 2.7x as many ops as the forward.

## 4. Autograd: a tape built while you run

PyTorch uses **reverse-mode automatic differentiation by operator overloading**. Each
differentiable op, when an input requires grad, creates a **`Node`** (the Python-visible
`grad_fn`). The node stores what the backward formula needs ("saved tensors") and **edges** to
the nodes that produced its inputs. The result is a DAG, built anew on every forward pass. This
is the "dynamic tape" of the 2019 paper. It is why a Python `if` inside a model just works: the
tape records only the branch that ran.

The source structures are `struct Node` (`torch/csrc/autograd/node.h:130`) with
`edge_list next_edges_` (`:713`), `uint64_t sequence_nr_` (`:652`, a per-thread creation
counter), `topological_nr_` (`:655`) and a pure virtual `apply(variable_list&&)` (`:644`). Leaf
tensors (the ones you create with `requires_grad=True`) get an **`AccumulateGrad`** node that adds
into `.grad`. The generated autograd kernels in `VariableType_*.cpp` (`AutogradCPU` in the table
above) build these nodes. The formulas come from `tools/autograd/derivatives.yaml`, which I did
not read.

**Saved tensors and version counters.** A `SavedVariable` records the tensor's version when it
is saved (`saved_variable.cpp:47`: `saved_version_ = variable._version();`). When backward
unpacks it, it compares (`:168`). Every in-place op bumps the counter through the
`ADInplaceOrView` kernel (`TensorImpl.h:461-470`, `bump()`), and the counter is shared with all
views. So "you modified something autograd needed" is detected exactly, at almost no cost, with
no data copied. One subtlety (`saved_variable.cpp:69-86`): if the saved tensor is the node's own
*output* (as for `exp`, whose derivative is its output), saving the tensor itself would create a
reference cycle (tensor → grad_fn → tensor). In that case only the data is saved, and the
`grad_fn` is re-attached on unpack.

**Experiment: walk a graph** (`e4.py`). For `y = x*w; z = y.sin(); L = (z*2).sum()`, walking
`grad_fn.next_functions` and printing the `_saved_*` attributes gives:

```
SumBackward0  saved={'self_sym_sizes': (2,)}
  MulBackward0  saved={'other': (), 'self': None}     # z*2: other is the wrapped scalar 2
    SinBackward0  saved={'self': (2,)}                # saves its input y
      MulBackward0  saved={'other': (2,), 'self': (2,)}
        AccumulateGrad                                # x
        AccumulateGrad                                # w
```

`y.grad_fn._saved_self is x` → `True` (a leaf input is saved as the same object), and
`z.grad_fn._saved_self is y` → `True`. For `z*2`, `self` is not saved (`None`): only the
derivative with respect to `z` is needed, and that needs only the constant. The
`_sequence_nr()` values were 0, 1, 3 for the three nodes I printed.

```mermaid
flowchart TB
  L(["L.backward()"]) --> Sum["SumBackward0<br/>saved sizes"]
  Sum --> M2["MulBackward0<br/>saved scalar 2"]
  M2 --> S["SinBackward0<br/>saved y at version 0"]
  S --> M1["MulBackward0<br/>saved x and w"]
  M1 --> AGx["AccumulateGrad"]
  M1 --> AGw["AccumulateGrad"]
  AGx -.-> x(["x.grad"])
  AGw -.-> w(["w.grad"])
```

**Experiment: the in-place check** (`e4.py`):

```python
a = torch.tensor([1., 2.], requires_grad=True)
b = a * 1; c = b.sin()   # SinBackward0 saves b at version 0
b.mul_(2)                # b._version: 0 -> 1
c.sum().backward()
```

```
RuntimeError: one of the variables needed for gradient computation has been modified by an
inplace operation: [torch.FloatTensor [2]], which is output 0 of Mul, is at version 1;
expected version 0 instead. Hint: enable anomaly detection ...
```

The same happens for `d = a.exp(); d.add_(1)` ("output 0 of Exp"), because exp saves its output.
`a.add_(1)` on the leaf itself fails earlier: `a leaf Variable that requires grad is being used in
an in-place operation`.

**The engine.** `loss.backward()` calls `Engine::execute` (`engine.cpp:1428`). It runs in three
steps:

1. `compute_dependencies` (`:1360`) walks the graph from the root and counts, for each node, how
   many incoming gradients it must wait for (`GraphTask::dependencies_`, `graph_task.h:31`).
2. The root goes into a **ready queue**. The queue is a `std::priority_queue` ordered by
   `CompareNodeTaskTime` (`engine.h:91-106`): among tasks at the same re-entrancy depth, the
   node with the higher `sequence_nr` (the one created later) runs first. That is roughly reverse
   creation order, which tends to free memory early.
3. `evaluate_function` (`:1168`) calls the node, then for each output edge adds the gradient to
   the next node's `InputBuffer` (summing when several paths meet) and decrements its dependency
   count. A node whose count reaches zero is pushed onto the queue (`:1280-1342`).

On CPU, the thread that called `backward()` runs the loop itself (`engine.cpp:561-573`, "the
owning thread of the backward call drives the thread_main synchronously"). Each GPU device has
its own worker thread. After the backward, saved tensors are freed unless you pass
`retain_graph=True`.

**Experiment: retain_graph and higher-order gradients** (`e4.py`, with `q = p**3` at `p = 2`):

| step | result |
|---|---|
| `q.backward(retain_graph=True)` | `p.grad` = 12 |
| `q.backward()` again | `p.grad` = 24 (gradients **accumulate**) |
| a third `q.backward()` | `RuntimeError: Trying to backward through the graph a second time (or directly access saved tensors after they have already been freed)` |
| `g = grad(q, p, create_graph=True)` | 12, and `g.grad_fn` is a `MulBackward0`: the backward pass itself was recorded |
| `grad(g, p, create_graph=True)` | 12 (= 6p) |
| `grad(h, p)` | 6 |

`create_graph=True` simply leaves recording on while the backward formulas run. They are
ordinary differentiable aten ops, so the result has its own tape.

**Experiment: backward vs forward cost** (`e4b.py`, best of 7; MLP = 3 Linear layers with ReLU):

| workload | forward no_grad ms | forward with grad ms | backward ms | backward / forward |
|---|---|---|---|---|
| MLP B=64, H=256 | 0.190 | 0.162 | 0.305 | 1.9 |
| MLP B=256, H=1024 | 11.1 (noisy) | 7.2 | 20.3 | 2.8 |
| MLP B=1024, H=2048 | 190 | 189 | 292 | 1.5 |
| chain of 1000 `y = y*1.0001` on 1 element | 1.70 µs/op | 1.94 µs/op | 4.52 µs/node | 2.3 |

For matrix multiplies the textbook ratio is 2: each Linear needs a matmul for the input gradient
and one for the weight gradient. The measurements land between 1.5 and 2.8, with noise. For tiny
ops, the backward costs 4.5 µs per node, more than the forward op. That is pure engine
bookkeeping: hash maps for dependencies and input buffers, a priority queue, and a kernel call
for each gradient. Recording grad during the forward costs only about 0.24 µs per op on top of
`no_grad`.

## 5. Memory: a thin CPU allocator, a caching CUDA allocator

**CPU.** `c10/core/impl/alloc_cpu.cpp` `alloc_cpu()` is short. It calls
`posix_memalign(&data, c10_compute_alignment(nbytes), nbytes)` with 64-byte alignment
(`gAlignment = 64`, `alignment.h:15`, so AVX-512 loads stay aligned), optionally moves the pages
to the current NUMA node, and optionally zero- or junk-fills them for debugging. There is no
cache of freed blocks. Freed memory goes back to glibc malloc, which is described in
[35-allocators.md](35-allocators.md). Transparent huge pages are opt-in: only with
`THP_MEM_ALLOC_ENABLE=1` does PyTorch call `madvise(MADV_HUGEPAGE)` for buffers of 2 MiB or more
(`alloc_cpu.cpp:58-70, 136-145`, `gAlloc_threshold_thp`).

glibc's behaviour therefore decides what you see. Allocations of 128 KiB and more start out as
private `mmap`s. When one is freed, glibc raises its threshold to that size (up to 32 MiB on
64-bit), so a loop of equal-sized medium tensors is soon served from the heap and reused. Above
32 MiB, every allocation is a fresh `mmap` and every page faults on first touch.

**Experiment: allocate and free in a loop** (`e5.py`: `torch.ones(n)` vs
`np.ones(n, float32)`, 200 iterations, or 20 for 64 MiB; minor faults from `getrusage`):

| size | library | µs per alloc+fill+free | minor page faults per iteration | RSS growth |
|---|---|---|---|---|
| 4 KiB | torch | 11.4 | 0 | 0 |
| 4 KiB | numpy | 28.6 (noisy) | 0 | 0 |
| 256 KiB | torch | 39.1 | 0 | 0 |
| 256 KiB | numpy | 39.3 | 0 | 0 |
| 4 MiB | torch | 638 | 0 | 0 |
| 4 MiB | numpy | 590 | 0 | 0 |
| 64 MiB | torch | 38,721 | **16,385** | +64 MiB peak |
| 64 MiB | numpy | 14,285 | **544** | +64 MiB peak |

At 64 MiB, torch faults once per 4 KiB page (16,384 pages plus one). numpy faults about 30 times
less. That is numpy's own `madvise(MADV_HUGEPAGE)` on large arrays, and this kernel's THP mode
is `madvise`. To confirm, I flipped each library's switch (`e5b.py`, a 64 MiB `ones`, 15
iterations, two runs per setting):

| setting | torch faults/iter | numpy faults/iter | torch best ms | numpy best ms |
|---|---|---|---|---|
| defaults | 16,385 | 1,634–6,369 | 32–35 | 21–25 |
| `THP_MEM_ALLOC_ENABLE=1` | 885–1,566 | 544–919 | 9.6–9.8 | 6.2–8.9 |
| `NUMPY_MADVISE_HUGEPAGE=0` | 16,385 | 16,385 | 21–39 | 33–56 |

With huge pages, the fault count drops about 10–30x and allocation plus fill gets 3x faster. In
`e1c.py`, `torch.empty(4096,4096)` alone took 0.05 ms, `.fill_(1)` on a fresh one took 45 ms,
and `.fill_(1)` on a reused buffer took 16 ms. On CPU, first-touch page faults are the real cost
of "allocation".

**Experiment: per-tensor overhead.** I kept 100,000 one-element objects alive (`e5d.py`, one
process per row) and divided the RSS growth by 100,000:

| object | bytes each |
|---|---|
| `np.ones(1)` | 159 |
| numpy view `nb[0:1]` | 128 |
| `torch.ones(1)` | 460 |
| `torch.ones(1, requires_grad=True)` | 719 |
| torch view `base[0:1]` | 601 |

A torch tensor is a Python object, a `TensorImpl` with inline sizes and strides, a separate
`StorageImpl`, and a 64-byte-aligned data block. That is three or four heap blocks against
numpy's two. `requires_grad` adds an `AutogradMeta`. A view costs *more* than a fresh tensor even
though it shares the data. My guess, which I did not verify in source: views carry extra
view-tracking autograd metadata (the base tensor and how to replay the view), which the in-place
correctness rules need.

**CUDA (from source only; there is no GPU here).** `cudaMalloc` and `cudaFree` are slow and
synchronize the device, so `c10/cuda/CUDACachingAllocator.cpp` keeps freed blocks. Its header
comment (lines ~95-125) gives the rules:

- Blocks belong to a **stream**. A freed block is reused only on the same stream, unless
  `recordStream()` says another stream used it. Then the allocator records CUDA events and waits
  for them (`insert_events`, `stream_uses`).
- There are two pools: **small** (requests of at most 1 MiB, `kSmallSize`), carved out of 2 MiB
  segments (`kSmallBuffer`), and **large**. Sizes round up to 512 bytes (`kMinBlockSize`).
  Requests between 1 MiB and 10 MiB (`kMinLargeAlloc`) allocate a 20 MiB segment and split it.
  Larger ones round up to 2 MiB (`kRoundLarge`; constants in `c10/core/AllocatorConfig.h:15-23`).
- `malloc` (`:1860`) tries a **best-fit** free block (`get_free_block`), splitting it if it is
  big enough. If none fits, it calls `cudaMalloc` (`alloc_block`). If that fails, it frees
  cached blocks that are large enough and retries, and as a last resort frees all cached
  non-split blocks (`release_cached_blocks`) and retries before raising OOM. Freed neighbours are
  merged again (`try_merge_blocks`).
- Blocks at or above `max_split_size` are never split, which limits fragmentation. Expandable
  segments, which grow one virtual mapping with the CUDA driver's VMM API, are an option.

```mermaid
flowchart TB
  req["malloc(size, stream)"] --> round["round size: 512 B units,<br/>pick small pool (1 MiB or less) or large pool"]
  round --> fit{"best-fit free block<br/>in this stream's pool?"}
  fit -- yes --> split{"much larger<br/>than needed?"}
  split -- yes --> sp["split, remainder<br/>back to the pool"]
  split -- no --> use["hand out block"]
  sp --> use
  fit -- no --> cm["cudaMalloc a new segment:<br/>2 MiB small, 20 MiB mid, rounded large"]
  cm -- ok --> use
  cm -- OOM --> rel1["free cached blocks that are big enough,<br/>retry"]
  rel1 -- still OOM --> rel2["free all non-split cached blocks,<br/>retry"]
  rel2 -- still OOM --> oom["raise OutOfMemoryError"]
  use --> fr["free(block)"]
  fr --> ev{"used on other streams?"}
  ev -- yes --> wait["record events, reuse<br/>only after they complete"]
  ev -- no --> back["merge with free neighbours,<br/>return to pool, not to CUDA"]
```

This is why `nvidia-smi` shows PyTorch "using" memory that tensors no longer hold, and why
`torch.cuda.empty_cache()` exists. The 2019 paper presents the caching allocator, together with
Python reference counting (tensors are freed the moment the last reference goes, see
[28-cpython.md](28-cpython.md)), as a main reason eager mode can be fast on GPUs. That is the
paper's claim; I could not test it here.

## 6. TorchScript, briefly

Before PyTorch 2, the way to get a whole-program graph was **TorchScript**. `torch.jit.trace`
records the ops of one run. `torch.jit.script` parses the Python *source* of a restricted Python
subset into its own IR, with real control flow (`prim::If`, `prim::Loop`), which an interpreter
or an optimizing executor can then run without Python. In 2.15 it is formally on the way out.

**Experiment** (`e9.py`): scripting a function with a data-dependent `if`:

```
UserWarning: `torch.jit.script` is deprecated. Please switch to `torch.compile` or `torch.export`.
graph(%x.1 : Tensor):
  %y.1 : Tensor = aten::sin(%x.1)
  %5 : Tensor = aten::sum(%y.1, %4)
  %7 : Tensor = aten::gt(%5, %6)
  %9 : bool = aten::Bool(%7)
  %y : Tensor = prim::If(%9)
    block0():
      %y.7 : Tensor = aten::add(%y.1, %12, %12)
      -> (%y.7)
    block1():
      -> (%y.1)
  %21 : Tensor = aten::cos(%y)
  %23 : Tensor = aten::mul(%21, %22)
  return (%23)
```

TorchScript captures the branch that `torch.compile` cannot (section 7). The price is that the
user must write in its subset of Python. The PyTorch 2 paper argues this is why it was hard to
adopt: real model code uses arbitrary Python, and a compiler that rejects programs gets used
less than one that only falls back.

## 7. torch.compile: Dynamo, AOTAutograd, Inductor

`torch.compile` has three stages:

1. **TorchDynamo** captures FX graphs from unmodified Python by rewriting bytecode.
2. **AOTAutograd** turns each graph into a forward graph and a backward graph of primitive aten
   ops.
3. **Inductor** compiles those graphs to fused loops in C++ (CPU) or Triton (GPU).

**PEP 523 frame hook.** CPython lets an extension replace the function that evaluates a frame
(`_PyInterpreterState_SetEvalFrameFunc`; frames and the eval loop are covered in
[28-cpython.md](28-cpython.md)). Dynamo installs `dynamo_custom_eval_frame_shim`
(`torch/csrc/dynamo/eval_frame.c:269-313`). For every Python frame, the C++ side
(`dynamo__custom_eval_frame`, `eval_frame_cpp.cpp:315`) first looks up the code object's cache
of compiled entries and runs their **guards**: fast checks that the conditions the compiled code
assumed still hold. If a guard set passes, it runs the stored, rewritten bytecode. On a miss, it
calls the Python callback (`ConvertFrameAssert.__call__`, `convert_frame.py:624-654` →
`_compile`, `:1711`).

**Symbolic execution of bytecode.** `InstructionTranslator` (`symbolic_convert.py:5524`) steps
through the function's bytecode one instruction at a time (`step`, `:1875`). Instead of values,
the stack holds `VariableTracker`s. A `TensorVariable` wraps a *fake tensor*: a tensor with
shape, dtype and device but no data, run through the `Meta` and fake-tensor machinery from
section 2. Torch calls on these become nodes in an **FX graph**, a simple Python-level IR of
`call_function` nodes. Python-level things such as list ops, dicts, attribute lookups and
inlined function calls are evaluated at compile time. They leave only guards behind, for example
"this attribute is still the same object" or "x has shape [8]".

**Graph breaks.** When Dynamo meets something it cannot trace, such as a Python `if` on a tensor
*value* or a call to `print`, it compiles the graph so far (`OutputGraph.compile_subgraph`,
`output_graph.py:2060`) and emits bytecode that runs the unsupported instruction in normal
Python. It then continues in a generated **resume function** for the rest of the frame
(`create_call_resume_at`, `symbolic_convert.py:3740`). Resume functions are themselves frames,
so Dynamo compiles them on their first call. For a conditional jump on a tensor,
`generic_jump` (`:757`) raises the "Data-dependent branching" graph break with a hint to use
`torch.cond`, then `jump_graph_break` (`:821-870`) builds resume functions for both branch
targets.

```mermaid
flowchart TB
  call["call f(x)"] --> hook["PEP 523 hook:<br/>dynamo custom eval frame"]
  hook --> guards{"cached entry whose<br/>guards pass?"}
  guards -- yes --> run["run rewritten bytecode:<br/>compiled graph, then Python glue"]
  guards -- no --> trace["InstructionTranslator:<br/>symbolic step per bytecode"]
  trace --> ok{"instruction<br/>traceable?"}
  ok -- yes --> trace
  ok -- "no: data-dependent if, print" --> gb["graph break: compile graph so far,<br/>emit bytecode for the unsupported part,<br/>call resume function"]
  ok -- "return reached" --> done["compile whole graph"]
  gb --> be["backend: AOTAutograd, then Inductor"]
  done --> be
  be --> store["store code + guards<br/>in the code object cache"]
  store --> run
  run -. resume functions are frames too .-> hook
```

**Experiment: graph breaks** (`e7b.py`, `TORCH_LOGS=graph_breaks`, plus `torch._dynamo.explain`):

```python
def f(x):
    y = x.sin() * 2
    if y.sum() > 0:          # data-dependent Python branch
        y = y + 1
    else:
        y = y - 1
    print("side effect")      # another graph break
    return y.cos()
```

`explain` reported `graph_count 3, graph_break_count 2`. The graphs, as Dynamo printed them:

```python
# graph 0: everything up to the branch. It returns the condition to Python.
def forward(self, L_x_):
    sin = l_x_.sin(); y = sin * 2; sum_1 = y.sum(); gt = sum_1 > 0
    return (gt, y)
# graph 1: the branch that was taken, in a resume function, up to print()
def forward(self, L_y_):
    y = l_y_ - 1
    return (y,)
# graph 2: after print()
def forward(self, L_y_):
    cos = l_y_.cos()
    return (cos,)
```

The log names each reason: `Graph Break Reason: Data-dependent branching ... Developer debug
context: attempted to jump with TensorVariable()`, and `Failed to trace builtin operator ...
print`. Compiled and eager results matched to 1.8e-7 maximum absolute difference. (In one run
`torch.allclose` said False. That is because its default `atol=1e-8` is tighter than float32
rounding near zero, not a wrong result.)

**AOTAutograd** (`torch/_functorch/aot_autograd.py`, not in my sparse checkout; I used the logs)
re-traces the Dynamo graph with fake tensors through the dispatcher. It first passes through the
**Functionalize** key, which rewrites in-place ops and views into pure functional ops. The
metadata in the log shows `raw_type=<class 'torch._subclasses.functional_tensor.FunctionalTensor'>`.
It traces the autograd formulas into one **joint** forward+backward graph, and then a
**min-cut partitioner** decides what the forward saves and what the backward recomputes.

**Experiment: forward and backward graphs** (`e7d.py`, `TORCH_LOGS=aot_graphs`) for
`f(x) = x.sin().cos()*2 + 1` with `x.requires_grad`:

```python
# Forward graph: saves only its input (primals_2) and the size symbol
def forward(self, primals_1: "Sym(s77)", primals_2: "f32[s77][1]cpu"):
    sin = aten.sin(primals_2); cos = aten.cos(sin); mul = aten.mul(cos, 2); add = aten.add(mul, 1)
    return (add, primals_2, primals_1)
# Backward graph: recomputes sin(x) instead of having saved it
def forward(self, primals_1, primals_2, tangents_1):
    mul_1 = aten.mul(tangents_1, 2); sin = aten.sin(primals_2); sin_1 = aten.sin(sin)
    neg = aten.neg(sin_1); mul_2 = aten.mul(mul_1, neg); cos_1 = aten.cos(primals_2)
    mul_3 = aten.mul(mul_2, cos_1)
    return (None, mul_3)
```

Eager autograd would save `sin(x)` for `CosBackward0`. The partitioner chose to save nothing but
`x` and recompute `sin` in the backward kernel. Pointwise recomputation is nearly free once it
is fused, and the memory saving is real. The gradient matched the analytic
`-sin(sin x)·cos x·2` (`allclose` True). The compiled region shows up in eager autograd as one
node. In `e7e.py`, `g(x).grad_fn` was `CompiledFunctionBackward`, and its `next_functions` was
`(AccumulateGrad, 0)`. So the ordinary engine from section 4 drives the backward and calls the
compiled backward kernel as a single node.

**Inductor** (`torch/_inductor`). `compile_fx` (`compile_fx.py:3133`) runs decompositions and
FX passes. `GraphLowering` (`graph.py:390`, an `fx.Interpreter`) lowers each aten op to
Inductor's loop-level IR (`lowering.py`). The **scheduler** fuses compatible loops. Codegen
then emits either Triton kernels (GPU, see [76-gpus.md](76-gpus.md)) or C++. On CPU the C++
backend is `CppScheduling` / `CppKernel` / `CppVecKernel` (`codegen/cpp.py:5110, 2093, 2864`).
It writes `at::vec::Vectorized<float>` code, which maps to AVX-512/AVX2 intrinsics (see
[34-cpu.md](34-cpu.md)), and wraps outer loops in `#pragma omp parallel` / `#pragma omp for`
(`WorkSharing`, `:6195-6232`, and `LoopLevel`, `:6303`). The generated code is compiled with
g++ into a `.so` and loaded with a small Python wrapper module (`graph.py:3083 codegen`,
`:3142 compile_to_module`).

**Experiment: the generated C++** (`TORCH_LOGS=output_code`, `f(x) = x.sin().cos()*2+1`,
x float32[1,000,000]). Four eager ops became one kernel:

```cpp
cpp_fused_add_cos_mul_sin_0 = async_compile.cpp_pybinding(['const float*', 'float*'], r'''
#include <torch/csrc/inductor/cpp_prefix.h>
extern "C"  void  kernel(const float* in_ptr0, float* out_ptr0)
{
    for(int64_t x0=static_cast<int64_t>(0L); x0<static_cast<int64_t>(1000000L); x0+=static_cast<int64_t>(16L))
    {
        auto tmp0 = at::vec::Vectorized<float>::loadu(in_ptr0 + static_cast<int64_t>(x0), static_cast<int64_t>(16));
        auto tmp1 = tmp0.sin();
        auto tmp2 = tmp1.cos();
        auto tmp5 = tmp2 * at::vec::Vectorized<float>(static_cast<float>(2.0));
        auto tmp8 = tmp5 + at::vec::Vectorized<float>(static_cast<float>(1.0));
        tmp8.store(out_ptr0 + static_cast<int64_t>(x0));
    }
}''')
# wrapper:  assert_size_stride(arg0_1, (1000000, ), (1, ), 'input')
#           buf0 = empty_strided_cpu((1000000, ), (1, ), torch.float32)
#           cpp_fused_add_cos_mul_sin_0(arg0_1, buf0)
```

(I removed the integer-division error flag lines and folded the constants for brevity.) Sixteen
floats per step is one 512-bit vector: Inductor's ISA probe found AVX-512 and compiled with
`-D CPU_CAPABILITY_AVX512 -O3 -march=native -fopenmp`. There is no `#pragma omp` because the
machine has one thread. The shape is baked in (`1000000L`), and the wrapper re-checks it with
`assert_size_stride`.

**Experiment: recompilation and dynamic shapes** (`e7c.py`,
`TORCH_LOGS=recompiles,dynamic,guards`). I called the compiled function on sizes 8, 16, 32, 64,
then 8 again:

| call size | time of that call (ms, warm on-disk caches) | unique graphs so far |
|---|---|---|
| 8 | 253 | 1 |
| 16 | 73 | 2 |
| 32 | under 0.1 | 2 |
| 64 | under 0.1 | 2 |
| 8 | under 0.1 | 2 |

The log tells the story:

```
[__guards]     | | +- TENSOR_MATCH: check_tensor(L['x'], Tensor, DispatchKeySet(CPU, BackendSelect, ADInplaceOrView, AutogradCPU), torch.float32, ...
[__guards] Guard eval latency = 19.83 us
[__recompiles] Recompiling function f in /tmp/pytorch-exp/s/e7c.py:2
    triggered by the following guard failure(s):
    - 0/0: tensor 'x' size mismatch at index 0. expected 8, actual 16
marking L['x'] as dynamic (from automatic dynamic/PGO)
create_symbol s77 = 16 for L['x'].size()[0] [2, int_oo]
[__guards] LAMBDA_GUARD: 2 <= L['x'].size()[0]
```

The first compile specializes on the exact shape. When the shape changes, Dynamo
**recompiles once with the size as a symbol `s77`**, guarded only by `2 <= size`. Sizes 0 and 1
stay specialized. This is the documented "0/1 specialization": a size-1 dimension broadcasts,
so it cannot share code with the general case. After that, every size reuses the
same code. The final size-8 call still hit the original static entry, which is checked first.
The symbolic kernel's loop bound becomes a parameter `ks0`, and a masked tail handles the
remainder:

```cpp
extern "C" void kernel(const float* in_ptr0, float* out_ptr0, const int64_t ks0)
  for(x0 = 0; x0 < ks0; x0 += 16) {
    if (x0 < 16*(ks0/16)) { ...full 16-lane vector... }
    if (x0 >= 16*(ks0/16) && x0 < ks0) { loadu(in_ptr0 + x0, ks0 - 16*(ks0/16)) ...masked tail... }
```

With `dynamic=False` the same three sizes produced three more graphs (5 in total). Changing
backend options also forces a recompile: the log shows `BACKEND_MATCH failure`.

**Experiment: speedups on this CPU** (`e7a.py`, best of 7 interleaved samples, `no_grad`;
"first call" uses warm on-disk caches):

| workload | first call s | eager µs | compiled µs | speedup |
|---|---|---|---|---|
| chain, N=16 | 0.61 | 11.5 | 29.3 | **0.39x** |
| chain, N=100,000 | 0.07 | 224 | 111 | 2.0x |
| chain, N=1,000,000 | 0.10 | 4,670 | 911 | **5.1x** |
| MLP 256→256→256→10, GELU, batch 64 | 1.18 | 415 | 329 | 1.26x |

```mermaid
xychart-beta
  title "torch.compile speedup over eager"
  x-axis ["chain N=16", "chain N=1e5", "chain N=1e6", "MLP b64"]
  y-axis "eager time / compiled time" 0 --> 6
  bar [0.39, 2.01, 5.12, 1.26]
```

Fusion helps when there is memory traffic to remove. Eager makes four passes, each writing a
fresh 4 MB intermediate. The compiled kernel makes one pass. For a 16-element input, compiling
makes things *slower*: the guard check (about 20 µs according to the guard log) and the wrapper
cost more than the four eager ops. The MLP gains little, because its time is in GEMMs that both
paths hand to the same BLAS. The cached wrapper shows
`extern_kernels.addmm(bias, x, reinterpret_tensor(weight, (256, 256), (1, 256), 0), out=buf0)`
followed by `cpp_fused_gelu_0(buf1)`. The bias add stays inside `addmm`, the weight transpose is
just a stride change (section 1), and only GELU becomes generated code. It runs in place on the
GEMM output, which saves one buffer per layer. The PyTorch 2 paper reports 2.27x for inference and 1.41x for
training (geometric mean on an A100 across 180+ models). GPU kernel-launch overhead is larger
than anything this CPU test can show, so I can only say these numbers point the same way.

**Experiment: compile cost and memory.** The kernel compile and the Python process did not fit
in memory together. The Python process with Dynamo and Inductor imported held 351 MB RSS before
compiling anything (225 MB after `import torch` alone, of which 150 MB is anonymous memory). It
peaked at 361–424 MB PSS while compiling. The first try also built a precompiled header
(`cc1plus` at 495 MB) and was killed. So I set `TORCHINDUCTOR_CPP_CACHE_PRECOMPILE_HEADERS=0`
and `TORCHINDUCTOR_COMPILE_THREADS=1`, and pointed `CXX` at a wrapper. The wrapper passes small
compiler probes through, but logs and fails any compile of a kernel in the cache directory. I ran
the logged g++ commands alone, then reran the script. Inductor's `CppCodeCache` skips the build
when the `.so` exists (`codecache.py`, `_worker_compile_cpp`: `if not
os.path.exists(builder.get_target_file_path())`). The measured costs:

| cost | measured |
|---|---|
| ISA probe compiles (AVX-512, AVX2, ...), each | 3.8–5.0 s wall, cc1plus peak 250–255 MB |
| g++ for one fused kernel | 1.9–4.9 s wall, 1.5–1.9 s CPU, cc1plus peak 318–325 MB |
| very first `torch.compile` call in a fresh venv (first imports write `.pyc` files, no caches; C++ excluded) | 5.3 s |
| first call with FX/AOT caches disabled, `.pyc` and kernel `.so` present (3 runs) | 0.40, 0.88, 1.34 s |
| first call of a second compiled function in the same process | 0.07–0.18 s |
| first call with FX graph cache warm | 0.30–0.61 s |

So from a cold start, the first compiled call of a 4-op function costs several seconds: Python
tracing plus lowering of about 0.4–1 s once imports are warm, plus about 2–5 s of g++. That is
why Inductor caches at three levels: the FX graph, AOTAutograd, and the compiled `.so`.

## 8. A tiny autograd engine, checked against torch.autograd

To show that the tape is a simple idea, here is a 60-line engine in numpy
(`/tmp/pytorch-exp/s/tinygrad.py`). It has PyTorch's pieces: nodes with saved tensors and next
edges, `AccumulateGrad` for leaves, version counters checked at unpack, and an engine that
counts dependencies and runs a ready queue:

```python
import numpy as np
from collections import deque

class Node:                                  # like torch::autograd::Node
    def __init__(self, name, backward, saved, inputs):
        self.name, self.backward, self.saved = name, backward, saved
        self.saved_versions = [t._version for t in saved]   # like SavedVariable::saved_version_
        self.next = [t.grad_fn or t.acc for t in inputs if t.requires_grad]  # next_edges_
        self.inputs = inputs

class Acc:                                   # like AccumulateGrad
    def __init__(self, t): self.t, self.name, self.next = t, "AccumulateGrad", []

class T:
    def __init__(self, data, requires_grad=False, grad_fn=None):
        self.data = np.asarray(data, dtype=np.float64)
        self.requires_grad, self.grad_fn, self.grad, self._version = requires_grad, grad_fn, None, 0
        self.acc = Acc(self) if requires_grad and grad_fn is None else None
    def add_(self, c):                       # in-place op bumps the version counter
        self.data += c; self._version += 1; return self

def op(name, fwd, bwd, *ins, save=()):
    out = T(fwd(*[t.data for t in ins]))
    if any(t.requires_grad for t in ins):    # record onto the tape only if needed
        out.requires_grad = True
        out.grad_fn = Node(name, bwd, list(save) if save else list(ins), list(ins))
    return out

def mul(a, b): return op("MulBackward", np.multiply, lambda g, a, b: (g * b.data, g * a.data), a, b)
def add(a, b): return op("AddBackward", np.add, lambda g, a, b: (g, g), a, b)
def sin(a):    return op("SinBackward", np.sin, lambda g, a: (g * np.cos(a.data),), a)
def exp(a):
    out = op("ExpBackward", np.exp, None, a)
    out.grad_fn.backward = lambda g, o: (g * o.data,)   # exp saves its *output*
    out.grad_fn.saved, out.grad_fn.saved_versions = [out], [0]
    return out
def sum_(a):   return op("SumBackward", np.sum, lambda g, a: (g * np.ones_like(a.data),), a)

def backward(root):
    deps, stack, seen = {}, [root.grad_fn], set()      # Engine::compute_dependencies
    while stack:
        n = stack.pop()
        for m in n.next:
            deps[m] = deps.get(m, 0) + 1
            if m not in seen: seen.add(m); stack.append(m)
    buf = {root.grad_fn: np.ones_like(root.data)}      # InputBuffer per node
    ready = deque([root.grad_fn])                      # ReadyQueue
    while ready:
        n = ready.popleft(); g = buf.pop(n)
        if isinstance(n, Acc):
            n.t.grad = g if n.t.grad is None else n.t.grad + g; continue
        for t, v in zip(n.saved, n.saved_versions):    # SavedVariable::unpack check
            if t._version != v:
                raise RuntimeError(f"{n.name}: saved tensor modified in place (version {t._version}, expected {v})")
        grads = n.backward(g, *n.saved)
        targets = [t.grad_fn or t.acc if t.requires_grad else None for t in n.inputs]
        for tgt, gr in zip(targets, grads):
            if tgt is None: continue
            buf[tgt] = buf[tgt] + gr if tgt in buf else gr  # accumulate fan-in
            deps[tgt] -= 1
            if deps[tgt] == 0: ready.append(tgt)
```

**Experiment** (`e8.py`): `L = sum(sin(x*w) * exp(x) + x*w)` with
`x = [0.5, -1, 2]` and `w = [1.5, 0.3, -0.7]`, in float64, against the same expression in torch:

| quantity | tiny engine | torch.autograd |
|---|---|---|
| L | −7.216426823458106 | −7.216426823458106 |
| dL/dx | [4.43335883, 0.29671879, −8.86067107] | [4.43335883, 0.29671879, −8.86067107] |
| dL/dw | [1.1031755, −1.35144865, 4.51179351] | [1.1031755, −1.35144865, 4.51179351] |
| max abs difference | 0.0 | |

The results are bit-identical. The `x*w` node has two consumers (`sin` and the final `add`), so
its gradient is the sum of two incoming contributions, accumulated in the input buffer before
the dependency count reaches zero. The version check works the same way:
`b = mul(a, ...); c = sin(b); b.add_(1.0); backward(sum_(c))` raises
`SinBackward: saved tensor modified in place (version 1, expected 0)`.

The surprising number: for a 1000-op chain of 1-element multiplies (forward plus backward, best
of 5), the pure-Python engine took **4.33 ms** and torch took **4.56 ms**. At this size both are
pure overhead, and PyTorch's C++ engine buys nothing because every op still crosses the Python
binding. On real tensor sizes the comparison flips completely: the C++ kernels and the absence
of Python per node are what matter there.

## Things that make PyTorch special

- **A tensor is just a header over shared storage.** Sizes, strides and offset make transpose,
  slice, expand (stride 0) and `as_strided` free. The shared version counter makes in-place
  mutation of a view safe to check.
- **One dispatcher for every concern.** Autograd, autocast, vmap, conjugation, functionalization,
  Python subclasses and backends are all just keys in a 64-bit set. They are resolved by one
  table lookup per op and stacked by redispatching. Boxed fallbacks let one function implement a
  concern for every operator: `native_functions.yaml` alone has 2,590 `- func:` entries.
- **A dynamic tape.** The backward graph is rebuilt by every forward pass, so Python control flow
  costs nothing to support. A backward pass is a dependency-counted walk run on the caller's
  thread on CPU.
- **Eager first, graphs on demand.** About 1 µs per op is the price of eager mode. torch.compile
  pays it back by intercepting CPython frames (PEP 523) rather than asking users to rewrite code.
  It falls back to Python at graph breaks instead of failing, and guards plus recompilation keep
  the compiled code honest.
- **Memory policy differs by device.** The CPU allocator is a thin `posix_memalign` without
  huge pages by default (16,385 faults per fresh 64 MiB tensor here). The CUDA allocator is an
  elaborate per-stream, best-fit, split-and-merge cache.
- **The compiler emits ordinary C++ or Triton** that you can read (`TORCH_LOGS=output_code`). The
  min-cut partitioner chooses recomputation over saving when fusion makes recomputation cheap.

## Where to start reading

1. Edward Yang, [*PyTorch internals*](http://blog.ezyang.com/2019/05/pytorch-internals/), for the
   mental model, then `c10/core/TensorImpl.h` (fields around line 3020) and `StorageImpl.h`.
2. `aten/src/ATen/native/native_functions.yaml`: search for `add.Tensor`, `add.out`, `transpose.int`.
3. `c10/core/DispatchKey.h` (the enum, in priority order), the big comment at the top of
   `c10/core/DispatchKeySet.h`, then `Dispatcher.h:785` (`Dispatcher::call`) and
   `OperatorEntry.cpp:362` (how table slots are chosen).
4. Run `torch._C._dispatch_dump_table("aten::add.Tensor")` and `torch._C._dispatch_keys(t)` on
   your own tensors.
5. `torch/csrc/autograd/node.h` (`struct Node`), `saved_variable.cpp` (version checks),
   `engine.cpp` (`execute`, `compute_dependencies`, `evaluate_function`) and `engine.h`
   (`ReadyQueue`).
6. Paszke et al. 2019 for the design reasons: imperative, Pythonic, the caching allocator, and
   refcounting.
7. `c10/cuda/CUDACachingAllocator.cpp`: the header comment, then `malloc` at line ~1860.
8. Ansel et al. 2024 (PyTorch 2), then `torch/csrc/dynamo/eval_frame.c` and
   `eval_frame_cpp.cpp`, `torch/_dynamo/convert_frame.py` (`_compile`) and
   `symbolic_convert.py` (`step`, `generic_jump`).
9. `torch/_inductor/graph.py` (`GraphLowering`) and `codegen/cpp.py` (`CppKernel`,
   `CppVecKernel`, `WorkSharing`). Read them together with `TORCH_LOGS=output_code,aot_graphs`
   output from a small function.

---

[← 78. React](78-react.md) · [Index](README.md) · [80. Stockfish →](80-stockfish.md)
