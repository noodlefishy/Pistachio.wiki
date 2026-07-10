> **Implementation Warning!** ⚠️⚠️⚠️  
> The LEAF standard is scheduled for a re-work defined by this document.
> The `lx` toolchain currently outputs and reads **LEAF V1** (plan-text file containing @address & integers).
>
> This specification outlines **LEAF V2**, taking more inspiration from ELF. That is planned for future implementations
> of the Pistachio VM.

The **leaf** (Loomy(linkable) Executable Arbitrary Format) is the main executable and linkable binary standard for the
Pistachio VM.  
Inspired by the Linux elf (executable linkable format). Leaf works with 16 bit words and will provide the OS with
everything
it needs to load the code into memory, allocate empty space, and provide debugging symbols!!

## LEAF FORMAT LAYOUT

The leaf is divided into structured blocks. Keep in mind the leaf is also 16 bit word, word-addressed.

1. Header (Metadata)
2. Program Header Table (Segments)
3. Section Header Table (Optional parts)
4. Segment Data (Code & Memory)
5. Symbol Table (Debugging)

## Header

| Word Offset | Name     | Description                                                    | Value Example     |
|-------------|----------|----------------------------------------------------------------|-------------------|
| `0x00`      | `h_magc` | A magic number to identify the file format.                    | `0x1E00` ("LXOO") |
| `0x01`      | `h_vers` | LEAF format version.                                           | `0x0002`          |
| `0x02`      | `h_enty` | The **Entry Point**: The absoulte memory address for `main`.   | `0x3000`          |
| `0x03`      | `h_phum` | Number of program headers (segments) in the table.             | `0x0002`          |
| `0x04`      | `h_phof` | Word offset in the file where the Program Header Table begins. | `0x0008`          |
| `0x05`      | `h_shum` | Number of Section headers. (maybe it could be 0 sometimes).    | `0x0003`          |
| `0x06`      | `h_shof` | Word offset in the file where the Section header table starts. | `0x005A`          |
| `0x07`      | `h_flgs` | Architecture flags. (eg privilege levels required).            | `0x0000`          |

## Program Headers (Segments)

These tell the OS _how_ to load the file into physical memory. Each entry in the program Header should be exactly 4
words.

| Word Offset | Name      | Description                                                                  |
|:------------|:----------|:-----------------------------------------------------------------------------|
| `0x00`      | `ph_type` | `1` = `LOAD` (Copy from file). <br/> `2` = `BSS` (Allocate empty zeroes).    |
| `0x01`      | `ph_vddr` | Virtual Address: Where in Pistachio memory this segment should be loaded.    |
| `0x02`      | `ph_size` | Size: How many words this segment takes up in memory.                        |
| `0x03`      | `ph_ofst` | Offset: Where in the `.lx` file this data starts. (not included with `BSS`). |

### The beauty of `.BSS`
If you want an array like `.space 1000`, the LEAF v1 forces the linker to write 1000 zeros to the text file. Therefore,
creating huge files. In LEAF v2, the linker could make `BSS` segments of size 1000. The file stays small and the OS dynamically
creates mthe zeros when loading the program!!

## Sections & Debugging
While the program headers are for the OS. **Section Headers** are for the linkers, debuggers and disassemblers. To understand the layout of the code.  

- `.text`: Executable machine code.
- `.data`: Initialised variables and hardcoded values.
- `.symtable`: A Map, mapping memory address to functions (eg, `0x300F` -> `math_add`).
Allowing the emulator to present stack traces during crashes.