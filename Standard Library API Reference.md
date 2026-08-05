# Standard Library API Reference

The Ink Assembly Standard Library (`program files/lib/`) provides foundational software primitives for I/O, string
formatting, mathematical algorithms, memory manipulation, and dynamic heap allocation.

All library functions strictly conform to the **Pistachio VM ABI**:

* Arguments passed in **`r1`**, **`r2`**, **`r3`**.
* Primary return value in **`r1`**.
* Registers **`r4`**, **`r5`**, **`r6` (SP)**, and **`r7` (LR)** are preserved across calls (Callee-saved).

---

## 1. Dynamic Heap Allocation (`lib/alloc.lx`)

Implements a First-Fit dynamic memory allocator using an **Implicit Free List** with **Block Splitting** and a `0x0000`
End Sentinel.

### `heap_init`

* **Inputs:** None
* **Outputs:** None
* **Description:** Initialises the 1000-word (can be configured) heap memory space (`alloc_internal_heap_start`) and
  writes the end-of-heap
  sentinel. **Must be called at the beginning of `main` before calling `alloc`.**

### `alloc`

* **Inputs:** `r1` = Requested payload size (in words).
* **Outputs:** `r1` = Pointer to usable heap memory payload (or `0` if Out of Memory).
* **Description:** Finds the first free block meeting the requested size, aligns the block to an even word size, marks
  the header as USED, and splits leftover memory into a new FREE block.

### `free`

* **Inputs:** `r1` = Pointer to payload (returned by `alloc`).
* **Outputs:** None
* **Description:** Clears the USED flag in the block's 1-word header ($\text{pointer} - 1$), returning the memory block
  back to the
  free pool. Safe if passed a `0` (NULL) pointer.

---

## 2. Memory Block Operations (`lib/mem.lx`)

Functions for operating on contiguous blocks of 16-bit word RAM.

### `mem_set`

* **Inputs:** `r1` = Destination Pointer (`destination`), `r2` = Word Value, `r3` = Word Count
* **Outputs:** `r1` = Original `destination` pointer
* **Description:** Fills `count` sequential memory words starting at `destination` with `value`.

### `mem_cpy`

* **Inputs:** `r1` = Destination Pointer (`destination`), `r2` = Source Pointer (`source`), `r3` = Word Count
* **Outputs:** `r1` = Original `destination` pointer
* **Description:** Copies `count` words from `source` to `destination`. **Assumes `source` and `destination` do NOT
  overlap.**

### `mem_cmp`

* **Inputs:** `r1` = Pointer 1 (`pointer_1`), `r2` = Pointer 2 (`pointer_2`), `r3` = Word Count
* **Outputs:** `r1` = `0` if identical, or difference (`pointer_1_word - pointer_2_word`) at first mismatch.
* **Description:** Compares `count` words between two memory regions.

### `mem_mov`

* **Inputs:** `r1` = Destination Pointer (`destination`), `r2` = Source Pointer (`source`), `r3` = Word Count
* **Outputs:** `r1` = Original `destination` pointer
* **Description:** Copies `count` words from `source` to `destination`. **100% safe for overlapping buffers.**
  Automatically
  selects forward or backward copying based on pointer addresses.

---

## 3. Console Input / Output (`lib/io.lx`)

Interacts with the Terminal Console MMIO device (`0xFF00`–`0xFF02`).

### `prints`

* **Inputs:** `r1` = Pointer to null-terminated ASCII string.
* **Outputs:** None
* **Description:** Sequentially outputs characters to MMIO `0xFF00` until encountering `0x0000`.

### `readln`

* **Inputs:** `r1` = Pointer to pre-allocated static buffer.
* **Outputs:** `r1` = Original buffer pointer.
* **Description:** Polls MMIO `0xFF02` and reads keyboard characters into `r1` until the Enter key (`\n`, ASCII 10) is
  pressed. Null-terminates the string.

### `readln_dynamic`

* **Inputs:** None
* **Outputs:** `r1` = Pointer to heap-allocated string.
* **Description:** Reads user input of **arbitrary length** from STDIN, dynamically doubling heap capacity via `alloc`
  as the user types. **Caller must call `free` on `r1` when finished.**

---

## 4. String Manipulation (`lib/string.lx`)

Functions for operating on null-terminated ASCII strings.

### `str_len`

* **Inputs:** `r1` = String Pointer
* **Outputs:** `r1` = String length (word count excluding null-terminator)
* **Description:** Iterates until `0x0000` and calculates string character length.

### `str_cmp`

* **Inputs:** `r1` = String 1, `r2` = String 2
* **Outputs:** `r1` = `0` if strings match, or character difference on mismatch.
* **Description:** Performs lexicographical comparison of two null-terminated strings.

### `str_cpy`

* **Inputs:** `r1` = Destination Pointer, `r2` = Source Pointer
* **Outputs:** `r1` = Original destination pointer
* **Description:** Copies characters from `source` to `destination` until null-terminator is reached.

### `str_cat`

* **Inputs:** `r1` = Destination String, `r2` = Source String
* **Outputs:** `r1` = Original destination pointer
* **Description:** Seeks to the null-terminator of `destination` and appends `source` in-place. *(Requires `destination`
  buffer to have
  sufficient remaining capacity!)*

---

## 5. Formatting & Conversion (`lib/fmt.lx`)

### `itoa`

* **Inputs:** `r1` = 16-bit Signed Integer, `r2` = Destination Buffer Pointer
* **Outputs:** `r1` = Original buffer pointer
* **Description:** Converts a signed integer into a decimal ASCII string (e.g. `-1234` $\rightarrow$ `"-1234\0"`).
  Handles negative numbers and reverses digits in-place.

### `itox`

* **Inputs:** `r1` = 16-bit Integer, `r2` = Destination Buffer Pointer
* **Outputs:** `r1` = Original buffer pointer
* **Description:** Converts an integer into an uppercase Hexadecimal ASCII string (e.g. `0x30AF` $\rightarrow$
  `"30AF\0"`).

### `str_toi`

* **Inputs:** `r1` = Pointer to null-terminated decimal string (e.g., `"150\0"`)
* **Outputs:** `r1` = Converted 16-bit signed integer
* **Description:** Parses a decimal string and computes the integer value.

### `str_tox`

* **Inputs:** `r1` = Pointer to null-terminated hex string (e.g., `"1A4F\0"`)
* **Outputs:** `r1` = Converted 16-bit integer
* **Description:** Parses a hexadecimal string and computes the integer value.

---

## 6. Mathematical Algorithms (`lib/maths.lx`)

### `divide`

* **Inputs:** `r1` = Dividend, `r2` = Divisor
* **Outputs:** `r1` = Quotient ($r1 / r2$), `r3` = Remainder ($r1 \% r2$)
* **Description:** Executes deterministic **16-cycle Binary Long Division**.

### `multiply`

* **Inputs:** `r1` = Multiplicand A, `r2` = Multiplicand B
* **Outputs:** `r1` = Product ($r1 \times r2$)
* **Description:** Bitwise shift-and-add multiplication algorithm.

### `modulus`

* **Inputs:** `r1` = Dividend, `r2` = Divisor
* **Outputs:** `r1` = Remainder ($r1 \% r2$)
* **Description:** Calls `divide` and returns the remainder in `r1`.

### `random`

* **Inputs:** `r1` = Current Seed (or previous random value)
* **Outputs:** `r1` = Next pseudo-random number / updated seed
* **Description:** Linear Congruential Generator (LCG) using Knuth's
  constant ($X_{n+1} = (25173 \cdot X_n + 13849) \pmod{65536}$).

### `lessThan`

* **Inputs:** `r1` = Operand A, `r2` = Operand B
* **Outputs:** `r1` = `0x8000` (-32768) if $A < B$, or `0` if $A \ge B$.
* **Description:** Two's Complement subtraction comparison isolating bit 15 (Sign Bit).

---

## 7. SIMD Coprocessor Driver (`lib/packing.lx`)

Hardware Abstraction Layer for the **Packing Accelerator** MMIO device (`0xFF60`–`0xFF6C`).

### `padd`

* **Inputs:** `r1` = `ptrA` (4 words), `r2` = `ptrB` (4 words), `r3` = `ptrDest` (4 words)
* **Outputs:** None
* **Description:** Performs 4-wide parallel 16-bit addition ($rDest_i \leftarrow ptrA_i + ptrB_i$) using the Packing
  Accelerator.

### `psub`

* **Inputs:** `r1` = `ptrA`, `r2` = `ptrB`, `r3` = `ptrDest`
* **Outputs:** None
* **Description:** Performs 4-wide parallel 16-bit subtraction ($rDest_i \leftarrow ptrA_i - ptrB_i$).

### `pmul`

* **Inputs:** `r1` = `ptrA`, `r2` = `ptrB`, `r3` = `ptrDest`
* **Outputs:** None
* **Description:** Performs 4-wide parallel 16-bit multiplication ($rDest_i \leftarrow ptrA_i \times ptrB_i$).

### `padd8`

* **Inputs:** `r1` = `ptrA`, `r2` = `ptrB`, `r3` = `ptrDest`
* **Outputs:** None
* **Description:** Performs parallel 8x 8-bit SWAR addition across 4 words without carry-bit bleeding between byte
  pairs.

### `pdot`

* **Inputs:** `r1` = `ptrA`, `r2` = `ptrB`
* **Outputs:** `r1` = 16-bit scalar dot-product result
* **Description:** Calculates 4D Vector Dot Product ($\sum A_i \cdot B_i$) and returns the scalar sum in `r1`.

---