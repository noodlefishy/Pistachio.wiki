> Implementation Warning!! ⚠️⚠️⚠️
> Context switching is not yet implemented in the kernel (so fucking complicated). This document serves as a proof of
> concept design specification for future multi-process kernel development. 🥰

A **context switch** is the process of pausing and resuming a programme. Saving its exact state (context), amd loading
another programme's state (switching) so seamlessly that the user will not notice the programs are paused.

To achieve this, the kernel must execute a very careful procedure of saving registers without overwriting them.

## The Process Control Block (PCB)

To save a process, the kernel will need to store its state in a structured memory block.
Each active process will be assigned a **PCB**, allocated inside the protected `kernelRange`, hidden from userland!!

Each pcb will consist of **9 words**:

| Offset   | Saved Field | Description                                                            |
|----------|-------------|------------------------------------------------------------------------|
| `0x0000` | `pcb_r1`    | Saved `r1` (A1/RV)                                                     |
| `0x0001` | `pcb_r2`    | Saved `r2` (A2)                                                        |
| `0x0002` | `pcb_r3`    | Saved `r3` (A3)                                                        |
| `0x0003` | `pcb_r4`    | Saved `r4` (T1)                                                        |
| `0x0004` | `pcb_r5`    | Saved `r5` (T2)                                                        |
| `0x0005` | `pcb_r6`    | Saved `r6` (SP)                                                        |
| `0x0006` | `pcb_r7`    | Saved `r7` (LR)                                                        |
| `0x0007` | `pcb_nxpc`  | The value of the `epc`<br/> (where the program will resume executing). |
| `0x0008` | `pcb_asid`  | Address Space Identifier (for memory space isolation)                  |

```mermaid
graph TD
    subgraph User Mode
        A[Process A <br/> Running]
        B[Process B <br/> Resumed]
    end

    subgraph Kernel Mode
        SaveA[Save Process A <br/> State to PCB_A]
        Sched[Select Process B <br/> from RunQ]
        ASID[Switch ASID <br/> to Process B]
        RestoreB[Restore Process B <br/> State from PCB_B]
    end

    A -->|Hardware Trap <br/> Syscall/Timer| SaveA
    SaveA --> Sched
    Sched --> ASID
    ASID --> RestoreB
    RestoreB -->|jalr r0, r0, 15 <br/> RTI| B
```

1. **Interruption**: A hardware timer interrupt fires, switching the cpu to Privileged mode and saving the `epc`.
2. **Preservation**: The kernel saves `r1` until `r7` from the active process into a pcb.
3. **Switch**: The scheduler runs, selects a process from **RunQ** and updates the Active **ASID**.
4. **Restoration**: The kernel reads the incoming process's pcb and overwrites the physical cpu registers with new saved
   values.
5. **Return**: The kernel restores `epc` with the new process's **pcb_nxpc** and executes `syscall 15`, returning to
   userland.

## Assembly proof of concept

The issue with saving registers is how does the kernel calculate memory addresses to save registers without overwriting
the registers it is trying to save?

I don't know yet - Saturday 11 July 02:30:22