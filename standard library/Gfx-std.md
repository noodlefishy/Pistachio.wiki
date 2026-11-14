[← Back to Standard Library](https://github.com/noodlefishy/Pistachio/wiki/Standard-Library-API-Reference)

# Pixastachio 2D Graphics Engine (`lib/gfx.lx`)

The **Gfx** library serves as the hardware abstraction layer for the Pixastachio 64×64 RGB565 retro canvas (`0xFF03`–
`0xFF0C`). It provides drawing primitives, shapes, sprites, and bitmap text.

---

## Capability Warning! ⚠️

Under the microkernel security model, writing directly to the display registers (`0xFF03`–`0xFF0C`) requires the binary
to be authorised with the **`ablDevDisplay`** capability bit (`0x0008`) in its `lfFlags` and on-disk inode (`inAbl`).
Unprivileged tasks without this ability must stream frames through a Display Server via `ipc`!

## Hardware Port Operation (`0xFF07`–`0xFF09`)

Coordinates and colours are written using consecutive memory offsets from `0xFF07`:

* `0xFF07`: `DD_X` (Sets cursor horizontal coordinate $0 \le X < 64$)
* `0xFF08`: `DD_Y` (Sets cursor vertical coordinate $0 \le Y < 64$)
* `0xFF09`: `DD_COLR` (**Draw trigger:** Plots pixel at $(X, Y)$ and automatically increments $X$)

---

## API Summary

| Subroutine & Signature                                                                 | Description                                                    |     Clobbers     | Performance                                |
|----------------------------------------------------------------------------------------|----------------------------------------------------------------|:----------------:|--------------------------------------------|
| `gfx_init() -> Unit`                                                                   | Initialises and launches the host display window.              |     `r1, r2`     | Sends `DD_CTRL = 1`.                       |
| `gfx_present() -> Unit`                                                                | Blits internal framebuffer to the screen.                      |     `r1, r2`     | **Double buffered:** call once per frame.  |
| `gfx_clear(r1: UShort) -> Unit`                                                        | Fills entire 64×64 display with RGB565 colour.                 |     `r2, r3`     | Uses hardware auto-increment streaming.    |
| `gfx_wait_until_close() -> Unit`                                                       | Blocks cpu loop until user closes the window.                  |       `r1`       | Polls `0xFF06` (`DD_STUS`).                |
| `gfx_draw_pixel(r1: Short, r2: Short, r3: UShort) -> Unit`                             | Plots a single pixel at $(x, y)$.                              |       None       | Atomic point plot.                         |
| `gfx_draw_h_line(r1: Short, r2: Short, r3: Short, r4: UShort) -> Unit`                 | Horizontal line of length `r3` at $(x, y)$.                    |   `r1, r2, r3`   | Optimised via auto-increment streaming.    |
| `gfx_draw_v_line(r1: Short, r2: Short, r3: Short, r4: UShort) -> Unit`                 | Vertical line of length `r3` at $(x, y)$.                      |   `r1, r2, r3`   | Steps $Y$ coordinate per pixel.            |
| `gfx_draw_line(r1: Short, r2: Short, r3: Short, r4: Short, r5: UShort) -> Unit`        | 8-octant Bresenham line between $(x_0, y_0)$ and $(x_1, y_1)$. |   `r1, r2, r3`   | Handles all slopes and directions.         |
| `gfx_fill_rect(r1: Short, r2: Short, r3: Short, r4: Short, r5: UShort) -> Unit`        | Solid box at $(x, y)$ of width $w$, height $h$.                |   `r1, r2, r3`   | Nested row loop + auto-increment stream.   |
| `gfx_draw_rect(r1: Short, r2: Short, r3: Short, r4: Short, r5: UShort) -> Unit`        | Outlined hollow rectangle at $(x, y)$.                         | `r1, r2, r3, r4` | Composed of 2 H-lines and 2 V-lines.       |
| `gfx_draw_sprite(r1: Short, r2: Short, r3: Short, r4: Short, r5: UShortArray) -> Unit` | Blits a $w \times h$ 2D RGB565 sprite array to $(x, y)$.       | `r1, r2, r3, r4` | Direct memory-to-mmio row streaming.       |
| `gfx_draw_char(r1: Short, r2: Short, r3: Short, r4: UShort) -> Unit`                   | Draws a single 3×5 ascii character from `internal_font_3x5`.   |   `r1, r2, r3`   | Fast bitfield row expansion.               |
| `gfx_draw_string(r1: Short, r2: Short, r3: String, r4: UShort) -> Unit`                | Renders null-terminated text with 1px letter spacing.          |   `r1, r2, r3`   | 4 pixels horizontal advance per character. |

---

## Ink Assembly Example

```assembly
main:
	movi r6 stack
	call gfx_init

	// 1. Clear screen to black
	clr r1
	call gfx_clear

	// 2. Draw green outline rectangle at (8, 8, w=48, h=32)
	movi r1 #8
	movi r2 #8
	movi r3 #48
	movi r4 #32
	movi r5 0x07E0 // Green
	call gfx_draw_rect

	// 3. Draw cyan label inside the box at (14, 20)
	movi r1 #14
	movi r2 #20
	movi r3 msg_text
	movi r4 0x07FF // Cyan
	call gfx_draw_string

	// 4. Blit to screen
	call gfx_present
	call gfx_wait_until_close
	halt

msg_text:
	.fill "PISTACHIO\0"

stack:
	.space 100
```