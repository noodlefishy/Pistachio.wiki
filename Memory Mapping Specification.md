The Pistachio Virtual Machine uses a **16-bit memory model**. This memory is **word-addressed**.  

This allows every value from `0x0000` to `0xFFFF` to be addressable.  

```kotlin
@Suppress("RedundantVisibilityModifier")
object MemoryMapRanges { // 128 KB Physical RAM (64K Words)
    @JvmStatic internal val vectorRange: IntRange    by lazy { return@lazy 0x0000.rangeTo(other = 0x003F) } // 64 words   | Hardware Vector Table
    @JvmStatic internal val kernelRange: IntRange    by lazy { return@lazy 0x0040.rangeTo(other = 0x2DFF) } // 11,712 words | Microkernel Code, Tables & Stacks
    @JvmStatic internal val bootImageRange: IntRange by lazy { return@lazy 0x2E00.rangeTo(other = 0x2FFF) } // 512 words   | Resident RAMDisk (fs_srv boot module)
    @JvmStatic internal val userLandRange: IntRange  by lazy { return@lazy 0x3000.rangeTo(other = 0xFDFF) } // 52,736 words | Isolated User Partitions
    @JvmStatic internal val mmioRange: IntRange      by lazy { return@lazy 0xFE00.rangeTo(other = 0xFFFF) } // 512 words   | Hardware Peripherals & CPU Registers
}
```


## Memory Region Breakdown

### Vector Space (`0x0000 - 0x003F`| 64 words)
Reserved for physical trap entries and hardware interrupt jumps and scratch registers.
- Words `0x0030 - 0x003F` are **Scratch** addresses. Allowing register saves with zero clobbered registers via `sw r1 [r0 + #62]`.

### Kernel Space `0x0040` – `0x2DFF`| 11 712 words)
Accessible only to **ring 0**. Contains microkernel subroutines, the process control block table, timer wait queues, and kernel mode stack.

### Boot Image Window / RAMDisk (`0x2E00` – `0x2FFF`| 512 words)
A pre-loaded boot window storing the initial `fs_srv.bin` LEAF binary. This resolves the microkernel chicken-and-egg problem by allowing the kernel to spawn the filesystem server without touching the physical disk controller >///<

### 4. User Partition Space (`0x3000` – `0xFDFF`, 52,736 words)
 Dynamically partitioned by the kernel into private **Base & Bounds partitions** for unprivileged processes (`psh`, games, utilities). Programs running here believe they own memory starting at logical `0x0000`.

### 5. MMIO Space (`0xFE00` – `0xFFFF`, 512 words)
Direct hardware peripheral registers. Unprivileged tasks attempting to access this region without explicit capability authorization trigger an immediate `VEC_SEGV` fault!
* Includes **Cpu Control Registers** mapped at `0xFFE0`–`0xFFE3` (`CPU_EPC`, `CPU_BASE`, `CPU_BOUND`, `CPU_FLAGS`)