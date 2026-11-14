# Pistachio OS Development Roadmap !!!

A phased, dependency-ordered engineering roadmap for building **PISTACHIO-μK** from scratch.

---

## Current Status: Phase 1 Complete (`kernel.lx` Boots Ring 1 & Handles `irqTimer` + `vSyscall`)

- Phase 1: Hardware Hooks — **Complete**
- Phase 2: Microkernel Core — *Next Up*
- Phase 3: Syscalls & `ipc`
- Phase 4: Leaf v2 (`.ln`) & Toolchain
- Phase 5: Storage & `fsSrv`
- Phase 6: Userland Shell (`psh`)

---

## Phase 1: Hardware Hooks & Control Registers (Kotlin)

_Before writing assembly in `kernel.lx`, the emulator must provide the hardware switches the kernel needs to control
tasks and memory._

- [x] **Base & Limit Hardware Isolation (`Cpu.kt` & `MemoryBus.kt`)**
  - [x] Add `var pbr: UShort` and `var plr: UShort` to `Cpu.kt`.
  - [x] Add dynamic runtime address translation in instruction fetch and memory read/write:
    `Physical Address = Logical Address + pbr`.
  - [x] Add bounds assertion: if `Logical Address >= plr` and `!isKernelMode`, abort writeback and trigger Vector
    `0x03` (`vSegv`).
  - [ ] Add `ablDev*` mmio bypass check in `MemoryBus.kt` so authorised Ring 1 drivers can reach `0xFE00`–`0xFFFF`.
- [x] **Memory-Mapped `cpu` Control Registers (`CpuControlRegisters.kt`)**
  - [x] Create a device mapped to `0xFFE0`–`0xFFE3` (`cpuEpc`, `cpuPbr`, `cpuPlr`, `cpuFlags`).
  - [x] Attach `CpuControlRegisters` to `MemoryBus.kt`.
- [x] **Hardware Timer Tick & Interrupt Controller (`ProgrammableIntervalTimer.kt` &
  `ProgrammableInterruptController.kt`)**
  - [x] Wire pit expiration to pulse `irq 0` (`0x08` / `irqTimer`) via the pic.
  - [x] Verify priority arbitration, masking, and dispatch (`PicTest.kt`).
- [x] **Hardware Atomicity Contract (`Cpu.kt`)**
  - [x] Automatically mask external hardware interrupts whenever entering Ring 0 traps/interrupts.
  - [x] On `jalr r0 r0 #15` (`vRti`), restore `pc = epc`, drop `isKernelMode = false`, and unmask interrupts.

---

## Phase 2: Microkernel Core & Preemption (`kernel.lx`)

_Getting two hardcoded tasks to preempt each other using 50 ms timer ticks._

- [x] **Vector Table Trampolines (`0x00`–`0x0F`)**
  - [x] `0x00`: `vReset` cold boot vector.
  - [x] `0x01`: `vPanic` halt (`jalr r0 r0 #1`).
  - [x] `0x02`: `vSyscall` system call gate.
  - [x] `0x03`: `vSegv` segmentation fault handler.
  - [x] `0x08`: `irqTimer` timer interrupt tick.
- [x] **The Zero-Clobber Register Stash**
  - [x] Reserve scratch words in Vector Space (`sw r1 [r0 + #62]` / `sw r2 [r0 + #61]`).
- [ ] **Static Process Control Block (`pcb`) Pool**
  - [ ] Allocate a static array of 16-word pcbs in Supervisor Space (`0x0040`–`0x2BFF`).
  - [ ] Implement pcb fields: `pState`, `pPid`, `pNxpc`, `pr1`–`pr7`, `pBase`, `pLimit`, `pTopHeap`, `pQuantum`,
    `pWaitId`, `pNext`.
- [ ] **The Context Switcher**
  - [ ] Save outgoing task registers `r1`–`r7` into `pcbA`.
  - [ ] Reprogram hardware `cpuPbr` and `cpuPlr` via `0xFFE1`/`0xFFE2` to `pcbB`.
  - [ ] Write `pcbB.pNxpc` to `cpuEpc` (`0xFFE0`).
  - [ ] Restore incoming task registers `r1`–`r7` from `pcbB`.
  - [ ] Execute `jalr r0 r0 #15` (`vRti`) to resume Task B in Ring 1!
- [ ] **20 Hz (50 ms) Preemptive Round-Robin**
  - [ ] Decrement `pQuantum` on each `irqTimer` tick.
  - [ ] Switch context when quantum reaches zero.
  - [ ] **Milestone 1:** Boot two dummy infinite loops in separate partitions and verify they take turns executing!

---

## Phase 3: System Calls & Synchronous `ipc`

_Giving isolated tasks a safe, controlled way to communicate._

- [ ] **Syscall Entry Gate (`0x02` / `vSyscall`)**
  - [ ] Save caller context to `pcb`.
  - [ ] Switch stack pointer `r6` to ascending Ring 0 stack inside Supervisor Space (e.g. `0x2B00`, safely below
    `0x2C00` synthesis space).
  - [ ] Inspect syscall id in `r1` and branch via dispatch table.
- [ ] **Core Lifecycle Syscalls**
  - [ ] `sysYield` (`0x01`): Relinquish remaining time quantum.
  - [ ] `sysExit` (`0x02`): Mark task as `stZombie` and switch away.
  - [ ] `sysSleep` (`0x04`): Place calling task on a timer wait-queue.
- [ ] **Synchronous Direct Register `ipc`**
  - [ ] `sysIpcRequest` (`0x05`): Transfer `r3`–`r5` into receiver `pcb` and block caller (`stBlocked`).
  - [ ] `sysIpcRespond` (`0x06`): Deliver reply and block server awaiting next request.
- [ ] **Partition Memory Growth**
  - [ ] `sysBrk` (`0x0A`): Validate requested ceiling against stack pointer and adjust `pTopHeap`.
- [ ] **Cross-Address-Space Transfer**
  - [ ] `sysVmCopy` (`0x0C`): Validate pointers against caller/target `pLimit` and copy $N$ words.

---

## Phase 4: Toolchain & Binary Format Upgrades

_Updating the compiler and standard library for `.ln` executables._

- [ ] **Leaf v2 (`.ln`) Binary Format (`compiler/src/linking/Header.kt`)**
  - [ ] Implement 7-word header: `lfMagic (0x1E00)`, `lfVersion (2)`, `lfEntry`, `lfImageSz`, `lfBssSz`, `lfStkSz`,
    `lfFlags`.
  - [ ] Support trailing `.bss` zero-allocation in `ObjectExcreter.kt` and `.ln` output in `Linker.kt`.
- [x] **Zero-Origin Linking (`Linker.kt`)**
  - [x] Link userland binaries to logical base `0x0000`.
- [ ] **Client Library (`program files/lib/sys.lx`)**
  - [ ] Write assembly wrappers for all syscalls (`sysYield`, `sysExit`, `sysSleep`, `sysIpcRequest`, `sysBrk`,
    `sysVmCopy`).
- [ ] **Dynamic Heap Upgrades (`program files/lib/alloc.lx`)**
  - [ ] Hook `alloc()` into `sysBrk` so the heap dynamically expands when out of blocks.

---

## Phase 5: Storage & Filesystem Server (`fsSrv.ln`)

_Moving disk control and file structures into an isolated userland service._

- [ ] **Ramdisk Boot Image Window (`0x2E00`–`0x2FFF`)**
  - [ ] Embed pre-compiled `fsSrv.ln` (or stage-1 loader) into the boot window (`bootMagic = 0xB0F0`).
  - [ ] On cold boot, kernel unpacks `fsSrv` into User Partition `0x3000` and dispatches `pid 1`.
- [ ] **Filesystem Service Implementation (`fsSrv.lx`)**
  - [ ] Mount physical Block Storage dma drive (`0xFF80`).
  - [ ] Verify Superblock (`dksbMagic = 0xF11E` / `"File Lx"`).
  - [ ] Implement server loop using `sysIpcRespond`.
  - [ ] Inode resolution (`inMode`, `inAbl`), directory entry traversal, and sector bitmap allocation.
  - [ ] Use `sysVmCopy` to stream file sectors directly into client memory buffers.
- [ ] **Virtual Filesystem Client Library (`program files/lib/fs.lx`)**
  - [ ] Write client wrappers: `fsOpen`, `fsClose`, `fsRead`, `fsWrite`, `fsSeek`.
- [ ] **Stdio Stream Redirection (`program files/lib/io.lx`)**
  - [ ] Rewire `prints` and `readln` to write to File Descriptor 1 (`stdout`) and read from File Descriptor 0
    (`stdin`)
    via `ipc`.

---

## Phase 6: The Userland Shell (`psh.ln`)

_The final milestone: an interactive operator environment._

- [ ] **Interactive Loop**
  - [ ] Read lines from `stdin` via `ipc`.
  - [ ] Tokenise single-space, comma-free command strings.
- [ ] **Built-in Command Suite**
  - [ ] `help`: Print supported commands.
  - [ ] `cd` & `pwd`: Manage working directory inode (`cwdInode`).
  - [ ] `ls`: Enumerate directory contents via `fsSrv`.
  - [ ] `cat`: Stream file contents to `stdout`.
  - [ ] `ps`: Query microkernel task list.
  - [ ] `kill`: Terminate a process via `sysKill`.
  - [ ] `mem`: Display physical partition utilisation.
  - [ ] `clear`: Reset terminal display.
- [ ] **Program Spawner**
  - [ ] Read target `.ln` header, verify `lfMagic`/`lfVersion`, allocate partition via `sysSpawn`, stream segments via
    `sysVmCopy`, and set up `argc`/`argv` stack.
  - [ ] Synchronous wait via `sysWaitPid` (or background execution with `&`).
  - [ ] Stream redirection support (`>` and `<`).