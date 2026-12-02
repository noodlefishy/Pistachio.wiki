# Welcome to the Pistachio & Ink Wiki ✨

> An educational, full-stack 16-bit `risc` computing platform built completely from scratch in Kotlin.  
> Designed to **demystify low-level systems**, compiler design, computer architecture, and bare-metal programming.
---


## Architecture Overview

* **Word Size:** 16-bit native data paths, registers, and memory addresses.
* **Memory Model:** 64K words ($2^{16} = 65,536\text{ words}$) of **word-addressed** memory (128 KB physical).
* **Minimal Core Hardware:** Only **8 hardware instructions** (`add`, `addi`, `nand`, `lui`, `lw`, `sw`, `beq`, `jalr`).
* **Register File:** 8 general-purpose registers (`r0`–`r7`) with strict roles (`r0` hardwired to zero, `r6` ascending
  stack pointer, `r7` link register), plus hidden `pc`, `epc`, `pbr`, and `plr`.
* **Integrated Peripherals (`mmio`):** Terminal Console (`0xFF00`), 64×64 RGB565 Pixastachio Display (`0xFF03`), Timer
  (`0xFF10`), Interrupt Controller (`0xFF20`), dma (`0xFF30`), 4-wide parallel SIMD Coprocessor (`0xFF60`), and Socket
  Controller (`0xFF70`).

---

## Where Should I Start?

Choose your path depending on what you want to explore:

### 1. The Quick Start Track (Get it Running!)

* **[[Getting Started: Hello World]]** — Prerequisites, building with Gradle, and running your first `.lx` program.
* **[[CLI Commands & Usage]]** — The all-in-one `lx` driver: immediate execution (`-i`), building `.ln` binaries (`-b`),
  disassembling (`-d`), kernel boot (`-os`), and profiling (`--profile`).
* **[[Interactive Debugger (lx-dbg) Reference]]** — Step through instructions live, inspect registers, and trace memory
  with the built-in interactive prompt.
* **[[VS Code Extension]]** — Syntax highlighting, workspace label/`$struct` completions, InkDoc & MMIO hovers,
  navigation, and **[[Ink Extension Diagnostics]]**.


### 2. The Hardware & Architecture Track

* **[[Pistachio Architecture Specifications]]** — Deep dive into the cpu registers, Ring 0/Ring 1 `pbr`/`plr`
  translation, and instruction word bitfield encodings (`rrr`, `rri`, `ri`).
* **[[Core Instruction Set]]** — Exact hardware opcode specs, bit encodings, and arithmetic behaviour.
* **[[Memory Mapping Specification]]** — Layout of physical memory: Vector Space (`0x0000`), Supervisor (`0x0040`), Jit
  Synthesis (`0x2C00`), Boot Window (`0x2E00`), User Partitions (`0x3000`), and mmio (`0xFE00`).
* **[[MMIO & Devices]]** — Master hardware peripheral map and links to dedicated device specs (Console, 64×64 Display,
  Packing Accelerator, Timer, Interrupt Controller, Disk).

### 3. The Ink Assembly Language Track

* **[[Ink Assembly Style Guide]]** — The official conventions: **zero commas**, **strict single-space separation**, and
  **tab-indented scoped labels**.
* **[[Calling Convention & ABI]]** — Register responsibilities, caller-saved vs. callee-saved registers, ascending stack
  rules, and `argc`/`argv` startup frames.
* **[[Pseudo-Instructions & Macros]]** — High-level synthetic instructions (`movi`, `call`, `ret`, `push`, `pop`, `sub`,
  `blt`, `bgt`, and long-jump trampolines).
* **[[Magic 16 bit Reference]]** — Built-in compile-time constants and bitmasks (`$SBIT`, `$AONS`, `$UNIT`, `$M_RA`).
* **[[The Binary Long Division Algorithm]]** — Deterministic 16-cycle binary division without a hardware `div`
  instruction.

### 4. Standard Library & Software Systems

* **[[Standard Library API Reference]]** — Complete documentation for all libraries in `program files/lib/`:
    * `alloc.lx`: First-fit dynamic heap allocator with block splitting and `sysBrk` expansion.
    * `linked_list.lx`: Object-oriented linked list descriptors (`[head, size]`).
    * `gfx.lx`: 2D retro graphics engine (Bresenham lines, rectangles, and sprite blitters).
    * `maths.lx`: Shift-and-add multiplication, binary long division, and weighted pseudo-random arrays.
    * `fmt.lx`: Integer-to-ascii conversions (`itoa`, `itox`, `str_toi`) and `printf`.
    * `networking.lx` & `time.lx`: Hardware udp/tcp sockets and millisecond delays (`sleep_ms`).
    * `string.lx` & `mem.lx`: String manipulation and dma-accelerated memory moves.

### 5. Toolchain & Operating System (Microkernel)

* **[[The Parser & AST]]** — How assembly text is lexed, parsed, and branch-relaxed across passes.
* **[[The Two-Pass Linker]]** — Combining object files into logical `0x0000`-origin Leaf v2 (`.ln`) binaries.
* **[[Loomy Executable Arbitrary Format (LEAF)]]** — The native `.ln` executable format and ability masks.
* **[[Microkernel Core Specification]]** — Rings, vector table, 16-word `pcb` layout, scheduler, and 12 syscalls.
* **[[Virtual Memory & Process Isolation Specification]]** — `pbr`/`plr` partitioning, mmio capability bypass, and
  `sysVmCopy`.
* **[[Microkernel File System Server Protocol]]** — Userland `fsSrv.ln`, 256-word sector disk format (`0xF11E`), and ipc
  streaming.
* **[[Interactive Shell Specification]]** — Command interpreter (`psh.ln`), redirection, and binary spawning.
* **[[System Bootstrapping & Init Flow]]** — Ramdisk boot flow from cold reset to `pish>`.
* **[[Context Switching]]**, **[[Interrupt Handling]]**, & **[[Ideas]]** — Register scratch tricks, vector dispatch, and
  experimental fast-paths.

---

## Companion Web Tools

The project includes standalone, offline single-file HTML tools designed specifically for Pistachio's strict Ink
Assembly formatting:

* **`tools/sprite_editor.html`** — A pixel-art canvas that exports 4×4, 8×8, and 16×16 sprites directly to comma-free
  RGB565 `.fill { ... }` blocks.
* **`tools/font_editor.html`** — A 3×5 micro-font editor preloaded with complete ASCII 32–90 tables for drawing text on
  the 64×64 display canvas.

---

## Project Roadmap

*[[Roadmap]]*!

---

*Made with 💛 & Kotlin. Many carrots were consumed during development 🥕🥕🥕*