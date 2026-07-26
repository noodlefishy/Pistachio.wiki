Pseudo-instructions (macros) are high-level syntactical abstractions provided by the **Ink Assembler**. They do not
exist as physical opcodes in the Pistachio VM hardware. During compilation, the assembler automatically expands them
into sequences of the 8 core hardware instructions

All macros are designed to be **atomic and non-destructive**: unless explicitly designed to mutate a register (like
`movi` or `pop`), they leave all other source registers and the Link Register (`r7`) 100% intact

---

## 1. Data Movement & Register Operations

| Macro           | Expanded Form                                        | Size (Words) | Description                                                             |
|:----------------|:-----------------------------------------------------|:------------:|:------------------------------------------------------------------------|
| `movi rA, #imm` | `lui rA, (imm >> 6)`<br/>`addi rA, rA, (imm & 0x3F)` |      2       | Loads a full 16-bit constant or symbol memory address into `rA`.        |
| `lli rA, #imm`  | `addi rA, rA, (imm & 0x3F)`                          |      1       | Adds the lower 6 bits of an immediate to `rA`. (Meant to follow `lui`). |
| `mov rA, rB`    | `add rA, rB, r0`                                     |      1       | Copies the contents of register `rB` into register `rA`.                |
| `clr rA`        | `add rA, r0, r0`                                     |      1       | Clears register `rA` (sets value to `0x0000`).                          |

---

## 2. Arithmetic Macros

| Macro               | Expanded Form            | Size (Words) | Description                                                                                  |
|:--------------------|:-------------------------|:------------:|:---------------------------------------------------------------------------------------------|
| `subi rA, rB, #imm` | `addi rA, rB, -imm`      |      1       | Subtracts a 7-bit immediate (-64 to 63) from `rB` and stores in `rA`.                        |
| `sub rA, rB, rC`    | *Compile-time selection* |  1, 3, or 5  | Performs $rA \leftarrow rB - rC$ using Two's Complement math without modifying `rB` or `rC`. |

### Subtraction Expansion Modes:

* **Self-Subtraction (`sub r1, r1, r1`):** Compiles to `add r1, r0, r0` (1 word).
* **Distinct Registers (`sub r1, r2, r3`):** Uses `r1` as scratchpad:
  `nand r1, r3, r3; add r1, r1, r2; addi r1, r1, 1` (3 words).
* **Cumulative Subtraction (`sub r1, r1, r2`):** Uses a self-restoring 5-instruction sequence on `r2` to avoid stack
  overhead (5 words).

---

## 3. Logical Operations (NAND Abstractions)

| Macro            | Expanded Form                           | Size (Words) | Description                                                                                 |
|:-----------------|:----------------------------------------|:------------:|:--------------------------------------------------------------------------------------------|
| `not rA, rB`     | `nand rA, rB, rB`                       |      1       | Bitwise NOT ($rA \leftarrow \sim rB$).                                                      |
| `and rA, rB, rC` | `nand rA, rB, rC`<br/>`nand rA, rA, rA` |      2       | Bitwise AND ($rA \leftarrow rB \land rC$).                                                  |
| `or rA, rB, rC`  | *Self-restoring NAND sequence*          |    2 or 4    | Bitwise OR ($rA \leftarrow rB \lor rC$). Temporarily negates `rB` and restores it in-place. |

---

## 4. Synthetic Control Flow & Branching

| Macro                | Expanded Form                            | Size (Words) | Description                                                                                               |
|:---------------------|:-----------------------------------------|:------------:|:----------------------------------------------------------------------------------------------------------|
| `bne rA, rB, target` | `beq rA, rB, 1`<br/>`beq r0, r0, target` |      2       | Branch if Not Equal. Skips the jump if $rA == rB$, otherwise jumps to `target`.                           |
| `blt rA, rB, target` | *Zero-side-effect comparison pipeline*   |      18      | Branch if Less Than ($rA < rB$). Uses stack scratch buffers to guarantee $r7$ and operands are preserved. |
| `bgt rA, rB, target` | `blt rB, rA, target`                     |      18      | Branch if Greater Than ($rA > rB$). Identical to `blt` with $rA$ and $rB$ inverted.                       |

---

## 5. Subroutine & Stack Control

| Macro          | Expanded Form                           | Size (Words) | Description                                                         |
|:---------------|:----------------------------------------|:------------:|:--------------------------------------------------------------------|
| `push rA`      | `sw rA, [r6 + 0]`<br/>`addi r6, r6, 1`  |      2       | Pushes `rA` onto the ascending stack (`r6`).                        |
| `pop rA`       | `addi r6, r6, -1`<br/>`lw rA, [r6 + 0]` |      2       | Pops top of stack (`r6`) into `rA`.                                 |
| `call target`  | `movi r7, target`<br/>`jalr r7, r7, 0`  |      3       | Jumps to `target` and saves return address in `r7` (Link Register). |
| `ret`          | `jalr r0, r7, 0`                        |      1       | Returns from subroutine using address in `r7`.                      |
| `syscall #imm` | `jalr r0, r0, imm`                      |      1       | Triggers an OS Trap/Interrupt ($imm > 1$).                          |
| `halt`         | `jalr r0, r0, 1`                        |      1       | Halts CPU execution loop (Syscall 1).                               |
| `nop`          | `add r0, r0, r0`                        |      1       | No operation (performs zero-write to `r0`).                         |

---

## 6. Assembler Directives

Directives inform the assembler and linker how to format memory and binary payloads.

| Directive        | Syntax                          | Description                                                                                          |
|:-----------------|:--------------------------------|:-----------------------------------------------------------------------------------------------------|
| `.space N`       | `.space 30`                     | Reserves `N` empty 16-bit words filled with `0x0000`.                                                |
| `.fill Val`      | `.fill 10` or `.fill my_label`  | Inserts a single 16-bit integer or symbol memory address directly into RAM.                          |
| `.fill "Text"`   | `.fill "Hello\n"`               | Inserts a null-terminated ASCII string into sequential memory words.                                 |
| `.fill { List }` | `.fill { 10 20 0x30 my_label }` | **Array Literal Syntax:** Inserts a sequence of space/comma-separated numbers or labels into memory. |