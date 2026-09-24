[← Back to Standard Library](https://github.com/noodlefishy/Pistachio/wiki/Standard-Library-API-Reference)

# Bitwise Logic & Shift Operations (`lib/logic.lx`)

The **Logic** library provides synthetic bitwise gates and logical/arithmetic shift routines synthesised from the
hardware `nand` and `add` instructions.

---

## API Summary

| Subroutine & Signature                    | Operation                  | Description                                   | Clobbers |
|-------------------------------------------|:---------------------------|-----------------------------------------------|:--------:|
| `shl(r1: Short, r2: Short) -> r1: Short`  | `r1 << r2`                 | Logical left shift by `r2` bits.              |   `r2`   |
| `shr(r1: Short, r2: Short) -> r1: Short`  | `r1 >> r2`                 | Logical right shift via division by $2^{r2}$. | `r2, r3` |
| `not(r1: Short) -> r1: Short`             | `~r1`                      | Bitwise NOT.                                  |   None   |
| `and(r1: Short, r2: Short) -> r1: Short`  | `r1 & r2`                  | Bitwise AND.                                  |   None   |
| `or(r1: Short, r2: Short) -> r1: Short`   | `r1 \|  r2`                | Bitwise OR.                                   |   None   |
| `xor(r1: Short, r2: Short) -> r1: Short`  | `(r1 & ~r2) \| (~r1 & r2)` | Bitwise XOR.                                  |   `r3`   |
| `nor(r1: Short, r2: Short) -> r1: Short`  | `~(r1 \| r2)`              | Bitwise NOR.                                  |   None   |
| `xnor(r1: Short, r2: Short) -> r1: Short` | `(r1 & r2) \| (~r1 & ~r2)` | Bitwise XNOR.                                 |   `r3`   |
| `nand(r1: Short, r2: Short) -> r1: Short` | `~(r1 & r2)`               | Bitwise NAND.                                 |   None   |-