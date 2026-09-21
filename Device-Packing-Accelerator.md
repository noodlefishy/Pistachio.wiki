[<- Back to MMIO & Devices](https://github.com/noodlefishy/Pistachio/wiki/MMIO-&-Devices)

# Packing Accelerator (SIMD Coprocessor) Specification

The **Packing Accelerator** is a 4-wide hardware-accelerated SIMD (Single Instruction, Multiple Data) coprocessor. It
executes parallel arithmetic across 16-bit words or 8-bit packed sub-word pairs (SWAR) in a single hardware cycle.

## Overview

* **Device Name:** `Packing Accelerator`
* **Device ID:** `3`
* **Memory Address Range:** `0xFF60` – `0xFF6C` (13 words)

---

## Register Map

| Address Range       | Register Name | Access Type | Description                                               |
|:--------------------|:--------------|:------------|:----------------------------------------------------------|
| `0xFF60` – `0xFF63` | `VEC_A`       | Read/Write  | **Vector Input A:** 4 words ($A_0, A_1, A_2, A_3$).       |
| `0xFF64` – `0xFF67` | `VEC_B`       | Read/Write  | **Vector Input B:** 4 words ($B_0, B_1, B_2, B_3$).       |
| `0xFF68`            | `VEC_CMD`     | Write-Only  | **Command Register:** Triggers parallel math calculation. |
| `0xFF69` – `0xFF6C` | `VEC_RES`     | Read-Only   | **Vector Result:** 4 output words ($R_0, R_1, R_2, R_3$). |

---

## Command Operations (`VEC_CMD` = `0xFF68`)

Writing a command ID to `0xFF68` executes the operation across all vector slots simultaneously:

| Value | Mnemonic    | Operation                                                                                  | Description                                           |
|:-----:|:------------|:-------------------------------------------------------------------------------------------|:------------------------------------------------------|
|  `1`  | **`PADD`**  | $R_i \leftarrow A_i + B_i$                                                                 | Parallel 16-bit addition across 4 vector slots.       |
|  `2`  | **`PSUB`**  | $R_i \leftarrow A_i - B_i$                                                                 | Parallel 16-bit subtraction across 4 vector slots.    |
|  `3`  | **`PMUL`**  | $R_i \leftarrow A_i \times B_i$                                                            | Parallel 16-bit multiplication across 4 vector slots. |
|  `4`  | **`PDOT`**  | $R_0 \leftarrow \sum_{i=0}^3 (A_i \cdot B_i)$                                              | 4D Vector Dot Product. Sum is placed into $R_0$.      |
|  `5`  | **`PADD8`** | $R_i \leftarrow (A_{i\text{H}} + B_{i\text{H}}) \parallel (A_{i\text{L}} + B_{i\text{L}})$ | Parallel 8× 8-bit SWAR addition (no carry bleed).     |

---

## Ink Assembly Example: 4D Dot Product

$$\text{Result} = (A_0 \cdot B_0) + (A_1 \cdot B_1) + (A_2 \cdot B_2) + (A_3 \cdot B_3)$$

```assembly
// Calculates dot product of two 4-word vectors in memory
// Inputs: r1 = ptrVectorA, r2 = ptrVectorB
// Output: r1 = Scalar Result
dot_product_demo:
    push r7
    push r4
    push r5

    movi r4 0xFF60          // Base MMIO address

    // 1. Load Vector A into VEC_A (0xFF60 - 0xFF63)
    lw   r5 [r1 + #0]
    lw   r5 [r1 + #1]
    lw   r5 [r1 + #2]
    lw   r5 [r1 + #3]
    
    sw r5 [r4 + #0]
    sw r5 [r4 + #1]
    sw r5 [r4 + #2]
    sw r5 [r4 + #3]
    

    // 2. Load Vector B into VEC_B (0xFF64 - 0xFF67)
    lw   r5 [r2 + #0]
    lw   r5 [r2 + #1]
    lw   r5 [r2 + #2]
    lw   r5 [r2 + #3]

    sw r5 [r4 + #4]
    sw r5 [r4 + #5]
    sw r5 [r4 + #6]
    sw r5 [r4 + #7]


    // 3. Trigger Command 4: PDOT
    movi r5 #4
    sw   r5 [r4 + #8]       // VEC_CMD = 4

    // 4. Read scalar result from R0 (0xFF69)
    lw   r1 [r4 + #9]       // r1 = Dot product sum!

    pop  r5
    pop  r4
    pop  r7
    ret
```