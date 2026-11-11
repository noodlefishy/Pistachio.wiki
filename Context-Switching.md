The **context switch**. A context switch is the process of pausing a running thread, saving its entire state (context),
and loading another thread's concurrently! So seamless that programs have no idea they were paused.

To achieve this on the 8-instruction architecture, the microkernel executes a very careful _choreograph-ed_
register-saving dance using its **Vector Scratch Trampolines**.

---

## The Chicken & The Egg problem

The main doom and gloom dilemma on minimalistic RISC processors are: _how do you calculate the memory address to save
the register without overwriting those same registers you are trying to save?_

In Pistachio, we exploit the hardwired zero register.    
In a RRI store instruction (`sw rA [rB + #imm]`). if $\text{rB} == \mathbf{r0}$, then:

Because our immediate is 7 signed bits, up to 63, **we can store it directly into words `0x0000 - 0x003F`** (Vector
Space) without any register manipulation! It is fully stateless & safe.

```assembly
// In Vector Table: Save r1 to absolute address 0x003E with ZERO clobbered register!
sw r1 [r0 + #62]

// Now r1 is completely free to act as our pcb memory pointer!!
movi r1 [active_pcb]
lw r1 [r1 + 0]

// Stash remaining registers directly into the PCB:
sw r2 [r1 + #4]     // PCB_R2
sw r3 [r1 + #5]     // PCB_R3
sw r4 [r1 + #6]     // PCB_R4
sw r5 [r1 + #7]     // PCB_R5
sw r6 [r1 + #8]     // PCB_R6 (User SP)
sw r7 [r1 + #9]     // PCB_R7 (User LR)

// Retrieve user r1 from scratch memory and store into pcb:
lw r2 [r0 + #62]
sw r2 [r1 + #3]     // PCB_R1
```

## The 16-Word Process Control Block (PCB)

Each active task is governed by a contiguous **16-word pcb** in ring 0:

| Offset | Field Identifier  | Type   | Formal Semantics                                                                                                                    |
|:------:|:------------------|:-------|:------------------------------------------------------------------------------------------------------------------------------------|
| `0x00` | `PCB_FLAGS_STATE` | Word   | Bits 0..3: State ($0=\text{Free}, 1=\text{Ready}, 2=\text{Run}, 3=\text{Block}, 4=\text{Zombie}$)<br/>Bit 15: `ABL_MMIO` permission |
| `0x01` | `PCB_PID`         | UShort | Process ID ($1 \le \text{pid} \le 65535$, $0 = \text{Idle Task}$)                                                                   |
| `0x02` | `PCB_NXPC`        | Addr   | Task resume instruction pointer (latched `epc`)                                                                                     |
| `0x03` | `PCB_R1`          | Word   | Context snapshot: `r1` (Arg 1 / Return Value)                                                                                       |
| `0x04` | `PCB_R2`          | Word   | Context snapshot: `r2` (Arg 2)                                                                                                      |
| `0x05` | `PCB_R3`          | Word   | Context snapshot: `r3` (Arg 3)                                                                                                      |
| `0x06` | `PCB_R4`          | Word   | Context snapshot: `r4` (Callee-saved 1)                                                                                             |
| `0x07` | `PCB_R5`          | Word   | Context snapshot: `r5` (Callee-saved 2)                                                                                             |
| `0x08` | `PCB_R6`          | Addr   | Context snapshot: `r6` (User Stack Pointer `SP`)                                                                                    |
| `0x09` | `PCB_R7`          | Addr   | Context snapshot: `r7` (Link Register `LR`)                                                                                         |
| `0x0A` | `PCB_PBR`         | Addr   | Physical memory partition lower bound                                                                                               |
| `0x0B` | `PCB_PLR`         | Addr   | Physical memory partition upper bound                                                                                               |
| `0x0C` | `PCB_HEAP_TOP`    | Addr   | Current logical dynamic heap ceiling (`break`)                                                                                      |
| `0x0D` | `PCB_QUANTUM`     | Short  | Remaining execution slice ticks                                                                                                     |
| `0x0E` | `PCB_WAIT_ID`     | Word   | Target pid or ipc rendezvous partner                                                                                                |
| `0x0F` | `PCB_NEXT`        | Addr   | Memory link to next pcb in ready queue                                                                                              |

```mermaid
sequenceDiagram
autonumber
actor TaskA as User Mode (Task A)
participant Kernel as Kernel Mode (Ring 0)
actor TaskB as User Mode (Task B)

    TaskA->>Kernel: Hardware IRQ / Trap<br/>[CPU Latches epc = pc]
    Note over Kernel: Save Task A to PCB_A
    Note over Kernel: Select Task B from RunQ
    Note over Kernel: Set CPU Base & Bounds
    Note over Kernel: Overwrite CPU epc = PCB_B
    Note over Kernel: Restore Task B from PCB_B
    Kernel->>TaskB: jalr r0 r0 15 (RTI)<br/>[Privilege drops to Ring 1]
```