The **Pistachio Virtual Machine** is a custom 16-bit Reduced Instruction Set Computer (RISC) architecture heavily
inspired by the educational RiSC-16 by Bruce Jacob. It is designed to be minimalistic yet fully functional, even capable
of running a kernel!!

---

## Core CPU Specifications

- **Word Size:** 16 bits. All registers, instructions, and data paths are exactly 16 bits wide.
- **Address Space:** 16-bit **word-addressed**.  
  _(Note: Unlike modern x86/ARM processors which are byte-addressed, address `0x0001` in Pistachio refers to the second 16-bit word in memory, not the second byte!!)._
- **Execution Rings:** There are two hardware privilege levels:
	- **Ring 0 (Kernel Mode):** Full access, zero restriction access to all $2^{16}$ physical memory words and MMIO registers
	- **Ring 1 (User Mode):** Isolated via hardware **base and bounds** translation
- **Execution Model:** Fetch-Decode-Execute-Memory-Writeback cycle with hardware traps

---

## The Register File

The Pistachio CPU contains **8 General Purpose Registers**, alongside two hidden hardware registers used for control
flow.

| Register            | Name            | Hardware Behavior                                                                           |
|:--------------------|:----------------|:--------------------------------------------------------------------------------------------|
| **`r0`**            | Zero Register   | **Hardwired to 0** - any read returns `0x0000`. Writes are silently ignored by the CPU.     |
| **`r1`** - **`r7`** | General Purpose | Standard read/write registers. (See [[Calling Convention & ABI]] for software usage rules). |

### Internal / Hidden Registers

- **`pc` (Program Counter):** A 16-bit register holding the memory address of the next instruction to fetch.
- **`epc` (Exception Program Counter):** A 16-bit register that stores the `pc` when a software trap or hardware interrupt occurs, allowing the kernel to resume execution later.
- **`pbr` (Partition Base Register):** A 16-bit physical address offset added automatically to all user mode memory access.
- **`plr` (Partition Limit Register):** A 16-bit physical ceiling. If an unprivileged instruction accesses an address $\ge \text{plr}$, the cpu shall abort writeback and trigger a segmentation fault :C.


---


## Hardware Base & Bounds Translation (Ring 1)
When the cpu executes in user mode (ring 1), every instruction fetch, load (`lw`), and store (`sw`) is translated in hardware.

$$
\text{Physical Address} = \text{Logical Address} + \text{Partition Base} 
$$
If $\text{Physical Address} \ge \text{Partition Limit (plr)}$ or attempts to access kernel space, the instruction aborts and the cpu traps `0x0003` (`VEC_SEGV`)


## Instruction Word Formats

Every instruction in the Pistachio ISA is exactly one word (16 bits) long. The bits are divided into three strictly enforced layout formats: **RRR**, **RRI**, and **RI**.

### A. RRR-Type (Register-Register-Register)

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

### B. RRI-Type (Register-Register-Immediate)

Used for constant arithmetic, memory access, and branching (`addi`, `lw`, `sw`, `beq`, `jalr`).

1. **Bits 15-13:** Opcode (3 bits)
2. **Bits 12-10:** Register A (3 bits)
3. **Bits 9-7:** Register B (3 bits)
4. **Bits 6-0:** Immediate Value (7 bits)

```text
 15 14 13 | 12 11 10 | 9  8  7 | 6  5  4  3  2  1  0
[ Opcode ]|[ Reg A  ]|[ Reg B ]|[  Signed Imm (7)  ]
```

> **Hardware Note:** The 7-bit immediate is **signed**. The CPU's ALU automatically **sign-extends** this value to 16
> bits (ranging from `-64` to `63`) before using it in calculations.

### C. RI-Type (Register-Immediate)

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

## CPU Execution & Traps

During normal execution, the CPU fetches the instruction from the address in `pc`, increments `pc` by 1, decodes, and
executes. A **Trap Mechanism** is triggered if the immediate in a `jalr` instruction is **non-zero**.

- **Halt (`jalr r0, r0, 1`)**:
	- A trap with immediate `1` stops the cpu and prints register states.
- **Return from Interrupt (`jalr r0, r0, 15`)**:
	- Immediate `15` is the hardware `RTI` trigger. It restores `pc = epc` and drops privileges back to user mode and re-enabled hardware interrupts
- **Standard Traps (`jalr r0, r0, X`)**:
    1. Switch CPU from user mode to kernel mode.
    2. Save current `pc` to the `epc` register.
    3. Read target address at `TRAP ID` from the vector table.
    4. Set `pc` to that address to jump into the OS Trap Handler!!