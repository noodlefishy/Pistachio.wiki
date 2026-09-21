[<- Back to MMIO & Devices](https://github.com/noodlefishy/Pistachio/wiki/MMIO-&-Devices)

# Terminal Console Specification

The **Terminal Console** peripheral provides character-stream input and output, interfacing the CPU directly with the
host terminal's `STDIN` and `STDERR` streams.

## Overview

* **Device Name:** `Console`
* **Device ID:** `1`
* **Memory Address Range:** `0xFF00` – `0xFF02` (3 words)

---

## Register Map

| Address  | Name        | Access Type | Description                                                                |
|:---------|:------------|:-----------:|:---------------------------------------------------------------------------|
| `0xFF00` | `CONS_OUT`  | Write-Only  | **Character Output:** Writes a 16-bit character to host `STDERR`.          |
| `0xFF01` | `CONS_IN`   |  Read-Only  | **Keyboard Input:** Reads a single ASCII character from host `STDIN`.      |
| `0xFF02` | `CONS_STAT` |  Read-Only  | **Input Status:** Returns `1` if key is available, `0` if buffer is empty. |

---

## Register Details & Behaviour

### 1. `CONS_OUT` (`0xFF00`)

Writing a word to this address immediately transmits the lower 8 bits as an ASCII character to the terminal output.

* **Latency:** Controlled by the `deviceConsoleWriteTimeMs` timing configuration (simulated hardware transmission
  delay).

### 2. `CONS_IN` (`0xFF01`)

Reading this address pops and returns the oldest ASCII character in the keyboard input queue.

* **Note:** If `CONS_STAT` is `0`, reading from this register will block CPU execution until a key is pressed.

### 3. `CONS_STAT` (`0xFF02`)

Provides a non-blocking check on the input buffer state.

* Returns `1` if at least one character is waiting to be read in `CONS_IN`.
* Returns `0` if the keyboard buffer is empty.
* **Usage:** Always poll `CONS_STAT` before reading `CONS_IN` to prevent locking the CPU.

---

## Ink Assembly Example: Non-Blocking Key Poll

```assembly
// Read a single character without freezing execution
poll_keyboard:
    movi r2 0xFF02          // CONS_STAT
    lw   r1 [r2 + #0]
    beq  r1 r0 .no_key      // If buffer empty, branch away

    movi r2 0xFF01          // CONS_IN
    lw   r1 [r2 + #0]       // Read the key character into r1!

    // Echo character back to terminal
    movi r2 0xFF00          // CONS_OUT
    sw   r1 [r2 + #0]
    ret

.no_key:
    clr  r1                 // Return 0 if no key pressed
    ret