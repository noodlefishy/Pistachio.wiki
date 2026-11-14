The Pistachio Virtual Machine uses a **16-bit memory model**. This memory is **word-addressed**.

This allows every value from `0x0000` to `0xFFFF` to be addressable.

```kotlin
@Suppress("RedundantVisibilityModifier")
object MemoryMapRanges { // 128 KB Physical RAM (64K Words)
    @JvmStatic internal val vectorRange: IntRange    by lazy { return@lazy 0x0000.rangeTo(other = 0x003F) } // 64 words     | Hardware Vector Table
    @JvmStatic internal val kernelRange: IntRange    by lazy { return@lazy 0x0040.rangeTo(other = 0x2BFF) } // 11,200 words | Microkernel Code, Tables & Stack
    @JvmStatic internal val jitRange: IntRange       by lazy { return@lazy 0x2C00.rangeTo(other = 0x2DFF) } // 512 words    | JIT Synthesis Space (64x8)
    @JvmStatic internal val bootImageRange: IntRange by lazy { return@lazy 0x2E00.rangeTo(other = 0x2FFF) } // 512 words    | Resident Ramdisk (fsSrv boot module)
    @JvmStatic internal val userLandRange: IntRange  by lazy { return@lazy 0x3000.rangeTo(other = 0xFDFF) } // 52,736 words | Isolated User Partitions
    @JvmStatic internal val mmioRange: IntRange      by lazy { return@lazy 0xFE00.rangeTo(other = 0xFFFF) } // 512 words    | Hardware Peripherals & Control Registers
}
```
## Let me break it down for ya

### 1. Vector Space (`0x0000` – `0x003F` | 64 words)
Reserved for physical trap entries, hardware interrupt jumps, dynamic fast-path portals (`0x0010`–`0x002F`), and scratch
registers.
- Words `0x0030`–`0x003F` are **Scratch** addresses, allowing register saves with zero clobbered registers via
  `sw r1 [r0 + #62]`.

### 2. Supervisor Space (`0x0040` – `0x2BFF` | 11,200 words)
Accessible only to **Ring 0**. Contains microkernel subroutines, the process control block table, timer wait queues, and
the ascending kernel mode stack (safely below `0x2C00`).

### 3. Jit Synthesis Space (`0x2C00` – `0x2DFF` | 512 words)
Eight 64-word slots dedicated to dynamically synthesised kernel fast-path routes and verified user sub-functions running
in Ring 0.

### 4. Boot Image Window / Ramdisk (`0x2E00` – `0x2FFF` | 512 words)
A preloaded boot window storing the initial `fsSrv.ln` Leaf binary. This resolves the microkernel chicken-and-egg
problem by allowing the kernel to spawn the filesystem server without touching the physical disk controller >///<

### 5. User Partition Space (`0x3000` – `0xFDFF` | 52,736 words)
Dynamically partitioned by the kernel into private **Base & Limit partitions** for unprivileged processes (`psh`, games,
utilities). Programs running here believe they own memory starting at logical `0x0000`.

### 6. Mmio Space (`0xFE00` – `0xFFFF` | 512 words)
Direct hardware peripheral registers. Unprivileged tasks attempting to access this region without matching `ablDev*`
capability authorisation trigger an immediate `vSegv` fault!
- Includes **cpu Control Registers** mapped at `0xFFE0`–`0xFFE3` (`cpuEpc`, `cpuPbr`, `cpuPlr`, `cpuFlags`).