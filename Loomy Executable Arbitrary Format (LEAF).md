The **LEAF** (Loomy Executable Arbitrary Format) is the main executable and linkable binary standard for the Pistachio
VM.

## LEAF Format Layout

The file layout is divided into structured blocks. Like memory, the LEAF binary itself is composed of 16-bit words.

1. Header (Metadata)
2. Program Header Table (Segments)
3. Section Header Table (Optional parts)
4. Segment Data (Code & Memory)
5. Symbol Table (Debugging)

## Header Layout (8 words)

| Offset | Identifier     | Formal Semantics                                                  |
|-------:|----------------|-------------------------------------------------------------------|
| `0x00` | `LEAF_MAGIC`   | Magic identity signature: `0x1E00` ("LX")                         |
| `0x01` | `LEAF_VERSION` | Format revision: `0x0002` (v2)                                    |
| `0x02` | `LEAF_ENTRY`   | Logical entry point offset (relative to base, typically `0x0000`) |
| `0x03` | `LEAF_CODESZ`  | Executable machine code segment size in words                     |
| `0x04` | `LEAF_DATASZ`  | Initialized data segment size in words                            |
| `0x05` | `LEAF_BSS_SZ`  | Uninitialized zero-fill BSS segment size in words                 |
| `0x06` | `LEAF_STKSZ`   | Minimum stack reservation in words                                |
| `0x07` | `LEAF_FLAGS`   | **Requested Ability Mask**                                        |

### Requested Ability Flags (`LEAF_FLAGS`)

Instead of insecure multi-user permissions, binaries request specific hardware privileges via bitmasks:

- **Bit 0 (`0x0001`):** `CAP_SYS_SPAWN` (Allowed to create child processes)
- **Bit 1 (`0x0002`):** `CAP_SYS_KILL` (Allowed to terminate other tasks)
- **Bit 2 (`0x0004`):** `CAP_DEV_CONSOLE` (Direct MMIO access to Console `0xFF00`)
- **Bit 3 (`0x0008`):** `CAP_DEV_DISPLAY` (Direct MMIO access to Display `0xFF03`)
- **Bit 4 (`0x0010`):** `CAP_DEV_STORAGE` (Direct MMIO access to Disk DMA `0xFF80`)
- **Bit 5 (`0x0020`):** `CAP_DEV_NET` (Direct MMIO access to Sockets `0xFF70`)

> **Security Invariant:** The kernel validates `LEAF_FLAGS` against the on-disk Inode capabilities (`IN_CAPS`) at launch.
> $$\text{Effective Caps} = \text{LEAF\_FLAGS} \;\&\; \text{IN\_CAPS}$$
> An untrusted binary cannot grant itself hardware permissions!

---




## Program Headers (Segments)

These tell the OS _how_ to load the file into physical memory. Each entry in the program Header Table is exactly 4
words.

| Word Offset | Name      | Description                                                               |
|:------------|:----------|:--------------------------------------------------------------------------|
| `0x00`      | `ph_type` | `1` = `LOAD` (Copy from file). <br/> `2` = `BSS` (Allocate empty zeroes). |
| `0x01`      | `ph_vddr` | Virtual Address: Where in Pistachio memory this segment should be loaded. |
| `0x02`      | `ph_size` | Size: How many words this segment takes up in memory.                     |
| `0x03`      | `ph_ofst` | Offset: Where in the `.lx` file this data starts (omitted for `BSS`).     |

### The beauty of `.BSS`

If you want an array like `.space 1000`, LEAF V1 forces the linker to write 1000 zeroes to the file, bloating its size.
In LEAF V2, the linker simply makes a `LEAF_BSS_SZ` segment of size 1000. The file stays microscopic, and the OS dynamically
allocates the zeroes in memory when loading the program!!

## Sections & Debugging

While the program headers are for the OS, **Section Headers** are for linkers, debuggers, and disassemblers to
understand the layout of the code.

- `.text`: Executable machine code.
- `.data`: Initialised variables and hardcoded values.
- `.symtable`: A map mapping memory addresses to functions (eg, `0x300F` -> `math_add`), allowing the emulator to print
  stack traces during crashes!!
