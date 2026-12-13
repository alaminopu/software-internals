# QEMU and KVM: how virtual machines work

Source read: `qemu/qemu` (GitLab `qemu-project/qemu`) at `99e6fa0` (2026-11-03, `VERSION` =
**11.1.50**, blobless sparse clone: `tcg/`, `accel/tcg`, `accel/kvm`, `target/i386/tcg`,
`hw/virtio`, `system/`, `include/exec`, `migration/`). Linux at `6628e7d` (2026-11-01,
**7.4.0-rc1**, sparse paths `virt/kvm`, `arch/x86/kvm`, `include/uapi/linux/kvm.h`,
`Documentation/virt/kvm`).
Experiments: Debian 12 packages **QEMU 7.2.22** (`qemu-system-x86`, `qemu-user`; 43 MB and
99 MB installed), gcc 12.2, a Debian **6.1.0-54-cloud-amd64** kernel taken from its `.deb`
(26.6 MB download, not installed) with a busybox initramfs, a 29-instruction bare-metal
multiboot program, and a statically linked C loop. **There is no `/dev/kvm` in this VM**, so
every guest here ran under QEMU's software CPU, TCG. The KVM program in section 2 compiles but
can't run. Version gap: the source is QEMU 11.1, the binary is 7.2. The `-d` log formats and
the `info jit` monitor command are the same in both. One difference: the x86-64 TCG backend
directory was renamed from `tcg/i386` (7.2) to `tcg/x86_64` (source). The VM has 1 vCPU shared
with other jobs. Timings are interleaved runs, and I give the range.

## What it is

A **virtual machine** is a program that pretends to be a whole computer: CPU, RAM, disk,
network card, timer, interrupt controller. You can boot an unmodified operating system on it.
Two jobs have to be done:

1. **Run the guest's instructions.** Either let the real CPU run them directly, with hardware
   that stops the guest whenever it touches something it must not (**KVM**, using Intel VT-x
   or AMD-V), or translate them in software into host instructions (**TCG**, QEMU's "Tiny
   Code Generator"). TCG also works when guest and host are different architectures.
2. **Pretend to be the devices.** The guest kernel writes to a "disk controller" register. Some
   program must notice that, read the request out of guest memory, do the I/O, and raise an
   interrupt. That program is the **device model**, or **VMM** (virtual machine monitor).
   QEMU is the classic one, with hundreds of devices. Firecracker (the VMM under this VM,
   see [15-containers.md](15-containers.md)) is a minimal one with about five devices.

So "QEMU/KVM" splits the work. **KVM** is a Linux kernel module: it owns the CPU and memory
virtualization. **QEMU** is a normal user process: it owns everything else and runs one
thread per virtual CPU. Each of those threads sits in a loop around `ioctl(KVM_RUN)`.

Analogy: the guest is an actor on a stage set. Most of the time the actor just acts, and the
real CPU runs at full speed. When the actor opens a prop door, the stage crew behind it (KVM
for simple things, QEMU for everything else) has to make something appear, then hands control
back. **The cost of a VM is the number of times the actor has to stop.**

```mermaid
flowchart TD
    guest["Guest OS + apps<br/>(unmodified Linux, Windows ...)"]
    subgraph hostproc["QEMU process (user space)"]
        vcpu["vCPU threads<br/>loop: ioctl(KVM_RUN)"]
        dev["Device models<br/>virtio-blk, virtio-net, PCI bus, UART, RTC"]
        tcg["TCG: software CPU<br/>used when there is no KVM"]
        mig["Migration, snapshots, monitor (HMP/QMP)"]
    end
    subgraph kern["Host Linux kernel"]
        kvm["KVM module<br/>virt/kvm + arch/x86/kvm"]
        mmu["KVM MMU: EPT/NPT tables<br/>or shadow page tables"]
    end
    hw["CPU with VT-x / AMD-V + EPT"]
    guest -- "runs directly in VMX non-root mode" --> hw
    hw -- "VM exit: I/O, MMIO, HLT, EPT fault ..." --> kvm
    kvm -- "exits it can't finish, returned by KVM_RUN" --> vcpu
    vcpu --> dev
    kvm --> mmu
    guest -. "without KVM, TCG translates the guest code" .-> tcg
```

### This VM can't run KVM, and it is itself a KVM guest

```
$ ls -l /dev/kvm
ls: cannot access '/dev/kvm': No such file or directory
$ grep -c -w -E 'vmx|svm' /proc/cpuinfo        -> 0   (no nested virtualization offered)
$ grep -o -w -E 'hypervisor|constant_tsc|nonstop_tsc|tsc_known_freq' /proc/cpuinfo
constant_tsc hypervisor nonstop_tsc tsc_known_freq
$ cat /sys/devices/system/clocksource/clocksource0/current_clocksource
kvm-clock
$ zcat /proc/config.gz | grep '^CONFIG_KVM'
CONFIG_KVM_GUEST=y                              (guest support only, no host-side KVM)
$ qemu-system-x86_64 -accel kvm ...
Could not access KVM kernel module: No such file or directory
qemu-system-x86_64: -accel kvm: failed to initialize kvm: No such file or directory
```

There are three independent reasons. The hypervisor does not pass VMX to this guest (no `vmx`
flag), the kernel has no KVM host module, and `/proc/misc` has no `kvm` entry (minor 232).
Everything else says "I am a guest". The `hypervisor` CPUID bit is set, the clock is
`kvm-clock` (a paravirtual clock the host shares with the guest), and the disks and NIC are
virtio devices whose parent is `LNRO0005:0x`, the ACPI name for **virtio-mmio**:

```
virtio0 virtio_balloon parent=LNRO0005:00     virtio2 virtio_net parent=LNRO0005:02
virtio1 virtio_blk     parent=LNRO0005:01     virtio3 virtio_rng parent=LNRO0005:03
```

There is no PCI bus, which is Firecracker's style. [15-containers.md](15-containers.md)
identifies the VMM from the kernel command line, and [34-cpu.md](34-cpu.md) shows the CPUID
leaf `0x40000000` = `"KVMKVMKVM"` and a CPU model that the host made up.

## 1. Trap-and-emulate, and why x86 needed new hardware

**The classic idea.** Run the guest kernel deprivileged (in user mode). Ordinary instructions
(add, load, branch) run natively. Privileged ones (load the page-table base, disable
interrupts, talk to I/O ports) **trap** to the real kernel, which **emulates** them against the
guest's virtual state and resumes the guest. Popek and Goldberg (1974, from the paper and
textbooks, not from code) made this formal. An architecture can be virtualized this way if
every **sensitive** instruction (one that reads or changes machine state the VMM must control)
is also **privileged** (one that traps when run in user mode).

**Why x86 failed that test.** Classic 32-bit x86 has about 17 instructions that are sensitive
but don't trap. This is the count from Robin and Irvine's 2000 paper. I didn't verify it
myself. Examples:

- `POPF` in user mode silently ignores the interrupt-enable flag instead of trapping, so a
  deprivileged guest kernel that "disables interrupts" just doesn't, and nobody notices.
- `SGDT`, `SIDT`, `SLDT`, `SMSW` read privileged registers from user mode without trapping. The
  guest sees the host's tables.
- `PUSH CS` shows the current privilege level, so the guest kernel can see that it isn't
  running in ring 0.

Before hardware help, people worked around this in software (history, not from code here).
**VMware** (1999) used binary translation: it rewrote guest kernel code on the fly, much like
TCG in section 5. **Xen** (2003) used **paravirtualization**: the guest kernel was modified to
make hypercalls instead.

**VT-x (Intel, 2005) and AMD-V (2006)** fixed it by adding a new axis, orthogonal to rings 0–3:

- **VMX root operation** is where the hypervisor (Linux + KVM) runs. **VMX non-root operation**
  is where the guest runs. The guest gets real rings 0–3, so its kernel really is in ring 0 and
  `POPF` really works.
- A **VMCS** (virtual machine control structure, one per vCPU, in memory) holds the
  guest-state area (registers, CR3, segment state), the host-state area (where to return to),
  and **execution controls**: which events cause a **VM exit**. Examples are "exit on HLT",
  "exit on these I/O ports" (a bitmap), "exit on these MSRs" (a bitmap), and "use EPT".
- **VM entry** (`VMLAUNCH` the first time, `VMRESUME` after that) loads guest state from the
  VMCS. **VM exit** saves guest state, loads host state, and records an exit reason plus an
  "exit qualification" with the details.

```mermaid
flowchart TD
    user["VMX root, ring 3: QEMU<br/>calls ioctl(KVM_RUN)"] --> root["VMX root, ring 0: KVM<br/>(VMXON was done when KVM loaded)"]
    root -- "VMLAUNCH / VMRESUME:<br/>load guest state from the VMCS" --> guest["VMX non-root: the guest<br/>ordinary instructions, guest page faults<br/>and guest syscalls run with no exit"]
    guest -- "VM exit: save guest state,<br/>record exit reason + qualification" --> handle{"Can KVM finish it<br/>in the kernel?"}
    handle -- "yes: CPUID, EPT fault, MSR,<br/>HLT, ioeventfd write" --> root
    handle -- "no: port I/O or MMIO<br/>for a QEMU device" --> user
```

**In the Linux source.** The entry itself is a few lines of assembly,
`arch/x86/kvm/vmx/vmenter.S:105-110`:

```
.Lvmresume:
	vmresume
	jmp .Lvmfail
.Lvmlaunch:
	vmlaunch
```

After an exit, the reason indexes a table of handlers (`vmx.c:6311`,
`kvm_vmx_exit_handlers[]`):

```c
	[EXIT_REASON_IO_INSTRUCTION]          = handle_io,
	[EXIT_REASON_CPUID]                   = kvm_emulate_cpuid,
	[EXIT_REASON_HLT]                     = kvm_emulate_halt,
	[EXIT_REASON_EPT_VIOLATION]	      = handle_ept_violation,
	[EXIT_REASON_EPT_MISCONFIG]           = handle_ept_misconfig,
```

`handle_io` (`vmx.c:5596`) decodes the exit qualification: `port = exit_qualification >> 16;
size = (exit_qualification & 7) + 1; in = (exit_qualification & 8) != 0;` and counts
`++vcpu->stat.io_exits`. **CPUID always exits** on VT-x, which is why the hypervisor can show
the guest a made-up CPU ([34-cpu.md](34-cpu.md) section 7: an Ice Lake model on a newer host).
`kvm_emulate_cpuid` (`cpuid.c:2166`) answers from a table that QEMU or Firecracker filled in.
**RDTSC does not exit**: `vmx.c:4659` clears `CPU_BASED_RDTSC_EXITING`, and the VMCS
`TSC_OFFSET` and `TSC_MULTIPLIER` fields (`vmx.c:2066-2071`) let the hardware adjust the value
the guest reads. That is why the TSC benchmarks in [34-cpu.md](34-cpu.md) cost the same in a
VM, and why this guest can trust `tsc_known_freq`.

## 2. The KVM API: file descriptors and one ioctl loop

KVM is used through three kinds of file descriptor:

| fd | made by | owns | important ioctls |
|---|---|---|---|
| system | `open("/dev/kvm")` | nothing | `KVM_GET_API_VERSION` (always 12, `kvm.h:22`), `KVM_CREATE_VM`, `KVM_GET_VCPU_MMAP_SIZE` |
| VM | `KVM_CREATE_VM` (`_IO(KVMIO, 0x01)`, `kvm.h:716`) | guest memory map, interrupt controller, irqfds/ioeventfds | `KVM_SET_USER_MEMORY_REGION`, `KVM_CREATE_VCPU`, `KVM_IRQFD`, `KVM_IOEVENTFD`, `KVM_GET_DIRTY_LOG` |
| vCPU | `KVM_CREATE_VCPU` | registers, one `struct kvm_run` page shared with user space | `KVM_RUN` (`_IO(KVMIO, 0x80)`, `kvm.h:1361`), `KVM_GET/SET_REGS`, `KVM_GET/SET_SREGS` |

`kvm_dev_ioctl_create_vm` (`kvm_main.c:5595`) shows that a VM is an anonymous inode file:
`anon_inode_getfile(__stringify(KVM_DEV_NAME) "-vm", &kvm_vm_fops, kvm, O_RDWR)`. Closing the
fd destroys the VM.

**Guest RAM is ordinary host memory.** The VMM `mmap`s anonymous memory and registers a
**memory slot**: "guest-physical `[gpa, gpa+size)` is backed by host-virtual `[hva, ...)`"
(`struct kvm_userspace_memory_region`, `kvm.h:30`). Because it is ordinary process memory, the
host can swap it, deduplicate it, use transparent huge pages, or back it with a file.
`Documentation/virt/kvm/x86/mmu.rst` says so directly: "Guest memory (gpa) is part of the user
address space of the process that is using kvm." A guest-physical address that is in **no**
slot is a hole. An access there becomes an **MMIO exit** to user space, and that is how
memory-mapped device registers are emulated.

**The run loop.** `KVM_RUN` (`kvm_main.c:4546`) calls `kvm_arch_vcpu_ioctl_run`. That goes to
`vcpu_run` (`x86.c:8709`) and then `vcpu_enter_guest` (`x86.c:8125`), which calls
`kvm_x86_call(vcpu_run)` (`:8444`, the VMX version is `vmx_vcpu_run`, `vmx.c:7359`). It loops
**inside the kernel** for as long as exits can be handled there. It returns to user space
only for exits like these (`kvm.h:154-158`):

```c
#define KVM_EXIT_IO               2
#define KVM_EXIT_HLT              5
#define KVM_EXIT_MMIO             6
```

(`KVM_EXIT_HLT` only reaches user space if the VMM leaves the interrupt controller to user
space. Normally `kvm_emulate_halt`, `x86.c:8786`, puts the vCPU thread to sleep in the kernel
until an interrupt arrives.)

QEMU's side is `kvm_cpu_exec` (`accel/kvm/kvm-all.c:3453`):

```c
        run_ret = kvm_vcpu_ioctl(cpu, KVM_RUN, 0);
        ...
        switch (run->exit_reason) {
        case KVM_EXIT_IO:
            /* Called outside BQL */
            kvm_handle_io(run->io.port, attrs,
                          (uint8_t *)run + run->io.data_offset, ...
        case KVM_EXIT_MMIO:
            /* Called outside BQL */
            address_space_rw(&address_space_memory,
                             run->mmio.phys_addr, attrs,
                             run->mmio.data, run->mmio.len, run->mmio.is_write);
```

`address_space_rw` finds the `MemoryRegion` that covers the address and calls that device's
read or write callback (`memory_region_dispatch_write`, `system/memory.c:1458`). For a write,
QEMU then just calls `KVM_RUN` again. For a read, it puts the value in `run->mmio.data`, and
KVM finishes the guest's load instruction on the next entry.

```mermaid
sequenceDiagram
    participant Q as QEMU vCPU thread
    participant K as KVM (host kernel)
    participant C as CPU in guest mode
    participant D as QEMU device model
    Q->>K: ioctl(vcpu_fd, KVM_RUN)
    K->>C: VMRESUME (load guest state from VMCS)
    C->>C: guest runs natively for a while
    C->>K: VM exit: CPUID
    K->>K: kvm_emulate_cpuid, no trip to user space
    K->>C: VMRESUME
    C->>K: VM exit: EPT violation (first touch of a RAM page)
    K->>K: map page in EPT, resume
    K->>C: VMRESUME
    C->>K: VM exit: OUT to port 0x3f8 (UART)
    K-->>Q: KVM_RUN returns, exit_reason = KVM_EXIT_IO
    Q->>D: kvm_handle_io: serial device write callback
    D-->>Q: byte written to the chardev
    Q->>K: ioctl(KVM_RUN) again
```

### Experiment: the smallest VMM, which fails here at `open`

This is the whole thing: 89 lines with comments. One vCPU in 16-bit real mode runs 13 bytes of
guest code that write `Hi\n` to port `0x3f8` and halt.

```c
// tinyvmm.c: the smallest useful VMM on the KVM API.
// One vCPU in 16-bit real mode runs 13 bytes of guest code that write "Hi\n"
// to I/O port 0x3f8 and then HLT. Every OUT and the HLT is a VM exit that
// comes back to this loop as a return from ioctl(KVM_RUN).
#include <err.h>
#include <fcntl.h>
#include <linux/kvm.h>
#include <stdint.h>
#include <stdio.h>
#include <string.h>
#include <sys/ioctl.h>
#include <sys/mman.h>

int main(void) {
    // Guest code, loaded at guest-physical 0x1000:
    //   mov dx, 0x3f8 ; mov al, 'H' ; out dx, al ; mov al, 'i' ; out dx, al
    //   mov al, 10 ; out dx, al ; hlt
    const uint8_t code[] = {0xba, 0xf8, 0x03, 0xb0, 'H', 0xee, 0xb0, 'i', 0xee,
                            0xb0, '\n', 0xee, 0xf4};

    // 1. The system fd: one per process, used for global queries and KVM_CREATE_VM.
    int kvm = open("/dev/kvm", O_RDWR | O_CLOEXEC);
    if (kvm < 0) err(1, "open /dev/kvm");
    if (ioctl(kvm, KVM_GET_API_VERSION, 0) != KVM_API_VERSION)  // always 12
        errx(1, "unexpected KVM API version");

    // 2. The VM fd: owns guest memory and devices (an anonymous inode, "kvm-vm").
    int vm = ioctl(kvm, KVM_CREATE_VM, 0);
    if (vm < 0) err(1, "KVM_CREATE_VM");

    // 3. Guest RAM is ordinary host memory from mmap. A memory slot tells KVM
    //    "guest-physical [0, 0x4000) is backed by this host-virtual range".
    //    KVM builds the EPT/NPT entries lazily, on the first EPT violation per page.
    size_t mem_size = 0x4000;
    uint8_t *mem = mmap(NULL, mem_size, PROT_READ | PROT_WRITE,
                        MAP_SHARED | MAP_ANONYMOUS, -1, 0);
    if (mem == MAP_FAILED) err(1, "mmap guest memory");
    memcpy(mem + 0x1000, code, sizeof(code));
    struct kvm_userspace_memory_region region = {
        .slot = 0,
        .guest_phys_addr = 0,
        .memory_size = mem_size,
        .userspace_addr = (uint64_t)mem,
    };
    if (ioctl(vm, KVM_SET_USER_MEMORY_REGION, &region) < 0)
        err(1, "KVM_SET_USER_MEMORY_REGION");

    // 4. A vCPU fd. Its struct kvm_run is shared memory between KVM and us:
    //    KVM writes the exit reason and exit data there.
    int vcpu = ioctl(vm, KVM_CREATE_VCPU, 0);
    if (vcpu < 0) err(1, "KVM_CREATE_VCPU");
    int run_size = ioctl(kvm, KVM_GET_VCPU_MMAP_SIZE, 0);
    struct kvm_run *run = mmap(NULL, run_size, PROT_READ | PROT_WRITE,
                               MAP_SHARED, vcpu, 0);
    if (run == MAP_FAILED) err(1, "mmap kvm_run");

    // 5. Initial CPU state: real mode, CS base 0, IP = 0x1000.
    struct kvm_sregs sregs;
    ioctl(vcpu, KVM_GET_SREGS, &sregs);
    sregs.cs.base = 0;
    sregs.cs.selector = 0;
    ioctl(vcpu, KVM_SET_SREGS, &sregs);
    struct kvm_regs regs = {.rip = 0x1000, .rflags = 0x2};  // bit 1 is always 1
    ioctl(vcpu, KVM_SET_REGS, &regs);

    // 6. The run loop. KVM_RUN enters guest mode (VMLAUNCH/VMRESUME) and
    //    returns only for exits the kernel can't handle by itself.
    for (;;) {
        if (ioctl(vcpu, KVM_RUN, 0) < 0) err(1, "KVM_RUN");
        switch (run->exit_reason) {
        case KVM_EXIT_IO:  // port I/O: the data sits inside the kvm_run page
            if (run->io.direction == KVM_EXIT_IO_OUT && run->io.port == 0x3f8)
                putchar(*((char *)run + run->io.data_offset));
            break;
        case KVM_EXIT_MMIO:  // a guest access to an unbacked guest-physical address
            printf("mmio %s 0x%llx\n", run->mmio.is_write ? "write" : "read",
                   (unsigned long long)run->mmio.phys_addr);
            break;
        case KVM_EXIT_HLT:
            puts("guest halted");
            return 0;
        case KVM_EXIT_FAIL_ENTRY:
            errx(1, "entry failed: 0x%llx", (unsigned long long)
                 run->fail_entry.hardware_entry_failure_reason);
        default:
            errx(1, "unhandled exit_reason %d", run->exit_reason);
        }
    }
}
```

It compiles cleanly with `gcc -O2 -Wall`. Here it stops at step 1:

```
$ ./tinyvmm
tinyvmm: open /dev/kvm: No such file or directory
$ strace ./tinyvmm 2>&1 | grep kvm
openat(AT_FDCWD, "/dev/kvm", O_RDWR|O_CLOEXEC) = -1 ENOENT (No such file or directory)
```

On a KVM host it should print `Hi`, a newline, and `guest halted`, after four trips to user
space (three `KVM_EXIT_IO`, one `KVM_EXIT_HLT`). That is the expected behaviour from the API
docs; **I could not run it.** With no in-kernel interrupt controller (`KVM_CREATE_IRQCHIP` is
never called), `HLT` comes back to user space as `KVM_EXIT_HLT`. A real VMM (QEMU,
Firecracker, crosvm, cloud-hypervisor) is this loop, plus a lot of device models, plus
`KVM_IRQFD`/`KVM_IOEVENTFD` so most device traffic never takes the slow round trip
(section 4).

## 3. Memory: shadow page tables and two-dimensional paging (EPT)

A guest has **two** address translations. The guest's own page tables map guest-virtual to
guest-physical (gva → gpa), and the memory slots map guest-physical to host-physical
(gpa → hva → hpa). The real MMU must produce gva → hpa. `mmu.rst` lists the cases:

```
- when guest paging is enabled, we translate guest virtual addresses, to
  guest physical addresses, to host physical addresses (gva->gpa->hpa)
- when the guest launches a guest of its own, we translate nested guest
  virtual addresses, to nested guest physical addresses, to guest physical
  addresses, to host physical addresses (ngva->ngpa->gpa->hpa)
The primary challenge is to encode between 1 and 3 translations into hardware
that support only 1 (traditional) and 2 (tdp) translations.
```

**Shadow page tables (before EPT, 2005–2008).** The hardware only knew one level of
translation. KVM builds a **shadow** table that maps gva → hpa directly and points the real
CR3 at it, while the guest believes its own tables are in use. To keep the shadow table
correct, KVM must notice every change the guest makes to its page tables. It
**write-protects** the guest page-table pages, so every guest PTE write traps. CR3 writes and
`INVLPG` must exit too. Signs of this in `arch/x86/kvm/mmu/mmu.c`:

- `mmu_try_to_unsync_pages` (`mmu.c:3040`), with the comment "the page track machinery is
  used to write-protect upper-level shadow pages". To avoid a trap on every PTE write, KVM
  lets a leaf shadow page become **unsync** (writable, temporarily out of date). It is fixed
  up at the next guest TLB flush (`mark_unsync` `:1943`, `__mmu_unsync_walk` `:1988`).
- `paging_tmpl.h` is compiled several times as `FNAME(...)`, once per guest paging format
  (32-bit, PAE, 64-bit, EPT for nested guests). `FNAME(page_fault)` (`paging_tmpl.h:806`)
  first walks the **guest's** tables in software (`FNAME(walk_addr_generic)`) and then builds
  the shadow entry.

This is expensive. Process switches, `fork`, and page-table-heavy workloads cause storms of
exits.

**Two-dimensional paging (TDP): Intel EPT (2008) and AMD NPT/RVI (2007)** (dates from vendor
history, not code). The hardware walks **both** tables itself. The guest keeps its own CR3 and
changes its page tables freely with no exits. KVM owns a second table, the **EPT**, that maps
gpa → hpa. A missing EPT entry causes an **EPT violation** exit with the gpa in the VMCS. That
is `handle_ept_violation` (`vmx.c:5976`): `gpa = vmcs_read64(GUEST_PHYSICAL_ADDRESS);`. The
fault then goes to `kvm_tdp_page_fault` (`mmu.c:5028`) → `kvm_tdp_mmu_page_fault` (`:4993`) →
`kvm_tdp_mmu_map` (`tdp_mmu.c:1217`). That function looks up the memslot, finds the host page
(faulting it in on the host side if needed), and installs the EPT entry. EPT is on by default:
`bool __read_mostly enable_ept = 1;` (`vmx.c:103`). The **TDP MMU** (`tdp_mmu.c`) is a newer,
separate implementation of only this direct case. It allows page faults on many vCPUs in
parallel under a read lock. The shadow MMU code stays for nested and non-EPT cases.

```mermaid
flowchart TD
    gva["Guest virtual address"] --> walk{"Who walks the tables?"}
    walk -- "shadow paging (old)" --> sh["Real CR3 points at KVM's shadow table<br/>gva to hpa in one walk"]
    sh --> shcost["Guest writes to its page tables are trapped<br/>(write-protected), CR3 writes and INVLPG exit"]
    walk -- "EPT / NPT (now)" --> g1["Guest CR3: guest page tables, gva to gpa<br/>guest edits them freely, no exits"]
    g1 --> g2["Every guest table pointer is itself a gpa,<br/>so the CPU translates it through EPT too"]
    g2 --> ept["KVM's EPT: gpa to hpa"]
    ept -- "entry missing" --> viol["VM exit: EPT violation<br/>kvm_tdp_mmu_map fills it in"]
    ept -- "entry present" --> hpa["Host physical address"]
    shcost --> hpa0["Host physical address"]
```

**The price of EPT** (arithmetic, not measured here). On a TLB miss, every level of the guest
walk is a gpa that must itself be translated through the 4-level EPT. With 4-level guest
tables and 4-level EPT, a full miss touches up to 4×5 + 4 = **24** memory references instead
of 4. This is why huge pages matter even more in VMs: a 2 MiB or 1 GiB page in either
dimension removes levels. The TLB numbers in [34-cpu.md](34-cpu.md) (section 1) were measured
inside this guest, so they already include the EPT walk.

**Live migration uses the same tables.** To copy a running VM to another host, the VMM copies
all RAM while the guest keeps running, then re-copies the pages that changed, and repeats.
KVM provides the "what changed" list. When dirty logging is on for a slot, KVM
write-protects the EPT entries (or uses the CPU's page-modification log). The first write to
each page takes a fault that ends in `mark_page_dirty_in_slot` (`kvm_main.c:3614`):
`set_bit_le(rel_gfn, memslot->dirty_bitmap);`, or a push onto a per-vCPU **dirty ring**. QEMU
collects it with `KVM_GET_DIRTY_LOG` (`kvm_main.c:5315`) inside `migration_bitmap_sync`
(`migration/ram.c:1198`) → `memory_global_dirty_log_sync`, once per round of
`ram_save_iterate` (`:3318`).

```mermaid
sequenceDiagram
    participant S as Source QEMU
    participant K as Source KVM
    participant T as Target QEMU
    S->>K: enable dirty logging (write-protect all guest pages)
    S->>T: round 1: send ALL guest RAM, guest keeps running
    K->>K: guest writes fault, set bit in dirty_bitmap
    S->>K: KVM_GET_DIRTY_LOG (and clear)
    S->>T: round 2..n: send only dirty pages
    Note over S,T: repeat until the dirty set is small enough<br/>for the allowed downtime
    S->>S: pause vCPUs
    S->>T: last dirty pages + CPU and device state
    T->>T: resume guest on the new host
```

## 4. QEMU as a device model: the memory map, PCI and virtio rings

For a device, QEMU needs to know **where in the guest's physical address space** it lives. It
keeps a tree of `MemoryRegion`s that are RAM, ROM, or I/O callbacks. It flattens that tree
into a `FlatView`, and gives the RAM parts to KVM as memory slots (`kvm_set_user_memory_region`,
`kvm-all.c:383`). The I/O parts become MMIO exits. I booted the Debian kernel with
`-M pc -m 256`, virtio-blk, virtio-net and virtio-rng, and asked the monitor `info mtree -f`
(excerpt):

```
 Root memory region: system
  0000000000000000-000000000009ffff (prio 0, ram): pc.ram
  00000000000a0000-00000000000bffff (prio 1, i/o): vga-lowmem
  00000000000c0000-00000000000cafff (prio 0, rom): pc.ram @00000000000c0000
  ...
  0000000000100000-000000000fffffff (prio 0, ram): pc.ram @0000000000100000
  00000000fd000000-00000000fdffffff (prio 1, ram): vga.vram
  00000000fe000000-00000000fe000fff (prio 0, i/o): virtio-pci-common-virtio-net
  00000000fe001000-00000000fe001fff (prio 0, i/o): virtio-pci-isr-virtio-net
  00000000fe002000-00000000fe002fff (prio 0, i/o): virtio-pci-device-virtio-net
  00000000fe003000-00000000fe003fff (prio 0, i/o): virtio-pci-notify-virtio-net
  ... (the same four 4 KiB windows for virtio-rng and virtio-blk)
  00000000febd1000-00000000febd103f (prio 0, i/o): msix-table
```

`ram` lines would be KVM memory slots: the guest reads and writes them with no exit. Every
`i/o` line is a range where a guest access is an MMIO exit into a QEMU callback. Each modern
virtio-PCI device has four windows: common config (feature bits, queue addresses), ISR, device
config (e.g. disk size), and **notify** ("doorbell").

### Inside the guest

The initramfs `init` loads the virtio modules from the Debian `.deb` and prints what the guest
sees:

```
=== lspci
00:00.0 Class 0600: 8086:1237          host bridge (i440FX, from 1996)
00:01.0 Class 0601: 8086:7000          PIIX3 ISA bridge
00:02.0 Class 0300: 1234:1111          QEMU's VGA
00:03.0 Class 0200: 1af4:1000          virtio-net  (vendor 1af4 = Red Hat/virtio)
00:04.0 Class 00ff: 1af4:1005          virtio-rng
00:05.0 Class 0100: 1af4:1001          virtio-blk
=== virtio devices
virtio0 device=0x0001 vendor=0x1af4 driver=virtio_net parent=0000:00:03.0
virtio1 device=0x0004 vendor=0x1af4 driver=virtio_rng parent=0000:00:04.0
virtio2 device=0x0002 vendor=0x1af4 driver=virtio_blk parent=0000:00:05.0
=== virtqueue interrupts
 25:          1   PCI-MSI 81921-edge      virtio2-req.0
 27:          0   PCI-MSI 49153-edge      virtio0-input.0
 28:          0   PCI-MSI 49154-edge      virtio0-output.0
 30:          3   PCI-MSI 65537-edge      virtio1-input
=== write 4 KiB to vda
4096 bytes (4.0KB) copied, 0.016353 seconds, 244.6KB/s
=== interrupts after
 25:          2   PCI-MSI 81921-edge      virtio2-req.0
```

Each virtqueue has its own MSI-X interrupt vector. Writing one 4 KiB block raised the
virtio-blk request-queue interrupt count from 1 to 2: one request, one completion interrupt.
The guest-side feature bits (`/sys/bus/virtio/devices/*/features`) for virtio-blk had bits
2, 4, 6, 9, 10, 11, 13, 14, 28, 29, 32 and 40 set. The QEMU monitor's `info virtio-status`
decodes them: SEG_MAX, GEOMETRY, BLK_SIZE, TOPOLOGY, FLUSH, CONFIG_WCE, DISCARD, WRITE_ZEROES,
INDIRECT_DESC (28), EVENT_IDX (29), VERSION_1 (32), and bit 40, which my 7.2 monitor printed
as `unknown-features(0x0000010000000000)`.

### The virtio split ring

A virtqueue is three arrays in **guest** memory, which the device reads and writes directly
(`hw/virtio/virtio.c:65-98`):

```c
typedef struct VRingDesc {     /* descriptor table: one buffer each */
    uint64_t addr;             /* guest-physical address of the buffer */
    uint32_t len;
    uint16_t flags;            /* NEXT (chained), WRITE (device writes it), INDIRECT */
    uint16_t next;
} VRingDesc;

typedef struct VRingAvail {    /* driver -> device: "these chains are ready" */
    uint16_t flags;
    uint16_t idx;              /* free-running counter, only the driver writes it */
    uint16_t ring[];           /* head descriptor indexes */
} VRingAvail;

typedef struct VRingUsedElem { uint32_t id; uint32_t len; } VRingUsedElem;
typedef struct VRingUsed {     /* device -> driver: "these chains are done" */
    uint16_t flags;
    uint16_t idx;
    VRingUsedElem ring[];
} VRingUsed;
```

Each side writes only its own ring, so a lock is never needed. Memory barriers are enough. A
virtio-blk write is a chain of three descriptors: a header (type, sector) the device reads,
the data the device reads, and a 1-byte status the device writes. With `-trace` on the QEMU
side I watched exactly that for the 4 KiB `dd`:

```
virtio_queue_notify vdev 0x5654dab6a120 n 0 vq 0x7f8764ecd010
virtqueue_pop vq 0x7f8764ecd010 elem 0x5654d9aa9ec0 in_num 1 out_num 2
virtio_blk_handle_write vdev 0x5654dab6a120 req 0x5654d9aa9ec0 sector 0 nsectors 8
virtio_blk_rw_complete vdev 0x5654dab6a120 req 0x5654d9aa9ec0 ret 0
virtio_blk_req_complete vdev 0x5654dab6a120 req 0x5654d9aa9ec0 status 0
```

`out_num 2` is the header plus the data (device reads them). `in_num 1` is the status byte
(device writes it). Eight 512-byte sectors were written at sector 0. With the guest idle,
`info virtio-queue-status` showed the ring:

```
  last_avail_idx:       2
  used_idx:             2
  VRing:
    num:          256
    desc:         0x000000000296c000
    avail:        0x000000000296d000
    used:         0x000000000296d240
```

256 descriptors × 16 bytes = 4096, so the avail ring starts exactly one page after the
descriptor table. The avail ring is 4 + 2×256 + 2 = 518 bytes, and the used ring starts at
offset `0x240` = 576 bytes. My inference is that the Linux driver rounds up to a 64-byte cache
line. (In this run both counters were 2. The traced run above saw three requests. I did not
check why they differ: the partition scan may have read a different number of times.)

```mermaid
flowchart TD
    drv["Guest driver (virtio_blk)"] -- "1. fill 3 descriptors:<br/>header, data, status" --> desc["Descriptor table<br/>addr, len, flags, next"]
    drv -- "2. put head index in avail.ring,<br/>then avail.idx++ (after a barrier)" --> avail["Avail ring<br/>driver writes only"]
    drv -- "3. kick: write queue number<br/>to the notify window" --> notify["MMIO exit or ioeventfd"]
    notify --> dev["Device: virtqueue_pop<br/>reads avail, walks the chain,<br/>does the I/O"]
    desc --> dev
    avail --> dev
    dev -- "4. write id and len to used.ring,<br/>then used.idx++" --> used["Used ring<br/>device writes only"]
    dev -- "5. virtio_notify: MSI-X interrupt<br/>(irqfd under KVM)" --> drv
    used --> drv
```

QEMU's side: `virtio_queue_notify` (`virtio.c:2530`) → the device's handler → `virtqueue_pop`
(`:2037`, the split-ring work is in `virtqueue_split_pop`, `:1738`), which maps each descriptor's
guest-physical buffer into a host `iovec`. No data is copied into QEMU. `virtqueue_push`
(`:1207`) fills the used ring and `virtio_notify` (`:2756`) raises the interrupt.
`VIRTIO_RING_F_EVENT_IDX` (negotiated above) lets each side say "don't notify me until index
N", so both kicks and interrupts are batched.

**Avoiding the trip through QEMU.** Under KVM, a kick is an MMIO write to the notify window,
which is a VM exit. Two KVM features shorten the path:

- **ioeventfd**: QEMU registers "a write of value V to address A should signal this eventfd"
  (`kvm_set_ioeventfd_mmio`, `kvm-all.c:1530`). KVM completes the exit in the kernel, signals
  the eventfd, and resumes the guest immediately. QEMU's I/O thread (or another process)
  handles the queue asynchronously.
- **irqfd** (`kvm_irqfd`, `virt/kvm/eventfd.c:620`): writing to an eventfd injects a guest
  interrupt, with no `ioctl` from a vCPU thread.

**vhost** takes this further. The virtqueue processing moves out of QEMU entirely: into a
kernel thread (`vhost-net`), or into another process (`vhost-user`, e.g. a DPDK switch or
`virtiofsd`). QEMU only sets it up (`vhost_dev_start`, `hw/virtio/vhost.c:2314`): it passes
the memory table, the ring addresses, a "kick" ioeventfd and a "call" irqfd. After that, guest
↔ backend traffic never wakes QEMU. `info virtio-status` above printed `vhost_started: false`,
because my virtio-blk was handled inside QEMU.

## 5. TCG: guest code → TCG ops → host code

Without KVM, QEMU must run guest instructions itself. It doesn't interpret them one at a time.
It **translates** a straight-line run of guest instructions, a **translation block (TB)**,
into host machine code once, caches it, and jumps to it. The pipeline:

1. **Frontend** (one per guest architecture, e.g. `target/i386/tcg/translate.c`,
   `i386_tr_translate_insn` at `:3597`). `translator_loop` (`accel/tcg/translator.c:155`)
   decodes one guest instruction at a time and emits **TCG ops**, a small RISC-like IR with
   `mov`, `add`, `shl`, `ld`, `st`, `brcond`, `qemu_ld`, `call`, `goto_tb`, `exit_tb`. It
   stops at a branch, at a page boundary, or at `max_insns` (`:238`:
   `if (tcg_op_buf_full() || db->num_insns >= db->max_insns)`).
2. **Middle end**, `tcg_gen_code` (`tcg/tcg.c:6606`): `tcg_optimize` (constant folding, copy
   propagation; `tcg/optimize.c` has 84 `fold_*` functions), `reachable_code_pass`, and
   `liveness_pass_0/1`, which mark dead values and work out which values must be written back
   to the in-memory CPU state.
3. **Backend** (one per host, e.g. `tcg/x86_64/tcg-target.c.inc`): a simple local register
   allocator (`tcg_reg_alloc_op`, `tcg.c:5161`) plus instruction emitters.

Guest registers live in a C struct, `CPUArchState`. The generated code keeps a pointer to it
in host `%rbp` (the `TCG_AREG0` register, the `env` pointer), so `(%rbp)` is guest EAX and
`0x80(%rbp)` is guest EIP.

### Experiment: one translation block, all three stages

I wrote a bare-metal multiboot program (29 instructions, linked at `0x100000`, loaded with
`-kernel`) that prints a string to the UART, runs an xorshift loop, and exits through QEMU's
`isa-debug-exit` port. The command was
`-d in_asm,op,op_opt,out_asm -dfilter 0x100020..0x10003e`. Here is the loop TB:

```
IN:
0x00100027:  89 c3                    movl     %eax, %ebx
0x00100029:  c1 e3 0d                 shll     $0xd, %ebx
0x0010002c:  31 d8                    xorl     %ebx, %eax
0x0010002e:  89 c3                    movl     %eax, %ebx
0x00100030:  c1 eb 11                 shrl     $0x11, %ebx
0x00100033:  31 d8                    xorl     %ebx, %eax
0x00100035:  89 c3                    movl     %eax, %ebx
0x00100037:  c1 e3 05                 shll     $5, %ebx
0x0010003a:  31 d8                    xorl     %ebx, %eax
0x0010003c:  49                       decl     %ecx
0x0010003d:  75 e8                    jne      0x100027
```

The TCG ops for the first `shl` (before optimization):

```
 ---- 0000000000000029 0000000000000000
 mov_i64 tmp0,rbx
 shl_i64 tmp7,tmp0,$0xc        <- value shifted by n-1, kept for the carry flag
 shl_i64 tmp0,tmp0,$0xd
 ext32u_i64 rbx,tmp0
 mov_i64 cc_src,tmp7           <- lazy flags: remember inputs, not EFLAGS
 mov_i64 cc_dst,tmp0
 discard cc_src2
 discard cc_op
```

**Lazy flags** are the main trick in the x86 frontend. x86 sets EFLAGS on almost every
instruction, and almost nobody reads them. So the translator only stores the operands
(`cc_src`, `cc_dst`) and the kind of operation (`cc_op`), and computes a flag only when
something reads it. After optimization the same instruction is 2 ops. The shift-by-12 copy
for the carry flag is gone, because the next `xor` overwrites the flags and liveness
analysis sees nobody reads them:

```
 ---- 0000000000000029 0000000000000000
 shl_i64 tmp0,rbx,$0xd                    dead: 1 2  pref=0xffff
 ext32u_i64 rbx,tmp0                      dead: 1  pref=0xffff
```

The end of the block, after optimization:

```
 ---- 000000000000003d 0000000000000020
 ext32u_i64 tmp0,cc_dst
 mov_i32 cc_op,$0x20
 brcond_i64 tmp0,$0x0,ne,$L1
 add_i64 rip,rip,$0x18
 goto_tb $0x1                 <- exit 1: fall through to 0x10003f
 exit_tb $0x7fb9609a5181
 set_label $L1
 goto_tb $0x0                 <- exit 0: loop back to 0x100027
 exit_tb $0x7fb9609a5180
 set_label $L0
 exit_tb $0x7fb9609a5183      <- "exit requested" (interrupt pending)
```

And the host code (`OUT: [size=184]`), excerpt:

```
  -- guest addr 0x0000000000000027 + tb prologue
0x7fb9609a5240:  8b 5d f0                 movl     -0x10(%rbp), %ebx     ; icount_decr: exit request?
0x7fb9609a5243:  85 db                    testl    %ebx, %ebx
0x7fb9609a5245:  0f 8c a1 00 00 00        jl       0x7fb9609a52ec
0x7fb9609a524b:  48 8b 5d 00              movq     (%rbp), %rbx          ; guest EAX into host rbx
0x7fb9609a524f:  44 8b e3                 movl     %ebx, %r12d
  -- guest addr 0x0000000000000029
0x7fb9609a5252:  49 c1 e4 0d              shlq     $0xd, %r12
0x7fb9609a5256:  45 8b e4                 movl     %r12d, %r12d
  -- guest addr 0x000000000000002c
0x7fb9609a5259:  49 33 dc                 xorq     %r12, %rbx
...
  -- guest addr 0x000000000000003d
0x7fb9609a529d:  8b db                    movl     %ebx, %ebx
0x7fb9609a529f:  c7 85 a8 00 00 00 20 00  movl     $0x20, 0xa8(%rbp)     ; cc_op = DECL
0x7fb9609a52a9:  48 85 db                 testq    %rbx, %rbx
0x7fb9609a52ac:  0f 85 26 00 00 00        jne      0x7fb9609a52d8
...
0x7fb9609a52d8:  66 66 90                 nop
0x7fb9609a52db:  e9 00 00 00 00           jmp      0x7fb9609a52e0        ; goto_tb 0: patched when chained
0x7fb9609a52e0:  48 8d 05 99 fe ff ff     leaq     -0x167(%rip), %rax    ; else return TB pointer | 0
0x7fb9609a52e7:  e9 2c ad e7 ff           jmp      0x7fb960820018        ; to the epilogue
```

| stage | count |
|---|---|
| guest x86 instructions | 11 (25 bytes) |
| TCG ops before optimization | 63 |
| TCG ops after optimization and liveness | 38 |
| host x86-64 code | 184 bytes. The hot path up to the `jne` is 28 instructions, 4 of them stores of guest state |

Every TB starts by reading `icount_decr` at `env-0x10` and leaving if it is negative
(`gen_tb_start`, `translator.c:48`). That is how another thread asks a running vCPU to stop
for an interrupt: it sets the field negative and the next TB start exits. The two `goto_tb`
slots are `jmp +0` placeholders. `exit_tb` returns to `cpu_exec` with the TB pointer, and
the low 2 bits say which exit was taken (`TB_EXIT_MASK 3`, `TB_EXIT_REQUESTED 3`,
`include/tcg/tcg.h:975-979`; the `...81`/`...80`/`...83` values above).

```mermaid
flowchart TD
    loop["cpu_exec loop<br/>accel/tcg/cpu-exec.c"] --> look{"tb_lookup(pc, flags)<br/>per-vCPU jump cache, then global hash"}
    look -- "miss" --> gen["tb_gen_code<br/>translate-all.c:261"]
    gen --> fe["Frontend: translator_loop calls<br/>i386_tr_translate_insn per guest insn<br/>emits TCG ops"]
    fe --> opt["tcg_optimize, liveness passes"]
    opt --> be["Backend: register allocation,<br/>emit host x86-64 into the code cache"]
    be --> run["cpu_tb_exec: jump into host code"]
    look -- "hit" --> run
    run -- "exit_tb returns TB pointer + exit index" --> chain{"Last TB known and<br/>both TBs on one guest page?"}
    chain -- "yes" --> patch["tb_add_jump: patch the jmp in the last TB<br/>to go straight to this TB next time"]
    chain -- "no" --> loop
    patch --> loop
```

### Block chaining

When a TB ends with a direct branch, its `goto_tb` slot starts out jumping to the `exit_tb`
code, which returns to the C loop. After the loop finds the next TB, `tb_add_jump`
(`cpu-exec.c:621`) **patches the jump** so that next time control goes straight from one
TB's host code to the next, without returning to C:

```c
    /* Atomically claim the jump destination slot only if it was NULL */
    old = qatomic_cmpxchg(&tb->jmp_dest[n], (uintptr_t)NULL,
                          (uintptr_t)tb_next);
    ...
    /* patch the native jump address */
    tb_set_jmp_target(tb, n, (uintptr_t)tb_next->tc.ptr);
```

The TB also goes onto the target's `jmp_list`, so that if the target is ever invalidated
(e.g. the guest overwrites its code: `tb_invalidate_phys_range`, `tb-maint.c:1020`) every
incoming jump can be reset. In system mode, chaining is skipped for TBs that span two guest
pages, because the second page's mapping can change (`cpu-exec.c`, just before the
`tb_add_jump` call: "it's not safe to make a direct jump to a TB spanning two pages").
Indirect jumps (returns, function pointers) can't be chained. They use `lookup_and_goto_ptr`,
a hash lookup from generated code.

### Experiment: native vs TCG, and chaining on vs off

`loop.c`: 100 million iterations of xorshift32 plus a counter, built with
`gcc -O1 -static`. The inner loop is one basic block of 15 x86 instructions (gcc made the
`if` branchless with `sbb`). The same static binary ran natively and under
`qemu-x86_64` (user-mode emulation, which translates only user code and passes syscalls to the
host kernel). Five interleaved rounds:

```
              ns/iter (5 rounds)                  best
native        1.60 1.77 1.86 1.64 1.58            1.58
qemu-x86_64   2.53 2.53 3.08 2.71 3.47            2.53
  -d nochain  11.92 11.81 10.51 11.28 12.97       10.51
```

```mermaid
xychart-beta
    title "Loop, ns/iteration (best of 5), lower is better"
    x-axis ["native", "TCG chained", "TCG nochain"]
    y-axis "ns per iteration" 0 --> 12
    bar [1.58, 2.53, 10.51]
```

- **Translated code is only ~1.6× slower than native** on this loop. TCG keeps guest registers
  in host registers inside a TB, and lazy flags remove most EFLAGS work. The loop is a long
  dependency chain, so the extra loads and stores mostly overlap with it. Code with many
  memory accesses, or that needs flags or floating point (FP goes through helper calls),
  slows down much more. I didn't measure that here.
- **Turning off chaining costs 4.2×.** With `-d nochain`, every TB returns to `cpu_exec`, does
  a `tb_lookup` hash probe, and jumps back in. `-d exec,nochain` on 100,000 iterations logged
  100,007 executed TBs inside `main`, so one loop iteration is one TB. That puts the
  round trip through the C dispatcher at about **8 ns** per TB.
- An earlier set of runs, while the VM was busier, gave 4.9–5.4 ns native, 7.6–8.0 ns
  chained and 31–36 ns nochain. The absolute numbers moved by 3×, but the ratios were about
  the same (1.5× and 4.3×).
- Startup: `qemu-x86_64 ./loop 1` took 0.01 s and 13.9 MB max RSS, against 0.7 MB native.
  Translating everything from `_start` to `exit` produced 1,238 TBs (5,993 guest
  instructions).

The same test in **system mode**, with the bare-metal loop at 20 million iterations (whole
QEMU process wall time, including about 0.1 s startup): **0.11–0.16 s chained vs 0.97–1.02 s
with `-d nochain`**.

### TB statistics: `info jit`

QEMU 7.2 has no `-d tb_stats`. (I believe that was a patch series that was never merged. I
didn't check.) The HMP monitor's `info jit` gives totals. After the Linux guest had booted
to the busybox prompt:

```
Translation buffer state:
gen code size       49784499/259910656
TB count            91998
TB avg target size  17 max=2358 bytes
TB avg host size    299 bytes (expansion ratio: 16.9)
cross page TB count 266 (0%)
direct jump count   54633 (59%) (2 jumps=44337 48%)
Statistics:
TB flush count      0
TB invalidate count 13439
TLB full flushes    0
TLB partial flushes 38119
TLB elided flushes  118233
```

- Booting Linux to user space translated **92,000 blocks**, 47.5 MiB of host code in a
  248 MiB code buffer, and never had to flush it.
- The average TB is **17 guest bytes** (about 4–5 x86 instructions) and becomes 299 bytes
  of host code, **16.9×** larger. The bare-metal program's 2,869 TBs (mostly SeaBIOS) had
  ratio 22.9.
- 59% of TBs end in at least one direct jump that can be chained.
- **13,439 invalidations**: TBs thrown away because the guest wrote to a page that held
  translated code (module loading, the kernel's own code patching, freed and reused pages).
  QEMU write-protects pages that contain translated code, the same trick KVM's shadow MMU
  uses for guest page tables.

### The softmmu TLB: how a guest load works

In system mode, every guest load or store must go through the **guest's** virtual memory: a
gva → gpa page-table walk, then gpa → host pointer (or a device callback for MMIO). Doing that
on every access would be very slow, so QEMU keeps a **software TLB** per vCPU and MMU mode.
Each entry is 32 bytes (`include/exec/tlb-common.h:25`):

```c
typedef union CPUTLBEntry {
    struct {
        uintptr_t addr_read;
        uintptr_t addr_write;
        uintptr_t addr_code;
        /*
         * Addend to virtual address to get host address.  IO accesses
         * use the corresponding iotlb value.
         */
        uintptr_t addend;
    };
```

The backend inlines the lookup in front of every guest memory access (`prepare_host_addr`,
`tcg/x86_64/tcg-target.c.inc:1938`). Here is the TB for my program's `lodsb` (load one byte
from `[esi]`):

```
0x7f0258930f0b:  48 8b 5d 30              movq     0x30(%rbp), %rbx      ; guest ESI
0x7f0258930f0f:  44 8b e3                 movl     %ebx, %r12d
0x7f0258930f12:  49 8b fc                 movq     %r12, %rdi
0x7f0258930f15:  48 c1 ef 07              shrq     $7, %rdi              ; page number * 32 (12 - 5 = 7)
0x7f0258930f19:  48 23 7d c0              andq     -0x40(%rbp), %rdi     ; & tlb mask (table size)
0x7f0258930f1d:  48 03 7d c8              addq     -0x38(%rbp), %rdi     ; + tlb table base
0x7f0258930f21:  49 8b f4                 movq     %r12, %rsi
0x7f0258930f24:  48 81 e6 00 f0 ff ff     andq     $0xfffffffffffff000, %rsi   ; page of the address
0x7f0258930f2b:  48 3b 37                 cmpq     (%rdi), %rsi          ; == entry.addr_read ?
0x7f0258930f2e:  49 8b f4                 movq     %r12, %rsi
0x7f0258930f31:  0f 85 91 00 00 00        jne      0x7f0258930fc8        ; miss: slow path
0x7f0258930f37:  48 03 77 18              addq     0x18(%rdi), %rsi      ; + entry.addend
0x7f0258930f3b:  0f b6 0e                 movzbl   (%rsi), %ecx          ; the actual load
```

That is **about 10 host instructions per guest memory access** on a hit. On a miss the slow
path calls into C. It checks a small **victim TLB** (`victim_tlb_hit`, `accel/tcg/cputlb.c:1307`),
then calls the target's page-table walker through `tlb_fill_align` (`:1239`), and installs the
entry with `tlb_set_page_full` (`:1025`). For RAM, `addend` turns a guest virtual address into
a host pointer in one add. For an MMIO page, the entry is flagged so the compare always fails,
and the slow path calls the device. Note also `TLB partial flushes 38119` in `info jit`: guest
`INVLPG`s and CR3 writes, which QEMU must honour by flushing its software TLB.
**qemu-user doesn't need any of this.** Guest virtual addresses are host virtual addresses
plus a constant `guest_base`, so loads are a single host instruction. That is part of why
user mode is fast.

## 6. Booting guests under TCG: timings

| guest | machine | result |
|---|---|---|
| bare-metal multiboot "hello", 0 loop iterations | `-M pc` (SeaBIOS → multiboot loader) | 0.09–0.23 s wall, 55 MB max RSS, exit code 33 from `isa-debug-exit` |
| same, 100 M loop iterations | `-M pc` | 0.29–0.42 s wall |
| Debian 6.1 kernel + 0.9 MB busybox initramfs, 256 MB, virtio-blk/net/rng | `-M pc` | `init` starts at guest uptime **2.6–3.1 s** (4.7 s once while the VM was busy). The whole run including module loading, the tests and poweroff took **6.7–7.6 s** wall, 215–229 MB max RSS |
| same kernel | `-M microvm` (no PCI, virtio-mmio only) | no console output within 80 s, killed. I didn't debug it. The likely cause (a guess) is that the stock kernel has `VIRTIO_MMIO=m` and needs ACPI or command-line device discovery |

Even with no KVM, a full Linux kernel reaches user space in about 3 s of guest time under
TCG on one shared vCPU. Each bare-metal "hello" spent most of its 0.1 s in QEMU startup and
SeaBIOS, which takes 2,869 TBs before my 29 instructions run. With KVM the guest code would
run natively. Firecracker's published target is ≤125 ms to boot a guest kernel to `init`
(from its `SPECIFICATION.md`, see [15-containers.md](15-containers.md); not measured here).

```mermaid
xychart-beta
    title "Linux under TCG (seconds): guest uptime at init vs total wall time, 3 runs"
    x-axis ["run 1", "run 2", "run 3"]
    y-axis "seconds" 0 --> 8
    bar [6.69, 7.31, 7.59]
    line [2.68, 2.64, 3.09]
```

(Bars: total QEMU wall time. Line: guest `/proc/uptime` when `init` started.)

## 7. How it fits together: KVM, TCG and the other sandboxes

| | KVM + QEMU | TCG (QEMU alone) | Firecracker ([15](15-containers.md)) | gVisor ([15](15-containers.md)) | Wasmtime ([31](31-wasmtime.md)) |
|---|---|---|---|---|---|
| Who runs guest instructions | the real CPU, VMX non-root | QEMU's JIT | the real CPU (KVM) | the real CPU, syscalls intercepted | Cranelift-compiled code, same process |
| Isolation boundary | hardware (VT-x + EPT) | software (QEMU translates every access) | hardware + jailer + seccomp | user-space kernel + seccomp | types + bounds checks + guard pages |
| Cross-architecture | no | yes (any guest on any host) | no | no | yes (portable bytecode) |
| Guest | any OS | any OS | Linux with virtio-mmio | Linux ABI apps only | Wasm modules |
| Expensive events | VM exits (I/O, MMIO, EPT faults) | everything is a little slower; indirect jumps, MMU-heavy code, code modification | the same exits, fewer devices | every syscall | host calls; none for memory |
| Startup | ~100s of ms (QEMU + firmware) | ~0.1 s bare metal, ~3 s Linux (measured) | ~125 ms (spec) | ~100s of ms | microseconds ([31](31-wasmtime.md)) |

A VM gives the guest a whole virtual machine, and the hardware enforces the boundary. Wasm
gives it a single linear memory, and the compiler enforces the boundary. Both rest on the same
idea: the guest only addresses memory through a translation it doesn't control (EPT tables in
one case, base + bounds-checked offset in the other). TCG is the odd one out. It is the
slowest, but it is the only one that runs an ARM or RISC-V kernel on this x86 VM.

## Things that make QEMU and KVM special

- **A clean split.** KVM is a set of ioctls (113 `_IO*` defines in `include/uapi/linux/kvm.h`)
  on three kinds of fd. It runs the CPU and the
  memory map and returns to user space only for what it can't finish. Everything with policy
  (devices, firmware, migration) stays in an ordinary, unprivileged, seccomp-able process.
  The smallest VMM is under 100 lines of C (section 2).
- **Hardware made trap-and-emulate possible on x86.** VMX root and non-root modes, the VMCS,
  and an exit table (`kvm_vmx_exit_handlers[]`). CPUID always exits (so the CPU model is
  made up, see [34-cpu.md](34-cpu.md)), and RDTSC doesn't (TSC offset and multiplier in the
  VMCS).
- **EPT moved paging out of the hypervisor.** Shadow page tables meant trapping every guest
  page-table write. With EPT the guest edits its tables freely, and KVM only fills in gpa →
  hpa lazily on EPT violations, at the cost of up to 24 memory references per TLB miss.
- **Guest RAM is just `mmap`ed memory.** That gives swapping, THP, file backing and snapshots
  for free. Dirty logging (a bitmap or a per-vCPU ring) makes live migration a loop of
  "copy what changed".
- **virtio: two lock-free rings in guest memory.** The device reads the guest's buffers in
  place. EVENT_IDX batches notifications, and ioeventfd, irqfd and vhost take QEMU out of the
  data path. Measured: one 4 KiB write = 1 kick, a 3-descriptor chain (2 out + 1 in), and 1
  MSI-X interrupt.
- **TCG: a small, portable JIT.** A frontend per guest, one IR (133 `DEF(` entries in
  `include/tcg/tcg-opc.h`, counting the vector ops), a backend per host. Measured on one 11-instruction TB: 63 → 38 ops after optimization, 184 bytes of host
  code. Lazy flags, block chaining (4.2× here) and an inline 10-instruction softmmu TLB lookup
  are what make it fast enough: 1.6× native on a tight integer loop, and Linux at `init` in
  about 3 s.
- **One process, many machines.** The same QEMU binary is the device model for KVM, Xen and
  HVF, and a complete emulator for many architectures through TCG. Just the Debian
  `qemu-system-x86` and `qemu-system-misc` packages in this VM install 22 `qemu-system-*`
  binaries, and `qemu-user` installs 35 user-mode `qemu-*` binaries.

## Where to start reading

1. **The KVM API**: `Documentation/virt/kvm/api.rst` (`KVM_CREATE_VM`,
   `KVM_SET_USER_MEMORY_REGION`, `KVM_RUN`, the `struct kvm_run` exit union), then
   `include/uapi/linux/kvm.h` (exit reasons `:154-158`, ioctl numbers `:716`, `:1361`).
2. **KVM core**: `virt/kvm/kvm_main.c`: `kvm_dev_ioctl_create_vm` (`:5595`), `KVM_RUN` case
   (`:4546`), `mark_page_dirty_in_slot` (`:3614`). Then `arch/x86/kvm/x86.c`: `vcpu_run`
   (`:8709`), `vcpu_enter_guest` (`:8125`).
3. **VT-x**: `arch/x86/kvm/vmx/vmenter.S` (`vmlaunch`/`vmresume`), `vmx.c`: `vmx_vcpu_run`
   (`:7359`), the exit table (`:6311`), `handle_io` (`:5596`), `handle_ept_violation` (`:5976`).
4. **The MMU**: `Documentation/virt/kvm/x86/mmu.rst` (read it first), then
   `arch/x86/kvm/mmu/mmu.c` (`kvm_tdp_page_fault` `:5028`, shadow-page unsync `:1932-2040`),
   `tdp_mmu.c` (`kvm_tdp_mmu_map` `:1217`), `paging_tmpl.h` (the guest page-table walker).
5. **QEMU + KVM**: `accel/kvm/kvm-all.c`: `kvm_cpu_exec` (`:3453`),
   `kvm_set_user_memory_region` (`:383`), `kvm_set_ioeventfd_mmio` (`:1530`).
6. **virtio**: `hw/virtio/virtio.c`: ring structs (`:65-98`), `virtqueue_split_pop` (`:1738`),
   `virtqueue_push` (`:1207`), `virtio_notify` (`:2756`). Then `hw/block/virtio-blk.c`, and
   `hw/virtio/vhost.c` (`vhost_dev_start` `:2314`).
7. **TCG**: `accel/tcg/cpu-exec.c` (`cpu_exec` `:1029`, `tb_lookup` `:230`, `tb_add_jump`
   `:621`), `translate-all.c` (`tb_gen_code` `:261`), `translator.c` (`translator_loop`
   `:155`), `tcg/tcg.c` (`tcg_gen_code` `:6606`), `tcg/optimize.c`,
   `tcg/x86_64/tcg-target.c.inc` (`prepare_host_addr` `:1938`), `accel/tcg/cputlb.c`,
   `accel/tcg/tb-maint.c`. `docs/devel/tcg.rst` and `docs/devel/tcg-ops.rst` describe the IR.
8. **Try it** (no KVM needed):
   ```bash
   sudo apt-get install --no-install-recommends qemu-system-x86 qemu-user
   # one TB, all three stages, from any static binary:
   qemu-x86_64 -d in_asm,op,op_opt,out_asm -D tb.log /bin/busybox true
   # block chaining on vs off:
   gcc -O1 -static -o loop loop.c
   time qemu-x86_64 ./loop 100000000; time qemu-x86_64 -d nochain ./loop 100000000
   # a bare-metal guest that exits with a status code:
   qemu-system-x86_64 -M pc -display none -serial stdio -no-reboot \
     -device isa-debug-exit,iobase=0xf4,iosize=0x04 -kernel hello.elf
   # monitor: info jit, info mtree -f, info virtio, info virtio-queue-status <path> 0
   qemu-system-x86_64 ... -monitor stdio
   # watch the virtqueue from QEMU's side:
   qemu-system-x86_64 ... -trace 'virtio_blk_*' -trace virtqueue_pop -D trace.log
   ```

---

[← 37. seL4](37-sel4.md) · [Index](README.md) · [39. WireGuard →](39-wireguard.md)
