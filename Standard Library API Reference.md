# Standard Library API Reference

The Ink Assembly Standard Library (`program files/lib/`) provides foundational software primitives for the Pistachio
16-bit RISC Virtual Machine.

All subroutines conform strictly to ABI ([[Calling Convention & ABI]])
---

## Library Index

| Library File          | Documentation Page                                                             | Description                                                                           |
|-----------------------|--------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| `lib/alloc.lx`        | [Alloc](https://github.com/noodlefishy/Pistachio/wiki/Alloc-std)               | First-fit dynamic heap allocator with block splitting (`heap_init`, `alloc`, `free`). |
| `lib/fmt.lx`          | [Fmt](https://github.com/noodlefishy/Pistachio/wiki/Fmt-std)                   | Numerical/string conversions (`itoa`, `itox`, `str_toi`) and formatted `printf`.      |
| `lib/gfx.lx`          | [Gfx](https://github.com/noodlefishy/Pistachio/wiki/Gfx-std)                   | 2D graphics engine for lines, rectangles, sprites, and 3×5 bitmap text.               |
| `lib/io.lx`           | [IO](https://github.com/noodlefishy/Pistachio/wiki/IO-std)                     | Terminal console character streaming and keyboard polling routines.                   |
| `lib/linked_lists.lx` | [Linked-Lists](https://github.com/noodlefishy/Pistachio/wiki/Linked-Lists-std) | Object-oriented dynamic singly linked list descriptor (`[head, size]`).               |
| `lib/logic.lx`        | [Logic](https://github.com/noodlefishy/Pistachio/wiki/Logic-std)               | Bitwise logic operations (`and`, `or`, `xor`) and bit shifts (`shl`, `shr`).          |
| `lib/maths.lx`        | [Maths](https://github.com/noodlefishy/Pistachio/wiki/Maths-std)               | 16-cycle binary long division, multiplication, and weighted PRNG arrays.              |
| `lib/mem.lx`          | [Mem](https://github.com/noodlefishy/Pistachio/wiki/Mem-std)                   | Block memory operations (`mem_set`, `mem_cpy`, `mem_cmp`, `mem_mov`).                 |
| `lib/packing.lx`      | [Packing](https://github.com/noodlefishy/Pistachio/wiki/Packing-std)           | Hardware driver for the 4-wide parallel SIMD Packing Accelerator.                     |
| `lib/string.lx`       | [String](https://github.com/noodlefishy/Pistachio/wiki/String-std)             | Null-terminated ASCII string measurement, copying, and concatenation.                 |
| `lib/networking.lx`   | [Networking](https://github.com/noodlefishy/Pistachio/wiki/Networking-std)     |                                                                                       |
| `lib/time.lx`         | [Time](https://github.com/noodlefishy/Pistachio/wiki/Time-std)                 |                                                                                       |