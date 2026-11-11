# Memory-Mapped I/O (MMIO) & Peripherals

Memory-Mapped I/O (MMIO) allows the cpu to interact with external hardware peripherals using standard memory
instructions (`lw` and `sw`).

Writing to or reading from addresses in the MMIO range (**`0xFE00`–`0xFFFF`**, 512 words) does not touch physical RAM.
Instead, the CPU's `MemoryBus` intercepts the address and routes the data directly to physical peripheral controllers.

The MMIO region is protected by hardware privilege checks. Only Ring 0 or tasks granted `ABL_DEV_*` capabilities can
access these addresses!

---

## Master Peripheral Address Map

| Address Range       | Device Name                           | Device ID |  Status  | Specification Link                                                                                            |
|:--------------------|:--------------------------------------|:---------:|:--------:|:--------------------------------------------------------------------------------------------------------------|
| `0xFFE0` – `0xFFE3` | **CPU System Control Registers**      |    `0`    | Planned  | xxx                                                                                                           |
| `0xFF00` – `0xFF02` | **Terminal Console**                  |    `1`    | Complete | [Console Specification](https://github.com/noodlefishy/Pistachio/wiki/Device-Console)                         |
| `0xFF03` – `0xFF0C` | **Pixastachio Display (64×64)**       |    `2`    | Complete | [Display Specification](https://github.com/noodlefishy/Pistachio/wiki/Device-Display)                         |
| `0xFF60` – `0xFF6C` | **Packing Accelerator (SIMD)**        |    `3`    | Complete | [Packing Accelerator Specification](https://github.com/noodlefishy/Pistachio/wiki/Device-Packing-Accelerator) |
| `0xFF10` – `0xFF13` | **Programmable Interval Timer (PIT)** |    `4`    | Complete | [PIT Specification](https://github.com/noodlefishy/Pistachio/wiki/Device-PIT)                                 |
| `0xFF20` – `0xFF23` | **Interrupt Controller (PIC)**        |    `5`    | Planned  | [PIC Specification](https://github.com/noodlefishy/Pistachio/wiki/Device-PIC)                                 |
| `0xFF30` – `0xFF34` | **DMA Controller**                    |    `6`    | Complete | xxx                                                                                                           |
| `0xFF80` – `0xFF85` | **Block Storage DMA Disk Drive**      |    `7`    | Planned  | [Disk Drive Specification](https://github.com/noodlefishy/Pistachio/wiki/Device-Block-Storage)                |         
| `0xFF70` – `0xFF78` | **Hardware Socket Controller**        |    `8`    | Complete | xxx                                                                                                           |

---

## Cpu System Control Registers

These registers allow the microkernel to manage cpu context switching without specialised instructions:

| Address  | Name        |     Access | Function                                                    |
|----------|-------------|-----------:|-------------------------------------------------------------|
| `0xFFE0` | `CPU_EPC`   | Read/Write | Overwrites or reads hardware `epc` latch                    |
| `0xFFE1` | `CPU_PBR`   | Read/Write | Sets physical parttion base for Ring 1 translation          |
| `0xFFE2` | `CPU_PLR`   | Read/Write | Sets physical partition limit ceiling                       |
| `0xFFE3` | `CPU_FLAGS` | Read/Write | Hardware interrupt mask enable (`1` = Active, `0` = Masked) |

## Active Peripherals Overview

### 1. [Terminal Console](https://github.com/noodlefishy/Pistachio/wiki/Device-Console) (`0xFF00`–`0xFF02`)

Provides standard character streaming I/O. Supports writing to STDERR, reading keypresses from STDIN, and non-blocking
input buffer status polling.

### 2. [Pixastachio Display](https://github.com/noodlefishy/Pistachio/wiki/Device-Display) (`0xFF03`–`0xFF09`)

A hardware-accelerated 64×64 RGB565 retro canvas. Features coordinate cursor latches (`DD_X`, `DD_Y`), an
auto-incrementing colour draw trigger (`DD_COLOUR`), and full window lifecycle controls.

### 3. [Packing Accelerator](https://github.com/noodlefishy/Pistachio/wiki/Device-Packing-Accelerator) (`0xFF60`–

`0xFF6C`)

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