Interrupts and traps allow running programs to pause and hand control over to the microkernel. They handle everything
from system calls to hardware timers, keyboard presses, and page protection faults!!!!!!

---

## The Vector Table (`0x00` - `0x0F`)

When a trap or interrupt occurs, the cpu automatically:
1. Elevates privilege ring to **Ring 0**.
2. Latches the current program counter to the exception program counter `epc = pc`.
3. Disables hardware interrupts atomically to protect kernel state.
4. Jumps to the absolute address matching the vector's index.

| Vector | Symbol     | Class        | Semantics                                              |
|:------:|:-----------|:-------------|:-------------------------------------------------------|
| `0x00` | `vReset`   | Synchronous  | Cold boot entry point                                  |
| `0x01` | `vPanic`   | Synchronous  | Kernel panic / system halt (`jalr r0 r0 #1`)           |
| `0x02` | `vSyscall` | Synchronous  | Unprivileged system call request (`jalr r0 r0 #2`)     |
| `0x03` | `vSegv`    | Fault        | Base/Limit partition violation or illegal mmio access  |
| `0x04` | `vIll`     | Fault        | Undefined or illegal instruction decode                |
| `0x08` | `irqTimer` | Asynchronous | Hardware pit expiration tick (preemptive scheduler)    |
| `0x09` | `irqCons`  | Asynchronous | Terminal console character received                    |
| `0x0A` | `irqDisp`  | Asynchronous | Display canvas vertical blank (vsync pulse)            |
| `0x0B` | `irqDma`   | Asynchronous | Dma block transaction completed                        |
| `0x0C` | `irqNet`   | Asynchronous | Socket controller packet received                      |
| `0x0F` | `vRti`     | Control      | Return from interrupt / Ring drop (`jalr r0 r0 #15`)   |

## Triggering a System Call

Userland tasks request microkernel services using the `syscall` macro:

```assembly
movi r1 0x05    // sysIpcRequest service id
movi r2 #1      // Target pid 1 (fsSrv)
syscall #2      // Expands to jalr r0 r0 #2
```

## Returning From Interrupt (`vRti`)

To return control back to an unprivileged task, the microkernel executes:

```assembly
jalr r0 r0 #15  // Vector 0x0F (vRti)
```

The cpu hardware drops privileges back to **Ring 1**, restores `pc = epc`, and re-enables hardware interrupts ✨
```