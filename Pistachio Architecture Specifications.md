# Pistachio Architecture Specifications

The **Pistachio Virtual Machine** is a custom 16-bit Reduced Instruction Set Computer (RISC) architecture heavily
inspired by the educational RiSC-16 by Bruce Jacob.  
It is designed to be minimalistic yet fully functional, even being capable of running a kernel.

---

## Core CPU Specifications

- **Word Size:** 16 bits: all registers, instructions, and data paths are exactly 16 bits wide.
- **Address Space:** 16-bit **word-addressed**.
  _(Note: Unlike modern x86/ARM processors which are byte-addressed, address `0x0001` in Pistachio refers to the second
  16-bit word in memory, not the second byte!!)._
- **Execution Model:** Fetch-Decode-Execute cycle (**Memory** and **Writeback** are omitted for now but will be added in
  future).

---

## The Register File

The Pistachio CPU contains **8 General Purpose Registers (only 5 which are usable)**, alongside two hidden internal
hardware registers used for control flow (pc & epc).

| Register            | Name            | Hardware Behavior                                                                               |
|:--------------------|:----------------|:------------------------------------------------------------------------------------------------|
| **`r0`**            | Zero Register   | **Hardwired to 0** - any read returns `0x0000`. Any write is silently ignored by the cpu.       |
| **`r1`** - **`r7`** | General Purpose | Standard read/write registers. (See the [[Calling Convention & ABI]] for software usage rules). |

### Internal / Hidden Registers

* **`pc` (Program Counter):** A 16-bit register holding the memory address of the next instruction to fetch.
* **`epc` (Exception Program Counter):** A 16-bit register that safely stores the `pc` whenever a software trap or
  hardware interrupt occurs, allowing the OS to resume the program later.

---

## Instruction Word Formats

Every instruction in the Pistachio ISA is exactly one word (16 bits) long. The bits are divided into three strictly
enforced layout formats: **RRR**, **RRI**, and **RI**.

### A. RRR-Type (Register-Register-Register)

Used for pure arithmetic and logic operations (`add`, `nand`).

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

Used for arithmetic with constants, memory access, and branching (`addi`, `lw`, `sw`, `beq`, `jalr`).

1. **Bits 15-13:** Opcode (3 bits)
2. **Bits 12-10:** Register A (3 bits)
3. **Bits 9-7:** Register B (3 bits)
4. **Bits 6-0:** Immediate Value (7 bits)

```text
 15 14 13 | 12 11 10 | 9  8  7 | 6  5  4  3  2  1  0
[ Opcode ]|[ Reg A  ]|[ Reg B ]|[  Signed Imm (7)  ]
```

> **Hardware Note:** The 7-bit immediate is **signed**. The CPU's ALU
> automatically **sign-extends** this value to 16 bits (ranging from `-64` to `63`) before using it in calculations or
> memory
> address offsets.

### C. RI-Type (Register-Immediate)

Used specifically for loading large immediate into the upper 10 bits of a register (`lui`).

* **Bits 15-13:** Opcode (3 bits)
* **Bits 12-10:** Register A / Destination (3 bits)
* **Bits 9-0:** Immediate Value (10 bits)

```text
 15 14 13 | 12 11 10 | 9  8  7  6  5  4  3  2  1  0
[ Opcode ]|[ Reg A  ]|[     Unsigned Imm (10)     ]
```

> **Hardware Note:** The 10-bit immediate is treated as **Unsigned** (ranging from `0` to `1023`).

---

## CPU Execution & Traps

During normal execution the CPU fetches the instruction from the `pc` register and increments by 1, decodes the bit
format,
and executes it. Although in certain situations a **Trap Mechanism** can be triggered, allowing OS functionality and
halts.

Traps can be triggered by the immediate in the `jalr` instruction, if it is a **non-zero field**

- **Halt (`jalr r0 r0 1`)**:
  A trap with the immediate of `1` sends a signal to the CPU to stop and print out register states.
- **Return from Traps/Interupts (`jalr r0, r0, 15`)**:
  A trap with the immediate of `15` is a special hardware trigger, it restores the `pc` back to the value inside of
  `epc` and switches from kernel mode to usermode.
- **Standard Traps (`jalr r0, r0, X`)**:
    1. Switch the CPU from `user mode` to `kernel mode`. 
    2. Save the current `pc` to the `epc` register.  
    3. Read the memory address at `TRAP ID` (from the kernel's vector table). 
    4. Set `pc` to that new address, then jump to the OS Trap Handler.  