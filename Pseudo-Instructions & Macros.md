Pseudo-instructions (macros) are high-level syntactical abstractions provided by the **Ink Assembler**. They do not
exist as physical opcodes in the Pistachio vm hardware. During compilation, the assembler automatically expands them
into sequences of the 8 core hardware instructions.

All macros are designed to be **atomic and non-destructive**: unless explicitly designed to mutate a register (like
`movi` or `pop`), they leave all other source registers and the Link Register (`r7`) 100% intact.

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

### Subtraction Expansion Modes

* **Self-Subtraction (`sub r1 r1 r1`):** Compiles to `add r1 r0 r0` (1 word).
* **Distinct Registers (`sub r1 r2 r3`):** Uses `r1` as scratchpad:
  `nand r1 r3 r3; add r1 r1 r2; addi r1 r1 1` (3 words).
* **Cumulative Subtraction (`sub r1 r1 r2`):** Uses a self-restoring 5-instruction sequence on `r2` to avoid stack
  overhead (5 words).

---

## 3. Logical Operations (`nand` Abstractions)

| Macro          | Expanded Form                       | Size (Words) | Description                                                                                 |
|:---------------|:------------------------------------|:------------:|:--------------------------------------------------------------------------------------------|
| `not rA rB`    | `nand rA rB rB`                     |      1       | Bitwise NOT ($rA \leftarrow \sim rB$).                                                      |
| `and rA rB rC` | `nand rA rB rC`<br/>`nand rA rA rA` |      2       | Bitwise AND ($rA \leftarrow rB \land rC$).                                                  |
| `or rA rB rC`  | *Self-restoring `nand` sequence*    |    2 or 4    | Bitwise OR ($rA \leftarrow rB \lor rC$). Temporarily negates `rB` and restores it in-place. |

---

## 4. Synthetic Control Flow & Branching

| Macro              | Expanded Form                          | Size (Words) | Description                                                                                            |
|:-------------------|:---------------------------------------|:------------:|:-------------------------------------------------------------------------------------------------------|
| `b target`         | `beq r0 r0 target`                     |      1       | Unconditional branch (auto-relaxes to a 3-word `jalr` trampoline if out of 7-bit range).               |
| `bne rA rB target` | `beq rA rB 1`<br/>`beq r0 r0 target`   |      2       | Branch if Not Equal. Skips the jump if $rA == rB$, otherwise jumps to `target` (auto-relaxes if long). |
| `blt rA rB target` | *Zero-side-effect comparison pipeline* |      18      | Branch if Less Than ($rA < rB$). Uses stack scratch buffers to preserve `r7` and source operands.      |
| `bgt rA rB target` | `blt rB rA target`                     |      18      | Branch if Greater Than ($rA > rB$). Identical to `blt` with `rA` and `rB` inverted.                    |

---

## 5. Subroutine & Stack Control

| Macro            | Expanded Form                          | Size (Words) | Description                                                          |
|:-----------------|:---------------------------------------|:------------:|:---------------------------------------------------------------------|
| `push rA`        | `sw rA [r6 + #0]`<br/>`addi r6 r6 #1`  |      2       | Pushes `rA` onto the ascending stack (`r6`).                         |
| `pop rA`         | `addi r6 r6 #-1`<br/>`lw rA [r6 + #0]` |      2       | Pops top of stack (`r6`) into `rA`.                                  |
| `pushm { List }` | `push rA; push rB; ...`                |     $2N$     | Pushes multiple registers onto the stack in left-to-right order.     |
| `popm { List }`  | `...; pop rB; pop rA`                  |     $2N$     | Pops multiple registers in **exact reverse order** to match `pushm`. |
| `call target`    | `movi r7 target`<br/>`jalr r7 r7 #0`   |      3       | Jumps to `target` and saves return address in `r7` (Link Register).  |
| `ret`            | `jalr r0 r7 #0`                        |      1       | Returns from subroutine using address in `r7`.                       |
| `syscall #imm`   | `jalr r0 r0 imm`                       |      1       | Triggers a software trap / system call (`imm > 1`).                  |
| `halt`           | `jalr r0 r0 #1`                        |      1       | Halts cpu execution loop (Trap `1`).                                 |
| `nop`            | `add r0 r0 r0`                         |      1       | No operation (performs zero-write to `r0`).                          |

---

## 6. Literals, Expressions & Assembler Directives

* **Character Literals:** Single-quoted characters (`'a'`, `'!'`, `'\n'`, `'\r'`, `'\t'`, `'\0'`, `'\\'`, `'\''`)
  evaluate to their 16-bit ascii codes.
* **Compile-Time Expressions:** Parenthesised integer expressions (`+`, `-`, `*`, `/`, unary `-`, nested `()`) work
  anywhere an immediate or directive size is expected, including relocatable offsets like `(my_array + 4)` or
  `($Pcb.size * 8)`.

| Directive              | Syntax                            | Description                                                                                          |
|:-----------------------|:----------------------------------|------------------------------------------------------------------------------------------------------|
| `.equ Name Value`      | `.equ SYS_YIELD 0x0001`           | Defines a compile-time constant referenced via `$Name` (`$SYS_YIELD`). Consumes zero memory words.   |
| `.struct Name { ... }` | `.struct Pcb { pState: 1 }`       | Computes sequential offsets (`$Pcb.pState`) and total struct size (`$Pcb.size`).                     |
| `.space N`             | `.space ($Pcb.size * 8)`          | Reserves `N` empty 16-bit words filled with `0x0000`.                                                |
| `.fill Val`            | `.fill 10` or `.fill (table + 4)` | Inserts a single 16-bit integer, constant, expression, or symbol address directly into memory.       |
| `.fill "Text"`         | `.fill "Hello\n"`                 | Inserts a null-terminated ascii string into sequential memory words.                                 |
| `.fill { List }`       | `.fill { 10 'A' $SBIT my_label }` | Inserts a sequence of space-separated literals, expressions, or labels (supports multi-line blocks). |

```

---

#### 3. `Magic 16 bit Reference.md`

```markdown
The **Ink Assembler** resolves compile-time constants prefixed with `$` (eg, `movi r1 $SBIT`).

> **Migration Notice (`MagicValues.kt` $\to$ `.equ`):**  
> User-defined constants declared with `.equ NAME value` and `.struct` offsets now use the `$` prefix natively across
> all linked files! Built-in constants from `MagicValues.kt` remain as a legacy fallback while phasing them out into an
> in-code library (`lib/constants.lx`). Any `.equ` declaration overrides the legacy table automatically.

## Maths & Logical Constants

Useful for 2's complement maths, boolean logic, and bitwise operations.

| Symbol  | Name        | Decimal  | Hex      | Description                                                                 |
|---------|-------------|----------|----------|-----------------------------------------------------------------------------|
| `$AONS` | All Ones    | `-1`     | `0xFFFF` | Represents -1, used for bitwise NOT operations.<br/>eg, `nand r1 r2 $AONS`. |
| `$SBIT` | Sign Bit    | `-32768` | `0x8000` | The 16th bit (MSB). Used to check if a 16-bit number is negative.           |
| `$MXIT` | Max Integer | `32767`  | `0x7FFF` | The largest possible signed 16-bit value.                                   |
| `$UNIT` | Unit Value  | `1`      | `0x0001` | The value 1. Useful for increments and 2's complement negation.             |

## Bitmasks

Used to isolate specific bits within a 16-bit word.

| Symbol   | Name                  | Decimal | Hex      | Mask Location  |
|----------|:----------------------|---------|----------|----------------|
| `$M_OC`  | Opcode Mask           | `-8192` | `0xE000` | Bits `15 - 13` |
| `$M_RA`  | Register A Mask       | `7168`  | `0x1C00` | Bits `12 - 10` |
| `$M_RB`  | Register B Mask       | `896`   | `0x0380` | Bits `9 - 7`   |
| `$M_RC`  | Register C Mask       | `7`     | `0x0007` | Bits `2 - 0`   |
| `$M_I7`  | Immediate 7-bit Mask  | `127`   | `0x007F` | Bits `6 - 0`   |
| `$M_I10` | Immediate 10-bit Mask | `1023`  | `0x03FF` | Bits `9 - 0`   |
| `$M_LB`  | Lower Byte Mask       | `255`   | `0x00FF` | Bits `7 - 0`   |
| `$M_UB`  | Upper Byte Mask       | `-256`  | `0xFF00` | Bits `15 - 8`  |

## Bit Shifts

Number of bits required to shift right to isolate instruction components.

| Symbol  | Name             | Decimal | Hex      |
|---------|:-----------------|---------|----------|
| `$S_OC` | Opcode Shift     | `13`    | `0x000D` |
| `$S_RA` | Register A Shift | `10`    | `0x000A` |
| `$S_RB` | Register B Shift | `7`     | `0x0007` |

## Hardware Limits

Boundaries for immediate fields in instructions.

| Symbol  | Name                             | Decimal | Hex      | Description                                                     |
|---------|----------------------------------|---------|----------|-----------------------------------------------------------------|
| `$HPLI` | Highest Positive Lower Immediate | `63`    | `0x003F` | The largest 7-bit signed value allowed in ADDI/LW/SW/BEQ.       |
| `$LNLI` | Lowest Negative Lower Immediate  | `-64`   | `0xFFC0` | The most negative 7-bit signed value allowed in ADDI/LW/SW/BEQ. |
| `$HUI`  | Highest Upper Immediate          | `1023`  | `0x03FF` | The largest 10-bit value allowed in an LUI instruction.         |