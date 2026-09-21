[<- Back to MMIO & Devices](https://github.com/noodlefishy/Pistachio/wiki/MMIO-&-Devices)

# Programmable Interrupt Controller (PIC) Specification

> **Roadmap Status: Planned (Phase 4)** ⚠️ !!!
> This specification outlines the interrupt controller designed to arbitrate real-time hardware IRQ lines and trigger
> CPU hardware traps.

## Overview

* **Device Name:** `Programmable Interrupt Controller`
* **Device ID:** `5`
* **Memory Address Range:** `0xFF20` – `0xFF23` (4 words)

---

## Register Map

| Address  | Name        | Access Type | Description                                                       |
|:---------|:------------|:------------|:------------------------------------------------------------------|
| `0xFF20` | `PIC_MASK`  | Read/Write  | **IRQ Mask:** Bitmask to disable/enable individual IRQ lines.     |
| `0xFF21` | `PIC_PEND`  | Read-Only   | **Pending IRQs:** Bitfield of active hardware interrupt lines.    |
| `0xFF22` | `PIC_EOI`   | Write-Only  | **End of Interrupt:** Acknowledges and clears an active IRQ line. |
| `0xFF23` | `PIC_VBASE` | Read/Write  | **Vector Base:** Starting offset in CPU Vector Table (`0x0000`).  |

---

## Hardware IRQ Line Assignments

The PIC supports up to 8 prioritised hardware interrupt lines:

| IRQ Line        | Source Device                     | Description                                  |
|:----------------|:----------------------------------|:---------------------------------------------|
| **`IRQ 0`**     | Programmable Interval Timer (PIT) | Preemptive OS clock tick (Highest Priority). |
| **`IRQ 1`**     | Terminal Console                  | Key pressed on host keyboard.                |
| **`IRQ 2`**     | Pixastachio Display               | Vertical Blanking (VSYNC frame ready).       |
| **`IRQ 3`**     | Block Storage Drive               | DMA sector transfer completed.               |
| **`IRQ 4`–`7`** | *Reserved*                        | Available for expansion peripherals.         |

---

## Interrupt Dispatch Lifecycle

1. A peripheral pulls an IRQ line HIGH.
2. The PIC checks `PIC_MASK`. If unmasked, it sets the bit in `PIC_PEND`.
3. The PIC asserts the CPU's internal hardware trap line:
    * CPU copies current `pc` to `epc`.
    * CPU elevates privilege level (`isKernelMode = true`).
    * CPU vectors to address in RAM: $\text{Target} = \text{PIC\_VBASE} + \text{IRQ Number}$.
4. The OS Kernel handles the interrupt and writes the IRQ number to `PIC_EOI` (`0xFF22`) to acknowledge.
5. The Kernel executes `jalr r0, r0, 15` (RTI) to resume the userland program.

---

## Ink Assembly Example: Acknowledging an Interrupt

```assembly
// Kernel IRQ handler for Timer (IRQ 0)
kernel_irq0_handler:
    // 1. Process OS scheduler tick
    // ...

    // 2. Acknowledge IRQ 0 by writing to End-Of-Interrupt register
    movi r2 0xFF22          // PIC_EOI
    sw   r0 [r2 + #0]       // Write 0 to clear IRQ 0

    // 3. Return from interrupt (drops privileges back to User Mode)
    jalr r0 r0 #15          // Syscall 15 (RTI)
```