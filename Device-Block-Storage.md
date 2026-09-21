[<- Back to MMIO & Devices](https://github.com/noodlefishy/Pistachio/wiki/MMIO-&-Devices)

# Block Storage DMA Drive Specification

> **Roadmap Status: Planned (Phase 4 / Phase 5)** ⚠️  
> This specification defines the non-volatile block storage drive (virtual disk) utilising Direct Memory Access (DMA) to
> transfer disk sectors directly into physical RAM.

## Overview

* **Device Name:** `Block Storage Drive`
* **Device ID:** `6`
* **Memory Address Range:** `0xFF80` – `0xFF85` (6 words)
* **Sector Size:** 256 words (512 bytes per sector)

---

## Register Map

| Address  | Name        | Access Type | Description                                                               |
|:---------|:------------|:------------|:--------------------------------------------------------------------------|
| `0xFF80` | `DISK_SECT` | Read/Write  | **Sector Number:** Target disk sector index ($0 \le S < 65536$).          |
| `0xFF81` | `DISK_ADDR` | Read/Write  | **RAM Target Address:** Memory pointer where data will be read/written.   |
| `0xFF82` | `DISK_CUNT` | Read/Write  | **Sector Count:** Number of contiguous sectors to transfer (default `1`). |
| `0xFF83` | `DISK_CMD`  | Write-Only  | **Command Trigger:** `1` = Read to RAM, `2` = Write from RAM.             |
| `0xFF84` | `DISK_STUS` | Read-Only   | **Status:** Status flags (Busy, Complete, Error).                         |
| `0xFF85` | `DISK_SCZE` | Read-Only   | **Sector Size:** Hardware sector size constant in words (`256`).          |

---

## Register Details & Command **Triggers**

### 1. `DISK_CMD` (`0xFF83`)

Writing to this register triggers immediate hardware DMA data transfers:

* `1`: **Read Sector (s):** Copies `DISK_COUNT` sectors from virtual disk into RAM at `DISK_DMA_ADDR`.
* `2`: **Write Sector (s):** Copies `DISK_COUNT` sectors from RAM at `DISK_DMA_ADDR` to the virtual disk file.

### 2. `DISK_STUS` (`0xFF84`) Bitflags

* **Bit 0 (`0x0001`): Busy:** `1` while transfer is in progress, `0` when idle.
* **Bit 1 (`0x0002`): Error:** Set to `1` if sector index is out of bounds or disk image is read-only.
* **Bit 2 (`0x0004`): Transfer Complete:** Set to `1` when transfer finishes. Triggers **IRQ 3** (PIC).

---

## Ink Assembly Example: Reading Sector 0 via DMA

```assembly
// Reads 256 words from disk sector 0 into RAM at 0x5000
// Output: r1 = 0 on success, 1 on error
load_boot_sector:
    movi r2 0xFF80              // DISK Base Address

    // 1. Set Sector Number = 0
    sw   r0 [r2 + #0]           // DISK_SECTOR = 0

    // 2. Set Destination RAM Address = 0x5000
    movi r1 0x5000
    sw   r1 [r2 + #1]           // DISK_DMA_ADDR = 0x5000

    // 3. Set Sector Count = 1
    movi r1 #1
    sw   r1 [r2 + #2]           // DISK_COUNT = 1

    // 4. Trigger Command 1 (READ)
    sw   r1 [r2 + #3]           // DISK_CMD = 1 (Starts DMA!)

    // 5. Poll DISK_STATUS until Busy bit (0x0001) clears
    .poll_busy:
        lw   r1 [r2 + #4]       // DISK_STATUS
        movi r3 #1
        and  r3 r1 r3           // Check Bit 0 (Busy)
        bne  r3 r0 .poll_busy   // Wait until transfer finishes!
    
        // 6. Check for Error (Bit 1)
        movi r3 #2
        and  r3 r1 r3
        bne  r3 r0 .disk_error
    
        clr  r1                 // Success: r1 = 0
        ret
    
    .disk_error:
        movi r1 #1             // Error: r1 = 1
        ret
```