These instructions do not exist in the CPU's hardware. The **Ink Assembler** automatically expands them into standard
instructions during compile time.

## Macros

| Syntax          | Expanded Form                                          | Notes                                                    |
|-----------------|--------------------------------------------------------|----------------------------------------------------------|
| `movi rA, #imm` | `lui rA, (imm >> 6)`<br/>`addi rA, rA, (imm & 0x003F)` | Loads a full 16-bit constant or label.                   |
| `lli rA, #imm`  | `addi rA, rA, (imm & 0x003F)`                          | Only loads the bottom 6 bits of an immediate.            |
| `push rA`       | `sw rA, r6, 0`<br/>`addi r6, r6, 1`                    | Pushes `rA` to the stack (stack `r6` grows **up**).      |
| `pop rA`        | `addi r6, r6, -1`<br/>`lw rA, r6, 0`                   | Pops the top of the stack into `rA`.                     |
| `call label`    | `movi r7, label`<br/>`jalr r7, r7, 0`                  | Jumps to the label and saves the return address in `r7`. |
| `ret`           | `jalr r0, r7, 0`                                       | Jumps to the return address stored in `r7`.              |
| `syscall #imm`  | `jalr r0, r0, imm`                                     | Triggers an OS trap using the `imm` as a syscall ID.     |
| `halt`          | `jalr r0, r0, 1`                                       | Halts the CPU (syscall 1).                               |
| `nop`           | `add r0, r0, r0`                                       | No operation (does nothing).                             |

## Assembler Directives

Directives instruct the assembler on how the final binary should be formatted. They are not executable instructions and
always start with a dot.

| Syntax     | Description                                                                                      |
|------------|--------------------------------------------------------------------------------------------------|
| `.fill X`  | Directly inserts a 16-bit number, label address, or ASCII string character into memory.          |
| `.space N` | Reserves `N` empty 16-bit words filled with `0x0000`. Perfect for arrays and stack allocations!! |