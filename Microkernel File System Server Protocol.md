This document outlines the filesystem server (`fsSrv.ln`), its on-disk storage format, and its synchronous messaging
protocol. The service runs as an unprivileged Ring 1 thread that translates file operations into dma block storage
transactions.

## File System as a Service Architecture

Just like a true microkernel, the file system is not part of the kernel. It runs as an unprivileged userland server at
`pid 1`, holding device capability authorisation (`ablDevStorage`) to control block storage peripherals.

```mermaid
sequenceDiagram
    autonumber
    actor Client as Client (pid N)
    participant Kernel as Kernel (Ring 0)
    actor FS as File System (pid 1)
    Client ->> Kernel: sysIpcRequest (fsPid, fsOpen, ...)
    Note over Client: Client moves to stBlocked
    Kernel ->> FS: Context switch to fsSrv
    Note over FS: Validate abilities & read inode
    Note over FS: Cache sector in memory via dma
    FS ->> Kernel: sysIpcRespond (clientPid, status, fd, ...)
    Kernel ->> Client: Context switch back (unblocked)
```

## On-Disk Media Format

A formatted disk consists of a series of 256-word sectors partitioned into six functional regions:

| Region                   | Sector Range        | Count   | Description                                                                        |
|--------------------------|---------------------|---------|------------------------------------------------------------------------------------|
| Boot Block               | `0x0000`            | `1`     | Master bootstrap vector                                                            |
| Superblock               | `0x0001`            | `1`     | Volume geometry, magic signature, and allocation anchors                           |
| Sector Allocation Bitmap | `0x0002` – `0x0011` | `16`    | `sab` tracking $2^{16}$ allocatable sector bits across the medium                  |
| Inode Allocation Bitmap  | `0x0012`            | `1`     | `iab` tracking $2^{12}$ (4096) inode bits covering all $2^{11}$ (2048) inode slots |
| Inode Descriptor Table   | `0x0013` – `0x0112` | `256`   | Fixed array of $2^{11}$ (2048) 32-word inodes (8 inodes per sector)                |
| Data Block Pool          | `0x0113` – `0xFFFF` | `65261` | Free sector pool for file payloads, directories, and indirection                   |

### Sector Allocation Maths

- **Sector Bitmap (`sab`):** $16 \text{ sectors} \times 256 \text{ words} \times 16 \text{ bits} = 65536$, matching the
  full 16-bit sector addressing space.
- **Inode Bitmap (`iab`):** $1\text{ sector} \times 256\text{ words} \times 16\text{ bits} = 4096 \text{ bits}$, where
  bits $0$ until $2047$ map the 2048 valid inode slots.

## On-Disk Structures

### The Superblock (Sector 1)

| Word  | Name           | Type   | Description                                            |
|:-----:|----------------|--------|--------------------------------------------------------|
| `0x0` | `dksbMagic`    | Word   | Identity signature: `0xF11E` ("File Lx")               |
| `0x1` | `dksbVersion`  | Word   | On-disk format revision: `0x0200` (v2)                 |
| `0x2` | `dksbSecWords` | Word   | Words per sector (constant: `256`)                     |
| `0x3` | `dksbTotalSec` | UShort | Total volume capacity in sectors ($N \le 2^{16} - 1$)  |
| `0x4` | `dksbFreeSec`  | UShort | Count of free sectors remaining in data pool           |
| `0x5` | `dksbTotalIno` | UShort | Maximum inode capacity (constant: `2048`)              |
| `0x6` | `dksbFreeIno`  | UShort | Unallocated inode descriptors remaining                |
| `0x7` | `dksbRootIno`  | UShort | Root directory inode identifier (constant: `1`)        |
| `0x8` | `dksbSabStart` | UShort | Starting sector index of sector bitmap (constant: `2`) |
| `0x9` | `dksbIabStart` | UShort | Starting sector index of inode bitmap (constant: `18`) |
| `0xA` | `dksbInoStart` | UShort | Starting sector index of inode table (constant: `19`)  |
| `0xB` | `dksbDataLba`  | UShort | Starting sector index of data pool (constant: `275`)   |
| `0xC` | `dksbDirty`    | Word   | Clean unmount status (`0` = Clean, `1` = Dirty)        |

## The Inode Record (32 words)

Every file or directory occupies one 32-word descriptor in the inode table:

$$\text{sector} (\text{id}) = 19 + \left\lfloor \frac{\text{id} - 1}{8} \right\rfloor, \quad \text{offset} (\text{id}) = ((\text{id} - 1) \bmod 8) \times 32$$

| Word          | Name        | Type   | Description                                                                     |
|---------------|-------------|--------|---------------------------------------------------------------------------------|
| `0x00`        | `inMode`    | Word   | Attributes: Bit 15 = Dir, Bit 14 = Executable, Bit 1 = ReadOnly, Bit 0 = System |
| `0x01`        | `inLinks`   | Word   | Active directory references pointing to this inode                              |
| `0x02`        | `inAbl`     | Word   | Granted ability bitmask (intersected with binary `lfFlags` on spawn)            |
| `0x03`        | `inSizeHi`  | Word   | File length in words (high 16 bits)                                             |
| `0x04`        | `inSizeLo`  | Word   | File length in words (low 16 bits)                                              |
| `0x05`        | `inSectCnt` | Word   | Total physical sectors currently allocated                                      |
| `0x06`–`0x11` | `inDir[12]` | UShort | Direct sector pointers (`0` through `11`)                                       |
| `0x12`        | `inIndir`   | UShort | Single indirect sector pointer (holds 256 sector addresses)                     |
| `0x13`        | `inDblIn`   | UShort | Double indirect sector pointer                                                  |
| `0x14`        | `inMtime`   | Word   | Last modification timestamp                                                     |
| `0x15`–`0x1F` | `inRes`     | Words  | Reserved zeroed padding                                                         |

## Directory Entry Format (16 words)

Directory files consist of contiguous 16-word entries:

| Word        | Name       | Type   | Description                                                  |
|-------------|------------|--------|--------------------------------------------------------------|
| `0x0`       | `dirInode` | UShort | Inode number (`0` = Free slot / Tombstone)                   |
| `0x1`       | `dirType`  | Word   | Classification (`1` = Regular file, `2` = Subdirectory)      |
| `0x2`–`0xF` | `dirName`  | Words  | Null-terminated ascii filename (max 13 characters, 14 words) |

## Filesystem Server `ipc` Protocol & Bulk Streaming

Clients communicate with `fsSrv` by invoking `sysIpcRequest` targeting `fsPid` (`1`). Kernel `ipc` delivery status is
returned in `r2`, while `fsSrv` returns operation status and outputs symmetrically in `r3`–`r5`.

### Cross-Partition Data Transfer Invariant

Because synchronous direct register rendezvous transfers three payload words (`r3`–`r5`), bulk file transfers use
`sysVmCopy` mediated by `fsSrv`:

1. For `fsRead` and `fsWrite`, the client passes a pointer to a 2-word transfer descriptor `[bufPtr, count]` in `r5`.
2. `fsSrv` reads or caches the target disk sectors into its local dma buffer.
3. `fsSrv` invokes `sysVmCopy(clientPid, srcPtr, dstPtr, wordCount)` to move the payload across partition bounds safely.

### Command Catalogue

| Opcode (`r3`) | Command    | r4 (`Arg 1`) | r5 (`Arg 2`)                | Reply `r3` | Reply `r4`     | Semantic Operation                              |
|---------------|------------|--------------|-----------------------------|------------|----------------|-------------------------------------------------|
| `0x1`         | `fsOpen`   | Path pointer | Mode flags                  | Fs status  | Allocated `fd` | Open or create a file descriptor                |
| `0x2`         | `fsClose`  | `fd`         | —                           | Fs status  | —              | Release an open file descriptor                 |
| `0x3`         | `fsRead`   | `fd`         | Transfer ptr `[buf, count]` | Fs status  | Words read     | Read file stream into caller buffer             |
| `0x4`         | `fsWrite`  | `fd`         | Transfer ptr `[buf, count]` | Fs status  | Words written  | Write caller buffer words into file stream      |
| `0x5`         | `fsSeek`   | `fd`         | Word offset                 | Fs status  | New cursor     | Adjust the active read/write file cursor        |
| `0x6`         | `fsStat`   | Path pointer | Stat buffer pointer         | Fs status  | —              | Copy inode metadata into caller stat buffer     |
| `0x7`         | `fsUnlink` | Path pointer | —                           | Fs status  | —              | Remove directory entry and decrement link count |