The **Leaf** (Loomy Executable Arbitrary Format, `.ln`) is the main executable and linkable binary standard for the
Pistachio virtual machine.

## Leaf Format Layout

Like memory, a Leaf binary itself is composed of 16-bit words arranged sequentially:

1. **Header (7 words):** Metadata, entry point, sizing, and requested ability flags.
2. **Loaded Image (`lfImageSz` words):** Mixed executable machine code, strings, and initialised data payloads.
3. **Debug Symbols (`out.map`):** External linker symbol map used by `lx-dbg` and crash trace printers.

## Header Layout (7 words)

| Offset | Identifier  | Formal Semantics                                                     |
|-------:|-------------|----------------------------------------------------------------------|
| `0x00` | `lfMagic`   | Magic identity signature: `0x1E00` ("lx")                            |
| `0x01` | `lfVersion` | Format revision: `0x0002` (v2)                                       |
| `0x02` | `lfEntry`   | Logical entry point offset (relative to `pBase`, typically `0x0000`) |
| `0x03` | `lfImageSz` | Total payload words to load from file (mixed code and data)          |
| `0x04` | `lfBssSz`   | Uninitialised zero-fill `bss` segment size in words                  |
| `0x05` | `lfStkSz`   | Minimum ascending stack reservation in words                         |
| `0x06` | `lfFlags`   | **Requested Ability Mask**                                           |

### Requested Ability Flags (`lfFlags`)

Instead of insecure multi-user permissions, binaries request specific hardware privileges via bitmasks:

- **Bit 0 (`0x0001`):** `ablSysSpawn` (Allowed to create child threads)
- **Bit 1 (`0x0002`):** `ablSysKill` (Allowed to terminate other threads)
- **Bit 2 (`0x0004`):** `ablDevConsole` (Direct mmio access to Console `0xFF00`)
- **Bit 3 (`0x0008`):** `ablDevDisplay` (Direct mmio access to Display `0xFF03`)
- **Bit 4 (`0x0010`):** `ablDevStorage` (Direct mmio access to Disk Dma `0xFF80`)
- **Bit 5 (`0x0020`):** `ablDevNet` (Direct mmio access to Sockets `0xFF70`)

> **Security Invariant:** The kernel intersects `lfFlags` with the on-disk inode's granted ability mask (`inAbl`) at
> launch:
> $$\text{Effective Abilities} = \text{lfFlags} \;\&\; \text{inAbl}$$
> An untrusted binary cannot grant itself hardware permissions!

---

## Pure Von Neumann Image & `.bss`

Because Pistachio is a pure Von Neumann architecture (and the linker interleaves code and data across linked `.lx`
files), Leaf v2 does not split `.text` and `.data` into separate headers. The entire `lfImageSz` payload loads directly
at logical `0x0000`, allowing self-modifying routines and inline data tables natively.

If a program declares trailing zero-filled buffers, Leaf v1 forced the linker to write zeroes directly to the file,
bloating its size. In Leaf v2, trailing uninitialised space is recorded in `lfBssSz` keeping `.ln` files tiny on disk
while the os loader zeroes those words in memory at launch!!