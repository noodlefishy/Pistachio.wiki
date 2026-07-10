# Core Instruction Set

The Pistachio Virtual Machine utilises a very minimal architecture. There is exactly **8 core instructions** executed by
hardware.  
(Note: If you are looking for `push`, `pop`, `call`, `movi` etc, please see the [[Pseudo-Instructions & Macros]] page :
3).

---

## Lazy reference guide

| Opcode | Syntax           | Operation                                                                               | Notes |
|--------|------------------|-----------------------------------------------------------------------------------------|-------|
| `add`  | `add rA rB rC`   | `rA <- rB + rC`                                                                         |       |
| `addi` | `nand rA rB imm` | `rA <- rB + imm`                                                                        |       |
| `nand` | `nand rA rB rC`  | `rA <- ~(rB & rC)`                                                                      |       |
| `lui`  | `lui rA imm`     | `rA <- imm & 0xFFC0`                                                                    |       |
| `lw`   | `lw rA, rB, imm` | `mem[rB. + imm] <- rA`                                                                  |       |
| `sw`   | `sw rA, rB, imm` | `rA <-  mem[rB. + imm]`                                                                 |       |
| `beq`  | `beq rA rB imm`  | `rA <- if (rA == rB) {<br/>   PC <- PC + 1 + imm<br/>    (if label, PC <- label)<br/>}` |       |
| `jalr` | `jalr rA rB imm` | `rA <-  rB rA <- pc + 1`                                                                |       |
