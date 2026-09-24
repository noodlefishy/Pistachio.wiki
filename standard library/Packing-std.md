[← Back to Standard Library](https://github.com/noodlefishy/Pistachio/wiki/Standard-Library-API-Reference)

# SIMD Packing Accelerator Driver (`lib/packing.lx`)

The **Packing** library provides the software abstraction driver for the hardware **Packing Accelerator** coprocessor
(`0xFF60`–`0xFF6C`).

---

## API Summary

| Subroutine & Signature                                             |               Operation               | Description                                           | Clobbers |
|--------------------------------------------------------------------|:-------------------------------------:|-------------------------------------------------------|:--------:|
| `padd(r1: ShortArray, r2: ShortArray, r3: ShortArray) -> Unit`     |      $R_i \leftarrow A_i + B_i$       | Parallel 16-bit addition across 4 vector slots.       |   `r4`   |
| `psub(r1: ShortArray, r2: ShortArray, r3: ShortArray) -> Unit`     |      $R_i \leftarrow A_i - B_i$       | Parallel 16-bit subtraction across 4 vector slots.    |   `r4`   |
| `pmul(r1: ShortArray, r2: ShortArray, r3: ShortArray) -> Unit`     |    $R_i \leftarrow A_i \times B_i$    | Parallel 16-bit multiplication across 4 vector slots. |   `r4`   |
| `padd8(r1: UShortArray, r2: UShortArray, r3: UShortArray) -> Unit` |      $R_i \leftarrow A_i + B_i$       | Parallel 8× 8-bit SWAR addition (no carry bleed).     |   `r4`   |
| `pdot(r1: ShortArray, r2: ShortArray) -> r1: Short`                | $R_0 \leftarrow \sum (A_i \cdot B_i)$ | Computes 4D vector scalar dot product.                | `r2, r4` |