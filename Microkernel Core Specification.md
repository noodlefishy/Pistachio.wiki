This documents the core, general overview on how the microkernel will operate. From the physical memory layout to the
preemptive task scheduler.

## Protection Rings & Physical Memory Layout

The system has 2 execution rings over $2^{16}$ contiguous addresses:

| Region               | Physical                | Size       | Ring | Note                                                            |
|----------------------|-------------------------|------------|------|-----------------------------------------------------------------|
| Vector Space         | **`0x0000` - `0x003F`** | 64         | 0    | Hardware dispatchers, anchors, reset entries, scratch addresses |
| Supervisor Space     | **`0x0040` - `0x2BFF`** | 11200      | 0    | The Microkernel code, static tables, PCB pool, kernel stack     |
| JIT Synthesis Space  | **`0x2C00` - `0x2DFF`** | 512 (64x8) | 0    | Specialised partition for user-defined kernel sub-functions     |
| Boot Image Window    | **`0x2E00` - `0x2FFF`** | 512        | 0    | Resident root boot modules (initramfs)                          |
| User Partition Space | **`0x3000` - `0xFDFF`** | 52736      | 1    | Isolated unprivileged process partitions                        |
| MMIO Space           | **`0xFE00` - `0xFFFF`** | 512        | 0    | Memory-Mapped I/O addresses                                     |

---

## Traps & Interrupt Vector Assignments

During an exception, software trap, or hardware interrupt, the cpu forces **Ring 0**, latches `epc = pc`, masks external
interrupts, and vectors directly to the absolute address:

$$\text{Target} = \text{Vector Base} + \text{Vector offset}$$

| Vector | Symbol     | Class        | Trigger                                          |
|--------|------------|--------------|--------------------------------------------------|
| `0x00` | `vReset`   | Synchronous  | Starts kernel                                    |
| `0x01` | `vPanic`   | Synchronous  | Unrecoverable error                              |
| `0x02` | `vSyscall` | Synchronous  | Unprivilaged request from ring 1                 |
| `0x03` | `vSegv`    | Fault        | Base/Limit partition violation or MMIO violation |
| `0x04` | `vIll`     | Fault        | Illegal instruction decode                       |
| ...    | ...        | ...          | ...                                              |
| `0x08` | `irqTimer` | Asynchronous | Hardware timer (preemptive scheduling)           |
| `0x09` | `irqCons`  | Asynchronous | Terminal input buffer                            |
| `0x0A` | `irqDisp`  | Asynchronous | Display vsync pulse                              |
| `0x0B` | `irqDma`   | Asynchronous | DMA controller block transaction pulse           |
| ...    | ...        | ...          | ...                                              |
| `0x0F` | `vRti`     | Control      | Return from interrupt                            |

---

## Processes & Process Control Blocks

Concurrency shall be maintained via a static table of 16-word aligned PCBs:

| Word  | Name       | Type    | Description                                       |
|-------|------------|---------|---------------------------------------------------|
| `0x0` | `pState`   | Word    | Current thread's execution status & ability flags |
| `0x1` | `pPid`     | UShort  | Process ID ($1 \le \text{PID} \le 2^{16} - 1$)    |
| `0x2` | `pNxpc`    | Address | Thread resume instruction pointer (Latched `epc`) |
| `0x3` | `pr1`      | Word    | Snapshot `r1` (Argument 1 / Return)               |
| `0x4` | `pr2`      | Word    | Snapshot `r2` (Argument 2)                        |
| `0x5` | `pr3`      | Word    | Snapshot `r3` (Argument 3)                        |
| `0x6` | `pr4`      | Word    | Snapshot `r4` (Callee-saved 1)                    |
| `0x7` | `pr5`      | Word    | Snapshot `r5` (Callee-saved 2)                    |
| `0x8` | `pr6`      | Word    | Snapshot `r6` (Stack Pointer)                     |
| `0x9` | `pr7`      | Word    | Snapshot `r7` (Link Register)                     |
| `0xA` | `pBase`    | Address | Physical memory partition lower base (`pbr`)      |
| `0xB` | `pLimit`   | Address | Partition size / logical upper limit (`plr`)      |
| `0xC` | `pTopHeap` | Address | Current logical heap ceiling                      |
| `0xD` | `pQuantum` | Short   | Remaining execution's sliced ticks                |
| `0xE` | `pWaitId`  | Word    | Target PID or IPC rendezvous partner              |
| `0xF` | `pNext`    | Address | Memory address of next pcb in run queue           |

### State Encodings

- `0`: `stFree` - Descriptor unallocated
- `1`: `stReady` - Runnable / in run-queue / in dispatch list
- `2`: `stRunning` - Currently assigned to cpu registers
- `3`: `stBlocked` - Suspended on IPC rendezvous or timer wait queue
- `4`: `stZombie` - Terminated

---

## Scheduler & Preemption Contracts

1. **Preemptive Round-Robin Core:**
    - The hardware PIT asserts `irqTimer` at a deterministic period ($20\text{ Hz} / 50\text{ ms}$).
    - On each tick, the kernel decrements `pQuantum` of the currently executing task.
2. **Quantum Expiration:**
    - When $\text{pQuantum} \le 0$, the running process transitions into `stReady`.
    - Its quantum is restarted at the baseline.
    - The dispatcher switches context to the next thread in the ready queue.
3. **Idle Thread Contracts:**
    - When no user threads are in `stReady`, the scheduler loads the internal `pid 0` Idle thread.
    - Which does nothing.

---

## Microkernel IPC Primitives

**Inter-Process-Communication** uses direct register rendezvous (in future maybe memory-based alternatives). Data words
are transferred directly between physical register sets, or pcb snapshots without kernel memory buffering.

### 1. `sysIpcRequest`

Transmits a message to a destination process and atomically blocks the caller until a response is sent.

- **Entry:**
    - `r1`: `0x05` (Syscall ID)
    - `r2`: Responder Process ID (`PID`)
    - `r3`: Data Word 0
    - `r4`: Data Word 1
    - `r5`: Data Word 2
- **Exit:**
    - `r1`: Responder PID
    - `r2`: Status (positive `0` = success, Negative = error)
    - `r3` – `r5`: Response data words

### 2. `sysIpcRespond`

Delivers a message to a previously blocked caller and atomically transitions the calling server to `stBlocked`
awaiting the next incoming invocation.

- **Entry:**
    - `r1`: `0x06` (Syscall ID)
    - `r2`: Requester PID (`0` = Bypass send phase, enter receive directly)
    - `r3` – `r5`: Reply Data Words
- **Exit (when new message arrives):**
    - `r1`: Incoming Sender PID
    - `r2`: Operation code / protocol identifier
    - `r3` – `r5`: Incoming request data words

---

## Standard Microkernel Syscall ABI Directory

All system calls invoke vector `0x02` (`vSyscall`) via `jalr r0 r0 #2`. Registers `r6` and `r7` are preserved across
system calls.

|   ID   | Name            | r2            | r3          | r4          | r5     | Return                | Formal Description                                  |
|:------:|:----------------|---------------|-------------|-------------|--------|:----------------------|:----------------------------------------------------|
| `0x01` | `sysYield`      |               |             |             |        | `0`                   | Remainder remainder of active time quantum          |
| `0x02` | `sysExit`       | Status Code   |             |             |        | Does not return       | Terminate calling process; transition to `stZombie` |
| `0x03` | `sysSpawn`      | Entry         | SP          | MemWords    |        | New PID or Error      | Allocate partition and instantiate new thread       |
| `0x04` | `sysSleep`      | Duration      |             |             |        | `0`                   | Move calling process to timer wait queue            |
| `0x05` | `sysIpcRequest` | Responder PID | Data        | Data        | Data   | Sender PID or Error   | Synchronous direct message *send-and-wait*          |
| `0x06` | `sysIpcRespond` | Requester PID | Data        | Data        | Data   | Sender PID or Error   | Direct response and wait for next transaction       |
| `0x07` | `sysDevRead`    | DevID         | RegOffset   |             |        | Word value or Error   | Mediated read of MMIO peripheral                    |
| `0x08` | `sysDevWrite`   | DevID         | RegOffset   | Value       |        | `0` or Error          | Mediated write to MMIO peripheral                   |
| `0x09` | `sysWaitPid`    | Target PID    |             |             |        | Exit Code or Error    | Await termination of child process                  |
| `0x0A` | `sysBrk`        | Heap ceiling  |             |             |        | New Heap Top or Error | Expand/shrink process dynamic heap boundary         |
| `0x0B` | `sysKill`       | Target PID    | Kill Status |             |        | `0` or Error          | Forcibly terminate and reclaim a target thread      |
| `0x0C` | `sysVmCopy`     | Target PID    | Source      | Destination | Length | Words copied or Error | Cross-address-space copy                            |

---

## Microkernel Bootstrap Contract

1. **Firmware Cold Boot:**  
   Execution vectors to `0x0000`. The kernel initialises Vector Space, programs the PIT to $20\text{ Hz}$
   ($50\text{ ms}$), sets `isKernelMode = true`, and initialises its ascending supervisory stack inside Supervisor Space
2. **Resident Module Detection:**  
   The microkernel inspects the Boot Image Window (`0x2E00`). If a valid LEAF v2 header is detected, the kernel
   allocates a base partition in User Space (`pBase = 0x3000`, `pLimit = 0x2000`), copies the resident payload, sets up
   the ascending user stack, and registers `PID 1` (Root Server).
3. **Privilege Drop:**  
   The kernel programs `CPU_PBR` (`0xFFE1`) and `CPU_PLR` (`0xFFE2`), sets `CPU_EPC` (`0xFFE0`) to logical `0x0000`,
   points `r6` to the new user stack base, and executes `jalr r0 r0 #15` (`vRti`). The root server begins execution in
   Ring 1.