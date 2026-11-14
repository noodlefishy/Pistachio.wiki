[<- Back to MMIO & Devices](https://github.com/noodlefishy/Pistachio/wiki/MMIO-&-Devices)

# Block Storage `dma` Drive Specification

> **Roadmap Status: Planned (Phase 5)** ⚠️  
> This specification defines the non-volatile block storage drive (virtual disk) utilising direct memory access (`dma`)
> to transfer 256-word disk sectors directly into physical ram.

## Overview

- **Device Name:** `Block Storage Drive`
- **Device id:** `7`
- **Memory Address Range:** `0xFF80` – `0xFF85` (6 words)
- **Sector Size:** 256 words (512 bytes per sector)
- **Hardware Interrupt:** Asserts line `3` (`irqDma`, Vector `0x0B`) upon transfer completion

---

## Register Map

| Address  | Name         | Access Type | Description                                                      |
|----------|--------------|-------------|------------------------------------------------------------------|
| `0xFF80` | `DISK_SECT`  | Read/Write  | **Sector Number:** Target disk sector index ($0 \le S < 65536$). |
| `0xFF81` | `DISK_ADDR`  | Read/Write  | **Ram Target Address:** Word pointer where data is transferred.  |
| `0xFF82` | `DISK_COUNT` | Read/Write  | **Sector Count:** Number of contiguous sectors to transfer.      |
| `0xFF83` | `DISK_CMD`   | Write-Only  | **Command Trigger:** `1` = Read to ram, `2` = Write to disk.     |
| `0xFF84` | `DISK_STUS`  | Read-Only   | **Status Flags:** Bit 0: Busy, Bit 1: Error, Bit 2: Complete.    |
| `0xFF85` | `DISK_SCZE`  | Read-Only   | **Sector Size Constant:** Returns `256` words.                   |

---

## Register Details & Command Triggers

### 1. `DISK_CMD` (`0xFF83`)

Writing to this register triggers immediate hardware dma data transfers:

* `1`: **Read Sector (s):** Copies `DISK_COUNT` sectors from virtual disk into memory at `DISK_ADDR`.
* `2`: **Write Sector (s):** Copies `DISK_COUNT` sectors from memory at `DISK_ADDR` to the virtual disk file.

> **Ring 1 Translation Invariant:** When triggered by an authorised Ring 1 driver (`ablDevStorage`), hardware translates
> `DISK_ADDR + pbr` and verifies `(DISK_ADDR + DISK_COUNT * 256) <= plr`. Out-of-bounds transfers abort and trigger
> `vSegv` (`0x03`).

### 2. `DISK_STUS` (`0xFF84`) Bitflags

* **Bit 0 (`0x0001`): Busy:** `1` while transfer is in progress, `0` when idle.
* **Bit 1 (`0x0002`): Error:** Set to `1` if sector index is out of bounds or disk image is read-only.
* **Bit 2 (`0x0004`): Transfer Complete:** Set to `1` when transfer finishes. Triggers **`irqDma`** (line `3`).

---

## On-Disk Filesystem Geometry (`Pistachio-FS`)

A formatted volume uses exact sector math (`dksbMagic = 0xF11E`):

```text
Sector 0:       Boot Sector & Master Bootstrap Vector
Sector 1:       Superblock Configuration Header (0xF11E)
Sectors 2-17:   Sector Allocation Bitmap (sab)      (16 sectors = 65536 sector bits)
Sector 18:      Inode Allocation Bitmap (iab)       (1 sector  = 4096 inode bits)
Sectors 19-274: Inode Descriptor Table              (256 sectors at 8 inodes/sec = 2048 inodes)
Sectors 275+:   Data Block Sector Pool              (Files and subdirectories)
```

### Inode Record Layout (32 Words)

| Offset        | Identifier  | Description                                                                            |
|---------------|-------------|----------------------------------------------------------------------------------------|
| `0x00`        | `inMode`    | Type & Attributes: Bit 15 = Dir, Bit 14 = Executable, Bit 1 = ReadOnly, Bit 0 = System |
| `0x01`        | `inLinks`   | Active directory references pointing here                                              |
| `0x02`        | `inAbl`     | **Granted Ability Mask** (intersected with `lfFlags` on launch)                        |
| `0x03`        | `inSizeHi`  | File size in words (High 16 bits)                                                      |
| `0x04`        | `inSizeLo`  | File size in words (Low 16 bits)                                                       |
| `0x05`        | `inSectCnt` | Total sectors currently allocated                                                      |
| `0x06`–`0x11` | `inDir[12]` | Direct sector pointers (0 through 11)                                                  |
| `0x12`        | `inIndir`   | Single indirect sector pointer (points to 256 sector ids)                              |
| `0x13`        | `inDblIn`   | Double indirect sector pointer                                                         |
| `0x14`        | `inMtime`   | Modification timestamp                                                                 |

---

## Ink Assembly Example: Reading Sector 0 via `dma`

```assembly
// Reads 256 words from disk sector 0 into logical address 0x1000
// Output: r1 = 0 on success, 1 on error
load_boot_sector:
	movi r2 0xFF80 // DISK Base Address

	// 1. Set Sector Number = 0
	sw r0 [r2 + #0] // DISK_SECT = 0

	// 2. Set Destination Address = 0x1000 (logical in Ring 1)
	movi r1 0x1000
	sw r1 [r2 + #1] // DISK_ADDR = 0x1000

	// 3. Set Sector Count = 1
	movi r1 #1
	sw r1 [r2 + #2] // DISK_COUNT = 1

	// 4. Trigger Command 1 (READ)
	sw r1 [r2 + #3] // DISK_CMD = 1 (Starts DMA!)

	// 5. Poll DISK_STUS until Busy bit (0x0001) clears
	.poll_busy:
		lw r1 [r2 + #4] // DISK_STUS
		movi r3 #1
		and r3 r1 r3 // Check Bit 0 (Busy)
		bne r3 r0 .poll_busy // Wait until transfer finishes!

		// 6. Check for Error (Bit 1)
		movi r3 #2
		and r3 r1 r3
		bne r3 r0 .disk_error

		clr r1 // Success: r1 = 0
		ret

	.disk_error:
		movi r1 #1 // Error: r1 = 1
		ret
```