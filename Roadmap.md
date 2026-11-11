# Pistachio OS Development Roadmap !!!

A phased, dependency-ordered engineering roadmap for building **PISTACHIO-μK** from scratch
---

## Current Status: Clean Slate (`kernel.lx`: `// ????`)

- Phase 1: Hardware Hooks 
- Phase 2: Microkernel Core
- Phase 3: Syscalls & IPC
- Phase 4: LEAF v2 & Toolchain
- Phase 5: Storage & fs_srv
- Phase 6: Userland Shell (psh)

---

## Phase 1: Hardware Hooks & Control Registers (Kotlin)

*Before writing assembly in `kernel.lx`, the emulator must provide the hardware switches the kernel needs to control tasks and memory.*

- [ ] **Base & Bounds Hardware Isolation (`Cpu.kt`)**
  - [ ] Add `var base: UShort = 0u` and `var bound: UShort = 0u` to `Cpu.kt`.
  - [ ] Add dynamic runtime address translation in instruction fetch and memory read/write:
    `Physical Address = Logical Address + base`.
  - [ ] Add bounds assertion: if `Physical Address >= bound` and `!isKernelMode`, abort writeback and trigger Vector `0x0003` (`VEC_SEGV`).
- [ ] **Memory-Mapped CPU Control Registers (`CpuControlRegisters.kt`)**
  - [ ] Create a device mapped to `0xFFE0`–`0xFFE3`:
    - `0xFFE0`: `CPU_EPC` (Read/overwrite exception program counter).
    - `0xFFE1`: `CPU_BASE` (Set memory base).
    - `0xFFE2`: `CPU_BOUND` (Set memory bound).
    - `0xFFE3`: `CPU_FLAGS` (Bit 0: Enable MMIO capability for task).
  - [ ] Attach `CpuControlRegisters` to `MemoryBus.kt`.
- [ ] **Hardware Timer Tick (`ProgrammableIntervalTimer.kt`)**
  - [ ] Update PIT so that reaching zero triggers a hardware interrupt on Vector `0x0008` (`IRQ_TIMER`), rather than requiring software polling.
- [ ] **Hardware Atomicity Contract (`Cpu.kt`)**
  - [ ] Automatically mask external hardware interrupts whenever `isKernelMode == true`.
  - [ ] On `jalr r0 r0 15` (`VEC_RTI`), restore `pc = epc`, drop `isKernelMode = false`, and unmask interrupts.

---

## Phase 2: Microkernel Core & Preemption (`kernel.lx`)

*The smallest possible kernel: getting two hardcoded tasks to preempt each other using timer ticks.*

- [ ] **Vector Table Trampolines (`0x0000`–`0x000F`)**
  - [ ] `0x0000`: Reset / Boot vector.
  - [ ] `0x0001`: Panic halt (`jalr r0 r0 1`).
  - [ ] `0x0002`: System call gate.
  - [ ] `0x0003`: Segmentation fault handler (prints crashed PID and halts).
  - [ ] `0x0008`: Timer interrupt tick (`IRQ_TIMER`).
- [ ] **The Zero-Clobber Register Stash**
  - [ ] Reserve word `0x003E` in Vector Space.
  - [ ] Implement `sw r1 [r0 + 62]` on trap entry to free up `r1` without clobbering any register.
- [ ] **Static Process Control Block (PCB) Pool**
  - [ ] Allocate a static array of 16-word PCBs in supervisory RAM (`0x0040`+).
  - [ ] Implement PCB fields: `STATE`, `PID`, `NXPC`, `R1`–`R7`, `BASE`, `BOUND`, `HEAP_TOP`, `QUANTUM`.
- [ ] **The Context Switcher**
  - [ ] Save outgoing task registers `r1`–`r7` into `PCB_A`.
  - [ ] Reprogram hardware `CPU_BASE` and `CPU_BOUND` via `0xFFE1`/`0xFFE2` to `PCB_B`.
  - [ ] Write `PCB_B.nxpc` to `CPU_EPC` (`0xFFE0`).
  - [ ] Restore incoming task registers `r1`–`r7` from `PCB_B`.
  - [ ] Execute `jalr r0 r0 15` (`VEC_RTI`) to resume Task B in User Mode!
- [ ] **100 Hz Preemptive Round-Robin**
  - [ ] Decrement `PCB_QUANTUM` on each `IRQ_TIMER` tick.
  - [ ] Switch context when quantum reaches zero.
  - [ ] **Milestone 1:** Boot two dummy infinite loops in separate memory spaces and verify they take turns executing!

---

## Phase 3: System Calls & Synchronous IPC

*Giving isolated tasks a safe, controlled way to communicate.*

- [ ] **Syscall Entry Gate (`0x0002`)**
  - [ ] Save caller context to PCB.
  - [ ] Switch stack pointer `r6` to supervisory stack (`0x2DFF`).
  - [ ] Inspect Syscall ID in `r1` and branch via dispatch table.
- [ ] **Core Lifecycle Syscalls**
  - [ ] `SYS_YIELD` (`0x0001`): Relinquish remaining time quantum.
  - [ ] `SYS_EXIT` (`0x0002`): Mark task as `STATE_ZOMBIE` and switch away.
  - [ ] `SYS_SLEEP` (`0x0004`): Place calling task on a timer wait-queue.
- [ ] **Synchronous Direct Register IPC**
  - [ ] `SYS_IPC_CALL` (`0x0005`): Transfer `r3`–`r5` into receiver PCB and block caller.
  - [ ] `SYS_IPC_REPLY_WAIT` (`0x0006`): Deliver reply and block server awaiting next request.
- [ ] **Partition Memory Growth**
  - [ ] `SYS_BRK` (`0x000A`): Validate requested ceiling against stack pointer and adjust `PCB_HEAP_TOP`.
- [ ] **Cross-Address-Space Transfer**
  - [ ] `SYS_VM_COPY` (`0x000C`): Validate pointers against caller/target partitions and copy $N$ words.

---

## Phase 4: Toolchain & Binary Format Upgrades

*Updating the compiler and standard library so user programs compile to zero-origin logical addresses.*

- [ ] **LEAF v2 Binary Format (`compiler/src/linking/Header.kt`)**
  - [ ] Implement formal 8-word header: `MAGIC (0x1E00)`, `VERSION (2)`, `ENTRY`, `CODESZ`, `DATASZ`, `BSS_SZ`, `STKSZ`, `FLAGS`.
  - [ ] Support `.BSS` dynamic zero-filling in the linker (`ObjectExcreter.kt`).
- [ ] **Zero-Origin Linking (`Linker.kt`)**
  - [ ] Update linker default base address from `0x3000` to `0x0000` for userland binaries.
- [ ] **OS Client Library (`program files/lib/sys.lx`)**
  - [ ] Write assembly wrappers for all syscalls (`sys_yield`, `sys_exit`, `sys_sleep`, `sys_ipc_call`, `sys_sbrk`, `sys_vm_copy`).
- [ ] **Dynamic Heap Upgrades (`program files/lib/alloc.lx`)**
  - [ ] Hook `alloc()` into `sys_sbrk` so the heap dynamically expands when out of blocks.

---

## Phase 5: Storage & Filesystem Server (`fs_srv.lx`)

*Moving disk control and file structures into an isolated userland service.*

- [ ] **RAMDisk Boot Image Window (`0x2E00`–`0x2FFF`)**
  - [ ] Embed pre-compiled `fs_srv.bin` directly into kernel image space.
  - [ ] On cold boot, kernel unpacks `fs_srv` into User Partition `0x3000` and dispatches `PID 1`.
- [ ] **Filesystem Service Implementation (`fs_srv.lx`)**
  - [ ] Mount physical Block Storage DMA drive (`0xFF80`).
  - [ ] Verify Superblock (`0x5046` / "PF").
  - [ ] Implement server loop using `SYS_IPC_REPLY_WAIT`.
  - [ ] Inode resolution, directory entry traversal, and sector bitmap allocation.
  - [ ] Use `SYS_VM_COPY` to stream file sectors directly into client memory buffers.
- [ ] **VFS Client Library (`program files/lib/fs.lx`)**
  - [ ] Write client wrappers: `fopen`, `fclose`, `fread`, `fwrite`, `fseek`.
- [ ] **Stdio Stream Redirection (`program files/lib/io.lx`)**
  - [ ] Rewire `prints` and `readln` to write to File Descriptor 1 (`stdout`) and read from File Descriptor 0 (`stdin`) via IPC.

---

## Phase 6: The Userland Shell (`psh.lx`)

*The final milestone: an interactive operator environment.*

- [ ] **Interactive REPL**
  - [ ] Read lines from `stdin` via IPC.
  - [ ] Tokenize single-space, comma-free command strings.
- [ ] **Built-in Command Suite**
  - [ ] `help`: Print supported commands.
  - [ ] `cd` & `pwd`: Manage working directory inode.
  - [ ] `ls`: Enumerate directory contents via `fs_srv`.
  - [ ] `cat`: Stream file contents to `stdout`.
  - [ ] `ps`: Query microkernel task list.
  - [ ] `kill`: Terminate a process via `SYS_KILL`.
  - [ ] `mem`: Display physical partition utilization.
  - [ ] `clear`: Reset terminal display.
- [ ] **Program Spawner**
  - [ ] Read target `.bin` header, allocate partition via `SYS_SPAWN`, stream segments, and set up `argc`/`argv` stack.
  - [ ] Synchronous wait via `SYS_WAITPID` (or background execution with `&`).
  - [ ] Stream redirection support (`>` and `<`).
```
