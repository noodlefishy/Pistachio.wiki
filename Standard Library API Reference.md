# Standard Library Reference

The Ink Assembly Standard Library (`program files/lib/`) provides foundational software primitives for the Pistachio
16-bit `risc` Virtual Machine.

All subroutines conform strictly to the calling convention ([[Calling Convention & ABI]]).

---

## Library Index

| Library File          | Documentation Page                                                             | Description                                                                            |
|-----------------------|--------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| `lib/alloc.lx`        | [Alloc](https://github.com/noodlefishy/Pistachio/wiki/Alloc-std)               | First-fit dynamic heap allocator with block splitting and `sysBrk` expansion.          |
| `lib/fmt.lx`          | [Fmt](https://github.com/noodlefishy/Pistachio/wiki/Fmt-std)                   | Numerical/string conversions (`itoa`, `itox`, `str_toi`) and formatted `printf`.       |
| `lib/gfx.lx`          | [Gfx](https://github.com/noodlefishy/Pistachio/wiki/Gfx-std)                   | 2D graphics engine for lines, rectangles, sprites, and 3×5 bitmap text.                |
| `lib/io.lx`           | [IO](https://github.com/noodlefishy/Pistachio/wiki/IO-std)                     | Terminal console character streaming (`prints`, `readln`) and `stdin`/`stdout` i/o.    |
| `lib/linked_lists.lx` | [Linked-Lists](https://github.com/noodlefishy/Pistachio/wiki/Linked-Lists-std) | Object-oriented dynamic singly linked list descriptor (`[head, size]`).                |
| `lib/logic.lx`        | [Logic](https://github.com/noodlefishy/Pistachio/wiki/Logic-std)               | Bitwise logic operations (`and`, `or`, `xor`) and bit shifts (`shl`, `shr`).           |
| `lib/maths.lx`        | [Maths](https://github.com/noodlefishy/Pistachio/wiki/Maths-std)               | 16-cycle binary long division, multiplication, and weighted pseudo-random arrays.      |
| `lib/mem.lx`          | [Mem](https://github.com/noodlefishy/Pistachio/wiki/Mem-std)                   | Dma-accelerated block memory operations (`mem_set`, `mem_cpy`, `mem_cmp`, `mem_mov`).  |
| `lib/networking.lx`   | [Networking](https://github.com/noodlefishy/Pistachio/wiki/Networking-std)     | Hardware driver for the Socket Controller (`udp` 16-bit words and `tcp` byte streams). |
| `lib/packing.lx`      | [Packing](https://github.com/noodlefishy/Pistachio/wiki/Packing-std)           | Hardware driver for the 4-wide parallel simd Packing Accelerator.                      |
| `lib/string.lx`       | [String](https://github.com/noodlefishy/Pistachio/wiki/String-std)             | Null-terminated ascii string measurement, copying, and concatenation.                  |
| `lib/time.lx`         | —                                                                              | Hardware millisecond delay routine (`sleep_ms`) backed by the programmable timer.      |

---

## Planned Operating System Client Libraries (Phase 4 & 5)

| Library File | Status  | Description                                                                      |
|--------------|---------|----------------------------------------------------------------------------------|
| `lib/sys.lx` | Planned | Microkernel syscall wrappers (`sysYield`, `sysExit`, `sysIpcRequest`, `sysBrk`). |
| `lib/fs.lx`  | Planned | Filesystem server `ipc` client stubs (`fsOpen`, `fsClose`, `fsRead`, `fsWrite`). |