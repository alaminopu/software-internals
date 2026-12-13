# Containers and sandboxing: namespaces, cgroups, overlayfs, runc, gVisor and Firecracker

Source read: `opencontainers/runc` at `130fae3` (2026-11-02, a shallow clone, which vendors
`opencontainers/runtime-spec` v1.3.0 and `opencontainers/cgroups` v0.1.0);
`google/gvisor` at `471d6df` (2026-11-02, a blobless sparse checkout of `pkg/sentry/syscalls`,
`pkg/sentry/kernel`, `pkg/sentry/platform`, `pkg/seccomp`, `runsc/` and `g3doc/`);
`firecracker-microvm/firecracker` at `e3931a5` (2026-11-03, sparse: `docs/`, `src/vmm/src`,
`src/jailer`, `resources/seccomp`). For the kernel side I read single files from
`torvalds/linux` at `6628e7d` (7.4-rc1) with `git show`: `kernel/signal.c`, `fs/overlayfs/`,
`mm/memcontrol.c` and `kernel/sched/fair.c`.
Experiments: the VM's kernel, **Linux 6.1.158** (1 vCPU, about 2 GB RAM, cgroup v2 only), with
`unshare` and `ip` from util-linux/iproute2, **runc 1.5.2** (already installed, `spec: 1.3.0`),
**runsc release-20261102.0** (the prebuilt gVisor release tarball, sha512 checked), a static
busybox rootfs, `strace`, and a small C program built with `gcc -static`. **`/dev/kvm` does not
exist in this VM** (VMs don't expose KVM), so I couldn't run Firecracker or gVisor's KVM
platform. The Firecracker sections are from source and docs only. Other workloads share the
CPU, so every timing is a small-sample measurement on a noisy machine.

## What it is

A **container** is not a thing the Linux kernel knows about. It is an ordinary process that
the kernel has been told to lie to and to limit:

| Mechanism | What it changes for the process | Section |
|---|---|---|
| **Namespaces** | What it can *see*: its own PIDs, hostname, mounts, network interfaces, user IDs | 1 |
| **cgroups v2** | How much it can *use*: memory, CPU time, number of processes, I/O | 2 |
| **overlayfs** | Its *root filesystem*: shared read-only image layers plus a private writable layer | 3 |
| **runc + the OCI spec** | A standard JSON file that describes all of the above, and the tool that applies it | 4–5 |

Analogy: a container is a hotel room. Namespaces are the walls (you can't see the other
guests), cgroups are the metered electricity (you can't use everyone's power), and overlayfs
is the furnished room: the furniture is shared stock, but anything you change is yours.
**The building's plumbing is shared, though.** Every container still talks to the same host
kernel through its system calls (386 in the x86-64 table of Linux 7.4, see
[`14-linux-kernel.md`](14-linux-kernel.md)), and one kernel bug can let a guest out of its room.

That is why the stronger models exist. They put a second kernel in the way:

- **gVisor** (section 6) is a **kernel written in Go that runs in user space**. The
  application's system calls are trapped and handled by gVisor's "Sentry", which itself uses
  only a small, filtered set of host system calls.
- **Firecracker** (section 7) is a **tiny virtual machine monitor** built on KVM. Each
  workload gets its own guest Linux kernel, isolated by hardware virtualization.

```mermaid
flowchart TD
    subgraph fc["Firecracker"]
        direction TB
        a3["App"] -->|"syscalls"| g3["Guest Linux kernel"]
        g3 -->|"VM exits:<br/>MMIO, HLT ..."| v3["Firecracker VMM<br/>+ KVM"]
        v3 -->|"filtered host syscalls,<br/>27 for vCPU threads"| k3["Host Linux kernel"]
    end
    subgraph gv["gVisor (runsc)"]
        direction TB
        a2["App"] -->|"all syscalls trapped"| s2["Sentry: a kernel in Go<br/>(user space)"]
        s2 -->|"~70 base host syscalls<br/>in its seccomp filter"| k2["Host Linux kernel"]
    end
    subgraph plain["runc container"]
        direction TB
        a1["App"] -->|"host syscalls directly<br/>(seccomp filtered)"| k1["Host Linux kernel"]
    end
```

**This VM is itself the third kind.** `systemd-detect-virt` prints `kvm`, `lscpu` shows
`Hypervisor vendor: KVM`, and `/proc/1/cgroup` is `0::/init.scope`, so PID 1 is a real
systemd in its own VM, not a container. The kernel command line gives away *which* VMM:

```
reboot=k panic=1 pci=off i8042.noaux i8042.nokbd ... virtio_mmio.device=4K@0xc0001000:6
root=/dev/vda ... virtio_mmio.device=4K@0xc0004000:9 ip=169.254.0.21::...:eth0:off:tap0
```

`reboot=k panic=1 ... i8042.noaux` is the start of Firecracker's `DEFAULT_KERNEL_CMDLINE`
(`src/vmm/src/vmm_config/boot_source.rs:22`). `virtio_mmio.device=...` is what
`add_virtio_device_to_cmdline` appends for each device (`src/vmm/src/device_manager/mmio.rs:236`),
because Firecracker has no PCI bus by default (`/sys/bus/pci` does not exist here). There is an ACPI device named
`FCVMGID:00` bound to the `vmgenid` driver, and `dmesg` shows
`random: crng reseeded due to virtual machine fork`. That is Firecracker's VM Generation ID
telling the guest it was restored from a snapshot (my inference: the VM was paused and
resumed). Current Firecracker names that device `VMGENCTR` (`src/vmm/src/devices/acpi/vmgenid.rs:160`).
According to the changelog and PR #5760 (from the web, not code I ran), it used `FCVMGID` until
2026, so this VM's VMM is an older Firecracker release. Inside the VM, my shell runs in the cgroup
`/work.slice/workload.slice/run-<pid>.scope`, with `memory.max = 1610612736` (1.5 GiB)
on `workload.slice`.

## 1. Namespaces: what a process can see

Each task points to a `struct nsproxy` with one pointer per namespace type
(`include/linux/nsproxy.h:32`):

```c
struct nsproxy {
	refcount_t count;
	struct uts_namespace *uts_ns;
	struct ipc_namespace *ipc_ns;
	struct mnt_namespace *mnt_ns;
	struct pid_namespace *pid_ns_for_children;
	struct net 	     *net_ns;
	struct time_namespace *time_ns;
	struct time_namespace *time_ns_for_children;
	struct cgroup_namespace *cgroup_ns;
};
```

The user namespace is not in that struct. It lives in the task's credentials (`cred->user_ns`),
because it changes what the process is *allowed* to do, not just what it sees. Three system
calls manage namespaces: `clone(CLONE_NEW*)` creates a child in new ones, `unshare(CLONE_NEW*)`
moves the caller into new ones, and `setns(fd)` joins an existing one through a file such as
`/proc/<pid>/ns/net`. Two of them are "for children": `unshare(CLONE_NEWPID)` doesn't change
the caller's own PID, only the PID namespace of its *next* child. That is why `unshare --pid`
needs `--fork`, and why runc forks twice (section 4).

| Namespace | `clone`/`unshare` flag | Where it hangs | Isolates |
|---|---|---|---|
| UTS | `CLONE_NEWUTS` | `nsproxy->uts_ns` | hostname, domain name |
| IPC | `CLONE_NEWIPC` | `nsproxy->ipc_ns` | System V IPC, POSIX message queues |
| Mount | `CLONE_NEWNS` | `nsproxy->mnt_ns` | the mount table, so the root filesystem too |
| PID | `CLONE_NEWPID` | `nsproxy->pid_ns_for_children` | PID numbers (nested: a process has one PID per level) |
| Network | `CLONE_NEWNET` | `nsproxy->net_ns` | interfaces, routes, iptables, ports, `/proc/net` |
| Cgroup | `CLONE_NEWCGROUP` | `nsproxy->cgroup_ns` | which cgroup looks like the root in `/proc/self/cgroup` |
| Time | `CLONE_NEWTIME` | `nsproxy->time_ns` | offsets for `CLOCK_MONOTONIC` and `CLOCK_BOOTTIME` |
| User | `CLONE_NEWUSER` | `cred->user_ns` | uid/gid mapping and which capabilities count |

### Experiment: a PID namespace

```
$ echo "host: my pid $$, pid ns $(readlink /proc/self/ns/pid)"
host: my pid 46117, pid ns pid:[4026531836]
$ sudo unshare --pid --fork --mount-proc --uts sh -c 'hostname box1; ...; ps -ef'
inside: pid=1 ns=pid:[4026532204] host=box1
UID          PID    PPID  C STIME TTY          TIME CMD
root           1       0  0 18:01 ?        00:00:00 sh -c hostname box1; ...
root           5       1  0 18:01 ?        00:00:00 ps -ef
```

Inside, `ps` sees **3 entries in `/proc`** against 138 on the host, because `--mount-proc` mounted a
fresh `/proc` for the new PID namespace. The host's hostname stayed `e2b.local`. One process
has **two PIDs**. From the host, a `sleep` started the same way shows
`NSpid: 46243 1` in `/proc/<pid>/status`, and its `ns/` links differ from mine only in `mnt`
and `pid`.

A surprise: **`kill` from the host did nothing to it.** The `sleep` was PID 1 in its
namespace, and the kernel protects an init process from signals that it has no handler for.
The rule is in `sig_task_ignored` (`kernel/signal.c:94`):

```c
	if (unlikely(t->signal->flags & SIGNAL_UNKILLABLE) &&
	    handler == SIG_DFL && !(force && sig_kernel_only(sig)))
		return true;
```

`force` is set when the sender is in an ancestor namespace
(`force = !task_pid_nr_ns(current, task_active_pid_ns(t))`, `:1216`), but only
`SIGKILL`/`SIGSTOP` ("kernel only" signals) get through. The status showed
`SigCgt: 0000000000000000` (no handlers). After SIGTERM it was still `State: S (sleeping)`, and
`kill -KILL` removed it at once. This is why containers run a tiny init (`tini`,
`docker run --init`): a plain app as PID 1 ignores the SIGTERM sent by `docker stop`, and then
gets SIGKILLed after the timeout.

### Experiment: a network namespace with a veth pair

```
$ sudo ip netns add cx-ns1
$ sudo ip link add cx-veth0 type veth peer name cx-veth1
$ sudo ip link set cx-veth1 netns cx-ns1          # move one end inside
$ sudo ip addr add 10.211.0.1/24 dev cx-veth0 ...  # and 10.211.0.2 inside
$ sudo ip netns exec cx-ns1 ip -br addr
lo               UNKNOWN        127.0.0.1/8 ::1/128
cx-veth1@if5     UP             10.211.0.2/24 fe80::18cd:f3ff:fed2:2fb2/64
$ ping -c 3 -q 10.211.0.2
3 packets transmitted, 3 received, 0% packet loss, time 2051ms
rtt min/avg/max/mdev = 0.030/0.040/0.062/0.015 ms
$ sudo ip netns exec cx-ns1 ping -c 1 1.1.1.1
ping: connect: Network is unreachable
$ sudo ip netns del cx-ns1
```

The new namespace starts with nothing: only `lo` and the one interface I moved into it, and a
routing table with one line. A veth pair is a virtual cable. The ping across it took 40 µs on
average. The internet was unreachable because I added no default route and no NAT. Docker
adds those with a bridge (`docker0`) and iptables rules. Deleting the namespace destroyed
`cx-veth1`, and that took its peer `cx-veth0` with it. `ip -br link | grep cx` was empty
afterwards.

### Experiment: a user namespace, as an unprivileged user

My user is `uid=1000`. Without sudo:

```
$ unshare --user --map-root-user sh -c 'id; cat /proc/self/uid_map; grep CapEff /proc/self/status; ...'
uid=0(root) gid=0(root) groups=0(root),65534(nogroup)
         0       1000          1
CapEff:	000001ffffffffff
hostname: you must be root to change the host name
cat: /etc/shadow: Permission denied
$ ls -ln made-by-ns-root
-rw-r--r-- 1 1000 1000 0 Nov  3 18:02 made-by-ns-root
$ unshare --user --map-root-user --uts sh -c 'hostname inside-userns && hostname'
inside-userns
$ unshare --user --map-root-user --mount sh -c 'mount -t tmpfs none /mnt && grep " /mnt " /proc/self/mounts'
none /mnt tmpfs rw,relatime,uid=1000,gid=1000 0 0
```

`uid_map` says "uid 0 in here is uid 1000 out there, for 1 ID". The process has **all 41
capability bits** set, but they only count for objects *owned by its user namespace*. So it
can't change the host's hostname or read `/etc/shadow`. It *can* change the hostname of a UTS
namespace it created, and mount a tmpfs in its own mount namespace. A file it creates is owned
by 1000 on disk. This is the basis of rootless containers (Podman, `runc --rootless`).

## 2. cgroups v2: what a process can use

cgroup v2 is a single tree of directories under `/sys/fs/cgroup`. You create a group with
`mkdir`, move a process in by writing its PID to `cgroup.procs`, and set limits by writing to
files. A controller is available in a child only if the parent lists it in
`cgroup.subtree_control`. In this VM, `workload.slice` enables only `memory pids` for its
children, but `work.slice` enables `cpu io memory pids`. So I made my test groups directly under
`work.slice` (and removed them afterwards).

**Memory.** Every page a process faults in is *charged* to its memory cgroup. When a charge
would exceed `memory.max`, `try_charge_memcg` (`mm/memcontrol.c:2699`) records a `max` event
(`:2769`), tries to reclaim pages from that cgroup, retries up to `MAX_RECLAIM_RETRIES = 16`
(`mm/internal.h:697`), and finally calls the **cgroup OOM killer** (`mem_cgroup_oom`, `:2815`).
It picks a victim *inside that cgroup only*. The rest of the machine is not touched.

```mermaid
flowchart TD
    f["Page fault or allocation<br/>in a cgroup"] --> ch{"charge fits under<br/>memory.max?"}
    ch -- "yes" --> ok["page charged<br/>memory.current grows"]
    ch -- "no" --> ev["memory.events: max++"]
    ev --> rec["reclaim from this cgroup:<br/>page cache, swap if allowed"]
    rec --> again{"freed enough?"}
    again -- "yes" --> ok
    again -- "no, after retries" --> oom["memcg OOM killer<br/>CONSTRAINT_MEMCG"]
    oom --> kill["SIGKILL the biggest task<br/>in this cgroup<br/>memory.events: oom_kill++"]
```

### Experiment: an OOM kill at 64 MiB

```
$ sudo mkdir /sys/fs/cgroup/work.slice/cx-mem
$ echo 67108864 | sudo tee .../cx-mem/memory.max ; echo 0 | sudo tee .../cx-mem/memory.swap.max
$ sudo sh -c 'echo $$ > .../cx-mem/cgroup.procs; exec python3 -I eat.py .../cx-mem'
allocated    8 MiB  memory.current=  15.1 MiB
allocated   16 MiB  memory.current=  23.4 MiB
...
allocated   56 MiB  memory.current=  63.3 MiB
Killed                  (exit status 137 = 128 + SIGKILL)
$ cat .../cx-mem/memory.events
low 0  high 0  max 113  oom 1  oom_kill 1  oom_group_kill 0
$ cat .../cx-mem/memory.peak
67108864
$ sudo dmesg
oom-kill:constraint=CONSTRAINT_MEMCG,...,oom_memcg=/work.slice/cx-mem,task=python3,pid=49155,uid=0
Memory cgroup out of memory: Killed process 49155 (python3) total-vm:77496kB, anon-rss:65284kB, ...
```

`eat.py` allocates 8 MiB `bytearray`s (they are zero-filled, so the pages are really touched).
About 7 MiB was the Python interpreter itself. The process died on the chunk that would have
taken it past 64 MiB: `memory.peak` is exactly the limit. The kernel hit the limit
**113 times** (`max 113`) and reclaimed something each time, before reclaim stopped helping and
it killed. The VM had about 800 MB free when I started, so this was the cgroup's limit at
work, not a machine-wide memory shortage (`constraint=CONSTRAINT_MEMCG`).

**CPU.** `cpu.max` is "`$QUOTA $PERIOD`" in microseconds. CFS bandwidth control gives the group
a budget of `quota` per `period`: `__refill_cfs_bandwidth_runtime` adds `cfs_b->quota` every
period (`kernel/sched/fair.c:6794`). When the group has used its budget, `throttle_cfs_rq`
(`:7156`) takes it off the run queue until the next refill, and the period timer counts
`nr_throttled` (`:7463`). runc writes the same file from the OCI spec's `cpu.quota`/`cpu.period`
(`vendor/github.com/opencontainers/cgroups/fs2/cpu.go:66`).

### Experiment: cpu.max throttling

A busy loop (`while :; do :; done`) for 3 s in a cgroup, with 4 settings:

```
cpu.max=10000 100000  cpu=313 ms in 3075 ms wall  throttled_periods=31
cpu.max=20000 100000  cpu=610 ms in 3093 ms wall  throttled_periods=30
cpu.max=50000 100000  cpu=1501 ms in 3053 ms wall  throttled_periods=27
cpu.max=max 100000  cpu=1882 ms in 3075 ms wall  throttled_periods=0
```

```mermaid
xychart-beta
    title "Busy loop for 3 s: CPU share by cpu.max (1 vCPU)"
    x-axis ["10% quota", "20% quota", "50% quota", "no limit"]
    y-axis "CPU used (%)" 0 --> 100
    bar [10.2, 19.7, 49.2, 61.2]
    line [10, 20, 50, 100]
```

The bars are measured (CPU time / wall time) and the line is the quota. They agree within
0.8 percentage points. With no limit the loop got only 61%, because other workloads were using the
same single vCPU. The CPU scheduler's fair share (see [`14-linux-kernel.md`](14-linux-kernel.md)) and the cgroup
quota are two separate mechanisms. `nr_throttled` counted a throttle in almost every one of the
~31 periods of 100 ms.

## 3. overlayfs: a layered root filesystem

A container image is a stack of read-only layers. overlayfs merges them into one tree: the
**lower** dirs (read-only, shared by every container from that image), plus an **upper** dir
(writable, private to this container) and a **work** dir, a scratch area on the same filesystem
that makes copy-up atomic.

- **Lookup**: the upper dir is checked first, then each lower dir.
- **Writing** to a file that exists only in a lower dir triggers **copy-up**: the whole file
  is copied into upper, and then the write goes to the copy. `ovl_open_need_copy_up`
  (`fs/overlayfs/copy_up.c:1284`) decides this from the open flags, so a read-only open never
  copies. The copy first tries `vfs_clone_file_range` (`:282`), a free reflink on btrfs/XFS.
  Otherwise it falls back to `do_splice_direct` (`:347`), a real data copy. A regular file is
  copied into an unnamed `O_TMPFILE` when the upper filesystem supports it
  (`ovl_copy_up_tmpfile`, `:855`). Otherwise it is built in the work dir and renamed into place
  (`ovl_copy_up_workdir`, `:760`). Either way, other processes never see a half-copied file.
- **Deleting** a lower file creates a **whiteout** in upper: a character device with number
  0/0 (`vfs_whiteout`, `fs/overlayfs/overlayfs.h:402`) that hides the lower entry.

```mermaid
flowchart TD
    op["open() on the merged dir"] --> up{"name exists<br/>in upper?"}
    up -- "yes" --> wo{"is it a whiteout<br/>char dev 0/0?"}
    wo -- "yes" --> enoent["ENOENT: deleted"]
    wo -- "no" --> useup["use the upper file"]
    up -- "no" --> low{"in a lower layer?"}
    low -- "no" --> create["O_CREAT: create in upper"]
    low -- "yes" --> wr{"opened for write?"}
    wr -- "no" --> uselow["read the lower file directly<br/>(no copy)"]
    wr -- "yes" --> cu["copy-up: clone or copy whole file<br/>into workdir, then rename into upper"]
    cu --> useup
```

### Experiment: copy-up, whiteouts and the cost of the first write

```
$ sudo mount -t overlay overlay -o lowerdir=lower,upperdir=upper,workdir=work merged
$ stat -c '%n dev=%d ino=%i' merged/a.txt lower/a.txt
merged/a.txt dev=39 ino=2176333          (same inode number, different device)
lower/a.txt dev=65024 ino=2176333
$ echo "from merged" >> merged/a.txt ; rm merged/b.txt ; rm -r merged/dir ; echo new > merged/new.txt
$ ls -la upper
-rw-r--r-- 1 user user   23 Nov  3 18:03 a.txt      ← copied up, then appended
c--------- 3 root root 0, 0 Nov  3 18:03 b.txt      ← whiteout
c--------- 3 root root 0, 0 Nov  3 18:03 dir        ← whiteout for a whole directory
-rw-r--r-- 1 root root    4 Nov  3 18:03 new.txt
$ cat lower/a.txt
from lower                                         ← the image layer is untouched
```

To time copy-up, I used a Python script that opens a lower file for append and writes 1 byte,
twice, on a fresh mount (3 runs; the disk is ext4, which can't reflink):

| File in lower | Read-only open | First 1-byte write (copy-up) | Second 1-byte write |
|---|---|---|---|
| 4 KiB | 30–98 µs, no copy | 1.6–9.0 ms | 0.01 ms |
| 50 MiB | 12–13 µs, no copy | **156–181 ms** | 0.01 ms |

A 1-byte change to a 50 MiB file costs a 50 MiB copy (about 300 MiB/s here), once. This is why
databases in containers keep their data on a volume (a bind mount), not in the image's
overlay. After the copy, the file lives in upper and runs at normal disk speed.

## 4. runc: from config.json to a running process

runc is the reference implementation of the **OCI runtime spec**. It reads a bundle directory
(`config.json` plus a `rootfs/`) and turns it into the namespace, cgroup and mount calls from
sections 1–3. Docker, containerd, Podman and Kubernetes (through containerd or CRI-O) all
end in a call like `runc create` / `runc start`.

The hard part is that **Go can't do this directly**. `setns` into a mount or user namespace
needs a single-threaded process, and the Go runtime starts threads before `main`. So runc has
a C part, `nsexec()`, run as a cgo **constructor** before the Go runtime boots
(`libcontainer/nsenter/nsenter.go`):

```c
extern void nsexec();
void __attribute__((constructor)) init(void) {
	nsexec();
}
```

`runc run` re-executes itself as `runc init`. In `runc init`, `nsexec` goes through three
stages (`libcontainer/nsenter/nsexec.c:48`: `STAGE_PARENT 0`, `STAGE_CHILD 1`, `STAGE_INIT 2`),
and each stage renames itself with `prctl(PR_SET_NAME)` so you can see it in `ps`:

1. **`runc:[0:PARENT]`** (`:862`) clones stage 1 with `CLONE_PARENT` and, if there is a user
   namespace, writes its `uid_map`/`gid_map` from outside.
2. **`runc:[1:CHILD]`** (`:1023`) unshares the user namespace first (`:1055`), then
   "remaining namespaces" in one call (`:1107`). Then it forks again, because
   "setns(2) or unshare(2) don't change the PID namespace of the calling process" (`:1125`).
3. **`runc:[2:INIT]`** (`:1188`) is PID 1 in the new namespace. It returns to Go, and
   `linuxStandardInit.Init` (`libcontainer/standard_init_linux.go:51`) sets up mounts,
   `pivot_root`, hostname, capabilities and seccomp, then **blocks** on a FIFO until
   `runc start` (`:263`). At the end it calls `execve` on the user's program (`:311`).

Seccomp is installed "as close to execve as possible, so as few syscalls take place afterward"
(`:242`). The root switch uses a trick credited to LXC: `pivot_root(".", ".")`, then unmount the
old root that is now stacked on the same directory (`libcontainer/rootfs_linux.go:1152`):
"pivot_root(".", ".") is actually valid. What this results in is / being the new root but
/proc/self/cwd being the old root."

```mermaid
sequenceDiagram
    participant R as runc run (Go)
    participant P as runc:[0:PARENT]
    participant C as runc:[1:CHILD]
    participant I as runc:[2:INIT], PID 1
    R->>R: copy runc into a sealed memfd (CVE-2019-5736)
    R->>P: execve /proc/self/fd/N "runc init"
    Note over P: nsexec() runs before the Go runtime
    P->>C: clone(CLONE_PARENT)
    C->>C: unshare(NEWNS, NEWCGROUP, NEWUTS, NEWIPC, NEWPID, NEWNET)
    C->>I: clone(CLONE_PARENT), first process in the new PID ns
    R->>R: create cgroup, write cgroup.procs, set limits
    I->>I: mounts, pivot_root(".", "."), sethostname
    I->>I: drop capabilities, no_new_privs, seccomp
    I-->>R: wait on exec.fifo (state "created")
    R->>I: runc start opens the fifo
    I->>I: execve(user program)
```

### Experiment: strace of `runc run`

A busybox bundle (`runc spec` defaults, `args: ["true"]`), traced with
`strace -f -e trace=clone,clone3,unshare,setns,pivot_root,execve,mount,sethostname,prctl,seccomp`:

```
55495 execve("/proc/self/fd/6", ["runc", "init"], ...)
55495 prctl(PR_SET_NAME, "runc:[0:PARENT]")
55495 clone(child_stack=..., flags=CLONE_PARENT|SIGCHLD) = 55499
55499 prctl(PR_SET_NAME, "runc:[1:CHILD]")
55499 unshare(CLONE_NEWNS|CLONE_NEWCGROUP|CLONE_NEWUTS|CLONE_NEWIPC|CLONE_NEWPID|CLONE_NEWNET) = 0
55499 clone(child_stack=..., flags=CLONE_PARENT|SIGCHLD) = 55502
55502 prctl(PR_SET_NAME, "runc:[2:INIT]")
55502 mount("", "/", ..., MS_REC|MS_SLAVE, NULL) = 0
55502 mount("proc", "/proc/thread-self/fd/14", "proc", 0, NULL) = 0
...                                    (32 mount calls in total)
55502 pivot_root(".", ".")              = 0
55502 sethostname("runc", 4)            = 0
55502 prctl(PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0) = 0
55502 prctl(PR_CAPBSET_DROP, CAP_CHOWN) = 0      ... CAP_SYS_ADMIN ... CAP_BPF ...
55502 execve("/bin/true", ["true"], ...) = 0
```

What it shows:

- `execve("/proc/self/fd/6", ...)`: runc doesn't re-exec `/usr/bin/runc` but **a sealed
  in-memory copy of itself**. That defends against CVE-2019-5736, where a container process
  overwrote the host's runc binary through `/proc/<pid>/exe` (`libcontainer/exeseal/doc.go:2`).
- One `unshare` call creates all 6 namespaces of the default spec. The user namespace isn't
  in the list because `runc spec` doesn't ask for one.
- The mounts go to `/proc/thread-self/fd/N` instead of paths. runc opens each target safely
  first (resolving symlinks inside the rootfs) and then mounts onto the file descriptor, so a
  malicious image can't redirect a mount out of the rootfs with a symlink.
- The "masked paths" are bind mounts of `/dev/null` and read-only remounts of `/proc/sys`,
  `/proc/sysrq-trigger` and others. Inside the container `cat /proc/kcore` read 0 bytes.
- There is no `seccomp(SET_MODE_FILTER)` that succeeds: the default `runc spec` has
  `"seccomp": null`. Docker and Kubernetes add their own default profile.

Inside, the same busybox `sh` saw `pid=1`, hostname `runc`, only `lo` with `127.0.0.1`, cgroup
`0::/` (the cgroup namespace hides the path), and
`CapEff: 0000000020000420`, which is exactly the 3 capabilities in the spec's bounding set
(`CAP_AUDIT_WRITE`, `CAP_KILL`, `CAP_NET_BIND_SERVICE`).

**Where the cgroup goes.** With no `cgroupsPath` in the spec, runc uses its *own* cgroup's
parent plus the container ID (`vendor/github.com/opencontainers/cgroups/fs2/defaultpath.go:46-55`:
"A parent cgroup (with no tasks in it) is what we need"). I ran runc from
`workload.slice/run-*.scope`, so a detached container landed in
`0::/work.slice/workload.slice/cx-bg`, with `memory.max 33554432` and `pids.max 20` from the
spec's `resources`. The container's PID was `NSpid: 55008 1` and its parent on the host was PID 1
(runc had exited). `runc delete` removed the cgroup.

**Start-up cost**: `sudo runc run` of `/bin/true` took 39–166 ms wall (10 runs, median 60 ms),
and `sh -c echo` took 27–39 ms (5 runs). `sudo /bin/true` alone took 24–52 ms on this busy
machine, so a large part of every number is `sudo` and process start-up, not namespaces.

## 5. The OCI runtime spec: the contract between engine and runtime

The spec is a JSON schema (`config.json`) and a lifecycle. The Go types in
`vendor/github.com/opencontainers/runtime-spec/specs-go/config.go` show the top level:
`ociVersion`, `process`, `root`, `hostname`, `mounts`, `hooks`, `annotations` and one
platform section (`linux`, `windows`, `solaris`, `vm`, `zos`, `freebsd`). Under `linux` are
`namespaces`, `uidMappings`, `resources` (the cgroup limits), `seccomp`, `maskedPaths` and
`readonlyPaths`. The `runc spec` default lists 6 namespaces, 7 mounts and 10 masked paths, and
has `ociVersion` "1.3.0".

The lifecycle has four states (`specs-go/state.go`: `creating`, `created`, `running`,
`stopped`). **create** and **start** are split on purpose: between them the engine can
configure networking (a CNI plugin adds the veth pair to the new network namespace) before the
user's code runs.

```mermaid
stateDiagram-v2
    [*] --> creating: runc create
    creating --> created: namespaces, cgroup, mounts ready<br/>init blocked on exec.fifo
    created --> running: runc start<br/>(fifo opened, execve)
    running --> stopped: process exits<br/>or runc kill
    created --> stopped: runc kill
    stopped --> [*]: runc delete<br/>(cgroup + state dir removed)
```

### Experiment: watching the created state

```
$ runc create cx-life ; runc state cx-life
{"status":"created","pid":90593}
$ ps -o pid,comm,args -p 90593
  90593 runc:[2:INIT]   runc init
$ cat /proc/90593/wchan
wait_for_partner                    ← blocked opening the FIFO, waiting for a reader
$ ls -l runc-root/cx-life/
prw--w--w- 1 root root    0 Nov  3 18:14 exec.fifo
-rw------- 1 root root 3403 Nov  3 18:14 state.json
$ runc start cx-life ; runc state cx-life ; ps -o pid,comm -p 90593
{"status":"running","pid":90593}
  90593 sleep                        ← same PID, now the user's program
(2.5 s later)
{"status":"stopped","pid":0}
```

`wait_for_partner` is the kernel function that a FIFO open sleeps in until the other end is
opened. `runc start` just opens `exec.fifo` and reads the `"0"` that init writes
(`standard_init_linux.go:277`). The same PID then `execve`s into `sleep`.

**gVisor implements the same contract.** `runsc` reads the same bundle and accepts the same
`create`/`start`/`kill`/`delete` commands, which is why Kubernetes can switch to it with a
`RuntimeClass`. I ran every gVisor experiment below on the bundle from runc's experiments.

## 6. gVisor: a kernel in user space

A runc container is "one system call away from host compromise", in gVisor's own words
(`g3doc/architecture_guide/intro_to_gvisor.md`). gVisor's answer is to **implement Linux
again**, in Go, as a user-space program called the **Sentry**. The application never talks to
the host kernel. Every system call it makes is caught and handled by the Sentry, which keeps
its own processes, memory maps, file descriptors, signals, `/proc`, TCP/IP stack (netstack)
and virtual file systems. The Sentry itself runs under a strict seccomp filter.

The Sentry's syscall table for x86-64 (`pkg/sentry/syscalls/linux/linux64.go:30`) has **352
entries**. I counted them by kind:

| Kind | Count | Example |
|---|---|---|
| `Supported` / `SupportedPoint` | 182 + 46 = 228 | `0: read`, `57: fork`, `165: mount`, `308: setns` |
| `PartiallySupported(Point)` | 56 + 8 = 64 | `272: unshare`, "Time, cgroup namespaces not supported" |
| `CapError`, `Error`, `ErrorWithEvent` | 22 + 17 + 21 = 60 | `175: init_module` needs `CAP_SYS_MODULE`, and the Sentry never loads modules |

The Sentry's own host-syscall allowlist starts from **72 entries** in
`runsc/boot/filter/config/config_main.go:25` (`read`, `write`, `mmap`, `futex`, `ioctl`,
`epoll_pwait`, ...), many restricted by argument (`dup3` only with `O_CLOEXEC`). That base list
has **no `open`**. File access goes through a **gofer** process that donates file descriptors,
or, with `--directfs` (default `true`, `runsc/config/flags.go:169`), through extra rules such as
`openat` only with `O_NOFOLLOW` relative to a directory fd (`config_main.go:409`). The debug log
in my runs warned
`*** SECCOMP WARNING: host filesystem enabled: syscall filters less restrictive!`
(`config.go:113`).

**How are syscalls intercepted?** By a **platform**. Two can run here: `systrap` (the
default) and `ptrace`. The faster `kvm` platform needs `/dev/kvm`. In systrap, application
threads run inside "stub" processes under a seccomp filter whose action is `SECCOMP_RET_TRAP`.
Every syscall raises `SIGSYS`, a tiny stub signal handler saves the registers on a stack
**shared with the Sentry**, and the Sentry picks it up (`pkg/sentry/platform/systrap/README.md`).
On the Sentry side, each application thread is a goroutine (`Task`) looping in
`t.p.Switch(...)` (`pkg/sentry/kernel/task_run.go:273`). `Switch` "returns nil" when "the
Context invoked a system call" (`platform/platform.go:236`), and then `t.doSyscall()` →
`executeSyscall` (`kernel/task_syscall.go:84`) looks up the table.

```mermaid
sequenceDiagram
    participant A as App thread (in stub process)
    participant H as Host kernel
    participant S as Sentry (runsc-sandbox)
    participant G as Gofer / directfs
    A->>H: syscall instruction, e.g. getppid
    H->>H: seccomp filter: SECCOMP_RET_TRAP
    H->>A: deliver SIGSYS to the stub signal handler
    A->>S: registers saved on shared stack,<br/>wake the Sentry (futex)
    S->>S: Task.doSyscall → executeSyscall(table[110])
    opt needs a host resource (file, memory)
        S->>G: openat O_NOFOLLOW, or ask the gofer
        G-->>S: host fd
    end
    S->>A: write result into the shared frame, wake the stub
    A->>A: sigreturn, continue after the syscall
```

### Experiment: running a container in gVisor

Same busybox bundle, `sudo runsc --platform=systrap --network=none run cx-gv3`:

```
Linux runc 4.19.0-gvisor #1 SMP Sun Jan 10 15:06:54 PST 2016 x86_64 GNU/Linux
[   0.000000] Starting gVisor...
[   0.238647] Politicking the oom killer...
...
[   1.625838] Asking an AI agent to fix the bugs...
[   1.994051] Ready!
7:pids:/cx-gv3
6:memory:/cx-gv3
...
1:cpu:/cx-gv3
```

`uname` reports **4.19.0** (on a 6.1 host): that is the Sentry's version, and its `dmesg` is a
joke boot log. The Sentry also emulates a **cgroup v1** layout in `/proc/self/cgroup` while the
host is v2-only. Running `cat /proc/version` with `--strace` shows the Sentry handling each call
and how long it took *inside the Sentry*:

```
cat E getuid()
cat X getuid() = 0 (0x0) (3.973µs)
cat E open(0x7ec4a79c9f6e /proc/version, O_RDONLY|0x8000, 0o0)
cat X open(... /proc/version ...) = 3 (0x3) (183.155µs)
cat E sendfile(0x1 host:[2], 0x3 /proc/version, 0x0, 0x1000000)
cat X sendfile(...) = 64 (0x40) (240.599µs)
```

From the host, a detached `sleep 300` in gVisor looks nothing like a runc container:

```
  85287       1    4  9484 runsc-gofer ... gofer --bundle /tmp/containers-exp/rc ...
  85290       1   10 26424 runsc-sandbox ... boot --bundle=/tmp/containers-exp/rc ...
  85303   85290    1    24  \_ [gvisor_sentry]
  85307   85290    1    28  \_ [gvisor_sentry]
  85308   85307    1    28      \_ [gvisor_sentry]
  85294       1    1     4 .../gvisor-bin/runsc-fd-parking
```

(columns: PID, PPID, threads, RSS KiB.) There is **no `sleep` process on the host**. `runsc ps`
lists `sleep` as PID 1, but on the host it is one of the `[gvisor_sentry]` stub processes. Their
memory maps show busybox's code mapped from `memfd:runsc-memory`, memory owned by the Sentry.
The sandbox process has `Seccomp: 2` (filter mode) and its own user, mnt, pid, net, ipc and uts
namespaces, so gVisor uses namespaces too, as a second layer. The Sentry (26 MB RSS) and gofer
(9.5 MB) are the per-sandbox overhead. Two failures taught me something here. With the spec's
`memory.limit` of 32 MiB, `sh` failed with `Out of memory`. With `pids.limit: 20`, the Sentry
panicked: `creating stub process: resource temporarily unavailable`. **The Sentry runs inside
the container's own cgroup**, so its memory and threads count against the container's limits.
runsc also put the cgroup at the hierarchy root (`0::/cx-gbg`), not next to its caller as runc
does.

### Experiment: what a syscall costs

`sc.c` calls `getppid` 200,000 times and `open`+`close` 20,000 times, as a static binary:

| Where | `getppid` per call | `open` + `close` per pair |
|---|---|---|
| Host (3 runs) | 87, 91, 94 ns | 809–911 ns |
| runc container (3 runs) | 85, 89, 89 ns | 751–825 ns |
| gVisor, systrap (4 runs) | **35.9, 38.2, 43.2, 53.1 µs** | 81–114 µs |
| gVisor, ptrace (1 run) | 50.5 µs | 102 µs |

**A runc container costs nothing per syscall**: it *is* a host process, and namespaces are just
different pointers. gVisor cost **about 400–600×** more per trivial syscall *on this machine*.
That is far worse than gVisor's usual numbers, and I found the reason in the source:
`systrap.go:315`:

```go
		// Don't use sentry and stub fast paths if here is just one cpu,
		// or if the fast path has been explicitly disabled.
		neverEnableFastPath = opts.DisableFastPath || min(runtime.NumCPU(), gomaxprocs.Base()) == 1
```

With 2+ CPUs, stub threads and the Sentry **spin** waiting for each other, so a syscall round
trip needs no sleep. With 1 vCPU (and other workloads competing for it), every syscall is a
signal, a futex wake, and at least two context switches between the stub and the Sentry. The
strace above showed `getuid` costing only ~4 µs *inside* the Sentry, so most of the ~40 µs is
the switching (my inference from those two numbers). The ptrace platform was no better. This is
the real price of gVisor: **syscall-heavy workloads pay the most**. Compute-bound code runs
natively in the stub between syscalls.

Start-up: `runsc run` of `sh -c echo` took 49–108 ms (5 runs), against 27–39 ms for runc on the
same bundle.

## 7. Firecracker: a minimal VMM on KVM

*(Source and docs only: no `/dev/kvm` in this VM. But the VM itself appears to be a
Firecracker guest, see "What it is".)*

KVM turns the Linux kernel into a hypervisor: a user-space program opens `/dev/kvm`, creates
a VM, gives it memory, creates vCPUs, and calls `ioctl(KVM_RUN)`. The CPU then runs guest code
at full speed in hardware guest mode until something needs the host: an access to an emulated
device's memory-mapped registers, a `HLT`, a shutdown. Then `KVM_RUN` returns with an **exit
reason**. QEMU is the classic program around that loop, with hundreds of emulated devices.
Firecracker (written in Rust by AWS for Lambda and Fargate) is the opposite: as little device
model as possible.

From `docs/design.md`: "Each Firecracker process encapsulates one and only one microVM. The
process runs the following threads: API, VMM and vCPU(s)." The guest sees only virtio
**net**, **block** and **vsock** devices (plus balloon, entropy, pmem in
`src/vmm/src/devices/virtio/`), a serial port, and a partial i8042 keyboard controller whose only
job is to let the guest request a reset. All devices are **virtio over MMIO**, with no PCI by
default, which is what this VM's `pci=off` and `virtio_mmio.device=` arguments are.

The vCPU loop is short. `run_emulation` (`src/vmm/src/vstate/vcpu.rs:407`) calls
`self.kvm_vcpu.fd.run()` and hands the exit to `handle_kvm_exit`. An MMIO read or write goes to
the device bus (`:436`, `:447`):

```rust
            VcpuExit::MmioRead(addr, data) => {
                data.fill(0);
                if let Some(mmio_bus) = &peripherals.mmio_bus {
                    ...
                    if let Err(err) = mmio_bus.read(addr, data) {
```

The heavy I/O (copying packets to the host TAP device, block requests to a backing file) runs
on the VMM thread's epoll loop. That is also where rate limiting (two token buckets: ops/s and
bytes/s) is applied.

```mermaid
flowchart TD
    jail["jailer: cgroup, namespaces, chroot,<br/>mknod /dev/kvm, drop uid"] -->|"exec"| api
    api["API thread<br/>HTTP on a Unix socket:<br/>configure, InstanceStart, snapshot"] -.->|"commands"| vmm
    vcpu["vCPU thread<br/>ioctl(KVM_RUN)"] -->|"enter guest mode"| guest["Guest Linux kernel + app<br/>(runs on the real CPU)"]
    guest -->|"VM exit, e.g. MMIO write<br/>to a virtio queue register"| vcpu
    vcpu -->|"ioeventfd"| vmm["VMM thread<br/>epoll loop: virtio net, block, vsock,<br/>rate limiters, MMDS"]
    vmm -->|"read / write"| tap["Host TAP device"]
    vmm -->|"pread / pwrite"| file["Host file<br/>(block device image)"]
```

All three threads (API, VMM, vCPU) live in one `firecracker` process, which is one microVM.

**Defense in depth.** The design doc treats the guest as hostile from its first instruction:
"all vCPU threads are considered to be running malicious code as soon as they have been
started". KVM is the first wall. The second is the host process itself:

- **Per-thread seccomp filters**, loaded "on a per-thread basis, before executing any guest
  code". In `resources/seccomp/x86_64-unknown-linux-musl.json` I counted **55** distinct
  syscalls for the VMM thread, **32** for the API thread and **27** for vCPU threads. The vCPU
  list's `ioctl` rules allow specific request numbers only (`KVM_RUN` = 44672, `KVM_GET_REGS`,
  `KVM_IRQFD`, ...), and its default action is `trap`.
- **The jailer** (`src/jailer/src/env.rs:646`, `run`) sets up everything that needs root and
  then gives it up: it joins a network namespace, sets resource limits and the cgroup (before
  chroot, "because we can't do it anymore after chrooting"), does a `pivot_root` + `chroot`
  into a private directory (`chroot.rs`), creates only `/dev/kvm` (10, 232), `/dev/net/tun`
  (10, 200) and `/dev/urandom` there with `mknod`, optionally enters a new PID namespace, and
  `exec`s Firecracker as an unprivileged uid/gid (`exec_command`, `:553`).

So Firecracker uses **every** mechanism from sections 1–2 too. It just puts a hardware
boundary in front of them.

The published targets (`SPECIFICATION.md`, from Firecracker's CI on bare-metal hosts, not
measured here): VMM start-up within "8 CPU ms", VMM memory overhead "`<= 5 MiB`", and "`<= 125 ms`
to go from receiving the Firecracker InstanceStart API call to the start of the Linux guest
user-space `/sbin/init`". `docs/design.md` claims "5 microVMs per host core per second". Snapshots
make this faster still: a paused VM's memory and device state can be saved and restored, and on
restore Firecracker changes the **VMGenID** so the guest reseeds its random number generator.
Restored clones must not share random state. This VM's `dmesg` line
`crng reseeded due to virtual machine fork` is that mechanism at work.

### Comparing the three

| | runc | gVisor (runsc) | Firecracker |
|---|---|---|---|
| Boundary | Namespaces + cgroups + seccomp, **shared host kernel** | User-space kernel (Sentry) + seccomp + namespaces | Hardware VM (KVM) + jailer + seccomp |
| Kernel the app talks to | Host 6.1 | Sentry, says "4.19.0" | Its own guest kernel |
| Per-syscall cost (measured, 1 vCPU) | ~89 ns, same as the host | ~36–53 µs (no fast path on 1 CPU) | not measured (no KVM); guest syscalls don't exit to the host |
| Start, `sh -c echo` (measured) | 27–39 ms | 49–108 ms | spec: ≤125 ms to guest `/sbin/init` |
| Needs | Linux | Linux, KVM optional | `/dev/kvm` |
| Host-side overhead | none beyond the process | Sentry 26 MB + gofer 9.5 MB RSS (measured) | spec: ≤5 MiB VMM + guest RAM |

## Things that make containers and sandboxes special

- **A container is a process plus a set of pointers.** `nsproxy` and `cred->user_ns` decide what
  it sees, and a cgroup decides what it may use. The kernel has no "container" object, which is
  why runc's syscalls cost exactly the host's (89 ns against 87–94 ns for `getppid`).
- **Small details decide whether it works.** PID 1 ignores SIGTERM without a handler (so use an
  init). `unshare(CLONE_NEWPID)` affects only children (so runc forks twice). Go can't `setns`
  safely (so runc's namespace code is C that runs before `main`).
- **Limits are enforced locally and exactly.** The memcg OOM killer killed one process at
  exactly 64 MiB (`memory.peak 67108864`) after 113 reclaim attempts. CPU quotas matched within
  0.8 points.
- **Copy-on-write is per file, not per block.** A 1-byte write to a 50 MiB image file cost
  156–181 ms once. Big mutable data belongs on a volume.
- **Stronger isolation means a second kernel.** gVisor rewrites Linux in Go (228 syscalls fully,
  64 partly), and its trap path is expensive when it can't spin (1 CPU here). Firecracker keeps
  Linux but puts it behind KVM and a device model small enough to audit: 27 syscalls for a
  vCPU thread.
- **The layers stack.** gVisor runs inside namespaces and seccomp, Firecracker runs inside the
  jailer's namespaces and cgroups, and this VM is a Firecracker guest whose processes run in
  cgroup v2 slices.

## Where to start reading

1. runc: `libcontainer/nsenter/nsexec.c` (the three stages from `:725`, and the long comment at
   `:800` on why the order of unshare and clone matters), `libcontainer/standard_init_linux.go`
   (`Init`, `:51`), `libcontainer/rootfs_linux.go` (`pivotRoot`, `:1152`),
   `libcontainer/exeseal/`, and `vendor/github.com/opencontainers/cgroups/fs2/` for how spec
   resources become cgroup files.
2. The spec itself: `vendor/github.com/opencontainers/runtime-spec/specs-go/config.go` and
   `state.go`. `runc spec` prints a complete default `config.json`.
3. Kernel: `include/linux/nsproxy.h`, `kernel/signal.c` (`sig_task_ignored`, `:84`),
   `fs/overlayfs/copy_up.c`, `mm/memcontrol.c` (`try_charge_memcg`, `:2699`),
   `kernel/sched/fair.c` (CFS bandwidth, `:6794`), and `Documentation/admin-guide/cgroup-v2.rst`.
4. gVisor: `g3doc/architecture_guide/intro_to_gvisor.md`, then
   `pkg/sentry/syscalls/linux/linux64.go` (the table), `pkg/sentry/kernel/task_run.go` and
   `task_syscall.go`, `pkg/sentry/platform/systrap/README.md`, and
   `runsc/boot/filter/config/config_main.go` (the Sentry's own seccomp allowlist).
5. Firecracker: `docs/design.md`, `SPECIFICATION.md`, `docs/jailer.md`, `docs/seccomp.md`, then
   `src/vmm/src/vstate/vcpu.rs` (`run_emulation`, `:407`), `src/vmm/src/devices/virtio/`, and
   `src/jailer/src/env.rs` (`run`, `:646`).
6. Try it:
   - `sudo unshare --pid --fork --mount-proc sh`, then `ps`. From outside, `grep NSpid /proc/<pid>/status`.
   - `unshare --user --map-root-user sh` as a normal user, then `cat /proc/self/uid_map`.
   - `sudo ip netns add t; sudo ip link add a type veth peer name b; sudo ip link set b netns t`.
     Remove it with `sudo ip netns del t`.
   - `mkdir /sys/fs/cgroup/<parent>/t`, write `memory.max` or `cpu.max`, move a shell in with
     `echo $$ > cgroup.procs`, then watch `memory.events` and `cpu.stat`. Move it out and
     `rmdir` the group when done.
   - `mount -t overlay overlay -o lowerdir=L,upperdir=U,workdir=W M`, write to a file in `M`,
     and look in `U`.
   - `mkdir -p b/rootfs/bin && cp $(which busybox) b/rootfs/bin/ && cd b && runc spec && sudo runc run x`.
   - The same bundle with `sudo runsc --platform=systrap --network=none run y`. Add
     `--strace --debug-log=/tmp/gv/` to see the Sentry handle each syscall.

---

[← 14. Linux kernel](14-linux-kernel.md) · [Index](README.md) · [16. Raft and etcd →](16-raft-etcd.md)
