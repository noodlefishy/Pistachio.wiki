# Memory-Mapped I/O (MMIO) & Peripherals

Memory-Mapped I/O (MMIO) allows the CPU to interact with external hardware peripherals using standard memory
instructions (`lw` and `sw`)

Writing to or reading from addresses in the MMIO range (**`0xFE00`–`0xFFFF`**, 512 words) does not touch physical RAM.
Instead, the CPU's `MemoryBus` intercepts the address and routes the data directly to physical peripheral controllers.

---

## Master Peripheral Address Map

| Address Range       | Device Name                           | Device ID |  Status  | Specification Link                                                                                            |
|:--------------------|:--------------------------------------|:---------:|:--------:|:--------------------------------------------------------------------------------------------------------------|
| `0xFF00` – `0xFF02` | **Terminal Console**                  |    `1`    | Complete | [Console Specification](https://github.com/noodlefishy/Pistachio/wiki/Device-Console)                         |
| `0xFF03` – `0xFF09` | **Pixastachio Display (64×64)**       |    `2`    | Complete | [Display Specification](https://github.com/noodlefishy/Pistachio/wiki/Device-Display)                         |
| `0xFF10` – `0xFF13` | **Programmable Interval Timer (PIT)** |    `4`    | Planned  | [PIT Specification](https://github.com/noodlefishy/Pistachio/wiki/Device-PIT)                                 |
| `0xFF20` – `0xFF23` | **Interrupt Controller (PIC)**        |    `5`    | Planned  | [PIC Specification](https://github.com/noodlefishy/Pistachio/wiki/Device-PIC)                                 |
| `0xFF60` – `0xFF6C` | **Packing Accelerator (SIMD)**        |    `3`    | Complete | [Packing Accelerator Specification](https://github.com/noodlefishy/Pistachio/wiki/Device-Packing-Accelerator) |
| `0xFF80` – `0xFF85` | **Block Storage DMA Disk Drive**      |    `6`    | Planned  | [Storage Drive Specification](https://github.com/noodlefishy/Pistachio/wiki/Device-Block-Storage)             |

---

## Active Peripherals Overview

### 1. [Terminal Console](https://github.com/noodlefishy/Pistachio/wiki/Device-Console) (`0xFF00`–`0xFF02`)

Provides standard character streaming I/O. Supports writing to STDERR, reading keypresses from STDIN, and non-blocking
input buffer status polling.

### 2. [Pixastachio Display](https://github.com/noodlefishy/Pistachio/wiki/Device-Display) (`0xFF03`–`0xFF09`)

A hardware-accelerated 64×64 RGB565 retro canvas. Features coordinate cursor latches (`DD_X`, `DD_Y`), an
auto-incrementing colour draw trigger (`DD_COLOUR`), and full window lifecycle controls.

### 3. [Packing Accelerator](https://github.com/noodlefishy/Pistachio/wiki/Device-Packing-Accelerator) (`0xFF60`– `0xFF6C`)

A 4-wide parallel math coprocessor performing 16-bit vector addition, subtraction, multiplication, 4D dot products, and
8-bit SWAR math in a single hardware cycle.

---

## Planned Future Hardware (Roadmap)

* **[Programmable Interval Timer (PIT)](https://github.com/noodlefishy/Pistachio/wiki/Device-PIT):** Hardware timer
  generating periodic ticks for preemptive multitasking.
* **[Programmable Interrupt Controller (PIC)](https://github.com/noodlefishy/Pistachio/wiki/Device-PIC):** Hardware IRQ
  line arbitration to replace CPU busy-polling.
* **[Block Storage Drive (DMA)](https://github.com/noodlefishy/Pistachio/wiki/Device-Block-Storage):** Sector-based disk
  controller capable of copying blocks directly into RAM without CPU overhead.