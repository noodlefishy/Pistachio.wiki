Memory-Mapped I/O (MMIO) lets the CPU interact with hardware by simply reading from or writing to a specific memory
address
(also see [[Memory Mapping Specification.md]] for where it is).

Writing to these specific addresses does not store data in memory. It sends a signal directly to a peripheral component.

## Terminal STDIN/STDOUT/STDERR

The console handles standard character I/O.

| Address | Operation    | Description                                                                                                       |
|---------|--------------|-------------------------------------------------------------------------------------------------------------------|
| 0xFF00  | write (`sw`) | Prints an extended ASCII character in the register to the terminal in STDERR(at this time stdout is not utlised). |
| 0xFF01  | read (`lw`)  | Reads a single extended ASCII character from the keyboard (`STDIN`)                                               |
| 0xFF02  | read (`lw`)  | **Input Status**: Returns `1` if the input buffer is not empty and `0` if it is.                                  |

### Example: Printing a character

```Ink Assembly
movi r1, 65       // Extended ASCII code for 'A'
movi r2, 0xFF00   // Console MMIO Write Address
sw r1, r2, 0      // Prints 'A' to the screen!
```

## Display Device (TODO, not yet implemented)

> WARNING! This is not yet implemented, this is just a proof of concept.

An 8 x 8 graphical colour display mapped directly to a 64 word buffer.

### Address mapping

Each pixel coordinates `(x, y)` corresponds to specific memory addresses:

[//]: # (Man, no LaTex support </3)
$$
\text{Address} = \text{0xFE00} + (y \times 8 + x)
$$

- **Top Left hand pixel (0, 0)**: `0xFE00`
- **Bottom Right hand pixel (7, 7)**: `0xFE3F`

### Colour Format (RGB565) _❤️💚💙_

Colours are stored in the  **RGB565** Format. This was to match the 16 bit word size of the CPU.

| bits 15-11      | bits 10-5         | bits 4-0         |
|-----------------|-------------------|------------------|
| **Red** (5-bit) | **Green** (6-bit) | **Blue** (5-bit) |

Or apply the following algorithm.  
$$
\text{Colour in base}_{10} = ((\text{red} \ll 11 ) \lor (\text{green} \ll 5 ) \lor (\text{blue})) 
$$
You can refer to this website for assistance https://rgbcolorpicker.com/565.  


### Common colour codes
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
\text{Address} = \text{0xFE00} + (3 * 8 + 2) = \text{0xFE1A}
$$

$$
\text{Colour in base}_{10} = (( 0 \ll 11 ) \lor ( (2^6 - 1) \ll 5 ) \lor ( 0 )) = \text{0x07E0}
$$


```Ink Assembly
movi r1, 0x07E0   // Green colour value
movi r2, 0xFE1A   // Target address for pixel (2, 3)
sw r1, r2, 0      // Write to MMIO buffer
```

