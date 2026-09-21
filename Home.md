# Welcome to the Pistachio & Ink Wiki ✨

> An educational, full-stack 16-bit RISC computing platform built completely from scratch in Kotlin.  
> Designed to **demystify low-level systems**, compiler design, computer architecture, and bare-metal programming.
---

## Architecture Overview

* **Word Size:** 16-bit native data paths, registers, and memory addresses.
* **Memory Model:** 64K words ($2^{16} = 65,536\text{ words}$) of **word-addressed** RAM (128 KB physical).
* **Minimal Core Hardware:** Only **8 hardware instructions** (`add`, `addi`, `nand`, `lui`, `lw`, `sw`, `beq`, `jalr`).
* **Register File:** 8 general-purpose registers (`r0`–`r7`) with strict ABI roles (`r0` hardwired to zero, `r6` stack
  pointer, `r7` link register).
* **Integrated Peripherals (MMIO):** Terminal Console (`0xFF00`), 64×64 RGB565 Pixastachio Display (`0xFF03`), and a
  4-wide parallel SIMD Coprocessor (`0xFF60`).

---

## Where Should I Start?

Choose your path depending on what you want to explore:

### 1. The Quick Start Track (Get it Running!)

* **[[Getting Started: Hello World]]** — Prerequisites, building with Gradle/Amper, and running your first `.lx`
  program.
* **[[CLI Commands & Usage]]** — The all-in-one `lx` driver: immediate execution (`-i`), building binaries (`-b`),
  disassembling (`-d`), and automated tests (`test`).
* **[[Interactive Debugger (lx-dbg) Reference]]** — Step through instructions live, inspect registers, and trace memory
  with the built-in GDB-style REPL.

### 2. The Hardware & Architecture Track

* **[[Pistachio Architecture Specifications]]** — Deep dive into the CPU registers, internal control lines (`pc`,
  `epc`), and instruction word bitfield encodings (RRR, RRI, RI).
* **[[Core Instruction Set]]** — Exact hardware opcode specs, bit encodings, and arithmetic behaviour.
* **[[Memory Mapping Specification]]** — The layout of physical memory: Vector Table (`0x0000`), Kernel (`0x0040`),
  Userland (`0x3000`), and MMIO (`0xFE00`).
* **[[MMIO & Devices]]** — Master hardware peripheral map and links to dedicated device specs (Console, 64×64 Display,
  SIMD Coprocessor, Timers, Disk).

### 3. The Ink Assembly Language Track

* **[[Ink Assembly Style Guide]]** — The official conventions: **zero commas**, **strict single-space separation**, and
  **tab-indented scoped labels**.
* **[[Calling Convention & ABI]]** — Register responsibilities, caller-saved vs. callee-saved registers, and stack
  linkage rules.
* **[[Pseudo-Instructions & Macros]]** — High-level synthetic instructions (`movi`, `call`, `ret`, `push`, `pop`, `sub`,
  `blt`, `bgt`, and the long-jump trampoline).
* **[[Magic 16 bit Reference]]** — Built-in compile-time constants and bitmasks (`$SBIT`, `$AONS`, `$UNIT`, `$M_RA`).
* **[[The Binary Long Division Algorithm]]** — How software calculates division in deterministic 16-cycle binary
  arithmetic without a hardware `div` instruction.

### 📚 4. Standard Library & Software Systems

* **[[Standard Library API Reference]]** — Complete documentation for all included libraries in `program files/lib/`:
    * `alloc.lx`: First-fit dynamic heap allocator with block splitting (`heap_init`, `alloc`, `free`).
    * `linked_list.lx`: Object-oriented linked list descriptors (`[head, size]`) with insert, remove, and traversal.
    * `gfx.lx`: 2D retro graphics engine (Bresenham lines, rectangles, circles, and sprite blitters).
    * `maths.lx`: Shift-and-add multiplication, binary long division, and LCG pseudo-random numbers.
    * `fmt.lx`: Integer-to-ASCII conversions (`itoa`, `itox`, `str_toi`) and a full `printf` implementation.
    * `string.lx` & `mem.lx`: String manipulation and overlap-safe memory block moves (`mem_mov`).

### ⚙️ 5. Toolchain & Operating System Design

* **[[The Parser & AST]]** — How human assembly text is lexed, parsed, and sized across AST passes.
* **[[The Two-Pass Linker]]** — Combining relocatable object files into LEAF binaries and patching relocations.
* **[[Loomy Executable Arbitrary Format (LEAF)]]** — The native binary format of the Pistachio VM.
* **[[Interrupt Handling]]** & **[[Context Switching]]** — Hardware traps, vector dispatch, privilege rings, and
  multi-process kernel scheduling.

---

## Companion Web Tools

The project includes standalone, offline single-file HTML tools designed specifically for Pistachio's strict Ink
Assembly formatting:

* **`tools/sprite_editor.html`** — A pixel-art canvas that exports 4×4, 8×8, and 16×16 sprites directly to comma-free
  RGB565 `.fill { ... }` blocks.
* **`tools/font_editor.html`** — A 3×5 micro-font editor pre-loaded with complete ASCII 32–90 tables for drawing text on
  the 64×64 display canvas.

---

## Project Roadmap

*[[Roadmap]]*!

---

*Made with 💛 & Kotlin. Many carrots were consumed during development 🥕🥕🥕*