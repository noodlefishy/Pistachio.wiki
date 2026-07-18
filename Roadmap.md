Technical road map for the project's upcoming development milestones for the Pistachio hardware, Ink Assembly standard
library and kernel design.


## Phase 1: Development & Tooling

*Building the safety net. Before writing complex algorithms, we need ways to debug them and automate testing ✨*
- [ ] **[NEW] Parser Refactoring (extreme spaghetti-un-ification)**
    - [ ] Decouple into Lexer & Parser Passes
    - [ ] Dedicated Tokenizer Class
    - [ ] Abstract Scope Resolution
    - [ ] Instruction Sizer Class
    - [ ] Contextual Exception Handler

- [ ] **Interactive CLI Debugger (`lx`)**
    - [ ] Step-through execution mode (`Next step? [Y/n]`)
    - [ ] Breakpoints (halting on specific PC addresses)
    - [ ] Live memory and register inspection
- [ ] **Automated Testing Framework**
    - [ ] `lx test` command to run headless unit tests
    - [ ] Exit code monitoring for CI/CD pipelines
- [ ] **[NEW] Advanced Macro Preprocessor**
    - [ ] Register-to-register `mov rA, rB`
    - [ ] Comparison abstractions (`cmp rA, rB`)
    - [ ] **[NEW] Pseudo-Arithmetic Instructions**
        - [ ] `sub rA, rB, rC`
        - [ ] `subi rA, rB, #imm`
        - [ ] `clr rA`
    - [ ] **[NEW] Boolean Logic Layers**
        - [ ] `not rA, rB`
        - [ ] `and rA, rB, rC`
        - [ ] `or rA, rB, rC`
    - [ ] **[NEW] Synthetic Branching Macros**
        - [ ] `bne rA, rB, label`
        - [ ] `blt rA, rB, label`
        - [ ] `bgt rA, rB, label`
    - [ ] **[NEW] Preprocessor Hygiene & Scoping**
        - [x] Macro Local Label Generation
        - [ ] User Constants (`.equ NAME, value`)
        - [ ] Conditional assembly (`.ifdef`, `.ifndef`)
    - [ ] **[NEW] Bulk Register Operations**
        - [ ] `pushm {r1, r2, r4}`
        - [ ] `popm {r1, r2, r4}`
- [x] **Post-Mortem Debugging**
    - [x] Hex dumps, register state, and history traces (`.regs`, `.hex`)

## Phase 2: Memory & Foundation (Software Primitives)

*The building blocks. We cannot build lists or hashmaps without memory allocators*

- [ ] **Error Handling & Unit Testing (`assert.lx`)**
    - [ ] `assert_eq`, `assert_neq`
    - [ ] Kernel panic triggers and logging
- [ ] **Memory Operations (`mem.lx`)**
    - [ ] `mem_cpy` (copy blocks of memory)
    - [ ] `mem_move` (safe copy for overlapping memory)
    - [ ] `mem_set` (fill memory with a byte/word)
- [ ] **Heap Allocation (`alloc.lx`)**
    - [ ] Basic Heap (`alloc` and `free`)
    - [ ] Arena Allocators (for fast, bulk memory management)
- [x] **Advanced Maths & Logic (`maths.lx`, `logic.lx`)**
    - [x] Integer Division & Modulo
    - [x] PRNG (Random Numbers)
    - [x] NOT, OR, AND, XOR & Bit-shifts

## Phase 3: Algorithms & Data Structures

*Now that we have `alloc` and a debugger, complex structures are now possible*

- [x] **String Manipulation (`string.lx`)**
    - [x] `str_len`, `str_cmp`, `str_cat`, `str_cpy`
- [x] **Formatting (`fmt.lx`)**
    - [x] Integer ↔ ASCII & Hex conversions
- [ ] **Data Structures (`structs.lx`)**
    - [ ] Dynamic Arrays
    - [ ] Linked Lists
    - [ ] Hashmaps & Sets
- [ ] **Sorting & Searching (`algo.lx`)**
    - [ ] Binary search
    - [ ] Bubble sort & Quick sort
- [ ] **[NEW] Bitwise Utilities (`bits.lx`)**
    - [ ] Pop-count (count set bits)
    - [ ] Bit flag toggling macros

## Phase 4: Hardware Peripherals & MMIO

*Expanding what the virtual machine can physically do.*

- [ ] **[NEW] Programmable Interrupt Controller (PIC)**
    - [ ] Hardware IRQ lines to support real-time events (instead of polling)
- [ ] **Timing Control**
    - [ ] Programmable Interval Timer (PIT) for dynamic millisecond delays
- [ ] **Input & Block Storage**
    - [ ] Keyboard STDIN hardware interrupts
    - [ ] Block storage drive via DMA (Direct Memory Access)
- [ ] **Pixastachio Display (`gfx.lx`)**
    - [ ] 8x8 (or larger) RGB565 memory-mapped canvas
    - [ ] VSYNC detection
    - [ ] Sprite blit-ing and shape rendering

## Phase 5: The Pistachio Kernel (OS)

*Tying it all together into an operating system.*

- [ ] **Context Switching (`ctx.lx`)**
    - [ ] State preservation (`r1`-`r7`, `epc`)
    - [ ] Process Control Block (PCB) structure
- [ ] **The Scheduler (`sched.lx`)**
    - [ ] Preemptive Round-Robin queue via hardware timer interrupts
    - [ ] Process states (Running, Sleeping, Zombie)
- [ ] **System Calls & IPC (`sys.lx`)**
    - [ ] Standardised kernel ABI via `syscall`
    - [ ] Shared memory pages & Kernel-managed message pipes
- [ ] **[NEW] File System (Pistachio-VFS)**
    - [ ] Basic FAT-like file system to read/write files to the Block Storage peripheral
- [ ] **Security & Stability**
    - [ ] Hardware segmentation faults (Memory Protection)
    - [ ] Safe halting and register dumping

## Phase 6: Advanced Toolchain

*Optimisations for the linker and binary formats.*

- [ ] **LEAF v2 Binary Format**
    - [ ] `.BSS` segments (dynamic zero-allocation to shrink file sizes)
    - [ ] `.symtable` for stack traces and debugging inside the VM
- [ ] **Linker Upgrades**
    - [ ] Dead code elimination (stripping unreferenced subroutines)
- [ ] **[NEW] Emulator Accuracy**
    - [ ] Cycle-accurate emulation mode (counting theoretical clock cycles instead of arbitrary Kotlin thread delays)