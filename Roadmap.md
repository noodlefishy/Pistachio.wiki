Technical road map for the project's upcoming development milestones for the Pistachio hardware, Ink Assembly standard
library and kernel design.

## The Ink Standard Library (Software Primitives)
- [ ] **Advanced Maths (`maths.lx`)**
    - [ ] Integer Division.
    - [ ] Modulo via iterative subtraction.
    - [ ] Pseudo Random number generation
- [ ] **Logical Operations (`logic.lx`)**
    - [ ] NOT, OR, AND, XOR
    - [ ] Bit-shifts using pure NAND
- [ ] **String Manipulation (`string.lx`)**
    - [ ] `str_len`, `str_cmp`, `str_cat`
- [ ] **Formatting (`fmt.lx`)**
    - [ ] ASCII Extended to Dec to Hex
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