[<- Back to MMIO & Devices](https://github.com/noodlefishy/Pistachio/wiki/MMIO-&-Devices)

# Pixastachio Display (64×64) Specification

The **Pixastachio Display** is a hardware-accelerated 64×64 graphical retro canvas rendered on the host machine using
Java Swing and hardware double-buffering.

## Overview

* **Device Name:** `Display`
* **Device ID:** `2`
* **Memory Address Range:** `0xFF03` – `0xFF09` (7 words)
* **Resolution:** 64 pixels horizontal × 64 pixels vertical
* **Colour Format:** 16-bit **RGB565** (`[R: 5 bits | G: 6 bits | B: 5 bits]`)

---

## Register Map

| Address  | Name      |   Access   | Description                                                                   |
|:---------|:----------|:----------:|:------------------------------------------------------------------------------|
| `0xFF03` | `DD_CTRL` | Write-Only | **Display Control:** Window open, close, clear, and refresh commands.         |
| `0xFF04` | `DD_WIDT` | Read-Only  | **Display Width:** Returns canvas width (`64`).                               |
| `0xFF05` | `DD_HIGT` | Read-Only  | **Display Height:** Returns canvas height (`64`).                             |
| `0xFF06` | `DD_STUS` | Read-Only  | **Display Status:** Returns `1` if window is open, `0` if closed.             |
| `0xFF07` | `DD_X`    | Read/Write | **Cursor X:** Sets active horizontal drawing coordinate ($0 \le X < 64$).     |
| `0xFF08` | `DD_Y`    | Read/Write | **Cursor Y:** Sets active vertical drawing coordinate ($0 \le Y < 64$).       |
| `0xFF09` | `DD_COLR` | Read/Write | **Draw Trigger & Auto-Increment:** Draws pixel at $(X,Y)$ and increments $X$. |

---

## Register Behaviours

### 1. `DD_CTRL` (`0xFF03`) Commands

Writing an integer command triggers immediate display actions:

* `0`: **Close Window:** Destroys the host Swing frame.
* `1`: **Open Window:** Initialises the 64×64 window on the host desktop.
* `2`: **Clear Screen:** Clears all 4,096 internal framebuffer pixels to `0x0000` (Black).
* `4`: **Repaint (Present):** Forces the host window to blit the framebuffer to the screen.

### 2. `DD_STUS` (`0xFF06`) Lifecycle Polling

Monitored by the CPU to detect window lifecycle events:

* Returns `1` while the display window is active.
* Returns `0` if the user clicks the physical `X` close button on the window frame.

### 3. Coordinate Latches & Auto-Increment (`0xFF07`–`0xFF09`)

* Setting `DD_X` (`0xFF07`) or `DD_Y` (`0xFF08`) updates internal cursor coordinates without drawing anything.
* Writing a colour word to `DD_COLR` (`0xFF09`) **immediately plots the pixel** at $(X, Y)$ in the framebuffer and
  **automatically increments $X$** (`cursorX++`).
* If `cursorX` reaches 64, it automatically wraps to $X = 0$ and increments $Y = (Y + 1) \pmod{64}$.

---

## RGB565 Colour Format

Colours are packed into 16-bit words:

$$\text{Colour} = (\text{Red}_5 \ll 11) \lor (\text{Green}_6 \ll 5) \lor \text{Blue}_5$$

| Common Color   | Hex Code | Binary Layout        |
|:---------------|:--------:|:---------------------|
| **Pure Red**   | `0xF800` | `11111 000000 00000` |
| **Maroon**     | `0x8000` | `10000 000000 00000` |
| **Orange**     | `0xFD20` | `11111 101001 00000` |
| **Gold**       | `0xFEA0` | `11111 110101 00000` |
| **Yellow**     | `0xFFE0` | `11111 111111 00000` |
| **Olive**      | `0x8400` | `10000 100000 00000` |
| **Pure Green** | `0x07E0` | `00000 111111 00000` |
| **Teal**       | `0x0410` | `00000 100000 10000` |
| **Cyan**       | `0x07FF` | `00000 111111 11111` |
| **Pure Blue**  | `0x001F` | `00000 000000 11111` |
| **Navy**       | `0x0010` | `00000 000000 10000` |
| **Purple**     | `0x8010` | `10000 000000 10000` |
| **Magenta**    | `0xF81F` | `11111 000000 11111` |
| **White**      | `0xFFFF` | `11111 111111 11111` |
| **Silver**     | `0xC618` | `11000 110000 11000` |
| **Gray**       | `0x8410` | `10000 100000 10000` |
| **Dark Gray**  | `0x4208` | `01000 010000 01000` |
| **Black**      | `0x0000` | `00000 000000 00000` |
> *Notice, it is organised based to the rainbow, you're welcome*
---

## Ink Assembly Example: Fast Horizontal Line via Auto-Increment

```assembly
// Draw a 30-pixel horizontal line at (10, 20) in Cyan
draw_cyan_bar:
    // 1. Set start coordinate: (10, 20)
    movi r2 0xFF07
    movi r1 #10
    sw   r1 [r2 + #0]       // DD_X = 10
    movi r1 #20
    sw   r1 [r2 + #1]       // DD_Y = 20 (0xFF08)

    // 2. Stream colors to DD_COLOR (0xFF09)
    movi r1 0x07FF          // Cyan
    movi r3 #30             // Count = 30
        .stream_loop:
            beq  r3 r0 .done
            sw   r1 [r2 + #2]       // Plots pixel at (X, Y) and automatically does X++!
            subi r3 r3 #1
            beq  r0 r0 .stream_loop
        
        .done:
            // 3. Force canvas refresh
            movi r2 0xFF03
            movi r1 #4
            sw   r1 [r2 + #0]       // DD_CTRL = 4
            ret
```