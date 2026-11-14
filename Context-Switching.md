The **context switch**. A context switch is the process of pausing a running thread, saving its entire state (context),
and loading another thread's concurrently! So seamless that programs have no idea they were paused.

To achieve this on the 8-instruction architecture, the microkernel executes a very careful _choreographed_
register-saving dance using its **Vector Scratch Trampolines**.

---

## The Chicken & The Egg Problem

The main doom and gloom dilemma on minimalistic risc processors is: _how do you calculate the memory address to save the
register without overwriting those same registers you are trying to save?_

In Pistachio, we exploit the hardwired zero register.  
In a rri store instruction (`sw rA [rB + #imm]`), if $\text{rB} == \mathbf{r0}$, then:

$$\text{Address} = 0 + \text{imm} = \text{imm}$$

Because our immediate is 7 signed bits (up to `63`), **we can store directly into words `0x0000 - 0x003F`** (Vector
Space) without any register manipulation! It is fully stateless & safe.

```assembly
// In Vector Table: Save r1 to absolute address 0x003E with ZERO clobbered registers!
sw r1 [r0 + #62]

// Now r1 is completely free to act as our pcb memory pointer!!
movi r1 active_pcb
lw r1 [r1 + #0]

// Stash remaining registers directly into the pcb:
sw r2 [r1 + #4]     // pr2
sw r3 [r1 + #5]     // pr3
sw r4 [r1 + #6]     // pr4
sw r5 [r1 + #7]     // pr5
sw r6 [r1 + #8]     // pr6 (User sp)
sw r7 [r1 + #9]     // pr7 (User lr)

// Retrieve user r1 from scratch memory and store into pcb:
lw r2 [r0 + #62]
sw r2 [r1 + #3]     // pr1
```

## The 16-Word Process Control Block (`pcb`)

Each active Thread is governed by a contiguous **16-word pcb** in Ring 0:

| Offset | Field Identifier | Type   | Formal Semantics                                                                                                                                                   |
|:------:|:-----------------|:-------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `0x0`  | `pState`         | Word   | Bits 0..3: State ($0=\text{stFree}, 1=\text{stReady}, 2=\text{stRunning}, 3=\text{stBlocked}, 4=\text{stZombie}$)<br/>Bits 4..15: Ability bitmask (`lfFlags << 4`) |
| `0x1`  | `pPid`           | UShort | Process id ($1 \le \text{pid} \le 65535$, $0 = \text{Idle Thread}$)                                                                                                |
| `0x2`  | `pNxpc`          | Addr   | Thread resume instruction pointer (latched `epc`)                                                                                                                  |
| `0x3`  | `pr1`            | Word   | Context snapshot: `r1` (Arg 1 / Return value)                                                                                                                      |
| `0x4`  | `pr2`            | Word   | Context snapshot: `r2` (Arg 2)                                                                                                                                     |
| `0x5`  | `pr3`            | Word   | Context snapshot: `r3` (Arg 3)                                                                                                                                     |
| `0x6`  | `pr4`            | Word   | Context snapshot: `r4` (Callee-saved 1)                                                                                                                            |
| `0x7`  | `pr5`            | Word   | Context snapshot: `r5` (Callee-saved 2)                                                                                                                            |
| `0x8`  | `pr6`            | Addr   | Context snapshot: `r6` (User stack pointer `sp`)                                                                                                                   |
| `0x9`  | `pr7`            | Addr   | Context snapshot: `r7` (Link register `lr`)                                                                                                                        |
| `0xA`  | `pBase`          | Addr   | Physical memory partition lower base (`pbr`)                                                                                                                       |
| `0xB`  | `pLimit`         | Addr   | Partition size / logical upper limit (`plr`)                                                                                                                       |
| `0xC`  | `pTopHeap`       | Addr   | Current logical dynamic heap ceiling (`break`)                                                                                                                     |
| `0xD`  | `pQuantum`       | Short  | Remaining execution slice ticks                                                                                                                                    |
| `0xE`  | `pWaitId`        | Word   | Target pid or ipc rendezvous partner                                                                                                                               |
| `0xF`  | `pNext`          | Addr   | Memory link to next pcb in ready queue                                                                                                                             |

```mermaid
sequenceDiagram
    autonumber
    actor ThreadA as User Mode (Thread A)
    participant Kernel as Kernel Mode (Ring 0)
    actor ThreadB as User Mode (Thread B)
    ThreadA ->> Kernel: Hardware irq / Trap<br/>[cpu latches epc = pc]
    Note over Kernel: Save Thread A to pcb A
    Note over Kernel: Select Thread B from RunQ
    Note over Kernel: Set cpu pbr & plr
    Note over Kernel: Overwrite cpu epc = pNxpc (B)
    Note over Kernel: Restore Thread B from pcb B
    Kernel ->> ThreadB: jalr r0 r0#15 (vRti)<br/>[Privilege drops to Ring 1]
```