Interrupts and Traps allow running programs to pause and hand control over to the micro kernel. They handle everything from system calls to hardware timers, keyboard presses, and page protection faults!!!!!!

---

## The Vector Table (`0x0000 - 0x000F`)
When a trap or interrupt occurs, the cpu automatically:
1. Elevates privilege ring to **ring 0**.
2. Latches the current program counter to the Exception Program Counter `epc = pc`.
3. Disables hardware interrupts atomically to protect kernel state.
4. Jumps to the absolute address matching the vector's index.


| Vector Offset | Identifier    | Class        | Semantics                                              |
| :-----------: | :------------ | :----------- | :----------------------------------------------------- |
|   `0x0000`    | `VEC_RESET`   | Synchronous  | Cold boot entry point                                  |
|   `0x0001`    | `VEC_PANIC`   | Synchronous  | Kernel panic / system halt (`jalr r0 r0 1`)            |
|   `0x0002`    | `VEC_SYSCALL` | Synchronous  | Unprivileged system call request (`jalr r0 r0 2`)      |
|   `0x0003`    | `VEC_SEGV`    | Fault        | Base/Bounds partition violation or illegal MMIO access |
|   `0x0004`    | `VEC_ILL`     | Fault        | Undefined or illegal instruction decode                |
|   `0x0008`    | `IRQ_TIMER`   | Asynchronous | Hardware PIT expiration tick (Preemptive scheduler)    |
|   `0x0009`    | `IRQ_CONS`    | Asynchronous | Terminal console character received                    |
|   `0x000A`    | `IRQ_DISP`    | Asynchronous | Display canvas vertical blank (VSYNC pulse)            |
|   `0x000B`    | `IRQ_DMA`     | Asynchronous | DMA block transaction completed                        |
|   `0x000F`    | `VEC_RTI`     | Control      | Return From Interrupt / Ring drop (`jalr r0 r0 15`)    |
## Triggering a System Call
User land tasks request microkernel services using the `syscall` macro:

```assembly
movi r1 0x0005  // SYS_IPC_CALL service ID
movi r2 #2      // Target PID 2 (fs_srv)
syscall #2      // Expands to jalr r0 r0 #2
```

## Returning From Interrupt (RTI)
To return control back to an unprivileged task, the microkernel executes
```assembly
jalr r0 r0 15   // Vector 0x000F (VEC_RTI)
```

The cpu hardware drops privilages back to **ring 1**, restores `pc = epc`, and re-enables hardware interupts ✨ 