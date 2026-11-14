The **Pistachio Virtual Machine** is a custom 16-bit Reduced Instruction Set Computer (`risc`) architecture heavily
inspired by the educational RiSC-16 by Bruce Jacob. It is designed to be minimalistic yet fully functional, even capable
of running a microkernel!!

---

## Core Architecture Specifications

- **Word Size:** 16 bits. All registers, instructions, and data paths are exactly 16 bits wide.
- **Address Space:** 16-bit **word-addressed**.  
  _(Note: Unlike modern byte-addressed processors, address `0x0001` in Pistachio refers to the second 16-bit word in
  memory, not the second byte!!)._
- **Execution Rings:** There are two hardware privilege levels:
    - **Ring 0 (Kernel Mode):** Full, unrestricted access to all $2^{16}$ physical memory words and mmio registers.
    - **Ring 1 (User Mode):** Isolated via hardware **base and limit** (`pbr` / `plr`) translation.
- **Execution Model:** Fetch-Decode-Execute-Memory-Writeback cycle with hardware traps.

---

## The Register File

The Pistachio cpu contains **8 General Purpose Registers**, alongside five internal system registers used for control
flow, interrupt masking, and memory isolation.

| Register            | Name            | Hardware Behaviour                                                                          |
|:--------------------|:----------------|:--------------------------------------------------------------------------------------------|
| **`r0`**            | Zero Register   | **Hardwired to 0** - any read returns `0x0000`. Writes are silently ignored by the cpu.     |
| **`r1`** - **`r7`** | General Purpose | Standard read/write registers. (See [[Calling Convention & ABI]] for software usage rules). |

### Internal / Hidden Registers

- **`pc` (Program Counter):** A 16-bit register holding the memory address of the next instruction to fetch (physical in
  Ring 0; logical offset from `pbr` in Ring 1).
- **`epc` (Exception Program Counter):** A 16-bit register that stores the `pc` when a software trap or hardware
  interrupt occurs, allowing the kernel to resume execution later.
- **`pbr` (Partition Base Register):** A 16-bit physical address offset added automatically to valid Ring 1 memory
  accesses.
- **`plr` (Partition Limit Register):** A 16-bit logical upper limit (partition size). If an unprivileged instruction
  accesses a logical address $\ge \text{plr}$ (outside authorised mmio), the cpu aborts writeback and triggers `vSegv`
  (`0x03`) :C.
- **`flags` (Status Flags):** Internal interrupt control register (Bit 0 enables/masks hardware `pic` interrupt
  dispatch).

---

## Hardware Base & Limit Translation (Ring 1)

When the cpu executes in User Mode (**Ring 1**), every instruction fetch, load (`lw`), and store (`sw`) follows three
rules:

1. **Authorised mmio Bypass:** If a data load or store targets a peripheral window inside `0xFE00`–`0xFFFF` and the
   active thread holds the matching `ablDev*` capability bit in `pState`, hardware bypasses `pbr`/`plr` translation and
   routes directly to that device. System control registers (`0xFFE0`–`0xFFE3`), `pit` (`0xFF10`–`0xFF13`), and `pic`
   (`0xFF20`–`0xFF23`) remain strictly Ring 0 only. Unauthorised mmio access traps to `vSegv` (`0x03`).
2. **Logical Limit Check:** Otherwise, the hardware checks $0 \le \text{Logical Address} < \text{plr}$. If
   $\text{Logical Address} \ge \text{plr}$, execution aborts and traps to `vSegv` (`0x03`).
3. **Physical Translation:** Valid accesses translate via:
   $$\text{Physical Address} = \text{Logical Address} + \text{pbr}$$

---

## Instruction Word Formats

Every instruction in the Pistachio instruction set is exactly one word (16 bits) long, divided into three strictly
enforced layout formats: **rrr**, **rri**, and **ri**.

### A. rrr-Type (Register-Register-Register)

Used for arithmetic and logic operations (`add`, `nand`).

1. **Bits 15-13:** Opcode (3 bits)
2. **Bits 12-10:** Register A / Destination (3 bits)
3. **Bits 9-7:** Register B / Operand 1 (3 bits)
4. **Bits 6-3:** *Unused (Must be 0)* (4 bits)
5. **Bits 2-0:** Register C / Operand 2 (3 bits)

```text
 15 14 13 | 12 11 10 | 9  8  7 | 6  5  4  3 | 2  1  0
[ Opcode ]|[ Reg A  ]|[ Reg B ]|[  unused  ]|[ Reg C ]
```

### B. rri-Type (Register-Register-Immediate)

Used for constant arithmetic, memory access, and branching (`addi`, `lw`, `sw`, `beq`, `jalr`).

1. **Bits 15-13:** Opcode (3 bits)
2. **Bits 12-10:** Register A (3 bits)
3. **Bits 9-7:** Register B (3 bits)
4. **Bits 6-0:** Immediate Value (7 bits)

```text
 15 14 13 | 12 11 10 | 9  8  7 | 6  5  4  3  2  1  0
[ Opcode ]|[ Reg A  ]|[ Reg B ]|[  Signed Imm (7)  ]
```

> **Hardware Note:** The 7-bit immediate is **signed**. The alu automatically **sign-extends** this value to 16 bits
> (ranging from `-64` to `63`) before using it in calculations.

### C. ri-Type (Register-Immediate)

Used specifically for loading constants into the upper 10 bits of a register (`lui`).

* **Bits 15-13:** Opcode (3 bits)
* **Bits 12-10:** Register A / Destination (3 bits)
* **Bits 9-0:** Immediate Value (10 bits)

```text
 15 14 13 | 12 11 10 | 9  8  7  6  5  4  3  2  1  0
[ Opcode ]|[ Reg A  ]|[     Unsigned Imm (10)     ]
```

> **Hardware Note:** The 10-bit immediate is treated as **unsigned** (ranging from `0` to `1023`).

---

## Cpu Execution & Traps

During normal execution, the cpu fetches the instruction from the address in `pc` (translated by `pbr` in Ring 1),
increments `pc` by 1, decodes, and executes. A **Trap Mechanism** is triggered if the immediate in a `jalr` instruction
is **non-zero**.

- **Halt (`jalr r0, r0, #1`)**:
    - Trap `1` (`vPanic`) stops the cpu and prints register states.
- **Return from Interrupt (`jalr r0, r0, #15`)**:
    - Immediate `15` is the hardware `vRti` trigger. It restores `pc = epc`, drops privileges back to Ring 1, and
      re-enables hardware interrupts.
- **Standard Traps (`jalr r0, r0, #X`)**:
    1. Switch cpu from Ring 1 to Ring 0 and mask external interrupts.
    2. Save current `pc` into `epc`.
    3. Read target address at vector `X` from Vector Space (`0x0000`–`0x003F`).
    4. Set `pc` to that address to jump into the kernel handler!!
