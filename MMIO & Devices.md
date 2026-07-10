Memory-Mapped I/O (MMIO) lets the CPU interact with hardware by reading from or writing to specific memory addresses (
see [[Memory Mapping Specification.md]] for mapping ranges).

Writing to these specific addresses does not store data in RAM. It sends a signal directly to physical peripheral
components!!

## Terminal STDIN/STDOUT/STDERR

The console handles standard character I/O.

| Address  | Operation    | Description                                                                                                |
|----------|--------------|------------------------------------------------------------------------------------------------------------|
| `0xFF00` | write (`sw`) | Prints the character in the register to the terminal via `STDERR` (at this time `stdout` is not utilised). |
| `0xFF01` | read (`lw`)  | Reads a single character from the keyboard (`STDIN`).                                                      |
| `0xFF02` | read (`lw`)  | **Input Status**: Returns `1` if the input buffer is not empty, and `0` if it is.                          |

### Example: Printing a character

```assembly
movi r1, 65       // ASCII code for 'A'
movi r2, 0xFF00   // Console MMIO Write Address
sw r1, r2, 0      // Prints 'A' to the screen!!
```

## Display Device (TODO, not yet implemented)

> WARNING! This is not yet implemented, this is just a proof of concept.

An 8 x 8 graphical colour display mapped directly to a 64-word buffer.

### Address Mapping

Each pixel coordinate `(x, y)` corresponds to a specific memory address:

$$
\text{Address} = \text{0xFE00} + (y \times 8 + x)
$$

- **Top Left pixel (0, 0)**: `0xFE00`
- **Bottom Right pixel (7, 7)**: `0xFE3F`

### Colour Format (RGB565) _❤️💚💙_

Colours are stored in the **RGB565** format to match the 16-bit word size of the CPU.

| bits 15-11      | bits 10-5         | bits 4-0         |
|-----------------|-------------------|------------------|
| **Red** (5-bit) | **Green** (6-bit) | **Blue** (5-bit) |

Or apply the following algorithm:  
$$
\text{Colour} = ((\text{red} \ll 11 ) \lor (\text{green} \ll 5 ) \lor (\text{blue}))
$$
*(You can refer to https://rgbcolorpicker.com/565 for quick hex values).*

### Common colour

- `0x0000` - Black
- `0xF800` - Red
- `0xFFE0` - Yellow?
- `0xF81F` - Red?
- `0x07E0` - Green
- `0x001F` - Blue
- `0x07FF` - Cyan
- `0xFFFF` - White

### Example: Drawing a green pixel at `(2,3)`

$$
\text{Address} = \text{0xFE00} + (3 \times 8 + 2) = \text{0xFE1A}
$$

$$
\text{Colour} = ((0 \ll 11) \lor (63 \ll 5) \lor (0)) = \text{0x07E0}
$$

```assembly
movi r1, 0x07E0   // Green colour value
movi r2, 0xFE1A   // Target address for pixel (2, 3)
sw r1, r2, 0      // Write to MMIO buffer!
```