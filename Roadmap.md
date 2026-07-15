Technical road map for the project's upcoming development milestones for the Pistachio hardware, Ink Assembly standard
library and kernel design.

## The Ink Standard Library (Software Primitives)
- [x] **Advanced Maths (`maths.lx`)**
    - [x] Integer Division.
    - [x] Modulo via long division.
    - [x] Pseudo Random number generation
- [x] **Logical Operations (`logic.lx`)**
    - [x] NOT, OR, AND, XOR
    - [x] Bit-shifts using pure NAND
- [x] **String Manipulation (`string.lx`)**
    - [x] `str_len`
    - [x] `str_cmp`
    - [x] `str_cat`
    - [x] `str_cpy`
- [x] **Formatting (`fmt.lx`)**
    - [x] ASCII Extended to Number
    - [x] Number to ASCII
    - [x] Hex conversions
- [ ] **Data Structures (`structs.lx`)**
  - [ ] Array functions
  - [ ] Linked Lists
  - [ ] Hashmaps
  - [ ] Sets
- [ ] **Heap Allocation (`alloc.lx`)**
    - [ ] Heap with malloc & free
    - [ ] Arenas
- [ ] **Memory Operations (`mem.lx`)**
  - [ ] `mem_cpy`, `mem_move`
  - [ ] `mem_set`, `mem_cmp`
- [ ] **Character Types (`ctype.lx`)**
  - [ ] `is_digit`, `is_alpha`, `is_space`
  - [ ] `to_upper`, `to_lower`
- [ ] **Sorting & Searching (`algo.lx`)**
  - [ ] Binary search
  - [ ] Bubble sort & Quick sort
- [ ] **Hashing & Checksums (`hash.lx`)**
  - [ ] Checksums
- [ ] **Error Handling (`assert.lx`)**
  - [ ] `assert_eq`, `assert_neq`
  - [ ] Panic triggers and logging

## The Pistachio Kernel (Process & Resource Management)
- [ ] **Context Switching (`ctx.lx`)**
  - [ ] State preservation (`r1`-`r7`, `epc`)
  - [ ] Process Control Block (PCB) structure
  - [ ] Protected kernel scratch space
- [ ] **The Scheduler (`sched.lx`)**
  - [ ] Preemptive Round-Robin queue
  - [ ] Process states (Running, Sleeping, Zombie)
  - [ ] Hardware timer interrupt integration
- [ ] **System Calls & IPC (`sys.lx`)**
  - [ ] Standardised kernel ABI via `syscall`
  - [ ] Shared memory pages
  - [ ] Kernel-managed message pipes
- [ ] **Security & Stability**
  - [ ] Hardware segmentation faults
  - [ ] Kernel Panic exception handler
  - [ ] Safe halting and register dumping

## Hardware Peripherals & MMIO
- [ ] **Pixastachio Display (`gfx.lx`)**
  - [ ] 8x8 RGB565 memory-mapped canvas
  - [ ] Coordinate memory calculation
  - [ ] Sprite biting and shapes
- [ ] **Input & Storage**
  - [ ] Keyboard STDIN circular buffers
  - [ ] Non-blocking MMIO polling
  - [ ] Block storage via DMA (Direct Memory Access)
- [ ] **Timing Control**
  - [ ] Programmable Interval Timer (PIT)
  - [ ] Dynamic millisecond delays

## Toolchain & Ecosystem (`lx`)
- [ ] **LEAF v2 Binary Format**
  - [ ] `.BSS` segments (dynamic zero-allocation)
  - [ ] `.symtable` for stack traces and debugging
- [ ] **Linker Upgrades**
  - [ ] Dead code elimination
  - [ ] Stripping unreferenced subroutines
- [ ] **Debugging Tools**
  - [ ] Interactive CLI step-through debugger
  - [ ] Live register and memory inspection
  - [ ] Symbol-aware disassembler