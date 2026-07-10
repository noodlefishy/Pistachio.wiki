# Core Instruction Set

The Pistachio Virtual Machine utilises a very minimal architecture. There is exactly **8 core instructions** executed by
hardware.  
(Note: If you are looking for `push`, `pop`, `call`, `movi` etc, please see the [[Pseudo-Instructions & Macros]] page :
3).

---

## Lazy reference guide

| Opcode | Syntax           | Operation                                                             | Notes                                                               |
|--------|------------------|-----------------------------------------------------------------------|---------------------------------------------------------------------|
| `add`  | `add rA rB rC`   | `rA <- rB + rC`                                                       | Integer addition.                                                   |
| `addi` | `nand rA rB imm` | `rA <- rB + imm`                                                      | `imm` is a 7-bit signed constant (-64 until 63).                    |
| `nand` | `nand rA rB rC`  | `rA <- ~(rB & rC)`                                                    | Bitwise logical NAND.                                               |
| `lui`  | `lui rA imm`     | `rA <- imm & 0xFFC0`                                                  | `imm` is a 10-bit unasigned constant (0 until 1023).                |
| `lw`   | `lw rA, rB, imm` | `mem[rB. + imm] <- rA`                                                | Load a 16-bit word from memory.                                     |
| `sw`   | `sw rA, rB, imm` | `rA <-  mem[rB. + imm]`                                               | Store a 16-bit word to memory.                                      |
| `beq`  | `beq rA rB imm`  | `rA <- if (rA == rB) { PC <- PC + 1 + imm; (if label, PC <- label) }` | Branch PC-_relative_ if equal. The Assembler handles label offsets. |
| `jalr` | `jalr rA rB imm` | `rA <-  rB rA <- pc + 1`                                              | Jump to the absoulte address. If `imm > 0` trigger a System Trap.   |

### Key
- `rA`, `rB`, `rC`: Source registers. 
- `imm`: Immediate value (constant). 
- `mem[...]`: Physical memory addresses at `...`. 
- `PC`: Program counter. 