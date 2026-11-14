# Ink Assembly Style Guide & Conventions

This document establishes the official coding standards, formatting rules, and structural conventions for writing **Ink
Assembly** across the Pistachio ecosystem.

Following these rules ensures clean, readable, and portable code across all standard libraries, examples, and user
applications.

---

## 1. Punctuation & Spacing (The Core Rules)

### Rule 1.1: Commas Are Strictly Prohibited

Operands must be separated **only by single spaces**. Commas are treated as forbidden punctuation in idiomatic Ink
Assembly.

```assembly
// GOOD:
add r1 r2 r3
movi r1 10
sw r1 [r2 + #0]

// BAD (Never use commas):
add r1, r2, r3
movi r1, #10
sw r1, [r2 + #0]
```

### Rule 1.2: Strict Single-Space Separation

Use **exactly one space** between mnemonics, operands, memory brackets, and inline comments. Do not use columnar
alignment, tabs for operand alignment, or multiple consecutive spaces.

```assembly
// GOOD:
sw r3 [r7 + #2] // Store color
movi r1 10 // Initialize counter
add r1 r1 r2 // Accumulate sum

// BAD (Do not use columnar alignment or extra spaces):
sw   r3   [r7 + #2]     // Store color
movi r1   10            // Initialize counter
add  r1   r1   r2       // Accumulate sum
```

---

## 2. Labels, Scoping & Indentation

### Rule 2.1: Global Labels at Column 0

All global functions, exported symbols, and top-level data allocations must start at **column 0** (no leading
whitespace) and end with a colon:

```assembly
my_function:
my_global_data:
```

### Rule 2.2: Local Scoped Labels Must Start with a Dot and Be Tab-Indented

Branch targets, internal loops, and local labels **must start with a dot (`.`)** and be **indented by a single tab (
`\t`)**.

Instructions inside a scoped block should be indented by **two tabs (`\t\t`)**:

```assembly
// GOOD:
calculate_sum:
	movi r1 0
	movi r2 10

	.sum_loop:
		add r1 r1 r2
		subi r2 r2 1
		bne r2 r0 .sum_loop

	.done:
		ret

// BAD (Unindented dot-labels or space-indented labels):
calculate_sum:
.sum_loop:
    add r1 r1 r2
```

### Rule 2.3: Blank Lines Between Labels

Leave **at least one empty line** between subroutines, logical phases, and data definitions to keep code readable.

---

## 3. Numbers, Literals & Constants

### Rule 3.1: The Immediate Prefix (`#`)

* The `#` character is optional for decimal and hexadecimal numbers, but when used, keep it directly attached to the
  value without spaces:
  ```assembly
  addi r1 r1 1        // Good
  addi r1 r1 #1       // Good
  addi r1 r1 # 1      // BAD
  ```
* Negative numbers should attach the sign immediately:
  ```assembly
  addi r1 r1 -1       // Good
  addi r1 r1 #-1      // Good
  ```

### Rule 3.2: Directives Must Never Use `#`

Assembler directives like `.space` and `.fill` expect direct values or string/array literals. **Never prefix directive
arguments with `#`**:

```assembly
// GOOD:
stack: .space 100
my_const: .fill 42

// BAD:
stack: .space #100    // Compilation error or wrong sizing!
my_const: .fill #42
```

### Rule 3.3: Magic Constants Use `$`

Always prefix built-in compile-time constants and bitmasks with `$`:

```assembly
movi r2 $SBIT        // Sign Bit (0x8000)
movi r3 $MXIT        // Max 15-bit Integer (0x7FFF)
movi r4 $AONS        // All Ones (0xFFFF)
```

### Rule 3.4: Character Literals

Use single-quoted character literals instead of raw decimal ascii codes whenever working with text or terminal
characters:

```assembly
// GOOD:
movi r2 'h'
movi r2 '\n'

// AVOID:
movi r2 #104 // 'h'
movi r2 #10  // '\n'
```

### Rule 3.5: User-Defined Constants (`.equ`)

Declare compile-time constants with `.equ NAME value` (never prefix the declaration with `#`), and reference them with
`$`
so they stay visually distinct from memory labels:

```assembly
.equ CONS_OUT 0xFF00
.equ SYS_YIELD 0x0001

movi r1 $CONS_OUT
movi r1 $SYS_YIELD
```

### Rule 3.6: Compile-Time Arithmetic Expressions

Wrap compile-time expressions (`+`, `-`, `*`, `/`) in parentheses `(...)`. This keeps `[r1 + #0]` register addressing
unambiguous while allowing inline math for constants, sizes, and label offsets:

```assembly
.space ($Pcb.size * 8)
movi r1 (my_table + 4)
sw r2 [r1 + ($Pcb.pPid + 1)]
```

---

## 4. Memory & Addressing Syntax

### Rule 4.1: Explicit Bracket Notation

Always use explicit bracket syntax `[reg + #offset]` for load (`lw`) and store (`sw`) instructions:

```assembly
// GOOD:
lw r1 [r2 + #0]
sw r3 [r4 + #2]

// AVOID (Implicit addressing):
lw r1 r2 0
sw r3 r4 2
```

### Rule 4.2: Array Literals Use Single-Space Elements

When declaring arrays with `.fill { ... }`, separate all elements by a single space with **no commas**:

```assembly
// GOOD:
sprite_data:
	.fill { 0x0000 0xF800 0xF800 0x0000 }
	.fill { 0xF800 0xFFFF 0xFFFF 0xF800 }

// BAD:
sprite_data:
	.fill { 0x0000, 0xF800, 0xF800, 0x0000 }
```

### Rule 4.3: Struct Definitions (`.struct`)

Define structs using curly braces `{ ... }` with tab-indented `field: size` entries (defaulting to `1` word if omitted).
Allocate instances with `.space $Name.size` and index fields via `[$reg + $Name.field]`:

```assembly
.struct Pcb {
	pState: 1
	pPid: 1
	pNxpc: 1
}

pcb_table: .space ($Pcb.size * 8)

// Accessing instance pointer in r1:
sw r2 [r1 + $Pcb.pPid]
```

---

## 5. Subroutine Anatomy & ABI Compliance

### Rule 5.1: Bulk Stack Operations (`pushm` / `popm`)

When saving or restoring multiple registers in a subroutine prologue/epilogue, prefer `pushm` and `popm` with identical
register order—`popm` automatically reverses the pop sequence to preserve lifo stack integrity:

```assembly
my_subroutine:
	pushm { r7 r4 r5 }
	// ... body ...
	popm { r7 r4 r5 }
	ret
```

Every subroutine must follow the **Pistachio Calling Convention**:

1. **Arguments:** Passed in `r1`, `r2`, and `r3`.
2. **Return Value:** Placed in `r1` (and `r3` for secondary returns like remainders).
3. **Link Register (`r7`):** Must be preserved on the stack (`push r7`) if the subroutine calls *any* other function.
4. **Callee-Saved Registers (`r4`, `r5`):** If mutated, they must be saved on the stack in the prologue and restored in
   **exact reverse order** in the epilogue.

### Standard Subroutine Template

```assembly
// =============================================================================
// subroutine_name(r1: ShortArray, r2: Short) -> r1: Short
// =============================================================================
subroutine_name:
	// 1. Prologue
	push r7
	push r4
	push r5

	// 2. Body
	mov r4 r1 // Save arg1 to callee-saved scratchpad
	mov r5 r2 // Save arg2

	// ... algorithm logic ...

	mov r1 r4 // Put return value into r1

	// 3. Epilogue (Reverse order!)
	pop r5
	pop r4
	pop r7

	// 4. Return
	ret
```

---

## 6. Control Flow & The Long-Jump Rule

Hardware branch instructions (`beq`) and synthetic macros (`bne`, `blt`, `bgt`) use a signed 7-bit relative immediate:

$$-64 \le \text{offset} \le +63\text{ instructions}$$

### Rule 6.1: Use JALR Trampolines for Long Loops

If a loop body or conditional block exceeds 60 instructions, **do not branch directly to the target**. Use an inverted
condition to jump forward over a `jalr` absolute jump:

```assembly
	// GOOD (Long jump backwards to loop top):
	addi r4 r4 1
	movi r1 64
	blt r4 r1 .loop_step
	beq r0 r0 .loop_done

	.loop_step:
		movi r7 .long_loop_top
		jalr r0 r7 #0

	.loop_done:

	// BAD (Will throw a compiler error if loop > 63 instructions):
	addi r4 r4 1
	movi r1 64
	blt r4 r1 .long_loop_top
```

---

## 7. Standard Documentation Comments (InkDoc)

Because assembly provides no high-level type signatures, **InkDoc comments are mandatory for all public libraries and
subroutines**. Callers must be able to verify register usage, memory limits, and side effects without reading raw
machine code.

### 7.1 The InkDoc Type System (Kotlin Mapping)

To maintain direct alignment between the Kotlin emulator source code and assembly documentation, InkDoc signatures
mirror **Kotlin's type system**.

Because Pistachio's physical RAM is modelled as an array of 16-bit words (`ShortArray`), primitive array types in Kotlin
**are already memory pointers/references**.

| Assembly Concept               | Kotlin Annotation    | Meaning                            | Example                       |
|:-------------------------------|:---------------------|:-----------------------------------|:------------------------------|
| 16-bit Signed Integer          | `Short`              | Value in `[-32768, 32767]`         | Loop count, math result       |
| 16-bit Unsigned / Mask / Color | `UShort`             | Value in `[0, 65535]`              | RGB565 color, bitmasks        |
| Boolean Flag                   | `Boolean`            | `0` (false) or `1` (true)          | Condition check, pixel status |
| Memory Buffer Pointer          | `ShortArray`         | Pointer to contiguous 16-bit words | `mem_cpy` destination         |
| Unsigned Buffer Pointer        | `UShortArray`        | Pointer to raw unsigned words      | Sprite pixel array            |
| Single Variable Pointer        | `*T`                 | Pointer to a single word in RAM    | `headRef`, out-parameter      |
| Custom Struct / Object         | `LinkedList`, `Node` | Pointer to heap object descriptor  | Linked list handle            |
| Void / No Return               | `Unit`               | Returns nothing                    | Mutator subroutines           |

#### Rule 7.1.1: `String` vs `CharArray`

InkDoc makes a strict distinction between read-only string literals and mutable text buffers:

* Use **`String`** when the routine expects a **read-only, null-terminated text literal** (e.g. `prints`, format string
  in `printf`).
* Use **`CharArray`** when the routine expects a **mutable memory buffer** that will be written into (e.g. `readln`,
  destination buffer in `itoa`).

```assembly
// GOOD:
// prints(r1: String) -> Unit
// itoa(r1: Short, r2: CharArray) -> r1: CharArray
// printf(r1: String, r2: ShortArray) -> Unit
```

### 7.2 Module / File Header Template

Every library file in `program files/lib/` must begin with a standardised module block:

```assembly
// =============================================================================
// MODULE: Graphics Primitives (lib/gfx.lx)
//
// Description:
//   Hardware Abstraction Layer for the Pixastachio 64x64 RGB565 display.
//   Provides line drawing, shape rendering, canvas clearing, and text blitting.
//
// Dependencies:
//   - lib/maths.lx (multiply, divide)
//   - lib/constants.lx (internal_font_3x5)
//
// MMIO Resources:
//   - 0xFF03..0xFF0B (Pixastachio Display Controller & Gamepad Registers)
// =============================================================================
```

### 7.3 Full Subroutine Docblock

Use this format for all standard library routines and public API functions:

```assembly
// =============================================================================
// Subroutine: subroutine_name(r1: String, r2: ShortArray) -> r1: Short
//
// Description:
//   Detailed description of what the algorithm accomplishes.
//
// Inputs:
//   r1: String = Pointer to format string
//   r2: ShortArray = Array of argument words
//
// Outputs:
//   r1: Short = Primary return value
//   r3: Short = Secondary return value (if applicable)
//
// Registers:
//   Preserved: r4 r5 r6 r7 (Callee-saved / restored)
//   Clobbered: r2 r3 (Caller-saved registers modified without restoration)
//
// Memory & Ownership:
//   - Transfers heap ownership: Caller is responsible for calling free on r1.
//   - Destination buffer must have capacity >= N words.
//
// Preconditions:
//   - Heap must be initialized via heap_init before calling.
// =============================================================================
```

### 7.4 Compact Header (Leaf Functions)

For simple mathematical utilities or short helpers that do not allocate memory or call other subroutines:

```assembly
// -----------------------------------------------------------------------------
// gfx_draw_pixel(r1: Short, r2: Short, r3: UShort) -> Unit
// Plots an RGB565 color pixel at coordinates (x, y). Out-of-bounds clipped.
// Preserves: r4 r5 r6 r7
// -----------------------------------------------------------------------------
```

```assembly
// -----------------------------------------------------------------------------
// divide(r1: Short, r2: Short) -> (r1: Short, r3: Short)
// 16-cycle binary long division. Returns quotient in r1, remainder in r3.
// -----------------------------------------------------------------------------
```

### 7.5 Struct & Memory Layout Template

When defining structured objects in RAM or on the heap (such as linked list descriptors or process control blocks),
document the word offsets explicitly:

```assembly
// =============================================================================
// STRUCT: LinkedList (2 words)
//
// Layout:
//   [ptr + #0] : head (Node* or 0 for NULL)
//   [ptr + #1] : size (UShort count of active nodes)
//
// Node Layout (2 words):
//   [node + #0] : data (Short payload)
//   [node + #1] : next (Node* or 0 for NULL terminator)
// =============================================================================
```

---

## 8. Canonical Example

Here is a complete, pristine subroutine demonstrating every rule and InkDoc standard in harmony:

```assembly
// =============================================================================
// Subroutine: array_sum(r1: ShortArray, r2: Short) -> r1: Short
//
// Description:
//   Computes the 16-bit sum of all integers in a contiguous memory array.
//
// Inputs:
//   r1: ShortArray = Pointer to first element of the array
//   r2: Short = Number of elements to sum (length >= 0)
//
// Outputs:
//   r1: Short = 16-bit accumulated sum
//
// Registers:
//   Preserved: r4 r5 r6 r7
//   Clobbered: r2 r3
// =============================================================================
array_sum:
	push r4
	push r5

	mov r4 r1 // r4 = current array pointer (ShortArray)
	mov r5 r2 // r5 = countdown counter (Short)
	clr r1 // r1 = running sum (0)

	.sum_loop:
		beq r5 r0 .sum_done

		lw r2 [r4 + #0] // Read next element
		add r1 r1 r2 // sum += element

		addi r4 r4 1 // pointer++
		subi r5 r5 1 // count--
		beq r0 r0 .sum_loop

	.sum_done:
		pop r5
		pop r4
		ret
```

---

*"Clean code in assembly is the difference between a working computer and a self-inflicted segmentation fault."* 🥕