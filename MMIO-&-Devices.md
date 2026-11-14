# Memory-Mapped I/O (`mmio`) & Peripherals

Memory-Mapped I/O (`mmio`) allows the cpu to interact with external hardware peripherals using standard memory
instructions (`lw` and `sw`).

Writing to or reading from addresses in the mmio range (**`0xFE00`–`0xFFFF`**, 512 words) does not touch physical ram.
Instead, `MemoryBus` intercepts the address and routes the data directly to physical peripheral controllers.

The mmio region is protected by hardware privilege checks. Only Ring 0 or threads granted matching `ablDev*`
capabilities in `pState` can access these addresses!

---

## Master Peripheral Address Map

| Address Range       | Device Name                           | Device id |  Status  | Specification Link                                                                                            |
|:--------------------|:--------------------------------------|:---------:|:--------:|:--------------------------------------------------------------------------------------------------------------|
| `0xFFE0` – `0xFFE3` | **Cpu System Control Registers**      |    `0`    | Complete | See below                                                                                                     |
| `0xFF00` – `0xFF02` | **Terminal Console**                  |    `1`    | Complete | [Console Specification](https://github.com/noodlefishy/Pistachio/wiki/Device-Console)                         |
| `0xFF03` – `0xFF0C` | **Pixastachio Display (64×64)**       |    `2`    | Complete | [Display Specification](https://github.com/noodlefishy/Pistachio/wiki/Device-Display)                         |
| `0xFF60` – `0xFF6C` | **Packing Accelerator (simd)**        |    `3`    | Complete | [Packing Accelerator Specification](https://github.com/noodlefishy/Pistachio/wiki/Device-Packing-Accelerator) |
| `0xFF10` – `0xFF13` | **Programmable Interval Timer (pit)** |    `4`    | Complete | [Pit Specification](https://github.com/noodlefishy/Pistachio/wiki/Device-PIT)                                 |
| `0xFF20` – `0xFF23` | **Interrupt Controller (pic)**        |    `5`    | Complete | [Pic Specification](https://github.com/noodlefishy/Pistachio/wiki/Device-PIC)                                 |
| `0xFF30` – `0xFF34` | **Dma Controller**                    |    `6`    | Complete | `hardware/src/devices/DMAController.kt`                                                                       |
| `0xFF80` – `0xFF85` | **Block Storage Dma Disk Drive**      |    `7`    | Planned  | [Disk Drive Specification](https://github.com/noodlefishy/Pistachio/wiki/Device-Block-Storage)                |
| `0xFF70` – `0xFF78` | **Hardware Socket Controller**        |    `8`    | Complete | `hardware/src@jvm/devices/SocketController.kt`                                                                |

---

## Cpu System Control Registers (`0xFFE0`–`0xFFE3`)

These registers allow the microkernel to manage context switching and memory isolation without specialised instructions:

| Address  | Name       |     Access | Function                                                    |
|----------|------------|-----------:|-------------------------------------------------------------|
| `0xFFE0` | `cpuEpc`   | Read/Write | Overwrites or reads hardware `epc` latch                    |
| `0xFFE1` | `cpuPbr`   | Read/Write | Sets physical partition base (`pbr`) for Ring 1 translation |
| `0xFFE2` | `cpuPlr`   | Read/Write | Sets logical partition limit (`plr`) ceiling                |
| `0xFFE3` | `cpuFlags` | Read/Write | Hardware interrupt mask enable (`1` = Active, `0` = Masked) |

---

## Active Peripherals Overview

### 1. [Terminal Console](https://github.com/noodlefishy/Pistachio/wiki/Device-Console) (`0xFF00`–`0xFF02`)

Provides standard character streaming I/O. Supports writing to stderr, reading keypresses from stdin, and non-blocking
input buffer status polling.

### 2. [Pixastachio Display](https://github.com/noodlefishy/Pistachio/wiki/Device-Display) (`0xFF03`–`0xFF0C`)

A hardware-accelerated 64×64 RGB565 retro canvas. Features coordinate cursor latches (`DD_X`, `DD_Y`), an
auto-incrementing colour draw trigger (`DD_COLR`), gamepad polling, and vsync throttling.

### 3. [Packing Accelerator](https://github.com/noodlefishy/Pistachio/wiki/Device-Packing-Accelerator) (`0xFF60`–`0xFF6C`)

A 4-wide parallel math coprocessor performing 16-bit vector addition, subtraction, multiplication, 4D dot products, and
8-bit packed sub-word math in a single hardware cycle.

### 4. [Programmable Interval Timer](https://github.com/noodlefishy/Pistachio/wiki/Device-PIT) (`0xFF10`–`0xFF13`)

Hardware countdown timer supporting one-shot delays (`sleep_ms`) and periodic preemptive ticks (`irqTimer`).

### 5. [Programmable Interrupt Controller](https://github.com/noodlefishy/Pistachio/wiki/Device-PIC) (`0xFF20`–`0xFF23`)

Prioritised hardware irq arbiter routing lines `0`–`7` directly to Vector Space (`0x0008`+).

---

## Planned Future Hardware

* **[Block Storage Drive (dma)](https://github.com/noodlefishy/Pistachio/wiki/Device-Block-Storage):** Sector-based disk
  controller capable of copying 256-word blocks directly into ram without cpu overhead.
```