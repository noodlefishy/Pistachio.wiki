This documents the core, general overview on how the microkernel will operate. From the physical memory layout to the
preemptive task scheduler.

## Protection Rings & Physical Memory Layout

The system has 2 execution rings over $2^{16}$ contiguous addresses:

| Region               | Physical                | Size       | Ring | Note                                                            |
|----------------------|-------------------------|------------|------|-----------------------------------------------------------------|
| Vector Space         | **`0x0000` - `0x003F`** | 64         | 0    | Hardware dispatchers, anchors, reset entries, scratch addresses |
| Supervisor Space     | **`0x0040` - `0x2BFF`** | 11200      | 0    | The microkernel code, static tables, pcb pool, kernel stack     |
| Jit Synthesis Space  | **`0x2C00` - `0x2DFF`** | 512 (64x8) | 0    | Specialised partition for user-defined kernel sub-functions     |
| Boot Image Window    | **`0x2E00` - `0x2FFF`** | 512        | 0    | Resident root boot modules (initramfs)                          |
| User Partition Space | **`0x3000` - `0xFDFF`** | 52736      | 1    | Isolated unprivileged process partitions                        |
| Mmio Space           | **`0xFE00` - `0xFFFF`** | 512        | 0    | Memory-mapped i/o addresses                                     |

---

## Traps & Interrupt Vector Assignments

During an exception, software trap, or hardware interrupt, the cpu forces **Ring 0**, latches `epc = pc`, masks external
interrupts, and vectors directly to the absolute address:

$$\text{Target} = \text{Vector Base} + \text{Vector Offset}$$

| Vector | Symbol     | Class        | Trigger                                          |
|--------|------------|--------------|--------------------------------------------------|
| `0x00` | `vReset`   | Synchronous  | Starts kernel                                    |
| `0x01` | `vPanic`   | Synchronous  | Unrecoverable error                              |
| `0x02` | `vSyscall` | Synchronous  | Unprivileged request from Ring 1                 |
| `0x03` | `vSegv`    | Fault        | Base/Limit partition violation or mmio violation |
| `0x04` | `vIll`     | Fault        | Illegal instruction decode                       |
| ...    | ...        | ...          | ...                                              |
| `0x08` | `irqTimer` | Asynchronous | Hardware timer (preemptive scheduling)           |
| `0x09` | `irqCons`  | Asynchronous | Terminal input buffer                            |
| `0x0A` | `irqDisp`  | Asynchronous | Display vsync pulse                              |
| `0x0B` | `irqDma`   | Asynchronous | Dma controller block transaction pulse           |
| `0x0C` | `irqNet`   | Asynchronous | Socket controller packet received                |
| ...    | ...        | ...          | ...                                              |
| `0x0F` | `vRti`     | Control      | Return from interrupt                            |

---

## Processes & Process Control Blocks

Concurrency shall be maintained via a static table of 16-word aligned pcbs:

| Word  | Name       | Type    | Description                                                              |
|-------|------------|---------|--------------------------------------------------------------------------|
| `0x0` | `pState`   | Word    | Bits 0..3: execution state; Bits 4..15: ability bitmask (`lfFlags << 4`) |
| `0x1` | `pPid`     | UShort  | Process id ($1 \le \text{pid} \le 2^{16} - 1$)                           |
| `0x2` | `pNxpc`    | Address | Thread resume instruction pointer (latched `epc`)                        |
| `0x3` | `pr1`      | Word    | Snapshot `r1` (Argument 1 / Return)                                      |
| `0x4` | `pr2`      | Word    | Snapshot `r2` (Argument 2)                                               |
| `0x5` | `pr3`      | Word    | Snapshot `r3` (Argument 3)                                               |
| `0x6` | `pr4`      | Word    | Snapshot `r4` (Callee-saved 1)                                           |
| `0x7` | `pr5`      | Word    | Snapshot `r5` (Callee-saved 2)                                           |
| `0x8` | `pr6`      | Word    | Snapshot `r6` (Stack pointer)                                            |
| `0x9` | `pr7`      | Word    | Snapshot `r7` (Link register)                                            |
| `0xA` | `pBase`    | Address | Physical memory partition lower base (`pbr`)                             |
| `0xB` | `pLimit`   | Address | Partition size / logical upper limit (`plr`)                             |
| `0xC` | `pTopHeap` | Address | Current logical heap ceiling                                             |
| `0xD` | `pQuantum` | Short   | Remaining execution slice ticks                                          |
| `0xE` | `pWaitId`  | Word    | Target pid or ipc rendezvous partner                                     |
| `0xF` | `pNext`    | Address | Memory address of next pcb in run queue                                  |

### State Encodings

- `0`: `stFree` - Descriptor unallocated
- `1`: `stReady` - Runnable / in run-queue / in dispatch list
- `2`: `stRunning` - Currently assigned to cpu registers
- `3`: `stBlocked` - Suspended on ipc rendezvous or timer wait queue
- `4`: `stZombie` - Terminated

---

## Scheduler & Preemption Contracts

1. **Preemptive Round-Robin Core:**
    - The hardware pit asserts `irqTimer` at a deterministic period ($20\text{ Hz} / 50\text{ ms}$).
    - On each tick, the kernel decrements `pQuantum` of the currently executing task.
2. **Quantum Expiration:**
    - When $\text{pQuantum} \le 0$, the running process transitions into `stReady`.
    - Its quantum is restarted at the baseline.
    - The dispatcher switches context to the next thread in the ready queue.
3. **Idle Thread Contracts:**
    - When no user threads are in `stReady`, the scheduler loads the internal `pid 0` idle thread, which loops
      harmlessly awaiting the next asynchronous interrupt.

---

## Microkernel `ipc` Primitives

**Inter-Process Communication** uses direct register rendezvous (in future maybe memory-based alternatives). Three
payload words (`r3`–`r5`) are transferred symmetrically between physical register sets or pcb snapshots without kernel
memory buffering.

### 1. `sysIpcRequest`

Transmits a 3-word message to a destination process and atomically blocks the caller until a response is sent.

- **Entry:**
    - `r1`: `0x05` (syscall id)
    - `r2`: Responder process id (`pid`)
    - `r3`: Request Word 0
    - `r4`: Request Word 1
    - `r5`: Request Word 2
- **Exit:**
    - `r1`: Responder pid
    - `r2`: Kernel delivery status (`0` = delivered, Negative = kernel error)
    - `r3` – `r5`: Response Words 0–2 from responder

### 2. `sysIpcRespond`

Delivers a 3-word reply to a previously blocked caller and atomically transitions the calling server to `stBlocked`
awaiting the next incoming invocation.

- **Entry:**
    - `r1`: `0x06` (syscall id)
    - `r2`: Requester pid (`0` = bypass send phase, enter receive directly)
    - `r3` – `r5`: Reply Words 0–2
- **Exit (when new message arrives):**
    - `r1`: Incoming sender pid
    - `r2`: Kernel delivery status (`0` = incoming request valid, Negative = error)
    - `r3` – `r5`: Incoming Request Words 0–2 from caller

---

## Standard Microkernel Syscall `abi` Directory

All system calls invoke vector `0x02` (`vSyscall`) via `jalr r0 r0 #2`. Registers `r6` and `r7` are preserved across
system calls; `sysIpcRequest` and `sysIpcRespond` overwrite `r1`–`r5` on return.

|   id   | Name            | r2            | r3          | r4          | r5        | Return                | Formal Description                                  |
|:------:|:----------------|---------------|-------------|-------------|-----------|:----------------------|:----------------------------------------------------|
| `0x01` | `sysYield`      |               |             |             |           | `0`                   | Relinquish remainder of active time quantum         |
| `0x02` | `sysExit`       | Status code   |             |             |           | Does not return       | Terminate calling process; transition to `stZombie` |
| `0x03` | `sysSpawn`      | Entry         | `sp`        | MemWords    | Abilities | New pid or error      | Allocate partition and instantiate new thread       |
| `0x04` | `sysSleep`      | Duration      |             |             |           | `0`                   | Move calling process to timer wait queue            |
| `0x05` | `sysIpcRequest` | Responder pid | Word 0      | Word 1      | Word 2    | Responder pid / error | Synchronous direct message *send-and-wait*          |
| `0x06` | `sysIpcRespond` | Requester pid | Word 0      | Word 1      | Word 2    | Sender pid / error    | Direct response and wait for next transaction       |
| `0x07` | `sysDevRead`    | Dev id        | RegOffset   |             |           | Word value or error   | Mediated read of mmio peripheral                    |
| `0x08` | `sysDevWrite`   | Dev id        | RegOffset   | Value       |           | `0` or error          | Mediated write to mmio peripheral                   |
| `0x09` | `sysWaitPid`    | Target pid    |             |             |           | Exit code or error    | Await termination of child process                  |
| `0x0A` | `sysBrk`        | Heap ceiling  |             |             |           | New heap top or error | Expand/shrink process dynamic heap boundary         |
| `0x0B` | `sysKill`       | Target pid    | Kill status |             |           | `0` or error          | Forcibly terminate and reclaim a target thread      |
| `0x0C` | `sysVmCopy`     | Target pid    | Source      | Destination | Length    | Words copied or error | Cross-address-space copy                            |

---

## Microkernel Bootstrap Contract

1. **Firmware Cold Boot:**  
   Execution vectors to `0x0000`. The kernel initialises Vector Space, programs the pit to $20\text{ Hz}$
   ($50\text{ ms}$), sets `isKernelMode = true`, and initialises its ascending supervisory stack inside Supervisor Space
   (e.g. `0x2B00`, safely below `Jit Synthesis Space` at `0x2C00`).
2. **Resident Module Detection:**  
   The microkernel inspects the Boot Image Window (`0x2E00`). If a valid Leaf v2 header is detected, the kernel
   allocates a base partition in User Space (`pBase = 0x3000`, `pLimit = 0x2000`), copies the resident payload, sets up
   the ascending user stack, and registers `pid 1` (Root Server).
3. **Privilege Drop:**  
   The kernel programs `cpuPbr` (`0xFFE1`) and `cpuPlr` (`0xFFE2`), sets `cpuEpc` (`0xFFE0`) to logical `0x0000`, points
   `r6` to the new user stack base, and executes `jalr r0 r0 #15` (`vRti`). The root server begins execution in Ring 1.