# Booting Linux: from the reset vector to PID 1

Sources read: `torvalds/linux` at `6628e7d` (2026-11-01, "Linux 7.4-rc1"), sparse checkout. Files read:
`arch/x86/boot/{header.S, main.c, pm.c, pmjump.S}`, `arch/x86/boot/compressed/{head_64.S, misc.c}`,
`arch/x86/kernel/{head_64.S, head64.c}`, `arch/x86/include/uapi/asm/bootparam.h`, `init/main.c`,
`init/initramfs.c`, `include/linux/init.h`, `include/asm-generic/vmlinux.lds.h`,
`drivers/firmware/efi/libstub/{x86-stub.c, efi-stub-helper.c, bli.c}`, and the boot protocol document
`Documentation/arch/x86/boot.rst`. `systemd/systemd` at `be0825c` (2026-11-04), shallow sparse clone:
`src/core/{main.c, manager.c, unit.c, job.c, transaction.c, socket.c, unit-dependency-atom.c,
exec-invoke.c}` and `man/bootup.xml`. Spec: *UEFI Specification 2.10* (uefi.org). I checked its table
of contents for chapter numbers. The behaviour I describe from it (boot manager, boot and runtime
services, ESP, Secure Boot) is from the spec and from memory, not from a full re-read.
Binaries actually run: the Debian kernel **6.12.113+deb12-rt-amd64** (`/boot/vmlinuz` in this VM, a
PREEMPT_RT build, zstd-compressed), QEMU **7.2.22** (Debian) in TCG mode, **SeaBIOS 1.16.2**,
**OVMF** (EDK II, Debian bookworm `ovmf` package, UEFI 2.70), **GRUB 2.06-13+deb12u2**
(`grub-pc-bin`, `grub-efi-amd64-bin`, `grub-efi-amd64-signed`), **shim 16.1** (`shim-signed`),
**systemd-boot 252.39**, gnu-efi 3.0.15, busybox-static, and this VM's own **systemd 252.39** as
PID 1. The source is newer than every binary I ran (kernel 7.4-rc1 vs 6.12, systemd main vs 252).
Where that matters I say so.
Machine caveat: the VM is a 1-vCPU Firecracker microVM with no `/dev/kvm`. Every guest boot here is
pure software emulation (TCG, see [38-qemu-kvm.md](38-qemu-kvm.md)), shared with other workloads. Guest
clocks and host wall time therefore swing 2-3x between runs. For comparisons I use **QEMU's own CPU
time** (from `/proc/<pid>/stat`, read when a marker line appears on the serial port). That number
was stable to ±10% across runs.

## What it is

When you press the power button, the CPU knows nothing about disks, files or Linux. It starts running
instructions at one fixed address in a flash chip. Booting is a relay race. Each runner knows a
bit more about the machine than the one before, finds the next runner, and hands over control:

1. **Firmware** (the old **BIOS**, or its replacement **UEFI**) initialises RAM, the chipset and
   devices, then finds something bootable.
2. A **bootloader** (GRUB, systemd-boot, or the kernel's own **EFI stub**) loads the kernel file and
   an initramfs into memory and passes a command line.
3. The **kernel** decompresses itself, switches the CPU to 64-bit mode with paging, then runs
   `start_kernel()`. That sets up memory, scheduler and interrupts, then calls about 740 **initcalls**
   (driver and subsystem init functions).
4. The kernel unpacks the **initramfs**, a cpio archive, into a RAM file system, and executes `/init`
   as **process 1**.
5. **PID 1** (normally systemd) mounts the real root file system and starts services. systemd
   treats this as a graph problem: it computes a *transaction* of jobs from dependencies and runs
   as many in parallel as the ordering rules allow.

Analogy: a building opening in the morning. The night guard (firmware) turns on the power and checks
the doors. The receptionist (bootloader) hands the manager (kernel) the keys and a note (command
line). The manager sets up the offices (initcalls) and opens a box of starter supplies (initramfs).
Then the office manager (PID 1) gets each team going, many at once, as long as no team needs another
to finish first.

```mermaid
flowchart TD
    rv["CPU reset<br/>executes at 0xFFFFFFF0"] --> fw{"firmware"}
    fw -->|"legacy"| bios["BIOS (SeaBIOS)<br/>16-bit, INT 13h disk calls"]
    fw -->|"modern"| uefi["UEFI (OVMF / EDK II)<br/>64-bit, drivers, FAT ESP"]
    bios --> mbr["MBR sector 0, 512 bytes<br/>GRUB boot.img"]
    mbr --> core["GRUB core.img + modules"]
    core -->|"16-bit x86 boot protocol"| setup["kernel real-mode setup<br/>arch/x86/boot/main.c"]
    uefi --> bootx["\\EFI\\BOOT\\BOOTX64.EFI on the ESP<br/>(shim, GRUB, systemd-boot)"]
    bootx --> stub["kernel EFI stub<br/>efi_pe_entry, ExitBootServices"]
    uefi -->|"no loader: kernel is the EFI app"| stub
    vmm["VMM direct boot<br/>QEMU -kernel, Firecracker, PVH"] -->|"skips firmware"| pm
    setup --> pm["compressed/head_64.S<br/>long mode, decompress"]
    stub --> pm
    pm --> sk["start_kernel then initcalls"]
    sk --> ird["unpack initramfs cpio into rootfs"]
    ird --> pid1["exec /init as PID 1<br/>(systemd, or busybox sh here)"]
```

### This VM's own boot: no firmware, no bootloader, no initramfs

```
$ cat /proc/cmdline
clocksource=kvm-clock i8042.noaux i8042.nokbd init=/sbin/init ip=169.254.0.21::169.254.0.22:...
  loglevel=1 panic=1 pci=off quiet random.trust_cpu=on reboot=k ... root=/dev/vda rw
  virtio_mmio.device=4K@0xc0001000:6 ... virtio_mmio.device=4K@0xc0004000:9
$ ls /sys/firmware                -> acpi memmap          (no efi, no dmi)
$ ls /sys/firmware/acpi/tables    -> APIC DSDT FACP MCFG data dynamic
$ cat /sys/firmware/memmap/*/type | sort | uniq -c   -> 2 Reserved, 2 System RAM
$ cat /proc/1/comm                -> systemd
$ ps -o args -p 1                 -> /lib/systemd/systemd --system --deserialize=29
$ systemd-analyze
Startup finished in 406ms (kernel) + 1.273s (userspace) = 1.680s
graphical.target reached after 1.261s in userspace.
$ systemctl show -p FirmwareTimestampMonotonic -p LoaderTimestampMonotonic -p InitRDTimestampMonotonic \
                 -p UserspaceTimestampMonotonic
FirmwareTimestampMonotonic=0  LoaderTimestampMonotonic=0  InitRDTimestampMonotonic=0
UserspaceTimestampMonotonic=406765
```

What this shows:

- **No firmware ran.** Firecracker loads the kernel ELF straight into guest memory and jumps to it
  ([15-containers.md](15-containers.md), section 7). The command line names each device directly
  (`virtio_mmio.device=4K@0xc0001000:6`), because there is no PCI bus to scan (`pci=off`).
  There is no `/sys/firmware/efi` and no DMI (SMBIOS) table. The VMM writes a tiny ACPI table set
  (4 tables) and an e820 memory map with 4 entries.
- **No initramfs.** The `root=/dev/vda` disk is mounted by the kernel itself, and
  `InitRDTimestampMonotonic=0`.
- **systemd is PID 1.** The kernel handed over to it **406.8 ms** after the kernel's time zero. That
  is `UserspaceTimestampMonotonic`. systemd reads its own `CLOCK_MONOTONIC` at startup, and the
  kernel starts that clock at 0. The `--deserialize=29` argument shows that PID 1 has re-executed
  itself since boot (`systemctl daemon-reexec`) and read its state back from fd 29.
- **The first dmesg lines are gone.** The kernel log ring buffer holds 2,049 lines. All of them are
  `clock pairing hypercall ret 18446744073709551521` (that is -95, `EOPNOTSUPP`), printed every 4 s.
  So the boot messages have scrolled out, and the journal has no older boot either.
  `KernelTimestamp` says the kernel started on 2026-11-01, but the journal begins on 2026-11-03,
  and dmesg contains `random: crng reseeded due to virtual machine fork`. This VM was resumed from
  a snapshot, so "uptime" (42,104 s) is not time since power-on.
  Below I boot the same kind of kernel under QEMU, so every early line can be seen.

## 1. Power-on: the reset vector, real mode, BIOS and UEFI

After reset, an x86 CPU is in **real mode**. It acts like a 1978 8086: 16-bit registers, addresses
formed as `segment * 16 + offset`, no memory protection. Its first instruction comes from physical
address **0xFFFFFFF0**, 16 bytes below 4 GiB. The chipset maps the top of the firmware flash chip
there. Those 16 bytes hold a jump into the rest of the firmware. (From the Intel SDM, vol. 3,
"Processor Initialization", from memory. The bytes below are measured.)

### Experiment: the last 16 bytes of each firmware image

```
$ tail -c 16 /usr/share/seabios/bios-256k.bin | xxd
00000000: ea5b e000 f030 362f 3233 2f39 3900 fc00  .[...06/23/99...
$ objdump -D -b binary -m i8086 ...  ->  ea 5b e0 00 f0    ljmp $0xf000,$0xe05b
$ tail -c 32 /usr/share/OVMF/OVMF_CODE_4M.fd | xxd
00000000: 0000 0000 5654 4600 9090 e95b ff90 9090  ....VTF....[....
```

| image | size | bytes at 0xFFFFFFF0 | meaning |
|---|---|---|---|
| SeaBIOS 1.16.2 | 256 KiB | `EA 5B E0 00 F0` | far jump to `F000:E05B`, the same address the 1981 IBM PC BIOS used. Then the ASCII BIOS date `06/23/99` |
| OVMF (UEFI) | 3.5 MiB code | `90 90 E9 5B FF` | two NOPs, then a near jump back 165 bytes into the "Volume Top File" (`VTF`), the start of EDK II's SEC phase |

**BIOS** never leaves 16-bit mode for its own interfaces. It finds a disk, reads its first 512-byte
sector (the **MBR**) to address 0x7C00, checks for the signature `55 AA` at bytes 510-511, and jumps
there. All disk I/O goes through software interrupt `INT 13h`. GRUB's own MBR program is exactly
one sector: `/usr/lib/grub/i386-pc/boot.img` is 512 bytes and ends in `55aa`.

**UEFI** (spec chapter 2) is a small operating system of its own. Its phases are SEC (find RAM),
PEI (initialise memory), DXE (load drivers, about 130 of them in OVMF) and BDS (choose a boot
option). It runs in 64-bit long mode with identity paging. It reads **FAT file systems**: the
**EFI System Partition (ESP)**, a FAT32 partition with GPT type `C12A7328-...` (spec 13.3). It
runs **PE/COFF executables**, the Windows `.exe` format, with subsystem 10 = "EFI application".
Programs call firmware through tables of function pointers:

- **Boot services** (spec chapter 7): memory allocation, protocols (drivers), `LoadImage`,
  `StartImage`. They exist only until the OS calls `ExitBootServices()` (7.4.6). After that, the
  firmware's drivers stop and the OS owns the hardware.
- **Runtime services** (chapter 8): `GetVariable`/`SetVariable` (NVRAM), `GetTime`,
  `ResetSystem`. They stay callable after the OS has started. Linux uses them for
  `/sys/firmware/efi/efivars` and for `efibootmgr`.

### Experiment: a UEFI "hello" application under OVMF

A 13-line C program using gnu-efi, built with `gcc -fpic -fshort-wchar -mno-red-zone`, linked with
`elf_x86_64_efi.lds`, then converted with `objcopy --target efi-app-x86_64 --subsystem=10`:

```c
EFI_STATUS EFIAPI efi_main(EFI_HANDLE image, EFI_SYSTEM_TABLE *st) {
    InitializeLib(image, st);
    Print(L"hello from a UEFI application\r\n");
    Print(L"firmware: %s rev %x, UEFI %d.%d\r\n", st->FirmwareVendor, st->FirmwareRevision,
          st->Hdr.Revision >> 16, st->Hdr.Revision & 0xffff);
    UINTN size = 0, key, dsz; UINT32 dver;
    uefi_call_wrapper(st->BootServices->GetMemoryMap, 5, &size, NULL, &key, &dsz, &dver);
    Print(L"memory map: %d bytes, %d descriptors of %d bytes, map key %d\r\n", size, size/dsz, dsz, key);
    Print(L"config tables: %d\r\n", st->NumberOfTableEntries);
    uefi_call_wrapper(st->RuntimeServices->ResetSystem, 4, EfiResetShutdown, EFI_SUCCESS, 0, NULL);
}
```

`file hello.efi` says `PE32+ executable (EFI application) x86-64`, 49,271 bytes, entry point RVA
`0x3000`. I copied it to `\EFI\BOOT\BOOTX64.EFI` on an 8 MB FAT image (`mformat`, `mcopy` from
mtools). That path is the "removable media" default the firmware tries when no boot entry
matches. Then I ran `qemu-system-x86_64 -M q35 -drive if=pflash,...OVMF_CODE_4M.fd -drive
if=virtio,file=hesp.img`:

```
BdsDxe: failed to load Boot0001 "UEFI QEMU DVD-ROM QM00005 " ...: Not Found
BdsDxe: loading Boot0002 "UEFI Non-Block Boot Device" from PciRoot(0x0)/Pci(0x2,0x0)
BdsDxe: starting Boot0002 "UEFI Non-Block Boot Device" from PciRoot(0x0)/Pci(0x2,0x0)
hello from a UEFI application
firmware: EDK II rev 10000, UEFI 2.70
memory map: 6240 bytes, 130 descriptors of 48 bytes, map key 2111
config tables: 11
```

The program then called the runtime service `ResetSystem(EfiResetShutdown)`, and QEMU exited.
OVMF needed **2.83 s of QEMU CPU time** before it printed its first byte to the serial port.
SeaBIOS needed **0.06 s**. Under TCG every firmware instruction is translated (see
[38-qemu-kvm.md](38-qemu-kvm.md) section 5), so UEFI's size shows up directly as time.

### Secure Boot: a chain of signatures

With **Secure Boot** on, the firmware runs only PE images whose Authenticode signature chains to a
certificate in the `db` variable, and whose hash is not in `dbx` (spec chapter 32). The key that
signs `db` updates is the KEK, and the platform owner's key is the PK. PCs ship with
Microsoft's keys. Linux distributions therefore use **shim**: a small loader signed by Microsoft's
"UEFI CA" that contains the distribution's own CA certificate. shim verifies GRUB against that
certificate. GRUB then asks shim to verify the kernel, and the kernel verifies modules. Each link
checks the next one.

### Experiment: unsigned loader refused, signed chain accepted

OVMF has a Secure Boot build (`OVMF_CODE_4M.secboot.fd`, which needs `-M q35,smm=on` and
`-global driver=cfi.pflash01,property=secure,value=on`) and a variable store with Microsoft keys
enrolled (`OVMF_VARS_4M.ms.fd`). First the ESP with **unsigned** systemd-boot:

```
BdsDxe: loading Boot0002 "UEFI Non-Block Boot Device" from PciRoot(0x0)/Pci(0x2,0x0)
BdsDxe: failed to load Boot0002 "UEFI Non-Block Boot Device" ...: Access Denied
BdsDxe: failed to start Boot0003 "EFI Internal Shell" ...: Security Violation
BdsDxe: No bootable option or device was found.
```

Even OVMF's own built-in UEFI shell is refused. Then an ESP with Debian's signed chain, taken from
`apt-get download shim-signed grub-efi-amd64-signed` with no install:
`\EFI\BOOT\BOOTX64.EFI` = `shimx64.efi.signed`, `\EFI\BOOT\grubx64.efi` =
`grubx64.efi.signed`, plus the Debian-signed kernel:

```
Welcome to GRUB!
GRUB (signed, via shim): loading kernel
EFI stub: UEFI Secure Boot is enabled.
[    0.000000] Kernel is locked down from EFI Secure Boot; see man kernel_lockdown.7
[    0.000000] secureboot: Secure boot enabled
[    2.503956] integrity: Loaded X.509 cert 'Microsoft Corporation UEFI CA 2011: 13adbf43...'
[    2.636650] integrity: Loaded X.509 cert 'Debian Secure Boot CA: 6ccece7e...'
[    4.004689] Run /init as init process
EFIVAR SecureBoot 0600000001          <- read by my /init from efivarfs: attributes 6, value 1
```

The kernel also turned on **lockdown** (no `/dev/mem`, no unsigned modules, no hibernation). The
"Debian Secure Boot CA" certificate reached the kernel's keyring from shim, through a runtime
variable (`MokListRT`, from memory). The first try used 256 MB of guest RAM and failed after the
signature checks passed: `EFI stub: ERROR: Failed to decompress kernel`, then GRUB's own
`cannot allocate kernel buffer`. With 512 MB it booted. My inference: the SMM build of OVMF
reserves more memory, and there was no free 16 MiB-aligned region left for the decompressed
kernel.

## 2. Bootloaders: GRUB, systemd-boot, and the boot entries

**GRUB on BIOS** has to fit into tiny spaces, so it comes in stages:

| stage | file (Debian, `/usr/lib/grub/i386-pc/`) | size | where it lives | job |
|---|---|---|---|---|
| 1 | `boot.img` | 512 B | MBR, sector 0 | load the first sector of core.img with INT 13h |
| 1.5 | `diskboot.img` + `kernel.img` + a few modules = `core.img` | 512 B + 30 KB + modules | the gap after the MBR, or a BIOS-boot GPT partition | switch to 32-bit protected mode, read the file system |
| 2 | `normal.mod`, `linux.mod` and 273 other `.mod` files | 115 KB, 13 KB, ... | `/boot/grub/i386-pc/` on a real file system | read `grub.cfg`, show the menu, load the kernel and initrd |

On CD-ROMs (El Torito) the first stage is `cdboot.img` (2 KB). My test ISO from `grub-mkrescue`
carries two El Torito boot images: `/boot/grub/i386-pc/eltorito.img` for BIOS, and a FAT image
`/efi.img` for UEFI (from `xorriso -report_el_torito`).

**GRUB on UEFI** is one PE file (`grubx64.efi`, 4.2 MB for Debian's signed monolithic build). It
uses firmware services instead of INT 13h. **systemd-boot** is much smaller (140,891 bytes here). It
has no file-system drivers of its own: it reads the ESP through the firmware, takes entries from
`/loader/entries/*.conf`, and starts the kernel with `LoadImage`/`StartImage`. The kernel is
just another EFI application. My whole configuration was two files:

```
# /loader/loader.conf                 # /loader/entries/linux.conf
default linux.conf                    title Debian test
timeout 0                             linux /vmlinuz
                                      initrd /initrd.gz
                                      options console=ttyS0 printk.time=1 initcall_debug ...
```

The firmware's own boot menu is a set of NVRAM variables: `BootOrder` and `Boot####` (spec 3.1). I
read them from inside the booted guest with efivarfs. The Debian config has `CONFIG_EFIVAR_FS=m` and
`CONFIG_EFI_DISABLE_RUNTIME=y`, so I had to add `efi=runtime` and `insmod efivarfs.ko` in my
`/init`. Without them the mount failed with `Operation not supported`.

| variable (efivarfs) | first 4 bytes = attributes | value, decoded |
|---|---|---|
| `BootOrder` | `07` (non-volatile, boot, runtime) | `0000 0001 0002 0003` |
| `Boot0000` | 07 | `UiApp` (setup menu) |
| `Boot0001` | 07 | `UEFI QEMU DVD-ROM QM00005` |
| `Boot0002` | 07 | `UEFI Non-Block Boot Device` (my virtio ESP) |
| `Boot0003` | 07 | `EFI Internal Shell` |
| `BootCurrent` | `06` (volatile) | `0002` |
| `SecureBoot` / `SetupMode` | 06 | `00` / `01` (no platform key enrolled) |
| `LoaderInfo` | 06 | `systemd-boot 252.39-1...` (UTF-16) |
| `LoaderEntrySelected` | 06 | `linux.conf` |
| `LoaderFirmwareInfo` | 06 | `EDK II 1.00` |

The `Loader*` variables follow systemd's Boot Loader Interface. They tell the OS which loader and
entry were used. systemd's `manager.c:983` reads `LoaderTimeInitUSec`/`LoaderTimeExecUSec` to
fill in the "firmware" and "loader" parts of `systemd-analyze`. systemd-boot did **not** set those
two time variables in my runs, and I didn't find out why. My guess is that it couldn't measure the
TSC frequency under TCG.

### Experiment: what each path costs, to `/init`

The same kernel and the same 1 MB busybox initramfs were booted 7 ways, 3 rounds, interleaved. A
Python wrapper (`run.py`) timestamps each serial line and reads QEMU's CPU time when a marker
appears. `/init` prints `INIT-UP <uptime>` and powers off. Kernel options:
`console=ttyS0 printk.time=1 initcall_debug loglevel=8 panic=-1 efi=runtime`, 256 MB RAM.

| path | QEMU CPU to first serial byte | CPU to `Linux version` | CPU to `/init` (median, range) | wall to `/init` (median, range) | max RSS |
|---|---|---|---|---|---|
| SeaBIOS, `-kernel` (QEMU's linuxboot option ROM), `-M pc` | 0.06 s | 1.13 s | **3.55** (3.36-3.89) | 15.5 (7.3-17.7) s | 218-224 MB |
| SeaBIOS, `-kernel`, `-M q35` | 0.06 | 0.97 | **3.57** (3.38-3.73) | 16.4 (7.1-20.9) | 212-220 MB |
| SeaBIOS → GRUB from ISO, `-M pc` | 0.06 | 3.54 | **5.87** (5.41-6.11) | 26.4 (12.6-46.6) | 235-245 MB |
| OVMF, `-kernel` (kernel as EFI app) | 2.87 | 3.97 | **6.71** (6.02-6.72) | 26.4 (14.5-27.7) | 280-284 MB |
| OVMF → systemd-boot from ESP | 2.95 | 4.31 | **6.82** (6.59-6.99) | 20.4 (13.7-25.8) | 263-269 MB |
| OVMF → GRUB from ISO | 2.86 | 4.34 | **6.73** (6.63-6.87) | 20.7 (14.8-29.9) | 260-262 MB |
| no firmware: `-M microvm`, PVH entry of uncompressed `vmlinux` | (none) | 0.25 | **2.44** (2.27-2.50) | 5.8 (4.7-11.1) | 212 MB |
| OVMF Secure Boot → shim → GRUB, 512 MB, SMM (1 run) | 2.81 | 6.64 | 9.01 | 18.7 | 330 MB |

```mermaid
xychart-beta
    title "QEMU CPU seconds to /init (median of 3)"
    x-axis ["microvm PVH", "BIOS -kernel", "BIOS GRUB", "UEFI -kernel", "UEFI sd-boot", "UEFI GRUB"]
    y-axis "CPU seconds" 0 --> 8
    bar [2.44, 3.55, 5.87, 6.71, 6.82, 6.73]
```

What the numbers say, under TCG:

- The **kernel's own part** (from `Linux version` to `/init`) is about the same everywhere:
  2.2-2.8 CPU s.
- **UEFI firmware** costs about 2.9 CPU s before it prints anything, against 0.06 s for SeaBIOS.
  After that, choosing systemd-boot, GRUB or no loader at all changes little (±0.1 s).
- **GRUB on BIOS** adds 2.4 s. It reads the 12 MB kernel from an emulated IDE CD-ROM through
  16-bit `INT 13h` calls. With UEFI, GRUB reads it through firmware drivers, and the cost hides
  inside the 2.9 s.
- Wall time is 2-5x the CPU time and varies 2-3x. That is other workloads on the same vCPU, which
  is why I compare CPU time.

On real hardware with KVM the proportions differ. Firmware there spends seconds in memory training
and device probing, not in instruction translation. I did not measure that.

## 3. The kernel file: a boot sector, a PE executable and a payload in one

`/boot/vmlinuz` (a **bzImage**, "big zImage") is three things at once.
`arch/x86/boot/header.S` makes it so:

```
header.S:45   .word IMAGE_DOS_SIGNATURE     # "MZ": a DOS/PE executable, so UEFI can run it
header.S:52   .long pe_header               # offset 0x3c -> PE header at 0x40
header.S:53   pe_header: ... IMAGE_SUBSYSTEM_EFI_APPLICATION, AddressOfEntryPoint = setup_size + ZO_efi_pe_entry
header.S:234  hdr: .byte setup_sects - 1    # offset 0x1f1: the x86 boot protocol header starts
header.S:241  boot_flag: .word 0xAA55       # offset 0x1fe: looks like a boot sector
header.S:246  _start: .byte 0xeb, start_of_setup-1f   # offset 0x200: 16-bit entry, a 2-byte jump
header.S:256  .ascii "HdrS"; .word 0x020f   # protocol version 2.15
```

The **x86 boot protocol** (`Documentation/arch/x86/boot.rst`, "The Real-Mode Kernel Header") is a
contract between bootloader and kernel. The header sits at fixed offsets in the file. The loader
reads some fields (how big the setup code is, where the kernel wants to go) and writes others
(where it put the initrd, the address of the command line, its own loader type).

### Experiment: parse the header of the Debian kernel

A 15-line Python `struct` script, reading the offsets from boot.rst:

| offset | field | value in `vmlinuz-6.12.113+deb12-rt-amd64` |
|---|---|---|
| 0x000 | DOS magic | `MZ`, PE header at 0x40 = `PE\0\0` |
| 0x1f1 | `setup_sects` | 39 → real-mode setup is (39+1)·512 = 20,480 bytes |
| 0x202 | `header` | `HdrS` |
| 0x206 | `version` | `0x020f` (2.15) |
| 0x236 | `xloadflags` | `0x7f`: 64-bit entry, may load above 4 GiB, EFI handover 32+64, EFI kexec, 5-level paging |
| 0x248 / 0x24c | `payload_offset` / `payload_length` | 716 / 11,764,885 bytes, starting with `28 b5 2f fd` (zstd magic) |
| 0x258 | `pref_address` | `0x1000000` (16 MiB) |
| 0x260 | `init_size` | 58,642,432 bytes needed for in-place decompression |

`zstd -d` of the payload needed two fixes. The last 4 bytes are the uncompressed size, appended
by the kernel build, and zstd calls them "unsupported format". The window is also larger than
zstd's default limit, so I used `--long=31`. The result is a 57,640,468-byte ELF `vmlinux`:
4.9x larger. That ELF carries Xen notes. Note type 18, `XEN_ELFNOTE_PHYS32_ENTRY` = `0x01000a30`,
is the **PVH** entry point. A VMM can jump there in 32-bit mode with paging off and skip both
firmware and decompression. That is what QEMU's `-M microvm -kernel vmlinux` did in the table
above, and Firecracker boots its guests the same way (from Firecracker docs, not tested here).

The PVH boot did not work at first: the kernel hung after `tsc: Marking TSC unstable due to could
not calculate TSC khz`. `microvm` has no PIT or HPET to calibrate against, and `pit=on,pic=on` did
not help either. Passing `tsc_early_khz=2000000` fixed it. KVM guests normally get the TSC
frequency from a paravirtual CPUID leaf, which TCG does not provide (inference).

### The 16-bit path (BIOS loaders)

GRUB or QEMU's `linuxboot` option ROM loads the setup sectors below 1 MiB and the payload at
1 MiB, fills in the header, and jumps to `_start` in real mode. `start_of_setup` (`header.S:547`)
makes a stack, clears BSS, checks the signature `0x5a5aaa55` and calls C (`header.S:600`). Then
`arch/x86/boot/main.c:133`:

```c
void main(void) {
    copy_boot_params();      // header -> "zeropage" (struct boot_params), the kernel's input
    console_init(); init_heap();
    if (validate_cpu()) { puts("Unable to boot - please use a kernel appropriate for your CPU.\n"); die(); }
    set_bios_mode(); detect_memory();   // detect_memory: BIOS INT 15h E820 -> the memory map
    keyboard_init(); query_ist(); query_apm_bios(); query_edd();
    set_video();
    go_to_protected_mode();  // pm.c:103: disable interrupts, enable A20, load GDT/IDT,
}                            // pmjump.S: set CR0.PE, jump to code32_start (0x100000)
```

This is why real-mode code still exists in a 2026 kernel. Only here can it call BIOS interrupts to
learn the memory map (`BIOS-e820:` lines in dmesg). The serial log even shows the BIOS step:
`Probing EDD (edd=off to disable)... ok` appears before `Linux version`.

### The EFI stub path

With UEFI, the firmware (or systemd-boot or GRUB) calls the PE entry point `efi_pe_entry`
(`drivers/firmware/efi/libstub/x86-stub.c:1052`). That calls `efi_stub_entry` (`:916`). The stub
is a normal EFI application, and it does the 16-bit setup's work with firmware calls instead:

```mermaid
sequenceDiagram
    participant FW as UEFI firmware (OVMF)
    participant L as systemd-boot
    participant S as kernel EFI stub (x86-stub.c)
    participant K as decompressed kernel
    FW->>FW: SEC, PEI, DXE, BDS: read BootOrder
    FW->>L: LoadImage + StartImage BOOTX64.EFI
    L->>L: read /loader/entries/linux.conf from the ESP
    L->>FW: LoadImage(vmlinuz), install initrd LoadFile2 device path
    L->>S: StartImage: efi_pe_entry(handle, systab)
    S->>S: efi_allocate_bootparams, parse_options(cmdline)
    S->>FW: efi_random_alloc: pick a KASLR address
    S->>S: efi_decompress_kernel (zstd, in place)
    S->>FW: efi_load_initrd via LINUX_EFI_INITRD_MEDIA_GUID
    S->>FW: GetVariable SecureBoot, GOP framebuffer, PCI ROMs
    S->>FW: GetMemoryMap then ExitBootServices(map_key)
    Note over FW,S: boot services gone, only runtime services remain
    S->>K: setup_e820 from the EFI map, jmp kernel_entry with RSI = boot_params
```

The serial log line `EFI stub: Loaded initrd from LINUX_EFI_INITRD_MEDIA_GUID device path`
appeared in every UEFI run. The loader puts the initrd behind a special device path with the
`LoadFile2` protocol, and the stub pulls it from there (`x86-stub.c:996`). The older way, where
the loader puts the initrd in memory and writes `ramdisk_image`, is still supported.
`ExitBootServices` has a known race. If anything allocates memory between `GetMemoryMap` and
`ExitBootServices`, the map key no longer matches and the call fails with
`EFI_INVALID_PARAMETER`. `efi_exit_boot_services` (`efi-stub-helper.c:405`) handles this by
fetching the map again and retrying once, as the spec allows (7.4.6).

In 7.4-rc1 the stub decompresses the kernel itself (`efi_decompress_kernel`, `:838`) and jumps to
the decompressed entry (`enter_kernel`, `:901`). In older kernels the stub returned into
`compressed/head_64.S`, which did the decompression. The 6.12 kernel I ran prints the same
`EFI stub:` messages. I did not check which of the two paths 6.12 uses.

## 4. Early kernel: long mode, decompression, then the real `startup_64`

On the BIOS path, `arch/x86/boot/compressed/head_64.S` starts in 32-bit protected mode at
`startup_32` (`:82`) and has to reach 64-bit **long mode**. Long mode requires paging, so it first
builds an identity map, where virtual address = physical address:

```asm
/* Build Level 4 */  leal rva(pgtable + 0)(%ebx), %edi;  leal 0x1007(%edi), %eax;  movl %eax, 0(%edi)
/* Build Level 3 */  4 entries, each -> a level-2 page
/* Build Level 2 */  movl $0x00000183, %eax; movl $2048, %ecx   # 2048 x 2 MiB pages = first 4 GiB
movl %eax, %cr3                      # :238  page tables on
movl $MSR_EFER, %ecx; btsl $_EFER_LME, %eax   # :241  "long mode enable" in the EFER MSR
... movl %eax, %cr0                  # :274  PG + PE -> compatibility mode, then lretq into startup_64
```

`0x183` = present + writable + "huge" (2 MiB page) + global. Four level-2 pages × 512 entries × 2 MiB
= 4 GiB, mapped with only 6 pages of page tables. Then `startup_64` (`:282`, also the 64-bit entry
at offset 0x200 that 64-bit loaders use) copies the compressed kernel to the end of its buffer, so
that decompressing in place cannot overwrite the input before it is read (`:415-430`). It jumps
to the relocated copy, clears BSS, and calls `extract_kernel` (`misc.c:407`). That function:

1. `choose_random_location` → **KASLR**: random physical and virtual load addresses (`:490`).
2. `__decompress` with zstd into the output buffer (`:354`).
3. `parse_elf` (`:281`): copy each `PT_LOAD` segment of the embedded `vmlinux` ELF to its place.
   The ELF loading done here is described in [53-linkers-loaders.md](53-linkers-loaders.md).
4. `handle_relocations` (`:198`): add the KASLR offset to every absolute address listed in the
   relocation table appended to the image.

Then `jmp *%rax` to the decompressed kernel's `startup_64` in `arch/x86/kernel/head_64.S:38`. This
is a different function with the same name. It sets up a GDT and IDT, calls `__startup_64`
(`:114`) to fix up the kernel's own page tables for the address it actually runs at, loads CR3
(`:136`), and jumps to `common_startup_64` at the kernel's high virtual address
(`0xffffffff8...`). It then calls `initial_code` = `x86_64_start_kernel`
(`head64.c:222`), which resets the early page tables, clears BSS, copies `boot_params`
(`copy_bootdata`, `:194`) and calls `start_kernel()` (`:310`).

```mermaid
flowchart TD
    a["header.S _start<br/>16-bit real mode"] --> b["boot/main.c main()<br/>E820 via INT 15h, video"]
    b --> c["pmjump.S: CR0.PE = 1<br/>32-bit protected mode"]
    c --> d["compressed/head_64.S startup_32<br/>build 4 GiB identity map, EFER.LME, CR0.PG"]
    e["EFI stub efi_stub_entry<br/>already 64-bit, firmware paging"] --> g
    d --> f["compressed startup_64<br/>copy self to end of buffer"]
    f --> g["extract_kernel (misc.c)<br/>KASLR, zstd, parse_elf, relocations"]
    p["PVH entry (Xen ELF note)<br/>32-bit, no firmware"] --> h
    g --> h["kernel/head_64.S startup_64<br/>__startup_64 fixes page tables"]
    h --> i["x86_64_start_kernel (head64.c)<br/>clear BSS, copy boot_params"]
    i --> j["start_kernel() in init/main.c"]
```

### Experiment: how much of boot is "getting to C"

QEMU CPU time between the first serial byte and the `Linux version` line, which is the first
printk of `start_kernel`:

| path | CPU seconds | what runs in that window |
|---|---|---|
| SeaBIOS `-kernel` | 1.07 (1.13 - 0.06) | option ROM copies 12 MB, real-mode setup, protected mode, page tables, zstd decompression of 11.8 → 57.6 MB, ELF copy, relocations |
| microvm PVH | ~0 | nothing: `vmlinux` is already uncompressed and QEMU jumps to `PHYS32_ENTRY` |

So under TCG, decompressing and placing the kernel costs about **1 CPU second**, roughly 30% of the
kernel's whole boot. This is the trade-off for a 4.9x smaller file. Firecracker's docs recommend
an uncompressed `vmlinux` for this reason (from memory of its docs).

## 5. `start_kernel` and the initcalls

`start_kernel` (`init/main.c:1044`) is a long straight-line list. Order matters because each step
may use only what earlier steps set up. Abridged, in source order:

| step (call in `start_kernel`) | why it is here |
|---|---|
| `local_irq_disable()`, `boot_cpu_init()` | no interrupts until handlers exist |
| `pr_notice("%s", linux_banner)` | the `Linux version ...` line |
| `setup_arch(&command_line)` | x86: E820 map, memblock allocator, ACPI tables, early page tables, `Command line:` |
| `setup_per_cpu_areas()`, `parse_early_param()` | per-CPU data, `early_param()` options such as `earlyprintk` |
| `trap_init()`, `mm_core_init()` | exception handlers, then the buddy and slab allocators |
| `sched_init()` | runqueues, so `current` and scheduling exist |
| `workqueue_init_early()`, `rcu_init()` | deferred work and RCU |
| `early_irq_init()`, `tick_init()`, `timers_init()`, `hrtimers_init()`, `softirq_init()`, `timekeeping_init()`, `time_init()` | interrupts and clocks |
| `local_irq_enable()` | from here on, timer interrupts arrive |
| `console_init()` | real consoles (`printk: console [ttyS0] enabled`) |
| `calibrate_delay()` | `BogoMIPS`, skipped when the TSC frequency is known |
| `fork_init()`, `vfs_caches_init()`, `proc_root_init()`, `cgroup_init()` | processes, dentry/inode caches, /proc |
| `rest_init()` (`:738`) | `kernel_clone(kernel_init)` gets **PID 1**, then kthreadd gets PID 2. The boot thread becomes the idle task (PID 0) |

PID 1 starts life as a kernel thread running `kernel_init` (`:1611`) → `kernel_init_freeable`
(`:1703`): `do_pre_smp_initcalls()` (the "early" level), `smp_init()` (start the other CPUs),
`do_basic_setup()` → `do_initcalls()` (`:1484`), `wait_for_initramfs()`, `console_on_rootfs()`
(open `/dev/console` as fds 0, 1, 2). After that comes `free_initmem()`, which frees every
function and variable marked `__init` (`Freeing unused kernel image (initmem) memory: 4252K`).
Then `mark_readonly()` (`Write protecting the kernel read-only data`), and finally
`run_init_process()` (`:1529`) → `kernel_execve("/init", ...)`. The kernel thread turns into a
user process by exec'ing a binary. It has no parent to return to.

### Initcalls: link-time lists, run in level order

A driver writes `module_init(fn)` or `subsys_initcall(fn)`. The macro (`include/linux/init.h:274`)
puts a 4-byte relative pointer to `fn` into a section named `.initcall<level>.init`. The linker
script (`INIT_CALLS`, `vmlinux.lds.h:982`) concatenates those sections in level order and puts a
symbol between them: `__initcall0_start`, `__initcall1_start`, ... `do_initcall_level`
(`main.c:1469`) just walks the array from one symbol to the next. No registry, no list at run
time: the order comes from the linker. Within a level, the order is link order (Makefile order).
This is the same "section as an array" trick as in [53-linkers-loaders.md](53-linkers-loaders.md).

### Experiment: count and time the initcalls per level

I booted once with an `/init` that prints the boundary symbols from `/proc/kallsyms` (with
`nokaslr`). Each entry is 4 bytes, so `(next_start - start) / 4` = number of initcalls:

```
ffffffff835d4768 D __initcall_start       ffffffff835d49f8 D __initcall4_start
ffffffff835d4808 D __initcall0_start      ffffffff835d4c3c D __initcall5_start
ffffffff835d481c D __initcall1_start      ffffffff835d4d74 D __initcallrootfs_start
ffffffff835d48fc D __initcall2_start      ffffffff835d4d80 D __initcall6_start
ffffffff835d4988 D __initcall3_start      ffffffff835d50d8 D __initcall7_start
                                          ffffffff835d52f4 D __initcall_end
```

Then I matched each `initcall X returned 0 after N usecs` line from `initcall_debug` to its level,
by name, through the `__initcall__kmod_<file>__<id>_<line>_<fn><level>` symbols. This is one quiet
SeaBIOS `-kernel` run, where `Run /init` came at 4.33 s guest time:

| level | macro | count | sum of time | first / last dmesg time (s) |
|---|---|---|---|---|
| early | `early_initcall` | 40 | 24 ms | 0.84 |
| 0 | `pure_initcall` | 5 | 8 ms | 0.93 |
| 1 | `core_initcall` | 56 | 60 ms | 0.94-1.00 |
| 2 | `postcore_initcall` | 35 | 28 ms | 1.00 |
| 3 | `arch_initcall` | 28 | 8 ms | 1.03-1.04 |
| 4 | `subsys_initcall` | 145 | 562 ms | 1.04-1.61 |
| 5 | `fs_initcall` | 78 | 413 ms | 1.61-2.03 |
| rootfs | `rootfs_initcall` | 3 | 0.3 ms | 2.03 |
| 6 | `device_initcall` = `module_init` when built in | 214 | 632 ms | 2.03-2.70 |
| 7 | `late_initcall` | 135 | 914 ms | 2.70-3.62 |
| console | `console_initcall` | 4 | 0 | 0.00 (inside `console_init`) |
| **total** | | **743** | **2.65 s** | |

The sums for levels early to 3 are multiples of 4 ms. Before `clocksource: Switched to
clocksource tsc-early` (at 1.64 s) the timestamps tick with jiffies, and `CONFIG_HZ=250` gives
4 ms jiffies. Treat those small numbers as rough.

```mermaid
xychart-beta
    title "Initcall time per level (ms, one TCG run)"
    x-axis ["early", "0-3", "4 subsys", "5 fs", "6 device", "7 late"]
    y-axis "ms" 0 --> 1000
    bar [24, 104, 562, 413, 632, 914]
```

The slowest single initcalls, as the median of 4 SeaBIOS `-kernel` runs (guest wall-clock µs, which
includes time the host took the vCPU away):

| initcall | level | median | range | what it does |
|---|---|---|---|---|
| `bpf_tcp_ca_kfunc_init` | 7 | 390 ms | 223-1066 | registers BPF kfuncs. The first such call parses the kernel's BTF type data (inference from the name and 06-ebpf) |
| `acpi_init` | 4 | 366 ms | 240-408 | interprets the ACPI tables (DSDT AML) and builds the device tree |
| `load_system_certificate_list` | 7 | 362 ms | 183-737 | parses the built-in X.509 certificates for module signing |
| `jent_mod_init` | 6 | 348 ms | 253-797 | jitter entropy RNG self-test: times thousands of memory accesses, slow under TCG |
| `bpf_dummy_struct_ops_init` | 7 | 305 ms | 127-894 | BPF struct_ops registration |
| `crypto_algapi_init` | 7 | 300 ms | 111-897 | crypto self-tests |
| `inet_init` | 5 | 209 ms | 156-313 | TCP/IP stack ([41-tcp.md](41-tcp.md)) |

Under KVM most of these would take a few milliseconds. TCG makes CPU-heavy init (crypto tests,
BTF parsing, AML interpreting) stand out. To find the slow ones on a real machine, use the same
`initcall_debug` and sort the `after N usecs` values, or run
`scripts/bootgraph.pl` on the dmesg output (from memory, not run here).

## 6. The initramfs: a cpio archive unpacked into a RAM file system

The kernel needs a root file system before it can run `/init`. But the driver for the real root
disk may be a module, the disk may be encrypted, or it may be on the network. The answer is the
**initramfs**: a cpio archive that the loader puts in memory next to the kernel. The kernel unpacks
it into **rootfs**, a `ramfs`/`tmpfs` instance that is always mounted at `/`. Then it runs
`/init` from there. The archive can also be linked into the kernel image
(`CONFIG_INITRAMFS_SOURCE`, empty in Debian's config). Several archives can be concatenated,
compressed or not. Distributions put CPU microcode first, uncompressed.

### Experiment: a one-file initramfs, byte by byte

The whole user space is 13 lines of C with no libc: write a line, then call
`reboot(POWER_OFF)`. Built with `gcc -Os -static -nostdlib`, it is 8,624 bytes. The archive is
made with `echo init | cpio -o -H newc -R 0:0 > tiny.cpio` (9,216 bytes):

```
00000000: 3037 3037 3031 3030 3337 4437 3244 3030  0707010037D72D00
00000010: 3030 3831 4544 3030 3030 3030 3030 3030  0081ED0000000000
00000020: 3030 3030 3030 3030 3030 3030 3031 3641  000000000000016A
00000030: 4542 3031 3841 3030 3030 3231 4230 3030  EB018A000021B000
00000040: 3030 3030 4645 3030 3030 3030 3030 3030  0000FE0000000000
00000050: 3030 3030 3030 3030 3030 3030 3030 3030  0000000000000000
00000060: 3030 3030 3035 3030 3030 3030 3030 696e  00000500000000in
00000070: 6974 0000 7f45 4c46                      it...ELF
```

The "newc" header is 110 ASCII bytes: a 6-byte magic, then thirteen 8-digit hex numbers. No
binary integers, no endianness questions. `parse_header` (`init/initramfs.c:198`) decodes them
with `hex2bin` in exactly this order:

| bytes | field | hex | value |
|---|---|---|---|
| 0-5 | magic | `070701` | newc (`070702` = newc with checksum) |
| 6-13 | ino | `0037D72D` | 3,659,565 (the host inode, unused) |
| 14-21 | mode | `000081ED` | 0100755: regular file, rwxr-xr-x |
| 22-29 | uid | `00000000` | 0 (`-R 0:0`; without it, my uid `3E8` = 1000 was stored) |
| 30-37 | gid | `00000000` | 0 |
| 38-45 | nlink | `00000001` | 1 |
| 46-53 | mtime | `6AEB018A` | 1,793,786,250 (2026-11-04) |
| 54-61 | filesize | `000021B0` | 8,624 |
| 62-77 | devmajor, devminor | `000000FE` `00000000` | host device 254:0 (unused) |
| 78-93 | rdevmajor, rdevminor | `0` `0` | only for device nodes |
| 94-101 | namesize | `00000005` | `init` + NUL |
| 102-109 | check | `00000000` | checksum, 0 for `070701` |
| 110-114 | name | `init\0` | then 1 byte padding to a 4-byte boundary |
| 116 | data | `7F 45 4C 46` | the ELF file, 8,624 bytes, padded to 4 |

The archive ends with an entry named `TRAILER!!!` at offset 8,740. cpio pads the file to 512-byte
blocks (9,216), and the kernel skips zero bytes between archives (`unpack_to_rootfs`, `:521`:
`if (!*buf) { buf++; ... continue; }`).

Booted with `-initrd tiny.cpio`:

```
[    1.615730] Trying to unpack rootfs image as initramfs...
[    1.638332] Freeing initrd memory: 12K
[    3.542419] Run /init as init process
hello from a 1-file initramfs, pid 1
[    3.579919] reboot: Power down
```

### The unpacker is a state machine

`unpack_to_rootfs` (`initramfs.c:521`) checks the first bytes: `'0'` means a raw cpio, anything
else is passed to `decompress_method()` to find gzip/zstd/xz. The decompressor calls
`flush_buffer` with output chunks. Those chunks feed a byte-driven state machine (`:226`, the
`actions[]` table at `:464`). It never needs the whole archive in memory, and a header may arrive
split across two decompressor chunks:

```mermaid
stateDiagram-v2
    [*] --> Start
    Start --> GotHeader: read_into 110 bytes
    GotHeader --> GotName: do_header parses 13 hex fields, collect namesize bytes
    GotHeader --> SkipIt: bad entry
    GotName --> CopyFile: regular file, filp_open plus vfs_truncate
    GotName --> GotSymlink: symlink, collect target
    GotName --> SkipIt: dir via init_mkdir, node via init_mknod
    GotName --> Reset: name is TRAILER!!!
    CopyFile --> SkipIt: wrote body_len bytes
    GotSymlink --> SkipIt: init_symlink
    SkipIt --> Reset: skipped padding
    Reset --> Start: next header at 4-byte boundary
```

Unpacking is **asynchronous**. `populate_rootfs` is the `rootfs_initcall` (`:790-799`). It only
schedules `do_populate_rootfs` on an async worker and returns. In my log it returned after 253 µs,
while the unpack itself ran from 2.10 s to 2.32 s (1 MB gzip busybox archive). Level-6 device
initcalls run in the meantime. Code that needs files calls `wait_for_initramfs()`: for example
`kernel_init_freeable` before opening `/dev/console`, and the firmware loader.

Then `/init` is found like this (`main.c:1744`, `:1647-1681`). If `/init` (or `rdinit=`) exists
in rootfs, run it. Otherwise call `prepare_namespace()` to mount `root=` (this VM's case), then try
`init=`, then `/sbin/init`, `/etc/init`, `/bin/init`, `/bin/sh`, and finally panic with `No
working init found`.

### Experiment: what a real initramfs contains

Debian's `/boot/initrd.img-6.12.113+deb12-rt-amd64` (made by `initramfs-tools`) starts with
`28 b5 2f fd`. It is a single zstd stream with no uncompressed microcode prefix, because this VM
has no microcode package.

| | value |
|---|---|
| compressed size | 35,369,184 bytes |
| uncompressed cpio | 162,281,472 bytes (4.6x) |
| entries | 1,484 |
| kernel modules (`.ko`) | 783 |

Its `/init` is a 330-line shell script. It mounts `/proc`, `/sys` and `/dev`, loads modules,
finds and mounts the real root at `/root` (`maybe_break mount`, `mountroot`, `bottom`), then
`exec run-init ${rootmnt} ${init}` (line 331). `run-init` deletes everything in rootfs (to free
the RAM), `chroot`s into the real root and execs `/sbin/init`. PID stays 1 throughout.

## 7. PID 1: systemd's units, jobs and transactions

PID 1 has special duties. It reaps orphaned processes ([56-terminals-ptys-shells.md](56-terminals-ptys-shells.md)),
it cannot be killed by signals it has not set a handler for, and if it exits the kernel panics.
systemd adds a dependency engine on top. Everything it manages is a **unit**: `.service`,
`.socket`, `.mount`, `.target` (a named sync point, like `multi-user.target`) and so on. The boot
goal is the **default target**. `do_queue_default_job` (`src/core/main.c:2861`) loads
`default.target`, or `initrd.target` inside an initramfs, or falls back to `rescue.target`. It
then calls `manager_add_job(m, JOB_START, target, JOB_ISOLATE, ...)`.

Two kinds of relation between units are independent of each other. This is the most misunderstood
part of systemd:

| kind | directives | meaning |
|---|---|---|
| **requirement** | `Wants=`, `Requires=`, `Requisite=`, `BindsTo=`, `Conflicts=` | "when you start A, also start (or stop) B". Says nothing about *when* |
| **ordering** | `After=`, `Before=` | "if both are being started, A waits for B". Starts nothing by itself |

In source, each dependency type is a bit set of **atoms** (`unit-dependency-atom.c:6`).
`Requires` = `PULL_IN_START | RETROACTIVE_START_REPLACE | ...`, `Wants` =
`PULL_IN_START_IGNORED | ...` (the failure is ignored), and `After` = only `UNIT_ATOM_AFTER`.

### Transactions

`manager_add_job` builds a **transaction**. `transaction_add_job_and_dependencies`
(`transaction.c:1034`) adds a job for the anchor unit, then walks dependencies recursively. Each
`PULL_IN_START` atom adds a `JOB_START` marked `TRANSACTION_MATTERS`. `PULL_IN_START_IGNORED`
(Wants) adds one without that flag, and `PULL_IN_STOP` (Conflicts) adds `JOB_STOP` jobs. Then
`transaction_activate` (`:804`) checks and simplifies the graph in ten numbered steps:

```mermaid
flowchart TD
    s0["manager_add_job(START, default.target)"] --> s1["add_job_and_dependencies<br/>recursive: Requires, Wants, Conflicts"]
    s1 --> s2["1 find jobs that matter to the anchor"]
    s2 --> s3["2 minimize impact: keep running units running"]
    s3 --> s4["3 drop redundant jobs"]
    s4 --> s5["4 garbage-collect unreachable jobs"]
    s5 --> s6{"5 verify_order: DFS over After/Before"}
    s6 -->|"cycle found"| s7["delete a job that does not matter<br/>to the anchor, then retry"]
    s7 --> s5
    s6 -->|"acyclic"| s8["6-7 merge jobs on the same unit<br/>(start + verify = start)"]
    s8 --> s9["8 drop redundant again, 9 is it destructive?"]
    s9 --> s10["10 transaction_apply: install jobs<br/>into m->jobs and the run queue"]
```

At run time, `job_is_runnable` (`job.c:533`) is the whole scheduler. A start job may run unless some
unit it is `After=` has a job still pending. Jobs with no ordering between them are all runnable at
once, so systemd forks them back to back. That is the **parallel startup**: concurrency is the
default, and only ordering edges remove it.

### Experiment: Wants vs Requires, with and without After

Run on this VM's real PID 1 (systemd 252), with throw-away units in `/run/systemd/system`
(deleted afterwards). `a` sleeps 2 s and succeeds, `fail` sleeps 1 s and exits 1. A target
`Wants=` units `b`, `c`, `d` and `e`:

| unit | relation | started at (ms) | result |
|---|---|---|---|
| `a` | (pulled in) | 0 | active at 2,018 |
| `fail` | (pulled in) | 2 | **failed** at 1,003 |
| `b` | `Wants=a` | 1 | active at 13: did not wait for `a` |
| `c` | `Wants=a`, `After=a` | **2,029** | active at 2,031: waited for `a` |
| `d` | `Requires=fail` | 2 | **active** at 11: started in parallel, before `fail` failed |
| `e` | `Requires=fail`, `After=fail` | never | `Job bootdemo-e.service/start failed with result 'dependency'` at 1,003 |
| target | | | `Reached target` at 2,031 |

(Times are from `ExecMainStartTimestampMonotonic`/`ActiveEnterTimestampMonotonic` and the
journal, relative to the first start. `systemctl list-jobs` 0.3 s in showed `e` and `c`
`waiting`, `fail` and `a` `running`.)

```mermaid
gantt
    title bootdemo.target on systemd 252 (ms)
    dateFormat x
    axisFormat %S.%L s
    section no After
    a sleep 2      :0, 2018
    b Wants a      :1, 13
    d Requires fail :2, 11
    fail exit 1    :crit, 2, 1003
    section After
    c Wants+After a      :2029, 2031
    e Requires+After fail :crit, 2, 1003
```

`d` shows that `Requires=` without `After=` gives almost no protection. `d` was already running,
and here already finished, when its requirement failed. A plain `Requires=` failure would also stop
`d` later, through `PROPAGATE_STOP` on the reverse `RequiredBy` atom, but only if `fail` gets
stopped. This is why unit files nearly always pair `Requires=X` with `After=X`.

**Ordering cycles.** `x` has `Wants=y` and `After=y`, and `y` has `After=x`. `systemctl start x`
returned success and logged:

```
bootdemo-y.service: Found ordering cycle on bootdemo-x.service/start
bootdemo-y.service: Found dependency on bootdemo-y.service/start
bootdemo-y.service: Job bootdemo-y.service/start deleted to break ordering cycle starting with bootdemo-y.service/start
Starting bootdemo-x.service - bootdemo cycle X...
```

That is `transaction_verify_order_one` (`transaction.c:412`). The DFS finds the back edge, walks
back along its `marker` pointers, and deletes the first job that does not "matter to the anchor".
`y` was only *wanted*, so it was dropped. Had it been required, the whole transaction would have
failed with "unfixable cyclic ordering dependency". During a real boot this silently drops units,
which is why `systemd-analyze verify` warns about cycles. It did here too, offline:
`systemd-analyze verify bootdemo-x.service` printed the same three lines without starting anything.

### Socket activation

A `.socket` unit makes **PID 1 itself** create the listening socket. When the first connection
arrives, `socket_dispatch_io` (`socket.c:3197`) → `socket_enter_running` (`:2446`) queues a start
job for the matching service (`Accept=no`). The new process gets the listening socket as **fd 3**,
with `LISTEN_FDS=1` and `LISTEN_PID=<its pid>` in its environment (`exec-invoke.c:2244-2263`). Two
things follow. Clients can connect before the server runs, because the kernel queues the
connection in the socket's backlog. And services that talk over sockets need no ordering between
them, since everything listens before anything starts. That is the second source of boot
parallelism.

```mermaid
sequenceDiagram
    participant C as client
    participant K as kernel socket 127.0.0.1:7777
    participant P as systemd PID 1
    participant S as bootdemo-echo.service
    P->>K: socket, bind, listen (at socket start)
    C->>K: connect: SYN queued in the backlog
    K-->>P: epoll: EPOLLIN on the listening fd
    P->>P: socket_dispatch_io, manager_add_job(START, service)
    P->>S: fork, exec with fd 3 = listening socket, LISTEN_FDS=1
    S->>K: accept() on fd 3
    S->>C: "served by pid N"
    C->>K: later connections go straight to S
```

### Experiment: a socket-activated Python server

```ini
# bootdemo-echo.socket                 # bootdemo-echo.service
[Socket]                               [Service]
ListenStream=127.0.0.1:7777            ExecStart=/usr/bin/python3 -I /run/bootdemo-server.py
```

The server does `s = socket.socket(fileno=3)` and loops on `accept()`. After `systemctl start
bootdemo-echo.socket`, `ss -ltnp` showed the port owned by `systemd, pid=1, fd=43`, and the
service was `inactive`. The server logged `got fd 3 = ('127.0.0.1', 7777) LISTEN_FDS= 1
LISTEN_PID= 1521016 my pid 1521016`. Connection times, measured as `connect` + first `recv`:

| connection | time |
|---|---|
| very first (cold Python, cold page cache) | 379 ms |
| cold, after `systemctl stop` of the service (4 rounds) | 41.6, 56.9, 60.7, 54.5 ms |
| warm, service already running | 0.1-2.9 ms |
| 5th stop/start within 10 s | `Connection reset by peer` |

The last row is systemd's start rate limit: `StartLimitBurst=5` per `StartLimitIntervalUSec=10s`.
The journal says `Start request repeated too quickly`, then `bootdemo-echo.socket: Failed with
result 'service-start-limit-hit'`. The socket unit gave up and closed the port. So the "lazy start"
price is about 50 ms of Python startup on the first request, and a crash-looping service takes its
socket down with it.

## 8. Measuring a boot

| tool | what it measures | where the numbers come from |
|---|---|---|
| `printk.time=1` (dmesg timestamps) | kernel time since `start_kernel`'s clock zero | `local_clock()`. Before the TSC is calibrated it is jiffies (4 ms steps here) |
| `initcall_debug` | each initcall's duration | `do_one_initcall` brackets the call with `ktime_get()` (enabled by `initcall_debug_enable`, `main.c:1374`) |
| `systemd-analyze` | firmware + loader + kernel + initrd + userspace | firmware and loader from the EFI `LoaderTime*` variables (`manager.c:983`). Kernel = monotonic time when PID 1 started. userspace = until the default target is reached |
| `systemd-analyze blame` / `critical-chain` | per-unit start time / the chain of `After=` edges that determined when the target was reached | the timestamps PID 1 stores per unit. They need systemd as PID 1, because they read live state over D-Bus |
| `systemd-analyze verify` / `dot` | offline: load units, check dependencies and cycles / print the graph | no running manager needed |

This VM's `critical-chain` shows a chain of targets with almost no work on it, because the
services that took longest are not on the path to `graphical.target`:

```
graphical.target @1.261s
└─multi-user.target @1.261s
  └─getty.target @1.261s
    └─getty@tty1.service @1.261s
      └─systemd-user-sessions.service @1.245s +9ms
        └─remote-fs.target @1.240s
          └─remote-fs-pre.target @1.240s
            └─nfs-client.target @1.240s
$ systemd-analyze blame | head -4
1.074s fstrim.service
 722ms amp-headless-env.service
 643ms amp-headless.service
 372ms apt-daily.service
```

`fstrim.service` took 1.07 s but ran in parallel with everything else, so it did not delay
`graphical.target`. `blame` shows work, and `critical-chain` shows waiting. In my QEMU guests
`/init` was busybox, not systemd, so these tools could not be used there. The task allowed a
small systemd-based guest image if it booted within about 10 minutes. I chose not to: each busybox
boot already took 6-30 s of wall time on the shared vCPU, and the VM's own systemd gave real data.

Compare with the TCG guests above. Under QEMU without KVM, the same kind of Debian kernel needed
4-9 s of guest time to reach `/init`. On Firecracker with KVM, a 6.1 kernel with no initramfs
needed 0.41 s. These are different kernels and configs, so this is not a controlled comparison.
It still shows the scale: Firecracker skips firmware (0 ms), the bootloader (0 ms) and the
initramfs (0 ms), and the only boot phases left are the kernel and systemd.

## Things that make booting Linux special

- **Every layer still has a compatibility stub for the one below.** The 2026 kernel image begins with
  `MZ` (DOS), keeps a fake boot-sector signature at 0x1FE, and has a 16-bit entry point at 0x200
  so BIOS loaders still work. At the same time it is a valid PE32+ EFI application.
- **The kernel is its own bootloader on UEFI.** The EFI stub turns firmware memory maps into E820
  tables and calls `ExitBootServices`. Then the kernel owns the machine. systemd-boot only chooses
  an entry and calls `StartImage`.
- **Ordering lives in the linker.** 743 initcalls in 10 levels are just arrays of 4-byte offsets
  between `__initcallN_start` symbols. "Which driver initialises first" is decided by section
  names and Makefile order.
- **The initramfs format is ASCII hex.** A 110-byte text header per file, parsed with a streaming
  state machine. It can be concatenated, compressed per segment, and unpacked in the background
  while device drivers probe.
- **Secure Boot is a chain of handoffs.** The firmware trusts Microsoft, Microsoft signed shim,
  shim carries Debian's CA, and the kernel then locks itself down. In the experiment, one unsigned
  link stopped the boot with `Access Denied`.
- **systemd keeps "start it" and "start it after" separate**, and is parallel by default. A
  dependency graph is turned into a transaction, cycles are broken by dropping wanted jobs, and
  socket activation removes most ordering edges entirely.
- **VMs skip most of this.** Firecracker and QEMU `microvm` jump to the PVH entry of an uncompressed
  kernel. No firmware, no decompression and no loader: in my TCG runs that saved about 1 CPU second
  of decompression and 3 seconds of UEFI firmware.

## Where to start reading

1. `Documentation/arch/x86/boot.rst`: the bootloader-kernel contract. Read "Memory Layout", "The
   Real-Mode Kernel Header" and "64-bit Boot Protocol".
2. `arch/x86/boot/header.S` (the PE header and `hdr`) and `arch/x86/boot/main.c` (60 lines of real
   mode work).
3. `drivers/firmware/efi/libstub/x86-stub.c`: `efi_stub_entry` from top to bottom is the whole UEFI
   handoff.
4. `arch/x86/boot/compressed/head_64.S` and `misc.c:extract_kernel`: page tables by hand, then
   decompress.
5. `arch/x86/kernel/head_64.S` and `head64.c:x86_64_start_kernel`.
6. `init/main.c`: `start_kernel`, `rest_init`, `kernel_init`, `kernel_init_freeable`,
   `do_initcalls`. Then `include/linux/init.h` for the initcall macros.
7. `init/initramfs.c`: `parse_header`, the `actions[]` state machine, `populate_rootfs`.
8. systemd `man/bootup.xml` (the target graph), then `src/core/transaction.c:transaction_activate`
   and `job.c:job_is_runnable`, then `socket.c:socket_enter_running`.
9. UEFI 2.10, chapters 2-4 (overview, boot manager, system table) and 7.4 (image services,
   `ExitBootServices`).
10. Related notes: [36-xv6.md](36-xv6.md) (the same journey on a tiny RISC-V kernel: machine mode to
    the first shell), [38-qemu-kvm.md](38-qemu-kvm.md) (TCG, SeaBIOS and earlier boot timings),
    [15-containers.md](15-containers.md) (Firecracker, the VMM this VM runs on),
    [14-linux-kernel.md](14-linux-kernel.md) (what the kernel does once running),
    [53-linkers-loaders.md](53-linkers-loaders.md) (ELF, sections and linker scripts).

---

[← 57. Text editor buffers](57-text-editors.md) · [Index](README.md) · [59. Lucene and Elasticsearch →](59-lucene-elasticsearch.md)
