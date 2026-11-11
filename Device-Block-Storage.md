[<- Back to MMIO & Devices](https://github.com/noodlefishy/Pistachio/wiki/MMIO-&-Devices)

# Block Storage DMA Drive Specification

The **Block Storage Drive** is a hardware DMA peripheral providing non-volatile sector-based storage for the Pistachio
operating system.

## Overview

- **Device Name:** `Block Storage Drive`
- **Device ID:** `7`
- **Memory Address Range:** `0xFF80` – `0xFF85` (6 words)
- **Sector Size:** 256 words (512 bytes per sector)
- **Hardware Interrupt:** Asserts `IRQ 3` (Vector `0x000B`) upon transfer completion

---

## Register Map

| Address  | Name        | Access Type | Description                                                      |
|----------|-------------|-------------|------------------------------------------------------------------|
| `0xFF80` | `DISK_SECT` | Read/Write  | **Sector Number:** Target disk sector index ($0 \le S < 65536$). |
| `0xFF81` | `DISK_ADDR` | Read/Write  | **RAM Target Address:** Word pointer where data is transferred.  |
| `0xFF82` | `DISK_CUNT` | Read/Write  | **Sector Count:** Number of contiguous sectors to transfer.      |
| `0xFF83` | `DISK_CMD`  | Write-Only  | **Command Trigger:** `1` = Read to RAM, `2` = Write to Disk.     |
| `0xFF84` | `DISK_STUS` | Read-Only   | **Status Flags:** Bit 0: Busy, Bit 1: Error, Bit 2: Complete.    |
| `0xFF85` | `DISK_SCZE` | Read-Only   | **Sector S<br/>ize Constant:** Returns `256` words.                   |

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

## On-Disk Filesystem Geometry (Pistachio-FS)

A formatted Pistachio-FS volume will use exact sector math:

```
Sector 0:       Boot Sector & Master Bootstrap Vector
Sector 1:       Superblock Configuration Header
Sectors 2-17:   Sector Allocation Bitmap (SAB)      (16 sectors = 65536 sector bits)
Sector 18:      Inode Allocation Bitmap (IAB)       (1 sector  = 4096 inode bits)
Sectors 19-274: Inode Descriptor Table              (256 sectors at 8 inodes/sec = 2048 inodes)
Sectors 275+:   Data Block Sector Pool              (Files and subdirectories)
```

### Inode Record Layout (32 Words)

| Offset        | Identifier    | Description                                                                            |
|---------------|---------------|----------------------------------------------------------------------------------------|
| `0x00`        | `IN_MODE`     | Type & Attributes: Bit 15 = Dir, Bit 14 = Executable, Bit 1 = ReadOnly, Bit 0 = System |
| `0x01`        | `IN_LINKS`    | Active directory references pointing here                                              |
| `0x02`        | `IN_ABL`      | **Granted Abilities Mask** (Hardware permissions assigned to binary)                   |
| `0x03`        | `IN_SIZE_HI`  | File size in words (High 16 bits)                                                      |
| `0x04`        | `IN_SIZE_LO`  | File size in words (Low 16 bits)                                                       |
| `0x05`        | `IN_SECT_CNT` | Total sectors currently allocated                                                      |
| `0x06`–`0x11` | `IN_DIR[12]`  | Direct sector pointers (0 through 11)                                                  |
| `0x12`        | `IN_INDIR`    | Single indirect sector pointer (points to 256 sector IDs)                              |
| `0x13`        | `IN_DBL_IN`   | Double indirect sector pointer                                                         |
| `0x14`        | `IN_MTIME`    | Modification timestamp                                                                 |
