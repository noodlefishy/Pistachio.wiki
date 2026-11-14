[<- Back to MMIO & Devices](https://github.com/noodlefishy/Pistachio/wiki/MMIO-&-Devices)

# Programmable Interrupt Controller (`pic`) Specification

The **Programmable Interrupt Controller** arbitrates prioritised hardware interrupt lines (`irq 0`–`6`) and dispatches
asynchronous cpu traps into the microkernel Vector Table.

## Overview

* **Device Name:** `Programmable Interrupt Controller`
* **Device id:** `5`
* **Memory Address Range:** `0xFF20` – `0xFF23` (4 words)

---

## Register Map

| Address  | Name        | Access Type | Description                                                     |
|:---------|:------------|:------------|:----------------------------------------------------------------|
| `0xFF20` | `PIC_MASK`  | Read/Write  | **Interrupt Mask:** Bitmask to enable/disable individual lines. |
| `0xFF21` | `PIC_PEND`  | Read-Only   | **Pending Lines:** Bitfield of active hardware interrupt lines. |
| `0xFF22` | `PIC_EOI`   | Write-Only  | **End of Interrupt:** Acknowledges and clears an active line.   |
| `0xFF23` | `PIC_VBASE` | Read/Write  | **Vector Base:** Starting offset in Vector Space (`0x0008`).    |

---

## Hardware Interrupt Line Assignments

The controller supports up to 7 usable hardware interrupt lines when `PIC_VBASE = 0x08`:

| Line        | Source Device                     |    Vector     | Description                                 |
|:------------|:----------------------------------|:-------------:|:--------------------------------------------|
| **`0`**     | Programmable Interval Timer (pit) |    `0x08`     | Preemptive os clock tick (`irqTimer`).      |
| **`1`**     | Terminal Console                  |    `0x09`     | Key pressed on host keyboard (`irqCons`).   |
| **`2`**     | Pixastachio Display               |    `0x0A`     | Vertical blanking frame ready (`irqDisp`).  |
| **`3`**     | Block Storage Drive               |    `0x0B`     | Dma sector transfer completed (`irqDma`).   |
| **`4`**     | Hardware Socket Controller        |    `0x0C`     | Network packet received (`irqNet`).         |
| **`5`–`6`** | *Reserved*                        | `0x0D`–`0x0E` | Available for expansion peripherals.        |
| **`7`**     | *Unusable (`vRti` conflict)*      |    `0x0F`     | Collides with software trap `#15` (`vRti`). |

> **Vector `0x0F` Guard:** When `PIC_VBASE` is `0x08`, hardware line `7` must remain masked off because
> `0x08 + 7 = 0x0F`,
> which is reserved by hardware for `vRti` (`jalr r0 r0 #15`).

---

## Interrupt Dispatch Lifecycle

1. A peripheral pulls its interrupt line high.
2. The controller checks `PIC_MASK`. If unmasked, it sets the bit in `PIC_PEND`.
3. On the next cpu tick (if interrupts are unmasked), the controller asserts the trap:
   * Copies current `pc` to `epc`.
   * Elevates privilege level (`isKernelMode = true`) and clears bit 0 of `cpuFlags`.
   * Vectors to address: $\text{Target} = \text{PIC\_VBASE} + \text{Line Number}$.
4. The kernel handler services the interrupt and writes the line number to `PIC_EOI` (`0xFF22`) to acknowledge.
5. The kernel executes `jalr r0 r0 #15` (`vRti`) to resume the userland thread.

---

## Ink Assembly Example: Acknowledging an Interrupt

```assembly
// Kernel handler for Timer (irq 0 / irqTimer)
kernel_irq0_handler:
	// 1. Process scheduler tick
	// ...

	// 2. Acknowledge irq 0 by writing 0 to End-Of-Interrupt register
	movi r2 0xFF22 // PIC_EOI
	sw r0 [r2 + #0] // Write 0 to clear irq 0

	// 3. Return from interrupt (drops privileges back to Ring 1)
	jalr r0 r0 #15 // vRti
```