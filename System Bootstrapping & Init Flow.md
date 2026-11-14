This documents the cold-start initialisation flow from hardware reset to an interactive shell, detailing the resident
ramdisk boot window, supervisory stack placement, and root server handoff.

## Boot Sequence Overview

The transition from raw hardware reset into an isolated multitasking environment proceeds sequentially from Ring 0 into
Ring 1:

```mermaid
flowchart TD
    Reset["Hardware Reset (0x0000)"] --> Init["Supervisor Init (pit, Vectors, pcb Table)"]
    Init --> Unpack["Unpack Boot Payload (0x2E00 -> 0x3000)"]
    Unpack --> Drop["Drop to Ring 1 via vRti (pid 1: fsSrv)"]
    Drop --> Mount["Mount Block Storage & Verify Superblock (0xF11E)"]
    Mount --> Shell["sysSpawn /bin/psh.ln (pid 2: psh)"]
```

---

## Boot Image Window (Ramdisk) Layout

To resolve the chicken-and-egg dependency between the filesystem and the block storage driver, the kernel binary embeds
a resident ramdisk within Supervisor memory (`0x2E00`–`0x2FFF`, 512 words):

|      Offset       | Identifier    |   Size    | Content                                                                       |
|:-----------------:|---------------|:---------:|-------------------------------------------------------------------------------|
|     `0x2E00`      | `bootMagic`   |  1 word   | Boot image identity signature: `0xB0F0` ("boo-foo")                           |
|     `0x2E01`      | `bootSize`    |  1 word   | Size of resident boot image payload in words                                  |
| `0x2E02`–`0x2FFF` | `bootPayload` | 510 words | Compact `fsSrv.ln` image, or stage-1 loader pulling full `fsSrv.ln` from disk |

> **Size Note:** Because `bootPayload` is 510 words, if the full `fsSrv.ln` grows larger than 510 words, `bootPayload`
> acts as a minimal stage-1 loader that reads the full `fsSrv.ln` from reserved disk sectors via `0xFF80` before
> spawning `psh`.

---

## Step-by-Step Initialisation Protocol

1. **Hardware Reset:**  
   The cpu asserts `isKernelMode = true` and vectors to `0x0000` (`vReset`).
2. **Supervisor Configuration:**
   - Initialises Vector Space anchors (`0x0000`–`0x003F`).
   - Programs the programmable interval timer (`0xFF10`) to $20\text{ Hz}$ ($50\text{ ms}$).
   - Initialises the ascending supervisory stack pointer (`r6`) inside Supervisor Space (e.g. `0x2B00`, safely below
     the synthesis space at `0x2C00`).
   - Zeroes all 16-word slots in `pcbTable`.
3. **Spawning the Root Server (`pid 1: fsSrv`):**
   - Verifies `bootMagic == 0xB0F0` at `0x2E00`.
   - Allocates the initial user partition (`pBase = 0x3000`, `pLimit = 0x2000`) for `pid 1`.
   - Copies `bootPayload` into physical `0x3000` (logical `0x0000`).
   - Sets `pTopHeap = 0x0800` (logical) and initial ascending stack pointer `r6 = 0x0880` (logical).
   - Grants `ablDevStorage` (`(0x0010 << 4)`) in `pState` and marks `pid 1` as `stReady`.
4. **First Context Switch:**
   - The kernel writes `0x3000` to `cpuPbr` (`0xFFE1`), `0x2000` to `cpuPlr` (`0xFFE2`), and logical `0x0000` to
     `cpuEpc` (`0xFFE0`).
   - Executes `jalr r0 r0 #15` (`vRti`), dropping to Ring 1 to begin executing `fsSrv`.
5. **Mounting Storage & Launching the Shell:**
   - `fsSrv` mounts the dma block storage peripheral (`0xFF80`).
   - Reads sector `1` (Superblock) and verifies the `0xF11E` (`dksbMagic`) filesystem signature.
   - Loads `/bin/psh.ln` from disk and invokes `sysSpawn` (`0x03`) to instantiate `pid 2` (`psh`).
   - `psh` prints the interactive prompt (`pish> `) to `stdout` and awaits user input.