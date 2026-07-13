The Pistachio Virtual Machine utilises a highly minimal architecture. There are exactly **8 core instructions** executed
by the hardware.  
*(Note: If you are looking for `push`, `pop`, `call`, `movi`, etc., please see the [[Pseudo-Instructions & Macros]]
page :3).*

---

## Core Instruction Table

| Opcode | Syntax             | Operation                            | Notes                                                               |
|--------|--------------------|--------------------------------------|---------------------------------------------------------------------|
| `add`  | `add rA rB rC`     | `rA <- rB + rC`                      | Integer addition.                                                   |
| `addi` | `addi rA rB #imm`  | `rA <- rB + imm`                     | `imm` is a 7-bit signed constant (-64 until 63).                    |
| `nand` | `nand rA rB rC`    | `rA <- ~(rB & rC)`                   | Bitwise logical NAND.                                               |
| `lui`  | `lui rA #imm`      | `rA <- imm << 6`                     | `imm` is a 10-bit unsigned constant (0 until 1023).                 |
| `lw`   | `lw rA [rB + imm]` | `rA <- mem[rB + imm]`                | Load a 16-bit word from memory.                                     |
| `sw`   | `sw rA [rB + imm]` | `mem[rB + imm] <- rA`                | Store a 16-bit word to memory.                                      |
| `beq`  | `beq rA rB label`  | `if (rA == rB) { PC <- PC + label }` | Branch PC-_relative_ if equal. The assembler handles label offsets. |
| `jalr` | `jalr rA rB #imm`  | `rA <- PC ; PC <- rB`                | Jump to absolute address. If `imm > 0`, trigger a System Trap!!     |

### Key

- `rA`, `rB`, `rC`: Source registers.
- `imm`: Immediate value (constant offset/address component).
- `mem[...]`: Memory address.
- `PC`: Program counter register.