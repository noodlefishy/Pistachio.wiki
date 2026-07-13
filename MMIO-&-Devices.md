Memory-Mapped I/O (MMIO) lets the CPU interact with hardware by reading from or writing to specific memory addresses (
see [[Memory Mapping Specification]] for mapping ranges).

Writing to these specific addresses does not store data in RAM. It sends a signal directly to physical peripheral
components!!

## Terminal STDIN/STDOUT/STDERR (TODO partially implemented)

> WARNING! This is partially implemented, this is just a proof of concept.


The console handles standard character I/O.

| Address  | Operation    | Description                                                                                                |
|----------|--------------|------------------------------------------------------------------------------------------------------------|
| `0xFF00` | write (`sw`) | Prints the character in the register to the terminal via `STDERR` (at this time `stdout` is not utilised). |
| `0xFF01` | read (`lw`)  | Reads a single character from the keyboard (`STDIN`).                                                      |
| `0xFF02` | read (`lw`)  | **Input Status**: Returns `1` if the input buffer is not empty, and `0` if it is.                          |

### Example: Printing a character

```assembly
movi r1, #65          // ASCII code for 'A'
movi r2, 0xFF00       // Console MMIO Write Address
sw r1, [r2 + 0]       // Prints 'A' to the screen!!
```

## Display Device (TODO, partially implemented)

> WARNING! This is partially implemented, this is just a proof of concept.

An 8 x 8 graphical colour display mapped directly to a 64-word buffer.

### MMIO Memory Layout

| Memory Address     | Name      | Access Type  | Description                                                                             |
|--------------------|-----------|--------------|-----------------------------------------------------------------------------------------|
| `0xFF03`           | `DD_CTRL` | `Write-Only` | **Display Device Control**: Used to open/close/clear the window.                        |
| `0xFF04`           | `DD_WIDT` | `Read-Only`  | **Display Device Width**: Returns the viewpoint's horizontal Resolution.                |
| `0xFF05`           | `DD_HIGT` | `Read-Only`  | **Display Device Height**: Returns the viewpoint's vertical Resolution.                 |
| `0xFF06`           | `DD_STUS` | `Read-Only`  | **Display Device Status**: Returns if the window is open on the host.                   |
| `0xFF07`..`0xFF0D` | `-`       | _Reserved_   | Reserved for future use.                                                                |
| `0xFF0F`..`0xFF4F` | `DD_FRBF` | `Read/Write` | **64-Word Display Device Frame Buffer**: Sequential pixel colour values for the window. |

### Address Behaviours

#### 1. DD_CTRL (`0xFF03`)

Writing to this address fires a command to the device to control the UI of the window's canvas.

- **Bit 0 (`0x0001`): Initialise the display**
    - Writing `1` initialises and launches the window to the host's UI coroutine.
    - Writing `0` immediately dismantles the window and cancels the coroutine.
- **Bit 1 (`0x0002`): Clearing the screen**
    - Writing `1` instantly fills the `Frame Buffer` with 0x0000 (black). Hardware automatically sets this back to `0`.
- **Bit 2 (`0x0004`): Force Frame Refresh**
    - Forces hardware to repaint the canvas. Hardware automatically sets this back to `0`.

### 2. DD_STUS (`0xFF06`)

The kernel reads this register to detect window lifecycle events.

- **Bit 0 (`0x0001`): Is the window open?**
  - Returns `1` if window is open on host machine.
  - Returns `0` if window is closed on host machine. 

### Address Mapping

Each pixel coordinate `(x, y)` corresponds to a specific memory address:

$$
\text{Address} = \text{0xFF0F} + (y \times 8 + x)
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
\text{Address} = \text{0xFF0F} + (3 \times 8 + 2) = \text{0xFE1A}
$$

$$
\text{Colour} = ((0 \ll 11) \lor (63 \ll 5) \lor (0)) = \text{0x07E0}
$$

```assembly
movi r1 0x0001  
movi r2 0xFF03 
sw r1 [r2 + #0]        // Intisilaises the window

movi r1 0xFF0F    // Loads the base address for the window
addi r1 r1 #27     // Makes it (4,4) (3 * 8 + 3)
movi r2 0x07E0    // Green
sw r2 [r1 + 0]        // add to window
        
```